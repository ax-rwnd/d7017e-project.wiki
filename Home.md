Välkommen till GPP (GPP is a Programming Project) wikin.

Vi följer följande coding convention: http://crockford.com/javascript/code

# Installationsanvisningar
Plattform för Ökat Lärande har byggts och testats på debian linux 9 (stretch) med node 8.6.0 och npm 5.3.0.

## Tester [![Tester Build Status](http://130.240.5.119:8080/job/GPP-Tester-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Tester-CI/)

Tester består av två komponenter: manager och runner. Manager är den del som svarar på requests och startar dockercontainrar för att köra osäker kod. Runner är den del som, i varje container, tar emot koden och testerna för att sedan köra dem.

Tester har byggts och testats med docker 17.09-ce.

1. Klona hem repot: `git clone https://github.com/ax-rwnd/d7017e-project`
2. Gå in i tester: `cd d7017e-project/tester`
  1. Installera dependencies för manager: `npm i`
  2. Gå in i runner: `cd runner`
  3. Installera dependencies för runner: `npm i`
3. (Optional) Välj bland tillgängliga språk genom att lägga till/ta bort dependecies i filen Makefile, exempelvis väljer raden `all: python27 python3 java c #haskell` språken Python 2.7, Python 3, Java och C, men inte Haskell. Ändrar du inte dessa kommer du få de språk som utgivarna själva valt.
4. Kör Makefile: `make`
5. (Optional) Gör inställningar för tester i `config/default.js`, där kan allehanda detaljer gällande bland annat kölängd och portar ställas in.
6. Starta manager (du står nu i d7017e-project/tester/): `node server.js {PORT}`

## Backend [![Build Status](http://130.240.5.119:8080/job/GPP-Backend-Dev-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Backend-Dev-CI/)

Backend är den komponent som är ansvarig för state i lösningen, vilket den gör med hjälp av MongoDB. Den tar requests från Frontend och svarar med data samt skickar eventuella requests för kodtestning till Tester. 

Den version av MongoDB som använts är 3.2.11.

0. Installera och konfigurera MongoDB.
1. Klona hem repot: `git clone https://github.com/ax-rwnd/d7017e-project`
2. Gå in i backend: `cd d7017e-project/Backend`
3. Installera dependencies: `npm i`
4. Ställ in databas IP/port i Backend/config/default och Backend/config/production. IP/port kan vara olika om man vill ha två olika databaser; exempelvis en för testning och en för skarpt läge. Detta bestäms genom att sätta NODE_ENV som production/development.
5. Starta backend daemon: `npm start`.
  1. (Optional) Starta backend i förgrunden: `node ./bin/www`

## Frontend [![Build Status](http://130.240.5.119:8080/job/GPP-Frontend-Dev-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Frontend-Dev-CI/)
Frontend är den komponent som slutanvändarna ser. Den bygger på AngularJS för UI och kontaktar backend för funktionalitet.

AngularJS version 4.2.4 har använts här.

1. Klona hem repot: `git clone https://github.com/ax-rwnd/d7017e-project`
2. Byt mapp till frontend: `cd d7017e-project/frontend`
2. Peka om frontend till din backend: `sed -i "s/\(backend_ip: \)'.*'/\1'https://{din_backend}'/" src/environments/environment.prod.ts`
3. Berätta var frontends globala ip ligger: `sed -i "s/\(frontend_ip: \)'.*'/\1'https://{din_frontend}'/" src/environments/environment.prod.ts`
4. (Optional) Gör samma sak som 2,3 fast för `src/environments/environment.ts`
5. Flytta- eller länka dina ssl-certifikat: `ln -s encryption/private.key.default encryption/private.key && ln -s encryption/server.crt.default encryption/server.crt`
6. Starta servern: `ng serve --ssl 1 --ssl-cert ./encryption/server.crt --ssl-key ./encryption/private.key --live-reload false`