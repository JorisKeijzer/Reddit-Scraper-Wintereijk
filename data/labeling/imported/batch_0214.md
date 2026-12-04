# Label-batch batch_0214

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
Schrijf het resultaat naar `batch_0214.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1y3stnp, 1kx341t, 1pmd25g).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1y3stnp ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-11-23  SCORE: 75  REACTIES: 219
TITEL: Any good shoes with wide toe box and stiff soles?
POST (source_id=post):
I went to the doctor today for foot pain and turns out my Nikes aren’t suitable for my daily use at work. I’m a custodian and reach 15,000-20,000 steps a day and am constantly on my feet. The doctor recommend shoes with wide toe boxes and stiff soles, I would also prefer slip resistance but know we can’t always get what we want. I’ve seen recommendations for Altras and Hokas but don’t want to spend money on something that may cause me more pain, especially since she recommends getting two to swap between. I’ve always loved sketchers in the past but can’t recall if they have wider toe boxes. Anyways, if anyone would have any recommendations it would be greatly appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19t34ygz2usv7] (score 82, diepte 0) Keens utility shoes. They come in wide and in hard toe. The insoles on some models have steel insoles to prevent puncture. I have a set of Keens Milwaukee boots that have lasted about 7 years and are great. That being said, they are HEAVY and very warm
[19t33nzf15iub] (score 33, diepte 0) Altra altra altra
[19t33yhgk6mjp] (score 19, diepte 0) To stiffen any shoe, you could always look into carbon fiber insoles. Cheap and very thin, they go under existing insoles

Like this one:  https://a.co/d/0dduBYIM
[19t33f4xjgvqb] (score 18, diepte 0) Sketchers are junk. Save up and get 2 pairs of a decent shoe and replace them as needed. New Balance, Brooks, Hoka, Altra, Topo, Merrell are all worth trying on. If you have a store that has a real fitter, I would suggest doing that.
[19t36d13bl09w] (score 16, diepte 1) This. However, they don’t last forever. I walk my huskies at least 5 miles every day and I chew through a pair a year (on average, I have multiple pairs for different conditions, road or hikes, etc.). But as a flat, super wide-footed Flintstone, finding Altra was a game changer when they first came to market.
[19t33dsr2q277] (score 14, diepte 0) One shoe that comes to mind is the Birkenstock Bend Low, though I'd make sure you go for the version that covers the otherwise exposed cork around the heel, as that seems to degrade quickly when open to the air.

Not BIFL, I don't think any sneakers are, but this should be a good starting point. They're made for nurses. They also have versions with steel toes and extra grippy soles.  
  
 There are also Jim Green boots, which often include a wide toe box, and I think are repairable.
[19t33x76u57l1] (score 14, diepte 0) Jim Green.
[19t36y0l994f5] (score 14, diepte 1) They always look goofy when looking down on them until you realize they’re actually shaped like a foot, it was a revelation when I started wearing them and I can’t go back to anything else.
[19t35gsqxutuo] (score 11, diepte 1) Keen for sure-- widest toe box of anything mainstream I've worn.
[19t34itonntet] (score 10, diepte 0) Wide toe box --> check out New Balance. I also agree with Brooks and Altra.

I've found Sketchers and Nike to have some of the smallest toe boxes of mainstream shoes, so uncomfortable for us Flintstone foot MFers
[19t352a05kucj] (score 10, diepte 1) I love keens wide tow box been wearing them the last 4 years since I started having issues. Not a cure all but has definitely helped
[19t3av6wu52u9] (score 9, diepte 1) Came here to recommend this - Jim Green has a lot of foot shaped shoes and boots instead of shoe shaped shoes. It's wild how far athleisure brands have diverged from human anatomy. Latest pair is the barefoot stockman, also own their BF shoelies and African rangers.
[19t33xteldv37] (score 9, diepte 0) They aren't pretty but Altra shoes are exactly what you are looking for.  Super wide toe box, no elevation, and a stiffer sole than most running shoes
[19t34ak0xzyqs] (score 9, diepte 1) Not to take anything away from your suggestion, but in my experience these have caused me more pain and did not help. Everyone’s feet and pains are different tho, so they could work for others of course.

I have sesamoiditis and my doctor recommends the same things: a wide toe box and stiff soles. Arch support also helps me take some pressure off my toes as well. The best footwear I’ve found so far is handmade boots from the PNW. Check out Franks or Nicks. As of today, they are the only footwear I own that I can comfortable walk all day (25k steps) without pain.

If you’re looking for a shoe that is “buy it for life”, you will have to choose leather. There is simple not a single model of Hoka, New Balance or frankly any brand that will last you forever when they’re made of rubber and synthetics. Handmade boots are resoleable and rebuildable. My father has a pair of boots that are older than me and I’m 28.
[19t34e2o7f1d1] (score 8, diepte 0) Topo—wide toe box
[19t33w25h75b8] (score 7, diepte 1) Seconding Birkenstocks. I work in the service/event industry and they are the only thing I can wear for 10-12 hours a day that don’t cause foot/back pain.
[19t36uye3rkit] (score 7, diepte 2) Hahaha, flashbacks to growing up and my mother referring to my "Fred Flintstone feet". Just what every little girl wants to hear.
[19t34dhwati8y] (score 7, diepte 2) OP specifically asked for stiff soled shoes. I also have a condition that requires stiff soled shoes, and I use these, per my podiatrist’s recommendation.
[19t368hh79hgg] (score 7, diepte 0) Orthofeet might be worth checking out
[19t342jf1lbqb] (score 6, diepte 1) The podiatrist told them they need stiff soles, barefoot shoes are the opposite of what they're looking for.
[19t36q306x7s3] (score 6, diepte 2) mine are only 4 months old and the inside achillies cushion is worn through. Agree the wide toe box and solid foot feel is top notch though.
[19t3d4qhoiylh] (score 6, diepte 2) just ordered a pair of barefoot rangers last week. can’t wait to try em this week!
[19t3468eg8jad] (score 6, diepte 0) Topo Athletic
[19t34q9s6tyuc] (score 6, diepte 0) Hi OP,   
I'm looking for the same combo. Topo athletic ultraventures in a wide have been a good find for me. They just started selling a waterproof boot also. 

I've struck out with Lems as the model I tried wasn't wide enough. The boots I tried from them weren't stiff enough.

What I have not found was a decent shoe for work/walking to work in rain that isn't a running shoe. Right now I wear Keen Austins in W but they've become more flexible through time and really aren't what I should wear.

Share any discoveries you make. The wide toe market seems to have a gap for decent supportive shoes. The EU seems like there might be more options than the USA.
[19t3w0wjqnan5] (score 6, diepte 0) I'm not saying you need a second opinion, least of all from Reddit... but stiffer soles definitely don't help me personally.  My lower back is my pain point, and the most significant factor is drop at the heel.  The taller the heel of the shoe/boot, the worse it's going to be fore me. 

Wide toe box, or what I just call "natural" shape definitely helps.  I've used Altra, Xero, Merrell, and maybe one or two others I've forgotten.  All of them are much, much better options than anything with a traditional triangle toe box (for reasons of 19th century fashion and mass production) and a raised heel. 

My current GOTO work "shoe" is actually a set of old Xero hikers with a set of Superfeet insoles (that must be at least 10 years old) in them.  On my feet all day, no issues.
[19t384w8qsza9] (score 5, diepte 2) I second the Brooks and New Balance recommendations. Hokas, although I love them, don't seem to last as long- the soles seem to break down pretty quick.
[19t3hjfsg1ztu] (score 5, diepte 1) This. I will literally never go back to anything besides Altras. I’m on my 4th pair and I love them more and more every pair.
[19t381hs7rbtv] (score 5, diepte 0) If you can go see a physical therapist to get exercises to strengthen your feet and find out if you would benefit from custom orthotics.
[19t3at0v23ulg] (score 5, diepte 0) Ortho Feet - great brand, good styles
[19t33wvesvqg2] (score 4, diepte 1) Seconding Lems. A friend criticized them for "looking funny"; I said "You just say that because instead of being shaped like a shoe, they're shaped like a foot."
[19t33o2ema2zn] (score 4, diepte 1 OP) That’s why I haven’t gotten them in years. They used to be good but their quality has really gone down and when they used to last me a long time, they’d break down within a month.
[19t346rvkhj8i] (score 4, diepte 1) I need a wide toe box, and have been wearing Altra for years now.  I'm gotta be on at least my 15th pair... as I retire my running pair after 6 months.
[19t3hh1usb6w2] (score 4, diepte 1) Altra was sold and now they are quite bad. Topo is the way
[19t4d5hny3rfk] (score 4, diepte 3) Yeah. I had two rounds of Altras post sale that were really fucking up my ankles, and then I ditched for Topo. Most of the Altra running shoes aren't even wide toe box anymore. They're also much more flimsy.

Beyond that, I'm not sure everyone should want zero drop. That's a big range of motion for your ankle and I'm not 20 anymore
[19t3nzemvur37] (score 4, diepte 1) This is the best option for sure. They have a steel shank between the sole and footbed. Super secure and supportive too. They make composite toe African Rangers and Razorbacks. I don’t think OP would like the barefoot models. The wedge soled models are crazy supportive. Back pain all but disappeared wearing them all day.
[19t352i6jm1es] (score 4, diepte 3) OP asked for stiff soled shoes and you recommended them an insole, not a shoe. I wasn’t taking anything away from your recommendation, but since I’ve used those exact ones I added my personal experience with them.
[19t3kcobopxuo] (score 4, diepte 1) Came here to say Keens as well
[19t359z88n738] (score 4, diepte 0) Highly recommend the Brooks Ghost. Great cushion and roomy toe box. A pair on sale on Amazon right now.
[19t35eeovjgyq] (score 4, diepte 0) Check out Keen.  I have jacked up feet, and my Keen hiking boots kept me on the trails.
[19t366v11snmr] (score 4, diepte 0) What about Dansko professional clogs
[19t387fffd676] (score 4, diepte 2) Dansko also has 'real' shoes. Some are even nice to look at.
[19t387m08qmcg] (score 4, diepte 0) I was also looking for big toe box shoes, and just got my first pair of Altras.  I also need wide shoes, so I got the Lone Peak 9s.  I've only used them a few times so far, but one of those was for a 9-mile hike, and they worked great!
[19t3dizdnq5yd] (score 4, diepte 0) Heritage Red Wings that come with a leather insole
[19t3jnhy6ca04] (score 4, diepte 1) Good call, with a couple of catches for a custodian specifically.

The heritage line is still hand-built in Red Wing's own factory in Red Wing, MN, and the leather insole does mold to your foot after a few weeks - that's half the comfort. The catch: none of the heritage soles are slip-rated, and the nitrile cork ones in particular are slick on wet tile. If you're mopping floors all day, that's a fall waiting to happen. They're also heavy, and breaking them in on a 20k-step day is rough going.

If you like that style of boot but need it to survive tile, Thorogood's American Heritage line is made by Weinbrenner in Marshfield, WI. The wedge-sole moc toes are a favorite with tradespeople on concrete all day, they have a fiberglass shank so they're stiff through the midfoot (what your doc is after), and a few of their work models carry actual slip-resistant ratings - check the outsole specs. Also cheaper, which matters when you're buying two pairs to rotate. Both are resoleable, which is the real BIFL case for them.

One thing: neither has a true wide toe box. If your doctor specifically said wide, try before you buy or order somewhere with free returns.
[19t3g1xfpahet] (score 4, diepte 0) New Balance has wide toe boxes.
[19t33hlaqnkww] (score 3, diepte 0) Brooks Addiction Walker might work for you. The toebox is pretty wide in the regular size, but it also comes in a wide width.
[19t3i0puwzeeb] (score 3, diepte 2) Naw altra lone peaks every pair I’ve got is on point
[19t3r6hhhjm3l] (score 3, diepte 2) Didn’t realize altra was sold. I like my topos with the wide box, but the soles wore out quickly. I’m not super hard on my shoes.
[19t33wrwwhz1e] (score 3, diepte 0) Try Brooks Ghost. I have very wide feet and a high arch. I wore Hoka Bondis for years but I eventually found them to be too squishy/soft. Unstable. I don’t think these will work for your stiff sole requirement. 

The Ghost has a wide toe box and a much more stable sole. Still good cushioning, of course. Plus, if you order from the company directly, they give you a free trial period and free exchanges and returns. Good luck to you!
[19t4j3czb36p0] (score 3, diepte 2) Interesting. For some reason I thought these looked pretty flexible and not stiff. Might be specific to certain model though.
[19t349xvxeaw2] (score 3, diepte 1) I tried a pair of those and they just levered my feet out of my shoes! Not sure I could adjust to them without incredibly tight laces. They are stiff as advertised though!
[19t34hkeg6ffo] (score 3, diepte 0) Don’t buy sneakers. Buy work boots. My suggestion would be the King Toe from Red Wing. You want ankle support if you are getting that many steps.
[19t34it3x061t] (score 3, diepte 0) Topo Athletic. They make sneakers. 

Hokas have pretty narrow toe box. Altras have wide toe box but are zero drop so they are not sneaker like. 

Both Topo and Altra hiking shoes have carbon plate insole options. 

If you can get an REI membership (one time payment of $30 but you get like a $30 discount right away) if you are in the US. They allow return of worn shoes. You can buy the shoes, test them out and return if they cause you issues.
[19t34stwniq3n] (score 3, diepte 1) Good thing with sketchers is they do offer wide sizes in most of their styles vs most competitors at basic department stores.  Need a wide Nike you’re going to a running store and paying a lot for them.  Where I can get a wide sketcher at kohls.  Sure neither are BIFL.
[19t34jrwach45] (score 3, diepte 0) Are clogs an option? I just bought wide Danskos
[19t39h9f3aye9] (score 3, diepte 1) Thank you kind redditor for my first award!
[19t3ptad5m4yr] (score 3, diepte 1) This blog (Anya's- not my blog) focuses on barefoot shoes, but they have occasional rundowns on wide toebox shoes that have arch support. This post has a long list of shoes and they describe the toebox shape pretty well:

https://anyasreviews.com/the-best-wide-toe-box-shoes-that-arent-barefoot/
[19t4q19jzxvaa] (score 3, diepte 1) I too tried Lem’s, and found they were not nearly as wide as they’re reported to be. 

The Keen PTC Dress Oxford might be a bit stiffer than the Austin? That’s what I’ve work for work (carpentry/construction, lots of walking) for the last 8 years or so.
[19t383utxjvl0] (score 3, diepte 1) Are the utility wider than their other offerings? Their standard models have become more narrow
[19t3k1yhguld1] (score 3, diepte 2) Yes. I believe "EE" is their widest. I just got some Flint steel toe for work in EE and they're the most comfortable shoes since my Targhe EE's.
[19t3cswsyytgk] (score 3, diepte 1) I jist bought a pair and so far very happy with them.
[19t38fdzf0yw3] (score 3, diepte 2) These are polyurethane—easy care for chefs and nurses.
[19t38ao8bxsx0] (score 3, diepte 0) Thank goodness for Chacos! But sandals won't work for you, I'm sure. Look on Amazon for knockoff Hokas that specifically say "wide toe box". I got a pair for around $40 and they have held up well. I'll try to find it for you.

"NORTIV 8 Men's Walking Shoes Running Tennis Sneakers"

[https://www.amazon.com/dp/B0DFGB3Z7K?ref\_=ppx\_hzsearch\_conn\_dt\_b\_fed\_asin\_title\_2&th=1&psc=1](https://www.amazon.com/dp/B0DFGB3Z7K?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1&psc=1)
[19t38fxsgsiat] (score 3, diepte 0) Danners. They offer wide sizes and work boot compatibilites. They also offer repair services on some of theirs. They are durable and comfortable.
[19t38xv4cxg2o] (score 3, diepte 0) I like altra and topo. Used to be a hardcore home wearer till I got plantar fasciitis which I think holes were partially the cause of.
[19t39dio7qmjk] (score 3, diepte 0) Keen Jaspers have laces all the way to the toe. I have problem feet and these are my go to shoes.
[19t39j3fbym5c] (score 3, diepte 0) Artiat slingshot
[19t39q4ieco85] (score 3, diepte 0) Try Nike Air Force 1.  I can't wear Nike running shoes unless I go up two sizes.
[19t49zg8bwqzk] (score 3, diepte 1) Came here to say this. If you want a stiff and low sole, look at the 442 indoor soccer shoes. The soles are very thin and mostly rubber, basically the opposite of a running shoe. They come in 2E widths and go on sale for $50-60.
[19t3573mszrts] (score 2, diepte 2) I have lems boots with stiff soles. I did some research to find them and love them
[19t365bksoxid] (score 2, diepte 1) The Lone Peak’s also have a wide version.
[19t48my9s5rqd] (score 2, diepte 2) Oh, crap. They are the only shoes I can currently wear.
[19t4krgpkqcv6] (score 2, diepte 3) Well the barefoot models are, and some people like that. The models with the oringo wedge or tyre wedge have a steel shank under the arch and back to the heel so the oringo one is somewhat flexible in the forefoot but the tyre one is pretty stiff. Really makes walking a long time less fatiguing.
[19t37yxe7pj1e] (score 2, diepte 2) Try kilties on the tongue beneath the laces
[19t3c0ilou3z4] (score 2, diepte 1) These are garbage because they're just cut out of a flat sheet. The soles of shoes are not flat, so they kind of float in the shoe, supported only at the edges where the shoe's sole is higher. Then you stack the also-not-flat insole on top of them, and there's no room for a foot. If you do get your foot in there, the experience is one of springiness, not stiffness, because the carbon has room below it and is flexing.

If you got one of these custom made to fit your foot and/or shoe, that would be something, but would also be $300.
[19t36tgm4pmsh] (score 2, diepte 1 OP) Hola was one of the big ones I was thinking of. I’ve bought them for my boyfriend who also walks a lot daily due to work (just not as much as me), so I was considering them but i couldn’t seem to find any stiffer soles with them. My boyfriend loves the softness and comfort in them and even before seeing the doctor, I knew the softness may not be the best fit for me because for some reason my feet are weird and hurt more with softness. Anyways, I’ll continue looking into hokas and may consider them, I’ll just need to find a store where I can get them in person
[19t3mh2qyt2g3] (score 2, diepte 4) Heh, I did actual barefoot for about a year myself. Too cold for that sort of thing where I live now! 

I really disliked the Altra LP. The heel is way too sloppy even with a runner's heel lock. And like you, I was not impressed by the traction. I do really enjoy the Hoka Speedgoats, better lockdown and that Vibram Megagrip is like the next best thing to becoming a mountain goat. Topo uses it too and I look forward to trying their trailrunners as well, I am enjoying their Speedfly highly. Innov-8 is also supposed to have bonkers good traction and that wide wide toe splay space, but harder to find here. 

These days I rotate because it's actually supposed to be pretty good for our feet to be put in different positions, challenges different muscles in them. Seems to be working well.
[19t34912nny5c] (score 2, diepte 0) Brooks makes fully leather ghost maxes that a few nurses told me they swear by. They are extremely comfortable
[19t37bsw4q46d] (score 2, diepte 1 OP) Unfortunately, no. I feel the most comfortable in clogs but they’re strictly not allowed in my job.
[19t3zd41u4crm] (score 2, diepte 2) Did they give an explanation why? If your doctor writes a note then they have to make reasonable accommodations.
(142 reacties met lagere score weggelaten)

=== THREAD 1kx341t ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-05-28  SCORE: 139  REACTIES: 177
TITEL: What are the best shoes for standing all day?
POST (source_id=post):
Hi, I’m a dog groomer and I’m on my feet for 8+ hrs a day.. I have a high arch and rn I’m just wearing my adidas and my feet and back are killing me? I’ve read that getting good work shoes will help w back pain.

Rn I’m looking at Hokas or Altas..
Also, would compression socks help with the foot and back pain? Give me your suggestions and reviews please! 

Thanks! 🫶🏾

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mum3bzo] (score 184, diepte 0) Hi! I'm a nurse, work 12-hour shifts with lots of walking, and I'm in my 50's. The only shoes I'll wear any more for work are Hokas. The Bondi 8 and Bondi 9 are the most maximalist in terms of padding and pretty neutral in terms of stability. They work really well for me. 

I recently bought a pair of Bondi SR (the all-leather professional line) and I'm not certain about them yet. They seem to have a firmer footbed than the regular Bondi.

One thing about Hokas: mine last about eight months if I wear them for three 12-hour shifts a week. I usually trade between two pairs and don't wear the same pair twice in a row. They aren't BIFL, but the lack of foot, leg, and back pain I have makes it more than worth it.
[mum5t2x] (score 84, diepte 0) Brooks Glycerin line -- if you're standing for long periods I'd recommend Glycerin Max.
[mum665i] (score 54, diepte 0) I use 3 things in conjunction. 

1. Hokas or any softsole sneaker. Ive used Fresh Foam New Balance as well. 
2. 3rd party insoles with arch support or something that assists with plantar fasciitis.
3. Compression socks. 

If you have pain, you can make an ice bath for your feet before bed to help with swelling. You can also incorporate a foam roller. 

None of these are BIFL items.
[mum5yxz] (score 43, diepte 1) I love Hokas, but the Bondis weren’t my favorite. I went with the Cliftons and they work well for me. 

Just adding to say there are a lot of styles even within brands, so definitely try them all.
[mumrceq] (score 26, diepte 1) I use to love Hoka, they now make warranty issues within 12 months a bit more annoying.

I sent my shoes in at 5 months, non-running just daily walking/standing (185lbs) and they were collapsed compared to a new pair. 

Extremely comfortable up until that point but after my 2nd warranty issue they said I didn't qualify for another for 2 years.
[mumbivs] (score 25, diepte 0) I’m an er doc and frequently stand or walk for most of my day. I’ve tried a a ton of different shoes over the years and generally always come back to the same thing.
Redwing supersole 2 soft toe boots.
[mum3ct0] (score 22, diepte 0) Neither of these are buy it for life but hoka’s and birkenstock work shoes worked great
[mum3a0h] (score 20, diepte 0) I love my Hoka Kawana and my ASICS Nimbus
[njclftq] (score 20, diepte 0) compression socks + the right shoes = lifesaver. since they help boost circulation and remove swelling. Which ever ones u decide to go for skip shoes that are too flat or have zero arch support trust me those just make it worse. Instead, go for something like these [tiosebon walking shoes](https://noxohub.github.io/radar/?q=M1SUEW86158) since they’re super breathable and lightweight. love that the knit mesh upper stretches with your foot, which makes them comfy for long hours. They’re flexible enough to move with you, and the fit def helps cut down on irritation. p.s go half a size up so your compression socks fit comfortably without squeezing your toes.
[munsgxu] (score 18, diepte 2) That is lame - punishing customers for their lack of quality.
[mum8omj] (score 17, diepte 4) Dansko. Wife is a cardiologist and has been wearing them religiously for 15 years in the hospital
[muoan49] (score 17, diepte 2) Came here to say brooks but go into a store that carries them and try on a pair of glycerin and a pair of ghost. I absolutely cannot wear the glycerin, but the ghost are perfect. I know people who are the exact opposite. Just figure out which model works best for you then order the color you want online. I did this at academy sports but I think there are a couple other different stores that carry them depending on where you’re located.
[mum6fqu] (score 16, diepte 0) Another option you might try are some really good shoe inserts. Like the $80 kind. That way you can put them in a lot of different shoes that you like but might not have the support you need.

Aetrex is one brand you might try. They also have some great shoes with good support.
[mum81oa] (score 15, diepte 0) I worked in the run specialty industry for many years and I can tell you that no shoe with a sole made of foam typical to running shoes (EVA, TPU, etc.) will be buy it for life. If you’re being responsible, even a shoe like the Bondi 7 (may e the most durable of ‘running’ shoes to come out in recent years) is going to break down after 6 months to a year depending on body weight and time spent on your feet.

I worked as a barista for over a decade and Blundstone boots were the footwear that gave me the most relief being on my feet. Not so much BIFL these days, but will last you a lot longer than and shoe designed for running will, and will be a hell of a lot easier to clean and is pretty water and debris resistant.
[mun9tv2] (score 15, diepte 0) 26!year RN here. Yes to compression but get the Jobst thigh high or they just cut off your circulation at the knees. Dansko clogs have by far been the most comfortable shoes for me for 13+ hours on my feet. You have to try on like 17 pairs and find the left and right shoe that conform best to your foot but once  you get that you will never have back or foot pain again. Don’t be fooled by the lack of padding and squishyness compared to other shoes. These are super comfortable and supportive
[mumlkem] (score 14, diepte 2) This is the answer. I have the Clifton’s and they are great provided you are walking just a bit. I wore them for a music festival and wore them 3 out of 4 days and my feet were not wrecked :)
[muocria] (score 14, diepte 1) Yes- I like the Superfeet insoles. They’re expensive, but I have them in all my shoes. I also have very high arches and the green insoles work best for me.
[mun5mp6] (score 13, diepte 1) Second Birkenstocks. I used to wear the tokio super grips when I worked in restaurants. 12+ hour shifts on your feet the entire time and they were the first shoe I didn’t want to rip off by the end of the night.
[munqsvz] (score 13, diepte 2) Brooks addiction walkers last a long time, good for standing
[mup5e4l] (score 12, diepte 2) If you are wearing the shoes daily the lifespan is about 6 months. The 12 month warranty is very generous as most shoes are completely dead by then.
[mum5xhz] (score 12, diepte 1 OP) Thank you!!!
[mum7iwn] (score 11, diepte 1) My own podiatrist told me that, unless you have some sort of unique situation where store-bought insoles don’t work for you, she usually recommends those ones (such as Superfeet) vs shelling out for custom ones
[munvost] (score 11, diepte 2) Yup. In black. I wear what are essentially pajamas to work everyday so I don’t spend any money on my work clothes. Maybe because of that I’ve been kinda hyper focused on my shoes. I bet ive gone through at least 50 shoes trying to find out what worked for me. In the hospital most people wear some combo of hokas, cheap Nike running shoes, crocs, a clog like shoe (dansko etc), or boots. I can’t pull off cowboy boots and any cheap Nike or athletic shoe only lasts for a few months. Crocs are fine for what they are but look a bit ridiculous, I can’t do danskos because I roll my ankles in them. But the red wings are perfect. If you can’t afford them, I like redbacks boots also but they don’t last as long. I’m
[muoe2uy] (score 10, diepte 2) Another vote for the superfeet green insoles! I also have high arches and the really soft and cushiony shoes that people normally recommend just killllll me. I’m on my feet all day at work and the super feet are really game changing. I can even work converse to work with zero back, foot, or knee pain.
[mump5l8] (score 10, diepte 0) I am an emergency physician. 15-17 9+ hour shifts per month and I have been wearing high-quality hikers at work for years. Designed to keep your feet happy all day on crappy terrain, translates well to a busy ED. Currently wearing Scarpa low hikers. They have lasted about 2.5 years so far and still are in perfectly good shape. Expensive, but $200-ish USD over 3 years is not bad.
[mum3xdh] (score 9, diepte 0) If you can afford it, I would suggest that you start by going to a podiatrist and and get some custom inserts made for your feet.

Then I would look at Thorlo socks if you are in the US. They make socks with cushioned toes and heels that are made from a wicking fabric that carries moisture away from your feet. They are expensive. But so worth it.

Then buy shoes that fit with the thicker socks and the inserts.
[mumb4zn] (score 8, diepte 4) Birkenstock has an essentially a Boston clog that has a rear to it which makes it essentially a show.
[mum6vfl] (score 7, diepte 3 OP) Help lol
[mum3l5w] (score 6, diepte 1 OP) I’ll check them out!! Thank you!!

What about compression socks? What exactly do they do? Would they help with my feet and back pain??
[mun1cwi] (score 6, diepte 2) They help make sure your blood isn't pooling in your feet and they help with foot pain
[mum6hsn] (score 6, diepte 0) Keens
[mumrzt9] (score 6, diepte 0) Comrad compression socks and altras Torin or escalante.
[mumtsno] (score 6, diepte 0) You mentioned you cannot wear clogs, but Dansko makes several sneaker-style and other options. So if you mean you’re not allowed to wear the classic Professional profile clogs, Dansko has a ton of other options with the same very supportive footbed. I’d check them out at the very least, as they will last you far longer than any athletic sneakers.  

  
[https://dansko.com/collections/womens-sneakers](https://dansko.com/collections/womens-sneakers)
[mupzhlc] (score 6, diepte 1) Danskos all the way! Yes!
[npvou7f] (score 6, diepte 0) oh hell naww? softer deff doesnt mean better for long shifts. that’s the trap a lot of ppl fall into. once you’re standing 8 hours grooming dogs, it’s the structure under the cushioning that keeps your back from screaming, not just the plush feel on day one. the sol for high arches is mixing two things: a midsole that doesn’t die after a few weeks and an insert that keeps your arch from doing all the work alone. Id recc you check [this list](https://google.com/share.google?q=h6BYJjYZER6NH6tCw) i saved from anothe thread, might be useful for you.
[mum70et] (score 5, diepte 2) They probably wont directly fix back pain, but they can ease foot fatigue, which sometimes indirectly helps your posture and back. 

If your pain is from poor circulation or being on your feet too long, they could definitely help.
[muntgwp] (score 5, diepte 1) These? [style 606](https://www.redwingshoes.com/work/mens/soft-toe/supersole-2.0-00606.html)
[mumlkax] (score 5, diepte 0) HOKA shoes. Also, for me, Crocs. There, I said it!
[mumvko0] (score 5, diepte 0) Sanitas clogs. Similar to dansko but a bit lower, and as such I don't feel ankle instability.  I'm a physician and have been wearing clogs for 10 years
[n4h9fhp] (score 5, diepte 0) I’m on my feet all day too (not grooming dogs, but similar chaos), and I totally get the foot + back pain combo. I’d check out [this roundup](https://nelsonfoto.com/the_best_shoes) I saved a while back ( it’s gender-neutral, nothing looks like grandpa orthos)
 I’ve used the Skechers Max Cushioning and they’re a lifesaver if you have high arches, soft but structured. Brooks Ghost Max is another solid option if you want something a little sportier with more bounce. Also YES, compression socks do help, especially if your calves or arches start cramping midday just avoid the cheap Amazon packs
[mupp0ol] (score 4, diepte 3) They took a bit but credited me back for the shoes both times. I think they are more of a running brand in design overall even in their comfort shoes sadly
[mupq70s] (score 4, diepte 3) Considering I spend a lot of time commuting or sitting and have different shoes for running, weight lifting, or hiking the hours of usage was absolutely poor. 

My New Balances & Nikes easily handle more than 12 months before noticing fatigue, and my Brooks are handling 10 months no fatigue including being my walking shoes at the gym or with the dogs. 

The Hokas after I'd say 3 months weren't nearly as comfortable and broke down at an accelerated pace even after adding insoles.

Their style is great but I would rather go with Nobull for longevity & comfort and initial comfort.
[mum6n8l] (score 4, diepte 2) Get the clogs that are basically a shoe. Can’t remember the style name
[munvk5l] (score 4, diepte 2) A lot of insurance will cover a pair of custom orthotics yearly if you get them at a podiatrist. They usually run $400-$600 but you can get them free through insurance.
[mupdfab] (score 4, diepte 1) I wear Brooks glycerine too. But I have high arches. I swear by custom molded insoles. I got mine at Road Runners Sports, but there's lots of places that make them.
[mum5lfs] (score 3, diepte 1 OP) Do you wear compression socks too?
[mumhs9c] (score 3, diepte 1) amen I have wide feet as well and only wear HOKA
[mupqo1r] (score 3, diepte 4) Using my Garmin watch, I had under 150 miles on the shoes. Let's add 50 more just to account for error and a few times wearing my other watch. 

200 miles for $180+ tax isn't great.
[ngo5rhz] (score 3, diepte 1) Good to know the SR feels firmer.
[munk54x] (score 3, diepte 2) They have ones that aren’t clogs.   Birkenstock makes all kinds of shoes…

https://www.birkenstock.com/us/professional/?gad_source=1&gad_campaignid=18137174634&gbraid=0AAAAADPjTNx8f-tFmEBwQUPAkWIVSQVv3&gclid=Cj0KCQjwxdXBBhDEARIsAAUkP6ibno_BqNORofd-N3kAtQsBhjSx45gTXU-Gb4DIq5Lz9e7Un2YPR-IaAr4JEALw_wcB
[mum4zh7] (score 3, diepte 0) I used to have a lot of pain walking when I wore Adidas.  I switched to New Balance, and it helped.  Eventually I started wearing zero-drop shoes and never have any sort of pain.  I'm a fan of Lems.  They're more durable than other similar brands of shoes I've tried.
[mum69qe] (score 3, diepte 2) I personally wear wool socks, darn tough. My partner who has the same shoes does wear these with compression. The bondi SR though is always recommended by mail carriers and they hold up extremely well!
[munkco1] (score 3, diepte 1) Any footbed insert upgrades for the Blundstones?   They don’t seem to have much padding.
[munuqq1] (score 3, diepte 2) Not op but yes. If you need arch support, you certainly need inserts for Blunds.
[mum92zo] (score 3, diepte 0) I imagine being a dog groomer your feet get pretty wet/dirty so I would rec[oofos clogs](https://www.oofos.com/products/mens-oocloog-clog-black) as they’re comfortable and easy to clean. 

I’m a nurse with high arches as well and love them. I used to wear brooks with a good feet store insoles but they got covered in ~bodily fluids~ from a patient and then thrown out. 

Would also rec a pair of insoles and sneakers for your day to day walking/exercising
[mumhjrx] (score 3, diepte 0) I do hair. I have high arches. Lady. Around 150 lbs. I am hyper mobile. 

I wear my adidas sneakers and they are great but I also am barefoot whenever I can be so my feet are used to needing to support themselves. 

Super cushioned shoes and orthopedic fashion shoes make my hips and knees hurt.
[mumj9h1] (score 3, diepte 0) Asics n series and Brooks adrenaline gts are both good
[mumnk5b] (score 3, diepte 0) Adding another vote for Brookes. I can stand/walk in them 10x as long as other athletic shoes.
[mun9udu] (score 3, diepte 0) I work retail and stand and walk a lot—I love my Ecco Soft 7s. They don’t have super high arch support but they do have support and they have leather insoles, which helps them last FOREVER. I have a pair that I purchased in 2018 that are still going strong. They are heavily scuffed and look like shit but the sole is still in good condition and feel amazing still. The only reason I retired them is because I squat down a lot so they’re really creased and look dingy from me dropping product on my feet. However, I’m sure that if I cleaned them up a bit, they’d still look good. I still wear them on days where my feet just need something comfy and familiar.
[munrmcj] (score 3, diepte 1) Came here to say Crocs. I've tried dozens of shoes, many of which are mentioned here. Crocs are zero-drop and have thick soles.
[musz8po] (score 3, diepte 0) If you can afford them get custom made insoles, they make almost any shoe comfortable.
[mum278m] (score 2, diepte 0) Hello /u/Organic_Syrup2502! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[n71k7qu] (score 2, diepte 3) [https://www.reddit.com/user/Defiant\_Fix8658/comments/1jyyoqz/best\_shoes\_for\_walkingstanding\_all\_day/](https://www.reddit.com/user/Defiant_Fix8658/comments/1jyyoqz/best_shoes_for_walkingstanding_all_day/)
[n2enles] (score 2, diepte 4) Dang I’ve been wearing the same shoes for 2 years.  🤣
[muqykas] (score 2, diepte 2) Yeah, I can tell mine are due for replacement when my feet start to ache at 1730. It's like clockwork!
[mupius5] (score 2, diepte 1) Hokas are the only recommendation I've heard from nurses and gym teachers
[mv826cu] (score 2, diepte 2) Hm! I hadn't thought about that before. Looking back, I'd say that Hokas \*did\* change my gait, but only inasmuch as I no longer have the hip and lower back pain and stiffness I did with Kurus or Aetrex shoes.

I just looked at the soles of my oldest pair: there's no wear on the outside edge of the heel. I tend to supinate (term? My heels roll to the outside) when I walk. Hokas seem to be firm enough and have a neutral enough alignment that I don't do that.
[mum3tic] (score 2, diepte 1 OP) I can’t wear clogs at work. It’s stupid bc I was gonna get the nurse clogs and call it a day lol
[mupdqsh] (score 2, diepte 5) …there is also the London style, that adds full heel closure, instead of just a buckle-sizeable backstrap.
[murcbd4] (score 2, diepte 2) Birkenstock has lace up shoes now too
[mum3upj] (score 2, diepte 0) I have had feet and back pain for a long time. I work in warehousing and walk about 15 miles a day on concrete. 
My wife bought me some Birkenstocks and it has been a game changer.

I prefer buying their work shoes because they last forever. I have one pair that is still going strong after 5 years. I did have to order them from Spain because for some reason their work line is non existent in America.

Their regular shoes have soft rubber and I walk out of those in about 6 months.
[mum5wql] (score 2, diepte 0) Id suggest the Hoka Clifton. Its got a high stack height and is super comfortable. 

I also pair it with compression socks if I'm gonna be standing or sitting for extended periods. They help with circulation
[mum7ua5] (score 2, diepte 4) I use a brand called Physix Gear because its well rated on Amazon, but I'm sure there are plenty of good options. I wear mine a lot, especially for flights and long drives.
[mum7k2c] (score 2, diepte 0) My wife has to stand all day and she switched over to new balance. Unfortunately I don't know the exact model she has been using but they have a lot of cushion and she has been pretty happy with them.
(224 reacties met lagere score weggelaten)

=== THREAD 1pmd25g ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-12-14  SCORE: 48  REACTIES: 144
TITEL: Women’s Indoor Slippers Recommendation
POST (source_id=post):
Hey guys! I’m not necessarily asking for a BIFL brand but just one that will at least last a few years.

So I am looking to buy indoor only house slippers as a gift for my mom. She tends to have foot pain walking bare foot so I’m looking for indoor slippers that are very comfy. Again strictly indoors. She will pretty much wear them on the daily whenever she is at home. 

Looking for two types: one for in the winter time (she gets very cold easily, especially her feet) and one in the summer time. 

I am willing to shell out the money for a quality pair but I would prefer it not be too expensive (like $150+ for a single pair)

I’ve seen a lot of recommendations like Birkenstock, LLBean, Bombas, Glerup, Vionic and honestly it’s hard to pick so any advice would be helpful! Thank you!

Thanks again!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ntyy3ya] (score 63, diepte 0) Ll Bean is a solid choice
[ntz3iw8] (score 52, diepte 0) https://glerups.com

Felted wool with thick leather bottoms. I’ve had mine for 3-4 years, and wear them from fall to spring pretty much whenever I’m inside. No meaningful wear or issues. Very cozy, best with socks
[ntz6iiw] (score 28, diepte 0) If she has foot pain walking barefoot, she probably needs arch supports.  In that case, I would go with something like Vionic or Orthofeet.  

Honestly, I don’t love the current styles Vionic are offering right now.  I like my slippers from past years.  Orthofeet might be a better selection.  https://www.orthofeet.com/collections/slippers-for-women
[ntzla8d] (score 21, diepte 0) Winter - the only answer is HAFLINGERS! Get her some cozy alpaca socks to pair with for cold days

Summer - my mother in law also has foot problems and likes Hoka recovery slides for indoor use.
[ntyz3w4] (score 17, diepte 0) I've enjoyed my oofos.
[ntzqrc9] (score 14, diepte 1) I’ve worn my LL Bean Wicked Slippers every day for 5 years and they’re still in great shape. And keep my feet cozy warm! Highly recommend.
[nu00sos] (score 14, diepte 2) I superglue the tie the day I get them. Bam.  Never think about it again 

Also, they sell inside sole replacements when that gets too matted down or rubbed.  I’m going on 8 years for one pair, 2 inside sole replacements.
[ntz5yt9] (score 13, diepte 0) I would not recommend LL Bean, at least in the context of BIFL. I have a pair from ~2008 that I still wear daily at my desk, and I will swear by the quality that they used to be. Meanwhile, my wife stopped wearing the pair I got her in 2021 after a year or two because all of the shearling lining on the heel had rubbed down to the bare leather. They became too uncomfortable for her without wearing socks. The shearling is about 50% thinner than my pair too.

My father was barely mobile in his final years and needed something that did not risk his stability when shuffling around. I recommended Glerups based on this subreddit, and he wore those exclusively for his final 2 years. 

I personally have the Bombas slippers that are like heavy socks (not the traditional slippers) that I use in the summer. I don’t expect them to last, but they are lightweight, have grips, and easy to store/clean/put on. They are expensive for what they are, even on sale.
[ntzjxat] (score 13, diepte 0) Throwing Uggs into consideration.  I love the Tasman & Tazz clogs.  I have pretty flat feet & can’t wear things like Birks etc that have a high arch support.  Uggs are super comfie without hurting my feet.  And they’re warm!
[nu020bd] (score 12, diepte 1) I love my glerups but they are not super supportive. I used to have vionic slippers that had a very comfortable footbed, but I think they no longer make them.
[ntzw8rf] (score 11, diepte 1) I completely agree, but with a caveat. Avoid the slippers with the lace bow on top. Mine constantly came undone and became a tripping hazard. I switched to the boot type slippers and haven't looked back. 

The laces are such a problem that LL Bean had an online tutorial on how to re-tie them. Instead of, you know, acknowledging it's a design flaw and fixing it properly.
[ntz0pfg] (score 6, diepte 0) Vionics are SUPER supportive and long-lasting. That’s what my podiatrist recommends. 

But they have great arch support, so won’t be a good option if she has flat feet.
[ntzizi9] (score 6, diepte 2) Arch support needs to match the arches in your feet. Or at least be close.

Shoes with strong arch support like Vionics can be incredibly painful for people with very flat feet.
[nu08hce] (score 6, diepte 1) Haflingers are great!
[ntzm9ez] (score 6, diepte 0) Normal crocs with some good wool socks. That combo works really well for me because my feet stay warm, but they don’t get sweaty. I’ve had the same pair of crocs for nearly 10 years since I just wear them inside. They don’t look the coolest but they work great. Don’t get the crocs with the built in wool stuff. Those get nasty and don’t last as long.
[nu1bgt9] (score 5, diepte 3) I agree that the support is not there for someone with baseline foot pain. I enjoy mine but would never buy for my mom.
[nu160j9] (score 5, diepte 1) Second! I wear my ugg slippers everyday and have for years. I replace the shearing lining when needed. They are great quality and very comfortable.
[nu0gcsw] (score 5, diepte 1) Agree with Haflinger! The cork is very supportive and they are warm and cute. I’d especially recommend those with a lighter colored sole as the darker sole made slight marks on my floors. Anyone else experience this? In the summer I wear a pair of Haflinger sandals for my house slippers.
[nu0f9pt] (score 4, diepte 4) [Here you go](https://www.llbean.com/llb/shop/72756?page=adults-shearling-insoles)!
[ntyz0wj] (score 4, diepte 0) Birkenstock Amsterdams. I've had mine since 2018 and they look like new. They are super warm too!
[nu07q6m] (score 4, diepte 1) Was literally RUNNING here to recommend Glerups too. I live in them during the winter. I never wear socks and they never stink because its wool. 10/10 recommend. Great BIFL purchase!
[nu1yxef] (score 4, diepte 2) I got some Vionic slippers when I had plantar fasciitis and they were terrific at lessening the pain.And they held up quite well.
[ntz9bqy] (score 4, diepte 0) To preface, I used to advocate for LL Bean Wicked Moc slippers and they did great over the years.  However, my most recent purchases in the past five years have not been backed by their warranty.  The material isn’t as good as it used to be and they wore out in a matter of months instead of years.  It’s too bad because I used to love LL Bean.

Aside from that, Minnesota makes some nice double deer known as Minnetonka slippers.  They’re wonderful but I learned over time that deer hide is quite soft and will wear out if worn daily in the home.   Don’t get me wrong, I love my Minnetonka slippers better than my broken down LL Bean Wicked Mocs.  

With all that said, I’ve switched up to Canadian made “Laurentian Chief” slippers that are double Moose Hide.  They’re high quality, thick leather and quite comfortable walking around on wood floors.  I’ve had these now for about a year.  They’re holding up exceptionally well.  They’re not cheap but sometimes when you want the best, it costs a bit more to get it.  https://www.thebrownbear.ca/
[nu1n0m6] (score 4, diepte 2) Third on the uggs. I’ve had mine for probably 8 years now and I’m wearing them as we speak on a cold day. 

Also, adding Stegman’s clogs as well. Own a pair of them and they are super supportive, but not quite as cozy.
[ntzohfx] (score 4, diepte 0) Taos, because I need separation from the cold floor and arch support.
[nu0ckf7] (score 3, diepte 3) Do you have a link to the sole replacement?
[ntyyw82] (score 3, diepte 0) https://www.softstarshoes.com/adult-roo-moccasin-smooth.html

Year round.
[nu10jg2] (score 3, diepte 1) I have the ones with the rubber bottoms and they are delightful!
[nu032wd] (score 3, diepte 1) I really like my Orthofeet slippers. Great suggestion.
[ntzcbj9] (score 3, diepte 0) My indoor slippers switch from Crocs and MUJI slippers. 

Shoes aren't BIFL. They do wear down. This comes up a lot on this sub. Birkenstock and Crocs dedicated for indoor use only come up a lot.
[ntzn87p] (score 3, diepte 1) My indoor year round slip ons are Hoka Recovery slides!
[nu0wpy5] (score 3, diepte 1) Came here to say Haflingers!
[nu0z4fe] (score 3, diepte 1) Echo Haflingers. They've got the cork sole that molds like Birkenstocks, so they have good support. I would recommend the light colored rubber sole for wear and slip resistance. I live in mine during the winter.
[nu1o287] (score 3, diepte 1) This should be higher up. +1
[nu0n7ie] (score 3, diepte 0) i love my kyrgies
[nu0u3jz] (score 2, diepte 5) Thank you! I had no idea! So glad to know this.
[nu03qxd] (score 2, diepte 1) I got the Daybreak ones last year and I love them. Very comfortable and they have a sturdier sole than other slippers I've tried so if I'm cooking or otherwise standing for a while my feet don't start to hurt from the lack of support.
[nu0fbr3] (score 2, diepte 1) I love the wicked goods but I put an insole in the bottom for arch support as they’re very flat
[nu2q6og] (score 2, diepte 1) I’ve had the same pair of LL Bean slippers since 2016. Even wore them to class all throughout college, and still just as comfy and in great shape almost 10 years later.
[ntzd6xo] (score 2, diepte 1) Yep. Birkenstock. The fuzzy ones are great. I’ve had an Arizona pair and clog pair that I rotate out summer and winter and they’re 8+ years old. Love them
[nu0cckq] (score 2, diepte 2) They are very comfortable. Cushion feels great, they are designed for recovery
[nu0z5c4] (score 2, diepte 1) Wife loves hers
[ntzgubg] (score 2, diepte 1) Can I ask why you're saying people with flat feet don't want/need arch support?
[nu3tl6d] (score 2, diepte 3) As someone with flat feet, absolutely. I do need support but I tried those flip flops that are known for having support and it killed me lol
[nu0p1xq] (score 2, diepte 2) My glerups are two years old and in great shape. Very warm. Absolutely no support and they hurt my feet.
[ntzpf7f] (score 2, diepte 1) Second the vionic recommendation. My MIL uses them and loves them.
[ntzkf4e] (score 2, diepte 0) For summertime, I'm really loving the OOFOS "Ooahh" recovery sandals.
[ntzklyp] (score 2, diepte 0) Teva ReEmber with an orthotic insole
[nu1bf62] (score 2, diepte 1) YES!! Or Stegmann tbh I love both the same ❤️
[nu2ez6h] (score 2, diepte 1) Haflingers are my year round house shoe! This is the only answer!
[nu00bsd] (score 2, diepte 1) Yes! I have horrifically cold feet and these combo is better than my (admittedly) long-lasting LLBean slippers.
[nu0u7uu] (score 2, diepte 1) Sigh. I love my crocs with wool socks but my cat ate them :( currently looking for a replacement option (not the cat)
[ntznwb6] (score 2, diepte 0) The Bombas Gripper Slippers are comfy and warm but look awful within a few wears.  They pill easily.  The Bombas Saturday Slippers seem to look good year two so far - my son wears them constantly.
[ntzraq3] (score 2, diepte 0) Glerups work in summer or winter
[nu08ak7] (score 2, diepte 0) Stegmann
[nu0b3z7] (score 2, diepte 0) I have UGG slipper. Easily the BEST slippers I’ve ever owned. I stumbled into a used pair passed on to me and they lasted 3 years. Technically they were about a half size to small but they’d stretch out enough between washes. They’re still kicking around and I use them when I travel. About 4 years ago I bought a brand new pair and they’re still in mint condition. Regularly I wear them indoor outdoor in nice weather and machine wash them monthly or as needed. I can’t say enough how much I love them and they were worth the cost.
[nu0be4a] (score 2, diepte 0) Birkenstocks
[nu0ma3e] (score 2, diepte 0) Haflingers. Vermonter here and I wear them all the time when at home. Warm, comfy, arch support, easy to just step into but they stay on when sized properly. I like that I can step outside in the rubber soles in snow or rain and am not getting my feet wet.
[nu0w85b] (score 2, diepte 1) I second Kyrgies!
[nuafd4x] (score 2, diepte 2) Your comment might change my life. Thank you
[nu0wl9g] (score 2, diepte 0) Lined crocs. Nothing more comfy.
[nusq760] (score 1, diepte 2) Do you need to wear socks with them at all? Trying to get my wife a pair for Christmas because her feet are always cold but there’s no chance she’ll wear socks lol.
[nusu83d] (score 1, diepte 3) No! They’re super cozy. I never wear socks with them, and I DO wear socks at all other times. They’re warmer than socks imo.
[ntzv9qa] (score 1, diepte 1) Agreed. They are very comfortable for the first 5 or 6 years and warm, too. They come in cute patterns.
[nu1tlhc] (score 1, diepte 3) Ah! Thank you for this!
  I have (now) two pair of moose leather slippers!
  My first pair are about 6 years old, still in great shape aside from the nude insole.

  These are GREAT slippers - they last forever, are quite warm, and can go outside.
[nu3flcw] (score 1, diepte 1) I love my LL Bean slippers. I have the Wicked Good Slipper, Venetian style.
[ntzr1j4] (score 1, diepte 1) Terrible for anyone with foot pain.
[ntzu3z3] (score 1, diepte 2) I missed the foot pain comment. Oops!
[nu021qp] (score 1, diepte 1) Another vote for Birkenstock! My last Zermatt pair lasted probably 5 years and are only being replaced because I made some mistakes in caring for them (walking over cleaning supplies so the chemicals degraded the grippy costing on the bottom making them sticky) early on. Also if she doesn't make the same mistake, you can but new footbeds to replace instead of doing the whole thing!

Also depending on climate and personal temp regulation I think they could be good for year round
[nu0xbef] (score 1, diepte 1) Another vote for fuzzy Birkenstock for indoor shoes. I have foot pain and need to wear supportive shoes and my Zermatt Premium with the actual Birkenstock footbed is a lifesaver on hard floors. They are heavy so if your mom isn’t familiar with Birks it might be too heavy for her and not comfortable. But from someone with arthritis they really help me walk.
[nu14j07] (score 1, diepte 1) I have a pair of fleece lined Boston clogs that won't quit after 3 years of constant wear, can't recommend enough!
[nu04fv6] (score 1, diepte 1) Another vote for oofos. Amazing for any sort of foot pain and way warmer than I expected!!
[nu0bdgw] (score 1, diepte 1 OP) Haven’t heard of that one, I’ll look it up. How’s the cushioning and comfort on those?
[nu0p6rk] (score 1, diepte 2) I also have pain while walking barefoot and love my oofos. I also saw some Hokas the other day that looked comfy and you may have a better chance of getting on sale.
[nu2dyyq] (score 1, diepte 2) I'm going to be the negative vibe here. While my Oofos feel great for about 30 minutes especially after a run, they hurt my feet if I wear them longer. I absolutely don't want to wear them all day long. And I don't have unusual feet, not wide, not flat, no foot pain, I'm not overweight or anything, I just find Oofos uncomfortable after a while. I am currently wearing Teva Quilted ReEmber Slip-Ons with aftermarket wool sheepskin insoles from Amazon and they are super comfortable all day and warm my feet wonderfully.
[nu98jgu] (score 1, diepte 2) They are effectively zero drop with a felt pad. I wear barefoot shoes so, my comfort choices are certainly suspect.
[nu0azja] (score 1, diepte 1 OP) How’s the cushioning and comfort on these?
[nu0cbpn] (score 1, diepte 2) They mould to your feet and are very comfortable. They're also wool and run a touch warm, but since they're wool, they release the sweat and never stink. 

I will add that finding the right size took ordering three pairs and sending them back. A half size too big and they're flopping off, though, your foot bed imprint is permanent in about a week.
[nu986yv] (score 1, diepte 2) It’s a wool felt that conforms to your footbed over leather. I mostly always wear socks but I might be uptight like that. Lastly, I like barefoot shoes, these are not those but they end up effectively zero drop but padded reasonably nicely. I can stand up cooking in them for an hour which nears my limit for that in any footwear. (My days of cooking professionally are decades behind me)
[o3tv6n4] (score 1, diepte 3) Would you mind to share the model/type you got? I’d love to buy one pair for the same purpose also!
(84 reacties met lagere score weggelaten)

