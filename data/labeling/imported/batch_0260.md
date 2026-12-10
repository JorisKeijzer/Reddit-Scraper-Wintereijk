# Label-batch batch_0260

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
Schrijf het resultaat naar `batch_0260.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: wx0bad).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD wx0bad ===
SUBREDDIT: r/securityguards
DATUM: 2022-08-25  SCORE: 19  REACTIES: 44
TITEL: Holy crap, my feet
POST (source_id=post):
Working as LPO, 8 hours of walking around on concrete....  OMG I am in agony. My heels, and Achilles are on fire! Can anyone recommend really good shoes with awesome cushioning, PLEASE???

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iloc8pg] (score 20, diepte 0) First you need to change how you walk, shift pressure and change your rhythm regularly. Good boots ( if they allow trainers that's an option)but you need to break them in and wear good socks ( thick wool are a good bet). The last is stretch your calf muscles regularly. Your clocking up alot of miles a day (16 to 24 ) and need to think of it that way.
[iloexcz] (score 11, diepte 0) Use your benefits and invest in orthotics.
[ilokduz] (score 10, diepte 1) This, a mosey is perfect speed to walk during your shifts. It's just slightly slower then your normal walking gait.
[iloqaqv] (score 6, diepte 0) Invest in good tactical boots. Magnum are ok but generally don’t last me long. 5.11 boots are really good and long lasting. Under Armor also makes good, light, comfortable boots. Boots will help your calves by providing ankle support. I’m currently wearing Tactical Research by Belleville. If you want to spend some $$ look at Danner boots. I work security at a gold mine so all of my boots have steel toes or safety toes. Another good thing to do (advice from this old school Infantry grunt) get two pair of boots and alternate them every day so they can dry out between wearings and use foot powder every day.
[ilozze7] (score 5, diepte 1) I second this. A couple of customer made inserts that you can change from shoe to shoe - makes a hell of a difference.
[ilofhmc] (score 5, diepte 0) I personally use Superfeet Trailblazer insoles and they worked great for me. My problem is more my arches though. Superfeet makes a ton of products so I'd probably look at them and see which is more targeted towards your needs.
[ilpwmpw] (score 3, diepte 2) Having flat feet, it that the only way I could work standing for extended periods.
[ilolojt] (score 3, diepte 0) I think you should do a bit of all of these suggestions posted in this thread. But to add to the great ideas here, First Tactical boots are light, they are like walking on air  almost, and your feet really don't get hot. But also get good insoles. Dr. Scholes, or something sold for boots. If you go to an outdoors store, tractor supply, bass pro shops,etc, they should have insoles for people who work on their feet hours and hours.

Also, soak after work or massage your feet before you put your socks and shoes off and on every day.
[ilou0wp] (score 3, diepte 0) I’ve had great luck with Bates boots and the lightweight 5.11’s. Magnum and Tactical Research were also pretty good but they didn’t last very long when I was patrolling 8-13mi/day. 

I found that switching from a standard boot to a more lightweight design helped dramatically and the absolute biggest game changer was adding SofSole Airr orthotic inserts.

Edit: Also, if you’ve never had it done DEFINITELY go to a proper shoe store and get measured. I spent years thinking I was a basic size 10, but a shoe store lady told me I needed a 10w and it pretty much changed my life.
[iloxkgm] (score 3, diepte 0) Most of my assignments are foot patrols, outdoors on varied terrain, in all weather. I spent 3 years on an undeveloped site on the East side of town. I walked on average 9 miles a day. Again, over varying terrain in all kinds of weather. After that I worked as a roving guard for 2 years still walking up to 9 to 10 miles a day mostly outdoors. Some of it up in the mountains.

I tried a bunch of different boots until I tried Belleville 700 series "duty boots". They are made in America and they are very similar in quality to what Danner's and the Cochran Matterhorns were in the early 90s.

They are without question the most comfortable boots I own. They're Gortex lined and I've never had a leak. The very first time I wore them I remember that I could feel the give in the midsole while I was walking my rounds. I resoled the first pair I owned 3 times before I replaced them.

I wore them in all kinds of weather. Rain, snow, mud and as I mentioned earlier they kept my feet dry and warm.
[ilpbvxq] (score 3, diepte 0) The old saying is, take care of your feet and they will take care of you. When your feet hurt, your whole body hurts. Don't spend hundreds of dollars on your pants and shirts to go out dancing. I'd spend $100s on good Footwear to include shoes and socks and you'll feel like a million dollars.
[ilpkbgg] (score 3, diepte 0) It's entirely about finding shoes that fit you, since shoes that fit me won't do you any good except by sheer chance that our feet are the same size and shape.

Not all brands fit all shape feet.


Many people have very underdeveloped feet and ankles, and unfortunately your pain will continue until you strengthen them or get expensive and clumsy custom orthodics to compensate.

Barefoot running is the fastest way to deveop your feet and ankles.  You're not supposed to need cushioning.


Get yourself into a shoe store and get a proper fitting.  Ideally you want a store that only sells a few brands, not a department store.
[ilslvsr] (score 2, diepte 3) I feel your pain. Also having flat feet, for years it felt like hot wires were running from the sole of my foot to my lower achilles. It got worse with my security duties and only ended when I took the time to see a podiatrist and he corrected a few things - like the way i pushed off with my toes when I walk. He also made me my first Orthotic and showed me how to do Low-Dye taping of my feet. Pain went away in a few days.
[iloi9zp] (score 2, diepte 0) I like my RedWings. Gonna try to get a pair of the Exo Lites for Christmas. Otherwise, Red Wing has been good to me so far.
[ilokok0] (score 2, diepte 0) Under armour
[iloltn3] (score 2, diepte 0) Everyones feet are different so your experience may be different from mine but Under Armor Steller Tac and 5.11 Speed 3.0 have been the go to for me. I do 12hr shifts 7 days a week 8 of those 12hrs is spent walking or standing and I have had no issues when it comes to comfort. From what I've heard as well stay the fuck away from S.W.A.T. boots. Company I used to work for issued those and 9/10 guards complained about sore feet.
[iloopzi] (score 2, diepte 0) Merrill makes a black tac boot that feels just like a tennis shoe. Pricy but worth it
[ilov0xn] (score 2, diepte 0) Under Armour boots. Also ice bucket soaks.
[iloyf7g] (score 2, diepte 0) Good insoles area must. I like Sorbothane. Especially the models with the extra cushioning for the heel and the balls of the feet.

And this part is going to suck a bit, but you need to invest in shoes. As in a few pairs a year. the midsoles (the cushiony part of shoes) of most are made from EVA, the soft spongy stuff you find in most athletic shoes like running shoes and day hikers. It's soft, it's cushion, but it compresses and looses that cushion in 300 to 600 miles. A little longer when you're mostly just standing, but walking still wears them out. You can have a pair of shoes look almost new, but should be tossed because the midsole is compressed and no longer giving any cushion. You can only make it up so far with a good insole.
[ilshdbb] (score 2, diepte 0) Also find good molded insoles, and I actually recommend the back defender suspension system which is a concealed suspender that pulls some of the weight directly off your waist and spreads it out over your shoulders which will alleviate hip pain that can develop
[iltpssj] (score 2, diepte 0) For me, its not about the boots. I buy good insoles and replace them every 1 to 3 months.
[ilua35c] (score 2, diepte 0) Tried like 3 pairs of shoes with and without gel inserts. Landed on Gall's Oxford Toe, no inserts. Made my life a lot better. https://www.galls.com/grabbers-plain-toe-oxford-?PMSRCH=ocford%20toe
[ilohm8u] (score 1, diepte 0) Keen boots
[iloncyu] (score 1, diepte 0) Magnum. I live in them. One pair for work and one pair for everything else.
[ilopjiv] (score 1, diepte 0) Here ya go 


https://a.co/d/6UWqRUK
[ilouybw] (score 1, diepte 0) One of the reason's why I don't miss LP is the constant floor walking looking for cases. Nike sells some good trainers that are comfortable.
[iloz5pu] (score 1, diepte 0) try some moccasins, there's a reason Indians have been wearing them for decades
[ilp100c] (score 1, diepte 0) Wool socks, shoes with memory foam and arch support- get two pairs and wear them alternating days
[ilphmqf] (score 1, diepte 0) Good boots are your friend, and add some DrScholls inserts anyway.
[ilvx01x] (score 1, diepte 1 OP) Yeah, but we're not designed to be standing for 8 hours on concrete.
[ilw4h9x] (score 1, diepte 2) And yet if you're in agony and your achilles tendon feels like it's on fire, that indicates there's something addition contributing.   Many people spend all shift on their feet without describing it as agony.  So in my experience that means either your footwear doesn't fit, your feet and ankles are underdeveloped, you have significant gait issues which may be connected to ankle or hip or back problems, or you have undiagnosed medical issues.
[im2hpyh] (score 1, diepte 3 OP) In 2015 I had my left ACL rebuilt, and that changed my gait. I've worn heavy duty Danners on the Railroad, but I've never been on my feet on concrete for 8 hours straight.
[ilq0adq] (score 1, diepte 0) I'm a fairly large guy so I obviously would have problems walking for extended periods of time if it wasn't for good boots, inserts, and time. I currently have Bates boots that zip up the side. They seem pretty solid. On my first week of a new site that required tons of walking, my feet were killing me. I then bought some inserts for my boots and they helped out tremendously. I would note that you may have some pressure on the top of your foot if the inserts are too thick, and it hurts like a bitch with the constant rubbing. Give yourself some time to build endurance in your feet. The first weeks as a new waiter are the worst because of being on your feet is a shock. 

I was worried I wouldn't be able to work 6 hours at a standing site and then a second shift in the same day that requires about 2-3 hours of walking. I powered through, got some inserts and now I am mainly pain free.
[ilqadaz] (score 1, diepte 0) I actually found that less cushion helps. Currently using the Altama Urban Assault boots and they are great.
[ilqg8iw] (score 1, diepte 0) Boots, I swear by Bates Durashocks
[ilqigeq] (score 1, diepte 0) Dr scholls
[ilqv9u3] (score 1, diepte 0) I got a pair of ON Cloud 3 waterproofs and I’m loving em. ON is a big runner brand and my dad was a huge runner and suggested them to me. The Cloud 3s are one of their all day wears. Pretty damn nice so far, prolly been about 3 months.
[ilrawpu] (score 1, diepte 0) Doctor Scholls and a good pair of 8 to 12" inch boots for ankle support.
[ilrhsor] (score 1, diepte 0) 2 words, gel insoles
[ilrlvrp] (score 1, diepte 0) Anything with a Vibram sole.
[iltm13k] (score 1, diepte 0) Ask people who spend their day on their feet. 

Many years ago now, a policeman told me to get some air tac boots, and at that time it was a really good recommendation.

Next cop you see, ask.
[im2hyqz] (score 1, diepte 1 OP) Cops get to sit down in vehicles a lot.
[im2mgx7] (score 1, diepte 2) And stewardesses get to sit down in planes. But that doesn't mean the job doesn't require you to be on your feet.
[ilyharq] (score 1, diepte 0) Look into some really good quality, leather boots. Rocky boots are great, as are Bates. I've had the same pair for 9 years and they still hold up great, while providing the support you need for being on your feet for 12+ hours a shift.

