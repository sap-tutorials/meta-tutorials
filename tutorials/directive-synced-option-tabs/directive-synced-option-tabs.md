---
parser: v2
auto_validation: false
time: 10
primary_tag: tutorial>tutorial
tags: [tutorial>beginner, tutorial>tutorial, technology-platform>sap-business-technology-platform]
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
syncTabs: auto
syncGroups:
  db:
    label: Database
    values:
      - SAP HANA Cloud
      - PostgreSQL
---

# Synced Option Tabs
<!-- description --> Demonstrate synced OPTION tab groups that remember the reader's choice across every step of a tutorial — using `syncTabs: auto`, built-in presets (`runtime`, `account`, `ide`), custom `syncGroups:`, and URL deep-linking.

## You will learn
- How `syncTabs: auto` automatically synchronizes repeated preset tabs across steps
- How to bind OPTION blocks explicitly with `sync=<group>` for built-in presets (`runtime`, `account`, `ide`)
- How to define custom `syncGroups:` in frontmatter and pre-select tabs via URL query parameters (`?runtime=Java`)

## Prerequisites
- Basic familiarity with the tutorial OPTION block syntax (see :tutorial[authoring-starter-template])
- A modern browser to switch between the rendered tabs

---

### Step 1: Initialize the project {time=3m}

> [!NOTE]
> Switch the runtime tabs below to see how synchronization works while reading. CAP familiarity and the selected runtime tools are needed only if you choose to execute the sample project.

Setting `syncTabs: auto` in frontmatter automatically links repeated OPTION groups whose labels match one of the platform's built-in presets (`runtime`, `account`, or `ide`), even if you omit `sync=`. Adding `sync=runtime` explicitly makes the binding unambiguous in source and works on single-step groups as well.

Pick your runtime and initialize a new CAP project.

[OPTION BEGIN [Node.js] sync=runtime]
Run `npm init -y && npm add @sap/cds-dk` to initialize a Node.js CAP project.

Then scaffold the project structure:

```bash
cds init my-cap-app
cd my-cap-app
npm install
```
[OPTION END]
[OPTION BEGIN [Java] sync=runtime]
Run `mvn archetype:generate` to initialize a Java CAP project:

```bash
mvn archetype:generate \
  -DarchetypeGroupId=com.sap.cds \
  -DarchetypeArtifactId=com.sap.cds.archetype \
  -DarchetypeVersion=RELEASE
```

Follow the prompts to set your project name and package.
[OPTION END]

### Step 2: Add a service {time=3m}

Define a simple CDS service, then add the runtime-specific handler.

[OPTION BEGIN [Node.js] sync=runtime]
Create `srv/hello-service.cds`:

```cds
service HelloService {
  function greet(name : String) returns String;
}
```

Then create `srv/hello-service.js`:

```js
module.exports = (srv) => {
  srv.on('greet', ({ data: { name } }) => `Hello, ${name}!`)
}
```
[OPTION END]
[OPTION BEGIN [Java] sync=runtime]
Create `Application.java` in your main source folder:

```java
@Component
public class HelloServiceHandler implements EventHandler {

  @On(event = "greet", service = "HelloService")
  public void onGreet(CdsCreateEventContext ctx) {
    String name = ctx.getData().get("name").toString();
    ctx.setResult("Hello, " + name + "!");
  }
}
```
[OPTION END]

### Step 3: Run and test {time=2m}

Start the server and try the endpoint.

[OPTION BEGIN [Node.js] sync=runtime]
Run the development server:

```bash
cds watch
```

Open a browser or use `curl` to test:

```bash
curl "http://localhost:4004/hello/greet(name='World')"
```
[OPTION END]
[OPTION BEGIN [Java] sync=runtime]
Run the Spring Boot server:

```bash
mvn spring-boot:run
```

Open a browser or use `curl` to test:

```bash
curl "http://localhost:8080/hello/greet(name='World')"
```
[OPTION END]

### Step 4: Built-in presets, custom `syncGroups`, and URL deep-linking {time=2m}

The platform ships three built-in sync presets recognized automatically by `syncTabs: auto` (or via `sync=<preset>`):

- **`runtime`** — `Node.js`, `Java`, `Python` (plus aliases like `CAP Node.js`, `CAP Java`, `TypeScript`)
- **`account`** — `Trial`, `Free Tier`, `Enterprise`
- **`ide`** — `BAS` (SAP Business Application Studio), `VS Code`

When your tutorial branches on another dimension — such as choosing a database before deploying to the **Cloud Foundry runtime on SAP platform** — declare a custom group under `syncGroups:` in frontmatter:

```yaml
syncTabs: auto
syncGroups:
  db:
    label: Database
    values:
      - SAP HANA Cloud
      - PostgreSQL
```

Then tag your option blocks with `sync=db`:

[OPTION BEGIN [SAP HANA Cloud] sync=db]
Add the SAP HANA Cloud production profile before deploying to the Cloud Foundry runtime on SAP platform:

```bash
cds add hana --for production
```
[OPTION END]
[OPTION BEGIN [PostgreSQL] sync=db]
Add the PostgreSQL hyperscaler adapter before deploying to the Cloud Foundry runtime on SAP platform:

```bash
npm add @cap-js/postgres
```
[OPTION END]

Every synced group also supports **URL deep-linking**: appending `?runtime=Java` (or `?runtime=Java&db=PostgreSQL`) to the tutorial URL pre-selects those tabs on load so missions, blog posts, and teammates can link straight to a specific track.

- Read the [CAP documentation](https://cap.cloud.sap/docs/) for more runtime details
- Explore prerequisite cards, snippets, and smart links in :tutorial[directive-content-reuse]
