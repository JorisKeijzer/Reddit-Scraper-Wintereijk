# Label-batch batch_0274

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
Schrijf het resultaat naar `batch_0274.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 3sa6os, 11a4kcd, 1lxaa97, 1th7xr7).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3sa6os ===
SUBREDDIT: r/running
DATUM: 2015-11-10  SCORE: 7  REACTIES: 46
TITEL: Bought shoes at Fleet Feet. The entire experience was confusing.
POST (source_id=post):
My first pair of running shoes hit 400 miles. Time for a new pair. Pretty big moment for me.

I went to fleet feet. I told him I've been working on my posture and stride for months but cannot get rid of my heel strike. He put "diagnostic" shoes on me that he called racing flats and had me run on the treadmill. Holy crap, no heal striking at all. I was up on the balls of my feet almost like a sprint. Seems my old Air Peg 31s had a 14mm drop. Hard not to heel strike running in high heels.

The flats were light and comfortable. They felt very natural. Sweet, I'll take a pair. Guess not, they were just for diagnostic use. He says the footage shoes that I'm tight roping and have mild pronation. I honestly think some of it was due to the fact that I haven't been on a treadmill in 15 years and spent much of the time trying to stay in the middle and not walk off the side.

He put me in support shoes. I ended up liking the Brooks Transcend. I actually really liked the Transcend 2, but I told the dude my budget was $125, or a max of $150 if it was really worth it. And he puts on a pair at $170... dick. But all of the shoes he had me try on were big, bulk, and heavy. Why weren't they like those racing flats I tried on? And why does mild pronation and tight roping require extra padding,bulk, and weight?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cwved5b] (score 26, diepte 0) 1) You should be asking the shoe guy these questions.

2) Get the shoes that feel best to you. Don't worry about the structure and numbers.

3) FYI: Racing flats are fun, but they're not designed for pounding out the miles. They have little padding or durability. That's probably why he was putting you in something heavier as a trainer.
[cwvkf8p] (score 12, diepte 4) Sounds like he put you in the right shoes then.
[cwvk4lr] (score 9, diepte 0) Cexshun,

Happy to see that you are interested in the performance aspects of your running shoes, and working on making yourself a better runner. You are correct that it is hard not to heel strike in a shoe with a 14mm drop, although transitioning immediately to a racing flat may cause some soreness and injury you are not prepared for.  

Like milehighmischief pointed out, racing flats are not designed to last a lot of miles like the Transcend or even the Pegasus that you previously had. Although, if you are working on your running form, I would recommend finding a pair of lightweight, low drop shoes that you like and adding them to your shoe rotation. This way you can get used to that type of shoe with a lower likelihood of injury.

Pronation doesn’t necessarily require the added bulk. The Transcend is heavier than shoes like the Pegasus and even the Lunarglide, and it also tends to last longer. There are lightweight, mild-stability shoes that sound like they might be an option for you.

You can also try a pair of neutral shoes with a pair of insoles to minimize the stress that over-pronation will put on your foot, without adding any bulk.
[cwvkqdd] (score 6, diepte 2) One of our product team members offered to give you his email if you have any further questions. PM us if you'd like.
[cwvk5tc] (score 4, diepte 3 OP) I ran in them and they were incredible. After 2 miles with no knee pain, I was happy. At 4 miles, I said screw 6, let's go for more! At 7, I had some knee discomfort. At 8, I knew I over did it and finished up at 8.5.
[cww12jr] (score 4, diepte 4) So then what's the issue exactly?
[cwvkfc3] (score 4, diepte 1 OP) Funny, I was actually in one of the Chicago locations for this transaction.

Thanks for explaining everything! This is what I was looking for when talking with the sales guy. Really nice guy, but it felt that his answers were a little canned and I kind of felt like he was throwing buzzwords at me. I'd ask a follow up question and the look on his face gave the impression that I had gone off script and he was uncomfortable going into more detail.
[cwvju2i] (score 3, diepte 2) All that padding is why your knees felt incredible ;)
[cwvkhtc] (score 3, diepte 5 OP) Yeah, I tend to trust the experts. I just like a little reassurance from the person, whether it's my doctor or my shoe salesman, on *why* the prescribed course of action will be beneficial.
[cwvu63j] (score 3, diepte 2) My fleet feet franchise gives me a 15 dollar credit for every $150 in purchases (cumulative).  So it's *kinda* like a 10% discount.  A nice little incentive to shop locally (hey, it's locally owned anyway, if franchised).   You may ask if yours has a similar program.
[cwvui9r] (score 3, diepte 3 OP) They do.
[cwvtszk] (score 3, diepte 1) If you're at a store where someone spends time helping you, etc it's scum to not buy shoes there unless you really can't find anything imo
[cwvni7n] (score 3, diepte 4) Not sure where this guy got his info, but the **most** expensive Hoka shoe is the Conquest which is $170 at regular price. Many runners report getting 800+ miles out of a shoe like this which has long term benefits no matter how casual you are.

I'm not saying you totally missed out by not trying Hokas, but maybe you can keep it in mind for the next time. Although surprising light it's certainly a very different feel from a lightweight racing type flat, that's for sure.
[cwvjw7q] (score 3, diepte 1 OP) Nike Air Pegasus sold to me at the Nike store without a gait analysis. They were great when i was over striding. They sucked when I fixed my stride.
[cww6vz0] (score 3, diepte 1 OP) That's what my wife does. And since we each have a $15 credit, we'll probably head in for some long sleeve base layers as it's starting to get cold.
[cwve8uj] (score 2, diepte 0) If he's right about your form, the shoes he had you try on might be better for longer distances -- the light ones may be comfortable for short stints, but might not be good for more than a mile or two. It's the same idea behind bike saddles -- just because something feels good for the first 15 minutes doesn't mean it's going to feel good halfway through your long distance.

More importantly, though, if you don't like the options in the price range he gave you, the shoes all felt "big, bulk and heavy," and you don't think he's right about your form anyway, why buy a pair (from there, specifically, at that time, with that dude)?
[cwvesvk] (score 2, diepte 1 OP) I liked the options. They felt a little weird, but he said since I've never had support shoes that it would take a few runs to get used to them. The 4 pairs I tried on were Lunarglides, Transcend, Transcend 2, and Glide 9s. The Glide 9 were the most comfortable, but they felt very jarring. Each stride, I could feel the shock up my calf and into my knee.

I don't disagree with his assessment of my stride. He showed me the video. The tight roping was very apparent, I just wonder if the treadmill made it more pronounced.

Why did I buy right then at that time? The Air Pegs were completely worn out and causing major knee problems. I had to cut my runs down from 4 times per week to 3 times per week to give my knees time to recover.

I did go out with the Transcends last night. My knees felt incredible. I didn't want to stop running and cranked out 8.5 miles when I was only planning on doing 6. And looking at the bottom of the shoe after that first run, the dirt pattern is showing that I am forefoot striking now. So I'm not unhappy with them. I just didn't know why I need all of this padding which adds to the bulk of the shoe.
[cwvezg8] (score 2, diepte 1 OP) I did ask the sales guy. He was very friendly and seems like a good dude, but I didn't feel like he answered my questions adequately and left me still wondering about the shoes. Unfortunately, I put off replacing my Pegs for too long and needed new shoes that day due to knee problems.
[cwvjvpo] (score 2, diepte 2) >  I put off replacing my Pegs for too long and needed new shoes that day due to knee problems.

Fleet Feet has a 30-day return policy. You can run in them and return them if something doesn't feel right. You're not required to stick with that purchase.
[cwvexf0] (score 2, diepte 1 OP) They were $160 and on sale for $112. Even at an online discount shop, shipping seems to even it out. I do need a second pair of support shoes though. I'll probably get those online if I can figure out which other pair I want.
[cwvf6wz] (score 2, diepte 2) If you buy from a big retailer you will almost never pay shipping. Just grab a coupon and save extra by grabbing last years version. I go through a pair of shoes a month - I would go broke if I was paying full price.

I fully support local stores btw, but there is no reason to buy something at 2x the price. If they do something like fit me I will buy the shoes they put me in, but after that I'm not coming back unless it's at least on sale or I have a gift certificate.
[cwvouad] (score 2, diepte 1) To say that pronation is going to *require* a stability type shoe is simply not true. **Overpronation** is usually why stability is recommended and even then many who are considered this foot type still run just fine (or possibly better) without stability features.
[cwvrx6a] (score 2, diepte 2) Agreed. I'm one of the folks who genuinely needs stability or motion control (damn it, anyway), but I see countless people in every race I run in much more neutral shoes in spite of their obvious, visible overpronation. If someone is to the point of running races, I presume they've dialed in their choices pretty well, so I can only likewise presume these shoes are working well for them.
[cww6php] (score 2, diepte 0) Fleet Feet is great for finding your "shoe." Thank them, pay them full retail price, and enjoy your shoes. In 6-12 months when you need new shoes, order the same model online.
[cwvjjcw] (score 1, diepte 2) >  I just didn't know why I need all of this padding which adds to the bulk of the shoe.
  
  After the minimalist craze, a lot of runners realized that running in cushioned shoes actually feels pretty nice.  I think that's one of the main reasons why Hokas have become so popular lately.  
  
  If you're in need of a second pair of shoes though maybe go back and see if you can try on a few pairs of flats similar to the diagnostic ones they gave you.  Go easy in them for a while and wear them for short runs, they'll work your leg muscles differently than the cushioned stability shoes do - especially if they move you to a midfoot strike.  But over time they should make you a stronger and more robust runner.  I would also say that if you're midfoot striking you don't need to worry about pronation as much, not to mention most stability shoes work to control the foot roll at heel strike, making them ineffective for midfoot striking.  
  
  One shoe you might consider as an alternative to flats is the Brooks Pure Cadence.  I've been running in those for about a year now, and I really like them.  Like flats they have a lower heel drop and good ground feel, they're relatively light weight (although a bit heavier than a racing flat), but have a bit more cushioning than the typical flat.  They're also stability shoes, which you might appreciate.
[cwwp1o0] (score 1, diepte 3 OP) So if I run concrete exclusively, need support and cushioning to help with the knees, would the Hoka Constant be a shoe to look into? On sale at runningwarehouse.com for $100 seems like a good deal.
[cwxvjkn] (score 1, diepte 4) no clue, I don't run in Hokas.  They're too tight in the toe box for me.
[cwvufpq] (score 1, diepte 3) > Fleet Feet

They have a 60 day return policy:

https://www.fleetfeetsports.com/happy-fit-guarantee
[cwvugvw] (score 1, diepte 4) Wut? SOB, they always told me it was 30.
[cwvef27] (score 1, diepte 0) I am not an expert on shoe features by any means, but I can tell you that pronation is going to require more shoe to stabilise, they actually put pillars in the sides to prevent you from rolling. Additionally, there is a big difference in doing a diagnostic and running miles. It feels pretty good to run 200m barefoot as well, but if I went out and did it for 6 miles my feet would be fried. 

Anyway, I hope you like your shoes. If you do:

https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=brooks+transcend&tbm=shop

Then check www.retailmenot.com. Congratulations, you have just saved $100.
[cwvxx2t] (score 1, diepte 2) If you read the rest of the chain you would see that I agree.
[cwvfe8k] (score 1, diepte 1 OP) Huh. I see the Fleet Feet I went to is an authorized dealer for Hokas. I wonder why he didn't bring out a pair.
[cwvfpy9] (score 1, diepte 3 OP) Ahh, that's a bit much for casual 20-30 miles per week.
[cwvg901] (score 1, diepte 2) Probably because they're expensive and not for overpronation... BUT, I'm allegedly an overpronater too and I love mine.  The difference for me is amazing, coming from Asics Kayanos which always made me feel like I was running on the sides of my feet.  Plus all the pillowy softness and weight of the shoe never felt good to me.  

Anyways, runningwarehouse.com has a bunch of different Hokas on sale for $100 or less.  Free 2 day shipping and free returns.  Worth a looksee at least.
[cwvfq43] (score 1, diepte 0) Look for the same models on the clearance racks, you'll save a ton of money. 

Shoes should feel comfortable from the start. You shouldn't need to get used to a modern shoe. Whenever a sales person tells me I'll "get used to" it, I thank them and walk out.
[cwvjoyu] (score 1, diepte 0) This sounds surprisingly similar to my recent experience. What were your first pair? Were they support shoes as well?
[cwvng2c] (score 1, diepte 0) I midfoot strike in peg 31s. I think heel-toe drop is the most overated metric that there is.
[cwvoh9c] (score 1, diepte 0) I'm never going to suggest getting your shoes anywhere but a local running store with a knowledgeable staff. However, depending on the store (and the employee) you will have different experiences and sometimes you have to adjust accordingly or maybe even seek another opinion.

The first thing to note is that most people run differently on a treadmill than elsewhere. I'm generally not a huge fan of relying on it completely for gait analysis even though this is very common. As far as recommending the Transcend 2? Makes sense, the heel drop is 8" which is a little more ideal for a midfoot strike. It's actually not as bulky as many other stability shoes and the cushion will protect you and hold up much, much better than a racing flat type. It's classified as "stability" but it's not posted with an extra rigid material below your medial arch like most shoes of this category which means it should not over-correct even a more neutral foot strike. However, I agree that it's rude of this guy to ignore your budget. There are tons of great shoes around $120 and even more options $150 or under that may have worked just as well for you. He probably high-fived his coworkers after you left for selling a $170 shoe to someone who didn't want to spend that much. Good news is that the shoe *is* working for you and hopefully the price is worth it in the long run.

However, I also want to mention that controlling pronation generally seems more necessary the heavier you heel strike. If you were able to run in the Pegasus (which does not stabilize much even compared to other neutral shoes) with a significant heel strike I'd be surprised if you truly need a stability shoe at all, although it certainly could vary. I'm also not sure what is supposed to be meant by "tight roping". Your feet are supposed to land one foot in front of the other, that's your body's natural geometry and also how you maintain your balance.

My advice is always use your history with shoes first and combine that with the advice of the shoe person. In this case, you were seeking something different from the Pegasus so I think your selection is just fine, especially since you've had success running in them already.

Edit: Just saw you got them for $112 in which case I think you got a great option for your price range.
[cwvoyxn] (score 1, diepte 1 OP) Actually, I told him no on the Transcend 2 and stated a firm $150 max. He came back with Transcend 1, which was $160 and on sale for $112. Those are what I went with. They weren't as cushioned as the T2s, but the T2s weren't worth an extra $50 for me.

Tight roping(his term) was exactly that, 1 foot in front of the either like I was trying to run on a balance beam. I'm pigeon toed, so that may exaggerate the motion?
[cwvpq0i] (score 1, diepte 2) Sorry, I missed that you mentioned the sale Transcend in another post. I think you got a better value than getting a regular priced $120 shoe for sure.

What he labelled "tight roping" is what I might call "running how a normal person is supposed to run".
[cwvpaea] (score 1, diepte 0) Why do you want to get rid of your heel strike?
[cwvsh1p] (score 1, diepte 0) FFS people are so strange about shoes these days. Go to Fleet Feet and try on several shoes. Then buy the ones that are the most comfortable for you. Then go run. Easy peasy Japanesey.

(Commence downvoting, but it is absolutely true.)
[cwvvstf] (score 1, diepte 0) I had an awful experience at my local FleetFeet:

I went asking for a pair of Newtons, because my brother speaks highly of them, but only if I also got a second pair of cushioned shoes. After a barefoot walk and very subjective tests, I was shown Hokas and Kinvaras, but decided for a Brooks Pure Something and the Newton Gravity. As luck would have it they did not have the Brooks in a color I liked, but they told me that they would order them from their other store and that they would be available the next day for in-store pickup, so I paid for the Newtons and left.

I returned the next day, and there was a different crew who had no idea of the situation, so the manager called the other store and was told that the person in charge of the delivery did not show up for work and took the shoes home with him/her, but that next day the Brooks would be ready.

I went back 2 more times, left empty handed and have been out of town for the last month, so I will be returning the Newtons once I get back in a couple of weeks.

Why? Because several days after my last failed trip to FF, I bought a pair of Altras from Amazon; got them in a couple of days at the hotel's front desk and in the exact color I liked.
[cww1ajk] (score 1, diepte 0) This is why I hate Fleet Feet... every foot type seems to need the premium 150-180 dollar trainer.  There are TONS of shoes that cost 110-120 bucks that do the exact same freaking thing as the Transcend.

Mild pronation and "tight roping" (wtf is that? edit: I see you explained it, I still fail to see how this is a problem in any way) does NOT require extra padding, bulk, and weight.  If you liked the feel of the racing flat, there are plenty of lighter weight trainers that will provide a similar feel but adequate padding/pronation control if that's what you need.  (Saucony Mirage, New Balance 870, Brooks Pure Cadence, Asics DS Trainer all come to mind... there are many more).  None of those shoes cost more than 120, by the way.

Sorry you got kinda screwed.  Edit again: I see you ended up with a discounted pair for 112... but still, the fact he even brought out the Transcend 2 shows where his mind was.
[cwvfj5m] (score -3, diepte 2) Because most Hoka's are $180+.
[cwvf786] (score -4, diepte 0) Just get Hokas, it's the best of both worlds.  Low drop, tons of cushion and still lightweight.

=== THREAD 11a4kcd ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2023-02-23  SCORE: 13  REACTIES: 46
TITEL: Faster Shoes for Wider Feet
POST (source_id=post):
I'm one of those runners cursed with unfashionably wide feet. I've only recently found a regular trainer that fits me perfectly (The Altra Torrin in Wide). Before then I've ran in wider Hokas, Sauconys, Nikes. I've gotten away with using regular size up tempo shoes that were a little tight, occasionally managed to find some tempo shoes in a wider fit. 

I'm wondering about getting a race day shoe, but no companies make racers in a wider fit. I just bought a pair of wide fitting Saucony Speeds that I am looking forward to running with, but the Pros are not available in wide. 

Are there any other shoes people would suggest?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j9pveyl] (score 16, diepte 0) The Altra Escalante is so much lighter than the Torin and I feel like I get more energy return. Worth at least checking it out in a store.
[j9q7w97] (score 11, diepte 0) The New Balance Supercomp Elite now comes in a 2E, that’s NB’s current top carbon racing shoe. That’d probably be your best bet
[j9pqjtx] (score 8, diepte 0) This is probably the best resource on the topic!

https://believeintherun.com/best-wide-foot-plated-running-shoes/
[j9q4tug] (score 8, diepte 1) The altra escalate racing edition is even lighter. Lovely shoes
[j9q75lp] (score 6, diepte 1) Would be cool if they updated this to add the Altra Vanish Carbon to see how it stacks up! Probably another good option to throw by people.
[j9qln33] (score 6, diepte 2) I have them, and ran a full in them, but it is not in line with modern super shoes interms of energy return. I regularly run in speeds, and would say they are at least plated, compared to the flat, un plated escalantes. Not to say I don't like those shoes they were my go to before the speeds, but in the quest for affordable plated shoes, in landed there, and have been happy. 

The speeds in wide might be one of the few options, other than maybe the plated hokas, but those aren't regarded highly from what I can tell.
[j9pvgtv] (score 4, diepte 0) Hobbit footed runner here. I cannot fit into any normal width shoes and have run some ok times. 19 5k 89 1/2. 

Brooks launch come in single wide. Saucony Kinerva also comes in wide. The Saucony Ride is my usual training shoe and i really enjoy the Kinerva. I use a Brooks Ghost as my long run shoe, but don’t really dig the Launch. 

New Balance also has a tremendous line of single and double wide shoes, but they’ve changed their lineup and I’m not really sure what’s what anymore as I never really explored the line due to other fit issues.
[j9qad57] (score 3, diepte 2) YMMV, but Altras run wide. A regular sized Altra is as wide or wider than a wide Brooks, Hoka or Asics IMO.
[j9qahry] (score 3, diepte 1) I don't like how much they narrowed the toebox in the Escalante 3 by switching it to the "standard" footshape from the "original." My only complaint with the 2.5 was the lack of a 2nd eye hole at the top of the tongue, which they fixed in the 3, but the two shoes fit very differently for me.
[j9q1ex2] (score 3, diepte 1 OP) Yeah, I have a pair of NB Rebels in wide, still a little narrow for my fat feet, but basically fine as tempo trainers. I also use the Kinvaras in wide. 

The Saucony offers the Speed in wide, though the stores never carry it and I’m always a little nervous to order a shoe I can’t try on.
[j9q9z3r] (score 3, diepte 2) I said this somewhere else, but try sizing up. As long as you get good lockdown in heel and midfoot, a bit of extra space at the toe is worth it for the extra width that comes with the larger size.

I have a wider size 10.5, and I am running the pro 3 in 11. Love the shoe.
[j9q6i53] (score 3, diepte 0) Aside from the blog someone else shared. Altra Vanish Carbon if you want carbon-plated, otherwise they have the Altra Vanish Tempo (that isn't carbon-plated, but same shoe), then there's the Altra escalante or escalante racer. I don't find the Escalanate's to be 'race' shoes though, despite the name of the latter. I actually daily train in the escalanate and the racer's would be more like a tempo shoe for myself.

I know you already use Altra Torrin's in Wide, and all of the listed shoes above only come in Altra's standard size, but a standard Altra will probably be comparable to a standard company's wide, which I'm sure you've discovered aren't really offered for speed shoes from most other brands, so Altra is probably still one of your best picks.
[j9q9dga] (score 3, diepte 0) >but the Pros are not available in wide.

Have you tried sizing up? 

I am a size 10.5 Wide. I sized up to 11 in Saucony Pro 3 and it works great. The extra half size (at least) is a good thing if you are planning on any marathons. 

To get the extra width, you have to move the next full size. So moving from 10 to 10.5 won't get you a wider shoe, but moving from 10.5 to 11 will.
[j9q38yy] (score 2, diepte 2) I prefer their wider shoes but I can just about get into their carbon shoes though they are a little snug in the same size as the wider fit and I really like the escalate racers as well. 

Set my recent 5k and 10k PBs in the carbons.
[j9q8sv3] (score 2, diepte 2) I am not sure.  But their shoes in general are designed to have the wide toe box.  I think the advice to find a store that has any model in the regular fit to see if it would work.  Around my parts REI usually has some.
[jc3dk4v] (score 2, diepte 2) I've got the Lone Peak 5s and I still had to get the 2E version. 
Mainly forefoot width is the issue.
[j9q0zsa] (score 2, diepte 0) NB and Saucony have been offering WIDE in some of their higher end running shoes
[j9q5vln] (score 2, diepte 0) Craft ultra carbon. One size up. Fast enough for sure.
[j9q8bq0] (score 2, diepte 0) I have been going for a wider toe box due to Morton’s Neuroma and the Saucony Endorphin Pro 2 worked great
[j9q9lsk] (score 2, diepte 0) I tried almost all of the carbon plated shoes. The widest I found is the brooks Hyperion elite with a half size up. All of the others the edge of my feet are on top of the sides. I’m between 2 sizes and went with the bigger.
[j9qfjuf] (score 2, diepte 0) Have a look at the Topo Athletic Specter or Cyclone. Topo has been great for my wide feet for several years now!
[j9qvb5x] (score 2, diepte 0) I have a friend that has weirdly wide feet and he swears by Altra shoes. I've tried them on and feel like I'm swimming in them but I have somewhat narrow feet. He has a few different models from them including some race shoes, so if you haven't already, look into their other offerings.
[j9qxir2] (score 2, diepte 0) as my daily all purpose trainers i wear mens saucony guide 15 in 9 wide. they fit better than probably any shoe i've ever worn. i have mild stability needs. i raced a half marathon in adios pro 2s in the fall and it killed off two toe nails on each foot. they felt great otherwise. fast and responsive. 

in order to keep my toe nails going forward i ordered up size 9 and 9.5 endorphin pro 3's. they came today i tried both pairs on in my living room and i am returning the 9s. i do believe the 9.5s are closer in overall length to my guide 15 9s and while the toe box and midfoot are roomier in my guide 15 wides, the size 9.5 endorphin pro 3s seem like they'll do ok for my feet. the only worry i have is the aggressive rocker profile might start a bit too forward on my feet, not exactly at the balls of my feet. given my natural midfoot strike, this might mean less bounce....we'll see
[j9rp5qx] (score 2, diepte 1 OP) Good luck with the Pros, Andy let me know how they run. Always a risk going a size up, having wide feet is like being left handed, nothing caters to you.
[j9qy6vm] (score 2, diepte 0) Hi, full hobbit feet here. Some quick thoughts on my current raceday shoes.

Altra Escalante 2.5 - very wide, very comfy, light, but somehow I don't think they feel super racey? Use them mostly for shorter workouts. 

Saucony Endorphin Speed - amazing. I'm a UK 8.5 and usually size up to a 10 but 9.5 here is fine. Super bouncy and upper is stretchy enough to stay comfortable for a full marathon. 

New Balance Fuelcell RC elite - decent. Definitely feels a bit "poppier" than the Saucony, and the upper is equally accommodating, but the shoe is definitely narrower. I have to wear a 10 in these, and by the end of a marathon my feet definitely want to get out of them. BUT they are very fast and comfy enough to get by with
[j9smyiq] (score 2, diepte 2) Yep, edition 1 so I think before wide was available!

As for altra - I'm so used to sizing up now that I actually prefer being in a naturally wide shoe sized up than in a wide fit in my size (wierd I know)
[j9rksfe] (score 2, diepte 0) I usually have good luck with Brooks for wide models. I’ve got more then a few pairs from them, and the only one I didn’t like was the Ghost. I think it’s a stack height thing, though. I tend to be pretty minimalist with my shoes. 

I also recently bought a pair of On Cloudflow Wide, and I LOVE them. Just the right arch support, toe box fits me beautifully, etc..  I can easily see them becoming my favourite tempo / race shoes! Be warned that I could not even come close to jamming my foot into the regular model, though.
[j9rojxh] (score 2, diepte 1 OP) Is that a racing/tempo shoe? I’ve seen those at stores, but they always seem to get lousy reviews from running publications and no one I know runs in them. I might try those next time I’m in my local running store.
[j9rrl67] (score 2, diepte 2) I think that they are a little more popular in the triathlon community. I’ve since moved from pure running to more multi sport races, and you frequently see On shoes on the feet of Ironman winners, etc. I’m planning on wearing mine for the run leg of a 70.3 this season, so a half marathon. I can see them being perfect for that distance and under. I find them light and quick. 

I’ve tended to steer away from some of the carbon plated shoes, simply because I have plenty more gains to make through training. I was also a little worried about some of the increased stress on my feet, which some of the recent longitudinal studies confirm. Not knocking plated shoes by any means, I just find light and minimal are the way to go for me!
[j9rlrbr] (score 2, diepte 0) I've got feet shaped like a ducks, wide ball narrow heel. I've had decent luck just going up a size with standard sizing, as long as the heel has a good fit.
[j9rnlrb] (score 2, diepte 0) Check out Topo Athletic shoes. They are cut with a “more natural” toebox. In other words it’s wider. Might not be enough, but it’s pretty close to the feel of an Altra. I love them and they’ve become my exclusive shoe as I’ve always needed a slightly wider shoe but not 2Es.
[ja4pk2p] (score 2, diepte 0) The SC elite from new balance is supposed to come in wide according to BITR. But it's not available in Canada yet if it does.
[j9ptxwf] (score 1, diepte 0) Altra has a carbon plate shoe and the escalate racer.
[j9q0lml] (score 1, diepte 1 OP) Not in the wide though, at least on the Canadian website. Is their regular size a wide enough fit?
[j9q8nis] (score 1, diepte 3 OP) Cool, I’ll definitely consider them!
[j9q7ntw] (score 1, diepte 2) I prefer wide as well, but I'm able to tolerate the 'standard' fit on Altra shoes for just workouts/races. Do you have a running store near you? If so, go and see if they have any Altra shoe in the standard width to see how it fits you, it should be a similar width to their Vanish carbon. 

&#x200B;

Ex. If your local running store has escalantes, go try and see if they're decent enough for something like a workout/race, and play with sizes. You can probably order the same config for the vanish carbon.
[j9r69g0] (score 1, diepte 2) I love these for speed (not that I've tried many other racing shoes), but fair warning they break down even quicker than other Altras, which already feel pretty flimsy.
[j9q1ufe] (score 1, diepte 2) Single wide NB is always too small on me. I tried on the 1500 like 2 or 3 times and sadness ensued. Idk if you have access to Amazon prime, but it’s a great tool to try on shoes as most prime listings also offer free returns.
[j9q1ib3] (score 1, diepte 1 OP) I wish they offered a wide in the Pro.
[j9qkicr] (score 1, diepte 1) Even the standard width version of it is pretty wide too. I went down a 1/2 size.
[j9qd8rr] (score 1, diepte 0) Try posting on /r/RunningShoeGeeks instead.
[j9qec9h] (score 1, diepte 0) [Joe Nimble](https://www.joe-nimble.com/int/sponsor-ausstatter-badwater-135)
[j9quyjl] (score 1, diepte 1) Came here to say Topo. I find the Cyclone fits a bit narrower in the midfoot than their other models, though.
[j9rpa26] (score 1, diepte 2 OP) *and
[j9rqf2b] (score 1, diepte 1 OP) You ran in regular width Speeds? They are available in a wide fit. Might they be too wide? That would be a first for me.  

I enjoy running in the wide Altra Torrins, perfect fit, but they are workhorses not racehorses. 

Escalante, Rivera and Vanish are not available in wide. I suppose I could go a size up.
[j9u8k8d] (score 1, diepte 0) If you normally run in Altras then the vanish carbon is definitely worth a look. I got a pair last year as a first foray into super shoes and absolutely love them! You might need to watch the sizing, I’ve always run in 11.5 Altras but need a 12 in the new models.
[jac6aso] (score 1, diepte 0) I have wide feet and bunions and ASICS Magic Speeds feel great. Excellent shoe.

=== THREAD 1lxaa97 ===
SUBREDDIT: r/walking
DATUM: 2025-07-11  SCORE: 14  REACTIES: 45
TITEL: Best Walking Shoes for Wide Feet?
POST (source_id=post):
I've recently started walking 15,000 steps a day, and I am feeling great! The problem is, my feet are covered in blisters. No matter what, I've always had trouble with blisters in just about every shoe I've ever worn except for uggs and Adidas Superstars. (And yes, I do get the right size in shoes.) However, I replaced my old, very worn, superstars with a new pair (same size) and the toe box on this pair seems more narrow which causes my pinky toes to hurt a lot after walking a few miles. Does any other lady with wide feet have recommendations on a good pair of walking shoes? I really need a pair so I can continue my walks! 😭

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n2ki3z9] (score 13, diepte 0) Brooks ghost max! They hurt in ur arch the first wear but then mold. They come in wide although I find the regular to be a good fit
[n2kl124] (score 7, diepte 0) Hoka brand is my fav I have very wide feet!
[n2kmu91] (score 7, diepte 1) Not all hokas! I initially was gifted a pair of kawanas but they were SOOO narrow! They didn’t come in wide. I currently have a pair of clifton wide, but it still isn’t wide enough for my toes. OP should try on some pairs at a store before committing to Hoka
[n2kt4t4] (score 6, diepte 0) Brooks
[n2kjqdi] (score 5, diepte 0) Altra Experience Wild. Biggest toebox I've found. Also try Columbia's trail shoes. Hoka in wides get good rep but my standard ones are definitely too narrow.
[n2l6wup] (score 5, diepte 0) Brooks ghost except I heard the newest version is not great. I have the 15s I think
[n2kmzbm] (score 4, diepte 0) I have very wide, flat feet and a bunion on my right big toe, so the struggle is real. I wear men's wide shoes for the extra toe box room and Hokas and New Balances have done me the best.
[n2l5vvx] (score 4, diepte 0) WHITIN Women's Minimalist Barefoot Shoes Zero Drop Sole on Amazon - $39.89. Game changer for me (52F), especially when wearing my weighted vest!
[n2kij0o] (score 3, diepte 0) I like the new balance 880s, I think? Make sure you get a wide size. Roomy toe box!
[n2lhgvm] (score 3, diepte 1) The wide toe box on Altra shoes really is clutch, love my waterproof lone peaks
[n2kkaeu] (score 3, diepte 0) Bronax on Amazon. Padded & wide!
[n2kkqrn] (score 3, diepte 0) Asics Gel-Nimbus come in wide and they are a treat to walk in.  So comfortable for my wide feet.
[n2ku0k3] (score 3, diepte 1) I think you might want to redirect your post to a different sub.
[n2km258] (score 3, diepte 0) Ive been using my Brooks Glycerin 20's in wide for a few months doing 20k+ a day and have had no issues or blisters. They're a few years old so you can probably find them discounted somewhere as well.
[n2kptww] (score 3, diepte 0) I'm a female in my 40s with incredibly wide feet and an even wider toe spread. 

New balance 680 v6 Wide in Big Kid size 6 or 7 when I can find them for sale are a great budget option (I have a women's size 8-8.5 for reference). 

Brooks Addiction GTS in 2W are my newest "real" shoe and do well also. Socks could be a culprit as well. Any sock with a felty or nubby inside rubs me the wrong way, even with solid shoes. Check out Avia lightweight socks, they stay put and let the shoe glide around it without rubbing.

Weird option, it if you like Crocs, they got me my first few hundred miles when I started walking, before I owned any tennis shoes. They could allow your blisters to heal while you shop around for a good fit.

I really recommend going to a shoe outfitter or running store where they check out your current shoes, watch you walk in a few pairs, and recommend a solid choice for your gait.
[n2ksnrq] (score 3, diepte 0) I would try Altra for the roomy toe box. I'm partial to the Superior because I like a really thin shoe.  The toe box feels like a foot massage after wearing a work boot.
[n2lcr9e] (score 3, diepte 0) New balance has wider sizes and you can pick between different widths on their website.  Highly recommend.  Also feel free to get a bigger size than normal, even if it's not for the length but just for the width.
[n2kift8] (score 2, diepte 0) I have been walking 20,000 step days on vacation in two shoes. My Adidas Sambas, a classic and for my wide foot it has been fine. The other is a Puma Speedcats, super cute and good for city walking.
[n2la5t6] (score 2, diepte 2) Agreed with the last statement. I was going to buy myself a pair of Hoka’s given the great reviews on them, but decided to get a full feet scan and evaluation at a store. They had me try on about 5 pairs of shoes, and i couldn’t believe how the Hoka’s felt. It disappointed me.
[n2l6plb] (score 2, diepte 2) Thank you for bringing this to my attention because I thought I was in the right place. I will copy and paste it and move it.
:)
[n2kqhu1] (score 2, diepte 0) I don’t know if my foot is considered super wide but I got the new balance 237s after my previous shoes were too narrow in the toe box and I’m very happy with them
[n2kuxdy] (score 2, diepte 0) Hoka Gaviotas.
[n2l8qjf] (score 2, diepte 0) I have big fat feet. The shoes that felt best for me, novablast 5, vomero 18, Evo sl, superblast 2 , glycerin 21.
[n2l9ffu] (score 2, diepte 0) I got the NB 1080 in a wide size.
[n2lbf41] (score 2, diepte 0) Brooks!!!!’ I love the glycerin 21s and they come in wide and extra wide I believe
[n2lbpyz] (score 2, diepte 0) Men's shoes tend to be wider than women's, if you can find them in your size. The number is usually 1.5 to 2 less than the women's. So a 9W in women's would be 7 or 7.5M in men's.
[n2ld3v1] (score 2, diepte 0) For me, personally, I love Hoka. Many of their shoes come in wide, with some now coming in extra wide. I highly suggest going to a local running store in your area and letting them fit you and you get on all you want. I also have a pair of Altra trail shoes in wide but they have much less support.
[n2lg0n3] (score 2, diepte 0) Wide small feet here. New Balance and Merrel all the way for me! New Balance you can choose wide fit and Merrel comes in half sizes.
[n2lg340] (score 2, diepte 0) I also vote for Brooks. I’m female, and I buy the men’s. They’re fabulous. No more blisters.
[n2lgua9] (score 2, diepte 0) Brooks Glycerin 21, they have a wide toe box so your feet don't scrunch up.
[n2libg4] (score 2, diepte 0) I like Merril Moab’s, they come in wide sizes.
[n2lim0r] (score 2, diepte 0) Altra, Saucony or Brooks
[n2ljj50] (score 2, diepte 0) My feet aren't wide, but I need a wide toe box. I prefer Brooks. Go to a running store for recommendations.
[n2ljsxd] (score 2, diepte 0) Brooks
[n2lqk8a] (score 2, diepte 0) The rest of your foot structure matters as well as simply getting a pair of wide shoes isn’t going to be enough. If you get shoes for the wrong kind of pronation or with the wrong kind of arch support, you may still have issues. IMO it’s about finding the right kind of shoe for your complete foot structure.
[n2lt8em] (score 2, diepte 0) My feet are pretty much as wide as they are long and I swear by Brooks Ghost even though they wear out fast.
[n2lvs31] (score 2, diepte 0) Hoka Gaviota have a huge toolbox
[n2mzscm] (score 2, diepte 0) Altars are my favorite. I wore brooks for years.  My second choice would be Topo.
[n2nwrkt] (score 2, diepte 0) I just bought some keen hiking runners and the toe box is so wide. I’m happy with them too!
[n2nyy1p] (score 2, diepte 0) Hoka Clifton 9 have been great for me
[n2leu8v] (score 1, diepte 1) This. I use Brooks Beast. If you get the wide models, the toe box is actually wide.
[n2oahmh] (score 1, diepte 1) I also use and love the brooks ghost max 2 in ultra wide
[n2locgw] (score 1, diepte 2) I found they were not wide enough for my wide feet!
[n2lotvs] (score 1, diepte 3) Oh nooo, yeah guess it depends where the wideness is, I definitely tried a bunch on a REI before I chose what worked best
[n2kll78] (score 1, diepte 0) While making L-Reuteri my power went out!  Luckily I was in it for one hour.
I put it into the fridge overnight and when the power came on I started over.
Curious to see how it works.  I’m thinking it should be fine.
Anyone else make the concoction and refrigerate it before fermenting?
[nhn9xu4] (score 1, diepte 1) Hello...is this shoe wide midsole and wide toe box?
[n2l7m96] (score 1, diepte 0) Thanks for the info!  Everyone is different not one size fits all for sure ;)

=== THREAD 1th7xr7 ===
SUBREDDIT: r/walking
DATUM: 2026-05-19  SCORE: 6  REACTIES: 45
TITEL: I have flat feet and almost all shoes hurt. Which ones are best for flat feet?
POST (source_id=post):
I have doctors who have confirmed that I have very flat feet and that I cannot wear anything inside my shoes due to other skeletal issues that it would impair. So that means no inserts.

The shoes I was wearing every day for a year just broke. These were the only ones that didn’t hurt my feet and I could wear them for several-mile-long walks. They looked like Converse or Vans but were neither (both of those brands hurt my feet and Converse causes bleeding and open sores beyond blisters).

I bought shoes recommended to me by someone who works at a restaurant and I cannot walk anymore. Ny feet hurt so bad I have to uber home from my walks now. I don’t drive and walking is my main form of transportation, so this is a big deal.

  
Which shoes are good for flat feet?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oml9ffo] (score 21, diepte 0) R/Podiatry
[oml94gj] (score 9, diepte 0) Don't rely on random reddit recommendations. Go to a walking or running store and get help where they can see your feet.
[omlbncd] (score 8, diepte 0) Usually Brooks with the "guide rails" bc I severely overpronate due to flat feet, but I'm hearing good things about Hokas. Unfortunately, good shoes are spendy, but you're worth it!
[omlfakb] (score 6, diepte 2) You gotta be able to try better shoes on. Try to get to a larger mall or the nearest runner's store. It's really important.
[oml9qrq] (score 5, diepte 1 OP) Didn’t know that was a patient-centric sub, thanks! Most specialty subs are for medical professionals only
[omlduti] (score 5, diepte 1) I agree about Brooks too. I have flat feet and I tried Hokas last year. They were comfortable at first, but the thick foamy bottoms actually ended up causing me issues. I ended up switching from Hokas to Brooks Adrenaline GTS 25 and haven't had any issues since.
[omlid5v] (score 5, diepte 0) Hoka or Brooks. Birkenstocks. Hoka recovery sandals.
[omlnucm] (score 5, diepte 0) Have you tried barefoot shoes? Not the kind with the toes. They are zero drop shoes with a wide toe box so your feet touch the ground naturally. If it doesn't hurt your feet to go barefoot and you only need shoes to protect your feet, they may work for you. There are loads of brands now. I like my Xero Shoes.
[omli6hm] (score 3, diepte 3 OP) Nearest mall is an hour away (40 miles).  No car and I can’t spend $100 each way for uber
[omlu1o2] (score 3, diepte 4) Both Brooks and Hoka have generous return policies that allow you to try walking/running in them. I’m sure other brands have similar, just make sure you’re reading return policies beforehand.
[omlfha9] (score 3, diepte 2) Tragically same! I want the "squishees" SO BADLY lol, but I'm back to Brooks Beast GTS 🤣 They're such a great brand for many of us!
[omle7xq] (score 3, diepte 1 OP) Thank you! If they’re spendy, my mom might cover it lol
[omlf5lb] (score 3, diepte 2) Yeah go to any like, runner's store and get a free fitting done! Bring mom and her $ lol...Definitely gotta give up the Converse, my friend. I personally recommend Brooks, Hoka, or even New Balance, but go for a free store fitting. There is no obligation to buy.

I have had poor luck with pricey doctor orthotics and am happy with affordable ones from Protalus. My flat feet have been an issue since I was a kid, in my 40s now and trust me, take care of those peets!
[omlf5rb] (score 2, diepte 1 OP) I could try to find them! They’re in the trash but haven’t been taken to the dumpster yet.

I thankfully don’t have diabetes.

I was told “just do what you can” by my doctors. Not sure why the hesitation on just giving me a brand, they should know which ones work well. Vans aren’t grippy enough, and I actually fractured my foot in Toms for the same reason, no traction. Slipped down the stairs. Converse were slicing my feet, causing open sores. But shoes like Sketchers and Nike are very painful and I’m not sure why. It’s an intense strain on my ankles and the sides of my feet.
[omlfxgc] (score 2, diepte 2) All of those brands are absolute trash for flat feet. Also so is any doc saying you cannot have insoles, that is a pile of BS, i suffer from multiple ortho issues since birth and was getting "custom" insoles by middle school. You need to see an actual podiatrist/orthopedist but even before that, get to a running store for a fitting. Trust me, we've all been thru this. It sucks but it will only get worse without proper support
[omlgx3v] (score 2, diepte 3) This is the way! I went to Fit to Run and if you become a member they let you try them out for 45 days. If you don't like them, it can be exchanged or you're given a store credit.
[omnat23] (score 2, diepte 7) Starting to think there's more to this story.
[omnqnib] (score 2, diepte 4) You can buy Hokas and Brooks on Amazon.
[omlre2s] (score 2, diepte 0) Brooks! I have terrible flat feet and Brooks is all I wear. I like the ghosts but haven’t tried any other models. I have several pair and watch for sales. I size up 1/2 size. I did have one pair of Hokas and I liked them but thought they wore out faster.
[oml9ge9] (score 1, diepte 1 OP) I live in an area without one nearby :( so my options are online, thrift stores, or TJMaxx.
[omnay5f] (score 1, diepte 5) I don't think OP has Brooks or Hokas money either, unfortunately. They do not seem like they want to hear solutions, the further we get into this.
[omnazxn] (score 1, diepte 4) Then you need to see a doctor for medical prescription shoes.
[omnbqgf] (score 1, diepte 5) OP said he seen doctors but they don’t make recommendations… I agree with you I would push on the doctor some more… good shoes for flat feet are expensive though… so trial and error is a problem. If he can find out what the original shoes were at least he could get non hurty day-to-day shoes while he figures it out.
[omoxmyx] (score 1, diepte 6 OP) I found them! They were Vans. I’m surprised because I thought Vans only had the slip ons with no laces and those are too slippery on the bottom for me, and these have laces and traction.
[omqazjb] (score 1, diepte 7) Not all vans are the same so… they have different lines and they have like a special walking shoe. But I’m thrilled you found them.
[omqb3gh] (score 1, diepte 7) If you have trouble identifying them, there is an r/vans where are you? Maybe upload some photos and see if somebody there could identify the version and make.
[omlh3xu] (score 1, diepte 2) If you can get a make, a model, a brand and salvage it, that would be a good starting point at least for day-to-day walking. If you research that brand shoe and come up with some ideas for similar shoes, you could start testing something else as well.

You probably want to take a couple of pictures anyway just in case you find them again so you can compare the tread, the sides, the tops…
[omljh9g] (score 1, diepte 3) My Mizuno squishies don’t have the high instep that my Hokas had.
[omnaq1v] (score 1, diepte 4) Sounds like you're up the creek, then. We've offered solutions.
[omlijrz] (score 1, diepte 1 OP) Thanks!
[omm0ccb] (score 1, diepte 1) Second Birkenstocks
[omlthyh] (score 1, diepte 1 OP) I haven’t heard of those!
[omlv93d] (score 1, diepte 2) Second this recommendation. I have flat wide feet and barefoot shoes are the only ones I find comfortable and don’t rub blisters on my feet.
[omltk00] (score 1, diepte 0) Go to a running store. Ask them to help find you shoes for long distance walks. They will tailor it to your feet and walk.
[omm0rfz] (score 1, diepte 0) I have extremely flat feet as well, been through a lot of different shoes, most don’t work for me. I’ve found that shoes with a flatter, less squishy sole is the way to go, at least for me. Brands that I’ve have good success with are On Cloud (I forget the model) and the Brooks Ghost
[ommwc16] (score 1, diepte 0) I’d look into barefoot shoes. You can find them in sandals, flats, sneakers, boots, etc. It’s a little bit of a niche field that has recently gained more traction, but you can sometimes  find people doing blogs and YouTube videos showing reviews and specs of multiple brands. I think even Amazon has recently made a barefoot brand of theirs, but I don’t know about their durability.
[omnhoih] (score 1, diepte 0) Hopefully they ship to wherever you are! https://www.arches.com.au
[omnm1bf] (score 1, diepte 0) Columbia Konos walking shoes are good, I have the waterproof ones and getting the regular ones. They also have Konos trainers there’s a whole range. There’s no pesky arch / insert thing thankfully! They’re my new favourite. Sketchers GoWalk5 used to be good but the new versions are pretty rubbish, you may like though.
[ompb8wq] (score 1, diepte 0) Fellow flatfooter here. Adidas ultra boost work the best for me. I saw others recommend Hoka, I found them to be heavily arched and killed my feet
[omvxdlb] (score 1, diepte 0) Just buy the same shoes you just had.
[on04exe] (score 1, diepte 0) I have very flat feet and plantar fasciitis,  I love the Brooks Glycerin GTS and the Saucony Guide. Both you can get on Amazon if needed, and just walk around the house with them for a bit so if you hate them you can return them.
[onh4db2] (score 1, diepte 0) I guess you get foot fatigue/pain easily due to flat feet or plantar fasciitis? Unfortunately, usually shoes themselves are not enough for support your arch and alleviate your symptom since they were designed/made with generic arch shape. 

Therefore, that is why people use good insoles in their beloved shoes so that they can enjoy the arch support by insoles in any shoes. Speaking of insoles, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: Sprinsole, Fitmyfoot, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.
[omla88d] (score 0, diepte 0) If you have the shoes still, maybe you can look inside and see if you can get a brand or a make? 

If you have open shore problems, and maybe some diabetes, you have to be especially careful.

But those same doctors might be able to recommend a shoe as well. I can’t imagine vans or converse without any art support being good for flat feet.

Do you have a picture of them? maybe on the side?
[omlhyc3] (score 0, diepte 3 OP) The reason for no insoles is because I have scoliosis with a significant pelvic tilt, and apparently insoles will cause more damage as I progress in physical therapy. My back is expected to straighten out a bit and insoles will create “friction” with it, allegedly “blocking” skeletal correction.

I was told no one with scoliosis should have insoles unless their limbs are actually different lengths. Not the appearance or function of different length, actually different lengths detached from the pelvis.

No local running stores or even designated shoe stores. My options are online, thrifting, or TJMaxx
[omlicc6] (score 0, diepte 3 OP) When I come up with $100 for an uber each way, I will! Until then, my options are online, a thrift store, or TJMaxx
[omltork] (score 0, diepte 4) Wouldn’t you only need an uber one way? Since you could walk back?

Do you have a bus system?
[omlu3at] (score 0, diepte 5 OP) I can’t walk 40 miles one way, so no. 80 miles round trip.

We have a bus system for in town only. The nearest true shoe store or mall is 40 miles away, or 1 hour by car
[omlveu1] (score 0, diepte 6) Ah, sorry. I didn’t know it was 40 miles.

