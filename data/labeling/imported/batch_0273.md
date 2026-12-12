# Label-batch batch_0273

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
Schrijf het resultaat naar `batch_0273.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: gbxrqv, cd55sc, 3kse4y).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD gbxrqv ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2020-05-02  SCORE: 32  REACTIES: 48
TITEL: Flat feet discussion - Experiences?
POST (source_id=post):
As someone somewhat new to running and trying different shoes, I’ve certainly found pairs I feel relatively comfortable in. But that being said I see shoes that have been designated “flat feet shoes” like the Hoka Arahi. For experienced flat feet runners, have you found specific shoes to be beneficial, or has it been more comfort over industry design? Also interested in just general tips that you may have in regards to running long term as a flat feet runner and exercises or things to consider vs a person with arches doing heavy mileage weeks. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fp8e2gp] (score 27, diepte 0) I have learned there are two kinds of flat  feet. Ones that are always flat like flippers. Other that have pretend arches that become flippers when you stand on them. Not sure if this matters, mine are the first. Lots of sources say wearing shoes/insoles with arch support is important. I think that’s trash. I think the most important is finding a shoe with a roomy toebox (forefoot) so that when your foot squishes and flattens even more during stride your foot bones have room to spread out. I pronate, it seems the scientific literature lacks consensus on whether fixing pro notation actually matters... but running stores usually push shoes with medial support to fix pronation. I think most important is that it’s comfortable and not constantly jabbing your arch. 

I have loved NB and adrenalines 5-8yrs ago not any more, now I’ve gone they 3 pairs of a late model saucony omni (really great durable shoe). Next I wanna try on some hoka bondi or arahi also thinking of seeing how Altras feel. I like the idea of zero drop but we will see. Also the whole.. flat feet people need crazy support, only Hoka or brooks beast will do.:. Definitely not true.

Flat foot rant done.

Thanks for asking clearly I needed to vent lol
[fp8faau] (score 13, diepte 0) I'm not flat, but near to it, and I must emphasize that using stability shoes was a terrible mistake for me. A neutral shoe with a wide enough toe box is all you need. A good shoe should just allow you to run naturally, and anything that tries to guide and specially support you will more than likely do more harm than good.

I usually go with NB or Altra, which cater to a more natural foot shape, but I will also point out that, for Altra, a 0-drop shoe can be really tough on your legs.
[fp8gvwg] (score 9, diepte 0) I am a collegiate runner and also an employee at national running store chain. I've spent a lot of time learning about various shoe and orthotic designs, and the purported benefits of each, and I myself have moderately flat feet. I've run in everything from Nike Structures, to Salomon Speedcross, to several Altra models, to the Saucony Kinvaras, to the Nike Pegasus (currently). 

My advice is this: no one type of shoe or orthotic is going to be more or less beneficial for flat feet. At the end of the day, I believe these 'designations' largely a marketing thing. By the marketing logic, my flat feet would do best in a supportive stability shoe, like the Structures, and feel bad in something with no support, like Altras. The opposite was true for me. My feet/legs have never felt worse than when I ran in the Structures, and never better than in the Altras and Kinvaras.

But that was my own experience. What will work for you is a very individual thing. As u/peckerchecker2 explained, there really isn't a scientific consensus on whether having flat feet/pronation is actually a bad thing, and I would agree. What science does show is that the end all, be all is whether the shoe/orthotic you wear is comfortable, and this is the metric we go by when fitting for shoes at our stores. There *is* a chance the most comfortable thing for you will be a stability shoe/orthotic combo, but more than likely neither are really necessary or 'beneficial.' My two cents.
[fp8gliz] (score 6, diepte 1) Same! Got custom orthodics but it only caused more injuries for me. Been running in NB Beacons wide for a few years now and the toebox + light weight is really great for me. A few stability shoes have been ok for me but I think doing arch + ankle strengthening exercises are better. Just my experience though
[fp8u7jw] (score 5, diepte 0) Its somewhere in the middle. Always torn between this dilemma, but leaning towards neutral shoes.

 As said stability shoes put load on the muscles (maybe itbs) but take load from the shins. They dont encourage natural gait or foot flex. 

 Neutral shoes feel like a natural gait, a relaxed run, while stability seems like too fixed.

 However during very slow recovery runs, stability seems better.
 I've found that -no matter if its slow or fast- when my mileage increases near 70-80km my shins always hurt if i run on neutral shoes. Yes, run feels natural and gait is relaxed, but my lower tibial bone starts complaining. 
 I end taking a couple of off days to recover.
 With stability shoe, when i start running i dont feel like 100% flexible and relaxed, but my shin isnt affected. 

 So once-twice per week, especially during very easy runs, i try to alternate to stability to take some load of my shinbone. 

 All that said im having various other problems, like a big surgery for compartment syndrome, and still trying to figure this out after 10+ years of running. For some periods ive lean more on stability shoes, for others more on neutral
[fp9906v] (score 3, diepte 1) Oh gosh, my nightmare is when I see someone is a beast and they are just squishing the lateral side of the shoe to death because they don’t need any wear near that much support
[fp8hyk3] (score 3, diepte 0) Flat footed here. Hoka Clifton 6s work great for me. It’s a good neutral foot fit.
[fp8iu2d] (score 3, diepte 0) I have flat feet and a horrifying overpronation when I run. I say horrifying because when I first saw it at a running store treadmill camera I was thinking how are my ankles not completely broken.It turns out that these flat feet are incredibly flexible. I have run in support shoes with a heavy medial post, and they always give me ITB issues. It seems as if I need to overpronate completely to let my ankle do its thing. With the medial post I feel there is too much excessive force back up into my leg which takes it out on the ITB.

I'm lucky that I can run in neutral shoes.Shoes that have worked for me lately:

Infinity React, Triumph 17 (both 250kms). These both have wide foot bases which is what I realise I need.

Jury is out:

Glideride (250kms) - I think this gave me ITB problems because it is very robust in its construction, very stiff. Shame becuase it is a good ride

Novablast (100kms) - I really like this shoe but I have a feeling that the stack height is too high which may cause me problems later. So far so good however my hips do hurt sometimes after running in them.
[fp8l0lh] (score 3, diepte 0) I used to have shoes with a high offset + inserts, when I switched to low offset shoes without inserts my calf’s hurt so so bad but ultimately helped with my form and injury prevention
[fp8qh6n] (score 3, diepte 0) When I was a teenager (reputable) running stores always measured my feet and told me I needed the giant heavy support shoes like Brooks Adrenaline which were really good for slamming my feet into the ground but maybe bad at actually encouraging proper running form. Got back into running in my mid 20s and found Kinvaras on a whim and have been gravitating towards lower drop, now in Altras and the few ~4mm drop Nikes that still exist. I think whatever you find yourself comfortable and able to maintain good form in is the right shoe, independent of flatness.
[fp92wq3] (score 3, diepte 1) TL:DR  
 Stay on neutral shoes unless you personally experience problem when you increase mileage. Usually up to 40-50km/week you can get away with neutral shoes, no matter how bad you pronate. (im not talking about obese wannabe runners).
[fp8hh3p] (score 2, diepte 1) I had the same experience. When I got out of stability shoes and into neutral ones with less cushioning, it helped deload all the muscles and tendons that were shortened by my arch being propped up.
[fp9l1qb] (score 2, diepte 2) Which is why I mention the running store experience which I probably should have incorporated into my answer more. Its a big part of my job to understand and overcome that disconnect. 

What I should have added is that the same thing usually applies to customers; just because they have flat feet doesnt mean the supportive stability shoes are what they actually feel most comfortable in. More often than not, someone that "needs" those shoes end up choosing a neutral shoe because its most comfortable, and again, the research shows more comfortable = less prone to injury
[fp9k3qa] (score 2, diepte 1 OP) Thanks for this! Good to hear this feedback.
[fp9kb51] (score 2, diepte 1 OP) Heard a lot of love for cliftons. I usually like feeling the road is the only reason I’ve resisted, but a cushy shoe sounds very tempting for easy and long run days.
[fp8o9gh] (score 2, diepte 0) I believe I am near flatfooted

I run mostly in neutral shoes from mizuno and they work well for me: sky 2/3 s1, creation 20, rider R2, and several of their terrain/trail models.

The one thing I noticed when starting out running was the tightness and some soreness (Doms like not blisters)  I experienced in the underside of the foot as I gradually built volume of running. It gradually went away over time.

I do not particularly care if the arch bottoms out while running or that it is "abnormal". I care if it gives me troubles. Which it never really has.

I wonder if this gradual adaptation of, for lack of a better description, strength in the, presumed unsupported, foot was key in avoiding issues. A variant of avoiding too much too much.

Further I have always had this thought that if it is not broken don't fix it. In this context that means as long as there are no persistent niggles and injuries do not try to fix it with e.g. custom insoles, specialty (type) shoes and so forth. 

But I am an ignorant lay person which might miss some basic insights.
[fp95ypm] (score 2, diepte 0) When I joined the Army at 18 I was told that I have asymptotic flat fleet, so maybe take the following with a grain of salt. I’ve chosen my shoes based on my over pronation, and stability shoes have done me well. 

I am currently running in Asics GT-2000’s, and I get in 100-150 miles a month. With stretching and weight maintenance I keep any joint pain in check. Before getting the right shoes I had lots of ankle and IT band issues.
[fp98ovo] (score 2, diepte 0) First thing to state is that being flat footed does not mean you over pronate. What it means is that when you walk, you distribute weight from heel to forefoot throughout the midfoot. Some people with really flat feet also have a very low nevicular bone. This is usually caused by an extremely flexible arch and inward bow in the tibia. 

Now the best way to determine if a shoe like an Arahi or adrenaline is good for your gait style is to look at the bottom of an old pair of neutral running shoes. If you notice a lot of wear on the sole of the forefoot near the inside part of the shoe, then a stability style shoe might work better for you. But if your wear pattern tends to be in the center or lateral side of the forefoot, then just stick with neutral options.
[fp991vf] (score 2, diepte 0) I fall in the "flexible arch" category - non weight-bearing my arch is high, but I pronate a lot at stance phase of running. In the late 80s - early 90s (in the Army and civilian running) I had a lot of shin issues culminating with bilateral stress fractures. I was prescribed custom orthotics and motion control shoes by both military and civilian orthos/podiatrists/physical therapists. After several years of pain (and the end of my military service) I just quit running. The orthotics felt like I had golf balls under my arches, the motion control shoes (Nike, Asics, Saucony, New Balance) didn't help. I HATED running. 20 years later I started back...went with Hoka Cliftons at first to get over the initial hardening period (6 months or so), then Saucony Freedoms for @ 18 months to adjust to lower drop, and have now been in Altras for about a year and a half...currently running over 70 miles a week with back to back 20s on the weekend and absolutely loving running. Comfort, toe box room, and patience have been my fix. I also lost 50 lbs - that could have something to do with it, too...
[fp99udg] (score 2, diepte 0) My experiences:

Had shin pain as soon as I took up running in high school (for rugby) and struggled constantly since then. The best period I had was when I switched to relatively minimal shoes (early Nike frees) and shortened my stride/upped my cadence. That worked really well for a while but I started getting a bit more serious last year, upping my mileage, and the problems have returned. 

I have had custom orthotics done at a cost of £300 or something and they did nothing to help. I have tried Altra, Hoka, loads of different Nike and even flirted with Vivobarefoot. Still haven't found anything better than just taking a few days off when my lower calf muscles get too tight.

My favourite shoes at the moment at Nike Infinity Run, Hoka Rincon, Pegasus Turbo 2 and Altra Escalante. All have nice wide toe boxes. But I still get shin/calf pain if I get past 30/40km per week. So I ride my bike on days when I can't run.

One thing that I think might be helping is using a Theragun (I actually have the Revovapro) on my lower calf muscles each night. And I have a physio wedge I stand on each night for 5-10 minutes to stretch out the calves.

I have also started doing calf raises with a bend knee most evenings - my physio tells me that helps with overpronation and I think it does help a bit.

No solutions but maybe some things to try. Good luck!
[fp9h2je] (score 2, diepte 0) I'll echo the general sentiment here. I have flat duck feet and have worn various Nike, NB, Asics, and Saucony shoes. The worst were the "supportive" or "structure" shoes that were recommended to me. For the past five years I've been dedicated to the Saucony Kinvara. You gotta find what works for you.

As far as the long term goes, I've never felt that having flat feet has limited my running. As with anyone else, listen to your body. Know what kind of pain you should push through and what kind of pain you should pump the brakes for.
[fpay1ne] (score 1, diepte 1) Another perspective: getting custom orthotics (doctor prescribes) pretty much eliminated my pretty severe shin splints. They came back a couple times after over the next few years, but it was rare and nowhere near as severe.  

Not to discount your post, but orthotics can be a big piece of the puzzle for some.
[i57u5cr] (score 1, diepte 2) Orthotics completely eliminated my lower back pain when walking/standing for long periods of times. However now the bottoms of my feet always hurt.
[i58744m] (score 1, diepte 3) I’m sorry :(

 May I ask how long you’ve had your orthotics for? It took some time for my feet to get used to them (similarly, the bottom of my feet would get kind of sore) but eventually that discomfort went completely away. No issues now.
[i58jxyn] (score 1, diepte 4) Thank you. It’s been almost half a year now, pain is less than when it started, but it’s enough to make me start considering other options, just kind of stuck because I don’t want to fix one thing and have the back stuff come back.
[fp99p84] (score 1, diepte 1 OP) I feel neutral shoes work for me as well. I need to try to find a wider toe box shoe to see how that feels. Most of mine are a little more narrow.
[fp96y3w] (score 1, diepte 1) I have some of the flattest feet my podiatrist has ever seen. When I wore heavily supported shoes, they hurt my arch like crazy. I've found a lot of success in nuetral to moderate support shoes (Adidas Boston, NB 1400s, Adidas Boost).
[fp9iqc1] (score 1, diepte 1) Not that i disagree with you, but your times and the fact that you were always an athletic type is far different than the avg 35y.o. guy that starts to run because he suddenly realizes that his trousers dont fit him.   


 This is in fact where i believe where most very talented ex-athletes and coaches fail. Its a completely different person someone who was athletic all his life, vs somebody that never walked more than a few hundred meters.
[fpafbft] (score 1, diepte 1) Which altras do you prefer?
[fpbciwp] (score 1, diepte 2) I mostly wore their trail shoes, I was a big fan of the Superior 3.0. The only road shoe I really tried was the Escalante 1 which was really good for the first hunderd miles or so but then the knit upper stretched out quite a bit. The newer versions may have fixed that problem
[hneagp0] (score 1, diepte 1) Hmm interesting, makes me curious if I've been doin' it wrong all these years...I've always been on the edge of shin splints (or have 'em) when I run more than 20 miles/wk...sooo I should give some minimalist/neutral shoe with extra toespace a try? 

Maybe I should ask the guy below w/ the deloading muscle/tendon experience but sounded like you'd have more expertise! Thanks =)
[fp9ke92] (score 1, diepte 1 OP) Good feedback. Yeah even just trying on adrenalines something feels... wrong. I’ll definitely need to look into a slightly wider shoe though. I think that would feel really nice on easy to long run days.
[fp9k81g] (score 1, diepte 1 OP) This is interesting. As I get my mileage up I might consider giving a little stability a shot for those recovery days.
[fp9lwtz] (score 1, diepte 2) This works for me... at least for the moment. Who knows if i lose more weight (im not fat, (68kb/171cm) but for a runner im on the heavy side.   
 It takes a lot of trial and error. A fine balance between muscle fatigue - bone fatique.
[fpdkiq9] (score 1, diepte 2) I have flat arches when weighted. The Saucony Kinvara is a great neutral shoe with slight stability.
[fp9605x] (score 1, diepte 0) I have very flat feet and am a moderate pronator. I have found Altra to be my best fit due to the wide toe box. Zero drop can cause issues, it never bothered me, but if you’re doing high mileage and coming from a higher drop shoe you definitely want to ease them into rotation. 

I have Lone Peaks, Timps, and Provisions. The Provisions are labeled as a stability shoe but don’t have a medial post, just guide rails. I don’t really notice a difference between them and the others.
[fp97s1y] (score 1, diepte 0) r/runningshoegeeks
[fp9knsm] (score 1, diepte 1 OP) Being a relatively new distance runner I’ll have to let my shoes break in and get some more miles to see how they look, but will definitely keep this in mind. Thanks so much.
[fp9klr4] (score 1, diepte 1 OP) I think it’s such a nice time to run. Shoe technology and understanding has come such a long way. Definitely feel like it has made all the difference in enjoying runs.
[fp9kh7b] (score 1, diepte 1 OP) I think calf raises sound like a really good idea. Especially being a relatively new runner it would be good to develop a little strength.
[fpb44k2] (score 1, diepte 2) The bent knee ones really get into your stabilising muscles (so I’m told)
[fp9k1d2] (score 1, diepte 1 OP) Thanks! I have a feeling the kinvara would be a great fit for me as well based on the shoes I’ve enjoyed. Have you tried the 11?
[fp9kvtr] (score 1, diepte 2) I haven't tried the 11's yet. I've got about 700 miles on my 7s and a pair of 10s in the closet that'll actually start getting rotated in this month. From just glancing at reviews, seems like the 11 isn't a deviation from the rest of the series which is great!
(6 reacties met lagere score weggelaten)

=== THREAD cd55sc ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2019-07-14  SCORE: 34  REACTIES: 48
TITEL: Forefoot strikers: what is your favorite shoe?
POST (source_id=post):
I’m a college-aged marathon runner that works run specialty, so I have the privilege of sampling and owning a wide variety of shoes. I try to avoid paying full price for shoes because of that, but I *had* to buy a pair of the Boston-themed Adidas Boston 7s at the Expo in April. 

However, after running about 30 miles total in them, I think I’m going to have to retire them from the rotation. I prominently forefoot strike now after improving my hip and lower leg mobility (lifelong overstriding heelstriker before that), and these Bostons are *way* too firm in that area, to the point of being jarring. I literally developed some shin pain after just one uptempo road run in them. 

Unlike the Bostons, most of the shoes in my collection of manufacturer samples (Ghosts, Pegs, etc.) feel okay to pretty good, but it still seems silly to carry around a bunch of heel cushioning that I’m not using. 

So, I’m curious: for those of you who have been forefoot running for years, what are your favorite shoes? I’ve been especially liking Altra’s Escalante, at least once I got past the initial calf strain of the zero-drop platform. I’ve also heard good things about the Saucony Freedom and Kinvara, both of which I recently received, but I haven’t yet run enough in them to make a determination. 

Thanks for indulging this shoe nerd’s gear obsession, and happy running!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[etrq716] (score 39, diepte 0) Altra escalantes for sure. On my third pair and don’t plan on changing anytime soon.
[ets519a] (score 13, diepte 0) Altras. Before I found them Hokas, but altras are on another field.
[etrnrkg] (score 9, diepte 0) Look into sauconys freedom and kinvara line. I’ve been wearing the freedoms for 3 years now and they are still my favorite shoes especially with the newish freedom 2s
[ets83hr] (score 6, diepte 0) Merrell trail glove 4. Zero heel to toe drop, solid road feel despite being thicker than their vapor gloves. I found altras too pillowy and NB stopped their minimus line. The upper doesn't last but it's a cosmetic criticism so not a big deal
[etrmfl6] (score 5, diepte 0) If I had to pick one shoe, probably the Nike Zoom Elite series, but they’ve unfortunately seem to have discontinued it. Was a light, cheap shoe with a Zoom Air pocket in the forefoot.

I suppose the Pegasus line would then be my current favorite, with the 35 and now 36 having full-length Zoom Air rather than only being in the rear like earlier models.
[etsakm8] (score 5, diepte 1) I like the Zantes too but I don't know if would have enough cushion for OP. Beacon or 1080 might be worth trying in the FF line.
[etsf3ge] (score 5, diepte 0) Altras completely transformed my running dynamic. I've been a chronic heel striker for as long as I can remember. The minute I went for a run in a pair of altras, I realized that I was forefoot striking for the first time ever, without even thinking about it.

I had to take a break from the altras because of achilles issues, but now that I'm passed that, I've been transitioning back into them. It's really amazing how much better my running form feels when I put them on. I like torins for cushion and stability, escalantes for speed, and lone peaks for trail runs.
[etro9g2] (score 4, diepte 1 OP) I’ll definitely have to run in my Freedoms more, but I have enjoyed the several runs I’ve done in them!

I’m planning to do some HMP miles in my Kinvaras in just a few minutes, so I’ll be interested to see how those stack up.
[etrlt1b] (score 3, diepte 1 OP) I now do 90%+ of my training on soft-surface crushed gravel and grass, so I’ve actually been vaguely considering picking up a pair of Five Fingers for cooldowns and whatnot, now that I know I can handle minimalist-adjacent shoes. What has your experience with them been? Was there a big transition period for you?!
[etsg87g] (score 3, diepte 1) 15 year old me - wears kinvaras once to take a break from ghosts. Also 15 year old me - (see user name here and everywhere else that I use an anonymous name)
[etrzf1s] (score 3, diepte 0) Right now I'd say my Skechers gorun ride 7s for about all types of runs & Reebok Run fast for speed days or all too. It's 1a & 1b.
[ets7bnn] (score 3, diepte 0) Brooks Launches and Nike Zoom Flys
[etslvtu] (score 3, diepte 0) I got some carbon X last week. I’ve only got about 22 miles in them (2 break in runs and a HM this weekend). Very comfortable and reasonably responsive, very happy with them
[etroeha] (score 2, diepte 2) It was a long time ago, but I remember the shoes feeling tight and the road feeling hard and hot.  I was capable of running 8ish miles at the time and had been forefoot running in the earlier Nike Free versions, so I did 7 miles my first time in Vibrams.  I did okay but every muscle from my calves to my ankles was SO sore.

It took months to fully adapt to shorter, more careful strides.  It also took months go get used to stepping on small rocks or running on gravel without it bothering me. Now it feels natural and sure-footed.

Last year, on my first real hike ever I did a 13 mile segment of PA's West Rim trail in the Vibrams with a 40lb pack.  This was after hiking 8 miles the previous evening and injuring my ankle because my boots didn't offer enough freedom of movement while descending a slope.  The hike in Vibrams was brutal on the bottom of my feet due to the plethora of roots and fist-sized stones hidden in the trail. That, and the occasional stubbed toe (which you get used to) is the only downside, really.

That hike in Vibrams made me realize that my calves and support muscles had fully developed to the point that made me think modern shoes are detrimental to healthy development and unnecessary (in most cases) if you take the time to train a proper stride.  I finished the last 10 ish miles of the trail in my hiking boots with the laces loose enough that the shoe offered no ankle support.  It was a good trade-off.

These days I can't stand regular shoes for day to day life and I imagine I'd hate running in traditional shoes.  I've had 0 blisters and 0 leg/feet issues in the 10+ years since my switch to Vibrams.  I'm not fast (working on improving that now) but I feel so comfortable in Vibrams.

As I look to increase my MPW and observe practically no elite runners sporting Vibrams, it made me think I may be able to find a shoe that's still minimal but would offer some improvement to economy.  At this point though I'm skeptical.
[etudexw] (score 2, diepte 3) You might like some of Altra's lighter offerings like the Vanish or Vanish XC.  (check out the shoes that Dr Mark Cucuzella likes, might be up your alley, he worse the Vanish for a road marathon)  I like their Golden Spike for faster trail running, but haven't tried the others but am waiting for a clearance/sale.  My whole body, except for my stupid right calf, loves the same shoes you do.
[etrntk2] (score 2, diepte 0) I just switched from heel strike to forefoot strike and love the two shoes I started using. For running, I need to feel like the shoe is more snappy with a high energy return. I don’t like the feeling of sinking into the shoe or the running on clouds feeling you’d get from the Hokas. 

I have a neutral gait. 

So back to the question. The shoes I ended up picking out and am training for a 30k with are: Saucony Freedom iso2 (for road running) and Altra Superior 3.5 (for trail running) 

🏃🏻‍♀️🥳
[etro5vl] (score 2, diepte 1 OP) Thanks for the input! I definitely agree about the energy return preference. When I was heelstiriking, I loved the Hoka cushion and meta-rocker design. Now, however, I hate the feeling of squishing into a shoe, and the meta-rocker feels weird on my forefoot strike. 

I’m looking forward to putting some more miles on my original Freedom ISOs!
[etsy99f] (score 2, diepte 1) +1
[etrzx8l] (score 2, diepte 0) I like Brooks Ghosts, Saucony Rides, or NB Zantes. Had to stop using Pegasus because it never felt right in my forefoot, and it's the only shoe I have ever suspected of contributing towards an injury.
[ets03fh] (score 2, diepte 0) I alternate between Five Fingers and Nike Freerun. Can’t do longer distances with the Five Fingers, but they’ve done wonders for my ankles (multiple sprains) and my knee stability before and after ACL replacement surgery. The Freeruns are the only minimalist shoes I’ve found that can fit my wide feet comfortably, but the sole wears down fast and collects gravel.
[etsb0hv] (score 2, diepte 0) I like the Brooks pureflow 7 and Altra escalante.. Brooks launch also works for me. I wear down the soles of Kinvaras wayyy too fast.
[etshpf4] (score 2, diepte 0) I've tried a lot of different brands but to this day my favorite road and trail shoes have both been Altra's, my first pair was the Torin. I just love the zero drop, I enjoy doing barefoot runs every once in a while anyways so wearing zero drop shoes keeps my foot strike pretty consistent. Now the only time I wear anything that isn't at least close to zero drop is during faster sessions in spikes or the newer Nike models that really roll you forward.
[etsn3on] (score 2, diepte 1 OP) The few Altras that I’ve tried really do seem like they work with my form beautifully, and even enhance it, as opposed to having to “fight” some other shoes.
[etsngwc] (score 2, diepte 0) I've had a few running video gait analysis' done and I've always been a heavy forefoot striker. I also have an extremely wide foot so my shoe styles are limited to wide sizes. Right now I'm using New Balance 880s with the 4E model and I like them a lot. I really wanted to try Nike but there aren't any models that fit my wide foot.

I ran in Brooks Adrenaline wide models for many years but in the most recent two models I started having injury issues. Those issues went away when I switched to New Balance.
[etsnqpf] (score 2, diepte 1 OP) Hmm, in my experience forefoot strikers tend to supinate at least a bit, so I wonder if the posting in the Adrenalines wasn’t pushing you even farther out on the lateral side of your foot and harshening your footstrike / gait cycle.
[etsofav] (score 2, diepte 2) That was the theory the running store and gait analysis had. They thought that a stability shoe seems unnatural for my gait. 

I ran in Adrenalines from GTS 4 to GTS 17 with no injury problems. The GTS 18 and 19 gave me Achilles problems so bad that I could hardly walk and had to stop running completely for a few months. That's when I switched. My body did not like the 18 and 19 at all.
[etsraag] (score 2, diepte 0) New balance 890s. Light as a feather, springy revlite sole, fantastic knit upper. I tried the Altra escalate but found the midsole, build quality, and upper to be terrible, any the toe box not for me. What I did learn from those is I like that low drop and lower sole height.
[ettwy0x] (score 2, diepte 1) Seconded on the plantar fasciitis with the pegs. May just be because I was building mileage but I've never had this issue with any other shoe.
[etsl9us] (score 1, diepte 2) Ya, hesitated to include them for that reason. Just picked up some 880s, which would be a better recommendation, but haven't tried them much yet.
[etv47e5] (score 1, diepte 3) That's what I run in now :) (I don't like 1080 or Beacon) - I can't tell if I liked  v8 better, but v9 is feeling pretty good!
[etsecqz] (score 1, diepte 1) Ha I'm the other way around! Altras for years until I found Hokas. I went from escalates and lone peaks to torrents and rincons. I was having ankle mobility problems though and a little bit of heel seems to help. I might try going back after awhile, I do miss those roomy toeboxes!
[etsicfq] (score 1, diepte 1) I ran in only Altras, then switched to Hokas, and now I fluctuate between the two brands every few weeks with my favorites (Bondi 6 and Torin 2.5/3). 

I’m a hard forefoot striker and these are excellent for me.
[etskk1l] (score 1, diepte 0) ASICS Tartharzeal is what I’m running in right now.
[etsn0px] (score 1, diepte 1 OP) What is that guy like? I’ve never even heard of it, even as running industry professional!
[etspazw] (score 1, diepte 2) [link](https://www.runningwarehouse.com/ASICS_Gel_Tartherzeal_6/descpage-AGTAM61.html) 
I use this for most of my workouts and runs, but I’ve got a pair of Hokas for long runs. The tartherzeal is responsive and just works well for me.
[etsokxp] (score 1, diepte 0) I actually love the bostons. Haven't tried the 7's but the 6's have been good to me for a while. I got a lot of mileage of the Zoom Flys too. I also use the Peg Turbos and unfortunately I'm not liking them as much as I thought I would
[etsxel8] (score 1, diepte 1 OP) I’m in the same boat with the Turbos; I thought I’d love them, but I feel like my footstike on the thin-but-soft cushioning causes them to almost bottom out on me.
[etszv2n] (score 1, diepte 2) Both Turbos and Pegs are not working for me right now (as I have been increasing my distances). They are too stiff at the front with not spring effect. I've just moving to Hoka Carbon X and Fly Flyknits (the latter have worked with me in the past). Particularly, the Hokas are really nice for long runs at a 5:00/km pace or faster.
[etsqi6w] (score 1, diepte 0) Saucony Type-A (8) for roads, and Salomon Sense 7 for trails.
[etsx7z4] (score 1, diepte 1 OP) The new 890s are *incredibly* light compared to the old model. That said, I’ve heard that they’re very firm, almost harsh; what has your experience been like?
[etsykv2] (score 1, diepte 2) They are light compared to almost everything honestly.
I think the 'harshness' are comparable to most of the other shoes in the speed trainer category, but I prefer the revlite's springy-ness and response to anything from Asics, Saucony, Brooks, Altra (Adidas is comparable but pretty heavy/dense). I wear them for everything below a 10mi, or for a half marathon race, and I have admittedly a not efficient running form, so I don't think it's harsh.
[etss5qc] (score 1, diepte 0) **Altra Escalante** - very good all around shoe for general mileage.

**Skechers Ride 7** - very plush and bouncy.  I like them for easy slow runs, and I reach for them the most.

**Skechers Forza 3** - when I feel like some stability.
[etsudo8] (score 1, diepte 0) Natural forefoot striker. Also used to be in the Boston , the recent changes made it very firm. I've transitioned to Peg turbo and Skechers Max road (most underrated shoe out there imo).
[ett3o38] (score 1, diepte 0) brooks levitates!! wore nike pegs for a couple years then developed some painful plantar faciitis, and after switchin to the levitates, i feel so much better. however, i only run about 35 miles a week.
[etu3p6j] (score 1, diepte 0) Brooks Launch for sure.
[etvox0t] (score 1, diepte 0) Altra Escalante Racer.
[hilmwqp] (score 1, diepte 0) I'm so particular in the running shoes I buy. They don't make the tongues thick enough nowadays . I wear ankle weights every time I workout.  I love the Hoka bondi's but I hate that the tongue and top of Shoe is made so thin! It's hard finding the perfect pair lol!
[etrkpv2] (score 0, diepte 0) I've not been running consistently for the past 10 years until recently, but across that entire timespan I have worn Vibram Five Fingers.  I seriously doubt this is the type of shoe you want to go for, except with the possibility of wearing them for training.

I'm actually looking to try another type of shoe for long runs and races, so this post interests me.
[etrof9l] (score 0, diepte 3) Especially these days

=== THREAD 3kse4y ===
SUBREDDIT: r/running
DATUM: 2015-09-13  SCORE: 1  REACTIES: 46
TITEL: Strengthening your feet?
POST (source_id=post):
I searched, but apparently no one's asked this before.

I've had some bad problems with my feet this week, having been on them so much (apparently that is caused by calf strain? I had that recently), and running overstressed them a little too much so I've been pretty much been bedridden.

Any ways of strengthening your feet for running/walking endurance? The pain's mostly in the balls of my feet (used to be everything from the knees down, so I guess that's progress), if that helps at all.

Thanks for reading! I need to get running again...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cv01dsg] (score 4, diepte 0) Bed ridden from foot pain?  This is more than just weak feet I have to imagine.
[cv02ft7] (score 3, diepte 0) Lay a small towel out on the floor and use your toes to scrunch it up - and then smooth it back out again.
[cv04xmj] (score 3, diepte 2) At first i did it without dipping below a ledge, but i recommend doing it with the dip. It really helps your Achilles this way.
[cv02lpt] (score 2, diepte 2) Sorry I misunderstood.

If you had an actual calf strain start with stretching and myofascial release work.  If you have good mobility back then continue with myofascial work and start on a strengthening routine including calf raises.
[cv031cm] (score 2, diepte 4) myofascial work is removing any tender areas from the muscles (good healthy muscle doesn't really hurt if you jab your thumb into it hard, however you'll find areas that hurt to be pushed)

You do this by basically torturing yourself and finding a sore area and jabbing your thumbs into it hard, count to ten and release - do this 3 times.

Not knowing where you are at the basic PT type recommendation would be to work towards being able to do 20 at a go (flat footed no weight)

As a point of reference I literally run into boredom issues before feeling a basic calf raise like that.

Once you can do 20 move to a step and start with your heels hanging off and allow yourself to lower them as far as you can and then push up to a full calf raise.  Now work to 20 of these.
[cv03asx] (score 2, diepte 6) I would recommend 3 times.  are you doing them single leg or both  at once.  do single leg
[cv026hg] (score 2, diepte 0) Skip rope. Run barefoot on grass or sand.
[cv041eq] (score 2, diepte 4) Oh, that sucks. Sorry. I had that shit for two years. I tried everything. The only thing that worked for me was sleeping in night braces.  I used these, but there are cheaper ones out there:

http://www.walgreens.com/store/c/futuro-plantar-fasciitis-sleep-support---night/ID=prod3860244-product

I know a guy that slept in a pair of high tops.
[cv05gs7] (score 2, diepte 5 OP) You sure it's plantar fasciitis, though? Seems like it's more in the heel, which I didn't have that badly.
[cv0g01c] (score 2, diepte 6) I haven't examined you or assessed you, so I'm not sure about anything. Your doctor thinks PF, though. It could be. Your plantar fascia goes all along the bottom of your foot. Most people get it in the heel, but you can get it in other areas.  I'd listen to the doctor.

Pic of plantar fascia:
http://www.georgia-clinic.com/blog/wp-content/uploads/2013/10/PlantarFasciitis.jpg
[cv0ib6g] (score 2, diepte 8) It's really variable, but it doesn't heal quickly. Kaiser says that 12 weeks is a short course. 

You can read up on it here:
https://mydoctor.kaiserpermanente.org/ncal/mdo/presentation/conditions/condition_viewall_page.jsp?condition=Condition_Heel_Pain.xml

http://www.mayoclinic.org/diseases-conditions/plantar-fasciitis/basics/definition/con-20025664
[cv0l5qn] (score 2, diepte 10) It's totally up to you as far as how much pain you are willing to put up and how much rest you are willing or able to take. I tried to train through it and struggled with it for two years. I tried everything mentioned on this thread so far.  It only healed when I rested it for six months. 

Place your bet, take your chances.
[cv034c9] (score 2, diepte 0) I used to have something similar. What i did was 100 calf raises a day. 50 in the morning. 50 at night. A month later i was fine.
[cv036xs] (score 2, diepte 1 OP) Apparently calf raises really help with this sort of thing. Were they full calf raises where your heel dipped down below a ledge?
[cv0dxwr] (score 2, diepte 2) I did get new proper running shoes,  but my feet haven't had a chance to enjoy them yet!
[cv0ein9] (score 2, diepte 4) Go and try a bunch on.  I tried on about 15 pairs, ignoring the ones I ended up with,  as I thought they were ugly.  And they are but the minute I put them on,  I knew.  I went to a proper running store and had help choosing.  After years of asics, I ended up with New Balance.  They weren't even the most expensive either!  I went prepared to buy much me expensive ones, Brooks or something,  but these got me.
[cv0j1b0] (score 2, diepte 0) Just make sure (doctor) that you don't have [sesamoiditis](https://en.m.wikipedia.org/wiki/Sesamoiditis) or a fractured sesamoid bone before resuming running.

~

The popular towel and marble exercises actually do **not** exercise the foot *intrinsic* muscles (the muscles they exercise lie in the lower leg, not in the foot).

You can check some exercises [here](http://running.competitor.com/2015/08/training/how-runners-can-improve-foot-strength_134271), but personally I find easier to just use shoes with thin soles and wide toe box (running with them requires very slow gradual transition; or start with walking first). But do not try thin shoes or barefoot if your ball of the foot still hurts, that would only aggravate things.
[cv0jrm3] (score 2, diepte 2) The press test would be a good indicator, yes. From your post I thought it was quite painful, hence my concern (no pain if you press *firmly* with your thumb right in the ball of the foot?). Having a sesamoid bone removed because of fracture is almost career ending.
[cv0jwyj] (score 2, diepte 4) Keep watching it, hopefully it will get better in the next days with rest/reduced volume. If pain increases though, I think it's worth to have it checked out.
[cv0kf4c] (score 2, diepte 6) A mile walk should be a good thing for your foot. Take it easy in the training though.
[cv0rpp2] (score 2, diepte 8) If you can do it without pain (or without having to alter your gait), it should be good.
[cv02c50] (score 1, diepte 1 OP) I can still walk, I just need it heal so I'm staying off of them as much as possible.

I've heard that calf raises helps, since straining your calves affects your foot tendons?
[cv02qel] (score 1, diepte 3 OP) Yeah, the calf strain's been gone but I guess my feet haven't quite recovered from it.

Myofascial work? And how many calf raises would you recommend?
[cv0335z] (score 1, diepte 5 OP) Okay, I've done full calf raises before, 20's not too bad. How many times a day?
[cv03ocf] (score 1, diepte 7 OP) Single leg it is, then. 3 sets of 20 per day sounds good. Thanks!
[cv03u1z] (score 1, diepte 8) Don't ignore the myofascial work.  Calf tightness can cause all kinds of issues in the foot.

I believe standard recommendation for a bad area is twice a day.
[cv047vt] (score 1, diepte 9) Thank you from me too! My feet got super sore during vacation and I didn't know what to do other than stay off them.  Definitely better,  but I will start these exercises too.
[cv05j5j] (score 1, diepte 9 OP) I tried looking for tender spots, but I had a hard time finding any. At first it was my whole foot, pretty much everything from the knees down. After some rest, now it's just the balls of my feet.
[cv061cy] (score 1, diepte 10) Try hunting along the shin bone and where the big and little muscles of the calf merge in the middle of the ball.

If theres nothing thats good, but as a runner I find it doubtful (push harder ;)
[cv02ddl] (score 1, diepte 1 OP) I do a lot of rope, but no grass or sand anywhere around to run on, unfortunately.

I've heard that calf raises helps, since straining your calves affects your foot tendons?
[cv03ays] (score 1, diepte 2) What hurts, exactly? 

If the bottom of your feet hurt when you step on them, especially when you've been sitting a long time or when you were sleeping, you have Achilles tendonitis.  The Achilles tendon wraps around the bottom of your foot and up your calf. When the tightens up, it can feel like you are walking on knives.  

Calf stretches definitely help that. You also want to ice it and probably sleep in a brace that holds your feet in the flexed position. (When you sleep, your foot drops into a relaxed position and the Achilles tendon is shorter. If it stiffens up in that position, it feels like someone stabbed you in the foot when you move it back to the flexed position and walk on it.)

If it's not the bottom of your foot, but more in the bones or middle of your foot, you might be setting up a stress fracture in your foot. 

Either way, you should go see a doctor. Icing your feet will relieves the pain while you wait for your appointment.
[cv03nlg] (score 1, diepte 3 OP) I was at a doctor last week, and they were thinking plantar fasciitis. At first it was my whole foot, pretty much everything from the knees down. After some rest, now it's just the balls of my feet. Walking around this morning isn't too bad, but I'm going to try to refrain from that for today still.
[cv0gedk] (score 1, diepte 7 OP) I see. Do you know how long it takes for something like this to go away? It's gotten better, but it still hurts...
[cv0jlhh] (score 1, diepte 9 OP) I can't really do that much rest, though. I have to walk about a mile to school, and then another back. Plus I'm supposed to be training for a fight next month...
[cv0lpur] (score 1, diepte 11 OP) Damn, that's bad. Sounds like either option is bad...
[cv05ng8] (score 1, diepte 1 OP) How many times?
[cv05agm] (score 1, diepte 3 OP) That's how I did them. Ball of my foot still hurts a little, but if it were at risk for a stress fracture, wouldn't it be swollen, and hurt when I press on it? I don't have either of those.
[cv048pz] (score 1, diepte 0) Glad you asked this.  I also have been having issues after my vacation.  Too much running around in regular shoes.
[cv05fe7] (score 1, diepte 1 OP) Right, same here. Having to carry 2 heavy bags doesn't help, either. I'd rather just strengthen my feet than rely on getting different shoes or insoles or stuff like that.
[cv0e85x] (score 1, diepte 3 OP) Yeah, I'm looking to get new running shoes. Any recommendations?
[cv0eual] (score 1, diepte 5 OP) Nice. I'm probably going to end up getting some at Scheel's, and I'm not sure what their selection is like.
[cv0jjj3] (score 1, diepte 1 OP) I see. I'll have to try those. If I had a fracture, or even a risk of a fracture, wouldn't there be some swelling, and pain if I pressed on it with my hand? I don't have either of those.
[cv0juky] (score 1, diepte 3 OP) Pressing firmly doesn't hurt. Just standing and walking. Not sure what that means.
[cv0k3v2] (score 1, diepte 5 OP) I was at the doctor last week, and they assumed PF. They wrapped it up, and told me to take ibuprofen and rest/ice it. That's what I've been doing, but I gotta walk a mile to school this week, then a mile back. Plus I'm supposed to be training for a fight next month...
[cv0l0gc] (score 1, diepte 7 OP) I walked about a mile and a half yesterday and I handled it alright. You're saying it's actually a good thing?
[cv1232a] (score 1, diepte 9 OP) The pain's not major, it just give me an aching feeling later. Best way to describe it is an ache.

