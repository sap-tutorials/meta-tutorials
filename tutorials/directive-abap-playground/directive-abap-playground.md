---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - technology-platform>sap-business-ai-platform--abap-environment
  - abap-development
time: 20
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
requires:
  - authoring-starter-template
---

# Embed Interactive ABAP Cloud and CDS Playgrounds (`:::playground`)
<!-- description -->Learn how to embed zero-backend, client-side WebAssembly ABAP Cloud, ABAP SQL, CDS View Entity, Managed RAP, and ABAP Unit playgrounds directly inside your tutorial steps using the `:::playground` directive.

## You will learn
- How to embed a zero-boilerplate ABAP Cloud Scratchpad playground with `:::playground`
- How to query the pre-seeded `/DMO/*` Flight Reference dataset and enable `F8` Data Preview with `entity="..."`
- How to author multi-file ABAP CDS View Entity, Managed RAP, and ABAP SQL playgrounds with bracketed AFF filenames
- How to run `FOR TESTING` ABAP Unit test classes inline with `unit=true`
- How learners transition from an inline playground to `/abap-playground/`, persistent cloud workspaces, and `rules.vr` validation

## Prerequisites
- Familiarity with `parser: v2` tutorial Markdown and directive syntax (see :tutorial[authoring-starter-template])
- A modern browser with WebAssembly enabled to test the live embedded playgrounds below

---

### Embed a zero-boilerplate ABAP Cloud Scratchpad playground {time=4m}

The `:::playground` container directive turns one or more fenced code blocks into an editable, runnable client-side WebAssembly sandbox — with zero backend infrastructure and zero trial-account setup required for your readers.

- **Instant zero-WASM syntax highlighting:** The editor renders with full ABAP, CDS, and BDEF highlighting immediately and only downloads the WebAssembly VM when the reader clicks :ui[Run (F9)]{type=button}, :ui[Data Preview (F8)]{type=button}, or :ui[Pretty Printer]{type=button}.
- **Default runtime is `abap`:** Whenever you omit `runtime="..."` and wrap ABAP or ABAP CDS fences, the parser automatically selects the ABAP Cloud Language Version 5 (`2611` / `2702`) runtime.
- **Scratchpad Mode:** For short syntax exercises, omit `CLASS ... DEFINITION` boilerplate and write top-level ABAP Cloud statements using the implicit `out->write( ... )` console writer.

Here is the Markdown source for a single-file Scratchpad playground:

````markdown
:::playground{title="ABAP 2611 / 2702 Scratchpad Demo"}
```abap [scratchpad_demo.abap]
FINAL(title)    = string`ABAP Cloud Playground`.
FINAL(fare)     = p`640.00`.
DATA is_open    TYPE b VALUE true.
FINAL(eligible) = is_open AND fare >= p`500.00`.

out->write( |{ title } — Eligible: { eligible XSD = YES }| ).
```
:::
````

Try the live rendered playground below — click :ui[Run (F9)]{type=button} (or press :kbd[F9]), edit `fare`, press :kbd[Shift+F1] for :ui[Pretty Printer]{type=button}, and run it again:

:::playground{title="ABAP 2611 / 2702 Scratchpad Demo"}
```abap [scratchpad_demo.abap]
FINAL(title)    = string`ABAP Cloud Playground`.
FINAL(fare)     = p`640.00`.
DATA is_open    TYPE b VALUE true.
FINAL(eligible) = is_open AND fare >= p`500.00`.

out->write( |{ title } — Eligible: { eligible XSD = YES }| ).
```
:::

> [!RESULT]
> The inline console prints `ABAP Cloud Playground — Eligible: true`. Changing `fare` to ``p`400.00` `` updates the output to `Eligible: false`.

### Query `/DMO/*` tables and enable `F8` Data Preview {time=4m}

Every ABAP Cloud playground boots with a clean, deterministic in-memory `/DMO/*` Flight Reference database that resets on each run:

