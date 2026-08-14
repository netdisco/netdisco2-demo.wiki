* The database schema credentials are available from the DigitalOcean account (postgresql add-on settings panel)
* When db creds change, update:
  * DigitalOcean web app environment settings
  * GitHub organisation Actions secrets

* Dump the database content using command `pg_dump -Fp -xO -n public -h xxx -U xxx -d xxx -f netdisco2-demo-cumulus-clean.db.sql`
  * Probably want to first log in (with `psql URL`) and empty the `snmp_objects` and `admin` tables
  * Comment out the `SET` lines at the top of the dump file, except for the UTF8 encoding command