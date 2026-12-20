# Flutter Interactive Portfolio

A mobile portfolio app built with Flutter. It pulls my public repositories from the GitHub REST API and shows them as a project list, next to home, info and contact screens. The user it queries is hard-coded in `lib/services/ProjectService.dart` (`yss-ef`); change it there to show another account.

## Screens

| Home | Projects | Info | Contact |
| --- | --- | --- | --- |
| <img src="assets/images/screen_home.jpeg" width="200" alt="Home screen"> | <img src="assets/images/screen_projet.jpeg" width="200" alt="Projects screen"> | <img src="assets/images/screen_info.jpeg" width="200" alt="Info screen"> | <img src="assets/images/screen_contact.jpeg" width="200" alt="Contact screen"> |

The profile picture used by the app is `assets/images/pp.png`.

## What is in it

- Repository list fetched over HTTP with `http` and mapped to a `Project` model; loading state handled with `FutureBuilder`.
- Curved bottom navigation bar (`curved_navigation_bar`) and a drawer (`MyDrawer`).
- Staggered list animations (`flutter_staggered_animations`) and transitions (`flutter_animate`, `animations`).
- External links opened with `url_launcher`.
- Poppins and Roboto fonts bundled in `assets/fonts/`.

## Code layout

```text
lib/
  main.dart              Entry point and theme
  models/Project.dart    Repository data model
  services/              ProjectService: GitHub API call
  screens/               Principal (shell), Home, Project, Info, Contact pages
  components/            MyDrawer
```

## Build and run

You need the Flutter SDK (Dart `^3.10.1` per `pubspec.yaml`) and an Android emulator or device. Network access is required at runtime for the GitHub call.

```bash
git clone git@github.com:ind4x/flutter-interactive-portfolio.git
cd flutter-interactive-portfolio
flutter pub get
flutter run -d android
```

The repository also contains the standard Flutter `ios/` and `android/` platform folders. Only the Android run command above is documented here.

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah (ind4x_) - https://github.com/ind4x

## Collaborators

This is a solo repository with no other collaborators. Issues and pull requests are welcome.
