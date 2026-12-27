# Label-batch batch_0373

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
Schrijf het resultaat naar `batch_0373.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1hea6tw, t7gy2m, 1d7af64, 1xcmf01, 33o2ga, 19103r5, s8uhr5).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1hea6tw ===
SUBREDDIT: r/bartenders
DATUM: 2024-12-14  SCORE: 9  REACTIES: 33
TITEL: My feet hurt 
POST (source_id=post):
When will it get better? I just started bartending  2 weeks ago after 10 years of a corporate desk job and my feet are not used to it. I bought some dr scholls which I think are helping a little, but how long until my feet don’t care to be standing 6 hours a day?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m227qwb] (score 15, diepte 0) It'll take a couple/few months for your feet to become accustomed to the extra work. Do yourself a ***big*** favor and take care of your body, especially your feet. Spring for decent shoes that actually fit. Find insoles that support your feet correctly. Replace them fairly often, before they're actually worn out. I spent 10-12 hours a day on my feet for 20 years. Your body will thank you for taking care of it.
[m22brza] (score 12, diepte 0) Something that really helps is compression socks!! They keep some of the extra weight off your feet and are equally supportive and as important as good shoes/ inserts. I would also recommend something with ankle support. I do Doc Martens non slips and if you throw an insert in there it’ll be a dream.
[m247wzt] (score 6, diepte 1 OP) Hey I am not used to standing that much 5 days in a row and my feet are hurting. Don’t know what else to tell ya, I’m already fully grown lol
[m23t723] (score 5, diepte 0) 25+ years service industry. Buy good shoes and make sure they are the right size. Stay hydrated. They make very cute compression socks nowadays. Dress professionally, but realistically. Magnesium.

The local upper-end shoe store in my city gives a discount for industry people.
[m247toi] (score 4, diepte 0) Let me tell you, your feet and body getting used to it will happen a lot quicker if you're prioritizing sleep and drinking as little alcohol as possible.
[m22tu0v] (score 3, diepte 0) In addition to above suggestions (solid footwear, hydrate), stretch your legs out before a shift. Helps with cramping the following day. I hate charlie horses.
[m23mfzk] (score 3, diepte 0) It's your shoes
[m224qgn] (score 2, diepte 0) Honestly, a few months in, i started wondering why my feet weren't hurting (i had gotten used to it :>). If you haven't already, PLEASE invest in some good cushy shoes
[m22swlr] (score 2, diepte 1) This
[m22g7hb] (score 2, diepte 0) Coming up on 20 years behind the stick, when we reopened after covid (several times) I had to readjust to the graft. Get good shoes, hydrate. You're evolved to be on your feet for days on end. Soon a 14 hour Saturday is just gonna leave you with a little calf cramping on Sunday morning, but them calves though x
[m24bnz1] (score 2, diepte 0) Redwings is your answer. My boots are over a year old, and any time I want to bartend and be on my feet, I will come away sore, but I'll be good to go.
[m255612] (score 2, diepte 0) Dr Scholls ain’t going to cut it. Get some insoles that have more structure. Softer isn’t better. Make sure they aren’t all foam. 

Prescription is the best, but otherwise you should try some that cost about $50 and will still stay flat if you hold them by the heel.
[m25m3bd] (score 2, diepte 1) Highly recommend Tread Lab insoles, they come in multiple arch heights.
[m26n8vz] (score 2, diepte 2) Never heard of these, but googled and those carbon fiber insoles are similar to my prescription ones.
[m226wis] (score 1, diepte 0) Your body will adjust. Ive been in the business 14 years now I do 20+ miles on a weekend at the bar.
[m24yqok] (score 1, diepte 1) Yep compression socks were a game changer for me as well after they took away our floor mats
[m22wvgj] (score 1, diepte 0) I used hardcore hiking boots for militaries. They helped me a lot
[m25f443] (score 1, diepte 1) lmaoooo I know people are downvoting you for being mean but I'm glad someone said it. Hahaha. OPs pain is real. but it does feel funny to read this after working brutal high volume 10 hour bartending shifts 4 times a week and being in the industry for 14 years. It's not a suffering contest, but I did have to chuckle. 

Hope you feel better and stronger and pain-free soon OP! Get some blundstones, they changed my life
[m29fwv5] (score 1, diepte 2) I don’t care this sub is full of crybabies. A 6 hour shift! Imagine that. Gimme a fuggin break.
[m247hha] (score 1, diepte 0) Expect to buy replacement shoes at least once a year, get compression socks-they’re worth every penny and learn to ice and elevate when experience swelling.
[m24b4p5] (score 1, diepte 0) All depends. Could be your footwear, could be you need custom orthotics, could be you’re just not physically used to it etc etc
[m24eicj] (score 1, diepte 0) Nike Air Zoom full air sole. Don’t skimp.  

They’re like walking on babies.
[m250mnn] (score 1, diepte 0) >but how long until my feet don’t care to be standing 6 hours a day?

At least a few weeks and it builds gradually overtime so it's not so bad as soon as you started. Good shoes/boots will help but realistically your body has to start getting used to it. You're going to get blisters so be prepared for that.
[m254ro4] (score 1, diepte 0) I just did two 9h shifts on concrete. Feet hurt tonight. That's okay. If feet hurt in am ibprophen. If feet hurt after a day off, you have an actual issue.

Service jobs are work. They are great in that the body keeps moving in a way most people go to the gym for. The down side is you feel like you've gone to the gym. 

Good shoes. Good insoles. Good vitamins. And then suck it up buttercup. 

I see a bunch of people on here thinking bartending is easy money. It's good money, but it's not easy, especially as you get older.
[m2559ha] (score 1, diepte 0) Doc Martens
[m25d22t] (score 1, diepte 0) Buy better shoes too.  Break the bank after youve researched.  

I bartend cause I don't want to sit at a desk.  Been a long time since I've felt fatigue or pain in my body

PS - stretch every day and see a RMT monthly.  If you're getting muscle pains, see a physio
[m25d4n1] (score 1, diepte 1) PPS - high quality work socks make a huge difference
[m25em94] (score 1, diepte 0) Stretching before shift makes a huge difference for me. Also I finally invested in a pair of blundstones and it totally changed the game for me. Not only did they stop my feet from hurting, it took away the pain from my knees and lower back after shift.
[m25fxrh] (score 1, diepte 0) Hoka tennis shoes have been a game changer for me! Usually work 10-11 hour shifts on concrete (no mats 🥲) I was hesitant to spend the money but they are so so worth it! Mine are the “Bondi 8s” but they have different styles/support levels to choose from 🩷
[m26jznn] (score 1, diepte 0) I wear crocs! They are non slip, supportive and let your feet breathe!!
[m283wz6] (score 1, diepte 0) A month or so and your feet will be used to it
[m289r5l] (score 1, diepte 0) Dr Scholls don't do shit. If you have flat feet, you need firm arch support.  If your feet just hurt and you have arches, better shoes are the first step.

Wear compression socks. Drink plenty of water. Stay hydrated including electrolytes.
[m2cqkma] (score 1, diepte 0) Altras
[m23f5u7] (score -6, diepte 0) 6 hours? Grow the fuck up.

=== THREAD t7gy2m ===
SUBREDDIT: r/Target
DATUM: 2022-03-05  SCORE: 528  REACTIES: 33
TITEL: Sucks, but at least it's a good excuse to rest my feet
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hzhk3dj] (score 102, diepte 0) You get to drive it back! vrrrooomm!!
[hzhkcct] (score 89, diepte 1 OP) And I did. Thank Odin that the battery wasn't dead.
[hzi35bp] (score 39, diepte 0) The only fun part of my job by the end was clearing all of the motorized carts out of electronics. Not one was used by an elderly person, all used by people who were high out of there fuckin minds.
[hzhq8kx] (score 30, diepte 2) Oh goodness that would have been even more annoying
[hzi6bgs] (score 28, diepte 0) “I’m here for consoomular cellular”
[hzhu1x6] (score 19, diepte 2) Luckily those old models have a neutral mode so you can push it back if you need to. The Amigo models you have to either load on a flat, or lift the front end up and drag it by the rear wheels
[hzi5yiw] (score 14, diepte 1 OP) Just don't leave it so far away from the store with a low battery. Otherwise, I'll take any reason to rest my feet. This particular model is pretty slow, so I can take my time getting back
[hzi4per] (score 13, diepte 1 OP) I know who took this electric cart. Some homeless dude that is able to walk just fine. Though I can't judge if he needs it or not. I saw him riding around the parking lot trying to panhandle.
[hzim4xf] (score 9, diepte 1 OP) It was a pleasant ride back. It just sucked having to walk all the way over there first
[hzhv339] (score 8, diepte 3) If you put one hand on the seat, where the pressure plate is, and use the other to steer/hit the lever you can drive almost any dead scooter where you need to get it without much effort.
[hzim0fr] (score 8, diepte 0) I would love this joyride back
[hzi1986] (score 6, diepte 0) I love the hand at the end essentially saying wtf
[hzi46n2] (score 6, diepte 0) Not sure if I should do this to give y’all an extra break or if I’d be a total piece of shit for doing this.
[hzimju3] (score 4, diepte 2) Ttuuue
[hzis7ug] (score 4, diepte 0) I have to go grab these once in a while. Once one made it to a whole different store and was inside it.

I laughed the whole way back
[hzjd0ht] (score 3, diepte 4) Oh that's good to know! Today i had to sit and steer a scooter while a co-worker pushed from behind.
[hzj2gcj] (score 3, diepte 1) Consumer Cellular guests who roll in on those things are always the absolute *worst*.
[hzjidio] (score 3, diepte 0) I wouldn’t be complaining lol, you basically have an excuse to just chill for like 10 min
[hzkrlwu] (score 3, diepte 1 OP) It had just enough juice to get back. I was fearing that it wouldn't be the case
[hzkvq9z] (score 3, diepte 0) I can tell you looked exactly like the Picard "why the fuck" meme at the very end there hahaha
[hzj9wxr] (score 2, diepte 0) Unless the battery is dead then you get to drag it back, those fuckers are HEAVY.
[hzks6k9] (score 2, diepte 2) That's a relief my friend. Those are the slow ones too 😅
[hzkv8x5] (score 2, diepte 0) I worked retail before...  Worked at a busy store where we only had two of these.  If I was in charge, i would have sign that said "for handicap people only, not fat lazy asses".

Also, this happened all the time, our cart people got a break (and they deserved it) when this happened, i mean if these people can't walk to their vehicle and handicap spaces are all used up, its about the only thing they can do.
[hzl2kdi] (score 1, diepte 1) Gotta love that accent!
[hzjrr1g] (score 1, diepte 0) Were they trying to drive it home or something?
[hzkph3c] (score 1, diepte 1 OP) Doubt it, since the guy is a homeless person
[hznaazf] (score 1, diepte 2) This is his parking spot
[hzkr5yp] (score 1, diepte 0) It'll be dead by the time you get halfway there. Hooray!!!
[hzl2dng] (score 1, diepte 0) I live near the hood, and young people steal these on a regular basis
[hzl49dr] (score 1, diepte 1 OP) I did witness a dude take an electric cart from Walmart a while back. He took it well across the parking lot, into the underpass. Some people just wanna be jerks
[hzmdvqk] (score 1, diepte 0) I had to bring one from electronics to front of store with a very low battery. God's honest truth, a guy limping with a knee brace passed me up on the way back.
[i2x0m1p] (score 1, diepte 0) Dude I dream for a situation like that
[hzj2l32] (score 0, diepte 0) I wouldn’t be caught dead on one of those things.

=== THREAD 1d7af64 ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-06-03  SCORE: 4  REACTIES: 33
TITEL: Feet hurt, what to do?
POST (source_id=post):
Work at a fresh FC and standing for 5 hours is wrecking my feet

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l6y8qq5] (score 12, diepte 0) Stand on the other foot and think about something else
[l6ybjgg] (score 9, diepte 0) You’ll get stronger. Give it about 2 weeks
[l6y330b] (score 7, diepte 0) 5 hours? Wow. Try 10! 
Go to a podiatrist and get good insoles.
[l6y58af] (score 6, diepte 0) Try working for 10 or 12, and then working 5 would be a breeze.
[l6y17y7] (score 4, diepte 0) Go to Amcare and ask for some insoles if you don’t have any.
[l6ypmst] (score 3, diepte 0) They have standing mats? I'd figure they do if you're required to stand that long. Best option would be to see a podiatrist but if you don't wanna do that then try those cheap safety shoes off Amazon that 90% of people wear. Search for "do the best safety shoes" on Amazon. They're prohibited at some amazon warehouses but my FC has been around for several years, I been here almost a year and almost everyone wears them. When I started my feet hurt so bad but never again once I started wearing those shoes.
[l6z4k8u] (score 3, diepte 1) those shoes are probably to heavy bro
[l70x1t2] (score 3, diepte 1) More like

*He’s real unsteady, feet weak,this shit heavy. Got zero pto already, he’s really sweaty*
[l73eh42] (score 3, diepte 1 OP) I'm a fat man that sweats like a pig, but sure you can rub them
[l6zfxsk] (score 2, diepte 1 OP) I did. Had double shifts two days in a row but feet begins hurting within 5 hours (usually around 2-3 hours in)
[l6zg3zs] (score 2, diepte 1 OP) I do work 10 hour shifts, but the pain starts within 5 hours (usually 2 or 3 hours in)
[l6zhsu6] (score 2, diepte 2) Some people on here have said to use insoles for heavy duty. I use thick memory foam insoles from Walmart. You could also get custom fit insoles made for you. That would probably be your best bet.
[l6ybzqk] (score 2, diepte 0) Swap out insoles. Like every 3 weeks. That and stretching.
[l70c8uv] (score 2, diepte 2) I promise you! They’re not. They’re light.
[l6z4t5i] (score 2, diepte 0) soles bro keep switching work boots till you find the one also try soaking your feel in cold ice water with espon salt as well as hot water both are recovering methods also try not to stay till to much keep a shuffle if not the blood starts to pool into your heels and legs try to keep your back up straight and walk like a model lmao bro seriously i’ve tried it all
[l6xw961] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l6zh9b6] (score 1, diepte 2) Are you overweight?
[l6zj1ee] (score 1, diepte 3 OP) .....yes
[l71vr6u] (score 1, diepte 4) Don't automatically assume it's weight.  I've worked with smaller people and they still hop around like flamingoes. What comes down to it is your foot. Everyone's feet are different some people adjust but for others their feet gets worse. I have permanent nerve damage in my foot from standing 12 hours. No matter what insoles I used or stretching soaking etc. Nothing helped.  Point is don't let anyone tell you differently listen to your body.
[l6z3tkn] (score 1, diepte 0) I just started working ship dock last week. I work Thursday Friday and Saturday 12 hr shift. First week and this week were so brutal on my feet I had to use PTO to leave early. I couldn’t even sleep because of the pain and discomfort my feet were in. On Saturday before work I bought Skechers Cankton work steel toe shoes and it felt better for a few extra hours than the day before. With 4 days off now I hope to recover and come back stronger this Thursday. The shoes are really comfy. I’m going to get insoles and compression socks and I hope to last my entire 12 hr shift for the 3 days.
[l71pdj8] (score 1, diepte 3) it’s still toe bro i can’t unsee it lmao
[l6z8r6t] (score 1, diepte 0) Cbd oil every night works a treat no THC though
[l6zjgf4] (score 1, diepte 0) Think of the money and push through the pain like a real man
[l6zpokb] (score 1, diepte 0) You’ll get used to it
[l6zyupk] (score 1, diepte 0) Knees weak arms are heavy
[l74elu7] (score 1, diepte 1) Amcare will NOT excuse your time.
[l70ltkw] (score 1, diepte 0) go to podiatrist if your insurance can cover it and get custom fitted insole. I first tried The Good Feet Store and while their mass produced custom orthotics helped after a while the pain came back. 

In both cases of orthotics the foot needs to strength itself against it so uh the pain worse and immediate so that's why you wear them for a few hours until your feet get used to it. After that it's all gravy.
[l71w29y] (score 1, diepte 1) Please don't go to the Good Feet store they're a scam. They sell you shitty insoles for $2000 and if you try to return them.  You only get store credit. There's a reason why a lawsuit is filed against them.
[l70w3w1] (score 1, diepte 0) Insoles! You can buy em with that zappos credit
[l71wr4p] (score 1, diepte 0) Get off your feet seriously. That's the best thing you can do.  Depending on what type of foot you have you may never adjust to long periods on your feet. I have nerve damage in my foot from standing. Even with insoles, Epsom soaks, stretching, etc. It only bandages the pain. Now I have to get shots in my foot from the podiatrist.
[l73dsrb] (score 1, diepte 0) Are you female? I'll rub them 🤤🦶
[l78eent] (score 1, diepte 0) I'm not a doctor or medically trained, but have you tried not standing? It works wonders for me.

Sitting down helps me after 12 hours, wait till you try laying down, holy fuck, my feet jizzed on themselves

![gif](giphy|0tSsYO2HgiQQnb9AKD|downsized)
[lz1eu7v] (score 1, diepte 0) I'm sometimes on my feet for like 6-8 hours per day, so I know how it feels. Definitely invest in some comfy shoes and/or good insoles. I’ve been using Akusoli, and they’ve made a huge difference tbh
[l6zll6u] (score 0, diepte 4) If you just started working it will get better and as you lose weight it will get even easier.
[l704yxx] (score 0, diepte 0) You should go to AmCare to get body taking care of it.  AmCare would excuse you from a short period of time from work or day off.  However, AmCare usually has medicine like some kind of cream which apply to the body.

=== THREAD 1xcmf01 ===
SUBREDDIT: r/Warehouseworkers
DATUM: 2026-10-22  SCORE: 7  REACTIES: 33
TITEL: Steel toe recs?
POST (source_id=post):
Hi guys!!  
I really want to get my boyfriend a nice pair of steel toe boots for Christmas. He works in an electrical supply warehouse and works very long hours. He’s on his feet the entire time. I’ve gotten him nice socks to help with pain and with the sweat, and he said it makes a big difference. I really want to get him comfortable, steel toe boots. Does anyone have any recommendations? Boots they love? Or specifics I should look for? I don’t know anything about this field so I figured I’d try my best on here! Thank you guys in advance!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rhppze310v8] (score 7, diepte 0) Double check he doesn't get a boot voucher from his job first.
[19rhqf4c3921t] (score 3, diepte 0) Do they need to be boots, or can they be safety shoes as well? I ask because I just bought a new pair of DC composite safety shoes, and I am in comfort heaven with these baddies.
[19rhvxam5cihx] (score 3, diepte 1) Share with the class? Lol
[19rhtr9xiilyd] (score 3, diepte 0) I highly recommend making a change to your idea here. Instead of buying him boots, take him out shopping for new boots. It kills the surprise, yes, but it will give him the opportunity to try on a bunch and see which fits best and suits his style. Knowing shoe size alone wont cut it, he needs to try them on himself.
[19rhpn6pmuysl] (score 2, diepte 0) Really depends on budget. You get what you pay for. I've had my Timberland Pros for 9 years, and they still hold up like they were new, but they're pricey. They're amazingly comfortable, but they did take a month or two to break in.
[19rhqg6gvp57m] (score 2, diepte 1 OP) I didn’t know this was a thing! Thank you!
[19rhrxonhgn1h] (score 2, diepte 2) Most of us get a yearly voucher from the employer. The thought is nice, share with the bf you were going to get him boots, he'll probably verify he gets a voucher from work.
[19rl6ogw8n5wi] (score 2, diepte 2) The last two companies I worked for gave us $100 boot voucher once a year. 

Buy the boots/shoes, bring a copy of the receipt or invoice, and they reimburse you up to $100. 

I got a pair of composite toe Hey Dudes last month, paid $103.67 after tax so it's only $3.67 out of my pocket. Next paycheck I had an extra $100
[19rhqjf3oipi8] (score 2, diepte 1 OP) But thank you so much! I will check them out!
[19ri7urr8u7j8] (score 2, diepte 1 OP) Good point. He isn’t the pickiest and when he’s looked before he was down for just a random pair from Walmart lol
[19rihn53h4p7o] (score 2, diepte 0) Red wings and get some Dr. Scholls gel boot inserts. That's the way to go.
[19rj1rbda6z6t] (score 2, diepte 0) Since no one said it, what a great girlfriend! I’d always love a pair of new boots
[19rj9ids3qizp] (score 2, diepte 0) Id definitely consider composite toe instead of steel. People have different opinions, but for me composite toe is not only lighter but possibly be safer than steel toes. Composite toes would more or less Crack and bust to withhold weight if such injury ever offered with enough weight. Ive heard of steel toe shoes with enough weight just smash together leaving the toes inside with the boot. So idk 🤷‍♂️. The weight thing is the big issue. May not seem like much but wear them 10 hours a day and them feet get tired
[19rjg2ju0if8g] (score 2, diepte 0) Red Wing
[19rhozianinc5] (score 1, diepte 0) Michelin
[19rhqgg4zsq02] (score 1, diepte 1 OP) Thank you!!
[19rhq5s7smdgj] (score 1, diepte 0) If you can find out the requirements for the workplace that could narrow things down. Are composite/alloy okay? Non-conductive?

Also his employer may offer reimbursement for PPE. I get $120 with no stipulations on vendor as long as safety specs are met, but others may have a limited marketplace or select vendor contracts. 

I look for anything with a vibram outsole. Currently rocking two diff pairs of danners- the Vicious 4.5” for outdoor and the Run Time 3” for indoor. Bought both from workboots dot com that has frequent sales/discounts.

No break-in period, no extra insoles. Both are past the 4 month mark with no obvious weak points.
[19rhqcusq2lyd] (score 1, diepte 1 OP) Thank you so much this is a lot of good info!!!
[19rhqj7buw71h] (score 1, diepte 1 OP) I think he prefers boots! He wears boots a lot outside of work too
[19rhrcjuq1rxh] (score 1, diepte 0) Danner quarry can cover all his needs comfortable outside the box excellent for heavy construction and are extremely durable just a bit over 300$ and American made with imported materials
[19rhwd8jyggir] (score 1, diepte 0) It might seem a bit impersonal but I'd get him a gift card to a work wear place. I have gotten them from my ex wife and her family before and I loved it especially since I'd rather go in and try the boots on myself. Between gift cards, boot stipend from work and my union discount I bought some very nice boots.
[19ri7vceqv6oy] (score 1, diepte 1 OP) Good idea for the gift card!!! Thanks!
[19ri2rirw81i8] (score 1, diepte 0) The toes are rarely actual steel anymore, the word they usually use is composite or safety toe. Keen Arvada shoes are nice and comfy, very easy on the feet, roll good when you walk, and look rather sharp. Good luck!
[19ri7t49zdorm] (score 1, diepte 1 OP) Thank you!!!
[19rj6xnoydg9t] (score 1, diepte 1 OP) Inserts are a great idea thank you!
[19rjhb2q74c69] (score 1, diepte 1 OP) That is great info! I’ll def look at composite toe instead of steel. Thank you for that suggestion!
[19rk6qcgzerhg] (score 1, diepte 1) If something heavy enough falls on your foot to crush almost 1/8 inch steel your foot is fucked either way.
[19rk801mvwtr6] (score 1, diepte 2) Yes that is true. Ive actually worked un a warehouse where a man lost his life due to a failure of equipment. Got smashed by a order picker that malfunteciend in the air. It wasnt on my shift but it happened at the facility I was working at the time. I agree 100% no matter composite or steel. If the weight is heave enough it doesn't matter.. I've also worked at a warehouse where someone got their toes cut off by getting ran over by a stand up lift. Not likely to happen, but it does. I was mainly referring to weight and comfort.
[19rjhbfa1r3xc] (score 1, diepte 1 OP) Thank you!
[19rjope0hsdr6] (score 1, diepte 0) Do the reqs demand a “defined heel” or any type of puncture resistance on the sole? If not, look at steel toe sneakers aka safety shoes. They weigh less than steel toe boots and are generally more breathable and have better support for walking on concrete for long hours
[19rjsk1lq78o3] (score 1, diepte 0) Ask your boyfriend if his warehouse recently transitioned to a different WMS. If he says yes, we may have kissed. Also, tell him sorry.
[19rta3uhoemjp] (score 1, diepte 0) I wear JK boots, steel toed laced ups. Very expensive but once broken in, so comfy.
[19rj6wkexcplv] (score 0, diepte 1 OP) Aw thanks!! He works SO hard and I want to do anything I can to help him out!

=== THREAD 33o2ga ===
SUBREDDIT: r/Construction
DATUM: 2015-04-24  SCORE: 6  REACTIES: 33
TITEL: First construction job. Footwear?
POST (source_id=post):
Hey all. So I'm in my mid-twenties and landed a seasonal construction job. Fresh out of school, and committing to a general labor position on a window and siding project. 

My one question is footwear. I need something that will be okay for Northeastern summer and autumn months. I have had a pair of Timberlands that have lasted me for 5 years of summer landscaping gigs but they are worn to shit.

I am a pretty big guy and I broke my ankle pretty badly a few years back. My Timberlands are steel-toe, they are heavy and cumbersome, and whenever I am working in them for more than a few hours my feet ache.

EDIT: Posted before doing a search. I do wear the superfeet green insoles, which help out a lot. But to narrow this down a bit, any summer boots with good support for high arches?
Should I be looking for boots at all? I need something comfortable with good support, but also hold up to 40 hour/wk position in mostly summer months. Any advice?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cqn4n8f] (score 5, diepte 0) Red wings 606s. Used them for years in the northeast, last forever and are comfortable after 8 hours.
[cqmucxs] (score 4, diepte 0) I too work in construction and have gone through a few "traditional" pairs of boots. I suggest, or rather highly recommend, Keen hiking boots. Great support and are fairly lightweight. I have a pair of gypsum mids and they are one of the best pairs of footwear I've ever owned.
[cqngmtz] (score 4, diepte 1) ^This. Can't go wrong with Red Wings. A little on the expensive side, but they are very durable & last a long time
[cqnkesw] (score 3, diepte 1 OP) The more and more I look into this, the more Keen comes up. I might opt for them, as I will be doing a fair bit of hiking over the summer as well!
[cqnay4i] (score 3, diepte 0) residential or commercial.  commercial you will likely have to wear conventional leather safety toe.  residential will be up to your employer.  i used to love redwings but lately it seems impossible to purchase the high end boot with a lug sole for work in the mud.  I have had wolverine boots with metatarsal protection.  they were unbelievably comfortable and a pair of timberland pros that were good and cheaper but didn't wear as well as the wolverines.
[cqms720] (score 2, diepte 0) Everyones foot is different. A boot is a boot. I find your feet will be sore regardless. Unless you wear a hardtoe shoe, all boots will be somewhat heavy, and never breathe much.  My suggestion is get another pair of timberlands, And try different soles.  I really wanted to try a pair this year but they didnt have my size when I needed new boots this year for work.  I hear redwings are really good, but only for if your working on a shop floor. Not as good for outdoor, gravol pits, landscaping etc. Thats just word of ear though. And i have not had good experience with dakotas. My last pair lasted me 3 months.  (working average 14 hour days all summer long everyday) And i figured i'd get the best pair i could get, and they lasted me the least, but a coworker has had the same pair for 3 years. So everyones feet are different, or I just have bad luck in boots. But i bought another pair of dakotas, cause i needed something, and now that they are broken in I find they have the best sole yet in a pair of boots i've worn. (but i've only worn dakotas up until now. (I dont remember what pair i got, they are yellow on the inside, black on the out though. Only seen one pair like that.) 

But thats what i know from experience. Good luck.
[cqn620t] (score 2, diepte 2) My feet hurt constantly for years. It got so bad that I finally bought a pair of Redwings. I'll never buy another brand of boot again. My feet are completely pain free and I'm on my feet 10 hours a day.
[cqq4yqy] (score 2, diepte 4) Nope. All residential. Custom homes and remodels.
[cqnogeo] (score 2, diepte 1) I came here to say this. I've had a pair of Keens for the last year, through multiple demolition jobs and new build construction and they have held up like champs.  They are comfy and tough, and I'll definitely will be getting another pair .
[csjkk1y] (score 2, diepte 2) only thing with redwings is you have to get them broken in. Most redwing shops have a "foot oven" where you put the boot on and put it in the heat so the stiff leather molds to your feet. If you dont do this your feet will be very sore for a few days until their broken in but after their great. As well RedWing also has an awesome warranty policy, basically the only thing they wont replace is the leather. your souls wearing out, they'll replace it. Stitching coming out, they'll fix it. If you take care of your RedWings they can last decades. Also go to an actual redwing shop not a construction store because you don't get the warranty as well the boots usually arn't made as well at non RedWing stores. I've had mine for 8 years now and wear them everyday.
[cqnhwgx] (score 2, diepte 0) I am wearing [these](http://www.drschollsshoes.com/en-US/Product/24656-5227301/Dr.+Scholls+Work/Wheat+Nubuck/Mens+Fenton+Slip+Resistant+Work+Boot.aspx) right now and they are damn comfortable. It sounds like since this is a seasonal job youre not looking to invest much which is why these come to mind. they are fairly water resistant and have a hard toe. Nothing special but I've been using mine for years with no problems.
[cqnmtgh] (score 2, diepte 0) Whatever you buy, don't go too cheap. You are a big guy, you will need to spend a few bucks, but I'm sure you know that. I find Carolinas to be a good middle of the road boot in terms of quality, comfort, longevity and cost. Timberlands are kind of crap nowadays, and cost way too much for their quality. Consider that you may be working on a ladder when you choose a sole, the best boots on the ground may not be the best on a ladder. Good luck on the new job.
[cqnnint] (score 2, diepte 0) Thorogood. Extremely comfortable, they look great, relatively inexpensive, and made in USA.
[cqnrpx9] (score 2, diepte 1) Yuup. I've been in the industry for about 10 years now, and they definitely don't hurt like they used to, but when I get home at the end of a 14 hour day it's really, really hard to even stay standing in the shower.
[cqnqrpw] (score 2, diepte 0) Spend $150 get a pair of carolimas I wear mine all day and have no problems with them. They stay dry and dont get hot when I am inside or warm area
[cqvtbn9] (score 2, diepte 1 OP) Ended up purchasing these. Been wearing them for four days to "break in" although I feel like Iron Man stomping around while my feet are cushioned to perfection. Win.
[cqo4c21] (score 2, diepte 0) You have high arches, so all your weight is on the outside perimeter of your feet. You need these: http://www.bestinsoles.com/spenco-orthotic-arch-supports-3-4-length.html  They can be found a little more cheaply in some drugstores or on Amazon. Get the 3/4 length and not the full length. Try them as is for a few weeks before boiling and reforming the arches. Most people use them out of the box, and I have run a couple of marathons in them as is. They feel odd at first, but after a while your feet stop hurting, and you forget you have them. Take out the insert that comes with the shoe and throw it away. For running, I buy the version that has a gel insert on top of the plastic, and you may prefer that flavor in your work boots, but I use the regular version in regular shoes. You are going to be going up and down a ladder quite a bit. A low-cut shoe is more comfortable for that then a boot and won't be as hot. Make sure you take your inserts with you when you try on shoes to buy. It is better to go slightly loose than too small and not allow your weight to spread out. Your feet will swell, and you can always add another thin insert under your orthotics if they are too loose. I am not of the opinion that an expensive shoe or boot necessarily means more comfortable, although that has been my experience with running shoes. I have had cheap work boots that have been great and expensive boots (Red Wings, mostly) that I hated. I think the foot is a tough customer to please. One consideration is that if you go with a cheaper shoe for a seasonal job and it sucks, you will be out of it soon and you will not have spent a great deal for a shoe you end up using only to mow the lawn.
[cqmsbe2] (score 1, diepte 1 OP) Thanks, I appreciate it. I'll look into some Dakotas, redwings just seem to expensive to justify buying a pair anytime soon.
[cqpur8w] (score 1, diepte 3) Do you work in a shop with concrete floors?
[cqriycx] (score 1, diepte 5 OP) This is what I will be doing. Windows and siding. Any specific redwing recommendations?
[cqnmlxa] (score 1, diepte 2) They are great for that as well! Hiked a week straight in Rocky Mountain National Park last year and was the only one in our group that didn't have a blowout. These damn Keens are built like tanks!
[cqn14u1] (score 1, diepte 0) Let me just say, after a broken ankle you may think you need high top boots laced up tight. This is always the wrong instinct, let that joint loose! Or it gets weaker. I like sneakers, I like to be fleet.
[cqnkdck] (score 1, diepte 1 OP) That is exactly why I am concerned with buying a 6" or higher boot. Since I am doing construction, I thought that a 6" was needed, but usually I need to wear running shoes or something similar or else my ankle tightens up.
[cqreuio] (score 1, diepte 1 OP) Hey, what is preferred for a ladder? Less tread? I'll be on a window and siding project and I am confident that I will be climbing more than a few ladders.
[cqv9oak] (score 1, diepte 2) I prefer less tread on a ladder, and a defined heel. (not flat bottoms).
[cqnphng] (score 1, diepte 0) Your feet are gonna ache with just about any boots. You've been in a comfortable classroom and you're not used to working outdoors. Man up.
[cqpo431] (score 1, diepte 1 OP) You have no idea how much I can't wait to man up.
[cqnvsnu] (score 1, diepte 1) Only boots I wear. Decent price, they hold up well enough, and comfortable as fuck. The Lytnings are lightweight and breathe good in the hotter seasons. I would definitely at least get a composite toe if you're doing any kind of construction. They're still really light and it's a way better option than crushing your toes.
[cqntmqr] (score 1, diepte 0) Redwing if you plan on keeping your job for awhile.
[cqnto8r] (score 1, diepte 0) Worth every penny. 


[Danner](http://www.danner.com/product/work/quarry-usa-8-distressed-brown-at.html)
[cvbvfmi] (score 1, diepte 2 OP) Hey, here's the Danners I got about 5 months into the job. Daily use. 1 or 2 coats of SnoSeal spaced out in that time period. Thanks for the suggestion!

http://imgur.com/zBj43cX
[cqpo1n6] (score 1, diepte 1 OP) Thanks! I will definitely be purchasing this regardless of the boot I choose.
[cqqxk36] (score 1, diepte 0) I love Bates boots. I've had the Bates Durashock 8" Steel Toe for the past year and a half and they are the most comfortable boots I've owned. I can see why a lot of the military and law enforcement groups go for it (granted, they go for the non-steel toe version mostly).
[cr0vjfq] (score 1, diepte 0) Timberland titan pros

=== THREAD 19103r5 ===
SUBREDDIT: r/USPS
DATUM: 2024-01-07  SCORE: 20  REACTIES: 33
TITEL: Insoles
POST (source_id=post):
My brother is a carrier, and I want to get him some insoles for his birthday to help with being on his feet most of the day. Do any of you have good suggestions for what I should get him? Figured I'd go right to the source

Thanks

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kgs20s0] (score 13, diepte 0) The absolute best insoles for me are called Superfeet. I swear by them, god damn Superfeet!
[kgrxwkn] (score 6, diepte 0) I'd suggest taking him somewhere that fits the insoles to his feet. Generic ones aren't bad but the fitted ones will last a lot longer and be better for his feet specifically
[kgs7cil] (score 5, diepte 1) I second Superfeet. Powerstep is another solid option.
[kgs3v3k] (score 5, diepte 0) Insoles are like everything else, they will feel and fit different for everyone. I'd recommend not just buying him a popular insole. I'd go with him to a store that sells them and have him try them in his shoes.
[kgs1yib] (score 4, diepte 0) You should have him check to see if his insurance covers custom insoles. I’m a carrier and mine does and it’s been life changing. I bought many $100-$200 insoles before I knew this and none compare. Maybe you could cover the copay? Mine was $150
[kgru7cj] (score 3, diepte 0) Redwing shoes makes some pretty decent insoles.
[kgsp2r3] (score 3, diepte 2) I use the high arch, and I don’t have an especially high arch. These are not your typical insoles either. They aren’t a squishy pad to make shoes more comfortable, they are hard plastic and your feet form them as you use them. They are designed to better support your feet.
[kgs738x] (score 3, diepte 0) Foot Dr. have his feet professionally scanned and pay his copay. If he has nalc he will get free ones
[kgrvyw5] (score 2, diepte 0) The good feet store
[kgryuhu] (score 2, diepte 0) Yes!    I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and nearly immediately my foot pain went away (& knee pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable. - can work all day without pain.
[khx8dbp] (score 2, diepte 1) Don’t listen to her. She is literally the owner of this company and if you look back at her comment history you will see she spams fake testimonial posts for Fulton constantly. Very shady.
[kgsmmma] (score 2, diepte 1 OP) Just the basic anti fatigue or is there special ones
[kgt0lfo] (score 2, diepte 1) superfeet!!
[kgtl02e] (score 2, diepte 1) Most podiatrists I have met with recommend those.  I prefer Spenco Total Support.
[kgs9emz] (score 2, diepte 0) Personally I haven't found any insoles that work well, it took me a good long while to find a nice shoe. I go to REI for shoes they have good hiking/walking shoes that work well for me.
[kgsuvjk] (score 2, diepte 0) I use Tread Labs insoles. Bye bye plantar fasciitis.

[Tread Labs insoles](https://treadlabs.com/)
[kgv8zfw] (score 2, diepte 0) The right size shoe helped me more than $300 custom inserts. 

Most people aren't wearing wide enough shoes cuz the standard shoe size is still made based on old standards. 

A standard sized woman's shoe is a man's narrow and I'm a petite person who has wide feet (i wear a 5.5 2E) 

But for real find out what size shoe he wears and get him something wider. 

I've got a coworker that clearly needs at least 6E shoes I swear half his foot spills over the sides of his soles.
[kgs0h6s] (score 1, diepte 1) I've used generic gel inserts, even doubled them at times. Redwing was much better.
[kgrwcjx] (score 1, diepte 0) Maybe check out Walmart. They have a machine you step on and suggests which insole to buy. They are very comfortable and going on my 10th year with them. I think they were around $50.
[kgwu7mm] (score 1, diepte 1) Agree. Unless you’re a podiatrist you’re as likely to hurt as you are to help.
[kgs708u] (score 1, diepte 0) Anything is better than nothing
[kgv92g9] (score 1, diepte 1) Did you get altras?
[kgsdklj] (score 1, diepte 0) I use Superfeet Flexmax. It’s a cheaper version of the green and orange ones they’re more famous for, but these have worked well for me for $20
[kgsr6na] (score 1, diepte 0) Go to one of those Doctor Scholl's machines that analyze your feet and tell you which insoles to get.
[kgsvgs6] (score 1, diepte 0 OP) Thanks for all the options and suggestions
[kgszefc] (score 1, diepte 0) If you can somehow trick him into a podiatrist foot mold appointment, he'll never need any other insoles again!
[kgt1qxi] (score 1, diepte 1 OP) That's a random thing to ask him. Gonna have to wing it
[kgt3shl] (score 1, diepte 0) I use the green superfeet for high arch.
[kgtct2j] (score 1, diepte 1 OP) Thanks
[kgtn05c] (score 1, diepte 0) SOLE or Power Step
[kgtnktj] (score 1, diepte 0) It's more about how your bro walks. I needed heel support. You should do him one better and get him to a specialist.. they'll decide what he needs
[kgtnr7w] (score 1, diepte 1 OP) This is becoming alot of work lol
[kgtraeo] (score 1, diepte 2) Haha buy him a box of hand warmers/ cooling towels depending on where he lives and call it a day lol
[kgtwvx2] (score 1, diepte 3 OP) He's young, probably doesn't need insoles anyway lol

=== THREAD s8uhr5 ===
SUBREDDIT: r/securityguards
DATUM: 2022-01-20  SCORE: 13  REACTIES: 33
TITEL: What can I do to maximize my ability to walk without having my feet/legs in constant pain for 10+ hour shifts?
POST (source_id=post):
I know that sore feet etc are a given when first starting out in security but what can I buy/do that can significantly increase my comfort and ability to be able to do my job without being in constant pain? I should note that I also have a knee injury from falling down the stairs a couple of months ago but I can manage it for now, i’m going to get imaging done again though.

Are there shoes/ that are heavily popular amongst users here? Need advice!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[htiqt4j] (score 15, diepte 0) Goooooood boooooots and insoles.
[htis9g9] (score 11, diepte 0) Good boots and insoles. Good socks. And Epson salts. It does it better, then it stops really bothering you. Kinda like how cooks get one hand that isn't nearly bothered with heat. Just takes a few weeks.
[htj25vb] (score 10, diepte 0) Calf raises, toe raises.
[htixev6] (score 6, diepte 0) Doc Martens with the rubber soles will give you both comfort and stability. Make sure you get them waterproof if you're on outside patrol.

If you have a potential issue with your knee, your best bet is to try to slow down NOW before it gets worse. And that means getting your employer to work with you, which is...never easy. Maybe you can switch posts with someone who isn't on their feet so often? Talk to your doctor about getting as much paperwork as you can, then talk to HR about ADA accommodations. Cover yourself with a paper trail - email is a great way to do this.
[htirus7] (score 5, diepte 0) Go to a pharmacy and get the dr scholls inserts and then it’s just a matter of getting used to walking
[htj3nzp] (score 4, diepte 0) 1. If you’re dealing with a prior injury you need to treat it. If you have benefits and/or can afford it look into imaging and physio therapy. 

2. Tying into the injury thing, just taking care of your body will go a long way to making it through shifts, and will help you out in the long run. Doing stretches in the morning or after work can do wonders. I started doing 15 minutes of YouTube yoga and noticed an an immediate increase in comfort on the job

2. Good footwear and insoles. Depending on the site requirements if you can get away with athletic shoes I’d recommend that. If you need boots look for a something good quality that fits the environment you’ll be working in. Danner, Haix, Lowa, Salomon, Merrell are my go to’s. Look for other posts in this sub for full tier breakdowns of boots

3. Life hacks. If you can afford 2 pairs of boots try rotating them out every shift. I’ve done that and it really helped. Also swapping socks halfway through a shift feels great and can give you a pick me up to make to through
[htji3fc] (score 2, diepte 3) I second this, had these in the military , replaced the inserts a few times but the boot lasted for years.
[htja2c9] (score 2, diepte 2) Honestly, I wore Danners for 12 years. They held up well, and just needed resoled every 2-3 years. I don't know how the newer brands hold up, or if Danners are still solid...
[htjjnzf] (score 2, diepte 2) Most good hiking boots will fit the bill. I use Merrell Mojave’s right now with Superfeet Blue insoles. I love the Superfeet inserts, check them out! But other quality boots like Danners, Asolo, Salomon and Keen are some other examples. Feet are our money makers and we have to take care of them
[htjht64] (score 2, diepte 1 OP) I work on a mixture of surfaces like marble, carpet, concrete and timber but the insides of the buildings are generally marble, but since i’m constantly walking/roving i’m not in one place all the time.

Does it matter if i order shoes online if lets say there’s a brand that’s known to be very good but not known or stocked anywhere in my country? I’ve been looking at 5’11s but i have no idea if they are avaliable for purchase here.
[htj3vr8] (score 2, diepte 1) Thank you to whomever liked my comment.
[htj5fq3] (score 2, diepte 0) Boots, good insoles, and compression socks.
[htjei7z] (score 2, diepte 0) Other than good footwear, insoles, etc, take a sit break when you can. Humans aren't designed to sit all day or stand/walk all day, we're designed to mix it up.

Elliptical Machines really helped me out back in the day. Helped the muscles in my body that needs to be used for long walks and standing into decent shape.
[htjhbzv] (score 2, diepte 1 OP) Yeah every hour i try to give myself 5 minutes of rest, stretch my feet out and let them breathe and when i really need it i’d spend 15 minutes. Good thing about my job is they don’t actually grill you for not standing/walking but are actually understanding which makes me want to work for these people more than I ever would have thought. Guess that’s how an actual good workplace makes an employee feel.
[htitrsi] (score 1, diepte 1 OP) Are there any boots that are heavily recommended/popular among users here? I don’t mind spending money for some really good shoes
[htiwovg] (score 1, diepte 2) 5’11’s
[htj8vuc] (score 1, diepte 2) rocky s2v
[htjsym8] (score 1, diepte 3) Superfeet greens are fantastic
[htj1bd3] (score 1, diepte 0) Get better footwear. Go to the stores that specialize in footwear made for people on their feet all day (like nurses, construction workers etc.). Don't go cheap! Make sure to get your feet measured (your feet are always changing).  Tell the clerk what kind of surfaces you may be walking on (concrete, marble) and you have to be able to stand in them for X amount of hours.  I personally use Redwings. I work high rise buildings that have marble floors. The pair that I currently have, I've worn for over 10 years and they're still going strong. These look like regular shoes because I wear the "business suite" style of uniform and boots would look "weird" with it.
[htjjvmr] (score 1, diepte 2) I wouldn't order online just yet. Go into a shoe store and have your feet measured first. If you can find one of those specialty stores go there and have your feet measured there. Talk to the salesperson and tell them that you need a shoe that can handle different surfaces and what brand would they recommend. Try them on in the store find the ones you like then either buy them in store or online.
[htk187w] (score 1, diepte 1 OP) Well my workplace lets me wear black runners so that’s a good start. As long as it’s all black its fine.

I can get imaging done for free I just need to wait for my appointment with my doctor, hopefully i can figure out what is wrong, i have a feeling my knee is inflamed. I can walk on it but dear fucking god when I get up from sitting during a break i feel like the entire area feels like it’s gonna break. Do you mind linking me the yoga video you follow? I’ve been thinking about getting into it but kept procastinating, maybe now is a good time to start!

As for insoles i have absolutely no idea which ones are good and which ones are bad, i look on google and half the insoles that have heavily popular reviews on it tend to come from overseas (e.g ones on amazon america).
[htk2rcv] (score 1, diepte 2) I would try taking some advil to manage her pain/swelling. Ice it when you get home or on breaks. Maybe try throwing on a knee brace/sleeve too. I usually throw on a basic compression sleeve for day to day stuff and that will usually give me enough support through the day.


I’m a noob when it comes to yoga, but I found the 30 day beginners challenge a really good starting point
https://youtube.com/c/yogawithkassandra
[htjj503] (score 1, diepte 0) Your post shouldn’t have you walking that much

By tiring yourself that much you are hurting your ability to respond to an emergency situation 

Personally I would find an area to sit down and rest several times a shift
[htjr9ft] (score 1, diepte 0) Walmart sells these boots .. stay with me on this.. that are REALLY comfortable. I walk 4-6mi every day at my location, and they’re super comfortable. Paid about $30 for them and they typically last me a year
[htjzayy] (score 1, diepte 0) My favorite insoles are Vionics. A little pricier than most but one pair lasts me about a year and if you have medium to high arches, they absolutely can't be beat.
[htk7eea] (score 1, diepte 0) You need a sit-down post.   There's plenty of fit guards with sit-down jobs who wouldn't mind walking round and guards with medical issues who need sit-down work.
[htkbzg9] (score 1, diepte 0) Orthofeet.com - the absolute BEST shoes or insoles I’ve ever come across.
[htki6am] (score 1, diepte 0) The most important thing you can do is find shoes that fit you.  Not shoes that fit me, or fit someone.  You need shoes that fit you, preferably sized by someone who knows what foot that shoe was designed for, the Last.   


If your foot is the wrong shape, but the right size, the shoe will "fit" but be uncomfortable.


Once you get a shoe that fits you, you very likely won't need any sort of insole for it, because it will fit and be the right shape for your foot.


For me, Canada West boots fit like a dream.  Most comfortable boots I have ever worn.  Even with their standard hard leather insoles they are more comfortable than soft gel inserts I have tried in the past.



Also if you don't currently wear wool socks, it is worth switching.  Cotton and synthetics tend to absorb or trap moisture, and that can lead to things like blisters, fungus, odours, etc.  Also many cotton socks tend to be a bit shapeless, and it's easy for them to bunch up and cause pressure points.  I strongly recommend Darn Tough wool socks.  Yes they are expensive, but if you wash laundry once a week you really only need maybe 4 pairs.  They're great.



It is also worth examining your gait.  Lots of people drag their heels, they walk on the sides of their feet, they roll over their big toe, etc.  That can really mess you up.  It is well worth paying close attention to how you stand and walk.  For example lots of guys, especially overweight guys, will "stomp" around, landing heavily on their heel each step, and that can really exacerbate any knee or hip or back issues.



I understand, I've had chronic ankle issues for decades.  When I was a teenager my doctor told me I'd never walk or run without pain without orthodics, and I've never worn orthodics a day in my life, and I walk and run without pain as long as I pay attention to my gait.  My brain likes to roll over my big toe on the right side, and as long as I pay attention and make sure I'm not doing that I get no foot pain.
[htnuk2p] (score 1, diepte 0) Good supporting boots and insoles are important. Make sure you can get a good sit break in whenever you can. It's not abnormal for your feet to hurt during and after a shift. Take Epsom salt baths and rest after shifts. Over time you'll get used to it. 

Make sure you're choosing the right boots for the terrain you patrol. If you're walking on concrete and hard floors all day, I'd recommend a lightweight flexible boot like your typical pair of 5'11s with a soft sole. If you're walking rocky & rough terrain, wear hiking boots like Merrells. Always get waterproof/resistant. 

Also, in your free time you should try doing more day hikes when you have time. It's good for recreation and helping keep your feet limber and strengthening your muscles. I noticed a big change when I started hiking more, it felt like my feet hurt less after a shift. 

Have fun at the new job!
[hto41gx] (score 1, diepte 1 OP) I mostly walk on concrete and marble flooring since i work at an institute which has many buildings. The closest thing I can relate it to is a university/college.

I see that 5.11’s are really popular on this sub but i don’t know which one to go for and i believe there’s only 1 retailer where i live that sells them. I also have wide feet so that kind of complicates things.
[hto5aq9] (score 1, diepte 2) I buy the 5.11 Urban Speed's. They're roughly 100 dollars and they're pretty easy on the feet when you walk on hard ground all day. They also have the zipper on the side which makes them easy to put on and take off. They break in pretty fast. 

I'd say go to the retailer to check them out and see if they're comfortable on your feet. If you don't like the way they fit your foot then I'd check out some other lightweight boot/shoe options they might have. I'd recommend avoiding anything with hard toes because it'll be tougher on your feet throughout the day.
[htveohi] (score 1, diepte 0) Wolverine brand boots, wide toes, Dr Scholl insoles.
[huccdn5] (score 1, diepte 0) Boots, adidas or nike
[hv7poux] (score 1, diepte 0) What boots would you guys recommend for standing on concrete all day in a shop?

