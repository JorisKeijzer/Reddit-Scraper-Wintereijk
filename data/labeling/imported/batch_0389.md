# Label-batch batch_0389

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
Schrijf het resultaat naar `batch_0389.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(8 threads: 1ljscn5, 1q4mcde, 14mcxn2, dmaqho, mxbw7p, 1obxpub, 1i0sn03, egbacp).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ljscn5 ===
SUBREDDIT: r/werkzaken
DATUM: 2025-06-25  SCORE: 4  REACTIES: 32
TITEL: Inlegzolen voor werk
POST (source_id=post):
Ik heb sindskort een nieuwe baan waarbij ik de hele dag sta en loop, en nu vroeg ik me af of iemand tips heeft voor goede inlegzolen voor platvoeten, want na zo'n werkdag heb ik erg last van mijn voeten, maar ik heb zelf totaal geen verstand hiervan. Alvast vriendelijk bedankt.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mzmatcw] (score 7, diepte 1 OP) Dat ga ik maar is doen ja. Ik voel me nu een beetje belachelijk, ik ben zo 'online georiënteerd", dat het niet eens in me opkwam dat er ook nog een fysieke schoenenwinkel bestaat🤣
[mzm9441] (score 6, diepte 0) Ik heb hier absoluut geen kennis van, maar ik zou oprecht naar een schoenenwinkel gaan om advies in te winnen.
[mzn8bpk] (score 5, diepte 2) Bij een schoenenmaker/slotenboer zul je nog veel meer keuze zien dan bij een schoenenwinkel. Dat was i.i.g. mijn ervaring.

Ik heb trouwens bij een podoloog zooltjes op maat voor mij laten maken, dat is de allerbeste oplossing, helaas ook de allerduurste.
[mzmznmb] (score 5, diepte 0) Welk merk werkschoenen heb je ? De meeste merken bieden namelijk ook comfort zooltjes aan die redelijk goedkoop zijn. Als je een veiligheidschoen hebt mag je namelijk niet zomaar elk zooltje erin doen vanwege dat je schoen dan niet meer voldoet (denk aan anti statische kenmerk etc)
[mzncv0x] (score 5, diepte 0) Als de tips voor standaard zooltjes niet werken kan je ook zooltjes speciaal voor jou voeten laten maken bij een podotherapeut. Is wel prijzig maar het scheelt voor mij enorm hoe vermoeid/pijnlijk mijn voeten voelen na een werkdag. Afhankelijk van je zorgverzekering kunnen deze (deels) worden vergoed.
[mzn8qk5] (score 4, diepte 2) Oh maar heb je die gekregen van je werk? Hele grote kans dat je de inlegzolen dan ook gewoon kunt krijgen.
Ik zie regelmatig facturen langskomen met op de 1e regel schoenen en op de 2e inlegzolen.
Vraag het bij je werk, de leverancier van de werkschoenen is ook een optie dan.
[mzmawof] (score 3, diepte 2) Ah joh, helemaal niet gek. Je hebt een vraag, je stelt hem.
[mzojaw6] (score 3, diepte 4) Je kan misschien via je werk het één en ander vergoed krijgen. Praat even met je HR of manager.
[mzm9684] (score 3, diepte 0) Ik heb niet per se tips voor specifieke inlegzolen, maar wellicht een tip: ik ben nooit echt van de sneakers geweest, maar vooral tijdens mijn trips naar de US merkte ik dat m’n voeten echt óp waren na een hele dag slenteren. Ik probeerde eerst gel-inlegzooltjes, en dat was beter, maar nog niet helemaal… Dus waagde ik de gok door hardloopschoenen te kopen, puur om te lopen. 

Dat ging al beter, en mijn voeten hadden vele malen minder last aan het einde van de dag (ik snapte eindelijk waarom al die Amerikaanse toeristen hier op New Balance lopen 🤣).

Door de jaren heen verschillende merken en schoenen geprobeerd, tot twee jaar terug: in de winkel ‘n paar ONs gepast, en ‘t was alsof ik op ‘n wolk liep. Inmiddels heb ik ‘n aantal paar van dit merk, en het verschil is dag en nacht met andere schoenen… 

In middels is het merk ON ook in Nederland te verkrijgen (Intersport heeft ze), maar je kan ze ook online bestellen - dat zou ik in eerste instantie zelf niet aanraden. Schoenen zijn enorm persoonlijk qua voorkeur, dus eerst even passen en ermee lopen in een winkel is mijn advies.

Ja, ze zijn vrij prijzig (rond de €180-€200 meen ik), maar zeker als je ze dagelijks moet gebruiken is het ‘t absoluut waard.
[mzmajcz] (score 3, diepte 1 OP) Bedankt voor het uitgebreide antwoord, het probleem is alleen dat ik werkschoenen moet dragen dus sneakers zijn helaas geen optie, ik ga denk ik maar gewoon naar de schoenenwinkel zoals iemand anders me adviseerde.
[mzn3ic2] (score 3, diepte 0) Ik heb werkschoenen, elten maddox grey met boa sluiting.

Deze zijn zeer licht, hebben een soort schuim in de bodem wat zorgt dat je niet ergens in trapt waarbij de meeste schoenen dit met harder materiaal verstevigd hebben.

Dit is een lage schoen, minder steun aan enkels, maar dus ook minder zwaar. Sinds ik deze al 3 jaar gebruik (elk jaar 1 set) heb ik nooit last van mijn voeten. Ik loop er zelfs privé op
[mznavkz] (score 3, diepte 0) Als iemand met normale voeten had ik dit ook, de inlegzolen van de action hielpen perfect.

Als je echt platvoeten hebt gewoon een goede schoenenwinkel bezoeken, dit soort problemen ga je overal in je lichaam voelen
[mznffdd] (score 3, diepte 0) Bij een Podotherapeut of podoloog kan je zolen op maat laten aanmeten, steunzolen. Eventuele vergoeding vanuit je aanvullende verzekering.
[mznt4px] (score 2, diepte 3 OP) Ik denk dat dit ook iets voor mij is, voor zoiets als dit mag het best wat kosten. Bedankt voor het advies.
[mznu2z9] (score 2, diepte 3 OP) Bedankt voor het advies, maar ik heb mijn werkschoenen zelf aangeschaft, het paar schoenen dat ik van werk had gehad was al helemaal dramatisch qua ondersteuning. Maar ik ga inderdaad eens kijken of het merk werkschoenen dat ik heb ook inlegzolen verkoopt. En anders ga ik gewoon naar de schoenmaker of podotherapeut, zoals mensen adviseerden.
[mzm9crc] (score 2, diepte 0) Koop bij de schoenenmaker inlegzolwn met voetbed. Dit helpt mij enorm.
[mzndh4c] (score 2, diepte 0) Als inlegzolen geen optie zijn, ik had dezelfde problemen als OP, probeer dan de werkschoenen van Puma.  Sinds ik deze draag heb ik zelden last meer, alleen nog als ik 10 uur gestaan en gelopen heb (wat eerder uitzondering als regel is gelukkig) 

Ze hebben een betere ondersteuning voor de middenvoet en hoewel ze iets boven de prijzen liggen van wat de meeste werknemers vergoeden, zelf iets bijbetalen was voor mij de moeite waard.
[mznfuur] (score 2, diepte 0) Schoenenwinkels verkopen standaard zooltjes die zorgen voor wat meer comfort. Wel je het goed doen? Ga dan naar een podoloog. Deze kan kan steunzolen op maat maken. Soms vergoed je zorgverzekering dit ook (deels).
[mzpqqjd] (score 2, diepte 0) Podotherapeut inderdaad. Ik zou echt niet die kant en klare zooltjes kopen als je toch al voetproblemen hebt. En natuurlijk goed schoeisel maar ook daar kan de Podotherapeut  bij helpen want die kijkt ook naar hoe je loopt enzo.
[mzmb1h6] (score 1, diepte 1 OP) Thanks, ik ga inderdaad gewoon naar de schoenenwinkel, en hun zullen vast weten wat het beste is voor mijn voeten.
[mzntcz4] (score 1, diepte 1 OP) Hartelijk dank voor je bijdrage, maar ik ga gewoon met mijn werkschoenen langs de schoenmaker, en ik vraag op die zolen op maat kan maken.
[mznm8jg] (score 1, diepte 0) Goede werkschoenen zijn sowieso belangrijk. Ik heb Lowa Renegade GTX S3. Afgeleid van een wandelschoen.vlaat inlegzolen alsjeblieft aanmeten, bespaart een hoop klachten.
[mznmeny] (score 1, diepte 0) Bij mijn werk werd ik de bedrijfs fysio naar een orthopeed verwezen. Deze heeft inlegzooltjes aangemeten. Deze moesten ook gecertificeerd worden ivm werkschoenen. Kosten waren volledig voor de werkgever. Toen dit nog niet het gewenste resultaat had werd ik doorverwezen naar een medisch orthopeed. Hier werden helemaal schoenen aangemeten. Deze rekening gaat via het uwv.
[mznpq6i] (score 1, diepte 0) Herkenbaar, ik heb hier ook last van gehad. Maar ben jij ook verplicht om schoenen van de werkgever te dragen?   
Zo ja, dan raad ik je sowieso aan om naar een podotherapeut te gaan. Destijds werd dat bij mij gedeeltelijk vergoed. Duur, maar het is wel erg bevorderend!
[mznq86b] (score 1, diepte 0) Ik heb geen platvoeten maar wel een baan waarbij ik veel moet lopen. Sinds ik schoenen van BSS heb gekocht geen last meer van voeten en knieën.
[mznqq1u] (score 1, diepte 0) Waarom ga je niet gewoon naar de podo ?
[mzo21ef] (score 1, diepte 0) Ik ben destijds naar een orthopedist geweest, zolen laten maken op maat en elk jaar (tegenwoordig tweejaarlijks, dacht ik) nieuwe zolen. Grotendeels terugbetaald door de mutualiteit in België.
[mzo4pit] (score 1, diepte 0) Vraag er ook naar bij je werkgever, aangepaste zolen horen bij je werkschoenen en zijn dus pbm's. Deze hoort de werkgever te verschaffen.  Bij de podoloog loopt dit snel op,  mijn podoloog  rekent 380 euro
[mzpzl9m] (score 1, diepte 0) Ik loop sinds enige tijd op barefoot schoenen, elke keer als ik nu terug ga naar m'n nikes heb ik last van vermoeide voeten. Een snelle zoektocht leert me dat er ook S3 barefoot schoenen zijn, wellicht ook het proberen waard.
[mzr62mv] (score 1, diepte 0) Neem ook even de vraag mee naar je werkgever. Wij hebben bij ons op de zaak namenlijk op maat gemaakte steunzolen bij de pbm's (persoonlijke beschermings middelen) en kunnen ze via de werkgever bestellen omdat we hier gemiddeld 8 uur staan op een dag
[mzr7guu] (score 1, diepte 0) Als tussen oplossing kun je ook langs bever of een hardloop winkel die kunnen vaak een scan van de voeten maken en een bijpassend zooltje of schoen adviseren. Want op maat duurt best lang vaak!
[mzrd1vj] (score 1, diepte 0) Degelijke inlegzolen van de podoloog zijn het beste, kan ik zeggen als iemand met hetzelfde probleem. Tegenwoordig kan ik wel een tijdje zonder verdragen, maar zelfs de nu antieke inlegzolen halen het in zijn geheel weg. 

Ik weet niet of een schoenenmaker echt hetzelfde resultaat kan bieden, heb daar geen ervaring mee,maar dat lijkt me eigenlijk sterk.
[nigzg2f] (score 1, diepte 0) Ik werk nu een paar maanden in de horeca en terwijl ik hardloopschoenen had van €150, had ik aan het einde van de dag nog steeds last.

Uiteindelijk ben ik gaan zoeken naar inlegzolen met wat meer demping zonder meteen naar de podotherapeut te gaan kwam ik uit bij solve inlegzolen. 

Ze passen goed in mijn werkschoenen. Geen wondermiddel ofzo, maar voor mij werkte het beter dan verwacht
[nq01q3i] (score 1, diepte 0) Ik heb zelf platvoeten en liep ook steeds met veel pijn. Wat voor mij echt het verschil maakte waren de *Comfort Plus* steunzolen van de Zoolspecialist. Je kunt ze ook precies op maat knippen voor je schoenen, scheelt weer kosten en tijd bij de podoloog. Ik merkte na een week of anderhalf dat de druk en demping veel beter verdeeld werd. Misschien heb je er nog iets aan.
[on8kq9e] (score 1, diepte 0) Goed dat je naar een podotherapeut gaat, zeker met platvoeten is maatwerk vaak de beste oplossing. Voor in de tussentijd zijn inlegzolen met goede lengtegewelfondersteuning een stuk beter dan standaard inlegzolen. Wij kopen ons werkschoeisel bij All Safety en zij hebben ook accessoires die het comfort verbeteren.

=== THREAD 1q4mcde ===
SUBREDDIT: r/Mortons_neuroma
DATUM: 2026-01-05  SCORE: 3  REACTIES: 32
TITEL: Oofos slippers
POST (source_id=post):
Hi everyone.

Do you think it's worth buying the famous Oofos slippers for staying at home?

I think they could make a difference, as I never walk around the house in the shoes I wear outside, and it's more stressful on the third floor without an elevator, so when you have to take out the trash you have to go up and down.

I was thinking about slippers, not flip-flops.

Thanks everyone

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nxtoe68] (score 5, diepte 0) My experience is that they did not work- they were so soft that it aggravated my neuroma so I have a dedicated pair of indoor Birkenstocks (I know… lol). They accepted my return after maybe 2 days of indoor use though, so I don’t think it would hurt to try!
[nxtsw8h] (score 5, diepte 0) My oofos are very helpful at reducing pain walking around the house.
[nxu33o6] (score 4, diepte 2) The beauty of birks is they’re essentially all the same due to the insole. Wish I got mine sooner
[nxttecp] (score 3, diepte 0) For me they were not. But most places will
let you return them so you can always try
[nxtvf98] (score 3, diepte 0) I bought oofos slides a few months ago and love them.
[nxu1r1w] (score 3, diepte 1) Me too- huge help, I wear them in the house (and avoid barefoot) and my pain has definitely subsided. I bought a women’s 9 for my 8.5 foot and they’re the right size (size up or at least don’t size down).
[nxtwim8] (score 3, diepte 0) Birks only way to go!
[nxu1rev] (score 3, diepte 0) If you havent yet, you should experiment with toe spacing and adding/removing contact with the painful areas. Stuffing a silicone spacer or even a cotton ball between the irritated toes helped me more than any shoes. Met pads, toe spacers, toe socks, even moleskin can be super helpful and cheaper than Oofos
[nxuifpn] (score 3, diepte 0) I bought a pair and they have been worth every single penny. I’ve even replaced my crocs with them. Between them and my hookah with my metatarsal pads my pain is much improved.
[nxtww13] (score 2, diepte 1 OP) Thanks, do you have any models to recommend?
[nxtyyau] (score 2, diepte 2) For around the house, I like the Arizona EVA foam Birks. For out and about, Arizona regular footbed (not the soft version).
[nxu68up] (score 2, diepte 3) I just have the regular arizonas for inside and a separate pair for outside. They have some with a back strap but I like the regular slides
[nz2bll0] (score 2, diepte 4) Between the two, it's just looks. I wear leather Arizonas to the office, but the EVA Arizona is all foam, not just the footbed, so it looks super-casual like a pool slide.

The selling point on both is the contour of the footbed, which seems to naturally splay my metatarsals and keep them from pinching the nerve.

I've avoided the soft footbed because I suspect it would not provide the same support that I've come to appreciate from the original, and I'm not willing to drop $120+ to find out.
[nxtxzub] (score 2, diepte 1 OP) Thank you
[nxtxwnd] (score 2, diepte 1 OP) Hi, do you have any models you can recommend?
[nz1qfiz] (score 1, diepte 3) For someone who's never worn the Birk classic or foam footbeds could you try to give me an idea about what the difference between the two for somebody with MN? :)
[nz2ej25] (score 1, diepte 5) Thanks. Ok, you have 2 pairs so you've been thru this :) If I get the stiffer classic footbed, am I right to think there could be temporary misery for a while (maybe a bit painful) until it molds to my foot especially the front part of the footbed? 

Maybe you remember if your MN liked it right away, or if it actually disliked the flat bed until it molded after some use?
[nz5fyw6] (score 1, diepte 6) Comfortable right away for me. They got comfier as the cork molded to my foot, but at no point did they trigger my MN, even from day one. That's why I have multiple pairs, lol.
[nxtq3j8] (score 1, diepte 0) I wear the flip flops and they really help me. It takes the pressure off especially when my foot is sore from the pain of the neuroma. I also think it's worth a try!
[nxty101] (score 1, diepte 1 OP) Thank you
[nxyorbd] (score 1, diepte 1) Same.
[nxtxy4t] (score 1, diepte 1 OP) Thanks for the comment
[nxuaqyq] (score 1, diepte 2) Andermatt.
[nxud2t6] (score 1, diepte 1) Is there a double extra wide version? I know they run wide, but my feet are super duper x-tra wide.
[nxuionh] (score 1, diepte 2) I don’t know, but the top part is adjustable with Velcro.
[nxu56nn] (score 1, diepte 1 OP) Thanks for the advice
[nxug852] (score 1, diepte 0) Yes, love them.
[nxuh0gk] (score 1, diepte 0) too spongy for me, padded birks for the win
[nxuj3ux] (score 1, diepte 0) It works for me. I combine them with gel based metatarsal pads.
[nxvlueh] (score 1, diepte 0) I have the slippers and love them! I did have to go up a half size from the oofos flip flops, which are also amazing.
[nxvos98] (score 1, diepte 0) Yes they literally cured my mortons neuroma. So worth the $50. I bought a pair for everyone in my family.
[nxwv9jj] (score 1, diepte 0) The Oofos are great and last a long time but the static builds up so much in the winter that I can’t stand it anymore!!! I am going to have to abandon them after two years.
[nxxd2xe] (score 1, diepte 0) I LOVE OOFOS! I can’t wear the slippers that don’t have backs because that style of shoes fall off my feet, though. They had a style that had backs that they’ve discontinued and I bought two pair to have an extra when my first pair wears out.

The downside to them is that I hate having my feet stick to the rubber sole. I found FLATSOCKS and they’re perfect to wear with my OOFOS.
[nxxq73l] (score 1, diepte 0) I bought the slides. To me they’re too spongey. I feel like I’m going to roll my ankle when I wear them.
[nxxwakf] (score 1, diepte 0) I love them!  I have 3 different pairs and one that I wear only in the house.
[nxy10d7] (score 1, diepte 0) I have the oofos clogs and sandals and they are a game changer for me.  My pain instantly goes away when I put them on.
[ny9iid4] (score 1, diepte 0) I’ve been wearing them for years! They are the only thing that really feels good on my feet besides birks. They have a great summer clearance sale if you don’t care about color. I’ll buy a pair then and another pair on Black Friday when they have 20% off. That lasts me a year.
[nyfvpn5] (score 1, diepte 0) I find them very helpful, though the slippers/clogs aren't wide enough for me. I love the flip flops, and often wear them with toe socks in the house. I also recommend the Topo Athletic Revive. Those are my new favorite slippers for cold days. Both are worth the money.
[nym69ll] (score 1, diepte 0) I have the Oofos slippers and I love them for my feet but for some reason they make my back hurt like crazy and it could be because I have compensated for my foot pain for so long it now throws my back out. Been dealing with lft foot neuroma for over 13 years.
[nym6sub] (score 1, diepte 1 OP) Yes, I do the same. I would only need them for short trips around the house and going up and down the stairs, so not much use.
I hope they'll be okay.
[nyqna9w] (score 1, diepte 0) I have 2 pairs of the oofos slippers.  They are the the most comfortable thing I've found to wear.

=== THREAD 14mcxn2 ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2023-06-29  SCORE: 9  REACTIES: 32
TITEL: Good shoes for standing 10 hours? Hoka Clifton's have killed my feet, so those are a no go. They also hurt my knees.
POST (source_id=post):
Warehouse job.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jq260yx] (score 8, diepte 0) Hyper cushioned shoes actually have you sink into the shoe over a long period of time. My sister (podiatrist) sees a lot of people with knee pain because of that sinking and their knees start to collapse in or lack support. The lower drop is a great place to start, then finding something a little firmer without a huge rocker would be ideal. Kinvara 13/14 and ON cloud are my two favourite standing all-day shoes.
[jq1993v] (score 6, diepte 0) New Balance Fresh Foam X Evoz! Super cushioned and comfy
[jq1nndi] (score 5, diepte 0) I got some ASICS Nimbus 25s as work shoes. I'm in an office job though, so I can sit down if I want to.
[jq2empo] (score 5, diepte 1) > My sister (podiatrist) sees a lot of people with knee pain because of that sinking and their knees start to collapse in or lack support

Makes sense.

If i stand for extended hours in my Nimbus 25 - I'll have all sorts of foot/leg issues.

I've found firmer models to be much more comfortable such as Nike Pegasus 39/40,  Nike Infinity React 3 and New Balance 860 v13.
[jq1athg] (score 4, diepte 0) What was it about the Clifton’s? Did the arch bother you? Was it too soft? Too firm?
[jq26bqb] (score 4, diepte 0) Are you STANDING only? Or will you be MOVING also?
[jq1h1nc] (score 3, diepte 0) https://www.solereview.com/best-shoes-for-standing-all-day/
[jq2lpix] (score 3, diepte 2) Absolutely! Ideally something with more of a natural drop (4-6mm’s) as well to not start to tilt the pelvis and then end up with back issues too! So many things to think about.
[jq288tz] (score 3, diepte 0) Brooks ghost
[jq1x1d1] (score 2, diepte 0) Asics nimbus 25
[jq3amzw] (score 2, diepte 1) Altra Escalante Racer fits that criteria. Lower stack height (about 22mm I think) and fairly firm midsole. Also, its wide toe box is great for standing for long hours (those toes wont be crowded for hours on end).
[jql90c6] (score 2, diepte 1 OP) Man! I've had so much knee pain recently too! This makes so much sense!
[jq2pu1x] (score 2, diepte 0) Retail worker here.

Not to be different for the purpose of being different but... I try to use a different pair from the one I used the day before. You can start with two different pairs, and I suggest fitting the shoes in-store to make sure they're comfortable. 

Might not be the answer you were looking for but I hope it helps.
[jq15m0i] (score 1, diepte 0) Ultraboost
[jql8ufx] (score 1, diepte 1 OP) Kills my knees, all around foot pain. Sciatica went crazy.
[jq1fbe2] (score 1, diepte 0) Clifton 9s also hurt my ankle and knee. Weird.
[jq3t4fp] (score 1, diepte 1) How are you finding them? I just ordered a pair, I’ve heard some people experience pain in their forefoot?
[jq3taof] (score 1, diepte 2) Yeah I get the pain in my forefoot, but only running distances over 6km, so I use them for daily zone 2 runs of under 10km and nothing else and they're fine. Ridiculously comfy most of the time. That's why I got a second pair just for work. Never had pain from walking around in them.
[jq3tdo8] (score 1, diepte 3) Fab cheers for the quick response, if they fit/work well I might get another pair for walking too lol
[jq1oc87] (score 1, diepte 0) Nimbus 25
[jq1vpvf] (score 1, diepte 0) Using the Nimbus 25 in the hospital — love it.
[kabqmty] (score 1, diepte 3) What about people with flat feet?
[jq69wir] (score 1, diepte 2) Oh yess this would be a great pick. I always forget to look at the altra lineup.
[jq3bna3] (score 1, diepte 1) That’s interesting. My knees never felt worse when I ran in my Clifton’s which is why I returned them and lean toward firmer, lower stack shoes
[jq4m2gd] (score 1, diepte 1) Interesting...ive been wearing fresh foam more at work and also happen to have knee problems. I have been meaning to get some new shoes though. This has definitely influenced my decision.
[jq2kbxd] (score 1, diepte 0) Asics Nimbus 25 has an amazing forefoot cushion that I think shoemakers focus more on heel cushion. After running 10+ miles these feel like a dream to walk in.

My runner up is New Balance 1080v12. Great lower drop shoe with nice cloud like cushion underneath the entire foot.

I also have a pair of Adidas Ultraboost 22. There’s a lot of substance at the heel, but it’s not pleasant. And there’s hardly any cushion on the forefoot with these, they stiffen it up with an extra layer of rubber(?) and it makes the shoe too rigid. Was disappointed in these.
[jq332m0] (score 1, diepte 0) Get a new job
[jq38eu5] (score 1, diepte 0) My wife finds the Boston 11s perfect for long days on her feet and the Endorphin Shift 2 (not 3)
[jq5yibp] (score 1, diepte 1) Another vote for Endorphin Shift here
[jq4erdh] (score 1, diepte 0) I’ve bought 3 pairs of Clifton 9s, replacing the cushiony Bondi 8 - and I could’ve be happier with them. Just the right amount of support and cushion for my needs - on to the 4th pair!
[jq4kwb3] (score 1, diepte 0) On shoes. cushioned, but stable. They are a favourite for waiters/waitresses in central europe, and you know why once you try them
[jq4p2wl] (score 1, diepte 0) If you’re into hokas, I’d say check the hoka bondi, very well cushioned and plush while also allowing for movement and support
[jq1egs3] (score 0, diepte 0) Racefaster FloatCrest
[jq32ql9] (score 0, diepte 0) You might have flat feet and or weak foot arches. A stability shoe might work better for you.

=== THREAD dmaqho ===
SUBREDDIT: r/Frugal
DATUM: 2019-10-24  SCORE: 116  REACTIES: 32
TITEL: My $10 Payless sandals that I bought 11 years ago and have been with me through all of high school, college, and 25+ countries. They’re still in good shape, but the time has come for more arch support, so giving them a shoutout before I donate them.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f4yywgh] (score 23, diepte 0) I call bullshit. There aren’t even any toe grooves
[f4z095o] (score 17, diepte 0) I'm surprised, the 2 pairs of shoes I've ever bought from Payless throughout my life  (about 10 and 15 years ago) were so shockingly terrible I couldn't understand why anyone would buy from there instead of a better quality used pair for less money at a thrift store. The soles fell apart within weeks and giant empty voids in the heel revealed themselves when the thin first layer or rubber wore away.
[f4z2yy9] (score 15, diepte 3 OP) Well I shopped at Payless when I was 14 and had very little pocket money, that’s when I bought the shoes. They came with me on backpacking trips I took in college, my study abroad semester, and now have been with me as I’m living out of one bag in Southeast Asia as a digital nomad. I have big feet so I don’t buy new shoes too often and these have just always been there for me. 

I hope you’ve enjoyed this brief life story as told through the lens of one pair of shoes on a harmless Reddit post :) have a nice rest of your day and try to be kind to others.
[f4z1gwt] (score 12, diepte 0) I have a pair of Payless shoes that look like this that I also wore for years and through extensive travel (8-10 countries I wanna say). They held up wonderfully for 5 years. I bought another pair and they’ve been going strong. Mine are this style as well, I think they’re rubber or silicone or something because I can get them wet (great for water parks, or rainy weather) and they dry while on my feet. 10/10 would recommend.
[f4yy1rd] (score 7, diepte 0) Nice but they look very uncomfortable. Glad I'm not a lady.
[f4z7pm6] (score 6, diepte 1) You don’t have to wear uncomfortable shoes, even as a lady
[f4z2msf] (score 6, diepte 1 OP) That’s cool that you‘ve good luck with them as well! Never though about the material, but that makes sense. I wore them during La Tomatilla in Spain, wading through 6 inches of tomato muck for hours and they looked the same after hosing them down quickly.
[f4z2ran] (score 6, diepte 0) How often do they actually get worn? Because a pair of shoes that stand up to daily hard use for a year is way more impressive than a pair that get gets worn rarely for many years, and these shoes show no signs of frequent use but still have peeling pleather, so I doubt they've lasted for quality.
[f4z2hgx] (score 5, diepte 1 OP) That sucks, it seems like Payless stocks a lot of different brands, so that may have something to do with it. Now I tend to buy more thrifted and quality brands like you mentioned :)
[f4z2ruo] (score 5, diepte 2) Just wrote the "guys who bought at Payless were suckers" comment above right before reading this comment. continuing my line of thought, maybe Payless just sold very few men's shoes, so they cheaped out on them more than the women's.
[f4z0xze] (score 4, diepte 1) Basically the only shoes I buy at Payless are shoes that I'm planning to wear infrequently. They last a few years if you only wear them once or twice a year lol (although their sandals are generally not too bad).
[f4z35jj] (score 3, diepte 3 OP) Usually women’s clothing is much lower quality, so I can’t feel too bad for you there :) but I think a budget store like this is just hit or miss
[f4z3osn] (score 3, diepte 4) No sympathy sought, eventually learned my lesson and moved on. Glad you enjoyed these and got a lot of life out of them! Payless Shoesource, may they RIP
[f4z3ql2] (score 3, diepte 1 OP) It’s hard to tell since I’ve had them for so many different phases in life. They’re obviously only good for warm weather and I wouldn’t wear them walking around all day. But they’ve held up through jumping on glass, dancing in night clubs for 6 hours, La Tomatilla in Spain, running from the police on cobblestone streets, and have been one of 3 pairs of shoes I’ve owned for the past 9 months as I’ve lived out of a backpack. 

I’ve had more expensive shoes that have survived less than that, so even if they weren’t a daily show I’m still pretty proud that they’ve lasted this long.
[f4z3b7h] (score 3, diepte 1 OP) I’ve had the same big feet since I was 12 😅. My feet grew first and then the rest of my body caught up, I’m 5’10 so I guess I needed big feet as good platforms. Payless was one of the only places I could buy shoes because they carry size 11’s for women
[f4yyvv0] (score 2, diepte 0) That’s fuckin outstanding
[f4z7qla] (score 2, diepte 1) Because you have size 13 feet would be one reason lol
[f4z5oid] (score 2, diepte 2) Don't know where I am going to get my size 11 shoes now that Payless has closed!
[f4z7sai] (score 2, diepte 3) Torrid!
[f4z2iik] (score 1, diepte 2) I figure payless prob made a lot more sense if you were buying women's shoes, a lot more stylish options you could get in on for cheap("fast fashion" biz model for shoes before h&m hit the states). But all the men's shoes were butt ugly and poorly made, so male customers were suckers that got both low fashion and function.
[f502vso] (score 1, diepte 2) A pair of shoes with a story like that deserves a reddit post at the very least. Nice to give them a good send-off.
[f4z2rkz] (score 1, diepte 0) Your shoe size stayed the same throughout High School? I have weird sized feed and Payless always had ones which were comfortable.
[f4z3f9i] (score 1, diepte 0) Who do you think you are, King Tut?
[f4z4hrj] (score 1, diepte 0) I had a cute pair of canvas sneakers from them that I wore almost every day during the summer for about a decade before they started to fall apart. I had good luck with other shoes from them, too, though none wore worn as often as the sneakers.
[f4z759l] (score 1, diepte 1 OP) That’s amazing!
[f4zv716] (score 1, diepte 0) These look like they were very well made!  :) Time for an upgrade!

Good quality sandals are some of my best scores because they last for evvvvver :)  Every time I see a White Mountain or gel sole type flippy they come home with me.
[f502ei8] (score 1, diepte 0) Crazy how some of those Payless shoes turned out to be indestructible! I’m now at an age and place in life where I can buy the well made shoes my cranky feet demand, but it wasn’t always that way. I went through more than my share of Payless shoes. You could never tell which ones were going to be there for you for years. I had a pair of basic bonded-leather platform slides that were my summer standbys for ten years before the insole started to peel. Wish I still had them.
[f4z24gs] (score 0, diepte 1 OP) Maybe it’s the lighting? I typically only wear them for nights out for a couple hours max, so there’s not a lot of wear and tear
[f4z71mk] (score 0, diepte 3) Oh yeah, I would probably never buy guy's shoes there. I also feel like guys can spend more on shoes because most men have significantly fewer pairs than most women. And if you're one of the men that *doesn't*, you're probably pretty into shoes and not buying them at Payless anyway lol
[f4yzz6n] (score -1, diepte 0) 10 $1 Walmart sandals will last me 10 years
[f4z2ajb] (score -9, diepte 2) You took footwear that you only wear for nights out, a few hours at a time, to 25+ countries, and you shop at Payless...
[f4zyraw] (score -9, diepte 4) Compulsive liar

=== THREAD mxbw7p ===
SUBREDDIT: r/medicine
DATUM: 2021-04-24  SCORE: 204  REACTIES: 32
TITEL: My patient had green feet...
POST (source_id=post):
With claws.  And a fuzzy tail.

This is why I love Peds.

-PGY-16

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gvpax7m] (score 127, diepte 1) The old joke of 

Doctor: You tested positive for opiates 

Patient: It was probably a bagel...

Doctor: And THC, cocaine, and you’re pregnant. 

Patient: It was an everything bagel.
[gvobcve] (score 123, diepte 0) My patient had pink hair.

And dark glasses.

And a drug screen like a glee club member - positive for everything.
[gvnlcwt] (score 82, diepte 0) My first thought was ulcers/pus from really bad PAD.
[gvpy6c4] (score 68, diepte 1) My patients think I have green feet, claws and a fuzzy tail.

This is why I love Olanzapine.

-ED PGY2
[gvphyeq] (score 63, diepte 1) Less adorable though?
[gvp4ffw] (score 63, diepte 0) My patient had green feet, claws, a fuzzy tail, and a psych consult. Not so different!
[gvnlgkw] (score 33, diepte 1) I was thinking of gangrene for a second
[gvpenxh] (score 28, diepte 1) My dream children’s hospital has one of those rotating drawers to drop off the child anonymously like some medieval monasteries and convents. Drop the kid, get one of those light up pagers like 90s restaurants and don’t come back till it goes off.
[gvn8itn] (score 25, diepte 0) *reads title*

"sorry what now?"

*reads the text body*

"oH, OoOOHhHH"
[gvny0ar] (score 23, diepte 1) Could be a really nasty *Pseudomonas* infection.
[gvog9rj] (score 21, diepte 1) On a Wednesday, at 11am.
[gvnuuwn] (score 18, diepte 1) I figured they mowed the lawn barefoot and couldn't figure out why they were green
[gvozkrg] (score 15, diepte 1) Parental Medicine.

Child medicine by proxy
[gvpvpqr] (score 15, diepte 2) Lol, but seriously, the amount of 1:1 nursing care the kids get from parents has to be pretty damn valuable. I can't imagine how nurses coped when they had a whole ward full of sick frightened kids, or worse, a ward full of healthy kids spending two weeks in hospital after an appendectomy.
[gvoptw6] (score 12, diepte 0) In peds you’re dealing with parents more than the kids.  Make it a lot tougher
[gvpebgs] (score 11, diepte 2) Lol
[gvq6mia] (score 10, diepte 2) I mean, he didn't say the child *didn't* have horrendous gangrene
[gvpyte9] (score 8, diepte 0) My patient had diabetes
[gvpdpmm] (score 7, diepte 2) That’d be my bet over gangrene. Moist eschar is usually still black and by and large the greenest slough I’ve seen (and had to smell too) was typically related to pseudomonas activity.
[gvrr3yr] (score 7, diepte 3) One of my parents spent several weeks in the hospital at age 4 with zero contact with their parents. Weren’t told that they were being dropped off or why, or that they wouldn’t see their parents for a few weeks. Lifelong trauma that was eventually taken out on me. (I’m not exaggerating.)
[gvoplyp] (score 6, diepte 0) This was a lovely head fake :)
[gvq4vw6] (score 5, diepte 1) Or psych!
[gvqg5jl] (score 5, diepte 3) Way to kill my fantasy!
[gvrv2l4] (score 5, diepte 4) No, I can imagine how traumatic that would be. It's bad enough to be an inpatient as an adult.
[gvpel50] (score 4, diepte 2) I’m gonna steal that saying. Here’s an award
[gvpf0bp] (score 4, diepte 3) Enjoy !   I just made it up, so you can easily pass it off as yours and unique 👊
[gvt3634] (score 3, diepte 1) had a confused patient with several necrotic fingers...was just waiting for the moment we would turn him and they would finally snap off -_-
[gvq1y30] (score 2, diepte 4) 👊
[gvp96qk] (score 2, diepte 0) ( ͡° ͜ʖ ͡°)
[gvt2rf7] (score 2, diepte 1) I laughed harder than I should have at this.
[gvrmcrp] (score 2, diepte 0) I mean I've had a pregnant patient show up wearing those monster slippers with the claws. Hers were purple though.
[gvw3f8x] (score 2, diepte 0) Man, I started thinking up differentials too...this is why I want to do peds! Every day is interesting

=== THREAD 1obxpub ===
SUBREDDIT: r/pharmacy
DATUM: 2025-10-20  SCORE: 13  REACTIES: 32
TITEL: Best shoes for work
POST (source_id=post):
I’m 23F, 5’3 and 110 pounds. I have tried Brooks Glycerin, Brooks Ghost3, and On Clouds 6. I have high arches and usually prefer a wide toe box. I work in healthcare so I’m on my feet for at least 10 hours a day on a hard floor and stay standing in the same spot and move side to side a lot. My back and knees kill me at the end of the day and I’m starting to think it’s my shoes. Brooks have not worked for as they do not support my high arches and my heels end up hurting after an hour or two. My feet are fine in on clouds and they support my feet just fine, but my back is super stiff and my knees ache. Anyone with a similar build and work lifestyle, what shoes seem to work best for you? Preferably not anything super expensive as I have already spent a decent bit trying different shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nkixi4s] (score 23, diepte 0) HOKA or Brooks have been my go to since graduation (sigh… 20 years ago now). Worth the money. 

Don’t skimp on the things that separate you from the ground: shoes, mattresses, office chairs. Your body will thank you.
[nkiu4fz] (score 14, diepte 0) I am not a similar build but I love my Hokas
[nkj9rnl] (score 13, diepte 0) Good orthotic inserts and compression socks.  I have hokas but shoes alone don’t get the job find.
[nkjg8qj] (score 6, diepte 0) Adidas Ultraboost
[nkj5p8y] (score 5, diepte 0) Insoles (Superfeet) were very helpful. I have flat feet though, so the one I use would be opposite of what you’d need. Take a look at their website. Also recommend going to a local running shop to get properly fitted (my local running shop fits people for sneakers for walking and work, not just running).
[nkjajgn] (score 5, diepte 0) Birkenstocks worked for me…hard sole and solid arch

I first started wearing them at a couple hours a day increasing the wear time slowly to full/all day for 2 weeks.  After that, my feet and legs were never sore again
[nkiygbk] (score 4, diepte 0) Hokas or if your pharmacy is OK with it, crocs.
[nkjr97g] (score 4, diepte 0) Ive tried them all, nothing beats new balances
[nkpznh1] (score 3, diepte 1) Was about to say!  Spend the money on shoes, a good mattress, and a good office chair rated for over eight hours of sitting, will save your back!
[nkjhi9t] (score 3, diepte 1) Spend the $ for a CUSTOM fitted orthotic. It will support a high arch if measured correctly. It’s definitely worth it to get one that will last several years. You can put them in any shoe- remember, shoes wear out & lose their support.
[nkj5rev] (score 2, diepte 0) I work with mostly women, and I see hoka's or on clouds.
[nkjbuuh] (score 2, diepte 0) You can find the right Hoka shoes or similar, but you should also get a good thick mat even if you have to pay for it yourself. Also stretch often
[nkjohw5] (score 2, diepte 0) I love my new balance 1080s. They’re like little trampolines. Compression sucks are also a must. My favorites always come from nursemates.
[nkmf9n3] (score 2, diepte 0) I'm a nurse, my go to's are New Balance, Asics and Hoka
[nkj2bmz] (score 1, diepte 0) i love APL techloom - pricey but worth it 100%
[nkjchb7] (score 1, diepte 1) This. OP I have extremely high arches and a wide toe box as well. I would get plantar fasciitis often after days of standing. 

It’s not the shoes you need - it’s the shoes and the inserts. My go to is Brooks with the green Superfeet, but a store will help make sure you get the best combo for you.
[nkj7ayc] (score 1, diepte 0) I would try switching insoles in one of the brooks before buying a different brand. My sister, who is also a pharmacist, swears by Vionics. They make different styles.
[nklo9eq] (score 1, diepte 1) Yup this - I got custom inserts and I don’t complain about pain as much anymore. Also wear compression socks + Danskos (they’re not cute tho lol)
[nkjbwmj] (score 1, diepte 0) So it’s really important to make sure that the shoes that you are getting are no – rise. This means that the toolbox is at the same height as the heel, unlike many athletic shoes where there is more cushioning under the heel.

When your heel is higher, it pitches your way forward onto the ball of your foot when you were standing, which can lead to knee pain and back fatigue. Honestly, for a starter set of shoes if they don’t have a problem with it, I would go with crocs. They tend to have a really good arch support, are made of a thick cushioning material, and don’t have a rise. If you spend the extra dollars you can get styles that don’t have all the holes in the front.
[nkjdmnn] (score 1, diepte 0) Nike zoom vomero 5. Trust me. Buy men’s style in your size.
[nkk08ta] (score 1, diepte 1) Yes!
[nkjnf8d] (score 1, diepte 0) Get some NICE compression socks. Like yellow, comrad, etc
[nkjp6sy] (score 1, diepte 0) Put on your socks and go to the Dr Scholls foot insole machine at the foot care section if there is one at your location (Walmart has one) and it'll take your foot measurements and give you recommended insoles. Take a pic of the results & try out their custom insoles. I love it & yes it makes wearing your work shoes a lot more comfy & less fatigued. Best!
[nkjsznt] (score 1, diepte 0) Hokas and New Balance 990s.
[nkk18nn] (score 1, diepte 0) I may be the only person with this opinion, but I have worn Yeezy 380s to work for the last 3 years and have no complaints. Work in retail and stand 10 hours a day.
[nkket46] (score 1, diepte 0) Chiropractors usually carry good insoles for ~$75/pair. Good for flat or arched feet. Compression stockings (ankle to below knee) on Amazon for ~$20 for 2 pair.
[nkkuar6] (score 1, diepte 0) Altra is my favorite for wide toe box, Whiten is a nice cheap option although I’ve had less long shifts in my new pair
[nkmzbs6] (score 1, diepte 0) brooks adrenaline or UA hover with green superfeet insoles
[nkoysmq] (score 1, diepte 0) Align Shoes have great arch support! I wear the Torri.
[nkpgw3g] (score 1, diepte 0) If you are able to fit in youth sizes, highly recommend https://tsukihoshi.com
My daughter got a pair and I had to follow. Light as air, plenty of support. Reasonably priced, and washable.
[nkpnz0z] (score 1, diepte 0) I swear by ASICS, especially the gel-nimbus. Brooks are way too hard, hoka are good, but in my opinion over priced and don’t last very long.
[nkpzfp5] (score 1, diepte 0) Love Hoka and Brooks. I would recommend going to a locally owning running shoe store and having them fit you.
[nkqxs2q] (score 1, diepte 0) My mom (a nurse) always tells me I need to go to a running shoe store that will fit me for shoes based on my feet and walk so I don’t lose my spine after my 12hr rx shifts. But I love my oofos. They do clog and sneaker styles for the closed toe aspect, but I also have the slides for after work around the house and they help a ton.
[nkrw4f7] (score 1, diepte 0) Magnesium supplements will help you more.
[nkrzkf6] (score 1, diepte 0) If it’s your back and knees that hurt, you should consider seeing PT
[nkt95bd] (score 1, diepte 0) Echoing HOKA from the other comments, but also consider EasySpirit - I got a pair from them and they're arguably even more comfy than my HOKAs.
[nkvzwxc] (score 1, diepte 0) I’ve switched to a minimalist shoe. Started with an hour a day and increased gradually up to full 12 hour shift. Play a lot of basketball and run and have been dealing with Achilles issues for my entire 13 years since starting to stand in a pharmacy and other random foot injuries from sports. Thought it might increase my foot strength to wear a minimalist shoe at work. Achilles feel great now and legs and feet feel better than they have in any other shoe. Worth a shot for anyone struggling to find a shoe that works I’d say. And it makes sense that you remove all that cushion and padding and you have better blood flow to feet and they become stronger.
[nkw6g1e] (score 1, diepte 0) Look for natural toe box shoes (such as hobobear) and try those.  Use inserts if needed.  I have the same foot shape you describe, and what I have discovered is that making sure the front of my foot remains comfortable makes all the difference.  Any shoe designed for running etc is too restrictive and also hits my arch entirely wrong
[nkwq11u] (score 1, diepte 0) Asics nimbus or Saucony triumph
[nlii9zg] (score 1, diepte 0) The correct answer is to be seen and evaluated by a physical therapist. If you are not open to that, try a hard sole shoe like Birkenstock Bostons or London’s. The pain you are experiencing could be related to the instability from soft sole shoes, or it could be something else. A PT can assess and provide the appropriate footwear (and exercise) recommendations that Reddit cannot.

=== THREAD 1i0sn03 ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-01-14  SCORE: 33  REACTIES: 32
TITEL: Get them shoes 
POST (source_id=post):
These high tops are pretty nice.  I didn't wanna run low tops this time around. I had some pumas before.  But these are pretty good in the concrete jungle we call Amazon.  I have some Dr Sholes insoles for a bit more comfort.  I had an eyelet put in because it really felt like they missed that.  ( new eyelet in the green part)  Airwalks looking like AJ1s.  Hahaha.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m70flfh] (score 5, diepte 0) Ill stick with my CAT footwear.
[m70gkg9] (score 5, diepte 0) Gotta wait til june here 😭 got my insoles tho so the reeboks will stay good lol
[m70ko8t] (score 5, diepte 0) Idk how it happened but I got two shoes credits
[m70zgrd] (score 3, diepte 2) June 1st is the reset for my FC and many others
[m71kg7d] (score 3, diepte 4) Did you not read the words that I typed? 

I have worked for Amazon coming on 5 years. This is not my first rodeo. 

This is how it works in my FC, and many others. June 1st is the date. No amount of harassment or bitching is going to change that fact for the people that have a June 1st renewal date.
[m70io2r] (score 3, diepte 0) ![gif](giphy|kMivT1IwY3T8c)
[m70proj] (score 3, diepte 0) Nah, they look heavy lol
[m70vyti] (score 2, diepte 2) Some buildings have to wait until June
[m72uuzr] (score 2, diepte 5) There's a subsidy where zappos will renew it if your current shoes are toast. IIRC you also need manager approval too.
[m726eov] (score 2, diepte 2) I’ve got the high top reeboks and I love them. Walk nearly 13 miles in 8 hour shifts and still comfortable. I’ve got insoles in them to prolong life.
[m70i7oh] (score 2, diepte 0) Pretty!= Comfortable
[m70n6ao] (score 2, diepte 0) I paired a little extra for the Harley Davidson’s
[m70scv9] (score 2, diepte 0) Nice shoes... what size r u?
[m70f2wd] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[m70wy0n] (score 1, diepte 3) oh ok thank you 😊!
[m718slr] (score 1, diepte 3) nice mine january
[m71g6gf] (score 1, diepte 3) Just call Zappos at work and ask for the subsidy
[m7158kl] (score 1, diepte 1 OP) I was looking at the high top Reebok's as well.  I see a.few people walking around work with them.
[m72rhmf] (score 1, diepte 2) Them BB 4500 ones are what i have, super comfy
[m714oyu] (score 1, diepte 1 OP) The ankle support and insoles do make these pretty comfortable.  Way better then my old Puma's
[m71kpfc] (score 1, diepte 2) the flat pumas ?
[m71smbj] (score 1, diepte 3 OP) https://preview.redd.it/gtg949re2wce1.jpeg?width=4032&format=pjpg&auto=webp&s=f677d68904973ede1a4c70c284d52c9e5a1964ce
[m76s89r] (score 1, diepte 1) I started before peak and got my first pair. I just got another pair at the start of the year.
[m714ut1] (score 1, diepte 1 OP) 9.5 normally but these fit good at 9
[m71cn0c] (score 1, diepte 2) Shhhiiiii I'm a 9 too lemme try em on
[m71em3l] (score 1, diepte 3 OP) See you in the lobby tomorrow morning 🤘😎🤘
[m71fdsp] (score 1, diepte 4) Ight bring an extra pair for you
[m75cn9t] (score 1, diepte 0) Can't work the show website. Been wearing the same steel toes since three jobs ago.
[m76kwoy] (score 1, diepte 0) Those are sweet! Can you tell me the brand and the model?
[m78c2aa] (score 1, diepte 1 OP) https://preview.redd.it/or8qxl5lk3de1.jpeg?width=4032&format=pjpg&auto=webp&s=f066f8bf825552c36cb6bdb31fc8d1638dba2821

You can see in this picture the missing eyelet towards the top in the green stripe area.  Without it that area bulged out.  With it it stays tight.
[m7ef088] (score 1, diepte 2) Cool - thanks!
[m79g3g7] (score 1, diepte 0) The airwalk high tops killed my Achilles tendons. Wore them for 2 months before I had to give up on them. Never had that happen with any shoes before.
[m7ax3io] (score 1, diepte 1 OP) What did you end up getting after the Airwalk?
[m7b5omg] (score 1, diepte 2) Currently timberland low Berkeley Oxford,they’re fine but not as much support as I usually like. I’ll probably go back to keen mids next time.
[m70qaad] (score 0, diepte 1) why do you have to wait until June? is that when you ordered your shoes last year, too?

=== THREAD egbacp ===
SUBREDDIT: r/running
DATUM: 2019-12-27  SCORE: 6  REACTIES: 32
TITEL: I might have made an expensive mistake and got the wrong kind of running shoes. Should I stick to it or bite the bullet and get a new pair?
POST (source_id=post):
A bit about me: I'm 23, 5'4, 75kgs and have a lower foot arch. I used to run a lot back in college but quit for 2 years because life's troubles got in the way. I'm currently trying to love running again since I am in a position to make time for it now. I'm hoping to get into long-distance running in the future. Currently on week 5 of the C25k program.

I've purchased the Asics Gel Kayano 26 with its promise to provide a lot of cushioning and support. I thought since my foot arch is pretty low I could use the offerings that the kayanos provide. Currently a month and a half of owning this pair..

The fit of the shoe is comfortable and I have no problems wearing it all day. However, when it comes to running I notice that my shins would have a dull burning/aching pain and the bottom of my mid and forefoot would get tight. I also noticed that the cushioning of the shoe isn't really there, and it feels a little hard when I put my foot in the ground. Although the ache would go away the next day, I am afraid it would turn into something more serious soon especially when I begin to run longer...

I never had this issue before with my previous shoe (rebook pump shoes) and I was even more overweight before.

I'm starting to feel a little embarrassed about spending a lot on a pair of shoes that may not be the right fit. But at the same time maybe there are some factors (me being overweight or just getting used to a harder feeling shoe) which contributes to the pain.

So yea... I need a runners opinion on whether I should continue training in this pair, or just bite the bullet and get something that provides more cushioning (looking at Skechers GoRun Ride 8 right now).. any help is appreciated. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fc5dwki] (score 33, diepte 0) If a pair of shoes caused me pain every time I ran in them, I'd stop running in them immediately. What's more embarrassing; spending good money on a pair of shoes and then using them for everyday wear instead of running (so still getting plenty of good use out of them), or refusing to accept that you made a perfectly understandable purchasing error and injuring yourself as a result?
[fc5h70a] (score 11, diepte 0) Stability shoes can lead to shin splints because of the firm arch. 
Thats what happens when you try to correct your body’s natural movement... you hurt something. This is why I’m not a fan of buying shoes to change your dynamics. If it ain’t broke, don’t fix it. Especially for new runners. As you increase mileage and get better at running your stride economy/effeciency improves and your body learns how to develop better form naturally. You rarely need to change your form to prevent future injury because stride differences rarely cause injury. 

Usually people have problems with form due to lack of core strength, glute activation, and poor quad activation. These are the underlying issues that need correcting and changing footwear doesn’t help these it just forces you to run odd ontop of the issues listed so it becomes a magnifier for injury. 

Born to run is a good book about this. 

What I would do is either retire the shoes to a walking/daily use pair or get a neutral shoe like the Asics Nimbus and alternate them and just use the Keyanos for shorter runs. 

I use a stability shoe for my speed training and a minor stability shoe for middistance runs. I try to do my other runs in a neutral shoe. I’m currently in ultra training and I’m finding the more miles I run (I’m over 50mpw now) the more my body is hating stability shoes and I’m actually moving towards minimalist shoes. 
This is my first ultra training program at this mileage. I do believe as you improve your running your body does better at managing your stride and certain shoes just become a hinderance. 

I too got shin splints with the Keyanos when I was new too running. It was a tough lesson. You are paying attention to the warning signs better than I did.
[fc5gy83] (score 7, diepte 0) Shoes don't need to be that expensive. Paying full retail on shoes (and most anything really) is for suckers. At the very least poking around and being patient can get you stuff 30% off and if you pay close attention and look out for previous models you can save more than 60%. Especially after a new version of a shoe is released as many retailers will be left with a large stock of "outdated" shoes.

If you're serious about running you will be buying a ton of shoes, so try not to sweat the mistakes too hard. And don't pay full price.
[fc64y0c] (score 6, diepte 1 OP) Yeah, looking at all the replies here I've mostly decided on using the current pair as an everyday shoe and I'll get a new pair instead. Lucky for me there's a sale happening until end of Jan so fingers crossed on getting a good deal.
[fc5eaq3] (score 6, diepte 0) If you aren’t comfortable get a new pair. That simple. Don’t kill yourself for no reason.
[fc64bk5] (score 4, diepte 1 OP) Thank you for the information! I wish I can get a new pair of the previous shoe I had but it got discontinued. Since I have no plans on getting into speed work yet I will be looking for cushioned shoes more so that it's easier on my body. Always thought I needed stability shoes but turns out a neutral/cushioned one is all I really need.
[fc5dse0] (score 3, diepte 0) I had the same problem and got an extra pair of gel heel inserts that go under the sole. Worked like a charm.
[fc5h8wj] (score 3, diepte 0) Different shoes fit different people better. I've tried Hoka, Brooks, Nike and ASICS. Eventually settled on New Balance which fit me well both trail and road variants.  Couldn't tell until I'd run a few miles on each so had to buy a pair of each. Some like the Nike and Brooks I wore out (but they seemed to have poor life for me) but I couldn't live with the Hoka or ASICS. 

Keep trying until you find a good fit. If they hurt or are uncomfortable they are not the right shoe for you.
[fc5joyo] (score 3, diepte 0) Training for a 50 miler I bought some replacement shoes. 
Hurt Everytime I ran, bruised ankles etc. Got another pair and I enjoyed tranning and gave me that much more confidence
[fc64peh] (score 2, diepte 1 OP) Yeah, such a shame because I always thought ASICS were the best brand. I guess it's time to get back on my research for a shoe that fits.
[fc66tj0] (score 2, diepte 2) Other people love them. The person I gave them to loves them. They just do not work for me!
[fc5flhr] (score 2, diepte 0) Sounds like an Asics to me. Can you return them? If not, then all I can say is that they'll probably make a great casual/walking shoe. Do your body a favor and look for something else. I personally didn't like the GRR8 but maybe you will.
[fc5yiik] (score 2, diepte 0) It is not worth risking your health like that. I once bought a couple of running shoes which turned out to be too tight over the forefoot and I stopped using them after few runs because the lost money is just not worth to risk and the pain.
[fc5zm7r] (score 2, diepte 0) Resell them if you can! The right shoes make a HUGE difference and if they're hurting you they're just going to make running a miserable experience.
[fc634kd] (score 2, diepte 1 OP) Yeah I am thinking of re-selling them as one of my options too. Either that or just wear them as a casual day out/gym/work event on the field shoe
[fc60xzs] (score 2, diepte 0) Where did you buy them from?  You might still be able to return them.
[fc6324e] (score 2, diepte 1 OP) I got them from a GoSport store but unfortunately I can't return them anymore. It was also stupid on my part to discard the receipt and box. Guess I was excited back then lol
[fc64z8h] (score 1, diepte 1 OP) Interesting.. do you have a link for me to check it out?
[fc8ftpx] (score 1, diepte 2) I just went to Walmart and picked them up. The brand might have been Dr. Scholl's.
[fc5e3f9] (score 1, diepte 0) I tried ASICS. Gave them away after about four runs. Tried a different ASICS. Nope. Just not the shoe for me.
[fc64mk4] (score 1, diepte 1 OP) Unfortunately I can't anymore plus I discarded the receipt which was stupid of me. I will use it for work since I'm on the field all the time. At least they're comfortable.
[fc65nuh] (score 1, diepte 2) I hear you and I've been in that situation before. If it helps.... the best running shoes I've bought have always been at outlet stores. I got the Nike Zoom Fly FKs for $80, Adidas Boston 7s for $65 (last year), and just got the Reebok Harmony Road 3s for $32!! (excellent daily trainer)
[fc64j1w] (score 1, diepte 1 OP) Yeah big lessons learned on that one. Luckily where I'm at there's a big sale happening until end of January so at least I won't be paying a lot for a new pair. Thanks!
[fc5h2vo] (score 1, diepte 0) Go to a specialty running store and ask them what type of shoe you should have.  They will
Watch how you walk/run and let you know whether you need more support and where.  Let them pick a few for you to try on.  Then ask their opinion on the ASICS you have.  If the ASICS has the type of support you need, then keep them.  Otherwise get new shoes.

For what it’s worth, it took me about a week to get used to new shoes that had the support where I needed it.  Any longer than that, and I’d be worried about doing damage and/or injuring yourself.
[fc64g3e] (score 1, diepte 1 OP) I really wanted to take this advice, but where I'm from we don't have those type of running stores where they analyze your gait and recommend a pair.. Most of the sales person here will take you to a fashion shoe and recommend it for running. :/
[fc63kav] (score 1, diepte 1 OP) Yeah, I'm gonna save up for a proper one this time and be more mindful on the return policy in case the shoe ain't right for me. Lesson learned!
[fc69nkt] (score 1, diepte 2) I get through 3-4 pairs of road shoes/year, it took me just over a year to find the right shoes. I usually buy two or three pairs of the same shoe when I get the best deal (usually 50-60% of list price).
[fc638u4] (score 1, diepte 1 OP) That's awful but good decision on not continuing to run with them. Which pair are you on right now?
[fc6k2px] (score 1, diepte 2) I think I use a pair of Saucony ISO something, but I gave high arches and pretty wide feet.
[fc60l45] (score 0, diepte 1) Any suggestions on websites to look for deals?
[fc66ei3] (score 0, diepte 2) Running warehouse.
[fc6elvz] (score 0, diepte 2) slickdeals.net frequently has good deals on proper running shoes. I use it to find deals on sites like jackrabbit.com that will often discount older models but not display the discount until you put the item in your basket.

