# Label-batch batch_0188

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
Schrijf het resultaat naar `batch_0188.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: d7b5k0, 1grkx9v, 1ul4jzl).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD d7b5k0 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2019-09-21  SCORE: 37  REACTIES: 55
TITEL: Plantar Fasciitis pain in left foot
POST (source_id=post):
Hi all. I am wondering if anybody has experience with mild PF pain, continuing to run and recovering from/ eliminating said pain? I have had some mild (pain level 1-6 tops) PF pain in my left foot since roughly Feb 2019 that I have been managing conservatively with calf rolling, stretching, icing, etc. I’m 24m averaging 18-22 miles per week and can’t seem to shake the PF. Any guidance is appreciated

Edit: After half a day of replies, I’m incredibly grateful. This was my first post in the community and I was not expecting so much assistance. I will be taking everything into consideration and hopefully can kick the pain!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f0yusdg] (score 16, diepte 0) Not trying to be a downer but I had a similar situation recently. It got worse and worse until I saw a podiatrist. Had a small tear. Only solution was 6 months off + physical therapy. 

You hopefully do not have a tear yet. So my advice is to see a doc ASAP. A little bit of time off now can prevent a way worse situation down the road.
[f0yylaj] (score 11, diepte 0) Night splint eliminated the pain for me. $20 with free shipping. I needed them on both feet. I do some simple stretches that Bob &Brad PTs have on YouTube. Splints make a world of difference.
[f0zosia] (score 6, diepte 4) Absolutely. I would put them on, maybe for 2 hours when first going to bed. And then for about 45min to an hour after I woke up but before I got out of bed. Immediate results. Stopped using them after 2 weeks. I still do occasional stretch (see video link). Aggressive rolling/stretching is only temporary relief as it re-tears the tissue.
[f0yzyaz] (score 6, diepte 0) 1. If you don’t have something like a night splint/straussburg sock already, get one now and wear it every night.  This helped my PF greatly. They’re like $20 on Amazon.
2. I have had some success with hot water foot baths
3. Lacrosse and golf ball rolling on the bottom of your foot
4. Stretching, basically just pulling the ball of your foot towards you (the sock is basically just holding that stretch all night long)
5. Make sure to wear supportive shoes (I have had great success with Birkenstocks) and limit barefoot time until it is healed. 
6. Make sure to work on foot strength with a theraband, as well as ankle mobility with thorough stretching.

The last piece of advice is something I know you’re not gonna like, but taking enough time off of running for it to get better is the BEST course of action.  Training through it could lead to imbalances in your stride, which creates muscle imbalances, which leads to more injuries.  Be careful, take it slow/conservative for now, and best of luck.
[f0yrey2] (score 5, diepte 0) Damn, I am in almost an identical situation.
[f0yvoul] (score 5, diepte 0) I’ve been in a similar situation. The only solution I found was to switch to cycling for 2-3 months which sucked because my pace dropped off a cliff when I got back on my feet. 

I know that’s probably unhelpful. A podiatrist or physiotherapist may be able to offer some advice that doesn’t stop you from running
[f0yzxpc] (score 4, diepte 2) I had bad PF pain last year. Running and work was fine but whenever I sat down and got up or first thing in the morning it was crippling .
I took 6 month off just because I was worries I'd do some damage and then build up slowly and managed to keep it away. If it starts to flair I slow right down and ease back on mileage.

I think mine started from bad footwear that had long lost its usefulness - change your shoes often. 
Also I wore some flip flops round the house as that eased it . I rarely walk around barefoot now because of it.
[f0z1tzy] (score 4, diepte 3 OP) I put 400+ miles on some Hokas and I think that’s what did it. Should have replaced them at 300 or earlier
[f0ywyxa] (score 4, diepte 0) Get a sleeping boot. Search for it on amazon.

Your tendons heal in s contracted position while you sleep, and your first step in the morning ruins an entire night’s progress. The boot keeps the foot stretched out and it heals that way.
[f0zo95t] (score 4, diepte 2) This is the splint I used. Highly recommend. I couldn't even step out of bed in the morning.

https://marsmedsupply.com/new-premium-plantar-fasciitis-posterior-night-splint-by-mars-wellness/
[f0zqgce] (score 4, diepte 0) I’ve experienced it in and off for years. Running a lot this year and seemed to have put it behind me. What I’ve been doing and continue to do:

PF stretches (I don’t use the sock)

Run on dirt or softer surfaces as much as I can.

Increase mileage slowly.

Stretch out calves before each run.

Tennis ball on my heels and bottom of feet every day.
[f0yrlwu] (score 3, diepte 1 OP) Yerp. It’s enough to be aggravating when walking around, but not something that makes me think “I need to go to a doctor ASAP because I’m in so much pain!”

It stops being noticeable about half a mile into any run, but of course hurts afterwards and arch pain starts to crop up after about 7 miles of continuous running
[f0ys8u6] (score 3, diepte 2) I have been advised to use som voltaren gel 3 - 4 times daily, which in some cases have been enough. It was recommended to me by a doctor.
I only started the treatment yesterday, so I dont know if it Will be succesfull. However i keep running only about 20 miles per week,
[f0yunn4] (score 3, diepte 0) Are you just using a foam roller? Have you tried using a lacrosse ball or looked into using any MFR scrapping techniques? Foam rollers can only take you so far, you might need some more pinpoint work on your calves. I bought a myofascial release scraping tool off Amazon and use that with some coconut oil (don’t worry about non friction lotions) and work on my legs with it a couple times a week. Couldn’t hurt to try. You could even use the back of a butter knife.
[f0yxbi2] (score 3, diepte 1 OP) I use a tiger tail stick roller on my calves and it hurts so good, but have considered the scraper. They’re fairly inexpensive
[f0yv6t6] (score 3, diepte 1 OP) I assume an MRI showed the tear, right? Is it possible to see a Pod without a referral from PCP?
[f0zpzwi] (score 3, diepte 2) Well, the orthotics I used were prescription by a podiatrist. Money well spent. 

The inserts I use are green superfeet.
[f0zoeua] (score 3, diepte 2) And here's the video. These guys are a bit dorky in a dad-joke kinda way, but there content is sound and proven. Best of luck!

https://youtu.be/XM7N-QPnK90
[f0yzgge] (score 3, diepte 0) I will be the good news on the forum, but also say do as I say not as I do, I ran through mine as it never hurt when I ran and I was aggressive on the rolling (golf ball and frozen water bottle) it was super painful after being off of it (mornings and sitting) l think it did a long term number on my calves and Achilles though so do not ignore them. Work all the PT angles but be smart. You can tear things when they’re too tight and I’m worried about my arch collapsing so maybe don’t take my advice to keep going. Also. Never be barefoot or in flat flip flops. Get some oofos or something similar for the house
[f0zc39g] (score 3, diepte 0) Physical Therpist here. I usually recommend the Bird and Cronin night splint to my patients. Set it so you’re in a neutral foot position, no need to crank yourself into dorsiflexion.
[f14quqn] (score 3, diepte 0) I did a trochanter alignment test recommended in Running Rewired book (pg112) and realized that the way my hips and knees swing should naturally cause my feet to point outward when swinging through my running cycle. They should be at approx 11 o’clock left and 1 o’clock right according to the test. 

The problem was that my PF pain on my right was a problem after practically every run and during every run I was intentionally trying to keep my feet pointed straight at 12 o’clock/12 o’clock, which isn’t how my body is made to swing according to the test. 

I made the adjustment, which was super small and felt unnatural at first, but noticed reduced PF pain right away; pain practically went away overnight on my next run. 

The problem of unnatural hinging of my gait due to unnatural foot alignment is that it generated a lot of torque right at the moment of impact. If your foot is off it’s natural alignment at ground contact then it has nowhere for it to rotate into a more forgiving (and natural) position since it’s stuck to the ground, and therefore force and torque is generated right at the foot.  These forces are proportionally large on the little bones and muscles and ligaments in the foot of course. Getting my foot into a natural position (in my case ever so slightly turned outward based on the test) seemed to be why my PF issue went away. 

The trochanter alignment test in that book isn’t particularly intuitive and it’s covered in just 3 or 4 pages without a lot of explanation, so I had to read over it 5 times before understanding what it was trying to do for me. But there are a lot of other good topics there such as becoming more elastic while running so that you can use less muscle energy and rely on the bounciness of your body parts, so the book is worth it for runners beyond those pages.  

Maybe something like this will identity unnecessary torque and force on your feet that you can correct to alleviate your PF symptoms.
[f0yrrxb] (score 2, diepte 0) Also have the problem. But i dont want to back off from my HM plan:/
[f0yrtqj] (score 2, diepte 1 OP) I just don’t want to stop running! I focus on triathlon but losing that fitness and coming back from it would hurt like a mofo
[f0yz4eb] (score 2, diepte 2) I'm not saying it would be *the* answer, but I'd really suggest getting one. The stick is great, but it can't do what a scraping tool can.
[f0yx2va] (score 2, diepte 0) I tried many things, but the only thing that helped me was getting orthotics, and that solved it long term. 

You could always try inserts first and see if that helps.
[f0z1nj2] (score 2, diepte 1 OP) I’ll check out the YouTube channel for the stretches - thanks!
[f0zt53u] (score 2, diepte 5 OP) Very interesting. Thanks!
[f0z1rqa] (score 2, diepte 1 OP) I’ll keep in mind about barefoot and whatnot. Thanks! I try to be aggressive with rolling and I am working on strengthening my legs in the weight room in general
[f0z9huc] (score 2, diepte 0) Going through that right now. Ran 3 marathons in 4 months and have had nagging left foot plantar since July. Went to a podiatrist and I'm on a combo of painkillers, therapy, and orthotics to hopefully blast this acute case so it doesn't become a long term chronic issue. If you have flat feet or high arches like me you're more susceptible to this. I haven't been able to run as much (which is killing me) but have been doing a lot of leg work at the gym and using a bike machine to keep active. It'd been a slow recovery but I'm starting to feel better. Go to the doctor and get some help.
[f0zr6rf] (score 2, diepte 0) I have experienced the same and have managed to run through it. I am one of the lucky ones, though. I would not risk it. Strengthen your calves and do some 'toe yoga' - ridiculous sounding I know but itll make your feet stronger and hopefully get rid of it. Good luck.
[f1453zb] (score 2, diepte 0) I had nagging PF pain last June, rested a bit, went out max effort for my marathon (my 3:02) and kinda destroyed my foot. Ran a couple races in the summer but by the end couldn't even run the block due to pain. Didn't run all of august or September. Got MRI/injection in october. Ran a half that I had already paid for in november. Bad idea. December 29 I had surgery. Bone spur/plantar fasc/ unroofing a trapped nerve.

&#x200B;

The trapped nerve is what did me in. I also couldnt stand due to the pain and thats essential for being a surgeon. I woke up in recovery feeling better. My R is starting to hurt. I gradually got back in shape...8-9 minute miles were tough. Then in May a 1:37 half, July a 1:33 half, August a 1:30 half, and well see how my half in 3 weeks goes. Have not attempted marathon training. 

Recovery is long and regaining lost fitness sucks. Look at elite athletes (Albert Pujols). hes lost parts of many seasons due to plantar fasc. Cant be fixed by $$. Its about the worst.

&#x200B;

Theres different flavors. as you can tell by the responses.
[f0yx9i6] (score 1, diepte 3 OP) I’ll have to look into that
[f0z1oyk] (score 1, diepte 3 OP) Gotcha. There’s a set of four different shapes in my amazon wishlist that’s only $25
[f0z22db] (score 1, diepte 4) Awesome, if you don't mind spending a little more, I got [The Wave Tool](https://www.amazon.com/Wave-Ultimate-Ergonomic-Adhesions-myofascial/dp/B074M49FWY/ref=sr_1_17?crid=1TP36TWQNMFN&keywords=myofascial+release+tools&qid=1569084338&sprefix=myofas%2Caps%2C168&sr=8-17) and really like it. I showed the guy I see every now and then that specializes in MFR and ART and he was impressed by it. Regardless, I think whatever will work fine.
[f0z2vkz] (score 1, diepte 5 OP) Oooo that’s fancy. I’ll be taking a look at that
[f0zmzd6] (score 1, diepte 2) MRI showed the tear yes. But pod was confident going in based on scar tissue and X-ray. 

If you need a referral will depend on your insurance if you’re in the US. If your plan is called point of service or point of care you can probably go right there. 

Def need referral for the mri.
[f0yxdjg] (score 1, diepte 1 OP) Fair. I think visiting a pod might be my best bet for good ideas about concurrent activit and treatment
[f0zaqsi] (score 1, diepte 1) When you got back on your feet, the PF pain went away? I'm willing to drop my pace if it gets rid of that pain.
[f0yxgaw] (score 1, diepte 1 OP) The inserts are an option I have considered. Fleet Feet up here in CNY has them
[f0yzjpi] (score 1, diepte 1) What type of orthotics? Prescription or OTC?
[f0zof8b] (score 1, diepte 3 OP) Did that one really help?
[f0zog5d] (score 1, diepte 3 OP) Thank you!
[f11dpam] (score 1, diepte 3) Lol it’s true. i love their videos, regardless!
[f0z1yt1] (score 1, diepte 1 OP) Thank you for the tips! I have tried ice baths too, and while that provides some relief for a few hours it comes back. 

I have a Strasburg sock but I’m not sure I’m sold. My foot almost hurts worse in the morning after wearing it
[f0z2227] (score 1, diepte 1 OP) I’ll keep that in mind. Unfortunately my running times have been stagnant/ slightly worse since this all started. Thankfully winter is coming soon so after my HM in November I can take some time off my feet
[f0z3zny] (score 1, diepte 0) I am 8 weeks in on a bad PF flair-up. Get a bike. I'm hitting around 200 mi per week as an alternative and it does wonders for your psyche, and keeps your fitness up. You just have to stop running. Most cases do not just "go away"
[f0zczck] (score 1, diepte 1 OP) I’ll check it out!
[f0zcqgm] (score 1, diepte 0) I had a very similar problem for a long time. I dropped my mileage way down for a few months (focused on strength training and just did 1 speed run and 1 medium to long run each week) and made sure to stretch and roll my calves every day.

It eventually went away but I did lose some speed/fitness. I did gain a lot of strength though.

That’s how I dealt with it anyway.
[f0zky41] (score 1, diepte 0) Had PF for over a year. Saw a sports medicine doctor who told me it was okay to keep running, and I did. She gave me a list of exercises to do, told me to get insoles, stretch, ice, night splint, etc. She said what works for one person might not work for another, and that sometimes it last a couple months, sometimes it becomes chronic. I used the night splint, iced at night, used a foot massager, and switched up my shoes and it eventually went away. 

This is the foot massager I bought: [https://www.amazon.com/Nekteck-Massager-Kneading-Infrared-Function/dp/B06WGP2CVL/ref=sr\_1\_11?crid=1CBEB5ME0SHY7&keywords=foot+massager&qid=1569097665&s=gateway&sprefix=foot+mass%2Caps%2C138&sr=8-11](https://www.amazon.com/Nekteck-Massager-Kneading-Infrared-Function/dp/B06WGP2CVL/ref=sr_1_11?crid=1CBEB5ME0SHY7&keywords=foot+massager&qid=1569097665&s=gateway&sprefix=foot+mass%2Caps%2C138&sr=8-11) . It is amazing. Use it while eating dinner or watching television at the end of the day.
[f0zn9l5] (score 1, diepte 0 OP) I appreciate the link and the advice! I would love to continue running, even if I have to reduce mileage and possibly suffer thru a HM in a couple months
[f0znczc] (score 1, diepte 0 OP) Fair enough! I appreciate all the information and advice
[f0zt7a3] (score 1, diepte 1 OP) Thanks!
[f0zv66k] (score 1, diepte 1) I recently had PF and it crippled for the fall marathon season.  I tried stretching and foam rolling but that did not seem to help.  It was only when I started weight training that seems to have alleviate the PF.  I am still in recovery mode and I do one medium to heavy weight session a week.  Other days I do core exercises.  How you will overcome PF too!
[f1471ke] (score 1, diepte 1 OP) Man, that sounds terribly soul-crushing
To go thru what you have experience. Glad to hear you are recovering and best wishes for continuing forward!
[f0z0uys] (score 0, diepte 0) See a doctor immediately. I had pretty bad pf my senior year of high school, one workout felt a pull and it got tons worse. Took some time off, did rehab, and got back into running slowly and it was fine. I still wear superfeet insoles because it's still flairing up every once and a while as a senior in college.

=== THREAD 1grkx9v ===
SUBREDDIT: r/walking
DATUM: 2024-11-15  SCORE: 5  REACTIES: 55
TITEL: Need walking shoe and not really sure where to start
POST (source_id=post):
So my current shoes are slowly starting to fall apart, I still got maybe a month or two on them which means I'll only have enough money for one pair of good shoes. I usually get whatever is on the clearance rack at Walmart but I've decided to go a different route this time. The ones I currently have are a pair of steeled toe work shoes that often press on my ankles to the point that I have a pain that goes from mid calf to the bottom of my heel when wearing them for long periods of time. Even if they were on clearance I'm not getting them again. 
These walking shoes need to double as work shoes do to my tight budget (which is around $150-$200, depending on if my shoes fall apart next month or the one after it). I work in a semi warehouse semi retail like job and I also walk to and from home. So the shoes need to be frost, water, and slip resistant and last at least 3 months (710 miles) and within the price range of $150-200.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lx6ss5q] (score 12, diepte 0) Hokas
[lx6vndf] (score 5, diepte 0) I’ve gotten a lot of mileage out of my new balance 880s. I’m not 100 percent sure if they are frost resistant. They are about $140. Joes new balance outlet has last year’s model for about $90. The fresh foam soles are very comfortable.
[lx6w4u8] (score 4, diepte 0) New Balance Fresh Foam X 1080v14

I found that Hokas were too wide in the mid-foot for me, so I'd say go to a running store and try on full support shoes.
[lx6teu0] (score 3, diepte 1 OP) Are there any specific ones you would recommend?
[lx7g0eh] (score 3, diepte 1) Hokas hurt my feet so bad. Like sooo badly they just ached after I tried them for a week or two. 
Anyways I always do brooks or ASICS now!
[lx6u7ia] (score 3, diepte 0) I got my brooks on Amazon for $50. They are wonderful.
[lx8bwir] (score 3, diepte 5) I think they meant loud as in very bright colors. :)
[lx6zhht] (score 3, diepte 0) I love Merrill.  They fit me like a glove.  But remember shoes are very individual.  One that fits one person may not work on another person. 

Example.  Someone here suggested Hoka . I have heard a lot of good things annoy them, but my wife was told by her doctor they wouldn't work for her for type. 

Also many people, me included,  try to keep shoes to long because the top still looks perfect. The problem is the inside where your foot is , may be worn out.
[lx73qri] (score 2, diepte 2) Something like this? https://www.hoka.com/en/us/sale/kaha-2-gtx/195719205294.html
[lxgfh6g] (score 2, diepte 2) ASICS are the goat. I'm probably the only person who will say this but I also like the Puma Prowls when I'm on a budget
[lx6tp06] (score 2, diepte 0) ToPo brand Phantom 3 model
[lx6tt64] (score 2, diepte 0) I would look at the website. Or better yet go to a running shoe store if you have one. So you can try on various pairs and get measured. I love my Clifton’s. But one of the other types may be better for you. I used to be a Brooks person but hokas just blow them away
[lx6udmv] (score 2, diepte 1 OP) I'll see if I can go to Dick's or academy I'd most likely have to catch a ride since it's close to 15 miles one way and while I'm good at walking I'm not that good at walking lol
[lx6wri8] (score 2, diepte 2) I’m in Colorado and they have done well for me.
[lx8cd1g] (score 2, diepte 6 OP) Oh my bad lol, bright colors don't bother me either
[lxgwcyj] (score 2, diepte 6) Yes! Correct. They are very bright and colorful
[lx6yvhd] (score 2, diepte 1 OP) I'll look into them? The frost resistant for me is just as important as being water resistant since I work in the freezer about 2 to 4 hours a day and it tends to ice over. The water resistant part is important cause where I live we have about eight rainy seasons and I work out in it 2 to 4 hours a day. If need be I can always learn to walk on ice with them but it's going to be hard since my job is very fast paced (carrying 100lbs from point a to point b {about 100ft) in less than a minute 400 time a day) but it's doable. How many miles do they get by the way?
[lx72bkt] (score 2, diepte 2) I’ve logged about 600 miles on them so far. They are athletic type shoes. It sounds like you may want something more work oriented. I don’t think they would offer the protection you need from what it sounds like.
[lx7mcyc] (score 2, diepte 1) I also have New Balance 880. Little on the heavy side but are great for walking. I need extra Wide width and ended up getting XXW. Love them.
[lx6xvwf] (score 2, diepte 0) Hoka Clifton 9. Size up.
[lx70ter] (score 2, diepte 1 OP) The steel toe shoes were listed as hiking shoes when I got them off the clearance rack. I don't usually go the steel toe route   due to the pain I get from wearing them but they were the cheapest not slip shoes at the time. I usually wear my shoes until I can't no more, these are about a year old. I don't need as much foot protection now as I did when I first got them due to changing departments (I worked in area where it was common to have spills of boiling water and oil now I work in the warehouse retail department)
[lx752r2] (score 2, diepte 1 OP) I don't have a union at my work since technically my job is the back end of retail store and since I log about 2 to 4 hours out on the floor I'm classed as regular labor instead. We don't do work shoes at my place as long as you don't wear Crocs or open toed they don't care. The reason I have steel toe shoes is because I got them before I transferred location, the original location I was at often has boiling water and oil spills and these shoes were a must for safety. Also boots are pretty hard to find since my calfs are bigger than what most people my shoe size has and the never have my size in men's shoes or I'd shop men's since that have bigger calfs
[lx6v6iz] (score 1, diepte 1 OP) Is there a difference in the type of Phantoms? Also how much grip do they have on the bottoms? I often push/pull 400+ pounds up/down a steep hill and have found that shoes with more grip make it easier to do.
[lxb7vb2] (score 1, diepte 2) There is a difference in the shoes ToPo offers for walking/running.  The Phantom model (aka one of the shoes they offer) is a good daily driver if you will. The 3 indicates it’s the latest model of the Phantom. Moderate traction. Pics of it on their website.
[lx6usil] (score 1, diepte 1 OP) I've heard of those, they look a bit on the lighter side? Do they do good on icy areas? I work out of a freezer about 2 to 4 hours everyday and the freezer tends to ice over more often then not
[lx6wwx2] (score 1, diepte 3) These are the ones I have. Loud but comfy. https://a.co/d/eKgAX2X
[lx6zmj3] (score 1, diepte 4 OP) Loud doesn't really bother me, but I'll think it will surprise my coworker since I'm a very quiet walker. Can't tell you how many times I've accidentally scared people just by walking up behind them and saying hi lol
[lx6zp4o] (score 1, diepte 3 OP) I'll definitely give them a try then
[lx740x1] (score 1, diepte 3 OP) Not really I walk 9 miles on average every day and only 3 of those miles are from work, I more needing something with elements resistant the add grip is a plus but I've had my shoes for a year now and for the past three months they've been nothing but smooth bottoms. So extra grip on the bottom is a luxury
[lx6z8w1] (score 1, diepte 1 OP) I'll definitely try that my nearest running store is 15 miles one way since I walk everywhere I'd have to save up for a Uber which is close to $30 one way in my area and I'm not good at walking that well
[lx74hbb] (score 1, diepte 2) Will send you a PM.
[lx6yugv] (score 1, diepte 0) These aren't regular walking shoes if you're wearing them at work. Have you considered going to red wing.  I haven't needed those kind of shoes in a while, but I know they make decent steel toed sneakers now. I would check out what's available from that end before I bought a traditional walking shoe. Good foot protection is important if you might lose a toe.
[lxicu0v] (score 1, diepte 2) I've been wearing keen steel toes for years,  very comfortable.
[lx71eh3] (score 1, diepte 1 OP) I've never heard of that, I thought shoes depended on what you needed them for. I'll definitely remember that going forward. I'll be the first to admit I keep my shoes until they are thread-baren  My current shoes have holes in them letting fridged water in and part of the metal in them is scraping the top of my foot which is why I'm looking for new ones.
[lxdrkjo] (score 1, diepte 2) My first thought based on your needs was also Merrill. They’re a little more rugged than your average running shoe. Many of their shoes are waterproof as they’re made for outdoorsy activities. They’re incredibly well made and quite comfortable
[lxgsqqj] (score 1, diepte 3 OP) I'll definitely try them my current shoes are hiking sneakers I'm not sure the brand they were originally waterproof but their over a year old so I've probably done about 3,000 Miles on them with about 1,000 in water and another 1,000 in ice. There good shoes but they often hurt my heel and ankle. The water coming in started about a month ago and I got trench foot due to it
[lx71ns2] (score 1, diepte 0) Love my Vessi. Waterproof and crazy comfortable even with long distance and hours of wear.
[lx73a8v] (score 1, diepte 1 OP) I'll look into them, waterproof is a must feature for me since my area has eight different rainy seasons and I've gotten trench foot a few months back and that was not fun
[lx747gj] (score 1, diepte 2) Honestly most comfortable shoes I’ve ever owned, hands down.
[lx75dsg] (score 1, diepte 3 OP) That's a plus comfortable shoes are always a luxury for me
[lx7389s] (score 1, diepte 0) If you work in a semi-warehouse, see if either your work or your work union reimburses for work shoes/boots. Also, you get a lot more mileage out of shoes/boots with a good fitting orthopedic insole. It's also better #or your feet.
[lx75oq0] (score 1, diepte 0) New Balance 990V6
[lx7bp20] (score 1, diepte 0) Go to a local running store and have them fit you. Try on a bunch and see what feels good in your feet. I cant recommend brands or styles because I can inly tell you what works for me.
[lx7d3s2] (score 1, diepte 0) Have to looked into Sketchers?
[lx7d57z] (score 1, diepte 0) Don't sleep on waterproof lightweight hiking boots. I got some on one of the many Eddie Bauer sales for a good price. They were cheaper than Hokas and the tread holds up way better. 

I bought Hoka Speed Goats in early August. They are great, but the tread is 50% gone. Granted, I did hike 15+ miles for a few days right after I got them in the high desert. And I also walk around 10 miles a day at home. They are great shoes, but I feel like they wear out too quickly. Will I buy them again? Absolutely. I good shoe is crucial. However, I will spend additional time in my hiking boots. I'll need to anyway now that it's getting cold and snow will be here soon.
[lx7e47s] (score 1, diepte 1 OP) One of my issues with boots is finding them to fit my shoes size and still fit my calves. Women boots have slim calves but I don't, I'd shop men boots but they never have any in my shoe size which makes it hard to find the right fit. Don't get me wrong I love using boots but finding the right fit usually takes hours and then different stores which I'd have to Uber to (Uber is $30 and Lyft is $25 that's one way) and don't have that kind of money lol
[lx7fonl] (score 1, diepte 2) I understand. The Eddie Bauer hiking boots top out a little above your ankle, so your calves aren't even part of the equation.

Just remember, never pay full price for anything at Eddie Bauer. They have 50% off sales maybe twice a year. I also believe they have free returns. I order online.
[lx7d5kg] (score 1, diepte 0) Brooks are goated.
[lx7h7rp] (score 1, diepte 0) Rei lowa renegade in winter.
[lx80zch] (score 1, diepte 0) I do 10k miles a day in Brooks and they last me about two years.
[lx8e3fu] (score 1, diepte 0) I wear Merrils mostly, and find them to be both comfortable and long lasting. Keep an eye on Amazon, they regularly go on sale.
[lx8xo8a] (score 1, diepte 1 OP) I'd have to buy a second set of shoes if I did that since Crocs are against the dress code
[lx8tj6i] (score 1, diepte 0) Go to a running store and let them help you. They will look at how you walk, type of feet and will help choose the right shoe!  Made a world of difference for me!!
[lx8xre4] (score 1, diepte 1 OP) I will look into that
[lx99mtb] (score 1, diepte 0) Brooks
[lxa0lwu] (score 1, diepte 0) Really,  you need at least a few pairs. And top notch insoles. I try to make mine last as long as possible, but even vibram soles breakdown if you walk enough. If you walk and hike enough, you realize how important footwear is for protecting your knees and ankles. And that lesson can be hard earned if your knee pain becomes chronic.

Some brands I use are Superfeet (insoles),  Merrill, Oboz, Asolo. Your budget is probably too low. Life is expensive now...
[lxa0len] (score 1, diepte 0) Really,  you need at least a few pairs. And top notch insoles. I try to make mine last as long as possible, but even vibram soles breakdown if you walk enough. If you walk and hike enough, you realize how important footwear is for protecting your knees and ankles. And that lesson can be hard earned if your knee pain becomes chronic.

Some brands I use are Superfeet (insoles),  Merrill, Oboz, Asolo. Your budget is probably too low. Life is expensive now...
[lxd4dzj] (score 1, diepte 0) Maybe a hiking shoe would be best?  I have a pair of Columbia hiking boots (come over my ankle) and a pair of Merrill hiking shoes (more of a sneaker fit but with a hiking sole).  They’re both water resistant, I think frost resistant but I usually wear wool socks too in cool weather (which I recommend).  They have thick soles that can go over any terrain.
[lxdt0kt] (score 1, diepte 1) Or a “trail running” sneaker might be a good option. I find typical hiking shoes to be too stiff, but trail running ones are more of a sneaker/hiking hybrid.
[lxffh0u] (score 1, diepte 2) Yes, my Merrill’s might be trail running sneakers.  I don’t remember the model.  But something more durable and weatherproof meant for hiking seems like it would fit his needs.
[lxgrtvd] (score 1, diepte 2 OP) The shoes I currently have while steel toe are hiking sneakers I've had them for over a year now so they're definitely shoes that last the only down side is my heels and ankle constantly hurts
[lxj7rfk] (score 1, diepte 0) Asics Gel Venture 9 (10/10) $60 on Amazon. I've tried Hoka 8/10, on cloud 5-6/10, brooks adrenaline 8/10,  brooks ghost 15 8/10, brooks ghost 16 9/10, altra 8/10. The asics come in higher top too.
[nai4bil] (score 1, diepte 0) i got really bad walking shoes and almost got trench foot
[lx8lsm5] (score 0, diepte 0) Crocs.

There’s a reason why a lot of Healthcare staff wear them, because they’re comfy af when walking and standing all day.

=== THREAD 1ul4jzl ===
SUBREDDIT: r/Mommit
DATUM: 2026-07-02  SCORE: 0  REACTIES: 55
TITEL: Heel prick test: normal to take over 20min and baby crying
POST (source_id=post):
First baby. Had the heel prick test today. Didn’t know what it was. Phlebotomist came around to our room. Told us what it was. Seemed straightforward. Warmed up baby’s heel. Pricked a hole. So far so good. Then proceeded to squeeze drop after drop painstakingly into a test tube and each squeeze made my baby cry. Then squeezed 12 times each like a long draw/squeeze to get 12 drops on a sheet of paper. Seemed very barbaric to me. I would not squeeze blood out of my own body like that why are we doing this to babies? Why don’t we have easier techniques to minimize pain? Wouldn’t a needle be more humane and faster? I don’t understand why it has to be so painful

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ov195re] (score 89, diepte 0) Yes, that's normal. It sucks, but I promise, it hurt you more than it actually hurt your baby. 

They use the heel because it has a lot of capillaries, so they aren't trying to hit a miniscule vein, and not a lot of tiny bones and tendons, like fingers (which is what we use for adult prick tests. So we do actually squeeze a few drops out of adults for testing too, depending on the test)
 

As for why they're doing it, it's a newborn screening that is looking for rare generic diseases that don't present with obvious symptoms until they're REALLY sick. Things like PKU, where a specific amino acid and certain sugar substitutes are toxic to them, or galactosemia, where they must use soy formula because breastmilk and regular formulas with lactose are both dangerous to them. The overwhelming odds are that it won't find anything, but in the event it does, it'll allow your doctor to get ahead of the disease and help protect your baby.
[ov1a8v2] (score 66, diepte 0) After watching my newborn get an IV line in, I can assure you the heel prick test is far less traumatic than that! Needles in teeny tiny veins are harder to find than a wee heel prick. It does seem it took them a really long time to do it, I feel it took us like 5 mins max.
[ov1b7mr] (score 22, diepte 0) Baby veins are really difficult. Not impossible, but you basically need an experienced NICU nurse to do it. My first needed a blood draw from a vein and guess where they did it? Literally her scalp. They put a rubber band on her head like a tourniquet and found a vein that way. Promise you the heel prick is preferable.
[ov1blp6] (score 18, diepte 1) Because the diseases they test for can kill a baby if undetected, and may not show symptoms before the baby has life altering disabilities or worse. PKU, maple syrup urine disease, CF, galactosemia, SCID, they can all wreck a life if not caught in time, and they're all hard to catch in time without blood tests. And "in time" can be a matter of days for some of them.
[ov1c0ap] (score 16, diepte 1) After watching multiples nurses try to get an iv line in my 8 month old baby, I can promise that’s not a better alternative.
[ov1ears] (score 15, diepte 0) I worked in a large NICU. My only job was to collect blood. If you do a heel stick correctly there is no squeezing. Instead you just flex the baby's foot gently toward their shin to encourage blood flow. The newborn screen (paper with circles) can take a long time and more than one poke if the blood flow isn't good. Heelsticks are far from a barbaric procedure. I had babies that would sleep through it.
[ov1969s] (score 12, diepte 0) Baby veins are very fragile, its not really worth fishing around in there if its not necessary. The heel test was awful for me too, and it felt like it took forever, baby cried alot, and I knew it was for the best, but that didn't make me feel better
[ov1fs2l] (score 11, diepte 1) Thank you. My NICU baby went through a lot worse than a heel prick
[ov1b1de] (score 11, diepte 0) It sucks and I hate it but what you’re describing is within the range of typical experience.
[ov1ge2t] (score 8, diepte 1) Do you literally not know why they do it? Do you think people like pricking your baby for no reason?
[ov1esbu] (score 8, diepte 1) Oh, I had to watch my 11 year old get an IV last month and that was bad, I can't imagine watching it happen to your newborn. I'd be a crying mess! It's harder when they are that young and don't understand what's going on. I hope your baby is okay. 🥺
[ov1gvzg] (score 7, diepte 2) For sure. An hour of failed pokes, then me having to physically hold my baby’s body down with mine while another nurse held his arm down to finally get it in, I’d take a heel prick any day. He was never terribly bothered by the heel, but the various IVs he got were ALL miserable
[ov1khnv] (score 6, diepte 2) My daughter had a blood draw at 2 days old for bilirubin and it sucked ass. OP has no idea lol
[ov1gtr9] (score 6, diepte 2) I always wonder if watching their baby get a heel stick that literally every baby gets is so traumatic, they must have lived a unicorn life until now. Also do they expect their children to never be uncomfortable ever? It's an important test and the benefits outweigh the risks.
[ov1c5b4] (score 6, diepte 1) I was a NICU nurse for a lot of years. I hated sticking scalps but sometimes it was the best option.
[ov1e581] (score 5, diepte 1) Different states have different standards for what gets tested during the newborn screen. My state (Wisconsin) tests for more congenital diseases than any other state, so they filled a small tube with blood since presumably they need more blood to do all the tests. I am grateful for it though, because it saves the lives of numerous babies who would otherwise have serious, life-threatening conditions go undetected.
[ov1buic] (score 5, diepte 0) Totally normal. I just had to take my 11 month old for bloodwork and they did the same thing.

Baby veins are so much smaller and babies wiggle a TON. Way harder and more traumatizing than the heel prick. 

And, babies are just tiny people. Some people bleed more easily and it doesn’t take as long. Some people bleed slower/clot more, so it takes them longer.
[ov1n9ei] (score 4, diepte 0) A newborn cries when you look at them the wrong way...and they can't even see you. The baby is fine.
[ov22ce5] (score 3, diepte 1) It sucks to hear our littles cry, but this screening is incredibly important. There recently was a case in my country where a boy contracted polio. Turned out he had agammaglobulinemia (I have really bad internet connection and can’t spell check, so hopefully the name is correct), a rare genetic condition which causes immune deficiency, as the body can’t synthesize immunoglobulins, so even though he was vaccinated according to the schedule, he had no immunity. The boy was born before 2023, when agammaglobulinemia was added to the newborn screening panel in my country, so now parents get more information about their babies’ health and can act and plan accordingly.

My daughter had to have her screening retaken, because the initial sample was taken when she was in the NICU, and some of her meds rendered the results inconclusive. Understanding the whys and what-fors of the process helped me be less upset about her crying, because it’s a momentary discomfort, but it ensures a better quality of life for her.
[ov1ldvy] (score 3, diepte 3) I'm so sorry for both of you. That sounds horrible.
[ov1jxff] (score 3, diepte 3) I think its just that babies act like its the end of the world and so new parents feel that way too. My daughter had to get heel pricks every 2 hours for sugar checks and by the time it was all said and done she would actually flinch whenever someone touched her foot. 

I know it wasnt the worst thing that was ever going to happen to her, but she didn't and if she'd been my first kid I may have felt more upset by the whole thing.
[ov1of17] (score 3, diepte 4) Getting them every 2 hours and having visible trauma from it is different than what she’s complaining about. My son also got them every 2 hours for the month he was in the NICU plus regular blood sugar checks at home for the first 2 years of his life. He’s no totally non reactive to blood draws or finger pokes which makes me sad
[ov1g2vh] (score 3, diepte 0) Would you rather not know if your kid has a serious disease like cystic fibrosis or spinal muscular atrophy? 

Nobody wants to hurt your kid for funsies. They're just doing their job and it's actually required by law.
[ov1k3wv] (score 3, diepte 0) Talk to a diabetic about your refusal to squeeze blood out of your body. You are taking a very privileged stance right now. Getting an iv in a baby is a lot harder than doing the heel prick.
[ov18n26] (score 2, diepte 0) That does sound excessive. I don’t remember it taking that long at all.
[overb51] (score 2, diepte 1 OP) Thank you for validating my concern
[ov4ha6f] (score 2, diepte 2) Yeah one of my high school friends' kids has galactosemia. Immediately flagged on the screening, they switched to soy formula to be safe while waiting on the confirmation. Confirmation was positive, no lactose for him forever! 

It took 2 blood tests, but he will live a normal life sans milk products. Without that first test, he likely wouldn't have lived a life at all.
[overipb] (score 2, diepte 1 OP) Thank you so much for saying that. That’s what I’d have thought as well to the amount of time and pain it would take. I hate that everyone is comparing their personal pain to a newborn’s pain
[ov19kj2] (score 2, diepte 0) I don’t remember how long it took but I do remember sobbing my eyes out while it got done. Ever since then, my husband and I made a deal that he would take our kiddo to all his vaccine appointments 😅
[ov1quw6] (score 2, diepte 1) I remember reading somewhere that in the 1950s that was one of the expected responsibilities of 'the man of the house'.
[ov4aph6] (score 2, diepte 3) Honestly, I would guess it was way less than 20 minutes, it just seemed like ages to an emotional and postpartum new mom.
[oves1w8] (score 2, diepte 1 OP) Mama I’m so sorry people downvoted you. This is certainly a cruel cruel community of people and I don’t intend to return here again. Several professionals on this thread have admitted that the phlebotomist was unskilled and took an unusual amount of time and effort to draw blood. I hate that people are comparing their adult pain experiences and one-upping the pain their child went through. We should not have to accept cruelty and ineptitude as the only acceptable option to protect our children from future diseases. Obviously we would not have consented to the blood draw and watched our baby writhe in pain if we did not think it was important so I don’t get all those crusaders who are defending the screening itself as if I refused the screening
[ovqwqym] (score 2, diepte 5) Not a bad parent at all. Better you're not there making it worse by your own fear. Sometimes you gotta know when to step out of the room .
[ov1qdw2] (score 2, diepte 3) Yeah my premie <1% baby kept ripping out the IV in the NICU and I was there for one of the placements after both arms were bruised. 

I don’t blame OP, that shit is traumatic, but give me the foot prick all day. They let me hold my youngest!

Premie is now a happy, healthy 3 year old. This too shall pass
[ovfm21b] (score 2, diepte 2) I’m a nurse
[ov1bosc] (score 2, diepte 0) I had an experience like this as well. They didnt warm her heels up at all just squeezed and pressed as she SCREAMED. Her feet were bruised for days. Next time around they used the warming pack and it was much simpler😢🥺
[ov1bter] (score 2, diepte 0) My first baby, his sample kept coagulating before they could do what they needed to do with it. I swear, they came and squeezed his heels a minimum of 20 times over our one week NICU stay. He is seven years old now and has shiny little scars on the bottom of one of his feet. They never did get the sample.
[ov1dhxu] (score 2, diepte 0) I had to take my son to the lab 9 separate times to have his blood drawn correctly for his lead test. Either he didn't give enough blood, the sample was compromised because of how long it took to collect or they couldn't find his veins. 

We tried both methods and both options were terrible.
[ov1q8j1] (score 2, diepte 0) Honestly…I’m a NICU nurse and if I have labs and a PKU to do I do two lancet pricks at once in an x so this doesn’t happen.  The babies normally don’t even respond the actual lancet they do not like the squeeze.  On top of, and regardless of that, when you need to squeeze that hard and for a long time, the labs are all messed up because you have fucked up the blood sample.  When they take labs on your baby, they should only be collecting large drops of blood and letting the foot refill before squeezing again.  A full CBC tube takes, at most, 3 squeezes, lites 1.5.  A PKU is hard when you are not good at them but, again - at most- 6 squeezes.  It honestly sounds like this nurse didn’t know how to do labs/a pku.  She was probably new and you being there was probably making her nervous, so she didn’t want to stick again, when that’s what she should have done.
[ov1qcf3] (score 2, diepte 0) The regular heel prick test at the hospital wasn't an issue for either of my kids - they just needed a few drops for the test to get wiped on a card, but my youngest needed to get a blood test done when he was a few weeks old, and that involved filling a small blood test tube from blood squeezed out of his heel which was slow and did take close to 20 minutes of him crying and me being unable to nurse him.  Does your kiddo have some signs of jaundice or other complications?  My eldest has had IVs put in and while those were painful, we got lucky and had stellar pediatric nurses who made it look easy compared to the heel blood draw, but those IVs came with their own care complications.
[ov1tnt4] (score 2, diepte 0) If done correctly, big blood drops quickly fill up the collection tube or become the drops needed for a Newborn Screen. After the poke, it would never take more than 30 seconds to collect the blood unless there was an issue. 

\- NICU/Newborn Nursery RN who has done hundreds of these tests
[ov1u6gy] (score 2, diepte 0) The heel prick sucks but blood draws on newborns are 10x worse. My last baby had a false positive on her newborn screen that resulted in needing a crap ton of bloodwork done after and it was rough, and this came after her NICU discharge which was even rougher 😩

Out of my 4 though, some have taken longer and some shorter for the newborn screen. It’s sucked with all.
[ov226m6] (score 2, diepte 0) Tell me you didn't have gestational diabetes without telling me you didn't have gestational diabetes. 

I had to milk my fingers many times. It's completely normal. 

They don't want to poke another hole due to risk of infection.
[ov22etl] (score 2, diepte 0) It's normal. My son had to have heel prick tests weekly for a few weeks as his bilirubin was a bit high, while also wearing an oxygen tube he hated because half of all kids born here need help breathing from the start as we're at a high elevation. He almost ran out of spots on his feet to prick and the nurses felt real bad. This is how they take blood, and while it sucks, it needs to be done. The start of babyhood was not fun for anybody here.

And needles aren't necessarily less painful, his first vaccines made him so upset that he forgot to breathe and turned blue as he ramped up a big scream and cry.
[ov19a9v] (score 1, diepte 0) That’s a very long time I only remember it taking a few minutes but my midwife only squeezed blood onto the paper they didn’t fill a whole tube 🤯
[oveukn2] (score 1, diepte 2) Yeah some of these comments are strange.. you got the test done so obviously you understand the importance, and the comparing stories about how their babies had it so much worse is weird you only asked a question, you aren’t taking away their suffering; glad their babies are okay but this wasn’t the place to compare one babies suffering to another (not quite sure there is one tbh 😅) 

I know I cried when my baby got it done and if that makes me a sook then so be it 🤷🏻‍♀️ 

Hopefully your little one is feeling better Op don’t listen to some of the comments on here 💗
[ovfgf9h] (score 1, diepte 2) It's ok! It's reddit so I knew it was coming :) I highly recommend local mama Facebook groups,   super supportive!! But yeah! It's so crazy that they really do nothing to prepare you for it, they make it seem like it's going to be super quick. I thought maybe it was just my first that took 20 minutes too but no, it took a long time for both of my babies. It's not "dramatic" to not want to inflict pain on your newborn baby and I totally feel your pain!!
[ov1qcsx] (score 1, diepte 4) It sounds kinda bad, but I’m really glad that I’ve only been there for two of the IVs he’s had placed. Idk if it would help to have me there or not but they are awful. Call me a bad parent but I would much rather come back in the room when they’ve got him calmed down afterward
[ov1kyv7] (score 1, diepte 4) Did you have a big baby? My daughter was 9lbs 14oz and they had to check her sugar every 2 hours
[ov1oitm] (score 1, diepte 5) Mine was tiny and they had to check every 2 hours cause it was too low!
[ov1us38] (score 1, diepte 4) To be fair, for them it kind of is the end of the world. They’ve been cozy in mom’s belly for nine months, we’re just unceremoniously expelled from the only place they’ve ever known, and now they’re getting jabbed with a needle and having their foot squeezed. 

Don’t get me wrong: the test is still really important and needs to get done. But it’s okay if it’s hard to watch.
[ov4befh] (score 1, diepte 3) It sounds melodramatic to me too, but I would give a new postpartum mom a break on this. I felt so weepy and fragile after a difficult birth.
[ov1s14m] (score 1, diepte 1) Yep, IV in my 5 day old was heartbreaking to watch.
[ov1doaz] (score 1, diepte 0) Yes and it sucks
[ov1lcp8] (score 1, diepte 0) My second kiddo took like 3 pokes to get all the circles on the card filled out. He was crying and it was so hard.

Then later I changed his diaper and he screamed way louder from that. It helped me a LOT to have that perspective
[ov1lnh3] (score 1, diepte 0) My husband near lost his mind during the heal prick. Our boy was premature and barely weighed 5lbs.   
I was ok- but it did seem to take too long-and the squeezing!
[oveq8mz] (score 1, diepte 1 OP) Ok thanks
[oveqlqa] (score 1, diepte 1 OP) Finally!! Thank you so much for chiming in!! This is exactly what it felt like. After my own terrible experience with blown veins in both arms and infiltrated IV in L&D AND MULTIPLE OTHER BOTCHE PROCEDURES, thank you for validating that skill and technique can make a world of difference.
[ovfd2t4] (score 1, diepte 2) Yes of course they 100% do!  That being said, everyone is new at some point and the only way to gain skill and develop technique is to do it over and over.  I remember being so nervous when parents would watch when I would do bloodwork! It’s not an easy thing to do when you are new and still figuring it all out - especially with an audience!  I promise no lasting damage was done and I’m serious when I say that it was not extraordinarily painful!  Babies generally are angry and fussy when you restrict their movement :).  Often times babies will sleep through bloodwork but will scream and cry when we take their temperatures under their armpits - because we have to hold their arms down to get a reading!  Your baby was likely more annoyed they their sleep was being disturbed and the fact that they just wanted their foot back, than about the actual bloodwork!
[ov210eh] (score 1, diepte 0) When they did this with my 2nd & had to "prick" her second heel to get enough blood & just about punched the nurse.  Nothing gets this anxious protective mama bear activated like a screaming baby.
[ovepx7n] (score 1, diepte 1 OP) So sorry to hear that mama :( it is really cruel
(16 reacties met lagere score weggelaten)

