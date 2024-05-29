Step 1) Get the code:
* 1.1) Clone project using: git clone https://github.com/fotis-alexiou/adopseWEB.git

Step 2) Run Docker:
* 2.1) Download docker desktop https://www.docker.com/products/docker-desktop/
* 2.2) Open docker 
* 2.3) Go inside the ADOPSE folder and run: docker compose --profile dev up

Step 2.4) Create the databse (it's inside the docker!!):
* 2.4.1) Install the .net CLI tools  https://learn.microsoft.com/en-us/ef/core/cli/dotnet
* 2.4.2) Also inside the ADOPSE folder create the database using: dotnet ef database update

Step 3) Install dependencies:
* 3.1) Install Node js (https://nodejs.org/en/download)
* 3.2) Go inside ADOPSE/ClientApp and run npm install (Don't worry about the warnings)

Step 4) Seed and see the database:
* 4.1) Download MySQLWorkbench https://www.mysql.com/products/workbench/
* 4.2) Open SQL worckbench
* 4.3) Make a new connection: Connection Name: Shcema, Hostname: 127.0.0.1 , Port: 3333 , Username: root , Password root
* 4.3.1) Press continue anyway to the warning 
* 4.4) Seed the database: Go Server -> Import go to Import from Self-Contained file and select the file I send(see above). Also select Dump Data Only
* 4.4.1) See screenshot above for exact details

**note:** If you dont want to use MySQLWorkcbench to send me a message for the last step (I would reccomend using it)

You are ready to start coding!