# Frontend

Aplikacija je statična HTML/CSS/js aplikacija. Sve komponente su klasični HTML elementi sa CSS stilovima i js event handlerima. Statični asseti se nalaze u `public/` folderu.

## Planovi

### Dinamična aplikacija?

Ako i kada bude potrebno. Za sada aplikacija može ostati statična, zbog toga što je sama aplikacija tako jednostavnija kao što je i hosting.

### Prave komponente?

Trenutno nije potrebno, ali u budućnosti će dobro doći nešto poput navbara, footera...

### Client-Side Framework?

Komponente naravno vode do Frameworka poput Reacta ili Vue-a, ali je li trenutno nužno? Naravno, ako bude isplativo, uvest će se.

### Build alati

Trenutno nije potreban niti jedan, aplikacija je statična i sve ovisnosti poput firebasea i axiosa dovedene su CDN-ovima.

## Struktura

```text
├───.firebase
├───.github
│   └───workflows
├───.vscode
├───aplikacija.wiki
├───docs
│   ├───fonts
│   ├───scripts
│   │   └───prettify
│   └───styles
├───public
├───scripts
└───src
    ├───css
    ├───data
    ├───js
    └───utils
```
