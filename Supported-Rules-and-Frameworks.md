# Supported Rules and Frameworks

This page documents the current outputs of:

- `python3 dakshscra.py -l R`
- `python3 dakshscra.py -l RF`

## Command: `-l R`

Lists available platform rules and framework mappings.

```bash
python3 dakshscra.py -l R
```

| Platform Rule | Framework Rules |
| --- | --- |
| dotnet | aspnetcore, entityframework |
| php | codeigniter, drupal, laravel, symfony, wordpress |
| java | hibernate, spring, springboot |
| javascript | angular, express, nestjs, nextjs, react, vue |
| kotlin | ktor, springkotlin |
| python | django, fastapi, flask |
| go | echo, fiber, gin |
| c | freertos |
| cpp | boost, qt |
| android | cordova-android, flutter-android, ionic-android, jetpack, nativescript-android, reactnative-android, xamarin-android |
| ios | cordova-ios, flutter-ios, ionic-ios, nativescript-ios, reactnative-ios, swiftui, uikit, xamarin-ios |
| reactnative | reactnative |
| flutter | flutter |
| xamarin | xamarin |
| ionic | ionic |
| nativescript | nativescript |
| cordova | cordova |
| ruby | rails, sinatra |
| rust | actix, axum, rocket |
| common | - |

## Command: `-l RF`

Lists platform rules, framework mappings and file types.

```bash
python3 dakshscra.py -l RF
```

| Platform Rule | Framework Rules | File Types |
| --- | --- | --- |
| dotnet | aspnetcore, entityframework | *.aspx, *.cs, *.vb, *.asax, *.asp, *.sln, *.svc, *.cshtml, *.rdl, *.edmx |
| php | codeigniter, drupal, laravel, symfony, wordpress | *.php |
| java | hibernate, spring, springboot | *.java, *.jsp |
| javascript | angular, express, nestjs, nextjs, react, vue | *.js, *.ts |
| kotlin | ktor, springkotlin | *.kt |
| python | django, fastapi, flask | *.py |
| go | echo, fiber, gin | *.go |
| c | freertos | *.c, *.cpp, *.h |
| cpp | boost, qt | *.cpp, *.cc, *.cxx, *.hpp, *.hxx |
| android | cordova-android, flutter-android, ionic-android, jetpack, nativescript-android, reactnative-android, xamarin-android | AndroidManifest.xml, build.gradle, proguard-rules.pro |
| ios | cordova-ios, flutter-ios, ionic-ios, nativescript-ios, reactnative-ios, swiftui, uikit, xamarin-ios | *.swift, *.m, *.mm, *.h, Info.plist, *.entitlements, Podfile, project.pbxproj |
| reactnative | reactnative | *.js, *.jsx, *.ts, *.tsx, app.json, metro.config.js, babel.config.js |
| flutter | flutter | *.dart, pubspec.yaml, AndroidManifest.xml, Info.plist |
| xamarin | xamarin | *.cs, *.csproj, AndroidManifest.xml, Info.plist, Entitlements.plist |
| ionic | ionic | *.ts, *.js, *.html, capacitor.config.json, capacitor.config.ts, ionic.config.json |
| nativescript | nativescript | *.js, *.ts, app.gradle, AndroidManifest.xml, Info.plist |
| cordova | cordova | config.xml, *.js, *.ts, *.html |
| ruby | rails, sinatra | *.rb |
| rust | actix, axum, rocket | *.rs |
| common | - | *.aspx, *.cs, *.vb, *.asax, *.asp, *.sln, *.svc, *.cshtml, *.rdl, *.edmx, *.php, *.java, *.jsp, *.js, *.ts, *.py, *.kt, *.go, *.c, *.cpp, *.h, *.cc, *.cxx, *.hpp, *.hxx, *.groovy, *.carbon, *.rb, *.rs, *.swift, *.m, *.mm, *.dart, *.sql, *.psql, *.db, *.env |

## Notes

- Values are generated from `rules/scanning/rulesconfig.xml` and `rules/scanning/frameworkconfig.xml`.
- Run these commands after rule updates to verify current platform and framework coverage.
- For deeper documentation and release notes, see https://dakshlabs.com/#docs.

Last updated: March 5, 2026
