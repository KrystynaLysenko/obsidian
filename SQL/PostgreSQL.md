- username: `postgres`
- password: `postgres`
- command to *stop* the server temporarily: `sudo systemctl stop postgresql` or `sudo service postgresql stop`
- to *start*: `sudo systemctl start postgresql` or `sudo service postgresql start`
- `SELECT version();`: returns the version of PostgreSQL installed (PostgreSQL specific)

*Relationships* can be:
- **one to one** - a capital to a country
- **many to many** - students to classes
- **one to many** - a company to its employees
- **many to one** - students to their school