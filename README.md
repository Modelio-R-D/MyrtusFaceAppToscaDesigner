# MYRTUS Face Application: a TOSCA Designer example

This repository is a [Modelio](https://github.com/ModelioOpenSource/Modelio) project. It models the **MYRTUS Face
Application** in TOSCA with [TOSCA Designer](https://github.com/Modelio-R-D/ToscaDesigner).

Use it as learning material. It is small enough to read in a few minutes, and it uses the main TOSCA concepts:
node types, node templates, properties, requirements, capabilities, relationships and deployment artifacts. It
exports to a CSAR file that a TOSCA orchestrator can read.

| | |
| --- | --- |
| Modelio | Open Source 5.4.1 |
| TOSCA Designer | 0.6.01 (included in the project) |
| TOSCA output | TOSCA Simple Profile in YAML 1.3 (2.0 on request) |
| Other MYRTUS use cases | [Mobility (SafeTraffic)](https://github.com/Modelio-R-D/SafeTraffic_TNO_02052025), [Healthcare](https://github.com/Modelio-R-D/Myrtus-Healthcare-Use-Case) |

New to TOSCA Designer? Do the tutorial
[Your first topology](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Usage.md#your-first-topology)
first, then come back here: this model is the next step.

## Contents

- [The application](#the-application)
- [Open the project](#open-the-project)
- [A tour of the Modelio window](#a-tour-of-the-modelio-window)
- [Step 1: the node types](#step-1-the-node-types)
- [Step 2: the topology](#step-2-the-topology)
- [Step 3: from the diagrams to TOSCA YAML](#step-3-from-the-diagrams-to-tosca-yaml)
- [Step 4: export the CSAR](#step-4-export-the-csar)
- [Try it yourself](#try-it-yourself)
- [Repository structure](#repository-structure)
- [License](#license)

## The application

A camera streams video, a face detection service finds the faces in it, and an HTTPS proxy publishes both services.
All three run as Docker containers on one edge workstation:

| Component | What it does | Docker image |
| --- | --- | --- |
| Camera feed | streams the camera video | `ci.hesi.energy:5000/myrtus/examples/myrtusface/camera_feed:web` |
| Face detection | detects faces in the video | `thebigpotatoe/face-recognition-docker` |
| Proxy | serves both over HTTPS, port 443 | `nginx:alpine` |
| Workstation | the edge machine that hosts the three containers | (hardware) |

## Open the project

1. Install Modelio Open Source 5.4.1: see
   [TOSCA Designer installation](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Installation.md#downloads).
   You do not need to install TOSCA Designer: the project brings its own copy (in `data/backups/modules`), and
   Modelio loads it when it opens the project.
2. Clone this repository into your Modelio workspace folder (by default `modelio/workspace` in your home folder):

   ```sh
   cd ~/modelio/workspace
   git clone https://github.com/Modelio-R-D/MyrtusFaceAppToscaDesigner.git
   ```

3. Start Modelio. **MYRTUS Face Application** is listed in the workspace: double-click it to open it. If Modelio was
   already running, use **File > Switch workspace** on the same folder, or restart it.

If Modelio cannot open the project and reports an index error (for example "page header magic not OK"), close
Modelio, delete the `.runtime` folder and every `.index` folder under `data`, and open the project again. They are
caches: Modelio rebuilds them.

## A tour of the Modelio window

![The Modelio window on the topology diagram, with the proxy selected](docs/images/ui-face-application-topology.png)

The window has four areas you will use all the time:

- **The model browser** (left) shows the model as a tree. The TOSCA model is the package
  `example.eu.myrtus.nodetypes` (blue icon), in `MYRTUS_FaceApplication`. Its name is the TOSCA namespace of what
  it contains:
  - the node types, such as `MyrtusProxy` (T icon);
  - the topology, `Face_Application`, with its four node templates;
  - the three diagrams, at the bottom.

  Below the project, the model components hold the types the model uses:
  - `ToscaLibrary` holds the TOSCA normative types (`tosca.nodes.Compute`...);
  - `MyrtusNodeTypes` holds the MYRTUS node types (`MyrtusSWComponent`, `MyrtusCompute`...).
- **The diagram** (center) shows the open diagram. Each tab is a diagram.
- **The palette** (between the browser and the diagram) holds the tools to create elements. Its sections depend on
  the diagram: on a topology, **Templates** (node and relationship templates), **Artifacts**, **Requirement**,
  **Attributes** (properties) and **Capabilities**.
- **The TOSCA Properties view** (bottom) shows the TOSCA fields of the selected element. Here the proxy,
  `Myrtus_Proxy_0`, is selected: you can see its instance counts, its requirements and its **Node Type**,
  `MyrtusProxy`. To change a field that takes a model element, click its value and press **Ctrl+Space**: Modelio
  lists the elements it accepts.

## Step 1: the node types

A **node type** is a reusable kind of component: it says which properties a component of that kind has, what it
needs from others (its **requirements**), and what it offers to them (its **capabilities**). The diagram
**Face_Application node types** shows the three node types of this application:

![The node types diagram](docs/images/face-application-node-types.png)

| Node type | Requirement (needs) | Capability (offers) |
| --- | --- | --- |
| `MyrtusProxy` | `egress`: the services it forwards to | `MyrtusProxy.WebService`: the HTTPS endpoint |
| `MyrtusCameraFeed` | `faceDetectionService` | `CameraFeed.WebService`: the video stream |
| `MyrtusFaceDetectionService` | (none) | `FaceDetectionService` |

None of them starts from scratch. Each one is **derived from** `MyrtusSWComponent`, the MYRTUS node type for
containerized software. It inherits the `docker_image` property and the `host` requirement from it. Select a node
type to see what it derives from:

![The TOSCA Properties view of MyrtusCameraFeed: Derived From MyrtusSWComponent](docs/images/ui-face-application-node-types.png)

This is the usual way to work: start from a MYRTUS node type, or a TOSCA normative one, and add only what is
specific to your component. The MYRTUS node types are described in
[MYRTUS TOSCA node types](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/TOSCA-Node-Types.md).

## Step 2: the topology

A **topology template** describes one deployment. Each box in it is a **node template**: one concrete component,
of a given node type, with values for its properties. The diagram **Face_Application topology** shows the whole
application:

![The topology diagram](docs/images/face-application-topology.png)

How to read it:

- **Four node templates.** `Myrtus_Proxy_0`, `MyrtusCameraFeed_0`, `MyrtusFaceDetectionService_0` and
  `Myrtus_Workstation_1`. The workstation's node type is `MyrtusCompute`, from the MYRTUS node types, and its
  `edge_zone` property says that it is at the edge.
- **Property values.** Lines marked with a **P** icon are TOSCA properties, such as `docker_image` and `port`.
  Lines marked with an **M** icon are metadata, such as `displayName`, the name a dashboard shows.
- **Relationships.** The arrows are relationship templates:
  - `con_HostedOn_0`, `_1` and `_2` (**HostedOn**) put each container on the workstation;
  - `con_ConnectsTo_0` and `_1` (**ConnectsTo**) connect the proxy to the two services it publishes.
- **Requirements.** The **Requirements** box in each node template lists the requirements this template fills in.
  The proxy fills in `host`, and `egress` twice (`egress1`, `egress2`), once for each service it forwards to.
- **Deployment artifacts.** The proxy also has a **Deployment Artifacts** box. It holds the files the container
  needs: its nginx configuration (`nginx.conf`) and its TLS certificate and key (`fullchain.pem`, `key`). The model
  gives each file's location and where it goes in the container (its deploy path), but not its content: see
  [Step 4](#step-4-export-the-csar).

The third diagram, **FaceApplication service template**, holds only the service template that contains the
topology.

## Step 3: from the diagrams to TOSCA YAML

TOSCA Designer turns the model into TOSCA YAML. Each diagram element becomes a piece of YAML:

| In the diagram | In the TOSCA YAML |
| --- | --- |
| a node type (T icon) | an entry under `node_types`, in its own file |
| its **Derived From** | `derived_from` |
| a requirement / a capability of a node type | an entry under `requirements` / `capabilities` |
| a node template | an entry under `node_templates`, with its node type as `type` |
| a property (P icon) | an entry under `properties` |
| a metadata line (M icon) | an entry under `metadata` |
| a relationship template | a requirement of its **source** node template, plus an entry under `relationship_templates` |
| a deployment artifact | an entry under `artifacts` |

Here is the node type `MyrtusProxy` (file `_definitions/MyrtusProxy.tosca` in the CSAR):

```yaml
node_types:
  example.eu.myrtus.nodetypes.MyrtusProxy:
    derived_from: eu.myrtus.MyrtusSWComponent
    properties:
      port:
        type: integer
        description: "Port on which the proxy serves HTTPS."
    requirements:
      - egress:
          capability: tosca.capabilities.Endpoint
          node: eu.myrtus.MyrtusSWComponent
          relationship: tosca.relationships.ConnectsTo
          occurrences: [ 0, UNBOUNDED ]
    capabilities:
      MyrtusProxy.WebService:
        occurrences: [ 1, UNBOUNDED ]
        type: tosca.capabilities.Endpoint
```

And the proxy node template, in the topology (file `_definitions/Face_Application.tosca`):

```yaml
    Myrtus_Proxy_0:
      type: example.eu.myrtus.nodetypes.MyrtusProxy
      metadata:
        displayName: "Proxy"
      properties:
        docker_image: "nginx:alpine"
        port: "443"
      requirements:
        - egress1:
            node: MyrtusCameraFeed_0
            relationship: con_ConnectsTo_0
            capability: CameraFeed.WebService
        - egress2:
            node: MyrtusFaceDetectionService_0
            relationship: con_ConnectsTo_1
            capability: FaceDetectionService
        - host:
            node: Myrtus_Workstation_1
            relationship: con_HostedOn_2
            capability: host
      artifacts:
        nginx.conf:
          type:
          deploy_path: /etc/nginx/conf.d/default.conf
          file: /servicetemplates/example.eu.myrtus.servicetemplates/MyrtusFace_Application_w1-wip2/files/MyrtusProxy_w1-wip1_0/nginx.conf/nginx.conf
        # fullchain.pem and key follow the same pattern
```

Compare the two: each arrow that leaves the proxy in the diagram is one entry under `requirements`. Each entry
names the target node template, the relationship template, and the target's capability that it uses.

## Step 4: export the CSAR

A **CSAR** (Cloud Service ARchive) is the zip file that TOSCA orchestrators take as input.

1. In the model browser, right-click the TOSCA model package `example.eu.myrtus.nodetypes` and choose
   **TOSCA Designer > Export**.
2. Choose a folder and a file name ending in `.csar`, and click **Save**.

The CSAR holds:

- `TOSCA-Metadata/TOSCA.meta`, which describes the archive;
- `_definitions/`, with the topology (`Face_Application.tosca`) and one file per node type it uses. These include
  the MYRTUS types the application types derive from (`MyrtusSWComponent`, `MyrtusCompute`...), so the CSAR is
  self-contained;
- an empty placeholder for `nginx.conf` (see below).

**What the deployer completes.** The model names the proxy's three files but does not contain them, because they
depend on the place where the application is deployed. The export message lists them under
**To complete before deployment**:

- `nginx.conf` belongs inside the CSAR. TOSCA Designer writes an empty placeholder at the path the model gives:
  replace it with the real configuration before deploying.
- `fullchain.pem` and `key` are files on the target host (`/home/hesi/cert/...`): make sure that the host provides
  them.

**Problems.** For this model, the export also reports that the three artifacts have **no type**, and suggests a fix
(set a type such as `tosca.artifacts.File`). The CSAR is written all the same. Fixing them is the first exercise
below.

## Try it yourself

1. **Clear the export problems.** Select each deployment artifact of the proxy, set its type to
   `tosca.artifacts.File` in the TOSCA Properties view, and export again: the message is now **Success**, with
   the list of files to complete.
2. **Change a property.** Change the proxy's `port` to `8443`. Export, and find the new value in
   `Face_Application.tosca`.
3. **Add a component.** Add a node template `Database_0` of type `MyrtusSWComponent`, with a `docker_image`
   property (`postgres:16`), hosted on the workstation (**HostedOn**). The face detection service connects to it
   (**ConnectsTo**). Export, and check that `Database_0` has a `host` requirement.
4. **Audit the topology.** Right-click `example.eu.myrtus.nodetypes` and choose **TOSCA Designer > Audit topology**. The
   report lists architectural risks. With no hardware details on the workstation, it has few findings.
5. **Export TOSCA 2.0.** In **Configuration > Modules**, set the TOSCA Designer parameter **Target TOSCA version**
   to `2.0`, export, and compare the two topology files. See
   [Choosing the TOSCA version](https://github.com/Modelio-R-D/ToscaDesigner/blob/main/docs/Usage.md#choosing-the-tosca-version).

Undo your changes before you pull a newer version of this repository, or work on a branch.

## Repository structure

```
.
├── project.conf                     the Modelio project descriptor
├── docs/images/                     the pictures of this page
└── data/
    ├── fragments/
    │   ├── MYRTUS Face Application/ the model (.exml files)
    │   ├── MyrtusNodeTypes 2.0.00/  the MYRTUS node types
    │   ├── ToscaLibrary 0.0.05/     the TOSCA normative types
    │   └── ToscaDesigner/           the module's own model content
    ├── backups/modules/             the modules the project uses (TOSCA Designer, ScriptServer)
    └── .config/                     diagram styles and themes
```

Edit the model in Modelio, not the `.exml` files: they are Modelio's own XML format. `project.conf` contains paths
from the machine where the project was last saved; Modelio resolves them again on yours.

## License

GNU General Public License v3.0: see [LICENSE](LICENSE).

This work is part of the [MYRTUS Horizon Europe project](https://myrtus-project.eu/) (Grant No. 101135183).
