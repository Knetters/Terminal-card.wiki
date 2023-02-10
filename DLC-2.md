# 📯 Introductie
Ik heb mijn visitekaartje opnieuw ontworpen en en gebouwd. Ik wilde de terminal van macOS graag namaken.

# 📯 Analyseren
Ik was begonnen met het kijken naar het visitekaartje wat ik al gemaakt had in node.js. Hier kon ik natuurlijk mijn informatie uit halen en bedenken waar ik die moest plaatsen in mijn nieuwe ontwerp. Ik wist al een beetje hoe ik de informatie wilde opdelen maar ik heb toch besloten om wat informatie op te delen dus ik heb mijn stukje uit de member API bewerkt.

# 📯 Ontwerpen
Ik wilde mijn terminal zo realistisch mogelijk maken. Ik heb veel gekeken naar de bestaande terminal van macOS en hoe alles er omheen is gemaakt.

Dit is een een snelle schets van mij:

![IMG_5896](https://user-images.githubusercontent.com/60781257/218054965-0e0ff41e-f143-4f4f-958e-288c3f778588.jpeg)

Ik moest natuurlijk ook bedenken welke functies de terminal allemaal moest kunnen verwerken. Om mijn informatie te zien zou je `info` moeten typen, Als je naar mijn GitHub wil moet je `GitHub` typen. Verder heb ik nog een aantal functies voor de lol bedacht. Je kan bijvoorbeeld `-v` typen om de huidige functie te bekijken. En je kan ook een super user worden met `sudo`.

# 📯 Bouwen
Node is natuurlijk nog steeds een nieuwe omgeving. Ik schrijf de functies van de terminal in JavaScript met innerHTML. De data van de index.js naar de index.ejs verwijzen gaat dus niet. Ik heb in mijn script.js de API opgeroepen in de plaats van in de index.js. 

```
fetch('https://whois.fdnd.nl/api/v1/member/mals')
  .then(response => response.json())
  .then(data => {
    const member = data.member;
```

Ik kan dan zo in de innderHTML data uit de API halen: `<p><span class="info-label">Name:</span> <span class="info-description green">${member.name} ${member.surname}</span></p>`

De data moet eerst ingeladen worden en dat duurt soms even. Ik heb een laadbalk ontworpen in de terminal die gebaseerd is op de terminal van macOS wanneer je `npm install` uitvoert. 

```
output.insertAdjacentHTML('beforeend', `<p>Progress: <span id="progressBar">░░░░░░░░░░░░░░░░░░░░</span></p>`);
const progressBars = document.querySelectorAll("#progressBar");
const progressBar = progressBars[progressBars.length - 1];

let bar = "░░░░░░░░░░░░░░░░░░░░"; 

function fillBar() {
  let i = 0;
  let interval = setInterval(function() {
    if (i === bar.length) {
      clearInterval(interval);
      // Hier wordt de API ingeladen en verwerkt in HTML
    });
      return;
    }
    bar = bar.substring(0, i) + "▓" + bar.substring(i + 1);
    progressBar.innerHTML = bar;
    i++;
  }, 1000 / bar.length);
}

fillBar();
```

# 📯 Integreren
Omdat mijn website met node.js gemaakt is kan GitHub pages niet de website correct inladen. Doormiddel van [Cyclic](https://app.cyclic.sh/#/ ) wordt `npm start` in de serveromgeving uitgevoerd en kan je de website bekijken!

# 📯 Testen
Toen ik mijn GitHub ging testen werd ik niet doorgestuurd naar mijn GitHub profiel. Ik kreeg de foutmelding; Pop-up window blocked in mijn url bar staan. Dit is dus een setting in safari en het werkt wel in alle andere browsers. 

Verder heb ik veel op responsive getest. Mijn terminal wordt standaard groot beeld wanneer je view kleiner wordt zodat alles makkelijker te zien is.
