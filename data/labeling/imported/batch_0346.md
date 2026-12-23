# Label-batch batch_0346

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
Schrijf het resultaat naar `batch_0346.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: pzknp9, uvs3yr, 1wx9meg, 1d8w16r).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD pzknp9 ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2021-10-02  SCORE: 3  REACTIES: 36
TITEL: Super shoe for overpronators
POST (source_id=post):
Basically as the title says. Is there a supershoe for someone with a flat foot who overpronates on that side? I've tried the rc elite v2 and no luck. My usual shoes are the clifton 8s and nb freshfoam more v3s.

This is with the intention of doing a marathon later this month so cushion would be ideal (yes I've left it late, had all my eggs in the rc elite basket). If there is no such thing, what would everyone consider the fastest shoe with these in mind?

Recently got the endorphin speeds which are good up till 10k, but any further and i get ankle pain on that one side. Really felt my right foot turning in later on into the race and I've barely ran since 

Any help appreciated, if not i guess I'll stick with my trusty cliftons. Thank you

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hf1guu5] (score 8, diepte 0) Maybe the Rocket X or Carbon X 2? Try the original RC Elite. Vaporfly seems to work well with everyone, minus heel strikers.
[hf1yjy8] (score 5, diepte 0) +1 from me on the Carbon X.  As someone with mild over pronation I find them very stable.  I thought it may be attributed to the firmer foam and forked plate but not sure.  I will say that they may not be as “super” as some of the other super shoes.  Don’t seem to throw you forward as much.
[hf2qqw4] (score 5, diepte 0) Can vouch for the adidas adizero adios pro 2. I overpronate a lot and usually run in the asics gel kayano. The adios pro 2 is great and comfortably fits my orthotics
[hf1tx4w] (score 4, diepte 3) I’m not sure you ca get stability and soft? Perhaps I’m missing something though, i mostly wear Asics 2000 which are a mild stability option and love the glide ride (not super shoes, but stable rocker plate).

Surely softness is never going to be able to provide stability?
[hf1kryy] (score 4, diepte 0) You might have luck with the Carbon X, as they’re a decently wide and stable platform. I find them okay for speed days and racing. 

The RC Elites and Vaporflys are both terrible for pronators. I have luck with the Speeds, but it seems you don’t.
[hf1hvdc] (score 3, diepte 1 OP) Forgot to mention! I actually currently have some vaporfly which i ordered since they were half price (horrible colour) and i used them for the first time tonight on a 5k treadmill run & I've been left with a blister on my left (usually my good) foot. I'll give them one more go probably before returning but i presume they're too narrow for me or something?

The carbon x2 is one I've always had my eye on but it's regarded as firmer isn't it and I'm used to softer shoes so I've always been on the fence!
[hf1skfh] (score 3, diepte 2) Idk seems that soft really isn't your thing. Or maybe they are just too soft. Super shoes are great, but you can still kick ass in a normal shoe. Friend runs only in NB 1080's v##. She's done Boston 8 years counting, minus 2020 due to Covid. She has two shoes, Altra something or other and those NB's. 

Also I've found that some shoes just suck on treadmills. I use my Atreyu for treadmill runs anything that has a high stack just feels unstable no matter the speed or settings.
[hf2z1a5] (score 3, diepte 4) What's your strength training like? How often? Routine?
[hf4fqvq] (score 3, diepte 0) Speed Freek is remarkably stable.
[hf1h0j3] (score 2, diepte 0) according to [Doctorsofrunning.com](https://Doctorsofrunning.com) the The Adidas adios pro 2 has some stability to it. i think they mention the ASICS Metaspeed Sky too
[hf1ljgs] (score 2, diepte 2) Thanks for shoutout! We had a conversation on it in our recent podcast if you’d like more details. Here’s the clip: https://youtu.be/eG2iBZ7dhQY
[hf4v6fz] (score 2, diepte 2) I'm in the states so I'm not sure. Does Skechers not have a uk site?
[hf8f3ka] (score 2, diepte 4) Yes, but with the same plate. Just as stable but less stack. I use the speed elite for 5km Road races and track work.
[hf4omt2] (score 2, diepte 0) If it was me, given how late it is, I’d think about the Hoka Rincon. If the Clifton is a safe choice this shouldn’t be too different. Not super shoe by any means but lighter and racier.

If you wanted a shot in the dark and can try them at no risk quickly maybe the Puma Deviate Elite?

But I’d play safe and go Rincon.
[hfcaq3v] (score 2, diepte 0) Trys asics they specifically design shoes for over pronation
[hffj9k3] (score 2, diepte 2) Well maybe something like a kayano 28 or go to the website and filter for over pronation and go from there
[hfdsfxl] (score 2, diepte 0) I posted [this](https://old.reddit.com/r/RunningShoeGeeks/comments/py4ble/super_shoes_for_decidedly_nonsuper_feet_your/) thread a few days ago and I've had similar experiences/heard similar things. Read through my input and/or the comments in you're interested. I went ahead and ordered a pair of Brooks Hyperion Elite v2 as I was able to try on a friend's pair at a local run club and I thought they were excellent, albeit I now have a fully Brooks rotation (Ghost 13, Hyp. Tempo, and Hyp. Elite 2) which might just mean I enjoy the last shape and overall feel of Brooks. 

TBH at this point this close to the race I'd try to just stick with something as similar as possible to the Clifton. The Carbon X 2 might be good for you in terms of inherent stability and just the hoka last/construction pattern in general, though I got to try it on a few weeks back and, at least for me, I think it might be the single worst fitting upper of any shoe I've ever tried on. The rincon might be okay but I tried on a pair of the first version a year or so ago and thought the upper felt super flimsy and unsupportive.
[hf1grzo] (score 1, diepte 0) Nike Vaporflys are worth exploring.
[hf1hal8] (score 1, diepte 1 OP) Forgot to mention! I actually currently have some which i ordered since they were half price (horrible colour) and i used them for the first time tonight on a 5k treadmill run & I've been left with a blister on my left (usually my good) foot. I'll give them one more go probably before returning but i presume they're too narrow for me or something?
[j5smpfr] (score 1, diepte 1) How can that shoe work for overpronators if  the midsole and heel are the narrowest and softest of most other shoes? It can be “tolerated” if there is no discomfort (especially for long distances) but I feel overpronators need to comfortably have a forefoot striking pattern.

I’m trying to fit into the VFN % with practice in form, but it’s hard for me to imagine that running more than a 10k is healthy in that shoe, as a fellow overpronator, who has no flat foot, but narrow heel, mid, and a large toebox.
[hf2xpgz] (score 1, diepte 3 OP) God damn, she's smashing it. I'm useless, a best case scenario for me is like sub 4 so i don't even warrant a super shoe, i just wana know i gave it my best shot tbh, this is my first year running really and i wana branch more into triathlons next year so i was just hoping for a reasonable time incase i don't do another marathon again anytime soon

That would make sense, the speeds feel really stable to be fair, but for some reason after about 8 miles me right foot just completely turn inwards and feels like it's falling off the foam making it insanely hard to run
[hf2xpyt] (score 1, diepte 4) 8 miles is 12.87 km
[hf2xwg4] (score 1, diepte 3 OP) I'll check it out now! Thank you so much
[hf1s13j] (score 1, diepte 2) The metaspeed is pretty firm I'd you are used to soft, just an FYI.
[hf2xdn9] (score 1, diepte 4 OP) I get you, appreciate the insight, I'll have a look at them now!
[hf2xbey] (score 1, diepte 3 OP) That makes sense, i dunno what I'm talking about tbh i just said my perfect shoe and hoped I'd get the closest answers, thank you
[hf2xv3p] (score 1, diepte 1 OP) The carbon x was actually my next go to, that makes sense, i just see them on offer and I'm like ahh i have to give them a go. Get returned soon after unfortunately. I do really like the speeds but about 8 miles in my right foot just completely turns inwards for some reason, makes my ankle insanely painful and i can barely run
[hf2xvn8] (score 1, diepte 2) 8 miles is 12.87 km
[hf2x7sc] (score 1, diepte 1 OP) I probably don't warrant a super shoe anyway, I'm not very fast (only looking for like 9 minute miles) but i just wanted to know i gave my marathon everything tbh. That and the adios pro 2 seem to be the front runners atm, thank you
[hf2x2z7] (score 1, diepte 1 OP) I'll have a good look into it now, thank you!
[hf4ocna] (score 1, diepte 1 OP) I was looking at them earlier but i couldn't really find any, any ideas how to go about getting them in the uk?
[hf4yq1z] (score 1, diepte 3 OP) They have the speed elite hyper but not the speed freek, they're different shoes right?
[hf95lqf] (score 1, diepte 5 OP) Ahh okay i get you, thank you
[hf4twb1] (score 1, diepte 1 OP) Appreciate that, i was tempted to get the rincons a while ago just for general use but i always saw the durability was poor so i never went for it. Appreciate the advice, I'll definitely consider it
[hfe0ykm] (score 1, diepte 1 OP) I'll have a look now thank you so much 

The carbon were mt front runners but now I'm unsure just because theyre supposed to feel firmer. I feel like maybe I'm just not cut out for a super shoe at the moment. Its annoying i was so heavily convinced the rc elites would work so now I've left myself with no time to find a new one. Appreciate the input and I'll read through now. Thank you
[hf2zfxc] (score 0, diepte 5 OP) Not the best, but then neither is my running or diet or anything so there's a ton of stuff i need to work on really. I try and do basic compound lifts once a week so deadlifts, squats, bench etc. Not very heavy, I'm not strong at all. But i try to get that sort of stuff done once per week and that's about it tbh, generally in the either 3-5 rep range if I'm going heavier or like 10-15 if I'm going lighter, i try and mix it up a bit
[hf1hion] (score 0, diepte 1 OP) Hadn't even considered that to be honest. I really like the look of the metaspeed sky actually but the price is a bit off putting (normally i get my shoes off a site called wiggle where i get a 12% off loyalty thing, unfortunately they dont sell those on wiggle) but I'll definitely look more into both. Thank you

=== THREAD uvs3yr ===
SUBREDDIT: r/BuyItForLife
DATUM: 2022-05-23  SCORE: 34  REACTIES: 36
TITEL: Shoes for standing and walking on concrete floors all day?
POST (source_id=post):
I read a lot of old posts about what shoes to get but the shoe recommendations are different depending on the year they were posted. The general consensus seems to be HOKA , Red Wing, and dansko clogs. Does anyone have experience with these shoes in a work environment similar to mine? I work in a restaurant, walking on hard slippery floors for like 10 hours. I do not get to sit down until break time. I desperately need shoes that help alienate my foot pain. I feel like I have to drag my feet to walk home at the end of the day.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i9nopgd] (score 21, diepte 0) Tbh nothing beats actual workboots for standing all day.  No sneaker, no Dr Martens or whatever ppl swear by. I'd say even Red wings heritage styles are questionable as for the most part they're just fashion roleplaying boots by today's standards.
I personally like Redback or Rossi boots
[i9ngyg4] (score 13, diepte 0) You might want to go ask this at /r/KitchenConfidential too - that's a sub for folks that work in your industry and they'll probably have some opinions for you.
[nae3rwl] (score 10, diepte 0) Youll get better answers if you ask this in some shoe specific sub reddit. Bifl is more about budget and durability.
Anyways id have said hoka too but theyre heavy on cushioning which makes em kinda wobbly for hardwood floors. Theyre generally more appropriate for walks or runs. You don't need such hardcore shoes just for comfort while standing. Something with mediocre support would hold up much better for you like brooks or skechers. Cushioning with them is good enough to not tire out your feet during long work hours and the arch support works well for all foot shapes.
[This list](https://grassrouteguide.com/best__shoes___s) has a couple good ones which you could wear to work if you like a more formal look.
[i9ngzn9] (score 9, diepte 0) \+1 for redwing. especially ones with shanks in them. theyre a tough break in but will genuinely last you the rest of your life. any goodyear welted boot will work though, not just redwing. once the sole wears out you can take it to a cobbler and they can put a new sole on for you
[i9nku5o] (score 5, diepte 0) I've been using "[Timberland PRO Titan 6 Inch Alloy Safety Toe Industrial Work Boot](https://www.amazon.com/Timberland-PRO-26063-Workboot-Coffee/dp/B000XEM8EY?ref_=ast_sto_dp&th=1)" There's a work shoe version too. 

So I don't work in a restaurant, I work at an arena. Concrete floors galore. There's some of the floors that are up to 19" thick. I walk about 5 miles on a slow day, (nine hour shift) around 35 miles on a concert day, (12-18 hour+ shifts) These have held up for me. But I've also made sure to have proper upkeep on them, clean them when they get dirty, don't let them stay wet, used saddle soap... 

I've had them for 18 months now, still going strong. NOT waterproof though. Water resistant. You can walk through puddles or spills, but a pressure washing day and you're going to have wet socks. :/ (leaks at eyelets)
[i9nehr4] (score 4, diepte 0) Love my new balance shoes if you go into the store they have a machine that finds the perfect shoes for your feet and the perfect insoles as well to support you the best
[i9o84d1] (score 4, diepte 1) Came here to say this. I have their boots for industrial work and even their insoles (the ones you stand on the machine for) in my casual shoes for after the industrial work is done. Their insoles are worth the money.
[i9nqq9u] (score 4, diepte 0) Redwing SS 2.0 are very comfortable, and very light. The weight makes a big difference. Those, your insole of choice and good socks. Your feet will thank you.
[i9o5sxk] (score 4, diepte 0) Your question is not a BIFL one, but a use case one.  If foot pain is your primary concern, this is what you should do:

Visit a podiatrist.  Perhaps there is a physiological issue you are unaware of.  Perhaps you need professional inserts.  This visit will rule out a legitimate medical reason and recommend an analgesic.  If, after a visit, you have ruled the body out as a reason, then you need to start trying on shoes and seeing what is comfortable to YOU as no one online can tell you what is comfortable.  Probably the best and easiest solution is a Red Wings store.
[i9ofiuq] (score 3, diepte 0) You'll want soft, supportive shoes, not BIFL shoes. Consider rockport or ecco. You'll burn through the sole but it's like walking on cloud nine.
[i9qf7ti] (score 2, diepte 1) Do this. I recently went to a podiatrist due to plantar fasciitis from being on my feet all day. They molded my feet to make custom inserts and they make a huge difference. They take some getting used to but now I find them incredibly comfortable and have no more foot pain.

I’ll also add that they recommended keen hiking shoes. Although definitely not bifl, they are comfortable and have a roomy toe box.
[i9o83p1] (score 2, diepte 0) I got redback lace up steel caps for my work (retail, concrete floor) and I couldn't be happier.

As comfortable as runners, with ankle support and a steel toe, non slip etc.

I was alternating runners and docs before these and this is the best of both worlds.

They make everything in steel toe and non steel toe if you want it to be even lighter.

Edit: redback are not Goodyear welted so are NOT BIFL. As far as I know 

however they'll last a long time, are built extremely well.
[i9okpj4] (score 2, diepte 0) I love my Danskos but I am not sure about the grip on slippery kitchen floors.
[i9osbgp] (score 2, diepte 0) I ran a Deli for all of my working life, and what I swore by was - cheapass anti-slip shoes that are extremely easy to just hose off, or replace entirely for very little when they got beat up too much. The kind you can just slip on without laces, that are basically crocs without holes and with more protection, but formed from a single piece of tough material, are best.

The trick is supplementing those with layers and layers of insoles. I ended up prefering some nice gel insoles as my base, and layering normal insoles beneath or above those, as needed. The amount I used and in what order changed weekly or sometimes even more often, as I felt necessary.

Because I used so many layers of insoles, I had to adjust my shoe size to be a bit larger fitting than normal to accommodate. It worked marvelously and I would not recommend anything different for working in a kitchen.

Adding to this... This is what I settled on after initially trying to invest in much more expensive shoes, and finding that they weren't worthwhile because they wore out too fast in my line of work. The constant movement on concrete flooring ended up being the last issue I solved, and the insoles completely took care of it.
[i9phybt] (score 2, diepte 0) In addition to new shoes, I prescribe you a good ab workout routine.
[i9pk2mn] (score 2, diepte 0) Used Dansko’s (staple clogs) for nearly a decade in the industry. Would never go another route for my non slip needs.
[i9psqf8] (score 2, diepte 0) I have flat feet and worked on my feet until I graduated college.  Ecco shoes were by far the most comfortable.  Worth the price.  Didn't require any special insole.
[n8tnbha] (score 2, diepte 1) My NB shoes were junk while working in a restaurant.. fell apart after 1.5 months.. I was bummed because they were cute lol.
[o6nqk7t] (score 2, diepte 1) What model New Balance? Thank you
[o3hqy29] (score 1, diepte 1) Our Red-Wing store here in Wichita even cleans them for free! They truly clean them like a video you see on youtube, put new laces in every time and make any minor repairs if needed. My ex was an executive chef, and on his feet for HOURS in the kitchen, and had 3 pairs of low Oxfords that he rotated through for years and years.  As one finally was beyond the serviceable life for high end dining presentation, he'd work a new pair in. Lol, and those shoes were gross from the kitchen  - sometimes flour and random oils forming a disgusting crust, they'd look and smell like new after they'd service them. That crew was well looked after as far as treats, crew meals (there were only like 8 workers) and spreads at the holidays.  Class company for sure.
[i9s6y2s] (score 1, diepte 1) I work in restaurants and love my redbacks so much! Highly recommended
[j36pos4] (score 1, diepte 1) Not everyone can spend 300 dollars on a pair of work shoes
[j372spj] (score 1, diepte 2) While you are right, this sub has no price limit and OP set no budget.  Why lament about price when OP didn't?
[k25juff] (score 1, diepte 2) Ha! Your feet don't really hurt, if you care more about 300.
[k3nhi5v] (score 1, diepte 3) Unless you can't afford $300 shoes.... most can't no matter the pain.
[lv8fay8] (score 1, diepte 4) Plenty of people spend $300+ on shoes
[lv8hvzw] (score 1, diepte 5) Plenty of people spend $300+ on drugs as well, doesn't mean they can afford it.
[mg6jx1u] (score 1, diepte 4) Agree. Also, OP works in the restaurant industry. Not likely they are rich, unless they're a celebrity chef or an owner!
[n2cfh6c] (score 1, diepte 3) Some people don't have 300.00
[onvgkv1] (score 1, diepte 2) I don’t think they are wrong for telling us about shoes that cost three hundred dollars. OP didn’t specify a price range. 

But I know that is a lot of money for shoes.  I work part time in a low income area and that’s most of my check!
[i9oocc9] (score 1, diepte 0) I’m a bartender and nothing has worked for me until I got my HOKAs with custom insoles. I couldn’t live without them.
[i9p9gc4] (score 1, diepte 0) I've always had good luck with the durability of the Timberland Pro line of boots, the only shortcoming of them is the insole. With a good set of Dr. Scholl's in them I make it through 10+ hour days in a large scale bakery/kitchen with little to no foot/back pain from standing.
[i9piw5c] (score 1, diepte 0) https://klogsfootwear.com/galley-black_full_grain/

Dansko clogs are very hard and not at all cushion-y and the raised heal is know to be problematic for rolled ankles in the nursing world. I wear these shoes I linked from the klogs brand. They are very comfortable during my shifts. The pair I have now have lasted for several years. I am about to buy new insoles for them, but the exterior of the show and the sole have lasted a very long time. Definitely helps keep me from fatigue while standing and walking all day.
[ia58l07] (score 1, diepte 1) I came here to say this. My husband and I both had Klogs for years. I was working 15+ hr days and my feet didn't hurt (not in that way anyway). You have to replace the insoles occasionally, but its $20 and its like you have new shoes again. We have both escaped restaurants in the last few years, and don't need nonslips anymore, but he still puts Klogs insoles in his Blundstones work boots.


I had these
https://klogsfootwear.com/naples-black_smooth/


*typo
[ia59n5n] (score 1, diepte 2) Yes!!! I legitimately am able to walk around hospital floors all day (12 hrs) and not feel like my body is going to give out. They are extremely comfortable and durable.
[i9qb6nd] (score 1, diepte 0) I'd personally prioritize good insoles instead of shoes tbh. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my back pain went away (and foot pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable. Work well from beginning of shift to the end .
[i9ql3oj] (score 1, diepte 1) So much this. I was a mechanic for decades and would stand on concrete all day with all kinds of different shoes and in my experience it's all about the insoles. Once I got health insurance I got some custom orthotics which were game changers for my Morton's neuroma. Now I use [Powerstep](https://powerstep.com/) insoles and can have a pair in every set of shoes for much less than one pair of custom orthotics. I'll check out the Fulton's next time just to see.
[l7e4j3q] (score 1, diepte 2) I know this an old post but I see on the Powerstep site that there's a referral discount: new customer gets $15 off, they make a purchase and you get a $15 coupon. Any interest in sharing an updated link?
[i9qd9iq] (score 1, diepte 0) Have you tried something lighter? If you work in a restaurant, don’t you think a BOOT is just so heavy? 

I am obsessed with my New Balance shoes. They are ugly and tattered looking now but they are light as a feather. Had them for 8 years and wore them DAILY working as a PSW and waitress. Washed them HEAVILY in the machine too. I don’t have issues with back pain and support though other than the normal wear and tear. They were just so damn light I actually felt like I was wearing nothing at all. 

Recently I bought a new pair of New Balance with a super thick sole because I now work in a hospital with concrete floors and my feet were becoming fatigued with the thinner soled shoes. So far they are good too. Hoping they last as long as my previous pair.
[n8zckpr] (score 1, diepte 2) Confirmed they didn’t last. I was so sad. They honestly lasted about 8 months MAX. 

Hokas so far have been the best for foot fatigue, but I’ve only been wearing them for 6 months so far so cannot speak to longevity
[o6pnfxz] (score 1, diepte 2) Fresh Foam Roav. Don’t buy them. 

They lasted NO WHERE NEAR AS LONG as my previous new balance. And not good for 12 hour shifts like my old ones. The fabric was frayed within a few months and they sucked. 

I am now using Hokas Kawanas 2 for the past year. Great comfort, super good on my back and foot.
[i9qf8gm] (score 1, diepte 0) Finn Shoes.   Expensive but worth it.
[i9qkw12] (score 1, diepte 0) I'm on terrazzo, concrete, and asphalt 99% of the time. And I swear by my Red Wings. Not a restaurant environment but man, if you're gonna be on your feet 8+ hours a day, the difference between Red Wings and bargain bin is night and day.
[i9r31ae] (score 1, diepte 0) I used to work retail, and tried nearly everything within my budget over the years. Various shoes provided different levels of comfort and support. 

The shoes I go back to time and again are Z-Coil. I'm on mobile and don't know how to provide a link for you at the mo, but they have springs in the heel of the soles, and I cannot tell you how much relief they provide. They come in dozens of styles, so adaptable to any workplace or hobby. Can't praise them enough, hope you find something that works for you OP.
[i9r4vrl] (score 1, diepte 0) Redwing. I work construction so durability is huge for me. I really beat the hell of my boots, I am constantly kicking metal, getting showered in sparks, and getting covered in dust that drys out the leather. They last 2-3x as long as other boots and are very comfortable when broken in. I would say about 80% of my coworkers have redwings. Redwing makes a bunch of footwear too not just boots for construction. They also will treat the leather for free anytime you bring them in and give you new laces.
[i9rtq06] (score 1, diepte 0) Boots with the white vibram wedge soles. They will wear quick but performs well on concrete
[i9s3h75] (score 1, diepte 0) I wear Keens. I like the them but I doubt they’re buy it for life. My beat advice is lose weight. Stretch well before work and keep your weight balanced between both feet the best you can.
[i9s3n9u] (score 1, diepte 0) Footprint Kingfoam shoe insoles absorb over 95% of impact. You put then in the oven and then mold then for your specific feet. They can be remolded over and over again. Seriously, last for YEARS!
[i9s4f5z] (score 1, diepte 0) Blundstones. Comfy from the get go. Excellent grip for what you want.
[i9v9v1a] (score 1, diepte 0) I wear new balance 1080s.  I work in a hospital lab and dont sit down much in a 12 hour shift.  I also buy a padded insole  to replace the one that  comes with the shoe to add a little more support.


I will also recommend that you get some zensah compression sleeves for your legs.  They really do help with foot/leg pain.


You will either absolutely love or absolutely hate danskos. There is in between.   Im not a fan, they are heavy and make me walk different bc im trying to keep them on.
[ia16a45] (score 1, diepte 0) A variety of boot options and gel inserts. I used to change my boots at lunchtime when I worked in a warehouse.
[j9dssbq] (score 1, diepte 0) When I was valet Parker all we did we ran on concrete all day long over 8 hours and it wasn't just in a parking lot up the stairs and down the stairs there's also another place for class A Vehicles which was also on the street running as well straight back and forth back and forth especially during Hot August Nights shin splints unbelievable my feet were on fire hands down the Nike Air Max immediately relief that's the way to do it it's the Air Max Nike hands down and it really proved to me that shoes do make a big difference
[jz7wmwe] (score 1, diepte 0) I used to work as a line cook in a busy restaurant, so I totally understand the foot pain that comes with being on your feet for 10+ hours on hard concrete. My feet would absolutely ache by the end of each shift. I tried various shoes - basic sneakers, cheap shoes with "comfort" insoles, even some clog style shoes. But nothing really helped reduce that bone-tired feeling in my feet.  
Then I discovered Brooks Ghost sneakers. The first time I wore them to work, it was like a revelation for my feet! The cushioning felt much more supportive and shock-absorbent compared to other sneakers I had worn. My feet still got tired of course, but not nearly as bad. I no longer had that shooting pain in my heels or arches while working.  
After my first pair wore out, I bought another pair of Ghost sneakers. And then another after that. I've been wearing them for years now and have convinced some of my co-workers to try them too. We all agree - Brooks Ghosts are absolute life-savers for anyone who spends all day on their feet on hard floors. I can't recommend them enough if you need comfortable, supportive shoes that help reduce fatigue and foot pain. They made such a difference for me and my tired chef feet!
[l6ljlti] (score 1, diepte 0) Check out [orthotic shoes from orthofeet](https://tinktech.link/7jj7ta). They are specifically made for plantar fasciitis. I have the nira hands free and they are really comfortable to wear all day.
[lckod8q] (score 1, diepte 0) I stand all day long but use a barefoot shoe, I am using Hykes Pinnacle and makes a big difference once you get used to them.
[lfs466x] (score 1, diepte 1) This account claims to be a customer, but has also admitted to working for Hykes. Do not assume their reviews are genuine please.

[https://imgur.com/a/7Bwvt18](https://imgur.com/a/7Bwvt18)

This user is in breach of the Reddit Content Policy, rule 5, for "impersonating an individual or an entity in a misleading or deceptive manner."
[mg6otho] (score 1, diepte 2) Wow. Good call. If you click on their profile, literally half of the conversations are saying exactly what he said above, like a marketing robot. Then the other half are for laser hair removal.. I imagine they work for a laser co also!
[lddfnw8] (score 1, diepte 0) Hykes Escapes
[lqc2izz] (score 1, diepte 0) Hoka bondi 7 senior for restaurant workers. I use the bondi 8 for walking around the warehouse I manage. I've been using Hokas for the past 3 years and nothing beats the comfortability. I'm a big guy. 6'3" 350lbs.
(20 reacties met lagere score weggelaten)

=== THREAD 1wx9meg ===
SUBREDDIT: r/walmart
DATUM: 2026-10-04  SCORE: 12  REACTIES: 36
TITEL: Tore Up My Feet 3rd Shift
POST (source_id=post):
(28NB) I started in August and go to school during the day. My feet are fucked. It hurts to stand amd lay down. I figured it was tendinitis or plantar fascitis from what my PCP said. It’s now moved to my other foot. The bones hurt, the muscles hurt. I didn’t even get to report it to HR. 

I was told (after mentioning my foot pain) that I was too slow for the preferred pace, so I requested to move to a different department during the day for a better fit. Except I *can’t* do that either, because I just started working here. I’m at a loss of what to do. My doctor has offered to supply notes but “we don’t take doctors’ notes.” 

What do I do?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pdrtftz] (score 24, diepte 0) Realistically, if you work at Walmart, you are going to spend most of the day standing on concrete, which is not good for your feet or knees. 
  
Got no advice, but to a certain extent you do get used to it. When I started, I sometimes literally had to crawl out of my truck to my home because my feed hurt so much. Get decent shoes, I like Sketchers, and that can help.
[pdrw5h5] (score 11, diepte 0) You need better shoes for sure. They’re probs gonna be ugly, but good shoes save your body from the feet up. Personally, I bought boots made for corrections/police officers. They’re made for standing, concrete, slip resistant. They didn’t need a breaking In period. I got them from 5.11 tactical.

Look up some feet stretches and exercises for after work. Consider soaking them in a magnesium bath too.
[pdsmtt7] (score 8, diepte 2) I know this sounds counter intuitive but having to sets of insoles can actually hurt more than help. It makes your foot crammed into your shoe, and it doesnt let the insoles distribute your weight in the way they were designed to. I used to use two a lot thinking it has to be better since ive always worked jobs where im on my feet all day. But youre better off trying to get one really good one and take your old ones out.
[pdsdadz] (score 8, diepte 0) Good shoes and go to a place that will measure your feet for you. Your feet change sizes. I went after years of cursing my feet and found I should be in a size bigger and have wider feet then I thought. Insoles help but don't replace good footwear. I love my Hookahs. I do not think anything that Wal Mart sells is good shoes, they are all terrible. 3rds is rough on the feet for sure it's an adjustment.
[pdsqqfs] (score 7, diepte 2) HOKA is the brand you want. I love my Bondi SRs. They are not cute, but they make me feel like I’m walking on clouds. I was literally limping from foot pain the day I ordered them, and it’s now gone.
[pds10pz] (score 5, diepte 2) If it doesnt help after awhile maybe trying also getting sketchers wide shoes.
[pdskgdv] (score 5, diepte 2) I'm kind of a shill for the Superfeet brand but seriously really they're the only brand of OTC insoles that actually helped with the daily pain. Basically cured my plantar fasciitis and fixed my issue of my feet rolling outward (I have really high arches).

10/10 would recommend.
[pdsb77t] (score 4, diepte 0) Good shoes, my favorite so far are the Whites Perry Select boots they are expensive, but mine are going on 3 years now and all I change are the insoles every year and oil every 6 months. I also wear 2 pairs of Darn Tough socks one boot pair and one regular pair. Also maybe start working out after work a few times a week. Swimming, running, weight lifting. And eat better to reduce your weight. This is coming from someone who had to get cortisone injections in their foot every 6 months to stop the pain. I haven’t had a shot in 3 years now and feel no pain.
[pdsr01x] (score 4, diepte 0) Lots of people have recommended a single pair of GOOD insoles, I agree. I prefer Dr Scholl's custom orthotics or any custom orthotic insert from a podiatrist. Shoes, you're not going to want to go cheap on. Brooks are my favorite, but Hokas are good too. It's not uncommon for me to walk 5-20 miles depending on the day.
What I haven't seen yet, is for you to soak your feet. Ice water helps with inflammation. Also, having your feet get so sweaty and nasty at work, I'd highly recommend a hot water and peroxide soak at least once a week. Get you one of those dish tubs over in housewares that's big enough for your feet.

Keeping your feet clean and supported is best in a work environment like this. Just remember, your feet support your whole body. If they go bad, everything else does too, and it can throw you all out of alignment.
[pdskr7s] (score 3, diepte 1 OP) I’m going to try to go to a local runner’s shoes (??? Athletic footwear??) store and try to get measurements taken. I wanted to get some boots but I’ll see what I can find
[pdt9z2h] (score 3, diepte 3) Brooks are what I have found to keep my feet from hurting.  I’m 65 and been wearing nothing but for 3 years now and my feet don’t hurt anymore.
[pduncte] (score 3, diepte 0) In my experience, it takes about two weeks for your feet to get used to it. I still have plantar fasciitis that hurts, but it's never as bad as the first two weeks. Good luck!
[pdsrm15] (score 2, diepte 3) 110 percent disagreement here. Buy bigger hi top shoes. Stuff the extra insole in there. Whatever it takes to not be in pain, that's what I say
[pdrxown] (score 2, diepte 0) Could try applying for accommodations, they're not always guaranteed but could give you an option to move somewhere else or use a stool or something every so often while healing. Call Sedgwick and ask for Accommodations.

Tell them the issue, they may or may not open a case. They'll put up paperwork on the website and fax it to your doctor to fill out. You'll get it too, just make sure your doctor gets it and fills it out, and sends it back. Preferably to both you and walmart so you have a backup copy.

Walmart doesn't take doctor's notes, everything has to be fed through Sedgwick. Not sure if tendinitis or plantar fasciitis would qualify, but it doesn't hurt to try.
[pds9pvj] (score 2, diepte 0) Good shoes are key. Be willing to spend serious money for a good pair. Insoles with deep heel cups and strong arch support. Make sure they are wide enough to allow for your feet to swell and your toes to wiggle, maybe larger than what you would normally wear, I like to use elastic laces because they are so flexible and move with changes in foot positions. Support socks,knee length can be helpful, too. Knee braces and ankle braces as needed. Treat your job like an athletic event and,if possible, go horizontal and elevate your legs as soon as you get home for a while.
[pdskgu2] (score 2, diepte 1 OP) Trust me I’ve gone up to a size 7.5 (usually wear \~size 6/6.5) trying to fix them 😭😭😭 I’m going to try finding some places that will do my measurements bc I did them myself
[pdsq82f] (score 2, diepte 0) It sounds a lot like plantar fasciitis. I’ve had that for years in both my feet and one of the only things that really helped was getting prescribed hard plastic support insoles from a podiatrist. I still get pain because I’m on my feet on hard concrete the majority of the day, but I’m not totally crippled by the end of the day now. It used to be so bad by the time I got home from work that I would go around my apartment on hands and knees because my feet hurt so bad. 

I also found this shoe company called Fitville and most of their shoes are made for plantar fasciitis. They are a little expensive, but often have sales. Their shoes already come with extra support to put under the insole already in the shoe, but I just use the prescribed one from my doctor.
[pe4jvhk] (score 2, diepte 0) Measure your feet and find a good pair of shoes. Skechers, New Balance, and Brooks are frequent recommendations. I love Skechers. Very comfortable and reasonably priced. But make sure you get the correct size for your feet, no matter the brand. You will also just have to accept that working at a job is not comfortable. Your body will adjust over time, but hard work is hard work. There will always be a level of discomfort.
[pdw2wvq] (score 1, diepte 3) I have a bad arch too and have been struggling to find a good insole. Gonna check them out
[pdx5knk] (score 1, diepte 4) Heck yeah, just be warned there is a brief break in period (I think it was like 3-4 days for me) because a lot of them aren't your typical cushioned insoles. After that it's smooth sailing.
[pduolcs] (score 1, diepte 2) Like the other person said, Hoka is amazing. I bought some for Black Friday and they're so good. They're popular with nurses who stand ALL day on tile and concrete. The thick soles are almost bouncy. They've helped me a ton. There are shoes made for different purposes and you definitely want one for standing and walking.
[pdsn3y4] (score 1, diepte 0) I use gel inserts for my shoes. Used to be dying by the end of the week before switching, and that extra cushion helps a ton. I just grabbed cheap ones from apparel one day to start, but there's always the pricier "go big or go home" options.
[pdso07n] (score 1, diepte 0) I've sworn by Red Wing shoes for more than twenty years. They're more expensive but I get at least two years out of my safety toe boots.  Periodically changing insoles helps.
[pecbmbz] (score 1, diepte 1 OP) I have a podiatry referral, just waiting to be scheduled. My mother had foot surgery when I was young, but she was military. Hopefully I don’t have to have something like that 😭
[pdsr24d] (score 1, diepte 0) Everyone talking about good shoes are correct.  Fleet feet, good feet store, road runner sports, all have machines that you stand on, measure out your feet and give shoe recs based on that info.  You don’t have to buy there.  You can take the information they give you and look for those same shoes elsewhere on sale.

Adding insoles to properly fitting shoes will go a long way, too.

But in the meantime you also need to help your feet recover.  Get a wash basin, dishpan, five gallon bucket, or foot soak.  Basically any sort of container that can hold water.  You’re also going to need to grab a bag of Epsom salt from the pharmacy.  Don’t get any of the fancy shit with smells and additives.  You want the good old fashioned plain equate brand Epsom salt. Every night you’re gonna wanna fill your container with water just about as hot as you can stand it and add a full cup of the Epsom salt. Then you’re gonna put your feet in that water and sit there until the water is tepid.  A minimum of 20 minutes a day, do it twice a day if you can.

After you’ve done this head over YouTube and search up some foot stretches.  Do them while your feet are pliable after the soak.  For additional self care there are also loads of self foot massage videos you can follow.  Freezing a bottle of water (remove a little water so it doesn’t explode or deform in the freezing process) and rolling it under your feet can also help reduce inflammation.

Seems like a lot, sure.  But I’ve yet to have anyone complaining of foot pain tell me that it didn’t work after a couple weeks, and I’ve been giving this advice for twenty years to coworkers across two concrete floor industries, even people who needed surgery for plantar fasciitis have found some relief with these very simple activities. 

Hope you feel better soon!
[pdssh3o] (score 1, diepte 0) 15 years on 3rd shift.   definitely need good shoes   skechers usally what I go with and u can buy them the walmart website now too and get ya discount
[pdt2o4x] (score 1, diepte 0) Get your feet checked out by a by a foot doctor instead of your PCP just to bake sure it isn't some other issue. My foot problems turned out to be due to neuropathy.
[pdt34fw] (score 1, diepte 0) Starting at Walmart I usually would take Tylenol or Advil about 30 minutes before my shift started .
[pdtaaus] (score 1, diepte 0) A few things that have helped with pain and plantar fasciitis. 2 1/2 years ago I was limping through my workday. Now I have very little discomfort.  
1. KT tape. Find a YouTube tutorial to learn to use it  
2. lidocaine patches on the bottom of my feet  
3. ice packs that are made with Velcro to be attached to my feet from Amazon  
4. Hoka shoes with a plantar fasciitis insole purchased from Amazon.
[pdtdu5g] (score 1, diepte 0) Its gonna suck, but by 2 pair of expensive, good shoes (not running shoes, the round bottoms are bad for standard walking/standing) and alternative between the two. Also, compression socks help a lot, no you dont have to be old to wear them, I'm 25
[pdtfgt6] (score 1, diepte 0) Walmart will RUIN your feet,legs and back. The company and pay is not worth it in the slightest,I'm so glad I left there after almost a decade and never looked back.
[pdtt0mc] (score 1, diepte 0) get the kind of insoles that cradle your feet, with the gel on the heel and ball. 

you want them to be harder on the sides so they truly cradle and support. if you have something similar to “the good feet store” on your area, go there. your feet will thank you.
[pdu0tcf] (score 1, diepte 0) Arch support work shoes! 

I got mine at Skechers for a discount. They've saved me so much worse pain.

Do you slouch? Posture can, also, make things harder on your feet. 

Warm soaks, compression socks, raising your legs when you sleep. Don't be afraid to massage your arches when you're at home.
[pdu2fkr] (score 1, diepte 0) Your walking on cement floors, every step is a hard impact, it goes threw your feet and up your back, u need insoles to help.
[pdub16i] (score 1, diepte 0) Better shoes for sure, but also compression socks!  They're a pain in the butt to get on, of course, but they'll reduce the swelling and pain a bit.  If you can put them up on your breaks, that'll help a bit too.  Eventually, if you can afford it, get two pairs of good shoes and alternate days.  This allows the shoes to decompress a bit and so they'll retain support longer instead of getting permanently smooshed down.  And also dry out all the way if they get wet or your feet sweat a lot.
[pdvket1] (score 1, diepte 0) I don’t really have much advice, well healthy anyway. It does take a while, Walmart built me to be a working machine. Those first few months I’d literally stand for a minute and cry at the end of the day while zoning because my feet hurt so bad. You just have to decide if you’ll take the mental and physical toll until your body catches up.
[pdrvk0j] (score 0, diepte 1 OP) I got two pairs of insoles already but I’ll try a new pair of shoes, too. Thanks!

=== THREAD 1d8w16r ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-06-05  SCORE: 13  REACTIES: 36
TITEL: If you already have shoes can you use your Zappos credit for other stuff?
POST (source_id=post):
I already have shoes from working here before. Just wondering if it's fine to use the credit for like insoles or something? I just don't want them accusing me of fraud or something since it's meant for shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l792c24] (score 29, diepte 0) Last year since I was happy with the shoes I already had, I got 110$ worth of Adidas socks. As long as it's on the section that sells Amazon approved safety gear, you're fine. You'll know it's not approved for your credit when at the bottom where it tells you the total, it charges you the full amount and doesn't take away from the Amazon credit.
[l798l3y] (score 21, diepte 0) As the others say, socks and insoles - but consider getting yourself another pair of shoes anyway. Always good to have a backup or make your shoes last longer by rotating them.
[l7907xy] (score 7, diepte 0) Socks and insoles- whatever is on the approved list.
[l798gkq] (score 7, diepte 0) I have like 6 pairs of salary safety shoes and I still ordered them. If it's free, it's for me! Also, don't forget about the free Insole credit that you have.
[l798peo] (score 4, diepte 1) How many pairs do you get? Are they actually better than just normal Hanes?
[l7a2p91] (score 3, diepte 1) I tried getting a set of insoles just a few days ago and my zappos credit no longer applies to them. It only works on the shoes now.
[l7aa90w] (score 3, diepte 2) There should be a separate credit for one style only if insoles this year Protalus T100. I've heard mixed reviews of them bug they're worth z try iv you don't have to pay for them. 

The last insole credit we got we were able to pick from several styles. That's changed this year.
[l79s1bb] (score 3, diepte 0) You can use your credit on whatever you want on the safety credit Zappos page. I buy insoles and socks every single time because I wear my own safety shoes
[l7c846e] (score 2, diepte 3) Darn Tough for me, i can't wear anything else anymore.
[l7ei7g8] (score 2, diepte 6) The crew aren’t all that long. That’s what I get and they barely go over my shins. I have really small legs too.
They do have quarter and hiking crew, which are shorter. They don’t seem to be in stock though.
Either way you’ll love them. They’re resistant to stink too. 
My husband works in a steel mill. He’s a hefty guy who sweats a ton and his work boots get rank.
The pacas socks have made a world of difference since the material doesn’t trap biofilms.
[l7as53k] (score 2, diepte 4) The credit won't show up until the checkout page, not in the cart. If you don;t gave the credit talk to Safety, HR or call Zappo's. The Zappos@Work page even shows the insoles in the page banner, and I think AtoZ had a feature about tge credit a few weeks ago.
[l79k5ej] (score 2, diepte 0) Yes! Insoles, and other shoe-related stuff on the page will be covered.
[l7awpq0] (score 2, diepte 0) 2 years ago you were able to use that code on any shoe, I remember getting retting vans lol

But not any more just workshops, socks or insoles
[l7901uo] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l7b48nj] (score 1, diepte 2) Adidas socks are good. Timberland are even better.
Pacas socks are the best.
[l7dghk5] (score 1, diepte 4) Splurge and go order a 3 pack of pacas (google pacas socks)
They’re made with alpaca wool. Your feet will love you forever. 
I’ve had mine for 2 years and they’re still in perfect shape.
[l7dtbkj] (score 1, diepte 5) Those look dope. Crew and ankle cut are my least favorite style of socks, though. I'll keep an eye on them, might order a pair of crew cut. Would buy a 4-pack in a heart beat if they had 1/4 Crew.
[l7b2zcw] (score 1, diepte 1) Yo I'm also curious to the other persons question, are they better than hanes?
[l79j5qd] (score 1, diepte 1) Don’t be ridiculous. You can get anything on the list. If you already have shoes, you can spend your credit on the approved insoles and socks. They are also very intentional about promoting socks and insoles in the case that you are covered on shoes. They wouldn’t be on the list if they didn’t intend for you to use them. 🤦‍♀️
[l79mka7] (score 1, diepte 3) Are you dense? Here’s an example. My husband’s feet are too big and a lot of the shoes/boots on the list either don’t come in his size or they sell out fast and don’t come back into inventory for a long time. He has several pairs of shoes/boots to choose from already, including a few pair that he bought outside of the ones that are on Zappos (but which are still allowed because they meet the required safety rating). Sometimes he needs socks or insoles and either he can’t get any shoes from the list because they don’t fit, or he decides he doesn’t need any more because he already has like 6 pairs. So he gets socks or insoles with his credit, rather than paying out of pocket for them (because he has already had to pay out of pocket in order to get shoes that fit his big feet). Bottom line, you are not the boss of other people and if they already have shoes and decide to use their credit for other *approved* items on the list, that is their choice. Worry about yourself.
[l79rmsv] (score 1, diepte 6) Who's deciding for them? Also you get free insoles every year too. And congratulations on your marriage. I am very happy for you.
[l79vfbk] (score 1, diepte 10) Proceeds to be childish and petty by also down voting
[l79wxbt] (score 1, diepte 11) u/badsquishii

Y'all really arguing about Zappos? Fucking Zappos of all the things you two could've argued about. Reddit is wild bro. 😂😂
[l7ebjof] (score 1, diepte 1) Same each time I order a new pair and add them to the rotation
[l7aazus] (score 1, diepte 3) Yeah I just checked. My zappos credit does not apply to those but it applies to everything else.
[l79uv7q] (score 1, diepte 0) They just gave out an extra credit for insoles at my building. I'm at an xl facility idk if that makes a difference or not but I figure everyone gets them. Try looking like a week back in a to z news
[l7a6m2c] (score 1, diepte 0) You can use credit to buy others.  They would be valid.
[l7a9sso] (score 1, diepte 0) Get another pair of shoes. It's better for your feet to switch out than to wear the same pair day after day.
[l7agl0i] (score 1, diepte 0) That’s what it is for. My site says if you have money left over in the account then use it for insoles.
[l7asxii] (score 1, diepte 0) I haven't had access to the credit in over a year. Who can I talk to about it? TIA !
[l7av1bo] (score 1, diepte 0) I have my shies from last year my site gave us free insoles through Zappos the new ones I ordered this year were awful and too big could return cause I wore them to work 🙃
[l7av3mg] (score 1, diepte 0) I have my shoes from last year my site gave us free insoles through Zappos the new ones I ordered this year were awful and too big I couldn’t return them cause I wore them to work
[l7b1c9d] (score 1, diepte 0) My leftover credit always goes towards a pair of insoles
[l7b9txd] (score 1, diepte 0) Yes
[l7em8xp] (score 1, diepte 0) Not sure if it’s the same for other FC’s, but at mine every year we have a separate credit for a pair of insoles in addition to the credit we get for the shoes
[l79sjba] (score 0, diepte 7) Dude…that is literally what your first comment stated. 😂 OP states they have the shoes already and asks if they can use their credit for insoles. YOU responded that they needed to use their credit for shoes. When I said that was ridiculous, they could use their credit for insoles if they want to, you reiterated that they should be getting shoes. You have indicated at least twice that you feel entitled to decide for them.
[l79t2cv] (score 0, diepte 8) They should get shoes.
[l79tj37] (score 0, diepte 9) 🙄🤦‍♀️
[l79jpfr] (score -1, diepte 2) Shoes once a year.  Get Shoes
[l79ow4x] (score -2, diepte 4) I do worry about myself, which is indicative by the health of my feet.  Not everybody has a husband with monster feet. (who also works at Amazon???)  And that is definitely not OPs circumstance. You have a really peculiar circumstance and that's a valid alternative. 

Let me reiterate my original statement for you:

You get credit once a year for safety shoes.  Walking is a major part of the job, meaning the safety and comfort of your feet should always be taken seriously.  Amazon offers safety shoes AND insoles at a loss for their associates every year. You should always take advantage of this program when possible.  The safety and comfort of your feet shouldn't come second to anything else unless you have a situation or circumstance that can't be helped. 


There we go.  For the special amazon workers.
[l79r8pf] (score -2, diepte 5) And the OP has indicated they already have shoes. So if they are best served by using their credit for insoles or socks, which are also for their safety and comfort, then that is their right, and their business. You can’t decide for them that they should get shoes instead, even though they’ve indicated they already have the safety shoe portion covered. 

And, yes, my husband also works at Amazon. We have been here for YEARS. It is not at all uncommon. We work alongside many other couples as well, many of whom are also married.
[l797w0d] (score -4, diepte 0) You get your code once a year.  You need to use your code on new shoes my boy like it's intended.

