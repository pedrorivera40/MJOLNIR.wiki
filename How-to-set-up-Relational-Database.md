**_will update with: images and proxy_**

# Set up PostgreSQL (Ubuntu)
Ubuntu has by default a version of PSQL, if not satisfied with that version, here’s how to set up (And recommended anyway to have the correct one)/
Linux downloads (Ubuntu)
# Set up apt repository (Depends on Ubuntu version, check link for other)
   
Create the file /etc/apt/sources.list.d/pgdg.list and add a line for the repository:

deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main

Import the repository signing key, and update the package lists:


wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
 
sudo apt-get update
Install postgresql and pgadmin (pgadmin4 or pgadmin3 should work fine, choose whichever, I’m using 4)

	apt-get install postgresql-11
apt-get install pgadmin4

# Connect to Remote Database (1): Add Connection to GCP
Instructions from: https://cloud.google.com/sql/docs/postgres/connect-admin-ip#install-mysql-client 
Check your IP, write it down. Check here What is my IP Address? 
Go to Google Cloud Platform  
After accepting invite, go to console and on the correct project (MJOLNIR Test Realm), got to SQL ->(select mjolnir test real instance)->connections

Here, go to Add Network. Add your IP.
# Connect to Remote Database (2): Client
Now to set up the connection, open pgAdmin4 (pgadmin3 should work just fine too)
The cloud instance IP is 35.237.166.44
Select Create Server, enter a name (custom) and the cloud instance IP. the password is 5458.



And that’s it. Save and you’re good to go




