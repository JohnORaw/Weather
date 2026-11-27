# Environment
Add 
```
/mvenv/
```
To .gitignore to prevent the myenv folder from synching to GITHUB

During class in November 2026, we discovered issues with this working. This seems to be a Python 3.15 problem. This exercise is only proven working with Python 3.12.
 
To update before beginning, type 
```
python.exe -m pip install --upgrade pip
``` 

This project used venvs, if you want to use PIP, no choice anymore!. 
Clone the project from GITHUB.
To create the venv in the project folder (Windows), type

```
py -m venv myenv
```
To activate the project (Windows), open a terminal window in VSCode and type

```
\myenv\Scripts\activate.ps1
```

To install the requirements, type 
```
pip install -r requirements.txt
```

If the requirements change, to record the requirements from the repo, type 
```
pip freeze > requirements.txt
```
