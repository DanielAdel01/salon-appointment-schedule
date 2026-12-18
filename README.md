# Salon Appointment Scheduler

A Bash-based salon appointment scheduling system built using PostgreSQL as part of the freeCodeCamp Relational Database Certification.

## Features

- Displays available salon services.
- Allows customers to book appointments.
- Registers new customers using their phone numbers.
- Recognizes returning customers.
- Stores customer and appointment information in a PostgreSQL database.
- Validates service selections and handles invalid service IDs.

## Technologies Used

- Bash
- PostgreSQL
- SQL

## Database Structure

The database contains three tables:

- **customers:** Stores customer IDs, phone numbers, and names.
- **services:** Stores available salon services.
- **appointments:** Stores appointment IDs, customer IDs, service IDs, and appointment times.

## Available Services

1. Cut
2. Shave Only
3. Cut and Shave

## How to Run

1. Make sure PostgreSQL is installed and running.
2. Create the `salon` database.
3. Restore the database:

   ```bash
   psql -U freecodecamp -d postgres -f salon.sql
   ```

4. Make the script executable:

   ```bash
   chmod +x salon.sh
   ```

5. Run the application:

   ```bash
   ./salon.sh
   ```

## Project Files

- `salon.sh` — Main Bash application.
- `salon.sql` — PostgreSQL database dump containing the database structure and data.

## Project

Completed as part of the [freeCodeCamp Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/
