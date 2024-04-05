# Maandag 18 maart
## Analyseren
**Doel:** Ontwerp en maak een interactieve functionaliteit voor je opdrachtgever op basis van een user story. De user stories waar je aan gaat werken gaan over User Generatied Content. Hiervoor moet je data opslaan met een formulier en POST.

**Definitions of done:**

* Jouw gebruikers kunnen iets achterlaten of toevoegen op jouw website (user generated content)
* Je website is online gepubliceerd
* Je hebt gewerkt volgens de verschillende fases van de development-lifecycle en je hebt je proces bijgehouden in de Wiki
* Je hebt interactieve functionaliteit ontworpen en gemaakt met Node, Express, EJS en een REST API en HTML, CSS en misschien client-side JS
* Je hebt je werk getest in verschillende browsers en devices en de test gedocumenteerd in je wiki
* Je hebt in de Readme bij 'Kenmerken' uitgelegd wat Progressive Enhancement is en hoe je dit hebt toegepast

### User story
Het is de bedoeling om een website te maken waar de eindgebruikers in staat zijn om content van de methode af te kunnen spelen en die de onderzoekers in staat stelt om data te verzamelen om vanuit daar de progressie van de methode te kunnen analyseren. Ik heb hierbij deze user story bedacht:

De gebruiker van TuMi Mundo wil dat het mogelijk is om hun kind tweetalig op te voeden doormiddel van de methodes af te spelen en de progressie te kunnen volgen van hun kind.

**User story over User Generated Content:** Als gebruiker wil ik een playlist kunnen aanmaken.


## Ontwerpen
### Wireflow 
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/ba0c2b4a-7cc5-4818-bba5-2a98c263d644" width="600px">

Ik heb een wireflow gemaakt daaronder heb ik de routes aangegeven. Ook heb ik de data genoteerd die opgehaald of gepost wordt. 

# Dinsdag 19 maart
## Ontwerpen
### UML diagram
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/c2d75e9d-36ed-4e32-bcdd-6b47da5246d1" width="600px">

# Woensdag 20 maart
## Ontwerpen 
### Button states
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/a4994e03-3e7d-4edb-9819-071543df671f" width="300px"> 
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/76aa3063-b301-453b-b55e-1fda79610b94" width="300px"> 

Verder heb ik ook een (mini) breakdownschets gemaakt voor de stories pagina.

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/141ff26b-d29b-4d27-b390-0e3f65842e6a" width="300px">


## Bouwen
#### [Commit 1](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/319a8da47dd8fa20d69c898627d455049e0ff3b3) Als eerst heb ik de helpers, views en public mapje gekopieerd. Ook heb ik de server.js aangevuld met de basic routes.

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/79af9c5d-f28b-4f86-95c9-2ff70da191f1" width="500px">


#### [Commit 2](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/b4ae3bfc31aeaa0a44b3f1b498fa0646976f96a6) Hier heb ik de 'all stories' pagina gemaakt met een searchbar en select met een aantal options. Voor de options heb ik de data uit de Directus API gehaald. 

```           
 <select name="selectLanguage" id="select3">
                <option disabled selected value>Language</option>
                <% language.forEach(language => { %>
                <option><%=language.language%></option>
                <% }) %>
            </select>
```

<img src= "https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/055d55be-6570-4f1a-ba8a-633c11f55307" height= "400px">
<img src= "https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/78a04e9e-75d1-4956-b252-0f079d968107" height= "400px">


# Donderdag 21 maart 
## Ontwerpen
Ik ben begonnen met het maken van een breakdownschets voor de 'make a playlist' button en pop up. 

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/40cc41d6-1c25-4371-9368-a0b9da5b1cfb" width="300px">

## Bouwen
[Commit 3](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/f8a0b3bceae2bc17f6812f6f4214d9ec3d6a86e4) Ik heb de dialog gemaakt met vooral de styling. De JavaScript is nog niet werkend.


<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/2d8940a9-e2b1-408e-9a90-168f339c6d3c" height="300px">

# Vrijdag 22 maart
## Analyseren
**Todo:**
* ✔️lay-out verbeteren
* ☐ responsive maken
* ✔️ stories page
* ☐ dialop pop up
* ☐ button active als de input is ingevuld
* ☐ code checken
* ☐ svg's in partials
* ☐ dialog veranderen naar new page

### Code en design review
* De plus; 'make a plsylist' button die een dialog opent kan ook als `a href` die een nieuwe pagina opent. ( a href nAAR /LESSONS/ADD-PLAYLIST LINK NAAR NIEUWE PAGINA IPV POP UP )
* Svg's als partials schrijven en dat in de ejs includen waar je het nodig hebt.

## Bouwen
[Commit 4](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/c8a6e0a412a97359d238404f1c4b5e4bffe18ba8) In deze commit is te zien dat ik de layout heb verbeterd. 
Als eerst heb ik de width van de main aangepast. Nu zie je geen wit randje aan de rechterkant in de mobile version. 
```
 width: 100%;
 width: 100dvh;
``` 
Ook heb ik van de 'own playlist'sectie 1 `ul` gemaakt in plaats van twee. Nu komen de playlists en 'make de playlist' button onder elkaar te staan.

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/402c5803-bf90-4a83-9e7b-e8872a938879" width="200px"> 


[Commit 5](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/8ac5d3b5b0c3084af726d7252c0ab4bd09ccd677) Ik heb de dialog veranderd naar een nieuwe pagina. Als je dus een nieuwe playlist wil maken wordt je naar een andere pagina 

```
                <a href="/add-a-playlist">
                    <li class="makeAPlaylistBtn">
                          <svg width="68" height="68" viewBox="0 0 68 68" xmlns="http://www.w3.org/2000/svg"><rect x="30" width="8" height="68" rx="4"/>
                             <rect x="68" y="30" width="8" height="68" rx="4" transform="rotate(90 68 30)"/>
                          </svg>
                       <p>Make a playlist!</p>
                       <p>Add your favourite stories in one playlist</p>
                    </li>
                </a>
```
