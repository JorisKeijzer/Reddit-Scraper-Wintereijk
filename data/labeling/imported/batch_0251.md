# Label-batch batch_0251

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
Schrijf het resultaat naar `batch_0251.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 5zyo7z, 1klbgbt, 1kvj6oo, cevlr7).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5zyo7z ===
SUBREDDIT: r/Frugal
DATUM: 2017-03-17  SCORE: 44  REACTIES: 45
TITEL: Where can I get running shoes for the wide footed?
POST (source_id=post):
I'm in desperate need for new running shoes! I had this pair of Nike Roshes for a year now and I have a very active job. My feet are constantly hurting and my toes are always in pain going down hills. It's just that running stores have shoes that are very expensive. My feet are wide, flat, and similar to the shape of a Celtic/Roman foot you see depicted in pictures of feet... My only demise is that I have very small feet. It is around a 4 or 5 Boys Youth or a 5.5 women's. If I try to find shoes on Amazon they are always out of size for me.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[df25ifx] (score 32, diepte 0) I have wide feet too. The only brand of shoe that I've found so far that are comfortable and come in wide are New Balance.
[df23cwh] (score 8, diepte 0) My favorite running shoes for wide feet are by Saucony. Their regular running shoes just seem designed for a wider foot (at least, they seem to fit MY wide foot). Make sure you don't get them too long.

Edit to add: I have the older model of [these](http://www.saucony.com/en/kinvara-8/27452W.html?dwvar_27452W_color=S10356-2#cgid=womens-running&start=1)
[df28sa5] (score 5, diepte 0) Asics have been my go to.
[df26qf6] (score 4, diepte 0) Altra is not frugal, but they have a big toe box.
[df263dg] (score 3, diepte 4) I love my Asics, bought them on sale. They were like $105 on Amazon. Closeout model. I have wide (4E) feet. Them or New Balance.
[df2aovs] (score 3, diepte 1) I just recently, early January, broke down and bought a really nice pair of New Balance running shoes.  First really nice shoes ever.  Losing weight and trying Couch 2 5K.  Lasted less than 2 months and customer service gave me a big ole up yours.

I have been a fan of NB since I was a kid because of monster sized feet, but this really soured me.  If I buy another pair it will be from somewhere with a very long return period and I will safeguard my receipt.
[df260yj] (score 3, diepte 0) New Balance. Nike tends to be narrow, I hear for people. 

I would go to a specialized runner's shoe shop and get a diagnosis, at least the first time. 

I buy close-out Asics. They are my favorite shoe now. New, about $200, but closeout you can find them for $100 or so. Your feet and legs will love you with good shoes. My Asics are like running on pillows.

Under $200 isn't hard. I'd give Asics a try, maybe.
[df23ua7] (score 2, diepte 1 OP) Of course! It's just I want shoes that are reasonably priced not 300+ dollars. Yeah. Seriously. And like I said, I cannot find shoes in my size at all. It's insanely hard.
[df24a8p] (score 2, diepte 2) Any decent running store should have a model or two of Saucony. Even if they have to special order your exact one, likely they'll have something to try on to see if that company's fit/support/cushioning is appropriate for your foot/running style.
[df2to28] (score 2, diepte 1) Seconding Saucony - they are fantastic! While I like Asics, I find that their breaking in period is a little much for me, while Saucony tends to break in very quickly and easily.
[df2k613] (score 2, diepte 1) I'm a runner with wide feet and have several different varieties of new balance. I like https://www.joesnewbalanceoutlet.com/ dig through their clearance till you find something in your size. Whenever one of the models that I like gets updated I buy a pair or two of the old version on clearance from them.
[df2kvut] (score 2, diepte 1) New Balance is available up to 6E for men and 4E for women.  
Source:  http://www.newbalance.com/
[df2eok2] (score 2, diepte 0) I'm  F 27/5'7/205lbs/8.5WW shoe. 


Nike Monarchs:

They are not pretty but they are only 60 dollars and come in wide/extra wide widths. I love mine! Also, ignore anyone who says you have to pay a holy crap ton of money out for a good pair of running shoes. I went through several pairs of "good" running shoes before I found the Nike Monarchs.  They come in size 4D (Amazon) which is probably a womens 5W.
[df2ijsg] (score 2, diepte 0) My foot doctor recommends Brooks Beast.
[df2rzud] (score 2, diepte 1) My husband wears a size 11.5 wide and he will only wear Brooks. He runs a lot and it's the only sneaker that will not only hold his huge wide foot, but also last. We replace his shoes once per year and demote the old pair to walking shoes. When he was wearing New Balance we would replace and throw away because the sneakers had died. Brooks are great shoes.
[df2p92h] (score 2, diepte 0) Running store or specialized shoe store. If they're good, they'll listen to you, find out exactly what kind of running you do, look at your stride, find out way you're looking for, etc. Yes, you will spend more money, but look at it as an investment in your health. Your feet are supporting your ankles, knees, back and everything else. Good shoes will prevent injuries that can derail your running. It really is worth the money, at least for your first pair or two.
[df2v93e] (score 2, diepte 0) Lots of replies here already, but check out [Lems Shoes](https://www.lemsshoes.com/). Good quality, no heel drop, and lightweight.
[df41fjh] (score 2, diepte 0) Lems, Vivobarefoot, any of the "running sandals" aka huaraches. If you have crazy feet that nothing will fit your best bet would be the sandals, you can get those custom fit to your exact foot shape/size and adjust them yourself.
[df24eq0] (score 1, diepte 3 OP) Oh those shoes! I see a lot of elderly wearing them and fitness fanatics. I hear about Asics occasionally but did not know they were great for wide feet. I'll check those out too.
[df24xml] (score 1, diepte 5 OP) That's how much I spent on the Nike Roshes. They're awful. I only bought them since they were a casual shoe that looked aesthetically pleasing and okay for school attire. If I knew I would be walking so much all the time I would have bought better shoes. Honestly, my feet hurt after an hour of walking that I end up being less active in general.
[df2gwlm] (score 1, diepte 5) +1 on Asics Nimbus line of shoes. Been using them religiously for the past decade. You can typically find them on sale for ~$100. Occasionally try other shoes here and there - and nope, go right back to my Nimbus.
[df2h2zb] (score 1, diepte 6) There you go. That's what I wear.
[df23vwd] (score 1, diepte 1 OP) Oh wow! I'll take a look at these.
[df32hnz] (score 1, diepte 1) Saucony is definitely my go-to brand having wide feet! I did New Balance for a while, but after I found Saucony nothing can really compare. They're lightweight and breathe well, and can withstand a lot of use without falling apart. When I break out my old New Balances now, they feel so heavy and clunky in comparison - I don't know how I thought they were ever comfortable (though perhaps my stride changed).
[df2mb5l] (score 1, diepte 2) Man, that really sucks and sounds deflating. I just checked their website and it says that they have a 30 day return/satisfaction policy. A month warranty on shoes? That's horrible. I have wide/flat feet and NB were the ones that consistently fit. Bummer.
[df2ztx2] (score 1, diepte 1) NB are our go to for cleats for my teen with wide feet. Very comfortable in sports/agility type situations.
[df2q16j] (score 1, diepte 2) > 6E

Still too narrow for me! The molded cups cut into the side of my foot :(
[df2w5gi] (score 1, diepte 3) so what do you usually wear?
[df2hfiv] (score 1, diepte 1) I concur. They and Brooks Ghosts are the only shoes that fit my hoof.
[df27csq] (score 1, diepte 0) I've always stayed away from Nike because they're usually narrow, but I found a pair of Nike Free Run shoes on clearance at Dick's Sporting Goods that fit me well. I also have small feet (women's size 5.5, I often buy kids sizes). Dick's didn't have my size, but I found the same shoes online for an even better price ($45 for a kid's size). The width fits me perfectly, although honestly I probably should have gone down a half size because there's a bit of extra room in the toe area.
[df27qs7] (score 1, diepte 0) Most new balance shoes can be purchased any of 4 or 5 widths.  Go try a few pairs on you'll find something that causes less pain.  Because I wear 13 4e I can often find them cheap on closeout or online but less selection of colors.
[df2bb8g] (score 1, diepte 0) I have wide feet, and New Balance has been great for me as well.  The Minimus trail shoes (what I wear) is snug but not tight, and very comfortable.  They're less than $100, especially if you catch a sale.
[df2i0rg] (score 1, diepte 0) I'd suggest going into a local running store to get fitted for your first pair (not so frugal, but you're paying for their service, and it really does help to get fitted correctly). 

The frugal part: Then, once you know what shoe you like, keep an eye out for them on Shoekicker.com, which searches shoe websites to find the cheapest pair in your size.
[df2scoa] (score 1, diepte 2) Since this is r/frugal, there is a Brooks outlet in Bothell, WA that has great sales. They might mail-order. You can only get what they have on hand (usually last year's model) so it pays to call on the regular to see if they have the size & style you want.
[df2iksj] (score 1, diepte 0) Take a look at skechers, I have unusually wide feet and I've been happy with their running shoes. Their factory stores usually have the best prices.
[df2k1k9] (score 1, diepte 0) Womens shoes are not normally as wide as mens, so a 5.5 womens wide is harder to find. Brooks Ghost. New balance 1500 Should be under $120 for either

Are you sure that running shoes are the right type of shoes for what you are doing?
[df2oold] (score 1, diepte 1 OP) Oh why do you ask? I'm not sure what you mean. I walk dogs as my job and at times we are on rough terrain. Especially when I  try to run or go down hills, my toes start getting numb and eventually starts stinging. When my feet hit concrete I do not feel support and it's a hard impact.
[df2q56o] (score 1, diepte 2) There are a lot of different types of running shoes. Minimalist running shoes do not provide a lot of support or cushion. Running shoes in general are lighter weight and do not provide as much support as something like trail runners or boots.  There are also other kinds of running shoes that provide more support than the minimalist ones especially if you have pronation. I would look at hiking shoes/boots especially if you are getting numb toes with running shoes.
[df2kfbs] (score 1, diepte 0) Look for stability shoes by ascics idk if thats how you spell it.  
Anyway, they have a good quality budget option for running and stability + its good for wide feet.
[df2qfo1] (score 1, diepte 0) Go to a running shoe store!!!!!! Seriously those people can figure out what the best shoe is for your feet and they tend to have access to wide shoes. I had really terrible top of the foot pain due to shoes that were either too narrow or wide but ill fitting. A local running shoes store found me some Brooks shoes that got rid of the problem and really improved my quality of life. Even better, I looked at the shoes online afterwards because I was curious and the store actually gave me a better deal than any reputable online shop
[df2sz63] (score 1, diepte 0) Hey here! I have duck feet *(seriously.... shaped like a duck...wide in he toe area and skinny at the heel!)* and Brooks are the most comfy ones I have ever bought!
[df2tibw] (score 1, diepte 0) I would have your feet sized. For years, I could not find proper fitting shoes, just dealing with pain and disappointment. It turns out I need a 4E width. The "wide width" shoes you find in most shoe stores is E, on occasion 2E. And I wear a 5.5-6.5 depending on brand, and you don't find many in that combo.


I agree with everyone else regarding New Balance. The New Balance 1540v2 are the only ones I've found that fit comfortably, while still looking like sneakers. They usually last me a little over a year, and by then I've worn holes in the side and grooves in the soles.


They are a little pricey, around $150 on Amazon, but worth it for the comfort and how well they hold up.
[df351ik] (score 1, diepte 0) vivobarefoot has wide soles at the distal end of the foot, downside is that they have no heel or cushion so they will take time to get used to. But they are great for your walking pattern once you do!
[df35a7n] (score 1, diepte 0) Print out a foot measure tool, measure the exact size of your feet then go on amazon. I am 15 3E and i find shoes for 30-60 on there all the time. The trick is to shop first by size then by look and brand.
[df3ahjx] (score 1, diepte 0) [Hitchcock Shoes](http://www.wideshoes.com/) (literally wideshoes.com) has a decent cross-section of shoes, if you want to get a sense of what brands work with wider feet. They have a fairly generous return policy, too, so you should be able to order 3-4 pairs and send back the ones that don't fit.
[dhupsb3] (score 1, diepte 0) For Wide feet people New Balance shoes are the best and quite affordable at the same time as it offers stability and motion control. You can read about it here https://toprunningshoesforflatfeet.com.

Let me know if you need more help or if you want some other brands for yourself. I'll be happy to guide you.
[dhwrtzh] (score 1, diepte 1 OP) Posted this two months ago, heh. Thank you for the article! I actually bought New Balance a couple days after I posted this thread. I forgot the exact name but I got shoes that were in d-width. I never even knew that was a thing for shoes. It was hard going into stores since they didn't have the correct sizing so I ended up buying them online. 

Speaking of which, I would love to ask you if you knew shoes that had d-width that aren't too flashy? I don't really like colors on my shoes and I just want a simple design that looks great.

=== THREAD 1klbgbt ===
SUBREDDIT: r/Frugal
DATUM: 2025-05-13  SCORE: 15  REACTIES: 45
TITEL: Guilt for buying expensive work shoes
POST (source_id=post):
So I work long 12 hour shifts and usually wear a pair of clogs or sometimes a pair of nikes that I've only used as gym shoes.  I've noticed that every once in a while my feet hurt at work when I'm standing in place for a long time instead of walking, when I"m walking it's fine.  But this weekend I decided that its probably cause my clogs aren't the best cushioning and I probably do need a more supportive pair of work shoes so I decided to splurge on a brand new pair of On cloud shoes. They feel amazing and so much better than even the nikes but they cost $170. 

  
I think the guilt comes from the fact that I could just wear my nikes.  I got my nikes a few years ago from a thrift store really cheap and they were brand new at the time.  I've been going to the gym regularly and have been using them for that, but if I was going to save money I could also just wear those to work as well. And partially, I just also like the aesthetic look of the on cloud shoes.  I guess I really don't NEED them, but they are nice to have so I just feel guilt.  Should I keep or return?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ms4wtsn] (score 106, diepte 0) Wearing old shoes on the job can lead to pain, damage to your body and expensive medical bills. Sneakers wear down with wear and time. While we like to be thrifty of course, buy buying appropriate footwear, you're preventing greater costs in the long run.

Keep the shoes.

If they end up working, you can always set up an ebay alert for that specific model. When a new version comes out, discontinued versions will end up on ebay for cheap.
[ms4xxcc] (score 30, diepte 0) Keep them. Liking how something looks is a legit reason to keep them. You work on your feet.

You sound like you're frugal. You've been wearing your Nikes for years.

Frankly, I'd buy two pairs of those shoes and alternate them. (Let one pair air out fully and rest between shifts.)
[ms519ot] (score 19, diepte 0) Feeling guilty about spending money on important items defeats the entire purpose of frugality, which is to reduce/eliminate wasteful and unnecessary spending and direct it toward more practical and worthwhile things. 

Few things are more worthy of a splurge than quality shoes, pillows, and mattresses.
[ms51nxw] (score 14, diepte 0) You NEED them. You need to take care of your feet or they will fail you. Buy some compression socks while you’re at it. I recommend Sockwell. Being frugal is getting good shoes at a good price and saving that the money you would lose on healthcare and lost wages down the line.
[ms53v0f] (score 8, diepte 0) The day will come when everyone you know will complain about their knees, hip, or back, and you'll be bemused, because you wore good shoes, and don't have those problems.
[ms581bx] (score 8, diepte 0) Wearing bad shoes to work (or other physical activity, but work first ad foremost - it's 8 or more hours a day) is the worst possible case of false economy. You need your body, your joints, tendons and spine - if they fail, you will be no longer able to work. 

All my clothes are old, thrifted and cheap - all, except bras and work shoes. These two need to *work*.
[ms5ejal] (score 8, diepte 0) Nothing is more frugal than increasing your comfort and productivity at work.
[ms4yayr] (score 7, diepte 0) My goto work shoe was ,San Antonio Shoe Company Ambassador Oxford line.  Was $250 new in 2013, would walk between 2-4 miles daily (measured) between concrete factory to carpeted office.  I just sent them in last month for resoling for $150.  That makes the total cost over 13 years to be $31/year.  A hell of a lot cheaper than a new pair of cheap shoes 1-2 imes per year.
[ms5jg4l] (score 6, diepte 0) If your feet hurt, your whole body hurts. Quality shoes are a good investment.
[msb1tk1] (score 5, diepte 0) They help you earn your living. They’re an important work tool. Spend the money.
[ms58ayx] (score 4, diepte 0) Bro, chill. Be frugal, not cheap. Invest in your body.
[ms5a7jw] (score 4, diepte 0) Good shoes are worth the money. And now you know that you like that brand and what size you wear in it, so you can watch for future pairs on clearance and not spend full price.
[ms5aftm] (score 3, diepte 0) Keep.
[ms5r5su] (score 3, diepte 0) Your back being injured from poor shoes will cost x100 what those shoes cost
[ms67657] (score 3, diepte 0) good work boots are worth investing in. your knees will thank you in 20 years.
[msajzn9] (score 3, diepte 0) Being frugal=/=being cheap. Frugal means being smart with how you use your money. 

Don't skimp on the things that are between you and the ground. My work boots cost me >$700, but I don't have foot and ankle pain and have re-soled them several times now. They have paid for themselves many times over. Medical issues later in life from improper footwear now will cost a lot more than even the most expensive pair of shoes/boots.
[ms4y0lb] (score 2, diepte 0) When you bought the nikes from the thrift store- they were already broken in and the insoles lost their support.

If the grip and shoes are still in good shape - replace the insoles with dr scholls with arch support 

Take out the old nike insoles and trace/cut over the new insoles
[ms58vi2] (score 2, diepte 0) As someone who did 12 hours per day standing with 5 miles of walking over the course of those shifts: keep the shoes, your body will thank you
[ms5u7c2] (score 2, diepte 1) Watching for sales and deals is the Pro Tip. My GF has at least 2 pairs on deck as she can quickly wear out shoes [even quality shoes] at work.
[ms5bxh6] (score 2, diepte 0) Proper footwear is for your health and safety. I made the mistake of wearing loafers and my knees were hurting. I need crocs.

Also,
You should get new footwear every year as recommended by doctors.
[ms5cqlf] (score 2, diepte 0) Keep them and consider the value of 1) not having sore feet and 2) possibly saving on medical bills down the line.
[ms5h1pd] (score 2, diepte 0) Having nice shoes is very worth it to me, so I would keep them. 12-hour shifts are miserable when your feet hurt, and there is no need for that. It's ok to take care of yourself and have nice things.
[ms5osa8] (score 2, diepte 0) Looks like someone hasn't read the story about the poor person replacing their shoes every year because cheap and deteriorated, and the rich one buying an expensive pair only once in ten years, making the total cost of "owning shoes" over the years cheaper for the rich person!

Tales aside, I think you should just ask yourself : Do those new shoes protect you better on the job than those thrifted Nikes? If yes, then consider them a very smart investment on your health and future. If not, then, maybe are they unnecessary.

Also, note that shoes, like batteries in smartphones, have a fixed "life span". The same way an iPhone becomes a CablePhone after 5 years, your Nikes may have lost all their cushioning / protective benefits after a few years, and not only is it expected, but it's accounted for by conscious runners, as an example
[ms5swf4] (score 2, diepte 0) Not something to be guilty about. 

Good quality shoes are a must. First they just last longer. I buy Merrell shoes that are $120-ish but they last as long as 6 pairs of $40 shoes and are far more comfortable. Bonus they have far better traction as well. Secondly they are designed better and my arthritic feet hurt far less. Third my podiatrist says the are better for me than the cheap big box junk I used to wear. 

Sometimes the more expensive, better designed, better quality product is the long term frugal choice.
[ms5tqau] (score 2, diepte 0) First pair to check them out is worth $170 to be nice to your feet and body should not cause guilt. Second pair, not bought on sale can make you feel guilty. 

I ended up in a job role that required a lot more walking than previous roles. By the end of the week I bought an expensive pair of walking shoes because of the support and they saved my feet. Found an outlet and bought a few pairs at discounted prices and then subsequently online. They were well worth the price.
[ms5vtaa] (score 2, diepte 0) Keep them. I don't consider them as a splurge because you need to be comfortable at work to keep yourself healthy. Sure, you could just wear the Nike's, but they are a few years old. Even the most frugal of us deserve something new and nice once in a while.
[ms7we75] (score 2, diepte 0) Keep the nice shoes. Your body will thank you when you’re older.
[ms91ih7] (score 2, diepte 0) You spend 1/3rd of your life in bed, and earn all of your money on your feet (if you're like, a normal human). Don't skimp on bed or footware. Never. Ever.
[msfyx63] (score 2, diepte 0) its only non-frugal if you arent going to use em. taking care of your health and joints is VERY frugal because that kinda stuff compounds into medical issues down the line.
[mslzvwi] (score 2, diepte 0) As a rule of thumb, I buy best quality I can afford for what separates me from the ground.   
Shoes, Mattress mainly.
[msm8htb] (score 2, diepte 0) Keep the shoes. 

Feet are REALLY important. Having good quality shoes that actually fit YOUR feet is the best way to keep your feet feeling good. If your feet feel good you can work harder and longer so it's really an investment in not only your body but also your job. 

I absolutely splurged and took my son to the fancy running shoe store to have his feet measured and to get recommendations for shoes. $160 later, my 11 year old book worm nerd of a kid who never wants to particiapte in sports is actually jogging (okay, this has more to do with a scout requirement than anything but still...it's progress) and I think some of it has to do with his feet dont' hurt anymore.
[ms5tcwf] (score 1, diepte 1) SAS footwear is amazing. I bought 2 pairs of sandals in early 2021 and they are still in great shape. Sandal season where I live is 9-10 months a year. They are definitely worth the price.
[ms5d115] (score 1, diepte 0) On Cloud has a website for discounted shoes. I got a pair that were brand new but returned for some reason for less of the cost.
[ms5f42y] (score 1, diepte 0) Wear the shoes that protect your feet. You’ll need them forever.
[ms5fo8d] (score 1, diepte 0) My podiatrist recommends New Balance with some good arch support insoles.
[ms5fwe7] (score 1, diepte 0) You need to take care of your feet. If you work on your feet, you must make sure you take care of your feet!!!
[ms6ft4z] (score 1, diepte 0) Everything is connected to your feet when standing on them all day at work. Treat them right and it will pay off in the future. New work shoes are a heck of a lot cheaper and time saving over weeks of physical therapy sessions and other doctor visits for knee, back, hip, foot and/or ankle pain.
[ms6g79r] (score 1, diepte 0) Your body, your feet, and your health are worth money.  Maintain the temple.
[ms6lr03] (score 1, diepte 0) It is not frugal to use cheaper equipment that creates long-term harm. And pain is not good for you, even if it is just the mild soreness you’ve been standing on all day.
[ms6nh8f] (score 1, diepte 0) Don’t feel guilt — enjoy them!!
[ms6wa3a] (score 1, diepte 0) No you should not return them.  One thing you should always pay more for is comfortable shoes especially since you are on your feet for 12 hours.  When your feet hurt everything else hurts.  If you can work then it’s a financial issue.  This is the one thing I do splurge on is comfortable shoes.
[ms6yzwr] (score 1, diepte 0) “buy once, cry once” 
they’ll last you in the long run
[ms7a9xg] (score 1, diepte 0) Keep the Nikes to wear every once in awhile to work, so your new shoes stay nice longer!
[ms7ga6x] (score 1, diepte 0) If they genuinely keep you comfortable, then they aren't a waste.  
  
I used to wear the crappiest nonslick shoes in restaurant work. $30 pairs and I hated the end of shift. My feet would be so sore, I would be in pain and trying to rub the pain out at the end of the day etc.

Now in a better retail job, I wear Brooks on the daily. Comfortable running shoes a bit more better fit for me. It's going to sound silly, but find out what nurses around you wear, because they are on their feet for 40+ hours a week a week as well and on a more limited budget, so they will know all the ins and outs of shoes.  
  
And you know what? The newer more expensive shoes I wear now are GREAT. I can be on my feet all shift and come home and actually feel like I can still do stuff. I will *never* wear crappy shoes again. And I'm sorry but cheap nike/adidas/etc are in that category too, because they make a wide variety of them. For sneakers now I have to stick with big brand running shoes, ones like Brooks or Hoka or On Cloud or etc. Sure they cost more but they are well worth it.

Also tip #2, it will hurt the wallet more short term but save you long term, don't buy just one pair of work shoes! Buy 2 or even 3 when you find one you like, and rotate them! Rotate between them and they will last much longer. After I started doing that what makes me throw them out now is when the tread on the bottom is worn down like a tire, and not when the backs are falling apart like I used to have to do.
[ms7l567] (score 1, diepte 0) I went on On Cloud's website and found a section where they sell last year's (or last season's?) version of their shoes for quite a bit less than their original retail price. I paid about $90 for some $160 shoes. As a side note, the first pair I got developed holes in the lining along the heel in the first 10 days of wear and OC graciously gave me a credit to get another pair of shoes. Now, after a few months, the 2nd pair has begun to develop a hole as well. Maybe I'm just unlucky or these shoes aren't for me, but I think I'll give Hoka's a shot next time.
[ms7w1k3] (score 1, diepte 0) I say this as someone who's had foot surgery and now has to wear shoes with specific traits so I can walk without pain:

It's worth investing in the things that keep you off the ground. It's worth protecting your feet. Being able to walk long term is so important.

I'm not saying that necessitates buying expensive things, just that if something works for you and is supportive then it's worth paying more for.
[ms87kcu] (score 1, diepte 0) You absolutely deserve to not have foot pain while you work and if these shoes do that then you absolutely need them!
[ms9gquf] (score 1, diepte 0) Comfortable shoes are a place to spend money.  You should get 2 different pairs and alternate them to extend wear.  Having good supportive shoes will improve your biomechanics and be better for your body
[ms9sc56] (score 1, diepte 0) Two options, here. Keep what you just bought, or invest in amazing insoles for the thrifted shoes. 

I’d make the call based on tread left. 

I work in Keens, because I generally hate shoes, and these are wide toe box and a bit of cushion. I’m on pair two since 2017. And just started wearing pair two. Pair one is now my gardening shoe, since my partner is always on me to wear shoes in the yard.
[mscjnja] (score 1, diepte 0) Oh stop.  Seriously.  There's a major difference between paying for quality items like supportive footwear for a job where you're standing a lot and buying junk you don't need.  The former saves you money in medical bills later down the road.  Sometimes you have to look at the long-term, not just the immediate.
[mscr716] (score 1, diepte 0) Spend money on anything between you and the ground, like they say.  Good, comfortable, work shoes are worth more then their weight in gold.  You are on your feet all day, and said you needed more support.  You also said they are working.  If they are working keep them, and replace them when they stop working.  They might stop working before they look worn out, replace them anyway.  

It's a spend money to save money situation.  Spend money on good shoes so you don't have to spend money on physical therapy down the line
[mse6oo1] (score 1, diepte 0) Cost of doing business. That's it.
[msfve2m] (score 1, diepte 0) just wait till you find out how expensive hip surgery is
[msgimrd] (score 1, diepte 0) I've always said that I'll buy clothes at Goodwill but will pay a lot for good shoes. They are literally an investment in your health.
[msgregm] (score 1, diepte 0) It's frugal to buy shoes that cost hundreds to prevent medical bills later that will cost thousands.
[mspmo4r] (score 1, diepte 0) Good shoes are like a good mattress, an investment that will pay off years down the road when you get old.
[msqc0pa] (score 1, diepte 0) Frugal, not cheap!
[msrff7r] (score 1, diepte 0) There are a few things that shouldn't be skimped on and work shoes are one of them. Good shoes now are better than doctor bills later.
[mss8r0k] (score 1, diepte 0) Buying comfortable shoes even if they are expensive is being frugal. Trying to keep working in old shoes is needlessly punishing yourself. It’s not like you are buying $3k Louis Chanel or something.
[mt8o8fh] (score 1, diepte 0) I buy my shoes at Winners/Marshalls 

I know it’s hot or miss when you’re actually shopping for something but it’s a store that I have had luck with.

And I still can buy good name brands & not junk.
[msi4ex4] (score -1, diepte 0) Is its guilt or are you just attention seeking here?
[ms5734q] (score -4, diepte 0) Return. Unless you're a Rockefeller. Then keep and write them off on your taxes.

=== THREAD 1kvj6oo ===
SUBREDDIT: r/WorkBoots
DATUM: 2025-05-26  SCORE: 104  REACTIES: 45
TITEL: I finally took control of my feet
POST (source_id=post):
For reference, I’ve been in multiple different kinds of blue collar work throughout my life, but finally settled into commercial plumbing, specifically a special projects division. My whole life I never cared much about boots or shoes and bought what looked good to me without a thought of what it was doing to my feet, which is now at almost 28 years old starting to bite me in the ass with plantar fasciitis and my toes are curling over each other. So I went and made my first gut-wrenchingly expensive boot purchase to help and take control of my feet, with a massive toe box, wide size for my wide heels and the balls of my feet, and custom inserts. They are extremely comfortable and just wanted to be proud of myself lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mu9yrcd] (score 29, diepte 0) "gut-wrenchingly expensive". You must not know about the PNW boots. See JK, Nick's, White's, Franks, Wesco for some expensive work boots.
[mua0i42] (score 12, diepte 0) These are my favorite boot! Good choice. Grease those puppies up!! 

Also, I don’t think red wing will repair these, but a good cobbler will!
[mua7ooi] (score 11, diepte 2) Nick's builder pros are the only boots that completely healed my feet from plantar fasciitis. I had it really bad. I wore all the brands, redwing, Danner. Nothing worked. I'm sold on nicks. Expensive but worth every penny.
[mu9yxn0] (score 9, diepte 1 OP) Damn you aren’t kidding, those are some wild prices. To me they were pretty expensive considering what I’ve bought in the past, but yeah they’ve got nothing on those.
[mu9y6u8] (score 8, diepte 0) Pay top dollar for two things in life: your boots and your mattress. They’re where you spend 80% of your life.
[mu9z5s2] (score 8, diepte 1) My father in law always said “Never cheap out on the things that keep you off the ground; shoes, bed, and tires”
[muadc9j] (score 8, diepte 1) Baby steps man. He’s a first time buyer.
Maybe he’ll work up to those.
[mu9x9gs] (score 6, diepte 0 OP) Also for reference, I am a size 14 wide even in the king toes
[mua0osh] (score 6, diepte 1 OP) They did warn me (after purchase haha) that they won’t repair them but he did also mention there are cobblers that will do it. What do you recommend in terms of oiling them??
[mua11oz] (score 6, diepte 2) I like obenaufs! I works well for me working outside in every kind of condition. I’m on my second pair of king toes and have never had my feet get wet!!

Also, these puppies get warm!!
[muani64] (score 5, diepte 0) King Toe boots are all I buy. Invest in some custom orthotic insoles, your feet and back will be thanking you.
[muc8ycj] (score 5, diepte 0) I love the King Toe boots! I’ve worn my pair for years as a cabinet maker and cabinet installer, residential and commercial. I think you’ll be glad you made the purchase.

https://preview.redd.it/mij93pt1q43f1.jpeg?width=4032&format=pjpg&auto=webp&s=d87226d9ce2354f2374f7299d129b13753e88547
[mua1hlh] (score 4, diepte 0) Those are my work boots! Buy a new pair every time they get wore out, I kinda wanna try others but I know I like those and spending that kind of money on something I may not like as much just sounds like a bad idea so I'll wear those forever lol.
[mub88em] (score 4, diepte 0) You should be proud. Totally worth it. The way I think about it, some days I spend more time in my boots than out of them. If I'm going to spend that much time, it's worth spending the money.
[mubokji] (score 4, diepte 0) Definitely comfortable but they don't last. Just a heads up
[mugc2ko] (score 3, diepte 2) Linemen need them for our polle climbing gaffs to stay in place. Always hated the way the look and they're uncomfortable as hell with steel shanks, so ive got working boots and climbing books ill take the 2 minutes to change if ive gotta climb. Some old guys can call us boot changing b***hs all they want, but my back/feet aint hurting and im not wearing out my $500 climbing boots just walking around.
[mua3gys] (score 3, diepte 3 OP) Good to know and thank you for the recommendation!!!
[muacryx] (score 3, diepte 1) is it because of the glued sole?
[muah9hi] (score 3, diepte 2) Yeah
[mublylk] (score 3, diepte 0) Just avoid steel toes if you can. 
And try a good orthotics. 
Hi Arch type. 
Foot doctor once told me. Most orthotics are not high enough. 
You have to break into him slowly.
[mud26zr] (score 3, diepte 0) Those are my boots. I get two pairs and spread the wear over 5-6 years.
[mue2564] (score 3, diepte 1 OP) That’s awesome to hear
[mudkmde] (score 3, diepte 0) I went through exact same process and purchased the exact same boot and never looker back. Makes my work day a lil easier
[mudviet] (score 3, diepte 0) Yeah, start taking care of your feet now. If you think it’s bad at 28 wait till you’re 42. I know it feels like a lot of money. Especially when you’ve got little to no money but it’ll be worth every penny. After over 20 years of working factory machinery and warehouse work I can assure you your back and knees will thank you as well as your feet.
[muiuan7] (score 3, diepte 0) Welcome to one aspect of adulting. Gotta take care of the body if you want it to last
[mudvyny] (score 2, diepte 2) Definitely words of wisdom to live by.
[mueef63] (score 2, diepte 4) The 55 is what healed my feet. I have a pair I recently got in the hnw last with honey vibram sole. So I have both in solid rotation for work. the 55 was in vibram 100. My next pair I plan on getting the 55 with honey vibram.
[muf2cv3] (score 2, diepte 2) Redwings still carry a hefty little dollar though for non-handmade! Great quality too!

Still… you can’t beat a pair of Frank’s!
[muc7hyf] (score 2, diepte 1) Why all them fancy boots have tall lady like heels on them?
[muhjpuj] (score 2, diepte 2) Any mink oil will do. If you really want to take care of them you can order some saddle soap and a brush to wash them too
[mubef82] (score 2, diepte 0) Big fan of the King Toe. I’ve moved from them now, but will always be a fan
[muc2ac2] (score 2, diepte 0) Same problem and same solution here. I bought them a week ago and theyre probably the only boot im going to buy from now on
[muc68ng] (score 2, diepte 0) I have the 8'' pair. They are now retired and living in the back of my truck as "spare boots" but they had seen the country multiple times working research Ag. Good choice! You will not be disapointed!
[mucpf6e] (score 2, diepte 0) I have the same ones in wide. Yes, they’re expensive but mine are in year 3 and I’ll get a couple more years out of them. The insoles wear out quick so I get Dr. Scholl’s work gel insoles.  Mink oil then every once in awhile and they’ll last a long time.
[mucxuzm] (score 2, diepte 0) I'm personally not a huge fan or redwing because the break in period is almost torture. I prefer thorogood boots. But still  a nice pair of American made boots. It makes all the difference having a quality pair of boots. FYI don't let anyone convince you that you need to spend $600 on boots. The value added when spending over $300 is not at all worth it.
[mudx510] (score 2, diepte 1) Not all Redwings have a bad break in period. A lot of their Worx and Irish Setter lines are comfortable right out of the box. I think you sacrifice a little longevity for comfort but for only a couple hundred bucks every couple of years it’s not too bad. Especially if you get boot vouchers from work to help offset the cost.
[mug9rrc] (score 2, diepte 2) I've worn their kasota boots for years. I could do about 10 miles in them right out of the box.
[muj9zrs] (score 2, diepte 0) As a guy with planter fasciitis wedge soles are better. I have Red Wings as well but have the wedge sole. I’ve never looked back.
[muedjh6] (score 1, diepte 3) What last did you get?
[mueemsn] (score 1, diepte 5) It's such a high heel and I've got that flat feet. I've been afraid to take the plunge on that last.
[muejej1] (score 1, diepte 6) The hnw is much lower. But I thought the same thing. I was intimidated by the high arch but it's exactly what my feet needed. I got used to them really fast. Break in is different for everybody. Some say 100-200 hours. I wore mine around the house a couple hours, then when full throttle with them at work. 12-14 hour days. Feet never hurt.
[mvwcts6] (score 1, diepte 3) What really heals your feet from plantar fasciitis is intense stretching, and rolling the bottoms of them on a lacrosse ball while you watch TV in the evening. You need to break up the scar tissue that’s binding the fascia, stretch it out, and get it to heal in the stretched position. Babying it is the wrong thing to do. Then, comfortable boots that fit right keep it fixed
[mucdcnn] (score 1, diepte 2) They don't. Nicks even offers zero drop.
[muce0es] (score 1, diepte 2) It's partly because of the sole, it has an arch towards the ground so it's to keep that up, and the other part is for climbing ladders and the like iirc, Rose Anvil has a video in the history of the heels of boots
[mucuo00] (score 1, diepte 3) I was just being silly, but that makes sense, I'll check out the video.
[mvhvlae] (score 1, diepte 2) Helps with digging into the ground when working in the forest, they also help with arch support.
[muy012t] (score 1, diepte 1) Why? I was thinking of getting these. Dont need safety toe and the large toe box sounds comfortable.
[muzxusl] (score 1, diepte 2) The King Toe isn't made by RW, it's made FOR RW... Not made well, nor made in the US.
[muzywhd] (score 1, diepte 3) Well, my favorite red wings i used to wear, they dont make anymore. After looking at JK boots, these red wings look pretty affordable. 

I would much rather have a quality product made in the US. Any suggestions?
[mv237lc] (score 1, diepte 4) The Dynaforce and Supersoles are us made and solid. The Dynaforce soles last longer, but the Supersoles... soles last longer. Better leather and both can be resoled. I resoled mine at home with Vibram lugsoles.
[mubyt5n] (score 1, diepte 0) Do they match your purse and belt?
Next time check the men's section.
( sorry, that's what we say to all the new guys.with new boots)
[mugluqq] (score 1, diepte 3) My Ely’s were like that too. Great boots for only $150 at the time. I think they’re slightly more now. I got a good 2 years out of them before the lining was shot and the steel toes were peeking through. My Kittsons are almost as comfortable but they are a more traditional work boot vs the hiker style work boot. Their break in wasn’t bad at all.
[mvn95s7] (score 1, diepte 0) Nick’s Builder
[mubn7sa] (score -2, diepte 0) Not one of their better boots...

=== THREAD cevlr7 ===
SUBREDDIT: r/pharmacy
DATUM: 2019-07-18  SCORE: 424  REACTIES: 45
TITEL: I'm sitting here on BREAK. I have my feet up I'm waiting for my food to warm up. I told a patient she had to come back for her medication before I left and she said "That's okay! You guys deserve a break". This feels so damn weird
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eu58dja] (score 112, diepte 0) Weird. I just heard the normal “well can’t the pharmacist come back from their lunch and finish eating later? It’s almost 2pm! They shouldn’t be having lunch now!”
[eu588do] (score 66, diepte 0) "You don't have time for a break." - Larry Merlo
[eu59o87] (score 55, diepte 1) Lmao. Of course. *Obviously* they should be having lunch *later* than 2pm...
[eu5qfqx] (score 45, diepte 0) I saw a notice on my local drive thru window and I smiled.  

Good for you guys, you deserve it. 

&#x200B;

Love, A nurse who wants the same for herself.
[eu59u6j] (score 37, diepte 0) It's a trap... it's a secret shopper
[eu5cbno] (score 37, diepte 0) God I wish my pharmacists would do this. They’re so stressed and I feel awful for them, and they inadvertently take out a lot of their frustration on techs
[eu5djpj] (score 26, diepte 3) Break?  Lunch?  Bathroom?  What language are you guys speaking?  Never heard these words around pharmacies before.
[eu59ww9] (score 21, diepte 2) Really, shouldn't be having lunch at all, or bathroom breaks... lol jk
[eu66lzc] (score 17, diepte 0) I’d rather have a well rested, fed, happy pharmacist then a tired, hungry or sick pharmacist any day. That is coming in as a technician or a customer.
[eu5b3on] (score 13, diepte 0) YESS!!! Win for PHARMACISTS!!!
[eu5u9vt] (score 13, diepte 0) /u/bradtice thank you for your service. We have won.
[eu67nxz] (score 12, diepte 1) My old district started taking breaks because all the pharmacists started to complain.

When our pharmacist went on a 30 minute break it was weird to tell people to come back in 30 minutes and then have to argue with them about the pharmacist being on break.
[eu5vugi] (score 10, diepte 1 OP) I get one of the microwave dinners they have in the store.
[eu725tu] (score 9, diepte 1) We actually had a nurse (retired if I remember right) complain one time because she had to scarf down her sandwich in a closet or something everyday. Apparently since she didn’t get a lunch break, neither should the pharmacist. 

Yeah, no one should have to do that.
[eu628qo] (score 8, diepte 1) Anybody remember that episode of House where they kill the foreign warlord on purpose with a statin? I think Larry is just as bad as that guy. He’s definitely killed people.
[eu5vvyk] (score 8, diepte 1 OP) They're Cloudsteppers from Clark's they're so comfy!
[eu73lfz] (score 7, diepte 1) Customer said “it’s dinner time. Why are they on lunch now, at this hour.”  Like, are you for real?
[eu5bvuh] (score 7, diepte 0) What kind of sorcery is this?? /s
[eu5x00h] (score 6, diepte 1) Larry Merlo- http://www.kickvick.com/wp-content/uploads/2015/07/ocd-imperfection-a-09.jpg
[eu5wy88] (score 5, diepte 1) Delivery
[eu7mu53] (score 5, diepte 1) Hot pockets that they have in store were my go to. That or a bag of Cheetos hot fries and beef jerky with a red bull to drink.
[eu5iwrv] (score 4, diepte 0) I love decent humans
[eu5r219] (score 4, diepte 0) Those shoes... how do you survive in those shoes
[eu9ol0z] (score 3, diepte 1) What kind of horrible knobjockey could say something like that to another human? And who’s balls did they steal to think they wouldn’t get the literal shit slapped out of them for saying it?? 

Jesus people are just assholes man.
[eu631x6] (score 3, diepte 1) They’re Clark’s. Their only function is to be comfy af
[eu6tu35] (score 3, diepte 1) When I worked at Rite Aid (as a tech/intern...which is the only reason I got to eat lunch) I had all sorts of meals I would make up out of whatever they sold in the store. Dried pineapple chunks with salted sunflower seeds was one of my favorite.
[eu64tok] (score 3, diepte 0) I notice when shopping at Wal-Mart today the pharmacy was closed for lunch!  Pharmacists and techs deserve breaks :)
[eu72zv7] (score 2, diepte 1) Yep, in addition to the layoffs and cutting down on hours, they’ve decided that pharmacy’s must either consistently close for lunch, or never close. Since they’re cutting hours though, that means that more stores have to close everyday for lunch as I suspect that more stores are now working with only one pharmacist all day. 

Fun fact: the layoffs were determined by a random algorithm designed by a third party company- so it’s all fair! Isn’t it great knowing that you could lose your job thanks to a random algorithm!
[eu6hc13] (score 2, diepte 3) I use it a lot.
[eu73700] (score 2, diepte 2) Ayyyye. My old pharmacy, we had each other’s food/drink in each other’s phone’s history. Every 1-2 weeks we’ll be like “I’m ordering pizza/Starbucks/Chinese/etc, what you want?” 

Uhh nothing. 

“That’s fine, I’ll order what you got last time.” 

My new pharmacy isn’t as cool. Strict rule on no food in the pharmacy.
[eu9jmhn] (score 2, diepte 2) And some ranitidine?
[eu9c2ze] (score 2, diepte 0) What’s lunch?
[eugxs7g] (score 2, diepte 1 OP) Maybe I'm lucky because I have really strong techs, but my pharmacy doesn't close when I'm on break. So we got in the habit of me verifying the whole que and them filling like crazy while I'm gone and we do just fine.
[eu5xuua] (score 1, diepte 2) oh good. they don't look good at all from afar 🤐
[eu73ahj] (score 1, diepte 3) Yeah, we're not allowed food. Only the RPHs are. We have to eat in the break room.
[eu75mvq] (score 1, diepte 4) My old, old pharmacy PIC allowed food. As long as nothing was left overnight and of course whenever we had visits.
[eu7kmai] (score 1, diepte 1) You're flair tho. :D
[eu66zuu] (score 1, diepte 0) That's rare for a customer to say. I had a customer yell at my wife (cashier) for taking care of the patient she had on the phone and it took so long for her to be helped. It was a minute and a half and my wife was in the middle of the phone call when she came to the register.
[eu67fh4] (score 1, diepte 0) Forgot what sub I was in, if this was /r/EMS we’d be afraid you’re trying to draw a curse! (Never put your feet up in quarters or waiting for a call, its bad luck). Good on you, OP
[eu7grpi] (score 1, diepte 0) Glad you took a picture cause it probably ain’t gonna happen again lmao
[eu8blyn] (score 1, diepte 0) Right before we close and help the last patient, we get a line. “I was here before the gate came down and I saw you help them! Why can’t you just help me and eat after?” 🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️🤦🏽‍♀️
[eui340a] (score 1, diepte 1) Idunno, it sounds like a step in the right direction to me. Eventually workloads will have to be compensated for with better coverage. It's awful now, but from what I can tell it'll have to get a little worse before we move better. We have to all, as an industry, push for better.
[eugn6o6] (score 0, diepte 0) Everyone who cheers for this “win” does realize it’s the result of job/hours cuts, right? The pharmacists will more than pay for these lunch breaks with increased workloads.
[eu5jsky] (score -7, diepte 0) Wow and you did it without a union? That is utterly impossible.

