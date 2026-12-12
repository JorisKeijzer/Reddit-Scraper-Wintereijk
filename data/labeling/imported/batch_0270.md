# Label-batch batch_0270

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
Schrijf het resultaat naar `batch_0270.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1hxj6fg, ltgv9v, n1hb95).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1hxj6fg ===
SUBREDDIT: r/hiking
DATUM: 2025-01-09  SCORE: 70  REACTIES: 58
TITEL: Best Insoles for Plantar Fasciitis?! What has helped you? 
POST (source_id=post):
I'm a weekend warrior hiker here in Colorado and I need something to put in my new Salomon hiking shoes. Any suggestions?! Anything to avoid?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m69pu33] (score 13, diepte 0) 90% of what helped my PF was stuff I did outside of special inserts. I did the stretches that you can find online as well as getting a pair of inside shoes with good foot shape (not slippers or hey dudes, real shoes), and then the other 10% may have been from the Dr scholl's inserts for pf. 

After six months or so of this stuff, I don’t even notice it. I also stopped wearing inside shoes, and I’m still good.
[m69s67v] (score 12, diepte 0) Game changer for me. It was a lacrosse ball.  Rolling the bottom of my feet and heels on it made all the difference. Tennis balls are too soft. Golf balls are too slick and slip away. Lacrosse balls the way to go.
[m6a52p5] (score 9, diepte 0) Custom orthotics. Go see a podiatrist.
[m6itx8h] (score 8, diepte 0) love
[m69njg6] (score 6, diepte 0) I need custom orthotics for shoes, however I got EMS boots (used to be an EMT) which work great as they are. Never had this with hiking boots or anything else. I even had the surgery but it didn't work (would not recommend).
[m6a90tw] (score 5, diepte 0) I did A LOT. Physical therapy, podiatrists, orthopedic surgeons... what helped the most was sleeping in night splints. Not comfortable at first, but makes a huge difference.
[mg4hseq] (score 5, diepte 0) I have started prescribing Stride Soles to my patients (i'm a DPT), and they have found more success with those insoles than the powersteps which I used to recommend. It's cheaper through a provider though.
[m69oclp] (score 4, diepte 0) i fixed my plantar fasciitis with body work (synergy rolfing is in denver). warning tho my feet got bigger so i had to get new hiking shoes lol
[m69p0jf] (score 3, diepte 2) They only make 5 sizes of insole A-E. Each of those sizes then is supposed to fit like a 3.5 size range! So if you wear a size 10 shoe you’re buying the same insole as someone who wears a size 13. There’s no way an arch support that fits a size 10 could possibly fit right for a size 13! They’re ok for making shoes more comfortable but they aren’t good for PF
I worked in comfort footwear for almost 20 years
[m6ajkhk] (score 3, diepte 1) This. Rest, stretching and foam rolling, rest. I have Sole cork inserts in all my shoes. I wear mainly trail runners in La Sportiva, Hoka, and New Balance. 

I had horrible swelling and PF after completing the Camino Portuguese. It took about 9 months to not have some ache at the end of a work day. Give yourself time. And I cannot stress enough that your feet need rest and recovery if you are having a flare. Shoes/inserts will not fix the problem. They are more for prevention.
[m69qi7z] (score 3, diepte 0) Fixing my plantar faciitis was a three prong approach. Arch support socks [https://feetures.com/](https://feetures.com/) are the only socks I wear. Unless I need special shoes (racket sports, biking) I wear highest cushion running shoes. Regular exercise such as yoga and weightlifting. The yoga and weightlifting are just 3 or 4 days a week usually just 20 or 30 minute sessions. Yoga for flexibility and weightlifting for strengthening small and large muscle groups.
[m69uenu] (score 3, diepte 0) I have recently purchased and really like these:

Superfeet Hike Cushion Insoles - Trim-to-Fit Flexible Arch Support Inserts for Hiking Boots and Shoes

The arch support is less rigid than most superfeet insoles.  I bought the size M 7.5-9 and didn't have to trim them to fit in my size 8 men's Keen boots.  I've also used Oboz inserts (you can purchase separately).  Oboz are pretty much the only boots where I haven't replaced the insoles right away,  I've had plantar fasciitis and other foot pain over the years, more so the older I get.

p.s. I'm a woman and switched to men's boots they work better for me, not sure if this helps.
[m69zxg2] (score 3, diepte 0) I use Birkenstock half soles (the hard blue ones).  I've tried custom-made insoles from the podiatrist, but these are the best for me by far.  I also used to use them back in the mid-90s when I worked in forestry in the mountains - I was walking 10-12 hours a day, five days a week (plus hikes on the weekends!), and once I got these in my boots, it was a game changer.

I also have Birkenstock slippers and sandals now that I use around the house for recovery (these days I get PF from running, and I do not have running insoles).
[m6aeo7o] (score 3, diepte 1) I did night splints too! It took about a month and then some physio to strengthen the muscles on the bottom of my feet and no more pf! It’s been years!
[m6cau8o] (score 3, diepte 1) Night splints are so good, you can really tell the difference in the morning.

I also recommend a slant board for calf stretches.  I keep mine in the kitchen and get a good stretch while I wait for things like the microwave or tea kettle or between stirring.
[m69k4gw] (score 2, diepte 0) It’s all about getting the correct fit under your arch. I personally have used Aetrex, Sole, and PowerStep. I am NOT a fan of SuperFeet for PF because they are too generically fit to be of real benefit
[m69k5z8] (score 2, diepte 0) I eventually settled on good feet insoles. Yes, they’re $300 for a couple pieces of plastic, and the place feels scammy. But the thing is - they work. I wear them in all my shoes now, not just when hiking. 

Plus, they’re still cheaper than full custom orthotics. Those will be in the $500 range. 

Note my $ figures are from a few years ago, might be more now.
[m69wicb] (score 2, diepte 0) Wide toe box shoes and Powerstep Pinnacle Plus insoles.
[m69ys5z] (score 2, diepte 0) Gel insoles, tape feet, slippers in the house. I did feet stretches in the am b4 I got outta bed.
[m6a7km0] (score 2, diepte 1) Only thing that fixed mine. I used a mail in kit and caught a sale. Insurance still covered it.
[m6ba4ix] (score 2, diepte 1) Have to second this. Your insurance may (partly) cover them.
[m6ap9ku] (score 2, diepte 0) Super feet
[m69kthp] (score 1, diepte 1 OP) what do you mean by too generically fit?
[m6csxl5] (score 1, diepte 1) physical therapy for me targeting the glute complex strength and balance
[m69rakg] (score 1, diepte 0) Believe it or not I fixed it with a Dr. Scholl’s insert. It took a couple weeks of wearing it and it’s totally gone. YMMV
[m69rbvy] (score 1, diepte 0) My podiatrist recommended Powerstep Pinnacle, and they definitely helped!
[m6ce51g] (score 1, diepte 1) Golf ball plus custom orthotics fixed it for me.  Mostly golf ball, I think.

Lacrosse ball woulda been even better for the reasons you state.
[m69xy7u] (score 1, diepte 1) Agree with the Oboz. I actually take them out to use in other shoes or boots.
[m69vt35] (score 1, diepte 0) the thickest most rediculous wool socks...

[https://www.fitssock.com/products/heavy-expedition-boot?variant=14981509383](https://www.fitssock.com/products/heavy-expedition-boot?variant=14981509383)

30 miles no problem even in boots :) feet fine the next day
[m6c64qt] (score 1, diepte 1) I second Birkenstock!
[m6a2syn] (score 1, diepte 0) I’ve had good luck with the Superfeet Hike Support insoles. They do well on their own for shorter hikes, but if I’m backpacking or doing a long day hike I tape my heels with KT tape for extra support. I also have a little cork ball I bring with so I can roll out my feet sometimes mid day and for sure at the end of the day. (Btw I found the cork ball at a pet store in the cat toys aisle for 99¢)
[m6a9xf7] (score 1, diepte 0) What helped me was picking up a washcloth with the toes on my afflicted foot, holding it, then letting it go, and repeating. I also rolled a tennis ball under the sole of my foot about 10 minutes a day. As weird and pointless as all of that sounds, within a few days, the pain went away. No insoles, doctors, surgeries, or injections
[m6aafwn] (score 1, diepte 0) Insoles. 

https://a.co/d/9VcGzBO

Stretch harness

https://a.co/d/eE1XQS2

Roller

https://a.co/d/ds4qfNx
[m6aaj4w] (score 1, diepte 0) Super feet green helped my pf immensely
[m6ab1vt] (score 1, diepte 0) I cut my own out of 1/4" metatarsal felt pads I get from the big river. And after reading the other posts, it now seems kinda janky, but I learned where to put them from a Podiatrist I used to smoke pot with. 

My new Merrells needed just a little bump in the front edge of my heel. So I cut them down a bit with an exacto knife, and you just adjust then a bit before peeling off the tape.
[m6ahjkf] (score 1, diepte 0) Consistent stretching with a yoga strap and rolling a pvc pipe back and forth under my foot solved it. I do think custom orthotics are ideal but not necessarily to address plantar fasciitis.
[m6csya1] (score 1, diepte 1) After you get the Superfeet, work on trigger points for plantar faciitis.
[m6atpf2] (score 1, diepte 0) Kinesio tape. It was a life saver.
[m6ayfam] (score 1, diepte 0) Steep downhill hikes on rocks helped my PF a lot.  I don't feel it for weeks after bashing my feet like this.  Sadly, it returns.
[m6az5a5] (score 1, diepte 0) The best thing for me were calf stretches in the morning after waking and just before bed. Been dealing with PF since 2018, and ive spent so much money on shoes and inserts and only had some relief. The stretches holy shit i can actually stand for periods on time with my preferred shoes
[m6b1yom] (score 1, diepte 0) Shoes with a really wide toe box and foot exercises.
[m6b4h1z] (score 1, diepte 0) Orthofeet helped me but I wasn't walking 15-20 miles a day with a backpack, on rocks.
[m6b52pr] (score 1, diepte 0) The thing that fixes me was wearing new balance running shoes for nearly two years. Doctor also told me to take ibuprofen daily to reduce the inflammation until I didn’t feel pain anymore. The shoes were not cute but this did work.
[m6be0yb] (score 1, diepte 0) Abeo brand "post" insoles! They're absolutely amazing.
[m6bmpdf] (score 1, diepte 0) TechWare Pro compression sleeves (ankle high) and ProFoot heel cups. I read that everyone with PF should have heel cups in every pair of shoes; I have them in all but one pair.
[m6bx5l3] (score 1, diepte 0) Get a golf ball and tennis ball. Roll your foot over the ball where you feel the PF pain a few times a day. That will help. I’d helped with mine. Other stretches found online will help too. I just buy the inserts you can find at your local grocery store or Walmart store.
[m6c0yj8] (score 1, diepte 0) I think my faves were walk hero on Amazon, also get a pair of oofos for anytime you would be barefoot. Deep stretching if calves as often as you can tolerate it.
[m6cd5rw] (score 1, diepte 0) The thing that helped me was every single morning before I got out of bed I’d lay flat on my back and stretch my feet and legs and especially pointing my toes towards my nose. Stretching every morning before you put pressure on your feet really makes all the difference. I did this for a couple of weeks and it started helping and by a couple of months I didn’t have any problems and even stopped doing every morning and it’s been years and I’m mostly pain free.
[m6e76t6] (score 1, diepte 0) Tape your foot while it’s still inflamed and rest.  Go see a PT - specific exercises.  SOLE inserts for me were a game changer.  Those custom mold to your feet.
[m6emue3] (score 1, diepte 0) I changed over from my beloved zero drop Alstons to a stacked heel trail runner.  Never happened again.

(Plus i did more daily calf stretches)
[m6eyqpl] (score 1, diepte 0) I like the CurRex insoles.
[m6f0vkh] (score 1, diepte 0) I like the super feet hike cushion, but when I had PF what helped was trying different shoes until I found a pair that didn’t cause it
[m6ggxsa] (score 1, diepte 0) Many good exercises mentioned here — make sure you are doing them!

Superfeet for most shoes, Footsouls (for your Converse Chuck Taylor AllStars), and some Spenco have worked for me. But the key is to try them for your feet. Go to REI or a good shoe store, where you can bring in your shoes and try insoles before you buy them.

But honestly I’ve gotten rid of most of my problems by:
1) Exercises daily
2) Finding the right shoes
3) Rotating shoes regularly
4) Discarding shoes regularly — the support from insoles and soles do wear out (and I’m not talking about holes)

My go to shoe are now Hoka trail runners. In the summar I wear them most everywhere — I usually have 2-3 pair active that I rotate between. But I do also have a mix of Altra, Salomon, La Sportiva, Oboz, Clark Unstructured, Converse All Stars, and a few others I use for certain situations. But any shoe I wear three or more times per week, for any length of time per day, is generally discarded after 1 year. 

In my case, after serious issues for a long time, and consulting with an orthopedic and a podiatrist, they both agreed I was simply wearing shoes either with no support, or past the life of the support from the insole & sole. I rarely have any issues any more.
[m6h5r8g] (score 1, diepte 0) Superfeet!!
[m6hp4xh] (score 1, diepte 0) Best thing for my PF was walking barefoot. I would walk the sidewalk in my neighborhood. Within a month I was pain free. Tried inserts, heel cups, lacrosse ball. Nothing helped until I started going barefoot around my neighborhood. Now I wear Altra shoes- wide and zero drop. Still pain free. Going barefoot was recommended by an athletic trainer I work with.
[m6i191n] (score 1, diepte 0) The cure for me was buying a slant board to stretch my calves. Got it from Amazon and I only have to stand in it a minute or two a day. 
But if you want something for shoes I would recommend buying a silicone heel cup that you can put in any shoes to reduce impact. My doctor recommended it.
[m6i1vtf] (score 1, diepte 0) Had it for a year. Nothing worked so I eventually dedicated myself to being able to control my toes on the bad foot by spreading them out and holding that position for as long as I could and that fixed it in about 10 days. (5 of those days was just making the mind muscle connection to even spread the toes.) Basically it’s just improve the mind to muscle connection and then use that to strengthen the muscles of the bad foot to fix the dysfunction
[m6i7ero] (score 1, diepte 0) I’ve had reoccurring bouts of plantar fasciitis.  I did the baseball foot roll under my desk at work.  I stretched and iced my foot. I finally got the arch supports from Good Feet.  They were expensive, but I used flex plan funds to cover them.  I put them in a pair of Merrell’s.  I wore them as often as possible.  They did alleviate my pain by basically hi-centering my foot under the arch, which put less weight on my heel.  When the issue was resolved, I moved the supports to my hiking boots and wore them when hiking or walking the dog.  Eventually, they started to flatten and Good Feet replaced them for free.  A lot of my flare ups are weight related, so now after Covid, the arch supports are living in my gym shoes for a while.
[m6i8v90] (score 1, diepte 0) Get the injection at the site. Not real pleasant, But i got immediate relief and been good since.
[m6jmudz] (score 1, diepte 1) Agree!! It’s been almost 2 weeks since I received my orthotics and I can honestly say they’ve exceeded my expectations 10 fold.  If they’re in my shoes (Skechers mostly), I experience no pain whatsoever.    
  
It’s not that they’ve healed me - because I still occasionally get acute sharp pain in my instep and across the top of my foot - when I’m barefoot in the house!  If they’re in my shoes and I’m wearing those shoes - I’ve been totally pain-free.
[m75ys7k] (score 1, diepte 0) Yesss!! I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[mcaj42p] (score 1, diepte 0) What worked for me was Stride Soles. It's a bit pricier than other options, but I really appreciated the deeper heel cup and lattice design for breathability. My powersteps were also somewhat helpful, they just didn't last terribly long. Good luck!
[mg55k5o] (score 1, diepte 0) Lot's of things to consider, but at the end of the day my road always led me back to Stride Soles... Good price, personalized attention from the Podiatrist, good policy.
[mpcphhy] (score 1, diepte 0) Well, usually OTC insoles like superfeet might just help. Otherwise, you may wanna try some custom insoles.  Nevertheless, I totally hear you how it feel when purchasing an insoles of $200-450! Thx to technology nowadays, there are some much more AFFORDABLE online custom insoles solution: sooley, sprinsole, around $70?, which allows you to scan feet via phones. AND it is refundable within 30 days. I have tried several of them and I would say the quality is as good as those from my doctors' since I guess the way manufacturing custom insoles are similar after all.
[n0u9y1v] (score 1, diepte 0) I used hiking boots for years and kept swapping generic brands like Superfeet or PowerStep none fully solved my plantar fasciitis until I tried FP Insoles. I used the Gamechangers Pro they’ve got heat-moldable 3D arch support and the Quantum Heel for deep heel protection. Their foot scan tool at fpinsoles.com instantly matched me. Game changer on long Colorado hikes!
[n0ufr7d] (score 1, diepte 1) That’s interesting I’ve been looking for something better than my Superfeet too. Never heard of FP before but the foot scan thing sounds pretty cool. Did you notice a difference right away?

=== THREAD ltgv9v ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2021-02-27  SCORE: 29  REACTIES: 57
TITEL: Carbon fiber plate shoes for wide feet
POST (source_id=post):
I'm a slower runner aiming for about a 3:30 marathon in mid April.  I'm interested in trying to race with some of the newer carbon fiber based shoes but I have fairly wide feet.  Currently I mainly train in Brooks Ravenna 11s and Hoka One Cliftons (both 2E wide).

I'm wondering if anyone with wide feet has recommendations for good shoes for race day.  I recently tried on a pair of the hoka one carbon x2 and they felt noticeably narrow.  I haven't gone for a long run with them yet, but even after just 30 minutes I was feeling some discomfort so I don't think they're going to work.

I have tried any of the nike shoes, but my understanding is that they tend to run narrow as well.  I couldn't find any carbon fiber shoes that actually let you specifically order them in a wide.

Any advice is greatly appreciated!

Edit: thank you all for the helpful replies!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[goz2cxk] (score 41, diepte 0) 3:30 isn’t a slow runner IMO!
[goy5xb8] (score 13, diepte 0) It isn’t intended as a racer but the New Balance TC is probably the most accommodating. It isn’t as light as the RC Elite, but it could still be used for racing. It has almost the same Fuelcell midsole foam and a carbon fiber plate. The main drawback is the weight.

It’s worth trying on a pair of Hyperion Elite 2s and Endorphin Speeds if you can. They’re wide enough for many people, but not as much.
[gozj2o2] (score 10, diepte 1) I came here to say this!
[goys1wt] (score 7, diepte 3) Yeah. I avoid higher drops because they make me feel like they force heelstriking and it drives me crazy.
[goyreld] (score 6, diepte 1) HOKA is known to run really narrow, so bit of a problem there to begin with. As far as the 8mm drop in the Speeds, if you let that put you off you're really missing out. I also prefer lower drops but I don't think the Speed could be more perfect.
[goyghiu] (score 5, diepte 1) +1 for the TCs. I run in mostly 2E width New Balance shoes (1080v10, Beacon v3). I went half a size up for the TCs and they’re wide enough that they don’t cause me any problems.

My Endorphin Speeds (also ordered half a size up) are coming in next Thursday, so hopefully they’re wide enough. Really looking forward to running in a lighter shoe for longer efforts.
[goynux5] (score 5, diepte 0) +1 for this question. I normally run in Hoka Arahis in 2E (which I love) but wanted to try something a bit faster. Ordered the Carbon X2s, and knew the minute I stepped into them that they wouldn’t work. Way too narrow. I was in pain after just half an hour of wearing them around the house.

I’ve also been looking at the Endorphin Speeds, but am a bit put off by the 8mm drop.

Would love for Hoka to put the Carbons out in a wide! The narrowness seems to be a common complaint.
[gp080oa] (score 5, diepte 3) I’ve heard rumors everyone that doesn’t have one is)
[goyan4s] (score 4, diepte 0) I generally run in wider shoes. I have a pair of Pegasus 36 4e, which are Nike's version of other brands 2e. I went up a half size in the Pegasus 37s, which seemed to fit ok (I've done 630km on them, so they must fit ok). Anyway, to cut to the chase, I got a pair of Vaporflys a half sized bigger and they fit ok. I also found the the Saucony Endorphin Speed seems to fit ok, so you might find the Endorphin Pro may fit as well. My son has a wide foot as well and both the Vaporfly and the Alphafly fit him, but a half size up. He has run several HMs and him 1st marathon in the Vaporfly and has had no problems with a half size bigger. He said they felt a little tight when he first tried them on, but they felt fine once he ran in them. I'm planning to run a sub-3:30 marathon in my Vaporflys in July.
[goyshf6] (score 4, diepte 5) I run in Speedgoats and Ricons. The arch in the Speedgoats gave me a problem so I went 2E, Rincons fit like a snug glove which I like. The Speeds fit like a dream for me. It's probably worth mentioning that I also have a bunion and a metatarsal protrusion on the lateral side of both feet, never a problem in the Speeds.
[goz50pp] (score 4, diepte 1) Disagree completely. Sauconys have a very narrow toe box.
[goyjff0] (score 3, diepte 0) I don’t think any of the carbon racers come in wide widths. 

Go to the website runningwarehouse for some research. Create a filter for wide width racers. That way you can narrow down your choices.
[goyry19] (score 3, diepte 2) Wow ok - maybe I’ll give them a try, thanks! Are you a midfoot striker?
[goys7ar] (score 3, diepte 4) Do you also run in Hokas? If so, how does the size compare?
[goysx4u] (score 3, diepte 6) Thanks so much. Gonna give the pros a try. (Speeds seem to be out of stock everywhere, maybe anticipating a new model.)
[goyuq4g] (score 3, diepte 1) I had the same issue with the Carbon X2, ended up exchanging them for one size bigger and the new pair fits perfectly - Hokas are known to be a bit tight but they’re also ducking awesome
[gp07st1] (score 3, diepte 2) I find them pretty comfortable. I switch between Altras and sauconys with pretty wide feet.  
I haven’t tried endorphin pro, but I’ve done marathons in the speed and the Kinvara (also 100s in the peregrine) and never had any feeling they were too tight

The other advantage of sauconys is you can pick up a pair of speeds cheaper than the pros and try those out first
[goz54v8] (score 3, diepte 1) Agree on topo and Altra but neither have a carbon plated racer. The Altra vanish is the closest there is but it is more of a traditional minimalist racing flat.
[gozswp6] (score 3, diepte 0) Adios Pro is pretty roomy in forefoot
[gp1kk41] (score 3, diepte 0) I have wide feet..  If you can stomach the price, the Nike Zoom alphafly next% was fine for me.  Now, when i say fine, I \*always\* have to make some modification on shoes. Often it's making a cutout on the toe to accommodate Morton's toe.   For the alphafly, i did end up making a small slit on the lateral side of my right foot for comfort.  But, yeah, if your baseline is 2E , they might be a problem, as "D" is standard on them.  And  the upper, while a bit stretchier than the earlier zoom versions, doesn't have too much give.   I realize this comment is becoming less and less helpful as i go,,,
[gp3ot0h] (score 3, diepte 0) There is talk that NB is releasing a wide carbon plated shoe in the spring, along with Altra. I am in the same position and going to keep running in my NB 1080 4E until those releases.
[goz4e9q] (score 2, diepte 1) +1 for the TC elite. It is the only carbon plated shoes I have found that allows my forefoot to splay out. I have some issues with a neuroma in my right foot and this is the only shoe I have found that keeps things at bay. As others have said it is a training companion to a super shoe but is definitely still quick/cushioned. In general just a great shoe.
[goznn0z] (score 2, diepte 2) Does the neuroma cause your foot to go numb?  I have the same problem with my left foot.  It usually goes numb after 3 miles and will stay that way until the 6th mile when the feeling slowly starts to return.  What shoes have you found to help with that?
[gozoz65] (score 2, diepte 3) It starts with numbness in the toes but as the nerve damage progresses it starts to feel like you have a constant pebble in your shoe. As it progresses further the pebble feeling starts to feel more like electricity moving through your forefoot and calluses form to protect the foot. It starts to become painful and it starts to swell. At this point it is usually painful when running AND walking around and is just generally miserable.

Only thing that seems to help is rolling it on a golf ball and very wide toe box shoes that let your foot splay out naturally. These shoes also tend to be low drop so watch your calves and Achilles.
[gr7xyux] (score 2, diepte 2) I got my regular size in the X2s. But they were so narrow, I really doubt going even a full size up would have made much of a difference.

**But** I've now bought the Endorphin Pros, and absolutely love them. They're a bit less stable than the Arahis I normally run in, but I guess that stands to reason because they're not a stability shoe. But they're a great alternative shoe for fast days. They cut a full 30 seconds off my per km pace.
[gr80183] (score 2, diepte 4) I went up a half size in the Saucony shoes. (It was actually because they didn't have the exact size I wanted in stock, but they ended up being perfect.)
[goyr9es] (score 2, diepte 0) Saucony Endorphin Pro. I had the Nike Vaporfly and the Pro is noticeably less narrow; they’re very comfortable. I don’t race with my orthotics in them, but I’ve tested the combination on a few runs and the orthotics fit comfortably. So I think they’d be a decent option to try.
[goz7xdj] (score 2, diepte 2) Not carbon fiber, but the topo zephyr has a plate .
[goz89g4] (score 2, diepte 3) It is intended for stability. It is not a speedy shoe
[gp0gtrr] (score 2, diepte 4) To be fair I haven’t heard anything about Converse testing a carbon all star.
[goyx2iq] (score 2, diepte 0) Thanks for this thread, I am rearranging my running after several issues, this is really useful
[gozjzgl] (score 2, diepte 0) I have the Saucony speeds half a size up and they were fine once they broke in. Wouldn’t want to do much more than a half as they are a little constricting, but after a few runs the mesh did soften up. I suffer from pretty bad bunions which doesn’t help matters
[gpaun0y] (score 2, diepte 4) interesting.. It has to be relative, because I really felt super fast first time in these shoes
[gozumr3] (score 2, diepte 1) I second this. I have the pros and nikes and the pros are definitely more roomy.
[gp0250w] (score 2, diepte 1) Adios Pro fits my wide 2E foot.
[gp48e74] (score 2, diepte 0) I’m a 2E-4E depending on brand/shoe.  Went a full size up for Vaporfly next % and ran a marathon in them without complaint.   Good luck in your search!
[goz4hmz] (score 1, diepte 2) Hopefully you have better luck with the speeds than I did. They literally destroyed my feet given how narrow the toe box is. All sauconys are a know fly zone for me at this point.
[gr84na1] (score 1, diepte 2) One whole size or a half size? Also how wide are your feet- can you wear normal width shoes without pain?
[gracy06] (score 1, diepte 3) half a size :)  
normal width shoes - that depends on the brand, but for most of them I either lossen up the laces or I need a couple days to break them in and go through a series of blisters
[j9pnunw] (score 1, diepte 2) How do you find them for durability (I know this thread is old, but it's the first one I found on this topic). I've heard Hokas suffer durability wise because EVA foam just doesn't last very long.
[gr7vf58] (score 1, diepte 1) Can I ask you a question about your experience with the X2s- did you go a half size up? I also run in wide Hokas and was thinking of trying the rocket X in a half size up, which I've seen a number of others recommend. Just curious if you went with your normal size or already tried a half size up?
[gr7ygx8] (score 1, diepte 3) Thanks for responding! Did you grab the same size in the Saucony's that you wear with the Hokas?
[gr84jvv] (score 1, diepte 5) Thanks, this is super helpful!
[j9pj9d0] (score 1, diepte 3) Also the Kinvara and Saucony Speed come in wide. Not sure other brands trainers are available in wide. I think Hoka Mach has a wide option.
[gp0bftu] (score 1, diepte 2) I disagree, I’m a woman but I’ve gotten blood blisters from too-narrow shoes, and I’ve got plenty of room in any Saucony shoe.
[goz8tcn] (score 1, diepte 4) Ah, thank you for the correction.
[gozcgga] (score 1, diepte 2) Ive heard rumors Altra is testing a carbon shoe!
[j9pno4t] (score 1, diepte 1) The Speeds are also available now in a wide fit. (Not sure they were two years ago). I'm responding to this thread because it is the only one I can find on this topic.
[gp8qe0k] (score 1, diepte 1) i have the Zoom Fly 3 and i'll say this: compared to the Alphafly Next%, they are like running on concrete boots. No 'pop' at all.  I have used them for long run training but if OP is looking for carbon to get  that 'boost' that the Vaporfly and Alphafly give , IMO this is not the shoe for them.   it depends on what they're looking for.
[gpa1m01] (score 1, diepte 2) Really? I personally never ran in Alpha of Vaporfly's, but I already found that the Zoom Fly 3 had a 'pop' feeling compared to my other shoes (I mostly run the longer/easy runs in Nike React Miler)
[gpar9ho] (score 1, diepte 3) Yes, really for me.  Perhaps it’s all relative, but, I feel like the zoom 3 has a ‘flatter’ feel even than some of my just cushioned shoes, like ASICS novablast. They just really feel ‘dead’ to me.
[gpd7mjb] (score 1, diepte 5) Sounds right....I also wonder if it (the fly) works better if you have good form. The alpha fly I feel really ‘forced’ my into good form, that I don’t necessarily maintain otherwise.
[gp09uzz] (score 1, diepte 0) Did you try the Hoka Rocket X? I didn’t jive with Carbon X or Vaporfly because my foot is wide and my arch is low. I’ve put in two tempo runs on them and no complaints on fit so far. They have good energy response and feel fast. I’m in between sizes on Hokas and went a half size up.
[gp0be56] (score 1, diepte 0) I played soccer for years before running and have some cavemen-wide feet. That said, I recently circled back around to Adidas after years of Nike and ASICS, Brooks, etc. I cannot say enough about the new Ultraboost and their older Solar line. So lite but with the width of comfy sneakers I remember as a kid. Maybe check out the brand and see if anything hits your needs.
[gp4kda6] (score 1, diepte 0) I have the widest hobbit feet ever and the Nike Zoom Flys fit me pretty well. As long as the upper is a flyknit material it's pretty forgiving to wider feet.
[gozhbls] (score 0, diepte 1) Why am I getting down voted 😂
[gozmdye] (score 0, diepte 0) They're not racers, but I find that Nike Zoom Fly 3 have a pretty wide toe box. If you are wide in the heels, they probably wont work, but for me they have a nice lockdown in the midfoot, while giving some space for the toes. Really nice shoes overal, sturdy but comfortable, carbon plate, fast but stable enough for longer distance.
[goytml2] (score -1, diepte 0) Topo and Altra are excellent for extra wide feet. Topo has different mm drop. Altra has none.

=== THREAD n1hb95 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2021-04-29  SCORE: 76  REACTIES: 56
TITEL: Best Carbon-Plated racing shoe for wide feet?
POST (source_id=post):
I'm a ride or die Altra guy for the vast majority of my training, but typically race in more traditional racing flats. Last year I ran a big marathon PR in a pair of OG Nike Vaporfly 4%s. This was my first and only race in carbon plated shoes, and I loved them. 

Now that there are so many other options for carbon plated shoes on the market, does anyone have any recs for which have the widest toe boxes? The 4%s I race in last year had a flyknit upper which allowed for a bit of forgiveness from a width standpoint, but that doesn't seem to be an option any more with the Nike supershoes. Any thoughts?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gwd3msj] (score 48, diepte 0) believe in the run has recently done a write up on the best carbon plated racers I think, and they include which ones are good for wide footed peeps. I think the new balance fuel cell rc elite 2 was apparently one they think would be good for wide feet too.
[gwd19nt] (score 18, diepte 0) Running store employee here. I would consider the hyperion elite as brooks shoes tend to have a wider toe box and the he upper material is quite stretchy and flexible. 

For expensive racing shoes, though, 10/10 would recommend trying different things on in store before buying if you can.
[gwd4zvg] (score 12, diepte 1) I completely disagree with the carbon x, hoka runs narrow in general and the carbon x, for my foot are even more so.
[gwd3qro] (score 11, diepte 0) I use the Endorphin Speed, which is nylon instead of carbon, but it’s nice and roomy in the forefoot. I would imagine that the Endorphin Pro might have similar width. 

IIRC Emily from Run Like Heller on YouTube likes wide footed shoes. She might have a review of the Pro.

Edit: Congrats on that PR btw!!!
[gwdeywm] (score 8, diepte 1) I second this. Also a running store employee. In my experience the Hyperion elite 2 fits the widest of the current super shoes.
[gwd2oye] (score 7, diepte 0) Try the Saucony Pro ones, I can’t remember the name but I read a review that said they were great for wide footed people
[gwd5yoe] (score 7, diepte 1) This is the answer
[gwe1lxa] (score 6, diepte 6) The kid is going places. Congrats on your cake day and soon to your baby one's too!
[gwd3lr1] (score 6, diepte 0) What is your actual shoe size? Nike AlphaFly is a bit more forgiving. Endorphin Pro has also been received well by the wide-footed community.
[gwdk11j] (score 5, diepte 2) You ran a half while pregnant?
[gwdmtsf] (score 5, diepte 4) Good for you!!
[gwd777e] (score 4, diepte 2) Have to agree with you. Hokas are known to run narrow and the carbon x follow that trend. Everyone's feet are different.
[gwd4uw3] (score 4, diepte 0) If you were ok in the OG vaporflys which were notoriously narrow (the major complaint towards them), the next% and or the vaporfly should be more then fine. I would stay away from hoka carbon x's. I can't speak for the 2's but hoka in general are narrow for my foot and the carbon x's were especially. Though I do rock a pair of cliftons in wide as my daily trainer.
[gwdp7e4] (score 3, diepte 1) Hyperion Elite 2 has an amble toe box and I really like how much more stable it feels underfoot compared to my Nikes. While I wouldn’t call the upper material stretchy, it’s been a great fit for me and helped me run a few PRs. It is expensive though (I got a nice deal for Black Friday last year)
[gwd4gz7] (score 3, diepte 2) 10.5E , EE ...?
[gwdllv5] (score 3, diepte 1) +1 to the Endorphin Speeds! I am a wide in Kinvaras but my normal size fit fine for the Speeds. Also tried the Carbon X, those were a hard no.
[gwdelno] (score 3, diepte 1) Agreed. Just as u/dragdor mentioned, the 4% was too narrow for most. I’d definitely take a look at the Next% 2, once it’s released and the AlphaFly. You’ll see a night & day difference.
[gwd9tnb] (score 3, diepte 0) NB RC Elite 2 has 2E widths. I follow Jarrett Weisberg of Believe in the Run for the latest reviews of running shoes available for wide feet.
[gwefsv7] (score 3, diepte 1) I would suggest to first start moving away from stability shoes during your regular training. Your body needs time to adjust. Racing shoes lack in the cushioning and stability areas in favour of weight and responsiveness. It is a totally different feeling and I think you’re setting yourself up for injury if you just switch out of the blue during a race.
[gwe6v3l] (score 2, diepte 1) I have a wide foot, little to no arch, and usually run on brooks launch. I decided to try the Hyperion tempo since it’s also a speed/neutral shoe like the launch. It feels great, so if I were to spring for a carbon plate shoe, I’d try the Hyperion elite first.
[gwd36an] (score 2, diepte 0) The Hoka One carbon x and Saucony Endorphin pro might be good to check out for wider feet
[gwdihc1] (score 2, diepte 2) Everyone's different I guess. I have narrow feet and the fit was too wide for me in the carbon x
[gwe042s] (score 2, diepte 3) I just got the carbon x2 from hoka and they are a little narrower than I usually like but haven’t found them uncomfortable at all. Foot feels super secure in them.
[gwd6p7q] (score 2, diepte 1) I have bunions and use the carbon x as a racing shoe. I put a carbon Superfeet in it to give just little more room and it’s perfect. Definitely not a WIDE shoe, but the upper is pretty accommodating.
[gwd4c5a] (score 2, diepte 1 OP) I’m a 10.5
[gwdjzcd] (score 2, diepte 1) I just preordered these for that exact reason
[gwf44hh] (score 2, diepte 1) I normally run in NB width 2E, and have been happy with my fuel cell RC elites so far. I raced a marathon a few weeks ago in them with no issues.
[gwfj1p1] (score 2, diepte 3) Nope, I have size 11's for both. It should also be noted that I only wear the fuel cells for a single training block work out and races.
[gwk634u] (score 2, diepte 1) Have the speed,  pro and the NB RC all of them have ok forefoot. Would say the NB probably have the best wide but lack on height, so my toenail got smashed. Have the speed for longer runs with some speedwork in, the NB for running intervals and shorter threshold the pro for comp and test runs
[gwd8dwo] (score 2, diepte 0) Not carbon plate, But I run in the endorphin speed and I have wide feet. It fits very well. It has a nylon plate
[gwd8wge] (score 2, diepte 0) I’m getting a pair of dragon flys for track
[gwe745x] (score 2, diepte 1) Google carbon plated running shoes.
[gwdvrfy] (score 2, diepte 0) Out of the Adios Pro, Next %, and Endorphin Pro that I own the Adios Pro is definitely the widest (Endorphin Pro definitely wider then next % in the midfoot, but only slightly in the toe box).

I’m a big Altra Escalante fan, and I would not say the Adios Pro fits like it, but the Pro is a quite roomy for carbon racer in almost any dimension.
[gwe9s0w] (score 2, diepte 0) I have the Adidas Adizero Adios Pro.

Good luck finding them though.
[gwehrkb] (score 2, diepte 0) I think Altra has a new carbon plated shoe coming out now.
[gwew3c4] (score 2, diepte 1) Altra ambassador here. I saw some info leaked about it, so I asked... I was told 2022.
[gwfbdh3] (score 2, diepte 4) Yeah, I didn't really pay attention to what the model was called. You're probably right.
[gwdojm9] (score 1, diepte 1) I actually just received my pair today and they fit well. I can’t wear a lot of shoes due to my wide feet. They aren’t crazy wide but the upper is flexible enough to be comfortable.
[gwedv7b] (score 1, diepte 3) Just one data point but I recently tried the Hoka rincon 2 and Kinvara 12 and the Hokas are wider in the same size. The hokas are also wider than the NB FuelCell Rebel that I usually run in. Are the rincons outlying for the brand in terms of width?
[gwdzuwb] (score 1, diepte 2) Really? That’s surprising to me. The Nike 4% are way too narrow for me. The endorphin pro are my happy middle ground. And the Hoka carbon x feel way wider than both (but the foam isn’t nearly as springy)
[gwenykb] (score 1, diepte 3) Interesting.  I myself have a pair of endorphin speeds and they fit great. Like another commenter said, the best solution is to go and try them on in store, especially when you're dealing with these expensive carbon racers. Everyones foot is different and as made apparent by these comments we will all have varying opinions with fit and feel 🤷‍♂️.
[gwdpix0] (score 1, diepte 1) I've found the endorphin pro to be a little wider than the other shoes I've worn (Saucony Ride, Vaporfly 4% and next%)
[gwd85ew] (score 1, diepte 3 OP) Nope! Regular width. It’s really mainly just my forefoot that splays quite a bit now, so I just mainly need a wider toe box in running shoes.
[gwfakv3] (score 1, diepte 2) Size up?
[gwd3qy2] (score 1, diepte 0) Fuelcell TC Elite and Atreyu The Artist.
[gwfqnzw] (score 1, diepte 1) Wow, it's being offered in a 2E width? Or the standard size just fits a 2E width? This would be a game changer for my wide-footed husband, been trying like crazy to find him a plated shoe for Chicago later this year.
[gwihenc] (score 1, diepte 2) I’m almost certain it’s not being released in 2E, I just preordered mine on Running Warehouse and there weren’t any 2E offerings.
[gwebcp5] (score 1, diepte 0) As a side what if one mostly runs in stability shoes? I would think one could do it for just one race in non-stability shoes.
[gwf8m0b] (score 1, diepte 2) I got to try a prototype(?) because a friend of mine works at a running store and he wanted a second opinion before stocking it. This is in Norway, I don't know if we are ahead of the US launch or something.
[gwfaaw6] (score 1, diepte 3) Hmm..no offense but I don't think so, there would've been leaked info and reviews if it was being released/demoed internationally. 

Best we've seen was the Zach Bitter in the USATF 100 mile championships last week in what some believe to be the [unannounced prototype](https://i.imgur.com/vvJEpUY.png). 

You may be thinking of the Vanish-R? It has a "propel plate' but not the same thing.
[gwejgdy] (score 1, diepte 0) My friend has Hoka carbon X 2 shoes, and said they were good, but I don't have any personal experience with them
[gwem5r7] (score 1, diepte 0) I keep a wooden shoe tree in my 4% and it seems to stretch the upper and give me more room.
[gwf0cns] (score 1, diepte 0) Hyperion Elites from Brooks are a great wider carbon plated shoe as are the Saucony Endorphin Pro’s. The Hoka Carbon X2 isn’t a bad choice either, it’s pretty roomy up in the toe box.
[gwfa5cz] (score 1, diepte 0) I am a mostly Altra guy also. I have been using a pair of the Hoka rocket X, and really like them so far. I have fairy wide feet, but the toe box is roomy enough on the hokas. Really fast and bouncy shoe, but can also hold up for longer distances (half & full)
[gwe7pae] (score -2, diepte 2) I guess I was hoping for more of a historical and contextual response we could have a discussion around.

Edit: no need to downvote me for trying to have a discussion
[gwdtjcp] (score -3, diepte 0) Somewhat off topic, but I’ve only loosely followed some of the discussion on here around race shoes. Has there been some sort of major breakthrough in shoe tech in the last few years? The way this post reads reminds me of the supersuits in swimming that exploded in the late 2000s and were ultimately banned in 2009.

