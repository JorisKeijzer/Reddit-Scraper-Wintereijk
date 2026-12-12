# Label-batch batch_0268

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
Schrijf het resultaat naar `batch_0268.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: e0nqw8, 1v1rupv, 1keytan).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD e0nqw8 ===
SUBREDDIT: r/running
DATUM: 2019-11-23  SCORE: 493  REACTIES: 314
TITEL: Opinion - The best and worst running shoes in every (major) brand
POST (source_id=post):
Hi runnit, 

Just as I am a firm believer that there a good songs in every music genre I believe there are great running shoes in every brand. This post is all personal opinion of course but with all the "what shoes should I get" posts out there I thought I might be able to guide some runners of all abilities to some good shoes no matter your brand loyalty. I'm a bargain bin shopper with several friends at running stores and as such I've tried over 100 different shoes in the last 10 years and cataloged all of them. So today I thought I'd share with you the best and the worst that every company has to offer. For background I race on the faster side of things (2:44 marathon) and half and fulls are my favorite slice of pie, but I'm the ocassional 5k or 10k racer as well. I also like to pace races (paced a 2:30 half last year) so I've run a ton of different paces. My foot is pretty normal, maybe a tad on the wider side with some very slightly high arches but I'm you're average height, weight and shoe size so hopefully that helps guide you. My best advice to find cheap shoes if you want to give one a go is to scour sites like runningwarehouse, amzaon, 6pm, zappos, and even wal-mart where I once found a pair of Kinvaras for $35. Pair that with frequent visits to your local running shops and OUTLET stores and you'll be sure to score some deals. So here you go, hope some runnitors find this helpful! 

Omitting the brands I don't know super well so feel free to add in to the conversation with your opinions. 

**Adidas:**

Best: Adizero Adios Boost - prior to Nike's Vaporfly this was the shoe being worn by the fastest marathoners in the world, and for good reason. A layer of "Boost" foam and their patented adizero upper makes this shoe a great balance between cushion and speed and is best for anybody looking to up their performance at the marathon distance without wanting to pay a premium for a Nike shoe. Maybe a bit on the snug end but if you're serious about going fast you don't want your foot slipping around anyway. Fucking love this shoe. 

Worst: Solar Boost series: this shoe just sucks, it's clunky, feels cheap, and the upper never dries and makes your foot feel like it's in a sauna - and it will set you back $160 - oh and it doesn't even look cool. A hard plastic outer makes this feel like it's a cheap ass lifestyle shoe but, well it's supposed to be for running. 

**Altra:**

Best: Escalante - to be fair I'm not much of a zero drop guy but this shoe has enough cushioning to help push you to longer distances without beating up your legs. Not a bad option for race day if zero drop is your game, comes in a "racer" version too that is a bit more lightweight. Pleasantly surprised year over year with this one. 

Worst: Torin - there's something about a maximal cushion shoe with no drop that just feels so unnatural to me...might be good for others but it feels like such a weird juxtaposition that I always felt off balance in this thing. 

**Asics:**

Best: Gel Nimbus series - this shoe has some serious comfort to it but it never feels over the top cushy like the Kayano, meaning you can pick up the pace a bit if you want to and feel alright in this shoe, but it's really designed for easier efforts. This shoe is always in my line up for easy days or slow long runs. 

Worst: Gel Cumulus: This is the most boring shoe I've ever worn, it's a cheaper version of the Nimbus and just all around falls flat for me. It's stiff but not responsive and just feels heavy. At a $120 price point go to literally any other brand for their all around trainer. 

**Brooks:**

Best: Ghost series - does it get any more classic than this? This shoe is a consistently a perfect blend of weight, cushion, support, and style year after year and I always have a pair ready to go. It's versatile enough to go from long runs to easy efforts, to marathon race day for a lot of runners. Maybe not great for speed work but find something more specific for that. Comes on the higher end with a 12mm drop if that's your jam. If you want a bit more premium version pick up the Glycerin - that shoe kicks ass too. 

Worst: Levitate - honestly this shoe isn't bad, but I put it here because of the price. Coming it at $149 which is $30 more than the standard Ghost model, you get literally nothing for the extra cash. Good way to waste some of your hard earned money, save that extra cash for a few trips to Chipotle and stuff your face with chips and guac instead. 

**Hoka One One**

Best: Clifton - I know I know this shoe has changed a lot from year to year, but I still find it to be a great all around trainer. For the weight (average of 9 oz) you don't get a lot more cushioning anywhere you go. Got some versatility to go up and down in range too and runners who are looking for a nice balance with a bit more focus on cushioning should consider this line. 

Worst: Bondi - this shoe feels like running on a cloud, or maybe those old Moon Boot things. They are bouncy AF without a lot of responsiveness it feels like you sink in every step and don't get a lot of energy return back. Oh and they cost $150, ouch. Great for a long day at work on your feet but that's about it. 

**New Balance**

Best: 1400 line - I've taken this baby through many a race and never regretted it. I've worn it from 5k up to the marathon and it's a great all around racer. It's got a 10mm drop which will help keep your calves fresh over some longer races but it's light enough (7 oz) and snappy that you can get some speed out of it which makes it a great option for 5k or 10k day as well. Also very affordable at $99 full retail. 

Worst: 1080 line - for a shoe that's supposed to provide a premium option this one just misses the mark for me. It feels clunky and dull, no response, and nothing to love here. Save that $150 that this snore fest will cost you and look elsewhere. I always hear a "thwop thwop" sound when when foot lands in this one. 

**Nike:**

Best: Vaporfly 4% and Next% - note these are two different shoes so try them both! The 4% has a bit of a higher arch and you can feel the ground a bit more, next % feels a bit more cushy. Sorry frugal friends but the hype is true here. Even at an admittedly ridiculous price point of $250 these are worth every penny. These are the best running shoes I've ever worn. Designed for the marathon but I'm sure your legs would thank you if you wore these in a half or maybe even a 10k. The next% is a but more durable as well. Go try these if you haven't yet. 

Worst: Vomero - This thing takes longer than any shoe I've ever worn to break in. By the time it's broken in you could have taken that $140 that it retails for and invested it in a low cost index fund and retired off the market growth. Seriously took like 100 miles before it felt ok, and then it just felt ok. Fuck this thing. 

**Saucony**

Best: Kinvara line - another one that changes a bit from year to year but this shoe has a cult like following for a reason. With a 4mm drop it's a good option for a half or full or just faster training efforts. Everrun foam running the length of the shoe feels great at any distance and pace. My only complaint is that they aren't ultra durable, but you'll be going back to this shoe time after time anyways. Comes in some crazy ass color ways as well - which I personally DGAF about but yeah. Rolling in at just under 8oz it's a good option for those who like a lighter weight shoe. 

Worst: Hurricane iso - this shoe locks your foot in farily well but it just feels so off balance in the mid sole. It also feels a bit heavy to me, if you're a Saucony lover there are way better options (Triumph ISO, Liberty ISO, Ride)

**Skechers**: 

Best: GO Run Razor series: if you haven't given Skechers a serious thought you might be surprised with what they have to offer. This shoe is an interesting blend of cushion and lightweight and feels bouncy without being overly cushy. Not a bad option for a daily trainer or for faster efforts, wouldn't be a bad option for race day in a half or full either. 

Worst: GO Run Forza series: These shoe is highly cushioned but feels much bulkier than the other max cushion slow day recovery shoes out there. If bulk and cushion appeals to you then look here. 

&#x200B;

**Other shoes you should consider:**

**Adidas adizero line** \- any shoe with "adizero" in the name is part of adidas premium racing lineup and quite honestly they are all awesome as hell. The Boston is similar to the Adios so give both a try, if you're out of the US you can find a pair of Takumi Sens for 5k-half efforts and Takumi Rens for longer races and will be happy happy happy. 

**Brooks Launch -** This shoe is is faster than the Ghost and will run you about $30 less, awesome shoe for marathons or just faster efforts. 

**Nike Pegasus -** Every runner should have this in their lineup, the most versatile shoe out there and my personal bread and butter. Pick up the "turbo" version if you want to go faster. 

**Nike zoom fly flynit -** The poor man's vaporfly. Look here if you want that 4% / next% feeling without dropping 250 bones. 

**Saucony Freedom -** This has such a unique upper that it's well worth a test ride. It holds your foot like you want to be held on a cold winter night and is soft as a down blanket, but not too loose fitting at all. Awesome shoe

**Other shoes to stay the hell away from:**

**Adidas Ultra Boost** \- this is a $180 lifestyle shoe. Seriously do you know a single runner that trains in this? 

**361 -** A fairly newcomer to the scene these are the only shoes to ever give me blisters, tried several different models and hated them all. Maybe give them a few generations to iron out the kinks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f8ft44g] (score 322, diepte 0) This is such a subjective subject, and very dependent on your running ability, foot, distance, form, event, and a dozen other factors.  Nice write up, and glad you've had a chance to try all these shoes, but I'm in the opposite camp on a lot of these.  

Find what works for you and don't worry about what works for someone else.
[f8fu3a5] (score 123, diepte 0) Yea... who would use ultra boosts to train. ::looks around nervously::
[f8fmsiq] (score 95, diepte 0) I feel like it depends on your individual situation? I need shoes to correct for pronation.
[f8fp4ns] (score 64, diepte 0) I'm a firm believer that mizunos are pretty awesome shoes and I swear by them.
[f8fmtmh] (score 56, diepte 0) I love that this list is alphabetized
[f8fytdo] (score 48, diepte 1) I train in the ultra boost, love them, and they got me to the start line of my 2:49 min PR marathon (I’m a female). I can’t stand people who think they’re too good for shoes. Or use their own or whoever’s marathon PRs to qualify or disqualify themselves or other people for certain shoes. I over heard a sales rep in a local shoe store telling a woman she was “fast enough” for the 4%s. Different shoes work for different people. These shoes are clearly working for me.
[f8futti] (score 45, diepte 0) Shoes are completely individual. What suits you might be like clogs on the next person.
[f8fryop] (score 42, diepte 1) There is conflicting evidence to this. The running shoe store said I needed stability shoes but I was tired of clunky heavy shoes and switched to neutral. I have zero issues.
[f8g6tz9] (score 33, diepte 1) Yeah I personally don't give a rat's azz about brand. I went to the running store and jogged around in like 10 diff pairs. I do this every couple years.

Currently I use Saucony Ride Iso's and used the 9s and 10s before that, and used asics for years before that, New Balance before that. I think the 10's (had 3 pair of them) were better than the ISO... but I can't find any more in my size...should have bought more.

I wouldn't ever recommend a brand, just go to your running store and try all your options.

Of course I have my opinions...Asics gave me knee pain. Hoka's are too cushy. Adidas felt like a brick. I hate Nike designs.

You do you.
[f8fmjvd] (score 30, diepte 0) Good list. Pegasus is my go to.
[f8gj81j] (score 29, diepte 2) I feel like the 'liked and didn't like' part is made clear with the 'opinion' in the title. i think opinion = subjective, no?
[f8fu7oj] (score 29, diepte 0) I train in Ultra Boost. I really enjoy them. I also didn't pay $180 for them. I also run in Sketchers Go Meb (also not full price). Enjoy them too but they wear down real quick and because of that I've been reluctant to purchase any more.
[f8gbc41] (score 25, diepte 1) The whole concept is silly. A better title would be, “A few shoes I’ve run in that I liked, and a few I’ve run in that I don’t”. There’s no way OP has ran in every single shoe in every line, plus the write ups of each shoe are entirely subjective and don’t give a reason why a shoe would be the “worst”. I hate running in the Bondi, because I don’t need all that cushioning and don’t enjoy the rocker feature. But for those with planters, it’s a godsend and has got them running again. For them, it is the absolute best shoe. You don’t like the Torin because it is plush and zero drop? Ok, I do. It’s a great transition shoe for those that are trying to have more of a mid foot strike. It’s a wonderful shoe and nowhere near the “worst” thing Altra has made.
[f8ggw4d] (score 25, diepte 0) You'll pry my ultra boosts from my cold, dead hands
[f8i98fb] (score 24, diepte 2) It says "Opinion" right there in the title!
[f8fq0vw] (score 23, diepte 0) Does anyone have an opinion on Salomon running shoes?

I have one pair for winter running and one for summer time. They've served me well.
[f8fyxs5] (score 22, diepte 1) Wave Riders FTW!
[f8fzean] (score 22, diepte 0) Yeah I know a runner who trains in the ultraboost. It me. I am a female who ran a 2:49 marathon two weekends back. Don’t be quick to judge stuff like that. Different shoes work for different people.
[f8frnvz] (score 21, diepte 2) Mizuno Wave Riders!
[f8fmrps] (score 20, diepte 0) I’ve certainly been happy with my Saucony Kinvaras across multiple versions.
[f8fxqwu] (score 20, diepte 1) Yeah bro who... but I got them for $70 and have run a half marathon in them no problem. I take the insoles out though and use them raw. I also have the hurricane ISO’s lol. No a bad shoe really, a bit heavy but locks your foot down. Can’t go wrong at $90 discounted.
[f8g34ei] (score 19, diepte 3) I'd reckon most people run under 30 miles at a time in *any* shoe.
[f8fyou2] (score 17, diepte 1) I got bad shinsplits when I first started running 7 years ago (I was also 25lbs too heavy). Since then I've bought countless pairs of Pegasus. Part of me feels guilty I haven't branched out since I know there are a ton of good models out there. But since I've found something that works, I don't want to gamble with another pair.

Having said that, a pet peeve of mine is casual runners (nothing wrong with that!) telling me "you really should buy Mizuno or Aisics, those are the best. Nikes aren't good running shoes!"

Sigh.
[f8g1syy] (score 17, diepte 1) Agreed. Find a shoe that works for your foot and running style and stick with it. 

For nine months, until they redesign the shoe from top to bottom and destroy everything you loved, and you’re left to just fucking start over again.
[f8fw620] (score 15, diepte 1) I’ve run in 2 pairs of Ultra Boosts, mostly for low and slow runs (Pegs/Zoom Flys for quicker stuff). Those things will eat up miles like no ones business and you can wear them as a kick around shoe after they’re done. Plus, it’s always fun to pass a hypebeast with an absolutely destroyed pair.
[f8g2lyo] (score 15, diepte 0) I trained and ran a marathon in ultra boosts don’t really see what’s wrong with them
[f8fpdyj] (score 14, diepte 0) I'm willing to try the nimbus but I've had great success with the Cumulus.
[f8fu7wg] (score 13, diepte 2) I’m jealous! When I tried switching my knees were fucked.
[f8gg9q7] (score 10, diepte 0) This is wholly subjective and I disagree with a number of findings. I typically buy 3-4 shoes per year and have run in many of those listed.
[f8fmfrl] (score 9, diepte 0) I'm a new-ish runner so I can't comment on any other shoe but the Altra Torin. I've put 500+ miles on multiple pairs and I keep going back. I didn't like the 2.5s, but the 3.0 and 2.0 are my go to road long distance shoe. And I run inov-8s on the trails
[f8h3uqi] (score 9, diepte 2) Lol, where did this idea that you can't run in nikes come from? Two people (neither serious runners) have told me this like its common knowledge.
[f8g4d2b] (score 9, diepte 3) Exactly. Ran into tons of, “just keep at it and you’ll improve. Everyone runs a little different!” 

Had to tap out eventually and change how I ran. Over probation was 100% damaging my legs
[f8fsvaf] (score 9, diepte 0) Hoka One One Rincons 😍
[f8g1m2c] (score 9, diepte 1) I bought a pair on sale for £35 from an outlet store. Didn't really know whether they'd go into my rotation, or whether I'd use them as a casual shoe. Tried a few runs in them and they just felt so good - they ended up becoming my long run shoe of choice, and I've run a half in them too. If it works for me, no amount of tutting and head shaking is going to make me change.
[f8gdopl] (score 8, diepte 4) Good luck with your probation problem!

Did you try a gait/step analysis at a good running store?
[f8fqvge] (score 8, diepte 1) I like the cumulus too.  Never tried nimbus.
[f8fxvpx] (score 8, diepte 2) Yea. Same. I’ve run max like 30 miles road at a time in them.  I usually get them for under $90 on sale.
[f8g4r6q] (score 8, diepte 0) Hi all, I have worked for Mizuno for several years so if you have any questions you would like to ask I will do my best to answer!
[f8gf8o5] (score 8, diepte 0) I like Altra torin tho
[f8frua6] (score 7, diepte 2) The wave riders have been my literal ride or die for years. Thought I’d have some fun and switch to saucony after my last pair and almost immediately regretted it and switched back.
[f8fzeid] (score 7, diepte 0) This post is spot on. Great work. 

Mizuno Wave Riders are life. Carry on.
[f8g88q9] (score 7, diepte 0) Launch is far and away my all time favorite shoe

It was mizuno wave rider for a long time but then I found launch

Launch is durable but fast...comfy...sleek...light...affordable 

Looking for a solid well built go to trainer...Launch is absolutely the way to go 

Now if Brooks will please do the big reveal and finally show us Des Lindens Boston Marathon victory shoe

Also if they drop a carbon plate with a launch structural setup...Brooks can just drain my wallet for years to come
[f8gvc7s] (score 7, diepte 0) This is an enormous amount of work that I must throw out as not useful to me, because you listed the Hoka One One Bondi as a worst in brand.  If one suffers from metatarsalgia, a shoe like the Bondi is the difference between running competitively and not running at all.  I went from foot knives at the 15 km mark of a half marathon to personal bests with no pain at all.

That’s the problem with 1-dimensional reviews.  They’re only valid for the runner writing the review.
[f8g308m] (score 6, diepte 2) Yeah same here. I guess it's more complex than just looking at your feet for a few minutes.
[f8fno8z] (score 6, diepte 0) 1080v10 is rad. Awesome update. Beacon v1 and v2 are my favorite shoe from NB. They are killing it. My favourite brand. 

I enjoyed a few versions of the kinvara but my left foot developed pf.

Anyways... many of these change quite a bit each version.
[f8fr2fn] (score 6, diepte 1) I have a near brand-new pair of Mizunos (Waveknit R2). Best running shoes I've ever had. Certainly light years better than my previous Asics. Running is actually enjoyable again.
(273 reacties met lagere score weggelaten)

=== THREAD 1v1rupv ===
SUBREDDIT: r/walking
DATUM: 2026-07-20  SCORE: 39  REACTIES: 90
TITEL: How expensive are your walking shoes? And how much do you walk?
POST (source_id=post):
My current shoes retail for about 90$, and they have some arch support, but I still start feeling some pain and fatigue towards the end of my longer walks, particularly in my right foot where I have some flat footedness. I’m considering an upgrade and would appreciate any insight into your experience with walking shoes, changing shoes, opinions on shoes, etc. 

I’m mindful that, as an avid walker, my foot health is crucial. I’m just trying to get a better picture of what it means to prioritize my foot health.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oyplx44] (score 28, diepte 0) Hoka Bondi 9 - $170
Insoles- $60

Switch them out every 6 - 8 months
[oypn2l5] (score 9, diepte 0) Sketchers Slip Ins usually run me $70 a pair. I walk about 8-10 miles a week and they last me about half the year, roughly 250-300 miles. I feel that's pretty average from what I've researched in the past. I'll take 23 cents a mile lol
[oyppr9a] (score 8, diepte 0) Brooks Gts adrenaline 24- $140
New balance 530- $110
[oypms56] (score 7, diepte 0) I rotate between 2 pair of Nike Pegasus 41’s that retailed for $140 each. However I got them on sale for $75 each. I switch out every 6-8 months. I do between 4-5 miles of walking exercise in them daily
[oypqze2] (score 6, diepte 0) Hoka Bondi 9 -$175.  
I am currently up to 40 miles per month, nine months into walking. This is my first pair and currently has 259 miles on the trail. Plus my all day every day walking on top of that. All previous shoes were cheaper $60 things that would last two years cause I never did any real walking before. Absolute night/day difference in comfort, but it did take some getting used to and wearing in before I felt absolutely comfortable with the support.
[oyprywp] (score 6, diepte 0) I bought hiking boots from Amazon under $100 I added dr scholls inserts. I’m not having any issues. I walk 6 to 10 miles.   


https://preview.redd.it/xw97xkpmafeh1.jpeg?width=4284&format=pjpg&auto=webp&s=797e96dd209dac2c7163e16e7548a817f448ced3
[oypovc7] (score 4, diepte 0) New balance running Shoes
990v6 during the weekdays where I usually get from my job and walking at night, I get between 12000 to 20,000 steps a day.

During the weekends, in which get about 12000 steps a day from pickleball and about 45 minutes of walking a night I just wear a pair of slip on converse sneakers.
[oyq3onh] (score 4, diepte 0) $170+ 

Skipping on shoes cost me over $20,000 of being out of work from the injuries of not wearing good shoes 

Wouldn’t recommend being a cheapskate when it comes to shoes lol
[oyqbofo] (score 3, diepte 1) I just bought a pair of Sketchers Slip Ins yesterday. I for which exact style they are, but they were $90. A tad steep price wise, but damn they are awesome feeling for my walking. We'll see how they hold up. So far I'm diggin' them.
[oypp78l] (score 3, diepte 0) Go to an in-person shoe store and get fitted by someone who knows what they are doing. There are also specialty stores for insoles etc.

My feet are fairly forgiving. I don't buy shoes specifically for walking. I've found that rotating shoes (and boots in the winter) keeps my feet from being sore. I have about 12 pairs of shoes/boots, and I'm a guy.
[oypur8h] (score 3, diepte 1) Those are Nortiv8's...they do a great knockoff of Hokas too. They lasted as long as a pair of Hoka Clifton 9s for about $50-60 dollars.
[oyq689b] (score 3, diepte 0) Hobibear barefoot shoes \~40$ Amazon. Haven’t been walking consistently but I like the thin soles and did ten miles yesterday
[oyqekmz] (score 3, diepte 0) Buy the best walking shoes you can afford. It’s a good investment in your health and well being.
[oyr5efj] (score 3, diepte 0) I wear these cheap canvas sneakers that I get in Chinatown for $12 a pair-- no padding to speak of, and a roomy toe box, so it's as close to walking barefoot as you can get. I walk between 15 and 18 miles every day and each pair lasts me a few months. It obviously took me a while to work up to this distance but strong feet are a way better investment than expensive shoes.
[oypm0cn] (score 2, diepte 0) How old are your shoes? 

I got 2 pairs of shoes, one labeled as a "training shoe" from new balance, I wear those all the time for everything, gym, walking, going out. New balance got them for 60 or 75 usd. Did replace insoles after a couple of months.

I try to alternate shoes that's why I got a second pair. The others are some Nikes that are labeled as "lifestyle" shoe, they look like running shoes, but not as springy I want to say. Mostly in the same circumstances as other shoes, but less gym time because they're way cushier. Those were 70 usd. Good enough.
[oyqkj33] (score 2, diepte 2) I typically find them on sale and grab a pair. I honestly just hate having to tie my shoes, but they have turned out to be super comfy so I've stuck with them
[oypxy3m] (score 2, diepte 1) You must be young. You'll come to regret it.
[oyqr3cu] (score 2, diepte 2) I wear flip flop my whole life, i never where shoe. Not even for running. Shoe wreck my feet.
[oypsyuh] (score 2, diepte 0) Worth the upgrade to me! If you can get your feet scanned at a store it’s worth it. 

If not try on different high quality brands in person if you can. Also recommend inserts. 

Personally ASICS work best for me, I have high arches. Every foot is different though lol
[oypw057] (score 2, diepte 0) Brooks ghost- $109-119 on sale
Pinnacle insoles-$40-55
[oyq19un] (score 2, diepte 0) My Brooks Ghost 15s were $140 and the pain stopped when I added a $12 gel heel cup instead of replacing the whole shoe
[oyq1dfs] (score 2, diepte 0) Nikes Free RN 2018. I’ve gotten two or three pairs so far - I hope they never discontinue them!! Can usually get them on sale for $40-$53
[oyqi8qt] (score 2, diepte 1) This was a good warning for people who want to get up to 10 to 15 miles a day. I generally get "good enough" shoes and have never had any problems but I don't walk over 10 miles a day either. Something to consider.
[oyq7v27] (score 2, diepte 0) ASICS woman’s gel venture 11, $70 usd. My foot pain hasn’t flared up in a long time, but one thing I do is buy arch supports either through my medical provider or Amazon. Make sure to get something appropriate for your weight class as well since it can affect the durability of the supports. I don’t really use them on these shoes, but in others I do
[oyqjzbu] (score 2, diepte 1) You have feet of steel. 😄 I can't stand wearing them.
[oyqrfov] (score 2, diepte 0) Brooks Adrenaline $120-150
[oyqzpwv] (score 2, diepte 0) If you are really serious about taking care of your feet, have some custom orthotics made.  One pair, which you can move from shoe to shoe, will cost you between $400 and $500.  Generally, the person making them will give you a second pair at 50% off.  

I tried all of the over-the-counter insoles with no luck.  Before I retired, the health insurance I had covered the cost so long as a podiatrist prescribed them.  Best decision I made.  Retired and on Medicare now and they are no longer covered, but I’m good for several more years.  

Then focus on shoes.  I get most of mine (nothing but Altra) at REI’s “Resupply” area.  That’s how REI handles returns.  Prices are generally between 40-70% off of retail.  Just yesterday I found a pair on brand new condition for my daughter.  $160 retail.  I paid $80.  I don’t scrimp on shoes or my feet.  It does not pay in the long run.
[oyrmqj8] (score 2, diepte 0) i wear flip flops and walk 15-20k a day
[oyrog0v] (score 2, diepte 1) Yup, I was walking in my Rainbow sandals here for about the same amount. Just because of the age of those sandals, I got another pair of sandals too (Chaco Z1) and just kinda put on whichever sandal I feel like before I go out the door and I'm doing about 15k-25k a day as well too.
[oypnc31] (score 1, diepte 1 OP) I got them 2 weeks ago, but prior to that I was using cheap shoes, so I think my feet are also adjusting to being treated better lol.

Thank you for the response!
[oyqjmne] (score 1, diepte 2) At 2 weeks I still feel like I'm breaking most shoes in
[oyptdow] (score 1, diepte 0) I wear Hokas. Hoka Bondi ($175) for regular walking on pavement and Hoka Kaha boots ($240) for natural/uneven surfaces or anytime my ankles need better support. 

I currently walk about 70 miles per month and trying to increase that. I have been thinking about getting a second pair of Bondis so that I'm not wearing the same shoes for workouts every day... I feel like that's probably not good for my feet.
[oypugws] (score 1, diepte 0) I generally do just fine with my skechers, new balance or even crocs, and that is for 3-5 miles.  So pretty much never more than $75 for me.  I get achy arches if my shoes are tied too tightly or have highly structured/firm/thick midsoles. I don't think it's plantar fasciitis, since it usually goes away about 10 minutes into my walk and doesn't hurt after.  I think my feet just prefer a little looser, softer, lighter shoes for walking.
[oypuor5] (score 1, diepte 0) I walk 11-13 miles every single day with occasional 14 and 15 mile days and have done for the last 14 months - a lot of it on road/sidewalk surfaces.

Up until recently, I'd only ever worn North Face Men's Hedgehog Hiking Trail Shoes (£150-ish) for everything from alpine hikes to sidewalk strolls. They're comfortable, sturdy, stable, waterproof and supportive.

Just over fortnight ago, I got pair of Brooks Glycerin 23 (£160) for the walks over that specific terrain. Feels very different, a lot more cushioned and lighter, much better on that specific terrain.

Still use the North Face for Trail walking. They're peerless for that type of ground.
[oypxxbc] (score 1, diepte 0) Under $200 and i actively/consciously walk about 100 miles/160 km per month.
[oypyoqx] (score 1, diepte 0) Adidas Terrex Anylander, 55 euros on sale. Always look for previous models.
[oyq0hjz] (score 1, diepte 0) NB 860s $150. I walk at least a mile a day, usually average 2 mi sometimes as high as 4 mi
[oyq0nvp] (score 1, diepte 0) Hard surface- New Balance 1080 V15S - $160

Trail - Hoka Speedgoat 7 - $180
[oyq1dpf] (score 1, diepte 0) Brooks 130

Merrels for hiking 120

15k/ day
[oyq21ta] (score 1, diepte 0) Saucony Echelon 10. They've lasted just under 500 km 'n not all that happy with them. Next trying Saucony Excursion tr 17 for fall/icy bit. Had 2 pair Saucony walkers and got good distance from them. Average 200km/mth.
[oyq2zw6] (score 1, diepte 0) $120-$150
[oyq3kv1] (score 1, diepte 0) Nike Air Monarch IV, cost $65.  I walk between 45 & 60 minutes, 6-7 days per week.  No foot, knee or back pain and they're going on a year old.  I get these shoes due to my wide feet (4E width).
[oyr43l5] (score 1, diepte 2) It all depends? I have been walking over 10 miles a day for years now, and for the past few months it's been more like 15 - 18 daily miles. My go-to shoes are Feiyue knockoffs that I get for $12 a pair in Chinatown, and that last me a few months each-- I generally toss them when there are holes in the soles.   
  
The trick is to build strong feet-- zero drop, no fancy insoles or cushy padding, and a wide enough toe box for your foot to flex and spring. We evolved to walk barefoot and most of our ancestors walked for miles with little more than leather on their feet. It's overly constraining and over-padded footwear that causes injuries-- or at least this has been my experience.
[oyq3q72] (score 1, diepte 0) ToPos brand Phantom 4 model. Couple pairs of them to rotate. $140.00 a pair. My feet and joints love them. I buy new every 500 ish miles as cushioning and support breakdown
[oyq3vtf] (score 1, diepte 0) New Balance Hierro hiking shoes. Around $200 CAD. It’s hard to find a good quality wide shoe that looks good enough that I could wear to work for cheap.
[oyr4i20] (score 1, diepte 1) Big fan of this approach. I prefer no padding at all and a roomy enough toe box that my feet can flex-- the closer to barefoot the better. I do around 120 miles a week in a pair of cheap canvas sneakers and my feet remain healthy.
[oyq6ic0] (score 1, diepte 0) new balance 410, got them for pf pain, under $60, about 50km/week, replace in four months or when something hurts
[oyq70vf] (score 1, diepte 0) I've found it's best to stick to what I've found works for me - and right now, that's the Easy Spirit Romy sneaker.  Retail on those can vary quite a bit, depending on where you're shopping, but if I leave them in my Amazon cart and check it now and then, I can usually get them for around $40-$45.  If I find a really good deal on them, I'll buy 2-3 pairs at a time - I once got them on a closeout deal for $25 per pair and stocked up - kept me in shoes for 2 years. 

I am walking a lot more than I used to, so I go through a pair in about 6 months.
[oyqbeux] (score 1, diepte 0) I walk in $15 flip flops.  That's perfect for me.
[oyqlax2] (score 1, diepte 2) I've tried the expensive shoes and they make my feet hurt lol.
[oyqbi08] (score 1, diepte 0) I nab Xero Prio ($100) and/or Speed Force II ($110) when I see them on sale. I have worn them to the bitter end every time, usually 12-18 months. I also have a pair of waterproof Scrambler Trail Mids for winter ($170, but *so freaking worth it* imo). I do anywhere between 20 - 50 miles a week, depending.
[oyqcb3o] (score 1, diepte 0) I do my walking in hiking boots, Columbia's Newton Ridge, because they give better ankle support and also because I'm in a rural area.  Because of the conditions of the road (high speed limit, no sidewalk, drainage ditches), I sometimes have to leave the road and tromp through ditches, tall grass, etc., to avoid the light traffic on the road.

I usually pay around $90-100 for them.  My morning walk is usually around 2.5 miles, and I get the remaining \~6 miles of my daily 8+ miles (15,000+ steps) barefoot walking around the house, or slipping on a pair of sandals if I need to go outside for something.
[oyqee08] (score 1, diepte 0) I walk (hike) about 2,000 miles a year. I have tried almost every brand out there. Without exception, no brand lasts much longer than 6 months, before the soles are worn out or the shoe starts falling apart.

These days I wear Merrell that sell for around 120 (I think).
[oyqfug9] (score 1, diepte 0) i have the new balance 1906 and the asics gel cumulus 16 for walking long distances. got the 1906 on sale for under $130 and the cumulus for $140. super pricey now that i think about it but ive done really long walks in them already and they’ve been very good to my feet
[oyqfyok] (score 1, diepte 0) Brooks Caldera 7 and 8 – several pairs; each cost around $120 and lasts 1,500 km.
[oyqg04c] (score 1, diepte 0) Adidas Ultraboosts - each pair normally runs me back ~£120 odd (usually have Adidas vouchers/get discounts due to working in healthcare) - each pair could easily last me upwards of a year, but I get a new pair annually just for the colours 

Fwiw - I aim to walk 10-15k steps/day, and on my days off work that goes to >20k
[oyqggs0] (score 1, diepte 0) I have 80 ASICS and a 150 pair of waterproof on clouds (I’ve wore twice). I walk 7 miles a day except for Sunday. I don’t do streaks. I give my legs a rest day/ recovery day.
[oyqhoq2] (score 1, diepte 0) For the treadmill in the house, Skechers Slip ons $54.   
  
For hiking, Merrell Moab 3, $135.

For casual outside walking, ASICS about $110, various styles.

For treadmill walking I would wear the cheapest shoes I could find but I like that the Skechers has no laces. No excuse not to get on the treadmill.

Side question: For casual walking how much does it matter? I see people walking around with flip flops which hurts me to look at it.
[oyqi0hd] (score 1, diepte 0) I buy expensive ones out of season.  Better materials that last longer.  I've been rotating three pairs I bought 3 years ago.  6 miles a day.
[oyqkizg] (score 1, diepte 0) As a heads up for anyone who’s feeling overwhelmed about the prices of the shoes in this thread, you can find many of these on Poshmark! Yes you have to wade through and take some time to find a pair that is like new. But I’ve gotten multiple pairs of Altra’s in new condition for $40 a pop. That’s a crazy discount! Usually it’s people who bought the wrong size or didn’t like the style that sell those.
[oyql1hm] (score 1, diepte 0) I have Mizuno Wave Runner 30 that I use for my walks.  They cost me $150.  I have a few pairs of those that I rotate so I don’t wear each pair out too fast.  If you haven’t done so already, go to a specialty running shoe store to get your feet scanned.  They can recommend shoes that are suitable for your feet and gait.  And before I forget, every time you buy a new pair of running shoes, there is a break in period for your body to adjust.  When I first got my wave runners, it took me about 3 weeks to break them in before I didn’t have any soreness or foot pain.
[oyqlyo3] (score 1, diepte 0) No judgement but I just Googled AI'd flip flops and the long term does not look good for people that wear them a lot.

That's the thing with cumulative damage. You don't know there's an issue until it is too late. I have a shoulder issue from using the computer mouse for years. I have to be careful and do exercises to counter it.

I don't think $500 shoes are a good idea either as that is a barrier to walking for most people. If you can afford it, go ahead but for most of us, $150 has to be good enough.
[oyqms04] (score 1, diepte 0) Orthofeet. They come with 3 different types of inserts that you can switch out. They run about 100$-150$ but you can get them on sale. I replace them every 6-8 months. They really helped with my knee and back soreness after walking
[oyqt50f] (score 1, diepte 0) Mine cost me 30 bucks (probably pricier now, but not by much), have zero support and a flexible sole. I’ve done both hiking and exploring the flat concrete jungle and I’ve had them for a bit over 3 years. Honestly surprised they are still going. It’s whitin shoes and while I’ve since gotten sandals and a fancier barefoot converse clone for when I want to dress up, they remain my daily drivers
[oyqt971] (score 1, diepte 0) For years I wore new balance and at 4.5 miles my foot always went numb. I switched to HOKA and I don’t ever have that problem anymore. I switch  about every 6 months, providing they don’t fall apart before then.
[oyqukjo] (score 1, diepte 0) Unfortunately it was trial and error for me. I tried several brands. Tried the upper tiers of their products. Turn out the Brooks Ghost Max 2 worked best for me. Even better than their higher tier shoe. So it was a lot of time spent walking around Dick’s Sporting Goods in pair after pair.
[oyqvtj6] (score 1, diepte 0) I go to goodwills in fancy areas and sometimes score shoes that have been worn 1-4 times and brought there
[oyqwjtu] (score 1, diepte 0) My feet are extremely flat and I've had really good results with the (neutral) Saucony Xodus for both hiking and running which are anywhere from $130-170 USD depending on which version you get. I've tried almost everything out there designed for pronators and I used to wear the Brooks Adrenaline for flatter routes until Brooks switched to using shittier foam that wears out after a few hundred miles. The Xodus is extremely robust and I've been getting 700+ miles on a pair and only replacing them when the outsoles start to wear through on the older Xodus 3s. I just got a pair of Xodus 4s today which have much more robust Vibram outsoles which should last even longer. Highly recommended.
[oyqzis7] (score 1, diepte 0) Inov8 hiking/walking shoe 134.00. Walk everyday possible. Last me 6 to 8 mos.
(23 reacties met lagere score weggelaten)

=== THREAD 1keytan ===
SUBREDDIT: r/walking
DATUM: 2025-05-05  SCORE: 88  REACTIES: 86
TITEL: Those who walk 20,000 steps or more, a day, what is your footwear of choice?
POST (source_id=post):
I switched to barefoot shoes a while back and they solved my knee pain but when I started doing longer distances (4 miles or more) my ankle started hurting. FYI, Shoes with high stack hight hurt my knees even with minimal walking.

Looking g to see what others use who nave similar issues.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mqmn8m7] (score 61, diepte 0) I walk in Hoka's Clifton 9. Walking on air.
[mqmw67u] (score 40, diepte 0) Every foot is different. Every body type is different. Every person is different. You will never get an answer that "fits" you.
[mqmyk6y] (score 16, diepte 1) My plantar fasciitis has never been better thanks to the Clifton 9
[mqmnw1h] (score 13, diepte 1) I tried these and couldn't stand them.  The high stack or the ultra cushioning wreaked havoc on my knees.  I wished they had worked because the width was almost right.
[mqmpyf8] (score 12, diepte 0) Asics Gel Cumulous! Love them so much i bought 3 dif pairs.
[mqmzi86] (score 12, diepte 0) I've gone through 7 pairs of brooks ghosts and 4 pairs of Hoka Clifton's. Cliftons hurt my right ankle, but many people like them. 


Ghosts are a wonderful, totally neutral shoe choice. Brooks is even looking at moving all of their manufacturing to America. They focus on decreasing their carbon footprint and many of their shoes are carbon neutral.


But, I did try the Ghost Max 2.....and they're perfect!! Room in the town box, neutral like the regular ghost, but more cushion. Not too much height like some of the Hokas, but yeah brooks ghost are just great for everyone in my opinion. They might still have some Ghost 16s on sale rn
[mqmxhfz] (score 10, diepte 1 OP) This is the truest truth
[mqmoqs6] (score 8, diepte 0) https://www.uniformadvantage.com/skechers-bobs-women-s-slip-ins-sport-squad-chaos-rose-athletic-nursing-shoes/SKB117500RS.html

These! But any sketchers sneakers with a bouncy rubber type bottom is great.
[mqmpcap] (score 8, diepte 0) Altras for me, you really need to try them on in store tho because they are all very very different. Do not order them online
[mqmpdbc] (score 7, diepte 2 OP) That's my issue, too. High stack height equals torture for my knees.
[mqmzzks] (score 6, diepte 1) These are my default walking shoes too. Super comfortable, lots of cushioning, and stable enough even for trail walking where the ground is uneven. And they are light so I can walk for hours in them.
[mqmoqff] (score 6, diepte 0) Solomon boots
[mqmug12] (score 6, diepte 0) I like traditional running shoes like asics kayano, brooks adrenaline, etc. I tried both the zero drop altra type and the ultra cushy hoka type, and I prefer regular running shoes the most.
[mqn5ma3] (score 6, diepte 0) I wear Brooks. They’re comfortable af and I want to get another pair
[mqmz4yr] (score 5, diepte 3) I also have this issue - even Asics Gel Nimbus was too much cushion for my knees. I like Mizunos they are much more low profile. Brooks are good for that too.
[mqmr2m5] (score 5, diepte 1) Altra's for me too. I like the Olympus for long walks. They are zero drop so your foot is flat and they have lots of cushion.
[mqmpui9] (score 5, diepte 0) Blundstones. I'll never wear another boot.
[mqmudqe] (score 5, diepte 0) Allbirds tree runners
[mqn195t] (score 4, diepte 0) For walking I wear New Balance 608s. Comfortable and affordable.
[mqmxhe5] (score 3, diepte 2) I wear the same ones and have 0 knee issues. Weird.
[mqny4ex] (score 3, diepte 1) As someone who regularly walks 20k (see post history for proof) I am seconding. These are so so so comfortable. I also do a lot of my steps barefoot as well.
[mqotkkt] (score 3, diepte 1 OP) I was a big Altra guy years. But as their models evolved, they became too cushy and too high. I loved them when they were still a smaller company. I still own their first running shoe, the one 2.5. It is  Arguably my favorite running shoe of all time even though it looks like an ugly bowling shoe LOL.
[mqn3gsi] (score 3, diepte 0) Brooks!!!
[mqn6j14] (score 3, diepte 0) Brooks Ariel. I’m on my 4th pair. I have Achilles tendinitis and these shoes help so much!
[mqn8fa3] (score 3, diepte 1 OP) Thanks. They have a 12 mm heel to toe drop.  I think k that's why they are easy on the Achilles tendon. That's really good for healing the Achilles.  I still prefer zero drop Minimalist  Shoes, but this might be what I need until my Achilles pain goes away.   Thank you 😊
[mqnddmn] (score 3, diepte 0) Whatever new balance shoe I find on the clearance rack at famous footwear. Never great, but not bad. My whole body pretty much constantly hurts for a variety of reasons but I persist.
[mqnof8s] (score 3, diepte 0) I feel like I can’t wear the same brand shoe every day.  Am I spoiled or do others have the issue?  I walk close to or over 20k steps daily and my feet hurt.  Some of it weight (250 lb guy) and maybe some of it age (57j and arthritis.  Fortunately I can afford shoes that are often recommended here.  I wear on cloud wides on light days.  I have a nice pair of Brooks Beast wides.  I almost exclusively now wear Hoka Clifton wide 10s , on exercise walks, that I just bought , or Hoka Modi wide that I have had for a bit.  I bought the Clifton recently because I have had so much foot pain and they are so frequently mentioned positively here.  Clifton is the best I’ve ever had I feel.  Pain almost gone minus some daily Tylenol .  But even if I wear only Hoka, at some point my feet start to hurt if I don’t change out a day or two to other brands or designs for a “break” .  

Keep in mind that I walk purposefully as I’m working on losing weight too but even the best shoes out there just don’t cut it for me unless I switch it up.  I’m blessed and spoiled  to be able to have a variety of shoes, but I couldn’t walk this much with just one design.  Anyone else like that?  I used to be brooks beast wide exclusively for years, as they are awesome, but I bought some on cloud wides and the break felt nice.  Now I always have at least three types of shoes to bounce between.  When I do that I generally feel the best foot relief.
[mqos6q5] (score 3, diepte 0) The key is to have a couple different pairs to switch between so your feet aren’t sore in the same spots. I have a pair of barefoot shoes, basic walking sketchers, and nicer underarmor tennis shoes that I rotate between.
[mqmxrde] (score 2, diepte 4 OP) I know a lot of people that love them.
[mqmo8yc] (score 2, diepte 0) I know this doesn’t answer your question, but I would recommend looking into Foundation Training to address your ankle pain. It’s the best pain relief tool out there. 

jumping into barefoot shoes can cause a lot of issues, you’re really supposed to take a year to break them in and build up to them. Most people don’t end up getting foot, ankle, and knee issues.

You could always try different barefoot shoe. I’ve been wearing barefoot shoes for the last 12 years and for example, I have a pair of Whitins, which are just a really cheap shoe from Amazon, and they hurt my big toe, whereas my Peluvas feel amazing. 

There may be some minimal shoes out there that offer more support than a barefoot shoe, but have less heel drop and a wider toe box, which are the two things you really wanna look for it a shoe
[mqmpw91] (score 2, diepte 1 OP) I have a pair of xero shoes.  I'm familiar with the whitons. I'll check out the Peluvas.  I didn't quite do a year in the xeros, but more like 4 months before I started walking an hour at a time.  I guess it may not have been long enough transition time.

Thank you for the advice and information
[mqn1soo] (score 2, diepte 1) Love my Altra Wilds - super comfy and you can’t get that wide toe box with many others.
[mqmpvtl] (score 2, diepte 0) ASICS GT-2000 13 TR
[mqpzdt6] (score 2, diepte 1) That really is a good show! Source- ex footlocker mgr
[mqmshyb] (score 2, diepte 0) Nike Pegasus- I’m probably on my 10th pair.
[mqmsipq] (score 2, diepte 0) I recommend getting properly fitted everyone’s feet, joints, etc are vastly different 

That said, ToPo brand Phantom model 3 have saved my feet and bone on bone knees model 4 coming out May 8th and you can rest assured I’ll snag them!  My daily gym and walking shoe.
[mqnj68a] (score 2, diepte 2) Yeah I prefer my Birkenstocks 🤷🏻‍♀️I can easily get 10k in them. 

I don’t spend  money on fancy shoes because they are never worth it to me. I’ve tried too many top brands and regretted it. 

I love my Merrell minimalist shoes, which have terrible reviews online and my Sorel hiking boots I got for over 50% off because no one was buying them. Those are my favorite shoes.
[mqo78im] (score 2, diepte 3) But do you walk that much consistently in them? I’ve been averaging 13-15,000 steps a day for over 3 years and Hokas are the comfiest thing for me. The really stacked ones like Bondi are too soft for me, feel like I could roll my ankle, Challengers and Cliftons are just soft enough to help prevent knee and hip pain that I experience on my left side with firmer shoes.
[mqogfpq] (score 2, diepte 4) I tried hokas in the store and I think because my foot is so narrow and small certain brands don’t work. And hoka is one of those brands. 

I’m assuming you work on your feet?
[mqn442w] (score 2, diepte 2) I'm saving up for brooks or Hoka, but I go thru a pair of shoes every 3 months.
[mqn9z46] (score 2, diepte 0) I am so glad you said this! I began having knee issues that got worse about 2 years ago.  Almost a year and half ago I had to stop walking all together (initially I had to use a cane!) I did several months of PT and still do many of those exercises today to keep my knee happy.  I have been ramping up my walking again.  ...Hoka's have been my shoe for the past few years. I think I had Asics before that and think I may go back.  I never considered the Hoka's as the cause, but I think it might be.
[mqng24r] (score 2, diepte 0) Brooks ghost 6 with superfeet red insoles
[mqnmbh1] (score 2, diepte 0) I’m only about 15000 steps a day but I enjoy my saucony guides
[mqnyyg3] (score 2, diepte 0) Where would one go to get properly fitted - fit, arch vs flat, width, etc? Seems any store I’ve ever bought shoes at doesn’t have a person for that. Maybe a podiatrist? 🤪
[mqorrbh] (score 2, diepte 0) I found an Under Armor comfort deluxe shoe that works pretty well for me. 

I've had Brooke's and Hoka in the past. They are great shoes. But I haven't noticed a difference between a $120 pair of Hoka and these $60 Under Armor 🤷‍♂️

I am doing 20k steps a day at work, and I go through 4 or 5 pairs a year. The high-end brands don't last any longer, and I don't notice a difference as far as being sore at the end of the day. Maybe just me, I don't know.
[mqpzogc] (score 2, diepte 0) I love Saucony. They fit my feet well. Wide forefoot, narrow heel. But that’s particular to me. I have trail shoes I walk the preserve with.
[mqsw2ce] (score 2, diepte 0) Asolo Fugitives with Superfeet Insoles for the six rainy months. Lightweight Danner hikers with Superfeet insoles or some equivalent for the other six months. Darn tough (merino) knee highs in winter. Darn tough hiking socks most of the rest of the year.

But I am on trail most for much of this.
[mqt6lo5] (score 2, diepte 0) On Clouds - CloudGo (check the last season page, they’re on sale right now for $90)

Just switched over from Brooks to the CloudGo. They are so comfortable and rocks don’t get stuck in this style.
[mqmsdap] (score 1, diepte 3) do not hurt my knees at all
[mqmzbw1] (score 1, diepte 4 OP) Great, is there a particular model?
[mqmzfme] (score 1, diepte 5) I'm running in them, but the Wave Riders are awesome.
[mqmsc67] (score 1, diepte 2) do not hurt my knees at all
[mqpci49] (score 1, diepte 1) This.  The settings are great.
[mqpf5dd] (score 1, diepte 2) I agree, most of their models have become too high. I still like them more than other brands because they still have the fit that I need but I do miss their OG models.
[mqp41i3] (score 1, diepte 1) I’ve been hearing really good reviews about these shoes.
[mqmu71p] (score 1, diepte 0) Trail running shoes from REI. Sometimes I'll wear my running shoes but it's usually the hikers.
[mqpupyi] (score 1, diepte 3) I have high arches and thus underpronation. I was having foot pain from walking. I found that Birkenstocks, Chacos, halflingers for around the house (recovery slippers), and Birkenstock insoles have changed my life with no foot pain from walking anymore. 
 
They all support my arch and support my outer foot from underpronating. I burn through Birks, so I use them for recovery slippers in warm months and Halflingers inside during cold months. The Chaco is robust and can walk all day with no pain. This winter I got the Birkenstock insoles for my boots and now use in all my shoes, has been a game changer for me.
[mr1c3vu] (score 1, diepte 1) I'll have to try the ghost ii. I've been wearing the Brooks Addiction Walker.
[mqn0xq2] (score 1, diepte 0) It doesn’t matter to me. I’ll walk in 80’s tech Jordan’s.
Some asaics, new balance, or boost. Never really saw much of a difference.
[mqomm8d] (score 1, diepte 1) New Balance 1906 for me - so comfy!
[mqn27hu] (score 1, diepte 0) Unfortunately, the $38 Walmart slip resistant shoes. Walk 25k+ steps a day at work.
[mqn3yeu] (score 1, diepte 1 OP) Dang!  That's both a blessing and a curse
[mqn29am] (score 1, diepte 0) Hoka Bondi 8 Wide. I'm a big dude with wide feet and these are my go-tos.
[mqtsz13] (score 1, diepte 2) Wow i will need to try these. I too suffer from achilles trndonitis. I swear by the brooks ghost max 2 so im sure I’ll love the ariels. Thanks for the recommendation
[mqnb5k4] (score 1, diepte 0) Kuru
[mqnhijw] (score 1, diepte 0) Hoka Bondi 8.
[mqnl5z7] (score 1, diepte 0) Hoka Bondi 9
[mqnloxb] (score 1, diepte 0) The On Cloudmonster has been super comfy. Hokas I’ve found to be very painful after 10K steps a day. Brooks Ghost Max Gen 1 is amazing too.
[mqnp3nl] (score 1, diepte 0) Just regular sneakers 🤷🏻‍♂️
[mqnu5zq] (score 1, diepte 0) I just have a cheap pair of Adidas right now. I never have issues with my feet
[mqoe9xa] (score 1, diepte 0) I recently got Adidas Supernova Rise+ and these are super.
[mqolkaa] (score 1, diepte 0) Adidas Superstars, they're perfect for my feet.
[mqolu3c] (score 1, diepte 0) I use Clifton 9 r nb 880 v14 or15
[mqomgcf] (score 1, diepte 0) Was always Asics for me. Recently became New Balance.

I actually have feet issues and when i saw a specialist, they actually said to wear these 2 brands due to better performance and 10 years on. She was definitely right.
[mqook3i] (score 1, diepte 0) I wear Brooks Walkers. It has helped a lot.
[mqotnj9] (score 1, diepte 0) Brooks glycerin 21. I went to fleet feet and they told me the best shoes for my feet
[mqp4xm2] (score 1, diepte 0) Brooks Adrenaline GTS 24. Like walking on pillows
[mqpix34] (score 1, diepte 0) I also walk in Hoka's clifton line. When I retire a pair of running shoes they become my walking shoes. I rotate running shoes about once every 3 months, so my walking shoes every 3 mo as well.
[mqpqa3e] (score 1, diepte 0) Hoka Bondi 9.
[mqqdaig] (score 1, diepte 0) I like brooks glycerin with valsole insoles, i struggled with plantar fasciitis and this cured it
(9 reacties met lagere score weggelaten)

