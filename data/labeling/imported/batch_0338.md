# Label-batch batch_0338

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
Schrijf het resultaat naar `batch_0338.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1lvhc8x, al7h7s, qt1wje, 172icu7, 6712ze).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1lvhc8x ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-07-09  SCORE: 3  REACTIES: 36
TITEL: Gave myself Plantar Fasciitis
POST (source_id=post):
What’s the best solution to recover?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n26095k] (score 18, diepte 0) I had good experiences with self-massage, Tennis ball or foam roll under your feet.
And, now years later and almost wiser:proper form and strenghth training for feet and calves. I am in constant injury mode for 9 years now cause I just recently started to pay attention to both
And I am so sick of my tendons 😩
[n266lsr] (score 16, diepte 2) Plantar fasciitis is considered more of a chronic condition. Inflammation of the plantar tissue that continues for months and years. 

If you went for a run and now have a pain in your foot, I would assume you pulled a muscle. Unless it becomes chronic, I wouldnt worry needlessly. 

Treat it like a pulled muscle. Rest it, stretch it a few times a day as comfortable. And get back to your activities when it starts feeling better. Start with walking. Did you run further or faster than usual? These types of things tend to pop up when you increase load inappropriately.
[n2630wx] (score 13, diepte 0) How long have you had it? The picture makes it seem like your foot is hurting randomly after 1 run.
[n26l5m3] (score 6, diepte 1) Barefoot running and podiatrists don't mix.
[n26x1sp] (score 3, diepte 1) Man not running but shoulder and back issues. Had a streak of a few months no injuries getting stronger then the last 2 months have just been massively set back. Seriously depressing
[n2748tc] (score 3, diepte 3) This. Plus plantar fasciitis is the most overused diagnosis out there. It’s more likely a pulled muscle like you said.
[n264o5t] (score 3, diepte 0) Do you usually run on treadmills?
[n269584] (score 3, diepte 0) Time... plantar fasciitis sucks. Wear soft socks if u have hard floors in house. Barefoot grass walks. And stop running on the treadmill
[n26dktg] (score 3, diepte 0) Are you in the right shoes? I had so much foot pain until I found a wider pair to accommodate my hobbit feet
[n26onxh] (score 3, diepte 0) ROLL CALVES… after several years of it being nearly crippling, rolling my calves turned out to be the biggest mover. Next to that was switching to xero shoes with North Sole flat insoles
[n26tajg] (score 3, diepte 1) Yup, helped me too, plantar is due to poor blood flow to the area, calves can be a reason
[n26su57] (score 2, diepte 2) Generally agree. Physical therapists tend to be better options for this kind of symptom
[n26sjs9] (score 2, diepte 1) I prefer a golf ball under the feet personally
[n27zyg4] (score 2, diepte 1) > I am so sick of my tendons

Man I need this on a bumper sticker or something, I feel you.

What is your strength routine for feet and calves?
[n27asse] (score 2, diepte 2) Potentially, I’m coming at this with zero medical knowledge so don’t quote me! But treadmills don’t offer the most authentic running experience perhaps it changed your stride and impacted how your foot landed.
[n27p44t] (score 2, diepte 2) Good point
[n27xt2s] (score 2, diepte 0) >What’s the best solution to recover?

It's going to suck, but you have to stay off it. It will not recover and you will continue to re-inflame it (and build scar tissue) if you keep working it before it's ready.

Physical therapy incl. stretching, ice, and possibly graston or dry needling can help break up scar tissue and speed healing, but you will have to rest it.

Generally, the time it takes to heal corresponds to the severity/the time you spent making it worse before you laid off and sought treatment.

I fkd mine up real good back in like 2014 (partly because I pushed it HARD for months instead of stopping like I should)... it was like 5-6 years before it was 100% again.
[n28vka0] (score 1, diepte 2) For Achilles tendonitis, it seems like it's calf raises (?) with straight knee and angled knee. Some suggest just standing on your metatarsals, all lifted, for some time, other say you start up, and then lower slpwly and controlled,... The general exercises are similar, but the variations differ.
For feet, I recently started with  exercises and from the book Older Yet Faster (which is combinations of ankle rotation by M. tibialis, grabbing stuff with your toes, and trying to push up the toe knuckles).
I would not call it a routine what I currently do, but I try ;)
[n285n6r] (score 1, diepte 1) What strength training do you recommend for calves and ankles
[n304g98] (score 1, diepte 2) Do eccentric calf raises. Start on your toes of one leg and slowly lower on edge of a stair until your heel is lower than front of foot. Should feel good stretch. Do this 2 sets of 1:00 each leg 3 times a week. Can also point toes out and in a do the same lowering technique to ensure you’re loading all the calf muscles. Can also do internal and external rotation of the foot with a band wrapped around your foot. If you don’t have a long enough band to wrap around your knee you’ll need a partner to hold the band
[n264v0w] (score 1, diepte 1 OP) It just started after this run, unsure why or if I did something wrong
[n2753j3] (score 1, diepte 3 OP) It’s a pretty average distance, but I usually run outside
[n29bzgm] (score 1, diepte 4) Is it an average pace? Is it the same amount of runs you've been doing every week for a couple months? You can increase intensity by increasing distance, frequency or pace.
[n2dvzib] (score 1, diepte 1) It can start after a run, it most often statistically does. Actually thats how most people notice it is after a long run or walk or period of standing wether that was the trigger or not.
[n2g0qss] (score 1, diepte 2) I did not say a person can not develop plantar fasciitis after running. Of course you can. Any inappropriate increase in load can lead to plantar fasciitis. 

That doesn't mean that if you go for a run one day and your foot hurts after, you automatically have plantar fasciitis. You wouldn't be able to know that, first of all. And a strain is much more likely. Typically, you're going to start noticing some off and on stiffness and pain with plantar fasciitis. It doesn't just begin instantly.

I never told OP they could not possibly have plantar fasciitis. I told them that pain for 1 day in your foot is unlikely to be plantar fasciitis, and there is no reason to worry unnecessarily.
[n2g7g1g] (score 1, diepte 3) Fair!! i misunderstood i apoligise i took what you said as essentially telling them “search elsewhere cause this aint it” and mine was caused by literal walking so i just didnt wanna stress op out and point them in another direction as i had assumed this wasnt a one off, but it is true their post does not explain much at all so i shouldnt assume! I just honestly wouldn’t have thought someone would assume PF out of no where and assumed that wasnt the case, but it does seem to be so you are right!
[n2h7ofc] (score 1, diepte 4) Yes, there isn't much information. Maybe OP had been experiencing off and on soreness or stiffness. It doesn't really say. 

Sorry you had to deal with plantar fasciitis. It ruined my life for a solid two years, so I feel your pain.
[n274wmj] (score 1, diepte 1 OP) No, usually trails. You think that was it?
[n27r1l2] (score 1, diepte 2) I got PF after doing more trail miles than my body was ready for. 8 months later with a good PT who treated from my hips down to my feet to address contributing muscle tightness/weakness and it's totally manageable. Not 100% pain free but I am most days and I also have the tools and knowledge I need to address it at home. Hope it's not PF that you have but if it is just take it slow and seek the best care you can.
[n2a6ieu] (score 1, diepte 2) This 👇 person is likely correct. Treadmills tend to have a lot of give/bounce. That’s a lot of extra instability your feet have to deal with (as compared to a typical trail). Rest for a bit, then gently go back to running outside (no treadmills).
[n2a6lb9] (score 1, diepte 3 OP) 🫡
[n274r00] (score 1, diepte 0) Night splints are the only relief for me.
[n2dwhle] (score 1, diepte 1) To this logic, if someone walked on sore pf for a month, it would take about a month of rest to heal?
[n2ehb16] (score 1, diepte 2) Yeah, very roughly speaking. Basically the longer you keep pushing through the pain and doing your normal workouts on an injured PF, the longer it's going to take to heal, and the higher the potential for scar tissue in the fascia that requires PT to break up.
[n282lzs] (score 1, diepte 0) How is your pelvic floor, hip stability, core strength? It could be caused by a number of things so listen to your body and be patient in the recovery. ❤️🙏🏻
[n2asbdy] (score 1, diepte 0) If you just got it, this is your opportunity to let it heal by taking weight off of it for a day or two. If it becomes chronic, even taking weight off for a couple days won't be sufficient. When I had intractable pf, the ONLY thing that eventually worked, ironically, was having to get surgery for something unrelated that put me in a wheel chair and bed rest for two weeks. I had previously tried everything and was unable to get rid of it for multiple years. Worse than surgery, very demoralizing.
[n2bv8ia] (score 1, diepte 0) I had this a year ago. I did the only thing I know how to… heel drops. 3x a day. 15 reps per foot. Mine took about 90 days to go away. I was also stupid and ran thru it
[n2hq0by] (score 1, diepte 0) You probably just tore or overworked a muscle you normally dont use treadmills make you run differently than you normally do most likely not plantar fascitis unless a doctor told you thats what it is Google will tell you a cold is terminal cancer if you ask it to
[n2pxrj2] (score 1, diepte 0) Podiatrist will prescribe expensive custom orthotics that are intended to address the symptoms, but not actually cure PF.

Your calves and feet work together to help you walk. If you have tight calves, your feet need to flex more, exacerbating the pain.

My chiropractor pointed out that I needed to strengthen the muscles in my feet around the plantar fascia, and having stiff calves exacerbates it.

- Rest.
- Stretch your calves every morning before you get out of bed. Flex your feet, drawing your toes towards your head. Hold for several seconds and release. Repeat as much as you need to reduce the pain.
- if you can go to a sports massage therapist (many insurance plans cover this as it is considered an injury, as opposed to a "spa massage") and have them massage your calves and "scrape" your feet. You WILL scream in pain during scraping but will absolutely feel better. Do this once a week for a few weeks. 

- Ball heel raises, put a tennis ball or similar between your heels in that soft spot just below your ankles, squeeze your heels together, and slowly raise up onto your toes and back down. This greatly reduced my symptoms within a few days.
- Try different shoes. I started with vivos and realized I wasn't ready for them. I switched to Xero Prio that have a little more support and cushioning

I had PF for 8 months until I started ball heel raises and switched shoes, and my PF is completely gone within 1 month.

As always, YMMV.

Good luck!
[n2x3dm6] (score 1, diepte 0) I tried everything—stretching, massage, self-massage, ice, heat, you name it. After nearly a year of dealing with plantar fasciitis, the only thing that *actually* worked for me was PRP (platelet-rich plasma injections). That said, I've heard PRP can be hit or miss depending on the person.

One thing that really helped reduce the pain in the meantime—especially in the mornings—was using a foot brace that pulls your toes back while you sleep. Waking up was always the worst for me since the muscle tightens overnight, and that brace made a noticeable difference.

Hope you find some relief—it's a brutal injury to deal with.
[n25xwhr] (score -1, diepte 0) Podiatrist

=== THREAD al7h7s ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-01-30  SCORE: 16  REACTIES: 36
TITEL: How did you get into the barefoot movement?
POST (source_id=post):
I’m curious to hear your stories of how you became aware of barefoot philosophy and went from skepticism to agreement. 

For me the shift happened after I spent the better part of a year disabled and had to have surgery because of an injury I sustained from skateboarding in a pair of work boots. It’s honestly a pretty lame story. I didn’t crash or anything like that.  The one inch heel on the boot altered the alignment of ankle and knee just enough so that every kick tore my lateral meniscus a tiny bit.  I didnt think much of it until a few weeks later when I woke up and was holding back tears from the pain of just walking to the bathroom. 

Before my injury I never would have thought that my shoes could do permanent damage to my body but now it’s something I try to raise awareness about. 

Anyone else have any similar stories?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[efbja1w] (score 17, diepte 0) When I read Born To Run. I also had a very bad big toe (always purple from a lingering injury). A few months into barefoot running and my toe was completely healthy again.
[efbpa89] (score 13, diepte 0) Had chronic injuries my whole life from running.  I’d run for a couple of years, and then quit with bad shins, knees, hips, etc.  Rinse and repeat.

I decided to train for a marathon and do it before my 40th birthday.  I did it, and was messed right up from all of the training. I quit again, and was itching to get restarted a year later.

I went to a podiatrist to get some orthotics, and he put me in motion control shoes with huge arch support orthotics.  I felt like I was running in wet cement.  Around that time, I read about barefoot running, so I decided to give it a try.  Threw out the shoes and orthotics a few months later.

A decade later, not one injury so far...
[efbio02] (score 11, diepte 0) For me it was the TED talk given by Christopher McDougall with the same name as his book. It didn't make me do it but it planted a seed in my mind. Then a couple years later when i decided to start running i remember what i had heard about and looked into it a bit more. then i went out and did it. 

One of the big motivations was that i didn't want to spend money on shoes
[efblezb] (score 8, diepte 0) Like many others, Born to Run.
[efbukub] (score 6, diepte 0) ACL operation after a karate injury, need to start running again without pain in my knee. Shoes caused pain. Now, I can run with shoes, but got addicted to barefoot running and hiking. Somehow, I skipped the part of starting slowly and got started directly on 5 k per run. Got to the point where I can now run 10 K to 15 K on the mountains around my place.

I just did not start again muay thai. I might get there eventually.
[efbmxo6] (score 5, diepte 0) I met a guy who swore by VFF’s, which stoked my curiosity since normal shoes have always made my feet hurt, especially when running. So I started doing some research on google, which first led to info on VFF’s, and then the various barefoot articles, forums, etc. I was already a barefooter/ minimalist when I read Born to Run, I’d seen all the references in my research.
[efcz3bq] (score 4, diepte 1) I keep reading stories like this and it seems a big reason *Born to Run* is so popular: a busted up runner around 40 years old frustrated with orthotics and motion control shoes goes the opposite extreme and it works.
[efbqfk5] (score 4, diepte 0) I had been a longtime runner with a longtime runner's normal exposure to plantar fasciitis and achilles tendonitis. Then I saw an episode of ["Weeds"](https://www.imdb.com/title/tt0439100/) where a hardened drug dealer / killer type character was wearing VFFs to help with a pronation issue. This was played for humor but it was enough for me to look into them and buy a pair.

I switched to fully unshod when I burned through my second pair of VFFs after only a few months per pair. At this point my chronic below the knee conditions were on their way out.  I learned the finer points of foot strike and gait from this sub and my old friends, Dr. Trial and Mrs. Error.

I still haven't finished Born to Run and can't imagine that I ever will.
[efbsunp] (score 4, diepte 0) I started running just about a year ago.  I bought a treadmill because I was getting fat and I started c25k.  I had heard about barefoot running, so to save time and effort I just jumped on the treadmill barefoot.  After a couple runs, I realized I might need some technique and this sub was one of the first and has been the best source of information.  After reading in running forums and articles that barefoot was good but transitioning was dangerous, I figured that started out this way was best
[efbw21p] (score 4, diepte 0) I moved to a weird place called Colorado City, Arizona where my friends hiked barefoot. I started leaving my boots at the bottom of the canyon whenever we would hike over the water/ boulders. It hurt like hell on those tough/hot desert rocks and sand but the freedom was worth it. The Primal Philosophy was an easy one to swallow when paired with psychedelics and the unusual cultural experience that is Colorado city/hildale.
[efcnc5g] (score 4, diepte 0) Chia seeds. I was looking up recipes and kept reading about *Born to Run* so I read it. I'd hated running but wanted to enjoy it.
[efc3uhg] (score 3, diepte 1) It was Born to Run for me to. I was just getting into running, and my thought was "it's too bad I've only been running hard in short spurts in sports; now I need to learn to land on my heels so that I can run longer distances". It didn't actually occur to me how thankful I should be for that book.
[efbnvah] (score 3, diepte 0) Born to run
[efbow4t] (score 3, diepte 0) A stress fracture from running.
[efbpljk] (score 3, diepte 0) I discovered it by accident.  i started running about 15 years ago with your average running shoes and has a constant knee and shin splint issues.  Then about 10 years ago i saw an asic racing flat on sale for a ridiculously low price, so i bought it despite of the size was almost 2 size bigger than my normal size and it looked pretty awful, presumably for being on the shelves for too long.  To my amazement, the first time i wore it all the issues i had were either gone or much much reduced.  Then i researched it further, come across VFF, Born To Run, Barefoot movement, etc and the rest are histories (and so do the monies in my wallet).
[efbvm2u] (score 3, diepte 0) Persistent knee injury. Barefoot saved my running life.
[efc1e0r] (score 3, diepte 0) I got into it by accident. Wanted to give them weird toe shoes a try because why not, and eventually realized that my knees felt great running in them. I knew zero things about it so I just went about my routine except with VFFs, and luckily I didn't get any blisters or pain or anything. Also my feet are naturally flat and any shoes with an arch support makes my feet hurt (which sounds really weird?) so finding running shoes was always annoying.

I haven't read Born to Run or anything, mostly just lurk in here. :|
[efc2u3p] (score 3, diepte 0 OP) Welcome lurker. You don’t have to read born to run or even know much about about barefooting. I respect that you’re doing it your way.
[efcz71r] (score 3, diepte 1 OP) Okay this is my favorite story. XD
[efczfoj] (score 3, diepte 1) I've never before heard of someone picking up BTR only because they were into chia seeds! Awesome.
[efcx8q7] (score 3, diepte 0) Sesamoiditis got me into the barefoot movement. The squishy and high-heeled running shoes always aggravated my sesamoids under my big toes to the point where I couldn’t run. Running barefoot or in minimal shoes has eliminated those pains and really helped improve my form. I first learned about this movement after reading *Born to Run*.
[efbp9vt] (score 2, diepte 0) Had a pain in my left foot. I started researching foot pain while running, and I ran into Born to Run.
[efbrp0c] (score 2, diepte 0) Plantar fasciitis and low back pain. Once I started wearing shoes that had minimal cushioning and gave room for my toes to spread out, I noticed a change in my stride which has dramatically reduced the pain I had.
[efbzu0z] (score 2, diepte 1 OP) Mmm sounds like quite the trip
[efbxq6p] (score 2, diepte 0) My hips kept going out of place.
[efc2fbh] (score 2, diepte 0) I mostly picked it up as a way to balance the hours of time I spend in my work boots. Now I'm finally getting to use them to get back into running but I've been balancing it with swimming so that I don't rush into it to fast.
[efc4748] (score 2, diepte 0) My feet hurt running in shoes, and the pain was starting to become a problem in daily life too. I went to my local running store, said "my arches hurt when I run," and they sold me some shoes that were supposed to help. Took them to the gym to try them out on the treadmill and after two miles I was in so much pain I took them off and continued running in socks. That didn't hurt at all.

Tried a few other shoe models, all painful. Tried running outside in socks, no pain. Made myself some sandals out of cardboard, duct tape and shoelaces, ran pain free in those until I got bored of having to add more tape every time they started falling apart, then started running barefoot.

Soon putting shoes on at all felt awkward and uncomfortable, so I stopped doing it. For the last almost two years I've worn nothing on my feet other than sandals, socks or Skinners, and in summer I can go weeks with no footwear at all. I never get arch pain any more.

I've always had quite wide toes and quite narrow heels but that is even more so now. My old shoes now exert extremely painful pressure on my big and little toes if I try to get them on.

I keep meaning to get around to reading Born to Run.
[efc8369] (score 2, diepte 0) [”You Walk Wrong”](http://nymag.com/health/features/46213/)
[efcc0wr] (score 2, diepte 0) Growing up in a small village and always loving walking barefooted. I only wore shoes for school or if I had to go to the city, but when I was home in the village I mostly walked around barefooted. 

When I moved away for college to a bigger city I had to wear shoes almost all the time because of all the glass and other things you could step into. And as I started to get more into sports, but couldn’t run for even 10m without pain in my shins I thought I was time to look for a solution. 

Started searching online for solutions and bumped into VFF, haven’t looked back ever since. I don’t even own a pair of ‘normal’ shoes anymore.
[efcte3q] (score 2, diepte 0) For me, it was just that I realized that I kept buying more and more "supportive" shoes, and my feet and knees only kept getting worse. 

I'm not sure exactly how I stumbled upon the concept of running completely barefoot, or switching to minimalist shoes when you must wear shoes. I had already done a half marathon (in traditional shoes) at that point, and was likely looking for advice on form and how to prevent your feet from continuing to decline. 

I did read Born to Run, like a lot of people here, but my interest in it had nothing to do with running barefoot.
[efcys2s] (score 2, diepte 0) Started when I saw Christopher McDougall's interview on The Daily Show with Jon Stewart. Jon's last question to Christopher had to do with how he went from perpetually injured to injury free and running ultra maratons. His answer was "It's the darn shoes."

What resonated with me was I was also perpetually injured and about to completely quit running entirely. I was instantly skeptical about "it's the darn shoes" because I had been repeatedly told I needed motion control Asics because I got injured all the time. I gave miniamlist a try almost out of desperation. I was amazed to see how well that worked to prevent injury (once I stopped forcing a "forefoot strike" which was only getting me injured differently.)

I resisted going unshod for a few years because I didn't really see what the benefit was. Ever since going unshod I've been kicking myself for not doing that on day 1. Minimalist shoes can show you how useless padding and support are. Unshod can make you a better runner full stop.
[efcyznf] (score 2, diepte 0) I had a girlfriend from highschool through most of college who loooooved hiking. We read the barefoot sister's Appalachian trail book together (great read, by the way) and wanted to try hiking barefoot. We did and it was INCREDIBLE.

From there, we read born to run, bought VFFs, and ran a couple of half marathons together. We lost touch a long time ago, but I'm still in minimalist shoes to this day and I wouldn't be surprised if she is too.
[efd0z80] (score 2, diepte 0) I'm old, so I learned about it from a young person, my son-in-law.  We did a Warrior Dash together, and he wore VFF's.  He explained the rationale, and then introduced me to reddit, and then there was no looking back.  I had been running all wrong for 25 years.
[efdb1mm] (score 2, diepte 0) When I couldn't find shoes that fit human feet.
[efdnyto] (score 2, diepte 0) My wife had a slipped disk and in recovery noticed that any kind of shoes hurt her back - which lead to standing desk and barefoot/minimalist walking, and I sort of tagged along and changed my running to minimalist, too. (I don't do barefoot as I run with my dog and it's just too dangerous to go barefoot.)
[efcz3pz] (score 1, diepte 1 OP) If I may, why did you switch back to normal shoes?

=== THREAD qt1wje ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-11-13  SCORE: 19  REACTIES: 36
TITEL: I love barefoot but
POST (source_id=post):
I work in an environment where it requires a safety toe cap and I've been going through so many different shoes just to end up with regret and pain - narrow toe box, arch support, too much heel drop, stack height is high.

Anyone have suggestions I can try aside from quitting this profession?

Update:

The birkenstock qs 700 paired with the vivobarefoot insole is a winner.

[My size 41eu/8us/265mm and my foot width is 3.9inches/10cm](http://imgur.com/a/nNnzyTZ)

Thanks for the suggestion!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hkgi320] (score 13, diepte 0) Does [this list](https://anyasreviews.com/wear-this-not-that-minimalist-work-boots-save-your-back/) help at all? A few of the suggestions have reinforced toes.
[hkgw2og] (score 6, diepte 1) I love that there are always lists for all kinds of random "top ten of X kind of item" that people have put together. It makes my task so much easier when I'm interested in buying a new kind of item and don't know which brands or styles are good for what.
[hkgy97c] (score 4, diepte 2) This website is for sure a lifesaver, it seems like Anya has reviewed shoes from every major barefoot/minimalist brand.
[hki44fg] (score 4, diepte 0) You can buy a steel toe boot and have it resoled. I'll post a link in a bit to a "barefoot" cobbler who did this for me.
[hkgrkox] (score 3, diepte 0) I am happy with the Birkenstock QS700.  It doesn't have the tags I'd need to use in an inspected profession where I live, though.  Does your footwear just need the toe cap or does it need to be certified to specific standards?
[hkh60p8] (score 3, diepte 0) Have a look a these:

https://www.amazon.com/Marugo-Magic-Safety-Steel-Jika-tabi/dp/B0032OXXHS/

or these:

https://www.amazon.com/Power-Ace-Japanese-Safety-Boots/dp/B00862I268/

Both look rather minimalistic.

Until you new shoes arrive you could saw the heels of your old work shoes. I did this on mine and they are a bit more tolerable than before:

https://imgur.com/a/09WXgI2
[hkixvwk] (score 3, diepte 2) The wide accommodated my feet while wearing correct toes for about 6 months. The wide toe box is a little loose without the correct toes, but thicker socks solves the issue. The regular are plenty wide for somebody who wears lems.
[hkhgtx7] (score 2, diepte 1 OP) Im gonna have to do some research on that but ive seen people buy those cheap chinese rubber shoes with steel toes. I doubt those are rated.
[hkh4a8e] (score 2, diepte 2) This comment has been calculated to be cringe af.
[hkiasdx] (score 2, diepte 1) They look great! Oh … they’re Japanese. Cries in size 13.
[hkhitt5] (score 2, diepte 0) keen San Jose are the best I've found. Light comfy and with a very flexible sole. Comes in a variety of safety toe options with keens generally wider toebox.
[hki6v9e] (score 2, diepte 1) How wide would you say the regular toe box is? They also offer a wide toe box, but I'm wondering if that's too wide? Because I wear Lems right now, but my toes have taken a few hits on the job, so in truth, I shouldn't be wearing them. These do seem to be pretty good, not truly minimal but close enough.
[hkj2neo] (score 2, diepte 3) Thanks. Might go for these when the Lems finally give out. I like them but not having the steel toe hurts (literally).
[hknhvyk] (score 2, diepte 5) Well, my Lems are actually starting to get a bit worn out so once they go I'll probably check out these San Jose models.
[hkialbv] (score 2, diepte 0) Birkenstock QS 700
[hkle3ks] (score 2, diepte 0) Reach out to this guy: https://www.instagram.com/the_barefoot_cobbler/

If you have a steel toe boot that you find wide enough, he can resole it for you
[hklfxek] (score 2, diepte 1 OP) Thats so cool
[hkp9gz6] (score 2, diepte 1 OP) Ive ordered a half size up on birkenstocks qs 700. Hopefully that would sort out the width.
[jazu2wd] (score 2, diepte 2 OP) I now use a size 42eu qs700 with a 41eu vivo thermal insole. Fits just right.
[hkh490t] (score 1, diepte 2) Hey GenderNeutralBot, listen up.

The words Human and Mankind, derive from the Latin word humanus, which is gender neutral and means "people of earth".
It's a mix of the words Humus (meaning earth) and Homo (gender neutral, meaning Human or People).
Thus words like Fireman, Policeman, Human, Mankind, etc are not sexist in of it self.
The only sexism you will find here is the one you yourself look upon the world with.

-----

^(I am a bot, downvoting will not remove this reply.)

^("Two things are infinite: the universe and human stupidity, and I’m not sure about the universe." -Albert Einstein)
[hkh494p] (score 1, diepte 2) Hey /u/GenderNeutralBot

I want to let you know that you are being very obnoxious and everyone is annoyed by your presence.

^(I am a bot. Downvotes won't remove this comment. If you want more information on gender-neutral language, just know that nobody associates the "corrected" language with sexism.)

_^(People who get offended by the pettiest things will only alienate themselves.)_
[hki7265] (score 1, diepte 1) >your town shoemaker could be pumping out handcrafted works of art with modern technology. 

My local cobbler does this, and has been in business for 50 years. He can also take "corporate" shoes from Nike and other brands and modify the sole to your liking.
[hkijtew] (score 1, diepte 2) It should be easy to make shoes using modern tech and trade.. I already learned how to make pants.. such things I wish Id learned as a child
[hkh7kwg] (score 1, diepte 1 OP) Oh wow that first one plays towards my style. Gonna  give em a try thanks!
[hkhc1dr] (score 1, diepte 2) Just be aware that these may very well not have any sort of certification or meet safety standards, if required by your workplace.
[hkhdpme] (score 1, diepte 3 OP) Yeah im gonna give em one try and im sure its gonna attract attention. If they give me a hard time I'll go back to my old shoe and just saw off the heel
[hkjzn01] (score 1, diepte 3) Yea I 100% disagree here. The Keen San Jose’s with the safety toe we’re too narrow for me even in 2E/wide. I love my Boulder Boots, wear them almost every day.
[hkn5u1e] (score 1, diepte 2) I have a pair of women's wide which are probably the same as a men's regular boot and they are adequate. If I could get a men's boot smaller and in the ee width I would but I would have to size the boot up so it would be a bit sloppy on my feet. I've worn these boots for 60 hr work weeks and I have no foot or back pain like I have in the past with other boots (I have worn ariats and redwings in the past). Incant compare to Lems bc I don't have any. But these boots are comfy and pretty good non slip too
[hkn9aiz] (score 1, diepte 3) Lems are truly minimal, so the sole is very thin and not rated for slip resistance. I had a nail puncture the rubber at one point, but luckily didn't get into my foot.
[hknbjn7] (score 1, diepte 4) Yeah I mean they arent supposed to be work boots for a construction site. Believe me i tried to hide minimalist boots on my job site but ended up being too afraid of getting hurt that I got real.boots. these keen San jose are really great and I'm not afraid to work. When I'm doing finish work I will wear my minimalist boots (like a knock off Lems Boulder boots) but then you have painters wearing gym shoes so it's not such a big deal.
[hknwfq9] (score 1, diepte 6) Cool I hope you love them!
[hknxmil] (score 1, diepte 7) Eh, I'm fine with not being totally minimal. I've been wearing Teva sandals a ton now, and there's a place for not having every checkbox ticked. I've actually had some Keen footwear in the past, but more their hiking shoes, less so their boots.
[hknzp9z] (score 1, diepte 8) Well these might be fine for you then. I agree you have to make concessions sometimes for different reasons. Long as you shuck those boots after work and get some quality barefoot time in you will be fine.
[hkigq8t] (score 1, diepte 0) Fugu Sa Me have steel toe caps and a really minimalist structure. They also look cool as hell. Just be mindful that you grab the ones with the toe cap, there is an almost visually identical variant with a less structured toe.
[hkue38b] (score 1, diepte 3 OP) Ended up being my usual size and fits good
[hkud8l4] (score 1, diepte 0 OP) Updated post! Found my perfect combo
[jazt5rf] (score 1, diepte 1) Does your Vivo insole fits perfectly inside the QS 700? Are both the same size?
[hkh46yf] (score -2, diepte 0) Im not a worker. But i do like quality goods. And i am convinced that the only way is to make your own gear. These corporations are all the same. From altra to nike. The shoe store salesmen. All they give a shit about is money. They dont care a bit how your feet fare as long as you buy their 4$ pieces of rubber for 130$. Thats what happens when you have a one size fits all system. If big chain brands hadnt annihilated local businesses, your town shoemaker could be pumping out handcrafted works of art with modern technology. But instead the only solution is to become the shoemaker.

=== THREAD 172icu7 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-10-07  SCORE: 16  REACTIES: 36
TITEL: Looking for shoes for long periods of standing/walking
POST (source_id=post):
Hello, I recently started working and it involves standing/walking for 7-8hrs per day, 5 days a week. I know it won't last me a life time but 1-2 years as a minimum is fine. I was thinking about new balance 990v3 and newer shoes as I read they are very comfortable everyday shoes but £200 a per pair.

Looking to buy 2/3 as my feet sweat and I would like to wear others as previous ones air out. I have seen some people say hiking shoes are good but not sure which ones are good, practically have no knowledge on them. 

My feet are short, about size 8 UK but fairly wide. I seem to put pressure on my heel, the outside of my feet and my toes/big toes ~ inferring from the pain. My feet swell as well so maybe a size up. Hopefully something I can buy in the UK. I am over 120kg, legs are fine just my feet are killing me. Appreciate any guidance, advice and help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k3x9say] (score 14, diepte 0) Hi! I work 8hr days standing and walking on concrete and I found that Blundstone (550s or 500s), Birkenstock Profi Birki clogs, and Dansko clogs to be the most comfy. They all are good at absorbing the shock with every step, and they're all rigid enough in the toe that I can kick open doors with my feet comfortably. They're all slip resistant. Dansko clogs are especially good at preventing fatigue up my legs and into my back. I also have short, wide feet and all three of these shoes have plenty of room for my toes. Hope that helps!
[k3xh3fu] (score 9, diepte 0) Hoka One One Bondi 8 have saved my life.
[k3x9yf9] (score 7, diepte 0) Merrill has some great shoes my grandpa wore his same pair for a lot of years. I had a pair for about 6-7 years and it only broke cause I was waaaaay too rough on them.
[k3xreef] (score 6, diepte 0) This question gets regularly posted on the server and bartender subs. Worth checking if you’re still looking for info! (I’ve read said lists many times but can’t remember what’s on them 😅)
[k3xdnt4] (score 5, diepte 0) If you're set on new balance shoes don't get the running ones. They won't last, you want their sturdier trail styled shoes.
[k3wtlj9] (score 4, diepte 0) I’ve heard mixed reviews but I have the Nike zegamas and love them. Got them in June and they still have so much cushion even after walking about 9 miles a day all summer working at camp. I’m a bit heavier and walk crooked lol so I needed as much cushion as possible. I have less knee pain and I think they feel like clouds.
[k3xeiia] (score 4, diepte 0) I strongly recommend gel insoles or heel inserts, as a full-time bartender for many years they were a game changer.
[k3x2c3b] (score 3, diepte 2) Either sex. But if you’re looking for just men’s shoes you should say that up front
[k3x4cr0] (score 3, diepte 2) Danskos are unisex
[k3xt0o0] (score 3, diepte 0) Forget spending big money on the shoes.  Get professionally made insoles and put them in whatever shoes.  And wear compression stockings.  I worked 12 hours shifts entirely on my feet for years, and this is The Way.
[k3yzxsq] (score 3, diepte 0) I've solved your problem with the stiff soled Vasque Breeze Low Hiking shoe.  I've been in them for 7 yrs now, and a pair lasts a year. Blue collar job in a fabrication shop with a cement floor.
[k3wu59u] (score 2, diepte 1 OP) Thank you for responding, you said you are heavier and the cushioning still remains, that great then! Is the arch support there as well?
[kffnmmu] (score 2, diepte 4) I’m glad to hear they’re working well for you!!! I love those shoes. Ahh that makes sense, they’re delicate lil laces that do need to be tied pretty tightly.
[k3wzbcl] (score 2, diepte 0) Dansko or Sanita clogs are the best for standing ime
[k3x1c7j] (score 2, diepte 0) Samuel Windsor shoes last insanely well, given the price.

If you want to spend more, go for Grensons or similar (as in, made in the UK). 

Trainers won't last. If you're set on trainers, get some trail shoes from decathlon, they're much hardier. 

Similarly, any quecha boots from decathlon are good.
[k3xklom] (score 2, diepte 0) I have 180 employees whose main job is to walk 5-8 miles per day while pushing and pulling material handling devices. 

I used to swear by New Balance 990s. 

I went to a running store to try OnCloud shoes. The owner let me try them on and he said he sells virtually zero of them due to their low quality and comfort. 

I tried on Topos but didn’t like the wide toe box. 

Landed on Brooks Adrenaline GTSs. I’ll never wear anything else. I’m on my 4th pair. They’re reasonably priced and widely available.
[k3yiuqj] (score 2, diepte 1 OP) Thank you
[k40jj42] (score 2, diepte 0) I work on film sets which require me to be on my feet 12+ hours a day and sometimes carrying a heavy load.

My picks are Blundstones and Garmont NFS T8 army boots. Hokas are great if you don’t need to carry a load but they only last like a year with heavy use. 

My biggest recommendation is to alternate shoes everyday and wear the right type of socks.
[lddh6z9] (score 2, diepte 0) I wear Hykes Escapes and super comfy.
[k3wsyk1] (score 1, diepte 0) Hello /u/Large_Valuable_1958! Thank you for your submission! I justed wanted to inform you you might also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[kesaifp] (score 1, diepte 2) Arch support is great! Updating in November and they’re still going strong. Much less wear and tear but gearing back up to daily runs and that will be the true test
[kevjtc4] (score 1, diepte 3 OP) Thanks bro, I went with you advice and got a pair. It really reduced my foot pain. Got 2 more pairs for 52% discount. They are my work shoes now haha. Only issue I had is the laces come undone quite frequently. But after tying them really hard, full strength, they hold and are fine. Before every few hrs they would come undone.
[k3yh8u6] (score 1, diepte 1 OP) The Windsor's and Grensons are a no go for me currently cause I'm in a chemical lab at a entry level so wearing those might be overkill. But I'm liking the decathlon ones
[k3yg7hz] (score 1, diepte 1 OP) Thank you!
[k3yga0f] (score 1, diepte 1 OP) Thank you for the response, do you have any specific model suggestions?
[k3z7gfj] (score 1, diepte 2) Merrill is a great option indeed since they have a high arch and a thick soft insole. Jungle mocs for example are superb. I’ve been using that model for surgery for more than a decade and haven’t changed
[k3z9ibh] (score 1, diepte 3 OP) Thank you!
[k3zh86g] (score 1, diepte 1) Merrill's, comfy right out of the box, and usually only get better as they wear in.  I like the all leather upper Moab 2's.
[k3yhat8] (score 1, diepte 1 OP) Not set on them, last time I looked, they were recommended by the most number of upvotes
[k3xfpge] (score 1, diepte 0) Birkenstock.

Try to not get something that compresses as it won't offer support which is what you need most
[k3yhqqd] (score 1, diepte 1 OP) Thank you
[k41n5vm] (score 1, diepte 1) Might get 6 months out of them at best though
[k41uder] (score 1, diepte 2) I’ve been wearing my pair daily as a cook and server for almost 15 months at this point and they’re still like the day I got em 🤷🏼‍♀️
[k41ug6p] (score 1, diepte 3) I also walk a min of 10k steps/day regardless of work and they have held up fabulously
[k3yiubo] (score 1, diepte 1 OP) Thank you
[k3yivmv] (score 1, diepte 1 OP) Thank you
[k3zhtjc] (score 1, diepte 0) I had a job for years that required standing 7-8 hours.  When I got the job others recommended Rockport brand shoes, got a pair and they endured 3 years of that job.
[k40tvxa] (score 1, diepte 1 OP) Thank you
[k41psib] (score 1, diepte 0) Irish Setters
[lckofgp] (score 1, diepte 0) I stand all day long but use a barefoot shoe, I am using Hykes Pinnacle and makes a big difference once you get used to them.
[lcoh6nd] (score 1, diepte 1 OP) I bought 3 pairs of Nike Zegamas and they have been great. The laces can come undone but a double knot keeps it tied.
[k3x0kqc] (score 0, diepte 1 OP) Are they for men?

=== THREAD 6712ze ===
SUBREDDIT: r/BuyItForLife
DATUM: 2017-04-23  SCORE: 12  REACTIES: 36
TITEL: [Request] Flipflops/Sandals with more than minimal arch support?
POST (source_id=post):
With summer soon approaching I'm searching for a high-quality set of flipflops/sandals that will last me quite a while. Problem is: the arches in my feet collapsed ages ago and for walking around to feel comfortable I need good arch support.

I've looked at Scott Hawai'i sandals, and they look nice (and definitely seem to be BIFL quality). The [Milol'i](https://scotthawaii.com/collections/mens/products/milolii?variant=36036743494), [Kakea](https://scotthawaii.com/collections/mens/products/kakea?variant=36030722822), and [Huneka'i](https://scotthawaii.com/collections/mens/products/hunekai?variant=36033749318) sandals all have some degree of  decent arch support.

Rainbow Sandals has quite a few options with arch support, however after reading that they moved to China and still try to claim that they're made in CA I'm kinda iffy on them. [Their double-layered hemp top is currently on my radar right now.](http://www.rainbowsandals.com/ProductDetail/302AHTS0NATRMS00_Double-Layer-Hemp-Top-And-Strap-With-Arch-Support)

Trying to keep budget under $60 but if there's something really good that's a bit pricier I'm definitely interested.

Going to become my more regular footwear with summer approaching, at least when I'm not working somewhere that needs closed-toe shoes. Lots of walking will be done in these.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dgmv8f9] (score 11, diepte 0) Chaco makes sandals with good support (IMO) and if I remember correctly they advertise as being approved by the American Podiatric Medical Association or something. Definitely worth checking out, a big step up from a standard flat flipflop/sandal.

edit: They mention their arch support and certifications [here](http://www.chacos.com/US/en/explore-product-features-1/#/)
[dgmw8jq] (score 9, diepte 0) Birkenstocks will heal your feet. Hands down the healthiest option on the market. 

Rainbow sandals are your more traditional flip flop and include very nice arch support.
[dgn8cfw] (score 3, diepte 2) these are the best choice, hands down. I also needed the wide version. They are supremely comfortable; basically the perfect amount of arch support. Plus, if you go for a custom made combo it's made in the US; I actually got a phone call from the guy making my sandals to clarify some stuff I had requested.

Rainbow has/had one model with some extra arch support. it wasn't much at all, but better than nothing. Ive got some I wear around the house/yard.

*edit*: I was talking about the Chavo sandals, not the flips.
[dgnd74y] (score 3, diepte 2) I second Chacos. I work as a raft guide in Jasper and they are the only sandals that survive the water because of the silt. Some guides whine about the break-in period as the straps rub and make callouses but honestly neither pair I had caused me any pain. First one's sole broke and was replaced for free. I would recommend.
[dgn2qe6] (score 3, diepte 1) Came here to suggest birks, I picked up a pair years ago and they are still going strong. It takes a few weeks to mold them to the shape of your foot but then they are so comfy.
[dgnjvau] (score 3, diepte 1) Birds aren't for everyone. I wore them religiously for a number of years, even in winter with socks and started to develop a number of knee issues. Went to an orthopedist and he told me to ditch the birks. A few months later my knee pains were lessening and now I have zero issues.
[dgnqwi9] (score 3, diepte 2) I've also had issues with Birkenstocks, they were the most comfortable sandals *to stand in* I've ever had, but the moment I needed to walk anywhere in them they caused all sorts of foot cramps and blisters. I think what shoe works ultimately comes down to the shape of one's feet. I will say that if they work for your feet they are excellent top-tier sandals, no question.
[dgny09m] (score 3, diepte 1) every teva I've ever encountered had virtually no arch at all, guess compared to a flat surface there was some but was nothing compared to what I need.
[dgqjfnw] (score 3, diepte 0) If you're willing to spend a bit more, Olukais offer tons of arch support and last a long time. My dad has a pair of Olukais that he bought ~10 years ago and they still look and feel great.
[dgmvqhe] (score 2, diepte 2) I have two pairs, one pair I bought in 2016 (pre-owned) and the other in 2013. I'm sure some people could probably thrash them in a year but I spend as much time as I can in them and mine are both holding up fine.
[dgnq6ov] (score 2, diepte 4) I 've been wearing these wear these about 300 days a year or more since 2002.  Been through 3 pairs.  Wore out the sole on one, lost one pair in a move, and just now thinking about maybe getting another pair to wear while I send mine back for a new strap.  

These are the most comfortable, durable sandals on the market.  Well worth the money.
[dgnqqjf] (score 2, diepte 3) I respectfully disagree. I have a pair of Chaco flips that I wear all the time and I've had them for around a year. I didn't even buy them new, I got them used at an REI garage sale.
[dgo13fr] (score 2, diepte 1) I second the Chacos, it is my go to flop. I get about 3 years out of a pair before the soles get slick and the thong stretches on me, but they are worn constantly. Can't say enough good things about Chacos.
[dgncvvf] (score 2, diepte 2) I had plantar fasciitis in one of my feet without even knowing it until I put a pair on the first time. Completely gone in 3 weeks of everyday wear. Mine are going on 2 and a half years now, considering having then resoled. 

Cheers!
[dgsg12c] (score 2, diepte 3) How long did you wear them for?  I was fairly uncomfortable in them for 2-3 weeks after I started wearing them daily and considered stopping.  Only in hindsight did I realize that that pain was my feet, lets, and spine readjusting to how they're supposed to be.
[dgnhkod] (score 2, diepte 0) I have problems with a fallen arch, and usually walking for longer than 30-40mins causes me a load of grief.

Last year I went travelling for 11 months, and did loads of walking, but didn't have too many problems. Mainly due to the FitFlops I bought before setting off.

Really comfy
[dgnnuzm] (score 2, diepte 0) Teva 's? I have high arches and my feet love these. I lose them before they break or wear out. And the fabric ones are wash able
[dgoncu3] (score 2, diepte 0) I have a pair of Spenco flip flops that I bought at a local running store.  They're orthotic, but low profile.  Looks like cork but is actually synthetic.  Incredibly comfortable, feels soothing just having them on.
[dhbxmnp] (score 2, diepte 0) Reef. Find the one with the bottle opener, don't get them, but find the same ones without the opener. They are shaped like an insole. Maybe $40. Awesome.
[dgmvg0i] (score 1, diepte 1 OP) Wow. Those are some durable sandals. Pricier than I'd prefer but for what you get (sandals that are certified regardless of style!) I could see a pair of these lasting years.

EDIT: RIP me. Was looking at the sandals and didn't even see the flips! Love how they also have wide options.
[dgmw35q] (score 1, diepte 3 OP) I thrash cheap ass sandals in a year, that or lose one of them. These look to have good soles and build. I think I'd have a hard time trying to murder them quickly by wearing them regularly.
[dgo3264] (score 1, diepte 4) My experience has been completely different and I got two pair of flips from them where this happened (different models too). 

OTOH, I basically wear my Chaco z1's nonstop from April to October and they still look new after three years.
[kty8b6i] (score 1, diepte 1) The creator of Chaco recently launched new sandals, including flip flops with arch support. The brand is Tread Labs. They also sell orthotics with the APMA certificate.
[dgshsor] (score 1, diepte 4) I wore them non-stop for several years. As I said, they were the most comfortable sandals to stand in I've ever had, and I also thought they looked very sharp. After a particularly awful long walk in them they were relegated to 'around the house' shoes but I still wore them regularly. The only reason I got rid of them is because the soles wore through and I didn't fancy paying so much to have them resoled.

As an addendum, I would like to reemphasize what I said in my previous comment regarding fit. Different companies use different lasts with different shapes and it's only natural that some shoes will fit certain people better than others.
[j9p7fa6] (score 1, diepte 2) I can’t even wear them around the store! I thought it was just me because everyone raves about them all the time
[dgscai2] (score 1, diepte 1) They have hard and soft footbeds. Which one is better for the arches?
[dgsfqiq] (score 1, diepte 2) Original (hard), definitely.  The first week or two of wearing Birkenstocks can be a bit disconcerting, but after you break them in to your foot there is honestly nothing more comfortable.  The soft to me was a marketing attempt to get more people to try them because they feel "more comfortable" at first when you try them on.
[dgnyetm] (score 1, diepte 2) I must have gotten lucky. I have a few in my closet?? Wear them because I like flip flops, but my arches will hurt if I get flat flip flops. Good luck in your search
[dgqk5ho] (score 1, diepte 2) My Teva Terra Fi Lite sandals have better arch support than most of their other models.
[dgoe26w] (score 1, diepte 0) I also note got Birkenstocks. I believe they are also made to be repaired if they wear out
[dgpmxyh] (score 1, diepte 0) Abeo. https://www.thewalkingcompany.com/abeo-abel-metatarsal-black-black/55509?gclid=Cj0KEQjwxPbHBRCdxJLF3qen3dYBEiQAMRyxS7OpEuizgteKZnypXYW18_1FaGbiOCMJL5h076hgqgEaAp5Q8P8HAQ

I have arch issues too. I love my Birkenstocks but if you're looking for flip flops these are the way to go. I've had mine for about 5-6 years now and they are still great. I wear them everywhere from the beach to the gym shower.
[dgqlvev] (score 1, diepte 1) THIS! I love my Olukais - so much better than any other sandal I've ever worn. They have awesome arch support, and I actually hike in mine. They aren't cheap, but you get what you pay for. I've had mine for 5+ years with heavy use and they are starting to get worn, but I bet I'll get another 2 years out of them..
[dgu8bce] (score 1, diepte 0) In regards to Rainbow, do you mean they say the Signature Series branded Made in USA are also now made in China? Or just the ones that aren't specifically marketed as such?
[dgx2xiw] (score 1, diepte 0) I have had a few pairs of Olukai sandals and they are amazing. Great arch support that forms to your foot after a few weeks of wear and they look nice. I have had two pairs of the Nui model. Only needed more because I left them places :(
[dgygfti] (score 1, diepte 0) I love rainbows. They mold well to your feet and last for years.
[dh00l0r] (score 1, diepte 0) Scott's Hawaiian have been great. Well made, and they're pretty damn comfy
[dh3jfsd] (score 1, diepte 0) Ecco sandals worked for me, though they are pricey
[dgnld41] (score -1, diepte 2) Their flips are AWFUL quality. Nowhere near close to their sandal quality. 

I've gotten two pairs both of which died in less than three months with only sporadic use.

