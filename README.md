# 📎 Quick Links

https://hub.docker.com/repository/docker/edocidss22/final_part3/general

## Checklist for Module 12:User and Calculation Route Checklist
- [x] [Registration and Login] (tests/integration/test_user_routes.py) verify password and registration hashing, reject duplicate usernames and emails, and check that valid credentials pass and invalid credentials receive 401
- [x] [Calculation Routes] (tests/integration/test_calculator_routes.py) verify list, retrieve, update, create, and delete, along with 404 responses for missing calculations and a 400 response for division by zero
- [Successful GitHub Actions run] (https://github.com/ek246/final_part3/actions/runs/46498764535) passed the tests, security scan, and deployment. The matching Docker image is  [`edocidss22/final_part3:0288bcb5269c08ca1cb7e8ab99b18ba43675b2d3`](https://hub.docker.com/r/edocidss22/final_part3/tags?name=0288bcb5269c08ca1cb7e8ab99b18ba43675b2d3).   
## Testing
Run Docker, open Bash in the project folder, and run the following commands:
- cd module9_is601
- source venv312/bin/activate
- pip install -r requirements.txt
- docker compose up -d db
- export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/fastapi_db"
- export TEST_DATABASE_URL="postgresql://postgres:postgres@localhost:5432/fastapi_test_db"
- pytest  
These commands assume that you already have the `fastapi_test_db` database created
## Documentation

documentation folder containing screenshots is included. It contains:

- Cpllection of screenshots of successful GitHub Actions and application running in browser:
[Collection of required screenshots](documentation/Module_12_screenshots.docx)
