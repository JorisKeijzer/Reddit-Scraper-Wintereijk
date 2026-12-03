# Label-batch batch_0207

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
Schrijf het resultaat naar `batch_0207.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: ajqyt8, 11lz3pm, 16g8lhu).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD ajqyt8 ===
SUBREDDIT: r/army
DATUM: 2019-01-25  SCORE: 8  REACTIES: 51
TITEL: Your preferred running shoes?
POST (source_id=post):
So, in the market of looking for new running shoes. Ever since I joined 12 years ago I have been through a few different brands. My favorite has been Asics.

Do a lot of you still use the same brand shoes you bought at BCT/OSUT? (I should hope not the same exact one, but brand I could understand).

&#x200B;

What is your preferred running shoe brand/model? And even more specific, list what kind of foot you have. Example: I need shoes built for stability, so having recommendations from others with stability is great!

But all recommendations are welcome :)

&#x200B;

For record, shoes I have tried are: ON (I don't recommend these, FYI! The material is cheap and tore quickly/easily, after only 2 months of light to moderate use...was just breaking in when the material started to tear), UnderArmour, Nike, and Asics. Asics have been my favorite so far, as the material is heavy and resilient, easy to break in, and comfortable.

&#x200B;

Edit: Thanks for all the responses! Been great responses so far! And some good recommendations!

&#x200B;

One thing I wanted to add, I do realize everyone has different feet. I do regularly go to a running store and get fitted. Hence, I found out about the ON brand, which was only a couple months ago. After spending $130 on those shoes and having them tear up, I just wanted to see what everyone else was wearing, not specifically that I'm looking to buy EXACTLY what you have. Knowing what the more popular brands and opinions are of the shoes helps to narrow searches down, as there is a ridiculous amount of off brands, or just brands that plain suck as military fitness shoes vs civilian every day shoes. Not everyone is outside doing PRT like we do, so the addition of using fields could change how the shoes hold up.

&#x200B;

Again, thank you all for the responses :) They have all been great!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eexwrhr] (score 77, diepte 0) heelies
[eey6zpm] (score 24, diepte 1) it's what took me from bravo to alpha in AGRs
[eey5x4i] (score 23, diepte 0) Max your two mile in shower shoes and it’s a no questions asked four day

Look that up, that’s just Army Command policy right there
[eexyw7h] (score 13, diepte 0) Brooks for me. They’re the only shoes that don’t fuck with my shins.
[eexz0tr] (score 10, diepte 0) It’s a very personal thing based on you ht/wt, running speed and style (toes or heels), gait (are you a heavy foot striker), imbalances such as over pronation or supination, etc... it changes as you age and slow down..  what worked for you in your 20s might not work now.  Companies have different shaped foot lasts and some will be more compatible than others; although it can change form model to model. 

As was already stated, go to a running specialty shop and get fitted for a pair that works best. After a couple f months if you really like them buy a second pair of the same model and rotate them.
[eezalnx] (score 7, diepte 2) Idk bro that's what the box said.
[eexwv26] (score 6, diepte 0) Every year I go to a running store and get fitted for a new pair of shoes. Don’t really have a specific brand but mostly just whatever they recommend for me.

Generally it’s New Balance.
[eeym3tn] (score 6, diepte 2) You keep a calm level tone when addressing the shoes.
[eexxkx4] (score 5, diepte 0) Nike freerun 4.0 - but I need to find something similar in a better brand.
[eexyu6o] (score 5, diepte 0) My feet, shins, knees, form, gait, etc. aren't yours.  Nor are they mine from even five years ago, to say nothing of a decade ago.  My recommendation is to listen to your body, not your eyes, and buy what's healthy for your situation.
[eey14rw] (score 5, diepte 0) I like my Nike Pegasus 35 turbo
[eey7jwe] (score 5, diepte 0) Merrell minimalist shoes. But I've spent a large portion of my life doing activities barefoot. And I've worn minimalist shoes for like 8 years. So I'm not afflicted by plantar fasciitis like some people who make the switch too aggressively.
[eeyvooe] (score 3, diepte 2) It took me from meeting your mom at FRG to being your step dad in one heely easy step
[eezdawe] (score 3, diepte 1) Not military (Yet) but I over pronate horrible. The new balance 860(?) have done wonders for me
[eexydk9] (score 3, diepte 0) I like New. Balance, Asics and Brooks. Currently wearing Brooks.
[eexze91] (score 3, diepte 0) I've worn Brooks since they have extra impact cushion. Adidas is out because that energy boost bullshit falls apart fairly quick. Currently I'm in Nike Vapormax.
[eey1y2u] (score 3, diepte 0) I used to be into minimalist shoe running but eventually it was catching up to me.  Now I use Brooks Ghost 10/11’s (after going to a running store) and have never felt better.
[eey3w8k] (score 3, diepte 2) Plantar fasciitis that I couldn’t get to go away, then went away almost immediately after switching to shoes with more motion control.
[eezkzxa] (score 3, diepte 0) Altra Superior.
[eey1tro] (score 2, diepte 1) Started wearing these last year and I love them.  I also got mine from a running store.  AAFES is currently running a sale on the Ghost 11’s for $70.
[eey0af0] (score 2, diepte 1 OP) Absolutely agreed! :) Looks is the last thing I ever care for. Just wanted to see what was popular. I know my shoes have definitely changed throughout the years, but no harm in seeing what everyone else enjoys :)
[efaw6ta] (score 2, diepte 2) Right now the Revel 2 and I love them
[eexyz1d] (score 2, diepte 0) Nike Air Zoom Structure

If you have ankle pain when you run, these are good.

Try taking a running step in slow motion. If your ankle is rotating out or in, these shoes will provide the extra support to stop the rotation and help you develope better running form. They also come in a waterproof version called Air Zoom Structure Shield.
[eey0yrb] (score 2, diepte 0) I wore asics for a long time, they treated me well and are comfortable but also heavy.  I wear Saucony Kinvaras now. They are real light and comfortable enough for my taste.
[eey3ilq] (score 2, diepte 0) Asics Gel Kayano. I'd been buying them for a while and went to a Fleet Feet; they confirmed using some app that the shoes were actually the correct ones for me.
[eey41sl] (score 2, diepte 0) Did same as most people are saying. Went to running store, got assessment, tried like 5 different ones and now I won’t wear anything but Newton Kismets. They’re really different and feel uncomfortable at first but they really helped me correct my gait.
[eey4s88] (score 2, diepte 0) I buy the $45 pair of ASICS at the px and pop in a pair of super feet insoles.
[eeydaoh] (score 2, diepte 1) I have used their Trail Glove series for a few years. Semi-minimal, just enough cushion to make the gravel path livable.

I'd not been running at all for months when I started, so there was no question of me overdoing it on the switch. Slow progression. Made me like running, which I never had before.
[eezkoq0] (score 2, diepte 2) Short runs. Wean yourself off the cushioned shoes into the minimalist ones over several weeks. Doesn't really matter for the occasional PT test, but if you're putting more serious mileage weekly, you can definitely hurt yourself going straight into it.
[eeyfciw] (score 2, diepte 0) Brooks Pureflow
[ef0vlou] (score 2, diepte 0) Brooks Glycerin

I am old and the extra cushion helps for after the run.
[ef1205u] (score 2, diepte 0) After I understood heel striking VS pose running and the arch shape of my foot: Brooks Ghost 9, or 10 works well for me.

&#x200B;

I can run 5 miles every other day with zero knee/shin/ankle pain now.
[ef1kkw1] (score 2, diepte 0) I buy Solomon's. 40% for military on experticity or whatever their new fucking name is (previously promotive). I've had 3 different kinds and they've all been awesome for both street and trail running.
[ef280nr] (score 2, diepte 0) Brooks Ghosts are a pretty good neutral shoe that’s a good shoe for just about anyone. 

Go to a RUNNING store. Not like Dick’s or a Finish Line, but a no balls runner’s equipment store, and get a gait analysis. They’ll help you out with what would be great for you and your style of running specifically
[ef6efds] (score 2, diepte 2) Huh, that’s unfortunate. I have put a lot of miles on mine but I only wear them while running, never for lifting or general tennis shoe usage.
[ef543gz] (score 2, diepte 0) Newtons. 20% off their site for military. Great shoes for all types of running. Takes a bit of time to get used to the nubs.
[eey8vab] (score 1, diepte 2) Started with the Ghost series at the 9’s, I’m on the 11’s now and don’t plan on stopping. Good cushion, traction, and fits really well. Last a decent while too.
[eey819g] (score 1, diepte 2) Word, just read the edit. 

Brooks, Nike, NB, Altra, Mizuno.  In the past five years.  Don't remember further back than that.  Nike and Altra died the quickest.

Edit: Newton was in there, too.  They hurt my shins something fierce.
[efavdta] (score 1, diepte 1) Which model are you running in?
[eey3t8k] (score 1, diepte 1) how did it catch up? knee pain?
[eezuu9k] (score 1, diepte 1) Brooks Ghost are the shiznit
[eey7y8j] (score 1, diepte 1) Yeah I'm a dummy and made the switch too aggressively. Felt great right up until my arch damn near tore in half.
[eeyl3uh] (score 1, diepte 1) How do you make the switch non aggressively
[eeyeko3] (score 1, diepte 0) I use to be die hard ASICS, but recently got a pair of Brooks Ghost 11s.  I will never go back.  These are awesome, especially if you run long distance
[eeyirch] (score 1, diepte 0) Anything under 3-5 miles, Saucony Freedom ISO. They're awesome in the gym too.

&#x200B;

Anything over 5 miles, Hoka Cliftons because they are soft as fuck, and surprisingly light too. 

&#x200B;

Hoka or Saucony FTW
[eez14p2] (score 1, diepte 0) Brooks ravenna 8
[eez7ocw] (score 1, diepte 0) I've been using Brooks for a couple years now. I have high arches and require stability for running. I used to have problem with shin splints and plantar fasciitis. Haven't had any of those issues since I started using Brooks.

One thing that'll probably help with making sure your shoes last is also taking into account the shoes tread and the material the shoe is made out of. Current duty station I mostly run outdoors on concrete or asphalt so my shoe liner is that knit sock type and the tread is a thin rubber with small bumps for paved grip. At a previous duty location when we did off road runs often, I had much thicker soles with plenty of grip and a plastic shoe liner and lasted a long time.
[ef2dsf4] (score 1, diepte 0) On Running is a fantastic brand
[ef6dxju] (score 1, diepte 1 OP) I gave it a try, but after only 2 months of moderate use they already began tearing. I expected more from them personally for $160 :(
[ef6ksjs] (score 1, diepte 3 OP) That's what I kept getting told as well is that it would be fantastic. I just use them as running shoes, not for an every day wear (as my civilian job expects business casual). I was hoping for some support from the store I got them from, as everyone recommended them, but no help there, and none from the company either...Oh well, just not for me :) Won't lie, they were great while they lasted though!
[ejej76l] (score 1, diepte 0) Hello all! I have started running over the last 2 years and I am looking for a good pair of shoes as well. I have tried Adidas boost but I am not pleased at all. The cushioning is insufficient and the feet are not protected enough. On the other hand, I have tried a pair of Saucony shoes which were quite comfortable, lightweight with a pretty good sole (that's the model [https://www.amazon.co.uk/dp/B077Y6KV94/](https://www.amazon.co.uk/dp/B077Y6KV94/?tag=scroogeamazonmrkt-21&creative=22374&creativeASIN=B077Y6KV94&linkCode=df0))

I am now considering of buying a pair of Asics I am between those 2:

[https://www.runnerinn.com/running/asics-gel-nimbus-20/136740014/p](https://www.runnerinn.com/running/asics-gel-nimbus-20/136740014/p)

[https://www.scrooge.co.uk/s/986115/Asics-Quantum-360-Knit-2-T840N-9023.html](https://www.scrooge.co.uk/s/986115/Asics-Quantum-360-Knit-2-T840N-9023.html)

Any recommendations?

&#x200B;

&#x200B;
[ejokmba] (score 1, diepte 1 OP) Honestly, I got the ASICS Gel Contend 5, and I LOVE them, so I would highly encourage the Gel series, so my vote on Gel Nimbus... (but may want to look at the Gel-Contend series as well :) )

Here is a link for it:  [https://www.asics.com/us/en-us/gel-contend-5/p/0020007904.401](https://www.asics.com/us/en-us/gel-contend-5/p/0020007904.401) 

&#x200B;
[eez76df] (score 0, diepte 1) Are you sure that's a shoe model? Sounds more like Nike moved into sports car territory.

=== THREAD 11lz3pm ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2023-03-08  SCORE: 30  REACTIES: 51
TITEL: Flat feet, been wearing orthotics for 20 years, and I just read that I should ditch them. Is this true?
POST (source_id=post):
Currently reading this book: [Run Better: How To Improve Your Running Technique and Prevent Injury](https://www.amazon.ca/Run-Better-Improve-Running-Technique/dp/1771642211/ref=sr_1_4?crid=336DNC5NEJSDZ&amp;keywords=jean+françois+harvey&amp;qid=1678288271&amp;sprefix=jean+françois+harve%2Caps%2C86&amp;sr=8-4)

I was a bit surprised to read that orthotics should in the majority of cases be worn on a temporary basis only, barring severe foot problem or such.

I have flat feet, been wearing custom orthotics for 20 years because as a kid I was barely able to walk the day after my soccer/football games—pain in my calves if I remember correctly. Orthotics have helped a lot, but I admit I haven’t tried to run/walk much without them since then. And I obviously wear those in neutral shoes.

Is there any general consensus on this?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jbey235] (score 52, diepte 0) My husband had the flattest feet ever and also wore orthotics all his life. He now has the most beautiful arches. Check out the book Whole Body Barefoot by Katy Bowman. Following the strength/stretching protocol religiously in there gave my husband arches within six months. It’s a process because you have to strengthen and mobilize everything from your toes up your entire posterior chain, but it’s worth it.
[jbfe2gs] (score 36, diepte 1) u/MuffinTopDeluxe ’s point about strength and mobility is key. If you’ve been wearing them for 20 years and decide to just not wear them and see what happens, I think you’re risking injury. 

That said, if you take the time to strengthen your lower legs, feet, and ankles, you’ll adapt and be stronger for it. Took me a solid 6months to adapt as well, but I haven’t worn them in about 8 years.
[jbex9k1] (score 18, diepte 0) If you havent tried them yet try Altras. Fixed everything for me. Cant wear anything else. Everyone is different tho
[jbfjjd3] (score 18, diepte 0) As a physical therapist, I too also look at orthotics as a temporary "crutch" for the foot and ankle. It's entirely possible to continue to run without orthotics, but you'll need to strengthen your foot and calf muscles so that your flat foot doesn't lead to injury. You could consider a gradual weaning off the orthotics too.
[jbfk58l] (score 15, diepte 0) If it's worked for you for 20 years without pain or injury then why do you want to change it? Because somebody that's never seen you wrote so in a book?    

That being said, I can share my personal experience. When I started running my ankles would hurt after every run. I was fitted for custom orthotics and it allowed me to run a little more, up to about 45km a week. After I developed some pain along the lateral side of my feet I wanted to try some runs in stability shoes without the orthotics. I haven't worn them since and now run in a mixture of stability and neutral shoes, up to 115 km per week injury free. It's taken a long time and your development can be sped up with some targeted strength and conditioning exercises.  

If you have a reason to try running without the orthotics I would suggest easing into it. Leave them out for a short run and stay on top of your running form. Strength exercises go a long way but it may be hard to figure out which ones work best for you. On top of that stretching and rolling tight muscles can help as well.
[jbf247r] (score 14, diepte 0) Are they working?
[jbfufqg] (score 10, diepte 1) As a podiatrist, this is exactly the answer. They sure are a crutch, and it’s rare where the literature supports using them full time for an active individual. They are to be exactly what the DPT said: temporary. There’s a significant amount of literature that shows that those that use them have decreased intrinsic musculature, so if you just ditch them, expect a new overuse injury. Take the time to build up both your intrinsic and extrinsic muscles while phasing them out over a period of time if you are trying to get away from them.

Edit: grammar
[jbf43zh] (score 9, diepte 0) I mean, if its working for you...
[jbfv9kv] (score 8, diepte 1) +1!!! Altras have saved me in so many ways. My flat feet used to get awful pain and injuries... awful PTs kept telling me to get $800 orthotics. Found Altras and I've never looked back!
[jbewbza] (score 6, diepte 0) It's probably extremely personal.

I found out I had flat feet as a older teen and wore orthotics for a few years but only in my daily shoes, not for running. I ditched them, and haven't had any issues since then. I only need insoles in my skates, I don't use them for any of my other shoes and boots despite being on my feet a lot. I'm pretty sure after running in minimalist shoes for years, my arches are less flat now than they used to be.
[jbfes38] (score 6, diepte 1) For me after a decade I now have one good arch and one still messed up, so I believe using them can also help like you say, although I have never seen any science about it.
[jbg9jkr] (score 5, diepte 1) Love the torin and escalante racer :))
[jbfg9tx] (score 3, diepte 1) I just have to pipe in to say I am a huge Katy Bowman fan.  Her work is amazing and has helped me in so many ways.
[jbh5g92] (score 3, diepte 2) Me, too. I actually found her work as I was trying to  fix my diastasis recti post-partum.
[jbf9ibk] (score 3, diepte 0) If they work for you then keep them. 

I don't believe in them personally, but why fix something that isn't broken.
[jbfw6fd] (score 3, diepte 2) https://media.giphy.com/media/pHb82xtBPfqEg/giphy.gif
[jbgjngo] (score 3, diepte 0) i dumped my orthotics and am glad i did -- but i probably did it too fast and caused injury.  as part of my rehab i got a pair of barefoot shoes (vivo) that i wear as much as possible and i feel that my feet are much stronger as a result. i now run in neutral / supportive trainers with no orthotics. injury mostly gone. if i was starting out i'd start with the barefooted shoes for walking around day to day for a while. making the change has opened up a whole bunch of new fun in terms of different shoes and i feel my feet and legs are stronger.
[jbgz7wv] (score 3, diepte 0) I had flat feet and custom orthotics for years as well. I took up slacklining since it seemed fun and by pure luck it worked my feet in such a way that my arches were restored.

If you're willing to give it a try I seriously recommend slacklining as an exercise for fixing flat feet. I had an immense amount of pain in my feet where my arches should have been after each slacklining session for my first month.

I asked other slackliners if they experienced the same thing and they looked at me like I had two heads.
[jbi3lti] (score 2, diepte 1) Exclusively ran barefoot on sand for 5 years in high-school and college, developed a wide midfoot and very flat feet, but everything is strong and stable. Currently in sized up CloudMonster with featureless, stiff insoles, and it's eliminated pain caused by running shoes. This is the complete opposite of all of the guidance I'd received for the past 2 years of getting into racing. Ran the change by an orthopedic specialist and he said if it works for you, go for it, and couldn't think of any specific concerns or things to watch out for. 

Do what works for you, test things until it works, and just make sure you're doing it for a productive reason. Plenty of people write things that you shouldnt listen to!
[jbi4bn0] (score 2, diepte 2) You are correct. Your body certainly makes adaptations and if it works for you without pain or injury there is no point in fixing it. Optimal for some is not optimal for others.
[jbhg8e0] (score 2, diepte 1) Yeah, like why?  I had raging PF for like 2 years and since I’ve been in orthotics can easily bang out 40+ miles a week and no injury for 5+ years.  (Shrug)
[jbf69qs] (score 2, diepte 0) I'm not a podiatrist but I do know that devices like that are essentially a crutch. you'll never developed an arch if you use them.
[jbffbzd] (score 2, diepte 0) I have very flat fleet and had some insoles for some time. Ditched them all, ran sub3 marathon, 100km/week etc never any problems.
[jbfmypl] (score 2, diepte 0) worked for me. not only did i ditch the orthotics, I also ditched stability running shoes.
[jbfpg8b] (score 2, diepte 0) If they work for you, I'd keep them.
[jbg3z5t] (score 2, diepte 0) Give it a shot, but take it very slowly over 6 months. Start by not wearing them on easy runs and slowly transition out of them. Use stability shoes, don't go straight to neutral trainers.

I ran with the same pair of custom orthotics from the time I was 14 until the time I was 33. I put thousands and thousands of miles on them - they were incredibly comfortable and I loved them. I don't remember why I got them, I think I had some sort of pain in high school cross country and they were prescribed because stability shoes and orthotics were in vogue at the time and I never questioned it.

  
While training for my first marathon, I read about the possibility of natural strengthening, and decided I wanted to try to phase them out. It wasn't smooth. I initially went too hard in neutral shoes and injured myself and gave myself PTT. 

What ended up being the final nail in the coffin for my orthotics was that it hurt to run with them after giving myself PTT. So for the month or so when I was recovering from the most acute symptoms, I had to run without them.

After that period of time, it never felt right to have them back in my shoe and I gave them up for good.  
I have now settled into running completely without orthotics, but have reverted to shoes that have mild stability - no posting or anything like that, just no shoes with super soft medial foam that's too neutral.

What I realized was that my orthotics were encouraging overstriding and a strong heel strike -  they were acting like high heels that were impeding my natural form and making running harder in the long run. I am happy to be rid of them, and only wish I'd tried sooner.
[jbgg77m] (score 2, diepte 0) I don’t have flat feet. Ive been running since I was 9yo. I’m 54yo now, so running effectively for 45yrs. I’m considered a late stage pronator and back in the 80s, 90s and early 00s I was always fitted with motion control shoes, some of the most structured shoes back in the day (brooks beast, Nike structure II, brooks adrenaline later to name a few). Developed a bad case of plantar fasciitis in 2010 following a marathon run in brooks adrenaline that limited my running to one run every few weeks because the plantar fasciitis in both feet were impacted and hurt even when I walked. After about 1 year with no relief or resolution I decided to run in some neutral shoes with a 4mm heel to toe drop (newtons) and after 1month my plantar fasciitis was fully resolved. Haven’t had any issues since and now run in only neutral shoes. 

The options available are much greater to me. Back in the day whenever one of the motion control shoes I used was updated I would have to spend weeks looking for a replacement that would work for me. 

So, I do think that you should try to adjust to running without the orthotics. I was prescribed orthotics in my past but I could never get comfortable running with them in my shoes.
[jbhym8r] (score 2, diepte 1) I over pronate and have been running in stability shoes for years, but lately have been thinking of making the same change as you! I do have some neutral trail runners, and feel like running in those feels better than in my kayanos.
[jbggslp] (score 2, diepte 0) Personal experience here, started running in high school without orthotics, got injured and was told I needed orthotics. I wore orthotics from that point forward for a good 20 years, got skeptical last year and ditched them, probably not smart. I proceeded to run what I had been and immediately had crazy tight muscles in my legs, I got scared but was ok taking this as an experiment to see what happened. After about a month, the tightness went away, no crazy stretching just normal stretching I'd be doing otherwise. I've been without orthotics for about a year or just over and so far, I don't remember what its like with them and have been just fine so to each their own but I ditched them and have been fine since then.
[jbh2b60] (score 2, diepte 0) Flat feet are a result of fallen arches, usually due to weakness. Orthotics and thick padding will help relieve the pain temporarily because they can force a fake arch to form or soften impact (make you feel the effects of poor form less severely), but they can’t replace a real, healthy arch, especially because the foam in any shoe will break down over time. Fortunately, you can strengthen feet surprisingly easily! I’d suggest reading up at fixflatfeet.com
[jbifkcm] (score 2, diepte 0) I dumped mine a few years ago. I have huge pronation due to a high torso/leg ratio.

After reading I-forget-what and going to a PT group who had adopted the low drop credo I slowly switched to low drop/flexible/neutral shoes with no orthotics (Altra).... and I was fine!

Well, more or less. I still had a niggling calf injury that had bothered me whenever I ran over twice a week. Then I read [this](https://www.runnerstribe.com/features/how-to-rehab-calf-strains-in-runners/) fine (long) article. Its message is clear: "If you've got repeated calf injuries, then you're not doing enough strength training". So now I do three gym sessions a week, including one legged calf raises with 33% of body weight (dumbell). Also daily hopping and rope jumping. With all that I, finally, seem to be fine. My running is not limited by injuries.

I use a range of shoes, some low drop, some not. But all neutral.
[jbgbiks] (score 1, diepte 1) Good point about the individuality of this given that only 1/3 of people who went on the barefoot running altered their gait. I would imagine it’s the same sort of proportion with low / no drop shoes too.
[jbi47dq] (score 1, diepte 1) Yes. I've never used 0 drop until i started trail running. But once I found Altras, it's like i leveled up. Dont know how i managed before.
[jblsu2u] (score 1, diepte 1) Yes if they fit your feet, but not everyone have rectangle feet
[jbig41b] (score 1, diepte 1) I'm not the runner most people are here but I had flat af feet going into an army unit where running and rucking was a way of life and I had no issues with running or staying on my feet. Ymmv
[jbihhip] (score 1, diepte 1) Because of your comment, I just bought the book on Kindle. Been structurally flat footed my whole life, but run in neutral shoes since they feel more comfortable than stability shoes
[jbfdp4g] (score 1, diepte 0) As previously stated by others it's probably personal and definitely a medical professional question but I will say I had no idea I had fallen arches until my 30s.  I ended up having the feeling of wasp stings in my feet and numbness and my doctor sent me for every kind of diagnostic.  The last scheduled one was with a chiropodist who could tell as soon as I stood on the floor.  She told me I could use off the shelf orthotics and they've worked great and I've been fine for a decade.  So for me, hiking and running without arch support leads (eventually) to the feeling of wasp stings in my toes.  It also leads to a lot of discomfort that I just assumed was part of life for a long time.
[jbgvamm] (score 1, diepte 2) Is this specifically related to those with flat fleet?  

I'm not sure I would draw the same conclusions when someone has high arches.
[je5bkj6] (score 1, diepte 2) &gt;Take the time to build up both your intrinsic and extrinsic muscles while phasing them out over a period of time if you are trying to get away from them.

where do i find good resources about this? thanks
[jbgpe6k] (score 1, diepte 0) I used to have flat fleet and after having some injuries, I've trained my glutes and core to the point where flat fleet are no longer an issue.

Just from my experience, I don't think that flat fleet are something you're stuck with forever, and doing a lot of lower core strength and mobility will help those arches come along a ton.
[jbh57hh] (score 1, diepte 1) Interesting! My 9-year old daughter inherited her father’s flat feet and having her in gymnastics classes since the summer has slowly built up her arches. It’s all about that foot and hip strength.
[jbix4jl] (score 1, diepte 0) /r/barefootrunning would like to have a word.
[jbji2yk] (score 1, diepte 0) Go to PT and get an assessment and recs from a professional that knows details about your case
[jbkdrs2] (score 1, diepte 0) i ditched orthotics and started doing all my running in (nonplated) racing flats. never had an injury since.
[jbw37z3] (score 1, diepte 0) If you check the medical literature it will tell you to wear orthotics if you’re feet are flat enough
[jbf0grh] (score 0, diepte 0) It depends upon why your feet are flat.
[jbgxl0f] (score 0, diepte 0) No
[jbhfmt9] (score 0, diepte 0) no
[jbj68y9] (score 0, diepte 0) If you are running injury free with the orthotics then there is really no reason to ditch them because you read some article.  I wear insoles and they prevent my plantar fasciitis from flaring.
[jbg194e] (score -1, diepte 0) Wear “motion control” shoes for your flat feet.  ASICS Gel nimbus16 was the greatest shoe I used that completely eliminated pain and help me to run miles and miles with no pain.  There are many motion control shoes out there.  Some have more cushion than other, wider, etc.  happy hunting
[jbg1gwf] (score -1, diepte 0) My podiatrist said to get the expensive athletic insoles for my running shoes.

=== THREAD 16g8lhu ===
SUBREDDIT: r/loseit
DATUM: 2023-09-11  SCORE: 12  REACTIES: 51
TITEL: What shoes do you all recommend for working out? No matter what shoe I wear (I’ve purchased and tried many) the soles of my feet hurt so bad during cardio.
POST (source_id=post):
Hello!

I’ve been on my weight loss journey for quite some time now but have stayed consistent since the beginning of July. I’ve dropped a total of 19 lbs and I’m super proud of myself. I am beginning to really enjoy physical activity, but my feet hurting is really posing an issue.

I’ve work many brands from Nike, adidas, new balance, etc. I’ve gone to a shoe store and have gotten my feet measured and fit for shoes. 

No matter what so shoe I’ve worn, the bottoms of my feet always hurt SO BAD throughout and after cardio workouts. I’ve gone to the doctor and they’ve found nothing. 

It’s incredibly frustrating and sometimes my feet hurt so bad I have to stop. I am currently wearing new balance 860. They seemed to work at first, but the same thing has begun happening as with any other shoe. 

I did have knee surgery last year in March. I had to get the patella in my left knee realigned and a new tendon placed in my knee. Although both of my feet hurt, the left is worse which is expected. 

Has anyone had this issue and found a fix? Any shoe that has helped? Anything I can do?

Thank you in advance!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k067kpf] (score 18, diepte 0) Hopefully you’ve been checked for stuff like plantar fasciitis or other physical issues that can cause for pain. If you’ve tried all those types of supportive shoes and it hasn’t helped, maybe stick to rowing, elliptical, cycling, swimming etc for awhile?
[k0687kh] (score 8, diepte 0) I prefer NB myself but if nothing is working I’d try switching up the type of cardio you’re doing. Perhaps cycling or the elliptical could help accomplish the same things you’re looking to do without the touch impact of running or other high impact exercises, especially with that knee..But just my two cents, anyways good luck!
[k06c6j9] (score 8, diepte 2) I would make the investment, then. Hokas start at like $125-$150, but if you order directly from their website, they have a 30 day no questions asked return policy.

At least to some extent, I've found with shoes that more expensive often does mean better quality.
[k06bdvn] (score 6, diepte 0) Have you tried any of the more expensive running shoe brands like Hokas? Nike, Adidas, etc, are fine, but they're more mass market and not really designed for heavy use.
[k06z488] (score 5, diepte 2) If you do have plantar fasciitis shoes aren't going to be the whole fix. I found doing PT exercises and lots of stretching including night splints (for an hour or so, not all night) really helped.
[k06zkqi] (score 3, diepte 2) Was it your general doctor or did you see a specialist? If it was just your GP, I would definitely push to see a specialist as they might see something that your GP missed. This definitely doesn’t sound like the fault of the shoes, you shouldn’t be in that much pain.
[k06c8ti] (score 3, diepte 0) Define cardio?

I run. Well if you can call it running lol. 

I was in the same position as you until I got some proper running shoes. Standard air cushioned trainers don't cut it. 

However, everyone is different unfortunately so you have to find what works best for you. Some people prefer "bare"foot shoes for running and some (myself included) prefer basically having suspension on our feet. 

I use Nike Pegasus. But ONLY for cardio. They aren't remotely suitable for every day or weights. They really are like having suspension on your feet.
[k06db1j] (score 3, diepte 1 OP) Jogging, walking, running, step aerobics, etc. 

I did come back to the running shoe store and they told me my feet are extremely flat and they supinate, they also think I have plantar fasciitis
[k06dgut] (score 3, diepte 0) Have you tried to strengthen the muscles in your feet? That can help a lot. If your feet are stronger, they can take more stress, just like other muscles. You can google physio exercises for your arches to start.
[k06lu98] (score 3, diepte 0) HOKA is the most comfortable shoe I have ever worn!  Super light and like walking in a cloud. A lot of nurses wear them as well as they’re on their feet all day. I have never bought another brand after trying them. It’s life changing. Also go to a place where they measure your feet and you might need wide tennis shoes, or insoles as well. My feet used to hurt all the time and I had blisters until I went someplace that really measured and told me the type of shoe that I needed a it was life-changing for that. My feet would hurt all the time, and I will get a terrible blisters on my feet as well.
[k06y5sm] (score 3, diepte 2) You won’t regret it.  I bought my 5th pair yesterday!
[k07i659] (score 3, diepte 4) I have the same issue and use superfeet insoles
[k06ovbx] (score 3, diepte 0) I have wide, flat feet. At first I was in love with Asics, but I recently got a pair of Brooks, and they are fantastic! Yes, they're $140/pair, but my feet are worth it.
[k06tnff] (score 3, diepte 0) What have you tried for insole options? I’m generally fine with my running shoes, but when I got my hiking boots I purchased insoles for my flat feet. (Yes, I’m now realizing I should probably add insoles for all of my shoes…)
[k06urk5] (score 3, diepte 0) How about physiotherapy? There are exercises for both the flat feet and plantar fasciitis.

Is it a burning pain? That can be fungal.

I have funky ankles and can't do the same thing too much. Mix it up and try something new? Rowing is amazing!
[k06w5xr] (score 3, diepte 0) Yes doctors are great to see, but a specialist like a sports doctor or physiotherapist would be a better choice. They’re trained to find the issue out. A physio will give you stretches, strengthening exercises and shoes fitting recommendations. A podiatrist will also help out by diagnosing any foot and ankle issues.
[k070f3i] (score 3, diepte 2) I have no arch in either foot. It causes a stress fracture in my inner ankle (long distance runner) due to the incorrect mechanics. Through a physio and podiatrist I’m now back running. 

My favourite shoe is the ASICS kayano. Wide and supportive.
[k07ctbz] (score 3, diepte 0) For plantar fasciitis, I found insoles to be more important than specific shoes.  Most running shoes have pretty generic insoles, even a bunch of expensive runners.  You might want to go get some orthotic inserts for your shoes or at least get cheap ones with arch support from the drugstore.

I also switched back to cycling and swimming as my cardio (rather than walking, which I was doing a lot of at the time, and in some crappy old hiking shoes) and that seemed to help, along with stretching.
[k068bzd] (score 2, diepte 1 OP) I have, but my doctor didn’t see anything. That was quite awhile ago though. I have an appointment in a couple of weeks and I will definitely bring this up then. 

Yeah I think I will have to change my exercises up for awhile until I figure out what’s going on. 

Thank you!
[k068jos] (score 2, diepte 1 OP) This is good advice, I really appreciate it!
[k086xbk] (score 2, diepte 1) disagree. Nike, adidas have lots of "lifestyle" shoes that look like gymwear but really aren't. But their running shoe line-up is solid.
[k06eufi] (score 2, diepte 2) If they're already looking at it I'd take their advice. I really like Pegasus but they may not be an option for you.. unless you're able to get insoles to adapt them.

Perhaps you can try a pair to get a feel for them and if you think they'll be good but they just don't fit your foot well ask what insole options might be available. No harm trying I guess but overall I'd trust their advice.
[k06zhvi] (score 2, diepte 3 OP) Thank you! I will start this
[k06cz7s] (score 2, diepte 1 OP) I just came back to the running store and they think I have plantar fasciitis. My feet are really flat and the sides of my feet kinda go toward the ground. I can’t remember the term she used.

Walking, running, jogging, step aerobics, etc.
[k06dosw] (score 2, diepte 1 OP) I have not! Thank you!
[k06h2p5] (score 2, diepte 0) Believe it or not Nike makes these low cut volleyball shoes that I wear to the gym just got them. They fit so snugly and have so much support idk if I can ever use another workout shoe for both lifting and cardio. They’re called the hyper speed court 

They’re Nike so they’re expensive at $90 so if you think you might get them maybe try them on first? Hopefully it’s a good Rec at least for me they are the perfect shoe
[k06xmzl] (score 2, diepte 1 OP) I went back to the running shoe store and they definitely recommended hoka!
[k06xu40] (score 2, diepte 1 OP) I have semi wide feet, not super wide at all. But they are VERY FLAT. I will look into Brooks! Thank you
[k0721h1] (score 2, diepte 0) My podiatrist recommends ASICS or Brookes and pairing them with powerstep pinnacle Maxx insoles, the insoles made a world of difference for my plantar fasciitis, I'd say cut my pain down by 30% within a week.
[k07jjg5] (score 2, diepte 1) This is true! I live Sole insoles because they make one with a lot of cushion and high arch. It's awesome. Vionic also makes a good one.
[k0a81pg] (score 2, diepte 2) I have some Vionic slippers and I really like them!
[k0702ja] (score 1, diepte 3 OP) My GP. I am going to call a podiatrist tomorrow to see if I can be seen without a referral. If not, at my appointment with my GP in a couple of weeks, I will request a referral! 

Yes the pain is really bad
[k08cfw3] (score 1, diepte 4) You need an app with a specialist. Some conditions (from personal experience) can be diagnosed only with X-rays or ultrasounds. 
Another option is that you may need special-maid insoles. But in some cases, your doctor can prescribe incisions in the area of pain (again, it depends on whether you have a medical condition)
[k06brun] (score 1, diepte 1 OP) I have not, but see a lot of recommendations
[k06dq4m] (score 1, diepte 3 OP) Thank you!!
[k06ck87] (score 1, diepte 0) So the shore store that assessed your feet said stuff about like pronation? They should’ve told you whether you need a stability shoe because you overpronate (feet turn inward as you walk).

I got my feet analyzed at Fleet Feet and they told me I overpronate and recommended shoes. I’ve been using a type of Asics and they work well.

What type of cardio are you doing? Walking?
[k06fk2j] (score 1, diepte 2) What kind of shoes did the store recommend?

Based on just a quick google search, it looks like you should not look for stability shoes that are designed for overpronation. You’d need to look for neutral shoes. See if this article is helpful: https://marathonhandbook.com/best-running-shoes-for-supination/

Might be good to do lower impact exercises for a while.
[k06cm29] (score 1, diepte 0) I would not say I am a trainer connoisseur, but I have tried a few brands. My personal favourites are Skechers. They are super light and cushioned inside. I would always pay more though and purchase trainers for running as I find the support and cushioning far superior than the shoes labelled for general fitness.
[k06e5za] (score 1, diepte 1 OP) Thank you!
[k06xonh] (score 1, diepte 1 OP) Thank you!
[k07hrid] (score 1, diepte 3) I just bought my second pair! They are the best. I do add my Sole brand insoles because my arch is SUPER high. I get plantar fasciitis if I'm not careful, so the insoles with high arch work well. Between those and my Hokas it's like walking on clouds.
[k07jwq1] (score 1, diepte 5) Those didn't have a high enough arch for me. My mother in law loves them, she's got flat feet and I believe she wears one they make specifically for flat feet.
[k07ka7v] (score 1, diepte 1) I second Brooks. ASICS are OK, but Brooks are so much more comfortable and supportive for me.
[k0813ge] (score 1, diepte 2) yep brooks. i have screws in my foot and can walk miles in brooks ghost
[k06wpzk] (score 1, diepte 1) REI has some insoles that make a huge difference. I just can't remember the brand name. Any associate in the shoe department should be able to guide you.

If you have Plantar Faucitis, see a podiatrist. They have treatment options. I had it for a time about 20 year ago and was miserable. Took about 6 months to heal.
[k06xzdo] (score 1, diepte 1 OP) Thank you!
[k074fih] (score 1, diepte 0) I have flat feet; I wear Converse with arch supports. 

I also swim and row to stay off them as much as possible
[k074nst] (score 1, diepte 0) Brooks Ghost series helped me immensely.  Very $$$$, but if they work, they work!
[k0756zh] (score 1, diepte 0) Look for road running shoes - they have a ton of extra cushioning.
[k0a93jo] (score 1, diepte 3) I have them too! They are awesome..
[k07evfo] (score 1, diepte 0) I had to switch to cycling from walking - I think it just has to do with nerves. See if you can work with a PT on flossing your nerves. When I finally got to a healthy weight the pain in my feet significantly reduced - this meant me getting my fasting blood sugar below 100. I am no longer prediabetic which definitely has an impact on your nerves.
[k07f3p3] (score 1, diepte 0) If you've had your shoes for a full year and have been pretty active then they may be due to be replaced. Usually it's 300-500 miles for a pair of running shoes and up to 1000 miles for hiking boots, after than the cushioning and soles are usually shot.

I wear different shoes depending on the activity. For hiking and cycling I have shoes with a very solid/stiff sole and for gym time/walking/running I have trail running shoes and basic hiking shoes. As for the brand you will have to try a few.

I had bad plantar fasciitis for a while and my doctor taught me to tape my feet to support them - it was such a huge help. Also ice and elevate when you are done with your workouts - if you get some residual swelling it can be really painful, and this is not uncommon in the feet when you've had surgery on the limb in question. I had hip surgery recently and get swelling in my feet if I am not careful to keep the swelling minimized.

Good luck!
[k08so7l] (score 1, diepte 0) Nike Pegasus 39 & 40 did the trick for me.    VERY cushioned heel strikes against the pavement.   That helped me tremendously.   Also...make sure your shoes are wide enough.  Many people dont realize they need something wider than the standard D width.   I bought my Nikes in extra wide....which i believe is 4E width.
[k0915hl] (score 1, diepte 0) Everyone in my family struggles with plantar fasciitis, and we have all reduced pain TREMENDOUSLY from wearing these socks at night. I’m sure your doctors have told you, but plantar fasciitis occurs when the muscles in your heel are too tight. This sock keeps your foot from getting too tight overnight. While this sock will be uncomfortable to fall asleep in at first, trust me it works! Within a week you’ll be used to it. I wore it every night for 3 months, then just periodically if I felt the pain start at all. Now it’s been probably about a year of running/walking no pain, no need for the sock. I don’t know why doctors don’t recommend this sock! 

https://a.co/d/21Al63X
PS - You don’t need to wear this too tight, just enough to keep your foot from bending completely forward!
[k09os6d] (score 1, diepte 0) I had a lot of shoe problems too. But this year I randomly picked up a pair of Reeboks at Marshals and they’ve been my most comfortable pairs of shoes yet. Hoka is also a really great brand but vv expensive.

