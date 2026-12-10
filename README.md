# CSB2026_Project

## Running the application locally

The application requires Python (3.11. recommended), PostgreSQL and Git. These instructions apply to Linux, macOS and Windows.

Clone the repository:

```
git clone https://github.com/toppahattu/CSB2026_Project.git
cd CSB2026_Project
```

Create and activate a Python virtual environment.

Linux and macOS:

```
python3 -m venv venv
source venv/bin/activate
```

Windows (PowerShell):

```
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
```

Install the required dependencies:

```
pip install -r requirements.txt
```

### Database
Ensure you have PostgreSQL installed on your computer.

#### Option 1: University of Helsinki local PostgreSQL installation

If you are using a laptop provided by the University of Helsinki, a version of PostgreSQL suitable for this project can be installed using [these instructions.](https://github.com/hy-tsoha/local-pg)

Initialize the database:

```
psql -f schema.sql
```

Create a .env file in the project root with following variables replacing <myuser> with your username:

```
DATABASE_URL=postgresql:///myuser?host=/home/myuser/pgsql/sock
SECRET_KEY=replace_with_random_secret_key
```

#### Option 2: Standard PostgreSQL installation

Connect to PostgreSQL using an account with administrative privileges and create a database and a database user:

```
CREATE USER golfuser WITH PASSWORD 'localpassword';
CREATE DATABASE golfdb OWNER golfuser;
```

Initialize the database:

```
psql -h localhost -U golfuser -d golfdb -f schema.sql
```

Create a .env file in the project root with the following variables:

DATABASE_URL=postgresql://golfuser:localpassword@localhost:5432/golfdb
SECRET_KEY=replace_with_random_secret_key

### Starting the application

A random secret key for the .env file can be generated with:

```
python -c "import secrets; print(secrets.token_hex(32))"
```

Make sure you have PostgreSQL running and start the application:

```
flask run
```

The application is available at http://localhost:5000. The database is initially empty, so users and golf courses must be created through the application. An internet connection is required for address geocoding when adding or editing courses.