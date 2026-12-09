# Label-batch batch_0253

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
Schrijf het resultaat naar `batch_0253.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 5a4lam, 9t1nkh, 18dbjnn, 1citlbj, suydq9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5a4lam ===
SUBREDDIT: r/walmart
DATUM: 2016-10-30  SCORE: 9  REACTIES: 45
TITEL: How do you deal with the foot pain from standing?
POST (source_id=post):
I've been working cap 2 at my local Walmart for a few weeks now. Overall I love the job, it's the first job I've had to keep me busy the entire shift, days are relatively consistent, I work at a good store, and I like everyone I work with.

My problem however, is that I can barely handle standing the entire shift. It's not a new problem, either. I had it in high school when I worked at McDonald's, too. By lunch my feet hurt quite a bit, and by the end, they hurt so badly that once I get home, I can't stand the rest of the night, and can only stand for short periods the next day.

So far this hasn't been a huge problem, as I have yet to be scheduled multiple days in a row and therefore have days to recover. That's going to change next weekend though, as I work three days in a row.

I've tried some store bought insoles, and I wear some New Balance shoes, though I don't know which specific shoe. I also wear compression socks, and take ibuprofen after work some days. I soak my feet and elevate them after work, so recover isn't a problem.

What I'm looking for is some advice on what shoe brands other associates wear to help deal with the pain from standing for an 8 hour shift, as well as any other things they do to deal with the pain. I'm looking mainly for things that lessen or prevent the pain, not things for helping recovery at the end of the day.

I love every aspect of my job so far, all except for how much my feet hurt. I care more for comfort than durability, so even if they only last a few months, those solutions are still welcome. Even if it's just something that will help me get used to it more quickly.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d9dr5ju] (score 4, diepte 0) I'm a large guy 300+ Pounds and I had bad feet pain when I first started. I now use  https://www.amazon.com/gp/product/B00GRV6D7A/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1 

and I wear these over my socks https://www.amazon.com/gp/product/B01091ZF4K/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1 I'm currently on my 4th month and my feet feel great especially after I get home and take off the compression sleeve it feels like I was never on them
[d9dna2m] (score 3, diepte 0) As a Cashier. My feet killed from having to stand in one spot for hours on end. I got sketchers with memory foam they work really well.
[d9dzut4] (score 3, diepte 2) This.  A lot of people don't think about it,  but it takes time for the memory foam to spring back.  For the amount of tune we are in then,  it might take more than a day for it to recover.  Alternating from one pair of shoes to another can also make s difference.  It's like runners,  they don't use the same pair every day.
[d9dncet] (score 2, diepte 1 OP) I wore a pair of those when I worked at McDonald's. They sadly didn't do much for me, but at the same time, I had already had them for a while when I started doing 8 hour shifts, so it may not have been the shoes' fault. I'll keep them in mind as an option.
[d9dng5n] (score 2, diepte 2) Try the DR shols (Idk if I spelled that right) things.  There's the machine in the pharmacy to see what type you need.
[d9dvk2r] (score 2, diepte 4) The support is insane. No they dont massage your feet, but they give you proper support and absolutely save your legs, feet, and back. Well worth the cost.
[d9dz5j1] (score 2, diepte 1) Just a word of advice, keep another pair of shoes around when the memory foam breaks down one day you will be glad you had something else. It happened to me in sketchers and I couldn't walk due to pain for a day.
[d9e17c3] (score 2, diepte 3) For me I used gel insoles with Asics gel running shoes. I didn't really rotate shoes due to lack of money. An expensive pair of shoes saved me more than anything. I still have them today after over a year of service. Still feel the same.
[d9e7ck1] (score 2, diepte 4) ASICS are good.  I have had a run in with plantar fascitis.  I used aisic for awhile but have moved into Mizuno. I usually keep an old pair and will sometimes switch out.  Wave creation is the kind I get,  with the plastic heel. It won't allow your ankle to turn or roll much,  which is one of my issues.
[d9dt54v] (score 2, diepte 0) I had a similar problem. If you can, see a doctor, specifically a foot doctor. I got some great inserts that help a lot.
[d9f0q6l] (score 2, diepte 1) Most people who stand for 8 hours will suffer from some level of foot/back discomfort no matter that person's weight. There's no call for rudeness.
[d9dqqcp] (score 1, diepte 3) Have you used these? Do they work? I've thought about it, but they better massage my feet all day for $50.
[d9ermtn] (score 1, diepte 4) Yes the work beautifully
[d9erm94] (score 1, diepte 3) I love these. They made a huge difference for me.
[d9dnqzh] (score 1, diepte 0) Nike air, no insole or anything. They worked from cartpusher to support and everything in between
[d9dpt67] (score 1, diepte 0) Different things work for different people. I have worked with a few people who found it helpful to change into a different pair of shoes halfway through the shift.
[d9dr9q5] (score 1, diepte 1) This.  I hadn't even thought of trying switching shoes during my shift, but I work 40 hrs / wk and sitting is not an option (breaks are rare and lunches tend to be short by necessity because we're understaffed), and by the end of my shift my feet are killing me, so the moment I get home I switch from my non-slip work shoes to a seriously comfortable pair of foam sandals (molded to my feet) that offer tremendous support.  I do take Advil during the day, however that's not enough to relieve the severe foot pain so changing my shoes as soon as I get home allows my feet a break (going shoeless actually causes my feet to cramp) and after about an hour I'm back on my feet for the rest of the day with little to no pain.  By the next morning my feet feel fine and I'm ready to start all over again.

I'm going to start doing this as soon as I get a locker and a different pair of work shoes.
[d9e2x03] (score 1, diepte 1 OP) Did you make any changes with your shoes, or did those did the trick regardless of shoes?
[d9ebrwo] (score 1, diepte 2) Well those are specifically for size 14-15 Mens. They have different sizes you can purchase. My shoes are Size 14W I just slid them in and it was fine.
[d9ge6ex] (score 1, diepte 1) Do you find that the extra foot compression sock gives more support across the top of the foot? 

I've worked at WM for almost 2yrs now and I've went through at least eight pairs of tennis shoes (all different brands and qualities) as I walk 15k-20k throughout my shift. My feet increasingly ache from walking around the sales floor, zoning and working apparel freight. I usually wear either a foam or gel insert, or the gel one for your heels--which usually wear down fairly quickly.
[d9gu8eu] (score 1, diepte 2) Ya. Like I said it feels throughout the whole shift like I'm not even on my feet. I had it bad when I first started leaving early during my first week and going to the ER with how bad my feet were after having to be on concrete for 8 hours for first time in my life. When I first started I couldn't even get out of bed after my shift with how bad my feet ached. Now with the above that I use by time I get off work I don't feel like I've been on my feet at all
[ljc2uue] (score 1, diepte 1) 8 years later, this helps a lot. thank you
[d9dsr23] (score 1, diepte 0) I had Skecher's memory foam shoes when I first started, and they had already never worked for me. First few weeks were awful. Got some new, cheap Nikes and they work infinitely better. Not perfect, but tolerable.
[d9dud0h] (score 1, diepte 0) If you're flat-footed, you need shoes or inserts with a hard midsole. Your feet are hurting because of the uneven pressure on your feet.
[d9dv0qa] (score 1, diepte 0) Just buy good shoes. It seemed to me your feet just needed to get used to it. The longer I work on my feet, the less it bothers me, my body just adapted.
[d9ic86l] (score 1, diepte 1) Wow, a degrading insult.. coming from someone who is obviously a piece of shit.  I am sure it means a lot.
[d9gu875] (score 1, diepte 1) That'll also make your feet sweat, and in turn make your feet smell.
[d9h30lr] (score 1, diepte 2) Should've mentioned it's cold where I live
[d9dyqzl] (score 1, diepte 0) I've never had foot pain until working for Walmart.... but I soak my feet, leave them slightly elevated while I sleep at home or in breaks/meal, and massage them myself.

Edit: Downvotes? Glad to have pissed someone off! 😆
[d9dzxvm] (score 1, diepte 0) Your shoes. Get some better ones. I had some pretty good adidas ones but they discontinued them before mine wore out. Get some of those gel insoles. Soft af is pretty good.
[d9e0ed5] (score 1, diepte 0) I buy a good pair of sneakers (Asics) these have great cushion and I put in a pair of Dr. Scholls arch supports.  works great. once my feet give me an indication of starting to hurt, I buy a new pair of sneakers and insoles.
[d9e2mos] (score 1, diepte 0) Ibuprofen. Tylenol. Memory foam. I have chronic knee pain so I hear you.
[d9e572y] (score 1, diepte 0) If you have plantar fasciitis, I recommend a heel cup. Going on half a year now with little to no pain.
[d9e7wxc] (score 1, diepte 0) If you have flat feet or are prone to pronation or under-pronation then look at getting a pair of Vionic brand shoes.  You can find them on amazon and they are fantastic.  You are going to need to let your body adjust to them. Wear then a few hours a day for about a week before trying to go all day in them.
[d9ejhjl] (score 1, diepte 0) I've been cap 2 over a month now and at the beginning my feet hurt quite a bit. Also my right knee for some reason. I bought better shoes (skechers) and that definitely helps. But I'm often working 6 days in a row and by then nothing really helps. Lol just have to suck it up.
[d9er0w6] (score 1, diepte 0) I've been Cap2 for a little over 3 years I buy a good pair of running shoes and superfeet insoles. I recommend getting fitted at an athletic shoe store. I go to fleet feet they are great but any store will work. Let them know what some of your issues are and a price range they will recommend some shoes and insoles if you need them. The shoes they fit me with are always perfect and all the stress on my feet is gone in a day or two. Let them know if you have any pain in your hips, knees, or lower back as well as this could also be due to your shoes.
[d9fwase] (score 1, diepte 0) walk It off
[d9gu9r2] (score 1, diepte 0) I've had a pair of Skechers memory foam shoes with the cooling gel for some time now, and they've worked really good. They are a bit pricey though, but worth the money.
[d9drmzi] (score 0, diepte 0) 4 years running long miles in boots as a first class. It'll pucker your shit right up.
[d9dr49x] (score -1, diepte 1) I second that, I have some Nike free 3.0's and my feet don't hurt at all at the end of the day
[d9dwt32] (score -1, diepte 0) Try wearing 2-3 pairs of socks. It worked for me.
[d9dstop] (score -5, diepte 0) Not trying to be rude, but are you overweight?
[d9dvuxc] (score -10, diepte 0) Lose weight and buy Asics walkers.
[d9dvjnv] (score -14, diepte 0) Quit walmart and get a better job. Also dont be a fat fuck.

=== THREAD 9t1nkh ===
SUBREDDIT: r/Costco
DATUM: 2018-10-31  SCORE: 65  REACTIES: 45
TITEL: Resa Wearable Adult Custom Insoles. Has anyone purchased these and can share their experience and thoughts?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e8sznaw] (score 37, diepte 0) I've never seen such a thing at Costco.  It's pretty pricey so I'd be interested in reviews as well.
[e8t2ceb] (score 26, diepte 0) Go to your podiatrist - they will custom make them for you and it’s covered under most good insurance policies. Mine allows me to get a new pair every year.
[e8t3bte] (score 22, diepte 0) I bought a pair, tried them for a week, then returned them. The technicians didn't know anything and the insoles made my feet hurt worse rather than feeling better.  They're basically 3D printed mesh insoles, like the Purple mattress but shitty
[e8t03zu] (score 20, diepte 0) It'd take a lot to get me away from superfeet insoles. No other inserts have come close.

https://www.amazon.com/Superfeet-Length-Insole-Green-Medium/dp/B002T0072U/ref=sr_1_4_s_it/133-6181985-7603233?s=hpc&ie=UTF8&qid=1541012532&sr=1-4&keywords=superfeet+insoles&dpID=41bOlioNcGL&preST=_SY395_QL70_&dpSrc=srch
[e8t1fhd] (score 11, diepte 0) There's a previous post on these [here](https://www.reddit.com/r/Costco/comments/8lmcnv/customer_service_not_so_good/) with largely negative reviews.

Honestly, these seem extremely silly. I know it seems like a good price for custom insoles but these are clearly not made to the same standards as other customs.
[e8t7f4l] (score 11, diepte 1) Don't know anything about this brand in particular, but that's not unusual with new insoles. You're putting pressure on parts of your feet/legs that aren't used to it. It helps to ease into wearing them full time, a few hours at a time until you work your way up to a whole day.
[e8tye77] (score 9, diepte 0) The real problem is weak feet. Strengthen your feet by walking barefoot on a pile of legos.
[e8tfysx] (score 5, diepte 1) Definitely a good bit of money. A really good price for custom insoles though.
[e8tg0zt] (score 5, diepte 1) In my experience,  it is rare for insurance to cover any portion of custom orthotics.
[e8t5t9x] (score 4, diepte 1) Those insoles cost ~$500, at least the ones I saw quoted. My insurance only covered a fraction, so I passed.

In any case, I think the question is more an assessment of quality/value of these ones for their cost, as an alternative to podiatrist rec.
[e8tl90b] (score 3, diepte 2) I went in to buy these, after fitting decided on Pulse Sport inserts instead.  They’re also great.
[e8tus1u] (score 3, diepte 1) Do the different colors mean something different? I saw Amazon has a green, orange, and blue with sightly different prices. Is it just a color or do they mean something?
[e8wyy3g] (score 3, diepte 3) That's not entirely correct about the colors.  My podiatrist started me out on the orange ones (some arch support) and switched me to the green ones (most arch support).  Further, if you have any other issues or if the arch still isn't enough, they still need to be augmented (e.g. metatarsalgia => metatarsal pad, more arch support = arch pad) .

The main problem with them is that they wear out fairly quickly if you are overweight.  Mine last 4-6 months and a new pair is $50.  And if you have multiple pairs of shoes you like, you don't want to have to swap insoles 3-4x/day.
[e8ti9jl] (score 3, diepte 3) I think my correction is fairly low. 

Assuming no big differences between our insoles, I hate how arbitrary medical costs seem to be.
[e8tik1b] (score 3, diepte 4) Price can vary by vendor, material, and most importantly, whether the location you went to has a contracted rate with your insurance.

My price without insurance was close to $500, but since they knew I had insurance, they only charged the contracted rate, even though I hadn't met my deductible. They even got me a second pair made, without going through insurance, since they knew my claim would be denied anyway (I'm allowed one pair every three years).
[e8th09r] (score 3, diepte 1 OP) Norwalk, Ca
[e8wc3wj] (score 2, diepte 3) I gleaned from your other comments you’re talking about the quality of the product. I should have said if it’s as good as other products, then it’s an amazing price. At the same time, I’m not sure if any customs are necessary for everyone but I’ve witnessed many patients with more severe problems find a lot of relief with them.
[e8t6qmi] (score 2, diepte 1) I was recommended these by my physical therapist, and they are awesome.
[e8x3y75] (score 2, diepte 5) I understand your perspective.
[e8thygp] (score 2, diepte 2) Depends on your mold. My custom ones were $210.
[e8tdkzf] (score 2, diepte 0) They let me hold a pair and it felt like a random hard piece of plastic, not like any other insoles I’ve ever held.
[e8tf8x4] (score 2, diepte 0) I wear an insole made by a company called Aetrex, I believe. They were about $40 at my local shoe repair store but money well spent.
[e8ti4bz] (score 2, diepte 0) I bought these and returned them.

They scan you while standing, which I've learned from my podiatrist is the wrong way to measure (you need to be seated).

The scan is inaccurate. I had my podiatrist check and they said I shouldn't use it *at the price they charge*. They said it was comparable to superfeet, and I should just go get superfeet if I didn't want custom orthotics.

I returned my pair in a couple weeks.
[e8w4f3e] (score 2, diepte 1) Sorry to hear that the scanner sucks - I designed it :/

Company sucked anyway - good to hear that you returned them
[e8ty7kj] (score 2, diepte 0) This roadshow came to my store and I bought a pair(I’m an employee, btw.) I stand on concrete 8 hours a day and really needed some quality insoles for my work boots. These were good, although they hurt for a few days until I broke them in, but not good enough for the price. I ended up ordering non custom insoles from Costco.com at a fraction of the price. I don’t really notice the difference, but neither were ‘change my world,’ much less ‘change my day.’
[e8u1fwy] (score 2, diepte 0) $10 at Target for a pair of Dr Scholls insoles. You can "custom" them yourself by just cutting them down to your size with scissors like it tells you to. Bam, you just saved $129.99. Congrats, you impractical mfers.
[e8w3198] (score 2, diepte 0) Well I've got bad news for you.

They fired all of their employees yesterday - they're done.

Horrible company - good to see them fail.
[e8tc4v2] (score 1, diepte 1) Same. Love mine.
[e8wx2b5] (score 1, diepte 2) Yes the colors help differentiate their lineup. Something like red for running, green for hiking. Their website should have the info.
[e8x2t7b] (score 1, diepte 4) https://www.superfeet.com/en-us/insoles-and-sandals?filter=mens,insoles

They are classified on their website by color/purpose.
[e8vmvb4] (score 1, diepte 2) Mine were closer to $800 without insurance, $120 with insurance. They are worth every penny. They cast your feet to make the molds and mine are made of carbon fiber. I don’t know if I believe him, but my podiatrist said mine are the same ones Kobe Bryant uses. I’m not sure I would pay $800 for mine, but they are well worth $120 to me.  The problem is you need to have a condition for most insurance to cover custom orthotics.
[e8vmfoo] (score 1, diepte 2) Most insurance will only cover if it’s prescribed by a podiatrist for a condition.
[e8tk5u5] (score 1, diepte 2) I feel I wore them enough to get a realistic vibe. They're bizarrely hard for comfort.
[e8t690y] (score 1, diepte 0) I've had good luck with mine so far, had them about 2 months. I suffer from incredibly high arches and they are just as good as the ones I shelled out $500 for at my podiatrist because they weren't covered by insurance because I didn't have a certain diagnosis. I am holding out to see how good they do in the long run compared to the orthotic pair but so far so good.
[e8tca31] (score 1, diepte 0) They’re garbage. Do not buy.
[e8teayj] (score 1, diepte 0) Which Costco is this?
[e8w878k] (score 1, diepte 2) Just read your other post about them firing all their employees yesterday; bummer! 

&#x200B;

I liked the technology and I like the idea of bringing "custom" orthotics to people that need them at a very reasonable price, but its effectiveness left much to be desired. It's just not ready for prime time, yet. 

&#x200B;

The team I spoke with at my local store were extremely nice, though!
[e8u36uk] (score 1, diepte 1 OP) I work at Costco as well and bought a pair but my feet are hurting more than the .org inserts I purchased for the Boot Comp. I was just wondering if the there was a chance I just needed to brk them in. Thank you!
[e8ugyvj] (score 1, diepte 1) At first I agreed and then I smiled.
[e94i1v7] (score 1, diepte 1) Did they really?
[e94jdad] (score 1, diepte 0) I dunno, I bought a pair and it took a while to get them, but there were weird circumstances surrounding the whole thing. Someone allegedly made off with the 3d printer?? how does that happen inside a costco lol.. then my order was lost to the abyss, but I eventually got them after calling support twice... whole thing took 3+ weeks unfortunately.

Honestly they seem fine, probably a bit on the pricey side, though you could technically get a couple pairs for the price of one just by gaming the system with 'adjustments'. I feel like they're better than generic store bought orthotics because they actually get a scan of your foot and an insole is printed to match it. Whether it's the best or not is hard to say, sounds like people in here disliked them. I personally have no issue with mine, but I've only been using them for 2-3 weeks. We'll see if my opinion changes in the coming weeks.
[e8tlrem] (score 0, diepte 2) I think nearly sll non us plans cover it, I'm guessing a lot are probably seen as a non necessity.
[e8t6qqv] (score 0, diepte 0) You can also try Dr Schools massaging gel insoles.  I use the work version and replace them periodically.  They're only at most 18 bucks and usually cheaper.
[e8tu4ko] (score 0, diepte 1) I'm, custom orthotics feel like hard pieces of plastic.
[e8w3qb0] (score -2, diepte 2) LOL "custom insoles" what a F***ing joke.

=== THREAD 18dbjnn ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-12-08  SCORE: 22  REACTIES: 45
TITEL: Stinky feet
POST (source_id=post):
Is it just me or dose anyone else feet just absolutely reek, I wash my feet but shoes still end up smelling horrible any one get some tips and advice I can’t stand it

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kcg3a5x] (score 10, diepte 0) I think my slippers smell worse than my shoes 🤣
[kcgbcvt] (score 9, diepte 0) Try dial antibacterial soap on your feet in the shower. Works for pits too.
[kcgdgif] (score 9, diepte 0) It doesn't matter how clean your feet are if the inside of your shore isn't clean. You got to wash the inside of your shoes which many people don't seem to do for some reason.
[kcg2c45] (score 7, diepte 0) Get the green pine tree car fresheners and stick them in there when you’re not wearing your shoes. 

I wear wool socks with my boots. Keeps cool and keeps warm whenever they need be. My feet never stink, so long as I wash everyday. 

Or maybe the shoes are beyond repair and you should start fresh with a new pair ( if possible ). 

You could also pee on your feet. Kills the odor causing bacteria.
[kcgsrza] (score 7, diepte 0) Ugh, the whole break room at my DC smells like stinky feet right now and I wish I could just climb up on a table and share what I know. I doubt anyone would care, though. But I will gladly share it here. 

I never wear thin socks to work, and always go for the cushion bottom cotton socks. That helps a lot for absorbing sweat and not having any material that makes it worse. I spray Gold Bond foot powder spray on my feet before putting my socks and shoes on. That’s a massive help in not stinking up my shoes in the first place. I’m a heavy sweater, so staying on top of hygiene is a must. Feet get washed thoroughly every time I shower after work, and wet wiped (between the toes too; that’s important) when getting dressed for work, before the powder spray. 

At least once a week, the shower also includes an exfoliating foot scrub (I had some lemon scrub I found at Walmart before; currently using a sugar scrub from Bath & Body Works) to take off dead skin/residue that causes stinky build up. 

Now, shoes: Lysol Antibacterial Fabric Spray (not the aerosol can; the actual spray bottle) is a godsend for sweaty clothes and shoes. Everything I wore to work gets sprayed down as soon as I change out of it, especially if it’s going to be worn again tomorrow. 

Vinegar and baking soda are your friends (just not together! One or the other at a time). Baking soda plus water makes a paste that you can scrub with (careful, it’ll irritate your hands) that kills odor, or just dumping dry baking soda into the shoes and letting it sit overnight or longer will absorb a lot of stink (though it’ll be messy getting it all out). Soaking the inside of the shoes in vinegar overnight, then putting them through the wash, is a lot more effective than just washing them. 

UV light kills bacteria too. There are mini UV sanitizers out there. I imagine some would fit inside shoes, or may even be made for that. If you’re really in a pinch, leaving the shoes out in direct sunlight helps too, for the same reason. It just won’t get into all the nooks and crannies inside, unfortunately. 

I’ve heard good things about stuffing paper bags or newspaper into shoes overnight to absorb stink, though I’ve never tried it. If you do, let me know if it worked! 

Also, most shoes have removable insoles these days or at least it’s very easy to yank out the poorly attached ones that are in there, and it’s pretty cheap to buy replacements online. Sometimes you just need to throw the things out and start over because they’re too saturated in sweat and bacteria. The supportive insoles we add are terrible that way too, because the gel inside absorbs so much, so they just need to be replaced more often than we realize.  

Hope this helps!
[kcgfznc] (score 6, diepte 0) When I used to play sports as a teenager I would have dryer sheets in them at all times and just replace them daily
[kcg81go] (score 5, diepte 1) Can I pee on my feet in the shower or do I have to soak it or some shit. (I have the same problem. Sorry if it's weird question)
[kcg8epd] (score 5, diepte 2) Nah you’re good. Just pee directly on it in the shower. No soaking required. Afterwards, you can wash em like you’d normally do. 

When I was a kid, my brothers foot stunk so bad, my step dad pulled over on the side of the road and made my bro pee on his foot. Sure enough it worked lol.
[kcgt8h4] (score 4, diepte 4) Bro don’t pee on your feet. Use hand sanitizer on your feet and make sure your shoes are clean
[kch69hu] (score 4, diepte 0) Wear wool socks.   Helps tremendously with smells and with blisters if you are prone to them.   Let your shoes fully air out.   If you have 2 pairs of shoes rotate them.    Always wear a clean pair of socks
[kcga7mp] (score 3, diepte 3) Lmaooo that sucks. I hope he had something to wash it off😭
[kcghduz] (score 3, diepte 0) You gotta get that deodorizing foot powder and pour it in your shoe to eat the bacteria
[kcgqaz8] (score 3, diepte 0) Dr.scholls foot powder in shoes everyday otherwise my feet smell so bad no matter how much I wash/scrub them after work. I’ve also checked for fungus and do not have any.
[kchzo2s] (score 3, diepte 0) Use a foot drying powder, such as gold bond or the equally effective Walmart equate brand.
[kcg5d4d] (score 2, diepte 0) My husband had the nastiest feet and smelliest shoes for a while and he used the Crep Protect kit and their deodorizing spray and inserts worked really well.
[kcgd1q7] (score 2, diepte 0) leave ur socks off when u are home 24/7 other wise ur rotting them slowly let them breathe . I have this spray i use for my shoes if they do get smelly it works good it’s sofsole freshener
[kcgezbn] (score 2, diepte 1) Yes, it's also good to have less clothes on while not at work or doing errands. Allow your body to breathe. Shower everyday and get some fresheners for your shoes. Good smelling soap and a scrub for your feet should help.
[kcguner] (score 2, diepte 0) Get shoe odor neutralizers.
[kcgvf1q] (score 2, diepte 0) Get medical help 😎
[kcgxahh] (score 2, diepte 0) Wash your feet with antibiotic soap and use antifungal foot powder before work.

Powdering the inside of your safety shoes should help.
[kcgxukr] (score 2, diepte 0) Just you.... You need to clean your shoes from time to time, also dumping in foot powder. If you don't clean your shoes your just putting your clean feet into dirty shoes.
[kch2s6i] (score 2, diepte 0) Scrub the callouses off your feet; the dead skin traps the stinky bacteria.
[kch3dfi] (score 2, diepte 0) Safety shoes don't really have proper ventilation, sweat lingers longer inside the shoe.. The best thing to do is remove the insoles and air dry the inside of your shoes
[kci9z03] (score 2, diepte 0) Investing in good quality cotton socks has made a huge difference in my foot odor! My feet are far more comfortable and less sweaty throughout the day too. They might not even be the highest of quality-I just go to famous footwear and get the underarmor cotton ones- they are always on sale buy one get one half off. Nonetheless they are less sweaty and more comfortable than the socks I had before. If I don’t wear the right socks now my feet feel on fire lol
[kcihrws] (score 2, diepte 0) Get different socks, look into different materials and toe shaped socks
[kcg0j78] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[kch3cwu] (score 1, diepte 5) But what if that is his thing? Different strokes for different folks...
[kch3jbv] (score 1, diepte 6) 😂😂😂😂nah it ain't like that
[kciakuc] (score 1, diepte 6) 🤢 lol the reason feet smell so bad is because of bacteria/yeast. Hand sanitizer will get rid of both but you gotta be consistent cuz it doesn’t go away in a day. Gotta clean your shoes because the bacteria/yeast will still be there
[kch3lvf] (score 1, diepte 5) My feet already have a cracking problem from getting dry as shit I think that would make it worse
[kciaaik] (score 1, diepte 6) Vaseline, right after use sanitizer and right when you wake up. Depending on how bad your feet cracks are, it might take over a week for the cracks to go away but you’ll definitely see some improvement
[kciy5xs] (score 1, diepte 7) Oh for sure. I'll keep that in mind bro thanks
[kcgjg5m] (score 1, diepte 0) I’ve never had stanky feet, but smelling everyone else’s made me self conscious lol. Especially when you’re walking by someone and start gagging cause their feet stink so bad!! 

First of all make sure you don’t have a fungus. Secondly, make sure you have sweat wicking socks. Lastly, buy foot powder or spray.
[kcgjt6b] (score 1, diepte 0) i am going to buy these charcoal scent absorbers that you leave in your shoes overnight for both my and my bf's shoes after our long work shifts - they're on, you guessed it, amazon for pretty cheap. there are also many shoe deodorizers available online
[kcgmjh4] (score 1, diepte 1) Also, they do make uv lights specifically to treat shoe odors. I haven’t tried one but I have always been interested to see if they work.
[kcgr64p] (score 1, diepte 0) Get those kicks into some direct sunlight, outdoors if the weather allows. It may not be immediately possibly, but consider an additional pair of work shoes. It’ll extend their shelf life, give them a chance to breathe, and your feet may appreciate the change.
[kcgraem] (score 1, diepte 0) Take a bath every once in a while! Let them soak scrub the dead skin off after soaking ! Since you say thy stink , I know for a fact once you let em soak the cheese skin will just melt off ! It’s so fucking nasty when you never have done this , but now you know keep up on hygiene 🤙
[kchdiiu] (score 1, diepte 1 OP) Right I’m gonna cut my feet off 100% effective
[kcgwpnk] (score 1, diepte 0) Sometimes I'll spray the inside of my shoes with Lysol, wait three minutes, then dry them with a hair dryer. For my feet I'll soak them in Epsom salt a few nights a week
[kchriar] (score 1, diepte 0) This is why I just went to the Zappos safety people yesterday to get a new pair of shoes after six months of wearing my current pair even tho they give a voucher once a year. Fuck them. They’re going to pay for my feet to not reek
[kchvzxv] (score 1, diepte 0) Because all the sweat and friction plus toe jam that was already there
[kcl4pdf] (score 1, diepte 0) Am I like the only guy that doesn't have smelly feet? Does that mean there's something wrong with me?

Like shit, both my brothers feet stink if they work hard. Mine never do, what am I doing wrong?
[kcgdwuz] (score -1, diepte 0) Eat clean food. Not processed.

=== THREAD 1citlbj ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-05-02  SCORE: 5  REACTIES: 45
TITEL: Do you really have foot pain or is it all in your head?
POST (source_id=post):
Genuinely asking, if you have consistent foot pain working for Amazon, and have tried a myriad of insoles, exercises, changed shoes, MRIs, X-rays,  etc what did you end up doing?

I've been working there for 3 years with some pain but my husband has been working for 6 months and can't tolerate it anymore. His doctor referred him to psychiatry...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l2bo610] (score 17, diepte 0) Everyone has different gaits when walking, pushing off and landing on their feet differently. Some are unfortunate enough to not be aware that their shoes or insoles are negatively impacting their walk and leading to severe foot pain.

That being said, yes, I have foot pain. More in my right foot than my left foot. It typically feels like my foot is broken or bruised.
[l2byo5f] (score 10, diepte 0) My foot problems started with the mandatory safety shoes. No problems before it was mandatory, when I wore my own running shoes. Now I have a podiatrist I see every 6 months
[l2by8sl] (score 6, diepte 2) I haven't seen a doctor for it no, I just do a variety of stretches, rolling my feet over a ball, lots of rest on days off, and consistently look for proper fitting footwear.

I'm not saying your husband did this or that the doctor isn't wrong, just throwing it out as a possibility, but maybe your husband said something that triggered a need for a psychiatrist. I've been in situations before where I say a joke or exaggerate a statement and the doctor will then say "you need to see a psychiatrist." I can see that same kind of doctor mistaking me saying "I'd rather die than keep dealing with this pain" as alarming but in reality I'm just exaggerating and venting and don't really have those thoughts.
[l2bwxlc] (score 6, diepte 1) Sciatica
[l2cb4z0] (score 6, diepte 0) lol I would tell that doctor to stick it where the sun don’t shine, leave their practice and report them for failure to provide care. I’ve had doctors like this and thanks to that bitch ignoring my symptoms and treating me like a drug seeker, I now have permanent damage to my body. She no longer works in the area but I reported the shit out of her. If I ever see her name pop up again I’ll leave horrible reviews for her there, too. All she had to do was run a fucking blood test to see I had a tumor. I hope she rots in hell.
[l2bwsvc] (score 4, diepte 0) I got plantar fasciitis walking over ten miles a day picking. After a year of walking on the side of my foot I finally got surgery. Had a tear that kept growing scar tissue every time it tore and a tendon in my leg shortened from walking on the side of my foot, can't remember the name. (Inside calf area) Surgery was 100% worth it and would recommend as long as you have a good podiatrist. If he went to a podiatrist and they referred him to a psych doc, he needs a new podiatrist. Look for a foot and ankle doc that does surgery. A lot of these podiatrists are just "here's a shot" or "go see this doctor instead" my doc went to a new practice but I wanted to stay within the place that had my records, this doc is a joke he sent me to a vascular doctor because my ankle is swollen....it's tarsal tunnel and he didn't even wanna treat it 😡 I know for a fact because the doc who did my surgery treated me for tarsal tunnel on my surgery foot, the tarsal tunnel now is on my other foot and having the same exact symptoms. He's an idiot doctor.
[l2btrgt] (score 3, diepte 1 OP) That's the worst, I'm so sorry.
[l2by1ki] (score 3, diepte 2) Oh yeah the VA I understand now 😕
[l2cau82] (score 3, diepte 0) I have bunions now because of this place
[l2ef1n0] (score 3, diepte 0) Your husband sounds like he needs a new doctor
[l2brkl8] (score 2, diepte 0) I’ve been limping all day, the pain from my foot all the way up to my butt lol.
[l2cmk3j] (score 2, diepte 1) How much do you weight?
[l2duc68] (score 2, diepte 1) ![gif](giphy|xT3i1dRseCZqoemvT2)
[l2ddv4g] (score 2, diepte 1) This made me want to get a second opinion on a bump I have on my head omg lol
[l2cmi97] (score 2, diepte 1) Which model?
[l2bgyg6] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l2bk1zf] (score 1, diepte 0) Is he working a position where he stands in the same spot all day? My feet hurt like a bitch after working stationary spots compared to walking the floor all shift.
[l2btqng] (score 1, diepte 1 OP) No, unfortunately he's walking all over the place. He's a disabled veteran too, so I feel like he already has a low threshold from the chronic pain he has elsewhere.
[l2btmph] (score 1, diepte 1 OP) I get it and I agree. Have you seen a doctor for your pain? What I don't agree with is his doctor referring him to a psychiatrist instead of a podiatrist or at least exploring other options like custom insoles, etc. I feel like if he saw one that would help bring awareness to his hair like you mentioned.
[l2bxir6] (score 1, diepte 2) Dang😔 probably because I work everyday
[l2eri42] (score 1, diepte 1) Don’t mess around with sciatica pain. I had a pinched nerve and ignored it and lost control of my entire leg and was out for 3 months. Couldn’t move and had to lay in bed and I was like 26 years old. I’m 41 now and still have issues with my back going out randomly. They told me to get surgery back then but I was stupid and didn’t listen.
[l2ess3x] (score 1, diepte 2) Ok thanks, I’ll get it checked out
[l2bx33v] (score 1, diepte 1) And if he has insurance thru Amazon if it's BCBS PPO he does not need a referral.
[l2bxrw3] (score 1, diepte 1 OP) Thank you for your input! I appreciate it! It was his primary doctor that referred him to a psychiatrist. I'll make sure to help him find a good podiatrist. It is through the VA so it's been a huge miss the past two years trying to get good doctors or even just trying to get seen.
[l2c5mre] (score 1, diepte 0) I'm at 2 years and for my first year I was a picker in a legacy building. I walked around 45,000 steps a day and I have always worn the safety shoes. I've never had any foot pain ever. Tons and tons of sciatica pain though.
[l2ckqvp] (score 1, diepte 1) I'm at a station which thankfully has the nice cushioned mats which I'm assuming helps my feet not hurt so bad. My sciatica pain kills me some days though 😭 like wth.  I'll be fine one second until my body is like you thought 😅🫠
[l2c78v3] (score 1, diepte 0) My foot begs to differ.
[l2c7ua6] (score 1, diepte 0) Pick fucking sucks
[l2casn6] (score 1, diepte 0) I think it depends on what ya do...worked pick and pack for  almost 2 years just fine..once i had to rebin 6 to 6 five days str8 for peak it was over for me...my heals hurt so bad now..i had to get accommodation to work on a mat 
This was peak 21..my feet have not been right since
[l2cgq1e] (score 1, diepte 0) Bunions... My grandmother was right.
[l2chucy] (score 1, diepte 0) Depends on each individual's gait when walking. The type of shoe may need changed, insoles may need changed, sometimes tied to tight or to loose, also could be tied to far up or not far enough up the shoe. It's sometimes takes awhile to try and figure out what the issue is but psychological is not it. Pain is fkin pain!! Took me 4 mths b4 I had it figured out!
[l2cj1hj] (score 1, diepte 0) I only had pain working for the first month that was before we even had to wear safety shoes
[l2cjtuk] (score 1, diepte 0) Try different brands of safety shoes. I almost quit with those Reebox then I switched to Skechers it was like night and day.
[l2etn4q] (score 1, diepte 1) If you go to a doctor and complain of having pain and they tell you it’s in your head. You need to fire that doctor and find a new one. 

I went to a doctor and told her that my bones and joints hurt. She looked at me and said “you’re 35. Go home and sleep.” She ran a blood test and said it was in my head. She was adamant that it was just my age. She treated me like a drug seeker and said “well since you want something from me, here is vitamin D.” Her bullshit traumatized me so bad I didn’t go back to a doctor for 5 years.

I finally had enough and couldn’t take the pain anymore and found a new doctor that took me seriously. I had a tumor in my neck that was causing my parathyroids to product too much calcium. Normal limit is about 5. I was at 15. It was killing me, causing my heart to harden, my liver and kidneys to fail. The blood tests I had back at the first doctor showed I had this tumor, she didn’t even look at my results but my new doctor saw it.

I now have permanent pain in my body, my liver function is 64%. That doctor did this to me because she ignored me. If you have pain, never let a doctor tell you it’s nothing and it’s in your head.
[l2cz70a] (score 1, diepte 0) From 255LBS to 250LBS, and after I lost 5 lbs, I feel like it made a huge difference.
[l2d0xy9] (score 1, diepte 0) Psychiatry?? Your husband should see a physical therapist who can do a gait evaluation. I’ve been needing to find one myself 🥲
[l2dnj80] (score 1, diepte 0) I really didn't have any foot pain until after they forced us to wear these horrible safety shoes.
[l2dq9wz] (score 1, diepte 0) Don't know if this helps or not, but the pain in his foot can come from alignment. That's what I have, mine is hereditary. It causes my one foot to go flat when I stand or walk, caused by my knee. No matter what I've tried I leave with pain in that foot. I only work short shifts because of it. I never worked on my feet before retiring and it only bothered me with age. Otherwise I'm good but I only wear Vionics shoes.
[l6cw79d] (score 1, diepte 1) That is why they are giving out Protalus insoles now, they do fix alignment
[l2du9hg] (score 1, diepte 0) Bro needs a foot massage
[l2dug13] (score 1, diepte 0) ![gif](giphy|3oz8xydVl2eBqwqTwQ)
[l2ebzwt] (score 1, diepte 0) I dealt with such intense pain after just being with Amazon for 3 months as a stower on an OP that I was constantly  taking VTO or using my pto as fast as it built up. After seeing a podiatrist and learning I have fallen arches (had high arches as a kid), my podiatrist suggested shoes from a company called orthofeet.com. I have 2 pairs and they are GREAT! 

The shoes that we get the vouchers for are GARBAGE. I went through buying 4 different pairs initially, thinking I just had the wrong ones before I saw the podiatrist.
[laonm22] (score 1, diepte 1) Yep those shoes are cheap, hard garbage causing deformity to your feet.
[l2egc2x] (score 1, diepte 0) One of my legs is slightly longer than the other. Probably by a couple of millimeters. Most of the time it doesn’t bother me. But I moved to a different department that involved a lot of walking. 

During our 15 min breaks I could barely stand up after sitting down. It was extremely painful, it felt like my ankle was going to snap if I put weight on it. 

Anyways I solved this by putting an insole in one shoe but not the other.
[l31tnuw] (score 1, diepte 0) it's 100% real. Get some good insoles.  I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[laomu1l] (score 1, diepte 0) That's why they their employees "free" shoes. They know that job is an overall kill on the body. They will do anything to appear to be an employer concerned about the employees. They just want you to grind down to your bones and joints and walk 10 miles and lift items well over 50 pounds. This company is the mastermind of a sadistic, greedy lunatic.
[l2c1x4k] (score 0, diepte 3 OP) Oh haha I'm 100% sure he did something like that. He's almost always making jokes, especially dark ones. That's his kinda humor I guess. What shoes are you currently wearing or brand has helped the most for you?
[l2cozcj] (score 0, diepte 0) Are you a woman or a man? How big are you weight wise and height wise? How big is your husband weight wise and height wise? 

Do you both work the same department? A lot of factors to consider here. In your husbands case I'm gonna assume there was a good reason his doctor reffered him to psychiatry. 

Still though foot pain is normal and for most people no it's not gonna be all in their head. Also just because there may be a psychological aspect doesn't mean the pain isn't really there, your mind can do a lot of things to physically fuck you up. 

Yes things like insoles etc can and do help but still sometimes foot pain happens.
[l2cak00] (score -2, diepte 0) Try losing weight

=== THREAD suydq9 ===
SUBREDDIT: r/FASCAmazon
DATUM: 2022-02-17  SCORE: 37  REACTIES: 45
TITEL: Fuck safety shoes.
POST (source_id=post):
I miss my ultraboosts. My fuckin feet hurt worse than they used to after 4 days and im not even done day two.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hxepkbd] (score 12, diepte 0) Get Reebok sublite cushion work. .5 size up.
[hxe8ffb] (score 11, diepte 0) When your 500 pound supervisor steps on your foot you'll be glad you wore them.
[hxeihnb] (score 10, diepte 0) For everyone here complaining, managers think this sucks too. Your best course of action is to complain to the right people. Your site can’t do anything, write emails to your WHS Director or VP and your operations director or VP. Im worried that we might have fewer toe injuries but more foot injuries from heavy uncomfortable shoes.
[hxcsca5] (score 9, diepte 0) I’m not looking forward to this being enforced. Also my feet have never had anything dropped on them or been in danger. My head on the other hand has had shit dropped on it at work. It’s so annoying
[hxeqv4q] (score 9, diepte 0) "Ay, fuck you buddy!"
-Shoe
[hxdbq7x] (score 7, diepte 0) I want some Heelys. I know Tony would be down with that
[hxebstp] (score 6, diepte 1 OP) Can still break your shit in these uncomfy ass things.
[hxfl4up] (score 6, diepte 0) How are they enforcing the rule at your building? Are they just asking you if the shoes are steel toe or do they literally poke ur shoes?
[hxfaxda] (score 5, diepte 1) “You’re not my buddy, guy!”
[hxdy4c0] (score 4, diepte 0) Get an accommodation from your doctor.   That’s the solution to every problem you encounter at Amazon.  ;)
[hxf7lxo] (score 4, diepte 1) Heavy? Most of these are composite and not steel.
[hxezgry] (score 4, diepte 0) I just got the Vista Energy 2s or w/e and they're the first shoe to be comfortable to me after trying all of the popular Reebok ones
[hxcxrjb] (score 3, diepte 0) I got me the Reebok ones and the first week killed my feet but they finally broke in and I did buy some copper fit insoles at Walmart for $10
[hxdtxiz] (score 3, diepte 0) I'm on my 6th pair of safety shoes (in 2 years) to make my feet comfortable. First 3 pairs Timberland Pro Reaxion, 2x 6" version, 1x sneaker version both are incredibly uncomfortable, then I went with Keen Utility Flint II Sport, two pairs, first pair is comfortable, 2nd pair isn't. Now I have Timberland Pro True Grit 8" boots and they are like clouds (heavy clouds), but super comfortable. I bought them out-of-pocket though. My site's Safety and ASC go around tapping toes, so you'd be out of luck with the cheap Walmart hack.
[hxe6lc3] (score 3, diepte 1 OP) How do i get an accomodation to wear normal ass shoes? Looks to me case law has a history of siding with the employer when it comes to "PPE" and ADA exemptions. Specificallly when it comes to footwear
[hxezez5] (score 3, diepte 2) It's not a legal situation, it's just getting medical documentation for accommodation that Amazon will usually work with
[hxfacvl] (score 3, diepte 0) Cop some furuian steal toes off of Amazon. You can thank me later
[hxcrznz] (score 2, diepte 0) I think that policy sucks, but it’s only time until everyone finds a way around the system
[hxd9ott] (score 2, diepte 0) You can just buy some nice comfy boots and put memory foam inserts. I got red wing with their rw2200 memory foam insoles and they are the best. As long as they have safety toe you can get whatever you want.
[hxi07jm] (score 2, diepte 2) I don’t know the details of the medical issue but one of my associates has an accommodation to wear specific sneakers (Nike not like orthopedic shit or something) because the saftey shoes hurt their feet.
[hxemsuv] (score 2, diepte 1) Had a pallet fall on the top of my shoe away from the toes
[hxfjzr8] (score 2, diepte 0) Bro after the first week and you get through all your blisters they feel like a dream, trust me
[hxgzp0x] (score 2, diepte 1 OP) I guess they arent
[hxh2gg7] (score 2, diepte 2) Well then problem solved. Just go buy a pair of shoes that aren’t obviously non safety shoes. So avoid brands like Nike and adidas probably
[hxcrmcf] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[hxeza3x] (score 1, diepte 2) Get superfeet or power step insoles.
[hxgd9w6] (score 1, diepte 2) A pair of running shoes weighs about 10oz, safety shoes weight about 20oz, steal toe weight quite a bit more but composite are still 2x the weight of what most people are wearing.
[hxi6ojb] (score 1, diepte 3) It really depends on the area that you work in. I work in sortation mainly staging and outbound and used to wear running shoes.  It was nice, but in terms of fatigue or wear on my feet after switching to composite safety shoes I really don’t feel any difference. I would actually wear them outside of work because of how comfortable they are.  In terms of safety, would you rather be nursing a broken toe and be out of work or be icing and resting your feet because of fatigue.  That is why you can alway add insoles to help with the fatigue and make them more comfortable. Weight wise it doesn’t really make a difference between running shoes and composite safety. As of writing complaints to get this changed I don’t think a lot could be done since Amazon is big on safety. I also worked inbound and was glad I had safety shoes on when I was unloading onto the belt. It is really about prevention and avoiding safety mishaps.
[hxfu9xa] (score 1, diepte 0) Get the sketchers hightop
[hxijcjh] (score 1, diepte 1 OP) Thank you i bought some 30 dollar jawns off amazon. Smart feet or some shit. They r bunk.
[hxi19lc] (score 1, diepte 0) I got them size bigger and wide and mine are not so bad. They feel like I'm walking on boats but theyre not horrible like the first pair lol
[hxihiew] (score 1, diepte 0) They may start informing Zappos shoes at my facility, if so I’m leaving
[hxjydbw] (score 1, diepte 0) Funny people upsize when I downsize and shit is still too big...but I don't like feeling my feet move around in my footwear....unless I'm barefoot...but can't do barefoot for 10 hour shifts 12 hours a day w/o destroying my feet.... 

I need an accommodation because of my ocd tendencies but that's not a thing I can get 😄
[hzh2vvw] (score 1, diepte 1) The issue isnt the shoes. You are undoubtedly wearing athletic socks when you need to be be wearing thick hiking socks. This alone will make your feet not hurt
[hzic70t] (score 1, diepte 2) I undoubtedly am not wearing athletic socks and wear boot socks and various forms of thick socks.
[hziw0nf] (score 1, diepte 3) They dont have any thin parts for ventilation? Its fairly difficult to find quality work/hiking socks from selections that most stores carry. Id suggest doubling the socks up since youre still having issues. 

Ive worked in construction for years and I adamantly believe that workers past the time required for adapting to the work should not be experiencing  any pain beyond soreness similar to the day after a light workout.

Otherwise id honestly suggest looking into your health. Even the beginning stages of pre-diabetes and/or hypertension will severely affect how your feet handle a days work. One sign of this is oddly formed and colored callouses.

&#x200B;

anyhow just trying to help.
[ike0lkw] (score 1, diepte 0) Ok I just got safety shoes for my work (amazon) I feel I gotten a Jones fracture from them and the reason I feel this way is because I had wore my shoes up to this point with no issue ever since I switched my feet been hurting and then a month after I found my foot was broken even though nothing had fallen on it the only change I've made was those damn shoes. The shoes I had on before were comfortable I could move my feet, they could breath and I felt no pressure on them. I seen other people who would put on these shoes and their walk would be different from their usual walk these safety shoes are a hazard
[hxdbkg3] (score 0, diepte 1) Yeah , hard hats would make more sense
[hxebx40] (score 0, diepte 2 OP) I agree
[hxeav5p] (score 0, diepte 0) Your foot is gonna hurt a helluva lot worse when something falls on it an breaks it. Stop crying
[hy56mt1] (score 0, diepte 1 OP) My timbs from zappos feel like bricks
[hxds009] (score -1, diepte 2) Don’t matter to me. Lol I don’t work here as of late week. I did buy some shoes two years ago from Rebox (sp) and I liked them 
But if work shoes bother me I step on the back of the heel and make them slides personally. I’m wearing them 🤷🏽‍♀️
[hxdvrei] (score -1, diepte 1 OP) Cant find the insoles you speak of anywhere. And most safety shoes suck ass
[hxern1n] (score -1, diepte 2) Go to your doctor and ask? They'd likely know.
[hxdfaty] (score -4, diepte 1) Yeah it's called buying shoes at Walmart and not telling anyone they aren't steal toe. What are they gonna do? Tap your shoe?

