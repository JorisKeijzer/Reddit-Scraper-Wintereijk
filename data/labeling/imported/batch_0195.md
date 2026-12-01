# Label-batch batch_0195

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
Schrijf het resultaat naar `batch_0195.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1dw596z, 1nlnyy8, p7rtr1, kdovzl).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1dw596z ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-07-05  SCORE: 218  REACTIES: 53
TITEL: I gots to keep my bank account happy. My feet can rest when I cash out my 401k. 
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lbscbou] (score 108, diepte 0) ![gif](giphy|eJkJbk0sghwembscPd|downsized)

Me rn because I took VTO
[lbsfue1] (score 44, diepte 0) What if you die before 60 👀 that’s always my fear
[lbshs85] (score 32, diepte 0) Like a REAL addict, I violently oscillate between both, in cycles.
[lbskm6k] (score 22, diepte 0) Need them 60 hour checks they hit different
[lbtwys8] (score 20, diepte 1) You can at least have some money to give to loved ones and for your funeral instead of begging for money via gofundme and carwashes like everyone else.
[lbt96tl] (score 16, diepte 0) everybody that doesn't set up their 401k and take the match is just leaving free money on the table
[lbt2q68] (score 11, diepte 1 OP) At least my estate gets it…..right?
[lbtmqe5] (score 11, diepte 1) Are there actually people who don't set up their 401k damn that's crazy 🤣
[lbt4m7a] (score 9, diepte 0) Move that 401k into a Roth IRA like a real champ
[lbt9nwk] (score 9, diepte 1 OP) Yep. Got 4% to get the maximum 2% from Jeff’s wallet.
[lbu34wh] (score 9, diepte 0) Nope. I good. I need my rest lol. But my hat goes off to everyone who grinds like that.
[lbtx46e] (score 8, diepte 1) tell me you don't know how witholdings work without telling me you don't know how withholdings work
[lbtl8ve] (score 6, diepte 1) What are the steps to make that happen?
[lbut0rf] (score 6, diepte 2) When you say maxed out, did you already have a Roth IRA and hit the 7k limit for the year? If you have reached the limit for the year, I would leave the rest on the 401k. It's not like you have to chose between one or the other. Better to have 2 growing investments

What isn't already vestedeams you don't fully own that money/contribution just yet, let's say you quit a job before that's vested you'll lose out on that.

Big key differences are Roth IRAs are capped low at 7k this year, last year was capped at 6.5k and your putting in money that's already taxed. So there's very little to no penalties for withdrawals

While 401ks are capped between 22k to 30 something thousand and are putting in pre-tax money. So your subject to mid to high penalties when wanting to withdraw before retirement.

401Ks are limited to what your employer provides in terms of where you can put your money into for growth while Roth IRAs are limited to what the brokerage you go through provides, so basically anything, stocks, bonds, ETFs, so you can invest into whatever you think will make that money grow more is up to you. Si, be smart do research take safe routes that have decent yearly returns. Or if you know what's gonna be a banger years from now go for it.

I'm 30, worked at USBank for 2 years fresh outta highschool and did construction for 8 and Amazon for 2 years.

While the idea of being capped at 7k seems off putting, who really is working amazon and investing 20 thousand dollars of that into a 401k that's like half of most people make at amazon if you're just starting.
[lbu5big] (score 6, diepte 3) The more you make the more they take.
[lbsklvu] (score 5, diepte 0) Hell yea brother. My 401k just hit 90k last week. Keep the grind up! We'll be the old dudes chillin at the beach soon enough.
[lbt2y4i] (score 4, diepte 1 OP) Nice. My 401K is at >!$45!<
[lbtryrc] (score 4, diepte 2) On Fidelity/NetBenefits there's a "explore rollovers" option towards the bottom and there's a Roth IRA option
[lbvby7v] (score 3, diepte 1) I’m about to start tomorrow 20.50 I hope I can get some OT
[lbuwy9y] (score 3, diepte 3) This is amazing, thank you so much!
[lbt7cn8] (score 3, diepte 0) Must resist the urge

https://preview.redd.it/y6pz3eawyrad1.jpeg?width=1080&format=pjpg&auto=webp&s=5d6713ff9ea7a187f5466371f3b2571d9e68af8e
[lbtah19] (score 3, diepte 1 OP) My FC handed out VTO like candy 3 hours into the shift today.
[lbubp88] (score 3, diepte 4) Machine is actually not wrong.  More would be withheld from the larger overtime check because the IRS is assuming you make that every check, but you'd get it back at taxtime (unless you did work overtime all year long, in that case,  Uncle Sam was right to assume you were making bank all year long).
[lbvzggf] (score 3, diepte 0) I started about 2 months ago and already have about a thousand bucks in mine. Save the max and eat ramen noodles
[lbw80qo] (score 3, diepte 0) man if i was single i swear i’d be doing 60 hours every week
[lbwpkhq] (score 2, diepte 1) Great point especially if you don’t have a family
[lbz9psr] (score 2, diepte 2) More than likely you will. But I think you got to work a week then you can.
[lbuq1l7] (score 2, diepte 1) Can this be done if Roth IRA is maxed out for the year? And what about if it isn’t vested, do I just get my own contributed amount?
[lbtdzih] (score 2, diepte 2) I won't be surprised if more VTO gets offered during the shift lol
[lbwbdcj] (score 2, diepte 1) I havent (23) on the fence abt it. Maybe when I'm financially stable would be a better time. I dont think putting away momey i need now is smart
[lbycifs] (score 2, diepte 2) Trust. You don’t need what you don’t see. Plan around the 80-100 less and throw it in. Or put it in. A Roth IRA if you don’t plan to use a 401k. At least then it’ll compound and earn your retirement money as it ages.
[lbyv3y1] (score 2, diepte 2) Set it up, and get the monies from Amazon.  Also, do direct stock purchase, and treat it like a hidden savings account for emergencies.  Even at the minimum, it will build up.
[lbz9zcx] (score 2, diepte 3) That’s wat I do few months I think I may have over $200 I forget about. I don’t even touch it I just let the money build. My take out for it is $10
[lc6uxkp] (score 2, diepte 1) Everyone should put towards their retirement, but I’d venture to guess less than 5% of FC employees make it to the 3 year vesting period to be able to keep the crappy 2% match.
[lbu3kzl] (score 2, diepte 4) You’re trying to argue with a ‘Machine’ apparently
[lbuihya] (score 2, diepte 0) Me right now haha
[lbz9jh5] (score 2, diepte 0) YOU HEAR MEEEEEE!!!!
[lbs71m6] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[lbthkav] (score 1, diepte 2) No, the new immigrants get it getting shelter stamps and all
[lc6uoix] (score 1, diepte 2) Yes, no estate tax under 13.6 million federally and the 12 states that have their own also have a high threshold, so yes your estate will get it!
[lbyk1ld] (score 1, diepte 1) The more OT you work the bigger your tax refund bro
[lbumwa2] (score 1, diepte 3) What's the point in this? People try to get the tax breaks now.
[lbuu7qh] (score 1, diepte 3) Nice. Thanks for that
[lbux86d] (score 1, diepte 4) Of course lol I had someone call me dumb and they quickly deleted their comment, probably after a few minutes of research they realized both options habe pros and cons.

It's all subjective and it's all on what you want to do with your money for your future. 

I mean I worked at a bank I have some general knowledge of smart/decent money making decisions that are sadly not really taught in school lol idk about today but when I was school money management was not taught at all.
[lbuxqfy] (score 1, diepte 4) You're very welcome 🙏 Don't forget to do a little reading on things. A little research goes a long way. 

And unlike 401Ks that have limited options but generally safer "bets/investments" Roth IRAs are a jungle of options and you CAN lose money if you invest in let's say some bad stocks for examples sake.

Take a few minutes outta of your days and read up on your options 😀
[lbu89mq] (score 1, diepte 3) Shit ain’t seen vto at dca1 in minute!
[lby4ks9] (score 1, diepte 4) You live in Baltimore?
[lby4q4q] (score 1, diepte 5) Yea
[lbz9s78] (score 1, diepte 2) Yeah I’m one I gotta do it still. I got the stocks goin though for sure.
[lbznebw] (score 1, diepte 3) How do o set that up
[lc2fxjz] (score 1, diepte 4) Go to the Benefits tab in the app.  There's a 401k tab and a Direct Stock Purchase Plan tab.  It will walk you through it.
[lbth329] (score 1, diepte 0) The more overtime you work, the bigger your tax return
[lbtysbr] (score 1, diepte 2) I meant a bigger tax refund
[lbtz6zn] (score 1, diepte 3) I know exactly what you meant. My point still stands. That's not how taxes work.
[lbud8t1] (score 1, diepte 5) Idk...I got promoted to L3 and I noticed my return wasn't as good. So I changed it up. I was claiming my daughter and filing married joint and barely got any back. The next year I claim filing joint but didn't claim my daughter (on paychecks) I got a bit more. But I did that halfway thru the year, this year is total filing joint and not claiming my kid so I'm hoping to get more. But I also might not 😂 I won't qualify for the savers credit because I'm in school now. But I also bought a house so maybe? 🙄 I hate taxes.
[ldj51bx] (score 1, diepte 7) Why would I not want to get a tax refund back?? I don't struggle throughout the year and it's nice getting a chunk of change back to use for a trip.
[lbzaeyr] (score 1, diepte 5) That’s true but if you save plenty it wouldn’t matter lowkey when taxes do come though. But proper definitely do spend since they get that extra money
[lbucd98] (score 1, diepte 5) $47,151 is the start of the 22% tax bracket for 2024.  Divided by 52 paychecks a year is $906.75. Most people who work only their 40 won't hit that.
[lbu3g0s] (score 1, diepte 0) Took so much VTO since I moved down to RT. God, I can't take these small paychecks anymore, so I'm feasting up on VET, just can't let myself get burned out like last time lol
[lbu80h0] (score 1, diepte 0) that white powder to the right might as well have been crack
[ldj3pv1] (score 0, diepte 6) You shouldn't seek to receive a tax refund. Adjust your withholding so you neither owe nor receive a refund. Crazy that there are adults among us that don't understand how taxes work.
[ldj591a] (score 0, diepte 8) I suggest you read a book. You're lending the gov an interest free loan at your own expense. Your checks could be a bit larger.
[lbu8dao] (score 0, diepte 4) Yup once you hit $1000 your in another tax bracket

=== THREAD 1nlnyy8 ===
SUBREDDIT: r/Teachers
DATUM: 2025-09-20  SCORE: 24  REACTIES: 53
TITEL: Feet hurt!
POST (source_id=post):
This might seem simple, but it's my first year. Every night my feet hurt so bad! I've got comfy shoes, a good desk chair, and a rug in front of my board. I'm in my late thirties. I don't know what else I can do for myself but my feet and ankles hurt so much! Give me any tips to help, please.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nf6xwft] (score 41, diepte 0) Sneakers. The puffy ones. New Balance, Hoka, Asics. Maybe black so they don't look so puffy. You don't have time to run around trying on shoes, so just buy online. Order two sizes. Keep the pair that fits, return the other.
[nf6vwth] (score 24, diepte 0) It really is all about having the right shoes. Shoes that are "comfy" might be good for walking but may not be good for standing.  You should also go to one of those places that does a computer measurement of your feet to check how high your arches are and possibly get supportive inserts.

I wear Docs for the most part with and insert because my arches are stupid high. But it was years of trial and error getting here.
[nf75l3f] (score 23, diepte 1) Shout out to specially HOKAs - no other brand supports like them. Also I note that I see a lot of healthcare workers wearing them.
[nf6y01r] (score 16, diepte 0) Custodian here for 27 years...I've owned so many various expensive shoes over the years and the only shoe i find that works on school floors are Under Armor shoes... particularly the sonic variant. Sonic 2 is my favorite, and they are not only super comfortable on your soles, they also breathe better with their woven material.
[nf6viqb] (score 12, diepte 0) Look into plantar fasciitis. A simple remedy is freezing a water bottle and then rolling your foot over it for a while. 

I'm a very hefty person, and I've been on my feet for most of my adult life, so orthopedic shoes are a must for me at this point. I like Orthofeet's shoes and insoles. However, I've learned that the shoes/insoles aren't going to be enough to cure plantar fasciitis once it gets bad/painful. Still, after an extended break, wearing my orthopedic shoes to work helps keep things from getting bad.

You could also look into compression socks. A lot of people swear they help with leg and foot pain. I haven't found a good pair that'll fit me comfortably (again: I'm a hefty lady), so I can't speak on that.
[nf7bj6a] (score 12, diepte 2) My doctor recommended Hokas. I can't go back to other shoes. I can do several days at Disneyland and have no aches or pains, whereas before,  doing 4 miles at school would have me feeling like I was 90 by days end.
[nf6zyf6] (score 6, diepte 0) I super gave up on nice looking shoes. I love these days in new balance and brooks shoes. I went to fleet feet, had my feet analyzed, and got the greatest pair of shoes that kept me from being destroyed by the hard floor in my school.
[nf74ynp] (score 5, diepte 1) If your insurance can swing it, a podiatrist is an amazing investment! Got my plantar fasciitis diagnosis, a “prescription” for comfy, slightly out of dress code work shoes, and a steroid shot which got rid of the pain immediately. Getting rid of the pain made it easier for me to follow through with PT exercises.
[nf942y1] (score 5, diepte 1) YES TO HOKA’S!!!!!! Before teaching I worked at a grocery store and was on my feet all day. Hoka shoes saved me. Same thing now that I’m a teacher.
[nf74yxp] (score 5, diepte 0) Some of it is your shoes.  Some of it si developing standing stamina.  Your legs just aren't used to doing it.  After a while the shoes don't matter as much as your body gets used to it.  But the first year or so is a bit rough on the body in many ways.
[nf8908j] (score 4, diepte 3) Yep. Dress shoes only but I got a Dr note for my black tennies
[nf6xic8] (score 4, diepte 0) Comfy shoes don't equal good shoes.  I like sketchers, but Clark's are also a good brand.  Ecco is a really good brand, but $$$.
[nf70chy] (score 4, diepte 0) Get Hoka Bondi
[nf7k2xn] (score 3, diepte 2) You have a shoe dress code?
[nf6yiov] (score 3, diepte 0) It's my first year as well. Feet were killing me every day in shoes I previously had no issues with. I think it's mostly the time on feet. I invested in a nice pair of Brooks and my feet are happy now. I also give myself more opportunities to sit throughout teaching, even if just for five minutes to relieve the pressure that's building in the feet/ankles. Hope you find some relief!
[nf80om6] (score 3, diepte 1) Golf ball feels good too for crunching!
[nf83sca] (score 3, diepte 0) My feet used to hurt until I got compression socks that have a hole for the feet.  I do not have any foot pain anymore.
[nf9djai] (score 2, diepte 4) A lot of our teachers wear flip flops to work. Not me, they have no support and I don’t think they’re appropriate anyway, but nobody seems to care.
[nf71ubc] (score 2, diepte 0) Hoka Bondi 9, or New Balance Fresh Foam 1080 v14. 


About $165


Both are excellent for walking and standing. You are easily walking 6 miles a day, maybe more. Stop, go, slow, fast, stand, and then repeat. Wear your phone and check the steps each day.
[nf8pwuj] (score 2, diepte 1) 100% agree Hoka Bondi 9 saved me!
[nf72md0] (score 2, diepte 0) I have feet issues and am only 23 lol. Hoka’s are all I wear without extreme pain after school
[nf72q2y] (score 2, diepte 0) Hey Dudes are the only shoes I can wear that don't make my feet hurt at the end of the day!

  
But the first week back is always rough. I wear sandals or am barefoot most of the summer.
[nf73hz9] (score 2, diepte 0) I have got problems (fallen arches and neuropathy). I live in Skechers ArchFit and Abeo shoes. In my 20s, you wouldn't have caught me dead in sneakers. Now, I'd rather walk. 
I also sit a lot when teaching because of the neuropathy. Find ways to give your feet a break and try not to stay in one spot for too long.
[nf73ikv] (score 2, diepte 0) Weirdly Tom's were some of the only shoes that didn't hurt. I think it's because the insole is made to really take on the shape of your foot.
[nf7796l] (score 2, diepte 0) Go to the doctors. I have fallen arches. Insoles help.
[nf78yii] (score 2, diepte 0) Likely. Plantar fasciitis. Try rolling a tennis ball or frozen water bottle under your feet at the end of the day with some pressure. Then, get some shoes specifically designed to be orthopedic/for foot pain. My favorites are a lesser known brand called Kuru. My foot pain is GONE but I can only go a few days at most not wearing them before it returns.
[nf8wr5y] (score 2, diepte 1) I got the triple shot and it eliminated my pf pain. Wife got it and it didn’t work.    Also I wear Oboz which are like crocs I love them
[nf79ecs] (score 2, diepte 0) I would check shoe size. Maybe you are wearing the wrong size? I like
oofos and work a lot on foot health; I wear yoga toes and roll out my feet.
[nf7b4ym] (score 2, diepte 0) Weekly Chinese-style foot massage. Find an immigrant from the old country. Hurts so good.
[nf7bc9x] (score 2, diepte 0) Switch your shoes everyday. Own at least two pairs so you can rotate. Also, I used to often switch into my Birks after lunch. Fatigue sets in around 4 hours in a pair of shoes. Keep another pair on hand (in a locking drawer) to give you relief during the school day.
[nf7ihry] (score 2, diepte 0) Ecco all the way. The one thing i will spend money on is good shoes. If pain persists see your doctor
[nf7jpf3] (score 2, diepte 0) Wear compression socks
[nf7kfc3] (score 2, diepte 0) Compression socks/hose make a huge difference. They actually make cute socks these days and they allowed me to wear cuter shoes some days of the week.
[nf7r9pd] (score 2, diepte 0) My first 2 years I dressed up. Shirt and tie. Dress shoes…etc.

I was always uncomfortable and never relaxed.  Then it dawned on me…why am I dressing up for elementary?  Started to wear only sneakers and polos or school t-shirts (with khakis or jeans) and never looked back.  

As I got close to/into my 40’s, I saw a podiatrist and added good insoles to my list. 

Just be comfortable yet appropriately dressed. 

Also, were you pretty sedimentary in your life before switching to teaching? It sounds like it could just be your body getting used to its new daily regimen
[nf804we] (score 2, diepte 0) You’re going to get a variety of different recs here because people have a variety of different feet with different issues.

The question is what kind of foot pain? Heel? Arch? Ball of foot? General joint aches? Start to try and evaluate what’s up and what you might need, because while person A might have arch issues and recommend getting an insert, person B could have plantar fasciitis and recommend increased heel cushion.

Personally I have issues with the way the ball of my foot on one side rolls in the joint, so I need THICK ASS CLONKERS. Platform soles that won’t bend much so that the ball of my foot is being held in place better throughout the day. I have platform Chucks, platform Docs, wooden soled clogs even, to great success. Birkenstocks do well too because the build of the sole holds my foot in correct alignment well. 

But obviously for someone with plantar fasciitis wooden soles sounds like hell lol so again, gotta evaluate what your individual footsies need!!
[nf81x3a] (score 2, diepte 0) I will also add that compression socks + Hokas are game changers for energy and stamina
[nf82nbi] (score 2, diepte 0) I was having terrible pain in the ball of one foot.  I switched to barefoot shoes last year and the pain is gone, unless I wear different shoes.
[nf8dabw] (score 2, diepte 0) Standing on concrete floors all day is tough. Some things I’ve found that help: as others have said, shoes don’t need to just be comfy, they need good cushion and support;  compression socks; epsom salt soaks; switching shoes - I try not to wear the same pair 2 days in a row and I keep a pair of crocs in my closet that I will switch to during the day if my feet really need a break;  literally putting my feet up for awhile when I get home. Not just sitting down, but laying down and elevating my feet on some pillows for 30 minutes or so.
[nf8tpja] (score 2, diepte 0) I agree with responses endorsing the Hoka Bondi. However, I caution you to try several types of shoes before investing. If you can see a physical therapist or podiatrist, adding custom orthotics to a good pair of shoes can be life changing. 
If you keep receipts and only wear shoes in your home, you should be able to get a sense of which brand/style works best for you. Best of luck!
[nf9b36e] (score 2, diepte 0) I have plantar fasciitis and I use special insoles that I put inside of onclouds.
[nf9im6n] (score 2, diepte 0) My doctor recommended Birkenstocks. They saved my life. As long as I wore them I was fine all day. I had plantar fasciitis.
[nf9z6ei] (score 2, diepte 0) Adidas ultraboosts. It's like walking on fat babies.
[nfb3tux] (score 2, diepte 0) Running shoes.  Comfy and even memory foam in Skechers doesn’t cut it.

I did the shoe quiz on Brooks website and realized I needed some additional support.  Feet feel much better now.
[nfbehzy] (score 2, diepte 0) One suggestion is to have strategic seating arrangements. If you can have a high stool seat where you can pause and rest while doing direct teach, or have a rolling chair you can move around the room. I am in the same boat with the pain, so I have to manage it by getting micro rests in during class. Try to intentionally plan a couple minutes here and there where you sit down. That way you don't forget to give your tootsies some time to rest
[nfdkczs] (score 2, diepte 0) Kuru shoes online helped the most. Hokas were too soft.
[nf95one] (score 1, diepte 3) They have to “have a back strap” for safety reasons.
[nfacnbc] (score 1, diepte 1) I like my ASICS better than my Hokas. The ASICS last longer for me. But yes - sneakers are the way to go.
[nf706wu] (score 1, diepte 0) Taos shoes are the only ones that save my feet.
[nf70l3e] (score 1, diepte 0) Nurse shoes
[nf75zlh] (score 1, diepte 0) Dr. Scholl insoles did the trick for me. Still wore the same shoes. Didn’t have to buy ugly ass Sketchers 😂
[nf91ma3] (score 1, diepte 0) I wear Brooks sneakers with the stability bar. My orthopedic doc recommended them to me years ago. I worked in public education for 16yrs and have had back problems since my 20’s(had back surgery) I’m now 63.
[nf9dd4y] (score 1, diepte 0) I have always worn sneakers in my lab classroom. You also have the rubber soles to give you traction. 
It’s one thing if you sit behind a desk all day. But if you’ve got to be on your feet, you need comfortable shoes. Also make sure that you have good socks that breathe. I prefer a sock with some cushioning on the bottom. 

I’ve noticed a lot of my teacher friends as they aged have wound up with arthritis in their legs and getting knee replacement surgeries. Desperate truth because two of my friends have had hip replacements. Their doctors tell them that a lot of that stems from walking on concrete floors for many years.
[nfau9tc] (score 1, diepte 0) Yep! I walked through a pair of sketchers in a year! The most comfortable shoes I have ever owned... and they don't make them any more! - Typical!! I find the heel supported / arch fit ones are the ebst for me. But given I walk 10,000 steps in a day at work, I am not surprised my feet hurt at the end of it! 

Sketchers all the way for me!
[nf7kxyp] (score 0, diepte 0) Search for barefoot culture. You have to train you feet

=== THREAD p7rtr1 ===
SUBREDDIT: r/USPS
DATUM: 2021-08-20  SCORE: 20  REACTIES: 53
TITEL: Blisters and hurt feet. Advice please
POST (source_id=post):
I’m a new CCA and I’ve been walking 10-15 miles a day. And unfortunately my feet are so blistered up and hurt a ton. Tomorrow I’m supposed to carry a full route in 8 hours and I’m so doubtful because it hurts to take a step. Do any of you guys have any tricks or tips you used to help your feet?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h9lwtts] (score 57, diepte 0) It takes what it takes. Don’t let anyone tell you how long something will take. 

The same route can take one carrier 8 hours and another person 10 hours.
[h9lvp28] (score 36, diepte 0) Good walking socks will change your life. I use “darn tough” brand hiking socks a lot. They are kind of expensive, but they are USA made, and have a lifetime warranty. I have worn through one pair, but that took a couple years. 

Also, after walking for a few months, your feet will be bullet proof, and you’ll feel like you can walk forever.
[h9lycbq] (score 15, diepte 1) This guy knows ☝🏼☝🏼
[h9lui82] (score 13, diepte 0) Get bandages, tape em up, wear double socks.

Tape, bandage, so they can heal. 

Also you may need to look into new shoes if you're getting blisters

Some people swear by insoles too.
[h9lwic9] (score 13, diepte 0) Hikers and runners always recommend moleskin for after you get blisters. Quality socks for before. And shoes that are comfy is more important than postal compliant for now.
[h9lx3e9] (score 12, diepte 1) I agree on the darn tough socks. They're all I wear anymore.
[h9m01r0] (score 10, diepte 1) Darn Tough Socks are amazing. I did a lot of reading posts about footwear before trying them. I can feel the difference between them and my older pairs. I also bought some insoles that seem to be doing the trick just fine. I'm averaging nearly 30,000 steps from the time I leave my house to when I get home. My feet aren't hurting much.
[h9m1qup] (score 7, diepte 1) Moleskin saved my life in the Army and I still use it occasionally now for my postal route.
[h9lv33w] (score 6, diepte 1) Don’t forget the advil.
[h9mgw4u] (score 6, diepte 2) I hope they help. I was recommended them by a senior CCA when my feet were killing me. Pass the knowledge along to the folks that come after you.
[h9mfffr] (score 6, diepte 2) Learn what you're good at and what you're not, after your 60 start putting hold downs on good routes.
[h9m0g4h] (score 6, diepte 0) Finding the right shoes made all the difference for me.
[h9nugjo] (score 5, diepte 2) Are they good in the heat?
[h9ny5ti] (score 5, diepte 3) Yeah, I wear lightweight wool hiking socks in the summer. Your feet don’t get as sweaty and they don’t feel any hotter than cotton or synthetic.
[h9lzndr] (score 5, diepte 1 OP) That’s my biggest fear. My first day they gave me 3.5 hours of work but it’s heavy walking and I had a third bundle so it took like 5.5. Then again the same bundle and amount of work and improved but my feet are getting worse. So now they’re gonna give me the full 6 hours and said it should take 8. And I told my supervisor that I’ll be optimistic and try my best but I’m hurting big time.
[h9mag2b] (score 5, diepte 1) I would go somewhere to have your foot measured.  I know you are thinking I know what size shoe I wear.  I wore a size 12 for about 10 years before I started at the post offic.  After a couple of weeks of walking 15 miles a day and busting through a couple of pairs of sneakers.  I went to a New Balance factory store and they measured my foot and recommended that I wear a 13 and also wear a wide shoe.  I have had no problems with my feet since.
[h9na3b2] (score 5, diepte 0) Blister bandaids. They can be hard to find so when you see them, stock up on them. My feet always get blistered the worst when I'm breaking in a new pair of shoes
[h9lzu4c] (score 4, diepte 1 OP) I’m buying some tomorrow. I’ve tried all the socks I have and they’re not doing the trick. Thank you!
[h9owftl] (score 4, diepte 2) Mole skin works wonders. Just make sure you cut out the center where the blister is. The idea is to just take the pressure off the blister. I know this seems like common sense but just including it in case. It won't work forever but with good shoes and socks your feet will adjust. I used mole skin on some backpacking trips saved me some serious pain.
[h9n0p6y] (score 4, diepte 0) When I was backpacking we came across a product called Second Skin (I think that was the name). It was like a 1/16” layer of gel. We put it over blisters (cut to size), and duct taped it down. Instant relief. You might Google it, or go to a pharmacy. I believe it was designed for burn victims. I’ve also seen YouTube vids of cca’s that said they just taped, but I don’t think that would be as pain free. This was like a miracle. Best of luck!
[h9n5pml] (score 4, diepte 0) If you’re within your 90 then you’ve gotta do what you gotta do to get hired. If your past it you can relax. There’s nothing wrong with taking your time. Rushing is what’s gonna get you into trouble by making mistakes and possibly getting injured. Don’t let them intimidate you
[h9nl3ou] (score 3, diepte 1) I love them, especially the extra cushion variety.
[h9m2yd5] (score 3, diepte 0) obviously everyone is agreeing on the different type of good shoes to buy. running shoes are perfect. insoles are a god given (although i just use the insoles for the balls of the feet near the toes) and hey get good hiking boots/shoes that are waterproof for when its wet out! and hit up the local nail spa and get pedicures!
[h9m32ii] (score 3, diepte 0) Moleskin and the best shoes you can get
[h9m6j9j] (score 3, diepte 0) Don’t go cheap on shoes. Go for hiking or running shoes. I wear adidas ultra boost since I started working for PO.
[h9mv1ut] (score 3, diepte 1) Definitely recommend hiking boots. I bought a pair of leather waterproof timberlands after about ten months as a CCA. I had already worn through two pairs of running shoes. And they are proper footwear so they definitely saved my ass because I started wearing them about two weeks before I fell on the job and injured my rotator cuff. If it wasn’t for those, I would not be getting workers comp and would probably be in a world of hurt right now.
[h9mclbl] (score 3, diepte 0) I was getting blisters quite a bit until I started wearing double socks.  Haven't had any since.
[h9mjoxb] (score 3, diepte 0) Every carrier at your station has a different set of standards specific to them. How fast you move that little scanner across your route will determine what is expected of you. Management gets to personally pocket a percentage of all overtime they cheat you out of. Take your time, move slow, and try not to stay idle anywhere for more than ten minutes. If you are past your first 90 days and If push comes to shove, ask for a CA1 form and to see company doctor for fragment of your feet.
[h9naeuw] (score 3, diepte 0) I slather my feet in aquaphor and put multiple bandaids over any spots that rub a lot, like my heel. And I mean the nice bandaid brand fabric boys that will stay all day. None of those shitty off brands. Bandaid also makes these nice squishy heel stickers that work really well, but they’re kind of expensive if you use them every day.

Edit: also what other people were saying about good socks. I wear the Kirkland brand merino wool trail socks and I love them!!
[h9nbvkd] (score 3, diepte 0) Honestly it doesn't matter how long it takes as long as you keep moving. Take your 30 min and 10 min breaks. However much they push and urge you to move faster, it doesn't matter, you can only walk so fast. This is coming from a brand new CCA. As long as you're improving, thats all that matters. Make sure you have really good hiking/walking shoes  compression socks, etc.
[h9ptf2a] (score 3, diepte 0) Hoka one one
Saved my carrier career 
Tighten the laces so there is no slippage
That causes blisters and 100 percent cotton socks
Gold toe are great
[h9nauq0] (score 2, diepte 2) This is great advice. My shoe size went up by 1/2 too after starting this job.
[h9mddu6] (score 2, diepte 0) Invest in very good steel toes working shoes if you don’t have any. I get mine from walmart for like 30 bucks. 
High quality shoe souls also help your back and legs but it wont help the blistering. 
Soft comfortable socks. 

You can also find blister foam to put in your shoe at like Walgreens.
[h9ml0g5] (score 2, diepte 0) If you're getting blisters you need better/different shoes.
[h9n5kr8] (score 2, diepte 0) I remember my first couple weeks they put me on a 14 mile all walking route, this is with consolidated casing so routes were extra long. I was so gosh darn sore every morning, hobbled out of bed but gradually got my movement back. Blisters on my feet, sores on my inner thighs. Ugh. Your body adapts and you get used to it.

&#x200B;

Now, two years later and I'm in my last week before quitting. So take it with a grain of salt when I say it gets better. It doesn't. More tolerable, perhaps. But not better. Find something better if you're able to!
[h9nyi59] (score 2, diepte 0) Ditto on the wool socks. Also helps to rotate shoes. Put bandages over any blisters before the start of the workday. If supervisor complains you can just say your blisters are slowing you down. Their reaction is none of your concern. Just do your best.
[h9p2dwv] (score 2, diepte 0) I wear hiking boots. They are steel toe and help a lot. But wear steel toe socks with em


https://www.amazon.com/dp/B000XRB5HM?ref=ppx_pop_mob_ap_share
[h9pit3j] (score 2, diepte 0) Wright socks for blisters, good walking shoes and good insoles. Been walking for 27 years and I cannot stress the importance of good shoes, socks, and insoles. New balance are good all around.
[h9q12uk] (score 2, diepte 1 OP) I got all three of those today!
[h9qcq32] (score 2, diepte 0) Compression socks or wool socks if you can’t get them
[h9qh0ou] (score 2, diepte 0) Good to see your getting Darn Tough socks.  Make sure to turn them inside out when you wash them.
[h9qk3pd] (score 2, diepte 0) I'm sorry. I know how hard it can be. I was there last year and I couldn't work for like 3 days after my feet blistered so bad that i couldn't even stand. Don't let anyone tell you how long it should take to complete your route. Take your time and go slow. It gets better after you go through the initial pain..... it does suck but you can push through and you will. I wish you al the best and stay stromg
[h9vijfl] (score 2, diepte 0) Powerstep Pinnacle inserts are a game changer too. Get that good arch support!
[h9pr5vr] (score 1, diepte 1) For real.
[h9qa31s] (score 1, diepte 1) What would be good shoes for a clerk ?
[h9nek1v] (score 1, diepte 1 OP) Buying this asap. Thanks!
[h9pexok] (score 1, diepte 0) Good socks & comfy shoes would be my best recommendation.  I had a pair of Nike Monarchs and now I wear reebok classic leather.
[h9pez41] (score 1, diepte 0) Insoles, moleskin, ice, baths
[h9qm5e5] (score 1, diepte 1 OP) I’m so getting this
[h9qjeh9] (score 1, diepte 0) Better shoes and Epsom salt! You need to take a couple of days
[h9qko2p] (score 1, diepte 1 OP) Thank you for the kind words. It’s really hard mentally because I’m so miserable all day then to know I’m going to have to do it right over again and make it worse. I’m still in my 90 days so I’m just feeling overwhelmed to keep up. I know if my feet didn’t feel like they were bleeding then it wouldn’t be an issue
[h9qmhai] (score 1, diepte 0) I just made to the regular few months ago.  I have to use insoles to prevent those. Make sure to get new shoes once they are worn out.
[h9wko48] (score 1, diepte 1 OP) Getting these today

=== THREAD kdovzl ===
SUBREDDIT: r/army
DATUM: 2020-12-15  SCORE: 26  REACTIES: 53
TITEL: Will My Feet Ever Be Normal Again?
POST (source_id=post):
My feet turned gray after the anvil during BCT. I'm brown to start with, so this is a pretty stark change. 

I graduated 11/25, so this wasn't *that* long ago. The feeling has mostly returned, but the color is alarmingly corpse-like. 

Will my feet ever be normal again?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gfxn57q] (score 107, diepte 0) Have you...talked to a medical professional about this?
[gfxo18k] (score 45, diepte 2) To be fair, it probably is normal. Luckily for you, the TRICARE nurse hotline or whatever it's actually called can answer your medical questions and tell you if it's a concern or not. Or if it's big super concern, do not pass go, straight to the hospital concern.

It's your body, something's bothering you enough that it's concerning you, and honestly that's enough for a quick phone call. 1-800-874-2273.
[gfxn5c6] (score 30, diepte 0) Pedicures are one of the best kept secrets of the army. Keep your feet shiny and new
[gfxuica] (score 20, diepte 5) You have headache? Go to ER. Sore throat? ER. Hang nail? ER. Twist your ankle during PT? Believe it or not, ER.
[gfy3tza] (score 20, diepte 0) >  My feet turned gray after the anvil during BCT. I'm brown to start with, so this is a pretty stark change.

Go to sick call immediately.
[gfxnq10] (score 15, diepte 1 OP) I'm trying to feel out of I should be concerned or if this is a pretty normal thing for someone in this phase of training where we are on our feet a lot.
[gfy3di4] (score 14, diepte 0) You should probably talk to a doctor and not a bunch of random not-doctors on the internet
[gfxox2c] (score 13, diepte 4) In my experience the nurse advice line always says go to the Er. 🤷🏻‍♀️
[gfyle3d] (score 13, diepte 0) Changing colors is bad. Changing colors and losing feeling is really bad. Changing colors, losing feeling and not going back to normal is *REALLY* bad. Go to docta
[gfxo8ii] (score 10, diepte 3 OP) Thank you for the info and number ! Much appreciated. I will call that number right now!
[gfxozsw] (score 8, diepte 1) So much this! People talk shit, but pedicures are a life saver with all the abuse your feet get.
[gfxnguy] (score 7, diepte 1 OP) I have an appointment over block leave! Not shockingly, there wasn't time after graduation and before getting on the bus. 

 I'll be bringing back a pumice stone with me to keep my feet less hoof-like.
[gfxzxtj] (score 7, diepte 0) I went to a different basic than you, due to the surge and George W as president.  Not to discount your basic, or to say mine was harder, it’s was just different, TRADOC changes the curriculum all the time. 

But it took about 2 months for me to feel my toes after graduating basic. 

Also look up trench foot/immersion foot. Make sure your changing your socks daily and using a good anti fungal foot powder.
[gfxyg18] (score 6, diepte 6) Thata because the clinics close on the weekends and you have to seek care on military places first
[gfygkw5] (score 6, diepte 2) Just be warned that if they remove your calluses there may be more pain while rucking, etc. I made that mistake and regret it.
[gfz7k56] (score 6, diepte 4) You would be surprised how those little asian ladies will go at it.
[gfzgca0] (score 5, diepte 2) Do you want to know what’s a cool way to “feel out if you should be concerned”? 

GO TO THE FUCKING DOCTOR, PRIVATE. IT IS FREE.
[gfxzgod] (score 5, diepte 1) > Pedicures are one of the best kept ~~secrets of the army.~~ in life.
[gfzxkua] (score 5, diepte 0) If your dick turned gray and lost feeling, would you wait to see the doc? So then why would you wait with the goddamn limbs that move you from point A to point B every day of your life???
[gfzgl9o] (score 4, diepte 3 OP) You're making a lot of good points here.
[gfz9fe1] (score 4, diepte 2) I just worry that they’ll try to fuck with my calluses. I worked hard for them hoes, they make rucking bearable
[gfy396i] (score 4, diepte 1) Just once a day?  Amateur!
[gfz4ima] (score 3, diepte 5 OP) Said I should go to sick call. That it is either no big deal and just dead skin from all we do during BCT. Or I have a circulation problem.
[gfzbmhe] (score 3, diepte 6) I'd put money on your boots/PT Shoes being too tight and you have a circulation issue because of it. If you can't wiggle/spread your toes, your shoes are too tight.


You spend alot of time on your feet in IET, which can cause them to swell. You may not feel the shoes getting tight, but if they are, you can start have circulation issues, which causes them to swell more, and eventually can start to lose their color.
[gfztklg] (score 3, diepte 8) I recommend doing the sick call routine, jumping through those hoops, and getting a referral to a specialist if it's still an issue -- In this case, vascular and/or podiatry. Vascular physicians are not common and with that, will be more difficult to get a quick appointment with as opposed to podiatry. However, one should always at least start with your primary provider in case it is a simple fix that renders a specialist unnecessary.

I can say that prolonged discoloration of the feet is certainly not normal and you should certainly get a doctor on board. There are a number of causes, the most frequent problems are, as others have said, related to your blood vessels/circulation, however it can be an endocrine problem, a kidney problem, etc etc etc, so get a doc on board and get some testing done!

Medical advice, anything that says "you should do \_\_\_\_," on the internet ~~won't~~ shouldn't happen from any licensed medical professional for ethical and legal reasons, so please keep that in mind. You'll always hear from us that you should see a physician, which is what I am telling you here.

Good luck!
[gfz56oy] (score 3, diepte 2) Bro. Grey feet might be a circulation issue.
[gfzi63z] (score 2, diepte 6) And right after the ER, jail
[gfzk2ph] (score 2, diepte 7 OP) I had significant foot bruising during BCT from the issued boots. After trying a lot of different stuff, I  ended up with a profile for personal boots and personal PT shoes while I was still at basic. (lemme tell you how great that was for the forge!) I got garmont boots and Brooks running shoes. They made a world of difference once I got out of the Army issued stuff!  The PT shoes weren't great, but they gave me men's wide width instead of women's. So they were quite roomy. It was the boots that destroyed me.
[gfz5xad] (score 2, diepte 3 OP) They won't be able to get all of them without a belt sander!
[gfyudqp] (score 2, diepte 2) Just don't go overboard and make a raw spot to get a worse blister than if it was a callus pressing into you. I would use a stone or get a pedicure right after a ruck or going in a field exercise.  Then you have just the right amount of dead skin to protect you for next time. But I would highly recommend going to get it checked out while its an annoyance before it becomes a problem.  The army is weird when it come to preventative medicine. Despite others feeling some way about you seeking the medical care you are entitled to, you are well, entitled to it, especially if it stems from activities the army wants you to do and continue doing.
[gfzgvxz] (score 2, diepte 3) And then there's my pre-army callouses that just became hotspots for water blisters to form beneath  during BCT... and ever since I've not had nearly as calloused of feet as I used to have. Fuck boots and how much your feet sweat in them.
[gfzmzd2] (score 2, diepte 4) That's why I only wear jungles. The vents at the bottom keep the sweat from pooling
[gg0twia] (score 2, diepte 5) They make coyote jungles?
[gg1hvf3] (score 2, diepte 6) Nike SFB Jungles were my go to for a little while. They're a little lacking in the padding, but they breathe well and dry quickly
[gfznqiu] (score 2, diepte 2) Well, that your toenails haven't come off yet is a good sign. Give them time or go to sick call to get checked out.
[gg031ij] (score 2, diepte 0) Go to sick call.
[gg060r7] (score 2, diepte 0) This is why you have free healthcare. Go to the doctor yesterday
[gg0tz9r] (score 2, diepte 0) I think you were developing trench foot
[gfylvm5] (score 1, diepte 7) That’s a separate issue.
[gfyycqa] (score 1, diepte 4) Out of curiosity, what did they say??
[gfz5mku] (score 1, diepte 6) Good call. If it's just dead/dry skin, consider getting some fancy inexpensive foot masks from Walmart/Target/Wherever, and a pumice stone.
[gfzlg38] (score 1, diepte 3) To be faaaaair....
[gg2lokv] (score 1, diepte 6) OTB JungleLite Boots. Best field boots I’ve ever worn.
[gg2lt5q] (score 1, diepte 3) I have zero calluses and no issues rucking. It is all about finding boots that fit you right.
[gfxn8qt] (score 1, diepte 0) Yes.  Suggest you go to sick call if you're this worried.
[gfxssd9] (score 1, diepte 0) Like they were before? Probably not.

Better? Probably yes.

But you should have it get looked at by a medical professional. That's one of the benefits of being a Soldier. Free healthcare.
[gfzmthq] (score 1, diepte 1 OP) Pretty sure I had some mild trench foot while at basic. My feet didn't seem wet, but all the signs were there. 

Now that I'm on hold, we change PTs/OCPs so many times  a day that my socks are aired out/changed 3+ . My feet stay quite dry. I will add some foot powder to the mix to keep them this way. I don't need to repeat the trench foot experience.
[gfz5ysa] (score 1, diepte 1 OP) Sick call tomorrow it is!
[gfzjhrz] (score 1, diepte 0) How's the capillary refill on your toes? Pinch your toes so that your nail-bed turns light, then see how many seconds it takes to turn pink again. Do you feel all of your toes?
[gfzkehe] (score 1, diepte 1 OP) They don't really turn color when pinched since my whole foot is kind of gray. 

My big toes and edges of my heels are a little numb still. The rest of my toes and both feet have feeling.
[gg0jxho] (score 1, diepte 1 OP) So many good points here. Not really sure why I've waited this long. I thought my problem was my issued boots and I was waiting for it to clear up after I got new boots. It just hasn't really. 

 I'm headed to sick call after breakfast chow!
[gg608vm] (score 1, diepte 0) On a related note about toes. I remember after Basic I couldn’t feel the side of my big toes on either foot. Due to my gait and walking everywhere in those basic training boots I guess. That lasted maybe a year. Same thing happened to my dad haha genetics who knows
[glcyp0x] (score 1, diepte 1) Neuropathy

