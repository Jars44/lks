# LKS Project Repository

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This repository collects LKS (Lomba Kompetensi Siswa) practice projects and modules for IT Software, AI, and Web Technology. Some folders contain complete source code, while many IT Software folders contain only specification PDFs, SQL files, and image assets, so read each folder status before trying to build anything. It was assembled for competition practice by learners and developers from beginner to advanced level.

## Project Contents

### AI module: LKS AI Kabupaten Malang 2025

- `ai/`: Runnable Python module for the LKS AI Kabupaten Malang 2025 tasks. Entry points are `main.py` for training and evaluation, `gui.py` for the testing interface, and `main.ipynb` for the interactive notebook demo. Support code sits in `model.py`, and `assets/` holds `dataset.csv` plus the technical guide PDF and the dataset supplement document named below. Output type: Python scripts and a notebook, with no build step.
- `ai/main.py`: Main training entry point. It imports numpy, pandas, matplotlib, and seaborn, and it drives Modules A to C from one script through a `main()` function with descriptive statistics and visualisation helpers. Module A is Data Preparation and EDA (60 minutes), covering data preparation, missing value handling, feature and class label analysis, and initial data visualisation. Module B is Data Classification (120 minutes), covering preprocessing, an 80:20 train test split, a manual Decision Tree implementation, decision tree visualisation, and feature importance analysis. Module C is Model Evaluation (60 minutes), covering confusion matrix, accuracy, precision, recall, F1 score, evaluation visualisation, and model optimisation.
- `ai/model.py`: Shared model code imported by `main.py` and `gui.py`. It implements entropy, best split search, tree building with a maximum depth of 8, pruning, single row and batch prediction, confusion matrix, accuracy, precision, recall, F1, feature importances, and tree printing, using numpy and pandas.
- `ai/main.ipynb`: Interactive notebook version of the work for Modules A to D. Open it in Jupyter Notebook or VS Code to step through data preparation, classification, evaluation, and the demo flow without running the scripts top to bottom.
- `ai/gui.py`: Module D GUI for testing new data (120 minutes). It uses tkinter with `ttk` widgets and message boxes, builds dynamic input fields from `FEATURE_NAMES`, and calls `predict_one` from `model.py` for real time prediction, with input validation and error handling.
- `ai/assets/dataset.csv`: Dataset used by the AI module scripts and notebook.
- `ai/assets/Petunjuk Teknis LKS Kabupaten Malang 2025.pdf`: Technical guide PDF for LKS AI Kabupaten Malang 2025, stored with the dataset.
- `ai/assets/Suplemen Dataset LKS AI Kabupaten Malang 2025.docx`: Dataset supplement document stored with the dataset.

### IT Software module overview

- `it-software/`: LKS IT Software collection. Most folders are specification and asset archives rather than buildable projects. The status summary in `it-software/README.md` counts 9 of 14 backends as prebuilt binaries (Spring Boot and .NET publish outputs with source not included), 1 Desktop project with full C# source, 5 Seleknas 2024 case projects with source under `Pack Soal/`, and 2 API projects with specification and SQL only. Read that file first for the per project table.
- `it-software/.extraction-index/`: Inventory of 39 text files recording the contents listing of the archived `.rar` packages, including table, endpoint, and string extracts per project. Use it to confirm whether an archived project is a publish artifact or a source archive before unpacking anything.
- `it-software/README.md`: Status and project table for the whole IT Software division, covering Android, Api, Desktop, and the Seleknas 2024 `Pack Soal/` cases, plus links to the LKS AI and Web Technology divisions in sibling folders.

### IT Software Android folders: prebuilt backend archives

These five folders sit under `Android/`, but most of them are specification packs with a prebuilt backend rather than Android source projects. Check the backend README named in each bullet before trying to run anything, because the backends are publish outputs and the source is not included.