| Table or View | Pre-Seeded Contents |
| --- | --- |
| `/DMO/CARRIER` | 6 airlines (`LH`, `SQ`, `UA`, `JL`, `AA`, `AZ`) |
| `/DMO/CONNECTION` | 7 scheduled routes and flight distances |
| `/DMO/FLIGHT` | 10 flights with dates, fares, and currency codes |
| `/DMO/AGENCY` | 4 travel agencies |
| `/DMO/CUSTOMER` | 6 passengers |
| `/DMO/TRAVEL` | 6 travel root records |
| `/DMO/BOOKING` | 9 flight bookings |
| `/DMO/I_OVERALL_STATUS_VH`, `I_CURRENCY` | Released value-help CDS views |
{.sortable .filterable}

Add `entity="/DMO/FLIGHT"` (or any `/DMO/*` table or custom CDS View Entity name) to the `:::playground` header to reveal the :ui[Data Preview (F8)]{type=button} button next to :ui[Run (F9)]{type=button}:

````markdown
:::playground{title="Top EUR Flights on /DMO/FLIGHT" entity="/DMO/FLIGHT"}
```abap [sql_demo.abap]
SELECT FROM /dmo/flight
  FIELDS carrier_id, connection_id, flight_date, price, currency_code
  WHERE currency_code = 'EUR'
  ORDER BY price DESCENDING
  INTO TABLE @FINAL(top_flights)
  UP TO 3 ROWS.

out->write( top_flights ).
```
:::
````

Test both :ui[Run (F9)]{type=button} and :ui[Data Preview (F8)]{type=button} on the live playground below:

:::playground{title="Top EUR Flights on /DMO/FLIGHT" entity="/DMO/FLIGHT"}
```abap [sql_demo.abap]
SELECT FROM /dmo/flight
  FIELDS carrier_id, connection_id, flight_date, price, currency_code
  WHERE currency_code = 'EUR'
  ORDER BY price DESCENDING
  INTO TABLE @FINAL(top_flights)
  UP TO 3 ROWS.

out->write( top_flights ).
```
:::

> [!RESULT]
> :ui[Run (F9)]{type=button} renders a 3-row table (`SQ 0026` at `1150.00 EUR`, `JL 0408` at `1120.00 EUR`, `LH 0400` at `920.00 EUR`). :ui[Data Preview (F8)]{type=button} displays the full pre-seeded `/DMO/FLIGHT` table.

### Author a multi-file CDS View Entity and ABAP consumer {time=4m}

To teach multi-artifact ABAP Cloud scenarios — such as a CDS View Entity paired with an ABAP SQL consumer, or a Managed RAP Behavior Definition (`.bdef.asbdef`) paired with a Behavior Pool and EML driver — place multiple fenced code blocks inside a single `:::playground` container and label each fence with its ABAP File Format (AFF) filename in square brackets:

