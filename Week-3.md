# Woensdag 3 april
**Todo:**
* ✔️ error verbeteren
* ✔️ ul background eerste story
* ☐ responsive maken
* ✔️ button active als de input is ingevuld
* ☐ code checken / refactoren
* ☐ kleuren enhancen
* ☐ new playlist met array
* ✔️ homepage background animeren
* ✔️ flag image
* ✔️ carrousel verbeteren
* ✔️ upload image
* ☐ lighthouse en toegankelijkheids test
* ☐ navigatiebalk maken
* ☐ toegankelijk maken
'
## Testen
Volgens de CCA voldoen deze twee kleuren niet aan decontrastvoorwaarden.

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/448fef86-8d7a-46c8-8b7a-1664f7522bab" width="200px"> 
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/d27d9e35-9dae-442f-9ab7-7caa31f321a6" width="200px"> 

De kleur #7095C2 had een grotere contrast dan de kleuren hierboven. Ik heb daarom de 'fases', like en play button naar deze kleur veranderd.

<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/09c187d6-5eb2-405d-a6dc-b59e1bc09e14" width="200px"> 
<img src="https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/6fd5101b-5873-4946-a78d-5931c3e691c5" width="200px"> 

## Bouwen
[Commit 5](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/bb806b64825f2af2a2377f4a24ffda4210fdc4d5) Ik heb een upload image input gemaakt. De interactie is een nieuwe playlist maken. Je kan de playlist een naam en afbeelding geven.

<img src= "https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/assets/144008714/d91b7394-15bf-420e-ac63-786f042fe672" width="300px"> 

```
    <form method="post">
        <div class="image-preview-container">
            <div class="preview">
                <img src="#" alt="Preview uploaded image"  id="addImg"> 
            </div>
            <label for="image-upload">Selecteer je afbeelding</label>
            <input type="file" id="image-upload" accept="image/*" onchange="previewImage(event);" />
        </div>
        <input id="playlistName" type="text" required placeholder="Name playlist" name="NewPlaylists">
        <button id="submitPL" >Make playlist</button>
    </form>
```

Bij het uploaden van afbeeldingen kun je alleen afbeeldingen selecteren en geen andere documenten. Dit wordt mogelijk gemaakt door `accept="image/*"`.

[Commit 6](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/096348903378a283aa832fd4142e260d1dbbf70a) 
[Commit 7](https://github.com/Hadil24A/the-web-is-for-everyone-interactive-functionality/commit/1553ada37b742b39cf60b4ff34b1cd81f1e16c26) Vervolgens heb ik de homepage geanimeerd. 

# Donderdag 4 april
### Feedback opdrachtgever:
* getallen zetten bij de story en playlist section zodat het te zien is dat je kan scrollen
* images bij de stories zetten om ze in een playlist te kunnen toevogen

**VOLGENDE SPRINT REVIEW: WOENSDAG 8 MEI**