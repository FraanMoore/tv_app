# tv_app

tv_app is a full-screen macOS streaming launcher, a little like a Roku home screen. Choose a streaming service to open its website in the app, then control playback with the Mac keyboard or a browser-based remote on another device.

The home screen currently includes Netflix, YouTube, Disney+, Prime Video, Apple TV, and Crunchyroll. The app also runs a small Hummingbird web server that provides a remote with navigation buttons, a touchpad, and text input.

## Requirements

- A Mac running macOS 15.6 or later.
- Xcode with support for the macOS 15.6 SDK.
- Internet access to resolve the Swift Package Manager dependency and load streaming services.

The app's Hummingbird dependency is managed by Xcode using Swift Package Manager and pinned in `TV_app.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved`. No environment variables or separate server setup are required.

## Setup

1. Open `TV_app.xcodeproj` in Xcode.
2. Select the `TV_app` target and run it. Xcode resolves the package dependency on the first build.
3. The app opens full-screen and starts its remote-control server on port `8080`.

## Usage

Select a service by clicking its tile on the home screen. While a service is open, use the Mac keyboard or open `http://<mac-address>:8080/` in a browser on a device connected to the same local network. The remote page has buttons for home, directional navigation, select, back, and play/pause; its touchpad moves and clicks the on-screen cursor, and its text field sends typing to the app.

The server listens on all network interfaces at port `8080`. Allow incoming connections in the Mac firewall if prompted. The remote has no authentication, so use it only on a trusted network.

The web remote also exposes simple GET routes, for example:

- `http://<mac-address>:8080/open/netflix` opens Netflix.
- `http://<mac-address>:8080/key/left` sends a left-arrow input.
- `http://<mac-address>:8080/home` returns to the service chooser.

## Project structure

- `TV_app/ContentView.swift` — service catalog, full-screen interface, embedded web view, and keyboard/mouse handling.
- `TV_app/Server.swift` — Hummingbird server and browser-based remote.
- `TV_app/TV_appApp.swift` — app entry point and server startup.
- `TV_appTests/` and `TV_appUITests/` — unit and UI test targets.
- `TV_app.xcodeproj/` — Xcode project and pinned Swift package dependencies.

Build, run, and test the app from Xcode; there are no separate build or test scripts in the repository.
