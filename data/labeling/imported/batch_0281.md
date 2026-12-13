# Label-batch batch_0281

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
Schrijf het resultaat naar `batch_0281.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 5ke5ht, 6r3yuf, 3m0y7d).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5ke5ht ===
SUBREDDIT: r/running
DATUM: 2016-12-26  SCORE: 150  REACTIES: 42
TITEL: Runners’ insoles ‘are useless’ at stopping injury
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dbna8v4] (score 79, diepte 0) The Reuters article is free- http://www.reuters.com/article/us-health-athletes-orthotics-idUSKBN1442B8 .

Furthermore, the study states that *foot orthotics were tied to a 28 percent lower risk of injuries and a 41 percent lower risk of stress fractures.*
[dbnkzlm] (score 45, diepte 1) >The authors cautioned against reading too much into the study results, though, because most of the trials in their analysis were done in military settings where typical physical activities may not look much like the experiences of civilian joggers and weekend warriors.

...

>Another limitation of the study is that most of the trials in the analysis allowed participants, therapists and researchers to know the goals of the experiments and what treatments were delivered. This makes the results low-quality because the way people rate the effectiveness of treatments can be biased when they know what treatment they got, the authors of the current study note.

I wouldn't change any personal behaviors based on this study
[dbnbwe0] (score 40, diepte 0) Well yeah contoured inserts actually work, those are what custom orthotics are and some higher end over the counters(like superfeet). "Shock absorbing" ones such as Doctor scholls are like a soft layer on a new mattress. Feels great but goes away quickly and doesn't really do anything.
[dbnp29a] (score 22, diepte 1) Bad title, OP.

Obv insoles are not going to stop all injuries or guarantee you won't get injured. That of course is ridiculous.

The realignment they provide however can help *prevent some* wear and alignment related injuries.

To say it doesn't prevent injuries and therefore it's useless is like saying locking your home's front door is pointless because thieves can still break in despite it.
[dbnmwdi] (score 20, diepte 3) Perhaps different people have different anatomy predisposing them to dif injuries
[dbnhace] (score 17, diepte 0) I gotta say, I *really* appreciate the writing in this article. It seems so rare these days to see an article about the results of a new study, where the author actually points out the limitations of the study and applicability of the results. It's nice to see this article put all of that out in the open!
[dbnkfng] (score 15, diepte 1) I literally followed all the advice to a T and had tons of injuries when I tried to do barefoot running for months. I read all this stuff about how it would fix all the injuries I get from running and instead it just added some new and worse ones
[dbnd65v] (score 13, diepte 1) Precisely this. Insoles with hard contoured arches under the navicular bone (first point of pronation in the foot) like Superfeet and Currex have evidence based studies outside the scope of manufacturers. While not everybody needs insoles, many people (such as those with PF) can benefit from them.

Dr. Scholls is just a comfort cushion for your foot that provides no assistance nor help.
[dbnnr4s] (score 11, diepte 2) As someone with plantar fasciitis this study can shove it up its collective ass. My insoles are the only thing that got me moving again.
[dbnhhhz] (score 11, diepte 1) http://running.competitor.com/2010/05/features/the-barefoot-running-injury-epidemic_10118
[dbnjch2] (score 11, diepte 0) Read the study directly : http://bjsm.bmj.com/content/early/2016/11/03/bjsports-2016-096671.short?rss=1
[dbnur5z] (score 10, diepte 6) Well, here's MY favorite study on the subject:

http://bjsm.bmj.com/content/early/2016/01/08/bjsports-2015-095031.full

>**Background/aim** This randomised controlled trial investigated if the usage of running shoes with a motion control system modifies injury risk in regular leisure-time runners compared to standard shoes, and if this influence depends on foot morphology.

>**Methods** Recreational runners (n=372) were given either the motion control or the standard version of a regular running shoe model and were followed up for 6 months regarding running activity and injury. Foot morphology was analysed using the Foot Posture Index method. Cox regression analyses were used to compare injury risk between the two groups, based on HRs and their 95% CIs, controlling for potential confounders. Stratified analyses were conducted to evaluate the effect of motion control system in runners with supinated, neutral and pronated feet.

>**Results** The overall injury risk was lower among the participants who had received motion control shoes (HR=0.55; 95% CI 0.36 to 0.85) compared to those receiving standard shoes. This positive effect was only observed in the stratum of runners with pronated feet (n=94; HR=0.34; 95% CI 0.13 to 0.84); there was no difference in runners with neutral (n=218; HR=0.78; 95% CI 0.44 to 1.37) or supinated feet (n=60; HR=0.59; 95% CI 0.20 to 1.73). Runners with pronated feet using standard shoes had a higher injury risk compared to those with neutral feet (HR=1.80; 95% CI 1.01 to 3.22).

As a licensed physical therapist assistant with severe symptomatic overpronation, I fully endorse the hypothesis that some people need corrective shoeing. 'Cause *I* do, and so do many others.
[dbno18e] (score 9, diepte 2) No surprise there. When you fundamentally change your running footwear, you need to adopt a different running style. "Barefoot" doesn't magically cure any and all problems, nor does orthotics. And as with all changes, easy does it. It took me *months* to transition to minimalist footwear. No injuries, by the way, but I *walked* for *weeks* before even *thinking* of running.

>Fogt says he has four or five current patients with heel injuries clearly resulting from a switch to barefoot running and has recently treated another 12 to 15 others.

That's the whole fucking *point* of "barefoot" or minimalist running. *Don't heel strike!* Forefoot strike, forefoot strike, forefoot strike. Like any young child running barefoot. They run on their toes. Gee, I wonder why? Could it be that it's uncomfortable to strike heel first? If it's painful, stop. Your body is trying to tell you something.

There are no miracle cures. You want a miracle cure to fix all your problems? Get a lobotomy.
[dbnpmxr] (score 7, diepte 3) The title of the Reuters piece above is "Only some shoe inserts tied to lower risk of injuries". And none of the evidence cited has clearly quotably stated as such either.

So no, studies have not firmly proven that insoles do not work at all. 

There's some trolling afoot in this OP, in the votes and in the comments.
[dbns2p5] (score 6, diepte 5) Can you provide a link to this other study?
[dbnmnal] (score 6, diepte 2) My Superfeet have been very helpful, and my orthotics a life (foot) saver.
[dbnlzjp] (score 6, diepte 2) I followed none of the advice, when straight to running 5K in vibrams, my legs hurt a bit at the start, but nothing bad. I haven't had an injury in 8 years now. This after constantly getting injured over 10 years of running and investing over 1500 bucks in various custom orthotics.
[dbna14c] (score 5, diepte 0) Can't see the whole article
[dbnda4d] (score 4, diepte 2) Huh never tried currex. I also find that Superfeet work great as comfort insoles as well honestly. I just used Dr. Scholls as a quick example of comfort/"shock" insoles.
[dbnuoxo] (score 4, diepte 4) /thread
[dbnnra5] (score 4, diepte 0) Personal experience dictates they do. I wear good shoes, but the bits of foam they come with are rubbish and become compressed.

New insoles out of that rubber stuff that always keeps shape, with gel sections, suddenly make my knees are not sore after a week of thrashing them on roads and mountains.

Any shock that doesn't get transferred into my bones and joints and is good thing to me, and that extra 3mm of shock absorbing goodness definitely helps.

Whether it stops me from getting larger injuries, I don't know. But if I'm less sore, that suggests less small injury, which may potentially lead reduce larger issues later.
[dbnydi3] (score 3, diepte 2) Some people will not progress past needing a crutch. Many will but some will not. A lot of the running advice I see here is horrifically terrible for me and my condition is "invisible" so there are probably a load of people with similar hard to locate issues here taking advice blindly and getting themselves hurt. 

Shock absorbing comfortable foam does little for those in prime condition I can belive that, arched or formed harder insoles very much do. I can hardly walk without insoles prescribed to me.
[dbntq6p] (score 2, diepte 3) Lost it at lobotomy, everyone I know gets so uppity about advice.
[dbnp48b] (score 2, diepte 1) I'm guessing they're the ones brigading the votes on this OP to the top.
[dbnn231] (score 2, diepte 0) They can have my Spencos when they pry them from my cold, dead feet.
[dbojsgv] (score 2, diepte 1) Any suggestions on a type of shoe and insoles? Haven't being able to run for the last 7 years due to runner's knee, being able to recently because I got a shoe with thicker padding and an insole.
[dbnyrhi] (score 1, diepte 3) They were one of a handful of things that got mine to calm down. I'm a huge fan of Superfeet Copper, but as my PF has calmed down I've been using more minimalist stuff for light jogs and just trying to mix it up.
[dbo19fu] (score 1, diepte 1) One nice thing about those superfeet ones is that you can reuse them for different pairs of shoes and then you don't really have to break the shoes in because they're already molded to your foot pretty well. I used one pair of superfeet on probably 10+ pairs of shoes over the years and they were awesome. I could use the shoes for 600+ miles. Then I lost them somewhere...
[dboijew] (score 1, diepte 1) Are you gellin?
[dbny9tv] (score 1, diepte 3) Yup as someone who walks outside barefoot (fuck heels) I can tell you it takes a fair bit of alchohol to manige and even then I have more experiance than most. 

I have flat feet meaning shoes are just hard barefoot has a bunch of issues associated with it but no blisters so when the shoes are grating on me I take them off to walk and frankly its horrific. I cant imagine running and heel striking the odd heel whack when stumbling home and drunk bloody kills.
[dboa9zv] (score 1, diepte 4) The problem is that listening to the experts didn't help me much and I'm certain there's a huge subset of people thinking running=injury for them because they are listening to experts. I wish the "experts" would admit they don't actually know what is actually going on with the biomechanics, that a lot of the field (including running shoe store "experts") is based on guesswork. If everyone knew how flimsy the "science" is, people could try their own thing soon after a few failed attempts.
[dbntvps] (score 1, diepte 1) Not barefoot, but happily putting in 60-80km per week with my Merrell Vapor Gloves, just 5mm of abrasion protection, no support.

Nothing wrong with using a crutch while the body is weak or injured, but why not let go of the crutch when body and technique is adapted enough?
[dbo04kb] (score 1, diepte 3) There is no shame in using to one's best advantage what one truly needs, that is to be honored and celebrated.

However the default position of the shoe industry, big box athletic store, and many specialty running stores is cushion, inserts, control, and wedges first and always.  

It's my impression that the majority of runners live within a prescribed advertised purchase your way to success shoe culture that inhibits the freedom of running with a fully adapted foot.
[dbojtny] (score 1, diepte 1) Are they the recommended insoles here?
[dboku1v] (score 1, diepte 2) I live and die with them. I have a high arch and need the arch pad. The forefoot and heel padding helps too.

https://www.amazon.com/dp/B000KPMGYI

My point was that I don't care about any study that proves or disproves the need for insoles when running. I'm running with these.
[dbo21uz] (score 1, diepte 0) I can't use insoles because they squish my feet (high arches). Husband has plantar fasciitis, so he can't run without them.
[dboko7c] (score 1, diepte 0) Never get an insole from someone in a store on commission. Get them from a MEDICAL expert.
[dbnhbsr] (score -1, diepte 0) /r/barefootrunning anyone?
[dbnrclv] (score -1, diepte 0) i wish companies would sew liners into the bottom of their shoes so i wouldn't need SOMETHING to keep my feet from getting tore up. I mean, if you're going to have a junky insole, at least make them thinner....and with less archie archness!
[dbnt1gt] (score -4, diepte 6) Sure...
[dbnqbji] (score -5, diepte 4) However, there was another study a year or two ago that sought to determine if stability shoes provided any benefit over neutral shoes for runners with pronation issues. It found a slight reduction in injuries and an increase in mileage over the short-term but the difference vanished completely over the long term, which I believe was 6 or 12 months. The authors of the study hypothesised that runners in the stability shoes overtime subconsciously adjusted their gate to conform to the stability enhancements, i.e. varus angle, firm midsole, rollbar, shank, built up arch, and began to misaligned once again. Ever see a photo of palm tree on a Pacific island bent over from the force of a typhoon yet curving back upwards to reach the sun light? Insoles and stability shoes have a similar effect on running biomechanics. They breifly align you into the "ideal" form only for your body to reject and return to mean.
[dbnpe58] (score -23, diepte 2) Insoles do not help. Studies have borne that out. Insoles are to running shoe stores what overpriced hair product are to salons, a gimmick used to increase gross operating margins.

=== THREAD 6r3yuf ===
SUBREDDIT: r/travel
DATUM: 2017-08-02  SCORE: 6  REACTIES: 42
TITEL: What are preferred shoes for walking a lot, should I just wear comfortable shoes?
POST (source_id=post):
I went to Europe last summer and wore mostly my Tom's the entire trip. I formed one small blister at the edge of my pinky toe because my shoes weren't broken in. However, my feet and legs never hurt. I walked maybe like 50-70+ miles in them. I also went to Asia last year and walked maybe 40-50+ miles in my Chelsea boots. My legs and feet were tired/sore at day's end but no blisters or any unbearable pain. I was always good to walk.

I am going to travel again in a few months and will walk a lot, so I'm researching what shoes to bring. I keep reading comments and opinions about the best walking/traveling shoes and it seems that the shoes I've mentioned above (Tom's and chelsea boots) are looked down upon or considered terrible walking shoes haha.

I need your guy's help. In my opinion, I think as long as you wear shoes that you're comfortable in then you should be fine. Is that correct, or are my feet just really durable haha? 

Also, I would like to know what r/travel prefers for traveling shoes! I'm looking to take one casual shoe for walking and one formal looking shoe.

Edit: I am a dude who will be traveling to Europe. I do not need hiking shoes, just urban walking. I will be walking almost the whole day. So many replies :D TY

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dl24kg0] (score 9, diepte 0) The key question I ask myself before a trip is where and when will I be doing the walking?  
Urban walking? My favorite sneaker.  
Backcountry? Either hiking boots or trail shoes.  
Winter? Boots.  
Default solution: I bring my favorite sneaker and a second shoe and rotate.      
  
Another thought: if blisters are a concern, good socks can make just as big a difference as shoes
[dl2cnl7] (score 3, diepte 2) I'm not familiar with Darn Tough.  
Merino socks are my go to choice. But honestly, in the city the thicker cotton socks are good enough.  
Total overkill, but perhaps for any readers who are prone to getting blisters: hikers swear by changing the socks to another pair (and brand) mid-day.
[dl2bp9m] (score 2, diepte 1 OP) I am a guy.

Yes, I know what you mean. I have some shoes that feel good for the first few hours then completely destroy my feet at the end of the day lol. I wanted to buy some new shoes for this trip because they'll probably get beat up, so hopefully I can find some that I know will be good for long walking periods.
[dl2bj9k] (score 2, diepte 1 OP) I will be doing a lot of urban walking.

What are some good socks you would recommend? I was planning on bringing some Darn Tough and Merino Wool socks.
[dl2gafb] (score 2, diepte 3) Darn Tough are the merino sock of choice among many, many hikers. Lifetime guarantee, so if you ever manage to wear a hole in one, you just ship it back and they'll send you a replacement for the pair.
[dl2hghm] (score 2, diepte 4) I'll investigate. So far I use Icebreaker and teko.
[dl23nuz] (score 1, diepte 0) Male or female?

> as long as you wear shoes that you're comfortable in then you should be fine.

Well, of course. But sometimes shoes that are comfortable for short periods are not great for long periods walking.
[dl2c9l7] (score 1, diepte 2) Ecco Track II Low:

http://www.zappos.com/p/ecco-track-ii-low/product/103900
[dl246pd] (score 1, diepte 0) I've been wearing Lowa hiking boots, not the full blown ones, but the low cut ones.  For myself, I found with a too thin sole my feet start to hurt a lot quicker than with these Lowa.  My other shoes are Ecco which look more dressy, but are not as good for hours long walking, although supremely comfortable for shorter walks.
[dl2btcv] (score 1, diepte 1 OP) Ooo I will be doing mostly urban walking, but I have a hiking trip planned for later this year too. I will definitely look into Lowa, thanks!!!
[dl2good] (score 1, diepte 2) These are awesome and cheap:

https://www.amazon.com/People-Socks-charcoal-Hunting-Trekking/dp/B018DCH2M0/ref=sr_1_2?ie=UTF8&qid=1501693596&sr=8-2&keywords=people+socks
[dl2l1te] (score 1, diepte 2) Adidas are seriously the most comfortable shoes I have ever worn for walking long distances like that. I bought a pair on a whim in Russia last year and I wore them even throughout winter in the snow a few times when I just couldn't bare to wear my uncomfortable snow boots. I still wear them almost everyday to work where I usually tend to walk around 15,000 steps a day and my feet never really hurt at the end of the day.
[dl2orlh] (score 1, diepte 3) pics?
[dl2x54w] (score 1, diepte 4) I'm not home right now but I think they are from the Adidas NEO cloudfoam series. And I actually have 2 pairs of them.
[dl2op2v] (score 1, diepte 2) I have two pairs of darn tough. they've kept their shape but in less than a year they already dont look that great
[dl46s47] (score 1, diepte 2) adidas ultra boosts are like walking on a cloud.
[dl24mwk] (score 1, diepte 0) I got hiking shoes... they have a breathable waterproof membrane, a bit thicker and harder sole, are still light... and last forever. They are however, fairly ugly, seems to be no way around that for durable waterproof and light ones.... I then carry vans (they get pretty small) for when I am going out or whatever else, and ofc flip flops for hostel showers, beach, etc.
[dl2c0jn] (score 1, diepte 1 OP) Haha what hiking shoes did you get?

I'm thinking of bringing Vans because they are small, cheap, and look nice. However, some posts I've read from the past say they're a bad decision lol. Have you ever walked a long duration in them on your trips and how were they? I currently have slip-on vans, which I've worn the hell out of, and I know they give my heel some discomfort when I wear them for like 12 hours straight lol.
[dl2iic5] (score 1, diepte 2) I've worn Vans. Not a good choice. Soles aren't good enough for concrete walking. My heels always end up killing me by the end of the day in Vans. 

I bought a really light pair of runners that worked really well on my last trip. They were only $30CAD and they were no name (Joe Fresh). No regrets; which just proves it doesn't matter the brand as long as they have a good sole.
[dl2us02] (score 1, diepte 2) Vans are flat with no arch support, they are horrible for walking. I wouldnt want to walk more than 30-60 min with them, its more for just something a bit more comfortable and looking better (black) if i really wanted to go out or something.
[dl3luq4] (score 1, diepte 2) Some random ass Czech brand I found on sale while I was there... I could look later, but I doubt it would be useful or "findable".
[dl25we2] (score 1, diepte 0) I got some light breathable Nike running shoes.

Nike Free 2016 RN I think they are called.

after 2 months africa I am still very much happy with my choice. did multiple hikes in south africa with them, did some game walks in botswana, walked around cities a lot and just used them wherever I was pretty much.

if they break I would probably just get something similar again because they are super comfortable and work for both hiking and city walking
[dl2chnz] (score 1, diepte 1 OP) Ooo nice, I was leaning towards bringing some Nike's or Adidas. I have a pair of the Nike Free 2016 RN and also the Air Maxs. They are very comfy!
[dl2d3et] (score 1, diepte 2) > Adidas

Addidas Bushewitz are probably the most comfortable sneakers I ever owned. Just a heads up that I only had one pair and it may have been a particular model. They're good looking shoes as well.
[dl2892c] (score 1, diepte 0) If you're just going to be doing walking (not hiking) I can't recommend adidas ultra boosts enough. Honestly it feels like you're walking on pillows
[dl2cate] (score 1, diepte 1 OP) Haha I was thinking of doing the Ultraboosts! I have a pair and they are the most comfortable shoes I've ever worn. However, I've only worn them for short spurts of time. Have you ever walked a long distance in them, like 8-12 hours? I know my friend had the NMDs and EQTs, and he said they were a pain to walk in after a while.
[dl2gc3n] (score 1, diepte 2) Yeah I actually wore my ultra boosts all day while walking a couple of times last week in Barcelona. I didn't have any problems! They felt great. I actually did hear that NMDs start hurting after awhile.
[dl28uia] (score 1, diepte 0) Picked up a pair of these when my hiking boots fell apart in an airport and liked them so much I bought my next pair of travel shoes from them:

http://www.johnstonmurphy.com/colvard-moc-toe/7220.html?dwvar_7220_width=M%2FW&dwvar_7220_color=Mahogany%20Waterproof%20Full%20Grain#prefn1=collection&prefv1=XC4%C2%AE&start=5
[dl2cgcg] (score 1, diepte 1 OP) Oh wow! You did a lot of walking in them too and there was no pain? I like their shoes, it fits my style haha. I know most of my shoes in a similar style aren't too comfortable after a few hours. Have you bought any other shoes by them?
[dl2gkjc] (score 1, diepte 2) Yep, I bought these about a year ago:
http://www.johnstonmurphy.com/thompson-plain-toe-lace-up/6304.html?dwvar_6304_color=Tan%20Oiled%20Waterproof%20Leather&dwvar_6304_width=M%2FW#sz=23&start=6

The first pair I used to tramp all over the Andes and Egypt.  These are my daily shoes for work.  Lots and lots and lots of walking on both pairs.  Much more comfortable for sneakers as well as being much more durable.
[dl2dtmb] (score 1, diepte 0) I don't think you can beat Nike Flyknits for walking around. I have the 4.0, Lunarepic and RN and they are super comfortable all day. Last summer I probably walked 12 miles every day in 4.0s and Luna sandals.
[dl2ends] (score 1, diepte 0) Sneakers that you enjoy walking in.
[dl2p4en] (score 1, diepte 2) what else would you travel in? How do they not support your feet? if you can run or play sports in them, how would they not be great for traveling? I've traveled a lot and only taken sneakers

wet and soggy? bring two pairs, though if you're in a wet environment, then take sandals or boots. 

dirty? sure if you're wearing boring dad white asics or something.
[dl2qhgy] (score 1, diepte 3) Good leather walking shoes if a city trip, hiking boots if a hiking trip. They are good in virtually every travel situation.
[dl4d1xr] (score 1, diepte 4) ya but then you cant look good
[dl2i7e3] (score 1, diepte 0) > In my opinion, I think as long as you wear shoes that you're comfortable in then you should be fine. Is that correct

Yes
[dl2onui] (score 1, diepte 0) it depends on where you are going. I usually wear nike flynkit shoes which come in a variety of styles. Adidas shoes with Boost are also great for being on your feet a lot. 

however not all athletic shoes look great with a variety of outfits
[dl3ac4r] (score 1, diepte 0) I have a pair of Nike running shoes that I've worn heavy, never any issues. Not fashionable but they do the trick. For mixed areas my Oboz Sawtooth are great, esp when paired with decent socks. I can wear these with nicer pants and not look out of place.

If I'm walking a lot I'll change my socks up or will wear light liners plus hit my feet up with some Goldbond powder before I put my socks/shoes on. Rotating shoes (not wearing the same ones daily) helps too.
[dl3b8hb] (score 1, diepte 0) I wear chacos pretty much everywhere. Hiking, walking around town, the beach, everywhere flip flops are appropriate honestly.
[dl3pqj4] (score 1, diepte 0) I recent did a trip to Singapore and Thailand and was easy walking more then 10,000 steps a day even close to 20,000 and I used these:

https://www.volley.com.au/international-canvas-704.html

Cheap and comfy and I didn't worry if they got dirty etc
[dl3s7y8] (score 1, diepte 0) If I expect a lot of walking, including urban walking I'll use my Salomon X Ultra 2 GTX hiking shoes. Not the most fashionable in the urban environment, but I'm on vacation, not winning a fashion contest :). I rather have my feet not hurting than wearing something more fashionable.
[dl2grdp] (score -1, diepte 1) I don't get why people like travelling in sneakers.  They don't support your feet, the soles are generally terrible for walking, they get wet and soggy, they look dirty after awhile, and they stick out like a sore thumb in most countries.

=== THREAD 3m0y7d ===
SUBREDDIT: r/Disneyland
DATUM: 2015-09-23  SCORE: 22  REACTIES: 42
TITEL: A shoe enthusiasts guide to being comfortable throughout your vacation.
POST (source_id=post):
My wife stated that sore feet are a common ailment of longer trips to the parks and after just coming back from my first real trip to Disneyland/California Adventure I figured you guys might like some recommendation from an enthusiast that currently owns 30+ pairs of shoes and has decent knowledge of the spread of comfortable shoes. Due to the fact that I am a sneaker fan and planned to be in the parks pretty much all day long for 5-6 days I only brought "athletic" shoes. I will go over shoes that either I recommend or know people generally consider when choosing shoes for Disneyland.

**Shoes I brought to the parks.**

[Adidas Ultra Boost](http://cdn.sneakernews.com/wp-content/uploads/2015/05/Adidas-Ultra-Boost-Black-1.jpg)

Price: $180

Upper Material: Primeknit. A cloth knit/mesh that allows for a lot of airflow and comfort. These uppers mold to your feet in a gentle way. An amazing shoe for dry conditions, the mesh would leave you with soggy feet if it were to rain.

Sole/Midsole Tech: Boost. Adidas has grown tremendously this year due to poaching shoe designers, grabbing Kanye's line, and it's Boost technology. It is a ridiculously comfy sole tech that is available in a variety of pricepoints/volumes and styles. The Ultra Boost model has the most boost in the sole of any models with allows for comfort from heel to toe and causes a bit of a springy step in my experience.

Comfort level: 10/10 I wore these every time I knew we would be in the park for 4+ hours. For the 6 full days we were there, my feet didn't hurt once.

Review: I figured these would be the comfiest pair I brought but the truly blew everything else out of the water. These were my default "long-walk" shoes prior to the trip and so I've had plenty of time for wear tests. Unlike the more traditional soles of my other shoes I feel little-to-no pressure on my heels from standing in lines with my Ultra Boosts. Although the cost of these may turn many people away, they truly are the most comfortable shoe I've ever worn in my entire life and sources such as Ebay and the Adidas Employee Store in Portland, OR can help one find a brand new pair for well-under retail.

[Nike Flyknit Lunar 2](http://s3-us-west-2.amazonaws.com/hypebeast-wordpress/image/2014/05/nike-2014-summer-flyknit-lunar-2-collection-0.jpg)

Price: $80-130 (Last year's model so prices will vary heavily.)

Upper Material: Flyknit. Nike's mesh/knit material. Also breathable and cool but not good for wet weather.

Sole/Midsole: Lunarlon. Lunarlon is a much more cushioned material than what you would find on a traditional sneaker midsole such as rubber or EVA. It is a very comfortable walking/running shoe midsole and I find that to be ideal for keeping your feet from aching. 

Comfort level: 8.5/10

Review: Prior to Boost, the sneaker community generally regarded lunarlon, especially combined with flyknit uppers, to be the most comfortable running shoe(And by that we generally mean as an everyday-use shoe, not a competitive running shoe). Lunarlon is a bit stiffer than boost in my opinion and it simply is just lacking that extra that makes Boost so popular. Lunarlon has been around for a while so for those that are more budget-concerned, you should be able to find flyknit lunars and lunarlon soled shoes for $50-100 on ebay.


[Air Max Lunar 1](http://sneakernews.com/wp-content/uploads/2014/12/air-max-lunar-1-kabutomushi-1.jpg)

Price $60-130

Upper Material: Synthetic Leather. A material most people are used to. Not stiff like cheap dress shoes but nothing comfy like a knit material. I wanted a leather or synthetic leather pair to bring in case of rain. We experienced a pretty decent downpour spanning 15-20 minutes and my feet were dry.

Sole/Midsole Tech: Lunarlon. It's not quite the same as the flyknit lunar setup so I did notice some of that heel pressure when waiting in line for extended periods of time.

Comfort Level: 7.5/10 

Review: As the weather didn't rain much these low-top leather shoes were completely fine for brief stints of rain. For fall or winter weather I would probably bring more of these types of shoes unless the parks were supposed to get super drenched in which case I would explore boot options.

[Nike Flyknit Racer](http://www.solelinks.com/wp-content/uploads/2015/05/tumblr_nn4gc9R7Yg1uqsqdgo1_5002.jpg)

Price: $150

Upper Material: Newer Flyknit as seen in flyknit lunar 2.

Sole: The sole is a pretty basic rubber sole. I noticed a bit of that heel pressure but I was surprised how comfortable they were for the unspecified midsole type.

Comfort: 7.5/10

Review: These were a recent purchase that I thought looked really cool so I brought them for fashion purposes lol. They held up quite well and if I were to come back in summer I'd probably just bring them and the ultra boosts.

**Shoes I have experience walking in**

Vans low top- Very basic, thin soles lead to a lot of mid and forefoot pain in my experience.

Nike free-Thin sole designed for a barefoot feel. Good for keeping balance and for running on more forgiving conditions but doesn't provide enough cushion IMO.

**Bonus note/Recommendation**

Although my wife was the one to tell me to bring comfy shoes, she ended up trying to survive on Teva sandals, croc sandals(NOT the clog abominations) and other supposedly comfortable/durable sandals. By the end of day 2 she broke down and asked if we could get some comfy sneakers. We were able to find the more affordable option to the aforementioned Ultra Boosts in the line of [Pure Boost 2](http://nesthq.com/wp-content/uploads/2015/03/pure-boost-2.jpg) these come in a variety of types such as the "Chill" model which allows for a more breathable upper. They are currently in their 2nd generation so new in box models of the Pure Boost and Pure Boost 2 could be found for $50-$120 mark. Although there is less Boost density than the ultra boost, the Pure Boost has been widely regarded as more comfortable than the ultra boost for casual use. Not only did this prevent my wife from experiencing worse foot pain, her feet actually felt better every day, which I'm sure was a combination of doing a bit less walking as well as having a more cushioned sole.

I know that this is only a fraction of the available models on the market and that not everyone is OK with dropping $100+ on shoes but I figured as someone that has a lot of experience with shoes, specifically those selected for use in Disneyland, some might find this little guide useful. If you have any other shoe-related questions I'll be more than happy to answer them!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cvb1aju] (score 6, diepte 0) You are my hero right now. I also get really sore feet and when that happens I get SO cranky. 

I plan on bringing my asics to Disneyland and is thinking about buying Teva Tierra sandals after reading the awesome review on them. Since I'm only pretty fresh out of college my show budget is severely limited so unfortunately I have to work with what I can :/

Any suggestions between Teva and Keens? 

And I also heard socks are important. Apparently wearing moisture-wicking socks are a good idea?
[cvb1irh] (score 4, diepte 0) Also love the adidas boost running shoes - I have the energy boosts and they've gotten me through several trips. They're light and comfortable - I love them.
[cvb8jgk] (score 4, diepte 0) Yeah, I made the mistake of wearing flip flops to Disneyland on a hot summer day. 5 hours in my feet were sweaty, blistered, and red, and I was scouring the park for alternative footwear. I do **not** mess around now when it comes to shoes.
[cvb1omg] (score 3, diepte 1 OP) Well my experience with shoes is more on the "consumer culture" side of the coin so I own shoes like jordans, nikes, boutique collab runners and don't personally wear sandals of any kind. My wife wore the Teva model "Zirra" and although she loves it for daily stuff, she did not like them as an all-day disneyland choice.
[cvb2vci] (score 3, diepte 1) I love my Keens. They are my go-to Disneyland shoe. I can wear them for several days of intense walking without any pain or soreness. I still pack other shoes for extended trips, but my Keens are totally my favorites!
[cvbfjih] (score 3, diepte 2) While I understand your point, you jave one thing wrong at the basis of your argument. You assume I havent had nor tried anybof the shoes you are suggesting, and in turn have not tried the sketchers either. So as to your argument, first not only do I own a couple pairs of the shoes you suggest, but I have also paid many a dollar for high end kicks in my life as I was an athlete for much of it. Secondly, Sketchers were a shit brand as far as quality and comfort for quite some time and as such have had to rebrand a couple times to start up sales. With this in mind I decided to try them out for a second time about a year and a half ago...and well they changed my world as far as shoes for beating the pavement. I wear other brands for style when Im just out and about, but when I work (12 hour shifts on my feet 3Xs a week) or when I am looking at long walking periods  (as in going to the 'land) theres nothing else that I will use. They are cheap enough that I dont mind getting them bet up, but they also last forever in terms of comfort in the process. I can also buy 3 pairs for the price of 1 comparable shoe and they easily last for close to as long and are just as comfortable. As far as aesthetics, no they are not the most eye pleasing, but this is why I just get the all blacks for the 'land and blues for work. To each thier own, but as far as comfort and tons of walking your not beating the price point of the basic memory foam sketchers. Ill agree though that as for most of the rest of thier products, they are odd, but getting much better.
[cvbg79b] (score 3, diepte 1) Memory foam Sketchers have worked for me a number of times. My only complaint is that these shoes never last me long (compared to similar leather shoes), but comfort versus longevity may be worth it at the DLR.
[cvb4exn] (score 3, diepte 0) I usually wear my 2011 hyperdunks and have had no problems with them. I am probably going to bring a pair of flyknit racers when I go for thanksgiving. Likely the comfiest shoe I own.
[cvb4hja] (score 3, diepte 0) I have worn Nike Free Run 5.0, Nike Flyknit Lunar 3, Nike Roshe, Adidas Ultra Boost, Chucks and even Rainbow sandals.

Even though I'm a big time Nike fan, I always go back to the Adidas Ultra boost. It's so comfortable while walking around the parks and standing in lines. Even when I get home it doesn't feel like I've walked that much. Highly recommend the Adidas Ultra Boost or and boost from Adidas. Very lightweight and your feet are able to breathe.
[cvb2mxe] (score 2, diepte 2) Hm interesting, thank you for your input!
[cvb42iv] (score 2, diepte 2 OP) I'm glad you like them and they seem incredibly popular but man are they ugly to me, Big bulky toe attached to a leather rib cage.
[cvbfng3] (score 2, diepte 3) The ones I have are more summer sandal and less hiking sandal. They have smaller/more dainty straps and no toe cap. (It might also help that I'm a woman and wear women's shoes.) But they still provide great support and comfort!
[cvbcmcr] (score 2, diepte 2) Sweet, good to know! I tried on a pair of Keens and it didn't fit me as well as I would've liked. Maybe I'll give it another try but I liked Teva because how well it fits and stuff.
[cvbfpu2] (score 2, diepte 3) I had to size up for a comfortable fit. The only issue I have after doing that is the ankle strap is loose and doesn't stay tightened properly. But that's an easy adjustment. 

Not every shoe works for every foot. If they did, shoe shopping would be so much less stress!
[cvbiq4o] (score 2, diepte 1) i wore my asics for 5 days of disneyworld this year and my feet were fine all week. didn't get get blisters
[cvb1rpy] (score 2, diepte 1 OP) I have yet to try a pair on but they seem to be quiet popular with runners!
[cvb36p0] (score 2, diepte 0) Or $50 for lightweight memory foam Sketchers that look like as good as any "tennis shoe" will and can keeo you feel like youre walking on clouds for 16+ hours.
[cvb3z98] (score 2, diepte 1 OP) Although looks are subjective I strongly disagree that Skechers have an aesthetic value that rivals those of the most coveted designers in the world. I also find it hard to trust people's opinions of comfy shoes as most people don't own enough quality shoes to have a good idea of what is offered at price points above $75. When I say I own 30+ pairs of shoes I'm talking about pairs that are all from the last 2 years with values ranging from $50 to $800. A pair of walmart shoes will feel like clouds to someone who's daily life consists of walking barefoot over rocks. I'm not trying to be sensationalist but the idea that basic shoes bring just as much to the table as some of the more premium products I've suggested is completely wrong. You definitely are paying for a brand, but the technology is there as well. I guarantee you a quality pair of asics gel-kayano running shoes will outlast several pairs of $75 skechers running shoes. And several of the shoes I've suggested can be had for that $50-$85 mark that I saw on the skechers website.
[cvbg9us] (score 2, diepte 1) Flip flops work well for me, especially as a 2nd or 3rd day alternative to shoes. They give my feet a chance to breathe, and let any wanna-be blisters on the backs of my feet heal a bit. The only thing I don't like about flip-flops is taking them off on the PP swing ride. Ew!
[cvblarv] (score 2, diepte 1 OP) I personally don't have any other boost shoes but everyone is 50/50 on if Pure Boost is more comfortable than Ultra Boost. Ultra boost is designed for actual running whereas Pure Boost is a casual shoe so it seems for casual use the Pure Boosts are more comfortable. Although I can't imagine it's by a huge margin.
[cvbm3yg] (score 2, diepte 1 OP) Just to clarify, the Boost and Lunarlon solesare not actually foam, they are just a more cushioned material. The reason for choosing a hard or soft sole comes down to what you are using the shoe for. Serious runners generally go for a more structured shoe such as the Asics you linked so your foot strikes are predictable and you have ankle support. Softer bottoms aren't as recommended due to the fact that when a large amount of forced is applied to the shoe, cushioned bottoms won't have as equal distribution of force. It's the same reason why you shouldn't wear heavily cushioned shoes when lifting, cushioned shoes cause a bit of imbalance. 

What makes highly-cushioned shoes best for Disneyland is that you are not seriously running, you are just walking around and standing up all day. You don't need to worry about precise foot strikes or structured support. You need to worry about not having blisters, not having feet pain, and keeping your knees healthy by absorbing the shock from each step. The Boost in particular does a fantastic job of shock absorption. Like previously stated I was in Disneyland all day for 6 days and had zero pain and zero blisters.

Think about it like a car. Would you rather road trip in an Indy Car or a new Mercedes? The Indy car has a stiffer suspension for performance reasons and the Mercedes has a softer suspension for a comfortable ride. You want the car to manage the bumps and impact of the road, not your body.

>do you prefer a nike only or a style of shoe?

Well I work from home so when it comes to shoes looks are first and comfort is second. The Ultra Boosts are the only pair I own where I was more excited for the comfort than the looks, although I still think they look really cool.
[cvbl4r8] (score 2, diepte 0) I prefer sandals over tennis shoes so my feet won't get all hot or end up waterlogged after splash mountain. Fit Flops are my usual go to (they make my favorite tennis shoes too, so I still have something comfy for when it's colder). Just ignore their nonsense claims about making you fitter. They've got amazing arch support and don't give you a blister between the toes. Dansko brand is really good for higher arches too IMO.
[cvbmwpo] (score 2, diepte 0) Now THIS is a useful post.
[cvbqytl] (score 2, diepte 0) As both a pass holder & sneaker enthusiast, I only regret the days I tried to wear Air Jordan I's to Disneyland/DCA.
[cvbtqj5] (score 2, diepte 0) Owning three of the shoes listed (flyknit lunar 2, air max lunar 1 and nike free)... I can say your reviews were spot on! Just visited for a three day stay with the nieces and nephew a few weeks back and the lunar 2's definitely helped me keep up with them.
[cvbnahf] (score 1, diepte 2) I don't have an issue with flip flops as long as they have some some arch support or foam [like these](https://www.google.com/search?q=nike+comfort+flip+flops+womens&espv=2&biw=1366&bih=667&source=lnms&tbm=isch&sa=X&ved=0CAcQ_AUoAmoVChMItbfz7tCNyAIVAYQNCh0CCABE). I had on the $2 flip flops from Old Navy haha
[cvcrts9] (score 1, diepte 2) Oh, I love taking my flip-flops off on Silly Symphony Swings (but only in summer)! I love the feeling of the warm breeze on my feet. I just make sure to pin my shoes between me and the seat so a) they don't fly off during the ride and b) I don't have to walk on the pavement to get between my seat and the baskets.
[cvd07oe] (score 1, diepte 3) Great idea!
[cvbf2te] (score 1, diepte 0) How would you compare the Ultra Boost to any of the other products in the Adidas lineup with the boost sole?
[cvbj42b] (score 1, diepte 0) please correct me if im wrong: but why would you wear training shoes with foam bottoms? wouldn't you want to ear running shoes that are meant to absorb hard/longer impact? i wore these [asics](http://static.bootic.com/_pictures/1411969/asics-mens-gel-kahana-4.jpg) to disneyworld for 5 days and didn't get one blister do you prefer a nike only or a style of shoe? just curious thanks
[cvboaei] (score 1, diepte 2) i actually found cushioned shoes like [this]( http://dapper-clothing.com/wp-content/uploads/2015/04/Reebok-Mens-Yourflex-RS-50L-Training-Shoe-0-3.jpg) that i have owned to be more painful towards the end of a long day at the park. Those shoes might be comfortable on your toes for a while but they are not meant to take a constant pounding for 8 hours due to the soft bottom.  For some reason my asics due to the job better when it comes to blister. i kinda feel more of a "bounce back" with the gels in the asics. Im using asics/new balance running shoes that are designed to take serious impact just to walk around for hours which provides alot more support than needed.  i brought my asics and those reeboks to disneyworld for 7 days, traded off every other day and found my asics to provided more support. thats just me tho
[cvbvpz0] (score 1, diepte 3 OP) And our bodies all react differently so whatever works best for you is what you should wear! The technology though can differ considerably though so don't count out some of the more well-known sole technologies as they are all unique!
[cvbvyk1] (score 1, diepte 4) are you a light small guy?  im 6,3 225 that's probably guy
[cvbo382] (score 1, diepte 0) I wish in had this post a few weeks ago! I just spent Friday-Sunday in the parks and wore Vans.. I won't be making that mistake again! I felt like I was walking on bruises on the entire bottom of both feet all day Saturday and Sunday and needed to sit every chance I had to make the day managable. Thank you for taking the time to write this post.
[cvbvrid] (score 1, diepte 1 OP) Haha I considered bringing my [Jordan 1 Banned](http://imd.ulximg.com/image/src/cover/1379948664_9c943e54b301f772d6fba3bc7e2f5079.jpg/59dc1b466a0bff66d0b9a9e1a7745b5e/1379948664_841f1883de76475ca6b3ea8e11ace990.jpg) but figured they would be super uncomfortable lol
(7 reacties met lagere score weggelaten)

