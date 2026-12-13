# Label-batch batch_0277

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
Schrijf het resultaat naar `batch_0277.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1ho31ab, 14jtkkz, t2y2ku, 1ql9d2z).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ho31ab ===
SUBREDDIT: r/Supplements
DATUM: 2024-12-28  SCORE: 1  REACTIES: 12
TITEL: What in my stack could be causing acne?
POST (source_id=post):
Hey everyone,

I’ve never really struggled with acne—just the occasional zit here and there. But since this summer, I’ve been noticing small bumps popping up on my cheeks. I feel like it might be tied to a supplement I’m taking, but I can’t figure out which one.

Here’s a bit about my lifestyle:

• **Sleep:** 7–8 hours most nights

• **Exercise:** Almost daily

• **Diet:** Healthy and balanced

• **Habits:** I drink and smoke on weekends, but that’s never caused acne for me before.

Now, here’s my current supplement stack:

**Daily Supplements**

1. **Multivitamin** (Multi Men Body & Fit)

• Vitamin A: 800 µg (100% RDI)

• Vitamin B Complex (1, 2, 3, 5, 6, 12): \~300% RDI

• Vitamin C: 200 mg (250% RDI)

• Vitamin D3: 20 µg (400% RDI)

• Vitamin E: 20 mg (167% RDI)

• Vitamin K2: 37.5 µg (50% RDI)

• Biotin: 80 µg (160% RDI)

• Folic Acid: 200 µg (100% RDI)

• Minerals: Zinc (10mg), Magnesium(56mg), Copper, Selenium, etc.

2. **Other Daily Supplements**

• Taurine: 2 g

• Electrolyte powder

• Astaxanthin: 12–24 mg

• Magnesium (biglycinate): 375 mg

• Omega-3 + Vit D3 (25 µg D3)

• Zinc (25 mg) + Copper (2 mg)

• Black Maca: 4000 mg

• Citrulline

• Beta-alanine

• Glycine: 3 g

• Inositol: 1 g

• Creatine

**Occasionally Taken**

• B12: 1000 µg

• NAC

• L-theanine

• Caffeine

• Ashwagandha

• Rhodiola

\- Vit C

I’m wondering if any of these supplements (or a combination) could be triggering the acne.

If you’ve had a similar experience or have any insights, I’d really appreciate your thoughts!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m46cm7g] (score 4, diepte 0) How old are you?  Maybe black maca? It increases androgen levels which can easily increase acne.
[m46cvtg] (score 3, diepte 1 OP) 26, pausing maca for now to test
[m46lf9e] (score 2, diepte 0) I get acne from b12 and Biotin. Often on my chin and lower cheeks.
[m46tx1n] (score 2, diepte 0) Ashwagandha and B12
[m47asuc] (score 2, diepte 0) Biotin is notorious for causing acne.
[m46bhjk] (score 1, diepte 0) Rules of r/supplements 

1.
Do Not Suggest Prescription Drugs
Posts & Comments
Reported as: Do Not Suggest Prescription Drugs
Prescription drugs are not Supplements; do not recommend prescription medication. 
Sensible/Suggest talking to DR. can be allowable etc
                  

2.
Dangerous Grey Area Substance
Posts & Comments
Reported as: Dangerous Grey Area Substance
Potentially dangerous grey area substances can not be recommended.


3.
Be Polite
Posts & Comments
Reported as: Rude/Personal Attacks
You shouldn't ever be personally attacking another user in this subreddit.


4.
No Advertisements
Posts & Comments
Reported as: Advertisement. No selling / buying / trading posts
No advertisements. No selling/trading posts between users.”


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Supplements) if you have any questions or concerns.*
[m46jpye] (score 1, diepte 2) Keep us posted if that worked. May help others.
[p5g3oux] (score 1, diepte 2) Any update 😅
[m46i0t5] (score 1, diepte 0) Don't eat sugar.
[m46jcqm] (score 1, diepte 1 OP) I never eat sugar apart from natural ones in fruit my guy.

I've also never experienced acne before when I did eat more sweets and stuff.
[m46zjof] (score 1, diepte 0) Most likely it's your multivitamin, B12, or Maca.

Biotin and B12 are known to cause acne and Maca broke me out too.
[m47jecf] (score 1, diepte 0) I got horrible acne from magnesium. I was taking glycinate,but worth mentioning.
[m4mbf7q] (score 1, diepte 0) Biotin could be contributing
[m6m2gr8] (score 1, diepte 0) First off, you don’t need to be taking 20+ supplements. A few of these aren’t even supposed to be taken with each other so that could be contributing to your acne or any other health problems you might be experiencing after taking all of these. Keep it simple.
[nf5brfg] (score 1, diepte 0) Biotin and maca

=== THREAD 14jtkkz ===
SUBREDDIT: r/Disneyland
DATUM: 2023-06-26  SCORE: 566  REACTIES: 1022
TITEL: Anyone go to Disney and NOT have killer feet pain at the end of the day? If so- PLEASE share brand and style of shoe you wore haha
POST (source_id=post):
If they are shoes that are still made and haven't had any update since you got them (I used to have Adidas with this nice squishy foam inside, but they don't make them that way anymore).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jpn3gfa] (score 768, diepte 0) One thing that really helps me is to switch shoes partway through the day. Just different pressure points on the feet instead of wearing at the same spots all day.
[jpn9dpr] (score 400, diepte 0) It’s not just the shoes, it’s also being used to “time on feet”. Good shoes help, of course, but you can’t go from sitting 90% of the day to walking 10-15 miles and not expect some pain.
[jpn4rta] (score 177, diepte 0) Another Hoka vote here! I wear the Mach 5s (but have been wanting to try the Bondi or Clifton).

I struggle with plantar fasciitis, and these are the only shoes that get me through a park day with no pain.
[jpn3tmg] (score 168, diepte 0) Ultraboosts. I wear these when I go to massive 3 day music festivals. At the end of each day I don’t have feet pain just normal wear and tear strain from dancing and walking for 12 hours.

A close second from me is Nike roshe. Just personal pref not saying these are the best, but these are the best that have been working for me for years
[jpn718q] (score 137, diepte 1 OP) Genius
[jpnj7q6] (score 85, diepte 1) Yeah imo if you’re getting foot pain from walking around for a few hours you should probably try to incorporate more walking in your commute and more standing while working if your career permits it
[jpn7531] (score 81, diepte 0) i wore crocs with thick socks and didn’t get foot pain despite 10 days in the parks… but i work at starbucks so it could be due to me being on my feet every single day
[jpnu6u1] (score 81, diepte 2) I am a hairstylist so I’m on my feet all day at work in heels and I’m a runner… and my feet still hurt after I’ve walked around disney all day. Its a shoe thing and standing around on concrete.
[jpn89k0] (score 75, diepte 1) This is a pro tip, especially for multi-day trips or if you take breaks at a nearby hotel halfway through the day. Change em up!
[jpn44fp] (score 64, diepte 0) Hoka shoes have gotten me through a couple hundred miles of park walking. They’re worth every every penny.
[jpn8okv] (score 63, diepte 1) Same, I wore my addidas walking shoes with gel inserts and in the evening switched to my new nike slides that have more cushioning than the shoes and it felt so good to wear them.   I was there from 7.30 to midnight besides a couple hours 3-5.
[jpnqo38] (score 58, diepte 2) It’s not from the walking though. It’s from the standing in line
[jpn8rcu] (score 51, diepte 1 OP) Damn, a lot of Hoka shoutouts. First I've ever even heard of the brand. Checking them out now. Thanks!
[jpo043g] (score 49, diepte 2) Filled cooler with ice and soaked my dogs after each day. Was magical!
[jpnvzvi] (score 49, diepte 3) It is both. It’s time standing. 

They’re totally right—most people get <1-3hrs total standing time in their daily life, then they go stand 9-12 hours in a single day and are shocked that it hurts. 

Nice shoes and changing shoes can help, but the easiest way to really fix it is to be on your feet more. When I was coaching 4-5 hours a day on top of my job, or when my job was working on concrete 8-12 hours each day, Disneyland never caused pain regardless of what I wore. When I worked desk jobs, it hurts like crazy.
[jpn4sog] (score 38, diepte 0) Tevas all the way. My feet literally never hurt.
[jpnb43v] (score 38, diepte 0) Yes, but the reason I don't have foot pain isn't shoe specific, it's more about building up tolerance. The first time I went to Disneyland as an adult, both my feet and legs were hurting by the end of the day. Since then I have taken up hiking and will do an 8-10 mile hike almost every weekend. Since then, my feet and legs are just fine doing 30k steps in a day at Disneyland. 
Switching up your shoes is a good strategy, but I think  if you can, trying to walk more in preparation of a Disney trip would be more helpful. 
I wear Xero Shoes, as I find minimalist shoes help my feet not feel as squished.
[jpnac5k] (score 34, diepte 2) btw, the Disney 100 Ultraboosts are on sale right now:

Men's: [https://www.adidas.com/us/ultraboost-1.0-x-disney-100-shoes/HQ6438.html](https://www.adidas.com/us/ultraboost-1.0-x-disney-100-shoes/HQ6438.html)

Women's: [https://www.adidas.com/us/ultraboost-1.0-x-disney-100-shoes/HQ6430.html](https://www.adidas.com/us/ultraboost-1.0-x-disney-100-shoes/HQ6430.html)
[jpnb199] (score 32, diepte 2) The soles on the Bondi are probably 2” thick. Very comfortable for putting in 20,000 steps per day when you average 5,000 at home. Get orthotics for about $75 and your feet will be happier due to the arch support. 

I’m old and chunky so I also took Tylenol and Motrin with me into the parks. That helped as well.
[jpn7wtl] (score 31, diepte 1 OP) Looking at them on Amazon now and there is even a review about someone wearing them to Disneyworld for a few days and being in less pain than the rest of her group haha
[jpn5izd] (score 31, diepte 0) Brooks!
[jpn3pzy] (score 30, diepte 0) There was a thread on this a couple weeks ago and most people said you are just going to deal with foot pain. Very few had recommendations on what they wore and said they had no pain. Some mentioned switching shoes part way through the day.
[jpndyhj] (score 27, diepte 2) To add- put your feet up ⬆️ 
Also, a hammer type of massager is awesome. Take 2 motrin.
[jpn5vrw] (score 25, diepte 1) Ding ding ding! This helps so much!
[jpoq7wv] (score 23, diepte 3) Did the same thing but with just shopping bags. Took my souvenier bags down to the ice machine and filled em up, wore them like a foot mask for a bit.
[jpnbu88] (score 21, diepte 2) Usually I just take a break around (or a little after) mid-day and switch then, really it could be any time and I usually only switch once per day. It just changes the pressure on your feet which helps. Now my legs are a different story they still hurt from standing lol, but I avoid blisters and too much feet pain at least 

(you could store the shoes at your hotel room, car, or a locker)
[jpn5fzi] (score 20, diepte 0) Hoka Bondi
[jpn5o3d] (score 20, diepte 0) Allbirds, I've done multiple days in a row in them, on my feet all day, and no pain
[jpn5qhy] (score 20, diepte 0) Hokas and Vionics, trade out throughout the day. But the best thing that I did was spend 7days in Disneyworld towards the end of my half marathon training. My back-up Hokas were comfortably broken in and my body was used to the strain of being on my feet for long periods of time. I'm also a teacher who stands all day anyway. 
Long story short, break in your shoes and start training!

Also, if you want the best shoes for YOUR feet, go to an athletic store and have them map your feet.
[jpnbko9] (score 19, diepte 1 OP) You're at least the third person to say they wore crocs, so you guys might be onto something.
[jpn5dla] (score 16, diepte 0) Hoka bondi 8
[jpn74hj] (score 16, diepte 0) If you’re not used to standing on your feet for an extended period of time there isn’t some magic shoe that will solve the problem of sore feet. 

Definitely a solid bottom shoe with good arch support is key. 

I find that the more cushion the shoe has the less support you actually have and at the end of the day your feet will be more tired than with having solid supporting shoes.
[jpnpuvj] (score 15, diepte 2) I also did Crocs all day each day of my last trip. Crocs and socks to avoid blisters. Merino wool socks are great for moisture wicking and keeping cool.
[jpp3dvz] (score 14, diepte 3) Ok, Kevin!
[jpn66gc] (score 14, diepte 0) On Cloud wore the same ones on multiple days. Didn't even have to break them in. Bought them a few weeks before our trip.
[jpni6bh] (score 13, diepte 1) And switch socks! And, if it's very hot, I like to switch between sneakers and sandals (ones that are still very supportive!) to give my feet a little air.
[jpnu6jl] (score 13, diepte 1) Yep working retail in the past and jogging really helped me to not be so tired on my feet all day. Jogging I recommend, retail not so much!
[jpn7igh] (score 12, diepte 1) I'm also a Hoka fan. I'm on my feet all day at work walking several miles a day easy. Hokas made a world of difference. They take a bit of getting used to because they are so cushiony, but my feet and back have far less pain now.

At the park, they're great as well.
[jpn5ruh] (score 12, diepte 0) New Balances haven’t let me down yet. I have this pair. [New Balance Fresh Foam Roavs](https://www.newbalance.com/fresh-foam-roav/)
[jpnzglj] (score 12, diepte 4) I literally despised crocs for years. They are the ugliest thing to exist.
I now want 10 pairs 😐
[jpn978u] (score 12, diepte 0) It’s actually fatigue that ur not used to.

It’s not the shoes, but the stamina

I suggest going to a local state park or a hilly area near u and hike for a couple of hours.  Go a few weeks before ur trip during the weekends

It’s going to help u
[jpnih83] (score 11, diepte 1) I change daily instead of midday. 

Midday is probably better but it’s one (two) more thing to carry :)
[jpnkt0x] (score 11, diepte 1) I always pack an extra set of shoes usually cause when I get wet on Splash Mountain (RIP) it’s nice to not walk around in squishy shoes for the 2nd half.
[jpnc3n8] (score 11, diepte 1) I think that's the thing. Doesn't matter what type of shoes I wear (flip flops, minimalists, nice thick Ultraboosts), my feet kill me just from standing all day in line.

Either train and get used to it, but if you can, switching shoes halfway through the day is probably an effective strategy.
[jpo8eqg] (score 11, diepte 4) Go to your local running store and have them help you pick a shoe. There are all sorts for different feet and how you stand. Bought my Brooks before we went to Disneyland and was fine after 12 hours of being in the park. There are Hokas, brooks, ONs, and many more so the running store is better than buying online or at an Acadmey because they will tailor your shoe buying to the right set of shoes for your feet.
[jpn7oy5] (score 11, diepte 0) I swear by crocs. I can wear them on water rides, slide them off on Soarin’, wear them with or without socks, feet never hurt.

However! I saw on TT podiatrists aren’t fans of crocs, Nikes, vans, converse (all the shoes I wear). So I’d take the professional advice and go Hokas, which I see recommended most by them.
[jpnhg6g] (score 10, diepte 2) Another vote for Hoka - they have changed my relationship with the ground and I love it now. Get custom molded orthotics for the ultimate upgrade.

ETA: their website has a nice quiz that helped me choose a pair that was perfect for me. I got the Stinson 6.
[jpn4yu6] (score 10, diepte 0) No lie, sketchers slip ins.
[jpnaqv5] (score 9, diepte 1) how often do you switch?
[jpnfb4y] (score 9, diepte 1) Ultraboosts are the most comfortable shoe ive ever owned, ill never not own a pair again
[jpndz0e] (score 9, diepte 1) We just did 3 days in Hoka’s (mine are Mach 5, my husband has the Bondi) and even with a mid-foot fusion and additional ankle arthritis my feet were great.  Obviously some soreness by the end of a long day, but right back to painless within an hour of getting back.
[jpn6woy] (score 9, diepte 0) Tevas, specifically their OG universal sandals or their Hurricane XLT2 sandals.

My legs have been sore as hell but my feet never hurt. And I’m a rope drop to close person.
[jpnq0lu] (score 9, diepte 3 OP) This thread has hyped up crocs so much for me, i think imma have to go get a pair just for everyday use at least to see whats up haha
[jpopta4] (score 9, diepte 1) Yeah I go to theme parks at least once a week, was in marching band every year of high school, and work a part time job that requires me to be on my feet on average 8 hours a day... My feet are just numb at this point idc anymore
[jpoo8m4] (score 8, diepte 3) I am a Hoka diehard - I love their sneakers and I love the recovery slides. I think they also have a flip flop version. Before I found Hoka I had vionics and they were also okay, definitely a step up from your average flip flop.
[jpniyxn] (score 8, diepte 1) This works pretty well, I also recommend getting fitted for shoes at a running store.
[jpnzmn7] (score 8, diepte 3) Did he break them in first?
[jpnebm4] (score 8, diepte 2) I wear the Adrenalines by Brooks in wide a 1/2 size up from my usual size and have little to no pain. By the end of the night I was still ready for more. Miracle shoe for me!
[jpn7np7] (score 8, diepte 0) I have wide feet and switch between Sanuks/Crocs/Hokas/wide Converse. I also apply HydroSeal bandaids to my usual rub spots/problem toes and bring a box along in case I need to reapply. Told myself if I ever see anyone limping around I’d offer them one those hydrocolloid bandaids because they really have been a lifesaver.
[jpnd8u6] (score 8, diepte 0) Practice walking and hiking.
[jpocm28] (score 7, diepte 2) Can confirm. Hoka bondi and I’m fat af and wasn’t even phased. Bring crocs for the swap if you want. I can do all day in those too but the standing in line was nicer on Hoka
[jpn5fyv] (score 7, diepte 0) Honestly, I used some $12 running shoes with memory foam from Walmart and they worked great! First time I went I took vans and my feet were killing me so when I went again recently decided i’d try them out and they were great
[jpn72rt] (score 7, diepte 1) Please don’t perpetuate this myth, while it appears you cut the line you don’t. If the line is not fully accessible then you’re given a return time that is equivalent to the current line wait time. When you return you are then routed to the fully accessible line but you didn’t save any time. The key is equal not privileged access.
[jpn7bme] (score 7, diepte 0) I don’t feel any foot pain at the end of the day but I also exercise daily and I’m pretty physically fit. Before exercise was a regular part of my life and I was fully sedentary, my feet would always be killing me by the end of the day on Disney trips. 

My suggestion is to get used to getting your steps in daily in preparation to get your body used to standing for a long time. I aim for 10,000 steps a day. I also wear lightweight Nike Air Zoom Pegasus running shoes when I go to Disney and I find them pretty supportive. Whatever shoes you wear, make sure they’re broken in and well tested before you wear them to the park. Cushioned socks also really help.
[jpnanby] (score 7, diepte 0) Without knowing what exact part of your feet are hurting I’ll go ahead and make a broad recommendation Your best bet is to look to running shoes that are meant for either long runs or recovery, easy paced, runs; shoes with a lot of responsive foam. Something such as the Adidas ultraboost, Nike invincible, Brooks Glycerin, etc. you’re going to want to look for shoes that are breathable and have a wide enough midsole to support your foot, or have knitted uppers that have some stretch to them (something like the ultraboost or something found on Nike’s vaporfly)

I see a significant amount of people walking around in the nike half and full marathon shoe the Vaporfly and while the foam that on the shoe, ZoomX, is extremely responsive and cushioning, what people don’t account for is that modern marathon shoes often have a carbon fiber or nylon plate between the footbed and the midsole. This changes your walking/running mechanics and adds stress to your calves. So while your feet may thank you your calves will be working overtime.
[jppvuxg] (score 6, diepte 3) oofos, recommend them all day!
[jpnbxg8] (score 6, diepte 3) $257 in Canada blegh
[jpncm7v] (score 6, diepte 1) Came here to post these shoes!! Pregnancy destroyed my feet, constant pain even 14 months postpartum and these are the only shoes I can wear and walk at the end of the day.
[jpn3z33] (score 6, diepte 0) Adidas cloudfoam? I still swear by them. I’m on my feet all day for work and they are a dream. And the only shoes I’ve ever owned not to give me blisters after a +20k park day.
[jpn8ijs] (score 6, diepte 1 OP) Your the second person to mention this one and I had never even heard of this brand. Any particular style that you wear?
[jpnlccs] (score 6, diepte 2) YMMV My husband thought his Hokas were a good idea for Disney World. He was in severe foot, ankle, knee, and back pain with a few really bad blisters after the second day. When he got home and started talking to people about it, he found several others with a similar experience with Hokas, including a running shoe store employee.
[jpnbcm2] (score 6, diepte 2) I wear the Teva Original Universals and my feet have never felt so good after a day at the park. And then compression socks back at the hotel.
[jpnh5ko] (score 6, diepte 1) I also use the allbirds tree dasher 2. Very comfy and they are not an eyesore
[jpn9rpj] (score 6, diepte 1 OP) I can tell who the experts are on here lol
[jpq0v0h] (score 6, diepte 1) Yes! A few years ago I went to Disneyland and after the first day, I couldn't make it even halfway through days 2 and 3 before I had to take constant breaks to keep them from hurting too much.

Then, my wife and I started going to the gym, maybe just 20-30 minutes a day of light cardio on the ellipticals.

A couple years after the Disneyland trip, we decided to take a vacation to Disney World, and I barely had any trouble doing 5 full days of walking.
[jpndhnf] (score 6, diepte 0) Vans 🤷🏻‍♀️
[jpoun3v] (score 5, diepte 3) Vionics are good if you just need support. I also need a lot of cushioning, so I'm big on Hokas. I have the recovery slides and love them but I think they also make a flip flop version.
[jpnifbw] (score 5, diepte 1) This for sure. At the very least bring two or three pairs of shoes and alternate between them. Helps your feet feel far less achy at the end of the day.
[jpnzixj] (score 5, diepte 1) Yes, or at least rotating shoes every other day at minimum.
[jpp9245] (score 5, diepte 1) Tried it and it didn’t help. Having my left shoe on my right foot and vice versa was horrible /s
(968 reacties met lagere score weggelaten)

=== THREAD t2y2ku ===
SUBREDDIT: r/Disneyland
DATUM: 2022-02-27  SCORE: 2894  REACTIES: 575
TITEL: This may be an unpopular opinion, but I wish these pin traders wouldn’t take up an entire bench like this. There aren’t many places to sit and rest your feet whenever they come out to trade.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hyp0i0p] (score 635, diepte 0) I feel like after all this time they would’ve come up with designated pin trading areas?
[hyp4cc0] (score 469, diepte 0) I sat there for an hour on my last trip and saw these traders selling pins and trading obvious fakes to little kids and tourists. I wish Disneyland would kick them out or monitor them at all times.
[hyp7srt] (score 397, diepte 1) They tried. Pin Traders don't all get along.
[hyp711u] (score 277, diepte 1) I have seen some first hand who would tell kids “if you want this pin, then go into that pin trading store and buy ‘such and such’ pin set and I’ll trade you.” They would usually be a limited edition or AP pin set. It’s disgraceful….especially when you see that same person the next day working as a cast member. 

I will say that there are some pin traders who are whole hearted and will treat kids with respect. All the pins they have are solely for kids to be able to trade, trade pin for pin and will be honest if the pin that the kid is wanting to give up is a special one that they should keep.
[hyp14m6] (score 256, diepte 0) Ah yes, turning disneyland into a swapmeet
[hyp7f6m] (score 253, diepte 0) This is the kind of Disney adult I find very odd. Not the cosplayers, or the bounders or the rope-drop enthusiasts, or any other kind. It's the oddly predatory pin trading poachers and popcorn bucket resellers. They're just weird, man.
[hyozxp7] (score 238, diepte 0) Yea, seems pretty rude to take the whole bench
[hyp1ovu] (score 229, diepte 0) Pin trading is supposed to be a fun way to meet and make connections with people around the park.  
All this is doing is making traders look bad and rude to the average park goer.
[hyp3hhm] (score 218, diepte 2) They got kicked off picnic tables. 
As an ex-CM who was in the Tomorrowland shops (LGM was a pin store back in the day) we would have people set up at the area outside our shop. 
Had to call security more than once when we got told they were actually selling stuff or doing shitty trades or having people mule the new releases.
[hyp4f78] (score 203, diepte 3) Maybe pin trading should be banned in the parks altogether then?
[hypdtiu] (score 188, diepte 4) Maybe just limit it to a “standard” lanyard of pins per person. Fill that lanyard as much as you want, but that’s all you can bring in. Security could easily turn away people with binders full.
[hyp0ru4] (score 173, diepte 0) I don't care if it is an unpopular opinion.  That's rude and selfish and people who do it should be publicly called out for it.
[hypdta4] (score 166, diepte 2) Someone literally did that to me. I had one more pin in my collection. And some dick wanted me to go buy them a limited edition Alice in Wonderland pin. Later that day, I found someone else (another pin trader) who literally took a pin from me they already had and gave me the finishing pin for my set. I’d say that was a rare moment though. A lot of these people are greedy imo. But there are gems.
[hyp0qzd] (score 135, diepte 1 OP) I read in the past they’d use picnic tables to trade, which I think is a better idea.
[hyq1wjk] (score 124, diepte 3) Ok, now I want a deep dive documentary on the seedy underbelly of the pin trading world.
[hyp6e7r] (score 120, diepte 0) I used to be really into pin trading but the hardcore scalpers really turned me off of it. I’m not sure why this person didn’t just use the tables at Zocalo though. That’s where they used to go and it was fine bc that restaurant is never full and it keeps them out of the way of people walking past.
[hyp11ls] (score 118, diepte 1) Seriously, it’s rude and entitled. So they’re allowed to trade and possibly even sell pins and take up the entire bench, while everyone else just has to find another place to sit?
[hypkb17] (score 110, diepte 1) Disneyland should kick them out. We don’t pay top dollar to visit a park with people selling like it’s a flea market
[hypni2l] (score 107, diepte 3) I could understand bringing that many with if they're kept in binders/etc. but laying them all out like that, taking up so much space, they're a vendor at that point.  I wouldn't trade with them even if they had something I wanted.
[hyqduay] (score 106, diepte 3) Only had 1 experience with them back in 2017 (last trip to the park).

My son (2) and I evidently sat at 'her' table at the Plaza Inn while we were eating dinner.  She got really worked up and mad that we wouldnt move tables. I refused to interact with her, and Security eventually intervened when she really started screaming. We never saw her again and were given a handful of ride passes.

It was a good learning experience for my son.
[hypmzx6] (score 96, diepte 1) I've got to be honest I've never even seen a pin trader.  I've seen people do some personal trades, the way they're intended, never anything close to the picture though.
[hyp7qld] (score 92, diepte 0) Fuck these assholes. My kids were really into pin trading and a cast member told us they were having a pin trading event at that hotel in California Adventure. We went over. It’s nothing but creepy ass old people trying to swindle children out of their pins. It was like getting attacked by a group of vultures.
[hyp6e53] (score 86, diepte 0) Why not have all pin trading happen outside the parks? Like between CA and Disneyland entrance? That way it's still "on property" but not monopolizing benches for park goers. This seems so tacky to me.
[hypk7q6] (score 85, diepte 3) scam at work - should not be allowed inside the park at all
[hyq21sp] (score 84, diepte 5) *Selling* the pins makes them $5m.  Randos taking up benches ripping off little kids makes them $0.
[hyscp3v] (score 83, diepte 3) I've got some. My introduction to pin trading was an old man who threw the BIGGEST fit I ever saw, over some little kids trading multiple pins. I don't know the etiquette (nor do I truly care), but everyone was waiting in line to trade pins at this place in frontier land and this family that had 3 kids were in front of this old man and his wife. The kids traded their pin for something else up there and then they traded more pins for more up there. The old man shouted at them "YOU DON'T DO THAT, ITS ONE PIN PER PERSON". He went on a tirade for about 2 minutes huffing and puffing and getting more vulgar and  the mom that was with her kids was like  "You need to grow up, they are just kids" and I haven't seen security called before in the park but they asked the guy to step outside the line and calm down because he was threatening to physically take their pins from them that they "weren't allowed to get". 

I can understand it sucks when there are rules in place and someone flippantly disregards them but literally these were like kids younger than 7 getting yelled at for trying to have fun with something they were likely experiencing the first time.

I must add that after I saw this elderly man throw a fit I was like "Wait how cool are these pins?" and I have been collecting them since lol. Not gonna fight a kid over a pin I really want though.
[hyqpsvg] (score 70, diepte 2) They sound like antiques dealers
[hyp5nju] (score 69, diepte 1) My kids love trading pins, it makes me sick that some of these traders try and trick kids or naive adults into making bad trades, and selling pins.
[hyphxnb] (score 67, diepte 2) I always speed walk to Indiana Jones to get there before the ride breaks down lol
[hyp37im] (score 65, diepte 1) Like maybe a bench at a public park or something??? 

Inside the park should be a no-no
[hyryfnz] (score 64, diepte 2) Do you have more information on this? I live for vicarious drama.
[hyp90mf] (score 63, diepte 0) What makes me even more mad is when people buy a bunch of scrapper pins and then get genuine pins by trading them. Some people don't even know about it and end up getting inferior quality pins.
[hyp8mfg] (score 60, diepte 0) I'm surprised disney allows this at all
[hyp3ptk] (score 58, diepte 2) They aren't permitted to sell them. However, many people will go into the pin store and buy something to trade with them. These displays draw in guests, especially kids, who see shiny things and then learn about trading and want to take part. Considering the overall lack of seating in the park, I don't think Disney cares too much. Money > comfort.
[hyqerpb] (score 58, diepte 4) He looks like a vendor at a flea market. Why doesn't security move them along?
[hyp3kzi] (score 57, diepte 1) Borderline “hoarding”
[hyp8dtz] (score 56, diepte 0) Remember when Disney used to actually crack down on these people because trading with them was a negative experience for the guests who were actually buying LE pins from Disney to trade?
[hyp3tpy] (score 54, diepte 1) Thats a yahoo!
[hyppc8y] (score 54, diepte 1) Agreed. I love pin trading and it’s really fun to trade with others in the park so I don’t think they need to get rid of everything, but there should be some kind of limit like you can only display one pin binder per person or something. And these specific people 100% knowingly trade fakes. I’ve seen it and they tried to get me to trade them something valuable for a pin that I realized was a fake while were discussing the trade. Pointed this out to them and they tried to play dumb. They are just out there sharking kids and tourists, it’s messed up. And agreed, they shouldn’t take up all the benches like that.
[hype61k] (score 51, diepte 3) Pin trading is fine. The problem is some of the folks who like to do it take it too far. Similar to most hobbies, there are folks in this hobby who can get annoying/aggressive about it.
[hypn5b8] (score 51, diepte 2) I also have never seen one either! That’s why I’m surprised this person was allowed to just do that?
[hypeuu2] (score 50, diepte 4) It's waaayy too much of a $$$ maker for Disney. They told us the # at Disney institiue back in 2013 or 14. It was like $5 million/year.
[hyqacs6] (score 49, diepte 0) I’m a former CM who was around when Pin Trading was introduced at DL.  For me, wearing a lanyard around the Park started as a nice and interactive experience with Guests.  A lot of kids would trade, and it was fun to watch them pick what they wanted and offer you a pin in return.  

It  VERY quickly devolved into an almost predatory practice of adult traders immediately getting in my face as I came from backstage to examine my lanyard and decide if they wanted anything.   At the time, I had a position in which my lanyard was refreshed with sought-after pins at least once a week, so the regular traders got to know me.  Often the interaction would be them, stone-faced just standing in front of me, perusing my lanyard and grunting “that one” while pointing and handing over the lowest value pin they knew I would have to accept.  It got to the point where I asked that my lanyard no longer get refreshed and I just left the low value stuff on there.  I would then keep a few of the nicer pins in a pocket, and if I got a pleasant trader (usually kids) who couldn’t find something they liked on my lanyard, I’d bust those out and offer them up as an alternative.  

The few ever-present parasites on the system soured the whole thing for me, and it looks like that trend has continued.  Unfortunately, there is just too much money in the program for it to be discontinued, and crappy people will always find a way to manipulate a system, no matter how you try to stop them.
[hyp9yfb] (score 46, diepte 2) They "Disney Bound", meaning they are adults who dress kinda like characters while following the no costume for adults rule (for example, black tee, red shorts and yellow sneakers to look like Mickey)
[hyp6fc7] (score 45, diepte 3) Pin traders are just annoying
[hyp6ytt] (score 45, diepte 0) I don't know that it's all that unpopular of an opinion. I also think it's incredibly rude and entitled to set up shop there. Seems like the picnic area outside the park would be a better place for this.
[hypu493] (score 44, diepte 2) Disneybounding is worse than cosplayers now?  I always thought it was a cute and subtle idea.  Just wearing normal old clothes that happen to have a color scheme that would look normal otherwise.  Why do you consider them worse, if I may?  Is there something within the community that I am missing?
[hyp4jt3] (score 43, diepte 2) This has turned it from a light fun hobby into something that looks more like a small enterprise.
[hyqemke] (score 40, diepte 4) It's like old ladies at the bingo parlor. God forbid you sit at "their" lucky table.
[hyp4ivw] (score 40, diepte 0) Jesus Disney allows this? 

That’s obnoxious.
[hypge8z] (score 39, diepte 5) Yes I think that could work too. Either way it seems like there needs to be better organization to it than just allowing this to happeb
[hyqbpte] (score 39, diepte 3) If you go on the day that new pins are released, I forget which day of the week that is, these pin traders are everywhere. They come in the morning to try to buy up all the new limited edition pins and then set up shop for the rest of the day.
[hypke8f] (score 38, diepte 2) Sell that crap outside of the park.
[hyp9idy] (score 38, diepte 0) Is that Ben the Pin King????

I have gone to Disneyland twice since 2018 and saw Ben the Pin King on both trips. Does this dude just live at the park like those Disney cats???????
[hype3w0] (score 37, diepte 1) Cosplayers are fine, bounders are just slightly worse cosplayers, rope-drop enthusiasts who speed walk to rides are fine as long as they are speed walking to guadians.
[hyp93am] (score 36, diepte 0) I don't completely mind it, my problem is that these people tend to not be too kind. I hear far too often about how bitey then can be, which, c'mon, if you're gonna set up shop somewhere you technically cant, at least be nice.
[hyps89x] (score 35, diepte 3) There are actually a lot of ways to tell. Looking at the back and knowing some of the nuances that make the difference. Sometimes the coloring and varnish are really miscolored, as well as the pins being magnetic.
[hyp4l2g] (score 33, diepte 2) I'm shocked. Just seems so six flags of them.
[hyp880m] (score 32, diepte 1) I mean, I don't think it's outrageous to say that one person should not be taking up seating that could accommodate 6-8 people regardless of their reasoning behind it.
[hysj3np] (score 31, diepte 4) I don’t understand people who are so ready to throw down with kids. Big man gonna be so cool when he tells the boys that he won against little kids. 

The only frustrating thing would be if the kids got the pin I had my eyes on, but that’s not the biggest of deals. Let the kid have that cool Stitch pin if it makes them happy.
[hyr0wfr] (score 31, diepte 5) Probably because dude gave Disney 70k for 1k worth of enamel material.  As long as he's *trading* and not *selling*, they'll let him have his fun, at least for a couple hours.  Honestly, probably nothing wrong with it within reason.
[hypdz90] (score 30, diepte 1) I agree! I was sad to see a lot of these comments say they dislike pin traders or pin traders are annoying. We get really into trading with cast members and the store pin boards. It always adds a scavenger hunt feel to visiting the parks for my family. Although, we only go once a year and we don’t fly to LAX with pin binders.
[hyphvsu] (score 30, diepte 0) That’s not just a dude trading pins on a bench…that’s a full on pin Kiosk inside Disneyland. If I didn’t know better I would think that was a Disney sanctioned shop. Dictionary definition of “taking things too far” and should not be allowed.
[hypg7r5] (score 29, diepte 0) I was really into collecting pins when I went to Disney in 99 and 01. When I went in 05 I was around 16 and trade to trade with a few people like this man and they just tried to rip me off and pressure me to trade things I didnt want to trade. Put a real bad tasted about pin trading in my mouth.
[hyp5m57] (score 28, diepte 0) I do not trust people who do this whatsoever. I never trade with them because I am afraid of getting scammed. Plus, it’s definitely rude.
[hypzij6] (score 28, diepte 4) OH.  Your wording makes it seem like people who Disneybound are worse than cosplayers, I see what you mean, lol.
[hypdrp7] (score 28, diepte 1) The benches are there for people to sit, not to be stands for peoples’ independent businesses. It’s really not that difficult to understand dude.
[hypirl3] (score 28, diepte 0) I dislike this too. Especially because (for the people that don’t know), it’s not one bench, it’s  about 4 or 5. As soon as you enter frontier land the first maybe 4 to 5 benches are taken from different pin traders. I just think it’s tacky and they’re extremely rude. I didn’t have any pins visible on me and as soon as I got close to see and check it out one of the men there told me “this is to trade pins, either go buy some to trade or don’t waist my time.” I was soooo blown away. Was never fond of them taking that whole area but after seeing how rude they are just was a whole other reason I dislike them.
[hysvl63] (score 27, diepte 3) I worked there in the late 90s when this was introduced. It wasn't a week before the ladies I worked with were complaining about being groped by random guys grabbing at their pin lanyards. It took a month of this, and a growing number of CMs refusing to wear them, before they started forcing Leads and Management to wear them. About 6 months in they had to switch to a, "Pin Board" on the counter because the groping issue could not be ignored anymore. 

Disneyland tried giving them the Big Thunder Ranch to use as a trading area but most didn't want to go that far into the park with 30 lbs of pins so they took over the Jolly Holiday Cafe, (then Blue Ribbon Bakery). Security was called regularly and ended up posting an officer there at all times. There were fights, lots of foul language and complaints from guests who assumed the massive display was an attraction only to be accosted or abused by the traders.
[hyp45ub] (score 27, diepte 1) Like, on a bench?
[hypnft1] (score 26, diepte 2) I think a better idea is tell them to pack up their sh#t and get out of the park.

One warning, then permanent ban.
[hypcudd] (score 26, diepte 2) I remember seeing a vinylmation trader in downtown disney, I thought it was a good spot to do trades, lots of space.
[hyqgwzy] (score 26, diepte 5) It takes a lot for me to get upset.  I am a pretty mellow, dont sweat the small stuff (and nearly everything is small stuff) person.

Plus my son was with me, and it was a great learning experience for him to see that being rude doesnt get you a thing.

Honestly if my son wasnt with me I probably would have engaged her.  Hes helped me change for the better as well.
[hypddkp] (score 25, diepte 4) I have seen many people sit there. Quite a few times it’s been nursing moms. It’s a nice quiet out-of-the-way spot. And benches are at a premium at the park.
[hyqgz6i] (score 24, diepte 6) It all keeps the hype up in general though, which definitely pushes sales.
[hyp49lm] (score 24, diepte 1 OP) Not an employee, just some guest
(506 reacties met lagere score weggelaten)

=== THREAD 1ql9d2z ===
SUBREDDIT: r/Disneyland
DATUM: 2026-01-24  SCORE: 136  REACTIES: 312
TITEL: Anybody else’s feet absolutely killing them at Disneyland?
POST (source_id=post):
I’m here for my daughter’s 4th birthday. We are on day 2 and I have one more day left after today. And today isn’t over. I’m pretty fit and not overweight but it’s painful to walk or stand anymore. It actually feels better without shoes on on the hard ground than wearing really high end running shoes. Plus I’m holding and carrying my 40 lb daughter most of them time so my arms and chest and lats are also getting a beating. Other parents out there experiencing something similar? There’s so much to love about this place but the state of my body is making it difficult. Please tell me I’m not alone!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o1cl6hw] (score 504, diepte 0) Need better shoes. Shoes are everything
[o1cm8q2] (score 146, diepte 0) I never wear the same shoes two days in a row at the park. Switching between to good pair makes me feel way better
[o1cla2d] (score 107, diepte 0) I recommend renting a stroller for the daughter <3 you can store some of your bags off your back.
[o1cm7o6] (score 103, diepte 2) You can be in great shape and your feet will hurt if you try and tackle Disneyland in bad shoes. Wear the comfiest shoes you can find. I prefer trail running shoes that are water proof. It really helps if you go on the water rides.
[o1climl] (score 95, diepte 1) Can’t stress this enough. I don’t understand why people wear shoes that aren’t comfortable knowing they’ll be walking and standing for long periods of time.
[o1dnktu] (score 82, diepte 2) Honestly you need to insist. "Mommy/Daddy can't carry you while we're here. You need to ride in the stroller or we'll need to sit on a bench until you feel like walking." Disney is so hard on your feet when you're just carrying your own weight, carrying a 4yo all day is insane. Even families with 7/8 year-olds will bring strollers.
[o1dz40v] (score 63, diepte 2) That’s hella enabling 🫣
[o1cloeg] (score 40, diepte 0) Hoka shoes are the only way to go for Disney. Game changer
[o1cld6k] (score 39, diepte 0) I wear supportive ugly shoes so my feet feel okay. Ugly tho
[o1cp1ma] (score 39, diepte 0) On an average day at Disneyland I walk about 10 miles, but it's really the standing in line that is roughest on the feet. I get a locker and bring a change of shoes, and I recommend good insoles as well.
[o1cq7zw] (score 36, diepte 2) Because a lot don't understand you need the best shoe for your foot, not what's popular.
[o1e874v] (score 35, diepte 3) Self-created problems for sure.
[o1d4i5m] (score 30, diepte 2) I honestly think it's because American's don't walk much. Most people I know walk 5k steps all day; mostly things like a little at the office, the grocery store, etc. Walking in Disney in a day is around what they do in a week at home. 

Disney could honestly make a mint if they included a shoe store at the park. People there with bad shoes, being able to buy a new pair while their old pair gets put in a locker. No returns after 10 minutes.
[o1crv16] (score 26, diepte 3) It’s such a pet peeve of mine when people post asking for shoe recommendations. Like go get fitted at a running store. What’s best for me might not be best for you.
[o1cn4rj] (score 25, diepte 0) If you haven't already, I would go to a running shoe store and get fitted for your specific foot and pronation - that could be the issue. Also we planned our itinerary so that we did the park in counterclockwise order and rarely had to retrace our steps. We were there from rope drop to fireworks and got less than 10,000 steps, including the walks to and from the hotel (we even took a midday nap). But yeah, it hurts to be on your feet all day no matter what. I hope it doesn't ruin your visit!
[o1cu4i4] (score 24, diepte 3) Yeah I’m out of shape but work on my feet a lot and wear good shoes. My feet rarely hurt at Disney.
[o1dg1yx] (score 21, diepte 1) 2 pairs of better shoes and alternate days. Little trick I picked up working trade shows, really does help
[o1cql6z] (score 20, diepte 3) Don’t even get me started with people who are all geared out for the rain (umbrella, pancho, waterproof everything), and then neglect to wear waterproof shoes.
[o1d1che] (score 20, diepte 3) I wore waterproof hiking shoes last time, and then I went on Splash Mountain, and my shoes remained soaked for the rest of the day (and still damp the next day). 

Turns out making shoes waterproof means water can’t get in, but if it does get in (around my ankles) it also can’t get out.

So, as I had already taken over family backpack duty, I packed some sandals to switch in to, when we were doing a water ride. 

Worked like a dream!

And the hiking shoes were fantastic to walk around on that week (2 days at Disney, 2 at California Adventure, 1 at Universal, 1 at the Warner Bros studio tour - surprisingly good!)
[o1cmu82] (score 19, diepte 1) I wore Brooks for the first time to Walt Disney World last year. What a game changer! It was like night and day. Both Hoka and Brooks work wonders.
[o1dg6dx] (score 17, diepte 2) Give her snacks and in the stroller she goes
[o1frzm0] (score 16, diepte 5) Hokas. If they are good enough for nurses who are on their feet for twelve hours a day, they are good for anyone
[o1ctyqw] (score 16, diepte 0) Hoka is the unofficial shoe of Disneyland!
[o1dbyw7] (score 15, diepte 2) Are they comfortable specifically for *standing* for extended periods? IMO it's not the walking that can kill your feet, it's the standing. I have plenty of shoes that are extremely comfortable to wear for an entire day of errands (for example) but would absolutely kill my feet wearing them at Disney.
[o1cme72] (score 15, diepte 0) Before I do any kind of vacation with a lot of walking involved, I break in new shoes at least a month prior, especially to allow my feet to get used to it, make sure they're comfy, and the cushioning is new and absorbs the impact of my weight.  Worn out shoes, while broken in, the wear on the heels will start to make my ankles and feet hurt.
[o1fk071] (score 13, diepte 2) Oh honey no. Listen I'm the first to admit my first child was SPOILED. She rode in the carriage at Disney for YEARS. I was the same way so it was whatever. You need to get her into the habit of not being carried. I know it sucks, she's going to cry and make you feel bad but there's no way that's going to continue to be feasible and honestly it won't stop until you put a stop to it.
[o1csrdg] (score 13, diepte 0) Echoing all the recommendations of supportive shoes, and I also recommend icing your feet at the end of the day. We'd fill up the bucket from the hotel's ice machine, then dump it into a cold bath (only need a few inches of water) and sit with our feet in the ice water for 15 minutes or so. It's a little unpleasant, but has made a massive difference when doing multiple days in a row at the park!
[o1cq24h] (score 12, diepte 0) Crocs
[o1drys7] (score 11, diepte 4) I’m a teacher on my feet all day. We did all the parks back to back for three days. My feet didn’t hurt a bit.
[o1cnwgp] (score 11, diepte 1) Yes! Worth every penny
[o1cx1ck] (score 10, diepte 2) I like my Brooks better than my Hokas
[o1cqk5k] (score 10, diepte 1) New Balance for me. Buy for your foot. Supinators and pronators need different  shoes. Same with narrow vs. wide, high arch vs. flatfoot, etc.
[o1clp5n] (score 10, diepte 0) We can't carry the girls (same age and size as yours) any more for an extended period of time, so stroller it is. My Brooks Ghost Max 2 are a lifesaver. I've also heard people say to alternate shoes so the points that were getting pressure in one pair can get a break
[o1d1dg0] (score 10, diepte 1) You're right about the standing! My feet were super sore after a couple days, but as long as I was moving it was like my nerves weren't sensing the pain anymore. As soon as I stopped, though... My husband wanted to go to Oga's and of course we didn't get a seat, and the pain of standing at one spot for a half hour made me angry. I was wearing Hoka Bondis with insoles. Next time I'll have to bring both my Hokas and Brooks and try the alternating shoes every day trick.
[o1dh2wq] (score 9, diepte 1) Hokas style squishy shoes. Turns pavement into plushy squishy soft.
[o1d8art] (score 8, diepte 4) Great suggestion!
[o1cm21j] (score 8, diepte 1) Same here! I thought it was just cause I was getting old (it's that too) but wearing Hokas I have no issues with foot pain after two days at Disneyland. My general exhaustion level is a different story lol.
[o1di2yu] (score 7, diepte 3) I walk between 10,000 and 20,000 steps a day, depending on what I'm doing. I just got home from the park and my feet are KILLING me.
[o1coxen] (score 7, diepte 1) Any shoe that has great foam.

Adidas boost
Nike Pegasus reactx foam
New balance fresh foam.

It’s actually crazy comfortable shoes are.

Also if you really have an insole you like, buy a shoe 1/2 size and put one of your favorite insoles in them. Extra cushion.
[o1cnfbp] (score 7, diepte 0) Better shoes/socks and stroller is life. Never take the new shoes - always pick the beat up well broken in shoes and keep things dry. Also consider Dr Scholl’s foot mask too.
[o1d0pdq] (score 7, diepte 1) This actually sounds so nice.
[o1d0puk] (score 7, diepte 0) Tbh part of it’s the shoes but most of it is being used to walking that much. When I first started going to Disney my feet would hurt so bad in nice shoes. I go regularly now can do 20k step days in vans because my body is used to it
[o1cm24r] (score 6, diepte 0) i don't have kids but my family and i now always have a day off in between park visits. we learned our lesson in 2023 during xmas time, we felt so overstimulated until we got back home. last year we enjoyed waking up late and enjoyed the pool on our day off.
[o1cp5z4] (score 6, diepte 1) I clocked 29,000 step from rope drop to fireworks, hit was going back and forth between DL and DCA parks. -My poor short wife clocked over 30,000 (we were together all day). I don’t even wanna KNOW how many step my seven-year-old did. 
Over 13 miles of walking in one day.
[o1cxa53] (score 6, diepte 0) Tylenol and ibuprofen helps a lot!!
[o1cz4bn] (score 5, diepte 1) Yea. My favorite park shoes are pretty incredible. I got 38,000 steps in a day a couple months ago and my feet felt fine.
[o1d12c7] (score 5, diepte 3) Vans ComfyCush. Unfortunately they’ve been discontinued.
[o1d9yjy] (score 5, diepte 1 OP) Thing is, my shoes are really comfortable when I wear them anywhere else. It’s just the sheer volume of walking at Disneyland I think. I think if I came with 3 pairs of shoes and switched them out I might fare better.
[o1dgy23] (score 5, diepte 3) I was just about to reply with exactly this. Walking is really good for you, standing not so much. Standing puts a totally different kind of pressure and a different distribution of pressure on your body parts compared to walking. Standing in those queues can be an absolute killer on your body especially with little kids hanging off you.
[o1coqaq] (score 5, diepte 0) I go to the gym all the time and I think being fit works against people. My cardio and legs are strong so I have no issue just walking around all day so I didn’t feel like I needed to sit down until my feet already hurt. When you walk/run you shift your weight around, but when you stand still or shuffle through a line for an hour all your weight is on a few smallish points of your feet. I figured if I can do a stairmaster for an hour I can surely just haul my own body around for ten hours, but feet are not built for standing. I did six days in Orlando recently and my 100% of my group had sore feet by day three. We all did a lot better when we made an effort to sit down more often.
[o1da9vy] (score 5, diepte 2) We were so excited to get a reservation at Oga’s! But after walking & standing all day…oof. We needed somewhere to sit down.

Those standing tables are such a bummer.
[o1cqhtu] (score 5, diepte 0) I worked there for 15 years, my feet will never be the same!!!!
[o1cs8ll] (score 5, diepte 0) In addition to comfortable shoes, great advice I got was to bring extra socks and switch them halfway through the day. It really makes a difference.
[o1cw0le] (score 5, diepte 0) Get several pairs of good shoes and rotate them. Better for your feet and your shoes.
[o1ddiuy] (score 5, diepte 0) Crocs really saved the day for me. I’m a heavy guy, but had no issues opening and closing a few days in a row. They were my first attempt at a long day with them on. I did have socks on, cause I’m too old to care what others think.
[o1f5rkw] (score 4, diepte 4) What do you recommend
[o1hrxmb] (score 4, diepte 6) Swear by my Ghost17
[o1dgnnj] (score 4, diepte 3) This is the correct answer.
[o1e14dr] (score 4, diepte 3 OP) Yes, walking is okay.  I need a good standing shoe!
[o1dnpup] (score 4, diepte 2) Prob the sheer amount of standing around as well, carrying another person is going to put a lot of strain on your body as well added to everything else youve been doing. And with the multiple days. Im in new shoes (hoka clifton 10s) 20k steps today at disney from 8am-9pm and while my feet arent killing me, they are fairly sore from the sheer amount of standing and carrying things.
[o1fs3qo] (score 4, diepte 2) This is always going to be better than one “perfect” pair of shoes.
[o1dlbrf] (score 4, diepte 1) Op states they are wearing really high end running shoes. If that’s not good enough, what is?
[o1fk6m7] (score 4, diepte 1) Why are the supportive ones always so damn ugly 😭
[o1cpq7d] (score 4, diepte 2) I highly recommend Nike Pegasus, but I wear a full (not half) size larger than my regular shoe size.
[o1cm6fz] (score 4, diepte 0) Keen sandals are the only shoes I can wear.
[o1d6at0] (score 4, diepte 1) Omg thank you this is actually so smart!!
[o1cvhlg] (score 4, diepte 1) I think this is the key.  I stand a lot in life, so I try to bend my knees every so often.  Being in any one position sucks, so find a few positions to rotate through (slightly bent knees, high squat, maybe low squat with kids, shoulders back, calf stretches on a wall, anything that doesn't look too weird or encroaches other's space).
[o1cpu44] (score 4, diepte 0) I’m old and overweight and I prefer wearing flat Toms shoes there to running shoes.
[o1cth84] (score 4, diepte 0) I found running shoes to be more uncomfortable than my Adidas Stan Smith's. I did three days in a row, and no issue with them. Also, fill up a ziplock with ice from the hotel machine and ice your feet every chance you get. KT tape helps my husband gain support for his ankles. 

Also, get a stroller next time.
[o1d4d62] (score 4, diepte 0) Crocs my guy.. they sell them at the surface shop in downtown disney if you dont want the disney themed ones disney sells
[o1fd9b0] (score 4, diepte 0) Getting older sucks. You can't theme park like you did when you were in your teens.

You have to get into the mentality of sitting wherever possible, even when your feet aren't tired. At any point if you can sit, sit. If you can't sit, lean.

Multiday trips should also basically have a built in LONG break midday. I figured this out on a trip to Disney World actually a few years back. Get to park at open, leave IMMEDIATELY after or before lunch. Go back to hotel or wherever and just sit and nap for like 3+ hours. DO NOT go to the pool unless you're going to sit and hang out. That time needs to be spent resting your dogs, even if it feels "wasteful." Then go back to parks in evening.

And get one of those feet roller things for evenings. Always helpful.
[o1gawzq] (score 3, diepte 5) HOKAs or Birkenstocks.
[o1gz6kl] (score 3, diepte 5) Go to a local running store and get them to assess your arch, gait, etc., and get a recommendation for your body.
[o1dilrg] (score 3, diepte 4) It would be nice to have that around here,..but they sell them and no one knows a frickin thing about what to recommend
[o1czaic] (score 3, diepte 2) Idk why you’re getting downvoted. Standing and walking more often will definitely make a difference
[o1cznjx] (score 3, diepte 3) exercise is very important for your health
[o1cmbn9] (score 3, diepte 0) I wear Hoka and insoles.
[o1cn2q5] (score 3, diepte 0) 100% need better shoes, our Brooks Ghosts were game changers. In my younger years I could go in Chuck Taylor’s all day, then I went back with my wife for the first time in several years wearing Nike Flyknits thinking they would do well but they just didn’t support as needed. The following time we bought some Brooks and they were absolutely phenomenal. I’ll usually wear them to start, swap to flip flops mid day for an hour or two (usually around when we’d tackle Tiana or Grizzly) and then back to the shoes after a bit. 


Edit: also hunt down some CBD bath salts, if multiple days doing a soak when getting back to the hotel makes a huge difference for relief.
[o1dxiuj] (score 3, diepte 3) I seriously am at a loss to understand anything in Galaxy’s Edge. There’s nothing to do, nowhere to sit, no shade, and who wants to stand and eat? Am I at the airport in 1997?
[o1cq44d] (score 3, diepte 0) Agree with everyone saying invest in good shoes, but also in a pinch you can get innersoles designed for retail/on your feet all day work. I stick those in my Vessi’s, waterproof shoes are my Disney must. 

When I went back to Disney for the first time in 5 years I was in agony by day 3. Now I’ve become a more regular visitor - about every 4 months through the last year - my feet have gotten used to it even though I’m a desk worker all other times. We’re on day 5 of our trip, all park days, and my feet don’t do much hurt as they’re tired.

Disney park training and good shoes 👍
(263 reacties met lagere score weggelaten)

