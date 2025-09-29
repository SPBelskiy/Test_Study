# dogAPI
A basic REST API developed in Python using Flask.

## Files
* `Pipfile` - dependency list for pipenv
* `Pipfile.lock` - confirm requirements are the correct version
* `dogAPI.py` - simple restful API
* `dogs.json` - JSON formatted local datastore
* `README.md` - A quick explanation

## Installation
**Prereqs:**
* Python 3.7
* Pipenv

#### Clone repository:
    git clone https://github.com/vmannello/dogAPI
#### Install dependencies:
    pipenv install
#### Run server:
    pipenv run python dogAPI.py
    
# ModuleNotFoundError: No module named 'requests' in Python
# !!! Make sure your IDE is using the correct Python version
1. In VSCode, you can press CTRL + Shift + P or (⌘ + Shift + P on Mac) to open the command palette.

1.1 Then type "Python select interpreter" in the field.
1.2 Then Select the correct Python version from the dropdown menu.
