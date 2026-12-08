# Build and deployment: from repositories to a running cluster

How a Reactory server image and the client app images are built from the many repositories of a
checkout, published to a container registry and deployed to a cluster. It applies to any
enterprise that mirrors the platform (see [ARCHITECTURE.md](ARCHITECTURE.md)). Each enterprise's
own names (registry, cluster, hosts, CI runners) go in `enterprises/<name>/docs/`. Diagrams are
Mermaid and render on GitHub.

**Status: proposed, December 2026.** Parts of this exist today and parts are being built. Section
9 lists what changes and in what order.

## Terms

| Term | Meaning |
|---|---|
| Upstream repo | A platform repository in `github.com/reactorynet` |
| Mirror repo | The same repository in an enterprise organisation. Upstream changes are merged into it, never cherry-picked |
| Enterprise config repo | `enterprises/<name>/`: profile, lock, docs and, under this design, the **build profile** |
| Build profile | One file in the enterprise config repo that says what goes into that enterprise's images: modules, client configs, data and plugins, each pinned to a commit, plus the client apps and their public build values |
| CI workflow | The mirror's own workflow file. Its path is one of the profile's `org_specific_paths`, so upstream never has it |
| Registry | The enterprise's container registry. Image tags are immutable |
| GitOps repo | The repository that holds the cluster manifests. A GitOps controller applies it to the cluster |

## 1. Overview

```mermaid
flowchart TB
    subgraph src["Sources"]
        UP["Upstream repos<br/>reactorynet"]
        MIR["Mirror repos<br/>server, client"]
        ENT["Enterprise config repo<br/>build profile"]
        PRIV["Module, client config,<br/>data and plugin repos"]
    end

    subgraph ci["CI workflow on the mirror"]
        PREP["Prepare job<br/>check out at pins<br/>compile server, plugins, clients"]
        IMG["Image job<br/>docker build, scan, push"]
    end

    subgraph reg["Registry"]
        SI["server image"]
        CI_["one client image<br/>per client app"]
    end

    subgraph ops["GitOps repo"]
        KUST["app manifests<br/>image tags"]
    end

    subgraph k8s["Cluster"]
        SRV["server pod<br/>+ data volume"]
        CLI["client app pods"]
        DS["data stores"]
    end

    UP -->|merge, never cherry-pick| MIR
    MIR --> PREP
    ENT -->|what to build| PREP
    PRIV -->|read-only token| PREP
    PREP -->|build output| IMG
    IMG -->|push tag| SI
    IMG -->|push tag| CI_
    SI -->|tag in a PR| KUST
    CI_ -->|tag in a PR| KUST
    KUST -->|GitOps controller syncs| SRV
    KUST --> CLI
    SRV --> DS
```

Three rules hold throughout:

- **Upstream stays enterprise-neutral.** Scripts and Dockerfiles are generic and take their
  choices from arguments and variables. Everything enterprise-specific lives in the build profile,
  the mirror's CI workflow and the GitOps repo.
- **Pinned inputs.** Every repository that goes into an image is checked out at a commit the build
  profile names, so the same profile and server commit build the same image. Today the modules are
  cloned from the tip of their default branch and the enabled lists are untracked local files.
- **No secrets in images.** The server image carries no `.env`. Runtime settings come from the
  cluster (config maps and a secret store). Client builds compile their values into public
  JavaScript, so nothing secret may ever be one of them.

## 2. The build profile

`enterprises/<name>/build-profile.json`, one per enterprise. `enterprise init` copies the example
in `templates/enterprise/build-profile.json`. The CI workflows read it with `jq`, so it is strict
JSON: comments are `"// key"` entries, never inside an object that CI passes on whole.

| Field | Content | Used for |
|---|---|---|
| `org` | The org key (in `profile.json`) whose repositories CI checks out | Every commit must exist there |
| `server.config`, `server.env` | `bin/build.sh <config> <env>`. The config id is also the image's top folder | Prepare job, build env file `config/<config>/.env.<env>` |
| `server.image` | Registry repository of the server image | Image job |
| `server.data` | Commit of `reactory-data` | Prepare job |
| `server.pins` | `modules`, `clients`, `plugins`: key to full commit | `bin/install-modules.sh --pins`, which also writes the enabled lists |
| `server.catalogues` | Catalogue entries for keys the public catalogues lack or that come from elsewhere | Written as the private catalogues, `available-private.json` |
| `server.build_env` | Extra non-secret values for the build env file | Prepare job |
| `client.apps.<key>` | `env`, `image`, `values` (the `REACT_APP_*` values) and `ci_secrets` | One client build and image per app |