- `it-software/Android/EsemkaBakery/`: Specification pack with `Esemka Bakery.pdf`, a `Backend/` folder holding a prebuilt .NET backend with `sqlite.db`, and backend notes in `Backend/README.md`. Output type: specification plus prebuilt backend binary, no Android source in this folder.
- `it-software/Android/EsemkaGym/`: Spring Boot project archive, not an Android app despite the parent folder. It holds a Spring Boot fat JAR package in `esemka-gym.rar`, a `run-api-server.bat` launcher, module PDFs including `LKS2023_Test Project_Module 2.pdf` and `Revisi Soal.pdf`, plus `assets/` and `wireframes/` folders and its own `README.md`. Output type: prebuilt Spring Boot backend archive.
- `it-software/Android/EsemkaPetition/`: Specification pack with `EsemkaPetition.pdf` and a `Backend API/` folder holding a prebuilt .NET backend with `sqlite.db`, documented in `Backend API/README.md`. Output type: specification plus prebuilt backend binary.
- `it-software/Android/EsemkaRecipes/`: Specification pack with `EsemkaRecipes_TP.pdf`, a `Backend/` folder with a prebuilt .NET backend documented in `Backend/README.md`, a `MobileAndroid/` folder, `Resources/`, and a Postman collection named `EsemkaReceipt.API.postman_collection.json`. Output type: specification plus prebuilt backend binary. Credential spreadsheet filenames in this folder are tracked in the repository but are not documented further here.
- `it-software/Android/EzemCoffie/`: Specification pack with `EzemKofi_Style.pdf` and `EzemKofi_TP.pdf`, a `Backend API/` folder with a prebuilt .NET backend documented in `Backend API/README.md`, and `Resources/`. The folder name is spelled `EzemCoffie` while the PDFs use `EzemKofi`. Output type: specification plus prebuilt backend binary.

### IT Software API folders: specification and SQL only

- `it-software/Api/EsemkaRailways/`: Specification only implementation folder with `EsemkaRailways.pdf`, `EsemkaRailways.sql`, and a local `README.md`. There is no backend code, so the work product is the design and database script for a railway API.
- `it-software/Api/EsemkaStore/`: Specification only implementation folder with `EsemkaStore.pdf`, `EsemkaStore.sql` for 4 tables, and a local `README.md`. There is no backend code.

### IT Software Desktop folders

- `it-software/Desktop/UbigPos/`: The one Desktop project with complete source code. It is a C# WinForms POS application targeting .NET 9 (`net9.0-windows` in `ubigpos.csproj`, solution in `ubigpos.sln`) with MSSQL data in `MiniKasir.sql`. Source forms include Login Form, Register Form, Main Menu, Menu Dashboard, Menu Barang, and Menu Category, each with designer and resource files, and `Program.cs` is the entry point. The specification PDF `Ubig Pos.pdf` sits beside the source.
- `it-software/Desktop/BromoAirlines/`: Specification pack with `BromoAirlines_TP.pdf` and `BromoAirlines_Style.pdf`, a 10 table SQL script in `Database.sql`, `Resources/`, and a local `README.md`. Output type: specification, SQL, and assets only, with no source code.
- `it-software/Desktop/EsemNet/`: Specification pack with `EsemNet.pdf`, `EsemNet.sql` in UTF-16 encoding, `Resources/`, and a local `README.md`. Output type: specification and SQL only.
- `it-software/Desktop/EsemkaCorporation/`: Specification pack with `EsemkaCorporation_TP.pdf` and a 7 table SQL script in `EsemkaCorporation_DB.sql`, plus a local `README.md`. Output type: specification and SQL only.
- `it-software/Desktop/EsemkaFoodcourt/`: Specification pack with `EsemkaFoodcourt_TP.pdf` and `EsemkaFoodcourt_Style.pdf`, SQL scripts for both MSSQL (`Database-MSSQL.sql`) and MySQL (`Database-MySQL.sql`) covering 10 tables, `Resources/`, and a local `README.md`. Output type: specification, dual dialect SQL, and assets only.
- `it-software/Desktop/EsemkaPolling/`: SQL only pack with `EsemkaPolling.sql` in UTF-16 encoding and a text note, plus a local `README.md`. There is no specification PDF in this folder. Output type: database script only.
- `it-software/Desktop/EsemkaTaskMaster/`: Specification pack with `EsemkaTaskMaster.pdf`, `EsemkaTaskMaster.sql` in UTF-16 encoding, and a local `README.md`. Output type: specification and SQL only.
- `it-software/Desktop/QuizinAja/`: Specification only pack with `QuizinAja_TP.pdf`, `QuizinAja_Style.pdf`, and a local `README.md`, with no SQL script and no source code.
- `it-software/Desktop/[Draft] Soal.pdf`: Draft question PDF stored at the Desktop folder root beside the project folders.

