# Label-batch batch_0345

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
Schrijf het resultaat naar `batch_0345.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 12i8z2i, 1048vik, 8hla8v, a79788, 1skko0o, 1ne4jl2, 1nb4g0e).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 12i8z2i ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-04-11  SCORE: 11  REACTIES: 36
TITEL: Sandal recommendations?
POST (source_id=post):
Hey everyone, since summer is quickly approaching I was wondering if anyone has any good sandal recommendations? I’ve not tried many since they usually make my feet hurt but,now that I know I have EDS, I’m hoping that will change:) I live in the south and would definitely prefer not to wear tennis shoes all summer lol
Thanks in advance:)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jfskcvu] (score 27, diepte 0) I highly recommend Birkenstocks. They've been my go-to summer shoe for over twenty years because they're so comfortable. And fortunately, they're cool again! I have flat feet, bunions and the ever-present joint pain.
[jfsnbd0] (score 10, diepte 0) Chacos (especially if you need a lot of cushion like a trainer, or have high arches
[jft6upw] (score 7, diepte 0) Tirra Teva sandals. Comfortable from the first step.
[jftjjn7] (score 6, diepte 0) Vionic everything! Their slippers are great too
[jft3msl] (score 4, diepte 1) Which ones do you wear?

I’ve tried a couple different styles and they all slice through my feet like butter. 

I’m desperate to wear sandals again and Birkenstocks are the only ones remotely wide enough for my feet.
[jfu671r] (score 3, diepte 2) I def recommend the ones with the toe strap! They are wayyy more comfy that the regular two-strap ones. If you need extra support, get the ones that also wrap around your ankles:

&#x200B;

[https://www.birkenstock.com/us/yara-oiled-leather/yara-core-oiledleather-0-eva-w\_4940.html](https://www.birkenstock.com/us/yara-oiled-leather/yara-core-oiledleather-0-eva-w_4940.html)

&#x200B;

https://www.birkenstock.com/us/mayari-birko-flor-nubuck/mayari-core-birkoflornubuck-0-eva-u\_972.html
[jftknq3] (score 3, diepte 1) This!! I inherited my mom's old Tevas, tried them on as a joke and they haven't left me since, insanely comfy
[jfvop8d] (score 3, diepte 1) yes!!! I love my Tevas, one of the only sandals that don’t give me pain even after hours of wear!
[jfsx6xa] (score 2, diepte 1) Yes, we second that. The wife loves them (I myself don't wear sandals, sturdy shoes all the way, all weather ;-) )

Take care that they have different sizes for wide and narrow feet.

[https://www.birkenstock.com/nl-en/width/product-info-width-full.html](https://www.birkenstock.com/nl-en/width/product-info-width-full.html)
[jfu9pb2] (score 2, diepte 1) For people with high arches, Mephistos are the better Birkenstocks. They have much higher arches before the molding/imprinting process begins, then like Birkenstocks, the footbed adjusts to your foot.
[jfw1x5s] (score 2, diepte 1) +1 for birkenstocks. they took a while for my feet to get used to but they’re so much better than other sandals i’ve worn.
[jfssjo3] (score 2, diepte 1) Their leather sandal line is so good! Though they've discontinued the particular designs I swear by, and I think the base material has been changed since it scuffed and wore poorly. (Didn't matter. Still comfy.) My old pair still provides near total deliverance from my heel spur, plantar fasciitis, and collapsed high arches.

I think the classic nylon strappy, outdoorsy sandal styles have a pretty firm footsole, which is great if that's the kind of support you need, but maybe not the best if you have localized foot pain concerns that need more soft cushioning.
[jfsoh5k] (score 2, diepte 0) Aetrex Jillian works for me!
[jfst9rj] (score 2, diepte 0) Haven't tried Orthofeet's sandals yet, but I wear their sherpa lined clogs around the house and have been eyeing other styles up for warm weather. They have a ton of styles.
[jfvco5s] (score 2, diepte 1) All my shoes are now Orthofeet, LOVE them
[jft2wxt] (score 2, diepte 0) I recommend Oofos or Telic. Both offer great support and are super comfortable.
[jftaaq6] (score 2, diepte 1) I second Oofos
[jfu0fz9] (score 2, diepte 0) I have wide and short feet, so I have to buy little boys flip flops lol
[jfu0ue2] (score 2, diepte 0) Hear me out.... If you have a small enough foot  cat and jack Birkenstock style slides at target (I think kids sizes run up to a 6 which is 7.5 in womens). I live somewhere very very humid, and that rains a ton during the summer. So having leather shoes is kind of a no-go, because then they would spend more time drying out then I'd actually spend wearing them.

I have fairly flat feet, but these are nice and squishy and comfy. They don't get hot and don't make my feet sweaty, and they wash down really nice, and they dry really fast because the material.

Also, it is a very inexpensive proposition, $10. And fun colors. 

https://www.target.com/p/kids-39-noa-slip-on-tie-dye-footbed-sandals-cat-38-jack-8482-6/-/A-86485474
[jfxfd7o] (score 1, diepte 3) The Mayaris are my favorite! They don't put too much pressure on my bunions, but the straps strategically hide them (my bunions are pretty severe; I have the feet of an 80 year old while actually being decades younger)
[jfxfmvx] (score 1, diepte 2) Maybe try a pair with the soft foot beds and suede straps? The suede is softer than any of the other materials and tends to stretch out as you wear the sandals. Hopefully gentler on your feet!
[jfsu7km] (score 1, diepte 0) I’ve heard good things about teva sandals! After some research I’ve ordered a pair
[jftiw5s] (score 1, diepte 0) I somehow manage to tear the soles off of every pair of shoes I own, idk if it's how I walk or how janky my feet are shaped but I still haven't found a pair that last 😭
[jfto2h2] (score 1, diepte 0) My doc marten sandals are the most comfortable shoes I've ever owned.
[jftrilp] (score 1, diepte 0) Chacos!!! I like the ones with the toe prison they provide mega stability and keep my feet in check. 
Yoga flip flops with the ankle strap, bonus points for a tennis shoe sole
Crocs they are comfy and have good arch support, note slippery when wet
[jfty1xq] (score 1, diepte 0) I love my Keen Rose sandals. They have good arch support, and look good with pretty much any outfit. I wear mine every day from April through October, and they feel great.
[jfu3skg] (score 1, diepte 0) Birkenstocks for everyday wear. I’ve got high arches, love ‘em. My sister has flat feet, loves em. And they last forever. 

For a nicer looking sandal, or something office appropriate I also really like Clark’s. I don’t like their flip-flop/thing style shoes as they’re too heavy, but the rest of them are really comfortable and supportive. And they have some that don’t remind me of my Gran.
[jfuclq4] (score 1, diepte 0) I wear almost exclusively Alegria or Dansko shoes. Alegria makes lots of nice shoes that don't look like the classic nurse clogs but also offer great arch support and a rocker bottom. You do have to get used to the feel so you don't twist an ankle, but I find them super comfortable and supportive. Alegria runs wider than Dansko.
[jfuh95o] (score 1, diepte 0) Birkenstocks all the way, be careful though if your arches are really flat they can cause some serious blisters.
[jfumc29] (score 1, diepte 0) I live in my birks
[jfv85vg] (score 1, diepte 0) Nomadic State of Mind
[jfv9qi8] (score 1, diepte 0) These [Plaka](https://www.amazon.com/gp/product/B01F27LAT0/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1&psc=1) ones worked out much better for me than I ever expected for the price. I've walked conferences and such in them and they're very comfortable after a few days of wearing in, but the arch support is mediocre.
[jfvckvi] (score 1, diepte 0) Orthofeet. Best shoes I’ve ever had
[jfvg2sd] (score 1, diepte 0) Mephisto, Taos, Kalso
[jfwpc7d] (score 1, diepte 0) I'm also in the Birkenstock fan club.  I like the Arizona.  Soft, high quality leather and the cork insoles form nicely  to the foot. Along with good arch support.  Takes time to break them in.
[jfzcjya] (score 1, diepte 0) Tevas♡♡ they come in so many colors and they're very comfortable, all terrain shoes

=== THREAD 1048vik ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-01-05  SCORE: 12  REACTIES: 36
TITEL: Best shoes for hEDS and flat feet?
POST (source_id=post):
I recently got my diagnosis even though I’ve known something was wrong for a long, long time. I’ve always had very flat, wide feet and was very pigeon-toed as a child. My SI joint is chronically loose and enflamed, but I’m quite a ways away from getting disability so I still have to work my retail job. My favorite shoes now are slightly oversized Vans slip ons paired with thick socks. 

I’ve tried all kinds of gel inserts but anything that has “arch support” just aches and causes blisters, because I have no arch to support! 

At this point I’ll pay any amount, and I’m a little vain so if they’re moderately stylish the price is even more worth it, haha. Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j33osd0] (score 10, diepte 0) Not sure where you’re located, but in the states we have Fleet Feet. They’re a chain running shoe store that does foot analysis. There are also lots of independent shops that offer this service. They have a specialist video your gait and walk on a treadmill, they examine your feet, then recommend shoes and inserts. 

It was LIFE CHANGING. My feet are very much like yours. I can stand up longer now. I can walk farther. It moved me from disabled to somewhat abled. And hopefully abled soon. 

Also took my teen to them, to make sure his feet are supported.
[j33qt9o] (score 5, diepte 0) For walking (not style) the best shoes I’ve found for my flat feet are nike trail runners. Because they’re for uneven ground they are great for my unstable ankles, I haven’t rolled once. Normally I would have a spontaneous ankle collapse on a weekly basis. Just walking along minding my own business, perfectly flat ground, bam, ankle gives way. They’re also the only shoe I’ve ever owned that are more comfortable without an insert. 
For exercise, I walk long distances each day after work (about 8kms) and I have only been able to build up to this since having these shoes.
[j353yb8] (score 5, diepte 1) I’ve found more ankle and foot support in high top vans rather than converse. I roll out of converse.
[j33qwra] (score 4, diepte 0) New balance minimus! I am very similar,  flat for pigeon toed. Can't force my feet into a shape,  burns, and hurts. I also love Converse with memory foam
[j34i7ce] (score 4, diepte 0) I've always worn high top Converse! Totally flat and gives ankle support.

Converse > Vans

Yes, I'm trying to start a *friendly* argument lol.
[j34cgm7] (score 3, diepte 0) I have [HOKAS](https://hoka.com) and love them. I think mine are Gaviota 4. They’re not cheap, but I overpronate and at the time I ordered, this was their sturdiest shoe with the most cushioning. There are other styles that might suit you better, and you may still need to add an arch support.
[j35geo1] (score 3, diepte 0) High arch Birkenstocks. Ugly but comfy.
[j35p33y] (score 3, diepte 0) In addition to arches/inserts, I love gel toe separators. Big toe sep for my big toe, skinny fin seps for my smaller toes.

Heaven on a day that I do dumb amounts of walking.

And toe separators for sitting around.
[j3d92uj] (score 3, diepte 0) Okay so I have newly flat feet, and I LOVE barefoot shoes. They aren’t the toe-shoes you’re thinking of, but they’re thing and flexible with a wide toe box so that your feet can move. It’s been the best shoe for me and has reduced my foot pain a TON
[j379phw] (score 2, diepte 2) They are! Did they notice your joints? My fitter was an actual PT and she said, “oh look at your loosey goosey joints”. 😂 Put me in a stability shoe, I’m thrilled. I really wanted house shoes but she advised against it. So they got the elastic laces to make putting them on faster/easier. They even sized and trimmed the laces.
[j344in0] (score 2, diepte 0) Well I got custom made inserts for my arches and they have substantially helped me, my doctor recommended them and they are really amazing, little to no nerve pain in my feet now
[j358aia] (score 2, diepte 2) I actually haven't tried those before. But they probably do have more foot support. Vans are a bit more solid/cushiony, right?

I like to get the long laces for my converse to wrap around the back of the ankle for a little extra support. With long enough laces, you can double wrap.
[j353ouo] (score 2, diepte 0) Can I piggy back off this to ask what works in business casual (so, *not* sneakers)? And ideally goes with a fairly femme wardrobe?
[j359l7e] (score 2, diepte 0) Best arch support hands down are any of the shoes from Taos. You can actually buy their footbeds separately and put  them into other shoes, which is what I do since I wear lace up high tops for ankle support
[j35kuk9] (score 2, diepte 0) I got orthotics and wear them nearly everyday. They’re basically inner soles custom made to my feet to give me the right support. My arches actually ache if I’m on my feet a lot without wearing them. I can wear them in nearly any pair of shoes. Go to a podiatrist.
[j3715x8] (score 2, diepte 0) Never talked to a doctor about this so ymmv, but I have very flat feet and find personally that a mild to moderate heel is much more comfortable for me than flat shoes. Anything with at least a small platform too, to give cushion between my feet and the ground. I also stick a thin flat memory foam insole in all my shoes - I'm in the same boat where anything with "arch support" just feels like forcing my feet into an unnatural shape. For heavy activity shoes I love my Nike Airs especially for hard floors, but daily going out shoes are ankle boots with a platform and moderate heel (killstar broom riders if any other goths are lurking and want a recommendation, lol)
[j375bg0] (score 2, diepte 0) I wear Orthofeet - it comes with customizable inserts and arch support if needed. I have many of their sneakers, a pair of loafers, and winter boots
[j377047] (score 2, diepte 0) I love brooks.
[j37beev] (score 2, diepte 0) I wear Converse. They help me a lot, idk why but those are the only shoes I have ever worn. I have had sketchers, nikes, etc but converse all the way.
[j3jp3qd] (score 2, diepte 1) Same here!! New to the barefoot shoe thing, but I started seeing a pattern where any structure in a shoe caused me MORE pain than when I was wearing totally flat shoes, so I decided I might as well give my toes room to breathe and get a flat sole plus a foot-shaped shoe! So far, so good, except my ankle doesn’t love them so I’m taking it slow to rebuild some ankle strength since my actual feet are VERY happy. 

More on the structure thing: I saw someone on a different forum recommend HOKA and I tried them - literally the worst foot pain I’ve ever had while walking!! Took them off after five minutes. I was so bummed! Thought back to high school where I exclusively wore Converse and something clicked! So glad to have put the puzzle together: my feet need the flexibility to collapse as I walk since that’s just how I’m built! Anything that produces a manufactured arch is just torture at this point!
[j3kt2nd] (score 2, diepte 2) Oh I haven’t heard of Duckfeet yet! I’ll have to look into them! Be Lenka makes the cutest ones for sure, but they’re pricy. Softstars are also really good, but they’re ugly AND pricy. But hey, I’ll do whatever I have to do to stay out of pain
[j374lku] (score 1, diepte 1) I literally went yesterday. They’re great.
[j37rap5] (score 1, diepte 3) I just went for insoles
[j33sk0r] (score 1, diepte 0) Anything high enough to provide additional ankle support. All my tennis shoes are high top basketball shoes. All my boots and heels are at least over the ankle. It really helps.
[j344kkj] (score 1, diepte 0) I recently got some New Balance 515 walking shoes for work. My feet are very comfy and supported and I only paid $50 at Academy. Worth trying out.
[j358wah] (score 1, diepte 3) Yep! I wear insoles in all shoes as well. I also wrap the laces with converse.
[j374xf7] (score 1, diepte 4) I wear high top BANGS. I have two pairs and they’re great for ankle support.
[j37c7t2] (score 1, diepte 1) Converse are the only shoes my flexible flat feet tolerate!
[j34m9h9] (score 1, diepte 0) I was recommended Hoka & Brooks by my podiatrist. Got the Hoka One One Arahi first & they were awful for me. Eventually figured out I needed a wider toe box & got the Brooks Adrenaline which I'd highly recommend & I wish I switched sooner. Basically, it depends on your individual needs but both those brands I'd recommend :)
[j34rppj] (score 1, diepte 0) I like Kuru’s
[j3756zh] (score 1, diepte 1) I have sorel booties, they also make cute stuff, and put an insert in them.
[j4erp5t] (score 1, diepte 1) Doc Martens. They make some more business casual styles, not just chunky boots! They feel nice for me and give me good support.
[j35n15l] (score 1, diepte 0) Vionics! Shop around for sales.
[j3abfjb] (score 1, diepte 0) LL Bean makes wonderful snow sneakers for the winter that fit hinged AFOs in them. Are they stylish? Not really. But they are a whole lot better looking than a lot of orthopedic options!
[j3jw60p] (score 1, diepte 2 OP) Omg yes I’ve had the same experience! Most athletic shoes are built for arch support and I just can’t do it. Anything Nike or HOKA or adidas is so narrow and high arch that it just kills me and I end up returning or selling them. I really trust your review based on this info, thank you!
[j3jw1hq] (score 1, diepte 1 OP) Thank you! I’ve been looking into Duckfeet shoes and these seem to have a similar philosophy and I’m really excited about their designs and price.

=== THREAD 8hla8v ===
SUBREDDIT: r/thenetherlands
DATUM: 2018-05-07  SCORE: 34  REACTIES: 36
TITEL: Burgers met natte voeten wijzen vooral naar de overheid
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dykom51] (score 65, diepte 0) En zoveel mogelijk alle tuinen vol tegelen! Heel fijn, zo'n onderhoudsarme tuin, maar het water zal ergens heen moeten.
[dykqui0] (score 43, diepte 1) "Ja, maar ken da dan nie gewoon bij de buren weglopen? Die hebbe wel een grasmat. Hoeso heb _ik_ daar dan last van? Ze kenne toch gewoon meer putjes aanleggen?"
[dykpafc] (score 38, diepte 0) Maar we gaan er verdomme niet voor betalen!!1
[dykrf06] (score 37, diepte 2) dit klinkt wel echt als het soort mensen dat een betegelde tuin zou aanleggen
[dykrbqk] (score 36, diepte 1) Kan me voorstellen dat het een beetje standaard afwegingen zijn. Moeten we nu x miljoen extra investeren voor iets wat maar eens in de 10 jaar voorkomt? 

Net zoals Prorail best duurdere wissels kan plaatsen zodat we drie dagen per jaar minder vertraging hebben. Echter is het de vraag of dat het geld wel waard is.
[dykqlc1] (score 22, diepte 0) Ah poep, net weer te laat met posten.

Anyway, dit stukje springt er bij mij uit.

>Kunst vindt het opvallend dat veel mensen in het onderzoek het als een probleem ervaren dat hun straat af en toe blank staat. "Water op straat bij hevige buien hoort juist op te treden. Dat water bij hoosbuien even in de wachtkamer staat terwijl het riool op volle kracht afvoert, is niet erg en is goedkoper dan grotere riolen aanleggen." Volgens hem moeten we er vooral aan wennen dat het steeds vaker gebeurt.

Dit vind ik vreemd. Is dit de normale gedachtegang wanneer men wegen aanlegt?
[dykrgkn] (score 19, diepte 1) Combinatie van beide, door klimaatverandering krijgen we meer frequente en ook zwaardere buien in Nederland. Maar aan de andere kant zorgt de verharding in stedelijke gebieden er ook voor dat we meer problemen krijgen in deze gebieden doordat het water nergens heen kan. Wat het eerste punt dus verergert.
[dyksnle] (score 17, diepte 1) Dit stoort mij zo erg aan de houding van veel mensen richting belastingen en de overheid. En dan hebben we nog geluk dat we onze zaken qua belasting en het onderhoud van publieke werken. Ik heb menig Amerikaan horen zeuren over de te 'dure' belastingen, om een zin later beklaag te doen over de erbarmelijke staat van de publieke werken. Tjaah waar denk je dat belasting voor dient? Maar het zal wel weer het moeras inlopen of iets dergelijks.
[dyksm0i] (score 15, diepte 1) Ik heb al de perfecte oplossing. Ik heb namelijk nooit last van water. Zelfs al staat de straat hier blank, bij mij is het droog. De buren klagen wel, maar mijn plantenbakken verdrinken niet.

^Ik ^woon ^namelijk ^3 ^hoog.
[dykt4q4] (score 12, diepte 3) Ik had uit praktisch oogpunt in de achtertuin liefst gewoon een betonnen plak gehad, maar met het oog op leefbaarheid, waterhuishouding en bomen die mogen blijven leven heb ik gekozen voor half tegels en half vlonders met worteldoek er onder. Met nog een strook "moestuin" tegen de schutting.

Nauwelijks meer onderhoud dan echt helemaal dicht, maar het voelt toch een heel stuk minder verpauperd en/of industrieel.

Mijn punt is dan wel weer dat mijn achtertuin ook mijn werkruimte is, en dat onze grond ook geen volledige woonbestemming heeft. Ik heb zo het idee dat dat an sich al verschil maakt ten opzichte van de bevolkingsgroep waar jij op doelt.
[dykretk] (score 12, diepte 1) Het punt is namelijk dat de gemeente anders de rioleeringsbijdrage van burgers enorm zal moeten verhogen om dit te bekostigen, en dat willen ze niet.
[dykr0fd] (score 11, diepte 2) Start de auto alvast om op de hoek bbq briketjes, bier en lading vlees te gaan halen.
[dykuca7] (score 11, diepte 2) Dat zijn niet per se tegenstrijdige standpunten. Zo kan je stellen dat personen te veel moeten betalen in vergelijking met bedrijven. Of dat de belasting die wordt geïnd slecht wordt gebruikt zodat er te weinig naar bijvoorbeeld infrastructuur gaat.
[dyksizu] (score 7, diepte 1) Straten die blank staan zijn inderdaad niet per se problematisch. Het wordt (in principe) pas erg als het bij mensen naar binnen stroomt. Zit zelf vaak met gemeenten om tafel ter behoeve van bewustwording van de klimaatopgave en veranderingen voor de openbare inrichting. :)
[dykyymm] (score 6, diepte 1) NIMBY, letterlijk.
[dykt3ii] (score 5, diepte 1) Wat ik mis is hoe vaak het acceptabel is dat een straat blank staat. Ik kan me voorstellen dat dit prima is, als het bijv een keer per jaar hard regent. Maar als het steeds vaker gebeurd is het toch een goede waarschuwing dat er misschien meer afvoer nodig is? Waar ligt die grens?
[dyksojw] (score 4, diepte 1) Ja maar kan de overhoud dat niet betalen dan? /s  

/u/phosporus wacht nog steeds op de gratis bier partij.
[dykuc9p] (score 3, diepte 1) Mijn grootste ergernis aan het straatbeeld in menig wijk.
[dyl9rxt] (score 3, diepte 2) "60% of the time, it works every time."
[dyku77h] (score 3, diepte 2) Ik stap over naar een andere gemeente hoor!
[dyktd3q] (score 3, diepte 3) Sowieso, aangezien ze andere eisen hebben. De norm voor dijken hangt trouwens af van de dijkring.
[dykqrzp] (score 3, diepte 0) Komt het werkelijk door klimaatverandering, of omdat de overheid laks is of gewoon omdat er meer mensen zijn en dus meer bebouwing is?
[dylv0ll] (score 3, diepte 2) waarbij een deel van die verharding ook is toe te wijzen aan de vermindering van gemeentelijk groen.
[dylxz1u] (score 3, diepte 3) Ben ik op dit moment  (komende maand of 3) aan het onderzoeken als onderdeel van mijn scriptie :)
[dyppfra] (score 3, diepte 5) Komt nog in mijn onderzoek terug, maar verschillende bronnen wijzen er wel op.

Bijvoorbeeld: http://www.operatiesteenbreek.nl/blog/tegels-verdrijven-het-groen-in-tuinen/
[dykt1we] (score 2, diepte 2) Volgens mij is de norm waar dijken nu op worden ontworpen een regenbui zo hevig dat deze maar eens per 100.000 jaar voorkomt. Riolering volgt blijkbaar een andere norm.
[dymt70f] (score 2, diepte 1) Ik werk voor het waterschap. Een doel van een straat 'kan' zijn het tijdelijk opvangen en bergen van een overschot aan regenwater. In mijn vakgebied heet dit hemelwater, wat ik persoonlijk een veel coolere term vind.

liever niet de straat blank, maar kostentechnisch is beter dan grotere riolen.
[dylopow] (score 1, diepte 1) Ik wil meer beter, minder slecht, minder belasting en er niet voor betalen!

\-    Vrijwel alle mensen
[dylul7s] (score 1, diepte 2) > Moeten we nu x miljoen extra investeren voor iets wat maar eens in de 10 jaar voorkomt?

ja, want over 10 jaar gebeurt het 100 keer per jaar.
[dykrgf5] (score 1, diepte 1) Aangezien er dagelijks nog 100'en kilometers file staat tijdens de spitsuren, ja.
[dyks9sh] (score 1, diepte 1) Er wordt bij dit soort dingen gewerkt vanuit de statistiek. Zo is het heel goed mogelijk voor Nederland om 100% (ok, 99,99999999%) veilig te zijn tegen overstromingen. Alleen betekent dat wel dat we dijken en dammen krijgen van een kilometer hoog. Dus niet heel praktisch of realistisch betaalbaar.
[dylg22f] (score 1, diepte 3) Ik kan je verzekeren dat onze dijken niet ontworpen worden op een regenbui. Wel op hoge waterstanden die het gevolg zijn van veel neerslag of smeltende sneeuw. De norm verschilt per locatie.

Voor riolering mag je al blij zijn als de 1/50 per jaar bui aan kan. Meestal is > 25 tot 30 mm/uur al voldoende voor beperkte overlast.

Het gevolg van een dijkdoorbraak is ook vele male groter dan een ondergelopen kelder en wat water op straat. Zie daar het verschil :).
[dykqun8] (score 1, diepte 1) Volgens mij alles van het bovenstaande, meer gek weer door klimaatverandering, overheid die meestal pas iets gaat doen als het op korte termijn fout gaat, de meeste mensen hebben geen zin om de tuin bij te houden dus straten het maar dicht en meer bebouwing in het algemeen
[dypmotf] (score 1, diepte 4) Interessant, is er echt minder groen? Of onderzoek je dat nog?
[dyktend] (score 1, diepte 1) In het algemeen is het lastig om te zeggen of een gebeurtenis veroorzaakt is door klimaatverandering. Echter is het in het algemeen de consensus dat klimaatverandering een verhoogd aantal extreme hoosbuien heeft veroorzaakt.

Dat betekent natuurlijk niet dat de ervaren overlast daarmee in verhouding staat. Dat wordt namelijk erger vanwege de bestrating.
[dylupis] (score 0, diepte 2) > Net zoals Prorail best duurdere wissels kan plaatsen zodat we drie dagen per jaar minder vertraging hebben.

Als je daardoor het aantal wissels kan verminderen, dan kan het mogelijk nog goedkoper uitpakken op de lange termijn.

=== THREAD a79788 ===
SUBREDDIT: r/thenetherlands
DATUM: 2018-12-18  SCORE: 101  REACTIES: 36
TITEL: Hoe ver moet een Gelderlander reizen voor droge voeten?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ec19yui] (score 19, diepte 0) Apeldoorn aan zee? Perfect.
[ec17zgm] (score 17, diepte 0 OP) De kaart geeft de reisafstand weer die gereisd moet worden om aan grote overstromingen te ontsnappen. Dit is natuurlijk een hypothetische situatie, in werkelijkheid is dit gebied gecompartimenteerd. Zo loopt het Amsterdam Rijnkanaal (met dijken) van Wijk bij Duurstede naar Tiel, water uit een dijkdoorbraak bij Kesteren zou dus niet verder moeten stromen dan dat. Mocht dat alsnog gebeuren, dan loopt de diefdijk nog tussen Culemborg en Gorinchem (hier de westgrens van de Betuwe). Ook zou bij een grote dijkdoorbraak de waterstand benedenstrooms snel afnemen doordat de aanvoer van het water over een groot overstroomd gebied verspreid wordt. Dijken stroomafwaarts of aan de andere kant van de rivier zouden daardoor veel minder snel bezwijken.

Dit soort analyses worden gedaan om eerst hoog over te kijken waar de grootste risico's plaatsvinden, hierna kan er ingezoomd worden op risicogebieden en kan de analyse veel uitgebreider herhaald worden, uiteindelijk zelfs met overstromingssimulaties en verticale evacuatie (gebouwen). Met deze werkwijze wordt veel tijd bespaard.
[ec1c5i8] (score 8, diepte 2 OP) Ik weet niet precies wat je bedoelt? Ik weet dat de universiteit van Groningen hier ook af en toe post, bedoel je dat? Daar heb ik geen band mee in ieder geval. Ze maken wel leuke kaartjes met leuke analyses trouwens!
[ec1vl2k] (score 8, diepte 2) *IJssel
[ec1k3w7] (score 6, diepte 3) u/Geodienst, dacht ik
[ec1b9v8] (score 6, diepte 1) Dat wordt veel aan het klimaat doen als je dat zo wilt houden.
[ec1dcnf] (score 5, diepte 3) Can the real mapman please stand up?
[ec1izyi] (score 5, diepte 3) Dat is de Geodienst van de RUG, inderdaad ;)
[ec18o1i] (score 5, diepte 0) Ik weet niet precies waar allemaal rekening mee is gehouden, maar ik zou 3cm water om het huis hebben als het water zo ver zou komen. Zo precies zal het bij deze kaart niet gaan, maar wel erg leuk om te zien!
[ec1dbqq] (score 4, diepte 2) Ik dacht precies hetzelfde! Zou zweren dat er nog een user was met 'geodata' in de naam; zie vaker dit soort kaarten voorbij komen. Maar dat kan aan mij liggen.  
Wel mooie kaarten, kan dit soort posts erg waarderen.
[ec1a1il] (score 4, diepte 1 OP) Om te kijken waar er overal water zou staan heb ik de laag 'overstromingsdiepte' van de klimaateffectatlas gebruikt ([http://www.klimaateffectatlas.nl/nl/](http://www.klimaateffectatlas.nl/nl/)). Deze laag is/vind ik erg grof. Volgens mij wordt er bijvoorbeeld geen, of niet voldoende, rekening gehouden met waterstandsverlagingen door het overstromen van grote gebieden. Ik heb daarom niet naar de diepte van het water gekeken. Dit soort analyses dient echt alleen om probleemgebieden aan te wijzen waarna je verder inzoomt op die gebieden. Maar ik vond het een mooi kaartje, dus heb ik hem hier neergezet ;)
[ec1f0g5] (score 4, diepte 2) Mwah, dat zal ik niet missen.
[ec199vb] (score 3, diepte 0) Flipje krijgt natte voeten!
[ec1r3ur] (score 3, diepte 1) Dit lijkt over rivieroverstromingen te gaan. Apeldoorn aan de Rijn dus.
[ec1eelz] (score 3, diepte 1 OP) Het laagste stuk achter de Rijnkade niet hoor!
[ec1k94x] (score 3, diepte 1) Kaart van **Gelderland**
[ec1bs5j] (score 2, diepte 1) Heb jij/hebben jullie een nieuw account? Of zitten er op deze subreddit twee kaartenmensen?
[ec1cemx] (score 2, diepte 2) De klimaateffectatlas is ook bedoeld om zo grof te zijn. Het is namelijk een basis-tool die gebruikt kan worden door overheidspartijen als input voor welke aspecten er mee genomen moeten worden in de stresstesten. Als namelijk in de klimaateffectatlas wordt aangegeven dat overstromingen uit regionale wateren geen rol spelen voor je gebied, dan hoef je daar geen uitvraag voor kaarten daarvoor uit te gaan zetten voor je stresstest.
[ec1roet] (score 2, diepte 2) Ja shitjes
[ec1dva0] (score 2, diepte 0) /r/arnhem heeft het geluk droog. Phewie.
[ec1gg10] (score 2, diepte 3 OP) Als je maar niet op de begane grond woont ;)  
Plus: De Rijnkade wordt hard aangepakt om (nog) veiliger te worden.
[ec1jsor] (score 2, diepte 1) > Lacht in Enschede

Wanneer er van Nederland ongeveer 40% land overblijft komen die tanks vanuit Germanie gewoon de grens weer over :)
[ec1ssyj] (score 2, diepte 0) Toch geinig, ik woon letterlijk op een meer, maar mensen uit Tiel moeten verder reizen voor droge voeten.
[ec1cbjp] (score 1, diepte 3) Volgens mij wel, zitten inderdaad vaak goed uitgewerkte kaarten bij.
[ec1iba5] (score 1, diepte 1) Mooi kaartje! Ben ook wel benieuwd naar dit soort kaarten voor andere provincies, juist ook Friesland en Groningen wat allemaal wat lager ligt natuurlijk
[ec1durz] (score 1, diepte 3 OP) Dat klopt, en dat is dus eigenlijk precies hoe ik hem nu dus gebruikt heb. Eerst kijken of er wel wat speelt voor je hele zware analyses gaat laten lopen om te kijken wat er speelt.
[ec1rhbc] (score 1, diepte 2) Ach, dan hebben we tenminste Apeldoorn met een paar leuke stranden.
[ec1azaa] (score 1, diepte 0) Wij hebben het huis zo gekocht dat we net droog liggen. (Maar ook echt net)
[ec1g1o5] (score 1, diepte 2) Godver, daar woon ik.
[ec233dc] (score 1, diepte 4) Haha kak, begane grond is waar ik woon. Verder weet ik van de plannen, ze zagen er goed uit.
[ec1hy2l] (score 1, diepte 0) De hoge Veluwe heet dus niet voor niets zo.  😂
[ec2kj1r] (score 1, diepte 1) 1 van de drie niet-overstroombare gebieden in Pandemic-Rising Tide
[ec1mdcu] (score 1, diepte 0) Woon op de tweede etage, flinke overstroming die mij wat doet ;-)
[ec2kgi8] (score 1, diepte 0) Utrechtse heuvelrug net niet te zien op deze kaart.
[ec2skpi] (score 1, diepte 0) Als ex-Betuwenaar; laat maar onderlopen de boel. Niks te zien daar, move along now.
[ec3lpxr] (score 1, diepte 0) Heb ook zo'n kaart voor heel Nederland? Ik vraag me namelijk af of ik mijn rubberboot op de eerste verdieping of op zolder moet opbergen.

=== THREAD 1skko0o ===
SUBREDDIT: r/nederlands
DATUM: 2026-04-13  SCORE: 1  REACTIES: 36
TITEL: Mensen met brede voeten, welke schoen moet ik hebben?
POST (source_id=post):
Voorheen kocht ik voornamelijk DC shoes omdat ze zo super comfortabel zitten.

Af en toe wil ik ook wat minder grove schoenen dragen die passen bij wat passendere kleding zoals een pantalon of tijdens het sporten.

Dus daarom de vraag, welke schoenen voor mensen met brede voeten zijn geschikt voor het sporten en welke voor onder een nette outfit met pantalon?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ofzttg9] (score 5, diepte 0) Newbalance
[og08i24] (score 4, diepte 0) Zalando is helaas een van de weinige merken met een filter voor brede schoenen. ‘Wijd’ noemen ze het. Geweldig. https://www.zalando.nl/herenschoenen/?shoe_width=wijd
[ofztig8] (score 3, diepte 0) Birkenstock
[ofzxqre] (score 2, diepte 1) Ik draag ook Van Bommel's, volgens mij is 'H' de breedtemaat voor brede voeten. F is smal, G normaal.
[og2vw9j] (score 2, diepte 1) Ik heb ook vrij brede voeten met een hoge wreef, new balance is altijd goed.
[ofztyng] (score 2, diepte 0) Brede.
[ofzwwem] (score 2, diepte 0) Nike SB dunk low

Nike air force 1

Jordan 1 low

New Balance 450

Adidas Ozweego

Heb niet alleen gigantisch brede voeten, maar ook een hoge wreef waardoor hoge modellen geen optie zijn.
[og1v4yv] (score 2, diepte 1) Samengevat schoenen die goed passen zitten vaak het meest comfortabel 🤣
[og4zima] (score 2, diepte 2) Ai, dat is wel shit ja. 
Welk gedeelte van de schoen zit niet lekker?

Bij mij knelt het niet, maar er is voorin geen ruimte over aan de zijkanten dus koop ik ze een maatje groter. Maar ik heb al maat 47, dus het is eh.. slim pickings.
[ofzxjth] (score 2, diepte 0) Crocs
[ofzzpt3] (score 2, diepte 0) Skechers heeft voor de meeste modellen een extra brede variant.
[ofztb72] (score 1, diepte 0) Ik heb een paar nette van Bommel schoenen in een breedte maat.
Ook een paartje Floris van Bommel sneakers.

Voor de rest lees ik mee want zoek ook goede alternatieven.
[og0cepy] (score 1, diepte 1) Verschrikkelijk.
[og1lveb] (score 1, diepte 1) Puma suede XL, is qua stijl ook een een beetje te vergelijken met de DC schoenen.
[ofzugmz] (score 1, diepte 0) Voor sneakers, Hoka heeft heel modellen in breed en extra breed.  Voor nettere of semi-casual schoenen, Clarks of XSensible. Die laatste zijn duur, maar hemels voor bredere voeten.  Voor wandelschoen Meindl.
[og33c29] (score 1, diepte 2) 💯😁
[og33mxg] (score 1, diepte 3) ![gif](giphy|cXblnKXr2BQOaYnTni)
[og4v1pp] (score 1, diepte 1) Ik vind de Nike Air force 1's echt mooie schoenen, maar jezus wat zijn ze oncomfortabel voor mn brede voeten. Elke keer als ik ze heb gekocht is het lijden om ze te dragen. Mooie schoenen, maar nooit meer.
[ofzyc0a] (score 1, diepte 0) Laatste twee keer Waldlaufers gekocht. Prima schoenen.
[og010rf] (score 1, diepte 0) Hoka Transport 2 wide.
[og01dur] (score 1, diepte 0) Ik heb laatst Santoni sneakers gekocht echt hele hoge kwaliteit (wel heel duur) 
Let wel op, de maten vallen erg groot. 
Misschien alleen niet voor sporten geschikt. misschien is dan Philippe Model wat.
[og033an] (score 1, diepte 0) Altra voor sporten.
Nette schoenen zijn vaak wel in meerdere breedte maten te krijgen
[og053eg] (score 1, diepte 0) Vans knu school of asics
[og0bp21] (score 1, diepte 0) Zeer brede voeten hier: loop graag op Fila, Skechers. Die laatste gaan bizar lang mee en haal ik gewoon via Amazon. Na twee jaar nog als nieuw.
[og0nb35] (score 1, diepte 0) Maakt niet uit, ik loop er naast.
[og0qeie] (score 1, diepte 0) ASICS zitten echt heerlijk en reebok classics
[og2wm6y] (score 1, diepte 1) Asics zijn juist altijd aan de smalle kant. Die moet je niet nemen als je brede voeten hebt tenzij het een echt een breedtemaat is.
[og10bzs] (score 1, diepte 0) houten klompen. (als ik na de bever ga voor die voeten scan gaan de schuifjes op volledig rechts, alles op maximaal breed, dik, hoog en groot (maat 43, dat is dan wel normaal) naast mijn bergschoenen (Hanwag Wide > Meindl) passen alleen mijn houten klompen mij echt. Ik heb nederlandse en belgische legerschoenen (nieuw) gehad. loop ik helemaal aan gort en hou er ook blessure aan over. Ik kan een halve avond mijn floris van bommel kakbal schoenen aan. (dat is overigens een wonder) en gympen doe ik niet aan, vind ik pauper. Vans al dat andere ongein spul hoef je niet te proberen, verslind je in weken.
[og1zbx8] (score 1, diepte 0) Ik draag al jaren Geox met plezier. Ze werken ook tegen hielspoor en hebben een leuke selectie sneakers die best prima onder een pantalon staan.
[og3001t] (score 1, diepte 0) Heb zelf zeer brede voeten en ik merk dat ik toch het fijnste loop op Timberlands mits je de juiste brede schoen/hiker vind.

Als je op timberland.com kijkt en dan naar de outlet gaat staan er aardig wat schoenen die soms tot 70% zijn afgeprijsd
[og3uf3t] (score 1, diepte 0) Ik heb een paar jaar in Australie gewoond en ben daar mega fan geworden van RM Williams voor nette schoenen - en dan specifiek de modellen in H-leest voor mijn absurd brede voeten.  
Je kunt ze in NL via internet bestellen, kost een paar centen maar dan heb je ook echt wat.
[pf265s9] (score 1, diepte 0) Xsensible
Mephisto
Meindl
Floris

Ik heb breedte K.
Voetscan van Bever is wel handig, heb je alle details voor de toekomst!
[ofztdxq] (score 0, diepte 0) Ik heb prachtig brede plat voeten en draag graag Mason Garments.
[ofztomy] (score 0, diepte 0) Ecco voor net wel 's geprobeerd?
[ofzvfgd] (score 0, diepte 0) Ik heb iets bredere voeten en de sneakers van van Bommel zitten perfect (met zooltjes) en die van Xsensible ook. Zijn wel allebei aan de prijs en imo zijn de van bommeltjes te duur voor de kwaliteit. Als iemand anders goedkopere opties heeft waarbij  je de zooltjes kan vervangen zou dat top zijn.
[ofzvi05] (score 0, diepte 0) Voor sporten zou Nike of Newbalance een goede optie kunnen zijn. Ook Sketchers zijn goede sportschoenen voor brede voeten.


Voor onder een nette outfit vind ik tricky, want ik weet niet of je een vrouw of man bent. Ik weet dat Manfield nette schoenen verkoopt. Daarnaast Ecco, Gabor en Tamaris ook. Als je geen nette sneakers wilt kan je kijken naar brede loafers.
[ofzvuvm] (score 0, diepte 0) Duckfeet schoenen deze zijn handgemaakt in Denemarken veelal te koop via Duitse postorderbedrijven (entenschuhe) ik zweer erbij.

=== THREAD 1ne4jl2 ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-11  SCORE: 19  REACTIES: 36
TITEL: Looking for sneakers that are cute and don’t look like running shoes
POST (source_id=post):
I am a teacher, so I am standing all day. I need shoes that I can wear with any outfit and don’t look like running sneakers. I attached a pick of my ideal style, but I haven’t found any good ones that actually look like this yet. So far I’m thinking Dr Shols time off sneakers. Anyone try these? Or have other suggestions?

(As a side note, over the summer I had zero pf flair ups or pain and now that I am back teaching I’m already in excruciating pain again 🙃)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ndmwhiy] (score 11, diepte 1) APOGEE!!!

https://preview.redd.it/fn78n1m3kjof1.jpeg?width=1179&format=pjpg&auto=webp&s=4d1c42a4078d7da17a20b88a11d0335f095f0307
[ndlwvz6] (score 6, diepte 0) Kuru should have some options as well.
[ndmaxzc] (score 6, diepte 0) I have worn the Dr Scholl’s Time Off sneakers for several years - I’m on my 3rd pair.  I use the power step pinnacle insoles in them.  They have been great for me. I cannot wear very many shoes because my PF will flare up. I purchased them because, like you, I needed a pair of tennis shoes that look decent for work.  If you do decide to purchase them, I hope they work for you!
[ndm8cpk] (score 4, diepte 0) I use Reebok Club C 85 with insoles from Feetz. I don’t get flares up easily when I wear them, even after hours. It’s my go-to work combo.

Note: I have wide feet, mid-low arches and plantar fasciitis in both feet.
[ndmsfzs] (score 3, diepte 1) I love, love my Kuru shoes!  They actually seem to bring healing to my PF, not just feel good. I also get compliments on how they look.

https://preview.redd.it/s0tikuh3gjof1.jpeg?width=3024&format=pjpg&auto=webp&s=31991315219f41aa89688005fd4cf1539935bb0e
[ndmm1ic] (score 3, diepte 6) I know how frustrating it can be to find shoes that fit when you have a bunion and/or PF.  I hope you find some that work.
[ndmxpti] (score 3, diepte 1) Second these! Very very comfy & cute!
[ndmdfvk] (score 2, diepte 1) I bought these but my one pinky felt squished (i bought them in wide). Do you feel like it will loosen up ?
[ndmhl9u] (score 2, diepte 2) I’m not sure if they will loosen up enough for that.  I have a bunion on one of my big toes, but it’s not huge, and these work for me.  I can rarely find flats or heels that will work because of my bunion.
[ndmllef] (score 2, diepte 5) Ok thanks
[ndmefpj] (score 2, diepte 0) Taos Plim Soul Luxe. They come in widths and have an incredible insole. I have the white leather. I never had to break them in either.
[ndmwgkz] (score 2, diepte 0) Ecco. I got a few cute pairs - gray, white, and pink. They go with everything.
[ndtquoq] (score 2, diepte 2) https://a.co/d/4O1Hitd
[ndnea8d] (score 2, diepte 0) Birkenstock Bend-the amazing Birkenstock footbed in a cute lace up
[ndof27a] (score 2, diepte 1) Do you feel like the toe box is roomy
[ndohrbm] (score 2, diepte 2) For me yes-I work retail & work in Topos which have a wide toe box & I wear Injinji toe socks daily. If I wear the thinnest Injinis the Birkenstocks are fine but I believe you can get them in a wide.
[ndr2jjl] (score 2, diepte 2) I have this pair

https://www.vionicshoes.com/winny-sneaker.html
[nds0tu5] (score 2, diepte 2) Vionic Paisley is cute.
[ndz4m6x] (score 2, diepte 4) So far so good. All in all it is very comfortable for me. Heels, toe box, lightweight, and stylish.
[ndpvgr6] (score 2, diepte 0) My podiatrist recommended powerstep pro tech or superfeet green insoles, so you could always try replacing the sole of any shoe with one of those and see if it works.
[ndtftz2] (score 2, diepte 1 OP) I was thinking about going to fleet feet and doing this but i dont know if they have the type of shoes i want since its mostly a running shoe place
[ndlx5ys] (score 1, diepte 1 OP) Is there a specific shoe you recommend?
[ndm1cmx] (score 1, diepte 2) I have a pair of the Roams and like them, but don’t know if they fit they style you’re looking for.
[ndmi41n] (score 1, diepte 3) It doesn’t squish any of your toes?
[ndmkcku] (score 1, diepte 4) No
[ndof2zr] (score 1, diepte 1) Which model
[ndu1nlz] (score 1, diepte 3) Do they have a roomy toe box
[ndp3t6d] (score 1, diepte 3) They have the regular/wide
[ndp956b] (score 1, diepte 0) Bionic
[ndq7ntv] (score 1, diepte 1) Which model
[ndr3m4n] (score 1, diepte 3) Thanks! Do you feel like it’s roomy in the toe box
[ndsxz8k] (score 1, diepte 3) How’s the toe box?
[ndq0uih] (score 1, diepte 0) Find a local shoe store with Ecco, Brooks, Hoka, etc. Tell them what you want and try on several pairs to see what works best for you. Everyone's feet are different. There's no one perfect pair of shoes.
[ndttu57] (score 1, diepte 2) Fleet Feet mostly has sneakers but they might have some that work for you.
[ndrkt2k] (score 1, diepte 0) alo recovery shoes
[ndtfhaa] (score 1, diepte 0) Oncept - expensive but worth it. They last forever and have very cute retro styles. Very comfortable for PF with thick cushioned insoles.   They have some on sale.   Search the web site with the word Archive.  I also got several pair marked down 50% at Von Maur and two on Ebay new but discontinued.  The company is great.  Returns are super easy and when you return they give you an additional $25 to apply to a new pair.  Once i ordered two pair that were Archived and they ended up not having them. They gave me a credit for the shoes plus $125 to put toward a full price pair.  If you end up buying a pair i suggest buying an extra pair of insoles.  I actually had a pair of slip on kid leather shoes that i had worn almost everyday for years.  They had gotten scuffed up and i decided to dye them.  The dye turned out to be paint and started chipping off.  I ended up washing them on gentle and air dried them like i would tennis shoes.  They came out looking great.  I continue to wear them around the house and in the garden.  I swear they are indestructable.  I have replaced the insoles once but the soles barely look worn.  Amazing shoes.
[ndtj6fh] (score 1, diepte 0) The Time Offs are so cute! I don’t have any suggestions, I’m following because I need cute shoes for work as well.
[ndwfphp] (score 1, diepte 0) I would recommend Groundies Footwear. The NOVA shoes look very similar to your picture
[ne9heu8] (score 1, diepte 0) Oh such cute shoes! I make sure that I have my custom molded inserts no matter what shoe I’m wearing, unless they’re Crocs or something like that. I can no longer wear open toe/open back shoes. I get sneakers similar to that off Temu or Wish.
[neebz82] (score 1, diepte 0) Dolce Vita tennis shoes model Zina reminds me of this look. I couldn’t upload a pic. Each color seems to have different stripes/styling. $139

=== THREAD 1nb4g0e ===
SUBREDDIT: r/bunions
DATUM: 2025-09-07  SCORE: 72  REACTIES: 36
TITEL: 1.5 years of toe spacers and minimalist shoes
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nd1lri7] (score 34, diepte 0) You post pretty regularly in support of these products and say they've helped. But, despite multiple asks, you have never shown a "Before" picture. I believe what I can see. 

The scientific studies say it is not possible to reverse bunion torque, nor have space between toes without the spacer in between the toes at the same time. So until I see side-by-side pics I call BS.
[nczcci1] (score 30, diepte 0) Do you've any before pictures that you can post? Would be great to see the progress
[nd082ji] (score 12, diepte 2) Just add a picture as a comment instead of updating the post
[nd4660v] (score 12, diepte 2) Still waiting for that “new post”
[nczr7ap] (score 11, diepte 1 OP) Trying to figure out how to edit the post to add more photos. Tech support!!! 🙃🙏
[nd01qsz] (score 11, diepte 3 OP) I have exclusively worn minimalist shoes or sandals for nearly 2 years. When things were really bad, I could not wear close-toed shoes at all. I did the high sierra trail in boots that didn’t fit my feet and gave myself a horrible tailor’s bunion. The larger bunions had already been developing for at least 10 years due to being a woman with wide feet trying to wear cute heels and conventional footwear.

The correct toes I wear around the house or inside shoes for as long as I can tolerate- sometimes up to 8 hrs at a time. I sometimes skip a few days, but  I always come back to them.
[nczrbp8] (score 10, diepte 1 OP) Correct Toes, altras, whitins and lunas! 😊
[nd1l6d6] (score 10, diepte 0) Amazing work. I’ve had no pain from bunions for over 6 years now using similar tools.

Started wearing correct toes in 2019. Been wearing Vibram five fingers and Vivobarefoot since 2017.
[nczvhnn] (score 9, diepte 0) Nice!  I started using Correct Toes about five  month ago and I've been doing toe exercises/stretches as well.  I have seen improvement with my bunion foot and my other (non bunion) foot looks great.  I wear Topo sneaks or just walk around barefoot.  I am anxious to see where I'll be after 1.5 years of this.
[nd0h0pn] (score 8, diepte 1 OP) The big toe has straightened out to some degree, but the bump hasn’t shrunk. It may be too late for that if it’s become a bone spur. Mostly I notice the whole shape of my foot is different. The muscles of the foot are strong and the toe splay is improving.
[nd0zeb5] (score 7, diepte 3) Towel pull is my fav.. coz it engages all little guys
[nd0d1fk] (score 6, diepte 1) When you say improvements, do you mean it looks like the angle is actually improving?
[nczo5cu] (score 5, diepte 0) Also the type of toe spacers and minimalist shoes you use? 🙏
[nd1en9w] (score 5, diepte 0) Are these what you're using? https://correcttoes.com/collections/toe-spacers/products/correct-toes-the-original-toe-spacer

And you can wear them with shoes?
[nd3kgu3] (score 5, diepte 1) I started wearing five fingers and holy relief!!
[nd4rk08] (score 5, diepte 2) If the glove fits 🤷🏻‍♂️
[nd1jejc] (score 4, diepte 3) how do you do this without your toe going in the wrong direction? (inwards)
[nd1pz5l] (score 3, diepte 3) do we have that feature?
[nd23fhr] (score 3, diepte 4) Nope
[nczrerz] (score 3, diepte 2) Thank you so much!!
[nd07qbr] (score 3, diepte 2) Toe stretches using a band and big toe lifts. The other toes stay grounded while lifting the big toe.
[nd0er5d] (score 3, diepte 2) Yes a little, but just more spacing in general in between all my toes.
[nd0d2ki] (score 3, diepte 0) Have you noticed the angle of your big toe actually improving?
[nd8z0g1] (score 3, diepte 2) I think they have a patent for the combo of the material (harder plastic) and ability to modify the gap space in the big toe. I do have these but I don’t use them often, I prefer the softer silicone ones which are cheaper.
[nda5gje] (score 3, diepte 3 OP) Awesome! I don’t know how bad your bunions were to start out, but I’d love to see pics! Mine were severe in terms of pain, but mild- moderate aesthetically.
[ndb3eka] (score 3, diepte 4) I really wish I’d taken a proper before pic. This was taken in 2019 about two months after I started wearing correct toes and eighteen months into wearing barefoot shoes.

https://imgur.com/a/D9fYdlP

I wasn’t even severe on the pain range, but the fact there was pain at all triggered me to take some action.

Heard a podcast with Daniel Vitalis and Ray Mclanahan and was away from there.
[nd9ao8q] (score 3, diepte 2 OP) Yeah! Don’t wear them inside conventional shoes though- ouch. You’ll be spreading your bunion straight into hard leather or a tight toe box!
[nd990mh] (score 3, diepte 1 OP) Do what? Haha. Return them closer to their natural shape?
[nd0vdxs] (score 2, diepte 2) Love Whitins!!!
[nd00lxk] (score 2, diepte 1 OP) What are your fave toe exercises?? 😊
[nd0vhsm] (score 2, diepte 0) Thank you for sharing and giving tips + hope!
[nd3re9h] (score 2, diepte 1) Can anyone explain why this brand, in particular, is so expensive? Are they that different than the other toe spacers out there? I have tried at least three different types at this point.  They didn't make much difference but they were also a lot cheaper.
[nda3ife] (score 2, diepte 2) Not daily anymore.

I wear them for working in the office, long distance hiking and leg training sessions, with injinji socks.
[nd1mst0] (score 2, diepte 0) Are you actively spreading your toes or is this how they are naturally?
[nd28qkc] (score 2, diepte 0) Wow, hard to believe! Good job💪
[ndbiumf] (score 2, diepte 1 OP) Just little increments around the house to start- put them on to clean or do dishes, and worked up to wearing them to work!!!
[nfixlb6] (score 1, diepte 2) Maybe you can just make a new post with before and after side by side?
[pcxl6d4] (score 1, diepte 1) It’s been a year, are you still seeing an improvement?
[ndberck] (score 1, diepte 3) Oh okay. Thank you. Good to know.
[nd9a1bt] (score 1, diepte 1 OP) How often do you wear your correct toes nowadays?
[o3nmjod] (score 1, diepte 2) Lol that post history is now hidden rather than just showing before photos.
[nd9ah30] (score 1, diepte 1 OP) Naturally, but obviously I’m weight bearing here. I did another post yesterday where I’m not weight bearing, which is not as dramatic!
[nd3i00a] (score 1, diepte 0) I wish I could had got those results.  I did it for 10 and I have surgery in December 😆
[nd3l79l] (score 1, diepte 0) So you used spacers for only your big toes?  Did you wear shoes with them?
[nd63b1p] (score 1, diepte 1) you can wear those in your shoes?
[nd6ap0a] (score 1, diepte 2) Some people do- not me!
[ndbe9ot] (score 1, diepte 0) I just can’t walk in the toe spacers, even in sneakers with wide toe boxes. How long did you start out walking in them?
[ndbgpk6] (score 1, diepte 0) Which are the best beginners vibrant 5-toe or vivobarefoot sneakers for women?
[ndbj6xj] (score 1, diepte 1 OP) I haven’t tried Vivos. I used to own a pair of vibram 5 fingers back in 2014 or so, but I was too embarrassed to wear them outside of hiking 😅
[ndr5m9h] (score 1, diepte 0) Don’t be sucked into this lie folks. There’s no way to correct a bunion other than a surgical procedure period.
[nds3wgp] (score 1, diepte 1 OP) There may not be a way to get the bump to disappear. But there’s a way to having more functional feet and less pain. If the bunion is advanced enough I agree with you.
[o2ftcpi] (score 1, diepte 0) Sexy bunions
[nczxasi] (score 0, diepte 2) Any model recommendations for Altra?
[nd7w9p5] (score 0, diepte 0) What the hell is going on here.  Did you do this on purpose????  Not being mean or anything I'm not trying to be I am thoroughly curious why anybody would do this to their toes.
[nd36r1h] (score -7, diepte 1 OP) I’ll do a new post since this community doesn’t allow photos in the comments 🙏