How the prepare jobs use it:

```bash
jq '.server.pins' build-profile.json > pins.json
jq '.server.catalogues.modules // []' build-profile.json > src/modules/available-private.json
jq '.server.catalogues.clients // []' build-profile.json > src/data/clientConfigs/available-private.json
jq '.server.catalogues.plugins // []' build-profile.json > "$REACTORY_DATA/plugins/available-private.json"
REACTORY_GITHUB_ORG=<build org> bin/install-modules.sh --pins pins.json --https \
  --enabled "$(jq -r '.server.config' build-profile.json)"

# client, for each app: one KEY=value line per value, then one per CI secret
jq -r --arg app "$APP" '.client.apps[$app].values | to_entries[] | "\(.key)=\(.value)"' \
  build-profile.json > "config/env/$APP/.env.$ENV"
```

- **One plugin folder.** `install-modules.sh` installs plugins into `$REACTORY_PLUGINS` when it is
  set and into `$REACTORY_DATA/plugins` otherwise, and reads the plugin catalogues from there. CI sets
  neither to anything but the `reactory-data` checkout it builds from.
- **Pinned, in the build org.** Every pin is a full commit. URLs in the upstream organisation are
  moved to the build org, as `REACTORY_GITHUB_ORG` does, so every pinned repository must be
  mirrored there.
- **What is pinned is what is enabled.** `reactory-core` and the `reactory` client config are part
  of the server repository and are never pinned; they are always enabled.
- **No secrets.** Names that look like credentials (`PASSWORD`, `SECRET`, `TOKEN` and the like) are
  refused in `values` and `build_env`. A client value that must stay out of git goes in
  `ci_secrets`, which names the CI secret that holds it. It is public once compiled in.
- **The server must agree.** A tenant's public key and anonymous user are settings the server reads
  from its environment (`<KEY>_CLIENT_PUBLIC_KEY`, `<KEY>_ANONUSER_EMAIL`, `<KEY>_ANONUSER_PASSWORD`,
  or the `REACTORY_APPLICATION_ANONUSER_*` fallbacks). The client app compiles the same values in, so
  the GitOps repo sets them to what the build profile says.

To change it: `bin/reactory-repos build-profile pin` moves pins to the head of each repository's
default branch (`-n` to see what would move, `--only <key>` for one). `build-profile check` confirms
that the file is valid and that every commit exists in the build org, and lists the pins that are
behind. For each pin in a repository mirrored from upstream, it also warns when the mirror does not
contain upstream's default-branch head commit: the pin may be the head of the mirror's `main` while
that branch holds no module code at all, because the mirror is behind upstream or was created and
never imported. `sync` (or `bootstrap`) brings the mirror level before `pin`. Then a PR in the
enterprise config repo, and a manual run of the CI workflows (section 7).

## 3. What goes into the server image

```mermaid
flowchart TB
    SRC["Checked out at the build profile's pins<br/>• reactory-express-server + config/reactory<br/>• src/modules/*: enabled modules<br/>• src/data/clientConfigs/*: client configs<br/>• reactory-data: themes, content, i18n, fonts"]
    GEN["Written from the build profile<br/>• enabled module and client lists<br/>• build env file, no secrets"]
    CORE["reactory-client-core<br/>plugin repo, at its pin"] -->|yarn rollup| COREOUT["client-core bundle<br/>in reactory-data/plugins"]

    SRC --> BUILD
    GEN --> BUILD
    COREOUT --> BUILD

    BUILD["bin/build.sh &lt;cfg&gt; &lt;env&gt;<br/>generate imports, babel compile,<br/>compile form widget bundles,<br/>package i18n, copy modules<br/>and the curated data folder"]
    BUILD --> TAR["build/server/&lt;cfg&gt;/<br/>&lt;cfg&gt;-server-&lt;env&gt;-&lt;version&gt;.tar.gz<br/>app/ bin/ lib/ data/<br/>package.json yarn.lock"]
    TAR --> DF["config/reactory/Dockerfile<br/>extract, install production<br/>dependencies, Chromium"]
    DF --> IMAGE["Server image<br/>app: /reactory/reactory-express-server<br/>seed data and plugins: /reactory/reactory-data<br/>no .env, non-root user"]
```

