# Riwi-Sports

## 1. Project Description

This project shows a basic data analysis for the Riwi Sports store.
It includes information about customers, orders, products, and categories.
You can use the Jupyter Notebook to connect, explore, and visualize data.

---

## 2. Restore the Database

1. Open **pgAdmin** or the **PostgreSQL terminal**.
2. Create a new database:

   ```sql
   CREATE DATABASE riwisports;
   ```
3. Restore the file **RiwiSport.sql**:

   * In pgAdmin: right-click the new database -> Restore -> select the `.sql` file.
   

---

## 3. Install Python and Create a Virtual Environment

1. Make sure you have **Python 3.8 or newer**.
2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Activate it:

   * On Windows:

     ```bash
     .venv\Scripts\activate
     ```
   * On Linux/Mac:

     ```bash
     source .venv/bin/activate
     ```

---

## 4. Install Required Libraries

Install the main dependencies:

```bash
pip install -r requeriments.txt
```

---

## 5. Configure Database Connection

In the notebook, connect to your PostgreSQL database using your own credentials:

```python
from sqlalchemy import create_engine

user = "your_user"
password = "your_password"
host = "localhost"
port = "5432"
database = "your_database"

engine = create_engine(f"postgres+psycopg2://{user}:{password}@{host}:{port}/{database}")
```

---

## 6. Run the Notebook

1. Open the file **Riwi_sports_analitics.ipynb**.
2. Run each cell in order:

   * Connect to the database
   * Load and explore the tables
   * Make calculations
   * Create visualizations

---

## 7. Dependencies

* psycopg2-binary
* pandas
* matplotlib
* sqlalchemy
* python-dotenv
* numpy
* seaborn


### Andres Palacio 
* E-mail: aandrespalacio29@gmail.com
* Phone Number: 301738425
* Git Hub: AndresJPF