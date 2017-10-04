Welcome to the nibbly wiki!

Here are the steps to port Nibbly to another machine:

Install necessary packages:
```
sudo apt-get install nodejs npm
sudo apt-get install postgresql
sudo apt-get install git
```
Note that you can run postgres commands with
```
sudo -u postgres psql
```
However, you'll want to change the password of the postgres account to the one in `config.json` (tailoredcontent). You will also need to create the Nibbly database. This can be done with:
```
sudo -u postgres psql
CREATE DATABASE nibbly;
ALTER USER postgres PASSWORD 'tailoredcontent';
```

Clone this repository. You will also need to acquire the private API keys.

Run the following to set up dependencies and start the server:
```
npm install
nodejs server.js
```

To connect to the server, navigate to `localhost:3000` in your browser.

To load test data into the database, first stop the server. Then run 
```
nodejs seedContent/loadDatabase.js
```

