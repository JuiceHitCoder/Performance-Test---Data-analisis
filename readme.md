# Sales Analysis for RIWI Sport

This project contains a sales and customer data analysis for the company RIWI Sport, conducted as part of the Data Analytics performance test.

## Objective

The objective of the analysis is to measure customer and sales behavior to identify patterns and generate insights that can guide business actions by category and city.

## Project Structure

- `analisis_RIWI_Sport_Nelson-Salcedo.ipynb`: The Jupyter Notebook containing the entire analysis process, from the database connection to the insight generation.
- `informe_RIWI_Sport.md`: An executive report summarizing the key findings, main insight, and strategic recommendation.
- `.env.example`: An example file for configuring environment variables. **Note:** It must be renamed to `.env` and filled with the actual credentials.
- `README.md`: This file.
- `requirements.txt`: File with all the necessary libraries.
- `RiwiSport.sql`: File for creating the Database.
- `Public`: Folder with pictures for the 'Informe_RIWI...'.

## Requirements and Dependencies

To run this project, you need Python 3.8+ and the following libraries:

- pandas
- numpy
- sqlalchemy
- psycopg2-binary
- matplotlib
- seaborn
- python-dotenv
- jupyterlab (or the Jupyter extension for VS Code)

## Execution Instructions

1.  **Restore the Database:**
    -   Ensure you have a running PostgreSQL server.
    -   Create a new database (e.g., `riwi_sport_db`).
    -   Restore the database using the `RiwiSport.sql` file.

2.  **Set up the Environment:**
    -   Clone or download this repository.
    -   It is recommended to create and activate a virtual environment:
      ```bash
      python -m venv venv
      # On Windows:
      .\venv\Scripts\activate
      # On macOS/Linux:
      source venv/bin/activate
      ```
    -   Install the dependencies:
      ```bash
      pip install -r requirements.txt
      ```

3.  **Configure Environment Variables:**
    -   Rename the `.env.example` file to `.env`.
    -   Open the `.env` file and edit the credentials to match your PostgreSQL database configuration.

4.  **Run the Analysis:**
    -   Open the `analisis_RIWI_Sport_Nelson-Salcedo.ipynb` file in JupyterLab or VS Code.
    -   Make sure to select the kernel from the `venv` virtual environment.
    -   Run the cells in order.