---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - business-development>sap-business-ai-platform
  - sap-cloud-application-programming-model
time: 25
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
requires:
  - authoring-starter-template
---

# Embed Interactive SAP Business AI Platform Playgrounds (`:::playground`)
<!-- description -->Learn how to embed client-side WebAssembly playgrounds for SAP CAP, CAP REPL, Python & interactive Jupyter Notebooks, the SAP Business AI Platform Simulator & CLI Terminal, and Virtual Platform Mesh using the `:::playground` directive.

## You will learn
- How `:::playground` selects between the four SAP Business AI Platform runtimes (`cap`, `python`, `platform`, `mesh`) and four UI modes (`standard`, `notebook`, `terminal`, `repl`)
- How to embed runnable SAP CAP OData V4 sandboxes (`request="..."`, `persona="..."`) and an interactive CAP REPL (`mode="repl"`)
- How to embed Python scripts and interactive Jupyter Notebooks (`mode="notebook"`) using `# %%` cell markers, `.ipynb` JSON, or multi-fence blocks
- How to embed the SAP Business AI Platform Simulator (`mta.yaml`, `xs-app.json`, `xs-security.json`) and Interactive CLI Terminal (`mode="terminal"`)
- How to compose multi-runtime Virtual Platform Mesh hop traces (`runtime="mesh"`) and link learners to `/platform-playground/`

## Prerequisites
- Familiarity with `parser: v2` tutorial Markdown and directive syntax (see :tutorial[authoring-starter-template])
- A modern browser with WebAssembly enabled to run the embedded playgrounds in each step

---

### Choose runtimes, modes, and auto-detection rules {time=4m}

The same `:::playground` container directive that powers ABAP Cloud sandboxes (see :tutorial[directive-abap-playground]) also powers the multi-runtime **SAP Business AI Platform Playground** (`sap-platform-wasm`), running 100% client-side in pure-Rust WebAssembly with zero cloud account or local CLI setup.

Use the filterable reference table below to pick the right `runtime` and `mode` for your tutorial step:

| `runtime` | `mode` | Inline Experience | Key Attributes |
| --- | --- | --- | --- |
| `cap` | `standard` | Editable CDS/JS/CSV tabs, HTTP method/path/body bar, Persona selector, **Run OData Request (F9)**, **Compile CDS (SQL/EDMX)** | `title`, `request`, `persona` |
| `cap` | `repl` | Interactive `cds >` REPL with starter chips, `Tab` completion, history, and collapsible Workspace Files drawer | `title`, `mode="repl"`, `persona` |
| `python` | `standard` | Editable Python 3 tabs with SAP HANA Cloud (`hdbcli`), `hana_ml`, and Generative AI Hub shims | `title`, `persona` |
| `python` | `notebook` | Jupyter Notebook cell stack (:kbd[Shift+Enter], **Run All**, **Reset Kernel**, **+ Code Cell**, DataFrame tables & inline SVG charts) | `title`, `mode="notebook"` *(or auto-detected)* |
| `platform` | `standard` | Editable `mta.yaml` / `xs-app.json` / `xs-security.json` / `commands.sh` tabs, **Run CLI (F9)**, **Test AppRouter Route**, **Lint mta.yaml** | `title`, `command`, `request`, `persona` |
| `platform` | `terminal` | Stateful dark CLI shell (`btp`, `cf`, `mbt`, `kubectl`, `aem`, `hana-cli`, `curl`, `jq`, `cds repl`) with `Tab` autocomplete & starter chips | `title`, `mode="terminal"`, `command`, `persona` |
| `mesh` | `standard` | Multi-runtime workspace tracing AppRouter → OAuth 2.0 → Destination → CAP → Python AI / ABAP with a visual **Platform Mesh Hop Trace** | `title`, `request`, `persona` |
{.sortable .filterable}

Know the build-time auto-detection rules so your blocks always hydrate with the UI you expect:

1. **Explicit attributes always win:** Setting `runtime="cap"` or `mode="standard"` overrides every heuristic.
2. **Mixed runtimes upgrade to `mesh`:** Combining files from two runtimes (such as `srv/service.cds` + `xs-app.json`, or `db/schema.cds` + `ai_worker.py`) automatically sets `runtime="mesh"`.
3. **Notebooks auto-detect:** Any `.ipynb` / `ipynb` / `notebook` fence, or a Python file with two or more `# %%` cell markers, automatically sets `mode="notebook"` (pass `mode="standard"` to keep it in a single code editor).
4. **Always specify bracketed filenames** (for example, ```` ```cds [db/schema.cds] ```` or ```` ```json [xs-app.json] ````) in multi-file workspaces.