### IT Software Pack Soal: Seleknas 2024 case projects with source

The `Pack Soal/C1/` and `Pack Soal/C2/` folders hold the Seleknas 2024 case projects. Four of them are complete source projects and one WebAPI project is partial. Timestamped `Cases-...` folders and `SyncGraddle` and `SyncNuget` helper folders sit beside the case projects in C1 and C2.

- `it-software/Pack Soal/C1/EsemkaLibrary/`: Complete Android Kotlin source project. Gradle Kotlin DSL builds live in `build.gradle.kts` and `app/build.gradle.kts`, with `gradlew` wrappers, `gradle.properties`, and `settings.gradle.kts`. The app module declares namespace and applicationId `com.seleknas.esemkalibrary`, compileSdk 35, minSdk 33, targetSdk 34, and Kotlin JVM target 1.8, so Android Studio with a current SDK is the expected tool. Entry point: the Android app under `app/`.
- `it-software/Pack Soal/C1/MotorcyclerRepair/`: Complete C# WinForms source project for a motorcycle repair application, using the older .NET Framework project format (`MotorcyclerRepair.csproj` with ToolsVersion 15.0 and TargetFrameworkVersion v4.7.2) with an EF Designer model in `Model1.edmx` and generated context code. Forms include Form1, Form2, MechanicForm, and ProductForm, with product, service, and mechanic classes beside the solution file `MotorcyclerRepair.sln`. Entry point: the WinForms startup form in the project.
- `it-software/Pack Soal/C2/HovRailKiosk/`: Complete C# WinForms source project in the same older format (`HovRailKiosk.csproj`, TargetFrameworkVersion v4.7.2) with an EF Designer model in `Model1.edmx` and generated context code. Forms include BookForm and RouteForm, with City, Route, and RouteDetail classes beside `HovRailKiosk.sln`. Entry point: `Program.cs`.
- `it-software/Pack Soal/C2/Tiks09/`: Complete Android Kotlin source project with the same Gradle layout as EsemkaLibrary. The app module declares namespace and applicationId `com.seleknas.tiks09`, compileSdk 35, minSdk 33, targetSdk 34, and Kotlin JVM target 1.8. Entry point: the Android app under `app/`.
- `it-software/Pack Soal/C2/TiksAPI/`: Partial C# WebAPI source project on .NET 8 (`net8.0` with the `Microsoft.NET.Sdk.Web` SDK in `TiksAPI.csproj`) using EF Core for SQL Server (`Microsoft.EntityFrameworkCore.SqlServer`) and Swashbuckle for OpenAPI (`Swashbuckle.AspNetCore`), with no EF migrations included. The single controller `Controllers/SemuaController.cs` exposes `POST Login`, `GET Home/PreviewMovie`, `GET Home/NewMovies`, `GET Movie/{id}/Photo`, `POST Buy`, `GET Movie/{id}`, and `GET Tickets/{id}` over models for Genre, Movie, MovieGenre, Schedule, Theater, Transaction, TransactionDetail, and User, with `Program.cs` as entry point and `TiksAPI.http` beside the solution for manual requests. Output type: runnable WebAPI source, partial because migrations are absent.

### IT Software Pack Soal: question packs without source

