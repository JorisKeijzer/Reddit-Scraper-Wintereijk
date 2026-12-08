# Label-batch batch_0239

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
Schrijf het resultaat naar `batch_0239.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: x9sxur, 1xukoja, 1xhn72e).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD x9sxur ===
SUBREDDIT: r/solotravel
DATUM: 2022-09-09  SCORE: 26  REACTIES: 13
TITEL: Trip Report: 4 Days / 3 Nights in Jordan
POST (source_id=post):
I (43/M) just returned from my solo trip to Jordan, 3-6 SEP 22 (Sat-Tues) which [I originally posted about here](https://old.reddit.com/r/solotravel/comments/x422ui/jordan_4day_itinerary_petra_wadi_rum_and_dead_sea/) and here's my post-trip report!

**Total Cost: $1150 USD** (under budget!)

Cost Breakdown (In USD):

$99: Jordan Pass

$230: Roundtrip Airfare from Bologna to Amman  

$35: Airport Parking

$320: Private car-hire with driver 

$250: Lodging 

$40: Day Pass to Dead Sea Resort w/ Private Beach

$30: Souvenirs

$50: Food/Drink (incl. bottled waters)

$20: Petra By Night Ticket

$50: 4-Hour Wadi Rum Jeep Tour

$25: Incidentals (admission to Mount Nebo, SIM card, etc.)

I am incredibly pleased with my solo trip to Jordan. I had planned out [my daily itinerary](https://old.reddit.com/r/solotravel/comments/x422ui/jordan_4day_itinerary_petra_wadi_rum_and_dead_sea/) in detail prior to this trip, which included a stay at a Wadi Rum desert camp, Petra By Night and a swim in the Dead Sea. I managed to see and do all of the things I'd hoped for, and was even able to hike the extra distance to see the Monastery. Here's my daily activity report with info that may help future travelers:

* **Day 1 (Saturday)** Arrived at Queen Alia Airport in Amman at 2130 on RyanAir after a minor flight delay. Passing through immigration and getting the visa went fast because I'd previously bought the Jordan Pass online (a must-buy!!). There are 3 large stalls at the Arrivals Terminal that sell SIM cards. I picked the one with the shortest line (Zain) and it worked fine ($15 for 6GB). My driver was waiting for me holding a sign with my name on it. He drove an Elantra, which was new and clean and he spoke perfect English. I would absolutely recommend hiring a private car service. I paid a flat rate of $80 per day for the driver, which included gas and his expertise as a local Jordanian. I could've probably rented a car for $30 per day, but the extra cost was completely worth it. I never had to worry about driving or parking anywhere, and he was available all day, each day for wherever I wanted to go, and often waited outside in his car (or in an air-conditioned shop) while I did whatever activities I had planned. He was also a wealth of information on Jordan and was happy to tell me about all the history and sites there. It took 3 hours to drive to my Wadi Musa (Petra) hotel so when I arrived I just slept.

* **Day 2 (Sunday)** Because we arrived after midnight, I requested the driver to pick me up at 1000 the next morning. This gave me time to enjoy the buffet breakfast which was included with the room price (Petra Elite Hotel / $80 per night). First we went to Little Petra which was nice and only 10 minutes away. I spent about an hour exploring Little Petra, then we drove an hour to Wadi Rum around lunchtime for a 4-hour Jeep tour in the desert. My driver had set all this up beforehand with the desert tour agency, so we just arrived at the meeting point and I transferred from the car into the truck. The Jeep tour in the desert was really awesome and I absolutely recommend it. I sat in the back of the canopy-covered pickup truck while the driver off-roaded through the desert, stopping at famous sites like Lawrence of Arabia's "house", some cool arches than you can climb on, and other points of interest in Wadi Rum. When I needed some AC, I hopped into the cab of the truck with the driver. Afterwards, he dropped my off at the Bedouin Camp which was a mix of tents and domes. It also had a pool, which I wasn't expecting. I paid a little extra and had a dome which had a big window facing the direction of the sunrise. My Jordan driver was already there at the camp waiting for me, drinking tea with other drivers and workers at the camp. Dinner was at 2000 in a big central tent, and the chefs put on a little demonstration as they removed a metal cage full of goat and chicken meat from an underground fire pit that had been roasting all day. It was so good. After dinner they had music and some people sat around smoking shishas. I was tired so I went to bed early. My driver stayed the night at the camp and was there in the morning to meet me after breakfast, which was from 0700-0800. Sunrise was at 0630, so I woke up to see it, then ate and met my driver and we drove to Petra.

* **Day 3 (Monday)** We arrived at the Petra ticket office at 0930. My entrance ticket was included in the cost of the Jordan Pass, but while I was there I bought my ticket for Petra By Night (not included) to avoid the lines later that night. I'd read online advice about beating the crowds by arriving right when it opens at 6 AM, but it wasn't crowded at all when I was there (because Monday?). The walk through the Siq to the Treasury was great, although I stopped way too many times for pictures. There are plenty of free bathrooms inside Petra, which was cool to see. Here's a Protip: Lots of Jordanian teens will approach you offering to take you to secret photo locations for views of the Treasury. Instead of blowing them off, ask them to prove they are good photographers by taking your picture now. They will happily take your picture, and in many cases make a short Instagram-esque video to show off their skills. This is a great way for solo travelers to get non-selfie pictures, and the quality really was good. After they hand you back your phone, you can politely decline to go to their secret spot, then walk away. 

I arrived at the Treasury around 1000. I got some great pictures in front of it with no other tourists. Maybe they'd all gotten there at 0630? It was much less crowded than I'd expected. I was feeling good, so I refilled my water bottles and set off for the Monastery. As others mentioned in my previous post, it is not an easy walk. And there are a lot of stairs. And it was hot. But I did it and so can you. And I saw plenty of older people and even some grandmas doing the same walk. The fact that it was hard made it that much more rewarding afterwards. It was such a cool experience, and there's lots to see along the way (and lots of opportunities to rest, use the bathroom and buy more water). I arrived at the Monastery around 1300, stayed there for about an hour taking pictures and resting at the little snack shop nearby, then hiked back to the Treasury. The walk back is a lot easier because it's mostly downhill. This time the Treasury was much more crowded. It looked like several large tour groups had arrived. I'd already taken a lot of pictures and I was pretty tired at this point so I walked back to the visitor center. On the way I texted my driver and he was waiting when I arrived at the visitor center at 1600. I checked back into the same hotel as my first night. My feet were pretty sore, so I relaxed in the room and soaked in the hotel pool for a few hours, then had dinner upstairs at the hotel restaurant at 1900. I'd arranged for my driver to pick me up at 2000 to go to Petra By Night, which started at 2030. Did I enjoy it? Yes. Was I happy I did it? Yes, although it was pricey and could use a little more production value for what it costs. 

I was so proud of myself for all the walking I did that day (+35,000 steps!) I walked to the Movenpick Hotel near Petra's entrance and treated myself to a beer inside the hotel bar. The interior of that place is gorgeous, and I can appreciate why it's so expensive. You don't have to be a guest to go inside for the bar, and I'd suggest it to anyone who want to see what a real 5-star hotel looks like. 

* **Day 4 (Tuesday)** I was pretty sore from all the walking the previous day, so I arranged another "late" pickup at the hotel. After breakfast, my driver was waiting outside at 1000 to take me to the Dead Sea, about an hour away. He had called ahead and booked me a day-pass at a resort called O Beach. The entry cost included full use of the resort pools and had private Dead Sea Beach access and also included a lunch buffet in the price ($40). After a few hours lounging around, I cleaned up and we headed to Mount Nebo, the reported burial site of Moses. The views up there are cool and there's also a church on top with some old mosaic floors on display. At this point we had about 4 hours left before I had to be at the airport for my late flight, so I asked my driver to take me to the mosaic factory/shop nearby in Madaba and ran by women and people with disabilities (that someone had suggested in my original post). Sure enough, we found it and it was amazing to see all the ladies hunched over tables arranging little stones into mosaic art pieces. I couldn't afford most of it, but it was very cool to watch them work and I ended up buying some magnets and facial mud packs from their gift shop. After that we went to the airport and I was on my way back to Italy. 

**Final Thoughts on Jordan**: Although a short trip, I was able to see everything I wanted to see and more. It was fast-paced at times, but I did find time to relax in the evenings. I didn't feel rushed, but I also spent very little time in my hotel room just doing nothing. The cost was within my budget and I was happy to spend a little extra on things like a personal driver and Petra By Night tickets. 

We've all seen pictures of The Treasury in Petra. Seeing it in person really does live up to the hype. The feeling of anticipation while walking through the Siq, rounding a corner and then the canyon opening up to reveal the enormous rock carving is truly an exceptional and emotional moment. I am glad I took on this adventure, and I strongly recommend it to others - solo, with friends or even with an organized group. It's worth it!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[inq01tf] (score 6, diepte 0) Thanks for the feedback. Far to be the norm on Reddit.
[inqw6vc] (score 3, diepte 0) Thank you for the great post and budget breakdown! Super helpful
[inq2xxj] (score 2, diepte 0) Thanks alot for the post. This is very helpful because i‘m solo travelling Jordan (Amman/Petra/Wadi Rum/Aqaba) next month!
[io41w6h] (score 2, diepte 1) Hi. I've just got back from Jordan, and I cannot recommend enough going to **As-Salt**. Its a city about an hour from Amman, a very traditional city, you won't see another tourist there all day! At least I didn't. Its very clean and well kept, with a lot of traditional old buildings.  Unlike Amman (don't get me wrong, I loved Amman, especially area around Hashem restaurant, and the large chaotic market), but it is far from a clean or pretty city. Maybe its not for everybody, and our trip was made better by bumping into some local kids who spoke english and showed us round, but that city is beautiful and one of my favourite memories!

Also, to try really good arab food in Amman - eat at Abu Zagleh. Its easy enough to find by asking people for directions, its in the centre near Hashem.
[inr94jz] (score 2, diepte 0) I always wondered where the drivers sleep? At $80 per day I can’t imagine they’d get a hotel room
[insaa62] (score 1, diepte 1 OP) My driver lived in Wadi Musa, so the nights I was at the hotel he went to his house. In Wadi Rum, he stayed at the Bedouin camp in a tent. I imagine his tent was comped because he'd recommended the place to me so he brought them my business. He seemed to know all the workers there (probably from hundreds of previous visits with his clients), so I assume they were happy to provide his lodging in exchange for the business he brought.
[j2vem2u] (score 1, diepte 2) Can you share your driver info? thank you!!
[intwtqb] (score 1, diepte 1) I hired a driver in Jordan and he had friends and family and colleagues nearby to where we’d stop overnight so he would stay with them. I guess if you’re visiting the same places regularly with tourists you’d build up quite a network and relationships too.
[iol6zrb] (score 1, diepte 0) Thanks very much for the trip report. I am flying to Amman, and renting a car to drive to Petra and explore it for a full day. I’m in my forties but have an slight leg injury, and although I can walk fine, may have trouble walking for a full day. On Petra’s official website I saw prices for club cars (Golf carts i guess?) to travel between entrance and treasury and also to Qasral-Bint . Did you see them during your visit? I’m planning to take them in the morning and then perhaps just walk on my way back. Also, did you see donkeys or any other means of transportation to Monastery?
[iomm2nf] (score 1, diepte 1 OP) They have lots of golf carts. I think its a fairly recent thing, like only in the past few years did they add them. The best part is the golf carts have a set price - 15 JD (about $20) and you purchase the tix at the visitor center. No haggling! 🙂

There are young guys who run the donkey rides and they gather at the Treasury. They'll take you all the way to the Monastery and back. They like to haggle. I heard people negotiating and 10-15 JD seemed to be standard, although several came up to me while I was walking and tried to offer the ride for 30, but I didn't want to haggle so I kept walking. 

There are also camels that will take you, but they only go to the bottom of the final staircase just before you arrive at the Monastery.
[iomp3pn] (score 1, diepte 2) Thank you! This really helps.
[iopgggz] (score 1, diepte 3 OP) It's funny...at the time, I thought the price was too high, for the golf cart and the donkey and all the tourist trap souvenirs. Now as I reflect on the trip a few weeks later, I realize I would've rather paid the cost for all that stuff. 


I spend the same on lunch, but a golf ride through the Siq is a worthwhile memory. The donkey ride too. In hindsight, it's not that expensive, and the money goes to the locals
[iopocij] (score 1, diepte 4) I’ll definitely do that one way. Yes, food is not cheap here in a touristic spot like this. But, hopefully I will get a nice drink at the end of the day at Movenpick. And will continue to search for a good place to eat kunefe.
[iopp8iy] (score 1, diepte 5 OP) The Movenpick Hotel is amazing. You'll pay about $10 for a beer, but totally worth it. The bar inside is a sight comparable to Petra
[it9kdbw] (score 1, diepte 0) Where do you recommend to hire the private driver?

=== THREAD 1xukoja ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-11-12  SCORE: 331  REACTIES: 379
TITEL: Composite toe safety shoes are destroying our feet and nobody cares.
POST (source_id=post):
Hour eight of a ten and a half hour shift. My feet do not just hurt. They feel like someone took a meat tenderizer to my heels and ground my small toes into broken glass. 

The safety team is patrolling the green mile like hawks, scanning everyone's shoes with flashlights to make sure we have the little composite caps. 

I ordered the free pair off Zappos like everyone else. Tried three different brands. Reebok, Timberland PRO, Skechers. It does not matter. 

They are bricks. Rigid, heavy plastic boxes strapped to your feet on unyielding concrete. 

Every time you pivot at a station or step up on the ladder, your toes slam against that hard composite shell. By hour six, the pinky toe is completely raw and screaming. I should of bought wide-fit. 

i spent fifty dollars of my own money on thick orthopedic gel insoles. Useless. You cannot cushion a shoe that has zero flex. 

Safety claims these things protect us from dropping heavy boxes. 

In three years at this warehouse, I have never once dropped a forty-pound box on my toes. But I have developed chronic plantar fasciitis that makes walking to my car at 5 AM pure AGONY. 

We are trading actual long-term skeletal health for an insurance liability checkbox. Why can't we just wear reinforced athletic sneakers like normal human beings?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sjcleythchu] (score 246, diepte 0) Safety here, I totally understand your pain. I also dealt with this same issue, even as safety. I will say that dropping packages on toes and kicking things causing toe injuries does happen, but i also recognize that its not that common since other safeguards have been implemented as well.

There’s a (unfortunately) not well known program for custom-fitted shoes. Please please ask your safety person about it, and if they don’t know, ask them to ask the “specialist slack channel”. We’re supposed to be here to make your life and work safer AND easier, not just “enforce rules”.
[19sjdncrjavsz] (score 156, diepte 1) This is the first time I've actually seen safety do anything productive and it's not even on site. Feels like Amazon 🤣
Truly, good advice, and thanks.
[19sjduqi0xhfn] (score 80, diepte 2) Some of us still care. I started my career in EMS. Tough love is one thing, but empathy always sat better with me.

Assume positive intent.
[19sjcka00xj0l] (score 44, diepte 0) You need to size up, your feet swell when you walk this much. & You want the phatty pillow skate shoes. The Volcoms or DC’s. Liquid ibuprofen gel caps throughout your shift till you switch them out.
[19sjlm7czkvb8] (score 39, diepte 0) Brother if you're feet hurt you have shit shoes. Also don't buy gel insoles, they are garbage for support. I am walking 8 to 10 hours a day at my job. I probably walk between 8-12 miles a day at work. I don't have the pain because I spend the money on the correct footwear and insoles. It all varies from person to person so my suggestions might not work for you, Timberland boots with Protalus insoles. As a person who has worked in a warehouse setting for longer than I like to admit, safety toe shoes will save a foot for you at some point.
[19sjhdl5lom10] (score 31, diepte 0) You realize there are millions of people that work in heavy industry that wear heavy steel toe shoes every day without issues and have for decades.
[19sje8rm409z7] (score 29, diepte 0) You’re wearing the wrong shoes. Wrong brand, wrong size, something. I’ve been wearing the same Carhartt composite toe boots to work (not Amazon) and as everyday wear outside work for about four years. They’re awesome. I have another pair of Keene safety toe boots that are also comfortable. It’s not the fault of the toes if your shoes are killing your feet.
[19sjevgwg096t] (score 28, diepte 0) Make sure you’re wearing socks designed for steel/composite toe shoes. You’d be surprised what a difference good socks can make.
[19sjd29s7z8uc] (score 26, diepte 0) I buy Redwing shoes, and they’re like a dream. I recommend spending good money on your shoes, and having someone fit you for the right size. I know people hate spending money for working at Amazon, but let’s face it, we spend about half of our life in this place practically. Might as well suffer more comfortably.
[19sjewnghza0x] (score 23, diepte 3) My beef is that when I started, there was PPE I couldn't even fit into. So safety would, every day, drag me off the floor to try and force me into a harness, touching in ways I was extremely uncomfortable with, and publicly humiliating me. I told them every day "I've tried, but your equipment doesn't fit. I've requested additional sizes" but they just kept pulling me off the floor, touching me, trying to force a scanner harness on. Now, I watch our team do safety walks right past people wearing zero PPE and it feels extremely personal that they went overboard for me despite my telling them the situation but won't even bother to speak to tenured associates. I'm not saying that's you; you seem like a good guy, but my building's safety team burnt a bridge and has yet to start rebuilding
[19sjd4gpghfup] (score 22, diepte 1) I came to say exactly this. If you are a size 10, get a size 10.5 or 11. It doesn’t matter how they look. Amazon is a clown show anyway. If you can feel the tips of your toes, touching the end of the sneakers, you’re doing it completely wrong.

Make sure that you get insoles as well. Not the cheapies you can find but the ones that you can afford. 

I know exactly what you’re talking about because I used to go through it when I first started working there.

Get a bucket at the store and come home and fill it with hot water and Epsom salt. Soak your feet in it for 30 minutes. Before you know it, you won’t even know the difference between regular sneakers and work sneakers.

It definitely does take some getting used to considering that your feet are slapping around on concrete all day long.
[19sjhra3obds4] (score 22, diepte 0) You don't know the injury rates and costs that led to the safety shoe policy, the fact you haven't dropped anything on your toes is irrelevant. Many times it is someone else messing up so you can't rely on yourself to not drop stuff.

Blaming all this because you didn't get some 4E wides that would have solved your issue. I have been wearing safety shoes for years, worked lots of 60h weeks and my feet are fine.

Reebok ones are the lightest ones out of the few I've tried, but I'm sure there are other light weight brands available, but you might have to buy them yourself if you want the ones lighter than are available for free.
[19sjdfzoqgm82] (score 18, diepte 0) Look into KEEN wide toe box boots. They are the most comfortable I’ve worn in the warehouse, gives room for the composite and your toes.   
Go a half size up if you’re not going to use gel inserts, a full size if you are going to use them.
[19skidnavci9s] (score 17, diepte 0) 1. Dont buy work boots/shoes without trying them on. Go to the store and buy them.
2. Don't buy the cheapest pair you can find, 100-200 is where I end up.
3. Don't compromise on comfort when trying them on.
[19sjf85jdruyo] (score 16, diepte 4) That’s also not ok. PPE should be required, but it should also fit the person expected to wear it. There are multiple solutions to that issue, and we should be ordering custom-sizes as required, especially if you have an accomodation(which you should get for something like that). Its a reasonable accomodation.
[19skusbckn8g2] (score 16, diepte 0) Are you overweight? Not trying to be rude but before I lost a ton of weight working here my feet hurt constantly, now they only hurt a bit right after work, and I'm fine most of the time. Also, try wearing a thin pair of socks over your normal work socks, really helps to take the friction off your feet and onto the sock.
[19sjfecvofuyo] (score 14, diepte 1) TJ maxx had some extra thick socks on sale from I think Columbia. They make my feet stink but they are so comfy.
[19sjx7tbng1hf] (score 14, diepte 0) Your shoes are the wrong size. Go up half a size or a full size. Remember these shoes have hard caps you cant order them the same size as your regular shoes and expect them to fit the same.
[19sjdz6t6l3er] (score 13, diepte 0) Sounds like you have the wrong size shoe.
[19sjjkxgikvi9] (score 11, diepte 0) Right year somehow millions of tradespeople wear them every day, why?  Because it’s safer.  It’s not that hard to find a pair that fits properly.
[19sjm09lg0l1c] (score 11, diepte 0) My Timberland Pros are light like high top sneakers and put up with 10 hours of trailer yard duty. Just adding to the conversation. 6 years and I buy the same ones when I can.
[19sjfbbobhxfl] (score 10, diepte 4) Its through Zappos. I should be clearer that there’s not a program name, its just our ability to submit custom-fit forms to them.

That said, OP might want to try wide-toebox shoes first.
[19sjdk5a91kea] (score 10, diepte 0) Some boot buying tips and tricks:

1. Do not buy online based on brand, size, or looks alone. You have to try them on in real life.
2. Go boot shopping later in the day.
3. Invest in thick socks and wear those socks when you go try on boots. 
4. Safety toes never "break in" - if your toe is rubbing at the store, it will make your life miserable at work.
5. Cost may or may not matter. I lucked out and figured out the relatively cheap Wolverine Overpass fit my foot like a glove.  I have gone through maybe 6 pairs of them over the last maybe 10 years.  Coupled with a $12 pair of Dr Scholl's work boot insoles, they have worked great for me.
[19sjhycggcjnl] (score 10, diepte 1) Plus one for reeboks. Here keen is good as well. Been on reeboks for while now though
[19sjemriy3czm] (score 9, diepte 0) Mf who is 'we' most of us know how to buy shoes that fit right
[19sjqnxws3m2q] (score 8, diepte 1) The unfortunate part of Safety (and IT and some other departments like maintenance) is that nobody ever really knows what we do and the things we prevent, especially when you do your job well.

Preventing injuries makes things really boring, annoying, useless, or even frustrating at times. But boring safety is practically always better than exciting safety. When Safety is exciting, something is almost always going horribly wrong, and we don't want that.

To be frank, most of the Area Managers and OMs don't like the Safety team either, most of the time. They feel that we are the brakes to slow things down or just tell them that they can't do things how they want to, to reach their goals and/or expectations.
[19sjfkicrc800] (score 8, diepte 2) Its an as-needed basis. Associates should be trying to find shoes that fit them that are commercially-stocked first. That means half-sizes, narrow, wide, EXTRA-wide, insoles, and others. 

The reason for this is that custom shoes AREN’T always better than commercially stocked sizes, they’re  the same quality in general. They’re mainly made for uncommon sizes, like 14+ or smaller than 4, or structural podiatry issues(think excessive bunions or other shape issues)
[19sjhq0zvtls2] (score 8, diepte 1) Don't forget that sole protection is also another important feature. Pallet nails can puncture straight through sneakers. I have worn safety shoes for all my almost 9 years at Amazon and I can vouch for the custom insoles as well. I have terribly flat feet and if it wasn't for the insoles my knees and ankles would have been destroyed by now.
[19sjel2z5g877] (score 8, diepte 1) I always say that your feet make your money, so they are worth the full investment: shoes, socks, and insoles.
[19sjgnndbnypw] (score 8, diepte 1) To add to this, it sounds like your shoes are already too small, so adding insoles will make it worse.

I went from Hokas to Reebok FlexWeave Cage. Hoka was more comfortable minute-to-minute, but my feet felt better at the end of the shift in the Reeboks (with Zappos insoles).

For insoles, make an appt with a podiatrist. They carry better insoles. I got a pair from the podiatrist that were awesome, and a little cheaper than the same pair on Amazon.
[19sjvse7hbuys] (score 8, diepte 3) I've legit... Never known this
[19sjhoturye0z] (score 8, diepte 1) Also don't be spending $10 on them insole shell out for them. $50-$100 ones. They make a massive difference they are your feet lol
[19sk2vuxtiy6d] (score 8, diepte 1) Those shoe cover things suck as well.
[19sjso1pbpzer] (score 7, diepte 2) You are supposed to remove the insole from the shoe before you add store bought insoles. You don’t put insoles on top of insoles.
[19sjern9wempw] (score 7, diepte 0) If your toes are hitting against the composite shell your shoes are too small. I wear my work shoes outside of work to do errands and stuff. Don’t get just wide shoes get a bigger size.
[19sjidbfsd475] (score 7, diepte 0) I worked 8 years on composite shoes - you are buying bad shoes or you are soft.
[19sjlr3m7we4k] (score 7, diepte 1) "I should have ordered wide" but wants to blame Amazon and the shoes instead of their own decision making.
[19sjwt4s8wccj] (score 7, diepte 0) It's not Amazon ms fault people don't take care of their own damn feet. You know just because you work for a company doesn't mean the company is your mother and has to cater to your whims. It's not that difficult to find shoes and things like insoles to take care of your feet. I'm going on 50 years old and work circles around people all day. People complaining about how hard they are forced to work. How bad their feet hurt or back hurts. How they are slaves and should be making 40 dollars an hour. These people standing around complaining and taking on their phones all day. Amazon ain't that hard. I've worked for basically 30 plus years and Amazon is one of the easiest jobs around. It's great pay for unskilled labor with zero experience necessary. Yeah we could and should all be making more in this country but damnit people! It ain't that bad. I've worked numerous jobs inside of more than one Amazon building. None of the jobs are back breaking or killing anyone.
[19skz8dpzlzlx] (score 7, diepte 0) Get some insoles. You sound like you have improper sized shoe and not wide foot. This is a you problem not an everyone problem 🤷🏽‍♂️
[19sl6vq5tgeip] (score 7, diepte 0) Hi OP - I work in safety and like many others have said, you are likely wearing the wrong size, wrong width, or simply the wrong brand or style of shoe for your foot type. Unfortunately it takes some trial and error with safety shoes and as annoying as it is to order and return a bunch of options, it’s worth it in the long run because having uncomfortable shoes in a job where you’re on your feet for 10+ hours a day is the worst and can (will) cause issues up the chain to your knees or hips with continued use.   
If you do not have a shoe credit to use, please go talk to your safety team. We can sometimes give you another shoe credit so that you can get shoes that work for you. You can also order a pair of protalus insoles each year for free. I’d ask your safety team about those too. If you’d prefer, your manager can also reach out to safety to ask about getting you another shoe credit.   
I’m sorry you’re having so much trouble with your shoes, I understand the frustration.. it took me 6 different shoe orders before I found ones that work for me.   
Everyone’s suggestions are great, but as you can see, they vary a lot from person to person. At the end of the day, every person’s feet are different and everyone has their own needs when it comes to shoes or boots.   
I’m confident you can find some safety shoes that aren’t causing the issues you’re currently having!
[19sjm2cu4ergi] (score 6, diepte 2) Heavy on “ it doesn’t matter how it looks “😭give me the big shoes please as long as they’re comfortable
[19sjfnc9gpim8] (score 6, diepte 2) You gotta switch it up outside of work too. Running shoes, trainers, something with decent arch support. Different shoes serve different purposes. & rocking the same pair for two years? That cushioning & support have probably been cooked for a minute.
[19sjckv01p6kk] (score 6, diepte 0) I have the avenger workforce brand, they look like converse. I got some good insoles and I don’t feel like they’re too tight or that they feel heavy. I’m sorry you’re having such issues with the shoes!!! Safety feels annoying and useless a lot of the time.
[19sk3mdpzbgch] (score 6, diepte 2) Proper support and tying shoes tight enough is such a game changer
[19sjjnaqisakl] (score 6, diepte 1) Red wings are more comfortable than the shoes I wear away from work. You get what you pay for with shoes, and these ones should last you 5-10 years + with a resole
[19sjem5n5m742] (score 6, diepte 1) I myself chose these as-well. The New Balance shoes are another option.
[19sjfeuyupy0w] (score 6, diepte 0) OSHA requires safety shoes. Amazon does not have a choice. 

There are plenty of jobs that do not require safety shoes. However, just about every job has some sort of PPE requirement.
[19sjmmyxxfeyq] (score 6, diepte 0) Not to be rude but also the size of the person and the stress their feet may be under could add to it as well. If not in shape, work on that too.
[19sjxyzrp3wxs] (score 6, diepte 0) Return them and get the Orthofeet boots. Sounds like you need a wider shoe....and
...these things have the room even with wool socks in the wintertime......
[19sjesducrz44] (score 5, diepte 1) I had those for 2 years they gave me plantar fasciitis because of the lack of arch support.
[19slbf2g4m9oh] (score 5, diepte 4) So why haven’t you submitted an ethics complaint? You’re bringing forth very serious allegations to a team that is supposed to be protecting you. 

If what you are saying is true, you should speak to employee relations.
[19sjd37wssdc0] (score 5, diepte 0) I think this is a 'you' thing, yes comptoes are uncomfortable but It could be the shape of your feet or the shoes youre getting isnt right. Have you tried wide? You said you "should of bought wide" then why dont you? I did a bit of research when I had to return my first pair (are your feet asymmetrical or not, what type of materials can you be okay with, how the tip of the shoe is fitted with the composite) If you want to make it easy and are okay with it put all of the info you have into an AI and let it search Zappos for you and you look at the choices. Not hating at all but dont give up on making your working experience better. If this is an actual medical diagnosed issue, you can go and get an accommodation and Amazon will pay for whatever you need as long as its an actual medical recognized issue like planters fasciitis
[19sje5wgdyv0l] (score 5, diepte 0) Such a drama queen. Your toes getting crushed because you didn't size up. Whatever your size is, the safety version should be a half-size bigger. Duh!
[19sjefxzg5w8w] (score 5, diepte 0) Be thankful you can wear composite toes. When I started, it was actual steel toes only. Imagine walking around with a 5 pound weight on each foot.
[19sl6fq7bau85] (score 5, diepte 2) You should be able to get a free pair of protalus insoles each year along with a new shoe credit. Talk to your safety team at your site if you don’t know how to order them or don’t see the credit in your account once you add the insoles to your cart!
[19sjlxjovscqr] (score 5, diepte 0) A lot of safety rules seem ridiculous to me too. But OSHA rules are written in blood. 

That means someone out there has already died or seriously fucked themselves up from it.
[19skvcum9tb42] (score 5, diepte 1) This is true back when I first worked there I was around 200, my feet didn't hurt as bad. and recently when I came back 255 my feet and body were killing me.
[19sjghwwpjp1c] (score 4, diepte 1) 100%. Go for the Wide version when possible. I ride for the Volcom safety shoes. Giant pillows and very comfy.
(312 reacties met lagere score weggelaten)

=== THREAD 1xhn72e ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-10-28  SCORE: 80  REACTIES: 195
TITEL: Learning Ambassador made a joke about "drivers who wash their feet in the sinks and wear towels on their heads " to new Day 1 hires?!
POST (source_id=post):
Literally overheard the LA say that as they were showing the Day 1's the break rooms near the bathrooms as I was walking past the group! Is this not kinda weird to say? Lol

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rs7omnuts1t] (score 96, diepte 0) It’s true. Also never touch what looks like an innocent bottle of water in the restrooms our third party drivers have access to.

Those are portable bidets, aka “ass bottles”
[19rsek7vho56t] (score 38, diepte 0) I don’t really care what people do… I just tend to notice a lot of people who have these hygiene practices tend to get water everywhere and not clean up. It’s not all, but enough for me to notice and not be able to use restrooms or sinks when the area is flooded.
[19rs6yhdn15j4] (score 32, diepte 0) It’s wrong to say that. But it’s also wrong to think your culture supersedes the one you actively live in. Some people at my site do this. Absolutely disgusting
[19rs76by59x6r] (score 25, diepte 0) Racist af; report it.
[19rsqd7adkxtw] (score 24, diepte 0) I don't understand the issue or why everyone is getting upset.

I have literally heard of people squat on toilet seats with dirty chemicals coated shoes because their beliefs say that "toilets are dirty" meanwhile they look like they don't know what a shower is
[19rsbeuh0b41u] (score 20, diepte 2) Ummm...wet feet, synthetic socks, closed toe shoes for prolonged periods of time is an environment that fungus loves.
[19rsf3ekn605h] (score 18, diepte 1) Why is it about 3rd party drivers though? The same people work in the warehouses as Amazon employees. And of course I’m not touching random water bottles in the restroom. People can wash their dick and ass, idc. The only issue is I don’t appreciate when there’s a mess left behind, and we have a feet washing room
[19rs9stdgp8w0] (score 15, diepte 3) Now I don't think they pray in there, but I have definitely walked into hand/feet washing in the bathroom before and the first time it shocked me as I hadn't seen it before. In my experience, it's African workers. I personally don't have it in me to complain or look at someone funny or make VOA posts for their cultural/religious practices though.
[19rsbhzrbizwj] (score 15, diepte 0) Ethic line. Also report it to the learning trainer, they’ll strip that person of a learning vest so fast.

At my old site they converted a single bathroom in the ablution room into a foot washing station for those who do that
[19rs6wj7ah5qa] (score 14, diepte 1) Referring to religious or cultural headwear as a “towel” is not an observation, as it is clearly not a towel. If you don’t think this is offensive then you are just as bad as the LA
[19rs8444628g5] (score 14, diepte 3) Full of it and racist just bc YOU haven’t seen it?? I’m sorry but I’ve seen it multiple times big dog, am I now racist ?
[19rs8hojkt1ky] (score 14, diepte 2) It's not a towel. That's why it's rude.
[19rsb0o51m98g] (score 14, diepte 1) As an educator, I wouldn’t say the education failed you. After teaching 5th grade English and History, I would say it’s parents who refuse to hold their kids accountable who are the problem. We can’t force a student to learn nor can we force parents to hold their kid accountable. Us teachers are not the problem. It’s parents.
[19rslj0879ow1] (score 14, diepte 0) Learning Ambassadors are T1s, just like you.
[19rs97xswa98j] (score 13, diepte 1) That's nasty af🤮
[19rs6h10cbole] (score 12, diepte 1) It sounds more like casual racism disguised as a joke
[19rscqlevci11] (score 12, diepte 1) Big difference between a joke and being blatantly racist and disrespectful. 

I'm sure if the LA said "Over there is cracker corner where you can hang with your people from Caucasia" people would be fucking flying to HR.
[19rsitc3sosat] (score 12, diepte 0) He’s discriminating and talking about Muslims who wear headscarves and make wudu which is a cleansing ritual that Muslims do before offering their daily prayers
[19rsad6fu74n5] (score 11, diepte 2) It is a type of headwear, cultural definitely and often religious. "Towelhead" is a super racist term from even before 9/11. I think a lot in my generation don't know about it. But it's a mean thing to call their religious item. Like when people call the Christian cross a Little T, but much meaner
[19rs766fq3adh] (score 10, diepte 0) Report it to HR, the ethics line, or through the app under employee experience concern. The towel comment is racist af.
[19rsgybosgv2c] (score 10, diepte 2) How about you stop dragging your own community down then
[19rsnqi5k6p8j] (score 9, diepte 1) "Terrible joke, but hes exactly right"
[19rsbdqwjgncy] (score 9, diepte 2) Some of them carry actual clay ass “teapots” . One guy forgot it in the restroom.

It looks like something you would drink wine out of in a Mediterranean country or somewhere like that. Hard to explain.

But most guys use a water bottle with strong lid, pound a few nails through it and you got an ass bottle.
[19rsae8d8p0zo] (score 8, diepte 2) Do you actually think people are wearing towels on their heads like they just got out of the shower?
[19rs7ht5i3n0h] (score 8, diepte 0) Racist af he should definitely be reported, but i legit watch some of those guys never wash their hands after they shit and piss. I even seen a couple drink out their hands over the bathroom sink. Terrible joke, but be aware the bathrooms aren’t the cleanest.
[19rsbntakncxt] (score 8, diepte 2) There is a HUGE difference between rinsing and washing. Also putting wet socks and then shoes right on afterwards negates everything before hand. It's fucking dirty either way u look at it.
[19rsdfqekr1oj] (score 8, diepte 2) Technically speaking, West Asians (Arabs) and South Asians are in fact caucasoid, sharing Anatolian farmer and Yamnaya lineages
[19rsceqvja69u] (score 8, diepte 0) Common occurrence to find shit bottles in the truckers lounge
[19rs8bm43gapv] (score 7, diepte 5) Lmao ahh yes the argument of I’ve never seen it so it doesn’t happen. You’re crazy
[19rscc9g7w94x] (score 7, diepte 0) How about we mind our own business and not be concerned with what someone else has said. Don’t like the joke, move on with your day. Being the “Joke Police” is embarrassing. Unless that person is threatening you, move on.
[19rsfmc4xj48w] (score 6, diepte 2) A tenured employee probably wouldn't be fired, but a probationary one would 😂
[19rsbja3s7eio] (score 6, diepte 3) The sort of truckers that wash their feet in the sink dont where closed toe shoes, they all wear flip flops . Starting to think Michigan DOT sends them a certified pair when they get their cdls 

Kind of give up on coaching sims after awhile
[19rtfkb2uab7o] (score 6, diepte 2) Bruh... what made u wanna kick it in the first place??
[19rsi1p0o4ldw] (score 6, diepte 2) Homemade bidet but they don’t clean up after themselves
[19rs60zvp4sar] (score 5, diepte 0) What was the joke?  This sounds more like an observation.
[19rsbbh1b9k5c] (score 5, diepte 3) Thinking that type of stuff is okay and even funny is literally childish behaviour. That’s what kids do, because they don’t know any better. Recognising that stuff is wrong and offensive is part of being an adult, you should try it some time
[19rsraoqb291e] (score 5, diepte 3) Muslims are required to pray several times a day. Each prayer takes about 5-10 minutes. Most Amazon Warehouse provide spaces where Muslims can pray with prayer mats. Before praying, they must perform Wudu which involves acts of ritual purification. One of these acts involves rinsing or washing the feet.   
  
Also, most people in India are Hindu, 14% of the country is Muslim. In the the U.S 8% of Indian Americans are Muslim. Hindu people wash their feet before performing Puja which is also a daily prayer but from my understanding most Hindus perform Puja at home.
[19rstcqim09c5] (score 5, diepte 3) The gay population is more happy and safe when society is populated with people like the learning ambassador, not the people he's making jokes about. Love is love!
[19rtaci750ldx] (score 5, diepte 1) Bro I saw something that looked like a wadded up wrapper in a stall. Went to kick it away w my foot and it was a fucking turd.
[19rsapasmn7t0] (score 5, diepte 1) They do background checks my guy
[19rshohaa1zr7] (score 5, diepte 1) How would that work, mechanically? It would have to have a vent of some kind if you just stuck a water bottle in your ass.
[19rse60wy5buo] (score 5, diepte 0) You guys don’t wash your balls in the sink? Thought everyone did?
[19rs8f70q2atd] (score 4, diepte 2) "Washing their feet and wearing towels on their heads"

Did you read the towel part? Just asking, I want to make sure we are talking about the same post that you didn't read.
[19rsk4gaxia80] (score 4, diepte 1) Cry more bro, lmao.
[19rs7l4gl0b42] (score 4, diepte 2) ..?
[19rs8repmdmip] (score 4, diepte 3) I seen it with my own eyes and yes it disgusting. It isn’t racist to think that
[19rssvfbp818l] (score 4, diepte 4) It’s my community too. You’re not just dragging us down but making excuses for racism at the same time. So quit vice signaling and get your shit together
[19rsjh1j4jww2] (score 4, diepte 2) There's a gray area, however I'd mostly agree that parents are an issue. I also don't point to the teachers; it's the curriculum and the system in general, speaking in a broad sense, that I have a problem with.

Teachers don't get off free, with that said. There are still plenty of crappy teachers out there. That goes for any job...crappy employees exist in every profession and teaching is not an exception to that.
[19rsckjz5afcx] (score 4, diepte 1) Oh yeah,let's just say "to hell with being a decent person" just so we don't get branded the joke police.
[19rsfzos4wz0i] (score 4, diepte 0) ![gif](giphy|eIV8AvO3EC3xhscTIW)
[19rsg2ars4f28] (score 4, diepte 0) Who cares it’s funny
[19rsi3hqtepfp] (score 4, diepte 0) That’s disgusting lol
[19rtkvrosjbk1] (score 4, diepte 0) Damn amazon has a lot of racist people working for them.   These comments are not the vibe.  I'm so sorry to everyone who has to deal with y'all horrible close minded people.  And I really hope somebody treats y'all the way you treat others.
[19rs8y7dz2o1t] (score 3, diepte 5) You’re correct any neck beard wearing trucker hats most likely aren’t washing any of their body parts.
[19rs6wufdsthf] (score 3, diepte 3) He said "behaviors", so that implies the OP thinks multiple things are weird.

And you saying wearing a towel on your head is the "least weird" thing implies that you find it a bit weird that people do that, and quite honestly... That's a little weird on your part.
[19rseaitaq8uc] (score 3, diepte 6) The thing is you can be converted to that culture.
[19rshsludepfn] (score 3, diepte 8) You can become Muslim anytime is what I’m saying .. ohh that’s true though
[19rscgdzm9zcz] (score 3, diepte 1) Men don't wear hijabs.
[19rsgh3o8aatf] (score 3, diepte 7) “Facts don’t care about your feelings.” You’re entitled to your opinion all you want but don’t be mad when it’s so far off from reality that people call you delusional. You go ahead and call the earth flat because you feel it to be that way lol, facts say otherwise: the fact is that Muslims religion instructs these people to wash their feet. You gonna deny the actions to a majority of religious people just because “I’ve never been in that religion so ik it’s fake”
[19rsgncg63q6d] (score 3, diepte 9) The only one sad here is your future self. I would feel bad about myself too if I was incapable of learning from mistakes.
[19rswq528qreq] (score 3, diepte 3) No one is saying they pray in the bathroom, dip shit. They go to the bathroom for the ablution that's required to pray. 

That's also not what they were talking about. They're saying the norm here makes the practice of taking your socks and shoes off to rinse off your feet in break room sink disgusts people. They're eating and don't want to see or smell it, it's rude. No one wants to see it in the bathroom either.
[19rsf51pwm344] (score 3, diepte 3) Does it look like a neti pot? I’m just some white guy who used one of those like 20 years ago. Lol
[19rsl2dvldrgg] (score 3, diepte 4) Yeah kind of but made out of brown clay.
[19rsb78pgxhz7] (score 3, diepte 2) Yeah, It’s for praying
[19rsy7ph8qlvo] (score 3, diepte 2) You think I wash my ass in the truckers lounge bathroom?
[19rs8a2ugtvlt] (score 3, diepte 0) If they fucking clean their ass with the water bottle, please throw them away. They think the whole warehouse is garbage can. Throwing garbage on the floor when their is garage can right next to them. They are just dirty. And very good joke for the LA!!
[19rsoa9ed466a] (score 3, diepte 3) Most likely Atheist making comments seeing how much they hate religion, especially Christians and Jews.
[19rsl8pl2nqrn] (score 3, diepte 4) I wish I was lying. We've had a PA who is a convicted sex offender running a pick floor for years now. Every time I see him, I get intrusive thoughts about how I'd like to fuck him up.

Ship Dock at my building has cycled through convicts as well. Convicted murderers, specifically.
[19rsrp1mmw7r6] (score 3, diepte 1) Bathroom sinks aren’t designed or installed for washing feet. To get a foot into a sink, a person has to twist and balance in an awkward position, which is sketchy, and it often ends up with water all over the floor. If someone slips or falls, they could be injured or damage the sink. The company should install foot-washing basins so employees can wash their feet safely. It seems the current expectation is that Muslim employees can just use handwashing sinks, even though companies are already expected to accommodate religious practices like prayer by providing prayer rooms.
[19rsg0xtfieki] (score 3, diepte 5) Whatever you say, buddy.
[19rsf0zy1ooxu] (score 3, diepte 2) I would just be like WTF? And shrug it off, but I appreciate your attempt at an analogy (I’m not one of the crackers who has problems with foot washing and religious/ethnic clothing)
[19rshhh54sapu] (score 3, diepte 0) There's a pic on this sub of somebody washing their feet in the sink. **In the fucking breakroom.**
[19rsw10vlnolc] (score 3, diepte 1) Lol what
[19rtc8fgwnosi] (score 3, diepte 1) ![gif](giphy|y2i2oqWgzh5ioRp4Qa)
[19rs7176mnm10] (score 2, diepte 3) Would it be better if they did it with trucker hats or beanies?
[19rs7fxi5ugqs] (score 2, diepte 4) And its the fact that they have an accommodating place for doing this they shouldn't be doing it in the bathrooms
[19rs8rjyegda9] (score 2, diepte 5) True, people with trucker hats are probably more likely to smear their shit on the walls or not wash their hands after poorly wiping their ass with one ply toilet paper.

Not something truly disgusting like washing their feet in a sink
[19rsiy43whe0w] (score 2, diepte 1) 🤣🤣🤣
[19rsqp3fmsi82] (score 2, diepte 4) Say what you meant. What demographic were you referring to?

What race are you?

Trump supporter?

I'm independent. I dislike Republicans and Democrats equally. They've shown time and time again that hypocrisy is okay as long as their side is the one doing it.
[19rsatiss7dq8] (score 2, diepte 3) Racists are the ones who need to grow up
(110 reacties met lagere score weggelaten)

