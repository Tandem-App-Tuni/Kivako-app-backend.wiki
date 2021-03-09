Welcome to the Kivako-app-backend wiki!

This document will define the backed process of the Kivako-application.

**SERVER DISCRIPTION AND APPLICATION BACKEND STATUS**

The server is currently running on quite a basic server configuration. Available are two cores of processing power and 4 gigabytes of working memory. Both the frontend and backend part of the application are running on the same server. The backend is running as a custom service supported by node (https://nodejs.org/en/). We are using MongoDB (https://www.mongodb.com/) as our local database solution.The whole application (backend and frontend) can be located inside the /home/unitandem folder. The backend is stored inside the Kivako-app-backend folder. There are also three additional files in the /home/unitandem folder: emailServer.sh, extract-build.sh and unitandem.service. The first stores the email server password which should never be included in a git path and must always remain separate from both the backend git folder structure and the frontend git folder structure. The folder unitandem.service contains the implementation of the simple service that is running the backend portion of the server. The general stdout of the backend is redirected to the syslog file inside the /var/log folder. Other more specific errors/warnings/logs are being stored inside the log folder of the backend application (inside the Kivako-app-backend folder structure).


