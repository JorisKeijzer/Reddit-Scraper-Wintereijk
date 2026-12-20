# Label-batch batch_0329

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
Schrijf het resultaat naar `batch_0329.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1ii84y1, 1dw6v21, 1pwnvjn, d2ii54, 1j5pbwy, 16a2ry9, 1r06xsq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ii84y1 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-02-05  SCORE: 24  REACTIES: 37
TITEL: Black non slip work shoes for walking all day
POST (source_id=post):
I work in a grocery store and currently own a pair of black shoes that are very visibly falling apart and feel very uncomfortable to wear after long periods, often feeling very sore to the point of pain in some cases, I managed to help minimize this using some new insoles but the shoes themselves have holes I can stick my toes through if I push, and they are very easy to slip in on lightly wet surfaces, so I thought it might as well be time to save up a bit and buy a solid pair of shoes. The shoes themselves need to be black or dark grey for dress code and much less easy to slip in, I have a normal arch and am a size 11. Ideally 100-150 or below but honestly wouldn't mind going to 200 for a quality pair. A side question also would be insole reccomendations, currently I've only tried superfeet and have been wondering about other suggestions.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mb3ameg] (score 22, diepte 1) Seconding this, instead of $150 for one pair of shoes, spend $75 each one two pairs and alternate wearing them. Rest days are good for the sole 😇
[mb3abw2] (score 14, diepte 0) No shoe will be BIFL. Same as a mattress, you wear it down daily. 

I think you’re better off buying a $40 pair of non slips and riding them out like you are now. Reload after 2-3 years
[mb3fh45] (score 13, diepte 0) Go to the server subreddit! They have great thoughts on black nonslip shoes for walking all day.
[mb3lonk] (score 11, diepte 0) 12 year line cook here. You want Birkenstocks - specifically the Prof Birki Clog. You will never buy another industry shoe. I only had to replace mine after around 4 years of heavy use around flour, salt and hot grease.
[mb40g7b] (score 8, diepte 1) You obviously don’t work on your feet. 

I’ll basically pay any amount of money I have to in order to have happy feet after 9 hours of standing. 

You are soooo much better off paying a few hundred bucks for real shoes than a cheap pair of shoes where your feet are screaming every second you’re at work. Pass. 

Buy redwings, buy whites, buy Birkenstocks, buy Mephistos, buy something good, you’re going to be wearing them a lot, might as well be comfortable.
[mb3s6la] (score 7, diepte 0) HOKA! They make a black non-slip work shoe and I’ve worn them in an extremely busy restaurant for over a year and they dirty but otherwise perfect.
[mb3slq5] (score 5, diepte 1) I’m 15 years in the industry and have never had shoes hold up like this support-wise.
[mb4gau7] (score 4, diepte 1) Dansko also has a rubber non-slip clog almost identical to the Birki Clog.  I live in mine!
[mb3e8s2] (score 3, diepte 2) I walk all day in my Sanita clogs. I get them on sale. I alternate pairs so I don’t wear the same pair every day  I also wear compression socks.
[mb3bugt] (score 3, diepte 0) I bough the Kirkland comfort walkers from Costco to wear in the hospital and have found them to be quite comfortable for the price.
[mb3tjo7] (score 3, diepte 1) Wedge soles generally do not offer the type of slip resistance required in food service or walk in refrigerated environments.
[mb3ca3g] (score 2, diepte 0) Crocs on the clock slip ons
[mb3plxv] (score 2, diepte 0) Skechers.  I've had mine almost a year, and still look good. I will be getting new insoles soon.
[mb43k0l] (score 2, diepte 1) Hoka non slips are awesome. Expensive and ugly af but comfortable. 12 hour shifts on my feet are no joke…
[mb4oe4a] (score 1, diepte 2) I have a pair of RM Williams Comfort Craftsman that are now 12 years old having been worn on alternative days for around 70% of that time period.

They have been resolved one and re-heeled around four times. They are still going strong.
I would be firmly in the "spend money on decent shoes" camp.
[mb4rcqr] (score 1, diepte 3) Biiiig Chelsea guy. The comfort craftsman’s are actually the next pair I’m looking at adding after my Mephisto Murray’s changed my life being so absurdly comfortable. 

If you actually use them, are on your feet for 8+ hours — not just walking from your parking space to your office and home — good shoes are literally priceless, and as you say, last a long time with minor upkeep. 

Look, I looove my viberg shoes I have. Gorgeous material and built like tanks, very much BIFL craftsmanship. But make no mistake, you WILL fucking hate your life after standing in them for 50 hours over a single week. Horrible 🤣
[mb3b6gh] (score 1, diepte 0) I can't answer this question for you yet because I haven't bought the higher quality shoes yet, but since decent leather shoes appear to have a longer break-in period I bought a pair of Hokas for my immediate needs and I'm going to buy something nicer and break it in while the Hokas tide me over.
[mb3ebki] (score 1, diepte 0) Xero makes a decent non-slip shoe if you like a barefoot/zero-drop style
[mb3v6k4] (score 1, diepte 1) Definitely shoesforcrews! Their shoes feel like they are built to last and are comfortable too.
[mb3hom9] (score 1, diepte 0) Brooks Addiction Walker 2 is a solid shoe, and they make an all black leather one that easily passes for work friendly/ business casual wear.
[mb3jpdh] (score 1, diepte 0) Shoes for crews!
[mb8rt2o] (score 1, diepte 2) Life long server/bartender. The black dansko clogs I wear are about 6 years old and show no signs of age except where my puppy chewed on the edge.
[mb3mnw5] (score 1, diepte 0) I really enjoy the Merrel Jungle Moc shoes. They would last you many years, have solid arch support and easy to slip in and out of. 

Merrell website always have sales. Wear them for a bit indoors first. Merrel has pretty good policy about taking returns if you haven't worn them.
[mb3nw6b] (score 1, diepte 0) Buy a goodyear welted shoe or boot with a wedge sole. They cost a little more but last forever. Wedge soles can easily be replaced by any cobbler when they wear down.

Red Wing 875
Grant Stone Field Boot

Both of these cost more than your budget but they have sales, 2nds with very minor flaws, or get a mildly used pair for well under $200.
[mbbq3ma] (score 1, diepte 1) Yes, Hoka Bondi SR in black leather. I just replaced a pair that I've been wearing continuously for many years (the area between the leather and the sole gave out, otherwise it would still be fine).
[mb3tfcs] (score 1, diepte 0) Rocky Athletix is a great shoe for standing/walking on hard surfaces all day. Plus, the antislip and composite toe make them safer than a lot of the shoes being recommended.
[mb3vjd9] (score 1, diepte 0) Every couple years I go to the Sketchers store and buy two new pairs (they're always running a buy 1 get one half off sale). I think they're usually around \~$70 before the discount.
[mb3zwdy] (score 1, diepte 0) Get Birkenstocks, super birki or profi birki. 

If you want something less ugly you’ll have so spend more. Mephisto shoes are the best I’ve found balancing comfort with good materials without getting absurdly expensive.
[mb41yv0] (score 1, diepte 0) Avoid Shoes for Crews and Crocs if you’re on your feet for long periods. 

I recommend New Balance 626v2 and a pair of Powerstep Pinnacle Maxx inserts. Or Superfeet Copper DMP. 

If you want BIFL, save up and get a pair of custom orthotics made. A good pair will last >10 years.
[mb4b404] (score 1, diepte 0) Cofra brand from Italy. Sold most everywhere. Very comfortable. Wide toe box.
[mb4k0tr] (score 1, diepte 0) HOKA and Dansko would be my recommendations.  Dansko has been a staple for food industry workers for many years.  I wear HOKAs daily and they are super comfortable.  It’s worth the extra cost to take care of your feet when you have to be on them all day long.
[mb50kui] (score 1, diepte 0) It may be worth it to invest in an appt with a podiatrist to get some orthotics for your shoes if you are in your feet 9 hours a day. If you have benefits of course.
[mb73xkx] (score 1, diepte 0) Klogs worked best for me in food service.
[mb7aodu] (score 1, diepte 0) I used to train in Florida with this running club out of Atlanta, the Galloways. They have a book going over different techniques, stretches and their how to’s. One that really helped me 20 years ago was to alternate between three pairs of shoes. The thought process is that after a   long day of pounding or heavy use that they need 72 hours to come back to 💯. They also want to focus on the recovery process as the body can hurt by Friday from whatever your sport or work is.
[mb7iaf7] (score 1, diepte 0) Tieks.  Expensive, but the best!
[mbfdhk2] (score 1, diepte 0) I bought a pair of Oofos black slip ons. They are by far the most comfortable shoe I’ve ever worn. I’ve been wearing them at work since September so I have no idea if it’s BIFL.
[mb3h2xk] (score 0, diepte 0) I am a restaurant manager and I am on my feet all day everyday on greasy floors. I have tried about every pair of non slip shoes that you can buy. 

https://www.shoesforcrews.com/product/22226-new-balance-510-v5

These have lasted me over 18 months (and still have a little life left) and are very comfortable. Easily the highest quality, longest lasting, most comfortable, nonslip shoe I have owned.
[mb3rgmx] (score 0, diepte 0) Crocs. Anything without glue. That's what breaks down

=== THREAD 1dw6v21 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-07-05  SCORE: 9  REACTIES: 37
TITEL: Best house slippers?
POST (source_id=post):
Looking for some comfy slippers that fit these requirements:

- low drop - eg not like Crocs they feel like I’m walking on two big pillows

- can be worn all seasons eg does not have fur interior

- no arch support as I have wide feet and arch is bothersome. 

- not noisy when walking on hardwood floors

Thank you for your recommendations

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lbsloc1] (score 28, diepte 0) these might be too warm in the summer since they are made of felted wool, but I love my glerups.  [https://www.glerups.com/](https://www.glerups.com/)
[lbt4yid] (score 5, diepte 2) This is it for me. I have the leather bottoms on the clogs and I wear them year round. Going on 3 years with this pair. Best slippers/house shoes I’ve ever owned.
[lbtuthq] (score 5, diepte 0) I just got some Birkenstock Boston clogs for indoors. Love them, Glerups are nice but hot for me 9-10 months of the year.
[lbu5va1] (score 4, diepte 1) 100x this. I have the ones with rubber soles and wear them year-round inside. 

In winter, my feet are never cold while working from home sitting at a desk all day. In summer, my feet are never too hot. And the soles are non-slip and thick enough that if I am on my feet all day cleaning or whatever, my feet don’t hurt. 

I’m in year 2 with the same pair, and they aren’t going anywhere. I also managed to get them on Poshmark new without tags.
[lbssc6q] (score 3, diepte 1) Second this.
[lbwe3ft] (score 3, diepte 2) My pair did wear through after 2 years of daily abuse, but glerups replaced them under warranty. Very pleased with their service and how they stood by their product
[lbt5vg6] (score 3, diepte 0) Adicane.... $25 in awful colors, $50 in black.
[lbtb1l5] (score 3, diepte 0) Harbingers are fabulous.
[lbvp6gk] (score 3, diepte 1) Sounds a little wild and a little strange...
[lbtds3n] (score 2, diepte 3) I've got one pair with the leather soles and one pair of the boot style with the rubber sole, which I pretty much wear everywhere in the winter when I'm out of the house.  They are awesome!  I just noticed they are making more traditional shoe style ones.  They are  a little pricey, but when you consider how long they last it's not so bad. [https://www.glerups.com/collections/langdal](https://www.glerups.com/collections/langdal)
[lbw88ut] (score 2, diepte 1) Yep! I went through several pairs of LL Bean’s wicked good slippers before trying a pair of Glerups, and HOLY SHIT they’re amazing! I work from home, and wear them every day. Had them for a year now and there’s very little/if any wear and tear on them.
[lbt8qe2] (score 2, diepte 0) Kyrgies
[lbu9yh8] (score 2, diepte 1) Bostons for me too! The Sherpa lined year round because I can’t do plasticy cushy slides in the summer.
[lbwu3wl] (score 2, diepte 1) What do you mean you put socks in them? Like lay the socks flat on the bottom?
[lbvz00f] (score 2, diepte 0) Haflinger is the correct answer
[lbzewxe] (score 1, diepte 1) I like to wear my slippers outdoors for short trips to our garbage bins and I wiped out like 3 times last year in my Glerups on the ice. My fault! Get the version with the rubber sole!
[mmoq6x2] (score 1, diepte 1) I just went and tried these on to get my size in person. And I felt like the bottom of the shoe was really round. That I would sorta twist my ankle easier than other slip on shoes and slippers I have. Has anyone else felt this way too?
[mmqcs9r] (score 1, diepte 2) I have a pair with the rubber sole and a pair with the leather sole.  For sure the leather sole is softer, so I guess it feels flatter.  That said, I don't feel the least bit unsteady nor feel like I would roll my ankle with the rubber soled ones.
[ngzvjk4] (score 1, diepte 1) These are so cute but kind of expensive.  Do they have sales much?
[lbsotoh] (score 1, diepte 0) I'd give the [VIBAe Roma](https://www.august.build/product/roma-leather-fawn-tan) a try
[mo64mpf] (score 1, diepte 1) Hey there, I found your comment by googling for Vibae Roma mentions on Reddit. If you see this, would love to hear how they’ve held up for you.
[lbspu98] (score 1, diepte 0) Black Velvet slippers from Bowhill & Elliot: [https://www.bowhillandelliott.co.uk/product/black-velvet-albert-slippers-with-embroidered-gold-crown/](https://www.bowhillandelliott.co.uk/product/black-velvet-albert-slippers-with-embroidered-gold-crown/)
[lbsr4ic] (score 1, diepte 0) I've been very impressed with the quality and comfort of these. I live in Northern California and they have been great for the winter and summer. Wear with socks or without. Highly recommend.  I even bought my 70y/o mother a pair and she wears them daily as well. 

https://www.thenorthface.com/en-us/shop-all/footwear-c747784/base-camp-mules-pNF0A7W4D
[lbu17l1] (score 1, diepte 1) Haflingers last me about 1 year.  The soles are thin and wear out in about 1 year. But worse than that, the wool develops holes where my big toe is located after 8 or 9 months. Lots of reviewers on Amazon have pictures with the same problem. Haflingers response was to recommend you keep your toes clipped!
[lbu28ih] (score 1, diepte 2) Bummer. They work well enough for me. 🤷🏾‍♂️
[lbw7jvb] (score 1, diepte 3) I like the wool. They never smell if your feet get sweaty.  And i even wash them in cold water in the washing machine on a gentle cycle then air dry.  But I have a pair of Haflingers on right now and both slippers have developed a ⅜ inch hole over my big toe.  And the soles on the bottom have started to wear thru
[mk7wxwx] (score 1, diepte 2) 100% same for me and my best friend. We both work from home, and I got us pairs with rubber soles and we both have holes in our toes (both sides) after 1 year of use. That's why I found this sub to look for a new recommendation.
[mk7yxns] (score 1, diepte 3) I love the wool, but …

https://imgur.com/a/K7Cr83P
[lbwfn8e] (score 1, diepte 2) Every time I put them on man, every time.
[lbya4y8] (score 1, diepte 2) Remove the insole, put it fully in the sock then replace the fully covered insole back in the shoe. It’s weird but it works and it’s very comfy. [Like this](https://imgur.com/a/eD4b2DS)
[lbue33g] (score 1, diepte 0) Easymoc, Town View Leather, Quoddy, Rancourt
[lbuifbg] (score 1, diepte 0) Giesswein, I've had mine for about 5 years now and they're great.
[lbvdru1] (score 1, diepte 0) Birkenstocks with felted wool. Glerups made my foot problems worse.
[lbvlx30] (score 1, diepte 0) Muji. The boring looking ones. Basically flip flop made on fabric. No noise, no support, 1cm from the floor
[lbwrk41] (score 1, diepte 1) Hello /u/Andyb1000! Your post or comment was removed for using an Amazon Affiliate link link Shortener. (see Rule 8). You can change the URL and re-post it.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[lbwxk02] (score 1, diepte 0) I have been working from home since March 2020. I got myself some Wool Skechers Go Walk 5 which I have used daily ever since. They are slip on and off, give me great comfort and are holding up really after four years. Perhaps it’s a pair of “house shoes” you need rather than slippers?
[lbxdbj0] (score 1, diepte 0) L.L. Bean elk hide slippers. Soft, squishy, not too hot. Last forever and they are very well.
[lbydpbm] (score 1, diepte 0) I just got VIBAe Roma for exactly your criteria, and I love them very much.
[lbyduvj] (score 1, diepte 0) I just got VIBAe Roma for exactly your criteria, and I love them very much.
[lc022xl] (score 1, diepte 0) Birkenstock makes some great felt slippers.
[lc0mk4e] (score 1, diepte 0 OP) WOW - I was away for the weekend and came back to some amazing suggestions, thank you BIFLers!    
  
I tried the glerups before, they were too narrow for me.   
  
Looking at the suggestions, I'm leaning towards the VIBAe Roma, will give them a try. 

Thank you again!
[mjd243x] (score 1, diepte 1) Hey did you ever end up trying the vibae? I'm thinking of them too.
[lclzqgu] (score 1, diepte 0) The North Face Thermoball mules or booties have served me well through multiple Minnesota winters.
[mioqyjk] (score 1, diepte 0) Moccasins
[lbu5pco] (score 0, diepte 0) I don’t know that they’re BIFL but I’ve been wearing HeyDudes around the house. They’re super light and totally flat, moccasin shaped I guess. I remove the insoles and put a pair of my husbands thin Darned Tough socks on them, then slip them back in. Easy to slide on and I swap out the socks every week or so. They pair he wears outside are chewed up a bit, but both our inside pairs are holding up well after a year.
[lbsqqw5] (score -1, diepte 0) Adidas cushioned slides. I love em.

=== THREAD 1pwnvjn ===
SUBREDDIT: r/Residency
DATUM: 2025-12-27  SCORE: 41  REACTIES: 37
TITEL: Best shoes for surgical/procedural fields.
POST (source_id=post):
For those in procedural/ surgical fields, what shoes do you wear ? I am a IR resident and everyday after work my feet are killing me after standing with lead all day. I have hokas which I feel like are really good for walking with but not so much for standing.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nw61aq1] (score 51, diepte 0) Just another thought. If you’re not wearing compression socks they can help in addition to shoes. Made a huge difference for me
[nw4xtri] (score 20, diepte 0) Birkenstock Londons. I tried all the common ones (Dansko, Calzuro, Hoka, Oofos, Merrel, etc). Birkenstock’s are the winner. They take a little bit of getting used to, but give them a few weeks, and you’ll never go back.
[nw6unts] (score 14, diepte 2) You probably won’t need them, they have really great arch support. That’s the whole magic of Birkenstocks, the cork footbed
[nw5mp82] (score 9, diepte 0) Nike free. Purely for a functional foot/ankle. Every other recommendation that is not a shoe that lets the muscles in your foot/ankle work is dumb. 

Other options feel “nice” initially, but they are offloading how the muscles should actually work. It’s like getting glasses because your vision gets worse from looking at a screen during residency. Your eyes didn’t change, the muscles responsible for focusing got weak. You can do exercises to improve them; you didn’t spontaneously get short sighted. But if you keep getting glasses then your prescription lenses will keep progressing cause you aren’t using your focusing muscles.

Same same with your feet. Or just ignore me. Not like I’m on my feet all day 3 days a week in procedures in my 40s with zero issues
[nw65lk0] (score 9, diepte 0) Also, don’t knock a good pair of waterproof hiking boots! the soles will save your feet
[nw6w28a] (score 9, diepte 0) Different for everybody.  I figured out calzuro work best for me.  I tried danko, and multiple expensive/nice tennis shoes but I personally didn't like them.  I can do an 8 hour case in calzuro and my feet feel fine.
[nw7358g] (score 7, diepte 1) I just recently started doing this. Game changer. I’m flat footed and already use quality shoes with custom insoles. But I began having leg edema (my body preparing me gently that 40 is only a year away 😑). Feetures is amazing. I have some of their actual graduated compression socks. But even their padded crew socks are amazing. My feet hurt so much less after a workout or being on my feet all day.
[nw9y2xm] (score 7, diepte 0) Aren’t cowboy boots actually really comfortable? Like heel support etc
[nw59qrs] (score 6, diepte 1 OP) Can you put your own insoles? I have flat feet and use my own insoles
[nw5kvga] (score 6, diepte 0) Birkenstocks: either the bostons/tokio in a dark oiled leather or the super birki
[nw4wiz5] (score 5, diepte 0) Danskos, Birkenstocks
[nw6opfb] (score 5, diepte 0) Danskos clogs and medical grade compression stockings (20-30mmhg).

As you can see from the variety of answers, try them out and see which are the most comfortable!
[nw9p1e5] (score 4, diepte 2) I tried birkenstocks with really flat feet and had to get rid of them. Got a big toe paresthesia from the soles molding well but jamming my big toe into the side.
[nw58ave] (score 3, diepte 0) I’ve got the croc clogs that come with the insoles- very comfy and easy to clean
[nw5f2zy] (score 3, diepte 2) Yes, depends on the model. First set I got, I put in my own insoles (this set was a sad victim to the sun when I drove to my residency spot). Second set came with croc insoles which are surprisingly nice but can be a bit slick because they don’t have the fabric overlay
[nw5b5uz] (score 3, diepte 0) Oofos clogs helped me a lot
[nw5mr52] (score 3, diepte 1) Also to source this, did PT before med school
[nw6ayxq] (score 3, diepte 1) What if you have flat feet/over pronate?
[nwdep1w] (score 3, diepte 2) Who cares? Do you worry about every worker of every product you buy/consume? I don't buy shoes based on abortion issues just like I don't pick my sutures based on energy reform/climate change.   Makes no sense IMO but if it makes you feel better, the you be you.
[nw7bv04] (score 3, diepte 0) Personal favorite is Clove- I like that they’re a shoe and they’re heavily water resistant which is clutch for OB. They’re a little on the hot side but otherwise I find them comfortable and can do 24s just fine in them
[nw7kqy2] (score 3, diepte 0) Random pick, but I used sketchers. They are actually surprisingly durable and well made and they have shoes made with waterproof material, suitable for procedural work. Very comfy for all day wear, and I liked the look.
[nw59ifs] (score 2, diepte 1 OP) Do those allows for placing your own insoles?
[nw6hi2k] (score 2, diepte 1) do you also use compression socks? They make me hot.
[nwt6iu5] (score 2, diepte 2) I use procompression. Also to note you should be getting new ones every 6 months to a year bc the compression elastic wears out
[nw9hm3g] (score 2, diepte 1) Second the cloves!! Love mine!
[nw9967e] (score 2, diepte 0) During residency I had to prioritize comfort: Asics Zyrus 4. Got me through heart transplant without foot pain. 

Now I don't work such long hours and I use crocs,  they are easier to clean.
[nwagtvo] (score 2, diepte 0) Seconding the Birkenstock Boston EVA, bonus is that you can easily wipe blood off of them and it does not stain the pale colorway
[nwahu17] (score 2, diepte 0) Xtratuf deck boots
[nwfthjd] (score 2, diepte 0) Danskos. I love mine. I got the narrow ones because I have narrow feet
[nw4vz8r] (score 1, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[nw538oc] (score 1, diepte 1) Bostons?
[nw50ij3] (score 1, diepte 0) Stilettos
[nwq0au6] (score 1, diepte 1) what brand/model would you recommend?
[nx4r01v] (score 1, diepte 1) I do this one 24 hour call days 😂 call em my ass kicking boots
[nwd922g] (score 1, diepte 1) I agree with calzuro, but them donating profits to pro life organizations makes it hard for me to support them
[nwdh6ug] (score 1, diepte 3) I don't typically change what I do based on this. But if a company decides to donate and then advertise that they donated to a cause that I disagree with,  makes me less likely to continue buying their product.

A few years ago they put it all over their marketing and social media.
[nwe0tfg] (score 1, diepte 1) Second this, though I’m only a student. I tried multiple different shoes prior to med school when I worked clinically and during rotations and realized calzuros were best for me when I finished a 28 hour shift with multiple cases without any pain
[nw7tng9] (score 1, diepte 0) Hokas tend to be super popular. Some folks really like the sound of clogs!
[nw7y7ht] (score 1, diepte 0) Crocs + compression socks. I like Sockwell the best, but any 20-30 mm Hg sock is going to work
[nw9mec0] (score 1, diepte 0) Adidas ultra boots were game changers for me, but I usually got the 50 to $60 outlet mall Nikes or whatever before so I'm not sure if that's a good comparison.
[nwae8hr] (score 1, diepte 0) EVA birks + compression socks (love wearing my smartwool socks as a treat too, as long as i’m not on L&D)
[nwbajok] (score 1, diepte 0) Australian anesthesia resident. I’m year 5 into the same pair of Birkenstock bostons and they’re amazing. Took a while to break in but now they’re super comfortable. The foot bed has moulded to my arch. The make some models where you can have a back strap, extra grippy sole
[nwav8gu] (score 0, diepte 0) "Bistro" crocs with Dr. scholl's inserts

=== THREAD d2ii54 ===
SUBREDDIT: r/pharmacy
DATUM: 2019-09-11  SCORE: 2  REACTIES: 37
TITEL: What are the best shoes
POST (source_id=post):
For standing all day !??  i wear skechers ,nike ...tried adidas and asics ..nothing seems to help ...and i do have the insoles and compression sock  ...my back  in pain and my feet too ...i prefer nice looking shoes *No crocs or anything similar  please ....

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ezv4yb5] (score 11, diepte 0) This has been covered dozens of times on here. Search the sub for “shoes”
[ezvswrl] (score 6, diepte 0) Not the best looking but my ultraboosts make me feel like I'm walking on a cloud
[ezxk60l] (score 5, diepte 2) You're in a pharmacy, not a fashion show. Everyone already knows you're a nerd, embrace it.
[ezv4fv0] (score 4, diepte 0) I like danskos
[f01ftgv] (score 4, diepte 1) Walmart won’t let you sit without a doctor’s note.
[ezv4l24] (score 3, diepte 0) Just sit...not worth it whe  you're old and what policy book says you cant sit?!
[ezw03ra] (score 3, diepte 2) That would be really easy to get
[ezwbsm8] (score 3, diepte 2) Is the DM standing there watching you all day? Just sit.
[f01pnvx] (score 3, diepte 2) Smh
[ezvi8cj] (score 3, diepte 0) This gets asked once a week at least. The answer is crocs.
[ezw25n4] (score 3, diepte 2) I have the 3.0 triple blacks. Ugliest things I've ever seen lmao but the comfort tho.
[ezxc5w1] (score 2, diepte 1) Yeah but what are “thee” best shoes?
[ezv5uy1] (score 2, diepte 0) Ecco-best home my feet have ever had
[ezwbx1o] (score 2, diepte 2) If you have knee problems then it shouldn't be difficult to get a physician's note that says you can sit. I still say fuck the policy and just sit, but if you want to follow it, just get documentation of your knee issues and problem solved.
[ezv7aqz] (score 1, diepte 1 OP) Sitting is not allowed unless u have dr note
[ezv59li] (score 1, diepte 0) hokas. they're ugly but all the rage in healthcare
[ezv8o4t] (score 1, diepte 0) Redwings work boots. I need the ankle support too. They probably make other shoes too.
[ezvewr4] (score 1, diepte 0) Merrill jungle mocs.  Wear those with some compression stockings and you’ll be set
[ezvxbxd] (score 1, diepte 1 OP) I am sorry they are too ugly
[ezvkev3] (score 1, diepte 0) Clark's
[ezvxfhq] (score 1, diepte 1 OP) I bought one ..they were stiff ..as soon as i wore them ,i did not feel they will work ...i had to return it
[ezvxddm] (score 1, diepte 1 OP) I have tried Adidas (not the UB)and  they were mot comfy
[ezvxdru] (score 1, diepte 1 OP) Do u have the 4 or 19!??
[ezw4e07] (score 1, diepte 3 OP) They should be good if they are over $150 ... I could not find on their website and it is only available from some seller ...
[ezwcovv] (score 1, diepte 4) Yeah that one's old. I got it back when I was still in school. They should have newer models on the website
[ezvxhj5] (score 1, diepte 0) Workout and do legs, calfs exercises, huge game changer for me
[ezwm0jh] (score 1, diepte 4) So he agreed to prescribe an Rx only NSAID even though he didn't believe anything was wrong with it, but he refused to write a note that simply says "IhaveN0thingN0thing has knee pain and I prescribed meloxicam for it"?
[ezw9l7l] (score 1, diepte 0) Clarks CLOUDSTEPPERS, lightweight and so cushiony ;)
[ezwnk9v] (score 1, diepte 0) On Cloud
[ezx4e0g] (score 1, diepte 0) Brooks Glycerin 17s for me! ($150) That and custom orthotics from my podiatrist. ($450+office visit)
[ezxey0d] (score 1, diepte 1 OP) I am not that rich ...i need shoes so i do not have to pAy  for dr
[ezy1azw] (score 1, diepte 2) I’m not rich either. But you stand on your feet for 8 out of every 24 hours. Gotta take care of those feet! It’s completely worth it to be pain free.
[f036ceb] (score 1, diepte 0) Ecco.  Very stylish.  Zero leg/back pain.  And they hold up well - getting 5 years use or so.  Did change the insole to something better able to wick moisture
[ezvxsdr] (score 0, diepte 1 OP) I wish ...i have knee problems and i can not do it without having more pain ..
[ezxy74t] (score -1, diepte 3 OP) i were nice shoes for myself not to impress anyone ...i like cute nice and comfy shoes ..it is not too much to ask !!😔
[ezwksdt] (score -1, diepte 3 OP) I went to dr ,he said nothing wrong with it 
.so why i am in pain!???He does Not know ...got mobic and sent me away

=== THREAD 1j5pbwy ===
SUBREDDIT: r/pharmacy
DATUM: 2025-03-07  SCORE: 8  REACTIES: 37
TITEL: Dress shoes and sneakers that are comfortable?
POST (source_id=post):
Hi. I was wondering what are the most comfortable dress shoes and sneakers that you recommend for long hour shifts? My feet ache every single day by just standing, i currently have the onn cloud monsters but no help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mgin3rd] (score 23, diepte 0) Obligatory adidas ultraboost
[mgiq1yr] (score 15, diepte 0) It's going to sound stupid, but shoes that are too soft absolutely kill me. I cannot stand in running shoes, and the more cushion they have the more pain I'll be in. 

I wear Danskos or Sanitas. Started wearing them when I was pregnant and never went back. They also last forever and are easy to clean.
[mgio2p1] (score 7, diepte 0) I used to wear dress shoes but then I stopped caring. ASICS and I’ve never looked back.
[mgiotq0] (score 5, diepte 1) my years in retail that’s all i wore. nothing comes close imo. perfect heel drop too.
[mgipuvn] (score 3, diepte 0) I wear Clarks. Super light and comfortable as hell. Also, look pretty nice.
[mgj1cra] (score 3, diepte 1) Me too. No soft shoes. I wear Sanita clogs with compression socks.
[mgitxcs] (score 3, diepte 0) Ultraboost, brooks adrenaline gts, hoka bondi 8
[mgivdt9] (score 3, diepte 0) Hokas or get Nikes
[mgix9ey] (score 3, diepte 0) Cole Haan! A little bit on the pricier side but worth it for the style and comfort.
[mginixa] (score 2, diepte 0) I’m 59 and have always used Rockport shoes in my standing jobs.

https://preview.redd.it/0k3y1rsl6ane1.jpeg?width=2048&format=pjpg&auto=webp&s=c575df88a7ec0bad6727c5808b7018bc3ff86191
[mginl74] (score 2, diepte 1) https://preview.redd.it/gfiwjiin6ane1.jpeg?width=2048&format=pjpg&auto=webp&s=485498d82fbeec3a8db008fe8e13a1e3377ea0b0

I have these in a couple colors
[mgkrdnh] (score 2, diepte 2) Me too. I always wore Rockport shoes. Dressy ones
[mgkcz8a] (score 2, diepte 1) I'm currently wearing Asics. Also wearing compression socks makes a world of difference.
[mgipuxp] (score 2, diepte 0) Altra. I like the Escalante but you may prefer a different model. Lems for some dressier options. I’m a huge fan of shoes with a foot-shaped toebox and some cushioning for long days at work. For shorter days I can get by with cheapie Whitin wide fit (Amazon find) with a Northsole insileyfor a bit of cushion. I prefer a zero-drop shoe, better for my lower back.
[mgjh2jl] (score 2, diepte 2) Exactly this!
[mgivoh4] (score 2, diepte 0) Figs and NB did a collab a few months ago i got them around Christmas and they’re really comfortable and only $120 or so
[mgix9mv] (score 2, diepte 0) Why is the profession all about this professional look? Not saying you shouldn't dress appropriately but it feels a bit much.
[mgj3rzx] (score 2, diepte 0) Red Wing King Toe Boots with composite toes when I wear dark jeans. Vintage Doc Martens steel toe electrical safety shoes for everything else. I’ve tried sneakers but they end up hurting way worse at the end of the day.
[mgj4vol] (score 2, diepte 0) Nike basketball shoes. Currently wearing the Giannis Immortality 2s ready for a smooth 12 hour shift 😎
[mgjjcp4] (score 2, diepte 0) Try shoes from the brand FitFlops! It has never failed me!
[mglkmtn] (score 2, diepte 1) I love my Docs
[mgkf9fg] (score 2, diepte 0) I'm a Hoka girl. I have terrible feet and those worked so well for me.
Also did 8 to 10 miles a day at Disney with zero issues with these
[mgkx9ob] (score 2, diepte 0) \+1 on Hokas but they don't last long
[mgn8bw7] (score 2, diepte 0) Big fan of my all black Hoka Bondi SR. They blend in without screaming “I’M A SNEAKER”. If any assholes in HR give you shit about it, get an ADA accommodation filed.
[mgm5yza] (score 1, diepte 1) Me too I’m 57.
[mgj2cf8] (score 1, diepte 1) I found the same thing doing long distance running. Soft cushiony soles gave less support than stiffer ones., and made my feet hurt.
[mgj636d] (score 1, diepte 0) For many people that throbbing feeling of foot fatigue is most effectively alleviated by arch support, especially if they are already wearing quality shoes.
[mgjbi8h] (score 1, diepte 0) Dansko
[mgjc5sl] (score 1, diepte 0) There are shoes and there are Ecco. You will never go back to regular shoes.
[mgjd60m] (score 1, diepte 0) We sold Dr Comfort, and they were the staff’s go to shoes. Unfortunately they’re kinda expensive unless you’re a vendor.
[mgjjtab] (score 1, diepte 0) Hoka Clifton, Asics Gel Nimbus, Adidas Ultra boost, Cole Haans
[mgjjusa] (score 1, diepte 0) Sketchers arch support, Doc Martens.
[mgt5xqj] (score 1, diepte 1) Sketchers make some comfy shoes
[mgjpnau] (score 1, diepte 0) Superfeet inserts
[mgjzyvb] (score 1, diepte 0) Ons or Eccos if you want a leather shoe, both excellent support but On is my go to brand for comfortable sneakers to stand all day.
[mgl03kq] (score 1, diepte 0) I like Orthofeet.  Reality comfortable great return policy. Good price compared to most "good " shoes.  They have some really cute options.  I even got some fir my husband and he loves them.  They are on libe only but free shipping and returns
[mgm6b0a] (score 1, diepte 0) You can do zcoil if your knees are severely hurting. It has a huge spring.
[mgmw4xh] (score 1, diepte 0) dress shoes - ecco
[mgnb5r6] (score 1, diepte 0) Cole haan dress shoe with a sneaker bottom. Love them. Feather light and still stylish AND comfy
[mgzeikj] (score 1, diepte 0) I used to work at an Amazon warehouse and walked approximately 12,000 steps per day. My feet were in so much pain, I almost cried after every shift because of how much it hurt to walk. I’ve tried so many shoes from Nike, Orthofeet, Kuru, Adidas, Hoka, etc. and none relieved my foot pain. 

I came across the barefoot-style shoe culture and decided to try out a pair of Xero’s. I average between 17-24,000 steps now at my hospital job and I have zero pain whatsoever. The specific shoe I wear is the Xero Prio Neo, but I also have their HFS and Glenn shoes that I wear as well. 

I highly recommend looking into and trying a barefoot style shoe.

=== THREAD 16a2ry9 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2023-09-04  SCORE: 18  REACTIES: 37
TITEL: Feet hurt so much outside of work
POST (source_id=post):
Has anyone else experienced this? I'm 34, wear Birkenstock at work without any pain. But outside of work, walking around in sneakers is absolutely killing my feet. What's the deal?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jz54ll4] (score 22, diepte 0) I've been dealing with this for about a decade. I'm 36 now. I buy old people shoes and dr scholls inserts. I have kitchen clogs and I have inserts in those too. I basically can't walk around without shoes or slippers on anymore. I look like an 80 year old man walking around.
[jz57qen] (score 14, diepte 0) Plantar Fasciitis. Home remedies are available, long story short, orthotics.
[jz5pemu] (score 13, diepte 0) Story time titled things I wish I knew 20 years ago:
Foot pain edition:
Go to a podiatrist. They can refer you to get orthotic inserts. Also, non narcotic joint pain relief. 

And just because someone else may need to hear this, don’t walk on the heel of your pants. It can make all the things hurt.
[jz58cc1] (score 10, diepte 1) I’m 45, in kitchens since I was 17. My 7yr old likes to tease me because she says I walk like a penguin when I get home. Hunched over and shuffling.… Older guy at work finally bit the bullet and bought orthotics and he says it’s changed his life so much for the better.
[jz5dz7s] (score 8, diepte 1) A strassberg sock (night brace) healed my PF after 2 weeks of use.
[jz5iumn] (score 7, diepte 0) I was having foot pain all the time. Switched to xero's non slip shoes. They're minimal/barefoot. Took some getting used to but my feet are in much better shape these days. Not sure it's for everyone as many seem to benefit from othodics/more supportive insoles but I love my kitchen shoes now and have switched to wearing exclusively barefoot shoes all the time.
[jz590fc] (score 6, diepte 2) It's literally a life saving purchase. I was in agony and just getting expensive kitchen shoes did not do the trick. I'll probably start wearing compression socks soon too.
[jz6hszf] (score 6, diepte 3) Also something I realized that I was seriously neglecting while I worked in kitchens is that I did no exercise or stretching. Make sure to stretch your legs at the end of the night, maybe buy something like a polo ball and roll under your foot sole. Physical therapy is important as you age, working in straining conditions.
[jz5lacj] (score 5, diepte 2 OP) 😮😮😮 wow looking into this now, thanks
[jz5j0km] (score 5, diepte 0) I got a pair of birkenstocks from when i was in kitchens all day, they were super nice.

Recently got a pair of New Balances. 

Oh. My. God.

These are easily the best shoes I've ever owned. I prefer them to bare feet!
[jz5vzai] (score 4, diepte 1) Sneaker head here, new balances are some of the most comfortable shoes to ever bless my feet
[jz9xh9w] (score 3, diepte 1) Shoes for crews has a baller new balance non slip *chefs kiss*
[jz5uxpn] (score 3, diepte 0) When I've told people that getting proper orthotics changed my life I'm not exaggerating. I spent $135 on them about 7 years ago, and they have been in every pair of work shoes I've owned since then. I have very high arches that have been collapsing over the years. My non-work shoes are Keen hiking shoes meant for high arches, Keen hiking shandals, and a cheap pair of flip-flops that have been worn to my feet. When I'm at home I'm barefoot a lot of the time.
[jz5vzg4] (score 3, diepte 0) Hoka non slips. My birks have been gathering dust in the closet since
[jzbqnxv] (score 2, diepte 4) This, super important. At 42 the line starts hitting different, and stretching daily is keeping me better off than a lot of people. I pre shift stretch as well, loosen up.
[jzjkn19] (score 2, diepte 5) “So how long do I keep up this stretching routine?”

“Oh, no. This is just something you do now until you did.”
[jzjkiur] (score 2, diepte 4) Two tennis balls tied up in a sock. Excellent for legs and feet. 
Also, You’re welcome for the thousands you just saved on chiropractics for that upper back drafter spine
[jz5ebzr] (score 2, diepte 0) My foot issues came from how I was sleeping. Work was merely a symptom.
[jz602uq] (score 2, diepte 0) It helps if you don't care how you look. I just wear my Danskos everywhere. That's my only pair of shoes. Hopefully they last at least a year or two before the holes get too big.
[jz64ibi] (score 2, diepte 0) Barefoot/minimalist/grounding shoes are the way cuz! We're never going back to "normal" shoes.
[jz64mqf] (score 2, diepte 0) Been out of the biz for LONG...but what helped me was coming home showering and putting my feet up...every night elevate. Not a doc but a guy that used to pull 4-5 doubles a week.
[jz6bg36] (score 2, diepte 0) People are gonna hate, bit the only thing uglier and more comfortable than birkenstocks are Crocs for the kitchen
[jzmnckj] (score 1, diepte 2) The velcro on the brace drove me fucking nuts. If I'm thinking of that same ol' big plastic thing.
[jzmnr9t] (score 1, diepte 3) A sock with a strap, but yes has velcro at the top. Maybe you didn't have the right size.
[jzw0z44] (score 1, diepte 4) Hmm mine is like a foot long 3 inch wide L shaped brace that you put on the front of your leg, it has straps that go under your foot and around your calf to hold the pose. Suuuuuucks. Bulky as hell and I toss all night, and yeah the straps are like 2 inch thick  and it's pokey plastic city....

A sock sounds like a fucking dream.

Been using the thing less than I should for how annoying it is. Also takes up like a square foot of space. Not a big deal but it's not convenient for like a night table or whatever.
[jzwb3dz] (score 1, diepte 5) Yes! Same concept, holds your foot in the L shape and is still comfortable to wear.
[jz5w28m] (score 1, diepte 0) I (38m) am a long distance hiker. One of the things I swear by are wool socks combined with wool sock liners. I’ve tried lots of insoles, and none of them give more comfort and support than a pair of wool sock liners. Good luck
[jz5ymhu] (score 1, diepte 0) Go to a podiatrist and get your feets checked out and buy the best insoles you can afford
[jz68alg] (score 1, diepte 0) Plantar fasciitis - get a lacrosse ball and massage your heels, buy supportive shoes 👍🏼
[jz88tla] (score 1, diepte 1) I’ve never worn birks but crocs literally changed my life. I’m a woman so most of our shoes aren’t comfortable anyway. But crocs, I don’t care how ugly they are, they’ve change me life lol
[jz6ex4u] (score 1, diepte 0) Heard. I have bad bad bad bad feet. Flat as a board with knee problems that make it worse. When I have to run to the store I have to change my shoes from Klogs to sneakers because I'm walking at a different pace outside the restaurant and without the ankle support from sneakers I can't walk on the street. Walking around the kitchen and standing for hours at the same station isn't a problem.
[jz88gud] (score 1, diepte 0) Saaaaame. I have work crocs and home crocs. I always wear either crocs or extra padded shoes while walking around at home. In fact, unless I’m actively dressing up, I wear my crocs. They’re the only comfy shoes I’ve ever worn. That’s definitely helped the pain. Add to that a lot of soaking in hot water with epsom salt and I’m just starting to find some relief.
[jz8m1jp] (score 1, diepte 0) Wide shoes. Wear crocs, everywhere. Off road crocs, snow crocs, water crocs, street crocs. Crocs. Crocs. Crocs.
[jz8m9jp] (score 1, diepte 1 OP) I know it's the truth 😭 looking at my AF1s busting at the seams, I know it's the truth. God damn it!
[jz9sgks] (score 1, diepte 0) I also experience this l. I was recently given a pair of teva's for outside of work and they have done wonders for my pain.
[jza00x0] (score 1, diepte 0) I'm 31 and was out of the industry for 3 years, but came back and got foot pain within 6 months of coming back. I can't afford to go to a podiatrist at the moment, but I've found that resting for a bit when I get home (fully laying down with my feet elevated) and using insoles in my shoes has helped a lot. I live in Vans/Converse and combat boots when I'm outside the kitchen, and throwing some insoles in those bad boys has made my life sooo much better

=== THREAD 1r06xsq ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-02-09  SCORE: 12  REACTIES: 37
TITEL: Best shoes for flat feet?
POST (source_id=post):
Hey everyone. For the last year I've had these "wart-like" scabs just appear on my foot that caused an incredible amount of pain everytime I would step and or put pressure on them. I went to a podiatrist to see what was up and he told me that what I have is a bone related thing and I'm too old for it to be fixed. It's not a wart but I'll have to keep coming back to get it treated and cleaned up. Anyways. He gave me some pads to use that stick on my feet because I walk a little crooked, that area is a hotspot so the pad would help me not put pressure on it. Because my feet sweat throughout a 13 hour workday I ended up losing the pad mid shift and didn't even realize till I was going home so those don't help. With that being said he told me that GDefy has good kitchen shoes and I went to do some research and found that the Birkenstocks Profi-Burki are good shoes and so are these Skechers shown above. Does anyone know if these shoes are good for my condition (flat feet, cushion, arch support etc.) 

Thanks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o4gfhvx] (score 15, diepte 0) Hoka bondi wide fit with super feet inserts from Amazon
[o4hhyhj] (score 13, diepte 2) For real, most dishwashers aren't paid enough for that
[o4gefyi] (score 12, diepte 0) I am a long distance runner (marathons, ultras), and I've worn those birkies for recovery shoes for 20+ years. They feel amazing, and they never wear out. I've had 2 pairs in those 20+ years. Also, you can put them in a dishwasher to clean them.
[o4glyrq] (score 11, diepte 1) Please dont do that
[o4gbeo9] (score 4, diepte 0) I have extra wide flat feet, and the profi is what I wear.  I have to go one size up due to being wide. They are super lightweight and fatigue is reduced because of that. It does take a little bit of time to get used to as they are very firm with little to no cushion or give at all.  They train your feet to them in my experience.  They dont breath the best but they do not absorb water like a cloth shoe. Side note, I'm not the biggest fan of the 2.0 version. Im sorry I do not know about your other condition to give any insight.  Hope this helps a little.
[o4hn0w2] (score 4, diepte 2) They are dishwasher safe. Been cleaning them in the dish machine for 15 years.
[o4grgwb] (score 4, diepte 0) Dansko 80602020239 Professional Black Cabrio Stapled Clog 39
[o4hkrmm] (score 3, diepte 1) I’m so jealous. I used to love my birkis but they started making my feet sweat a lot and I developed a rash. I was wearing socks with them too. For whatever reason whether it be the  sweat or the contact with the material itself, I had to stop using them
[o4he9is] (score 3, diepte 1) 1000000% agreed, clogs hurt my feet and legs and all other shoes stretch out quickly.
[o4gaoc5] (score 2, diepte 0) Altras have some very comfortable shoes too. The Torins are super soft and have lots of padding.
[o4gx56f] (score 2, diepte 1) I'm an Altra Torin fanatic myself. I have very shallow arches and I'm just so much more comfortable in zero-drop over long distances, and that wide toe box is a game changer. Only problem is that I'm not sure if they come in non-slip.
[o4gea5o] (score 2, diepte 0) I highly suggest Superfeet insoles with whatever type of shoes you buy. Fleet Feet, or another reputable company, can help with custom orthotics.
[o4gkch1] (score 2, diepte 1) Yea I’m 38 years old, worked 12 hour days on just straight concrete and superfeet made it bearable
[o4ij7r5] (score 2, diepte 1) These are good but wide really means wide with Hoka. I have wide feet & usually shoes that advertise as wide are still a little snug for me. I got these in an extra wide to be sure. The shoe fits but it feels like my foot’s rattling around in there. Should have just done regular wide. Something to keep in mind for other Fred Flintstone mfs out there like me.
[o4gr3c2] (score 2, diepte 0) I'd go with just about any shoe over the sketchers. I bought a few pairs because of a discount through my health insurance and they never lasted more than 3 months. Hoka lasted 2 years although im looking for something else currently. Just dont go with the sketchers
[o502540] (score 2, diepte 1 OP) Are they really that great? I've seen good and bad reviews
[o4il19w] (score 2, diepte 0) I bought a pair of profi burkis and they lasted me about 4 months before one cracked in half. They were also not that comfortable for me personally.
[o4g84c4] (score 1, diepte 0) What is your shoe size and width?
[o501q4z] (score 1, diepte 1 OP) In crocs I'm a 13 in sneaker a 15. I'd say a medium width
[o501nxe] (score 1, diepte 1 OP) Thank you. The more cushion the better and I guess I could add a cushion to it. Have you owned croc bistros? If so How are they in comparison?
[o505ava] (score 1, diepte 2) I have not.  As for cushion, I find that there is not much room for extra cushio.
[o4gc35e] (score 1, diepte 0) I have flat feet and recommend Birkis for everyone.  I'm only on my 3rd pair in ~12 years. They last forever and retain their non-slip tread.  
It sounds like you have plantar warts, but I am sure your podiatrist knows more than me.  If they are plantar warts, you can just pop them off for immediate relief.  They will eventually go away.
[o5014kl] (score 1, diepte 1 OP) Thank you
[o4jkvs1] (score 1, diepte 3) Yeah, old dishie of mine would do that at the end of the night. He would also do so right before cleaning the machine out and running it through without any rack to flush it out.
[o4in2mz] (score 1, diepte 2) Agreed. I wear a size 14.5 wide and they fit my feet perfectly. I also like that the shoe with the super feet inserts forces you to walk with good posture comfortably
[o4k5jxh] (score 1, diepte 1) Non slip?
[o4kk0yu] (score 1, diepte 2) Yes just look for bondi sr in black the sr is slip resistant and they are very effective
[o500bvd] (score 1, diepte 1 OP) Really that good? I heard hokas aren't the best. How long have you had them?
[o51csyw] (score 1, diepte 2) The ones I'm wearing are 1 year old with super feet insoles. I work 55-75 hours each week as an exec sous tread is fine not flattened out and the bottoms aren't speaking like muppets so I have at least 6 more months yes they are expensive but fuck me if I'm ever going back to sketchers. Birkenstock hurt my feet and any clogs make me feel like I'm dutch which is absolutely unacceptable to me.
[o50lylx] (score 1, diepte 1) Super feet is my personal GOAT.
[o5017d6] (score 1, diepte 1 OP) Which hokas? And how were they?
[o50vimc] (score 1, diepte 2) The Hoka bondi. They took a long time to break in but they are pretty well made. 180$ is a lot but I feel like I got my monies worth.
[o505rrz] (score 1, diepte 1) These break my freaking ankles.
[o5061dd] (score 1, diepte 2) They used to until i got used to them.  Honestly,  the tile floors plus these shoes are evil if you dont loft your feet enough
[o4gsj5x] (score 1, diepte 0) I bought those sketchers and quickly donated them. They were horribly uncomfortable even with my custom orthotic insoles. I tend to just get the same pair of Keen shoes with the composite toe. They last at least a year, even though I drag my feet all the time.
[o4h08bd] (score 1, diepte 0) Croc bistros
[o5021we] (score 1, diepte 1 OP) That's where I've been for 3 years I need something new.
[o4h1w3q] (score 1, diepte 0) collapsed arches here, Bondi SR are the best imo for flat feet imo.
[o505rcj] (score 1, diepte 2) i’ve worked in kitchens format years an now in a warehouse for the last ten years. as someone with collapsed arches, it’s the only shoe i wear outside the house. 

that being said, there’s a couple things about them that after three years of every day use have begun to fail. the inside heel foam padding for one. but again, it’s been after years of using them.
[o4h5fqk] (score 1, diepte 0) I found them really uncomfortable personally. My feet hurt so much more when wearing them
[o5022pa] (score 1, diepte 1 OP) Which ones?
[o5w8urp] (score 1, diepte 2) The Birkenstock kitchen clogs. They’re hard and the insoles don’t break in the way their sandals do. I went back to kitchen crocs and my feet are happy again
[o4h750z] (score 1, diepte 0) These are great because you can put an arch/metatarsal support sole in there.

Be weary as the quality of these has gone back and forth. The ones from amazon have been known the randomly break. Its make of polyurethane and if its not active, it will break. Which is why I try to only order direct from Birkenstock. 


Ive used about 6 pairs of these
[o4hbofw] (score 1, diepte 0) Hard no on the Skechers plus they now glue the insole to the shoe so it is real difficult to replace, go with the Berkie's, my friend.
[o4hjf17] (score 1, diepte 0) Dansko I’ve heard nothing but great things. They’re an investment add will give you some height but your feet and back will thank you! Don’t do crocs the non slips grips will eventually detach. They’re your feet, invest in them!
[o4hldz2] (score 1, diepte 0) I’ve got a wide, flatish foot and quite like the Super Birki. The support is pretty aggressive and doesn’t have much cushioning so the first few days might be painful but once you get used to them they’re great.
[o4hnhqx] (score 1, diepte 0) I'll go along with everyone else and say that you really need good, supportive, insoles.  I use Pinnacle Powerstep brand that I get from Amazon.  Take a look at SRMax.  They have a lot of different styles and brands and are all slip and oil resistant.
[o4hx1dg] (score 1, diepte 0) Ive got flat feet and ive noticed that the shoes dont matter as much as the insoles do
[o4i054r] (score 1, diepte 0) > he told me that what I have is a bone related thing...


Bone spurs.


Dr Scholes make some serious insoles for over-pronators/flat feet that'll go in any shoe/boot. I'd give you the name of them but I buy them from my local running store and don't have the packet handy.


Just look for whatever their maximum support option is.
[o4i59u7] (score 1, diepte 0) Doc Martens. 

Chelsea boots for work. Mid calf for protests and winter in general. 

Ain't nothing like them.
[o501c0m] (score 1, diepte 1 OP) Boots are too heavy and big. I've tried Chelsea boots not for me
[o4i7vpf] (score 1, diepte 0) Crocs
[o4ihloc] (score 1, diepte 0) Leather kitchen birkies are my favourite
[o4mskom] (score 1, diepte 0) Profi birkis were incredibly painful to break in, then gave me about 9 months of amazing wear before they cracked and my feet got soaked whenever it rained or the floor was wet. 


Doc Martin Chelsea's are ok, but qc is questionable, no 2 pairs fit the same. 


Back to Croc bistro pro for me, maybe one day I will find a better feeling shoe, but I can usually find them for about 45 bucks and they last a couple of years.
[o500788] (score 1, diepte 1 OP) Yea you aren't the first here to state that they break after a while. My croc bistros don't help my situation so i need to find something new

