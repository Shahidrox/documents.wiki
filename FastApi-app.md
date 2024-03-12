## Directory:
```
.
├── backend
│   └── .env                        # Environment variable
│   └── backend.dockerfile          # Docker configurations
│   └── app
│       └── main.py                 # Main application setup
│       └── requirements.txt        # used packages with version
│       └── src
│           └── core                # Main confugration
│           └── db.                 # Database setup
│           └── models              # Table structures
│           └── controllers         # Backend logic
│           └── services            # Common functions
│           └── routes              # Set routes 
│           └── admin(View) or API  # Return as an HTML or JSON for API
├── docker-compose.yml
```

## get started

* Install FastAPI
  ```python
     pip install "fastapi[all]"
  ```
  ```python
     pip install "uvicorn[standard]"
  ```

* First Steps

  The simplest FastAPI file could look like this:

  `main.py`
  ```python
     from fastapi import FastAPI

     app = FastAPI()

     @app.get("/")
     async def root():
       return {"message": "Hello World"}
  ```
* Run the live server:
  ```python
     uvicorn main:app --reload
  ```

* Interactive API docs

  ```
     http://localhost:8000/docs
     http://localhost:8000/redoc
  ```
| `http://localhost:8000/docs` | `http://localhost:8000/redoc` |
| ------------- | ------------- |
| <img src="https://github.com/Shahidrox/documents/assets/3455738/e734795e-a7b2-423a-88e6-0bb98bbc757e" width="100%"> | <img src="https://github.com/Shahidrox/documents/assets/3455738/b80f8666-1a21-4c41-87e0-19227a950ba1" width="100%"> |
