# Steps
## Cloud SQL Proxy
1. Go to Google Drive folder: *Flask CloudSQL* Files located in */MJOLNIR_Capstone/Phase4(Dev&Test)*
2. Download the contents of the folder.
3. Move the downloaded *cloudsql* folder to */* using the following command: 
```
sudo mv cloudsql/ /
```
4. Change the owner of */cloudsql/* with the command: 
```
sudo chown -R $USER /cloudsql/
```
5. Change the current working directory to */cloudsql/* with the command: 
```
cd /cloudsql/
```
6. Make the *cloud_sql_proxy* executable with the following command: 
```
chmod +x cloud_sql_proxy
```
7. Open the file: *export_commands.txt* and copy and paste the commands into the terminal.
8. Start the proxy with the following command: 
```
./cloud_sql_proxy -dir=/cloudsql --instances=$CLOUD_SQL_CONNECTION_NAME --credential_file=$GOOGLE_APPLICATION_CREDENTIALS
```
9. Verify that the proxy has started and is awaiting new connections.

## Flask 
1. Move the *.env* file form the location you downloaded the files from the *Flask CloudSQL* Files folder to OdinAPI directory.
2. Initialize the virtual environment by running:
```
pipenv shell
```
3. Start Flask app with *main.py* after initializing the virtual environment by running: 
```
python3 main.py
```
4. Test queries by sending requests using Postman.

