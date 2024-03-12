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