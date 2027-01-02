# Label-batch batch_0407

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
Schrijf het resultaat naar `batch_0407.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1ajnwt4, 1k3cm15, 18p82u1, m81xmm, g5ah4h, 1uhg3rd, 1nrhu4v).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ajnwt4 ===
SUBREDDIT: r/WorkBoots
DATUM: 2024-02-05  SCORE: 63  REACTIES: 30
TITEL: Danner bull run soft toe
POST (source_id=post):
Unfortunately thorogoods isn't too kind to my feet because of how weirdly wide they are around the toes but damn are they nice to look at. So ended up having to buy some danners I walk about 13 miles a day, had to switch out the insoles to some cruvs first time using both brands so far I'm pretty happy with them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kp3u29m] (score 11, diepte 2) I’m on team Thorogood & also own Red Wings, & Ariat. But if you want to see bizarre & cult status checkout r/redwingshoes
[kp3by23] (score 7, diepte 0) Thorogood is easily the most overrated work boot.. it's almost like a cult
[kp2nfh0] (score 6, diepte 0 OP) Weirdly narrow not wide
[kp37uw3] (score 4, diepte 0) Danner’s flexible wedge sole and soft leather are a winning combination.
[kp3ijb8] (score 4, diepte 1) They make solid work boots but yes the obsession is bizarre. At my work we have about 50 people and no one wears Thorogoods. I think the cult like feeling is just mostly with this group haha
[kp3uf9m] (score 3, diepte 0) Ive got some thorogoods i want to like, but same issue, too damn narrow in the toe. Ill have to try these out.
[kp3j31z] (score 2, diepte 2) Yeah I'm not saying there crap but on reddit it's insane the praise. I've worked all over the US mainly heavy industrial and most of the people I see wear thorogood are ironworkers.
[kp3norj] (score 2, diepte 3) Same up here. I’ve had a pair before and they were very comfortable but with my line of work the wedge sole does not really work out
[kp3vrek] (score 2, diepte 3) I mean I can almost understand the redwing page being die hard fans, it’s just weird that this is a general work boot page and all you see is pretty much one brand.
[kp3ppc2] (score 2, diepte 1) Not at all, boo this man!!!
[kp3pn8l] (score 2, diepte 0) Matches your uniform!
[kp3quja] (score 2, diepte 0) I have those same boot, I’m very happy with them
[kp3s26o] (score 2, diepte 0) I have these boots and prefer them over thorogoods and red wings. I find them to be more comfortable for my feet and barely any break in.
[kp5ir28] (score 2, diepte 1) Buy wide and then have them stretched by a shoe shop. It really helps.
[kp49igp] (score 2, diepte 0) I got the bull run Chelsea’s, def more comfortable than my thorogoods or red wings
[kp4aj0n] (score 2, diepte 0) Danners made in USA
[kp4qzpb] (score 2, diepte 0) Have a pair but the round toe and love em. Great boots
[kp4skmw] (score 2, diepte 0) I went with the christy toe, fantastic boots. More comfortable than my new balances although they’re not nearly as light 😂
[kp5ilda] (score 2, diepte 0) I buy wide Thorogoods and take them to get stretched….then they are perfect for me. I suggest maybe paying the $15-$20 for a cobbler to custom fit them for you next time. 

I had Danners in the past and I wasn’t impressed. Left them in the truck for too long and the sole separated from the boot from the heat. I contacted them and all the did was give me a credit towards new boots.
[kp65qxk] (score 2, diepte 1 OP) I might try that because I did like them but I have a wide duck foot and I I felt like I would eventually be stepping on the stitching and welt itself
[kp94jqu] (score 2, diepte 2) Try the carolina AMP us boot. Very similar to thorogood but much wider toebox.
[kp659ti] (score 2, diepte 0) Thorogoods are a hit or miss honestly, their QC seems to need some work but luckily my pair has been great to me
[kp6b7th] (score 2, diepte 0) What insoles did you put in them? I have the same boots with different leather and I need some different insoles also.
[kp7ohz2] (score 2, diepte 0) I bought a pair too. They look good but first puddle I walked in up to my laces I immediately felt water on my socks.
[kp8pxgc] (score 2, diepte 0) Danner boots are the best!!! I haven’t worn any other brand in 30 years!!
[kp3f3xt] (score 1, diepte 1 OP) I mean if they actually fit me I could see myself liking them more. I think they are a better looking boot but I'm in Texas so the thinner leather will be more comfortable in the summer in theory
[kp6rhrs] (score 1, diepte 3) I agree , as someone that wears boots daily for work I don’t get ppl infatuation with boots for fashion .  If I had the option for some nice trail runners for work I would wear the shit out of them
[kpa5cml] (score 1, diepte 3 OP) Right on thanks for the recommendation
[kp6cx00] (score 1, diepte 1 OP) The cruv heal neutral arch it's on Amazon for like 25 bucks I think
[kp6cq5z] (score 1, diepte 0) cool tattooo
[krkxcmt] (score 1, diepte 0) Don't wear them in the rain they will start to smell like cat piss. I have 5 pairs of bull run mock toes and Chelsea's with the wedge sole. All smell bad. ITS THE OUTSOLE. Love them besides that.
[krlioh5] (score 1, diepte 1 OP) WHAAAAAT?! That's crazy I've cleaned them twice already with saddle soap and water and had one rainy day with them and haven't had any issues like that yet. I hope that doesn't happen
[kuteqfr] (score 1, diepte 0) Isn't it too warm inside them?

=== THREAD 1k3cm15 ===
SUBREDDIT: r/nursing
DATUM: 2025-04-20  SCORE: 1  REACTIES: 30
TITEL: I need new feet!!
POST (source_id=post):
Anyone here with feet problems?? I was born flat footed so my feet already hurt as it is, but working 100+ hours 6 days a week in healthcare is really starting to wear me down and no I can’t just stop working as much so that’s not an answer. I’m not cheap either so any recommendations are appreciated although I have tried custom insoles, I’ve been professionally sized I’ve tried hokas, and on clouds. I’m going to try some toe socks I’ve heard from someone before that they help? But I’m pretty much at my last resort I have no idea what to do. My feet are on fire everyday and ofc I don’t really have time to rest them hence the hours I work. Please please any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mo14pxh] (score 7, diepte 0) Insoles aren't always the answer by themselves. I'd recommend podiatry assessment not just for insoles but for other reasons why your feet hurt and other interventions that may help. Also a PT for overall body mechanics to see if other things are contributing to your foot pain. Good luck!
[mo1580q] (score 6, diepte 0) My biggest help on the floor were compression stockings.
[mo162n8] (score 3, diepte 1 OP) Those are some good suggestions, I’ll be looking into that, thank you!!
[mo1b0uw] (score 2, diepte 3 OP) Haha I really don’t have energy but I need to do it. I hope I can cut back soon as well bc I’m burning out and I’m young, that’s a good idea though I always forget that other parts of the body can contribute to the pain. Thank you
[mo1bxt9] (score 2, diepte 4) Best of luck to you! Hoping you’re at a “reasonable” 60 within a year or two lol
[mo164rp] (score 2, diepte 1 OP) Added to cart haha thank you!
[mo16hla] (score 2, diepte 1 OP) I don’t, that’s a good idea though I will check them out, thank you!
[mo17jn1] (score 2, diepte 3 OP) Wow that’s great! I’ll be adding that to my Amazon cart haha thank you!!😊
[mo1b2td] (score 2, diepte 2) No im saying commercial insurance. But yes podiatrist can really help and find resources or event recommend other OTC products that may work for you
[mo3ujdl] (score 2, diepte 2) One thing I would recommend too is to go see a podiatrist or sports med doc, there could be something else going on. They can at least do an X-rays to make sure everything is okay. They’ll also be able to suggest some treatments for you.
[mo1ar27] (score 1, diepte 2) My brother’s fiancé had a lot of foot related issues, and strengthening her hips through PT ended up helping quite a bit. I don’t know how you even have the energy to look for solutions working those kind of hours though lol, hope you can cut back at some point!
[mo15dua] (score 1, diepte 0) Do you wear your custom insoles with the work sneakers?
[mo16bvq] (score 1, diepte 1 OP) I do, although they are about 3 years old so maybe it’s time for new ones?
[mo16zp6] (score 1, diepte 2) It sounds like you could use a new scan for them and go to a store like Fleet feet where you could get assessed for fit and try on a bunch of different shoes. Also wear compression socks too.
[mo17cxv] (score 1, diepte 3 OP) Yes you are right, I’ll definitely be trying that, thank you!
[mo17vm6] (score 1, diepte 4) Check out the r/flatfeet sub as well!
[mo17y5g] (score 1, diepte 5 OP) Okay☺️
[mo161s2] (score 1, diepte 0) Do you wear any supportive footwear at home? That helped a lot for me in addition to custom orthotics with good supportive shoes outside of home. I wear Finn comfort sandals at home all the time (same maker as Birkenstock I believe), custom orthotics in Sauconys daily outside and at work. I still get pain here and there, also need to do stretches for your feet.
[mo163bs] (score 1, diepte 0) Definitely in the same boat as you. Today I just bought Skechers Max Cushioning Elite Sneakers and I’m testing them out for a few days. So far I’m really liking them because of the cushion. Last year I bought New Balance 574 Core shoes and I loved them but they are more for casual wear. They lost their comfort within 3-4 months but that’s probably because I wore them on the daily.
[mo16q5q] (score 1, diepte 1 OP) Okay I will definitely give them a try, I’m happy to know you found something that helps you! Thanks☺️
[mo169v2] (score 1, diepte 0) Have you tried red light?
[mo16v2l] (score 1, diepte 1 OP) Like red light therapy? I wasn’t aware that was available for feet.
[mo1799n] (score 1, diepte 2) Yes! I bought  panel on Amazon. I use it for my face and feet for different reasons lol. My friend who is a physical therapist has been using it for years with her clients. It does seem to be working pretty quick
[mo19oza] (score 1, diepte 0) I think insurances sometimes pay for custom orthotics every so often. They make a world of a difference to some people! 
Foot pain sucks. Its just constant and nagging. 
Also if you see a podiatrist they can help you find like stretches and custom braces or injections that can help (yes the foot PT sucks and its annoying it it does help a little)
[mo1k7ef] (score 1, diepte 0) I’ve tried everything…  always wear compression socks, seen a podiatrist/sports med doc, hokas, steroid injection, etc.

Honestly I’ve given up and accepted I’ll always have some degree of feet pain. Something that significantly decreased the pain though is wearing supportive/recovery sandals (oofos is the one I wear but hokas has a version) while bare feet in the house. Also on my days off, I’m more mindful if my feet start hurting I don’t push it too hard. I also started wearing orthopedic sandals and shoes or at least at a minimum supportive shoes. I used to wear the most non supportive sandals that were cute. That’s totally gone now 🙁
[mo2dlp8] (score 1, diepte 1 OP) You’re so helpful thank you.
[mo3zyo8] (score 1, diepte 3 OP) I don’t have insurance unfortunately😣 but I will definitely be going to get some scans done and see what they can do! ☺️
[mo1r1py] (score 1, diepte 0) The biggest red flag I see there is 100+ hours a week on your feet, that will kill your feet really quickly regardless of anything else
[mo2dt0f] (score 1, diepte 1 OP) Oh I know, I don’t like it anymore than you like hearing it haha.
[mo1a1p7] (score -1, diepte 1 OP) Unfortunately I make too much for any free/affordable insurance 😣 I’m going to find a new podiatrist and see what they can do per your recommendation, thank you ☺️

=== THREAD 18p82u1 ===
SUBREDDIT: r/Nurses
DATUM: 2023-12-23  SCORE: 10  REACTIES: 30
TITEL: I need help finding shoes that are wide in the toe area & for my plantar fasciitis!!
POST (source_id=post):
I don’t know where else to post this but….

Hello, I am an aide (almost nurse 😉) at a hospital and I am constantly on my feet for 12 hours 3-4 times a week and my feet are killing me. I currently wear new balance and they are okay but the toe part is so pointy that my big toe and pinky toe are blistered from all the walking. My shoes aren’t tied too tight and they are aren’t too small or too big. 

I basically need a shoe that has room for my toes that also supports my feet and helps the plantar fasciitis. 

Thank you in advance!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ken4384] (score 12, diepte 0) Hoka
[kemwfa5] (score 8, diepte 0) Go to a running store and let them fit you and suggest shoes.
[kemuwsk] (score 6, diepte 0) Dansko's were a god send.  Only think I could be on my feet 12+ hours without discomfort!  They have a new kind w soles that are like a heaven
[kencwzm] (score 6, diepte 0) I love Brooks. But you need to go to a shoe store and have them measure you and try on different pairs to see what works. No one on here is gonna be able to tell you what is going to work for you. Hoka, for example, makes a great shoe that’s always highly recommended but they literally don’t fit my feet. It’s just how my feet are shaped. Going to get fitted for a good shoe is your best bet.
[kenlnvj] (score 4, diepte 0) No to most of these. Per my research, there is Topo, Xero, Altra. There are more brands but they often have less cushion
[keovhj6] (score 3, diepte 1) These were some of the least wide shoes Ive ever tried on
[kene2lh] (score 3, diepte 0) Hoka Bondi 8 style. Total lifesaver
[kenhigz] (score 3, diepte 0) I wear exclusively Alegria for Plantar Fasciitis. I have no pain working three 12’s a week wearing this brand for the past 10ish years.
[kenr9hi] (score 3, diepte 1) altra also great
[ken81dk] (score 2, diepte 0) SAS shoes and an insert. Pricey but effective.
[kenr164] (score 2, diepte 1) I wear Topo shoes as a wide footed nurse and I love them!
[kepdbuk] (score 2, diepte 2) Agree with this. Started wearing Altras a few weeks ago. The wide toe box has really made a difference for me.
[kenqzn7] (score 2, diepte 0) Crocs and compression socks worked wonders for me
[keols2m] (score 2, diepte 0) Kuru's have the largest toe box ever. I had to actually go down a size. I measure right at a 6.5, but they are too snug because of width. With kuru, I had to get a 6.
[keoqppq] (score 2, diepte 0) Brooks Ariel. I found them after I went to a small independent shoe store and they fitted me properly. The Ariel model has extra stability for the heel and support for the arch.
[keovj5y] (score 2, diepte 0) Brooks Ghost are wide at baseline, but come in wide options
[keoz7fw] (score 2, diepte 0) I switched to a wide width to accommodate a bunion.  New Balance does offer a wide width in most styles.  If you are skinny and your heels are narrow, this may not be helpful to you.

For plantar fasciitis:  I tried several different OTC orthotics and even went to a running shoe store for advice and fitting.  Nothing really helped until I saw a podiatrist and got fitted for custom orthotics.  My insurance paid the majority of the cost, but it was still $150 out of pocket (this was 20+ years ago, so…).  

In spite of the expense, I bit the bullet and also followed the podiatrist’s instructions for putting on my shoes (with orthotics) when I got up and wearing them at all times (unless swimming of course!). No going barefoot in the house.

I’d been dealing unsuccessfully with PF for at least 2 years.  Within 6 months of getting the orthotics the plantar fasciitis was gone and it’s never returned (knock on wood).  I wore the orthotics all the time for several years, but don’t use them any more.   I made the decision that my feet were so necessary to me for working that the cost was worth it.  I’ve never been sorry and would do it again if needed—although it would probably cost a lot more.

PF is often associated with being overweight (I definitely was overweight).  If that applies to you, losing some weight may also be helpful.  Just throwing that out—I didn’t lose weight even though I did use the orthotics.  But currently I’m working on weight loss with the goal of easing the load on my knees as well as my feet.  Fingers crossed!
[kf07579] (score 2, diepte 1 OP) I lost a bunch of weight last summer and I honestly think that is what did it. It hurts to lay on my sides maybe because I don’t have a lot of cushion on my nerves anymore?? I’m going to try and go to a podiatrist. I do not have health insurance rn but once I graduate in April I’m going to try everything I possibly can to get some insurance and get my feet looked at. I actually don’t know it it’s plantar fasciitis but I asked a nurse at my job and she said what I’m describing is PF. It’s this deep aching pain in my heel and it’s so painful that I physically can’t walk after my shift and it hurts all the way up my legs. My mom does have it too. I appreciate everyone’s help. This platform is so nice. 💕
[kep7nnq] (score 2, diepte 0) Brookes, hokas, danskos (they have several styles that come in wide), Allegria
[kepnli3] (score 2, diepte 0) Hoka. 

Widest toe box I've found.

Feels like wearing really ugly clouds


Only shoes Ive purchased thay Ive been able to wear to work without breaking them in
[keprj69] (score 2, diepte 0) Altra!
[keqlibj] (score 2, diepte 0) onclouds
[keqt7wg] (score 2, diepte 0) I have been wearing Dansko clogs for 30 years.
[kere325] (score 2, diepte 0) Zappos. You can sort by sizes. Best place to find a variety of non-standard size shoes. And you can easily return them super easy.
[kerhkvd] (score 2, diepte 0) I recently bought Birkenstock Boston and for the first time ever , I felt zero pain when I was done with a 12 he shift
[kesnsbz] (score 2, diepte 0) Physical therapy ftw
[ketuuwb] (score 2, diepte 0) I have an unusual suggestion. Vans ultra range!  They are super comfy and work for my 16hr shifts. They have a wide toe too! Try em on at the store and see if u like them first cause there more expensive than other vans.
[key0hms] (score 2, diepte 0) No to all the Hoka, brooks, Nike, ASICS, new balance, on cloud, no no no.

Altra has wide toe box for natural toe splay and no elevated heel. They are the best. Get em and let your feet expand and flex naturally, not in a foot prison.
[kf3pson] (score 1, diepte 1) Perfectly said
[l7bf8gu] (score 1, diepte 1) Which Hoka specifically?
[l7dr52v] (score 1, diepte 2) I have the Bondi 8 hoka shoe. I love them as they are pretty wide and have room for my toes to stretch a bit. So far they have been the most comfortable wide shoe I've purchased. Hope this helps.
[ken7jkj] (score 1, diepte 0) Clark’s. Several styles have a wide toe box.
[kenc438] (score 1, diepte 0) i wear xero
[kf07jcd] (score 1, diepte 1 OP) Thank you so much! I will do that asap!!!
[kf07e9f] (score 1, diepte 2 OP) I just bought Hokas but will return and get the altras, those look heavenly!! Thank you all for your help!
[kf3q001] (score 1, diepte 3) Alright ...you're welcome 
Wish you Merry Christmas
[kenrvn7] (score 1, diepte 0) I have Dansko mule/clog type things and they work well for me
[keo3teb] (score 1, diepte 0) Oofos for the win!
[kf1at6r] (score 1, diepte 2) Also:  buy and wear support socks while you’re working.  Knee-high.  It will help your legs.
[kezxg7s] (score 1, diepte 0) Dansko clogs have nice big toe boxes. If you want an athletic shoe, Topo makes a very plush shoe with a roomy toe. I haven’t had plantar fasciitis in several years, but a big part of that is that I also won’t wear cheap, unsupportive shoes outside of work either. In the mean time, while you’re trying to recover, look up “low dye taping” and tape your feet up with some fabric athletic tape. A podiatrist taught me how to do that a long time ago, and it has helped me literally more than anything else a physician has ever taught me.
[kf05e2j] (score 1, diepte 1 OP) Omg yes! I’ll do this!!
[kf29lhp] (score 1, diepte 0) Hoka’s!
[kvw9vd8] (score 1, diepte 0) I work in the airline industry and walk 10-12k steps a day and stand my entire shift of 10-12hrs. The only ones that have worked for me are Alegra shoes with high arch insoles that keeps my plantar fascitis at bay
[kemsjsu] (score -1, diepte 0) Clove

=== THREAD m81xmm ===
SUBREDDIT: r/Residency
DATUM: 2021-03-18  SCORE: 25  REACTIES: 30
TITEL: How to manage aching feet
POST (source_id=post):
Hello all,

I am about to apply to a surgical residency and am having problems with my feet aching from standing. I have hung around the OR at my home program and after some long cases my feet would hurt. I was wearing my super comfy tennis shoes during these procedures. I purchased very ugly shoes (Merrell Encore Gust 2) I heard would help prevent this and compression socks. I broke them in over the course of two weeks and then wore them on my first surgical externship. I have been standing tons during this externship and my feet are still killing me. They hurt throughout the day to the point that I am constantly thinking about how badly I want to sit down. Hardly anyone else around me (nurses, residents, attendings) are wearing clog-like shoes, yet they don't seem to have any issues with their feet. They all seem comfortable and choose to stand even when they could sit down. I would never choose that in my current state. 

I am desperate to be able to overcome this problem. After OR cases, I feel like I can barely walk and it makes me feel exhausted even though mentally I am just fine. I know that I probably need to build up tolerance and get my feet used to all the standing, but is that the only difference between me and everybody else? Did I get the wrong shoes? I have heard from colleagues that they got shoe XYZ and now can stand forever without their feet getting sore. What do I need to do to have this super power?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[greyi89] (score 34, diepte 0) When I was floor nursing, I got a foot and gait assessment done at the Running Room. They suggested a few brands/models that would support my needs. It was night and day. 
They're my go to now.
[grfdtkc] (score 17, diepte 0) 1) every person is different. i personally prefer cole haan loafers with really broken in leather. 

2) you do build up tolerance. but "building up tolerance" is often just abusing your body. many surgeons end up getting spinal problems and need surgery for poor ergonomics and overuse of their bodies.

3) sitting or standing does not make a bad or good surgeon. sit when you can and save your back when you can. there should be no shame or stigma to this, despite old school surgical service culture.
[grey8nd] (score 14, diepte 0) Someone please help because I have the same problem.
[grf7co1] (score 8, diepte 0) I have XP 2.0 danskos (wayyyy lighter than the originals and their insole comes out if you want it to) and I love them but I have custom orthotics in them and I wear compression socks too. If I haven’t been standing for a while the first two days of getting used to standing all day kill my lower back but then it gets better and within a few days it back at feeling no discomfort. My insurance covered the orthotics made by a chiropractor with a script saying I have plantar fasciitis.
[grf85kb] (score 8, diepte 0) Compression socks! As a neurosurgeon they changed my life. Can’t live without them.
[grfa5ns] (score 8, diepte 0) Calf Compression sleeves and dr scholls inserts, the gimmick one where you stand on the platform
[grfslae] (score 6, diepte 0) Hokas. For the love of god get some. I’m the type of person who can’t wear uncomfortable shoes ever. I can’t stand up after more than 10 minutes in heels. Even Brooks and Nikes caused my feet to hurt a few hours into my work day. Then I bought some Hokas and they changed my life. I’ll never go back. It’s like walking on thick foamy clouds. I literally don’t have any foot pain, even after running from trauma to trauma on a 24 or standing all day in the OR. Even my back and calves feel better at the end of the day.
[grf7lzl] (score 5, diepte 1) I can’t say enough how much I love my danskos to be honest, they were a life changer, I even have their fancy sandals for casual wear in the summer.
[grfbuso] (score 5, diepte 0) I have the worst flat feet. Literally almost completely flat. Compression socks help a little but ultimately don't do much. I have custom orthotics from Roadrunner Sports which help a LOT but still can't keep my feet from aching at the end of long cases.

BUT on my OBGYN rotation there was one doctor who had this "BlueCloud" mat that seriously made my feet not hurt at all anymore. It was amazing. Granted, I was only standing on it during closing - for like 15 minutes max - but I think that's definitely something you could try.

With that said, I decided not to go into surgery because I just didn't think my feet would hold up.
[grf55p4] (score 4, diepte 0) my feet only started hurting after I gained weight. I wear Clarks escalade, found some comfort in it.
[grfnxpb] (score 3, diepte 2) Agree on the Danskos! They changed my foot and back pain significantly, but everybody has different feet and preferences (some swear by crocs, sanitas, birks, etc). It's helpful if you can try them on or order on zappos and return if needed - on your day off just stand on a hard surface at home for some time and see what feels best. Somebody told me that Danskos are hand sewn and their quality control is not great so fit between pairs of the same size can vary too. I love mine and have had them for 7 years now and they look like crap 🤷‍♀️. Downside is that get really stinky lol. Rx orthotics are good but expensive, insurance would not cover mine.

It also might not seem helpful, but I found that doing core exercises like planks and such were helpful. I have a bad habit of locking my knees when I stand for a long time and having a more active core helped with posture and subsequently back pain/endurance for long cases.
[grfia4b] (score 3, diepte 0) I know some ortho surgeons who use those anti-fatigue mats that people use with standing desks. No idea how common that is, and you may not have constant access to something like that as an intern, but it's very likely you'll have tools to keep your feet and joints in shape as a surgeon that you couldn't take advantage of as a med student observing?
[grhnurn] (score 3, diepte 1) i concur. they are wonderful
[grf0nx1] (score 2, diepte 0) Clogs tend to be shitty for your feet, I actually like slip on sketchers. Don’t mock. My feet absolutely ached when I wore Danskos or tennis shoes.
[grf7vj8] (score 2, diepte 0) I had the same problem, progressed over intern year till I had nonstop plantar fasciitis. No shoes helped, but I got semi rigid insoles from Nazaroo on Amazon and they were amazing.
[grmhl8p] (score 2, diepte 1 OP) That is a pretty awesome review. I have friends that wear them but I haven’t tried them. What model do you recommend for standing? I’m at the store rn and have a pair of Bondis on and they feel alright. They don’t feel incredible to walk around in as of right now.
[grk821a] (score 2, diepte 0) I feel like I'm just like you. I've tried probably a dozen different types of shoes, used anti fatigue matts, compression socks, the works... But my feet still kill. I used to spend 18 hours a day on my feet at a previous job and had no issues. But I was constantly walking, which is SO different. Standing in one place kills. If you find a solution, please please please tell me.
[grlig08] (score 1, diepte 1) XP Danskos were the only thing that got me through my MS3 surgery clerkship.
[grfktl7] (score 1, diepte 0) Compression socks and calzuros. You'll look like a surgeon.
[grfmffj] (score 1, diepte 0) Not a resident here (actually not even a medical student) but I got these all white NMDs for $43 my freshman year of college (adidas was 70% off lol, check SlickDeals) and I’ve worn them religiously when I assist a friend podiatric surgeon. Albeit, I have not worked 80 hours a week in them because they’re nice. I have done 27 hours at the hospital before though and they worked well. A few drops of blood/betadine can be easily hand-washed (I wear gloves when I wash them, use a pretty vigorous scrub). They’re light, stylish, make you feel taller, softer on the heels and metatarsals, very comfy. I’m size 13 and my feet almost never fit into the surgical shoe covers and NMDs have this weird design but yeah, hopefully they work!
[o36dpde] (score 1, diepte 2) hy, tried to send you a dm but failed. 

Anyways, have you ever managed to find a solution to your problem?  
Ty
[grgczvv] (score 1, diepte 0) Seasoned surgery resident here. I also had issues as a medical student. But time in the OR slowly makes you get used to it (also you get better at not having to pee). Also if you are overweight (lose some weight) and use your 4th year of medical school to get your butt into shape. Surgery residency is hard both mentally and physically (lots of long hours standing and retracting). I feel like working out (running regularly as a 4th year, doing lower body exercise) helped me a lot.
[grh211d] (score 1, diepte 0) Sounds like you need to see a podiatrist
[grhciw5] (score 1, diepte 0) Compression socks
[grhck5j] (score 1, diepte 1) Compressiocks.

***

^(Bleep-bloop, I'm a bot. This )^[portmanteau](https://en.wikipedia.org/wiki/Portmanteau) ^( was created from the phrase 'Compression socks' | )^[FAQs](https://www.reddit.com/axl72o) ^(|) ^[Feedback](https://www.reddit.com/message/compose?to=jamcowl&subject=PORTMANTEAU-BOT+feedback) ^(|) ^[Opt-out](https://www.reddit.com/message/compose?to=PORTMANTEAU-BOT&subject=OPTOUTREQUEST)
[grmte97] (score 1, diepte 0) Compression socks and calzuros! (Pgy6 here and that’s all that has worked for me). I could never break in my danskos, even after wearing them for almost a year
[grn9vpi] (score 1, diepte 1 OP) You’re the second person to recommend that combo. Which calzuros and which compression socks?
[grnarus] (score 1, diepte 2) https://www.calzuro.com/Calzuro-Classic-Without-Holes-s/1833.htm

Holes vs no holes is a personal choice. I usually don’t wear shoe covers in the OR and just wipe them down with wipes if they get dirty so I prefer the ones without holes. And basic compressions socks on Amazon with 20-30 grade compression will do fine.
[grote9c] (score 1, diepte 0) Check out Superfeet. I got my first pair back during MS3 and I’ve bought them for all of my work shoes since (except my Danskos) and they have been a huge help. I usually wear Sambas with the insole switched out for the Superfeet and it has made a significant difference for overall “beaten up” feel at the end of a long day. I’m not saying that brand is for you, but a firm soled shoe with an appropriately supportive insert can be a game changer.
[grp2nhz] (score 1, diepte 1 OP) Yeah i just saw these in a store yesterday. Why don’t you wear them with your danskos?
[grrmycg] (score 1, diepte 2) The danskos already have firm arch support that is a good match for my foot. Also, I don’t think there is an insole that can be removed to give you room for the Superfeet.
[nzuzht0] (score 1, diepte 0) Did you ever find a solution?

=== THREAD g5ah4h ===
SUBREDDIT: r/pharmacy
DATUM: 2020-04-21  SCORE: 4  REACTIES: 30
TITEL: Seeking shoes advice (esp for those that wear ultraboost)
POST (source_id=post):
I want to get my husband some nice shoes since he stands 9-12 hours/day working in retail pharmacy. He buys $50-60 shoes but they last only a few months and then they start giving him feet/legs/back trouble. So for his birthday, I want to invest in some nice shoes that are comfortable and will last. I've browsed the many pharmacy shoe threads already and think I'm going to go with the ultraboost but there's so many models I was hoping for some advice. There's ultraboost 20, 19, dna, etc and I have no idea where to start. It's more challenging since lots of stores are closed due to covid so can't really try anything on in store. Also, returning/exchanging items are going to be a hassle from ordering online so I'm really hoping I can get the perfect shoe on the first try. 

To those wearing ultraboost shoes, would any of you guys happen to have any links on which shoe in particular to get? My husband is a 9.5 but he has slightly wide feet so would the UB shoes be a problem? I read somewhere that some of the models tend to run narrow. 

For reference if it helps, these are the shoes he wears now in 9.5 wide: [https://www.amazon.com/Skechers-Afterburn-Memory-Foam-Lace-up-Sneaker/dp/B00DJSRER2](https://www.amazon.com/Skechers-Afterburn-Memory-Foam-Lace-up-Sneaker/dp/B00DJSRER2) 

Side note: I had originally considered getting danskos but I never understood the popularity for them (I tried them on in store once and they just seemed like such heavy shoes!) I know this was a long post so thank you to anyone for reading through it!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fo2s3q7] (score 3, diepte 0) Ive returned/exchanged shoes to adidas and it was easy. So really you could miss on the size and their customer service is good if you buy direct from them.
[fo3flk2] (score 3, diepte 2 OP) I thought as long as you had an NPI you could use the discount, no?
[fo3nmma] (score 3, diepte 0) I'm going to chime in as both a pharm tech and a runner. Many of the comments on this thread are gold, especially when it comes to rotating shoes. 

I know how painful investing in two good pairs of shoes can be. The clearance section at your local running store can seriously be amazing, but if they aren't offering appointments right now, see if they have a website. You might be able to snag an older model of the shoe you want, with a better price tag. 

To address your side note, I've worked with a number of nurses who have warned their colleagues against Danskos.
[fo3fh4b] (score 2, diepte 1 OP) This is very reassuring bc that's what I was worried about. Thanks for your help!
[fo5dku8] (score 2, diepte 4) a lot of pharmacists have NPIs
[fo2sltj] (score 2, diepte 0) Go at least a half size up in adidas. Ultra boost 19 or 20 are the two latest iterations. Honestly though I rock the Nite Joggers (with boost midsole) and I like them better cause they are a bit flatter and roomier in the toe area but with a full length boost cushion also
[fo2tk52] (score 2, diepte 0) Ultraboosts are not particularly designed for people with wide feet, but if you're stationary it doesn't matter much. As other posters have noted, go a half to full size up. That pain usually comes from running. I'd recommend Saucony over the ultraboosts personally.  


For reference, I am a 10.5e brannock, 11.5D, and I wear a 12 in running shoes.
[fo2zwsp] (score 2, diepte 0) At one point in time I became a sneakerhead/collector and end up with over 300 pairs of shoes. I stopped, sold half and I stopped counting how much i have=)

That said, for Adidas, any 'boost' works. Pureboost, Ultraboost. They have knitted material so it is very forgiving for wider feet. Nike's are narrower, but i like the feel of more snug, it provides more support. 

I never, every pay full price for shoes i wear for work. Watch out for sale. Holidays, local store clearance (if they are open). I rotate probably 3 flyknits now due to COVID. But prior to that I rotate plenty. Mix of flyknits, and ultraboost (NMD, bounce, pure,). 

Shoes are investment. I have a bad back, broke it at age 26, so it wasnt an option for me to skimp on the shoes AND SOCKS. Mens compression stockings (20/30mmHg) helps. My legs feels less tired at a 10-12hr shift. 

The key is to rotate them, esp the boost soles. YMMV. But this works for me.
[fo305c3] (score 2, diepte 1) This last statement is key in longevity of your shoes, running or not. Proprietary foam is comfortable (boost, zoom, etc) but when it compacts, your cushioning goes to shit. Rotating shoes to allow for the foam to uncompact is helpful.
[fo30p91] (score 2, diepte 0) They are currently 40% off for health-care workers. I bought two already.
[fo5lnsf] (score 2, diepte 4 OP) True, but I think retail pharmacists can just apply for it online! That's what my hubby did - he's a retail pharmacist and does not need an NPI but decided to get one anyway haha
[fo3v4ei] (score 2, diepte 0) I've had the ultraboost 19 for a couple months now. They are comfy

I normally wear 8.5s for Nike basketball shoes and their Free Runs. But I wear 9s for Nike SB shoes. And I wear 8s with vans.
I wear size 9 with the ultraboost and they fit fine for me. My feet are slightly wide.
[fo4uhvg] (score 2, diepte 0) I bought one size up since I have wider feet and wear compression stockings. It's important to rotate shoes so that you don't wear them out too fast. When I only had one pair of work shoes, my heels would hurt, even if I spent a lot on them. Have two to three pairs that you alternate between. It's a bigger investment up front but saves you money in the long run. Investing in shoes not only helps prevent pain in your feet and back, but helps with posture as well.
[fo5wg8k] (score 2, diepte 0) The latest models of the Ultra boost I've heard are good. I do own 2 pairs of the 4th model and the shoe out of the box is great but the more you wear it the boost loses its comfort it becomes more bouncy. The thing with Adidas its somewhat inconsistent with their sizing. My triple black ultra boost feel a bit more snug than my multicolor ones. 

Other alternatives your husband you can use are from the other brand.

Nike
 
* Epic Reacts (any model is fine)
* Pegasus Turbo (my go to shoe right now in the hospital. It has both zoom and react so 2 different technologies in one shoe!)
* React Presto (by far the most comfortable shoe since the react is a couple of inches high)

As a sneakerhead in my pharmacy I've seen pharmacist and techs wear either ultra boost or epic reacts.
[fo3fca1] (score 1, diepte 1 OP) Super helpful, thank you!!
[fo3xg8y] (score 1, diepte 2) Make sure you get their healthcare worker discount!
[fo3xudx] (score 1, diepte 3) Did you use the discount recently?  I tried today, as long as you have an npi you can get verified but then it told me due to demand that promo was over for now and they’d notify me when/if it’s back.
[fo3yxgc] (score 1, diepte 4) No I just saw that they were doin one
[fo5az1b] (score 1, diepte 4 OP) Yeah it's such a bummer!! That's the same message that I got today. Really hoping it comes back
[fo8dnqy] (score 1, diepte 5 OP) I think the promo is back! Just tried the id.me again and it worked. Ordered a pair just now. Good luck!
[fo4smcx] (score 1, diepte 3) doesn't look like they recognize pharmacists lmao. if you try to verify under "medical" provider, you need an NPI. Only other categories are nurses, first responders, and military. RIP
[fo3ggwp] (score 1, diepte 1 OP) Hmm I'll have to look into the Nite Joggers as well then. I was only considering the UB based on previous thread popularity. Thanks for the suggestions!
[fo3vm2o] (score 1, diepte 2) And if you want to be a little extra, then Yeezys are quite comfy as well haha
[fo3gb91] (score 1, diepte 1 OP) Yeah, he'll only be using it for standing all day. Do you find the Saucony more comfortable?
[fo3hfq2] (score 1, diepte 2) I do, but for running. For standing, any shoe can make a comfortable shoe. I run with the Saucony Triumph 17s. What I'd recommend is maybe trying to find a local running/walking store? My local store is doing deliveries locally.  


I only recommend because most running/walking specific stores have a try it after you buy it policy such as run it or walk it for 60 days and if you don't like it, exchange or return for in-store credit.
[fo3g6my] (score 1, diepte 1 OP) Thanks for the information!! Super helpful! Perfect, I was planning on getting him some compression socks as well. If he ends up liking the UB, I'll definitely be getting more pairs for him. The next problem would be to convince him on the importance of rotating shoes...He's definitely of the sort to use one item until broken and then replace instead of aiming for longevity.
[fo34o3b] (score 1, diepte 1) Not for retail workers😭
[fo5cvo4] (score 1, diepte 3) Not many retail pharmacists have an individual npi
[fo7ft3u] (score 1, diepte 0) Just get a stool, then your shoes won't matter.
[fo8htax] (score 1, diepte 0) I wore ultra boost. They’re comfy. But the knitting on the shoe made my feet smells after a full day of work lmao
[fpf1ee2] (score 1, diepte 0) Kinda late to this but I want to dissent from the consensus here.  I’m a sneaker head and have 3 pairs of ultraboosts amongst many other sneakers i from my years or this bad hobby.  I’d advise against them for the intention you’re buying them for. 

For a casual day with not much walking/standing, they’re great shoes. But I would never wear them for anything longer than a 6 hour shift as they tend to “bottom out”. That is to say, they lose their bounce/cushion after being a while.  At this point they can become rather uncomfortable and bad for the back/legs/feet.  

Instead I’d recommend new balance 990v5 for all day comfort.  They aren’t initially as comfortable as boost, but will fair better for long shifts.

=== THREAD 1uhg3rd ===
SUBREDDIT: r/VetTech
DATUM: 2026-06-27  SCORE: 32  REACTIES: 30
TITEL: Please be kind to your feet
POST (source_id=post):
I have given this advice countless times and it's now my turn to follow it 😫 I walked thru my shoes months ago and they're too old now anyway and it's time for a new pair. It's been way too long but I'm officially on the hunt for new shoes and listening to my own advice again lmao

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ou7n0jk] (score 29, diepte 0) My coworkers clown me for having so many shoes but you really shouldn’t wear the same pair every day. Especially being on your feet 10+ hours a day. At least 2 pairs to alternate is ideal.
[ou7o9eb] (score 14, diepte 0) Hokas give a 15% discount for medical staff, and actually includes us! You just need proof of your tech license.
[ou7p1cy] (score 7, diepte 0) Do clinics not pay for work shoes? Just curious cause I work in a lab and we can get new shoes every two years.
[ou7ppwf] (score 6, diepte 1) Hokas are where it’s at. I’m at a kennel and have made the mistake of wearing crocs on a super busy day. They’re comfy but you pay for it later after 15k+ steps
[ou7n8hz] (score 5, diepte 1 OP) This is a good idea I've thought about doing this
[ou7xa7o] (score 4, diepte 1) I work 3 12s back to back to back and I alternate through 4 pairs lol
[ou7xyyq] (score 4, diepte 0) I live and die by my crocs. I'll trade the floor occasionally trying to show me I'm not very good at walking upright for the space, comfort, and squish.

That being said, I've heard if crocs aren't comfy for you, they don't get comfy by wearing them over time. They're either a good product for someone or they aren't.
[ou89ye8] (score 4, diepte 1) Birkenstock professional line is a great alternative to crocks. They are similar but have better arch support. They are a little pricey but they last a long time. Bonus- the professional line can be autoclaved.
[oubbv6x] (score 3, diepte 1) Solid advice! I learned very early to get 2 pairs of work shoes and rotate their wear. I also kept my workout shoes separate. I still have painful feet if I dont keep up with mobility ( toe spacers, rock mat, rolling them on balls), especially in the mornings, but thats the hypermobile life. I wish Hoka had existed for the first 3/4 of my career, bc they have been the most supportive. Asics were my go to until I found Hoka.
[ou7pkrp] (score 3, diepte 1 OP) I work at a small clinic and get scrubs but not shoes
[ou80r72] (score 3, diepte 2) I try to sit absolutely whenever I can. It really saves my legs and my back. If I can sit I won't be standing. 
It might seem impossible on paper but if you actually look for the chances you'll find there's quite a bit of time you can sit.
[ou7pv1t] (score 3, diepte 1) I wish mine did, especially because they need to be white!!
[ou7yzq0] (score 3, diepte 0) I have the Hoka Bondi 9s, LOVE THEM, went from Nike airforce to them and omg the change
[ou8c628] (score 3, diepte 0) big fan of Altras personally...i want as close to zero drop / lowest stack possible and a big gumby chonk toebox
[ouaywrc] (score 2, diepte 2) When you have the shoe in your cart, there is a short section about the discount!

https://preview.redd.it/jp5gjoqss0ah1.png?width=1080&format=png&auto=webp&s=eaa1d9b5ad4dc7cc04619224e5261ca2ce7901b1
[oudgrs2] (score 2, diepte 1) Mine does as part of our staff incentive funds every year. Once we reach our forward-booking goal then we’ll have our shoe shopping trip!
[ou87295] (score 2, diepte 0) I’m obsessed with Cloves.
[ouas0de] (score 2, diepte 2) the Escalante is may favorite 😁
[oucciwl] (score 2, diepte 0) this is the post that finally made me look at my own shoes. I've been nursing the same pair for almost a year and they're absolutely cooked. ordered new ones tonight, the rotating-pairs advice in the comments is real
[oue95xf] (score 2, diepte 1 OP) 🥳
[oudgemx] (score 2, diepte 0) Things I’ve learned:

Brooks are great for wider feet.

Wear inserts. They’re covered by your HSA if you have one.
[ou7lrdc] (score 1, diepte 0) Welcome to /r/VetTech! This is a place for veterinary technicians/veterinary nurses and other veterinary support staff to gather, chat, and grow! We welcome pet owners as well, **however we do ask pet owners to refrain from asking for medical advice**; if you have any concerns regarding your pet, please contact the closest veterinarian near you.

Please thoroughly read and follow the rules before posting and commenting. If you believe that a user is engaging in any rule-breaking behavior, please submit a report so that the moderators can review and remove the posts/comments if needed. Also, please check out the sidebar for CE and answers to commonly asked questions. Thank you for reading!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/VetTech) if you have any questions or concerns.*
[ou80elk] (score 1, diepte 2) As you should!
[ovycls9] (score 1, diepte 1) They also get really smelly if you don’t let them breathe and have a break from your foot sweat!
[ouay6sd] (score 1, diepte 1) How do we do this - is there a drop down on the menu or?  Thank you!
[oub3uq5] (score 1, diepte 1) Which Hoka's do you get?
[oub6lb5] (score 1, diepte 2) My most recent pair is the hoka bondi slip resistant, mostly because it was on sale and leather! Theyve held up fairly well, but the treads pick up small rocks suuuuper easy.
[ou87r12] (score 1, diepte 1 OP) Cloves are unfortunately too narrow for me. I tried their wides.
[ouajaas] (score 1, diepte 1) Which model of the Altras do you wear? I'm looking into wide toe box shoes and trying to get my feet used to zero drop.
[oubephf] (score 1, diepte 0) I am loving my Orthofeet.com shoes. I can’t recommend them enough.
[ougfyyr] (score 1, diepte 0) Tons of people swear by Hokas, but I’ve been a Dansko girl for almost 20 years. The difference when I switched from sneakers to Dansko clogs was \*huge\*.
[oujkwq4] (score 1, diepte 0) Sketchers arch fit collection chefs kiss.
[oukekg3] (score 1, diepte 0) Agreed! 
I’m an altra girlie and alternate 2 pairs and purchase new ones every 6 months.

=== THREAD 1nrhu4v ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-09-27  SCORE: 12  REACTIES: 30
TITEL: How bad do your feet hurt after a normal shift?
POST (source_id=post):
So I deal with extreme foot pain after just a few hours into my shift. Granted I am a bigger woman, I got a lot of weight on these lil size 9s lol. I’m curious if I’m one of few who is suffering.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ngesjpc] (score 14, diepte 0) My pain is minor right after shift, but the next morning the first steps out of bed are excruciating. The right shoes and orthotic insoles have solved it in the last, but I got lazy and have been running worn out shoes for a while now cuz I’ve been lazy about replacing them
[ngf7le1] (score 11, diepte 0) *sitting on a milk crate, takes drink of water from a deli quart, makes direct eye contact* 

It only hurts if you don’t like it
[ngeso4t] (score 8, diepte 0) What are your shoes? I use some nonslip sneakers but dr scholls insoles
[ngf26zv] (score 6, diepte 0) If you’re old like me, good luck, find some good shoes and I wish you well.  

If you’re young.  Figure it the fuck out because you’re going to pay for it later, big time, trust me I know.  

Get better shoes, find a foot doctor, get advice from someone who really knows how to take care of their feet, do something, anything you can about it now whatever it is.  It’s good to be tired after work, it’s bad to be in pain.

Good luck Chef.
[ngh60a2] (score 6, diepte 2) Or… hear me out… I’m 36 and this is a joke. I don’t drink out of deli qts. I have a thermos.
[ngf33hs] (score 5, diepte 1) This is the main symptom of plantar fasciitis, by the way. 

Correct support/insoles are a big help,

but other ways to assist with it are stretching your calves before bed and before getting up, and wearing a foot splint that keeps your foot at a 90-ish angle through the night.
[ngf5t3b] (score 4, diepte 0) Usually mine hurt for 1\~2 hours after a shift before the pain starts receding. And usually around 4\~5 hours after my shift the pain is gone again. It's more of a "yep, I definitely used my feet a lot today..." pain than anything extreme though. And the next day even any feeling of soreness will be gone again. For me it's probably because I don't have the "exactly right" shoes for my foot shape. But it's the best I could find for a reasonable price. And still a lot better than the shoes I wore in my first month of working in a kitchen.
[nghj64w] (score 4, diepte 4) Yes. Because I’m old. lol
[ngindep] (score 4, diepte 4) They got all feet-hurt about it 🤣
[ngiiwbl] (score 3, diepte 3) The joke was plenty good. That guy wanted to be upset about something
[ngfmfx2] (score 2, diepte 2) I got a stretcher and did it for a few months and my symptoms totally cleared up. If I ever start to get a flare up I start stretching again. And I’m also plus sized like OP
[nghim93] (score 2, diepte 1) When I was marching 10-15mi/day at my last food service job this was the only thing that kept me going, good quality insoles in crappy Amazon slip ons
[ngey8sy] (score 2, diepte 0) They don’t unless i’ve been off for more than a couple days then they may hurt some my 1st day back on
[ngez1ac] (score 2, diepte 0) Depending on what kind of work you’re doing you can get anti-fatigue mats that are super helpful. I did three years working at Blockbuster and they had those things. Absolutely game changers but completely different from your standard floor mats.
[ngf32yj] (score 2, diepte 0) It might also be plantar fasciitis go see a doctor
[ngh2ujx] (score 2, diepte 0) Better shoes and weight loss are the big 2 things you can do
[ngi4hsg] (score 2, diepte 0) After buying brooks and hokas I no longer have this issue. You have to get super supportive shoes and stretch your calves/feet. A foot massaging pad off of amazon is also a great investment
[ngin9vk] (score 2, diepte 0) I buy my kitchen shoes 2 at a time now, so I can alternate  days. If your feet are unhappy, the rest follows. The shoes (foam rubber) need recovery time, too. I replace them (one pair) every 3-4 months or switch out the insoles to stretch them for more time. If I'm stuck in one spot, I use a mat. If there is no mat, cardboard will help. A good grating with a pumice stone or a microplane will knock off the dead stuff. Foot maintenance is a must for me, or else I walk like  Golem.

![gif](giphy|uBnixDdQS6ENi)
[ngtxvys] (score 2, diepte 0) Before I got a decent pair of sneakers my ankles were swelling up. When I got home and finally sat down I had a hard time getting up just to go the bathroom or fridge or whatever.
[ngu581b] (score 2, diepte 1 OP) That’s where I’m at right now smh
[ngfjfbd] (score 1, diepte 0) If you haven’t already invest in really good shoes. I have sketchers.  I also have a couple of different “strap on” ice packs made for feet. Search Amazon. A lot of nights I come home and put them right on and then first thing when I wake up too
[ngfn3vb] (score 1, diepte 0) The most important thing is swapping the insoles for some high quality gel orthopedic ones. In my experience even the best shoes are not enough if you're on your feet all day, you need better insoles.
[ngged3w] (score 1, diepte 0) You need to go and get your feet checked by a podiatrist and get fitted for inserts
[ngggpy1] (score 1, diepte 0) The right shoes for me saved my feet and back. I have high arches and if I am on my feet too long with flat shoes without support.....fuhget about it. Most places we go for shoes do not offer much assistance. Find somewhere that will measure your feet and give you guidance on what to wear. It may end up being expensive (my shoes were $160) but it is absolutely worth it.
[nggpxnm] (score 1, diepte 0) It's the shoes. Unfortunately you need to buy more expensive shoes. This is the one place I spend the most money on.
[ngh666p] (score 1, diepte 0) Crocs has good kitchen shoes. They're not cute but they're sooooo comfy and cheap. I got mine like 2 or 3 years ago for 40 bucks, I'm sure they're more expensive now tho. Made a huge difference for me. I used to limp around the house after work
[nghcsbg] (score 1, diepte 0) Mine never hurt anymore bc I wear rubber clogs with arch support. They’re called calzuros and they are THE best
[ngj6h3k] (score 1, diepte 0) I bought a foot massage device. Best 100€ i ever spend. Helps with circulation. I use it every night after work
[ngkgqxy] (score 1, diepte 0) Altras are GREAT on your feet
[ngla8dv] (score 1, diepte 0) After a 14 hour day, yes they hurt really bad. After an 8 hour shift not so bad.
[ngun83o] (score 1, diepte 2) I feel ya! I don’t know how I got through some days.    I managed to find a pair of Nike runners on Facebook marketplace for cheap. They’re very light  but have good cushioning. do you have Matt’s at work? they’re annoying to drag in and out everyday but the cushioning helps a lot. And like people said maybe a pair of insoles. Keep trying till you find something that works I was dumb and wore tennis shoes for probably months before I did something about it.
[ngh7doo] (score -2, diepte 3) Forgot/s then? And buy a joke book.your material is old!
[ngh535x] (score -3, diepte 1) Says the edgy 20 year old. Not taking care of your body does not make you tough. It just shows that nobody cared about you to show you enough to take care of yourself.

