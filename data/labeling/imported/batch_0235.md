# Label-batch batch_0235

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
Schrijf het resultaat naar `batch_0235.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1q4hegw, wcp9rf, 1b03hdx, 1px54yq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1q4hegw ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-01-05  SCORE: 46  REACTIES: 47
TITEL: Don't forget to get your free insoles with your Zappos order. My site has been bad about communicating, but it's on top of the normal shoe credit
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nxsz81d] (score 26, diepte 0) Those insoles are terrible!
[nxso75a] (score 12, diepte 0) Those reeboks fuck my feet up. Too narrow at the toe. I got blisters after a week.
[nxsj6h2] (score 5, diepte 0) My credits still haven't reset yet. I wanna place my damn order already
[nxsjv5s] (score 5, diepte 2) There's no "fix". Some sites get the credit in January. Other sites in June. But if you hit up the chat, they can apply the credit 😉. I get 2 pairs a year that way.
[nxu1d6a] (score 5, diepte 0) Those shoes are horrible.  Don't get them . Get sketchers they're better.
[nxt9t2u] (score 4, diepte 1) I agree. They are heavy and the strap that goes around the ankle makes everything worse
[nxsrcvn] (score 4, diepte 0) Fuck those insoles! Dr Scholls are 10 times better and cheaper. Those things feel like you're walking on plastic 😂🤣
[nxsi3bo] (score 3, diepte 0) Oh yeah, it's shoe time!!
[nxskq1m] (score 3, diepte 4) Zappos. Just tell them you usually get the credit in January and they'll give it to you no questions asked!
[nxskdwv] (score 3, diepte 0) I was trying to figure out how to get the insoles myself but ended up getting a set for Christmas so said screw it and just got the shoes instead they’ll be here tomorrow. God knows I need new shoes and insoles both got hella holes in em 😭
[nxsr2d1] (score 3, diepte 2) Year before we got three.   I don't think my site knows what they're doing.
[nxxoxtl] (score 3, diepte 1) ![gif](giphy|m6SMvGUAVvViOCDj1e)
[nxt63l3] (score 3, diepte 0) Those insoles did nothing but made my feet worse i bought my own shoes and my feet are lot more comfortable
[nxt64so] (score 3, diepte 0) those insoles make my feet hurt. i have flat feet and the protalus are bent af
[nxt9yo8] (score 3, diepte 0) Those reeboks hurt. They are heavy on the feet.
[nxuo7iw] (score 3, diepte 0) Volcom FTW
[nxwo3xb] (score 2, diepte 2) 5.11,  Bates, and Airwalks have been the best ones for me. Both pairs of Reebok wore the soles out in 2 months
[nxsjcue] (score 2, diepte 1 OP) Damn, I didn't know they were timed differently. Hope it gets fixed for you soon!
[nxskg91] (score 2, diepte 3) Mine has reset on January 1st the last four years but not this year for some reason. Which chat are you talking about? Zappos or the AtoZ?
[nxst2ry] (score 2, diepte 6) No problem! I'm about to order mine 😂.
[nxsp17f] (score 2, diepte 1) You'll get yours in June then. It's site dependent.
[nxsqbl4] (score 2, diepte 0) https://preview.redd.it/79uoon6shibg1.png?width=1344&format=png&auto=webp&s=f24513eee3b664a92056b871398118fbc8799e90

Here's the shoes I got.
[nxt1fci] (score 2, diepte 0) I will definitely just be putting on some new dr scholls insoles when my new work paid arrive.
[nxttcfn] (score 2, diepte 0) Thanks for the reminder! I had already ordered my new shoes and forgot about the free insoles. Another order placed for free.
[nxshlc2] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[nxsinfl] (score 1, diepte 1 OP) Thankfully--my Pumas from last year are still holding but they definitely took some serious abuse. Gonna try another brand for some variety, but if it doesn't fit right I'll gladly swap back. Good low top shoe that was quite comfortable, and even more so after 3-4 weeks of break in
[nxss5qa] (score 1, diepte 5) Basically worked. They told me they needed to enroll me in the program as it was a different process than the last few years (No idea what they are talking about) but after saying yeah go ahead the discounts were reset and I placed the order. Very odd but thanks for the tip!
[nxtao2m] (score 1, diepte 3) I’ll try
[nxv6te1] (score 1, diepte 3) What chat 👀
[nxv9a65] (score 1, diepte 4) [Zappos](https://www.zappos.com/tng/chat.zml)
[ny0mau0] (score 1, diepte 3) I just ask a manager to get me a credit
[nxsmfol] (score 1, diepte 0) I have to wait until June
[nxsoges] (score 1, diepte 0) are we getting the shoe credits now.   Last year my site made us wait until june
[nxsoxmr] (score 1, diepte 0) Hey I had those shoes long ago
[nxwdv4p] (score 1, diepte 1) cheaper than free?
[nxwjx5f] (score 1, diepte 2) I'd rather pay for comfortable insoles rather than get uncomfortable ones for free. Your milage may vary.
[nxwm8dj] (score 1, diepte 3) that math ain't mathin. you could get both
[nxwpqgd] (score 1, diepte 4) No mathin involved 🤣🤣. U get the free ones, I don't care how your feet feel. I only know the free insoles aren't worth it.
[nxsvptu] (score 1, diepte 0) I have tried the CAT sneakers and they really hurt, does anyone have a good recommendation?
[nxswrm5] (score 1, diepte 0) I got 2 pairs of shoes and insoles totaling $305 and it was free
[nxt3o1n] (score 1, diepte 0) I’d rather pay for decent insoles than to receive that hard garbage excuse for an insole again, but thanks anyway. 😂
[nxt85rj] (score 1, diepte 0) I don’t know why, but I always get my voucher in like June
[nxu216j] (score 1, diepte 1 OP) Sounds good, I'll check those out!
[nxucwbr] (score 1, diepte 0) I don't know why those insoles are priced at $65, I've worn Dr Scholls that are more comfortable
[nxukx24] (score 1, diepte 0) My Ars FC site normally resets on June 1st, I saw where it's Jan 1st. Tried but no credit
[nxx0e47] (score 1, diepte 0) It’s showing I owe 30 dollars
[ny32xxl] (score 1, diepte 0) Hmm the insoles are full price for me
[ny3gsom] (score 1, diepte 0) Those insoles suck
[opxixnq] (score 1, diepte 0) Mine only takes off 33 out of the 65 for the insoles.
[nxss668] (score 0, diepte 0) You guys get shoe credit?😭
We in the UK are thankful that we get shoes, the sparco ones😂

=== THREAD wcp9rf ===
SUBREDDIT: r/army
DATUM: 2022-07-31  SCORE: 237  REACTIES: 47
TITEL: Enlisting as an 18x with a club foot and a tail.
POST (source_id=post):
Hello, i wanted to enlist into the army with a club foot and a tail. My club foot is mild, causes no pain and doesn’t prevent me doing anything physical as long as I can keep my forward momentum going. I think my mom took thalidomide when she was pregnant, but my dad says it's not polite to ask her about it.

My tail is only about 8 inches long and non-prehensile, but I can wiggle it if I concentrate.  I'm thinking that it will help me steer when I'm parachuting into combat.

Would i need a waiver either of these?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iidsr5s] (score 259, diepte 0) *** searching furiously for the original.
[iids1zm] (score 70, diepte 0) That waiver is only approved if you also have a hunchback.
[iidv55p] (score 55, diepte 0) If you drag your knuckles, that’s extra points. How do your toenails look?
[iiemk5z] (score 48, diepte 1) The closest thing I could find...(2 hours prior to this post)  


https://www.reddit.com/r/army/comments/wcmeke/enlisting\_in\_the\_usar\_with\_bowed\_legs/
[iidtyr7] (score 38, diepte 1) It was a trip
[iies28c] (score 36, diepte 2 OP) Winner Winner Chicken Dinner
[iiefozx] (score 36, diepte 0) As long as that tail has hair, I think the MEPS gang would find it adorable and greenlight you "fur" sure.
[iiejheq] (score 21, diepte 1) >Eddie Murphy thinking meme

Uh... that's not Eddie Murphy.  It's a British-Nigerian actor named Kayode Ewumi.
[iiefcvl] (score 19, diepte 0) They told me I couldn’t get an eyesight waiver for 18X but I got a waiver for 11B and picked up 18X in basic *Eddie Murphy thinking meme*
[iiefvt3] (score 19, diepte 0) Homie where is the placement of the tail? For aerodynamics of course.
[iieuriq] (score 19, diepte 0) Sir, please go to the Marine’s office next door.
[iiehygr] (score 16, diepte 2) Please link it
[iiecqas] (score 16, diepte 0) Why am I hard?
[iie4nil] (score 15, diepte 0) Won’t pass the airborne physical.  Maybe try aerials ass-salts.
[iieoub8] (score 15, diepte 0) Were you born in the Jersey pine barrens by chance?
[iidy5ro] (score 14, diepte 1) That’s the thing. Maybe there isn’t one?🤣
[iiemm5x] (score 13, diepte 2) Awkward…
[iiei8gz] (score 12, diepte 0) Roll tide...
[iiewvdz] (score 11, diepte 3) Wiggling the tail…….  Still giggling.
[iienpnh] (score 10, diepte 1) It’d be weird if you weren’t
[iiekqh5] (score 8, diepte 0) Prehensile tails get you an automatic go through to Robin Sage. Since yours is not, you have to go through everything.  Good luck.
[iiery0c] (score 8, diepte 0) A fucking air rudder lmao
[iieptk1] (score 7, diepte 2) I’m gunna ask the medic for more viagra because I don’t think I’m hard enough.
[iieh30k] (score 7, diepte 0) I really want to type up something witty but I just can’t. 

Umm … place an order, with your tail?
[iigo7id] (score 6, diepte 1) and it's a long 18 years until you have...[SANCTUARYYYYY](https://www.youtube.com/watch?v=c5zzRcKlxKI)
[iiemk3q] (score 6, diepte 0) How fast can you bear crawl a 2 mile?
[iiezups] (score 6, diepte 0) "What's thalidomide?"

*Googles it.*

"Jesus Christ..."
[iif1ndz] (score 6, diepte 1 OP) It's a joke within a joke
[iifi6dw] (score 6, diepte 0) Tracking all that this is meta, but...

A true vestigial tail in a human is so extremely rare that it isn't specifically covered in the DODI (like 40 cases ever documented in the medical literature).  If it were actually 8" long as described, I'd lean towards disqualifying you under the generic "I dunno man, but it doesn't sound right" clause (5.30.i, "History of any condition that may reasonably be expected to interfere with the successful performance of military duty or training...").  Would have to come see it at MEPS though.  And call everyone else in to see it too.  

Strike that, I'd let it through and spend the rest of my life cataloging your military career, for science!

Otherwise, club foot's actually ok as long as you can get your boots on and still walk/march/run/jump.
[iifthlb] (score 5, diepte 1) Oh, you bastard 😂😂
[iiexzn7] (score 4, diepte 2) I don’t think it was “eyesight” they gave him the waiver for.

Edit: or maybe it was and that’s why he thinks they look the same?
[iie9s84] (score 3, diepte 0) Bro why isn't this Chad real
[iiezyl1] (score 3, diepte 0) If only :(
[iifozqs] (score 3, diepte 0) Your tail can help unopen the box of MREs in the back while you drive the LMTV
[iifp3nz] (score 3, diepte 0) You're like the best friend from Shallow Hal with the tail. Does it wiggle when you're excited too?
[iifzqnw] (score 3, diepte 0) Are you the jersey devil ?
[iig7ngq] (score 3, diepte 0) Sighs in four years from retirement
[iih3kbz] (score 3, diepte 0) Did you get lost on the way to the Navy recruiter?
[iigofch] (score 2, diepte 2) I mean, there's a little resemblance, but...yeah, different dude, dude.
[iiek8vv] (score 2, diepte 0) I would think these things are more of an advantage really. You have to go native with the target populace.
[iif0c3y] (score 2, diepte 0) Can you carry anything heavy with that tail? Might help during team week. Promote ahead of peers!
[iifsuun] (score 2, diepte 0) 8 inches? Did you round up to the nearest 3 inches relax buddy
[iig9bh7] (score 2, diepte 0) Just go to the 90 day pre basic training at Ft Jackson and we’ll get you ready trooper.
[iig9xk8] (score 2, diepte 0) I’m sorry, where’s the original post for this one 😂😂
[iigt0gr] (score 2, diepte 0) If it was me. I’d be wiggling that tail on only fans and posting that club foot on feet finders. You’re gonna make more money.
[iihavyn] (score 2, diepte 0) If you have a tail you will receive orders to 1 Fury or 2 Fury.
[iifcnqu] (score -6, diepte 0) Was this supposed to be funny?

=== THREAD 1b03hdx ===
SUBREDDIT: r/hiking
DATUM: 2024-02-26  SCORE: 1  REACTIES: 47
TITEL: My feet hate shoes 
POST (source_id=post):
I just went on my first overnight hike and loved it. I would love to do it more often but don’t think I will be able to. 
My toes and the backs of my heels all have giant blisters. 
I always get blisters so I was expecting this and preemptively put fabric Band-Aid strips on all hot spots and problems areas. When I got home and pulled the bandaids off all of my skin came of with them. 
I also wore wool socks and probably should have used hikers wool in between my toes. 
The shoes I wore are the best pair I own in terms of comfort. 
I also have plantar fasciitis. 
Does anyone have any suggestions on how I can avoid this kind of blister in the future? 
I don’t want to give up hiking just because of the pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ks5ag71] (score 35, diepte 0) You need to make sure that your boots fit right. If you still get blisters just tape ‘em up, or you can work through the pain until your feet gets used to it, that’s what I did.
[ks5da2q] (score 14, diepte 2) Leukotape is the best IMO, it's the thru hiking standard.
[ks5b1bo] (score 12, diepte 0) For some, finding the right shoe is easy.  For others it most definitely is not.  You need to find shoes to hike in that work for you.  You should try both boots and trail runners.  Whatever you end up with, it needs to feel good right from the start and you should not have any slippage.  It's the slippage that causes blisters.  Also wear darn tough socks.  Also consider sock liners if you are still getting blisters.
[ks5b2v4] (score 9, diepte 0) Fuck boots. Wear what is comfortable. Most boot wearers just have ankles too weak to handle trails without them.

Context, I hike in Eastern Aus.
[ks5c77l] (score 7, diepte 2) When I was trying to mitigate my own blister cycle, I found lots of people recommended duct tape. That seemed like a nightmare. I eventually found one recommendation for gaffer's tape. That was a game changer for me because it didn't pull skin off. I tape my known hot spots with it and it comes off cleanly. I also use REI silk liner socks under my other socks. You can get them on sale for like $11. Blisters form because of moisture. The liner socks help keep your feet from sweating. I never had to change shoes, I just needed to switch up my socks and tape. Good luck!
[ks5apa9] (score 7, diepte 0) Foot powder. Moleskin. Wear properly fitted shoes or boots. 

You should have between ⅓" and ½" between the end of the shoe or boot and your longest toe. You can check this by pulling out the insoles and standing on them shoulder width apart. You should have *0* slippage-- no slippage at the heel, your midfoot, your forefoot, your instep, anywhere. The shoes or boots should flex where your toes flex. They're should be no discomfort-- no hot spots, pinching, rubbing, burning, or pressure. They should be wide enough that your toes don't touch the sides, but your feet should be locked in from the heel to the ball of the foot. They should be sized to fit in this fashion *with* the socks you intend to use.

You should probably be using insoles. They prevent unnecessary flexing of your feet, support your bone structure, and help lock in your feet. Pick an insole that matches your arch height, not one that is too tall or too low. 

You may need entirely different footwear. Everyone has different feet that require different fits. 

Do not settle when it comes to foot health. 

I'm not keen on trail runners, so I can't offer suggestions for them, but here's a solid list of boots to consider:

>Asolo TPS 520 GV Evo. Asolo TPS 535 LTH Evo. Asolo Fugitive GTX. Lowa Zephyr. Lowa Renegade. Lowa Camino. Lowa Tibet. Scarpa Kinesis Pro GTX. Scarpa SL Active. Scarpa Zodiac Plus GTX. Zamberlan Vioz GTX. Zamberlan Vioz Lux GTX RR.
[ks5alhk] (score 5, diepte 1 OP) Thanks for the tips! What kind of tape do you use?
[ks5hozi] (score 5, diepte 2) I wear trail running shoes, I don’t even own hiking boots. I hike most weekends, 3-8 miles/day in Colorado.
[ks5cb58] (score 5, diepte 0) * Injinji Toe Socks with wool outer. 
* OTC Plantar fascia inserts (like Dr Scholl's).
* Non-waterproof, highly breathable trail runners.  
     * My feet sweat like mad, making gortex suck.  
* Blisters happen with friction.  
     * Either shoes aren't fitted correctly or
     * not laced securely.

I personally prefer wide toebox with a narrow bridge and heel cup, like Altra Lone Peaks or Topo Athletic Terraventures.  They both secure my heels and lets my toes spread out.
[ks5ee8r] (score 5, diepte 0) I don’t like the traditional liners recommended for hiking. For me they seem to increase blisters. So I find that compression socks on first then I love DarnTough socks. I have a wide foot so Keen and Topo have been pretty good. Plus no trail runners for me so gotta go hiking boot. KT tape might help (I use often). Easy to obtain.
[ks5b0ba] (score 4, diepte 2) Kinesiology tape or sports tape
[ks5cbld] (score 3, diepte 3 OP) Thanks so much. You’re giving me hope!
[ks5wnsp] (score 3, diepte 4) Liner socks should help a lot, but properly fitted boots are a must. Go to REI or the equivalent and get help fitting boots
[ks5b8ya] (score 3, diepte 1 OP) Thank you so much for this advice! Very comprehensive and is going to help so much when I’m looking to buy some new shoes. 
It’s always an issue for me. I walked on my toes a lot as a kid and I think that had caused me a world of issues. 
My feet were definitely slipping on the uphill parts of this hike. 
I am going to see a podiatrist in a couple of weeks so hopefully I can get some really good insoles and check out some of the boots you’ve suggested with insoles and good hiking socks. 
I’ll also checkout foot powder and moleskins. Those are new concepts for me! 
Thanks again.
[ks5d31i] (score 3, diepte 2) Sure thing. A podiatrist can be helpful. A lot of people benefit from orthotics. They take some getting used to, though. If you find you don't like them, experiment with insoles from these brands: Cadence, Superfeet, Tread Labs, Ōboz, and SOLE. If you get GTX footwear, be careful what insoles you put in them. Insoles with ridges on the bottom can chew into GTX lined pretty badly. 

Trail runners are worth a shot, but like boots, they're not for everyone. It depends upon the climate you're in and your own physiology. People will argue for both until they're blue in the face, but ultimately, it's just situational and personal preference. 

I use boots because I have EDS, so my joints are shot. They also work better for my environment. We've got a lot of scree, sharp rocks and sharp foliage; we often get freezing temperatures and heavy snowfall at times during the winter. Think about your own body and your environment when you choose whether to go boots or trail runners.
[ks5axw1] (score 3, diepte 0) You need properly fitting footwear and good socks.
[ks5bir8] (score 3, diepte 1 OP) Thanks for the tips! I’ll investigate all options :)
[ks5pju9] (score 3, diepte 2) Yeah, and you may have a misunderstanding about what a comfortable shoe is vs. one that is comfortable AND fits well. You can have a shoe that's too big, but it's fine for casual/daily use and you're accustomed to the big, open feel of it, but if you put serious miles on it, that big size is going to cause friction and blisters. I think you need something that's a bit more snug.

You might try something like an Altra Lone Peak. They have a big toe box and lots of room for your toes to move around, but they're designed in such a way that the shoe opening locks in your heel and ankle pretty well, so while you can wiggle your toes, your foot won't slide around sloppily due to the locked in rear/heel foot area.

I wore Lone Peaks for a few seasons; so comfortable, they're like hiking in slippers. However, I noticed that all that movement up front seemed to put more motion into my ankles and foot bottom and my feet would be sore at the day's end. Not so sore that I couldn't do another 10-15 miles the next day (backpacking), but a bit annoying. I have since switched to Hokas, which are super comfortable and grippy.
[ks5n41t] (score 3, diepte 0) don't wear a new pair of hiking / shoes on a trip until they are broken in 

make sure hiking / shoes boots fit like a glove 

try 2 pairs of socks 

carry moleskin or similar
[ks5ayxx] (score 2, diepte 2) Hampton Adams Phala Tape is what I use. It's the best I've found. It doesn't take up much space in the boot or shoe, but it does a good job putting a layer between your skin and your footwear.
[ks5m5qo] (score 2, diepte 2) I’d recommend Leuko tape, commonly referred to as K tape. It is self adhesive but not sticky on skin. It does ok in the water, especially once it’s set (a few hours of hiking). If you have sweaty feet it can come off.  It’s best done as a preventative measure but works well over hot spots with no additional dressing, or over a nonstick bandage covering a blister.  I usually change it every 3-4 days if it lasts that long just to make sure nothing is awry. 

It also sounds like you have the wrong boots. Blisters are caused by friction, usually because the boots are too big and your foot moves around, or because it’s too small and causes a pressure point which creates heat, intensifying any movement.  

If you have slop with in your current boots, move to a two sock system.  A thin pair of 100% merino under thin to mid thick pair, either merino or merino blend outer. If your feet sweat get something with good ventilation.  If they don’t you can go heavier if desired.  Staying dry is the key.
[ks5bf61] (score 2, diepte 1 OP) I am from Eastern Aus! Wild. But I’ve been hiking in New Zealand over the weekend. what do you wear for hiking?
[ks5utvq] (score 2, diepte 1) Injinji + Altra is where it’s at. Work with your foot shape, not against it!
[ks5grmm] (score 2, diepte 0) First time I had a hike without blistering was when I decided to wear my barefoot shoes because it was hot. I was expecting to just wear them for a few hours and switch back to my boots… ended up wearing them for the next three days of the hike. Merrell trail gloves. I ended up getting some xero boots for cold weather, they’ve worked well for me also. Super thin sole. Don’t feel like you need to wear boots, you just need something that fits well and isn’t moving against you. Another upside of barefoots is the light weight helps with the knees too
[ks5s5ta] (score 2, diepte 0) I am extremely blister prone. Have never been able to find a shoe that doesn’t give me blisters somewhere on my foot. I find a shoe that doesn’t give me blisters on my heel, I get them in between my toes or on the balls of my feet. My doctors have told me I may need custom to ever find a shoe that doesn’t give me blisters after a long time, and even then I may still get them due to the way my skin is built. I can’t think of a single spot on my foot where I’ve never gotten a blister.

In addition to finding your best shoe, applying spray antiperspirant to my feet the night before a hike and the morning before has helped. Monistat chafing gel on your feet may also help. Moleskin doesn’t work for me for all hot spots because it will often rub off, but it may work for some. Some people have luck with the individual toe socks if you end up finding an almost perfect shoe with toe blisters. 

You have to find the right socks too, and what works as a mass blister recommendation may not work for you. For me, my heal bone is so short and narrow that for most shoes I need socks with some sort of compression or blister tab or they just aren’t staying on.

All that being said, I have still yet to find an actual hiking shoe that works for me. Best I can hope for is sneakers with a lot of traction because I need a lot of foam to prevent blistering. Fortunately I am at an age where I don’t quite desperately need the ankle support. And I danced for years so I have pretty good balance and flexibility/strength in my ankles. 

And I still get blisters SOMEWHERE every time.
[ks623pa] (score 2, diepte 0) I have horrible feet.  Best thing I did was get the book Fixing your feet and a rei membership so I can try out new hiking shoes on trails and return the ones that don't work.  It took a lot of trial and error to find the right combination of socks, liners, insoles,  shoes, and lacing.


Just to add what works for me.  Atlas timps, darn tuff light hiking socks, socks liners, sof sol full length for pf, and heel lock lacing.   I also always carry lukeotape (wrap it around a hotel card) and some mole skin.   I keep my feet as dry as possible and take my shoes off to switch to crocs to let them rest.   Also lots of heel raises and soaks in cold rivers for the plantar fascitis.    

The timps work for me but typically zero rise doesn't work great for people with plantar fascitis. So they experiment with all types not just the popular shoe.
[ks9a6cu] (score 2, diepte 0) I switched to keen Newport sandals last years and what a difference they made.

Obviously this is not for winter hiking. I gave up on that.

To avoid blisters I use the end of socks to protect my toes. This works better than Tape.

I was getting blisters. That's stopped now.

I also have PF too.

I've got a lot of other physical mobility issues that give pain with hiking.

Switching to the keens also helped that.

Obviously sandals are terrain dependent. I do a lot of cliff walking. It's also great on the beaches as the sandals come off and I walk mile after mile barefoot in the sea and on the beach.

I don't do any long distance hiking in boots anymore
[ksbo791] (score 2, diepte 0) WrightSocks anti blister socks. I get the big friction blisters on balls of feet and forefoot without them. Better than double or liner imo.  

My wife uses injinji for between toe blister protection.
[ks8munc] (score 1, diepte 3) Duct tape works great as a preventative, but not as good of you already have a blister.
[ks8mrco] (score 1, diepte 2) I've used duct tape to prevent blisters and it worked great. It's cheap and I had it on hand. If I already have a blister than leukotape is nice because it's got some cushion.
[ks5i4ry] (score 1, diepte 2) Highly suggest going to a local running store if you can. Ask around and try to find the best one near you. Those folks are really good at shoe fit, IME.

Also, as soon as you feel a hot spot, STOP! Take off your shoe and sock. Look for debris or a cause of the rubbing. Apply either deodorant if it's dry to increase lubrication or a layer of Leukotape if your sock/shoe is wet to provide protection.
[ks6xeuk] (score 1, diepte 2) Size wide (E). Not regular (D). If your toes are blistering the toe box is not big enough.
[ks85bqy] (score 1, diepte 2) Buy shoes from a store that allows return of used gear for a full refund. My preference is REI. It lets you keep at your shoe buying journey until you find the ones that work for you.
[ks5clgq] (score 1, diepte 2) Volleys. Durable enough to last, flexible enough to avoid blisters and dry very quickly on wet days. Have worn Salomon cross in the past, but I can't go past a pair of classic Volleys for hiking.

I did the Katoomba to Mittagong recently in them, and am very partial to using them as canyoning shoes also.
[ks7sx0c] (score 1, diepte 1) I’m conflicted haha! I agree with half of your statement about wearing what’s comfortable, but boots definitely have their place in hiking for obvious reasons. It really comes down to wearing what’s proper for your own feet as you’ve mentioned. I prefer trail runners from a comfort standpoint but I also know that I have a tendency to stub my toes by kicking the shit out of a stump or rock on trail by accident, and boots have saved my toes many times.
[ks5jad5] (score 1, diepte 0) Anti-perspirant! 

Moisture is the enemy and some people generate a lot more of it. There are anti-perspirants specifically for feet but a good general spray or spray-powder anti-perspirant can work. There are studies, although small-sized ones, that support this.
[ks5je53] (score 1, diepte 0) Check out hoka shoes, they have trail options now. It completely cured my plantar fasciitis. I haven't had a foot blister since making the switch.
[ks5lnb8] (score 1, diepte 0) Maybe try different footwear? I left my pointy looking hiking shoes for more wide toebox (non barefoot tho, i love cushion for my foots) and its game changer for me, i get a lot less tired now. YMMV tho
[ks5qll5] (score 1, diepte 0) FWIW I can't wear hiking boots.  I wear asics gel nimbus 1.5 sizes larger than my normal shoe size and use the heel lock shostring tying method.  I also wear injiji toe socks.  Haven't had a blister in forever and I do 20+ mile days, many days in a row.
[ks5shey] (score 1, diepte 1 OP) It sounds like you feel my pain!! Im hoping the podiatrist can shed some light because I feel like it’s my foot that could be the issue. I keep spending money on solutions but nothing seems to work. I’ll have to try it all! 
Thanks so much for the tips.
[ks5ssda] (score 1, diepte 2) Yes, my foot is the majority issue for me! My podiatrist has basically said I have the strangest combination of issues and abnormalities with my foot that it’s extremely difficult to find a factory shoe that would cater to all of them. And it’s not like I have a million dollars to spend testing every shoe out there. Best of luck!
[ks5sdq2] (score 1, diepte 0) One of two things is going on here.

If you generally get skin problems from wearing shoes, such that you can't wear shoes through a normal day at school without your feet breaking out in blisters or a rash, this is a condition that some people deal with and it's one of the reasons hiking sandals exist.

The other possibility is your hiking shoes don't fit right. Find the most serious running shoe store in your area. If they don't host a run club that gets at least a few dozen attendees weekly, keep looking. Once you find that store, go in for some trail running shoes and tell them about your blister problems. Listen carefully to their advice. Go through the fitting and bring home trail runners that fit, and maybe some socks and sock liners. These are your new hiking shoes. That's your new active-footwear store. Follow the breaking-in advice they give you before doing another overnight hike. You're welcome.
[ks5tec0] (score 1, diepte 0) What type of shoe/boot were you wearing.  Lots of got advice on here and I agree on seeing a podiatrist to ensure you get the best advice. 

I only wear boots in the snow and for everything else it is comfortable trail runners.  

One tip if your foot is sliding is lace your shoes up a little loose the. After the second to last lace holes (closest to your ankle) wrap the laces around each other 4-5 times then crank hard on the last set of laces (with boots you do this tight lacing for the laces going up the ankle.  This wrapping 4-5 times isolates the tension to just the top near the ankle and keeps the foot from slipping forward (or back) while leaving the toe box and instep loose and more volume 

For PF, massage arch prior to getting out of bed (tennis ball on floor works great). Immediately slip on sandals or footwear that had arch support (futbol sandals work great) avoid waking barefoot on hard surface like tile or concrete (especially 1st thing in the morning).  Get arch support inserts.
[ks5uybl] (score 1, diepte 0) Shoes that fit well and that your feet are used to are most important. BUT - a thick coat of Vaseline on your feet (and no, it will never really wash out of your socks) will prevent blisters. But I do mean a THICK coat. It's kind of gross, but it's my go to for breaking in new shoes. Also good for wet conditions. It's a trick I learned from an eco-challenge racer.
(3 reacties met lagere score weggelaten)

=== THREAD 1px54yq ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2025-12-27  SCORE: 0  REACTIES: 47
TITEL: Comfy Disney shoes
POST (source_id=post):
Hi fellow Disney adults lol I really need a comfy pair of sneakers for my trip next month. Something cute but with good arch support!! 

Thanks :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nw8hp15] (score 26, diepte 0) Go to a running store and have them fit you correctly for your foot. Every foot is different and they can tell you what you need. I have a great pair of new balances from doing this.
[nw8ed6x] (score 14, diepte 0) Brooks
[nw8d6nx] (score 11, diepte 0) Hoka Clifton and/or Bondi. There are so many colors too!
[nw95enk] (score 7, diepte 0) My wife swears by her Hokas. I have a pair too and they're legit for park days.
[nw8s604] (score 6, diepte 1) I thought everyone was over hyping these things. Husband and I went to Disney earlier this month thinking we'd be fine with our New Balances. We were so miserable we went to Disney Springs halfway through the trip and bought Hokas. I got Clifton he got Bondi. It saved the trip.

There is also a store there that sells compression socks. I highly recommend!
[nw8f5or] (score 6, diepte 1) Especially if you can get the run Disney brooks. Current are stitch but you can also find Mickey and Minnie. 

I have a pair of Mickey Brooks that I use when I go to the park.
[nw9tkzh] (score 5, diepte 2) Compression socks with my Hokas are how I can do Disney without wanting to die at the end of the day!
[nw8o6wc] (score 5, diepte 2) I have the Minnie Brooks that I can't wait to wear to the parks when we go in May!
[nw9v4a1] (score 4, diepte 3) This was my first time wearing them but I'm a believer!
[nwaghla] (score 4, diepte 0) I recommend Hoka’s. My wife got me a pair of Hoka Arahi 7’s discounted at Ross. Super comfortable walking through the parks putting in 8-10+ miles per day at parks.
[nwcvofj] (score 4, diepte 1) +1 Hokas, like walking on clouds!
[nw8ey9a] (score 3, diepte 1) Clifton 10 are great.
[nw99lmn] (score 3, diepte 3) I saw a few wearing those and they are adorable!
[nw8s2tv] (score 3, diepte 1) Lucky you 

I need sneakers to do more than 5k steps.
[nw92ku6] (score 3, diepte 0) Go to a running store. They'll analyze your feet and arches to get the best fit. What might be comfy for me might make your feet feel like they're on fire.
[nw9fxtp] (score 3, diepte 0) My girlfriend and I bought the Hoka Clifton 10s for our trip this past week. They were amazing! We did all of the parks open to close and Disney Springs over the course of five days.
[nwcvw1n] (score 3, diepte 0) I wouldn’t be able to spend more than one full day in the parks without my Hokas. With them, I can spend an entire week back to back walking around the parks with no problems despite having food problems.
[nw9agrn] (score 2, diepte 4) I'm generally a Hoka girl, but i like Brooks, too. And I could not pass up the Minnie shoes. Too cute for words. And they are SO COMFORTABLE!!
[nwek3ex] (score 2, diepte 2) I find the glycerins have a decent toe box. I always get wide just for the extra room too.
[nw8ng0i] (score 2, diepte 0) I am going to be the contrarian here, but I never wear tennis shoes to the parks. We go during the rainy times and if my shoes/socks get wet I am OUT.

I have a pair of Dr. Scholls sandals I wear and a pair of Sanuks. I alternate them so there is no rubbing and my feet can rest.
[nw8t1i7] (score 2, diepte 2) I probably would have a better time if I could do the sneakers! It is just a sensory NIGHTMARE for me.
[nw97o53] (score 2, diepte 0) Whatever your normally wear.

Only thing that gets me through 10+ park days is flip Flops.
[nw9dr74] (score 2, diepte 0) The comfortability of a shoe itself is largely dependent upon your foot shape, for example I just can’t wear Hoka Clifton’s comfortably, though it is the shoe of choice for my girlfriend. With that being said, try the Nike Vomero 18/Vomero Plus. Max cushion, all day comfort.
[nwbizoj] (score 2, diepte 0) Classic crocs
[nwbyso6] (score 2, diepte 1) Seconded, I could wear my crocs to the end of the earth and back
[nwcltib] (score 2, diepte 0) Adidas Ultraboosts all day!
[nwux0qc] (score 2, diepte 0) I brought 2 pairs of sneakers that I typically wear when I do a lot of walking: Hokas and Under Armour. I swap every day but still ended up buying Crocs for the end of my trip because my feet were killing me and swelling like crazy. Crocs ended up being the most comfortable, honestly.
[nw8g31w] (score 1, diepte 2) Yes!! We just got back and I never knew such things existed. I saw so many wearing Disney brooks that now they are on my list for our next visit.
[nw8qunp] (score 1, diepte 1) Brooks are very narrow toed just to point out
[nw8f2sy] (score 1, diepte 0) Topo Atmos. I just did 7 park days with no foot pain, and they are a pretty dusty rose color too. My husband also switched from Hokas to Topos.
[nw8n6y0] (score 1, diepte 0) I love on rogers. Not the ‘cutest’ but literally require zero break in period. Wore two days in a row back to back on vip tours straight from box and no blisters or swelling. High arched girlie.
[nw9a9e4] (score 1, diepte 1) Second this. I just got a pair for Christmas. They are soo nice!
[nw9qtpj] (score 1, diepte 0) I wear vionic flip flops and alternate with vionic sneakers for the parks. I can’t wear the same shoe multiple days in a row walking that many steps and it works better for me to rotate a few pairs during the trip. Good luck!
[nw9sc4r] (score 1, diepte 0) Please post **FAQs** and **general questions** and comments in our weekly stickied **FAQ megathreads** [(sort the sub's front page by **Hot**)](https://new.reddit.com/r/WaltDisneyWorld/hot/).

**Examples of questions/comments that belong in the FAQ megathread include things like:**

* What are some **tips/tricks/must-do's/hidden gems** for a **first-time visitor**?
* How do the **new Lightning Lane Multi/Single Pass (LLMP/LLSP)** systems work? Are they **worth the price** at MK/Epcot/HS/AK or for [X] attraction?
* What should I do to **prepare** for **the weather (heat, rain, hurricane, etc.)** during my upcoming trip?
* What are the **crowds** and **wait-times** like during the **week/month of** \_\_\_\_\_\_?
* How do **ticketing, admissions,** and/or **parkhopping work** now that the **park reservation system has ended**? Is it possible for **admission** to be **closed** if a **park reaches capacity**?
* In **what order** should I do the **parks**?
* What are the **best/fastest/cheapest MCO-WDW transportation** options?
* What's the **cheapest way to purchase tickets** for WDW?
* Why is [x] **attraction closed** right now? Do you think it will be **reopening soon**? 
* What type of **shoes/backpacks/strollers/gear** do you recommend for the parks?
* Will I have issues **fitting in the TRON/Flight of Passage ride vehicle**?
* I’m a **”ride chicken.”** Can I **handle [x] attraction(s)**?
* Will I experience **motion sickness** on [x] attraction(s)? How do I **deal with it**?
* How do I get **tickets** for an **after-hours event,** such as **Mickey’s Not-So-Scary Halloween Party (MNSSHP), Jollywood Nights,** or **Mickey’s Very Merry Christmas Party (MVMCP)**, etc.? What happens if they’re **sold out** on the night we want to attend?
* How do **dining plans work**? Do you think a **dining plan** is **worth it**?
* I'm thinking about taking a **solo trip**. **Should I** **do it**? Any **tips** or **advice**?
* **How** can I **purchase/upgrade** an **Annual Pass (AP)**?
* Should I **purchase** a **MagicBand?** Where can I find a **wider selection** of **MagicaBands**? When will my **MagicBand order ship/arrive?**
* How does the **application/approval** process work for **Disability Access Services (DAS)**? **Will my condition qualify** for DAS?
* Is the **"magic" gone**? Is a trip to WDW still **worth it** right now?
* Has \[x\] **reopened** yet?
* What's the best way to get a **dining reservation (ADR)** for a certain restaurant? What if an **ADR** isn't available to accommodate the **size of my party**?
* Do you feel **safe traveling to WDW** right now? How can I **avoid Covid/flu/illness** while visiting WDW? 
* Do you think **park hours** will be extended for my upcoming trip?

Please [message us](https://www.reddit.com/message/compose?to=%2Fr%2FWaltDisneyWorld) if you have any questions.
[nwad2mh] (score 1, diepte 0) Allbirds
[nwavcao] (score 1, diepte 0) I don’t drive and mostly walk everywhere within a 3-mile radius from my home. Pegasus 41 all day!
[nwb3kpr] (score 1, diepte 0) My two go tos are Brooks and Rykä
[nwbzlz5] (score 1, diepte 0) Asics for me!
[nwde23w] (score 1, diepte 0) I know it’s annoying, but getting fitted at a sneaker store really is your best bet. Whatever you get, make sure to start wearing them now to break them in. Brand new shoes are a recipe for disaster.
[nwdltur] (score 1, diepte 0) I HIGHLY recommend going to a shoe store that can analyze your feet and walk and recommend not only brands fits - especially if you have foot problems and/or are older. We did that several years ago before we made our first return trip to WDW and it was a game changer. Once you know what you should be wearing, you can buy from the store or look around. For example, my wife needs a more stable shoe and low heel to toe drop shoes are ideal for me.
[nwebttr] (score 1, diepte 0) The best thing I did last trip was 1. Start walking ahead of time in the shoes I was bringing. 2. Bring two pairs of solid sneakers (I brought 1 pair of hokas and 1 on clouds) and switch between the two. It was the best my feet had felt at Disney
[nwffucy] (score 1, diepte 0) I have to have a wide toe box because my Books and On Clouds don’t fit after my feee swell. I wear Altras. And my pinky toes get sheer force blisters so I must wear Darn Tough hiking socks or my feet are toast and then my back goes and then I’m a mess
[nwyyb0v] (score 1, diepte 1) Asics makes quite a few that are wide. I can’t wear anything else. You can also go on their website and grab a pair depending on your pronation. After you click on womens shoes, using the filter you can choose wide and also your pronation type to see what styles they have. You need to try them on to figure out the feel though. Some are pretty hard. I am of age where I definitely need cushioning and really like the gel contend 9.
[nwfk1n0] (score 1, diepte 0) New balance, fresh foam more.
[nwfldev] (score 1, diepte 0) I'm definitely wondering about this now, too. When I went earlier this month, I was pretty confident in my regular New Balance--they've always taken care of me.

I was almost in tears by the end of the first night. By the second night, I had a huge blister on the outside of my left heel that was at such a weird angle I couldn't even reach to put a bandaid on, my husband had to do it for me.

There's no way in hell I'll be wearing those shoes, or any like them, when we go back next year.

The problem, though, is I'm already putting out so much money for this trip, I can't afford to get anything specialty. Other than New Balance, what "normal" brands do people usually go to? I tried on a pair of sketchers this morning for unrelated reasons, and they were SO HARD that I couldn't imagine wearing them daily OR in a park. What other brands that can be gotten at Marshalls or the mall are out there?
[nwg4ycw] (score 1, diepte 1) Hoka or Brooks for tennis shoes and Olukai for flip flops. The joy of saving money will be quickly forgotten by the pain caused by insufficient shoes. Go to a running store and do a fit test though.
[nwuxgo6] (score 1, diepte 1) I honestly bought Crocs in Magic Kingdom when I was there 2 weeks ago. Even my tried and true Hokas were awful by the end of the day. I think I will be sticking eith Crocs, as crazy as it sounds. I did see a lot of people in Onclouds in the parks. They are pricier but I did wear them often and liked them when I was working long days in the operating room.
[nwg72iw] (score 1, diepte 0) The trick is changing shoes, either at your midday break or every other day. I use crocs and Nike air force ones.
[nwgpvzc] (score 1, diepte 0) Hokas! I also gave knee high Bombas compression socks that I sleep in that are life-giving after a long Disney day.
[nwjo9fp] (score 1, diepte 0) Cannot go wrong with a pair of Brooks or OC
[nwz9avd] (score 1, diepte 0) https://www.brooksrunning.com/en_us/womens/shoes/road-running-shoes/glycerin-22/120434.html

I got a pair of these last summer for our trip and they're amazing! I also destroyed my knees between swim team and theatre/dance and they really helped with the knee pain too! Plus they're decently water resistant so the afternoon thunderstorms weren't so bad. And they're still holding up well 5 months later!
[nx1d4gn] (score 1, diepte 0) I had plantar fasciitis and I tried Oofos at the parks…it was cured after wearing them. Highly recommend

