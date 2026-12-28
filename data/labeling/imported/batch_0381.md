# Label-batch batch_0381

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
Schrijf het resultaat naar `batch_0381.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1f0dvwx, 1lrtfk7, 3iokog, 1o7xb2t, 9ccuhi, 1ae7qmr, 13ur9lq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1f0dvwx ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-08-24  SCORE: 8  REACTIES: 32
TITEL: BIFL comfy slippers?
POST (source_id=post):
I’m looking for very high quality, comfy, soft slippers, maybe with some sort of arch support. I think it’s especially important to me that they don’t get gross, because I feel like a lot of cheap soft things end up getting all crusty.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ljr4noi] (score 9, diepte 0) German made Birkenstock. Mine were handed down to me and then lasted another ten years of daily indoor use. I think for clothing, especially shoes, that's pretty good.
[ljselk6] (score 7, diepte 0) Oofoes 1000% best slippers ever and with crazy arch support. Like that's their whole thing is the arch support. Crazy comfortable. Worth the price I promise
[ljr70a8] (score 5, diepte 1) What do you do once youve worn them for a year and the shearling is all matted down.
[ljscqnf] (score 4, diepte 0) I had some glurups gifted to me four years ago, have to say some of the most comfortable slipper and they’re holding up great
[ljr6qdw] (score 3, diepte 1) Birkenstock clogs in the winter are amazing
[ljrf99d] (score 3, diepte 2) I *think* they were these. I looked through the site and couldn't find the exact one: blue upper with cork bottom as I remember gluing the cork back onto the black rubber bottom. Until recently I wasn't in the position to purchase another pair; I have other slips that still work and live in a warmer climate with carpeted floors. It's likely an old model because I'm old too and it was probably about 15 years since I had them. The person who gave it to me was a flight attendant so she could have picked them up in Germany.  Look for "Made in Germany" as I think there are ones made in China (I think Costco sells the Chinese ones) which would be lesser quality and lesser price. Hopefully that helps!

https://www.birkenstock.com/ca/arizona-natural-leather-oiled/arizona-core-oiledleather-0-eva-u_5326.html
[ljr6n5i] (score 3, diepte 0) L.L. Bean's [Wicked Good Mocassins](https://www.august.build/product/wicked-good-mocassins) get my vote.
[ljrv4f1] (score 3, diepte 0) Crocs.

They’re wipe clean, and many have built in arch support.

Some even have cozy liners.
[ljrcewh] (score 2, diepte 1) Could you recommend any specific model, please? I have had two different Birkenstocks and they were the worst slippers I have ever had.
[ljtwfe0] (score 2, diepte 3) Thank you, i will give them another chance.
[ljspeig] (score 2, diepte 1) Agreed. This is what I have and they are great!
[ljr5ou3] (score 2, diepte 0) I really love my Manitoba mukluk moccasins. I only use they had better arch support. I actually ended up putting insoles in them lol but I love them, they're very durable and cozy.
[ljrqqwt] (score 2, diepte 2) That’s my issue too! So comfy but doesn’t last and can never get the laces to stay tied
[ljuuuy5] (score 2, diepte 1) Crocs n socks are my go to house shoe.
[ljv2hsj] (score 1, diepte 4) These are final sales, but shipping is free. Another redditor said honey gets another $16 off.
https://www.thewalkingcompany.com/products/birkenstock-arizona-soft-tobacco
[ljr64om] (score 1, diepte 1) https://www.manitobah.ca/search?type=product&options%5Bprefix%5D=last&q=moccasin
[ljse1yd] (score 1, diepte 2) You can purchase shearling insoles on amazon
[ljslgvb] (score 1, diepte 2) Exactly. Wool or leather footbed is so much more durable.
[ljsxczv] (score 1, diepte 2) Word on the street is throw them in the dryer for a bit and they will puff back up.
[ljrhpbh] (score 1, diepte 0) Drapers of Glastonbury, not a truly BIFL item, but definitely made in the ideal. Order 1-2 sets of insoles with them and you’ll be set for a decade or two
[ljrkof4] (score 1, diepte 0) Geisswein slippers are great. Have mine about 10 years now and still going strong 💪
[ljv6jww] (score 1, diepte 2) It’s what I’m wearing now :D So comfy, and I can wear them outside too. I’m a total convert.
[ljseuvf] (score 1, diepte 0) The oofos also don't get gross. They are keeping remarkably clean. Had them 1 year so far. Don't feel worn out at all. I know that sounds crazy buts it's true. They are wayyyyy different material then I've had in any other slippers ever
[ljsf7vn] (score 1, diepte 0) Oofos link, you won't regret it 

https://www.oofos.com/products/mens-oocoozie-mule-tawny
[ljsu51n] (score 1, diepte 0) I use a pair of Merrell Jungle Mocs as slippers. Good arch support, don’t seem to get smelly like normal slippers do. I wear them daily year round inside my house and they are several years old with no signs of being worn out yet.
[ljujgii] (score 1, diepte 0) I searched this sub for “slippers” and found 12+ similar posts in the last 6 months. Did you not find what you’re looking for in them?
[ljuwrcq] (score 1, diepte 0) I love my vionics! The best arch support. Tip: not wearing slippers barefoot makes them last longer.
[ljv3mjn] (score 1, diepte 0) My wife has had Teva slippers for a long time as house shoes. We vacuum and mop very often so things never get gross or crusty
[ljxyd25] (score 1, diepte 0) My wife really likes her slippers she got from Glerups.
[ljr65hf] (score 0, diepte 0) No arch support but my Uniqlo slippers are holding surprisingly well compared to any other brand I had before.
[ljr9k61] (score 0, diepte 2) keep wearing them
[ljsh4e1] (score 0, diepte 0) Haflinger think felt Birkenstock, imo the Haflinger sole is better than Birkenstock.

=== THREAD 1lrtfk7 ===
SUBREDDIT: r/Residency
DATUM: 2025-07-04  SCORE: 20  REACTIES: 32
TITEL: Best shoe recs specifically if you're standing rather than walking around a lot?
POST (source_id=post):
Been wearing Ultraboost 1.0s for the past 10 years and it's starting to wear and I noticed that I get pretty bad heel pain and lower back pain during work because I'm standing for so long (on rounds) or shadowing my seniors/attendings in clinic.

Anyone have good shoe recommendations specifically for those with heel and back pain or have to stand for long periods rather than shoes for quick running or sprinting? 

Was looking at the New Balance Fresh Foams but they aren't eligible for hospital employee discounts and I don't want to blow $200 on a pair of shoes without getting other recommendations

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n1dvmic] (score 30, diepte 0) I’m an ortho resident so I need 2 pairs of shoes: one for standing and one for walking. On call I’m walking/power walking around all day and night and need good tennis shoes like hokas or brooks. In the OR I’m standing for hours straight and I use stiff soled boots. If you’re standing for along periods of time you need to get shoes/boots with stiff rubber soles. After you break them in you will be much happier
[n1dilj0] (score 11, diepte 0) I have come full circle to zero drop sneakers and shoe covers
[n1dg1h0] (score 9, diepte 0) I come to the hospital in sneakers and round etc in those. Right before the OR I switch to danskos and then switch out of them when I finish a case. They’re excellent for standing. Literally just standing. I’m not sure how they would be on long rounds, because you’re still walking during that. But they’ve helped me a lot.
[n1erf3z] (score 6, diepte 2) Dansko i think
[n1hbwbs] (score 6, diepte 0) Round in Birkenstock super tokio, operate in Birkenstock super tokio,  die in Birkenstock super tokio. Stay strapped
[n1ds5c6] (score 5, diepte 0) I wear a pair of Merrell slip ons that I find super comfortable
[n1e1b3q] (score 5, diepte 0) Altras. I've got brooks and hokas that I'll rotate to not wear anything out too fast but my feet feel best at the end of the day wearing the Altras.


It may be rotating shoes that's key too. Different shoe shapes work and pull at your feet differently
[n1eoo9t] (score 5, diepte 0) If you have wide feet, try New Balance in one of their shoes that come in wide widths. I have some 990s that finally fit my feet really well and are really comfortable.
[n1esh1c] (score 4, diepte 1) God I love altras
[n1dihp3] (score 2, diepte 0) Jordan 1 Low SE
[n1dulsc] (score 2, diepte 0) Also compression stockings will help, not with foot pain, but in other ways like not fainting and preventing varicose veins.
[n1imyb1] (score 2, diepte 2) I personally use Red Wing super sole pull on boots, but I understand I’m in Texas and not everyone can get away with wearing boots 😂
[n1dy9tj] (score 2, diepte 0) Danskos
[n1ee6m6] (score 2, diepte 0) Not specifically shoes, but I recently looked into premium cushioned socks. I have bad flat feet and mild plantar fasciitis. I got thorlo 12 hour shift socks and they have reduced my foot pain tremendously. They are pricey though
[n1k8wkh] (score 2, diepte 0) Birkenstock bostons. 

I like to let my dogs air out once in a while. I also find a firm supported base more comfortable than a soft midsole.
[n1ddf0t] (score 1, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[n1dm1cz] (score 1, diepte 0) Dansko Kane. I buy a new pair every year (they get a lot of miles) and have zero issues when I’m on my feet all day
[n1dqqz0] (score 1, diepte 0) Does it need to be a shoe? Crocs mellow recovery saves me on surgery
[n1edpni] (score 1, diepte 1) Like blunnies?
[oqv11c5] (score 1, diepte 1) Which Altras?
[n1e5imw] (score 1, diepte 0) I like Lems Primals. Breathable, cushioned and nice and wide for my feet.
[n1f73on] (score 1, diepte 0) Barefoot shoes will increase your foot strength up to 60% just by simply wearing them. Then you won’t need 4” Hokas.
[n1fmrm6] (score 1, diepte 0) Jordan 1 lows with insole swap and Yeezys
[n1frwsp] (score 1, diepte 0) Nike Mules - I don’t have back pain anymore
[n1gb44m] (score 1, diepte 0) On cloudtilts have been amazing for me both for long days of walking and standing. Most comfortable shoe I’ve ever worn
[n1gbpj0] (score 1, diepte 0) Jordan’s for rounds. Birkenstocks for OR
[n1gnw3a] (score 1, diepte 0) Asics Gel Nimbus is by far the most comfortable and best standing/walking shoes I've ever worn. And they are very east to put on and take off because they have a stretchy upper/tongue.
[n1gpwph] (score 1, diepte 0) No Bull Drives and Journeys.
[n1h1vth] (score 1, diepte 0) I’ve had great luck with high-quality leather-soled shoes, I recommend Allen Edmonds or Alden. They take a week or two to start breaking in and molding to your feet, but once they do, I barely feel it when I’m standing and walking for 10-12 hours at a time. Very supportive, they prevent foot/back problems later on, and quite frankly they look impeccable.
[n1hwm1r] (score 1, diepte 0) OOFOOS especially if you have plantar fasciitis
[n1ir886] (score 1, diepte 0) Brooks beast. Made me able to round in the hospital easily. I am a large man and I crushed the cushioning in my hokas within a month. These shoes will make it so you can stand in the OR for hours
[n1lbggz] (score 1, diepte 0) New Balance Fresh Foam X 1080v14 is incredible. I use them on family vacations and outings. They feel like I'm on the moon.


Hoka Bondi SR in black at work for me, standing in the OR. My Hoka Clifton 9s are better for long walks.


But I'm convinced, that other than minor preference differences you can't know until you try, the biggest factor is your price point. Above $160, they're all going to be quality shoes.


Also compression socks.
[n1p12b2] (score 1, diepte 0) Am IM so stand and walk quite a bit. Really love my danskos, good for walking and standing, but beware the ankle, and pretty good in codes cuz no one runs anyway. Loveee the hokas in second place, good for walking and standing. On clouds are good too but ok for standing, and the Nike slides are good for night shift stuff when you wanna just slip your feet out and have a similar sole to Air Force ones so nice and solid. Don’t like the crocs too much. I also wear compression socks everyday and that helps too.
[n3b7j55] (score 1, diepte 0) Id recommend checking out the Hoka Bondi or Clifton. The Bondi is well cushioned and super stable. great for heel and lower back pain when youre stationary for long periods. The Clifton is a bit lighter and still well cushioned, better if you're also doing a bit of walking. Both are much more supportive than Ultraboosts or Glycerins imo
[n1g2irc] (score 0, diepte 3) Didn‘t know these, nice, thanks.

=== THREAD 3iokog ===
SUBREDDIT: r/pharmacy
DATUM: 2015-08-28  SCORE: 9  REACTIES: 32
TITEL: How do y'all manage sore legs/feet from standing all day?
POST (source_id=post):
It was really bad for me when I first started out. When helping at pickup or drive-thru I would stand on my ankles to try to shift the weight a little bit.

Here's what I do:

* Dr Scholl's shoe inserts

* Compression stockings ([who says boys can't be fabulous?](http://i.imgur.com/JGftPMPh.jpg))

I'm almost never sore at the end of an 8-10 hour shift. If it's bad I'll take some acetaminophen before going to sleep.

That compression stockings brand is pretty popular with some nurses on here.

Anyone else do this? Do anything different?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cuiad5p] (score 11, diepte 1 OP) I tried this and patients started complaining about weird smells. And now one tech is unable to smell anything at all. I can't go back to the barefoot life. Not after the Great Stink of 2015.
[cuigntt] (score 9, diepte 0) My feet used to kill me after a 3 day stretch,  and it's easier said than done,  but I lost 70 pounds. If you are overweight or obese,  a bit of weightloss might go a long way in helping. 

Aside from that,  good shoes and compression stockings can help.
[cuidb73] (score 7, diepte 0) Come home and sit asap. Rest one foot on my knee, then switch after it feels better. Putting them in warm water also feels good, even better alternating between warm and cold. Either way, i'm sitting as soon as i get home. Walking only to dinner, shower and bed. I don't think shifting your weight does you any good in the long run, but i could be wrong.

Oh and nice socks. They're awesome.
[cuia3h9] (score 5, diepte 1 OP) They're made by [nabee](http://nabeesocks.com) :) 

Biggest downside is I have to wash them often to try to minimize the glorious scents my feet produce after going back and forth all day. I just wash them alongside my smock to make sure they get clean. I also like to drop Febreeze bombs on them from time to time (it's *baaad*.).
[cuia5kb] (score 4, diepte 0) Go barefoot behind the counter.  Nobody can see you except your techs.  Get some slip-one/loafers if you have to go out onto the floor to make a recommendation.
[cuis0wq] (score 3, diepte 2) WASH YO FEET! For real though, wash your shoes or find a way to neutralize that odor.
[cuic7zw] (score 3, diepte 0) It's an expensive investment, but I bought a pair of hoka one one's. 

Best money spent. I go running, lifting, and stand all day at work without getting fatigued. 

I'm not kidding on the price though.
[cuid4zb] (score 3, diepte 1) They have a purple shoe named "Speedgoat" and now I feel I must have this.
[cuicp7n] (score 3, diepte 0) Replying only because I'm interested in the answers.

What sucks is I feel fine all shift, great even after lunch, and relief after the walk to the car after work, but stepping out of the car after the 10 min drive home, my tendons seize up like {histerical metaphor.}
[cuiol3q] (score 3, diepte 0) These answers are a tad horrifying, I was sure good ones would pop up almost immediately but obviously that's not the case. 

The first thing you want to do is to go to a quality shoe store, one that checks if your feet are overpronated, underpronated or normal. You could have them check for how you walk as well if they have one of those threadmills with a video camera on them, but most likely that won't be necessary. And also unlike walking/running shoes where you might want shoes that are "normal" because you walk normally despite having overpronated feet, you want the shoes that fit your feet while standing still.

Next up comes selecting shoes, I'm not gonna reccomend more then one brand here but that doesn't mean there aren't others it's just that Ecco, the brand I'm reccomending is the one that is commonly available where I live.  Again you want shoes that fit your feet, some of us might require a lot of support in our shoes others not. But we all want a little bit of a heel to them because this helps when standing upright, straightening out your spine and improving your posture. 

Last comes the insole, some of us might require insoles that give additional support in which case standards may be fine but I strongly prefer the ones made by a podiatric physician (podiatric not pediatric) which are custom fit for your feet. 

Also don't make the mistake of grabbing super-soft shoes like say Crocks. Those shoes may be comfortable to walk in, but they'll ruin your feet permanently. 

It wasn't until I was working 8 hr shifts in a chairless store I discovered that my feet were actually underpronated. I wish I knew earlier because having good shoes is extremely helpful.
[cui9w46] (score 2, diepte 0) What brand are those stockings? They ARE fabulous.
[cuijy3z] (score 2, diepte 2) Had the same smell issue. Try using an antiperspirant on your hooves. I found a spray with no scent. Apply it every morning.  It has literally saved hundreds of dollars - don't have to keep buying new shoes due to smell.
[cuibvuj] (score 2, diepte 1) I wear these flats that essentially are like going barefoot and it is the only thing that works for me.  Shoes with any sort of built in support kill my feet.  But I can stand in my "foot gloves" forever with no pain or fatigue,  and I work a 10 hour shift.
[cuivqvv] (score 2, diepte 2) Hmmm so i was wrong. Guess i'll try that (though i rarely stay in one place at my pharmacy)
[cuiu9bq] (score 2, diepte 1 OP) Wow, didn't consider these things, thanks for sharing! I'll definitely look into these. I could certainly use some better fitting shoes. I don't know about how my protonation is but I do wear wide shoes cuz my feet are stubby I guess.
[cuiuc9y] (score 2, diepte 2) Yeah, that stool is $500 retail and $350 via PharmaSystems. Luckily it's part of the standard equipment that Shoppers Drug Mart head office mandates each franchise purchase (along with a sterile water dispenser, electronic balance, electronic counter, etc). 

I guess it's a one time investment that still stays on their balance sheet as an asset, which is better than paying an employee extra.
[cuj2ruk] (score 2, diepte 0) I feel like ever since I've started working out the sore legs and feet have gone away
[cuj8arj] (score 2, diepte 2) I do both, it's helped a ton.
[cuj578c] (score 2, diepte 0) I covered it all [here.](https://www.reddit.com/r/LifeProTips/comments/2z5l3j/lpt_servers_chefs_teachers_retail_people_etal_how/)
[cuj5u0f] (score 2, diepte 0) Nike Air Max Tailwinds! Used Christmas gift cards and birthday checks to splurge on a pair, but they were absolutely worth it. My feet are still tired, but I'm walking on cushioned bubbles all day and it's much more comfortable.

Yoga actually helped a lot too. Stretching my calves, hamstrings, and quads and doing hip openers in the morning before work really helps my legs and feet feel relaxed and loosened up, and that gives me more energy and less pain later on.
[cuiu234] (score 1, diepte 3 OP) I do!! I run the shoe inserts through the laundry with everything else (kinda deforms them but they bounce back) and go through baking soda like shit through a goose. Someone recommended antiperspirant on my feet - trying that today (but nothing with that aluminum thing that interacts with sweat to stain my babies).
[cuirb8n] (score 1, diepte 1) Stretch your calves and achilles before getting in the car. I usually do it 2-3x a day during work.
[cuiktti] (score 1, diepte 1) Changing position is key to ergonomics. Always putting strain on a joint can cause damage. Switching legs is the best for when your standing.
[cuih74e] (score 1, diepte 0) New balance walking shoes + compression stockings do the trick for me , I have a pair of mw411 currently they are the best I have tried so far
[cuijvmd] (score 1, diepte 0) I went to a shoe store that also makes custom shoes, does shoe repairs, and spends time with each customer taking measurements and properly fitting the shoe to the foot. My steel toe safety shoes that I got from them are the most comfortable I've ever owned, so that's what I wear.
[cujq9kg] (score 1, diepte 1) Shoes with heels are bad. You're going to shorten your Achilles tendon by wearing heels all day, which will lead to loss of range of motion. Maybe not a big deal if you're not an athlete or interested in fitness, but just something to keep in mind.
[cuirsph] (score 1, diepte 0) **Where did you get those stockings and where can I get some?**

Our chain has something called a Kango... Basically it's like a standing stool that acts as a third leg. When you sit on it, it still looks like you're standing, but it takes a lot of weight off your feet. Way too expensive unless corporate pays for it though: https://www.pharmasystems.com/index.php?route=product/product&product_id=635
[cuiu4ba] (score 1, diepte 1 OP) Hahaha, yeah I'd be surprised if corporate would pay for that. They get fussy about an extra $10 if you stay an hour later (no way am I leaving our best tech alone with the one who's only been there a *month* and barely knows how to do production!).

The socks are made by [nabee](http://nabeesocks.com). I've got a pair of all their men's styles...gotta match the rest of my outfit! ;)
[cuiv6ub] (score 1, diepte 3) hey I worked for SDM! I'm back to school for 3rd year pharm now but I see my self being a future SDM pharmacist and maybe associate! :)
[cuj89f3] (score 1, diepte 1 OP) The real reason you don't skip leg day! But in all seriousness, that makes sense, stronger leg muscles --> shit's gonna pump more effectively --> less soreness/swelling.

By working out do you mean like resistance training/weights, or cardio? I can see how both could help.
[cuj55hx] (score 1, diepte 0) I got moved to a less busy store. New store does less than half of what I was used to, haven't been running around like crazy, and my feet don't hurt!
[cuj86tt] (score 1, diepte 1 OP) :^* thank you.
[cujjud1] (score 1, diepte 0) I'm an avid hiker and also walk a lot, and I really believe that this helps me tremendously. 

I use a step counter and typically walk between 10 to 20 k steps (4.5-9 miles) depending on census and what shift i'm working. I'm tired at the end of the shift but its not a big deal because its common for me to walk/hike that much or more.

=== THREAD 1o7xb2t ===
SUBREDDIT: r/cna
DATUM: 2025-10-16  SCORE: 12  REACTIES: 32
TITEL: Are Crocs good shoes for work?
POST (source_id=post):
I am a newer Night Shift CNA (about 6-7ish months) and I've been seeing a few of the CNA's and even Nurses wear Crocs as work shoes and I'm debating on getting a pair myself just in general. I've been wearing the same work shoes for almost a year now and the arch support and comfort is starting to go flat. 

I was just wondering if any of y'all wear Crocs for work and if so are they any good compared to other shoes? In my mind they're just like sandals or water shoes but maybe that's just because that's where I mainly seen them worn.

I just know my shoes are on their last string of life it feels and I need something new but not bank braking.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njr3cwa] (score 25, diepte 0) Crocs are very slippery on a wet floor zero ankle support
[njqy5sx] (score 11, diepte 0) Yeah, I’m guilty of using crocs. I just like how easy it is to wipe them down when they get dirty.
[njqx7dx] (score 10, diepte 0) nooo that’s gross
[njryuj4] (score 10, diepte 0) No arch support. Slippery when wet. Where I work, we are required to wear sneakers as part of our uniform. I now use my crocs as slip ons when I’m running errands or take my son to school. Honestly, for 50 bucks, they are crap
[njqx3bf] (score 8, diepte 0) Crocs aren’t my favorite due to the lack of ankle support.
[njr0fk4] (score 6, diepte 0) I have terrible feet pain wearing anything, but crocs ive spent tons of money trying different types of shoes like hoka and all sorts, but crocs I can wear 16 hours and my feet dont hurt
[njrrx7z] (score 4, diepte 0) Every once in a while I wear crocs but definitely not everyday. I find them to not be super supportive
[njqyt4i] (score 3, diepte 0) I got a pair of Brooks and love them. I've thought about crocs, but the lack of ankle support has turned me away.
[njrai33] (score 3, diepte 1) I spent like 150 on freaking on clouds at first they where okay but those shoes literally messed my right foot up a lil i have a callus on the bottom of my right big toe to the point it hurts worst 150 I ever spent ill just go back to my new balance
[njralzw] (score 3, diepte 0) Used to be vehemently anti-croc, but since starting in the hospital it’s pretty much the only shoe I wear tbh. Just so convenient. Just hose em down every now and again. They can get funky if you don’t.
[njrzb5t] (score 3, diepte 0) Crocs are all I wear..
If you don't want them with holes, you can buy "medical work shoes" off of Crocs website.
[njyezmp] (score 2, diepte 1) Plus they just skip on and slip off and re comfy but no they are horrible for you
[njrdbf4] (score 2, diepte 0) I dont think so!! I have non-slip sketchers & they dont budge in the shower room, whereas my trainers have slipped with their crocs on while showering. Ive seen too many close calls and it was because of the crocs in the shower room.
[njrfov2] (score 2, diepte 0) IMO, no. I have to do a lot of rushing and I can’t do that properly in Crocs. But I understand why so many in our filed wear them and would never prohibit my staff from wearing them.
[njvsknl] (score 2, diepte 0) I LOVED wearing crocs to work. No pain even after 16 hours straight. A lot of facilities ban them, though.
[njx8nie] (score 2, diepte 0) Crocs can be a sanitary issue. Old coworker of mine had a resident poop on her croc while they were standing to wipe. Yes she had socks on BUT it can be an issue (blood, saliva, urine etc ). I did 100% laugh because management warned her to not wear crocs because of that and she didn’t listen
[njyokll] (score 1, diepte 1) EXACTLY. so easy to clean
[njsc0ge] (score 1, diepte 0) I am not a fan of Crocs. I just bought a pair of Hoka Solimar and they are the comfiest shoes I've ever worn.
[njsfcn1] (score 1, diepte 0) Crocs work the best for me but I also have wide feet that are almost completely flat. I tried them because I was tired of ruining sneakers doing showers and I never went back.
[nk3lnqk] (score 1, diepte 1) YES! my feet are wide and flat and theyre the most comfortable shoe ive ever worn
[njsh0lg] (score 1, diepte 0) I like crocs but I could never use them for work. I use crocs for light distances like taking the garbage out or a quick run to the store
[njst2f8] (score 1, diepte 0) i personally wouldn't wear crocs since they seem too slippery. i wear adidas to work and my feet feel fine after a shift. for clinicals, i wear cloves, and they are fine to walk in, but not as well-fitting.
[nju74r9] (score 1, diepte 0) I'm an RN, but totally have worn crocs, but don't like the holes in the top.  And my feet sweat a lot, so i sound like I am farting everywhere I go.

There are crocs that have only side vents may reduce your risk of nastiness getting on your feet.
[nju7lhs] (score 1, diepte 0) I have a pair of water proof, anti slip crocs. They work great for me as a hospice CNA where I mostly give showers all day.
[njujhub] (score 1, diepte 0) I wear the work crocs w no holes and extra grip at a SNF and I like em, waterproof and wipe able
[njum6ii] (score 1, diepte 0) Personally, they are not my go to. I prefer typical closed toe shoes with support. They provide better protection and security. For showers, I use rain boots. However, it is honestly a matter of personal preference.
[njvrigp] (score 1, diepte 0) me personally i’m one of the smaller aids at my job (115 lbs) and i can’t use crocs!!!! when transferring residents i need good grip on the floor for my back  foot and crocs don’t provide that for me
[njvs303] (score 1, diepte 0) get something that will actually support your feet or else you’ll be hurting
[nk3lsff] (score 1, diepte 1) But honestly how is that different than any other shoe? Its significantly easier to take a sani wipe to a croc than have to pay another $150 to have a back up shoe while you put yours in the wash hoping they dont shrink
[njxdgzw] (score 1, diepte 0) Im heavy 250lbs, so after a few hours they completely compressed and I had no support. My feet started to hurt and that was the last time I wore crocs to work. I personally go with Hokas, also the Vans ultra range VR3. I know some of my smaller coworkers love them but I just can’t. Also many of those same coworkers have fallen by rolling their ankles because of the lack of ankle support.
[njxxgfa] (score 1, diepte 0) The holes in healthcare to me is a BIIIIIGGGGGGG no because bodily fluids. Absolutely not
[njyj722] (score 1, diepte 0) I use the nursing crocs with no holes. The amount of times I’ve rinsed bodily fluids off them is enough to justify wearing them. I do about 7k steps a night in them and my feet don’t ache. I have Hokas but I’m afraid of them permanently smelling like pee
[njym2yt] (score 1, diepte 0) I wouldn't personally.
[njyoh0d] (score 1, diepte 0) people will say it's "gross," but i'd argue that crocs are INCREDIBLY hygienic. you can wasn your foot, wash your crocs, and get new socks. if you get anything on your sneakers, you're SOL and have doodoo shoes for the rest of the shift. 🤷🏻‍♀️ the job i just left banned crocs and i was so sad. crocs and doc martens are the only shoes that dont hurt my feet and/or knees.
[njyotz7] (score 1, diepte 0) IMO no. I would rather go with a good tennis shoe with a leather upper. You can always waterproof them.
[nk0y4r5] (score 1, diepte 0) I would say no, at least not for me because I am constantly tripping on them, I am a cna and use the sketchers slip ons, they are really comfortable.
[nk16b2y] (score 1, diepte 0) Personally, I’m anti Crocs for work in clinical care. They have holes in them which makes me feel like my socks would get wet during showers. Even worse, I’m always paranoid that some bodily fluid would get through the holes and soak into my sock. On top of that, if there’s any chance you’ll come into contact with needles, the holes make it so that you would have a higher chance of a needle stick. Also, they aren’t made for arch and ankle support which is what you seem to be looking for. 
I love my crocs, especially because they let my feet be spread out, but overall, not for work. I have heard that Danskos are good for arch support, and they are made for nursing, so I would look into those.
[nk1cf53] (score 1, diepte 0) Absolutely not! They're a fall risk, they have no support to speak of, and they're full of holes which increase the risk of needle sticks, having biohazards all over your feet, etc.

I've sworn by K-Swiss for decades. lol. They're not dreadfully expensive, the leather ones are both protective and easy to clean, and I'm not walking home with bodily fluids in my socks.
[nk2fxow] (score 1, diepte 0) theyre great especially for giving showers , i recommend the ones with no holes
[nk2kiij] (score 1, diepte 0) I need arch support and Crocs just don't do it.
[nk2qlsl] (score 1, diepte 0) I wear $40 S sport shoes from Target. Great traction, arc support, and they are machine washable.
[nk3lc74] (score 1, diepte 0) Honestly as a flat footer, crocs were my most comfortable shoe… i bought the non slip kind and also my most non slippy shoe too. I hate that so many places arent allowing them anymore. Easy to clean and change if needed
[nk7z6mm] (score 1, diepte 0) I don’t recommend crocks simply because they are open and any amount of blood, urine or any other body fluid that spills on your feet will get on you and that’s just…eww… however I do believe there is a brand of shoes that are like crocks that are completely closed.
[nkc2w35] (score 1, diepte 0) Crocs came out with a shoe specifically made for working in jobs like healthcare. They don’t have the holes in them, water resistant, slip resistant, and have a thicker material. They are called Bistro Work Clog. I wear mine every day
[nkelswb] (score 1, diepte 0) Check the dress policy where you work. Particularly in rehab crock are not allowed.

=== THREAD 9ccuhi ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2018-09-02  SCORE: 17  REACTIES: 32
TITEL: Blew out my pair of Danskos after a few weeks. Suggestions for someone with small feet (6.5 Womens), constant movement, and on a budget?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e59w5n2] (score 15, diepte 0) Contact them, their shoes shouldn't fall apart like that.
Been wearing them over 12 years and only had one pair that fell apart before the 2 year mark. I contacted them, took pictures and they sent me a free replacement pair.
[e59rny0] (score 7, diepte 0) How in the hell?  I’m a civilian now but still rock the Danskos.  My last pair held out for six years, with the heel grounded to a near 45 degree angle.  Were you walking in Lava?

Vans does a pretty good kitchen shoe, I hear, but I’ve not tried them.  You could go with Croc’s, but you might have to kick your own ass in the process.  Best of luck!

Edit: maybe not the Vans.
[e59v8f1] (score 5, diepte 0) I would personally say ditch the Danskos and seek out Sanita clogs. Since Dansko started manufacturing their own clogs (around 2007 if I recall correctly) the quality has changed even though the price hasn’t. Danskos are garbage now, in my opinion. Sanita is as comfortable as the old Dansko, and holds up a lot longer.
[e5a075s] (score 5, diepte 1) For a second there i thought you said Santa Clogs.
[e5a2zsi] (score 5, diepte 0) That's either not a few weeks of wear or it's a *gross* manufacturing defect that falls under their warranty. Get them replaced from the company.
[e59tk5p] (score 4, diepte 1) Just a glance at the comments section of the "KS" model from Vans makes it seem like they aren't a good choice for a kitchen shoe. But I haven't actually tried them, I just got pumped when you said Vans made a show for kitchen workers.
[e59us65] (score 4, diepte 2) That could be the case.  The cookies I knew who were talking them up were general Van enthusiasts, so there was probably a bias on their part.
[e59wyes] (score 4, diepte 3) Also looks to be nothing more than canvas, much like the classic Vans model. Not much protection there it would seem. I'm sure they were biased in their opinion.
[e59wej3] (score 4, diepte 0) I had these shoes for crews. Cost 60 but they were 100% leather and those things survived 3 years at McDonalds and only died after 6 months at Olive Garden when a busted grate ripped a seam open. Waterproof beauties.
[e59xikf] (score 3, diepte 4) I have Vans, but not they KS model.  They’re comfy, but I could definitely see how they might not be great for standing for 10 hours at a time.  I officially retract the reco but continue to admire you all for your work.  Y’all the real heroes, and much respect.
[e5a47m7] (score 3, diepte 0) Mozo Mavi for womens. Not on a budget, but durable and lasting from my experience as well as coworkers. I’ve got the men’s equivalent and they’ve lasted longer than any other kitchen shoe so far.
[e5a5a9v] (score 3, diepte 0) Crocs
[e5a78n8] (score 3, diepte 0) Is your kitchen's floor made of razor blades and gravel?
[e59pvb5] (score 2, diepte 0) Birkenstocks
[e5aagc9] (score 2, diepte 1 OP) I work in a busy bakery and I run around the kitchen a lot multi taking. Most comments say that my shoes are probably a decent so I'll see if I can get a replacement pair!
[e59sm1n] (score 2, diepte 0) My personal favourite has always been sika. Perhaps on the more expensive side. But totally worth it for the quality you’re getting.
[e5aw2fc] (score 2, diepte 1) Second on the Sanitas. FOH here but after breaking them in and a month of a lot of OT I realized I should’ve made the purchase much earlier. Also check for pricing on amazon, got a sweet deal there.
[e5aahyy] (score 2, diepte 1 OP) Thanks I'll try that before investing in any new ones since most comments say that mine might be a defective pair
[e5bkvyn] (score 2, diepte 1) Sweet, down voting my suggestion.  Love ya too!
[e5a6m52] (score 2, diepte 0) Croc Bistros
[e59qib5] (score 1, diepte 1) Or even the cheap Chinese rip-offs are good for 6-12 months.
[e5aj9ck] (score 1, diepte 1) I bought 2 pairs of the KS model, both pairs fell apart in less than 3 months. Don't waste your money.
[e59vqyp] (score 1, diepte 0) SAS Shoes are great and last a couple of years. Not cheap but a good investment.
[e5ai5dj] (score 1, diepte 1) A few years ago they changed their sole manufacturer and they definitely do not hold up as well as my older pairs. However they do still repair or replace them!
[e5a1r10] (score 1, diepte 1) Seconded. Been wearing SFC for years now. They are comfy, they last, they are very solid on wet and greasy floors, plus they make them in pretty much every style out there and they are not expensive. Worth checking out for sure.
[e5a8zl5] (score 1, diepte 2) I get a 60$ shoes for crews called the defender. All leather, comfortable, non slip, and steel toe. A pair lasts be about a year to a year and a half.


I always recommend that if the shoe you’re buying, regardless of brand, has an option for steel toe, you should take it. I’ve seen a guy had a hot box fall on his foot and break bones when I was younger. That was about 11 years ago. Since then I’ve always bought steel toe.
[e59xr46] (score 1, diepte 0) I'm not a huge fan of Wal-Mart,  but they have a good selection of work shoes for people in the service industry.
[e5a4udw] (score 1, diepte 0) New Balance 420v3, $80 on CrewShoes. You get what you pay for.
[e5ajiub] (score 1, diepte 1) Honestly they're great. Had to superglue the tread back on but mine are approaching the two year mark with no sign of breaking anytime soon. Affordable, comfortable and durable.
[e5a8z7n] (score 1, diepte 0) So they aren't "Dance-gos" TIL
[e5e7te4] (score 1, diepte 0) Now, I know this may sound a little sexist, but I give the same advice to everyone.  Look for nurses shoes, they will have more types available, they are meant for long shifts on hard floors, and they are normally non-slip.   Now, since you have the feet that an average nurse might have you might have even more options than kitchen shoes for women.   I hope this isn't offensive, I don't think it is but making gendered statements is risky in this age.
[e5ewrs6] (score 1, diepte 1 OP) No not offensive at all! Definitely some advice that had insight to it! Thank you

=== THREAD 1ae7qmr ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-01-29  SCORE: 40  REACTIES: 32
TITEL: LPT - If you're BOH, wear two sets of insoles and thick socks.
POST (source_id=post):
To help with foot fatigue!  I heard this years ago and it stuck with me, especially if you work in an environment with concrete floors - this will help with foot pain and knee issues.  Providing yourself with as much cushion as possible is a huge quality of life improvement.  Usually kitchen shoes have a good insole, but if you slap an extra insole on top, like a cheap drugstore insole, will pay dividends down the road.  Thick socks are not for everyone and can be a bit sweaty, but any cushion you give yourself may give yourself a few extra hours a day of work without having to worry about foot/knee pain.

Cheers chefs!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kk6dzni] (score 53, diepte 0) Let me tell you the good news about ✨compression stockings✨

I used to get horrible pain and swelling in my feet that supportive shoes and insoles could not fully help with. And then someone told me to try compression stockings, and it's an absolute game-changer. It keeps all your blood and fluids and shit from pooling in your feet if that's an issue for you. I also try to do an epsom salt foot bath with tea tree oil once a week, which helps with odor/fungus as well as pain and swelling.
[kk6qv2t] (score 19, diepte 1) Compression socks are a secret weapon for surgeons too.  Absolute must-have if you’re working on your feet for long stretches.
[kk6l0c8] (score 14, diepte 0) just attach some anti fatigue mats to the soles of your soles /s
[kk71h9i] (score 14, diepte 0) The biggest LPT is to not be overweight. 
Call me an asshole but having extra weight on your feet doesn’t help. 

Also stretching and exercise besides standing helps stop fatigue. 

Putting a band aid on a problem won’t fix it.
[kk699qh] (score 10, diepte 0) Also foot rollers of any kind are a life saver for when you get home.
[kk6j7ub] (score 8, diepte 0) Just get actual clogs. With wood insoles. Sika. Nothing else is necessary.
[kk6l7sb] (score 8, diepte 0) Wool socks and birkenstocks did.it for me. I needed support more than cushioning.
[kk6oz3m] (score 7, diepte 2) no i need that on the bottom so I can glide across the floor and do a shitty moonwalk
[kk6n4ed] (score 6, diepte 1) Greasy side up of course :)
[kk80plo] (score 6, diepte 1) Being overweight doesn't help but this is such a bad take. Your spine is directly affected by your feet, aka standing all day. Your foot comfort and support can directly impact your lower back and vice versa. Your feet can hurt from a million other reasons related to this line of work that have nothing to do with your BMI.
[kk85e7h] (score 4, diepte 3) In your anecdotal experience, not OP and not everyone who complains that their feet hurt on the job in the kitchen.
[kk6j5vb] (score 3, diepte 0) Compression also
[kk6vean] (score 3, diepte 0) I can't even feel my toes with two socks.
[kvhhd32] (score 1, diepte 1) Unless they make csa clogs, I’ll pass.
[kvhla1i] (score 1, diepte 2) They do.
[kk6pphk] (score 1, diepte 0) don't forget the talcum powder :DDDDDDDD
[kk70k7a] (score 1, diepte 0) I always did this in FOH too. Turns out selling shoes at Sears in high school has one benefit. I don't fuck around with shitty shoes. Always buy an anti fatigue insert and yes, double socks. My last kitchen shoe that is now my everyday boot is a pair of Blundtstones. I swear by them.
[kkabo2r] (score 1, diepte 3) Hey asshole, I'm underweight and I have to wear compression socks
[kp6qepd] (score 1, diepte 4) Congrats?
[kk9sp13] (score 1, diepte 3) This is just blatantly false, lmao. Bet you don’t even have a brother. Humans were’t built to spend 10+ hours a day standing on concrete. We were built to lightly jog on soft soil. Even fit people develop foot and back problems after decades of manual labor in that environment. There’s a reason line mats and feet pads exist. OSHA wouldn’t have a full [page](https://www.ccohs.ca/oshanswers/ergonomics/standing/standing_basic.html) for it if it wasn’t a thing. Being overweight certainly exacerbates those problems, but isn’t the source.
[kk9vcfh] (score 1, diepte 1) I try to spread the gospel at work about strengthening your back with Pull-Ups and Deadlifts. I’m the only dude on the line whose back doesn’t hurt and that’s why.
[kk79ywf] (score 1, diepte 0) I got an extra insole (that's pretty thin), and while it does feel cushiony to put on top of the other one, it makes my feet slip out of my shoes. How do you prevent that?
[kk7ttpe] (score 1, diepte 0) What should I do about this foot fungus?
[kk7xyvh] (score 1, diepte 0) I do a good pair of dr scholls, and then a cheap pair (that don’t last as long) on top. And wear Nike dry fits socks, keeps your feet a whole lot dryer
[kk8o24x] (score 1, diepte 0) Pussies, just walk on wooden clogs
[kk8qtj6] (score 1, diepte 0) Just the thought of wearing 2 pairs of socks at the same time is making me want to die.
With 2 pairs of socks and 2 pairs of insoles, do you have to buy shoes that are 3 times your normal size...?
[kk8xbb7] (score 1, diepte 0) Arch support insoles and padded compression boot socks.
[kk9dg3z] (score 1, diepte 0) Compression socks and firm soles that actually provide arch support (“orange” insoles are the best)
[kkaz48c] (score 1, diepte 0) Or just get quality insoles and socks. I wear steel toed boots 12-16 hrs a day, 7 days a week. Good socks, a solid set of insoles with good support, and I literally never have foot issues. I also spend most of my day walking on concrete, dirt, mud, etc.
[kkb4yyt] (score 1, diepte 0) Hoka. Bondi. No need for all those insoles. Pair these with compression socks and you're good to go.
[kk8im8c] (score -1, diepte 3) You went through a lot of trouble to ignore the biggest and easiest connections to standing for a long time causing back pain and that is prolonged poor posture and muscle strain, which are both made worse by uncomfortable/tired/sore feet. Instead of calling your personal expert you could have just used Google to perform this simple fact check with information you can find from the Mayo clinic as well as any spine specialists. 

Standing all day, especially on a fully hard surface like concrete that has no flexibility or give, puts excess strain on your feet, which can translate to foot, knee, hip and joint pain. These issues then compound into stressing and straining your back muscles as you compensate for the pain of continuing to stand as well as affecting your posture which makes it worse, specifically lower (lumbar) issues. 

Incredibly insulting that you chose to call me a liar and fat instead of being able to put two and two together, that properly protecting your feet from unforgiving kitchen floors will save you unnecessary muscle strain and fatigue and as such will help save you from lumbar issues.
[kk8juv0] (score -3, diepte 4) Aww did i hurt your feelings? Mate i worked hard labour, i worked yard work and i went back in the kitchen... i have no back pain. I guess you dont get no breaks but i will die on this hill and dont care. Working in a kitchen has been very light on me. And i will remind you again that you mainly said that feet "feet" are causing you back problems....

Give me a break
[kk8ff8c] (score -4, diepte 2) im sorry, im lucky to have a physiotherapist as a brother, and i saw what you wrote called him he told me

weight is one of the major things that will strain your body and eventually will hurt the spine etc. he even laughed about the notion that standing on your feet hurts your back. if you are overweight yes it will hurt your back, if you carry something yes it will hurt your back.

i can stand for years and never have back problems, maby you should lose weight?
[kk85a4t] (score -6, diepte 2) But everyone complaining is in fact overweight lol

=== THREAD 13ur9lq ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2023-05-29  SCORE: 10  REACTIES: 32
TITEL: Does anyone else here suffer from plantar fasciitis?? Is there literally anything you can recommend to make work more bearable?
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jm20u9w] (score 21, diepte 0) When you have time,  roll your foot across a tennis ball with pressure (like on the floor when you're sitting,  press your foot on it and roll it) It's the only thing that will help,  also you'll need arch support insoles for a bit if not forever.  

You'll have to do the tennis ball exercise as much as possible and eat ibuprofen.

Luckily,  if you take care of it,  it will go away,  but you'll have to work at it.
[jm20m83] (score 11, diepte 0) If you have health care, go see a podiatrist. Regardless, get some cushioned arch supports. Get a couple of lacrosse balls or baseballs and roll them under your feet to massage them out in the morning and evening. Stretch, stretch, stretch your calves and hamstrings throughout the day. PF has to be actively managed.
[jm2azf4] (score 9, diepte 1) This is a good one. Also, I discovered filling a straight-sided bottle with water and leaving it in the fridge, then putting it on the floor and rolling it back and forward with the sole of my foot helped, too.
[jm2869e] (score 7, diepte 0) I’ve had three rounds of cortisone shots into my heels. The first two helped for about a month each. The third has kept me going for about 3 months now. I have PF braces that I wear at night plus orthotic inserts. Also I stretch my calves as often as I can because that stretch also works the plantar fascia. 

I work 6 days a week, 60-70 hours per week. I couldn’t do it without my podiatrist.
[jm28fi6] (score 6, diepte 0) Do stretches for for your hamstrings. Lean against a wall with your legs straight and heels down, and then bend your knee. Also, put your ball and toes on a step and drop your heels. These helped me immensely!
[jm2so01] (score 6, diepte 1) Stretch the muscles the opposite way too by pointing your toes. Doing both has made a world of difference for me. I used to get home and be in so much pain after a full shift.
[jm216rs] (score 5, diepte 0) Danskos gave me PF. I switched over to sketchers with gel inserts and did a alot of stretching and it went away
[jm2sjpy] (score 5, diepte 0) Hoka shoes in the kitchen, Hoka shoes outside work, Hoka recovery slides/slippers/sandals at home. Dr scholls PF inserts in every shoe that aren’t Hokas. 
Stretch every day and roll on tennis balls, ice bottles, basically anything when you can. Never walk around barefoot and throw away shoes without arch support.
[jm2c0nk] (score 4, diepte 0) Foot strengthening exercises and natural foot shape shoes with no heel lift.  Wore custom orthotics for years and ultimately just made things worse.
[jm20x55] (score 3, diepte 0) Yeah man I just recently learnt what that was. I just figured my feet hurt more than others. I’ve learnt some stretches for my feet and a warm soak is good, I use a menthol ointment and covered in socks for bed
[jm2bjsq] (score 3, diepte 0) Takes some time to get used to wearing these at night, but they really helped me 


[Strassburg socks](https://images.app.goo.gl/Sdt2SfZkfjcDVL6x5)
[jm2fnaj] (score 3, diepte 0) Rigid arch support and rolling your arch on a frozen water bottle

Edit: went to the podiatrist for mine and he sold me Powerstep Pro insoles. They were great and lasted me about 6 months doing 20k+ steps a day. I buy them for all my shoes now.
[jm2gxq8] (score 3, diepte 0) You need to stretch every morning , your calf as well as your hamstring and toes 
What helped me, every morning I step on an elevated item, could be a rolled up towel, ball of your feet up, heel on the floor.  Hold for 20 seconds do that 3 times each side
[jm2kbft] (score 3, diepte 0) Shoes with no heel and no arch support, like Vans or Chuck’s, work for me. YMMV.
[jm2mgu8] (score 3, diepte 0) Yes. And as everyone has mentioned here, stretches regularly really help!
[jm2txf0] (score 3, diepte 0) Remember to keep a healthy relationship with painkillers. Even tylenol and advil can destroy your liver if you take too much regularly. Doubly so if you drink at all. My dad says the tennis ball under the foot works great and we have a special foot "rolling pin" thats just a one inch dowel in front of the chair he sits jn jn the evening. He just rolls his foot while he watches the big bang theory with my mom. God i love that guy
[jm3j3q6] (score 2, diepte 2) I did this, but put it in the freezer.  Did it before work and after.  Also make sure you have good shoes and insoles.  I replaced the one stock insoles with dr scholls plantar faciitis ones.  Feet are much better now.
[jm2g4bp] (score 2, diepte 0) I purchased a pair of doctor scholls insoles.   Took about 2-3 shifts to get used to them but now….. game changer.   My feet feel fine after 10-12 hour shifts.   Meijer, Walmart and Target all have the foot mapping machine in my town.  $50 we’ll spent.
[jm2lxrf] (score 2, diepte 0) Compression socks help also, PF sucks though. Good support shoes. Insoles. And stretching.
[jm2nir7] (score 2, diepte 0) Calf knots can feel like plantar fasciitis and are easy to work on.  
Stretch your calves- I like to stand on a curb and get each one individually.  Do a couple rounds of 30sec stretches on each side.  If you have a foam roller, roll your calves out including on the sides.  You can use a lacrosse ball for that too. There are videos on yt for how to do it effectively.
[jm33j4w] (score 2, diepte 0) Definitely get some custom insoles dude. It's expensive but worth it to not be in pain every day.
[jm3lxsz] (score 2, diepte 0) In addition to everything already mentioned, K tape. Search on YouTube how to apply it for pf pain.
[jm3nr0o] (score 2, diepte 0) Chef here and long time pf sufferer 

Drink more water. That's the true root of the issue, believe it or not.  Pf is like a Charlie horse that travels down your leg.  The tendon in the foot is the end of the line so your pain just lives there. Stretches help, too.

Get some good shoes and replace them 2 or 3 times a year.  If you work as much as I do, it's non-negotiable. I use Dr. Scholls.

I use these things called "strutz". They wrap around your foot over your sock and massage the tendon all day while you work. I got them at Wal Mart. I think they are like 15$. I replace them often as well. 

They are uncomfortable at first. Wear them as long as you can stand it. Eventually, you won't feel them. 

I tried many things and nothing worked but these do. I've been using them religiously for years now, and I'm relatively pain-free. I used to limp every night after work and dread getting up every time I sat. It's a huge difference. Good luck.
[jm3t31x] (score 1, diepte 1) This! If your health insurance will pay for it, see about getting fitted for custom orthotics while you're at the podiatrist. They made a huge difference for me in pain management, plus they're sturdier and last longer than the kind you buy at the drug store.

I'm also a huge fan of using kinesiology tape for support and pain relief. It's not bulky like a brace, and you can wash it and it'll stay in place. I buy it for cheap on amazon – don't bother splashing out for a name brand version, they mostly all work the same. 

I had problems with PF as well, it sucks balls. You'll need to be proactive about caring for your body, but honestly it's a good habit to get into anyway. This industry is absolute hell on our bodies, and you need to be preventative in taking care of yourself – it doesn't get better as you age.
[jm40dc6] (score 1, diepte 3) As mentioned above, tennis ball, ice (any form) but I also recommend hot Epsom salt foot baths.

Look up some good calf stretches, too.
[jm2d472] (score 1, diepte 0) My partner has this problem as well. Your local supermarket/grocery chain should have little sleeves for your foot that you can wear with your shoes as support. You should also be able to find boots that you can sleep in to help keep your foot stretched out.
[jm3if4p] (score 1, diepte 1) This is spot on
[jm3el7e] (score 1, diepte 0) I wear Dansco clogs and haven’t had a foot issue since. The first week was murder, but I’ve been golden for years since then.
[jm3ij0n] (score 1, diepte 0) I had steroid injections into my heels to fix this issue. Not the most pleasant thing...
[jm3x3r3] (score 1, diepte 0) https://youtube.com/shorts/y47KuMBStvg?feature=share

https://youtube.com/shorts/DeFCANi58bc?feature=share

I stretch my feet in the morning before ever getting out of bed. I use an old gift card, not a spoon though.
[jm485aw] (score 1, diepte 0) One more suggestion that’s unfortunately something to purchase but maybe ask around if anyone you know has one already: accupressure mat. It’s a bunch of small plastic spikes that are sharp but just enough that it doesn’t hurt too much. You stand on it barefoot when you’re at home. Stimulates all your nerves and blood flow to the area. It gives me short term relief for PF… in it right now so idk the longterm.

