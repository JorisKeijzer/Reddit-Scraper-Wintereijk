# Label-batch batch_0266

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
Schrijf het resultaat naar `batch_0266.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 4jk5dn, 8e0o31, lbnu76, 14jzg0k, vmg1y4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 4jk5dn ===
SUBREDDIT: r/BuyItForLife
DATUM: 2016-05-16  SCORE: 70  REACTIES: 43
TITEL: The most comfortable dress shoes?
POST (source_id=post):
I hate dress shoes. I own over 40 pairs of Nikes but only 1 pair of dress shoes. I don't like the way they look, and especially don't like the way they feel. But I'm grown up now and society dictates that I punish my feet by wearing the damned things. So can somebody recommend me a pair that are maximum comfort level?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d37b83h] (score 9, diepte 0) This is super-personal and depends on, you know, the shape of your feet. You probably need to try on a dozen brands to see which ones are made on welts that approximate your own foot shape.

For me, Alden and Loake are pretty much guaranteed comfy, even moreso than sneakers, and enough that I can usually buy them without even trying them on. They're a bit pricey, but some of mine are 10 or even 15 years old and look as good as new (or better, given how leather ages). For a cheaper option that's almost as comfy, most Allen Edmonds work for me, too. In all cases, full leather uppers are a must for comfort, since that will stretch, shift and adapt to your foot in time, rather than just wearing out and turning to rubber like synthetics can.

I'm also pretty happy so far with the boys at Paul Evans, two new guys from New York (but the factory is, apparently, in Italy). My two pairs are only a year old, so I can't say if they'll last as well as the above genuine BIFLers, but they certainly *seem* well-made, and the customer service is great. (no affiliation, just happy customer.)
[d37cyh8] (score 9, diepte 0) /r/goodyearwelt

Buy a pair of *good* hard-soled shoes, like Alden.  They're uncomfortable until broken in, then become the most comfortable shoes you have.

Back in 1990, I bought a pair of Florsheim Royal Imperial longwings.  (This was back when Florsheim made good shoes, before the company changed hands and went downhill.)  I still have them.  They've been resoled a few times, but they are the most comfortable shoes I have.
[d37dsov] (score 9, diepte 0) I have to wear dress shoes everyday for work. I've had very good luck with Ecco dress shoes in terms of comfort, durability, and value for the cost.
[d37ath0] (score 7, diepte 0) I have a pair of Rockports that I bought years ago, similar to [these](http://www.rockport.com/dressports-luxe-apron-toe-oxford/dpluxeaprontoeox.html?dwvar_dpluxeaprontoeox_color=dpluxeaprontoeox_black).  They have an air pocket gel in the heel, but you'd never know from looking at them.  I also put in gel insoles for even more comfort.  I won't say it's as nice as my New Balances, but it's quite comfortable!
[d37hdg6] (score 5, diepte 0) Cole Haan makes some sweet dress shoes. They were produced by Nike up to a few years ago, but have kept their comfort level.
[d37ediz] (score 4, diepte 0) Just get shoes that fit right. 

Go to an Allen Edmonds or Alden store get your feet measured, they'll tell you your size and which of their welts are likely to fit well.

Then buy those shoes on eBay. You can get new ones for half the cost at the store or lightly used ones for a 1/6 of the cost at the store.

I own 2 pairs of dress shoes.

Church's consul in black
And
Allen Edmonds park avenue.  In brown.

Both of them are more comfortable for walking and wearing all day than my nikes. 

And I'm a beatnik who spends all of the rest of my time barefoot. 

I alternate between the two and I walk 4-10 miles a day in them.
[d37azi6] (score 3, diepte 0) Comfort comes with good fit, and the best fit comes from made to measure custom shoes.

I was amazed by the first pair of custom shoes I had made - they felt amazing from the first time I wore them.

Good hand made shoes, if cared for correctly, are very serviceable as the heels and soles can be replaced multiple times without damage to the shoe. They last almost indefinitely.
[d37i7u8] (score 3, diepte 1) Agreed. Cole Haan is a win here.
[d37z8bc] (score 3, diepte 1) I have a pair of these and they're awesome. I walk a few miles at lunch from time to time and they feel like sneakers.
[d37lwmo] (score 3, diepte 0) I have always loved Johnston and Murphy shoes, very comfortable and long lasting.
[d37ynd8] (score 3, diepte 0) Saw it mentioned here but +1 for Johnston and Murphy.  Have had most of the brands mentioned (Cole Haan, Bostonian, Rockport) and I've found them to be hit or miss.  What I find is the back heel is the make or break with cushioning leading to comfort.  The rubber in the sole will wear out with time so not exactly buy it for life but I've gotten a lot more use out of J&M then the others.  The other advice is to wear a pair of white gym socks under my dress socks since dress socks barely absorb any sweat and make the shoes gross.
[d37dpdl] (score 2, diepte 1) I have a pair of these too, great shoes! A coworker had the same pair and when they wore out he bought the exact same ones.
[d37iu76] (score 2, diepte 1) I have two pairs of Rockport dress shoes for work. They're waterproof, which is awesome, and about $100. I bought them from a Rockport store, and the guy said that for these shoes Rockport combined technology from their work shoes (e.g., factory/construction) into these dress shoes. I think the souls are also slip resistant. The souls on mine tend to wear down in certain spots after a year or two (I wear them five days a week, alternating colors every day, but will do one week of 3 days black 2 brown then switch it hte next week so in the end I wear both shoes evenly). I think part of that is from the way I walk, but the soles are softer so that contributes as well. I can't recommend these enough and will never buy another type of dress shoes

Mine are have a plain toe cap design, but you can get them in wing tip I think it's called. Colors are limited in different styles. I have black and a dark brown/red. I think you can get the wing tips in English brown, but not the toe cap.
[d37qec0] (score 2, diepte 1) Oh god, I have some old Florsheim Royal Imperials.  They are amazing-- they've completely formed to my foot perfectly.
[d37zwn1] (score 2, diepte 1) Same here. I've had a pair for like 6 years. Paid around $200 for them, but worth it.
[d37fmxu] (score 2, diepte 0) I'm a fan of Lem's shoes. I wear their black leather as my dress shoe
[d37h7mh] (score 2, diepte 0) Surprised no one has said Cole Haan yet.  They use Nike's air technology.  When I first started working in a job that required dress shoes I went to Nordstrom and tried on every pair that was reasonably priced.  Cole Haans were the most comfortable by far
[d37jxsd] (score 2, diepte 1) I owned a pair of Cole Haan's that were great.  Then I bought another pair.  Instead of being leather, they were made of that cheap plastic leather.  I still own a CH belt I bought 15 years ago and it's going strong.
[d37in4y] (score 2, diepte 0) R.M Williams comfort craftsman
[d37jf05] (score 2, diepte 0) Ecco is my favorite because I have wide feet.  But the most comfortable dress shoe you'll ever own is one a.) whose sole matches the size of your foot and b.) which is made of hard leather.  The hard leather is very uncomfortable at first, but once broken in it'll fit your foot like a second skin.  Suffer through hard leather because it's worth it.
[d37dv26] (score 1, diepte 1) Sound like a pair I have.  They did a collaboration with Adidas, if I remember correctly.  I love those things.
[d37eccy] (score 1, diepte 1) I have some like that but are slip on.
[d37gt32] (score 1, diepte 1) Is that why my Alden shoes suck?  How long to break them in?  Mine are all shell cordovan.
[d38b2av] (score 1, diepte 1) I have bought Florsheim's for the past 30 years beginning with the Royal Imperials. They have been resoled countless times. I also buy their Berkley Penny Loafer, also resoled.  The shoes are classic shoes.  I also wear the Corvelle shoe, a little more modern work shoe. None of the shoes are especially fine leather or delicate craftsmanship, but they look good, decently priced and last a long time.
[d37nafd] (score 1, diepte 1) Tom Ford shoes are notoriously uncomfortable, and are actually made by Zefer. They look sharp, though.
[d37dej5] (score 1, diepte 0) Agree that fit & comfort are essential. Find a good independent locally owned shoe store that offers personal service.  Get measured & fitted by someone who is trained & experienced. Listen to what they offer & suggest.  That's how I started buying Ecco, RedWing, SAS & Dr.Scholls and other decent brands, well worth the money.
[d39b0v4] (score 1, diepte 1) I walk about a mile a day at work.  Currently wearing a pair 8-month-old Ecco dress shoes.  Based on the wear I see on the soles, I expect them to last 2 more years.  Might not be buy it for life, but they are so comfortable I'll buy another pair, even if I can't just replace the sole.
[d37r2zp] (score 1, diepte 1) Getting measured is the most important part. People talk of breaking your shoes in, but if measured correctly your shoes should feel good from the start.
[d37fi3t] (score 1, diepte 0) I am a fan of ecco shoes. Just bought some outdoor and fashion models and very happy with both.
[d3cuqos] (score 1, diepte 1) I second R Ms. Great boot. Hand made.  Damn comfortable.
[d37k30i] (score 1, diepte 0) I like Vivobarefoot Lisbons.  Not the most dressy shoe, but damn comfy and you can get away with them most of the time.
[d37ljj8] (score 1, diepte 0) I like Ecco Moc Fusion. Just dressy enough, very comfortable.
[d37o0t5] (score 1, diepte 0) I thought dress shoes could never be comfortable as well. How wrong I was. I jumped on a sale offer, and stopped by the local Allen Edmonds. I spent a good half hour at the store, trying different sizes (this is absolutely key to a comfortable dress shoe). I wore the shoe I felt most comfortable in for about 15 minutes, and just walked around the carpeted store before pulling the trigger. The store assistant was very helpful with recommendations with the fit. It isn't just the length, but also the width that needs to be considered with dress shoes. Well made dress shoes have a cork filler beneath the sole. This is what conforms to the shape of your foot after a week or so of use. These Allen Edmonds fifth Avenue shoes are comfortably in the top 3 most comfortable shoes I've owned (excuse the pun). I picked AE over Alden because they were on sale, and AE shoes are also lighter in general which helps with comfort.
[d37pfqs] (score 1, diepte 0) I have always found ecco shoes to be very comfortable
[d37tfu0] (score 1, diepte 0) I like my [Doc Marten brogues](http://cdn.shopify.com/s/files/1/0614/7785/products/dr-martens-brogues-3989-10.jpg?v=1450368124) and [Doc Marten oxford toe cap](http://www.zappos.com/images/z/2/8/3/3/9/9/2833993-1-MULTIVIEW.jpg) shoes.
[d37ukcr] (score 1, diepte 0) I've been wearing [these](https://hqmenswear.com/collections/dress-shoes/products/philip-mercer-the-wellington-rum) almost everyday for the past 2 years and they are phenomenal
[d382s4p] (score 1, diepte 0) Memphisto
[d3864oh] (score 1, diepte 0) Allen Edmonds, but it takes quite a bit of break in.
[d38vinw] (score 1, diepte 0) I'm a teacher who's constantly on my feet.

I went to Mens Warehouse once and the nice gentleman helping me give me a pair of Black Dockers.  I've worn the heck out of them.  Are they BIFL?  are any shoes BIFL?  I suppose if you interpret it as, i will probably buy these shoes over and over again for the rest of my life, then yeah.
[d39jkqx] (score 1, diepte 0) Go get measured. Walk into an Allen Edmonds and get your feet measured.  They will last a long long time and they will fit you really well they can find the last that best fits you. I love wearing my dress shoes just because of how incredibly comfortable they are.
[d3af3t6] (score 1, diepte 0) I like Hush Puppies
[d37n6e0] (score 0, diepte 2) Cordovan is stiffest and takes the longest. Months of near-daily wear, in my experience. You can save a bit of time by warming them before you put them on, and keeping them conditioned so they don't dry out.
[d37e4po] (score -2, diepte 0) There is no answer to this as we can't pick your next girlfriend either.  Comfort, like choice in a mate, is a PERSONAL thing.  Take your ass to several shoe stores that carry several brands and try them on.

And we don't know a budget as I could recommend you fly to France and have some bespoke John Lobb dress shoes.

So man up and go try some one as you are asking an unanswerable question.

=== THREAD 8e0o31 ===
SUBREDDIT: r/Frugal
DATUM: 2018-04-22  SCORE: 13  REACTIES: 43
TITEL: Should I spend 180$ on shoes?
POST (source_id=post):
I am a student and I have 15k saved up. The shoes would be used for my summer job where I will be working 200+ hours a month and will be on my feet for 1/4 of that time. I have other shoes that serve the same purpose but they are not nearly as comfortable. The shoes cost a little over 1% of my money. Should I buy them?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dxrn2ob] (score 29, diepte 0) Vimes boot theory-why all my shoes are quality/expensive:

"The reason that the rich were so rich, Vimes reasoned, was because they managed to spend less money.
Take boots, for example. He earned thirty-eight dollars a month plus allowances. A really good pair of leather boots cost fifty dollars. But an affordable pair of boots, which were sort of OK for a season or two and then leaked like hell when the cardboard gave out, cost about ten dollars. Those were the kind of boots Vimes always bought, and wore until the soles were so thin that he could tell where he was in Ankh-Morpork on a foggy night by the feel of the cobbles.
But the thing was that good boots lasted for years and years. A man who could afford fifty dollars had a pair of boots that'd still be keeping his feet dry in ten years' time, while the poor man who could only afford cheap boots would have spent a hundred dollars on boots in the same time and would still have wet feet.
This was the Captain Samuel Vimes 'Boots' theory of socioeconomic unfairness."

Also it's good to alternate wear on shoes, so it's best to rest them for 24 hours to fully dry before a rewear.  Keeps them viable longer.
[dxrgoxw] (score 15, diepte 0) Yes
[dxrh2ju] (score 14, diepte 0) Yes, I know it's a lot to spend on shoes, but if you're on your feet all day you'll need quality shoes.
[dxrkcq1] (score 10, diepte 0) I “splurged” on $180 Thorogood work boots and they’ve been worth every penny. I’ve had them two years and they’re just as comfortable now as they were when I bought them, and they’re still in great condition. They’ve also helped reduce my back pain. I used to just wear cheap shoes with insoles in them but even the most expensive insoles wear out quickly. I firmly believe a good pair of boots is worth the investment.
[dxrp25e] (score 10, diepte 0) Having screwed up my feet wearing Converse for years outside of work I now have to buy some damn good shoes for work and everyday use.  It is so very worth it to have no pain in me feet after a day of work.  Your feet hold the weight of your entire body and  affect every joint above them if they aren’t aligned properly.  Good shoes are an investment.  Also, expensive doesn’t mean a good fit.

I consider the $150 or so I spend on my shoes every year or so to be a cost of doing business.  

Think about mattresses.  People have no problem buying a new $600 phone every year or two but can’t be bothered to buy a quality mattress that drives their day to day health and well being.  It is an investment in your health.
[dxrks6f] (score 9, diepte 0) Are these just nice shoes or are they work boots.  $180 is just starting to be half decent boots.  I almost cut my arm off with a chainsaw when I started logging because I didn't show up with the right boots.
[dxs4kro] (score 8, diepte 1) Birkenstocks. 

I stepped on glass as a kid and they helped save my feet which permanently have massive scar tissue in the arch. Broken bottle went 1 1/4inches in nearly severed muscle completely.

The only pair I alternate with but took time to get used to are from yoga sandals.com we cal them my Jesus shoes. They have spacers for your toes the foam bed conforms to your foot shape and if it's been too long my feet nearly cry getting in them- of relief! Seriously have a indoor only pair because it's better than barefoot when broken in. I've walked 5miles a day in them many weeks and they last nice. 

I never even threw out my ones from ten years ago I just made them beach/wash car shoes. Both groups will last a LONG time
[dxrhpzj] (score 7, diepte 1) One thing to note I bought gel inserts and if you are on your feet a lot you may need to keep buying them cuz you will wear them into the ground and that’s a repeat investment. It may just be worth buying better shoes or inserts. I’m on my feet a lot and I’ve invested in both and my feet thank me.
[dxrhgpz] (score 4, diepte 0) Have you looked on shoebuy to see if they are cheaper??
[dxri555] (score 4, diepte 1 OP) I live in Iceland so unless they do free international shipping it’s a moo point for me looking at their selection because Iceland has a 24% import tax.
[dxs3ef9] (score 4, diepte 0) When I was quite poor, I had a coworker who had some Dansko clogs which were very popular at the time. They were quite attractive, and she said they were 2 years old. They looked brand new! She said she could wear them all day, walk a few miles in them, and really enjoyed them. That changed everything for me. I went out and bought the ~$110 clogs. They lasted several years, I just had the soles redone every year or so. They looked great, they gave me great posture, and were an excellent value. 

Now I wear Dansko, Earth, Ecco shoes. All high quality, all worth every penny as they support me very well, and last. We discovered an Ecco outlet nearby so that's where we save a little, but I just stick to the best quality brands. They last a long time (even sandals). 

Oh, since someone here mentioned inserts, when I had some trouble with a foot, my podiatrist recommended Super Feet inserts. I've found them well worth the investment.
[dxs3h7d] (score 3, diepte 2) moot point, not moo. fyi. :) https://www.merriam-webster.com/dictionary/moot
[dxrmvx3] (score 3, diepte 0) Buy the shoes.  I wore mediocre, not terrible shoes for years and am paying the price now.  Good, supportive, comfortable shoes are worth the money.
[dxsihrx] (score 2, diepte 3) I had a coworker who would say “mute point” constantly despite me getting more aggressive in my correction.

Drove me bananas
[dxri4am] (score 2, diepte 0) Yes, if it’s gonna be used that much, you want to make sure they’re comfortable and don’t hurt your feet.
[dxu2rt7] (score 2, diepte 3) Nice, I'm just a boring ass factory engineer, but I'm hoping to get a pair of customs (nicks or whites, not sure) as my self-reward for finishing off my first set of student debt. Gonna go with the  low heel and vibram mini-lug since I don't need those big chunky treads to stand on concrete all day.

As a bonus they'll look decent enough I can just bring one pair of shoes when I travel for work, instead of one pair for meetings and one pair for work.

Keep your head on a swivel out there.
[dxuswiw] (score 2, diepte 6) I've never felt like I've overspent on work boots.  But lots of times I feel like I should have spent more.
[dxrq53f] (score 2, diepte 0) Can anyone recommend any good working 'sandals"? I perform music at hot dock bars and private events all summer.
[dxrzxh7] (score 2, diepte 1) Crocs makes sandals.  They don't actually look like the traditional Crocs (they look decent) and are extremely comfortable IME. But the reason I thought of them specifically for you is because the material doesn't soak anything up and is very easy to clean.  I know if I was out doors on a hot deck bar my feet would get gross and the shoes would end up moist and nasty, so I would absolutely try the Crocs sandals for it.
[dxs3igm] (score 2, diepte 1) Dansko and Earth make excellent sandals. I've had a few pairs that last several years.
[dxs5k7l] (score 2, diepte 1) I'm on my second pair of Keens
[dxtcrbo] (score 2, diepte 1) Do they have to look dressy, or is a more sporty look ok? I have a pair of Chaco sandals that have lasted for seven years of pretty hard wear every summer, and they are so comfortable. I once hiked 13 miles in them!  Plus you can send them back to the manufacturer for resoling or strap repair.
[dxrrtry] (score 2, diepte 0) 180 sounds like Ultraboost and checking your post history I see you post to r/sneakers too. Don't get ultraboosts or boost at all if you're going to be on them for 200 hours. Get a legitimate pair of work shoes. They feel great for the first few wears but lose support pretty quick!
[dxto6f0] (score 2, diepte 0) Spend good money on what goes between you and the ground. Tires, bedding and shoes to name a few.
[dxrhi27] (score 1, diepte 1 OP) Good idea. I’m going to look into this.
[dxtq7zv] (score 1, diepte 1) You wear Whites now, huh?
[dxtrihq] (score 1, diepte 2) The main thing is they need to be corked if you are going to be walking on trees.  Mine are Wesco, but custom made are the prefered.   Whites are McDonalds....most famous but not that great.
[dxukmpu] (score 1, diepte 4) For that kind of shoe you might look into Keen especially if you happen to have wider than normal feet.
[dxunmut] (score 1, diepte 5) Deleted the first comment editing...

I had keens and have wolverines now. But they're big ugly chunks of rubber and plastic, so I end up carrying a pair of leather dress boots for meetings/around town when I travel which is a pain.

Also the foam footbed seems to only last a year or two before going soft, my leather/cork footbed casual boots are still great after 5 year.

Finally, I've just really wanted a pair of customs for a decade or so. A makeup similar to these, but with a steel toe http://prontodenim.com/wp-content/uploads/2014/12/WB31.jpg

Maybe I'll treat myself when I hit that milestone. Or say fuck it and not and keep dreaming lol
[dxuv89h] (score 1, diepte 7) Agreed I'm hoping to buy one nice pair and have them last long enough to see me through until I'm driving a desk the rest of my career, hah
[dxuvt4h] (score 1, diepte 8) Also I buy leather footbeds with arch support right away.
[dxtcsdj] (score 1, diepte 2) Nice, no they dont have to be dressy.
[dxrq6mt] (score 1, diepte 0) If the money is all in the quality and comfort then heck yeah man.
[dxrv2dq] (score 1, diepte 0) If you live in Iceland, then yes get the boots luv!
[dxs2l6q] (score 1, diepte 0) Ecco Track II Low, by any chance?

I loved mine, but the soles don't last. The uppers are durable, but the soles are thin and will get holes in about two years, if you walk a lot.
[dxs3aok] (score 1, diepte 0) I would run a search on podiatrist recommended shoes (or workboots, whatever).  The pricier shoes I've bought all had actual some sort of medical recommendations for them, vs. just "feeling comfortable."
[dxs9qy2] (score 1, diepte 0) If they work for you then they are priceless, but sometimes what I do is go to a shoe store try them on if they fit then go to the Internet and see if you can get a cheaper now that you’ve tried them on it should be OK
[dxsb0ab] (score 1, diepte 0) It really depends on the brand and style of the shoe. I've had shoes that cost around that much, but that's because they're created by a heritage brand whose sole criteria is to create that type of shoe. 

I've also had expensive shoes that weren't worth the money, because they were created by brand that were more concerned with pumping out a shoe to sell for the sake of a fad/trend.
[dxsppdq] (score 1, diepte 0) If you wanna save money, you must sacrifice something but you know, you should treat yourself sometimes. Just make this a rare occasion and if you wanna purchase something expensive again within the next few months, don't do it.
[dxsz3lh] (score 1, diepte 0) $180 is a lot. Go to different stores and try moderate options around $100 or less. If you are still not satisfied then definitely go for the $180 option.
[dxt3kez] (score 1, diepte 0) I spent 170$ on a pair of hiking boots for an outdoor summer job 5 years ago and the comfort and durability they have provided are well worth the investment. I've worn them almost every day since I got them and they're only recently starting to show their age.
[dxta15q] (score 1, diepte 0) Yes u should! I work on my feet and i always tell new hires thats a great investment. Thats the best tip i could give to someone who will be on their feet. Ive been doing this for 10 years now and good quality showmes are a god send no matter the price. Ive had shoes not the best that would result in me not being able to walk when i get up on the morning. I suffer from planta fasciitis. Its crippling.
[dxts0y3] (score 0, diepte 0) Chances are whatever shoes you get you aren't going to want to wear after a full summer of everyday use if you are working that much. Depends on the field though. Like if you are in a kitchen or server, I probably wouldn't splurge on expensive shoes. Get cheaper ones with some $20 inserts.

=== THREAD lbnu76 ===
SUBREDDIT: r/Nurses
DATUM: 2021-02-03  SCORE: 11  REACTIES: 43
TITEL: Shoes
POST (source_id=post):
I was told to come see the experts! I’m on my feet a lot at work and these boots are a pain in my feet, and knees. Y’all know any good sneakers to be in around the office so my feet can take a break every now and then? 

Thank you in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[glv13ka] (score 18, diepte 0) I haven’t tried these but this ad for Bala Twelves is hilarious. It’s called Bladder Scanner Sprint: 
https://youtu.be/LaspI2miNqQ
[glv2kbe] (score 12, diepte 0) I have a rotation of shoes. Brooks and KURU are both great. And I have a pair of crocs from the professional line (they don’t have the holes in them) for those ‘I don’t want to bend down to tie my shoes’ days.
[glvang1] (score 10, diepte 0) The 100% best thing you can do is go to a running store and be properly fitted and have your gait assessed. There are good recs here but everyone’s feet are different and what works for someone else might not work for you.
[glvozkv] (score 9, diepte 0) Hokas have saved my feet and lower back. They are kind of ugly, but so super comfortable!
[glv1j88] (score 8, diepte 0) I don’t personally have either of these, but many of my coworkers swear by crocs, and a few others love cloves! I love my underarmor sneakers though!
[glvictx] (score 6, diepte 1) The reviews on Balas are outstanding so far. I would have bought them if I didn’t spend most of my time on the phone instead of running ragged on my feet. They are specifically designed for female feet and will have a male structure in the future.
[glv3vxt] (score 6, diepte 0) I just bought a pair of Asics Gel-Challenger 12 tennis shoes and I love them.
[glv872s] (score 6, diepte 0) Just got a Bala’s I swear they are incomparable if you have high arches. Just started wearing last week so I can’t speak to how long they last but omg they are amazing
[glv6es2] (score 5, diepte 1) Seconding UnderArmor.
[glvlgg6] (score 4, diepte 2) Not “regular” crocs, they make like clogs; they are recommended on their website for healthcare workers, service industry peeps; anyone on their feet all the time!
[glvcve6] (score 4, diepte 1) This is exactly what I was coming to say!
[glv7j8i] (score 3, diepte 1) I just bought these and im much more excited now
[glwxtmy] (score 3, diepte 1) OMG this commercial is for real.  You can tell it’s legit made by nurses.  I was dying.  I want some now
[glxfl9h] (score 3, diepte 1) Came here to say this. There's no hype! They're the best shoes I've tried!! I sent some to my mom lol
[glx2j1r] (score 3, diepte 1) This is the only comment that matters! All these great shows are worthless if they don’t work with how your feet and walking is!
[glve122] (score 3, diepte 0) I wear Alegria from the professional line for my heel spurs. No pain until I take them off and walk around.
[glw2x37] (score 3, diepte 0) Alegria professional.
[glwhxvg] (score 3, diepte 0) HOKA. 12 hour shifts on my feet all day with no pain whatsoever.
[glw7bxm] (score 2, diepte 1) I own a pair of these and they’re great! High quality and feel like they’ll last forever. It’s nice because they’re sneakers specifically designed for and by nurses. Stylish too! Can be wiped down with cavi wipes, are fluid proof, yet breathable and comfortable. Would definitely recommend!
[glxt5pp] (score 2, diepte 1) I need those.  That’s the best ad I’ve ever seen for nurse shoes!  Thanks!
[glv1r45] (score 2, diepte 1 OP) Regular crocs?
[glwavlu] (score 2, diepte 2) The main issue I have with crocs is they have big holes in them to let air in/out. But that makes me a bit nervous regarding all the bodily fluids I come across daily. My sneakers do have mesh on them, but for some reason that makes me way less nervous. The cloves previously spoke about only have small ventilation holes on the sides. Hope this helps!
[glv5wlg] (score 2, diepte 0) I use dr scholls work shoes! I believe I’m flat footed so I’m very prone to sore feet, but my feet soreness is very minimal with these shoes
[glva7xw] (score 2, diepte 0) I swear by Abeos. But that's as a restaurant employee. As a student nurse I have crocs, which I also love
[glvoc2e] (score 2, diepte 0) Vessi!
[glwqyb4] (score 2, diepte 1) Just discovered these (I have the bondi 7s) and they have completely changed my life (work as a PSA on a busy floor and often do several 12s in a row). I brag about them to everyone, I’ve got my mom wearing them, and I’m saving up to get a 2nd pair to wear outside of work!! You won’t regret it!!!
[glzjgk9] (score 2, diepte 0) 100% recommend running sneakers , your best bet is to go to a running store and get professionally fitted. My favorite brands are Brooks , New Balance and Saucony. I tend to rotate through these 3. If you know your issue such as pronation, supination or if you have a neutral gait, then the other thing to consider is how much cushion you want. Then you can probably go to a manufacturer website or even Amazon and make a decision based on description and reviews. A good place to start is Brooks adrenaline , neutral model with good support and cushion , they are my ride or die , I have a pair for work and a pair for home/everyday.
[gylqbat] (score 2, diepte 1 OP) I really appreciate that thank you!
[gmnm843] (score 1, diepte 1) Wanna order a pair of these but I'm not in the US :(
[glvv7gz] (score 1, diepte 1) So glad to read this as I just ordered my 1st pair!
[glvmhf1] (score 1, diepte 1) I also wear Alegria. I used to always wear the Kelli clog but the style I currently have is called Kara I think
[glvh5lo] (score 1, diepte 0) I swear by Adidas NMDs and Crocs. My feet (when paired with compression socks) have never been happier! I also love Birkenstock’s professional line.
[glvmjth] (score 1, diepte 0) Anything by athletic propulsion labs. 

All day. The best investment I ever made in my feet.
[glwldor] (score 1, diepte 0) I have a few pairs. Some crocs with holes and some without. A pair of Brooks runners and cross trainers. I also have a pair of Dansko clogs.
[glwvakr] (score 1, diepte 0) Brooks and Asics
[glwvpzu] (score 1, diepte 0) I like the Ryka Sky Walk Fit walking shoes but have only used them for a few weeks. Before that I was wearing their Women’s Influence Training shoes. Wore the one pair for ten years, can still use them in long lines at amusement parks and not have sore feet by the end of it, and a newer pair I got for just daily wear two years ago and they’re still nice. Just wanted a new pair for new job.
[glxjqyt] (score 1, diepte 0) Hoka running shoes, check them out
[glxydj9] (score 1, diepte 0) Sanitas/Danskos are a great option.  I liked Sketchers Shape-Ups. I've got 2 different pairs of running shoes,  Sanitas, and some non slip walking shoes.  Nothing works quite like rotating shoes mid day. Socks too if you're a snob /s
[gly0lx9] (score 1, diepte 0) Gravity Defyers. Pricey but well worth it!!
[gly5h60] (score 1, diepte 0) I love my MBTs. Freaking expensive, but the most comfortable shoes ever. But after watching that ad, now I want to try Balas.
[glyqlqc] (score 1, diepte 0) I got some high-arch Sketchers with a thick sole and add about 1 inch to my height. They've been great and I'm happy with them a week in.
[gylr96e] (score 1, diepte 2) You're most welcome ! Good luck in the search for comfy feet !

=== THREAD 14jzg0k ===
SUBREDDIT: r/bartenders
DATUM: 2023-06-27  SCORE: 92  REACTIES: 43
TITEL: I bought real shoes.
POST (source_id=post):
I’ve been in the industry for 7-8 years (first 6 line cook). I got my first pair of actually good nonslip shoes with a good sole. THIS IS A GAME CHANGER. 8 hours into my shift today my feet feel great, my back doesn’t hurt as much and it’s leaving me with more energy. Permanently saying goodbye to Walmart shoes and shitty old vans. If you haven’t bought the good non-slips yet I recommend 100% it’s such a good use of money and I can’t recommend it enough. Its genuinely changing the way I work.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jpo5lec] (score 80, diepte 0) Bro please what brand lol
[jpoo1zp] (score 60, diepte 1) I love the abbreviation for millimeters of mercury bc it’s like the sound a guy makes when he cums I think it’s hilarious
[jpocdtb] (score 45, diepte 0) wear compression socks if you don't already. the tight ones, like 25-35mmHg
[jpo2jep] (score 28, diepte 0) Are we allowed to say brands. Shoes for crews have been treating my feet really well
[jpotg15] (score 19, diepte 2) This guy f**ks
[jpoerpp] (score 16, diepte 0) Drop the link
[jpo0nch] (score 14, diepte 0) Amazing how your feet can affect the rest of your body isn't it?
[jppdyfs] (score 12, diepte 1) Hoka work shoe
[jpoyt5f] (score 11, diepte 0) I got some of the Vans VR3 Cush and they are incredible. I haven’t ventured much into running shoes so idk what the best are, but coming from regular flat bottomed skating vans, it’s completely changed my life. No more achey shitty legs all the way through, no more foot pain, more energy, my back feels a thousand times better, I’m in a better mood at work and at home because I don’t feel like shit, I do more with my free time because I feel up to things, etc.

If you’re still rocking a pair of shit ass old sneakers behind the stick for 10+ hours at a time, please for the love of god, STOP! Get a decent pair of shoes. That $120 will be the best investment of your entire year, no competition. If your bar isn’t completely worthless, you’ll pay for them in a single shift. Can’t afford good shoes? Pick up literally ONE extra shift so you can.

Your shoes are your *most* used piece of equipment you use at work. 5000+ times a day with every single step. You wouldn’t use a shitty old shaker with problems to make drinks, so why use shitty old shoes with problems to make drinks? Get good equipment. Get some quality comfortable shoes.

Not only will future you thank you, but *today you* will thank you. The difference is literally same day, and that difference is massive.
[jpodyva] (score 10, diepte 0) Don’t know how you made it that long…
[jporuz2] (score 8, diepte 0) Shoes for crews. Take about a full week of shifts to break in, worth every step.
[jpp0fii] (score 8, diepte 0) I finally put down for the HOKA Bondi 8 SR. Life changer. Omg. I have chronic back pain and sciatica. My foot doesn't go numb anymore and it doesn't hurt to be alive.
[jpqw12f] (score 7, diepte 2) A glimpse into your inner thoughts, how spectacular. Never change.
[jpov71m] (score 7, diepte 1) Great they can breathe but that also means they can drown…. I prefer to have liquid roll off my shoes than soak in…
[jpoqzc7] (score 6, diepte 0) I wear the New Balance Arishi v3. Super light, mesh top so your feet can breathe, really comfortable even after multiple doubles in a row.
[jpqp41i] (score 5, diepte 1) I use shoes for crews off Amazon with dr scholes inserts. The non slip part is great but the insoles wore down after a few months.
[jpop37x] (score 5, diepte 0) I really need some if you can recommend me the brand
[jpozb76] (score 5, diepte 2) I don’t spill on my feet hardly at all. I’ll take breathable shoes over water proof all day long. I just keep an extra pair of socks in my backpack for the soggy foot doomsday scenario.

But for reference, I work at a pool bar. It’s hot as shit. Breathable is critical. Might see things differently if heat wasn’t a massive issue.
[jpozzn5] (score 4, diepte 0) I always tell my younger new hires to get different shoes. I can’t imagine not wearing my ultra squishy shoes. My feet literally never hurt. Idc if my shoes are ugly, they’re great and allow me to work better and longer.
[jppawg6] (score 4, diepte 1) I got the Mach 5s, and I just want to know how I survived bartending the 9 years prior
[jpox2qc] (score 3, diepte 0) Danskos guys lol
[jpqpa5g] (score 2, diepte 1) Same. Had to replace the insoles after a few months but the non slip soles are still going strong after a year.
[jpqy0qc] (score 2, diepte 1) Great shoes! Mine started getting holes near the pinky toes and I’ll just re up on the same pair, I also have a pair of non slip birks that are nice
[jppluo3] (score 2, diepte 0) I can't find any nice shoes/boots that are appropriate for a cocktail lounge. I'm so jealous. 🥲
Minimal options in Canada
[jppouj6] (score 2, diepte 1) Go see a professional about orthotics.
[jpr8fzj] (score 2, diepte 0) I did the Walmart thing for a while. Wore out after three months, otherwise did the job. Finally went Shoes For Crews and they've lasted a year and a half to two years every time. Huge money saver, better non slip. Just a better experience.
[jppc7gt] (score 1, diepte 3) Here's a sneak peek of /r/ihavesex using the [top posts](https://np.reddit.com/r/ihavesex/top/?sort=top&t=year) of the year!

\#1: [Rare W](https://i.redd.it/fl15xbcqhm891.jpg) | [74 comments](https://np.reddit.com/r/ihavesex/comments/vnixbp/rare_w/)  
\#2: [Ironic AND Meta](https://i.redd.it/k4ruh9qtpwd91.jpg) | [70 comments](https://np.reddit.com/r/ihavesex/comments/w8ilaz/ironic_and_meta/)  
\#3: [reply perfectly sums up my reaction seeing this](https://i.redd.it/8zk21edtjrl91.jpg) | [33 comments](https://np.reddit.com/r/ihavesex/comments/x5d1ee/reply_perfectly_sums_up_my_reaction_seeing_this/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| ^^[Contact](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| ^^[Info](https://np.reddit.com/r/sneakpeekbot/) ^^| ^^[Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/o8wk1r/blacklist_ix/) ^^| ^^[GitHub](https://github.com/ghnr/sneakpeekbot)
[jppcsd4] (score 1, diepte 4) Goodbot
[jpu8n6q] (score 1, diepte 3) Snibbs Orbit is exactly this.
[jpu8ohu] (score 1, diepte 2) And for you... Snibbs Spacecloud
[jppy64i] (score 1, diepte 1) My go to for YEARS!! So many styles too.
[jpseisg] (score 1, diepte 1) I work in a cocktail bar and I wear Mary Jane Docs with custom inserts. They are comfy!
[jpsr4u6] (score 1, diepte 2) Oooh. I will have to look into those
[jppv6rn] (score 1, diepte 0) SAS claires are mine. they are like mary jane style. worth every dollar. they are like dance shoes to me, so agile and fast!!
[jpqev80] (score 1, diepte 0) I wear a pair of caterpillar work boots with Dr Scholls inserts.
[jpqrbrr] (score 1, diepte 0) I had some all black non-slip tennis shoe style Clark’s that I purchased at like TJ Max or Ross that were incredible. I actually still wear them just to cut the grass in but the size and model information has long since been erased by sweat and booze.

I also wore a pair of non slip Dr. Martens canvas boots that treated my feet really well. They had great cushioning/support and keep my feet a lot more dry from liquid dripping down from the well.

I’ve heard good things about shoes for crews. The first time someone told me about them I heard it as “Shoes for Cruise” and was confused why one of the kitchen dudes was suggesting boat shoes haha.
[jpsapkm] (score 1, diepte 0) Man the doctor Scholes rippers have been treating me ok. Tbh, I wish red wings would make a f&b nonslip rig. I'd pay.

Those snibbs I liked a lot except for one deadly flaw; the tongue is stitched into the sides... so there is no tongue. So basically every step/crouch means incrementally more ankle bite. Beautiful construction, poor design. I will say this in their defense, everyone except me loves them haha. And no I dont have cankles, though that would make sense
[jpsbh2o] (score 1, diepte 0) u/bigballkaratechop can you include what brand of this amazing show is?
[jpsqgp5] (score 1, diepte 1) Following lol
[jpsvuw1] (score 1, diepte 1) Same…I reeeeally need to know
[jpu7zz2] (score 1, diepte 0) I bought Snibbs when they first came out.  LOVE THEM.  I have worn SFC and Sketchers and just about everything else.  Pricey but good.  Space clouds are water resistant, but the other style looks better IMO.  They were created for nurses and doctors and really anyone in their feet for long hours. Yes, slip free soles.
[jq3ja0h] (score 1, diepte 0) I wear Oxford or Chelsea boots always dry feet’s and your ankles hold it’s a plus that you will appreciate
[jppc6p0] (score -4, diepte 2) r/ihavesex

=== THREAD vmg1y4 ===
SUBREDDIT: r/Target
DATUM: 2022-06-28  SCORE: 10  REACTIES: 43
TITEL: Oh god please help my feet are killing me
POST (source_id=post):
I just started at Target after being WFH for two years and I am in debilitating pain after every shift, mainly my feet. I just switched to Sketchers ?GoWalk? and it seemed to work for a day but at the end of a shift I’m practically crying from the pain of standing around on register/OPU for 8 hours.

If anyone has any tips or product recommendations I could really use it. Everyone else seems so unbothered so I feel like such a baby

Update: WOW thank you to every person who replied with helpful tips and tricks! I’m incredibly grateful and looking forward to trying out all of your recommendations! So far, my new sketchers GoWalks are working much better than my old shoes and I’m working them in. I’m making sure to walk around my register and stand correct. Keeping my feet elevated during break, drinking water, taking Advil and as we speak, soaking my feet in a tub of epsom salt. My feet feel only slightly sore now compared to the other days when I was literally crying at the pain.

I’m still going to check out insoles and compression socks for sure but for now, thanks again!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ie0x6oc] (score 25, diepte 0) >Everyone else seems so unbothered so I feel like such a baby

That's because we've gotten used to pain. It's the only reason why we're still working for the company. It's like how in the first Hellraiser picture, it's basically about masochism; how the human brain basically interprets pleasure and pain as being the same thing. It's the only way I can explain how anybody stays at the company, other than the paycheck.
[ie0xyw0] (score 17, diepte 0) It takes a long time to get used to the standing and walking all day. When I first started there were times when I got home and it took everything I had just to get out of the car and walk into the house.
[ie1furp] (score 9, diepte 0) Get some Adidas Ultraboost. They’re stylish and very comfortable. They’re like walking on pillows
[ie12qbd] (score 5, diepte 0) Also make sure you're drinking enough water. It sounds stupid, but it helps sooo much.
[ie1o4bc] (score 5, diepte 0) if you’re able, try to elevate your feet when you go on break and when you get home. standing at register for hours will fuck your blood flow. at the very least, doing it while you adjust to the job will help
[ie0wr1x] (score 4, diepte 1) Oh yeah, ultra boosts are like a sock strapped to a plasticy marshmallow pillow. But they're expensive and also need to be broken in like any other shoe. 

+ I forgot to mention Naproxen sodium or Tylenol were mildly helpful while I was getting used to the standing around all day.
[ie1zuia] (score 3, diepte 2) Aw man you aren’t alone, though it may appear as such. Everyone has to start sometime. My previous job, I worked my way up to 12 hour shifts and then the year would cut off (it was a seasonal job) so I would do nothing for two months until I came back and abruptly started 12 hour shifts again. Man, the pain of suddenly getting back into shape from 0 to 100 was awful, and I would just sit in my car for like an hour after a shift and park as close as possible to the exit in anticipation (we had to walk 10 min from the clock out point to our parking lots).  
Get yourself a good pair of shoes, and try to endure. It will get better.
[ie1tl3o] (score 3, diepte 1) How’s the arch support?
[ie22nul] (score 3, diepte 0) In addition to the shoe recommendations, I recommend compression socks! I wear knee high compression at work, then planter fasciitis ones at home and they help me a ton. Doc Miller had been my go to brand for a while now
[ie2sdbn] (score 3, diepte 0) Try a warm epsom salt soak after every shift. Stay hydrated. Make sure you're intaking enough potassium and magnesium.
[ie0wgag] (score 2, diepte 0) Yeah I had a pair of vans I wore to work and they obliterated my feet. So I found the most beat to shit overworn pair of shoes I had ( Adidas ultra boost ) and so far haven't had any more problems. 

If wearing some comfy broken in shoes doesn't work then it could just be an adjustment thing. ( unless you've been having this problem for months) then idk
[ie0y9ck] (score 2, diepte 1) Store directors and ETLs when they see a TM crying: no tears please, it's a waste of good suffering
[ie0z161] (score 2, diepte 1 OP) Thanks!
[ie0z069] (score 2, diepte 0) I found out that my foot pain was because I didnt have a good enough arch support in my shoe. Ended up with terrible plantar fasciitis. I had to get pricy New Balance insoles to get my feet healed.  Now that they have healed I just wear insoles with decent arches. My feet still ach if I do a lot more than usual but they are generally alright. I can't NOT wear insoles now or my feet do hurt.
[ie1z5j6] (score 2, diepte 2) I was gifted an older version of this one -- [https://www.homedics.com/triple-action-shiatsu-foot-massager-with-heat/](https://www.homedics.com/triple-action-shiatsu-foot-massager-with-heat/) \-- years ago. I have literally worn the cloth off the massager balls, which in no way affects its usefulness. But any similar one should do the trick.

Fair warning, it will HURT the first few times you use it, but the relief ultimately outweighs the initial discomfort.
[ie5jnug] (score 2, diepte 1) Calcium+potassium+magnesium all help my leg cramps when I was adjusting to standing/walking all day. My calves would wake me up at night in spasms 😣
[ie2yjld] (score 2, diepte 0) REDWING SHOES ARE MY HAIL MARY! You can get them fitted there and u can buy insoles custom to you. Also they have a warranty/guarantee especially when u but then from an actual store u get more love ! don’t buy online. Mine lasting 3+ years and I still love them! I have boots, sneakers and loafers from them 🤩
[ie3fj4u] (score 2, diepte 0) I work fulfillment 8hrs a day, 5x a week. I would recommend Addidas Ultraboost and Asics Quantum 360. I have horrible fascitis and ankle issues.  Ever since I switched to these 2 brands and style of shoes, walking, climbing the backroom ladders, and standing has been smoother for me. I also recommend stretching your legs and elevating your feet on another chair during breaktimes. The shoes are a little pricey but it's worth it, than feeling pain everyday.
[ie4b0vo] (score 2, diepte 0) Try a warm epsom salt foot soak.  And then try Voltaren.  Works great for pain.
[ie5j1g5] (score 2, diepte 0) I spent almost a year out of work because I got very sick after having Covid in 2020. Target's my first job back. I am definitely deconditioned for one. I personally like Clarks Cloudsteppers for shoes, but it's personal and what will agree with your feet. I have wide feet and plantar fasciitis. 

Standing in one place for 8 hours is tough, do you lock your knees? Don't. I think pacing behind the desk or register helps better than standing in one place also, personally, standing took a toll on my back. If you're in between guests, straighten your check lane, get out from behind the register. 

Also, never underestimate Tylenol and Advil. Before your shift and after. Do some light stretches before your shift, and don't just crash on your couch after work. I try to do one lighter household activity after a shift like a bit of vacuuming or laundry, something a bit physical keeps my joints from locking up as much the next day. Think of it like a cool down after a work out. Elevate your feet on a pillow, massage them, soak in epsom salt, hot or cold compresses. After a few months, you'll start feeling stronger. 

I wanted to slap my doctor when she told me retail is "sedentary work similar to an office job" 🙄

We may seem unbothered, but a lot of us are in chronic pain from this job, especially those of us over 25 or 30.
[ie8plnq] (score 2, diepte 1 OP) This is incredibly helpful, I’m trying to do all the that and everything else everyone has suggested outside of buying things: keeping my legs elevated on break, pacing, not locking my knees, Advil etc. I’m at the halfway mark and I’m feeling ok so far! I’m definitely going to look into insoles though and epsom salt!
(Also wtf your doctor is DELUDED.)
Thank you!!!!
[ie0z9jy] (score 1, diepte 2 OP) I’m taking notes, thank you! I don’t have any worn out shoes appropriate for work but I’ll check out your other suggestions for sure!
[ie3wf41] (score 1, diepte 2) I second the ultra boosts I have multiple pairs I rotate for OPU/Standard picking.
[ie0z5i5] (score 1, diepte 1 OP) I closed today for the first time and the door for employees to leave through was on the exact opposite end of the parking lot from my car. After limping over to it and finally sitting down I embarrassingly burst into tears at how much I hurt. 😓
[ie5jbf4] (score 1, diepte 1) Yes! Especially if traffic was bad, so I spent longer in the car 🥹 Then everything stiffens up. Light movement after work helps, even though I really want to just wash off work and crash on my couch.
[ie0y1lf] (score 1, diepte 0) The only thing I can say is it does get better!! Push through and it is very rewarding feeling!
[ie0zbsx] (score 1, diepte 0) hi
of course the abrupt change from WFH to being on your feet for how ever many hours is going to be a factor here. assess your feet and see if you need some sort of insole/support. try those out and switch to comfortable running shoes.
[ie116yv] (score 1, diepte 0) First make sire ur getting enough arch support.

Honestly yeah it's about building strength but what I do is when I get home prop your feet up the wall for 30 minutes. Gravity helps the blood drain from the feet which helps relieve the throbbing hot feeling.

Then at night I soak my feet in Epsom salt.

Also male sure you're standing correctly, leaning to one side, over extending the knees, etc can aggravate muscle pain.
[ie134ua] (score 1, diepte 0) I worked at Target briefly several years ago and my feet were killing me at the end of every shift for a month or so. I came back to Target about 9 months ago and fully anticipated my feet would to take awhile to get re-accustomed to being on concrete slab hours at a time. There have been many nights where I laid on the floor and elevated my feet as soon as I got home, which definitely helped. Cushy shoes with good arch support are a must and worth the investment - Allbirds are working well for me. You’ll get there too.
[ie14f05] (score 1, diepte 0) Massagers like theragun are a lifesaver. Having 2 pair of shoes that you rotate from day to day also helps. It sucks.
[ie4xbvu] (score 1, diepte 1) I agree get Adidas any with the ultra boost technology is a god send have it bee yeezys or just ultraboosts they are the only shoe i can work a shift in and not feel horrible after
[ie1jsu7] (score 1, diepte 0) I have been through my fair share of shoes being in fulfillment. I currently wear ASICS with the gel sole. Best shoes ever! Before that, I wore Addias. I originally wore Nikes when I first started but they killed my feet AND I fell off a ladder!
[ie1ux5e] (score 1, diepte 1) Asics are what I wore in vet med and I continue to wear them back at Target.
[ie1nbez] (score 1, diepte 0) Shoes and inserts don't matter so long as they are comfortable and shock absorbing. Invest in a decent foot massager. I abuse mine when checking my emails before work; roughly thirty minutes hitting the arches, heels, or whatever aches the most. Also stretch your calves, it makes a huge difference in how your heels feel, which in turn loosens the rest of the bottom of your feet. I've worked on my feet for decades, and the massager has made the biggest difference out of everything I've tried.
[ie1tr2s] (score 1, diepte 1) Any particular massager you recommend?
[ie2h4aq] (score 1, diepte 3) Nice dude thank you
[ie2hcwp] (score 1, diepte 0) Most welcome
[ie9squ8] (score 1, diepte 1 OP) Potassium and magnesium, got it! I had no idea they helped with soreness!
[ie44vhk] (score 1, diepte 0) I normally work in either an adidas ultraboost (when I was the TL over fulfillment) (during Q4). Or dr martens. Those are pricy. But once you break them in. I love wearing them for work
[ie56x83] (score 1, diepte 0) I’m all about vans ultrarange. Love them! I have ehlers danlos syndrome and it hurts everywhere. But my ultrarange have saved me!
[ie9nw49] (score 1, diepte 2) Yay! I am happy it was helpful 🙃
[ie0z75z] (score 0, diepte 1 OP) Love a good Hellraiser reference!
[ie149u7] (score 0, diepte 0) The only shoe that’s worked for me is the Hoka Profly. They’re pricey (mine were $137 after tax) but they’ve saved my feet after months of pain.