| Artifact | Fence Example | Default Filename (if omitted) |
| --- | --- | --- |
| ABAP Class / Scratchpad | ```` ```abap [zcl_demo.clas.abap] ```` | `demo.abap` |
| CDS View Entity (`DDLS`) | ```` ```cds [zi_carrier_demo.ddls.asddls] ```` or ```` ```ddls ```` | `zi_view.ddls.asddls` |
| Behavior Definition (`BDEF`) | ```` ```bdef [zi_travel.bdef.asbdef] ```` | `zi_view.bdef.asbdef` |
| Metadata Extension (`DDLX`) | ```` ```cds [zc_travel.ddlx.asddlxs] ```` | Explicit filename recommended |
| Access Control (`DCLS`) | ```` ```cds [zi_travel.dcls.asdcls] ```` | Explicit filename recommended |
| Service Definition (`SRVD`) | ```` ```cds [zui_travel.srvd.srvdsrv] ```` | Explicit filename recommended |
{.sortable .filterable}

> [!TIP]
> Always include explicit bracketed filenames such as `[zi_carrier_demo.ddls.asddls]` when using `cds` fences. Explicit AFF filenames give learners realistic ADT tab names and prevent ambiguity with SAP CAP `.cds` models.

When a playground contains a `.ddls.asddls` file, the :ui[Data Preview (F8)]{type=button} button appears automatically (and `entity="ZI_Carrier_Demo"` targets your custom view directly). Click between both tabs below, then try :ui[Run (F9)]{type=button} and :ui[Data Preview (F8)]{type=button}:

:::playground{title="Multi-File CDS View Entity + ABAP SQL" entity="ZI_Carrier_Demo"}
```cds [zi_carrier_demo.ddls.asddls]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Carrier Flights Demo'
define view entity ZI_Carrier_Demo
  as select from /dmo/flight as Flight
  association [1..1] to /dmo/carrier as _Carrier
    on $projection.CarrierId = _Carrier.carrier_id
{
  key Flight.carrier_id    as CarrierId,
  key Flight.connection_id as ConnectionId,
  key Flight.flight_date   as FlightDate,
      _Carrier.name        as CarrierName,
      Flight.price         as Price,
      Flight.currency_code as CurrencyCode
}
```

```abap [zcl_carrier_demo.abap]
SELECT FROM ZI_Carrier_Demo
  FIELDS CarrierId, CarrierName, Price, CurrencyCode
  ORDER BY Price DESCENDING
  INTO TABLE @FINAL(rows)
  UP TO 5 ROWS.

out->write( rows ).
```
:::

> [!RESULT]
> :ui[Run (F9)]{type=button} joins `/DMO/FLIGHT` with `/DMO/CARRIER` through `_Carrier.name` and prints the top 5 flights starting with `SQ` (`Singapore Airlines`, `1290.00 SGD`). :ui[Data Preview (F8)]{type=button} previews `ZI_CARRIER_DEMO` directly.

### Run ABAP Unit tests inline with `unit=true` {time=4m}

When teaching Object-Oriented ABAP Cloud or Test-Driven Development (TDD), switch from Scratchpad Mode to **Strict ADT Class Mode** (`INTERFACES if_oo_adt_classrun`), include a `FOR TESTING` local test class using `cl_abap_unit_assert`, and set `unit=true` on the directive:

````markdown
:::playground{title="ABAP Unit TDD Exercise" unit=true}
```abap [zcl_fare_calc.clas.abap]
CLASS zcl_fare_calc DEFINITION PUBLIC FINAL CREATE PUBLIC.
  ...
ENDCLASS.

CLASS ltc_fare_calc DEFINITION FINAL FOR TESTING
  DURATION SHORT RISK LEVEL HARMLESS.
  ...
ENDCLASS.
```
:::
````

Click :ui[Run (F9)]{type=button} below to execute both `if_oo_adt_classrun~main` and all `FOR TESTING` methods together. Try introducing a deliberate bug in `apply_discount` to see the inline `[FAIL]` expected/actual diff:

:::playground{title="ABAP Unit TDD Exercise" unit=true}
```abap [zcl_fare_calc.clas.abap]
CLASS zcl_fare_calc DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
    CLASS-METHODS apply_discount
      IMPORTING amount        TYPE p
                discount_pct  TYPE i
      RETURNING VALUE(result) TYPE p.
ENDCLASS.

CLASS zcl_fare_calc IMPLEMENTATION.
  METHOD apply_discount.
    result = amount - ( amount * discount_pct / 100 ).
  ENDMETHOD.

  METHOD if_oo_adt_classrun~main.
    out->write( |Discounted fare: { apply_discount( amount = p`500.00` discount_pct = 20 ) }| ).
  ENDMETHOD.
ENDCLASS.

CLASS ltc_fare_calc DEFINITION FINAL FOR TESTING
  DURATION SHORT RISK LEVEL HARMLESS.
  PRIVATE SECTION.
    METHODS test_twenty_percent FOR TESTING.
    METHODS test_zero_percent   FOR TESTING.
ENDCLASS.

