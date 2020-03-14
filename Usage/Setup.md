# Setup

The minimum hardware requirements are as follows:
* One Computer/Laptop
* Mouse
* Each Waiter/Servant needs a WIFI-capable smartphone
* A set up network, no internet required

For optimal use, in addition to above requirements:
* One or more additional computers + mouse

Software requirements are:
* The cloned or downloaded project
* NodeJS, at least v8.11.4
* MariaDB installed


## How to set up
Assuming that the software-components are installed properly on one computer, there are a few
steps to follow:
1. Open a command prompt or console
1. Navigate to the cloned repository with `cd route/to/cloned/project`
1. Navigate to the folder backend with `cd backend`
1. Run `npm install` to install all dependencies necessary
1. In folder `@/backend/src/utilities/` create a file called `credentials.json`
1. Said file must contain following data:
```javascript
{
  "database": "@databasename",
  "username": "@database_username",
  "password": "@database_password"
}
```
1. Make sure that the database defined in `credentials.json` is already created, if not, do so.

With all those steps done, navigate in the console to the project-folder and type `npm run back` to start the app.
The app will now create the tables in the defined database, if not already done. The app is now reachable by the IP-Address of the machine on port 3030
(to check, you can type in browser `localhost:3030/`).