- `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/Desktop 1/`: East Java provincial Desktop case 1 pack with `TP_Desktop01_LKSProv2024.pdf` and `CurrencyConverter.sql`. Output type: specification and SQL only.
- `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/Desktop 2 (Case)/`: East Java provincial Desktop case 2 pack with `TP_Desktop02_LKSProv2024.pdf` and `EsemkaLibrary.sql`. Output type: specification and SQL only.
- `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/Mobile 01/`: East Java provincial Mobile case 1 pack with style and task PDFs (`Mobile 1_Style.pdf`, `Mobile 1_TP.pdf`), a `Backend API/` folder, and `Resources/`. Output type: specification pack with backend folder, no mobile source at this level.
- `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/Mobile 02/`: East Java provincial Mobile case 2 pack with style and task PDFs (`Mobile 2_Style.pdf`, `Mobile 2_TP.pdf`), a `Backend API/` folder, and `Resources/`.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_Desktop1/`: GrocerSeeker national Desktop case 1 with `GrocerSeeker_TP.pdf` and two SQL variants (`GrocerSeeker_DB.sql` and `GrocerSeeker_DB_Rev.sql`). Output type: specification and SQL only, no source code.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_Desktop2/`: MarathonSimulation national Desktop case 2 with `MarathonSimulation_TP.pdf`, the same task as a `.docx`, and `MarathonSimulation_DB.sql`. Output type: specification and SQL only.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_Mobile/`: National Mobile pack with `LKSN2024_Mobile_TP.pdf`, `LKSN2024_Mobile_Style.pdf`, an `Assets/` folder, and a `Web API/` folder. Output type: specification pack, no mobile source at this level.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_WebAPI/`: National WebAPI pack with `LKSN2024_WEBAPI_TP.pdf`, `ERD.pdf`, `sakurasushi.sql`, a Postman collection named `SakuraSushi API.postman_collection.json`, and a `WebAPI Example/` folder. This is the Sakura Sushi WebAPI referenced in the prebuilt backend notes. Output type: specification, SQL, ERD, and example material.

### Web Technology client side module: BOMSKUY game

- `web-technology/MODULE_CLIENT_SIDE.docx`: Specification document for the client side module. The game below was verified against its 41 items in the specification, and all 41 items are implemented.
- `web-technology/MODULE_CLIENT_MEDIA/`: BOMSKUY and BOMBSKUY browser game in Vanilla JS with ES5 only and no modules, a Bomberman style grid game on a 1000x600 canvas. Play starts at the welcome screen, then username, then difficulty Easy, Medium, or Hard, then a 3 second countdown, then the game with player, walls, dogs, bombs, and items. The player starts at the top left with 3 hearts and a walking animation, dog AI chases the player, bombs explode after 5 seconds covering 1 box in each direction with TNT doubling the range, and heart, tnt, and ice items appear from destroyed walls and add marks to the player. Pause works with Esc or the Continue button, freezing lasts 5 seconds, the score is saved in localStorage, and the leaderboard is sorted by walls, tnts, and ices. Output type: static browser game with no build step. For submission, rename the folder to `XX_CLIENT_MODULE/` where XX is the PC number, zip it, and upload it. A packaged `XX_CLIENT_MODULE.zip` already sits in this folder.
- `web-technology/MODULE_CLIENT_MEDIA/index.html`: Entry file for the BOMSKUY game (268 lines), loading `script.js` (793 lines, ES5 style with `var` and no `const`, `let`, arrow functions, template literals, or modules) and `style.css` (745 lines) from the same folder.
- `web-technology/MODULE_CLIENT_MEDIA/Images/`: Sprite and background assets for the game, including player character frames in four directions, dog frames in four directions, bomb and explosion frames, heart and heart indicator frames, ice and tnt item images, wall and cracked wall tiles, and background and logo images.
- `web-technology/MODULE_CLIENT_MEDIA/Example/`: Ten screenshot files covering the welcome screen, instructions, six gameplay frames, the game over screen, and the leaderboard screen. The welcome shot is `01.%20Welcome.jpg` in web path form.

### Web Technology server side module: car instalment platform

