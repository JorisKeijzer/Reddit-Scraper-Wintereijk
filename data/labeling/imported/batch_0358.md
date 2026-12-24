# Label-batch batch_0358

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
Schrijf het resultaat naar `batch_0358.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1ixf9pu, 1li5m05, 158ew2x).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ixf9pu ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-02-24  SCORE: 4  REACTIES: 34
TITEL: Changed shoes, ran for 3 days (30km total), then had extreme pain on this area of the foot. Just left foot.
POST (source_id=post):
What do you guys think?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[meormuz] (score 3, diepte 0) thats not PF. Its either your posterior tibial tendon itself and/or the tibial nerve being irritated. Look up posterior tibial tendonitis and tarsal tunnel syndrome.
You are probably overpronating and putting stress on that area. Please dont ignore it. This can lead to longterm pain. I managed to do that to myself 😅
Take a break and if this persists please see doctor or PT.
[mfotcq1] (score 2, diepte 6 OP) I realized that the pain was not because of PF or anything; rather, it was because during the night, I keep on putting my right foot over my left foot (imagine sideview sleeping). So the weight of my right foot is over my left foot for longer duration. 

Hence the pain. 
But When I consciously tried to stop putting my right foot over my left, thats when the pain stopped in the morning.
[meoksm3] (score 2, diepte 0) I had pain there and it felt like it was "circling" around the back of the ankle bone and it was posterior tibial tendonitis. The pain was worse when waking up and it got better (although was still present) throughout the day after I moved a bit.  
Physio's advice was to slowly improve arch strength and single-leg balance as well as calf, knee, hip strength through single-leg exercises.   
Worth seeing a physio about it because it was tricky to find the balance between resting too much leading to weakening and slowing recovery vs. overworking leading to more pain which led to me needing more rest.
[melv5ac] (score 1, diepte 0) What type of shoes did you run in, what type of shoes did you run in before? What type of mileage km's do you typically run?
[melvt7z] (score 1, diepte 1 OP) First shoes I ran before w NO Problem at all similar to this is, ALTRA PARADIGM.

New shoes I just bought is from TAOBAO called [Avocco Vento](https://imgur.com/a/hcMj1DS) its from China but seems like a reputable shoe brand.

Im currently training for half marathon and in the past few weeks have been gradually running more 10+km. 
But then again, I havent had this problem before, even when I ran an Ultra 35KM without proper training.
[memdicf] (score 1, diepte 2) That link isn't working.
[memdojg] (score 1, diepte 3 OP) How bout this? https://cdn.4stand.com/large/d0/de/d0dede3383f87a21dfe4d017ad2bd9d5731ffd6d.jpg
[memdvzv] (score 1, diepte 4) I see it now, looks like a normal shoe, do you know the specs?
[memdrzo] (score 1, diepte 3 OP) Or this: [LINK TO SHOES](https://www.google.com/imgres?imgurl=https%3A%2F%2Fcdn.4stand.com%2Flarge%2Fd0%2Fde%2Fd0dede3383f87a21dfe4d017ad2bd9d5731ffd6d.jpg&tbnid=z4TEQN8wXNmJLM&vet=1&imgrefurl=https%3A%2F%2Fpoizon.guru%2Fp-avocco-ao-ge-icon-running-shoes-unisex-low-top-orange-V187144998&docid=4Cj2rETmmA7LbM&w=561&h=561&itg=1&hl=en-ph&source=sh%2Fx%2Fim%2Fm1%2F3&kgs=cd97d5a651239b0e)
[memdyzh] (score 1, diepte 1 OP) My theory is that the new shoes isnt arch support friendly. I feel like given my flat feet, i pronate more on this new shoe.
[menh8yd] (score 1, diepte 2) It's hard to tell, both shoes appear to have foam padding, but types of foam vary with how firm or soft they are.
[menymd7] (score 1, diepte 2) I have flat feet aswell, I know the pain you're talking about. I've found with barefoot shoes, the ability to move my big to over allows me to create more of an arch. Before barefoot I user to wear an insole that lifted my heel up.

It may be that these shoes are restricting your toe or the heel isn't high enough.
[meos2aa] (score 1, diepte 3 OP) Yeah, that’s possible! I guess Altra Paradigm 5 really is Arch Support Friendly/ Flat Feet friendly. 

I am eyeing on buying Altra Escalante but Im afraid that it might have less cushioning and therefore less support.

Although this Avocco Shoes from Taobao does have a relatively wide toe box.
[melw0vr] (score 1, diepte 0 OP) EDIT: extreme pain only when waking up on that area. But after few minutes, its gone
[mem66rn] (score 1, diepte 1) I have the same. Crazy how it stops hurting after a few mins. 

I got an MRI and it’s bone stress. Consultant said I was lucky to stop running when I did before it became a stress fracture.
[mem7ofq] (score 1, diepte 2 OP) How long do you think should I stop and recover? I dont have capacity to do an MRI, so i think best thing for me to do is to follow Plantar Fasciitis exercises. 

How long did you stop running?
[mem86go] (score 1, diepte 3) I’m on week 8 now. Had to defer London Marathon. Pretty gutted. It could be a few more weeks before I run again
[memd76c] (score 1, diepte 4 OP) Oh my… ill stop maybe a week. Then see if its still there…
[mforbxj] (score 1, diepte 5) How you getting on?
[mem054m] (score 1, diepte 0) Sounds like classic Plantar Fasciitis. Look it up. You don’t mess around with PF, make sure you follow advice given. It sucks in the short term but worth it in the long
[mem0ls7] (score 1, diepte 0) Plantar fasciitis
[memd48d] (score 1, diepte 1 OP) People are saying plantar fasciitis. Although yeah, can be PF.

Ill stop running for a week now and see if it improves.
[memdbyi] (score 1, diepte 2) I’m only saying this because I now have ankle instability from running on what I thought was PF too
[memewmv] (score 1, diepte 3 OP) Your instability surfaced because of running? So do u still run?
[memfljj] (score 1, diepte 4) It was happening over time , and I didn’t realize it. I kept running with pain in my foot thinking it was PF for prob over 2 months , it wasent a horrible pain just normal pain. So I stopped running got and MRI I sprained my deltoid ligament and ATFl. Did a lot of pt and just started running again prob 3 months ago .. started having pain again 2 weeks ago.. got another mri and I have 4 sprains in my foot now with a shit ton of inflammation and ankle instability. It sucks
[men661x] (score 1, diepte 5 OP) Maybe you need to strengthen your foot more? Like more exercises for foot strength.
[men8num] (score 1, diepte 6) Yess that’s what I was in PT for , and I’m starting this week again at a different place 👌
[memfow5] (score 1, diepte 4) So no I stopped running until I start pt this week because I’m having quite a lot of pain in my foot and ankle right now lol
[meo0yvm] (score 1, diepte 0) Yo, try moving your laces up to the next eyelet. That worked for me for a pair of shoes that caused a similar pain. Don’t wear them for a few weeks or so till the pain completely goes away then give them another shot.
[meo12kc] (score 1, diepte 1 OP) Im currently using the heel lock lacing method :) is that what u r referring to?
[meo1iu4] (score 1, diepte 2) I don’t think so. Like on most shoes it has the extra eyelet just above the last one that the laces are threaded through. Swap out the last thread with the higher up eyelet. Move the last threaded lace up one eyelet, closer to the ankle. Does that make sense?
[meo1tv5] (score 1, diepte 3 OP) Sorry! It doesnt make sense. Im currently occupying the last eyelet already. Thats where i apply the heel lock lacing.
[meo245q] (score 1, diepte 4) Play around with different lacing techniques then. It might help like it did for me
[meoscrf] (score 1, diepte 1 OP) I do think it can be Tarsal Tunnel Syndrome since the area where it is painful when i wake up is really on that spot. 

Ill rest for a few days and then ill try to run short distances. Do you think its okay for me to add in arch support insoles so that I have more support?
[meqxsmh] (score 1, diepte 2) i just read your other comments. As you seemed to be fine with your altras, i would recommend just going back to them 🙂if your new shoes is giving you pain in the tarsal tunnel area, please return them. 
Also as others mentioned, after having your feet calmed down, i would try strenghtening exercises for foot stabilty. This one was often recommended here on reddit for tibial tendonitis: https://youtu.be/AzPx04t1zAU?si=nCm3Wjlq0S6QIYH8
[mexwta7] (score 1, diepte 1) They were wearing shoes, and thick shoes at that. I don't think any recommendations here are appropriate.
[meqxjxe] (score 1, diepte 0) i just read your other comments. As you seemed to be fine with your altras, i would recommend just going back to them 🙂if your new shoes is giving you pain in the tarsal tunnel area, please return them. 
Also as others mentioned, after having your feet calmed down, i would try strenghtening exercises for foot stabilty. 
This one was often recommended here on reddit for tibial tendonitis:
https://youtu.be/AzPx04t1zAU?si=nCm3Wjlq0S6QIYH8
[mema29t] (score 0, diepte 0) Your probably sprained your ankle . That’s where I had pain and didn’t know it was a sprained ankle until 2 months later
[mevtl5k] (score 0, diepte 0) I’m not sure why this is such a big mystery for some people. Something (ankle, knee or hip) is misaligned and is forcing uneven pressure/contact on the ground- in the wrong areas. Don’t heel stomp!! Develop the arches naturally, and stretch a lot.
[mexwd7o] (score 0, diepte 0) This isn't the right sub for this given you are wearing shoes, and not even barefoot shoes at that.

=== THREAD 1li5m05 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-06-23  SCORE: 7  REACTIES: 34
TITEL: Barefoot vs. Insoles — What Actually Helped You Long-Term?
POST (source_id=post):
I’ve been torn between going barefoot in hopes of strengthening my feet, versus wearing supportive insoles daily to manage discomfort. For those of you who’ve experimented with both — what truly made the biggest difference for your foot pain, posture, or overall comfort in the long run?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mz9mykf] (score 6, diepte 0) Barefoot/minimal shoes all the way. Do understand that the transition period is super long.

Traditional cushion shoes never felt comfortable to me and didn't fit my foot arch properly, causing pain and blisters on runs over 10km.

Took me about a year of walking in barefoot shoes until I started running in them. Even then there was still soreness and sometimes pain (but thankfully no blisters like with conve tipnal shoes) because I was beginning to use foot muscles that I didnt use as much before. 

After another year of on and off running in barefoot shoes I started to reap the rewards.

Now I only wear barefoot shoes in all seasons and for all activities. Can run 10km plus easily with no pain or injuries. My feet are stronger and healthier.

A side effect is that whenever I try to wear conventional shoes it feels extremely uncomfortable and they make my feet sore.
[mz9qm9q] (score 4, diepte 0) Running minimalist shoes (primas lites) helped me regain natural form and run more pain free.

My parents (late 60s) have regained a significant amount of mobility by switching to minimalist shoes.  My dad exclusively wears minimalist shoes now.

In my non-medical opinion, insoles are like a prescription for pain without fixing the root problem.  Minimalist training helps unlock the incredible strength and potential of your feet while guiding towards a more natural walking and running form.
[mz9o267] (score 3, diepte 0) What discomfort are you managing? I think you should transition using both. You shouldn't be in discomfort from running or walking barefoot. 

I run a lot barefoot and minimalist. When I started running I ended up with plantar fasciitis for 1.5 years. Could have been avoided with a longer transition and better choices. Now I cannot run with any support or cushion. I've tried altras and I just trip and sprain my ankle constantly. Not to mention, I get aches and sore from wearing altras or any other insole and support.
[mz9kk6g] (score 2, diepte 0) It helped me with daily foot pain, but it never improved my running, it felt good for a while bit, it actually made things worse and I got injured a couple of times.

So now I use Xeros or Sandals as my daily wear shoes and a chonky wide supportive shoe for running with good insoles. Best of both worlds.
[mz9mmn2] (score 2, diepte 1) Same. I wear thicker Altras to run, but minimalist shoes for everything else. I just never seemed to adapt well to minimalist shoes while running.
[mzcqrg0] (score 2, diepte 1) Im in the process of switching to barefoot the last few weeks after attempting to cushion-correct my stride for about a year. Ive just been wearing whatever hiking sandals I can find until the Vibrams i ordered come in. It was an adjustment at first but being able to use my full metacarpal has been amazing. Having all ten toes down, no pain from sliding forward in a shoe and having my toes squished. 

I spent $150 for well cushioned Hokas last year that genuinely just made the problem worse. Tried using stability insoles in all the other shoes I have. No relief until I gave my toes some room and switched to barefoot/as close to barefoot as possible.
[mzbta82] (score 2, diepte 3) Got it! Thanks! Smart using aqua shoes!
[mz9vnwo] (score 2, diepte 2) I run in five fingers, xeros or vivos. I really love the xeros for price and durability but they are too narrow for me to wear consistently. Vivos are fine but the price is a turn off. It's definitely too high for what you get. Five fingers are like old faithful but sometimes it's nice to not be stared at lol
[mzbft4l] (score 2, diepte 4) Yeah they're not my first choice. Especially at the price point they are.
[mzbqcvw] (score 2, diepte 4) Are you heel stepping when you run or do they just wear oddly? Mine always wear out at the ball of my foot.
[mz9r82l] (score 2, diepte 1) One thing I forgot to mention…. Minimalist approaches will require an adjustment period that will take time and training.  Listen to your body and don’t push too hard too fast.  Most people don’t realize that going minimalist is pushing your feet to do things they’ve never done.  The rebuilding and strengthening phase takes time but is so worth it in the end.
[mz9z5a6] (score 2, diepte 0) I used to have a lot of foot pain... like constant. When I was younger, my feet hurt all the time even though I was pretty sedentary back then. The pain occasionally got so bad that it would wake me up at night. Now my feet rarely bother me even though I walk and run regularly now. Barefoot helped a lot, but the thing that made the most difference was foot exercises. 

First I stopped wearing shoes in the house for cleanliness reasons. Over the years, I noticed that the more I cooked and cleaned barefoot on tile and hardwood, the less my feet hurt. They still hurt a lot though. 

Next, I took up yoga. Yoga involves stretching your feet and standing on your toes occasionally. This helped the pain go away even more.

Then I read about doing foot exercises to help with foot pain. I started walking around on my tip toes (like Barbie in the movie), doing calf raises, and sitting on my heels. This made a huge difference in pain.

I also noticed that I had less pain in cheap worn-out sneakers and thin sandals than any fancy sneaker.  I had no idea there was a barefoot shoe movement... I found it because I was looking for shoes that felt like my worn-out sneakers/bare feet.

Now I work my feet out like any other muscle. I do all my foot exercises with a weighted vest now and single calf raises with 75lbs (without shoes obviously). I run and hike in Xeros, and my feet rarely ever hurt.

For some reason though, if I get lazy and skip working out and don't get enough walking a few days in a row, the foot pain comes back. It sounds crazy, but my feet hurt more if I walk only 2k steps and sit on the couch all day than if I walk/run 20-40k steps. 

Anyway, this is what worked for me. Hopefully, you can find something that works for you.
[mz9m06l] (score 1, diepte 0) Disclaimer: I don’t run barefoot or in barefoot shoes, but have a few pairs that I love for daily use and walking up to 5-6 miles. 

I am dealing with posterior tibialis tendonitis right now. My podiatrist recommended insoles to support the tendon during recovery. I am seeing a PT who’s big into barefoot, it’s the only thing she wears, even while running. 

She recommended to keep the insoles while the tendon is healing, avoid using my barefoot shoes for now; and start going back to barefoot when my pain subsides. That and tendon strengthening exercises.
[mz9n948] (score 1, diepte 0) I walk and run barefoot. This has made a massive difference to my running. 

Before I had huge knee problems that prevented me from racing for 20+ years. This was out of the blue, after 5 years of training and racing. 

I tried PT, strengthening, various types of insoles. Nothing fixed it. 

Until barefoot shoes. 

I now run regularly at 100km per week and I’ve finished my first marathon.
[mz9q198] (score 1, diepte 1) First you said you run barefoot. Then you mention barefoot shoes. Which is it? Which minimalist shoes or sandals have you found that work for your activities?
[mz9tacj] (score 1, diepte 2) Apologies. Barefoot shoes. 

I run in Wildling Tanuki. For rainy days, I use some cheap  aqua shoes I got online.
[mz9v9xp] (score 1, diepte 1) Out of curiosity, what shoes do you wear for running?
[mz9x4b0] (score 1, diepte 3) I tried vivo but the sole breaks down near the heels too way too quickly for me.
[mzdupk8] (score 1, diepte 5) I’m a heel striker, I guess. But no other shoe breaks down to that level and so quickly for me.
[mzctox0] (score 1, diepte 3) What xero shoe model do you usually wear? In 2021, I bought a pair of "Prio" and was extremely disappointed by their abysmal quality; they fell apart after only a mont
[mze39xr] (score 1, diepte 4) The mesa trail. I like em but they are not that wide. The current pair is pretty worn down at this point. The lack of lugs is scaring me when it's wet. But I've put hundreds and hundreds of trail kms on them. And ive been wearing them off and on since 2022. To me, they are definitely worth the price.
[mza8mny] (score 1, diepte 1) How did you recover from plantar fasciitis? Did you stop running altogether and waited it out? How long did it take?
[mzbfl7k] (score 1, diepte 2) No. I tried that because a physiotherapist told me to. It did not work. The only thing that worked was to start over with my running. I started doing small 1km runs. And as long as I wasn't limping after the run, I would keep doing that and keep increasing the distance. If I was limping, then I would run less next time. I did that for 6 months until it pretty well went away. I don't think I would have had it for 2 years if I hadn't tried resting for so long.
[mz9x1km] (score 1, diepte 0) I did high support with insoles before making the switch. I switched because my feet, legs, and lower back hurt. Since changing, nearly all that disappeared within weeks and never came back.
[mzabath] (score 1, diepte 0) Went from normal shoes to Vivo with their super thin insole. It sucked for a month or so but I thank myself for sticking with it.  20yr of back pain gone for a few years now. I will NEVER wear ‘normal’ shoes again.
[mzagmd1] (score 1, diepte 0) I didn’t have foot pain, I had knee pain while running and barefoot got rid of it (no more of the heel strike that was wrecking my right knee). As an aside the muscles and veins in my feet did develop more visually - kinda the same response as when you work out any other body part.

Prior to that I was wrapping up my knee and trying more supportive shoes.
[mzansh2] (score 1, diepte 0) You can litterally do both and get both benefits.
[mzapmz1] (score 1, diepte 0) Barefoot always. 
Insoles is masking a problem - barefeet is solving the problem. 
But - be careful - you have to take your time and allow the feet to grow stronger. This takes a long time. Which is also why most people don’t transition - as they don’t want to be bad at something they used to be good at.
[mzbdny9] (score 1, diepte 0) i wore custom orthotics for 18 years. couldn't walk even a block without them, and still had a lot of foot pain after long walks. couldn't even imagine running. same thing for everyone in my family.

6 months into minimalist shoes and barefoot, i have little to no foot pain and just started jogging. but yes, as other people said, worth being very slow with the transition. running, i do maybe a mile, even though aerobically could do much more. it will probably be at least another 6 months till my feet/ankles are strong enough to run to my aerobic/endurance capacity.

i do have bridge soles insoles for when i overdo it and need some more heel or metatarsal cushioning to recover. i use them very sparingly.
[mzbq0rs] (score 1, diepte 0) If you’ve been wearing orthotics for a long time you shouldn’t just stop doing it in one day. It will cause more problems. You have to do it very slowly and include a training program into your daily routine. Do exercises for feet, stretch your calves, focus on dorsiflexion. Do both dynamic and passive stretching, look into controlled articular rotations, it helps to gain better range of motion and avoid joints injury.
[mzc6hiw] (score 1, diepte 0) I used to spend a lot of money on various insoles for all my boots and shoes and had really bad plantar fasciitis. My toes were weak and curved inwards.
Then I started switching to barefoot shoes which hurt at first with my foot stretching when I stepped on anything as it wasn't used to it. My plantar fasciitis went away after a relatively short time. 
Sometimes when running on concrete a padded shoe feels nice, but I never want to go back
[mzdbv5s] (score 1, diepte 0) What actually helped was to get my big toe back into alignment with the 1st MTP, which tightens the medial arch muscle. And this also makes it easier for my ankle to rotate outwards which also rotate my knee outwards. The key it the toe splay, which couldn't be achieved in conventional shoes.

I had tried orthotics, discomfort in my arch. My flat feet doesn't like being poked. How I wish I was enlightened decades earlier
[mzdftir] (score 1, diepte 0) Wore barefoot shoes/minimal for 20 years, but now have Morton’s neuroma, so it’s all about the custom orthotics for me these days. Same shoes, but with fancy insoles, pain is gone.
[mzdi630] (score 1, diepte 0) A combination. I wear barefoot 90% of the time but when my feet are sore and tired from big adventures, i use a zero-drop natural splay wide insole from SOLE to give my feet a "spa day" of R&R.
[n5iulc0] (score 1, diepte 0) I tried both routes going barefoot and using insoles when I had recurring foot discomfort. Barefoot helped with posture and mobility over time, but I personally needed extra arch support initially just to stay consistent with walking and training. What worked best for me was starting with insoles that molded to my feet (like FP Insoles), and gradually phasing them out as my feet got stronger. Everyone's path is a little different, but that combo gave me long-term relief.

=== THREAD 158ew2x ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-07-24  SCORE: 0  REACTIES: 34
TITEL: I really don't get why would you go barefoot
POST (source_id=post):
I really don't get why would you go barefoot.


I'm trying my best to understand the arguments for going barefoot or using barefoot shoes.


Concrete is hard. I understand that your feet muscles might get stronger standing in hard ground but at the same time wouldnt your knees suffer from such a costant impact?


Another point made is that in the past we used to walk barefoot. But wtf? I don't believe that to be a valid reason why walking barefoot is better.


Is feet/knee injury risk reduced? Any independent study that support this?


When I was young I had low arch feet. The doctor said that it was for walking around without shoes (I was young and I'm not an expert so that might be wrong).  Shoes/Soe insoles helped me and nowadays I dont suffer that pain anymore. I'm still wearing shoes. Sometimes even inside my house.


Might be good to mention that I don't hike. I live in the city. I go to the gym and, eventually, I run on track (there are not so many green areas around here).


I see lot of marketing for barefoot shoes and yet too poor arguments supportimg them. Please, change my mind.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jt9u60x] (score 18, diepte 0) For an interesting primer into the arguments behind it, check out the book Born to Run by Christopher McDougall.  It's not a textbook or anything - it's a really interesting book about ultra running, a hidden tribe in Mexico known for endurance running, and running shoes. 

The basic theory behind the movement is that our physiology has evolved over around 2 million years around one of our species greatest strengths - endurance running.  Every muscle, tendon, bone, etc. in our feet is there for a reason.  When we cram our feet into shoes that prevent our toes from splaying, support our arches, encourage heel striking, etc. we're preventing our feet and legs from functioning how they're designed to function.  It leads to under developed foot and leg muscles and bad form that is almost always harder on our joints than natural running.  The argument is that the prevalence of running related injury has increased drastically with the invention of the modern running shoe and that running shoes are being marketed to fix or prevent a problem that they cause in the first place.  For example, running barefoot forces you into forefoot striking which (assuming you have a properly developed Achilles) gives natural impact absorption and is far easier on your knees and hips than heel striking which sends the force of impact directly up your legs. 

From an anecdotal standpoint, I can certainly say that walking in a pair of minimal zero drop shoes that allow natural toe splaying (Altra Escalantes) is far more comfortable on days with 30-40k steps than a pair of max cushioned walking shoes.  I haven't transitioned my running over to barefoot yet, but I'm hoping that the benefits will mirror what I'm seeing in my everyday walking activity.
[jta30st] (score 7, diepte 0) This is purely my opinion:

My outlook is this, humans have been around for millions of years and modern day footwear is just that, modern. It’s pretty obvious that modern day shoes completely change the shape of your foot. And nowadays, humans have a weak existence. We were once hunter/gatherers  and now people cry and need pills just to do basic daily shit. So, in short, foot coffins make you weak, just like everything else in society. I don’t want to be weak.
[jta4wuf] (score 6, diepte 1) I just finished this book and it was absolutely an amazing read. I'm now into the training guide. Not gonna lie I nearly shed tears when I finished the book. I didn't want the story to end. But the book is life changing and I am beginning my own. Barefoot journey now.
[jta5ht6] (score 6, diepte 2) I did the audiobook while running in the mornings and I found myself taking longer routes than normal just because it was so interesting.
[jtai6t2] (score 6, diepte 0) Speaking only for myself, I'm more comfortable and I enjoy the flexibility. I like being able to feel the texture of the ground under me (through very thin-soled shoes, not unshod in most places) and do things like curl my toes downward to grip rocks and logs and curbs and things. My balance is better and I feel more rooted. My feet don't get sore even on long walks when my conventionally-shod companions are getting footsore.

On studies: the actual science on the topic is thin on the ground. Science takes time and funding, and this is a relatively new concern that not many people care that much about. The research I've seen tends to find that, for running specifically, *switching* from one type of shoe to another that you're less accustomed to seems to be more associated with injuries, which is unsurprising. Populations who grew up unshod have better foot function and differently shaped feet (like you can just see the difference with your eyes, believe me or don't) but going unshod or minimalist as an adult can't easily undo all the changes from growing up in shoes. My feet still don't look like the feet of someone who grew up unshod. But I do think they've improved subtly, in strength, alignment, and function, and I value those improvements. At the end of the day, I don't personally need studies, because my own comfort and happiness is more important to me than what some authority figure says I "should" be doing. If science said that corsets improve spinal health (which it kind of did at one point) that doesn't mean I'd go wear a corset, they're restrictive and uncomfortable. That's how I feel about conventional shoes.

On arch height: so my understanding is that everyone is born with "flat feet" (newborns don't have arches yet) and the arch develops somewhere in the toddler years as the child learns to walk. It's been theorized (though I don't think we have full scientific knowledge on the topic yet) that the reason the arch of the foot is ticklish is to encourage toddlers to instinctively use their muscles to pull the arch off the ground, and that responding to that ticklish feeling is what makes the arch develop. A lot of things could interfere with that: if the toddler walks less, if they're just less ticklish, if they don't respond to the stimulus by pulling their arch up, if they're wearing shoes and thus protected from feeling tickled by contact with the ground. We don't know exactly what causes low arches/flat feet, and there could be several causes intersecting and overlapping, but it's also a problem basically unheard of in populations that grow up unshod, so shoes aren't off the hook as a possible culprit.

On marketing: I'm actually surprised if you're seeing a lot of minimalist or barefoot marketing without seeking it out. No one's really spending money promoting going unshod, since that's literally free, and even minimalist shoe companies have kind of a shoestring (heh) budget. I sometimes get ads for minimalist shoes, but that's probably because whatever ad tracking has identified me as someone who would actually buy them (correctly). If you're not in that minimalist niche, minimalist shoes are basically invisible. It really isn't a big money marketing agenda, most of the companies making them are indies just barely scraping by. Heck, Groundies recently had to declare bankruptcy. I know they seem "overpriced," but...research what it would take to make a shoe last in every size you want to offer, then get into the materials and labor themselves, and you start to understand why indie shoes cost as much as they do. When you can't just buy premade conventional lasts and soles and whatnot, everything has to be custom, costs go up.

People into this niche care a lot about things like foot posture and strengthening foot muscles and improving the arch. If you just take away support and pound away on your feet without care for those things as you did when you had supports there, you *will* get injured. If you just want to turn your brain off and put all kinds of force into your feet without thinking about the biomechanics of it, this probably isn't for you.

In the end, I don't really care what shoes you think are right for you. They're your feet, and it's your comfort, and your muscle tone and etc. I'm gonna keep on being free and comfy. I do think this type of shoe isn't for everyone. I see people for example who pronate hard and aren't interested in checking in with their bodies to try to stop doing that, they probably need a shoe to brute force their ankles into a better alignment at that point. But if you're willing to check in with yourself and correct your alignment, you may not need that restrictive support, and can enjoy the freedom of flexibility and improved sensory connection with the world around you.
[jtbytd1] (score 6, diepte 0) For me it’s delightful and fun and giddy.
[jtdb99o] (score 6, diepte 1) I love this answer the most and agree 100%. After a lifetime of running in regular shoes, bfr made me fall back in love with the sport cause of how FUN it feels
[jta5dmw] (score 5, diepte 0) Your legs and feet are springs. Putting a 35+mm block under your heels is limiting the amount of energy you can store and dissipate with those springs. Personally, my knees have never felt better, but it has to be done slowly. Think years rather than days/weeks.
[jtayy5o] (score 4, diepte 2) Can’t agree more. Defs a few tears shed by nature of the inspiring entertaining story and our amazing bodies!!
[jtbfik8] (score 4, diepte 1) I’ve been barefoot/minimalist for like 11 or 12 years strait now even on concrete all day at work. Every other day I trail run hills in the same style of shoes for around 7 miles and my knees and feet have never felt better. Always had knee pain when wearing regular shoes and well that’s what I get for ignoring the evolution of my feet back then. I have motor control issues and they are great for sending stronger brain signals back and forth to the feet/brain from the ground input and nerve signals that actually get utilized. I recommend them to all my homies with dyspraxia/developmental control disorder for that very reason.
[jtbhc0x] (score 4, diepte 0) You know how you feel when you go in the pool with all your clothes on?  After running barefoot a bit that’s what running with regular sneakers is like. Minimalist shoes is like a bathing suit. Barefoot is like going commando.  Just feels great. 

Oh yeah and it prevents a bunch of stupid injuries. And costs absurdly less for folks putting in high miles. 
And your neighbors look at you sideways, but I’m ok with that.
[jta6j0l] (score 2, diepte 2) I average 15-20k a day, but usually hit 40k on my long run days.  I brought the family to Disney World last week and that was a great shoe trial.  We were doing about 30k steps a day and I brought 2 pairs of shoes.  I wore the high cushioned, narrower toebox shoes once and regretted it the entire day.  I did the Altras every other day and had zero discomfort.
[jta7u96] (score 2, diepte 3 OP) Haha that's what I figured. Next one try Paris for some 40/50k steps a day shoe trial!
[jtblp40] (score 2, diepte 2) Glad to hear that.  I've got a pair of Shamma sandals on order and looking forward to transitioning some of my running over to them.
[jtbmoc3] (score 2, diepte 3) That’s the one thing I have yet to try is the whole minimalist sandal thing idk just not a sandal wearing dude I guess but with how ALL the barefoot shoes instantly disintegrate I’ve thought about trying them for my trail running as more cost effective platform that’s a huge bonus in this world imho not that i have any clue about the sandal durability but they certainly look like they would last longer than most the shoes I’ve tried. Now if we could just get a winter boot minimalist god I’ve been waiting years.
[jtaghbp] (score 2, diepte 0) I don't recall if it was here or elsewhere that I picked this up, but my understanding is that when you strike on the fore or middle foot, it dissipates all (or nearly all) of the shock from the strike through your muscles and tendons, rather than your knee and hip joints.  

And barefoot running practically forces you to strike with your fore or middle foot.  So even running on concrete feels fine.  

But as others have said, if you've been running in shoes for a long time, you've probably got some muscle atrophy going on so you'll want to take it slow to build that up.  

I'm to the point that I much prefer running completely barefoot.  Which means it's difficult in the winter!
[jtakkdg] (score 2, diepte 2) Good bot
[jtd8qj1] (score 2, diepte 0) Barefoot running stimulate or wake up the proprioceptor of the foot to trigger the brain to force the foot to land on a controlled soft whole foot landing on the ground. It allows the physiologic splaying of toes upon landing . All of this are prevented by wearing thick , cushioned , high offset with arch support footwear.  Being barefoot or wearing a minimal footwear maintain a neutral spine ( vertically alligned spine) that will lessen or prevent stress to the knee. Cushioned thick footwear transmit the stress to the knee. The main problem is wearing a cushioned shoe with high offset shortened the Achilles Tendon and weaken the arch and facilitate heel strike. Most people run in a fast walking action ( the airborne phase is absent) thru voluntary lifting of the knee and forward movement of the leg that will lead to overstriding ( the foot is in front of you that you can see it). Overstriding is the most common cause of injuries. The foot must land as near as possible under the hips.  To minimized or get rid of overstriding, you need to get off the ground. Getting off the ground can be accomplished not by pushing your backfoot but by two major principles 

1. Effective rebound and 
2. balance landing (whole foot)

Being barefoot or wearing minimal footwear will allow you to 
to effectively follow the two major principles 

Go to olderyetfaster.com and read this principles ( it's free)
[jtr0u7x] (score 2, diepte 1 OP) I'm glad to hear. That's impressive!
[jv0t8zw] (score 2, diepte 0) Everyone is different and I’m not here to say what they should or shouldn’t do. However, I will say that since going completely “barefoot” in 2020 my nagging knee and back pain have completely gone away. I also used to have horrible anterior pelvic tilt which is now gone. 

My athletic performance and foot strength have also increased tremendously. Having a strong, stable foot has allowed me to actually activate my glutes and core when exercising, something I wasn’t able to previously do. 

I will never go back to wearing “non-barefoot” shoes again.
[jta5onf] (score 1, diepte 1 OP) Glad to hear your experience. 30-40k a day? That's imppresive!
[jtfb74q] (score 1, diepte 1) It's like safer cars, marketed to fix a problem caused by cars themselves.
[jta20te] (score 1, diepte 0) Because I can't pull up anything to say it's definitively better, I'll just make the neutral argument that it's something different and there are a lot of people it just works for. I had horrible knee pain from my early teen years until I started wearing minimalist shoes after graduating college, the explanation given to me at the time was that cushioned shoes don't reduce the impact on your feet, they can't because that's just not how physics works, what they do do and do well is make the impact nearly impossible to feel, but the damage is still being done to your knees and feet. 

Personally it aligns with my beliefs that humans became the dominant species based largely on our ability to cover great distances on our bare feet, and it doesn't feel right to me to to let the muscles in my legs and feet atrophy so I can use technology that's hardly been around for one century. 

And for your point on knee pain with impacts on hard surfaces, your posture and stride changes completely as you adapt to a natural style of footwear. Impacts only jar your knees if you land heavy on your heel which modern shoes force you to do. Minimalist shoes don't run into that problem because the the barefoot human gait doesn't involve any heavy heel striking. 

My decision, being that it was due to chronic knee pain from cushioned running shoes, was ultimately based on getting away from them. The way most modern shoes squeeze your foot to be narrower, are thick enough not to move freely unless on the ground, and eliminate your ability to feel small changes in the ground makes me think of them more like casts than anything else. A cast is good when you need it and modern shoes I'll admit are probably faster for running, but I certainly wouldn't want to keep my arm in a cast all the time to protect it from impacts and overuse which is exactly what it's felt like when I tried to wear modern shoes in recent years.
[jtbiwzs] (score 1, diepte 1) Yes. But also millions of years ago survival and reproduction was more important than longevity and from current longevity research what seems logical and intuitive isn’t necessarily the case. For all the people having success with barefoot running there are people that are not having success. Seriously, the industry isn’t stupid and if barefoot running was that good then the industry would be forcing professionals to wear them so they could win more races and sell more shoes. No one denies that barefoot shoes or just being barefoot isn’t beneficial. I haven’t seen any argument against barefoot. Most running literature online I read promotes running barefoot on grass as part of a good training routine. Yes a lot of people have eliminated injury using barefoot but our anecdotal evidence is not evidence. I know people that have had serious injury after going barefoot following all recommendations for transitioning, and I know people that barefoot has been life changing.
[jtahjeh] (score 1, diepte 0) Back in the Garden of Eden we were constantly moving in our bare feet, using all the joints and muscles in the feet designed exactly for barefoot movement on dirt, grass, rocks, etc — that’s what our feet were genetically engineered for.  Today we live lives of compromise: we are not constantly on our feet moving and are instead sitting most of the time, and when we do move it is often on totally flat, extremely hard surfaces.  Concrete is literally a thousand times more firm than packed dirt and is definitely not something our feet were genetically engineered for.  So, unless you are living off the grid in the woods, pick your compromise for modern life.  You can put your feet in permanent casts (modern padded shoes), you can do something in the middle (barefoot shoes with a bit of padding), or go it in bare feet on flat concrete which they were not genetically engineered for.  Personally I do some of the last two, including lots of time in VFFs which are somewhere between minimal shoes and bare feet.
[jtajxre] (score 1, diepte 0) It's late at night rn but I'll try to remember to come back to this post tomorrow / the day after and give you my detailed answer :)

!RemindMe 16 hours
(8 reacties met lagere score weggelaten)

