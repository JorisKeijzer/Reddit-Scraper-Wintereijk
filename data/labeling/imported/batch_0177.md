# Label-batch batch_0177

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
Schrijf het resultaat naar `batch_0177.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1le97jl, zn0jx2, s5amu3, qmvuf0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1le97jl ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-06-18  SCORE: 11  REACTIES: 57
TITEL: Foot Pain Help
POST (source_id=post):
I started Amazon recently, I have worked here before and my foot pain was never like this. Granted I am 25 so I’m not the same 18 year old kid I once was. Long story short I am dealing with foot pain so bad that when I get off I cannot walk. I consider myself pretty thick skinned. I’ve worked in glass plants, construction, UPS. My feet never have hurt this bad! I do not know what to do. I’m at the point I might contact my dr it’s so bad. I am doing all the normal things to combat it, drinking water, stretching regularly, getting good rest. Nothing is working, any tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[myefpqy] (score 15, diepte 0) The first 3 weeks will always be the worst but in addition to that DO NOT use the insoles they offer the credit for your feet will never stop hurting. If it has been more than 3 weeks send back your shoes and try different ones.
[myefxg1] (score 6, diepte 0) In the same boat I finished my first week and overslept every single off day and tonight is my last one and I’m about to oversleep again because I’m recovering from all the pain from my first week people say in time it gets better so all u can really do is take some Tylenol or ibuprofen for your first few weeks and honestly not even that is helping me , all we can do is hop it gets better I guess
[myegnmv] (score 6, diepte 1 OP) ![gif](giphy|xwexV0VKKPxO0Tsewe)
[myfuhdi] (score 6, diepte 0) 25?!?! 25 and you’re realizing you’re not the 18 year old you were so very long ago?! I’m going to go laugh with my 50-60 year old plus fellow associates on the dock tomorrow as we fluid load 50 pound boxes the entire 10 hour shift. My word, you worked here before friend, you knew what this was going to look like! Swap out the shoes, find a proper insole, go to the doctor like you’re thinking, resign, maybe a combination of these things, but coming on here at 25 and complaining that your feet are hurting and you’re just not as young as you once were isn’t likely to earn you the sympathy you’d expect when there are plenty of associates who have been doing similar manual labor that entire 25 years and are still putting in that work 10 hours a day without complaining that they picked the wrong shoe.
[myfzzhi] (score 6, diepte 0) My feet didn’t hurt until I started wearing “safety shoes,” but was fine working in mine. Long story short, developed neuropathy. May want to get it checked out, mine was mild but for 3 months I thought my toes were gonna fall off from the pain
[myfa3la] (score 5, diepte 1) At least you won't get drafted?
[myekayd] (score 5, diepte 0) sadly, we juz gotta make ourselves used to it, bro 😪 😕
[myegg81] (score 4, diepte 1 OP) I don’t think I’m sticking around, I’m going to attempt a transfer if that doesn’t work I’m probably going to leave. I got hired as a white badge and the pay/benefits don’t make sense for me.
[myeg9x5] (score 4, diepte 0) First start a workplace injury claim for the foot pain then see a Workers comp doctor
[myei5kj] (score 4, diepte 0) I hear ya. I had a bone spur develop in my first few months. It will never go away.
[myfn3it] (score 3, diepte 1) safety has insoles and those we the best ones. i got an extra pair on a different shift
[myelub5] (score 3, diepte 0) I know this may not be the answer you’re looking for but I don’t mean any harm. The best thing you can do is QUIT. I worked there for 5 years and developed horrible foot pain. I quit a couple years ago and my feet still hurt. The pain is mostly in my heels, calves, and hamstrings. Your body deteriorates badly at Amazon. Don’t give Amazon your best years. I’ve gone through many shoe inserts and heel pads but recently stumbled across this foot splint and it has helped a lot, along with ice packs. Hopefully it helps you too. 
[https://www.amazon.com/dp/B006L8NAKC?ref=ppx_pop_mob_ap_share]
[myfnr9b] (score 3, diepte 0) You could possibly have flat feet or high arches. Numerous ways of Checking without going to the podiatrist. Even if you are blessed to have the correct arch height look into special shoe inserts for more support when your feet get fatigued.
[myf4ahg] (score 2, diepte 0) I started wearing knee high compression socks and my feet don’t feel nearly as bad at the end of the shift. Also make sure to get the free insoles off Zappos
[myf6qr3] (score 2, diepte 0) Use the hinge app! It helps so much !!!
[myfx3hj] (score 2, diepte 0) Your main issue is probably your shoes. Go a size up and make sure you get them in WIDE. game changer. secondly, insoles didnt work for me so you can try knee-high compression socks. At one point the pain was so bad, I resorted to medication and it really helped me get through shifts for the first month or so until my feet got used to my shoes. OTC Naproxen sodium or Aspirin works for me.  Lastly, take micro 5 minute breaks sitting down and elevating your feet. massaging them helps a lot as well. Good Luck.
[myh801z] (score 2, diepte 0) What helped me big time was lying down and keeping my legs above head level for 15 minutes.
[myef305] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[mygz6om] (score 1, diepte 1) Are you referring to the protalus insoles? Those are a life saver and a local product here in Oregon.
[myhcr2o] (score 1, diepte 1) Those insoles are for a very specific foot shape. Most people don't have the exact shape for those. 

Those things not only caused huge issues with my feet but I also had knee pain related to them. 

I switched out to store bought Dr. Scholls insoles and all the issues disappeared in about 2 weeks.
[myftksn] (score 1, diepte 2) Oh wow, how didn’t I think of that 🤦🏻‍♀️😃You’re right, I totally should’ve just fixed years of repetitive stress and concrete floors with magical Red Wing shoes. Silly me for thinking foot deterioration might be more complex than just buying boots 🙃
[myfus5r] (score 1, diepte 3) Do you think employees in the 100000 other jobs that involve walking that don't even bother paying for shoes are going to be any better on your feet?

>might be more complex than just buying boots

It's definitely more complex that "Amazon's fault you should quit and get a different job where you're standing all day for less pay."
[myfhlu1] (score 1, diepte 1) Ive been thinking about getting compression socks. They help enough to be worth it?
[myflpwi] (score 1, diepte 2) It could be different for different people but it seems to help me quite a bit. I also wear shorts so they kind of protect my legs from scratches from boxes
[myheejz] (score 1, diepte 1) Those insoles are terrible BTW. If you have constant hurting feet and haven't made the connection yet, try some better insoles. 

Just because those things are semi expensive, doesn't mean they are any good. 

They are probably made for standing in one spot but most of us don't do that.
[myhrvz9] (score 1, diepte 2) Hmm it seems to work well for me. I think it really depends on the shape of your feet. Guess I got lucky
[myf5fxg] (score 1, diepte 0) Been here almost 5yrs, the foot pain never really goes away but it becomes manageable.. I don’t think there is really anything you can do, it’s just comes with the territory 🤷‍♂️..
[myhr1ob] (score 1, diepte 1 OP) LMAO I got wife that can rub my feet but that shit isn’t doing a dam thing.
[myfa04m] (score 1, diepte 0) At 25 you are still a spring chicken, suck it up or quit as it won't get any easier working in Amazon.
[myhp9ni] (score 1, diepte 1 OP) I get that, but what nobody realizes is I wasn’t trying to gain sympathy, if I wanted to do that I’d go cry to my wife. I wanted solutions for this pain, and this pain is not normal work pain. Like I said I’ve worked in GLASS plants. Look up what a glass plant does, I worked the furnace. Carrying 100+ pound industrial glass that can kill you if you trip. I’m not a weak individual I think I’m having some underlying issues I don’t know about.
[myfaa0r] (score 1, diepte 0) Sounds like it's your shoes. It to me nearly 4 years to find shoes that didn't make me wanna die at the end of the day.
[myfawk7] (score 1, diepte 0) It’s probably those horrible shoes they supply from Zappos. I would go to the Red Wing store and actually buy quality work shoes. I personally go with the King box wide work boot it’s composite so it goes to the metal detector. I can literally stand 10 hours and not have one bit of foot pain. Do yourself a service and spend some of your money on a good pair of shoes. Those apple ones I feel like are designed to hurt your feet even if youby the wide ones I cannot find shoes at apples that fit my feet
[myfbvcv] (score 1, diepte 0) I was having the same issue, the shoes were causing it for me I'm pretty sure. 

I found a store within driving distance that sold most of the shoes I was interested in, I drove to try them on and ordered the best feeling ones. Haven't had any issues doing it that way and it's a lot faster than having to send shitty ones back and wearing the old painful pair...
[myfeic0] (score 1, diepte 0) Make sure your safety shoes are a half size bigger than your street shoes. Your feet will swell walking all these miles per day.
[myfhjvy] (score 1, diepte 0) I’ve been working at Amazon almost 2 years and my feet be hurting on the daily . Only way that I can manage it is with Tramadol . Have no choice . The Dr. Scholls massage gel insoles help a bit to . There’s times I sneak in my non work shoes into the building and work all day with them . Only because they are pumas and are comfy . Can’t stand the work shoes at all .
[myfji0y] (score 1, diepte 0) Get a massage gun, and massage your feet after work.
[myfmyck] (score 1, diepte 0) just cry. for me it took months. i tried everything. just cry 😂
[myhosoi] (score 1, diepte 1 OP) I think I 100% have flat feet
[myfnsll] (score 1, diepte 0) Same I worked here in 2018 to 2020 and my feet never hurt I did pg for afe  so walked the whole  floor. Back and forth walked up stairs and felt fine after work even went to the gym after. Fast forward to now I started in September 2023 and my gosh my feet hurt so bad I got bigger shoes wide and good insoles my big toes are numb and my left foot on the side is damaged now it’s numb all the time. Dr said it was the shoes. My coworker said to get some redwings so will try those hopefully they help. I like my job and the pay is nice nobody hiring in my area so it’s good for now but these past 9 months man
[myfoqj7] (score 1, diepte 0) Probably plantar fasciitis, pretty common with warehouse jobs. There are stretches that can help, ice your foot after work, if it doesn’t get better you can get a steroid shot in your foot. Probably a good idea to see a doctor.
[myftsne] (score 1, diepte 0) It’s not you it’s the shoes get special inserts for your composite shoes that might ease up to pain
[myfu1i2] (score 1, diepte 0) Get a real comfy pair of work boots, I used to wear my building site Cat boots, if you want a cheaper pair try Scruffs. had to remove them each time when leaving due to the metal detectors. Get some comfy insoles. walk into a spirts/shoe shop and ask to test them. Comfy socks that allow your feet to breathe.
[myhoq83] (score 1, diepte 1 OP) I wasn’t gaining any sympathy asshole. I was looking for a solution to my foot pain. Plus you have no idea what my situation is. I’ve had multiple health diagnosis since I was 18. And serveral things wrong with my back to the point I may have to have surgery at 25. So before you sit on here and judge someone realize I wasn’t looking for any sympathy from a fucking sub Reddit bud. I was looking for some sort of relief for the foot pain, I’m going to try and stick it out.
[myhperw] (score 1, diepte 1 OP) Hilarious you said this too, go look up what a Glass Manufacturing plant does. I worked their for 4 years, about 100 times more work and danger then fucking Amazon. Gtfo.
[myhrh0p] (score 1, diepte 1 OP) I’m sorry but working for Amazon at almost 60 isn’t the move sir. Working at 60 period is not the move. Don’t be upset you didn’t make the right choices in life. That’s on you. Go have a “laugh” with your pals, you guys are the joke not me 🤣. 60 years old unloading boxes. I commend you for it but don’t think it’s something to boast about. It’s quite sad actually.
[myfv58h] (score 1, diepte 0) Soak in epson salt?
[myfxfpf] (score 1, diepte 0) Wear Amazon clown shoes or toe covers over a good pair of comfortable shoes like Nike Air Max or go to the Good Feet Store.
[myfy0a0] (score 1, diepte 0) Go to safety/AMCARE bro
[myg2vk3] (score 1, diepte 0) I've got a pair for the Ariat light recons from Zappos with MegaComfort Inc insoles, tech techware ankle compression sleeves, and cushioned compression socks.


I also stretch my arches midway through the day. Been fighting foot pain for awhile and this is finally helping.
[myg7py6] (score 1, diepte 0) See the safety person but honestly sounds like your not cut out for walking 10 hours on concrete
[myhpr52] (score 1, diepte 1 OP) Buddy I’ve worked in glass manufacturing plants. Amazon isn’t shit, I’m having some underlying issue. The pain isn’t anything that anyone is describing it’s a lot worse, I was looking for a temporary solution. Go look up what someone on a glass furnace at a glass plant goes then tell me I can’t handle Amazon LMAO.
[mygk3cu] (score 1, diepte 0) Please see a Dr. could be something small/big.
[myhpzmr] (score 1, diepte 1 OP) I 100% think this is what it is. My mom had a multitude of health problems especially with her feet. Everyone saying I can’t handle Amazon is hilarious. I’m definitely experiencing non normal foot pain. I was just looking for temporary solutions until I can see a dr.
[myhq0tt] (score 1, diepte 1 OP) Good idea I will try this out, thank you
[myhw3w2] (score 1, diepte 0) My feet also were in so much unbearable pain when I started. My two big toe nails even became fully purple, and I couldn't stand the pain from my feet's lower side. I overcame this by doing four things:

1) Get yourself comfortable shoes. Hopefully your site allows you to wear any shoes you want. I tried for some time using their Zappos "free" safety shoes but it was torture. Ross sells some very nice and comfortable Skechers shoes. Here's the one I use and recommend: https://www.amazon.com/dp/B0864SL6DC
Also, wear your shoe loosely by tying your shoelaces loosely. Give your feet enough room to splat! don't tighten them.

2) Get yourself good insoles. If you get the shoes I recommended, those come with a top quality insole that I find so comfortable, otherwise https://www.amazon.com/dp/B07T9NQH65 is alright, not the best but it'll do if you can't get the sketchers insole and shoe. I haven't looked into it too much so there are probably better insoles out there (Skechers' is still the best in my opinion).

3) Lose some weight! This might sound unnecessary if you are close to your ideal weight, but I notice that going up/down a pound or two does impact quite significantly how much pain your feet experience.

4) Stay on the move! This may sound counter-intuitive but when you are walking, your feet are in the air roughly 50% of the time you walk. Basically you want to avoid standing on your feet for too long. This is particularly why I prefer picking instead of stowing, because with stowing, my feet are constantly in contact with the floor for the most part. In contrast, while I am picking at a fast rate, half of the time I do so my feet will be in the air and thus pressure is released from the lower side of the foot, and so in a way they get to rest half the time I am picking and on the move.

After learning these on my own. I find this line of work to be even enjoyable, getting to work 10 hour-long shifts no problem.
I also have flat feet, some may say this puts me at a disadvantage but to be honest I feel like this gives me better endurance
[myftoqi] (score 0, diepte 0) They will become numb to Amazon soon don’t worry 😈
[myfb2sz] (score -1, diepte 1) You got foot pain because you’re not smart enough to buy an actual pair of shoes that do not hurt your feet Amazon through apples sells horrible crappy issues you need to invest in a nicer pair of work shoes from the Red Wing store

=== THREAD zn0jx2 ===
SUBREDDIT: r/electricians
DATUM: 2022-12-15  SCORE: 79  REACTIES: 57
TITEL: Always love going back to your spools to find out you were short on one. Would be amazing if they had feet left printed on them like cat5.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j0e9gue] (score 24, diepte 0) This is the worst! Especially when you have 3 half rolls of the same color for some reason
[j0elp93] (score 18, diepte 0) I've had good luck weighing spools to determine how much was left.

Southwire actually has a chart for their Coilpaks that gives remaining footage for a given weight.
[j0es2pk] (score 14, diepte 1 OP) Instead of just printing the footage on the wire they just say weigh it. Lol
[j0et4v1] (score 10, diepte 0) I had a Journyman once that used a bathroom scale to weigh reels and could get down to within a foot.
[j0e8oum] (score 5, diepte 1 OP) They'd sell less wire also. If we knew 100% of how much we had left, we'd buy less as we could really plan pulls..
[j0e9tgr] (score 5, diepte 3 OP) You know this give me an idea. Build something small, attaches to the wire, then reads the feet pulled.
[j0f29di] (score 5, diepte 1) I really want to try the coil packs. My local supply house had never heard of them until I asked and they told me it would be like a serious special order to get them 🙄
[j0gqchr] (score 5, diepte 2) Seriously, set aside an empty spool and do it! 

If you have a counting-scale, you can even set the weight per foot, and tare out the spool, and it'll give you a readout directly in feet, skipping all the math. This makes it fantastically convenient and you'll find yourself doing it all the time. 

I have a Tree MCT-66 which isn't ideal for this because you can't shove numbers into it from the keypad, it can only learn them from the scale pad. But, it can do this IF AND ONLY IF you keep an empty spool and a known chunk of wire, or a full spool, around. (I'm open to suggestions for better scales, btw!)

First: Toss the empty spool on the platform and hit "tare". The indicated weight should show 0, because the empty spool is now subtracted out.

Second: Toss a known length of wire _and_ a spool onto the platform. So this could be a measured hank of 10 feet plus the empty spool, or this could be a full spool of 500 feet or whatever. (A larger sample will increase accuracy.) Enter the length followed by SAMPLE UNIT, like "5, 0, 0, SAMPLE UNIT". The piece-quantity display should now show the quantity you entered, the quantity is now "feet". 

Third: Remove all that and put the unknown spool on the platform. It will now automatically subtract the spool tare weight and divide the remaining reading by the piece weight, and the piece-quantity display will directly indicate feet. 

Voila!

If you're weighing more spools of the same gauge, skip steps 1 and 2, and just set each unknown spool on the platform in turn. It takes about 2-3 seconds for the reading to stabilize and you get your number just that fast. 

Advanced techniques: 

It's easy enough to keep an empty spool around, but maybe you have something that ships in cat-5-style boxes but doesn't have cat-5-style foot markings printed on it. Keeping around an empty box never works, someone's gonna throw it out! So, next time you have an empty box, go all Indiana Jones on it, and make up a bag of sand that weighs the same as the empty box. (Or a bolt with a bunch of washers on it, or whatever random junk is handy, hey, everything has mass, it's useful!) Label that dummy weight well! 

You'll eventually build up a little collection of dummy-weights. A 1/4'20x3" bolt with ten washers is equivalent to an empty box. A 5/8-11x12" chunk of allthread with four nuts and a washer is equivalent to 100 feet of thermostat wire. A heavy-duty ziploc with 48 Wago-5's is equivalent to 50 Wago's (because the baggy itself has weight), etc.  Just put tape over the mouth of the bag so people don't steal your weight! 

Keep these "knowns" in a box with the counting scale, and you can whip off counts for the unknowns in no time flat. (It takes about ten seconds for the scale to start up and zero itself, and about ten more for an operator to go through steps 1 and 2, and about 5 seconds for each unknown after that. Do the whole stockroom before lunch.)
[j0e8fye] (score 4, diepte 0) It's possible with almostzero retooling, but they don't GAF about the end user.... they just sell wire.
[j0etcad] (score 4, diepte 1 OP) I guess would be fairly accurate if you know the plastic spool length. Tare that off then just divide the entire spool weight full by the length.
[j0e8y70] (score 3, diepte 2) I have many half spools in stock for that reason.... I'm not sure what I've got.
[j0ebsnn] (score 3, diepte 5 OP) They have these tiny battery powered ones for measuring fishing line on a rod. Make a [ bracket that is adjustable so it can go on the spool over any gauge wire. Mount the counter to the [. The counter can move left/right over the [ as the cable is pulled. Small, easy to set up and cheap.

But now the counter needs to count down with a way to set the start number. That may be tricky... Lucky I have a BSEE and I just found something to keep me busy.
[j0etaqm] (score 3, diepte 5) I am looking forward to the days when the prices of copper come back down to earth.
[j0evavd] (score 3, diepte 6) I found a picture in my camera roll with 12 gauge stranded at 64 a spool and I was offended I think that was like 3 years ago
[j0euqw7] (score 3, diepte 0) Some brands do….
[j0eaojz] (score 2, diepte 4) That is a mass produced product, but to make a small version that holds standard spools of wire, you'd likely have a product you could make some money on.

If they were cheap enough for one per spool you'd have a gold mine. I'd buy them... especially when 12 GA stranded THHN is over $100 a spool.
[j0edg2f] (score 2, diepte 6) A friend of mine's business is making mechanical counters if you can come up with a bracket design I could weld it.
[j0f6uxj] (score 2, diepte 7 OP) Could be both. I'm going for easy, like side it on your pole as you slide your wire. Everyone uses a different caddy, or sometimes a ladder or jack stands. I'll think of how it could mount elsewhere.
[j0g5m8e] (score 2, diepte 7) It was. About the time I shopped around a bit because it was getting so expensive at the supply house. Lol
[j0eaud5] (score 2, diepte 4) Home depot has something like that for when they sell wire by the foot.

A lot of the communications wire that I run has the yardage printed on it, I'm sure it's possible to order your wire with it too
[j0fmw31] (score 2, diepte 2) Wait til someone on the job gets em all curlied up
[j0exegb] (score 2, diepte 0) You could try to rig something up with one of those distance measurement wheels. See if you can get the wire to spin it as you pull the wire off the reel or into the conduit.
[j0e5dyw] (score 1, diepte 0) If you are *NOT* an electrical professional:

* **RULE 7:**

* DIY or self help posts **are Not allowed**. They belong here: /r/AskElectricians /r/askanelectrician /r/diy /r/homeowners /r/electrical.

* **IF YOUR POST FITS INTO THIS CATEGORY, REMOVE IT OR IT WILL BE REMOVED FOR YOU.**


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/electricians) if you have any questions or concerns.*
[j0f5jrm] (score 1, diepte 6) It doesn’t necessarily have to mount to the spool does it? Maybe it could mount to the conduit, or a spool rack, or even the wall or floor.
[j0f6wwk] (score 1, diepte 6 OP) Just like corn, it's not.
[j0eb85f] (score 1, diepte 0) I've used a TDR to verify factory cuts on large, long parallel pulls. Never did it on #12, but it will save you a few eff bombs if you know how long your raceway is.
[j0hd4md] (score 1, diepte 2) Used them. Hate them. Stick to spools.
[j0hpmfk] (score 1, diepte 3) They only interest me because there’s one with like a 12/3 combination in it which would be cool for service work. Kinda annoying to break out the rack a tiers and spools for 10’ of conduit or whatever. I wouldn’t get individual coil packs otherwise though
[j0lvi8d] (score 1, diepte 3) have you used the encore simpull packs? they still have downsides but they’re still way preferable over spools imo
[j0m8ss4] (score 1, diepte 4) Just the southwire ones
[j0mea3w] (score 1, diepte 5) i haven’t used the southwire ones, only the encore ones, but the encore ones are awesome despite their disadvantages
[j0ericf] (score 1, diepte 0) What feet size 10 or 12 ? that would ruin the run !
[j0hit6e] (score 1, diepte 3) Beast
[j0exqq9] (score 1, diepte 1 OP) It wouldn't be difficult to get a very simple version to work. But does something like this already exist?
[j0f3a8f] (score 1, diepte 2) I found this thing with a quick search, but it's a little pricy for hauling around to different job sights and risking it getting wrecked.

https://www.itm.com/product/olympic-1420-70-wire-measurer-with-swivelling-roller-guide?gclid=Cj0KCQiAqOucBhDrARIsAPCQL1YWSLBQBjmsXIaW4Mw6b0-U8jCPfjr7r-xHD1tPNnoGPGGbtQo5-pkaAt92EALw_wcB
[j0f3o1j] (score 1, diepte 3 OP) I think I can make something much smaller. 

https://www.amazon.com/Rapala-RDLC-Digital-Line-Counter/dp/B08SHN3V8Y?ref_=ast_sto_dp

Just have to figure out how to build a mount that is easy to use and cheap. Would be nice for the meter to count down though.
[j0f4gms] (score 1, diepte 4) I am not a fisherman so I didn't know that these were a thing. That could definitely work with a 3D printed mount or something that could be attached to jackstands or even a bucket of string.
[j0f57rp] (score 1, diepte 5 OP) I found an Arduino kit with an encoder along with a demo program. That way youll type your footage in say, 275ft, and as it spools out it goes down. That way you can quickly see how much you have without doing math. Going to prototype something here.
[j0f5hiz] (score 1, diepte 6) Cool! That sounds like a great idea.
[j0fzygp] (score 1, diepte 1) Or you have your helper at the spools
[j0exumo] (score 1, diepte 0) My condolences.
[j0eyasr] (score 1, diepte 1 OP) So what was worse I couldn't find anymore 10g in my box. Supply store is a hour away. Then I remembered I had pre wired another circuit with 10g that now isn't needed. Pulled that out and just had enough.
[j0f8ffo] (score 1, diepte 0) But all that ink would like double the price of a spool!
[j0fhrz8] (score 1, diepte 0) They make wire length meters, but if you feel the need for one don’t buy it if you have a multimeter and can do math. The way they work is you put in the wire gauge (so it knows the resistance per foot) and then clip to each end of the reel and it estimates the length. With a multimeter you can measure the resistance and then divide that by the resistance per foot (typically listed as ohms/1000ft) to get the same measurement. Might not be the most useful info as most people don’t want to waste the time, but it can be used to roughly estimate the remaining length and get use of used reels with less risk.
[j0fiw8t] (score 1, diepte 0) Does it not have the end sticking out the spool with a number on it?
[j0fkfgy] (score 1, diepte 0) I bought a wire measuring/spooling machine at an auction a few years ago. I think I paid all of $7.00 for the monstrosity, it was very cheap. It's one of the most useful things I own, it gets used almost every day.

Even with that, and us measuring spools and lengths of wire this still happens from time to time. Where's that darn wire stretcher when ya need it?!?
[j0g0lcg] (score 1, diepte 0) Rack Packs from Windy City Wire will print whatever you want.  Costs  bit extra but worth it for some.
[j0gjvw6] (score 1, diepte 0) It's even better when you don't have another one and have to drive an hour back to the shop just because you were short 5 feet
[j0god97] (score 1, diepte 0 OP) I got a design down for a counter. Will count up and down. Would a beeper be helpful if it sees less than 5ft on the spool?.
[j0hhniv] (score 1, diepte 0) Just figure out how many inches or feet it takes for a full rotation then multiply that by wraps around
[j0hkxnh] (score 1, diepte 0) You can use the formula L=(R*A)/K. Length = (Resistance of the wire in ohms * Area in circular mils of the wire) divided by the resistivity of the wire, in this case 10.4 for copper. So you gotta do is check the resistance from the spool and you can tell almost exactly how much you got left in feet
[j0hmx6o] (score 1, diepte 1 OP) But see that takes time and all that jazz. I have an idea where there is a digital counter that will sit over the spool, pull your wire through it and it will have a digital display. Tell you how much you used and how much is left. It'll start beeping at 20 ft less and volume increases as it gets lower. I think I can get it done and have it cost $50 or less.
[j0hrxbp] (score 1, diepte 2) It wouldn't really take all that much time, maybe an extra 30 seconds or a minute. It would take considerably more time and effort on developing, designing, testing, and producing a device like that when you should already have a meter and strippers close by, and a calculator on your phone. And it would take much less time than just winging it and having the pull the wire back out and get a new reel. I mean if you wanna develop that then more power to you, but it just seems like wasted effort to me when a simple formula could do just the same
[j0i8vmf] (score 1, diepte 3 OP) True but what about if the wire is already in the pipe. You aren't sure of the conduit length. You could look down and see "oh I have 35ft left" and keep pulling. Otherwise you might be guessing if you have enough left.
[j1famlo] (score 1, diepte 0) I pulled about 30 new circuits in a massive factory clean room one time, and was told by our supervisor to use the dozens of half-used THHN spools left over in our connex so that he didn't have to "waste money" on new spools. Lo and behold the amount of labor hours spent re-pulling circuits that were too short far outweighed the few scrap spools we were able to use.

Not a knock on you, just seeing that empty spool reminded me of this.
[j1fm7mn] (score 1, diepte 1 OP) I'm well on my way to creating a length counter for spool. That attached with a fish tape counter, this problem will be a thing of the past.
[j0eeiwc] (score 0, diepte 0) You know they make meters to measure the length of wire?

=== THREAD s5amu3 ===
SUBREDDIT: r/USPS
DATUM: 2022-01-16  SCORE: 49  REACTIES: 57
TITEL: Feet so cold!!!!
POST (source_id=post):
I got on these damn postal issued shoes, two pairs of socks and my feet are freezing! What can I do? I’ve even got some heavy duty boots with the double lining in them and my toes still seem to never get warm.

Edit: Thanks everyone!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hsw8a3e] (score 63, diepte 0) How to trick postal workers into talking about toes 101
[hsw7vv6] (score 44, diepte 0) Toe warmers are ok, but personally, I don’t want extra stuff in my shoes. My feet get claustrophobic.

My foot routine is a little annoying but it’s extremely effective. I got frostnip my first winter with the postal service so I’m extra sensitive she. It comes to the cold.

Once I’ve pulled down my route and loaded my truck, I take my morning socks off and wipe my feet down with a towel since sweat is your #1 enemy in the cold. A bonus perk of this is my foot hygiene is now on fleek. 

Then I put wool socks on. They are somehow even more comfortable than cotton socks. I know a lot of people think they don’t like wool but the newer stuff is super comfortable. And you can get great prices if you go to Marshalls or TJ Max or even a big box store like Costco or BJs.

And the important thing when it comes to wool socks is how you launder them. Serious skiers know this. You have to air dry them. If you put them in the dryer, it causes them to close up and your feet won’t be able to breath. So they will sweat more and you’re back to square one.
[hsw8bs1] (score 39, diepte 1) They fell for it 😈
[hsw9gfh] (score 24, diepte 0) Make sure your shoes/boots aren't too tight, as your walking your feet swell up which can cut off blood flow to your toes. 

Never wear cotton socks.  Cotton socks will cause your feet to sweat and your feet will lose all of it's heat.  Instead wear socks with merino wool, wool, polyester, or acrylic in it. Avoid cotton!  The wool will pull the moisture away from your feet.

[Here's a good educational video](https://youtu.be/2p_Ty4iRhKk)
[hsw6f6l] (score 17, diepte 0) Are you wearing merino socks? They make a big difference in my experience. The toe warmers are helpful too as others have said.
[hswgtx6] (score 15, diepte 0) First, Wool socks. SPECIFICIALLY wool. Not wool blend or whatever the fuck. Wool has this property that even when it is wet it will maintain its warmth, so sweat becomes a near non-issue. 

Second, you’ll want longer socks so you can tuck your pant legs into them so you can lock the warmth in and prevent cold air from getting in.

Third is to get a pair of shoes in your size but in wide. That way when you wear multiple pairs of socks, your foot doesn’t get crushed from lack of space.
[hsx0xvo] (score 11, diepte 1) Merino wool is what they should look for. Also, you can wear a wicking base layer sock that is more like a liner and that will help keep your feet dry.
[hsw9a4i] (score 9, diepte 0) I have a pair of the Rocky insulated boots. They suck to walk in, but on days when it’s miserably they’re worth it. 

You want something that’s breathable. Multiple pairs of socks with regular shoes are just going to make your feet sweat.
[hsw6xdq] (score 8, diepte 1) Not hand warmers, the sticky toe warmer pads work much better. I sandwich my toes with two pads each on really cold days.
[hswor3j] (score 8, diepte 1) wide shoes was a game changer for me
[hsw5zn6] (score 7, diepte 0) Try putting hand warmers in your shoes on top of the toes. Also, postal shoes are terrible against the cold.

Edit: commenter below me is right, toe warmers are better.
[hswe8xf] (score 7, diepte 0) Your station should provide toe and hand warmers. It's a safety issue in northern states and the offices get budgeted for it. If your station doesn't have them on hand bring it up to your union steward.
[hsw74k3] (score 5, diepte 0) My friend, you want to invest in some toe warmers. I get the value pack from Walmart and on normal cold days I put one pad under my toes in between layers of socks. Realllllly cold days I wear two pads on each foot sandwiching my toes with chemical warmth. I usually wear three pairs of socks too, sometimes just two. But I put the pads in between layers of socks so they stay in place. You don’t want to put them directly on your skin, you’ll get chemical burns.
[hsy2c4l] (score 5, diepte 2) Athletic socks under, warm socks over, roasty toasty. Office shoes and street shoes are not the same, I can't fathom wearing boots and more than necessary.
[hswonu6] (score 4, diepte 0) I don't know if anyone has mentioned this before but rubbers/ waterproof shoe covers/overshoes do wonders for me. They're not insulated but they cover the whole shoe so any exposed seam is plugged up so it keeps the heat in. Good luck out there hun!

https://www.amazon.com/gp/product/B000HHM964
[hsxcgzt] (score 3, diepte 2) Big heavy boots. Great for extra shitty weather, but not so great walking 10 miles a day for 6 days straight. I wear them when it’s raining/snowing/super cold, and regular shoes when it isn’t.
[hswlwrb] (score 3, diepte 1) Terrific vid! Thanks for posting.
[hsxl0d0] (score 3, diepte 0) You gotta get some NEOS if you deliver in the extreme cold. I promise you, you're feet will never be cold. You wear them over your normal work shoes. You won't need toe warmers.
[hsxm5qe] (score 3, diepte 0) Insulated NEOS and wool socks with some super comfy running shoes is the ticket. I walk a 14.8mi route daily and feet are the least of my worries. Insulated NEOS with the built in gator keeps any snow out of my boots, wool socks wick away moisture from sweat, and my extremely comfortable “On-cloudstratus” shoes do the trick. When temps are in the 20-30’s and there is no snow I stick with Darn Tough wool socks and “On-Cloudrock” waterproof boots for the win. These boots are so breathable and so waterproof foot stays dry all day. Only downside is also the upside- if there is cold wind blowing you will feel it through the shoe. That said I only wear on wet, relatively calm, moderate temp days.
[hsy9pr8] (score 3, diepte 1) I don’t walk bruh…I’m regular. Lol
[hsw73sb] (score 2, diepte 1) I actually just stuffed them down there. Definitely helped for the time being.
[hswqgde] (score 2, diepte 1) Pretty much this or overshoes. either way, you gotta sacrifice comfort for warmth and personally, I'd choose warmth when it's really cold
[hswdf51] (score 2, diepte 0) Wool socks and toe warmers. I've got nice Columbia boots though not postal. Toe warmers go down by my toes on the top of my socks and I can't feel them.
[hswn43x] (score 2, diepte 0) For deep cold days, get a pair of people socks or darn tough socks. One pair is all you will need. For cold but bearable days, any old wool socks will work.
[hswodt7] (score 2, diepte 0) There's a brand of socks called Heat Warmer socks.  (I buy directly from their website) They are made for people with circulation issues and the warmest "level" sock they have is super thick so I buy shoes 1/2 size larger but those socks save my feet SO MUCH on cold days.
[hswyvv5] (score 2, diepte 0) As most people have said already wool socks are critical. 

Also wear another jacket. Even if the rest of your body seems fine, the extremities are the first to get cold if your core is not kept warm enough.

Third, get the insulated waterproof overshoes on your next uniform allowance. I wouldn’t get my job done without them.
[hsw5xmw] (score 1, diepte 0) Try some foot warmers. Or even shove some hand warmers in your shoes
[hsw6quf] (score 1, diepte 0) Go check out socks at a Marshalls or tj Maxx or somewhere like that with discounted clothing. Should be able to find some thicker ones for cheap. Shoes properly enclosed will do you the most though, it sounds like. *laughs in postal shoe*
[hswvzsx] (score 1, diepte 1) Why do they suck to walk in? Was thinking about getting a pair.
[hsxq92f] (score 1, diepte 3) Are these the newer ones that zip up the side and not all leather, or older lace up only made of all leather? If new, yes hard to walk in. The old "Moutain Stalker" boot was awesome.
[hsxskjq] (score 1, diepte 4) Lace up all leather, postal approved ones.
[hswekty] (score 1, diepte 0 OP) nike boots
[hswgxl5] (score 1, diepte 0) I wore stretchy compression socks under wool socks.
[hswnn5i] (score 1, diepte 0) Merino wool socks and warm boots. A dress sock under a heavier sock will work in a pinch. If you are stuck with using your shoes, look into rubber overshoes. They'll keep your feet dry at least.
[hswoqk3] (score 1, diepte 0) Carhartts thermal socks. I'm a clerk but when I was in the Marines I rocked them during artic training and I was fine
[hswtl1r] (score 1, diepte 1) Can confirm. I'm a city carrier in Wisconsin and I love them
[hswr8f3] (score 1, diepte 0) Everyone’s body, circulation is different. Some good  ideas here.  I do a nice wool sock with a ankle cotton sock over it.  Then have have found some Kamik boots that work great for me; fit, warmth , comfort and walk ability.  I carry in Minne(snow)ta MN
[hswvtzg] (score 1, diepte 0) I use darn tough mountaineering socks.
[hswwsp5] (score 1, diepte 0) There are those warm hands things but for shoes
[hsx77zi] (score 1, diepte 0) You need wool baselayers from head to toe. I like smartwool brand - 250 weight. Two layers of socks are necessary.
[hsxodra] (score 1, diepte 0) Omni wool socks from Vermont Country Store (online) and insulated boots. Never had a problem in NE Ohio.

Edit: Merino wool sounds right also, haven't bought any in 4-5 yrs.
[hsxq362] (score 1, diepte 0) Carhartt cold weather socks
[hsxrqhi] (score 1, diepte 0) I wear two pears of wool socks with toe warmers and big insulated rubber boots and they work well in the morning but around 1-2 pm they’re freezing. I just take my break with the pro master heat blasting my boots and my feet are almost hot after.  It’s always an uphill battle keeping my feet warm. I can’t stop them from getting wet, idk if it’s sweat or moisture from the snow getting in (boots are new idk) but it just motivates me to go home quickly and put my slippers on
[hsxxvei] (score 1, diepte 0) What kind of weather are you delivering in? I got those socks that have like fur on the inside. Keep me toasty. Even don't notice much if they get wet.
[hsy1wno] (score 1, diepte 0) Uh, they provide hot toes. Slap that to the interior upper part of the boot, where the snow always sits, despite the image on my wrapper showing under your toes, I learned its all just foot sweat and pain. Good boots. Or, swap out the $30 Target boots for the other boots halfway through the day and re-up on dry socks and fresh hot toes. Good socks, bud, worth the $7.
[hsy33qt] (score 1, diepte 0) There's ice boots and then there's snow boots with velcro for swapping socks or heat quickly, there clunky slip overs and waterproof but non insulated and waterproof insulated short ankle and knee high versions there's insoles in the warmest tall mukluks and some thirift store ones that are lightweight but not much life left. Gotta pick your battles, there is no warm lightweight dexterous windproof waterproof moisture wicking sock/glove/boot  but you can hope for mostly and swap for whenever the weather changes in five minutes or next split.
[hsy8285] (score 1, diepte 0) Amazon winter socks lol
[hsy8eoh] (score 1, diepte 0) Walk faster
[hsz5ybn] (score 1, diepte 0) Two pairs of socks and idgaf I wore my uggs. Nothing can stop me 🤣☠️
[hsz6uzx] (score 1, diepte 0) I sport Milwaukee heated socks and water repellent silicone spray all over my shoes
[hszmjer] (score 1, diepte 0) I have wool socks and Neos insulated over the shoe boots are perfect for my feet. Even on cold days in the teens.
[hszrxd5] (score 1, diepte 0) Alpaca socks! Best for outdoors - lets your foot breath and not sweat. Don’t wear anything cotton! Wick that water away.
[ht0184a] (score 1, diepte 0) The brand Hot Hands makes "Hot Toes" that are adhesive patches you put on your toes (well, on your socks) and they work like a charm. I have Reynards Syndrome so i always need to bundle up extra. I can feel those hot toes through my double socks!
[ht08omq] (score 1, diepte 0) Never had cold feet before. Now cold hands I have had.
[ht20c2a] (score 1, diepte 0) One word Neuropathy...had same problem went to Dr.
[hswv7wf] (score -1, diepte 0) Plastic grocery bag works. Put on your socks, then a plastic bag and then your shoe. Then insulated neos if your have them.. Use the latex gloves from the office to keep your hands warm. It works. The plastic keeps your feet dry and the warmth locked in. This trick is done for most winter sports and hunting.

=== THREAD qmvuf0 ===
SUBREDDIT: r/securityguards
DATUM: 2021-11-04  SCORE: 15  REACTIES: 57
TITEL: Got any pointers to some Comfortable Black shoes for Security?
POST (source_id=post):
Text.

For reference as of now though, I wear Insoles in a pair of black Puma Trainers

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hjcn342] (score 15, diepte 2) What in the name of Paul Blart is that
[hjca111] (score 12, diepte 0) If allowed on your site I prefer 8” 5.11 Atac series boots.
[hjca3o9] (score 9, diepte 1 OP) The dress code only has sneakers, not boots
[hjce9xw] (score 9, diepte 0) When I worked training at a nuclear power plant, I always told a new class to get the best quality boots (in your case, shoes) they could afford.  There was a local place that sold imitation jungle boots for $25 that met our requirements.  Or, they could go out and spend more for a pair that would not be worn out in three months.
[hjco011] (score 8, diepte 3 OP) Well allow me to correct myself, the code says Shoes/Sneakers.

Its a multitude of Dress Codes, some venues even require Suits

But Webster Hall is chill with Sneakers. I do Concert/Event Security
[hjcnlob] (score 6, diepte 0) What environment do you work in that doesn't allow boots? 

Anyway, check what 5.11, Underarmor and Viktoz have. All are really great
[hjdyuna] (score 5, diepte 3) Couldn’t imagine having to wear boots everyday
[hjeo79i] (score 5, diepte 4) It’s not that bad, been doing it for the last 3 years for Hospital security. Personally, I prefer them for the extra ankle support, water protection, and over all toughness. I had a couple incidents now where coworkers with sneakers have broke their ankle bones while dealing with combative patients.
[hjcaruc] (score 4, diepte 0) Sneakers? 5.11 makes those too

https://www.511tactical.com/511-at-trainer.html
[hjflz1d] (score 3, diepte 5) Yeah there’s definitely sights that need boots i can see that but I’m pretty much a glorified receptionist. Some of my cao workers where slides to work but I’m a little more respectful than that lmao
[hjcq84h] (score 3, diepte 2) Oh interesting,  yeah check out those brands I mentioned, Solomon (could be incorrect spelling) is a good brand too
[hjd20qk] (score 3, diepte 0) I used to wear the Dr Scholl's oxfords. The relatively comfortable and when I last bought a pair, they were about $35. They're slip resistant. That would only last a few months, but they were the best shoes during that time.
[hjedmn9] (score 3, diepte 0) Crocs.   /s
[hjcnsmv] (score 2, diepte 1 OP) Concert Security, but correction it says Shoe/Sneaker in the dress code
[hjhtpt0] (score 2, diepte 3 OP) Yeah I dont Understand that either
[hjdockj] (score 2, diepte 0) No shoe recommendations as boots are required on my sites, but a reminder that good insoles are your friend.
[hjedwza] (score 2, diepte 2) They make work ones?
[hjedz1c] (score 2, diepte 3 OP) Crocs Unisex-Adult Men's and Women's on The Clock Clog | Slip Resistant Work Shoes https://www.amazon.com/dp/B08BZX3XZC/ref=cm_sw_r_cp_api_glt_fabc_3A527BWEBWY5GPEWQCPN
[hjemul1] (score 2, diepte 4) Wtf. It be even weirder if they did steel toe or composite toe.
[hjh0gvn] (score 2, diepte 5 OP) EXACTLY! These shits look comfy as hell though, imma wait to get a bit more “Bullshit Money” to play around with before I buy them though lol
[hjena1s] (score 2, diepte 0) Whatever those shoes nurses wear are…but in black
[hjeneto] (score 2, diepte 0) Merrel Moab mid is what I wear.  Technically a boot but barely goes above ankle.
[hjh9l8i] (score 2, diepte 0) Merrell tacticals are fucking solid.
[hjjq6pt] (score 2, diepte 0) Black Air Force One! The real ones know you mean business 🤣
[hjgh7hs] (score 1, diepte 2) 5.11 has or used to have non boots or low cut boots.
[hji8qsd] (score 1, diepte 2) Fuck it, wear the 5’11’s anyway, it’s a health and safety issue 

Hell I’d wear steel caps at a concert if that wasn’t illegal as shit for guards in my country
[hjcpilb] (score 1, diepte 0) These shoes are what I wear for work: 

https://www.newbalance.com/pd/626v2/MID626V2-2966.html
[hjh0rad] (score 1, diepte 1 OP) How they feel?
[hjhfuun] (score 1, diepte 2) I like them, much lighter and more comfortable than the tactical boots that people are recommending.
[hji8y77] (score 1, diepte 4) Because a good set of boots means your feet don’t want to die at the end of a 12 hour shift
[hjcqggq] (score 1, diepte 0) I wear either Bates Rush Low or Corcoran boots
[hjcstxw] (score 1, diepte 0) 5.11 boots
[hjcw32v] (score 1, diepte 0) All black Hokas
[hjcy3s7] (score 1, diepte 0) I have a pair of adidas 19amd. I have wide feet but they’re great for walking in
[hjd5uj7] (score 1, diepte 0) If you'll pony up blundstones are worth it
[hjedvy8] (score 1, diepte 1 OP) The work ones I assume 😂
[hjegkl1] (score 1, diepte 0) I go with Thorogood high gloss duty boots: comfortable, durable, easy to keep clean, look professional, and made in the USA.
[hjh0ow4] (score 1, diepte 1 OP) Alot of Nurses in NY tend to wear Crocs, Whether its the ones with charms or the On The *Croc* slide ons
[hjeuuhs] (score 1, diepte 0) Redwings makes some fine shoes.
[hjeyrwv] (score 1, diepte 0) Nike vapormax plus for light and super comfortable

I patrol all night and switching from boots to these is life changing
[hjezbdl] (score 1, diepte 0) Since my work place only requires "black shoes" I use black construction shoes.
[hjfk1e4] (score 1, diepte 0) Bates make great shoes
[hjfx39u] (score 1, diepte 0) I got these 02 air black non slip work shoes from Walmart pretty good
[hjfxeek] (score 1, diepte 0) I'm also looking for comfortable black shoes to wear, however, the dress code it must be dress shoe.
[hji968b] (score 1, diepte 1) I’m yet to see any sites except real upper class stuff that don’t let their guards wear boots
[hjjhpqa] (score 1, diepte 2) It's luxury store.
[hjjmood] (score 1, diepte 3) Define luxury
[hjq59v1] (score 1, diepte 4) Expensive, fancy and rich people shops in those stores.
[hjq895n] (score 1, diepte 5) Rich people rarely go to shops directly though, sounds upper class

You could get away with 5’11

Sounds like someone just doesn’t like boots
[hjq9xm2] (score 1, diepte 6) It literally says on website, it's high end luxury store. I don't see much people entering the store, however, it has been a few since I been there who entered the store. Some purchased in stores, or picked it up from their online orders or mainly shops around for gifts. 

I actually enjoy wearing running shoes or boots. I dislike wearing dress shoes especially for long periods of time.
[hjg7g69] (score 1, diepte 0) I have been wearing New Balance for years. Just get a pair that's all black. Pro tip: once you know the size and width that you wear in New Balance, you can then buy the same sizes and width online and it will fit perfectly. All styles of New Balance run the same
[hjga5zk] (score 1, diepte 0) I wear all black new balance 990s. There's nothing better. Fuck 5.11 all day.
[hjgfbt8] (score 1, diepte 0) Adidas has some boots, I found them really comfortable. My site was laid back so I had them were I could slip them on and off but still stay on if I needed to run
[hjgu3d7] (score 1, diepte 0) Under Armour Men's Micro G Valsetz
[hjh07uo] (score 1, diepte 0) I got some nice black non-slip Dr Scholls from Walmart when I worked for Walmart.
[hjhux1c] (score 1, diepte 0) Keens
[hjnzz23] (score 1, diepte 0) Nike Monarch: black 4E wide.Simply awesome for my 12 hr shifts!

