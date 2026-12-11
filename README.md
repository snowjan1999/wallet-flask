# Wallet face login, Linux Flask version

Here is a Linux Flask project in Python that handles this case. Signs a user into a mobile wallet with a live face check.

Used for login and small payments. Big transfers ask for a second check.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

Not production code. Review the thresholds before you ship anything.
