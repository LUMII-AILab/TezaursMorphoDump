# Tezaurs Morphology Dump

Script to prepare an offline morphological data dump out of the Tezaurs.lv database to be used with https://github.com/LUMII-AILab/Morphology/ toolkit.

Requires `psycopg`, which may require that PostgreSQL is installed. Fow Windows, PostgreSQL command line tools must be installed and Postgres/SQL/_version_/bin must be in path.

## Running

1. Ceate `db_config.py` by copying `db_config_sample.py` and adjusting your DB connection credentials.
2. Run the script with different parameters depending on which lexicon (LTG or LVS) should be exported and with what version-stamp (official release or current working state of Tēzaurs):
    - **For official Tēzaurs release** Latvian is `python -m tezaurs_dump release` or `python -m tezaurs_dump Latvian release` and Latgalian is `python -m tezaurs_dump Latgalian release` – this will label the lexicon with version tag and version data from the DB metadata table.
    - **For ongoing Tēzaurs inside use** Latvian is `python -m tezaurs_dump` or `python -m tezaurs_dump Latvian` and Latgalian is `python -m tezaurs_dump Latgalian` – this will label lexicon with DB name and system time at the moment of finishing extraction.
    
    
`python -m tezaurs_dump help` will print additional info.


____________

P.S. Since 2026-04 development of this tool has been continued here.
