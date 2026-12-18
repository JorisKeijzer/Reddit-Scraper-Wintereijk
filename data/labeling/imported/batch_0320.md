# Label-batch batch_0320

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
Schrijf het resultaat naar `batch_0320.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 4gys4l, 1aut6v8, 85u46f, xk2eff).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 4gys4l ===
SUBREDDIT: r/Fitness
DATUM: 2016-04-29  SCORE: 12  REACTIES: 39
TITEL: Anyone here suffer from flat feet? How does it affect your lifts?
POST (source_id=post):
I have really severe flat foot (last podiatrist said it might be a collapsed ankle), and I feel like it really affects my balance. It seems to be particularly noticeable during squats and dead lifts. I was wondering if anyone here has similar experiences?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d2lybwq] (score 13, diepte 0) In my experience, there hasn't been any effect. My feet are flat (zero arch, my feet look like bricks), but I haven't had any problems squatting or deadlifting (355 and 405 lbs). I also don't wear insoles.
[d2m8oh6] (score 5, diepte 0) theoretically it should put you at an advantage as you'll have more surface area to transfer force between your body and the floor. fuck squat shoes. you've got built in squat shoes.
[d2m1pks] (score 2, diepte 1) I have flat feet as well. That combined with weak hip muscles led to my getting injured on squats.

While small plates or other heel-raising objects help, I think it's hard to keep your feet stable on the plates, and other objects (like a 2x4) seem to put your feet in slightly the wrong position. I would actually suggest getting weightlifting shoes. That combines the hard, flat sole of the Converse with the heel raise of the plate. They've helped me immensely.

The other thing is that flat feet seem to promote knees caving in on squats, which you absolutely want to avoid. So focus on driving your knees out.
[d2m2tur] (score 2, diepte 1) Same hear, just with less weight than you haha I'm still weak. I just wear insoles in my shoes when I lift and it doesn't really hurt or hinder me. (255 squat and 305 DL).
[d2m16ee] (score 2, diepte 0) my feet are really flat and I've found no problems with lifting. I wear squat shoes with a raised heel and then I do deadlifts barefoot.
[d2mkw0z] (score 2, diepte 1) And collapsed ankles that keep your skeleton from properly stacking, and puts more strain your knee tendons.

Theoretically it affects a lot more than just your feet. And in practice, not just theory.
[d2lxbqf] (score 1, diepte 1 OP) I do wear custom made insoles, but I can't seem to put my weight on my heels whenever I do squats and deadlifts. Is this the same for you? Also, have you tried not wearing any shoes while you lift?
[d2lxje9] (score 1, diepte 2) Yeah I've tried not wear shoes before, but I've found the converses are nicer... I'll give it another go next leg day and let you know which I prefer.
[d2lxlpe] (score 1, diepte 3 OP) did you have a link of what converses you're talking about?
[d2lxnq5] (score 1, diepte 4) http://www.office.co.uk/view/product/office_catalog/5,21/2411010837
[d2lxqhy] (score 1, diepte 5 OP) oh I have something similar. So you keep the insoles flat? Or do you put extra support in your shoes?
[d2lxw0x] (score 1, diepte 6) No, I don't wear my insoles when I squat.
[d2lzz2n] (score 1, diepte 5) or get the shoes i use, which are amazing and have a flat sole aswell

http://global.reebok.com/3478.html

love them, best gym shoes i ever bought, hard to find good gym shoes for my huge feet (size 50 eu, 16 us)
[d2m6eq9] (score 1, diepte 2) When you squat lift up only your toes, it should help put your weight on your heels.
[d2m54mt] (score 1, diepte 1) If you think having flat feet means you "won't have a particular strong squat" that is just a straight up lie.
[d2lx1lp] (score 1, diepte 0) Both of my feet are flat and always have been. I can't compare it to anything as I've never known anything different but I can see having one flat foot causing balance issues.
[d2mjck2] (score 1, diepte 1) I also have had absolutely no arch my whole life and it caused me tons of knee pain. Last year I saw a foot doctor and got orthodic inserts, have you considered this?

Or does it not bother you at all?
[d2mmj2j] (score 1, diepte 2) I have no complaints. I got fitted with some inserts when I was about 13 (18 now), but I didn't feel like they helped at all.
[d2mnz8n] (score 1, diepte 3) I see. Well I only asked in case you had pain from it. The regular in store inserts never helped me. It was once I got a prescribed orthodic that they molded that the pain stopped.
[d2mq4b1] (score 1, diepte 1) I hope you don't mean running shoes for squatting. Running shoes are terrible for squats.
[d2n01oe] (score 1, diepte 2) Eh, i find they work fine for me.
[d2nijuq] (score 1, diepte 3) For sure. I don't know what your numbers are but as you get higher your limitation will be running shoes.
[d2ntdrk] (score 1, diepte 4) Maybe, and ill definitely keep an eye on it. But I've tried squats and DLs is converse and bare foot, and hated it. I feel a lot more comfortable with arch support. I dont find my feet slide forwards either, i can keep the weight over heel-mid foot.

Currently ive had a hip injury and havent been able to do legs for nearly 5 months (been doing super light for 2 weeks now, fuck yeah!). Before that, my squats were 4 sets: 100x8, 110x6, 110x5, 100x6. Kg not lbs

Most people i know squat in running shoes, like my mates squatting 160-180 for reps, so im just not convinced they are a significant problem
[d2m2e2h] (score 1, diepte 0) Have flat feer as well. My physio told me just this week that it may take as long as a year but it is curable. She told me to do standing heel raises while actively creating an arc in your foot. The ball of your feet has to stay on the floor. I do it now with dumbbells in both hands and I feel them on the underside of the the feet (as it is supposed to work the quadratus muscle). Good luc
[d2m2sbd] (score 1, diepte 0) Get some insoles that won't compress. Flat feet will rotating you ankle inward and make it easier to have knee valgus. Good insoles will put your foot in the correct position, help keep everything else in line. [Here's](https://www.instagram.com/p/BC1B5Ztsr-2) my buddy squatting 820 at his last meet, while wearing insoles.
[d2m4bwz] (score 1, diepte 0) Yup, flat footed my whole life.  Recently started wearing insoles that I wear every time I wear shoes.  I've noticed that deadlifting barefoot is easier than with shoes for me personally.

The flat feet has mostly affected my running than lifting.  My heel and bottom of my feet are always the first to give out so I'm taking a break from running until the insoles make a noticeable difference.
[d2m5h33] (score 1, diepte 0) I'd recommend weight lifting shoes for squats.
[d2m7q9s] (score 1, diepte 0) Collapsed arches. Deadlift in converse with insoles in. Sometimes get sore feet.
[d2m9656] (score 1, diepte 0) I have flat feet (no arch whatsoever) and tbh It's given me some pain when squatting.

I'm a big fan of AthleanX, and the guy that runs that channel has flat feet. He has a couple good videos on how flat feet fuck up your alignment, and how can you can compensate.

https://www.youtube.com/watch?v=U2BFeod_JMk

Doing some of these exercises has definitely helped. I also roll my foot with a tennis ball.
[d2mc0ap] (score 1, diepte 0) Nope no problems here. Must be your form or something.
[d2mc2q7] (score 1, diepte 0) No issues here.
[d2mdau5] (score 1, diepte 0) I have very flat feet and they haven't impacted my squats and deadlifts at least so far. I've progressed from not squatting to a 305 lb squat and a 335 deadlift to a 405 deadlift over the last 8 months. On the other hand, I can't pistol squat at all.
[d2mgwph] (score 1, diepte 0) I have extremely flat feet and it doesn't seem to affect my lifting. But I've never lifted with arched feet so who knows
[d2mi8hl] (score 1, diepte 0) It doesn't necessarily "affect" my lifts, but I always have sore feet, especially since I'm close to 300 on squats in my 5x5.
[d2mik9h] (score 1, diepte 0) Both of my feet are flat, but one pronates worse than the other. This causes my knee of that leg to take a different path while squatting than the other leg. It's REALLY annoying. My "good" leg will forever be the stronger and bigger stilt of the two. I can't really progress squat wise with any weight over 225 or my stronger leg will take over. Single leg work 4 lyfe
[d2ml6lt] (score 1, diepte 0) You're falling in to a trap here with your belief that flat feet are just something you have that will always be with you. Are you missing any muscles down there? Bones? Tendons? Nope. Your muscles just aren't firing right. Don't let people tell you you can't fix that. If you have anything else weak, do you just think, "Oh darn, my biceps are weak, so they'll always be weak, so there's no point in trying to fix them." Nope. You work them to fix them.

Here's one example of something that can help, there's plenty more out there if you look. Not as much as you would think, though. So many people, doctors and physios included, think this is some chronic condition that can never be resolved, so few people really explore what's actually wrong.

https://www.youtube.com/watch?v=NgJ4zdvX4qk

Do these a few reps at a time, a few sets a day, and do them hard. If you're like me, the harder you push out the more you'll feel the little muscles on the bottom of your feet tense up and even cramp. That's a sign they are working when they haven't before. Eventually your ankles will feel sore, too. And then you may start noticing that your feet point more forward when you walk, and that you stand with a slight arch rather than no arch.

Also, you can force your feet into an arch when you squat. Push out, but also sort of twist...  It's hard to explain, but it helps.
[d2mpk7x] (score 1, diepte 0) I have pretty flat feet. Never had an effect of lifting... Fortunately had strong natural lower body lifting numbers.
[d8yfcoi] (score 1, diepte 0) hello there i have flat feet too(flexible to be more precise) all my life ,starting since 2013 gradually i took to running in minimalist shoes .currently this is what i can do running 8 km in 36-38 mins ,12 rounds of all out 100 mt. sprints(irun in merrel trail glove 3 minimalist shoes) twice a week .i am 73-75 kg deadlift 160 kg squat 120 kg barefoot .also after doing a wet footprint test my left foot shows arch while my right foot if i press it down more forcefully i get a flat foot ,whereas if i keep weight on the outsides of foot i get an arch .also during running and deadlift i get no pain in any part of my body except soreness in back and hamstrings  after squat and deadlift which goes away 2-3 days .i've also been tod that during barefoot deadlift and squat my feet does not collapse inward ,it's stable .i am working to increase my deadlift and squat .well all i can say is unless it's a rigid flat foot it can be cured only question is the time depending on the severity of flatness
[d2lx1j2] (score 0, diepte 0) Hi there,

I have terrible flat feet and yes my squats are most definitely affected by them. Here's so much advice I can give you that have helped me:

* Purchase some high-top converse - The flat sole really helps when lifting.
* During day to day life, make sure you are wearing strong, study insoles to help strengthen the arch in your foot.
*  Try putting a small weight plate (like 2.5/5kg) under the heels of your feet when your squat. 

Either way, with flat feet you're never going to have a particularly strong squat, however I have found that my Deadlift is a lot, lot stronger than my other major lifts, maybe there's a connection?
[d2lz95n] (score 0, diepte 0) I don't have a severely flat foot, but I do require orthotics. I personally use normal running shoes with orthotics - they don't fit well in most of my other shoes. I find the additional arch support helps keep my knee more stable, and is thus preferable to a flat sole/barefoot.

=== THREAD 1aut6v8 ===
SUBREDDIT: r/skeptic
DATUM: 2024-02-19  SCORE: 393  REACTIES: 39
TITEL: Tucker Carlson vs. the Evidence of Russians Voting with their Feet
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kr62304] (score 100, diepte 0) In any contest between Tucker Carlson and evidence, Carlson will lose by any forensic measure, but evidence will get shit all over it.
[kr63vuh] (score 70, diepte 0) I am in favor of forming a community in Russia that we will call Tuckerville, and all the conservatives that are so sure that Russia is better can move there to join Trump,, who will have to flee there after his multiple convictions.
[kr65vtx] (score 41, diepte 0) Tucker Carlson should be fired. From a cannon, into the Sun
[kr6f57p] (score 26, diepte 1) Firing someone into the sun is quite challenging, because you need a lot of delta-V to offset the Earth's orbital velocity - vastly more than is required to get to the Moon.  [https://deltavmap.github.io/](https://deltavmap.github.io/)  

In this case it's probably worth it though. 😈
[kr69wr8] (score 25, diepte 0) I assume Tucker is lying by default. I also don't listen to him at all.
[kr62io2] (score 23, diepte 0) I really wish the CIA hired him all those years ago and stuck him in some musty basement office.
[kr6al3u] (score 19, diepte 0) The land that would become the United States did Europe the favor of absorbing all of its far-right religious fanatics in colonial times.

I think it’s only fair that Russia do the same for us now.
[kr6eg1k] (score 13, diepte 1) What did the sun do to deserve that?
[kr8iz8b] (score 11, diepte 1) They actually either did build or planned to build a little America or whatever for MAGA people who wanted to move to Russia:

https://www.themoscowtimes.com/all/81101?amp=1
[kr6cp79] (score 11, diepte 0) TUCKER CARLSON ON RUPERT MURDOCH IN 2010 RADIO SEGMENT: “I’M 100 PERCENT HIS BITCH” (https://theintercept.com/2019/03/12/tucker-carlson-tapes-rupert-murdoch/) 

Murdock to Putin seems like a natural progression. 

[YouTube -- Why Tucker Carlson pretends to hate elites
](https://www.youtube.com/watch?v=RNineSEoxjQ)

**False Consciousness:** False consciousness is a form of social control that enforces the power of oppressors over the oppressed. It is a powerful oppressive force because it lends individual subjectivity to misunderstanding and accepting social oppression. 

>Tucker is Sociopath 

Sociopathy, also known as antisocial personality disorder (ASPD), is a mental health condition that involves a pattern of antisocial behaviors  and attitudes. These behaviors include:

* Lack of empathy
* Manipulation
* Deceit
* Aggression
* Impulsive behavior
* Lying for personal gain
* Not learning from mistakes or punishment
* Tendency toward physical violence  and fights

Tucker may have not actually physically committed violence himself, but supporting Putin I get the impression he would support violence to those who don't agree with him, if given the opportunity.
[kr6xbn4] (score 9, diepte 2) It gave me a melanoma a couple years ago.

I did get a bitchin' scar, though.
[kr6wyvn] (score 9, diepte 2) Science has never been able to hold Tucker back, hopefully it doesn't start doing so now.
[kr6ffs4] (score 9, diepte 1) his credibility is damaged beyond usefulness.
[kr6mtpz] (score 8, diepte 0) russian average household.. [HOUSEHOLD income is 8k US.](https://www.ceicdata.com/en/indicator/russia/annual-household-income-per-capita)

and one really nice city in a fake democracy doesnt show anything. and no its not nicer than ours. tucker is just doing what he was paid to do.

got to wonder what was in those emails wikileaks refused to release saying they were boring, despite that never stopped them before, and they used to claim that they could not be selective with the leaks. Not that their is any evidence of anything except both parties had their emails stolen and only one was released, but boy did a sizeable amount of the right just fall in love with putin overnight.

Oh yeah us MEDIAN, household income which is a bit different than average but the quickest i could google, is 75k US dollars, or about 10 times russia. Unless bannanas are 7 cents a pound, im going to guess theri cost of living doesnt make up for the income shortfall
[kr66tbt] (score 7, diepte 1) Or did they! Putin sure as heck blamed him for blowing up the pipeline! 4D cheas
[kr6k2wo] (score 7, diepte 2) Sadly, the people consuming his trail of shit aren't concerned about the credibility just that it is hateful bullshit.
[kr7il3q] (score 7, diepte 0) Dude was born rich — the Swanson’s fortune. He doesn’t need to do _any_ of this.
[kr71jnt] (score 6, diepte 3) I can legitimately see why you'd have beef with the sun, fire away.
[kr7l6vj] (score 6, diepte 2) >damaged beyond usefulness.

Not sure about that.  Putin finds him to be a very useful idiot.
[kr6q0gg] (score 6, diepte 0) No matter how obvious the charlatan if you give them a platform the rubes will come. 

Here we have a modern day Tokyo Rose or Lord Haw  Haw openly peddling lies that even Lord Tuck Tuck doesn’t  believe and people eat it all up. 



Instead of ditching the bow tie Carlson should had added a clown nose and over size shoes.
[kr666rm] (score 5, diepte 0) This is such horse shit. I've seen videos of Russians voting. They use their hands like everyone else. I'm honestly sick of this performative, over the top hatred of Russia so many liberals feel they have to put up to counter the GOP being more friendly with them.
[kr6kkc5] (score 5, diepte 0) I fart in Tucker’s general direction.
[kr8i2re] (score 5, diepte 2) The Swanson’s fortune comes to Tucker via his adoptive stepmom. Nobody actually knows how much of it she inherited, what procedes she still had, or what she’d be willing to pass on to Tucker and his brother.
[kr8j0i0] (score 3, diepte 2) It looks like you shared an AMP link. These should load faster, but AMP is controversial because of [concerns over privacy and the Open Web](https://www.reddit.com/r/AmputatorBot/comments/ehrq3z/why_did_i_build_amputatorbot).

Maybe check out **the canonical page** instead: **[https://www.themoscowtimes.com/2023/05/11/russia-to-build-migrant-village-for-conservative-american-expats-a81101](https://www.themoscowtimes.com/2023/05/11/russia-to-build-migrant-village-for-conservative-american-expats-a81101)**

*****

 ^(I'm a bot | )[^(Why & About)](https://www.reddit.com/r/AmputatorBot/comments/ehrq3z/why_did_i_build_amputatorbot)^( | )[^(Summon: u/AmputatorBot)](https://www.reddit.com/r/AmputatorBot/comments/cchly3/you_can_now_summon_amputatorbot/)
[kr68z6j] (score 3, diepte 1) Cuckold Carson
[kr6lfpu] (score 3, diepte 3) Old White Guy speaking with authority and agreeing with them.
[kr6y9y8] (score 3, diepte 1) I didn't know his mother was a hamster.
[kr7qwt5] (score 3, diepte 1) If Reason dot com, a right-wing libertarian rag doesn't believe Tucker Carlson, I'm pretty sure even most conservatives and right wingers don't buy his claims that Russia is better than the USA. Especially with all the images of middle to upper-class Russians fleeing their homeland and even coming as far as the US when it became clear the invasion was going to be a lot tougher than they initially thought it would be.
[kr88lwm] (score 3, diepte 1) Small correction

Married into the the family that controls the Swanson fortune from the sale of the brand over 50 years ago.  It is estimated that his wife has a net worth of between 4 and 6 million. While that is more money than most will see in one place it is hardly like she is a billionaire trust fund baby.

What she provided Tucker was far more valuable that the few millions she brought into the relationship. She provided him access to the world of the elite. He was able to leverage that access to build a fortune that exceeds his wife's. 

Lies and grift are far more lucrative suckling from his wife's trust fund.
[kr7kq29] (score 2, diepte 2) My first thought was to point out this very thing. Then I remembered not to. :-)
[kr6op4e] (score 2, diepte 4) Yup, they want a cheerleader telling them they're right... Not a educator showing them a complex reality.
[kr9d1rw] (score 2, diepte 2) What credibility?
[kr92j06] (score 2, diepte 3) You are right I blame media articles for call Susan Andrews an heiress. His Das is the one that married into it. Thanks for the correction.
[kr7lqgf] (score 1, diepte 3) i mean usefulness to humanity and civilization.  i don't doubt his puppeteer can still find a few more uses for him before he falls out of a window or otherwise goes missing.
[kr6x65c] (score 1, diepte 1) and we can send all our criminals to Australia!
[kr6y2pu] (score 1, diepte 1) This improves Tucker's odor.
[krakgd0] (score 1, diepte 2) To be fair, it's a well known fact that his father smelled of elderberries.
[kr8fd46] (score 1, diepte 1) Tuck the Frozen Fish Fortune Fascist
[kr7ywr4] (score 1, diepte 0) Pretty sure we hear about Tucker at the same time as we ignore all things Trucker.
[kr7z6fz] (score 1, diepte 0) he is a soulless pos, no?
[kr8fn8f] (score 1, diepte 0) Nice to see something, well, REASONable from Reason. It's been a while (not that I've been looking much since 2016 or so)... used to read it regularly, and even held on a bit when they were initially anti-Trump but then it went down hill fast. Have they hit rock bottom and turned around finally?

=== THREAD 85u46f ===
SUBREDDIT: r/goodyearwelt
DATUM: 2018-03-20  SCORE: 10  REACTIES: 38
TITEL: Insole discussion.
POST (source_id=post):
Topic doesn’t come up much.

The good, the bad, don’t need them, need them, brands, materials, high end, low end, pros, cons etc. 

I’d like to read people’s thoughts on insoles and some reviews. 

Inserts/insoles...whichever you’d prefer to call them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dw04zoj] (score 8, diepte 2) I know, it just gets confusing when people use the same word for both. If you say "insert" then everyone knows what you're talking about.
[dw06iq0] (score 6, diepte 0) First: I've been using the same Dr. Scholl's gel insert since 2011 when I was working at a Ferrero factory during my undergrad. Steel-toe shoes are heavy and uncomfortable! 

They're nice. Now I use them to fill spaces in shoes that just don't fit right. For example, my Allen Edmonds Tresana's are a 9.5 (the same size as all my other shoes), but these fit a half size too big. My Dr. Scholl's squeeze in there and fill the space. Now, these babies fit perfectly. 

Most people don't need insoles. The only people who really need them are those who wear orthotics, find leather soles to be too hard or uncomfortable, and for filling in space. 

I've bought cheap insoles for a few bucks and they come in handy. I also use the expensive orthotic insoles my parents use (they get new ones twice a year so there's a lot of excess insoles in the house). Again, it's just to fill space - and they work well. 

As for comfort, if you're on your feet all day, no insert/insole/w/e is going to make a difference.
[dw0jx9q] (score 5, diepte 0) I only use insoles when the shoes are a bit(or a lot) big on me. The added comfort is just a bonus.

I don't purposely buy shoes that are large on me with the plan of using insoles in them. However, if a get a smoking deal on something that *should* be my size and it turns out to be larger than I thought, then instead of returning them, I use insoles.
[dw05mrw] (score 4, diepte 2) Always use insert over insole. Both are very different things...
[dw2rlap] (score 4, diepte 4) Tell that to someone who actually makes shoes and see what they say.
[dw05qeq] (score 3, diepte 1) I agree. The really great thing about Alden is that your foot is just treated so well by all aspects of the shoe/boot. This - in my view - is not necessarily the case for quite a few other brands out there.  

Question: Your flavor says 10.5 D/E. Are you D or E or both depending on shoe or foot? Just curious. Also, as a bonus question, do you find the Alden D in your size is very different from E? Thanks.
[dw04m7c] (score 3, diepte 0) All non-moccasin shoes have insoles. You mean inserts.
[dw0wt09] (score 3, diepte 1) Everyone’s mileage may vary, but when I first started working on my feet on concrete all day, I saw a gigantic improvement the day I bought some memory foam and gel insoles. I also had cheap shoes, so it may be that once you get to high quality shoes, the minimum insole requirements are met. Luckily, I am no longer on concrete all day, so I cannot say.
[dw0mozl] (score 3, diepte 0) Whenever this comes up, I'll give an enthusiastic recommendation for Spenco inserts.  Their flat green ones are thin, cheap and make a world of difference in hard soled shoes. 

I try to put them in any shoe that has space for them. I recently pulled out the black insole from my Trumans (which I didn't care for) and stuck in a pair of Spencos.
[dw03x6m] (score 2, diepte 0) My philosophy is to use insoles when and where you need them.  A new insole can make a pair of shoes/boots that weren't fitting right, especially if they feel too big.  I added some leather insoles to a pair of boots recently and added SuperFeet to my golf shoes to give them more structure and arch support.
[dw0nffr] (score 2, diepte 1) This.  And had good luck with power step.  I have flat feet
[dw08xk7] (score 2, diepte 2) /u/6t5g has used "inner" sole to specify inserts and separate from actual insoles
[dw0kmzd] (score 2, diepte 0) Red Wing Iron Rangers and Beckmans were the first GYW boots I've ever owned. I found the lack of any insole in RW to be uncomfortable and ended up trying the [Shaped Comfort Footbed](http://www.redwingheritage.com/us/USD/product/accessories/footbeds/insole-shaped-comfort-96317#productDetails1) from Red Wing in both boots. They did just what I wanted. They're fairly thin but give a nice smooth footbed.
[dw03vke] (score 1, diepte 0) Personally, I don't need them. I find Alden's insoles to be cushy enough to not warranty adding an insole.
[dw0ad55] (score 1, diepte 2) My Brannock is naturally around an 11B with high arches, but I usually say 10.5D *feels* TTS. For some narrower lasts (AE 65, Alden Leydon), I go with a single E width. 

Alden's Barrie in 10D is near perfect. In E, it would be too wide. However, I take a 10E in the Leydon last and it feels great.
[dw2q183] (score 1, diepte 3) But inserts are also called insoles
[dwb8s2o] (score 1, diepte 5) I'll say it to 95% of people who actually wear shoes and see what they say
[dwba8fl] (score 1, diepte 6) Go ahead. It's a fact. Inserts can never be called insoles. The vast majority of people are simply uninformed.  

The insole is the very core of the shoe. It cannot be replaced or removed easily. Changing an insole would be taking apart the entire shoe and rebuilding it back up.
[jzgxyf6] (score 1, diepte 9) https://www.superfeet.com/en-us/

This company calls them insoles too 🤷🏻‍♂️
[dw05kf2] (score 1, diepte 0) Wasn't this topic tried just a couple of days ago, with a very elaborate introduction with format specifications and all?  
I think it's just 2-3 pages from here.
[dw07ymh] (score 1, diepte 0) I paid ~$200 to have custom orthotics made.  They sucked.  Better than orthotics was when I wore some flip flops with metatarsal bump on the footbed.  The only time I'd use insoles is if I needed to fill volume.
[dw0bjw9] (score 1, diepte 0) I always wear insoles in my boots and any shoe that isn't a tennis shoe.

I've gone with the [Pedag Viva Half Insole](https://images-na.ssl-images-amazon.com/images/I/61coqZEYsDL._SX522_.jpg).
[dw2ba0j] (score 1, diepte 1) I second them. I have them in all my boots.
[dw315dw] (score 1, diepte 2) Even non RW boots?
[dw32hn1] (score 1, diepte 3) I have a pair of them in my danners and thousand miles. I don't have anything in my White's and my AE Daltons have a thicker insert because I think they are a half size too big. I have them in my iron Rangers, merchants, Beckman, moc toes, and the oxfords.
[dw3327w] (score 1, diepte 4) Cool, thanks for the reply!
[dw0poqe] (score 1, diepte 0) I've got a few pairs of Iron Rangers. I love those boots but I have to wear inserts (in all my shoes) after I broke my foot a few years back.
[dw0tp66] (score 1, diepte 0) I prefer not to use them, and in most cases I do not have room for them.  However, I have made exception in three cases.  I have two pairs of Thorogoods, Dodgeville and Mondavi.  Both came with gel inserts but were tight in the fit.  I removed those, and found a rubberish insole built in underneath.  I want leather under my feet so I purchased a big piece of tanned goatskin and cut my own insoles from it.  Both pairs of boots feel good.  I also own a pair of Chippewa general utility service oxfords which have no insert other than a leather heel thingy.  I removed those, and installed my own goatskin insoles.  The goatskin is 1 to 1.5 mm thick, so it gives a nice feel and breathability to the insole while taking up very little room.  I have tried many insert products, and found them all to take up too much room.  I have a pair of Chippewa service boots and a pair of LLBean Iron Works oxfords, both of those have gel inserts which I have left in place and they fit.  I have wrestled with the idea of insoles/inserts quite a bit, as my right foot rolls to the outside which has caused every pair of boots I've bought that have the cork midsoles to go sour on me.  The cork compresses to the right and I end up walking on the sharp hard edge of the welt along the right side of my foot.  I've ditched Iron Rangers, Beckmans, Normandys, and soon 1Ks due to this.  I'm thinking that in boots like that I need a hard and very thin insert, like carbon fiber or something.  Or, bespoke boots made with a leather midsole, instead of cork.  Or a soft welt, I don't know.  Buying large to have the volume for an insert like superfeet or something just causes a length problem, and I can rarely afford more than a millimeter of volume loss.
[dw0ubyl] (score 1, diepte 1 OP) Aside from fit, how is the goatskin for comfort. 

I’ve contemplated making my own...I’m not looking for cushioning, just a bit of comfort.
[dw0z4n1] (score 1, diepte 2) I like it - it's smooth, natural feeling, and it's breathing nicely so my feet are cool.  Definitely no cushion or support or anything, and it will form to the shape of the shoe as you would expect leather to do.  What I do is spray adhesive on the backs of them, and then let that pretty much just dry for half an hour before I insert them into the shoe or boot.  It remains tacky enough that they won't slide around at all but can be removed with minimal fuss or glue hassle.

I'm adding that after a few months, they still look pretty new in there, so durable yes.
[dw1lsi9] (score 1, diepte 3 OP) Thanks. Might give it a try. 

The soles of my Beckmans have a bump or something, likely a misplaced gob of adhesive.

I was thinking of trying the thick stuff they use for leather craft projects.
[dw0x4nk] (score 1, diepte 1) Does Chippewa’s with added inserts feels any more softer?

Also, any cobbler should be able to replace cork filler in favor of leather.
[dw0zado] (score 1, diepte 2) No. I really like the chips, for some reason the insane ruggedness and brutality of those shoes makes me feel good.  One piece of leather isn't gonna help them.

I inquired of Allen Edmonds as to whether they could replace the cork midsole and they said no.  I inquired of a local cobbler who wanted to see the boots before answering, and that just didn't happen.  Now that you mention it, I should inquire again.
[dw0wtwj] (score 1, diepte 0) I wear an Acor MORF-0001 Walking Multicork in my exercise sneakers to keep my knees straight.  I just use the regular sneaker pad on top.  Without the multicork insert, I have knee pain during exercise.  I walk my lunch hour and do an hour of elliptical daily at home (30 minutes in the morning and 30 minutes at night).  No issues with my knees as long as I wear them.  Normally, I wear various Allen Edmonds shoes without insoles at all and have no issues.  Most of my Allen Edmonds have the V-Tread sole or a topy.  They are comfortable and I require EEE width due to a very high instep despite having flat feet.  If the weather is really bad I have 2 pairs if Doc Martens.  If my feet are sore for any reason, I wear my Allen Edmonds Road Warriors.  A day in those puts an end to any foot pain.
[dw10cl8] (score 1, diepte 0) I use the spenco thin green insole.  $10 and adds just enough cushion to boots with stiff soles without changing the size much if at all.  Might make it an 1/8th of a size narrower or something.
[dw1no0z] (score 1, diepte 0) I have plantar fasciitis, so inserts are a must for me. I use the Superfeet Flexthin inserts in every shoe that will accommodate, and I'm quite pleased. Not too bulky, and just the right amount of heel-cupping and arch support. Would recommend. Superfeet Flexthin Athletic Comfort Shoe Insoles, Bolt, Medium/8.5-10 Women's/7.5-9 Men's M US https://www.amazon.com/dp/B01CGBDAW0/ref=cm_sw_r_cp_apap_jwuKoOEzkSqfb
[dw22p5v] (score 1, diepte 0) As far as plantar fasciitis goes nothing other than custom NHS insoles have been any good. Other stuff just doesn't offer the support. With my white's I don't need anything as their arch support is more than enough. The trouble I usually found with insoles - apart from the lack of support - was them moving around and my foot hanging off of them. Double sided elastic was the only thing that just about held it in place but then you feel the thick bump underneath.
[dw3u04u] (score 1, diepte 0) Superfeet insoles help my plantar fasciitis.  I used Superfeet Green.  It was recommended by my podiatrist and they work great.  They are the same price everywhere.  I bought mine online at Dinunzioshoerepair.com and I received them in 2 days.
[nato1xa] (score 1, diepte 0) I’ve tried a bunch of insoles over the years, and FP Gamechangers really stand out. They heat-mold instantly to your foot, giving support like a custom orthotic without the wait, and they keep their structure even when it gets warm in your shoes. If you just want pure shock absorption without extra arch pressure, the Kingfoam Elite from FP is amazing too absorbs up to 90% of impact and works in almost any shoe. I’ve found they beat a lot of other brands I’ve tried in comfort and durability.
[dw04qjg] (score 0, diepte 1 OP) I didn’t mean the insole of the shoe. I non original ones people add after purchase.
[dwp1fcu] (score 0, diepte 7) If people actually call them inserts, they’re inserts. That’s how language works.
[dwp6p4e] (score -1, diepte 8) You can keep arguing - go ahead. I'm done with replying.

=== THREAD xk2eff ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-09-21  SCORE: 11  REACTIES: 38
TITEL: Altra shoes
POST (source_id=post):
Anyone got experience with Altra Escalante’s? 

I’ve been running with the Escalante 2.5 Racers and no longer suffer from injuries! I used to have tons of injuries from running with normal runners and insoles as I have flat feet.

But I recently purchased the Escalante 3’s because I thought I’d upgrade my shoes. However, I began to feel horrendous shin and ankle fatigue when running with them. Went back to my 2.5’s and could run for ages with no aches whatsoever.

Just wondering if anyone has any insights.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ipbkhce] (score 19, diepte 0) The 3s are much narrower than the previous versions. They’re horrible. Altra now has no wide road shoes. They’re getting narrower and narrower and more conventional. I’ve ditched them and moved to other brands. Apart from my Lone Peaks for trails.
[ipbru0h] (score 8, diepte 0) I too went from  a pair of Escalante 2.5s to 3s. I only have 15 miles on them, but my issue is that elastic band across the metatarsal is so tight it achs just wearing them.
[ipbtwju] (score 6, diepte 1) Any recommendations for wide shoes like Altra?
[ipc8owe] (score 6, diepte 2) Could access only Altra's EU site, but the shoe finder gives only four men's shoe models for the Original shape, of which none is for road use, and none with light cushion.

For women there's one road model available: Escalante 3.
[ipcm8fg] (score 6, diepte 2) They used to offer much more options in Original, including the Escalante. Now the Escalante is no longer original. They have no longer got any road running shoes in Original. The only Original shoes which remain are Lone Peaks (which are excellent) and Olympus (too cushioned). Overall they have far fewer options in Original, so they have moved away from offering wider shoes.
[ipbwig3] (score 5, diepte 1) Your foot might not be as wide as OPs. I have a wide foot and the ugly and wide 2.0 is very comfortable for me. I dare say I love it over some of my previous shoes just because of the space in the toe box.
[ipcs345] (score 5, diepte 0) I have been running in Altras since they first came out. The Escalante 2.5s were some of my favorite shoes, but the 3s are absolute garbage. I’m using Altra’s failure here to start (re)exploring more minimal Xero and Freet shoes for anything <10 Mi. 

Lone Peaks are still great though for long trail runs.
[ipcmbro] (score 4, diepte 2) I moved to Freet for road running
[ipdca63] (score 4, diepte 6) No, I’ve only tried the Flex. There are a few negative reviews of the Flex which talk about a deep crease appearing over the top of the toe box. This has happened to mine too. It looks ugly but I wasn’t bothered. In the last few days a small hole has started to appear on the edge of the crease and I’m gutted as I thought I’d found the perfect shoe. I’ve just discovered realfoot.cz and am interested. 

But in reverse I still run in my Altra Lone Peaks (I am on the Red Team and get free Altras, I’ve still got 4 pairs of unworn LPs!) but was thinking about trying the Feldom when the LPs die.
[ipdcp92] (score 4, diepte 1) Oh, you are me! Careful with Xero, they’re on the narrower side of the range.
[ipdwdo7] (score 4, diepte 2) I did decide the HFS toe box was too narrow (which led me to Freets). Anya's reviews claims the Zelens are wider, and they are (a little) on sale, so I'm planning to try those out too.
[iph87o1] (score 4, diepte 2) I run a lot of trails, and I'm mostly doing Freet Feldoms (<10 mi) and Lone Peaks (>10 mi). Xero HFS are manageable on the road, but the Freet toe box is way better. I really want to try out Freet road running shoes, but they have so many models (at least Connect, Pace, Flex, Tanga, Stride, Leap).

The only other shoe company I am aware of in the zero drop, cushioned, foot shape transition shoe niche is Lems ([primal 2](https://www.lemsshoes.com/products/mens-primal-2)). Transition shoes get a bit of a bad rap in this sub, but Altra shoes gave me 10 (mostly) injury free years running. Just know if you go to Xero/Freet/Sandals/Unshod, you have to be much more careful ramping up.
[ipd808e] (score 3, diepte 5) I’ve commented on your comments before, so this may a Beautiful Mind scenario. 

You mentioned before running in the Flex. You ever try the Pace or Connect? I am mostly running trails and went with the Feldom and am looking at potentially replacing my Road Shoe (HFS) with a wider toe box.
[ipdvm6c] (score 3, diepte 7) I am with you on LPs. I stocked up on those (I had to open my wallet) for my long runs in case Altra "updates" them. Keep the sub updated on those [realfoot.cz](https://realfoot.cz) ones. I've gone way down the barefoot running rabbit hole and have never seen those.
[ipdx7tl] (score 3, diepte 7) I run trails with rocky portions, and the lugs don't really stop you from feeling the rocks. I'd say they have a similar ground feel to the HFSs. I still lean towards Altra Lone Peaks for anything like what you are doing, but others on here may disagree.
[ipc60sr] (score 3, diepte 1) I don't think that Altra mived from wide shoe style.
They offer three category of food shape with different width: Original, standard and slim.
The original foot shape is it's a widest and is still available.
You can browse Altra shoes based on the food shape you want on this link:
https://www.altrarunning.com/who-we-are/footshape.html
[ipcb8cs] (score 3, diepte 2) The escalante 2.5s were the original foot shape and the 3.0 has a slimmer foot shape. The middle option
[ipbw3o9] (score 3, diepte 1) That is so lame, maybe they should made it an adjustable band or made the material more elastic around the toe box. It’s ruined for us with wider feet.
[ipbtm2v] (score 3, diepte 0) I have been running on the 3s now for about 2 months (my first ever barefoot shoe). I have no issues with them so far, and really feel good with them. That being said I do plan on venturing into a pair of Vivobarefoot more minimalist shoes in the coming months just as I am interested in diving deeper into the barefoot shoes with less support!
[ipbw0et] (score 3, diepte 0) I would suggest you check up the runrepeat.com reviews - they allow you to compare the features of the shoes too. 

At least one difference between the escalante 2.0/2.5 and 3.0 is the toe box size. I have a larger than normal toe spread at about 4.5 inches. My 2.0 looks ugly but I have never had toe and foot pain because of a squeezed foot. 

Based on that reduction alone I would never buy the 3.0- had too many shoes try to curb my spread in the past. It’s not worth it.
[iperfvd] (score 3, diepte 1 OP) Wish I had found that website earlier haha. My toe spread isnt out of the ordinary, but the 2.5s have been the only shoes that haven’t given me grief this far. 

Unfortunately I’m stuck with the 3’s now but will probably gather dust as I go back to the 2.5s
[ipet7o1] (score 3, diepte 2) Perhaps try sell them as barely used on eBay if you’re sure you’re never going to need them again.

It’s really useful because it has reviews by the website operators and expert end users too.
[iperknf] (score 3, diepte 1 OP) Thanks for the reply! Have you tried running >10kms in the racers? One of my reasons for buying the 3 was so I could have more cushioning for half marathons and longer distances.
[ipd7tau] (score 3, diepte 0) I had lone peaks. 

They were too cushy and hurt my ankles so I don't really use them. Now they just collect dust in the closet.
[ipcs5ik] (score 2, diepte 3) Are you me?
[ipcup50] (score 2, diepte 4) Is your name Fred?
[ipdwd7v] (score 2, diepte 6) Question for you - I ran a super technical trail half marathon last year in my HFS - which was find for the uphill but the rocks were to sharp to aggressively hit the downhills. Do you think the Feldlom would provide a little extra thickness for the extra aggressiveness of a race?

I can’t wear and Xero trail shoes (even though I love my HFS as a day to day trail shoe and do any shod miles in Speedforce) as they’re much too narrow. The HFS are great for daily slow runs but when I want to race I just need more cushion.
[ipdxvdl] (score 2, diepte 8) Cool. Thanks!
[ipeqf67] (score 2, diepte 3 OP) That’s interesting! The AU site has Escalante 3 and racer for road use. But only 2.5 is listed under the original category
[ipcds6s] (score 2, diepte 0) I'm a woman and I have the Escalante Racer. My feet are narrow as I have spent a lifetime cramming them into pointy shoes before realizing this is crazy.

I like them better than my previous Asics, as they don't crush my toes together, but I would say that I should have gone half a size up, and the shoe is pretty shallow in the toe box so there is less room than I would like to wiggle my toes up, if that makes sense. THey seem to have got a bit looser with a few wears.

I've run 10ks in them no issues with cushioning, in fact they feel weird as I live in Freets day to day with no cushioning.

I'd definitely buy Altras again for running as I am done with pointy toe boxes. If you are a woman looking to buy your first pair maybe size up half a size.
[ipm9r79] (score 2, diepte 2) I haven't yet gone much further than 10K in them. Actually I find them really cushioned enough for that distance at least, they are more comfortable than my old Asics (longest distance in those was a very slow half marathon). Altra do more cushioned shoes though, although not sure about road shoes.
[iper5uo] (score 2, diepte 1 OP) Any ones you like so far?
[iqlvjdn] (score 1, diepte 1) Nah I’m 23 but I look 15
[ipcn50t] (score 1, diepte 0) I'd want to buy some racers... do they still make them? 

I like to rotate between my Xero Prio and the Escalante 2.5

I do my track work and long runs in the Altras but keep the easy runs in the minimal shoes. I figure having a rotation of them helps my feet adapt better and also increases longevity (time wise, since the mileage is spread out)
[ipernxb] (score 1, diepte 1 OP) On the Altra AU site at least they still sell them but the small sizes are out of stock
[ipcx2l3] (score 1, diepte 0) I moved to Topo Athletic after finding Altra shoes quality lacking.
[ipfwldo] (score 1, diepte 0) Eugh. This thread is disappointing. I love my Lone Peaks and have just ordered Escalante 3’s the other day… I wanted 2.5’s but they were sold out in my size everywhere in the UK :(
[ipg3ype] (score 1, diepte 0) The kenyatas have been great Road running shoes for me - they were a great transition from the Escalante 2/2.5. Ran the nyc half in them with no pain or fatigue - good luck

