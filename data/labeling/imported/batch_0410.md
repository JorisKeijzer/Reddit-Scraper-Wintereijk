# Label-batch batch_0410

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
Schrijf het resultaat naar `batch_0410.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: vlmd9g, unebie, 1ibsfwr, n2j9li, 1v57blc, i6bk9b).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD vlmd9g ===
SUBREDDIT: r/FASCAmazon
DATUM: 2022-06-27  SCORE: 36  REACTIES: 30
TITEL: Anyone else feet hurt cause of Zappos?
POST (source_id=post):
I work in shipdock and I can’t take it anymore. I walk 20 miles a day as a PG, water spider or loader. Everyday I wake up I hate going into this bullshit job where I’m in more pain then earning money. There no jobs around me and if there is it’s at Panda Express where they advertise you $19-$20 a hour but will only give you 24 hours a week. I need to quit this slave bullshit job

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[idw43tu] (score 12, diepte 0) I walk anywhere between 16 to 23 miles a day on the dock and I pick up as many extra hours as I can get. I've always worn safety shoes. 

Here's what I would do:

Go to a podiatrist. It's paid for in your benefits. They will scan your foot and make a custom insole for your feet that's basically indestructible. Also, get some thick winter socks and wear two pairs at a time. It helps. Finally, pay attention to your nutrition. Eat some gummi multivitamins, drink a lot of water and get some electrolytes from Amcare. You can do it if I do it.
[idx60ut] (score 8, diepte 0) Try Reebok work. Those are the only comfortable pair I’ve found. Real light weight and breathable.
[idw4v7t] (score 7, diepte 1 OP) Thank you! It sounded like I was being a bitch but I really just needed advice or a solution. Thank you again!!!
[idw83bt] (score 7, diepte 0) Feet neck back everything lol going to the chiropractor tomorrow and I’m only 25 🤦🏼‍♂️
[idwno3y] (score 4, diepte 2) Oh I'm glad to help. 😊 I had been working for UPS before coming to Amazon and had steel toe boots there, but the amount of walking and length of shifts made composite toes the right choice for Amazon. So far I've had pretty good luck with Reebok and I just got a brand new pair of boots with a side zipper so I don't need to bother lacing them up. They even look nice so I don't feel weird wearing them in non work settings.

But again, I'd definitely use your insurance to see a podiatrist. They can give your feet the lasting protection they need and can give you advice on how to care for them. Although I wish the company paid more to it's workers, when it comes to health benefits Amazon really is doing a good job.
[idwby14] (score 4, diepte 0) I went to the web site twinkle amber. I bought my safety shoes Jefferies. they are a composite safety shoe. order 1 size up. lots of cushion, flexible,and breathable. no breaking in the shoe ....so comfortable and I walk 15 miles a day.
[idwe0nc] (score 4, diepte 0) I keep returning them and trying a new pair and getting the shoe covers. You can buy shoe covers on Amazon and i might buckle down and do that. 

I have wide feet where I stretch women's wide shoes so I've been trying men's wides however I need a 6.5 ir 6 in mens and for some reason most men's shoes don't run that small for wides. I've tried a 7 but it's too big. I feel like a damn duck. Shoe shopping makes me depressed as it is.
[idz12d9] (score 4, diepte 0) Ship dock is brutal. I’ve been on the injured list for almost a month and agree with everything you say about the walking and the pain etc… I don’t know if I’m going back?
[idwrx01] (score 3, diepte 0) If you don't like shipdock you could try applying for a transfer through AtoZ to a job which requires less movement, I was in OB psolve for a year and a half before transferring to ICQA. I was cross trained in SD, and I've got huge respect for anyone who can do that for 40+ hours a week.
[idxf7l3] (score 3, diepte 0) My Zappos are falling apart right now, and I cannot afford to replace them.
[idxxtav] (score 3, diepte 0) Got my damn heals cracking and blisters cuz those fucking things. It’s crazy
[idy8hbd] (score 3, diepte 0) Timberland and puma are the only brands I mess with regarding safety shoes. I’ve had a total of 5 pairs of safety shoes over the last few years and the first pair I got cut my feet up and made them bleed. I swore I wouldn’t mess with them again. Then I ordered a pair of puma sneakers and they felt good and I ended buying a pair of puma boots for the winter. Completely changed my mind on safety shoes. They are heavy but comfortable and I can stand 10+ hrs in them. No cuts, blisters or swollen feet. Just got a pair of timberland pro toes and broke them in yesterday at work, which I shouldn’t have done but my feet are good to this morning.
[idw5rjp] (score 2, diepte 0) I got brooks and wear slip on covers. My feet don’t hurt anymore. Before It felt like I was walking on nubs and two of my little toes would go numb half way through the shift. I was told you can also return your zappo shoes as long as it hasn’t been a year and they’ll also take them back pretty worn out. You can also return them at kohl’s. Probably faster than sending them through Zappos and waiting which took a few weeks.
[idw8ia8] (score 2, diepte 0) Yes it felt like I was walking on fire regardless of having an insole and cushioned heel grips. They’re cheaply made. Trash.
[idw8w3g] (score 2, diepte 0) I’ve been wearing the rebok boots been decent for me
[idw99hq] (score 2, diepte 0) I don't even wear zappos they were really messing up my feet
[ie033tg] (score 2, diepte 1) The padded area (would be the palm on a hand) below my toes blistered so bad fron the reebok work ones :'(
[idxl55w] (score 2, diepte 0) It’s not just you! I also work ship dock. Worst days are when I was put on carts or waterspider/load. Even on days I do Vista and Tranship I’m at about 34k steps. Maybe try to ask for induct half your shift to give the walking a break. However standing still sometimes feels worse than walking. I currently have the pair of Pumas off Zappos. I don’t really recommend them. I use 2 pairs of socks, dr scholls insoles, and several waterproof bandages on areas that rub. I was using duct tape for awhile but had to lay off cause it was too harsh on skin. I also have preexisting Peripheral neuropathy in my toes so I purposely walk funny to avoid sharp pain and provably makes things worse in the long run. You’re not a lone. Find a better job!
[idztlm3] (score 2, diepte 0) I tried 3 or 4 different shoes from zappos. I ended up buying some Irish setter ramsey boots from the redwing store. They have much more support than anything ive gotten from zappos.
[idw1v5j] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[idxrgou] (score 1, diepte 1) Legit my first pair- my feet didn’t hurt, but I felt it in my knees and hips- 2 days later my SI joint went out, and I was flat on my back out of work for a month. All from these stupid fucking shoes.
[idxra0t] (score 1, diepte 1) We were told the shoe covers are a temporary solution only and won’t be permitted for daily use.
[ie1ynsy] (score 1, diepte 2) If i keep having to return them what are they going to do? I can show them it's been weekly
[idyr9gr] (score 1, diepte 1) These are what I used with a pair of the Dr Scholl's insoles
[ie200kk] (score 1, diepte 1) Just get another free pair. Most locations rest it in june.
[idzr1wr] (score 1, diepte 0) Honestly I’d say buy another brand not from zappos almost everyone at my old site had to including me the shoes are so bad
[ie00htw] (score 1, diepte 0) Yeah I have the Reebok flex weave, no inserts, and they suck. I've gotten blisters on my heels before, but for the first time in my life I managed to get one on the side of my big toe from these shoes
[ieaf62b] (score 1, diepte 0) It felt like someone stabbed me in my feet. I ended up wearing my own comfortable shoes and I ordered steel toe safety shoe covers. I just quit yesterday so I’ll probably give them away to someone
[idwheyi] (score -1, diepte 0) I have got 2 pairs now and both pairs started falling apart the first day. Admittedly ones issue was just cosmetic but still, the first day
[idwvwfz] (score -1, diepte 0) Yeah them shoes are so uncomfortable

=== THREAD unebie ===
SUBREDDIT: r/Construction
DATUM: 2022-05-11  SCORE: 0  REACTIES: 30
TITEL: What do you wear when you’re working all day to keep your feet comfortable and protected?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i87lv3v] (score 8, diepte 0) Crocs
[i87od5g] (score 6, diepte 0) Been wearing Thorogoods for the last year and a half with the insoles they came with. Best boots I've owned so far.
[i87fai6] (score 5, diepte 0) Shoes.
[i880n5v] (score 5, diepte 1) Composite is worth the price. Lighter and if you're in a cold climate mu h more comfortable.
[i87y01z] (score 5, diepte 0) Work boots until I get in the apartment buildings, then i change to sneakers. Against our safety rules but the facist safety people will never catch me, I'm super fast in sneakers.
[i87jvhk] (score 3, diepte 0) Boot
[i87pb3v] (score 3, diepte 0) Red wings always with a steel toe
[i87ovmp] (score 2, diepte 0) Leather steel toe.

However, as they get worn down, I feel the edge of the steel toe part actually rubbing up against my foot. Can get painful after a few hours. I just have to take my boots off and readjust the steel toes, and I'm fine.

I might try out composite toes on my next pair.
[i87p9zb] (score 2, diepte 0) I can't say enough nice things about Timberland Pro boots. I've tried all the cheap one and some really pricey ones and they have all failed me in some way. I've been working trades for 20 yrs and will NEVER buy anything else then my Timberlands. The one thing I suggest is making sure the boots fit the job.
[i88u8yw] (score 2, diepte 1) I own 4 pairs of Timberland Pros. I get free boots every year. I have winter and summer boots, so my alternating has them last a long time. I get my new boots and store them away until needed. Just keep loading up my closet with more haha.
[i887zf6] (score 2, diepte 0) I rotate between hi-test square toes, throughgood moc toes (both steels) and some couple pairs of redwings (non steel toes for less dangerous days).  Always with wool socks in varying degrees of thickness.  Foot comfort is one of my top concerns when getting dressed in the morning.  I rotate so the boots can dry completely. Clean and mink oil them about once a month.
[i88gdgx] (score 2, diepte 0) Bought a pair of Timberland Pro-Boondock composite toe about a month ago . Comfortable boot but feet hurt after standing on concrete all day
[i87l2nq] (score 1, diepte 0) Salomon XA pro 3D and arch support
[i88atzs] (score 1, diepte 1) I've got 2 pairs. MOC toe pull on and tan leather pull ons. Use to wear nothing but Ariat and I'll never go back to anything but Thorogood. Best damn boots I've ever owned and most comfortable!!!
[i87rbt6] (score 1, diepte 0) Honestly duck boots
[i87s0nb] (score 1, diepte 0) Boots and socks
[i87v519] (score 1, diepte 0) Shoes
[i87xenb] (score 1, diepte 0) Royer boots are extremely comfy
[i87yogm] (score 1, diepte 0) Royer composite ;)
[i87z2s5] (score 1, diepte 0) Probably gonna get yelled at for this, but I switched from work boots to Chuck Taylor Street style shoes for over a decade, most comfortable shoe ever.
[i884n4k] (score 1, diepte 0) ummm have good boots?
[i888f1q] (score 1, diepte 0) Wolverine I-90 with BOA laces, best boot I've purchased to date going on 1.5 years

https://www.wolverine.com/US/en/i-90-epx-boa-carbonmax-6-inch-boot/018471961096.html?utm_source=google&utm_medium=cpc&adpos=&scid=scplp018471961096&sc_intid=018471961096&gclid=CjwKCAjwve2TBhByEiwAaktM1D20zoG5JsRyFgi8alUtvYO2bAYLwqoME8NfeebZoDFPSK5H0DCjFxoCzq8QAvD_BwE&gclsrc=aw.ds
[i88enxz] (score 1, diepte 0) The answer is shoes bill
[i88evb4] (score 1, diepte 0) Simple high top, steel toe, $60 walmart... last a year.
[i88s8pw] (score 1, diepte 0) Hey dudes
[i88zhsq] (score 1, diepte 0) Ariat square toe work boots (no steel toe, kick me off your site if you feel lol)
[i89fcjt] (score 1, diepte 0) I have Thorogoods but seriously I wear la Sportiva bushidos most of the time. Running shoes are so much more comfortable to wear all day.
[i8cuv2r] (score 1, diepte 0) Dewalt hydrogen comfy as.
[i8e0roq] (score 1, diepte 0) Air max 90s
[i88br85] (score 0, diepte 1) This

=== THREAD 1ibsfwr ===
SUBREDDIT: r/Construction
DATUM: 2025-01-28  SCORE: 8  REACTIES: 30
TITEL: Why do the backs of my heels hurt so bad after a day of work, and how can I help them?
POST (source_id=post):
Hello, I'm a carpenter who is new to the industry. I've been working in my current position about a year and a half, and, most days, after a day of work, the backs of my heels hurt so badly that I have to turn my feet to the side when laying in bed at night so that I'm not applying pressure to the heels. It's not the worst pain on earth or anything super dramatic, but it is painful. I'm like 98% sure it's not Plantar fasciitis as that applies to pain on the bottom of the heel, and mine is at the back. If I had to use a word to describe the sensation, I would use "fiery". Touching the backs of my heels causes a burning sensation. i'm not having issues with blisters or anything that would suggest rubbing.

My shoes are an appropriate size for me, I believe. I think the issue is just being on my feet all day because they are very sore. Are there some kind of shoe inserts I can use? Is this something I should be concerned about? I would be grateful for any recommendations.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m9ktkcx] (score 15, diepte 0) It's your sciatic nerve. Look it up,  and stretch it out.  Also make sure you have really good boots with insoles. It's the best tool you can buy.
[m9kv1l5] (score 6, diepte 0) New Boots
[m9l6h7m] (score 5, diepte 0) It's definitely not something that you'll just get used to, that is not normal.
[m9l06te] (score 4, diepte 0) Try boot inserts. The ones that come with the boots are usually garbage. I had the same issue when I started. It still happens sometimes but nowhere near as bad.
[m9kw12p] (score 3, diepte 0) Buy good boots, personally I highly recommend JK Boots or Red Wing Heritage.
[m9kxc2i] (score 3, diepte 0) Dr.Scholls gel inserts
[m9l1nzj] (score 3, diepte 0) Get X-rays done of your heel bones (the calcaneous bones). I had a similar sensation for a couple of years. Had to take my shoes off to drive home after work. The back of the heel bones where the Achilles tendons were attached had been "over worked" and had tried to reinforce themselves by growing extra bone. The back of the calcaneous is supposed to be smooth and rounded, but in my case, the bones looked all jagged back there. That was what was hurting me. I was a carpenter for 45 years.
[m9lfyin] (score 3, diepte 1) Probably correct. People are suggesting things that are wrong.


This is called a haglund deformity, I have it in both heels. Much worse when I'm working on ladders all day.
[m9mwsrf] (score 3, diepte 0) Idk if anyone has mentioned Heel spur, we all have them. Usually hurt if you’re standing and working a lot, also if you’ve gained or lost a few pounds it could also trigger pain. Always best to have some comfortable shoes/boots that don’t cause any pain.
[m9lh26z] (score 2, diepte 1) This sounds right. Probably he's compressing his lower back a lot moving material or hunching to get tools into position. He's lucky enough to not have legit sciatica but gets the heel thing instead.



It doesn't sound like Achilles tendonitis or pump bumps/heel spurs, both of which I get. That pain is more like you've been hit with a hammer in the back of your heels when you've sat down for a while, not burning.
[m9ra52o] (score 2, diepte 1 OP) Thank you. It looks like this is likely. I spent a while last night doing stretches for sciatic nerves, but didn't notice any lifting of the pain. Weirdly though, it feels like my heels are much better today. Most stretches seem to provide relief quickly, so I'm a bit uncertain as to whether it helped me. Any thoughts on this? Would it make sense to have a delayed response to the stretches?
[m9m8j6n] (score 2, diepte 2) Got it too. Sucks. Was my first thought when I saw OPs post
[m9lk9il] (score 2, diepte 0) Could be sciatic but I’m going to throw another idea out here.

I have a wide toe box but narrow heels. Think duck feet but not as pronounced. It’s hard to find boots that fit my toes but is still snug on my heels so they don’t slip. Aside from finding a style that fits your foot, consider lacing your boots to lock in your heel and reduce/eliminate friction. I also recommend wool socks. Good luck op
[m9m9oo6] (score 2, diepte 0) Get a routine of stretching out your feet and orthotics are your friend.  I was lucky enough to luck out with Dr Sholls heavy duty so now I'm that weirdo looking to buy them on sale at CVS all the time.
[m9uza7h] (score 1, diepte 2) It's absolutely sucks, I still get that sharp pain if I don't stretch daily, or if I wear my slip-on house shoes too long. I do have my lower back cracked by chiropractor once a month, which helps to. 
I wish I could tell you it's goes away but I've been dealing with it for couple of years.  I just learned to control it better.  Plus, I'm 54, so nothing heals easily anymore. 
Look up sciatica stretches on YouTube.  And replace all your shoes/boots with really good insoles.
[m9yi0d9] (score 1, diepte 2) You might want to look into getting better insoles. I used to have a lot of foot pain from wearing work boots. Went to a pharmacy and saw a machine that you stand on to measure your foot and suggest an insole for your feet that’s on a rack next to it. I don’t remember which pharmacy chain it was but it was a huge difference for me. Later I went to a podiatrist and he got me custom insoles since my insurance covered it.
[m9ku2g1] (score 1, diepte 0) I had lots of issues with wearing socks that were too thin. 

Sounds like chafing to me or athletes foot.  

Get some socks meant for work boots that are moisture wicking.
[m9nfb61] (score 1, diepte 1) I always wear two pairs. That way , if there is friction against the inside of the boot , the two layers of fabric will rub against each other instead of my skin. The outer layer sock rubs against the boot and the inner sock slides against my foot .
[m9ngnps] (score 1, diepte 2) Or just wear one proper pair of socks lmao that sounds like a recipe for sweating my feet off.
[m9lg3jh] (score 1, diepte 1) Plantar fasciiitis doesn't cause pain in the back of the heels.
[m9n0stt] (score 1, diepte 3) I think he maybe has a specific type of sciatica. It can bypass your leg/legs and attack your heels.


I remember looking into the surgery for what I have, and it's not only gruesome and risky, but it puts you out of commission for months because they have to grind really close to your Achilles. 😬
[m9n109y] (score 1, diepte 4) I used to work in an OR. Def a surgery that'll take you out for a hot minute.
[m9l97v0] (score 1, diepte 0) Bursitis. Is there a lump?
[m9mrqij] (score 1, diepte 0) There is a possibility that you might have something called Severs Disease. I had it bad as a kid, and if I'm walking (fast) on concrete or asphalt, all i can feel it come on. It is where when you walk, you step so hard that these microscopic tears in your Achilles happen, and every time you have any weight on that foot, it hurts. DEFINITELY, get yourself those concrete workers boot with a proper insert.
[m9muza3] (score 1, diepte 0) -See a doctor

-But while you wait, buy those $27 Darn Tough work socks with the super-thick soles

-And also go into a boot shop with those thick socks on. Call ahead to make sure the owner or another knowledgable person will be working that shift. When you get there, discuss inserts, and have them help you choose a style different than what you're currently using and verify the correct size with socks and possibly also inserts

Improving your footwear situation won't cure whatever medical thing you are dealing with, but it will remove additional factors that are making medical thing worse
[m9n6icm] (score 1, diepte 0) 70 dollar boot inserts from super feet
[m9ncozi] (score 1, diepte 0) Go see a foot doctor. I have the same problem with my feet. I don’t want to give you the same advice my doctor gave me because I’m not a doctor.
[m9obry2] (score 1, diepte 0) Honestly if you spent less than 120$ on boots that's your problem.

Everyone has a brand they like better. Find one that fits your feet the best. I go with wolverines.
[m9or1vr] (score 1, diepte 0) Gel inserts, changed my life.
[m9pbotp] (score 1, diepte 0) What about the bottom of my heal ??
Just my right foot. Hurts to walk on it at night and hard to get going first thing in the morning.
[m9rgrqa] (score 1, diepte 0) Learn to walk better I wear 0 drop. No cushion on the heal and never have pain or get boots that better suite your walking style like softer thicker heal
[m9kyjq5] (score 0, diepte 0) Look into plantar fasciitis

=== THREAD n2j9li ===
SUBREDDIT: r/Plumbing
DATUM: 2021-05-01  SCORE: 1  REACTIES: 30
TITEL: Steel toe work boot suggestions.
POST (source_id=post):
Hey fellas,

I'm looking to grab a new pair of work boots. My current ones are annihilated and the final straw for me was having to go into a pit underground beneath a train station the other day and coming out with my socks black as tar and the inside of the boot soaked. I'm also having really bad foot pain after long days, so I think the insoles are shot too.

The last few years I've just been buying fairly generic stuff but I find it doesn't last or starts to wear down on the heavy duty jobs quickly. A few friends in the trade recommended Blundstones, Red Wings and Timberlands. Cost is irrelevant - I am willing to spend the money for something that will benefit my feet in the long run, are comfortable, and have longevity. One of my mentors in the trade always told me when it comes to your feet don't skimp the f*** out, kid - wish I listened to him sooner lol.

Any suggestions / personal experiences would be great.

Cheers!

EDIT: Thanks for all the suggestions, I ended up grabbing a pair of Blundstones. Cheers ploombers!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gwjlolp] (score 5, diepte 0) Redwing. 

The local redwing store, oils, and relaces my boots every time I take em in. They replace broken speed lace thingies. Routine maintenance on your boots is critical. They can get resoled, but I've never had it done.

I usually get 3-5 years out of my work boots. The issue pair I mow the lawn in and do yard work, are probably ten years old. Still comfortable
[gwjlphl] (score 3, diepte 0) Red Wings are good boots. That’s all I ever get.
[gwjk57p] (score 2, diepte 0) I've been wearing Caterpillar boots for my last few pairs, haven't been disappointed
[gwlgs6n] (score 2, diepte 2) Literally look for a redwing store. I don't think they're available anywhere but a redwing store, but I could be wrong.

It's cool when you go to the store. You tell em what you do for a living, they'll give you some options based on your needs. You need safety toe, composite or steel, water proof, etc etc, they'll give you a few options that should fit your need.
[gwnv4y1] (score 2, diepte 4) I believe redwing is based out of Minnesota, which is almost canada. 

Good luck man
[gwjlsnh] (score 2, diepte 0) I work around Lake Michigan year round so my boots are CONSTANTLY getting soaking wet I've tried so many different pairs. The best that I've found so far for reliability, longevity and water proofing would have to be the Timberland pro boondocks waterproof if you like lace up boots. Or, if you like pull on boots it would have to be the Ariat catalyst vx wide square toe.
[gwjouhr] (score 2, diepte 0) After crawling under a church and several houses already my cheap Brahmin Walmart boots are hanging on for life. I’ve been looking for a good sturdy pair of waterproof boots too that don’t cost a small fortune.

I had thought about wearing cowboy boots but figure with the houses etc we occasionally have to get under those will probably get torn up in short order too.

Gel insoles are a must for work boots though 👍
[gwnufbn] (score 2, diepte 3 OP) Nice! Yeah I grabbed the Dr. Scholls memory foam "Work" insoles yesterday.
[gwjv95v] (score 2, diepte 0) I have keens at the moment and I’ve had carhardt and red wings. Any of those are great boots.
[gwjzmtv] (score 2, diepte 0) Ariats all day every day
[gwlbhcx] (score 2, diepte 1 OP) Never heard of this brand.

Quick Google search: Damn, these are some nice looking boots. Almost don't want to wear them on a construction site hahaha
[gwk1woc] (score 2, diepte 0) Rocky - hands down
[gwkhg9g] (score 2, diepte 0) I wear Keen brand 8" tall w/ composite hard toe and the extra toe cap.  $200, and I'm into my 3rd year in them.  I've had to reglue the rubber toe cap on both of them, but the repair has held up well.
[gwlalha] (score 1, diepte 1 OP) I tried a few pairs of Cats a few years back when I was an apprentice, wasn't a big fan to be honest. Appreciate it though!
[gwlbvb7] (score 1, diepte 2) Crazy. I had a pair of 8" lace ups, and now I got the slip on style. Both have held up well. Maybe I'm used to trash boots.
[gwlap8t] (score 1, diepte 1 OP) I heard they are amazing, but the stores near me that sell construction gear didn't have any. I'd order online but I needed a new pair for Monday. Cheers!
[gwnuhgz] (score 1, diepte 3 OP) None around me brother, the only ones in Canada aren't in my province.

Thanks for the suggestion nonetheless.
[gwnv4y0] (score 1, diepte 4) I believe redwing is based out of Minnesota, which is almost canada. 

Good luck man
[gwnvcck] (score 1, diepte 5 OP) Cheers buddy, I ended up getting a good pair of Blundstones for the time being. Maybe for my next pair I'll order the 'wings in advance.
[gwlaqfb] (score 1, diepte 1 OP) I heard they are great, will look into that!
[gwlau20] (score 1, diepte 1 OP) I'll look into the Timbs, they came very highly recommended from others as well. And as plumbers, you can't go wrong with waterproof.
[gwlayty] (score 1, diepte 1 OP) Hahah yeah early on in my career I just got cheap boots as well because I figured hey, they're gonna get destroyed anyway. But now that I'm a journeyman and can afford to splurge for some comfort I figure might as well.

What insoles do you recommend?
[gwm90zl] (score 1, diepte 2) Yeah as an apprentice I’ve been fairly quickly learning what works and doesn’t work tool and clothing wise from the service side of the trade.

My nickname around the shop is “the flash”. I’m the dude that shows up underneath a house or in a dark space with the biggest brightest badass flashlights around and light the place up like broad daylight.

It’s actually pretty funny because the bosses had been using mag lights with the led’s on them but now they are using mine more and more lol.

Insoles I go with some good old dr  scholls dual gel/memory foam ones and they are pretty damn comfortable not going to lie. They are around 12 dollars at Walmart but worth every penny.

Also picked up some ozark hiking boots that are waterproof to try out and see how well they hold up to abuse 😁👍
[gwo55ol] (score 1, diepte 4) That’s good stuff 👍
[gwlbbsx] (score 1, diepte 1 OP) Cheers man! Yeah I don't really have any serious chronic foot problems like plantar fasciitis but I know a few friends in the trade who do. My foot pain is more from wearing these worn, destroyed boots I got now 9-10 hours a day either climbing ladders or on a scissor lift. 

Someone else mentioned Caterpillars in this thread but my personal experience with them hasn't been great. But you're not wrong when you say you should be comfortable in what you're wearing at work.
[gwlbcto] (score 1, diepte 1 OP) Cool, I'll look into Keens as well. Thanks!
[gwm5rw1] (score 1, diepte 2) They hold up well. I would never go back. I just could never get a pair of red wings to last a year. Just my ten cents. I also have fucked up super wide and tall feet and they make all widths.
[gwlbmhz] (score 1, diepte 1 OP) I've heard of this brand, but I live in Canada so I'll save this as an absolute last resort as no sellers here I'm aware of carry them. I'd have to pay from shipping from the US. Thanks nonetheless!
[gwlbiio] (score 1, diepte 1 OP) Cool I'm gonna look into Keen as well. Thanks!
[gwnuqh1] (score 1, diepte 0 OP) Thanks for all the suggestions fellas, I was gonna go with a pair of Redwings but there were no stores anywhere in my region (all of them are out in western Canada) and I couldn't wait to get a pair shipped + I'd want to try them on. 

I ended up going with Blundstone 168s, they are hella comfortable and I hear they last long as well.

=== THREAD 1v57blc ===
SUBREDDIT: r/Teachers
DATUM: 2026-07-24  SCORE: 1  REACTIES: 30
TITEL: Cold Feet
POST (source_id=post):
I’m 23, this would be my 4th year. I honestly don’t know how I’ve made it this far. Now I’m getting “war” flashbacks and idk if I can do this again. 

Last year I almost quit, stopped showing up and almost submitted my resignation. Only the guilt kept me there. No thank you’s from kids last year. Didn’t realize how much I needed those appreciation cards until I didn’t get any.

And my coworkers think I’m a piece of shit for taking days off. As a guy struggling with mental health it’s seen as being lazy, idk why but for women everyone understands. I just used my PTO and now I’m treated like a bad person, like, that’s what PTO is for.

Kids hate math when I’m trying to teach them 8th grade but they’re on a 3rd grade level. Like what do they expect? And they hate me for it. They’re lucky I’m even there. Math is hard enough. Most teachers can’t even do 8th grade math, let alone teach it, no offense. And I’m the only one with an actual math degree in my school.

My health is still cooked, can’t even enjoy the summer bc of my TMD (jaw), can’t imagine going back into the war zone. 

Should I quit now before the year starts? I told my principal I’d be there next year but man, idk. The guilt of leaving always stops me from taking the jump. No other job has the time off that we do, so idk what else I could do. Just be homeless I guess.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ozghzoq] (score 17, diepte 1) No, it’s not possible to teach at 19 in the United States. At least not at a public school.
[ozgjdge] (score 12, diepte 2) This is the second post on this sub I’ve seen where ages don’t line up to the scenario. Maybe a bot? I don’t know.
[ozghqu7] (score 8, diepte 0) Sorry for off-topic but does it mean that teachers in USA start professional at the age of 19? How does it work? I mean do you get your master degree at the age of 19 is it difficult to reach it at such a young age?
[ozghuok] (score 8, diepte 0) The fact they hired a 19 year old as a teacher is fucking insane as hell
[ozgi26c] (score 8, diepte 0) There ain’t no way….you were a teacher at 19??? Or were you some sort of para or aid or something? No way you’re 4 years of teaching in at 23
[ozgkvj5] (score 4, diepte 0) A math degree, and a teaching degree, both obtained by 19? Gonna ignore that. You don't have anything going for you there other than it is familiar and you presumably live near it. In my experience across many workplaces, you should only pick one type of hell, be it the work, the clients, the start time, the hours, your coworkers, or your boss. Other personal advice is don't choose the last two to be bad, you can go through hell if you've got friends, but unsupported heaven can seem mid, the people are important. So i'd say reroll your workplace see if you get a better situation.
[ozgn3rh] (score 4, diepte 0) Go to high school and find a better school. I switched a bunch of times. Math can afford to do that. Middle school sucks unless you know what youre doing.
[ozgve1t] (score 3, diepte 2) Even so, that is very young to be teaching, especially 8th grade.
[ozgpar3] (score 3, diepte 2) Lying about how long you’ve been teaching is a weird thing to do. Lying about that at your age is weirder because the math makes no sense, and it’s so obvious that it’s the main thing people will fixate on instead of your actual problem. 

Cut it out. Don’t do it here, and don’t do it in your real life. 

Stop with the sexist bullshit while you’re at it. By your own admission you stopped showing up for work. People judged you for that, not because you’re a man with mental health problems. 

Bottom line: I think you haven’t addressed the issues that led you to this place, and if you don’t prioritize that piece this year will likely go worse than your last. Talk to your doctor. Ask for a referral to a therapist. If you know anyone who’s struggled with depression, ask the for the name of their therapist. You probably have an EAP through your district—call the number and ask for a referral. But use this time off to get help.
[ozgu306] (score 3, diepte 4) Oh sweetie, they talked about your coworker. But after reading a little of your posting history, I can see why nobody wanted to talk to you about a sensitive situation.
[ozglu5r] (score 2, diepte 1 OP) I graduated college 2 years early, and my first year was a half year. Just easier to say "4th year" instead of "I've taught 2.5 years, which is 3 school years". I will turn 24 soon, so I was 21 when I started.
[ozgm0u9] (score 2, diepte 1 OP) I was 21, sorry for the confusion. I've taught 2.5 years, but I round up to 3 for simplicity, so then this next one will be my 4th year.
[ozgnj7d] (score 2, diepte 1 OP) Thanks, that was my original plan but I ended up with 8th grade. Problem is, if I go higher, then I imagine the kids would be even more behind, i.e. the gap would be wider. If anything I may be interested in going lower. 

Good thing about HS though is that you can actually fail students, right now they push students up no matter what bc they can't afford to hold students back. (Texas)
[ozgnl4n] (score 2, diepte 0) Sounds like you need to work on your mental health.  Life is hard, it can really suck being a teacher even if you like teaching, but sucks even more and you don't like it.  Are you at a charter or private school?

PTO is used for when you need time off and no one should care as long as a substitute stands in your place. 

 It's different if you are constantly taking off, not getting a substitute, or leaving work and lessons plans for the sub.

I also thought about if you are gone more than you are at school, it doesn't matter if you're the only one that can teach the math, if your not there to teach it.  If they kids are failing academically because you take so many days off, then yeah it's time to let go and do it before the school year starts.
[ozh393o] (score 2, diepte 2) Who are these people to care?  Just make sure you have a sub locked in and work for your students, with explanation for the sub. Take care of yourself.  Don't feel getting for leaving.  It will become harder to leave once you start.  If you really feel it is not for you anymore, go ahead and leave now.  They will replace us in a heartbeat.  School districts don't really care about us as an individual, they just need someone qualified to teach the subject.
[ozgp39o] (score 2, diepte 0) As a math middle school teacher, who I understand to be in great demand, I think you’d likely have no problem switching schools to a less toxic environment.  The time that I wondered if education was right for me was before I moved to a school with exceptional admin and very few big behavioral issues.  Go look on your district’s and neighboring district’s employment pages.  If nothing is available at this point, I’d just tough it out this school year and then go for the switch next year.  

I was a well-behaved child, who was eager to learn and took school seriously, as evidenced by graduating valedictorian, but I don’t think I ever thanked my teachers with appreciation cards or any gifts.  I think that’s more of an elementary school thing.  If you’re looking for that, maybe you could quit, get certified for elementary this year, and then come on down to elementary next year.
[ozkbzxy] (score 2, diepte 2) Well, my high school class was about a sixth of the size of yours, but that was over two decades ago now for me.  Anyhow, I think every class is different, and maybe you’ll get some cards this coming year instead.  I am sometimes amazed when I see the differences in end of year testing scores between classes taught by the same teacher the same year.  There’s a lot of variation.  I doubt it’s because of you taking time off.  Another consideration is that people seem to be affected by the economy more so in recent months.  I had a lot fewer classroom donations than previous years, and other teachers noticed the same.  Even if the cards that kids had gotten you before were homemade and cost them basically $0, for the age group you teach, it’s likely an added stressor in their households that they do pick up on.  I’m sure that some of them appreciate you a lot more than you realize, but when the family at home is stressed or anxious, extra things like an appreciation card are probably not as high on the priority list.

I understand that.  Moving for my husband’s work is what removed me from my last school, where the turnover was very high.  I am a military veteran and thought that I was handling the stressors at my old school well, but the forced move to a new school was so eye-opening, and I feel so much happier now.  I loved my old coworkers, and there were so many good kids at my old school as well, but there were so many behaviors that admin couldn’t keep up.  I didn’t realize how much of a difference teaching in such an exceptionally outstanding school with supportive peers and admin along with fewer student behaviors could make since I had seriously felt fine before, but wow, what a difference somehow.  I look forward to going to work so much more now.  If you don’t want to move this coming school year, I would at least seriously consider it for 2027-28.
[ozkcm6d] (score 2, diepte 3 OP) For sure, yeah I’ll try to transfer next year. Thanks!
[ozgjxof] (score 1, diepte 2) So when Arizona was short teachers they did allow people to get jobs as teachers who had just graduated provided they were in a teacher prep program
[ozgi2bo] (score 1, diepte 1) If he's got a late birthday he might graduate at 20, but 4th year of university for an education degree is student teaching. No, the vast majority of teachers in America do not have master's degrees.
[ozgn46o] (score 1, diepte 2) Ohhh okay okay I understand. Btw wow full respect for graduating two years ahead, i think I once heard of a person who did two years in one year and it was a big feat
[ozgnume] (score 1, diepte 3 OP) Thanks, yeah I did a dual credit program in HS that knocked out 2 years. Sorry for the confusion.
[ozh0jad] (score 1, diepte 5 OP) Couldn't resist, had to check your profile after you said that. You keep your posts hidden. Didn't know you could do that. Props to you, you're more chronically online than me, and that's saying something lol. Well, I learn something new everyday. Now my posts will be hidden on the profile, so thanks for teaching me.
[ozh430o] (score 1, diepte 1) Oh yeah I didn't think to suggest trying out highschool.
[ozgpmgz] (score 1, diepte 1 OP) Thanks. I took off days after STAAR, our standardized test in Texas, so I had taught all the curriculum already, everything was just review at that point, but I still caught flack for it.
[ozgnur7] (score 1, diepte 0) Your post was removed because it violated Rule #2:

2.1 KEEP IT RELEVANT

2.2 NO LINK DROPS

2.3 NO AMAs

2.4 r/Teachers is for teachers and the challenges and success they face in the classroom

*Go ask teachers questions over at r/AskTeachers

[Detailed list of rules and consequences](https://www.reddit.com/r/Teachers/wiki/rules)
[ozgr65b] (score 1, diepte 1 OP) Thanks for your response. Congrats on being valedictorian. I was too, actually, though it was a smaller program (about 300 kids). I also never sent appreciation cards. The thing is, I got a lot in my first two years, but bc I took days off last year, that's why I didn't get any. 

I've considered switching, but my school has such a high turnover that I feel bad making the problem worse. Strongly considering it on the next go around.
[ozgn1xj] (score 0, diepte 1 OP) Sorry for the confusion. I was hired at 21. This *next* year will be my 4th, meaning I've taught for 3 years at this point (2.5 technically, but I round up for simplicity, and if you count student teaching).
[ozgxple] (score 0, diepte 5 OP) I don't appreciate the condescension. 

I don't share my politics at work, if that's what you're referring to. Also, online stalking in the big 26 is crazy work, but you do you. 

I am taking a look into the EAP. 

I will say, you not admitting that you got the math wrong is frustrating, especially with how you are continuing with the attitude. 

I'm genuinely looking for support and I'm just getting battered. Unless you're looking for drama. I've tried to keep it pretty cordial while communicating my frustrations.
[ozgt4ek] (score -1, diepte 3 OP) I did not lie. 21 = 1st year, 22 = 2nd year, 23 = 3rd year. This will be my 4th year, I will be turning 24. I'll admit that your accusation has hurt my feelings, but if I didn't explain it well, then maybe I am a bad teacher. 

I appreciate the advice. I also used PTO for my days off, and planned it only for review days. I almost stopped showing up, is what I meant, the grammar was ambiguous I realize.

Last note, I really don't mean to be sexist. I'm just conveying my experience. My coworker disappeared in the middle of the year, and no one said anything. But when I took PTO, I caught so much flack for it the the principal called me into his office to tell me that everyone was judging me so hard for it behind my back.

=== THREAD i6bk9b ===
SUBREDDIT: r/USPS
DATUM: 2020-08-09  SCORE: 3  REACTIES: 30
TITEL: Does anyone else's feet look like this? Is it because of the heat and my footwear? It itches like crazy. My other foot isn't as bad.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g0uri27] (score 38, diepte 0) Go to the doc my guy
[g0uqjo6] (score 9, diepte 0) Looks like a heat rash to me, but it could also be an allergic reaction to the socks you are wearing. Maybe buy a whole new set of socks that allow your feet to breathe more? I know sometimes my feet get a bit irritated from the blue colored socks as opposed to white socks, especially in summer. Also, you might want to wear the ankle socks and at least you won't get the rash up your leg.
[g0urhoc] (score 9, diepte 0) 5 toes....so average
[g0uw999] (score 7, diepte 0) I don’t know why people are commenting on the foot and not that rash on the ankle. Yeah that looks pretty bad overall, I’m sure it’s not too worrisome but definitely not normal looking, yeah just see your primary care doctor if you can find the time.
[g0uwcp6] (score 6, diepte 1 OP) Some people think they are funny.
[g0w64zr] (score 5, diepte 0) I don't know, but here's your 2 hour pivot.  Be back before truck.
[g0uu17h] (score 4, diepte 0) Looks like a mix of multiple issues, you're going to want to go visit the doctor for this. The toes should be athlete's foot. The instep looks like there's an infection under the skin. If it's warm to the touch, use liteblue to call out and get to the urgent care or hospital no later than tomorrow morning.

I use Carhartt All Terrain Boot Socks, which has worked out REALLY well for me. I choked paying $44 for 6 pairs of socks, Really recommend them.
[g0v74gt] (score 4, diepte 0) Bruh I’m eating
[g0uts64] (score 3, diepte 0) not good and you should get it checked out.

i wear wool socks year round. summertime i wear the same socks someone running a marathon would. avoid cotton socks.  always.
[g0vvk9u] (score 3, diepte 0) Might be because you shoes don’t have green tags. 

-sup-
[g0uqhk4] (score 2, diepte 0) Might me athletes foot, they sell over the counter meds for that. You can try the spray stuff for your foot and put the powder in your shoes.
[g0usif4] (score 2, diepte 0) Go see a dermatologist.
[g0uttxh] (score 2, diepte 0) Does it go away by the night/ next morning? If so 
it’s from your socks. You’re sweating due to the heat and your socks are absorbing your sweat. Your feet being wet and overheated all day causes this type of rash. 

I noticed I would have something similar but by the time I showered and got ready for bed, it would go away. 

I got very light, breathable, moisture wicking socks and they help a lot. 

If it’s not going away each night, it might be something more serious worth getting checked out.
[g0v3xdt] (score 2, diepte 0) Looks like cellulitis...
[g0w7kme] (score 2, diepte 0) Hey man I work in construction and absolutely SWEAR by merino wool socks. Darn Tough are my go to brand and have held up for daily wear over 5 years. They breathe incredibly well, cushion nice, and with some inserts have helped my feet a lot. Looks like your need to breathe a little better as well!
[g0v1f9f] (score 1, diepte 0) Looks like heat rash.
[g0v4dy5] (score 1, diepte 0) Do you have diabetes?
[g0v638v] (score 1, diepte 1 OP) No. Surprisingly enough.
[g0v6ybx] (score 1, diepte 0) Carrier in my office recently got poison ivy from walking through tall weeds and grass. Check that out as well. Definitely see a doc.
[g0v8vo2] (score 1, diepte 0) Nothing makes a day crappier then having itchy, sweaty uncomfortable feet.  Go to the Dr..  Bring a extra clean dry pair of socks (good, thick cotton)with you and change them during the day then medicated gold bond foot powder.
[g0vamot] (score 1, diepte 0) That looks like hives my dude, you're allergic to socks or laundry detergent perhaps
[g0vodkk] (score 1, diepte 0) I would probably go to the doctor that is if you can get any time to go.

What socks are you wearing? I always wore Darn Tough socks they are mostly wool they did good at keeping feet dry and I would change them out 3 or 4 times during the day. I also brought another pair of shoes that I would swap over half way through. Wet feet is never good. That looks like a heat rash but hell could be anything. Have you tried altheletes foot medicine on it? Also your walking through grass I highly doubt it is but chiggers possibly? Maybe try soaking feet. 

Doctor is best bet but if you don't have time that's all I got for suggestions. Hopefully it goes away for you.
[g0vu2hp] (score 1, diepte 0) The red around the ankles makes me think chiggers, but I don't remember chiggers going down into the shoe.  

The swelling though is a worry.  Get to a doc immediately.
[g0vxqh7] (score 1, diepte 0) put hydrocortisone on it for a day or two and if it doesn't clear up then maybe go to a doc.
[g0w2min] (score 1, diepte 0) I get rashes like what is on your ankle only on the tops of my feet, usually only when they’ve been wet the day before. It’s the itchiest thing I’ve ever experienced. Oddly what’s been working for me lately has been lightly moisturizing before I put socks on, doubling up on wicking socks, and keeping my feet dry. I change my socks/shoes if my feet get wet or really sweaty. Still unsure of the cause, could be lawn treatments, leather allergy, or just wet feet.
[g0wzq8h] (score 1, diepte 0) These look like blisters to me. I’m thinking impetigo. Definitely some sort of infection.
[g0xlk9a] (score 1, diepte 0) Its just heat rash. Soaked towel with ice cold water. It'll help a lot. Also should loose some weight.
[g0yko6y] (score 0, diepte 0) Bruh looks like bedbugs or fleas
[g0uql6w] (score -4, diepte 0) hepatitis of the foot with a side of gout ? jk bro
[g0urudk] (score -8, diepte 0) Yes. My foot looks like that, minus the disease.

