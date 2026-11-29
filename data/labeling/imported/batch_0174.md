# Label-batch batch_0174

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
Schrijf het resultaat naar `batch_0174.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1mi7r7i, 1bc60ih, i7b1cc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1mi7r7i ===
SUBREDDIT: r/belgium
DATUM: 2025-08-05  SCORE: 106  REACTIES: 154
TITEL: Mobile Vikings is ferm met mijn voeten aan het rammelen.
POST (source_id=post):
Een oud huis gekocht dat we aan het renoveren zijn. De oude telefoonlijn is te beschadigd en we willen een simpele aansluiting voor vast internet. Niks fancy, geen telefonie, geen digitale tv. Gewoon internet.

Meer dan 2 maanden geleden aangesloten bij Mobile vikings en het is nu de 4de keer dat ik hier zit te wachten op een monteur die maar niet opdaagt.

Eerst kwam iemand voor het "bakske" maar die zei na het doormeten dat de kabel verderop ondergronds beschadigd was en dat de lasploeg zou moeten komen. 

Onmiddelijk een afspraak gemaakt. Verlofdag ingezet. 
Gewacht van 8u tot 19u. Niemand gezien of gehoord 
Klantendienst verontschuldigt zich en maakt een 2de afspraak 2 weken later. Alweer verlofdag ingezet. 

Gewacht van 8u tot 19u. Niemand gezien of gehoord. Klantendienst verontschuldigt zich en maakt een 3de afspraak dat weekend nog.

Gewacht van 8u tot 19u. Niemand gezien of gehoord. Klantendienst verontschuldigt zich en maakt een 4de afspraak. 

Vandaag. . . 10u58 telefoon "hallo met de monteur, ik ben er binnen een half uur"
Half uur later, niemand.
Ik denk misschien heeft hij voor het gemak zijn middagpauze genomen. 12u31 bel ik naar de helpdesk. Excuses en verontschuldigingen maar geen uitleg of concrete info.
Een uur later bel ik nog eens. Alweer wel verontschuldigingen maar geen zinnige uitleg. Ik zeg als ik binnen een uur niks gehoord heb zeg ik het contract op.

Wat voor circus is dat daar?
Ik snap wel dat je krijgt waarvoor je betaald. Maar eerlijk nu? Is dat echt waar naar geld?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n71l18f] (score 143, diepte 0) Plot twist: de lasploeg van mobile vikings bestaat niet, das eigenlijk die van proximus. 

Dus eigenlijk zit ge met diezelfde klungels van proximus
[n71mczy] (score 112, diepte 0) Ik was zelf business klant bij Mobile Vikings, 10 jaar lang ofzo. Ik was een paar dagen in Zwitserland, geen bereik, geen telefonienetwerk, ook in de VS was het altijd moeilijk. Hen gecontacteerd voor een eventuele vergoeding of gratis maand of twee voor het ongemak. Ze hebben me gezegd komt in orde en me een paar sokken opgestuurd met de boodschap 'that socks'. Nooit meer!
[n71zb4i] (score 61, diepte 1) >Ze hebben me gezegd komt in orde en me een paar sokken opgestuurd met de boodschap 'that socks'.

Hahaha wtf, das wel durven. Ik had ze onmiddellijk terug gestuurd met een paar bakstenen bij.
[n71lsl5] (score 54, diepte 1) Plus die geven wss voorrang aan Proximus klanten. Bij mobile vikings ben je meestal "tweederangs burger" qua infrastructuur
[n71o6dj] (score 34, diepte 0) Toen ik een huis gekocht heb, heb ik Proximus genomen voor 3 maanden. Installatie was gratis en 3 maanden gratis. Technieker heeft hier binnen redelijk wat werk gehad, vorige eigenaren hebben blijkbaar Telenet gehad. Heeft me den avond erna nog eens opnieuw gebeld om te vragen of alles nog prima werkt.

Na 3 maanden gewisseld naar edpnet, geloof dat ik 1 dag heb moeten betalen bij Proximus. Edpnet kunt ge dan zelf opzetten, proximus moet ge gewoon al uw gerief in een doos stoppen die ze u toesturen en naar bpost brengen.

10/10 would recommend.
[n71vw41] (score 25, diepte 3) Ja dat is zo, klantenservice van die subproviders is ondermaats. Ik raad altijd aan om eerst een maandje 1 van de 2 grote providers te nemen, zorgen dat alles goed is aangesloten en dan over te stappen naar hun goedkopere merken.

Zo heb je de service eerst en dan het goedkoper tarief. Is wel wat meer betalen in het begin en veel meer moeite maarja... zo slecht staat het er spijtig genoeg eenmaal voor bij de Belgische telecom markt. Duopolie die zorgt voor te hoge prijzen, slechte service en achteruitgang.
[n71vlqo] (score 21, diepte 1) Wel een goeie technieker die effectief opvolging verzekert, best zeldzaam
[n71med3] (score 17, diepte 2 OP) Ja ok. Tot op een bepaald punt vind ik dat ook best acceptabel. Maar dit zoals ze me nu bezeiken is me toch echt te gortig.
[n72hc8l] (score 16, diepte 2) Je betaalt voor een dienst en die dienst werkt niet. Dan lijkt het me normaal dat je eens -bijzonder vriendelijk- vraagt of ze daar iets aan kunnen doen voor je je geld ergens anders naartoe neemt. 
Fijne dag verder!
[n729l5c] (score 14, diepte 1) Ze sluiten altijd uw internet af in een niet EU land om je te beschermen tegen hoge kosten. Mijn schoonvader zijn provider doet dat niet en na een uurtje had hij al een factuur van 60 euro aan zijn been. 

Ze sturen je zelf een SMS om te zeggen dat ze je internet afzetten. 
Op hun site is een lijst van alle niet EU landen waar je wel internet hebt. 

De fout ligt echt wel volledig bij jou hoor.
[n72g9gn] (score 14, diepte 2) Ik denk dat je hier wat dingen verwart - als businessklant gebruik ik wel degelijk mobiele data want die heb ik nodig. 


Ik had het hierboven over normaal telefonienetwerk. Dat heb ik nog nooit gehoord dat dat afgesloten zou zijn in het buitenland.
[n71jfej] (score 13, diepte 0) Ik ben op de moment aan het wachten op de technieker van EDPnet.
[n71nqo6] (score 13, diepte 1) Heb al 10j edpnet , nog niemand gezien en werkt wel al 10j feilloos
[n71w3df] (score 13, diepte 0 OP) Dispatch van Proximus net aan de lijn gehad. . . 

"Meneer, het is geannulleerd vanuit mobile vikings zelf. De reden daarvoor kan ik niet zien"

Dat was het dus. Ik heb me lang genoeg belachelijk gemaakt. Ik denk dat ik me gewoon bij proximus inschrijf voor de aansluiting en dan kijk ik wel verder.
[n71odp0] (score 12, diepte 2) Voila se, technieker is er. Hopelijk sebiet internet in het nieuwe huis.
[n72kzh3] (score 12, diepte 2) Hoe entitled zijn mensen dat ze de dienst verwachten waar ze.voor betalen...
[n71k91t] (score 9, diepte 2) 't Is allemaal een pot nat. Ze werken allemaal met aannemers en onderaannemers. Maar na zo met uw voeten te hebben laten spelen is het beste dat je kunt doen uw geld aan een andere leverancier geven en aan Mobile Vikings laten weten waarom je dat doet. Hopelijk verbetert hun service dan in de toekomst voor je locatie.
[n72wu1g] (score 9, diepte 1) Hier van Proximus fiber naar edpnet gegaan. Zaterdagmiddag (!) online besteld, nog geen uur later kreeg ik al een bericht “uw nieuwe verbinding is actief op poort 2”. Crazy!
[n71ivnf] (score 8, diepte 0) ik zou eerlijk gezegd zelf geen moeite doen om een oude tlefoonlijn te laten lassen.
[n71m1m8] (score 8, diepte 2) Je zou ook Proximus klant kunnen worden en nadat de fiber installatie werkt dan via easy switch overschakelen naar mobile Vikings
[n723l14] (score 8, diepte 1) Alsof ze bij Proximus zouden toegeven als de fout/problemen aan hun lag! :-P
[n71jn0i] (score 7, diepte 0) Tijd om een contract bij een andere provider af te sluiten
[n71rpmp] (score 7, diepte 1) > Ze zijn al lang geen klein bedrijf meer en zelfs volledig overkocht door een grotere

Yep. Proximus.
[n72c0vu] (score 7, diepte 0) Wees er u bewust van dat je recht hebt op compensatie als de monteur niet komt opdagen.
[n71p25c] (score 6, diepte 0) De honeymoon periode die Vlaanderen met MV heeft is gelijk al een tijdje voorbij. Ze zijn al lang geen klein bedrijf meer en zelfs volledig overkocht door een grotere (correct me if I'm wrong).

Er is gewoon geen excuus meer voor hun minderwarige dienstverlening, bereik (4g werkt lang niet overal) en data in het buitenland. Ik begrijp dat ze zelf niet in staan voor de infrastructuur maar dat mag geen excuus zijn. Je betaald dus je hebt recht op de omschreven diensten.

De grotere spelers zijn minder sexy, maar ze krijgen de job wel voor elkaar.
[n72gip9] (score 5, diepte 2) Penis confetti! Haha
[n73uuis] (score 5, diepte 1) Kan Edpnet alleen maar aanraden. Eén van de enige echt Belgische bedrijven en echt komen tenminste niet af met onzin. Ik werk van thuis en stream en game en heb m’n abbo zelfs verlaagd naar 150/50 fiber want meer heeft een gemiddeld gezin echt niet nodig, laat u niet vangen door die 1000Mbps snelheden. + geen router van de provider meer noodzakelijk, I love it.
[n72dw9k] (score 5, diepte 1) hoest sluit u aan bij edpnet hoest
[n71kn2w] (score 4, diepte 2) Geen coax, alleen fiber
[n71qpyu] (score 4, diepte 3) Nieuw huis, nieuwe kabel, in een correcte wachtbuis, gelabeld.    Dan een huis van de jaren stilletjes waar "een soort kabel", ergens... los in de grond zit, in staat van ontbinding.       Ooit is het bij een oud huis beter om tijdelijk klant te worden bij proximus zelf
[n72i604] (score 4, diepte 1) Wij waren na ons verhuis direct bij Edpnet gegaan. Deze hebben alles kosteloos geregeld via een Proximus technieker. Deze heeft zelfs de modem (die je wel zelf dient aan te kopen, eventueel via Edpnet) voor ons aangesloten. Niet dat dat veel werk is
[n721mq8] (score 4, diepte 0) Kzou erniet mee inzee gaan.
[n72hi28] (score 4, diepte 2) He chose the cheapest service, but its supposed to be still a service, no?
[n71u73z] (score 3, diepte 4) Ik dacht dat ze in de grond moeten werken, die kabels hangen meestal niet in de boom. Zie je, als de klant het verkeerde bevel geeft, hoe moeten die lasploegen dat dan weten?

:)
[n71jazn] (score 3, diepte 1) dit, coax of fiber
[n7465ko] (score 3, diepte 4) Goh voor 31 euro pm is EDPnet voldoende voor mij. Ik had vroeger Telenet maar bij de 3de prijsverhoging had ik het wel gehad.
[n71jxh0] (score 3, diepte 1 OP) Hebt ge een betrouwbare om me aan te raden? Want ik heb het gevoel dat het allemaal van't zelfde is.
[n727zhs] (score 3, diepte 4) Zou ik ook aanraden, stuur naar Mobiele vikings dat je 'boos bent en naar de concurrent stapt'.
Bel Proximus en sluit je aan bij hen.
Met wat chance hebben die een Interessante promotie, stap na de promotie over naar Mibile Vikings
(Let wel als je een gsm/tv/... toestel koopt hang je enkele jaren vast)
(Let wel, er zal opnieuw een techieker moeten langskomen voor de overstap)
[n71zoxp] (score 3, diepte 2) Kan allemaal wel zijn, maar dat is aan mobile vikings om op te lossen. Daar moeten de klanten niet de dupe van worden.
[n7276tg] (score 3, diepte 3) Mobile Vikings IS Proximus, dat is een dochter bedrijf dat praktisch alleen op papier, en in support verschild.
Hardware, installateurs* en aansluitingen zijn volledig door Proximus (*of onderaanemers in dienst van Proximus).
Je kan alleen geen contact nemen met Proximus support.
[n71mgha] (score 3, diepte 1) Ik zit zelf bij telenet en eigenlijk nooit problemen gehad.  
Ja ze zijn duur maar bij Proximus of al die hun netwerk gebruiken is de snelheid steeds ondermaats.  
Ook eens bij Base geprobeerd maar om 1 of andere reden was het internet toen super onstabiel.
[n71nrmy] (score 3, diepte 1 OP) Da's een slag in uw gezicht!
[n72i07o] (score 3, diepte 4) Exactly my point. :) dus sindsdien ver weg gebleven van hen
[n71n0lg] (score 3, diepte 0) Best eerst een contract met proximus nemen.  Dan ga je voorrang krijgen.  Wanneer he lijn in orde is kan je dan wissellen naar een goedkopere provider die op het proximusnetwerk zit....

Proximusklanten zullen altijd eerst geholpen worden...
[n71px22] (score 3, diepte 0) Met mobile vikings geen enkel porbleem gehad, zelfde situatie. Ik wist wel al op voorhand dat de kabel beschadigd zat onder de grond.

Onderaanneming die de werken kotm uitvoeren werkt voor proximus en kwam toe op teensletsen mee witte kousen en had 2 handlangers bij om de put te graven, maar werken waren op een uur gedaan.

Lijkt misschien een domme vraag maar heb je je adres correct doorgegeven?
[n71qmpt] (score 3, diepte 0) Beste oplossing. Aansluiting regelen via Proximus. Na een maand opzeggen en daarna via MV doorgaan.
[n726ztv] (score 3, diepte 1 OP) Als ik de goedkoopste dienstverlening kreeg zou ik nog hebben gekregen waar ik voor betaalde. 
Maar u gaat me toch wat kort door de bocht.

Heeft u gelezen dat ik al 2 maanden wacht op een aansluiting?
Heeft u gelezen dat vandaag de 4de dag is dat ik een afspraak had vastgelegd?
Heeft u gelezen dat men me had laten weten dat men binnen 30 minuten bij mij zou zijn en dat ik nu 6 uur later nog steeds niemand heb gezien?

Ik klaag niet over de minimale dienstverlening maar uit mijn frustratie over de afwezigheid van daarvan.
[n72j83o] (score 3, diepte 3 OP) Exactly my point.

Thank you.
[n71jqbc] (score 2, diepte 3 OP) Als ze überhaupt nog komen. Ze hebben nog 30 minuten om iets te laten weten. Anders kunnen ze de boom in.
[n71nl74] (score 2, diepte 3) True. Moest je de keuze hebben. In onze straat ligt de kabel klaar (die hebben ze een paar maand geleden gestoken).
Daarvoor hebben ze 3 keer het voetpad moeten openbreken want elke keer was er een ander probleem.

Nu wachten op de verdere afwerking."Nog geen termijn"...
[n71sbf4] (score 2, diepte 3) Wel 10Gbit up/down verbindinkje he, niet dat geneuzel in de marge met iets langzamers
[n71m1me] (score 2, diepte 3 OP) Maasmechelen. Da's zowieso al de rand van de marge. Mijn gsm abonnement heb ik bij orange en de ontvangst hier is ook van den hond. Ik zit vaker op 5G van KPN NL dan dat ik fatsoenlijke 4G van Orange heb. En proximus is ook gene vette.
[n71uzap] (score 2, diepte 4) Meh hou op enzo 🤣. Succes met mobile Vikings, hoop dat het toch nog lukt.
[n71x6a9] (score 2, diepte 3) Dat was ik dus ook van plan :) maar fiber ligt er nog niet. Heb wel een wachtbuis liggen.
[n77aa7n] (score 2, diepte 7) Je kan dat normaal zelf ook gewoon doen. Voor mijn edpnet aansluiting heb ik helemaal geen technieker over de vloer gehad, ze hebben gewoon de modem per post opgestuurd.

Nu ja het is niet iedereen weggelegd om een configuratie-pagina open te doen en instructies te volgen I guess.
[n72jgc3] (score 2, diepte 5) Mobile vikings, base, scarlet...
[n73muwg] (score 2, diepte 3) But the thing is, Mobile Vikings knows they are treated as second rank, just like EDPnet knew and acknowledged back then, but there's shit all they can do about it. When they tried to push back, they were lowered on the list of priorities. That is why monopolies are bad for customers. Same situation with Orange on Telenet's owned cable.
[n724f2i] (score 2, diepte 2) He tis vooral dit, mobile vikings huurt alle infrastructuur van Proximus en die geven natuurlijk voorang aan hun eigen klanten.
[n71l25r] (score 2, diepte 0) Hoe en een paar dagen geleden in die Telenet thread was MV nochtans de allerbeste!? Hoe kan dat nu
[n720ku1] (score 2, diepte 1 OP) Ge bedoelt starlink denk ik.

Als dat bedrijf en zijn ceo niet zo problematisch was dan zou ik het nog overwegen. Maar ik probeer (of het nu realistisch is of niet) wat minder afhankelijk te blijven van dat soort figuren.
[n72a1lq] (score 2, diepte 6) Dat was het tot 2018, het is toen verkocht geweest aan een sjeik. Relatief recent kapitaalsverhoging en toen stapte ook het Waals gewest erin als aandeelhouder, sindsdien is nog 50,4 procent in handen van die sjeik en zijn familie.

Als je het zo bekijkt, is het inderdaad een familiebedrijf, met aan de andere kant vadertje staat…
[n71m8kj] (score 2, diepte 0) I been through exactly the same pain and moved to Proximus they also had to make two visits but at least fixed the connection in 2 weeks.
[n71w2uj] (score 2, diepte 1) MV is van Proximus
[n72ksez] (score 2, diepte 4) Dan heb ik gewoon chance gehad tot nu toe! In mijn hoofd, waren ze nog altijd de goede oude kleine MV van vroeger die het opnam tegen de 'groten' uit de telecom. Ge gaat zien, 't is gejinxt hé nu. Ik kom straks thuis van het werk en geen internet meer, helpdesk onbereikbaar, website toont errors en vanaf nu alleen nog miserie. Voel het al aan mijne kleine teen. Miljaar!
[n72h78j] (score 2, diepte 3) Ah nee, normaal telefonienetwerk blijft normaal altijd werken. Als ze dat afgesloten hebben dan mag je gerust van je kloten maken
[n7euo10] (score 2, diepte 4) Goeie vraag! Dat is wel een zoektocht geweest. Eerst bij Telenet tot dat die mij zelf zeiden dat ze wel heel duur waren. Uiteindelijk bij Hey! Beland omdat ik zo veel data verbruik. Eigenlijk heel tevreden van al hun netwerk, alleen het netwerk in de VS is wat kwakkel af en toe. Maar vele erger bij Mobile Vikings. 


Enkel in het begin wat problemen gehad met facturatie etc en klantenservice is erbarmelijk. Maar die hebben me dan wel drie gratis maanden gegeven als verontschuldiging. 


Dus weken en wegen helaas. Teen is nie hoe en tander ook nie, ma je moe kiezn!
[n7egggv] (score 2, diepte 1) Holy shit da's de eerste keer da ik zo hard gelachen heb door een online bericht te lezen. Lmfao
[n78usih] (score 2, diepte 4) Als mijn pc opstaat kan dat ook via Steam... 

Maar wat heeft dat er mee te maken als ik NU een game koop en dat zo snel mogelijk wil spelen?

Nog steeds traag en wachten.
[n71w60s] (score 2, diepte 1) Tadaam is heel duur geworden
[n727tzs] (score 2, diepte 1 OP) Maasmechelen. De overburen hebben de Maasdijk in de achtertuin en over 't water zitten 'Ollanders.
[n72451t] (score 2, diepte 2 OP) Uiteraard. Het is uiteindelijk niemand zijn schuld. "Overmacht"  Maar ja, die callcenter mensen die zitten ook vast internet hun op voorhand afgebakende scenario's hé. Ik kan wel zeggen dat ik er niet mee opgezet ben en uitermate misnoegd. Maar ik ga die mensen ook niet afblaffen of uitkafferen.
[n72k5mg] (score 2, diepte 3) Alle respect voor de mensen in zo'n callcenter, wat een kut job.  
Ik ben zeker dat ik na een halfuur schreeuwend, razend, huilend en toch ook opgelucht weg ren.
[n732wn6] (score 2, diepte 0) Ik heb een totaal tegenovergestelde ervaring met Mobile Vikings. Plots geen internet meer, ik bel de klantendienst, binnen 5 a 10 min iemand aan de lijn die perfect Nederlands sprak, die kon van op afstand vaststellen dat er inderdaad een probleem was en dat er een technieker moet langskomen. Ze vroeg wanneer voor mij paste, en er was zelf mogelijkheid nog dezelfde voormiddag. Nog geen uurtje later stond er een technieker aan mijn deur (in een Proximus camionette) die de modem verving en een kwartiertje later was alles in orde, ik kon het niet geloven. Ik dacht dat bij de KBC klantendienst alles op rolletjes loopt maar dit was echt next level. Misschien regionale problemen afhankelijk van welke technieker er actief is daar?
[n74430m] (score 2, diepte 1 OP) Ik heb mijn abonnement opgezegd. Maar ik hou het in het achterhoofd voor de toekomst.
(89 reacties met lagere score weggelaten)

=== THREAD 1bc60ih ===
SUBREDDIT: r/belgium
DATUM: 2024-03-11  SCORE: 34  REACTIES: 143
TITEL: "Nieuwe peiling zet De Wever opnieuw met twee voeten in de campagne"
POST (source_id=post):
[https://www.gva.be/cnt/dmf20240310\_95258131](https://www.gva.be/cnt/dmf20240310_95258131)

https://preview.redd.it/torcey9m4qnc1.png?width=755&format=png&auto=webp&s=4746d8f207ae38f7f9310d24935744d88e09eaf0

Andere bronnen: 

[https://p-magazine.com/nl/articles/nieuwe-peiling-is-alweer-dramatisch-voor-open-vld-en-groen](https://p-magazine.com/nl/articles/nieuwe-peiling-is-alweer-dramatisch-voor-open-vld-en-groen)

[https://businessam.be/roetsjbaan-van-peilingen-om-horendol-van-te-worden-nieuwe-steekproef-zet-n-va-nu-weer-op-227-procent-en-weer-meerderheid-met-vlaams-belang/](https://businessam.be/roetsjbaan-van-peilingen-om-horendol-van-te-worden-nieuwe-steekproef-zet-n-va-nu-weer-op-227-procent-en-weer-meerderheid-met-vlaams-belang/)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kudtqgc] (score 91, diepte 0) Ik snap VB stemmers echt niet, totaal niet. Die partij doet mij absoluut niets, behalve walging opwekken, ongeacht alle gordijntjes die ze ophangen om zich netter voor te doen.
[kueeryo] (score 55, diepte 2) Veel mensen zijn ook oprecht racistisch
[kued1v2] (score 54, diepte 1) Ons migratie en integratie faalt, en jij kan niet begrijpen dat mensen kiezen voor een partij die pretendeert om dat allemaal simpel op te kunnen lossen?
[kueg0sr] (score 49, diepte 0) Een peiling bij de leden van het Vlaams “Neutraal” ziekenfonds in januari

![gif](giphy|1r91ZwKcE2J7WhUqrh)
[kueu3bh] (score 42, diepte 3) >Denk jij dat ze een oplossing gaan bieden voor immigratie?

Neen, vandaar dat ik het woord 'pretenderen' gebruik.
[kue6izd] (score 40, diepte 1) Jongeren die de geschiedenis van Vlaams Blok niet kennen en door hun gebrek aan kritisch denkvermogen extra vatbaar zijn voor populisme. VB is enorm actief op sociale media en weet perfect hoe ze jongeren moeten bereiken.
[kuekd8w] (score 34, diepte 0) "Terug met twee voeten in de campagne" omdat hij een halve foutenmarge meer heeft dan in de vorige poll, allow me to lmao.
[kuehp8j] (score 23, diepte 2) Denk jij dat ze een oplossing gaan bieden voor immigratie? Het is niet omdat ze er het luidst over roepen dat ze het ook gaan oplossen. 

En dan spreken we nog niet over alles dat ze kapot gaan maken. Klimaatverandering? Negeren of erger. Economie? Graaipolitiek nog een beetje verstevigen. 

Ze gebruiken de methodes van Trump om populariteit te winnen, en ze gaan proberen hetzelfde te doen als ze aan de macht komen. 

Nee, VB is geen oplossing voor migratie.
[kuevqn1] (score 22, diepte 1 OP) Niet bij de leden, maar in opdracht van. 

Peiling zelf was door iVOX, een marktonderzoeksbureau uit Leuven.
[kue340d] (score 21, diepte 1) Bron?

“Het Vlaams & Neutraal Ziekenfonds is totaal ongebonden van eender welke vakorganisatie, politieke zuil of zorgverstrekker. Wij respecteren de mening van al onze leden en zijn pluralistisch ingesteld. Wist je trouwens dat wij onder onze leden 131 verschillende nationaliteiten tellen?
Ons ziekenfonds heeft ook geen enkele band met politieke partijen, investeert niet in sectoren die tot het domein van de zorgverstrekkers behoren (bv. ziekenhuizen, apothekers,…) en garandeert zowel de vrijheid van de patiënt als van de zorgverstrekker. Wij hechten veel belang aan de centrale rol van de huisarts en promoten bijgevolg de trapsgewijze geneeskunde (of echelonnering) en het globaal medisch dossier.”

https://www.vnz.be/over-ons/missie/4203-2/
[kudsmxb] (score 17, diepte 1) Uw username liegt er niet om
[kue7k8i] (score 17, diepte 3) De verrechtsing was na de migratiecrisis van 2015 onvermijdelijk. Merkel had toen maar de Europese buitengrens moeten dichttimmeren om dit nu te vermijden.
[kudst4x] (score 15, diepte 0) Als iemand zich zou afvragen waarom het Vlaams ‘Neutraal’ Ziekenfonds een peiling bestelt: het VNZ is verbonden met het Vlaams Belang
[kudnsh0] (score 14, diepte 0 OP) TLDR:

* Meeste partijen zitten dicht bij resultaat van [recente VRT peiling](https://www.vrt.be/vrtnws/nl/2024/02/28/peiling-de-stemming-vlaams-belang-afgetekend-grootste-partij-v/), behalve NVA dat serieus hoger zit.
* VLD blijft verliezen.
* Vlaams Parlement is dit door D'Hondt een meerderheid voor je weet wel wie.
[kudwbal] (score 14, diepte 1) Voor elke reactie is er een tegenreactie. Als een maatschappij socialer en inclusiever wordt, zal er een tegenstroom komen die het a-socialer en exclusiever wilt.

En daar komt nog bij dat mensen simpele antwoorden verwachten op complexe problemen, da's dus voer voor demagogen aan beide kanten van die split.
[kuf5tov] (score 14, diepte 3 OP) Ziekenfondsen laten wel vaker bevragingen doen over opinies rond ziekteverzekering, armoede, etc. Handig om dan mee hun visie te ondersteunen als het goed uitkomt. Naar de verkiezingen toe is het ook handig te weten uit welke hoek de wind komt en dan hun lobbywerk voor te bereiden.

Goeie kans dat de bevraging veel meer omvatte dan kiesintenties, maar alleen dat krijgen we.
[kue7yje] (score 13, diepte 3) LOL, direct de racisme kaart trekken bij het horen van "rechts".. Typische social media comment. Alles rechts is automatisch racisme want tiktok enzo.. Leer zelfstandig en kritisch denken en kom dan terug met deftige argumenten.
[kuegyuk] (score 12, diepte 3) Do you know how stupid the average person is?

Now remember that half of them are worse
[kueewl6] (score 11, diepte 2) Als je het zo simpel zegt, ja natuurlijk, maar mensen kijken toch verder dan hun neus lang is voor een beslissing die de komende x jaar kan beïnvloeden, wie weet de rest van uw leven en de mensen om u heen, tis daar dat ik op tilt sla. Kijk gewoon eens wat voor een vadsige mannen dat allemaal zijn, wat voor een rotverhalen er daar om de haverklap uitkomen, de mensen met wie die associëren,... En ja, andere partijen hebben ook hun problemen, maar er zijn er maar weinig die ZO gevaarlijk zijn voor het algemene leven.
[kue0zvc] (score 11, diepte 1) Nee, verre van.. Dit is de reactie op het wanbeleid van Vivaldi, dat vooral een links beleid voerde. Dat heeft een dikke vieze put van 27miljard veroorzaakt.
Vandaar meer een verschuiving naar rechts.
[kuf2f1u] (score 11, diepte 1) Weer een knap staaltje van het algemeen niveau van deze sub. Begrijpend lezen is normaal toch iets dat in het 4e leerjaar al wordt gegeven?
[kuezj10] (score 8, diepte 2) Finacially sane while they keep the airport in Deurne open which costs us millions per year. Oh, and Van Overtveldt managed to create a budget deficit when the economy was doiçng great and let's not forget this little thing:

[https://www.gva.be/cnt/dmf20230703\_94499064](https://www.gva.be/cnt/dmf20230703_94499064)
[kuee5j5] (score 8, diepte 3) “Directeur-generaal Vanlangendonck heeft geen weet van ronselpraktijken”

Heb je ook een betrouwbare bron die effectieve banden onomstotelijk bewijst?
[kudxegs] (score 8, diepte 2) Inderdaad, simpele antwoorden op complexe problemen. Antwoorden die niet mogen, niet kunnen of ronduit illegaal zijn.

Samen met alle kak er rond, kijk maar naar hun stunten met China, ...

Als je twee keer nadenkt, dan weet je dat het VB geen antwoord is, en geen antwoord zal geven.

Als je kijkt wat iemand in Trump in 4 jaar heeft kapotgemaakt, dan is het héél jammer dat mensen zoiets hier ook een kans willen geven.
[kuejbe7] (score 8, diepte 2) Ik weet nog met zwarte zondag dat alle leerlingen in mijn (zeer grote) school (in een provinciegat) de klas verlieten om er tegen te betogen op de koer. Wat silly I know maar toont wel een andere tijdsgeest.
[kue93h7] (score 8, diepte 5) Je hebt vast wel gelijk op dat vlak… maar de enige partijen die daar iets zouden aandoen zijn ook diegene die de grenzen wagenwijd zouden opengooien. De enige die moord en brand schreeuwen over wapens naar bijvoorbeeld Riyadh of Jeruzalem zijn ook diegene die pro-migratie zijn…
[kue9932] (score 8, diepte 1) Ja bezorg die bronnen maar aub
[kudq15i] (score 7, diepte 0) It’s a question to me why so many people are voting for a party (N-VA) that’s so open about wanting to concentrate as much power and wealth for as few people as possible. Don’t those people realize they’ll be on the losing side in 99% of the times?
[kuf2hh0] (score 7, diepte 4) They have been in the Flemish government for 20 years. Their neoliberal and separatist agenda creates the insane situation where state owned companies are forced to underpeform(see  De Lijn) so private companies can take over and where federal policies have to fail because they don't want Belgium to function. They have been in federal power and it was a mess.(see Francken, De Wever and landinvest, Van overtveldt,...)
[kuhq7ro] (score 7, diepte 3) > VB is geen oplossing voor migratie

ik denk ook niet dat het merendeel van de kiezers dat ook echt verwacht.

Wat ze wel verwachten is dat de traditionele partijen A. Erkennen dat er een probleem is en B. met een oplossing komen die minder marginaal is dan die van het VB

zolang dat de traditionele partijen dit niet doen lijkt het voor veel mensen duidelijker om op VB te stemmen dan op een traditionele partij die verder aanmoddert.
[kuea9ja] (score 7, diepte 5) Point proven
[kuewjbb] (score 7, diepte 1) >waarvan merendeel hun grootouders 100% collaborateurs waren.  
  
De helft van 1 bepaald geloof onder de jeugd in Brussel polde antisemitisch en dat voor de huidige heisa.  
Gelijkaardige nummers voor homofobie in pols in gans belgie. In vergelijking tot deze groep is de gemiddelde VB stemmer socioliberaal als het op dergelijke vlakken aankomt. Laat staan de gemiddelde NVA stemmer.

Dat zou nogal wat zorg teweegbrengen als men weet dat die laatste kunnen komen of gaan in 1 verkiezingscyclus maar die eerste voorspeld word als de demografische meerderheid in de grootsteden in een aantal decennia.
[kuf2bvo] (score 7, diepte 3) Misschien is dat op een paar jaar omgeslagen maar in die specifieke pols toonde dit nog niet.  
Hell daaruit bleek dat toch zeker als het op homofobie neerkwam dit over het algemeen nog aan redelijk tempo daalde hoewel de aantallen al heel laag waren terwijl dit onder moslims niet het geval was.

Ik moet wel toegeven ik heb zelf ook meer homofobie en dergelijke machismo bullshit gemerkt van jeugd dat die statistieken lijkt tegen te gaan in recente jaren. Maar dit is acnedata en als het daar op neer komt in mijn ervaring gaat het dan zelfs vooral over jeugd die meer blootgesteld is aan allochtone invloed in de klas. Goede vrienden van mij hebben dat zelf mogen ondervinden en ik zie de toekomst in't land op deze vlakken dan ook heel depressief in.  
  
Daarbuiten komt dit volgens mij ook van reactionaire rechtse hoek inderdaad en die zal blijven groeien zolang voorbeelden van zelfsegregatie en dergelijke blijft groeien, sociaal vertrouwen blijft kelderen en naar gelang de migratie instroom blijft draaien zonder dat er op andere vlakken veel veranderd.  
Ik herken geen enkel europees land met merkbare dergelijke migratie dat hierop een antwoord heeft gevonden en dus verwacht ik dat dergelijke partijen gaan blijven groeien. Belgie is op dat vlak een heeeel slecht voorbeeld :   
De meerderheid van vrouwen met niet europese achtergrond werkt niet in brussel, de stad met een werknemers tekort en al het buitelandse nato personeel en internationale organisaties, ngo's, etc         
We leverden een onozele hoeveelheid isis strijders per capita van het matchende geloof en blijkbaar moeten we ons verwachten aan veraste scholen als er seksuele voorlichting aan te pas komt.

Daarnaast staat dat dergelijke partijen zelf naargelang hun stemmersdoelgroep. Zo haalt le pen meer stemmen onder homo mannen dan Macron desondanks haar vader en zien we voorbeelden zoals Chris Janssen en Alice Weidell.  
Maar ik gok dat dit niet rap genoeg gebeurt om negatieve invloeden tegen te gaan.
[kudxxkv] (score 6, diepte 2) Het ander is te klein om aan te bieden wsl
[kuefjtr] (score 6, diepte 2) Ze zullen het zo duidelijk niet zeggen, maar er is een connectie. Het VNZ vraagt al 30 jaar de splitsing van de sociale zekerheid en ik ken weinig voorzitters van ziekenfondsen die met goesting een interview geven aan het VB en er onomwonden over politiek praten: https://www.vlaamsbelang.org/nieuws/belgie-splitsen-moeilijker-dan-veranderen-van-ziekenfonds


Ik ben er alvast 15 jaar geleden vertrokken omdat ik die link toen al zag. Er lagen letterlijk politieke pamfletten van VB aan het onthaal.
[kuek2pe] (score 6, diepte 1) Jasper Pillen is that you?

In wetstraat insider lees je het volledige verhaal:  "Overigens is dat niet echt hoe het gelopen is: het VNZ doet wel meer marktbevragingen met iVox, en had een sociologische studie besteld over ‘hoe verzuild de ziekenfondsen nog zijn?’: een niet-onlogische vraag in een landschap dat gedomineerd wordt door de christelijke en socialistische mutualiteit, met dat VNZ als uitdager. Bij die grote bevraging gaf iVox er de gratis onderzoeksvraag bij “op welke partij zou u nu stemmen, moesten het verkiezingen zijn?”."
[kuf2ibx] (score 6, diepte 1) Bron? Trust me bro
[kudtfc5] (score 6, diepte 0) Prachtig, groen en open VLD de rode lantaarn.  Perfect gewoon.
[kuedyef] (score 6, diepte 4) Wij leerden beiden. Teach people both sides of a coin.
[kui9jqe] (score 6, diepte 5) bingo,

ik was erop aan het wachten, het gaslighten, het "jij bent het probleem"

dit is dus exact de issue die mensen hebben met de traditionele partijen.

Er is wel degelijk een integratieprobleem: er is een probleem met huisvesting, er is een probleem om goed onderwijs te bezorgen aan bepaalde wijken. Er is een probleem met doorstroming van kinderen uit kansarme gezinnen naar een normaal leven ipv criminaliteit. Er is een probleem met imams die sharia willen opleggen, er is een probleem met vrouwen die niet gerespecteerd worden door mannelijke migranten.

Er is een probleem en als je dat niet ziet moet je uit je dorp komen. 

Hiertegenover staat dat ik niet vind dat de beste oplossing "terug naar je land" of "er mag niemand meer binnen" is. Maar als ik een politieke keuze moet maken tussen zij die zeggen dat er geen probleem is en zij die tenminste erkennen dat er een probleem is, hoe belachelijk ook hun oplossing ...
[kufrkdp] (score 5, diepte 4) De 1 is racistisch, de ander wil eerlijke verdeling van de rijkdom…
En jij hebt liever de racisten? 
Logisch…

P.S. groter gevaar dan*
[kueo05a] (score 5, diepte 2) Tegen vreemdeling, tegen diversiteit, tegen vluchtelingen, tegen links, tegen walen, tegen cultuur, tegen jeugd, tegen zo goed als alles op basis van eender welke reden.
[kue0tga] (score 5, diepte 0) Komt er van als de klassieke partijen het land naar de kloten helpen. Al 30 jaar dezelfde hyena's aan het roer en het gaat van kwaad naar erger. Misschien hadden jullie toch beter je job serieus genomen. 
Wat was dat ook weer. Aja jullie DIENEN het volk. 
Niet Europa niet het WEF niet de WHO en zeker niet JEZELF maar het Belgisch volk.
[kuekp39] (score 5, diepte 2) Cijfers van de federale politie lijken me redelijk constant, na een Corona-dip.
https://www.politie.be/statistieken/nl/criminaliteit/criminele-feiten/grafiek

Het zijn natuurlijk enkel geregistereerde misdrijven maar dat is zo voor de gehele reeks dus vergelijkingen gaan wel op lijkt me.

Denk niet dat enig argument deze mensen nog kan overtuigen dat migranten een makkelijke scapegoat zijn en zo gebruikt worden. Dat wilt natuurlijk niet zeggen dat ons systeem goed draait. Er zijn genoeg argumenten die dat tegenspreken. 
Als het er ooit van komt zal je volgens mij VB een mooie spreidstand zien doen om de werkgeversorganisaties content te houden, die hun winstmarges zien dalen als er geen goedkope arbeid binnenkomt. Of de schuld afschuiven, daar hebben ze al even ervaring mee.
[kuen5bp] (score 4, diepte 3) En heb je ook een bron die effectieve linken onomstotelijk bewijst?
[kue8uq0] (score 4, diepte 3) t Is maar hoe je het bekijkt. Voor sommigen is Reinaert de vos nostalgie veel belangrijker dan een basiskennis WOII. Al was het maar omdat mensen anders niet meer voor hun stemmen.
[kuehkod] (score 4, diepte 4) Hi George Carlin, I thought you were dead? Still spitting truths.
[kuf65fe] (score 4, diepte 4) Wacht, waarom moet IK de standpunten van VB proberen te verdedigen? Ik begrijp volop wat hun standpunten zijn, en daarom ben ik er net faliekant TEGEN. Hun populistische kantjes zijn aantrekkelijk ja, en dan gebruiken ze dat om al de rest af te schermen.
[kuf4kq2] (score 4, diepte 4) Neen hoor, ik kan u er wel enigszins in vinden dat Extreemlinks, toch zeker aan de top, even verrot is als extreem rechts. K ken toevallig een paar kerels die PVDA aanhangers zijn, maar die zijn dat omdat die de sossen niet sos genoeg vinden. De mensen die ik 'ken' die voor VB zijn daarentegen, das omdat de andere liberalen niet racistisch genoeg zijn.
[kueg7fq] (score 4, diepte 2) "Islamo-leftist" is the new "judeo-bolshevik" isn't it? Things have changed very little in 80 years it seems...
[kueelma] (score 4, diepte 0) Zum Kotzen.
[kug0jo2] (score 3, diepte 6) >the cuts on de lijn are awesome

so you're the reason a good chunk of my busses are utterly unreliable these days
[kuebsq7] (score 3, diepte 2) https://www.demorgen.be/nieuws/vb-ers-die-voor-ziekenfonds-werken-bellen-leden-op-met-groeten-van-philip-dewinter~b12e96a7/
[kueyo9e] (score 3, diepte 3) Ik vind PVDA nochtans een groter gevaar als VB, dus daar verschillen we van mening.
[kuhzm7i] (score 3, diepte 4) Maar is er een probleem? Ik merk geen stijgende migratie of integratie problemen. Ik geloof ook niet dat de immigranten alles krijgen en de Vlamingen niet. Dat blijven de vb kiezers maar zeggen maar het is niet zo. Er is een perceptie probleem volgens mij. Geen reeel probleem.
[kujwdxj] (score 3, diepte 4) >Sinterklaas, kerstmis en zoveel meer dat nimeer mag omdat het racistisch is…   

Het is ondertussen al 3-4 maand geleden, maar ik kan toch echt zweren dat ik nog zowel Sinterklaas als Kerstmis met mijn familie heb gevierd. Alsook naar de intrede van de Sint ben geweest met mijn klein neefje.   

En niemand die mij heeft gearresteerd daarvoor! Moet ik schrik hebben dat de politie elk moment gaat binnenvallen hier omdat ik eits heb gedaan wat niet mag, volgens u?    

>Maar hier de wetten komen stellen nee sorry dat gaat er bij niet in, probeer dat daar maar eens   

Zoals gij die hier komt stellen dat Sinterklaas en Kersmis niet meer mogen? Zo wetten komen stellen? Want de enige die daarvoor is aan het pleiten zijt gij.
[kue9ort] (score 3, diepte 6) Diezelfde migratie is nodig om onze pensioenen te kunnen blijven betalen. Want de gebooetecijfers van de autochtoonse belgen zijn miserabel.
[kuedw0e] (score 3, diepte 1) Onveiligheidsgevoel, AKA Jos en Suzanne in n boerendorp met lage criminaliteitscijfers en twee migrantenfamilies die voor VB stemmen omdat het allemaal te snel verandert en ze een ander taal spreken. Sorry, maar wat een rregelrechte kul. Criminaliteit is buiten de grootsteden al jaren in dalende lijn. Bezorg uw bronnen maar vriend.
[kuekozd] (score 3, diepte 1) Wel, ja. De problemen die je hier opsomt zijn problemen die er altijd al in overvloed geweest zijn in de laagste sociale klassen, bij de armste bevolking. En tegenwoordig heeft die arme bevolking veelal een migratie-achtergrond. Bij arme blanken zie je gelijkaardige shit, hoor. En hoeveel immigranten met een masterdiploma en een goedbetaalde job zie je criminele feiten plegen? Dus ja, als je gaat zeggen dat immigranten (of toch alle immigranten vanaf een bepaalde huidteint) dieven, moordenaars en verkrachters zijn en uit onze maatschappij moeten verdwijnen, dan ben je een extreemrechtse nazi.
[kuehekw] (score 3, diepte 0) Based Vlaanderen
(97 reacties met lagere score weggelaten)

=== THREAD i7b1cc ===
SUBREDDIT: r/belgium
DATUM: 2020-08-10  SCORE: 26  REACTIES: 109
TITEL: Kan Knokke dagjesmensen weigeren? Specialist grondwettelijk recht: "Rechtsprincipes mogelijk met voeten getreden"
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g10smyj] (score 51, diepte 0 OP) A constitutional expert argues that Knokke's ban on day trippers might be unconstitutional.

Mayor Lippens responds with "I don't care and I'd do it again".
[g1130vb] (score 47, diepte 1) I'm not the only one who finds this comment by the mayor slightly worrying, right?
[g11h1iw] (score 42, diepte 2) Lippens is an elitist asshole with contempt for everything but the rich inhabitants of what he considers to be his small kingdom. What he says is worrying, but unsurprising.
[g10svnv] (score 30, diepte 0) Have you tried it with milk?
[g113ejs] (score 28, diepte 1) Mark my words that within the next three years, he'll do it again even without corona. He just found an opening now to close the borders of his city and he'll do it again now this precedent has been set. The possibility that this will be done again is greater than the with the Antwerp curfew case.
[g11l3x2] (score 26, diepte 3) Nope nope noooope. De bar ligt al laag genoeg. Méér politie is niet de oplossing.
[g11c1be] (score 22, diepte 1) Hier is een idee: 50% van alle gevangeniscellen zijn toegewezen aan soft en harddrugdelicten.

Wat als we die war on drugs nu eens stopzetten en de politie-eenheden en cellen welke momenteel toegewezen zijn aan drugscriminaliteit, inzitten op andere misdaden?

De Dag Allemaal lezersbrieven pagina's zullen uiteraard vol staan met tirades van hoe hun kleinzonen zullen OD'en door marijuana, maar dat kan me een worst wezen.
[g1195il] (score 18, diepte 3) The precedent of closing the borders of Knokke when the city is full. Lippens will try to redo that pandemic or not. We're talking about someone that literally tried to ban frigoboxen on his beach. He detests tourists that only come for one day. For example, Blankenberge is 'open' in the coming days, Knokke still not open at least until Friday. Scared old man.
[g10t7mk] (score 18, diepte 0) Add it to the growing list entitled: "Times the government violated human rights and/or ignored its own Constitution during the pandemic."
[g118iih] (score 17, diepte 2) What precedent has been set? That extraordinary situations require extraordinary measures? It's a fucking pandemic, our legal system was not designed to deal with a world-spanning virus *and* people's complete ineptitude and stupidity simultaneously. When this is over these things won't happen nor be acceptable. Simple.
[g12o1nv] (score 16, diepte 2) Kleine correctie: die mensen hebben minstens iets van drugsdelicten, maar ze kunnen ook nog andere feiten gepleegd hebben. Iemand die drie mensen vermoordt en dan wat wiet verkoopt gaat ook bij die 50% zitten, maar ga je niet direct vrijlaten.
[g11ky68] (score 15, diepte 3) > When this is over these things won't happen

Hah. You sweet summer child...
[g119360] (score 14, diepte 5) it's not that they don't matter... the problem is they aren't adapted to situations like these. it would take months, years to get the legal part of it in order, but you need to be able to react in days, weeks at the most. our democtratic framework was never meant for this.
[g11cm0b] (score 14, diepte 1) Banning the whole rest of the country isn't part of that.
[g111yeb] (score 13, diepte 1) you know how they could do it legally...? it's simple... put a traffic stop on the exits of the highway and carefully check each vehicle.

10min later there is a 15 mile long traffic jam and voila, coast is closed.

at least now they warned people beforehand.
[g118w5l] (score 13, diepte 1) Oh good grief. Where was everyone complaining about the constitution during the lockdown? But suddenly as soon as public health gets in the way of someone's good time during the summer it's suddenly a constitutional crisis. 

Fun fact, our legal systems are not equipped to handle pandemics. Period. So we either acknowledge that a situation like this is completely without contemporary precedent, *or* we hide behind vague constitutional interpretations to continue partying until we're dead. After the scenes we've witnessed the last few weeks people should (black, white, flemish, doesn't matter) not be going to the coast right now. Not today, not tomorrow, not until the numbers start decreasing significantly again.
[g11bkkt] (score 13, diepte 2) > Where was everyone complaining about the constitution during the lockdown?

I did. I posted more than once about "corona fines" lacking a legal basis, about prosecutors suddenly giving police a free pass to barge in people's houses without warrants and more recently about the curfew and possibility of unelected government officials being allowed to lock you up in an undisclosed location for an unspecified amount of time. 

I find the willingness with which we seem to accept these violations quite disturbing.
[g113y2n] (score 13, diepte 0) Het is ook een ridicule maatregel. Niet omdat ik de gedachtegang niet snap, die snap ik maar al te goed. Wel omdat het een maatregel is die iedereen straft in plaats van het tuig dat amok maakt. 

Waarom werd de politie niet in oproergear op die gasten afgestuurd? Het was duidelijk dat het "de-escalerend optreden" niet werkte, en dan moet je gewoon zonder twijfel overgaan op repressie. Omringen en met de wapenstok erover. Massaal arresteren en in de gevangenis smijten om af te koelen. Daarna kan iedereen die zich wel gedraagt verder met zijn of haar dag. 

Daarvoor moet je natuurlijk geen 10 agenten in normale politieplunje afsturen op 50+ man die het zo bont maakt. Ja dan kan je inderdaad niemand arresteren. 

Voor de duidelijkheid, ik neem de politie zelf dus niets kwalijk. Het zijn de politici die bevel geven tot optreden. Helaas is er weer voor de laffe weg gekozen. Niets doen en de politie laten slaan en vervolgens 3 van de zoveel oppakken en de rest laten vliegen, om vervolgens iedereen te bannen van het strand. Zo kennen we de lafaards in de Belgische politiek weer.
[g12sbav] (score 12, diepte 2) The guy is a total rich elitist idiot that does what he wants . So no suprise whatsoever.
[g11m3p5] (score 12, diepte 3) Nee doe maar niet. Dat zou het percentage rotte appels enkel maar verhogen doordat zij dan wel door de psychologische testen zouden geraken.
[g10w7r5] (score 11, diepte 2) Have you tried it with milk?
[g11s00c] (score 10, diepte 5) It doesn't take cunning to do that. If anything it requires cunning to prevent it.
[g116pv5] (score 10, diepte 3) and why not...? if it's impossible to go and keep the social distancing rules you are not welcome there... tough luck, go back home and learn to check the maps before you leave or don't go to the busiest spots on the coast to start with.

there's a pandemic going on if you hadn't noticed... and idiots gathering is how it's spread and  kills.
[g111ejf] (score 10, diepte 1) Proving intent is quite difficult.
[g12w0py] (score 9, diepte 3) Worst of all: he always gets his way. Always.
[g11hbvw] (score 9, diepte 5) >	but I honestly don’t see any of his arguments holding weight post-corona

That’s the thing with Lippens; he simply doesn’t give a shit if his arguments hold any weight.
[g12sk19] (score 9, diepte 2) Bron voor dit? Dus dat het hier louter om drugs gebruikers gaat en niet dealers die ook andere feiten pleegde?
[g11h5pk] (score 9, diepte 3) Or you know, how about patrolling the beach and profile on behaviour? Like keeping an eye on people carrying a lot of alcohol or playing very loud music? And when certain groups appear that they might start misbehaving, do a preemptive strike by having a friendly talk? It works pretty well in the Netherlands. And in the end, preventing riots in the first place is a lot cheaper than requiring a whole bunch of police officers to show up in riot gear and have the whole place trashed. When the police has to be called in such a crowded place, they were already too late and simply didn't do their job in the first place. (And I blame politicians/policy for this, not the individual officers.)

Every time we went barbecuing in public in the Netherlands, we noticed police patrolling and just talking to people, giving them advise and/or warning them about potential problems. They were very visible and friendly. They came to us at some point and asked if we were enjoying the barbecue and then asked us to make sure we cleaned everything up after us. Another time they asked us to put the grill a bit higher next time but applauded that we had a bucket with water prepared and then wished us a nice day. Then they moved on to the next group that had a boombox and told them that some music was OK but that there were more people in the park so they asked to keep the volume in check. People obliged.

It also really helps that they return every 30-60 minutes, either on foot or by car, so they never let things escalate.
[g10xpkd] (score 8, diepte 2) Brave to assume we'll get one
[g11dqfe] (score 8, diepte 4) And absolutely none of that is unconstitutional, nor is it addressing what u/Mzxth is saying.
[g11orw9] (score 8, diepte 6) > there there is a legal basis, they just need a good argument. I think a pandemic is fucking good enough

That's not what that means. They'd have to show that no other measure exists that is less restricting on freedom but able to achieve the same results. As those authors argued, the governor of Antwerp failed on that front. 

> If you think Wilmes is the one who is going to turn us into North Korea you were just looking for an excuse.

Of course not. And every person claiming we're close to that sort of level is an idiot and belongs only in the HLN comment section. 

> So the entirety of Europe is legally baseless now? We're certainly not alone in penalizing people who violate corona restrictions. 

If you received a GAS-fine before the 7th of April (I believe this was the date they actually updated the GAS system so it could legally be used to punish violations of corona measures), that GAS fine has no legal basis and you don't have to pay. It's as simple as that. 

I don't know how other European countries manage their fines since I'm not familiar with their legal systems on this topic. It's also besides the point.
[g11s40q] (score 8, diepte 8) > Please continue to push the goal posts.

This was in response to the "they just need a good argument" part of your sentence. I just wanted to show that's it a bit more specific than merely saying "it's a pandemic, so everything goes."

> Oh wow, two whole weeks out of three months! Jeepers! Better throw out all the safety and health measures we have in place.

I don't know if data is available that shows which periods of the lockdown saw the most fines being handed out, but I can imagine the first few weeks being the most active, so it's probably a fairly significant amount of fines that won't have to be paid. And, again, it is your undeniable right as a citizen to only be fined when the law provides for it. 

> You're the one talking about freedoms and democracy being undermined.

They are. If you don't want to take my word for it because you somehow seem to think that I'm being paranoid (and wrong), listen to the multiple experts who have written the exact same things I did over the last few days/weeks/months.

> So you have to ask yourself, are other European countries really less free than us or are you just looking for an excuse?

An excuse for what? To whine? Not sure what you're trying to ask here. All I want is that our government adheres to its own rules, which is not an unreasonable request in a developed nation. Whether or not other European countries face similar legal problems is not important, because "see, they do it too!" is not an acceptable defense.
[g11bshe] (score 8, diepte 2) > Fun fact, our legal systems are not equipped to handle pandemics. Period. 

It's both hilarious and disappointing how you think adding 'Period.' grants you any credibility as if you're the final authority, while in fact you're completely talking out of your ass.

The lockdown was not completely unconstitutional because there was not enough information and resources on such short notice to deal with it. (This is what can be argued and might give some leniency in court.)

Now that the information is out there and the government had the time to set up more appropriate measures, a lockdown would be unconstitutional now.

It all comes down to available alternatives and motivation why those alternatives cannot be used.

So please, next time you're arguing against the constitution, do us all a favour and put yourself in lockdown and cut off your internet before this idiocy contaminates other gullible souls.
[g12svtd] (score 8, diepte 1) Yes guilty by looking like a gang member. Perhaps police can look for dark skin and hoodies to identify them /s
[g10vy2h] (score 7, diepte 1) And he is correct if you ask me. Our legal system is just too slow to adapt
[g11ca3h] (score 7, diepte 4) I totally agree he's an epic dumbass, and you're absolutely right that in a normal situation this would be absurd, but I honestly don't see any of his arguments holding weight post-corona. Right now we're already in some weird parallel universe where almost every ideological/political flavor can agree something needs to be done about the beach and day trippers (regardless of language, color, origin, whatever, I just think something about the salt air makes people lose their minds apparently).
[g1184sb] (score 7, diepte 4) If anything, this pandemic has shown us how little human rights and the Constitution actually matter.
[g12ulry] (score 6, diepte 3) Indeed, it is nothing worse than the things he said in the past.
[g12xek4] (score 6, diepte 4) yep bunch of criminal nobility thats well connected
[g12snq0] (score 6, diepte 2) >  50% van alle gevangeniscellen zijn toegewezen aan soft en harddrugdelicten.

Source? Niet dat ik u noodzakelijk niet geloof, ik ben gewoon benieuwd.
[g10vkod] (score 6, diepte 1) Don’t worry, they’ll make the necessary changes next government.
[g10yquo] (score 6, diepte 3) Have you tried it with milk?
[g11e9c3] (score 6, diepte 4) I don't disagree that we need a good system that punishes those who consider themselves above the rules. However, we can do that without temporarily turning into an authoritarian regime in which certain human rights are suspended (which is legally(!) possible, but requires a legal basis) and the government is allowed to ignore the Constitution. 

You suggest that we should be able to fine those who ignore the rules, I agree. But by doing so without legal basis, the government has not only embarrassed itself, it has also given those people a good excuse not to pay those fines. Nearly every decision the government has taken during and after the lockdown is downright terrible from a legal perspective and that is precisely my point. We should expect better.
[g12t4w1] (score 6, diepte 7) Restricting movement of anyone with a criminal record is proooobably very unconstitutional. Vetting anyone on a train towards the coast also feels rather secret police-y. And people by car can't be checked, except for massive policing checkpoints. 

Seriously, that's just an inpractical plan. More cops since they knew to expect a massive influx of tourists, more actual punishments (in general, in this idiotic country), and break things up before they escalate.
[g11mu5p] (score 5, diepte 4) r/Belgium: "Our politicians are clueless fuckheads who couldn't lead themselves out of a trash can, let alone a country."

Also r/Belgium: "This was their cunning plan to undermine our freedom and turn us into a police state all along!"
[g11891n] (score 5, diepte 1) He's been dreaming of this since forever.
[g11m96n] (score 5, diepte 7) We get it, you're a libertarian.
[g12znfa] (score 5, diepte 3) Criminals! Who do drugs! DRUGS!!
[g11ypmu] (score 5, diepte 0) > Leopold Lippens, de burgemeester van Knokke-Heist, heeft al laten verstaan dat hij zich niets aantrekt van de mogelijke kritiek en eventuele procedures tegen zijn maatregel. "Als de maatregel aangevallen wordt, zal ik een tweede maatregel nemen. En daarna een derde. Het kan mij niet schelen. Ik hou geen rekening met mensen die een kritiek kunnen hebben."

If I had the money, I would start a procedure just to annoy him. Who the hell does he think he is? This is just as bad as those mayors in Wallonië who forbid the Flemish flag, even though they can't.
[g11kvlv] (score 4, diepte 6) Okay, let me rephrase: no one is gonna tolerate this bullshit post-corona. But for now many of us are grateful for a situation that keeps idiots from spreading corona amongst themselves, that's all. I think most people are choosing to ignore just how much of a threat a single idiot super spreader is. I already know one I had to cut ties with for just ignoring the entire lockdown and then being back up to his old antics once again.
[g11bsdc] (score 4, diepte 6) So why exactly should I continue to pay taxes? Our government doesn't follow its own rules and is seemingly unbothered, even proud of that fact AND we did horribly in tackling the pandemic despite that fact.
[g11m071] (score 4, diepte 3) We haven't even figured out how to properly address growing numbers and you really think we suddenly have information now that we didn't in March? At least in March people stayed the fuck at home. Now day after day it's stories about how the coast is chaos, small vacation spots around the country are packed, and suddenly because it's a heatwave apparently capacity restrictions at places like the pool don't matter. You may think because you're on holiday Corona is as well, but I have some news for you buddy.

> the government had the time to set up more appropriate measures, a lockdown would be unconstitutional now.

What more appropriate measures? Even the expert coming out against the curfew was advocating *harsher* restrictions. A ban on all group gatherings, no events whatsover, limited HORECA, but we can go for a walk on our own whenever we want. Sound familiar? But with that logic I can see why Belgium has to enact a lockdown without ever actually calling it that.

>It's both hilarious and disappointing how you think adding 'Period.' grants you any credibility as if you're the final authority, while in fact you're completely talking out of your ass.

Wow, I didn't know you could refute points just by insulting someone! Well done!

>So please, next time you're arguing against the constitution, do us all a favour and put yourself in lockdown and cut off your internet before this idiocy contaminates other gullible souls.

I'm sorry, literally what substance did you add to this discussion again?
[g12rqu4] (score 4, diepte 4) Do i really to explain what gang in this context means or what the english noun word means sigh

it means an organized group of criminals.
[g12s4ov] (score 4, diepte 5) What makes them criminals? Intent? How can you determine that? 

The plan of "stopping them before they get there" isn't feasible. Adding more police presence and the actual power to do something about troublemakers is the best solution now.
[g12zwq4] (score 4, diepte 4) Behalve mijne kleine want da's een brave.
[g12rxyc] (score 3, diepte 7) >	Okay, let me rephrase: no one is gonna tolerate this bullshit post-corona.

Yeah true, most likely.
[g12ya9a] (score 3, diepte 4) he literally said he doesn't care about the law.

!remindme 3 weeks "will lippens get reprimanded"
[g131gtk] (score 3, diepte 5) Yep cause he's an old bastard well connected with cd&v who know all the secrets.

Its an outrage he's still in that position and a fine example of the political culture of belgium . Is incredible to see how people still defend this .
(51 reacties met lagere score weggelaten)