### Embed a CAP OData V4 playground and interactive CAP REPL {time=6m}

For **SAP Cloud Application Programming Model (CAP)** tutorials, wrap your CDS schema, service definition, optional Node.js/TypeScript handlers (`cds.service.impl`, `ApplicationService`), and CSV seed files inside `:::playground{runtime="cap" ...}`.

- Set `request="GET /odata/v4/catalog/Books?$top=3"` to pre-fill the HTTP method and OData V4 path (`GET`, `POST`, `PATCH`, `PUT`, `DELETE`).
- Set `persona="admin"` (or `developer`, `viewer`, `anonymous`) to control the caller's simulated JWT roles for `@requires` and `@restrict` checks.
- Learners can click :ui[Compile CDS (SQL/EDMX)]{type=button} to inspect generated SQLite DDL, SAP HANA Cloud DDL, OData V4 `$metadata` EDMX, and compiled CSN JSON.

Try both :ui[Run OData Request (F9)]{type=button} and :ui[Compile CDS (SQL/EDMX)]{type=button} on this live CAP Bookshop playground:

:::playground{runtime="cap" title="CAP Bookshop OData V4" request="GET /odata/v4/catalog/Books?$top=3" persona="viewer"}
```cds [db/schema.cds]
namespace my.bookshop;

entity Books {
  key ID    : Integer;
      title : String(111);
      stock : Integer;
      price : Decimal(9, 2);
}
```

```cds [srv/service.cds]
using { my.bookshop as db } from '../db/schema';

service CatalogService {
  @readonly entity Books as projection on db.Books;
}
```

```csv [db/data/my.bookshop-Books.csv]
ID,title,stock,price
1,Clean Core with CAP,12,42.00
2,SAP HANA Cloud Vector Search,8,49.50
3,Event-Driven Extensions on SAP Platform,15,38.00
```
:::

> [!RESULT]
> :ui[Run OData Request (F9)]{type=button} returns `HTTP 200` with a 3-row table and expandable raw OData V4 JSON. :ui[Compile CDS (SQL/EDMX)]{type=button} shows SQLite DDL, SAP HANA Cloud DDL, EDMX `$metadata`, and CSN.

To let learners experiment with ad-hoc CQL expressions interactively, add `mode="repl"`. Click any starter chip below or type `SELECT.from("Books")` at the `cds >` prompt:

:::playground{runtime="cap" mode="repl" title="CAP Interactive REPL"}
```cds [db/schema.cds]
namespace my.bookshop;

entity Books {
  key ID    : Integer;
      title : String(111);
      stock : Integer;
}
```

```csv [db/data/my.bookshop-Books.csv]
ID,title,stock
1,Clean Core with CAP,12
2,SAP HANA Cloud Vector Search,8
```
:::

> [!TIP]
> Need to demonstrate **SAP Fiori Elements** UI annotations (`@UI.HeaderInfo`, `@UI.LineItem`, `@UI.SelectionFields`, `@UI.Facets`, `@UI.Chart`) or automated `cds.test()` suites? Learners can click :ui[Open in Full SAP Business AI Platform Playground ↗]{type=button} to open the **Live UI5/Fiori Preview** and **Run Tests (`cds.test`)** tabs in `/platform-playground/`.

### Embed Python and interactive Jupyter Notebooks {time=5m}

Use `runtime="python"` to teach **SAP HANA Cloud** (`hdbcli.dbapi` SQL, Vector Engine `TO_REAL_VECTOR` / `COSINE_SIMILARITY` / `L2DISTANCE`, and Knowledge Graph `SYS.SPARQL_EXECUTE` / `SPARQL_TABLE`), `hana_ml` (`DataFrame`, `UnifiedReport`, `RDTClassifier`), and **SAP AI Core / Generative AI Hub** (`gen_ai_hub`, CrewAI, LangGraph, SAP RPT-1, A2A) without external credentials.

You can author an interactive **Jupyter Notebook (`mode="notebook"`)** in three ways:

