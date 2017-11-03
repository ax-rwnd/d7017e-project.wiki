Välkommen till GPP (GPP is a Programming Project) wikin.

Dev build statuses:

* **Tester build:** [![Tester Build Status](http://130.240.5.119:8080/job/GPP-Tester-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Tester-CI/)

* **Backend build:** [![Build Status](http://130.240.5.119:8080/job/GPP-Backend-Dev-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Backend-Dev-CI/)

* **Frontend build:** [![Build Status](http://130.240.5.119:8080/job/GPP-Frontend-Dev-CI/badge/icon)](http://130.240.5.119:8080/job/GPP-Frontend-Dev-CI/)

Vi följer följande coding convention: http://javascript.crockford.com/code.html

# Installationsanvisningar
Plattform för Ökat Lärande har byggts och testats på debian linux 9 (stretch) med node 8.6.0, npm 5.3.0 och docker 17.09-ce.

## Tester
Tester består av två komponenter: manager och runner. Manager är den del som svarar på requests och startar dockercontainrar för att köra osäker kod. Runner är den del som, i varje container, tar emot koden och testerna för att sedan köra dem.

1. Klona hem repot: `git clone https://github.com/ax-rwnd/d7017e-project`
2. Gå in i tester: `cd d7017e-project/tester`
3. (Optional) Välj bland tillgängliga språk genom att lägga till/ta bort dependecies i filen Makefile, exempelvis väljer raden `all: python27 python3 java c #haskell` språken Python 2.7, Python 3, Java och C, men inte Haskell. Ändrar du inte dessa kommer du få de språk som utgivarna själva valt.
4. Kör Makefile: `make`
5. (Optional) Gör inställningar för tester i `config/default.js`, där kan allehanda detaljer gällande kölängd och portar ställas in.
6. Starta manager (du står nu i d7017e-project/tester/): `node server.js {PORT}`