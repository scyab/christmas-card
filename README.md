# God jul!

Ett pop-up-julkort i 3D som körs direkt i webbläsaren. **[Öppna kortet](https://scyab.github.io/christmas-card/)**

![Kortet uppslaget: röd stuga, kyrka, gran, tomte och julbock i papper under norrsken](preview.jpg)

Allt ligger i `index.html`: inga bibliotek, inga bilder, inget byggsteg. Papperet, ljuset, snön och musiken räknas fram i webbläsaren med WebGL2 och Web Audio.

## Skicka till någon

Lägg till ett namn i länken så hamnar det på etiketten:

```
https://scyab.github.io/christmas-card/#till=Mormor
```

Namnet står efter `#` och skickas därför aldrig till servern.

| Tillägg i länken | Gör |
| --- | --- |
| `#till=Mormor` | Skriver namnet på etiketten |
| `#oppet` | Hoppar direkt till det öppnade kortet |
| `#ljus=2` | Tänder så många adventsljus, annars styr dagens datum |
| `#nollstall` | Glömmer vilka hemligheter som är hittade |

De går att kombinera: `#till=Mormor&oppet`.

Avsändaren ändras i `CARD` högst upp i skriptet.

## Prova

- Dra för att vrida kortet, scrolla eller nyp för att zooma.
- Svep med musen genom snön.
- Klicka runt. Det gömmer sig 14 hemligheter i kortet, och på etikettens baksida står en ledtråd till nästa.

Vad du har hittat sparas bara i din egen webbläsare.

<details>
<summary>Facit (förstör nöjet)</summary>

| Gör så här | Då händer det |
| --- | --- |
| Klicka på bocken | Den brinner, och skylten ändrar sig |
| Klicka på tomten fem gånger | Han leker kurragömma |
| Klicka på alla bokstäver i God Jul | De spelar och gör vågen |
| Klicka på domherren | Den flyger till en ny plats |
| Klicka på skogen till höger | En älg tittar fram |
| Klicka på månen | Gubben i månen blinkar |
| Klicka på skorstenen | Tomtens släde far förbi månen |
| Klicka på himlen | Ett stjärnfall |
| Klicka på kyrkan | Klockan slår hel timme |
| Klicka på granen | Tre blinkprogram |
| Släck i stugan | Där inne går de och lägger sig |
| Ät upp pepparkakorna | Smulor |
| Drick ur glöggen | Det börjar gunga |
| Blås ut alla ljus | Luciatåget kommer |

Den som hittar alla får fyrverkeri. Det kommer också av sig självt på nyårsnatten. Och släck gärna i stugan mellan tre och fyra på julafton.

</details>

## Publicering

Kortet ligger på GitHub Pages och uppdateras när något pushas till `main`. Byter du adress behöver du också ändra `og:url` och `og:image` högst upp i `index.html`, annars tappar delade länkar sin förhandsbild.

## Så fungerar det

- **Mekaniken är äkta.** Varje lager viks upp parallellt med ryggen. Ett papper som är *h* högt och sitter *d* från ryggen täcker *d* till *d + h* när kortet är stängt, så det får inte sticka ut utanför kortets djup. Bryter ett lager mot det varnar konsolen. Stugan är en låda som skevas platt med samma matris.
- **Papper.** Konturer med hål trianguleras och får tjocklek, fibrer och lite genomskinlighet.
- **Ljus.** Stearinljusen och månen ger skuggor som blir mjukare med avståndet. Ljuset på snön utanför stugan följs strålvis tillbaka genom fönstren.
- **Bild.** HDR, ambient occlusion, temporal kantutjämning, skärpedjup, bloom och AgX-tonmappning.
- **Snön** simuleras på grafikkortet med transform feedback.
- **Musiken** är *Stilla natt* (Franz Xaver Gruber, 1818) på en syntetiserad speldosa. Varje ton tänder en stjärna. Luciatåget går till den neapolitanska *Santa Lucia*.

Upplösningen anpassas efter grafikkortet, och inställningen för minskad rörelse respekteras. Saknas WebGL2 visas en enkel hälsning i stället.
