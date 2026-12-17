# Label-batch batch_0308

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
Schrijf het resultaat naar `batch_0308.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 4fl8e4, 50hh5i, 1gsa1zw, 1lwhda3, 7e9ao1).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 4fl8e4 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2016-04-20  SCORE: 5  REACTIES: 39
TITEL: I have super flat arches. Can I still get Vivo Barefoots?
POST (source_id=post):
Be gentle with me, I just barely discovered this was a thing. I'll try to make it brief. I have hated wearing shoes since forever, but I've also had an issue with my arches being collapsed. Ran hurdles in high school, found out my lower back pain was because of uneven legs. Went to podiatrist, who prescribed me some inserts with arch supports and a heel lift on one foot. Back pain has been gone ever since, no issues with arches either. I'd really like to get into barefoot/toe shoes since they feel so much less restrictive, but I have no idea if this is feasible/healthy for me.

**TL;DR:** I have janky feet. Is it smart for me to go barefoot long-term?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d29ut2f] (score 6, diepte 0) My feet were flattish and I pronated a lot.  I transitioned to minimalist running over a long period of time, and my arches got strong and my pronating disappeared.  Knees, shins, hips and back pain all disappeared too.

As for the uneven legs, no idea man.  Maybe someone else has experience.
[d29xgbr] (score 4, diepte 1 OP) > I transitioned to minimalist running over a long period of time

What was your transition like? How long is long? I am so ridiculously new to this you may as well ELI5...
[d2a1b6o] (score 4, diepte 0) Try it. Slowly. You could/should start by taking short walks barefoot (or in some kind of "barefoot shoe"), to strengthen your feet, and evaluate the experience. Sooner or later, you will either feel that this works for you, or not. But have patience -- doing something that you're not used to will probably take time.

If you are hooked, I recommend reading Barefoot Running Step by Step, or just watching a few YouTube videos.
[d2a1fj9] (score 4, diepte 0) Many, including myself, believe that many if not all long term problems with feet are because of people wearing modern "supportive" footwear. How will your arches ever be strong if they are using crotches all the time? The whole barefoot/minimalist movement goes against what most podiatrists will tell you. There is not much science behind the idea of minimalist shoes, but I guess that thousands of testimonies from barefoot/minimalist people will have to do. I think it's worth a try.
[d2a6i7b] (score 3, diepte 0) I've been told I have very flat arches and highly overpronate, yet have ran thousands of miles in minimal and/or neutral shoes ;) 

How your feet *appear* to look and move while standing or walking barefoot does not necessarily equate to how they actually move while running and/or in shoes.
[d2ahb7w] (score 3, diepte 0) Hey brother. I went though this is highschool. I could never run and was told it was because I had flat feet. I ended up going barefoot/merrell trail gloves/reading born to run/five fingers and have never looked back. I even had custom carbon fiber orthotics made that did nothing for me. I really believe you have to adopt a barefoot stride and slowly strengthen all the muscles tendons and ligaments in your feet and legs and you probably wont have to worry about being flat footed.
 I made a video about it:
https://www.youtube.com/watch?v=E1ccbKZe2JI
[d2a73x7] (score 2, diepte 2) Check the other threads because there is ton of great advice.

I had run a marathon in semi-motion control shoes with orthotics, and I had picked up some chronic injuries while training.  I ended up taking a few months off running as a result.  By the time I got back to it, my son was born and I didn't have a ton of time to run.

I started walking with my wife every day, and had read a lot about barefoot by then, so I walked barefoot.  That was probably six months of 4ish km a day before I bought my first VFFs and tried to run.

When I started running, I was doing maybe 2 km in VFFs, and then a few km in shoes - regular shoes and no orthotics.  Over the winter, I ramped up to only VFFs and was able to start increasing my mileage again.

I'd say it took a year before I felt comfortable and didn't have excessively sore calves and feet.  You can probably do it in half the time but be very careful and listen to your body - you're going to have to build muscles you didn't use much.
[d2bdl3k] (score 2, diepte 2) Listen to your body, and you will be fine. And you will notice that barefooting is way different from walking/running in cushioned shoes!

When starting out, your feet are possibly very, very weak. And your soles will hurt! I had to rest for several days between barefoot runs since my soles took forever to "recover".

I can also remember a sore Achilles' tendon and aching back.

When I started, I took slow walks for about 15 minutes per day. After a few days, the muscles in my feet "burned". I stopped for a few days, and the muscles recovered.

(Oh, and Barefoot Ken Bob says that you transition into "barefoot shoes" by going unshod, not the other way around. Your soles will make sure that you don't do too much too soon.)
[d2bjpjp] (score 2, diepte 2) I also pronate pretty heavily while standing. But in my opinion "over-pronation" is only a thing if your degree of pronation is causing you issues. In which case, supportive shoes/inserts should be a temporary or last resort.
[d2bay1j] (score 2, diepte 2) Glad you liked the video!

It took me about 1.5months before I could really run barefoot properly in five fingers. When I switched from big supportive brooks shoes to five fingers, I found my calves and feet were sore in places I had never experienced before. It was like I was using muscles and strengthening tendons and ligaments that had laid dormant for years while in the "supportive cast" of modern shoes. Before transitioning to barefoot I could barely do about 3 miles and constantly hated running, it felt like a chore. As soon as I eased into barefoot running I began to feel like running was an expression of joy. I now run in a pair of merrell trail gloves and still feel the same joy. The 52 bones in your feet make up about 25 percent of all the bones in your body. Our feet are made to flex in a certain way, I believe that barefoot running will help you tap in to this. My advice if you are new to running is to start wearing five fingers/barefoot shoes/trail gloves around for walking before jumping straight into running. Definitely read born to run, it is a fascinating book. There is a couple in their 60's that ran 366 marathons in a year wearing only five fingers. Look them up they are called running raw. With all this said Many runners believe that barefoot running is just a training tool. Kimetto the fastest marathon runner wears a pair of slightly cushioned adidas. The point being: be in tune with your body, feel yourself running on the earth and listen to your body. Enjoy :)
[d2bladz] (score 2, diepte 3 OP) > Before transitioning to barefoot I could barely do about 3 miles and constantly hated running, it felt like a chore. As soon as I eased into barefoot running I began to feel like running was an expression of joy.

The first half of this sounds *reeaaallyyy* familiar, and the second half sounds awesome. Thank you so much for all this! I've been considering doing barefoot shoes all day every other day, with just going on walks to start with. Is that a good place to start?
[d2b7hhx] (score 2, diepte 0) Idk your specific situation, but many times limb length discrepancies are misdiagnosed because of a hip alignment issue. I would try and get that figured out first.
[d2cbsbs] (score 2, diepte 4) physical therapist
[d2eus8g] (score 2, diepte 4) Some level of barefootedness is a good start. I literally wore something on my feet all my life while out of bed, either socks or shoes. Not a great idea in retrospect
[d2b8hop] (score 1, diepte 3 OP) Hey! Thanks for the response. So would you suggest not buying the shoes until I try a bit of barefoot first?
[d2b8r2p] (score 1, diepte 4) Maybe try a few short runs or walks barefoot and see how it goes?  The skin on your feet will probably limit you more than your muscles or technique, so you might end up in some kind of minimal foot gear anyways.

Take it super slow!
[d2b9alc] (score 1, diepte 5 OP) Slow is good, got it! How short is "short"? I generally go barefoot around the house and walking around just outside my place, so my feet aren't *quite* as wimpy as they could be. They still don't do so well with asphalt or really rocky places though.
[d2d3m69] (score 1, diepte 6) For me, it was my calves and Achilles area that was weakest.  Running on your forefoot or midfoot uses way different strength than heal striking.

Everyone just says to listen to your body.  If you overdo it, you'll know, and I think everyone does that at least once :)
[d2d8brz] (score 1, diepte 7 OP) That's fair. I've been running mostly on my forefoot for years. I was a hurdler/sprinter in high school, and my coach taught me how to correctly sprint. It hasn't translated perfectly into longer runs, but that's what practice is for, right? :) 

> Everyone just says to listen to your body.

I've heard this from just about everyone so far. And honestly, it's weird that it even has to be said! I guess self-awareness has to be learned sometimes.
[d2ed6pk] (score 1, diepte 4) Many recommend going down gently from arch support to low drop shoe to minishoe to barefoot. IMO its a really bad idea to start barefooting in minimalist shoes like vivo's unless the ground near your apartment is literally a field of heroin needles.

I find that I am only really comfortable walking barefoot. Managed to injure myself in VFFs and vivos don't fell natural either. its something to do with limiting toe splay and having toe spring in the wrong place.
[d2b8kxo] (score 1, diepte 1 OP) I'm all for the short barefoot walks. How short is "short"? And is it a good idea to get barefoot shoes before I'm acclimatized? Someone mentioned your foot size possibly changing...
[d2blfhk] (score 1, diepte 3 OP) Thank you so much! I'm excited to get started!
[d2b8n25] (score 1, diepte 1 OP) I'd be interested to try it out for sure. How young is the movement? Is it possible that my podiatrist will have heard of it and got a decent idea about it by now?
[d2b8voz] (score 1, diepte 1 OP) I pronate pretty bad while standing, and I used to get arch cramps while running without inserts. The inserts really have helped, but I'd like to be whole instead of using foot-crutches my whole life if possible....
[d2edf47] (score 1, diepte 1) That is so true. Fysio's and shoe salesmen have been telling me that I overpronate and need orthotics, based on how my foot looks, but I actually held my arch very rigidly. Barefoot walking taught me to let it pronate down and supinate back up
[d2a88gr] (score 1, diepte 0) yes you can perform barefoot running with flatfeet.  Just find some orthotic friendly minimalist shoes:
http://podpost.us/issue/march/article/orthotic-friendly-minimalist-shoes
[d2edhiv] (score 1, diepte 1) Have you heard of anyone doing large mileage like that? Sounds like a peculiar mix
[d2b8thc] (score 1, diepte 1 OP) Thank you! The video was informative. The more I think about it, the more I'm tending to agree about the tendons etc. of my feet just being weak from underuse. How long did it take you? And how much were you already running before transitioning to barefoot? I've been out of shape for a while (not obese, just inactive), so I'm not sure how best to start.
[d2bos3p] (score 1, diepte 4) Sure sounds like a great way to start. Just listen to your body.
[d2edcso] (score 1, diepte 3) I was like that all my teenage years, running felt like a choer. Then I started enjoying the buzz and the freedom, got used to running 20k, then had to stop due to ill fitting shoes having left me with a weak deformed foot.

Barefoot walking nowardays, vowed that I will not run until I can do so barefoot
[d2ed9n3] (score 1, diepte 1) Also, walking in a flat flexible shoe most of the time is a must IMO. A few days of wearing shoes and I get way too used to the old familiar rolling sensation
[d2b8y32] (score 1, diepte 1 OP) How would I find out if my hips are out of alignment? I had an x-ray back in early 2009, so I don't remember the exact details, but the x-ray is what prompted my chiro to refer me to my podiatrist. My wife raised a similar concern about hip misalignment, but I have no idea how I'd even measure that.
[d2bakl8] (score 1, diepte 2) If youre not confident in playing with it or wanna save time, a PT can tell that for you. Just set up an eval. Made a huge difference in my own biomechanics. My hips were too tight and uneven, once I fixed that, walking became so much easier and my lifts went up a good deal.
[d2bkw9h] (score 1, diepte 3 OP) > PT

Physical Therapist? Personal Trainer?
[d2c67jo] (score 1, diepte 0) Screw arch supports! I have flat feet and I run marathons in my huaraches. 
(but...listen to your doctor)

The arches themselves are not as important as strengthening the muscles in your feet. 

Vivobarefoot shoes have a very flat bottom and are great for wide feet. I also highly recommend their lifestyle/dress shoes. 

BUT, the soles on their running shoes are a bit on the hard side, which do not have the some "give" or comfort as, say, a Merrell Vapor Glove or KSO EVO from Vibram.
[d2edjnx] (score 1, diepte 0) One thing what nobody mentioned; make sure that you have no muscle knots from the knee down. Get a massage, learn to massage knots out. 

Also, spending 20 min every night twisting my toes round was so useful
[d2efc3d] (score 1, diepte 1 OP) Thanks for the tip! My wife is a massage therapist, so I'm sure she could teach me a few things. I wouldn't have guessed with the toe twisting though.
[d2eijgu] (score 1, diepte 2) Lucky you! Especially the little toe is important, it likely has very limited mobility if you have been using shoes all your life.
[d2emrhf] (score 1, diepte 3 OP) It's definitely the least mobile, but I've maintained some level of barefootedness during my relaxation time for most of my life. I'm able to pick stuff up with my toes, just not hang onto it long!

=== THREAD 50hh5i ===
SUBREDDIT: r/BuyItForLife
DATUM: 2016-08-31  SCORE: 71  REACTIES: 39
TITEL: [BIFL Request] City Walking/Travel Shoes
POST (source_id=post):
I'm going on a 3-week trip to Western Europe, various cities/countries and a little bit of time in nearby scenic nature (not really hiking, though).  I need a good walking shoe, ideally matching the following criteria: 
 
* Dressy/stylish enough not to offend people at a sorta-nice restaurant or a church since I'm not bringing any other shoes 
* Comfortable/ergo for long periods of walking on hard surfaces 
* Cool/breathable because I'll be walking around 5 miles/day and I don't want to jam my sweaty feet into shoes that are still damp from yesterday's sweaty feet (stinky feet are rude and embarrassing) 
* Durable - if they fit nice and I break them in, I want to wear them for a couple years and a few more trips 
* Light - not a strict requirement if it sacrifices durability 
 
The last time I went on a vacation like this I bought [these](http://www.kohls.com/product/prd-1724342/nunn-bush-princeton-mens-casual-oxford-shoes.jsp) because they fit most of the above criteria and they were cheap and feather-light, but after a 3-week vacation and another month of use, the soles were worn halfway down and the stitching everywhere around the heel had come undone. 
 
Any thoughts?  Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d74gqy9] (score 19, diepte 0) Is it just me, or are all these options hideous to look at?
[d748i7b] (score 11, diepte 0) My husband wears [Merrells](http://www.zappos.com/oxfords-shoes~e#!/merrell-oxfords/CK_XARC31wFaArcD4gIDAQIL.zso) for photo/video shoots and any time he isn't in sneakers or sandals. We only replaced his first pair after a few years because I am somewhat crazy about foot health.
[d74n5e6] (score 7, diepte 2) > Red Wing Heritage boot 

Nooo. Terrible walking shoes. No collar padding+stiff leather upper=uncomfortable chafing and bruising around your ankle after a long walk.
[d742qsx] (score 4, diepte 0) If you can find a pair of Ecco Walkathons, that's my recommendation, I bought a pair in 2006 and they're still holding up after backpacking Europe, South Africa and South America. Admittedly, I rarely wear them outside of traveling. 

http://www.sierratradingpost.com/ecco-walkathon-shoes-mesh-lining-for-men~p~69414/
[d74hf0k] (score 4, diepte 0) They're not BIFL, I'm not sure any shoe is, but my [Ecco Seawalkers](http://us.ecco.com/men-classics/ecco-seawalker-010394.html) are the best shoes I've ever had. They're the only shoe that works for me for extended walking given a knee injury I got as a teenager. 

They're my everyday shoe, and I'm only on my third pair since 2006.
[d74mmdb] (score 3, diepte 1) I second Merrell. I have Moab ventilator. They're comfortable and will last a long time.
[d74wvli] (score 3, diepte 1) Another Merrells fan here. They are all I buy now. The most comfortable shoes I have every worn. Even my "dress" shoes are Merrells.
[d74f5f3] (score 3, diepte 0) I'm currently spending one year in France, and wanted a single pair of shoes. I did some research and purchased a pair of Scarpa Mojito's, and have been extremely pleased. However, while they probably don't fit your dress level, I have never received any odd looks. (I have a 15 month old and therefore haven't even dreamed of a night out. They might be a bit on the warm side, but we're just out of summer, and I never felt awkward. I frequently walk well over 5 miles/day.

https://www.amazon.com/Scarpa-Mens-Mojito-Casual-Cocoa/dp/B00LHWWYD6/ref=sr_1_1?ie=UTF8&qid=1472671795&sr=8-1&keywords=scarpa

There is one additional benefit that I noticed with these shoes, which I hadn't ever thought of before: they don't slip. After six months of daily wear, I can't think of a single time where I walked out of a cafe on to the tile pathway and slipped.
[d74j2qb] (score 3, diepte 1 OP) Where are Eccos sold in the US? 
 
edit: I'm going to give google a shot at this question - wish me luck!
[d74py15] (score 3, diepte 1 OP) I've heard this from enough people that I believe it, but it hasn't been my experience.  I have a couple pairs of chucks.  I find them to be cheap and serviceable around town, but there's no support or padding anywhere.  It's a slab of rubber with some canvas glued to it.
[d74j9yx] (score 2, diepte 1) I had Eccos for years, not that model but something similar. Excellent support.
[d74apjj] (score 2, diepte 2) I do have both. The leathers handle weather well. I'm in the midwest and wear them year round, no issues. The nubucks I used a repellent and protector on them, so I can not say how they handle weather without it.
[d74acdt] (score 2, diepte 2) They change styles every few years, so it is usually called something different each time. A black leather oxford style that isn't too dressy or too rugged is his usual pick.
[d74h9ln] (score 2, diepte 1) Yes. It's a huge problem for me. I have back problems so need comfortable shoes. But anything comfortable usually ends up looking bad.
[d7634av] (score 2, diepte 4) You can toughen your feet, but I've walked the soles right off of boots (as in, peeled off of high-end backpacking boots) before and I can tell you Red Wings are some of the worst boots I've encountered for walking long distances. 

Their welt isn't waterproof, their leather is stiff and has a poor construction style for hiking, and the collar is unpadded, their soles have at best adequate for traction, the cork midsoles rot and break down faster than synthetic fill, and frankly they have an extremely limited range of sizes and widths for most models.

For boots that can do dual purpose the only ones I've seen, and it's only because the hiker/lumberjack look is fashionable, is the Danner Mountain Light, or the Alico Summit for a budget model with a storm welt and hiking construction.

Red Wings are made well, and they're nice for stylish and durable shoes, but hiking boots they most emphatically are NOT. There's a reason you'll never see someone else on a dirt trail with 'em on and it's because they weren't made to do that.
[d74k270] (score 2, diepte 2) I bought my first pair at a mall store, The Walking Company, but I think Macys/Dillards/etc might carry them as well. There's some independent shoe stores in my area that carry them as well. 

I now buy them on Zappos or eBay, now that I know my size, which are smaller than what I wear in other brands. 

Good luck!
[d74qkoz] (score 2, diepte 0) Get some brown semi-dress Eccos. They have a few fashion sneakers too. Highly recommend!
[d7487zb] (score 1, diepte 0) Merrell Men's Jungle Mocs https://www.amazon.com/dp/B000KRBQRE/ref=cm_sw_r_cp_apa_0cXXxbY28QD80
[d749qyr] (score 1, diepte 1 OP) These look perfect. Do you have the suedey ones or the leathery ones?  How do they handle a light rain?
[d74stn7] (score 1, diepte 2) I went on a two week high altitude 90 mile hiking trip in a pair of merrels.  I can personally vouch for them!
[d749e5c] (score 1, diepte 1 OP) I like what I'm reading about Merrell. Any specific Merrells?
[d75dr0e] (score 1, diepte 2) id consider the trail glove if youre into minimalist, however, not bifl
[d75fd7m] (score 1, diepte 3 OP) For my use case or just in general as Merrell footwear?
[d75hcp1] (score 1, diepte 4) i dont think any 'minimalist' shoe would be bifl

im on a pair new balance mt10's for around 4 years now of daily gym use, and they're just now starting to fall apart.  arguably a far cry for BIFL, but for a minimalist shoe, 4 yrs is a long time
[d75ktib] (score 1, diepte 5 OP) I just mean would it be a good fit for long trips of city/travel walking?
[d74qjpf] (score 1, diepte 2) I have those too. I'd recommend them for mowing the lawn or hiking on trails. I wouldn't recommend them for walking through Europe.
[d74jbqr] (score 1, diepte 1 OP) I wouldn't go as far as "hideous", but they do have a certain utilitarian look. 
 
My criteria hit on pretty much every metric except cheap and beautiful.  Maybe it's not realistic to find a shoe that has all of the other qualities listed and is also strikingly handsome, but if you have any ideas to throw in I'll gladly take them. 
 
Something like a Red Wing Heritage boot might come closer.
[d754hdi] (score 1, diepte 3) I wear red wing heritage boots for work - railroad manager - and I walk at minimum 5 miles a day.  Most comfortable boots I've ever worn.

Like a bike seat sometimes it's better to toughen your ass, (or in this case your feet) rather than let a material that will rapidly break down to massage your toesies.  

Just my personal opinion, but leather insoles with cork filler and a solid rubber sole is pretty comfy to me.
[d76dox2] (score 1, diepte 5) Agreed, the heritage line is not intended for hiking use.  I wear them because I need good looking field management business casual.  But I also put them through a good amount of abuse and have found them to be extremely comfortable.

If I was working as a conductor and walking 10-15 miles a day, I'd be wearing boots intended for that kind of work.  But 5 miles on flat gravel or relatively flat ballast is not too terrible a task.

I do have Red Wing steel toes that I wear in inclement weather that are either insulated and waterproof or just waterproof depending on the conditions.
[d76ybij] (score 1, diepte 6) They're great for hopping between field and office, that I will give you. In fact, I think that's their main appeal for most guys. 

It just sounds like OP will be walking a LOT, and wanting nice-looking shoes for that is just wishful thinking.
[d76w6zu] (score 1, diepte 1) Came here to say this. I was a Mormon missionary for two years. Alternated a pair of eccos and a pair of borns every day for six months. Replaced the borns with some doc martins. Replaced the doc martins with some sketchers. Finished the 2 years and tossed the sketchers. I still have the eccos (only wear occasionally now) but I finished my 2 years in 2003.
[d74k9x5] (score 1, diepte 0) I'm just coming to the end of travelling Asia and Europe and I brought one pair of sandals (Teva mens sandals, cant remember the model) and a pair of Vans slip on shoes with a basketball insole (cushion and foot support) and my god, I have learnt a lesson. The sandals are great but rubbed a lot, the Vans are great for going out, but after about 10k of walking during the day, my feet feel bruised. The point of me writing this is to say dont cheap out. Get some decent shoes. (Also, I love the Tevas when they stopped rubbing. Probably as BIFL as shoes get from what I can see so far.)
[d74ne8g] (score 1, diepte 0) I have been wearing these shoes and have been walking comfortably for miles.  They are light, super breathable, and I think the grey color ones can look dressy enough for what you are going for. https://www.rei.com/product/897505
[d74ooxg] (score 1, diepte 1) My leather Olukai slides have terrific arch support, not unlike Birkenstocks.  How are these full shoes in that regard?
[d755j6x] (score 1, diepte 2) Ahh. I can't really comment on that. I'm pretty flat-footed, sorry. Your best bet is to try them on in an REI if you have one near you.  If you do order them from the website, I found that they run large. I am normally a 10.5EE and I fit comfortably in size 9.5 regular.
[d74noak] (score 1, diepte 0) My wife and I both wear chucks when we travel abroad. We went to Europe three times this year and walked between 10-20 miles a day, all in chucks! Plus, they look better with age and some scuff marks. I know they aren't bought for a life time but I usually can keep my2-3 years.
[d74tu32] (score 1, diepte 0) Probably not going to pass your light request, but a pair of RM Williams pull on boots have done me wonders for international travel. Casual enough for anything but shorts, look great with dress slacks and a sport coat, easy on and off for TSA and comfortable to boot.
[d75386m] (score 1, diepte 0) Get a pair of Bally Freenew shoes.  I think they're quite literally the best shoe ever created.
[d7568x0] (score 1, diepte 0) Just one question OP, WHATRE THOOOOOSE?

=== THREAD 1gsa1zw ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-11-15  SCORE: 17  REACTIES: 39
TITEL: Need a men's indoor slipper with lots of arch support for over pronation due to very flat feet
POST (source_id=post):
Hello everyone, I am looking for a solid indoor slipper/light shoe for extremely flat feet that have significant over pronation. I can't really afford custom orthotics right now so I'm looking for a solid long term hold over until maybe some day I can. Any recommendations are welcome, I am a larger guy with size 13 feet (wide sizes being available is optimal). Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lxe3o3v] (score 12, diepte 1) Hey everyone, check it out, this guy solved flat feet. The answer was just try harder!
[lxd1qq7] (score 12, diepte 0) Haflinger is the correct answer. The cork soled version. Ugly af (IMO) but damn are they great for your feet.
[lxcpbmn] (score 10, diepte 0) I been rolling the same pair of Birkenstock Arizona soft bed for over 10 years for my house shoes
[lxcqkcd] (score 7, diepte 1 OP) Yeah i do exercises suggested by my podiatrist, however my feet are a literally flat as a board, we're talking suction cups on the pool deck. Therefore the bones in my feet just pronate naturally on top of the weak musculature. So while exercise will help, the doctor also recommends shoes with support indoors when walking around (never barefoot if I can avoid it).
[lxf3asb] (score 6, diepte 2) Eek, I don’t understand how people can wear shoes inside their house when they’ve been worn outside in the world, but to each their own
[lxegqlw] (score 5, diepte 0) Birkenstock Bostons look no further
[lxcz5gr] (score 4, diepte 0) Crocs make for great indoor slippers. They are comfortable and used indoors will last a very long time. I do crocs flipflops barefoot in the summer and classic clogs (socks optional) in the winter.
[lxcvq5f] (score 3, diepte 0) If you can’t find any, I’d recommend an orthopedic insoles/insert. I believe “Happy Feet” is the brand I was recommended when I had a foot issue.
[lxftp64] (score 2, diepte 3) These don’t leave the house. They are strictly for the interior of this residence.
[lxevokb] (score 2, diepte 2) My feet sometimes suction to my wood floors!
[lxe9npo] (score 2, diepte 1) I wish it was that easy.
[lxfi94i] (score 2, diepte 1) Superfeet is a great one. Is that maybe the one you’re thinking of?
[lxfvmjk] (score 2, diepte 1) Do crocs have arch support?
[lxhlcmi] (score 2, diepte 1) Never heard of them. Just ordered some. I love this sub!  I’ve gotten a wallet and belt from Ashland Leather, a shower head from High Sierra, and now these slippers. I hate shopping, but don’t mind spending on quality stuff.  BTW: Parachute towels. Just putting that out there.
[m9dwfgr] (score 2, diepte 1) Here I am 72d later, just a guy thinkin’ about taking your word for it. At first I thought Haflinger must only make women’s footwear, now I’m looking at a pair of the GHZ clogs. If I order these, my wife may never have sex with me again. She’ll be too busy laughing. Our daughters are gonna roast me so g-damn hard I’ll Pavlov myself to look at my shoes when women laugh. I’m counting on you ConBroMitch2247, my clogs will be here on Tuesday 🤣
[lxd72j9] (score 2, diepte 0) I have super flat feet and I wear Chacos inside year-round.
[lxdov67] (score 2, diepte 0) I love my Hoka slides. I had plantar fasciitis for a while, and these helped me get over it.
[lxdvx4c] (score 2, diepte 0) Im an over pronator as well and I feel great using my adidas slides. Ive been using crocs on and off and always end up with some pain on the ball of my foot.
[lxe8jwp] (score 2, diepte 0) I bought these and replaced removable sole with insert. https://olukai.com
[lxg7szm] (score 2, diepte 0) Oofos have a lot of arch support. I tried them and ended up returning because i didn’t like how much they pressed up on my arch. But if that’s what you’re looking for then they may be right for you.
[lxcxr97] (score 1, diepte 1) Same, but I basicallly don't take them off unless I'm sitting on the couch. House shoes, outdoor shoes, all the time shoes.....
[nhjjeco] (score 1, diepte 1) Do they need to be broken in?
[nhphnw0] (score 1, diepte 2) Yes, they are a little stiff at first, but they will adapt in about a week with regular use.
[nka0dtx] (score 1, diepte 1) Unfortunately the new models are nowhere near as good quality and comfortable as the older ones. Really disappointed with mine.
[mggcamz] (score 1, diepte 3) That isn’t always the case though. There is true inherent and developed biomechanics behind flat feet. It’s not always possible to train out of it.
[okh8lej] (score 1, diepte 1) 💯
[lxfruew] (score 1, diepte 2) Yes, thx!
[lxf7et1] (score 1, diepte 1) For winter, lined Crocs with summer socks is the way
[lxfkghq] (score 1, diepte 2) Your winter != My winter
[lxg7wrp] (score 1, diepte 2) No
[lxh62aa] (score 1, diepte 4) It sounds like you are saying a flat-footed person would end up with with a flat mold, ie no arch support. Or am I misunderstanding what you mean by "mold to your feet"?
[lxdu3u0] (score 1, diepte 1) Yes! I have a pair for home and one for the office (and people compliment me on them!).
[lxkgzd4] (score 1, diepte 1) Are they zero drop like birkenstock considering this myself
[lxd80vw] (score 1, diepte 1) Hello /u/Alternative-Honey767! Your post or comment was removed for using an Amazon Affiliate link link Shortener. (see Rule 8). You can change the URL and re-post it.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[nhjkujo] (score 1, diepte 1) They look rather high off the ground, are they stable enough or you wouldn't recommend them for someone with ankle Instability?
[nio4p7r] (score 1, diepte 2) Can't speak for someone with ankle instability, but I have 0 complaints. For slide, it's pretty sturdy.
[lxe1cn7] (score 1, diepte 0) birkenstock boston
[lxe9bod] (score 1, diepte 0) Chaco, olukai, and vionic
[lxeee80] (score 1, diepte 0) Wife has the same problem, another vote for Hoka slides. Changed her life.
[lxfi3d3] (score 1, diepte 1) Or Birkenstock Zermatts which are intended to be slippers
[lxenuxp] (score 1, diepte 0) I currently wear mephisto sandals as a indoor slipper. And they are fantastic. Better quality i find then my birks.
[mggbvvp] (score 1, diepte 1) Oofos are technically a recovery shoe and are meant to massage and stretch the tendons in your feet after a long run. They are very soft and can cause instability in the mechanical support column from the feet to ankles to knees to hips to back if worn too often by a person with the right physical characteristics.
[o6vfb76] (score 1, diepte 2) What if I wore them for dance parties at my friends house? Its not being worn all the time but I'd like good arch support for my pronated feet during these long dance parties
[lxk7lde] (score 1, diepte 0) Hoka slides
[lxkwysg] (score 1, diepte 0) Birkenstock Zermatts are what you are after
[lxexgs5] (score 0, diepte 3) Sometimes you can
[lxgd1rl] (score 0, diepte 3) Oh, I strongly disagree with this. They start out rather flat but are thick on the bottom. They mold to your feet and soon fit exactly to your arches. My arches are rather high and I still get this effect.
[lxhgzqh] (score 0, diepte 5) Flat footed people’s feet aren’t actually flat, they’re just not well supported internally. They seem flat on a hard flat surface but on a cushion there are areas which press with more or less force. You can test this by standing on a piece of memory foam for a few minutes then stepping off.
[lxex1zn] (score -1, diepte 2) Kinda bad analogy since flat feet can actually be cured with physical therapy. You cant really excercise your eyes to see better.
[lxcq76w] (score -4, diepte 0) Not a show recommendation, but have you tried exercising and strengthening your feet to help your pronation? Orthotics are just crutches.

=== THREAD 1lwhda3 ===
SUBREDDIT: r/WorkBoots
DATUM: 2025-07-10  SCORE: 18  REACTIES: 39
TITEL: Difference between soles? Also boot recommendations for a garbage man. Lots of walking/running/ lifting in all weather and in and out of trucks a lot.  Also have very flat feet and wear orthotics. Currently wear merrell hiking boots.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n2e4n6x] (score 28, diepte 0) So if you’re in tough weather, rain, mud, riding on the back of a truck, etc. you’re going to appreciate the raised heal in that second photo. It gives your heel a lip to catch on stuff, the bumper of the truck, dig into the mud, etc. cowboys need it for stirrups, linemen need it for climbing poles, and you might need it for riding a truck. What’s going to give you traction more than anything is going to be the type of rubber used on the sole of the shoe. When in doubt, vibram and continental are the way to go, there’s a reason the best in the business use them. Not saying others aren’t great, but good rubber lasts and sticks.
[n2ewen7] (score 10, diepte 1) The 8 inch gives better ankle support and two inches of leather really doesn't weigh much. It's personal preference though.
[n2erc9h] (score 9, diepte 1) That’s a really good answer, especially about the raised heel.
[n2e4zva] (score 7, diepte 0) The first one is a flat wedge sole and the second is a heeled sole. 

I recommend the flat wedge sole because it disperses your body weight evenly on the pavement and the heeled boots are better if you climb ladders a lot in your work which I'm assuming you don't do since you stated you're a garbageman. 

I also recommend a 6" boot since it's lighter but ultimately it's your personal preference.
[n2e5ocy] (score 3, diepte 0) I’ve owned both and like the flat soles better. I bought the wedge heel thinking it would help me climb up equipment better, but it didn’t seem to help. They also hurt my feet, unlike the flat sole
[n2ecuu7] (score 3, diepte 0) Wedge sole (first pic) will feel more similar to your hiking boots, so likely an easier break in period. Heel will take some getting used to which will add a little to your discomfort in the initial break in period - but it will feel bomber once you're used to it and the pair is broken in. As others have mentioned, the heel will give you better traction in slippery/uneven surfaces like mud and snow; and will give you a natural catch to use when standing on ladder rungs and the bumper of your truck. The wedge sole will do great on asphalt/cement in dry conditions - even in the rain it will likely do fine unless you anticipate stepping in a lot of slippery oils/chemicals.

To extend the life of your boots, get two pairs and alternate each day. They will last longer than if you were to buy them one at a time. For example, if you typically wear through one pair in a year with daily wear, you could probably expect a 3+ year lifespan of two pairs when alternating wears each day. So, an argument could be made to buy both - wedge sole for dry days, heel sole for wet/snowy days. This obviously won't work in heavy snow winter areas like the midwest where every day is a snow day for three months. The strategizing here is up to you and will likely take some trial and error.

In your working conditions, I would brush your boots once a week and clean/condition them every 3-6 months - sooner if the leather looks dry.
[n2etz83] (score 3, diepte 0) Lug sole. (Did quite some time in a trash truck for community service). Dead rat intestines should brush off easily off them.
[n2e4hfo] (score 2, diepte 0) If you are on the side of the truck the heeled one the second image may work better since you can get better grip up and down the ledge but its really up to your preference i think both shoes got a fiberglass shank. Also just treat it with leather preserves to keep it waterproof obenhaufs lp is on sale on amazon right now[lp](https://a.co/d/55OqBMg)
[n2eirlc] (score 2, diepte 1) Oh, and resole once the sole is worn down rather than replace the whole boot. You can do that with these or any other boot with goodyear welt or similar construction. Direct with Thorogood or just at your local cobbler.
[n2fidjc] (score 2, diepte 0) Just because you showed one picture of the waterproof Thorogoods, I feel the need to point out that the waterproofing really narrows them down and makes them tighter, at least in my experience
[n2pwj40] (score 2, diepte 1) And hotter
[n2nlkxg] (score 2, diepte 0) Our situations are different, but brother i went from a typical work boot such as wedge sole thorogood, to the Merrell Moabs waterproofs and theyre SO much better.

Just my two cents but unless you need safety toe boots, just stick with the hiking boots.
[n2gkdp8] (score 1, diepte 1) Anecdotal personal experience, I went from wedge sole to a heel and it absolutely wrecked my feet. Had to go back to a wedge after two months of suffering. Just something to think about if you have foot problems.
[n2gqxv4] (score 1, diepte 2) Same
[n2e83p8] (score 1, diepte 0) For what it's worth, I work in a refinery. Concrete floors, lots of walking, but alot of slippery conditions from chemicals/run offs on the ground. I average about 9-12 miles a day walking around. Wedge soles are comfortable but I've slipped and fallen on my ass one too many times, I'm trying a logger heel out now. Just ordered a pair of Carolina Spruce loggers and a pair of Georgia loggers, going to see how they fare.

I've got a pair of Whites Logger boots that I wear when I'm off, and I love the logger heel. The arch support felt a little strange at first but once I got used to it, it's great. My feet still feel great even if I wear them for 14-16 hours so I'm hoping I'll get the same results from the Georgia or Carolina boots.

If you're working outside, depending on the weather conditions the wedge sole is probably going to be more comfortable but have less grip.
[n2exw9j] (score 1, diepte 2) The plastic welt on the Thorogoods makes the resole more expensive and the soles will probably outlast the upper anyway. Thorogood leather is certainly not durable
[n2em7mt] (score 1, diepte 0) Are you required to have steel/composite toe boots? I would consider getting waterproof boots too. But the wedge probably the most comfortable and similar to hiking boots and handles the up and down on concrete and asphalt.  Also invest in merino wool socks. Great for Hot and cold weather. Darn Tough makes some for work boots even. Worth every penny.
[n2emflk] (score 1, diepte 0) if you're doing midnight baskets on Roosevelt Ave, I would suggest wearing high heels.
[n2ey600] (score 1, diepte 0) Go to redwing and have them scan your foot for a custom insole and sizing was a life changer for me. They have pretty much same boot pictured called traction tred lite. Arguably better quality and great customer service at dedicated stores.
[n2f1j04] (score 1, diepte 0) I spent the money on a good pair of ariats , pull on , steel toed cowboy pull on boots.  

Best decision i ever made.    No laces , no bullshit
[n2f9slx] (score 1, diepte 0) I personally climb a lot, build scaffolding among many other things and work on all different terrains and over the yrs I've come to prefer the wedge sole and 8" boot is my go to.
[n2fa9a4] (score 1, diepte 0) Danner vicious with some mink oil, great boots, comfy right out of the box
[n2fcrvr] (score 1, diepte 0) I havent worn photo 1, but photo 2 is the boots I have! 

I work in horticulture and am also in all weather & temps, climbing in & out of heavy machinery, except I'm not on asphalt very often.  I have not noticed any problems with the heel wedge, and get in & out of machinery & trucks with ease.  

The waterproofing is fantastic and hasn't failed me yet. I do not have flat feet, however i did have to get arch support insoles so they *might* be good for flat feet, but impossible for me to say for certain. Most comfortable boots ive ever owned, takes probably a 10ish hour work day to start getting a bit sore. 

They run a bit narrow, i never need wide, but had to for these. If you get safety toe, sizing up may be necessary. (The one you have screenshotted is soft toe)  

If you have a bootbarn near you, try on a bunch to get your size right, then order them somewhere cheaper, like midwest, online bootbarn + coupon code, or *sigh* amazon, etc.
[n2fg7sj] (score 1, diepte 0) I like the flat sole.  The heel would catch on stuff I didn’t want to catch on.
[n2fogb5] (score 1, diepte 0) Been in the 8 inch wedge soles (first pic) for 2 days now (10 hour shifts pouring concrete) I’ve been really liking them! So far. Breaking in nicely and comfortable all day.
[n2g1cp3] (score 1, diepte 0) Street tires vs all terains
[n2g2vad] (score 1, diepte 0) I'd recommend the heel sole, it'll help lock in your foot when you're riding on the side of the truck.
[n2gczmf] (score 1, diepte 0) I recently got the wedge sole unlined thorogoods through an employer credit. Way out of my normal price range but with 200 of the top they were more than worth it. Im a mechanic that works on garbage trucks and I like the wedge sole for walking in the shop and climbing in and out of the cabs. The unlined leather is so comfortable, literally feels like a glove after they warm up in the morning and form to your feet.
[n2gk9ny] (score 1, diepte 0) Those are the boots I would buy as long as you buy the gore Tex ones

Union iron worker speaking
[n2gkga9] (score 1, diepte 0) I always spend 200 - 600 on the boots that make my feet feel happy on 10-12 hour shifts making shit happen
[n2gkiq7] (score 1, diepte 0) I’m a plumber who does a ton of walking. Crushing 10k steps a day EASY. Sometimes double that. I like the heel boots over the wedges for my line of work but some people say the wedge soles are more comfy.  But both those boots look great. High ankle support for jumping on and off the trash truck. I’d go with the second pic (heel boots) that look awesome
[n2gkpv8] (score 1, diepte 0) Spend another 40 pluss dollars on happy feet or similar insoles if you have high arches or medium ones

Your feet make you money and quite rest after doing what few have the ass to do
[n2glb2q] (score 1, diepte 0) Use coconut oil to dress them at least 2 times a month is how I make mine last

I rotate between 3 pairs weekly 
And yes I use a freaking boot dryer year round unlike so many or the fine print in the warranty 

I normally wear danners

But the boots pictured are fabulous from past use
[n2goof8] (score 1, diepte 0) Wedge soles better serve flat feet
[n2gxa7s] (score 1, diepte 0) Nortiv 8 mens boots
[n2h0tol] (score 1, diepte 0) Jim green razorbacks
[n2i3pjc] (score 1, diepte 0) Doing residential concrete, Flat wedge doesn’t have a deep long lasting tread and you’ll likely wear them bald in a few months, maybe sooner if you drag your feet. Go with the heel. 
I try to get my boots clean and conditioned every two months or so, so I’m not letting mines dry and wear out faster. I’m fortunate enough to own two pairs of boots so I can switch them out every day so they can properly dry out.
[n2jjm19] (score 1, diepte 0) Also be aware how narrow thorogoods are. If you are used to Merrell hikers you are going to be in a lot of pain unless you already have a very very narrow foot. Wish thorogood would just update their last already.
[n2k7o4s] (score 1, diepte 0) Garbage welts stay away, overpriced goods...
[n2lv7s3] (score 1, diepte 0) I would recommend a pair of Nicks Builder pros for work boots
[n2q784p] (score 1, diepte 0) Carolina Loggers

=== THREAD 7e9ao1 ===
SUBREDDIT: r/nursing
DATUM: 2017-11-20  SCORE: 159  REACTIES: 39
TITEL: The right way take take a BP is to sit quietly for 5 minutes, have both feet on the floor, with the arm resting on a surface? It's fair to say I have never taken a blood pressure that met all those conditions.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dq3fz88] (score 147, diepte 0) I take mine with the pt running next to me up and down the hallway. Got shit to do, so keep up.
[dq3gspo] (score 97, diepte 0) Maybe this is the best way to find the average BP of a healthy person in an outpatient setting. In acute care you care about what the BP is at THAT moment. It represents the current physiological state of that patient. Not a close to ideal average if you are  only getting one BP every 3 months. What I'm trying to say is for sick people that method is useless.
[dq3frba] (score 82, diepte 0) One of the docs I work with expects this to be done at every visit, but also expects to never wait for anything. Guess who's never happy?
[dq3tpo1] (score 32, diepte 0) "Excuse me, sir? I know it's midnight, but I need you to sit here on the edge of the bed for the next five minutes and sit your arm on the table so I can get your blood pressure. No, you may not go back to sleep."
[dq4pfrq] (score 32, diepte 2) I'm not familiar with that beta blocker
[dq3iaep] (score 31, diepte 1) > average if you are  only getting one BP every 3 months.

I think that's the biggest difference.  If you want to know what their blood pressure runs but you don't see them often, that method may be good.  If we take 15 blood pressures over two days, we'll get a good enough idea, even if not ideal.
[dq3jfyn] (score 23, diepte 0) I was listening to this story on my way in to work this morning. I've never taken a BP that's completely met this criteria. Closest I've gotten is a sleeping pt on stretcher when the monitor takes their pressure.
[dq3llxz] (score 20, diepte 0) Twelve years of nursing here, and the one place that actually did this and was consistent about it was Planned Parenthood.  I did a clinical rotation there as a student and the staff were pretty picky about the above standards being met when measuring BP.
[dq468lc] (score 20, diepte 1) shh shh don't speak, either
[dq47jl9] (score 19, diepte 1) How do the patients tolerate that? In the ER it seems like at least 70% of patients whine about how the bp cuff hurts their arm.

"It's too tight! It's making my fingers go numb!"

No shit!
[dq3n645] (score 13, diepte 0) We have this machine at my outpatient clinic that takes 5 bps and averages them, so you can be out of the room and the pt can relax. It's supposed to be the gold standard, but it's so fussy if I don't check on it it just errors. Much prefer the hospital one, but it's not like we're diagnosing HTN there, just keeping peeps alive. Ish.
[dq3rgnj] (score 11, diepte 0) I prefer an art line. How do I appropriately do this method with someone upside down in a rotoprone bed?
[dq44sl1] (score 10, diepte 1) Lololol.
[dq3py0f] (score 9, diepte 0) I can barely get my patients to sit let alone quietly, empty bladder, no caffeine, arm supported. I don't disagree with the recommendations, but I think they are unrealistic.
[dq45fq4] (score 9, diepte 0) So, my car manufacturer says my car gets 35 miles a gallon.  You just have to not accelerate too fast, drive the speed limit, and basically turn it into a completely boring process.  

What sense does it make to measure something if it's an unrealistic value?  It's like restricting our diabetics to our diets and pretending they're blood sugar is managed, when you damned well know they're headed to McDonald's as soon as they step out the door.  Or all of our great COPD patients that are counting the minutes until they can smoke again.

If any of our measurements are based on unrealistic situations, well, maybe we should change how we measure them, not promote this bizarre reality.  

I had a patient tell me last week how his blood pressure was just fine if we took it first thing in the AM, after he pooped.  All the SBP in the 200's were just wrong ...
[dq4siit] (score 6, diepte 1) Yeah, this one time, I had to wake up my sedated and intubated patient to sit up out of bed, just to make sure that the Art line reading was right... My team leader and the patients' physician got so mad with me!
[dq3s41c] (score 5, diepte 4) Temporal thermometers are more accurate when used rectally but more difficult to get the lube off
[dq3owk5] (score 5, diepte 0) The only time they do this is when I visit my nephrology office, but BPs are kinda a big deal there. Also, it's annoying to do every visit and they do manual cuff rather than machine. I feel bad for the NPs who have to spend 15 minutes getting a BP on me.
[dq3om7c] (score 3, diepte 2) It's not unethical. It was sarcasm. Hence the /s. And to be honest, guessing is more accurate than a temporal
[dq3mfvn] (score 3, diepte 0) +/-10
[dq3ygjh] (score 3, diepte 1) Recently in clinic for severe HTN and they had this ... Theirs does 6. I love it. It did error out at least twice both times I've had it used on me tho. Four readings is still better than one though ...
[dq3qvv2] (score 3, diepte 0) BPs are like taking pictures. 2 shots of a 3 week vacation taken while on a speed boat won’t tell you much. 20 of them though, in different situations can tell a story. Bad equipment or a less than experienced photographer can add to the problems.
[dq4c17b] (score 2, diepte 2) Some don't and can't sit still through it, but it doesn't reinflate like our hospital ones.

It takes so long sometimes I just average three but shhhh don't tell the mds/NPs that :)
[dq3smyv] (score 2, diepte 0) I used to work in a doctor's office & would try to do this. But we would instruct pt to take their BP at home & keep a log.
[dq7jy49] (score 2, diepte 4) Ahhh this is really helpful, thanks!
[dq5nfj0] (score 2, diepte 1 OP) And then on the next attempt, the phone rings.
[dq754hp] (score 1, diepte 1) That wouldn’t lead to an average blood pressure though. That would give you an accurate blood pressure for when the patient is sitting quietly for 5 minutes. This is never going to actually happen though. You are better off having them sit and take it so you have a better idea of what their actual pressure is when they are up and moving around.

People think blood pressure is one set of numbers that your pressure is at all the time. When in reality blood pressure changes beat to beat.
[dq3r6lr] (score 1, diepte 3) 99.1, 99.9, 100.1... looks like about 99.7 to me. I both love and hate the temporal thermometer.
[dq44yhb] (score 1, diepte 0) If I can get my toddlers to hold still and stop screaming for 5 seconds, I will take whatever I get.
[dq4q961] (score 1, diepte 0) Ain’t nobody got time for that.
[dq4vr9y] (score 1, diepte 0) Not totally related, but can someone please explain to me how to choose the proper size BP cuff for a pt? I never understand the diagrams printed on them, and always just estimate, but I've heard proper sizing is crucial to a good reading. Help?
[dq5n8s1] (score 1, diepte 1 OP) If the cuff is too big, there will be a lot of overlap when it wraps around the arm. If it's too small, there won't be enough overlap. You want a cuff size that rests between the "too large" and "too small" lines when it's wrapped around the arm.

But it won't take long for you to recognize right away when the medium cuff isn't going to cut it. Back to the mantra "assess first".
[dq5y5qq] (score 1, diepte 2) Thank you!!
[dq7gpfz] (score 1, diepte 3) I was taught to compare the bladder (just the inflatable portion, not the entire length of the cuff) to the circumference of the upper arm. the bladder length should be about 80% of the total circumference of the arm. We were also supposed to compare the height (short side) of the bladder, it's ideally supposed to be 40% of the arm circumference.
[dq52b6s] (score 1, diepte 0) I did a half day bank shift in a renal clinic, that's the only time I've ever done it 'properly'. Not even in the OSCE are they that cruel, we only get 6 minutes to do and chart all the obs! I'd love to try and do it properly at work and see how quickly everyone starts asking why the ward obs are taking hours, not minutes.
[dq587p4] (score 1, diepte 0) Part of my spiel is to tell patients to "rest your arm down" while the dynamap cycles. Inevitably they start telling a story that absolutely needs acting out. They're waving their arms all over, the cuff keeps re-compressing, and my numbers come out 180/101. I've conceded that there is no way to get patients to sit still (unless propofol!!).
[dq9da8s] (score 1, diepte 0) Right way...sure, functional way in a busy setting? Not a fucking chance in hell!
[dq51cn6] (score 0, diepte 0) Oh yeah, my patients are gonna *love* this at 3 am /s
[dq3kjt2] (score -5, diepte 0) Yes. It is also fair to say that I have made up every one of my respirations, 80% of my temperature, and a good amount of my I&Os. Lol /s-ish

