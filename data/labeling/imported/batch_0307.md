# Label-batch batch_0307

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
Schrijf het resultaat naar `batch_0307.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: ddv1qz, 1qs2mq3, bvbn5a, o9go5x).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD ddv1qz ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2019-10-05  SCORE: 19  REACTIES: 40
TITEL: Tips for foot pain and exhaustion for 5 days straight?
POST (source_id=post):
Last year we did 3 days at Disneyland and my feet and legs felt so beat up and raw. It was rough. Well next week we are planning on doing 4 parks in 5 days straight at Disney world. Any tips to keep the pain down and not be too beat up/exhausted? 

Also my husband doesn’t want me to bring a purse so we don’t have to wait in the bag line at security (I normally don’t ever wear purses ever anyway). But, I wonder if it would be beneficial to bring one to put stuff in it that may help me out through the day? Or too much of a hassle?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f2nmkac] (score 36, diepte 0) The bag check line is a tiny inconvenience for the benefit of being able to carry things you need. Things that will make your day much less miserable. And we all know women's pants don't have real pockets.
[f2nn2op] (score 23, diepte 0) Bring at least 2 pairs of comfy shoes and switch them out every day. That should help with the foot pain!
[f2nu5fe] (score 20, diepte 2) A water bottle, camera, battery to recharge cell phone. A raincoat. Some people even mention packing flip flops to wear in water rides.

Unused to take an Under Armor 20L cinch bag, but after my last trip to Disney my shoulders hurt as the cords bit into my shoulder.

I would recommend a 20L or less pack.
[f2noymx] (score 15, diepte 0) The best piece of advice I can give about your feet is to make sure that you have a good pair of shoes and socks.  Running shoes make a huge difference in how your feet, legs, knees, and back feel at the end of the day.  I recommend going to a local running shop or sporting goods store and have a fitting for shoes.  Brooks Ghost running shoes are my absolutely favorite, the toe is slightly upturned so it's much easier to walk and the cushioning is perfect.  Running socks also really help with blisters and helping your feet feel their best.  A good pair should be about $10-$15 and should have both a specific left and right sock.  My favorite brands are Lululemon and Balega.  

Each night, soak your feet in a very hot bath with epsom salt.  It really helps reduce soreness

The bag line really doesn't take that much less time than the other line.  Since everyone in the non-bag line has to go through the metal detector, it takes maybe a minute longer to go just through the bag line.
[f2q227r] (score 9, diepte 0) I think you're asking this question a little too late. If walking a lot for four days hurts your feet that much, then you need to build stamina and basically train for your trip. I don't think you can do that with a week to go!

I do recommend having a couple pairs of good walking shoes. Two different pairs will hit your feet differently, so if you alternate shoes each day, it might help some of the pain.
[f2nuz02] (score 7, diepte 2) For me as a local, portable handheld fans!
[f2ntvr7] (score 6, diepte 0) Tell your husband that he should wear cargo shorts or a jacket with multiple pockets and you should put everything in those pockets along with a drawstring style bag... that you fold up and put in your pockets. After your non-bag-check, dump the things you need into that. Best of both worlds.
[f2ohjlm] (score 5, diepte 0) Go2 compression socks. Best compression socks and absolute life savers. Also have compression sleeves for post-walking relief. 

Buy and enjoy. I never looked back.
[f2o07lw] (score 4, diepte 2) Here's what we do. 

I have in my pockets:

* small extra battery for phone
* little zipper pouch with various meds, nail clippers, a couple bandaids
* sunglasses
* mini wallet with ID, credit card, AP
* phone

My husband has in his pockets:

* empty folded drawstring bag in case we do want a bag for later
* his med solution (pouch or holder like I linked above)
* a couple ponchos
* waterproof mini wallet
* phone

...probably a couple other things I'm forgetting, even.

He also clips a [water bottle holder](https://www.amazon.com/OUTFANDIA-Silicone-Water-Bottle-Holder/dp/B075GDC7Q9) on his belt so it's easier to carry a Dasani bottle around and refill it.

You don't need a bag. 🤷🏻‍♂️
[f2rb0ri] (score 4, diepte 0) I have plantar fasciitis, which makes the bottoms of my feet hurt more and more the longer I stand on them. Last trip, I got a really nice insole at the doctors, it has a small rubber bump right in the middle that presses against my arch, and is *slightly* uncomfortable, but removes the *major* pain entirely, so it's worth it. If the standard suggestions don't work, you might want to get a foot doctor to look things over.
[f2nneip] (score 3, diepte 1 OP) What kind of things would you put in a bag for Disney? I’m so not used to carrying purses so idk what would be good to bring.
[f2o7j2t] (score 3, diepte 0) If you don't normally carry a purse, I don't really see a reason to start at Disney. I personally carry the entire first aid station in my bag but that's just me, if you've never had the need in your every day life then I don't see why you would at Disney (especially if you're not with kids).

Elevate your feet when you can. At quick service restaurants I'll pull up another chair to prop my feet up on. At the hotel when we are winding down I put a pillow or two under my feet. It really helps get the blood rushing back the other direction. (The walking isn't so bad, it's the standing that hurts.)

And I definitely agree with the people who say bring multiple shoes and rotate them. I tend to wear sandals like chacos during the day and switch to comfy tennis shoes at night for the shows/fireworks. Changing shoes will help prevent rubbing in the same spots.
[f2ok9uk] (score 3, diepte 0) Teva Hurricanes.  Not a blister in site, they dry quickly, and your feet stay nice and cool.
[f2qhhal] (score 3, diepte 0) Start walking now if you don’t already, get your body somewhat used to it. Sit down in parks when you have the opportunity
[f2rnmgw] (score 3, diepte 0) I’m going to recommend moleskin too. I usually go just normal shoes and socks day 1, then starting day 2 I put a little moleskin on sore spots/areas that feel like my shoes rubbed on my feet. Also if you have a couple sets of walking shoes that would probably be a good idea too. I always bring two pair of shoes and switch which ones I wear each day since different shoes rub your feet in different ways, that also helps reduce chances of getting blisters etc...
[f2o4tv2] (score 2, diepte 3) I can't agree enough. Not a local and I was afraid of looking like such a tourist with my little fan, but it was so worth it. My face gets so red when I'm warm and it was so nice to just have that little breeze.
[f2ph3lx] (score 2, diepte 2) I had a cross body bag and it was needed.

-Phone
-Wireless phone charger
-Sunglasses
-Sunscreen
-Tissues
-Waterbottes
-Bandaids
-Poncho
-Maps

Had to use every item. The sunscreen had to be a large bottle for my very fair skinned sister.
[f2okvbi] (score 2, diepte 1) I also wear 2 pair socks for Disney. Your feet will thank you.
[f2qzvc2] (score 1, diepte 2) I have a small packing cube (like a really small one) that I keep airline sized medical supplies: Kleenex, ibuprofen, Gold Bond, hand sanitizer, Clorox wipes, sunscreen, small Band-Aid kit, and feminine products. It seems like a lot but it has come in handy so many times.
[f2vwuwm] (score 1, diepte 2) 2 pair at the same time, or switch pairs midday?
[f2xkw6t] (score 1, diepte 3) 2 pair at the same time. Bring lots of pairs o' socks with you. Newer socks also have less wear on them too.
[f2nyqua] (score 1, diepte 0) Pack stuff that will help in your pockets. We pack ibuprofen and moleskin in pocket packers like these: https://www.amazon.com/gp/product/B07G1HG9R8/ - we also wear good shoes, but next week's probably a bit late to try to grab the ones I prefer (Teva Hurricane XLT Infinity, I think they're only online).

We even just bring pills in the little travel packs like you can get a convenience stores, in a wee cloth zipper bag that fits in pockets. I wear men's shorts or dresses with deep pockets, my husband wears men's shorts, we all get real pockets, we don't do bag lines AND we are able to bring everything we need.
[f2o887c] (score 1, diepte 0) We've used mole skin to help with sore feet. You just put the mole skin on any pressure points you have on your feet, like on the bottom of my big toes for me, and it cushions those areas. Can't recommend it enough!
[f2onit0] (score 1, diepte 0) Multiple shoes to swap each day. Moleskin only potential blister spots. I have crooked toes so I bought silicone sleeve thingies that trim to fit and kept them from blistering that way. 

Standing and being on your feet that long is going to hurt. Rest. Take off your shoes and let your feet breathe in the middle of the day if you can. I’ve or heard your feet at the end of the day. Whichever feels best. Stay hydrated. Liberal use of Advil. 

Generally I just try to ignore them as long as there’s no rub/blister spots. 

Have fun on your trip!!!
[f2oqqgm] (score 1, diepte 0) Soak your feet in a warm bath each night (or if you are staying nearby and can dip out to the hotel in the middle of the day). My sister and I did this on our last trip and it was such a lifesaver.
[f2ovey6] (score 1, diepte 0) Wear good, broken in and supportive shoes! And bring a golf ball to roll your foot over as a deep tissue massage when you get back to the hotel at night- it will feel sooo good after being on your feet all day!
[f2pm3kz] (score 1, diepte 0) It is hard to do now because the pool hours have changed but I found that just hanging in the pool for like half an hour before i went to the parks helped.
[f2q98r5] (score 1, diepte 0) We normally do split days and go back to the off site villa between, and I found that a quick soak in the bath with mentholated bath salts helped, as well as the other tips on here.  Usually either Doctor Teal's or Village Naturals.

My park bag normally has my purse (wallet), camera, battery packs, sunscreen, lip balm, couple of spare granola bars, and a couple of ziploc bags to seal things in for rain or water rides.  Out of that,t he hardest thing to take without a bag would be the sunscreen, as I prefer the spray on ones, so no travel sizes!
[f2qdyza] (score 1, diepte 0) Get hiking sandals over trainers if you’re prone to blisters. Past two trips I’ve had bad blisters despite wearing running socks etc etc but this time I went with hiking sandals and not a single one.
[f2qhjpt] (score 1, diepte 0) My trick is to go to the park at rope drop, ride rides until around 1130-1230 when the parks really start to fill up. Then go back To the hotel, put your feet up the wall and rest.  Around 5 go back to the park.  Makes the trip feel longer and my legs do better.
[f2r2unz] (score 1, diepte 0) Considering your legs were bothering you too, it might be more of a conditioning thing, but good shoes help your entire body. Make sure you have good shoes that fit right. You can use a ziploc bag and put ice in them and use those at the end of the night. Stretch your feet/toes and ankles. Make sure you have good socks, and put bandaids or moleskin on before you start to really develop a blister.


I disagree that it’s too late to prepare your body for this movement. Start walking every day leading up to your trip. It may not completely prepare you, but it will give your body a little more resilience for the trip.


I’m fan of fanny packs. I don’t like to carry much with me, but I need sunglasses, phone, and maybe a snack and sunscreen. If you get there 5 minutes earlier, the bag check shouldn’t be too big of a deal. Even if you don’t, it’s never taken that long for me.
[f2sa6ll] (score 1, diepte 0) You need to train. Being a frequent solo traveler to WDW usually walking up to 40k steps per day while I’m there I recommend walking 4 miles 3 days a week for at least 6 weeks before your trip. It’s fine to ramp up to the 4 miles and to taper off when you get closer to the trip. Additionally you need to walk the 4 miles all at once. If you say split it up into smaller 1 mile or shorter walks over the day you won’t build up the muscles in your back and will suffer there. 

Other benefits of this scheme is weigh loss, improved blood pressure and heart rate, and just being in better shape. But the best part of it is being able to enjoy the parks without pain. 

Also, watch out for fire ants. Had a few bites after sitting out at Trader Sam’s Grog Grotto. This resulted in some painful blisters that made walking pretty uncomfortable.
[f2tnfte] (score 1, diepte 0) Really good, comfy shoes,  drink a lot of water, take breaks. Maybe stretches in the morning? 

Light bag, you only need a phone, sun screen, some cash and a reusable bottle, maybe tissues and a camera 

It's a good idea to prepare yourself some time before the vacation, go to the gym, get fit, prepare your body for all the walking. I used to get backache on disney holidays but I did pilates before the last one to make sure was walking right, it worked, no backache 😊
[f2u4r3o] (score 1, diepte 0) I have a neuroma in my foot so too much walking can hurt in general. When I went to Disneyland I had Nikes on but at the end of the day, I was in such pain. For my trip to Disney World this year, I got some acupuncture on my foot specifically for the neuroma (so I’m not sure if acupuncture can help prevent general foot pain. Probably not.) and I also got a wide pair of Hoka One One “Clifton” shoes. I don’t generally wear wide shoes but those are better for neuromas and I figured would be ideal for the amount of walking. They are on the more expensive side for me (~150 I think) but I made it through the trip so it was so worth it!!! We split up the day so we went back to the room mid day to rest and then went to another park at night. I feel like that way key as well since my feet were getting slightly achy but the break gave them some time to recover. 

I only brought a Fanny pack this year (wearing backpacks/purses too long can hurt my back and shoulders.) it was awesome. I highly suggest it. No pain! The bag check lines weren’t long at all but I also went in September so it’s not a busy season. I had my sunglasses, ID/Debit/other cards, a granola bar and various pills like Tylenol, the pepto bismol tabs and what not. I will definitely be doing the same next time I go!
[f2v4eyu] (score 1, diepte 0) Insoles! I have plantar fasciitis and can go for days in WDW without foot pain with the right insoles. I like Heal That Pain gel heel seats, but see what works for you. I bring along a pair of vionic flip flops too and will sometimes switch out my shoes mid day if my feet are getting hot. Pack a spiky ball or other foot massager to roll your feet on when you get home at night.
[f2yrx0f] (score 1, diepte 0) Bengay
[f2o3j48] (score -1, diepte 0) A wheelchair or electric scooter, seriously though there is a lot of places to just take a break in the parks I would advise stopping when you start feeling tired and just take a break.

=== THREAD 1qs2mq3 ===
SUBREDDIT: r/diabetes_t2
DATUM: 2026-01-31  SCORE: 18  REACTIES: 40
TITEL: Shoes
POST (source_id=post):
Anyone here have wide feet? I am looking for walking/tennis shoes. Any suggestions?

Please do not suggest running shoes, they hurt my back.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o2sdgoj] (score 21, diepte 0) Skechers extra wide. They’re the only shoes I buy now. Super comfortable.
[o2sp728] (score 14, diepte 0) New Balance fits my wide feet. They have walking shoes in addition to the ubiquitous running shoes.
[o2sek0a] (score 7, diepte 0) Keen are my go to. They are known for their larger toe box.
[o2tfeua] (score 7, diepte 0) I retired from the medical field and I swore by Skechers. They were the only wide shoes that didn’t hurt my feet after being on hard surfaces all day long.
[o2t441w] (score 6, diepte 0) Saucony. Honestly feel and walking styles vary so much between every person you need to go try things and decide for yourself. You’ll do way better to go to a dedicated old school type of store. Huge bonus points to you if it specializes in running or comfort in mind. I’d been getting my hiking style shoes from a fancy mall store. Years later I felt like walking itself was getting just plain painful. Id heard nothing but good things about a local running store. They found me a bunch of heavenly feeling options. I feel SOOOO much better walking. For that I don’t mind paying a few extra dollars AND I’ll happily return soon for a second pair!  My point: go to a store that will offer some of the best AND will help match you with what’s best for you.
[o2tj4tx] (score 6, diepte 0) I have wide feet too! My go to's are Birkenstocks for sandals as well as some of their everyday shoes, Keens for a work boot or hiking, and Hoka's for working out/walking/about town.
[o2u2nx7] (score 5, diepte 1) Most of my casual shoes are Skechers for this reason, sneakers, flip flops and sandals. I'm not thrilled with their designs this year though.
[o2snr2h] (score 5, diepte 0) Merrells come in wide.  You can fit a different insole for more comfort or support.
[o2thslb] (score 5, diepte 1) Saucony has a wide toe box. They are extremely comfortable for my wide feet.
[o2t4nk4] (score 5, diepte 0) I like Hoka. I also have wide feet. 

Also Birkenstocks for around the house.
[o2to23e] (score 5, diepte 0) Hoka. Bondi 8 or 9. I can walk/stand all day with 0 issues or pain.
[o2tgb9q] (score 4, diepte 0) Wide with low arches here. Brooks are my absolute favorite, all day comfort and support. Hoka also fit me well.
[o2sitd7] (score 3, diepte 0) Sketchers and new balance both make great wide shoes. I have size 13 EEEE FEET and they are the only brands I wear for non dress shoes.
[o2tjdmm] (score 3, diepte 2) Roomy indeed!  My big toes are the size of a potatoes & feet wide like tenderloins!
[o2tjze8] (score 3, diepte 3) Haha, me too!!!  I will probably never buy another brand and I’ve tried many.
[o2trwse] (score 3, diepte 0) Topos and Altras! They also have zero-drop options, which have been life-changing.
[o2sd7tu] (score 2, diepte 0) Kiziks.
[o2svxay] (score 2, diepte 0) TOPOS
[o2vzlbr] (score 2, diepte 1) THISSS. It feels like I’m walking on a cloud. They also sell hokas at Ross if you want to get a cheap pair to “try” out.
[o2tgllm] (score 2, diepte 0) The best thing for my back/hip is walking shoes from REI.  My current ones are Oboz.   

New balance for more sporty style.  

Also, I have a back brace/strap from copper fit that I got on Amazon.  Helps on really long days.
[o2uhj7v] (score 2, diepte 1) I think Altras have the widest toe box ever. Comfy for us wide-footers!
[o32pox8] (score 2, diepte 2) such a wide toebox

their shoe finder describes the activity and feel of shoes to help you identify what features you prefer and walking is one of the activites listed [https://www.altrarunning.com/en-us/shoe-finder.html](https://www.altrarunning.com/en-us/shoe-finder.html)
[o2um8uk] (score 2, diepte 0) My husband has wide feet, he wears Merrell Wide, highly recommend.
[o2w24e7] (score 2, diepte 0) Depends entirely on the arch support you need, I had been wearing the wrong type for years, and the shoe shop machines and scanners diagnosed the wrong arch support. Got to the point some new shoes made it so bad I could barely walk. Went to a podiatrist and she immediately diagnosed the problem.  

I highly recommend Brooks Ghost Max shoes, or whichever model by Brooks is similar and suits your arch support needs.
[o2ti8y7] (score 1, diepte 0) I like Skechers GoWalk.
[o2tiuo6] (score 1, diepte 0) How much are you willing to pay? I taught school for years. MBT, Orthofeet, and Van's were my go to shoes for years. Now I tutor and wear Betsey Johnson's sparkly tennis shoes, Clark's are really amazing, and Taos is great. I will say, I also fight plantar fasciitis.
[o2tka72] (score 1, diepte 0) Naot and Alegria
[o2u4nlg] (score 1, diepte 0) I wear the Brooks Addiction Walker 2’s. They come in 2E and 4E. They have a new Ghost Max L too but only in 2E.
[o2u5fju] (score 1, diepte 0) SAS for footwear you can wear to work
[o2ua4u4] (score 1, diepte 0) Ryka.
[o2ufabh] (score 1, diepte 0) New Balance or Brooks make the best wide comfortable sneakers
[o2ukwbu] (score 1, diepte 0) I've had really good luck with Propét. I have foot swelling due to congestive heart failure and these are the only ones that ever fit. They have a variety of styles besides athletic which is helpful.
[o2uo4zu] (score 1, diepte 0) Brooks, I especially love their Ariel GTS but also like Glycerin GTS and Adrenaline GTS too
[o2x3mhr] (score 1, diepte 1) I second ghost max or altra wide torin
[o2wa20j] (score 1, diepte 0) I've been a fan of Clark's for a while now
[o2y089q] (score 1, diepte 0) +1 for sketchers
[o303rcp] (score 1, diepte 0) Brooks walking shoes
[o30pewg] (score 1, diepte 0) Try Hobibear.
[o34dpvy] (score 1, diepte 0) New Balance 1540s? lol flat feet too. New Balance is a good brand tho. They have walking shoes too.
[o2sfo8f] (score -1, diepte 0) Nike Air Monarch. 13 wide or 4EEE. I can't find them new online but nicely used on eBay. Haven't bought a new pair in years.
[o2sqqfz] (score -1, diepte 0) Hoka.

=== THREAD bvbn5a ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-05-31  SCORE: 89  REACTIES: 39
TITEL: Took these Xeroes out for their inaugural jog around the neighborhood. Even got foot shamed by an old lady who told me I was going to ruin my feet. Success all around!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[epnnglv] (score 23, diepte 0) You will ruin your feet ... for *shoes*! :)
[epof4nm] (score 13, diepte 1) I used to work in a gym and you would not believe the comments I have had over my Vibrams. People just really hate them for no logical reason.
[epogbxb] (score 10, diepte 2) /sandalized/
[epp5h5h] (score 10, diepte 2) I suspect the reason people are into shoes in the south is because of the hookworm epidemic that plagued the south for 3 centuries. Overcoming it was a big thing that involved a lot of education and resources to overcome. And going barefoot was the main way you got it. https://www.pbs.org/wgbh/nova/article/how-a-worm-gave-the-south-a-bad-name/
[epnst7h] (score 9, diepte 0) If you live your life barefoot, there is no reason to run with 10mm of drop.
[epo0ngj] (score 9, diepte 0) I had no idea there were people who thought this kind of thing could run your feet. Any idea how they think that works?
[epo909w] (score 8, diepte 1 OP) I just chalked it up to being old and rural and too many nike commercials growing up. Or she thinks we're born with tennis shoes on, and I had mine surgically removed? People are really into having shoes on in the south. I've scandalized a few down here bringing my not-walking-yet kids into a store with no shoes on. It's odd to me, but I'm probably odd to them.
[epogqpf] (score 7, diepte 2) I have people comment on mine all the time because they look funny. Maybe it's the same reason people don't like Crocs?
[epo7tjo] (score 5, diepte 1) I also got shamed when I began walks with my toddler sin zapatos.     Es más común.
[eponp4q] (score 5, diepte 1) I have a pair of xero z treks, I wear toe spacers with them. Those sandals are great, I put a metal roof on my house wearing them, built a 480 square foot deck, and trail run in them.
[eppchvj] (score 4, diepte 2) I've been running around in Vibrams for a while... If you dye your hair some crazy colour you'll get attention, but it's really something else with the toe shoes.  The reactions point to almost some level of personal offence, like you're wearing a shirt that makes light of their religion or something.

I've got some Xeros for day to day use, and had hoped they'd be lower key because they're just "sandals", but something about foot skin attracts a ton of attention.  I almost got hit by a bike because some young lady was making a shocked face and staring at my toes...

Oddly, the few times I've run around unshod the opposite happens: people work *hard* to act like you're not even there.  I assume it's because they assume you're likely crazy or a junkie.  Maybe, but either way I have panther feet and no back pain; deal with it :D
[epp1i8w] (score 4, diepte 0) I have a pair and would love to run in them, but can't seem to get them adjusted right so that my feet don't slide around. :(
[epox9tg] (score 3, diepte 2) I got laughed at by an entire orienteering club for running barefoot. It sucks honestly but its just something to get used to i guess. they are seriously missing out on the joy of running barefoot. I think i will order a pair of sandals though and try it out.
[epth371] (score 3, diepte 3) My dog has taken personal offense to my toe shoes. He ate every pair I ever owned and yet he ignores all other shoes 🙄

He once got out from his cage, walked up two flights of steps, busted into the computer room, walked around the treadmill and desk, found a toe shoe underneath the desk and chewed off One. Toe.
[epons7p] (score 3, diepte 1 OP) I love them.  They feel like they loosen up a little when I get going in them, but they don't slide around. I've had the front of my left shoe catch and fold under twice now, but I adjusted the straps and so far so good. They're so comfy I forget to take them off in the house.
[epp5ilk] (score 3, diepte 1) That's why I like the Xero shoe sandal models that have the strap across the top as opposed to in between the toes.
[eppwfpd] (score 2, diepte 2) I figure the shoe-shaming comes from people who realize that they should be more active themselves, and if you can do it in almost no shoes then what does it say about them? They deflect by saying that you will ruin your feet.
[epobowt] (score 2, diepte 0) Leme know if you find any sandals that allow for toe splay.
[eppqp8z] (score 1, diepte 2) That's not true.  When you run barefoot you run with different body mechanics than you do when you run with traditional shoes.

If you ran with the same mechanics as traditional shoes while wearing vibrams or any minimalist shoe you're going to seriously fuck up your feet. 

It's perfectly logical, just an unaccounted variable. People don't know what they don't know.
[eporoig] (score 1, diepte 2) Okay cool. If you want my review I have Merrell vapor glove, lems Boulder boots leather, altra escalantes, some of the $40 Amazon china minimalist shoes. Got a couple more Altras coming in the mail from the memorial day sale. Some are new I haven't used that much though.
[epon0th] (score 1, diepte 0) I have been eyeing these!! I was choosing between these and some Shamma sandals, I’m not that pleased with the Shamma ones I ended up getting. I take it you’re happy with these? :)
[eptr6vf] (score 1, diepte 2) Thanks for the mini review; the folding over thing was what I was worried about. Glad to hear some adjusting helped :)
[epztpe5] (score 1, diepte 1) What about the shammas were you not happy with? I have xeros and I'm debating getting shammas...I feel like the string between my toes rubs too much
[eq00pvd] (score 1, diepte 2) My feelings on it are very subjective. I like being in flip flops for most of the year, so toe posts don’t bother me (I’ve got a callus there). The Shamma sandals don’t bother my toes. I kinda wish the straps were skinnier, I feel it’s a bit too much material and the straps don’t dry very fast. I wanted these to be a pair I could take hiking and get them wet. I’ve been adjusting it a lot and got one foot to be comfortable, but can’t get the strap by the ankle to lay comfortably flat against me. 

Many reviews of it mention it came with a bad smell, and that was true for me, I could smell while standing. But that went away after airing them out for a couple days.  It would never flip when I ran or walked. 

You might like them, I don’t know. I didn’t like them enough to take them on a recent hiking trip, since I didn’t like how they felt with normal walking. 

Is your only issue with the xeros that te toe post bothers you?
[eq02d2n] (score 1, diepte 3) Yep, just the toes. Even if I don't stick to them for running they're great flip flop alternatives for me
[eposi4u] (score 1, diepte 0) I haven't tried altras, I love my lems nine 2 fives and Boulder boots, also check out another company called astral, I have a pair of loyaks that are very comfortable.
[epov2ou] (score 1, diepte 1) I was eyeing those loyals, only $65. But I went with the green vivobarefoot ultra blooms. I needed to return wnd go down a half size I think tho.

The boulder boots were on sale for $105. I just went for it and they fit perfect 👌 I think... Gotta Wear em in. They're so nice I like don't want to put work into them tough...

As for altra. I can say the escalantes are great as long as you're not moving side to side. Wait until the off season and try to grab them for $60-70 instead of the $120 price tag or new models.
[epp5o0l] (score 1, diepte 2) They aren't but they are flat. Before I lived in Colorado I never needed a minimalist/flat shoe or sandal thicker than 6mm-10mm. When I lived in CO though it became a necessity for all the mountain trails with scree fields. Now that I don't live in the mountains anymore I once again am back to no thicker than 6mm-10mm.
[epqr6wx] (score 1, diepte 4) Yeah also gravel roads with big pieces of gravel also suck
[epqlbhu] (score 1, diepte 2) >escalantes

I tried the escalantes on at the store and they felt like walking on marshmellows.
[eprdfbb] (score 1, diepte 2) I have a pair of Z-Trails and did not like the strap system. I felt over the top is too restrictive for toe splay no matter how loose the straps up front. Too tight causes other issues for me.  It may work well for certain foot types, but not mine. So I went with thong style. I quickly got use to it and it never bothers me.
[eprrn4s] (score 1, diepte 3) Yeah for my running versions I just size down so my toes hang of the edge a little and that way the strap is further back.
[eppdbx8] (score 1, diepte 1) I think all minimalist shoes, by virtue of asking few parts to do several jobs, have a little learning curve to dial in the adjustments.

I've got some ZTreks, and initially had a bunch of small issues (sliding, twisting, burning, etc).   Naturally some of this is learning how to make the straps do what you want... But there's also working the other way: letting the motion inform how you're moving.  


If you start with the premise that the sandal bottom is there only as a protective sandwich between your foot and the ground, and the straps jobs are just to hold it in place during vertical lift, everything else may just be about how you're hitting the ground.  Any horizontal force (front, back, or side), indicates some degree of breaking, over striding, pawing, or sliding being driven through the point of contact.  That is inefficient from a mechanical perspective, leading to slower and harder running.  If I imagine doing those things with my delicate foot skin while being chased by a jaguar, it also seems pretty dangerous and risky. 

By listening to my feet, adapting my gait, I learned that most of my niggling issues were actually subtle form problems.  Now I can run, sprint, and hop with pleasure even with the sandals loose, wet, or poorly adjusted.  It's kinda humbling, and we're generally not used to considering that maybe the footwear is right and we're wrong... But shoes let us sloppily throw forces all over the place, a flat slab of rubber isn't gonna lie to you :)
[eppc1td] (score 1, diepte 0) That granny was hardcore. She should give nubs some slack, after all you'll need time to adapt from sandals to full barefoot. ;p
[eppkr9p] (score 1, diepte 0) It's a really solid sandal for road and pavement, but clearly too thin for trail. I wore mine for a 100k road race and was quite content, but I do find them a tad narrow.
[eprcfg6] (score 1, diepte 1) I have the Xero Genesis which is has a thin sole, but no EVA cushioning. I hike and I find them perfect on the trail verses the Luna Pacers I was wearing previously. I wanted more ground feel and was also amazed with the monkey like grip up and down slopes.
[epqibvc] (score 1, diepte 0) Your poor little toes are still hanging off the edge though :(
[epovhx8] (score 0, diepte 1) Oh, Altras have padding tho. They're not barefoot.
[epq3qpa] (score -1, diepte 3) Oh right, some even got those removable rock plates. The lone peaks.

Tbh I'm not convinced that running barefoot in asphalt is even all that good. Like maybe simple jogging, but definitely not jumping and sprinting. It's not like humans evolved with asphalt and concrete.

=== THREAD o9go5x ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-06-28  SCORE: 33  REACTIES: 39
TITEL: New to minimalist running and front foot landing, pain in this area when putting pressure to the ground after running 1k's, any tips or just run more?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h3b0ynp] (score 37, diepte 0) Tip 1: Take it easy. Your body needs to get used to it. 

Tip 2: Record yourself running and see how your form is. When I started out, I greatly exaggerated my forefoot strike which caused unnecessary strain on my muscles.

I recently started reading "The lost art of running" where the author talks about a "tripod landing". Basically landing with the whole foot instead of just the front of the foot. Still experimenting with this for myself, I'm carefully positive about it. In the book he states that it's easier for newcomers as it puts less strain on muscles and ligaments and such.
[h3b2m0w] (score 22, diepte 0) The most helpful advice someone gave me when I first started running barefoot was to slow down.  It wasn't easy but it was most helpful in understanding and learning how to properly run pain free. 

I run on average a whole 2 mins per mile slower now but I am in better shape than I had been running in big clunky shoes the past 15 yrs.
[h3b982q] (score 12, diepte 0) [This is absolutely *not* "front foot landing" running](https://www.reddit.com/r/BarefootRunning/comments/879erb/stop_worrying_about_the_heelstrike/). It's not about micro-managing or forcing your feet at all. If you do that you'll be working with the symptoms and effects while ignoring the root causes. That can lead to all sorts of pain and injury and not improve your running at all.

In addition to not micro-managing your feet the best way to learn is to regularly take the shoes off and get those bare feet [on hard ground](https://www.reddit.com/r/BarefootRunning/comments/lwvkoi/run_unshod_on_concrete/). That rough gravel looks ideal for a crash-course, in fact. It's not all-or-nothing. Keep the minimalist shoes and use them, too. But you simply [can't learn as well with 100% shoes as you can unshod](https://www.reddit.com/r/BarefootRunning/comments/cw6fhd/what_shoes_are_best_to_start_transitioning_none/).
[h3b1ub0] (score 10, diepte 0) Shin splints
[h3b7wm1] (score 7, diepte 0) Yes, stop landing on your front foot. For real, that's just wrong. Focus on landing _below your center of mass_ and your won't overuse your calfs and achilles tendons.
[h3b9czu] (score 5, diepte 2) It's more that you shouldn't *force* a "front foot landing." If you keep your feet under your hips they'll likely contact more forward. A "heel-strike" is just a symptom of the over-stride which is the root cause. If you're keeping your feet under your hips but your heels still touch first that's actually fine, too, because the real key is feet under the hips not micro-managing foot placement.
[h3di5hb] (score 4, diepte 1) This is what changed it for me. My calf area was just miserable when I first started, but when I heard or read that I should be aiming to "kiss" the ground with my midfoot, and that I should consciously make sure I wasn't running up on the balls of my feet, everything got better.
[h3cjwkr] (score 4, diepte 0) When something hurts i can almost assuredly guarantee you that the answer is never Do More.
[h3b2rbl] (score 3, diepte 0) You are probably over-striding a little - you can find videos that illustrate this.

Also, it's worth working on flexibility. My calves were highly inflexible before I made the move. Plenty of free resources for that online too.
[h3b9sfh] (score 3, diepte 1 OP) I will look into this
Thanks
[h3bo7oj] (score 3, diepte 2) I'm dead serious on this point, too: *avoid* soft ground. The idea behind soft ground or cushioned shoes is a completely misguided assumption that vertical impact is a serious problem for runners. [That's simply not at all true](https://www.runnersworld.com/news/a21343715/lower-your-running-injury-risk/). At best soft ground does nothing good for you and at worst it encourages really bad habits that keep you slow, injured and frustrated.

As that article says, recent research has pointed to *horizontal* braking forces as being closely linked to injury; not vertical. In fact, one conclusion some have reached from decades of research trying to find that elusive link between vertical impact and injury is that human legs are actually incredibly good at handling vertical load.

In addition to that, think about how much vertical momentum you're dealing with vs horizontal. How much do you oscillate up-and-down while you run? An inch or two? How long is your stride length? A few feet? At the very least you're dealing with 12x more horizontal momentum than vertical. As you speed up that ratio only gets bigger and bigger.

Human legs don't handle horizontal shear forces very well at all. I've run full marathons on city streets in totally bare feet without blisters and [it has almost nothing to do with the mythical "tough feet."](https://old.reddit.com/r/BarefootRunning/comments/kn97qi/its_not_about_tough_feet_its_not_about_tough/) It has to do with me letting my bare feet teach me to mitigate those horizontal braking forces.

That's because the result of excess horizontal braking forces while unshod on the street is blisters or at the very least raw, painful, scuffed up skin. Human skin never evolved to stand up to all that scuffing with the ground. **Therefore** human legs never evolved to handle all the horizontal braking that goes on when you "protect" those feet from blisters with a strip of super grippy rubber tread.

When you take the shoes off and fully accept that your feet will always be super-sensitive and easy-to-blister that's when all the good stuff happens. The very act of trying to baby those bare feet and prevent them from getting blisters or raw skin results in learning how to run your best. That relationship is 1:1. What it teaches you is how to move with the ground rather than fight against it. That's more efficient running which is faster running and easier on your body.
[h3c6wd0] (score 3, diepte 3) No one "has" to run barefoot, and everyone has an opinion too.  Not sure If you see this information as an opinion or not, but from personal experience I have found a couple differences in barefoot vs shoes/soft ground.

The most significant being: the amount of time it takes my foot to stabilized itself before I can step again.  A hard surface allows me to stabalize almost instantly, where as a soft shoe or surface takes extra milliseconds to stabalize.  I've noticed trying to keep a 180spm cadence is extremely hard for me in anything except barefoot.  Forcing that cadence in any shoes takes a lot of extra energy driving my heart rate up and tiring my legs out faster.

180spm is a 333 millisecond step, so even a 50 millisecond delay in my foot causes my cadence to drop.

This has been my personal experience with barefoot running, im not sure if anyone else has noticed this as well.
[h3cni9u] (score 3, diepte 0) I had calf pain, and the internets said: "run with your legs relaxed," whatever that means. But it worked.
[h3db0gk] (score 2, diepte 3) I usually think of running as pedaling a bike. I just concentrate on pulling my feet off the ground and biomechanics does the rest. I guess everyone of us have been there, thinking the important part is that your heel can absolutely not touch the ground and you end up as the president of the ministry of funny walks.
[h3ba3nn] (score 2, diepte 2) Let me know how it goes! I warn against the fallacy of forcing your feet awkwardly because I fell for that misconception at first myself and it caused so much pain, injury and frustration. I avoided unshod for too long thinking that would also cause pain, injury and frustration only to find out nothing supercharged my running ability quite like learning how to handle long miles in bare feet on paved surfaces.
[h3e2ala] (score 2, diepte 1) I can't stress what was said enough. Go BAREFOOT, not almost barefoot. You will have perfect form in a few strides. Naturally. Do short stints. Build up. Most people can't go head first into it. 

After building up, you're gonna start to feel pain when wearing "normal" shoes. Do not power through it. You will destroy your knees and end up with runners knee. Donate that trash to the goodwill and upgrade to something flatter.
[h3bpht0] (score 2, diepte 3 OP) Good info, i will try to run barefoot next time in a couple of days!
[h3d9ud3] (score 2, diepte 0) You use your shins a lot more running barefoot. It'll flex due to the torque of landing on your forefoot, compared to heel striking where there is more axial pressure rather than torque. This causes microfractures in the bone surface. It'll get better with time as your bone adapts but if you don't listen to your body it might develop into full blown cracks in the bone that take ages to heal. 

Take it easy, don't run when it hurts (when there is sharp pain) , and soon you'll have insane DOMS in your calves instead. After that have passed you'll be fit for running any distance barefoot.

It might be a form issue too, if you kind of extend your toes and land om them. Don't do that, your feet should be kind of dragging behind you, landing under/behind your center of gravity rather than in front of you like when you heel strike.

I recommend reading "the running revolusion", it has instructions on how to judge and correct your form and also the "science" behind running barefoot.
[h3g474r] (score 2, diepte 0) Couch to 5k can be your friend. It's a really gentle progression that helps you get used to running in minimalist shoes. Over doing it is the best way to acquire an injury. Let your body get used to the work before asking more of it.

I also find that attempting to control the foot landing makes the whole process far more taxing both mentally and physically, and more often than not you'll over compensate and risk an injury. Focus on the placement of your foot in relation to your body (under center of mass, not in front), focus on not running faster than you can maintain (you'll tire yourself out and your form will get sloppy), and don't do more than your body is ready for (couch to 5k can be your friend).
[h4kd1jl] (score 2, diepte 0) Had exactly the same thing happen to my shins. I tried to power through it, which just meant that even walking was super painful, and running almost impossible. So that was a bad idea.

The way I cured it was to basically stop running and let it heal for a couple of months. During that period I was going to the gym and using the elliptical trainer to still get some cardio, but to have much less impact on my shins. I then went back to running very slowly after the pain had dissapated, and over about a month built up to running every second day (I now go to the gym on the non run days). Mind you, I was still getting twinges of pain here and there, but nothing compared to what it was.


So yeah, listen to your body, pain is its way of saying 'STOP! You're doing damage!'
[h3bxo8i] (score 1, diepte 1) It could also be a stress fracture. Take it easy!
[h3b8usu] (score 1, diepte 1) When I started many years ago my stride naturally went to forefoot strike. It's been working okay for me. I did take it very slow and short initially and that seems more to be the cause of the issue here. Don't do too much too soon.
[h3ba6vm] (score 1, diepte 0) More rest days, ibuprofen & time.
[h3batsx] (score 1, diepte 0) Don’t push off with your feet. Lean forward and fall. Put zero effort into pushing yourself with your feet.
[h3bfac4] (score 1, diepte 0) I’m in the same boat as you, pretty new to this and have been running 5-6mi and then my calves are completely fucked for 2-3 days. Let me know what helps!!!!
[h3bfiln] (score 1, diepte 0) Check out Andrew Folts on YouTube. Best in depth barefoot running form I found. And also Tony Riddle w Rich Roll.
[h3bh19g] (score 1, diepte 0) I agree with the long responses. In the meantime, massage that area. It will hurt like a beast but it will help. This is what my PT said. He also said lots of people (not just barefooters) have pain there.
[h3bjzgd] (score 1, diepte 0) Are you transitioning from traditional running shoes to minimalist? If so, realize that there are muscles that have been supported by your shoes and that support is no more. Your body naturally adjusts your stride with little intervention, but it does take time for your muscles and ligaments to adapt to supporting you while running. The rest of your body is already adapted. 

Look into C25K. Don't have to do the whole program but start with W1 and do that run/walk session every other day for 2 or 3 times. Then maybe same for W3 and W4 runs. Then do W5D2. W6D2. W5D3. W6D3.

At that point you'll be running 25 minutes. You should be able to take it from there, building mileage.
[h3bl3h0] (score 1, diepte 1 OP) Im fairly new to running, ran a couple times this winter with Salomon studded shoes 9mm drop i think, had some problem with shin splints but this doesnt feel like that.
I also ran 2x ~6k soft terrain runs this month, no pain from that i guess i was heel striking more on softer ground because when i go on harder ground and try to land mid-front foot i get pain instantly.
[h3bztg2] (score 1, diepte 2) I think you're trying to run too far too fast with the minimalist shoes. Please reread my response with suggestions on how to use C25K effectively. Given you are having significant pain, suggest you should have it checked out by a Dr. Reinjury is often very much worse than they original injury. You may need to rest before starting back up or face a much longer recovery.

I do not agree that you have to run barefoot. The other person responding had his opinion, and you are free to follow that advice. But I'm not going to run barefoot. Too many opportunities for rocks and sticks and glass. I'd spend all my time looking down to avoid stepping on something. I do like running real barefoot on the beach (firm sand). But it's easy to see and void a few shells.

Best of luck!

I run in minimalist that have thin rubber bottom. I can feel it I step on a rock or small branch. I prefer it that way. As do virtually so the minimalist runners I see.
[h3d8wzb] (score 1, diepte 4) Just my experience. I actually love running barefoot on the hard packed sand. But normally that's not an option. My shoes have very little padding. Definitely feel I'm in a "hard surface" when running on the asphalt road internal to a local park (my normal). I feel even a smaller stone. But it takes a bigger one to hurt. Night and day vs running in running shoes. Or running in grass. Those are much softer. 

I run because I like to run. Don't want to get injured. Speed isn't that umportant. I just try to be consistent. I enjoy the minimalist shoes because I believe they put me in a more natural running stride, like we were intended. Reduces injury risk (shin splints seem gone forever). Barefoot I'd be concerned with hurting my feet. If have to be monitoring the ground much more diligently, versus looking at the sky and letting go, enjoying the clouds and the blue sky. I feel I get virtually all the benefit for my style of running with the minimalist shoes. Definitely respect that you run completely barefoot, and find it helps you.
[h3db7ro] (score 1, diepte 5) Minimalist shoes to barefoot took me about 5 months to transition.  I did injure my foot because I was landing too far forward and the ball of my foot started hurting.  I just slowed way down to 11 or 12 min miles and focused on the thigh lifting.  Just like you, watching the sky and the ground.  I still need a smoother surface or my feet get sore too quickly, but it got easier after I got used to it just like anything we do.
[h3bmoxw] (score 1, diepte 0) I unlike most just said, "I'm going to run more simply." I would walk if the pain became unbearable, but it took like a month for me to adjust.
[h3c0jmf] (score 1, diepte 0) You didn't read any of the recommended guides did you? :P

When you first start out with barefoot running, you should revert back to just doing a couple of hundred yards in one go. Then walk home.

And you should ease in to it, by not overdoing it, and sticking with 1 (maybe 2) run(s) a week.

And over the course of the next month or two, you increase the distance of you barefoot running sessions. But with a slow phase.

If you jump straight over from regular running, and just go ham from the get go. You'll most likely injure yourself. Worse case scenario; for life.

Your joints and tendons need to be able to catch up with this new form of "trauma".

Focus on your cadence (180 bpm) and your form. The speed and distance will come eventually, on its own.

Good luck!
[h3chdm9] (score 1, diepte 0) I had a similar pain in the same spot. I found out that my arch was collapsing and so that injured area was absorbing the shock instead of my arch. I did arch and hip strengthening exercises and it went away.
[h3ci8a4] (score 1, diepte 1 OP) Got any links tp those exercises?
[h3djc0e] (score 1, diepte 1) Very wise words indeed!
[h3clpt7] (score 1, diepte 0) Without an eval its always quite a guess, but I'd suggest a range of motion in ankle tilt that's a bit more passive than active - so instead of the joint controlling itself in/out of positions, its going all the way into ankle eversion without the other side slowing things down and owning the end position.  That would continue lengthening that whole area until some other place says stop.

Maybe consider acquiring some active control in side to side ankle movement?  Its not necessarily going to arrive or get stronger by running alone, if your body is using a different strategy to manage movement in that area, you'd have acquire the skill there as a targeted specific thing.
[h3d05b0] (score 1, diepte 0) Isn't it safer to start running barefoot on sand? Provided one have access to a beach of course.