1. **Percent-format Python file (recommended):** Separate cells with `# %%` and `# %% [markdown]` inside one `python` fence. Two or more `# %%` cells automatically trigger `mode="notebook"`.
2. **Multi-fence Markdown + Python blocks:** Add `mode="notebook"` explicitly and alternate ```` ```markdown ```` and ```` ```python ```` fences. Extra `.csv` or `.json` fences become support files accessible via `open()`.
3. **Standard `.ipynb` JSON:** Paste an `nbformat: 4` document inside a ```` ```ipynb [analysis.ipynb] ```` or ```` ```notebook ```` fence (auto-detects `mode="notebook"`).

Click :ui[▶ Run All]{type=button} — or focus any code cell and press :kbd[Shift+Enter] — in the live percent-format notebook below:

:::playground{title="SAP HANA Cloud Flight Analytics Notebook"}
```python [flight_notebook.py]
# %% [markdown]
# ## SAP HANA Cloud Flight Summary
# Query the in-memory `/DMO/FLIGHT` table using the `hdbcli` mock shim. Press **Shift+Enter** to run cell by cell.

# %%
from hdbcli import dbapi

conn = dbapi.connect(address="sandbox.hanacloud.ondemand.com", port=443)
cur = conn.cursor()
cur.execute(
    "SELECT CARRIER_ID, COUNT(*) AS FLIGHT_COUNT, AVG(PRICE) AS AVG_PRICE "
    "FROM /DMO/FLIGHT GROUP BY CARRIER_ID ORDER BY AVG_PRICE DESC"
)
rows = cur.fetchall()
print(f"Found {len(rows)} carriers in /DMO/FLIGHT")

# %%
for carrier, count, avg_price in rows:
    print(f"{carrier}: {count} flights (avg fare {avg_price:.2f})")
```
:::

> [!RESULT]
> Each executed cell displays its execution counter (`[1]`, `[2]`) and prints `Found 3 carriers in /DMO/FLIGHT` followed by the average fares for `SQ`, `UA`, and `LH`. Re-running an earlier cell automatically clears stale outputs on downstream cells.

### Embed the Platform Simulator and Interactive CLI Terminal {time=5m}

Use `runtime="platform"` to teach **SAP Business AI Platform** operations — account topology (`btp`), **Cloud Foundry runtime on SAP platform** (`cf`), **Kyma runtime on SAP platform** (`kubectl`), Multi-Target Applications (`mta.yaml`, `mbt build`), Application Router (`xs-app.json`), **OAuth 2.0 service on SAP platform** (`xs-security.json`), Event Mesh (`aem`), `hana-cli`, `curl`, and built-in `jq` pipes.

- **`mode="standard"`** gives learners editable config tabs (`mta.yaml`, `xs-app.json`, `xs-security.json`, `commands.sh`) with dedicated :ui[Run CLI (F9)]{type=button}, :ui[Test AppRouter Route]{type=button}, and :ui[Lint mta.yaml]{type=button} buttons.
- **`mode="terminal"`** renders a stateful interactive shell with clickable starter command chips (sourced from `command="..."` and any `.sh` fence), :kbd[Tab] autocomplete, :kbd[Up] / :kbd[Down] history, :kbd[Ctrl+L] clear, seamless `cds repl` / `.exit` switching, and a collapsible **Workspace Files** drawer for any non-shell config files.

Click the starter command chips below — or type your own `btp`, `cf`, or `mbt build` command and press :kbd[Enter] — in the live CLI terminal:

:::playground{runtime="platform" mode="terminal" title="Interactive SAP Business AI Platform CLI" command="btp --format json list accounts/subaccount | jq '.subaccounts[].displayName'"}
```sh [commands.sh]
btp --format json list accounts/subaccount | jq '.subaccounts[].displayName'
cf apps
cf services
mbt build
```

```yaml [mta.yaml]
_schema-version: "3.1"
ID: bookshop-mta
version: 1.0.0
modules:
  - name: bookshop-srv
    type: nodejs
    path: gen/srv
    build-parameters:
      builder: npm-ci
    requires:
      - name: bookshop-auth
resources:
  - name: bookshop-auth
    type: org.cloudfoundry.managed-service
    parameters:
      service: xsuaa
      service-plan: application
```
:::

> [!RESULT]
> Running the `btp ... | jq` command prints `"Developer Sandbox (EU10)"`; `cf apps` and `cf services` display the pre-seeded Cloud Foundry space; and `mbt build` validates `mta.yaml` from the collapsible **Workspace Files** drawer and builds the simulated `.mtar` archive.

### Compose an end-to-end Virtual Platform Mesh and review sandbox limits {time=5m}

