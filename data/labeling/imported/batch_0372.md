# Label-batch batch_0372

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
Schrijf het resultaat naar `batch_0372.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1cy8dve, plx0n6, tjoipg, jow44s, 1d9yov7, vnwm1u, 1n3pof1).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cy8dve ===
SUBREDDIT: r/Residency
DATUM: 2024-05-22  SCORE: 8  REACTIES: 33
TITEL: New shoes?
POST (source_id=post):
Starting a TY next month. I currently am wearing Brooks that my dad found at a thrift store. They’re half a size too big but they get the job done.

Suggestions for shoes? I’ve heard Hokas or On Cloud are good. Also have heard about Altra and Clove. 

I have plantar fasciitis and wear Tread Labs insoles. I want something that isn’t too narrow.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l57rxct] (score 14, diepte 0) I like the hokas
[l57t0o5] (score 6, diepte 0) I buy whatever white sneakers asos has on sale every three years
[l57uf5y] (score 6, diepte 2) Google crocks closed toe
[l57ql3a] (score 5, diepte 0) Find some Ultraboosts or Nike frees on sale
[l57ux60] (score 5, diepte 0) I like allbirds wool runner 2. I used to like ultraboosts but the new ones are kinda heavy and bother me at the end of the day.

Hokas I'm so so on but if you have wide feet sometimes they do not fit super well so definitely try at some running store before you buy.
[l57zwjo] (score 3, diepte 0) Brooks and Hokas, otherwise you could get whatever sneaker and just shell out a bit for some nice arch support insoles
[l596p9b] (score 3, diepte 0) You could also be putting stuff into your shoes because they aren’t the right size and they are old

Get new shoes; you use them all the time. At least once a year, MINIMUM. It will help various things. 

You will try many shoes, so don’t worry. Everyone has. I went through danskos x2, asics, sperrys, boots, then settled in brooks

Good luck
[l57tusy] (score 2, diepte 0) Crocks are silly looking but so comfortable and durable, 100% recommend crocks
[l57u77q] (score 2, diepte 1 OP) We unfortunately can’t wear anything with holes
[l58cig2] (score 2, diepte 2) I wear crocks. They have ones for “work” that have no holes and are non-slip. I think they’re called barista crocks or something. Feet get very sweaty but they’re light, comfortably and easy to clean
[l58mou5] (score 2, diepte 2) Get Birkenstocks, fool!
[l58ex3z] (score 2, diepte 0) Are used to always scope out Adidas and pick out whatever good running shoes they had on clearance. More than once I was able to pick up a set of NMD‘s for under 60 bucks. Usually a set would last fairly long (a year if pushing it)
[l59orua] (score 2, diepte 0) wearing thrifted Brooks a half size too big.. tell me you're a chill ass mothaf\*cka without telling me! you're prob one of the chillest dudes 

uhhh with your foot concerns, i recommend going into a specialty sneaker store like Fleet Feet; they know feet way more. Hokas are good for some foot shapes and note others; same goes for Brooks, On Clouds, etc.
[l59qpye] (score 2, diepte 0) As many comments have said: Hokas are great.

I recommend going to a dedicated shoe store and let them fit you. I'm wearing a pair rn that I think are big and ugly, but omg my feet aren't killing after 12hrs.
[l57nurq] (score 1, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[l57u7p1] (score 1, diepte 1 OP) We unfortunately can’t wear anything with holes
[l57wjyq] (score 1, diepte 0) Gonna be counter culture here, barefoot style shoes. Vivobarefoot Ababas II are expensive but they've lasted me over 5 years so far.
[l581hhs] (score 1, diepte 0) Pediatrist I work with recommended Hokas or any tennis shoe with Super Feet brand insoles
[l588eey] (score 1, diepte 0) I personally use brooks with custom insert from my podiatrist that have helped with my plantar fasciitis and mortons neuroma. But without inserts oofos are great, I have them as house shoes but they also make more work appropriate shoes as well
[l58bsdi] (score 1, diepte 0) Oophos!
[l58ey0i] (score 1, diepte 0) Nike website, clearance cross trainers, work fantastic
[l58gz3i] (score 1, diepte 0) I never wear my Altra’s, I can’t get behind the toe box being slightly too big. I have Hoka’s and find them the most comfortable out of On Cloud, Hoka, and Altras
[l58iwqp] (score 1, diepte 1) Just herniated 3 discs, gonna have to try the hokas as prolonged standing is giving me bad sciatica. Dreading starting residency next month…
[l58ugce] (score 1, diepte 2) I have disc herniations in my thoracic & lumbar spine and the Hokas have really helped with the constant standing and walking. I think it’s the particular cushioning in those shoes that makes the prolonged time on my feet bearable! Good luck!
[l58q8l7] (score 1, diepte 0) I alternate my shoes on a daily basis 
I have danskos, Clark's, merrils and spring step
[l58r2ye] (score 1, diepte 0) If you like the Brooks aside from size, get a pair that fit - they’re the only shoes I’ve found with consistently good arch support that hits me in just the right spot (though if you’re wearing orthotics that may not matter as much). 

Otherwise, if you have one nearby go to a proper running store and let them fit you. A good one will be able to make specific recommendations based on your feet/gait/build and anticipated activity (standing a lot, walking a decent bit).
[l58wpsz] (score 1, diepte 0) I honestly think it would be a good idea for you to visit a specialized runner's store locally if there is one. They often have these feet scanning machines to help you find the shoes that would suit your needs. Since you have plantar fasciitis I feel you would benefit from more of customized advice from the specialized store.
[l58wsnn] (score 1, diepte 0) Hoka Bondi Wide 

Ugly af but super comfortable

I wear insoles too for flat foot and these were the best for walking on the floors/standing in an OR all day

compared to On Cloud, Brooks, Adidas
[l595zmo] (score 1, diepte 0) Birkenstock Bostons
[l59i0yd] (score 1, diepte 0) Altras. Great with my orthotics.
[l59lqy0] (score 1, diepte 0) I have plantar fasciitis and my hokas have been amazing!
[l59miah] (score 1, diepte 0) You can always trawl ebay for NOS
[l581n7e] (score 0, diepte 0) Whatever is cheap enough to throw away
[l58a2h0] (score 0, diepte 0) On clouds don’t last very long, you’ll get more bang for your buck with Hokas. REI is having their 20% off sale right now. They also sell returned shoes (sometimes not even used) heavily discounted at their brick and mortar stores.

=== THREAD plx0n6 ===
SUBREDDIT: r/VetTech
DATUM: 2021-09-11  SCORE: 12  REACTIES: 33
TITEL: My poor feet
POST (source_id=post):
New tech here! Any advice or suggestions on good shoes or solutions for foot pain? Not used to being on my feet so much and holy cow this first week has been torturous. When I get home all I wanna do is put my feet up and not move. I know it’ll get better over time as my body adjusts but any ideas are much appreciated 🙂

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hcdrm55] (score 11, diepte 0) I like puma's! And compression socks are your best friends. Use them. You can order some on Amazon
[hcdqa24] (score 8, diepte 0) I was wearing clogs up until 4.5 weeks ago when I rolled my ankle and broke my foot (no joke, fracture of the 5th metatarsal). Now I swear by sketchers as does nearly every tech at my clinic. They wear out quickly but they're damn comfy and affordable
[hcdp37q] (score 7, diepte 0) a ton of people at my clinic swear by hoka’s. they’re hella expensive but everyone claims they’re worth the price tag. i recently upgraded from walmart tennis shoes to adidas ultra boost and wishing i had gotten hoka’s. the hoka’s are hideous, imo, but apparently worth it.
[hcdtdvg] (score 7, diepte 0) I wear Crocs work shoes (closed back, no holes).  They're the only shoe that doesn't make me hunch over in pain everyday.  I got them for $35 on Zappos.
[hcdu9ww] (score 6, diepte 1) Updoot for the compression socks!
[hcdpv7h] (score 5, diepte 0) I have worn Brookes for years and they’re amazing. They are pricey, but totally worth it.
[hce2c4e] (score 5, diepte 0) Birks or Dansko sneakers. Gotta have good arch support! I’m a fan of Alergria slip ons too. They have replaceable inserts so the shoes last longer!
[hcei6by] (score 5, diepte 0) Go to a running shoe store and tell them you work in healthcare. They will fit you with a shoe that works for YOUR foot. Also, knee high compression socks are your friend. Wash and air dry to keep their integrity. Buy some cheap Epsom salts from the drug store to soak your feet (and other aching joints). Finally, a good heating pad and muscle salve (icy hot, tiger balm, etc) will help you out.
[hcdybqb] (score 4, diepte 0) I found a pair of sketchers memory foam extra wides and I wear them non stop
[hcg8b8s] (score 4, diepte 0) This is a copy of my post from an earlier thread.

So this is probably going to sound a little weird.  I was having a lot of trouble with my feet while wearing tennis shoes.  I then went to Merril hiking boots. They were comfortable,  but as hard as I was on them they didn't last as long as I would have liked for what I paid. My boyfriend had been expounding the glory of Blundstone boots for over a year. I finally gave it and bought a pair and my feet couldn't be happier.

The caviot is that you get what you pay for. I haven't found anything truly comfortable for more than a couple weeks under $100. My Merrills were $180 at Cabellas, and the Blundstones were $350 at REI.

Edit: I did want to add that with my Blundstones it took about a week of constant wear to break them in. I hated my decision during that time but you will likely face similar issues with any full leather boot you get.
[hcdoupx] (score 3, diepte 0) I love my birki clogs.  Pricey but worth it
[hcdusng] (score 3, diepte 0) Nike new balances work well for me after about 2-3 shifts to break them in
[hcdv40v] (score 3, diepte 0) I am not a tech but sometimes worked on my feet for 12 hour days. My best advice is
To change your socks and shoes at lunch time makes a world of difference.
[hcgi21i] (score 2, diepte 1) I swear! Hoka’s are the best, I suffer from plantar fasciitis in my right foot, bought a pair of Hoka’s and I can bust out a 12 hour shift without getting inflamed. The newer styles I see are getting more stylish lol. I recommend them for feet issues though!
[hceqoml] (score 2, diepte 1) Agreed and I got insoles. Feels amazing. I went to running fit store and they hooked me up. Definitely worth the money.
[hcdr7ue] (score 2, diepte 0) Idk I have some really comfy under Armour shoes
[hcg1e4j] (score 2, diepte 1) I like the Puma’s too. I just bought the soft ride ones and I love them!
[hcdwk46] (score 2, diepte 0) I got a pair of Nike Air Zoom Pulses and it’s like walking on clouds. Kinda ugly but literally the most comfortable shoes I’ve ever had
[hcdxb36] (score 2, diepte 0) Cherokee infinity compression socks and brooks shoes!!!
[hcdyj2w] (score 2, diepte 0) I wear Ryka women’s walking shoes, very light and supportive! Soaking feet after work in tub helps too. Good luck.
[hce33k5] (score 2, diepte 0) Sketchers are the way to go for me! I had serious foot and joint pain before going to sketchers. Several of my coworkers swear by Brooks, but I have not tried them yet
[hce6w87] (score 2, diepte 0) i used to wear skechers and they were okay but i still had a decent amount of pain. Ive been wearing crocs for a couple months and i havent had as much pain!
[hce7kt2] (score 2, diepte 0) I’m currently using Clove and a few coworkers started using them too. One of them mentioned they didn’t have to add a sole and have had zero feet pain
[hceat2x] (score 2, diepte 0) I wear vessi - when we were strictly curbside they were a game changer when it came to hosing out runs.
[hcec87z] (score 2, diepte 0) Go to a store that specializes in running/walking shoes that have people trained to evaluate your feet, they can tell if you pronate, supinate, need more arch support, etc. Then they can find a runner best suited to you. Another option is to get custom orthotics made (if you can or have benefits that will cover them), if that's not an option there are good off the shelf ones too. I went with orthotics, they rely help! I'm in Canada, so places like "the running room" or stores that also do orthotics and sell runners are usually staffed with helpful people. And good shoes are expensive, but, not wrecking your body, priceless. 😉
[hceer1f] (score 2, diepte 0) I use New Balance walking shoes and take the soles out for orthopedic inserts.  I also use bombas or compression socks and keep flip flops in my car for the ride home.  
I see a podiatrist for preventative purposes and here’s a few things she told me: 
-check your fit.  One of my feet is a little larger than the other so I had to size up.  
-look for a wide toe box so your toes can spread naturally and rest
-Invest in your shoes and pay attention to what they are used or advertised for.  Fashion sneakers often lack cushion and support.  
-Your shoes will have a mileage limit and need to be replaced.  I have separate shoes I use to run and lift so my work shoes last over a year.  
-Make sure your shoes are drying properly.  I sometimes sneak them onto my husbands boot dryer or just take the inserts out.  We also use a wire mesh rack to store them.  
-if you are having issues with pain, see a podiatrist.  Women in my family get horrible flipper feet from bunions so I’ve been using medical inserts for years to help prevent this.  Not only am I comfier at work but my shoes fit better and I can actually run now.
[hcf6fnk] (score 2, diepte 0) When I started I nearly broke the bank forking out for fancy nursing shoes. They lasted 2-3 months.  

Sketchers lasted me a year so now I just buy those. They half the price of the nursing shoes I bought and they work SO MUCH  better.
[hcgrjci] (score 2, diepte 0) Brooks! Love my brooks. A lot of people like Hoka’s too but if you struggle with walking on the inside of your feet (pronation) they will make it worse
[hcgvf3k] (score 2, diepte 0) My hiking boots.
[hcjpb5k] (score 2, diepte 0) Crocs without holes!
[hcdzedu] (score 1, diepte 1) I made the most of wearing my boost a few times to work and my feel never hurt more! I love my brooks!
[hcek5if] (score 1, diepte 1) I too, swear by the things. I’ve had them for several years and I’m on my second pair, but they are the best shoe I’ve ever used for sport and work. I tired NB and Nike and I just don’t like them. Other brands I tended to like beige I found HOKAS were Brooks and Sacoinys
[hcdr8lr] (score 1, diepte 1) AND I got them on sale

=== THREAD tjoipg ===
SUBREDDIT: r/VetTech
DATUM: 2022-03-21  SCORE: 9  REACTIES: 33
TITEL: Comfy & Supportive Shoes
POST (source_id=post):
Any suggestions for comfortable and supportive shoes for being on your feet all day? A lot of my coworkers wear crocs or some tennis shoes. Crocs aren’t supportive enough for my feet. Right now I’m wearing some old cross country shoes that used to be very supportive but they are getting worn down. My feet were already starting to hurt by the end of my shifts and starting today, I’m working longer shifts and moved to a position where I’m on my feet even more and my feet were *killing* me after today’s shift ended.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i1lcxyw] (score 8, diepte 0) I love my Alegrias! Myself and 2 out of 3 coworker wear them and they're amazing. I personally have fallen arches and bought a second pair just to wear outside of work. There's lots of different styles and fun colors of that's your jam. They've lasted 2 years, only needed inserts after about 18months. Working ~50+ hours a week, standing almost all of them. My knees, back and feet have thanked me!
[i1lgdj3] (score 7, diepte 0) Danskos. You gotta get used to wearing them though cause you can and will roll your ankle. But they are the only ones that keep me standing.
[i1m3rhg] (score 6, diepte 0) I’m most recently on the Hoka train. They are ugly but super comfy!
[i1lg3m5] (score 5, diepte 0) I wear Danskos. They are hideous and clunky, but SO supportive. Before them I used to buy sneakers every 6months and put in custom orthotic insoles
[i1lmbme] (score 5, diepte 0) Brooks! Take their quiz and it finds the best shoe style they have to meet your needs 👍
[i1lqnn8] (score 4, diepte 0) Asics. I wear the gel kayanos. Crocs also has their version of Dansko clogs, for a third of the price of Dansko
[i1mjo0s] (score 4, diepte 0) So I'm a little obsessed with shoes but I'll try to keep this short. My top pick is definitely Adidas ultraboosts. Get an older model if you'd like to save some money, as they're still excellent. Hokas and some of the Brooks models are also great choices. Do not wear dansko clogs. Not only do they look ridiculous, but I personally know a handful of nurses who have fallen flat on their faces during their shifts because those clogs don't have any ankle support. Also, I know the shoes I recommended may be pricey, but you really do get what you pay for when it comes to work shoes. Honestly, just get the Ultraboosts. It feels like you're walking on clouds and they're very durable, especially if you spray them with a water repellent coating.
[i1lgdzw] (score 3, diepte 1) I swear by my Danskos. I’ve worn them pretty much every day for over two years on the job and they’re still going strong! They’ve got the best arch support of any shoe I’ve tried
[i1lppc6] (score 3, diepte 0) Love my ASICS
[i1m1fdi] (score 3, diepte 0) For me, shoes are important but even more so for me is having taller, tightly fitted socks- even compression socks. They help keep the swelling down in my feet when I’m up all day. I was skeptical at first but a coworker highly suggested them to me and I’ve been doing this ever since and the difference is amazing.
[i1ldesm] (score 2, diepte 1 OP) thanks! i’m looking at the website now, what category are the ones you got under? i saw “nursing and professional” and “lace up”, is it one of those?
[i1lduv2] (score 2, diepte 2) Nursing and Professional, I have a pair of the Paloma and the Keli. But now I'm looking at these sneaker styles haha!
[i1lm4xs] (score 2, diepte 2) Oh, the shoe shop one I think! I ordered mine off Zappos!though!
[i1moaem] (score 2, diepte 1) I’m also for Brooks. I have high arches, for reference, but I’ve been pleased.
[i1m16km] (score 2, diepte 0) I can’t do Dansko clogs but their sneakers are probably the best I’ve found for long days. They aren’t the cutest but I’ve worn many, many pairs of Nikes and other running shoes and these are the only ones that don’t have my feet hurting after 8 hours.
[i1nsv8g] (score 2, diepte 1) Oh my husband just got a pair of these I bet they’d be great for nursing!
[i1m5se0] (score 2, diepte 0) Love my Adidas Boosts!
[i1lbpxs] (score 1, diepte 0) Welcome to /r/VetTech! This is a place for veterinary technicians/veterinary nurses and other veterinary support staff to gather, chat, and grow! We welcome pet owners as well, **however we do ask pet owners to refrain from asking for medical advice**; if you have any concerns regarding your pet, please contact the closest veterinarian near you.

Please thoroughly read and follow the rules before posting and commenting. If you believe that a user is engaging in any rule-breaking behavior, please submit a report so that the moderators can review and remove the posts/comments if needed. Also, please check out the sidebar for CE and answers to commonly asked questions. Thank you for reading!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/VetTech) if you have any questions or concerns.*
[i1ldtc9] (score 1, diepte 1 OP) actually now i’m seeing two websites with similar names. which one are you talking about?:

https://alegriashoes.come

https://www.alegriashoeshop.com/?gclid=CjwKCAjwxOCRBhA8EiwA0X8hi03QcZBILwDNJMV7bw7EVeSsYt6PPOp8tKy2XEsOS8wWseJW1p2oEBoCws8QAvD_BwE
[i1nsota] (score 1, diepte 2) I’m team danksos too! got me through many 14 hour days of triage. I actually prefer the regular kind over the nursing kind, my nursing ones got a real hard crease that calloused my toes. The soft regular kind are amazing and I am on my 4 pair. Also very cute with fair scrub pants!
[i1m20s8] (score 1, diepte 1) I second this! I like Brooks, personally I wear the GTS adrenaline, but take their online quiz it is actually very helpful. 
I tried Asics after having everyone rave about how good they are... They felt great for about 6 months, now they are ripped to shreds, falling apart and I only wore them for 10-11 months. Not worth the money. I'm back in Brooks, though considering trying the Hoka brand but they are ugly as hell...
[i1naors] (score 1, diepte 1) A few months ago I put on my Brooks Cascadia 15 trail running shoes to work cause I couldn't find my regular  work shoes and I've been wearing them since. I also have high arches and my feet haven't ached since them, not even after several long shifts in a row. I'm never going back to "work" shoes.
[i1n4eu1] (score 1, diepte 1) Same! Been working on ASICS shoes for about a year now and I don't think I'm ever switching.
[i1mbquc] (score 1, diepte 0) On cloud running shoes!! I have the waterproof ones. They are a dream. I wore ASICS but was starting to get foot pain, ive tried others and these shoes simply blow all others out of the water. Get a low drop for all day comfort. They form to the feet, they wipe clean. Ive had less tension in my body after a long shift since converting to these shoes. Very durable, ugh just look up on running.
[i1mjgfe] (score 1, diepte 0) I swear by Nike Tanjun (when I could get them) right now I’m wearing Nike Running shoes and they are the only shoes that help for me, I put a lot of weight on my heels.
[i1q0uiz] (score 1, diepte 1) Yes!! I was raised to spend money on shoes for work bc ur on ur feet 40h a week!
[i1nxjvb] (score 1, diepte 0) I need a combination of orthopedic brooks and steroid injections to my tootsies in order to avoid that issue. Full disclosure I am a bit overweight though
[i1oez4o] (score 1, diepte 0) Doc martins, I swear by them. My S1 is fucked and after 10 hours my back hurts the least if I wear them. Also durable and added benefit of a half inch
[i1pbf0f] (score 1, diepte 0) I’ve recently got into brooks. They are so worth the money
[i1pjfjx] (score 1, diepte 0) My husband bought these on a whim for me a few years ago. I had to find the exact same ones when the original pair wore out. I love them.
[Sketchers Medical Professional Shoes](https://smile.amazon.com/dp/B079JDZ877/ref=cm_sw_r_apan_i_ZFVSA4BVH3WZ3T04QQJH)
[i1q0kml] (score 1, diepte 0) Huge investment but my Hoka sneakers have been the best money I've spent in the last year and a half. I have a bad back and my feet were starting to hurt too so I invested in them last January and they're still going strong!! I would usually burn through a cheap pair of Nikes or whatever in 6ish months so these have more than paid for themselves.
[i1qr8r0] (score 1, diepte 0) I love my Saucony's but the ones i have a lot of "mesh" in them.
[i1upenq] (score 1, diepte 0) 2 pairs of shoes - alternate daily. Ie, m-w-f shoes and t-th-s shoes. And I second compression socks. I like the ones made for long distance running, but anything that squeezes the arch area of the foot

=== THREAD jow44s ===
SUBREDDIT: r/ems
DATUM: 2020-11-06  SCORE: 8  REACTIES: 33
TITEL: Question!! Whats on your feet?
POST (source_id=post):
What are yall favorite boots?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gbbklj4] (score 16, diepte 0) I go barefoot
[gbbg6ui] (score 9, diepte 0) 5.11 ATAC 2.0 8” side zips
[gbc2zzt] (score 9, diepte 0) HAIX Airpower XR2s


Best boot I've ever worn
[gbb0b17] (score 6, diepte 0) Timberlands
[gbce9tl] (score 6, diepte 1) Deadass B?
[gbb5u3b] (score 4, diepte 0) Currently, socks
[gbbembq] (score 4, diepte 0) RedBacks
[gbatcaf] (score 3, diepte 0) Merrell MQC Patrol Waterproof Boots.
[gbawir8] (score 3, diepte 0) Crocs in station. Thorogood on calls.
[gbdt92y] (score 3, diepte 2) No, paramedic for a 911 system in a major urban city.
[gbbmsl4] (score 3, diepte 0) Haix black eagles. I wore Salomon hiking boots doing ground EMS because they were comfy and they were scared to fire me, but I can't run away from vomit in a helicopter, so I've settled for hard leather boots.
[gbc22tf] (score 3, diepte 0) REDBACKS OR BUST
[gbautkt] (score 2, diepte 0) Corcoran black leather tanker boots. They're pretty nice
[gbieadm] (score 2, diepte 2) facts
[gbb0k59] (score 2, diepte 0) Rocky alpha force 8” boot. Have had 2 pairs and I’ll probably be getting a third pair soon unless someone can convince me of something better
[gbb64bl] (score 2, diepte 0) Blauer, 

Because they give r/ems that sweet sweet discount code.
[gbb8g4q] (score 2, diepte 0) Shoes?
[gbd9xzj] (score 2, diepte 0) Bates 8” tac boots. Been wearing the same style for over a decade.
[gbrzx8v] (score 2, diepte 0) What’s on my feet? A mild case of athletes foot
[gcqzzm4] (score 1, diepte 1) I've got the corcoran jump boots, they're surprisingly comfy, I like that whatever spills on them I can just wipe away and also not really worry about stuff leaking onto my foot
[gbd9ec6] (score 1, diepte 1) I'd loved Rockies and wore them exclusively for about a decade (the original med line). I got those and  I wasn't impressed at all. 

Side zip ripped the first week, they were horrible to break in, and the safety toe rubbed even though I got wide.
[gbb2fwp] (score 1, diepte 0) Danner Fort Lewis 10” in the winter, Ariat Heritage R Toe in the summer.
[gbiev1n] (score 1, diepte 1) I've had these for almost 3 years now, no complaints except the ankle thiccness and ratchet-lacing mechanism makes it hard to have tailored uniform pants fit over the boots.
[gbd91so] (score 1, diepte 1) Second vote for these!
[gbefps1] (score 1, diepte 2) I won’t go 5”11 again. Currently have a pair that’s a year old and the heel is already coming undone.
[gbbssiv] (score 1, diepte 0) Haix Airpower XR1
[gbc99eq] (score 1, diepte 0) Depends. 

SHTF: Danner Acadia 

Every other day: Redbacks
[gbdjvp6] (score 1, diepte 0) Danner 
Lookout EMS/CSA
8 inch with side zip
[gbk8di7] (score 1, diepte 0) Danner Striker bolt with gore Tex in the winter and Danner scorch in the summer
[gboyjo7] (score 1, diepte 0) Cheap side zips for 30 bucks with insoles that cost 50.

I'm not landing on Omaha beach, I'm taking grandma down the stairs in a yellow chair with treads on it.

I spend 90% of my shift sitting in the front seats, captains chair, or bench seat anyways.
[gbwpdd5] (score 1, diepte 0) All black vans
[gc3z7ri] (score 1, diepte 0) Wolverines
[gc4oev9] (score 1, diepte 0) Red Wings, unsure which model but they're duty specific boots with steel toes and metal plates in the soles. Excellent support and comfort and I already stepped on one needle while using them. Unsure if the plate stopped it but I'm glad I had them.

=== THREAD 1d9yov7 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-06-07  SCORE: 13  REACTIES: 33
TITEL: How many feet of tape do you think you use in a day?
POST (source_id=post):
I had a co-worker ask me this yesterday, and since I’ve been doing all of our prep lately, I can’t get the question out of my head.
I think I use around 8-9 feet a day? Most things are put into delis, so many labels are needed.

Where do y’all’s tape scores fall?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l7gtlbv] (score 28, diepte 0) Ask him how many feet of marijuana he smokes in a day
[l7gtbfb] (score 11, diepte 0) Weigh the roll of tape before you start working, and again when you're done. Also weigh a piece of tape 1" long. Do math. Ps: sharpie can be scrubbed off delis with a magic eraser.
[l7grxi6] (score 8, diepte 0) Honestly a great, intriguing question. Something fun would be to have everyone get individual rolls and count the days until you run out.
[l7h5hwu] (score 4, diepte 1 OP) Have a contest! Winner gets a pack of ZYNS and a celcius
[l7h9oo3] (score 4, diepte 1) A 1” length of tape will weigh milligrams and will be really, really hard to get a precise weight on.

How many days does a roll of tape last? Length of roll in feet / days it lasts = feet per day
[l7hfo2w] (score 4, diepte 1) Weigh a piece one inch long?
   
You started so smart
[l7h57v9] (score 3, diepte 1 OP) This is the true answer, I need to calculate the weight if tape by the foot
[l7gxdl9] (score 3, diepte 0) We use dissolvable labels so 0. 

I do miss the tape sometimes. Once those labels get even a little moisture they’re useless and you can’t reuse them like tape. For when you put a batch into a smaller container.
[l7h5cy6] (score 3, diepte 1 OP) Blue painters tape is the king of consilidation
[l7h4q3k] (score 3, diepte 0) The only thing that I’m not a fan of tape is the residue. Especially when it starts to build up and the dish guy won’t scrub it. Then it gets on the inside of other containers when they get stacked.
[l7h6ahf] (score 3, diepte 2) Yes but not everyone does it that’s the problem.
[l7hbx8t] (score 3, diepte 0) I hate tape. The plastic removeable labels are my favorite. No residue, they easily peel and transfer to new pan when consolidating. Also if you buy in bulk cheaper than dissolvable. Also health departments are starting to ding people for tape, and lack of labeling data.
[l7hge06] (score 3, diepte 0) Not sure, but I do know that our prep cook uses fucking ZERO
[l7j2n88] (score 2, diepte 2) You can’t announce the contest beforehand because it will skew the results. People will change their usual behavior. 

Also what counts as winning, who mag dumps the tape first? lol
[l7m4pe4] (score 2, diepte 3 OP) Haha I can see it now, “it’s called a cater label” 
Tape just totally encircling the cambro
[l7gu9ey] (score 2, diepte 0) I'd say at the place I'm at now we go through about 3 feet a day on weekends. It's not a super large place mind you.
[l7hhkzp] (score 2, diepte 0) I use date labels. But, I probably use about forty or fifty each shift. Hell, I label shit I don't even need to. So, maybe eight/nine feet? I'm not really sure. Also I go through about a hundred gloves, give or take.
[l7j5xge] (score 1, diepte 3) That you wouldn't weight one piece of tape. You'd weight ten or a hundred, and then divide by ten or a hundred.
    
Once I say this, then I expect it's obvious all the reasons. You just didn't think of it (nor did I, until one day).
[l7hkw2u] (score 1, diepte 1) About 2-3
[l7h5fsc] (score 1, diepte 1 OP) There’s nothing wrong with that! Small places are better IMO.

I just wanna know my monthly / yearly tape mileage now
[l7h5az1] (score 1, diepte 1 OP) Tape residue does suck, our angel of a dishie helps up out there
[l7h62ie] (score 1, diepte 1) Take the tape off before you send it to dish. It takes 2 seconds
[l7hbwor] (score 1, diepte 0) I average about 69.420 inches a day not to brag or anything
[l7hfay0] (score 1, diepte 0) I used to have a 12 foot long pass, half of which had heat lamps and half was for storing crispy garnishes and passing other stuff across. I’d run tape down the cold half and cut the labels off with a knife as I went, and I’d do 1 1/2 a day usually, so about 9 ft of tape. I was also supposed to tape label my cryovacced bags of prep too so I used more than I needed.
[l7hoe9m] (score 1, diepte 0) Open, maybe 10+, close, maybe 4 or 5
[l7hp44b] (score 1, diepte 0) We use meters.
[l7htdct] (score 1, diepte 0) 2ish for dating stuff if I had to guess
[l7i8s1x] (score 1, diepte 1) Shou be 2 inches per label. You prep 48 items a day?
[l7je469] (score 1, diepte 2) On the higher end yeah I am behind the bar though so it’s a lot of fiddly garnishes, limes lemons orange slices orange moons pineapple leaf pineapples lemon peel orange peel mint mint heads olives onions blah blah blah, for drinks and we use rocks glasses so if I’m expecting a busy night I might prep 8 rocks glasses of just limes
[l7icf2w] (score 1, diepte 1) Duct tape and rope for dating these days, am I right?
[l7i403h] (score 1, diepte 0) How much plastic wrap do you use?
[l7hbcet] (score 0, diepte 0) Love me some blue tape
[l7hjzy6] (score -1, diepte 2) Yea, get the weight of the tape of that size. What's not to get? I wish I could say you started smart.

=== THREAD vnwm1u ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2022-06-30  SCORE: 18  REACTIES: 33
TITEL: Tip for healing my feet after breaking in new shoes?
POST (source_id=post):
Hi all, I’m a long time server, but holy hell, never had a pair hurt me so bad throughout the break in process. I have a giant blister on one foot, which I’m handling ok with blister bandages. But the other one, the big toenail has turned white and purple. I can feel blood pulsing through it. I’m trying to keep it lifted at home as much as I can, but I’ve got a double coming up Saturday. Anyone deal with this? Anything to lessen the pain? I have been limping by the end of a shift, no clue what I will do with 14 hours straight.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ie9m5us] (score 18, diepte 0) Epsom salt soaks will help with the inflammation and pain
[ie9mfnf] (score 7, diepte 1 OP) Aw shit, meant to pick that up at the store today. Thanks for reminding me! I will grab some tomorrow and take a nice soak. I have shoe stretchers coming Wednesday as well, hoping that will help some.
[ie9mzw6] (score 7, diepte 4) Personally, I run it has hot as I can tolerate. Helps the water stay warm longer.
[iea0pom] (score 5, diepte 0) My sister ran a shoe store for quite a few years. She always told me that if you're "breaking in" new shoes and they hurt your feet with blisters or just overall foot pain, they'll always do that. (She has over 100 pairs of shoes she uses or has used for work) my suggestion is get new shoes.
[iea13ie] (score 5, diepte 1 OP) This was my last resort. I have weird feet so was gonna wait it out and see if it could be fixed (birth defect bunion on one foot and the other one fixed with surgery, giving me an extra long big toe and screws). I am not made for serving at all, but it pays the bills while I’m in school.
[ie9mlv1] (score 4, diepte 2) It works (at least, it did when I used them).

Make sure you soak your feet for at least 30 to 60 minutes each time you do it.
[ie9niay] (score 4, diepte 5 OP) Thank you so much for your help. Most advice I found on Google said to ice and I have screws in that same foot and can’t stand the cold, so this is a much better option.
[ie9nuxq] (score 4, diepte 6) Yeah, I found the epsom salt soaks helped much more than putting my feet in ice water/under ice bags.
[ie9mtut] (score 3, diepte 3 OP) Thank you! Do you just use warm water or is better for it be more hot?
[ierkv95] (score 3, diepte 2) I get my socks from TJ MAXX! usually at the back of the shoe section they have women’s boot socks for about $3-$4 a pair. You might have to feel around for the double padded ones, but they’re worth it!
[ie9t169] (score 2, diepte 0) Dr. Scholls custom orthotics helped me, a machine can be found @CVS etc.  Cost is about $60.  

It takes a measure of your foot n how you distribute your weight, front or back etc.  Its not a one size fits all.  When they wear out you'll know, your feet will hurt.  

Good luck!
[ie9t7h5] (score 2, diepte 1 OP) Thank you! If my shoes are a little tight, do you think they will fit? Like, are they thick? I think my toenail is fucked bc there’s not enough toe box room. I ordered some shoe stretchers to try to help
[iea1g6k] (score 2, diepte 2) Gotcha. I've used all sorts of different shoes but if you're using an insert anything wide width helps keep your feet breathing and not feeling like they're strangling under the laces. I've bought shoes just a half size too big to accommodate as well. But Epson salt helps. One thing I learned from all of my ankle injuries is RICE.

R est
I ce
C ompression
E levation

Rest when you can and take ibuprofen for swelling and keep your foot elevated to help keep the blood from flowing to your feet.
[iea8oot] (score 2, diepte 0) Recommendation from a Nail Technician in regards to the toe nail, keep an eye on it, my guess is that it could be a blister under the nail, to relieve that I would consider trimming a small v into the nail (not into any living tissue underneath) just enough to relieve the pressure. It’ll look odd, but in my experience it works
[ientee8] (score 2, diepte 2) If you're at the pink of the skin underneath leave it alone, that is living tissue and you don't want to mess with that (follow the direction of the doctor) epsom salt soaks are probably helping, basically just take good care of your feet, they're pretty important and they're the only set you have, lol. If the nail just crumbled, leave it alone, that nail has had some trauma, and in time it'll heal. Best to not paint them for a while, cause any time you need to take off the polish that could be painful, so best to avoid polish for the time being, at least on that toe.
[iebh0c3] (score 2, diepte 0) I wear double padded boot socks and a pair of nonslip womens work boots from Walmart, and while blisters aren’t an issue (thanks to the socks) my feet still hurt something fierce at the end of the night. Hope everyone’s advise helps! And I would definitely get some nice cushy socks!
[ienrm7k] (score 2, diepte 1 OP) Do you get your socks at Walmart? I can only ever find mens work socks and they are just way too big for my feet.
[ieufss0] (score 2, diepte 3 OP) Thank you! I never go there, and would have never known and risked an Amazon purchase. It really boggles my mind that Target and Walmart don’t sell women’s work socks. Like, women work on their feet too? Especially if you consider serving and nursing, where we tend to have higher female:male ratios.
[iebk6f6] (score 2, diepte 0) It could be the width of the shoe hurting you. Depending on how your foot reacts as you walk (overpronate: foot rolls from big toe on landing then rolls to the pinky as you push off each step, underpronate: foot rolls the opposite way of overpronating where the pressure will be placed on the big toe). I’d advise going to a podiatrist so they can assess you or to a shoe store that specializes in running as you’re on your feet more than others and will need a shoe brand that is made to address those things.
[iedz3u5] (score 2, diepte 2) Hey see if there’s a red wing shoes near you. I have always been a server up until the ‘rona then I started working there. Call them and see if they have a 3D scanner. You get your feet scanned then try out the superfeet footbeds in the store. This is the way. Bring your work shoes w you.
[ieboy2r] (score 2, diepte 0) Next time, you need to buy bigger/wider shoes from a brand known for comfort like Clarks or Vionic or New Balance. Then put the shoes on and make note of any spots that are going to rub no matter what, like the heels or bunyon. Remove the shoes and apply large, sturdy bandaids/plasters on all the spots as a protective/preventive measure every time you wear them until the shoes are broken in. Overall, you will spend more money up front, but you will save yourself some agony.
[iedlgf0] (score 2, diepte 1 OP) Yeah, I would have bought nicer ones but I needed them fast and so I got some from Amazon that could be shipped overnight. They actually had great reviews from nursing students so I’m kinda disappointed. Like I said in another comment though, I typically have issues breaking in shoes no matter what as my feet are two different sizes due to a surgery.
[ieg9f8t] (score 2, diepte 2) I’m so sorry you’re having trouble. I snooped your profile to see if there’s any chance you were in Ohio because I know a store that deals with problems like yours. If you’re ever in the suburbs east of Cleveland, maybe visit a place called Terry’s Shoes. However, it looks like there might be similar shops in central Ohio that specialize in foot deformities and diabetic footwear. (Even if you don’t have diabetes, that might be a good avenue for you.) Also, I have my own issues and used to receive a catalog from a company called [Healthy Feet](https://www.healthyfeetstore.com/shop-by-condition.html) that has a dizzying selection of orthotics, toe caps, silicone wedges, bunion covers, fillers, padded socks, and whatnot. Maybe you can size up slightly and Frankenstein a solution.
[ienr97k] (score 2, diepte 3 OP) Thank you! I will look into it! I def need some better socks. I really should see a podiatrist too, I haven’t been since I was a teen and it’s just not been on my list of priorities, but this thread has me realizing my feet may be causing me more issues than the average person.
[iec2czt] (score 2, diepte 0) Moleskin is your friend.  

Elevate your feet a little when you sleep.  

It's all about the moleskin though, until you break them in.
[ie9ua4f] (score 1, diepte 2) It doesnt fill the shoe, heel to mid foot so it shouldnt make it tighter for your toe.  

Here's a link with a video of the measuring.  

https://www.drscholls.com/t/custom-fit-orthotics-inserts/
[ie9wb9n] (score 1, diepte 3 OP) Thanks so much!
[iens6cp] (score 1, diepte 1 OP) Ok so… I always keep my toe nails painted. I tried to do this and basically the nail just crumbled. Should I be going into the pink part some? I definitely think it is a blister under the nail. I have a drs appt in august. Hoping it’s cured by then, but if not, will see if she can drill into it and drain it. Will soaking it help ? I’ve been using epsom salt soaks. Thanks for your advice and help!
[ienu9fq] (score 1, diepte 3 OP) Thank you! I took off the polish and will definitely be leaving it off on that toe to keep an eye on things. The rest are still black bc taking off the polish always leaves a weird black ring that looks like mold. It is a look haha
[iex46na] (score 1, diepte 4) You’re welcome :) honestly its the only thing I buy from there (stumbled upon them while I was looking for an end table a few years back) but I’ll go once a year and wear them until they start getting holes. I definitely agree, there should be more padded work socks for women! Even my no show, everyday socks are mens because everything else is too damn thin!
[iedl112] (score 1, diepte 1 OP) I wish I could get shoes at a running store, but I have to wear shoes with polishable, leather uppers so I doubt those can be found there
[ienrbhf] (score 1, diepte 3 OP) Yes! I will be doing this! Thank you so much
[ienrhsh] (score 1, diepte 1 OP) The moleskin helped some tonight! Thank you so much for your rec, I had never heard of it before, just blister bandages. But the bandages were not great for my nail bed, and this seems to help with the pressure a bit better.

=== THREAD 1n3pof1 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2025-08-30  SCORE: 20  REACTIES: 33
TITEL: Need shoe recs
POST (source_id=post):
So I’ve tried Snibbs. I hate them, they hurt my feet like no other shoe I’ve ever worn before. I recently bought Skechers D’Lux Walker SR - Ozema’s and they slip so bad back by tank or near the line, not good cus I’m constantly back there due to how our restaurant is setup. On the daily for my normal shoes I wear Vans Old Skool’s or Brooks Ghost (16s I think??). I have chronic plantar fasciitis and overall ankle/foot issues and pain. Any recs? I’m honestly lost for what shoes to get because nothing seems to work. If I find ones that are truly amazing slip resistant they hurt my feet and vise-versa.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nbfctlv] (score 21, diepte 0) Dansko, expensive but so worth it
[nbfiupl] (score 11, diepte 0) Dansko XP 2.0. No break in time. I’ve gotten 14-18 months out of a pair working 18 hour days. Now I work less and have had this pair for 2+ years. Used to have plantars fasciitis something bad and those were the only things I could stand to wear/run around in all day. 

My new boss said “those look like nurse shoes, buy some sketchers…” I said “these are nurse shoes, how do you think I’m so good at what I do?” I’m a fall risk and don’t trust Sketchers plus I don’t buy (work) shoes more than once a year. 

Invest the money, it’s worth it.
[nbfc5t3] (score 4, diepte 0) Shoes for crews?
[nbffoyh] (score 4, diepte 1) ^^
[nbi9maw] (score 4, diepte 0) Hoka Bondi SR! Definitely on the pricey side of the spectrum but worth it in the long run. Non slip, incredibly plush, easy to clean. And they recently released a bunch of new colors!
[nbfdy9h] (score 3, diepte 1 OP) I couldn’t find any I liked when I look awhile back but I’ll look again. My only issue is I’m scared it’s gonna be hard to return em. Like Snibbs has a policy that if they’re worn you can’t return em, well I don’t know if they’ll flare up my issues until after I wear em lol.
[nbgr3u0] (score 3, diepte 1) Shoes for crews always hurt my feet and never lasted more than 6 months for me.
[nbfl7k2] (score 3, diepte 0) I wear crocs for work.  I love them.
[nbfsanl] (score 3, diepte 0) I also wear vans on off days and have plantar fasciitis. I’ve been wearing the Hey Dudes for work. I really like them. They have more support than regular hey dudes and the non slip is really good. I work in a burger spot so greasy and I can run through the kitchen no problem.
[nbz5ilw] (score 3, diepte 0) Hoka.  They only make one shoe that is slip resistant.  (it's the only show that has SR in it's name
[nbfa4y8] (score 2, diepte 0) I had good success with Walmart’s Tredsafe line. Comfortable, anti-slip, and cheap as chips.
[nbfbn76] (score 2, diepte 0) SAS shoes cured my plantar fasciitis when nothing else would, but they cost a damn fortune.
[nbffhqf] (score 2, diepte 2) I’ve never had to return a pair but I looked up the return policy online and it seems straight forward even an option to get a new pair before you return the first pair
[nbg9209] (score 2, diepte 3 OP) I’m a very short dude who’s chubby. I wear a size 5 men’s but always have to get a women’s for non-slips as most companies don’t make a M5. My feet are also wider so women’s shoes don’t fit, cus apparently women’s feet are like 2 inches (maybe exaggerated but I’ve seen some narrow shoes) across the arch. It’s a constant struggle cycle.
[nbkb2ik] (score 2, diepte 4) hey my friend, as I said, I am not a spokesman or any way affiliated with Shoes For Crews, but maybe e-mail them? they may be able to help. they are very service-oriented and honestly how well they interact is 90% of why I use their services.
[nbmk9z5] (score 2, diepte 2) Shoes for Crews has the return label already on the shipping box they send you. You can wear them and if you hate them, you fill out the online form and put in the return shipping info. They credit your money back or if youre exchanging, they'll send out the new pair as soon as they have the info. It's really quick.
[nbz6fvr] (score 2, diepte 2) I ordered the wrong size one time.  I called and they said they'd send out the right size.  I got busy and ended up getting the replacement shoes before I event sent first pair back.

I think they're a solid middle ground in shoe for the industry.

I've learned there's 2 things in life that you never want to skimp out on for sure, is your shoes and your mattress.  So go for one of the top end brands.  I personally recommend Hoka
[nbh6zqy] (score 2, diepte 1) Look on Poshmark. I got a pair of black non-slip 2.0 XP danskos that were practically new for 60 bucks the other day.
[nbfpunc] (score 2, diepte 0) I got the Sketchers Women’s Summits Sr Food Service Shoe in the non slip slipins and they take a couple days to wear in but now I love them. I have chronic foot pain because of previously broken metatarsals and damaged ligaments, so proper footwear is an absolute must for me! I also generally work 9-10 hrs/day. They’re a little pricey but my last pair was on the lower end (less expensive, also not non slip) and they lasted me almost a year.
[nbgevkn] (score 2, diepte 0) I’ve had really good luck with Sketchers 
They are kind of dorky looking but I don’t care cause my feet and back so really well with them. If I wear like cans or something like that I get shin splints from a long shift
[nbgz2c8] (score 2, diepte 2) Get shoes that lace up. If the laces have an optional set of hoes higher on the foot, you can make them tighter. 

Turn them upside down and look at the tread to see if it’s grippy. 

And make sure that you walk around in them in the shoe store, on floor, not just carpet. 

Many years ago, when I was in nursing school, I saved up from my waitressing job to buy a pair of Earth Shoes for my clinical days. 

The had negative heels, supposedly to imitate the way your heels sink in, walking on sand. 

They cost a lot. And were so horribly uncomfortable! 

I learned to buy she’s that were supportive, first and foremost. Because when you’re on your feet most of the day, that’s the crucial part. Non slip is optional.
[nbkfsdk] (score 2, diepte 1) Holy shit expensive, but the most comfortable shoes I have ever worn.

Fully waterproof too.  When my Hotel's pool pump exploded, I walked through 2 inches of water to shut it off at 3am.   Totally dry feet.
[nbibadq] (score 2, diepte 0) Might be worth it to look into shoe insoles if you haven’t already to help with the plantar fasciitis pain, regardless of which shoe you end up with! Dr. Scholl’s certainly has affordable options, anything that lifts the heel just a bit should help with some of those symptoms ideally.
[nbot0ti] (score 2, diepte 1 OP) I have to specifically have non-slip/slip resistant ones. No particular brand but yeah.
[nbpbm0e] (score 2, diepte 2) Darn, sorry
[nbs3qj8] (score 2, diepte 0) Dr Scholls has some non slips plus I add my own insole 👍🏻
[nbyns7w] (score 2, diepte 0) I found brand new ass Red Wing Oil, Sip and Slick resistance for $20 at a thrift store. 
The same shoes on the site? Priced at $175!!!!! And they've done exactly what they needed to do.
[nbg7nng] (score 1, diepte 2) shoes for crews my lad (lady). they will last almost forever and are rated by members of the Service Industry so you get informed reviews. for example, I am a very small guy with huge feet that are very narrow. i’m 5’8” and wear men’s 11’s but always suffered because my feet are narrow. but SFC has a model (Merlin I think) that fit me perfectly.

no, not a spokesman or an ad or AI. This is the honest truth.
[nbjnt8m] (score 1, diepte 2) Same for me.  I like the styles but the quality was iffy for me
[nbkk3tu] (score 1, diepte 1) And they make tennis shoes styles now! I just bought my 3rd pair
[nbkri72] (score 1, diepte 1) I came here to post this.  Not only did my feet not hurt, they are slip resistant, and improved my posture improving overall body performance especially when working a double.  There was a break in period for me about one week.
[nbkzxr5] (score 1, diepte 1) Dansko FTW!
[nbt4s01] (score 1, diepte 1) Yup, also Dansko. Recommended to me by a nurse. My shifts are 9-10 hours long and I feel better than when I worked 5 hour shifts in sneakers
[nbfuqgt] (score 1, diepte 1) Same. I have two pairs and I love my Crocs. I don’t slip and my feet never hurt after work - even when I pull doubles.
[nbgeztz] (score 1, diepte 1 OP) Have a pair that’s brand new and they slip like crazy. Kinda disappointed because I spent $100 on them.
[nbotagg] (score 1, diepte 3 OP) Mine lace up. The tread on the bottom is just slippy which is odd cus they’re rated and stated to be non-slip. Keep about falling by the dish tank.
[nbt6cus] (score 1, diepte 4) I get it. But walking a LITTLE more slowly in places you know are slippery can help. 

I worked as a waitress most of my time in college. It’s in many ways a thankless job, isn’t it?
[nbh0set] (score 1, diepte 0) https://www.target.com/p/timberland-pro-men-s-soft-toe-radius-maxtrax-black-raptek-pop-athletic-work-shoes-11-5-wide/-/A-89442443?TCID=OGS&AFID=google&CPNG=Shoes+-+Target+Plus&adgroup=96-20
[nbhdsjd] (score 1, diepte 0) Skechers makes non-slip. That's what I've been using for years.
[nbi1wj4] (score 1, diepte 0) I'd say armadillos (I currently have generic armadillos, but I'm ready to pay a little extra for the real deal. I wasn't sure I'd like them, but I absolutely love them). I also want to try Hey Dude work shoes. Skechers absolutely kill my feet. I hope you find what works best for you
[nc5chfe] (score 1, diepte 1) I bartend and have shifts upwards of 12+ hours routinely, and these shoes are the only thing keeping me alive
[nbiijue] (score 1, diepte 0) https://www.redwingshoes.com/worx/essentials-05187.html

I bought these (mens) shoes recently and I like them. They are heavy, though. I would also recommend orthotics or a specialized insert for your plantar fasciitis. They haven’t broken in as quickly as I would have liked, but they are sturdy work shoes.
[nbk1aqx] (score 1, diepte 0) Sketcherswent downhill for me. 
I got hoka sl, expensive but worth it. So far still nonslip and comfy 6 months in
[nbl2nvb] (score 1, diepte 0) Try Alegrias! I love mine. They are nonslip, comfy, and cute.
[nboej5s] (score 1, diepte 0) Are you required to buy specific non-slip shoes? We're allowed anything with a treaded sole. I've had great success with Nike and puma running shoes. They're easy to find in all black (required for me), they're lightweight, and have a mesh top for breathing. A shoe store near me always have a buy one get one half off deal going. So they come out to around 40-50 bucks a pair. I typically get a bit longer than a year out of a pair.
[nc1m423] (score 1, diepte 0) I bought these through Shoes for Crews. Best shoes I've ever had. You might find them ceaper somewhere else.

