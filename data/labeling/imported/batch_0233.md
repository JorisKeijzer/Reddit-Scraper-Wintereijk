# Label-batch batch_0233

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
Schrijf het resultaat naar `batch_0233.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1xaalyf, 1d0ij0f, x3g0ms, 1nv8qls, 5hea7n).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1xaalyf ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-10-19  SCORE: 4  REACTIES: 47
TITEL: Winter slippers for indoors
POST (source_id=post):
What are the go to slippers for men?

I’m quite heavy on my heels and suffer from very cold feet which isn’t helped by cold concrete based floors. 

So I’m looking for something with a decent sole, closed back and indoor only. 

Mainly for winter. 

UK please. 

I had a pair of Ugg Ascots but the rubber in the heels collapsed and the rubber midsole split and the heel part came off. And the sole has gone very shiny and slippery. 

I’ve tried repairing them with insoles, but I have accepted that they are dead.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[phsbnri] (score 24, diepte 0) Glerups from Denmark are fantastic. I would consider the rubber sole over the leather bottom as it is a little heartier and will hold up to the concrete floors. There should be several retailers in the UK that carry them. Glerups makes slip-ons, shoes and high top versions of their felted wool slippers so there are a lot of options.
[phsbark] (score 15, diepte 0) Glerups?
[phse9fy] (score 5, diepte 0) I love my glerups.  Not bifl but long lasting.
[phsoeg8] (score 4, diepte 1) Got a pair of these about 3 years ago and they've held up where other slippers have usually died within a year.
[pht01wj] (score 4, diepte 1) the felted wool does compress over time where your heel strikes, so if OP is heavy on the heels that spot will flatten out faster than the rest of the slipper
[phsf5t2] (score 4, diepte 0) I love my haflinger felt clogs. They have a good sole and supportive cork footbed. I have the open back version (torben) but they do make a closed back version (buffalo). Easy to buy in UK from shoegarden.
[phstf7y] (score 4, diepte 0) Sheep leather slippers with the wool on the inside will be the warmest slippers you can find.
[phtvem8] (score 4, diepte 0) I wear Birkenstock Boston clogs at home all day all year round. They are miraculous, being cool in summer and warm in winter. Cork sole sculpted to the shape of your foot. They do not have backs, so warm socks might benefit you in winter.
[phv46q1] (score 3, diepte 1) Yep. I got mine from house of bruar
[phsura3] (score 3, diepte 0) I highly recommend Western Mountaineering standard down booties. Down filled and warm from the time you put them on to the time you take them off.
[phv8bo6] (score 3, diepte 0) Celtic & Co. Made in Cornwall and I love mine. I have the normal sheepskin slippers which have the bonus of being machine washable, and I also have the Aqualambs which are waterproof. They offer a repair service, too. 

My dog chewed a small hole in the toe of mine so I am just about to sew a patch on!
[19rhb959lkntx] (score 3, diepte 0) Hear me out... Thick wool socks and a pair of Crocs (I have knock-offs). Heaven. Regular slippers, no matter how expensive will be worn out in 2-3 years.
[phx0o8k] (score 2, diepte 1) I also recommend Glerups. They're natural wool so I find they don't go smelly like synthetics.
[phyi8g5] (score 2, diepte 1) Not anywhere close to BIFL, at least in my experience. If I’m lucky I can get maybe a little over a year of use with them before I start getting holes in them. With that said, I also WFH and wear them (indoors) for many hours a day, so they get a lot more use than the average case, but OP mentioned using them a lot in the colder months, so buyer beware.

A real shame too, because they are extremely comfy and very nice as house shoes other than durability.
[phsg0lw] (score 2, diepte 0) The heavy on heels bit matters more than the brand here. Haflinger has a firm cork footbed, some people love it, some bruise through after a long day. Glerups with the rubber sole is softer underfoot but thinner, so on cold concrete you feel it come through unless you add a wool insole. Working from home all day, maybe try both and keep the one your heels forgive. It's heel strike that killed your Uggs and it will kill the next pair the same way if you don't factor it in.
[pht5thb] (score 2, diepte 2) Fair enough. Giesswein Dannheim is the closest I can think of, boiled wool upper with a chunky rubber outsole and proper ribs, not the flat sole on glerups. Rohde does similar in the UK through John Lewis, grippy treaded rubber. Both last better than Ugg Ascot in my experience because the rubber is thicker. One warning though, the midsole on most of these is still foam and foam always collapses under heel strike eventually. If you want it to really last look at a vulcanized sole, Haflinger Grizzly for example.
[phxz6rg] (score 2, diepte 4) Good call for your use case. The Grizzly Buffalo has a one piece vulcanized rubber sole, not foam, so heel strike won't collapse it the way it did the Uggs. One heads up, the cork footbed is firm at first and takes about two weeks of daily wear to mould to the foot. If you want to speed that up or get more cushion on cold concrete, a wool insole on top helps a lot.
[19rjsjr9ku5cy] (score 2, diepte 8) That's the usual pattern, the uppers outlive everything under the foot. So for the next pair I'd look for one with a removable footbed. Then when it packs down you just swap in a cheap wool felt insole each winter instead of binning the whole slipper. On cold concrete that layer under the heel matters more than the lining anyway. Hope the Buffalos work out.
[phsh900] (score 2, diepte 0) Vibea
[phsib6s] (score 2, diepte 0) [I love these](https://burkeandwillsaustralia.com.au/product/woolly-boots)
[phuzba7] (score 2, diepte 1 OP) If only they were available in the UK. Looks to be Aus centric at the moment, but thanks for the recommendation.
[phuzef6] (score 2, diepte 2) Ah dang! 

Maybe one of those parcel forwarding companies?
[phsq139] (score 2, diepte 0) Thermoball are pretty nice. If not then Fjallraven have some too that are high cut
[phthj8k] (score 2, diepte 0) Haflinger cork soled clogs. They are incredibly comfy and temp regulating. But ugly as hell imo.
[phu9cfg] (score 2, diepte 0) Berkinstocks. Nice slip on pair
[phud3tb] (score 2, diepte 0) Not BIFL, but my best result so far are bog standard Marks and Spencers...
[phus3qj] (score 2, diepte 0) No idea if they are bifl but north face thermoball might be perfect for you
[phuvdji] (score 2, diepte 0) I love these: [https://www.baabuk.com/](https://www.baabuk.com/)

There are several models you can get, but they have replaceable insoles and are very well built. Not sure if they're BIFL, but they should last you a while...
[19rgot8gj617m] (score 2, diepte 0) Giesswein slippers are the best.
[phsaflp] (score 1, diepte 0) I usually wear the thick cushioned Darn Tough work socks around my house. Waiting on responses because I'm also interested in what people have to share.
[19rgg3o4ej541] (score 1, diepte 2 OP) Thanks. I also WFH so they will get a fair bit of use in anything that isn’t summer. 

I had to accept this with dog walking shoes. 2000km a year just kills any shoe.
[phsh9y8] (score 1, diepte 1 OP) Thanks! I’ll check out both. Ideally I want something that does have ribs like the uggs
[phuy9zm] (score 1, diepte 3 OP) Sorry!! Doesn’t have the internal ribs!! 

Damn autocorrect late at night!
[phuz8eo] (score 1, diepte 3 OP) I think I’m leaning towards a Halflinger Buffalo at the moment.
[19rgg0obks9ep] (score 1, diepte 5 OP) Thanks. It was the inner sole and mid sole tat totally collapsed on the Uggs. They are just EVA foam. 

The glue came off, they split and compressed.
[19rgkzk0pkech] (score 1, diepte 6) Yeah that's the usual EVA story. Feels great for a few months, then it packs down and the glue lets go. Cork and rubber age a lot slower. One tip for the Buffalos, if they get damp let them dry at room temp and not on a radiator, heat is hard on cork and glue. Out of curiosity, did the sheepskin lining in the Uggs hold up or was that worn flat too?
[19rjgmzfzjkpw] (score 1, diepte 7 OP) The uppers and lining on them are great, as are the soles, but the mid sole died a horrific death as did the inner sole. The sheepskin lining on the inner sole did not do well. 

I only wear them inside though and always with socks.
[19rjuuffv2e1v] (score 1, diepte 9 OP) Thanks, I’m considering cutting out all the mids and just putting in some memory foam insoles on it.
[phuycrb] (score 1, diepte 1 OP) I’ve not seen these. Checking them out!
[phuzcdc] (score 1, diepte 1 OP) I’ll check them out!
[phuyhgo] (score 1, diepte 1 OP) That’s really great! Thanks! They seem to be halfway between rubber and leather soles.
[phv9vgl] (score 1, diepte 1 OP) Thanks! I’ll check them out!
[phvl388] (score 1, diepte 0) I loath them but have given into Crocks and a pair of thick socks, best of both worlds.
[phx8roo] (score 1, diepte 0) Drapers of Glastonbury their shearling slippers
[pi070x8] (score 1, diepte 0) Haus slippers hands down!
[19rgfde1lr2jp] (score 1, diepte 0) I found a pair of Ugg boots that are so warm, I can only wear them during cold weather, AND I'm not moving around too much. Otherwise they make my feet too warm.
[19rhcmtd0ew82] (score 1, diepte 1 OP) Sadly the dog loves to take Croc’s outside and throw them about. I’ve managed to stop him taking slippers, but the Croc’s are a different case. 

Weirdly if I wear thick socks my feet actually get colder!!

=== THREAD 1d0ij0f ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-05-25  SCORE: 4  REACTIES: 47
TITEL: Flip flops/sandals that won't kill my knees
POST (source_id=post):
So I've been wearing the same flip flops for 15 years. Not the same pair of flip flops, but I rebuy the same flip flops every few years. I've been wearing this shoe since I was 9 years old. However, I'm 24 now and my knees are really starting to kill me and most of the people in my life agree that it's probably from wearing the same flimsy flip flops every day for 15 years. And honestly, Crocs discontinued these flip flops 10 years ago and I'm getting tired of hunting them down on eBay. I'm incredibly attached to these flip flops but I think it's time to finally let them go. 

Does anyone know of a place to buy sandals that will last more than a few years, provide good arch support (I take long walks every day) and look kind of nice? I'm a woman btw if that affects recommendations. I'm too young to have this much knee pain haha. Any recs would be so helpful, I'm a little overwhelmed after wearing the same shoe most of my life

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l5nj2cq] (score 23, diepte 0) You should really take your knee issues up with a doctor or a physical therapist. That's not normal. Lots of people in the tropics wear sandals their entire lives without knee issues.
[l5nhs1m] (score 14, diepte 0) Another vote for Birkenstocks. I kinda didn’t care for them until I tried a pair on. I’m sold. I have arthritis in my hips and back (multiple back/neck issues) and these keep me on my feet better than any other brands.  I also have an old school pair of Teva water sandals that have stood the test of time and wear nearly as well. Both brands also run wider, allowing your feet to expand.
[l5nun1i] (score 9, diepte 0) I like Olukai flip flops.  good arch support and they hold up well.
[l5oeqfu] (score 6, diepte 0) Rainbow Double Layer Classic Leather w Arch Support flip flops. This will be my fourth summer with the same pair, good arch support and good cushioning. I have plantar fasciitis and these don’t cause me any problems.
[l5naly6] (score 5, diepte 0) Birkenstock
Chaco


Both have actual foot beds with support. Each foot and person is different so you may want to talk to your doctor or go to a really good show store where they know what they are doing.


Also, why? 


What 24 year old healthy person has bead knees? And further more who doesn't have any reason to wear other shoes?


Things like jobs, sports, weather, for Al settings usually require something other than flip flops.
[l5naecg] (score 3, diepte 0) [try these](https://www.oofos.com/)
[l5ne2b3] (score 3, diepte 1) Good advice and while not BIFL, both chacos and birks last a long time. 

I wear my chacos almost everyday in the summer, occasionally on long hikes, and I typically get about 6-7 years of wear.
[l5nv0o5] (score 3, diepte 0) Chacos are better for my back than rainbows.
[l5ojaw8] (score 3, diepte 1) Yes! These are the only sandals I’ve ever encountered with adequate arch support.
[l5ndk7c] (score 2, diepte 1) Oofos are pricey, but so comfortable. 

The ones you link are not a traditional flip flop shape, which is probably pretty important.

OP, one of the issues with traditional flip flops (strap next to big toe), all of them, is that you have to walk with your feet pointed out, like a penguin. It has to do with how the shoes are attached to your feet.

Seriously, watch people walk in them, this is hell on knees. Ask any physical therapist.
[l5nckv8] (score 2, diepte 0) I love my Rockport Ramonas (I don’t think they are BIFL - but they seem repairable).

I do think you might want to see a physical therapist, if you’re able - there might be exercises or stretches you can do to help your knees. (I was almost talked into custom orthotics once, when what I needed was stronger core & glute muscles!)
[l5nee09] (score 2, diepte 0) Teva Voya flip flops. Great arch support, cushioning, and they aren’t very expensive. I love them.
[l5nwfnh] (score 2, diepte 0) I worked in a quality comfort shoe store for several years. 

Birkenstock's are good but require a lot of break in and are very aggressive in the arch, not for everyone. finn comfort, think, and naot all also do cork footbeds but are less aggressive, some have replaceable footbeds. 

I would suggest keens as the most long lasting shoes I have experience with. I have a pair of Tevas which I like. Vionic is good especially if you want to stick to flipflop styles. Dankso is another brand I like a lot. 

Some of this really depends on the style you want. Regardless I recommend going somewhere in person to try on as many as you can. when you first switch to more supportive shoes your feet and legs will be sore from using different muscles but the shoes should not hurt. 

Oofos look nice but I have not tried them and if they are TOO soft that can backfire for joint pain. brands I have experience that I would recommend: 

Casual (cork footbed): Birkenstock(very strong arch), Finn comfort, th!nk, naot

casual: vionic, dansko

Sporty: Keen, Teva, Choco(very strong arch) ecco( the yucatan), merrell, 

Dressier: dansko, naot, rockport, aravon, ecco,
[l5o7irs] (score 2, diepte 0) Vionic
[l5ooy7k] (score 2, diepte 1) Came here for this. It’s all about the double layer model. I have both single and double, i never wear the single layer because  of how insanely drastic it is between the two. Double is 👌🏽
[l5owtc6] (score 2, diepte 0) Birkenstocks have never been comfortable for me, dunno why. 

I love the Sperry Baitfish flip flip. They're non-slip top and bottom, comfortable and durable. I've got two pair I've been alternating between for five years.
[l5nfjj6] (score 1, diepte 3) I know, but my point is that a flip flop style may be contributing to the knee pain. I know this because I'm old and walk a lot, so it important for me to pay attention to my posture and form. Lots of personal research and some consultation with a physical therapist have caused me to believe that flip flops, even excellent one like oofos, should be worn sparingly. 

Sorry if my comment was confusing.
[l5nl142] (score 1, diepte 4) [hoka Aldo has some recovery slides](https://www.hoka.com/en/us/ora-recovery/?prefn1=group&prefv1=all-gender%7Cwomen)
[l5ndume] (score 1, diepte 0) Keen. Newport H2
[l5p0620] (score 1, diepte 1) Seconding Tevas. I have a pair that are at least 10 years old - they wash up very nicely and are super comfortable
[l5r97dc] (score 1, diepte 1) Seconded. Feet are made for walking. If you’re having knee issues you should talk to a doc. I have had plantar issues for years, even when I was young, and I had all the orthotic special molded inserts and everything and it’s only now that I’ve switched to barefoot shoes that my issues are improving. Anecdotal but just my two cents.
[l5npu34] (score 1, diepte 0) Teva or Hoka have been great for me.
[l5nqirk] (score 1, diepte 0) Crocs classic clog. Dozens of colors to choose from. Flip flops are brutal for long walks.
[muevs4r] (score 1, diepte 1) Crock classic clogs I can’t walk more than a couple blocks without getting foot pain, crocs flip-flops. I can use all day long. Their flip-flops are way better for long walking.
[l5nrujk] (score 1, diepte 0) Chaco's last forever and they can be repaired by the manufacturer. Teva's are great also. Tevas are incredible comfortable even for long distances but mine separated between the tread and soles after heavy use for a few months.
[l5o4nec] (score 1, diepte 1) Second this recommendation.  I really like the Olukai Ohana flip flop.
[l5rriea] (score 1, diepte 1) This. Olukai are my only sandals that I could wear for miles.
[opou3iw] (score 1, diepte 1) Came here to make the same recommendation.  I only buy Olukai Ohanas and have them in every color. They are fantastic!
[l5ppoww] (score 1, diepte 1) Oofos are amazing, but they are the oposite of BIFL, at least if you like the rockered-bottom thing they have going on straight out of the box. After 6-8 mo of light use, they flatten out to be normal, flat bottomed slides with decent arch support. We're coming up on another 6mo after that and they appear to not have changed at all since they went flat/stabilized, but they lose the rocker pretty quick.
[l5quka4] (score 1, diepte 2) Good to know.  How hard/soft are they? Do they have mchj arch support? 

Shoes, as a rule, are not bifl. Most have about a 300-mile lifetime, and even if not warn, the materials will degrade over time. There are exceptions,  but I alwYs explainedot to people like tires.  They are just a wear item.
[l5te2vx] (score 1, diepte 3) I have always found them to be very supportive but in the material when new to be positively cloud-like, which means that, especially combined with the rockered bottoms, they felt a little bit unstable when they were new. Like I said mine are a year or a year and a half in now so they have collapsed to the point where they look more or less like a normal slide style sandals and they've definitely they've definitely compressed but they're still very comfortable. A little bit of cracking is just now beginning to show on the decorative bit across the top of the strap.
[l5o35qz] (score 1, diepte 0) Clark’s
[l5obluu] (score 1, diepte 0) I love my Archies
[l5opk3t] (score 1, diepte 0) Scott's are the most hardcore flip flops I've ever owned. Tougher than my boots. Not too bad on your joints. Only issue is the rubber tends to pick up some smell when used heavily.

Use them to cross lava rock and acacia forests on the way to the beach. Only brand I trust to repel a 2 inch thorn.
[l5ozmnc] (score 1, diepte 0) Not sure about arch/knee support, but if you want comfortable, long lasting flip flops, look into rainbows. Supper comfy, they mold to your feet and last forever. Same thing for Birkenstocks if you want sandals!
[l5pe09f] (score 1, diepte 0) I've been prescribed custom orthotics since my teens. I over pronate. I can wear Birkenstocks and Chacos without orthotics and without knee pain, but if I am carrying a load, like backpacking, boots with the custom inserts are needed to prevent knee issues.
[l5pk05o] (score 1, diepte 0) You could buy quality shoes that are meant to be worn for long periods and not in orthopedic footwear.
[l5prgzo] (score 1, diepte 0) You probably first should see a podiatrist.
If he finds out that you need a special sole to fix your knee problem then it's not going to be helping to buy already a new pair.

You said you were buying Crocs. Maybe try a different material like with the Birkenstocks.

Really go see first a physio or/and podiatrist for your knee issue. Because at 24yo that's too early to have such an issue.
[l5qradn] (score 1, diepte 0) Off-topic but not really. I've had knee pain since I was about 21 and I would go to my doctor and they say "oh do these exercises" and that was all. It finally got so bad when I was 49 that I had to go to an orthopedist who told me that there was a surgery they could have done years ago that would've straightened it out and stopped not only the pain, but the progression. But no one told me about that surgery and because I didn't have it, my cartilage was worn away and now I have the knees of an 80 year-old. At 49, shouldn't be in this kind of pain or have these kind of knee issues. I was very very active and suddenly I can't do shit. Definitely recommend seeing an orthopedist.
[l5r3ljy] (score 1, diepte 0) I get lower back pain when i wear flip flops a lot. I think you might prefer "dad sandals" aka hiking sandals. Not suggesting this brand but something like this. They have much more support. https://www.adidas.co.uk/terrex-hydroterra-sandals/ID4269.html
[l5rqrdx] (score 1, diepte 0) Flip flops are soo personal! What works for some may not work for others. 

I like Crocs and had Athens or Capri style for years but both have been discontinued so I picked up the  [Crocs Classic Flip Flop](https://www.crocs.com/p/classic-flip-2.0/209402.html?cgid=women-footwear-flip-flops&cid=6UB)at Nordstrom Rack recently and they have been okay. They might be a little short (I am a 9.5W and got the 10, but I think the 11 might have been too big), but overall I can wear them all day and have no issues with them. Would I walk all day in a theme park in them probably not but for flip flops they are great. 

I also love Vionic Dillon which I have in a 10W. I have the prior year model (in pewter) and thankfully was able to find a backup as I don’t like the current “shine” model. 

I have tried Birkenstock (Hawaii EVA, and Gizeh) and neither worked as they were too narrow. neither Oofos or Fit Flops don’t fit my feet because the straps don’t work with my high instep; they push my foot backwards too much (it is odd to explain). I have two pairs of Arizona soft sole Birks that I like though. 

Rainbows I just could never get to be comfortable but my sister, and my daughter love them and can walk over San Francisco in them. 

I didn’t really care for Olukai either; my husband liked them slightly more than I did and like them more than Rainbow but when they needed replacing a few years back he went with the Flojos (from Costco).
[l5sppk4] (score 1, diepte 0) The only ones I have experience with are Oofos and I can heartily recommend them. They were my recovery shoes when I walked the Camino Frances. I had plantar fasciitis the entire time and often felt like whimpering at the end of each day's walk. Came home, went to the podiatrist, & she recommended Vionics. I'd be open to trying them but the Oofos are still rocking along (I have several pairs) Shoes are such an individual thing; I hope you can find some that help you. When your feet ain't happy, the rest of you ain't happy either!
[l5t09fd] (score 1, diepte 0) I love my Skechers for their arch support
[l5nefam] (score 0, diepte 2) If you follow the link you can get to the flip flop style.
[l5nl3mc] (score 0, diepte 2) Oofos were awful for me. Felt like I was walking on the arches of my feet. Couldn’t touch heels and ball of foot at the same time. Was like a see-saw. Hated them. Way too expensive as well.
[l5o0k5z] (score 0, diepte 0) I love the thicker soled fit flops. I can walk for miles in them!
[l5o3phg] (score 0, diepte 0) Only sharing this bc I bought them in a pinch when I forgot to pack shoes to wear to a pro baseball game after work - but sketchers make a sandal that has some kind of memory foam like surface and I love it lol. I've had them for like 4 years and they are starting to wear but I camp a lot and they get abused.
[l5o3puj] (score 0, diepte 0) Birkenstocks. They can be resoled and you can condition the cork every couple months. I’ve had the same flip flops for years
[l5p2j8a] (score 0, diepte 0) Birkenstocks

=== THREAD x3g0ms ===
SUBREDDIT: r/nursing
DATUM: 2022-09-01  SCORE: 1  REACTIES: 47
TITEL: Recommendation for new shoes?
POST (source_id=post):
My wife is looking for a new pair of shoes to replace her Danskos. She has been wearing Danskos for almost all of her 10+ year career and wants to try something new after she had some falls related to her shoes while pregnant.

She is looking for a super comfortable athletic type shoe with good arch support. We went shopping this past weekend, and she became very overwhelmed with all the choices and information thrown at her from salespeople who claimed to know exactly what nurses want/need.

Although I’m a nurse myself, I’m not on the unit as much anymore and have been wearing the same worn out pair of Saucony shoes for over three years now, so I’m not much help.

I am turning to all the wonderful nurses here on Reddit for your opinion. What is the most comfortable and supportive pair of shoes you have worn for work (besides Danskos)?

Price isn’t much of a factor; I just want her to have some nice shoes that keep her comfortable and safe all day long.

Edit: wow, I didn’t know people had such strong feelings about shoe questions! Please keep it civil, I’m looking for legitimate advice! If you don’t have anything nice to say, you do have the option of just not saying anything at all!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[impevnh] (score 12, diepte 5 OP) If you’re annoyed, just move on, simple as that!

I’m trying so hard not to argue with you, so I’ll leave it at this; you have unusually thin skin for an ICU nurse if a post about shoes bothers you this much…
[imp983e] (score 5, diepte 1) Why do all of these people need to be such jerks?

u/zeelt let me guess, you work in the CVICU, and that’s your entire identity, so you have to dump on everyone else?
[impe1kh] (score 5, diepte 3 OP) To be fair, you did sound kind of snobbish with your initial post. Who cares if a question is repeated? You could have just not said anything at all.

I’m not defending u/endracism213, but he/she did have a valid point that you came off as looking down on me for asking a question…
[impfb6a] (score 5, diepte 7 OP) I am, right now actually! Try it, it’s easier than you think…
[imp8cxn] (score 4, diepte 0) Apparently u/doompadeedee didn’t like people disagreeing with him/her and had to delete their comment and block everyone who called them out 😂

Edit: He/she reported me for being a “bully” and I got a nasty gram from Reddit…some people have such thin skin…
[imr7j80] (score 4, diepte 1) Oh wow another Karen
[impvtet] (score 3, diepte 2) I have a pair of crocs at work that look kinda like danskos. No one would know they’re crocs. Good arch support too. Have some fun designs. But also wear my ASICS cumulus a lot. It’s a stable shoe with arch support.
[impep51] (score 3, diepte 0) Try clove! They are nursing shoes,  so comfy and cute styles to choose from! 

https://goclove.com
[imp754y] (score 2, diepte 1) You’d think, but there actually isn’t that many that are current…
[imp8tiw] (score 2, diepte 0) Oh wow a shoe post
[impe4ul] (score 2, diepte 0) Brooks ghosts are my go-to. Life changing. Kinda pricey but again, life changing. They have shoes with good arch support but I also add the green “Superfeet” insoles which are great for high arches. 

If you’re interested, they have a [shoe finder](https://www.brooksrunning.com/en_ca/shoefinder/) which asks you questions and then makes shoe suggestions. The first 4 questions are specific to running, but you can just answer whatever for those. 

As a bonus, they’re supposedly one of the more environmentally friendly companies?
[impehns] (score 2, diepte 1 OP) Thanks for this info! I don’t know that she ever tried Brooks, but that’s what I wore before my Saucony shoes.

I’ll pass this along to her!
[impn4ye] (score 2, diepte 2) I wore Danskos for 10 years and switched to Brooks Ghost 13’s last winter. I love them. I have less back pain and foot pain at the end of a shift (though still have some… I’m in my 30’s so I guess this is my life now 😂😭). 

I have another pair of Brooks Launch 8’s for home use and honestly I don’t like them as much. The Ghost 13’s are way more comfortable in my opinion.

I didn’t know they had a shoe finder, maybe that would have been better than “oh these are the cheapest pair on Amazon”.
[impse55] (score 2, diepte 3 OP) Badger…you happen to be from WI???

Also in my 30s with work related herniated disks…I feel your pain…literally, haha
[imq4974] (score 2, diepte 5 OP) ME TOO!
[imp79tf] (score 1, diepte 1 OP) Or you could, you know, just be a kind person and give your opinion…
[imp81le] (score 1, diepte 0) Have you tried crocs? They got professional looking ones that I have seen doctors and nurses alike wear in the unit!
[imp8rut] (score 1, diepte 1 OP) The hospital she works at has a specific policy against crocs, unfortunately. We both have a pair for at home, and they are wonderful, but can’t wear them to work :(

I initially thought the policy just applied to the sandal type crocs, but apparently anything bearing the brand name is a big no-no…not sure why.
[imp8j0m] (score 1, diepte 1 OP) Now now, let’s keep this civil! 

He/she blocked me too…good riddance, honestly, I don’t want/need that negativity!
[imp8weo] (score 1, diepte 1 OP) Yep! Fun, right??? What’s your best pair?
[imp9en0] (score 1, diepte 2) I just buy nike free rn or a pair resembling them every 1-2 years
[imp9pdd] (score 1, diepte 3 OP) How’s the arch support?
[imqhcdz] (score 1, diepte 4) I don’t have Nikes, but if she is looking for good arch support, she could always get insoles to adjust for arch support. 
If she’s been wearing danskos forever, she is used to an arch I’ve never seen on running shoes
[impfowm] (score 1, diepte 7) Such a tough keyboard warrior…
[impe8po] (score 1, diepte 3) Look who’s being a stuck up jerk? Seems cultures are at least similar since you, and ICU nurse, are acting “holier than thou” with your responses…
[impjzcv] (score 1, diepte 6 OP) Right?? We got enough fashion advice from salespeople at shoe stores…I wanted to advice from real people who use the products the same way my wife and I do!
[imq41ks] (score 1, diepte 4) If you want to be a badger, then come along with me…. yes, I’ve lived in Wisconsin my whole life!
[impen0t] (score 1, diepte 1) THIS is the kind of advice this sub needs instead of jerks bashing people for asking an honest question.

THANK YOU FOR BEING A GOOD PERSON
[impf4xo] (score 1, diepte 1 OP) I never heard of those! I know my wife likes to try on shoes before buying, so I’ll have to see if they sell these anywhere nearby!
[impfm2j] (score 1, diepte 2) They are relatively new. They have such fun colours and also more simple depending on Her style. They have a good return and exchange policy if you do opt to order them online and I suggest sizing up on size!
[impfu0w] (score 1, diepte 3 OP) Excellent, I’ll pass this on to her! Looking at their site, I can already see some designs I could see her liking very much!
[imponps] (score 1, diepte 0) I like Brooks and Hoka. Both are very comfy for hours on your feet.
[impqcas] (score 1, diepte 0) I see a lot of Brooks (me included). Another popular brand is Hoka.
[imq4phz] (score 1, diepte 0) Reebok Energen Lite.
[imqpo97] (score 1, diepte 0) Snibbs!
[imqy8hc] (score 1, diepte 0) Hoka’s.
[imr7ne1] (score 1, diepte 0) ASICS kayano. Great for low arches. A little pricy tho.
[ingc96n] (score 1, diepte 1) They do offer 40% off for healthcare workers (and others) which is quite substantial (:
[imrjdx6] (score 1, diepte 0) Cloves have great grip and are easy to clean. I haven't seen in store yet but you can try on and return. Brooks adrenaline are my favorite, their website has a great quiz to help find the best style.
[ims6rrd] (score 1, diepte 0) Hoka and Alegria
[imsyi8s] (score 1, diepte 0) I know it’s cliché but tbh Cloves have treated me SO well. And I’m v particular about shoes. They’ll last me 16 hrs with compression socks, you ca wipe them off with purple wipes, they’re anti slip, wide toe base and you can put an insert in if they want extra cushion. I have three pairs and they’ve held up well too
[impajun] (score 0, diepte 4) No idea. I just prefer light shoes.
[impfqxl] (score 0, diepte 5) I mean this is the appropriate subreddit, he’s not asking for fashion advice, he’s asking nurses, who often work while pregnant, for shoe advice.
[impea40] (score -1, diepte 4) The point was to express annoyance.
[impf14s] (score -1, diepte 6) Hey, this is the internet. One does not simply just move on.
[impemb0] (score -2, diepte 4) I am sorry for believing one should post to appropriate subreddits.
[impa2hg] (score -4, diepte 2) Look who's making assumptions! I'm in a general ICU, yes we do get what would be CVICU patients, but so what? I'm not even in the US, are you sure our hospital cultures are exactly the same?

This sub is spammed with shoe posts. Shoes, a clothing item that is highly individual in whether it's right for you or not. How can I know what kind of shoes are a great fit for another person? Wouldn't this be more appropriate for a shoe or clothing subreddit? I buy shoes, they either suck or they don't.

=== THREAD 1nv8qls ===
SUBREDDIT: r/physicaltherapy
DATUM: 2025-10-01  SCORE: 8  REACTIES: 47
TITEL: What shoes do you like for a full days work? :)
POST (source_id=post):
Hi friends!
Just started a new tech job and i feel like I pretty much never sit down, where as at my last job I’d pretty frequently be sitting at some point in the hour with a patient to do some ultrasound or something. My feet are kind of starting to feel it towards the latter end of the morning shift, and they’re pretty tired during the last 3 hours finishing out my day. I’ve heard some people say it’s better to wear flatter shoes that allow you to maintain your arch and spread your toes, and I’ve also seen that arch support and cushy soles are good for working on your feet all day. Does it matter? I currently work in some flat skating shoes just because that’s what I normally wear every day, and for extra info I have a bit of a supination tendency in my right foot that isn’t a big issue (yet). Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nh6q62y] (score 16, diepte 0) Haven’t tried them yet but going to buy some brooks soon because we as PTs get a 40% discount
[nh6s0a4] (score 10, diepte 0) Brooks for me unless the discount ever ends.  Ghosts work well for me but it took a few pairs to find the right ones.
[nh75s5n] (score 10, diepte 0) Altra shoes are by far the most comfortable. Wide toe box, minimal drop, enough cushion… Everyone here is saying Brookes but go with Altra. Go with the Escalante’s 👌🏼
[nh6um72] (score 5, diepte 2) The PTAs and COTAs I work with say the code works for them 😊
[nh6qj5e] (score 4, diepte 1) does anyone know if this applies to PTAs as well?
[nh6rxal] (score 4, diepte 0) I wear Brooks because I buy off of Brooks Restart, where you can get basically brand new shoes for like $40-80. I personally like the Revel the most but that’s just my preference. Every shoe is different. 

Also yes PTs can get 40% off the normal site. I haven’t gotten the ID thing to work for me tho.
[nh6ukjt] (score 3, diepte 1) How do we get the discount?
[nh7271c] (score 3, diepte 2) Sign up for [ID.me](http://ID.me) and access through there. You can also use Expert Voice. Lots of discounts on both platforms!
[nh7e67q] (score 3, diepte 1) This is the way
[nh8tym9] (score 2, diepte 4) I don't think so since for verification you give them your license number and I believe there is no licensing for techs. That being said you should email Brooks and ask and see if they'll make an exception. It's a good way to spread Brooks to your office who might then recommend Brooks to patients and it wouldn't cost them much so it's worth a try.
[nh8sbxq] (score 2, diepte 2) PT's PTA's, OT's COTA's, athletic trainers, and I think a few more.
[nh6qmvf] (score 2, diepte 1) Came here exactly to say that. Currently walking to my office in my ghost max SE. excellent shoe for being on your feet all day.
[nh8ukeo] (score 2, diepte 2) From their website look for the sports ambassador program and sign up. The discount will be applied to your account when you buy shoes from their website from your account.
[nh6t0ku] (score 2, diepte 0) Allbirds tree dashers for me. Catch them on sale and the value is good there. Prefer them over brooks and OC
[nh6wquk] (score 2, diepte 0) Get fitted at a running shoe store.
[nhdum8b] (score 2, diepte 2) Agreed but sometimes if there is a true running shoe guru nearby, there’s a lot of wisdom in an expert’s opinion
[nh7k1xv] (score 2, diepte 0) Well your arch should be supported by your muscles.. so if that's a problem then Id be looking at what muscles that control pronation are inhibited and reverse that. 

Vivo's and tolos are good choices. buffalo boot trading post makes some nice moccasins if you'd rather go that route. Basically anything zero drop, wide toe box, and minimal stack height.
[nh7ux5r] (score 2, diepte 0) I love saucony’s and I get insoles with arch support since I have high arches and my feet feel great
[nhb9i3v] (score 2, diepte 1 OP) I broke out the compression socks for the first time in a couple years, and they did indeed make a big difference today!!
[nh6p46q] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[nh7srh0] (score 1, diepte 3) awesome thank you!
[nh836hm] (score 1, diepte 3 OP) What about aides/techs? 🫡
[nh8soi8] (score 1, diepte 1) I wear Brooks. I like them a lot. I think they are pretty good shoes and the discount makes them even better.
[nh7iugb] (score 1, diepte 3) I couldn’t get ID.me to work for me for some reason. I’ll try it again and see.
[nh6ss7y] (score 1, diepte 0) Glycerin Brooks or KEEN hiking shoes
[nh94uz9] (score 1, diepte 1) Plus low carbon footprint. You can bring your old pair back to the store for small credit or they will recycle it.
[nhau8ca] (score 1, diepte 1) I have a few different Allbirds.  Love them for work being on my feet all day.  And they look nicer than tennis shoes.
[nh93aow] (score 1, diepte 1) That really is not needed… nor supported by research.
[nhdxxxf] (score 1, diepte 1) How was the adaptation period going to no drop?
[nhk0oo5] (score 1, diepte 2) It happened over years. I went with minimal first (with some periods of regular drop) and then to zero drop shoes. That period went fine but you gotta mix it up at first, like wearing a retainer, gradual change over time. Depending how old you are when you start might determine how quickly you can change. Younger is more quick
[nh79wty] (score 1, diepte 1) ^ paired with compression socks
[nh7guqr] (score 1, diepte 0) Fancy ascics are REALLY nice
[nh7i4e6] (score 1, diepte 0) Chuck Taylor’s, Allbirds.
[nh7lvf7] (score 1, diepte 0) Brooks Trace 3 are the ones I currently wear and love, they are on the cheaper end for Brooks also...the most comfortable pair I ever had were a pair of super cushiony Hoka's but that price tag (180$) was too much.
[nh7zh36] (score 1, diepte 0) I have to have my Hoka Bondi 9…. Best thing I ever did for my bunions and knees…
[nh8kb4c] (score 1, diepte 0) Hoka Clifton 9s are great
[nh935th] (score 1, diepte 0) Brooks Ghost/Ghost Max, New Balance 1060, Mizuno Wave Rider.
[nha7297] (score 1, diepte 0) Really like Lems and Altras. Id like to give Vivobarefoot a shot soon
[nha88v1] (score 1, diepte 0) Hokas, altras, topos. I usually own 2/3 at a time and switch shoes each day.
[nhap7q5] (score 1, diepte 1 OP) I’d be treating myself if I got myself one pair of shoes right now. I see people who advocate for wide toe/no drop shoes swearing by them, but the cushy ones call to me and seem so comfy. Is there a clear winner to you as someone who likes both, between hokas/brooks and altras?
[nhayk1f] (score 1, diepte 1) Topos are my favorite
[nhaq2b8] (score 1, diepte 0) Nike airmax
[nhas7n7] (score 1, diepte 0) Altras
[nhb9ex4] (score 1, diepte 0) Consider wearing compression socks that go up to your knee, too. I work in a hospital and most everyone wears them (nurses, allied health, some doctors) because we're on our feet and moving the majority of the day. It makes a big difference, even with good shoes.
[nhdye8m] (score 1, diepte 0) I'm rocking either On Cloud or Hoka Goat 3's.  Both are well made shoes.
[nhhwv8o] (score 1, diepte 1) I’m surprised your comment is the only one mentioning on clouds. I have the 6 versas. Love them. Fixed my aching foot pain.

But really, everyone will say get xyz, but everyone has different feet. My vote is get what’s comfortable for your feet.
[nhmgu64] (score 1, diepte 0) Topos. They are good for absolutely everything. I wear the UltraFlys
[nhps2l7] (score 1, diepte 0) Hoka Rincon
[nhy98ah] (score 1, diepte 0) Nike Free Metcon 5s. Bought them mostly for ankle stability for transfers, but I broke them in during my hospital rotation and they were great
[nh79ugg] (score 0, diepte 0) I live and die by Sketchers for a full 12 hour day. affordable and comfortable!
[nh8kcd8] (score 0, diepte 0) If you are going to wear hokas or on clouds, you might as well save some $$ and just tape some worthless airex pads to your feet.
[nh95h83] (score -6, diepte 2) 🙄🖕

=== THREAD 5hea7n ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2016-12-09  SCORE: 9  REACTIES: 47
TITEL: What kind of shoes do you guys wear in the kitchen?
POST (source_id=post):
I'm sure this sounds familiar - on my feet for 6-14 hours a day, seemingly every day of the week. Cheap shoes wear out quickly and make your feet/legs/back hurt. 

What do you guys wear to avoid this?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dazjybn] (score 28, diepte 0) My personal favorites are [these](https://www.shoesforcrews.com/sfc3/index.cfm?changeWebsite=US_en&route=c_store.viewDetailsOfProduct&partnumber=9583) of course $119 is a bit steep but God Damned will you look good back there on the line
[db04v2s] (score 7, diepte 1) I have some with NSF approved spurs! I don't even have to say "corner ", they all hear me jinglin  throughout the restaurant
[daziwzt] (score 6, diepte 0) Mozos have been the most comfortable nonslips I've owned.
[dazi1zg] (score 5, diepte 0) Super birkis first week is hell after that it's awesome
[db03qg2] (score 5, diepte 0) Air force ones
[db07onm] (score 5, diepte 0) Crocs non slip. They cost around $40 and they are so comfortable
[daziiic] (score 4, diepte 0) Dansko professional clogs.  Always buy good shoes, it's so worth it!!
[dazt5sm] (score 4, diepte 0) Laugh all you want, but I wore jazz dance shoes. They had excellent grip, amazing arch support and I could dance the line so well.
[dazjpqx] (score 3, diepte 0) I swore by Doc Martens for years.  I did go through a steel toe sneaker type work shoe phase too.
[db04yq8] (score 3, diepte 1) yup, i have a pair of comfy ass docs. little clunky, but when you take off heavy boots after a long day it's just AHHHHH
[dazrxb7] (score 3, diepte 0) My legs are so fucked up and deformed already that I don't even care
[db2mbix] (score 3, diepte 0) Blundstones from Australia. They're damn good looking durable and you can ACTUALLY wear them out in public
[dazmbx1] (score 2, diepte 1) Best comment here
[db11iwc] (score 2, diepte 1) As soon as I saw the browser loading shoes for crews, I knew.
[dazo3n3] (score 2, diepte 0) Depends where and who I work with.  Normally street shoes if I'm in a clean kitchen, clogs if the people I work with are dirty fucks.
[db03zyo] (score 2, diepte 0) This should be on the sidebar now...
[db0ogls] (score 1, diepte 2) ( ͡° ͜ʖ ͡°)
[dazlqww] (score 1, diepte 1) Longest week of my life.
[dazmahn] (score 1, diepte 2) Forreal that week never ends
[dazk33z] (score 1, diepte 1) How long do they take to break in normally?
[dazkhy7] (score 1, diepte 2) Mine always fit perfectly from day one.  They have great support, I won't buy any other shoe.  I buy a pair a year.
[dazlsv1] (score 1, diepte 1) XP Pro? I love the insole, hate the leather heel counter, I miss the plastic heel counter of their standard shoes.
[dazm0gx] (score 1, diepte 2) I buy their vegan professional clogs so the heel is still plastic.  Leather is way too hot for my feet.
[db0h9h1] (score 1, diepte 1) I couldn't deal with how high, narrow and hard the sole was, I almost twisted an ankle first day with them.
[db1gamt] (score 1, diepte 1) I second this fully. I've enjoyed years of comfort while wearing these during 12+ hr days.
[db2mcse] (score 1, diepte 1) I loved these but I wore mine out every year had to go with something else!
[db0aik1] (score 1, diepte 1) Only last a few months
[db0kqeq] (score 1, diepte 1) Same here.. love my mozos..
[dazizjr] (score 1, diepte 0) When I worked I used birks but would take out those shitty cork or wooden insoles they had and buy some Nike insoles. Serious game changer.
[db13q3j] (score 1, diepte 2) When your spurs go jingle jangle jingle.

Ninja edit: autocorrect.
[dazllo3] (score 1, diepte 0) I'm wearing [these](http://www.batesfootwear.com/US/en/zr-6-boot/20162M.html?dwvar_20162M_color=E02066#cgid=men-use-tactical&start=1) right now
[dazn9tf] (score 1, diepte 0) Shoes for crews oversoles and whatever shoe I could find with the best support.
[db0mwut] (score 1, diepte 1) Goals right here!
[db027ct] (score 1, diepte 0) I wear Klogs. decent support and good comfort. around $50 a pair and last about two years before i have to replace them.
[db0xj1g] (score 1, diepte 1) for the ghetto in all of us.
[db03v6k] (score 1, diepte 0) $30 timber wolfs from Walmart.
[db03zuu] (score 1, diepte 0) Agreed and indestructible
[db052mc] (score 1, diepte 0) cheap Georgia boot steel shank slip ons. I've gotten almost 3 years out of mine, they are getting nasty I need new ones though
[db0gzvg] (score 1, diepte 1) I've been out of the kitchen for a decade, but I wore my GA boots on the line for a couple years, and they eventually started growing green fuzzy mold from all the organic matter I had waded through...
[db0jd2z] (score 1, diepte 2) yes, mine started picking up a tinge of an ammonia smell. I've been wearing back up shoes until I get new ones.
 that shit nasty
[db0ad0d] (score 1, diepte 0) Crocs Bistro. I worked with mainly dry goods and stuff, so there wasn't a lot of worry about hot oil and other nasty stuff spilling on my feet. So I cut out the indents on the side. Then I saw a Crocs Bistro Vent that was the same thing. 

I love those, and still wear some version of Crocs to this day. Fuzzy ones in the winter at home, and I found some with inserts I ripped out and stuffed in the boots I wear while at the current non-restaurant gig. 

Full disclosure: Used to work for them. Got lots of free stuff. But that was a long time ago, pre-food service era.
[db0mxba] (score 1, diepte 0) I wear Keen. They have a better look than SFC and are SO much more comfortable
[db1g956] (score 1, diepte 0) Bright orange Mario Batali crocks 40 dollars on amazon
[db1vwjx] (score 1, diepte 0) SAS. $200. I don't fuck with shoes. Best or none.
[db1znwg] (score 1, diepte 0) Birkis by Birkenstock. Durable, comfortable, and get you through the day. I recommend these in every thread that involves footwear
[db4id93] (score 1, diepte 0) If you have insurance, go to a podiatrist to see if you need inserts.
[db8kumz] (score 1, diepte 0) Oh Man. Red wings 6623. Absolutely perfect kitchen shoes. Spendy, but fuck take care of your feet, you only have one....or two whatever.