Use `runtime="mesh"` (or mix files across CAP, Platform config, and Python to auto-upgrade to `mesh`) when you want learners to trace a real HTTP request across multiple **SAP Business AI Platform** components — and see exactly how **Persona** changes authorization behavior. Pre-seeded destinations include `cap-bookshop` (pointing to your workspace CAP OData V4 service) and `abap-flight-rap` (pointing to `/DMO/FLIGHT`).

1. Click :ui[Run Mesh Request (F9)]{type=button} below with `Persona: admin` to trace `GET /api/catalog/Books` through **OAuth 2.0 service on SAP platform**, Application Router, **Destination service on SAP platform** (`cap-bookshop`), and the CAP OData V4 service.
2. Switch the Persona dropdown to `anonymous` and press :kbd[F9] again to observe the `401` guard right inside the **Platform Mesh Hop Trace**:

:::playground{runtime="mesh" title="AppRouter → OAuth 2.0 → CAP Mesh Trace" request="GET /api/catalog/Books" persona="admin"}
```json [xs-app.json]
{
  "welcomeFile": "/index.html",
  "authenticationMethod": "route",
  "routes": [
    {
      "source": "^/api/(.*)$",
      "target": "/odata/v4/$1",
      "destination": "cap-bookshop",
      "authenticationType": "xsuaa",
      "scope": "$XSAPPNAME.Viewer"
    }
  ]
}
```

```json [xs-security.json]
{
  "xsappname": "bookshop-mesh",
  "tenant-mode": "dedicated",
  "scopes": [
    { "name": "$XSAPPNAME.Viewer", "description": "Read catalog books" }
  ],
  "role-templates": [
    { "name": "Viewer", "scope-references": ["$XSAPPNAME.Viewer"] }
  ]
}
```

```cds [db/schema.cds]
namespace my.bookshop;

entity Books {
  key ID    : Integer;
      title : String(111);
      stock : Integer;
}
```

```cds [srv/service.cds]
using { my.bookshop as db } from '../db/schema';

service CatalogService @(path: '/odata/v4/catalog', requires: 'authenticated-user') {
  @readonly entity Books as projection on db.Books;
}
```

```csv [db/data/my.bookshop-Books.csv]
ID,title,stock
1,Clean Core with CAP,12
2,SAP HANA Cloud Vector Search,8
```
:::

> [!RESULT]
> With `Persona: admin`, all **4 hops** in the **Platform Mesh Hop Trace** succeed (`OAuth 2.0` → `AppRouter` → `Destination service (cap-bookshop)` → `CAP Node.js Runtime`, `HTTP 200`) and the OData table lists both books. With `Persona: anonymous`, Application Router stops the request at Hop 2 with `HTTP 401` before it reaches CAP.

3. Keep these **compile-time sandbox ceilings** and authoring practices in mind before opening your pull request:
   - **Workspace limits:** Maximum **512 KiB** combined source across files and notebook cells, **200** notebook cells (`MAX_NOTEBOOK_CELLS`), **50** `$batch` sub-requests (nested `$batch` returns `HTTP 400`), **250** CLI history entries / **500** command steps (`jq` max depth `32`, max output `128 KiB`), and an **8,000-character** safe limit for compressed `#ws=z...` Share URLs (`1 MiB` decompression cap).
   - **Full Web IDE handoff:** Clicking :ui[Open in Full SAP Business AI Platform Playground ↗]{type=button} opens `/platform-playground/` with all 4 runtimes, 11+ CodeJam-aligned starters, **Live UI5 / Fiori Elements Preview**, **Event Mesh & MCP Gateway** tabs, and **Export `.zip`** for SAP Business Application Studio or VS Code.
   - **Pair with `rules.vr`:** Combine inline playgrounds with `[VALIDATE_N]` output checks or a capstone `[CODECHECK_N]` exercise — and remember that `:::playground` exports clean source code automatically to `/tutorials/<slug>.md`, `/tutorials/<slug>/skill`, and MCP tools.

> [!TIP]
> Authoring an ABAP Cloud, ABAP SQL, CDS View Entity, or Managed RAP tutorial? See :tutorial[directive-abap-playground], or read the full platform reference in `docs/authors/interactive-playgrounds.md`. Still deciding which mode fits your step? Try :ask[When should I use mode="notebook" versus mode="terminal" versus runtime="mesh" in a SAP Business AI Platform playground?].
