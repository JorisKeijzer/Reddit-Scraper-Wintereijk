# Label-batch batch_0210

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
Schrijf het resultaat naar `batch_0210.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: eieob5, 4sxlry, 1x35c1z, bcxbda, 1mj3pvy).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD eieob5 ===
SUBREDDIT: r/Frugal
DATUM: 2020-01-01  SCORE: 26  REACTIES: 50
TITEL: Never cheap out on shoes?
POST (source_id=post):
I've always cheaped out on shoes. I've always bought 20-30 dollar sneakers from Walmart or K-mart. They feel fine, they last about a year, then I throw them away. The one time I bought more expensive Reeboks they just completely fell apart in about a month. It was ridiculous. Now, if they lasted longer or they felt better on my feet I might change my mind.

Why kind of shoes do you get that are more expensive and much higher quality?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fcpcj0x] (score 30, diepte 0) My inlaws are farmers and they buy the shittiest, cheapest rubber boots they can find. Thy are always falling apart or have holes. 

I buy really fricken expensive CSA-approved steel-toed thermal rubber boots bc I need them for work to meet safety regulations. Mostly I use them around my acreage. 

My inlaws literally walk through liquid cow shit with holey boots bc they’re too cheap to buy high quality boots like mine. They probably spend the same amount of money as me in the end (go through more pairs than I do bc mine last years). Plus, they don’t have the added safety protection. 

Smh, I just don’t understand their reasoning....
[fcpbrs7] (score 23, diepte 0) I’d say that this advice is mostly for people who work on their feet—retail workers, nurses, machine workers, restaurant employees, etc. Good shoes now can save many people from terrible back or joint issues later.
[fcpbvde] (score 17, diepte 0) I walk about twelve miles a day for my job. Cheap shoes don’t even last me two weeks so I need good shoes. I’ve found that leather shoes are far and away my favorite. They last forever and they are comfortable. My favorite brand it Timberland. I just went to Famous Footwear and got a buy one get one 50% off, a couple months ago. It was the deal of the decade.
[fcq7mxi] (score 8, diepte 1) Just buy them shoes, bro.
[fcpcoky] (score 8, diepte 0) There are some things that are more expensive in the long term if you cheap out in the short term, and footwear is one of them. For example, cheap shoes can lead to pinched nerves that last a lifetime and require expensive orthotics. I bought ski boots on sale years ago, wore them one season, and have been dealing with a pinched nerve in my foot and orthotics at about $100 every few years ever since, not to mention the need for me to buy more-expensive shoes because of that pinched nerve. Other side effects of cheap shoes could be headaches and backaches from the way you walk in unsupportive shoes, blisters, and even not getting the psychological lift you get in well-made shoes vs the slovenly way we can feel in old kicks.

Shoes are one of the few things I buy new.
[fcpfn1h] (score 7, diepte 0) "Always buy nice stuff that goes between you and the ground"
Tires, shoes, bed.
[fcqt27g] (score 6, diepte 2) No. Good boots cost $240 here. Remember I said they’re farmers? They’re worth millions.
[fcpden9] (score 4, diepte 0) I’m in hospitality and work 10+ hour shifts. Ascent shoes have saved my back (and sciatica!). Paid about $120 AUD a pair, and I’ll get a good year out of them. I tried working in cheap shoes and just found that it physically destroyed me.
[fcpeb2s] (score 4, diepte 0) "A really good pair of leather boots, the sort that would last years and years, cost fifty dollars. This was beyond his pocket and the most he could hope for was an affordable pair of boots costing ten dollars, which might with luck last a year or so before he would need to resort to makeshift cardboard insoles so as to prolong the moment of shelling out another ten dollars.
Therefore over a period of ten years, he might have paid out a hundred dollars on boots, twice as much as the man who could afford fifty dollars up front ten years before. And he would still have wet feet" -Sam Vines theory of economic injustice *Men at Arms*
[fcsw3qw] (score 4, diepte 1) I include bras where applicable
[fcqsxy4] (score 3, diepte 2) Canadian Standards Association
[fcrynfw] (score 3, diepte 1) Can we please stop posting this for god's sake?!? I know you have good intentions but I don't think there is anyone who hasn't seen this by now. It's definitely a meme at this point. As soon as the word shoe shows up anywhere on this subreddit it's guaranteed this will be unironically quoted in the comments. Surely I can't be the only one to notice  this? 

/rant 

Maybe I just spend too much time on reddit.
[fcq7s13] (score 2, diepte 0) it all depends on what you arw going to use them for. for Christmas me parents bought me a nice pair of hiking boots as i was doing a part time job as a dog walker for family friends. three years later and using them shoes in all sorts os weather and situations they are still in amazing and showing very little sign of wear and tear. so if u are on ur feet a lot definitely invest in a good pair. think mine are gelert ones
[fcqajt3] (score 2, diepte 0) Dansko clogs.
[fcrc4ys] (score 2, diepte 0) I think there's some confusion here about expected lifespan of shoes. If you only have one pair for everything and you do a lot of walking and running, then those shoes probably should be replaced within 6 months to a year. Winter boots and dress shoes should last at least several years because there is less wear and tear and/or they are just built more sturdy.
[fcr4f04] (score 1, diepte 1) This is so true! And those problems can show up in your 30s and 40s, not just in your 60s and beyond. Not worth it to go through hell. Buy decent footwear.
[fcq7oyn] (score 1, diepte 1) What is CSA?
[fcpcvw2] (score 1, diepte 0) Like someone said before, it depends on what you’re doing. Sketchers sometimes lasted for me, sometimes not. New Balance worked better for a general sneaker/semi-athletic shoe. I go backpacking and bought some good Keens and they were very comfortable and $140 a pair. They lasted 2 years of hiking about 6 or 7 treks a year plus semi-regular wear when I was on my feet a lot. I still end up going back to a pair of army boots like Danner because I can get 3+ and the boot is still in tact but the sole is nearly gone, also for about $130. I believe you still get what you pay for, but I’m hard on my stuff so I opt for better gear
[fcpdo7f] (score 1, diepte 0) I have plantar fasciitis and work out regularly, so getting a good pair of running shoes ( I like asics) has saved me a lot of pain and medical expense.
[fdeigdm] (score 1, diepte 1) I used the walmart brand non-skid shoes for waiting tables for a few years and it wasn't so bad. I was also 18-19 so I could have probably settled for most anything back then. Wouldn't want to do it now.
[fcpe0n0] (score 1, diepte 0) I always shop the clearance racks at DSW, or buy at places like Marshall’s, TJMaxx, even occasionally Ross. I found a pair of brand new Nikes in ladies 11 for $45. I snatched those puppies off the rack and have worn them every single day since. I have fallen arches, I need a well constructed shoe to allow for my orthotics and keep my ankles aligned. My guess would be you got shoes out of a bad batch. I was always taught to spend money on anything that separates you from the ground. You don’t have to pay full price, but I think you should always look out for full price quality, even when you buy on discount.
[fcq0i28] (score 1, diepte 1) Happy cake day!
[fcpe1h4] (score 1, diepte 0) I buy my clothes at the op shop and my shoes from factory outlets of the best quality shoes I can find. I like the Danish brand Ecco, and American Munro to name two. If you need to stand or walk during your day, get good shoes
[fcph89s] (score 1, diepte 0) I hunt for clearance shoes. One of my favorite pairs was 5 bucks, they have lasted well. Measure the sole size you need and buy online clearance.
[fcpn77y] (score 1, diepte 0) I buy a pair of proper running shoes for winter and hiking sandals for summer because I can walk up to 6km some days. It all depends on what you're doing and how much you're on your feet.
[fcpvwfm] (score 1, diepte 0) For sneakers, I don't spend too much money. For leather type shoes, I do prefer to spend some more money and get real leather. I have several leather shoes and they last for years if you maintain them properly. Where as the fake leather ones I've had in the past never lasted that long.
[fcq0i78] (score 1, diepte 0) Client-facing desk job here.

I have ~5 pairs of work shoes. I try to wear 1pr/week. This gives them time to dry out completely from foot sweat. This adds to the longevity, I believe anyway. In any case, I am sure the odors are reduced. I get decent brands because I want them to hold up, appearance does matter some in my line of work, and I don't want the associated health problems with walking on poorly designed shoes.
[fcsk294] (score 1, diepte 1 OP) Man, my feet used to sweat like crazy too. Only when I drink coffee. I'd get in my car and if the heater was on my feet my feet would freeze because of all the sweat, it was crazy.
[fcq7kec] (score 1, diepte 0) For the last 30 years the major cost of sneakers has been marketing. Mostly paying a sports celebrity to use their name. With sneakers I've had good luck with Asics. With other shoes learn to look at the construction rather than the brand. A goodyear welted shoe is generally a good sign.
[fcqrtej] (score 1, diepte 0) I buy New Balance on sale, or Teva sandals. My last pair of Tevas lasted me three years of walking 5+ miles a day. I don't buy anything really out there, but I take good care of my shoes.
[fcqu9l1] (score 1, diepte 0) I don't wear sneakers.  For shoes I tend to stick with Ariat, for boots I will get Timberlands.  They are not the priciest on the market, but not inexpensive, and the quality is above average.  

[This](https://www.englinsfinefootwear.com/blog/how-do-you-know-when-your-shoes-are-worn-out/) is a good guide to deciding whether your shoes are worn out.
[fcr4vuo] (score 1, diepte 0) I know more about good boots than shoes but I'll throw a few out there:

Boots-- Red Wings, FRYE, wolverine, Timberland.. 

Shoes-- Sketchers makes a pretty solid sneaker, Adidas seem to last me a good amount, but besides those 2 I'm honestly stumped. I used to love the Reebok 'princess' model, but it's now not even made in the US or of real leather, much like my other former favs of Vans and Converse. You should go online and search for some deals on ZAPPOS -- free shipping both ways if it doesn't work out.
[fcrja0k] (score 1, diepte 1) I think this varies by person. Heavier people wear out shoes faster. I wear steel toe boots all day every day and they aren’t even close to worn out after 6 months. My last set lasted me 4 years of wearing them every single day. Granted, they were beat by the last year. They weren’t high end boots either.
[fcrogdx] (score 1, diepte 2) Yeah, that's why I said boots are a different category. You're just repeating what I wrote earlier.
[fcrz0mu] (score 1, diepte 0) New Balance.

sneakers that last forever.
[fctduzf] (score 1, diepte 1) Gotta agree. According to my smart watch I walk about five miles every day at work. NB seemed the best and hold up long than other major brands. Seemed Steve Jobs liked them too. Get some Shoe Goo when any sneaker starts to come apart and get another year out of them.
[fcs3tjb] (score 1, diepte 0) I don’t have the heart to buy super nice shoes (anything more than like $100) because I wear the soles out unevenly :(
[fcsfjh8] (score 1, diepte 0) im on my feet all day at work . if you want a quality shoe that will support your feet , look  into brands like asics , brooks,mizuno  etc . i'll wait for them to be on sale online or at a local sporting goods store.  i need my shoes to be comfortable so i'll look at shoes designed for runners  . hard pass on anything right now thats nike or adidas
[fcsklou] (score 1, diepte 0) I always buy shoes and boots on eBay. I invariably get them just lightly worn, because people buy them or are gifted them and find they don't fit. I pay from £5 to £30 including the shipping, and now have over a dozen pairs, I think. Wearing different ones every day and polishing them regularly helps them last. I very rarely wear trainers though.
[fct1ni2] (score 1, diepte 0) Good shoes and "good" shoes are semantics. You can get away with the shittiest of shit Vietnamese imports from Walmart if you sit at a desk all day. On the flipside, if your work has pressure relief mats for standing all day, you can also wear shit shoes, too. It heavily depends on your work environment. For me, I've never cheaped out on shoes, but have been stingy as fuck when it comes to other apparel. NB 990s with Superfeet insoles are great for concrete floors btw.
[fctddbj] (score 1, diepte 0) I have to wear nice business clothes for work, so I buy a nice pair of leather soled shoes and get them maintained at the cobbler. Same pair of shoes can last me many years this way and the cobbler cleans them up for me. I learned the hard way by buying crappy man made sole shoes. The cobbler can’t do anything with those (I tried) so don’t bother.
[fcu51xd] (score 1, diepte 0) I put 10+ miles on my feet every day. I swear by Olukai shoes and haven't bought another brand of shoe since finding out about them. By far the most comfortable shoes I've ever owned, and they look cool too. They usually run around $90-$150 on their site, but sometimes you can find them on Amazon for $40-$60. I usually buy a pair with my Amazon points whenever I have enough points for them. They are absolutely worth what they retail for on their site.
[fcu6pt7] (score 1, diepte 0) A good leather shoe Allen edmunds, church’s etc. that can be re-soled, you can find these at the thrift store for less than $10, resole with rubber might cost you $30-50 at a cobbler.

All tennis shoes are cheap and fall apart , or get holes in the soles in a few months of daily wear. 

If you get a year out of Walmart shoes, you have your answer.

I have a high arch so I wear through heels of shoes regardless of brand in about 3 months, shoe goo the holes and I might get another month or so.
[fcwkl3l] (score 1, diepte 0) I work in the medical field and I spend 12+ hrs a day on my feet walking around. NEVER. Cheap out on shoes. I wear new balances, Reebok are a bad brand from what I heard. 

My boyfriend has kept shoes for like 8 years and we’ve gotten into fights about them. He says his feet hurt all the time and he’s a dancer. I bought him new adidas from Costco for like $30 and he loves them and his feet don’t hurt, he has collapsed arches from wearing 8 year old shoes now. Shoes I would consider as part of personal health (if you don’t want food and back problems in the future) 

Look for factory outlet stores. I got two brand new pairs of new balances for $160 and they were BOGO half off. the sticker price is the same if you buy it anywhere else like amazon or target, but the factory outlet is usually has BOGO 1/2off or 30% discount. At factory outlets your paying cost. New balance is getting the same money whether you buy it from their outlet or from another seller, everyone wins
[fdbcotj] (score 1, diepte 0) My spouse has made me a believer in any shoe with a Vibram outsole. We are both hard on shoes and walk though the $20-30 bracket in no time (3-6 mos for me, 1 month-ish for him). Shoes have become one of the only items we're brand specific about and we primarily get shoes from REI etc. 

The good list so far:

Salomon

Vibram

Merril

Vasque

Keen

Oboz

Chacos [if you need a sturdy sandal]

And the old standby, New Balance. Still a good sneaker generally speaking. We just need something a little more rugged.
[fcpcwok] (score 0, diepte 0) My mom and grandmother always told me to never cheap out on shoes either. Your feet will regret it later. I buy good brands but at stores like TJ Maxx or Marshalls.
[fcpdwux] (score 0, diepte 0) I've gotten $10 Walmart sneakers for about a decade. They're the ones to use for serious walking. My $3 Dollar General sandals are fine for daily wear and bicycling, but don't try them if you're walking for miles.

If you spend a lot of time standing, waiting tables, hiking, or have other specific needs, you really want to talk to your coworkers, and you might want much more expensive shoes. I expect to need something much higher-end for a reasonable business-casual outfit.

=== THREAD 4sxlry ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2016-07-15  SCORE: 91  REACTIES: 50
TITEL: Whose feet hurt really bad right now?
POST (source_id=post):
Typing this as I elevate my legs. My feet f**king hurt. Whose feet hurt after working tonight (or every night)?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d5d0m0k] (score 38, diepte 0) So one of my local magazines that focuses on local craft beer, drinks and foods did an awesome article about body upkeep for career bartenders/servers. One of the best tips I got out of it was to take 2 plastic bottles, fill them with water and freeze them. Every night you get home, relax on the couch and roll your feet over the frozen bottles. Game changer!
[d5d1ott] (score 17, diepte 1) This and soaking your feet at home in hot water/ice water tubs in 2-minute intervals. People laugh when I tell them I cover 20-30 urgent miles of walking in a normal double - but it's not an exaggeration. Invest in shoes and socks - specifically the tread and the insoles.
[d5d1rmo] (score 17, diepte 0) I think if I woke up and nothing hurt, I'd just assume I had died in my sleep.
[d5d1k16] (score 10, diepte 1) Its how you treat plantar fasciitis, which is common for food service workers. If only i actually took better care of my feet and did this...
[d5d1awm] (score 10, diepte 0) I moved up to managing my restaurant and now I wear *dress* shoes for 14 hour shifts ... :( 

Sometimes my (non-slip) heels are fine. Then other times I take one really hard step the wrong way & hit a weird spot on my foot and I literally limp the rest of the shift. 

I, by some strange miracle/gift from my GM, am off this weekend. My feet are kinda ok, so im sending all my good thoughts and healing vibes to your feet.
[d5da2fw] (score 9, diepte 2) Seriously. My younger coworkers laugh my compression socks and my danskos and I'm all like "WHEN YOU KIDS ARE MY AGE" AND shake my fists. I've been serving 10 years, but I'm 20 something so they get confused  but it's almost like serving years=dogs years haha
[d5d1gh0] (score 8, diepte 0) You gotta be gellin like Magellan
[d5dd4t5] (score 7, diepte 3) Epsom soaks got me through two and a half years wearhouse work. That's always my second recommendation, right after investing in good shoes and insoles
[d5d01ka] (score 6, diepte 0) All. The. Fucking. Time.
[d5d6grz] (score 6, diepte 2) Epsom salt soaks are the best. They have magnesium which helps with  muscles aches and cramps.
[d5d72yh] (score 6, diepte 2) Let me spread the gospel that is Rockport. Hands down the best investment of my life. 150 dollars but my feet and legs never get tired or sore.  They sell dress shoes that are waterproof with safety sole bottoms. These shoes changed my life. Good shoes are everything.
[d5czwuw] (score 5, diepte 0) For sure. Today was supposed to be my day off but I got called in, my poor feet never rest :-(
[d5d0e34] (score 5, diepte 1 OP) Yesterday was supposed to be my day off but got called in too. Hope the money was worth it.
[d5d1tbt] (score 4, diepte 1) Have been wearing dress shoes for the past five years... the one main thing I hate about fine dining
[d5dbblg] (score 4, diepte 3) 12 hour shift in my Rockport Walkers, no problem with my feet, ankles,or legs.

 I was skeptical of spending so much for a pair of (what I think are) ugly shoes, but these changed the game for me.
[d5d1sx8] (score 3, diepte 0) Used to get that. I get new gel inserts for my boots every 3 months. No more pain just numbness. But running around for 8 hours non stop takes it toll. I've just gotten so used to it I don't notice the pain anymore.
[d5d2wse] (score 3, diepte 0) What's feet
[d5dbupp] (score 3, diepte 0) Funny you should ask... [This weird bruise] (http://imgur.com/nol5Dap) just appeared on my heel for no reason I can fathom, other than being on my feet all day in uncomfortable shoes.
[d5e0053] (score 2, diepte 2) Insoles make such a huge difference, couldn't agree more.
[d5d3kzc] (score 2, diepte 1) I really wish I'd heard about this earlier, my last day on my feet all day is today
[d5eby1o] (score 2, diepte 2) The mental image of you all tuckered out after a long double accidentally kicking your tennis ball under the table made me laugh. But maybe it's because I'm delirious from my double...
[d5dg25z] (score 2, diepte 4) I was rocking my nikes before mngmt cracked down and made us start wearing dress shoes. I'm a banquet server and I'll wear my Rockports for triple shifts no problem.
[d5du4w4] (score 2, diepte 3) Glad to hear that Rockport makes quality again. My dad wore them for years but stopped a few years ago when they went downhill.
[d5d6iay] (score 2, diepte 0) Checking in! I'm currently a food runner at a fancy place where it's two stories, and the majority of people dine upstairs. The pain I felt from bartendering a 12 hour shift is pretty standard of a 4-6 hr shift here. I need some good running shoes. I also feel like I'm in the best shape of my life!
[d5dd833] (score 2, diepte 0) What shoes are you working in? Danskos saved my life and my poor little feet from long as work shifts.
[d5e936d] (score 2, diepte 1 OP) Some cheap $30 non-slips. Have to shell out the $$$, I'm guessing. Dansko good? How much usually?
[d5deoul] (score 2, diepte 0) I was frequently getting a corn in between my toes.  Man was that little thing brutal.  Had to switch to dress socks as it was the fit of thick padded socks with my shoes causing them.
[d5dv6lu] (score 2, diepte 0) I work 12 hours a day and also manage to run 65 mpw so me feet are brick
[d5dwyvm] (score 2, diepte 0) 52 hours this week, 13 close shifts in a row... Tendonitis, we meet again.
[d5e917p] (score 2, diepte 1 OP) Same. Does the ibuprofen help at all?
[d5ekkn4] (score 2, diepte 0) See, my feet don't hurt until I go home. I will come in, lay down on  my bed for a few minutes to wind down, especially after a busy night. When I try to get up? It's the worst feeling the whole freaking world.
[d5empq4] (score 1, diepte 4) Good sites and insoles are key. I'm practically pain free since I sit them.
[d5e01fk] (score 1, diepte 1) I have two tennis balls that I put on the ground and roll around with my feet. They help a lot, but I bet I wouldn't accidentally kick an ice water bottle under the coffee table every 5 seconds, so maybe I'll give that a shot.
[d5d8l3s] (score 1, diepte 0) My right heel. Its usually a little sore when I get home after a double but waay more tender the morning after. The first step out of bed is the worst, then I massage it and stretch/do some yoga and it feels mostly better.
[d5d94ni] (score 1, diepte 0) My feet rarely hurt. It's always my lower back and hips! I guess after the 14 hour day I had, something is bound to hurt ;)
[d5e93lw] (score 1, diepte 1 OP) Ugh. Been there. I'm sorry. Rest it when you can!
[d5ddzbv] (score 1, diepte 0) Not my feet, but my knees have been killing me since Sunday!
[d5e92g1] (score 1, diepte 1 OP) I've got a corn or callus on the bottom of my foot right below big toe. Did you do anything else to treat it or did it have to go away on its own?
[d5dqkw4] (score 1, diepte 0) Not my feet, but my right knee and hip have been killing me after work for the last few nights.
[d5e90rv] (score 1, diepte 1 OP) I'm going on 8 in a row. Why have you closed 13 in a row?? I'd be pissed.
[d5eifds] (score 1, diepte 2) Lack of staff and my manager did me a favour by taking me back on after a 6 month break :(
[d5few0f] (score 1, diepte 1) Tendonitis in your feet?
[d5g19sv] (score 1, diepte 2) Yup
[d5e1zdt] (score 1, diepte 0) Oh yeah. I've been eating ibuprofen like candy. :( 

Must invest in better shoes, soon.
[d5ea7mn] (score 1, diepte 2) A little bit, at the beginning of the shift. Once I get moving, I really don't have time to think about it. I start feeling everything again when we close up - but then I switch to beer. :p
[d5eavyg] (score 1, diepte 0) I need new shoes like whoa, but with moving and various other bills (thanks eye doctor!), no money for new ones.

I've developed a new callous on the side of my left foot. It hurts. Right now I've got a nice level numbness going through my feet. 

Only a 9 hour shift tomorrow!
[d5eljvf] (score 1, diepte 0) Last night I had to take an emergency Epsom salt bath at 1 am because my knees were killing me after my shift at the theater I work at. I know, not a restaurant, I switched gears after 10 years of working in food service, but now I'm thinking about going back to it. I miss it. Which is part of the reason I hang out in the sub. 

Great shoes and socks go a long way. Also, About 8 years ago, I went to The Good Feet store, dropped a pretty penny on some great insoles (after the foot test they give you) and the next day I spend 14 hours on my feet for a double on Valentines day. Not an ounce of pain after. Best investment in work I've ever made.
[d5g6fpb] (score 1, diepte 0) Mine were especially bad last night because my running schedule and work schedule got fucked and I worked a long shift Friday night, ran and deadlifted Saturday morning, and then served again last night. I think all that together was just too much. I have a couple of hard racquetballs that I just stand on for as long as I can manage, first under my arch and then various places around my foot, and those help.
[d5huks8] (score 1, diepte 0) Ugh, I feel you, and when the bottoms start to throb with your pulse... The worst.

=== THREAD 1x35c1z ===
SUBREDDIT: r/retailhell
DATUM: 2026-10-11  SCORE: 55  REACTIES: 50
TITEL: How to survive 8 hrs in heels without feet cooked?
POST (source_id=post):
I work at a jewelry counter, so I'm on my feet most of the day. It's not even a lot of walking. I'm standing in one spot, talking to customers, reaching for trays, walking a few steps and then standing again.

By the end of the shift, my feet feel swollen and my calves are so tight. 

I've tried sitting whenever I can, and doing calf stretches when there's a quiet moment. Still feel cooked by the time I get home.

Ppl who work in retail, salons, hotels, etc. and spend hrs standing, what do u do after work?

Do u go straight for a shower and bed, stretch, elevate your legs, wear compression socks? Try to look for something I can stick with.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pf8jann] (score 189, diepte 0) You cannot regularly stand in heels for 8 hours and not destroy your feet.
[pf7zu6y] (score 171, diepte 0) you *have* to wear heels??
[pf8ao9m] (score 149, diepte 0) 8 hours in heels? You'll ruin yourself. Do not do it. If your employer requires you to wear heels, look for another job as fast as you can. Cannot stress this enough. 

Heh, just had a thought, ever see XXX with Vin Diesel? There was a bit at the beginning wear he was able to spot an undercover agent because she was a waitress wearing heels and he said something she'd have blisters the size of pancakes by lunch.

Do not wear heels for that long.
[pf8be31] (score 66, diepte 0) There is one person I work with who wears heels at work.  The reason she wears them is that she wore heels so much, that she can no longer wear normal shoes.  

If your work allows it, switch to supportive flats and if they don’t allow flats, look for another job.
[pf9fmlr] (score 63, diepte 1) I'm not a woman, but I'd consider it a violation of basic human rights to deny anyone being able to wear comfortable footwear, especially given how many workplaces barely give you time to sit down.
[pf9ceo3] (score 61, diepte 1) ... and leg joints, pelvis, spine.
[pf8mvko] (score 56, diepte 0) Standing for 8 hours mostly in one spot is already hard enough on the feet and legs, we aren’t really designed to do that, I can’t imagine doing it in heels. That is going to seriously mess your feet up. Are heels a requirement? If so, definitely look for another job, it’s not worth it to ruin your body for any job
[pf9mfby] (score 42, diepte 1) Or, alternative if you like to keep your job, and you have the means to do it - go to a doctor and get a note saying you can’t wear them, and in a corporation they’ll have to accommodate you.  I’ve had to get an accommodation to sit in a chair while pregnant with twins (corporate rules suck) so I know it can be done.
[pfacv3t] (score 40, diepte 1) I don’t think they can make anyone wear heels. Get some cute flats. Working 20 years of retail even with flats still gave me planters fasciinits. I did end up getting rid of it with lots of regular foot exercise. Specifically a spiky massage ball
[pf8slqq] (score 22, diepte 0) Did I get into a time machine last night??? Do they force you to wear hells???
[pf940wh] (score 21, diepte 0) For the sake of actually answering the question, what kind of heels? Does the actual type have a regulation, or just the color? 

Switch up the heel height, and the shape. Wear a lower, thicker heel, and if they’re closed toed get *nice* supportive socks. And gel pads, toe pads, all the pads until you can’t feel them anymore. Make sure they actually fit, it’s like bras so few people are wearing the proper size. 

Almost everyone has a sweet spot for heels, too low and you’re twinging something, too high and you’re throwing your whole back out. And there are extra protections like all other shoes. 

And then yes get a foot soaker, but that’s because I think everyone should have one no matter the shoe or job. I also carry tiger balm with me everywhere for little aches before they turn into big aches
[pf8u0r3] (score 17, diepte 1) Hells, heels....same thing lol
[pf8vzd3] (score 16, diepte 0) Have you tried not wearing heels
[pf96ryk] (score 15, diepte 1) Feet, toes, knees, back, hips…we are not meant to wear heels at all!
[pf8pm87] (score 14, diepte 0) The best thing you can do is go to your doctor and get a note that you’re not medically allowed to wear heels/dress shoes. They cannot force you if your doctor says it’s detrimental to your health. I had a job like this once that required dress shoes while standing all day - it ruined my feet and I’ve had constant foot pain and issues (including bone spurs) caused from it. It’s been 12 years since I had that job and my feet/calves have never returned to normal. I wish I would have had the foresight to have gotten a doctor’s note.
[pf9eevu] (score 13, diepte 0) Standing is harder than walking.     
Standing on a hard surface is horrible.     
Heels are horrible.    

Wear comfortable shoes, and try to persuade the store to install rubber pads behind the counter.
[pf9rgyy] (score 11, diepte 1) To clarify “until you can’t feel them anymore” means like slipper softness, *not* numbness 

However I also do watch ballerinas and their shoe/foot prep sometimes because my algorithm picks up catty talk about an old friend lmao, but there is a numbing spray I’ve seen a few of them use for already achy days. Even on days off sometimes I get residual pain and my tiger balm helps me enough but it’s always worth a mention!
[pf97g0j] (score 10, diepte 0) People that work in their feet all day wear shoes that are made for that. I’ve found Skechers work best for me, I’m used to this by now and only once in a blue moon are my feet wrecked after a shift. My knees otoh…
[pfau7m4] (score 10, diepte 0) Look at ballroom dancing heels. Those are super comfy and so far have been the best heel for standing. I can guarantee they'll be great for 8 hours.   
You may also want to look into a think padded mat to stand on.
[pf906jd] (score 8, diepte 2) 😭😭 oops. But for 8 hours, legit!!
[pf9hxy9] (score 8, diepte 0) Stop wearing heels. You're standing behind a counter, no one is looking at your shoes. Get a nice pair of ballet flats and call it a day.
[pf9rszh] (score 6, diepte 1) Seriously. I have to switch out the insoles in my runners and work boots quite frequently. I cannot imagine doing heels for 8 hours. And I get anywhere from 10-20 thousand steps in with that. I hated working cash and standing in one spot for hours on end.
[pf9kiwr] (score 6, diepte 0) If you're wearing heels that long every day, your feet being sore will be the least of your concerns. Humans aren't made to weight bear on their toes. You'll fuck up your whole body doing that. So you should probably get shoes that are made for extended periods of standing and walking.
[pf9bjn4] (score 5, diepte 0) Invest in some cute loafers they pair well with business casual and formal wear.
[pfajdh4] (score 4, diepte 0) Compression socks are a good start.  If you must wear heels try and and stick with low heels.  Skinny heels and kitten heels can cause havoc on your hips and back so try for stacked heels or wedges.  Flats are great but make sure they have support or add an insole.  Plantar fasciitis sucks and you don't want to end up getting shots in your feet. 


Save some old plastic bottles, fill them with water and freeze them.  On your break and when you're home from work, roll them under your foot as a type of ice pack. 


If you can, have more than I pair of work shoes  that you alternate between.  And keep an eye on the treads of your shoes!  8 hours a day every day will wear shoes out quicker than you expect.   Try for comfort and support over style; you need your feet to last.
[pf9eu1d] (score 3, diepte 0) Can you switch the shoes? I worked for a podiatrist back in the day. The best shoes for that kind of work are clogs.
[pffprjd] (score 3, diepte 0) Work retail in heels? Fuuuuck that 😅 If they give you that much grief at the end of the day then don't wear them... And if you must - for whatever reason, go buy new pair or something?
[pf9tuii] (score 2, diepte 0) Maybe a nice pair of flats?
[pfagwk6] (score 2, diepte 0) Cannot recommend Crocs flats enough. They’re all I wear for work anymore. Everyone is shocked when I tell them they’re Crocs because they just look like plain flats.
[pfc1cr7] (score 2, diepte 1) Shocked you say? I tried Crocs at work exactly once. They built up so much static electricity as I walked and I kept shocking myself when I touched metal fixtures!
[pfb4zl2] (score 2, diepte 0) Are you required to wear heels? Because if not, I strongly suggest you stop wearing heels all day. They are not sustainable footwear.

Believe me, I worked specialty shoe retail around Y2K, and the absolutely jacked feet on people born in the ‘20s-‘40s were insane. Heels were developed as a courtly fashion fad for men in the early modern period, not for sustained wear.
[pfcbxop] (score 2, diepte 0) That's the neat part, you don't.
[pff19n2] (score 2, diepte 0) I keep a tennis ball under my desk and roll my feet over it when things are slow. Looks ridiculous but my arches love it. I'm not used to wearing compression socks. I switched to compression boots after a job where I was standing all day. You could give it a go.
[pfg0kll] (score 2, diepte 1 OP) Okay new to me. What brand are yours? Any good? Do you feel it more in your feet or calves?
[pgf9etf] (score 2, diepte 0) As someone who wore high heels from my teens until my mid 40s...just don't.  It shortens your tendons and fascia. I ended up with a torn fascia, heel spurs, and plantar fasciitis for a decade.  It can also cause bunions and varicose veins.
[pgfgrvz] (score 2, diepte 0) It's mostly the calves and that general heavy leg feeling. The foot section is nice too. The brand is FitKing. But still, good shoes matter way more during the shift.
[pfaiscf] (score 1, diepte 1) Ohhh I LOVE sketchers. I have gone through a few pairs of slip ons just as my every day shoe.
[pf9ilbs] (score 1, diepte 0) Idk maybe don't wear heels?? 🫪
[pfa97yl] (score 1, diepte 0) I work a job that requires me to be on my feet ~10hrs (but i do walk around a lot) and after like a month of work i quickly realized comfortable shoes are a MUST otherwise you will be suffering. Bought the most lightweight breathable reebok running shoes (wasnt stingy with my money for them) and now i can work my whole shift no problem and my feet arent tired at all. So i suggest you to get the most comfortable shoes you can find and if ur bosses dont allow that, FUCK EM, switch jobs if you have to. Your health is more important than anything else. Comfy shoes are like the #1 thing you gotta buy for any retail job basically
[pfaeb41] (score 1, diepte 0) I wore mules or pumps, not heels.
[pfaihga] (score 1, diepte 0) are you wearing ankle length pants? I’ve started wearing shin compression sleeves (or whatever they’re called) and it helps a bit but I’m in gym shoes. Not sure if it would give you relief in heels. Worth a try!
[pfak1j9] (score 1, diepte 0) Ditch the heels and totally go for a pair of hokas! I know they don’t look as fancy as heels or stuff like that but they’re a life saver for me lol :3
[pfb6fp6] (score 1, diepte 0) Orthotics
[pfbhw5c] (score 1, diepte 0) Wear a thick soled wedge.
[pfd54x2] (score 1, diepte 0) You don't.

I did it  for decades, bartending, great tips.  Made allot of money.  I'm 56 now,  feeling every step.  Use a walker now too.

Not worth it!!!!!!!!!!
[pfd9w97] (score 1, diepte 0) IGNORE EVERYONE TELLING YOU TO JUST STOP WEARING HEELS. as long as it is your choice, there is nothing wrong with wearing the footwear of your choice, taking personal health and comfort into consideration. Your employer cannot force you to wear heels to work, and if they are, this is a different conversation. That being said, It’s almost as if this question were made for me. I also work in jewelry (although I am usually walking around the store for 8hrs, vs standing still) and I love to wear heels for work (confidence boost, height, lots of reasons) and I have been for years. I also grew up in ballet, so ymmv haha 

Most important is picking the RIGHT shoe. This means the right heel height, material, and construction. As another commenter mentioned, ballroom dance shoes are a great option. I like a 4-4.5” pump in leather, because it softens to your foot as you wear it. I leave them at work, and they last about a year until I need to order a new pair (the same ones!). Don’t go too cheap, I’ve found $100-$150 is a good range (plus you can usually get decent sales). You will regret an hour in cheap shoes for a week. I also have nice flats that I can change into in the last few hours of the day. (Rothy’s are great and worth the price) 

Elevate your feet when you get home, make sure you break in new shoes before wearing all day (I warm up and massage the leather/sides until it starts to feel softer). Moleskine is 100% better than bandaids for blisters/rubbing, and gel ball-of-foot cushions are a godsend. You can PM me for more tips 💍
[pfdd3om] (score 1, diepte 0) Shoes For Crews non slip pumps or Mary Janes
[pfe3wq8] (score 1, diepte 0) After my former part time shifts; I'd elevate my legs or take a hot shower then relax the best way possible; I remember needing to wear a short-term brace when I injured my foot a yr ago and those weeks back when i wearing it for a shift and after, I would just take it off and put ice on my foot then for regular days to myself I would change to the boot that the podiatrist gave me when it was really needed but now that foot is better.
[pgyok1c] (score 1, diepte 0) Get guy with feet fetish and let him massage your feet after work.

=== THREAD bcxbda ===
SUBREDDIT: r/Target
DATUM: 2019-04-14  SCORE: 472  REACTIES: 50
TITEL: I am solely an OPU picker and decided to time-lapse 20min of picking and packing for SFS so I could show my husband why my little feet hurt every day. Enjoy ✨
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eku8ei8] (score 76, diepte 0) This is super cool! It’d be interesting to see one of these from every department.
[ekuawfq] (score 73, diepte 1 OP) Haha! Since our stores OPU’s are constantly very very heavy I am allowed to wear black and not have a name tag so I can blend in and not miss any goals. Doesn’t stop people from stopping and asking for help though since I push a cart that is labeled “online order pickup vehicle” haha but not having to wear bright red helps!
[ekucudr] (score 51, diepte 1) It'd be neat to see a truck get unloaded and sorted onto the u-boats.  Already looks chaotic in real-time.
[ekuay4x] (score 41, diepte 0) Any video I’d take of me picking would be set in the SL breakout, wading through repacks and crouching between Z Racks.
[ekuhtwt] (score 33, diepte 1) I’d imagine you would be pretty bored with watching a time lapse of self checkout ten members lol
[eku705a] (score 29, diepte 0) No name tag, what is this nonsense
[ekue673] (score 24, diepte 0) I track how much I walk everyday doing OPU’s and on a basic day I would walk 10 miles in a 9 hour shift
[ekubanm] (score 22, diepte 1 OP) Same 😂 luckily today there was barely any softline orders and I was praising the target gods for this. Good to know I’m not the only one haha
[ekuf2yy] (score 18, diepte 0) What is that bag wall? How does it work. My stores organization of OPU's is awful
[ekva55o] (score 15, diepte 0) emma watson works opu?!
[ekuhhs1] (score 14, diepte 2) That’s really interesting!
[ekuapn1] (score 14, diepte 1 OP) Thank you! I would be too. I think it would make us realize how much work we really all do haha
[ekuauce] (score 13, diepte 1) The only time I wear a name tag is when they tell us we have a visit, even then I just adopt whatever name I can find in the name tag bin.
[ekv166b] (score 12, diepte 2) Ugh I'm so jealous.

During the holidays the SFS team qas allowed to wear black, but I don't think it made much of a difference since people were always asking me for help anyway.
[ekucqh3] (score 12, diepte 2) Sometimes I cover OPUs and whenever I see anything softlines come up, I know it's gonna be a rough time.  Even with the RFID gun!
[eku6sd3] (score 11, diepte 0) Nice.
[ekury6f] (score 10, diepte 2) I’ve seen a few on YouTube.
[ekuszwl] (score 10, diepte 0) I'm just amazed your store sprang for a second person. I work 4 to close and its always just me doing opus and sfs no matter how heavy the load. No one in any other department knows how to pick either so I get shit for missed deadlines. Love it.
[ekutd00] (score 9, diepte 1) In my opinion... OPU at a busy store is not a job for just one person... especially if were expected to meet somewhat ridiculous goals. It just takes one large 20+ order to drop or a smaller order that requires you to get up to basically the rafters just to throw some boxes around to get to the sterilite tubs or any other bulk items that are heavy, under boxes and high up.... to miss a goal, all the while more orders are dopping... and then you're constantly playing catch up the rest of the night and missing goals unless someone jumps in to help. I do about 16,000~ steps a day in OPU and it feels like running a 5k everyday. And people wonder why i'm so skinny lol
[ekucwke] (score 8, diepte 0) I need to make this so my team leads stop micro-managing and baby sitting me. The amount of times I am asked my location on the walkie just so they can know my constant whereabouts. 🙃 I am the softlines shoe person. I am in shoes or I am in the backroom getting more shoes. That is it.
[ekum722] (score 8, diepte 0) Just called the chief. He said this was it.
[ekuznut] (score 7, diepte 1) This.

Please share a picture of the layout!
[ekuv2hx] (score 7, diepte 3) If it goes to 15 min. I will throw in the towel. No way that is possible.
[ekud1du] (score 4, diepte 2) Haha tbh i rarely wear mine. Stl always bigs me. I keep reminding him i spend 100% of my shift in the back.
[ekv0g9l] (score 4, diepte 1) Food areas not so much. Unless I'm decorating it would be pretty boring!
[ekufl77] (score 4, diepte 0) Softlines everyday for my store! Most days it’s at least 230 to pick all softlines! It will be the death of me.  My ETL told me one day to watch out for Easter orders and I would be so lucky to get all Easter. When we had the deal on false lashes, that’s all we picked in one day and I was very happy. Also,We average about 25 opu/drive up orders every 15-20 minutes. I am tired at the end of the day lol
[ekugtu9] (score 4, diepte 0) I like this! Also I have had to fight to get our carts marked because they always get stolen by people zoning even though they have our necessary cart/printer barcodes on them
[ekuthme] (score 4, diepte 2) Yeah I had a 56 today and 4 dropped while I was picking. The mental health strain my store puts on me is unhealthy and I'm quitting as soon as hear back from my recent interview. The leads don't know or care about opu/sfs details but as soon as I miss a deadline its unacceptable. If they try that 15 minute limit bs I heard about its over.
[ekuvibm] (score 4, diepte 0) you’re so pretty 😭
[ekw4x3g] (score 4, diepte 0) I'm so jealous you get to wear black! My store only ever schedules one person for opu (usually me). I don't mind helping a guest out but it's soo stressful when that goal approaching drops and they stop me to ask something haha.
[ekvykya] (score 3, diepte 2) That is so smart and wish my store allowed that because I'm at a super target and I'm always being stopped when I have a huge order
[ekuwjqr] (score 3, diepte 1) Same b it's a workout
[ekv32lb] (score 3, diepte 0) On a more "relaxed" day I'll probably walk 10 miles total if I'm getting help. On busy days where I'm the only one doing OPU, that'll go up to 13-15 miles at most. Not to mention all the constant missed goals.

People scoff cause it's retail but my knees and feet are always gonna be screwed over this job lol

Edit: a word.
[ekwb497] (score 3, diepte 1) That’s what I was thinking!!!! She’s soo cute!! (Both this girl & Emma Watson!)
[ekve365] (score 3, diepte 0) Cool camera placements -very creative!
[ekvkaq0] (score 3, diepte 0) You still get to wear black?
[ekuapxh] (score 2, diepte 1 OP) Thanks!
[ekzqr6m] (score 2, diepte 2) We are dying to wear black again. Most of us hate red and had to buy shirts to wear, when we all have loads of black. Because of reddit, I've been trying to get our store to allow us to wear black all the time since it seems like a lot of SFS tms do at other stores.
[ekzqidy] (score 2, diepte 3) Shoes are the WORST. That thing ticking like crazy but there's nothing there that matches those shoes!
[ekzqyj8] (score 2, diepte 3) 56?!? Highest we've ever had was 38 and that was once (happened today)
[erso5qy] (score 2, diepte 2 OP) Thank you! 😂
[ekvogd0] (score 2, diepte 0) You get to wear black shirts???
[ekwku07] (score 2, diepte 0) also, you get to wear black?
[el1mmvt] (score 1, diepte 1) In market at my store, we constantly have to walk to three corners of the store, sometimes four if we have to deliver something to the front end/food avenue. Top left corner: cardboard baler, receiving food/milk trucks, getting uboats off the line. Top right corner: freezer/cooler, market backstock area. Near top right, all the way to bottom right corner: the actual market area. It's definitely time consuming
[ekzqjw5] (score 1, diepte 1) I've lost almost 25 pounds in 6 months! I just eat what I want now lol
[el30xx9] (score 1, diepte 1) Anyone else wanna help a brother out??
[ekuqwv4] (score 1, diepte 0) I should do this when I do ship alones. But I should just send this video to my friends whenever they ask me what I do haha
[ekzqu56] (score 1, diepte 1) Our evening SFS/OPU person is always alone. It makes zero sense.
[erso9uh] (score 1, diepte 1 OP) Thank you!!
[ekvffpb] (score 1, diepte 0) I need to do this.
[erso9hd] (score 1, diepte 1 OP) Sorry this is late! But yes, since I’m solely just the OPU picker I get to wear black still. Doesn’t stop people from talking to me but it does help!
[ekvw505] (score 1, diepte 0) Wish I could do that but I got yelled at just checking the time on my phone for a split second lol
[ekyp6xl] (score 1, diepte 0) I loved this

=== THREAD 1mj3pvy ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-08-06  SCORE: 58  REACTIES: 50
TITEL: Wudu foot wash station, solves Muslims washing feet in sink/toilet
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n781ab8] (score 35, diepte 0) Sure hasn't
[n7861en] (score 30, diepte 1) Same way providing public trash cans doesn’t stop trash from throwing trash on the ground.
[n784fa3] (score 16, diepte 0) If I see someone's foot in a hand sink.... That is so goddamned nasty!
[n783aof] (score 12, diepte 2) My building has , allegedly, installed a foot wash station... I've still seen a person washing their feet in the sink.


They were supposed to have also installed bidets to combat the plastic cups full of water epidemic in my building... allegedly they only installed one.... if so there's little evidence suggesting it's getting used as there's sometimes half a dozen plastic cups with water in various spots in the bathrooms
[n78j3ye] (score 9, diepte 1) yeah at the mosque guys skip these and pass their wet hand over their sock so it “counts”. People are gross no matter what
[n786ax9] (score 8, diepte 0) Don’t you all have an Ablution room? Some FCs have that - once established never seen any sink usage in over 5 or years.
[n78hr8j] (score 8, diepte 1) It would be the definition of religious discrimination to not allow Muslims to wash their feet after prayer. They don’t have to install these stations, but it’s a guaranteed lost lawsuit if they ever fired someone for washing their feet for religious purposes.
[n79ekxj] (score 6, diepte 2) Do the words " backsplash" and " vaporized liquid droplets" mean anything to you? It's all over the everything at hand level. They are touchless sinks, that doesn't mean they're fucking urinals.
[n786ux1] (score 6, diepte 2) Once again, lot of the problems folks post here are usually due to their FC not really being good.
[n78o4sl] (score 6, diepte 0) We have one….they still use the bathroom sink
[n78ghf0] (score 5, diepte 4) No idea what's happening in your building but. Some people like philippinos use a cup of water to wash their ass. A bidet could be a alternative.
[n795862] (score 3, diepte 6) People leave cups at the urinals here and I don't think they're washing their feet with it lol.
[n7a8wrj] (score 3, diepte 2) Wtf is that mentality 🤣 My dog behaves better
[n78kchy] (score 3, diepte 0) thing is there's not enough for the people that use these.

nor will Amazon allow people time to wait in line so they'll still use the cups and throw them all over the place
[n784b7j] (score 2, diepte 3) How would bidets solve the cup dilemma. I've seen cups in the bathroom stalls and assumed they were pouring water on their feet over the toilet. Is that not what they are using them for?
[n78vejj] (score 2, diepte 5) Could be that. I just hope the restroom is sanitary. I see a cup in the stall and I will find another stall to go to
[n786k54] (score 2, diepte 1 OP) Idk I only posted this because I would see people on here complain about this issue.
[n78eqma] (score 2, diepte 1) My building has one but layout of the building was just right. A large open area of a mezzanine has a prayer room built there (before that the prayer rooms were just curtained off areas at corners of the production floor). The end of the mezzanine where the prayer room was built also has side by side two-stall restrooms. Eventually an ablution room was added in between the prayer room and the restroom. 

This probably worked out because water pipes and soil stacks were close enough for this construction to be feasible. Otherwise, it's not easy to just add an ablution room or even new restrooms iin easily just because they're needed, not to mention that many of the buildings are leased so the owners would have to allow those types of alterations.
[n78t26e] (score 2, diepte 0) I thought it was a urinal.
[n7ah2c9] (score 2, diepte 0) I’d love a bidet at work but wouldn’t use one shared with 100 people. I have one in my home and plan to get more for family because they all seem intrigued when they see my basic one.  They should make a completely separate area for feet washing that has a camera because I’m sure someone would shit on it.
[n7caeit] (score 2, diepte 4) I turned off the water to the toilet only. Then connected it from there where it connects to the toilet. I only had to unscrew the toilet line to add on the adapter then put the toilet n bidet on
[n7cu04z] (score 2, diepte 5) Niiice!
[n7810kf] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[n7ch95o] (score 1, diepte 7) You never know. Could be pouring water over their feet
[n7b5axo] (score 1, diepte 2) my ds has a small floor sink near the prayer room
[n7cwbd6] (score 1, diepte 1) I heard someone once dunking their foot in the toilet to clean it. Most of the people at our site use a water bottle and hold their foot over the toilet and usually get water all over the seat and floor.
[n78euwi] (score 1, diepte 1) The previous building I was at had ablution area inside the prayer section.

My current building doesn’t have it
[n7awppe] (score 1, diepte 1) Some sites don’t have them.
[n7dz522] (score 1, diepte 1) We have one but you still see the sink usage in every restroom
[n78d27g] (score 1, diepte 0) Why would you install this system for a vast minority of people?  Just tell their stinky asses not to wash their feet in the sink and if they do, fire them.  This is what one would call UNreasonable accommodation
[n78v841] (score 1, diepte 2) Tax write offs and since their is a small percentage who would use this, it will virtually last forever. A small price to pay than the headache of a discriminatory law suit
[n78vej1] (score 1, diepte 3) Exactly, I think these are a great idea.
[n78x98q] (score 1, diepte 4) I've worked in the prisons for a bit and they had these for the Muslim inmates. They are industrial grade and built to last a long time.
[n797d0q] (score 1, diepte 2) They wash it before, not after
[n797idh] (score 1, diepte 3) My bad. I’ll edit.
[n797qyu] (score 1, diepte 0) that's  boot washer.
[n79lwu3] (score 1, diepte 0) Can someone explain why people are putting feet in sinks ?
[n79mmfj] (score 1, diepte 1 OP) It’s an Islamic purification ritual before prayer. They need to wash certain body parts
[n7a7l3z] (score 1, diepte 0) The religion of peace.
[n7b7jcv] (score 1, diepte 1) I'd love to have a bidet. Apparently a lot of countries and cultures have bidets on every toilet. We're still living in cave man times in the US.
[n7bfl0l] (score 1, diepte 2) I’m in Cali, I got mine at Walmart for $20 because it was hard to find TP when people were hoarding it so I got one and immediately loved it. It really does make you feel cleaner. My kids use it too, they don’t like to use the bathroom at school anymore because they say they don’t feel clean with just TP.  Buy it, you won’t regret it and it’s easy to hook up to your toilet.
[n7bying] (score 1, diepte 3) Did you have to hook it up to the water lines. I worry about that because I rent.
[n7b6se8] (score 1, diepte 0) I want one of those im my FC. Then again if amazon knows something would help me out they would just say fuck you.
[n7brb0b] (score 1, diepte 0) No. They wash their feet in the sink even more
[n7cwtqa] (score 1, diepte 0) They were supposed to add these when they remodeled the bathrooms at our FC last year but it never came to fruition. Amazon picked the lowest bidder and they did such shoddy work they had to come back multiple times to fix issues. Like in one bathroom the pipes make a really loud noise that vibrates the toilets and causes them the gurgle and none of the locks on the stalls are lined up properly and most barely make contact with the other side to keep the door closed.
[n7cyebr] (score 1, diepte 0) ![gif](giphy|1qnuGtWiouZUI)
[n7erzrp] (score 1, diepte 0) Nope, ive seen muslims at my site take a cup of water into a stall in the same bathroom as the wudu station and wash their feet over the toilet (which they always leave the water mess all over the toilet seat and floor)

I don’t understand why their god would be impressed by their toilet feet, but whatever 🤷🏻‍♂️
[n7c5vgk] (score 0, diepte 0) Praying the infidels away is easier with clean feet I guess
[n7a7vv9] (score -1, diepte 1) They don’t believe in bathing, so they ruin sinks for other people
[n781qa4] (score -3, diepte 1 OP) If Amazon would provide these in facilities it would. 

I only posted this because I would see people complain about them doing it, and seen this and thought this would solve that problem.
[n7ahe4m] (score -6, diepte 3) Not when it comes to using a sink, and I am washing my hands, so anything around that t I touched with piss out gets washed off.
[n79bqut] (score -9, diepte 1) I don’t really care if you piss in the sink, it washes down the drain and it’s not like I touch the sink or any water that has touched the sink.

