# Botto werkt zich omhoog

Botto is al heel lang stagiair. Hij wil naar de top, dwars door het glazen plafond. Gaat het hem lukken?

3D-klimgame met Botto in zijn bananenpak, van Studio Wotto, gemaakt met three.js, helemaal in de Wotto-huisstijl. Je klimt een
route omhoog vol muziek- en game-dingen die steeds absurder worden, boven een oscilloscoopzee, op de discomuziek van
de Dansende banaan ([muziekfles.nl](https://muziekfles.nl)).

## Spelen

**▶ https://jwotto.github.io/banaan-klimt/** (direct in de browser, op laptop, telefoon en tablet)

- **Tankbesturing:** je hebt alleen een joystick of 4 pijltjes nodig, plus springen en bukken (rennen gaat vanzelf).
  Links en rechts draaien Botto (ook stilstaand; met een joystick draait een kleine uitslag maar een klein beetje, zodat je precies richt), omhoog is vooruit (met een joystick: half duwen is langzaam lopen, helemaal duwen is meteen rennen), omlaag is rustig achteruit lopen (Botto blijft vooruit kijken; uit rennen eerst een
  skid, springen dan = zijwaartse salto). De camera hangt achter Botto en draait mee: strak bij stilstaand draaien, vlot
  bij lopen en rennen, rustiger in de lucht (`tankInvoer`). Sta je even stil zonder te sturen, dan kijkt de camera naar de
  volgende platforms van de route en draait Botto daar rustig naartoe (`routeDoel`). Land je op een nieuw platform, dan draait de camera eenmalig een klein stukje richting het volgende platform en stuurt daarna niet meer bij; ga je lopen vanuit stilstand, dan loopt Botto altijd recht het beeld in, en stilstaand rondkijken met links/rechts draait de camera precies mee. Muis of rechterstick nemen het over: dan is links en rechts
  zijwaarts lopen (zoals in een shooter) en draait de camera niet vanzelf, tot 1 seconde erna (daarna komt de camera zacht terug) of tot R/LB (`vrijeInvoer`). Extra: stampen + springen = duik, springen meteen na een stamp = stampsprong.
- **Echte 3D-botsing:** Botto heeft een onzichtbaar lichaam (capsule) dat botst met de echte vorm van objecten, donuts,
  hellingen en keien (de driehoeken van het plaatje zelf, zonder inktrand, met three-mesh-bvh: `botsVormen`). Je staat op
  schuine randen tot ~57 graden, steiler glij je af, en trapjes stap je vanzelf op. Spring je tegen een schuin ding of een rand aan en ligt de bovenkant hooguit ~1 m boven je voeten, dan word je er meteen netjes op gezet (`erOp`), ook bij een overhang. Het botslichaam is korter dan het plaatje (`HB`), zodat je onder dingen door en door tunnels past. Botto zelf wordt altijd bovenop getekend (wat ervoor staat, wordt gestippeld), zodat het platte plaatje nooit in een donut of schuin ding wegzakt; bij hoge snelheid rekent de game in meer kleine stapjes, zodat je niet door dingen heen vliegt. De schaduw buigt over de vorm onder je mee (`buigSchaduw`), maar loopt nooit over een rand naar beneden.
- **Toetsen:** pijltjes of WASD, spatie springen, shift of C bukken, Q/E camera draaien, slepen met de muis is
  rondkijken (de muis blijft dan vast staan), scrollen is zoomen, M muziek, Esc instellingen. Op een scherm: links
  slepen is lopen, rechts slepen is rondkijken, knoppen SPRING en BUK. Eerst een laadscherm met een laadbalk (beat, eerste muziekstuk, applaus, lettertypes), zodat het geluid meteen klopt; pas daarna verschijnen en dansen Botto, Jantje Willie en Jaimy. Op het startscherm (geel met roze spikkels) dansen Botto, Jantje Willie en Jaimy op een kale beat; bij Start wordt Botto met een salto omhoog het scherm uit gelanceerd, schiet het gele scherm als gordijn achter hem aan en valt hij van boven de game in. Staat het geluid nog uit (de browser wacht op een klik), dan zet de eerste tik of toets de beat aan en start de volgende het spel; de Start-knop start altijd meteen.
- **Controller:** A of B springen, X, ZL of ZR bukken, linkerstick of kruistoets lopen (helemaal duwen is rennen),
  rechterstick rondkijken, LB en RB camera draaien, Start instellingen. In de instellingen: hoe snel je rondkijkt, de dode
  zone en assen omdraaien (`leesPad`, bewaard in `localStorage`).
- **Telefoons:** zonder MSAA, met maximaal 1,5x scherpte, en het plaatje van Botto en de dansers op halve snelheid bijgewerkt.
- **Volledig scherm:** bij Start gaat de game meteen schermvullend; het icoontje rechtsboven (naast het tandwiel), Esc of de schakelaar in de instellingen maakt hem weer klein. Op studiowotto.com/banaan staat de game in een kader; daar maakt de pagina hem schermvullend en verdwijnen header en footer.
- **Instellingen (tandwiel, altijd rechtsboven in beeld):** compact: muziek, geluidjes, volledig scherm en Stoppen (naar de homepage van studiowotto.com). De knoppen Controller en Info klappen de controller-instellingen of het verhaal en de uitleg open.
- **Nieuwe wereld na game over:** ben je alle drie je levens kwijt, dan begin je vanaf je laatste piek in een opnieuw gegenereerde wereld. Een gewone val zet je terug op hetzelfde level.
- **Pieken = promoties:** elke 35 m een groot eiland met Jantje Willie en Jaimy. Ze feliciteren Botto met zijn nieuwe functie
  (altijd iets met stagiair: junior stagiair, hoofdstagiair, CEO-stagiair, keizer der stagiairs …), juichen en klappen. Je voortgang wordt bewaard en je gaat daar verder; "Vanaf het begin" wist alle voortgang.

## Bewegingen

Driesprong, dubbele sprong (salto), verre sprong (rennen + bukken + springen), achterwaartse salto (stil + bukken +
springen), stamp (bukken in de lucht: breekt kisten, mega-stuiter op een trommel), muursprong, langs muren glijden,
randjes pakken en omhoog klimmen.

## Hoe het in elkaar zit

| Bestand | Wat |
|---|---|
| `index.html` | de hele game in één bestand (three.js 0.170 en three-mesh-bvh 0.8.3 van jsdelivr) |
| `snd/applaus.mp3` | applaus bij een promotie, van muziekfles.nl ("crowdyayapplause25pplshort", jessepash, freesound.org) |

- **Soepel op elk apparaat:** de scherpte regelt zichzelf (`stuurKwaliteit`): haalt een apparaat geen 45 beelden per
  seconde, dan tekenen we met minder pixels (lijnen blijven even dik), gaat het weer soepel dan langzaam terug.
  Achter het dichte startscherm wordt de wereld niet getekend.
- **Licht houden:** geen lampen of schaduwberekening; vlakschaduw per vlak (PS1-stijl) zit in de vertexkleuren.
  Eén materiaal voor alles. Inktranden zijn een binnenstebuiten-kopie die in de shader een vast aantal pixels naar
  buiten gaat, en randlijnen zijn `LineSegments2`: alle zwarte lijnen zijn overal even dik, en die dikte schaalt mee
  met de korte kant van het scherm (`schermDik`), zodat ze op een telefoon en een groot scherm even dik ogen. Verre platforms worden
  grover en zonder lijnen (`THREE.LOD`, `LOD_AFSTAND`), zoals bij Spyro. Deeltjes zijn één `InstancedMesh`.
- **Botto** is een plat plaatje dat elk frame op een canvas wordt getekend (`tekenBotto`) en als sprite naar de camera
  kijkt. Hij danst altijd op de tel: de danslaag komt uit de Dansende banaan van
  muziekfles.nl.
- **Muziek:** `maakDiscoLus` is de funk-lus van de Dansende banaan (muziekfles.nl), offline uitgerekend per sectie van
  vier maten (`SECTIES`: funk, zonder kick, breakbeat, zonder akkoorden, acid, breakdown, glijbas, arpeggio-bas,
  chiptune, house, halftime, drum 'n bass). Hoe hoger je komt, hoe meer soorten er langskomen, hoe hoger het tempo
  (`TEMPI`) en elke piek een andere toonsoort (`TRANS`). Elke sectie wordt apart uitgerekend, dus de toonhoogte klopt
  altijd. De tel komt van de audioklok (`muziekBeat`).
- **Geluidjes:** synthklanken (`STEM`) die het akkoord volgen dat op dat moment klinkt (`AKK`) en op de zestiende
  vallen (`opDeMaat`). Sprongen lopen de blues-toonladder op en neer; een blue note gaat razendsnel door naar de 4 of 5.
  Stampen speelt een (bijna-)Hendrix-akkoord. Alleen edelstenen en kisten hebben echo.
- **Wereld:** een route die organisch omhoog slingert: lange rechte stukken, bochten en heen-en-weer (`routeBuigen`, `koers`), die in beeld begint en nooit boven een eerder stuk route stapelt (`plaatsLangs`, `vrijeKolom`; `volgende`, `STUKKEN`), makkelijk in het begin en steeds
  moeilijker en absurder, met stukken als hobbelige mega-eilanden, hellingen, donuts, tunnels, een knoppenveld (synth),
  laserharp, robotstofzuiger, petrischaal, pianotrap, draaitafel, maatplatforms, tetris-blokken, flipperkast, arcadekast,
  kanon, reuzenrad, wolken, luchtballon en ufo-lift, plus ruim 50 losse objecten (`DINGEN`, botsing per onderdeel; kegels, bollen, taps toelopende vormen en keien botsen als hun echte gladde vorm (`profiel`: `profTop`, `profBodem`, `profRmax`), dus je loopt er schuin op en af: cassettebandje, boombox,
  tamagotchi, gelukskat, kopje koffie, sokken, badeend, pizza, lavalamp, vuurtoren …) in willekeurige kleuren en standen.
  Elk gebied tussen twee pieken heeft een eigen volle merkkleur als lucht (`THEMAS`, huisstijl: koraal, blauw, bubblegum, zon, ink). Er zijn nooit tussenkleuren of halfdoorzichtige dingen: overgangen tussen gebieden (lucht, zeebodem) gaan met kleine ronde stippen (halftoon), verder is de lucht altijd één effen kleur (geen gestippelde nacht), half zichtbare dingen met een fijn pixelpatroon (`DITHER_GLSL`, `ditherMat`); is de lucht zwart, dan worden alle inktranden wit, golflijnen en zonstrepen slaan één voor één om. Wat tussen de camera en Botto hangt, wordt
  gestippeld getekend; zit de camera ergens in, dan verdwijnt het.
  Elke 35 m een piek-eiland (`piekEiland`) met Jantje Willie en Jaimy; de voortgang staat in `localStorage`.
- **Zee:** één vlak met 40 lijnen rond de speler, dat als een plat plaatje met de camera meedraait; elke lijn is een
  frequentieband uit de muziek (10 banden van bas tot hihat, dan opnieuw). Hoog boven de zee verdwijnt hij.

## Testen

`window.__spel.test` heeft haakjes om de simulatie stap voor stap te draaien (`pauze`, `update`, `spring`, `buk`,
`toets`), een pose te tekenen (`teken`), de maat te zetten (`zetBeat`) en de muziekrij te bekijken (`muziek`).
