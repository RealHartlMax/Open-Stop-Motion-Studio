# Open Stop Motion Studio — v0.2.3

**License:** GPLv3  
**Platform:** Windows, macOS, Linux (.NET 10, Avalonia)  
**Status:** Early MVP / früher MVP

[![Listed on Remade](https://remade.wiki/badges/listed-on-remade.svg)](https://remade.wiki/projects/open-stop-motion-studio/)

`CHANGELOG:` [CHANGELOG.md](CHANGELOG.md)  
`Vendor SDK notes:` [SDKs/README.md](SDKs/README.md)
`Update manifest:` [versions.json](versions.json)

---

# English

## Overview

**Open Stop Motion Studio** is an open-source, cross-platform stop-motion application for hobby and professional workflows. This project is in an early but usable MVP state, with a focus on camera preview, frame capture, timeline playback, onion skinning, and initial RAW import capabilities.

It is not yet a full replacement for tools like Dragonframe. Features such as EXR master output, full tethered DSLR control across all supported vendors, motion control, and DMX authoring are planned for future releases.

## Recent Updates

- v0.2.3: Improved Linux camera discovery for additional camera devices, made project loading more resilient when preview images are missing or invalid, added an in-app language switch with English support, and updated release metadata and project documentation.
- v0.2.2: Added structured release metadata and changelog support for update manifest entries.
- v0.2.1: Fixed cross-platform build and CI workflow issues for Linux/macOS.

## Current Feature Set

### Capture and Preview

- Live camera preview from connected webcams, USB cameras, capture cards, and virtual cameras.
- Camera selection and device-specific settings dialogs.
- SDK-aware camera backend status in the hardware view.
- Live luminance histogram.
- Status bar and a `start.bat` script for easy launching.
- Startup update check via `versions.json`, including an in-app update popup with direct download action when a newer version is available.
- `versions.json` now includes historical release changelog entries and points to a GitHub-hosted raw manifest URL for live update metadata.

### Stop-Motion Workflow

- Frame capture with `Space`.
- Sequential shot and frame naming.
- Project folder selection.
- Onion skinning with 1-5 layers, adjustable opacity, and optional color coding.
- Undo support for the last captured frame.

### Timeline and Playback

- Dope-sheet style timeline.
- Playback controls with adjustable FPS (`1` to `120`).
- Mouse-wheel scrubbing over the timeline (`Shift` for faster scrubbing).
- Direct click-and-drag scrubbing on the timeline playhead.
- Playback preview of captured frames.
- Loop comparison overlay for checking seamless start/end transitions.

### Reference Overlay

- Reference overlay import from single images, image sequences, and video files.
- Separate transparency controls for onion skin, reference overlay, and loop comparison overlay.
- Loop and hold playback modes for reference sources.

### File Output

- `JPEG sequence` capture mode.
- `PNG + Proxy` capture mode for higher quality workflows.
- Shot-based naming for saved frames.
- Internal frame-offset support (e.g., starting sequences at `1001`).

### RAW & Vendor SDKs

- Local discovery of Canon, Nikon, and Sony SDKs from the `SDKs/` directory.
- Windows device enumeration merges vendor SDK cameras into the selectable device list.
- SDK-backed cameras expose backend/capture-mode status in the UI and use camera-native live-view resolution instead of manual resolution presets.
- **Canon**: initial EDSDK session, live view, and still-capture transfer path are implemented, with fallback to the generic video backend.
- **Nikon**: `NEF` / `NRW` folder import using the local Nikon Image SDK.
- **Nikon**: initial MAID session, live view, and still capture path are implemented, with fallback to the generic video backend.
- **Sony**: CrSDK camera enumeration, connection, live view, and in-app capture file delivery are implemented, with the generic backend kept as fallback where useful.
- Import output to `Raw/<Shot>/...tif` and `Proxy/<Shot>/...jpg`.
- Configurable import start frame.

### Hardware Integration

- Elgato Stream Deck support for capture, onion skinning, opacity control, and undo.
- Local vendor SDK structure for Canon, Nikon, and Sony development.

## Quick Start

### Option 1: Start Script

1. Install the **.NET 10 SDK**.
2. Run [`start.bat`](start.bat).
3. Select a camera and click `Kamera starten`.
4. Press `Space` to capture a frame.

### Option 2: Visual Studio

1. Open [`Open-Stop-Motion-Studio.sln`](Open-Stop-Motion-Studio.sln).
2. Restore NuGet packages.
3. Start the project with `F5`.

### Option 3: Building and Running on Linux/macOS

1.  **Install the .NET 10 SDK.**
2.  Make the `build.sh` script executable:
    ```bash
    chmod +x build.sh
    ```
3.  Build the application for your desired platform (Linux, Intel Mac, or Apple Silicon Mac) by running the `build.sh` script with the target version:
    ```bash
    ./build.sh 0.2.3
    ```
    This will generate `.tar.gz` archives (e.g., `OSMS-linux-x64-v0.2.3.tar.gz`) in the root directory.
4.  Extract the desired `.tar.gz` archive.
5.  Place the `start.sh` script (also made executable with `chmod +x start.sh`) inside the root of the extracted application folder (next to the `OpenStopMotionStudio` executable).
6.  Run the application:
    ```bash
    ./start.sh
    ```
7.  Select a camera and click `Start Camera`.
8.  Press `Space` to capture a frame.


## Requirements

- **Windows**: Windows 10 or 11
- **macOS**: macOS 11 (Big Sur) or newer
- **Linux**: A modern distribution (e.g., Ubuntu 22.04, Fedora 38)
- **.NET 10 SDK**
- **Development**: Visual Studio 2022, JetBrains Rider, or VS Code.
- A webcam, capture card, or other compatible video source.
- Optional: Nikon/Canon/Sony SDK files placed in `SDKs/` for tethered control.

## Dependencies

The project is built on the following core technologies:
- **UI:** [Avalonia](https://avaloniaui.net/) (cross-platform UI framework)
- **Image Processing:** [Emgu.CV](http://www.emgu.com/wiki/index.php/Main_Page) (OpenCV wrapper) and [ImageSharp](https://sixlabors.com/products/imagesharp/)
- **Hardware:** [StreamDeckSharp](https://github.com/OpenMacroBoard/StreamDeckSharp) for Elgato Stream Deck integration.
- **Architecture:** MVVM using the [CommunityToolkit.Mvvm](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/) library.

## Project Structure

```text
OpenStopMotionStudio/
├── Core/
│   ├── CameraAdapterBase.cs      // Base classes for camera implementations
│   ├── CameraManager.cs          // Handles camera selection and lifecycle
│   ├── CaptureManager.cs         // Manages frame capture and file output
│   ├── NikonNefImportService.cs  // Logic for importing Nikon RAW files
│   ├── OverlayManager.cs         // Handles onion skinning
│   ├── StreamDeckManager.cs      // Integrates with Elgato Stream Deck
│   └── Startup/
│       └── DeviceEnumerationTask.cs // Background task for finding cameras
├── GUI/
│   ├── MainWindow.axaml          // Main application window layout
│   ├── MainWindow.axaml.cs       // Code-behind for the main window
│   ├── MainWindow.Timeline.cs    // Partial class for timeline logic
│   ├── MainWindow.Histogram.cs   // Partial class for histogram logic
│   ├── MainWindow.RawImport.cs   // Partial class for RAW import UI
│   ├── ProjectWindow.axaml       // The main window for a project
│   └── SplashWindow.axaml        // Splash screen shown on startup
├── SDKs/                           // Folder for local vendor SDKs (see SDKs/README.md)
├── CHANGELOG.md
├── README.md
├── versions.json
├── start.bat
└── OpenStopMotionStudio.csproj
```

## Roadmap

| Phase | Status | Focus |
| --- | --- | --- |
| 1 | done | Live preview, capture, onion skin, Stream Deck |
| 2 | done | PNG/proxy workflow, resilient RAW import foundation (adapted approach) |
| 3 | in progress | Timeline, playback, advanced onion skin |
| 4 | in progress | Tethered DSLR control and deeper camera SDK integration |
| 5 | planned | Motion control (e.g., for camera sliders) |
| 6 | planned | DMX lighting and other production tools |

### Phase 2 Acceptance Criteria (adapted approach)

- Capture output supports `JPEG sequence` and `PNG + Proxy` workflows.
- Nikon RAW import (`NEF`/`NRW`) is integrated into the project workflow with start-frame and proxy-format options.
- RAW import is resilient: single-file failures are skipped, successful files continue importing, and a warning summary is shown.
- RAW import supports user cancellation via sidebar button and modal dialog.
- RAW import progress is visible in a modal dialog with clear completion states (success, warning, canceled, error).

### Current Progress Snapshot

- Phase 2 (adapted): JPEG sequence and PNG+Proxy capture are implemented, Nikon NEF/NRW import pipeline is available and integrated in the project workflow.
- Phase 3: Timeline playback, fast scrubbing, advanced onion skin (up to 5 layers), color-coded onion skin, reference overlay import (image sequence/video/single image), separate transparency controls, and loop comparison overlay are implemented.
- Phase 4 (partial): Windows device enumeration integrates Canon EDSDK, Nikon MAID, and Sony CrSDK device support. Canon and Nikon have initial SDK live-view/still-capture paths, the UI surfaces backend/capture-mode state for SDK cameras, and Sony now supports CrSDK-based discovery, connection, live view, and in-app capture delivery.

---

# Deutsch

## Überblick

**Open Stop Motion Studio** ist eine Open-Source, plattformübergreifende Stop-Motion-Anwendung für Hobby- und professionelle Workflows. Das Projekt befindet sich in einem frühen, aber nutzbaren MVP-Zustand, mit Fokus auf Kameravorschau, Frame-Aufnahme, Timeline-Playback, Onion Skinning und ersten RAW-Import-Fähigkeiten.

Es ist noch kein vollständiger Ersatz für Werkzeuge wie Dragonframe. Funktionen wie EXR-Master-Ausgabe, vollständige angebundene DSLR-Steuerung über alle unterstützten Hersteller hinweg, Motion Control und DMX-Authoring sind für zukünftige Versionen geplant.

## Aktuelle Änderungen

- v0.2.3: Verbesserte Kamera-Erkennung unter Linux für zusätzliche Geräte, robusteres Projekt-Laden bei fehlenden oder beschädigten Vorschaubildern, eingebauten Sprachumschaltung mit englischer Unterstützung sowie aktualisierte Release-Metadaten und Projekt-Dokumentation.
- v0.2.2: Strukturierte Release-Metadaten und Changelog-Unterstützung für Update-Manifest-Einträge ergänzt.
- v0.2.1: Fehler im plattformübergreifenden Build und in CI-Workflows für Linux/macOS behoben.

## Aktueller Funktionsstand

### Aufnahme und Vorschau

- Live-Kameravorschau von angeschlossenen Webcams, USB-Kameras, Capture Cards und virtuellen Kameras.
- Kameraauswahl und gerätespezifische Einstellungsdialoge.
- SDK-bewusste Anzeige von Kamera-Backend und Capture-Modus im Hardware-Tab.
- Live-Luminanz-Histogramm.
- Statusleiste und ein `start.bat`-Skript für einfaches Starten.
- Update-Prüfung beim Start über `versions.json`, inklusive In-App-Popup mit direkter Download-Aktion bei einer neueren Version.
- `versions.json` enthaelt jetzt historische Release-ChangeLogs und verweist auf eine gehostete GitHub-Raw-Manifest-URL fuer Live-Update-Metadaten.

### Stop-Motion-Workflow

- Frame-Aufnahme mit der `Leertaste`.
- Fortlaufende Benennung von Shots und Frames.
- Auswahl des Projektordners.
- Onion Skinning mit 1-5 Layern, einstellbarer Deckkraft und optionaler Farbcodierung.
- Undo-Funktion für das zuletzt aufgenommene Frame.

### Timeline und Playback

- Zeitleiste im Dope-Sheet-Stil.
- Playback-Steuerung mit einstellbaren FPS (`1` bis `120`).
- Scrubbing per Mausrad über die Timeline (`Shift` für schnelleres Scrubbing).
- Direktes Klick-und-Drag-Scrubbing auf dem Timeline-Playhead.
- Playback-Vorschau der aufgenommenen Frames.
- Loop-Vergleichs-Overlay zur Kontrolle nahtloser Übergänge zwischen Start und Ende.

### Referenz-Overlay

- Import von Einzelbildern, Bildsequenzen und Videos als Referenz-Overlay.
- Getrennte Transparenzregler für Onion Skin, Referenz-Overlay und Loop-Vergleich.
- Loop- und Hold-Wiedergabemodi für Referenzquellen.

### Dateiausgabe

- `JPEG sequence`-Aufnahmemodus.
- `PNG + Proxy`-Aufnahmemodus für Workflows mit höherer Qualität.
- Shot-basierte Benennung für gespeicherte Frames.
- Interner Frame-Offset (z.B. um Sequenzen bei `1001` zu starten).

### RAW & Hersteller-SDKs

- Lokale Erkennung von Canon-, Nikon- und Sony-SDKs aus dem `SDKs/`-Verzeichnis.
- Unter Windows werden erkannte Hersteller-SDK-Kameras in die auswählbare Geräteliste integriert.
- SDK-Kameras zeigen Backend-/Capture-Status in der UI an und nutzen für Live-View die native Kamera-Auflösung statt manueller Auflösungs-Presets.
- **Canon**: erste EDSDK-Session mit Live-View- und Still-Capture-Transferpfad ist umgesetzt, mit Fallback auf das generische Video-Backend.
- **Nikon**: `NEF`- / `NRW`-Ordnerimport über das lokale Nikon Image SDK.
- **Nikon**: erste MAID-Session mit Live-View- und Still-Capture-Pfad ist umgesetzt, mit Fallback auf das generische Video-Backend.
- **Sony**: CrSDK-Kameraerkennung, Verbindung, Live-View und die Dateiübergabe von Captures an die App sind umgesetzt; das generische Backend bleibt als Fallback erhalten, wo es sinnvoll ist.
- Import-Ausgabe nach `Raw/<Shot>/...tif` und `Proxy/<Shot>/...jpg`.
- Konfigurierbarer Startframe für den Import.

### Hardware-Integration

- Elgato Stream Deck-Unterstützung für Aufnahme, Onion Skinning, Deckkraft-Steuerung und Undo.
- Lokale Ordnerstruktur für die Entwicklung mit Canon-, Nikon- und Sony-SDKs.

## Schnellstart

### Option 1: Start-Skript

1. Das **.NET 10 SDK** installieren.
2. [`start.bat`](start.bat) ausführen.
3. Eine Kamera auswählen und auf `Kamera starten` klicken.
4. `Leertaste` drücken, um ein Frame aufzunehmen.

### Option 2: Visual Studio

1. [`Open-Stop-Motion-Studio.sln`](Open-Stop-Motion-Studio.sln) öffnen.
2. NuGet-Pakete wiederherstellen.
3. Das Projekt mit `F5` starten.

### Option 3: Kompilieren und Ausführen unter Linux/macOS

1.  **Das .NET 10 SDK installieren.**
2.  Machen Sie das `build.sh`-Skript ausführbar:
    ```bash
    chmod +x build.sh
    ```
3.  Kompilieren Sie die Anwendung für Ihre gewünschte Plattform (Linux, Intel Mac oder Apple Silicon Mac), indem Sie das `build.sh`-Skript mit der Zielversion ausführen:
    ```bash
    ./build.sh 0.2.3
    ```
    Dies erstellt `.tar.gz`-Archive (z.B. `OSMS-linux-x64-v0.2.3.tar.gz`) im Stammverzeichnis des Projekts.
4.  Extrahieren Sie das gewünschte `.tar.gz`-Archiv.
5.  Legen Sie das `start.sh`-Skript (ebenfalls mit `chmod +x start.sh` ausführbar gemacht) im Stammverzeichnis des entpackten Anwendungsordners ab (neben der ausführbaren Datei `OpenStopMotionStudio`).
6.  Führen Sie die Anwendung aus:
    ```bash
    ./start.sh
    ```
7.  Wählen Sie eine Kamera aus und klicken Sie auf `Kamera starten`.
8.  Drücken Sie die `Leertaste`, um ein Frame aufzunehmen.


## Voraussetzungen

- **Windows**: Windows 10 oder 11
- **macOS**: macOS 11 (Big Sur) oder neuer
- **Linux**: Eine moderne Distribution (z.B. Ubuntu 22.04, Fedora 38)
- **.NET 10 SDK**
- **Entwicklung**: Visual Studio 2022, JetBrains Rider oder VS Code.
- Eine Webcam, Capture Card oder eine andere kompatible Videoquelle.
- Optional: Nikon/Canon/Sony SDK-Dateien im Ordner `SDKs/` für die angebundene Steuerung.

## Abhängigkeiten

Das Projekt basiert auf den folgenden Kerntechnologien:
- **UI:** [Avalonia](https://avaloniaui.net/) (plattformübergreifendes UI-Framework)
- **Bildverarbeitung:** [Emgu.CV](http://www.emgu.com/wiki/index.php/Main_Page) (OpenCV-Wrapper) und [ImageSharp](https://sixlabors.com/products/imagesharp/)
- **Hardware:** [StreamDeckSharp](https://github.com/OpenMacroBoard/StreamDeckSharp) für die Elgato Stream Deck-Integration.
- **Architektur:** MVVM mit dem [CommunityToolkit.Mvvm](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/)

## Projektstruktur

```text
OpenStopMotionStudio/
├── Core/
│   ├── CameraAdapterBase.cs      // Basisklassen für Kamera-Implementierungen
│   ├── CameraManager.cs          // Verwaltet Kameraauswahl und Lebenszyklus
│   ├── CaptureManager.cs         // Steuert die Frame-Aufnahme und Dateiausgabe
│   ├── NikonNefImportService.cs  // Logik für den Import von Nikon-RAW-Dateien
│   ├── OverlayManager.cs         // Zuständig für Onion Skinning
│   ├── StreamDeckManager.cs      // Integriert das Elgato Stream Deck
│   └── Startup/
│       └── DeviceEnumerationTask.cs // Hintergrund-Task zum Finden von Kameras
├── GUI/
│   ├── MainWindow.axaml          // Layout des Hauptanwendungsfensters
│   ├── MainWindow.axaml.cs       // Code-Behind für das Hauptfenster
│   ├── MainWindow.Timeline.cs    // Partielle Klasse für die Timeline-Logik
│   ├── MainWindow.Histogram.cs   // Partielle Klasse für die Histogramm-Logik
│   ├── MainWindow.RawImport.cs   // Partielle Klasse für die RAW-Import-UI
│   ├── ProjectWindow.axaml       // Das Hauptfenster für ein Projekt
│   └── SplashWindow.axaml        // Splash-Screen beim Start
├── SDKs/                           // Ordner für lokale Hersteller-SDKs (siehe SDKs/README.md)
├── CHANGELOG.md
├── README.md
├── versions.json
├── start.bat
└── OpenStopMotionStudio.csproj
```

## Roadmap

| Phase | Status | Fokus |
| --- | --- | --- |
| 1 | fertig | Live-Vorschau, Capture, Onion Skin, Stream Deck |
| 2 | fertig | PNG/Proxy-Workflow, robustes RAW-Import-Fundament (angepasster Ansatz) |
| 3 | in Arbeit | Timeline, Playback, Advanced Onion Skin |
| 4 | in Arbeit | Tethered DSLR-Steuerung und tiefere Kamera-SDK-Integration |
| 5 | geplant | Motion Control (z.B. für Kamera-Slider) |
| 6 | geplant | DMX-Licht und weitere Produktionstools |

### Phase-2-Akzeptanzkriterien (angepasster Ansatz)

- Dateiausgabe unterstützt `JPEG sequence` und `PNG + Proxy`.
- Nikon-RAW-Import (`NEF`/`NRW`) ist in den Projektworkflow integriert (Startframe und Proxy-Format einstellbar).
- RAW-Import ist fehlertolerant: Einzeldatei-Fehler werden übersprungen, erfolgreiche Dateien laufen weiter, Warnzusammenfassung wird angezeigt.
- RAW-Import kann vom Nutzer abgebrochen werden (Sidebar-Button und modales Fortschrittsfenster).
- RAW-Import-Fortschritt ist sichtbar und zeigt klare Abschlusszustände (Erfolg, Warnung, Abbruch, Fehler).

### Aktueller Fortschritt

- Phase 2 (angepasst): JPEG-Sequence und PNG+Proxy-Capture sind umgesetzt, die Nikon-NEF/NRW-Importpipeline ist in den Projektworkflow integriert.
- Phase 3: Timeline-Playback, schnelles Scrubbing, erweitertes Onion Skinning (bis zu 5 Layer), farbcodiertes Onion Skinning, Referenz-Overlay-Import (Bildsequenz/Video/Einzelbild), getrennte Transparenzsteuerung und Loop-Vergleichs-Overlay sind umgesetzt.
- Phase 4 (teilweise): Unter Windows sind Canon-EDSDK-, Nikon-MAID- und Sony-CrSDK-Gerätepfade in die Geräteauflistung integriert. Canon und Nikon besitzen erste SDK-Pfade für Live-View und Still-Capture, die UI zeigt Backend- und Capture-Modus für SDK-Kameras an, und Sony unterstützt jetzt CrSDK-basierte Kameraerkennung, Verbindung, Live-View und Capture-Import in die App.

## Mitwirken

Ideen, Test-Feedback, Bugreports und Code-Beiträge sind willkommen. Ziel ist es, das Projekt zu einem praxistauglichen Open-Source-Tool für die Stop-Motion-Produktion zu entwickeln.

## Lizenz

Dieses Projekt steht unter der **GNU General Public License v3.0 (GPLv3)**.
