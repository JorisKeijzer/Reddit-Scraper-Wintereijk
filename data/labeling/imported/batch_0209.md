# Label-batch batch_0209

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
Schrijf het resultaat naar `batch_0209.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1lre0n8, fctvxv, 368i1x).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1lre0n8 ===
SUBREDDIT: r/nederlands
DATUM: 2025-07-04  SCORE: 0  REACTIES: 51
TITEL: Voetenfetisj, wat denk je er van?
POST (source_id=post):
‘Een voetenfetisj wordt in verband gebracht met de hersenen en de manier waarop ze informatie verwerken. De hersengebieden die signalen van de voeten en de genitaliën ontvangen, liggen dicht bij elkaar, wat kan leiden tot een verbinding tussen beide.’

Ik wil het niet persé leuk vinden, maar mijn hersenen werken nou eenmaal op die manier. Mijn vrouw vond het in het begin wat vreemd, maar inmiddels geniet ze van de massages en de sandalen die ik regelmatig voor haar koop. Het hoort er inmiddels alweer jaren bij, bij ons. 

Ik ben wel benieuwd hoe er in 2025 wordt aangekeken tegen een voetenfetisj! Ben ik een vreemde engerd, of valt het allemaal wel mee?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n19ylhx] (score 22, diepte 0) Ik snap het niet. Die neuronen-connectie bestaat niet in mijn brein. Maar leuk voor wie daar wel iets mee heeft. No judgement.
[n19z4d1] (score 14, diepte 0) Het is niet mijn ding maar al met al lijkt het mij een onschuldige fetish dus voor degene die het leuk vinden, doe je ding.
[n1a2ihg] (score 7, diepte 1) Het is misschien wel de meest onschuldige fetish die er bestaat.
[n19z7t2] (score 7, diepte 0) Ieder zijn ding. Ik vind voeten zelf echt vies ook al zien ze er soms schoon uit.
[n19ynst] (score 5, diepte 0) Ik vind het niet gek ook al heb ik er zelf niks mee. Denk ook dat het één van de meest voorkomende fetisjen is.
[n19yoxb] (score 5, diepte 0) Ik vind voeten zelf afgrijselijk, dus ik begrijp het niet, maar ieder zijn ding.
[n19z8ht] (score 5, diepte 0) De meeste mannen raken opgewonden als ze een paar ronde lijntjes zien bij een vrouw. De meeste vrouwen raken opgewonden als ze een paar rechte lijntjes zien op de buik van een man.

Eigenlijk is dat net zo stom als opgewonden raken van de vorm van een voet.
[n1a5txg] (score 5, diepte 2) Mooie voeten = teken van gezondheid, en kan goed weglopen voor tijgers. Het is vaak pseudowetenschappelijk, en vaak cultureel.

Wasbordjes hebben ook weinig te maken met daadwerkelijke kracht, de meest sterke strongmen hebben allemaal een beetje vet.

En je zou ook kunnen zeggen dat dikke mensen = veel eten = welvaart = goed voor babies, maar die vlieger gaat ook niet meer op.
[n19yomf] (score 3, diepte 0) Niet mijn ding, maar leef je uit.
[n19yxjm] (score 3, diepte 0) Ik heb er niks mee maar zie het probleem er ook niet van. 
Zolang niemand er last van heeft en jullie het beiden leuk vinden
[n1a2nuq] (score 3, diepte 2) Daarom houdt hij ook niet van dwergen, de geslachtsdelen zitten namelijk te dicht op de vloer.
[n19zq7g] (score 3, diepte 1) Nee, want dat is biologisch de bedoeling. Wasbordje = sterke man en kan voor nageslacht zorgen. Grote borsten en kont = kan vast goed baby's verzorgen. Net zoals een baviaan op een grote aars valt.

Vallen op voeten is letterlijk een foutje in de hersenen. Niet erg, maar wel een foutje.
[n19zi8w] (score 3, diepte 0) Op Pornhub is de tag 'voetenfetisj' net zo populair als 'roodharig'.
[n19zpxh] (score 3, diepte 0) Dikke prima toch. Geen stukje van het lichaam waar geen schoonheid in gevonden kan worden.
[n19yzm4] (score 2, diepte 1) Wat is volgens jou een zeer veel voorkomende fetish?
[n1a03nw] (score 2, diepte 2) Kan geen harde cijfers vinden over hoeveel procent er een echte fetish voor heeft, maar volgens paychologen Dr. Chris Gosselin en Dr. Glenn Wilson in hun boek Sexual Variations: Fetishism, Sadomasochism and Transvestism (gelubliceerd in 1980 dus dat was destijds de voorkeursterm) zitten voeten in de top 3 naast haar en handen, en volgens Dr. Justin Lehmiller van het Kinsey Institute heeft 14% van de mensen die hij geïnterviewd heeft toegegeven dat ze weleens over voeten gefantaseerd hebben waarbij die in een prominente rol in die fantasie innamen.
[n1abcf2] (score 2, diepte 1) Als de "ontvanger" akkoord is, is er niks aan de hand. Als je in het wilde weg aan iemands tenen gaat zitten lebberen wordt het een heel ander verhaal.
[n1a4n9q] (score 2, diepte 2) Iemand die op voeten valt simpelweg omdat z'n hersenen zo zijn bedraad, is toch ongeveer net zo gek als iemand die op borsten valt simpelweg omdat z'n hersenen zo zijn bedraad?  

Ja, het één heeft een evolutionaire oorsprong en het ander is een foutje wat er nog niet uit is geëvolueerd. Echter, als iemand op voeten valt, denk ik eerder "Prima, niet voor mij, maar doe je ding" dan "Iew, wat walgelijk."
[n19znwy] (score 2, diepte 0) Ik vind blote voeten juist een afknapper, zo zie je maar.. 🤷🏻
[n1a0b59] (score 2, diepte 0) Volgens mij is het een vrij onschuldige fetisj als je kijkt naar wat mensen nog meer kunnen verzinnen. Het wordt alleen soms in kwaad daglicht gezet omdat er van die creeps tussenzitten die om gedragen sokken en zo gaan vragen. Maar goed, dat zegt meer over het individu dan wat anders.
[n1a1nv6] (score 2, diepte 0) Niet iedereen die in een hoekje van de kamer naar zijn voeten zit te staren is verlegen.
[n1a1p4m] (score 2, diepte 0) Ik (m) vind mooie kleine verzorgde  vrouwenvoeten met gelakte nagels mooi. Maar wil niet zeggen dat ik elke vrouwenvoet mooi vind. 75 niet, 25% wel
[n1a1qgl] (score 2, diepte 0) Ik vind het erg laagvloers, maar het loopt mij niet in de weg.
[n1adltl] (score 2, diepte 0) Ik vind het echt helemaal normaal! Als een man van schone, verzorgde voeten houd. Kinda hot.
[n1ak1u5] (score 2, diepte 0) Zou niet weten maar de ene footjob die ik kreeg was best een ervaring
[n1aqx2p] (score 1, diepte 3) Gelubriceerd👌
[n1a1fgw] (score 1, diepte 1) Wat vind je er vies aan? Dicht bij de "vieze" vloer?
[n1g3se8] (score 1, diepte 3) 😂
[n1ao5gz] (score 1, diepte 2) Dat en het idee dat ze de heledag opgesloten zitten in sokken en of schoenen
[n1an1qw] (score 1, diepte 3) Dat laatste was met name het geval toen Rubens vrouwen schilderde, maar inmiddels is daar een andere mening over ontstaan door de algemene toename van de welvaart.en zelfs eerder andersom. Wat voller eet meer goedkopere snacks en is minder welvarend dan iemand die wel gezond kan eten (dat dus over het algemeen gezonder is)
[n19za13] (score 1, diepte 0) Doe niet aan kink-shamen maar ik snap t niet
[n19zwuc] (score 1, diepte 0) Zolang je legale kinks hebt en de gene waarmee je ze beleefd het ook prima vind zeg ik op mijn beurt geniet er gewoon van! Ieder zijn ding, zolang je je kink maar niet opdringt aan anderen die er niet omvragen.  Nee kink shamen vind ik pas walgelijk! Doe lekker waar je zin in hebt en geniet er vooral van. 

Als je ziet wat voor een kinks mensen allemaal hebben valt een voeten fetisj echt nog reuze mee. Ik kan me voorstelen dat als je bijvoorbeeld een poep fetisj hebt een stuk lastiger word om een partner te vinden die daar ook van houd
[n19zxv0] (score 1, diepte 0) Het niet snappen is nu letterlijk het punt van de voetenfetisj. Het is een 'foutje' in de hersenen, dus mensen die het niet hebben, zullen het nooit begrijpen en andersom ook niet. 

Net zoals een homoseksuele en een heteroseksuele man het nooit eens zullen worden over welk geslacht aantrekkelijker is.
[n1a011s] (score 1, diepte 0) YKINMKBYOK en zo, heb er zelf niks mee maar you do you.
[n1a2d6p] (score 1, diepte 1) Deze! Met rode nagellak 🫣 is prachtig !
[n1a2mw9] (score 1, diepte 1 OP) Mee eens hoor! Wou niet te veel in detail treden, maar zeker niet alle vrouwenvoeten zijn mooi..
[n1a1z6r] (score 1, diepte 0) Ik snap er niks van, ik vind voeten op z'n best 'okay'. Maar als jij er blij van wordt, prima toch? Wat ik *wel* een ding vind zijn de types die op de meest ongepaste opmerkingen moeten maken.
[n1a29az] (score 1, diepte 0) Ik moet altijd aan schoenen denken als ik geslachtsdelen zie
[n1a2kom] (score 1, diepte 0) Gap, doe lekker wat je wilt. Ik wordt er niet warm of koud van, maar als jij van voeten houdt wens ik je het allerbeste. Sterker nog, ben nog steeds op zoek naar een website waar ik foto’s van de voeten van mijn vrouw kan verkopen.
[n1a9qab] (score 1, diepte 0) Also het niet voor last zorgt ben ik er zeker niet tegen. Tot nu toe heb ik er geen last van gehad een mensen die het hebben lijken er plezier uit te halen, dus doe lekker.
[n1aadn2] (score 1, diepte 0) Ik heb wel de ‘omgekeerde’ variant: ik heb een ‘lelijkevoetenfobie’. 

Goed, ik begrijp dat je aan je genen weinig kunt veranderen dus wanneer je [geen ‘Egyptische’ voet hebt of zelfs het modelletje ‘Keltisch’](https://blog.myheritage.nl/2014/09/uw-voeten-geven-het-antwoord-op-waar-u-vandaan-komt/) dan heb je simpelweg pech. Die aanleg krijg je simpelweg mee van je (voor)ouders. 

Wat je wel kunt doen, is ze een beetje ‘verzorgen’. Zeker als vrouw zijnde kun je nogal een statement maken met een regelmatige pedicure, schoon fris ingeölied en netjes gelakt: je neemt je persoonlijke verzorging serieus, je bent hygiënisch en waarschijnlijk ook schoon en net thuis.

Heb je dan pech met een uitgesproken ‘Griekse’ of ‘Duitse’ voet, prijs je dan gelukkig met het permanent kunnen dragen van sneakers of pumps. Dan hou je het voor iedereen prettig.
[n1aam24] (score 1, diepte 1 OP) Oh maar met lelijke of onverzorgde voeten heb ik ook niks hoor ;)
[n1aawr8] (score 1, diepte 0) Het kan een heel stuk erger
[n1ab93j] (score 1, diepte 0) Dit vind ik nog een van de “normalere” fetishes, als ik dan lees welke andere er nog zijn, wil er beter niet aan denken.
[n1acgpe] (score 1, diepte 0) Ik snap het als vrouw jammer genoeg 😂
[n1aecha] (score 1, diepte 1 OP) Hoezo jammer genoeg?
[n1aesie] (score 1, diepte 2) Het is niet iets waar ik als vrouw open kan praten met mensen. Nou is t bij mij meer een kink en geen fetish, dus ik kan makkelijk zonder... Maar een vrouw die mannen voeten interessant vind is gezien als super raar.
[n1acrcb] (score 1, diepte 0) ...voeten?   amateur.
[n1ag1tr] (score 1, diepte 1 OP) Goed om te horen!
[n1akjv1] (score 1, diepte 1 OP) Gaaf hè!
[n1amspq] (score 1, diepte 0) Ik vind het helemaal geen probleem. Ik vind het ook niet vreemd of vies. Volgens mij een vrij veelvoorkomende fetisj. Vaak heel respectvol richting de vrouw, in wat ik erover weet. Wat je in je relatie doet als twee volwassenen moet je zelf weten.
[n1aqpf1] (score 1, diepte 0) Ieder zijn ding! Zolang je er normaal mee omgaat en niemand er last van heeft, wat geldt voor elke fetish natuurlijk.
Moet wel eerlijk zeggen dat voetfetisj voor mij een negatieve connotatie heeft gekregen door mijn ex. Hij liep de hele zomer naar voeten en enkels te kijken. Kon zijn ogen er niet vanaf houden, altijd, overal, ook als we samen waren, tijdens gesprekken zelfs. Wist me te vertellen dat hij bijna alle voeten bijzonder vond, maar ik zag hem altijd alleen maar naar de slanke elegante jonkies kijken uiteraard, of hij complimenteerde zijn exvriendin even uitgebreid op haar nieuwe sandaaltjes.... En ja, mijn ex was het probleem, en niet per sé zijn voetfetish, maar ja... dan kom ik weer op het eerste wat ik hierboven schreef😉

=== THREAD fctvxv ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-03-03  SCORE: 17  REACTIES: 50
TITEL: First impressions of Xero Shoes; the least minimalist feeling minimalist shoes I've ever worn
POST (source_id=post):
First I'd like to give a shout out to Xero customer support. I first ordered my pair via USPS, hoping to avoid import duties. It worked, but I ended up never receiving the shoes (probably was delivered to my doorstep and then a neighbour stole the package - yeah, I have neighbours like that). Xero re-shipped my order via DHL, and this time I got it (also having to pay duties, ah well). So it wasn't their fault I didn't receive my package, and they only asked me to check with my neighbours if it was accidentally delivered to them (they said no), but they still re-shipped at their expense. 
 
Now, on to the bad. When I was first wearing minimalist shoes, before they were even a thing, people asked me why I wore weird shoes. I explained to them that normally when you wear shoes you can't wait to get home, take your shoes off and put your feet up. With minimalist shoes you instead feel like you got a foot massage, and could wear them all day.
 
With Xeros, I can't wait to get home and take them off. I'm not wearing them right now. The soles of my feet hurt, and my calves are slightly achey. I don't know what the hell they did with the sole, but *I do not like it*. They're not as bad as normal sneakers, don't get me wrong. But I'd rather wear my steel toe firefighting boots than these, if I have a choice in the matter. 
 
As far as sizing goes, I ordered a size 10 based on the instructions on the website. I think that ended up being the right size, although I do feel my 4th and 5th toes slightly brush up against the upper. My feet are tolerant of narrower shoes, if you have wide feet, I don't think they'd be for you at all (even though they totally look like they're wide shoes from the top). 
 
In any case, these are just going to be backup shoes for my backup shoes (my Campers, which I don't particularly like either, but are way better even though the upper digs into my ankles after I've taken out their way too thick insoles - but I don't think Camper actually tried to make minimalist shoes, they were going purely on fashion). 
 
They have an outsole warranty, I'm sure I'll never end up putting the 5000 miles to the test with these, and honestly while I'm like the rest of you in hoping for a minimalist shoe with durable soles, I'll take soles that wear out over soles that feel like these any day. 
 
I wish I had something more positive to say about the shoes, because the customer support was great, and I'd love to be able to recommend them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fjcxnq9] (score 22, diepte 0) What were you wearing before? Achey calves and hurt soles sounds like you jumped into minimalist shoes too quickly. Maybe what you wore before wasn't really that minimalist after all.

I only wear xero shoes. They have just a thin flat rubber sole and they don't constrict my foot. They are as close to barefoot as you can get in a closed top shoe.
[fjd0jxv] (score 10, diepte 1) Second the above. 

I have my issues with Xero, but I find my prios to be quite comfortable. I take out the inserts. They are close to barefoot, as much as any shoe can be anyway. They don’t put pressure or impose any structure on any part of my feet.  Could it be you’re used to a bit of cushion or arch support? The sensations you describe sound familiar from when I started going barefoot/minimal. There’s certainly nothing about Xeros that would strain your calves if you’re used to flat shoes or barefoot. Again, I find them more comfortable without the little padded insert.

Edit: I’m not familiar with all of their products
[fjd6pv6] (score 9, diepte 0) I don't care for their soles. They feel like really hard plastic.
[fjd7ike] (score 6, diepte 0) Had to return mine bc they were waaaay too narrow.
[fjd9bxc] (score 6, diepte 0) Not sure if I just missed it.. but you never mentioned the shoe model?
[fjd4mwp] (score 5, diepte 0) I've heard people describe Xero shoes as taking a piece of flat land with you wherever you go.  They're not flexible and don't feel the ground as well as Vapor Gloves or VFF but they check every box for minimalist and they have more protection from sharp rocks and such.  I'm curious what you had before that was more comfortable
[fjdnxv5] (score 4, diepte 3 OP) > It might just take more time.

I've been adapted to minimalist shoes for well over a decade with standing and walking jobs, I actually don't run much, except when it's the annual fitness test for wearing SCBAs. Time isn't the missing ingredient here. There's something about how they made the outsole that just makes them feel terrible.
[fjd95r8] (score 4, diepte 0) Try some socks with rubber sprayed on the soles. Been the most minimalist footwear ive gotten and can mod the thickness to my liking
[fjdf7om] (score 4, diepte 1 OP) You're right, I forgot to say. The Prio.
[fjdfa4c] (score 3, diepte 1 OP) Already did. Felt even worse with them in.
[fjernde] (score 3, diepte 0) I just bought a pair of shoes from Xero. I have wanted to grab a pair of minimalist shoes. I saw a pair on clearance. So I jumped for them. 

I have worn size 9 forever,  but just realized that 9.5 would probably be better. Heck, if I forget to trim my toenails my shoes hurt to wear.

Luckily the only pair left were 9.5. Those bad boys in reality are size 9. Felt snug. No way I was gonna get my toes splayed. 

So I hafta send them back tomorrow.
[fjdn80z] (score 2, diepte 2) I've found that running vs working a standing job or walking a lot is really different. I am now completely used to sandle running, but my thin, zero drop work shoes are different. It could be my walking form as I haven't looked at that at all. For the first bit I got achy calves wearing them around even though I  only get achy calves running 10+ miles in sandals now.

Still different than zero drop shoes. My friend started working in Ra 2s and still gets aching calves even with running in vapor gloves and wearing "zero drop" shoes to work before. The problem is that even if the shoe is zero drop, it can still have lots of padding, so it will take your feet a bit more to get used to being on them all day.

All of this is assuming a standing job. It might just take more time.
[fjdo8tv] (score 2, diepte 4) Ah, interesting. I find mine very comfortable after a 1 week break in. Maybe just foot shapes differences and such.
[fjdyqe4] (score 2, diepte 6) The sole didn't change but my feet got used to them. The sole looks the same as far as I can tell. It has a thin insole which is slightly depressed at the balls of my feet and the heel is very slightly depressed in the thin cushion. 

The leather shell got more flexible, but that's a out it. I guess it was more my feet getting used to it. (I have the Alston for a relaxed business casual lab environment)

They feel similar to my huaraches except for that bit of padding.
[fjdopzx] (score 2, diepte 2) I would be really curious how you'd feel if you were able to spend a day barefoot. Does it feel more like your old shoes or your xero shoes? I don't know vff well, as I've never tried them, but I'd bet they offered some kind of support that you aren't getting from xeros. I could be way off on that. Maybe your unique foot shape isn't a good match for your xeroshoes and they are offering some uncomfortable resistance somewhere.
[fjdzxg0] (score 2, diepte 5 OP) The original Feiyue design (although since the design dates back to the 1920s, they actually predate overbuilt shoes), and the Camper Peu (if you do get them, get the high top version, because you'll have to take the insole out and with the low top then it digs into your ankles, also, the laces are awful, you'll need to replace them right away). I've also tried some cheap $5 Chinatown sneakers that worked fine.
[fjdfo3j] (score 2, diepte 1 OP) More comfortable, in no particular order, and not comprehensive. 
 
* Leguano Aktiv
* Merrel Vapor Gloves
* Vibram Five Fingers
* Campers
* Vivo Barefoot
* Feiyues
* Adidas Mat Hogs
* New Balance Minimus Zero
* Sole Runner Scout
 
>but they check every box for minimalist
 
Yeah, it's kind of an example of how you can design a minimalist shoe where everything looks right on paper but still doesn't work out.
[fjdn7hu] (score 2, diepte 3 OP) > Was surprised to see the Campers though they don't seem very minimalist.

They're really not suited. The insole is so thick that when you take them out they dig into your ankles. They never tried to make minimalist shoes, it just happens that you can mod them into doing the job. I ended up buying them when I needed a new pair of shoes on short notice and they were the only ones that kind of worked that were available locally. 
 
Feiyues are comfortable, but the sole wears out quickly. Leguanos can smell like death after just getting wet once. I've got the balance on smelling slightly like vinegar after washing them, that is less unpleasant than the mold smell. If you check the weather and only wear them on sunny days (or indoors only) they're great. Get caught in a downpour once and you have way more work on your hands getting them back in business than any other shoe I've tried.
[fjihtfh] (score 2, diepte 2) How are the Aktivs?
[fjdybdj] (score 2, diepte 1) I was disappointed in this too.  The new models seems to be even more narrow
[fjd94f1] (score 2, diepte 0) Take out the insole
[fjf22jl] (score 2, diepte 2) Use PlastiDip
[fjdmpw3] (score 1, diepte 2) That’s actually what I like about the Xero’s I have: there’s no contour in there, so I can attribute all my post run feelings 100% to my feet & leg fitness, and never to the shoe. If I feel unusually sore after, I know it’s not the shoe because there’s nothing there. And when I feel great and strong afterwards, I also know it’s not the shoe, it’s that my form and fitness are on-point. 

I run in the TerraFlex, haven’t tried the Prio which OP said he used. I do want to try their new styles though.
[fjdhq49] (score 1, diepte 1 OP) >  Achey calves and hurt soles sounds like you jumped into minimalist shoes too quickly. 

I was probably the first person in Vancouver to ever wear Vibram Five Fingers, and certainly the first person to buy them from Mountain Equipment Coop on Broadway. I had been wearing zero drop shoes for about a year before VFFs were on the market.
[fjdxhi7] (score 1, diepte 3 OP) >I would be really curious how you'd feel if you were able to spend a day barefoot.

I have. Xeros are *nothing* like being barefoot. They're the most normal-shoe like shoes I've tried that are marketed as minimalist. They're even more normal-shoe like than shoes that aren't marketed as minimalist. 

>I could be way off on that

You are.
[fjdy7dy] (score 1, diepte 4) What normal-shoe would you consider more minimalist than Xero?
[fjf4w0u] (score 1, diepte 6) All the shoes you've referenced in comparison to the Xero's have slightly thicker, more cushioned soles than the Prio - so my guess is that's the difference your feet aren't liking yet. But I can tell you're super experienced in dealing with minimalist footbeds so I'm sure you'll have no problem adapting to them.

The pains & aches you're reporting - are you thinking it's something wrong with what the shoe is doing to your foot, or does it feel like it's your foot muscles working a bit more, and maybe (hopefully) getting a little stronger?
[fjg4za2] (score 1, diepte 7 OP) > All the shoes you've referenced in comparison to the Xero's have slightly thicker, more cushioned soles than the Prio

You have no idea what you're talking about. Like at all. The Prio has a 5.5mm sole. Vivo Barefoot Everyday used in the Aqua, Ra II and Dharma is a 3mm sole. The VFF XS Trek used in the Surge and KSO is a 3.5mm sole. Just as two examples which you should know better than to say are thicker than the Prio in this subreddit.
 
I don't have any ground feel with the Xeros, compared to what I'm used to from minimalist shoes. It's not that my feet have to adapt to them, I know this feel. It's a normal shoe feel, not a minimalist shoe feel.
[fjglx61] (score 1, diepte 8) Guess you can have your opinion on comfort but I don't see how you can call it a normal shoe. If you can walk on flat ground you can walk on a stiffer sole than you're used to. It's 5.5 mm compared to normal shoes at least double that is considered to be a thin sole with no cushioning
[fjgzib4] (score 1, diepte 9 OP) > Guess you can have your opinion on comfort but I don't see how you can call it a normal shoe. 

Because it feels exactly like one.

>If you can walk on flat ground you can walk on a stiffer sole than you're used to.

It's not stiffer than I'm used to, quite the opposite. Whatever it is, it's nothing like a Vibram. 

>It's 5.5 mm compared to normal shoes at least double that is considered to be a thin sole with no cushioning

And somehow way worse than even shoes with thicker soles, and massively inadequate compared to proper minimalist shoes.
[fjhqrux] (score 1, diepte 10) Sounds like you're just looking to complain at this point. They're too thick, too flexible, can't feel the ground, hurt your feet, not minimalist enough all at the same time. From a shoe that's basically a flat piece of rubber with fabric on top. Just saying they feel like normal shoes doesn't make sense they have no toe spring, no arch, foot shaped, flat sole. It looks like an apple, smells like an apple, tastes like an apple but you're calling it an orange
[fjirlls] (score 1, diepte 12) Sure you're not just trolling?
[fjgv4m0] (score 1, diepte 8) Feiyue, Camper Peu, VFF’s, NB Minimus Zero ?
[fjdjzui] (score 1, diepte 2) Yea I can tell Xero is trying to be more mass produces at a budget so they don't have the fit and contouring that some of the more expensive brands or more conventional shoes have. But I have the HFS which is the successor to the Prio and it's been great for me so far although more narrow than I'd like.
 
Thanks for the list added Leguano and Feiyues to my list.  Was surprised to see the Campers though they don't seem very minimalist.
[fjjlh12] (score 1, diepte 3 OP) If you wear them barefoot it'll mess up the inner. The faux wool in the Winter model will begin to felt, and the thin foam liner on the regular one will bubble. 
 
If you get them soaked, they'll end up moldy and you'll never really get the smell out of them. Running them through a wash cycle and then drying is mandatory.
 
Other than that, if you wear socks, and don't get them wet, they're great. Completely comfortable, you don't feel like your feet are restricted in any way (depending of course on how wide your feet are), good ground feel. It's like walking around in thick socks.
[hhdbr7n] (score 1, diepte 2) I don't understand. Some of the shoes you mentioned have a narrow toe box (Adidas Mat Hog, New Balance) or a high arch (Merrell Vapor Glove, New Balance Minimus)... but you think Xero is the least minimal of them? That doesn't make sense. You must have gotten a size too small.
[hheg9qb] (score 1, diepte 3 OP) The NB Minimus Zero doesn't have a narrow toe box, the Xero Prio is definitely worse in that department. The arch of the Vapor Glove isn't supportive at all, any more than VFFs are. NB Minimus Zero didn't have an arch at all. 
 
The sizing was right, it's just not a very good shoe design.
[hwcgvw3] (score 1, diepte 5 OP) The arch of the VG is just for looks, it's not supportive at all. I've had experience with plenty of minimalist shoes, and was wearing them before you even heard of the idea. My feet are actually narrow relatively speaking. The toe box on the Xero just isn't good. It's too much like a conventional shoe.
[hwmii1h] (score 1, diepte 7 OP) 10 years, that's cute. I've been wearing minimal shoes for 20 years. I *know* I've been doing this longer than anyone else commenting here.
[hwnfyay] (score 1, diepte 9 OP) This is what I said.

> I've had experience with plenty of minimalist shoes, and was wearing them before you even heard of the idea.

Which is exactly the point, you didn't hear of the idea because they weren't being marketed. They didn't exist as a product segment. 

I was wearing wrestling shoes 20 years ago, because that's was as minimal as you could get back then. I was then wearing VFFs back when they were only for watersports, and before they caught on in the barefoot running community.
[hwnr4fh] (score 1, diepte 11 OP) The point is everyone who's saying I need to get used to the shoes is wrong. I've been doing this longer than them, the problem is the shoes are poorly designed, and Xero has somehow managed to attract some ignorant fans.
[hwp28ch] (score 1, diepte 13 OP) The Minimus Zero has no arch. You're demonstrating you don't have the knowledge of minimalist shoes you think you do. 

And you know why you don't know what you're talking about? Because it predates when you started wearing minimalist shoes.
[hwr51hx] (score 1, diepte 15 OP) You're looking at newer versions of it. Keep going back to when NB started doing them, not the later models where they like every minimalist shoe company that went mainstream started building them up.
[hwwqtk9] (score 1, diepte 16) Well, I'm looking at reviews from the 2011 Minimus models and they all seem to have a slight arch... which is exactly what I've heard about older VG models too. Again, arches aren't "for show", they can be extremely hard on your knees if you are used to being shoeless or wearing extremely flat shoes.
[hwwtg0b] (score 1, diepte 17 OP) They have an arch in the same way VFFs do. That isn't arch support. 

I looked through some old reviews of the Zero line, both the trail and road. Only one mentioned it at all, and said this: "Though the midsole does curl up a bit under the arch, there is no real arch support in this shoe (note that I am not generally sensitive to arch support, so others may disagree)."
 
If having something touch your arch bothers you, OK, but that doesn't mean it has arch support.
[fjewugp] (score 1, diepte 1) How do u spray rubber?
[fjfm0ct] (score 1, diepte 3) Yeah that's what I used. Best to spray outside, cause the smell is terrible and goes away in 1-2 days.
[fjfm1xw] (score 1, diepte 4) Do you spray with socks on your feet
[fjfmfqb] (score 1, diepte 5) I wrap my feet with plastic wrap, then put on the socks, then spray the sole areas of my socks until I can get some layers in, before I take it off and let it dry off by themselves. 

I've had a few runs and I still feel pebbles but the pain from feeling them is definitely reduced by 50%. I could add more layers but I like it for now.
[fjfmho2] (score 1, diepte 6) That's exactly what I was thinking of doing lol. How many layers did you apply?
[fjfpv0c] (score 1, diepte 7) probably like 3-5, I forget, but I just stopped spraying when I thought it seemed thin enough for me.

Only thing I forgot to take account of was that the rubber would contract when dried and so the area you sprayed shrinks and does not cover everything you had sprayed earlier, if that makes any sense
[fjfv8ss] (score 1, diepte 8) In that case I'll pop in a movie and let them dry on my feet with the fan on high 😅
[fjfy8pd] (score 1, diepte 9) I think the fumes from plasti dip are harmful. I wore a filter mask when spraying them on. 

It's best to let them dry outside otherwise that room would smell like the plasti dip for like 2 days even when vented
[fjg217q] (score 1, diepte 10) Oh wow I didnt know the smell was that strong. Thank you for the tip
[hv5lupl] (score 1, diepte 11) This thread is 2 years old, but I have to say I still don't know if this is a joke or not.
(17 reacties met lagere score weggelaten)

=== THREAD 368i1x ===
SUBREDDIT: r/Frugal
DATUM: 2015-05-17  SCORE: 33  REACTIES: 50
TITEL: I want to save money by not throwing away my old and new(1-3 months) clothes that smell like mold, feet fungus, etc. People have suggested adding vinegar to washing machine but clothes still smell like vinegar/feet please help
POST (source_id=post):
I don't know what the hell it is but my clothes smell like ass, mold, feet, etc. after about 3+ weeks after buying them.  If I get lucky they stay odorless for 2-3 months then the odor comes.  I wash my clothes with odorless liquid detergent in a HE washing machine once or twice a week depending on how much I sweat at work.  My family members use the same washing machine and their clothes don't smell.  Plus I noticed how their clothes feels like new and my clothes feel used up.  I heard adding vinegar to the fabric softener compartment of my HE washing machine would get rid of the odor from my clothes but it made things worse since it now smelled like dried up fungus feet like how vinegar smells.  I need your guy's help because I am tired of wasting money to buy new clothes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[crbr1li] (score 38, diepte 0) You might be overloading the washer and dryer. Try filling the machine only half way from now on. This is the only possible explanation since everone else's loads are fine.
[crbp546] (score 22, diepte 0) Sounds like your clothes are not being washed properly. Try the following: 

Good deodorant and more frequent showers (has to be said, some people are sweaty! ) 

Wash your clothes after each wear and wash them within a day or 2 of wearing them (don't let them sit in the hamper for a week). 

Change brand of detergent. Get some free samples and experiment. Sometimes your water is hard or the particular stink you are dealing with doesn't respond to the detergent. Use enough detergent. 

If you're washing in cold water, try hot (but not all clothes can deal with this, especially not wool) or warm. 

Get your clothes thoroughly dry as soon as possible. If it's sunny or windy outside then line dry them - sun kills bacteria. 

Finally, clean the washing machine in case it's got some stinky old water in it that is making your clothes smell. 

Store your clothes with airflow (eg on hangers), not shoved in a box or in a damp room. 

Good luck.
[crbpg5j] (score 15, diepte 0) Try sunshine.  I have no idea if it will work for cloth, but it works for books that are getting mildew.  So hang up the clothes outside and let the sun do it's I kill mildew thing.
[crbub5w] (score 13, diepte 0) Use LESS detergent; specifically, use precisely half as much as you were using (even if you were using the amount the label specified).

Too much detergent, especially in an HE machine, won't completely rinse out. If this happens, the item will begin to stink once it gets wet, because it won't dry properly.

Run a load with no clothes and no soap using hot water, and you'll see bubbles from the soap buildup in the machine. Repeat this until you don't see any.

Take some of your clothes and wash them with no soap (quickest cycle the machine has) to purge them of soap. Once free of soap, dry them and try wearing them... I'll bet the problem will be solved.
[crbqerc] (score 12, diepte 0) Did you check your hamper, clothes basket, closet for mold/smell etc? They could be a breeding ground for these odors.

Try washing your clothes at a laundromat and seeing if they still stink, it means that there is something else going on before or after you wash that is causing the smells.
[crbqw36] (score 7, diepte 6) Are they 100% dry before you put them in the basket?
[crbpmlr] (score 6, diepte 0) It could be your washing machine... Take everything to a laundromat and do the industrial size wash with good soap and extra hot drying to kill bacteria + dryer sheets
[crbuyc1] (score 6, diepte 1) This. It's so tempting to save time and money by fitting as much as possible in each load, but it really works against you. The machine can't agitate as well and it's harder to rinse over packed loads. I learned the hard way that a "full" load was *significantly* smaller than I thought.
[crbw77u] (score 6, diepte 0) If your family members' clothes don't smell, have one of them wash some pieces of your clothes. They should treat them as their own (same detergent, measurement, where they store the clothes, everything). See if the clothes still smell. If not, do a few more loads, each time changing one thing of what they do to what you do. This should help you find the problem.
[crbpl4b] (score 5, diepte 3 OP) That just hides the problem not eliminate it
[crbti24] (score 5, diepte 0) Try adding 3/4-1 cup each of washing soda and borax to each laundry. These can be found in grocery stores and drugstores, however, some stores carry 1, but not the other and other stores vice versa...
[crbubuo] (score 5, diepte 1) Careful. This may bleed colors
[crbxsig] (score 5, diepte 0) If I accidentally leave a load of clothes sitting in the washing machine for too long (get off your high horses people, life happens) I add about a cup of Borax and it really cuts out the mildew odor.
[crbpe84] (score 3, diepte 1) This. Makes sure your clothes go straight into the dryer when the was cycle is done.

It's possible you've got bad stuff in the pipes of your home, and your water is contaminated. If these other things aren't working, that might be worth looking in to.
[crbufym] (score 3, diepte 1) Also make sure you are using very little detergent. If you use too much it won't rinse the detergent off and make it so that odor causing stuff basically sticks to the clothes.
[crbq1jn] (score 3, diepte 0) If they smell like mold/mildew it could be that they're not being dried properly. Do you leave them in the washer for a while before drying, or put them away before they're fully dry?
[crbv1k5] (score 3, diepte 2) Yeah my boyfriends clothes get real funky and he tends to pack the machine to the max and because of that they just never kick the lingering stink. He also does that thing with socks where you wad it up into a tight ball so it never really gets washed or dried all the way.
[crbsikd] (score 3, diepte 0) Is your room in the basement or otherwise more damp place? Try a de-humidifier.
[crbtuyg] (score 3, diepte 0) Do not use fabric softener sheets, they lock the smell in.
[crbxh7o] (score 3, diepte 0) Fewer clothes in the machine. Half full is good for gunkier loads.

Line drying on a sunny day can make a remarkable difference. Leave them out in the sun for most of the day.

Less/no soap. Try washing a load with no soap and see if it suds up. If it does, either your clothes or the machine are not rinsing properly. They make washing machine cleaner and it is not terribly expensive, if you exhaust everything and think it might be the machine. 

Try hot water for non-sensitive fabrics.

Try vinegar.

Skip the fabric softener (liquid and sheets)

Sweaty/damp clothes need to go into the wash immediately.

Move clothes from washer to dryer within 2 hours, max. 

Try [Charlie's Laundry Soap](http://www.vitaminshoppe.com/p/charlie-soap-charlie-soap-laundry-gallon-128-washes-128-fl-oz/1c-1003?mr:trackingCode=3E0384BD-0156-E411-AF04-BC305BF82162&mr:referralID=NA&mr:device=c&mr:adType=pla_with_promotion&id=1C-1003&sourceType=sc&source=FG&adGroup=40-60&keyword=1C-1003&cm_mmc=Google+Shopping-_-Product+Listing+Ads-_-40-60-_-1C-1003&cvosrc=cse.google.1C-1003&cvo_cid=69318520165online&gclid=Cj0KEQjw-OCqBRDXmIWvveLE3_cBEiQAZWfImbrVI5iUTU76BWNeAzstXByMxrFuT9Ymsu8iYOpFU3saAjGq8P8HAQ&kwid=productads-plaid^69684852229-sku^1C@ADL41003@ADL4VITAMINSHOPPE-adType^PLA-device^c-adid^69318520165#.VVijf_lViko). This stuff could take the stink out of a skunk. 

Good luck to you.
[crbuas4] (score 2, diepte 1) This. We had to get rid of our Maytag washer for this very problem. Had a defective designed seal on the door that could NOT be cleaned.
[crbw3ei] (score 2, diepte 3) Icky smelly sock balls. I get upset with myself when I pull sock balls out of the clean, dry laundry. Back j. The dirty hamper you go!!
[crbucfm] (score 2, diepte 0) I'd recommend a soak in baking soda. That's used to eliminate odors in a variety of things. Maybe give that a shot.

(Don't mix the vinegar and baking soda together though)
[crbp5lk] (score 1, diepte 1) Won't help fungus though. Vinegar tends to be good for that
[crbpfea] (score 1, diepte 1 OP) No I take a shower every day
[crbow6t] (score 1, diepte 0) Does your family use the same detergent? I used odorless detergent once and went back to scented because my close smelled badly.
[crbpg0w] (score 1, diepte 1 OP) No they use scented detergent but I switched to unscented because I had the same issue with scented detergent
[crbprsr] (score 1, diepte 4) Do you place your clothes in a dresser or closet? If I place my clothes in my dresser I get the mildew smell.
[crbqhjy] (score 1, diepte 5 OP) Laundry basket
[crbumsa] (score 1, diepte 7) I'm pretty sure this could be the issue. Mildew is nasty and it does NOT go away without a fight.
[crbpgxz] (score 1, diepte 1 OP) I take a shower everyday plus I use Mitchum odorless deodorant.
[crbui7k] (score 1, diepte 2) One thing that surprised e when it worked was sweating at the gym. I sweat a lot, and after I started lifting I found my clothes didn't smell as bad. Maybe when I'm in the gym I sweat the disgusting shit out, so normal sweat isn't as bad.
[crbqi7w] (score 1, diepte 1 OP) I put my clothes in the dryer the minute it's finished in the washing machine and I take my clothes out of the dryer once it's done too right away
[crctlth] (score 1, diepte 3) I've found that making a sock ring by inserting the toe of each sock into the opening of the other helps keep the socks together through the wash without the ickiness of a full-on sock ball.
[crbtu2n] (score 1, diepte 0) Try hydrogen peroxide. It's the only thing that gets the sweat/BO/feet stank out of my bf's clothes. I just throw some in the prewash, a couple glugs (so half a cup maybe?) plus some in the bleach dispenser if it's a really bad load.
[crbup37] (score 1, diepte 0) Do you eat allot of fast food, or work at a fast food place? You sweat will be god awful if either apply and if so it takes a lot of different ways to get it out of clothes. Oxi clean use to get the smells out of my clothes when my brother would throw his work shirt in my laundry, he ate fast food and worked with it.
[crbvsoq] (score 1, diepte 0) Are you using cold water? Make sure you're washing any clothes that can be in warm or hot water. Most detergents don't work like they are really supposed to in cold water.
[crbw77i] (score 1, diepte 0) You could try wearing an extra T-shirt underneath, even (especially) on warmer days.
[crc0tmj] (score 1, diepte 0) Tide makes a "sports" detergent for sweaty stuff.  I use it for my hubby's workout stuff, and it gets the smell out.
[crc1m6a] (score 1, diepte 0) Are you washing the clothes properly? Or are you washing shirts and trousers with bah towels? Try separating them into loads: towels, socks, underwear and washcloths; jeans,pants,shorts, anything with buttons or zippers; shirts, blouses, anything more delicate. Make sure you use the warm water wash for towels/socks.
[crcia3v] (score 1, diepte 0) Try adding a small amount of bleach, it won't hurt your colors if it's just a few teaspoons but it will kill whatever is causing the stink.
[crcxpfw] (score 1, diepte 0) Use some Borax or Baking Soda in the wash.  Not too much maybe 1/4 cup.  Also don't use too much detergent, and don't overload the washer.
[crd04r8] (score 1, diepte 0) Oxyclean works for me.
[crdeyq3] (score 1, diepte 0) Where are you storing the clothes? Maybe your closet is damp has mold or something.
[crdjhny] (score 1, diepte 0) First, wash your whites, with bleach, and over bleach a bit.  That could kill mold that is setting in to the washer from others use or just old use in general.  Now you have a disinfected washer.

Next with you lights, test this, but I have done this.  I don't overfill ever, but place mild light colored fabrics on hot with tide (use a good detergent) or I use a discount dollar store antibacterial dish soap and give a couple of nice squirts of that in addition to my regular detergent.  Then, set the washer to going as a large load.  This is risky now, but worth it if you truly are a stink bomb.  while teh load is fully running with hot water, take a gallon of luke warm water with a 1/4 cup bleach mixed in and slowly add it to you water in the machine.  Chances are their will be no fading.  I have only in rare circumstances bleach-ruined something using this method.  For darks, no bleach.  Sorry friend.  Then, don't let them sit in the damn washer, ever for a few hours!!  Mold can form.  Bacteria from yourself and others might be in there unless you disinfected the wash like I explained above.  Take it from a guy whose roommate in college got the worst athletes foot of the jock using a share dorm washing machine.  Bleach the bloody whites first thing.  Bleach is frugal.  Cheap as dirt.  Good luck  ;)
[crdombq] (score 1, diepte 0) Have you tried baking soda? It will clean your washer, clothes,( still use detergent ) and make them brighter.  When I have really dirty clothes, I'll fill the washer and let them soak for awhile. Occasionally shutting the lid so it will move around a bit. I never let them soak for more than an hour.
[crespbo] (score 1, diepte 0) If you add peppermint oil to the vinegar that you add to the rinse cycle it will help. If the other suggestions do not help.
[cri2ne8] (score 1, diepte 0) First off.  You may need to clean your machine.  Newer machines have a clean machine setting.  They call for bleach, I ALWAYS use white vinegar.  If you do not have this setting, still using vinegar (1cup) let your machine run through a cycle on the hottest setting.  

I don't think you are supposed to put the vinegar in the fabric softener compartment. Depending on your machine that could be the very last thing your washer dispenses and that's why your clothes smell like vinegar.  

I wash with white vinegar in every load and I pour the vinegar directly in the basin, add some soap and wash like normal.
[crbpik3] (score 0, diepte 2) Try putting fabric softener sheets wherever you put your clothes.
[crbphew] (score 0, diepte 2 OP) Like I said my family member's clothes don't have the same problem as me
[crbtz5t] (score 0, diepte 2) Could be this. Try drying outside in the sun if possible

