# Label-batch batch_0193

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
Schrijf het resultaat naar `batch_0193.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1fnk3o3, 1442dkv, 1mddth6).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1fnk3o3 ===
SUBREDDIT: r/nederlands
DATUM: 2024-09-23  SCORE: 16  REACTIES: 54
TITEL: [Hulp Gezocht] Vrouw maakte zonder toestemming foto’s van mij in de NS-trein en weigerde ze te verwijderen.
POST (source_id=post):
Hey Reddit,

Afgelopen weekend had ik een vervelende ervaring tijdens mijn reis van Amsterdam naar Maastricht met de NS, en ik kan wel wat advies gebruiken.

Ik was onderweg met een kleine koffer omdat ik het weekend bij mijn vriend had doorgebracht. Zoals altijd reisde ik buiten de spitsuren om anderen niet te veel tot last te zijn. Toen ik instapte, vond ik een lege plek en zette mijn koffer voor mijn voeten, zodat niemand er last van had.

Een vrouw koos ervoor om tegenover mij te gaan zitten, terwijl er genoeg andere vrije plekken waren, wat op zich natuurlijk prima was. Maar vervolgens begon ze zonder iets te zeggen aan mijn koffer te duwen en vroeg me om deze meer naar de zijkant te verplaatsen. Ik verplaatste hem zo ver mogelijk, maar ze bleef erop aandringen dat hij verder moest, terwijl hij alleen voor mijn eigen voeten stond en haar absoluut niet hinderde.

Ik reis vaker op deze manier en heb nooit eerder klachten gehad. Terwijl ik mijn laptop uit mijn rugzak haalde om wat werk te doen, begon ze ineens foto’s van mij te maken vanuit verschillende hoeken. Toen ik vroeg wat ze aan het doen was, zei ze dat ze de foto’s “overal op internet” zou plaatsen. Ik bleef rustig, maar toen gooide ze mijn koffer om!

Ik verliet meteen de coupé om een conducteur te zoeken, maar voordat dit lukte, ging ze de trein al uit. Voordat ze uitstapte, vroeg ik haar vriendelijk om de foto’s te verwijderen, maar ze noemde me een trut en zei dat ik manieren moest leren.

Ik maak me echt zorgen om mijn privacy en zou het enorm waarderen als iemand me kan helpen deze vrouw te vinden, zodat ze de foto’s kan verwijderen. Heeft iemand iets soortgelijks meegemaakt of weet iemand hoe ik hiermee om kan gaan?

Alvast bedankt voor jullie advies en steun. 🙏

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[loismjz] (score 20, diepte 0) Je mag van mensen in het openbaar fotos maken, 


Dus daarzelf kan je helaas niets aan doen




Het plaatsen op internet daarintegen mag dan weer niet  avg


Dus zolang ze niet op internet staan kan je er eigenlijk niks tegen doen
[loitdan] (score 12, diepte 1) De trein is alleen niet openbaar. Weet niet wat er in het huisregelement van de ns staat, maar kan me voorstellen dat dit niet mag.
[loiu1m1] (score 12, diepte 0) Je wil niet dat mevrouw foto's van je deelt, maar vervolgens post je zelf wel een foto van haar zonder toestemming.
[loiu4z2] (score 8, diepte 2) Dit staat er:

Particulieren die voor eigen gebruik niet-commerciële opnamen op het station of in de trein maken hebben geen toestemming nodig. Er wordt geen toestemming gegeven voor het maken van opnamen in de cabine bij de machinist.
[loitky4] (score 8, diepte 0) Karen… is that you?
[loispbr] (score 7, diepte 0) Niet een leuk antwoord maar dit soort types kun ne beter negeren.  Dreigement van overal op internet plaatsen is sws onzin want ja dan zou ze ze zelf in het ongelijk zijn.

Als ze het al plaatst heeft ze 20 volgers waarvan het 8 neefjes zijn die haar 4 keer per jaar zien en weten dat ze gestoord is.

Neemt niet weg dat ze een lijn is overgegegaan en je kan volgensmij hier wel aangifte voor doen en verder bij de ns klagen maar om eerlijk te zijn zal er weinig van gebeuren. 

De ns heeft wel cameras in de treinen maar betwijffel.of ze actie gaan ondernemen als er geen geweld / bedreigende situaties geweest zijn.

Zon persoon is op zoek naar conflict ik begrijp je wilt je gelijk en je privacy maar het is ook een les om je "verlies" toe tegeven omdat sommige dingen het niet waard zijn.
[loisieu] (score 6, diepte 0) Ik verwacht dat ze niks met die foto’s doet en anders hooguit het in een facebook groep met mensen van hetzelfde kaliber een smeuïg verhaal omtrent jou en je koffer verzint. Maar aan foto’s van jou en je koffer heeft niemand wat, dus denk dat je het gewoon mag negeren.
[loir4q8] (score 5, diepte 1) Dag Elke, misschien niet zo handig om je naam hier te plaatsen als je je privacy zo belangrijk vind.
[loiuu98] (score 5, diepte 6) “Veel gevallen” is wat anders dan altijd, en zoals hier al meerdere keren staat is dit niet een van die gevallen.
[loiukib] (score 5, diepte 4) ben jij?

je denkt meschieen aan het openbare RUIMTE

treinen vallen onder openbaar vervoer

https://nl.wikipedia.org/wiki/Openbaar_vervoer

wat dus Openbaar toegankelijk is
[loiv1o8] (score 5, diepte 1) De ironie lijkt velen te ontgaan
[loiu664] (score 3, diepte 4) > Particulieren die voor eigen gebruik niet-commerciële opnamen op het station of in de trein maken hebben geen toestemming nodig. Er wordt geen toestemming gegeven voor het maken van opnamen in de cabine bij de machinist.

https://nieuws.ns.nl/filmen-en-fotograferen/#:~:text=Hoewel%20het%20station%20en%20de,het%20recht%20van%20vrije%20nieuwsgaring.

Dat lees ik anders
[loiubel] (score 3, diepte 5) :)
[loiuoz5] (score 3, diepte 4) ah incorrect dan
https://nl.wikipedia.org/wiki/Openbaar_vervoer

openbaar vervoer is openbaar toegankelijk

het woord waar je aan denkt is openbare Ruimte
[loiu8ux] (score 3, diepte 2) Nee precies, je bent bij NS over de vloer in zo'n trein. In het openbaar mag je niet drinken, in de trein wel.

Verder: wat een rotmens zeg. Hopelijk kan OP er troost in vinden dat als ze dit post het waarschijnlijk behoorlijk wat slechter op die dame zou reflecteren.
[loiuapy] (score 3, diepte 2) > Particulieren die voor eigen gebruik niet-commerciële opnamen op het station of in de trein maken hebben geen toestemming nodig. Er wordt geen toestemming gegeven voor het maken van opnamen in de cabine bij de machinist.

https://nieuws.ns.nl/filmen-en-fotograferen/

het mag
[loit50b] (score 3, diepte 0) Ik zie aan de foto dat een kut wijf is, ziet er behoorlijk arrogant uit.
[loivgpu] (score 3, diepte 2) dat is letterlijk wat je hier doet? 

Ik heb nog geen foto gezien van jouw koffer maar wel van de mevrouw nu
[loiubs0] (score 3, diepte 0) Ahahahahaha echt een karen
[loiv9ka] (score 3, diepte 0) OP maakt zich zorgen om privacy, dus post hij/zij de foto van een vreemde op het internet. 

Netjes hoor
[loivxhv] (score 3, diepte 0) Misschien niet zo handig om de foto te posten waarbij je (bedrijfs) Google account gekoppeld is...
[loiwflu] (score 3, diepte 0) Huh maar hoe kom je aan die foto van haar dan?
[loitts3] (score 2, diepte 3) Filmen of fotograferen in een trein vereist altijd toestemming van de NS.
[loiujb3] (score 2, diepte 6) _Veel_ betekend niet alle, en aangezien dit expliciet wordt vernoemd is het dus een uitzondering.
[loivmi7] (score 2, diepte 8) En nog weer verder staat dat die toestemming niet nodig is.
[loiu75x] (score 2, diepte 4) https://nieuws.ns.nl/filmen-en-fotograferen/

> Particulieren die voor eigen gebruik niet-commerciële opnamen op het station of in de trein maken hebben geen toestemming nodig. Er wordt geen toestemming gegeven voor het maken van opnamen in de cabine bij de machinist.
[loiwdq9] (score 2, diepte 6) Dus je bent dom. 


Dank




Als je het over grammatica will gaan beginnen terwijl je niet eens weet wat het woord openbaar betekend
[loiud1q] (score 2, diepte 3) Goeie vraag, snap niet dat je gedownvote wordt
[loivupb] (score 2, diepte 3) In het openbaar mag je wel drinken tenzij de gemeente waar je in bent heeft bepaald dat het niet mag. Zelfde geldt voor blowen
[loiuvne] (score 2, diepte 2) de trein is wel degelijk openbaar
het is geen openbare ruimte
[loivfru] (score 2, diepte 2) Als jij fotos van iemand ziet die aan t zeiken is over een vreemde die een koffer niet genoeg opschuift, zou jij daar aandacht aan besteden?


Nee?


Precies. Lekker boeiend, gewoon laten gaan, niemand gaat hier iets mee doen, en al doen ze het wel dan kom jij hier in je leven nog niet achter. 


Lekker zielig laten doen.
[loiup6b] (score 2, diepte 1) Dat is me ook opgevallen en totaal hypocriet
[loiwok4] (score 2, diepte 0) En dan plaatst ze een foto van jou op internet dat je in een trein zit. So what. Vergeten en lekker verder gaan!!
[loiqrng] (score 1, diepte 0 OP) Hierbij een geanonimiseerde foto: https://share.icloud.com/photos/082ty_A_Pk7ozeml7afhd73RQ
[loitx1g] (score 1, diepte 3) Misschien doelt eerwaarde reageerder op hoe als je bijvoorbeeld bij een winkel binnen bent je ook technisch niet in het openbaar bent? Wellicht geld hetzelfde voor treinstelsels alszijnde privaat bezit?
[loj9w5w] (score 1, diepte 4) Hmm, today I learned.
[loiw4zy] (score 1, diepte 2) Waar staat dat beschreven? 


Want wat je benoemd klopt niet,
[lojc3j1] (score 1, diepte 4) Benoem de wet ervan, 


Portretrecht gaat over commercie, 
Dus niet van toepassing, 


Avg gaat alleen over publicicatie dus niet van toepassing, 




En zoals eerder benoemd, mag je gewoon fotos maken in de trein




Dus ja
Wat je benoemd klopt niet, 
Is niet illegaal
[lok4d2a] (score 1, diepte 8) Dus je kan niet met de correcte stukken komen. 


Prima


Maar ga dan geen misinformatie sturen.
[loit2fk] (score 1, diepte 0) De volgende keer dat iemand ongevraagd aan jouw eigendom zit en je aangeeft dat ze daarmee moeten stoppen, moet je het filmen als ze toch doorgaan. 

Dat mag namelijk niet.
[loitlz9] (score 1, diepte 1 OP) Ik houd er gewoon niet van als mensen foto’s van mij maken en deze dan overal rondslingeren over het internet met een of ander verhaal erbij. Lijkt mij dat niemand dit echt leuk vindt.
[loiu2ry] (score 1, diepte 2) Nee daar heb je volledig gelijk in. Ik bedoel meer dat die gefrustreerde vrouw niet verder gaat komen dan haar eigen vriendenkring of facebookgroep. Ik zou er verder niet over zitten piekeren, en zeker al helemaal geen online klopjacht starten.

Succes!
[loivz7w] (score 1, diepte 2) Ik kan me voorstellen dat tijdens het moment zelf de spanning die zich opbouwt best intens voelt. En wat een irritante vrouw zeg. Denk dat je van de nasleep niet teveel hoeft te verwachten hoor. Klinkt als een verveelde vrouw die haar emoties niet op een fatsoenlijke manier kan uiten. Waarschijnlijk mogen haar eigen kinderen haar ook niet. 😜😝
[loiundm] (score 1, diepte 1) Sprekend !
[loizpvs] (score 1, diepte 1) Dit inderdaad haha.
[loiw33o] (score 1, diepte 0) Wat vervelend! Op zulke momenten is het bijna (!) jammer dat je zo vriendelijk en netjes blijft (wat normaal gesproken wel altijd de beste optie is) maar je hoopt toch dat zo'n Karen op een dag de verkeerde tegenkomt en even een flinke duw of klap krijgt. Niet dat ik geweld goedkeur, maar blijf 1. met je gore poten van mijn spullen af en 2. haal die camera uit mn gezicht en 3. laat me met rust.
[loiuej6] (score 0, diepte 5) Toch begint de pagina met: Om opnamen te mogen maken op het station heb je in veel gevallen toestemming nodig, voor het maken van opnamen in de trein is altijd toestemming nodig. Wie die toestemming verleent, hangt af van het doel van de opnamen en de plek waar die gemaakt worden.
[loium5t] (score 0, diepte 7) Ik ben al een stukje verder, tot na de komma ;)
[loiu57z] (score 0, diepte 3) Technisch gezien begeef je je op het bezit van de NS. Een privaat bedrijf.
[lojvc8o] (score 0, diepte 5) Feiten. 

1) topic starter is geportretteerd in een semi-openbare ruimte
2) Topic starter geeft aan dat de vrouw in kwestie intenties heeft om de foto's te publiceren. 

----
in semi openbare en besloten ruimtes weegt privacy zwaarder en gelden dus andere regels met betrekking tot fotografie/filmen dan in een openbare ruimte.

Er wordt namelijk zwaarder getild aan het recht op privacy. Met andere woorden je mag niet zomaar geportretteerd worden. Dat de ns in hun huisregels filmen en fotograferen toelaat veranderd hier niks aan. 

de wet avg beschrijft dat een portret, waarin de persoon duidelijk herkenbaar is, gezien wordt als persoonsgegevens. In dit geval moet er dus nagegaan worden of het belang van publicatie zwaarder weegt dan het belang van privacy. 

artikel 21 van de auteurswet, portretrecht, gaat niet alleen over commercie, het heeft ook betrekking op niet commerciële doeleinden. De TS kan hier dus gewoon aanspraak op maken gezien haar belang om publicatie te voorkomen.

Beiden zijn dus gewoon van toepassing op de gegevens die de TS geeft. 

Wat de huisregels van de ns betreft, deze laten inderdaad fotograferen en filmen toe, maar ook hier geldt, net zoals in openbare ruimtes, dat personen die gefotografeerd worden niet het hoofdonderwerp mogen zijn. Je mag dus inderdaad gewoon foto's maken in de trein.
[lojx5nb] (score 0, diepte 6) Weer onjuist, 


Kom nu eens met het artikel over fotograferen, 


Zolang er niks op internet gezet heeft avg geen enkel vat op de foto, 


Kom nu eens met een duidelijk wets artikel over fotograferen


En kom eens met een duidelijke bron over hoofdonderwerp


Doe het nu eens, 


Tot die tijd


Ja het is onjuist, 


Ja je hebt het fout over dat illegaal is, 


Ja je hebt fout over portretrecht, 


En ja je gebruikt avg fout
[lok3rge] (score 0, diepte 7) Sorry maar je hebt het totaal mis, maar jij je zin joh. Fijne avond.
[loiwb36] (score 0, diepte 0) Recht in eigen hand nemen, telefoon afpakken en fotos eraf en anders die telefoon kapot gooien
[loitmmp] (score -1, diepte 2) Openbaar vervoer is niet openbaar?
[loiu2a2] (score -1, diepte 3) correct, als het openbaar was in de manier waarin jij denkt, dan hoefde je ook geen kaartje te kopen etc.
[loiu83p] (score -1, diepte 3) Ben je dom?
[loiw08z] (score -1, diepte 5) “Het” openbare ruimte? Gast.. Grammatica

Je doet je best om slim over te komen, maar dat lukt niet helemaal. De beste man had het over de openbare ruimte, want daar mag je niet filmen. 

Het OV is eigendom van een geprivatiseerd bedrijf dat het openbaar vervoer faciliteert, maar dat is hier niet ter discussie.
[loivpn1] (score -1, diepte 1) Das niet helemaal juist. Je mag mensen fotograferen in het openbaar wanneer zij niet het hoofdonderwerp zijn en dus toevallig voorkomen in je foto.

Het direct fotograferen van een persoon is niet toegestaan zonder toestemming, ook in het openbaar en valt onder portret recht. Het wordt gedoogd bij demonstraties etc. Tevens is het bepalend waar de foto's voor gebruikt worden.

In dit geval was deze karen gewoon fout en illegaal bezig.
[lojb7ag] (score -1, diepte 3) Wat ik benoem klopt wel degelijk. Je bent vrij om te fotograferen en filmen in publieke ruimtes. Mits de personen niet het hoofdonderwerp zijn. Dit valt immers onder vrijheid van informatiegaring. 

Staat iemand in deze foto's herkenbaar in beeld dan kan de wet avg van toepassing zijn of de betrokkene kan zich beroepen op portret recht om publicatie te voorkomen mits hier een zwaarwegend belang voor is. Het hoeft dus niet zo te zijn dat dit toegekend wordt. Het is immers in principe toegestaan om te fotograferen en filmen in een openbare ruimte. Het verkopen van foto's en filmpjes met mensen duidelijk en herkenbaar in beeld mag daaraantegen niet zomaar, publiceren op Facebook, een eigen blog etc dan weer wel. 

In semi en besloten ruimtes tellen zwaardere regels. Ondanks dat de NS een publieke functie heeft is het  een semi-openbare ruimte. Aan het recht van privacy wordt dan ook meer gewicht toegekend. Je mag dus niet zomaar worden gefilmd of gefotografeerd. Tevens worden portret foto's ook gezien als persoonsgegevens(wet avg). Ook kunnen er andere regels van toepassing zijn door de NS. 

De mevrouw in kwestie had dus niet zomaar mogen fotograferen en had daar in principe toestemming voor nodig. Tevens mag zij deze foto's ook niet zomaar publiceren.

Hoe dan ook is de wetgeving rondom fotograferen en filmen complex.
[loit9g6] (score -4, diepte 0) Ik ben eerder benieuwd naar de achterliggende reden waarom jij zo uiterst berzorgd bent over je privacy😂

=== THREAD 1442dkv ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-06-08  SCORE: 18  REACTIES: 53
TITEL: vent: got advised insoles for the rest of my life
POST (source_id=post):
I've been feeling pain on the midfoot for over a week now, so I did the reasonable thing and reached out for a doctor.

After manipulating the foot for a bit to rule out fractures, he made me hop in place for a few seconds and declared I have flat feet and must wear insoles at all times for the rest of my life otherwise I will have arthrose. He lookes at my minimalist shoes, said they were bad because they are too flexible, that I need unbending soles and narrow toeboxes.

I asked about training possibilities, he said there are a few things to do, but that it would never be possible to really fix it and that I still need to use insoles forever. At elast he said I can use Birkenstocks (but they are the only allowed type of sandal).  

I'm going to look for other opinions, yet I am a bit spooked and upset. It feels like all the work I've put in in the last 4y was worthless, because from a quick evaluation it becomes obvious my feet are weak. I feel doomed with either this forever use of clutches or this impeding arthrose if I "choose to be stubborn and go against medical advice". 

I just wanted a dang xray to rule out stress fractures and a protocol to deal with inflammation.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jndbs9g] (score 27, diepte 0) I highly doubt he suggested narrow toeboxes. Aint no way any podologist worth a damn is going to suggest a narrow toebox.

Do get another opinion. I wouldn't trust this one for shit.
[jndc48n] (score 17, diepte 0) The book Older yet faster has a set of foot strengthening exercises which maybe of help.
[jndcnm6] (score 15, diepte 0) These doctors really just want a paycheck forever
[jndhiad] (score 15, diepte 0) I'll buy the birkenstocks and wear them while I recover from the pain, then start to ease back into minimalist shoes slowly.

Arch support is really good when you have an actual injury. Like a sling for your arm if you know what I mean.
[jne3i6v] (score 13, diepte 2) You're not crazy, they made the same suggestion to my mother based on her feet issue. Doc said she should literally not ever go without shoes except bedtime. Her feet look just a step or two better than those 100 year old chinese foot binding pictures.  


I don't really understand it.. her feet don't hurt as much anymore but she can barely walk around without the shoe support anymore..
[jneqns8] (score 8, diepte 1) That's kinda not at all related to being misinformed about podiatry. Overweight does not equal stupid.
[jne5x40] (score 7, diepte 0) How old is the doctor? There is some truth to what he says, obviously not about the narrow toe boxes. But insoles do prevent further deterioration of the foot shape (prevent further flattening). THey do nothing for the muscles that are supposed to prevent it though. You do need a specialist for fixing this though. Obviously not that one.

> It feels like all the work I've put in in the last 4y was worthless, because from a quick evaluation it becomes obvious my feet are weak.

What kind of work was that? Obviously you did something wrong. Identify the mistake and do not repeat it. From the information here I can not tell what it is that you did wrong.
[jndf9re] (score 6, diepte 1 OP) I was in disbelief, yet he did suggest that. Even made the gesture with the hand to emphasise it had to be snug fit, not broad.

I will definitely look for another opinion.
[jndj5fd] (score 6, diepte 1 OP) Yeah, that's the plan. Fortunately I already have Birkens and the weather is perfect for them.

Also for sport specific shoes that eventually require that (e.g. Spike track shoes) I wouldn't mind wearing an insole. I just hate getting this all or nothing doom decree and then having to figure stuff out alone.
[jneaavk] (score 6, diepte 2) I spent 2 months walking my 5k barefoot instead of running in whitins. started walking on hard ground, then pavement, then running in grass, then back to shoe running pavement (never should have put my shoes back on for streets, barefoot is the way) Then ice bags on top of my feet even if they didn't hurt. Then compression wrapped my feet at night. I also did mobility exercises like toe spreads and curls, curling my foot while balancing a ball on my toes. If you don't have lacrosse balls, get them. They're great for a lot of things. I keep one at work for back knots. and :) they bounce really well.

Something to keep in mind is that these types of muscular/joint injuries' don't usually come from form, they come from weakness. So if you're getting pain in the metatarsal, arch, achilleas, toes, calves, shins, or glutes; take a month to ice, stretch, strengthen, and cool off the running. If your skin has problems, it's your form.
[jnfcnbm] (score 6, diepte 3) > Your doc is not wrong. If you have flat feet then that means no more barefoot shoes. 

What? You can run barefoot or minimalist with flat feet. I've had flat feet all my life and you wouldn't catch me dead in a traditional shoe.
[jnfys31] (score 6, diepte 9) You can't assign a personal trainer to each patient so just splint the muscles so the entire issue is rapidly worsened instead? I mean, you recognize that makes no sense, right? You strengthen the muscles by not "supporting" them. If your problem is that you have a weak bicep, putting a cast on it "until its strong enough" is obviously nonsense right?
[jnfflh7] (score 5, diepte 7) This isn't a pot calling the kettle black kind of scenario. They're wrong because they're wrong, not because they're fat. You're projecting your trauma.

If you're having trouble finding affordable care in the US, you should try your luck with Planned Parenthood. They provide counseling and therapy at rates meant for the destitute.
[jnfsqi3] (score 5, diepte 5) Why would you try to improve the function of the structures that support the arch by splinting them forever? Splinting makes it weaker.

Anecdotal and all, but arch support *hurts* my feet. I very literally cannot run with arch support. I used to have chronic pain just walking around with it.

edit: re: doctors, I did actually have a podiatrist get *very* excited about my shoes last year lol
[jnfll50] (score 5, diepte 0) Ok like, my SO has flat-ish feet and mild arthritis and you know what? 
Wearing normal shoes for daily walking used to cause him a lot of pain especially for long distances.  He went to the orthopedist who recommended insoles.
Wearing the doc's recommended insoles made him worse.

He's been walking in Vivos since 2018 and we've been going for walks and hikes of maybe 30-35 km in one go and no issues.

I would take the doc with a huge heaping of salt.
[jnfxd44] (score 4, diepte 7) > Of course it won't improve the function. It's basically a replacement for what the muscles are supposed to do. That is far from an optimal solution. It is a compromise that aims at preventing the progression of the condition.

Why would you try to replace the function of a muscle with a splint instead of exercising the muscle so it gets stronger?
[jnf1pp2] (score 4, diepte 1 OP) Grabbing stuff with the foot, balancing on one foot, toe exercises, stretching, being barefoot. It's been 4y since I started minding my feet properly and at least 3 since I fully transitioned footwear, with the exception of climbing shoes for 2-4h/week. Important to note that I didn't use to run, just walk and hike.
[jnflzyw] (score 3, diepte 2) Frankly I wouldn't be surprised if there has been nothing about this topic in that doctor's training and thus they're just giving advice based on very low or no evidence. The narrow toebox sounds insane.
[jnql8yc] (score 3, diepte 2) Great book!!! 
I have one flat foot from shattering my Calcaneus 30+yrs ago.. I’ve done lots from OYF plus some stuff my PT recommended… do the work and you’ll see results..

My advice- step in to some water and then make foot marks on concrete- and immediately take. Picture.. you can compare the pic to “arch guides” online.. put the pic in a “note app” with the date.. now start the work, and do the test again in 6-8wks.. take a pic, wash, rinse, repeat.. after a year, 18 months, you will see the difference..

My favorite for strengthening the arch was the Mobo Board.. effective and fun!!

My results-
After a couple years focused on restoring my destroyed arch on my left foot- it is now higher than my right!!! 😂
[jndfm08] (score 3, diepte 1 OP) Right? He was basically telling me to wrap my foot to immobility, which would further weaken it and reinforce the need for all of this. So disheartening.
[jnexnrk] (score 3, diepte 5) No, I didn't just learn about one of the many cognitive biases that people are suseptible to. All I'm pointing out, is that people do things they know are wrong or stupid, despite knowing the consequences, and these choices have zero bearing on their knowledge in other areas. They're not correlative.

It would appear you're really fucking triggered by fat people, probably from past trauma as you've pointed out. You need psychiatric help.
[jnfx98f] (score 3, diepte 8) Man, going to therapy had actually been a dream of mine for years. Almost all of my friends are on therapy waiting lists and have been for years. I live in that sweet and massive American grey area where I make too much for assistance but enough to raise a family. I pay $175/mo through work for only my insurance and I'm not going to then pay $150 a week to find out why school bullies made me feel bad and it's not nice to think it's grotesque when someone continues to make themselves into a basic shape instead of a human shape, to then tell me what I'm doing is wrong because I got a boo-boo.

No thanks, I'll keep running and lifting.

Edit: look, I'm aware I'm an asshole. For that general statement, I'd like to go to therapy. But how are you defending the intelligence of a morbidly obese PHD telling me that this extremely basic survival activity is unhealthy?
[jnfxvp0] (score 3, diepte 9) A good therapist will use conversation techniques and history based analysis coupled with CBT (cognitive behavioral therapy).

Just try to have a little more compassion. People can get fat, really fat even. They're not just fat though, they're people.
[jnf0rpe] (score 3, diepte 1 OP) The doctor was young. In his 30s or less. 

"The work" was spending more and more time barefoot and in minimal shoes, doing balancing exercises, minding my walking form.

The mistake? I joined a club to prepare for a physical admission test and started running with a pressure for performance. Since I had few time to prepare, I didn't ease into it, rather went head on for 3 months. Now it's past, but I enjoyed the preparation and would like to keep it up. However good my body reacted to the preparation, the feet didn't follow amd this pain showed up. Now I need to figure out how to go about it.
[jnf7db8] (score 3, diepte 0) I went to a podiatrist and he also made very similar comments about the necessity of insoles and doing away with barefoot footwear because I have collapsed arches (my feet become flat under load). I just nodded but ignored him. 

In my opinion, a huge portion of those of Asian descent (me being one of those people) have flat feet/collapsed arches. If it was really such a significant problem, I feel like our feet would have been selected out of the gene pool more. Throughout history across the entire eastern Asian continent to this day, people have been getting on without supportive footwear. Something to consider. 

Definitely find a second opinion from barefoot-friendly specialists.
[jngqu6r] (score 3, diepte 0) How about upload a video of these supposed tests so we can be the judge? I was told at 12 years old I'll never be able to walk without insoles the rest of my life. Guess what my feet are still flat many many years later but walking barefoot causes no issues for me.
[jndfbk1] (score 2, diepte 1 OP) Cool, I'll check it out for more ideas, tks!
[jnhu24k] (score 2, diepte 1) I totally recommend this too. Having had completely flat probating feet initially- I now have medium/high arches and need no foot support.
[jnjp218] (score 2, diepte 5) You actually didn't say *he* was over 400 lbs, you said "that thing" was. That's a level of dehumanization that was just truly unnecessary. He's a fat man, a morbidly obese man even, but still a man, not a "thing."

Gonna also say that the doc being wrong about foot health (as many podiatrists unfortunately are) is an unrelated topic to his weight.

It does sound like you're dealing with projected self hate and etc. I can't get therapy either, it's such a financial burden that I feel like just having the money the therapy costs does more for my mental health. But you can have this for free, judging and hating others comes from judging and hating the self. You even went there within a few comments, justifying your hatred for him by talking about your own experiences with your weight. Because you don't know this doc as a person, you don't know his life, you don't know how he got fat, or if he actually lost any weight to get to that weight and used to be heavier, you don't know what physical and mental health stuff he's up against, you just felt your own internal self-hate and judgement and externalized/projected it. Which means letting that go means forgiving yourself, or something.
[jnf3c5m] (score 2, diepte 3 OP) I never knew to have flat feet. Just this week, within 40s of evaluation, did I get this prescription. 

As a kid I wore orthopedic boots until age... 9 or something, like most of my classmates, it was the craze back in the 90s,and then I got released into normal footwear and that was the end of feet talk for me. 

4y ago due to hip tendinitis from too much climbing/cycling I came across barefoot talk, started trying it and noticed it did wonders for me, so I stayed on track.
[jngiulo] (score 2, diepte 11) What specifically is the damage you're saying is worsening without a splint? Is it muscle weakness or is it something else? Because if it's muscle weakness the splint is making is worse. 

> In a perfect world you get a personal doctor assigned just to you, a personal trainer, a dietary adviser and a nurse. It's just not very realistic.

Okay, so if you *did* get all these professionals assigned to you, you wouldn't ever need arch support?

> This is a complicated problem. You think you have the solution to it? Everyone else is stupid? Then you have a lot to learn.

...yes. Because I have had genetic flat feet my whole life and I used to have severe problems with them and now I do not. I no longer have problems with them because I followed a specific philosophy of naturalistic running and foot strengthening, and that made them better. I am currently posting about that on the subreddit dedicated to that running philosophy. I'm not sure why you're getting so mad that someone in the barefoot running subreddit is espousing the principles of naturalistic running. This isn't *my* idea, this is barefoot running 101.
[jnfh746] (score 2, diepte 0) Watch this, it will make you feel better!

https://youtu.be/8--3zzpZNiA

https://youtu.be/XTfhKUZWd0E
[jnfzt75] (score 2, diepte 0) Couldn't you just put some superfeet in your minimalist shoes? I was told I have flat feet too, had shin splints and pain when I was younger in hiking boots. Now the problem is gone and I transitioned to full time BF shoes fully over a year with only improvement.
[jnjph2a] (score 2, diepte 0) Did he even give you the xray? If not, time to second opinion, and deffo 1-star the first guy if an xray *does* find stress fractures.
[jx2twii] (score 2, diepte 1) Hey, I hope your foot pain got bettet any update?
[jx3kwpf] (score 2, diepte 2 OP) Hey tks a lot for caring!

It's gotten definitely better. I went to physiotherapy sessions in which they manipulated foot, knee and waist as well as electrotheraphy on the foot and ankle. The first session already brought a significant decrease in pain and it kept getting better as we introduced some specific exercises.

During the pain I was mostly wearing birkenstock as it didn't make jt hurt, then I started easing back into my normal minimalist shoes.

For my athletic trainings I started using spiked shoes, which have been very helpful with the intensity of the activity. 

As for the insole, my second doctor appointment reframed it in terms of orthotic support we're trying to overcome (instead of use it for life) so I'm trying to get a compromise with it, wearing it a bit some days as per instructions, and trying to think of it as a reminder of proper foot position and muscle activation instead of letting the feet just lay there.

Overall I don't feel any pain anymore.
[jndzv9y] (score 1, diepte 0) When I was first transitioning into minimalist shoes I had top metatarsal pain that persisted for a month, so I got a referral form my doctor. The thing that walked in was 400+lbs and told me these flexible and non-cushioned shoes are going to destroy my joints and flatten my feet just walking in them. Running is bad for you but if you insist, wear something like hokas or round bottom nikes. what a waste of $140 and a whole lot of the global food supply.
[jnetwxt] (score 1, diepte 3) Cognitive dissonance would tell us otherwise.
[jnf9r8s] (score 1, diepte 6) > You need psychiatric help.

Well you're not wrong there. Too bad this America and even if I could afford it I would have to wait a year to try one out then wait another if I don't like them.

I'm pretty sure being morbidly obese would do a number on someone's feet. I'm not taking running health advice from someone who who can barely walk. That's like taking writing advice from someone who cant read.
[jnffcnd] (score 1, diepte 4) > I never knew to have flat feet. Just this week, within 40s of evaluation, did I get this prescription. 

You don't need more than 40s to diagnose flat feet.

> As a kid I wore orthopedic boots until age... 9 or something, like most of my classmates, it was the craze back in the 90s,and then I got released into normal footwear and that was the end of feet talk for me.

So, no doctor has looked at your feet until recently? And you did not notice any changes? 

I guess it does not matter. I was just curious if this might be due to the transition process gone bad, because in another post on this sub someone said that they developed flat feet during transition. I did not know that this could happen but it could be a possibility if some factors coincide. A concerning piece of information for sure.
[jngb9j8] (score 1, diepte 5 OP) I had no cause to check the feet before this pain.

 Noticed changes during the transition were feet getting broader, more space between toes, improvement in hip mobility and knee discomfort.
[jnenye7] (score 1, diepte 0) What kind of foot strengthening and mobility exercises are you doing??
[jnh3b7l] (score 1, diepte 0) Try r/footfunction also for some more informed perspectives
[jnwbke6] (score 1, diepte 0) [https://www.instagram.com/reel/CtYJjoGxDjG/?igshid=Y2IzZGU1MTFhOQ==](https://www.instagram.com/reel/CtYJjoGxDjG/?igshid=Y2IzZGU1MTFhOQ==)
(9 reacties met lagere score weggelaten)

=== THREAD 1mddth6 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-07-30  SCORE: 13  REACTIES: 53
TITEL: Everyday Boots - Comparing Redwings, Solovair, and Thursday and are Danner's/White's still worth it after LaCrosse Footwear buyout?
POST (source_id=post):
Good afternoon. I'm in the market for a new pair of black general-purpose boots. I don't specifically need work boots as I work security, but I fell in love with my boots during my military days and prefer to wear them over black shoes. I recently tried to buy a pair of HOKAs but they look stupid and make me feel like an invalid so I'm back to boot shopping with an eye towards stepping it up a notch in quality.

I currently wear a pair of Wolverine Floorhand waterproof boots ($109.95) which have lasted a commendable 2 years but are splitting and deteriorating due to road-salt damage. I have no major gripes with them but want to find a better fit and satisfy my vanity.

I'm trying to get a comprehensive idea of the offerings out there so I only have several requirements:

1. Black 

2. Comfortable for all day walking and standing. Some heels are not great for standing all day.

3. Mostly leather construction and water-resistant/proof

4. Speedhooks, a zipper system, or an alternative lacing system like Redwings BOA

In terms with price, I was initially going to aim at around $200 or double the price of what I usually pay. Unfortunately, some of the better boot-makers struggle to make that price point so I was forced to reconsider. I'm still not willing to drop $500+ on a pair of boots, but I could throw down up to $400 without feeling too bad about it. 

This price point eliminates most of the Wesco offerings by the likes of Nick's/White's/Frank's, but the first pair I'm considering is a pair of White's that is only $370(!). The Perry 8" looks great but it also might be one of, if not the cheapest pair of boots that White's sells. What I'm wondering if that price reflects a dropoff in quality since the company was purchased in 2013. I'm hoping that a pair of White's is a pair of Whites but I have no first-hand experience.

If the Perry is the cheapest offering of White's, I'm also looking at the most expensive model of another boot-maker, the Thursday Boot Company. The Challenger from their Black Label collection boasts a similar price tag ($349) and top-quality materials and all-leather construction and comes with three sets of laces. They may put more care and craftsmanship into their best shoe that a company like White's puts into their least expensive but I don't know. I'm hoping that someone reading this might. I also haven't heard of Thursday Boot Co which may just be my own ignorance.

The third option is Redwing's iconic Iron Ranger 6" in black harness leather. Many people tout the virtues of this shoe so I won't get into it here. What I'm mainly concerned about is their comfort level. I've not much experience with heels so I don't know if these might need their better insoles, which is another $70. I know that these boots are wildly popular, but I also know that they've been co-opted by the Hipster community and might only be appealing because of their aesthetic. Then again, it might be the most tried and trusted model in this list. If anyone swears by these shoes, please tell me why.

At around the same time LaCrosse bought out White's, they also bought Danner, which is the maker of the fourth boot I'm looking at. I really like the look of their Bull Run Moc Toe model. The white sole is a little wild but I'm cool with it. This choice and the next reflect a slightly cheaper price point at $260, but that's still a lot of money and should be able to purchase a damn good shoe. But I've read that their leathers have been getting thinner and their QC has gone to pieces since they were sold. Any accounts would be helpful.

Fifth and last is a little different. I used to wear pebbled leather waterproof boots from Doc Martens, back when they still made good shoes. The same shoe, 20 years later, is now sold by Solovair. I'm not looking at the same shoe I once wore, but rather their Black Greasy 8 Eye Zip Derby Boot. These don't have speedhooks and instead use a side-zipper, which I've never tried before. These are also the cheapest option by a stretch at $229. I may buy these regardless of any other purchases for their being waterproof. Snow and road salt always does a number on my shoes.

TL;DR: I have $400. What do? I'm really just looking for experiences with these shoes and companies.

1. White's Perry 8"                            $370
   1. Made in America
   2. Full-grain water-resistant leather upper, Vibram sole
   3. Good-year welt
   4. Resoleable
2. Thursday Challenger                      $349
   1. Made in Mexico, Portugal, Spain or USA.
   2. Italian Teacore leather upper, double stitched, full leather toe cap overlay, fully gusseted tongue, 8mm leather midsole, full vachetta leather insole, leather shanks, counter and toe box reinforcement, Starfit heel pad, 22mm stacked leather woodsman heel, Vibram sole
3. Redwings Iron Ranger                    $350
   1. Made in America
   2. Leather insoles, cork midsole, Vibram sole
4. Danner Bull Run Moc Toe               $270
   1. Made in America w/ imported materials
   2. Full-grain leather upper, fiberglass shank, Danner Wedge outsole
5. Solovair Greasy 8 Zip Derby Boot   $229
   1. Made in England
   2. Greasy Leather upper, good-year welt

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n60uypd] (score 22, diepte 0) Have you looked at thorogood? They’re my everyday work boot.
[n60wi1a] (score 17, diepte 0) Went down this rabbit hole myself a year or so ago. I liked what I saw in White’s, but could t force myself to pull the trigger due to price. I have owned multiple pairs of redwings between probably 2009-2022 and could confidently say I’d get about a year, maybe two out of a pair and after that 13 year stretch was left with the sense that I wasn’t getting what I was paying for with redwing. Ended up rolling the dice on Thorogoods…online reviews seem favorable, so I thought they were worth a shot. I bought my first pair in 2022 and legitimately wore them 7 days a week all day doing whatever in them as a “test” of sorts. Construction, hunting, tree work, automotive work, you name. Anything I could subject them to, I’d do it. So far 3 years into the abuse and the better part of 1000 miles later, they’re still fairly comfortable and hold together well. I wouldn’t consider the Thorogoods BIFL, but I think the value proposition is there.
[n61s5d6] (score 7, diepte 1) And union made
[n616z0g] (score 7, diepte 0) r/goodyearwelt
[n619eno] (score 6, diepte 1) My favorite shop boots ever.  They don't have an aggressive tread so they're not great for climbing etc, but all day on a concrete floor there is nothing i've found to be better.  Ever year or two you can send them in and they'll resole them, re condition them and replace their laces for $90.  I do think the soles are a bit softer on them, which adds to the comfort, but it does mean they wear out slightly quicker, but the construction of the leather has held up better than my Red Wings and my Danner's both of which needed multiple leather repairs in addition to being resoled.
[n61447b] (score 6, diepte 0) My everyday “beater” boot (not kept super clean) are my Thorogoods. They’re more comfortable than my sneakers
[n612c9k] (score 5, diepte 0) I have both the redoing Iron Rangers and multiple pairs of Danners. Both are excellent, but Danners are FAR more comfortable.
[n614bq6] (score 5, diepte 0) Check out the Red Wing Blacksmiths over the Iron Rangers. In my opinion, they are far more flexible outfit wise. They can be worn casually or semi formally.
[n61biiu] (score 5, diepte 0) I own the Danner Bull Run (Non Moc Toe) and the Redwing Classic Moc 6”. The Danners are significantly more comfortable, the leather is more pliable and the sole is more plush. Redwings have a reputation for being more rigid and those Iron Rangers are especially harsh compared to a boot with a work sole or lug sole. 

I tried on a pair of Thorogood 8” Moc Toe boots at Boot Barn a while back and really liked the fit of those, too. Felt comparable to the Danners.
[n627lhb] (score 4, diepte 2) No leather boot is fully waterproof. Closest might be the Russell Moccasin with their famous moc toe double stitching but firstly those are waaaay over the budget, and secondly leather just isn't waterproof. You can heavily wax/condition leather to make it very water resistant though. I've also heard that goretex lining in leather leads to boots that don't breathe so you get sweaty feet, and the lining breaks down quicker than leather does, so I have avoided that. There's some debate as to whether gold year welt or stitch down is more waterproof but I think the general consensus is if you want a heavily water resistant leather boot, go for something with as few pieces of leather as you can so there's fewer stitches, get a rough out leather and wax the crap out of it. I reckon a rough out Numzaan from Jim Green would be about as water resistant as any leather boot short of a Russell.
[n61y45d] (score 3, diepte 1) +1 for Thorogood. I've had them for a year working a warehouse job, and two years of fabrication. All they need is some saddle soap and beeswax and they'll be brand new again.
[n617pb8] (score 3, diepte 0) White’s. no question. 

look up Baker’s Boots in OR, and have a pair custom made to your feet. they will send a booklet with instructions on measuring your feet. you can send them back for any adjustments if needed. 

i’ve had a pair for near a decade. solid construction. i own eight pairs of cowboy boots, a couple pairs of handmade fancy dress boots. have had Redwings in the past. White’s are built better than any of them. thick, quality leather. great customer service.

i also have a couple buddies who have pairs and no complaints there either. one buddy has a pair of slightly cheaper custom boots, i think Baker’s own brand or Drew’s Boots. they were ~$100 cheaper, and he hasn’t had any issues with those.
[n618n5h] (score 3, diepte 0) Jim Green boots have served me well.
[n61dhj9] (score 3, diepte 0) I've been wearing bull runs in a steel toe for over a decade at work. They really do look great and are much slimmer and less "clown shoe" looking than red wing mocs and thorogoods. I also have a pair to wear outside of work because they're so great looking and comfortable to wear.
[n60r7qg] (score 2, diepte 0) Hello /u/Bershirker! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[n61st9d] (score 2, diepte 1) Second this. I got a pair of moc toe boots e years ago for just over $200. They have worn beautifully and are super comfy.
[n63klll] (score 2, diepte 1) Same. And they have a version that looks exactly like those danners for a few dollars cheaper. 

I dont know anyone thats tried both danner and throgood that doesn't prefer throgood.
[n60y66h] (score 2, diepte 1 OP) I've heard good things about them as work boots. I'm not sure why I didn't consider them. Might need to take a better look. Thanks.
[n61ffc2] (score 2, diepte 1) Whites has 20% off sales at least twice a year. If I remember correctly, it’s usually around Black Friday and around Fathers Day. Perry’s are always included in the sale.

My Perry’s are rock solid after several years. Can’t remember exactly how long it was when I bought them but at least 4 years. But mine aren’t really used for work. I have an office job.
[n611td6] (score 2, diepte 0) I swear by Thursday Boots. Have owned several pair, and am wearing my Casa Motos atm. Oldest pairs are due for a re-sole, but other than that inevitable wear & tear, they hold up very well and gain character as they're broken in. Can't speak highly enough of Thursday, especially as the matter of value / $ is concerned.

Given proper upkeep, they last.
[n619trm] (score 2, diepte 0) My partner is in the trades and wears the Bull Moc as his daily, most of his co workers as well. We have to replace them every year or so, which is the longest he has ever had work boots, including Red Wings and Danner Quarries. He has a pair of Whites that he has had resoled a couple times but they ultimately aren’t as comfortable as the Mocs for the work he does.
[n61aa4e] (score 2, diepte 0) My wife has Solovairs and she had issues with them but the customer service was really nice about it
[n61bl6l] (score 2, diepte 0) Lanx are new guys on the block in the UK, great boots.
[n648p2n] (score 2, diepte 0) I’ve had or do have basixally all the boots you’ve listed and wear them hard and often.  Hands down, and it’s not even close, my White’s Perry’s are by far the most comfortable boots I’ve ever worn and after 3 seasons of all the elements and climates and geographies you could dream up, there’s barely a stitch out of place.  Sometimes I just stare at the leather and think “these look better than they did last time I wore them. Wtf?” They are worth every penny three times over. 100% get the Whites. Thursday is like the other guy said, office boots for a look but not actually rugged. Iron Rangers are a staple for a reason, you’ll never be disappointed but you also won’t be sexually attracted to them. The White’s you’re going to start wearing cologne and going to the gym to try and make a good impression for the next time you see each other. Maybe you will, maybe they’ll just not be there one day. It’s a gamble worth taking.
[n60r7p2] (score 1, diepte 0) Hello /u/Bershirker! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[n62n170] (score 1, diepte 1) Weird. I'm going on 5 years with my redwings and they don't even look beat up.
[n613pia] (score 1, diepte 0) GUIDI or bust
[n613x5a] (score 1, diepte 0) I think I’d be leaning heavily toward White’s though something with a lower ankle. I haven’t had any experience of these boots specifically. I think Thursday lean a bit too fashion for me. If you’re after work boots then buy them from a work boot company. 

Red Wing, well they’re hugely popular, but whenever I’ve handled them I’ve not been overly impressed. I think there are better options, with better leathers and not being American, I like to buy my stuff from places with better workers rights than the USA. The last part is a bit of a joke. Kinda.
[n61740g] (score 1, diepte 1) Workers in america are still better off than most other places in the world. I'm not s fan of the current admin and love to hate on the current state of our country as much as anyone. Unless you're getting products made in certain European countries it could be much worse
[n61cpct] (score 1, diepte 3) For sure. Just making sure you don't think we have it as bad as poor factory workers in Asia or South America.
[n63u22m] (score 1, diepte 1) Love my blacksmiths.  Had them for six years and I am now looking to get them resoled.  The uppers are still in amazing shape.  NB, I work at a desk.
[n614tp5] (score 1, diepte 0) I have a pair of Perry 6 in 10.5 I'm looking to sell.
[n61d9rl] (score 1, diepte 1) Jim Greens are great but if OP is really valuing waterproofing, I don’t think they have any boots they bill as “waterproof”. I know that they have describe their double layers of leather to help with water resistance. 

The African Rangers almost seem like a cross between high-tops and boots. It looks like they’ve got a pre-order now for African Rangers with a composite toe cap which should make a bunch of folks that have work places that require toe protection happy.
[n66yu27] (score 1, diepte 3) This right here. Leather boots aren't waterproof without some sort of rubber lining... and a rubber lining makes it super sweaty. Not to mention, once you get a bit of water in a waterproof boot, its not going to dry quickly.
[n61ezu3] (score 1, diepte 0) I bought a pair of the Perry Selects last year during a sale and absolutely love them. Maybe the most comfortable boot I’ve ever owned.
[n61j6vo] (score 1, diepte 0) What environment do you do security in? Personally I’d throw out the fashion boots that are on the list; the Thursdays and Iron Ranger.
[n624w7j] (score 1, diepte 1 OP) I work in an arena. Hard floors, concrete, asphalt, and ice. I need something with a little bounce. I'm thinking you're right about those two being out.
[n61ll8x] (score 1, diepte 0) If working security, you’re standing still and scratching  your ass, so buy the Solivairs and save some money.
[n61qgye] (score 1, diepte 0) I have a 6” pair of Perry selects. I don’t work in them, but they are extremely comfortable and seem to be very durable. There has been no drop in quality as far as that boot goes. Buy with confidence.
[n61sfok] (score 1, diepte 0) Thursdays are designed for office guys trying to look rugged. They aren't anywhere close to the other brands listed. Also their qc is terrible.
[n61uy9v] (score 1, diepte 0) I don't have anything to add, but commenting so this thread gets traction and saving for next time I'm shopping for a pair of black boots. My black All Saints look great but idk if I have confidence in them long term.
[n61xtdo] (score 1, diepte 0) Go for whites, wait for their 20% off sale and get the perry at around $300. I love my perry select.


If you dive into the Rose Anvil Channel you'll find the whites perry highly rated compared to almost every other boot. Red wing is comparable, and they do factory sales you can grab for around $200 just gotta look for it.
[n625tfa] (score 1, diepte 1 OP) Good tip. Do they hold their 20% sale often or is it an annual thing?
[n62bgeh] (score 1, diepte 2) It's at least a couple times a year. They did one recently, like a couple months ago, so it might be another couple months. They do have a big annual sale but I'm 95% sure they do other smallerish sales.
[n62731h] (score 1, diepte 0) I have multiple pairs of red wing and thorogood mocs. My Whites Perry Selects are in another league entirely.
[n6286gl] (score 1, diepte 0) Have you looked into Parkhurst, Truman or Grant Stone? Very well made boots that are almost exclusively leather, slightly less overbuilt than Whites and other PNW brands and at a more reasonable price. Also heard good things at a lower price point from Urban Wolf Club. And Jim Green might fit the bill for you, maybe a Numzaan or Baobab
[n62a0h7] (score 1, diepte 0) I'm going to throw out Thursday boots, Heritage, Captain, as an option as well. I was incredibly impressed with their materials and build quality. They are way beefier than Thursday's normal boots. And very well priced for that beefy leather and construction.
[n62lu84] (score 1, diepte 0) I don't want to stifle discussion on good BIFL brands, but there is another option. Google something like 'custom boots <your town>' - you might find a local shoemaker who can make a boot exactly as you like, and when comparing to quality BIFL brands, it will probably be competitive on price too.
[n62nh08] (score 1, diepte 0) What size are you? I have the whites 8" in black but they are too small. Maybe 10 or so wears so basically brand new. Been meaning to sell them so I can buy the correct size.
[n62nvas] (score 1, diepte 0) white's 100% recommended
[n63iwpi] (score 1, diepte 0) If you like black boots due to your time in the military, then you should look into a pair of Belleville Boots.
(3 reacties met lagere score weggelaten)

