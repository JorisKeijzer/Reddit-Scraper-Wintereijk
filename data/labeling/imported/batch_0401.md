# Label-batch batch_0401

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
Schrijf het resultaat naar `batch_0401.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 11pjf95, 1xshqba, 1pqkuo8, 1nji7yk, 1opczfk, 1om16lt).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 11pjf95 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2023-03-12  SCORE: 18  REACTIES: 31
TITEL: Pain where foot meets leg?
POST (source_id=post):
No injuries but this has been going on for a few week now and trying to see if this is a new Fibro pain anyone else has had or something else.

I’ve been getting a lot of aches around where the leg connects to the foot. Sometimes it’s near the ankle, sometimes it’s on the top right of the joint as if it’s along a tendon, sometimes it’s the bottom front of the shin. They feel rather superficial and isn’t a pins and needle kind of pain, but instead a small annoying ache pain like a surface level muscle ache, but dang are they annoying.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jbyateq] (score 5, diepte 0) Has it been acting up with the rain or other weather? The fact that it’s moving and it’s “pins and needles” tells me it might be nerve pain and not due to an injury, but keep a journal about it just in case there is a pattern. My usual aches and pains are my feet and Neck/upper back, and legs. But when it rains I feel it in my shoulder/elbow/ankles/hands… it’s a totally different sensation, more like pins and needles and it also feels like there is pressure from the inside going out.
[jbyb8k0] (score 4, diepte 1 OP) It isn’t a pins and needles, and realized I used the southern slang “aren’t” above so will update that. It’s also not acting up from the weather form what I can tell. It’s like a pressed on a bruise kinda ache or light muscle ache in a single spot often times that moves if that makes sense.
[jbyipdi] (score 4, diepte 0) I know I've been having awful leg/ankle/foot pain that feels like my muscles are sore and I get fiery flare ups in my nerves. It gets worse when I run out of my calcium supplements I've noticed. Magnesium and fish oil have been helping me too. I'm not really sure what else helps or hurts me, I would get it checked out if possible just in case it isn't fibromyalgia.
[jbyqen5] (score 3, diepte 2) Probably my issue responding right when I woke up! I just read what a wanted to read. LoL. But I stand by my opinion because the pain moves all over, it sounds like FM. I’d still wouldn’t just dismiss it like it’s nothing, but it doesn’t sound like you are ignoring an injury or anything. If it doesn’t go away in a week, or it gets worse or it stays in one place, I’d go see a doctor.
[jbykthj] (score 3, diepte 0) I’ve had the same thing for three weeks. Thought it may be a stress fracture. The good news is my doctor said it’s nothing and my perception of pain is incorrect.
[jbykx0y] (score 3, diepte 1 OP) Sounds about right for us firbo people.
[jbzcdxa] (score 3, diepte 3 OP) Yeah, I’m to the point I hate going to the doctor to ask about something. And to make things worse, I’m a healthcare employee so I work with many of the people at one point or another. Makes things awkward sometimes.
[jc2ubqv] (score 2, diepte 2) Don't apologize for your slang. Hey " y'all, just because we say aren't,  we ain't illiterate " 😉
[jc2uurv] (score 2, diepte 3 OP) I’ll agree with that 😂🙂
[jbyl042] (score 2, diepte 2) 110%
[jbyyv5t] (score 2, diepte 2) That’s the heart of fibromyalgia, hyperalgesia, where we feel pain more so than we should be.
[jbz2g0y] (score 2, diepte 0) I have similar pain in that area and mentioned it to my doctors, they just ignored me.
[jbz40bp] (score 2, diepte 1 OP) Don’t you love when they do that? They brush off concerns a lot
[jbzpkdy] (score 2, diepte 1 OP) I’ll keep that in mind. I’m starting to go back to the gym next week after falling off post vacation last year so maybe that will help
[jbzxita] (score 2, diepte 0) It happens to me on occasion if I cross my legs at the ankle while lying down. It usually goes away after I rub the muscles in that area.
[jc2w608] (score 2, diepte 1 OP) I may check on an X-ray. My employer pays for everything 100% besides a copay as long as the service is at one of their facilities. Can’t complain with that.
[jby95pf] (score 1, diepte 0) See an orthopedic specialist and a podiatrist
[jby9oyl] (score 1, diepte 1 OP) So are you suggesting it’s something other than a Firbo symptom? Let’s themselves are my hotspot for them.
[jbyddv4] (score 1, diepte 2) It could be. There are foot problems associated with Fibromyalgia.  Not everything is Fibromyalgia.
[jbyohw6] (score 1, diepte 0) Is it on leg only or both?
[jbyt5gn] (score 1, diepte 1 OP) One leg atm. Other is too busy with muscle squirming to bother aching there I guess lol
[jbysvmd] (score 1, diepte 0) I have fibro and I get this just from wearing any type of shoe that touches/presses against that area while walking or moving my feet a certain way. I only wear slipper style shoes now because of it.
[jbytg8a] (score 1, diepte 1 OP) Hmm, hadn’t thought of anything pressing. But that leads me to think I guess it could also be due to using a foot rest and my feet being bent up when working at my PC
[jbyyq2w] (score 1, diepte 0) I get that, a lot times I get that nasty soreness felt in the depths of my ankle. I have to ride it out most of the time.
[jbzc60n] (score 1, diepte 2) Especially once you are labeled as having fibromyalgia. Then any new pain is completely ignored.
[jbzbnpc] (score 1, diepte 0) I get the same pain in the same area, but on an ankle I broke 3 years ago. In my case, the tendon gets inflamed. Massaging the muscle connected to the tendon often reveals a trigger point. Long term, strengthening the muscles seems to be the best treatment.
[jbzm09d] (score 1, diepte 0) I've been dealing with something similar. Feel like it might be tendonitis
[jbzuh62] (score 1, diepte 0) I have it on the side of my calves and its usually allodynia type pain but also sears to the bone. Fibro is. So fun.
[jc0r69h] (score 1, diepte 0) I have pain there, but also extending up my shins. They are bumpy under the skin. Feels gross!
[jc2vngl] (score 1, diepte 0) I have the same problem. I still think Fibromyalgia also weakens tendons &amp; ligaments. On the top of my foot, right before my ankle, I have a marble sized hard bump. And I have a higher arch on that foot. It's almost like the higher arch pushed my bones up in that spot. It's not a Baker's Cyst. It's hard, not soft. But when the bones pushed up, it stretched the tendon over that spot. I just had   a total knee replacement done last year so I don't feel like doing anything else yet. But if you have good insurance or can afford it, get it X Ray'd &amp; have it ckecked out.
[jc2ydn5] (score 1, diepte 2) That sounds really great ! What I always practiced is if it's a new pain/symptom &amp; I can afford it, get it checked out. It's better to be safe than sorry. And if you ever need to apply for disability either through work or government, you'll have proof of your problems &amp; when they started.

=== THREAD 1xshqba ===
SUBREDDIT: r/nederlands
DATUM: 2026-11-10  SCORE: 6  REACTIES: 31
TITEL: last van koude handen en voeten, meer mensen?
POST (source_id=post):
Hoi allemaal!

Ik heb de afgelopen dagen ontzettend veel last van koude handen en voeten. Ik zit momenteel gewoon op mijn werk, maar mijn handen zijn zó koud dat ik er helemaal gek van word.

Zijn er meer mensen die hier last van hebben, vooral nu het kouder wordt? Of is dit iets waar ik me zorgen over moet maken?

Ik ben van mezelf best hypochondrisch aangelegd, dus ik maak me al snel druk dat er iets mis is. Tegelijkertijd vraag ik me af of het verstandig is om eens bloed te laten prikken, bijvoorbeeld om te kijken of ik ergens een tekort aan heb. Ijzer ofzo. 

Heeft iemand dit ook (gehad)? En wat hielp bij jullie? Zijn jullie hiervoor weleens naar de huisarts geweest?

Alle ervaringen en tips zijn welkom.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sf14eqp6z50] (score 20, diepte 0) Is normaal met het koude weer, je bloed gaat dichter op belangrijkere organen zitten om die te beschermen tegen de kou. Dat zijn dus niet je handen en voeten. Daarbij zijn dat meestal de minst bedekte stukken van je lichaam in herfst/winterweer
[19sf3a2vyvecl] (score 9, diepte 0) Ik denk dat je langer dan 40 minuten hebt stilgezeten. Je moet elke 40 minuten ff van je stoel af. Ook beter voor je nek rug en je heupen
[19sf1s4enygrp] (score 8, diepte 0) Verschillende factoren bepalen of je je 'zorgen' moet maken:

- ben je regelmatig fysiek actief?
- eet je voldoende?
- supplementeer je vitamine D (aan te raden tenzij je voldoende buiten komt)?
- bloed je meer dan gemiddeld tijdens je menstruatie (ik neem aan dat je een vrouw bent)?
- krijg je voldoende ijzer binnen (plantaardige bronnen+ vitamine C of rood vlees)?
- zit je in een leeftijdsgroep/levensstijlcategorie waar je je zorgen moet maken over bloeddruk (en daarmee circulatie) problemen? 
- is er een familiegeschiedenis waardoor je je zorgen moet maken? 
- heb je dit voorgaande jaren ook gehad? 

Hoewel ik de behoefte snap om na te gaan waarom iets verandert, is het belangrijk om je levensstijl te prioriteren, in plaats van concrete defecten te gaan zoeken. Ik sympatiseer met dwanggedachten, gelukkig in beperkte mate, maar ernaar handelen geeft een vals gevoel van controle. Er zullen altijd dingen veranderen in je lichaam. Een gezonde levensstijl als basis is het beste fundament om daadwerkelijke problemen te leren herkennen.
[19sf1davlpobl] (score 5, diepte 2) Vernauwing van de bloedvaten
[19sf1atz0kciq] (score 3, diepte 1) Als in, als je buiten ging staan om te roken kreeg je koude handen? haha
[19sf1gfne6nvl] (score 3, diepte 3) Vergeet toch best vaak de /s
[19sf1dujv67vp] (score 3, diepte 0) Het is gewoon kouder, dat kan ook de reden zijn. Ijzertekort of vitamine B12-tekort zou kunnen, je kan het altijd laten checken. Vitamine B12 zou je sowieso kunnen bijslikken, dit is een vitamine waar je niet voorzichtig hoeft te zijn of je te veel binnenkrijgt.
[19sf1n0hruc80] (score 3, diepte 0) Bij koude handen zou je van die handschoenen zonder vingertoppen kunnen dragen. Of compressie handschoenen. Die zijn bedoeld om warmte vast te houden.
[19sf2pelujckk] (score 3, diepte 2) Klinkt als een voldoende actieve levensstijl, als je ook voldoende eet. Wat ik je verder nog kan aanraden is thermokleding, zeker op dagen dat je veel stilzit. Dat kan wel helpen met je temperatuurregulatie.

1000mg vitamine C is volledig onnodig tenzij je ziek bent overigens. Vraag maar na bij je huisarts. Ijzertekort komt minder vaak voor bij mannen dan vrouwen. 

Mocht het niet bijtrekken kan je altijd eens een keer een afspraak maken bij de huisarts. Ik heb dan ook het geluk dat mijn huisarts wel prikenthousiast is. Ik probeer wel te zorgen dat ik daar geen overdadig misbruik van maak door wekelijks voor de deur te staan. 

Eindstand is het waarschijnlijk niets serieus, maar als jij vermoed dat het samenhangt met hypochondrische klachten, dan is de huisarts sowieso iemand waar je even langs moet. Het internet kan namelijk niet inschatten of je hypochonder bent of dat je iets mankeert.
[19sf15dv7jioz] (score 2, diepte 1 OP) Nooit zo overna gedacht. Goeie, tis ook wel 3 graden nu haha
[19sf1tbl9ihyd] (score 2, diepte 3 OP) Ja same, bizar he
[19sf24cm80hgh] (score 2, diepte 3 OP) haha dat is een tijdje terug.
[19sf1idb48wv8] (score 2, diepte 0) Dat heb ik altijd. Afgezien van handen warmen aan koppen thee kan je er niet veel tegen doen op kantoor.
[19sf1vp8178mb] (score 2, diepte 0) Wollen sokken, vingerloze handschoenen en Stoov Stoons Handwarmers redden me zodra het kouder wordt. Voor de Stoons had ik Ocoopa handwarmers, maar ik ben gek op de Stoons!
[19sf576l56bfp] (score 2, diepte 0) Ik zou je [Falke Walkie Light](https://www.sokkendirect.nl/falke-walkie-light-unisex-wandelsokken-jeans/) sokken aanraden. Lekker dikke wollen sokken die lang meegaan.

Ook thermo-ondergoed. Hema heeft nu [een goede aanbieding](https://www.hema.nl/heren/ondergoed/thermokleding/heren-thermo-sportlegging-zwart-19108920BLACK.html) van fijnzittend thermo-ondergoed.

Wanneer je buiten bent: goede handschoenen dragen. Ik gebruik leren handschoenen die al 10 jaar meegaan.

Verder genoeg bewegen. Minstens een paar keer per week joggen of naar de sportschool. Elke dag genoeg afwisselen tussen zitten en lopen.
[19sf1bko7zqle] (score 1, diepte 2) Ja vanochtend weer moeten krabben, heb nu al wel weer zin in de zomer
[19sf17fnwas0x] (score 1, diepte 0) Ik had er vroeger veel last van toen ik nog nicotine gebruikte. Dus als je een roker/vaper bent kan het daar aan liggen
[19sf1wv2p7exv] (score 1, diepte 2) Nee toen ik rookte mocht dat gewoon nog binnen op de werkplek 😁
[19sf1asao0ns0] (score 1, diepte 0) Ja, heb ik ook. Het helpt ook niet dat oppervlakten als buro's en tafels ook koud zijn.
[19sf8gp353n1c] (score 1, diepte 1) Jawel, warmere kleding aan doen.  Je handen (en voeten) zijn ook de radiatoren van je lichaam.  Als je lichaam warm wordt (warme kleding) worden je handen ook vanzelf wel warm.  Dat in combinatie met een stukje lopen om die kop warme thee te halen, moet lukken.  Het enige wat ik op kantoor nooit warm krijg, zijn m'n voeten.  Ik doe wel eens m'n schoenen uit om dan op m'n voeten te zitten, omdat ze zo vreselijk koud zijn...  (wat natuurlijk weer niet handig is, als je even een nieuwe kop thee wilt halen...)

M'n handen wil ik ook nog wel eens opwarmen aan m'n nek (dus blote huid op blote huid)
[19sf1rhuxybmp] (score 1, diepte 0) Heb ook hetlzefde probleem, handen en voeten koud bijna voor bijna de hele dag. Ohja toen ik vanochtend de werkvloer binnenkwam was het nog 8 graden
[19sf22z51f142] (score 1, diepte 1 OP) Ik sport momenteel niet heel veel, loop wel dagelijks zeker 15.000 stappen dmv wandelen, in de weekend met uitschieters naar 20/25K stappen. Ik eet eerder veel dan weinig haha. Slik 3000IU Vitamine D per dag, ik ben geen vrouw dus geen menstruatie hahaha. Voldoende ijzer misschien niet.. ? Slik wel 1000mg vit c per dag (dit zijn ook gelijk alle supplementen die ik slik). Ik ben net 28 geworden. Familiegeschiedenis, mwah. Moeder van me oma is vroeg gestorven dmv kanker voor de rest eigenlijk niks raars binnen hele fam. Voorgaande jaren idd ook, wel minder.
[19sf40mmbruxs] (score 1, diepte 0) Misschien een bijwerking van medicatie? Mijn bloeddruk verlagers zorgen hier voor.
[19sf7vtbe85lw] (score 1, diepte 1 OP) Gebruik geen medicatie eigenlijk
[19sf647zcw1np] (score 1, diepte 0) Zet eens een kacheltje bij je voeten neer. Warme voeten = warm lichaam.
[19sf8qhhw5469] (score 1, diepte 0) Wellicht ziekte van Raynaud?
[19sfe9r298wo4] (score 1, diepte 1) Hier dacht ik ook aan! Ik heb dat zelf en deze tijd van het jaar heb ik er extreem last van. 

Waar ik achter ben gekomen: je moet je niet alleen warm aankleden, maar ook warm in de kleding gaan. Als ik met koude voeten in pantoffels ga, worden mijn voeten nooit meer warm. Als ik eerst mijn voeten warm maak en ze vervolgens in pantoffels doe, blijven ze de hele avond warm.

Voldoende bewegen helpt wel, en voldoende eten ook. Het motortje moet warm blijven, want je “uitsteeksels” worden vaak als eerste koud. 

Ga ook voor goede kwaliteit kleding; echt wol bijv.
[19sfzljvnrbz4] (score 1, diepte 2) Yep! Vaatverwijdende medicatie kan ook iets helpen. Sinds ik dat gebruik geen aanvallen meer; helaas nog wel de paarsige handen!

Ik ervaar nul bijwerkingen, maar anderen reageren heftig. Je kan het eens aan de huisarts vragen.
[19sf9wzv4vtr4] (score 1, diepte 0) Ik zit nu te werken in een kamer waar het 11 C is en mijn handen zijn koud. Dat is geen probleem maar ik ga straks eten klaarmaken, groenten snijden etc, en als je kracht gaat zetten ook al is dat niet veel kracht, dan kunnen er problemen ontstaan zoals pijnlijke opgezwollen vingers.

Ik zet dan een grote pan met warm water op en ik warm daarin mijn handen op voordat ik ga snijden, want ik heb geen warmwaterkraan in de keuken.
[19sfgmnsvkuw3] (score 1, diepte 0) Heb het als het ergens tocht/airco aan staat. Die luchtstroom daar wordt ik onwijs koud van. Misschien is dat bij jou ook ergnes het geval
[19sfhh6p9z04l] (score 1, diepte 0) Vanaf oktober gaan mijn handen in winterstand.  
Heb behoorlijk veel last van winterhanden.

Draag binnen artrosehandschoenen en buiten standaard normale handschoenen. Hiermee stel ik de winterhanden enigszins uit, maar met deze kou helpt vrij weinig.
[19sf1wxfgrdcx] (score 0, diepte 0) Lijkt me normaal voor de tijd van het jaar. Vingerloze handschoenen en warme sokken helpen! Regelmatig een stukje lopen etc helpt ook.

=== THREAD 1pqkuo8 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2025-12-19  SCORE: 0  REACTIES: 31
TITEL: Steht ihr auf Füße ?
POST (source_id=post):
Meine Frau ist eigentlich sehr devot und schüchtern, aber wenn ich ihre Füße massiere, lecke und streichle, dann fängt sie fahrt an… wie kann ich ihre Füße mehr verehren?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nuuwf9h] (score 29, diepte 0) Ich stehe jeden Tag auf meinen 2 Füßen. Hände wäre zu anstrengend.
[nuux7kh] (score 8, diepte 0) Frag halt deine Frau?

Wenn du ihre Füße schon im Mund hast kannst du ja wohl auch fragen was sie noch gut findet.
[nuuwd8u] (score 6, diepte 0) Pediküre machen
[nuuwzje] (score 6, diepte 0) Tarantino?
[nuuxc2b] (score 5, diepte 0) gibt mir nix. so lange sie nicht stinken oder gelbe nägel haben, ist alles gut.
[nuuwgsx] (score 4, diepte 0) Nee, so gar nicht. Aber Frauen mögen meine Hände 😅
[nuuyj5i] (score 3, diepte 0) Vielleicht ist deine Frau nicht sehr devot, sondern ein Switch, wenn du unterwürfig wirst, wird sie halt dominant und umgekehrt. Ist doch ne schöne Abwechselung.
[nuuxh8o] (score 2, diepte 1) Hände sind ja auch die sekundären Geschlechtsteile des Mannes
[nuvfs6s] (score 2, diepte 1) ![gif](giphy|3o7TKMVOU6FriFAUfe)
[nuuyztr] (score 2, diepte 1) Man spricht nicht mit vollem Mund. Er sollte die füße raus nehmen bevor er fragt.
[nuuxcf9] (score 2, diepte 0) Ich hab einen Fussfetisch ja, kanns mir nicht erklären. Frag mal Herr Quentin Tarantino.

Gibt wohl die Theorie dass ahnsehnliche Füsse auch ein Zeichen guter Gesundheit und Körperpflege ist. Wer krank ist, hat sehr schnell unschöne Füsse, weil Füsse eine sehr spezielle Körperfunktion einnehmen, wofür grundsätzlich Organe zuständig sind, und zwar sind Füsse eine Art zusätzliche Niere/Leber. Da wird viel entgiftet usw.
[nuuxe1q] (score 2, diepte 0) Also mich machen Stummel auch nicht gerade an
[nuuy4sh] (score 2, diepte 0) Worauf soll ich sonst stehen ? Ohne die falle ich ja um.
[nuuyd1x] (score 2, diepte 0) Zwischen den Zehen lecken ist Gott!
[nuuz8ca] (score 2, diepte 0) nope
[nuv3phl] (score 2, diepte 0) Nein
[nuuz9rv] (score 1, diepte 2) Ich verstehe es trotzdem nicht.
[nuuwjv6] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[nuuyxdj] (score 1, diepte 1) Sollte man meinen :D
[nuuzcbs] (score 1, diepte 1) Weiß nicht :D ich bin sportlich, ernähre mich gesund und würde mich auch sonst als eher attraktiv beschreiben. Aber meine Füße sind Safe nicht schön:D als Dachdecker ist Hornhaut an den Füßen aber standard. Bin aber auch kein Fuß Typ, meine Ex hatte einen Fetisch dafür das man ihre Füße verehrt, aber ein Footjob war das höchste Gut was ich ertragen konnte
[nuv04dx] (score 1, diepte 2) Achso ich steh da eher auf gepflegte Füsse von Frauen, die von Männer sind mir komplett egal... frag mal Chatgpt der meint

* **Kulturelle Komponente:** In vielen Kulturen werden Füße (vor allem weibliche) mit Schönheit, Anmut, Sinnlichkeit und auch mit Status assoziiert (man denke an hochhackige Schuhe, Fußschmuck, das Fußbinden im historischen China). Sie können also kulturell stark aufgeladene Signale sein.
[nuv1don] (score 1, diepte 3) Ja Safe, mir ist kein anderes Beispiel als mir eingefallen :D beobachte Füße jetzt nicht so
[nuuyaun] (score 1, diepte 0) Wie in Zeichentrickfilmen Streichhölzer zwischen die Zehen klemmen und dann ...
[nuuyfnt] (score 1, diepte 0) Nice try, aber ich werde nicht zugeben, dass ich ein Verhältnis nit deiner Frau habe.
[nuv6ims] (score 1, diepte 0) Ja, unbedingt. Es müssen aber "schöne" Füße sein. Ich achte bei Frauen immer auf die Füße. Es gibt bildhübsche Frauen mit richtig hässlichen Füßen. Da vergeht mir die Lust. Zum Glück habe ich ein Frau, die sehr schöne Füße hat und es auch sehr mag, dass diese verwöhnt werden. Am besten das ganze in High Heels verpackt.
[nuv6pq0] (score 1, diepte 1 OP) Bisschen Geschmacksache oder
[nuvg16k] (score 1, diepte 2) Ja, da hst du recht. Sie sollten symmetrisch sein. Wenn der Zeh größer ist wie der große Zeh, finde ich das abtörnend. Wie aber von dir geschildert, ist es Geschmackssache.
[nuvgb96] (score 1, diepte 1) Jetzt ein feet reveal von sie bitte🤓
[nuver69] (score 1, diepte 0) Ne
[nuvg6p1] (score 1, diepte 0) Ja solange die schön und gut gepflegt sind
[nuvihy5] (score 1, diepte 0) Füße sind dafür da damit nicht umkippt. 

Ich empfinde null Anziehung zu Füßen. Ich habe keine Probleme damit die Füße zu massieren oder so aber erregen tut mich da nichts.
[nuvq5j2] (score 1, diepte 0) Dein Beitrag wurde entfernt, da er gegen unsere Regel zu sexuellen Inhalten verstößt.

Beiträge mit übertrieben sexuellem Fokus oder Fetisch-Inhalten sind bei r/fragtmaenner nicht erlaubt.
Das schließt auch Fragen ein, die eher auf Reiz als auf Austausch abzielen.

Wenn du Fragen zur Entscheidung hast, melde dich gern beim Mod-Team.

=== THREAD 1nji7yk ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-17  SCORE: 9  REACTIES: 31
TITEL: Who’s actually using cushioned insoles like these?
POST (source_id=post):
I’m a 40-year-old guy working construction, mostly on concrete floors all day. Lately my foot pain has been getting worse.

I’ve always heard that firmer insoles are supposed to be better for plantar fasciitis, and that too much cushion can actually make it worse. But at the same time, part of me feels like softer insoles might help take some pressure off when you’re standing and walking on hard ground all day.

I came across these cushion-style insoles online and now I’m wondering who actually buys this type of insole? 

Do they work for plantar fasciitis, or are they just more for general comfort/fatigue?

Would be great to hear from anyone who’s tried them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[neqiz29] (score 21, diepte 0) If there's too much cusion, the support isn't there.  

The best relief I've gotten is from Superfeet brand insoles.  Other good ones are Currex, Tread Labs and Sole.  If you can get it from Walmart or Wlagreens or whatnot, it's probably not any help for true PF.

Stay away from thin insoles that tell you there's "cork" in them.  It's usually BS, even if it looks like there is.  It's probably just enopugh to say "look there's a layer of cork" but it's not enough to actually be supportive at all.  (Except for Birkenstock).

I've need dealing with PF at varying degrees for 25 years.  While cushion does feel good at the moment (try Oofos slide sandals at the end of a long day), I promise you it's the rigid support that will get you through, even on hard surfaces. 

THink about this: Birkenstock sandals are rock hard cork soles.  BUT.... once you break them in to the mold of your foot, there is literally nothing more comfortable.

Good luck.
[ner1pji] (score 6, diepte 2) Welp, here's something you might want to try.  

For the last 7 years or so, the ONLY close-toes shoes I could wear w/o an orthotic insert were shoes from Kuru Footwear.  I don't know what they do, but it works, and I've had 3 pairs of the (gen 1) Atoms, 2 of the (gen 1) Quantums, and still have the"Current" sandal.  All are great.  I don't know what their voodoo is, but it works for me.  

After jumping back down the PF rabbit hole last year, I started to find information on the advantage of lower heel-to-toe drop and wider foot boxes.  I went into my local run shop to try Altra, but instead of dropping all the waY down to a 0mm drop, the guy suggests Topo Athletic, with a 5mm drop and the same wide toe box as Altra.  

The Topos are great and I wear them without third party insoles.  Store allowed me to try them out in the real world and return if I needed to, so I started out slow, and ended up doing 6 mile light hikes in central NC.  Now I own 2 pairs of Topos.  

I still want Kuru Atoms (again- gen 1; the gen 2 look more like running shoes, to my dismay) on hand when I want to wear a comfy sneaker (e.g. with pants) that doesn't look like I just went on a run.  Also going to give Allbirds a try for this as well.  

THe whole point of my rambling here is... the no-heel-drop and wide toe box in the Altras help more than you think. Try them out w/o the insoles... 

Peace.
[neqrly1] (score 3, diepte 1) Seconding this.  Give Superfeet a try.  They've helped me a lot as well.
[neqm1jr] (score 3, diepte 0) I think the shoe provides the cushion and the insole provide the support based on your arch height. So get yourself a cushiony asic, brooks, hoka watever and put some good insoles. I have some redi orthotics from my podi which are good, and  I tried some super feet high arch the other day and really liked them. The support component should be rigid. Hint - if you buy your insoles at REI and they don't work you can return them if you are a member.
[neqx7g5] (score 3, diepte 0) I only wear super cushioned shoes, mainly Hoka Bondi.  I can add a superfeet insole to the cushioned shoes or not.  When I was in active PF the insole felt better.  I am pain free now and the basic insole with the shoe is fine.
[nerv4pn] (score 2, diepte 4) yes.  In a shoe, the heel drop will be the distance between the height that your heel is sitting at and your toes.  

When you look at the specs of an athletic shoe online, the heel drop will be one of the measurements (usually).  A lot of running shoes, e.g., will have a 15-20mm drop, because the heel is so stacked with cushion so that it can compress under pressure and still keep the heel a little higher.  

Birkenstock sandals are a good example of a 0 drop sandal, so your heel and forefoot are level/even with each other.  

Shoes with low to no drop are Altra, Topo, Flux, Lems, Xero, Vivobarefoot...

Although the Xero and Vivo are "barefoot" shoes with no real arch support or much cushioning.  Topo, Flux and Altra have cushioning, but keep the rear and front of the foot even or close to even.
[nerw7lk] (score 2, diepte 4) I play pickleball.  I'm aggressive and move around a lot, and the Topos work great for me.  Even better than my long-time comfy Brooks Glycerine with Superfeet insoles.  After experiencing the wider toe boxes and low drop... none of my older, more narrow shoes do very well for me anymore.  Or at least, not for very long. Or I'll get post-activity soreness the next morning.  But the Topos are great. 

The Kuru Atoms and Quantums also worked well on the court. The Quantums were better constructed for a court shoe, but I wore both.
[nf21uy1] (score 2, diepte 4) Hey just some FYI.  As long as it's at least part dry, I wear sandals almost all year round in here in central NC.  (If I'm dressed down in the cold for a grocery run or something, I wear Kuru Currents with socks.). 

For some reason, one of the flips I've historically done okay with are Olukai.  But... flips in general require a subtle gripping/curling motion by the toes with every step, and this can aggravate things, or at least prevent the full-time relaxed splaying of the toes that otherwise help with PF.  So while I still have 2 pairs- to include a really nice full leather pair (dress flips, if you consider that a thing)... I don't wear them anymore.  I've been full time Chacos for a few years now.  

Having said that... I just yesterday received my Tread Lab Redway sandals.  I was stoked to try them, as the creator/owner is the guy who started, grew and then sold Chaco.  I'm wearing them around the house today, even as I sit and write this.  So far, at initial try-on... almost everything about them is more comfortable.  Strap width and material, microfiber footbed... everything.  The footbed feels sort of "less" sustantial than Chacos, but thats not saying much, as Chacos are notoriously heavy and hard.  (Neither of which ever bothered me; just saying).  Could just be the lighter weight. Chacos are very comfy for me for long term, but at the moment, these Tread Lab sandals have them beat.  

OOfos- I started off trying brown Oofos flips, b/c I didn't want to be that guy walking around shouting out the brand I'm wearing.  So I had brown with a subtle black logo.  But by the time I picked up my 2nd pair (slides), I picked up the navy with the huge white logo and was all about announcing I was wearing Oofos and telling everyone I could how awesome they are for PF.  But again... try going to slides. There isn't as much of a need to grip with the toes.  You'll be glad you made the switch.  If they came out with a pair with a heel strap, that would be ultimate.

Atoms:  Yeah, I was a little disappointed to see the gen 2 Atoms went a little more athletic looking.  I liked how you could wear gen 1 with Khakis if I had to, as well as play court sports or run in them (I've done both).  But yeah, the outsoles are definitely where they cut some corners, as they wear more quickly.  

I'll likely pick up another  pair of gen 1 and maybe try the gen 2.  But with my Topos, I feel like the gen 2 would be redundant.  

Atras:  SO that GTX mid is doing well for you?  I used to be about gore-tex lined hiking stuff, but not so much anymore, especially in situations where they might be on my feet for a long time (6-10 mile hike).  I also wonder if the mid GTX outsole is actually more substantial than their trail runners or just the same on a mid boot.  

I saw that Topo has a boot, but it's not rated very well among Topo wearers, so I've been sticking with the trail runner on hikes here in central NC.  So far, so good.
[nfe0b2t] (score 2, diepte 5) Forgot to lotion about the too hiking boot…..I’ve been searching for it everywhere for a year and no luck at all. Always sold out and I asked the chat rep on their site and he gave me no idea either! I would have bought those and tried them instead of buying the altars mid gtx since the topo boots have some drop. Also forgot to legion I did try and buy the oboz Katabatic Mid Gtx boot. 
It’s an awesome boot and plan to use it locally in eastern nc and maybe some trips out to sugar mtn and blowing rock. If you haven’t tried oboz give them a shot. The katabatic is their lightweight boot and they have tried and tested “hiking boots” also in their lineup
[neqp5l1] (score 2, diepte 0) Me, and it's saved my feet.
[neqwf6u] (score 1, diepte 1) I've done all of this as well! Have been wearing Birkenstocks for 2 years now and have finally seemed to heal my PF. I wear Oofos at home. Finally got some Altra tennis shoes and Superfeet inserts about a week ago and now I can finally wear tennis shoes again.
[nerkxov] (score 1, diepte 3) Thanks for the info! Now I know of some brands to try in the future if needed! I'm so happy to be able to be active now and still able to move at the end of the day instead of hobbling in pain.
[nerorl5] (score 1, diepte 3) Sorry for the dumb question, but what does no heal drop mean? The heal is even with the toe?
[net0xfm] (score 1, diepte 5) Thanks!!
[nerp74n] (score 1, diepte 3) Also, I’m curious if you play tennis? I play several times a week and need new shoes with a wider toe box.
[net0rhx] (score 1, diepte 5) Thank you so much!
[nf1fqoh] (score 1, diepte 3) Ditto! I wear Olympus mid gtx for hike after easing into themnslowly. Kuru leather flips for around the house and also oofos. For daily walking and hikes I wear rather hoka habits 5 with currex insoles or Topo Iltraventure 4 with currex hike insoles . But for true comfort the kuru atom 2 can’t be beat. His has a thin sole so can’t wear them as vigorously as I do topo or gaviota or Olympus Hiker as I’d be buying a new pair of Kurus every 3 months! Lol
[nf6lptk] (score 1, diepte 3) Would you recommend the kuru non slip working shoes for standing in one place all day? I haven't been able to find a good work shoe but I suffer from overpronation and I have tons of pressure on my heels.
[nesxmyy] (score 1, diepte 2) Was it the Super Birki Replacement Footbed that you put into your shoes? Thats the only cork one i see on their website. Ive never stepped on cork before, i thought cork chips and breaks away slowly over time, isnt it too ridgid to be comfy?
[nesyp6y] (score 1, diepte 3) No, I put Superfeet inserts with high arch into Altra Torin 8. It gives me the high arch support I need and wide toe box so they are very comfortable for me compared to other shoes.

I do have lots of Birkenstocks. They are very rigid and hard, but the cork will eventually mold to your foot and become comfortable. The cork does have to be sealed every so often, I try to do it every 6 months or whenever it stops being shiny. It's easy to do - just apply the sealant like nail polish and let it dry. It's also important to let them dry out completely between wears (so wait a few days to wear again because of the leather) and keep them out large bodies of water (lakes, rivers, ocean, etc.) The water is not good for the cork or the leather and will cause them to break down very quickly.
[netbqd9] (score 1, diepte 4) Interesting, at first the birkinstocks sounded kinda nice, until you mentioned that part about not wearing them every day. I definitely cant do that unless i buy 2 pairs and just rotate lol.

The superfeet ones look pretty unspectacular, what makes them work well? I have flat feet and it hurts after a few hours to walk without proper soles, which ones would you say i should try?
[nev26om] (score 1, diepte 5) Yes, I have multiple pairs of Birks that I rotate through so they have a chance to dry out. It's usually not a big thing for, like, the sandals because they usually don't get very wet from sweat. But I have a shearling lined set of closed toe Londons that are very wet inside at the end of the day. They were my first pair and I would wear them every day but my feet would be cold because they didn't have a chance to dry out.

I just got the Superfeet insoles about a week ago. They are pretty thin (so aren't bulky in the shoe), have a deep heel cup (like Birkenstocks do), and have cushioning on the heel. I have high arches so I'm not familiar with what to do for flat feet. I went to a local running store and they had a machine that scanned my feet to see their length, girth, arch, pressure points, etc. It helped the employee recommend the shoes and inserts for me for what my goals were.
[nev5aoi] (score 1, diepte 5) Birks are still worth it.  Honestly, I never even knew about these "best practices" to preserve them.  I wore them in rain, hot days, every day... more often than not.  And I still got a few years out of them.  (And I wore sandals casually about 9 months a year. )

In other words... still worth it.
[netbyna] (score 1, diepte 4) Forgot to add in my previous comment that Im hoping to find a Boot/Hiking shoe similar to the hoka speedgoat 2 mid.
[nev2rk7] (score 1, diepte 5) Okay! They had shoes similar to that at the running store but I didn't look at them. Could probably have them scan the feet, get an insert recommended, and then find a boot that works well for you.
[nes4n5a] (score 1, diepte 1) Seconding Sole insoles. I love them.
[nesxe5d] (score 1, diepte 1) Are you talking about the Super Birki Replacement Footbed? Ive never heard of birkinstock but on their website that seems to be the only one with a cork bottom, i dont think the top where you put your feet is cork, it has some sort of black lining. Maybe the whole thing is cork with just a black fabric to cover it. I was expecting it to be expensive but its not, its laughably cheap, that kinda makes me doubt it. What makes it comfortable? Because cant Cork just like crumble away slowly over time?
[nesxxj5] (score 1, diepte 2) To be clear... did you say you've never heard of Birkenstock?
[netktxk] (score 1, diepte 3) Yes. Never heard of hoka til a couple years ago. I dont do much shopping and i avoid pop culture on purpose. 

See less, want less.
[nev4grj] (score 1, diepte 4) Well I hear you.  I go down rabbit holes of research to find what works, and then that's what I use/wear pretty much forever.  I will try newer technology to see if it works better (e.g. footwear), but if it doesn't, it goes back by the wayside.  

But a little surprising that you never heard of Birkenstock, as they've been making shoes since the late 1700s, and their "Milano" sandal came out in the 60s.  It's peobably still their most popular, and virtually unchanged.  My 1st pair 25 yrs ago was a gift and yes, they were a "style" (albeit a style that I associated with hippie college kids and never would have purchased myself)... but their comfort once the cork foot bed molds to your foot- is unparalleled.  

And no, the cork doesn't "crumble away".  After copious use for some years, it will Crack on you, but they last a long while and are worth the price.  

If you suffer from PF, you'd be remiss to not own a pair.  The break in period takes days to weeks (if you only intermittently wear them)
But it's 100% worth it.
[nerq2ai] (score 1, diepte 0) You could wear those for comfort and wear an arch support like this: https://a.co/d/0sSx51k

My husband wore them when for golf when he had PF and now I’ve been wearing them for tennis. My feet never hurt while I’m playing; it’s always after I get home and take my shoes off, and of course first thing in the morning. I wear Oofos flip flops at home and they are so comfortable (my husband wore their slides). And I have several pair of their closed toe “tennis” shoes for every day wear.
[nettao0] (score 1, diepte 0) I've had good luck with Dr Scholl's Float On Air. Funny get the air pillo, not the same. Good luck!
[neuffxp] (score 1, diepte 0) I live in the UK. Got some [Goofort](https://amzn.eu/d/dznbh32) PF insoles and they made everything better. I think wearing bad quality site boots did this to my feet in the first place.
[neuub0w] (score 1, diepte 0) I’ve had some success with Saucony hurricane 24. They have wide toe box and a 6 mm drop.
[newk7cc] (score 1, diepte 0) My podiatrist recommended Power Step insoles. They can be a bit pricey. I paid about $40 for open box (returned but still new) ones on eBay.
[nf0tv5g] (score 1, diepte 0) I've already been there. This is horrible scam and made my PF even worse just after 1 week trial.

Don't falll for this, just go with Superfeet or Powerstep, they are proven brand.
[nf23nig] (score 1, diepte 0) Yes the gtx Olympus boot is great although very hot due to that liner for sure. But I bought them for a 2 month Patagonia trip…so they’ll work well in that environment. They fit just like my regular Olympus 6 so I was used to them already. 
I am wearing the atom 2 in Portugal and Spain as my evening”going out shoe” and it’s not as dressy as the atom 1, the navy blue dresses it up a bit. 
I also ordered a pair of the leather kuru flips and they work great as expected although bit loose in the strap. 
I did like the new unsolved in the new too vista and felt I probably could have gone with those over the ultraventite 4 which I ended up keeping only because the extra stack height on the new vistas made me a bit nervous due to sideways hill hikes due to bad ankles. But the vista would probably be my new daily shoe in the future for around town or normal gravel walks …even more comfort and float than the ultra venture 4!


Thanks for the input!!!
[nf4cf9i] (score 1, diepte 0) These really won’t help. They’ll just squish down flat. I agree that powerstep has a good range of options with a support/comfort ratio I like. Make sure you’re pairing them with a good supportive shoe as well, that’s more where the cushioning should come from. I like Brooks, but Hoka, New Balance, ASICS, lots of other brands are a good platform.
[nff6wb7] (score 1, diepte 0) I bought inserts from Aetrex after my mom recommended them, but I don’t feel any better with them in my shoes. I wear Birkenstocks as much as possible at work (teacher), and even then I switch out what I’m wearing halfway through the day. The oofos slides are amazing. I put them on immediately when I get home. They feel so good and really help my foot recover each day.
[nfotj7b] (score 1, diepte 0) I’m on concrete floors in steel toed shoes for 12 hr shifts. I actually layered those with different inserts with more of an arch support that are really rigid. These squishy ones on top. My podiatrist told me NOT to layer insoles but my shoes were a little big already and it fits okay. Every second I’m not at work, I wear oofo slides, including the shower lol. The combo is helping , I think.
[ni4qxla] (score 1, diepte 0) I work on concrete floors too and had the same issue. The FP Gamechangers have been the only insoles that actually helped long-term. They absorb up to 90% of impact (lab tested) and mold to your arch after heating, so you get support without that hard orthotic feel. Way better than the soft cushion-only ones that flatten out fast.
(1 reacties met lagere score weggelaten)

=== THREAD 1opczfk ===
SUBREDDIT: r/Podiatry
DATUM: 2025-11-05  SCORE: 40  REACTIES: 31
TITEL: I can fix bunions all day long and I'm not ashamed to admit it...
POST (source_id=post):
In our practice, I'm the forefoot and lump and bump rear foot guy. I rarely do anything surgically that requires patients to be completely NWB for more than two weeks. And I love it. I did "the big stuff", and realized that not only was I not very good at it, but liked having a life and getting paid for what I thought I deserved when doing surgery.  

There is no shame in this. Despite what many "Fellowship Trained Orthoplastic Foot and Ankle Surgeons" will tell you online. 

Quick and few post op visits are where it's at. Don't let anyone tell you differently. 

Btw, I don't do MIS. An Austin with one 2.5 high compression headless screw and back in a sneaker in two weeks for my patients. Either that, or a Lapidus with one staple and WB in a Cam Walker in two weeks. Done and done.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nnamfpv] (score 11, diepte 0) Genuinely curious what the nonunion rate is for the 1 staple.  Do you feel like that's a strong enough construct for them to weight bear so quickly?
[nnbu4fg] (score 8, diepte 0) In my hospital practice I don’t do any elective surgeries because I hate them and the people are a pain in the ass. I do all the wound care and associated surgeries as well as split inpatient call. 

I’m not a perfectionist and realized it’s not smart for me to do those cases where people expect that. For what I do best case is I save a foot. Second best case is they get a bka because they are noncompliant and I don’t have to deal with them.
[nnb2lmp] (score 7, diepte 2) What staple do you use? A 1 staple lapidus with WB at 2 weeks is very aggressive
[nnaz6hn] (score 6, diepte 0) Nice! I no longer do surgery outside of office procedures. I don’t miss the calls on the weekend and at night. There’s nothing wrong with doing what you’re good at.
[nnbcw9d] (score 5, diepte 0) Dude, that’s the perfect set up in any industry, find something profitable that you are good at and just keep banging out that product.
[nnixkbx] (score 4, diepte 5) Waste of time trying to help people? Doing Charcot is the lords work, someone has to do it. I commend any surgeon that has the confidence and ability to help this population. Bad take.
[nnaoj6q] (score 3, diepte 1 OP) I've been doing it that way for over a decade. I've had a few non unions, but not anymore than the literature says with other methods. If it's placed correctly, it offers very good stability.
[nncgo7t] (score 3, diepte 1) what cases are you doing that are 8-9 hours?
[nncgnqi] (score 3, diepte 0) I'm mostly forefoot only too.  No shame in my game.  Less stressful and I sleep easily at night
[nnb441n] (score 2, diepte 1) Exactly
[nnc9j20] (score 2, diepte 0) I often tell myself in the middle of a 8-9 hour case that I'm getting too old for this, but then somehow I keep booking things and doing them. I really do see a day when I hire a young fellowship trained associate to handle most of that stuff and slip into the "scratched that itch, now I'm over it" phase of my career. The key to fulfillment in this career is contentment with what you've accomplished and who you are without anything to prove to anyone
[nnd9gcv] (score 2, diepte 3) 3-4 hours? Sure. But 8+ hours in an OR for a Charcot recon? That has to be a gross exaggeration. There’s no way.
[nndhxuf] (score 2, diepte 4) Last one I did took that long. Average doesn't, but the last one had dislocated stj, tn, ccj, and obliterated nc joints. Had to do TAL just to regain length and restore stj height prior to fusion. Added graft to fill the void. Then reduced a stubborn, horribly dislocated tn, prior to doing beaming of both medial and lateral columns and mid tarsal joints. It wasn't a typical Charcot recon. Even saying what was done makes sound it simpler than it actually was. If you can do that in 4 hours I tip my hat
[nnlw134] (score 2, diepte 7) Lords work as in underappreciated hard work. It’s a figure of speech buddy. With that rationale of yours why do we treat anyone with any illness? Death is inevitable.
[nneuj3q] (score 2, diepte 0) I recently saw my podiatrist. Initially I just wanted orthotics. The rx expired and I went to have it renewed to learn I had a corn on my heel/ankle. I also had a fungus starting, and was prescribed ointment for four weeks. I feel bad for those who scoff at this career. It's needed and my feet haven't felt this good in years. Not sure if my podiatrist "specializes". Happy to not know.
[nnizxr9] (score 2, diepte 0) At this point in my career I enjoy the challenge of doing everything.  I like rearfoot, forefoot, lumps and bumps, tendons, bone, trauma, wounds, nails.  Honestly I would get bored fast if I wasn't seeing and doing everything. There will be a day that I will hire someone that is better than I am and I will defer to them and live the boring life....but not anytime soon.
[nnarmfp] (score 1, diepte 0) Same
[nncu3ug] (score 1, diepte 1) How long have you been non surgical and have you experienced any issues with feeling limited in terms of the job market?
[nncbbo4] (score 1, diepte 1) Do you ever masturbate between patients?
[nnchbaf] (score 1, diepte 2) Mostly Charcot recons with beaming, ttc, etc in one case
[nnchbvz] (score 1, diepte 2) Mostly Charcot recons with beaming, ttc, etc in one case
[nne6amw] (score 1, diepte 4) Best part is it will still end in a bka because these Charcot diabetics are a waste of fucks and not worth the ego trip headache. I’ve had two brain tumors removed and each only took 4-ish hours lol. That’s insane to that amount of time on something like that.
[nnlucts] (score 1, diepte 6) The lords work? Wow. It’s a job. Not the lords work to delay the inevitable when these people lose their leg anyways. They are much better off with a bka than a barely functioning foot that will Charcot out again because they have neuropathy of the brain and continue to treat their bodies like garbage and then blame others for their lack of care for themself.
[nno512k] (score 1, diepte 5) I don't consider it a waste. I take immense satisfaction in watching patients walk out the door under their own power when there was a 95% chance of limb loss. I've saved nec fasc cases where they didn't even lose a toe. They all freaking HUG me as they leave. It's worth it
[nowv7vb] (score 1, diepte 5) Horrible attitude. You shouldn't do it.
[nngo3lt] (score 1, diepte 1) woof - how much do those pay?
[nnhaugt] (score 1, diepte 2) Not as much as the work deserves lol. Maybe $2500 or so?
[nni2s0m] (score 1, diepte 4) I have a management company that does my billing so I really only rarely see the numbers for a specific case. I do have a spreadsheet fee schedule so I know rough reimbursement for individual procedures, and an STJ fusion in Utah is usually roughly $1200, depending on the payer. The case I referred to on here below had stj, multiple mid tarsal fusion, and reduction of multiple tarsal dislocation, so it was probably closer to $2000, based on my estimate of diminishing reimbursement for the procedures
[nnclith] (score 1, diepte 0) Great
[nncy60m] (score 1, diepte 0) Problem with bunions is they dont pay anything anymore. I send most of them to my college. He is younger and still wants to do them. $500-600 for an hour of my time and post op pain management/free visits during global? No thanks. Hard pass.
[nnfzcmg] (score 1, diepte 1 OP) I can do five in a morning at the surgery center. Then round in the afternoon. It's not a bad day.
[nndazck] (score 1, diepte 0) Financially speaking, bunion surgery isn’t a great use of our time. Those reimbursements have gone in the shitter. However, big recon cases are overrated. I wish I could take nothing but the easy stuff to the OR. Once I step down from my current role, I’ll never do another Charcot case, cavus foot, or TAR again. At some point, relatively mindless work with little follow up becomes very attractive.
[nng30bn] (score 1, diepte 0) I gave up doing surgery (except office based) about a decade ago and I have never been happier. My work hours are less, weekends are mine and I still out collect the surgeon in my practice.
[o2jd9qc] (score 1, diepte 0) One staple for a lapidus is wild . One day I’ll be brave enough to do it.
[o2k39jx] (score 1, diepte 1) Probably a plantar staple
[nnfyw5n] (score 0, diepte 3 OP) Usually either Stryker or Arthrex.
[nnb5qt1] (score 0, diepte 0) Currently in my second year and I’ve always been so intrigued by this procedure. I know you’re deep into your practice by now, but is it ok if I shoot you a dm with some questions?
[nnbj3lw] (score 0, diepte 0) I have one at the base of my left big toe. So painful as I love long walks and runs.
[nni1fz5] (score 0, diepte 3 OP) Charcot recons do not pay $2500. You're lucky to get $1K.

=== THREAD 1om16lt ===
SUBREDDIT: r/Mortons_neuroma
DATUM: 2025-11-01  SCORE: 24  REACTIES: 31
TITEL: For the women here — do u miss wearing heels, cute shoes etc.
POST (source_id=post):
I just wanted to know if anyone felt the same way? Or if you guys can live without it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nmm09qb] (score 23, diepte 0) Every single day of my life. And not even so much heels, I miss my Vans and Chucks.
[nmlzo6u] (score 12, diepte 0) Most of the time no, because now I value comfort much more and I've gotten used to wearing supportive sneakers most of the time. But for special occasions, yes, sometimes I feel awkward wearing unflattering shoes. For formal events I like to buy full length skirts or dresses to hide the shoes.
[nmmdigx] (score 9, diepte 0) Yes! I have tons of cute stilettos and platforms that I can hardly put on now even just to “sit pretty” but I can’t bring myself to get rid of them.
[nmm7hrs] (score 8, diepte 0) I’ve found some shoes that work (even for my wide foot) and still look dressy - not stilettos but platform style shoes and boots with a bit of heel. They aren’t cheap but they’re comfortable. Winders is a Spanish brand I’ve been having some luck with.
[nmmcvsg] (score 7, diepte 0) Those shoes were uncomfortable even before MN became an issue. I’m simply no longer willing to suffer for fashion.
[nmm9m15] (score 5, diepte 0) So much!!!!!!! I have loved heels since I was like 7 years old.  I miss wearing heels so much.  They make everything look better.
[nmmo6yq] (score 5, diepte 0) No. I’ve never worn a pair of high heels in my life, I never understood it. And since I was young I’ve had a lot of orthopedic issues, especially spinal, and was a woodworker standing on concrete all day, so I always bought the most comfortable shoes I could find. 
I mean no judgment toward women who wear painful shoes because they are cute, but I just couldn’t do it. I suffered a LOT from painful feet, especially many years ago when it was harder to find women’s shoes that were made for real feet. Now there are so many brands that are. 

Also, tbh, I just have a different idea from many women of what constitutes “cute” shoes. SO many fun colors and styles that are good for your feet, not torture devices. 

Truly I hate seeing women walking around hobbled by obviously painful shoes, even aside from MN. I’m sorry for those who dislike wearing good, comfortable, MN-friendly shoes. Foot pain is hard enough without that.
[nmlyz33] (score 4, diepte 0) Yes, but gave it up long ago. Flats can be a statement.
[nmm0smz] (score 3, diepte 1 OP) im so sorry :(
[nmm0vn2] (score 3, diepte 1 OP) what are your thoughts on ergonomic shoes
[nmn65ol] (score 3, diepte 1) I wear Chucks with these: https://a.co/d/4YrJSZK

I wear my Brooks when walking distances, but for going out to shows or smaller walks, these allowed me to stay in my various Chucks. 

I will be buried in my Chucks.
[nmmoza8] (score 3, diepte 0) Definitely miss just a classic ballet type shoe and heels. Have discovered that anything with an arch support seems to help make it comfortable. Here down under we can get Ziera shoes which have support underneath and some can look reasonable. Definitely look for a brand with arch support and a thicker cushioned sole. Better than wearing a trainer with a silky dress at a wedding. I just won’t do it. Strappy sandals I always get the ones with underneath support, never flimsy soles any more. I put silicone pads under foot and a small wedge arch support in normal shoes for fancier occasions.
[nmu4ukb] (score 2, diepte 3) Ah - yeah, if the Chucks squeeze your toes, that's not gonna work. My neuroma started with the sheepskin-lined Chucks and wool socks. You definitely don't want to have anything squeezing your toes, but you probably know that.

Otherwise, no, they don't lift your heels anything significant enough to make a difference. Certainly not as much as the insoles I tried first.
[nmmxmno] (score 2, diepte 1) Give us the names
[nmtlwdp] (score 2, diepte 1) I miss my Frye boots in a deep and abiding way
[nmmpo5c] (score 2, diepte 0) I never wore heels but after thinking a couple years ago I could wear the cute strappy sandals for one evening (my brother's wedding) I realized it just isn't worth it.

I haven't had many events since then where it's been a huge issue so I guess I'll find out in time. So far I found my Timberland boots work for me so it hasn't affected my daily street style.
[nmms2ta] (score 2, diepte 0) I only miss my riding boots. Haven’t figured out a good alternative yet.
[nmnw3g6] (score 2, diepte 0) Of course. I didn't wear heels often (other than cowboy boots) before the neuroma. Yet I grieve being *able* to do high femme fashion now. The lack of choice sucks.
[nmodf7v] (score 2, diepte 0) I went to a wedding party recently. I wore trainers. I wore a long dress that touched the floor when I stood still, so my trainers were hidden unless I was walking. I did a lot of standing still.
It’s not just the footwear I miss, I’ve got a dozen or more dresses/skirts that I miss wearing.
[nmrs7ty] (score 2, diepte 2) Those are on my wish-list! I’ve got some Birkenstock slippers, which are fantastic, but I don’t think they wouldn’t have improved my party outfit much.
[nmoz0fk] (score 2, diepte 0) Not even heels, but I sat at a wedding last night, and had to keep my shoe off under the table. MRI this week and hopefully surgery soon after. This is miserable pain.
[nmp0ab5] (score 2, diepte 0) I really miss my cute little shoes. I've given most of them away, because they make me sad looking at them.

Now I live in Birkenstocks sandals, Birkenstocks clogs and ugg boots.

I love ballet pumps, but haven't found any cute ones, that my chunky, but really good, Footactive metatarsalgia insoles work with.

I do also have some Nike Court Traditions trainers/sneakers too, which are great, with my insoles, when I'm in jeans etc. They have a really wide toe box, and are very comfortable, and quite cute, if you find them in the fun colors.
[nmm19ub] (score 1, diepte 2) I don’t really know a lot about them. Do you wear them?
[nmn71tl] (score 1, diepte 2) I’ll give them a try. They don’t put your foot up too high where the heels slip? That’s the issue I find with most insoles. Also, Chucks are so narrow that they squish my toes and hurt, even with toe socks. I went up a size in Vans and can wear them for a short period.
[nmyiw3q] (score 1, diepte 4) Maybe I’ll try them for my Vans. Thanks!
[nmn3n7c] (score 1, diepte 2) Take a look at the wonders website. Most styles work well for my wide feet
[nmmb91a] (score 1, diepte 0) Heels, no. My back killed me when I wore them. Other shoes like my Frye boots and doc martens yes.  I can wear my docs with red wing insoles for a little bit but can’t walk around a lot in them.  My blundstones even hurt after a while.
[nmqbi7j] (score 1, diepte 1) I’m in the same boat.
[nmqc2t9] (score 1, diepte 1) I have a pair of Birkenstock Mary Jane’s for occasions like this. They aren’t the cutest, but they work when I need to dress up for work or attend a wedding or other dressier event.
[nmsg6wr] (score 1, diepte 3) Aha, probably not.
[nmowufo] (score 1, diepte 0) Heels are for idiots, neuroma or no neuroma. Completely unhealthy for everyone.
[nnii7h8] (score 1, diepte 0) No. I love a casual look.
[nnvgiyt] (score 1, diepte 0) I broke my foot in February and now I have a neuroma. I haven’t worn high heels in a year ☹️I miss them!    Hopping to have the neuroma removed soon!  I can’t walk on my foot!
[noixwfm] (score 1, diepte 0) I recommend ABEO shoes - the wedges with the metatarsal insole worked well for wedding I was in and I recently purchased a pair of white sneakers to go with dressier items. They’ve worked out well so far but definitely wouldn’t spend as much time in them as my Topos sneakers.

