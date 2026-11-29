# Label-batch batch_0179

## Instructies
Je bent een marktonderzoeker voor een Nederlands e-commercemerk dat koperen inlegzolen gaat verkopen. Je codeert Reddit-threads over voeten, voetklachten, schoenen en inlegzolen volgens een vast codeboek.

Regels:
- Citaten (quotes.text) zijn ALTIJD letterlijk en exact uit de bron overgenomen, inclusief spelfouten. Nooit samenvatten, vertalen of verbeteren in dat veld. nl_meaning is een getrouwe vertaling, geen reclametekst.
- Codeer alleen wat er staat. Verzin geen beroep, diagnose of situatie die niet genoemd wordt; gebruik dan null of een lege lijst.
- Scheid eigen ervaring (first_hand=true) van advies uit de tweede hand, diagnoses door vreemden en reclame van fabrikanten.
- Neem ook tegengeluiden en negatieve ervaringen mee: wat NIET werkt is net zo waardevol als wat wel werkt.
- Noteer elke vermelding van koper, magneten, acupressuur of reflexologie, ook sceptische, in 'copper'.
- Een Reddit-reactie bewijst geen klinische werking. Zet claims_risk op 'medical' bij aandoeningen of behandelclaims, 'material' bij materiaalclaims (koper, antibacterieel, geur), anders 'comfort_only'.
- medical_red_flag bij diabetes, neuropathie, gevoelloosheid, branden/tintelen, infectie, (stress)fracturen of ernstige zwelling.
- marketing_insight_nl is een hypothese voor ons merk, geen feit; beloof daarin nooit genezing of pijnvermindering.
- Is de thread niet over voeten/schoeisel/zolen (bijv. een toevallige zoekmatch), zet relevant=false en houd de rest minimaal.

