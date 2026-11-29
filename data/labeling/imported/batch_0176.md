# Label-batch batch_0176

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
Schrijf het resultaat naar `batch_0176.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1303wlw, 175ksoi, u9x8od, 1lvz0oe).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1303wlw ===
SUBREDDIT: r/Chefit
DATUM: 2023-04-26  SCORE: 3  REACTIES: 57
TITEL: What’s the best non slip shoe y’all recommend?
POST (source_id=post):
Tired of me feet hurting like hell after 12 hours

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jhuylv6] (score 11, diepte 0) Crocs. But there is not a shoe in existence that will keep your feet from hurting after 12 hours. One thing that helps is switching to a different style of shoe halfway through your day.
[jhv75ua] (score 6, diepte 0) You also need to wear compression socks if you're on your feet for 12 hours. To answer your question though, I wear Keen PTC Slip-Ons. I've also heard good things about Birkenstock. Also don't cheap out when it comes to your shoes. That doesn't mean overpay but if your feet go, then your knees follow. After that it's your back and once that goes, you're done.
[jhv3k9d] (score 4, diepte 0) I've been using non slip shoes for over 15 years and have pretty much tried them ALL. I have many I like, but my favorite is my current: Hoka Bondi SR. SR stands for slip resistant. These are made to RUN in the kitchen! Super comfortable and supportive. Grips the floor great. They are pricier than your average ($175) but they are worth it IMO. Check em out: https://www.hoka.com/en/us/mens-walking/bondi-sr/192410928491.html?source=shoppingsite_PLA_1110520-BBLC-10.5&kpid=1110520-BBLC-10.5&utm_source=google&utm_medium=pla&gclid=CjwKCAjwl6OiBhA2EiwAuUwWZZsofEYgYnRlObWVwtR8phjxVIsdF7JCD4Z4O8aIKbW46JGwgMfylxoC008QAvD_BwE&gclsrc=aw.ds
[jhv5cmv] (score 3, diepte 1 OP) That’s a good point. In my younger days I could work 20 hours in Walmart boots without pain but now at about 8 they start hurting. I’ve been switching shows back n forth every day, never thought about switching during the day. Thank you!
[jhzjs6m] (score 3, diepte 1) I second the Crocs...and the mid shift change.
"Whatever you do, take care of your shoes"
[jhuxx59] (score 2, diepte 0) Allbirds trail runners. Waterproof, non-slip, and you can wear them outside of a kitchen.
[jhwviab] (score 2, diepte 1) I'm with everyone on this page saying crocs. I go for the bistro pro, it's got an orange insole that's even squishier than the normal crocs foam. If you get those check that the insole is cut the right size and seated properly, last pair I ordered had to be returned,  but once I got them right they are my shit.
Have not tried the normal crocs, scared to downgrade since I started with the pro version,  but seriously  I haven't found another shoe that is as comfortable.  Have not tried birkenstocks though either I know they get a lot of love.
[jhzmwn7] (score 2, diepte 2) Change your socks too!
[jhzoxfe] (score 2, diepte 3) Lol....I almost said it...you're absolutely right
[jhv0ixb] (score 2, diepte 0) I like my birkenstock, remove insert and fully washable. No laces, no grime, just wipe and go.
[jhv5rqj] (score 2, diepte 1 OP) I’ve never worn any kind of crocs so I was kinda wary of them but y’all convinced me. Thanks chef!
[jhv3ayz] (score 2, diepte 0) Birks.
Nuff said.
[jhv4hk2] (score 2, diepte 1 OP) Thank you, even put the link in for me! I’ve been hearing good things about Hokas, One thing I’ve learned as I’m getting older, a quality shoe is definitely worth it. How is the size (fit small or larger)?
[jhv3pg0] (score 2, diepte 0) I’m not a professional chef - but my wife is a surgeon and loves these (the women’s version). Much more comfortable than her usual crocs.

https://www.oofos.com/collections/mens-clogs
[jhv50zp] (score 2, diepte 2) They’re made for runners - post-run recovery - so they are nice gentle on the feet. They have relatively high arches though, so make sure you can return them if they don’t work for your feet
[jhv7x2l] (score 2, diepte 3 OP) I noticed that on the website, which is nice bc I run every morning before work. I don’t really like the run but my husky goes crazy if I don’t lmao
[jhv7541] (score 2, diepte 0) Birks Crack while cleaning and kneeling. So depends on how 'dirty' you getting
[jhv7n7x] (score 2, diepte 1 OP) Compression socks… didn’t know that was thing. Yeah some days my feet are so sweaty the skin comes off. Keen Ptc ok I’ll check those out. Thank you 🫡
[ji1woad] (score 1, diepte 2) The gel/foam gets compressed throughout the day, switching half way through the day should help relieve some of that pain! Would also suggest going for more cushioned shoes as well, such as Hoka. Although you said non-slip and I find my Hokas to be slippery on polished, wet or icy surfaces.
[ji25fgy] (score 1, diepte 3 OP) Huh, I never thought of that. My friend swears by Hokas (for running tho) so I’ve been wanting to try them! It’s not so much I’m afraid of falling as it is non slips are required to entire our kitchen lol I’ll def give them a shot
[jhxfnq5] (score 1, diepte 1) Snibbs, they're a new brand designed by an orthopedic surgeon and a chef. Paired with my custom orthotic inserts they're by far the best shoes I've ever worn. The slip resistance isn't as great as my pair from shoes for crews but it's good enough that I feel confident walking through a greasy kitchen.
[ji0ead7] (score 1, diepte 4) Ya, for for real the one thing I don't like about crocs is they make my feet so sweaty.
[ji0fbka] (score 1, diepte 5) I don't know why they don't have some side vents.
[l7rqfeb] (score 1, diepte 1) My Brooks Running Shoes I can stay on my feet 12 hours and they don't hurt, but my work shoes hurt my feet and my knees after 4 hours
[jhv8108] (score 1, diepte 1 OP) What’s the sizing on those like? I wear an adidas 13 but Nike 14 if that makes sense
[jhvgf77] (score 1, diepte 2) I wear 12 and bought a 12, fit good
[jhvze0a] (score 1, diepte 2) It’s hard to gudge with Birkenstock. I’d recommend you give it a try. And thick sock is your friend
[jhwkep2] (score 1, diepte 2) I wear a 12 and had to cut off the lip on the cork in the front, it was awkward for a few shifts but wore down. I plan on a 13 for the next pair
[jhv138g] (score 1, diepte 0) Birkenstocks are the way to go. My feet and back hurt less than with any other pair of work shoes I've ever owned. Pricey but totally worth it.
[jhv4w5i] (score 1, diepte 1 OP) Ok y’all have convinced me lol
[jhvros3] (score 1, diepte 2) I prefer the whole clog myself, feels safer being completely covered.
Expect a rough few days breaking them in. But they will remember your feet after it's formed like a dream.
[jhvbepe] (score 1, diepte 2) Np. They kind of feel a little tight at first but after breaking them in for a few days they were perfect. They carry them at most Champs Sports so I was able to try on a 9.5 and size 10. I went with the 10.
[jhvhtl5] (score 1, diepte 1) Any chain stores carry those?
[jhvo8tz] (score 1, diepte 2) Champs sports
[jhv4qnr] (score 1, diepte 1 OP) Those look pretty decent and not too pricey. I’ve never worn crocs so I’ve been hesitant on pulling the trigger. Might have to try these out thank you!
[jhv8a3s] (score 1, diepte 4) Nice! Good for you, and good for the husky :) Hope these work for you
[jhv7t37] (score 1, diepte 1 OP) Mostly I’m on the grill but def clean a lot. Is shoe fine with a crack or is done for?
[jhv8bhk] (score 1, diepte 2) The birky Crack is okay until you buy a new pair.  Crocks are the best.  I work in the chucks cause I have a club foot.  The 15 hour days, I pull out the crocks.  It just depends on taste.  Overall the crocks reign Supreme.
[jhwrdkx] (score 1, diepte 2) 👍👍👍
[jhv8kt4] (score 1, diepte 0) Keen all the way.
[jhvb1jz] (score 1, diepte 0) Keen is good, a bit expensive tho
[jhvdsj7] (score 1, diepte 1 OP) Not any more expensive than Birks lol birks are keen seem to be the top two. I’ll prolly try them both, I’ve learned quality footwear is worth the price
[jhvc0e2] (score 1, diepte 0) One of my chefs uses Snibbs and he loves them. They look comfy...
[jhvg1ti] (score 1, diepte 0) Sika clogs are the best in my opinion
[jhvhkq5] (score 1, diepte 0) Birkenstocks, they’re not relatively new as a lot of chefs have these.  First 3 weeks they really need use to break in but the cork soles mold your feet.  Though standing and moving takes a toll during the day, the fact that they’re clogs give easy access to remove for a second to breathe and get relief.
They last long and they don’t cost as much as they used to.  Before they we’re hard and needed to be ordered online direct but now Amazon Carries them.  I swear by them, I’m not the type of chef that needs danskos or any high end chef clogs because they’re built for chefs that don’t really work and are more corporate.

Go order through Amazon, don’t buy birkies which is a newer line, they may be light but they’re not durable, almost equivocal to crock cook shoes..they’re crap

Get Birkenstock classic clogs.  Trust me they’re worth it
Polyeurathane so they repel all hot liquids and easy to clean.  For life of the shoe? I’m going on 13 years for my current pair and they’re still like new.  I broke my last  pair cracking the lip of it when crouching causing the top of my foot to lean too far forward on the top of the shoe.  That lasted 10 years.  Dishwasher safe minus the sole..you’ll never get another pair again
[jhvhodo] (score 1, diepte 0) If you can find some Redwings kitchen line is freaking amazing. Unfortunately they discontinued their kitchen line. I had a pair that stood strong and tall for nearly 15 months before I started getting that bad pain. That wife has to get out of bed to help me get out of the car pain and got a new pair. I've been wanting to experiment with some of the other high end brands but there aren't any brick and morter stores near here. Not buying 150 dollar shoes from a brand I've never tried online. The Emeril brand is good for comfort but only slightly better than walmart for durability. Can also always get the thick leather walmart brand and then put the real nice custom inserts in them.
[jhwuwqw] (score 1, diepte 1) You have seen to many accidents because people WERE wearing their non slips? Explain please.
[jhw2feg] (score 1, diepte 0) Birks are my go to- honestly  though it's a two pair to switch, extra socks, feet up on breaks/ time off regimen. Take extra care of your body at every step all the time
[jhw7asw] (score 1, diepte 0) Dr Scholls inserts makes any non slip shoe 100x better. Don't forget to drink ocean spray fruit drinks to combat gout. Stretching before working out will go miles. Even leg stretching every couple hours during service will go far, and by leg stretches I mean spending 15 or so minutes stretching.
[jhwqfuj] (score 1, diepte 1 OP) I generally do some yoga before and after work 🙏 which dr scholls inserts do you recommend? I have one pair that’s supposed to help with planter fasciitis but feels like my feet slide around in them more
[ji0rfpk] (score 1, diepte 2) I usually go with something heavy duty, usually the most expensive ones. Something that says work, or heavy duty, or extra support.

Anytime I get a flair up of planter fasciitis I get that stretchy thing out with a "ball" on the bottom, and put it around the ball of my foot. Loosen up my shoes all the way, and it makes all the difference.
[jp6wkxv] (score 1, diepte 1) ocean spray fruit drinks? gout?
[jhwoh1j] (score 1, diepte 0) Crocs is okay.. weight just few hundred gramms.. but cannot save you in case if drop something heavy on it..
[jhwpnt3] (score 1, diepte 0) Birkies or blundstones
[jhx34im] (score 1, diepte 0) Super birkis
[jhxg9wk] (score 1, diepte 0) Snibbs, the best brand that I've ever owned. Also, get some custom orthotic inserts. The shoes are $150 and the inserts are going to be pricey, but our livelihoods depend on our feet so we need to take care of them. For inserts I recommend an online company called orthotics.com, you don't need to go through a doctor so the price is much more manageable.
[jhvwvl9] (score -1, diepte 0) I’ll never trust non slips, I’ve seen too many accidents in them. Crocs for life baby

=== THREAD 175ksoi ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2023-10-11  SCORE: 36  REACTIES: 57
TITEL: What shoes are best for serving?
POST (source_id=post):
So my job is doing a nice thing and paying half for any shoes we get from shoes for crews. I have been cycling my Walmart nonslip and some mid tier insoles for the last 2 years. They’re not great but it was what I could afford. Now that I have a chance to actually get a decent pair of shoes; I just want to know what types of shoes some of have used that provide support and can last

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k4g9z6x] (score 40, diepte 0) Anything but the converse style. Trust me. You drop one drink and those shoes are never the same.
[k4gemqd] (score 22, diepte 0) New Balance 626's are pretty solid and they offer some decent insoles as well.

My pair cost around US$100.
[k4gl2bt] (score 18, diepte 0) I switch between my Danskos and Hokas. My feet and legs have never been happier.
[k4ghhpo] (score 16, diepte 0) Make sure you get you get your feet measured before purchasing any shoes.  It makes a huge difference.  Both length and width.
[k4gbfm7] (score 11, diepte 0) I’ve always bought the crocs non slip shoes and those things are so comfy and have lasted me a long time.
[k4gdbru] (score 8, diepte 0) I've tried sooo many different shoes over the years, hate clogs, tried Docs, Vans non-slip and have tried the Birki pro clogs, and these Birkenstock non-slip sneakers are the only rec I can make

 https://www.birkenstock.com/us/bend-natural-leather/bendlow-smoothleather-naturalleather-0-rubber-u_7158.html
[k4ho1pb] (score 7, diepte 1) Hoka makes a slip resistant version of the Bondi 8 called the SR. Would definitely be wearing those if I was serving still
[k4gx4r0] (score 7, diepte 0) Ben tending bar for 9 years. I was pleasantly surprised with some cheap ($70) Dr. Scholls work shoes.
[k4grafk] (score 6, diepte 1) Love my new balance non slips
[k4gfu31] (score 5, diepte 0) I like running shoes!
[k4gc0hu] (score 4, diepte 0) Shoes for crews.🫡

I’m rocking that and a pair of hokas sr if you can get two and rotate
[k4h1eul] (score 4, diepte 0) the only shoes i have been swearing by for years now are adidas nmd. i’m on my 2nd pair since 2020 (patio season definitely wears them out the worst), i dont even need insoles with them after two years of wear and they hold up a long time.
[k4h67ss] (score 4, diepte 0) Sketchers are the comfiest Ive found
[k4h47w8] (score 3, diepte 0) I have brooks addiction walkers 2 they are a literal godsend. Don’t forget when it comes to shoes you absolutely get what you pay for. These were 120 but will be exponentially better than 3x 40$ shoes
[k4g8i2n] (score 2, diepte 0) Right size and width, non slick, comfortable.
[k4i46ju] (score 2, diepte 2) these are the ones i wear! they feel amazing
[k4itv5k] (score 2, diepte 2) My girlfriend has Hokas and swears by these. Best decision she's ever made (well, almost)... lol
[k4ibx4y] (score 2, diepte 1) Yes! Hokas and Danskos. Your feet will never feel better
[k4gsd62] (score 2, diepte 0) I love the clogs. Super supportive.
[k4gxzxx] (score 2, diepte 0) Suede shoes can be quite piquant with a long slow cook and a parsley garnish.
[k4h4z1i] (score 2, diepte 0) Crocs
[k4h5plo] (score 2, diepte 0) I work on a cheaper model of Asics. They're classified as running shoes, but I would never trust them as that. However, they do provide more support and damping that a regular sneaker. They cost me 60 euros and I replace them every 2 years or so. 

A full running shoe is also possible, like the actual 100+ euros stuff. Really depends on your budget. But honestly, the cheaper running shoes do it very well for me.
[k4h69un] (score 2, diepte 0) on clouds
[k4hgk7l] (score 2, diepte 0) What brands are available on Shoes for Crews? In Canada (on Shoes for Crews) you can get Danskos. They're pricey, but they'll last forever.
[k4hsnvx] (score 2, diepte 0) I wear Skechers non slip, they're comfy, durable and tax claimable in my country as they are technically a safety shoe
[k4tcc2t] (score 1, diepte 1) I miss the actual nonslip steel toe converse all stars. Had like 4 pairs and then they stopped making them. They where so good for my feet.
[k4ipcbr] (score 1, diepte 1) Agreed! New Balance are the best.
[k4hm3yc] (score 1, diepte 0) Skechers for work were my go to when i was serving, they lasted me about a year and have comfy foam insoles. They come in different styles too, i like the ones with the elastic instead of having to worry about laces coming untied.
[k4itpco] (score 1, diepte 0) SAS has awesome non slips ! I’ve been using them for a couple months now and about to get another pair. https://www.sasshoes.com/reverie-non-slip-lace-up-shoe/3720.html?dwvar_3720_color=013&cgid=womens-slip_resistant#start=1 these are the ones I have . They rock
[k4iy7ox] (score 1, diepte 0) bro I got a pair of hoka’s. they’re pricey but god are they comfortable
[k4j1v05] (score 1, diepte 0) My orthopedic ASICS are killing it right now.
[k4jjs72] (score 1, diepte 0) Docs are my favorite
[k4roook] (score 1, diepte 0) I have new balances I got from shoes for crews. They are super lightweight, super comfy, and even tho they don’t look waterproof, somehow they are 😂 cost me about 120 but totally worth it. Oh and u don’t slide at all
[k4tyrs3] (score 1, diepte 0) Sketcher black slip ones are great.  Really comfortable
[k4woj7m] (score 1, diepte 0) Hoka
[k51qlgt] (score 1, diepte 0) Danskos or docs
[k71bux9] (score 1, diepte 0) I love my vapormaxes they feel just like socks ! Anything else hurts my feet for a long shift
[lothwe2] (score 1, diepte 0) Hey there! That's awesome your job is covering half the cost of new shoes! I totally get it, dealing with Walmart nonslip shoes and mid-tier insoles can be rough on your feet, especially for 2 years. When it comes to serving, you need something that's comfortable, durable, and provides great support throughout those long shifts. IMO, investing in high-quality shoes specifically designed for standing and walking all day is a game-changer. Check out [these shoes](https://link.tastechocolate.co.uk/disney-shoes), they’re highly rated for their comfort and support, and made to last. Trust me, your feet will thank you!
[k4i5sou] (score 0, diepte 1) Second this. Most comfortable and last the longest.
[k4qawx3] (score 0, diepte 2) Yes!! I have hella flat/overpronated feet and somehow these are the only shoes that don't cause pain. I wear them outside of work and wanna get a second pair, even though they're like $175 😔
[k4npx0u] (score 0, diepte 1) Danskos or Docs for me. Guess I just love the Ds. Read whatever innuendo into that you want
[k4he1p7] (score 0, diepte 0) I got some work shoes from boot barn that were steel toed and lasted almost 2 years.  They were around $100
[k4hjkif] (score 0, diepte 0) On clouds
[k4hojbm] (score 0, diepte 0) Go to an orthopedic shoe store and invest in a good pair of orthotics. Your feet and legs will thank you years down the road
[k4hqedz] (score 0, diepte 0) If u have addidas store near u ..they having 50% off..I just brought sneakers the dr e for $20
[k4ic59o] (score 0, diepte 1) My go to as well…add in some gel inserts and you’ll be comfortable all day!
[k4ig4ce] (score 0, diepte 2) All gel inserts here have arches, they hurt my feet. I have very flat feet. Thick socks are my compromise
[k4hwsfr] (score 0, diepte 0) Nike vapor max procey but soooo comfortable feels like your wearing a sock
[k4ii7ox] (score 0, diepte 0) They were $$$ but I have some nonslip Birkenstock Tokios that have lasted me at least 6ish months so far? And no sign of wearing out. And I wear them 40+ hours a week. I think definitely worth it if you know you find birks comfortable, especially since they don’t really have any padding that will wear out any time soon.
[k4ikp95] (score 0, diepte 0) i never had issues with sketchers. they are great! like $65. i bought crocs because everyone had them and i needed a new pair, wanted them. they're great because they're rubber and they can get wet which is HUGE when working in a restaurant obviously lol. but they SUCK in terms of support. i'm 20 and developed plantar fasciitis and that shit is not fun. it's getting better and i don't think it's a permanent thing unless you have really bad feet and such but it's not fun. sorry rant over. get sketchers if you're looking for a nice pair on the "cheaper" side.
[k4iyesm] (score 0, diepte 0) Walmart
[k4j5gez] (score 0, diepte 0) Hedley and Bennett sk8 hi! Most comfortable shoe I’ve ever worn. They’re pricey and in short supply but damn worth it!
[k4k96fb] (score 0, diepte 0) For dressier shoes, take it from someone who has been doing this for 30+ years, Clarks is the way to go.
[k4kofrg] (score 0, diepte 0) I wear heelys with dr scholls inserts…

No wheels in when my managers are on the floor tho
[k4mx13i] (score 0, diepte 0) Hoka Bondi SR. $195 and worth every penny. The first pair of shoes I've bought that didn't need a break-in period to be comfy.

I used after pay because I couldn't swallow spending that much on one pair of shoes


Im 52 with arthritis and a myriad of spine issues.

My feet don't hurt during or after work or when I get up in the morning since I started wearing my Hokas. Amazing shoes
[k4pa266] (score 0, diepte 0) I wear Snibbs religiously now. Wide toe box and water resistant up to 3 inches. You can get them online at snibbs.com. I’ve never had a more comfortable work shoe.
[k4pkzqx] (score 0, diepte 0) When I went through shoes for crews I used to get the energy II and the Avery. Both of them I needed insoles for. The energy was just super comfy for walking and also added some height so it made it easier to reach taller things. The Avery was easier to clean up spills though. 

My favorite insoles are Fulton insoles. They are mid price but super comfortable and made out of cork so they form to your foot shape.
[k4q5dn2] (score 0, diepte 0) Ecco has some very high quality shoes. Been going on 7 years. I switch pairs every other year. They last long, comfortable, come with a warranty. Spend a little extra and get quality. Those Walmart Chinese shoes ain’t going to feel good.

=== THREAD u9x8od ===
SUBREDDIT: r/bartenders
DATUM: 2022-04-23  SCORE: 246  REACTIES: 57
TITEL: This is why we do it... sometimes it's so hard. My feet are killing me, I'm running around like a chicken with my head cut off, smiling and ready for anything. Here's to the great guests and good times 🍻
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i5ucnif] (score 36, diepte 0) All I can think, is it would take literally one vertical line on both total lines to completely undo reverse everything.
[i5ub44y] (score 25, diepte 0) Can’t believe your name is Bar Night
[i5udw5j] (score 22, diepte 0) Don’t read the name of the patron…
[i5ufqhe] (score 19, diepte 0) Wait so 5 drinks was $79? I get that one was a double, but that still just seems steep 🤷🏼‍♀️ dope of them to tip you so well regardless.
[i5ux48v] (score 19, diepte 3) You charge a bottle price worth of titos for a 2 oz pour...that is fucking highway robbery lol.
[i5um9gc] (score 19, diepte 0) You guys have Squirt as a mixer?!
[i5uimsh] (score 15, diepte 1) You see where it says (2@price) wouldn't that indicate that there was two of those drinks ordered. So 7 drinks, 2 doubles.

What I don't understand is the 2@16.50 = 18.00
[i5udyqj] (score 12, diepte 0) You guys charge 50 cents for ice?
[i5uie2s] (score 12, diepte 1) Rocks pour, I assume.
[i5ugfal] (score 12, diepte 1) I was thinking the same thing. $11 for Titos? I really hope it was like a 3oz pour.
[i5v9tg4] (score 12, diepte 0) Thanks Joshua Patterson
[i5ue21w] (score 11, diepte 1) Nope, just a bigger pour
[i5uxmyy] (score 10, diepte 3) Yeah I looked at this tab and thought it was cheap haha *cries in Bay Area*
[i5uhrwp] (score 8, diepte 0) Bud Light for $6.75? That's nuts. 

Congrats on the tip! We do run around like headless chickens.
[i5utmrv] (score 8, diepte 0) I wish that was why I did it 😂😂 that shit has neverrrrr happened me! Or anyone I know 😂
[i5vgk0w] (score 7, diepte 1) JP's a real one
[i5uvhxb] (score 7, diepte 2) Where I’m at, we charge $16 for 2oz of Tito’s and $19 for a Tito’s martini.
[i5ux75z] (score 7, diepte 1) Probably for "palomas". At least in this area its a popular tequila mixer.
[i5ufpb2] (score 6, diepte 1) Lol damn
[i5uhlm2] (score 6, diepte 0) A rocks pour is only $.50?? Nice!
[i5ur2hv] (score 6, diepte 2) Rocks pour
[i5ui8ir] (score 5, diepte 1) In all fairness, I work at an upscale steakhouse and these prices are still cheap compared to ours. Plus I'm in Nebraska, so it is far from the most expensive drinks around you'll find
[i5ux1ye] (score 5, diepte 2) Yep, the 2@16.50 = 18.00 made me think, too
[i5ux75v] (score 5, diepte 3) My guess is whoever programed in the prices re-used a button, but didn't change the text on the printer.
[i5w1qd1] (score 4, diepte 1) It’s supposed to say Bar Knight 🤺
[i5vmb2r] (score 4, diepte 3) Hell ya. I've worked in a Ritz for a few years now $16 Titos and a $5 up charge for a martini. These people pay $1000 a night or more for a room, they can afford the bar.
[i5uxung] (score 4, diepte 4) I hate it when IT staff don't do their job completely. At our bar, we have four areas and the cashier system only has two of them in the system and they aren't even programmed correctly. One area is mirrored but in the wrong way and the other area is missing tables. I asked my boss to order the authorized person to fix it but my boss didn't even respond. :( If I knew the password, I would do it myself, but I don't have it 😩
Edit: typo
[i5ufqcf] (score 3, diepte 0) What are you gonna do with the extra money?
[i5v1fqk] (score 3, diepte 0) Wellll, FUCK. 

…

Where you work again?
[i5v6jec] (score 3, diepte 0) r/bartipsporn a thing yet?
[i5wc1z3] (score 3, diepte 1) Maybe they were generous? Geeze, what a shitty attitude. Somebody gets a nice tip and you say they don't deserve it.
[i5v9gnf] (score 2, diepte 1) King of the nihilists!
[i5wf0gc] (score 2, diepte 6) When you're working in a hotel bar and you KNOW the patron is a guest at that hotel, what are the cut off limits? Like, are you more lax with them as opposed to a corner bar patron?
[i5wghoy] (score 2, diepte 7) So that's the balancing act you gotta be careful of. There are always guests who feel because they gotta go upstairs they should be able to get black out shit can drunk. But we still gotta play by the same rules and being corporate if someone does get hurt while drunk and it comes down on your head that you over served them it can get really ugly.

But we also always have Safety and security a quick phone call away that if someone just got drunker then they thought we can get up to their room safely. We also have them to cut someone off property wide and lock them in their room or even evict them if it gets too bad. People don't realize day drinking in the Florida sun pool side catches up real fast and real hard.
[i5vyeqk] (score 2, diepte 2) Right what if they just forgot to finish the money sign
[i5utpes] (score 2, diepte 1) Really happy it happened to someone in the culture tho, we work hard you deserve it!!
[i5wdzdr] (score 2, diepte 1) If you think the tip is based on what was poured then you're an idiot. Dude had a good time at the bar and felt generous. Maybe he was crushing on the bartender and wanted to front.

Maybe dude made a few grand today and said fuck it. $600 ain't shit to me. I made this much in fucking dividends this week. Some people are fucking loaded and will throw money at shit daily.
[i5uf49p] (score 1, diepte 1) i kept thinking bar night as in karaoke night until i realized it more likely just means PM bar lol
[i5wb7vk] (score 1, diepte 4) Our cheapest steak is $65; goes all the way up to $255. I concur.
[i5wd5vf] (score 1, diepte 5) That's what I'm talking about. I work the lobby bar which is actually the best money spot because we catch all the big groups. You give me some execs or sales people with Spending accounts and drinking problems, ill have them drinking high end whiskey and tequila real quick.
[i5wkd3w] (score 1, diepte 2) NYC bartender here. We charge $12.50 for a 1.5oz pour of Tito’s. The well drinks (smirnoff for the vodka) is $10.
[i5vt84k] (score 1, diepte 2) I think I figured it out. 16.50 is the original 9 indicated by the 18 for 2, but also shows the 7.50 upcharge that is then split into another line item below. It looks stupid as hell and would confuse most patrons, but the math kind of does check out in a weird way. Or maybe they don't fix it because it makes people think they're getting a deal or putting one over on the establishment.
[i5w246v] (score 1, diepte 2) Yeah but the line below it shows a $7.50 up charge for doubles x 2. So the well drinks are still 8.25 a price which is kinda pricey I’d say. + wherever that extra 1.50 came from to make it 18.00.
[i5wdc2c] (score 1, diepte 1) Sounds about right. My bar is priced similarly to SlimJim814's. $17 will get you 1.5oz of Titos. So a double would be nearly half of that bill.
[i5w1f4x] (score 1, diepte 1) This was exactly my first question haha
[i5wkhrl] (score 1, diepte 1) They’re charging for a rocks *pour,* not for the rocks. At many bars, when you order a drink on the rocks, you get like a half ounce more.

Usually shots are 1oz, a standard pour is 1.5oz, a rocks pour is 2oz, and a double is 3oz. But this varies based on local standards and how your bar owners have priced things out.
[i5wdq7p] (score 1, diepte 1) You can’t teach kindness and personality. And that’s what gets you this kind of tip.
[i5wgqjz] (score 1, diepte 2) That and a wealthy customer. I’ve been nice and personable many times all while getting a $5 tip on a $100 bill
[i5whvlb] (score 1, diepte 0) For the money? You're right, I definitely do it for the money.
[i5wdfvv] (score 0, diepte 1) LOL I fucking love when guests say this ignorant shit to me. It's common, don't worry.

Edit: Why you mad? [Ignorant: lacking knowledge, information, or awareness about a particular thing.](https://www.merriam-webster.com/dictionary/ignorant)
But now you know.
[i5v2r21] (score -1, diepte 2) r/whoosh
[i5uq9c3] (score -1, diepte 0) you charge for ice but not mixers/tonics?
[i5wekq8] (score -1, diepte 1) Hold on... let's use your logic for one second. Do you look at that receipt and think, "This guy drank 2 drinks with no ice. Two with ice."

That's your take? That he drank a double well and tonic with no ice?

Bro. Use your fucking brain for a second lol. Rocks pours are upcharges cuz they're bigger pours. Click the titos button and that's 1.5oz (usually), hit the rocks and that's 2oz. Hit double and that's probably 3oz. And, no, those prices will not line up and you can get better deals with a rocks pour but if you're worried about shit like that you're just not gonna be a concern to the bartender for long. 

Anyway, that's what rocks means.
[i5vjcev] (score -2, diepte 0) You guys charge 50 cents for rocks?
[i5wd0xk] (score -2, diepte 2) Whatever.
[i5uqct4] (score -4, diepte 1) also, you charge for fucking ice?
[i5w9pq3] (score -5, diepte 0) $500 tip on a $80 bill…?

More money than sense some people. 

There is no way is just emptying bottles worth that sort of tip, I don’t care what anyone says.

=== THREAD 1lvz0oe ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-07-10  SCORE: 9  REACTIES: 57
TITEL: Steel toe shoes are killing my feet
POST (source_id=post):
I’m really shocked that I haven’t seen nobody talk about how bad the steel toe shoes hurt their feet. When I tell yall I’m limping because my shoes hurt my feet so bad. I have to soak in Epsom salt almost every night and it’ll sooth the pain but of course the next day my feet hurt again because I’m back at work lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n2a3o3r] (score 15, diepte 0) I think you’re wearing the incorrect size shoes
[n2a6m39] (score 12, diepte 2) Should make sure it’s wide also !
[n2a6s9s] (score 4, diepte 0) Shouldn't you have composite toe shoes?  

Beyond the semantics of safety shoe names, if you're getting ingrown toenails, or your feet hurt, your shoes are the wrong size, or you bought shitty shoes instead of utilizing the maximum from the shoe credit.  

You stand on your feet in these shoes for 10-12 hours a day.  Get quality boots from a workboot company you've heard of, not some unpronounceable chinese shoes.
[n2a7d2w] (score 4, diepte 0) Fuck safety shoes!
[n2aioht] (score 3, diepte 2) I always go. I have a size up and if they offer a wide, I get the wide option. If for some reason, the shoe is excessively roomy, I can put an insole in. Also make sure you don’t tie your shoes super super tight. It will reduce the blood flow to your feet and make them hurt worse.
[n2aab41] (score 3, diepte 1 OP) I actually get my shoes from Zappos, where Amazon suggest we order them from so I’m confused at the “ unpronounceable Chinese shoes “ comment. And I order my regular size shoe that I would normally order and they are just uncomfortable as hell so chill out lol
[n2acgly] (score 3, diepte 2) A lot of AAs buy these generic steel toe shoes … I think everyone knows what I’m taking about- they were originally called Just So So Steel Toes or something like that and now a lot of copy cats. They are cheap and they all have the same design with holes woven through the bottom of the rubber soles. Anyway, I think most of us are just so used to these shoes and how they became trendy for some reason that we assume when someone mentions “steel toe” they bought these shoes that their idiot friends recommended.
[n2afjnr] (score 3, diepte 3) Just SoSo shoes were actually banned a few years back. They are steel toe, but they are not ASTM rated for crush, only cut.  Someone lost half their foot, and they talked about it at Standup, and threw it on the acid feed TVs....
[n2avte7] (score 3, diepte 3) Amazon also doesn't consider these compliant for the safety shoes policy.
[n2a6x9u] (score 3, diepte 0) These shoes has ended up fucking up both of my feet slightly less ever since I got myself steel-toe socks from Wrangler.
[n2ac90r] (score 3, diepte 0) They suck but i second what others say! Wide fit and size up at least half a size. My dogs were not having it when i first started 😭
[n2a5ex4] (score 2, diepte 1 OP) I ordered a new pair, a half of size up😬 hope that helps me lmao
[n2aagzi] (score 2, diepte 1 OP) Metal free sounds so much more comfortable lol . Ima have to give these a try!
[n2ac6jp] (score 2, diepte 0) Policy changed recently. No steel toed shoes now, composite only

I have the TimberlandPro Sawhorse boots and they're pretty hard to beat. Had em when I was on shipdock running around chasing CPTs and a tote runner in pick. They're great for TOM too
[n2ad7u0] (score 2, diepte 0) https://preview.redd.it/ku2zrijbbybf1.jpeg?width=1284&format=pjpg&auto=webp&s=a45f1a3b9d8d2aac14f5fc117088352be381fa62

Just So So are the shit
[n2avlb1] (score 2, diepte 2) These technically don't meet the requirements for safety shoes that Amazon has, but i often see people wearing them. If someone sees them and 100% follows policy, you will have a problem.
[n2baw81] (score 2, diepte 1) They banned these from our site
[n2aftx0] (score 2, diepte 0) Insoles yo. That makes a world of difference!
[n2aj90m] (score 2, diepte 0) Just quit
[n2at1s2] (score 2, diepte 0) There's posts pretty regularly about how shit the shoes are ...I mean just do a quick search, there's tons of them all filled with recommendations.
[n2bgarf] (score 2, diepte 0) I sprung for keens out of pocket at a work wear store where I was able to try them on and got a size bigger, and used the Zappos credit for compression socks. Highly recommended going for over 2 years now.
[n2a13x7] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[n2ajl2v] (score 1, diepte 2) You get free inserts from Zappos so get them and put them in there. Also that’ll help.
[n2cl9mg] (score 1, diepte 3) Can you link these? I keep hearing this but never see it promoted, and I'll take some free insoles. :)
[n2dsu5p] (score 1, diepte 4) Just go to your Zeppo account and type in inserts
[nlaiocj] (score 1, diepte 2) Funny laughing 😆
[n2a49e0] (score 1, diepte 0) Yeah,recently, I have noticed I have a bad infection on my big toe on my dominant foot from kicking so many brakes on cages that won't lock down with my steel toe shoes...I stopped kicking the brakes and just bend down and use my hand now until my toe recovers....
[n2a5mwv] (score 1, diepte 1 OP) Omg I hope that gets better for you😭 my left foot is literally swollen and bruised😭 I ordered a new pair of steel toes but I’m staying away from Zappos cus those shoes aren’t good in my opinion lol
[n2agjwt] (score 1, diepte 1) 😂
[n2aay0u] (score 1, diepte 1 OP) I agree! 😭
[n2an678] (score 1, diepte 2) While they can be kinda annoying if you get a good pair that is comfy they're a lifesaver. Also you do NOT want an accident without safety shoes at Amazon. I had a pair of hiking boots that look like steel toes and got away with wearing them for momths. Then one night I dropped a really heavy item on my foot and nearly broke my toes and I had to play it off like nothing happened cuz I would get in trouble for not having safety shoes. 

Having been at Amazon for 3yrs now I have extra pairs that I genuinely wear to go out of my house for concerts, hiking, or just day to day. If you like boots check out the timberland pro sawhorse boots. I love them even outside of work. Most of the timberland shoes are honestly pretty good. You just need to get the right ones for you and comfy insoles.
[n2a9nal] (score 1, diepte 0) You can also get metal free ones they are lighter. lots of people wear Reebok metal free only green label is required on them to show that it can be worn at work. You can check other brands too

https://preview.redd.it/ijz1tauh7ybf1.jpeg?width=1132&format=pjpg&auto=webp&s=27c2ca4ffb40edf344eae81631d06ad68c627bfb
[n2abyyv] (score 1, diepte 0) You mean the composite toes? Yeah I don’t like them, and haven’t for 5 years. But you shouldn’t have steel toes- I know some who do and prefer them and just take them off every time they go through the X-ray, but that’s too much for me
[n2acjhe] (score 1, diepte 1 OP) This whole time I’ve been calling them steel toes but I meant composite😭 they feel like steel on my feet!!😂 very uncomfortable regardless. I wish we didn’t have to wear them
[n2act38] (score 1, diepte 1 OP) Noted. I actually just ordered a pair off of Amazon and I sized up 🫩 felt like my feet was going to fall off lol
[n2adm3d] (score 1, diepte 2) I feel you🥲 i had blisters and my feet felt on fire with them damn shoes. Have to find a brand that’s sorta comfortable for your feet.
[n2adxet] (score 1, diepte 3 OP) Please don’t get me started on the blisters🥲 and what makes it even worse is I waterspider!! I hope the ones I ordered yesterday I doable. My left foot is literally swollen and hurt so bad.
[n2af5b2] (score 1, diepte 4) I recommend KT tape for the swelling or like an ankle wrap something like that and some shoes with ankle support for sure
[n2adiw5] (score 1, diepte 1 OP) These are the ones I literally just ordered!! I did a half size up as well. I’m hoping they work better for me
[n2bd3oz] (score 1, diepte 3) what dobt they meet? they're ASTM rated, not sure what the policy states exactly
[n2aecht] (score 1, diepte 0) Have you tried tying them a little lower? I got some safety shoes that were just barely too small and they kept rubbing against my ankles, but doing that mostly fixed it. If it's not the size though, you might want to invest in some better insoles.
[n2aedmi] (score 1, diepte 0) I got a pair of Larnmern steel toe shoes off the regular Amazon site and they are really comfortable. There's a nice range of styles that run between $35 and $45. They're super light weight and sometimes I even slip them on on my days off. I got one of the slip on loafer styles and I recommend them to everyone who complains about not being able to find  a comfy pair.
[n2afeyj] (score 1, diepte 0) Get o e size bigger
[n2ahb9j] (score 1, diepte 0) Go to a shoe store like red wings and get fitted properly. Most people automatically order wide shoes because they think it will be more comfortable, but if you don’t have wide feet that the shoe doesn’t support the foot properly and you can get pain
[n2aikmz] (score 1, diepte 0) Mine are comfortable 😂I be doing 12 hours and my feet don’t hurt
[n2ao4hd] (score 1, diepte 0) Composite toe shoes, go up half a size, wear compression socks under either cotton or wool socks. Or get a pair of shoes that just look like safety shoes 🤫 unless you’re on the PIT or waterspidering for the PITs.
[n2aq4mf] (score 1, diepte 0) it took me forever to find a comfortable fit. I have wide feet and women’s wide are not wide enough and men’s normal width are actually the same width as a woman’s wide. I ended up going to a men’s wide shoe which the wide is EE wide, which is larger than a typical woman’s wide shoe. I also order a half size up. Conversion for women’s to men’s sizes… men’s sizes are 1.5 sizes smaller than a woman’s shoe sizing.

That combination has saved my feet. Before, I ended up actually losing my big toenail because of the rubbing in the shoe and the wide, not being wide enough, was giving me blisters all over my toes and rubbing the side of my feet, causing extreme pain. I ended up going with Keens, mens ee-wide, 1/2 size larger. 

I have probably tried close to every single brand of shoes that are approved by Amazon safety from Zappos and this is finally what I settled with. The cushioning inside isn’t great so I’ve swapped my insoles as well.
[n2avzty] (score 1, diepte 0) I've been wearing these zappos.com safety shoes for almost 6 years now. As long as they are the proper fit with good insoles, they are like any other shoes I've worn.
[n2b3ymn] (score 1, diepte 0) I've never been able to find a pair of safety shoes that are comfortable and don't hurt my feet. At this point I've just accepted that my feet will always be in varying degrees of pain 😭
[n2bbn1y] (score 1, diepte 0) I got plantar fasciitis wearing the damn Amazon shoes last year
[niuivwm] (score 1, diepte 1) Good move for those with cloven hooves.
[n2c0qoh] (score 1, diepte 0) You shouldn’t be wearing steel toe shoes in the first place, we are suppose to wear composite toe shoes. Also, if they are hurting your feet you got the wrong size; if you got them in the last 30 days call Zappos and ask for an exchange
[n2caijn] (score 1, diepte 0) You're definitely wearing the wrong size steel toe. I wear them all the time. And they shouldn't your feet at all the ones I have are just as comfortable as regular shoes.
[n2cfeg9] (score 1, diepte 1 OP) good for you lmao but I order the size I would order in my regular shoes so I don’t see how that’s the wrong size? I did order my new ones in a half size up so maybe that’ll help.
[n2cfyov] (score 1, diepte 2) Maybe the wrong shoe then. I order my same size as well. I get the Reebok RB4041 and they feel exactly like my tennis shoes. Super comfortable. If you're spending like $30-40 then im sire those are super uncomfortable. But i also don't know what you ordered or the shape of your feet.
[n2ciy1l] (score 1, diepte 3 OP) I get them off of Zappos they be $80+ I had the new balance ones.
[n2cl5op] (score 1, diepte 4) I haven't tried the NBs but i got them off zappis as well. The Reeboks are awesome. It's the only one i order now.
[n2cf02v] (score 1, diepte 0) Superfeet insoles are a lifesaver
[n2d938t] (score 1, diepte 0) Hey pal go seek your on site medical person. They should be able to get the OSHA hard toe covers. Most of the cleaning crews have them. They are like rubber slippers with carbon fiber toe shells. 

Wear boots when they come in, but limping around is your own fault. Its Amazon's fault for not telling you about what is allowed. 

Also please go see a professional cobbler at some point in your life. I have 6e width feet. All my boots are custom made.
[n2iswd3] (score 1, diepte 0) Well you should be wearing composite toes which are more like regular shoes with a little extra weight.
[n3joaxr] (score 1, diepte 0) https://medium.com/@timilawal26/8-must-have-products-for-people-who-stand-all-day-say-goodbye-to-sore-feet-bfd910ff89a6
[nlaimrb] (score 1, diepte 0) I get blisters on my feet and they be hurting even the nails crunched up or diff color I’m dead lol
[ntpzke8] (score 1, diepte 0) I got doctor note to wear steal flaps on top of my regular shoes

