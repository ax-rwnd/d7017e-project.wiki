## How to run

`git clone https://github.com/ArmedGuy/Sockr.git`

`cd Sockr`

Ladda ner en fil som fattas:

`cd Sockr`

OBS! En rad nedan!

`wget https://raw.githubusercontent.com/ArmedGuy/Sockr/2e6983b3fd75b90fbcaab209c6685bb56fc8ab5f/Sockr/settings.py`

Gå tillbaka för att bygga och köra:

`cd ..`

`docker build -t sockr .`

`docker run -p 8000:80 -v $(pwd):/app --name sockr sockr`

Sockr kommer man sen åt på `localhost:8000`

Stäng med `Ctrl+C`

Det går att köra som daemon med `-d` för att stänga då finns i Dockers dokumentation.