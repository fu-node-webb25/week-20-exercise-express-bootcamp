# Vecka 20: Express Bootcamp

## Grunder

### Övning 1 - Express-template

1. Skapa upp en enkel Node.js applikation genom att köra `npm init -y` i terminalen.
2. Installera _express_ och _nodemon_ genom att köra `npm i express`, samt `npm i -D nodemon` i terminalen.
3. Konfigurera din **package.json** fil. Lägg till `"type" : "module"`, samt skapa ett nytt script genom att lägga till `"dev" : "nodemon [filnamn]"` under _scripts_.
4. Skapa en .gitignore-fil och lägg till `node_modules`.
5. Skapa filen _server.js_ och skriv in koden nedan. Detta kan fungera som ett template för alla dina express-applikationer.
6. Starta din utvecklingsserver och titta i terminalen. Du bör nu se `Server is running on port 8080`.

```javascript
import express from "express";

const app = express(); // Detta skapar upp en express-applikation
const PORT = 8080; // Portnummer är valfritt

// Middlewares
app.use(express.json()); // Detta gör så att all data som skickas i body parsas till JSON åt oss innan vi tar emot det

// Här startar vi upp vår serveranslutning
app.listen(PORT, () => {
	console.log(`Server is running on port ${PORT}`);
});
```

### Övning 2 - HTTP-anrop

Följande övningar testar ni med hjälp av insomnia. När er utvecklingsserver är igång så når ni den på `http://localhost:8080`, följt av de endpoints ni skapar upp (ex "/hello").

1. Skapa ett GET-anrop mot endpointen _/hello_. Logga ut ett meddelande i konsollen, och i ditt response skickar du med ett hälsningsmeddelande.
2. Skapa ett POST anrop mot endpointen _/hello_, i anropets body kommer ett namn skickas med. Läs in namnet i koden och i ditt response skickar du med en hälsning till namnet som angavs. Tips: leta efter namnet i _req.body_.
3. Skapa ett GET-anrop mot endpointen _/hello_ där man kan skicka med _query parametrar_ ex. `?name=Jesper` i url:en. Läs in namnet i koden och i ditt response skickar du med en hälsning till namnet som angavs. Tips: leta efter namnet i _req.query_.
4. Skapa ett POST-anrop mot endpointen _/sum_, i anropets body kommer två tal skickas med ex. `{ "a": 5, "b": 8 }`. Läs in talen och skicka tillbaks summan i ditt response.
5. Skapa ett GET-anrop mot endpointen _/color/:color_, där man i anropet ersätter `:color` med en faktisk färg. Läs in den angivna färgen och skicka meddelandet "Din favoritfärg är [färg]" i responset.
6. Skapa ett POST-anrop mot endpointen _/feedback_, där man i anropets body skickar med ett objekt med nycklarna _name_ och _message_. Anropet skall sedan returnera `Tack {name} för din feedback: "{message}"`, ex. "Tack Jesper för din feedback: "Dålig genomgång!"".

## API Grunder

För följande övningar behöver du skapa en ny mapp som heter data. I den mappen skapar du filen pokemons.js där du klistrar in innehållet från [den här filen](./data/pokemons.js). Importera sedan filen i din _server.js_-fil. Alla dina anrop skall nu starta med endpointen _/pokemons_.
Försök även göra dina responses lite mer "API:iga" (likt de svar vi själva fått när vi anropat APIer tidigare, titta ex på hur pokeAPIs svar ser ut).

**Tips!**
När ni bygger API:er är det viktigt att även skicka rätt HTTP-statuskod i era responses.
Använd metoden `.status()` innan ni skickar tillbaka data.

1. Skapa ett GET-anrop mot /pokemons som returnerar alla pokemons.
2. Skapa ett GET-anrop mot /pokemons/random som returnerar en slumpad pokemon.
3. Skapa ett GET-anrop mot /pokemons/:id där :id är en route parameter. Anropet ska returnera pokemonen med motsvarande ID.
4. Skapa ett GET-anrop mot /pokemons där man kan skicka med query parametern name, exempelvis: `/pokemons?name=char`. Anropet ska returnera alla pokemons vars namn innehåller den angivna strängen.
5. Skapa ett GET-anrop mot /pokemons/stats där man kan skicka med query parametern total, exempelvis: `/pokemons/stats?total=470`. Anropet ska returnera alla pokemons som har mer än 470 i total base stat.
6. Skapa ett POST-anrop mot /pokemons/type. I request body skickas nyckeln type, exempelvis:

```json
{
	"type": "fire"
}
```

Anropet ska returnera alla pokemons med den angivna typen.

### Pagination Levelup!

Om användaren gör ett anrop mot _/pokemons_ och skickar med query parametrar för _offset_ och _limit_ och limit så skall ni endast returnera enligt dessa. Ex. om vi har en endpoint som ser ut enligt följande: `/pokemons?offset=5&limit=5` så returneras pokemon 6-10 då offset anger startpunkten, och limit antalet som önskas.

### Pagination Levelup 2!

Returnera även nyckeln _next_ där användaren hittar "nästa sida". Ex. om användaren angett url:en ovan så hittar man även i svaret `"next" : "/pokemons?offset=10&limit=5"` osv. Om ni vill så kan ni även lägga till nyckeln _prev_ för föregående sida också. När det inte finns någon _prev_ eller _next_ bör värdet vara `null`.
