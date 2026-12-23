# Contributing

Start from [local setup](README.md#run-locally) and branch from `origin/main`.

```powershell
git fetch origin
git switch -c docs/describe-the-change origin/main
```

Use `docs/`, `content/`, `feature/`, or `fix/` to describe the change.
Before opening a pull request against `main`, review `git status`,
`git diff`, and `git diff --check`. Report the affected scenarios and the
checks you ran.

| Change | Checks |
| --- | --- |
| Documentation | Check links, paths, commands, and inventory claims. |
| Scenario or media | Use the [scenario change checklist](PrototypeWebApp/SCENARIO-XML-GUIDE.md#scenario-change-checklist). |
| App or project | [Rebuild Debug and Release](docs/DEPLOYMENT.md#restore-and-build-web-forms). Smoke-test affected routes in IIS Express and check the browser console. |
| Interface | Check keyboard focus, transcripts, and layout at large text sizes and narrow widths. |
| Packaging | [Generate and verify the ZIP](docs/DEPLOYMENT.md#build-the-static-package). |

For script edits, run these syntax checks with Node.js before browser testing.

```powershell
node --check .\PrototypeWebApp\Scripts\scenario-engine.js
node --check .\PrototypeWebApp\Scripts\accessibility-simulator.js
```

Review the staged diff and [.gitignore](.gitignore). Keep build and package
output, restored NuGet packages, IDE files, local publish profiles, credentials,
and subscription details out of Git.
