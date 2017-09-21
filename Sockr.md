## How to run

`git clone https://github.com/ArmedGuy/Sockr.git`

`cd Sockr`

Ladda ner en fil som fattas:

`cd Sockr`

OBS! En rad nedan!

`wget https://raw.githubusercontent.com/ArmedGuy/Sockr/2ab46f982b0afb7fbfdc157cf642c0d94879e2d4/Sockr/settings.py`

Gå tillbaka för att bygga och köra:

`cd ..`

`docker build -t sockr .`

`docker run -p 8000:80 -v $(pwd):/app --name sockr --rm sockr`

Sockr kommer man sen åt på `localhost:8000`

Stäng med `Ctrl+C`

Det går att köra som daemon med `-d` för att stänga då finns i Dockers dokumentation.

## TODO

Vi måste byta från SQLite3 till t.ex MySQL.