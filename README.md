# PDF Sorter - AI Smart PDF Sorter + Auto Folder Maker

An Android app that automatically sorts PDF files into subject-wise folders using OCR and AI subject detection.

## Features

- **Auto Folder Maker**: Automatically creates subject folders and chapter sub-folders
- **Smart File Picker**: Pick single or multiple PDFs at once
- **Subject-wise Auto Sorting**: Sorts PDFs into Mathematics, Science, English, History, etc.
- **Smart Search**: Search by PDF name, subject, or chapter; duplicate detection
- **OCR Subject Detection**: Uses Google ML Kit to read scanned PDFs and detect subjects
- **Custom Folder Mapping**: Choose destination folder and subject manually
- **Auto Subject Detection**: Detects subject from filename + PDF content
- **Undo Sorting**: Revert incorrectly sorted files
- **Batch Sorting**: Sort 100+ PDFs at once
- **Chapter-wise Folders**: Create chapter sub-folders within subjects

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main app coding |
| Android Studio | APK development |
| Jetpack Compose | App interface |
| Room Database | Folder and PDF records |
| Storage Access Framework | File picker |
| WorkManager | Background sorting |
| Apache PDFBox-Android | PDF text extraction |
| ML Kit (OCR) | Scanned PDF recognition |

## Project Structure

```
pdf-sorter/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/pdfsorter/
│       │   ├── PdfSorterApplication.kt
│       │   ├── MainActivity.kt
│       │   ├── data/          # Room DB, DAOs, repositories
│       │   ├── domain/        # Models, use cases
│       │   ├── engine/        # OCR, subject detection, folder, PDF extraction
│       │   ├── di/            # Hilt modules
│       │   └── ui/            # Compose screens, components, theme, navigation
│       └── res/
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

## Architecture

```
PDF SORTER APP
├── Main Dashboard
├── Folder Maker
├── File Picker
├── Subject Detector
├── File Organizer
├── Room Database + Android Storage
└── Organized PDF Library
```

## How to Build

1. Open the project in Android Studio
2. Sync Gradle dependencies
3. Connect an Android device or start an emulator
4. Click Run (▶) to build and install the APK

## Modules

### Engine Layer (3 separate engines)
- **OCR Engine**: Reads PDF content (text extraction + ML Kit OCR)
- **Subject Detection Engine**: Analyzes text and detects subject
- **Folder Engine**: Creates folders and organizes PDFs

### Data Layer
- Room Database with Subject, PdfRecord, SortingHistory entities
- Repositories for data access

### UI Layer
- Jetpack Compose screens with Material3 design
- Navigation with NavHost

## Subject Detection Keywords

| Subject | Keywords |
|---|---|
| Mathematics | algebra, equation, geometry, trigonometry, calculus |
| Physics | force, motion, gravity, energy, velocity |
| Chemistry | atom, molecule, chemical, reaction, element |
| Biology | cell, dna, photosynthesis, organism, evolution |
| English | grammar, noun, verb, adjective, tense |
| History | empire, dynasty, civilization, revolution, war |
| Geography | continent, ocean, mountain, river, climate |
| Civics | constitution, parliament, democracy, rights |
| Computer Science | programming, algorithm, data, software |

Supports both English and Hindi (Devanagari) keywords.

## License

MIT