`bin/build.sh` already curates the data folder: it takes the compiled plugins, themes, content,
i18n, fonts, profiles and wordnet from `reactory-data`, not the whole repository. It compiles the
form widget bundles into `plugins/__runtime__/lib` and copies the client-core bundle from
`plugins/reactory-client-core/lib`, so the prepare job builds that bundle into the `reactory-data`
checkout first. Modules can add
their own steps with `build/pre-build.sh`, `build/post-build.sh` and `build/build.rsync`.

## 4. Server pipeline

```mermaid
flowchart LR
    T(["PR, push to the<br/>default branch,<br/>or manual run"])

    subgraph prep["Prepare job"]
        direction TB
        P1["Mint a read-only token<br/>for the repos in the build profile"]
        P2["Check out the server<br/>and config/reactory"]
        P3["Check out modules, client configs,<br/>reactory-data, client-core plugin<br/>at their pins"]
        P4["Write the enabled lists<br/>and the build env file"]
        P5["yarn install --immutable"]
        P6["Build the client-core plugin"]
        P7["bin/build.sh &lt;cfg&gt; &lt;env&gt;<br/>INCLUDE_ENV=false<br/>includes the form widget compile"]
        P8["Archive the build output"]
        P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8
    end

    subgraph img["Image job"]
        direction TB
        I1["Restore the build output"]
        I2["docker build<br/>config/reactory/Dockerfile"]
        I3["Dockerfile policy, image scan"]
        I4{"Default branch?"}
        I5["Push &lt;version&gt;-&lt;sha7&gt;-&lt;UTC timestamp&gt;"]
        I6["Report on the PR, no push"]
        I1 --> I2 --> I3 --> I4
        I4 -->|yes| I5
        I4 -->|no| I6
    end

    T --> prep
    prep --> img
```

- The prepare job runs on a runner of the target architecture. The server installs native modules (sharp,
  canvas) and Chromium, which is slow and fragile under emulation.
- The form widget compile starts a server context. If it needs MongoDB or Redis, the prepare job
  gets service containers for them. It produces nothing when `NODE_ENV=production`, so the build
  env file sets another value.
- The image labels record the server commit and the build profile commit, so any image can be
  traced back to its inputs.

## 5. Client pipeline

One image per client app. The client is the same code for every app; the app's build values make
it a different app.

```mermaid
flowchart LR
    BP["Build profile<br/>apps: key, env,<br/>REACT_APP_* values"] --> MX

    subgraph MX["For each client app"]
        C1["Check out reactory-pwa-client<br/>with its plugin submodules"]
        C2["Write config/env/&lt;app&gt;/.env.&lt;env&gt;<br/>from the build profile"]
        C3["bin/build.sh &lt;app&gt; &lt;env&gt;<br/>static files in build/&lt;app&gt;/&lt;env&gt;"]
        C4["docker build<br/>root Dockerfile, nginx unprivileged, port 8080"]
        C5["Push &lt;client image&gt;-&lt;app&gt;"]
        C1 --> C2 --> C3 --> C4 --> C5
    end
```

- Today the server writes the client env files from its database at start-up. A CI build has no
  database, so the build profile holds the values instead.
- `src/app/constants.ts` reads every `REACT_APP_*` variable into the bundle. The values are public
  by construction: API and CDN addresses, client key, title, theme.
- A change to the API host needs new client images, because the address is compiled in.

## 6. Plugins and the CDN

The server serves `/cdn/*` from its data folder (`APP_DATA_ROOT`). Two kinds of client-side
plugin end up there, and both are built by the server pipeline and shipped inside the server image.

```mermaid
flowchart TB
    subgraph build["Server pipeline"]
        CR["reactory-client-core repo"] -->|yarn rollup| CRB["reactory.client.core.js"]
        FM["Form definitions in<br/>the enabled modules"] -->|compile-form-modules.ts| FMB["form widget bundles<br/>&lt;widget&gt;.min.js"]
    end

    subgraph image["Server image"]
        IP["/reactory/reactory-data/plugins<br/>client-core bundle<br/>form widget bundles"]
    end

    subgraph pod["Server pod start"]
        INIT["Init container<br/>plugins: overwrite with the image's files<br/>everything else: copy only what is missing"]
        VOL[("Data volume<br/>APP_DATA_ROOT")]
    end

    CRB --> IP
    FMB --> IP
    IP --> INIT --> VOL
    VOL -->|/cdn/plugins/...| BROWSER["Client apps in the browser<br/>load plugins at run time"]
```

