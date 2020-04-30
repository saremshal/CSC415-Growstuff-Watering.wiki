Follow these steps to set up the appropriate environment
- https://github.com/Growstuff/growstuff/wiki/New-contributor-guide

Some notes when installing on the VM/CentOS:
- Make sure to use Ruby 2.6.5, Rails 5.2.2.1, & PostgreSQL 12
- Use this version of the command when doing the gem install
```gem install pg -v '0.19.0' -- --with-pg-config=/usr/pgsql-12/bin/pg_config1```
- Follow this guide for CentOS Eslatic Search installation https://www.elastic.co/guide/en/elasticsearch/reference/current/rpm.html
- Don't forget to configure your pg_hba.conf for postgres as specified in the VM guide so that the postgres server runs correctly
- Make sure to run both your PostgreSQL and Eslaticsearch server 