- `web-technology/MODULE_SERVER_SIDE.docx`: Specification document for the server side module, the car instalment platform.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Full stack car instalment platform built from a Laravel REST API plus a React SPA. It contains a development copy (`accounts/`, `back_end/`, `database/`, `front_end/`, `templates-gui/`) and the submission copy `XX_SERVER_MODULE/`. The stack is Laravel 12 with Sanctum token auth on the backend and React 19 with Vite 7, react-router-dom 7, and Axios on the frontend, with Bootstrap 4 templates used for UI consistency in the GUI template folder.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/back_end/`: Laravel development backend. `composer.json` requires PHP ^8.2, `laravel/framework` ^12.0, and `laravel/sanctum` ^4.0, and `package.json` carries Vite scripts (`dev` runs Vite, `build` runs `vite build`). Code lives in `app/Http` controllers, `app/Models`, and `app/Providers`, with routes in `routes/api.php`, `routes/web.php`, and `routes/console.php`, plus `config/`, `database/` migrations and seeders, `public/`, `bootstrap/app.php`, `artisan`, and `phpunit.xml` for tests. The example environment file named `.env.example` sits in this folder and its contents are not reproduced here.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/front_end/`: React development frontend. `package.json` requires react ^19.1.1, react-dom ^19.1.1, react-router-dom ^7.8.2, and axios ^1.11.0, with scripts for `dev` (Vite), `build` (Vite build), `lint` (ESLint), and `preview` (Vite preview). Source lives in `src/` with `App.jsx`, `main.jsx`, `pages/`, `components/`, `services/`, `assets/`, and `styles.css`, served from the root `index.html`. The local `README.md` is the stock React plus Vite template note.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/templates-gui/`: Bootstrap 4 GUI template pages used for UI consistency, with `index.html` at the root, `dashboard/index.html`, `data_validation/create.html`, and `installment/index.html` plus `installment/show.html`, and shared `assets/`.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/database/`: Database source files for the platform, holding `db-dump.sql` in MySQL format with schema and seed data, plus the ER diagram as `db-diagram.pdf` generated from the Mermaid source `db-diagram.mmd` in the same folder.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/accounts/`: Account spreadsheet folder holding `example-society-accounts.xlsx`. The contents of spreadsheet and credential style files are not reproduced here; use the seed data in the backend for sample accounts instead.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/BACKEND/`: Submission copy of the Laravel backend with no `node_modules`, holding `app/` models, controllers, resources, and requests, `config/`, `database/migrations` and `database/seeders`, `public/`, `routes/api.php`, `bootstrap/app.php`, `composer.json`, `artisan`, and `.env.example`.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/FRONTEND/`: Submission copy of the built React app, holding `index.html` and bundled assets under `assets/index-*.{js,css}`.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/db-dump.sql`: MySQL format schema and seed data for the submission package.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/db-diagram.pdf`: ER diagram for the submission package.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/postman_collection.json`: Postman collection with 19 API requests and the collection variable `{{base_url}}`. The collection exercises the full flow from login through application handling.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: REST API under the `/api/v1/` prefix. Society endpoints are `POST /auth/login`, `POST /auth/logout`, `POST /validation`, `GET /validations`, `GET /instalment_cars`, `GET /instalment_cars/{id}`, `POST /applications`, and `GET /applications`. Officer endpoints are `POST /officer/login` plus CRUD for `/officer/{brands,regionals,societies,installments,available-months}`. Validator endpoints are `POST /validator/login`, `/validator/validations` for the pending list, and `PUT /validator/validations/{id}` to approve or reject.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Seeded sample accounts are documented in the seed data for society accounts with id_card_number 20210001 to 20210045, officer accounts officer1 to officer75, and validator accounts validator1 to validator75. Password values for these seeded accounts are intentionally not printed here.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Notes on deviations from the specification. The specification says Laravel 11.x and React 18.x, while this project uses Laravel 12.x and React 19.x. The APIs are identical or compatible, response JSON shapes were verified end to end with curl, and the Postman collection covers the full flow.

### Repository files

- `.gitattributes`: Git attributes for this repository.
- `.gitignore`: Git ignore rules for this repository.
- `LICENSE`: MIT License text for this repository, with third-party specifications and assets keeping their respective rights as noted in the License section.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, and `.github/PULL_REQUEST_TEMPLATE.md`: Contribution, conduct, security reporting, and pull request guidance for this repository.

## Project Structure

