[![REUSE status](https://api.reuse.software/badge/github.com/sap-tutorials/meta-tutorials)](https://api.reuse.software/info/github.com/sap-tutorials/meta-tutorials)

# SAP Developers — Tutorial Authoring Tutorials (`meta-tutorials`)

This repository contains the official "how to author tutorials" source Markdown and validation files (`rules.vr`) published to [developers.sap.com](https://developers.sap.com) as part of the [Tutorial Authoring Mission](https://developers.sap.com/tutorials/mission-tutorial-authoring).

## Authoring Workflow (Single-Repo)

This repository uses the **Single-Repo Authoring Workflow**:

1. Register your GitHub account with the `sap-tutorials` organization via the [SAP Open Source Portal](https://portal.opensource.tools.sap/).
2. Create a feature branch and edit `tutorials/<slug>/<slug>.md`, co-located images, and optional `tutorials/<slug>/rules.vr`.
3. Open a pull request against `main`:
   - Any newly authored quiz answers or CodeCheck reference solutions in `rules.vr` are synced to the platform database and sanitized to `@stored-in-ims` on your PR branch (`git pull --rebase` before pushing follow-up commits).
   - A QA preview is built automatically (~90 seconds) and posted on your PR at `https://developers.sap.com/tutorials-qa/<slug>` (requires the `Tutorial.Author` scope).
4. After review approval, **Squash and merge** publishes the change to `https://developers.sap.com/tutorials/<slug>`.

## Canonical Documentation & Support

- **Author & Operator Guides:** [`sap-tutorials/tutorials-ims/docs/authors`](https://github.com/sap-tutorials/tutorials-ims/tree/main/docs/authors)
- **Single-Repo Workflow Guide:** [`single-repo-workflow.md`](https://github.com/sap-tutorials/tutorials-ims/blob/main/docs/authors/single-repo-workflow.md)
- **Approved SAP Product & Service Naming:** [`product-and-service-name-changes.md`](https://github.com/sap-tutorials/tutorials-ims/blob/main/docs/authors/product-and-service-name-changes.md)
- **SAGE VS Code Extension:** `https://developers.sap.com/api-docs/sage/`
- **Owner & Support:** Post in the **Developer Tutorial Authors** channel in Microsoft Teams, open an [issue in this repository](https://github.com/sap-tutorials/meta-tutorials/issues/new), or contact [Thomas Jung](mailto:thomas.jung@sap.com) (`@jung-thomas`).

## License

The tutorials in this repository are provided under the Terms & Conditions set out in [`LICENSE.txt`](LICENSE.txt).
