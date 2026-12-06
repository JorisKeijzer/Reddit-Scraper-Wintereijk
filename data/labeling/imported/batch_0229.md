# Label-batch batch_0229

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
Schrijf het resultaat naar `batch_0229.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1mfxs36, 1wk39k7, 1ns4dst).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1mfxs36 ===
SUBREDDIT: r/rheumatoid
DATUM: 2025-08-02  SCORE: 0  REACTIES: 48
TITEL: Rheumatologist is dragging her feet!
POST (source_id=post):
I had x-rays of my joints, blood tests and everything under the sun. 
She tells me to call her office for a follow up appointment. 

THE NEXT DAY, I saw on her app that all the results were read by a team of doctors and I definitely have RA. When I called her office for the follow up, find out that the doctor won't be back for 3 weeks!
I am so angry! I bought methodextrate from my India connection. 

Fuq it! I'm going to have take matters into my own hands!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n6kgz16] (score 42, diepte 0) do not take methotrexate without a prescription and a doctors advisement. i recognize that you are struggling with this, but that is *incredibly* unsafe. you can ask her office for a steroid dose pack, or go to an urgent care or pcp for one if necessary, but starting a medication like methotrexate without doctor advisement can lead to permanent damage or death.
[n6khalb] (score 35, diepte 0) Three weeks is actually fairly quick to get a follow up appointment. I know many people around here who'd be thrilled with getting one that soon. I wouldn't take MTX on my own.  There can be serious side effects. You need regular blood work monitoring, especially to begin with.
[n6kmy7s] (score 21, diepte 0) You've unrealistic expectations. If you proceed to medicate yourself understand that your doctor has every reason to show you the door and will add to your file that you dangerously self medicate making it less likely that you'll have another doctor take you on.
[n6kk50c] (score 16, diepte 0) Taking methotrexate without proper monitoring by a doctor could lead to permanent damage of your liver and kidneys. You also need a tuberculosis test before starting this med, because it could *activate latent tuberculosis that you're unaware of*. This is a truly awful idea. You could be doing so much more damage than a 3 week wait. 3 weeks is not a long time for a follow up. *Be patient and wait 3 weeks before doing anything!*
[n6ko9r4] (score 12, diepte 1) 100%. Without proper consultation or proper dosing it can raise your liver enzymes to critical
[n6kiayc] (score 11, diepte 0) You can't self rx DMARDs. That's beyond foolish.

How long ago were your xrays and bloodwork? You're not their only patient. It's really odd that they didn't have you schedule your follow-up during your last appointment. Schedule it ASAP. 

If you take MTX unprescribed, you highkey deserve the worst side effects it offers because that is such braindead behavior.
[n6kjlw4] (score 10, diepte 0) 3 weeks is nothing. People wait 6 weeks to a year+ to see specialists in rheumatology and neurology. Chill out!!!
[n6kq5u4] (score 10, diepte 2) We’ve all been through this… just know you’ve likely lost your doctor and a treatment plan moving forward.
[n6l8dz2] (score 10, diepte 2) Methotrexate usually takes months to work, if it's going to work at all (what you took today might make you nauseated -- vomiting, diarrhea, etc. -- but the pain will remain the same. Then more meds to tweak it. If none of those helps, on to biologics which could also take months. You did nothing to improve your situation and if your doc sticks with you, count yourself fortunate. In the meantime, look up methotrexate and its short and long term side effects.

The vast majority of us here have lives to live and very little time to hang out on the couch. I spent many months working and taking care of myself with no help while my CRP results were 8-10 times the high end of normal. It was often excruciating, but I had no choice but to suck it up.
[n6l38n4] (score 9, diepte 2) you can't live your life if you're in the hospital or dead because of methotrexate toxicity or liver failure. nor do you know if you're taking actual methotrexate.
[n6kps8s] (score 8, diepte 2) exactly! especially if you don't know your liver enzymes in the first place! you may already have elevated numbers that would make methotrexate an unsuitable medication for you.
[n6krmge] (score 8, diepte 2) Well that's still not going to show whether mtx is damaging your liver and kidneys. We get very closely monitored at the start of taking it to make sure it's not causing permanent damage.
[n6kpodq] (score 7, diepte 1) Literally waited a year to see my rheumatologist with a positive ANA AND a documented history of RA and 6 months for my neurologist lol
[n6kzvvy] (score 7, diepte 0) I normally like to be kind, but just put on Voltaren cream damn.
I know it’s difficult and you’re probably in denial about a serious diagnosis, but I had it for 4 years before a diagnosis AND I’m still not on a drug due to interactions with other drugs for other diseases I have. You can wait three weeks.
[n6lb3zc] (score 7, diepte 0) Bless your heart!  /s

You’re assuming Methotrexate will even work.  It didn’t for me at all.  I’ve been on almost every drug made for RA in my 16 years of having it.   Most of them didn’t work, stopped working or I developed allergies to them. Thank heavens for my rheumatologist.  He sticks with it and me despite my rocky road. 

But you know what, you’re smarter than the rest of us poor saps with RA and clearly have a much more important life, so you do you.  /s
[n6lcu4d] (score 6, diepte 2) This just proves you have unrealistic expectations of how arthritis meds work too lmao even steroids can take a bit to work during severe flares. Like… dude, you’ve got to chill. There isn’t a magic go away pill.
[n6l1wrz] (score 6, diepte 0) I would call the practice and ask if another rheumatologist could do a prescription for you. Definitely don’t take random meds from foreign countries with a doctor prescribing them.
[n6l3ul0] (score 5, diepte 3) Yes! but even with that as a supplement, methotrexate may not be suitable for you. This happened to me.
[n6kr79p] (score 5, diepte 2) I think that’s a better idea than starting methotrexate without a prescription
[n6l81gd] (score 5, diepte 2) I had to get labs done at the 2 week mark on Mtx. It messes with my enzymes and we caught it right away to course correct. 

As others have stated- this is a fireable offense. It could affect your treatment if the rheum does decide to continue treating you.
[n6kr01z] (score 5, diepte 0) That’s ridiculous taking matters into your own hands. Three weeks is quick, so many are waiting months and months. If you need prednisone while yourself waiting go to the urgent care
[n6kxs7b] (score 5, diepte 0) Methotrexate might be a bad idea for you. Please wait 3 weeks to let the doctor discuss alternatives for you. She might think methotrexate is a good idea, but methotrexate is not to be messed with. 

"A thorough patient evaluation is necessary before initiating medical therapy with methotrexate. This evaluation should be supplemented with laboratory testing, which includes a complete blood count with differential, renal function tests (serum creatinine, blood urea nitrogen, and urinalysis), liver function tests (serum bilirubin, AST, ALT, serum albumin), hepatitis serology, and HIV testing. A chest radiograph should also be obtained if appropriate. Specific doses should be calculated based on the indications and renal function."
https://www.ncbi.nlm.nih.gov/books/NBK556114/#:~:text=This%20evaluation%20should%20be%20supplemented,hepatitis%20serology%2C%20and%20HIV%20testing.


This mentions a chest x-ray, my doctor did TB testing via blood test instead.
[n6l6exl] (score 5, diepte 0) Patience is challenging. The thing is, it could take many more visits and attempts at a variety of meds before you land on the right thing. It can be really frustrating.
[n6kiu44] (score 4, diepte 1) Forreal though! In my area, people are lucky to have a follow-up in under 3 months, let alone 3 weeks 😭. My recurring rheumatology appointments are supposed to be every 12 weeks, and the checkout paperwork explicitly says it every time. I still get scheduled 4 months out on the reg despite asking about earlier availability, and it's frustrating because I still have to get labs done there every 12 weeks 🫠
[n6kljum] (score 4, diepte 0) Can you get Celebrex that really helped me while I was waiting for rheumatology appointment?
Echoing what other said don’t take them methotrexate without the doctor .
[n6kp1nd] (score 4, diepte 0) Lmao I had to wait a year for my rheumatologist to see me with my history of RA and positive ANA
[n6ktqiw] (score 4, diepte 0) Even Advil twice a day is a smarter option than taking Methotrexate without a doctor’s guidance. Hang in there, 3 weeks will go quick.
[n6lkfun] (score 4, diepte 0) Who is converter patients while she’s gone? I would insist on seeing someone for treatment in her absence.
[n6kqqx3] (score 3, diepte 0) Totally understand your frustration. I'm assuming you're using health insurance and usually that's a very good turnaround time for follow up. Also, careful jumping to conclusions just because that's what you see read. For more timely visits I'd recommend getting a concierge doctor if you can afford it. They have a smaller panel and so more appointments available.
[n6kx1dx] (score 3, diepte 0) It sucks you’re struggling and I am sorry you’re dealing with it. It’s a difficult diagnosis to hear and waiting always sucks, too. But you’re not going to get anyone here supporting your action to self-medicate with methotrexate, especially when acquired by (what sounds like) illegal means. It’s not worth the chance. Seek a different doctor or go to the hospital if your symptoms are that bad before you “take matters into [your] own hands”.
[n6kzyfr] (score 3, diepte 1) You could ruin your liver and k*ll yourself. Be serious.
[n6ldr6x] (score 3, diepte 0) May want to go ahead and ask your India connection to find you a new liver too
[n6l3n6k] (score 2, diepte 2) You have to take the folic acid to protect your liver!
[n6l3mk1] (score 2, diepte 2) I feel you! 12 months for an autonomic neurologist, 7 for neuro ophthalmology, a good 5-6 for rheumatology.
[n6l6wu4] (score 2, diepte 2) Only take the prednisone for 5-7 days. This isn't exactly a safe steroid to self prescribe either. Make sure to take the Folic Acid to lessen side effects and protect your liver. If you get mouth sores, leucovorin (rx only) helped me.
 All of us have been where you are with similar symptoms and the ones unique to our individual disease process; and though im only a year into it, i absolutely understand the frustration, and urgency to begin treatment. You might want to read up on it and get an understanding of how it effects the various parts of your body,  limiting the damage and pain management. Best of luck.
[n6ln1ov] (score 1, diepte 4) I take the folic the MTX and a DMARD injectable called Actemra. So far seem to be working..
[n6mywq3] (score 1, diepte 4) and the other half of my comment?
[n6nlf02] (score 1, diepte 5 OP) Okay Okay I get it
[n6ldbdl] (score 1, diepte 1) Or hell, do a prescription strength level of Aleve.
[n6lvdty] (score 1, diepte 2) Yeah something, once they’re into a Rheum it’ll make all the difference. I only had to wait like three weeks. But some people wait forever.
[n6mx264] (score 1, diepte 1 OP) Not nice
[n6mwzgj] (score 1, diepte 1 OP) She is Russian and very rude, as well as her staff although they're not Russian. I waited for months for that appointment. My whole summer is wasted. I couldn't enjoy my life. I have the means to help myself.
[n6mxzjd] (score 0, diepte 3 OP) It really methotrexate. Eli Lilly sells all over the world not just America
[n6mx8c1] (score 0, diepte 3 OP) You guys are beginning to talk me down...
[n6kre5p] (score -1, diepte 1 OP) That's the thing, I can't afford it. These bills are breaking me and Trumps economy isn't helping. I'm not going to go bankrupt over this.
[n6kqm1o] (score -2, diepte 1 OP) I got prednisone from the pharmacy also. I'm going to use it to get me through.  I'll have methotrexate on deck if something happens with the insurance; trump or something. I just want to be prepared.
[n6kqtxf] (score -4, diepte 1 OP) I've had all the testing done including the simple ones like TB
[n6kpzji] (score -11, diepte 1 OP) I have a life to live. I have responsibilities and don't have the luxury to sit around and watch TV. I can hardly hold a steering wheel! I did what I had to do.

=== THREAD 1wk39k7 ===
SUBREDDIT: r/nederlands
DATUM: 2026-09-18  SCORE: 5  REACTIES: 48
TITEL: Platvoet
POST (source_id=post):
Ik heb al mijn hele leven last van platvoet en gebruik al 15 jaar zooltjes, maar ik heb het gevoel dat ze niet echt helpen. Ik heb constant voetpijn en begin het ook steeds meer in mijn knieën te voelen. Heeft iemand hier misschien een oplossing voor?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[panmo0e] (score 16, diepte 0) Een podotherapeut moet je hebben, die zijn hbo opgeleid en BIG geregistreerd. Dat is wat anders dan een podoloog.
[panq9o3] (score 8, diepte 0) Ik dacht even dat het over de geanimeerde dinosaurus zou gaan..teleurgesteld dat het daar niet over gaat
[papo3px] (score 8, diepte 2) Begin daar dan eens mee...
[panuke5] (score 5, diepte 2 OP) Vaak aangeboren afwijkingen aan de botstructuur van de voet.
[pao6uvl] (score 4, diepte 0) Zijn iets van 15 films van toch
[pap4ota] (score 3, diepte 1) Vergeet niet je beenlengteverschil te laten bepalen en te laten kijken of je genoeg vetkussen onder je hielen hebt. 

Qua schoeisel ben ik zelf overgestapt naar wide toe-box schoenen (vaak te vinden als orthopedische schoenen), met zooltjes.
[pannjgj] (score 3, diepte 0) Ja had ik ook. In 2024 heb ik beide voeten laten opereren. Aangezien ze je niet in een rolstoel willen hebben doen ze dat een voet per keer. Ze zagen vanaf je wreef tot achter je achillespees en zetten het dan gedraaid met vijf schroeven weer vast. Op die manier sta je weer recht en heb je weer een voetboog. Ik had platvoeten en x benen en ben er nu vanaf.
[papvwm0] (score 3, diepte 1) Christus te paard....
[panvd9p] (score 3, diepte 0) Heb je tussendoor je zooltje ook vervangen?
[paqmerf] (score 3, diepte 5 OP) Het was meer sarcastisch bedoeld maar zo te zien aan de downvotes werd dat niet begrepen 😂
[pao0bjc] (score 3, diepte 0) Heb je wel vriendjes?
[papkdia] (score 3, diepte 1) Die zijn nog in de vallei
[pansb4v] (score 2, diepte 2) Ga naar een andere podoloog of podotherapeut.
[panmo7c] (score 2, diepte 2) Ik loop zelf ook bij een podoloog; op het moment dat je nog steeds klachten hebt met je zooltjes, zijn ze dus niet goed.

Bij mijn eerste paar zijn er correcties aan de zooltjes gedaan en daarna verdwenen mijn klachten. Mijn tip is zoek een lokale podoloog en geen grote firma. De klein schalige produceren in huis en die zolen zijn 10x beter.

Als je samen met de podoloog er niet uitkomt of je twijfelt nog. Ga even langs de huisarts en kijk of zei iets kunnen betekenen door bijvoorbeeld een doorverwijzing naar een specialist!
[panqa33] (score 2, diepte 2) Wakker worden na de operatie zonder gips was eng en heel het bed onder het bloed. Vervolgens heb ik meerdere keren gips gekregen want het blijft bloeden. Om bloeden te stoppen moet je voet acht weken horizontaal. Elke stap die je zet loopt het bloed bij je tenen eruit. Elke dag zes paracetamol en de eerste weken krijg je van alles mee. Een jaar na de operatie kan je pas fatsoenlijk lopen.
[pansg1f] (score 2, diepte 4) Ja mijn voeten zijn toen links in februari en rechts in juli gedaan. Gisteren heb ik 14,4km gelopen. Ik heb steunzolen bij een orthopeed in het ziekenhuis laten maken. Als je net als ik ook een lichte x in je benen heb zou ik de route nemen die ik gedaan heb. Reken op een jaar bankzitten, met krukken lopen en vervolgens een jaar trainen.
[panwdxh] (score 2, diepte 2) Andersom, 1.91m en 76kg, ik had al jaren steunzolen en tijdens corona meerdere steunzolen laten maken. Alle zooltjes van zacht schuim is pure oplichting. Na corona kreeg ik een psychose en toen heb ik hiervoor een verwijzing geeist.
[paq9qv9] (score 2, diepte 2) lol die dingen slijten waardoor ze op een gegeven moment niet meer de vorm hebben die ze nodig hebben. Je moet harde zooltjes op maat elke zoveel jaar vervangen, die van mij gaan meestal zo'n 5 jaar mee
[paplg2y] (score 2, diepte 0) Platvoeten gaan helaas niet weg. Je kan de symptomen wel behandelen en uiteindelijk kan een orthopedisch chirurg wel met verschillende operaties eea verhelpen maar daar wil je eigenlijk niet aan toe komen als het te voorkomen is. Er is vast ook advies gegeven over stevige schoenen etc. Indien overgewicht aanwezig is helpt het om af te vallen. De podo helpt je met zooltjes. Wellicht kan een fysiotherapeut nog voet/enkel versterkende oefeningen geven. 

Bovenal: bespreek het met je huisarts of orthopeed. Goed bedoeld advies op internet is ook maar een schot in het donker. Wij zien jou en je voeten niet. En we zijn geen professionals ;)

Dit is een advies van een dokter MET platvoeten
[paq4mex] (score 2, diepte 0) unpopular opinion: ga veel op blote voeten lopen.   
dat heeft mij van 10 jaar inlegzolen verlost   
je hebt de keus , voeten ondersteunen met zooltjes of  voeten trainen tot ze sterk genoeg zijn om geen ondersteuning nodig te hebben.   
meer opties zijn er niet.
[panlou7] (score 1, diepte 0) Dokter?
[panoahx] (score 1, diepte 2) Waarom heb je daar niks aan?
[paqhz5h] (score 1, diepte 5 OP) Niets het is aangeboren
[paqbvtc] (score 1, diepte 2) En een orthopedisch schoenmaker? Dat al geprobeerd? Die maken die zooltjes op maat, toch?
[panlzqk] (score 1, diepte 1 OP) Die heeft me dus die zooltjes gegeven
[panm3cc] (score 1, diepte 0) Gewoon naar de huisarts, die gaat je doorverwijzen naar de juiste experts die hier iets zinnigs over kunnen zeggen.
[panml3q] (score 1, diepte 0) Sowieso veel op blote voeten lopen en proberen tijdens tv-kijk en dingen op te pakken met je tenen (potloden, stiften, knikkers etc) om je voeten te versterken
[pann1e2] (score 1, diepte 0) De zooltjes zorgen er niet voor dat je perse geen last van je voeten krijgt... Het is een anti-pronatie zool dat er vooral voor zorgt dat de rest van de keten beter loopt.

Als de oorzaak van de voet pijn overbelasting is dan dien je eerst de belating omlaag te gooien en daarna te kijken of je schoenen met veel demping kan aanschaffen.
[pano48h] (score 1, diepte 1 OP) Hoe was het genezingsproces?
[panqoa0] (score 1, diepte 3 OP) En dit 2 keer pff
[pant71b] (score 1, diepte 5 OP) Mag ik vragen hoe oud je was toen je de operatie onderging?
[panufyk] (score 1, diepte 6) 30
[pannoeh] (score 1, diepte 0) Platvoet klinkt als een ziekte. Maar platvoeten zijn voeten die de druk op verkeerde punten van de voetzool terecht laten komen waardoor klachten en vaak enorme blaren ontstaan.

Een goede Podoloog met de juiste middelen om de diagnose te stellen kan steunzolen maken die de stand van de voeten corrigeren waardoor de druk beter wordt verdeeld. Meestal zal je in het begin geregeld (elke 6 maanden) terug moeten om de voortgang te controleren en nieuwe zooltjes te laten maken.

Bij mijn vrouw heeft dit echt wonderen gedaan. En okay, het hielp ook dat ze flink wat kilo's kwijt raakte. Minder druk is altijd goed. De stand van haar voeten is iets beter geworden. 

Overigens was leuke schoenen kopen wel altijd een probleem want de eerste test was altijd: kunnen de standaard zooltjes er uit en de steunzolen er in?
[paqi4b2] (score 1, diepte 3 OP) Pff gebruik natuurlijk niet al sinds mijn tiende dezelfde zooltjes. Ik laat ze om de zes maanden vervangen.
[paqlmrh] (score 1, diepte 4) Oh hahah foutjeeee, ik begreep je verkeerd
[panvl0q] (score 1, diepte 0) Ik heb ook platvoeten, nooit ergens last van gehad. Vroeger zelfs van die ijzeren steunzolen gehad, jaja opa spreekt. Als ik in de zomer in het buitenbad met natte voeten over de tegels liep moest iedereen lachen om mijn voetafdrukken. Heel traumatisch. En hoge gymschoenen staan me heel raar.
[pappage] (score 1, diepte 0) Heb je kant en klaar inlegzooltjes of op maat gemaakte zooltjes? Die laatste zijn duurder maar werken een stuk beter. Ook gaan zooltjes geen 15 jaar mee. Ze kunnen er nog heel uit zien, maar de “vering” wordt minder.
[paqhwrs] (score 1, diepte 1 OP) Ik had altijd op maat gemaakte inlegzooltjes, en zeker niet dezelfde voor 15 jaar lang. Ik was 10 toen ik ze voor het eerst gebruikte.
[papyq87] (score 1, diepte 0) Daar is de podotherapeut voor.

Overgewicht verliezen kan enorm helpen als dat van toepassing is.
[paq3rbn] (score 1, diepte 0) Elke 2-3 jaar naar de podotherapeut gaan voor nieuwe maatwerk zooltjes. Dat en op de sportschool wat vaker de roeimachine mee pakken zijn de beste oplossingen weet ik uit ervaring
[paqekef] (score 1, diepte 0) Zooltjes de prullenbak in en barefoot schoenen kopen. Ik heb ook redelijk platte voeten en had vroeger ook vaak last van knieën en rug. Sinds ik barefoot schoenen draag niet meer.
[paqnqyo] (score 1, diepte 0) Heb je al eens gekeken of er fysiotherapeuten zijn met een specialisme hierop aansluitend?
[paquiko] (score 1, diepte 0) Zooltjes zetten geen resultaat neer als ze niet op maat gemaakt zijn voor je. Die moet je echt op maat laten maken,
[pb75xyz] (score 1, diepte 0) Ik ben op een gegeven moment na veel voetklachten juist de andere kant dan inlegzoen opgegaan, barefoot schoenen en verder zoveel mogelijk blote voeten of sokken
[panm2xf] (score 0, diepte 1 OP) Die stuurt me naar de podoloog, die me zooltjes geeft waar ik drie keer niets aan heb.
[panofd2] (score 0, diepte 3 OP) Helpt simpel weg gewoon niet nogsteeds veel pijn en effen platte voeten
[panlqpa] (score 0, diepte 0) Een podoloog kan je hier het perfecte antwoord op geven!
[pantsjt] (score -1, diepte 4) Wat heb je verkeerd gedaan om platvoeten te krijgen?
[pantofg] (score -5, diepte 1) Bizar, hoe komt dat? Overgewicht? Niet bewegen?
[panwavf] (score -6, diepte 1 OP) Nee draag sinds m’n 10e de zelfde

=== THREAD 1ns4dst ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-27  SCORE: 14  REACTIES: 48
TITEL: Best shoes for plantar fasciitis for women?
POST (source_id=post):
Hi everyone. I always find this subreddit super helpful. As someone dealing with Plantar fasciitis, I wanted to hear about your experiences with footwear. What shoes have you found to be really best for women with plantar fasciitis?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ngjbatw] (score 9, diepte 0) Brooks have worked well for me, but I replace the insoles
[ngjsuup] (score 8, diepte 0) Oofos slides for indoors
[ngjhry2] (score 7, diepte 0) Hoka Bondi or Brooks Ghost Max SE (these have a rocker♥️) are what I wear after multiple surgeries on both feet.
[ngjdwzu] (score 5, diepte 0) Vionic, Aetrex and Asics
[ngkd6yh] (score 4, diepte 2) I also use brooks and add powerstep bridge insoles
[ngjbcmb] (score 4, diepte 0) 1. Athletic shoes, neutral, supportive with room for arch support and wide toe box. Preferably black. 40% time. Bonus points if they look dressier than they are.

2. Birkenstock or other cushioned casual sandal for at home. 40% time

3. For occasional dressy events, I can wear a flat heeled, wide, laced boot that will accommodate my arch support. 20% time. I also have one pair of professional dance shoes with 1 inch heal and definite arch that are extremely supportive. (I don't dance.)

For work, I alternate between 1,3 and haunt Nordstrom Rack for the random perfect pair. Most of what I am wearing now is dressy pants.
[ngkjtw9] (score 4, diepte 0) Dress and work shoes: Vionic. House slides: HOKA slides are heaven. Athletic shoes: Hoka.

I can tolerate my Taos sneakers for a day but not multiple days in a row. 

Sadly, Birks and Docs do not work for me at all. I have a pair of Sketches sandals that are ok for short periods.
[ngjbf4y] (score 3, diepte 1 OP) Thanks..did you try any other shoes beside brooks?
[ngjgqhs] (score 3, diepte 1) Which insoles do you use?
[ngjqmfx] (score 3, diepte 0) Doc Martens
[ngjvx2o] (score 3, diepte 0) Brooks
[ngka1ji] (score 3, diepte 0) The best luck I’ve had is Brooks and New Balance - gotta have a wide toe box so your toes can splay. I’ve had to replace the insoles with special PF ones
[ngjbqam] (score 2, diepte 1 OP) Sorry for my ignorance as English is not my first language,  what do you mean by dress pants here?
[ngjleuz] (score 2, diepte 2) No sorry necessary, I was unclear. I will try again. 

I classify pants based on how I wear them. So casual can be pants I wear around the house, go to the market, do gardening. At a casual workplace you can still wear jeans and some casual pants, but at a professional workplace I would never wear jeans, rather pants that have more style and look more formal. Some women think only dresses for professional workplace, however, I am more comfortable in pants, hence my use of the term "dress" pants for more professional look when I dress up.
[ngjlmwf] (score 2, diepte 3 OP) Thanks
[ngjlca3] (score 2, diepte 2) Idk your tastes lol go check them out for yourself! Personally my dr said I should look for certain features due to my extreme over pronation. Ask yours what you should look for in a shoe if they didn’t tell you already.
[ngjl7au] (score 2, diepte 0) I like Altra for long walks, but they wear out fairly quickly. And walking on worn out soles has threatened to bring back PF every time for me.
[ngjuhov] (score 2, diepte 1) I also like the Altra lone peak. Flat, room for full toe spread.
[ngjmy9m] (score 2, diepte 0) I like Sketchers, Birkenstock and some anatomic clogs I buy in pharmacy (I’m from EU)
[ngl4g7c] (score 2, diepte 1) Seems like Skechers is now 90% slip on with decorative laces..I need real laces because sometimes I want them loser or tighter.
[ngstf4f] (score 2, diepte 1) really??
[nr10cwg] (score 2, diepte 9) In my case it's mostly just that my toes really hurt in narrower toe boxes, but the back of my foot isn't wide.
[ngkk65w] (score 2, diepte 0) I wear new balance and vionic
[ngkmb6n] (score 2, diepte 0) Brooks … adrenaline
[ngkprt1] (score 2, diepte 0) I use Vionic recovery slides at home. I also have Oofo slides which I did not like at first but now I find them comfy without bothering my PF. They do tend to make a squishy sound which can be a bit annoying. I just wear in the house. I tried Brooks Adrenaline sneakers but sadly no go for me. Same with Birkenstock's. I forget the name of the Birky sandal. Both of those killed my feet. Both of those purchases were sadly expensive mistakes that I could not return. There are many people here though that have found them to be very helpful. Not too long ago I bought Hoka Bondi 9 white sneakers and so far so good with those. I am in the market for a closed leather shoe. Bought a pair from Aetrex that reminds me of Clarks. I'm so annoyed because my toes come right up to the front of the shoe so I will have to return. The next size is 10-10.5. On the fence if I want to try that size. I feel like those would be too big. I did also purchase insoles from Aetrex and those are pretty good. 

One thing I will agree with another person on is having a wider toe box. At least for me, I did not realize how cramped my toes felt until I wore my Hokas one day and then went back to Skechers the next day, a shoe that I never felt my toes were squooshed before, and man felt the difference immediately!
[ngsvjsm] (score 1, diepte 2) I had tried on a lot of other shoes, Dansko and others I don’t remember.  But for about 5 years I’ve been wearing brooks.  I also got rid of my house slippers and bought a pair of casual slip ons with a thicker sole to wear around the house. My current insoles are the PF ones from Profoot, but have also used Dr scholls. I’ll add that for me the key was the shoes and correcting my pelvic tilt.
[o441x9j] (score 1, diepte 3) Did you like dansko
[ngsvofb] (score 1, diepte 2) Ptofoot or Dr scholls for PF
[ngu33wp] (score 1, diepte 1) Which brooks ones? I have ghost max 2 and they made the problem so much worse🙃
[ngvw6n7] (score 1, diepte 1) number 1
[ngjbx90] (score 1, diepte 0 OP) @wifeakatheboss Also how do you find birkenstocks for PF?
[ngjymlv] (score 1, diepte 1) I’m not the person you tagged, but I will say my Birkenstocks are my default everyday sandals. I get the regular sole ones (not the soft sole) and they don’t cause my PF to flare up at all!
[ngn35f9] (score 1, diepte 2) Same I wear Birkenstocks when not wearing my Oofos or insoles. They have good support.
[ngjj4st] (score 1, diepte 1 OP) Thanks. Any soecific model?
[ngjlgi3] (score 1, diepte 3 OP) Thank you
[ngjh56p] (score 1, diepte 0) There was a [post](https://old.reddit.com/r/PlantarFasciitis/comments/1nrsm88/shoe_matrix/) this morning about shoes that were rated best for PF. U/ChirsF

I asked about Dansko Paisley Waterproof which is the shoe I wear. He included a  rating for me.
[ngjhzyr] (score 1, diepte 1 OP) Thank you so much for mentioning that post. But it seemed like chatgpt generated post. I wanted to hear the real experiences
[ngji2vf] (score 1, diepte 1 OP) Thank you for sharing
[ofp7nli] (score 1, diepte 1) Hokas hurt my feet and ankles after a few weeks of use
[ngjldd9] (score 1, diepte 1 OP) Thank you for sharing
[ngmti9h] (score 1, diepte 2) I have Uno model, it’s with laces, I have white and beige colour. But yeah I see the slip on models are quite popular lately….
[ngthmq7] (score 1, diepte 2) Yes they caused me the least pain and my pedorthist said she likes them too. I think having the ankle support helped.
[ngn8y0w] (score 1, diepte 1) Which models have a wide toe box?
[nq457w7] (score 1, diepte 2) My podiatrist suggested brooks ghost 15 are good and have good arch support
[nq5yj6z] (score 1, diepte 3) The toe box doesn't look very wide to me.
[nr0u8xf] (score 1, diepte 4) No toe box not especially wide, I think it is maybe normal width but definitely not wide. I have got narrow feet so I might be different to you. There may be other brooks with a wider toe box
[nr0ued8] (score 1, diepte 5) My question was specifically about a wide toe box, that's why I was confused.
[nr0vkyg] (score 1, diepte 6) Sorry my brain is not the best at reading the question 🤦‍♀️ it often skips parts of the sentence. I hope you find some that will be good for you with wide toe box. I had heard good things about the Hoka runners having arch support but have not tried them. The Gaviota5 had a wide toe box. Maybe worth looking at
[nr0yt78] (score 1, diepte 7) I don't need wide shoes as such, just a wide toe box. I was just replying to a comment suggesting that wide toe box versions exist, to find out which ones.
[nr0yzw8] (score 1, diepte 8) I have seen quite a few posts where people have said that trying wide toe box shoes has helped their PF - letting toes stretch out I think. I have not tried this but I guess it could be worth a shot 🤷‍♀️ honestly I would probably try anything at this point to make it go away
[nr10ujc] (score 1, diepte 10) Oh, maybe you could maybe look at shoes one size up and putting in some of those those inner soles / orthotics that are 3/4 length. 


I have some work shoes that were pretty spacey (about one size too big so I can put my orthotics in) but are too narrow on my toes when my orthotics are in them so I have ordered some 3/4 ones online to see if they can give my feet support and then I will still get more toe space. My heel is really narrow but my orthotics take up space around it so that seems to be working out alright just want more space around the toes in that one pair of shoes. Used to wear that pair of boots to work all the time before PF and orthotics they were comfortable :( 

Not really sure if this is ideal tho since it’s not providing support all the way along the foot only like part way but I can let you know how they go when they arrive 🤷‍♀️
[nr14jug] (score 1, diepte 11) No, it's ok, there are shoes with wide toe boxes, was just looking for more options
[nr10xlb] (score 1, diepte 10) Narrow heel and needing width around toes is difficult I’m sorry :( narrow heel is annoying enough for so many shoes.
[ngkhvsg] (score 1, diepte 0) Podiatrist recommended ASICS Gel Kayano, and they've been great (I added an arch insert, but that depends on your particular feet)
[ngktavn] (score 1, diepte 0) Hoka
[ngkxchk] (score 1, diepte 0) Brooks Adrenaline!!
[ngl2ryb] (score 1, diepte 0) Birkenstocks
[ngl4oqw] (score 1, diepte 0) Skechers Arch Fit works for me. And I partnered it with soft cotton socks (I don't know where you from but just link it here for reference - . I'm from the Philippines, btw.). Went to Singapore last week and didn't hurt so bad.
[ngl4qdu] (score 1, diepte 0) I wear nothing but Kuru Kinetics.  My wife wears Kuru as well but I don’t know the model.
[ngmqkw4] (score 1, diepte 0) Oncloud, brooks, just add inserts
[ngn7b3x] (score 1, diepte 0) I have tried many brands, but KURU work best for me. I have the KURU Quantam 2 for my sneakers and their slides for around the house. I tried oofos slides and they are comfy, but I found the heel portion sits too low and would aggravate my PF more. I also have come to realize that not all PF is the same for everyone, so you have to try different brands for yourself and see what works for your foot (make sure they have easy return policies).
[ngndumj] (score 1, diepte 0) Try this list. 


| Brand | Model | Price Range | Insert-Free Score | Insert-Enhanced Score | Shoe Type |
|---|---|---:|---:|---:|---|
| **Orthofeet** | **Lava Stretch (Men’s)** | $149–$169 | **9.5** | **9.7** 🟢 | Casual |
| **Hoka** | **Bondi 9** | $180 | **9.2** | **9.5** 🟢 | Casual |
| New Balance | 928v3 | $150–$170 | 9.2 | 9.5 🟢 | Casual |
| Drew Shoes | Navigator II | $150 | 9.1 | 9.4 🟢 | Casual |
| Hoka | Gaviota 5 | $175 | 9.1 | 9.4 🟢 | Casual |
| **Hoka** | **Bondi 8** | $180 | **9.0** | **9.4** 🟢 | Casual |
| Nike | ZoomX Invincible Run Flyknit 3 | $200 | 9.0 | 9.4 🟢 | Casual |
| ASICS | Gel‑Nimbus 26 | $160 | 9.0 | 9.3 🟢 | Casual |
| Orthofeet | Edge Runner | $159 | 9.0 | 9.3 🟢 | Casual |
| New Balance | 1540v3 | $165–$180 | **9.0** | **9.3** 🟢 | Casual |
| Birkenstock | Arizona Soft Footbed | $130–$145 | **9.0** | **9.3** 🟢 | Casual |
| Saucony | Triumph 23 | $150 | 9.0 | 9.3 🟢 | Casual |
| Adidas | Ultraboost 22 | $180 | 9.0 | 9.3 🟢 | Casual |
| Dr. Comfort | Refresh Athletic | $130 | 9.0 | 9.3 🟢 | Casual |
| Drew Shoes | Walker II | $145 | 9.0 | 9.3 🟢 | Casual |
| Vionic | Brisk Miles | $120 | 9.0 | 9.3 🟢 | Casual |
| *Apex* | *Gramercy Oxford* | $200 | *9.0* | *9.3* 🟢 | *Dress* |
| Vionic | Walker Classic | $120–$140 | **9.0** | 9.2 | Casual |
| New Balance | 990v4 | $185–$200 | 8.9 | 9.2 | Casual |
| Saucony | Ride 18 | $140 | 8.9 | 9.2 | Casual |
| Altra | Olympus 5 | $150 | 8.9 | 9.2 | Casual |
| Nike | React Infinity Run 3 | $160 | 8.9 | 9.2 | Casual |
| SAS | Simple Health | $140 | 8.9 | 9.2 | Casual |
| Birkenstock | Boston Clog | $130–$150 | 8.9 | 9.1 | Casual |
| Brooks | Ghost Max 3 | $160 | 8.8 | 9.2 🟢 | Casual |
| Brooks | Adrenaline GTS | $140–$160 | 8.8 | 9.1 | Casual |
| New Balance | Fresh Foam X 1080 v12 | $150–$170 | 8.8 | 9.1 | Casual |
| ASICS | Gel‑Kayano 33 | $170 | 8.8 | 9.1 | Casual |
| *Aetrex* | *Maxwell Oxford* | $150 | *8.8* | *9.1* | *Dress* |
| Birkenstock | Milano Soft Footbed | $140–$155 | 8.8 | 9.1 | Casual |
| New Balance | 860 (latest) | $140–$160 | 8.8 | 9.1 | Casual |
| Propet | Stability Walker | $95 | 8.8 | 9.1 | Casual |
| Kuru | Triple Max Ion | $160–$180 | 8.8 | 9.0 | Running/Trainer |
| Aetrex | Carter | $130 | 8.7 | 9.1 | Casual |
| New Balance | Fresh Foam X 1080 v10 | $140–$160 | 8.7 | 9.1 | Casual |
| Brooks | Glycerin | $150–$160 | 8.7 | 9.0 | Casual |
| Altra | Paradigm 7 | $160 | 8.7 | 9.0 | Casual |
| Saucony | Peregrine 15 | $150 | 8.7 | 9.0 | Casual |
| Nike | Vomero Plus 18 | $150 | 8.7 | 9.0 | Casual |
| Brooks | Ghost Max 2* | $160 | 8.7 | 9.0 | Casual |
| On Running | Cloudmonster | $160 | 8.7 | 9.0 | Casual |
| ASICS | Gel‑Cumulus 27 | $140 | 8.7 | 9.0 | Casual |
| Adidas | Solar Glide 6 | $140 | 8.7 | 9.0 | Casual |
| Reebok | Work & Cushion 4.0 | $90 | 8.7 | 9.0 | Casual |
| Apis | Mt. Emey 9704 | $170 | 8.7 | 9.0 | Casual |
| Birkenstock | Gizeh Soft Footbed | $130–$140 | 8.7 | 9.0 | Casual |
| Hoka | Clifton 10 | $150–$160 | 8.7 | 9.0 | Casual |
| Hoka | Arahi | $140–$150 | 8.7 | 9.0 | Casual |
| Nike | Pegasus | $120–$140 | 8.7 | 9.0 | Casual |
| On Running | Cloudace | $200 | 8.7 | 9.0 | Casual |
| Kuru | Triple Max (standard) | $150–$170 | 8.7 | 8.9 | Running/Trainer |
| Aetrex | Jefferson Traveler | $140 | 8.6 | 9.0 | Casual |
| Anodyne | 230 Runner | $150 | 8.6 | 9.0 | Casual |
| Saucony | Endorphin Pro 5 | $225 | 8.6 | 9.0 | Casual |
| New Balance | Fresh Foam X 880 v13 | $140–$160 | 8.6 | 9.0 | Casual |
| New Balance | Fresh Foam X Roav v1 | $100–$120 | 8.6 | 9.0 | Casual |
| Birkenstock | Zermatt Wool Slipper | $100–$120 | 8.6 | 9.0 | Casual |
| Skechers | Arch Fit (various styles) | $75–$100 | 8.6 | 9.0 | Casual/Walking |
| Saucony | Guide 18 | $130 | 8.6 | 8.9 | Casual |
| Altra | Lone Peak 7 | $150 | 8.6 | 8.9 | Casual |
| ASICS | GT‑2000 14 | $120 | 8.6 | 8.9 | Casual |
| On Running | Cloud 5 | $140 | 8.6 | 8.9 | Casual |
| Nike | Infinity RN 4 | $150 | 8.6 | 8.9 | Casual |
| Propet | Slip‑On Sneaker | $85 | 8.6 | 8.9 | Casual |
| New Balance | Fresh Foam X 880 v12 | $130–$150 | 8.5 | 8.9 | Casual |
| Saucony | Endorphin Speed 5 | $200 | 8.5 | 8.8 | Casual |
| Altra | Escalante 3 | $140 | 8.5 | 8.8 | Casual |
| ASICS | GT‑1000 14 | $110 | 8.5 | 8.8 | Casual |
| Adidas | Terrex Agravic | $150 | 8.5 | 8.8 | Casual |
| Adidas | Cloudfoam Pure | $60 | 8.5 | 8.8 | Casual |
| Reebok | Dynamic (Everyday) | $110 | 8.5 | 8.8 | Casual |
| Reebok | Nano X3 | $120 | 8.5 | 8.8 | Casual |
| Anodyne | Merino Slip‑On | $130 | 8.5 | 8.8 | Casual |
[nh07l2b] (score 1, diepte 1) Where did you find this list?
[nh2u299] (score 1, diepte 2) I made it over a week with ai
[ngnf4h4] (score 1, diepte 0) At home I wear ooofos recover slides and they have done wonders for me. Hokas helped sometimes but they get worn out fast. I’m on the same journey as you
[ngnyin8] (score 1, diepte 0) ASICS Kayano!
[nmbjiwe] (score 1, diepte 1) 31 or 32?
[ngr13v9] (score 1, diepte 0) Hokas bondi 8 or Cliftons. Totally changed the game for me
[ngrds0u] (score 1, diepte 0) I’ve been wondering the same… I work in retail and have tried puma softfoam, asics versablast both didn’t work. I now have New Balance 680 and they work while walking. Standing is a whole other matter. I also have Hoka Arahi 7s that I just bought. I haven’t tried them yet. Anyone know how those feel or work? I’m open to suggestions too.
[nh4gcqv] (score 1, diepte 1) I have some Hoka Clifton’s that are pretty comfortable, but the best shoes I’ve found for standing are Brooks Glycerin 22. I sing in a local chorus and have these in black, and they really worked well this past weekend. Very cushy and my heel didn’t hurt. I have a white pair with colors that I wear for walking around and standing. I also have Danskos that I like for standing, but my feet will go to sleep sometimes. I wear them as my daily shoes in the fall and winter, and go to Brooks in the spring and summer, along with my Dansko and Taos sandals. Hope this helps.
[ngsh3iv] (score 1, diepte 0) HOKA Ora recovery slide 2 have been a life changer for me. Firm in the arch, but a bit squishy in the heel. I can't find them anywhere but will try the recovery slide # 3 when these wear out.
[ngshogk] (score 1, diepte 1 OP) Thank you for sharing
[nguytq5] (score 1, diepte 0) https://preview.redd.it/tz5deof305sf1.jpeg?width=3024&format=pjpg&auto=webp&s=5e5e53ccdfe5f82ef8e77ed825890c957b2a5da0

My new Asics! Plantar fasciitis started getting much better when I started wearing these, but I also started wearing custom orthotics that I got from the podiatrist office at the same time so I'm not sure which one did the trick! My podiatrist said custom orthotics help a lot of people. I'm so grateful!
[nmbjn4t] (score 1, diepte 1) Which asics are these? Kayano 32?
[ngyg0ze] (score 1, diepte 0) Hoka, Powerstep insoles, and Heel That Pain heel cups worked wonders for me.
[nh3o003] (score 1, diepte 0) Just go to a store and try a bunch on. Best way to figure out what works for you. I will say however that I find Brooks to be quite a good brand.
[nj6ho5c] (score 1, diepte 0) I wear Skechers arch-fit shoes and nothing else is as comfortable for me (except maybe Vionic, but it's been a while since I owned a pair)
[nr0ue24] (score 1, diepte 0) I have just ordered some Archie’s slides (podiatrist told me to get some for walking around inside instead of bare feet to give some arch support)- I plan to use them inside and at beach etc in summer. They have not arrived yet but I will let you know if they are good

