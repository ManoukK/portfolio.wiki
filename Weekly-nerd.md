weekly nerd - nodejs project
## Inhoudsopgave
- Opzet node environment
- Basis opzet van een nodejs framework
- Navigeren naar een andere pagina
- Gebruik maken van partials 
- css files comprimeren
- offline pagina
- dotenv key

### node environment opzetten 
deze tekst kopiëren in dit bestand https://github.com/ManoukK/progressive-web-apps-1920/wiki/Het-opzetten-van-een-Nodejs-environment

### Basis opzet van een node framework

#### Stap 1
Maak in je hoofdmap van het project een gitignore file aan. Dit zorgt ervoor dat de files die je daar in zet niet op github komen te staan. Dit zijn de files die ik erin heb staan:
``` 
node_modules
 
package-lock.json
 
.DS_store
 
.env
```
Upload dit gelijk naar github zodat het daar ook al in je repo staat. 

#### Stap 2
Installeer nu het node framework ejs. Dankzij dit framework kan je heel makkelijk javascript waardes in html zetten. Dat doe je door in de terminal, in je project map dit erin te typen:
```
$ npm i ejs
```
In je package.json kan je checken of het goed geïnstalleerd is. Als dat zo is komt het in je dependencies te staan.

#### Stap 3
Dankzij ejs kan je ook gebruik maken van partials. Stukken html code die op elke pagina hetzelfde is of moet zijn. Zoals een head, header en footer. Om dit gestructureerd te houden maak je een map “views” aan. Hierin komen al je grote pagina’s erin te staan zoals een hoofdpagina en detail pagina. Maak in de views map een nieuwe map aan. Die kan je “partials” noemen. Hierin komen al jouw partials in te staan. 

#### Stap 4
Maak nu een folder aan waar je alle client side files in kwijt kan. Later stuur ik alle bestanden daarin door naar de static folder, die files kan je gelijk comprimeren voor meer snelheid. Voor nu zet ik alle client side files die ik nodig heb in het mapje public. 

#### Stap 5
Nu kan je in de server.js dit stukje code zetten. Zo geef je aan welk framework jij gebruikt en dat de “basis” folder is van het project. 
```js
app.set('view engine', 'ejs');
app.set('views', 'views');
app.use(express.static(public));
```
Voor nu zet ik public in de derde regel maar zodra je alles omzet naar de static map moet je deze aanpassen naar static. 

#### Stap 6
Nu dit allemaal is opgezet kan je in de views folder een ejs bestand aanmaken, deze heb ik main.ejs genoemd. Dit wordt de hoofdpagina van mijn website. 

#### Stap 7
Om ervoor te zorgen dat de server dit ook als hoofdpagina gaat zien moet je in server.js een function schrijven die dat ziet. Deze function ziet er zo uit: 
```js
app.get('/', function(req, res){
    res.render('main')
})
```
Met de slash na app.get geef je aan dat dit de hoofdpagina is. In de function zet je neer welk ejs bestand je wilt renderen als iemand op de hoofdpagina komt. Omdat ik mijn bestand main.ejs heb genoemt schrijf ik daar dus “main”. Je hoeft niet meer aan te geven dat het een .ejs file is want dat het je in stap 5 al gedaan. 

### Navigeren naar een andere pagina
#### Stap 1
Maak nu een tweede ejs file aan. Ik heb die van mij about.ejs genoemd. Zet deze nieuwe ejs file in dezelfde map als je main.ejs. Die map heet bij mij “views”

#### Stap 2
Maak in je main.ejs een linkje aan zoals je dat normaal gesproken zou doen in de html. De href schrijf je op deze manier als je naar je about pagina wilt /about. 
```html
<a href="/about">More about me</a>
```

#### Stap 3
De server weet nog niet wat je hiermee bedoelt dus dit moet je nog in server.js aangeven. Dat doe je op dezelfde manier als hoe je het doet met de hoofdpagina: 
```js
app.get('/about', function(req, res){
    res.render('about')
})
```
Wat je in de href in de html hebt gezet moet je nu ook na de app.get neerzetten. In mijn geval is dat dus /about. Als jouw site dat pad volgt moet je in de server nog wel vertellen welke ejs file je wilt inladen zodra iemand op de link klikt. Omdat ik mijn ejs file about hebt genoemd zet ik dit ook in de render neer. Je kan hier ook een andere ejs file inladen. De namen “/about” en “about” in de render staan los van elkaar. 

### Gebruik maken van partials 
#### Stap 1
Maak in views (als je dit nog niet hebt gedaan) een map aan. Ik noem deze zelf graag partials. Hier komen alle html onderdelen die je voor elke pagina kan gebruiken. Denk bijvoorbeeld aan een head, header en footer.

#### Stap 2
Maak in de map een head.ejs bestand aan en zet daar de html in die je gebruikt voor de head van je html. Ik eindig deze code met een openingstag van de body en ik zorg ervoor dat de body in de footer weer sluit.

