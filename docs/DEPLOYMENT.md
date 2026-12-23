# Deployment

Use [IIS Express](../README.md#run-locally) for Web Forms development. Use the
static package for hosts that serve HTML, JavaScript, CSS, XML, and media.

## Restore and build Web Forms

From the repository root in Developer PowerShell for Visual Studio 2022:

```powershell
msbuild .\PrototypeWebApp\PrototypeWebApp.sln /t:Restore /p:RestorePackagesConfig=true
msbuild .\PrototypeWebApp\PrototypeWebApp.sln /t:Rebuild /p:Configuration=Debug
msbuild .\PrototypeWebApp\PrototypeWebApp.sln /t:Rebuild /p:Configuration=Release
```

Restore uses [packages.config](../PrototypeWebApp/packages.config). Build
output goes to `PrototypeWebApp/bin/`.

## Build the static package

Run the [PowerShell builder](../tools/build-static-package.ps1) from the
repository root. It uses `Compress-Archive` and needs no Visual Studio build.

```powershell
.\tools\build-static-package.ps1
```

The builder replaces the ignored `StaticPackage/` and `StaticPackage.zip`.
The ZIP root contains `index.html`, `README.txt`, `Content/`, `Scripts/`,
`prototypes/`, and `media/`. It includes the catalog, enabled scenario XML,
and the full media tree. Disabled XML files are omitted.

## Verify the package

1. Check the ZIP layout and counts. The [reviewed baseline](PROJECT-STATUS.md)
   produces 11 XML files, 2 scripts, 1 stylesheet, and 95 MP4s.
2. Serve it over HTTP. With Python 3, run the following command, then open
   [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

   ```powershell
   python -m http.server --bind 127.0.0.1 --directory .\StaticPackage 8000
   ```

3. Start each scenario and check a route, transcript, and media fallback.
   Check the console and network requests for missing resources.

Preserve filenames and directory structure on the host. Serve `index.html`
as the entry page and use HTTP or HTTPS so the browser can fetch XML.
For an approved release, hand the verified ZIP to the server administrator
and replace the previous package as a unit.

## Azure

The [Web Forms project](../PrototypeWebApp/PrototypeWebApp.vbproj) references
local Visual Studio profiles for the historical App Service target
`AccessiblePrototypePCWAnolan`. Current service availability and external
automation are unverified. For an approved release, use a local publish
profile, inspect the output, and smoke-test the entry page, scenarios, and media.
Keep profiles and credentials local.
