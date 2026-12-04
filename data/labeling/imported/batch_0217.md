# Label-batch batch_0217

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
Schrijf het resultaat naar `batch_0217.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 19aah5p, 3t49yo, 16uwz8f, qrc7l4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 19aah5p ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-01-19  SCORE: 26  REACTIES: 49
TITEL: Best house slippers for feet problems?
POST (source_id=post):
I have high arches and feet problems to where I normally need to have special insoles and so far every house slipper I’ve tried has ended up with me having aching feet when I finally get off them at night. I work from home half of the time and I have a 3 month old who I’m constantly walking around or on my feet for. I’ve just bought and tried the dearfoam papa bear slippers I saw at Walmart and they’re better than the bombas gripper slippers I’ve also tried from a cushion standpoint; but I can tell they aren’t really a wear every day for long periods type of slipper. 

Any recommendations would be great!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kijpvnv] (score 27, diepte 0) Birkenstock clogs
[kijre6l] (score 21, diepte 0) Halfingers. I have very high arches and they support them beautifully
[kijrb0b] (score 19, diepte 0) I highly suggest OOFOS sandals! They are extremely comfortable with a high arch and light weight
[kijnpkb] (score 15, diepte 0) Try Crocs.
[kijw3ot] (score 10, diepte 2) I'd just get the Boston shoes and use them as slippers if thats the case.
[kikrpq8] (score 8, diepte 1) I use the Arizona's as house shoes. Worn with socks, they're still warm enough for cold weather (inside!).
[kijuffh] (score 7, diepte 0) Haflingers
[kiklz6a] (score 6, diepte 0) Then why do you not get insoles for your slippers?

Giesswein for example has removable insoles.

I love glerups, because of their natural form, they shape to your foot, but they will not prevent  issues, if you need insoles to counter your feets natural resting position.
[kijzr0h] (score 4, diepte 0) Birkenstocks with socks.
[kikch7y] (score 4, diepte 0) Birkenstock Zermatt have very high arches and I live in them at home but unfortunately they are not BIFL. I got about 3 years out of my first pair.
[kijrn71] (score 3, diepte 0) Saddleback Leather slippers
[kijwgfu] (score 3, diepte 0) Chacos slippers
[kik1f6u] (score 3, diepte 0) Olu Kai slides/slippers. My orthopedic recommended them for me because I have plantar fasciitis.
[kiklscw] (score 3, diepte 0) Hoka recovery shoes! I've only had mine for a year or so but they seem to be holding up very well
[kil0n9b] (score 2, diepte 1) They're great, I have a pair of ESD Boston as my house shoes and even after a few years they still look like new.

After a while, the sole molds to the shape of your feet, so while they may be uncomfortable in the beginning, they will turn extremely comfortable pretty quickly.
[kil9tzd] (score 2, diepte 1) Same!! And you can wear them with socks or not depending on time of year
[kikw72o] (score 2, diepte 0) Choose Start->Shutdown on your computer is my advice.

Your options:

1. Continue wearing house slippers and having problems.
2. Buy shoes designed for custom orthotics that fit your needs/budget and use those as house shoes.

If you think there are slippers out there that will magically work for you and your specific foot issues,  you will have to try on 1000 pair Cinderella style until you find the one that suits.  And protip:  orthotic slippers are not a thing.  Any advice given here, which seems helpful is not as fitment/feel is a personal metric which has 0 applicability to you/your issues/your feel.
[kilvnxa] (score 2, diepte 0) I have the shearing-lined booties from LL Bean (forget what they’re called, I’ve had them for so long) for warmth but there’s no support. I just put in regular arch support inserts.
[kim9vkk] (score 2, diepte 0) Vionic! I lived in Vionic’s Gemma slippers while recovering from plantar fasciitis. 

You could also get slippers from Kuru. 

Both have solid arch support and heel cups. 

From either brand you can get a cozy slipper with a firm, well-formed sole with support. If you need support, foam and cushy soles are not your friend!
[lp3x6fo] (score 2, diepte 1) Agree, mine are going on 4 years and still in perfect shape, I wear them at least 16 hours a day and have a multitude of foot issues
[kijln6m] (score 1, diepte 0) Hello /u/HoddyGaming! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[kik31nv] (score 1, diepte 1) I like crocs cus you can wash them so much. Ex, cooking with them and having spills
[kik6dpy] (score 1, diepte 1) I like crocs for indoors, but sadly it doesnt take too long for the bottom soles to go bald and be slip hazard
[kinsbv3] (score 1, diepte 2) Idk what you’re doing indoors in your crocs that’s causing them to wear that quickly. I’ve never had that happen. Been wearing the same pair around the house (and I wfh) for 4-5 years now & they just barely started showing wear recently.
[kinc198] (score 1, diepte 1) Agreed, they make fleece-lined crocs that are perfect as slippers. Great cushion and arch support .
[kijuk7f] (score 1, diepte 1) love them but the slippers seem to wear out quick for the price and the insoles can't be swapped.  :(
[kiltihd] (score 1, diepte 1) I have my eyes on a pair of slipper style Oofos with a fuzzy insole. I wear my slide sandals every day but my feet get a bit cold in winter! 

Seriously, I have severe arthritis and Oofos keep me up on my feet for longer. Worth every penny!
[kisj3v6] (score 1, diepte 1) Another vote here for Oofos. Got me a pair of Ooahh slides during Black Friday and couldn’t happier with the upgrade.
[kijzorc] (score 1, diepte 1) Got a pair for Christmas. They are great!
[mlksx41] (score 1, diepte 2) [https://www.reddit.com/user/Defiant\_Fix8658/comments/1jsa01b/best\_house\_slippers\_for\_feet\_problems/](https://www.reddit.com/user/Defiant_Fix8658/comments/1jsa01b/best_house_slippers_for_feet_problems/)
[kikoph5] (score 1, diepte 1) Yep. And they last for years and years. I have a pair that are probably 10 years old. The pair before that lasted 20 years or so.
[kilnqfu] (score 1, diepte 1) Just ordered a pair for my wife. She’s has high arches too. Thanks!
[lyj5gre] (score 1, diepte 1) how can I find out how much they weigh. I have a weak leg and find it hard to lift my foot.
[kijtbll] (score 1, diepte 0) Birkis
[kijx01q] (score 1, diepte 0) Hardliners - they last like 10 years, but crocs and burka are both great too
[kik27ku] (score 1, diepte 0) My feet are ridiculous, and we have a mutual dislike of each other as well as 99% of all shoes. It's mostly due to my skyscraper-high arches and a broken bone deciding that it would heal when it was good and ready. For when it's not cold, I wear Oofos flip-flops pretty much the entire time I am awake. They are seriously amazing. When it's chilly, I swap the flip-flops for the Encore Ice from Merrill. They are especially awesome because they are real shoes with a good sole, so you can walk right out the door when the dogs demand to go outside or you have to run to the grocery store. Neither are actually house slippers, but they work great so I can be lazy and not change my shoes when leaving the house.
[kikmqmh] (score 1, diepte 0) Ditch slippers. Try slip on shoes you only use indoors. Bought some from Allen Edmonds, been super happy with em. 

Far more supportive than slippers. Less difficult to put on or take off in a hurry.
[kiks2ol] (score 1, diepte 0) Taos 100% wool clogs. Idk about the BIFL but they are super comfy, warm but not sweaty, and seem high quality. I live in mine.
[kikudn0] (score 1, diepte 0) Stegmann
[kil4sj0] (score 1, diepte 0) Not “slippers”, but I bought a pair of adidas ultraboost for inside the house only. If you leave the shoe strings very light, then they slip on and off easily.
[kil4zfg] (score 1, diepte 0) Just get some crocs
[kilb48e] (score 1, diepte 0) If you also need warmth, I would suggest Keen Howsers. They are extremely warm, durable, and have a removable insole, so you can add whatever arch support you need.
[kilghf3] (score 1, diepte 0) I work from home and I have tried so many.  Vionic slippers have the BEST arch support. OOFOS are also a good option but I still think the arch support in vionics is better. I wore OOFOS for like 7 months after I tore my Achilles because it was easier on my heel. But now that my heel is better, I’m back to the vionic slippers. They’re a little pricey, but totally worth it since I wear them everyday.
[kill3fq] (score 1, diepte 0) I have similar feet problems. I have a set of Geckoman slip-ons that I use for house shoes and I’m pretty happy with them. I’m about a year in on first pair.
[kilumd9] (score 1, diepte 0) Ooooor just have a pair of shoes that you know are comfortable dedicated solely to house wearing 😊
[kiqmh1h] (score 1, diepte 1) I also use ll bean slippers with insoles. I have the venetian style with supefeet.

Our current place has concrete floors so I knew I needed to splurge a bit on foot wear.
[kilyf9j] (score 1, diepte 0) I got some Aetrex at my podiatrists office. So far I love them. Wear them all the time when I am home. I especially love that my feet and back don't hurt anymore after standing while cooking and doing dishes.
[kiogmzy] (score 1, diepte 1) Seconding Vionics. I have high arches and a bevy of feet issues and super sensitive skin on my feet. Vionics are perfection. I have the ones with open toes and an adjustable strap and they are amazing. Very durable, as well.
[lp4o1nh] (score 1, diepte 2) I have worn the fabric on the footbed threadbare on one, so now it’s only comfortable to wear in socks, but I would say it was still well worth it for recovery. 

I did buy another pair.
[kjhalv8] (score 1, diepte 1) > (My personal, non-medical opinion)

That's clear lmao
[mj42fdg] (score 1, diepte 1) You may be right in some respect, I've no problems wearing no footwear - beginning to find I get problems with some footwear. Only thing is me floors are wood and can be a wee bit cool.
[kinosc1] (score 1, diepte 0) I wear Crocs in my house. They are nice because when you inevitable wear them outside you just shower in them to clean them
[kintdxk] (score 1, diepte 0) Halfingers… but they only last a few years for me
[kinvj6z] (score 1, diepte 0) Chacos. And socks. I'm 43, it's allowed.
[kiny28p] (score 1, diepte 0) I love Oofos
[kjhapn1] (score 1, diepte 0) Not sure about the feet pain stuff or arches, but just as a general recommendation for slippers that I'd recommend, I've been super happy with [Acorn Mocs](https://www.acorn.com/products/mens-acorn-moccasin-slipper?color=ACF), and they've lasted me a good number of years
[lrt4gim] (score 1, diepte 0) I suggest Orhrofeet brand they're awesome
[lvjtmv1] (score 1, diepte 0) Birkenstocks
[m6ixrwv] (score 1, diepte 0) Have you found a good slipper yet? I'm considering [these New Balance](https://insightinterlink.com/new-balance-mens) shoes for better support, but not sure if they're ideal for home use.
[m6iyz6v] (score 1, diepte 1 OP) I have been using the new balance recovery shoe thing when I’m walking around the house more and then just some bombas gripperbslippers when I’m not walking much
[nabvmms] (score 1, diepte 0) I have flat feet and post Lisfranc surgery which now have arthritis.  Looking for a good supportive slipper that has rocker sole also.
[kimwjr1] (score -1, diepte 0) Socks. People have been walking around barefoot or barely shod for millennia. All the cushion and arch support in modern footwear cause the muscles in our feet to basically atrophy. (My personal, non-medical opinion).

=== THREAD 3t49yo ===
SUBREDDIT: r/Frugal
DATUM: 2015-11-17  SCORE: 24  REACTIES: 49
TITEL: What reasonably prices shoes have you owned that have lasted a long time?
POST (source_id=post):
I'm so tired of buying $40-50 sneakers and $50-70 dress shoes that start to fall apart after a year or so of regular use. I'm willing to pay more for good shoes if I know they will last, because that is actually the more frugal thing to do. Terry Pratchett said it best:

> The reason that the rich were so rich, Vimes reasoned, was because they managed to spend less money. 
> 
> Take boots, for example. He earned thirty-eight dollars a month plus allowances. A really good pair of leather boots cost fifty dollars. But an affordable pair of boots, which were sort of OK for a season or two and then leaked like hell when the cardboard gave out, cost about ten dollars. Those were the kind of boots Vimes always bought, and wore until the soles were so thin that he could tell where he was in Ankh-Morpork on a foggy night by the feel of the cobbles. 
> 
> But the thing was that good boots lasted for years and years. A man who could afford fifty dollars had a pair of boots that'd still be keeping his feet dry in ten years' time, while the poor man who could only afford cheap boots would have spent a hundred dollars on boots in the same time and would still have wet feet.
> 
> This was the Captain Samuel Vimes "Boots" theory of socioeconomic unfairness.

http://www.goodreads.com/quotes/72745-the-reason-that-the-rich-were-so-rich-vimes-reasoned

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cx2zv2p] (score 15, diepte 0) British made Dr Martens. I'm on my 2nd pair since 96.
[cx3fbtq] (score 6, diepte 1) Clarks.  You can find 20% off coupons all the time.  They're SO comfortable and stylish too.  Love them.
[cx2zmui] (score 5, diepte 0) I have red wing boots that I love. I've rotated thru 2 pairs at a time for the last decade. Most of that as a cable guy.

I'd say they last about 4-5 yrs of avg wear, 2-3 yrs of tough wear.  Then you just resole them.  :)

I'm sure the shoes would be similar.
[cx3707j] (score 4, diepte 0) What about women's dress shoes? I'm seriously struggling on that front. Any input?
[cx3ethb] (score 4, diepte 1) Bass Shoes.  It's all leather / dress shoes.
[cx3suz4] (score 3, diepte 1) All hail the Docs! I have two pair of English made I bought in 1993 and if I could be bothered to polish them would look near new to this day!
[cx46nei] (score 3, diepte 1) Cole Haan. Hit up ebay or Nordstrom Rack for the best prices. Mine last 3 years of 6 days/week use, or until the dog eats them.
[cx3a4yf] (score 3, diepte 0) For dress shoes look for shoes with goodyear welt construction and full grain leather uppers.  You'll get several years out of a pair before they need resoling, and they should stand up to 2-3 resolings before the uppers wear out.  Charles Tyrwhitt, Meermin, and Allen Edmonds (on sale) are the entry level for those types of shoes.  Yes they cost about $200 a pair, but over their lifetime they can be much cheaper than low end dress shoes.  Plus, they simply look much better than cheap genuine leather shoes.

As for sneakers, they aren't meant to last.  The support system gives out after 300-500 miles on good pairs.  Spending $200 on sneakers won't make them last any longer than the $50 discounted pairs you're likely buying.
[cx380vj] (score 2, diepte 2) Some of them are made in Thailand (I think it is, somewhere out in that direction, don't have my boots near by to check) so now they have a range that's called "Made in England" and the 1460 ones are called Vintage. They're also more expensive.
[cx3i4mb] (score 2, diepte 2) I have a pair of Clarks that are 4 years old and you can barely see any wear on on them. Comfy and durable.
[cx37q5y] (score 2, diepte 0) If I'm going for tennis shoes, I'll save up the $70 for my Nikes. Maybe it's because I don't run THAT often, but I've been on the same pair for a good five years now. And my feet are so small that I can buy from the kids sizes and save a good five bucks or so. 

If it's just casual shoes I HEAVILY rely on my Converse and will swear by the brand. I've seen them as cheap at $19.99 on super sale, and only as expensive as $50, but they aren't that hard to find on sale and they last YEARS. 

I don't have a say in dress shoes, I'm a lady and I barely even know what good heels are so that is all my shoe knowledge for you.
[cx3i2rv] (score 2, diepte 1) Really? I can only get about 8 months out of a pair of converse before the sole and canvas start to separate. Maybe I have a shoe killing gait, lol!
[cx48v45] (score 2, diepte 3) Didn't mind the lack of arch support in my teens, but in my late 20s I am beginning to realize how important foot care is. I might pick up the Converse 2.0 after I read some reviews.
[cx3er5n] (score 2, diepte 0) Allen Edmonds dress shoes or most any other shoe that can be resoled. You can learn more at /r/goodyearwelt. They frequently have sales as well, or do what I do and try to buy seconds quality, which are simply shoes with slight imperfections from the factory that may not even be noticeable to the untrained eye..
[cx3f8jh] (score 2, diepte 0) I have a pair of Sketchers, leather similar looking to Dr Martens that ive had since 9th grade.  At one point the rubber sole came loose from the shoe and I had it repaired by husband, not sure what he did but he fixed it...I still wear those shoes and they are coming up on 15 years old.  I think my mom paid $40 bucks for them...

Then when I was 19 I was a CNA & a waitress and on my feet all the time and I heard Dansko was the ultimate in comfort and durability.  I dropped nearly $300 on that pair of shoes and they look just as good today as they did nearly 10 years ago.  

Then I regularly buy Birkenstock sandals (I need great arch support), I imagine those would last me longer if I could manage to not get them wet but inevitably at some point in the summer they get submerged and the cork cracks.  I hear you can just get a new foot bed, that the company does it for cheap...but I haven't done that.  I just keep the worn out/cracked ones for my dirty summer work and buy new ones and promise myself they wont get soaking wet.  Anyways, Birks generally last me about 2 years, and I drop 80/120 dollars on them, not real durable for the price but my feet love them.
[cx44xrs] (score 1, diepte 1 OP) Can Red Wing boots double as hiking boots or is that not recommended?
[cx4gkrd] (score 1, diepte 2) I just wear them all the time. But I don't recommend them for horse riding. toes are too wide, your feet get stuck in the stirrups.

I'd wear them hiking, as mine are waterproof past the ankle, comfy, and I've never had much of a problem slipping.

But I'm not a big hiker, just short trail walks.
[cx33mk7] (score 1, diepte 1) Are they not all British made? I'm just wondering if I need to check on that before I buy a pair.
[cx3m79s] (score 1, diepte 1) I second this: I  have a pair that I bought when I was 18, and still have them, 12 years later! :) They cost me about $110 and besides maybe just now needing new insoles, are still in GREAT condition... I also bought the shoe maintenance kit though, and wax them up once a year or so (so that the snow and salt don't ruin them).
[cx4w63y] (score 1, diepte 1) Also check on Amazon when buying these. Usually at least $40 cheaper
[cx30ihz] (score 1, diepte 0) If you are looking for something cheaper than Red Wings, try issued tan combat boots.  I wore a pair everyday for 2 years (I'm super hard on boots) before they started to wear out.  You can probably get a next to new pair from surplus.  I know I don't ever wear the winters, so I always give them to friends.
[cx36cg1] (score 1, diepte 0) rm williams can last 20-30 years if you take care of them. but even in australia they run 350-400 AUD and overseas even more. something to consider I guess, not sure what your budget is or where you live. my logic is that if you determine reasonably priced by dividing price by years of wear you're looking at 400/20 = $20 AUD per year.they are also versatile and can be worn to a range of informal and semi-formal occasions.
[cx6jsfh] (score 1, diepte 1) Happy Cake Day!
[cx3a3c9] (score 1, diepte 1) Not cheap, but Munros tend to last forever.
[cx4w8uv] (score 1, diepte 1) I buy most of mine from the last chance sale at Aldo outlets. They're usually marked down to $20-40 with an additional 30% off and sometimes more. I found $220 boots for $40 and tons of other shoes for less than $30 and they're great quality and look good with everything
[cx3xam0] (score 1, diepte 2) Maybe. Could be my tiny feet. But I wear my Coverse to work every single day (office environment, but they still get daily use) and I've been on the same paid for a solid three years by now.
[cx44wva] (score 1, diepte 2 OP) Same here, maybe a year tops out of my chucks before I get holes in the soles. And they have zero arch support!
[cx390wb] (score 1, diepte 0) I bought some Steve Madden Roloo shoes back in 2002 I think. They were so comfortable, I wore them out on my travels over the next few years, that I ended up buying three more pairs. I've worn through a second pair and are on the third now... One more brand new pair, then I'll have to start looking for new shoes to thrash...  That said, I mostly wear Havianna flipflops/jandals now. Think I'm on my third pair of those two... They last fairly well.
[cx39gh4] (score 1, diepte 0) I bought a pair of New Balance in 2003 and they still look new and are extremely comfortable.
[cx3bkg2] (score 1, diepte 0) Shoe goo, in a layer the builds up a properly cleaned worn down sole. sticks well and adds a lot of life to sneakers. 

 Assuming that you're wearing them down because you get a hole in the forefoot or heel.  Obviously, your weight and use case determines if this is a good idea. If all the foam is completely broken down or the upper is messed up,  put something else on your feet, (or get sorbothane insoles)
[cx3c0pp] (score 1, diepte 0) I have a pair of Timberland boots that I got at and outlet store over 10 yrs ago.  Still kicking.  Just need to get some new insoles for them.
I have worn them almost daily all Fall and Winter in New England.
[cx3c4xy] (score 1, diepte 0) I have my aasics from 7 years ago.  Paid 129.
[cx3cl6a] (score 1, diepte 0) You can find your own sole glue and materials online and add that immediately. You'd end up wearing that down before you wear down your regular soles that come with the shoes.
[cx3d3ax] (score 1, diepte 0) Nike runners last & last. Most more expensive dress shoes will last when maintained - I have some Ted bakers that I like and have had for a couple years now.
[cx3e48q] (score 1, diepte 0) Asics Gel-venture 4. Cost me $70 three years ago and get daily use, they've seen adventures all over the world with lots of walking and still have tons of life left in them. They even tolerate machine washes perfectly so they don't smell like old roadkill after a few days of hot weather adventures.
[cx44v4t] (score 1, diepte 1 OP) The Amazon reviews look really good at first blush with 2,000+ reviews and 4.5 stars. But it's disheartening when 5 of the top 6 "most helpful" reviews are 1 or 2 stars talking about how bad the soles are.
[cx3mi1o] (score 1, diepte 1) I spent about 600 on One brown and one black pair of Allen Edmonds when I entered the work force about 6 years ago. Still going strong and I still get regular compliments on how nice they are.
[cx44tfp] (score 1, diepte 1 OP) I just spent like 2 hours on that subreddit. Thanks for the recommendation!
[cx3hxqn] (score 1, diepte 0) I wear hiking boots pretty much year round, at work and in my personal life. I also have one foot with issues due to lots of broken bones. I wear Merrell's and Keen's. Love them both. They last for ages and are comfortable long term. Happily pay $200 for a pair every third year or so. I generally buy new ones before they wear out because the support is better.

For sandals and summer shoes I wear crocs (not the ugly traditional ones) I know they have a bad rep but they are the most durable and comfortable shoes. I have sandals from them that are 5 years old and have zero wear and tear.
[cx3nsh3] (score 1, diepte 0) Bought some suede loafers from L.L. Bean that have lasted me about 10 years. Think I paid $65 for them originally.
[cx47lzf] (score 1, diepte 0) My sketchers running shoes. I've pretty much worn them everyday for almost 2 years and can still wear it one more year with it looking kinda new.

EDIT: Cost me $70
[cx4wbza] (score 1, diepte 0) DSW is a good place to find men's shoes on discount. I recently took my boyfriend and got him some real nice Italian dress shoes for $30 instead of $120. Clearance is your friend
[cx55l7a] (score 1, diepte 0) New Balance 574's
[cx61pd9] (score 1, diepte 0) Military surplus combat boots. Been wearing this pair for the past 4 years.
[cx3bppb] (score 0, diepte 1) Paratrooper boots like http://www.corcoranandmatterhorn.com/Item.asp?Style=1500&CategoryID=28&Gender=M 

Are us made, cheaper and consistently good. If you ask me a little bit better stylewise

=== THREAD 16uwz8f ===
SUBREDDIT: r/Nurses
DATUM: 2023-09-29  SCORE: 8  REACTIES: 49
TITEL: Favorite shoes?
POST (source_id=post):
Hi, just wondering everyone’s favorite shoes? I’ve tried brooks, they killed my feet. Hokas we’re okay but didn’t last me long, oofos clogs we’re great but I’m hoping to find a sneaker

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k2npviy] (score 8, diepte 0) The key is to find a nice expensive insert and then you can wear any crappy shoe comfortably. I’ve used Protalus inserts for a while and like them.
[k2pmwq5] (score 5, diepte 1) This should always be the top answer. Brooks, Hoka, Nike, blah, blah all make so many models of shoes that brand doesn't matter.
[k2nt5p7] (score 4, diepte 0) New balance 9060s work for me. 10-15k steps a shift.
[k2p189m] (score 4, diepte 0) It doesn’t matter what works for anyone else. What matters is finding a shoe that provides the right ratio of support and cushioning for your feet. Go to a store. Get fitted. Buy the shoes there.
[k2nrumu] (score 3, diepte 0) I used Danskos for most of my life. I loved them, my back never hurt. However they were too heavy/clunky for how much I was working during the pandemic so I tried generic sneakers, Balas, Nikes, and finally settled on Cloves.


 I LOVE them. They last me about 10 months - a year. I sized up from 9.5 to 10.5 for my wide ass feet. Highly recommend. They're light, the sole insert is supportive and they don't squeak. Easy to clean, fun colors, good customer support.
[k2o4sn9] (score 3, diepte 0) I’ve been wearing on clouds and love them!
[k2o7iiz] (score 3, diepte 0) Altras are my favorite. I buy three pairs at a time and wear a different pair every shift I work in a row. Running shoes need time to decompress between wears.
[k2np72x] (score 2, diepte 0) I've had good luck with New Balance. Unfortunately the more expensive ones are their most comfortable.
[k2oin6d] (score 2, diepte 1) I agree. I have two insoles from fitmyfeet. Had them for years and they make a huge difference.

I also will recommend compression socks. Procompression is good. Just want til they have a sale cuz they're pricey if not.
[k2oy9pg] (score 2, diepte 1) I also have Cloves and love them
[k2o256f] (score 2, diepte 0) Vans with the comfort insole.
[k2o6stl] (score 2, diepte 0) Doc martens work shoes with a nice insole. They last a long time, made to work and are easy to clean
[k2og4u3] (score 2, diepte 0) Loved my Danskos for years. Now, I have moved to Dansko tennis shoes. Love them!
[k2ot5uo] (score 2, diepte 0) Brooks are not the most fashionable but they have been some of the most comfortable!
[k2qf34x] (score 2, diepte 1) I have no idea why people think going into nursing as a career suddenly makes your feet uniformly suited to a single type of shoe.  That’s not how uniforms work.
[k2s1ety] (score 2, diepte 0) Been wearing the same no bulls since pre-Covid.
[k2v6o7z] (score 2, diepte 0) Birkenstocks! I wear the profi birki and they’re amazing. Best part is you can cavi wipe them off.
[k2ppn38] (score 1, diepte 1) This is the only thing that makes Cloves wearable. The stock inserts are literally paper towels. With the inserts they feel great and easy to clean
[k2puydm] (score 1, diepte 2) I agree and I can even make Clive’s work with a cheap memory foam insert. Can’t beat them as lightweight and waterproof
[k2ssqgy] (score 1, diepte 1) Love cloves! However, idk how many others have experienced this, but my feet are WET from sweating and having no ventilation from them! I love love love them for comfort, wipeability, and colors, but my feet don’t breathe in them! Does anyone else have this issue or am I the weirdo? Lol
[k2nvelr] (score 1, diepte 0) Altra Olympus Vias. They are expensive, but my ankles think they are worth it.
[k2pn3cm] (score 1, diepte 1) Work boots are the way to go. Danner Calipers 6" with safety toe for me. Waterproof, slip resistant, great ankle support, and safety toe for clumsy me. Tufftoe to protect the leather up front and Superfeet Orange inside.
[k2pu3t6] (score 1, diepte 2) I got told off for my boots cus I wore dresses and looked to alternative haha
[k2qggm8] (score 1, diepte 1) Never heard of the brand, but allowing your running shoes to rest between wears is SOOO important! I have 3 pairs of Hoka Bondi that I do this with.
[k2o9ihn] (score 1, diepte 0) New balance and Brooks.
[k2oca1w] (score 1, diepte 0) I wear Hokas religiously for many years or I hear Brooks are very good too!!!
[k2oto5h] (score 1, diepte 0) I used to get Asics and Brooks but the quality has gone down. I now wear Allbird or Hokas and rotate between 3 pairs of shoes
[k2p4oaf] (score 1, diepte 0) I love my Altra tennies. I think I wear the provision style. If you like the minimal heel drop on hokas, these will work well for you. They are much lighter than hokas tho
[k2p8lgq] (score 1, diepte 0) Brooks walking shoes are ugly as sin but very comfortable and durable for my flat feet
[k2pc26f] (score 1, diepte 0) I love my Sticky Shoes! Walking through an airport in my street shoes hurts but walking 3-5 miles in the hospital doesn’t.
[k2phnme] (score 1, diepte 0) Im a Skechers girly, like walking o a cloud, no swollen feet.
[k2pj7ni] (score 1, diepte 0) OnClouds but not all styles sizes run the same.
[k2pkjnm] (score 1, diepte 1 OP) Which style do you recommend? I have been looking into onclouds
[k2r237q] (score 1, diepte 2) I just got Cloud Monsters this time. I had to go up a half size, itty bitty big…I love them tho…may be perfect for someone with a wide foot (mine are pretty narrow). I love them. I had the Cloud Surfers and they were awesome but for some weird reason they started squeaking so OnCloud gave me a credit hence my new Cloud Monsters. I’m guessing it was a one off thing bc they are still selling the Cloud Surfers which were the most comfy tennis shoes I’ve ever owned.
[k2ski6t] (score 1, diepte 2) I really like my Oncloud runners and Oncloud stratus! I didn’t love the cloud monsters because they felt funny on my feet, but I know several people who love them! I would recommend going somewhere you can try several styles and see what works best for your feet!
[k2pqtuc] (score 1, diepte 0) I wear these! 

[ascent avara](https://www.theathletesfoot.com.au/ascent-avara-womens-black.html?gclid=CjwKCAjw69moBhBgEiwAUFCx2DUkoRGm3QV-sww1pjY9G7_vZN3wKyIIlD1kj5fYUm8fCceT55-csxoC3CAQAvD_BwE&utm_source=google&utm_medium=cpc&utm_term=&utm_campaign=&ef_id=CjwKCAjw69moBhBgEiwAUFCx2DUkoRGm3QV-sww1pjY9G7_vZN3wKyIIlD1kj5fYUm8fCceT55-csxoC3CAQAvD_BwE:G:s&s_kwcid=AL!6457!3!!!!x!!&gclsrc=aw.ds)

they're pricey but I could claim the full amount on tax (in aus).  they lasted me just over 2yrs working full time before I needed to replace them for wear in the inner support of the shoe
[k2pqyu9] (score 1, diepte 1) I also have very narrow feet that are always a pain to find shoes for!  these shoes can accommodate that.  if you are the opposite the shoe is also made in a wide fit option!
[k2ptgc9] (score 1, diepte 0) Under Armour! I did read somewhere that switching shoes mid-shift can help.
[k2q27vw] (score 1, diepte 0) I wear Keens because they have a wide toe box.  They are very well made and durable; a pair lasts me over a year looking nice and then several more as "bang around" shoes.  I like their hiking boots because of the ankle support and they are water proof.

I like their Targhee II and Targhee III boots.
[k2r3u1p] (score 1, diepte 0) First off, if you haven’t tried compression socks, I HIGHLY recommend you try some before buying a bunch more expensive pairs of shoes. They are the biggest game changer in terms of making any shoe more comfortable. 

Secondly, I wear adidas ultraboost. With samurai insoles, (and obvs compression socks,) they are the most comfortable shoes I’ve ever worn. And I scrub a ton in surgery so I’m on my feet a LOT. This combo is the best of the best.
[k2rcbcg] (score 1, diepte 0) My On Cloudflows and my Nike Downshifters are by far my comfiest work shoes. I wear Brooks and Allbirds sometimes, but have to do a memory foam insole with those.
[k2s9etj] (score 1, diepte 0) I been on the Asics gel 30 team for a while now. Love em.
[k2sik6m] (score 1, diepte 0) When I was bedside my favorite was a leather slip on from earth shoes. They had a negative heel and helped so much with plantar fasciitis. Now that I’m more admin I wear Birkenstock clogs.
[k2sphmr] (score 1, diepte 0) Vans makes slip on comfort plus. They’re my favorite.
[k2t5jvf] (score 1, diepte 0) Go get fitted. This post is a weekly post. It’s always best to just go get fitted.
[k2tca92] (score 1, diepte 0) On Cloud: Cloud monsters
[k2tqcl8] (score 1, diepte 0) I swear by kuru!
[k2wu2kw] (score 1, diepte 0) Sketchers wide toe. Spent so much money on other brands only to suffer for 12.5 hrs , and then I got 2x$60 sketchers wide toe, and it was like walking on clouds for me (size 13/250lbs). My old pair are 3.months old and still as comfortable as day one and their machine washable too!
[k2y38cb] (score 1, diepte 0) Altras! Zero drop from heel to toe plus wide toe box for natural toe splay :) instead of traditional pointy toe box shoe which will contribute to bunions later on. Altra makes shoes that are the closest thing to natural, real, anatomically friendly footwear aside from barefoot shoes which are not ideal on hard hospital floors for 12 hours at a time. Altra all the way.
[k32m5o5] (score 1, diepte 0) Oofos makes a sneaker.

After a lot of searching, Kurus saved my feet.
[k3b2ia3] (score 1, diepte 0) Brooks ghosts
[k3jx2gh] (score 1, diepte 0) Altra

=== THREAD qrc7l4 ===
SUBREDDIT: r/ems
DATUM: 2021-11-11  SCORE: 59  REACTIES: 49
TITEL: Dry Feet
POST (source_id=post):
Looking for sock recommendations. I have always used a gortex lined boot. Previously, I have used the Danner gortex line of boots with sweaty feet as a result but no where near as close to what I’ve gotten from my new boots. Recently, I switched to Salomon quest 4Ds. While the boot is super comfortable, I end my shift with soaking wet socks. I work 12 hours in system status and don’t have the luxury to remove my boots. 

What have y’all used in the field to keep your feet dry from sweat?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hk5ya5e] (score 52, diepte 0) I'd reccomend Darn Tough socks! I own like 4 pairs and I love them very very much
[hk5yqpq] (score 24, diepte 0) Marino wool. It doesn’t have to be thick socks. There are super thin, really nice Marino wool socks out there.
[hk5zfck] (score 16, diepte 1 OP) Turns into hush puppies
[hk5zwul] (score 16, diepte 0) Second pair of boots and socks. Keep them in a compartment.
[hk77zkv] (score 15, diepte 1) Honestly, the best socks that I have ever owned. I, literally, got rid of all of my other socks and purchased a bunch of Darn Toughs. They have a first responder discount that makes them a touch more reasonable to buy. 

The reality is that once you spend the money, you never have to buy socks again. If threads start coming loose or you develop a hole, you can submit a warranty claim. It’ll cost you shipping to send the pair back. Once they process the claim, you’re provided with a code that is good for the retail value of the socks that you returned. Simply go online and buy a new pair with the code. It’s pretty painless.

Darn Tough socks are amazing. I own eight pairs, three boot pairs, three 1/4 pairs, and two no show pairs.  I haven’t looked back. I don’t own any other non-dress socks. I really believe in them and have had nothing but positive experiences. My feet are very very happy [and dry].
[hk62699] (score 13, diepte 0) It's less about the socks than it is about footwear. 

The quest 4D are heavy ass backpacking boots. 

So here are my questions 

How often do you really need goretex?

How often do you need a super stiff heavy boot?

I second the darn toughs or any merino sock.
[hk67438] (score 11, diepte 1) This is a the answer. Best socks, best warranty (that’s right, lifetime warranty), best customer service.
[hk629i2] (score 11, diepte 1) Always bring extra socks!
[hk5u6de] (score 10, diepte 1 OP) I’ve gotten close with my endeavor into different boots of the last 6 years. 

All the hiking bros have all sorts of random Amazon and eBay suggestions. Double up socks, voodoo, candles. I’m just looking for some real ass suggestions without having to get some radical shit from the derm doc lol
[hk5zoh2] (score 10, diepte 0) Darn tough socks.
[hk6ezcl] (score 10, diepte 3) And drink some water.
[hk6hsro] (score 9, diepte 1) This guy knows whats up. I have different brands including wigwam, and they're pretty nice.
[hk6erq1] (score 8, diepte 0) It seems a lot of people suggesting different socks; which if not the solution, cheaper than the alternative. I saw you posted in another comment that you’re from florida. If the socks suggestions don’t work, you might have to end up getting a super lightweight breathable boot for the summer and save a heavier/less breathable or a gortex boot strictly for when you need warmth/water resistance
[hk5wgw1] (score 7, diepte 0) There is something like an antiperspirant stick but it’s made for feet. Lemme see if I can find it. Unless you’ve tried it
[hk5wtim] (score 7, diepte 2) 😩oh God. Needles. In ya feet. 😩😩
[hk6cpb7] (score 7, diepte 2) And Motrin.
[hk5wp99] (score 6, diepte 1 OP) Unless someone has something magical, I’m willing to try Botox at this point lol
[hk69xdn] (score 6, diepte 2) Try to find yourself a pair of FITS.
[hk6ln0a] (score 4, diepte 2) I used the Quest 4D in military setting.

Have you changed the original insole that's supposed to keep your feet drier? In my use that was the only thing keeping them somewhat dry, but in general it's a really sweaty boot that doesn't breathe well. The waterproofness was exceptional (for a year), though.

I disagree with some of the opinions here in that the Quest is in my mind one of the lightest mids with a sole that gripping and support and protection that good. The laces were horrid, the GTX didn't last as long as I would've expected (though they had it quite rough; everyday use, lots of it in the forest) and they were really cold in the winter. That's not surprising though, they have no insulation.

If you ask me, you can't fix the problem with socks. Live with it, or change boots. I carried another pair of boots with me when I used the Quests. Options I can think of include a full leather boot you treat with beeswax for winter season, Original Swat Chase 9 (Had it, worked for me) and AKU Pilgrim GTX Combat FG M (used by the Brits, supposed to be more breathable). Your mileage may vary.
[hk71gz0] (score 3, diepte 2) Prescription antiperspirant works 100%, when I had a stint with plantar warts I was given an script for it to keep my feet dry because I sweat sitting still. 

It comes in a tube with a roller ball like icy hot. It has a funny smell and makes the texture of your skin feel different, but you will be 99% sweat free for at least 12 hours. I would discuss with your doctor.
[hk7ihas] (score 3, diepte 3 OP) Sweet, will do. Thanks
[hk7dvth] (score 3, diepte 2) I used to swear by wigwam until I got a couple pairs of the thinner darn tough socks. Now I swear by wigwam and darn tough.
[hk5zc2u] (score 3, diepte 0) Have you tried gold bond foot powder? It can really help.
[hk6pfhh] (score 3, diepte 4) Don't forget the dirt
[hk679nh] (score 3, diepte 1) I agree, this sounds like a boot problem, but still buy the Darn Tough.
[hk63671] (score 3, diepte 0) Any merino wool sock that has at least 50% wool content. You can get thinner ones with high wool content too. Darn Tough socks are unbeatable. No question. Expensive, but there is no quality equivalent. However, so long as your socks have 50+% wool in them, they will be way better than any cotton or polyester-majority sock, no matter the brand.
[hk6643u] (score 3, diepte 0) No sock can save you from too-sweaty feet. You gotta find or make time to change your socks. 

You can however literally stick menstrual pads in your boots for some protection but I don’t enjoy this. Too slippery in the shoe for me. 

Failing that literally Botox can curb too much sweat if it’s like, clinical.
[hk6cff5] (score 3, diepte 0) Wool.
[hk6ckz9] (score 3, diepte 0) From general personal experience I sweat like a priest in a titty bar, but I'm not EMS: Wrightsock offerings are pretty great. They help with wicking, and with a dual layer design they're generally pretty good at mitigating blisters even if your socks are soaking wet.
[hk6eekq] (score 3, diepte 0) A tip from my German army time

Use baby powder or similar stuff on your feet
Deosnt work with everyone but worked wonders for me
[hk6oigh] (score 3, diepte 0) Icebreaker socks... or something else with a high Merino content.

Get a size that fits well; can get light vs heavy weight ones too for diff seasons/ temps. 

&#x200B;

I work remote and often outside... in wet coastal areas and these have saved me. I too wear the solomon foot cookers.
[hk6wsly] (score 3, diepte 0) Wool socks (maybe a synthetic liner sock on the inside for a cooler feel). Also change socks to fresh ones regularly. When I doing long marches I change about every 2 hours but that's a pretty physical activity you could probably get away with a change at lunch or something.
[hk7cykt] (score 3, diepte 0) Try boots without Gore Tex liners. Gore (and other PTFE membranes) are breathable, but not nearly as breathable as footwear manufacturers suggest.
[hk62n3n] (score 2, diepte 1 OP) I’m located in north Florida. Goretex helps keeps the warmth in the winter and the dry in summer with the rain season for me personally.

These quests have been the lightest and the least stiff boot I’ve encountered out of the box. 

The only issue I’ve run into  compared to other gortex branded footwear is the end of shift wetness
[hk6uupq] (score 2, diepte 3) Also agree, not a problem a sock can fix. I tried the Danner boot and loved almost everything, full grain leather, great zippers, excellent sole, but the lining was a deal breaker. I work in Canada, cold winters and lots of rain/slush in shoulder seasons, goretex was not worth it. A good sock in a regular lined boot is a much better option.
[hk6x0te] (score 2, diepte 4) Good points! I'm considering moving away from GTX as well, I already use trail runners or light breathable mids for hiking, walking and work when I can. For winter I'm still on the edge between a full leather boot with no frills and another pair of Chase 9's.

Leather is very durable and works better with moisture coming from the inside than some forms of waterproof layers, and you can treat it to be quite weather resistant with grease and waxing.

Bonus points awarded for non-GTX boots for drying in less than 48 hours...
[hk63qae] (score 2, diepte 0) Footpowder
[hk67fjc] (score 2, diepte 0) Unrelated to nerves but I just sweat profusely year round regardless of temp. Spray deodorant on your feet helps. Keeping your boots clean and dry helps as well. I keep 2 pairs of boots and alternate them each night. After EVERY shift I spray them with a deodorizer and put them in the boot dryer for 3 hours. Helped a lot with the excessive sweatiness and athlete's foot.
[hk6kgh0] (score 2, diepte 0) Personally I've always used Darn Tough T4050, in combination with 5.11 ATAC 2.0 boots. In comparison with my previous combo, Walmart socks and Sketcher work boots my feet are in better condition than ever. My feet don't hurt even after being ran all day,  They don't smell and they don't get sweaty in my boots. I sweat like a whore in church so this is the best thing I've found. Hope this helps some, but if one combo doesn't help just keep trying till you find the best for ya.
[hk6z95u] (score 2, diepte 0) I wear the same boots but never have that problem. The socks I wear are injinji toe socks. They take some getting used to and people will laugh but they do make a big difference. Your toes can move freely which prevents blisters.
[hk7gnn2] (score 2, diepte 0) Ditch the goretex boots for something more breatheable. Even when hiking/backpacking they are only really needed in cold/wet conditions
[hk5tw41] (score 1, diepte 0) You know what bro, I’m gonna leave this cause I don’t want you to get trench foot.
[hk7t3zf] (score 1, diepte 1) I second wrightsock. Basically the only socks I own these days, everything else just isn't as comfortable.
[hk6j6fz] (score 1, diepte 0) Lume deodorant for feet/whole body
[hk86rke] (score 1, diepte 0) I have “summer” and “winter” boots. My summer boots are 9 years old rocky paraboots and don’t fit the arch support I need with thicker socks. The winter are 3 year old 5.11s I size the winter boots with thick wool socks for the coldest days, but they’re perfectly comfortable with regular socks and room to breathe when it’s warmer is A+ the paraboots are pretty water resistant but the treads hold snow and become ice skates, which got me to my two boot system.
[hk8j5fe] (score 1, diepte 0) Coming from a former combat medic.

Boots

You can get goretex boots that still breathe. Look into the Garmont T8 bifida. Dunno if they come in black but the boots you're wearing are heavy hiking boots so I'd look into something more lightweight.

Socks

Darn-tough or Fox River, period.

Wool seems counter intuitive but the socks are better quality and getting the lightweight version will keep your feet cooler. BRING AN EXTRA PAIR, throw it in your personal bag and change them out if they start getting too damp. This is massively important for the health of your feet. Buy whatever you want from those brands to find what you like and then buy like 4 more pairs. They have insanely long warranties and I know darn-tough does military/first responder discounts.

Foot powder

Get whatever you want, I like the medicated goldbond, but it's really just a stopgap compared to the boots and especially the socks.
[hk8r70y] (score 1, diepte 0) Lowa Mountain GTX boots, bog-standard coolmax socks and a bit of talcum powder in your socks at the beginning of every shift and you will be absolutely set for the apocalypse my good man.
[hkadxu3] (score 1, diepte 0) This may be a dead thread but...if your feet get that sweaty after a 12 hr shift, it may be time to drop the work boots and go with a black tennis or hiking shoe. If its a company policy to wear boots you may be able to talk with your Dr or have a convo with you boss about it. If you simply prefer to wear boots, I get it, but eventually your feet are going to give in and you'll have chronic athlets foot or even worse, trench foot and then there goes your career.
[hkdz440] (score 1, diepte 0) I have had good luck with the 8” Merrill “tactical” boots. The feel like sneakers, have side zips, goretex, vibrant soles, and great support and traction. I’m in Georgia and they o fine with the heat and humidity we have.

