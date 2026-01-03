# THT Bank Backend

## How to Deploy on Render
1. Push this file to GitHub.
2. Go to [Render](https://render.com) and create a new Web Service.
3. Connect your GitHub repo.
4. Set build command:
```
pip install -r requirements.txt
```
5. Set start command:
```
uvicorn main:app --host 0.0.0.0 --port 8000
```
