# LKS Project Repository

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This repository collects LKS (Lomba Kompetensi Siswa) practice projects and modules for IT Software, AI, and Web Technology. Some folders contain complete source code, while many IT Software folders contain only specification PDFs, SQL files, and image assets. It was assembled for competition practice by learners and developers from beginner to advanced level.

## Project Contents

- `ai/`: LKS AI Kabupaten Malang 2025 module with `main.py`, `main.ipynb`, `gui.py`, `model.py`, and `assets/` holding `dataset.csv`, the technical guide PDF `Petunjuk Teknis LKS Kabupaten Malang 2025.pdf`, and `Suplemen Dataset LKS AI Kabupaten Malang 2025.docx`.
- `ai/main.py`: Module A Data Preparation and EDA (60 minutes) with data preparation, missing value handling, feature and class label analysis, and initial data visualisation, plus Module B Data Classification (120 minutes) with preprocessing, an 80:20 train test split, a manual Decision Tree implementation, decision tree visualisation, and feature importance analysis, plus Module C Model Evaluation (60 minutes) with confusion matrix, accuracy, precision, recall, F1 score, evaluation visualisation, and model optimisation.
- `ai/main.ipynb`: Interactive notebook demo for Modules A to D, and the second main file for Module B alongside `ai/main.py`.
- `ai/gui.py`: Module D GUI for testing new data (120 minutes) with dynamic input fields, real time prediction, input validation, and error handling.
- `it-software/`: LKS IT Software collection where most folders hold specification PDFs and image assets and only a few folders contain source code. See `it-software/README.md` for the breakdown per project.
- `it-software/Android/`: Five Android projects named EsemkaBakery, EsemkaGym, EsemkaPetition, EsemkaRecipes, and EzemCoffie. Several folders in this group hold publish artifacts only under `Backend/` (`Backend/*.dll` and `Backend/*.exe`) with no source code, including a WebAPI folder for Sakura Sushi, Voto, and EsemkaLibrary, and one Spring Boot project named EsemkaGym.
- `it-software/Api/EsemkaRailways`: Specification PDF and SQL only, with no backend.
- `it-software/Api/EsemkaStore`: Specification PDF and SQL for 4 tables only, with no backend.
- `it-software/Desktop/`: Seven specification only desktop projects named BromoAirlines, EsemNet, EsemkaCorporation, EsemkaFoodcourt, EsemkaPolling, EsemkaTaskMaster, and QuizinAja, with specification, SQL, and assets only.
- `it-software/Desktop/UbigPos`: Complete source code for a C# WinForms POS application on .NET 9 with MSSQL.
- `it-software/Pack Soal/C1/EsemkaLibrary`: Complete source code for an Android Kotlin project from seleknas 2024.
- `it-software/Pack Soal/C1/MotorcyclerRepair`: Complete source code for a C# WinForms project with EF Designer from seleknas 2024.
- `it-software/Pack Soal/C2/HovRailKiosk`: Complete source code for a C# WinForms project with EF Designer from seleknas 2024.
- `it-software/Pack Soal/C2/Tiks09`: Complete source code for an Android Kotlin project from seleknas 2024.
- `it-software/Pack Soal/C2/TiksAPI`: Partial source code for a C# WebAPI project with EF and no migrations.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_Desktop1`: GrocerSeeker specification with two SQL variants and no source code.
- `it-software/Pack Soal/SOAL LKS NASIONAL ITSSB 2024/LKSN2024_Desktop2`: MarathonSimulation specification with SQL and no source code.
- `it-software/Pack Soal/SOAL LKS JATIM ITSSB 2024/`: East Java LKS ITSSB 2024 question pack folder.
- `web-technology/MODULE_CLIENT_SIDE.docx`: Specification for the client side module. The game below was verified against its 41 items, and all 41 items are implemented.
- `web-technology/MODULE_CLIENT_MEDIA/`: BOMSKUY and BOMBSKUY browser game in Vanilla JS with ES5 only and no modules, a Bomberman style grid game on a 1000x600 canvas. Play starts at the welcome screen, then username, then difficulty Easy, Medium, or Hard, then a 3 second countdown, then the game with player, walls, dogs, bombs, and items. The player starts at the top left with 3 hearts and a walking animation, dog AI chases the player, bombs explode after 5 seconds covering 1 box in each direction with TNT doubling the range, and heart, tnt, and ice items appear from destroyed walls and add marks to the player. Pause works with Esc or the Continue button, freezing lasts 5 seconds, the score is saved in localStorage, and the leaderboard is sorted by walls, tnts, and ices. Main files are `index.html`, `script.js`, and `style.css`, with `Images/` at the folder root. For submission, rename the folder to `XX_CLIENT_MODULE/` where XX is the PC number, zip it, and upload it.
- `web-technology/MODULE_CLIENT_MEDIA/index.html`: Entry file for the BOMSKUY game, along with `script.js` and `style.css` in the same folder.
- `web-technology/MODULE_CLIENT_MEDIA/Example/01.%20Welcome.jpg`: Screenshot of the BOMSKUY Game welcome screen.
- `web-technology/MODULE_SERVER_SIDE.docx`: Specification for the server side module, the car instalment platform.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Full stack car instalment platform with a Laravel REST API and a React SPA. The stack is Laravel 12 with Sanctum token auth, React 19, Vite 7, react-router-dom 7, Axios, and Bootstrap 4 templates for UI consistency. Development folders are `accounts/`, `back_end/`, `database/`, `front_end/`, and `templates-gui/` alongside the `XX_SERVER_MODULE/` submission folder.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/BACKEND/`: Laravel project with no `node_modules`, holding `app/` models, controllers, resources, and requests, `config/`, `database/migrations` and `database/seeders`, `public/`, `routes/api.php`, `bootstrap/app.php`, `composer.json`, `artisan`, and `.env.example`.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/FRONTEND/`: Vite built React app with `index.html` and `assets/index-*.{js,css}`.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/db-dump.sql`: MySQL format schema and seed data.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/db-diagram.pdf`: ER diagram. The ERD was generated from Mermaid source.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/XX_SERVER_MODULE/postman_collection.json`: Postman collection with 19 API requests and the collection variable `{{base_url}}`. The collection exercises the full flow.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: REST API under the `/api/v1/` prefix. Society endpoints are `POST /auth/login`, `POST /auth/logout`, `POST /validation`, `GET /validations`, `GET /instalment_cars`, `GET /instalment_cars/{id}`, `POST /applications`, and `GET /applications`. Officer endpoints are `POST /officer/login` plus CRUD for `/officer/{brands,regionals,societies,installments,available-months}`. Validator endpoints are `POST /validator/login`, `/validator/validations` for the pending list, and `PUT /validator/validations/{id}` to approve or reject.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Seeded sample accounts are documented in the seed data for society accounts with id_card_number 20210001 to 20210045, officer accounts officer1 to officer75, and validator accounts validator1 to validator75.
- `web-technology/MODULE_SERVER_SIDE_MEDIA/`: Notes on deviations from the specification. The specification says Laravel 11.x and React 18.x, while this project uses Laravel 12.x and React 19.x. The APIs are identical or compatible, response JSON shapes were verified end to end with curl, and the Postman collection covers the full flow.
- `.gitattributes`: Git attributes for this repository.
- `.gitignore`: Git ignore rules for this repository.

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

There is no single entry point for the whole repository. Open the module folder you want and follow the instructions for that subproject. Tools named for the subprojects are Python 3.8+ for the AI module, Android Studio for Android projects, Visual Studio for desktop projects, Node.js where a web subproject needs it, a database server such as MSSQL, MySQL, or SQLite depending on the project, and Git for cloning the repository.

- AI module: install dependencies with `pip install numpy pandas matplotlib seaborn`. Tkinter ships with the standard Python installation and with Anaconda. Run `python ai/main.py` to train the Decision Tree classification model, run `python ai/gui.py` to open the model testing GUI, and open `ai/main.ipynb` in Jupyter Notebook or VS Code for the interactive demo of Modules A to D.
- Android apps: open Android Studio and import the project from `it-software/Android/[NamaApp]`. Set up the SDK and emulator if needed, build and run the app on a device or emulator, and start the API server first when the project has a backend folder.
- Desktop apps: open Visual Studio and load the project from `it-software/Desktop/[NamaApp]`. Import the `.sql` file into an MSSQL or MySQL server, update the connection string in the application code, then build and run the application.
- API projects: for a .NET API, run `dotnet run` in the project folder. For a Node.js API, run `npm install` and then `npm start`. Test the API with Postman or a similar tool.
- Web game: open `web-technology/MODULE_CLIENT_MEDIA/index.html` in a modern browser such as Chrome or Firefox, enter a username, choose a difficulty level, and play with keyboard controls. The leaderboard and stats appear at the end of the game. Paths are relative, so `file://` works, and the page can be opened with `xdg-open index.html` on Linux or `open index.html` on macOS.
- Server side module: the production frontend build is already in `front_end/dist`. For the backend, copy `.env.example` to `.env`, adjust the database settings when using MySQL, run `php artisan key:generate`, run `php artisan migrate --seed`, and serve the backend with `php artisan serve --port=8000`. For the easiest frontend setup, serve the `front_end/dist` folder with `python3 -m http.server 5500`. For production, serve both parts under the same Apache or nginx host as `<host>/XX_SERVER_MODULE/BACKEND` rewritten to `BACKEND/public/index.php` and `<host>/XX_SERVER_MODULE/FRONTEND` as static files. Laravel `public/index.php` strips the BACKEND prefix automatically.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.

Third-party specifications and assets in this repository keep their respective rights.