```text
ai/
CODE_OF_CONDUCT.md
CONTRIBUTING.md
.gitattributes
.github/
.gitignore
it-software/
LICENSE
README.md
SECURITY.md
web-technology/
```

## Running the Project

Prerequisites: varies by subproject; see the README or config inside each module folder.

There is no single entry point for the whole repository. Open the module folder you want and follow the instructions for that subproject. Per area prerequisites are Python 3.8+ for the AI module, Android Studio with an Android SDK for the Kotlin Android projects, Visual Studio for the .NET desktop and API projects, Node.js where a web subproject needs it, PHP 8.2 or newer for the Laravel server side module, a database server such as MSSQL, MySQL, or SQLite depending on the project, and Git for cloning the repository.

- AI module: install dependencies with `pip install numpy pandas matplotlib seaborn`. Tkinter ships with the standard Python installation and with Anaconda. Run `python ai/main.py` to train the Decision Tree classification model, run `python ai/gui.py` to open the model testing GUI, and open `ai/main.ipynb` in Jupyter Notebook or VS Code for the interactive demo of Modules A to D.
- Android and Seleknas Kotlin projects: open Android Studio and import the project from `it-software/Android/[NamaApp]` for the Android folders, or from `it-software/Pack Soal/C1/EsemkaLibrary` and `it-software/Pack Soal/C2/Tiks09` for the Seleknas Kotlin projects, which declare compileSdk 35, minSdk 33, and targetSdk 34. Set up the SDK and emulator if needed, build and run the app on a device or emulator, and start the API server first when the project has a backend folder. The five folders under `it-software/Android/` mostly hold prebuilt backends, so read the backend README named in Project Contents for those.
- Desktop apps with source: open Visual Studio and load `it-software/Desktop/UbigPos/ubigpos.sln` for the .NET 9 WinForms POS project, import `MiniKasir.sql` into MSSQL, update the connection string in the application code, then build and run the application. The Seleknas desktop projects `MotorcyclerRepair` and `HovRailKiosk` use the older .NET Framework 4.7.2 project format with EF Designer models, so open their `.sln` files in Visual Studio and import the matching SQL from the case folder before building.
- Desktop and question packs without source: most folders under `it-software/Desktop/` and `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/` and `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/` contain only a specification PDF, SQL scripts, and assets. Import the `.sql` file into an MSSQL or MySQL server as named in each folder, and use the PDF as the task specification. There is no application to build in those folders.
- API projects with source: for a .NET API such as `it-software/Pack Soal/C2/TiksAPI`, run `dotnet run` in the project folder. For a Node.js API, run `npm install` and then `npm start`. Test the API with Postman or a similar tool, including the Postman collections stored in the EsemkaRecipes Android folder and the national WebAPI pack.
- Web game: open `web-technology/MODULE_CLIENT_MEDIA/index.html` in a modern browser such as Chrome or Firefox, enter a username, choose a difficulty level, and play with keyboard controls. The leaderboard and stats appear at the end of the game. Paths are relative, so `file://` works, and the page can be opened with `xdg-open index.html` on Linux or `open index.html` on macOS. No build step or server is required.
- Server side module: the production frontend build is already in `front_end/dist` and in `XX_SERVER_MODULE/FRONTEND/`. For the backend, copy `.env.example` to `.env`, adjust the database settings when using MySQL, run `php artisan key:generate`, run `php artisan migrate --seed`, and serve the backend with `php artisan serve --port=8000`. For frontend development, run `npm install` and then `npm run dev` in `web-technology/MODULE_SERVER_SIDE_MEDIA/front_end/`, or `npm run build` for a production build. For the easiest static check, serve the `front_end/dist` folder with `python3 -m http.server 5500`. For production, serve both parts under the same Apache or nginx host as `<host>/XX_SERVER_MODULE/BACKEND` rewritten to `BACKEND/public/index.php` and `<host>/XX_SERVER_MODULE/FRONTEND` as static files. Laravel `public/index.php` strips the BACKEND prefix automatically.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.

Third-party specifications and assets in this repository keep their respective rights.
