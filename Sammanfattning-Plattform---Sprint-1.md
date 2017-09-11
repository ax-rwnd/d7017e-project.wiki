# Plattform

## Undersökning av alternativ plattform
En del av förstudien var att undersöka alternativa plattformar till tech.io
Efter en del sökande så nådde vi slutsatsen att tech.io är den lämpligaste plattformen.

## Tech.io
Tech.io är den lämpligaste plattformen men det är fortfarande oklart om de kommer ge tillgång till någon form av API.

Möjligheten är dock att använda oss av något som kallas code snippets, med dessa kan man embedda kod från sin egen playground med hjälp av en iframe. Vår tanke är att använda oss av denna funktionalitet och bygga upp vårt system runt detta.
Några av de problem vi måste lösa:
* Simplifiera processen att lägga upp kod till en playground
* Fånga resultaten från dessa kod-snippets.
* Minimera dubbeljobben mellan tech-io playgrounds/uppgifter och vår plattform.

## Tankegångar för workflow i vår plattform
* Ha en delat github för alla projekt som alla föreläsare laddar upp till
* Ladda upp filer till github från vår server automagiskt. --Detta är en tool på sidan