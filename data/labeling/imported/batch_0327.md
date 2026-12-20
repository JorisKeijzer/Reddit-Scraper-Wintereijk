# Label-batch batch_0327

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
Schrijf het resultaat naar `batch_0327.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1xjczfi, 1kr5c37, euojqy, 11srq1d, b29jm9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1xjczfi ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-10-30  SCORE: 2  REACTIES: 10
TITEL: Insole recommendations
POST (source_id=post):
I have plantar fasciitis in my left foot from a bad right knee so I tend to overcompensate with my left foot. I walk on concrete and go up and down ladders a lot. I currently have copper fit insoles in my redwings but feel like they do very little for me

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rwbc5oxtb2c] (score 4, diepte 0) Go to a podiatrist and get custom insoles. This is the only right answer. Yes they are expensive but I am telling you from a person with foot and back problems my entire life, these will do the trick.
[19rw5gpj1jl1g] (score 2, diepte 0) Superfeet green have good arch support and that’s what worked for me when I had that along with stretching
[19rx1yievfr5t] (score 2, diepte 0) I’d remove the factory insole rather than stacking another one on top, then look for one with enough arch contour to comfortably support your foot without poking into it. Check it from the inside and the front—you want the support to extend underneath the arch, not just look high from the side.

I’d also look for a boot with a shank. This helps stabilise the foot between the heel and the ball of the foot while still allowing the boot to bend at the toes. That extra rigidity can be particularly helpful when you’re spending a lot of time standing on ladder rungs.

Tight calves can also increase the load through the heel and plantar fascia, so regular calf stretching and some gentle massage or rolling through the calves may help. Only work within tolerance and stop if anything aggravates the pain.

If you’re not seeing any improvement, it would be worth getting the foot and knee reassessed rather than continuing to try different insoles blindly.
[19rz7ijk9v3up] (score 2, diepte 0) I agree with the comment to see a podiatrist and potentially have custom orthotics made.  Also stretch your feet and calves.
[19rvslhix3sxx] (score 1, diepte 0) Copper Fit type insoles are mostly soft cushioning, which feels nice at first but doesn’t do much for plantar fasciitis. What usually helps more is something with a firm arch and a deep heel cup, a semi-rigid insole rather than a squishy one. The firm arch supports the plantar fascia so it isn’t stretching with every step, and the heel cup keeps your heel stable on concrete. For ladders, a firmer midfoot helps a lot too, since the rung presses right into your arch all day.

Full disclosure, I run ZakSole, a UK insole brand. Ours have arch and heel support and trim to fit boots, so they might be worth a look, but honestly any insole with a firm arch and proper heel cup is the main thing to look for.

Also stretch your calves and feet before your first steps in the morning, check your boot midsoles aren’t worn out, and get the knee looked at, since overcompensating will keep hammering that left foot. If it’s been months, a podiatrist is worth it.
[19rwhahd6lyyp] (score 1, diepte 0) Red wing anti fatigue or the redwing quadrex or whatever it's called
[19rzc6dfk2jb8] (score 1, diepte 1 OP) Yeah I think i might. I stretch every day but never thought about my feet. I emphasize stretching my hands because of carpal tunnel but I never thought about stretching my calves and feet
[19s00kryfu2bl] (score 1, diepte 0) Merrell work shoes. I have bad feet and have spent thousands on orthotics until I bought a pair of Merrell hiking shoes. Replaced my work boots with comp toe Merrells and never looked back.

=== THREAD 1kr5c37 ===
SUBREDDIT: r/Biohackers
DATUM: 2025-05-20  SCORE: 13  REACTIES: 16
TITEL: My “All-In” Biohacking Protocol
POST (source_id=post):
Hey r/Biohackers! After years of tweaking, here’s my end-to-end protocol. I'm 215lbs, 5'11", 30 year old, male. Since starting my journey I have been able to reduce my high blood pressure to normal, reduce genetically high cholesterol to normal (that's mostly from the atorvastatin), eliminate fatty liver and enlarged spleen.   
  
From workouts and supplements to environment, recovery tech, skincare, and even my weekend/travel pitfalls. Would love feedback on my protocol!

# Training Split & Periodization

* **6 Days On, 1 Day Off**
   1. Isolation Chest / Triceps + Abs
   2. Isolation Back / Biceps / Traps + Abs
   3. Isolation Legs / Shoulders
   4. Compound Chest / Triceps + Abs
   5. Compound Back / Biceps / Traps + Abs
   6. Compound Legs / Shoulders
   7. **Rest** 
* **3-Week Rep Cycle**
   * Wk 1: 10 reps iso & compound
   * Wk 2: 15 reps iso / 6 reps compound
   * Wk 3: 20 reps iso / 2 reps compound
   * ➡️ Repeat
* **Recovery** 
   * Compression boots post heavy leg days
   * Jacuzzi (heat + massage) 2–3×/week as needed
   * Sauna: 20 min traditional Finnish steam 4-5×/week
   * Red-light therapy: 12 min total (6 min front + 6 min back, red + NIR) every other day
   * Stretch & foam-roll \~4 evenings/week (10 min)
   * HRV & sleep tracked via Oura Ring (8 hrs/night)



# Supplement Stack & Timing

|**Time**|**Protocol**|
|:-|:-|
|**Pre-Workout**|• 2 scoops Ka’Chava• 400 mg green tea extract (200 mg EGCG)• 2,400 mg beetroot powder• 2,000 mg taurine• 3 g beta-alanine• 1,000 mg L-carnitine tartrate• 50 mg caffeine• 100 mg L-theanine• 1.5g L-citrulline • 2.5g creatine|
|**Post-Workout**|• 25 g whey protein• 5 g creatine • 5 g L-leucine• 5 g L-glutamine• 3.7 g bovine collagen (Types I & III)• 1 g bovine colostrum• 6.7 mg Lactobacillus casei (2 billion CFU)• 1g HMB • 2 tbsp dextrose powder|
|**Lunch**|• 200 mg CoQ₁₀• 660 mg omega-3 (460 mg EPA + DHA)• 136 mg vitamin E• 250 mcg vitamin D₃• 200 mcg vitamin K₂• 1,200 mg Kyolic garlic• 20 mg atorvastatin|
|**Dinner**|• 500 mg berberine • 1,000 mg fiber|
|**Night-Time**|• 120 mg magnesium glycinate• 0.3 mg Herbatonin (rice-derived melatonin, as-needed)• 50 mg apigenin• 10 mg Zyrtec |
|**As-Needed**|• 20g Casein shake if hungry post-dinner|



# Environment & Lifestyle

* **Air:** HEPA filters in every room. Plug-in air ionizers as well.
* **Water:** Tankless RO + remineralization. Filtered ice in fridge.
* **Working at desk:** Grounding mat under desk & desk cycle for movement
* **Sound:** Rain-sound machine for sleep
* **Light:** Morning sunlight exposure; red/NIR panel (stated above); blue-light blockers in evening



# Skincare & Topicals

* **Morning:** Timeless Vitamin C post-shower
* **Evening (alternate):** The Ordinary Copper Peptide ⇄ Herbivore Bakuchiol
* **Spot-treatment:** Paula’s Choice BHA on nose breakouts
* **Hair:** Topical finasteride + minoxidil



# Real-World Faults (I know, I know..)

* **Weekends:** Free-for-all eating & alcohol
* **Workouts:** I should be doing more cardio
* **Travel:** I travel for work often and lose most of the protocol. Usually only maintain creatine, fish oil, atorvastatin, Zyrtec, Herbatonin, CoQ₁₀, and workouts. Hotel gyms are not always the greatest. 



# What I’m Looking For

* **Gaps:** Blind spots in aesthetics, recovery, longevity, or performance
* **Tweaks:** High-ROI “10%ers” I might be missing
* **Real-world hacks:** Protocol resilience for travel. Life balance for fun!

Thanks for reading! I’m eager for suggestions. Fire away!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mtba3yl] (score 6, diepte 0) It's already in your faults section, but I think reducing alcohol to less than weekly, and incorporating cardio are the largest improvements you could make. Quite obvious (as you already know), but really, the basics usually play the largest roles by far in improving health. Optimizing for the top x% doesn't make sense if the basics aren't already fully optimized.


Cardio plays a huge component in health and improving health metrics that resistance training alone cannot fully cover. This extends to things such as improving recovery as well. 


Free for all alcohol every weekend, is quite frequent and detrimental to both your sleep and health overall. It's a habit I would reduce if possible, or find alternatives for. Closely examine if it's really something you need to keep in your life at this frequency. Think about it, if you drink even 1-2x a week, that means 14-28% of days your sleep quality is severely reduced, and your health is also impacted.


In terms of travel, I think as long as you are staying active, eating relatively ok, and getting proper sleep, it's not a huge deal in the grand scheme of things if you are consistent otherwise, unless travel is a large percentage of your time.
[mtaq81h] (score 4, diepte 0) How impactful do you find the grounding mat at your workstation? An acupuncturist recommended I get one years ago but it seemed so idk random to me.
[mtaqhjo] (score 2, diepte 1 OP) It’s actually the newest addition to my protocol so I don’t want to make any definitive statements quite yet. My initial thought is that if I had to get rid of anything, it may be first to go. However all I have to do is place my feet on it so it’s not exactly difficult to maintain
[mtbohry] (score 2, diepte 1 OP) Thanks for the thoughtful response. I’m totally aligned with your points. Alcohol is definitely a big factor, and while I’ve cut back a lot since my younger days, it’s still part of how I connect socially and unwind. Right now, one night a week feels like a realistic balance, even though I know eliminating it entirely, combined with adding 3 days of cardio, would probably take me close to peak performance.

Another area I’m working on is weekend eating. That's the real free for all more so than alcohol. Friday through Sunday, I eat out more and am less selective over what I'm eating, which pushes me well over my \~2,400 calorie target. It’s a pattern I’m aware of, but definitely still dialing in.

Appreciate the sunscreen callout too. I forgot to mention it initially, but I do use SPF 100 because I burn super easily. Any time I’m in direct sunlight, I make sure to layer it on. That said, I probably need to find a daily-use SPF 35 face cream. Since I work from home and my gym is at home, I don’t get a ton of sun during the week. So it’s easy to let the habit slide.

As for retinoids, I’ve been using Herbivore’s Bakuchiol as a gentler alternative. Curious if you’ve tried combining it with a retinoid or see any benefit to that? I know ChatGPT could weigh in, but I’d love to hear your personal take if you’ve experimented with both.

Also, I forgot to include this in my original post, but I’m a daily user of Honest Amish beard oil. Big fan.
[mtan1zu] (score 1, diepte 0) Thanks for posting in /r/Biohackers! This post is automatically generated for all posts. Remember to upvote this post if you think it is relevant and suitable content for this sub and to downvote if it is not. Only report posts if they violate community guidelines - Let's democratize our moderation. If a post or comment was valuable to you then please reply with !thanks show them your support!
If you would like to get involved in project groups and upcoming opportunities, fill out our onboarding form here: https://uo5nnx2m4l0.typeform.com/to/cA1KinKJ Let's democratize our moderation. You can join our forums here: https://biohacking.forum/invites/1wQPgxwHkw, our Mastodon server here: https://science.social and our Discord server here: https://discord.gg/BHsTzUSb3S
~ Josh Universe

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Biohackers) if you have any questions or concerns.*
[mtboi82] (score 1, diepte 2) You have awarded 1 point to the\_secret\_moo.

---

^(I am a bot - please contact the mods with any questions)
[muj0mik] (score 1, diepte 2) I get what you mean by the social aspects of alcohol, especially depending on your social circle. Finding alternative activities to unwind is a good way to approach that i.e. just propose different things to do. Habits are usually strongly tied to your environment, so switching that up can also help.

I'd say in terms of eating, it would depend if the excessive weekend eating is causing you to conflict with your goals, if so, I agree. In terms of sunscreen, I also work from home, so I only typically apply it if I go outside, not sure if this is optimal though, but I figure I don't really get many UV rays indoors + I adjust blinds so I'm not directly in sunlight (just for comfort as well).

Honestly I'm not familiar at all with bakuchiol, so not much I can weigh in on. The only thing I can add is that you can simply use a lower concentration/strength retinoid if desired, so really there's a spectrum of strengths you could choose and test out. If bakuchiol is working for you, you may not want to change anything though.
[mthfuqw] (score 1, diepte 1 OP) There’s a lot to dissect there. ChatGPT is your friend in terms of educating the tool on your unique individual details and use cases and understand how individual supplements can potentially play into reaching your goals. This stack works for me and has many universal components but still your stack may differ from mine depending on a number of variables.
[mthf916] (score 1, diepte 0) If you are unlucky then finasteride can undo all of the other good progress you make
[mthfi89] (score 1, diepte 1 OP) Even as a topical? I was under the impression many of the risks are reduced when applying topically vs ingesting the pill.
[mthgyg2] (score 1, diepte 2) That's a convenient myth. Even topical finasteride can cause post finasteride syndrome. I have that and I'd rather be bald
[mthhwb5] (score 1, diepte 3 OP) I’ve been on it for 2 years now without side effects. So here’s to hoping in the 98% group not the 2% I guess. 

Sorry to hear you’re going through that. I hope it turns a corner friend.
[mtdl7lj] (score 0, diepte 0) Can you explain the purpose of different things in the pre-workout, if you dont mind? I'm very new to this but it sounds very well-crafted.

=== THREAD euojqy ===
SUBREDDIT: r/running
DATUM: 2020-01-27  SCORE: 30  REACTIES: 38
TITEL: My feet keep going numb. Please help.
POST (source_id=post):
Hi all,

I am just getting into running, I'm wanting to run a half marathon at the end of March, but I keep having the problem of my feet going numb after about 3 miles. At first I thought it was I just didn't have the right shoes, an old pair of Nike's, so I went and got fitted at a store. Those felt great in the store but after running a bit I had the same problem. I relaced them to a high instep and wide foot pattern I found online. That was better but still the same problem. So I went and exchanged them and got a special order pair for wide feet and arch support. I relaced them the same way but still the same problem. Do I need to break them in? I make an effort to not tie them too tight but maybe I still am? I am honestly at my wits end with this. Please help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ffqk635] (score 39, diepte 0) Maybe try some different lacing patterns to make sure you're not tying them too tight? (Google "running shoe lacing patterns" and click on the images, you'll see various clear explanations...)
[ffqlzkp] (score 22, diepte 0) When I took up running this happened to me all the time. What ended up being my fix was drastically loosening the laces on my shoes. To the point that they held my shoes on, but that was about it. Very few problems since.
[ffqjtgp] (score 12, diepte 0) I had the same problem my sophomore year of college track; a few questions: do you roll your calves and feet post-runs? How much icing do you do on your shins, feet and calves? Are you staying on the balls of your feet when you run or are you heel-striking? Are you taking a day of cross-training? What mpw are you going for?

If it is a no to Q1 & 2, then you def need to start since your now training for longer distances. 

If you're heel striking then you need to raise up more when you're running; also make sure to take your long runs ***slow***. Its not a sprint, its a half-marathon.

Also, yes you might want to loosen your laces and potentially wear looser socks. This helped me a shit ton as well as cross-training (biking/elliptical). 

Feel free to dm me with any more info if need be.
[ffqntb5] (score 11, diepte 1) Same. My running shoes have to be laced so loosely that I don’t have to untie to slip my foot in. It is what it is!
[ffqnhew] (score 10, diepte 1) This worked for me. I have high insteps so skipping the middle laces reduces pressure on that part of my feet, and helped a lot with numbness.
[ffqm7r5] (score 10, diepte 0) I had this problem. Are you buying shoes that stop over pronation? I am an over pronator and so the shoes guys always try to stick me in a shoe with "stabilization." I have tried pairs from Hoka and Brooks both shoes that are for over probation made my feet go numb after about two miles. I now run in a neutral shoe( Hoka Clifton) and have had no problems. So it could still be a shoe issue.
[ffqwx1l] (score 7, diepte 0) Any beaches or large grassy areas nearby? Go for a run barefoot and see if the issue really is your footwear. Stability shoes give me pains in the inner lower legs, and I'm pretty sure a lot of people view them with suspicion.
[ffqwkfg] (score 6, diepte 2) It could also be your socks being too tight. Maybe try a different sock length.
[ffqslo1] (score 6, diepte 0) Feet will swell when you run. Loosen them laces. Use the heel lock if the feel like your foot will slide out. My feet have gone numb on some longer runs.
[ffqlah4] (score 5, diepte 1 OP) I don’t do anything post run so I will certainly start to do that. I may be heel striking but honestly I’m not sure, I run by myself and haven’t really had any kind of formal training, mostly just some YouTube videos on how to run right. I definitely take the long runs slow. My schedule right now is three days of running, two days of cross training (CrossFit type stuff), and two days of rest. I am thinking of cutting some cross training and upping my mileage. Right now it is about 15 miles a week. Two shorter runs and then a long run on the weekend.
[ffqqx04] (score 5, diepte 1) I want to second paying attention to your calves, feet, all leg muscles. The only time I have felt any numbness in my feet while running is when my calves were tight and unhappy. Make sure you give yourself time to warm up before running and to stretch post-run. It can't hurt to throw in restorative/yin yoga in your week too.
[ffqshzu] (score 4, diepte 1) Stabilization shoes are a scam. I switched to neutral and have had 0 issues
[ffqlcz8] (score 3, diepte 0) Any pain? Compartment syndrome may cause numbness. But you’d likely be in some serious pain.
[ffqw8x7] (score 3, diepte 0) I have had this problem for years, on and off. I have never been officially diagnosed by a doctor but I have noticed when I increase my cadence, it goes away. For me I believe when my cadence is lower I am stomping the ground, have limited dorsiflexion and my feet fall asleep. Try a slight forward lean and taking smaller steps (easier said than down I know) that’s what resolved mine. Best of luck, it was very annoying.
[ffqwvwg] (score 3, diepte 0) Check you calves tightness.  There's a nerve that can get enflamed which also travels down and under the outside of the ankle bone.  Don't remember my anatomy enough for the name at the moment.
[ffqjlhr] (score 2, diepte 0) I've only had this happen to me one time and I've been running for a long time. I couldn't put a pin on exactly what it was but I haven't been able to replicate it since. to be honest, I did use a pair of shoes that day that I pretty much never used. but, I had worn that shoe a ton in the past with no issue
[ffqm8l3] (score 2, diepte 1 OP) This is kind of where I have been thinking I need to go, but even when I think I have them loose enough I still have this problem. I guess just make them looser.
[ffqzmcp] (score 2, diepte 2) Are your calves feeling really full and tight when your feet are numb? If so it's chronic exercise induced compartment syndrome. If that's the case for you, let me know and I can PM you more info.
[ffqurj7] (score 2, diepte 1) This was going to be my guess. Loosen the shoe laces.

Another possibility might be socks that are too tight or maybe compression calf sleeves or even leggings that are causing a circulation issue.
[fftqzjv] (score 2, diepte 3) There’s no solid research that says stabilization shoes do anything


https://scopeblog.stanford.edu/2019/10/24/how-not-to-buy-running-shoes-according-to-science/
[ffqp5uf] (score 2, diepte 0) I've only had this with one pair of shoes and it slowly went away as my shoes got broken in.  I think the main issue was not enough vertical height for my feet, so as I ran, the insoles compressed and I gained an 1/8 of an inch or so and the problem went away.  I've never had this in any other shoe and I've bought at least 6 pairs since that pair.  They were Asics Noosafasts.  Not sure if that's your problem, but I wanted to put my experience out there.
[ffqrpoz] (score 2, diepte 0) I started running again after a period of gaining weight and my feet would go numb when I ran more than 30-40 mins. Sometimes up to my thighs, it got worse if I tried to run thru it. It was very troubling but eventually went away. A few things happened: first I incorporated more low impact stuff for a while elliptical and cycling. Second, I lost about 20lbs. Third, I incorporated more healthy fats and proteins into my diet. Fourth, I got a second pair of shoes and started rotating them.
[ffqyhxm] (score 2, diepte 0) I've had this problem before, definitely search lacing techniques for running shoes. It's amazing how much difference it makes.
[ffqyyl2] (score 2, diepte 0) I had this every time and could never run more than 3Km at once even though I had good conditioning from boxing. As people suggest here, I changed my lacing pattern to be more horizontal with a gap in the middle. That day I ran 11km nonstop...
[ffqz1u6] (score 2, diepte 0) I had a similar problem with numbness, and I solved it two ways: 

1) Buying a shoe with a wide toe box. I know you said you bought wide shoes, but I would put special emphasis on the toe box width. 

2) Lydiard lacing my shoes, which is essentially parallel lacing. 

Best of luck, hopefully this helps!
[ffqzzhp] (score 2, diepte 0) It went away for me when I changed the lacing pattern. I also can slip my shoes on and off without lacing.
[ffr0h6u] (score 2, diepte 0) I had a similar issue, and actually hip strengthening warmups fixed it. My best guess is that calf tightness was causing it, and once I started engaging my hips more as I run it took some pressure off the calves?
[fqzkd8a] (score 2, diepte 0) Did you ever figure out what this was? I also am dealing with this
[ffsxocv] (score 1, diepte 2) I had this problem bad. What fixed it was heel dips for 5 minutes after every run, and, sticking to not extending my runs for a couple months. I needed to give my calves time to relax and get used to running.
[ffss67j] (score 1, diepte 1) I agree. If laces are too tight, it cuts circulation to your feet as your feet swell. Start there and see if it continues...
[ffro8bc] (score 1, diepte 3) Socks could totally be part of the problem.  My feet are kind of high volume in various places, and switching to all very thin socks helped them fit so much better.
[ffrwk00] (score 1, diepte 2) Agree, especially if it’s after 3 or so miles. Your feet swell so you’ll need to give them room by making your laces looser.
[ffqr302] (score 1, diepte 0) Does anyone know if strengthening the muscles within the foot can help protect/stabilize the nerve fibers in the foot, thereby reducing compression of the nerves?

Is the foot where the numbness sensation originates from?
[ffr8rt0] (score 1, diepte 0) If you were properly fitted then I would guess it is a lacing issue. I have arthritis in some of my toes and my bones have actually changed over the years. I have to relieve pressure in the toe box on one foot and on the top of the foot on another. The lacing patterns make a big difference and also help keep my heal snug since I have to loosen the laces elsewhere.
[ffrj7nr] (score 1, diepte 0) I had this issue when I started. What fixed it for me was loosen the laces. What REALLY helped is buying a shoe that was half a size larger than I normally do and tying them relatively loose. Your feet will swell as you run
[ffryb5a] (score 1, diepte 1) I realized that I needed a wide shoe after the first pair I was fitted for kept giving me numb feet and blisters. I'm now running 50+ miles a week and my feet couldn't be happier.
[ffrm6lc] (score 1, diepte 0) Three hours is a long time to be pounding your feet. 

I have this problem when I cycle. Ensuring my shoes are tight over toes and comfortably loose by the ankle stops this. Also, altering my stroke (your step) helped as well. 

The last few years Adidas, NB followed, Nike (the least) have come out with some phenomenal compounds. Adidas started it with their Boost (I think). 

Then get the right shoes for your feet, then learn how to change your step and stride to rest muscles and relax tensions when necessary.
[ffsx00i] (score 1, diepte 0) Check your foot striking, as heel and mid strikes can hit your nerve zones pretty hard.
[fft2hv9] (score -1, diepte 2) So anecdotal experience beats science? That said I'm not familiar with said science. What would big-running-shoes gain on producing even more models and variations of running shoes making this scam worthwhile? It's not like I'm gonna buy a pair of each.

=== THREAD 11srq1d ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2023-03-16  SCORE: 15  REACTIES: 37
TITEL: Plantar fasciitis with upcoming marathon
POST (source_id=post):
I have less than 5 weeks until my marathon and am in really great shape BUT I just developed arch pain that becomes so painful as the day goes on.  I’m now running every other day but I think I may need to switch to cross training.  I do not want to drop my goal of doing this marathon after all of the training I’ve done.  Anyone that has had PF close to your race were you able to train or get through it?  I’m thinking if I just start cross training to give it time to heal?  I rotate the speed 3, invincible, and zoom fly 4.  I added Superfeet insoles for support.  I’m stretching, doing strength exercises, and ordered some special socks for PF that should arrive today.  Ibuprofen really helps a lot but I hate taking it daily but am considering it just to get through to the race.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jcf61ry] (score 14, diepte 0) Get a golf ball and embrace the pain of rolling it around under your foot, let it get in there good to break up all the scar tissue.  I keep one under my desk and hit both feet at some point during the day and haven't had a flair up in years.
[jcfcbg7] (score 12, diepte 0) You should go to a podiatrist to see what the problem is.

Self analysis never works.
[jcf9ngr] (score 5, diepte 1) I got PF after my AT thru and it was pain directly ahead of the heel.  Center of the foot, but in line with my arch.  From my limited understanding of it, it’s usually forward from the heel a couple centimeters, not right under it.

I did the night splint and did super high drop insoles and it went away fairly quickly
[jcf7wqo] (score 5, diepte 0) Let me start with the disclaimer, I'm not a doc. Dealt with PF that led to some Achilles pain because I pushed through a little too much. For me, I had to work on strengthening my feet -eccentric heel drops helped. Roll your foot over a golf ball or roller only in the arch area, don't go over the heel. Lots and lots of stretching, lots of glute work, and I was told by my doc, chiropractor and physical therapist not to take anti inflammatories such as ibuprofen because the inflammation signals to the brain that tendon repair is needed. Super feet and custom orthotics did not work for me. I found another insert-treadlabs pace that has worked wonders for my PF. They are stiff, somewhat uncomfortable for the first week, but so much better after (that was my experience).  Long term, I learned that PF is more of a symptom that something in my form is off and throwing off my kinetic chain.  I had to work on hip stability and tightness in my lower back that resulted from SI joint issues. My stability improved significantly doing glute exercises, hip and ankle stability workouts, and hip mobility routines. There are tons on YouTube. Good luck with everything, it gets better, just need to put in the work.
[jcgalio] (score 4, diepte 0) Ive dealt with PF for years and taking time off from running has never helped it. Running with better form, the right shoes, and doing dynamic drills has.

Consider learning how to tape yourself (youtube). I prefer leukotape original for PF, since it has no flex and can provide a lot of support to the arch.

Consider using currex run pro insoles, temporarily, to keep your arch supported. Temporary --The goal is to stop using them ASAP.

Consider implementing dynamic track drills like A,B,C Skips, Carioca, etc. These are seriously the best thing I've done for my foot/ankle/leg/hip strength and injury prevention. For reference watch vids on youtube of kenyans, ethiopians doing track drills. Form, form, form.

Edit : oh yea, use a lax ball or foam ball or whatever and roll the shit out of it. get deep in there. massage. tiger balm. throw the book at it, it can take a beating and it needs it.
[jcf7ncz] (score 3, diepte 0) Are you sure that it's PF? PF is usually heel pain.

I had PF in the 1990s. I read a post on rec.running (newsgroups were an early version of forums in the 1980s and 1990s) which described an early form of night splint. I built one with parts from Home Depot and 99% of the problem was gone in one day. You can buy these at drugstores now. I don't think that I've had PF in the past decade or longer.

There are a bunch of things to try, and, of course, stretch the calf muscles. If you let it go too long, heel spurs can develop.
[jch19xr] (score 3, diepte 1) PF can most certainly manifest in the arch. That’s what I have. Not on my heel. The arch one is probably easier to deal with. In my case, I had pain in the morning, not while running. Joel Embiid however…
[jcfg5og] (score 3, diepte 0) Sounds like you are doing the correct things.

Wear orthotics and supportive shoes during uncontrolled movements. Rigid and rockered shoes are better because they reduce the stretch on the pf as the toes won't extend as much. You will get a lot of people anecdotally saying don't get orthotics, but in the research they have been shown to be quite effective, especially in the first 3 months.

Wear flexible shoes or barefoot during pf loading exercises.

Is the special sock a Strasbourg sock for night use? If so, good, use that. 

Indoor shoes are helpful if you have hardwood. 

Other things you can do are get shockwave therapy done by a physio.
[jcfjx4f] (score 3, diepte 0) I had it bad. I could still run fine, but barefoot. Omg the pain. I rolled my foot over a frozen water bottle and a golfball, tennis ball. And a lot of stretching it on a step. If you can run without pain. Go for it. My doctor also said if it didn't get better, I could get a cortisone shot. 

Keep stretching it, though. I streached it around 20 times a day. 

Good luck!!!
[jcifb3z] (score 3, diepte 2) I just getting back into really training after PF. Oofos after my runs and first thing in the morning helped a lot. Keeping it just slow runs helped. Hope you get to run your marathon.
[jcfm6a2] (score 3, diepte 0) [Eccentric heel drops](https://www.youtube.com/watch?v=3tc0lN_bW5o). I usually do a set until it burns then switch, three sets each.
[jcgz3y9] (score 3, diepte 0) 1. Go see a dictor. 

2. don’t run through the pain. PF does not go away by ignoring it. 

3. As others suggested, strengthening your foot and foam rolling is key. Work your calves and soles to relief strain on your achilles tendon. 

4. Stretch. Everything from your hamstring down to your toes.
[jch83x3] (score 3, diepte 0) eccentric heel raise + foam roll your calf
[jcf57b0] (score 2, diepte 0) I experienced plantar fasciitis last year, excruciated pain first thing in the morning and was forced to take some time off running. Tried everything, eventually I started 'low dye' taping to support my arches - lots of tape! It seemed to work - I recovered and haven't had a problem since. Look it up on YT - it was a bit of a life saver.
[jcj92qv] (score 2, diepte 1) Yep I have one under my desk, beside my bed and in my work bag. So good for people with flat feet (or if you're weird like me, just 1 flat foot)
[jci8ay0] (score 2, diepte 1 OP) Thanks, I’ve been slacking a bit on my strength training.  Interesting about the anti inflammatory meds.
[jcjqa2f] (score 2, diepte 1) You make a very good point about posterior chain work to strengthen your lower/ rear half, hip flexors, glutes, and hams. If you sit a lot at work it really causes a big strength and flexibility issues. Your hip flexors get short and tight and glutes/hams get weak. I started doing BB hip thrusts, deadlifts, and cable pull throughs, etc.. and along with stretching my PF slowly vanished. Also I stopped getting a lot of small nagging injuries as well.
[jcjwndk] (score 2, diepte 2 OP) I’m a teacher and never sit down- I’m on my feet all day which I think adds to the problem.
[jck6qfz] (score 2, diepte 3) That is definitely contributing I to it being chronic I would imagine. But just for giggles, do a google search on the benefits of posterior chain exercise for runners. Its a weak point for alot of runners. It def made a difference. You dont have to go heavy either.
[jcf9k12] (score 2, diepte 0) Strengthen your foot. 
I had it before Chicago in 21. 
It’s not fun at all. 
I switched my daily casual wear shoe to vans or something with no drop and that helped strengthen it. But I also got a cortisone shot a week out.
[jchcvnu] (score 2, diepte 1) Seconded.  Doctor first. 

Your feet are too important to leave to rando internet advice.
[jcff33z] (score 2, diepte 0) A temporary fix is taping them with a rigid tape, like LeukoTape. The real way to fix it is slow down and strengthen your feet with specific exercises.
[jcfp9jd] (score 2, diepte 0) I had it on and off last summer, for me, the key was to listen to my body. If it was sore at all, I will not run. If it gets sore during a run, I'll stop. Usually goes away after like 4-7 days.
[jcfx78c] (score 2, diepte 0) Any chance you're training for Salt Lake Marathon? I have the same issue and it's stressing me out!
[jcgbyv5] (score 2, diepte 0) I've had minor PF a couple of times. Never enough to stop me running, but painful especially in the morning. The biggest thing for me that's made a difference is making sure my feet are warm at night by wearing socks to bed. It sounds strange, I know.
[jcgdkom] (score 2, diepte 0) I find this routine pretty helpful 

https://www.recoverathletics.com/share?id=98334763-3b64-465e-a9d6-dbbdb37fa551
[jch13lf] (score 2, diepte 0) I was recently hit with what I call the TOOTSY TRIO in my left foot: plantar fasciitis, Achilles tendinitis, and posterior tibial tendinitis.

Well, I’ve been dealing with the Achilles tendinitis for a year. Then recently the other two popped up.

25-30 MPW.

I made a tough decision 3 weeks ago to STOP running. But I’m running the NYC half on Sunday. So there’s that. Wish me luck. 

The pain is subsiding and I’m doing a lot of intrinsic foot strength, massage, ice. I will be ok for the marathon, but need to go back to the drawing board and PT again likely (was in PT for the PF &amp; AT for a few months until insurance cut me off) 

Best of luck to you and take the long term view. Acute injury is not worth it.
[jch9fen] (score 2, diepte 0) First, I'm no doc. PF has plagued me on and off for 2 years about 50+% of the time. A lot of doctors, pt, trying everything......it really killed me as running us a true center to my life. 
A lot of great recommendations here. 

First, if the pain is staying the same or getting worse - Stop running. You have 5 weeks and can't risk making worse prior or during your marathon.  Get off your feet for a week to 10 days and assess. I got so antsy - don't. I was able to get aerobics from the elliptical without hurting it. Also, certain plyometric exercises that didn't stress the PF helped. 

Long term after trying all in this sub - this is what worked for me:
1. Dry needling to create micro trauma to get it to heal and break up scar tissue. There is very poor natural blood flow to this area. 
2. Shock wave therapy - I just had 3 sessions a few weeks after dry needling. Mixed reviews from many on this and expensive which is why I didn't try after the first bout where dry needling alone worked - 6 months in. Found out my insurance cover it. It really healed me. It as well is supposed to create blood flow to the area long term. 
3. Short term - taping strategies worked great. Stay off your feet. Wear Oofos sandal's when needing to walk. I'm all about load therapy, rolling a ball, icing, stretching.... but you need to heal first. Lastly, mechanics can have huge effect on why you have so figure it out with a professional the , "why?" . Best of luck to you!
[jcirfcq] (score 2, diepte 0) This doesn’t sound like PF at all. PF doesn’t get worse as the day goes on — it’s at its worst when your feet aren’t warmed up, such as first thing in the morning. It eases up when you get the blood flowing and limber up but plateaus and stabilizes at a lower (but unpleasant) discomfort level as the day goes along. 

When I had it, I dreaded my first contact with the floor in the morning and my first steps after prolonged sitting, such as in a work meeting. 

I strongly encourage you to get in touch with a podiatrist.
[jih4w1m] (score 2, diepte 1 OP) I ended up dropping out.  Between foot pain and respiratory illnesses I was burnt.  I feel healed now and can run pain free after a little time off.  Taping and ibuprofen helped most.  I actually believe the arch pain was/is nerve related and not PF because I also had some numbness in my toes.  I started loosening my laces a bit and it made a difference.
[jihtbfq] (score 2, diepte 2) So sorry to hear you dropped, but glad to hear your pain is gone! Onward and upward!
[jci7yy7] (score 1, diepte 1 OP) Thanks I’ve started doing this today
[jcjxduc] (score 1, diepte 1 OP) The socks I ordered are Feetures and specifically for PF.  I thought they might be helpful to wear to work where I’m on my feet all day as a teacher. My job doesn’t help the situation.
[jci95og] (score 1, diepte 1 OP) I can run without pain right now.  It’s after and first thing in the morning it’s most painful.
[jci9ew1] (score 1, diepte 1 OP) No, sorry to hear that!  Best of luck to you!
[jci9pav] (score 1, diepte 1 OP) Thanks for the advice.  I’ve been using KT tape but will check out leukotape.
[jci9y5h] (score 1, diepte 1 OP) Thanks, good luck on Sunday!
[jigft4a] (score 1, diepte 0) How’d you do? I’m noticing the same thing 6 weeks out
[jclni8y] (score 0, diepte 0) This post has abolutely nothing to do with this sub. As everyone has said, go to a doctor/physio.

A lot of us, including myself, have been in the exact same dilemma and definitely sympathize. But no one here is going to be able to tell you what to do since everyone's specific situation is different and the treatments/outcomes are different.

Also, none of it has anything to do with shoes.

=== THREAD b29jm9 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-03-17  SCORE: 11  REACTIES: 37
TITEL: Who here runs barefoot? I mean really running with bare feet, the soles of the feet touching the ground. Am I the only one?
POST (source_id=post):
***Thanks everyone for your replies.***

From the group I understood that most people are running in minimalist shoes and not really barefoot. I too have VFF and I wear them casually and trail running (about once a fortnight). Never ran in sandals.

All my regular runs - 10k training and racing on the pavement and sprints/intervals - are done barefoot. I ran 10k in a race on Friday in 50 min.

I live in a warm desert area and can run barefoot all through the winter. But I can't run barefoot in the summer after about 8 am and until about 6 pm otherwise I could burn my feet (but you can't run in those hours in the summer in any case because of the heat).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eirc80r] (score 15, diepte 0) 100% unshod for almost 5 years.

50-70k per week although it took a few years to build up to that.

I started doing 1/2 of my runs in a [weighted vest](https://weightvestdeals.com/collections/mir-vest/products/mir-short-style) several years ago but stopped because I moved for a job and didn't want to haul the beast. I flirted with 36pds in the past but have started again at 9pds just to be safe(ish).

My normal routes cover concrete, asphalt, tended grass and a trail covered in those tiny rocks that still occasionally drive into my pads.
[eirlzo9] (score 9, diepte 0) 70% barefoot from April through October. About 300-400 barefoot miles per year.  I usually say "Skin on pavement" to mean really running with bare feet.
[eirqzfr] (score 7, diepte 0) I’m completely barefoot for six years now on trails.
[eirjvvo] (score 6, diepte 0) I run barefooted but wear shoes most other times
[eirb0c1] (score 5, diepte 0) I started trying it out last year. Will be doing it more this year. I am being a bit careful of how I do it and how far I run. I do run differently when barefoot, I think faster, but I don’t have the endurance to keep that pace yet. I can only run a couple miles barefoot.
[eirmo4d] (score 5, diepte 0) I'm about to re-start outside barefoot in a week or two when the ground thaws.  I was forced inside for winter, on a treadmill, with minimalist shoes because gym, but not at all the same.
[eircx0u] (score 4, diepte 0) Done my first few 10ks barefoot. I still run with my vibrams in my hands, just in case. :)
[eiru502] (score 4, diepte 0) 100% for 4+ years, nearly all paved roads.  If I'd need to run with anything on my feet, I'll just run another day...running shod has no interest for me. 

Living in the highest of the Appalachians means I don't get out as much as I'd like in the winter.  Summertime runs end up early morning before the sun heats up the asphalt.  I used to carry huaraches tucked into my waist band in case a race route had a punishing section of gravel or something, or road gets too hot, but never used them, so I leave them home now.

Your username reminds me of living on Tramway Blvd back in a day...this was well before I saw the light, and cast away my running clogs.
[eirtq7l] (score 3, diepte 1) Just in case ... you're mugged by the shoe bandit?
[eirdwfh] (score 3, diepte 0) Just started in January, but a neuroma is limiting me.
[eirdy8x] (score 3, diepte 0) I do, 99% barefoot. 
Generally only take sandals when the ground/asphalt is too warm..
Love it! 😁
[eiro7my] (score 3, diepte 0) Nope
[eir73a5] (score 2, diepte 0) 90% unshod from yearly 3000 km.
[eirbfje] (score 2, diepte 0) I'm currently running about 70% barefoot / 30% sandals.
[eit0xo1] (score 2, diepte 4) If only I was so smart that day 😆
[eirkkhj] (score 2, diepte 0) I’ve been barefoot for over a year now. It’s still a challenge to refine my stride but I’m so happy to be able to enjoy running in a new way.
[eis2ed8] (score 2, diepte 0) 100% barefoot running for eight years
[eit2oqs] (score 2, diepte 0) I do as much unshod as I can. That means that here in MN there are a lot of times when I'm simply not able to go unshod or I lose toes. I also live in a rural area and if I want variety for my runs I have to go out on super coarse gravel roads which I just can't do unshod.

I think of unshod as one of many running tools. I keep it up because it's a great way for me to be honest about my form. I've got a lot of bad old habits that like to creep back in if I don't do that. When I do put something on my feet it's a pair of Luna Origen huarache sandals that are pretty thick and comfortable over the roughest terrain. I've come to believe if you're using really thin shoes or sandals it's so close to barefoot I may as well just go barefoot. If it's so rough I can't do it barefoot I likely need something thicker like the tire treads on my Origens. That's Tarahumara reasoning according to Barefoot Ted who once showed up with thin rubber sandals in the copper canyons and they all sorta shook their heads at those saying "you might as well just be barefoot."
[eiu1c9j] (score 2, diepte 0) Been bareass barefoot about 7yrs now, doing around 30-50mpw on asphalt and concrete. Only time I wear shoes to run is when it gets over 115°F, or I run trail. Ran a 5k last weekend and took 4th. And I'm going to blame that on a respiratory infection that's had me layed up for over a week. I love it when they laugh before the race starts haha. 

You aren't in Vegas are you?
[eiuuuol] (score 2, diepte 1 OP) They can laugh 😆 as much as they want when you get results like that. 

Not in Vegas.
[ej0yi9p] (score 2, diepte 0) Actually, I do run fully barefoot and have not run any other way since I restarted, one year ago.
[ejpsj6c] (score 2, diepte 0) I run barefoot whenever I can.  I'm not allowed to run with no shoes during PT unfortunately.
[eis4uj7] (score 1, diepte 1 OP) Yeah me too, it's the little ~~since~~ stones (gravel) out of town that are too difficult.
[eiso7gn] (score 1, diepte 2) I could easily avoid that section (and often do) but I always go back for the challenge. Running on that crap is the best way to work on reducing contact with the ground. My knees/feet just fly up - because they have to!
[eisdsl4] (score 1, diepte 1) That’s interesting I’ve never heard of using a weight vest. Is it related to barefoot running?
[eisol7r] (score 1, diepte 2) I don't mention it very often on this sub (or r/advancedrunning) because most people think running with a weighted vest is a dangerous destroyer of knees. I suppose it would be if I was still heel striking...

Except for losing my balance and falling on my face a few times it has been nothing but positive for me. The extra weight adds resistance to my bounce and keeping my back/shoulders straight has strengthened my core without adding time or complexity to my workout. There are [cardio benefits](https://www.mensjournal.com/health-fitness/why-and-how-you-should-work-out-weighted-vest/) as well but those are harder to "feel" and quantify.

The common wisdom says to never put more than 1/4 of your total weight in the vest for any exercise. I was planning on topping out at 42pds before I stopped using it and getting to that point is one of my goals over the next year (or two). My vest came with 60pds of weight.
[eisolu2] (score 1, diepte 3) Here's a sneak peek of /r/AdvancedRunning using the [top posts](https://np.reddit.com/r/AdvancedRunning/top/?sort=top&t=year) of the year!

\#1: [Official Yuki Kawauchi Winner Upvote Party](https://np.reddit.com/r/AdvancedRunning/comments/8coq1q/official_yuki_kawauchi_winner_upvote_party/)  
\#2: [Eliud Kipchoge crushes the Marathon WR in 2:01:39 (previous record set in 2014 - 2:02:57)](https://np.reddit.com/r/AdvancedRunning/comments/9g9c19/eliud_kipchoge_crushes_the_marathon_wr_in_20139/)  
\#3: [2:18:26, OTQ, 2nd, $1,750 - CNO Indianapolis Monumental Marathon](https://np.reddit.com/r/AdvancedRunning/comments/9uq904/21826_otq_2nd_1750_cno_indianapolis_monumental/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| [^^Contact ^^me](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| [^^Info](https://np.reddit.com/r/sneakpeekbot/) ^^| [^^Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/afd0dd/blacklist/)
[eis4ybr] (score 1, diepte 1 OP) Seems that quite a few people do that. Chuck those shoes away :)
[eisxwtx] (score 1, diepte 2) Sure, I'm from the Netherlands... During winter time I go for shorter (BF) runs. 😉.. In summer time the local asphalt was melting because it was so warm, I wear sandals ever since because it was sooo painful. 😅
[eisytyf] (score 1, diepte 3 OP) I just got early morning or late afternoon to avoid getting burnt. The road cools quite quickly once the sun is low.
[eis4ytd] (score 1, diepte 1 OP) Me too. Cool
[eis4baz] (score 1, diepte 0) I do!
[eisnh6i] (score 1, diepte 0) Unshod runner for nine years so far.
[eisw328] (score 1, diepte 0) I do most of my runs in minimalist shoes but do an occasional (~once a week) barefoot run to remind myself to keep my feet light on the ground. I find that barefoot is pretty limiting with my local terrain since there is a lot of loose gravel that I have to slow down on, as well as some areas of super gritty sidewalk.
[eiu1ck2] (score 1, diepte 1) > bare ass-barefoot

***

^(Bleep-bloop, I'm a bot. This comment was inspired by )^[xkcd#37](https://xkcd.com/37)
[eiuxj6h] (score 1, diepte 2) Bummer, like many of us here I'm sure, I'm the only one of me to run with. I know a couple people that will run a barefoot mile here and there. But it's like a huge even in their life. I think it would be fun to mob some races and meet ups like a bunch of Hobbits.
[eisa96y] (score 0, diepte 0) I dont want callus okej?

