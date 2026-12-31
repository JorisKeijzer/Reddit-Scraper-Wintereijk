# Label-batch batch_0397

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
Schrijf het resultaat naar `batch_0397.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1s3wi66, 10iu9ls, 1bbc2vy, 1kgio0x, 158k2gz, vc5qqi, 1pcjsn0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1s3wi66 ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-03-26  SCORE: 19  REACTIES: 31
TITEL: Do you guys rip out the original shoe insoles and put Dr Scholl's in?
POST (source_id=post):
what would you suggest for feet care?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ock0c5j] (score 14, diepte 2) LMAOOOOO what was the point of this photo😭😭
[ocio18g] (score 10, diepte 0) I did. I got Dr Scholls “Work” insoles but my feet still hurt sometimes so idk if I would recommend them, but I do think they are better than the insoles that the shoes came with and maybe also the Protalus ones
[ocioa9g] (score 7, diepte 1 OP) https://preview.redd.it/zts5vca57brg1.jpeg?width=679&format=pjpg&auto=webp&s=846492736ea18bd89861964911f2837b19ab350a
[ock18oz] (score 7, diepte 3 OP) That's our feet after working at Amazon
[ockk2by] (score 7, diepte 0) I ripped the impact insoles out of my normal Vans shoes and put them in my work shoes. I have some Dr Scholls from Walmart that I used to use too. Both work pretty good 👍
[ockpkd1] (score 6, diepte 0) Yes, except I use these. They 're like ergo mats for your shoes. Pricy but worth it.

https://preview.redd.it/yy3vj0x32erg1.jpeg?width=2252&format=pjpg&auto=webp&s=6508344f4b86f2f107d2d16e0fe38b82aaeaaab9
[ocj2h7s] (score 5, diepte 0) If you struggle to find good insoles & need the support you should try Tread Labs. They're pricy but they last forever and ever because they're hard plastic -- I've had my pair for at least 5 years through mostly 50 hour weeks! I think you can get free replacements on the foam topper but I haven't even needed that. Best investment I ever made.
[ocioq78] (score 4, diepte 0) I buy shoes on my own dime that I can try on and make sure I get the most comfortable fit. I don't deal with the Zappos trash.
[oclv5er] (score 3, diepte 1) Yes the protalus ones are good for several months. Hardly feel a thing. I use the discount to get them since they're like $60 lol
[ocl4y06] (score 3, diepte 0) Depends on the shoes. Does no one else use the free insoles we get every year? Last year I got 2 pairs of shoes and put them in one.
[ocjm4ev] (score 2, diepte 0) 4D technology cloud insoles. A life saver.
[ocjpoh7] (score 2, diepte 0) Dr Scholls custom fit orthotics designed to slide right on top.
[ocjwel7] (score 2, diepte 0) Yes! And my feet thank me for it.
[ocjz238] (score 2, diepte 0) Yes, that's how you're supposed to use insoles ...
[ock5jxz] (score 2, diepte 0) Yes
[ocl31lt] (score 2, diepte 0) Yes.
[ocmiptn] (score 2, diepte 1) Yeah i got put them in my boots and I actually love them
[ocinvdf] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[ockjorw] (score 1, diepte 2) Nice
[ock78fn] (score 1, diepte 1) Same
[ocjwje3] (score 1, diepte 0) Dr. Scholl's "Heavy Duty" work the best for me. The insoles that Amazon offers are great too but it depends on the shoes you wear.
[ock5xol] (score 1, diepte 0) I order some for standing on concrete all day and my feet love them.. order new ones every 4 months.
[ock9agl] (score 1, diepte 0) At least superfeet insoles. I feel like Dr scholls is just a name at this point.
[oclz8vt] (score 1, diepte 0) I typically start out with the original insoles and swap them out with the free Protus ones after a couple of months.
[ocm4rcw] (score 1, diepte 0) If you buy the Timberland Pro sneakers on Zappos or the CAT brand you won’t need to break them in or get insoles.  When you use your voucher, insoles come free, just make sure you add them before checking out. KEEN is also a great brand. I’ve had a pair of hiking boots that have traveled with all over the world, going in 16 years.
[ocmhjmj] (score 1, diepte 0) I got random cheap memory foam ones from Amazon and they feel better than any Dr scholls or other “advance” insoles. I had them for almost 2yrs now and haven’t needed to replace them.
[ocmw0k5] (score 1, diepte 0) This is the way.
[ocmyrcv] (score 1, diepte 0) Yes
[ocnidw4] (score 1, diepte 0) When I was on the floor I always got the brand hoss there soles are always comfortable and I never felt any pain when wearing them
[ocqaaz0] (score 1, diepte 0) Don’t use Dr. Schools. Use the ones they offer for free or something better like Power Step.
[ocuhctz] (score 1, diepte 0) Friendly reminder that Amazon also gives you a Zappos voucher for the protaulus (I think that's how it's spelt) insoles once a year. They are pretty good and like someone mentioned they usually cost like $60
[od5a5y5] (score 1, diepte 0) I've tried a few Brooks shoes with different insoles and found FP Australia insoles really help with support and comfort,  They work in models like the Ghost or Adrenaline and make long shifts of your feet much easier.
[ockkgek] (score 0, diepte 0) Get the ones that have a kiosk at cvs like 55$ but so worth it

=== THREAD 10iu9ls ===
SUBREDDIT: r/FASCAmazon
DATUM: 2023-01-22  SCORE: 10  REACTIES: 31
TITEL: My feet hurt so godamn bad
POST (source_id=post):
Not having the proper shoes for this job my feet feels like I'm walking on concrete while being stung at the bottom of my feet and like maybe every 10 steps I get a shock wave of the most unbearable pain imaginable in my feet I have to get new shos any recommendations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j5hco1u] (score 5, diepte 0) You gotta break your feet in lol it gets better.
[j5hoh05] (score 5, diepte 0) Reebok flexweave
[j5iv7ea] (score 5, diepte 0) It feels like it takes forever to get use to the concrete floors, especially with 10 hour days. Make sure you're getting aspirin or whatnot out of the dispensing machines. Make sure you're stretching before, after, and during shift. Massage your feet before you go to bed.

I recommend Danner. I've had a pair that has lasted three years with only replacing the insoles. Last year I used my Zappos credit just of insoles.
[j5hb9q1] (score 4, diepte 0) I use these safety sneakers from Amazon's website. "Furuian Steel Toe Shoes," you have to pay for those. Cuz there not part of the Zappos program. But 100% worth every penny ($50)! They look like running sneakers & are ridiculously comfortable, plus so many people at my warehouse wear them too.
[j5go7hm] (score 3, diepte 0) Also, that pain sounds pretty extreme, could be plantar fasciitis. Might want to go to the doc.  I am not a medical professional and this is not a diagnosis.
[j5h83vr] (score 3, diepte 0) I water spider and walk about 20 miles a day. Order Do the best shoes on Amazon, with dr sholls insoles have done me amazing justice. You prob see quite a few folk wearing them around your facility. I’m my opinion I couldn’t ask for anything better.
[j5ibu9f] (score 3, diepte 0) Ibuprofen, rigid orthotics and stretching. Soft memory foam numbers offer no support for your feet walking around on that concrete.  Also, make sure you stretch your hamstrings and calves on the regular;  those being tight can cause severe foot pain.  Orthotics, stretching and occasional pain meds keep me walking around my DS for 20+ miles four days a week.
[j5gn21y] (score 2, diepte 0) You’ll get a lot of different recs, but for me the key is really good insoles. Safety shoes put the priority on safety and definitely skimp on the comfort. I got some Keen’s that seemed ok at first, but after a few days my feet were dying. Switched out the insoles from my higher end New Balance cross-trainers and it made all the difference.
I just bought the top-rated New Balance safety shoes from Zappos and they seem good so far, but it’s only been a couple days. My feet are definitely tougher than they used to be, so maybe I won’t need to get better insoles. We’ll see.
[j5jj6ao] (score 2, diepte 1) I See soooooo many people wearing these….every one of them loves them!
[j5hxs9c] (score 2, diepte 0) I like the Suadex safety shoes from Amazon, they cost $50. They are worth it, they wear like regular tennis shoes.
[j5hzhv9] (score 2, diepte 0) Try buying the oshatoe safety shoe cap, it’s $34 (large size) and it goes right over your regular pair of shoes
[j5i2gg0] (score 2, diepte 0) I had a weird pain too, I couldn't put pressure on the balls of my feet or it hurt a lot to walk. Shoe change didn't help either. What did help were insoles. Search on Amazon: Plantar Fasciitis Walkhero insoles. Those were a godsend, my feet didn't hurt after that. Well, they did hurt but it was regular pain from being tired, not that horrible pain I used to get. I'm not saying you have plantar fasciitis, cause I'm pretty sure I don't have it either. But those insoles really helped me.
[j5jandf] (score 2, diepte 0) I got a pair of [these](https://xeroshoes.com/) a few years back, and they changed everything. This is not a safety shoe, but I had a pair of boots that I wore when I was a driver that changed my entire lower body. I always had flat arches and fucked up knees and ankles from skate shoes. These forced me to strengthen the muscles in my legs to put everything back into alignment. They were more painful at first, but after a few weeks of wearing them on my route, my aches and pains started to heal up. I walk completely differently now, even when I'm wearing shitty safety shoes. I'm a tote runner, and I put 15-20 miles in every day, and those help my feet recover. I have three pairs now, and I wear them on my days off. I know this sounds like an ad, but it's really not. Any zero drop shoes would do. Sneakers fuck your feet up. These fixed mine.
[j5k7dt8] (score 2, diepte 0) I do outbound picking with robotic platform and often do 4k. That means I need to do quick moves. I used kitchen shoes and one or two size more than my normal shoe size. Advantage comfortable because they are designed for staff that stand all day long, they are anti-slip as they were designed not to slip against grease on the floor, and also that I get them for $50 Canadian at Walmart so cheap and effective
[j5ghdmx] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[j5hshld] (score 1, diepte 1) Agree! 2 months after starting at Amazon I started seeing a podiatrist. Been almost a year and still not better. It definitely sucks, I’m in extreme pain after 8 hrs and ready to cry when driving home.
[j5grrla] (score 1, diepte 0) Lower back for me dang on smartpac machine
[j5gs0c9] (score 1, diepte 0) I have to admit I could never find a great pair of safety shoes on zappo. Now these are the best safety shoes I have ever worn. Composite toe, breathable, flexible, and give great support for a 12 hr shift. They are about 45 dollars. You can find on amazon look up 

AIGU Steel Toe Shoes Men Women-Indestructible Shoes Sneakers Safety Work Shoes Light Lightweight Industrial Construction Shoes
[j5guhqm] (score 1, diepte 1 OP) Thx
[j5i0va9] (score 1, diepte 2) anytime.
[j5tpiv2] (score 1, diepte 1) I second these I haven’t put my Zappos shoes back on yet. Half of my warehouse has them
[j5jmv0y] (score 1, diepte 1) It does get better. Give it time. I wear blundstone boots in the winter and the light weighted Reeboks in the summer. Always go a size up, that helps alot especially with your big toes. I never have foot pain anymore but have been there over 2 yrs.
[j5k4dh0] (score 1, diepte 1) have two pairs of these now, most comfortable shoes ive ever owned.
[j5p854e] (score 1, diepte 1) Seconding the Suadex. They're comfortable enough that I wear them on my days off sometimes.  


Same for Reebok Zigs.
[j5ia7h7] (score 1, diepte 0) I'm buying the pink and white timberlands from zappos and replacing both insoles I wear. I wear ball of foot insole and dr scholl's work massaging gel insole
[j5ibcib] (score 1, diepte 0) Advil dual action
[j5irnl1] (score 1, diepte 0) Go to the Good Feet Store or Happy Feet and get your feet analyzed for orthotics. It is free and you can get some really good orthotics for $100. And they will explain all the arch support info to you. I went to the Good Feet store and bought the $100 orthotics and my feet do not hurt anymore. They have ones for $1000 that have a lifetime guarantee and come with 3 different levels of support but hell, who can afford $1000? Ask for the $100 kind. They are just fine. I get a new pair every 18 months or so. Also Amazon.com sells nice orthotics too but you need to know how high of support you need. It will feel like walking on a golf ball at first but your feet will thank you and you definitely get used to them and do not even know they are there.
[j5mlrpx] (score 1, diepte 0) Sounds a little like neuropathy.  You should talk to a doctor if you've got your insurance going. Dr. Scholl's insoles have helped me tremendously, also compression socks.
[j5nsvpv] (score 1, diepte 0) Honestly I’d say go to a dicks or shoe store and try on a bunch of different brands and find something that feels like it’s going to last, has some ankle support and rigidity to it and some grip to the soles, and then spend a little extra to get some high quality inserts, they’ll make a world of difference. I’m convinced that no cost-effective shoes are sold with inserts that are meant to be walked on all day everyday.
[j5r6rot] (score 1, diepte 0) Use the Zappos program and return them as often as needed until you find a pair of shoes that are comfortable. Get insoles. Outside of Zappos/Amazon, get another pair or two of \*different\* shoes (I recommend Suadex) and rotate through them daily.

=== THREAD 1bbc2vy ===
SUBREDDIT: r/Construction
DATUM: 2024-03-10  SCORE: 4  REACTIES: 31
TITEL: Best boots for sweaty feet?
POST (source_id=post):
My feet sweat a ton. Like even in tennis shoes. I’ve been just wearing tennis shoes lately but they went missing so I’d like to get some boots. Not opposed to hybrid/hiker style boots but needs to not make my feet sweat a ton. Bonus points if they are good on sheeted roofs.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ku8acg2] (score 11, diepte 0) I use a boot dryer and also rotate my boots (2 pairs) every other day.
[ku8j7qr] (score 10, diepte 0) The best boot for sweaty feet is probably less important than a good pair of socks.
[ku8i139] (score 6, diepte 1) Yeah the right sock is a game changer. Merino+ feetures are my jam. Went from Vietnam monsoon feet to temperate beach breeze.
[ku8gdfn] (score 5, diepte 0) I read this wrong and thought this was a really weird fetish post. 

Anyway, wool socks to start. My Keene boots have been pretty excellent for sweaty feet.
[ku8n3gz] (score 5, diepte 0) Socks is what you're hunting my friend. Get some merino wool socks. Helped me a ton
[ku87gvy] (score 3, diepte 0) Hard to say definitively but I would find some without a membrane. Goretex, keendry, etc. or advertised as waterproof. They do let some moisture escape but sweat has other stuff in it that doesn’t. Plain old leather boots are cooler and ought to be cheaper for the same quality.
[kubd9pp] (score 2, diepte 2) Peet dryer is what I have until it dies. 7yrs running strong…
[kubdl6q] (score 2, diepte 3) I also avoid waterproof work boots. That was the biggest fix
[ku8e4jg] (score 2, diepte 0) As another guy with sweaty feet, there isn't any. Lol my feet sweat in socks tho. Alternating pairs seems to be the best option. I tried a boot dryer but the added heat I feel makes the boot degrade faster than air drying.
[oh9t98c] (score 2, diepte 1) I have hyper hydrosis and I work in a trade so I was definitely hoping there was a magic boot but ur probably right 
Changing socks does basically nothing due to the sheer volume of sweat lmfao. Oh welp
[ku93pi8] (score 2, diepte 2) What about the left sock
[ku8krcr] (score 2, diepte 1) I'm with you here. Keen boots and Darn Tough socks is how I deal with this. Mostly just the socks honestly. I found that helps me keep my boots dryer overall. 

And my hands and feet sweat puddles when I'm barefoot, regardless of the temperature.
[ku9vsi4] (score 2, diepte 2) I wear Kirkland merino wool socks. You get 4 pairs for like $15-16. You occasionally get one with some poor stitching and a hole will open up near the toe. My buddy who wears darn tough gets all up in arms about how he could have the socks replaced for free, but my time is too valuable to waste fucking around going to the post office or filling out a claim. $4/pair is fair to just toss the one with the hole and move on with my life.
[ku86ktw] (score 1, diepte 0) https://www.popularmechanics.com/home/how-to-plans/g43457943/best-breathable-work-boots/
[ku98liw] (score 1, diepte 1) Do you have a boot dryer that you recommend?
[o2gu55r] (score 1, diepte 4) Why do you say that just curious? I'm having crazy smell issues with my nasty feet and these waterproof red wing Irish setters
[o2o50cv] (score 1, diepte 5) I soak my feet once every other week in a 50/50 solution of water and white vinegar. That took care of the odor and swamp foot
[ku96bex] (score 1, diepte 3) steel toe flip flop on that side
[ku8vqk6] (score 1, diepte 1) Shop the hiking stores for good socks. They ain’t cheap tho
[kub2jmv] (score 1, diepte 3) I got a free pair of darn tough socks with my boots and they're the best socks I've ever put on my feet.  I'm debating on dropping the $150 to have seven pairs
[kubf3x8] (score 1, diepte 4) I have darn tough socks and they are nice. Don’t get me wrong. But, I’d rather have 33 more pairs for the same money lol.
[nqgw4l6] (score 1, diepte 3) Is 57% merino wool okay? Or should I be looking for 100%?
[nqlrnnn] (score 1, diepte 4) 57% merino is solid-don’t chase 100%. Aim 50–70% merino with nylon/poly and light cushion; 100% wears out and stays damp. I rotate Darn Tough light hikers and Wigwam synthetics; The Sweater Shop wool crews are my cold-morning pair. Stick near 60%, not 100%.
[ku8k0wq] (score 1, diepte 0) I don't know how good it works or at all but some guys said to use antiperspirant on your feet with good pair of socks, they claim it helps a lot. 

I'm gonna try it this summer and see how it goes
[m0homnz] (score 1, diepte 1) there is actually a foot sweat block lotion. it does work but makes your feet feel super wierd. it feels like your applying glue to your feet and even dries like a layer over your feet making it really feel like glue
[ku8k158] (score 1, diepte 0) Wear Two pairs of socks, a thin and thicker set, and boot size that works for this. 


Two sets of boots, swap  the boots daily.
[ku8kox1] (score 1, diepte 0) Spray on deodorant
[ku8ljow] (score 1, diepte 0) Wool socks. Always.
[ku8lqxz] (score 1, diepte 0) I got Timberland Pro's nylon upper instead of leather. Still durable but slightly more breathable
[ku8nign] (score 1, diepte 1 OP) Yeah I can’t find 100% wool socks locally but I found some blend socks to try if it really helps I’ll pay the 25 dollars a pair for 100%
[ku8o5w9] (score 1, diepte 2) I got mine online from REI. I think I paid $14 a pair. Not sure the percentage of wool but the Merino wool is my recommendation
[ku90f8t] (score 1, diepte 2) All of the merino wool socks I’ve found are a blend. Some higher than others. The Duluth Trading brand are rough and itchy, but Darn Tough are lightweight, soft, and work great. For when it gets cold, you can’t beat Alpaca wool. You can find them in blends or 100%. With the 100% your feet will be toasty but not sweat at all.
[kua21ho] (score 1, diepte 2) Blend won't do it, IMO. You want 100% Merino, or at the least 100% standard wool.

And it's an amazing investment in your feet and for your comfort. Just make sure that if you get them you wash them on a wool setting on the washer, and with proper wool detergent.
[ku8p2vt] (score 1, diepte 0) Yep. Buy the very best socks you can. I remember adapting to the wool Army socks. I finally figured out why the boots didn’t ruin my feet. It was the socks
[ku9d6qb] (score 1, diepte 0) Baby powder inside your socks, add it just before you put them on (you may need to slide your hand into the sock to open it so it goes in all the way to the toe of the sock) it only takes a tiny bit but it makes a huge difference. 

also have at least two pairs of boots (I use three) so you can swap them out every day. Wearing the same pair two days in a row means they never get the chance to fully dry out which causes fungus and will break down the boots, now imagine if it’s breaking down the leather what it’s doing to your feet! 

I use identical boots but I added some colored laces to them so I can tell the different pairs apart.
[kuafjaf] (score 1, diepte 0) Solution are proper Socks. 100% merino wool or cashmere. I buy darn tough socks.
[kuaogjl] (score 1, diepte 0) I put deodorant on the bottom of my feet and my toe knuckles. My feet still sweat but it definitely helps with the smell and preventing athletes foot
[kub360z] (score 1, diepte 0) My instructor at the union hall had the same problem and he said he had a specific brand he liked because of it but I don't remember it :( next time I'm there I'll ask him.
[lqhmy25] (score 1, diepte 0) Try Irish Setter Cascade boots. The boots are lined with moisture wicking material that keeps your feet cool.
[m9a5qjj] (score 1, diepte 0) I gave up on boots. The only thing I found to work was buying high quality light-weight mesh running sneakers from Asics, Brooks, and my favorite brand Saucony... or light weight mesh slip-on walkers, like the ones from sketchers. They all are designed with breathability and comfort as a priority. Also, I have many pairs and only wear one particular pair once or twice per week. This allows each pair plenty of time to dry out.
[ngdnoin] (score 1, diepte 1) Thin merino wool socks will help regulate the temperature inside the shoe and absorb moisture. Not all wool socks are for cold weather.
[ngmtzap] (score 1, diepte 0) Birks Defender kevlar series have been great for breathability. The mesh lining is designed to be breathable and moisture wicking, way better than typical work boots. The slip resistant sole grips well on metal roofing. They're budget friendly and the ventilation makes a huge difference.
[nkeuufs] (score 1, diepte 0) Don't have to worry about sweaty boots. Just use Dryello on your feet and that will knock out sweat and prevent and treat foot fungus. Also gets rid of smelly feet. I developed Dryello and am a dermatologist.

  
Dr. Carl
[nmsof5o] (score 1, diepte 0) Hello! Yesterday we were just at the USMC 250th celebration in Boston. Great time and great group of soldiers, We gave out samples of Dryello which works to keep feet comfortable and dry while preventing infection and smelly feet. We have out hundreds and the soldiers were really happy about this as they complained about chronic itchy infected feet. No more messy creams, powders or disgusting sprays. It's a stick so it goes on dry and stays dry. I am a board certified dermatologist and our company is veteran owned and operated and we donate part of our proceeds to Wounded Warrior.

  
All the best!

  
Dr. Carl
[onyl14f] (score 1, diepte 0) Isn’t merino wool for winter time and keeping feet warm? How is this going to help for sweaty feet ? Get some breathable socks that aren’t cotton

=== THREAD 1kgio0x ===
SUBREDDIT: r/Construction
DATUM: 2025-05-06  SCORE: 4  REACTIES: 31
TITEL: The Best Tips for Not Messing Feet Up
POST (source_id=post):
Fellas…give me your best tips for not messing your feet up. 

The background is this: I’m a guy that normally does not-as-intensive trade work, but lately, we’ve been planning to move our shop, and I’ve been running around doing various types of trade work. I’ve done a decent amount growing up with my dad, but really delved into it this last month or so. 

Typically, I wear steel toes, as I work with heavy steel tooling and in wet conditions, but as I’ve been moving around more and doing framing/plumbing/painting/finishing, I’ve found that my feet have suffered, both in pain and in strange toenail things, ie: fungus looking stuff.

I’m looking for the best ways to keep my feet not fucked up, and also still protect them from the general day to day of a worksite. 

Thanks in advance. Also I hope this is allowed. My bad if not.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mqz2wys] (score 12, diepte 0) Wool socks is the only answer. You will pay about $20 per pair. 

Wool socks, all year round

I have pairs of wool socks that are ten or more years old. That’s like a penny per wear. Buy wool socks
[mqz2wco] (score 9, diepte 0) A few pointers, not saying they will save you 100% but they help.

1. Good boots, I like Redwing 2414s or Vibergs, they seem to work well for me. I have semi custom insoles as well, those make a big difference. Ideally have 2 pairs so you can alternate them so they have a chance to fully dry.

2. Wool socks, darntough are great, as are the Kirkland Merino Wool socks from costco. having extra pairs you can change at lunchtime or whatever is a good move.

3. a little bit of gold bond foot powder goes a long way.

4. Make sure you really wash your feet when you get home.
[mqzcodk] (score 4, diepte 1) Darn tough socks.  Expensive but worth every cent.
[mqzhgx6] (score 4, diepte 1 OP) Oof. These doggies ain’t for pictures.
[mqz54al] (score 3, diepte 1) Man loves his feet.  Jesus
[mqz82y2] (score 3, diepte 1) I swear by those Costco socks. Wearing them right now and I’ll wear them all summer.
[mqza6o3] (score 3, diepte 0) Insoles, custom if you can swing the price. Medicated foot powder.
[mqzb0hd] (score 3, diepte 0) Always have an extra pair of socks, preferably also an extra pair of boots if you have the space to keep them close enough to switch into after wet work.
[mqzenwr] (score 3, diepte 0) Good lighting and a nice back drop. Good hash tags, make and money
[mqzha8c] (score 3, diepte 0) Boot dryer for when one pair is wet as shit
[mqza2ak] (score 2, diepte 2) This is the best advice. Covered everything I was going to say. Darn Tough makes the best socks. I’ve been slowly getting rid of my other socks and replacing them with darn tough. 

If you are noticing discoloration of your toe nails, yeah, just make sure you wash them extra. That’s all.

A boot dryer would also help to keep your boots fresh and also help prevent anything fungal
[mqzcxub] (score 2, diepte 2) On top of what's said.  Make sure you properly size your boots.  I have had the same boots labeled the same size actually fitting different. 


If you have to, change your socks mid day as needed.


Get rid of the fungus (discoloration) and keep feet sweat dry.
[mqzmixp] (score 2, diepte 2) Been wearing them for a decade and they normally last 3 years or so.
[mqz6vuy] (score 2, diepte 1 OP) I will definitely go get some this evening. Thanks!
[mqzjq8f] (score 2, diepte 2) All my darn tough socks have holes in them, have you tried their send in for new warranty?
[mqz3je9] (score 2, diepte 0) Buy your wool socks online at Sierra trading post
[mqz6c3r] (score 2, diepte 0) Go get yourself manicures. You need all the help you can get
[mqzxp5j] (score 2, diepte 1) I think you mean pedicures
[mqz79xn] (score 2, diepte 0) Are your feet made of play dough?
[mqzhn3h] (score 2, diepte 0) Medicated foot powder and high quality boots for sure.

My Redwings are almost 10 years old now... Just get them re-soled and new insoles every few years.

Exceptionally comfortable boots.
[mqzza5a] (score 1, diepte 1) Every old timer I know, that’s still around, is one that takes care of his feet and will tell others to do the same. 

This isn’t some newfound or unheard of thing. Take care of your dawgs, bro.
[mqz6txq] (score 1, diepte 1 OP) Awesome dude, this is super helpful. Thanks!
[mqzhr7x] (score 1, diepte 3 OP) That’s a good point. I’ve always guessed my boot size, as I’ve got flat feet and wide toes, so currently I’m on a 13E, but probably best to get my feet properly sized too.
[mqznzle] (score 1, diepte 4) One big thing is that different boot/shoe companies will have their own ideas of what size X is. Redwing seems to run big by at least a full size compared to most others for example.
[mqz6stw] (score 1, diepte 1 OP) Will do, thanks!
[mqz8447] (score 1, diepte 1 OP) Eh. Not baby fresh. Not rock hard. Somewhere in the great chasm of inbetween. Just not trying to fuck them up too much.
[mqzjlfj] (score 1, diepte 1 OP) I have yet to get real Redwings. I wore Irish Setter Eli’s for a long time and they were pretty nice, but I was told I couldn’t get them resoled, and that even if I could, they weren’t willing to repair the leather that had torn in multiple spots and torn through the sides of the boot.

That’s my bad a bit, I don’t tend to keep care of my boots, but I’m trying to be better.
[mqzk08l] (score 1, diepte 2) Toe cap em, oil them regularly so they don't crack...

I've seen Redwings blow out after a few years when abused but they last forever if you treat them right. Definitely worth giving them a rub every couple of months at least
[mqzstas] (score 1, diepte 0) Merino wool outer socks with a silk liner. Easily cost you $20/pr for the merino and $10-15/pr for the silk. Any hiker worth their salt dons both, and it has saved my feet for sure. I average 5-7 miles/day, and aside from smelling a little funny at the end of the day, no fungus, dead skin, callouses, or anything else. 

Pro Tip: unless you're ready for a handmade pair of leather work boots, just buy hikers shoes/boots. I swap them out every 6 months, and my feet and back feel so much better for the effort. Lowa, La Scarpa, Asolo, anything that costs $150+. Buy last year's models at 40-60% discount. Many have reinforced toe boxes in case you have a tendency to drop shit on your feet.
[mqzt38g] (score 1, diepte 0) Good boots is by far the most important thing.  Other than that it's just breaking the boots in and whatever works best for you.  I like cotton socks because they wick moisture and my laces done up tight so my feet don't move around in them
[mqzzub9] (score 1, diepte 0) Diet and exercise.
[mqz29tg] (score -8, diepte 0) Hahahahahaa aaaha hhahahaha hahahah 🤣🤣🤣🤣🤣🤣🤣🤣🤣 ……..kids these days, we are doomed

=== THREAD 158k2gz ===
SUBREDDIT: r/Construction
DATUM: 2023-07-24  SCORE: 5  REACTIES: 31
TITEL: What insoles are yall wearing?
POST (source_id=post):
In heavy boots all day with alot of walking and flat feet. Was wondering if anyone who wears them had any recommendations for the best insole

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jtayowo] (score 9, diepte 0) Superfeet
[jtamo4p] (score 3, diepte 0) Custom orthotics are the way to go with flat feet. They've helped me out a lot over the years.

Stay on top of it as it can fuck up your knees/pelvis/posture.
[jtb7ihe] (score 3, diepte 1) Came here to say this, I now have a pair in all my footwear. The first few days with them may feel a bit rough as they push everything back in to alignment, after that you'll wonder how you did it before
[jtbkbr4] (score 3, diepte 1) Superfeet orange for me
[jtb007h] (score 3, diepte 0) Dr Scholl's gel
[jtaxkoq] (score 2, diepte 0) I went and stood on one of those dr.shols machines in the drugs store . 50$ later and I've never been more
Comfortable .
[jtcitxj] (score 2, diepte 0) I have no sole.  Blahahaha!
[jtai3gb] (score 1, diepte 0) I've got memory foam insoles and they've had a noticeable impact on soreness in my legs and back. They're a bit pricier but totally worth it imo
[jtbi37a] (score 1, diepte 1) What do yours look like? Mine are hard plastic with a black rubber raised heel. I think they had a thin foam sole attached when I first got them but that was destroyed a month into wearing them and I haven't put them back in because they don't fit with padded insoles.

Any advice on this?
[jtbvoex] (score 1, diepte 2) Mine are hard black plastic from the front of the arch back. Heel is raised with dense black foam and then a thin layer of white foam. In front of the arch is low density foam. They are covered in leather on the top and leather is used to bond the foam on the bottom of the arch.

I have rebuilt the low density foam several times myself over the years. I need to buy a new pair as I feel my feet have changed.

These ones were $500 ten years ago.
[jtbmxx1] (score 1, diepte 1 OP) Im going to have to try this
[jtc6wik] (score 1, diepte 2) I can't recommend it enough !
[jtc4g99] (score 1, diepte 2) I'm green, high arches
[jtcxlut] (score 1, diepte 1) I tried them, and they weren't for me. I got the orange, and the arch is so far back (and i chose the correct size range for my boot). 

They gave me more pain because i felt like my heel was standing at the start of the arch.
[jtevv7j] (score 1, diepte 2) I'm sorry you had that experience. I found it was best to have them fitted properly. I had SportCheck do it first time.
[jtc4len] (score 1, diepte 1) I tried them, but for $20 they lasted a couple of weeks and no more support.
[jtb2gd5] (score 1, diepte 0) Redwing for plantar fasciitis.
[jtb41e9] (score 1, diepte 0) Pinnacle Powerstep Maxx
[jtb683g] (score 1, diepte 0) Dr Scholls Custom Fit Orthotics
[jtbc3v2] (score 1, diepte 0) Georgia boot amp insoles
[jtbdchu] (score 1, diepte 0) Red wing.  The expensive ones aren’t cheap, but they’re worth every penny
[jtbjepg] (score 1, diepte 0) Powerstep pulse max. They have a gel cut out in the heel. I’ve tried a few and these are my favorite.
[jtbqr9r] (score 1, diepte 0) Red Wings. When I bought my boots, I stood on their laser thingy and then bought the insoles that they recommended. I do this every time I buy red wings and they’re comfortable AF
[jtc01pd] (score 1, diepte 0) Birkenstock half insoles changed my life
[jtd8j43] (score 1, diepte 0) Customs. They cost a bunch but last forever.
[jtdbd6w] (score 1, diepte 0) I wear the DR. Scholl's from the foot measurement machine at Walmart. They work ok.
[jtdmb9w] (score 1, diepte 0) Superfeet for me.  They give me about 6 months before I start feeling foot fatigue again.  But I don't have leg or back pain even past 6 months of wear.
[jteombv] (score 1, diepte 0) I use arm&hammer brand work insoles. Cushy, with good arch support that isn’t too stiff.
[jtf6wdl] (score 1, diepte 0) Superfeet run specialty like fleet feet has foot scanner and you can get custom superfeet for around 150. 
Over the counter Superfeet you probably need the black color.
[jtfq5l3] (score 1, diepte 0) None, just excellent quality Whites and Nicks boots from Spokane. Insoles are all solid leather that molds to your feet during the break in period. No need for that thin piece of foam that really does nothing. If you have other brands of boots the best "insole" is a thick piece of Veg tanned leather that will also mold to your foot and will outlast the boots you use them in.
[jtm4jjw] (score 1, diepte 0) I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and nearly immediately my back pain went away (and foot pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[jtas4mr] (score 0, diepte 0) Dr Scholls Workboot insoles

=== THREAD vc5qqi ===
SUBREDDIT: r/running
DATUM: 2022-06-14  SCORE: 19  REACTIES: 31
TITEL: Orthotics vs. Foot/Arch Strengthening
POST (source_id=post):
I’ve read some debate regarding whether it is better to get custom orthotics for running vs. strengthening your arches/feet so that you don’t need the additional arch support. Does anyone have any thoughts on this? Any method that has worked better for them?

If it is the custom orthotics route, are there any companies you would recommend other than going to a traditional podiatrist to get them made?

Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[icc8rml] (score 13, diepte 0) The answer will be different for everybody, so you'll need to do some experimenting and consulting with your doctor to find what works for you.

I have very high arches and years ago used to get PF.  So I added orthotics (not custom, just off the shelf foot support) in my running and workout shoes, which helped immensely.  Decades later with no PF in between, I started to get some of those old PF twinges again.  After some thinking about what I was doing, I realized I'd added support to most of my shoes and spent most of my day in those supportive shoes, which was nice but had over time allowed all those muscles and connections to lose some strength.  So I started deliberately adding some foot strengthening.  Slowly adding some barefoot time in your house (if it's carpet or wood, I wouldn't try it if you have terrazzo or concrete) would be a first step.  I also found that doing my crosstraining strengthening work - weight lifting, body weight exercises - barefoot has been a huge help.  The first time I tried doing that stuff barefoot, I couldn't believe how weak my bare feet were - even planks  on the side of the foot were painful.  Balance was harder even.  But over time, doing those 4-5 sessions a week barefoot has really improve my foot strength.  So now I'm back to no pf and just orthotic inserts on my running shoes.  All good.  See what works for you, though.  We're all different.
[icc8iml] (score 7, diepte 0) Orthotics are a crutch. It's always better to try and not use them **if possible**. 

That can be incorporating specific strengthening or just building your running gradually to let your feet adapt.

How do you know you need additional support or strengthening?
[iccc202] (score 7, diepte 0) Depending on your specific problem, the answer is probably both. Strengthening is best in the long run, but it's not a quick fix. So you use orthotics when you need them the most to start while strengthening regularly, including ditching the orthotics as often as possible for "natural" strengthening.
[icc9gip] (score 6, diepte 1) Seconding this! Everyone has different feet and different needs.  Being barefoot more in the house is a great first step to gauge where your feet may be at. Personally I do both! Have custom orthotics from some old issues and also really work on foot strengthening.

For foot strengthening, check out Jay Dicharry’s toe yoga and other exercises. My running friends and I love the mobo board too! GaitHappens on Instagram is also a great resource for this stuff.
[icchtmu] (score 6, diepte 2) Nothing specific for the feet, but my crosstraining is fairly rigorous, so going barefoot is requiring quite a bit of strength from my feet.  I'm doing anything from box jumps to burpees to cleans to RDLs to Romanian Split Squats, etc.  Until I started doing those things barefoot I had no idea how much of a stabilizer the shoes are.  It was a learning curve but now I can do all those things barefoot.

Just doing all those things barefoot seems to be enough of a workout for my feet to be strong, but you'll have to see what works for your feet.

Oh, and for the workouts you're doing in public or at a shared space, just get those yoga socks with the sticky spots on the sole so you don't slip.  Completely barefoot is fine at home but in shared spaces it's polite to have your toes covered plus that will prevent you from picking up anything nasty on the gym floor.  The sticky socks work fine for me for everything except 24" box jumps.  For those, I do need to go barefoot as I was sliding and worried about sliding off.
[iccx9g8] (score 5, diepte 0) I asked my podiatrist this same question about 3 weeks ago: am I allowing myself to get into compensatory patterns that will ultimately fail me? 

He said in his opinion, for my particular feet, no. The orthotics are enabling my skeletal alignment and if I were to try to stand that way without the leverage from the orthotic, that effort would prevent the correct action of my arch in motion. The orthotics are having a bit of a training effect on the muscles and I may outgrow the need for them, or I may not. 

If you can’t make your own physical soundness, store bought is fine… 

Check with your own doctor.
[icdbneh] (score 5, diepte 0) Both have their place. I got rid of plantar fasciitis using foot exercises, but having good inserts  made recovery much easier. I'd think of the orthotics as a form of restful recovery that won't get rid of the problem, but will help relieve and reduce pain while you work on foot strengthening.

Regarding brands. I've never bought custom orthotics, but out of the many insoles I tried, I liked Dr. Scholl's performance inserts and Oofo sandals the most.
[icduq9f] (score 5, diepte 0) Orthotics don't do anything to help you improve or correct the underlying issue. Orthotics should only be recommended and prescribed by a qualified healthcare professional, of which I personally don't count podiatrists in that. The human body is more than just feet. I'd go with an ortho or a specialized PT. 

Orthotics are a serious need to help prevent biomechanical issues and they need to be paired with PT to address the underlying issue. 

Outside of that circumstance where they are a need, you just need to work on strengthening your feet, and that can usually be done by being barefoot often and by wearing neutral shoes. Your feet will strengthen and develop over time. 

If it ain't broke, don't fix it. There is no need to think you need help if you aren't having issues because of feet movement.
[icd33c4] (score 4, diepte 2) I wouldn't assume the shin pain is from the arches.

Typically, shin splints also come from not being adapted to the impact forces of running.

Build gradually, take short strides and run most of your miles at easy effort.
[icctudv] (score 4, diepte 1) I am currently in this category.  Spending a lot of indoor time barefoot, working on strength and toe independence.  I can feel the difference in these early days, but I"m still using Superfeet OTS insoles.  I added a barefoot cool down recently, but trying not to go too hard barefoot.
[iccf875] (score 3, diepte 1 OP) Well, I wasn’t trying to make it a medical post but I have really high arches and have developed some medial shin pain that I think is connected to supination due to my arches collapsing when I run. Based on everyone’s comments here, it sounds like I need to make a more concerted effort to strengthen my arches/feet.
[icc9vgb] (score 3, diepte 0) I had extremely flat feet and went with custom orthotics when I started running four or five years ago. Without the orthotics, I'm not sure I would have continued running because my feet ached pretty badly all the time. They weren't magic: My feet were still sore and I relied on Vitamin I too much, but they improved the situation enough that I could get by.

After about a year (and maybe 500 miles), my feet strengthened and I developed an arch, so I ditched the orthotics. 

I'm not sure what conclusion you can draw from that—maybe my feet would have still improved without the orthotics. If you can get by without them, I'd try that route first.
[icclzf3] (score 3, diepte 0) As others have said, do both. But make sure to go a little slowly on foot strengthening. If you go too hard or long in bare feet, you can cause a larger problem. I walked around for just a day in a flexible pair of shoes with arch support, so I thought I was fine. The next day I couldn't walk from the PF pain, and it took a year to recover from that (but I'm 50, so YMMMV). Just go slow.
[iccnv45] (score 3, diepte 0) When you do strengthen, don’t forget the eccentric exercises. Calves/soleus eccentric exercise and hamstring eccentric exercise. All the soreness and plantar fasciitis suddenly go away.
[icemy36] (score 3, diepte 1) This. I thought I’d try to get some more support for my shoes and ended up w moderate PF pain for several weeks. If it ain’t baroque don’t fix it
[iccfij9] (score 2, diepte 1 OP) Did you do any foot-specific strengthening? Or did incorporating those exercises while barefoot do enough for you? I’m definitely going to have to try that!
[iciuxjp] (score 2, diepte 3 OP) Short update: I did 3x12 barefoot single leg romanian deadifts and WOW. I feel it working my arch, ankles, and even my calves. I’m definitely going to keep working on this. Hopefully once I develop more strength in my feet I’ll move to doing them on a bosu ball.
[iciyrmt] (score 2, diepte 4) >WOW. I feel it working my arch, ankles, and even my calves. 

Right!?! Just don't overdo it.  As you're feeling, these are muscles you haven't used in a while.  They're tender.  Be kind to them.  Work up to more, don't jump all in and end up with a weird foot injury.
[ice87gb] (score 2, diepte 2) https://youtu.be/QSfwGPtQLK0 (hamstring slides)

https://youtu.be/VkWrK_qgvD0 (eccentric calves, bend knees slightly to target soleus. I would do it on flat surface and not raised. Also avoid pushing up under load with the foot with fasciitis)

These help with strengthening the shock absorption of running. Good luck!

Edit: I am not affiliated with these youtube links
[iccp86v] (score 2, diepte 0) I had to get orthotics made because of a heel spur on my right foot. The pain gradually built until I couldn't run anymore.  Now I run about 20 miles a week, and I weigh 210lbs.

They cost $400, although insurance covered 1/3, and last for five years.
[icdb81u] (score 2, diepte 0) I have had great success with superfeet (orange for me) and general strengthening.  Losing weight helps a lot too if you are on the heavier side.
[icfxbjt] (score 2, diepte 0) 1. Is there an underlying issue? Are you in pain when running? If so, absolutely go with a visit to a podiatrist.
2. If not, general foot strengthening exercises are a good idea. Look up "short-foot" exercises, go barefoot, either just in the house or when you crosstrain, and don't forget the calf muscles.
3. As someone who has worked for a company that made custom orthotics, I'd still want to get them through a doctor, but the field is so saturated with different techniques, materials etc. that what you end up getting is a toss-up. Get a doctor with good referrals or reviews, and work with them to find a solution, whether it's with exercise, orthotics, or both.
[icgl76l] (score 2, diepte 0) I had very bad ankle pain issues due to overpronation and it prevented me from running. Couldn’t run over 10km without triggering pain that lasted over a week. What worked for me eas to go to a doctor who was an ultra runner himself, and him prescribing me both orthoics that are specifically made for running and physical therapy. 

Wore the orthoics with neutral shoes for my easy runs and wore stability shoes for faster runs; so I wasn’t wearing the orthoics all the time. And in the course of physical therapy we focused on “foot core” exercises; lots of toe raises and balance exercises such as single leg deadlifts without weights on unstable surfaces, lunges on unstable surfaces and so on. Also worked on strenghtening the glutes and stretching the hamstrings. 

Worked like a charm for me, I didn’t believe that I could some day run injury-free but now I run 65km a week without any pain or injury.

So in my case it was both, I don’t think they are mutually exclusive and can both supplement each other. The company that produces the orthoics I used is called FootBalance, I don’t know if they exist in other countries though.
[icdq6qh] (score 1, diepte 1) Could you recommend some exercises?
[iceefxo] (score 1, diepte 3) Thank you!
[icfwpe1] (score 1, diepte 1) >Orthotics should only be recommended and prescribed by a qualified healthcare professional, of which I personally don't count podiatrists in that. The human body is more than just feet. I'd go with an ortho or a specialized PT.

I don't know what country you're in, so I can't say for sure what the definition of podiatrist is there, but I will say, podiatrists that work with orthotics never stay below the ankle when making an assessment. 

Having said that, there are podiatrists that specialize in other areas, and so I would also advise you find the right one. But the same goes for orthopedic doctors and physiotherapists. Specialization is key, and when you're talking about a part of the body as complex as the foot, I'd go with a podiatrist over a general ortho any day.
[icgc63t] (score 1, diepte 2) Yeah and I had to have a major foot surgery to correct a mishealed broken foot because a not one, not two, but three podiatrists were too incompetent to read and Xray, CT, and MRI. Let me walk on a foot that hurt like hell FOR A YEAR. It was a serious, in depth surgery, with tons of PT and minimal chance for success and it wouldn't have been a risk with a competent physician.

Not only that went to podiatrists in the past who prescribe orthotics instead of actually helping me to work on my ankle mobility issues, which causes other issues which were completely preventable had I gotten the care I needed when I needed it.

Sorry to say, I strongly dislike the specialty and you won't see me seeking out another one ever in my life.

I don't respect their degree. Get a real MD then specialize in feet.
[icdyae4] (score 1, diepte 0) If you ask someone that sells orthotics they're probably going to say you need them. 

If you ask someone that doesn't, the common sense thing is to try and fix your foot (and likely your footwear) before relying on a crutch to do it.
[icfc5sg] (score 1, diepte 0) Both? I believe running with little support strenghtens the feet/ankle/arch a lot, and when it comes to races slap those orthotics for support. They actually help a lot.
[icgk2uf] (score 1, diepte 0) My personal opinion is to always start with a good physical therapist first and see what you can get there.
[icgvgxi] (score 1, diepte 1) Oh, and also lots of side planks with leg raises.

=== THREAD 1pcjsn0 ===
SUBREDDIT: r/walking
DATUM: 2025-12-02  SCORE: 12  REACTIES: 31
TITEL: Walking shoes for Plantar fasciitis
POST (source_id=post):
Want to surprise my husband with a walking shoe that helps his plantar fasciitis. Any recommendations welcome! Priority being good arch support and durability.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nryvmnw] (score 12, diepte 0) I recommend he get properly fitted. Super nice gesture. Take him shopping with you.
[nryf7fv] (score 5, diepte 0) Definitely check out r/PlantarFasciitis for more recs. What I've learned over there is that every foot is different and needs different things. But from someone with high arches and plantar fasciitis problems, I like HOKA for most walking. I wear Birkenstocks around the house and for short walks around the block.
[nrykjxa] (score 5, diepte 0) Vionics helped me with mine.
[nrydvxz] (score 4, diepte 0) My daughter relies on Brooks
[nrzjoap] (score 3, diepte 1) This needs to be the top response. Take him to a running shoe store where they can properly measure his feet, watch his gait, and discuss his foot concerns. They’ll recommend a few different types of shoes (brands, styles, etc.) and he can try them on and walk around a bit. Even within the same brand, there can be many different styles, all of which serve different types of feet and gait. For example, Hoka sells dozens of different shoe styles, including running, walking, and trail shoes. If someone says, Hokas are the GOAT, then which style would you know to buy???

Please don’t go out and buy a brand based on what worked for some internet stranger’s feet. Those are not your husband’s feet.
[nrz4m4i] (score 3, diepte 0) I had PF for a year and a half. I’m sorry to tell you there are no shoes that will stop PF. They might make the pain decrease, but not go away. With that said. Try Hokas.
[nryq2vb] (score 2, diepte 0) Hoka Clifton 9 allow me to walk all day without pain. It's like a miracle. Instant relief! I was having severe PF and they saved me.  If I wear them regularly, I have fewer flair-ups. There's a newer version, Clifton 10, but haven't tried them.
[nryvyu7] (score 2, diepte 0) A very cheap substitute that helped with a fluke are insoles by Dr Scholl’s, available in Walmart and Amazon under 20$ and works like a magic, I could not believe myself as they instantly relieved my pain else I was not able to put my foot down. Get good shoes for sure but you can even add them in walking shoes which I did and haven’t had any problems since.
[nrz6bxi] (score 2, diepte 0) Altra Via 2. Zero drop and good cushion.
[nrzqbkr] (score 2, diepte 0) Brooks Ghost
[nrzu7vj] (score 2, diepte 0) New Balance Fresh Foam
[nry9r90] (score 1, diepte 0) Chaco sandals. You can have them custom made with a softer footbed and thicker sole. I have had PF in both feet, but not for a long time. I wear the Chacos daily.
[ns2dq5l] (score 1, diepte 1) Brooks aren't the prettiest but they lock in the heel like no other shoe IMO.

If the issue comes from the heel wobbling around and taking impacts, everyone's situation is different, this would be my pick.

As others said I started with insoles/arch fit sketchers and they were good a first I just wanted an upgrade. Skechers really needs to rework the heel tab as it's too flimsy right now.

I swap around shoes throughout the week to give them a break but probably not getting Skechers once this one's break elsewhere.
[nrym08s] (score 1, diepte 0) Look into ON. 

I had plantar fasciitis several years ago and I went to a sports store and explained what was going on and the lady got me to walk around and she observed my gate and foot she said I needed extra support and recommended the On shoes. 

After two weeks my planter fasciitis was gone. And to this day 7 years latter all I put on my feet are ON shoes. Only thing now they do so many models it’s hard to find the right ones back then they only did 3 types. So each year I just go to the shop and try the ones rated for support and buy them. 

My planter fasciitis has never returned.
[ns5qhut] (score 1, diepte 1) Agree! Had this, getting fitted from a place that scans your feet and gait then pairs you with the shoes and insoles is a huge difference.
[nrz2abg] (score 1, diepte 0) When mine was bad I wore ortho feet sneakers.  I live in Oofos flip flops in my house.
[pah50pb] (score 1, diepte 1) What made yours go away? I’m on day four and my mental health is already suffering. I can’t deal with this for a year and a half.
[nrz5q1c] (score 1, diepte 0) Best to try and treat the issue rather than just delay. Had PF a few years ago to the point that it felt as if I was walking on glass. Went to my Doctor and arranged a steroid injection a couple of weeks later.
To my surprise it worked fine and hasn't returned. The injection was pretty painless and absolutely worth having.
[nrz6b4a] (score 1, diepte 0) Brooks ghost max helped me, now my Nike vomero
Plus helps me and fit my orthotics. 
One absolute game changer has been hoka recovery slides I wear them inside all day every day. Never be barefoot and it helps!
[ns0ob9f] (score 1, diepte 1) Agree 💯! Altra zero drop shoes got me back on my feet again!
[nrzdtvj] (score 1, diepte 0) Kuru saved my life. I walk at least 6 miles a day at work, and they're the best shoes.
[nrzq8u4] (score 1, diepte 0) I used to have that issues until I started wearing wide tennis shoes. Haven't had PF in years.
[ns0aw5k] (score 1, diepte 1) It's working great for me tbh. The arch support is actually noticeable, and I can go on long walks again without hobbling home.
[nrzwq2j] (score 1, diepte 0) Comfortable walking shoes are great but according to my physician, PF indicate tight achilles tendons. After five bouts of PF in one year, I have two stretching exercises which I must do every single day for my hamstrings, back, and achilles tendon. I haven't had a bout of PF in 15 years.
[ns03x03] (score 1, diepte 0) I've had plantar fasciitis for years and the Brooks Addiction Walker has been a game changer for me. Tons of arch support and actually last a long time with daily use. They’re not super flashy but the comfort is totally worth it!
[ns0b23p] (score 1, diepte 0) I wear Hoka Mach 6 now. When I developed PF I am pretty sure it was due to a knock off pair of Sauconys I inadvertently bought on Amazon. They were older model Kinvara but I think they were knockoffs because they looked slightly off from mine and the logos all peeled off and they fell apart really fast lol and gave me PF. I cured my PF in a few months by wearing the plastic boot to bed and stretching my legs religiously before and after running and reducing miles but I never stopped running. Really like the Mach 6, need a wide shoe.
[ns0ip3t] (score 1, diepte 0) I put SuperFeet insoles in my running shoes. My podiatrist also said to rotate 2 pairs of shoes, don’t wear the same pair on back to back days. The shoes need to dry out completely and the foam rebounds.
[ns16hfx] (score 1, diepte 0) I started using asics Gel Kayano for PF, along with the exercises I saw on YT. Got it fixed within a year.
[ns189z6] (score 1, diepte 0) I'd manage expectations, it's a tricky condition and what works for one person may not work for the next.
[ns316aq] (score 1, diepte 0) Hoka Bodi or OOFOS
[ns5iheg] (score 1, diepte 0) I have terrible feet and recently tried Vionic shoes and they are fantastic!  They are for people with bunions and plantar fasciitis
[ns77uyg] (score 1, diepte 0) I tried many different types of shoes, stretching, and foot exercises, and nothing really helped. After nearly a year of pain, I went to my PT, who did 10 ASTYM treatments, and that was a game-changer!

