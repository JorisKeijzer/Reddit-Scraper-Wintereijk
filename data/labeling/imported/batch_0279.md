# Label-batch batch_0279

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
Schrijf het resultaat naar `batch_0279.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: dnm4xm, 1yhrw3e, zph4d8, tftmfj, 17cbp3o).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD dnm4xm ===
SUBREDDIT: r/pregnant
DATUM: 2019-10-27  SCORE: 263  REACTIES: 49
TITEL: I threw up at my fiancé’s feet.
POST (source_id=post):
At 28 weeks I haven’t had ANY morning sickness whatsoever. And then 5am rolls around, I’m standing in the bathroom brushing my teeth. Fiancé wakes up, is standing at the door half asleep trying to open his eyes fully and I turn to face him to say good morning. Instead I bend over and hurl right at his feet. He’s staring at his feet, I’m staring at him, nervously awaiting a reaction. Then we both burst out uncontrollably laughing. 

Everyone I’ve told this to doesn’t think it’s funny at all. I was hoping maybe one of you lovely mother to be’s might find humour in this. 

Oh the fun of being pregnant!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f5coyu3] (score 96, diepte 0) I vomited on my dog three days ago. I get it.
[f5cjrun] (score 60, diepte 0) I used run past my husband in the mornings, while he was eating his breakfast, vomiting bile into a bowl screaming "dont look at me, dont look" to get to the bathroom, didn't vomit on him though. 😂😂 Yet.
[f5d3be2] (score 59, diepte 1) I vomited in my front yard in front of my dogs so hard I peed myself. They were so proud I went potty in the yard like a good girl.
[f5csh42] (score 48, diepte 1) LOL. Threw up on my cat early on. She was not amused.
[f5d4w4f] (score 41, diepte 0) I did this to my husband by accident during my second pregnancy, but it was his fault. We were showering together and I had told him many times how sensitive I was to smells. So what does he do? Fart in the damned shower. So I started puking and it was right on his feet. I warned him, so I wasn’t even sorry.
[f5culjt] (score 37, diepte 0) I’m laughing so hard at this! The other night I got home from work, my husband asked how my day was. As I was explaining it, I threw up mid-sentence...and then continued my story when I was done throwing up. He didn’t even bat an eye lol.
[f5dji45] (score 26, diepte 0) I woke up and puked directly on my husband's back as I was trying to get out of bed. He jerked up as soon as it hit him and literally screeched. He sounded like a pterodactyl.

I'm due exactly a month from today.
[f5cu6ds] (score 22, diepte 2) Hahahhahahhahaaa I laughed harder and harder reading all three of these in a row!! Hahahaa! It was much needed, 28 weeks here :)
[f5d07ps] (score 19, diepte 1) I did this at a Sonic lol we were in the car eating and talking. I got a coney and it did not sit well. He calmly tells me to just open the door and throw up as he continues eating his burger still telling me his story lol 😂
[f5cp1xl] (score 18, diepte 1 OP) PERFECT LOL
[f5cz8t9] (score 18, diepte 0) My husband was using the bathroom and I was rushing out of the house and needed to grab something in there. The smell made me barf but obviously the toilet was occupied so I threw up in the sink. But I was stuck in the terrible smelling bathroom so it kept coming haha it was horrendous. We laughed about it and him being the gem he is cleaned it up and I made it to work on time. Pregnancy life, barfing before work like it’s nothing.
[f5cvej4] (score 14, diepte 0) This is my favorite post on this site now. Hasn't happened to me but it very well could have several times 😂 I'm glad you guys were able to find the humor in it.
[f5cjyk3] (score 13, diepte 1 OP) Ohhhh noooooo! Being pregnant is an adventure for both parties for sure 😂
[f5ctxbv] (score 12, diepte 0) I did this once! Luckily he was standing by the toilet and I projectile vomited in the toilet! It just came out of nowhere!!
[f5epold] (score 12, diepte 0) When I was in the first trimester my young cat was so concerned about me being ill he came with me to the bathroom. This is where I discovered 3 things. Me being sick made the cat sick, the cat being sick made me sick and that he needed to stay out of the bathroom or the cycle continues for over an hour and becomes very messy lol.
I'm 38wks now and he just sits on the stairs waiting for me whenever I have to run.
[f5czw7p] (score 10, diepte 1 OP) LOL that is way too funny! I’m just imagining him on the toilet and you in the sink haha. We’re making some lovey memories
[f5d2prn] (score 10, diepte 0) I threw up mid dinner once and couldn't make it to the bathroom, so used the kitchen sink! Husband brought me water and rubbed my back. When I finished, he goes "Guess I'm not eating either" LOL. Oops sorry babe!
[f5cji1e] (score 7, diepte 0) Funny! At least he can laugh with you :)
[f5eeq68] (score 6, diepte 1) OMG, dying over the "screeched like a pterodactyl". I'm up feeding my LO and trying to hold in the laughter so as not to fully wake her 😂
[f5eplwr] (score 5, diepte 1) In my sleep deprivation, I read this as you telling OP's story to your husband and throwing up mid-sentence.  Either way, sounds like you and OP have keepers!  Nice to have some fun during somewhat unpleasant situations.
[f5d1mww] (score 5, diepte 2) I needed the laugh! Currently 35+2 and am hurrrrrtin’ lol
[f5dqk8e] (score 5, diepte 0) With my first I also only had to throw up once. 
Also on my partner’s shoes and pants 
Also only in public at a tram stop with an audience. 
I’m counting it as a win cause I didn’t do it on the tram itself.
[f5e9py0] (score 5, diepte 0) During labor, I puked IN my boyfriend's hands. He was trying to give me a new puke bag, but wasn't fast enough. So... 🤷🏼‍♀️

It was so gross and I apologized once I stopped barfing. He was totally cool about it, though. He just washed his hands and that was that.
[f5ciwiz] (score 4, diepte 0) Classssic!
[f5cyid3] (score 4, diepte 0) Ummmm, this made me laugh out loud lol
[f5f3x23] (score 4, diepte 1) This is hilarious! Totally his fault :P
[f5dndzx] (score 4, diepte 0) I'm literally in reddit right now after throwing up for no reason as I was trying to go to sleep. 31 weeks here
[f5cuq9f] (score 3, diepte 0) Yes! That is funny and unfortunate. You’ve got to find humor in it all. So kudos for both of you rolling with it and being light hearted ♥️
[f5cyomn] (score 3, diepte 1 OP) Glad I could entertain you!
[f5d84c9] (score 3, diepte 3 OP) You’re so close!!!!
[f5d2qxm] (score 3, diepte 0) hahahaha awww this was both funny and cute ❤️❤️
[f5dv3e3] (score 3, diepte 0) Pregnancy is wild!! Why not laugh at it (it’s better than crying anyway). I’ve definitely eaten my breakfast to grab the bowl a second later because I started dry retching suddenly (I’ve never actually thrown up). So I feel you!
[f5dyuwp] (score 3, diepte 0) Omg nooooooo lol!!!!!! That is TOO funny. GOOD MORNING HONEY 😭😭😭😭
[f5edrr7] (score 3, diepte 0) I am one week postpartum and I just fully brushed my teeth for two minutes without it being a race against the gag reflex. I never barfed but I never got more than a quick brush in for my
Whole pregnancy...and I did get a kick out of this post!! Why are partners so amazing?? Lol what did we do to deserve folks who love us at our messiest?? 🥰
[f5fzhtg] (score 3, diepte 1) Glad the tooth brushing thing isn't just me lol I used to be able to scrub almost to my throat but now brushing my molars is pushing it for gagging lol
[f5glcn3] (score 3, diepte 2) YES! Any swoop remotely near the molars and it's just shooting out of me projectile style! Then I'm there doing the brush-puke-rebrush-puke-rebrush for 10+ mins straight because I don't want vomit rotting my teeth. Now even the smell of toothpaste sets me into gags :/ At least that and extended hunger are the only two things that make me throw up...
[f5f18fq] (score 3, diepte 0) Hahahaha. I threw up in an important meeting at work and had to swallow it.
[f5f4xzg] (score 3, diepte 0) I haven't thrown up on anyone or anything BUT brushing my teeth has been a trigger for lots of dry heaving my entire pregnancy.
[f5glz86] (score 2, diepte 3) Hahaha yeah ive had way to many dry heave mornings from brushing
[f5fz63z] (score 2, diepte 1) Haha awww kitty has sympathy pukes.
[f5flk4l] (score 2, diepte 0) And this is why i had a special puke bucket with me at all times until about 16 weeks lol
[f5gdmnr] (score 2, diepte 0) I need a laugh this morning. Thank you for sharing!!
[f5gme2v] (score 2, diepte 0) I don't have to deal with morning sickness either, but brushing my teeth always sets me off. One time it made me projectile vomit on my fiance's feet in the shower and he rinsed it off and hopped out as quick as possible repeating "Nope! Nope! Nope! Nope! Nope!". I almost fell over from laughter! Now anytime I brush my teeth he runs off in fear 😅
[f5hj57g] (score 2, diepte 0) Good news though!! It did seem to immediately stop being a problem once I had my baby!! So hang in there!!
[f5hlydg] (score 2, diepte 0) THANK YOU for the this thread, you amazing, vomiting human beings. 😂😂 Somehow finding a way to spin this horrifying symptom into something hilarious. You’re all incredible.
[f5hyvyz] (score 2, diepte 0) I vomited into my mouth twice driving today, ended up with tears streaming when I got home. 34 weeks like, its been a long year!!!!
[f5kj9do] (score 2, diepte 0) Can’t say I e had that moment but I did pee on my bf. He loves to tickle me on the belly and sometimes takes it too far. We always laugh and he’s super supportive lol but it’s also been the second time. He just says isn’t cute afterwards while I’m all embarrassed.
[f5ifr9q] (score 1, diepte 1) Lmfao, your comment is great. I hope I never puke on my man😂
[f5ijc0u] (score 1, diepte 2) I hope you don't either! 😂

=== THREAD 1yhrw3e ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2026-12-10  SCORE: 0  REACTIES: 48
TITEL: Any relief for feet? Insoles?
POST (source_id=post):
Have been to Disney four times over the last few years and going again over Christmas. I’ve yet to discover a way to keep my feet from aching due to all the walking. Always get new shoes, and have tried several different brands of gym shoes. Makes no difference. By end of day one my feet are sore, and continues each day. 

Got  pair of Brooks for this trip, and considering trying insoles. Either the kind that fills the whole shoe, or just the heel. Any theories on if either would help or not? Maybe there is no avoiding it, but a trip with less foot pain would be great.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19txea58bbhz5] (score 1, diepte 0) I use a foot roller and if it's really bad I soak my feet in epsom salt and take ibuprofen.

Insoles might cause you more pain.
[19txebf1viked] (score 1, diepte 0) Crocs have been pretty kind to me, and have the benefit of drying out extremely fast after rain. 

Of course, you'd be wearing *Crocs*, but that's a price I'm willing to pay.
[19txeiz62k0qp] (score 1, diepte 1) I second the vote for Crocs. Can walk all day in the parks, and no foot pain.
[19txgja4l6vnm] (score 1, diepte 1) Crocs and socks may not be winning any fashion awards but they saved my feet on my last trip after my mostly worn in shoes gave me blisters.
[19txhcyclz5c3] (score 1, diepte 2) This. 😂
[19txjbrdbslhg] (score 1, diepte 1) This - there's a reason Disney sells Crocs in the park. They're very popular and I'm a convert
[19txkseyltqyo] (score 1, diepte 1 OP) My wife would disagree, but appearance is not my concern. It’s funny though when I see people at the parks wearing Crocs, I think of how much their feet must hurt at the end of the day. Guess I’m wrong.
[19txef948h1oj] (score 1, diepte 0) https://a.co/d/0bPcTycO

These feel like I woke up with a brand new set of feet
[19txej6mwdmf9] (score 1, diepte 0) Brooks are my footwear of choice for both the parks + my job (I work at a hospital). I ditch the insoles and put in my custom orthotics.
[19txejnbn7i6a] (score 1, diepte 0) Alternate between two pairs of good shoes and take advil each night before bed to reduce the swelling.
[19txez63uqv9d] (score 1, diepte 1) This. Letting one pair dry out and regain their cushion is a lifesaver. Even doing this mid day with a sock change will feel so good. We do about 25-30k steps a day on most park days and I like to elevate my feet when we get back to the room.
[19txhaau78udh] (score 1, diepte 2) Pro tip: If you take a resort break mid day, *change shoes*. 

Even two "identical" pairs of shoes hit different, blister-wise.
[19txhivk6gvr9] (score 1, diepte 1) Also, stretch every night and morning, foam roll (I use a Nalgene bottle as a foam roller while traveling), and give yourself a good foot massage at bedtime.
[19txel8oo9l1h] (score 1, diepte 0) Last time I went we took some Ibuprofen and Tylenol in a little plastic baggie and popped some around noon each day. Really kept the foot tiredness at bay.  You can take one and then the other a couple hours later.
[19txenx4mdt50] (score 1, diepte 0) Dr. Scholl's Walk Longer Insoles - Comfortable Plush Foam Cushioning Inserts for Walking, Hiking, and Standing on Feet All-Day with Arch Support - Walk 50% Longer Without Muscle Fatigue

I got the above on amazon and put them in pair of Asics, and they did help. I don't think it is ever totally avoidable.


I also started wearing these socks: Brooks Ghost Lite Socks, Running Socks with Arch Support
[19txewyzasds4] (score 1, diepte 0) You're probably not going to like this answer, but like with any physical activity: you have to train. Get out and walk as much and as often as you can! I walk 40+ miles per week and Disney is no sweat (minus the inevitable sweat). No amount of shoe options will make up for something your body isn't conditioned for.
[19txg5fmy65dv] (score 1, diepte 1) I walk at least 30 miles a week, for me the walking at Disney isn’t a problem.  It’s the standing…once I stop moving is when it sucks, especially by day 4.
[19txgh7chmfur] (score 1, diepte 2) Core workouts help with that! Goblet squats are my favorite.
[19txgpt9h3jk1] (score 1, diepte 3) Nice, I’ve been trying to come up with more exercises for that specifically.
[19txf84mrrp36] (score 1, diepte 0) I had a pair of Stride Soles made from a scan. Thinner than the orthotics I was sized up for, and the arch is still there. The shoe was fine. The footbed was not.
[19txfdauu043p] (score 1, diepte 0) 6’7” 256lbs, power step full length inner soles are great (they are rigid, not flimsy) and brooks beast shoes…. Those suckers let me walk around Disney from sun up to after dark 5 days in a row without arch pain.
[19txfhxyvychs] (score 1, diepte 0) Lol. No. But also when I was local, I wore Oofos flops. We used to go twice a month.
[19txfsae7pcjp] (score 1, diepte 0) Sanuk yoga mat Flip Flops.
[19txfw2goc1j9] (score 1, diepte 0) Please post **FAQs** and **general questions** and comments in our weekly stickied **FAQ megathreads** [(sort the sub's front page by **Hot**)](https://new.reddit.com/r/WaltDisneyWorld/hot/).

If you’re posting a question(s) that has been **previously discussed at length in this forum** (or others like it) and/or something that can be **answered** with a **quick Google search** — or with a **one word/sentence reply** — it probably belongs in the **FAQ/general question megathread.**

**Examples** of questions/comments that belong in the **megathread** include things such as:

* What are some **tips/tricks/must-do's/hidden gems** for a **first-time visitor**?
* Why is [X] **attraction down** right now? **When** will it **reopen**?
* What **advice** do you have for **taking a baby/toddler** to WDW?
* How do the **new Lightning Lane Multi/Single Pass (LLMP/LLSP)** systems work? Are they **worth the price** at MK/Epcot/HS/AK or for [X] attraction and/or during [X] dates?
* What should I do to **prepare** for **the weather (heat, rain, hurricane, etc.)** during my upcoming trip?
* What are the **crowds** and **wait-times** like during the **week/month of** \_\_\_\_\_\_?
* In **what order** should I do the **parks**?
* What's the **cheapest way to purchase tickets** for WDW? When will **room/ticket discounts be offered again**? 
* What type of **shoes/bag/stroller/gear/mobility scooter** do you recommend for the parks?
* I'm thinking about taking a **solo trip**. **Should I** **do it**? Any **tips** or **advice**?


Please [message us](https://www.reddit.com/message/compose?to=%2Fr%2FWaltDisneyWorld) if you have any questions.
[19txgx0u5zpvn] (score 1, diepte 0) Moleskin is a lifesaver.  
One trip I really thought I had ruined everything on day two of the trip, but moleskin got me back on track instantly 

I’ve even bought some at Grand Floridian when forgot to bring it before.

Buy in advance from Amazon, cut into appropriate sizes before leaving, I’ve even donated to people in the park who I’ve seen stranded
[19txiuqll0czk] (score 1, diepte 1 OP) I have never had trouble with blisters, just aching feet.
[19txkepasqmyr] (score 1, diepte 2) Yeah, I’ve never had blisters either.  
I use for aching feet.
[19txhyuxhqgg3] (score 1, diepte 0) My trick: feet up the wall for 20 minutes every night then a warm (not hot) bath.
[19txj10xvsb7l] (score 1, diepte 0) Good shoes. Plus inserts. Plus lots of walking between trips so your legs and feet are “ready” for long days at Disney. Once I started training for RunDisney races - and got good shoes / socks / inserts?  It’s no issue anymore.
[19txj2zq5g890] (score 1, diepte 0) Your answer is probably going to be “yes,” but have you tried Hoka’s? I basically bought them just for the purpose of walking at Disney, and they were a lifesaver. 

Granted, my feet are still sore to some degree by the end of the night, I don’t think you can ever fully get away from that. But significantly less so than usual, and my legs and back aren’t sore at all which they normally would be, and I’m fully recovered by the next morning.

Also, you mention that you “always get new shoes” — this might be part of the problem. Anytime you get new footwear, no matter how comfortable, it will take your feet some time to break them in and adjust. If you’re just pulling out a brand new pair and wearing them to that extreme immediately, you’re going to have pain.
[19txkntb28o8x] (score 1, diepte 1 OP) I have not tried Hokas. 

I should have explained it more clear, but I don’t just buy shoes and go straight to Disney. I do break them in first. We buy them ahead of time, but mainly for the purpose of Disney.
[19txjexlldsjl] (score 1, diepte 0) Avoid Hokas, I run 15 miles a day for excercise and my past trip at Disney World destroyed my feet. I used my well used Hokas and my gosh, the blisters on my feet were something else. I had to go and get band aids from the first aid location near the front gate. I have done over 12 trips and never experienced this before.

I got a new pair of New Balance, and so far so good. Everyone will have an opinion, go to a shoe store where you can get fitted and try it out.

Start walking distances prior to your trip that way you won’t be as sore lol. Have an awesome trip, good thing with Disney you get tired you can hang out in a line Que or catch a show somewhere to get some feet off the ground time.
[19txjmlprbkcl] (score 1, diepte 0) Insoles with arch support are necessary for me. I would recommend going to a running store and have them analyze your gait to see where you might need more support. Compression socks help too, if it's not too hot. 

Sincerely, 

Guest who gets to deal with flat arches at work AND on vacation
[19txjnp4ydqrn] (score 1, diepte 0) I cant recommend vionic shoes enough (orthopedic footbed), a foot roller (spikey ball) at the end of each day and training before a trip to build stamina.
[19txkg7pmm4le] (score 1, diepte 0) My Brooks are amazing running shoes but they hurt when I use them for walking!

I swear by Teva Tirras. Not the original design but the Tirra design, the original has a hard plastic that digs into the side of my foot.
[19txkihbbg69w] (score 1, diepte 0) sketcher makes very comfortable shoes. I have never had a problem with them while visiting disney. I did 40,000 steps and my feet weren't a problem, my knees though is another story thats why I take aleve.
[19txkn1m10pmq] (score 1, diepte 0) Alternating shoes. I wear Hoka Bondis but also flip flops 🤷‍♀️😂 my feet generally feel better with less supportive shoes until I found the bondis. My daughter wears converse religiously at home but must wear Hokas only at the parks or she’s in tears. She also brings at least 2 pairs to alternate.

=== THREAD zph4d8 ===
SUBREDDIT: r/nursing
DATUM: 2022-12-19  SCORE: 50  REACTIES: 42
TITEL: Clove Shoes Suck
POST (source_id=post):
After seeing an article about how Clove makes these great shoes for nurses in Time magazine or something and reading great reviews, I was ready to jump in.  I ordered a pair.  They looked great.  They slip on.  They're easy to clean.  Fantastic... until I wore them.  They're floppy, and super unsupportive.  My feet really hurt after a 12 hour shift.  So I went out and bought some $50 insoles.  The shoes are generally ok now, but after 3 12s, my feet still hurt.  I'm not ready to throw out my now $160 shoes/insoles, but I'll never buy a pair again.

Save yourself the pain and money.  Walk around in shoes before you buy 'em.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j0t1mbk] (score 34, diepte 0) Asics have been the only truly comfortable shoe I’ve ever worn.
[j0t5nx0] (score 16, diepte 0) They’re absolute trash. Get some Hokas or Brooks and don’t look back. I guarantee it
[j0syejg] (score 11, diepte 0) Yup. Got suckered with the Black Friday deal. I also had to put inserts into them. My feet hurt. My feet are sweaty. The shoes crease realllly badly. I’m with ya. Those shoes are absolutely not made for nurses.
[j0t72co] (score 11, diepte 0) i like them! i switched to on clouds because i thought my cloves could be comfier, and omg did my feet hurt at the end of the day sometimes. switched back to my cloves after a few months of the on clouds and they feel sooo good.
[j0ti7ed] (score 11, diepte 0) Crocs are a much better investment imo
[j0tnf3g] (score 10, diepte 1) I’m a Birkenstock purist myself.
[j0t2f0d] (score 9, diepte 1) Gel nimbus FTW. I can work 16hrs without foot pain or discomfort.
[j0tdq2u] (score 9, diepte 0) Been wearing hokas before they got popular with healthcare people. Got it back in 2018 to help with tendonitis. I can go 12 hours without sitting down and no sore feet.
[j0t8buf] (score 5, diepte 0) I have flat feet and cloves have been a game changer for me. I used to almost be in tears everyday after work, but my feet never hurt now!
[j0u0jfw] (score 5, diepte 1) Croc gang
[j0tjwd7] (score 4, diepte 0) Their customer service is ass as well. I had a similar experience, they hurt my feet so I returned them. Waited for ages to get a refund, it didn't come. I contacted customer service & they told me the tracking showed the shoes were shipping but never returned to the warehouse. So, they didn't owe me a refund & suggested I contact my credit card company, PayPal. PayPal gave me a run around & long story short, I never got my money back. I posted this complaint on their Facebook, Twitter & Instagram & they blocked me. Shit tier company.
[j0svt64] (score 3, diepte 0) Looks exactly like the Nike model. 

One of my co-worker who has them told me not to buy one because of what you said, plus they get hot and sweaty.
[j0t52bs] (score 3, diepte 0) I was looking for a show like that after I was emptying a Foley and accidentally got it on my show

I think the draw is they can be wiped clean

But my issues were they squeek like hell and they have no cushion in them and they just don't feel tight even when I pull the string up. 

It's an ok shoe for me but I certainly don't rave about it
[j0u3rb0] (score 3, diepte 1) I switched from cloves to hokas and will go back to cloves lol
[j0u92iw] (score 3, diepte 1) Same! I have flat feet and with the cloves I never have feet or knee pain. I bought an insole for heel cushion and its been a game changer.
[j0tmoo6] (score 3, diepte 1) I not only worked in my hokas, but I ran marathons in them. Best shoes, running or otherwise, I’ve ever owned.
[j0termt] (score 3, diepte 0) I’ve worn SAS shoes for years and my feet never hurt after even 5 12’s in a row. The customer service of that company is fantastic and I’ll honestly never want to buy a different brand of shoe for being on my feet so long. I remember I wore a pair for like 3 weeks before I realized they were too narrow and they replaced them with a different size no questions regardless of being worn. I asked if they had the shoes I liked in black and they offered to make a pair custom for me. They’re a bit pricey like mid $100-200 range but they last and you can take the insoles out and wash them so they don’t stink.
[j0swqb0] (score 2, diepte 0) I hated them! I wore them one day. Hated the look. Hated the feel.  Threw them in the trash
[j0tu46q] (score 2, diepte 1) I can attest to this. My first nursing job I wore Asics. Skechers arch fit shoes are very good as well.
[j0uzq26] (score 2, diepte 1) Memory lane- my mom wore SAS in the 80s
[j0syf0l] (score 1, diepte 1) Yes they do not breathe at all. I would rather throw a pair of shoes out every year than wear these until I get my money's worth.
[j0u2abp] (score 1, diepte 1) I won a free pair of the Nike ones and they were so awful, I couldn’t get through a shift in them. When I saw the clove ad, I thought the same thing!
[j0x8s26] (score 1, diepte 1) My feet are sore by hour 9 or 10 in my ASICS. I have a pair of HOKAs on the way, and I'm hoping they'll be a bit better.
[j0t4jm4] (score 1, diepte 0 OP) I wore Merrell Jungle Mocs for a long time.  They had kind of stiff soles, so you could hear me walking down the hall from a mile away, but they always felt good, and were easy to clean.  I'll be going back to them very soon.
[j3hbvmt] (score 1, diepte 1) They double as a quintessential dad shoe!
[j0ttuwi] (score 1, diepte 1) Valid points! I had to size down on my Cloves, they were miles too big in my regular size. I get compliments from staff and patients about the juniper/orange color ones that match my scrubs. Some of my coworkers have several pairs! And I can very easily spot them at a glance.

Like OP I wore Merrell jungle mocs for a long time and wanted a nice shoe just for work. I'll look into Hokas when my Cloves give out. I use their included pens every day. 🖊️
[j0u3hk4] (score 1, diepte 0) See I find cloves fine and hokas are super overrated. I don’t like too much cushion in my shoes and I think the toe base is wider in cloves.
[j0u7s6d] (score 1, diepte 0) I love my Hokas, they're the Rincon 3 style and I have 3 pairs. I didn't love the other hoka styles but these are great! I agree though, much better to try them on before buying online
[j0u8xtc] (score 1, diepte 0) Whats funny is cloves have been the only shoes that dont hurt my feet ot knees. I bought $10 insoles and they have been a dream. 
I have flat feet so many shoes cause pain because of the arch support.
[j0u90ma] (score 1, diepte 0) They are damn wide!! I sent mine back the first day I tried them on because while they fit length wise, I could slip my feet out with the laces tied due to the width. They were also not comfy.
[j0uap8y] (score 1, diepte 0 OP) Twelve hours and a night's sleep after my last shift, and my feet still hurt.
[j0ucef3] (score 1, diepte 0) Don’t wear the same shoes back to back. Gotta alternate. But yeah sorry your new clove shoes suck. I wear running shoes. - specifically Hokas
[j0uix51] (score 1, diepte 0) I really like them. Different strokes for different folks. Sorry they didn't work for you.
[j0uz8fn] (score 1, diepte 0) cloves suck. great concept, poor execution. i keep going back to my nikes.
[j0v5qby] (score 1, diepte 1 OP) I agree completely about the concept... and completely about the execution.
[j0v66qi] (score 1, diepte 2) i love being able to clean them with bleach or a heavy duty cloth. love being puncture proof. but jesus, those things HURT. feels like walking on a hard floor all day. 

i love being able to clean them with bleach or a heavy-duty cloth. love being puncture-proof. but jesus, those things HURT. feels like walking on a hard floor all day.
[j0v9npo] (score 1, diepte 0) Send them back. 

I bought a pair a year ago for my first job. Lasted two shifts in agonizing pain. Cleaned them off. Shipped them back. Got my refund. 

I bought some brooksrunning and shoes instead. Easy to clean. Feels like walking on a dream. Haven’t looked back.
[j0vbuys] (score 1, diepte 0) Love my cloves! I have a couple of pairs and have gifted a few and they've always been well received.
[j0w00a7] (score 1, diepte 0) Brooks gang 😎
[j0wqtbi] (score 1, diepte 0) Hoka!
[j0wt6j4] (score 1, diepte 0) Am I the only one who can’t wear Cloves because they’re excessively squeaky?! It sounds like I’m on a basketball court.
[j0x8lrg] (score 1, diepte 0) I knew this would be the case! I almost bought them. They have a great marketing team...
[j0xgia4] (score 1, diepte 0) I threw mine out after two months. Bummer but hopefully they’ll improve
[j43g86f] (score 1, diepte 0) Yeah I would just say go to a running shoe store and test out some maximum comfort sneakers . Honestly though I think hokas are way over rated too. To me the Nike Pegasus line are incredible or the Saucony endorphin line or Altras are to me much more comfy than hokas but yeah def don’t buy those ugly Instagram shoes ( cloves)
[jmnwwao] (score 1, diepte 0) They're terrible especially if you have flat/wide feet!!

=== THREAD tftmfj ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2022-03-16  SCORE: 6  REACTIES: 42
TITEL: Shoe Recommendation
POST (source_id=post):
My feet are dying. I'm currently wearing cheap Walmart Croc style slips with no cushioning. I'm pretty confident that I'm developing plantar fasciitis, my feet are purple after my shift, and maybe on the cusp of an ingrown toenail? It's time for an upgrade but I haven't come across anything that seems worthwhile and shopping online is always a gamble. What are you guys wearing and how are your feet holding up?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i0xtnfp] (score 13, diepte 0) Danskos - your feet are essential tools for work that you literally cannot afford to lose. You will suffer for a lifetime if you do these long hours on your feet without proper support. I don’t even notice how my feet feel (they don’t hurt!) except for on the longest of Saturday open to close doubles…truly the best investment I made was in great work shoes. I even wear them at home when I’m doing chores, they’re comfy enough to be house shoes.
[i0xw733] (score 8, diepte 1) Came here to say this, these are excellent shoes and their XP 2.0 are no slip (clogs). They also have lace-up styles. 

I also really like compression socks. I have Sockwell compression socks and they are comfortable,  effective, durable & look like "normal" socks. They are made out of very soft merino wool and so are very good at resisting odor. 

For the toenail - the Danskos will help as they have a roomy toe box.
[i0xqpmx] (score 7, diepte 0) Try support socks- compression
[i0y6abp] (score 6, diepte 0) I recommend getting two or three pairs of different styles. First, they won’t stink as bad if you give them time to dry by alternating. Second, I’ve found that switching up can help move the pressure around the foot rather than letting it build up in a specific spot. Not based on science just personal opinion. Also it can help to compare comfort levels since it’s fresh in your mind, and you know if your feet always feel worse after wearing one pair not to buy them again. 

Good luck with the plantar, I tried almost everything ever mentioned and honestly the only thing that worked was getting out of the industry. Traded foot pain for carpal tunnel. Repetitive stress is a bitch.
[i0yv8kb] (score 5, diepte 1) I switched to knee-high compression socks a few years ago, they're incredible, my feet used to swell up and throb so much I would stick them in an ice-bath after a long shift.
[i0xyh3z] (score 5, diepte 5) I'm talking about how your mother should have swallowed you.
[i0z44ug] (score 5, diepte 1) Fun story: I picked up a hitch hiker named Willard in South Dakota in like, 2011. We wore the same size shoes. I had an extra pair (with superfeet insoles) in my back seat that I gave to him.

Hope you're still out there Willard, you crazy fella.
[i0yp2lb] (score 4, diepte 3) I’d rather spend $145 once a year than $25 multiple times a year for shoes that are way less comfy and worse quality. how your feet feel affects your entire body like…we are basically doing athletics all day why treat your body differently than an athlete would 🤷🏼‍♀️ you deserve high quality tools to make your job easier!
[i0xr505] (score 3, diepte 1 OP) I just looked it up, this may be the way. Also something I can wear at home. I appreciate you
[i0xukvp] (score 3, diepte 2) beware all socks get very stinky no matter how much you spend!
[i0xwb1l] (score 3, diepte 1) I would hide all your important shit during morning set up if you came at me (or coworker) with that crap lol.  bet you're a treat to spend a shift with.
[i0y0dw2] (score 3, diepte 1 OP) Ah, that toxic coworker nobody likes. Not being a bitch was the first thing I tried, but my feet still hurt so I'm opting for the money route. Thanks though
[i0xs975] (score 3, diepte 0) Superfeet insoles give a lot of extra support.  Never liked clogs, I wore Nautilus slip ons; now i wear wolverine boots but im not cooking now
[i0y05on] (score 3, diepte 1 OP) Just checked out those insoles, I think that'll be something I pick up coupled with some good shoes. Much appreciated
[i0xvwml] (score 3, diepte 0) If you look on Sierra Trading Post, you can find great deals on good shoes. The availability changes frequently and read the descriptions and reviews to get additional information.       It’s also good to alternate work shoes during the work week. I don’t know if you have ever been to a chiropractor, but keeping your spine in alignment keeps your circulation moving. That is my 2 cents from a nurse.
[i0xxe19] (score 2, diepte 3) and when you're flipping out looking for your stuff falling behind I'll ask if you too, have tried not being a bitch?
[i0ykr0c] (score 2, diepte 2) They look awesome but 145$ 😳
[i10lw0q] (score 2, diepte 5) I actually do wear pro non slip crocs on Sundays which is my deep cleaning day - I would definitely recommend having two pairs (they don’t both have to be expensive obviously) but it cuts down on smell and wear. But yeah Danskos last me more than a year I was just saying as an example it’s more cost effective to spend a lot one time than a little multiple times a year
[i0xztjc] (score 2, diepte 1 OP) Thank you, I'm definitely putting these on the list
[i0y00ye] (score 2, diepte 1 OP) Most definitely looking into that, thanks. I've also been thinking about seeing a chiropractor, I often catch myself with poor posture and have thrown out my back more times than I would like for my age
[i0ya94y] (score 2, diepte 0) Compression socks, Mozos, a tennis elbow brace, and a few sit ups (bc I bend at the waist all day) are on the same level as my phone, keys, and wallet. Been working the same alternating pair of shoes for a year and a half so far...
[i0ylboz] (score 2, diepte 0) Compression socks + Birkenstock kitchen clogs. They don’t have the Dansko heel to roll your ankles on.
[i0ysyp3] (score 2, diepte 0) Try red wings
[i0zcuqe] (score 2, diepte 1) I second Red Wings. A co-worker recommended them after my Birkenstocks ripped in half. I spent extra on insoles and it was totally worth it. I've been walking on clouds
[i0y1ft5] (score 1, diepte 1) Ah the burger flipper who talks shit but can't back it up. Been a while since I've seen one you sorry sacks of shit
[i0y0dwp] (score 1, diepte 2) yes, I would never buy shoes that aren’t non slip haha
[i10ilw1] (score 1, diepte 4) I do need some kitchen shoes. I almost bought crocs but backed out last second lol. If they really last all year then I’d say it is worth it, I’m just really frugal since all this pandemic bs
[i0zdpf2] (score 1, diepte 3) I have a pair that I wore nearly every day for 3 years without issues. I still wear them once a week now. 

That cones out to about $50 a year for shoes that support my feet and knees and don't damage my joints.
[i10j5nf] (score 1, diepte 4) Wow ok everyone saying they last years so maybe it is worth the price tag
[i0y0jeo] (score 1, diepte 2) Chiropractors aren’t real doctors and it’s the same as like cracking your knuckles - feels nice for a minute but has no real effect for posture or back issues. You may need physical therapy.
[i13fldv] (score 1, diepte 3) That is not true at all! Chiropractors are Doctors of Chiropractic Medicine and licensed. They treat problems of the musculoskeletal system, teach nutrition and other holistic modalities. 
I am an RN and have benefited from chiropractic treatment. Spine doctors and surgeons I know and have worked with suggest chiropractic treatment to correct spinal problems to avoid surgery down the road. 
Comparing cracking your knuckles to chiropractic adjustment is way off. I certainly wouldn’t allow anyone else to adjust my neck or spine other than a chiropractor. 
Physical Therapy is also an important medical treatment.
[i13gbwc] (score 1, diepte 2) I have been seeing a chiropractor since I was age 17 and that was in 1972…. So you can guess my age! Lol!  It has helped me keep mobile and my chiropractor helped keep my spine working well when I fractured my cervical and thoracic spine. My spine doctor advocates chiropractors. 
By the way two of my children work in the restaurant field and they see a chiropractor too! I took them for adjustments here and there since they were born.
[i0ys8td] (score 1, diepte 0) I recommend SAS shoes. I had plantar fasciitis and they helped. I have convinced 4 people that I currently work with to switch, when they were diagnosed with plantar fasciitis. They love them and the pain stopped. I usually buy the thicker insole which help if you’re a bigger guy. Each pair has lasted over year and a half almost two. The tread is what wears on the shoes. They are hand made here in San Antonio. Good luck
[i0ywqw2] (score 1, diepte 0) I'm a big fan of Blundstones. They cost a lot, but I'll easily get 3-4 years out of a pair.
[i1089u2] (score 1, diepte 0) consider Sketchers or New Balance they can help a lot

https://podiatryadvice.com/best-restaurant-shoes-for-plantar-fasciitis/
[i10xktv] (score 1, diepte 0) Get two pair of shoes to rotate and don’t buy cheap. Never cheap out when it come to your feet. Change socks during shift. Give them a good soak in warm epsom salt water after work. Happy feet, happy cook.
[i116m1k] (score 1, diepte 0) Rockport.  I had to stop wearing them b/c they changed style and no longer fit my feet, but that might not be a problem for you.  I suggest them because they were easily most comfortable sneakers I’ve ever worn.  These days I make do with New Balance, but they’re not the same.
[i13z9fj] (score 1, diepte 0 OP) I appreciate all of your advice and recommendations. Going to be upgrading my foot care regimen
[i0xz7ka] (score 0, diepte 6) Ok 😆 have a good one 👍🏻
[i0xy2jo] (score -6, diepte 4) The fuck you talking about? 😆

=== THREAD 17cbp3o ===
SUBREDDIT: r/Chefit
DATUM: 2023-10-20  SCORE: 23  REACTIES: 42
TITEL: How do I deal with the debilitating foot pain
POST (source_id=post):
For context, I am a plus size 27f and I just started out interning at a pastry kitchen in a hotel. 9hr workday in a 6day workweek and it's currently the end of the 5th day, I'm just about to sleep. I really like the baking aspect but I just feel like my body's gonna be obliterated. I wear proper kitchen clogs, compression socks, even roll a lacrosse ball under my feet and body pain meds don't work. I was planning on working abroad and maybe even follow my brother to NZ but I just don't know if I could take it if it's gonna be like this. It doesn't help that my commute takes at least an hour and 30 mins or more lol. Idk I just feel so lost, like, is this what's gonna hinder me from what I wanna do?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k5oyms0] (score 27, diepte 0) 1. If you can, go to a podiatrist. Your feet are really important and you’re better off preventing issues before they come up than dealing with them 10 years down the line.

2. Your body is going to need time to adapt. You’ve just thrown an entirely new stimulus at it and you’re sore. It’s the same as someone not working out then suddenly deciding to workout 2 hours per day 6 days per week. They’re going to be sore and in pain because their body is not adapted to that amount of work. I find my body takes about 2 months to adapt to a new job.

3. Exercise and physical therapy will help. I know right now the last thing you want to do is be more active but it will help. Take a walk after work. Look up exercises for plantar fasciitis and foot/ankle pain. Set aside 15 minutes everyday before or after work to do a few exercises. Your body will thank you. 

4. Sleep, drink water, eat enough, and eat well. You’re doing manual labor and need to fuel your body for that job. Not addressing these needs adequately can quickly lead to stupid workplace injuries and generally feeling like garbage. 

Now go forth and kill it, you don’t have to give up just yet.
[k5pctz7] (score 14, diepte 0) Tbh , and not trying to sound like an ass, you will benefit from a little weight loss. You also have to let your body get accustomed to the work load and being on your feet. Get some good insoles or even some shoes with the insoles in it. Go to a podiatrist to see if they have special insoles. If you can go for a walk before or after work or both. When I started out I was overweight and had the same problem. I’m not the fittest but I have lost weight and don’t feel anymore pain. Keep up the work but don’t over do it either. Your body is your temple take care of it to perform at your best
[k5owlj9] (score 8, diepte 0) You need good insoles. And switch them out every couple.of months.
[k5pf21l] (score 8, diepte 1) Do not, however, pay hundreds of dollars for “custom foot orthotics”. They do not work any better than good off-the-shelf ones. The problem is there’s a lot of them out there and quite a few are garbage (Dr. Scholl’s, I’m looking at you).

Try going to a Fleet Feet shoe store. They’re very helpful with foot problems and can provide insoles if it would help. Bring your work and your home shoes with you.
[k5p0lo8] (score 8, diepte 0) 9 hour days 6 days a week is a lot. We are chefs, but it doesn’t have to be that way. Until you find a more sustainable schedule, now is the time to focus on your body to increase your stamina. 

I am 41 with 20 years in the industry, dealing with plantar fasciitis and a heel spur in my feet. I am finally realizing that eating nutritious foods, stretching and exercising, and losing weight is the best defense/remedy from aches and pains. 

If I can’t find time for a workout, I take a quick 30 seconds here and there at work to do a few squats or calf raises. Your muscles will develop quickly and it really makes a difference in how you feel at the end of the day.
[k5pdzb2] (score 7, diepte 1) Get 2 sets and switch them every other day ☝🏽
[k5p5pp5] (score 6, diepte 0) Better shoes and losing weight are the only things that helped me.
[k5qingw] (score 6, diepte 1) I was hoping I wasn't the only thinking this but yes loosing weight will definitely help. Personally I'm not a skinny person ( average built, strong from all the physicalactivity), I work in the food industry 🙃 but I do notice the increased aches and pains on my feet as well as my back when I start to gain weight, even if I wear my danskos 
That said kitchen work is very demanding and physically straining. There were days when I was soo tired and hungry but all I could do was collapse in bed.
You do eventually get used to it. 
Keep at it. It's not easy but you will find your self in the tightest family with your workers ❤️ 
Kitchens are awesome
[k5pw9cq] (score 5, diepte 1 OP) Thanks so much for the tips! I've already scheduled an appointment with a pt next saturday. I'm gonna ask them a lot in helping deal with this. I'm honestly so close to breaking down while working so hopefully I could power through it lol.
[k5rol5z] (score 5, diepte 2) As a side note on Plantar Fasciitis, I have dealt with it most of my life. Did everything, changed shoes, frozen tennis ball, boot, whole nine yards. what changed the game completely was seeing a podiatrist who recommended stretching my calf muscles regularly. Something as simple as folding in half to touch my toes in the morning (and other stretches) has changed my life. I haven't had a flare-up in years.
[k5p1k20] (score 5, diepte 0) Starting kitchen work and being on your feet all day takes awhile to get adjusted to. When I started culinary school I was in agony the first few weeks or months or whatever.
Flat footed, overweight, scoliosis. Everything hurt. Stretching and anti inflammatory meds work to a degree. Getting custom orthotics was expensive but also helped. But mostly it just took time for the body to get used to its new work load.
I mean feel free to see a podiatrist as I don't want to discount your pain. If anything they can give more specific recommendations, stretches and exercises, best practices, etc.
Good luck! Professional cooking is really hard on the body. A good mix of skilled and manual labor.
[k5p8hmj] (score 4, diepte 0) Is this your first job on your feet so many hours? That is something they don’t warn you about in school but every adult with a job that requires them standing finds out. It hurts like hell at first but you absolutely do adjust. For the first few months get some extra protein and protein shakes, it’ll help your legs recover until they get used to it. Other than that you just have to actually get through it and let your legs/feet get used to it. They do get used to it, for most people that’s a few weeks or a month. You and your feet will adjust, everyone does!
[k5q5pat] (score 3, diepte 2) I have great results with podiatrist prescribed custom orthotics. They’ve lessened my foot pain by easily 90%. I don’t think all people need to wear them or they would work for everybody. I do believe they can be helpful for some.
[k5p27ax] (score 3, diepte 0) Get a rubber mat for under your feet if you are standing in one spot a lot.
[k5p877v] (score 3, diepte 0) Get moisture wicking compression socks either merino wool. Yoga. I’m a pastry chef and yoga really helped keep my joints stretched. Last is stay hydrated and try to eat a balanced duet(hard I know with delicious pastries.)
[k5pwztt] (score 3, diepte 1 OP) Honestly, with the amount of work I've been doing and not so much eating I feel like I'm gonna lose the weight as I go. I do walk for some time after commuting. I'll ask the pt for insole reccos.
[k5pdykc] (score 3, diepte 0) Good shoes, insoles and daily calve stretches helped me a lot.
[k5pm4wo] (score 3, diepte 0) Sounds like Plantar fasciitis, are you overweight if that's. too personal don't respond. I had it was 22 stone m 50, went down to 17 stone on keto n gym and it disappeared. Id had it for years.
[k5q070n] (score 3, diepte 1 OP) I'm a bit flat footed and I assume that's actually the culprit. I'm at about 100-105kgs right now but I feel like I'm gonna be losing weight with all the activity I've been doing.
[k5qp95u] (score 3, diepte 0) im 187cm and weigh like 130kgs which is around 40kg overweight. i had a lot of issues with pain in my feet my first few months, specifically my soles. for me it just went away over time, i'm still quite heavy but have no pain now. there's a light at the end of the tunnel for sure and hopefully it doesnt take months like it did for me if you do pt or work as much as you do
[k5sdz9s] (score 3, diepte 0) Seems like lots of good advice in here, but the only thing I didn't see mentioned is: advocate for anti-fatigue mats.  These things can work wonders.

something like this probably https://www.uline.ca/Product/Detail/H-1705/Drainage-Mats/Slip-Resistant-Mat-Terra-Cotta-1-2-thick-3-x-5?pricode=YE908&gadtype=pla&id=H-1705&gclid=CjwKCAjwysipBhBXEiwApJOcu2Lr3V4QhgzglcleMLVYaTLviPI--g2qp5ZHdVml03TdzilZHA9iRRoCYyUQAvD\_BwE
[k5sf566] (score 3, diepte 0) Lots of great ideas already commented but I would love to add: Buy a foot bath and Epsom salt. Soaking your feet can do wonders. Massaging them when relaxed can help, as can using a Gua Sha stone on your feet and lower legs.
[k5sungf] (score 3, diepte 0) I'm gonna throw in here, try really hard to keep your core engaged and your shoulders back as much as possible. Sometimes as people we get sloppy on our core (I'm looking in the mirror) and our legs end up being the stability for the whole body, especially shins, ankles, and feet! If they get tight, you're not doing yourself any favors. Even a couple minutes every day of focused posture movement can help.
[k5ro9rv] (score 2, diepte 2) Insoles are very very easy to purchase but not everyone will work for the application you need. Some are thin, some thick, some have additional metatarsal support, etc. It is very easy to find what your arch looks like and what worked for me was try two brands in two different shoes. Which ever shoe felt more comfortable after 4/6 weeks was the one I went with. Then I kind of recycled that process for different styles of shoes.
[k5oxljy] (score 2, diepte 0) I notice my feet dont hurt as much when I switch to crocs.  (the anti-slip with no holes in the front)
[k5py3g4] (score 2, diepte 1 OP) I think that's pretty much the standard work hours here in the ph maybe more? I'll try to work in some exercises and stretches. I try to get a full 7-8 hr sleep but unfortunately I've been having some fitful sleep and I might do that then.
[k5ugno7] (score 2, diepte 2) It may seem like the standard, but always keep a look out for better options.
[k5pz2ri] (score 2, diepte 1 OP) I've been drinking pocari sweat to help with not feeling like fainting while working lol. Might look up on protein shakes. Hopefully I could power through this.
[k5s1khj] (score 2, diepte 2) That’s good but you need to make sure you’re fueling yourself. One thing I feel is chefs do in the beginning of our career and some in the later stages is snack on stuff instead of actually having a meal. We’re known for having energy drinks and caffeine and sugar. Yes that’ll give you the burst of energy but in the long run not good for us. When you have lunch make sure you’re eating a good diet. Take the time out to eat and not snack on fried stuff or sugary stuff. Trust me there are kitchen jobs everywhere but you only got one body, treat it right and take care of it.
[k5tcffn] (score 2, diepte 3 OP) Will take note of this and try to choose wisely what I'll have for meals. They do provide balanced meals for lunches although they're scrimping on portions so I still bring some protein to supplement that haha
[k5q1m8e] (score 2, diepte 2) The flat feet don’t get any better with wear and age, I’ll tell ya.

Arch support in your footwear is vital. 

I ignored this fact for many years and can no longer spend time barefoot for longer than a few minutes. Hurts like heck. Don’t be me.

I wear birk style sandals indoors now and they are a lifesaver. Arch supports in boots etc
[k5wtsv5] (score 2, diepte 1 OP) Gonna order them online since the pharmacies and stores here don't carry them lol
[k5pex8t] (score 1, diepte 2) Yeah, that's a good idea. Let them breathe and they won't get worn out as fast.
[k5pwgqm] (score 1, diepte 1 OP) I'll try to ask during my pt appointment what insoles would be best for me.
[k5sed01] (score 1, diepte 1) > it doesn’t have to be that way.

I say this all the time.  Almost to the point it's annoying.  

Boomer hospitality management wonder why 'no one wants to work anymore' and then expect staff to work in awful conditions.
[k5pzcqr] (score 1, diepte 1 OP) I'll try powering through this. Gonna ask for reccos with my pt during my appointment.
[k60ye4i] (score 1, diepte 2) There’s something better waiting on the other side. Even if this industry isn’t for you, you don’t wanna go out cuz you couldn’t stay on your feet, you can do it trust me
[k5p2mpq] (score 1, diepte 0) Do you have a good feet store anywhere?
[k5pzpii] (score 1, diepte 1 OP) Not really. I'm from the province and those kinds of stores aren't available. Might have to look up online if I wanted something from them.
[k5q8kkm] (score 1, diepte 2) They need your feet, you can send them but that may suck lol. They build you shoes for your particular feet and are an absolute god send.
[k60y7cx] (score 1, diepte 4) Anything heavy on carbs is in my experience followed by a couple of hours of sluggishness, for what it’s worth. Everybody’s different though I guess
[k60xz3b] (score 1, diepte 2) This is true, I started in the industry at 250 lbs at 5’8” and wound up dropping to 170 without really trying. Ofcourse I was broke too so binge eating wasn’t a regular occurrence, stopped drinking soda as well. For what it’s worth I remember having to “go to the bathroom” just to get off my feet for 10 minutes, for whatever it’s worth it gets easier
[k5ut9qr] (score 1, diepte 0) I've recently lost some weight through diet and exercise.  The difference in just 10 or 20 pounds is noticeable in my feet and legs.  I can stand longer without pain than I used to.  If you have the resources available to go this route I highly recommend it.
[k60xm24] (score 1, diepte 0) This one’s easy, stop eating so god damn much

