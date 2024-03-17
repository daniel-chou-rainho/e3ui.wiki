# Dependency Graph

```mermaid
graph TD;
    main.py-->|imports|graph_window.py;
    graph_window.py-->|imports|file_dialog_service.py;
    graph_window.py-->|imports|graph_service.py;
    graph_window.py-->|imports|data_service.py;
```

* `main.py`:                 Entry point of the application. Initializes the main window.
* `graph_window.py`:         Main application window with buttons, dropdown, and graph area.
* `file_dialog_service.py`:  Handles opening the file dialog to select CSV files.
* `graph_service.py`:        Responsible for plotting graphs.
* `data_service.py`:         Manages loading and filtering data from CSV files.