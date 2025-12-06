### Linux Project Setup

```shell
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 ./app.py
```

CTRL+C to break. ```deactivate``` to clean up.

### Windows Project Setup

1. Comment out ```import fcntl``` line 11.
2. Comment out ```load_tickets``` lines 44-60.
3. Uncomment top ```load_tickets```. lines 35 - 42.
4. Enable Debugging at EOF.

```shell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

CTRL+C to break. ```deactivate``` to clean up.