CLASS ltc_fare_calc IMPLEMENTATION.
  METHOD test_twenty_percent.
    cl_abap_unit_assert=>assert_equals(
      exp = p`400.00`
      act = zcl_fare_calc=>apply_discount( amount = p`500.00` discount_pct = 20 ) ).
  ENDMETHOD.

  METHOD test_zero_percent.
    cl_abap_unit_assert=>assert_equals(
      exp = p`250.00`
      act = zcl_fare_calc=>apply_discount( amount = p`250.00` discount_pct = 0 ) ).
  ENDMETHOD.
ENDCLASS.
```
:::

> [!RESULT]
> The output displays `Discounted fare: 400.00` followed by `[PASS] LTC_FARE_CALC=>TEST_TWENTY_PERCENT` and `[PASS] LTC_FARE_CALC=>TEST_ZERO_PERCENT`.

### Connect learners to the Full Web IDE, Clean Core Gatekeeper, and `rules.vr` {time=4m}

Every inline ABAP playground includes :ui[Open in Full IDE ↗]{type=button}, which compresses all current edits into a permalink (`/abap-playground/#ws=z...`) and launches the full SAP Fiori Horizon **ABAP Cloud & CDS Playground** Web IDE.

1. Point learners to the Full Web IDE whenever a step benefits from deeper ADT tooling:
   - **Time-Travel Debugger (`/h`):** Clickable red gutter breakpoints, conditional breakpoints, watch expressions, reverse **Step Back**, `F5`/`F6`/`F7`/`F8` stepping, live `sy` strip, Call Stack, and the **Live Uncommitted RAP Transactional Buffer**.
   - **Publish Service & Fiori Preview:** Test `SRVD` OData V4 services, `IF_HTTP_SERVICE_EXTENSION` HTTP handlers, and `.ddlx.asddlxs` SAP Fiori Elements previews.
   - **Clean Core Portability:** 1-click :ui[Expand to ADT Class]{type=button}, **abapGit `.zip`** export / AFF import, **Share** permalinks (safe up to 8,000 characters), and automatic per-user **Cloud Workspace Sync** (`/me/#abap-sandbox`) shared with VS Code ADT.
   - **AI & CLI Companions:** Anonymous ADT-compatible MCP server at `/mcp/abap` and the `abap-cloud` CLI (`check --fix --format sarif`, `fmt`, `test --format junit`).

2. Respect the ABAP Cloud Gatekeeper and compile-time sandbox ceilings when authoring exercises:
   - **Language Version 5 only:** Classic R/3 statements (`REPORT`, `WRITE`, `PERFORM`, `MOVE`, `TABLES`, `OCCURS`, `EXEC SQL`) are rejected with educational Quick Fixes. Always declare classes, interfaces, and CDS views in customer (`Z*`/`Y*`) or local (`LCL_*`, `LTC_*`, `LHC_*`) namespaces — SAP-reserved namespaces (`CL_*`, `I_*`, `C_*`) fail with `CLOUD_SAP_NAMESPACE`.
   - **Sandbox ceilings:** Maximum **20 files** and **256 KiB** total source per workspace, **250,000** default VM fuel (`1,000,000` hard cap), **5,000** rows per `/DMO/*` table, and **500** rows in `F8` Data Preview.

3. Pair inline playgrounds with server-side validation in `rules.vr`:
   - Use `[VALIDATE_N]` to verify outputs after asking learners to modify a query or parameter in the playground.
   - Use `[CODECHECK_N]` alongside a final challenge playground so learners compile and verify their solution in WebAssembly before pasting it for AI grading.

> [!TIP]
> Every `:::playground` block automatically exports clean plain-text code to `/tutorials/<slug>.md`, `/tutorials/<slug>/skill`, and MCP tools. Want to embed CAP, Python Jupyter Notebooks, CLI Terminals, or Virtual Platform Mesh sandboxes? Continue to :tutorial[directive-platform-playground], or try :ask[When should I use Scratchpad mode versus Strict ADT Class mode in an ABAP Cloud playground?].