- **Plugins are refreshed on every start.** The data volume outlives the pod, so a copy that only
  fills gaps would keep serving the previous release's bundles. Files the image does not ship
  (plugins installed at run time) are kept.
- **Everything else is seeded once.** Uploads, generated files and content edited in the running
  server stay as they are.
- Deploying a plugin change means building a new server image. There is no separate plugin
  release.

## 7. Release and deployment

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant Up as Upstream
    participant Mir as Mirror and its CI
    participant Reg as Registry
    participant Ops as GitOps repo
    participant K as Cluster

    Dev->>Up: PR, review, merge
    Dev->>Mir: sync PR (merge)
    Mir->>Mir: CI: build, scan
    Dev->>Mir: merge
    Mir->>Reg: CI: push tag
    Dev->>Ops: PR: new tag
    Note over Dev,Ops: later: a deploy command<br/>on the PR does this
    Dev->>Ops: merge
    Ops->>K: GitOps sync
    K->>K: replace the server pod
    K->>K: refresh plugins,<br/>migrate, ready
```

- A change to the build profile (a module pin, a client app) does not touch the mirror. It
  needs a manual run of the server or client workflow.
- With one server pod and a `ReadWriteOnce` data volume, the server uses the Recreate strategy:
  there is a short outage on each deploy. Running several pods needs shared storage and the
  checks in the enterprise's requirements document.

## 8. Running

```mermaid
flowchart LR
    U(["Users"]) --> ING["Ingress"]
    ING -->|app hosts| CL["Client app pods<br/>static files"]
    ING -->|API host| SV["Server pod"]
    SV --> VOL[("Data volume<br/>/cdn, uploads")]
    SV --> MG[("MongoDB")]
    SV --> RD[("Redis")]
    SV --> MS[("Meilisearch")]
    SV --> PG[("PostgreSQL")]
    SEC["Secret store"] -->|external secrets| SV
    CM["Config map<br/>non-secret settings"] --> SV
```

Where each store runs (pods or managed services), the hosts and the egress rules are the
enterprise's choice, recorded in its own docs.

## 9. What changes, in order

| Step | Where | Change | Why |
|---|---|---|---|
| 1 | Server, upstream | `bin/build.sh` stops at the first failure, runs its helper scripts with bash and finds `env-cmd` through Yarn | A failed step today still produces a green build and an image with no server code |
| 1 | Server, upstream | `INCLUDE_ENV` can be switched off, and CI switches it off | The build copies `.env` into the image today |
| 1 | Server, upstream | `bin/run.sh` starts the server when there is no `.env` | Without one, it hands `env-cmd` no file and `env-cmd` stops: an image that gets its settings from its environment cannot start |
| 1 | Server, upstream | A non-interactive way to check out modules and client configs from a pinned list | `bin/install.sh` asks questions and clones the tip of each default branch |
| 1 | Server, upstream | `bin/build-image.sh` works with Docker as well as Podman | It checks the result with a Podman-only command |
| 1 | Devops, upstream | The Dockerfile runs as a non-root user, has a start command and a health check, and keeps one copy of the data folder | Container policies reject root images without a health check; the data is copied twice today |
| 1 | Server, upstream | The build smoke test fails when the build fails | It passes today while producing an image without compiled code |
| 1 | Client, upstream | A per-app build from env values that CI writes | The env files are generated by a running server today |
| 2 | Enterprise config repo | The build profile (section 2), with an example in `templates/enterprise/` and `bin/reactory-repos build-profile check \| pin` | One place for pins and client app values |
| 3 | Mirror repos | The server and client CI workflows | Publish the images |
| 4 | GitOps repo | Plugin refresh in the server's init container, real image tags | Section 6 |

Step 1 lands upstream first and reaches the mirrors by merge. Nothing in it names an enterprise.

## 10. Open questions

- Does the form widget compile need a database or Redis? If it does, the prepare job gets service
  containers; if not, nothing more is needed.
- Can the GitHub App that the CI workflows use read every repository the build profile names?
  The token is minted for exactly those repositories.
- Client plugins that exist only on a developer machine are not in any image until they are in
  git.
