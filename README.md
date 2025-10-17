# Create virtual env
```bash
python3 -m venv .venv

```
# activate the env
```bash
source .venv/bin/activate
```

# deactivate
```bash
deactivate
```


# gitignore
```bash
echo "*" > .venv/.gitignore
```

# update requirements.txt for all installed packages
```bash
pip freeze > requirements.txt
```

# install all packages from requirements.txt
```bash
pip install -r requirements.txt
```

# check all installed packages list
```bash
pip list
```