#### Stap 3
Op de html pagina's die direct in je views mapje staan kan je nu de head linken met dit stukje code:
```html
<%- include ('partials/head.ejs') %>
```
let op dat het min-teken achter <% ook een ander teken kan zijn. In de documentatie van ejs leggen ze hier goed uit welke tekens je kan gebruiken voor verschillende outputs. https://ejs.co/#docs
Deze include regel zet je bovenaan in je bestanden waar je deze wilt gebruiken. Zodra je iets wilt veranderen in je head (of andere partial) hoef je het alleen in de head.ejs aan te passen en wordt deze aanpassing doorgevoerd naar elk bestand waarin jij de head hebt gelinkt. Dit scheelt veel tijd, vooral als je met veel pagina’s werkt. 

### (CSS) files comprimeren
#### Stap 1
Om files te comprimeren heb je een aantal gulp installaties nodig. Voor nu heb je alleen deze nodig. Installeer ze in de terminal in het goede project
```
npm install --save-dev gulp
npm install --save-dev gulp-autoprefixer
npm install gulp-clean-css --save-dev
npm install --save-dev gulp-concat
```
Wil je meer weten wat dit allemaal doet? Dan kan je hier mijn documentatie erover lezen: https://github.com/ManoukK/progressive-web-apps-1920/wiki/Uitleg-installaties-&-hoe-deze-gebruikt-worden

#### Stap 2
Zodra alles is geïnstalleerd maak je een nieuwe map aan. Hierin komen alle builds, serverworker en manifest in te staan. Ik noem mijn map “scripts”. Maak in de map gelijk een file aan genaamt build-css.js. In deze file gaan we ervoor zorgen dat alle css bestanden kleiner en compacter worden. Het eindresultaat is dan ook dat de css code in 1 lange regel staat. Onoverzichtelijk? Ja maar wel een stuk lichter voor de browser. Dit is een van de manieren om je website sneller te maken. 

#### Stap 3
In de build-css file geef je aan dat je met deze npm packages wilt werken. Dit doe je met een require en ziet er zo uit: 
```js
const gulp = require('gulp');
const concat = require('gulp-concat');
const autoprefixer = require('gulp-autoprefixer');
const cleanCSS = require('gulp-clean-css');
```

#### Stap 4
Nu ga je aangeven welke bestanden je wilt compilen. Voor dit voorbeeld doe ik het op een manier dat ik zelf kan bepalen in welke volgorde het compilen gebeurd. Ik vind dat persoonlijk een stuk handiger omdat je in css en in javascript te maken hebt met de volgorde waarin de code staat. Als de volgorde voor jou niks uit maakt kan je hieronder lezen hoe je alles tegelijkertijd compiled. De code ziet er zo uit:
```js
return gulp.src([
   './public/css/styles.css',
   './public/css/footer.css',
   './public/css/aboutStyles.css',
   './public/css/navigation.css',
   './public/css/cvPage.css'
 ])

```
Zoals je ziet return je gulp.src. Dit moet omdat dit een async chain wordt van .pipe’s. Dankzij de return weet javascript wanneer deze chain klaar is en wanneer het dus moet stoppen. Om alles in een keer te compilen zonder de volgorde te bepalen doe je dat met sterretjes. Dan ziet de guld.src er zo uit: 
```js
return gulp.src([
   './public/css/*.css'
 ])
```

#### Stap 5
Nu begint de pipe chain. We beginnen met concat. Hierin vertel je hoe het nieuwe, gecomprimeerde bestand moet eten. 
```js
 .pipe(concat('index.css'))
``` 

#### Stap 6
Daarna gebruiken we cleanCSS. Dit kan handig zijn voor later in het project als je meer informatie wilt hebben over de minified files. 
```js
.pipe(cleanCSS())
```

#### Stap 7
Vervolgens maken we gebruik van de auto prefixer. Dit zorgt ervoor dat je css goed en netjes komt te staan voordat het gecomprimeerd wordt. “Casacade false” zorgt ervoor dat alles netjes onder elkaar komt te staan en true lijnt het weer iets anders uit. Uiteindelijk maakt het niet uit wat je kiest. Hier kan je lezen wat de verschillen zijn tussen die twee: https://stackoverflow.com/questions/53395252/cascade-option-in-gulp-autoprefixer
```js
 .pipe(autoprefixer({
   cascade: false
 }))
```

#### Stap 8
Als laatste geef je aan waar het bestand naartoe moet worden gestuurd als alles klaar is. Ik zet het in mijn static map. Als je nog niet zo’n map hebt vergeet het dan niet om die nu aan te maken. 
```js
 .pipe(gulp.dest('./static/'))
```
Nu is de hele build file geschreven en je zult merken dat je nog niks in werking hebt gezet. Dat komt omdat je in je package.json nog moet aangeven dat dit geactiveerd moet worden zodra de server opstart. 

