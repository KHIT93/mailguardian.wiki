We are unfortunately still working on this guide as there are quite a few aspects to this.

We can however say that you can generally follow these steps:
 - Install MailGuardian as per the `Getting Started` guide, but for anything other than the node to run the webinterface, you need to skip the parts regarding `PostgreSQL`
 - Edit `pg_hba.conf` to allow the other nodes to connect and query the database
