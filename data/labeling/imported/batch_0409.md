# Label-batch batch_0409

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
Schrijf het resultaat naar `batch_0409.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(8 threads: 6cpyso, qvvqkc, 189spb3, 1cv54bf, 1sqjtvd, i82kxd, sbqozb, ssc7iv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 6cpyso ===
SUBREDDIT: r/starbucks
DATUM: 2017-05-22  SCORE: 14  REACTIES: 30
TITEL: [Grande rant] MY FEET HURT DAMNIT
POST (source_id=post):
For some unknown frikken reason, our DM told my manager to take away the mats from in front of the cold bar and warming station and give them to another store. Our cold bar is also in our drive thru area so we're spending a whole bunch of time on the hard floor and I'm REALLY noticing how it affects my feet/legs/back. I'm in pain. Dear god we are all in pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dhwigpv] (score 23, diepte 0) Fairly certain they're not allowed to do that.
[dhwikl8] (score 7, diepte 1) They can if the floor is easy to clean and everyone is required/made to get non slips. My store hasn't had mats in 2-3 years.
[dhwjgxy] (score 3, diepte 2) Damn, that sucks! Maybe it's the policy of the store our cafe is in (licensed) but we're required to have them. They went missing for a few days a few weeks back and I made a stink about it because I have several herniated disks in my back and those mats help a lot. Our store director found them and apologized profusely, which was weird because he's usually a sarcastic dick (which I love about him lol) and when I pointed out the attitude change he told me they would get into trouble if corporate found out.
[dhwjen1] (score 3, diepte 0) Your store had mats???
[dhwmoww] (score 3, diepte 1 OP) Does yours not?!!!! You should have thick black mats behind the counter, they help cushion your feet and stuff.
[dhxahxi] (score 2, diepte 1) You could actually has a good reason to file for workman's comp if this is turning into a serious issue. Especially if you develop bursitis in your ankles or other joint problems. This affects your lower back as well.
[dhwpemf] (score 2, diepte 0) Most stores in my old district only had them in a few high traffic areas and the rest were removed. They didn't get cleaned properly/enough and became a hot spot for fly larvae.
[dhyydtj] (score 2, diepte 0) Let me just say that Starbucks spent a truck load of money getting mighty mats in the stores for the partners. I'm almost positive that if you think your DM gave the order, shoot your RM an email and give partner recourses a call. Your health and safety at your job is paramount and your management probably doesn't understand what mats do. They're supposed to be there!
[dhz2qvs] (score 2, diepte 0) #northstar #supportme
[dhwmqoo] (score 1, diepte 2 OP) The floor is easy to clean but we don't have non slips. I have to walk like a penguin everywhere and we're all in pain from it.
[dhwmvt1] (score 1, diepte 2) Lmao not at mine either. Even after multiple people have taken nasty falls.
[dhwvdvb] (score 1, diepte 2) We do not. What? I'll ask about it! There's been like 5 milk spills since I've been working and it's only been a month. Sooo slippery here.
[dhwrltm] (score 1, diepte 1 OP) We have most of our mats still, they just took two away for some random reason.
[dhwx9ty] (score 1, diepte 0) You gotta get you some inserts for your shooooes.

 It will help immensely. You'll want to get some super heavy duty insoles if you do peak DTO a lot because standing in one spot is killer no matter what.
[dhx1dpg] (score 1, diepte 1) Any recommendations for inserts?
[dhx1yyo] (score 1, diepte 2) http://www.theinsolestore.com/insole-guide

I would just read through that to see which kind would suit you the best. I have a pair that's for major support on the arch as I have high arches and that's where my foot pain was coming from.
[dhx2fxv] (score 1, diepte 3) Thanks, I'll check it out. I have pretty pronounced arches too so that might work well for me.
[dhx2ii7] (score 1, diepte 4) Yeah, I noticed a HUGE difference and my feet feel soo much better.
[dhyi7rw] (score 1, diepte 4) They're a bit expensive but at some Walgreen's they have a machine that tests and matches your feet to insoles. I believe they're dr. Scholl's. They last long and have helped a lot. 

Also, find shoes with thick and cushiony bottoms. I have a pair of slip on boot things with about 2 inches of cushioning that keeps the pain from an 8 hour shift to a minimum.
[dhx3qzv] (score 1, diepte 3 OP) This was super helpful, thank you.
[dhxh71l] (score 1, diepte 2) If you have a Walking Company store near you, they have a machine that fits you for orthotics. I believe they carry a few styles of non-slip shoes too, and all their shoes are really supportive.
[dhx12km] (score 1, diepte 0) Get inserts for your shoes (if you can get the expensive podiatrist-made hard plastic custom ones even better) and have 2-3 pairs of *different* (as in not 3 identical pairs) shoes to cycle through. 

I catered for 5 years before Starbucks (read: many 12+ hour days on gravel and concrete schlepping shit) and once you build the muscles in your feet and legs that come with standing all day (takes about 2-3 weeks), the shoe thing works amazingly.
[dhx3qi4] (score 1, diepte 1 OP) Hmm.. good idea! I've always thought about getting inserts and I think this might actually push me to do it, plus I'm pretty sure we get it covered with our benefits??
[dhx79e3] (score 1, diepte 2) No clue; I'm still under my parent's health insurance.
[dhx8sfk] (score 1, diepte 0) we used to have 7 mats behind in our store. one in front of each cafe reg, one in front of each espresso machine, one on cold bar and one on drive thru, and one in BOH where our sink is for dishes. our DM fought with our SM saying we had too many, so we cut down to four behind the bar and the on in BOH. our SM tried to make us get rid of the one in BOH because she claimed it wasn't necessary. me and two other baristas (who are often caught in the back for 2 hours just doing dishes and such argued for three days so we could keep it. we won this battle.) 

our DM is still pushing for us to get rid of more mats so that we're down to 3. even though he doesn't understand how much we need them with all of the baristas in our store without non-slips. -_-
[dhxaugn] (score 1, diepte 1 OP) literally nobody in our store has non slips and our DM made us get rid of the mats in the crucial areas of the store. It makes no sense.
[dhyact7] (score 1, diepte 0) Why would a DM take used mats from one store and give them to another store when you can order them and have them in a week from the warehouse/roasting plant order?  That makes no sense. 

I'm not questioning you OP...it just seems like extra work dragging mats from store to store.
[dhyioxd] (score 1, diepte 1 OP) I KNOW. That's why it doesn't make sense!!! I asked why all of a sudden some of our mats were gone and my SM told me that our DM told her to take them to some other store??
[dhylybe] (score 1, diepte 2) Just ask your SM to order more mats
[dhymat9] (score 1, diepte 3 OP) I hiiiiiiighly doubt he'd actually do it.

=== THREAD qvvqkc ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-11-17  SCORE: 10  REACTIES: 30
TITEL: Anyone got Tips & Tricks for feet pain and lower back pain as Packer?
POST (source_id=post):
It’s my third day, and while being a packer is not hard at all, I’m a bit fat and by the third period my feet and back are killing me. I haven’t worked in a warehouse in a while so I’m unsure if there’s a thing to help for this.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hkyzas8] (score 15, diepte 0) Good shoes. Memory foam insoles. Ibuprofen for inflammation. Drink a ton of water. Make sure you stretch every hour or so. Compression socks. 

It's tough. By day four your body is shooting middle fingers at you. Make sure you rest on your days off.
[hl03gi5] (score 6, diepte 0) Double socks and remember to loosen your laces to accommodate
[hkzo54e] (score 4, diepte 0) Compression socks (Dr. Motion is a good inexpensive brand), good insoles, ibuprofen. If your feet are swelling, don't use heat. Ice them down. When I first started I ended up going to AmCare a couple of times and they gave me ice packs for 25 minutes, helped a lot. By about a month in my feet could tolerate standing all day.
[hkz06tj] (score 3, diepte 0) Zappos.com/amazonsafety

You get $110. Nautilus and the Timberland inserts.
[hkz9uc8] (score 3, diepte 0) I’ve been picking for 3 weeks now and as a fellow large person, I feel your pain. But I recently bought a pair of Dr. Scholl’s heavy duty orthotics that are designed for people over 200 pounds. They’re pretty good for reducing pain to your back and feet. Also drinking plenty of water throughout the day helps immensely.
[hkzyhzy] (score 3, diepte 0) Compression socks and electrolytes
[hl1541i] (score 3, diepte 1) Lions Manes helps a shtload
[hkz2je5] (score 2, diepte 1) Regularly taking ibuprofen is quite bad for you.
[hkz2myn] (score 2, diepte 2) I didn't say to regularly take it. But taking it for inflammation is perfectly fine.
[hkz391j] (score 2, diepte 2) You get $110 plus 10%. At my fc you get the voucher twice a year.
[hkz1bjc] (score 2, diepte 0) Every associate should get it twice a year. I've been in like 4 warehouses. Your AM just might not know about it.
[hkz1mzr] (score 2, diepte 2) Hells yeah!  You first login with your personal Amazon shopping login, then it asks for your ID (work login). Then you just shop. Read the reviews,  some shoes suck.
[hkz2s6q] (score 2, diepte 0) Don't lean on the station while packing boxes. That used to kill my back when I first started. Getting good insoles for the shoes has helped me too, but I am very skinny.  I don't know how much that would help a bigger person.  On the plus side, I've personally seen people lose a lot of weight with all the activity done packing which would help too.
[hkzjbmq] (score 2, diepte 0) Get a back brace, takes the strain off of your back even just standing it will make a difference. I’ve had one since my second day, and if I don’t wear it for even a 1/3 of a shift I can definitely feel it and will be like “oh shit my back brace”

Helped me a lot since I started
[hl0murd] (score 2, diepte 0) Eat more anti inflammatory foods, like blueberries, bananas, avocados
[hl1q4kb] (score 2, diepte 0) Lift with your legs and not your back. Try to keep your back straight as possible the whole shift, you’ll notice a difference. Don’t bend down to grab items from the chutes or totes, just squat. After the 2nd or 3rd week your body will adapt to all the standing.
[hkz03fu] (score 1, diepte 1 OP) Any recommendations on the shoes? Imma look into compression socks, that sounds interesting.  


And yeah, Today at third quarter I had to leave an hour earlier cause my feet just gave out. I'm hoping tomorrow is a bit better xD
[hl00n1b] (score 1, diepte 2) Every post asking about shoes always got recommended adidas ultraboosts. I took the plunge and they are 100% with the investment
[hl28d2o] (score 1, diepte 2) I dropped 150 on Hoka Bondi shoes. Bought some memory foam insoles at Walmart. Those shoes are like walking on clouds
[hl0fqm6] (score 1, diepte 1) What do compression socks do
[hl0iyoz] (score 1, diepte 2) They help with the feet and leg pain
[hl0jaxl] (score 1, diepte 3) If it helps out with mostly specifically feet 🦶 then I’ll look into it sounds promising
[hkz0iiu] (score 1, diepte 1 OP) I thought they'd only vouch you if you needed them, they never mentioned nothing to Packers about it.
[hkz3b6t] (score 1, diepte 3 OP) I'm looking into it rn, I just got stuck cause Idk what my foot width is, first time ever been asked this hahaa.
[hkz1fh0] (score 1, diepte 1 OP) Ohhhhh didn't know that, lemme get some rn xD thanks for the tip!
[hkz1pje] (score 1, diepte 3 OP) I'll look into your recommendation, thanks again bud!
[hkz38zr] (score 1, diepte 1 OP) I mean, I'm only fat in my gut HAHAHA, but yeah, I'm 5'11 and the stations being short fk me hard, but I got insoles yesterday and my back didn't seem to scream that much, I guess I might need some better shoes cause I don't really have good working shoes.  


As far as weight loss, I'm around 280 on a fat day, I was looking forward to slim down a tiny but working the warehouse, but the amount of activity to me seems little imo.
[hkz9zfa] (score 1, diepte 1 OP) Do you feel a large difference with the water intake? i try ro hold back bc I don’t wanna be walking to the bathroom all night long.
[hl2x34d] (score 1, diepte 0) I was like this until after my first month. Then I felt normal again. I wear super cushiony socks and stretch often. I also took acetaminophen, but I no longer need it.

=== THREAD 189spb3 ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-12-03  SCORE: 3  REACTIES: 30
TITEL: My feet!
POST (source_id=post):
I have worked at Amazon (stow) on and off for 5ish years and somehow my feet STILL hurt. I’ve tried so many things! Does anyone have a miracle cure for standing 10+ hours without pain?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kbt5yea] (score 9, diepte 0) Good shoes, good insoles, and keep moving. It can also help to alternate which foot is bearing your weight if you’re in an area that requires you to stand in one place. Stretching can also help alleviate some pain. I will occasionally squat down but on my tip toes so that I am able to stretch out the muscles and whatnot on the soles of my feet and when alternating which foot I’m standing on, I will give the resting foot a good shake. No science that I’m aware of in the last tip but it makes me feel better.
[kbt5ztw] (score 8, diepte 1 OP) Yeah but I don’t think taking those everyday is good for you. I haven’t tried compression socks, do they work?
[kbt3b7s] (score 6, diepte 0) Quitting
[kbuipdz] (score 5, diepte 2) It’s not good for you. Over the counter pain meds wreck your kidneys and liver over time.
[kbt86j3] (score 5, diepte 0) I wish I knew! They're agony sometimes! 😂
[kbuik5a] (score 3, diepte 1) It’s not safe and a pa isn’t a doctor.
[kbt4tvi] (score 2, diepte 0) My PA told me to try tylenol and ibuprofen together (it's safe) and I noticed a huge difference. I also wear compression socks for the first half of the shift too.
[kbvoler] (score 2, diepte 2) They help with swelling and circulation but I can only wear them for half of the shift, after that I take them off so my feet can breathe
[kbtidna] (score 2, diepte 1 OP) Yes I’ve tried many different types of shoes and insoles that help a little but ultimately after being on my feet that long, I can barely walk outta the building
[kbu8lmd] (score 2, diepte 2) Yeah then you need to see a doctor.
[kbvar31] (score 2, diepte 1 OP) ?
[kbvemak] (score 2, diepte 2) It is an antidepressant but it's also used for chronic pain and nerve pain. It didn't do anything for my depression but I stay on it for the pain relief. It's very likely this medication saved my job because my foot pain was that bad. Sometimes it felt like little knives were stabbing me in the bottom of my feet or I felt like I was just walking on my bare skeleton with no padding underneath. It was horrible.
[kbw9cc3] (score 2, diepte 3 OP) I definitely relate to the bare skeleton comment
[kbwrg2g] (score 2, diepte 0) Been at a DS over 3 yrs...tried a few things...talked to many people...etc..this absolutely worked for me...a total 180 from what I used to feel...

Safety shoes - get them 1/2 bigger than what you normally wear. Doing research...getting 1/2 is what should be done when ordering safety shoes...don't need "wider"...don't get heavy shoes...get the sneaker versions...

Socks - no need to wear multiple socks...get compression socks. Tall ones that cover whole calf...go all the way up to your knee. I have Dr Scholls....they come gray or black. Get a 3 pack for about $20...

When I am home and when sleeping...don't have any socks on...relax...

Pain medication only masks the issue...find what works to resolve issue...good luck!!!
[kbt2re9] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[kbt43uh] (score 1, diepte 1) at that point fr
[kbtj3ku] (score 1, diepte 1) Definitely the best remedy, lol. I've been fighting foot pain for over a year and tried many suggestions.  From compression socks, insoles, moleskin, switching shoes, soaking in epsom, nothing works, other than just staying off them.
[kbt6rxe] (score 1, diepte 2) When I tried I was feeling nerve pain in my feet :( but most people don’t
[kbvobgh] (score 1, diepte 2) It is safe to take them together but I didn't say it was a long term solution. I was just giving a suggestion to the OP when the pain is unbearable.
[kbt9d0y] (score 1, diepte 0) Lots of things like comfortable shoes, hydrate, stretch, and using a message ball, hell even a full message.
[kbu4lst] (score 1, diepte 0) Good shoes, insoles, grab some compression socks, and utilize their supply of ibuprofen/advil from the machines
[kbu6lq6] (score 1, diepte 0) A new job. It'a the amount you walking combined with the warehouse floor and nothing you do will change the pain significantly.
[kbuggfj] (score 1, diepte 0) Kratom
[kbuur7w] (score 1, diepte 0) You probably won't like this suggestion but I've also been with Amazon over 5 years and still deal with foot pain. I deal with chronic pain all over, but my feet were the worst. I went on Cymbalta. It dropped my foot pain from a 7 to like a 3-4.
[kbvao0l] (score 1, diepte 1 OP) What is that?
[kbw47jf] (score 1, diepte 0) 2 pairs of socks and doctor Scholls soles and buy a normal pair of steel toe shoes or boots those composite toe shits they give you are painful by design
[kbw966w] (score 1, diepte 1 OP) Yeah I got the steel toe shoes they made us get and they were so much worse haha
[kbw9e5z] (score 1, diepte 2) They made you get composite toe plastic through zapppos not steel
[kbw9mki] (score 1, diepte 3 OP) Wait they are only plastic! I didn’t know that
[kbw9pan] (score 1, diepte 4) Yea it's like a hard ass plastic with no padding

=== THREAD 1cv54bf ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-05-18  SCORE: 1  REACTIES: 30
TITEL: Best insoles? My feet has been killing me I haven’t had a factory job in 3 weeks due to internships. Only here for 6 months don’t wanna spend a lot 
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l4n4zyp] (score 4, diepte 0) You should be able to get the free insoles they just gave all Amazon employees. Go to the Zappos site and see if your warehouse got free insoles.
[l4nbvty] (score 4, diepte 0) “Don’t want to spend a lot”
What are your feet worth? Assuming you’ll use them the rest of your life.
[l4oh1iv] (score 2, diepte 11) Lol, I didn't, try again homie. 🤣
[l4pbgm1] (score 2, diepte 12) WILL YOU TWO JUST STOP ARGUING???!!! 😄
[le04hwe] (score 2, diepte 2) I mean, it is always good to have a free insoles from Amazon FC budget especially it is at this price. But I would say this price can give you a decent custom insoles with personalized arch support like this: https://sprinsole.com/. They have etsy and amazon store as well. Tried once and pretty good product
[l4ng9z3] (score 2, diepte 0) DO NOT GET THE FREE ONES!
[l4oh25r] (score 2, diepte 0) At the end of the day. These insoles SUCK! DON'T GER THEM!
[l4n1kqv] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l4n56ff] (score 1, diepte 1) https://preview.redd.it/gep593p7p81d1.jpeg?width=1290&format=pjpg&auto=webp&s=b402e5a5db5dfc4d845661db4d4a465334912089
[l4ogfvi] (score 1, diepte 8) You're worried about Karma 😂.
[le04oez] (score 1, diepte 4) yeah, they are just okay. But with this price I can even get a custom insoles already [https://sprinsole.com/](https://sprinsole.com/)
[l4ow7eo] (score 1, diepte 3) I have to agree them things hurt bad!
[l51c229] (score 1, diepte 5) Naw these things had my toes scrunched up to point I couldn’t barely walk! Once I took them out the shoes felt way more comfortable. Tried them in my regular shoes and they definitely a pain! Frfr
[le1gtsy] (score 1, diepte 3) Amazon Aetna paid for my custom orthotics. The truth is those insoles Amazon paid for are still in its shipping box by my front door unopened. I wrote this two months ago, so they’ve sat there for almost three months. I suppose I should finally get around to opening the box.
[l4n6q6n] (score 1, diepte 0) Get 2 pairs. One of those cheap ones, and then get the Dr. scholls "float on air." I usually walk 10+ miles without pain
[l4n7en8] (score 1, diepte 0) Dr scholls memory foam insoles!!!

https://preview.redd.it/t5t9sr1yr81d1.png?width=367&format=png&auto=webp&s=ce607accfa565580d67bec781cf80db422180ab9
[le05359] (score 1, diepte 1) memory foam might provide comfort in near-term by surrounding your feet well. But in the long-term, it is not supporting your arch enough, and you will feel hurt if standing all day long. Tried some affordable custom insoles, pretty good experience
[l4nl18e] (score 1, diepte 1 OP) The same place where u get supplies/ box cutter?
[l5avpk2] (score 1, diepte 2) The facility has only one spot for Insoles.  It is nearby with the medication vending machine.
[l4nkmci] (score 1, diepte 0) Custom ones lol expensive but worth it 

Or on orthofeet those are pretty comfy
[l4nomtr] (score 1, diepte 0) Dr Scholl Work Insoles. Life changing for my feet. Those alongside compression socks.
[l4nxs0l] (score 1, diepte 0) I ended up taking the insoles out of a pair of Nike Pegasus running shoes and put em in my boots, only way I could do 20+ miles a day over peak running corrugate
[l4q4vwk] (score 1, diepte 0) I like the free ones they offer myself. Better than nothing for sure! Just trying them out in new boots though so maybe I’ll change my mind.
[l4tekkq] (score 1, diepte 0) Go to safety and ask for a pair
[l4nihds] (score 0, diepte 3) A bit more explanation would be nice.

I got them and they're okay.
[l4nssbm] (score 0, diepte 5) Yeah, everyone's feet are different. What's good for one isn't for everyone. That doesn't make these insoles bad. If they're bad quality, that's different.
[l4oy4nx] (score 0, diepte 4) Yes! Someone else with sense!
[l4n8v4l] (score 0, diepte 0) The warehouse has MegaComfort Insoles which you can try it out at the vending machine.  Or purchase Dr. Scholl's Insoles from Amazon, Walmart, and other pharmacies.  Actually, there are shoes in the market which would help out but they are quite expensive.  Amazon only allows employees to wear safety shoes.  You would have not any luck bring shoes from other vendors.
[l4ofsk4] (score -1, diepte 7) You didn't have to tell me, I already could tell from my karma that I don't a shit about. Stay mad.
[l4ogml2] (score -1, diepte 9) It's just funny how you had to announce to the whole world you down voted me. But thanks for the two seconds of entertainment.
[l4ogtwa] (score -1, diepte 10) You down voted me. Thanks for your two seconds as well.
[l4nimbm] (score -2, diepte 4) They literally hurt! Don't get these.
[l4oc8qa] (score -2, diepte 6) Down vote for a down vote 😡.
[l4ngdn6] (score -3, diepte 2) DO NOT GET THESE!!

=== THREAD 1sqjtvd ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-04-20  SCORE: 0  REACTIES: 30
TITEL: Feet is falling off the bone 🦴
POST (source_id=post):
Amazon needs to do away with the Safety Shoes. A few ppl get injured and they want to punish everyone with these shoes from hell. My feet been hurting since they first implemented safety shoes. I’m just gonna go back to wearing my regular sketchers

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oh8erkf] (score 9, diepte 0) If you count the people saved from injury because they were wearing safety shoes when something heavy fell on them, or a pallet jack rolled over, it makes a lot more sense. No one hears about those.

You have unlimited returns with Zappos, as long as the shoes are unworn.

Narrow down to three or four shoes, size up at least half a size and go wide if your pain areas are the big toe joint or little toe. Compare the weights and always go for lighter shoe options.

Get a pair, try them on in the house and _really_ walk around. If you feel the least discomfort return them. Don't assume it'll get better. Some parts break in but the composite toe box isn't flexible.

Exchange for the next pair of the group you narrowed down to. Rinse and repeat. You'll have each next pair in two or three days.

You're desperate so don't be concerned about style or care that they look like clown shoes. The only time I even notice people's shoes is when climbing stairs behind them. No one cares or will be judging, even if you hate the ones you end up with.
[oh8pm74] (score 7, diepte 0) nah if i didn’t have safety shows all my toes would be disfigured
[oh8uip4] (score 6, diepte 0) Having the right shoe width is ultra important with safety shoes because they're built so sturdily, they're going to pinch you hard if the size is wrong.  

So here's what you do, get an EE (wide) or an EEE (ultra wide) shoe.  Get a half size larger than you wear with regular shoes.  Insert TWO soft bouncey insoles.  I use two Dr Scholl's gel insoles.  

Reebok makes a great EEE safety shoe if your shoes are hurting you.

MAKE SURE YOU HAVE THE SIZE RIGHT!  It's vital with a safety shoe much moreso than regular shoes.

  
I originally was wearing the Airwalks in my regular size.  I didn't know my feet were wide, but they stopped hurting when I bought wide shoes and added insoles.
[oh89u7j] (score 5, diepte 0) Buy better shoes bro there like so many on zappos you might have just gotten a bad style
[oh8rx6b] (score 5, diepte 0) Amazon does not have a choice in the matter. OSHA requires safety shoes to be used. 

https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.136#:~:text=1910.136%20is%20a%20standard%20in%20the%20Occupational,footwear%20will%20protect%20against%20an%20electrical%20hazard

There are over a hundred choices in safety shoes that Amazon pays for annually. Plus they provide insoles for free. 

If you are unable or unwilling to find a pair that works then you should probably find a job that does not have a safety shoes requirement.
[oh8te7u] (score 5, diepte 0) My feet would've been destroyed by now if it weren't for the Safety Shoes program.
[oh8kode] (score 4, diepte 0) Yeah I’d be down a few toes if it wasn’t for the safety shoes, so I’ll keep wearing them lol. I wear airwalks with airplus ultra work insoles. Usually walk around 30k steps a day and my feet haven’t been sore in years.
[oh9512l] (score 3, diepte 0) Buy shoes on Zappos that list lightest weight, half size up and wide.  Being on your feet long hours will cause your feet to swell.  If you are wearing safety shoes regular size shoe that are not wide and your feet swell then your feet and toes will be tight in the shoe and rub the sides and toes and throb as you stand and move doing your job.
[oh99dzh] (score 3, diepte 0) As much as the safety shoes hurt like a bitch to break in, they’ve actually saved my feet quite a few times. All it takes is one heavy item falling on your foot 😭
[ohad0nx] (score 3, diepte 0) Get better shoes then.  

Amazon gives you a $110 credit for shoes that are 15-35% off. Don't get the shitty $30 shoes from a company you've never heard of, get the $120 work boots from an actual workboot/work shoe manufacturer. 

You stand on your feet for 10+ hours a day, don't skimp on your shoes.  You wouldn't wear football cleats to play basketball... Why would you wear shoes made by an athletic or hiking boot company to work?
[ohag4gc] (score 2, diepte 2) Yep, they have a few models on there
[ohbesss] (score 2, diepte 2) You want a whole ass warehouse to forgo a safety policy in place to protect hundreds if not thousands of workers from being maimed all because your feet hurt. 

Typical.
[oh8z1be] (score 2, diepte 1) Yea, same.
[oh907o7] (score 2, diepte 0) caterpillar there the most comfortable steal toe shoes you can get. around a 100 but those cheap ones left blisters all over my feet walking all day
[oh90opa] (score 2, diepte 0) You can get an accomodation. A few people at my site have those.
[oh9a5sw] (score 2, diepte 0) I work in the Data Centers and construction space. These shoes are s god send. Brooks shoes online has a great selector tool for helping people find out their shoe size.


Wait till you hear about Man Down Alarms.... You sit/stand/squat/lay down too long, a security officer is dispatched to make sure you aren't having a medical emergency.

The amount of times they almost gave me one is astounding...
[oh87b7q] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[oha1qao] (score 1, diepte 1) Y’all love this horrible company for some reason. When you first start at Amazon you figure I have to wear my safety shoes to the first day. If they don’t work out then you are shit out of luck. You can’t return them. Unlimited returns means nothing to a new hire. Plus you have no idea if something works  on your house carpet. You’re a moron actually
[ohsi2mh] (score 1, diepte 1) Lol its not about other ppl caring about ur shoes look its about caring how ur own shoes look
[ohag0h5] (score 1, diepte 1 OP) Thank you, i will look into it. Do I find airwalks on Zappos
[ohagn5c] (score 1, diepte 1 OP) Typical
[ohc7d5i] (score 1, diepte 3 OP) Ummmm yes exactly. 🙄 stfu
[ohsigr3] (score 1, diepte 3) Lol or ppl could just be more careful
[oha157r] (score 1, diepte 1) What does a hundred choices matter when you get to pick one pair? You are quite literally a boot licker. Amazon is not there to help you or even really listen to you at all.
[ohaecps] (score 1, diepte 1 OP) Really ?? How so? I don’t remember being in this much pain prior to safety shoes
[ohafkah] (score 1, diepte 1 OP) I currently am wearing the timberland pro boots. When I first got them over a year ago ( if I’m being honest) they felt great. I was surprised that those shoes were some comfortable after trying others. But now that I’m doing traditional pick for the first time the pain is unbearable at times
[oh99cka] (score 1, diepte 0) Welcome to the real world.
[ohafrgx] (score 1, diepte 1 OP) Um is there any other world?
[oh9bbeg] (score 1, diepte 0) > A few ppl get injured and they want to punish everyone with these shoes from hell.

It’s not about punishment.

Take it from amazons point of view, a foot injury caused by some type of impact is going to cost $30k or more on average.

Sure, there’s probably a small percentage of people for who there is no Zappos or other safety shoe that will work, but those people are free to quit and Amazon can hire someone else.
[oh9k3yt] (score 1, diepte 0) Skill issue dude I have 3 pairs of safety shoes that are actually really comfortable
[oh9v1nn] (score 1, diepte 0) Something other than the fact that they are safety shoes is the problem.
[ohshwvz] (score 1, diepte 0) I agree, shoes are too heavy to be walking on concrete for 10 hours. Id rather wear my own shoes
[ohsi9db] (score 0, diepte 1) Sounds like u gotta be more careful safety shoes saving ur ass lol
[oh8q23a] (score 0, diepte 0) Get a different job
[oh922p4] (score 0, diepte 0) Or the cheap ass helmets that they get like literally I've worked for much smaller companies that have actually secured helmets like make me pay for something that's actually good instead of giving me some trash like that
[oh92j7a] (score 0, diepte 0) I agree these safety shoes no matter the style size brand width insole and that herk jerk these people talking, my feet fucking hurt.  I didn't have problems with my feet before they implemented these safety shoes. And I have tried them all and spent my own money in addition to the zappos credit. From RedWings, to keen , to reebok,  to off brand, to Wolverine,  to sketchers , kuru, new balance, Irish setters, and more that I cant even remember the names. I've purchased cheap shoes and expensive ones. I usually use 3 insoles for cushion. The Amazon credit insoles suck and don't come in EE or EEE. Most of the time zappos doesn't have the shoe in a wide , 2x wide or 3xwide. I would love to be able to go back to my Brooks Glycerin regular tennis shoes and stop having foot pain. But no , idiots , they ruin it for everyone.  I've had an idiot run my foot over with pallet Jack's and carts in both regular shoes and safety shoes. It hurts the fucking same. I do love being able to kick the crappy nicart with the safety toe tho 🙃.

=== THREAD i82kxd ===
SUBREDDIT: r/AmazonFC
DATUM: 2020-08-11  SCORE: 8  REACTIES: 30
TITEL: Is level 11 foot pain normal?
POST (source_id=post):
I'm almost done with my second week and my feet hurt so much I limp out of work each day. Nothing else hurts. I'm fairly strong and can lift boxes. My feet just ache. So, so much. I take 4 to 6 ibuprofen throughout my shift. Is this normal for Amazon employees?

I have been wearing Asics sneakers with spenco insoles. I am going to trade them out for some powersteps though and see if that helps. I use a pain relief lotion after taking a shower when I get home. I also elevate my feet and I have like some sort of foot roller thing that I use.

Does anyone have any other suggestions or a motivational speech lol? Someone suggested seeing a podiatrist and I guess that's next on my list if these next insoles don't work.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g15odm3] (score 14, diepte 0) Yeah that's not normal, I mean some foot pain is but not an 11. Its possible you may need orthotics, as not all insoles are created equal.

That said please be careful taking ibuprofen. I say it a lot on this sub - it can cause stomach ulcers, especially if not taken with food. I would say for now alternate between ibuprofen and tylenol, but get your feet looked at soon so you aren't reliant on OTC painkillers
[g164pay] (score 8, diepte 0) It’s been a year, and I’ll get foot pain sometimes. Nothing like my first month though. 

I hate standing, my feet hurt worse when I’m standing at a desk and can’t move, then when I’m moving around. Here’s what helped me: 


#1 good shoes

#2 Insoles will save your life 

#3 don’t hurt yourself- this job isn’t worth destroying your feet or body over

#4 Drink a lot of water. I’ve noticed when I don’t drink a lot, my body will feel like shit- this is because of dehydration. Remember, water helps your cells, muscles and tissues stay hydrated. It’s the oil to your body. Without it, imagine your car without engine oil. 

#5 Rub your feet, soak them, Get a foot roller, and if they’re Callused bad (sand then with a foot sander) Also, O’Keefe’s foot cream helps a lot keeps your feet nice and soft-
[g15oji6] (score 5, diepte 0) oh i remember when i used to limp after every shift. I would like to say you will get used to it but that isnt reality. i would say give it like 3 months and if you're still limping then maybe re-evaluate this job because this job isnt for everyone. hell ive been here for 10 months and my feet hurt and are sore every day at work. fuckin you'll get used to it my ass. but i just power through it but i have thought about resigning soon because its getting to the point where my feet quickly become sore and painful when standing for awhile at home either cooking or cleaning on my days off and seeing that met is gonna be infinite where i work I dont think imma last long enough. somehow i lasted through last peak but shit 12 hours for the rest of the year and soon 5 days a week oh god
[g15tuoa] (score 4, diepte 0) I never limped out until they made me water spider 6 days in a row. I really don’t know how I managed to walk out that last day. If I’m stowing I’m fine but walking 3 miles a day while pulling 200lb cages fucked my feet up.
[g168dyw] (score 4, diepte 1) i am three weeks in.  i have done water spider 95% of the time.  i don't know why they stuck me on water spider and have not put me anywhere else yet.  i am averaging 6-10 miles per day.  the only thing saving me is that i was a runner before i started doing this.  my feet are sore but i recover by the next day.

it is total bullshit that i have been water spidering for 3 friggin weeks with no other training and i am a white badge new hire.
[g161tky] (score 3, diepte 2) Usually we switch after lunch, but they never switched me so just 10 hours everyday for 6 days until I was like “ I can’t water spider today my feet are literally numb”
[g164so7] (score 3, diepte 0) I would suggest you follow through with seeing a podiatrist, and see what they suggest.  At least they might be able to rule some things out.

I have had custom orthotics from my podiatrist (just saw him today to get them re-furbished in fact) and I also wear knee-high compression socks on every single shift and my feet still hurt when my shifts are over (and I've been working at Amazon for a year). Some sneakers are better than others and I do use air-pillow inserts for extra cushioning. Standing and walking on the concrete floors are very unforgiving on my feet. I make a habit of staying off of them as much as I can when I am not at work.
[g16f4bt] (score 3, diepte 0) 100% not normal.

I started out with really sore feet, but I moved up a full size to allow for more foot swell, and feel better than ever.

A sore foot is going to domino effect into the rest of your body... ankles, calves,  knees, thighs, hips, all the way up into your back.  Get it sorted now.
[g17jusu] (score 3, diepte 0) Ultraboost + thorlos 12hr work socks= 100% garanteed to fix foot pain. It's not cheap but it will work for sure
[g19lv0y] (score 2, diepte 1) Thanks! I did order some new shoes and insoles that  I will be able to test out before my next work week. I do plan on seeing a podiatrist if those don't help though.
[g16gt53] (score 2, diepte 0) Your first few weeks are going to be tough, I wasn't the fittest when I started and my first month my legs were dead after every shift, I was on pick in traditional sortable (lots of conveyor belts, lots of walking and a lot of aching) and that was just unpleasant at first. After maybe a month you should get used to it. If you're in that much pain that you need 4 to 6 ibuprofen, maybe see a doctor or foot specialist just to make sure you've not damaged something. 

I once walked so much I got a nice stress fracture on my third metatarsal in my left foot. It didn't just hurt, it fucking hurt. I was on cocodamol for a month because I needed to be on site for that month to get my promotion (I probably would have still got it, but I wanted to be sure I got it). Don't do what I did as my doctor said I could have destroyed my ability to walk by continuing to do my job which involved a lot of walking
[g16kmr1] (score 2, diepte 0) i think you have plantar fasciitis. (sorry spelling)
[g16th5h] (score 2, diepte 0) My feet hurt so bad the first two weeks I had to walk on my tip toes just to stand still. I thought about quitting so many times but I stuck with it and by the third week my feet never hurt again. One day I had to work 4 seperate physically demanding jobs simultaneously because new hires weren't doing there's. My feet were only a little sore. It definitely gets better.
[g17b094] (score 2, diepte 0) Standard insoles that are new I find to be a TON better than aftermarket insoles. I bought a pair of Asics quantum 360 4 and I highly recommend them. They're the most comfortable sneaker, and I've been trying to find the best work sneaker since I started a year ago. But you may need orthotics depending on your feet. You should identify how your hair before buying new sneakers, ie overpronator, neutral, or underpronator (supination). This really made a HUGE difference for me. Especially as I have really weak ankles (thanks Mommy) and if the sneaker doesn't for me perfect then I'm in excruciating pain halfway through my shift. Your sneakers should need absolutely no break in period unless they're leather, which I'd steer far clear of. If you notice your feet when you walk in them trying them on they're not the pair for you. Any mindfulness to your feet becomes amplified the longer you stand on them.
[g19mzt2] (score 2, diepte 1) I will probably schedule an appointment with a podiatrist. Good Insight on the sneakers fit incorrectly. Thank you!
[g181er8] (score 2, diepte 0) I'd go see a doctor to check for tendonitis in your feet and get a recommendation for insole.
[g15p5we] (score 1, diepte 1) Thanks. Maybe I'll just go ahead and schedule a dr. appointment after all.
[g15pg9x] (score 1, diepte 1) I really thought I could handle this. I'm too stubborn to give up. I mean, I broke and re set my own ankle before going to the ER last year!  figured if I could do that I probably have p good pain tolerance. -_-
[g15x6kx] (score 1, diepte 1) I was water spider for outbound ship dock after lunch today. :(
[g1622z2] (score 1, diepte 3) that's awful.  :(
[g1691ok] (score 1, diepte 2) They didn’t even train me to water spider and when I told them they just said oh you’ll learn as you go. One of the main reasons why I’m quitting soon
[g19logn] (score 1, diepte 1) This is good advice!
[g19m3eb] (score 1, diepte 1) I think my biggest problem is ordering shoes in my regular size and I've been wearing those. I just ordered a different kind of shoe that is a half size larger and I'm hoping that helps.
[g19mdev] (score 1, diepte 1) Yeah definitely I think seeing a podiatrist is on the list. And I've heard great things about Brooks sneakers.
[g19mjx5] (score 1, diepte 1) :o I didn't even know walking could cause that. A dr is seeming more and more like the right thing.
[g19mmnr] (score 1, diepte 1) oh maybe so. I am going to schedule an appt with a podiatrist.
[g19mow7] (score 1, diepte 1) Thank you for the motivation!
[g1bnrn3] (score 1, diepte 2) No problem!
[g19n83b] (score 1, diepte 1) I will look into that!
[g19n6gk] (score 1, diepte 1) Yeah, this seems like the next step. Thank you!

=== THREAD sbqozb ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-01-24  SCORE: 8  REACTIES: 30
TITEL: Zappos work shoes/boots
POST (source_id=post):
I got my shoes from Zappos roughly 4 months ago and they still have not stopped hurting my feet. Is there a pair of Zappos that do not hurt your feet? The pair I got hurt literally half through my first shift of the week. I know my feet are going to hurt working roughly 10 to 12 hour shifts no matter what but is there anything that doesn’t start hurting my feet right away?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hu2ucp5] (score 6, diepte 0) Never underestimate the comfort of wearing two pairs of medium thickness socks. I get my Zappos shoes (Keen are best for me) a 1/2 size bigger and always wear two pairs of socks. It is worth a try. It really makes a big difference.
[hu1sqe1] (score 5, diepte 0) timberland pro
[hu1hsxn] (score 3, diepte 0) Try some boots like Keen or Timberland Pro.  Timberlands run small, so go one size up.  If you have to get the "free" amazon ones and sell those to get something different, do it.  Insoles are a huge help also.  Try to find some that cup your heel and have good padding.  You can also buy some cheap ass safety shoes from Walmart, cut out the safety toe, and stick that safety toe inside some good shoes you like, go 1/2 to 1 size up so the safety part fits.
[hu1hu1w] (score 3, diepte 0) Just bite the bullet and buy your own shoes. 
I highly recommend adidas ultraboosts
[hu1nhjk] (score 3, diepte 0) I get 40,000 steps and 10-12 cardio hours each 10 hour shift and since my Zappos shoes kept getting returned for wrong sizes I went to Walmart and bought an $11 pair of memory foam sneakers - no insert needed. My feet did not hurt once for 2 weeks with those shoes. My Zappos I have Rebook sneakers and that was the first time my feet hurt and that was with insole inserts! They left blisters on my heels too ![gif](emote|free_emotes_pack|cry) So I went on Amazon and ordered a $30 pair of steel toe sneakers and no pain. The Zappos were $120 … 😂
[hu1qb50] (score 3, diepte 0) I use the Reebok Work shoes/boots BB4500 Work EH. The red and black ones actually look nice and to me are really comfortable
[hu2vck0] (score 3, diepte 0) I bit the bullet and just paid out of pocket for actual quality work boots, they are comfortable and will likely last a lot longer than any zappos options
[hu3h7l0] (score 3, diepte 0) Bought Timberland Bosshogg boots, and Sketchers boots but both killed my feet. Bought blue Timberland Pro Mids "Day One" model with anti-fatigue and they feel amazing.
[hu1v8d4] (score 2, diepte 1 OP) I would if they paid me enough to do so…. I don’t even pay all my bills with this…
[hu2ljxr] (score 2, diepte 2) You can buy steel toe cap overshoes
[hu2sd2q] (score 2, diepte 1) SAFETY shoes are going to be required network wide here shortly, for example my site is the 25th.
[hu20pv1] (score 2, diepte 2) when my feet have had enough, I wear my skechers memory foam work shoe/slippers

there were days I could barely walk after getting home, but I immediately felt the benefit after switching for a week 

sweaty hot feet were the first thing I felt discomfort with when I got to work, but the skechers took care of that too
[hu2l8tv] (score 2, diepte 2) Here are a few things to help. My feet sweat in the winter but oddly not in summer. Use Carpe. It’s made for feet. Around $14 at Wally World. Then each break change your socks. I have 2 pair of Tim pros now so I swap out shoes at lunch seems to keep the insoles a bit cushionier. Lastly stretch constantly even your feet and drink at least a bottle of water an hour. Will help keep the swelling aching feet normal.
[hu1rrrm] (score 2, diepte 0) Any Dr. Martins are very conferrable but they aren't everyone's style
[hu22o8j] (score 2, diepte 0) My hurts as well. They are the Nautic ones😟. Don’t purchase  Nautilus.
[hu2hbx5] (score 2, diepte 0) Timberland pros are good and I just got the sketchers last week, so far they're good too
[hu2rob7] (score 2, diepte 0) Irish Setter Wingshooters. Thank me later. 💪
[hxlcsqo] (score 2, diepte 2) Oh great anazon is giving me shoes that cuase great pain on my 10 hr shift! I should remember to thank them.
[hu3i46q] (score 2, diepte 0) Dr Scholls inserts + compression socks did it for me
[hu1ey2r] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[hu2haga] (score 1, diepte 1) Ultraboost & NMDs are good but we won’t even be allowed to wear them soon. Safety shoes only
[hu1vk9j] (score 1, diepte 1 OP) The main issue is my feet sweat like crazy which is another thing adding to the foot pain…
[hu204fs] (score 1, diepte 1) What do you do?
[hu21p38] (score 1, diepte 2) I load vendor boxes in trailers for outbound to other Amazon FCs.
[hu4b04c] (score 1, diepte 1) why not look for quality shoes on zappos where they will at least cover $110? people are so stupid
[hu5ycci] (score 1, diepte 2 OP) I am they all have been hurting my feet
[hxr57e3] (score 1, diepte 3) I bought some Keens but they are too heavy for pick. I’m looking for a lighter pair now.
[hu3uj2r] (score 1, diepte 0) I had to pay a little additional but I got some Carhartt ones I love. I've have saved my personal shoes alotta of wear and saved my toes from carts. I typically wear airmax/boots and had burnt through 3 pair before I switched. Keep returning them if they don't fit right. It's free work boots/shoes.
[hu50ctr] (score 0, diepte 1 OP) If my feet didn’t sweat so bad that would be a good idea but if I do that after the first day I will have serious athletes foot and probably wouldn’t make it to the end of the day from wet feet

=== THREAD ssc7iv ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-02-14  SCORE: 110  REACTIES: 30
TITEL: Who ever created Plantar Fasciitis should be ashamed.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hwxjav4] (score 30, diepte 0) Go to the podiatrist and get custom made insoles. It's worth the price to be pain free for the rest of your life. I wasted so much money for tempory relief when I bought shoes made for PF. Wish I would have went to the podiatrist sooner.
[hwwxl6a] (score 20, diepte 0) It's literally the worst pain. I even had 2 kids too. Waking up in pain....going to bed with pain. Literally sitting and they still hurt.
[hwwxu2k] (score 17, diepte 0) I can barely walk in the morning :(
[hwx6cgk] (score 11, diepte 0) Oh god I can just feel that right now..
[hwxh73m] (score 8, diepte 0) I fight with PF off and on and I gotta say, finding the right sole insert has made a huge difference for me. It's not magic, but it's the difference between being sore after work and in the morning,  and not being able to walk from my car into my house after driving home and when I first get up in the morning. If you invest in nothing else for work, get inserts! If you can go to a specialty shoe shop and get help finding the right one, even better. I'ma be sad if mine ever closes...
[hwyxbc6] (score 6, diepte 2) Health benefits will help cover some cost but usually not all of it. Everyone I’ve talked to has spent a minimum of $200 per pair of customs regardless of insurance or not. For that reason I just went with UpStep which is a by mail custom insole service. But still cost me $350 for two pairs. The insoles are well made with a leather type top layer to durability and made with firm foam as correct support beats cushion. Cushion only masks the issue without solving.

While $200 is worth not having pain, it is steep and can be hard for someone on a budget. So I recommend trying Superfeet Green, if you have any shoe allowance left on Zappos it will help cover the cost and they are 1/4 the price of customs. They are pretty good but still not as nice as customs naturally. They also don’t last quite as long with 6 months being about the longest they hold up before the foam starts to break down and no longer provides support.
[hwyxhsz] (score 6, diepte 0) Amazon: "here at Amazon, we care about your health and safety. Good shoes are crucial to being happy so we're making Zappos Safety Shoes mandatory because sit at desks and don't have to walk 12 miles in the shoes with minimal breaks"

AA: "my feet hurt, can I go to amcare or get seen by a doctor?"

Amcare: "here's a Gatorade and banana, go back to work when you're done because you aren't being labor tracked."
[hwxhenj] (score 5, diepte 0) Plantar fibroma is just as bed
[hwyi2bk] (score 5, diepte 2) I think so. My deductible wasn't met yet so I had to pay for them which was $220. Not sure if it's the same everywhere you go.
[hwyc8pj] (score 4, diepte 1) does the benefits cover ti?
[hwyhweh] (score 4, diepte 2) I've had my insoles for about 3 months now. They're made of plastic where the heel is, sounds weird but they work. The Dr said they last about a year. I guess it depends on how often you use them. I only use them for work and Im full time.
[hwxuzb4] (score 4, diepte 0) Look up some physical therapy videos on YouTube. Basic stretching and small  exercises can make the pain go away for the majority of cases. For me, it was like a miracle cure.
[hwz2bl3] (score 3, diepte 3) Aetrex is also a really good insole. They weren’t on the approved list last year, but Zappos will approve them after an “inquiry” (whatever that means, it took a few days).
[hwywbpz] (score 3, diepte 2) It's been long enough that I can't find the exact video, which sucks because the Dr. was very informative. But my personal favorite stretch to do is the second kneeling stretch shown on this website here. But instead of having the ball of my foot touching the floor, I have the whole backside of my feet on the floor and basically sit on the back of my heel.


https://myhealth.alberta.ca/Health/aftercareinformation/pages/conditions.aspx?hwid=zp4497


The thought process is that you want to stretch the outside of your foot, which is counterintuitive because all the pain is coming from underneath. My feet used to kill me, and this move provided me with instant relief. After doing this 5 days in a row, I was virtually pain free. I hope this one works for you too.
[hwxjuah] (score 2, diepte 0) Mine thankfully went away after I started wearing the super feet insoles they sell on zappos.
[hwxm3th] (score 2, diepte 0) Having this and then having to tote run for a week straight. Fucking kill me.
[hwysv67] (score 2, diepte 1) Any recommendations?
[hwzof2j] (score 2, diepte 3) I see! Appreciate it :))
[hwyb0m5] (score 2, diepte 0) created?
[hwwvex4] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[hwygibc] (score 1, diepte 1) Do the insoles last a while?
[hwxkcgb] (score 1, diepte 0) I had Achilles’ tendon which is in slightly higher from heel. Damn that thing sting. It took me five months to recover. Although I had it cuz of my gym routine.
[hwyhfxz] (score 1, diepte 0) Oooh sorry. I grew out of mine if that’s a thing? But they used to sell braces for it at Walgreens and Cvs
[hwyuo2w] (score 1, diepte 0) I go to a place called sole perfection and they eliminated my feet pain with inserts and new shoes. All my pain has been gone for years now. Before, I'd get off work and couldn't walk it was so painful. Do what's best for your feet even of its expensive. The trade off is pain for the rest of your life. Then it starts affecting your back and hips and can cost thousands of dollars.
[hwz84e1] (score 1, diepte 0) I’m trying to tough it out until I can afford calf lengthening/foot reconstruction so I can be free from flat feet cuz I’m so done with it. My right foot is killer and makes me want to quit every time I go in.
[hwzb2eu] (score 1, diepte 1) You can't easily tough it out with that problem, I'd say go to a foot doc or at least get some dr scholl's $40 insoles from those kiosks in stores, I swear it's worth it even for a short time. I ignored it for my first 5 years working and now I have hip/ankle damage that is going to cost thousands to fix (and I had to quit two jobs because of it). Just to put off the long term damage until a surgery, get some relief so work is a little less hellish.
[hwzb7yv] (score 1, diepte 0) My first day was yesterday and I'm already limping and wincing, that's what I get for not using my insoles I guess
[hx0eld4] (score 1, diepte 0) I’m 19 and have had it for four years. It’s chronic - so never going away. I’ve had surgery on both feet to help with the plantar fascia tendon but it didn’t work. Custom orthotics help a lot. Don’t go to a podiatrist, they messed up my feet so bad. Go to an orthopedic doctor or physical therapist if you can. Got my second surgery in the works :(
[hwz1c70] (score 0, diepte 3) thanks for the tip, i have 1300$~1500$ a month free after bills and rent haha. ill try the superfeet ones first. Thank you

