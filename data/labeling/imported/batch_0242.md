# Label-batch batch_0242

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
Schrijf het resultaat naar `batch_0242.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 15y7fch, 1v5un0d, 1x37jcb, 9bolyn).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 15y7fch ===
SUBREDDIT: r/walmart
DATUM: 2023-08-22  SCORE: 15  REACTIES: 60
TITEL: Working at Walmart is killing my feet. Any advice?
POST (source_id=post):
I have been working as a food delivery driver since 2018 (a job that for the most part, had me sitting in my car driving around all day with short stops to pick up and drop off orders) and I recently got a job at Walmart as a front end cashier at one of the markets. I work 8 (9 if you count the hour meal time) hour shifts, and about halfway through my shift, my feet really start to hurt, bad. When theres about an hour or 1.5 hours left in my shift, I find myself having to hold myself up at the register and basically walk in place at the register to get my feet off the ground. By the time i get off work, my feet feel like they are breaking. The pain is almost unbearable. I get in my car and get home, and can barely get inside my house because it hurts so much. I take off my shoes and it's like the pain is even worse. I have resorted to having to rest my feet in a bucket of ice water after every shift and taking a pain pill before and after every shift, but by the end of each day, I'm wanting to never step foot in the store again. I don't know what to do to make it better. Any help would be appreciated. I really need the money, and until I find another job that i enjoy doing, I have to keep doing this even though it is killing my feet and honestly destroying my mental health because just the thought of going on and going through that pain is causing so much anxiety. Please help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jxa9sve] (score 13, diepte 0) It starts off like that then u get used to it then the next part that starts to hurt is your legs
[jxaatu0] (score 13, diepte 0) Invest in good shoes! I used to wear whatever old shoes I happened to have and my feet/legs would always feel like yours at the end of the day. I got some Hoka brand shoes and have never gone back because the difference is like night and day. I can always tell when the shoes ares wearing out, because I start getting lots of back/knee/foot pain again.

They are expensive shoes, but I look  at it as an investment since it half of my department are long-time employees who all have knee replacements and tons of other joint problems after decades of walking on concrete with no cushioning. I currently wear the Bondi 8 model in Hoka and they have lasted me for quite a while.

I've heard Brooks is also a good brand, but I haven't tried those myself.
[jxa1w5e] (score 8, diepte 1) I've never had a good experience with memory foam inserts. They get mushy after a couple hours and provide zero cushion or support after that time. The Dr Scholl's "Work" inserts have done wonders for me. They're gel-based and actually last your entire shift. I think they're only $15 or so. Best choice I ever made for my feet.
[jx9y89x] (score 4, diepte 0) You can get shoes with memory foam soles? Perhaps a pair of those would be good for you.


With regards to the money, if your salary isn't cutting it, have a browse of the [beermoneyglobal](https://www.reddit.com/r/beermoneyglobal/comments/10x8ple/freecash_does_what_it_says_on_the_tin/) sub for lots of ways to make extra spending cash!
[jxb4ot2] (score 4, diepte 1) This! I work in a store that recently ripped up all the tile. As a 300 lb. dude who moves ALL night, my feet, knees, and back need all the help they can get. Even New Balance, anywhere from $50 on up are better than Walmart shoes.
[jxb3mzm] (score 3, diepte 2) I swear by the Dr. Scholl's inserts.
[jxbvbfj] (score 3, diepte 2) I bought some Hokas, horribly disliked them. Reallllly wish I could've tried them on first
[jxbfv3y] (score 3, diepte 1) Idk about lack of callouses being the reason for extreme foot pain
[jxaeo7w] (score 3, diepte 0) I have wide flat feet and the only shoes that dont hurt my feet are filas. You need wide shoes with a thick bouncy sole
[jxafguo] (score 3, diepte 0) Podiatrist. If you have insurance, it’s worth it. Also, change shoes mid-shift. 

Save up for a good pair or two of shoes (Hoka and Brooks are two recommended brands, yes $$$, but keep a look out for sales). Even if you find another job not on your feet, decent shoes are life changing.

And if you have a doc, ask what meds are best. for me it’s a combo of naproxen, aspirin, & acetaminophen (don’t take all at once… ask your doc, which one or two won’t rip up your gut.)

Compression socks are great too. I can tell the difference on the days I wear them vs not.
[jxb8gmg] (score 3, diepte 0) Walmart killed my knees!
[jx9zpsa] (score 2, diepte 1 OP) Trust me, if i had the kind of funds that i could spend almost $200 on a pair of shoes i wouldn't be working this job. I started this job because I wasn't making enough for my rent anymore from food delivery, but I've barely been able to make it through two weeks of this job without my feet feeling dead and broken after every shift
[jxa1g21] (score 2, diepte 0) Insoles whether it be foam or gel, it’ll work. Otherwise, find a specific shoe build that’ll work.

Me? Personally I don’t really care much as I’m consistently moving. Pushed carts and now in TLE/ACC, wearing the same style of boots, Survivor Timbers or something like that? I just replace them when they start clopping like Mickey Mouse’s shoes.
[jxaaxjl] (score 2, diepte 0) While a good pair of shoes will help. If your feet aren't used to standing and walking all day you haven't built up the callous's so there will be discomfort for a little while.
[jxaj45n] (score 2, diepte 0) Good shoes were  a lifesaver for me. I also realize that Walmart pay doesn’t always leave room for things like that. Walmart sells so Dr Scholls arch supports that are pretty decent. You have to replace them every few months but they should help. 

Good luck.
[jxbfk3x] (score 1, diepte 2) I never get how they fit in the sneakers.  I tried em once and threw em away.  They are so thick my foot didn't fit inside my sneakers.  So I had to put the original inserts back in
[jx9z8qe] (score 1, diepte 0) get some nike invincibles, my foot pain went away immediately
[jxac66s] (score 1, diepte 2) Yea i had to bail out on DD too. I went from an average 300 per week to $30. Not kidding. 
Unfortunately the part time job reduced hours,  so i may need to get a 2nd job

Any chance u can get a rubber floor mat?
[jxaig2e] (score 1, diepte 1) > I just replace them when they start clopping like Mickey Mouse’s shoes.

But thats the best part. Gotta let them know the master tech is in the house.
[jxa1umg] (score 1, diepte 0) Use Epsom salt in hot water, soak your feet in. Get some shoe inserts, from shoe department.  They help
[jxa57kr] (score 1, diepte 0) https://www.goodfeet.com/
[jxc18h5] (score 1, diepte 1) Oooh are they available in composite toe? I can't wear steel as my job is on cold rooms, including a - 20-25 degree freezer. Steel toes freeze lol but composites are warmer.
[jxbpuuo] (score 1, diepte 2) Not in all situations but it can happen
[jxag540] (score 1, diepte 0) Get you some arch supports, maybe some wide some shoes, and visit a foot doctor. It could be other things causing your feet to hurt such as neuropathy or poor circulation.
[jxai3d2] (score 1, diepte 0) You just need better shoes with quality soles.
[jxajua4] (score 1, diepte 0) They are expensive but get a pair of Hoka Bondi sneakers. They are running shoes with the best amount of padding you can get.
[jxangp8] (score 1, diepte 0) Get you some very good insoles. I used to have bad pain in my feet after work. Then I bought some insoles that offer amazing support. I haven't had any issues these days.
[jxath55] (score 1, diepte 0) No pair of shoes will save you from "undisciplined" feet. Simply meaning that your feet have to adapt to standing on hard floor for 8 hours a day. Give it time and they will adapt
[jxauwbe] (score 1, diepte 0) Get super squishy shoes that's what I do
[jxazkar] (score 1, diepte 0) get better shoes, even if you end up spending a lot of money. It’s worth the investment. when i first started, i was previously unemployed and home all day. it took me a while to get used to it, and i had sore feet after every shift.
[jxb7ou9] (score 1, diepte 0) Really good shoes and custom fit insoles

I used to be fairly cheap with shoes or just buy ones I liked the look of from OK brands (I used to love Puma), but I took a job where I was on my feet 60 hours a week (and only paid for 44, fuck you Hoagland family) and something had to change

I heard about a brand called Ecco and finally bit the bullet buying a paid of $150 hiking shoes that looked good enough to pass for "dress shoes" and then bought a custom insole for like $50 and it was like a whole new world. My back quit hurting, my knees felt better, and I didn't have agonizing arch pain anymore

I was, am, and will always be poor no matter what so $200 on shoes was not an easy decision to make but it was absolutely worth it. The added benefit is those expensive shoes, even with hard wear and tear, lasted like 3 years. If I had cheaper shoes they wouldn't have lasted 20% as long
[jxbaee9] (score 1, diepte 0) Try to get some better/different shoes
[jxbelz4] (score 1, diepte 0) I had similar problems but for some reason after getting home and taking my sneakers off my feet would feel better.
[jxbevs4] (score 1, diepte 0) Can you get a gel pad to stand on? Failing that a pair of running shoes with maximal cushioning and inserts
[jxbh7qo] (score 1, diepte 0) I’m a front end service desk so I’m pretty much stuck in one spot all day. I wear Hoka and Brooks and they have been a game changer. If you go on their website you can usually find clearance shoes. I got mine for $59 each and each paycheck I grabbed another pair.  Have 4 pairs now and I’m happy to have them.
[jxbjcbz] (score 1, diepte 0) Hoka dot com. Best shoes ever. Look at the professional one or walking ones
[jxbmbls] (score 1, diepte 0) As someone who can relate... if you can afford it, try some brooks glycerin 20s ... my feet never hurt now EVER, but when I was wearing nikes.. and I had many different expensive pairs... my feet always hurt, and so did my lower back. Thankfully, I don't have to deal with it anymore.
[jxbyimn] (score 1, diepte 0) Okay, as a flat footed individual, here is my advice. 

Get some Skechers. Add in some extra padding, especially arch support. It will relieve some of that pressure. 

After EVERY shift, take a hot bath with Epsom Salt (or just soak your feet but it will help to soak your body as well). 

Do not wear flat shoes. At all. Worst idea ever.
[jxbzene] (score 1, diepte 0) Good shoes. Also next time you're at Walmart and have some time, go to the pharmacy department. They usually have a Dr Scholl's thing you can stand on, run a couple quick tests, and it'll tell you your ideal insole for each foot. Fyi, they can get expensive, but SO worth it! I have a peripheral neuropathy (nerve damage) which causes my feet to burn and get sore and cramped very easily, and my job requires I need in my feet anywhere from 10-14 hours. The insoles are a game changer.
[jxc7djr] (score 1, diepte 0) I’ve said it before and I’ll say it again: COMPRESSION SOCKS! Seriously, life changing. The pain was so bad I wanted to cry by the end of my shifts. My sister kept telling me to try compression socks, but I didn’t listen. Then a doctor told me compression socks and I finally listened. It isn’t instant relief, but in time the pain will go away, or at least lessen significantly. Decent shoes and insoles are a must, too, but the socks make the difference for me.
[jxc7wy2] (score 1, diepte 0) Yo! With flat feet you're missing out on a lot of arch support and that can increase your likelihood of developing plantar fasciitis. I have flat feet and developed both plantar fasciitis and achilles tendinitis. It got so bad I felt like I was walking on nails. I went to a specialist and they recommended me powerstep arch support insoles, which insurance didn't cover but I bought some on Amazon and they've made a huge difference!! I recommend these + some kind of additional insole like Dr Scholls on top of them for extra support.
[jxc7yx3] (score 1, diepte 0) The only thing that has worked for me is to change my shoes at lunch. It doesn't matter what kind of shoes I wear. For whatever reason, if I change my shoes at lunch I get an incredible amount of relief.
[jxc83ld] (score 1, diepte 0) Good shoes with good insoles, compression socks, and a frozen water bottle or two to roll with the bottoms of yer feet, it won't be overnight, but the pain with dissipate  as you get used to working on yer feets
[jxccqxc] (score 1, diepte 0) Cut your feet off lol
[jxcmj3s] (score 1, diepte 0) I have like 4 pairs of brooks and I don't wear the same pair everyday seems to help
[jxcobj4] (score 1, diepte 0) Get some good shoes. Also, start massaging your feet at night and in the mornings.
[jxcoxcc] (score 1, diepte 0) You will start with the pain until you get used it. Also, just wear comfortable shoes preferably the ones that are orthopedic shoes and sweat absorbing socks. When you get home, laid on your bed and try to put your legs up straight because your blood goes all the way down since you’re standing up and it makes it hurt more. This will relieve it a little bit. Make sure to massage your feet with Vix VapoRub to remove the swelling. Also, take some pain medicine.
[jxcq99d] (score 1, diepte 0) Skechers. also get ARCH SUPPORT bands like 5 bucks on Amazon.
[jxcuidv] (score 1, diepte 0) Compression socks
[jxd38yw] (score 1, diepte 0) I’m a cashier and my store has rubber mats for us at the registers. I’m guessing your store doesn’t have them? Mine usually only hurt when I’m on SCO for a certain amount of time. I’ve worked as a Walmart cashier for almost a year at this point so I’m pretty used to it.
[jxdge4v] (score 1, diepte 1 OP) We have the little black mats at the register. (I guess they are rubber. I've never checked) They don't seem to help at all though and my feet feel like every single bone is breaking after my shift
[jxghjjs] (score 1, diepte 2) Oh geez. I haven’t used any personally, but I would say go with what a lot of people are saying, either compression socks, some sort of insoles, or the Hoka/Brooks shoes.
[jxd7s35] (score 1, diepte 0) As a Cap 2 TL, I was walking 20-24k steps a night on average, and my feet were feeling like a toothache every day. I was only able to get to sleep after prodigious amounts of Tylenol and ibuprofen. 

After seeing my doctor, I was diagnosed with Achilles Tendinitis in both my heels as well as Plantar fasciitis in both soles. I was turned on to the website Orthofeet.com, where I was able to purchase orthotic shoes and specialized replaceable insoles specifically for the conditions I was experiencing in my feet. 

The shoes are very well made and very durable. They even make work boots with composite or steel toe inserts. They have a much broader range of sizes for uniquely shaped feet, like EEE widths. But, the most important part is that the insoles of those shoes come with spacers and shims to perfectly tune to the shape of your feet. The insoles do need to be replaced, at least in my case, every 3 or 4 months, but the shoes have held up for over 2 years with no real signs of coming apart like with cheaper shoes. 

Those shoes and insoles really made a huge difference in my work life and, after a while, completely eliminated my pain and discomfort. I always know when it's time to get a new set of insoles when my feet start to ache again after work. 

Hope this helps!
[jxdty6k] (score 1, diepte 0) compression socks have helped me
[jxek69n] (score 1, diepte 0) Figure it out because you're fucked if you can't handle a job that requires you to stand.
[jxhdhxz] (score 1, diepte 0) I always used Biofreeze back when my feet used to hurt. Now, between work, band rehearsal, and the occasional hike, I can walk miles without feeling anything because I got used to it. My boss at my other job is diabetic and has super flat feet and swears by Brooks Ghosts + compression socks.
[k8lnv58] (score 1, diepte 0) I have tried many different shoes and only thing for me that works is good insoles I have to change them every 3 months, I get the sof comfort . Anyway I don't make much and can't afford nice shoes but I got a pair of caterpillars which on nice through afterpay it was 20$ every 2 weeks for 6 weeks.
[k9iu5mh] (score 1, diepte 0) Hey, long time foot pain sufferer here. I've been through it here at Wal Mart too, and I eventually stumbled across oldbonestherapy.com and tried some of their products. The calf compression sleeves and the compression socks were a game changer for me. 

I even bought an ankle compression sleeve as well, so I'm running three kinds of compressions plus insoles in my shoes. It's a racket, but I've finally got it mostly under control.

Don't be afraid to take acetaminophen or use some tiger balm or both.
[mf3bsz2] (score 1, diepte 0) I currently work at Walmart and I would like to say if ur scheduled 9 hours ur technically only working 8 the lunch breaks are 1 hour but u clock out for those so therefore ur only getting paid for 8 and not 9 cause ur off the clock for ur hour lunch break I have the same problem tho with my left leg and my feet being really sore I work at the self checkouts and not sure what causes it it's an every night thing I usually take 500mg over the counter Tylenol 3 of those for my leg pains and that seems to last me until the end of my shift but once I get home that's when the leg pain kicks in I don't want my body to rely on Tylenol everyday so I'm jot sure what else I can do for the leg pain
[ndtbwm3] (score 1, diepte 0) I wore $200 Brooks and my feet were still in pain. Get a doctor's note and that dumb store will grant you extra breaks
[ndve3mr] (score 1, diepte 1 OP) Ii quit that job a long time ago. The management sucked. Would leave me as the only person on a register with a line of 20 people amd I would ask for backup and they would say they would send some then never actually send it. Meanwhile, I can see the lead and 4-6 other workers standing around customer service just talking to each other and doing nothing. So im having customers ger mad at me while they are just standing around doing nothing
[jxa01i1] (score 0, diepte 0) Get a cardboard box and cut insoles out it. You might have to change it everyday but they are free

=== THREAD 1v5un0d ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-07-25  SCORE: 0  REACTIES: 55
TITEL: Does anyone else not wear the safety shoes anymore?
POST (source_id=post):
My feet couldn't take that shit no more y'all boys, I ain't gonna hold y'all. I wear my Airmaxes.

The thing I realized is no one is even checking people's shoes here.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ozlu4pt] (score 60, diepte 0) Dumb hill to die on, but ok
[ozlswkb] (score 19, diepte 0) Nope, not worth the termination or possible loss of toes. I work in DS and we have a high chance of getting our feet smashed by 700+ pounds from a fully loaded cart. I just seen a girl in here asking if she can sue because her belly button piercing got RIPPED OUT by a machine even though there’s policies about certain jewelry, hair style/length and clothing (including shoes too) get fly for occasions that require it not work you may end up paying the price for not being prepared or responsible for your own safety
[ozlynpq] (score 14, diepte 0) You're gonna get your foot crushed and come back bitching here aren't you. Or get fired for not wearing ppe. 

Get comfier shoes but protect yourself because I promise you any discomfort from your current shoes is WAY better than a bunch of flattened toes. Some of you are incapable of learning without experiencing it first though so do what you want.
[ozlsihe] (score 13, diepte 0) Careful. My site sends people home for it.
[ozm6byo] (score 11, diepte 1) Yep. Safety here and a Safety term comes with a 5-year ban. It’s behavioral so within the AA’s control. People get fired and point fingers but it does them no good, they’re out and banned.
[ozlvx5u] (score 7, diepte 0) i once accidentally dropped a box on my foot cs it was heavy, so i will always wear them😭
[ozlwvs5] (score 7, diepte 0) I wouldn't be surprised if the majority of people at my FC don't wear their safety shoes, I even notice management wearing sneakers (god forbid they catch you using unapproved earbuds though). But if you do hurt your feet you're going to be the one responsible and could be denied worker's comp
[ozlx5ht] (score 6, diepte 0) Ah this is a set up. You wanna know if I wear my safety shoes so you can track me down and drop an anvil on my foot.
[ozm1x3i] (score 5, diepte 2) If I drop a brake rotor on my foot in pick, possibly. And you never seeing anyone get their toes injured is meaningless, unless you were able to have eyes on every AA across all areas of the building and all shifts continuosly then you had no idea who, or how many, got injured or how. Safety doesn't report injuries to AAs. Even in ASC meetings they only tell numbers, departments and general type of injury.
[ozm23z5] (score 5, diepte 2) Drop anything above 30 pounds on your toes right now, and come back to me with how it feels. Probably not pleasant, maybe even might end up with a couple bruised toenails. It isn’t about loss of toes, it’s about if you get injured in any capacity because you aren’t wearing the Amazon standard PPE. You don’t have a case, you will lose. It’s the standard for a reason
[ozm63wj] (score 5, diepte 2) It's all about liability. If they tell you that you have to wear them, and you don't, then get an injury because of it, it's your fault. If they don't tell you or provide them, and someone comes in and gets a foot injury because of it, they can sue.
[ozlzd5l] (score 5, diepte 0) They’ll get noticed quick enough. Nikes are a dead giveaway that you’re not wearing safety shoes.
[ozm25sr] (score 4, diepte 2) As safety in an AR site, we just had someone crush their 1st thru 3rd toes and are now on a medical leave of absence for 2 months awaiting reconstructive surgery. They were in pick on the AR floor and were given a car component in a plain cardboard box, didn’t realize it was 35 lbs and at the top of the bin. 

Lost grip and now their toes are jacked up. The rules are written in blood and bone.
[ozlzrld] (score 4, diepte 0) Thats the dumbest way to get a safety write up and lose your job 💀
[ozm2gh2] (score 4, diepte 1) This is true. It’ll also likely track headphone usage. There’s a reason the approved headphones are only in orange.
[ozly2cx] (score 3, diepte 0) When I was an AM we started cracking down and checking at start up. Anyone without them got sent home on their own time
[ozm0xok] (score 3, diepte 0) Our PA just handed us some ear plugs and said AI is going to be watching us for things like PPE and phone usage.
[ozltiar] (score 2, diepte 1) Just keep some with you
[p28b5g1] (score 2, diepte 2) Completely agree, its ridiculous wearing a hard hat,safety vest, gloves, ear plugs and steel toes all at a fc.... did the same work for years and only people who got injured were the ones trying to scam the system.... huge waste of money and materials imo. I agree on the gloves but the rest is overkill in my facilty.
[ozlzrjg] (score 2, diepte 0) K.
[ozm31m6] (score 2, diepte 2) I’m just trying to get to November and hit my 5 year bonus
[ozm3lnx] (score 2, diepte 0) No, I'd like to keep my personal shoes looking nicely for as long as possible and keep my toes.
[ozm5c3i] (score 2, diepte 0) Just wear the f’ing shoes. Such a dumb flex
[ozm7nve] (score 2, diepte 0) bro gonna lose his job because he doesn't like wearing his shoes. in this economy. what a joke
[ozlr1ad] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[ozls7zk] (score 1, diepte 0) Yea sometimes I do and they don’t check at mine either
[ozlsm6y] (score 1, diepte 0) They check at mine, but not every day. Some days Managers are standing at the front door looking and sometimes it’s the safety crew walking around
[ozmahv3] (score 1, diepte 4) You’re partially correct. Items up to 40 lbs are stored at certain newer generation AR facilities. Others are limited. There are management tools that show limits for each site.
[ozmfwye] (score 1, diepte 6) Even 20lb items can break toes. I can go into the physics behind it, but clinically it only take 1-4kN to break a toe, and a 20lb item at 6feet high produces that amount of force.

Furthermore, safety shoes are not just there to protect your toes. The standard they adhere to covers puncture resistant soles and static/electrical discharge protection.
[ozmcbzu] (score 1, diepte 3) If someone slips and hits their head, do we all need to start wearing helmets?
[ozm9zpq] (score 1, diepte 2) You do have some heavy items that can hurt when dropped on your toes.
[ozp16iq] (score 1, diepte 4) Ive been wearing them for almost 7 years now, we'll before they were mandatory just because they were free. I also wear them outside of work because I'm too cheap to not use the free shoes lol
[ozmqr9g] (score 1, diepte 2) I'm a packer at an AR facility and I once had 3 big charcuterie boards fall from a chute about 2 feet onto the top of my foot. Let's just say I could still feel them when they hit the top part of my foot, but I was glad for those composite toe shoes. Your experience isn't everyone elses...
[ozm02sm] (score 1, diepte 0) I’ve worked for Amazon so long I stopped buying real shoes and mostly just wear their safety shoes. You get use to them. And I save a decent amount of money.
[ozm1yl7] (score 1, diepte 0) ![gif](giphy|JYZ397GsFrFtu)
[ozm2gpy] (score 1, diepte 0) I’ve dropped cat litter and cases of monster on my feet and been so thankful for my safety shoes, I’m not risking it tbh. I’m not gonna lose a toe for Amazon
[ozm64oe] (score 1, diepte 0) I seen someone get their foot run over by a pit, broke his foot and toes.. took his shoe off and there was blood everywhere.
[ozm8dz7] (score 1, diepte 0) Doesn’t your building have shoe cover? For some reason shows from Zappos fucking suck and hurt my feet to the point of injury I just wear steel toe boots from that costed me $40
[ozm8ilg] (score 1, diepte 0) We have shoe covers at our site for people who forget to wear their safety shoes. You could wear whatever shoes you want and put those on over them.
[ozmbx66] (score 1, diepte 0) Wear the shoes with good insoles
[ozmc1vr] (score 1, diepte 0) Literally just the other day I had a brand new AM that’s not even on my side of the warehouse approach me acting all positive and complimenting my cool looking shoes, and then asked if they’re safety shoes. Yes they are. 

I pretty much got randomly checked because this AM thought my shoes looked too stylish. Not worth the risk.

No doxxing but fuck you AM David and your fake friendly introduction just to check my shoes. I know exactly what type of manager you are. Follow policy y’all because you never know what leadershit you’ll run in to
[ozmdb4j] (score 1, diepte 0) Please put your safety shoes on, I promise it isn’t difficult. When your safety shoes credit comes around, order different shoes than the ones you have now
[ozn6wa2] (score 1, diepte 0) That's one way to get fired and get workers comp denied
[oznauv1] (score 1, diepte 0) Not worth it bro. I got away with it for 3 months, but a random manager came up to me when I was about to clock in and told me to go home. Thankfully I didn't get fired or a write up. Was able to get converted to a blue badge still....
[ozo0ujk] (score 1, diepte 0) I fluid load and shit drops out of un-taped boxes constantly. The shoes are critical.
[p0145ea] (score 1, diepte 0) My faclity has made it VERY clear that if we are caught without safety shoes on they will send our asses home to either get them or stay the fuck home.

Unless you talk to safety for the grip things OR safety is helping you order new ones

But they are checking especially if they look like normal sneakers
[p0dviqa] (score 1, diepte 0) Nah. Get the dude shoes and ask for a clown safety shoes you will have comfortable with it.
[p0n740q] (score 1, diepte 0) At my site, they’ve definitely increased writing people up for it.   
As much as I want to wear my regular shoes, it ain’t worth the write up. 

A few weeks ago, an OM who walked the floor gave those without appropriate shoe wear two options: either get them on then and there or go home(which is crazy considering half the building doesn’t live where my site is located. Think like 3/4 hours away).
[ozma0ba] (score 0, diepte 3) I'm talking about AR facilities. We do not have 30 pound items.
[ozmc8rh] (score 0, diepte 5) That's my point. Some facilities do not need their workers to wear safety shoes. 35 lb items are not stored at my facility.
[ozmkgp0] (score 0, diepte 4) If you can't understand it, I can't help you. It's about covering their ass, they don't actually give a shit about you.
[ozmaawb] (score 0, diepte 3) I worked for years at an Amazon warehouse without safety shoes. 

I got along just fine.
[ozm5von] (score 0, diepte 0) I didn't wear em for a week and got written up lol
[ozm7ma2] (score 0, diepte 0) Going on a few years with no safety shoes, as flex though. Never been checked or injured. I notice a lot of people at my FC don't either or wear the toe caps every day.
[ozmdldu] (score 0, diepte 0) Just buy the shoe covers
[ozlu7le] (score -1, diepte 2) *I* don't need them because I have a shoe accomodation but I was warning OP.
[ozma7yw] (score -1, diepte 3) I'm going to call bullshit on that one. 35 lb items are not stored in AR facilities.
[ozlzwx5] (score -5, diepte 1) Not all people that work for Amazon have a risk of "possible loss of toes." You think someone that works at an AR facility as a picker is going to hurt their toes? Of course not. I worked at an AR facility for years before the safety shoe policy was implemented, and I never saw anyone get their toes injured. 

It is absolutely stupid for some people to be required to wear these.

=== THREAD 1x37jcb ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-10-11  SCORE: 0  REACTIES: 55
TITEL: Safety Shoe Accommodation
POST (source_id=post):
I’m sure I know the answer to this, but is there a way to get an accommodation to not wear safety shoes? I have really really wide feet (I’ve tried literally everything trust me) and flat feet, so my own shoes would make my days a lot better. I’ve had surgery on my feet before so my doctor would happily sign something to back me up. But if it wouldn’t even be allowed, then I’d rather not try. Thank you for reading

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pf8gjlr] (score 19, diepte 0) https://preview.redd.it/1ynl282b6uuh1.jpeg?width=640&format=pjpg&auto=webp&s=6b32e1711864e7df121d8f57fe64792975b74610
[pf8hqbc] (score 12, diepte 0) I use metatarsal guards, on the RFI my podiatrist just said no safety shoes, must be allowed athletic shoe for full range of motion in toe box. If you tell your provider you work for amazon, most if them show compassion
[pf8ghp8] (score 9, diepte 0) They make wider shoe options or you could see about using shoe covers?
[pf8pukm] (score 8, diepte 0) You can get shoe accoms but you’ll  still need to wear the osha toes over whatever shoes your accommodations approve
[pf8gocf] (score 6, diepte 1 OP) Thank you Rosa parks 🙏
[pf8gjtn] (score 6, diepte 0) Yes just type in accommodations in the search bar on a to z. Then follow the instructions. Your doctor needs to be very specific.
[pf8q38z] (score 6, diepte 1 OP) Yeah I’ve been seeing people mention metatarsal guards which I’d like a lot more than the work shoes I wear
[pf8hxxf] (score 5, diepte 1 OP) I’ve been with my specialist for 6 years. We’re like this 🤞 (professionally)
[pf8mtr8] (score 5, diepte 2) My situation was similar. I was on light duty for nearly a year cause I didn't want surgery. Never had any problems with my feet until the safety shoe mandate.. I will never wear them again.
[pf9dho1] (score 4, diepte 2) Metatarsal guards technically aren't correct as they dont cover the toe box correctly, but there are caps
[pf8glrd] (score 3, diepte 0) I also have really wide feet and order not only a size bigger but looked for shoes specifically with W options. Trust me when I say you’d rather have the shoes on instead of a toe that gets squished like a grape
[pf8gvgp] (score 3, diepte 1 OP) I work in sort so things are no heavier than 25 pounds of even that. I know the risks and I take them seriously, I just hate how squished my feet get. Even with the widest options (it’s the composite insert more than the shoe itself)
[pf8ixen] (score 3, diepte 1) Children’s shoes? lol   
Not pediatrics homie, it’s   
Podiatry
[pf8ixzc] (score 3, diepte 2) I feel like I see more people in metatarsal guards than in safety shoes in my building, including leadership. I used to be able to find shoes with a generous toe box to use my subsidy but I think the manufacturers have downgraded the quality of the shoes they are offering through Amazon.
[pf8j5s1] (score 3, diepte 3 OP) I haven’t seen that at my warehouse but I love that it’s possible! I agree with the quality being downgraded. I had to buy the ugly Hey dudes because the other shoes I had always got destroyed or felt terrible
[pf8lfb4] (score 3, diepte 1) Mine cause me so much damage I thought I had gout until the doctor said it was Probabaly more of a work injury.   
I was pretty much crawling to my stations when I first started.
[pf9hg2v] (score 3, diepte 1) Someone dropped pallet on my foot. Safety shoe saved my foot.
[pfalruk] (score 3, diepte 0) I use the metatarsal guards. I went to a podiatrist and was told I have tendinitis and planters fasciitis in both feet. I got my paperwork, submitted my accommodations and it was approved within two weeks.
[pfczdfr] (score 3, diepte 0) Look for shoes with a 2E, 4E or 6E width depending on what you need. Not just the Wide
[pf8gw8i] (score 2, diepte 1 OP) Thank you
[pf8ou8p] (score 2, diepte 2) I had to forego inserts because I also need the room to splay my toes. It helps more for my particular situation, I don’t have wide feet but had surgery on both & screws in both so I really like to accommodate for toe splay & swelling. If I wear the inserts my toes just jam into the top of the shoe, even if I order the widest option and size up. I did order a shoe with a massive sole though.
[pf8hnz0] (score 2, diepte 3 OP) Trust me I wouldn’t let go of safety shoes to get into an equally hurtful shoe for me lol
[pf8pjpf] (score 2, diepte 2) Thank you! I get the words mixed up all the time lol
[pfbu39n] (score 2, diepte 3) I wasn’t able to get into a podiatrist since they had insane office hours and overbooked.  
My friend found this hoka looking shoe. Super ugly looking but no one has noticed that it’s not a safety shoe.
[pf8mk03] (score 2, diepte 0) I have to order the super wide shoes, but I do think the quality has gone down over the years because I’ve ordered the same shoe more than once and the newer ones hurt where the older ones did not. That being said, those shoes have save my feet multiple times.
[pf8ohcr] (score 2, diepte 1 OP) I’ve had those.Still too tight but better than others
[pf9ep4i] (score 2, diepte 0) 1. Yes you can have an accommodation.   
2. No you cannot not wear safety shoes.

Basically what will happen is you may be exempted from Zappos selection, but you’ll instead be forced to wear the clown shoe looking overshoes over your regular shoes.

https://preview.redd.it/64tm0y1iyuuh1.jpeg?width=700&format=pjpg&auto=webp&s=bd573dbe524fbbc33ef9708d18e4fb0a8911e000
[pfattei] (score 2, diepte 1) You can also buy safety shoes from anywhere.  Doesn’t need to be Zappos.
[pfbd1z5] (score 2, diepte 1 OP) I mean it’s not even about not wearing safety shoes for me. It’s just that my feet are so oddly shaped and wide that no safety shoes (let alone regular shoes) fit me very well. I don’t mind wearing the slip on covers or getting custom shoes. My feet aren’t even long (I’m a pretty short guy) they are just wide, flat and thick
[pf8folq] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[pf8gton] (score 1, diepte 0) Yes. There’s a cover they can give you to wear over your pediatric shoes. You have to go to the dr, have them agree you have feet problems that are being caused by the work shoes, and they will sign the paperwork. Take it back to HR or upload it in the app, and then wear your nice cloud shoes. But it has to be the actual pediatric shoes or the site can get you for medical fraud I believe
[pf8h25v] (score 1, diepte 1 OP) Can’t be pediatric recommended shoes?
[pf8hfux] (score 1, diepte 2) Probably can be. I’m currently in the process of getting the accommodation myself, so I’m not 100% certain. I’m assuming as long as as you can prove they’re actually shoes to fix your foot problems (I have Morton’s Neuroma and tons of Ankle/lnee/hip problems stemming from bad feet), then you should be good. Just don’t try to be those people who lie and then come in with Vans or some shit.
[pf8jau1] (score 1, diepte 1 OP) It is a headache. I’ve gotten every wide recommended shoe from Reddit and at my warehouse
[pf8qudo] (score 1, diepte 2) You’ll need to go to a real work boot store like redwing. Do you know your bannock size?
[pf8knct] (score 1, diepte 0) You might be able to use “metatarsal guard”. A lot of us use them at my site. They’re on the AMZN website, $9.85.
[pf8o9to] (score 1, diepte 1 OP) Thank you!
[pf8ks00] (score 1, diepte 0) There is someone at my site with an accommodation like that due to chronic tendonitis. She wears whatever sneakers are comfortable for her and puts the Turbo Toes over them every day, been doing it for years. So they definitely do have that option as an accommodation.
[pf8mrkv] (score 1, diepte 0) https://www.zappos.com/p/mens-skechers-work-tilido-fletchit-comp-toe-black-2/product/9949432/color/60041

Only comp toe I can find that fits good for wide feet and their slip ins
[pf8wqba] (score 1, diepte 2) What size are you? Size 11 x wide fits me perfectly
[pf8nu8j] (score 1, diepte 0) Probably not I’ve seen someone with broken feet with like brace thing on so I don’t know
[pf9boht] (score 1, diepte 0) Look at 'barefoot' comp toe shoes.
[pfbcdfe] (score 1, diepte 1 OP) I’ve tried researching some but never found a real recommendation. Just lots of posts of people saying they’d try them
[pfc0xoc] (score 1, diepte 2) I have Jim Greens, and they are pretty solid. They make cusrom shoes, so maybe they could make some for you on their 4e form? Normal bfar with comp toe is 2e. Size 7 is 4 inches wide inside (I have 7). They are proper boots built like tanks.
I also splurged for gaucho ninjas carpenter shoes, but it was before tarifs and all that mess. They are lighter than Jim and fit more like a glove than a boot. I wouldn't risk ordering them now. I'm sure they both last forever. 
If you have any questions, ask.
[pf9ed6v] (score 1, diepte 0) My doctor wrote on the accomodations paperwork that I have plantar fasciitis and that I needed regular shoes. These are what are on my shoes and I just wear regular sneakers and no managers say anything to me. 🥲

https://preview.redd.it/scgzp0deyuuh1.jpeg?width=535&format=pjpg&auto=webp&s=1d184c9716b5c618077907c9507d9bac6c4d4e18
[pfbch85] (score 1, diepte 1 OP) Yeah this is the metatarsal thing I believe
[pfd2ven] (score 1, diepte 2) so yeah if you require custom shoes, def seek out accomodation, or simply ask for a set of the turbotoe overshoes.

Alternatively, you can ask for approval to seek out and puchase your own safety shoes, and a legit reason why, and just provide a link or such of the shoes you need, and see if they will approve the purchase and allow you to reimburse the purchase.
[pfbbqqz] (score 1, diepte 0) I got a pair of Bates military style men's boots in 4E from Zappos the other day.

Prior to that, I paid out of pocket for a pair of men's Carolina 2E boots.

Comp toes suck and don't fit right. I miss being able to wear steel toe. Never had any issues with those.
[pfbda12] (score 1, diepte 1 OP) Yeah it sucks they banned steel toe
[pffiobp] (score 1, diepte 1 OP) Yeah I usually get that type of wideness. If they don’t let me get the accommodation I will probably try to find somewhere that does custom shoes
[pfd4zrz] (score 1, diepte 0) No you can’t not wear safety shoes. It’s a safety issue obviously and OSHA wouldn’t allow it either along with Amazon.
[pffiidn] (score 1, diepte 1 OP) Appreciate it 🙏
[pfevc6t] (score 1, diepte 0) As someone who has wide feet, you have options stop being lazy and stubborn and just get a pair
[pffignv] (score 1, diepte 1 OP) Keep crying
[pf8j37l] (score 0, diepte 0) Get your manager to open an Embark case for you and have your doctor sign off on wide safety shoes. You can then get the credit applied to a shoe purchase or reimbursement after purchase. Just make sure you buy the right shoes/boots as I hear it’s a headache to open new cases for refunds/credits.

=== THREAD 9bolyn ===
SUBREDDIT: r/walmart
DATUM: 2018-08-30  SCORE: 8  REACTIES: 54
TITEL: Help!! Walking approximately 10 miles a day on concrete is killing my feet. Does anyone have suggestions on shoes? I was told that Sketchers were a good choice. I did not find that to be a good choice for me. I am wearing New Balance today. My feet still hurt! Help!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e54k77s] (score 17, diepte 0) Find comfortable shoes, then put in a good pair of insoles. Sadly there's no perfect pair for everyone, so it takes some trial and error.
[e558gm9] (score 17, diepte 1) >Hi, Billy Mays here for *Fat Fuck Insoles* ^TM to show YOU, yes you you fat fuck, the power of specialized rubber!
[e54lw77] (score 13, diepte 0) I wear New Balance, I get the Doctor Scholl's Fat Fuck insoles for Fat Dudes who stand and walk all day, I take 2 motrin at the start of every shift and 2 more at lunch (3 on the 4th or 5th day of a stretch,) and I just kinda have to deal with the pain.  Eventually, your feet will stretch and flatten and it will get better.  Never quite go away, but it will stop being complete constant pain and be just a dull ache for a little while after long times on your feet, and go away faster when you DO get off of them.
[e54m8qg] (score 8, diepte 1) Wtf
[e54lxk4] (score 7, diepte 1 OP) After I have been off of my feet for a time then attempt to stand, my feet burn and I have immense pain.  The intensity of it drops after I am on my feet for a few minutes. 

There is never a moment that my feet are totally pain free. I may add that I am 55 years old. My weight is average. Don’t know if either of those are mitigating factors to foot pain. 

I simply know this absolutely sucks!!
[e54n9b8] (score 5, diepte 2) > After I have been off of my feet for a time then attempt to stand, my feet burn and I have immense pain. The intensity of it drops after I am on my feet for a few minutes.

Congrats, you probably have plantar fasciitis
[e55dbvo] (score 4, diepte 2) lol, I forget what they're actually called.  "Heavy Duty" or some other pun for heavy guys who do a lot of work.  They're made out of some of the hardest foam I've ever seen, but it's the perfect shape/resistance to work for me.
[e55b4zl] (score 4, diepte 0) As somebody with feet issues. Asics. Sketchers are the worse!
[e54jki1] (score 3, diepte 0) A good idea is to use the dr scholls foot measurement thingy that will tell you the best insert for your shoes.  With the right insert for your arch, you can walk forever no matter what shoes you have.
[e54l4xn] (score 3, diepte 0) I just got used to it.
[e54jejv] (score 2, diepte 0) The only ones that work for me are Nike air max. Expensive but well worth it
[e54kw2s] (score 2, diepte 1) Agree with this. I ordered some of these online and they help immensely. I still have pain but it is less.
[e56iynv] (score 2, diepte 1 OP) Bought some today! Had no idea I was flat footed. What the hell- 🤨 thank you for the suggestion!
[e54lfvn] (score 2, diepte 0) Not recommending this but i pop ibuprofens or aleve throughout the day. And i have insoles. Honestly its just a pain you have to get used to. But thats what gets me though the day.
[e54mqww] (score 2, diepte 2) im 19 and the same thing happens. im even underweight. cant imagine how much pain id have if i were STRONG and weighed 165lbs instead of 130.
[e54ufv9] (score 2, diepte 2) Go to your general practitioner and ask for a recommendation for a podiatrist. Go there and get custom inserts built for your shoes. You'll be looking at a hefty investment of about $500 USD but your feet will thank you when you're 80 and your back, knees and feet haven't completely given out.
[e5561ub] (score 1, diepte 1) I miss my Nike air max. One of the most comfortable shoes I’ve owned
[e54jjdy] (score 1, diepte 0) I work in ogp and I've really liked the Adidas with the Cloudform soles.
[e56j22u] (score 1, diepte 2) I hope your feet feel better, which leads to more productivity,  which leads to promotions and bonuses :)
[e560irn] (score 1, diepte 1) Exactly!  I use New Balance with a $17 insert. I don't have issues with my knees and lower back anymore.
[e54kg16] (score 1, diepte 0) I had the same problem and ended up getting a pair of Timberland Pro combat boots (soft leather tan ones not the harder leather shinny black ones) and my feet have been fine ever since. I use the cheap memory foam Insoles we sell (thick ones sold by shoes, not thin ones from pharmacy/otc) and get a new pair about once a month.
[e54m6xn] (score 1, diepte 2) I feel ya. Im 34 and super fat. I get the same sensation too. I just got used to it. It sucks. I hope you find something that helps.
[e54mbvt] (score 1, diepte 3 OP) Thank you!! 😊
[e54odas] (score 1, diepte 3) 26, 170. Tbh, it was worse when I was underweight. Yes, I weigh more now, but it bothers me less now as I built up tolerance/endurance. 

Its more than just how much you weigh.
[e55jcuu] (score 1, diepte 3) Yep, describes it to a T.
[e54nll2] (score 1, diepte 2) Weight might mitigate pain, but sadly as you get older the more painful it will become. Just the nature of things. 

Honestly, during my breaks I just stand or keep walking.
[e56h7lm] (score 1, diepte 2) Yeah, that’s plantar fasciitis. It’s super important when you get off work to ice your feet. Just get a bucket or foot bath, put cold water and ice in there, and soak your feet for 20 minutes (or as long as you can stand to). This will bring the inflammation down. Also, stretch your calves and Achilles’ tendons as often as you possibly can. Stand on stairs with your feet together, then hang one heel down off the step. Do it with your knee straight (stretches your calf) and then bend your knee (stretches your Achilles). Hold each of these for a few minutes. Tight calves can lead to horrible plantar fasciitis. Also, never go barefoot. Wear shoes with good arch support all the time, even at home. You can see a podiatrist for this, but they also make a leg brace that stretches your foot while you are sleeping by keeping your foot flexed. A podiatrist can also prescribe a topical anti-inflammatory like Voltaren gel. You may also benefit from physical therapy to strengthen the instrinsic muscles in your feet. 

I know that sounds like a lot, but my daughter (a pre-professional ballet dancer) had a horrible time with PF, and we finally took her to a foot and ankle surgeon who’s the doctor for a major ballet company, and that was her advice. My daughter did all of it, and it did work, though the recovery process was about 6 weeks. She began feeling better fairly quickly - it just took 6 weeks to be completely pain-free. 

Best of luck. PF is noooo fun, and there are no quick fixes, unfortunately.
[e56ijz5] (score 1, diepte 3 OP) Thank you!! I would rather spend 6 weeks working toward better health than the rest of my life in pain. I’m 55 and who knows how much longer Sam is going to own me.  😣

I appreciate the time it took you to write this. Best to your daughter- what an accomplishment!!
[hlx93lq] (score 1, diepte 1) Literally the worst advise.
[jxaj5xp] (score 1, diepte 2) so give better one
[e54ndya] (score 1, diepte 0) Dr Scholl's makes a particular shoe sold at Wal-mart that comes with a comfortable insole. I bought a pair of those and added an extra pair of dr scholls insoles (for science) and that mitigated the pain from standing quite well
[e54np4p] (score 1, diepte 0) Good pair of shoes and maybe insoles are the only thing ya can do. Outside of pushing carts, I’ll hike a lot and sometimes more than 20 miles (average 15-20 though), shoes are very important and can make a world of difference.
[e54nthk] (score 1, diepte 0) I'm super heavy (225lbs) (though I'm a bit younger) and have never experienced anything like this...

You may want to get in contact with a doctor. Get some Doctor Comfort shoes or something. They'll be good for you.
[e54nyju] (score 1, diepte 0) Cole Haan Tennis shoes are the only shoes that work for me. I’ve tried them all. I was putting in access of 15 miles a day on the concrete . My friend wears nurse shoes. I must say my daughter tells me I look like I’m wearing bowling shoes but hey, my feet are not hurting any more. I couldn’t walk in the morning when I got out of bed.
[e54qv1a] (score 1, diepte 0) My thing is rotation. It keeps the pressure points moving around your foot so one spot doesn't get too sore.
[e54rr18] (score 1, diepte 0) The past year has been the worst for my feet. I’ve bought several different pairs from sketchers, Hokas, Underarmor, Nike, Altra, and High-end Asics. I now rotate between 3 of them but the Asics are by far the most comfortable.
[e54s0nh] (score 1, diepte 0) Hiking shoes. Outdoor type stores will sell them. They are meant for walking all day on harsh terrain. You can get them with full, partial or no ankle support. Really helped my feet.
[e54siih] (score 1, diepte 0) Your feet will continue to hurt for a few days after changing shoes.  The minute my feet start to hurt the slightest it's time to get new shoes.  Your shoes will wear on the bottom in different places faster then in other places.  Which makes you feet have to change the normal way they walk.  The difference in the soles of the shoe might not seem like much but just enough to throw off your feet.  If I go to long it can be 4 or 5 days with new shoes before my feet stop hurting.
[e54tsw3] (score 1, diepte 0) [this LPT changed my life, and I go back to it every time someone asks about foot or back pain.](https://www.reddit.com/r/LifeProTips/comments/2z5l3j/lpt_servers_chefs_teachers_retail_people_etal_how)
[e54wml7] (score 1, diepte 0) Oh, check out those no-slip restaurant shoes they make back of the house wear in restaurants! I've heard great things from my friends in hospitality, planning to check them out my self come saturday
[e54y749] (score 1, diepte 0) I planters fasciitis that flares up once in a while, they are right now and I sleep with special braces. My wife calls them moon boots lol. Maybe those would help.
[e54yypn] (score 1, diepte 0) Try going to your local mall and try a pair of adidas ultraboost on. I suggested to a few of my DM’s and they now swear by it.
[e54zi5f] (score 1, diepte 0) Buy a new pair of shoes. That’s what i did
[e55069e] (score 1, diepte 0) Under armour is my go to. Only shoes I can wear at Wal-Mart.
[e5508zf] (score 1, diepte 0) Adidas cloudfoam
[e552mbq] (score 1, diepte 0) They are expensive as hell but abeo rocker shoes are the best in the world. I have plantar fasciitis and boy do these make the pain go away! 



Also, if you've never worked retail on concrete it will take some getting used to even if you don't have bad feet. If you're overweight losing some will help as well (I'm fat so please don't take that wrong)
[e554myj] (score 1, diepte 0) I prefer Skecher over Nike or Adidas
I walk about 30000 steps aday 
If you still want Skecher, i suggest you to buy their Go Walk Series especially the Go Walk Max 
Link: https://www.skechers.com/en-us/style/54601/skechers-gowalk-max/char
Their MSRP is high, you should check your local store. The last time it on sale is in Back2School in Academy for about 35$ 

Btw, if you have the budget, you should buy 2 pairs for you just for everyday rotation (if you work alot hours) - it will also prevent shoes odor and the shoes sole will support you better
[e55aeab] (score 1, diepte 0) [Find someone who is fork lift certified](https://youtu.be/9frsSJp2RAE)

[ They can also help with some of our customers](https://youtu.be/wUiSDjVAjMo)
[e55mgsd] (score 1, diepte 1) Asics have a lot toe room without a wider heel. Great shoes, but I worry about the padding? They have removable insoles, so I imagine you can find some that for in them well?
[e55eimg] (score 1, diepte 0) I wear saucony triathlon shoes with a dr sholes sport insole. Totally recommend.
[e55i1zr] (score 1, diepte 0) I had hideous blistering issues and my feet throbbed/felt like I walked on the sun for an hour or more after work... I went through 4 pairs of shoes, 3 insert combinations, compression socks, and even thick diabetic bamboo socks... I've finally found the answer for me!

Normal socks and a pair of $130 new balance 847v3s. People talk shit about the v3, but OMG man they've changed my life. Seriously.

EDIT: 6'1, 180#, wide toe splay, narrowish heel.. 25-30k steps a day.
[e56gfpb] (score 1, diepte 0) It really depends on your feet, to be honest. Your best bet is going to be going to a running shoes store (like Fleet Feet) where they have salespeople who are really good at fitting running shoes. I have high arches and narrow heels, so what works for me might feel awful on you if you have wide feet that are flatter through the arch, you know? 

But generally, when you go in, tell them you walk a lot. Apparently shoes that are made for walking are constructed a bit differently than shoes made for running. 

For whatever it’s worth, I’m a runner outside of work and love the Hoka Arahi for that. At work, the New Balance Fresh Foam feel great on my feet. But like I said, depending on your foot shape, height/weight, gait, etc, you may need a different shoe.
[e56ii74] (score 1, diepte 0) I have extremely flat feet. I wear New Balance cross trainers (the exact ones I have are discontinued) and then I put in a pair of those Dr. Scholls custom fit insoles that are in pharmacy. I used the foot measurement machine to find out which insoles are best for me. The insoles are about $50, so a bit spendy, but definitely worth it. I don't start feeling the pain until my 3rd or 4th day in a row.
[e56pjgf] (score 1, diepte 0) I have literally bought 6 pairs of these over the past 3 years. 

[https://www.kohls.com/product/prd-2454876/asics-gel-excite-4-womens-running-shoes.jsp?color=Indigo%20Orchid&prdPV=30](https://www.kohls.com/product/prd-2454876/asics-gel-excite-4-womens-running-shoes.jsp?color=Indigo%20Orchid&prdPV=30)
[e58m1rh] (score 1, diepte 0) Nike, Adidas, under armor, reebok, Asics, and new balance all make good shoes. I'd suggest going to a mall with lots of shoe stores while your feet are hurting and try on shoes with sore feet. Find something that feels good while your feet are sore and you should be a lot better. A different set of insoles might help as well. I don't actually work at Walmart, I'm on this sub mostly to lurk, but I did work in fast food and often worked 9+ hour shifts on my feet walking around a kitchen, and this is how I found comfortable shoes.
[e58maiz] (score 1, diepte 1 OP) Thank you lurker! ☺️

