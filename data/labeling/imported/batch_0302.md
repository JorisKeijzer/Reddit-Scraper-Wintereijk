# Label-batch batch_0302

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
Schrijf het resultaat naar `batch_0302.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 3lku3u, o9vp0p, 184nc4y, 87ps6e).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3lku3u ===
SUBREDDIT: r/Teachers
DATUM: 2015-09-19  SCORE: 17  REACTIES: 40
TITEL: Most comfortable shoes for standing all day?
POST (source_id=post):
Obviously as teachers, standing for hours at a time is normal. This is my fourth year and I've never had a problem before, but for some reason this year my feet/legs are absolutely killing me. The only thing against our dress code is flip flops. I normally wear long skirts that cover my feet or dress pants. 

Any suggestions for comfortable shoes?

Edit - Bought Danskos one week ago. My life will never be the same. No more foot/leg pain and SO comfortable!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cv79i3p] (score 7, diepte 0) Look for a Clarks shoe store.. In particular, they sell this shoe with an "unstructured sole." I was directed to this store because I was having similar problems with my feet... The moment I tried the shoe on, it was like a dramatic scene out of a movie when a hero finds the weapon he needs to slay a villain..

IMO, Clarks are the Bentley of shoes.. they have been around since the 1800s.. If you want the feeling of walking on clouds, check them out
[cv7bjlp] (score 5, diepte 0) Go to a hardware store. Find non-conductive shoes made for factory work. They're designed to have people standing on concrete for 12 hour shifts. They're not always pretty, but they do a great job. 

Right before I started teaching I was working 12 hour swing shifts in a factory... trust me here.
[cv7ah43] (score 3, diepte 0) Running
[cv7c0fr] (score 3, diepte 0) First year teacher here.

I had the same problem the first week or two, then I went out and got Clark desert boots.

BUT ALSO, got those really expensive insoles for like 35$ each.

It changed my life
[cv73hyb] (score 2, diepte 0) I wear keen's. I rarely sit at work and average around 8,000 steps per day in the classroom.
[cv73q39] (score 2, diepte 0) This is going to sound strange but on top of getting new shoes, check your posture. Are you slouching? Are you arching your pelvis too much? Are you standing still too much? Try to get some exercise and check your posture and you will find that your muscles will support you better and you will have less pain.
[cv7c1gz] (score 2, diepte 1 OP) I know I do have awful posture. I started exercising/weight training a couple of months ago and it helped.  I've been bad about keeping up with it since the new school year started though, maybe that has something to do with it.
[cv74beo] (score 2, diepte 0) I wear Tieks flats.  So comfy. I also really like Aerosols.
[cv74wco] (score 2, diepte 0) I suggest getting some inserts. They will make any pair of shoes fabulous.
[cv78wdf] (score 2, diepte 0) I swear by orthaheels, renamed recently to vionic or something. I still Google orthaheels.
[cv790n6] (score 2, diepte 0) The most comfortable shoes I've found are TUK creepers. I know this is unorthodox, but no one has said they're unprofessional. The ones I have are black with a blue sole. I think they're comfortable because I got tall 1.75-inch ones that are wide. They allow me to wear real socks, the toe box is perfect, and the height really adds support. I find Danskos uncomfortable even in a wide because my feet slide around inside and the shoes rub on my ankles. They're also pretty ugly and as a 23 year old, make me feel matronly. I wore flats a lot last year and they'd always start to stink even if I wore footies since my feet sweat from running around all day. They also didn't provide a lot of support.
[cv7d2it] (score 2, diepte 0) I love Skechers. I walk between 7000 and 8000 steps at school every day, and my feet are fine in them. They have a wide variety of styles, including some lace ones that look nice with skirts.
[cv7fmv4] (score 2, diepte 0) Cole Haan's with Nike Air soles
[cv7gdrn] (score 2, diepte 0) I'm an elementary teacher and I am moving all day. When I first started, my feet would be aching at the end of the day no matter what shoes I wore. I started working out and running in New Balance Minimus shoes and after about 8 or 9 weeks, my feet no longer got sore. I don't really know why but I feel like the muscles in my feet became more developed and now I can wear anything from cowboy boots to dress shoes all day without pain or soreness.
[cv8bcqw] (score 2, diepte 1) Looking at the pictures, the back of the shoe looks high - have you ever had issues with them rubbing/cutting into the back of your ankle?
[cv8fw7f] (score 2, diepte 2) Nope. It's really soft and kooshy, with no cutting. 

Also, they don't get sweaty, but they do get a little smelly when you wear them all day. Then again, what shoes don't?
[cv7314e] (score 1, diepte 0) For some reason this has never been a problem for me while teaching, but twenty years ago, my feet killed me when I worked full time as a cook. The solution was to get a really nice pair of clogs. They are comfortable and supportive while you are wearing them, and if you have just two minutes, you can slip them off, stretch your feet and side them back on. I imagine that you could even slide them off if you were behind the document camera for a moment during class. 

It doesn't seem like much, but it really helps.
[cv738p3] (score 1, diepte 0) For sandals: Sanuks

For closed shoes: Danskos
[cv7c2ex] (score 1, diepte 1 OP) Do Sanuks last? They seem like a shoe that would wear out quickly.
[cv7cc81] (score 1, diepte 2) They have so far lasted me 4 months and show no signs of being close to worn out! I wear them almost every day for 6-10 hours on weekdays
[cv7cgz4] (score 1, diepte 3 OP) Awesome! I think I'll have to invest in a pair. Thanks.
[cv747f9] (score 1, diepte 0) I wear something close to this: 
http://m.younkers.com/sc1/shoes/women-s-comfort/klogs-usa-lite-sedalia-casual-clogs-547696.html

They're like tennis shoes on the inside, but with longer pants you can't really tell that they're not dress shoes since they're just plain black.
[cv7bl5v] (score 1, diepte 0) I get shoes from New Balance in their Cobb Hill line, it's mainly flats and boots but they feel like sneakers.
[cv7bzhi] (score 1, diepte 0) Asics Gel Nimbus 17. I just got a pair a few days ago and they are the softest running shoes I have ever used. It won editor's choice award at [Runner's World](http://www.runnersworld.com/running-shoes/2015-summer-shoe-guide/asics-gel-nimbus-17). Here's [another review](http://www.solereview.com/asics-gel-nimbus-17-review/). They are expensive because it's Asics' premium shoe, but don't skimp on something for your health. It does come in black, which is best for work.
[cxy30zo] (score 1, diepte 1) What insoles?
[cxy4w6p] (score 1, diepte 2) The Walking Company
[cv7c642] (score 1, diepte 0) I always answer Dansko or Sanita to this question. That's a $120-ish investment (full price) or check 6pm.com for good prices IF you know your size. However, I recently bought these shoes for $30 on Amazon - I always liked the look of cute canvas shoes like Toms but the creases of my toes were always visible and I HATE that. These shoes cover up those creases, are super cute, versatile with the dresses or skirts I wear most days and were $30 freaking dollars. I have worn them every single day for the past two weeks for my 6am to 4pm working hours and am 100000% happy - equal to my Danskos/sanitas (thought I have had some of my Danskos for 6 years, we'll see how long the crocs work. 

http://www.amazon.com/gp/product/B00DV66Q8U?psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00
[cv7ctoh] (score 1, diepte 0) Spenco orthotic total support insoles.  Recommended by my podiatrist.  Best part is you can use them in any shoes.  I wear Columbia Hiking Sneakers.  I have arthritis in my feet and ankles, and these have given me the best relief from pain.  I have taught over 18 years, all on concrete floors, best advice I can give is take extra good care of your feet.  You will pay the price for cheap shoes/flip-flops later in life.  Invest in good shoes/intersoles now.
[cv7ew3z] (score 1, diepte 0) I have started wearing my Nike Free runners. It makes my day much better
[cv7kfu8] (score 1, diepte 0) Dansko is a great shoe to invest in. I bought the black paten leather (sp?) ones and two years later they're still super shiny!
[cv7pt8e] (score 1, diepte 0) I got a pair of flats called [Bare Traps](http://www.amazon.com/BareTraps-Womens-Mitsy-Flat-Black/dp/B00UBFRUPM/ref=sr_1_50?s=shoes&ie=UTF8&qid=1442733596&sr=1-50&keywords=bare+traps+shoes+women). They're SO comfy, they keep me happy all day. It helps that they also look nice and go with everything.
[cv8gsne] (score 1, diepte 3) Awesome! Some of the shoes I wear now definitely get sweaty D: (AND smelly, of course)
[cv7swch] (score 1, diepte 0) I can hardly believe no has mentioned Merrells. They have professional shoes in addition to their line of hiking boots. They are phenomenal... Slightly expensive, usually $120... But extremely comfy. I have custom made orthotics which fit into them quite nicely. They are great without the orthotics too.
I find that some clarks are comfy but others or not. Merrells are always comfy.
[cv7t66x] (score 1, diepte 0) Algeria! www.alegriashoeshop.com 

They're European-clunky, but my feet NEVER hurt after a day on concrete/tiled floors. Nurses swear by them (and theres a lot of funky designs!). Get the Mary Jane style, as the strap keeps your heel down to walk correctly and not put pressure on the top of your foot like a clog (the saleslady said something like that). I went back and bought a second pair!
[cv7tpwo] (score 1, diepte 1 OP) Are the sandals as comfortable as the close toed shoes?
[cv7vmwu] (score 1, diepte 2) I never tried the sandals but I'm going to guess they would be. These shoes are actually designed to fit our walking feet.
[cv7xi2u] (score 1, diepte 0) Are your feet or ankles swollen at the end if the day? 

Look into supportive socks.   The best ones are at specialty stores for orthotics.
[cv7y6m7] (score 1, diepte 0) Crocs. They're as soft as baby bottoms.

=== THREAD o9vp0p ===
SUBREDDIT: r/USPS
DATUM: 2021-06-28  SCORE: 6  REACTIES: 40
TITEL: My feet hurt so bad
POST (source_id=post):
I’m about 75 days in to working as a cca. I’m not a bitch. Trust me. But my feet hurt so bad every day after work walking 15-20 miles. I wear rocky tmc boots. They’re comfy for the most part. Any suggestions? Should I just cut my feet off?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h3dmc86] (score 11, diepte 0) I can't imagine delivering mail on bloody stumps. You'll still be back in 8, right?
[h3dmfs7] (score 10, diepte 1 OP) Can you crawl? We need you to finish
[h3do7g9] (score 6, diepte 0) I paired my Rocky's with Carharrt All Terrain Boot Socks, and I use a Dr. Scholl's insert which I replace every 6 weeks. Might be worth while to meet with a podiatrist as you need to take care of your feet, they'll be making your money for the next 20 odd years.
[h3e3hpy] (score 5, diepte 2) Get yourself some Dr. Teals lavender bath salt and soak em for 20min every night.  Also take chelated magnesium 400mg with your dinner. Thank me later.
[h3dqwgw] (score 4, diepte 1) The Scholls are my secret weapon as well, I search out the active ones, by far felt most comfort and support with them
[h3dz2i0] (score 4, diepte 0) You deliver mail in a swamp or something? Ditch the boots and get some lighter shoes
[h3e2dcv] (score 4, diepte 0) Darn Tough cushioned socks and research what kind of insoles would be good for your feet. Avoid Dr. Scholl's. I recently started using SuperFeet and like them a lot. 

Socks and insoles mostly solved my foot pain problem.
[h3dr7va] (score 3, diepte 2) Oh man, I swear by those Carharrts though. I'll order 6 pairs every 6 months and cringe every time at that $45+ price tag, but they've defended my legs from a lot of scratches and bites from critters and plants big and small.
[h3doj31] (score 3, diepte 0) I wear Rocky TMC Chukkas, and I love them. But everyone is different. Your shoes can affect your feet, knees, hips, etc. Consider experimenting with different insoles, shoes, etc. I know it's expensive. Honestly one of the worst parts of the job is finding the right shoes.
[h3dq2d2] (score 3, diepte 0) Get some nike trails shoes. They are outlawed shoes so you have to swap them out in the route.
[h3dq5rc] (score 3, diepte 0) Chop off your feet and get new robotic feet.
[h3dw2ea] (score 3, diepte 0) Try walking shoes I can’t imagine delivering in boots that’s gotta be so hot I never wear boots even if it’s snowing I only wear shoe covers
[h3e1h3o] (score 3, diepte 2) This sub recommended Nike Air Monarch IV and they work great for me.
[h3dz8z8] (score 3, diepte 0) Darn tough tactical-socks with cushion.
[h3e0rd3] (score 3, diepte 0) Three words: Nike Air Monarchs. They are a very comfortable and durable shoe used by many mail carriers
[h3e1xgx] (score 3, diepte 0) try nike air monarch.  I was super fat when I started working physical job and I couldn't stand for very long without my foot hurting, but after using the air monarch for awhile I got used to it.  Whatever cushion they use on the air monarch is pretty amazing for walking long term.  Now when my air monarch crap out and I had to use one of the postal shoes I bought with my allowance, my foot feel like shit afterward.
[h3dsit3] (score 2, diepte 4) They're thick. I still wear them in 110 degree weather. I always have an extra pair in my backpack, and will swap them while eating lunch if I need to.
[h3dw06a] (score 2, diepte 6) Wool blend... https://smile.amazon.com/Carhartt-Mens-Pack-All-Terrain-Socks/dp/B01AHVZZFG/
[h3dobig] (score 2, diepte 0) Have you tried using tennis balls to massage the soles of your feet after work?
[h3dq7vq] (score 2, diepte 0) I wore these ankle braces that also wrapped around under the balls of my feet.
[h3e0z0y] (score 2, diepte 1) Do those help reduce the amount of pain you feel in the arch of your foot?
[h3dsfpm] (score 2, diepte 0) Get some insoles
[h3e2u2m] (score 2, diepte 0) Also do a lot of calf stretches! If your muscles get tight they’ll mess up your feet!
[h3g5758] (score 1, diepte 3) I'm not a carrier but been getting more and more sore.  

What's the magnesium do for you?
[h3g5zmx] (score 1, diepte 4) Magnesium Glycinate 400-500mg.  It helps you sleep better also, so don't take it in the morning as it could make your muscles too relaxed
[h3g7lqb] (score 1, diepte 5) Sweet, I'll grab some
[h3ds14z] (score 1, diepte 3) How's the thickness? I might hunt some down,  just wondering if cool enough to not have the dogs panting end of day...5.11 had some good socks too
[h3dtgdf] (score 1, diepte 5) Wool?
[h3dp24v] (score 1, diepte 0) I have a foot massager that I use every day and refuse to wear boots until I have to in the winter. I just don’t get the same support I do from tennis shoes. My station is lenient on shoes though, and I’m glad.
[h3e8izy] (score 1, diepte 2) I have cloud tech shoes. They rock. Though the bottoms of them do wear out relatively quickly. I have had them for about two months now. Expecting to get another 4 to 6 out of them
[h3e4axf] (score 1, diepte 0) My first few months when I got home I put my legs up against the wall (lying on my back, butt as close to the wall as I could get, legs up towards the ceiling)and sat there for about twenty minutes. Helped with the swelling. The next best suggestion is compression socks. They are ugly and kinda expensive but nothing helps swollen/hurting feet more. Good luck, it will get better.
[h3e4brv] (score 1, diepte 0) Superfeet insoles.  About $50. Go to the website and pick an insole for your needs.  They last a long time too.
[h3e4g75] (score 1, diepte 0 OP) It’s official. I took your guys advice. Just bought some air monarchs. Catch me looking fresh at the office, and also making a mean bbq on sundays (while cracking dad jokes)
[h3e5rr1] (score 1, diepte 0) I recently found out that I have been wearing the wrong size shoe. My Dad and Brothers are 11.5 or 12. I have been wearing size 13s... Turns out I need to wear size 14 or 15. New shoes will arrive on Wednesday and I hope this really helps me. Might help you too to get checked for the correct shoe size
[h3fs0ww] (score 1, diepte 0) Sol insoles are the best I’ve found.  And any decent boot or new balance or brooks walking shoes.  Also soak your feet in ice after work if you can
[h3fzwrp] (score 1, diepte 0) give it 2-3 months you will get used to it, buy a foot spa at walmart $40 lol
[h3g9cji] (score 1, diepte 0) I’ve tried many shoes and the ones that ended up working for me were Dr.martens maybe give them a look at
[h3gpyxq] (score 1, diepte 0) I bought a foot massager off amazon . That’s helped my feet as a MHA but good shoes are also the solution too .
[h3h7han] (score 1, diepte 0) I use to wear heels a lot and a toe stretcher can help foot pain. You jam them between your toes and just relax
[h3e0tto] (score 0, diepte 1 OP) What kind of shoes should I get? I just need them to be black. I could care less if they’re postal approved

=== THREAD 184nc4y ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2023-11-26  SCORE: 22  REACTIES: 40
TITEL: Running store told me to not wear insoles in my stability shoes. Is there a reason not to?
POST (source_id=post):
About 6 years ago I had shin splints, so I decided to swap the insoles of my Asics GT 2000s for [basic Dr Scholls running insoles](https://www.drscholls.com/p/athletic-series/running-insoles/). I'll never know if I was on the mend anyway, but my shin splints disappeared and in all these years since I've had no serious injuries running consistently 35-45 mpw. I religiously buy a new pair of the Dr Scholls running insoles for every pair of running shoes I buy, and at any given time I have a pair of each of the Asics GT 2000 and Brooks Adrenaline (...I like these each for different reasons, rotate throughout the week, but not the point of my post). 

I'm concerned because I've been in a few running stores where I've been told I shouldn't be wearing insoles in my stability shoes, but I haven't been given any reasons why not. Needless expense is one, but the insoles are like $13. I can't find information about whether the insoles change the heel-toe drop of the shoes they are placed in (Asics are already 8mm, Brooks 12mm and I wouldn't want those numbers any higher). Is there a reason to give up the insoles? Are they making my ankles weak?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kawg5ac] (score 167, diepte 0) Maybe it's just me, but I wouldn't do anything a random salesperson in a running store told me to do.
[kawcqmx] (score 70, diepte 0) Insoles are meant to add stability to a neutral platform. They provide stability where the show does not. By putting them in a stability shoe, you over cushion or over post an area of the foot.
[kawd6ou] (score 34, diepte 0) There probably is a technical reason why you shouldn’t do this….because the 2.8 ghz flux capacitor will overload or some such….

But I’d you’ve been doing this with no ill effects - to the contrary, it seems to work - why would you stop?
[kawflc9] (score 30, diepte 0) Stability shoes are so twenty years ago.
[kawwqnm] (score 21, diepte 1) Don’t downvote this man. He is right. There’s quite a bit of research disproving any benefits of stability shoes, in fact, they’re harmful! https://www.tandfonline.com/doi/abs/10.1080/19424280.2020.1734869
[kax9bnu] (score 17, diepte 1) Yea and frankly this matters far less than most people think.

Insoles would add a hint more stability. All that does is put a minute amount more force up to knees/hips off of feet/ankles. Probably negligible.

Wear them if they're comfortable and don't if they're not.

I'll never understand why people take certain advice so seriously.
[kawt90z] (score 14, diepte 1) You mean the running store selling inserts suggests you buy them? Fascinating!
[kaxmyd8] (score 14, diepte 1) I dunno. In my experience they usually try to sell you stuff. So if they're saying there's something you don't need, I might take them more seriously.
[kawlmw3] (score 11, diepte 1) Because you can potentially reduce the strength of your plantar and the tissue might break down over time. If OP is doing plantar exercises they might be safe but otherwise they risk developing plantar fasciitis due to deteriorating foot strength.
[kawedaq] (score 9, diepte 0) The folks at my running shoe store recommend inserts after watching me run, and I wear the exact same shoes as you. I have a pair of superfeet and power steps. They're not custom but they do offer at lot of arch support.
[kawqams] (score 9, diepte 0) From my time working footwear in an outdoor store, we were trained to not recommend insoles and stability shoes together.  Both will support your foot but if you put the two of them together you run the risk of canceling out the benefit each might provide.

Looking at the insoles you linked, it appears there is a supportive section under the arch (usually done to help pronation).  The Brooks Adrenaline addresses pronation with bumper rails.  (Apologies the exact term is escaping me - but it’s the same concept as the bumpers they’ll put in the gutters at the bowling alley to keep the ball going straight.). So when you land in the Adrenaline your foot hits as it will and as you compress the cushion it compresses more in the center than it does on the edges thus keeping your heel, and by extension, your ankle straighter.  I honestly have no idea how well those two play together.
[kayqg21] (score 8, diepte 1) This kinda hints at the problem. The term "insoles" gets assumed to mean something that adds support. The running store employees are probably referring to that, and not realizing that OP means just simple cushioned insoles.
[kayulu8] (score 5, diepte 1) That's unfair. Sure there are a lot of crappy shops out there, but there are a lot of good ones too. At my local running store, the owner is incredibly detail-oriented, and has been in every aspect of the industry. His employees are super highly trained, and I know that if they're working the floor, they know very well what they're talking about.
[kawj9sa] (score 5, diepte 0) I mean shin splints shouldn't last forever. They usually occur when you significantly increase your mileage and/or intensity, but with rest or a more gradual build up, they should go away. I think it's likely your body simply recovered and your running has been more steady since then, so the shin splints haven't come back. If things are going well with the insoles, you might as well keep using them, but I also wouldn't be surprised if you gradually ease out of them (without changing anything else) and you don't have any issues.
[kayet88] (score 4, diepte 2) I ran in stability shoes for years, and turns out all I needed to do was strengthen my feet and fix an asymmetry in knee + hip flexibility (my right side was less flexible). Highly recommend anyone classified as an “overpronator” seek a few visits with a sports physiotherapist.
[kaz7p6e] (score 3, diepte 2) For anyone without access, here's a key paragraph:

>Despite widespread belief that improper running shoe prescription is a major causative factor for RRI, prospective studies fail to provide clear evidence on the association of foot pronation and RRI (Dudley, Pamukoff, Lynn, Kersey, & Noffal, 2017; Kuhman, Paquette, Peel, & Melcher, 2016; Messier et al., 2018). Furthermore, according to the latest framework on the aetiology of RRI, ***foot pronation or running shoes themselves cannot be a cause of RRI*** (Bertelsen et al., 2017) and ***there is no evidence supporting the use of running shoes for the prevention of RRI*** (Napier & Willy, 2018). Therefore, the use of the terms “wrong shoes” or “adequate shoes” is likely inaccurate terminology. Viewed from a causal perspective, ***“wrong shoes” effectively do not exist as you are able to run a shorter or greater distance depending on the choice of running shoe***. Thought-provokingly, Hreljac (2004) stated that ***the causes of all overuse RRI could be classified as training errors, and thus, all overuse running injuries should be preventable*** (Hreljac, 2004). Despite this evidence, it remains common practice to recommend running shoes based on foot morphology and foot pronation (Asplund & Brown, 2005; Yamashita, 2005), and with the objective to treat RRI as was identified in our survey, and others (Fokkema et al., 2019; Ramsey, Lamb, & Ribeiro, 2019).
[kaxg734] (score 3, diepte 0) I see that you edited and you’re talking thin, flat insoles, so the double dip on the support (or possible differently placed/incorrectly placed support) is probably not the issue. 

But, if you did go get fitted, and then put insoles in when you got home… then the shoes weren’t fitted anymore. So that’s kinda pointless. You probably at least need a different size with the insoles in vs out.
[kaxjoyv] (score 3, diepte 0) This kind of insoles are basically like a bandaid when your feet are weak. If you feel like you need insoles, you should work on your foot strength, these will just make your feet weaker overtime.
[kayqyup] (score 3, diepte 0) Not an expert, but I run in Adrenalines and GT-1000, about 25-30 mpw.  I'm a senior runner and about 25-30lb overweight.  Never had ankle problems, but my plantar gets a bit sore and I have plantar fibromas on one foot.  I put the Dr. Scholls in my shoes starting about eight years ago, and all of my foot pain disappeared in a few days.  I like the extra cushion, and the stability has not changed much.  I'm not a competitive runner - I will never win a race and never will try to do so.  I race to have goals to keep me training, so if you're running competitively, there may be a difference in how the insoles affect your running.
[kayun5o] (score 2, diepte 2) There have been several studies showing that stability shoes don't do anything to reduce injury. They're just a way for brands to sell more shit.
[kawzie2] (score 2, diepte 0) Yeah that’s about right. It doesn’t fix any problem. Temporary solution/non-aolution
[kazzsfm] (score 2, diepte 1 OP) Nice to meet another runner who uses these shoes + Dr Scholls! I race in mine - I don't have race shoes and haven't quite worked through how I feel about race shoes. If anything I like PRing knowing I held the shoes constant.
[kayres8] (score 2, diepte 0) This is all about semantics. When a running store employee hears the term "insoles," their brain immediately goes to something that adds support (Currex, etc). They don't necessarily process the fact that you mean simple cushioned insoles. Their brain just goes stability shoe + insoles = bad.

It could be argued that a better route would be a max cushion stability shoe (Hoka Gaviota, etc) with its stock insert. But I know I've never found a like that that I liked. So if what you're doing seems to work for you, keep doing it!
[kayug4e] (score 2, diepte 0) There's so much broscience surrounding shoes, inserts, compression socks, etc. Stick with what has worked for you.
[kaz7u5a] (score 1, diepte 1) An alternative would be to have your own authoticst / insoles like I do due ti medical feet issues (see my longer comment in this post for more details). You can take the insole that comes with the shoe out and put your specailist insole in. Works for me :).
[kazman5] (score 1, diepte 1) Exactly this.  I supinate and have orthotics for it.  Those go into a neutral gait shoe.  I resist all attempts by salespeople to sell me a "stability" shoe, especially as they are usually designed to reduce pronation.  Put those Dr. Scholls in whatever bad boys you want.
[kaym59c] (score 1, diepte 1) Ask them what qualifies them to provide this advice and the enjoy the embarrassment they will have
[kb0x73s] (score 1, diepte 3) What did you to fix that asymmetry?
[kb1yzxx] (score 1, diepte 4) Focused band work on the side that is less flexible. Basically a ton of monster walking + knee raises with bands, plus a variety of lunges and leg swings.
[kaynu6i] (score 1, diepte 1) It varies greatly from store to store, but some running store retail specialists pick up a lot of knowledge from seeing a LOT of repeat issues.
[kb8v4ol] (score 1, diepte 1) FTFY - Maybe it's just me, but I wouldn't do anything a random salesperson told me to do.
[kawpmcx] (score 1, diepte 0) If it’s working for you and solving your shin splints, no reason to change it. Just like Patrick Mahones underwear
[kawvkl2] (score 1, diepte 0) I work at a running store, I’ve been told not to suggest corrective insoles for people in stability shoes because it pushes them too far in the other direction…never totally made sense to me, obviously most people don’t need it but couldn’t someone with excessively bad pronation conceivably benefit? This also probably doesn’t apply to your situation, as I’m pretty sure Dr. Scholls is non corrective, just extra padding, but when you said you wear insoles the employees mind probably went straight to currex or whatever they sell there. Basically, you’re fine to keep using the Scholls imo. Take anything I say with a grain of salt though, my opinion is 99% of what they tell you at running stores is pseudoscience BS. Definitely don’t read too deep into the “stride analysis” being done for you by a college kid making $12 an hour.
[kax97y2] (score 1, diepte 0) I thought the cause of shin splints was bad form (heel pounding etc). How are shoes or insoles going to fix that? If anything won't they prolong the suffering because they might make it just better enough that the underlying problem will not be fixed?
[kayimmy] (score 1, diepte 0) Think the argument is that it’s essentially a crutch, can weaken the musculature in the foot/lower body and actually cause greater instability as all the minor muscles aren’t then working as hard to stabilise you during running. So if you’re then in different shoes/doing a different movement apart from running you could be at greater risk of injury. 

Though arguably if you’ve used for years and no ill effects then likely fine.

Though worth gradually testing without the insoles and seeing if you get shin splints again and building up to running without them altogether.
[kaynrys] (score 1, diepte 0) It may be because the insoles you're referencing Don't really offer anything in terms of support.

They are squishy. Which feels nice, but it's going to increase your stack height within the shoe. That's inherently going to make the shoe less stable.

It may also be because you have lower arches or flat feet. If that's the case, then the shoe may provide more than adequate support without material layered on top of the footbed.
[kb0641m] (score 1, diepte 2) Any races I run are in the Adrenalines.  Until I got the plantar fibromas, halfs and fulls a couple of times a year.  Now, 5K and 10K because if the training runs get over 10 miles, even the inserts don't help the fibromas.
[kayzhf0] (score 1, diepte 0) I work at a running store right now. I recommend insoles to those who come in with Plantar Fasciitis. While yes, I’m trying to up-sell, I really believe in them from my own personal experience with PF. Also, buying a $40 insole at the running store beats paying $400 for custom made ones from the podiatrist. 

That being said, if you don’t have PF, and nothing else hurts, ween yourself off of them. Focus on strengthening your feet and ankles with exercises.

Furthermore, Dr. Scholls don’t offer a lot of support, so I don’t recommend them. As my boss says: “Chef Boyardee ain’t no chef, and Dr. Scholls ain’t no doctor.”
[kaz7hlz] (score 1, diepte 0) Here's my 2 cents. If you have seen that those stability shoes work for you and help the running process more than hinder, then keep it at. Go with your gut feeling if you think the shoes have helped and are suited to your running through experience.
I was born with club foot, can't point down as much and have flat feet. People always comment on how loud I walk when I cannay do anything about thst. I have insoles for impact prevention and arches. The insoles are double layer thickness for impact protection. I used tk get feet pain without them at the end of the school day and I suck at anything barefoot. Peolle say authotics are bad but they don't understand some people do a lot better with them than without.
My point is since I love running, I've needed a stability pair in my rotation even though some people in my running group don't like stability shoes. It's for me, not them. My go 2 stability shoe is Saucony Guides as they help align my feet to support my gate cycle if that makes sense.
[kazix8k] (score 1, diepte 0) My guess is that a custom insole could be defeating the purpose of the stability shoe.

Just a guess.

I haven't had much luck with shoe sales folk.
[kb6pshp] (score 1, diepte 0) Most insoles I have seen do alter the drop, even confirmed visually but you could measure the specific insoles with a caliper to figure out the geometry. 
I’d consider your recovery window if you develop shin splints again from not using the insoles. Does this affect a race? If not, try without the insoles. If you don’t like it or develop shin splints switch back. 
I have noticed different muscle development in shoes that have varying stability and drop. Anecdotal, for sure. YMMV.
[kb6r41q] (score 1, diepte 0) I think best is if you experiment it yourself. My running buddy had major plantar issues, even after a mile or two. At advice from his physio to get an somewhat custom insole which helped but usual by 5-6miles it starts again. He then got a new pair of running shoes, different model and advice him to try it with out the insole, and he can go for 10miles without the insoles with out any problems. So for now he has a better idea of what kind of shoes he needs.
[kb6ropa] (score 1, diepte 0) I wear insoles in my neutral shoes for what feels like the perfect amount of support.  I did get the Tempus (stability) and after I ran in them a few times I felt I needed the insole so I wear them without issues.
[kawcswr] (score -5, diepte 0) This question is probably more appropriate for r/RunningShoeGeeks than r/AdvancedRunning.

=== THREAD 87ps6e ===
SUBREDDIT: r/solotravel
DATUM: 2018-03-28  SCORE: 18  REACTIES: 40
TITEL: What shoes do you guys wear/bring with you when traveling?
POST (source_id=post):
I'll be headed to Israel next month (just for 10 days), followed by Japan and SE Asia for a month and a half (2 different trips, not going from from Israel to Japan).


Shoes are always the  thing I have the most trouble with when packing/deciding what to pack. I usually like to bring 2 pairs of shoes, and 1 pair of flip flops. Nothing more than that or else I am carry a bag of shoes on my back.



Right now, my shoes of choice are Vans. I swear by them. I'm talking about the ones with the "Ultracush" in them, because they are much lighter than the regular vans and they also have a comfortable sole that allows you to stand or walk for extended periods of time without your feet hurting.


Being said, I am looking to buy 2 new pairs of shoes, as I am due for new shoes anyway.


What do you guys recommend?  I know many people recommend hiking shoes/outdoor-type shoes, but honestly I've found regular "good" shoes to hold up quite well in condition  with mud, water, dirt, etc., so I like to keep my everyday shoe and hiking shoe as one shoe (again, vans get this done, and I don't mean going on a 20 mile hike to a remote village in the middle of a jungle). Plus, something stylish.


Maybe one  pair suitable for more  outdoor type weather, but still comfortable and stylish, and then one for more city walking.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dweox6g] (score 11, diepte 0) I take a pair of Nike's that I know are going to be comfortable to wear almost every day, and I use these as my "hiking" shoe too. (Same as you, no 20 mile jungle hikes in them). I've never had any problems and I do a fair bit of walking around in them. 

I usually take a pair of converse as well.

All the Israelis I've met travelling all wear exactly the same brand/model of flip flops and apparently you can only get them in Israel, and they all swear by them, might be worth a look whilst you're there.
[dwepnoq] (score 11, diepte 0) A pair of good comfortable sneakers and a pair of flip-flops is what I bring on every trip
[dweqp5t] (score 8, diepte 0) > Right now, my shoes of choice are Vans. I swear by them.

If I was in your shoes then I'd likely suggest Vans.

I'm pretty sure you'll like them.
[dwey7mn] (score 7, diepte 0) Any of Nike's "free" line.
[dwf90dr] (score 4, diepte 0) Just gonna put in a vote here for Chacos. Works great for walking all day, hiking, and water activities. All while being much more fashionable than Keens. Plus they have a lifetime warranty so if they ever break or the soles wear out, you can get them fixed.
[dwfrl4x] (score 3, diepte 1) after years of overpacking, this is me too. I always used to think, "Yeah but what if I want to go somewhere more 'upscale,'" which I never did. Shoes take a lot of room in luggage so finally I made myself be realistic about my actual needs.
[dwf74hg] (score 3, diepte 1) Lol. Tims are the worst thing to bring for traveling unless you goin to NY.
[dwf2hen] (score 3, diepte 0) I was unprepared when I got to Japan and my shoes couldn't handle ice so I went into the nearest shop and bought a cheapish pair of boots. Turns out they were vans. Best shoes I've ever owned. Wore them around Japan for a month and took them with me when I spent a year in NZ. Comfy hiking, walking around a city, good in the snow and look good with jeans when going out. When I got back home I tried to find some online but couldn't so got in touch with vans and their sales person didn't even know vans made boots so no go.

They are the only shoes I'd take if going somewhere cold. Normal vans are a bit too narrow for me so I haven't found any in that style I like so when I go somewhere hotter I just wear sneakers or thongs. I don't have any fashion sense though so I'm not bothered about wearing the wrong shoes somewhere.
[dwf5pv5] (score 3, diepte 0) I'd suggest sandals with straps instead of or addition to flip flops. Also, get sneakers that breathe.
[dwf8rd8] (score 3, diepte 0) Hey, I love my Vans for traveling too! Black/Black. But I also don't do a lot of hiking.
[dwep7h2] (score 2, diepte 0) I would definitely recommend running shoes for getting around during the day since they'll be supportive, comfortable, and breathable. I'm a runner so I have to have these anyway. You could also bring a pair of casual sneakers for when you want to look a little more stylish, and possibly a pair of loafers since they don't take up much space and you'll need them if you want to go out to a bar or club with a strict dress code.
[dwerfm9] (score 2, diepte 0) I usually do 1 pair of running shoes, pair of nicer walking shoes and cheap flops for the shower/beach.  If I didn’t work out on vacation, I would just bring one pair of shoes.
[dwesbnt] (score 2, diepte 0) A pair of adidas Ultraboosts for everyday use, they're the most comfortable shoe I've owned easily. A pair of good thongs (flip flops) and also a pair of high top Leather Converse shoes for going out and shittier/colder weather.
[dwespir] (score 2, diepte 1 OP) I've heard great things about the Ultraboosts
[dwewbtn] (score 2, diepte 2) Yeah mate they're awesome! My friend also used nike Air Force Ones and he said they were great too. They're more of a skate shoe rather than a running shoe if that's your thing.
[dwexih1] (score 2, diepte 0) DrMartens usually. A pair of Merell walking shoes if I am hiking.

I tend to not bother with sneakers/running shoes as a lot of countries people only wear them while exercising and it makes you stand out as a tourist. It probably won't matter though.
[dwfhl7q] (score 2, diepte 2) They're not the regular tims that you're thinking of. I made that mistake once and never again.
[dwf4yb1] (score 2, diepte 0) I'll probably get flack for this but Uggs. I have tried other boots before while travelling but they always kill my feet, and somehow Uggs have always been super comfy and held up on long walks. I've worn mine across Japan for a month and in Europe for a few weeks and both times I didn't experience any foot pain, at some points I was even clocking 25-35k steps a day.
[dwfexns] (score 2, diepte 0) Girl here. I learned the hard way. I brought Keds to Europe, hurt my ankle, and realized they weren't supportive enough. I ending up buying black-and-white Reebok Club sneakers in Paris. I thought they were too masculine at first, but I ended up loving them. 

I'm now a sneaker convert. Adidas, Puma, Reebok, and New Balance all make styles that can be both dressed up and dressed down. Keds, Converse, and Superga are great for short walks, but simply don't provide me with enough all-day support.

If you're in a warm or beach-y climate, waterproof sandals are important. I really struggled to find an appropriate pair that fit supportively. What I saw in stores was either too sparkly and flimsy, or too aggressively sporty. I ended up with Teva Original Universal sandals. They are not sexy at all, and will only work in a casual or summer setting. Other sport brands such as Chaco and Skechers make good walking sandals as well. If you have the room in your luggage, go ahead and bring the strappy sandals or ballet flats in case you go to a fancy dinner or opera.

In a place like India or other developing nations, I like to have at least an inch of platform or block heel on my shoes to separate me from the ground. There are a lot of puddles and piles of debris on the streets that I want to eliminate skin contact with. I've been sick in India before so it's a precaution I'm willing to take.

In a wet or snowy place, wear a pair of waterproof boots with decent traction on the sole.  Brands like Sorel, Merrill, and Sperry all make functional yet attractive winter boots. I bought my plain black Sorel's on an impulse and I can already tell they're a great investment.

Socks are another important factor. Moisture-wicking socks will reduce dampness, control odor, and reduce blistering. If you're travelling in the summer, bring an extra couple of pairs of socks than you think you'll need so you can change out of sweaty socks if necessary. Wool socks are helpful in winter weather. They regulate moisture well, offer some padding, and keep you warm.
[dz2yr3j] (score 2, diepte 2) >I was hoping to do my research to find something not athletic or boxy looking...but it seems like I'll just need to suck it up.

I have exactly the same concern as you. Boxy shoes look like clown shoes on me. Shoes like Adidas Stan Smith or Allbirds have a more minimal profile. If you're okay with additional design features, consider Asics Onitsuka, New Balance 555 and 420, or Puma Original Suede.

If you prefer earth-tones, sport brands like Keen, Teva, Merrell, and Chaco have some crossover casual footwear.

If you will be wearing Indian clothing such as salwar kameez, then Skechers Mary Jane shoes might offer a more feminine look while still providing support. The downside is they are kind of ugly, in my opinion!
[dwfdkt8] (score 1, diepte 2) I recommend them also!
Mine were so good that someone stole them from a hostel I stayed in
[dwex5fz] (score 1, diepte 0) I'm a big fan of trail runners. My current pair are Brooks Cascadia's which I've had for 2 years, walked everywhere in them including a few multi-day hikes, one 1200km walk and they're still going strong. Plus they're light and compact enough to fit easily in my bag.
[dwexj2a] (score 1, diepte 0) I have a couple of styles of Skechers I like to pack. They are light, comfortable and washable. Trekked 21kms around Munich in mine and my feet felt great.
[dweyheh] (score 1, diepte 0) If Vans work for you, then they are the right answer. In other words, whatever works for you. Though I would consider having one your pairs being waterproof (Goretex, etc). Just break in the new pairs and have some plastic medical tape on hand in case the shoes are rubbing you and causing blisters.
[dwez8fr] (score 1, diepte 0) It depends on my destination, but for a "normal" city-based backpacking trip, I'll have a Skechers-style walking shoe for general use. Very comfortable for walking around, but a touch more formal than an athletic shoe, so it can also be used when going to a more dressier venue.

If it's a warm/hot destination, I'll add in Keen Uneeks. It's a rather unique-looking sandal made out of just two interwoven cords that tends to get a lot of compliments.
[dwezze8] (score 1, diepte 0) Wear whatever you're comfortable with. 

My winter travel is done in timberland hiking boots and my summer travel used to be in Air Force 1s but I just picked up a pair of all black adidas running shoes (not ultraboost but similar with a textile boot and cage) because I needed something that would function for day hikes, sightseeing, and clubbing/drinking. 

The running shoes were okay for hiking. There were plenty of times on the trail that I would've preferred my boots or something with a firm sole to make going over rocks easier but it was fine considering I needed one shoe for everything. They were comfortable and fit in nicely everywhere else.
[dwf46qa] (score 1, diepte 1) On my last two trips to warm destinations, I've had cracked heels from wearing sandals too much (the exposed heel, dry air and heavy pressure on the foot from walking around all day is not a great combo). It's my own fault for not moisturizing my heels regularly, so it's something I have to pay more attention to for future trips.
[dwf3z2x] (score 1, diepte 0) brooks runners.  

i pack a pair of birkenstocks as well for good weather short walks.
[dwf4u3l] (score 1, diepte 0) I take pair of Nike runners for hiking/long walks/hot days and a pair of black leather boots that work in cold/nasty weather and to wear when going out in the evenings.
[dz0q8v0] (score 1, diepte 1) Man. I wish so hard that I could wear Chacos. I bought some and was super stoked about them...but they kill my feet. People tell me that my feet will get use to it, but I wear them for 30+ minutes and it takes a month for the blisters to heal and my feet to be smooth again. I try it every few months thinking it will be different. Stupid...I know.
[dwfd95n] (score 1, diepte 0) Lifelong Vans wearer here.

Frozen part of China to sweaty part of India to the desert in Arabia: Solid leather boots and a pair of decent flip flops (like some nice rainbows or a higher-quality reef). Your feet are SUCH a big deal when you're travelling, if there's one thing not to skimp on it's shoes (as many other people have said in this sub and other travel-related ones).

Depends on what you care about though, I want to protect myself from human waste, blowing sand, and subzero bricks. Also shower.

I did a ton of research/lurking on /r/goodyearwelt and ended up with a pair of [these Thorogoods](https://www.amazon.com/gp/product/B01N1UFMRH/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1) - I liked the way they looked, they feel like walking on a pile of sleeping happy kittens, idgaf about the safety toe (which saved weight), and they were one of the cheaper boots that will actually last you decades.
[dwfe480] (score 1, diepte 0) All-black converse with added insoles have been fine for all-terrain walking (city streets, mountain paths, beaches...) on all my trips.
[dz0qo7s] (score 1, diepte 1) This is great! I am preparing for a month long trip (literally) around the world...and India is one of the main stops. I am trying to find shoes that are cute with my dresses...but give me the support I need. Last year I wore some Ked-like Tommy Hilfiger shoes around Europe...I was convinced the soles were adequate and I refused to change them. 1.5 weeks in...after bruising my toes on the cobble stones and hobbling around Rome, Barcelona, and Switzerland...I broke down and bought some Nikes in Finland. Best decision of the entire trip. I was hoping to do my research to find something not athletic or boxy looking...but it seems like I'll just need to suck it up. Thanks again!!
[dwfm7v0] (score 1, diepte 0) My only solo trip has been to London, which means city walking, with the bigger distances being traveled by the tube (subway). Still a lot of walking. Most days I did around 8 miles or 20,000 steps. I brought 3 pairs of Converse with me, and wore a pair. Mostly because I love to change what color (I own over 20 different pairs of Chucks) I'm wearing depending on my outfit.

I really thought I'd regret the decision, all my friends said I was crazy for not bringing some comfortable tennis shoes or something similar. I ended up not regretting it at all. I did get a couple blisters but that was because of my socks more than anything. I'm going back again in a few weeks and I'll try and pack only 1-2 pair plus what I'm wearing instead this time, no need to take up the extra space. But then again, they don't take up much space anyway.
[dwft464] (score 1, diepte 0) If I’m going to a warm place, I usually bring a pair of Chacos and a pair of Sperry boat shoes. That’s it. For me, either is completely comfortable walking all day. If hiking/beach/wet, Chacos. If city/indoors/going out, Sperrys. Since the Sperrys are leather and don’t have rugged soles like hiking boots, they look nicer than your average running shoes/sneakers or outdoor footwear and are fine for pretty much any dress code at clubs/restaurants, etc.
[dwg0i70] (score 1, diepte 0) I love the Nike Pegasus 😊 Light and comfortable. I always buy these shoes made for running in black to look like classier.
[dwganst] (score 1, diepte 0) - Cowboy crocodile shoes because they look awesome (city->city travel, don't fit in the bag)

- Sneakers because they're comfortable (hikes, in-city)

- Flip-flops to wear in house

Sadly it's much space in the bag.  Next time I'm thinking of just bringing one pair of hiking-style shoes for out-of-house and flip-flops for in.
[dwgeujp] (score 1, diepte 0) I usually use a pair of classic Adidas.  Black with the three white stripes.  They are comfortable for hiking around, but also look classic enough to wear out for a night.   Your Vans should be pretty close to the same. 

For flip flops I use a high end pair of Reefs.  They are so comfortable I can easily wear them all over and it’s like being in shoes.  (But don’t leave them on a beach and swim. Have cheapies for that and hostel showers)

That’s all I take.
[dwggnnn] (score 1, diepte 0) My go-to is the Nike Revolution 4. Comfortable to walk around cities in and very cost effective!
[dwgxbo8] (score 1, diepte 0) A pair of low hikers (Keen, Merrell, or now Oboz) and a pair of Chacos.
[dwhjg7s] (score 1, diepte 0) I'm in the same quandary as you. I don't own/wear any shoes besides Vans. I have several pairs and recently got into the Pro line, which has the Ultracush soles. They are extremely comfortable. I've spent hours walking around in them with no issues. However, I don't think i'd want to get them wet as they wouldn't dry fast at all and without drying, all that cushion would get pretty nasty. I hate wearing any type of sandals, and will not be caught dead walking around in strap sandals. Flip flops I can tolerate but would prefer not to. I don't hate Nikes, I just prefer Vans. But I will likely get a pair of something from the Nike Free line, as they are light, very breathable, and dry quickly. I also bought a pair of [Quiksilver Amphibian Plus](https://www.amazon.com/gp/product/B01GOS0YFM/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) water shoes and they are amazing so far.
[dwf2q8y] (score 0, diepte 0) Just a pair of flip flops (ideally something comfortable like Crocs, but I've also used an old pair of Old Navy before).

