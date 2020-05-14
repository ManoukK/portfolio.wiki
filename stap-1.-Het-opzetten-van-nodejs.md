wat wil ik erin vertellen
- opzet node environment
- basis opzet html ect (ejs)
- offline pagina
- css files comprimeren
- dotenv key

### Nodejs environment
https://github.com/ManoukK/progressive-web-apps-1920/wiki/Het-opzetten-van-een-Nodejs-environment

### 
- gitignore aanmaken en ervoor zorgen dat bepaalde dingen niet op github komen
- ejs installeren 
- views folder aanmaken, daarin een partials map aanmaken
- static folder aanmaken
- in code dit zetten 
```js
app.set('view engine', 'ejs');
app.set('views', 'views');
app.use(express.static('static'));
```
- in folder: views bestand maken met naam: main.ejs. Hier html in zetten om te testen
- in server.js:
```js
app.get('/', function(req, res){
    res.render('main')
})
```

### Naar een andere pagina op de website gaan
- maak een nieuw ejs file aan in dezelfde folder als waar je main staat. Ik noem die van mij about.ejs typ hier wat html in. 
- maak in main een linkje aan met een href. om ervoor te zorgen dat je naar de juiste pagina gaat gebruik je een /. 
```js
<a href="/about">More about me</a>
```
- in de server.js maak je een nieuwe app.get aan die door wijst naar, in dit geval, de about pagina. de naam van wat je rendert hoeft niet gelijk te staat aan de naam van het pad (/about). 
```js
app.get('/about', function(req, res){
    res.render('about')
})
```