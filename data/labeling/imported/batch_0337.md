# Label-batch batch_0337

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
Schrijf het resultaat naar `batch_0337.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: dhaq7e, y97ovn, 124s8xg).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD dhaq7e ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-10-13  SCORE: 15  REACTIES: 36
TITEL: How long could it take to reduce the pain in my feet?
POST (source_id=post):
I suffer from flat feet that I’m are flexible so I know they can be “fixed” and I should be able to strengthen my arches. My flat feet have been interfering with my running and basketball for a long time now. I wore orthotics over the summer but dumped them a couple of weeks ago.

Now I own Merrell Vapor Glove 3’s in hopes of getting of the pain through barefoot running. I’ve been on about 2 short runs so far (one where I admittedly ran too much).

So my questions; How long should it take to see a reduction in the pain in my feet? And also how much should I be running now and going and going forward?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f3lgv8z] (score 7, diepte 0) I took a year to transition, but super slowly. You could do it in a quarter the time likely, though not sure about your flat feet. 

Walking barefoot is a great way to get more strength without the crazy stress of running. Maybe do a bit of both?
[f3m3bya] (score 7, diepte 2) It's not that the pain is holding you back, pain is usually telling you you're doing something wrong (like hitting the ground too hard). So it's just an illusion that pushing through the pain would make you faster... it would temporarily make you faster, but you would develop terrible form, making you more prone to injury and limiting your efficiency.
[f3nb8y6] (score 6, diepte 0) I am in terrible form and I can’t run. But I gone to be able to walk for hours, from previously getting pain from shorter walks even in my neck.
I am not an expert and this is just my personal thoughts.

I started my barefoot journey two years ago, since I don’t run (yet), was untrained and all around sat still much I transitioned to only use barefoot shoes and no other shoes again. I had to start with short walks a block back and forth.

When you have been used cushioned shoes and orthopedic, and practiced running I think transitioning might be way harder then for a untrained person like me with generally weak muscles. Cause all my muscles are weak, untrained and starting with short walk make me panting. 

For you on the other hand you have strengthen your overall muscles. Your legs are probably strong and you are accustomed to being able to go on long runs, play basket and have a strong body. But running in cushioned shoes and orthopedics help your body in a way that your feets muscles don’t have to work as they should have had to, as they compensate you instead of keeping your arc together an orthopedic supported them, and instead of forcing muscles around your joints from foot and all the way up properly absorbed all the impact cushioned shoes took some of the load. It is here I think this make it a difficult puzzle to piece together, even if your legs can bare you to run 8km, the muscles in your foot might not be ready for you to even run a meter yet. I’m thinking that pain is your body telling you to stop, to not try to push through it. Even if your legs are of a marathon runner your feet might be of a office worker with no muscletone. This is difficult cause that office worker who sat still for years would if trying to start exercising would not have the over all strength to run laps just after two weeks, their whole body would be to weak, they might be able to walk a few blocks and after a few weeks run from the mailbox to the front door. 

I think pain signals you to take a step back, your feet might need to heal if they recently got overworked. Then they need exercise to get to the same level of strength as the rest of your body before they can preform as the rest of you muscles. 

For me the progress has really been slow because I can’t focus on it more to go faster. But I really notice how strong my feet are and what difference that has. I notice when I stand still I have now learned that my feet actually activity have to work and not just float out. So even just standing still for 15min might be a really hard workout for feet that isn’t use to have their muscles work and/or don’t have the strength to hold them together.

I really realize it must suck to have a strong body and where you are use to and want to run and give your whole body the exercise, but have feet that is telling you to stop. As other suggested books and exercises to strengthen your muscles and increase your mobility sounds like a good start. I really think you can get there to run, but I think it might take a bit more time.
There are also some sources in instagram and such like this one,
https://www.instagram.com/p/Bq-gf5Rhe37/?igshid=1om4xj87ae8fu and https://www.instagram.com/p/Bx2RFb3HW6Y/?igshid=1p739hyxvos6p


You wrote in a comment that you like to use sneakers and basketball shoes. I think if you have not done this -to look for minimalistic versions of this. Sneakers and just about any shoes on the regular market have a really narrow toebox.  Such as this example https://www.instagram.com/p/7xFtGAiC8k/?igshid=78m6w5e1aj2g and https://www.instagram.com/p/BvbiHUMolUN/?igshid=1lt5ffkkrfbcj
Toes that are pushed in together can’t function correctly, and to be able to move well your toes must be strong and used to work, wearing shoes that promote your toe to be cramped together in a unnatural (but common) position will weaken you from being able to support the rest of your body. You really need footwear that don’t make you comfortable at all. First I do when buying a minimalist shoe is to remove the fluffy insole that comes with them, they are there to make the customer feel that the shoe is comfortable so that they buy it. Sole should be bendy and thin but there should be no thin or thick fluffy foamy stuff in them. What make standing still or walking in them for 2-3hours comfortable is muscles in my foot that handle the impact. When I brought my first shoe the person selling them said that half of my body weight when standing on my foot should be on the front of my foot, to achieve this my toes really have to work and my toes also need to spread out and work to handle the load, especially my big toe has to work and it can’t if pressed in. If I wore standard sneakers regularly I think I had to actively counteract the effect of them sneakers, the effect of narrowing my forefoot and the effect of my brain missing so much important signals to use the muscles in my feet. I used to walk with my feet in like a 45 degrees angle out, really pronating. By when my big toes got a roomy toebox, no cushioning and began to build strength and eventually began to spread out looking at my footsteps in the snow they are almost completely pointing forward.

And as I said that is just my theories, take what resonates with you and throw away what you disagree with. I’m not a professional and other might have different experiences.
[f3odrvf] (score 5, diepte 4) Your body is adjusting and getting stronger so, yes, it can be difficult even just standing around. Think of this transition not as training but physical therapy. That's how slow and easy you want to take things.
[f3lqp69] (score 5, diepte 0) Look up Katy Bowman’s book on foot pain. You should be doing some strengthening exercises in addition to just going barefoot. I found this book to be really helpful for me:

https://www.nutritiousmovement.com/product/simple-steps-to-foot-pain-relief/
[f3p9hd4] (score 3, diepte 4) I used to wear flip flops in the kitchen when I started cooking because standing barefoot on tile would hurt.  2-3 months after transitioning to minimalist/barefoot footwear and beginner (like, never exercised before level) running, I could stand around barefoot anywhere without pain.

As long as you're consistent, you should see improvement without conscious correction.  But, if you look up walking gaits, you may be interested in trying to change how you walk.  I've also been trying to transition away from walking by rolling onto an extended foot into moving myself forward to where my next footfall is naturally almost under my center of gravity.  I feel much more stable this way.
[f3oa0vs] (score 3, diepte 2) Yeah, pay attention to your pain. Some soreness is typical, I’ve been running barefoot for 5 years or so, and have only had one injury after doing a half for the first time. 

The only pain that I think is really acceptable is the pain in the lower part of your calf, it’s one of those muscles that never gets used with other shoes, but I always felt like it was a good pain.

Have you attempted to have yourself on video running? It’s a good way to see how you run, and how to adjust. Remember, short strides, don’t over exert. I think it’s one of the first things I altered my run with, was just moving your feet a lot more, but in much shorter strides. And staying off your heels.
[f3lrhyi] (score 3, diepte 1 OP) Going to take your word for it and buy this book. Thank you.
[f3nra4r] (score 3, diepte 1) I'd also strongly advocate strengthening your feet and lower body.

A few videos:

* [Anti-Pronation exercise](https://www.youtube.com/watch?v=XfAJa0yNliM)
* [Foot Sequence](https://www.youtube.com/watch?v=KvAto6yIGLY&list=PLHqU_onodcnQDclCproVwqM5vdLe-Ceqd&index=2&t=0s) 
* [band walks 
](https://www.youtube.com/watch?v=7C8mL0v976o&list=PLHqU_onodcnQDclCproVwqM5vdLe-Ceqd&index=5&t=0s) 
* [Lower Body Workout For Strength + Flexibility \(SETS & REPS\)](https://www.youtube.com/watch?v=b_YEKyeLkcY)

As mentioned in the "Foot Sequence" video, pronation starts well above the feet. You have to strengthen, stretch and correct more than just your feet.
[f3lj05j] (score 2, diepte 1 OP) Been going exclusively barefoot whenever I’m home. Hopefully within time they get better. Feel like I could be so much quicker and faster if it wasn’t for the pain.
[f3lk44t] (score 2, diepte 2) Be careful with your feet. It might be helpful to throw in some foot exercises to encourage flexibility while you gain in strength. Regular foot massage might also be useful.
[f3m3wf6] (score 2, diepte 3 OP) I agree but I have times where I’m literally just standing around in footwear and my feet are killing me. So it can’t just be running, I feel like it has to do with pronation as well.
[f3loy6h] (score 2, diepte 0) Slowly and gently. I’m finding it very hard to slow down and take my time but it is great to take recovery and strength breaks away from running, and i feel less pressure to run and more motivation when I come back.
[f3me0tb] (score 2, diepte 0) Your feet shouldn't be hurting. Period. I'm barefoot most of my life, ran in zero drop/minimalistic shoes for several months, and still injured my foot running barefoot too much too soon on pronated feet.
[f3meqf1] (score 2, diepte 1 OP) This is what I want to avoid. I have pronated feet that I want to fix. Going to run only a little at a time and but mostly walk for a while in my Vapor Gloves.
[f3n49zy] (score 2, diepte 0) I had the same situation.  It took a real long time to improve.  I started in VFF but switched to full barefoot after getting runner's knee.  I got physical therapy for that, which is really what led to the improvement.  They gave me 1) short foot exercises, and 2) hip exercises.  It turns out that, if you have a real flexible arch, your foot and calf muscles will never be able to maintain it on their own, and you need to strengthen the most powerful muscles in your body, your glutes, which , believe  it or not, run your whole drive train and help support your arches. My glute dysfunction was corrected, my feet were strengthened, and now I am training for a marathon, no foot pain.

So I would say go to the doctor again for your foot pain and ask for physical therapy, and also switch to full barefoot, which will teach you better form.  Hopefully you get a PT who cares; I fell that I got pretty lucky.  Remember, your muscles will adjust in weeks, but your tendons will take months, and your bones and ligaments a year or more.  Be patient, keep the mileage low and your speed slow.
[f3njyx2] (score 2, diepte 1 OP) Appreciate this write up. Thinking of taking a break from basketball just for a little while I strengthen my feet. Signed up for a membership at fixflatfeet.com to get all of the exercises there. Hopefully it goes well. But thanks again for this.
[f3nrpln] (score 2, diepte 1) This is an excellent comment. Thanks for sharing your wisdom and spot-on analogies.
[f3otcif] (score 1, diepte 3) I completely agree with all of this!
[f3m2igg] (score 1, diepte 0) Been over a year since I switched to 6mm heel drop shoes and my lower leg muscles are still destroyed after 6-8 mile runs
[f3mpn5g] (score 1, diepte 2) I'm about 8 1/2 weeks from resting my foot (have ran a little on it, but no regular training and miles like I needed), and it still hurts sometimes. I have an 8 mile race this weekend that I was hoping to do well in, but I haven't been able to train for months. And a 1/2 marathon that I'm bailing on because of my foot. It seriously sucks. My bad form for years never hurt me. Training to quickly, switching up my gait, and doing it on pronated feet was a huuuge mistake that I'm STILL paying for. Lesson learned. I saw a foot doc and she said to go back to regular shoes. I'm hoping to go back to barefoot or barefoot style eventually, but this shit is for the birds.
[f3mmasc] (score 1, diepte 0) You should try, if work allows, to walk with those vapor glove shoes for as long as you can. If you can do it daily, for the whole day, do it. It took me 2 months to get used to walking. Another 3 or 4 on top of that to completely, and naturally, be comfortable in them until I no longer felt comfortable wearing anything else
[f3mn6fw] (score 1, diepte 1 OP) Personally don’t want to get that comfortable lol. Still like to wear other sneakers and basketball shoes. But I am going to wear them whenever I can going out.
[f3n8wfn] (score 1, diepte 1 OP) Thanks for this. I actually signed up for a membership at fixflatfeet.com as it’s cheaper and the guy there has done exercises to strengthen his feet. I’m going to give his foot workouts a try and hopefully I see improvement. Really sick of my feet holding me back.
[f3nzmeh] (score 1, diepte 0) Try correct toes. They have helped my flat feet tremendously.
[f3od5a5] (score 1, diepte 0) This might get buried, but I have flat feet. Yoga was my solution. If your having it in the top of your feet then the motion of sitting on you heels with your feet stretched out behind you works great. If it's the bottoms of your feet then you have tight calves and stretching your calves daily will help. It took about three to four months for me to adapt. Im glad I worked through it though. I actually developed an arch in my feet after about six months. It's kind of a posture thing, but looking at my father and brother makes me glad I did it. They basically walk on their ankles at this point.
[f3odje8] (score 1, diepte 1 OP) Looking into certain workouts to fix both my feet alignment and posture. Definitely going to add in a calf workout. People like you that tell me they’ve gained arches in their feet give me hope I should be good one day. Thanks.
[f3oq3er] (score 1, diepte 0) It took me 2 years of walking with minimal shoes (xeroshoes coalton, and vivobarefoot Gobi 2) before I ran my first 10 km marathon (xeroshoes prio)

It takes TIME for your feet to grow and "relearn". Enjoy the journey patiently.
[f3osfq8] (score 1, diepte 0) Its hard to say how long because no one can know what kind of joint function you currently have.  If your joints are great, but you're just weak, thats one scenario.  If you are strong, but have terrible joint function, thats a different scenario.

I wouldn't worry about time too much, just starting making some improvements and it will work out in time.  The best way to reduce pain is to improve the function.  And the best way to improve function is with a few minutes of effort every day.

Limiting running for a bit is probably a good thing, at least until you can get a handle on how much capacity you have for that type of movement. If for example you have deficiency in your hip, or ankle, you'll just be strengthening within your existing dysfunctional movement.   Also, I would suggest using basketball shoes forever for basketball, if you have strong feet it won't matter what shoes you wear from time to time as long as they are comfortable.

Its much better to evaluate and improve your movement ability separately from whatever activity you're interested in. You can only improve your mechanical workspace by working at the edge of your capacity, and thats not the safest or quickest thing to do while running.

My main suggestion would be to evaluate and improve your hips internal and external rotation. That's where most of your foot strength comes from, along with your ability to dissipate force effectively.  So if your hips can't produce sufficient torque that will be a problem.  The hips can also improve a lot faster than your feet, so you might as well start there so they're ready when your feet are looking for that support later on.

Here's the best hip stuff I know of, it may be tough at first, thats about right.  A couple minutes a day is what you'd be shooting for.  There are lots of variations for these hip CARs (controlled articular rotations) so if this becomes a bit more comfortable look for those:
https://www.instagram.com/p/BxNAhNCB1oL/


Next suggestion would be to start improving the mobility and intrinsic strength of your feet.  As that starts to improve, and if your hips are able to send good force to your feet, thats the combo you're looking for.  I've been collecting a bunch of stuff over here's thats really helped me, maybe you can find something useful too. 

Especially the video at the top, figure out where you are in that progression and try to do a couple minutes a day:
https://www.reddit.com/r/FootFunction/
[f3otos7] (score 1, diepte 1 OP) Will do. Have so many exercises I have found. but I’ll be starting a few first thing in the morning, including hip CARs. Thank you so much. I have lots of work to do.
[f3q1zys] (score 1, diepte 2) It always seemed like a lot to me too at first, but over time I started to realize how much the small daily doses can accomplish - patience is a big virtue here.

Work a couple short sessions into your routine on the daily, and then it can start to happen slowly safely in the background.   

As for all the exercises, I would suggest considering what each may be doing before deciding on it.  Is it something that will only strengthen within limited movements?  Or is it something that increases my movement capacity?  That will be the first thing to change to get out of the existing pattern, adjusting your joints workspace to where it needs to be before making it strong.

As a general reference, I found things feeling a bit different around 3 weeks, and after 3 months started to notice a difference - and since then its been continual for about 3 years and counting.
[f3ot6ku] (score 1, diepte 0) I transitioned in 6 months. It was a constant cycle of running, getting injured, resting, repeat. I bought a bicycle to keep fitness going while I was injured.

Keep in mind, if you dont like limping and being in constant pain you should probably go slower than me.
[f3u1si4] (score 1, diepte 1) That’s baller
(3 reacties met lagere score weggelaten)

=== THREAD y97ovn ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-10-20  SCORE: 22  REACTIES: 36
TITEL: Barefoot every day shoes, but running in “regular” shoes?
POST (source_id=post):
I have been wearing Altra running shoes with no insoles for a about a month now almost every day. I also run about 2 miles every other day or so. I’ve noticed that I just feel and do better with regular running shoes and heel strikes. Does anyone wear zero drop or minimal shoes for every day purpose and then wear “running” shoes for runs? Or should I keep trying to adjust form over time?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[it4amsu] (score 33, diepte 0) Welcome!

[Keep in mind the heel strike is just, potentially, the most obvious symptom of the real problem.](https://www.reddit.com/r/BarefootRunning/comments/879erb/stop_worrying_about_the_heelstrike/)

A lot of people here went minimalist at first to fix injuries that plagued them in padded, supportive running shoes. Over time I found that just avoiding injury is the very lowest bar of expectation. If you're over-striding (as often evidenced by landing on the heel) you're quite literally hitting the brakes with every step. Even if you somehow never get injured doing that you're actively fighting against yourself the entire run. You'll forever find it a major challenge to up the miles or increase pace running like that.

It's all about how you move. Shoes or [no shoes at all](https://www.reddit.com/r/BarefootRunning/comments/cw6fhd/what_shoes_are_best_to_start_transitioning_none/) will dramatically change how you move. This is because what your feet feel directly cues your body how to move. With better movement you go far beyond just injury avoidance: you unlock running cheat codes allowing you to run further and faster than you probably ever thought you could.

If you're getting cushioning just to get rid of the pain you'd otherwise feel hitting your heels hard in minimalist shoes you could be doing yourself a real disservice. If, instead, you figure out how to get your feet under your hips, move them *with* the ground vs fighting *against* the ground it matters less and less what's on or not on your feet.

Think of over-striding and landing on your heels as more like riding a mountain bike with flat or under-inflated tires. You increase your rolling resistance and it's all that much harder to push on the pedals to move forward. Fix the flats, pump them up with high PSI and that bike is now dramatically easier to move.

Over-striding itself is a symptom of keeping your feet on the ground for far too long. It's the biomechanical equivalent of running with fat tires. You stop yourself putting your foot down in front and then your body senses that and pushes hard behind you to make up for it.

Keeping your feet under your hips is like pumping up the tires. You reduce the amount of time your feet spend on the ground, spinning them quick and keeping them flying through the air most of the time. All the traits of better running happen as a result of this such as higher cadence and bent knees. It's also very, very likely you don't land on the heels because your foot is contacting with your lower leg more straight up-and-down vs raked out in front of you.

The long-running and false assumption has been all about mitigating vertical impact. That assumption results in an entire industry producing padded running shoes. [More recent research points to that horizontal axis as far more crucial to manage.](https://www.runnersworld.com/news/a21343715/lower-your-running-injury-risk/)
[it521c1] (score 12, diepte 2) Be really careful about boiling this down to "forefoot running" or any micro focus on just the feet. Read what i said above about symptoms vs root causes. If you're over-striding still but just forcing the forefoot down instead of letting the heel hit you're still slamming on the brakes. The only difference is you're taking that abuse on your forefoot instead of your heel. 

Think full body movement. It's more helpful to visualize like you're barefoot on hot coals or sneaking up on someone. Micromanaging your feet will throw it all out of balance.
[it4ci81] (score 8, diepte 1) Anyone can stretch enough to run and land midfoot....this is like saying no one can get better at anything because you're stuck how you are...
[it4am5z] (score 6, diepte 0) I wear true minimalist shoes in daily life and run with zero-drop, wide toe box cushioned shoes. It works for me. I used to run fully barefoot up to 20km, so I probably run pretty forefoot.
[it512az] (score 6, diepte 1 OP) Thanks for the info! I should have done a better job explaining. I was heel striking when I ran with my previous runners (on,hoka,etc.) and am now focusing on forefoot running. I have noticed a slight pain or soreness on the outer part of my right sole. I’m sure I need to work on my form.
[it49avx] (score 4, diepte 0) I do this because I got nerve pains in my second toe running in proper minimalist shoes. I wear Vivos in work, or out and about. I’ve Trail Gloves for hiking and Altra Escalantes for running.

Edit: typo
[it54x5w] (score 4, diepte 2) Trevise has it exactly right. I'm not a runner but I've put a lot of work into my walking gait. Walking and running gaits operate off the exact same physics, so my beginners walking gait training instructions apply just the same. Here you go and good luck!

My gait training was/is self-taught, with some help from podcasts, the internet, and stuff I learned in massage school. Also, this is advice for anyone not dealing with any health issues that may prohibit such activity. Ok, here are the basics:

1) Land on your FOREFOOT.

2) Keep your stepping foot UNDER your center of mass, or as close to it as you can. Perfection is not the goal here, but be mindful of it (and every other step).

3) Take SMALL STEPS. This will help with #2.

4) CONTROL your steps and CONSCIOUSLY PLACE each step, laying your foot down from forefoot to heel. Don't just let your feet drop to the ground.

5) PUSH back with your back foot instead of pulling yourself forward with your front foot, which happens when you don't keep your feet under your center of mass and you step out in front of it. This will activate the muscle you're actually supposed to be using to propel yourself forward -- your booty (gluteus maximus).

The best cue that I've come up with so far is exaggerated marching. Start by exaggeratingly marching in place. Notice how your feet always land on their balls. You can't heel strike, or even midfoot strike, while marching in place. If you do, you're stomping and not marching. Next, either lean forward slightly or do basic step #5 to start moving forward. Remember to EXAGGERATE. Keep your marching knees high so your brain and body become familiar with the sensation of forefoot striking while moving through space. Slowly make this practice less and less exaggerated until you're walking instead of marching. Literally all the basic steps I mentioned are covered by this cue.
[it4vm1g] (score 3, diepte 1) The padding is likely the reason most ppl learn to heel strike naturally. Other than track athletes with proper coaches probably
[it4a4h4] (score 3, diepte 0) Topo makes Altra shaped shoes with small heel stacks on them. Topo will tell you how tall the heel is so you can buy accordingly.
[it4g2pv] (score 3, diepte 1 OP) I have some Topo hikers and love them! I think the drop is like 3mm
[it4mg8w] (score 3, diepte 3 OP) I believe mine are the trail ventures. The last model from whatever is current. That’s what opened my eyes to wide toe boxes. I have very wide feet and they are a blessing.
[it54d5j] (score 3, diepte 3 OP) Makes sense. I’ve got some vivo barefoots on the way for everyday use and am hoping that just getting used to those will help my feet get that ground feeling down.
[it4u03f] (score 3, diepte 2) I don't know if there are more efficient ways to do it..but when I started cold. Aka before I'd ever started really running consistently what I did is set an arbitrary mile mark of 4 miles and then no matter what I just walk/ran it. It started out with mostly walking, then half and half. Now I'm full running 8ish miles consistently. The consistent 8 miles only really started once I also started zone training.
[it50q2w] (score 3, diepte 1 OP) I’m not. But I was in the past before I switched to zero drop.
[it70zad] (score 2, diepte 4) Keep in mind the sidebar: "No shoes are barefoot." You do yourself a huge disservice conflating any foorwear with unshod. Minimalist shoes are great. I use them, too. I also run unshod and it's a whole different world.
[lfjph0l] (score 2, diepte 6) All terrains. It's a matter of which ones I'm better at and what I can learn from more challenging surfaces that'll help improve my overall running.
[it51xrn] (score 2, diepte 2) I'm having trouble with what you wrote then. 

You said you do and feel better with heel striking. Doing that causes an insane amount of impact on knees typically. 

Maybe the rest of your lower body is underdeveloped or something.
[it542zq] (score 2, diepte 3 OP) I should have been more clear. Heel striking when I wore hokas and shoes like that. I’d say my legs and lower body are well developed from what I can tell. I cycle and hike pretty often but and getting back into running so I may just have shit form. I’ve tried talking to my local running store, but they only carry one pair of zero drops and seem to think it’s fad sadly. So they weren’t much help.
[it55689] (score 2, diepte 5 OP) Tbh the only 2 things are my right outer sole has been pretty sore. Almost feels like my whole foot arch, which is probably exactly what you’re saying, my body slowly adapting. My calves and thighs feel great though, much stronger. And the second thing is my times. I’m running about an 8 minute mile average. Which is a bit slow for me, but I’m not planning on winning a marathon. I’m just curious if people wear barefoots for every day life, then run with a smaller heel drop. I would prefer to stay consistent but it seems like anything 5mm or under isn’t going to destroy my body. I live in Alaska so I just want to make a decision on some new winter running shoes.
[it57rwo] (score 2, diepte 6) Oh yeah what you're talking about is exactly what I typically deal with. I think it's important to continue to run barefoot because it makes your core in our body much stronger than running with shoes. And I think everybody can adapt to whatever. Think about people in Kenya who basically run barefoot and run marathons. That said if you're running a shitload some shoes aren't a bad idea. You may want to mix.. because I think the cushion is helpful with all the pivoting and shit like that.  
 I think you'll find a workable balance in time
[it5k2bp] (score 2, diepte 0) If you enjoy your runs, and you're uninjured, why change? Keep doing what you're doing.
[it46bhf] (score 1, diepte 0) I would suggest trying the Altra’s with the sole in them.   No reason to add heel drop and take away toe room
[it4m9zq] (score 1, diepte 1 OP) Currently running in the Escalantes 1.0 I think. I love them tbh. I live in Alaska so I’m eyeing the Lone Peaks but have heard durability isn’t the best.
[it4gz91] (score 1, diepte 2) I’m looking at their Ultraventure Pro with 5mm stack. There are some days where I want a more forward leaning stance.
[it7lr18] (score 1, diepte 1) Which shoes do you run in? I also wear true minimalist shoes every day but want to give a long distance running a try and would think a cushioned shoe would a bit better for that rather than my barefoot/minimalist 1 to 2 km jaunts.
[it7v19x] (score 1, diepte 2) If you progress slowly you could probably do it in minimalist shoes. One does not exclude the other.

I've probably around 2000 and 3500km on 2 pairs of topo athletic st-3s.
[it4e8wu] (score 1, diepte 1) I totally agree.  I would suggest Wildings shoes because they flex with your foot perfectly, without the insole it becomes a super minimal stack height.
[lfhj5u0] (score 1, diepte 5) What terrain are you able to run completely bare feet in? Cheers just doing some research. Hope the last two years have been good to you.
[it4cbjc] (score 1, diepte 0) Did you ever change your form so your feet land below your hips as opposed to in front of your hips?
[it4m4c5] (score 1, diepte 1 OP) I do focus on form and can feel a huge difference tbh. My mid foot does get sore so I may just try staying around the 1 mile mark for a week or so.
[it4d8ak] (score 1, diepte 0) I run in Hoka shoes because the heel drop is really minimal on most of the shoes.  My method is to just land on my midfoot or forefoot when running.  I dislike Altra shoes, I ran and hiked in them for years but I don't like the durability of them.  The upper seems to wear out and then starts causing hot spots and giving less support on my foot.  Hoka or maybe Scarpa Spin Ultras are worth a look.   I wouldn't recommend heel striking the whole time during your runs.
[it4m0t1] (score 1, diepte 1 OP) That’s good to know. I have hoka boots that I love tbh. And they are fairly wide toe boxes from what I’ve noticed. Just don’t know if anyone has negative effects from having zero drop to a drop heel on longer runs.
[it4z29d] (score 1, diepte 1) Hey forgive me if this is stupid but what are the hotspot in this context? Like an area of the foot that becomes like overheated because too much force is being generated in that one area?
[it5nj8q] (score 1, diepte 1 OP) Great question. Kind of what I’m asking. Just seeing if anyone has experienced adverse effects by switching back and forth. I see some people claim knee pain when using heel drop shoes after regular use of zero drop / minimal shoes.
[it77r02] (score 1, diepte 0) Is heel striking not the natural way to walk?
[lbar10h] (score 1, diepte 0) I wear Hykes Pinnacle for my weekend runs and love them.
[it4y1iq] (score 0, diepte 0) Why the fuck are you heel striking?
[it54k3t] (score 0, diepte 4) So what's your problem then in what way do you feel worse now? I recently started working out in barefoot shoes. I had worked out actually barefoot running hills and sprints and running for distance previously. But it's been getting colder so I haven't done that in a couple months and my feet got weaker even though I've maintained my activity level. 

Anyway I've been pushing sled and squatting and using Jacob's ladder and using StairMaster and running around the basketball court in whitins. Theyre Amazon barefoot shoes.  Basically introductory level barefoot shoes. They cost like $43. 

My feet have been getting pretty sore but I can tell they're getting stronger. I've just been trying to kind of pay attention to them and not over exert them and avoid injury and slowly progress my capability and strength. Trying to build up endurance.  

It takes time for your body to get adjusted to new things. Barefoot shoes and working out barefoot make your feet and by extension your lower body a lot stronger. 

Sorry if this is too much or companium of random information I'm just trying to help figure out where your problems lie so I can help talk you through improving them.
[it45nti] (score -7, diepte 0) I’m no barefoot runner expert, but most of the PT experts I’ve listened to recommend that if you are a heel striker, you need padding to keep your knees from getting too much shock. Some people are just anatomically designed to heel strike more. 

If you can change your gait more forefoot, great, then you can reduce padding. If that doesn’t work for you, stick with padding so you don’t destroy your knees. 

Source: https://open.spotify.com/episode/5MQ4EQau0kFHN6nZDZDAxk?si=QcrnJDB8RbKGNrH5N-Qs4A

=== THREAD 124s8xg ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-03-28  SCORE: 3  REACTIES: 36
TITEL: Zero-drop wide toebox WITH CUSHIONING
POST (source_id=post):
Hi crowd,

&amp;#x200B;

I posted earlier about trying to find a way to accommodate my Morton's neuroma. It looks like adding insoles doesn't do much for me and my foot only feels comfortable in shoes with proper cushioning. However, zero-drop and wide toebox feel great and I would like to continue using shoes with these features.

&amp;#x200B;

Do you have personal experience with wearing shoes that are similar to minimalist ones but with more cushioning? I found a couple of brands like Lems or Barebarics but not all of their websites mention the sole thickness on particular models, so I would like to hear about your experiences.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[je0l91k] (score 25, diepte 0) Altra makes the widest range of cushioned, zero drop, wide toe box shoes.
[je1j0zk] (score 5, diepte 2) That’s the answer there, they have different cushioning levels amongst their range but they are all zero drop, wide toe box shoes.
[je0loue] (score 5, diepte 0) A good measurement to look at is "stack height". Altra makes various versions but are considered larger stack heights than other brands like Xerox which can be a big adjustment.   


The Lone Peak series (6) by Altra is cushioned running shoe for all conditions I find as my go to unless its warm and sunny.
[je15gln] (score 5, diepte 2) They use the term “balance cushion”, because they don’t see themselves a barefoot shoe and don’t want some of the negative connotations associated with “zero drop” injuries when because go from regular shoes to them, but ALL of their shoes are zero drop. Some, like the really cushions Olympus and via have toe rockers in the front 25% of shoe. “Zero drop” measures from center of calcanous to metatarsal head, so at about 25% and 75% the length of the shoe. They taper the front 25% to allow for forward progression once you leave mid-stance. 

The lone peak, superior, solstice, and old escalante are by far the most flexible and “lower” stack shoes
[je1u8za] (score 4, diepte 2) I am almost certain every shoe altra make is zero drop
[je0vsct] (score 3, diepte 1 OP) Thank you, I'll check them out
[je1f17z] (score 3, diepte 4) I have a mild bunion that might be causing issues but I have numbness in my foot a lot so I think it plantar fasciitis. No one cares to diagnose when I’m holistic a refuse to take their meds. My forefoot is painful wether I exercise or not. But it’s all lessoned with my foot exercises and being out of any shoes with a heal raise, cushion, and fixing how I walked. I have/had weak arches. I’m mindful of how I walk and noticed things are lessoned. Including what I thought was sciatica. Which is what I was diagnosed with. My lower back pain isn’t as bad, I have herniated disks. And my hip pain has lessoned due to the exercises targeting hip, legs, ankles, feet. I treat everything as the whole body needs work. So my daily routines deals with everything. But actual pain is pretty much gone. I might have aching but that’s not too much an issue.
[je1ory6] (score 2, diepte 3 OP) thanks for confirming, I wasn't quite sure they are zero drop as it isn't mentioned, and the sole thickness looks different to me (although I suspect the way the sole looks from the outside doesn't necessarily coincide with its thickness inside?)
[je1qn8z] (score 2, diepte 5 OP) so if there's only one number for stacked height, does that mean that the shoe is zero drop? otherwise there would be 2 numbers, or am I not getting it at all?
[je1wrv3] (score 2, diepte 6) ALL Altra shoes are zero drop
[je0wc6u] (score 2, diepte 1 OP) I just got a pair of Whitens, actually. You are correct, they do feel more cushioned than my Belenkas, but my foot still isnt happy. I feel the most comfortable in my house slides, and I just tried my old hiking shoes today and they feel good too - I don't feel any discomfort. Whereas my metatarsals have been killing in minimalist shoes lately...
[je498of] (score 2, diepte 3 OP) Good to hear. I actually started from toe stretchers and then added minimalist shoes. But lately my right foor with neuroma got worse, and I noticed that I feel ok at home in slides, but basically can't walk outdooes in minimalist shoes... I put on my old hiking boots jesterday and I feel fine... It must be the lack of cushioning that aggravates my foot
[je0twtg] (score 2, diepte 0) Altra is the common answer, a lot of their newer models aren’t as wide, but they list the last type (and stack height). Anything in the original fit or that comes in wide would work. Torrins come in a wide and have plenty of padding.
[je3volu] (score 2, diepte 0) I have a lot of zero drop shoes. Altra Escalante are my absolute favourite, they are like walking on a cloud. Just heaven! I walk/run 50km + a week on hard surfaces and have no pain in my feet/legs etc. I like Vivo for outdoor hiking on grass, up rocky hills to really train my feet and legs plus I like the foot feel on these. If you need cushioning avoid Vivo.
[je4p3el] (score 2, diepte 1 OP) Thank you! I'll check them out too
[l1x40ne] (score 2, diepte 3) You don't really notice that up-curve much since the zero drop shifts your centre of gravity back and puts more weight on your heels when walking.  It's a function of the sole flexion which my podiatrist didn't care for.  The Terraventures have stiffer soles but less padding, so I tend to wear the Phantom 3s more.  Perhaps I need to put an insert in the Terraventures for more cushion then they'd be spot on.
[jty1au4] (score 2, diepte 0) I happened to get a pair of the suede lems from a co worker since the size didn't fit them and I've never put a shoe that actually didn't pinch my pinky toes. The front of the shoe has some cushioning. I like it maybe you will too!  I'm not a fan of feeling every rock or stick i step on lol. Let me know what you end up going with! I like having a few pairs of shoes and have been wanting to try an altra. I will be getting a non suede lems and one boot for winter to try.
[l6t0kfk] (score 2, diepte 0) I have multiple pairs of Lems sneakers and boots. Love all of then! Gives a bit of cushioning underfoot will still maintaining the wide toe box and zero drop. A great shoe for people transitioning into the barefoot world or those who just like to have a bit of cushioning without buying regular restrictive shoes
[je1pdlp] (score 1, diepte 4) On the specs for each shoe type on their website they list the stack height of the cushion. Should be easy to compare between them hopefully
[mfofvw7] (score 1, diepte 7) Not anymore
[l6hizyn] (score 1, diepte 1) i Heard ALtas went to shit recently, try topo athletic
[l6hll0h] (score 1, diepte 2) I have some I’ve been running in a couple times per week with no issues.
[l6u2gn8] (score 1, diepte 2) Just got a pair they’re good still, order from their website they send it straight from Italy.
[l8oz3u9] (score 1, diepte 2) Topo sneakers are great! But not zero-drop, unless they've changed.
[lta2w8l] (score 1, diepte 2) My last pair of atlas have fallen apart after 6 months of random wear. Holes on the top, not by toes but on both shoes in the same spot. The side stitching is literally falling apart. Tread is still good, but definitely worth $140. The company didn't respond to any of my outreaches either.
[luzaw2v] (score 1, diepte 3) Mine started to fall apart within days…did less then 10 miles in them
[luzataa] (score 1, diepte 2) This is super late, but in my experience the quality of Altra’s have gone down since they were purchased. However Topo has minimal zero drop options. I only saw two for the road choices :(
[mq6zjd2] (score 1, diepte 2) Mine gave me so many blisters within just a few hours.
[l8oz0cx] (score 1, diepte 1) However, the materials quality can vary (especially in the waterproof models), many of the shoes are difficult to lace up/take off, and honestly they're pretty ugly. I have two pair. Wish to high heaven someone would make cool-looking, non-sneakers in the Altra vein. I also don't find that the Altras hold up as long as they should for the price.
[m02wb20] (score 1, diepte 1) Are there any cheaper alternatives to altras? like something from aliexpress but with a wide toebox, zero drop, and some cushion
[m03p9p9] (score 1, diepte 2) Maybe Topo Athletics? Not sure.
[je0lltp] (score 1, diepte 0) Whitens off of Amazon have a lot of cushion but their soles are like 5mm thick. Their wides have a good size toe box.
[je0zzqd] (score 1, diepte 2) You might have got to do massages, twice, three times a day if you can. They need so much love. Stretching seems to help a lot and I don’t have much foot pain. I’ve only been wearing them for about a month. Haven’t wore anything else but zerodrop with soles 8mm  or less since I started. A slant bored should help. 

I noticed that I use to slam my foot down, I’ve been mindful of how I’m stepping and walking now. It seems to be helping avoid pain.
[je18e6j] (score 1, diepte 3 OP) I do massages and stretches, but they don't help the foot with the neuroma. Do you have it too or do you mean that you don't have issuers transitioning?
[je62olx] (score 1, diepte 5 OP) I see. Yeah, I myself never liked heels but I only recently realized that a lot of sneakers that I wore actually had raised heels. When I transitioned to minimalistic shoes, my soles stopped feeling so tired in the evening and became less painful when stretching. I'm loving zero drop, but the lack of cushioning turned out to aggravate my condition, unfortunately. So I'm really hopeful now I can find some altras that will solve this for me
[l7a6hjy] (score 1, diepte 4) You really don't want no cushion with the neuroma.

I have it.  The non cushioned soles make it so much worse.

People without a pathology can say what they want about shoes and bless their hearts but not for this.

If someone massages the area with the neuroma, that is a terrible idea.

Rocker bottoms sometimes help and wide toe box shoes.

Also try Ooofos OOah slide.  Nor for running obviously but they help when I can't wear anything else

Also Topo Revive slipper shoe
[l7f51vo] (score 1, diepte 5 OP) Thanks for your reply. I'll check these brand about, although I think I'd need something more like sandals and not exactly slippers... By the way, why is massage a bad idea?

And yes, by now I realised that I can't wear shoes with no cushion, so I'm sticking to altras for now
[je3w3w2] (score 1, diepte 2) Once I started wearing correct toes daily barefoot and in my Altras out running I noticed a huge improvement with foot and knee pain. I'm 8 mths on with barefoot running too and wearing correct toes really made the biggest difference for me.
[je4aw9t] (score 1, diepte 4) Sounds like it! I don’t think that all adults bodies can work with minimalist shoes. Especially if we have old injuries that flare up. Give the Altras a try, you’ll enjoy the cloud like feeling I’m sure and so will your feet 🥰
[je62qd5] (score 1, diepte 5 OP) Thank you! I very much hope so
[je0vu4n] (score 1, diepte 1 OP) Thanks, it sounds like what I'm looking for
[je0ylbw] (score 1, diepte 1 OP) I just checked them out. They do look nice, but Altra website doesn't say whether they are zero drop, and to me the sole looks slimmer at the front, but I'm not sure it necessary means they have a raised heel. Stack height is 25mm, so that looks great already tho
[je623ae] (score 1, diepte 3 OP) thank you, this is very helpful. I'm looking at different models of altra now and it's so confusing. You seem to be knowledgeable about their models. Maybe you could recommend some models for road running and walking with occasional trail running? I'm also not sure how high of a cushion to choose.  

&amp;#x200B;

After belenkas started hurting my feet, I want something higher, but Olympus looks like it has real platform, so that's probably not what I need. Their models with light cushioning have a 21mm stack height, which is already x4 than my current minimalist shoes, but I don't know if that would be enough or if I should look at high and max cushioning. Torin 6 is on sale in my size, and it looks like something versatile, so leaning toward it. Do you think my logic checked out here?
[k6tmxl2] (score 1, diepte 1) Oddly, these "look" the least cushiony compared to the others..
[je0x0ak] (score 1, diepte 1 OP) Actually, I'm not sure I need them very wide as my foot is qute narrow naturally, so as long as don't have pointy noses like most sports shoes, they should fit me well
[je0uxwx] (score 1, diepte 0) Pretty sure Lems mentions stack height for every model. Lems and Xero shoes have similar stack height of  8-10mm.

Altras and Topo Athletic have stack height of 20-30mm; probably what you're looking for.
[je0x3w3] (score 1, diepte 1 OP) Thanks, I'll have a look at them
[je0y41g] (score 1, diepte 0) Altra Olympus is also wide and cushioned
[kukelll] (score 1, diepte 1) I have bunions and love Altra via Olympus
[je14ieo] (score 1, diepte 0) Bär, topo athletics, newton shoes
[kx4de1o] (score 1, diepte 1) I'd love to try one from Bär but yikes! Are they really worth the price?
[kx72fbp] (score 1, diepte 2) They are well built. I own the treviso and the bergkomfort 2.0. They have good soles, that are kind of hard but still flexible. I think they both have a somewhat stiff plate /element in the posterior sole part. I found that a little irritating in the beginning. I think the leather on my treviso stretched a little with wear and now they dont fit as snug anymore. I think they are best for people with median or high arches. The Treviso is very comfortable but not super secure /technical in my opinion. The bergkomfort 2.0 is more of a technical boot. However in general I think  the brand somewhat katers to older rich people, so its not like the highest sports mountain performance boot or whatever. Its a solid hiking boot or propably workboot. And its not exactly barefoot but still foot friendly I would say. But for example it doesnt have a membrane and In my experience the treviso leaks rather fast and the bergkomfort also does after not that much time. So there are pros and cons. Craftsmanship is very high I would say. I think most of their models can be resoled, Im not sure if any cobbler can do it but definitely if you send them in. Bär also owns joe nimble. I own their wandertoes 1.0 and its well made. The sole is a little stiff and hard but not neccessarily in a bad way. I think they are currently producing a similiar one. In the end only you can decide if its worth it, they are good, but theres no guarantee they will be the perfect boot for you, shopping for the perfect shoe is always a luxury activity and you will always pay a premium because its a niche market and premium brand. If you have further questions, ask away! 

If youre in Europe: Im selling a Bergkomfort womens in 41 I believe(picked it up online for cheap) I think I would like a hundred for it.
[je1khwe] (score 1, diepte 0) Altra is probably your best bet.
[je28ynt] (score 1, diepte 0) A paidnod uncivilized sneaker from knees over toes guy
[je2z4o1] (score 1, diepte 0) Altra Via Olympus. I got my gf to try them, she hates low stack height/ground feel, but I wanted to get her into something otherwise healthier for her feet, she loves them and says they're like walking on clouds, most comfortable shoes she's ever had. JSYK they run small, she ended up needing a full size higher than what the site indicated based on her measurements. The shop we ended up getting them in said they run small too.
[je490n9] (score 1, diepte 1 OP) Thanks! Good to know. I'm looking at Altra, they seem nice
[je4h0vv] (score 1, diepte 0) I agree with the Altra answer. And Topo.

Have a look at Northern Runner website - they sell a lot of wide-toebox models and you can filter the searches by width/height etc:

[https://www.northernrunner.com/](https://www.northernrunner.com/)
[l1bu5gd] (score 1, diepte 1) +1 for Topo.  I'm dealing with sesamoiditis and the Topo Phantom 3 and Terraventure boots have really helped.  Phantom 3 is also zero drop and has decent cushioning but more sole flexion.  Terraventure is also zero drop but with less cushioning and less sole flexion.
[l1wyufi] (score 1, diepte 2) What puts me off about the Phantom 3 is the extreme up curve at the toes. I wish they were flat!
[lq07j5v] (score 1, diepte 2) its not zero drop?
[jugv8yc] (score 1, diepte 1 OP) I ended up buying Altra Torin 6 and I'm very happy with them. The cushioning is amazing and my neuroma never felt better. The only thing I can complain about is that although they look breatheble, they aren't. When temperature gets above 20 C, they are really hot to wear.

I'm thinking what kind of boots to buy for winter as Altra doesn't make winter shoes. Would you recommend Lems and if so, which model?
[ky1081d] (score 1, diepte 0) I have morton's neuroma as well and I am very active. Run (\~40km) 3-4  times a week, and weight train 3,4 times a week. 

Here are the top 2 things that helped me

\- Wearing toe separators

\- Wide toe box shoes (Altra for running, vivobarefoot for gym)

The trick for the toe separator is to find one that does not hurt, and easy to wear with most wide toe box shoes.

Try this brand, they are pricey but they work.

https://correcttoes.com/

Recently, I came across knock off version on amazon for fraction of the price. Silicone quality is a little worse but works 100%

&#x200B;

If you are planning on running, you can also get to esocks as well and wear toe separators with it
[l08wkhn] (score 1, diepte 1) which altras do you use?
[lknlllb] (score 1, diepte 2) I use olympus for long runs and vanish for my tempo runs
[l3bz2an] (score 1, diepte 1) The Vivos don’t hurt your Morton’s Neuroma? I like the Altras for the cushion but I’m scared to commit to the less cushioned (like Vivos). Any thoughts?
[lknld73] (score 1, diepte 2) I never ran with Vivos so I would not know. I run with Altras with lots of cushioning for running. I run on concrete so I personally would recommend vivos or any barefoot for running. I always experience bone bruising when I apply impact on hard surfaces including plyometrics etc. I weigh about 200lbs for reference
[lo5v60q] (score 1, diepte 1) Thank you very much. Can you tell me please is this the knock of version ? Brand: Relax Tony Anatomical Toe Separators
[lopeqwu] (score 1, diepte 2) I dont think thats it.

[Brand: Golbylicc](https://www.amazon.ca/Golbylicc/b/ref=bl_dp_s_web_107718966011?ie=UTF8&node=107718966011&field-lbr_brands_browse-bin=Golbylicc) 

[https://www.amazon.ca/s?k=Golbylicc](https://www.amazon.ca/s?k=Golbylicc)

If you type correct toes to the search bar, it displays it for me. FYI, this is amazon canada
[p6t4ssl] (score 1, diepte 1) That's insane you're paying that much money for toe separators. Just get unbranded version for less than a euro
[l1zgrja] (score 1, diepte 0) Recommend Topo- ST5. 0 drop, 14mm cushion https://www.topoathletic.com/womens-st-5?quantity=1&color=63
[nhvjqvi] (score 1, diepte 0) I am looking for something that I can wear casually or for dressup that will support my Morton's Neuroma. There doesn't seem to be anything out there. I am not looking for heels.
[nhy4bv7] (score 1, diepte 1 OP) I've ended up getting altras and very happy with them. I'm on my third pair now. Recommend
[oxsxygb] (score 1, diepte 1) Try whitins off Amazon. They have Mary Jane's and cute ballet flats that I wear for dressier occasions.

Here is a link for them
https://a.co/d/0deraJfx
[nzar04x] (score 1, diepte 0) Did you find a shoe you liked?  I also have a Morton’s neuroma, so looking for what you asked for.  The problem, I have had two pairs of Altras and don’t care for either one.  Any recommendations besides Altras?
(1 reacties met lagere score weggelaten)

