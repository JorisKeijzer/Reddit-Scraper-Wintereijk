# Label-batch batch_0348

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
Schrijf het resultaat naar `batch_0348.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1o7er5d, 15khqit, 1qqqbes, 18s0btr).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1o7er5d ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-10-15  SCORE: 7  REACTIES: 35
TITEL: Foot Pain
POST (source_id=post):
Hi All, 

I have pain in the above highlighted region for the past 4-5 months now. In the last 1 month the pain has become more sharp and intense, on a scale of 1-10 its at about 7. 

I have been wearing barefoot shoes for the past 1.5 years (xero) and have also been running consistently in them, I call myself a new runner with a years experience. Max i have run in my barefoot  shoes is 14kms/8 miles and have switched to normal cushioned shoes for the last 1 months due to the foot pain. 

Anyone experienced anything like this before and can please share what you did for rehab would be really helpful. 

Im not sure if I should continue wearing the barefoot shoes or avoid until the said issue is resolved.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njnkk16] (score 8, diepte 0) Mortons neuroma possibly .... I had mine removed a few years ago
[njnb66d] (score 6, diepte 0) Whenever I get pain like this my go-to strategy is to go super light on it for about two weeks (but still move it around, don't lock it in place), and then after the two weeks gently ramp back up the volume.

My theory as to why most of these pains occur and get healed in that time frame is because of minor stress fractures that get healed by calcium calluses.
[njn8sef] (score 3, diepte 0) Pain like this started yesterday for me after daily driving a 13kg back pack while being an heavy dude wearing vivos. It happened before, it always go away with enough resting, for me the key is to not force through bone pain like this. I have remove the weight in my backpack, i will walk less and may add some padding in my shoe to let it fix itself. 

I can keep you updated if you want.

Good luck mate
[njnayv9] (score 3, diepte 0) Possible a pinched nerve. You should get some images of your foot to rule some things out.
[njnjsq6] (score 3, diepte 2) You might have to go lighter and do zero running for a bit. Only walk on it when you absolutely have to. Then start ramping up with your 3km or so runs.
[njnh8s4] (score 3, diepte 0) Look up metatarsalgia
[njpfjla] (score 3, diepte 0) I had a stress fracture in that location many years ago. Hope you get an X ray if possible? Doesn't always show a stress fracture but sometimes can. For me, six weeks rest and then a gradual resumption of activity worked well and I have not had that issue again. Good luck!
[njptmpb] (score 3, diepte 0) Try a met pad or a wider toe box for a bit - it took pressure off that exact spot for me.
[njo6gaw] (score 2, diepte 2) My pain is more on the big toe side. I think it's metatarsalgia. 
I'll keep you updated.
[nka3q2l] (score 2, diepte 2) The pain is 100% gone since yesterday. 
I've removed the weight from my backpack. I've added a LOT of padding inside my shoes, i even sometime took my car sometimes  instead of walking. I can't go back to my regular shoes because my feet are bigger since I switched ...

I hiked 8km yesterday in barefoot shoes (half of it in huaraches) and there is no pain to be seen. 

If it is not too late you need to rest, running 3km is not resting in my book. You can do other sports than running while you let your feet rest. 

Good luck, keep me updated if you don't mind.
[nkalzvc] (score 2, diepte 3 OP) That's great, and I'm happy for you. Yea, i will let it rest for the next week and see if it makes any difference. Will sure keep you updated. Thanks.
[o02q739] (score 2, diepte 5 OP) Hey...the feet doing ok...i gave it some rest from running..the doctor couldn't find anything serious with the xray and examination.

The pain has definitely subsided but id say its still there about 20-30% and I consider that still on the higher end. As if now slowly getting back into running to see if the pain increases. 

Also the doctor advised to switch from barefoot shoes to regular shoes l, so ya have done that as well.
[njnk1qe] (score 2, diepte 2) I'd be curious to know what they say, please update us if possible
[njomjwl] (score 2, diepte 4) It means it will be free. sorry im not from USA
[njnckwe] (score 2, diepte 1 OP) I have been taking it easy with no long runs for the past one month, but the pain persists. Max i have run is 3kms. I suspect the same issue described by you regarding stress fracture.
[njnkpe7] (score 2, diepte 2) Also I can't believe I forgot to mention strength training. That's a huge factor in pain. The stronger you can make your feet through all its ranges of motion the better.
[njqr1ls] (score 2, diepte 2) This is the exact spot for Morton's neuroma.  Another symptom would be any numbness or tingling in the toe.  Mine resolved over a few years with occasional cortisone shots.
[njnyugm] (score 2, diepte 0) Had pain in the exact same spot after about 4 months of barefoot running. Jumped in way too fast running unshod and in Xeros. Would take a week off then back at it, rinse and repeat. Finally pushed it too hard all at once, foot swole up like a softball. X-ray showed a stress fracture because I was over pronating and that spot was taking the brunt of the stress on the fore foot strike. Could be your issue, maybe not, but definitely get imaged.

Calves and small feet bones took the most pounding when I first started. It’s tough when you first start to dial it back, but it’s worth it in the long run
[njo1p1a] (score 2, diepte 1 OP) Yea, it looks like it's somewhat similar to what you've been through. Will get the MRI done and report back with the exact diagnosis.
[njpbe8c] (score 2, diepte 0) I’ve seen a few comments here mentioning Morton’s Neuroma. If it is…
My dad has Morton’s Neuroma. This is what he does to relieve the pain:
1. Wear padded shoes
> obviously this goes against the whole idea of barefoot shoes. Regardless, he does this so I’m putting it here. It helps him a lot. He can’t walk without wearing shoes because it hurts so much, and the more padding, the better.
2. Wide toebox shoes
> previously he wore the dreaded traditional shoe. If you can wear *wider* shoes, you’re less likely to squeeze the nerve. 
3. Toe socks 
> he’s found that if you can put something between the toes directly forward of the problem nerve, it helps him a lot. I once saw an Amazon review for toe socks that mentioned it helping someone’s Morton’s neuroma. I told him about it a single time. He’s been wearing toe socks ever since. He no longer wears his normal socks. He is *all in* on toe socks, which I find ironic because he doesn’t wear barefoot shoes.
4. Toe separator
> not for all the toes. He wears these in between the toes directly forward of the nerve pain.

My thoughts:
If this is Morton’s Neuroma, you should evaluate your choice of shoe. Now, I don’t actually run in my barefoot shoes (I don’t run; I need to). But take this with at least a grain of salt:
Xero’s are narrow for barefoot shoes. So are Vivos. Personally, I’ve never bought either Xeros or Vivos because my first shoe was a Whitin and I wanted something wider after wearing them out. I found an online graphic showing barefoot shoes toebox size and width for like 40 companies, and it showed that Vivos and Xeros weren’t much wider than the Whitins I was wearing. Unfortunately, I don’t have a good recommendation for barefoot runners since I don’t run (I need to), but hopefully something I’ve said helps.
[njqlnbp] (score 2, diepte 1 OP) Thank you for your detailed response. Will be going to see my physio in a day to see what the exact problem is and report back. Hope it's not MN
[nkbji70] (score 2, diepte 2) That area only got me when I started loosening up and getting somewhere with my toe spread. My right foot pretty much immediately had a full spread, like a hand but its taken some time for the left to do it. When it began to spread, I began having some pain in that area but it went away with some rest. When I began barefoot shoes and running. Walking to the bathroom in the morning was horrid, or getting up after some time sitting. This was a 2 year process until I felt really good all the time. My only suggestion would be some time off running and really digging into the mobility work. After my first year I was getting messed up bad from running so I took a year to really try to fix my imbalances. After that I began running again and really focusing on not having pain while running. If I had pain that wouldnt quit, something is not going right and I was kind to myself in that respect and walked home. I struggled with this in the past because no matter how bad I felt id press on, figuring in time it would get better. That was not the correct approach and you should feel good when you run with the occasional ouch and ooo but nothing chronic. This is how I worked through it. Wish you the best!
[njn9jud] (score 1, diepte 1 OP) Yes please, do let me know if it gets better. Thanks a ton.
[nzm6zze] (score 1, diepte 4) How are the feet doing ?
[o02uk7f] (score 1, diepte 6) Good news if it is going better ! And yes as I said in my previous comment I also had to add padding to my shoes for the pain to go away. Why would you not wait for the pain to be gone before running again ?
[o02xh4f] (score 1, diepte 7 OP) I mean im still barely running...just started with doing 1km or max 2 as warm up...not sure if thats considered running 😅. But yea ill take your advice and stop running until the pain fully goes away. Thanks a ton.
[njnbt4a] (score 1, diepte 1 OP) Yes, I'll be seeing my physiotherapist to get it checked out in 2 days. Most likely, I will be asked to get an MRI done by the physio.
[njnnh1h] (score 1, diepte 3 OP) Yes, sure.
[njnpnmp] (score 1, diepte 2) Sounds expensive
[njnrwor] (score 1, diepte 3 OP) Luckily, my insurance covers MRI and physio sessions as well.
[njnnpik] (score 1, diepte 3 OP) Got it...thank you.
[njno75k] (score 1, diepte 1 OP) Had no idea what this was. I just looked it up. Will have to check with the physio and see if it's this. Although I doubt it's this severe , I will keep you posted in case it turns out to be MN. Thank you
[njnvkbw] (score 1, diepte 1) What was the process to have it removed?
[njo2gpz] (score 1, diepte 2) My dad has Morton’s Neuroma. The fix is literally go in and killing the nerve.
[njp2rty] (score 1, diepte 3) Cutting the nerve
[njsr227] (score 1, diepte 2) Cutting the nerve. Terrible pain while running and immediately after zero pain
[njue32h] (score 1, diepte 1) How was your process? I've had one for 10+ years, researched removal, had appointments with an orthopaedic surgeon, turns out (at least back then) that the statistics were 20% chance of improvement, 20% chance of ending up worse off - wasn't painful enough for me with those odds.
[njp477v] (score 1, diepte 0) read the egoscuebook from the library
[njriu7p] (score 1, diepte 1) I have morton's neuroma and for me it hurts more when I wear Altra's (with padding) then real barefoot shoes. So for me padding actually makes it worse.
[njtgsut] (score 1, diepte 2) That's interesting to hear. Thank you for sharing your experience! Hopefully all this can help OP.
[njqlosv] (score 1, diepte 1 OP) Will do. Thank you
[njqb04s] (score 1, diepte 0) You need to rest it. It will go away. I switch to my altras when this occurs and that usually fixes the problems. You’re probably just going too hard.
[nk0c5vz] (score 1, diepte 0) Did they tell you what it was?
[nk0d4dq] (score 1, diepte 1 OP) Hey, I haven't been to the physio yet. Have an appointment on Monday, will confirm after that.
[nk0d6h0] (score 1, diepte 2) ✅
[nkbb3tm] (score 1, diepte 0) Are you exercising to improve your ankle/hip mobility? You cant just run without fixing that in the process. Just going to reinforce the imbalances you have.
[nkbbinx] (score 1, diepte 1 OP) Hi, yes, I have been working on strengthening my calf muscles, tib raises, streches, and mobility work.
[nkbliw4] (score 1, diepte 3 OP) Thanks a lot...yea. I guess we struggle sometimes to take it easy even when we know it's not good for the injury. Have to really make an effort to fully focus on rehab and stay away from running until the issue is fully fixed. I love running, and staying away from it is kind of a bummer as I had conditioned myself with a decent baseline for my long runs...its take a year of consistent running to get to this stage which I feel like im losing due to this injury. 

Anyway, it's part of the game, and recovery and rehab are equally important, so im going to focus my attention there for a while.
[nkbn3s6] (score 1, diepte 4) Well if its some encouragement, it took me no time to get back to the level I was at. Building is the hard part. Now I'm running all the time pain free and making consistent good progress. I promise if you take it seriously it'll pay off. I understand how you feel very well.
[nkbnnt2] (score 1, diepte 5 OP) Thanks, that does make me feel better. Will definitely take the rehab seriously.
[nkbbx45] (score 1, diepte 1) Look into ATG/kneeovertoes

=== THREAD 15khqit ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-08-07  SCORE: 30  REACTIES: 35
TITEL: Xero shoes insoles slip
POST (source_id=post):
Hey. I just got my pair of xero mesa trail shoes. 
However after a few minutes of walking they felt weird. Coming home I saw why. The insoles are slipping to the back. Anyone else experienced this ? 

I was just normally walking not even running or anything.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jv5av7e] (score 26, diepte 0) I has the same problem with mine.

I ended up removing the insoles.
[jv5auui] (score 17, diepte 0) That’s very common defect in minimalist shoes.  I had the issue in Vivos and Bohempias.  Double sided tape solves all your problems.
[jv5wqsw] (score 13, diepte 0) I contacted Xero about this and they sent new insoles that don't slip.
[jv5kbwq] (score 7, diepte 0) I also removed my insoles on all Xero models I own.
[jv5t17w] (score 6, diepte 1) Same here: the insoles kept and sliding out.
I ended up removing them as well. I was not so happy at first, but I actually like the shoes better without the insoles now.
[jv6cqwp] (score 6, diepte 1) What are the insoles like that they sent you? Stiffer? Thicker? I'm having this problem as well and would like insoles for my longer days on trail.
[jv8w06i] (score 6, diepte 1) That’s interesting. Why wouldn’t they just put the correct ones in there to begin with if it’s been an issue. Still love the shoes though.
[jv5hkq8] (score 4, diepte 0) I have the HFS & the Mesa, the latter's insoles never budge & the former's rode right up and out of the shoe even though the 2 designs are almost the same!

Solution was a few dabs of superglue on the underside of the insoles, never had a problem since & less risk of a sticky mess than double-sided tape mixed with sweat.
[jv5df20] (score 3, diepte 1 OP) Hm thanks for the advice. 

However not sure if double sided tape will work that great, as I will use them on hikes and I always remove my insoles so the shoes can properly dry if they get wet (rain, river, sweat).  


But I'll give it a try.   


Good to know that I am not alone with this :D
[jv5ea6d] (score 3, diepte 2) Carpet tape along the whole bottom is very sticky and has lasted several in and outs for me.  Not as many as it sounds like you do but it’s worth a try.  Before the carpet tape I put in a different insole brand and that also worked well.
[jv6dmgg] (score 3, diepte 1) Wait are the insoles different from the stock ones?
[jv6lzv9] (score 2, diepte 1) Ditto! I have the Mesas and have this issue as well... None of my other Xeros have this problem. Super frustrating!
[jv6f0pd] (score 2, diepte 1) They are slightly different. i think they're cut a little larger and the shape might be a little different.
[jv7p0gi] (score 2, diepte 0) Happened on a pair of HFS for me. Xero sent a replacement, but I put normal double sided scotch tape on the existing ones while waiting and that actually stopped it.
[jv8w74y] (score 1, diepte 2) Had the same issue I posted in the top of the thread. I just used some baseball bat grip goop just put a little bit on the bottom of it very minimal don’t feel it never had a problem again. The double sided tape seems like it would add more to your shoe.
[jv7j2nm] (score 1, diepte 1) I think the insoles are often an afterthought since so many people take them out anyway.
[jv5vtlw] (score 1, diepte 1) Super glue here as well.
[jv6arp5] (score 1, diepte 1) Same here, pea sized or less on the heel of the insole worked a treat and can be removed later on if you need to take it out to clean.
[jv6s4w5] (score 1, diepte 2) I probably went overboard with the superglue but exactly this!
[jv5osg3] (score 1, diepte 0) Try a grippy spray paint
[jv6b0er] (score 1, diepte 0) I've had this with a couple of my barefoot/minimalist shoes, a bif of superglue fixed it
[jv6kk7c] (score 1, diepte 0) I just used some gorilla glue in mine. By the time I would need to worry about the wear on the insoles the entire shoe is busted anyway.
[jv71lsh] (score 1, diepte 0) yep, i’ve had this problem with my 2nd pair of prios, but not the first. when i phoned to ask why this might happen, they offered sending me a second pair. i compared them to the first, and they’re quite similar. also they recommended using a piece or two of double stick tape. i just removed them. my mesa’s don’t do this. i suspect slight manufacturing differences.
[jv74vr6] (score 1, diepte 0) My prios did this and I just super glued the edges into place, no problems since
[jv7s7iw] (score 1, diepte 0) A little late to this thread, but double sided tape solved my insole slip issues. Had the same thing with my Whitin’s, just the left shoe. Taped it, and hasn’t happened since.
[jv7wyc1] (score 1, diepte 0) Throw them out lol
Unless you have a low volume foot and need less space inside the shoe, there's no real reason to use the insoles.
[jv8ya6e] (score 1, diepte 1) I have a low volume foot and it's a huge pain in the ass for all footwear.  I'm trying the tape option.
[jv87n1j] (score 1, diepte 0) double side rug tape
[jv8dlot] (score 1, diepte 0) New to barefoot shoes and curious what the insoles are for. Do you wear xeros just for the toe box? Are the insoles minimal?
[jv8m17y] (score 1, diepte 0) This happened to my HFS three times on their maiden voyage.  All throughout that run, I thought HFS stood for "highly frustrating shoe".

A loop of gaffer's tape under the insole solved it for me.  Plus it's removable for when you get caught in rain/puddles versus superglue.
[jv8vxwq] (score 1, diepte 0) Yep I have those same exact shoes I really like them. First time I ran with them. They did the same thing curled up and back. Ended up putting a little “spider tack” that my kid uses for his baseball bat on the bottom hasn’t moved since. 👍🏻
[jvhru6p] (score 1, diepte 0) Nick with Xero Shoes here! We are sorry to hear that you are having issues with your insoles! Definitely reach out to our support team at [support@xeroshoes.com](mailto:support@xeroshoes.com) with your order information and they should be able to get you some fresh insoles that won't slide.
[mc6x2f1] (score 1, diepte 1) I jut emailed about my Scrambler Mids that do this.
[jx4id0u] (score 1, diepte 0) I taped my soles to the bottom of my shoe.
[lq9k17d] (score 1, diepte 0) Tengo varios modelos de Xero. El problema es que las plantillas de algunos son resbalosas por abajo, como de espuma. Las que son de goma por abajo no se resbalan.

=== THREAD 1qqqbes ===
SUBREDDIT: r/BarefootRunning
DATUM: 2026-01-30  SCORE: 40  REACTIES: 35
TITEL: What happened to my Plantar Fasciitis?
POST (source_id=post):
I’m so confused right now and wanted to share this to see if anyone has experienced something similar.
I transitioned to barefoot shoes about two years ago. Everything was going fine until I ran a 2k local race about 9 months ago. The very next morning, I woke up with severe Plantar Fasciitis (PF). I’ve had it ever since. For almost a year, I haven't been able to run long distances; I’ve had to stick to light walks because stepping properly has been impossible.
 Two days ago, the elevator in my apartment building broke. I live on the 10th floor, so I was forced to walk up and down 10 flights of stairs about 4-5 times a day.
Yesterday (Day 3), I woke up and my legs were wrecked. My quadriceps sore and stiff, my calves were aching, and it hurt just to get out of bed. I braced myself for that dreaded first step preparing for the usual sharp pain in my heel and arch.
But there was nothing. The pain was gone.
I haven't been able to distribute my weight evenly for almost a year, and suddenly the PF pain has vanished. I’m honestly baffled. I’m scared to go jogging long distances, since that’s what caused the issue in the first place, but I can’t believe the stairs might have fixed what months of rest, youtube videos, watching dozens of channels, stretches, balls, rollers, petra fisher. I just wanted to share my personal experience, it may work for someone out there

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o2irg5g] (score 35, diepte 0) Hmmm pretty interesting. My guess is you inadvertently targeted a weak link that in your case may have caused problems down chain. It’s like how a lot of people get knee pain, target the glute med/max and get pretty instant relief (if this is their weak link). Sounds like your feet could’ve been overworking to stabilize and compensate for under recruited muscles. 

*Not a doctor* just enjoy learning about the subject.
[o2j7hsd] (score 16, diepte 0) I'm an LMT. Stairs target calves and quads a lot. Calves are a huge part of pf. The tendons and fascia that cause the pf come from the calves, so by strengthening and lengthening those, you've helped your pf.
[o2j7sj5] (score 8, diepte 0) Maybe walking upstairs helped stretch out your calves/Achilles. But congrats the PF is gone...I'm gonna walk some stairs now
[o2j7stt] (score 7, diepte 1) This makes sense but in two days how much strength can be built? I wonder if it's more likely something(s) in the chain got stretched by all the stair stepping in a way that they weren't by the exercises? 

*Also not a doctor. Armchair physio at best!*
[o2j9tyn] (score 7, diepte 2) Right so rather than increasing strength, you would improve neuromuscular connection which is more so what I’m referring to. 

Strengthening is great and necessary, but you can think of it more as how you are actually using and activating muscles. Like you said you couldn’t distribute your weight evenly for some time. This can develop or be a result of compensatory movement patterns. By targeting the muscle activation patterns themselves, you hit the root of the problem. All the stretching, foam rolling, and fascial work in the world won’t fix a compensatory movement pattern (for most). It’s input and feedback that teaches the body how to move properly.
[o2jc9xm] (score 6, diepte 1) I struggled with pf and then more generalized foot, heel and ankle pain for nearly 2 years. After seeing an assortment of practitioners the things that turned it around for me were calf raises, and dynamic calf stretches. Took me longer than OP but I've been able to increase my running volume while staying pain free.
[o2m9uxm] (score 4, diepte 2) Think of it more like a super tight muscle getting stretched out and allowing normal motion.

Not sure of the timeline, but this is probably a day or 2 of relief and is just and indicator of what needs to be done to get PF completely under control.
[o2k49ye] (score 3, diepte 3) This makes sense to me - I have knee/hip pain that is solved by glute exercises. I skipped the gym and my physio exercises (mostly activation) since I was sick and the discomfort crept up on day 4, with pain on day 5. 

The same day I decided to do my physio stuff at home, very light glute work since I was still sick and didn’t want to infect the gym. The next day the pain has dulled!
[o2l1ri6] (score 3, diepte 3) I agree with this. 
Just want to add that OP shouldn’t religiously stick to doing the same. Some people who pay a lot of attention to their movement patterns while trying to fix an issue can start overdoing a movement after discovering that it made a sudden impact on a compromised area. Notice the change, observe the weak spots, listen to the pain and target wisely.
[o2ja0gr] (score 3, diepte 1) I don’t believe you can build street that fast. But you might have softened some tight muscle that wad causing the PF. 
Also I’m definitely not a professional, just someone that have been running like this  for a while
[o2jlgyd] (score 3, diepte 1) My son had the. He got rid of it by wearing toe spreaders.
[o2jio6x] (score 3, diepte 0) This is what happened to mine. Struggled with it for a year and a half, fully transitioning to zero-drop shoes after the first year. One day 3 years ago I just woke up and it was gone. Hasn't been back since 🤷
[o2t1grn] (score 3, diepte 0) I’ve found links in myself between calf strain and overcompensation in quads that can leave me susceptible to plantar.

Stairs or whe I’m doing a lot of elevation on a hike with big steps (similar to stairs) is where I’ve gotten my glutes/hamstrings activated, and it really helps to balance the plantar issues.

Your issue may just have been something was out of sorts and you recreated the neurological connections for how your body ought to work. You may also need to do som maintenance if it shows up again in a few days. I’d recommend working those muscles on the posterior of the leg.

My guess is the really sore quads is from getting them *stretched* out, not overworked. Like how yoga can have active stretching that helps create flexibility and body balance.

If you want real answers for your own body go to a good PT who understands all those connections  and have them assess it.
[o2nn1lb] (score 2, diepte 4 OP) thanks will do!!
[o2mciqr] (score 2, diepte 2) Not strength, but activation of specific muscles that have not been working as they should.
[o2o96rp] (score 2, diepte 2 OP) thats why im confused, and came on here to ask everyone. im on day 2 no plantar fasciitis has not came back no arch pain or heel pain. my quads are still aching and soar my calfs still a little soar, not as bad as yesterday, elevators are working again no stairs in 2 days
[o2j2ffj] (score 2, diepte 0) Something similar happened to me on the weekend.  PF for months and then really flared it up playing sports on the weekend and then it’s quickly subsided since.
[o2mfa6b] (score 2, diepte 3) Gotcha, yea stretching/lengthening is one thing but strengthening in 48 hours was what I questioned
[o2nndur] (score 2, diepte 1 OP) got it! thanks!
[o4arn7k] (score 2, diepte 1) Would you get the same benefit from doing calf raises?
[o2kkh24] (score 2, diepte 0) Bodies are wild. My guess is all those stairs finally loaded your calves and feet in a way that woke up/supporting muscles instead of babying them. Sometimes PF calms down when we gradually strengthen, not just rest and stretch. Super cool that it worked for you.
[o2ltmx1] (score 2, diepte 0) The calves are a huge part of PF and I think you stretched them and got the muscles working more than before.
[o2mp9hh] (score 2, diepte 0) I had terrible plantar fasciitis for 2 years. When it first came on. I took 6 months off of running and it didn't help at all. Did not get one bit better. So I started running again beginning with a half mile run. I slowly increased the distance to three runs of 6 mi and the plantar fasciitis was still there. No better, no worse. Then one day I woke up and it was completely gone. It was like flipping a light switch. One day It's there like usual and the next day gone. It's been 18 years since that time and I haven't had a single flare up since. 12 of those 18 years I ran in in shama warrior sandals. Super thin minimal sandals. Probably strengthened my feet.
[o2npyu3] (score 2, diepte 1 OP) exactly!!!! so im on the 10floor and my groceries from walmart were delivered i made like 3 trips up and down non stop, my legs were wrecked, the following day i was doing laundry and i use the public laundromat here in the building wwhich is in the 1st floor i made like 2-3trips the 10 story building up and down, i think people underestimate how much work is 10 floors LMAO, but yeah  it worked for me
[o2n8i29] (score 1, diepte 2) In two days those series of motion strenghted the weak links, and good thing he didn't wear anything thick sole or pointy
[o2n8ydy] (score 1, diepte 2) When I banged my knee last year, just two days of physical therapy already made a world of difference. I wasn't back to _normal_ for a few weeks, but I was back to dancing. (I did have to learn some better dance technique for a few steps to get all the way to pain-free dancing for 3-4 hours a night.)
[o2pjboq] (score 1, diepte 3) Enjoy your wins!! 🤣
[o2o7z7q] (score 1, diepte 1 OP) damn that intresting, i learn so much everyday, thank you for your input, i really appreciate it. you may be right tho. thank you!!
[o4awesp] (score 1, diepte 2) Yes calf raises are great, just make sure youre stretching and rolling out as well.
[o2jauwg] (score 1, diepte 0) I wish I could wake up one day to not having plantar fasciitis pain.
[o2k4wmy] (score 1, diepte 0) Ive been taping my foot w KT tape w videos on YouTube.  Highly suggest taping!
[o2nomzp] (score 1, diepte 1 OP) ehh i really didnt feel a difference i have a pile of KT tape empty boxes in my closet lol, this morning i didnt have to apply any, thank goodness
[o4s8hex] (score 1, diepte 1) This comment broke rule 1.
[o2n84ps] (score 1, diepte 0) Oh my God I just remembered that's what fixed mine, and I went up and down the stairs carrying stuff, of course I hardened my abs to make sure I don't hurt my spine and tried to slowly and surely use my legs too to lift but yes, that's actually what eventually fixed them.

This post is important to understand how to fix plantar fasciitis
[o2nmcgb] (score 1, diepte 0) Maybe activated lazy calf muscles and trained them to take load. I've found that isometric heal raises fix my bouts of pf.
[o2pk9xa] (score 1, diepte 0) Never use the elevator again and I think you have a good recipe to keep PF away
[o2ucsfj] (score 1, diepte 0) It’s time to make the YT video, write the book, and go on the book tour! 😜
[o2ydtbg] (score 1, diepte 0) I had really bad plantar fasciitis a few years back and nothing fixed it until I came across a video on YT that talked about the cause being related to the large toe needing to be spread to relieve the pressure (I wore a lot of pointy trainers like Reebok classics at the time and just pointy shoes in general that probably caused it). I gradually made the switch over to wearing barefoot shoes after that and just walking around barefoot at home and it’s never come back. Not sure if I can post links in here, but the YT channel is called correcttoes (really old video from 12 years ago on plantar fasciitis) I know it doesn’t really answer your question of how walking up and down the stairs helped to fix your issue, but just though it might be helpful to anyone here that still suffers from the issue.
[o357y1v] (score 1, diepte 0) Maybe it will help someone. Rolling small hard ball under the feet for hours in the office helped me with years long PF.
[o361dj2] (score 1, diepte 0) I noticed that when I do seated calf raises, my plantar fasciitis goes away or feels better for a few days. I’m thinking that working the soleus muscle is what’s doing it. And you going up the stairs are probably activating the soleus quite a bit as well as the gastrocnemius.
[o392mow] (score 1, diepte 0) I experienced the same thing.  Since then, I go out of my way to use stairs and do heel lifts on each step.  It has been like a decade of this and PT has never reared it's ugly head again, ever.  I recent unrelated xray which happened to capture my heel and a spur was noted by the Dr. My guess is strenthinging support muscles and moving/stretching fascia and other soft tissues.
[o3d2t2c] (score 1, diepte 0) Try toe separators
[o2jp21n] (score 0, diepte 1) How much strengthening can you get in 2 days of stairs though?
[o2jzgbu] (score 0, diepte 0) It tore
[o2lm64b] (score 0, diepte 0) Post of photo of your toes. The temple will be the answer.

=== THREAD 18s0btr ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-12-27  SCORE: 31  REACTIES: 35
TITEL: Looking for a pair of shoes for working 6 days a week 12 hour days
POST (source_id=post):
I'm in search of a pair of shoes for my first job in security. The site I work at is currently under construction, and the terrain is pretty rough with shitty gravel. The security job entails 12-hour days, four days a week. In addition to that, I work at Wendy's for my other job, and my tasks there are quite varied. I put in 12-hour days, two days a week.

I'm looking for a pair of shoes suitable for everyday use, such as walking the dog and going for a run. I'm a 5'7", 160-pound male with a regular shoe size of 9. Ideally, I'd like the shoes to be as inexpensive as possible while still lasting for a considerable amount of time. I tend to be hard on my shoes, and my insoles wear out frequently.

According to the shoe specialist near my house (I'm not sure of the medical term for his profession, but he helps with foot-related issues), I have a high middle arch, and I naturally point my feet outward.

And with good warranty for the shoes if possible I had Zappos boots for a while with a 1 year warranty
And really need steeltoed for my security job and preferably for all shoes as I hit my toes a lot and can just do with composite toed as well

Thanks a lot!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kf4a5w8] (score 111, diepte 0) Any shoe or boot you wear 6 days a week is going to get absolutely destroyed. 

If you can’t afford 2 nice shoes you’d be better off to go with 2 mid level or mediocre shoes than one nice pair so you can have some dry time inbetween. 

The moisture from constant wear every single day will cause premature breakdown.
[kf4aepj] (score 42, diepte 1) Came to say this. Two pair of Sketchers will serve you better than one pair of almost anything, because switching shoes daily will greatly enhance the longevity of both.
[kf4g8lb] (score 30, diepte 0) I'm a letter carrier, so I'm also walking all day. You say you want your shoes to be inexpensive, but trust me you want to take care of your feet. You want to do what you can to reduce chances of plantar fasciitis, or other foot problems that will be painful, expensive, time consuming to treat and could take you out of work. You might speak to a orthopedist about your high arch, they might recommend a custom insole.

&#x200B;

I have been very happy with New Balance 928V3. I also agree with lawlessninja that you really should buy two pairs so you can rotate them and give them time to dry out.
[kf4cluv] (score 21, diepte 2) You say you want them to be as inexpensive as possible but honestly mate this isn’t the sub for that kind of stuff.

This is the sub where people presumably have more disposable income and want something that will last and last and last and can be resoled and cleaned up for years and years but that comes with a pretty high price.

As far as midrange inexpensive I’d just keep doing what you’re doing. Going with what’s on sale via Zappos or whatever. 

I’ve found a lot of the 5.11 and Under armor boots can be had on sale relatively cheaply that will fit your budget. I can usually get 6-9 months out of a $70 pair if I’m not rotating them in and out. 

The tread is usually the first thing to wear out on the cheaper boots I’ve noticed. 

I’ve rocked some thorogoods that lasted about a year. Tread was still good but the fabric was looking tattered and worn along a decent bit of the sole such as where the toes bent as I didn’t go leather with that one.
[kf4t2af] (score 10, diepte 1) My granddad always said that there are three things you should never skimp on: shoes, tires, and mattresses.
[kf4bjsc] (score 7, diepte 1 OP) Yea that's why I asked for multiple shoes, not sure if I have to go for the same pair, I need multiple shoes certainly due to 2 jobs, and one is just a construction zone without patrolling and one is Wendy's got any ideas?
[kf5ohj8] (score 7, diepte 2) “Never cheap out on anything that separates you from the ground.” Good advice. (r/officechairs too!)
[kf4hy06] (score 7, diepte 0) I’d suggest buying from REI because you can return any shoes you buy there for up to a year and you sound young, which I mention because you don’t know yet what types of shoes are best for you. When I started working, I had to walk a mile to public transportation, stand for an hour on public transportation, walk a mile to the school I was walking at, teach (standing up and walking for 8-hours) and then do the return commute. I was crying at the end of my first week, went to REI and an experienced sales person sold me a $120 pair of Danskos for standing and walking at work and a $60 pair of superfeet insoles to put inside my sneakers for the walk/commute. My pain went away. I had to buy a lot of shoes to realize what works for my feet (I have a wide footbed and a crazy high arch) but to spend so much money on my shitty salary … I wanted to know I could return my shoes/insoles in case they didn’t work out. And you only know if shoes are going to work out for YOUR special feet… if you wear them!!
[kf4pwj3] (score 6, diepte 2) If you do end up buying custom insert orthotics, get those before buying shoes. They change the fit of the shoe.
[kf4btfj] (score 4, diepte 0) San Antonio Shoe Company

I wear their Aden Oxfords, but in your case, I would also recommend their Walkabout line.

You want a steel shank arch. No sneaker will give you the support your foot needs.

They are not cheap, $250-$300 a pair, but my pair is now going on 8 years, spent their first 5 years going from a factory floor to carpet to asphalt.  They can be resoled for $150, so what you need to look at is not the 3 digit cost, but how much you spend now over a 5 year period.

Another's trick I learned from a cobbler years ago is invest in a pair of cedar shoe trees.  Whenever you're not wearing your shoes, keep the shoe trees inside them.

https://mysasshoes.com/shop-mens-shoes/
[kf4kv1d] (score 4, diepte 1 OP) Yea I agree with him as well, as I've only bought one pair of shoes in my life each time (always found buying more then 1 pair of shoes/boots dumb) but didn't know about making some pairs by just swapping them out, my parents never taught me this and they have only bought 1 pair of shoes and it'll last them for a while, thank you a lot
[kf4dwld] (score 3, diepte 1 OP) I mean for 250-300$ that sounds pretty good for them to last 8+ years it'd be a great investment down the road. And had just looked at the cedar shoe trees seems pretty good for the cost. I'll probably buy these when I get my income tax, do you only wear one pair of shoes or do you have multiple pair of these?
[kf4iqsw] (score 3, diepte 2) I'm still on my first pair. What I did not list was before retirement. I was recorded as walking between 2-4 miles a day in the course of my work.   Soles look almost good as new.  My son, an engineer, put me on them, and now that I have found out they have an outlet store in my state, I will probably purchase a 2nd pair and alternate.
[kf5e8lx] (score 3, diepte 3) Seconding this. My orthotics provide all the arch support I need — and my shoes have to be flat inside (no arch support at all) so the orthotics work. When I first got them, I had to go buy new pairs of shoes, because my orthotics simply didn’t work with what I had. Definitely keep that in mind.
[kf4gynt] (score 3, diepte 0) What you want is not a thing.  There is no steel toe running shoe that looks great in a suit.  Mind, you I'm mocking your post so don't get all huffy.

If you want running shoes, get running shoes.  They have a finite lifespan, usually 500 miles.  They are run only and after the lifespan, become kickaround shoes.  And once they look like hell, they become garage shoes.  There is a wear cycle for these as described to get maximum life/use out of them.

Your foot issues are not what this sub is about and stating them will only confuse people as there is no such thing as high middle arch shoes.

If you want safety toe, your best bet is to go to a local Red Wing store.  Get fitted as I bet you $5 you are not a size 9 and you have a width you don't know about.  Once you get a fitting and find out (say) you are a size 8.5C, you have just opened the aperture to know you can find exact fit 8.5C shoes from Red Wing or other makers.  Ask them for shoes that fit your budget, aesthetic and that are resoleable by a cobbler as not all shoes they sell are.

Real BIFL shoes are alternated in wear and on off days live their best life in split toe shoe trees allowing them to dry and maintain their shape.  Work your way up to as many pairs as you need/can afford.  And know having two pair of the identical shoes is a thing.
[kf4katl] (score 3, diepte 1 OP) Id prefer someone to mock my post. I don't really make a lot of reddit posts, for boots I'm most likely not a 9 cause I'm wearing an 9 right now and still got a lot of room, I'll check out red wing for my boots for security, and for the running shoes thank you wasn't too sure if there was a running shoe for steeled toed but maybe if someone would've known it probably wouldve been reddit, didn't really find any. And there are just a ton of shoes/boots way to many options for shoes/boots imo but thank you a lot man.
[kf4mq75] (score 3, diepte 0) I have Merrell's MQC 2 Tactical Boot. I wore those for 6 months for 12 hours a day and they held up amazingly well. Super comfortable, lightweight, and well made. I had them in the coyote color. They do have a high arch, which I need, and some may not like that feel.

I also really like Nike's SFB boots which are the lightest tactical boot I've ever worn. Danner and other heavy boots are great and last forever but they are so damn heavy. I prefer lightweight over super durable. I recommend you avoid waterproof boots as those tend not to breath well and create the moisture issues others have talked about.  


EDIT: Sorry, just saw you're looking for composite/steel toe. Unless you truly need these, I don't think they are necessary. They tend to make boots really uncomfortable and the toe box is solid so not much flexibility. If you're not looking for tactical style boots, Keen footwear has some nice steel/composite toe boots that are built off of their hiking line.
[kf4dfsk] (score 2, diepte 3 OP) I'll look out for them thank you!
[kf6bkxv] (score 2, diepte 2) That's funny, my grandfather, born around the turn of the LAST century, used to say the same thing!
[kf4kek9] (score 2, diepte 0) I’d recommend blundstone steel toed boots, like their 140 work series. Amazon and Sierra both have good sales for them.
[kf4la96] (score 2, diepte 0 OP) Thanks a lot for your comments, they have helped out a lot I have a little of disposable income coming in the next month and will be buying some of these shoes y'all have been recommending all though I wanted them cheap i see some people saying 200-300$ which is what I was thinking how much good shoes would've been. Thank you
[kf4rppu] (score 2, diepte 0) I work 12-14 hour days on my feet 4-6 days a week, the absolute best walking shoes IMO are New Balance 990 V3 or V4 with a fat Dr scholl insert. 

Made in America and can be found sometimes on sale because full price is way too much.
[kf5f10d] (score 2, diepte 0) Good boots and shoes, especially leather, last a LOT longer if allowed to dry out for a day between uses.  Studies have shown that people who own two pairs of the same shoes or work boots find that they last substantially longer when switching them out every other day.
[kf5peu5] (score 2, diepte 0) New Balance has a line of industrial shoes, and they’re great. I wore the [626v2](https://www.newbalance.com/pd/626v2/MID626V2-2966.html) when I was a prep cook. Sturdy, slip-resistant, and very comfortable for all-day duty. I believe they make a steel-toed version as well.
[kf5rhx4] (score 2, diepte 0) Ariat uses special arch support that can help with long days standing. Their founder used to work for Nike and decided to develop boots that are lightweight and comfortable like sneakers. I’ve also heard people swear by their Redback boots and say they have never worn anything better for a full day’s work on concrete floors.
[kf499kg] (score 1, diepte 0) Hello /u/neobadwolf! Thank you for your submission! I justed wanted to inform you you might also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[kf4kimp] (score 1, diepte 1 OP) I will be going back to an orthopedic doctor last time I went was around 2020 or smth like that.
[kf6h1ix] (score 1, diepte 1) Agree. I sold a pair on eBay not too long ago. They were practically brand new when I found them.
[kf4l609] (score 1, diepte 0) But a few pair and rotate them.
[kf4snjg] (score 1, diepte 0) Few different avenues you can take. If you check yelp you likely have an orthopedic shoe or high service running shoe store nearby. Go to one of those and they’ll likely measure your foot, give you a few shoes to try on, and see watch you walk on a treadmill. Then you can buy the next pair from amazon or clearance somewhere once you know what shoe works for you. 

Another avenue is to go to a podiatrist and get custom orthotic inserts. You’ll need them annually and they aren’t cheap but insurance might help. They also might have shoe recommendations (Hoka is all the rage these days) or know a good store that can properly fit you.

If that’s all too expensive (although shoe fittings are free and then you can look elsewhere if you can’t afford the normally higher prices that come with that style of store). Go with Rei. They have usually experienced staff. They have  great return policy even on worn shoes. And their website has decent clearance. Getting a pair of shoes and wearing them for a week is the best fitting experience you can get.
[kf5be7b] (score 1, diepte 0) Danner makes a variety of quality work shoes/boots. Pricier but worth it.
[kf5swuz] (score 1, diepte 0) \> According to the shoe specialist near my house (I'm not sure of the medical term for his profession, but he helps with foot-related issues),

Podiatrist.

They might have some recommendations for you, too. Health care workers work long shifts too, which can be messy, and are on their feet a lot.

[This list](https://www.prevention.com/health/a19608765/best-shoes-for-nurses/) might be helpful. Good luck.
[kf6oqqg] (score 1, diepte 0) You’ll want composite toe. Much lighter than steel toe.  
For the last 20 years or so I’ve been wearing timberland pro boondocks. The black ones are insulated should you live in colder climates. The brown ones are not. The advantage is also ankle support. 
You won’t want to go running in them but I’ve walked 15km in a day wearing them with no problem. They’re water resistant. 
I’m in year three of my current pair with a new spare pair in the closet because they were on sale. 

Get insoles for your arches, and  use some powder or spray to help keep your feet dry.
[kf6pxyk] (score 1, diepte 0) Here’s some advice given to me from someone who did security at Madison Square Garden in NYC….if you have to be on your feet more than 4 or 5 hours, change your shoes once during the shift. It will make a world of difference.
[kf74l6g] (score 1, diepte 0) I brought RM WILLIAMS. the sole still wears however I  get them replaced when required. I wear them about 50 hours every week.  Prior ton that I was spending $150 ‐ $200 about every 6 months so it's been worth it.
[kf8e9fh] (score 1, diepte 0) On top of shoes, add in compression socks.
[kf8ra2t] (score 1, diepte 0) Hospital and restaurant workers keep Dansko clogs in business for a reason. In 6 years I bought 2 pairs of I remember correctly.

But you look like a real dork and I doubt you want to be clopping around like a horsey.

