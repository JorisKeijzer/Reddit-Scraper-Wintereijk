# Label-batch batch_0202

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
Schrijf het resultaat naar `batch_0202.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1szg1ak, 1x2pxdj, 9in83l).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1szg1ak ===
SUBREDDIT: r/walking
DATUM: 2026-04-30  SCORE: 26  REACTIES: 52
TITEL: Plantar fasciitis is gonna stop me walking for exercise for months :(
POST (source_id=post):
Ugh I can’t believe it is back. I had plantar fasciitis 9 years ago and it was a bad case in both feet. It took so much time to heal and it destroyed my confidence in using my body for any kind of weight bearing exercise. I’m not even sure how I got it last time, I think it was a combination of being too heavy and being a bit too flexible in my joints and walking quite a bit every day just because I didn’t have a car 

Fast forward to 2025, the plantar fasciitis was totally gone but I’d become very sedentary. I started an active job (childcare) and seemed to be mostly fine in terms of my feet. 

Unfortunately I had a horrible nervous breakdown about 4 months into the job and had to quit. And I got better partly through taking up walking for exercise, in the past id only ever walked as part of my public transport commuting. 

Walking changed my life and improved my mental and physical health so much. I love it and it has become such a passion of mine 

Unfortunately about 3 weeks ago I started getting the old pain back again and got a scan and I’ve got plantar fasciitis again 😭

I just feel so frustrated. I am going to miss walking so much. I am about to start a fairly active job again and I think it will likely stop me getting better until I can find a desk job but I really need the money so I have to take the job. I’m gonna miss this community too, I love this subreddit. Wish me luck finding a desk job and getting better

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oj1k5n5] (score 28, diepte 0) Do you stretch your calves?  I had PF - tried everything except stretching my calves because it didn't make sense to me that tight calves could be the problem.  Well, 3 days of stretching my calves for 30 seconds every hour or so freaking fixed it.  I still stretch them every 2-3 miles on a walk because it seems to start coming back if I don't - but other than that I'm just good now.   HTH.
[oj1odjh] (score 11, diepte 1) Stretching my calf muscles is what worked for me, too.
[oj1hoo7] (score 8, diepte 0) There’s a book called The Plantar Faciitis solution. Buy it, do the program. Never stop doing the program.
[oj1hdp2] (score 6, diepte 0) https://preview.redd.it/50ve80e0z7yg1.jpeg?width=342&format=pjpg&auto=webp&s=318c0f6d11d1f190d8b78f0024dc5223ce506486

I had the same thing. Use this on your foot constantly. I started wearing adidas ultra boosts and massaging my foot. Gone within a year. Really dig those knobs into your foot
[oj1hmjn] (score 6, diepte 1) Don’t stop walking though. Unless it’s that unbearable. Walking helps especially after you massage it
[oj21mku] (score 5, diepte 1) My podiatrist said that’s the most important stretch for your feet. Basically there’s a pulley from your toe that extends up the back of your leg to your pelvis and when it tightens and shortens, you get all kinds of issues, PF being one.
[oj1slyx] (score 5, diepte 0) I went through this last year and what saved me was switching to high-cushion shoes (Hokas were a lifesaver) and using a frozen water bottle to roll my arches every single night. Also, look into calf heart stretches; tight calves are often the hidden culprit.
[oj1v8jh] (score 3, diepte 1) what stretches r u doing?
[oj1w8nf] (score 3, diepte 2) Pretty straightforward these days.  I basically find something I can put my foot up against and wrap my arms around, like a small tree or a sign post, and then pull myself towards it until I can feel the stretch - hold that for 15 to 20 seconds and then pull in more and hold that for another 15 to 20 seconds.  I tried wall and stair stretches but this is the most effective for me.
[oj891r8] (score 3, diepte 2) I slowly touch my toes and hold for count of 10, repeat five times and then do Wall stretches. In the shower.  Haven't had a sore back or PF in at least a decade.
[oj22cg5] (score 3, diepte 2) That makes sense - and I believe it now!  Wish I had believed it before months of pain and 100s of dollars spent on inserts, shoes, pt appointments, etc.
[oj6hwap] (score 2, diepte 2) Reddit hates chiropractors. It’s a blind hate. I post these solutions hoping someone will try it and get some relief.
[oj1hav2] (score 2, diepte 0) Have you ever heard of Softwave? Maybe look for a local dr that offers Softwave. The office I work for has see insane results from plantar fasciitis specifically. And it’s a bit pricey but totally worth it.
[oj2ss88] (score 2, diepte 1) I have many hours with that lol.
[oj1hlcu] (score 2, diepte 0) I had a bout with that about a year ago, and for me, it ended up being a pair of shoes that just didn't fit quite right. It was odd because I had been buying the same model of shoe over and over again, but for whatever reason, that one specific pair cause me problems.

Just wanted to mention it in case you could try a different shoe just to see if there is an easy solve. It resolved itself for me in about 2-3 weeks once I changed out my shoe.
[oj21qgm] (score 2, diepte 1) This and elevating my foot all day for one day made mine disappear
[oj8p9mp] (score 2, diepte 2) Strengthening really is the missing piece for a lot of people. I found that towel curls using your toes to scrunch a towel toward you on the floor, helped me build that arch support naturally.
[oj1zlac] (score 2, diepte 0) Roll a tennis ball under the ball of your feet.
[oj2labp] (score 2, diepte 1 OP) Sorry to hear that :/ how’re you going with it now? Yes I’m gonna swap to swimming, been meaning to start swimming and this is the push I need
[oj4dgfj] (score 2, diepte 3 OP) That’s great I’m glad you’re finding helpful ways to manage it :) yeah inserts helped me a lot last time and so did stretching.
[oj2c0qy] (score 2, diepte 0) Make sure that you're shoes are a size or two too big to account for the swelling that cardio causes.  Solved my plantar fasciitis.
[oj2rzcb] (score 2, diepte 1 OP) Thank you for the link! Luckily plantar fasciitis is very treatable and curable, it only becomes chronic in 10% of cases and it is still absolutely curable if chronic. 

Stretching is a really important piece of the puzzle and did help me a lot. Unfortunately I’ve stretched my calf muscles regularly for 7 or 8 years and it still came back this year. 

Ultimately PF is caused by overloading the tissue and it beginning to break down and multiple things can cause that (tight muscles are definitely a common part of the picture though)
[oj32nng] (score 2, diepte 0) The more sedentary you are, the more pain you are going to have.

Walk through the pain, and it will pass in a couple of weeks. Speeking from experience.
[oj7ljnj] (score 2, diepte 1 OP) I tried this last time I had plantar fasciitis and it got severe and chronic. Heal pain can be the result of a number of factors, I’m glad that your pain went away through pushing through the pain but this is generally very ill-advised for PF

Plantar fasciitis involves the degeneration of overused tissue, it needs to physically heal. You don’t want to be super sedentary for more than a week or two (except in really severe cases) but you need to very gradually build up your activity after that so that you’re not setting the pain off badly. The pain is a sign that it’s being overloaded past a point of recovery again

I’m being lazy and not posting the research on this but I can post peer reviewed research if you’re curious. 

Also unfortunately I’m starting a job where I won’t be able to get the rest time i need for the tissue to begin repairing, or be able to increase my activity gradually enough. But that’s another issue and is just cos I need to work financially
[oj3co7d] (score 2, diepte 1 OP) You’re definitely not wrong but unfortunately I have stretched and mobilised those areas multiple times a week for 8 years in an attempt avoid this coming back and it still did. Stretching is part of the picture but strength is another big part and I neglected strengthening. 

Also ultimately walking barefoot should be the goal for a lot of people but if you have PF you’ll make it worse, it needs rest as the tissue is breaking down. I’m sorry to be pedantic this is just such a stubborn horrible RSI and if others see this who have it they’ll make themselves worse by walking barefoot
[oj3ftlv] (score 2, diepte 0) Planted Fascistitis!
[oj3fvp9] (score 2, diepte 1 OP) Yes 😂😭
[ok946lt] (score 2, diepte 0) Vionic shoes and Oofos helped me while I healed from mine a couple years ago. It was the worst. Hope it never comes back.
[oj6ez7c] (score 1, diepte 1) Why all the downvotes?.. Triggerpoint massage under the foot and backside calf muscles will let go of tension that makes the heal hurt. Then stretching to maintain.
[oj6zrne] (score 1, diepte 3) Ah, ok.. I have had such good help with triggerpoint manipulating with whatever tool I find in the drawer at home or just hands and fingers. It is instant relief and it only gets better the more I do it. And then stretching to maintain. I hope people try out any technique for triggerpoints in either muscle or fascia, doesn’t have to be done by a chiropractor. Lying down on the floor with my legs up against the wall is also nice after a long day on your feet.
[oj76e3p] (score 1, diepte 4) My chiro started as a massage therapist so she combines the two when needed. It’s very effective.
[oj2t113] (score 1, diepte 2 OP) Cheers! Yes spikey ball is great. Rest is recommended for a brief period, like 1 or 2 weeks, then gradually building up activity. In my case though I can’t avoid walking cos I’ll be starting 8 hour shifts working in disability support, and I’ll be on my feet most of that time. I wish I didn’t have to take the job after getting this diagnosis but I need the money
[oj2si27] (score 1, diepte 1 OP) Cheers I’ll have a look
[oj3kzhi] (score 1, diepte 1) Thanks, good to know. I will definitely buy it.
[oj2sgy9] (score 1, diepte 1 OP) Thanks for your reply! Yeah I stretch gastroc and soleus daily, along with the PF itself, have been doing this for 8 or 9 years. Stretching is a big piece of the puzzle with treatment and prevention but mine came back despite that. 

Ultimately it is about overloading the tissue by putting too much force though it, and there not being enough time for it to recover and repair itself. I think I did it this time by pushing all my weight through my left foot getting up off the ground dozens of times a day (working at a super busy childcare centre). If my PF had been stronger I would have been okay but I didn’t focus on strengthening enough
[oj2srbr] (score 1, diepte 1 OP) Thanks! Unfortunately I do all that already as prevention 😅 I’ve been really scared of it coming back but it has regardless of my efforts. I didn’t put enough effort into strengthening, I’m learning about this now
[oj8xx8f] (score 1, diepte 3 OP) I think the other big thing sounds like it is progressive calf lifts, people on r/plantarfasciitis talk a lot about something called the Rathleff protocol which has peer reviewed research behind it. Figured I’d mention it just in case it is ever an issue for you again or someone else sees this
[oj8xyev] (score 1, diepte 4) Here's a sneak peek of /r/PlantarFasciitis using the [top posts](https://np.reddit.com/r/PlantarFasciitis/top/?sort=top&t=year) of the year!

\#1: [I analyzed 60+ Reddit threads to find the best shoes for plantar fasciitis](https://i.redd.it/f8m5s5uigbuf1.png) | [212 comments](https://np.reddit.com/r/PlantarFasciitis/comments/1o36sup/i_analyzed_60_reddit_threads_to_find_the_best/)  
\#2: [How I FINALLY got rid of my 18-month long plantar fasciitis (as a nurse practitioner, tennis player and mom of 3)](https://np.reddit.com/r/PlantarFasciitis/comments/1mode3f/how_i_finally_got_rid_of_my_18month_long_plantar/)  
\#3: [Cured my PF, it’s been over a year pain free](https://np.reddit.com/r/PlantarFasciitis/comments/1loow12/cured_my_pf_its_been_over_a_year_pain_free/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| ^^[Contact](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| ^^[Info](https://np.reddit.com/r/sneakpeekbot/) ^^| ^^[Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/o8wk1r/blacklist_ix/) ^^| ^^[GitHub](https://github.com/ghnr/sneakpeekbot)
[oj1xe5z] (score 1, diepte 0) Did you go to a Doctor?
[oj2t4bu] (score 1, diepte 1 OP) Yeah
[oj236vj] (score 1, diepte 0) Good luck and get better soon! 
PF took me out of walking most of last year. I hated it
I ended up riding a bike in the meantime and absolutely loved it! 
So do the exercises mentioned above and try to find an interim plan. Biking or swimming come to mind if you are able
[oj45fsp] (score 1, diepte 2) Thanks. Mostly fine now! Occasionally I have flares for a few days if I push it, but resting and stretching get me back on track. 

I also use dr scholls plantar fasciitis insoles and they seem to help. (If not, they are bouncy and comfortable)
[oj242zk] (score 1, diepte 0) What kind’ve scan did you do ?
[oj2l2a0] (score 1, diepte 1 OP) Ultrasound, they look at the thickness of the plantar fascia
[oj2deyz] (score 1, diepte 0) I have planters fasciitis as well. Three things I swear by that if I do it consistently, it keeps me walking even when I have a mild flareup. 1) I changed the insoles in all of my shoes to an orthotic that’s designed for planters fasciitis. Currently using Walk Hero in all of my shoes. 2) I do yoga. A full body stretch elongates all of those muscles that you would never even imagine impact your feet. 3) I see a chiropractor who specializes in athletic conditioning. It’s not covered under my insurance so I go quarterly for a reset. Finally, sadly, sometimes you just have to take days off from walking to give your feet a rest.
[oj2r6k4] (score 1, diepte 0) They say you can't cure Plantar fasciitis but I was cured and I have this YouTuber to thank [https://youtu.be/RRDC8erSNqw?si=KhE4G7cu9pGD6Utw](https://youtu.be/RRDC8erSNqw?si=KhE4G7cu9pGD6Utw)
[oj2r6kn] (score 1, diepte 1) Hello /u/theleafer, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[oj38kdn] (score 1, diepte 0) Stretching is the only solution. Stretch your hips, knees, and your ankles. 

If you can, barefoot walking helps fix the problem. 

Humans are capable of walking hundreds of miles a week. Most of problems are related to our lifestyles. 

The body is made to walk.
[oj5s5go] (score 1, diepte 2) I understand you. I hope heal soon. 😄
[oj3kwpi] (score 1, diepte 0) What got me walking again was a pair of Oofos shoes. They are a bit spendy but worth it! I wouldn’t be able to walk without them. I have a case of PF that has not really gone away for like 2 years now.
[oj5jgpv] (score 1, diepte 0) Oofos, wear them all the time, no barefoot anytime.
[oj628z3] (score 1, diepte 0) This is what worked for me. I bought an electric shiatsu foot massage machine on Amazon. Use it for 3-4 hours per day. All better by day 4.
[ojc6zmd] (score 1, diepte 0) I have had it on and off in my right foot. I swear by Vionic brand flip flops and sandals. They are the only thing I could walk in without pain for a while.
[ok54smi] (score 1, diepte 0) You probably already know this but this worked for me (yes, like you it was a long road): Steroid injection (hurts like hell), custom ordered orthopedic insert for arch support, stretching calve/arch multiple times per day, ASICS GT-2000 shoes.  Took years to recover.  My maladies started by wearing-Doc Martens, Vans and Converse Allstars and standing at a work station all day.  Get the best arch support shoes possible as suggested by your Podiatrist, don’t go cheap or skimp, stretch religiously.
[olf2z8i] (score 1, diepte 0) got it for the first time two weeks ago and going through the same issue. I’ve always been active and heathy/underweight at times.  i don’t know what caused it but it’s definitely horrible. Going to try physical therapy in the next couple days and see if it works. All to say i understand how horrible this is and much luck
[oj1h6lk] (score -4, diepte 0) Go to a chiropractor who uses Graston technique. They can fix it with minimal downtime. The treatment hurts

=== THREAD 1x2pxdj ===
SUBREDDIT: r/Biohackers
DATUM: 2026-10-10  SCORE: 182  REACTIES: 52
TITEL: I stand on one foot every morning.
POST (source_id=post):
**I stand on one foot every morning.**

Barefoot. Arms at my sides. Eyes forward. Ten seconds on the left, ten seconds on the right.

I am not doing it as a leg-strength workout.

It’s a small, repeatable balance check.

My left side has always been worse by about two seconds.

That is just enough to give me a baseline.

**What I actually record**

I note:

\- which leg I used;

\- roughly how long I held it;

\- whether I touched the counter;

\- whether I was barefoot or wearing shoes;

\- whether I felt dizzy, weak, or in pain;

\- whether one side was consistently different.

I keep the conditions roughly the same: same surface, eyes open, counter nearby, left side and then right side.

If I’m worse after a terrible night of sleep, I make a note of it. If I’m worse for weeks, I pay more attention.

I am  interested in whether a change persists under the same conditions, not in winning a ten-second challenge.

I just like repeatable observations and apparently enjoy turning ordinary activities into tiny personal experiments.

If I’m worse after a terrible night of sleep, I make a note of it. If I’m worse for weeks, I pay more attention.

I just like repeatable observations and apparently enjoy turning ordinary activities into tiny personal experiments.

**My balance has improved**, did it also help my mind balance more? I think so.

=====================

**The study that started it**

I started after reading a 2022 study of 1,702 adults aged 51 to 75. The researchers tested whether people could complete a 10-second, unsupported one-leg stance. 20.4% of the participants could not complete it.

At a median follow-up of seven years, 17.5% of the people who could not complete the stance had died, compared with 4.6% of those who could. After adjustment for age, sex, body mass index, and several health conditions, inability to complete the stance was associated with an adjusted hazard ratio of 1.84 for death from any cause.

That is the source of the often-quoted “84% higher risk” figure. \[The study is here.\]([https://pubmed.ncbi.nlm.nih.gov/35728834/](https://pubmed.ncbi.nlm.nih.gov/35728834/))

That sounds dramatic, but it needs context. This was an observational association in one group of adults. **It does not mean that if you have poor balance you are going to die** and that poor balance caused those deaths.

**A poor result may reflect more than leg strength.**

The study used one standardized test in one age group.

**Why balance is more than leg strength**

Staying upright uses information from your vision, inner ears, feet and joints, muscles, spinal cord, and brain. Those systems have to work together quickly enough to keep you from tipping over.

One term I learned while trying to understand why my left and right sides differ was **proprioception**.

It means knowing where your body is and how it is moving without looking at it.

**Close your eyes and touch your nose**: you know where your hand is because your nervous system is tracking the position of your arm and fingers.

The first time I tried the one-leg version with my eyes closed, I grabbed the counter almost immediately. It was not graceful. Removing vision showed me how much information I had been using without noticing.

That is also why I stopped calling my routine a Romberg test.

A classic Romberg examination usually has a person stand with both feet together, first with the eyes open and then with the eyes closed, while a trained examiner stays close.

The clinician is looking for a marked increase in sway, a step, reaching for support, opening the eyes, or falling when visual information is removed.

The NCBI overview explains the distinction and the safety requirements.([https://www.ncbi.nlm.nih.gov/books/NBK563187/](https://www.ncbi.nlm.nih.gov/books/NBK563187/))

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pf4xy7p] (score 203, diepte 0) Less posts about GLP-1s and more based shit like this please, keep us posted OP
[pf5pwtc] (score 43, diepte 0) My balance was very bad due to brain injury. So I figured I would start putting my socks and shoes on while standing. That was not easy at first. I gave up a few times. Now it's pretty easy
[pf59zbe] (score 34, diepte 0) I brush my teeth on one foot And when my partner and I are brushing at the same time we try to push each other over with the foot we have up off the ground
[pf4yz8t] (score 20, diepte 1 OP) 100% I love doing this sort of stuff. Looking forward to your update as well.
[pf5u11t] (score 18, diepte 0) I brush my teeth while holding a quad stretch balanced on one leg (my leg is usually bent to make balancing more "difficult." 1 minute each leg. Before that, I do a bunch of air squats while swishing my mouth wash. 

I do this twice a day, every day. Its time you'd normally spend staring at yourself in the mirror. Might as well get better/faster/stronger/etc.
[pf6xatc] (score 18, diepte 0) Why is this sub being flooded with ChatGTP posts that advertise shit, and nothing is being done about it?
[pf72hu3] (score 15, diepte 0) From the comments so far it's amazing how many people do this while brushing their teeth. I thought I came up with this on my own, but so many others have had the same idea. Was there a common cultural reference in our past that implanted the idea into us all, or is it a common sense thing?
[pf5n4j6] (score 14, diepte 0) I have an electric toothbrush, and it has four 30 second intervals. I stand with one leg raised, thigh parallel to the floor, for 30 seconds, switch sides, switch again, then again. So that's about a minute per side, daily. I don't do it with my eyes closed. I am standing in dim lighting, because I turn down all my lights at night. It's been a great exercise I think.(For some background, 64 yo F with full knee replacement in one leg)
[pf4rrux] (score 12, diepte 1) Why not both?
[pf4nj85] (score 11, diepte 0) This is a good test and I fail due to nerves in the lumbar affecting my left side. You can be doing marathons and suddenly something like this reminds you we all age now matter how hard we try not to.
[pf4mm1a] (score 10, diepte 1 OP) Thanks. I love hiking as well when I get the time.
[pf54xzg] (score 10, diepte 0) That’s study though might just be correlation - lots of old people have illnesses which would impact balance.  That is, it might not be balance itself but balance is a marker of underlying health conditions
[pf7whhd] (score 10, diepte 1) This is a great tip. At the gym I go to the trainers told me that when they so an intake one of the ways they work out people’s lack (or not)of physicality is if they need to sit down or lean on something to take off their shoes and socks for the bio-impedance scale.
[pf8cexx] (score 10, diepte 0) Good stuff. I do 2 minutes on each leg per day. Balance has definitely improved.
[pf5b33h] (score 9, diepte 0) Put your socks and trousers on while standing up on one foot, without leaning against something; is sort of a similar exercise.
[pf71suc] (score 9, diepte 0) Hey that’s interesting, as soon as you’re called out about your vibecoded AI-slop website doesn’t work, you adjust your post to quickly remove it! That’s embarrassing…
[pf4m8p2] (score 8, diepte 0) Yeah you could burn up a portion of your finite will power for the day or you could go for a hike every weekend. The hike will be a larger lever towards your health as you age than your Bateman-esque experiment. Appreciate the post. Let us know what you find out
[pf6hcvk] (score 8, diepte 0) And honestly?  I didn’t even know AI had feet.
[pf7022g] (score 8, diepte 2) You worked for 7 months and can’t even be bothered to write your own post?
[pf50kkb] (score 7, diepte 0) i have been doing the same over the past few months post-surgery. i make it dynamic (leaning forth, back, and lifting my alternate leg circumferentially around my body)

i have noticed how much my capacity to do so has changed, along with thigh strength

love your work
[pf5fzuc] (score 7, diepte 0) I do this when I brush my teeth in the morning. Try standing on one leg while brushing your teeth with your eyes closed, and see how little time it takes for you to fall over, it's quite entertaining.

Also, deep squats, and using your non-dominant hand for tasks you would usually perform with the dominant one.
[pf5si1o] (score 7, diepte 0) Thanks chat(?)
[pf7l0ow] (score 7, diepte 0) 10 seconds? Do a minute or ten minutes on one leg, no support from counter tops or anything else. It’s basic stuff most people should, but can’t, do.
[pf8rf2s] (score 7, diepte 0) Try doing it with your eyes closed instead
[pf64ny4] (score 6, diepte 0) Another good test is to stand with your feet together, place your arms out to the side and parallel to the ground, then close your eyes.  See if you sway or start to lean a lot.
[pf7w9qt] (score 6, diepte 1) I do this while brushing my teeth and have for years. It was suggested to me a while back.
[pfaulg3] (score 6, diepte 1) It makes me feel like a flamingo
[pf5xkft] (score 5, diepte 0) My single leg balance improved dramatically after I increased my leg strength (squats, hops, side to side jumps, sprints). 

I got decent at doing a one minute tree pose before I did the strength training. After strength training I rarely do any single leg balancing exercises as my balance is always good enough as long as I do strength training regularly.
[pf6xjvn] (score 5, diepte 1) Insane how this bot-filled thread for a ChatGPT copy-pasted post about a vibecoded website (that doesn’t even work) is able to stay up for so long.
[pf7qh9n] (score 5, diepte 1) It can beg for money, too.
[pf71f6g] (score 5, diepte 4) That’s an easy way out of having to admit you’re too lazy to do something as simple as write a reddit post. Why would anyone visit your vinecoded website if you don’t even want to put in the bare minimum of effort?
[pf6fhup] (score 4, diepte 1) You can play with variations. It’s all a learning experience.
[pf6f6zo] (score 4, diepte 0) My entire workout is almost exclusively mobility related. Balance, proprioception, body weight exercises etc. When you’re balancing your brainbody is constantly learning.
[pf6tfj2] (score 4, diepte 0) Another kind of pose/activity to improve balance are things involving motion of your head. Strike your favorite pose and look left, right, up, down. Cycling (not stationary) is supposed to be the best example because leaning in on turns sends conflicting visual & vestibular signals to the brain. 

Then there's the reflex angle. I use a wobble board to make 2-footed poses harder. I do stand with eyes closed, but actually my favorite is to juggle while on it.

You need power to stop a fall (fast strength). I've looked at plyometrics for this, but I haven't tried it. I run cross-country for exercise and I think my legs are probably fine.
[pf9hhpz] (score 4, diepte 1) A lot of physical therapists prescribe single leg balance this way so that could be it
[pf4w269] (score 3, diepte 0) This is similar to the standing dead bug, an excellent core exercise
[pfb16e4] (score 3, diepte 1) Agree
[pf6qbra] (score 3, diepte 1) I'm a fan of using my non-dominant hand too, but for other reasons. What's the connection with balance?
[pf5rr8y] (score 3, diepte 0) Are you simply lifting the other leg or bending the knee while standing on the opposite leg ?
[pf78f3e] (score 3, diepte 1) Interesting comment about biking. Check out the video of the guy who notified his bike to turn the opposite of how he steers it. It took him an unexpectedly long amount of time to get used to it.
[pf7plyb] (score 3, diepte 0) I do one legged squats while I'm making coffee so this test is easy for me.
[pf7x24z] (score 2, diepte 1) One way you can check your nerves affecting one side over the other is to use the walking asymmetry, double support time and walking steadiness features in apple health. I have nerve damage that fluctuates and when I see those statistics changing (they do so often before I notice) then I can tell it’s time to make an intervention. I have strength loss on my right side.
[pf7we72] (score 2, diepte 1) I think that’s right, and that would put it in the same category as grip strength.
[pf7227t] (score 2, diepte 2) No direct connection that I know of, just something I do to keep the old brain active and doing new things.
[pf65sdn] (score 2, diepte 0) Damn it like a cognitive test and can wait to try it out.Thank you for sharing these and keep us updated with more of these.
[pf99etv] (score 2, diepte 2) There was a prof in college who operated on cats to rotate their eyeballs 90 degrees, and then measured how long it took them to adjust. I wonder whatever became of the subjects,  maybe there are cats running around Los Angeles with horizontal pupils. My first job was programming for the Psych dept:  I'd work at night, all alone except I could hear the cats down the hall yowling. Creapy AF.
[pfdldqa] (score 2, diepte 0) Need to try this! Thank you
[pf4bw5j] (score 1, diepte 0) Welcome to r/Biohackers! A few quick reminders:
- **Be Respectful**: We're here to learn and support each other. Friendly disagreement is welcome, but keep it civil.
- **Review Our Rules**: Please make sure your posts/comments follow our guidelines.
- **You Get What You Give**: The more effort and detail you put into your contributions, the better the responses you’ll get.
- **Group Experts:** If you have an educational degree in a relevant field then DM mod team for verification & flair!
- **Connect with others**: [Telegram](https://biohackers.link/zazkV), [Discord](https://biohackers.link/n3oRx), [Forums](https://biohackers.link/gxRvS), [Onboarding Form](https://biohackers.link/eI1uC)

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Biohackers) if you have any questions or concerns.*
[pf51f66] (score 1, diepte 1 OP) You have an amazing username.
[pfes4q4] (score 1, diepte 1) Also dry between your toes after a shower by lifting your leg instead of bending down. That can be tricky too.
[pf7e27e] (score 1, diepte 1 OP) Same.
[pf9k2bp] (score 1, diepte 0) Get yourself a little slackline kit, if you’re serious about balance & getting into meditative states. Flow states can be easily achieved with a little practice.
[pf9qwt0] (score 1, diepte 0) Thanks ChatGPT...
[pfc7kpg] (score 1, diepte 0) I can't imagine this test being useful to someone who exercises regularly. Is this really a challenge to anyone who is doing the basics of health?
[pgnl3hk] (score 1, diepte 0) Welcome to r/Biohackers! A few quick reminders:
- **Be Respectful**: We're here to learn and support each other. Friendly disagreement is welcome, but keep it civil.
- **Review Our Rules**: Please make sure your posts/comments follow our guidelines.
- **You Get What You Give**: The more effort and detail you put into your contributions, the better the responses you’ll get.
- **Group Experts:** If you have an educational degree in a relevant field then DM mod team for verification & flair!
- **Connect with others**: [Telegram](https://biohackers.link/zazkV), [Discord](https://biohackers.link/n3oRx), [Forums](https://biohackers.link/gxRvS), [Onboarding Form](https://biohackers.link/eI1uC)

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Biohackers) if you have any questions or concerns.*
[pf63g43] (score 0, diepte 0) Damn! I work night shift
[pf76otd] (score 0, diepte 5 OP) I was looking forward to reading your posts but you hide your profile, so I don't have a reference point to understand where you are coming from. I hope people enjoy the website and can see the effort, help it get better for the good of all.
[pf9s342] (score 0, diepte 0) AI;DR
[pf70doq] (score -1, diepte 3 OP) Not getting into an argument. Wish you well.
[pf6yn2l] (score -2, diepte 1 OP) ? I don't understand. I am building a free wiki for brain fog and chronic conditions.
[pf93x5a] (score -2, diepte 1 OP) This is the website [https://www.whatisbrainfog.com/](https://www.whatisbrainfog.com/) 

I am very proud of it. The frame work and research is going well, the writing is being improved and swapped out daily.  Every project starts somewhere and has drafts, the coding is pretty good for a first timer trying to make a difference. It's not my profession and building an entire website with no prior knowledge is pretty cool.

The research is pretty solid and getting better every day, the structure is there. I am enjoying building it and am very passionate and proud of it coming this far. Wikipedia was not built in a day. I am super excited with the information, the direction and it's future. Thank you.

=== THREAD 9in83l ===
SUBREDDIT: r/BarefootRunning
DATUM: 2018-09-25  SCORE: 13  REACTIES: 51
TITEL: Top of the foot pain increases when resting from running?
POST (source_id=post):
Hey!

So I started barefooting ten years ago. Had my share of injuries but they were all from before five years ago. Then last year I get groin tendinopathy and am forced to rest from running.

Now it's more or less healed and I decided to run a bit. But... meh, eventually it hurt in my feet, mostly on top I guess, during running. Then I rested a bit and felt the pain only when starting the run, nothing during, and then some a while after.

So I rest for real this time. I haven't run in more than a week... BUT now I feel the pain, in a mild form, even when doing nothing! When walking, when coming out of bed, when going to the bathroom, when biking. What the heck?

:(

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e6l5xsc] (score 2, diepte 0) How tight is your foot and leg on that side? 

Is this your left foot?
[e6lv44q] (score 2, diepte 1 OP) Right foot mostly, but both feet to be honest.

How do you measure the tightness? I have excellent ankle extension, but the flexion is limited by impingement on the front of the ankle joint. Working on that...

I guess my calves are fairly tight since they've never been used outside of the impingement's limited ROM. I have however rolled my calves recently and the rolling doesn't hurt anymore. Didn't seem to help anything else though...
[e6m7wsw] (score 2, diepte 3 OP) Not sure if it's in the tendons, but it's definitely the metatarsal area. When you injured yourself with bad running form, was your cadence low? That's how I started out running, even when barefoot. It gave me huge DOMS in my calves that never went away. Go figure... (but no pain per se, to be fair).

I'm fully barefoot when it's warm enough. In Sweden that's typically April -> September. Otherwise it's either huaraches from xero shoes or softstars. If I run races, I run in FiveFingers. If I run casually, it depends on whether my soles need to rest or not. If they do, it's FiveFingers, otherwise it's properly barefoot.

If it's cold though, I run only in FiveFingers with socks.

I've run at least 10 km completely barefoot, mostly asphalt. 

I'd estimate that it took me five of those ten years to realize that my cadence was low. Then I realized my glutes were inactive, fixed that, was jolly for a time, then I sprinted too much and got the groin tendinopathy, then a year later this happens. Brr.
[e6mci1b] (score 2, diepte 5 OP) That is an excellent gauge indeed. Writing that down! Lawd knows I'll be barefooting an ultra one day, and by that time it just won't do to have an inefficient gait.

I'll wait for a while longer to see if this pain subsides. Probably will. Too bad winter is coming. Oh well. Still young... 

^( ^still ^young)
[e6ms4tu] (score 2, diepte 7 OP) That's dope af! I tried running an ultra maybe five years ago, but had to quit after a marathon because hamstrings gave out. This was before I realized my glutes weren't firing properly. Next time I'll get it right, for sure. Especially since I will have made sure to become Super Efficient on asphalt ;-]
[e6m76ed] (score 2, diepte 3 OP) Worse after walking!

It's... rather mild, almost like there's something stuck. You know when a joint is about to pop but can't?
[e6mtu8i] (score 2, diepte 1 OP) Wim Hof? Hmm. Seems trippy, but I'm skeptical about the recovery boost... ?
[e6nxrtq] (score 2, diepte 1 OP) Seems the breathing part was the major thing. Hmm. Interesting!
[e6lwp03] (score 1, diepte 2) I have no more advice for recovery outside of the usual "see a Dr, rest, ice..."

As for that pain is it in your metatarsal tendons? I had tendinitis there for a solid year when I first transitioned to minimalist shoes and looking back it was the result of falling for the "run forefoot" fallacy. I was still over-striding and pushing off too harshly and believing I had to provide some kind of "natural cushioning" by landing too far forward on the feet.

That also resulted in a couple of pulled calf muscles. Didn't go away until I finally started truly keeping my feet under me, letting them relax and land however they will which for me tends to be solidly midfoot.

You say you've been "barefooting" for 10 years. How much of that is running? Do you mean truly unshod with bare skin or just minimalist shoes? If unshod how far have you typically been able to run until your feet hurt?
[e6mag9h] (score 1, diepte 4) My cadence was, indeed, too low at the time. Cadence being an indicator of running form that was just further evidence of me still over-striding and pushing off too forcefully. It was difficult to make a quick cadence feel easy or efficient when I was still over-extending my legs in front and behind.

The reason I ask about your max unshod distance is that's when I really was able to fix massive inefficiencies in my own gait. 10K was, indeed, about my limit for unshod as I had to stop due to very tender feet at about that distance. What I realized is you can toughen up your feet to a point and get away with inefficient ground friction if you're doing 10K or less but going longer than that really requires being more gentle on your feet.

Once I did that my overall mileage whether unshod or otherwise jumped up quite a lot. And efficient, low-friction running also translates to less injury. Something to consider when you're feeling healed enough to run again: see if you're able to run in a way that allows for greater than 10K distances and gauge how your feet feel. If they're getting really tender and making longer distances prohibitive you likely still have inefficiencies in your gait to work out.
[e6mcubm] (score 1, diepte 6) I've just started running ultras myself! They've been on trails so far so I've run in my Luna Origen sandals but I have completed an unshod road marathon and will be doing so again in a month. I know that I would never have thought it possible without the efficiency lessons I learned by trying to figure out how to run unshod for more than 10K. I was frankly shocked by the difference from one week to the next when I figured it out.
[e6lwp44] (score 1, diepte 2) Can you describe the pain?  Is it worse in the morning, or after walking?
[e6mc1f0] (score 1, diepte 4) Does this stretch make your foot pop?  It might help relieve the pain.

https://www.wikihow.com/Do-a-Standing-Front-Thigh-Stretch
[e6mdh8p] (score 1, diepte 5 OP) No pops! No pain when doing that stretch... what does that tell us?
[e6mm9e6] (score 1, diepte 6) If you can do that stretch with no pain (even when holding your toes only), then I would search the bottom of the foot more.  Can you use your thumbs to do a deep massage on it?
[e6muqtz] (score 1, diepte 7 OP) I could but I feel nothing special. I feel only the big tendon that flexes the big toe. It's uncomfortable :P
[e6mzmru] (score 1, diepte 8) Ouch!  If you treat this as an active injury you'll recover a lot faster.  The main things are, stop re-injuring it and then encourage fast healing. For instance, keep it elevated when you can, and do some icing or hot soaks or wraps when you do exercise, and other therapeutic things you're familiar with. 

Then do light stretching once it starts to feel better.  Then do very light re-introduction to your normal activities.
[e6nxc5b] (score 1, diepte 9 OP) Hmm. I'll start by doing my exercise in FiveFingers then, to keep the feet warmer!

I'm thinking to rest from running for the rest of this week at least, to see if the pain changes. I'd like to say that it's starting to diminish a bit... but I might be fooling myself. Hmm.
[e6okd3f] (score 1, diepte 10) I'm sorry you injured your big toe's tendon!  Those injuries take months to heal.  For the next week or so you should do all you can to compliment the healing.  eg, Icing can help the swelling go down, like after exercising.  Later maybe a warm foot bath with epsom salt.  Keep it elevated a lot of the day.

Since this could take so long to heal, treat this injury really well for a week or two (lots of love), then don't push it for a month, then keep an eye on it.  It will heal so much faster if you respect it's healing process.
[e6r9a3e] (score 1, diepte 11 OP) Did you mean to write this comment to me? I don't feel anything in my big toe tendon :P
[e6srojl] (score 1, diepte 12) You said you felt your big toe tendon, and that it felt uncomfortable.  I'm trying to diagnose how to help you, so I was asking questions to figure it out.  Your answers led us to here.  HHope you get better!
[e6tibo6] (score 1, diepte 13 OP) Ah, right. Yes there is discomfort if I push on the big toe tendon, akin to what you would feel if you pinched a nerve with your fingers. Not pain per se, but you know, uncomfortable.

If the big toe tendon was injured (I'm talking about the one on the underside of the foot btw), I think I would feel it. So far I've only felt pain on the top of the foot though. Strangely enough the pain is felt mostly when the underside of the foot is active... meh, feet make no sense.
[e6m7q08] (score 1, diepte 0) it could be the beginning of a small stress fracture? do you see any bruising on top of your foot?
[e6m80r3] (score 1, diepte 1 OP) Nope, nothing :(
[e6m9sr6] (score 1, diepte 0) I get that pain when pushing off while walking or running, but it comes on while I'm walking or running that way.....

Are your strides short?  Are you lifting from the heel and not pushing off?

&#x200B;
[e6mc7y3] (score 1, diepte 1 OP) I try very hard to be mindful of my form. I try to put as much load as I can on the glutes and big muscles, so the calves won't have to do any acceleration, but only suspension. I used to have long strides but now they are short (made the switch some years ago).
[e6mc29p] (score 1, diepte 0) It might be tight calves pulling your foot down and your foot/shin trying to balance it and fatiguing. Less noticeable when you're warmed up and stretched/dynamic. You haven't used your calves in such a fashion for a while, so the tightness would make sense. Are your shins (outside of leg) jumpy and tight as well? Try stretching hamstrings and calves quickly a few times a day for a bit and see.
[e6mdl2j] (score 1, diepte 1 OP) My calves are tight from ankle impingement since forever, but they're not more tight now than they've been historically, and this is the first time I feel this type of pain, as I recall.

Perhaps calves have become secretly tight since I rested from running due to the groinopathy though? Hmm.
[e6meatw] (score 1, diepte 0) I am a total newbie to barefoot, but anytime I get foot pain I tend to get some solid relief by "flexing" my foot and toes in kind of a rolling motion. Sort of the advice from "Die Hard" about making fists with your toes on carpet?

I also second the advice about calf tightness, I would try those standing calf stretches, but be sure you keep your rear foot flat on the ground and straight in line with your body.
[e6mutua] (score 1, diepte 1 OP) Those mobilizations are always a good thing I think, yes. I can't really stretch my calves without hurting my ankle impingement... Hmm :(
[e6mynjn] (score 1, diepte 2) How about something like the couch stretch?
[e6nx7hj] (score 1, diepte 3 OP) I'm doing loaded front split stretches twice weekly, have been doing for a month or so. Have seen some slight progress. Although it's not equivalent to the couch stretch, there should be some overlap. It's difficult to load the couch stretch, and loaded stretches are the only ones I've found effective in all my years of fitness interest. :/
[e6nzq1w] (score 1, diepte 4) When you say "difficult to load", do you mean like flexibility? Like it is difficult for you to get into that position?

You could also try a "modified couch stretch" which if your hips are already really tight might be a required first step.
[e6r9ssy] (score 1, diepte 5 OP) No I mean that it's difficult to load the stretched muscles. In a front split for example, the muscles you're stretching are also the muscles that keep you from collapsing to the ground. The muscles are being stretched *under heavy load*. Makes sense?
[e6rezxx] (score 1, diepte 6) Yes, that makes sense. I guess then it is painful for you to put those muscles under load?
[e6snq8g] (score 1, diepte 7 OP) No it's just difficult, as in I don't know *how to do it* properly. The only one I can think of is reclined hero pose (without support for the back), but that's heavy on the knees and my knees are in rehab right now :/
[e6soeq8] (score 1, diepte 8) This might be too hard on your knees, but this is the video I used to learn this stretch when I was having a ton of calf tightness and hip issues. I try to do this everyday still in addition to some other stretches specific to my ankles.
 
https://www.youtube.com/watch?v=JawPBvtf7Qs&t=5s

I use a foam mat flat on the floor and also a rolled up yoga mat against the wall for my knees.
[e6tjsw0] (score 1, diepte 9 OP) I used to do that stretch actually, but it caused me huge sharp pains around the middle of my quadriceps muscles. I'm guessing the epimysium tore apart or something. Still not healed... heh.

Regardless, that stretch is not loading the hip flexors unless you try to drag the back knee forwards along the floor. Could do that I suppose... but again, the pain on the quads. :[
[e6mnpkj] (score 1, diepte 0) Running form is important. Take care of that, read barefoot ken bob his book if you need Some tips on that. 
But what really helps me for recovery is the Wim Hof breathing technique. You might want to check that out. 
Wim Hof is the iceman and has many world records on his name... one of which is running a half marathon barefoot mid winter in Finland.  Much can be found on YouTube.
[e6muv2t] (score 1, diepte 2) You tried it right?
[e6muyhl] (score 1, diepte 3 OP) I tested a little bit of the breathing stuff. Sure it feels trippy to deprive the body of oxygen, but I can't take the claim about boosted recovery seriously. Has it been proven in a proper trial?
[e6mujzr] (score 1, diepte 0) Breathing and running are closely related, you know! If one would take care of breathing  many problems would not arise.
[e6mv5uw] (score 1, diepte 0) The opposite of depriving the body of oxygen. And it has been tested. In coöperation with universities...
[e6mxjw0] (score 1, diepte 1 OP) Can you link to a paper where they find that this breathing method boosts recovery?
[e6neybk] (score 1, diepte 0) These results could have important implications for the treatment of conditions associated with excessive or persistent inflammation

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4034215/
[e6nx94e] (score 1, diepte 1 OP) Huh. Hmm. I haven't tried that. Wasn't it just a painkiller type of approach, then? Did you need to use your feet in order to get better?
[e6r8s0p] (score 1, diepte 3 OP) But inflammation **is** the recovery process, I thought?

Walking is so boring though. Hmm.
[e6snoee] (score 1, diepte 5 OP) Ah. Hmm. 

How much pain did you feel?
[e7h4k9r] (score 1, diepte 0) http://www.pnas.org/content/111/20/7379
[e7h7p92] (score 1, diepte 1 OP) Indeed!

However, my pain has gone away on its own after it got worse. Tried some sprints yesterday and the pain has not come back. Woop woop!

I'm sure those breathing techniques have their uses, but they weren't the answer in my case.