#### Stap 9
Ga naar je package.json. In scripts heb je als het goed is al en “start” staan. Hierin gaan we werken maar voordat we dit doen moeten we 3 npm packages installeren. 
```
npm install npm-run-all --save-dev
npm install rimraf
npm install chokidar
```
Dankzij npm-run-all zorgt ervoor dat je in een keer alle builds in je script kan activeren. Rimraf verwijderd, als ik het goed begrijp, de rm -rf in de node_modules map. Zonder rimraf kan je de server niet opstarten en krijg je errors. Chokidar gebruik je om te checken of er veranderingen zijn in de originele files. Als er dus een verandering plaatsvindt kan je een command activeren. 

#### Stap 10
Het is een beetje lang om elke regel stap voor stap te beschrijven dus ik doe het in een keer. Je scripts gaat er nu zo uit zien:
```js
 "scripts": {
   "prestart": "npm run build",
   "start": "node server.js",
   "predev": "npm run build",
   "dev": "nodemon server.js",
   "prebuild": "rimraf ./static",
   "build": "npm-run-all build:*",
   "build:css": "node scripts/build-css.js",
   "watch": "run-p watch:*",
   "watch:css": "chokidar 'public/css/*.css' --command 'npm run build:css'",
   "test": "echo \"Error: no test specified\" && exit 1"
 },
```
In “start” moet je nu nodemon vervangen voor node. Dit zorgt ervoor dat je dit later zonder problemen op heroku kan zetten. De script namen spreken best wel voor zichzelf. Bij de prebuild maak je de static map leeg. Vervolgens zorg je bij build dat alle build’s worden gebouwd. Nu ziet het er misschien nog een beetje raar uit want hier kan je ook gewoon aangeven dat de build:css wilt activeren maar zodra je meer builds krijgt is het handig om dit in een keer te doen. Daarna zet je een watcher aan die kijkt of er veranderingen zijn in de (css) bestanden. Als dat zo is wordt de css build weer opnieuw geactiveerd zodat jij live de veranderingen kan zien. Vanaf nu moet je de server opstarten via “npm run dev”. De static map wordt verwijderd en opnieuw aangemaakt. Werkt dit nog niet probeer dan de commands in je watch een voor een in de terminal te typen. Als het goed is moet hierna alles werken.

#### Stap 11
Zoals je misschien al hebt gemerkt is de css op je pagina. Dit komt omdat we de css hebben gelinkt naar de public pagina. We moeten dit omzetten naar static. Eerst ga je naar je server.js. Hieronder zie je app.use onze hoofdmap is nu nog public. Dit moet veranderd worden naar static want hierin zetten wij onze gecomprimeerde files in. 
```js
app.use(express.static(public));
app.use(express.static('static'));
```
Nu kan je in je head de juiste styles linken. Omdat ik al eerder, in de build script, heb aangegeven dat mijn css index.css moet heten link ik hier dan ook naar index.css.
```html
<link rel="stylesheet" href="/index.css">
```
Als je nu weer kijkt naar je project zie je nu je styling weer! Dit kan je nu ook doen met javascript bestanden. Let dan wel op dat je in je build-js.js GEEN gebruik maakt van deze twee pipe chains (dit werkt alleen voor css): 
```js
  .pipe(cleanCSS())
  .pipe(autoprefixer({
    cascade: false
  }))
```

#### Afbeeldingen comprimeren 
#### Stap 1
Als je plaatjes gebruikt is het handig om deze ook mee te sturen naar de static map. Dit werkt bijna precies hetzelfde als hierboven alleen net even wat anders. Bij plaatjes heb je geen concat of autoprefixer nodig. Je wilt alleen dat deze naar de staticmap worden gestuurd. De hele code hiervan ziet er zo uit: 
```js
const gulp = require('gulp')
const concat = require('gulp-concat');
const autoprefixer = require('gulp-autoprefixer');
const cleanCSS = require('gulp-clean-css');
 
return gulp.src([
   './public/images/*.*'
 ])
   .pipe(gulp.dest('./static/img/'))
```
In principe kan je regel 2 tot en met 4 weg laten om het wat netter te maken. Zoals je ook ziet maak ik hier wel gebruik van de sterretjes, ook achter de punt. Dit komt omdat ik nooit zeker weet op een plaatje een .png of .jpeg is. Deze onzekerheid vang ik op door te zeggen dat ik gewoon alle files in de map images wil hebben. 

#### Stap 2
Nu moeten we ook hier weer aangeven in de package.json dat je deze bestanden wilt builden. Ook deze regels code zijn bijna hetzelfde als bij de css. Onder build:css voeg je deze regel toe: 
```
"build:images": "node scripts/build-img.js",
```
En onder watch:css voeg je deze regel toe:
```
"watch:images": "chokidar 'public/img/*' --command 'npm run build:images'",
```
Start je server weer opnieuw op en als het goed is zie je nu ook je plaatjes er tussen staan! Mocht het nog niet werken check even of alle mapjes de goede namen hebben gekregen met de juiste routing. 