## Opdracht
Label elke thread hieronder volgens het schema `ThreadLabel` in `vocscraper/schema.py`.
Schrijf het resultaat naar `batch_0179.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 8wa730, 1qu74x8, 8uk2pg, 18ilweu).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 8wa730 ===
SUBREDDIT: r/thenetherlands
DATUM: 2018-07-05  SCORE: 37  REACTIES: 57
TITEL: Tegen Rutte is geen kruid gewassen: hij heeft zowel het Binnenhof, als Brussel aan zijn voeten
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e1twnw7] (score 57, diepte 0) Ik erger me echt helemaal kapot aan dit soort artikelen. Rutte is wel het ultieme voorbeeld dat vorm altijd boven inhoud gaat. Je kunt de achterlijkste redenering ophangen en ermee wegkomen als je maar de juist timing en intonatie gebruikt. En de media zijn er niet om er een kritische kanttekening bij te plaatsen, nee, de media zijn er om het vol bewondering op te hemelen. Bah.
[e1tz7vn] (score 48, diepte 1) Dit is niet per se bewondering: 

> Na acht jaar Rutte is het Binnenhof veranderd in de directiekamer van een handelshuis in grijstinten. Oppositie is een fictie, ideologische verschillen bestaan hoogstens nog uit gradaties van halsstarrigheid.
[e1twr9c] (score 32, diepte 0) Rutte lijkt mij als persoon een hele fijne aardige man en goede politicus, maar dit artikel is iets té positief naar mijn idee.

Zo zijn er een aantal zwakke momenten geweest. Kijk naar het aantal afgetreden bewindspersonen in zijn kabinetten, zijn slechte geheugen met " ik heb er geen herinnering aan" of slechte verdediging bij moeilijke debatten zoals over de dividendbelasting.

Ondanks alles moet ik toegeven dat ik toch tevreden ben over de afgelopen jaren. Zeker als je het vergelijkt met het buitenland.
[e1uetvx] (score 31, diepte 1) Het artikel is bovendien een voorbeeld van de kritiek van Rob Wijnberg op de politieke journalistiek (nog los van de vraag of De Correspondent dat heeft opgelost). Namelijk dat de parlementaire pers altijd bezig is met het spelletje en de poppetjes: is Rutte populair? En wat doet hij om dat te blijven?

Op deze manier verzaakt volgens Wijnberg de journalistiek haar taak, zijnde: berichten wat er gebeurt in de politiek en wat daarvan de gevolgen zijn voor de krantenlezer of journaalkijker. Wijnberg vraagt zich terecht af: waarom duiden parlementair journalisten wat er in Den Haag gebeurt en niet specialisten?

Waarom wordt bij debatten over zorg, onderwijs, economie altijd verslag gedaan van wie wat vindt en waar ze het geld *vandaan* willen halen. Waarom nooit onderwijskundigen die vertellen over hoe een goed onderwijssysteem eruit ziet? Waarom gaat het bij het klimaatakkoord over welke partijen wat toegeven en niet over wat klimaatwetenschappers eigenlijk als noodzakelijke maatregelen zien? Daardoor zou de 'nieuwsconsument' werkelijk geïnformeerd worden. Nu weten we slechts dat Rutte populair is, omdat 'ie zo'n toffe peer is.
[e1u4wy7] (score 29, diepte 0) Nooit op Rutte gestemd en zal ik nooit doen. Maar kan m toch wel waarderen. Zo goed is ie blijkbaar
[e1u9icg] (score 25, diepte 3) Dat maakt wel degelijk deel uit van het takenpakket. Een MP zie ik als iemand die voor stabiliteit in Nederland moet zorgen en daarnaast voor- en tegenstanders tot op zekere hoogte moet kunnen verbinden terwijl zijn kabinet hun plannen doorvoert. Daarnaast moet het een goed visitekaartje in het buitenland zijn die het diplomatieke spel goed beheerst. 

Ik vind dat Rutte dat tweede punt zeker beheerst en dat eerste tot op zekere hoogte, maar je zal nooit een perfecte premier vinden.
[e1uadwl] (score 22, diepte 1) Balkenende was geen haar beter dan Rutte. Balkenende traineerde het Irak onderzoek eindeloos om maar een voorbeeld te nemen.
[e1tvzkx] (score 21, diepte 1) [Zo'n normale man](https://www.youtube.com/watch?v=djQDeNbOfio)
[e1vkyw7] (score 17, diepte 2) [De VVD zit met Rutte juist in een piek qua zetelaantal, vorige verkiezingen was hun beste resultaat ooit.](https://nl.m.wikipedia.org/wiki/Historische_zetelverdeling_Tweede_Kamer#/media/Bestand%3AHistorische_zetelverdeling_tweede_kamer_1956_-_2017.png) Ze profiteren daarbij wel van het verval van de gematigde confessionele partijen (het CDA en haar voorgangers steeds minder mensen zijn actief gelovig en de fanatiekelingen zaten toch al bij SGP en CU) en het verlies bij de PvdA (afstraffing voor neoliberaal beleid en reactie op de vingerwijzing van rechts dat immigratieproblematiek veroorzaakt is door links).

Het probleem is straks compleet als de glans er bij Rutte echt vanaf is en we met een stuk of 8 partijen (VVD, PVV, CDA, D66, GL, SP, PvdA en FvD) zitten die 10-20 zetels halen.
[e1u6hqk] (score 15, diepte 1) Zou je ook uit kunnen leggen waarom? Ik vond het altijd maar een houterige man met weinig humor of charisma.
[e1u76ur] (score 13, diepte 2 OP) Dit is een column met daarin een persoonlijke mening, wat dat betreft vergelijkbaar met een opiniestuk.
[e1u9jhm] (score 13, diepte 1) Zelfs een straattegel komt hard aan als deze met kracht gegooid wordt.

^^^insta ^^^edit: ^^^ik ^^^weet ^^^ook ^^^niet ^^^wat ^^^ik ^^^daarmee ^^^bedoel.
[e1u6nzg] (score 11, diepte 2) Een premier moet zijn werk goed doen. Heeft geen humor of charisma nodig.
[e1uwzb1] (score 10, diepte 2) Tijdens verkiezingen is het helemaal erg. 90% van de tijd zijn journalisten of "experts" aan het woord die dan gaan uitleggen of de politiek leiders het "goed" hebben gedaan in het debat. Alsof mij dat kan schelen. Zet inderdaad mensen meer die kunnen uitleggen of de voorstellen waar de politieke partijen zich op richten zinvol zijn of niet en waarom.
[e1unwdx] (score 9, diepte 3) Onzin, charisma is een van de belangrijkste eigenschappen die je als premier kunt hebben. Het is niet alsof Rutte in zijn kantoortje wetten aan het uittypen is.  
Hij vormt een coalitie, verdedigt het beleid van de regering wat grotendeels door amtenaren en partij-experts wordt vormgegeven, vertegenwoordigt Nederland in het buitenland, en is het gezicht van Nederland gedurende zijn termijn. Allemaal zaken waar charisma noodzakelijk is.
[e1ue2zn] (score 9, diepte 1) Die VOC-mentaliteit
[e1vp4rr] (score 9, diepte 1) Precies zo zie ik het ook. Ik stem niet op 'm maar vind hem een prima, normale vertegenwoordiger van Nederland. Hij is inderdaad zo goed, dat men hem altijd kan waarderen, ook als er mindere momenten zijn waar je je bij hem aan kunt storen. (iets wat dit artikel een beetje vergeet).
[e1uh5ub] (score 8, diepte 1) Ik ben links en zou nooit op Rutte stemmen, maar ik vind hem wel degelijk charismatisch.
[e1vifui] (score 7, diepte 3) > Tijdens verkiezingen is het helemaal erg.

En nog erger: die verdomde peilingen. Vorig jaar hadden ze 'afgesproken' om de peilingen niet te serieus te nemen omdat was gebleken dat er nog veel kan veranderen. Gevolg: ze kondigen even aan dat de peilingen niet zoveel zeggen, om er vervolgens tien minuten over te praten.

Oh, en dan heb ik het nog niet gehad over de 'gamechanger'. "We spreken nu rechtstreeks met Harry in Den Haag. Harry, laat ons niet langer in spanning: is er al een gamechanger geweest?"
[e1ulzwq] (score 7, diepte 2) Dan pak je ook wel de twee van de meest stabiele landen van Europa. Ik zou voor geen goud willen wisselen met ook maar één ander land qua politieke stabiliteit, op Zwitserland of Noorwegen na misschien.
[e1tv5b6] (score 6, diepte 0) Ik mis Balkenende.
[e1ui3l5] (score 6, diepte 2) Gelijk die spindokter er achteraan; maar hoevaak ben jij gevallen.
[e1ufsxu] (score 6, diepte 2) (kijk om zich heen) ...toch???
[e1vx1tp] (score 6, diepte 3) Het is ook makkelijker om naar zijn glimlach en stoerdoenerij te kijken dan naar de werkelijke inhoud.
[e1txb3l] (score 5, diepte 0 OP) Volgens mij zit dit artikel niet achter een paywall. Voor wie niet van plaatjes houdt:

Bijna acht jaar na zijn aantreden, en op de dag dat de Tweede Kamer met zomerreces gaat, mag het misschien nog wel eens gezegd worden: Mark Rutte is echt een voortreffelijke premier.

Zo’n goede premier kom je zelden tegen, vriend en vijand zijn het daar over eens. Heerlijk om stevig met hem te debatteren en dan na afloop toch weer even te lachen, arm op de elleboog, hand op de schouder – pittig, en nu samen verder. Zo doen we dat in de Nederlandse politiek: sla de voordeur pas dicht als je weet dat de achterdeur op een kier staat.

Hij leeft als een politieke monnik; ook dat conform de Nederlandse traditie. Trump zou z’n ogen niet geloven als Rutte hem thuis ontving. Niet alleen dweilt hij z’n eigen koffieplasje op, hij veinst ook grote verbazing als ze dat elders op de wereld vreemd blijken te vinden.

Geleidelijk heeft het Binnenhof zich er bij neergelegd: tegen Rutte is geen kruid gewassen. Als verlamd staan we om hem heen. Te lachen om observaties in de trant van: ‘Globalisering is een fopspeen waar iedereen op zuigt en je weet niet wat voor smaak er uit komt.’ Dankbaar voor elk moment dat hij zich in de plenaire zaal vertoont. Zoals Pechtold het onlangs verwoordde: ‘Heel fijn met u te kunnen discussiëren over Europa. Een debat op niveau, zouden we vaker moeten doen.’

Na dat debatje stond treitervlogger Ismail Ilgun de premier op te wachten, in de hoop ook een complimentje te krijgen, omdat hij zo’n oppassende jongen was geworden. Mooi niet, Rutte moest niks van zijn verrichtingen hebben. ‘Ik zal er misschien met een half oog eens zijdelings naar kijken.’

Voor iedereen de juiste woorden, overal de juiste toon. Dat zag je bij de presentatie van het boek van de journalisten Max van Weezel en Wilma Borgman over het kabinet Rutte II, een paar weken geleden in Nieuwspoort. Rutte kreeg de lachers op zijn hand door te vertellen over hoe hij Asscher leerde actief te luisteren: veel ja knikken als Pechtold aan het woord is. Door over die malle Henk Kamp te beginnen, die zich tijdens de ministerraad met alles en iedereen bemoeide, maar uit zijn slof schoot toen Koenders een keer hetzelfde deed. Ook legde hij de principes van de polderpolitiek nog eens uit: ‘Of het nou mooi of lelijk is, vind ik niet zo interessant. De vraag is of het werkt. Het land moet bestuurd worden.’

Na acht jaar Rutte is het Binnenhof veranderd in de directiekamer van een handelshuis in grijstinten. Oppositie is een fictie, ideologische verschillen bestaan hoogstens nog uit gradaties van halsstarrigheid. Dan is het mogelijk in het bestek van een zomer te draaien van Europees scepticus naar huifkarrenpionier. ‘I like to compare it to the wagon trains in those John Wayne Westerns that I watched as a boy’, zei Rutte over de EU. De man die aan het Binnenhof de dienst uitmaakt, heeft ook Brussel aan zijn voeten gekregen. Juncker salueert voor hem, Merkel spreekt van een ‘tiefe Freundschaft’.

Mocht hij al gebreken hebben, dan zijn die van het onzelfzuchtige soort: de neiging gebreken van zijn getrouwen met de mantel der liefde te bedekken en hen tot ver voorbij hun houdbaarheid in bescherming te nemen.

Ik ken zijn vluchtheuveltjes, zei een oppositieleider laatst, na weer een debat over de dividendbelasting. Eerst: ik kan daar niks over zeggen vanwege artikel 67. Dan: u mag daar niks over zeggen vanwege het landsbelang. Vervolgens: hier moet ik u toch wijzen op de internationale context, die mij wellicht wat scherper voor ogen staat. Helpt dat nog niet, dan begint hij – zoals Jesse Klaver overkwam – over een eikeltjespyjama of een dikke BMW.

Die vluchtheuvels blijken niet te demonteren. Ze zijn opgetrokken uit dossierkennis, welsprekendheid en monomanie. De precisie van Asscher, de ironie van Buma, de gespeelde nonchalance van Dijkhoff, de woede van Wilders, de ambities van Klaver, het Latijn van Baudet – alles ketst er op af zonder sporen achter te laten.

Over 71 dagen is hij Kok voorbij, over 186 dagen Balkenende. Dan volgt Drees en over 4 jaar en 28 dagen zit hij langer dan Lubbers. Om hem heen komt alles tot stilstand. Noteer maar vast: zomer 2022, premier Rutte beraadt zich op zijn toekomst; Binnenhof totaal van slag.

Tot die tijd zijn we gedoemd te leven in Ruttonië. Links lacht met rechts, oppositie met coalitie en iedereen lacht met de premier. Als het dan eindelijk stil wordt, staat hij op en roept: koffietijd! Zo vliegt de tijd.
[e1vvmdx] (score 5, diepte 2) Volgens mij volgen jullie beide de debatten niet
[e1w8e6d] (score 4, diepte 4) Volgens mij is de huidige kabinetsperiode ook de eerste keer dat de grootste partij zo klein is. Het is ook niet zo dat de VVD het ineens veel beter is gaan doen (al zitten ze met Rutte wel in een piekperiode), maar meer dat de traditioneel grootste partijen (CDA/KVP en PvdA) het veel slechter doen.
[e1u0xab] (score 3, diepte 1) Je bent zeker niet de enige die zich kapot ergert aan dit artikel, ik dacht éérst dat het een opiniestuk was maar nee.

Dit ariekel leest zo fout dat het eerste woord in mijn opkomt "propaganda" is. Dit had net zo goed in de Telegraaf kunnen staan. Persoonlijk komt Rutte bij mijn meer over als iemand die de "juiste" woorden op het "juiste" moment plaats, zijn media momenten zo goed mogelijke benut, en zich beroept op zijn vergeetachtig getuigen of "het nationaal belang dat dit niet naar buiten kan" als het hem te heet onder de voeten wordt.
[e1vms7i] (score 3, diepte 2) > Persoonlijk komt Rutte bij mijn meer over als iemand die de "juiste" woorden op het "juiste" moment plaats

Dat is dan ook een groot deel van wat politici heel de dag doen. Hoort bij het creëren van 'draagvlak'. Echt enkel en alleen op inhoud regeren kun je alleen als je partij een absolute meerderheid heeft, anders blijft het altijd -tenminste voor een deel - een populariteitswedstrijd.
[e1uniwg] (score 3, diepte 3) Ik heb me er niet in verdiept, maar ze hebben toch alleen een versie weggestemt? Met amendementen kunnen er nu wijzigingen in de wet worden aangebracht, maar de wet is niet van de baan.
[e1v0528] (score 3, diepte 2 OP) Zelfs een insta edit komt hard aan als deze met kracht gegooid wordt.
[e1w7o4g] (score 3, diepte 1 OP) Bedoel je "ik ben het, Senaat" of "ik ben de Senaat"?
[e1ugv3i] (score 2, diepte 2) [Linky](https://www.youtube.com/watch?v=mBN8xJby2b8)
[e1uogx7] (score 2, diepte 3) *uitgesteld, niet weggestemd.
[e1uxzys] (score 2, diepte 2 OP) Met als kan jij president van Nederland worden.
[e1u5flk] (score 2, diepte 1) Hij bewijst het tegendeel.
[e1ujwfe] (score 2, diepte 3) Prima, meningen mogen verschillen.

Charismatisch als in hij lijkt op het eerste gezicht een aardige degelijke man.
[e1w1bli] (score 2, diepte 4) Welke inhoud?  


Jokes aside, Rutte is vooral dit termijn een doek met niks d'r achter.
[e1v1t83] (score 2, diepte 0) Niet mijn Brussel.
[e1vslz1] (score 2, diepte 0) "Ik ben het senaat!"
[e1wuyzq] (score 2, diepte 3 OP) Bedankt voor de verduidelijking.
[e1ty581] (score 1, diepte 1) Ik niet, wat een flater was dat naar buiten toe.
[e1ujr73] (score 1, diepte 2) Ik sluit me daar niet bij aan maar wellicht is hij inderdaad wel de perfecte representatie van ons land. 

En charismatisch als in de obama factor of als in het is wel een aardige degelijke man?
[e1whrtw] (score 1, diepte 2) Ja.
[e1wbs7c] (score 1, diepte 0) Het ligt er een beetje aan hoe je het zit.

Rutte is geen goede debatteur-politicus per se. Tijdens de dividenddebatten bijvoorbeeld; de opposite weet dondersgoed dat hij liegt als hij zijn 'ik kan het nier herinneren' verhaaltje ophangt. Maar het maakt niet uit want zo lang ze in meerderheid hebben in het parlement gaat Rutte toch nergens heen. Daar hoef je niet een goede debatteur voor te zijn.

Een goede debatteur-politicus zou dan komen met verhalen die wel geloofwaardig zijn.

Hij is echter blijkbaar wel heel goed in stemmen trekken en het PR-spelletje spelen. Voorbeeld;

>Niet alleen dweilt hij z’n eigen koffieplasje op, hij veinst ook grote verbazing als ze dat elders op de wereld vreemd blijken te vinden.

'Veinst' is hier het sleutelwoord. Hij weet heel goed dat het ene PR moment voor nederigheid was.

>Mocht hij al gebreken hebben, dan zijn die van het onzelfzuchtige soort: de neiging gebreken van zijn getrouwen met de mantel der liefde te bedekken en hen tot ver voorbij hun houdbaarheid in bescherming te nemen.

Dit is wel een beetje lachwekkend. Dit is op hetzelfde niveau als "Meneer, wat zijn uw zwakke punten?" "Nou, ik ben té perfect en dat vinden mensen intimiderend".

>Die vluchtheuvels blijken niet te demonteren. Ze zijn opgetrokken uit dossierkennis, welsprekendheid en monomanie. De precisie van Asscher, de ironie van Buma, de gespeelde nonchalance van Dijkhoff, de woede van Wilders, de ambities van Klaver, het Latijn van Baudet – alles ketst er op af zonder sporen achter te laten.

Dit is een beetje wat ik bedoelde eerder. Het enige wat uitmaakt is of leden uit je eigen partij de motie van wantrouwen tegen je steunen. De rest is alleen maar schijn.
[e1ucpe4] (score 0, diepte 1) Als die nieuwe copyright wetgeving door het Europees Parlement komt dan had jij/Reddit nu een probleem geloof ik.
[e1ukaqq] (score 0, diepte 2) Was gekomen, is al weggestemd
[e1ukt1f] (score -2, diepte 0) Rutte is een perfect voorbeeld van iemand die overal mee weg komt door zich gewoon compleet van de domme te houden. Die passieve attitude laat iedereen denken dat hij het echt meent als hij zegt dat hij het dit keer echt niet zo bedoelde!
[e1u1k9i] (score -5, diepte 0) Rutte heeft de charisma van straattegel bij slecht weer
[e1u984w] (score -6, diepte 2) En mensen zoals jij zijn helaas het probleem.

=== THREAD 1qu74x8 ===
SUBREDDIT: r/thenetherlands
DATUM: 2026-02-02  SCORE: 332  REACTIES: 57
TITEL: Ongeloof om ‘afschuwelijk’ filmpje in azc: beveiliger laat asielzoeker voeten kussen
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o38chn8] (score 340, diepte 0) De beveiliger is niet meer werkzaam bij het asielzoekerscentrum. Omdat het om een 2,5 jaar oud en afgehandeld incident gaat, doet het COA geen verdere mededelingen.
[o38jchn] (score 148, diepte 1) Blijkbaar is dit welverdiend volgens ongeveer 1/3 van onze bevolking. De PVV (en onderhand ook VVD) in de regering heeft bijgedragen aan het normaliseren van het dehumaniseren van mensen in nood, zoals asielzoekers.
[o38rgpn] (score 114, diepte 1) Gelukkig. Bizar waar mensen toe in staat zijn zodra ze anderen dehumaniseren en demoniseren.
[o38hqa7] (score 113, diepte 0) Wtf is dit nu weer voor iets idioots..
[o38l4ov] (score 60, diepte 3) Wat barmhartig van je.
[o3aml3a] (score 59, diepte 0) Dat die vent niet werkzaam is bij een azc wil niet zeggen dat hij ontslagen is bij Trigion. Ik vind dat die "beveiliger" vervolgd mag worden voor zon actie!
[o3alf23] (score 48, diepte 2) En D66 wordt er inmiddels dus ook in meegezogen. De honger naar de macht heeft Jetten een enorme ruk naar rechts doen maken. Niet alleen op het gebied van asielzoekers (hij gaat het beleid van Faber gewoon uitvoeren), maar ook bijvoorbeeld op het gebied van inkomensongelijkheid (die zal onder Jetten-I nog meer toenemen) en zorg.

Nu begrijp ik heus wel dat er bezuinigd moet worden, omdat we in dit land jarenlang (waaronder 14 jaar Rutte) onze defensie hebben verwaarloosd, maar Jetten lijkt het vooral weg te willen halen bij de minderbedeelden. Ofwel, de rijken worden rijker, de armen worden armer. Precies zoals de VVD het graag ziet.

Yesilgöz is de grote winnaar van het nieuwe kabinet; ze heeft werkelijk vrijwel alles gekregen waar ze om heeft gevraagd. En Jetten wil blijkbaar zo graag premier worden, dat hij bereid is haar alles te geven wat ze eist.

Ik vermoed dan ook dat D66 bij de volgende verkiezingen hard afgestraft zal worden en weer in de enkele cijfers terecht gaat komen. En dat is dan zeer terecht.
[o3azx55] (score 44, diepte 2) > Bizar waar mensen toe in staat zijn zodra ze ~~anderen dehumaniseren en demoniseren.~~ een beetje macht krijgen.
[o3an1s3] (score 39, diepte 1) Dat experiment is heel achterhaald en allang debunked voor zijn foute methodologie. Serieus, lees erover. Veel psychologische experimenten in die tijd zijn echt niet goed maar blijven veel mythes in leven houden.

Bron: https://decorrespondent.nl/5812/de-echte-les-van-het-beruchte-stanford-prison-experiment-vertrouwen-is-sterker-dan-haat/d2cf1ad9-2bc9-0df1-22a7-ec61dad74365
[o3aita9] (score 30, diepte 1) Op zich gebruikelijk bij een quote.
[o38s8r0] (score 29, diepte 5) Meest empathische bloedmuur fan
[o38k7fx] (score 29, diepte 0) Joh en het vorige kabinet stroomde zo over van medemenselijkheid.
[o397h0i] (score 24, diepte 3) Moet je je voorstellen dat er dus ook een groep is die jou het land uit wilt. Ga lekker in een autoritaire ethnostaat wonen en zie maar hoe je dat bevalt.
[o3am1fc] (score 23, diepte 3) Je mag het huidige kabinet ook gewoon yesilgoz-I noemen hoor
[o3akrsk] (score 19, diepte 3) Sandro Kortekaas
[o3b1n1s] (score 16, diepte 1) Een filmpje van een 2,5 jaar oud incident wat door het COA is afgehandeld, en die persoon is er niet meer werkzaam. 

En ik denk dat het enige lid van de PVV, klem van geluk onder zijn bureau zit na het zien ervan.
[o3awaq7] (score 15, diepte 4) Ze zijn er altijd van overtuigd dat ze niet bij de onderdrukte groep zitten, maar bij de onderdrukkende.

Totdat ze natuurlijk niet van zoveel immuniteit genieten als ze dachten te hebben en het te laat is.....
[o3aynyu] (score 15, diepte 5) Maar vroeger hadden ze wel bij het verzet gezeten!!! Heus!!
[o3ahxti] (score 15, diepte 0) Vreemde keuze van de redactie AD om het woord 'afschuwelijk' tussen aanhalingstekens te zetten.
[o38hmpt] (score 10, diepte 1) Nou nou die vergelijking gaat wel erg ver.
[o3b5c2l] (score 9, diepte 3) Haal je nu niet VVD en D66 door elkaar?
[o3b010t] (score 9, diepte 3) Wij kregen er wel een dikke kanttekening bij dat het methodologisch zwak was.
[o3apwuu] (score 7, diepte 2) En toch wordt het nog steeds geleerd op de uni als een machtsprincipe.
[o3asz2h] (score 7, diepte 3) Ook nog op het HBO voor de lerarenopleiding
[o3axvns] (score 7, diepte 3) I know, ik haat het
[o38jpks] (score 6, diepte 3) Deze vluchteling wordt vernederd, maar t' is toch net ff van een andere orde dan Abu Ghraib.
[o3bax0d] (score 6, diepte 6) Dat is waarom er op rechtse rellen zoveel prinsenvlaggen te vinden zijn.
[o38n52e] (score 5, diepte 1) De vernedering in het filmpje is onacceptabel en gaat ver over de streep, maar Abu Ghraib was een terroristisch niveau van mishandeling en ging kilometers verder over die streep heen
[o3b3m3c] (score 5, diepte 1) Het zou erger zijn als ze zelf een waardeoordeel geven; dat brengt je onpartijdigheid als nieuwsmedium in gevaar
[o3d627i] (score 4, diepte 3) >Hoewel Kortekaas door zijn werk in het asielcircuit dagelijks te maken krijgt met schrijnende situaties, raakt deze video hem diep. „Ik heb in al die jaren nog nooit zoiets gezien. Ongeacht de context: dit is mensonterend en absoluut afschuwelijk.”


Vreemd, staat er gewoon bij.
[o3c2qr1] (score 4, diepte 1) En dit is een geintje in jouw ogen?
[o3amlp3] (score 3, diepte 4) Goed punt. Daar had ik nog niet eens aan gedacht... Maar dat is inderdaad een betere benaming.
[o3d60z6] (score 3, diepte 4) Just because she got to decide who was in the government and what the government agreement looks like doesn't mean-

Oh wait, yes it does.
[o3bo583] (score 3, diepte 1) Niet alles is een complot
[o3djcj2] (score 2, diepte 3) á la Das Experiment (2001). Het zit helaas in de menselijke aard.
[o3bcci5] (score 2, diepte 3) Ik wil dat je ongelukkig bent, maar je kunt niet alles hebben. 🤷🏼‍♂️ 

Maar gezien je opmerking ben je het al.
[o3c2aj3] (score 2, diepte 3) Van mij mag jij het land uit. Voor het eerst in je leven leren hoe het is om in een ander land te zijn als minderheid.
[o3bxtua] (score 2, diepte 3) Optimistisch van je dat je denkt dat D66 afgestraft zal worden. Ook al worden ze dat(is al eerder gebeurd) zullen ze de volgende keer gewoon weer met een zee aan beloftes en mooie praatjes komen(ook al eerder gebeurd). Dan kunnen ze als ze weer een van de grootste zijn weer alle beloftes en praatjes aan de kant zetten om VVD beleid in- en uit te voeren(natuurlijk ook al eerder gebeurd).

Maar wie weet, misschien als dit vaak genoeg gebeurd zal men vanzelf wijzer worden. Denk alleen niet dat ik dat nog zal meemaken, denk mijn nichtje van nog geen eens 1 jaar ook niet.
[o3ajos8] (score 2, diepte 0) Stanford Prison Experiment... Geef mensen macht, en zie de gevolgen...
[o3el4wo] (score 2, diepte 0) Wat een tyfuslul
[o3oe9m3] (score 1, diepte 4) Hier dacht ik ook direct aan
[o3ti545] (score 1, diepte 5) denk dan ook meteen even aan de Abu Ghraib gevangenis. Ook heel fun fact. Niet gecoacht, wel echte martelingen omdat de menselijke morele waarden zonder evenwichtig sociale controle compleet uit de bocht vliegen.
[o3qtwp0] (score 1, diepte 4) Fun fact: de onderzoeker coachte de deelnemers van het experiment om bruut, dominerend en denigrerend te zijn naar de 'gevangenen'. Ze werden letterlijk apart genomen en hen werd verteld dat ze te aardig/lief/zacht waren en dat hij dat gedrag niet wenst lol
[o3um0jt] (score 1, diepte 1) Ontslaan is niet genoeg vind ik.
[o3vlssr] (score 1, diepte 1) Ik heb meegekregen van de mensen die daar werken dat hij juist op een andere locatie werkt als een leidinggevende.
[o3tizbm] (score 1, diepte 2) Tekstboek fascisme: zoek een makkelijk herkenbare groep uit, die zich niet of nauwelijks kan verdedigen. Dehumaniseer ze, en creëer problemen die je op hen projecteert. Voila: een gemeenschappelijke vijand waarmee je je bevolking eensgezind achter je krijgt.
[o3ajq8g] (score 1, diepte 2) Wie quoten ze dan? Dat haal ik niet uit de tekst.
[o3he44g] (score 1, diepte 1) Deze man werkte voor een bedrijf dat ingehuurd is door Trigion. Uit doorgaans betrouwbare bronnen heb ik vernomen dat hij in ieder geval niet meer werkzaam is voor Trigion als organisatie.
[o3um7gt] (score 1, diepte 1) De man die kust lacht niet.
[o3bompg] (score 1, diepte 2) Dit is wel heel toevallig door precies op het juiste moment naar buiten te brengen, wordt nog eens versterkt omdat het al 2,5jr oud is.
[o3brbjs] (score 1, diepte 2) Er zijn wel gemeenteraad verkiezingen over 6 weken.
[o3bt7qm] (score 1, diepte 1) Hoe zet dit de PVV een mes in de rug dan??
[o3b4h82] (score 0, diepte 2) De VVD waait gewoon met alle winden mee als ze maar in de kamer kunnen zitten.
[o3bfbi6] (score 0, diepte 4) VVD kan er ook wat van.
[o38j9y8] (score -1, diepte 2) Abu Ghraib ging in elk geval over gevangenen, hoewel dat ook twijfelachtig is. Maar hier wordt gewoon een onschuldige vluchteling vernederd en mishandeld.
[o38fa2u] (score -4, diepte 0) Dit doet denken aan Abu Ghraib. [https://www.ebsco.com/research-starters/military-history-and-science/abu-ghraib-torture-scandal](https://www.ebsco.com/research-starters/military-history-and-science/abu-ghraib-torture-scandal)
[o3b41st] (score -9, diepte 0) Waar lees je het complete verhaal?
[o3at1ld] (score -40, diepte 0) Geintje moet kunnen toch.
[o38l8xd] (score -67, diepte 4) Zo ben ik :)
[o38kn1p] (score -86, diepte 2) Ik wil ze alleen maar het land uit... van mij hoeven ze mijn schoenen niet te kussen. Liever helemaal niet, zelfs.

=== THREAD 8uk2pg ===
SUBREDDIT: r/BarefootRunning
DATUM: 2018-06-28  SCORE: 16  REACTIES: 56
TITEL: Plantar Fasciitis vs Minimalist Footwear
POST (source_id=post):
I've been wearing minimalist shoes for running / exercise for almost two years. I wear "normal" shoes when I'm not working out / exercising. I wear something minimalist for jumping rope too - really jumped a lot the past 10 months. I feel like I woke up with soreness in my feet occasionally after I would do a vigorous workout/run.

Last month I did something where my left heel has been really hurting. No clue what caused it. I'm going through all the standard advice for PF - calf stretching / strengthening, massaging, compression socks, and a night splint which seems to help the most.

So, my question is did you continue doing minimalist shoes while dealing with PF? Also, could my daily shoes that are "normal" (casual Sketchers / Colombia low top hikers) be the bigger part of the problem? (Since my feet are in those shoes 8+ hours a day)

I feel like there's lots of info out there, much of it being anti-barefoot / anti-minimalist. The info also talks about supportive footwear and replacing anything that seems worn. Minimalist isn't supportive at all... So I'm kinda confused as to what to do. Is footwear to blame for PF? Or not so much?  

I realize that you folks aren't docs or anything, but there's so much conflicting info out there that I thought maybe some personal experiences from other minimalist footwear wearers would be just as helpful.

**Edit update after the original post:**
This is what led me to my unprofessional PF self diagnosis... The pain is sort of dull and annoying. Sometimes around my heel and into my arch a little. If I put pressure on my foot - - with my fingers to find the most painful spot - - that's when I find the painful spot where my arch & heel meet. The general dull pain seems like it can be on either side of my heel (inner or outer) and little toward my arch depending on the day. My pain is for sure worse first thing in the morning after resting. Not near as bad after sleeping with the night splint. Massaging my foot seems to help, and when I recently massaged my calves they were sore the next day but my heel felt a little better. Calf stretches and raises seem to help marginally with the pain. Treating like PF seems to help whether this is PF or not... dunno. I guess I've read / seen enough info that says docs like to say that any pain on the bottom of the foot is PF. Quacks like a duck?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e1fxavz] (score 13, diepte 0) See a doctor to make sure there's nothing else serious going on.

As far as I understand it one contributing factor to PF is weak arches. Supportive footwear doesn't do anything to strengthen arches and over time can make arches even weaker.

Of course, orthodics and supports are a quicker fix and popular for that reason. You experience pain, you get support and the pain stops. Yay. Over time that can lead to absolute dependence on support and even a downward spiral where muscles get even weaker and you need more support and your risk of injury just continues to go up.

The long-term solution is strengthening your arches and feet and that's where barefoot/minimalist comes in. I'd strongly recommend changing out all your foot wear to minimalist. That's what I did and just going about my day without cushioning and support really went a long way toward strengthening my feet and everything else.

Remember: if you put a cast on a broken arm eventually the cast must come off and you do PT. You don't live the rest of your life with the cast on and assume that's normal. If you need some support in the short-term to heal that's what you should do but once healed you'll want a long-term solution which involves slowly, patiently strengthening your feet. And perhaps the best way to do that is go 100% minimalist and barefoot.

On top of that if you haven't run completely unshod I can't recommend that enough. Minimalist shoes provide a lot of protection from friction which is far more consequential to running than impact. You can still do plenty of damage with all that traction and lack of feedback. Exposing your skin to the ground acts as an early-warning system. If your bare feet hurt now that's a sign you're doing something that will cause injury further up the body later on. So, you figure out how to run in bare feet without pain and that keeps you very far from injury.
[e1g26r0] (score 10, diepte 0) Barefooting/minimalist cured my pf. Anecdotal evidence but it's all I got. 

"A pain in the heel" doesn't necessarily sound like plantar fasciitis though
[e1g1jfj] (score 5, diepte 1) > Even my thin hurraches gradually let my form drift some, spending half or more of my running time fully unshod helps keep my feet and lower legs happy.

Same here. I pulled a calf muscle back in March because I was running full-time in huaraches with Luna Tabu booties (MN spring). I just have difficulty running with anything on my feet full-time and staying safe. Barefoot is my safe mode.
[e1g10u5] (score 4, diepte 2) > I have run barefoot, and I feel like my form is the same as my sandals. However, I've not run unshod very much at all. Just enough to compare my form.

It's easy to fool yourself there so be careful. Your form does change a lot in response to very subtle bio feedback. You will never consciously notice it changing because it has to do with reflex and instinct. I'm in MN so we get similar winters. Think about what happens if you're running and hit an icy spot. Your body automatically reacts to keep yourself from falling. You don't logic your way through steadying yourself on ice your body does it for you.

That exact same effect happens on a less-dramatic scale with every footstep of running and significant changes occur depending on how much traction your feet feel, how level vs uneven the ground is and how much or how little bio feedback you're getting. I don't feel my form change much between barefoot and sandals but my cadence counter shows a clear 7-10spm cadence difference between both. And this is after 6 years of minimalist, 3 years of barefoot and a lot of work on my form. Just that thin strip of tread can make a huge difference in how your whole body moves despite any conscious effort.

And you can still get away with damaging/inefficient form doing shorter barefoot runs.  I didn't really figure out good, safe, efficient form until I challenged myself to do long (6+ mile) unshod runs. For me anything over 4-5 and my feet started getting super tender. That was a sign of potential injury in the long term as well as a lot of inefficiency in my gait. So, I had to figure out how to run with a lot more finesse than force and that worked. Feet are tougher than we think and can take a lot of punishment. They're sensitive to offset that toughness because they need to warn you if you're doing something that's going to injure you.
[e1g04ds] (score 4, diepte 0) I've been barefoot/minimalist full time for 10+ years.  In the past few years I've gradually drifted now toes minimalist for my running.  But when I notice new aches and pains (particularly my Achilles) I have to get back to running full barefoot.  Even my thin hurraches gradually let my form drift some, spending half or more of my running time fully unshod helps keep my feet and lower legs happy.
[e1g28n0] (score 4, diepte 0) https://youtu.be/tNPfbB2sX5Q
[e1ggstn] (score 4, diepte 2) Controversial opinion probably but don’t take this sub as your only advice. Everyone will of course recommend that more minimalism is better but that’s what works for people on this sub as otherwise they wouldn’t be here. Go to a different sub and the response will be similarly anecdotal but possibly with completely different advice. I’ve had similar issues and as much as I want to believe, in terms of actual evidence either way and not just bro-science blogs, it doesn’t seem that there is much. Rest and experimentation are likely to be as helpful as anything else. Good luck!
[e1g7dgi] (score 4, diepte 0) One thing that I don't think is talked about enough is the need for rest. I had PF a while back and what finally cured it was just not doing anything challenging for that area for a couple of weeks.

More recently after some longer trail running I had some soreness in my arch. I took 3 days off running and I haven't felt any soreness since.

It's also important: once all the pain and soreness is gone you want to spend some days doing strengthening exercises instead of running to build up strength and endurance in any areas you are feeling pain.

Hope this helps.
[e1ghg18] (score 3, diepte 1) I agree minimalist/no shoes helped cure my PF, but I did have pain in my heels from PF. Just my experience.
[e1g4hge] (score 3, diepte 0) If it's heel pain only, then it might be bursitis. I had that once and it felt like stepping on a nail. Got prescribed NSAIDS and rest.
[e1gv1dm] (score 3, diepte 3 OP) Yeah. That's doesn't sound appealing. Probably solid advice. Tough pills to swallow.

I love being active. Running, jumping rope, doing stuff like burpeee/drills, and getting 20k steps in a day. Rest is what the fat guy from 9 years ago always wanted. Not me from 2018. LOL
[e1fy4fd] (score 2, diepte 1 OP) I primarily run in the Xero Venture sandals, but I've also run in Xero Prio or VFF KSO EVO. The more I think about it, I feel like this winter really set me back. Too much walking outdoors in non-minimalist shoes (Cold miserable winter this year in Pennsylvania). I remember running 3 or 5 miles back in March (when the sun finally showed up again) in my sandals and hurting for days. I wonder if that first run in the Xero sandals after wearing heavy footwear all winter started this mess.

I have run barefoot, and I feel like my form is the same as my sandals. However, I've not run unshod very much at all. Just enough to compare my form.

Your point about the cast is spot on. Same for the orthotics. It makes perfect sense that support makes your feet weaker. FWIW I've never had foot issues until I started down the minimal path. I read an article about heel striking and it made perfect sense. I certainly love the soft landing of lightly shod, and really feeling the ground. Now, if I can just get these feet healthy.
[e1hhwhn] (score 2, diepte 1) I am going to agree with trevise1138 and add that the lower leg muscles need to be strengthened. This will take the stress off your heel.

I had PF problems about 6 years ago and the 10 years prior. It would come and go. I tried many things to fix it, a Doc prescribed inserts, sleeping with my foot braced to stretch the heel. I found no relief. Then I read several articles stressing the importance of strengthening the lower leg muscles. I began experimenting and came up with balancing on one foot with the other foot behind and bending forward. The balancing strengths the ankle and lower leg muscles and the stretching toward the floor stretches the muscles in the back of the leg.

I have had no issues with PF in the past 3 years of performing this stretch. I continue to do my stretches daily to avoid the this from recurring.  I have run for 3+ years with minimalist shoes, Inov8 195s and my work dress shoes have a small heel. I also take off my shoes as often as possible to give my feet a break from shoes.
[e1gazg5] (score 2, diepte 1 OP) It's typically painful on the inside of my heel where it meets my arch. Sometimes its been painful on the opposite side. Pretty much every video or diagram for PF points to those spots... But obviously this is self diagnosis with the help of Dr YouTube.
[e1hol9w] (score 2, diepte 2 OP) That's what the video said. Blamed cramped toes for cutting off circulation to the plantar tissue. Said the solution was toe spreaders. I actually feel that my big toe is pretty straight and my toes are loose... I feel that is from wearing minimalist shoes with a wide toe box or sandals.
[e1gasto] (score 2, diepte 1 OP) Yeah, I've been resting pretty good. I still have been walking my 10k steps a day... The fitbit life. Hope that's not too much. In the past month I have done very little running and jumped rope once last night.
[e1gixup] (score 2, diepte 2) 10k could very well be to much if the tissue is damaged, especially in minimalist footwear which demands a lot from you feet. Try reducing to 5-6k for 5 days and see if that helps.
[e1gftwt] (score 2, diepte 0) Currently going through a similar problem. Ran my first Marathon in December and took home a bad case of PF for the first time. It would hurt like a bitch when I pressed softly on my heel, I would light up and shout expletives in pain. Walking was painful, standing was painful, and I pretty much avoided putting any weight on it. Rested for a month but no relief, so I continued on with my life and training despite the pain. Finally went to the doc 5 months later, had X-rays to confirm nothing was broken or anything, got referred to my podiatrist and now I'm finally getting better! 

...But it's not because of that numnuts, it's despite of him. He did the standard doc procedure of prescribing me orthotics, told me to buy an even more supportive running shoe (!!! I was already running in thick Brooks), and to never ever EVER walk barefoot even at home. I smelled his bullshit a mile away. But I tried his orthotics just to see, ended up having to rip em outta my shoes halfway through the day because they made my feet cramp so badly. The only good thing that came out of thosse visits were the reminder to roll my feet multiple times a day with a frozen water bottle and roll/stretch the calves. He also served as motivation to grab my pair of Vivobarefoot shoes and actually start wearing them again, just to spite him. Just by walking a mile to/from work in those, I can feel my arches stretching out and my feet muscles building back up. I also continue to roll out at least 2x/day. It's not completely better yet, but it's getting there! I'm excited to get the Vivo Portos so I can wear "barefoot" shoes while at work. I still run in brooks for the time being, but I'm working on building up to running and working out in more minimalist type shoes. Good luck!!
[e1guvzd] (score 2, diepte 1 OP) Well, I've been taking it easier the last month. Still not complete rest. I'm sure o could rest it even more. 

Also, I agree that the seldf-diagnosis leaves a large margin of error. Even when I read about heel spurs there seems to be an overlap of symptoms, and also not even clear info which comes first. I'll probably need to break down and get a medical opinion... But it's one of those things that are just mildly infuriating. I could ignore it and run or jump rope. I hate these type of injuries.
[e1hp8aj] (score 2, diepte 1 OP) What do you mean "typically presents more broadly than that"? Like someone with PF describes pain on the entire foot? I really didn't say much in the original post other than heel pain... Pretty much that I already decided it was PF. HaHaHa

I guess because I've read that PF is slow about healing would be the main reason I haven't gone to the doc. I'm at about a month of cutting out running & jumping rope and there is improvement. Like you said I'm treating *like* PF. 

This is what led me to my unprofessional PF self ~~diagnosis~~ treatment..... The pain is sort of dull and annoying. Sometimes around my heel and into my arch a little. If I put pressure on my foot - - with my fingers to find the most painful spot - - that's when I find the painful spot where my arch & heel meet. The general dull pain seems like it can be on either side of my heel (inner or outer) and little toward my arch depending on the day. My pain is for sure worse first thing in the morning after resting. Not near as bad after sleeping with the night splint. Massaging my foot seems to help, and when I recently massaged my calves they were sore the next day but my heel felt a little better. Calf stretches and raises seem to help marginally with the pain. Treating like PF seems to help whether this is PF or not... dunno. I guess I've read / seen enough info that says docs like to say that any pain on the bottom of the foot is PF. Quacks like a duck?
[e1hiw63] (score 1, diepte 2) I have the same problem. Could you link a video with the stretch you are doing?
[e1hojop] (score 1, diepte 2 OP) I have been doing calf stretches and calf raises. Not as much as I should, but much more this past month. I'll try your balancing move. Also, I frequently jump rope & do stuff like burpees... Wouldn't jumping rope strengthen my lower leg muscles?
[e1gb0kl] (score 1, diepte 1 OP) Interesting.
[e1hjsra] (score 1, diepte 1) TL;DW What is often diagnosed as plantar fascitis (inflammation) is actually plantar fasciosis (dead tissue). It is caused by a restricted blood flow from wearing typical shoes.
[e1iuej9] (score 1, diepte 1) Very interesting. Recently spent a bit of time walking around in boots and had a bit of a return of my pf, this is very interesting info
[e1iy5lr] (score 1, diepte 2) Yeah I'm considering enlisting and this is something I'm really worried about. They make minimalist boots but I'm not sure I'll be able to use them.
[e1joldi] (score 1, diepte 3) It matches a bit of my observation these past months I was walking with the boots on uneven hilly terrain and flexing of the toe box seemed associated with the pain coming back, which puzzled me because I didn't understand how this stretching could be bad for the plantar fascia and I seemed to be making the same movements when wearing lighter shoes or later when I tried going unshod over the same terrain in nicer weather.

Knowing this mechanism you may be able to regularly just flex the toes downwards even in the boots or take them off every now and then for a break... or convince your nco you can run faster barefoot than they can shod...
[e1gay4r] (score 1, diepte 1 OP) It's typically painful on the inside of my heel where it meets my arch. Sometimes its been painful on the opposite side. Pretty much every video or diagram for PF points to those spots... But obviously this is self diagnosis with the help of Dr YouTube.
[e1gn3fm] (score 1, diepte 3 OP) > as I want to believe, in terms of actual evidence either way and not just bro-science blogs, it doesn’t seem that there is much. Rest and experimentation are likely to be as helpful as anything else.

This is pretty much how I feel. There is so much conflicting info out there. I don't wan to go see a podiatrist and have them say rest and orthotics and some thick shoes.  I like the feedback of thin shoes and not heel striking. That's where I want to be. That's why I'm OK coming to this echo chamber to hear opinions. 

I'm thinking I might call my local ART chiropractor. He did some good stuff for rotator cuff tendinitis a few years ago.
[e1itud1] (score 1, diepte 2) Do you get the ouchies when you take the first few steps in the morning?
[e1po5fr] (score 1, diepte 3 OP) Yes, for sure. Hurts when I take the first steps. Not sharp like stepping on a Lego, more like dulll and stiff - - reminds me of sore muscles. I think it was worse a few weeks ago before I started wearing the. Ight splint. Haven't worn it last few nights. I really do think it's improving, but I think it's a slow process. My biggest question with this post was - what do I do now as it's slowly healing? Regular shoes? Minimalist shoes? Replace them all? When I walk in minimalist shoes I land softer than I do in "normal" shoes. So, I'm not sure getting away from minimalist is the solution.... As much as just reducing total volume of strain from walking, running, and jumping.
(29 reacties met lagere score weggelaten)

=== THREAD 18ilweu ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-12-14  SCORE: 212  REACTIES: 56
TITEL: A great shoe shop is your BIFL partner
POST (source_id=post):
These are my 7 year old Redwing 875 work boots. They've been resoled 4 times. Last time they replaced the cracked insoles and touched up some stitching. These boots just get more comfortable every year. If you're lucky enough to have a quality boot / shoe repair person, keep them in business!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kdeayrr] (score 54, diepte 0) Those look unbelievably comfortable and perfectly broken in.
[kdebqvu] (score 26, diepte 0) My bf has similar Red Wing boots, but it’s a collab with Indian Motorcycles. Even a boot salesman said KEEP THOSE, resole them, and it’s a better value than anything new you can buy.
[kdeetq4] (score 16, diepte 0) Sadly shoemaker in my town costs more than actually buying another cheap pair :/
[kdefsyx] (score 14, diepte 1 OP) I hear ya, but then you're locked into cheap boots forever. If my feet, knees and back are happy at the end of a work day, I'll spend money on that all day long.
[kdebt1o] (score 12, diepte 1 OP) They are. They take a long time to break in, but once they do you never want to give them up.
[kdfgowz] (score 8, diepte 0) Been wanting these for years, came close to pulling the trigger but always wanted to find a wide last
[kdebdnp] (score 7, diepte 3 OP) With all due respect, I just had the grandkids, ages 2,3 and 4 stay here for a week. I'm too tired to go down another meaningless rabbit hole
[kde7x0s] (score 6, diepte 1 OP) Would you consider a car BIFL if you have to replace the tires?
[kdefqja] (score 6, diepte 1) The uppers are more or less BIFL it’s leather. But yeah the soles and everything are definitely not. But the fact that they can be resoled for far less than replacing the entire boot is what draws people to Goodyear welted shoes. Perhaps not BIFL but it’s as close as any footwear is going to get. The people with the “BIFL socks” are the delusional ones
[kdf2mg9] (score 6, diepte 1) To be clear, it’s not maintenance, it’s a repair. You shouldn’t resole your boots “regularly” in the same way you change the oil on your car. You only resole when necessary. Each pair of boots has a finite number of resoles before it just falls apart. Don’t waste resoles on minor wear.
[kdgqlan] (score 6, diepte 1 OP) I think there are way better choices for hiking. For me, as a builder, they're perfect. The wedge sole  provides great cushion during the workday. I think for hiking you'd find these are too heavy and the sole wouldn't last very long scrambling over rocks and scree
[kdfgs3b] (score 5, diepte 5) I really can’t argue with such an adamantly neurotic stance.

Anyways, you are on a sub dedicated to buying things for life, while advocating a throwaway lifestyle.

Minor wear and tear is not going to cause your joints to suddenly fall apart. There’s just so much wrong with this argument.
[kdfh9w7] (score 5, diepte 1) They have wide online. They $300 a pair.
[kdh5ats] (score 5, diepte 3 OP) No, they're not great on snow and ice. The wedges are ideal for a limited range of situations - working on a hard floor and not tracking shit indoors with deep lugs. For anything snowy/icy you'll find better choices.
[kdf4rfu] (score 4, diepte 3) At the first sign of lopsided wear? How often do you go through shoes? I agree it’s important to resole before the wear to the sole causes damage to the midsole or any other important bits that shouldn’t be replaced during a midsole, but it’s a huge waste to just replace your shoe or sole because it has minor uneven wear.

Uneven wear is totally normal. A normal gait rolls from the outside of the heel to the inside of the ball, leading these parts to wear out first. You don’t need to replace them as soon as those parts start wearing out, only once it starts causing you problems or gets too close to the permanent parts of the shoe.
[kdfi9lv] (score 4, diepte 2) Yea I know, but been hoping to try them on somewhere
[kdi65rk] (score 3, diepte 3 OP) I've been wearing these for 7 years, but the first few months were uncomfortable.
[kdh0qsb] (score 3, diepte 1 OP) Modern Shoe Shop in Dixon, IL!
[kdh357w] (score 3, diepte 1 OP) Valid point - I can spec a variety of soles, lugged soles, harder rubber, etc. I always go with the stock wedge sole and the rubber is soft. I spend a lot of time working on a concrete shop floor and this material doesn't transfer the shock to the body. The difference in back/knee/foot discomfort between these and say a harder-wearing Vibram sole is like night and day. So, for a work boot, the cost of more frequent resoles is a worthwhile tradeoff for comfort.
[kdh4bo7] (score 3, diepte 2) I see! Thanks for the info, I've been thinking about getting these boots for a while. If you're wearing them all day every day I think that speed of wear is to be expected. Looks like you're in IL - are the wedges decent on snowy/icy days?
[kde9ynj] (score 2, diepte 2) Most people just buy new shoes, it’s pretty rare to see a shop which repairs soles to a very high standard
[kdepqq2] (score 2, diepte 3) Uh idk anywhere it costs $300+ for a resole lol idk where you pulled that number except out of your ass.  it’s normally in the neighborhood of $80-100 and your soles are good as new. It’s way more cost effective to resole when they wear out than to buy new ones. People like the uppers because they mold to their feet like a glove. New uppers mean you have to completely redo the break in process and spend more money. For the same boot.
[kdfarvu] (score 2, diepte 6) Huh?  I didn’t say a single resole is more than a new shoe.  I said GYW generally is often not a price savings.
[kdi4w6e] (score 2, diepte 2) How long have you been wearing them ? I have 875 still not broken in. I can't wear them for a long time.
[kdj8x7e] (score 2, diepte 2) I have 5 pairs of red wings. My gf hates them all but now way I'm getting rid of them. 

They feel amazing on my feet, but they do take lot to be worn in.
[kdf05u0] (score 2, diepte 0) I have these exact ones and 100% agree comfortable and have resoled mine once. The only problem is that they're heavy as hell. I guess part of that could be what makes them last, but I'm trying out Blundstone Chelsea boots instead for a lighter everyday shoe.
[kdf5pmt] (score 2, diepte 1) I love my blundstones. I haven’t been kind to them but they still look great after 3 years. Lightweight and comfortable.
[kdgpbg5] (score 2, diepte 1 OP) Yes, they are heavy.
[kdfabij] (score 2, diepte 0) can you hike on these? they look comfy af
[kdfd8vg] (score 2, diepte 0) Next, invest in some shoe trees so the toes don't curl like that.
[kdfvln3] (score 2, diepte 1) +++ this hard. I bought some pine ones for my Thursdays, their form has kept and it helps with any smells.
[kdgp3qm] (score 2, diepte 1 OP) These are 11 2E, I have a very wide foot. There was some discomfort for the first few months as my feet imposed their will on the thick leather. Now, it's like they were custom made for me.
[kdgshln] (score 2, diepte 2) Good to know, maybe I'll pick some up when I'm back in the US next year
[kdh0bm3] (score 2, diepte 0) Who is your cobbler and where are they located?   I'm sure they'd appreciate a shout out
[kdhdlr7] (score 2, diepte 1) Use matters.   Some people use their things far more than others.  People buy running shoes and they last for 10 years.  I buy them and they last for 6 months because I actually run in them.    Use something more and it will wear down faster.   People tend to assume that the way they use something everyone does but there can be a vast difference in use of a thing and that can accelerate wear.
[kdi5zzy] (score 2, diepte 2) Agreed. Any workboot you give me isn’t lasting more than a year guaranteed. My work environment is absolutely destructive to boots.
[kdi6yhg] (score 2, diepte 1 OP) You can ship to these folks, but that will probably add another 30-40$ to an already expensive procedure
[kdea1yr] (score 1, diepte 3 OP) Precisely.
[kdf4p4z] (score 1, diepte 5) Now you are taking in circles. First it cost just as much as a brand new boot if not more.  Now it’s 50% of the cost of a lower quality non GYW shoe… no price indicated despite there being many many price points. just you saying what felt nice in your head. Like I said before you are talking out of your ass. But enjoy your lower quality non GYW shoes. Do you
[kdfc6vp] (score 1, diepte 7) Uh, where you said financially, it’s just as much if not more to get a Goodyear welt shoe resoled, and then backtracked and said a resole is 50% of the cost of a new Goodyear welt shoe. All your responses are very poorly worded. If you think you didn't just say a resole costs more than a new shoe, you are either trolling or lacking English skills, read your comments again. And you are giving objectively wrong information here. I'm not being defensive for calling you out, lol.
[kdfdrxg] (score 1, diepte 8) Meh, not my fault you’re struggling with reading.  Nothing I’ve said is wrong, and nothing you’ve said suggests that.  

In any event, the math is Fairly basic. If a GYW shoe costs 375, and the resole costs $100 every 3 years, then your 9 year cost is 375 + 300 in resoling costs (assuming you don’t need more extensive work, which you may).  Let’s call it $700. 

A non-GYW shoe costs $200, plus 600 for 3 more new shoes.  $800.  

In other words, you’re breaking even at about year 9 (or whatever length of time 3 resoles).
[kdfg5iu] (score 1, diepte 9) Your numbers are definitely off but I really don’t care enough to continue going back and forth with you about this. so again. Enjoy your lower quality shoes. Do you
[kdhi3ms] (score 1, diepte 6) You can’t argue with it but you will insult me personally? Very mature. 
Yes, I know what the sub is for and footwear has no place here. Keeping good uppers and railing boots is fine, redwings aren’t as good as they were but usually the uppers will last a decade of light duty work.
If you are in heavy industry and wearing work boots every day you are not keeping a pair of boots for more than a year. That is a reality.
It is your prerogative to keep your footwear as long as you like and I hope you have no adverse consequences.
[kdh9w1p] (score 1, diepte 2) i used to wear bluns back in the day.  they are no where near as comfy or durable as redbacks.  but the redbacks cut a slightly larger profile...
[kdh1f8u] (score 1, diepte 0) Not shit talking your boots, but they've essentially worn out after less than two years each time? Isn't that a very short life when it comes to boots, especially ~$350 dollar boots?
[kdi6cqq] (score 1, diepte 0) Sadly no cobbler anywhere near me under a 4-6 hour drive.
[kdi9i8a] (score 1, diepte 2) Yea it becomes cost prohibitive quickly if you’re not careful.
[kdf3kut] (score -1, diepte 4) Yes but gyw shoes are more expensive, and the resoling is about 50% the price of a new, non gyw shoe.  So in the long run it can be cheaper, but it takes about 3-4 cheaper shoe lifetimes to break even.  At least that’s my experience.
[kdh16gs] (score -1, diepte 10) 😂
[kdexc06] (score -2, diepte 0) 💯 resole your boots regularly!
[kdf5hw7] (score -2, diepte 4) No, uneven wear on your soles is not normal. Once you start either pronating or supinating or whatever quirk is in your stride it will get worse as your soles wear unevenly that’s why good runners throw away their shoes every 500 miles religiously. Same thing goes for work boots if you want your hips, knees, and ankles to continue to work.
Personally, I choose to throw the whole boot away at least every year but I work with some hazardous substances.  When I did work with less nasty stuff I just got my boots resoled every year. This drives me nuts every time I see it in the sub, (active) footwear has absolutely no business here because it should be the most disposable thing that you own.
[kdeaib2] (score -3, diepte 2) Eh, imo it depends on the ratio and regularity of replacement.  The portion of a shoe that needs fairly regular replacement is far far larger than tires on a car.
[kdeir9k] (score -4, diepte 2) Yeah…with gyw it’s a double edged sword.  You obviously are using less material so that’s good for the environment, and if you like the uppers that’s great too, but financially it often is just as much or more.
[kdf2rtz] (score -5, diepte 2) Yes, you absolutely should as soon as you see any lopsided wear. Just like you should throw away shoes at the first sign of lopsided wear.
[kdebkm1] (score -8, diepte 4) You were the one who commented, lol.  I said my piece.
[kde7i2x] (score -14, diepte 0) This is great and all but to be clear, I don’t consider footwear bifl.  Perhaps the uppers are bifl, and that’s great.  But let’s all be clear that the shit that goes between your feet and the ground is very much not bifl.

