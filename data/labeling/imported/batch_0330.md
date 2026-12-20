# Label-batch batch_0330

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
Schrijf het resultaat naar `batch_0330.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1x2fqu4, obvvkw, 61x3b5, 1ebj5eo, 3z5aql, odzjz1, qv0df8).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1x2fqu4 ===
SUBREDDIT: r/Chefit
DATUM: 2026-10-10  SCORE: 3  REACTIES: 37
TITEL: Help, I need to know the best pair of non slip shoes for wide feet working 10 hour days in a kitchen.
POST (source_id=post):
I’m currently wearing crocs and my back is killing me by the end of my shift.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pf1wdlr] (score 5, diepte 0) Hoka nonslip
[pf249d2] (score 4, diepte 1) I always found crocs make my feet rot.  They dont breathe well at all.
[pf1poju] (score 4, diepte 0) Blundstones
[pf25jnq] (score 3, diepte 0) Have been on my feet in retail for 35+ years, my ultimate new favorite is Orthofeet----love the Verno model which is also part of their slip-resistant line-up. Wide sizes. A little pricey but worth it. You'll thank me!!
[pf33gbn] (score 2, diepte 2) Fact
[pf6gei1] (score 2, diepte 1) blundstones are tanks but they are a pain to break in and not a lot of give in the toe box if your feet are truly wide. i switched to some birkis with the cork insole and my lower back stopped screaming after like 3 days. the room in the front is way more generous
[pf23pf1] (score 2, diepte 0) Dansko clogs, available in men's & women's. Very well-made and built for professionals that are on their feet all day: 
https://dansko.com/collections/mens-professional
[pf75y3q] (score 2, diepte 0) How much you looking to spend? Cause I had a pair of red wings that lasted me 6 years of absolute abuse. When it was time to get a new pair (they really fucked up all their shoe designs), I opted for a pair of thorogood's. If you're not looking to drop $300 on a pair of work shoes, get a really good pair of insoles. I like having a rigid toe rand because I've had a coworker break an oven door off on to my foot, and just last week our entremetier almost sent a knife through his foot twice. The high top design gives me added ankle support. I'll spend just as much money on a good pair of non-slips as I would a knife because I have scoliosis and will drown myself in the fryer before dealing with back pain from a cheap pair of shoes.
[pf4zgb2] (score 1, diepte 1) Enough room in those bad boys for my custom orthotics 👵🏼
[pf1qihd] (score 1, diepte 0) I have wide feet, and my go tos have been snibbs. I don’t think they last as long as some other shoes and they can be a bit pricey but I never have any pains or issues
[pf1t45j] (score 1, diepte 0) Superburki or blundstones
[pf1zh0k] (score 1, diepte 0) The best shoes I ever had got discontinued - Dansko Wynns. 10 hour days became tolerable and my feet weren’t killing me after
[pf2cbia] (score 1, diepte 1) SAS are so good. Was lucky enough to buy at the outlet in San Antonio. My go to dress-work shoes were always Nunn Bush
[pf33moq] (score 1, diepte 1) I find the dansko to be good for relieving heels but not wide enough.  Great shoe though.
[pf244ds] (score 1, diepte 0) Sika clogs.  They last me 2+ years and i walk 10000-25000 steps a day.  They are the best non slip i have been able to find in the last 24 years, the only thing that they slip on is ice.
[pf2e27v] (score 1, diepte 0) Hoka Bondi SR, over 20 years working in kitchens, these has been my favorite shoes, currently using a pair that is over 1 year and still going strong.
[pfdi7zs] (score 1, diepte 1) They’ve been my go to for years now, definitely my foot and knee pain, but I can’t seem to get more than 6-8 months out of them
[pf2hc50] (score 1, diepte 0) All my wide feet guys love keen
[pf2mrpa] (score 1, diepte 0) Klogs or Birkenstock Boston with the kitchen treads
[pf315pp] (score 1, diepte 0) Hey Dude

Look for wide
[pf4c2et] (score 1, diepte 0) New Balance 515. Comes in wide. Just got a pair after having to retire my Birkenstocks
[pf4lcij] (score 1, diepte 0) Snibbs fit my wide feet and are holding up on about 2 years now.
[pf63pmo] (score 1, diepte 0) Keen Utility men's PTC dress Oxford.  
  $115. Will last two years and your feet will  
Feel good especially with some $25 dr scholls  
Inserts every 4 months
[pfedqau] (score 1, diepte 0) Croc Bistro Pro with LiteRide + Dr. Scholl’s insert
[pfi7evp] (score 1, diepte 0) On top of wide feet, I’ve had issues with plantar fasciitis and ordered a pair of Kuru slip ons after seeing several ads and reading reviews.  5ish months in and going strong and very comfortable.
[pf1piod] (score 0, diepte 0) Crocs with good insoles
[pf1pv2h] (score 0, diepte 0) The kitchen crocs honestly
[pf1rnfj] (score 0, diepte 0) I have wide feet, and always got along pretty well with Crocs.  Saw another wide footer in a comment section the other day mention that New Balance also makes a pretty good wide footed kitchen shoe.  I’ve never worn the kitchen shoe, but having wide feet, New Balances are my go to in normal life.  So I’d imagine the kitchen shoes would be good as well.
[pf1ulg4] (score 0, diepte 0) I wear New Balances, not the kitchen shoe, currently a 410v9. AND I put an insert in them from day 1. Like the Valsole Heavy duty high arch 220+. They take a solid month to break in and last over a year. I also wear them kick off loose.
[pf1vg0w] (score 0, diepte 1) Have a pair of NB and they work well
[pf1x27w] (score 0, diepte 0) What ever you wear always have two pair, so you can rotate them any day. I also use the bowling alley shoe disinfectant spray.
[pf225ps] (score 0, diepte 0) Fitville sneakers.
They're just sneakers but I was a chef for over 40 years and I wore those for the last 20. Great width not technically anti slip but they do the job.
[pf22pmn] (score 0, diepte 0) Mozo is a great brand. I have wide feet and they are wonderful.
[pf22u1g] (score 0, diepte 0) Hidden gem but on the expensive side is San Antonio Shoes (goes by SAS). They got popular making shoes for nurses. Later they started making nonslip kitchen shoes. They have extra wide options and they last forever. They’re made from one piece of leather instead of stitching pieces together. They come with a really thick insert and it’s super comfy. 

The only downside? $300 or so. 

https://www.sasshoes.com/mens-slip-resistant-collection/?prefn1=bfxHazmat&prefv1=false
[pf265vv] (score 0, diepte 0) Croc bistros
[pf2fwot] (score 0, diepte 0) Literally just crocs for me 🤣

=== THREAD obvvkw ===
SUBREDDIT: r/Serverlife
DATUM: 2021-07-01  SCORE: 5  REACTIES: 37
TITEL: Shoe recommendations?!
POST (source_id=post):
My feet and knees are hurting SO badly from my 9 hour shifts 5 days a week and I’m only 26 😭 Does anyone have any shoe recommendations that are really comfy and non-slip? Or insole recommendations? I have to wear all black!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h3qtcz3] (score 7, diepte 0) I’ve been wearing the same pair of Doc Martens Slip Resistant 2976 Chelsea boots for over a year now and they’re literally my all-time favourite pair of shoes. Can walk through the kitchen without slipping and work 12+ hours shifts with absolutely no pain. Recently invested in some expenny insoles too, feels like I’m walking on clouds ☁️ https://www.drmartens.com/us/en/p/24383001
[h3qkyyt] (score 6, diepte 0) Sketchers with memory foam soles - best decision I ever made! Like walking on clouds…
[h3qspce] (score 4, diepte 0) Slip on Danskos. Life changer for me at the same age. Expensive, but I had 0 regrets (or pain) after I got my first pair. Also well constructed. Each pair lasted well over a year, when I had been running through your regular ol' non slips at around 4 pairs a year.
[h3qe7uu] (score 3, diepte 0) I really love my clove sneakers. They were originally made for healthcare workers, but I decided to get myself a pair to try out for the industry and they're great. They've saved my ass on many doubles. They're wipeable and really comfy. 

They're not non slip in the definition of non slip but they have really grippy bottoms and when I drop off dishes in the back I don't feel like I'm going to eat shit on the wet floor. Think doctors or nurses doing long shifts and running around with bodily fluids on the floor kinda thing. 

They have an all black option, too. 

They're a bit pricey, at $130 but I have always been of the school of thought that if you cheap out on certain things, you'll just end up spending the same amount of money or more by replacing them constantly than if you just bought a good quality thing to begin with. 

They do crease a little, but I have 2 pairs that I alternate back and forth so I'm not wearing one pair out all the time. 

They're also super cute and I get a lot of compliments on mine. I don't wear the all black, so people think I'm wearing these fancy shoes to work and I'm like "they're made for here, they just look super cute!" Haha. I can't praise these shoes enough, but I promise I'm not a shill for them. They're just a local company to where I live so I originally just wanted to support a local biz and ended up loving their product.
[h3qqjdu] (score 3, diepte 2) Do you get the “for Work” ones? Sketchers have been my tried and true since I’ve started serving and I worked in a tex Mex for a while, guac and taco grease at SLIPPERY and I know cause I started as a host and used to wear shoes without the nonslip, but once I bumped up to serving I never had any issues with sketchers, as long as I get the “for Work” line cause they are specifically non slip. Unless maybe it’s the particular floors at the nursing home
[h3qryt2] (score 3, diepte 1) I’m gonna second Skechers, but add that one should specifically look for the “Max Cushioning” line. They’re a little pricier, but when I tell you I feel like I’m walking on a CLOUD. I have had very very minimal pain since trying the max cushioning, and Im walking back and forth on concrete, up and down stairs and all around a stretch of beach (pool and beach server for a resort) for 40+ hours a week. No more joint pressure, no more back aches, even my feet barely hurt, truly just the inevitable pressure that builds from being on them all day, but no *real* pain. Truly beautiful. And even tho they’re unfortunately excluded from most sales, if you go to the physical store they give a solid  30% discount to a lot of work places. And they have a whole “for Work” line that is all non-slip, so I get the ones that are a crossover with the Max Cushioning
[h3rwksb] (score 3, diepte 1 OP) ahh my black shoes have to have a "polishable upper" so like leather or something...no sneaker-type material.

&#x200B;

edit: i just saw the max cushions with the polishable upper and oh man they are HIDEOUS
[h3qqga4] (score 3, diepte 0) Born’s. Expensive but great. If you want an insole, get a Birkenstock insole, and add it to an inexpensive pair of no-slip sole shoes. Non slip shoes can’t be forgone, IMO, because the stability alone adds more comfort than you think.
[h3qtgqi] (score 3, diepte 1) They’re also not hideous.
[h3qu1cq] (score 3, diepte 0) Birkenstock "Birkies", clog type, great support, won't slip on wet kitchen floors, wipe clean. About $90. Last about 2 years, full time.
[h3tznqb] (score 3, diepte 0) Here’s what I typically post. 

I recommend the following... 

- Birkenstock clogs for those who are tall or on the bigger side, or whom have wide or flat feet. (6’+ 240lbs+) 
- Crocs for Work if your on the shorter, slimmer side, and if your feet ARE NOT wide. 
- Shoes for Crews if you need a more dress shoe looking shoe for business casual wear but that is still appropriate for kitchen/restaurant work. Keep in mind Shoes for Crews are awful, and overpriced for what they are, if you have wide feet, or are tall or bigger than average shoes from them will be very painful for you. 
- Redwings are decent middle of the road working boots but only a few of their shoes are appropriate for the kitchen/restaurant. 
- Vans, Nike, Adidas, and New Balance all have nonslip work shoes but there middle of the road on price and are fairly low quality, you will want to change the insoles out immediately if you go with any of them. 
- Reebok are good shoes for taller people, they are relatively decent on slip resistance, however if you are a bigger guy or gal, you will find them lacking sufficient support for you. 
- San Antonio Shoemakers SAS makes excellent high quality and waterproof shoes, nonslip and basically a dishwashers dream shoe. Good for those both tall and short, slim and big. Very expensive. 
- Sketchers has some decent work shoes for the restaurant environment, however again, if you are a big or tall person you will probably find them to be very painful. 
- Klogs and Mozo have decent shoes as well but I would grade them as middle of the road quality, they work for just about all builds, but they wear down much quicker than a more high quality choice. 
- Danskos are decent shoes as well, but some people find them to fit a bit tigher than other brands, I personally did not like my Danskos when I wore them, they felt very tight and I have large feet. 

Some general tips when picking shoes...

1.) Quality is king, don’t cheap out on your footwear, if you have to, purchase a cheaper shoe while you save for an actual shoe, it’s an investment in yourself and it makes a huge difference. 

2.) If you need an insole after one use, that’s probably not the shoe for you. 

3.) If you want insoles, skip all the marketing gimmicks and so called custom fit insoles, make an appointment with an Orthopedic specialist and get a real custom Orthopedic insole. Your feet and bank account will thank you. 

4.) Always wear appropriate socks with your shoes, padded for heavy walking, lightweight for hot environments, quick drying or moisture wicking for wet environments, or a mix of these features, make the investment in good socks, and make sure they fit correctly, not too tight, not too lose, just snug and comfortable. 

5.) Make sure your shoes fit correctly, not loose, this is a safety hazard, and not too tight as this is painful, you should be able to slip a finger between the top of the shoe and your foot with ease. 

6.) Use a foot powder to keep your feet dry, it’s as important as good shoes and socks and makes a huge difference in comfort. 

7.) It takes roughly a week of 6-10 hour shifts to properly break in a new work shoe, however, if on day one of wearing a new shoe you have blisters, your feet are swollen, or you are experience pain that is enough to warrant taking an aspirin or soaking your feet, then its probably not a good choice to keep wearing the shoes. New shoes should be at there peak comfort about 1 week into wearing, they should not be more painful to wear as the week progresses. 

I say all this as a guy with 10+ years of frontline work in the industry, 6+ years as a dishwasher/steward, and 12+ years as a supervisor/manager. 

I am 6’1” and 350lbs+... I have also worn dozens of shoe brands, in dozens of shoe types, different fabrics, different socks, etc... 

My golden rule with footwear choices: Quality.
[h3qdrrj] (score 2, diepte 0) Cloudsteppers by Clarks! Game changer and under $100.
[h3qguns] (score 2, diepte 0) San Antonio Shoes, or SAS, makes really great shoes for work. I wear the Liberty ones personally and man what a game changer! 

I have a ton of foot issues (missing bones, broken bones, tendinitis, just general all the time foot, hip and knee pain) and since I switched to wearing all SAS shoes I can finally walk basically every day with little pain.
[h3qxfak] (score 2, diepte 0) Shoes for Crews! Also compression socks. Haven’t tried the socks yet, but just ordered some. Many people have recommended them to me.
[h3r4eka] (score 2, diepte 0) I recommend Clarks non-slip. Danskos are nice too, worth the price.
[h3rx6q5] (score 2, diepte 1 OP) lol i'm wearing the ugliest pair of clog-like crocs rn. they're hideous but the non slip is solid which is good. but they're also the ones that have my feet hurting so badly all day even when i'm not working and recently been having some knee pain.ugh. hope you have better luck tho <3
[h3rz1dp] (score 2, diepte 0) i have Docs. they make a non-slip shoe that’s made for people who spend hours on their feet. EXTREMELY comfortable, and cool enough to wear outside of work. my restaurant requires leather, lace-up, nonslip.
[h3tqa7i] (score 2, diepte 0) I’ve used shoes for crews for years! Pricy but they last! I’ve tried the nonslip Walmart ones and they caused me so much pain.
[h3r66bt] (score 1, diepte 1) I checked their website and will probably get a pair on my next paycheck, thank you for the rec!!!
[h3qwu4f] (score 1, diepte 3) I did not know there was such a thing! I will definitely check them out, thank you so much.
[h3rw9xu] (score 1, diepte 4) No problem, cause yea otherwise I would imagine them being slippery!
[h3s4gmz] (score 1, diepte 3) I’ve got some BOB’s at the moment but honestly never found them slippery even on just mopped laminate flooring. I usually get the pumps from the walking range but fancied a change. There is a much better range in America though, I usually ship them to the UK!
[i7e43k5] (score 1, diepte 2) Sketcher will have you sliding all over the floor! DO NOT GET THEM!
[h4bjcyj] (score 1, diepte 2) >max cushions with the polishable upper

LOL I was looking at those too, I looove my sketchers but also have to find a pair that's not gym-shoe like.... did you have any luck?
[h3rwqzl] (score 1, diepte 1 OP) i've totally been thinking about getting these but was unsure if their non-slip enough
[h40od2t] (score 1, diepte 2) Definitely not. Was wearing them the day they arrived in the post!
[h40oddj] (score 1, diepte 2) Definitely not. Was wearing them the day they arrived in the post!
[h3r6mtd] (score 1, diepte 1) Oh I like these!!! How heavy are they compared to regular docs and do they need break in time?
[h40obia] (score 1, diepte 2) I own a couple of pairs of normal docs and they are pretty similar in weight. Took no time to break in, started wearing them immediately. Nothing compared to my other docs which quite literally tore my feet apart lol
[h3rww5w] (score 1, diepte 1 OP) oh cutee!! do they take forever to break in?
[h40o6gb] (score 1, diepte 2) Was able to start wearing them immediately with no pain! I honestly can’t recommend these shoes enough. Mad I didn’t buy 2 pairs
[h3rol67] (score 1, diepte 0) Anybody tried crocs? Just ordered myself a pair and I’m hoping they are comfy.
[h3w4m2c] (score 1, diepte 1 OP) which ones!/link? i <3 docs
[h40ojqg] (score 1, diepte 2) I’m guessing these are the same as the ones I recommended - the non-slip collection has lace ups and chelsea boots
[h3w4qrg] (score 1, diepte 1 OP) amazing
[h5ae2p9] (score 1, diepte 0) Clarks! They aren’t just for old people, I swear! 

They even have slip resistant high heels I bought when I managed a dining room—so comfy and worth the money. They last longer than shoes for crews and sketchers do. Replacing your shoes often is important for your feet/legs, but Clark’s don’t fall apart as fast from daily wear as the more popular slip resistant brands do.
[h3qpxr2] (score 0, diepte 1) Sketchers are slippery! I work in a seniors home and when the floors are just washed I have to be very careful. I can easily do 10,000 steps per shift in them though with no sore feet.

=== THREAD 61x3b5 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2017-03-28  SCORE: 17  REACTIES: 37
TITEL: Best Shoes?
POST (source_id=post):
No tale to share please erase if this is breaking any rules*

Best shoes (under $50) you can recommend?
I'm working the bar 12 hour shifts back to back every weekend and 9 hours on Sunday.  My feet hurt. 
Please help. Hopefully something I can go out and pickup but I totally don't mind ordering online :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dfi0atq] (score 4, diepte 0) Dr. Scholl's makes a few decent pairs with insoles built in. 

Couple things to remember... 

Water proof/water resistant shoes. Seriously. Wet feet suck. 

If you can afford them, the Dr. Scholl's custom insoles are worth the price. About $40-50 but they do help. 

When you can save up the money, spend serious money on shoes. Like $100-150 (or more). Took me a while to finally listen to my mother about that fact. (she was in the service industry for over 40 years. Told me that a good pair of shoes was better than a neverending pen) 

Soak your feet when you get home. Then elevate. It'll help with the pain and swelling.
[dfi1224] (score 4, diepte 2) Not sure what county or state you are in, but there is a shoe store called SAS primarily in the southern part of the US that has good pairs. But you will be looking at a couple hundred dollars just for one pair.

Custom insoles will (the expensive ones) will hold you over for a couple months.
[dfiptsh] (score 4, diepte 0) When I used to work my long shifts I would wear sketchers, super non slip and extremely comfy but not waterproof. I could work 10 hours in those things and not feel any pain in my feet. I think they retail a bit higher than $50 but I had gotten mine on sale. 

Now that I work shorter shifts I got Safe-T-Steps from Payless shoes and they do the job, and are waterproof. I wouldn't want to work more than 6 hours in them though.
[dfi01oy] (score 3, diepte 0) Try to get Redwings or at least some paramedic/FD/PD shoes.

My daughter borrowed my EMT boots,  they lasted forEVER. 

Plus OSHA ok'd for slippery surfaces. See if you can save up for a pair.
[dfi0gyt] (score 3, diepte 1 OP) There is actually a redwing shoe store by me I'll have to check out! I wore flats 2 days in a row and my feet where the size of basketballs when I was done! I'll also look into EMT shoes,that's a great idea! Thank you!!
[dfj4ge3] (score 3, diepte 0) Danskos. You will need to save up for a pair as they are over $100, but they are the best and are well worth it as they will last you forever. They are also slip resistant. Not pretty, but your feet and back won't care.


They are approved by the American Orthopedic Association (or something like that) - many doctors/nurses wear them since they are on their feet for so many hours at a time; my brother-in-law is a surgeon and won't wear anything else when he operates.
[dfjk9s1] (score 3, diepte 2) Warning with the clogs, they are high and lack ankle support so if you're like me it's very easy to twist your ankle while wearing them. I just picked up a non-clog style shoe from Dansko and am so happy.
[dfjilv8] (score 3, diepte 1) Absolutely Danskos! Totally worth the price, they NEVER wear out.
[dfizkr1] (score 2, diepte 2) I don't know about restaurants, as I only come here to read the stories, but I've worked in service and construction for the last 12 years, and I would definitely recommend Redwing shoes. They will last through chemical spills, fire, and being soaked for a week straight. My last pair wore out after like 5 years, and I used them as river shoes for another 3 years before I lost them in a move. They're a bit pricy, but certainly worth it.
[dfiu2ke] (score 2, diepte 0) I haven't served for a few years, so my info could be a bit dated. However, my favorite shoes were a pair of doctor Scholl-like ones from Walmart. I spent $20-$30 at the time, and they lasted 8 months. This was amazing to me because I worked doubles almost every day. My previous pairs (purchased from shoes for crews through my job) would last 2-3 months max in the same circumstances and were awfully uncomfortable.
[dfjkes0] (score 2, diepte 2) yeah - most typically have a whole section of work shoes, including multiple non slip restaurant specific choices
[dfj48qp] (score 2, diepte 0) My current faves for work are Nike Frees but those are over $50 and not for everyone.

My other go-to is to buy a pair of $50 Dr. Scholls Custom Fit Orthodics and stick them in any pair of cheap sneakers (I buy $12 ones from H&M). The cheap sneakers wear out/get dirty and I just toss and buy a new pair, but with the orthodics they're just as comfy as more expensive sneakers.
[dfjmkm0] (score 2, diepte 2) Yeah, speaking only for myself obviously but I have zero foot pain and only some tension/soreness (unavoidable if you're on your feet all day really) even after a double with the Dr. Scholls + cheap sneakers. I love those insoles.
[dfjhfo0] (score 2, diepte 1 OP) Never heard of Danskos! I'll do some research and check it out thanks!
[dfjnk3g] (score 2, diepte 3 OP) Good to know! Im kinda clumsy and might need to take that into consideration
[dfjo1fo] (score 2, diepte 4) I'm clumsy too! To the point where I used to think I'd never be able to be a waitress because I'd drop the food. Proud to say that's actually never happened after four years! But if you're like me with the physical semi-awkwardness take my advice and don't do clogs. My feet were going sideways at least once a day. I got pretty good at catching myself before I caused lasting ankle pain, but it's not a game you want to play 😓
[dfjhhdy] (score 2, diepte 1 OP) My coworker told me about Birkenstocks and crocs!
Epsom salts! Great idea! Adding 2 the list!
[dfja5gj] (score 2, diepte 0) From my experience, all black leather shoes last the same. It depends on your upkeep. Leaving crap on your shoes will definitely degrade them
[dfjpedf] (score 2, diepte 0) Do what you need to do for shoes (suggestions below) but also look into stretches and strengthening exercises for your feet. 20 minutes in a pair of YogaToes a day made a huge difference for me.
[dfkgdzs] (score 2, diepte 0) Not for under $50, redwings are pretty good though. I used oxfords with highend orthopedic inserts these days. Expensive but my dress shoes feel like sneakers.
[dfkh4r5] (score 2, diepte 0) I have some slip resistant converse-style shoes from Walmart and some prescription foot insoles. I have a knee problem but the cheap shoes definitely negate all benefit I'm getting from my custom insoles. Don't cheap out on shoes
[dfkhv8q] (score 2, diepte 0) Skate shoes, even if you dont skateboard.
[dfkl2y7] (score 2, diepte 0) I legit hate Crocs. Like so so much. BUT. I can work 7 days a week in them and my feet don't hurt. They don't slip. I don't fall. So I keep wearing them.

Crocs Bistro, like $35 on Zappos.
[dfmvht8] (score 2, diepte 0) Shoes For Crews. They have plenty of styles and most are under $60. All are non-slip. I pretty much live in mine, and I
 haven't slipped at work since
[dfmvhsh] (score 2, diepte 0) Shoes For Crews. They have plenty of styles and most are under $60. All are non-slip. I pretty much live in mine, and I
 haven't slipped at work since
[dfvwopn] (score 2, diepte 0) Shoes for crews is my go-to. They have lots of styles under 50$ that are super comfy
[dfjh7hn] (score 1, diepte 3 OP) They def sound like they are worth the money! Thank you!
[dfi0kjl] (score 1, diepte 1 OP) Thats exactly what I did! I was a dumbass and wore flats for two shifts and then converse for another. I'm going to get a foot message and pedi in the morning to treat my poor feet.

The dr.scholl custom insoles,could they help with my converse? Instead of getting new shoes Or would buying just better shoes be the best way 2 go?
[dfi18tw] (score 1, diepte 3 OP) In VA! I've never heard of SAS but will look into it! Thank you!
[dfjh94g] (score 1, diepte 1 OP) My old coworker actually recommended the sketchers! I will try them out in the AM!
[dfjhb9m] (score 1, diepte 1 OP) I'll go there tomorrow and try some on,never thought of wallyworld for shoes! Thanks!
[dfjhc2u] (score 1, diepte 1 OP) That's what I'm thinking! Buy the insoles and save up for a good paid over $100! Thanks
[dfk6fca] (score 1, diepte 5 OP) Hahah you sound like me! I'll write off the clogs!
[dfj4kal] (score 1, diepte 0) nonslip crocs and shoes for crews are your cheap options. Dansko has mixed reviews and is pricier. Eventually you might want to spring for a pair of Birkenstocks and a good pair of insoles. You could really mess up your feet with cheap shoes. 

Your feet wipe probably hurt no matter what, 12 hour shifts are awful. Epsom salt helps.
[dfjhi3v] (score 1, diepte 1 OP) Of course! I work at a brewery so not so much food but plenty of beer clean up.
[dfk6gc6] (score 1, diepte 1 OP) Holy crap! What a great idea! Googling now!
[dg104j4] (score 1, diepte 0) I wear Aldo or Steve Madden dress shoes with Dr. Scholl's insoles.

=== THREAD 1ebj5eo ===
SUBREDDIT: r/bartenders
DATUM: 2024-07-25  SCORE: 10  REACTIES: 37
TITEL: My feet are killing me
POST (source_id=post):
Hi so I've been a bartender for 3 years and tried plenty of different shoes for working. But my feet are still killing me during my shifts I was wondering if anybody had any insight on a pair of insole or shoe that does not look like a pair of bowling shoes:)).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[let5lr5] (score 10, diepte 1) Comfortable shoes and compression socks. Or uncomfortable shoes and compression socks. 

Basically, wear compression socks and something to keep your feet dry.
[let4myz] (score 8, diepte 0) I have plantar fasciitis and bunions and endless foot pain and I wear the canvas upper doc martens and feel absolutely great at the end of my shift.
[letcs2y] (score 6, diepte 2) Shoes for Crews.
[letj1p6] (score 6, diepte 0) Birkenstocks 100%, they have a nonslip line and it’s the best shoe I’ve worked in! You do have to break them in but it doesn’t take too long!
[leto6od] (score 4, diepte 0) High quality work socks (they do make a big difference), break the bank on shoes, and yes, inserts as well.  

Also, when shaking drinks, walk back and forward.  It's good for the back and feet.
[let5fjn] (score 3, diepte 1) Odd, maybe I’m buying the wrong docs. I refuse to wear my docs any day where I have to be on my feet for a while.
[let5l4z] (score 3, diepte 0) I hear insoles are the best way, but I’ve never bought any. I’ve worn lots of different shoes in my day as a sneakerhead, the most comfy I’ve found are adidas ultraboost, adidas NMDs, and Skechers.
[let9476] (score 3, diepte 0) Casual or formal?
[leteij2] (score 3, diepte 0) Big fan of Blundstones. Well made, water resistant, unisex, look fairly sharp. 

BUT I had to break them in a little because they felt a smidge narrow at first. Now they feel great.
[letmap6] (score 3, diepte 0) Hoka Bondi SR and good compression socks
[let7zfi] (score 2, diepte 0) 15 years in, been working with a broken bone in the top of my foot since 2015 (last time I will ever pitch in softball) that will never heal without taking 4-6 weeks of complete bed rest. Skechers, insoles, and a plastic insert to keep my arch supported.
[letapr8] (score 2, diepte 1 OP) Casual
[leto9fk] (score 2, diepte 3) Great work shoes ^
[letdqwa] (score 2, diepte 0) Hokas are spendy AF, but my feet feel better rhan they have since I was in high school.  Bondi SR is the model I went with, SR is the slip resistant variant.
[letjku4] (score 2, diepte 1 OP) Yes I work with them in winter when the weather is colder but in the summer it gets so hot I can't even think about it.
[lex4mhh] (score 2, diepte 1) I have blundstones with superfeet insoles and I feel like I’m walking on clouds. Life changing
[letwm6b] (score 2, diepte 0) Research barefoot shoes, my feet pain never came back.
[lew87ex] (score 2, diepte 0) Get custom orthotics and go see a chiropractor that does device only adjustments. They literally changed my life!! I’m hyper mobile and no one ever told me so 2/3 of my spine was frozen or the vertebrae were all stacked and locked in place and one leg is shorter than the other.
[let6il3] (score 1, diepte 2) Second the compression socks!! Big game changer no matter what shoe I wear
[leth0eh] (score 1, diepte 1) I also got the Bondi SRs recently and I honestly love them. I needed extra insoles too because I have extremely high arches, but after an initial break-in period of about 2 weeks they became my most comfy shoes and I never think about my feet or shoes while I'm wearing them.

I hope OP takes this advice. They're SUPER spendy, but honestly so worth especially if you have PF or difficult arches, and I have both.
[lewz84s] (score 1, diepte 2) What kind of insoles did you get?
[lexmmh1] (score 1, diepte 3) I have Tread Labs blue insoles and then I also have an additional arch support gel in there, because high arches are high maintenance af.
[lewtqo7] (score 1, diepte 1) These are not non slip tho right? I keep wanting to but my bar requires shoes to be non slip
[lexlo2a] (score 1, diepte 2) They are slip resistant but not explicitly non-slip. My experience is that slip resistance is really good but depends on how hard your bar polices that.
[letfswf] (score 1, diepte 0) Find somewhere with the machine that scans your feet. I had it done at Red Wings and dude told me the exact insole I wanted. Changed my life and that's not being hyperbolic.
[levzk2t] (score 1, diepte 1) How long you’ve had yours for? I’ve been looking at them and just wondering how long a pair generally last in the industry/ what floors your job has.
[letvmg8] (score 1, diepte 0) Straight up the investment in your feet is important. I got tendonitis in my right foot recently on top of a million other issues and can barely be mobile sometimes. I have Hokas, kurus, and kitchen clogs. My current job I really just stay behind a bar all night, so the kitchen clogs are ideal, but anything you have to walk a lot I recommend getting a pair of hokas and a pair of kurus and switching between them.

I know it sounds insane, but they will both last much longer and if you’re anything like me you’ll be less likely to miss out on a lot of fun stuff because your feet hurt.
[leuru3v] (score 1, diepte 0) I asked a similar problem that I asked this sub last year. My feet pain were starting to turn into leg and worrying knee pains. Splashed out on a pair of Hokas at the recommendation of a few people and honestly it’s been a life saver.

Can comfortably stand for 12/14 hour shifts now with zero pain in my knee. Can’t recommend them more and thank the wonderful tired bartenders here for the suggestion
[lev0x27] (score 1, diepte 0) I wear Brooke running shoes.  But you could also get custom-made insoles.  Do you have any mats at work to stand on, instead of the hard ass floor?
[levcbfa] (score 1, diepte 0) Dr Schol insoles. About $50.  For my feet I use the CF440’s. They last 3 to 6 months depending on use level. At the stores that sell them the is a platform you stand on, it measures the pressure points and suggests what model to buy.  They really help!
[levoyux] (score 1, diepte 0) If you can spring for Hokas they are game changing
[levzj0o] (score 1, diepte 0) I just bought some shoes from Orthofeet last week after roughing it for 10+ years on normal shoes with insoles, and I can already tell a WORLD of difference.


I've come home from 3 shifts and once I kick them off, my feet feel... normal.
[lewcz14] (score 1, diepte 0) They're pretty expensive at about $160 in my area, but Hoka makes a black non-slip work shoe that is by far the most comfortable I've ever worn with 23 years in the industry.
[lewlalg] (score 1, diepte 0) non slip crocs are the only shoe that help with foot pain after ten/twelve hour kitchen shifts. i also bought them a half size too big to give my foot room to spread out. they look dumb though.
[lex3vnx] (score 1, diepte 0) To reiterate what other people are commenting, I wear good running shoes, insoles, and compression socks.
[lexcmfb] (score 1, diepte 0) HOKA shoes will help you so much! They feel like you’re walking on clouds. 
I also use work wear insoles.
If my feet are killing me, I also do an Epsom salt bath.
[lexfwib] (score 1, diepte 0) The non slip birkenstock clogs are amazing. The “kitchen” crocs are pretty good too, especially if you have wide feet.
[lf4ka58] (score 1, diepte 0) Superfeet for insoles most people will tell you get green but I’m a big fan of orange. If you are willing to shell out the scratch Redbacks are similar quality to old blundstones and solovier are made by the same place that used to make doc martins before they outsourced the manufacturing outside the uk. Also try to replace your socks every year ish or so if you can nice good socks make a world of difference

=== THREAD 3z5aql ===
SUBREDDIT: r/starbucks
DATUM: 2016-01-02  SCORE: 12  REACTIES: 37
TITEL: [RANT] Stop pulling up to our drive thru four feet away from our window!
POST (source_id=post):
The same lady comes to my Starbucks and orders the same drinks but always different sizes and never specifies the sizes before carrying onto the next drink. And then she always pulls up to our window, four feet away and doesn't even try to reach out to give me her money. I have to climb halfway through the window because I'm only 5 feet tall. I'm congested, tired, and too short. 

End of rant. Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyje6rs] (score 19, diepte 0) I don't even try to reach anymore. I'm pregnant and I can't be leaning on my belly because customers don't know how to drive. I hold my arm out the window as far as I can and then dont stretch or lean and just wait for them to stretch to get it. Fuck it. I'm so over people sitting 5 feet away, or smoking and blowing smoke in my face (which is actually illegal where I live but management won't put a sign up to remind people!)
[cyjfu13] (score 18, diepte 2) She cares. She LIKES to see you scrambling for her money. It makes her feel rich and important and it belittles you. That's why she does it. It's same as the people who make you reach for cards and money in the store, holding it out with their stupid little t-rex arms.
[cyjgfu1] (score 6, diepte 3) I've had somebody pull their money back whenever I would reach for it, like I was a dog and they were teasing me with a toy. They thought they were being funny. I was not amused.
[cyjq5cc] (score 6, diepte 1) I have been 'pregnant' for about 3 years now!! I'm a little chubby, *and* I'm a little older (47), so it makes for a *reeeeeeally* awkward interaction when I ask a customer to "meet me halfway"...not a one has called me on it, they're just like, "Uhhhhh, sure...sorry I parked too far :/" hehe
[cyjbqdx] (score 5, diepte 0) So why not just ask her to pull closer to the window?
[cyjvrck] (score 5, diepte 1) This is the second post I've come across you specifically calling this guy out. Leave the drama in that thread and let it be.
[cyjdyyf] (score 4, diepte 1 OP) Except for this lady is actually rude most of the time when she orders.
[cyk5fep] (score 4, diepte 1) Dude, I don't even know who you are. Glad I made such a big impression on you though lol
[cyjiuap] (score 3, diepte 4) Yep. This is apparently a thing with some customers. It's horrible behaviour.
[cyjvoam] (score 3, diepte 4) I just stand there with a careless expression and an outstretched hand when they do that.
[cyk3irb] (score 3, diepte 2 OP) Lol I'm not preggers and I'm only 20 but I must try this and see if people would reconsider parking so far away! Only to the consistent customers though. Passerbys are typically already slightly upset about making me reach out the window.
[cyjmnhq] (score 3, diepte 0) This is where you set your drinks down on the ledge and kindly let then know that they will have to get out of the car and get them
[cyjud5a] (score 3, diepte 0) I'm almost 6 feet tall, and have really long arms. I had someone earlier today who was so far away, that when I leaned out, both my feet were off the floor. 

Did they apologize or say anything about being so far away? NOPE. I have full empathy for all my short coworkers.
[cyjvboi] (score 3, diepte 1) this is such a sad desperate attempt at gaining a few up votes. 
like no need to be that rude, you don't have to agree with this person, but there's absolutely no reason to seek out drama by calling them out and tagging them.
[cyjdyfn] (score 2, diepte 1 OP) I have asked lol she doesn't care
[cyjm8cm] (score 2, diepte 0) I had a shift tell me it's a "security issue" to have DT halfway out the window just because the car is too far. The other shifts don't really think so. I just don't think I have to climb out the window just because someone thinks it's funny that a little 5'1" girl can't reach six feet for money or to hand them their drink.
[cyk377r] (score 2, diepte 1 OP) I've done this a few times! Some people prefer me to set their drinks down on the ledge (they feel important from this somehow? Lol) and others get pissed. I'll have to try this with this particular customer tomorrow and see how far it gets me. Heh. Far.
[cyjwlk3] (score 2, diepte 2) Oh no, I don't care about the upvotes. I do want to make that user feel unwelcome in a sub in which they clearly have no business. And I'm not afraid to call someone out by name just because a few people don't like my methods. Have yourself a lovely evening. :o)
[cykpnfk] (score 2, diepte 5) We're on the Internet, buddy. You're not going to accomplish anything either than making yourself look like an idiot.
[cyk33oe] (score 2, diepte 1 OP) Lmao you're my new best friend dude 😂😂
[cyk3jiq] (score 1, diepte 4 OP) I would tell them that if they are going to treat you like that, they should just keep their money and refrain from returning.
[cyk39b1] (score 1, diepte 1 OP) I'm going to bring this up with my SM. He's typically super understanding and up to date on the codes and actually gives a damn about us employees as opposed to strictly just customers. It would make sense since being halfway out of the window can either lead someone to face plant on the concrete or land roughly, yet safely, back on their feet lol
[cyk35ye] (score 1, diepte 1 OP) Hahaha my coworker, who is at the very least 6 feet tall, had to reach out to hand one of the customer's drinks because I gave up. It sucks! Thankfully it's considered cute by many but annoying by myself lol
Glad to know even someone who's almost 6 feet tall is able to empathize with my midget probs
[cyk36jf] (score 1, diepte 2) [^(**Mouseover** or **click** to view the metric conversion for this comment)](http://fiddle.jshell.net/ConvertsToMetric/xhk4y5h5/show/light/?6%20feet%20=%201.8%20m%0A "6 feet = 1.8 m
Post feedback in /r/ToMetric")
[cyk3lg8] (score 1, diepte 3 OP) No, I agree. Their history and attitude on this sub is just stupid. But it's the internet lol what can ya do?
[cyk47mj] (score 1, diepte 3) I don't see it as bullying, I seeing as being petty and childish. And starting more drama for no reason.
[cyk8x6c] (score 1, diepte 4) It's too bad you see it that way. I think it's more childish to ignore a problem or a person like that just because you're afraid of a little drama. It's not childish to call someone out when they're being shitty, but luckily for you in this case you won't have to. I'll deal with any hate I might get, but not speaking out against that hate monger in 100% the wrong thing to do.
[cyksbxg] (score 1, diepte 6) Then you think I'm an idiot. Moving on. I'm not...but that's fine.
[cyjusls] (score 1, diepte 0) yeah nope, when i worked at my drive thru store if i had to lean more than a little, i would just hold out their card/drink/whatever and let them find a way to get it.
[cyk21xc] (score 1, diepte 0) I have "dinosaur arm syndrome" (I feel my arms are really short lol) and this irks me to no end.
[cyk3be3] (score 1, diepte 1 OP) Finally someone who gets my pain and suffering hahaha
My store knows I'm the shortest barista at our location and yet I still get asked to reach for teas and whatnot. I can't even reach up to our frap base without having to stand on my tippy toes. And of course I spilled 4 pumps of it on my face just from trying today.
[cyle46t] (score 1, diepte 0) Use a la boulange hazing paddle to extend the drink? :) (ive never worked drive thru)
[cylr7sa] (score 1, diepte 1 OP) You're a genius. Thank you lol!
[cyjdb6o] (score 0, diepte 0) It's not necessarily rudeness. Some people are just bad drivers.
[cyjwp50] (score -1, diepte 2) My response to their hate doesn't contain 1/100 of the vitriol they've vomitted onto this sub. If calling them out by name makes them go away, I don't mind being seen as the bully.
[cyk8xn1] (score -1, diepte 2) Keep posting on this sub the way you have been, I'm sure we'll be in touch alllllll the time! :o)
[cyjul3m] (score -4, diepte 0) /u/Cantaria incoming any second now...you know what I'm talking about OP...

=== THREAD odzjz1 ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-07-05  SCORE: 74  REACTIES: 37
TITEL: It's been a wild ride Amazon but my feet are screaming and a new job awaits
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h43ivog] (score 33, diepte 1 OP) Yeah I heavily debated it but, but I had to put myself first 😂 me limping to my car (because of my feet being unbearable to walk on) and crying as soon as I sit down took its toll on me 😂
[h43ipj7] (score 19, diepte 0) Should have stuck around for the double OT. Double pay for Overtime is unheard of.
[h43jzg7] (score 15, diepte 3 OP) 😂😂 it felt like that tbh I started at amazon September 2020. I almost made it a year but when your time is up, your time is up! I now get to work from home and get $16.25 an hour during training and then I get paid per call quality $21-$31 an hour! Not to bad of a trade! Hope you get out soon!!!
[h43u74g] (score 13, diepte 2) Hope you don’t have to get rehired but just in case you do make sure you get Dr, Scholls shoe insoles from Walmart they cost like $12 for a pair and my feet can last 8,10 hours before I start feeling the burn 🔥. I do 12 hr shifts 3 times a week and I am doing ok thanks to those shoe insoles 😊
[h43qwa7] (score 10, diepte 4) Wow! It has to be a coincidence I read your post. I escaped the heck out of my previous at-home call center job! I said to myself that I was done... Five years of working face-to-face retail and bank customer service, and I felt they were a lifetime. I'm actually enjoying Amazon as a stower since the beginning of the pandemic, and that's an understatement to be fair.😬
[h45paqj] (score 6, diepte 2) Your health is sooo much more important than any job or OT pay. You made the right decision. Good luck at your new job!!
[h43twbi] (score 5, diepte 3) Yeah health is way more important.  Good luck in your new gig!!🎉
[h43joex] (score 4, diepte 2) Soooo how long was your sentence, how long were you at Amazon? Jk seriously tho enjoy your freedom
[h45os5g] (score 4, diepte 0) Congrats
[h4646o0] (score 4, diepte 1 OP) Man the biggest relief I've ever has was quitting amazon
[h43vhn1] (score 3, diepte 4) I’ve been at amazon since july 2020 and I know just about every process in CAP and I’m an AFM so yea my feet feel it sometimes
[h43jxin] (score 3, diepte 2) Completely understandable. I respect your choice. Best of luck :)
[h45peaz] (score 3, diepte 3 OP) Thank you so much!! 💓
[h44b058] (score 3, diepte 0) Congrats OP!
[h450tps] (score 3, diepte 1 OP) Thank you!
[h463luq] (score 3, diepte 0) Congrats op .Made the same decision and couldn’t be happier .
[h47iyfh] (score 2, diepte 4) Work smarter not harder this is the way.May i ask what you do? I dont see myself staying at amazon over a year
[h471bo2] (score 2, diepte 3) Literally! My benefits didn’t even kick in when I got injured, I was walking on a fractured foot unknowingly bc I was desperate to pay rent. It’s not worth it at all.
[h43l8jn] (score 2, diepte 2 OP) You are a trooper my friend 💙
[h43lev0] (score 2, diepte 1) Plus don't get get a bonus at the end of this month?  I know my FC is getting $1000 July 31st.
[h43tagt] (score 2, diepte 2 OP) Yeah it would've been nice but it ain't worth it 😂😂
[h466t0p] (score 2, diepte 0) Good luck! 🍀
[h46b0fu] (score 2, diepte 0) Great news!!!! All the best to you moving forward! 😊
[h46vesj] (score 2, diepte 0) I’m so happy for you! I injured my foot doing 10 hour night shifts there. I didn’t think I could find a better paying job at the time for the situation I was in. I now work from home making more, that’s so wild to think that was almost a year ago. Lmao I would literally massage my feet every break!
[h46y4ni] (score 2, diepte 1 OP) I started to bring k tape and the instant cold packs for my feet! So glad you got out!
[h47146h] (score 2, diepte 2) I was amazed how some people’s feet got used to it I worked as a palletizer in the docs. Lol I had cold packs in my lunchbox as well! It was theee worst, and I had a second job on top of that. This is one of the best decisions you’ll make to leave that hell hole.
[h4732th] (score 2, diepte 4) LOL NO SHOES could fix the pain. Im so sorry that happened to you. I got told the same thing too, some people also said give it a month. That was the worst two months on my body ever and I was only 19. I saw so many people have breakdowns in that place due to the physical pain, it was really crazy.
[h48rbbx] (score 1, diepte 5 OP) I work at Asurion. It's a technical support/sales. It's not for everyone but it's really well paying
[h600iya] (score 1, diepte 4) I'm one month away from getting my career choice benefit. But I'm mentally checking out with the lack of accommodation for school and general building BS I think I'm just gonna jump ship. Even as a Tier 3, I like my team and I like working outside the building, but it's still amazon, it's still BS.
[h43ki67] (score 1, diepte 1) What sucks is all the 10 hours vet has been taking this week lol I had to get the 5 hours shift. 12pm to 5pm. I’ll snag the 10 hour shift next week.
[h4535bl] (score 1, diepte 1) is it just double our hourly instead of regular time & a 1/2? or is it double our actual overtime pay?
[h45jje6] (score 1, diepte 2) For the month of July any overtime you do is Double your hourly wage as opposed to 1.5x.
[h45jubh] (score 1, diepte 3) just as i thought. thanks
[h45p7y0] (score 1, diepte 1) Nah my old job paid me like $62 an hour to work overtime (1.5x normal pay + $25 extra per hour) because we were so insanely busy and they can’t hire and train new people fast enough. I worked 65 hours a week for two months and then they gave me a written warning for something stupid so I quit. I hated the job anyway and the last year has been terrible but I was sticking it out cause I thought it was a good company or something stupid. Took my OT and bonus money and I’m chilling.
[h450t2q] (score 1, diepte 1 OP) Hahaha if I could I would!
[h47281d] (score 1, diepte 3 OP) I was told my feet would be fine after 2 weeks haha lies! Plus I got the highly recommended shoes from Zappos and nothing changed. If anything it hurt even more. Turns out I developed plantar fasciitis in both my feet!

=== THREAD qv0df8 ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-11-16  SCORE: 14  REACTIES: 37
TITEL: what shoes would you guys recommend? currently laying down & my feet are throbbing from my Nike roshes, debating on the adidas nmd r1 shoes but would like some more options
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hktozcp] (score 10, diepte 0) Ultraboost, well worth the extra $. Buy a pair on the adidas app on sale. I ordinarily don’t rock red shoes but found a pair on sale there for $100. The odd ball colors are on sale quite often.
[hktpsgw] (score 9, diepte 0) Dr Scholl’s Work Massaging Gel Insoles
[hktu92x] (score 6, diepte 2) Work as a picker at a nonAR facility. On 12 hour RT shifts I would walk 20-22 miles, my feet thanked me for getting the Ultraboosts.
[hktljli] (score 4, diepte 0) I recommend “ Get use to standing “ 

9 out of 10 doctors recommend 😩💧
[hkttzul] (score 4, diepte 2) Without a doubt yes
[hktsrwi] (score 3, diepte 0) Go to walmart and get dr scholls insoles for your shoes. The pain from standing all day goes away once you put them in your shoes.
[hku4qyy] (score 3, diepte 0) NMD' are good for casual wear. The cloud foams are the ones you want for work wear.
[hkuscj8] (score 3, diepte 0) My feet get destroyed as a picker with my high arches but the vans ultracush lite are doing me well with some insoles for my arches!
[hkvh7a9] (score 3, diepte 0) Nike ZoomX Invincible Run. If you like lots of cushion they make it feel like you’re walking on clouds.
[hkxsz85] (score 3, diepte 0) I would go with Merrels over any adidas. A lot of the Ultra boost aren’t made to be on your feet for so many hours. Yeah they’re comfy but not for work. Same with Roshes and even more so nmd. No good ankle support from those. I’m an adidas’s snob but Merrels take it for me. At work that is.
[hktlkzv] (score 2, diepte 0) Are you walking or standing mostly? I wear adidas multix.  They’ve been the most comfortable so far
[hktt75a] (score 2, diepte 1) I've always liked the look of the ultraboosts, are they really that comfortable?
[hkujgwa] (score 2, diepte 1) second that^^^ ultra boosts are the ONLY thing that can withstand 15+ miles of walking daily and my feet don’t completely feel like they’re gonna fall off, only gripe is if you’re working on dock or anything like that they will get torn up easier if you’re constantly engaging/disengaging go cart brakes and such.
[hktp2kg] (score 2, diepte 0) When I started at amazon over a year ago I looked in this subreddit for shoe suggestions and have been buying adidas Ultraboost since. I currently wear the Ultraboost 20's but see lots of people at my FC with NMD R1. People have their own personal preference but that's what works for me. I recently found a pair for like 50 bucks off on ebay from the adidas store, you can sometimes find good deals if you look around.
[hkttsqh] (score 2, diepte 0) Ultraboost and don’t wear same shoes everyday
[hktwzay] (score 2, diepte 0) Adidas with a Dr scholl insert and two socks and a heel that pain gel in between the socks to hold in place
[hkuggr9] (score 2, diepte 1) holy shizzz…either you’re a genius, or you have really shitty feet… ;-)
[hku03mg] (score 2, diepte 0) fresh foam 1080 new balance or fresh foam more
[hkugiwn] (score 2, diepte 0) Air 270 everyday. They take a few days to break in but my feet never hurt and I have had surgeries on both feet. I walk up to 8 miles a day at work.
[hkugjqq] (score 2, diepte 1) 8 miles is 6849.71 Obamas. You're welcome.
[hkujz7u] (score 2, diepte 0) I recommend On Clouds! They’re the best! Got a pair when I first started way over a year ago. Mine was about $130.00 including tax. Not the cheapest, but they are worth it.
[hkuk4bu] (score 2, diepte 0) Oh yeah, also Hey Dude shoes are really comfy! I see people wearing them at work all the time now. Everyone always says they’re extremely comfy. Cheapest pair is about $50!
[hkukc7o] (score 2, diepte 0) We are a delivery station, and steel toe is a requirement. I’m jealous of you guys.
[hkv8lf9] (score 2, diepte 0) get some good insoles, they're just as important
[hkwd3o9] (score 2, diepte 0) Adidas ULTRABOOST for sure!
[hkwhr91] (score 2, diepte 0) Nike AirMax 95s.
[hkwi6a5] (score 2, diepte 0) Crocs Literide Pacer. Very comfortable and lightweight, and great ventilation to keep your feet cool!
[hky31ea] (score 2, diepte 0) Adidas Ultraboost with Dr Scholls inserts from Walmart works wonders. It'll set you back bout $240 but well worth it. 

I also invested in a nice foot spa and some Epsom salt lol. 
It's part of my daily routine now. 
I sleep like a baby after using it 😆
[hkyg3w1] (score 2, diepte 0) The only shoes that didn’t leave my swollen were yeezys.  Felt like a douche wearing $600 shoes there and they got so much attention but my feet didn’t hurt.
[hkywfih] (score 2, diepte 0) Get basketball shoes
[hkzk3qz] (score 2, diepte 0) I like my sketchers for stowing days, and for amnesty I sear the composite toe boots I got from Zappos. Good support for all the walking. But whatever shoes you're wearing, good insoles and compression socks will help a lot as well.
[hkur2vc] (score 1, diepte 1) Ultra boost are amazing, I'm on week 2 with ultra boost and don't feel feet pain at the end of my 10 HR shift
[hkx8x9t] (score 1, diepte 1) Which ultra boost? I’m seeing DNA ones and numbered ones
[hkzwfy4] (score 1, diepte 1) I second this. The ultra boost 4.0 ones are more comfy on the bottom of your soles and around the foot. The newer ones have a knit which isn’t much padding around the foot as the 4.0
[hkugcj5] (score 1, diepte 1) wow, i’ve always thought it is important to switch jobs/tasks every day (like i looove stowing when it’s not every day…), and the same principle applies to exercising (“muscle confusion”…), but i’ve never thought about switching it up for my feet… although i do this anyway, just never considered that different shoes might give parts of my feet a break
[hktua20] (score 1, diepte 0) I rotate between 3 different colored pairs of adidas Nite Joggers with Boost mid soles just like the ultra boosts but with a more retro look I prefer
[hkugkmm] (score 1, diepte 2) 8 miles is 12.87 km
[hkwqre3] (score 1, diepte 0) Brookers. They’re kinda of pricy but they are so comfortable. Super worth it.

