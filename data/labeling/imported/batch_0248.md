# Label-batch batch_0248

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
Schrijf het resultaat naar `batch_0248.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 165hrcb, 191m6jc, uzv9y4, xx9cxl).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 165hrcb ===
SUBREDDIT: r/CampingandHiking
DATUM: 2023-08-30  SCORE: 4  REACTIES: 46
TITEL: Hiking shoes/boots for severe foot pain?
POST (source_id=post):
For context, I'm unable to walk barefoot around the house without foot pain (all over foot pain, not concentrated in any one area). I have to wear Birkenstocks instead. I've also had success walking around urban settings all day with On brand running shoes. I was considering their hiking boots but have read that they fall apart rather quickly.

I'm wondering if you can recommend a shoe/boot for me. I have a relatively high arch and ankles that tend to roll inward, if that helps.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jydygrc] (score 12, diepte 0) If you can't walk barefoot around the house, I recommend talking to a professional about it.  That sounds like a medical issue.

Unless you mean there's lego all over the floor or something.
[jye9k01] (score 6, diepte 2) Yeah plantar fasciitis is one of the first connective tissue problems I had that I couldn’t blame on injury or anything else. Then put 2+2 together… the Achilles tendinitis, golfers elbow, tmj, sacroilitis, it was all different body parts but the same problem.

It took a good bit of deliberate effort with some pain for me to get to where i am happy barefoot at home, I am always in barefoot style shoes… my feet had to get a lot stronger.

If you want hiking shoes or boots with arch support you’re going to have to try some on. In store.

In the mean time just hit the trails in whatever sneakers or sandals you have and like wearing. Choose shorter trails with more consistent or smooth terrain. Lots of people wear sneaks on the trail and are fine - I started in sneaks and come winter switched to random work boots. My feet and body got stronger without fancy footwear. I do suggest getting hiking poles though, it will prevent some falls and pains probably.
[jye0m2z] (score 3, diepte 1 OP) I'm recovering from long-term chronic illness/inactivity and have some connective tissue stuff going on, my foot pain is related to that. Docs have been notified!
[jyekphn] (score 3, diepte 3 OP) Thank you so much for all this great advice! Adding it to my notes.
[jyf73xo] (score 3, diepte 2) Check out HOKAS I’ve heard good things from people in similar situations!

You can go to REI store and try on the different models with various levels of cushioning. And they can help you find something that might be better for you in case those don’t work out! Good luck 👍
[jygihvm] (score 3, diepte 3 OP) Thank you for the recommendation :)
[jye0pxi] (score 2, diepte 1 OP) Thanks so much for this recommendation, I'll look into the Keens.
[jye7rdu] (score 2, diepte 2) I second Keens but I use Dr. Scholls heavy duty or plantar fasciitis insoles.
[jyekui7] (score 2, diepte 3 OP) Thanks for the rec, will check them out!
[jye48z8] (score 2, diepte 0) I have the same issue, I have to wear house shoes all the time or else I have horrible foot pain. 

Years of experimenting has unfortunately made me realize that comfort trumps durability.  I found the perfect inserts and I can hike now without foot pain… unless hiking extreme distance. 

My suggestion to you is find what is comfortable. Don’t worry if they break down faster and need to be replaced sooner. Nothing is worse than being in pain.
[jyexhxl] (score 2, diepte 0) I wear Birks at home most of the time too. I have to take breaks or my knees start bothering me. Like someone else below I have plantar fascitis on and off. Stretches, and a night brace at times, keep it at bay. The boots that work for me are Altras with a Sole insert with a met pad. Altras have a zero drop. You might go to somewhere like REI and try on a bunch of boots including Altras. They are quite helpful in assisting with selecting the best boot for your foot.
[jyezwf8] (score 2, diepte 1 OP) Yeah, I'm in a rural-ish area, but I'm starting to realize I'm going to have to find the nearest REI-type store and go try a bunch of shoes on. Thanks so much for the recs, I'll keep them in mind when I'm shopping.
[jyg7zvt] (score 2, diepte 0) Merrell Jungle Moc

[https://www.merrell.com/US/en/jungle-moc-wide-width/077896707801.html?gclid=Cj0KCQjw0bunBhD9ARIsAAZl0E3q-lEJIf8qPdzopoLQym0ExmcKeM0NzTyaMkFCXwyk2py2PKgjFAEaAodFEALw\_wcB&gclsrc=aw.ds](https://www.merrell.com/US/en/jungle-moc-wide-width/077896707801.html?gclid=Cj0KCQjw0bunBhD9ARIsAAZl0E3q-lEJIf8qPdzopoLQym0ExmcKeM0NzTyaMkFCXwyk2py2PKgjFAEaAodFEALw_wcB&gclsrc=aw.ds)

Superfeet - High arch  ALL-PURPOSE HIGH IMPACT SUPPORT

https://www.superfeet.com/en-us/all-purpose-high-impact-support?gad=1&gclid=Cj0KCQjw0bunBhD9ARIsAAZl0E0mRwZKmN7cK7reEZt8LLfS3KdKm0eTrNPPxBOT0EMgev8UFI0L9tsaAudYEALw\_wcB
[jydy8qu] (score 1, diepte 0) Off the bat, I'd recommend B or B/C rated European hiking boots for your use by brands such as Meindl, Hanwag and Lowa.

I can do relatively short daytrips with trailrunners, longer daytrips with low, light hiking shoes, but when it comes to rough terrain and a backpack with any significant weight, my feet thank me for B or B/C rated boots. They're not in fashion, but if you need them, they'll literally enable you to do trips you couldn't with flimsier footwear.
[jye0cdm] (score 1, diepte 1 OP) Thank you very much for this recommendation, I'll look into it.
[jye1clp] (score 1, diepte 2) Yeah, I feel like adding that for us with less than 100% perfect feet and ankles, heavier and sturdier boots are a bit like proper 4x4 vehicles: they enable us to go out there and do things, and the price (fuel consumption of a car / weight of a shoe or boot) ends up being worth it.
[jylfu3b] (score 1, diepte 4) Hey OP, I’ve battled PF as well as having broken two toes, ruptured my plantar plate (fuck you, Xero) and then tore the tissue connecting two of my toes. 

Severe footpain is something I’ve battled with for a while and had to make some serious changes Post-Op. 

My suggestions: get into ultralight. Every ounce on your back you’ll feel on your feet. These days I have an 8lbs summer base weight and can easily do 18-20 mile days over multiple days and be fine. 

Footwear: going zero drop and mid cushion, like Altra Lone Peaks, made a huge different as well. Pairing that with the most comfortable insoles I could find helps immensely. 

Heavy backpacking boots, and even boots in general, don’t allow your feet to spread naturally and end up inflicting a lot of damage on you over the long haul.
[l5om7ei] (score 1, diepte 5) For PF are you supposed to get high arch inserts/shoes or flat? Note I also have flat feet as seen on X-rays to check for pain.

My pain is when standing. Anything more than 2mins the bottoms of my feet start to ache, they can even feel burning after awhile.

I get some relief when I wear my Merrill hiking boots, but no relief with compression socks. I bought hokas bondis and they have not helped with long periods of standing at work.

Do you think this is PF? It doesn’t feel worse in the morning or after being sedentary, it increases with standing/activity.
[l5ommwv] (score 1, diepte 6) I’m not a podiatrist so I can’t diagnose your issue. I would suggest seeing one and hearing what they have to say. 

I have high arches so had custom fit insoles to support them. These same insoles were molded to how I put pressure on my feet.
[k146z4w] (score 1, diepte 3) You mean that PF was the source of all of your other problems ?
If so, what did you do to start feeling better ?
I'm battling sciatica since a year and a half and it started as foot pain and pain on the outside of the ankle.
I've seen several professionnals and am with my 5th physiotherapist. We still don't know for sure where the nerve is stuck, but it's probably in the hips (MRIs were done).

I still have pain in the left ankle, as well as in the hips and buttocks. And now my feet are Killing me since 2 weeks, this time all over the plantar area. I'm beginning to think maybe see a podiatrist, but I already see a physiatrist, it's had to know what else somebody can do to me if it's nerve related 🤔

In the meantime, if I can find suggestions for soft and confortable outsoles without arch support I'd be happy.
[k14vzo9] (score 1, diepte 4) No, the source of all my problems was a connective tissue disorder - hypermobile EDS or something like it. Right now I’m suffering from elbow pain - epicondilitis - and back/hip/knee - sacroilitis.

The plantar fascia like all fascia, ligaments, tendons, and skin, is made of connective tissue. So it was the first thing where I just woke up one day and it was inflamed and painful and it made me think Wtf did I do?! It can’t be just from overweight? So I added up the totally random elbow pain and jaw pain and everything else. It was all connective tissue pain that would show up out of seemingly nowhere.

I don’t have nerve pain but I wish you luck with yours.
[l5omcwa] (score 1, diepte 4) Any luck with this? I have spondy with back/leg pain and also daily foot pain
[l5om96c] (score 1, diepte 3) For PF are you supposed to get high arch inserts/shoes or flat? Note I also have flat feet as seen on X-rays to check for pain.

My pain is when standing. Anything more than 2mins the bottoms of my feet start to ache, they can even feel burning after awhile.

I get some relief when I wear my Merrill hiking boots, but no relief with compression socks. I bought hokas bondis and they have not helped with long periods of standing at work.

Do you think this is PF? If so what stretches/exercises or inserts do you recommend? It doesn’t feel worse in the morning or after being sedentary, it increases with standing/activity.
[l5omkdp] (score 1, diepte 4) If I were you on a budget I'd dedicate a good bit of time to finding good physical therapy videos and websites trying exercises and learning anatomy.

If I were you and I had a budget I'd visit a physical therapist.

Shoes treat the symptom  (pain) and do nothing to cure. PT does both.
[nhxl4d1] (score 1, diepte 3) This is kind of random and 2 years later, but since you mentioned connective tissue issues/connecting the dots, I thought I’d ask. Did you find out what kind of connective tissue problem, and if so (and you’re comfortable sharing), what is it? I’m in this thread looking for shoes for the same reason, lol.
[nhxmwjy] (score 1, diepte 4) just hypermobility, there’s no test for it. I don’t have the kind of EDS that gives heart problems or anything life-threatening so there’s no incentive to investigate further - not that there is a test that would confirm it anyway.

I was at one point diagnosed with fibromyalgia but that is a diagnosis of exclusion: “we excluded everything else so this is what’s left”. It is not helpful as there is no cure or treatment besides what you’d get for any random injury or pains.

Whether it’s fibromyagia or Hypermobile EDS the situation is the same as if I call it “a connective tissue disorder” or sometimes “a pain condition”. Shit hurt, shit hurts more if I move too much or not enough or in the wrong way.

I still wear barefoot style shoes, currently Lems. The plantar fasciitis comes and goes. There’s calf exercises that help it being a problem throughout the day (I got from a PT but there’s always the university of YouTube). If I did the PT stretches for all of my problem areas it’d be an hour a day and I’d need to rest for an hour afterwards 🫠 alternately I could just suffer.

I don’t hike so much anymore and I’m not sure why.
[lmascw7] (score 1, diepte 1) I cannot walk in my house (even though it has thick carpet) because of nerve problems in my feet. I have to wear foamies.
[lmb1tkf] (score 1, diepte 2) As I said a year ago, that sounds like a medical issue, talk to a professional.
[jydywke] (score 1, diepte 0) I love my Birks and the only hiking shoes I feel comfy in are Keens with the Vibram sole. 

I wear their sandals during the summer and their waterproof lowcut boots during the winter. 

I’ve tried several different brands, but my feet end up sore or I get shin splints.
[jyel59y] (score 1, diepte 1 OP) How did you find your inserts?

And yeah...not being pain trumps all else...

Thanks for being a voice of understanding, though I'm sorry you're also struggling with the same issue.
[jyetmke] (score 1, diepte 2) It was trial and error and also understanding what the issue really is. I don’t have high arches. And I don’t need a lot of support. Shoes like Birkenstocks, bedrocks, and chacos kill my feet. I need a lot of cushion. So I started touching all these inserts to feel the squishiest ones. 

I just sort of found out what shoes and inserts work best for me. Crocs, tevas, oofos… those sort of soft shoes. I also found that I have to keep 2 different pairs of shoes and rotate them at work (I’m a nurse) because my feet eventually adjust and gets use to it and pain starts again. So instead of buying a new pair, I just wear my other pair. 

For hiking, I am loving la sportiva nucleo (wide) boots, they don’t need inserts and Altra lone peaks trail runners, and danner boots. 

You should try merrell hiking shoes/boots they have a pretty high arch
[jyf0dzk] (score 1, diepte 3 OP) Thank you for all these recs! I'll keep them in mind. 

I'm glad you've found shoes that work for you. Being a nurse is hard enough without having to deal with foot pain.
[lmau0j0] (score 1, diepte 2) I did an 11-mile hike last week and would have paid just about anything to stop the foot pain. Seriously, if someone could of met me at the top and sold me a pair of hikers that would have been comfortable as I came down the mountain, I would have paid them the big bucks. Comfort trumps everything!
[jyeu8qy] (score 1, diepte 0) I like the barefoot style hiking boots from Xero. They really helped my feet!(plantar facciatis) Always in barefoot style shoes now. But if you can’t walk barefoot…?
[jyf00md] (score 1, diepte 1 OP) Yeah, barefoot type shoes aren't going to work for me at this point, but maybe later on. Thanks for the rec!
[jygignt] (score 1, diepte 1 OP) Thanks for the recs!
[l5omioo] (score 1, diepte 1) For PF are you supposed to get high arch inserts/shoes or flat? Note I also have flat feet as seen on X-rays to check for pain.

My pain is when standing. Anything more than 2mins the bottoms of my feet start to ache, they can even feel burning after awhile.

I get some relief when I wear my Merrell hiking boots, but no relief with compression socks. I bought hokas bondis and they have not helped with long periods of standing at work.

Do you think this is PF? It doesn’t feel worse in the morning or after being sedentary, it increases with standing/activity.
[jygnrno] (score 1, diepte 0) 50ish here. I've had injuries to both feet (including a crush injury to one foot) and have arthritis. I'm very happy with my Vasque boots. I've learned though that no matter the bootmaker, I need to account for the swell through the day. I wear a denser sock on the outside, then during a break a few hours in I go barefoot for the 30 mins and put just the inner sock back on. Then, when I settle into camp I have camp sandals or thongs for the couple hours before bed.
[jyhh9jl] (score 1, diepte 0) Where you carry your weight and where your pain is are going to have a Lot of impact on what boots feel comfortable for you. 

Best advice you'll get is to go to an REI and try a bunch of boots on. Talk to the salespeople about how they feel and what you need. 

Just guessing over the Internet isn't gonna be accurate considering the degree of sensitivity you have.
[jyhvmcy] (score 1, diepte 0) Recommend OOFOS for around the house. First thing regarding your footwear is a GOOD pair of comfortable socks, they are the first thing actually touching your body, depending on how stiff your shoes of choice are, I recommend more or less cushion in target areas like ankles and whatnot, after that consider where you are putting pressure under your foot, where you are placing your weight, do you have enough support with the insert that came with the shoes? If not, invest in something more supporting or more cushioned or a hybrid that targets problem areas. I tell my customers a lot that while some technology is put into shoes for comfort, unsurprisingly "comfort" isn't universal so there's some customization and additional purchases involved. I wish you luck and fell free to DM if you need further suggestions.
[jyi6rsg] (score 1, diepte 0) It ain't going to solve the root problem but to deal with immediate pain, get a cheap tens machine from Amazon or wherever. I found it very helpful for plantar fascitis and sciatic nerve pain relief.
[jylbdor] (score 1, diepte 0) I also have foot pain if I don't take care to walk in supported shoes or sandals. And I have mild neuropathy, bunions, and some bone spurs on the big toes. This all makes me prone to real pain in the wrong hiking boots. I just backpacked 4 days in a pair of La Sportivas and they were great. I had previously used Merrells, Vasque and Lowe - all very good boots - but without getting the results I wanted. BTW switching to HOKA Bondi's on MD recommendation for everyday walking also provided enough relief that I can forgo foot surgery, so I would check their hikers as well. I carry a pair of carbon fiber insoles for Morton's neuroma flare ups, but I didn't even need them on this trip, or with the HOKA's. Of course, your mileage may vary, but REI does let you return boots for a full refund. Good luck!
[jyrnlws] (score 1, diepte 0) I have knee pain and recommend Oboz hiking shoes/boots. Good instep, nice firm sole.

My sister and my boss both have tarsal tunnel syndrome. My boss loves Oofos and my sister loves Hoka. Not sure if either brand has hiking shoes/boots or what
[jz2gy66] (score 1, diepte 0) I have Ehler-Danlos Syndrome, so I've had to be insanely picky about most things, boots included. I've found that really supportive insoles combined with really rugged boots are best for me. I went through probably 30+ different boots before finding the ones that worked for me. It turns out that my feet really like Superfeet Trailblazer and Asolo. I wore Asolo Fugitives for a long time. Then, I had some of Asolo's TPS 535's for a while, but my feet decided they wanted to expand because of the EDS and several other health conditions. Those boots were fantastic up until that point. I ended up recently getting a pair of the TPS 520's to replace them, and they're hands-down my favorite boots ever. They still need some break-in, but the comfort has been great out of the box.

Good luck, and feel better.
[jz65dse] (score 1, diepte 0) Have you thought about insoles? I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and nearly immediately my foot pain went away (& back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[lk1uzut] (score 1, diepte 0) I have the same issue. In fact, at the moment I’m in an aircast because I can’t manage the strike impact. I am about to go on a 20 day hike. I’ve tried on about 20 or so pair of hiking boots. The clear winners are Hokas! I love La Sportivas but can no longer walk in them. So my choices for this trip are the Hoka Kaha 2, for my first line. My alternate will either be the Hoka Anacapa gtx or the Hoka Speedgoat 5 gtx mids. All are mids. All have great cushion- the speedgoats have the least but still work for some reason. Good luck!

=== THREAD 191m6jc ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2024-01-08  SCORE: 1  REACTIES: 46
TITEL: Seeking Advice: How to Prevent Foot Pain While Visiting Disney Parks?
POST (source_id=post):
I hope everyone is having a magical day! I have a concern that has been troubling me, and I thought this community might lend a helping hand. During my visit to the parks in May, I experienced an unexpected issue that left me in pain and limping throughout the day. I wanted to seek advice on how to avoid this on my upcoming trip in September.

On the first day of my visit, I was eagerly making my way to Guardians of the Galaxy - Mission: BREAKOUT! As I was fast walking to secure my virtual queue timeframe, I somehow pulled something at the bottom of my left foot. The pain was immediate and I could hardly walk without limping. It hurt whenever I put pressure on the bottom of my left foot, especially around the heel area.

Assuming that a good night's rest would solve the problem, I went to bed optimistic. Unfortunately, the pain persisted, and I found myself unable to walk properly the next day. Desperate for a solution, I opted to rent a wheelchair for my visit to Magic Kingdom and wrapped my foot to alleviate some of the discomfort. This seemed to help, but the pain would occasionally return throughout the week, forcing me to limp once again.

What perplexes me is that I've been a Disney veteran since the '90s and have never experienced this type of pain or injury from fast walking before. I even broke in my Skechers walking sandals prior to the trip and made sure to walk for an hour every day, for several months leading up to my visit. So, I'm at a loss as to what might be causing this.

With my September trip on the horizon, I'm feeling quite apprehensive about experiencing the same painful predicament. I would greatly appreciate any advice or tips you might have to help me avoid such foot pain during my next visit. Have any of you encountered a similar issue? Is there something I should be doing differently in terms of preventive measures?

Thank you in advance, and may all our Disney adventures be filled with joy and pain-free walks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kgwc37e] (score 49, diepte 0) Go to a running store and get fitted with good shoes, not sandals. Have you been to a podiatrist? The need for a wheelchair should encourage a Dr visit ASAP. 

Brooks shoes cured my plantar fasciitis issues and it only resurfaces when I wear flip flops for a few days at the beach. The store did give me several brand options after watching how I walked.
[kgwgddb] (score 27, diepte 0) This post feels like it was written by AI. Guardian mission breakout is in California. Magic Kingdom is in Florida.
[kgwcm40] (score 23, diepte 0) For preventing foot pain:

* GO TO A PODIATRIST
* Work on core strength
* Work on balancing strength
* Get your gait analyzed at a running store and get walking shoes that match that (usually either over- or under-pronation). That advice should line up with what your podiatrist said, but it's good to do both as your podiatrist might focus on specific pain rather than gait.

Any recommendations for specific shoes are pointless without knowing your gait, so take them with a grain of salt. You should rotate shoes though - find and buy the ones right for you and get two different options, or one sneaker and one ortho sandal.

Personally I overpronate and have weak balancing muscles, so I train pretty hard in advance of heavy hiking/walking vacations. The shoes I use are Chacos and Hoka Bondis, and Birks when I'm back at the resort. For hiking I use a standard hiking sneaker with Protalus insoles, but those will only work for me with a *very* firm sole.
[kgwmovt] (score 10, diepte 1) The constant use of sentence starter phrases and adverbs is a dead giveaway.
[kgwd8ry] (score 9, diepte 1) There is a Fit2Run in Disney Springs
[kgwp2za] (score 9, diepte 1) And I'm not sure why they'd need to quickly walk to the ride to "secure" their VQ time?
[kgwi0e9] (score 8, diepte 1) Good catch.
[kgwv9sv] (score 7, diepte 1) > Guardians of the Galaxy - Mission: BREAKOUT!

Also who writes it out like that?
[kgwiy6q] (score 6, diepte 1) I had to stop and check which sub I was in. You'd think a "Disney veteran" would know that he rode Cosmic Rewind and not Mission Breakout.
[kgwe6er] (score 5, diepte 0) In my opinion, the absolute best way to prevent/decrease foot and body pain is to “train” for your trip. Increase your daily walking and standing a couple months before your trip. Good shoes are always helpful as well as massaging your feet at the end of the day, but no shoes or massage is really going to help someone who goes from walking 2-5k steps a day to walking 15k+ steps in a day.
[kgwerpb] (score 5, diepte 0) Go to Dr. to determine what the cause may have been. During your next trip, be prepared to ice your feet, learn how to tape your feet, and get more supportive shoes.
[kgwvpo4] (score 4, diepte 0) So if you've been a veteran since the 90's, 30 years later your body is not the same as it was.   Go to a doctor.  Some aches and pains walking for miles is normal.  A sudden pain making you unable to walk is not.
[kgwhzd0] (score 3, diepte 1) Adding to the tennis ball point, there are balls specifically textured for this. I run quite a bit, so I use a $10 one, but a tennis ball can definitely get the job done.
[kgwchtf] (score 3, diepte 1) I love running in brooks ghosts 15s, and switch them off and on at the parks with a nice pair of sketchers go walk 6's.  The switching every day helps quite a bit.
[kgwt945] (score 3, diepte 1) I’ve seen some people who are only used to WDW (usually from FL, the east coast, south, etc.) call Disneyland “Magic Kingdom” so that’s not totally out of the ordinary.
[kgwmp54] (score 3, diepte 0) Get some orthotics
[kgwbsw7] (score 2, diepte 0) I bring at least two pairs of shoes to switch out. Being a tennis ball to roll the bottom of your feet. Frozen water bottle for the same. Anti inflammatory meds before bed. Compression socks could help too.
[kgwi38m] (score 2, diepte 2) The textured ones are better. Just be aware for the uninitiated they can hurt a little better.
[kgwj6ys] (score 2, diepte 1) Use a lacrosse ball. Game changer. I have one in my nightstand and one in my suitcase.
[kgwct30] (score 2, diepte 0) Two pairs of good sneakers. Highly recommend Brooks with or without a Dr. Scholl’s insert.
[kgwfpdf] (score 2, diepte 0) Applying Moleskin in the morning before going to the park is great to prevent blisters as well
[kgwgbuz] (score 2, diepte 0) Whatever you do, make sure you break in your shoes! Bought new shows for a 2019 that I didn't have a chance to break in. I was in severe pain after the first day!
[kgwbfwi] (score 1, diepte 0) Brand new crocs are the only shoes I can wear without my arches being in severe pain by the end of the day.
[kgwhkbn] (score 1, diepte 1) Definitely. I have high arches and supinate. And have wide, fat feet. For me New Balance is the way to go.
[kgwkqdx] (score 1, diepte 1) 2 pairs of good shoes and rotate the sneakers each day.
[kgwcw3r] (score 1, diepte 0) We use insoles in our tennies and switched between those, birkenstocks, and chacos. I have very very high arches and my husband has flatter feet. Over 5 days in the parks we did not experience any foot pain. It does sound like you pulled a muscle or something though. Overall fitness is going to make a difference with that kind of injury. I'd focus on workouts that are geared toward functional fitness- squats, lunges, balance exercises, for example.
[kgwcwxy] (score 1, diepte 0) I severely sprained my ankle 2 weeks before Disney. I wore compression socks that covered up above my ankle, took 2 pairs of sneakers, a compression sleeve for nighttime and a lacrosse ball for massaging. 

I didn’t have to wear my boot so I was scared about how bad it would be. I truly didn’t have many issues and I think it was the compression socks and ibuprofen. They definitely saved my vacation!
[kgwdfo0] (score 1, diepte 0) Have you seen a doctor?

You need excellent sturdy footwear. Birkenstocks are a good choice.
[kgwqs3s] (score 1, diepte 1) This. 

People tend to forget that feet have muscles as well. Walking barefoot is a great way to strengthen them prior to your trip.
[kgwfrj7] (score 1, diepte 0) I can recommend sketchers with the thick memory foam. I bought some slip on ones before my last visit and they were awesome.  My feet were tired at the end of the day but not hurting.  I had been having intermittent foot pain before going to WDW.  I had even bought some aspercream to apply as needed.  Never needed it the new shoes helped immensely.
[kgwqbju] (score 1, diepte 2) Not to mention they would have let her on at 8:59 pm even if her VQ window started at 9am. No need to rush to GotG: Cosmic Rewind.
[kgwk7n9] (score 1, diepte 0) > I even broke in my Skechers walking sandals prior to the trip and made sure to walk for an hour every day, for several months leading up to my visit. So, I'm at a loss as to what might be causing this.

Most injuries “come out of no where” but have been brewing for some time. While your shoes may feel comfortable, they don’t sound particularly supportive and good for the anatomy of your foot. So this attempt to condition in improper footwear made your injury only a matter of time.

The fact is that it could be a number of things. But sketcher sandals sound like they are not a good option for lots of walking, and even though you didn’t notice until your injury, your body noticed long before. It could have been compensating for a lack of support somewhere and overtime you just couldn’t compensate anymore without injury.
[kgwlqop] (score 1, diepte 0) Usually after 4 or 5 hours at the parks my feet will start killing me. Usually I will sit down for a bit, take couple of Tylenol, and my feet feel a lot better to be able to go another 4 or 5 hours.
[kgwlzng] (score 1, diepte 0) If this is a one-off thing and you’re feeling better now, invest in comfortable shoes. Good quality shoes with decent support for the arch of your foot and all that jazz can be pricey, but they’re worth it. (And could probably save you more in doctor’s visits if you sprain something.)

As an AP who goes to the parks regularly, I’ve used BZees shoes for most of my park visits. They’re so much more comfy than even the special walking shoes I tried from places like LL Bean and Sketchers. And they’re machine washable in case I spill something/they get all muddy.
[kgwmua6] (score 1, diepte 0) Hokas are a very sturdy shoe with great cushioning
[kgwoaj9] (score 1, diepte 0) I developed plantar fasciitis for almost 2 years after doing something similar. I cured it over the span of a month by icing the affected area on my foot 3 times a day and doing stretches!
[kgwonfn] (score 1, diepte 0) I have two answers. 
My wife has planter issues. She wraps with KT tape around and under her feet. It works really well for her. Last visit she forgot one day and was so sore by the end of the day she could hardly walk. Next day she wrapped and was fine
I have wide feet and most shoes compress my toes and I get blisters. I used friction tape and wrapped the areas to prevent. This last visit I bought wide toe box zero drop shoes. I had no toe blisters but the zero drop made my feet sore but was fine after a nights rest.
[kgwpjvu] (score 1, diepte 0) I wore a pair of broken-in Hokas and had no foot pain.
[kgwtuv5] (score 1, diepte 0) I love Brooks sneakers. I recommend: 1) good sneakers, pref bring a back up pair and alternate them; 2) crew cut socks- protects the back of the heel better than a crew or no show sock; 3) if you’re prone to blisters I highly recommend getting a roll of moleskin to tape your feet up; 4A) for your specific concern I’d also consider bringing a tennis ball and massage your foot over it before and after the park. 4B) Also, put your upper foot against a wall at an angle and lean forward and that can also help stretch your arch and calves.
[kgwx2zr] (score 1, diepte 0) From your little description it sounds like an issue with your plantar muscle. The three main things are, get fitted for good walking shoes at a reputable shoe store, probably need something with arch support like built in inserts, and definitely get a professional opinion by a podiatrist.
[kgwx7iv] (score 1, diepte 0) That’s the neat part about Disney: you can’t! 

You can manage it, but it’s gonna happen. Ibuprofen and good shoes keep me going, but it still is some pain. I don’t think the walking does it. It’s the standing still in line. That kills my feet like no other.
[kgwyrwu] (score 1, diepte 0) What did the doctor say was wrong when you received medical attention?
[kgwz9gy] (score 1, diepte 0) what i did apart from making sure to do a lot of walking ahead of time is to make sure to bring two types of shoes with me: a good pair of runners (i swear by merrell) and a decent pair of sandals (NOT flipflops!).    the idea is that the different types wear on different parts of the foot so if you're starting to get blisters it will alleviate that somewhat.
[kgwzmfm] (score 1, diepte 0) On clouds
[kgwzsen] (score 1, diepte 0) Do stretches before you get there.
[kgx0itz] (score 1, diepte 0) My first recommendation would be to have your feet examined to determine if you have plantar fasciitis or something similar. Ironically I had bought sketchers walking sandals once specifically for Disney, broke them in two months prior, and still was crying in foot pain! 

Second is to invest in proper shoes (from a running store ideally), good soles for shoes you already have, and arch support. I have a pair of soles specific for plantar fasciitis that I pop into my favorite park shoes and I am pretty good to go. 

Third, aftercare!  As soon as I'm done for the day and back in my hotel room I elevate my feet with a pillow and ice my arches. After that I slip on a pair of copper arch relief compression bands, take tylenol for lingering pain, and sleep with my feet on the pillow. 

If I have a tub in the room I might soak my feet in warm water but for the most part icing and elevating does the trick. Like others mentioned here, a tennis ball or even a frozen water bottle would also be a great thing to have so you can roll your foot on it. 

Finally- know your limits and take breaks. Sometimes my foot is still sore after all the prep and aftercare so on those days I take it slower. I might make sure to prop my foot up on a bench midway through the day or take care to sit and have a snack more than usual.

=== THREAD uzv9y4 ===
SUBREDDIT: r/pregnant
DATUM: 2022-05-28  SCORE: 9  REACTIES: 46
TITEL: what are the most comfortable shoes during the third trimester?
POST (source_id=post):
I'm at 36 weeks with my first (and we plan on more), and while I'm not super swollen, none of my pre-pregnancy shoes are comfortable for standing and walking in without making my feet hurt. Even for short distances. As far as brands and stuff go, what were the most comfortable shoes to wear?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iacnjdy] (score 15, diepte 0) I live in my Birkenstocks also, super grateful the weather turned nice just as I started struggling with getting shoes on and swelling.
[iacnbt3] (score 13, diepte 0) I personally caved and purchased a pair of Crocs a size larger than what I would normally wear due to how badly my feet swelled up at 36 weeks. I could have gone up another size, but they're so comfortable and at this point, I'm going with comfort over fashion 🤣
[iacsqd0] (score 8, diepte 0) I hated crocs. I thought they were the dumbest ugliest shoes ever. And then my boyfriend bought me a pair when I was pregnant and let me tell you something. GET YOURSELF A PAIR!!! So comfortable and just slip em on. I was all belly and putting laced shoes on was an Olympic sport. And crocs, just pop em on and you’re done
[iacohz0] (score 7, diepte 0) Tevas. Sooo comfy BUT they have Velcro straps, so if you can’t reach your feet, it may be an issue. I’m “blessed” with short limbs so I can still Velcro them myself.
[iact3hn] (score 7, diepte 0) I’m 30 weeks but I’ve basically only work Birkenstocks all year. Birkenstocks with socks in winter. I have three pairs: brown, black, and gold/white for my wedding reception next weekend lol. I have a pair of flip flops for pedicures and a pair of dress shoes for concerts (I’m a singer) and that’s it.
[iacvh3g] (score 6, diepte 1) I’m such a slut for my crocs now lol they’re so easy to put on and so comfortable. I was in L&D for a few days due to high blood pressure and I’m so glad I had crocs
[iad629k] (score 5, diepte 1) I agree with the oversized Crocs!! It's all i wear right now.
[iadar7o] (score 5, diepte 1) I also live in birks! I wore them every day until my feet got suuuper swollen. I now wear a pair of sketcher birk knock-offs that have a very soft sole and a pair of Crocs.
[iad6lu3] (score 5, diepte 0) Crocs and birks for sure
[iadbaha] (score 4, diepte 0) I’m 35 weeks so in the same boat - I LOVE my Kiziks! Never posted before, just to put in perspective how much I love them lol. No bending over (the best part), machine washable just like allbirds, and fairly stylish as far as casual sneakers go. Order a half size up as they run small.
[iacmegb] (score 3, diepte 0) I’ve been living in my Nike slides and Birkenstocks, if I need non sandal shoes I’ll wear my Brooks (but my husband has to tie them for me 🤣)
[iacnfrs] (score 3, diepte 0) None or.... super comfy Nikes that are slightly too big. 
My feet got worse after pregnancy and I was happy to have them!
[iacr3gw] (score 3, diepte 1) I live in mine. Honestly I can’t wear anything else
[iad8y5h] (score 3, diepte 0) I’ve been living in the DSG molded slides from Dicks. They are the ugliest ever but like walking on clouds and they’re on sale for $18 something. 

https://www.dickssportinggoods.com/p/dsg-womens-molded-slides-22qyfwwdsgsldblkxope/22qyfwwdsgsldblkxope?sku=22970970
[iadcwap] (score 3, diepte 0) Teacher here - lover of hideous and comfortable shoes. Birkenstocks, or a cheaper dupe if that's not feasible. I know they're  expensive. I have worn mine every day since the snow stopped flying. You can adjust the straps when your feet swell easily with the Arizona slide, and they offer really great support. Not the prettiest shoe, but I think the support has helped keep my arch from falling more.
[iadgapr] (score 2, diepte 0) Tevas sandals
[iadj06r] (score 2, diepte 0) Slip on Vans for the win!
[iadjbkr] (score 2, diepte 0) I swear by Teva sandals
[iadmbzg] (score 2, diepte 0) Double thick Rainbow flip flops. ❤️
[iacm7z2] (score 1, diepte 0) Welcome to /r/pregnant! This is a space for everyone. We are pro-choice, pro-LGBTQIA, pro-science, proudly feminist and believe that Black Lives Matter. Wear your masks, wash your hands, and be excellent to each other. Anti-choice activists, intactivists, anti-vaxxers, homophobes, transphobes, racists, sexists, etc. are not welcome here.

If you'd like to join a private sub for your due date month, [click here](https://www.reddit.com/r/pregnant/comments/tu8bmk/click_here_to_request_access_to_your_private_due/).

The journalists at ProPublica need your help!  After receiving a tip, ProPublica started investigating prenatal genetic testing. They're collecting stories from people who've had NIPT screenings, and/or work in maternal health. If this is you, please fill out their brief questionnaire! https://www.propublica.org/getinvolved/have-you-had-an-experience-with-prenatal-genetic-testing-wed-like-to-hear-about-it-and-see-the-bill. Questions? Email anna.clark@propublica.org 


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/pregnant) if you have any questions or concerns.*
[iacq6gg] (score 1, diepte 1) I was gonna suggest crocs! So comfy and no bending over requires :D
[iaegfov] (score 1, diepte 1) Yes!! The target brand knock off crocs are a little more supportive which I really liked and run a little big. I love mine so much
[iaddiuq] (score 1, diepte 1) My airforces were my favourite
[iadmdpx] (score 1, diepte 1) I got Teva Universals a few weeks ago and they make my feet soooo happy. I take 2 mile walks to a park and back several times a week in them. 18 weeks, looking forward to wearing them with plenty of room all summer.
[iacxynv] (score 1, diepte 0) Tennis shoes in a half size to a size bigger for me
[iad4kaz] (score 1, diepte 0) I’m wearing my Nike slides right now
[iad4pgw] (score 1, diepte 0) I like my allbirds!
[iad5f0p] (score 1, diepte 0) I’ve been living in my sanuk yoga mat flip flops. Slides hurt because the tops of my feet are sensitive which is so weird.
[iad8q0y] (score 1, diepte 0) I’ve been living in my knockoff Birkenstocks since early April.
[iae9y5b] (score 1, diepte 1) Agree with this!! I have a knockoff pair of these I got from Amazon. Highly recommend! And I’ve surprisingly gotten a lot of compliments on them 😂
[iada18f] (score 1, diepte 0) I just got ugg slides best purchase ever so soft and comfy and good strap at heel
[iadl1q0] (score 1, diepte 1) Came here to say the same thing! I love that you can just step into them and the back part springs back up so you don’t have to bend down to pull it up. I have like 3 pairs of kiziks because I love them so much!
[iadrg66] (score 1, diepte 1) Glad to hear this! I've been eyeing them and they are marketing super heavily to me haha
[iadbezt] (score 1, diepte 0) Allbirds slipons! They’re great after baby is born too because you can slide them on while your hands are full
[iaddfqf] (score 1, diepte 0) I wear chacos at the end because they’re adjustable throughout the foot. Any super adjustable sandal will work.
[iadedy2] (score 1, diepte 0) I have Hoka sneakers! I’m a registered nurse and got my first pair a couple years ago for work, but they’re soooo cushiony and have great support, so they’ve been awesome for my sore feet and lower back
[iadgzwo] (score 1, diepte 0) Kiziks!!! I got so many ads for them but couldn't bring myself to spend the money, and then my husband bought them for me as my "first mother's day" gift! CANNOT recommend them enough! Also, he said you get 15% off your first order which is a bonus.
[iadh4yj] (score 1, diepte 0) Chacos. I have the classic sandals and also slip on shoes. So comfy all day on my feet or for longer walks
[iadlzfn] (score 1, diepte 0) I got yoga sandals off of Amazon for like 10 bucks. The sole is made from a yoga mat and the straps are cloth. Super duper comfortable. Biggest downside is that they are not slip on and last pregnancy I needed help to get them on by the end
[iadq9w6] (score 1, diepte 0) I lived in these https://www.anacondastores.com/footwear/womens-footwear/womens-sandals-thongs/keen-womens-whisper-sandals/BP90171088-black-magnet

I am in Australia though. Basically they are I guess hiking sandals. Slipped on easily, stretchy-I had very swollen feet and so comfortable to walk in. Stopped all pain I had in my feet and legs
[iads3os] (score 1, diepte 0) I haven’t found any shoes that help with my swollen painful feet, but wearing compression socks all day have made a world of difference! I’m on my feet for 10-hour shifts, often in tight-fitting muck boots, and wearing the compression socks has enabled me to comfortably wear all of my pre-pregnancy footwear. My feet started to swell right at 35 weeks and the few days I went without the socks were awful, I couldn’t wear my boots at all, or anything but my croc flip flops.
[iadv64f] (score 1, diepte 0) I bought a pair of yoko uno at TJ, which look exactly like Birks but for $30 - cork sole and leather sandal - so great deal in my mind 😉
[iadv6z6] (score 1, diepte 0) This is exactly why I prefer Tevas to slides! They’re so easy to walk in and you don’t have to worry about them falling or slipping off. I ditched my sneakers entirely and wear them for my daily walks.
[iae9zqk] (score 1, diepte 0) I know so many people have said Birkenstocks but I love mine. Specifically the Arizona EVAs. They are so comfy, supportive in the arch, there is no break in period, waterproof and half the price of other Birks.
[iaee8u5] (score 1, diepte 0) I’m 34 weeks and wore Birkenstocks up until about 2 weeks ago. But my feet are now swelling and hurting, so I just bought my first pair of Crocs. It feels like I am walking on cushions.
[iafdhvg] (score 1, diepte 0) I have a pair of those strecthy sketchers that you don't have to tie up. They are pretty great for walks, etc.

=== THREAD xx9cxl ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-10-06  SCORE: 2  REACTIES: 46
TITEL: Do I have to wear heels under my dress if it’s super long and my feet are covered?
POST (source_id=post):
I’m already very tall and honestly there’s a lot of grass down the aisle until I get to the paved area. I like to wear heels, but if my feet aren’t even seen I don’t see the point. What did you wear?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[irar2y7] (score 108, diepte 0) No one -has- to wear heels, ever.
[irar2t3] (score 26, diepte 0) I sure didn't. I wore cute, weddingy flats that no one ever saw.
[iras6vx] (score 15, diepte 0) I wore the Kate Spade wedding Keds and the only people who knew were the ones I showed my fun shoes to on purpose.
[irauvac] (score 13, diepte 1) This. Haven’t worn heels since before Covid. Don’t really plan on doing so for my wedding day. Team comfort over anything else
[iraud38] (score 8, diepte 1) I bought a pair of those for the rehearsal dinner, on full display, while under the dress I wore pink Suede Keds. They were perfect (and I'm not tall, but that's ok!).
[irav4z7] (score 7, diepte 0) I wore Birkenstocks all day except for walking down the aisle I wore cute blush coloured flats too appease my mother.
[irarbui] (score 6, diepte 0) You absolutely do not need to wear heels - lots of people don't. My wedding shoes were visible in like, maybe 2 photos (from dancing mostly). Sandals, fancier sneakers, even boots are all totally fine options. If you like how you look/feel in them, maybe consider a wedge or block heel that can handle grass?
[irauo8d] (score 4, diepte 2) I rewore mine with a short reddish dress to our post-wedding party in my wife’s hometown and they were a big hit!
[irauyqi] (score 4, diepte 0) Agree with everyone else - no one HAS to wear heels, even on your wedding day. One of my friends wore sparkly converse, another wore cute hot pink ballet flats. And honestly, I can't remember what the brides wore on their feet in most of the weddings I've been to.

Wear whatever makes you feel happy and comfortable.
[irav0r6] (score 3, diepte 0) Nah, I'll be wearing Vans. You can wear any shoes you want or none at all!
[irbpv2a] (score 3, diepte 1 OP) I know she wouldn’t ask me either but I know that she’d like as well. Lol
[irarss1] (score 2, diepte 0) I'm 5'11" and wore [burgundy Tieks](https://tieks.com/burgundy.html). I would highly recommend wearing something comfy like that - no need to risk a trip on the grass or even just tired feet on your wedding day!
[iraxx1c] (score 2, diepte 1) I wore these too, the silver ones!
[irati25] (score 2, diepte 0) I felt the same way.  I'm going to have two pair. One flat and one for just in case photographer wants something
[iraxsg5] (score 2, diepte 0) This is my plug for Birdies flats! I wore them on my wedding day and my feet felt incredible! They have some cute formal ones!
[irayqrk] (score 2, diepte 0) Wear whatever you want and are comfortable in. No one will see your shoes unless your dress is short. The only thing that matters is if you have the dress altered to wear heels and then switch to flats, because you will trip on the dress.
[irb16zs] (score 2, diepte 0) I’m wearing sparkly Kate spade keds
[irb1ipq] (score 2, diepte 0) My feet might be visible, and I'm wearing navy flats (or no shoes once I get tired of them).

We're doing a backyard wedding though, and everyone coming knows my hatred of having things on my feet.

(I wear shoes in public, I just don't like wearing shoes if I don't have to especially ones that aren't comfy)
[irb47r8] (score 2, diepte 0) I would have rather gone shoeless than wear heels 😂 Wear the damn flats if it feels better, that’s what I did and nobody noticed 😎
[irb4t3c] (score 2, diepte 0) I wore sparkly fun heels for my ceremony and then promptly changed into truly hideous, bedazzled platform flip flops so my dress would be the right length for both haha
[irb6btb] (score 2, diepte 0) I wore flats and don’t regret it for a minute!
[irba8dp] (score 2, diepte 0) I will be wearing white ballet flats (that nobody will see). I look forward to not having to have separate dancing shoes!
[irbcezn] (score 2, diepte 0) I’m also very tall, and while he would never dream of asking me not to wear heels, I know my fiancé would be happy to be visibly taller than me in our wedding photos (rather than the same height). So I’m wearing flats! I got mine from Bella Belle shoes!
[irbkgdi] (score 2, diepte 0) slip on vans are like my everyday shoe, so I bought a white pair I will wear to my wedding and them be able to wear them after!
[irb6ty6] (score 1, diepte 1 OP) Where did you find yours?
[irb7h2v] (score 1, diepte 2) https://smile.amazon.com/gp/product/B09BK6VQ5P/

Originally bought these but they didn't fit: https://smile.amazon.com/gp/product/B09VSD1TZW/
[irb7ecz] (score 1, diepte 1) This.

I have short wide feet that hate shoes. I almost never wear heels. I can count the number of times my fiance has seen me in heels on one hand - and he's a foot taller than me! 

The only reason I am even considering a modest pair of wedges is because I have worn them to like 4 or 5 weddings even with a sprained ankle and felt relatively comfy. 

I might still default to flats though.
[irarhzt] (score 1, diepte 0) No!
[ird59cc] (score 1, diepte 1) I just bought these for my wedding! Haha
[iratcnz] (score 1, diepte 0) Nope, I’m wearing glitter high top Converse!
[irb73co] (score 1, diepte 1 OP) This sounds like a plan!
[irbd122] (score 1, diepte 1) Vans here as well!!! I dare someone to convince me otherwise.
[iravcs6] (score 1, diepte 0) Nope! I wore customized converse! I can now wear them as everyday shoes and I didn't spend a ton of money on shoes only worn once!
[iravpul] (score 1, diepte 0) Wore flats for my wedding and it was an amazing decision. I was able to dance all night without gaveling any pain!
[irb7byy] (score 1, diepte 1 OP) That’s the thing! I don’t want to be in pain the entire ceremony. I was in a wedding where the heels were so uncomfortable that one of the bridesmaids kicked off her shoes during the ceremony. We all struggled trying to walk like our feet didn’t hurt.
[iravxcy] (score 1, diepte 0) I’ll be wearing these (or something similar depending on which dress I choose) [rhinestone flats](https://a.co/d/bN4csid)
[irazynw] (score 1, diepte 0) Comfortable is the name of the game! Heels, flats, tennis shoes, comfortable!
[irb1dnj] (score 1, diepte 0) Nope!  Only wore heels because I’m super short and wanted to be taller on the day(also increase resale possibilities). Since my feet were covered up I just picked the comfiest, tallest heels I already owned.
[irb7l7y] (score 1, diepte 1 OP) I thought about no shoes for grounding since our wedding is in a garden and I know that I’ll be anxious. The grass is brand new so I wouldn’t have to worry about bugs or anything.
[irb4tnu] (score 1, diepte 0) I’m short(er) and wore pink, flat, sandals under my ballgown. I had to walk down a big flight of uneven concrete stairs for my aisle so it made sense not to wear heels for safety reasons. No one will be the wiser.
[irb8ce4] (score 1, diepte 0) I have seen notably less brides wearing heels than not wearing heels. 

Ballerinas, sandals and sneakers are the way to go.
[irbafjt] (score 1, diepte 0) I sure didn’t. I had a million stairs to walk down as part of my aisle walk in a heavy dress, I wasn’t adding heels into the equation as well. I wore the tiniest baby wedges, they were comfortable the whole night.
[irbhsm2] (score 1, diepte 0) Wear whatever you want, but just make sure your dress is appropriately hemmed for those shoes. Bring them to your alterations appointments.

I wore heels (I'm short) but when I tried to change into flats for the after party, my dress was way too long!
[irbppdi] (score 1, diepte 0) No you don’t have to wear heels. I’m wearing Lane western snip-toe booties (white) . I’m getting married in the Eastern Sierra mountains.
[irdkfm2] (score 1, diepte 0) I wore Chacos (we’re hikers/climbers). Wear what you want!
[irk9zek] (score 1, diepte 0) I get so uncomfy in heels even after an hour so I knew it was a non starter. My mom said it would look weird not to wear heels, but I’m not doing it because comfort is more important to me and I doubt anyone will be able to see it anyway! I bought flats for the ceremony and am changing into Keds for the reception.

