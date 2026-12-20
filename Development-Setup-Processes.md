Run commands from the root of a [GoobyDesk source checkout](https://github.com/GoobyFRS/GoobyDesk). The application loads `./prod_data/configuration.yml` and `.env` relative to its working directory. Start with the seed files and configuration described in the [deployment guide](Production-Deployment-Guide); use a separate development directory and change the configured log path to a writable location.

Set a unique `FLASKAPP_SECRET_KEY` in `.env` and replace the seeded administrator password hash before use. Leave all three `CF_TURNSTILE_` values blank, as in the sample `.env`, to disable Cloudflare Turnstile. If you set only some of them, every form submission is rejected, including logins.

## Linux

```shell
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Windows PowerShell

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Stop the server with Ctrl+C and run `deactivate` to leave the virtual environment. `python app.py` runs Flask's development server, not a production server. The application configures secure session cookies, so an ordinary HTTP local connection may not retain a login; use HTTPS for meaningful login testing rather than relying on a plain HTTP deployment.
