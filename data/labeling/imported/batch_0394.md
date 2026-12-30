# Label-batch batch_0394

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
Schrijf het resultaat naar `batch_0394.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1txz33f, 1alxxmo, 1p8x93p).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1txz33f ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-06-05  SCORE: 6  REACTIES: 31
TITEL: chelsea boots for plantar fasciitis/heel pain
POST (source_id=post):
hello! i know this question has been posed before, but it seems like brand quality changes every few years, so i'm not sure how much to trust old posts. i'm a woman with plantar fasciitis/heel spurs, and i'm looking for good-looking, supportive, and high(ish)-quality black chelsea boots that i can wear pretty much all day in hilly suburban appalachia. i'd love boots i can take with me when i travel and explore new cities. i'm aiming to spend around $200, but will exceed that if i must. i'd like to not have to replace them for at least 3 years, but ideally, i'd hold onto them as long as possible. can be leather. 

i've heard that doc martens and blundstones have really gone downhill in the last decade, but what other brands can you recommend that seem to be making high-quality footwear *now*? 

thank you in advance!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oq0df4n] (score 5, diepte 0) Lems Chelsea Boot
[opzu7nx] (score 4, diepte 2 OP) not to be ungrateful for your advice but believe it or not, I have the stretching under control already
[opzww8e] (score 4, diepte 0) [orthofeet](https://www.orthofeet.com/) has a bunch of shoes for a variety of conditions. Not the most durable but pretty comfortable.
[opzmhdv] (score 3, diepte 0) Had similar issues with heel pain from being on my feet all day doing IT support calls. The plantar fasciitis is no joke when you're walking around office buildings all day

  
For that price range, I'd look into some of the newer brands that focus specifically on comfort - they've gotten way better at making supportive boots that don't look like orthopedic shoes. The key thing with plantar fasciitis is getting proper arch support and heel cushioning, so you might need to budget for some good insoles too even with quality boots

  
I ended up getting boots from a company that specializes in work comfort (won't name specific brands but look for ones that market to people who stand all day). Had them for about 2 years now and they're holding up great. The leather is still in good shape and the support hasn't broken down

  
One thing I learned - try them on later in the day when your feet are a bit swollen, that's when you'll know if they really fit properly. Also some brands run narrow which can make heel pain worse. Those hilly areas you mentioned will definitely test how good the support actually is
[opzn574] (score 2, diepte 1 OP) ah yes, i should edit my post to mention that i am prepared to also purchase insoles! thank you for your tips - i'll try looking into brands that target work boots. do you have any recs?
[opzrd02] (score 2, diepte 0) What helped me was a lot of stretching. That ligament that basically runs from your toes to your butt was tight and once that was stretched out my plantar fasciitis and occasional calf pain went away.
[opzsyfh] (score 2, diepte 0) My blundstones are kids’ and probably about 6 years old, but I swapped the insole for one I like better, and will probably replace it again soon
[opzuvzb] (score 2, diepte 0) Redback Easy Escape are worth a look. They’re cushy, supportive, and with a gel like feeling.
[oq0bjky] (score 2, diepte 1) Was going to post redback if it wasn’t here. Mine have held up well and much more easy on the feet than the blundstones. YMMV
[opzy9fr] (score 2, diepte 0) Your mileage may vary, but my first pair of Chelseas from Chaco (purchase around '21) were great when it came to my plantar fasciitis and every day restaurant wear and I wore them until my gait wore the heel unevenly. My second pair (purchased in the fall of '23) never seemed to break in, but I did remove the insoles and used them in a pair of Wolverine's Durashocks that I had to warranty because the sole was starting to separate and the replacement pair until the same thing happened. The Chaco insoles are now in a pair of Timberland Pros. I have a pretty strict three day shoe rotation since I bought the second pair of Chacos, so that's probably why I've gotten three plus years out of the insoles, but I imagine I will need to be replacing them soon.
[oq00ly4] (score 2, diepte 0) Ecco with inserts
[oq0m3dy] (score 2, diepte 0) Have you tried Ron White shoes? No, not the comedian. The Canadian shoemaker. I've got arch issues and those shoes are amazing. It was like an instant relief when I tried them on the first time. They're pricey but you can typically get them at Nordstrom Rack for much cheaper. 
But according to the podiatrist I went to, you have to get shoes that have a solid base/structure and don't bend too much. Nordstrom/Nordstrom Rack has filters you can search for like cushioning, arch support, orthotics, and etc.
[oq0995z] (score 1, diepte 2) My favorite inserts of all time are Superfeet. They're about $60 off Amazon, and I will never not recommend them to someone with PF. Mine was so bad I couldn't stand until I'd rolled my feet for 15 minutes. Superfeet "fixed" it for me.
[oq1bval] (score 1, diepte 3) I've been using superfeet insoles for over a decade now and they're excellent. If you have a fleet feet store in your area, they sell them there and their sales associates can help you find the right ones for your foot and arch type.
[opzsv6h] (score 1, diepte 1 OP) yeah, i do stretch already and have been to the podiatrist. i'm looking for shoes.
[opzzs0q] (score 1, diepte 1) I've really enjoyed my blundstones as someone with plantar fasciitis. They do start to hurt if you've been in them all day multiple days, so I'd recommend sizing up and getting cushioned/supportive insoles.
[oq000ul] (score 1, diepte 2) Also if you haven't asked on r/plantarfasciitis yet, definitely cross post! I've found their shoe recs to be very helpful.
[oq025a9] (score 1, diepte 3 OP) Thank you! I really should
[oq01tsh] (score 1, diepte 2 OP) I was going to get blundstones, but I've seen a number of people say that they've gone downhill in the last couple years and it made me nervous about spending $200+ on them! Mind if I ask how old yours are/when you got them?
[oq0526v] (score 1, diepte 3) I got mine as a Christmas gift 2 or 3 years ago and use them pretty regularly for both my work as a teacher and traveling in the fall and winter. They have held up to a LOT of walking and the soles still have a lot of life in them. I've kept them looking nice by cleaning them a couple of times per year and conditioning the leather. I've found the quality to be pretty good. I do know some folks complain because you can't really resole them easily, fwiw.
[oq0c2pr] (score 1, diepte 0) Try the Ariat lace up riding sneakers. Worked amazingly for me, 20 years and counting.
[oq0hfia] (score 1, diepte 0) I had the worst stabbing heel pains for several years as I cycled through thousands of dollars worth of shoes for work. I avoided Blundstones as they were cheaper than everything else I was trying, but then they came as a recommendation from someone else in the industry who was dealing with the same problem. Took a few weeks, but it slowly got better to the point now where heel pain is non-existent. I’m happy to buy them even if it means getting a new pair every year.
[oq0k7gm] (score 1, diepte 0) I wear red wing chelsea boots with a wedge sole and insoles.

They are resolable and way better built that docs martens and blundstones.

Not sure if they make a version for women though.

But for city walking while on vacation , I honestly just wear new balances or other squishy running shoes.  I usually average 25,000 steps on vacation, no way I would wear boots on vacation.
[oq0nj09] (score 1, diepte 0) I have suffered from plantar fasciitis for over a decade. The only shoes I can wear need to fit my custom or Orthofeet insoles. If the footbed doesn’t come out so can add my own they go right back. I also have better luck with shoes that lace,  blundstones and chelsea boots are fine for short walks, but that is it. The laces make them fit better, so less pain.  I have had very good luck with Vionic shoes, I can use their insoles rather than my custom orthotics.
[oq0w4jl] (score 1, diepte 0) Redback Whistler. They're made in Sydney and have a dressier sole than typical Redback boots.
[oq15lp4] (score 1, diepte 0) I would suggest looking at the rose anvil YouTube channel for Chelsea teardowns. You’ll see the construction go different brands and what’s in them etc. Watch a couple tear videos and you’ll start understanding what’s good and bad quickly. https://youtu.be/MuaPPTKwGLU?si=cQ\_tqDVe9MNamLOs

I  went down this rabbit hole in late 24 and tried a ton of Chelsea boots though not for every day wear. I found the fit was really difficult to get right. Some my heel was popping out a lot while others were tight and difficult to put on. Also, adding insoles was not forgiving as the design prevents a lot of vertical movement. So buy insoles before you start trying brands on. I dealt with PF for a long time because of time on concrete floors and for my flat feet I needed a really rigid arch support. Dr S has one 3/4 length type that fit this bill and they’ve lasted over ten years for me. They’re more like a rubber than foam.

For me, Ariat fit the best but the color was misrepresented online and way lighter in persons I wound up going with Keen. Dr Martens fit was slight off but I found them very comfortable.

I if I was searching again, I’d look at redwing, keen, danner, and redback and dig into construction, waterproofing and leather types. I’d avoid wolverine (stiff) and brunt (construction is cheap for the price. Over hyped)
[oq1rbtc] (score 1, diepte 0) I have a pair of Thursday boots (Legend model) that have been going strong 5 years. Also have a pair of Birkenstock boots, but they’re not as much my style. Both are great, and my feet don’t hurt the next day like they do when I wear my doc martens or rain boots. I also have Kuru brand sneakers and slides that I wear as slippers. I have my eye on their boots but haven’t tried them yet.
[oq2xfqe] (score 1, diepte 0) Many people report that using footwear that allows your toes to spread can help with PF and other foot ailments. "Supportive" shoes can actually make things worse as they do not allow this toe splay, and do not help to strengthen feet.  The website Anyas' Reviews has a lot more information on this topic. Here is her recommendations for chelsea boots: 

[https://anyasreviews.com/the-best-barefoot-chelsea-boots-wear-this-not-that/](https://anyasreviews.com/the-best-barefoot-chelsea-boots-wear-this-not-that/)
[oq6884a] (score 1, diepte 0) I have Red Backs...can confirm they are very cushiony and comfortable...I recall reading comments that they have helped people with plantar's fasciitis...but they are better made and with thicker leather than Blundstones, so they are  fairly supprtive

I have no actual evidence of helping but worth investigating
[oqbol24] (score 1, diepte 0) Frye, for sure
[opzxnon] (score 0, diepte 2) Please ask your podiatrist for recommendations for local shoe shops that deal with foot issues. It will save you pain, time and money by getting the right footwear from the beginning.
[opzts4x] (score -1, diepte 1) This. Stretch everyday- calf raise can be done easily at home. I use a 4”x3’ feet PVC pipe from HD or Lowe’s to roll butt & back.

=== THREAD 1alxxmo ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-02-08  SCORE: 4  REACTIES: 31
TITEL: Looking for Supportive Slippers
POST (source_id=post):
I was recently gifted a standing desk for my home office and standing gaming is great! Unfortunately, I do not like wearing my day time shoes in the house, and my slippers I currently own are either too warm or unsupportive to wear while standing for long periods.

Does anyone have any recommendations for slippers that aren't heavily lined and have good arch/heel support?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kpienct] (score 10, diepte 0) Haflinger slippers with the cork and the rubber sole are very supportive and seriously amazing. Not cheap, but mine have lasted for years.
[kphx1ae] (score 6, diepte 0) I’ve never liked outside shoes on inside the house either. Around a year ago, I started getting some heel pain and realized I need to wear something in the house. I bought a pair of crocs 🙈 They’re hideous but they work for my feet. I just bought whatever was on sale, I think $20usd. That being said, just buy whatever works for your feet (slides, sandals, slippers, etc) and just don’t wear them outside.
[kpifo1t] (score 5, diepte 1) +1 crocs for indoor. Never scuff anything and you can wash them! Number of times I’ve spilled coffee on it and I just rinse my crocs out 😂
[kpi6c8g] (score 3, diepte 0) I bought a dedicated pair of sneakers for indoors. Slippers, flip flops, or crocs used to be enough but not anymore. I've always had very high arches, and I assume they're flattening as I age because I need real support and any slippers I've tried that claim support really don't have it.
[kpj5yrq] (score 3, diepte 1) I just picked up a new pair of Halflinger Grizzly Wool Clogs yesterday. My third pair in about 10 years. Don't take that as knock on quality. Far from it. I work from home, and spend more time in my clogs than anything else. 365 days a year. More than my outside shoes. I'm happy to pay $150-ish bucks every 3-4 years. A good buy.
[kpmt4s7] (score 2, diepte 2) Thanks! I like yours, too!
[kpkpdnn] (score 2, diepte 1) I've had mine for close to ten years, with daily wear for six months of the year (they are not good in the summer, I'm in a hot climate). I recently had to put some glue on the soles, but they look and feel good as new. They have outlasted every pair of Birkenstocks I own.
[kpl9y91] (score 2, diepte 1) I’ve been wearing the wool Haflinger slippers without the cork and rubber sole (just soft bottom) for years and years, and they also have great arch support!
[kpilds2] (score 2, diepte 0) I use some Gecko Man slip-ons for this.
[kpirx8t] (score 2, diepte 0) Just buy a pair of supportive shoes\sneakers and only wear them in the house.  I have outside shoes and inside shoes as I'm always running around the house working on stuff etc.
[kpivpew] (score 2, diepte 0) Felt Birkenstock Bostons :)
[kpjqwmn] (score 2, diepte 0) They aren't slippers per se but if you wear them with socks they're warm- my Hoka flip flops are amazing especially after long runs
[kpmxi2o] (score 2, diepte 1) I just responded to OP about my Hoka slides. Two votes for Hoka comfort.
[kpiheig] (score 1, diepte 2) I did this recently but with freshly pulled espresso. It made me rethink having the version with the holes 🤣
[kpihu4y] (score 1, diepte 3) Omg nooooo. Did you get cute polka dot pattern burns on your foot tho hehehe
[kpi3y83] (score 1, diepte 0) https://theinsolestore.com/products/oofos-ooahh-slides
[kpivefv] (score 1, diepte 1) Flat feet are not an issue. Just make sure you stay moving.
[kpil3uj] (score 1, diepte 1) I love your user name 😁😂
[kpodpn8] (score 1, diepte 3) Thank you 😁  


It was automated and I just went with it...yours is very clever.
[kplahkn] (score 1, diepte 2) I also have foot issues and I can wear these all day long with no issues.
[kpladns] (score 1, diepte 2) Sounds like there are lots of good choices with this brand.
[kq0ml8y] (score 1, diepte 1) OP don’t scroll any further. This is the correct answer. 

Haflinger with cork soles. Ugly as sin (IMO), but they’re fantastic.
[kpil0o3] (score 1, diepte 0) Orthofeet, Vionic, Power Step and Bombas come up a lot in searches.

I'm trying to remember the brand that I read about years ago as 'the comfiest shoe' and can't think of it. If I do I will reply again. (Indoor/outdoor shoes and/or slippers.)

I don't like wearing outdoor shoes indoors either. I was brought up to remove shoes before entering the house.
[kpj5g44] (score 1, diepte 1 OP) like the "potato shoes"?
[kpiw0wa] (score 1, diepte 0) Crocs. And get a good pad to stand on.
[kpl0b43] (score 1, diepte 0) I went through this when I had to work from home. I tried all the best slippers and indoor only slip on sneakers. I finally bought  Stegmann clogs and they were a game changer. It took me a while to get used to them, but it's been 4 years and they are still holding up and very supportive.
[kpl4wyr] (score 1, diepte 0) Buy house-only shoes that feel good? Call them slippers if it makes you feel better 😉
[kpljvup] (score 1, diepte 0) I wear Birkenstocks in the house all the time - with socks in winter - comfortable and supportive
[kpm0br9] (score 1, diepte 0) I wear lined Crocs and they are comfiest slippers I have ever owned.
[kpm9kxb] (score 1, diepte 0) Subu!!! Japanese outdoor slippers that can be used inside. Otherwise keen howser 2. Howser 3 is garbage
[kpmxbtz] (score 1, diepte 0) I don't know how BIFL these are, but I recently ordered a pair of Hoka slides to wear around the house because we have saltillo tile (so, so hard to walk on). 

They are amazingly comfortable and less fugly than Crocs. My feet feel stronger wearing these.
[kpv21cl] (score 1, diepte 0) I recommend that you look for those marketed as indoor-outdoor, specifically.  They will have a hard sole, providing much more support. 
I really liked the Haflingers but found that they wore out too fast (2 yrs) because the wool would thin out in key wear spots (heel, big toe).  Went through 3 different pairs over the years and eventually gave up, which sucks because when they were new they were awesome. 
Switched to Olukai a few years ago, still going strong.  
Note 1: I just checked and what I have is "olukai mahana kilohana".  That particular model seems to have changed, as the current version no longer has a leather-reinforced heel. Appears to still be leather wrapped around the edge and toe box though.
Note 2: I work from home and wear indoor slippers every day, year-round.

=== THREAD 1p8x93p ===
SUBREDDIT: r/Residency
DATUM: 2025-11-28  SCORE: 105  REACTIES: 31
TITEL: Surgeons/procedural specialists: Do your back/legs/feet eventually get conditioned to standing and bending over all day?
POST (source_id=post):
Every time I’ve finished a surgical or procedural placement/block, my lower back, legs, and feet are always killing me. Is this just something that surgeons learn to live with, or do they become conditioned to it (i.e. do most surgeons end the day with their feet/back/legs killing them, or do they feel fine eventually)?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nr870kk] (score 280, diepte 0) If you are bending over to do a procedure, you are doing the procedure incorrectly. You have neither appropriately positioned the patient nor yourself.
[nr8d3qd] (score 128, diepte 1) Correction, only as an attending. As a trainee you’ll have to learn to bend over and pretend to like it 😉
[nr88jok] (score 118, diepte 0) You get used to it. It takes a surprisingly long time though. For me it took at least 5-6 months. 

I had an ortho trauma attending on my sub-I who saw my clogs and compression socks and went: “yeah I used to wear all those too, but then my feet stop being little bitches and now I wear what I want to now” while pointing to his vans.
[nr8jbby] (score 88, diepte 1) I’m a gastroenterologist and I’ve had nurses and techs try and set up the room in ICU cases where I’m having to crane my neck behind myself to see the screen. I get that it’s a 15 minute case. But I have to do this 10’s of thousands of times over my life. I’m not risking my body cause you’re too lazy to push a screen across the room.
[nr8889e] (score 44, diepte 0) Yep, you totally get accustomed to it. For reference I do surgery and angio work, so we can add some lead haha. 


That said, there are steps one can take to help. Compression socks, good shoes, mindful posture, bed/patient positioning, and weight training all help.
[nr89cmi] (score 34, diepte 0) I'm just a simple emergency physician, but I've been exclusively standing at work for at least five or six years now, and it's fantastic. No discomfort at work (i do eights), and it vastly reduced back pain on the weekend.
[nr8awkr] (score 29, diepte 1) This exactly. If your back is killing you, the table height or patient positioning is off. Good ergonomics prevents all that pain.
[nr87khz] (score 23, diepte 1 OP) I don’t even think it’s necessarily just the bending over that bothers me. Just standing for hours leaves my feet/legs/lower back aching. I’m not actually a surgeon, btw - just rotating through IV cardiology and GI as an IM resident in my country. And I remember feeling this way doing surgery in med school, too.
[nr8cupn] (score 22, diepte 0) Getting to the gym and working on your posterior chain muscles helps as well.
[nr8nvhb] (score 17, diepte 2) get compressive socks
[nr9gr0t] (score 9, diepte 1) Work dat ass and glutes
[nr8nrvv] (score 7, diepte 0) you need to learn ergonomics. i've learned that i can now space out for hours at a time from being in procedures where i am not doing or seeing anything, so that's a new skill
[nr8z9nj] (score 6, diepte 0) Sounds like you need to workout 😂 I remember in residency if I had an ICU rotation or something where I didn’t operate for a while, my lower back would feel sore after a long day. But it was usually gone after a few days back. Posture is huge and good shoes
[nrap1u2] (score 6, diepte 0) I knew a neurosurgeon who only had one good leg. The other leg was there but it couldn’t do much. (I didn’t know the cause.)

It was amazing because he could stand so solidly on that one leg for their marathon surgeries
[nr89w6m] (score 5, diepte 0) IV cardiology. Comfortable shoes, mat, and now I have custom fitted orthotics. Forget the old man insults whatever works. In the gym I alway work my back as well.
[nraefrn] (score 5, diepte 0) I stand all day. As a resident it killed me. As an attending it does not. I suspect it is because as a resident I had to take the shit position - bend or lean to retract etc.

But now I am super focused on having all the screens and patient positions so I am standing straight up, head straight forward.
[nrbpy44] (score 4, diepte 2) As a former warehouse worker this is hilarious to me
[nr8vanz] (score 4, diepte 0) Yes and no. I now have plantar fasciitis that travels from one foot to the other and it's really killing my vibe. Started all of a sudden and won't go away. Sad.
[nrgmyhj] (score 3, diepte 3) And better shoes
[nr8pglv] (score 3, diepte 0) ER doc-I try to set everything up so I’m not bending or twisting at all
[nrgmzu5] (score 2, diepte 2) You need better shoes and core strength
[nrgn64b] (score 2, diepte 1) Don’t forget the abs or core to protect your lower back.
[nr86c93] (score 1, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[nrgmvks] (score 1, diepte 2) Nah, as an attending you sometimes have to bend over and take it from hospital admin
[nzelatt] (score 1, diepte 1) while pointing to his vans is actually so hilarious
[nr8fp8x] (score 1, diepte 0) My feet hurt. But they have always hurt so it's nothing new.
[nr8hgnw] (score 1, diepte 0) Most of my days end with the pain you're describing 😂 you get accustomed to pain and fatigue, but you're body never gets used to the demands
[nr8v4up] (score 1, diepte 0) Compression stockings/knee high socks + good shoes (I use sticky brand) have done wonders for foot comfort
[nr90ltw] (score 1, diepte 0) yes, you adapt but it never goes away completely.
[nrapcjk] (score 1, diepte 0) They probably should wear pressure stockings and get screened for PAD
[nrcqytr] (score 1, diepte 0) Kind of, yes. But why bend over, just reposition the patient.
[nr8c2bp] (score -2, diepte 0) When my legs get tired from standing, I lower my standing desk and sit on my Herman miller chair. My back is glad I chose rads.

