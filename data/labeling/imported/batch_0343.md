# Label-batch batch_0343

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
Schrijf het resultaat naar `batch_0343.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: hgbmuw, llagho, bfokk9, 6nc17j, 1j7lohy).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD hgbmuw ===
SUBREDDIT: r/army
DATUM: 2020-06-26  SCORE: 94  REACTIES: 36
TITEL: Foot Care Matters!
POST (source_id=post):
Foot Care Matters! Both active duty Soldiers and civilians should take care of their feet before, during and after physical training.

Proper foot care contributes to an overall healthier body. A healthier body lets you Thrive!

\#mountainpostliving Work. Play. Thrive.

Thank Fort Carson's Wrath Platoon (@wrathplatoon) on Instagram for dropping this foot care knowledge. Feel the Wrath!

## 

[Foot Care is important!](https://preview.redd.it/dpm6y7phea751.jpg?width=530&format=pjpg&auto=webp&s=ada7da4928ae291348272d89c40ddb5713ca9666)

Visit the Mountain Post Living [blog](https://mountainpostliving.wordpress.com/2020/06/26/foot-care-matters/) for more foot care information!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fw304vc] (score 65, diepte 0) So I shouldn’t cut out my ingrown toenail with my gerber and pop my blisters with the knife? Oops
[fw38uts] (score 32, diepte 1) I took a first aid course taught by a junior college football coach. One day he said that if anyone wanted to stick around after class, he had something that was outside of the training, and that was:

The way they get players back on the field with a blister is to pop it, trim _all_ of the loose skin back as far as possible with fingernail scissors, let it dry for a few minutes, and slap a piece of good quality waterproof surgical tape on it. That stops the friction from the loose skin, and protects from further friction from the shoe. Leave the tape on until it falls off by itself. Don't try to change it.

I swear by that method, and wish I'd learned it years sooner.
[fw36sqp] (score 22, diepte 0) Mountain post living, you are such a wholesome account.
[fw324ex] (score 15, diepte 2) They told me to take some Ibuprofen
[fw33ob0] (score 13, diepte 3) You must have been a 8+ on the pain scale for them to dish out such strong pills.
[fw34uq3] (score 11, diepte 0) Lace bite huh? So thats what I had during the Forge, it was so painful but there was no redness or any signs of irritation that I had no idea what the hell was wrong.
[fw3stqy] (score 11, diepte 0) "Two standing orders in this platoon: One, take good care of your feet. And two, try not to do anything stupid, like getting yourself killed"
[fw3svv9] (score 9, diepte 2) Botched it! Get some trash to plug the wound
[fw306nq] (score 8, diepte 1 OP) Consult your medic! Lol.
[fw3c7xb] (score 8, diepte 1) You gotta try the toe spoon instead of the toe knife.
[fw37a1h] (score 7, diepte 1 OP) We try. :o)
[fw3sa09] (score 6, diepte 2) this is what is up! I believe it.
[fw34ywg] (score 5, diepte 1 OP) And what was your pain level on a scale of 1 - 10?
[fw36yf2] (score 5, diepte 0) Damn near the entire skin on the bottom of my foot came off. Almost drove me out of the army. Take care of your feet.
[fw4fp6a] (score 5, diepte 1 OP) Gorilla glue tape?
[fw3t4a1] (score 4, diepte 3) I’ve heard botched toes attract the night man. You don’t want to be around when he cometh.
[fw3dnca] (score 4, diepte 2) Like an 8. I managed to get through the forge because i was smart enough to pack plenty of moleskin which worked as a cushion and also loosened the laces near the bridge of my foot.
[fw43pcc] (score 4, diepte 0) I ripped my black big toe nail off with a gerber and then we went to the field for two weeks where i had it covered with 100 mph tape the whole time, the slime from the tape really held it all together.
[fwatvs9] (score 3, diepte 2) If you're in the field, the clear I.V. site  dressings work wonders as a blister cover. Same concept as med tape but it lasts a bit longer.

I learned this by getting blisters during one of the government shut down periods and my mech battalion decided to still do field exercises but as a light infantry. Our first day out it was randomly decided that we should do a 25km foot march to the training area. 

At Fort Bliss.

In the middle of Summer.

Yes, it was miserable and yes there were people who got blisters so bad that they had to be sent back.
[fw3t7qp] (score 3, diepte 2) What about a toe spork?
[fw4lz64] (score 3, diepte 0) what's the name of the blister tape the medics are using now? it's a clear tape that blows moleskin out of the water
[fw4pmfa] (score 2, diepte 2) I was much more if a pop it leave the skin on then cut it all off the next day once it has dried.  Some times you gotta pop it twice though.
[fw449ek] (score 2, diepte 3 OP) Sporks are very useful.
[fw378i3] (score 2, diepte 1 OP) Foot care is important!
[fw44l5w] (score 2, diepte 1 OP) We sure hope we don’t let you down!
[fw4902g] (score 2, diepte 1) Little Rock’s a fine town.
[fw4qoqe] (score 2, diepte 1 OP) Good question. We’ll find out.
[fw34qaa] (score 1, diepte 2) I’ll allow it
[fw458l7] (score 1, diepte 4) [Click](https://tacticalgear.com/ka-bar-tactical-spork-black?dl=b&gclid=EAIaIQobChMIzb_T6M-g6gIVwtSzCh2kTQGuEAAYASAAEgIuVPD_BwE).
[fw445vc] (score 1, diepte 2 OP) Toe spoon.  Doh!
[fw444f1] (score 1, diepte 1 OP) Probably a bad idea.
[fw3grjt] (score 1, diepte 3 OP) Moleskin is awesome!
[fw4s5qk] (score 1, diepte 3) Fuck dude I had nearly the entire bottom of my foot turn into a giant blister. It didn't matter how much moleskin I brought lol!
[fw7d95k] (score 1, diepte 2) Wish I had the picture of mine. I know some CPT took one and it got passed around in some ROTC circles but I never saw it.
[fw5itv1] (score 1, diepte 1) We found out yet by chance?
[fw55dhd] (score 1, diepte 0) Why not just apply baby powder to your feet to prevent friction? From my personal experience, it prevents any minor injuries you would typically get.

=== THREAD llagho ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2021-02-16  SCORE: 23  REACTIES: 36
TITEL: Looking to switch shoes from a Nike Pegasus to a similar style shoe with more room in the toe box.
POST (source_id=post):
Title pretty much says it. The Pegasus has been my go-to shoe for almost 6 years now, but I'm starting to develop bunions on both my big toes (my left moreso than my right) and I need shoes with a wider toe box. I'm still looking for that lightweight, flexible feel, and I don't need arch support/pronation control.

I've been thinking of trying the Saucony Freedoms, New Balance 890s or the Hoka Mach. Does anyone know if these shoes have more toe room, or if any other options would work? Thanks for the help!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gnocuvi] (score 18, diepte 0) Hokas generally are pretty narrow, moreso than Pegs in my experience (but I’m excited about all the hype around the Mach 4 - it may be worth a shot). Another NB option coming out in early March are the Rebel v2, which is getting rave reviews as well. 

For the type of shoe you mentioned that are already out, the Brooks Hyperion Tempos are a blast and I enjoyed the Saucony Endorphin Speed more than any other 2020 shoe.
[gnoz3j1] (score 16, diepte 0) Try Altra. The toebox is the biggest of all the shoes I've tried.
[gnoifv3] (score 12, diepte 0) It’s been years since I’ve tried them but I feel like Brooks Ghost has a similar fit but wider toe box. Saucony Ride has more room in the toe box but I feel like the toe box is more deep/tall then wide if that makes sense.
[gnozg8x] (score 10, diepte 0) I can’t recommend the New Balance Beacon enough (any version really). I have a high volume foot, and run almost exclusively in Altras (some of which are still too narrow). The Beacon fits my foot perfectly and feels light and fast but still provides enough cushion for longer runs (I’ve taken them on 14-mile long runs).
[gnoq3cg] (score 9, diepte 0) As one who rode the Pegasus from 27 through 34 but hate 36, I have switched to Brooks Ghost and love it.
[gnofach] (score 8, diepte 0) I don’t require an especially wide shoe, but I do feel that Nikes are too narrow, and I have always had good luck with Saucony. Currently I’m running in the Endorphin Shift. No other shoe has felt quite as narrow as Nike to me so really I think most shoes will be an improvement.
[gnooifb] (score 7, diepte 1) I second the Brooks Ghosts.
[gnpmr3q] (score 6, diepte 1) I second Saucony Endorphin Speeds. I tried them when my last pair of Pegs died and wouldn’t think of going back now.
[gnocb2x] (score 5, diepte 0) My partner has a similar problem. Try the new balance 880s wide. When you're doing the laces make sure they're doing in a heel lock way.

This should give you some toe box room while not causing heel blisters.
[gnor1eu] (score 5, diepte 1) I believe NB has pushed the Rebel v2 release until May 1 now

https://www.runninglabstore.com/new-balance-fuelcell-rebel-v2.html
[gnoxulm] (score 4, diepte 1) I put in a comment for a different shoe and don't have experience with the Saucony Endorphin Speed, but one of my old running roommates swears up and down by them so these might be another great option OP.
[gnpsq9m] (score 4, diepte 1) I ran in Hoka Machs for a while and I thought they were much wider than the Pegs. Maybe I should have sized up in Pegs! I liked my Pegs but stopped wearing them because they felt way too tight. 

Either way, I liked Hokas for a while but I tore through them. They were beat down by 300 miles or less. Been running in Saucony Kinvaras and Altra Escalantes for a while now and like them a lot, though I wouldn't say that either of those are similar to Pegs.
[gnpvv1w] (score 4, diepte 2) Thirded. I have a wide foot and switched from Pegasus to Brooks Ghost for this reason. It's a great shoe, softer and more flexible than the Nike and the toebox is wider. I have the 4E wide shoe though. Not sure what the regular is like.
[gnpjkqb] (score 3, diepte 1) If not the Ghost, Saucony Ride is a decent shoe. Nothing sexy but it gets the job done with no problems
[gnoxk9b] (score 3, diepte 0) After the 35 I just couldn't bring myself to go with Pegasus line anymore. Loved them and even ran a 50 mile trail race in the Peg 33's. I stumbled around for a longgg time (2 years of not quite happy enough feet) and never found another shoe I could wear for track days, long runs, trails, and easy days. Finally found the Reebok floatride energy 2's and have been nonstop happy for the past 6 months. It might not work for everyone but they're super lightweight, got decent amount of cushioning, and I wear them for all my runs including everything between track workouts to all-day trail runs. I do have two pairs (one is a little older than the other) I cycle between so it allows the foam to reset between runs but yeah coming from an old-Pegasus fanatic I was finally happy to have something that made me feel the way the 33's did. Also, the Floatride's have a flared heel which I couldn't stand in the 35's and 36's but I've never had an issue with the floatride's. Visiting home my dad is surprised I wear the same brand he does haha
[gnp85iu] (score 3, diepte 1) Agreed! They were my marathon training shoe and I have no complaints. I have a pretty wide forefoot and narrow ankle and I love the beacons.
[gnp4pgv] (score 3, diepte 0) altra users when somebody asks for a wide toe box shoe😏 get escalantes
[gnpfj1q] (score 3, diepte 0) I wear Saucony Triumphs in wide, it's definitely roomy enough to accommodate my wide feet and my bunion
[gnpm2ex] (score 3, diepte 0) I have been running in the Saucony Liberty (the Freedom’s more-structured sister). The toe box is roomy enough without my feeling like my heels slip.
[gnpngu1] (score 3, diepte 0) Nike sells the Pegasus in Wide and Extra Wide.

I've actually bought "women's" Pegasus because they are the same shoe after converting sizes. To convert from men's to women's US sizing add 1.5 sizes. This makes it easier to find them in the width you want
[gnprx7p] (score 3, diepte 0) Saucony Endorphin Speed.
[gnq41j5] (score 3, diepte 0) I was a Peggy guy too. Hop on running warehouse and make sure you don’t change your foot drop too much. I tried brooks for a while (launch, love for fast workouts but not enough cushion for repeated long runs, ghost- was just meh) and just got some fire sale ASICS (evoride and gel cumulus) and very happy with both.
[gnrz9ye] (score 2, diepte 1) I second the Hyperion Tempos - Very springy and Brooks tends to have plenty of toe-box room
[gnp7a1i] (score 2, diepte 0) Adidas bostons

A little less drop and padding, but similar weight, feel and more toe-box room.

Try it out. I think you might like it!
[gnpjyui] (score 2, diepte 0) Reebok energy float ride 3. Great daily trainer that I think feels better than the Pegasus 36 or 37. Great value too.
[gnpn77p] (score 2, diepte 0) Altra torin
[gnpuqdg] (score 2, diepte 0) I have an old pair of wide-width Pegs; not sure if you can still get them in widths or not.
[gnra426] (score 2, diepte 0) The Saucony Endorphin Speed has my vote. Wide toe box, in my opinion, and so damn comfortable. I bought two pairs.
[gnsmeq3] (score 2, diepte 0) Wore Pegasus for years, now love ASICS nimbus
[gnyxx6j] (score 1, diepte 1) Love Altra. Worth noting for the uninitiated that they are zero drop, though, which takes some getting used to gradually. Topo Athletic makes shoes with a similar toe box from 5mm heel drop all the way down to zero drop.
[gnpj5ex] (score 1, diepte 1) Agreed! I’ve been able to do everything with my Beacons and absolutely love them. They’re perfect for speed work, long runs, and everything in between
[gnprrm4] (score 1, diepte 1) I’m interested to try these now! I love my loan peaks but haven’t tried a model I love on the road.
[gnss1vk] (score 1, diepte 1 OP) Yeah, I’ve tried on the Nimbus Lite, and I really liked it!

=== THREAD bfokk9 ===
SUBREDDIT: r/travel
DATUM: 2019-04-21  SCORE: 2  REACTIES: 36
TITEL: Best Walking Shoes for Women
POST (source_id=post):
Hi all,

I am backpacking Europe for 7 weeks in 10 days, and I am still at a loss for what shoe would be ideal for all the walking I am about to do.

I am a 20 year old female and honestly, I'd love to find a shoe that I'm capable of walking in for hours on end but are also cute enough to wear a dress in/go out in.

I've been doing some research and people honestly just suggest a running shoe like Nike Free Runs, but then upon doing more research, others have said that they easily spot tourists because they're wearing gym shoes. I don't want to look like a tourist (which I am haha, so I guess I'm being pretty hypocritical, but I just want to fit in a bit more), and I'm looking for something a bit more stylish than a gym sneaker.

Any ladies (or men) out there who have backpacked, are there any casual-ish sneaker/footwear that you recommend? Are the vans lighter line (like the ones with insoles) good for walking? I'd welcome any tips

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[elf4ogi] (score 11, diepte 0) > I'd love to find a shoe that I'm capable of walking in for hours on end but are also cute enough to wear a dress in/go out in.

That's not going to happen. In any case a pair of flats or sandals for your hot little black cocktail dress take up almost no space or weight. 

> I don't want to look like a tourist...

You'll always look like a tourist. Don't worry about this.
[elf6dxl] (score 6, diepte 1) > You'll always look like a tourist. Don't worry about this.

I should make a sticky every day with your 'travel wisdoms of the day'... :')
[elf96j1] (score 6, diepte 2) As an aside, when we lived in Santiago, Chile I used to think I blended in. I mean, I'd be riding the metro at rush hour, wearing a shirt & tie like any other dumbass going to work or coming home from work. And Chileans are pretty white, particularly in the capital and even more so in the buildings where I was working....but yeah, I'd feel all like, "Nobody knows I'm not a local." And then another North American or European would get on the subway and in 0.8 seconds I'd be like, "Nah. That's what I look like. An obvious foreigner who happens to be wearing a tie."
[elf456j] (score 5, diepte 0) Wear what is comfortable. No one cares about your feet but you.
[elfa19l] (score 5, diepte 6) 1. I don't eat wings. I mean. I'll eat them if someone offers me one but I'd never order them. It's a stupid product. "Would you like to order the boniest, least meaty part of the chicken for 3x the price?" And I'm not interested in hearing anyone's PRO-WINGS sales pitch. It's a dumb product that's fine as an add-on, like "Buy 1 Large Pizza, Get 10 Wings Free" but not as a standalone dish.
2. I'm barbaric in my wine practices. I don't give a fuck where I am. I don't swirl. I don't look for notes, And get that goddamned cork out of my face or I'll shove it up your ass garçon. My wine etiquette or lack thereof would be a dead giveaway.
3. I wouldn't be caught dead wearing a beret. Not even a raspberry one.
4. I'm actually pretty short on Seahawks gear at the moment. In this climate I've been gravitating towards fewer cotton garments and more synthetic quick-dry stuff.

My plan is to go into the bar wearing my bicycle shorts, so that everyone has to look at my bulge. That's a classic French move and all the disguise I'll need.
[elf7lww] (score 4, diepte 3) I always have to google gaming references... it's like a parallel universe to me.
[elf8jck] (score 4, diepte 4) > it's like a parallel universe to me.

It's not really a parallel universe. It just feels like it is because of the Animus. Oh, wait. You just mean in general because you don't have XBox in the Netherlands. 

Actually, maybe you do. I just found this old [traditional Dutch Xbox controller.](http://i.imgur.com/R80ET.jpg)

But yeah, when you fly to France to come booze with me this summer you're going to get to the bar and be all like, "Je cherche l'américain." And they'll say, "Sorry, bro. Only Frenchos in here." And then I'll put up my hand and wave because I spotted you as the only tourist in the joint.
[elfagfz] (score 4, diepte 3) I was super stoked when people were asking me for directions in French in Montreal. Must have looked like I had a half a clue.
[elf971v] (score 3, diepte 2) probably not the demo that the OP wants to attract anyway. :)
[elf90m4] (score 3, diepte 5) Hahah. I can totally picture you sitting there with a black french beret swirling your glass of wine, murmering about the acidity and colour, forgetting all about your 'Go Seahawks' t-shirt giving you away. Plus the accent when ordering hotwings with your wine.
[elfantl] (score 3, diepte 4) Yeah, I was asked for directions in French on multiple occasions in Paris many years ago, too...but this one's hard to gauge because many French just presume that everyone should speak French.

There's a contractor we use here for motorcycle tours and he and his wife were shocked to learn that I didn't speak French. They literally said something like, "How could you learn Spanish but not French?" We're literally standing in Mexico as they ask this question.
[elf9ome] (score 3, diepte 0) So, I’d recommend sticking with some type of shoe you are already capable of walking in a lot, especially since you won’t have time break anything in.

Personally, I wore a pair of reef flip flops all over Europe, Scandinavia, and Egypt last summer, with the only exception being hiking shoes for our Iceland hike. Reefs are super durable and most of their sandals have cushion that makes them super comfy. They’ve also recently started making a toms-style shoe, but I haven’t tried this on and can’t speak for comfort.

You could also consider the all birds loafer. All birds are extremely comfy, and a little more versatile in style than the runner.
[elfcp8o] (score 3, diepte 0) Look up Naot footwear, particularly **Naot Sea**.

https://www.zappos.com/naot-footwear-sea

Read the reviews:

https://www.zappos.com/p/naot-sea-black-suede-shiny-leather/product/7189716/color/47002
[elfgvvt] (score 3, diepte 0) For non-sneakers, Tieks or Sam Edelman sandals.  I find both are comfortable for 13+ miles walking.  Both take up very little space.  For sneakers, look at ones that aren't running or gym sneakers, but are more like a casual stylish non-athletic sneaker.  I mean something like this:  [https://www.nordstromrack.com/shop/product/1985186?cm\_mmc=feeds-\_-adlucent-\_-google-\_-pla&utm\_source=adlucent&utm\_medium=feeds&utm\_content=google&utm\_campaign=pla&utm\_channel=shopping\_acq\_p&sid=545650&aid=%5BADL%5D%20%5BPLA%5D%20%5BShopping%5D%20-%20Categories%20-%20Brand%20-%20%5BDesktop%5D&gclid=EAIaIQobChMIyeGAusHh4QIVhJOzCh1JZQk2EAQYDiABEgLuyfD\_BwE&color=BLACK](https://www.nordstromrack.com/shop/product/1985186?cm_mmc=feeds-_-adlucent-_-google-_-pla&utm_source=adlucent&utm_medium=feeds&utm_content=google&utm_campaign=pla&utm_channel=shopping_acq_p&sid=545650&aid=%5BADL%5D%20%5BPLA%5D%20%5BShopping%5D%20-%20Categories%20-%20Brand%20-%20%5BDesktop%5D&gclid=EAIaIQobChMIyeGAusHh4QIVhJOzCh1JZQk2EAQYDiABEgLuyfD_BwE&color=BLACK).  It's more the type and style of sneakers that scream tourist (running shoes, bright Nikes, etc.).
[elf8p1u] (score 2, diepte 1) Sadly, lots of creepy old men care plenty.
[elf4k3l] (score 2, diepte 0) Sketcher
[elhip6v] (score 2, diepte 1) I don't know who downvoted you... maybe not trendy enough? I had a pair of these for one trip and have zero complaints, no blisters, did much walking, totally comfortable.

Another "non-chic" brand I'll suggest is Dr. Scholl's sandals.

Check out no-name generic shoes at Naturalizer, or look at Clarks, Born, Aldo, Sperry (either boat shoes or slip ons). 

Anything with a thick rubber sole and cushioned inner sole will be great for your feet, the rubber sole acts like a shock absorber on cobblestones and concrete. Wipe off the dust with a damp cloth at the end of every day to keep them looking good.
[elf7fit] (score 2, diepte 2) Not me, dude. I'm like a travel shapeshifter. Blending in like I'm a real life Ezio from Assassin's Creed.
[elfpybu] (score 2, diepte 7) Boniest and least meaty part of the chicken are the feet. Goddam delicious if cooked correctly,

You never had bonjiri (chicken butt yakitori) and a few cold beers in Japan? Dammit, Jim.
[elhj1wy] (score 2, diepte 2) Lol I have looked all over these things and there is no name , I got them at a outlet outside Manchester , can’t remember the name of the place but I wasn’t impressed with the rest of the place but the shoes were adorable. I also just ordered some Chelsea rain boots from target online for my more rainy season November trip lol
[elfiib8] (score 2, diepte 0) tbh don't listen to the crusty old-timers who think hiking shoes and zip-off cargos are the pinnacle of travel fashion (no offense, crusty old-timers)

For one, Europe is a big place and what looks out of place will vary based on where you are. In Berlin for instance, everyone lives in sneakers (the uglier the better) for everything from going to the store to clubbing. So here you'd look way more out of place in a pretty dress and sandals. But even if you swapped outfits with a local, you'll be plenty clockable as a tourist. **Dress in a way that you feel good (both in terms of physical comfort and style) rather than trying to blend in wherever you are.**

There are plenty of "lifestyle" sneakers (pretty much any of the classics) which are very versatile style-wise and also comfortable. You can always get insoles as well if you want added comfort. Any of the classic clean Reeboks would probably be my pick based on the trends currently, but whatever speaks to you is fine.
[elfkqqe] (score 2, diepte 0) I wear boots. Not real heavy ones but sturdy ones comfortable to walk in and stand in (no heel). I also take a pair of sandals that don't take up much room.
[elfwpni] (score 2, diepte 0) I've had good luck with Bjorn, Clarkes and Po-Zu. That said, I always bring two pairs of shoes in case one gets wet or I otherwise need to change it up.
[elfa4yc] (score 1, diepte 3) Good point. Someone else suggested Chelsea boots and those are ugly as all hell, so maybe that's a better plan to stave off unwanted creepos.
[elf4jaj] (score 1, diepte 0) Merrell.

And I'm pretty much the foremost authority on cute shoes.
[elf4ooc] (score 1, diepte 0) Oddly enough I wore some Chelsea booties around England while visiting and doing crazy amounts of walking .. I was very comfortable in those .
[elfh1vs] (score 1, diepte 1 OP) Ooh that's a good idea, i'm a fan of chelsea boots. What brand did you wear?
[elfjl03] (score 1, diepte 2) I have no idea what brand they are , they are brown leather .. picked them up at a store outside Manchester ...
[elhiroh] (score 1, diepte 1) Blundstones are quite popular these days (a casual, outdoorsy version of Chelsea boots).
[elf52r6] (score 1, diepte 0) The vans lighter line (I forget what they’re called) are awesome. Also try Ecco - they’re decent looking and hella comfortable. If you’re in the US/Canada Nordstrom carries them just about everywhere.
[elhiva4] (score 1, diepte 1) Flip flops are a great thing to pack as an extra pair of footwear for casual walking around. Not something I'd wear for 10 hours of walking, but they have their uses.
[elim49p] (score 1, diepte 2) I understand they’re not for everyone. But I spent years of not using them as my primary footwear when traveling because people told me I needed “good walking shoes”, but I could almost just live in sandals, so they work for me :)
[eljto2z] (score 1, diepte 1 OP) I’ve heard good things about those white canvas Reebok’s :)
[elgde8m] (score 1, diepte 0) I would suggest - a good hiking shoe and/or a good tennis shoe and then a pair of sandals for town.  We are active travelers and backpack or ride bikes some.  Do treks.  We both have Keens and they have turned out to be extremely useful!  They reside in the outside pockets of my backpack.  Others like Teva's.  Also, Hoka's have become extremely popular among runners as of late and they just started a hiking line - worth a look.
[elgeeyq] (score 1, diepte 0) I’ve walked everywhere, Europe, India, SE Asia, New Zealand in Birkenstock sandals. My feet never get tired in them. They have great styles that can cross from shorts to dresses. I’m a carry on only traveler so only take my sandals and Salomon water shoes.
[eljf03e] (score 1, diepte 0) Check out Nike Thea. My girlfriend loves them and air max is extremely popular in Europe... not sure the hate.
[nrqgdhb] (score 1, diepte 0) Try Treks Airo. Zero drop with wide toe box and comfortable for all day walking.

=== THREAD 6nc17j ===
SUBREDDIT: r/Disneyland
DATUM: 2017-07-14  SCORE: 6  REACTIES: 36
TITEL: What kind of shoes do YOU wear to the parks?
POST (source_id=post):
As I type this, I'm on my way back to Texas after being at the parks these last couple of days. I'm already feeling the Disney blues, but I'm going back for another visit in just three weeks, so I needn't suffer too long!

I'm wondering what y'all's go-to footwear is for a trip to the parks? I made the mistake of wearing sandals the first day, thinking it wouldn't be that bad. I was very wrong. On past visits, I would do fine with Vans but I wore them yesterday, and the balls of my feet still really hurt. More than they typically do after a theme park visit. Do you just deal with the pain?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dk8wm8e] (score 11, diepte 0) Adidas Ultra Boost. My feet never hurt
[dk8uprd] (score 9, diepte 0) New shoes are the worst shoes.

Other than that... any good walking/cross training shoes should do you well.

You might be walking anywhere from 4-10 miles in the course of a day at the park, and standing for a substantial amount of time during that day.

I really like my pair of Skecher Shape Ups - because the rounded sole takes the impact off the heel or ball of my feet.

Flat shoes, like Vans, or Converse might be fine for some people, but would leave me crippled.  

Doc Martens are great walking shoes for some people... but would also leave me in much pain.

For your next visit, aside from bringing good walking shoes with a shock absorbing sole - make sure to take a couple Advil in the morning before starting your day, and keep them rolling throughout the day.

When you get back to the hotel... a bit of a peppermint foot creme can do wonders...  (also consider adding a bit of gold bond powder to your shoes, or similar treatment)
[dk8xdlp] (score 5, diepte 0) I wear flip flops that are for people with a high arch. Game changer.
[dk8ucdu] (score 3, diepte 0) I usually wear really comfortable running shoes. I like to get new shoes about a month before my trip to make sure they are nice and broken in
[dk8vwui] (score 3, diepte 0) I wear my everyday shoes, which are super comfy Merrell hiking boots. 

I've never done sandals, and never plan on it. I'd rather walk around in squishy shoes than sandals (lack of foot support with my current sandals).

When I took my gf, she planned on sandals. I told her to get comfy shoes. Best decision she made.
[dk96e1t] (score 3, diepte 1) I second adidas ultraboost. Being a sneakerhead I haven't put anything more comfortable on my feet.
[dk95jlh] (score 3, diepte 0) Nike Air Zoom Pegasus 33. I bought them specifically for Disneyland. 


You guys saying you wear flip flops are crazy. My feet would feel like they are about to fall off by the end of the day.
[dk91vbd] (score 2, diepte 1 OP) Never considered pain medicine! Shoulda been a no-brainer.. My Vans really were fine for a while, but I think wearing sandals this past visit was what killed me. 😒 Thank you for all the suggestions!
[dk8w8iv] (score 2, diepte 0) I need a good recommendation as well for long days at park. I also get blisters on my baby toes within the first day which then makes the days after that worse on my feet. If anyone has any good suggestions for avoiding blisters, I'm all ears.
[dk94eth] (score 2, diepte 1) Have you tried that chap-stick looking stuff that is supposed to prevent blisters? I haven't myself, but my family loves it. You can find it at any drug store. 

I've found putting band aids in advance where you normally would get blisters helps also.
[dkax975] (score 2, diepte 4) It's the only thing that keeps my SO's athletes foot in check and it really helps with shoe odor and dryness. I recommend degree for women, it kicks ass!
[dk8wgwz] (score 2, diepte 0) ECCO Track series are my favorites any time I'm going to be on my feet a lot.
[dk8wjy1] (score 2, diepte 0) I just wore my nikes, but the socks I wore made a difference, too. I have strideline socks that are nice and thick and those were more comfy than my regular thin ankle socks that I normally wear.
[dk8z6mo] (score 2, diepte 1) And I have fallen arches so I just wear Toms. I need some support but not too much. Running shoes like Nikes hurt. Shoes with no arch hurt. So I'm left with somewhat ugly shoes that are extremely comfortable.
[dk94cm4] (score 2, diepte 0) I have weird feet. So take that into account. I typically wear flip flops the first part of the day when it's hot. Then I put slip on sneakers (like vans) or chucks on for the evening. Changing shoes at least once a day is a must for me. 

If you aren't staying nearby and going back to your room to change isn't an option, consider keeping a pair in your bag. I don't find my shoes to heavy and my feet are always happy when I have a different pair on.
[dk9aoa0] (score 2, diepte 0) New Balance as recommended by my chiropractor. 👍
[dk9balk] (score 2, diepte 0) I'll continue to buy the Nike internationalist mid until Nike stops making them. Really lightweight, flexible ankle support that doesn't rub, nice cushion for walking all day, mesh toe breathes well, and the one shoe they make that doesn't pinch at the toe and wide. I stand all day at work so I have a pair for that, but I keep an older beater pair for our Disney trips which is about 2-3 times a month. 

You definitely want a shoe that will give you a lot of support for walking and static standing, check the gps distance on your phone after your trip and you'll see you can rack up multiple miles in walking - on a short day I log about 4-5 miles and a long day is between 8-10.
[dka0piw] (score 2, diepte 0) My Birkenstocks are the best for long Disney days
[dkapqj8] (score 2, diepte 0) Proper running shoes are the best because there are actually 3 different ways humans step depending on the way they pronate at the ankles. Basically when your foot hits the ground you either land smack dab in the middle, a little off-center so your ankle flexes or more off-center so the ankle flexes a lot. If you land square (typically people with high arches do) you need a neutral style shoe. Not much technology, lots of soft cushioning. Most people land a bit off-center & need a stability style shoe. These have cushioning plus an insert on the inside that counteracts your ankle's flexibility. And if your ankle moves a lot you'll need a motion control style shoe that feels like a brick, but they really take care of that ankle flex. 
In Canada we have stores called Running Room where you can go in & a staff member will check your gait/stride to find what exact type of shoe you need. I don't know the international equivalent but going to a proper running store can make a huge difference. A running shoe and a walking shoe are one-in-the-same but a standard cross-trainer, skateboard or basketball shoe  are more designed for workouts & side-to-side movement so while they may be comfortable, they're not as technologically ideal for a standard park day. 
I wear New Balance neutral shoes. Those combined with proper athletic socks are life-savers.
[dka87eh] (score 1, diepte 1) Shape ups are probably the worst shoe to be walking a ton in. They introduce instability to attempt to strengthen certain muscles. All that does is introduce instability and create back and knee strain. 

Invest in good shoes. The Nike run free with fly knit uppers are incredibly comfortable but wear quickly due to the foam outer soles. They also make the pegasus series (32, 33, 34) that will last a long time and have super comfortable upper bodies. Either of those shoes will run you 70-100 dollars a piece but it's well worth it if you're on your feet all day. 

I personally wear either the pegasus 32/33s or assorted new balance, ASICS and brooks. The new balance 490 v2 for men are probably my favorites. The ASICS I wear are trail running shoes since they absorb impacts better and wear very slowly. I am 6'4" and generally weigh between 210-250 depending on the sports season so I put a lot of wear on my feet. The wife and I tend to fill most of the days with walking at 30k+ steps a day also and I've never had a shoe issue. You get what you pay for!
[dka8ihm] (score 1, diepte 2) I started wearing them when I was dealing with painful heel spurs, and my New Balance were causing me much pain.  I've since gone through a major knee injury, surgery and rehab, and they continue to be the most comfortable walking shoe I have owned - but there was a period where the instability and the weird rounded sole caused me a whole different level of muscle pain.

And since I'm not planning on undergoing surgery for the planar fascitis any time soon, they're gonna stick around.

I'll probably try out the Skecher Go Walks for men as soon as I can track down a pair - the extra soft sole may not have the life span of my old new balance shoes (either the cross trainer or walking styles) - but it is what it is.  A pair of shoes that leave me in pain don't get worn...

2 years ago, 3 miles of walking in a day would leave me in pain for a day or two, (knee and feet) and have me hobbling around the house, if I got off the couch.

Now I'm handling 7 mile days at the park and being mobile the next day.

Improvement is good.
[dk8vhkm] (score 1, diepte 0) I actually wear a pair of Reef flip flops. Super comfortable, dry quickly, no blisters.... might be a fluke, but it works great for me, even on 16 hour days. Make sure they fit right though!
[dk91x5w] (score 1, diepte 1 OP) The sandals I wore are about a half inch thick, and I began to regret wearing them when I noticed I could feel the heat of the ground while walking.........
[dka2kl0] (score 1, diepte 2) Yeah, some anti chafing ointment, it comes in a stick. That and wraps trouble spots with band aids or moleskin can help too. Spray deodorant is also great for keeping your shoes dry.
[dka39dc] (score 1, diepte 3) Spray deodorant in your shoes! Clever!
[dk9bwmg] (score 1, diepte 2) Ultraboosts are definetly worth the money. I have a triple white pair and im thinking about buying a second.
[dk9mbot] (score 1, diepte 1) They were one of the most expensive pairs of shoes I've ever purchased, but are worth every penny. My feet still thank my wallet to this day.
[dk9g8ag] (score 1, diepte 2) I wish I could wear toms, my feet would be dead. One trip one of my shoes broke while we were in the park and I just bought a pair of flip flops, just the regular flat ones, I thought I was going to die.
[dk96c5x] (score 1, diepte 0) Sneakers. I buy $20 OPs from Walmart, which are realitively comfortable, and they're cheap so I dont care if they get wet or anything.

After walking around for 10-12 hours a day in the parks, my feet get sore too, but I'll grab some Dr. Scholls things on the way, or the day before. Tends to help.
[dk9a5yc] (score 1, diepte 0) I wear Skechers tennis shoes if in pants or shorts and my tieks (flats) if I'm wearing a dress.  I also take flip flops in, to change into, in case we ride water rides, so I don't ruin my shoes.
[dk9bs8b] (score 1, diepte 0) I did a Google search for what people wear to the parks. Quite a few blogs and comments left on blogs came back with Skechers GoWalks as a highly recommended shoe to wear for all day comfort. I haven't tried these for Disney days, however, my mom just bought a pair from Costco that I tried on and they are suuuuper comfy! I plan on buying a pair at least a month before my next trip that way I can break them in.
[dk9bswz] (score 1, diepte 0) Here's a line of Chuck taylor shoes that have extra padding in the soles. I generally go for five days... so I like those because you can reeeeeeally loosen them as your feet swell haha
[dk9gom3] (score 1, diepte 0) Doc Martens for me, they're the only shoes I own that I can walk around all day and not have my feet hurt the next morning.
[dk9jxif] (score 1, diepte 0) Toms, feet never hurt after a 10 hour day. One time I made the mistake of wearing Birkenstocks and I got horrible foot sprain from all the walking.
[dka2i58] (score 1, diepte 0) Nike Roshe twos are like walking on clouds. The most comfortable shoe that doesn't rub anywhere. That plus some hiking socks or a wicking sock to keep my feet dry does the trick.
[dka8xsj] (score 1, diepte 0) Vans always work for me. I wore Adidas boost the first day I got my pass but for some reason I was more exhausted wearing those than when I wear my Vans.

=== THREAD 1j7lohy ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2025-03-10  SCORE: 2  REACTIES: 36
TITEL: Shoe advice
POST (source_id=post):
Hey all, anytime I’ve ever gone to Disney (including when I used to work there) I always brought the wrong shoes and left with tons of foot pain. Going in August for an entire week and I wanna make sure I am better equipped. I used to rock the Nike Free Runs and those were okay but still hurt by the 2nd day. Crocs were good too but still caused some pain and blisters from my feet sliding while sweating. 

Anyway, thinking about investing in some Hoka Clifton 9s or something else Hoka. Seems like this might be the better choice? I want something orthopedic so I can try and use my FSA card on them. Not required but it would be nice. Open to recommendations as well. I can’t quite figure out which brands are FSA eligible for reimbursement with a letter of necessity. Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mgybaaz] (score 7, diepte 0) Hate to say this but there’s no such thing as a shoe that will let you do Disney without your feet hurting. When you walk 15000-25000 steps and stand for hours on concrete, your feet are going to hurt. But you can do it without injury. Take 2 pairs of comfortable walking shoes, blister bandages, moleskin, and extra socks. Be proactive and use your foot care items BEFORE you get blisters.
[mgxxwmb] (score 4, diepte 0) Most recommendations that I see (and I followed!) is to bring two pairs and switch between them each day. I brought a pair of ONs and Hoka Mach 6s, which looks like they don't make anymore. We did four park days with over 15k steps. I preferred my Hokas.
[mgyqfya] (score 3, diepte 1) Always bring two pairs to alternate. Your sneakers need a break too.
[mgy0qw2] (score 2, diepte 2) It definitely helped. My feet were not very sore throughout the trip.
[mgxz2zo] (score 2, diepte 1) For me this is the key. Rotate a couple of pairs of sneakers for the parks and then my Birks for resorts and evenings.
[mgy0a8r] (score 2, diepte 0) Everyone in our family is required to bring 2 pairs of shoes because each pair will wear on your feet differently. That way, each day your feet aren’t getting beat up in the same way. Make sure they’re broken in and fit well. Our last trip we did 67 miles in 8 days and our feet felt fine.
[mgy56im] (score 2, diepte 0) Definitely bring 2 pair to switch. I wore Teva Hurricanes and Brooks Ghosts that were recommended to after having my gait checked at a good running store which is what I would highly recommend. Go to a good running store, not just a sporting goods store like Dicks, have your gait examined and buy what is recommended. You have time to break them in before going which is also an absolute must. It’ll probably be pricey but so worth it.
[mgy5hle] (score 2, diepte 0) ASICS gel nimbus 26s. Expensive but totally worthwhile!
[mgy5rdq] (score 2, diepte 1 OP) I have the ASICS Novablast 5s on my list haha
[mgyaoro] (score 2, diepte 0) I wear Brooks with orange super feet insoles.  Ghosts and... I'm blanking on the other but it's another neutral one!
[mgybsn4] (score 2, diepte 0) I would recommend going to a running store and getting a shoe for your feet.  I wear Asics Gel nimbus running shoes which are great.
[mgyw3cl] (score 2, diepte 0) Brought two pairs of Hoka Cliftons on our last trip and while my feet hurt at the end of the day (we walked upwards of 20k-25k steps each day), they didn't hurt *that* badly. The time before that I wore Nikes and my feet were aching, burning, and felt like they were going to fall off. We go back to our room in the middle of the day for a couple hours and I would switch pairs when we went back in the evening and I think that helped as well. I also exclusively wear Hoka Cliftons to work (I'm an RN) and can't recommend them enough to people.
[mgyw89m] (score 2, diepte 1 OP) Sweet. Thank you for the recommendation!
[mipct89] (score 2, diepte 1 OP) Just got the Novablast 5 and some custom inserts from my Dr are being made. Super excited
[mgy5pjd] (score 1, diepte 2) It gives your shoes a chance to recover.
[mgzn1na] (score 1, diepte 2) Having a second pair of shoes also lets your first pair dry. We were there last August and there would be heavy showers some days for about an hour and your feet and shoes would be soaked!
[mgybexo] (score 1, diepte 1 OP) I’ll have to check em out!
[mgyffh6] (score 1, diepte 0) I wore New Balance on my trip in 8/21. Ended up losing toenails on both of my big toes. Not fun. 

My daughter looked around and got me a pair of Hokas to try out. Loved them. Bought a couple more pair which I wear every day. And wore them on my 8/22 and 8/24 trips. No foot or toe problems at all.
[mgyg6i6] (score 1, diepte 1 OP) Which model did you get? I’m between the Clifton 9 and the Bondi 8.
[mgyhfs3] (score 1, diepte 2) My newest purchase is the Clifton 9. Great shoe.
[mgyiyc2] (score 1, diepte 3 OP) Sorry I meant Arahi not Bondi. I have pretty flat feet so o think the extra support will help. I’ll have to try both.
[mgyhfyz] (score 1, diepte 0) Adding another comment to say that crocs probably aren’t the best second pair for a park day. Unless it’s a water park or pool day!
[mgyj7v5] (score 1, diepte 1 OP) True. Day 1 and day 6 will be water park and pull day respectively. I’ll try the hokas the 4 days in the middle. Disney left me broke so I’m trying to buy one good pair. I’d bring my free runs but they kill my arches or lack there of haha
[mgyl88g] (score 1, diepte 0) I alternate between crocs and hoka cliftons and my feet always are in great shape by the end of the week.
[mgynd9u] (score 1, diepte 0) Please post **FAQs** and **general questions** and comments in our weekly stickied **FAQ megathreads** [(sort the sub's front page by **Hot**)](https://new.reddit.com/r/WaltDisneyWorld/hot/).

**Examples of questions/comments that belong in the FAQ megathread include things like:**

* What should I do to **prepare** for **the weather (heat, rain, tropical storm, etc.)** during my upcoming trip?
* What are the **crowds** and **wait-times** like during the **week/month of** \_\_\_\_\_\_?
* How do **ticketing, admissions,** and/or **parkhopping work** now that the **park reservation system has ended**? Is it possible for **admission** to be **closed** if a **park reaches capacity**? 
* How does **Genie+** and/or **Individual Lightning Lane (ILL)** work? Are they **worth the price**?
* What type of **shoes/backpacks/strollers** do you recommend for the parks?
* How does the **TRON/Guardians of the Galaxy (GotG)/Tiana’s Bayou Adventure (TBA) virtual queue** work? Will I have issues **fitting in the ride vehicle**? Will I experience **motion sickness**?
* How do I get **tickets** for an **after-hours event,** such as **Mickey’s Not-So-Scary Halloween Party (MNSSHP), Jollywood Nights,** or **Mickey’s Very Merry Christmas Party (MVMCP)**, etc.? What happens if they’re **sold out** on the night we want to attend?
* How do **dining plans work**? Do you think a **dining plan** is **worth it**?
* I'm thinking about taking a **solo trip**. **Should I** **do it**? Any **tips** or **advice**?
* **How** can I **purchase/upgrade** an **Annual Pass (AP)**?
* Should I **purchase** a **MagicBand?** Where can I find a **wider selection** of **MagicaBands**? When will my **MagicBand order ship/arrive?**
* How does the **application/approval** process work for **Disability Access Services (DAS)**?
* Is the **"magic" gone**? Is a trip to WDW still **worth it** right now?
* Has \[x\] **reopened** yet?
* What's the best way to get a **dining reservation (ADR)** for a certain restaurant? What if an **ADR** isn't available to accommodate the **size of my party**?
* Do you feel **safe traveling to WDW** right now? How can I **avoid Covid, flu**, and/or **other illnesses** while visiting WDW? 
* Do you think **park hours** will be extended for my upcoming trip?

Please [message us](https://www.reddit.com/message/compose?to=%2Fr%2FWaltDisneyWorld) if you have any questions.
[mgyng4n] (score 1, diepte 0) For me… Hoka Cliftons or Arahi’s.
[mgyoh73] (score 1, diepte 1 OP) Yeah I’m between the 2 for sure. I have flatter feet so I think I am leaning towards the Arahi
[mgyq6wu] (score 1, diepte 2) I prefer Arahis as I need a stability sneaker.  I also like the slightly larger heel wing on them.
[mgyx2s8] (score 1, diepte 0) I unfortunately feel that until you actually wear a shoe a WDW you don't really know how they will work.  I have sneakers that I wear for 12 hours standing all day at work, brought them to Disney, blisters day 1.  I have 2 pairs of a Converse skateboard style that they no longer make that are about 12 years old that shockingly give me no pain, those shoes have been retired and are a "break in case of Disney emergency" shoe.  I usually brought one proven winner and a new contender pair to trips to find a new winner.

I've now go with skechers as they tend to work for me, but even then it can be crap shoot, but not blisters bad. I have two pairs that look identical other than color and one pair has classic  tying laces and the other elastic laces.  Well the tying lace pair hurts my feet at Disney (but not when walking multiple kms at home mind you) while the elastic ones gave zero pain.  So the elastic pair is now a Disney only sneaker and I bought another pair.

I find Crocs work great in Florida downpours.  Ive worn them in 2 tropical storms and have had 0 pain.  I find them ugly as sin, but they serves a purpose.
[mgz304f] (score 1, diepte 0) Asics or Brooks with the ankle support. I have orthotic inserts to help with arch support. I brought brand new Brooks with new inserts and my feet were tired at the end of the day but ready to go in the morning. We did 5 park days in a row.
[mgzb4e6] (score 1, diepte 0) Hoka all the way!! Haven’t had a problem walking all day in the parks since first pair or Hokas.
[mh08vxt] (score 1, diepte 0) I wear Clifton 9 hokas and they are amazing!
[mh1s6dp] (score 1, diepte 0) Brooks Ghost has never failed me. I can walk multiple laps around MK and Epcot and have no or minimal foot pain!
[mh3dhtt] (score 1, diepte 0) Don’t underestimate the value of a good insole! I also have flat feet and the right insole makes a world of difference, Disney wear and daily wear.
[mh3utb7] (score 1, diepte 0) This is not a show type - but an add on. If your prone to blisters - OK tape from Walmart
[mh7ghnn] (score 1, diepte 0) Take multiple pairs never wear same shoe back to back.

Adidas, Ons, All birds, New balance... All have worked for me
[mh7kfa6] (score 1, diepte 0) I've worn Brooks Glycerin and Ghost, Hoka Clifton 9, and New Balance Foam X at Disney. All were comfortable and helped leg and back fatigue. I just got a new pair of Clifton 9 for my trip back there next week. My daughter also wears Clifton 9 and hasn't complained.
[mh7kn0w] (score 1, diepte 1 OP) Sweet. I think that is what I am leaning towards!
[mipcllo] (score 1, diepte 0 OP) I ended up going with the Novablast 5
[mgxylzk] (score 0, diepte 1 OP) Did you really need to switch off? I’m doing 5 days in the parks staying 6 nights.

