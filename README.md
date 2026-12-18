# Marshalling Lab
Group members: NAME (ID), NAME (ID), NAME (ID)

Run: `pip install -r requirements.txt`, then `python app.py`, then open http://127.0.0.1:5000

Deploy (Render web service): build `pip install -r requirements.txt`, start `gunicorn app:app`.
Free instances lose records.db when they restart or sleep.

## API
| Method | Path | Purpose | Success |
|---|---|---|---|
| POST | /api/marshal | Object to bytes | 200 |
| POST | /api/unmarshal | Bytes to object | 200 |
| GET | /api/records, /api/records/{roll} | Read records | 200 |
| POST | /api/records | Add a record | 201 |
| PUT | /api/records/{roll} | Update a record | 200 |
| DELETE | /api/records/{roll} | Delete a record | 204 |

Errors: 400 invalid input, 404 not found, 409 duplicate roll number.
