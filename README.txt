This is a MidPoint Identity Management project developed during AMI Academy training.

CONTENTS:
  - midpoint-overlay-example/  → Maven project source code
  - back                       → PostgreSQL database dump with sample data

──────────────────────────────────────────
HOW TO SET UP THE DATABASE
──────────────────────────────────────────

STEP 1 - Create and restore the database:

  psql -U YOUR_USERNAME -c "CREATE DATABASE midpoint;"
  psql -U YOUR_USERNAME -W -d midpoint -f back

  Replace YOUR_USERNAME with your PostgreSQL admin user (commonly: postgres).

STEP 2 - If your username is NOT "postgres", replace the owner in the dump first:

  Windows (PowerShell):
    (Get-Content back) -replace 'OWNER TO postgres', 'OWNER TO YOUR_USERNAME' | Set-Content back_fixed
    psql -U YOUR_USERNAME -W -d midpoint -f back_fixed

  Mac/Linux:
    sed 's/OWNER TO postgres/OWNER TO YOUR_USERNAME/g' back > back_fixed
    psql -U YOUR_USERNAME -W -d midpoint -f back_fixed
