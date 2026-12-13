# Arabic task list

A small Streamlit app for managing a personal checklist in Arabic. Enter a task and press Enter to save it. Checking a task removes it from the list.

```bash
python -m pip install streamlit
python -m streamlit run wep.py
```

[The interface](wep.py) uses Streamlit session state for input. [The storage functions](functions.py) persist tasks in `todos.txt`. Everyone using the same instance shares that file, so this version is intended for local use.

Compare the [desktop version](https://github.com/AbdullahSultan-IT/Todo-app) to see how the same file-based design works with a GUI event loop.
