# Label-batch batch_0351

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
Schrijf het resultaat naar `batch_0351.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1whgz2s, kqxv8l, ndw9fx, prif7i, gmga2i).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1whgz2s ===
SUBREDDIT: r/retailhell
DATUM: 2026-09-15  SCORE: 13  REACTIES: 35
TITEL: How to lessen feet pain?
POST (source_id=post):
im 16f and work as a cashier so i have to stand for like 5 hours. i walk 25 mins to school and back, and then if i have a closing shift, i have to walk to work 25 mins and back, and then stand for 5 hours. idk if its the way i walk, my posture, my shoes, the fact that im on my feet for too long or what, but my feet always kill me omg. please i need help, do i do exercises, stretches, get new socks, IDKKKKK

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pa2ge91] (score 23, diepte 0) get  inserts and really good shoes.
[pa2pe9y] (score 13, diepte 0) Felt like this for the first few weeks of working, you'll get used to it over time.  Make sure your shoes are good, and maybe get inserts if they aren't, but overall just ride it out until one day you wont even realize!
[pa2c1jh] (score 7, diepte 0) Your feet isn't used to standing and walking for 6 hours, so you get pain almost like "growing pain" from childhood. 

It will only take a few weeks before your feet adapts and the discomfort disappears. 

But get good shoes. Get some comfortable sneakers if you are allowed to wear sneakers.
[pa2xgir] (score 6, diepte 0) I personally wear Skechers work shoes with inserts.
[pa37jur] (score 5, diepte 0) You didn’t mention in your post how long this has been your routine, so I’ll give you two answers:  
1. Assuming this is a new routine for you, it should get better in a couple of weeks. It’ll suck for a bit, but you’ll adapt. Make sure you have proper footwear.   
2. If this has been going on for a while and has not noticeably improved, you might want to consider talking to an appropriate health care professional about the possibility of having a connective tissue disorder.
[pa3bdey] (score 3, diepte 0) I’ve heard good things about Hoka brand sneaks
[pa4ae0o] (score 3, diepte 1) Also Brooks are very good.
[pa2r08i] (score 2, diepte 0) Good shoes, good socks, and (if necessary) good insoles.
[pa6j5sk] (score 2, diepte 1) If he/she finds the right shoes it will make all the difference. I’m 69 years old and took my 14 yr old son to DC last March. Walked 23 miles mostly in three days and never got even a blister. Very comfy pair of Skechers on my feet.
[pa32hmx] (score 2, diepte 0) Shoes can affect your posture and the way you walk. Make sure you get a good pair. Other than that, it's just your muscles getting used to it.
[pa36x3m] (score 2, diepte 0) Compression socks and good shoes.
[pa51ur3] (score 2, diepte 2) Yeah, just tough it out, then. It really does suck, but proper shoes makes all the difference. No need to jump to medical diagnoses just yet, lol. In case it doesn’t, though? Definitely seek help. Being on your feet all day decidedly does NOT get easier if you have something like Ehlers-Danlos going on.
[pa39j5i] (score 2, diepte 0) Buy shoes meant for walking. Like sketchers. Get good inserts. I use Dr schoals. Alternate your feet
[pa3seku] (score 2, diepte 1) My wife wears Hokas. She swears by them.
[pa45ss1] (score 2, diepte 1) I wear Hokas too! And in the winter I wear compression socks too. Good combo.
[pa56o2k] (score 2, diepte 1) I like these shoes.

[https://www.rei.com/product/242067/altra-lone-peak-9-trail-running-shoes-womens?redirect-pup=false](https://www.rei.com/product/242067/altra-lone-peak-9-trail-running-shoes-womens?redirect-pup=false)

They're pricey, but I'm old and not going to outgrow them or run them into the ground. I wear them only for work. These are my *feet* we're talking about. They support my ankles, knees, hips, back, neck, shoulders....The price is worth it *to me*.

At night, I wear Yoga Toes and roll my feet on the item shown in the top photo. I'm not seeing it in the items available.

[https://www.gaiam.com/collections/massage](https://www.gaiam.com/collections/massage)

My feet are a bit stiff right away in the morning, but they don't *hurt*, and by the time I've brushed my teeth, they're good to go.
[pa3qytv] (score 2, diepte 0) Don't get cheap shoes. Stretch before work. Sometimes I also bring a pair of shoes to change into half way in at my break and it feels better.
[pa4m5w0] (score 2, diepte 0) A good pair of insoles goes a long way towards protecting your feet.
[pa4xykw] (score 1, diepte 1 OP) okk will do 👍👍
[pa4y09n] (score 1, diepte 1 OP) this is a new routine haha only a few weeks
[pa3oo2s] (score 1, diepte 0) 在一天的工作结束后，你应该抽出时间按摩你的腿部肌肉和脚部肌肉，如果你能在睡前用热水泡一会儿脚，你会睡的更香甜！还有更换你的鞋子，选择一些厚实的鞋垫，这样在站立期间你会感到舒适，如果这些方法你都尝试过了，仍然没有改善，那么你需要坚持并且一直重复这些方法，世界上所有人第一次这样工作都会遇到这些问题，有人因为意志很强大不觉得有什么困难。祝你有美好的一天❤️
[pa434gk] (score 1, diepte 0) Compression socks and Dr. Scholls insoles
[pa4ck7k] (score 1, diepte 0) Get  good pair of shoes that have cushions and support
[pa4h3sz] (score 1, diepte 0) 40+ hours standing/walking each week - I wear Hokas with custom orthotics and replace the shoes every six-ish months - cushy shoes feel good but wear out as the cushy part compresses over time. Ideally, you are switching between two pairs because if you’re standing in them for 8 hours a day, they won’t fully uncompress overnight; might get 9-12 months of wear for each if you swap daily between shoes. Compression socks as needed also helpful. Foot exercises for the arch.
[pa58u27] (score 1, diepte 0) Make sure to wear shoes with LOTS of cushioning. The flatter the arch and sole support, the more longterm damage and pain you will experience. A real pro tip: buy a couple pairs of good sneakers and swap them out every day you work.
[pa58uop] (score 1, diepte 0) Make sure to wear shoes with LOTS of cushioning. The flatter the arch and sole support, the more longterm damage and pain you will experience. A real pro tip: buy a couple pairs of good sneakers and swap them out every day you work.
[pa5bial] (score 1, diepte 0) Get the most supportive shoes you can find and then if that's not enough to keep your arches supported add superfeet runners high arch insoles to them. You may have to go up a half size to fit the insoles. . The key is to keep your arches supported it will take a lot of pressure off your foot.
[pa5bs79] (score 1, diepte 0) Proper footwear is the key. Not the place to go cheap!
[pa5gwpd] (score 1, diepte 0) You think it's bad now wait until you reach your 50s 😂
[pa6hxjt] (score 1, diepte 0) On top of the other suggestions, especially the get GOOD supportive shoes ones, try freezing a plastic bottle of water and when you get home use your feet to roll it on the floor.
[pa6o1xq] (score 1, diepte 0) I work in an automotive factory and am on my feet for 8-10+ hours a day wearing steel toe shoes. Outside of work, I try to keep good tennis shoes around to help prevent any pain. 

For your situation, I would highly recommend having two pairs of shoes, one for work and one for walking (which could also be school shoes). With only being 16, I imagine it will be tough being able to buy more expensive shoes so I would say go to your closest store with shoes, find something that is comfortable and in your price range, and then look at getting different insoles. The ones already in place are almost never supportive enough and will break down faster. Replacing the insoles will help your shoes last longer. If you have a shoe store that specializes in sports style shoes, I would recommend going there to help find good insoles and shoes for your budget. 

If you need to wear more formal style shoes, such as flats, I highly recommend Dr Scholls flats. They were my favorite when I had to work in retail/office settings before moving to my current job. You can add insoles to nicer shoes, however it isn’t always easy to replace what’s already in the shoe and adding it on top of what is in the shoe can create less space. 

Also if you get hot while working and you notice your feet swell a little (may swell a lot) look at getting a wider version of the shoe than you may typically wear. This will help give your feet more breathing space and will help with the pain. 

Good socks will also help a lot. Look at socks for athletes. There are a ton of options that offer a bit of an arch support/cushion to help with impact.
[pa6q3ga] (score 1, diepte 0) okay as the obvious answer everyone is saying: have really good, comfortable shoes and wear compression socks

but some other advice I found works as well

1. Soaking your feet in warm water/ taking a hot bath with Epsom salt or magnesium flakes. Just like with sore muscles, it lessens the pain and as a bonus, is relaxing in general, which you'll need if you work retail lol. 

2. Massage your feet/legs. I prefer to do this myself (since as a cashier myself I do NOT make enough to pay for a professional massage), although you can get a professional massage if you'd like, or you can get a specific massage tool (or even a plastic bottle/ tennis ball) and roll it under your feet. Even once a week will help.

3. Stretch!! Stretching is so so so important and while it might not help as much with feet specifically, it will help a TON with general soreness. I try to stretch every other day and have found massive improvements in the discomfort I had in my shoulders and hips.
[paai5fo] (score 1, diepte 0) Invest in good shoes. Wear them just for walking to school/work and for work. I highly suggest Hoka brand. 

You pay more but they will last you longer than just inserts.
[pabxy5m] (score 1, diepte 0) buy decent shoes replace often and i use these insoles they are great if ypu work on tile or concrete. best advice i got as a kid was to take care of your feet!  

https://www.drscholls.com/products/work-insoles?variant=47566286422292&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gad_source=1&gad_campaignid=22426589747&gbraid=0AAAAA_C17XOEFGvy-fm_enrPGKYXtWe2A&gclid=CjwKCAjwn67VBhBnEiwAXUIN1T89Jf8Tyi32HFh3v5ZJEo75iRcWHp9WJfYeArBiq2ZX_9w_7nsRPBoCPT4QAvD_BwE
[paie832] (score 1, diepte 0) Make sure you aren't wearing the same shoes every day. Rotate between at least 2 pairs. I wear leather soled dress shoes everyday, and simply doing this has helped to alleviate much of my foot pain. Also, soak your feet in hot water, and lay with your feet elevated.
[pbcd7k0] (score 1, diepte 0) i’ll tell you what NOT to do. don’t wear slip-on vans everyday. speaking from experience 🤣 they have zero support.
[pawi0zf] (score 0, diepte 0) Cut feet off
[pdn5xbg] (score 0, diepte 0) In addition to placing good inserts into your shoes, I find that after I finish work on the line, that a good foot soak or foot cream helps too.  I tried STOMP Footcare's foot soak and energizing cream.  The cream has menthol it and is great when my foot and leg aches.

https://preview.redd.it/aph53sd3aath1.jpeg?width=3024&format=pjpg&auto=webp&s=75607048c3661b5d2b85b285c5cad790127d27af
[pa2cp89] (score -1, diepte 0) You get used to it, that’s all there is to it really

=== THREAD kqxv8l ===
SUBREDDIT: r/Target
DATUM: 2021-01-05  SCORE: 10  REACTIES: 35
TITEL: Opinions on work shoes?
POST (source_id=post):
I work in fulfillment so I’m basically on the go all day long and my shoes are just not cutting it, my feet hurt every day and even on my off days lol. What are some good brand/shoes that work well that aren’t super duper expensive? Like $60 or less I guess!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gi6c228] (score 14, diepte 0) I usually suggest running/training shoes with really good insoles. I'm not loyal to a brand though, so I can't help you there. I'd plan on replacing shoes at least every 6 months.
[gi6gvqm] (score 11, diepte 0) Insoles could help without buying an entire new pair of shoes.
[gi6ehu7] (score 9, diepte 0) Asics are tested and true. On top of working 8 hours at Target, I walk and bus everywhere. So Asics are great for what I walk in a day.

I buy from their gel line, the gel insoles feel quite nice.
[gi6rgs0] (score 7, diepte 0) If your willing to spend the money,  ultraboosts are incredibly comfortable. Most comfortable pair of shoes I've worn. Used to wear them before I went to inbound. Didnt even need insoles. Comfortable, very light and breathable so theyre good for long shifts. 

If you dont wanna spend money, just get any pair of running shoes. Nike, Adidas, sketchers, anything cheap. And buy a good pair of insoles for like $20. A good pair of gel insoles or something will make any shoe comfortable. It's what I use in my boots and they help so much
[gi6f6ia] (score 6, diepte 0) I have problems with my feet, but I've found that Nike Air Max 95's help my feet a lot. I'm on a budget too, and found a pair on ebay for about $75-ish.
[gi6jh6u] (score 5, diepte 1 OP) I considered that but my puppy just ate the bottoms out of shoes so I figured... might as well get a new pair  and hide them haha
[gi6krem] (score 5, diepte 0) Shoes are one thing I don’t like to skimp on. I rather spend $150 on a good shoe that will last me a while than get a cheap shoe and have to deal with constant pain
[gi6h9gl] (score 4, diepte 0) I take my gel inserts shoe shopping with me in case I need 1/2 a size bigger to fit them in the shoe. Sneakers for running are the best.
[gi6qz60] (score 4, diepte 0) Brooks ghost series or ASICS gel lyte.
[gi6ohp2] (score 3, diepte 0) I depend on new balance cross trainers. And a good insert.
[gi7hsgx] (score 3, diepte 1) Started on 10's now on 13's. I wear them running and for work.
[gi6xh9y] (score 3, diepte 0) I have some general Nike running shoes, and then I pair that with a $10 Dr Scholls “pressure reliever” insoles and it works great.
[gi72934] (score 3, diepte 0) Add another vote for ASICS. I've found them to be consistently comfortable and durable enough for the price. You can usually find a cheapish pair ($40-50) on Zappos.
[gi7dqqh] (score 3, diepte 0) I chose new balance it was a either 60 or 70 dollar pair so not bad they've held up well and my feet have felt pretty good. I've had many 20k step days and average around 13k and I'm a 230lb 6'2 M so hurting feet can be hard to avoid so I definitely recommend them. I got them online from DSW.
[gi9ieey] (score 3, diepte 0) Worked in restaurants for 15 years and 100% believe sketchers are trash. I do suggest docs but not for every day. In November I got some Nike Tanjun after doing a lot of research and these shoes are magic. I have an old fracture in one foot and plantar fasciitis in both and these shoes saved my feet. They were under $50 on sale and I don’t use special insoles in them. The best advice I can offer is get a couple pair and rotate every other day. (I didn’t do this and they have still been lifesaving)
[gijc45l] (score 3, diepte 0) When I started fulfillment I started off wearing converse and did so for an entire two months and let me tell you, the damage that was done to my feet was not worth it. After working 10 miles every shift my feet were into much pain. Having super flat feet sucks so I switched to some sketchers with memory foam and arch formers. My feet still hurt a lot (mostly because they’re flat and I should get it checked out) but these new shoes definitely helped. If you plan on working fulfillment for a while, invest in some good shoes with good insoles, it makes a huge difference and helps you feel a little less miserable at the end of the day lol
[gi6jp3s] (score 2, diepte 1 OP) Hahaha I went to look up asics and one of the first things to pop up was Dolls Kill hamburger shoes! But the actual looks asics do look pretty decent, thank you!!!
[gi6q3g0] (score 2, diepte 0) I just bought some from Addis’s. They come in Thursday Edge Lux 3.. they were 50% off,, I currently use nikes but wanted to change it up
[gi6wqvc] (score 2, diepte 0) "Dad at the grill at a fourth of july cookout with a can of beer in his hand"  sneakers are usually comfortable, just look silly. Some air monarchs or Reebok's with insoles.
[gi72d75] (score 2, diepte 0) ASICS all the way
[gi80dyb] (score 2, diepte 0) I got [these](https://www.target.com/p/women-39-s-s-sport-by-skechers-endsley-lace-up-performance-athletic-shoes-gray-8-5/-/A-79348190) and put [these insoles](https://www.target.com/p/dr-scholl-s-pain-relief-orthotics-for-heel-pain-for-women-size-5-12/-/A-51423115) inside- I’ve gone through so many pairs of sneakers working here and this is my favorite combination yet
[gi8eb1q] (score 2, diepte 0) Try nonslips, like the ones restaurant workers have to buy. They’re super comfortable and are $30-$50 and last a while. They’re meant for people who are on their feet all day, and because of their soles have good traction and don’t wear as fast as sneakers
[gi8nd0w] (score 2, diepte 0) Try [Joesnewbalanceoutlet.com](https://Joesnewbalanceoutlet.com).  Look for deals on Fresh Foam under $60, they have a lot of cushioning.
[gi8qrsw] (score 2, diepte 0) Sketchers with memory foam.
[gi9qkuz] (score 2, diepte 0) with that price point, go to Marshalls/tjmaxx and see if you can find a pair of new balances. if you can, get two pairs and alternate them so both pairs will last longer
[gia4wub] (score 2, diepte 0) $60? Try good quality insoles. NOT cheap ones.
[gijc4y3] (score 2, diepte 1) 10 miles is 16.09 km
[gilk8bl] (score 2, diepte 1 OP) Oh yes totally! I don’t have flat feet but I have tried wearing converse to work before (at my previous job) and half way through the night I had to just call it quits and change shoes because that hurt SOOOOO bad. Idk how you did it for 2 months!!! Lol. I’ve basically been wearing some sketchers for kids because my feet are small and they were on sale but yeesh, zero support lol. I saw a couple people asics and I’m considering those! I like sketchers but I’m picky with my shoes and it has always been a half and half relationship with them.
[gilkh8k] (score 1, diepte 1 OP) I totally get that, I’m the same way with some things. I just want to get something temporary until I can go to the shoe outlet that I like but it’s like 3 hours away haha. Worst case scenario they can be used as after work shoes when I get new ones cause I live on a farm :)
[gilknaa] (score 1, diepte 1 OP) How much are ultraboosts? 

I used to have a pair of boots that I put some good gel insoles in and I’d wear them whenever I worked when I was younger so I definitely agree some good insoles do just the job! :)) I also just kinda want new shoes too
[girv2rq] (score 1, diepte 2) Depending on whether or not they're on sale, or what color/version it is, they're around  $150-180.  I think normal price is 180 but I've often seen then on sale for like 150.  Very well worth it though with how comfortable they are they're great
[gilkufj] (score 1, diepte 1 OP) I’m down with looking silly as long as my feet don’t feel on the brink of falling off :))
[gill8bs] (score 1, diepte 2) Dad Reebok's or nike air monarchs it is then
[gilkr0z] (score 1, diepte 1 OP) Oohhh yes someone else that uses Zappos!!!! No one I know has ever heard of it meanwhile I use it a lot 😅
[gia5m29] (score 1, diepte 1 OP) I was just giving the first number off the top of my head lol. I can do that!

=== THREAD ndw9fx ===
SUBREDDIT: r/Target
DATUM: 2021-05-16  SCORE: 12  REACTIES: 35
TITEL: Shoe suggestions
POST (source_id=post):
I've been working in fullfilment for 3 weeks. My feet hurt and I've tried every shoe I own. Any suggestions on footwear? I'm women but I'll 10000% go for men's shoes if they're more comfortable

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gyd8drf] (score 14, diepte 0) Adidas ultra boost, stylish and extremely comfy

Either that or any almost anything new balance
[gyd5hm0] (score 11, diepte 0) The skechers made for walking that target sells works pretty good. 

Shoes made for walking in general are good. I prefer memory foam even tho it's wears out faster
[gyd3lww] (score 10, diepte 0) Adidas Cloudfoam Puremotion
[gyd3pbv] (score 8, diepte 0) This question comes up here frequently. I've noticed Adidas with Cloudfoam is one of the most mentioned, and it's my suggestion since it's what I wear and love. I've had New Balance too that did well. 

I also always suggest having at least two pairs to rotate through. With all the walking the sole wears out faster so the shoe will not be as effective.
[gydbso6] (score 8, diepte 0) Adidas ultra boost if you’re not afraid of spending a little extra for quality
[gydcxdm] (score 6, diepte 0) Any of Doc Martens real leather boots with Air Soles NOT the vegan leather as it tears and dissintegrates to easily, little pricey but your feet and back will be thanking you for the durability and support.
[gyhiq2k] (score 5, diepte 1) I religiously wear my Doc's for OPU
[gydnobw] (score 5, diepte 0) Expensive but Hoka.  Worth every penny.
[gyd8ese] (score 3, diepte 0) Definitely Skechers or bzees for me!
[gyda7g3] (score 3, diepte 0) I bought myself some Skechers Alley cats and it's the best decision I've made. Feet are still happy after getting off work every day.
[gydkqzx] (score 3, diepte 0) I am a guy so take it for what you want but... Not pretty to look at or anything but go buy “combat” boots( Bates, under armor, and several other brands). My suggestion at least. Basically black leather or tan, I just go black leather. I have worn the same kind now for almost 15 years for basically everything. Super supportive, durable, Kevlar anti tear siding, some are steel toed, don’t have to worry about getting torn up by anything smashing your toes/ feet/ ankle, etc. and switch them out every 6 months. Also buy nice socks with them. 

Sure, it’s a “military” thing, but there is a reason it’s also a “military” thing. These boots are designed for men and women to run, walk, live, and fight in daily, 12+ hours a day, in all kinds of condition and not kill your feet. Again I now they are not pretty, stylish, etc, but they are literally made for stuff like this.
[gyehizg] (score 3, diepte 1) I went from New Balance to Hoka - I LOVE them.  So bouncy :D
[gyes25f] (score 3, diepte 2) I think they last longer to.
[gyegrol] (score 3, diepte 0) Against what a lot of people normally say, I suggest a good pair of boots lien Doc Martens or the like with a good cushioned sole. The ankle support makes a world of difference IMO
[gyd0bhl] (score 2, diepte 0) The ON brand[on-running](https://www.on-running.com/en-us/?g_adtype=search&g_acctid=981-546-0205&g_campaign=%5Bn:GSN%5D%5Bm:US%5D%5Bl:EN%5D%5Bc:On%5D%5Bi:Brand%5D&g_campaignid=1642415408&g_adgroupid=58249204970&g_adid=352408970760&g_keyword=on%20shoes&g_keywordid=kwd-296636050310&g_network=g&gclid=EAIaIQobChMI9pWgl__O8AIV9f3jBx13ZQ-WEAAYASAAEgJrXPD_BwE)
[gyebyv1] (score 2, diepte 1) I second this, if you can stomach the $$$. I originally bought them for runs, but they ended up as my go to work shoes. I believe I got the Cloudflyer model, which looks funky, but that sole shape does wonders, especially for running.

I interchange them with Saucony, which is fine too, but I think I'm going to circle back to on when they've reached their max miles.
[gydaleo] (score 2, diepte 0) Crocs
[gydd67x] (score 2, diepte 0) Uggs
[gydr8tc] (score 2, diepte 0) Adidas Ultraboost, Solarboost, or practically any Adidas shoe that has the boost in them. Sooooo comfortable.
[gydrlcf] (score 2, diepte 0) I wear Brooks running shoes. I’m a runner so I’ve been fitted for the exact style I wear. I do drive up and definitely am happy I wear running shoes
[gye1p59] (score 2, diepte 0) I love the Dr Scholls brand shoes lol. Also, compression socks help too.
[gyedl3y] (score 2, diepte 0) Not gonna lie... it is hard for me to go back to wearing tennis shoes after I started wearing my crocs to work. But I have been wearing the memory foam soled sketchers that we sell, the memory foam wears down rather quickly but they are still just as comfortable and light to wear.
[gyeocr6] (score 2, diepte 0) I suffer from horrible plantar fasciitis. Good shoes, with good arch support and a thick heel are a definite. I prefer Sketchers with memory foam. I also use compression socks. . My feet still hurt. I am trying to find a good combination
[gyfzqbq] (score 2, diepte 0) I’ve been using shoes from the Sketchers work line for years. I usually get a year out of them before needing to replace them and they’re around $60-70.
[gyd7dai] (score 1, diepte 0) My Reebok classics and New Balance 574 are both mega comfy
[gyihg8j] (score 1, diepte 1) YES I had the same issue and I had to suck it up and spend the 180$ on ultra boost . Best cushioning out there. If you can’t afford then then regular boost like adidas NMD will do also! Trust me Game changer!
[gyd8u49] (score 1, diepte 0) Adidas Edge Lux 3 for me!  I’m on pair #2.
[gydh0ja] (score 1, diepte 0) Shoes are definitely important, but have you tried cushioned socks? My feet were in agony every day until I started wearing them in addition to good walking shoes. Most of them don't last as long as regular socks before they wear through--I feel like very few clothing items are made for people who work as hard as we do--but I take the L and it might be worth it for you too.
[gydmu49] (score 1, diepte 0) Any Hokas are really comfortable
[gydvjcl] (score 1, diepte 0) Nike Air Max
[gydylba] (score 1, diepte 0) I got active walking insoles that we sell in the pharmacy and I love them! They’re very comfortable, not too thick, and it feels like I’m bouncing around on a cloud all day. I recommend them to everybody at my target!
[gye1n6q] (score 1, diepte 0) Rockports or Keens. Top dollar but worth it.
[gyeg78d] (score 1, diepte 0) My best experience has been with pumas
[gyeqd6h] (score 1, diepte 0) Nike...light ones with breathable fabric
[gyet4ds] (score 1, diepte 0) If you have a store near you that does proper fittings, I highly recommend it. Many running stores do, and standalone New Balance stores. Near me a store that does it is Fleet Feet. Fittings should be free, and there’s no obligation to buy if you don’t like anything (or you want to take their recommendation and find it cheaper online).

They analyze your gait, pressure points, pronation, arch, etc. When they add that to your preferences, they have a list of recommended shoes. Most stores will take returns even after you’ve worn them for a few weeks if they aren’t working out. 

A good insole is incredibly helpful too. I use SuperFeet because my feet are awful and I keep putting off getting custom orthotics.

=== THREAD prif7i ===
SUBREDDIT: r/Target
DATUM: 2021-09-19  SCORE: 25  REACTIES: 35
TITEL: Great shoes for walking and standing in?
POST (source_id=post):
My feet hurt from walking and standing all day! My left shoe actually cut the back of my ankle and I had to put a bandage on it to make it tolerable. Any comfortable shoes for men to solve my problem? The shoes can be sold either at Target or elsewhere. Share whatever you can!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hdj5i93] (score 12, diepte 0) Ultra boosts
[hdjaqyk] (score 10, diepte 0) Running shoes. Like. Good ones.
[hdjaeat] (score 7, diepte 0) Dr Scholls are nice, but if you’re have bulky or wide feet they don’t work as well. I’d get some comfy sketchers with a memory foam bottom. 

Just whatever you do, please, for the love of god, don’t wear Vans or converse. You’ll die.
[hdj5yw2] (score 5, diepte 0) there’s a sketchers brand shoe that we sold at our target, called S sport. they’re pretty decent and pretty affordable, especially with our discount/red card. i do drive up 7 hours a day 3-4 days a week and theyve held up so far. do recommend
[hdjed4h] (score 5, diepte 0) I usually use ASICS running shoes. They have really great support for your feet
[hdiwy0s] (score 4, diepte 0) Woman here… but brooks are pretty good shoes. I walk at least 4-6 miles a shift. Next pair will be On shoes.
[hdj0wh5] (score 4, diepte 1 OP) What kind of boots are they? When I think Timberland boots I think of the very heavy ones that every guy had in high school growing up.
[hdk4det] (score 3, diepte 0) after starting at Target in early August I was on a similar quest, and after a significant amount of research--as well as trail and error--I have settled on a pair of Brooks Glycerin 19 sneakers as well as Superfeet Carbon insoles. i had actually tried several other insoles prior to settling on the Carbon. any high quality, properly fitted, soft sneaker should be okay, and as for insoles you should be looking at ones from Superfeet, Powerstep, and Spenco. ask any podiatrist and they'll tell you the same. unlike the stuff from any of the brands you'd find in a non specialty store (Dr. Scholl's is a good example...) stuff from those companies are built with the intent of providing arch support, and are backed by research in the field of podiatry. Superfeet is actually owned by a custom orthotics lab.

gl with your search!
[hdlf8jn] (score 2, diepte 1) I also agree. As someone who has pulled 8-12hr shifts in OPU I have only survived because of my Brooks, comptession socks and damn good orthotic inserts. Also don't cheap out on those, they're worth every penny.
[hdj08bo] (score 2, diepte 0) I got a pair of Timberland boots and they completely changed the game for me. Stopped having to buy new tennis shoes every 6 months because I’d walk them flat. I’ve got small feet (women’s 6), so I bought a kids size and saved some money on them too.
[hdj9ce9] (score 2, diepte 0) Im going to give the same recommendation I do every time this kind of thread comes up. When I first started fulfillment my feet would hurt so bad at the end of a shift I could hardly walk. A friend recommended the Fitville brand of shoes to me. It was like night and day. My feet are completely fine even after the hardest shifts. You can get them on Amazon.
[hdjbbqx] (score 2, diepte 0) Id recommend a nice pair of running shoes. I’m partial to brooks and ON myself.

Edit: they might be a bit pricey, but if you’re putting in a bunch of steps it’s worth it
[hdk2dw6] (score 2, diepte 1) I second ASICS! When I switched over to fulfillment my feet were killing me so I splurged on a pair of ASICS gel kayanos. Highly recommend!
[hdl3izq] (score 2, diepte 2) GMTL and I third ASICS! I alternate between them and Adidas, but I prefer my ASICS. Averaging 15 flights of stairs and 15K steps each day and my feet are the least of my aches and pains lol.
[hdlj87y] (score 2, diepte 1) I also love ASICS shoes! I started having chronic back issues and ASICS are the only shoe I can wear at work that help prevent flair ups
[hdjkl8o] (score 2, diepte 0) I didn't feel like spending the extra bit on ultra boosts and instead got a pair of nmd's and they've been working like an absolute charm for me
[hdjatkj] (score 1, diepte 1) Agree with the brooks! We were issued these in basic training and ugh I mean I literally ran miles in them with no issues.
[hdkj8nj] (score 1, diepte 2) I have a pair of the Timberland premium boots. I got all black so they have less of that Timberland boot look. I don’t find them to be heavy at all, at least not compared to other work boots. I used to wear Reebok tennis shoes, which were comfy and more light weight if that’s what you’re looking for, but I found I was having to get new ones every 6 months. I’d wear them flat and they’d get so torn up and dirty. The boots I’ve had for over a year now.
[hdj3nn6] (score 1, diepte 0) I always just wore basketball shoes; primarily Nike Hyperdunks. 

They don’t make them anymore, but any mid-range shoe should have plenty of cushion.
[hdj49hn] (score 1, diepte 0) I bought work boots from Costco and slapped some Dr Scholl's in them.
[hdjxnc6] (score 1, diepte 1) Brooks are the best! Highly recommend for long shifts
[hdjca4o] (score 1, diepte 0) Air forces for me , I use to use my sk8 low but they would hurt the back on feet ankle too but the air forces give me so much space , might be a little heavy to some people tho lol
[hdjgfvs] (score 1, diepte 0) Under Armor, any of the running shoes. I’ve also had good luck with Nike as well and most of my shoes I got online through sales or DSW. Anything with memory foam is super nice too.
[hdjmtoz] (score 1, diepte 1) Mate I was the same boat for awhile... Next time you go to an outlet store try the ultraboosts on. Life changing.
[hdjlgdt] (score 1, diepte 0) Ultra Boost & NMDs. Nike Prestos are also good.
[hdjrdje] (score 1, diepte 0) Crocs.
[hdjrhjm] (score 1, diepte 0) Sketchers aren’t too bad. Target also gives I believe a 20% discount on their shoes (through the pay and benefits website).
[hdjvsjl] (score 1, diepte 0) Orthofoot, orthofoot, orthofoot. Designed by foot doctors and is the epitome of comfort and ergonomics.
[hdk4qiv] (score 1, diepte 1) https://youtu.be/o4oW5wUFB6A

https://youtu.be/iXZuqAq42Mk

https://youtu.be/65ROgJbArb4

https://youtu.be/5BicEUtYSkE
[hdkkueb] (score 1, diepte 0) HOKAS!!!! HOKA HOKA HOKA!!! A tad expensive but your feet will THANK YOU. i started doing OPU and my first week was HELL. Legs aching feet hurt barely could move. The day i started wearing hokas was the day everything changed!! Like walking on a cloud
[hdkwcwu] (score 1, diepte 0) I got Merrell’s, they work great!
[hdl6rjd] (score 1, diepte 0) I work inbound so im basically running around all night and i wear my dr martens every single day. super durable shoes and so comfy haha.
[hdlpx5u] (score 1, diepte 0) running shoes are hit pr miss the support isnt really meant for long time standing
[hdn3v6s] (score 1, diepte 0) If you want drip go with Nike revolutions 5
[hdvldgu] (score 1, diepte 0) Nike 270s, pricey and kinda hurts to break them in but once they are all broken into... Amazing!!

=== THREAD gmga2i ===
SUBREDDIT: r/walmart
DATUM: 2020-05-19  SCORE: 15  REACTIES: 35
TITEL: Dealing with intense foot pain as an associate?
POST (source_id=post):
Hey everybody. I was just curious if anyone else deals with tremendous foot pain due to the all day standing / walking nature of the job and what you may do for it? I'm 21, and this is my 3rd job I've had. I've always dealt with pain when standing or walking for a long time at my jobs, but it always went away when I got home and got some rest. Since I began working OGP at Walmart about 3 months ago, I have dealt with such intense foot pain that it's hard to even stand and walk to the bathroom when I wake up. I have to hold on to walls and lean on things because of the intensity of the pain. It actually gets worse after I rest it. I went to 2 different doctors in the span of about a month. The first one didn't diagnose me, but gave me steroids and an NSAID. The other one pretty much told me it was plantar fasciitis (I do have the exact symptoms), but when I told him I had changed to high top shoes, ankle braces, and had my inserts (specially made for me because I have extremely flat feet) in my shoes, he told me I was doing pretty much all I could do. He asked what medications the other doctor had prescribed. I told him what they were, but thay they weren't working. He told me those were the best medications, but that I was "in a pickle". Has anyone else had a similar problem? What do you do? Obviously, it's not fun to wake up and be hurting before I even get to work. I have called out 4 times in the past couple of months, and I certainly don't want to be known as the guy who always calls out, especially when points are being given again. I appreciate any advice. I am posting this here because I want the opinions of people who are doing a similar amount of standing / walking as me, and not what some person who works in a cubicle reccomends. Thanks in advance if you took time to read and respond.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fr3gpgs] (score 12, diepte 0) Every step I take is painful.
[fr3gynh] (score 11, diepte 0) Yep, even bought new shoes and it doesn't help. The fast walking on hard floors in OGP is killing my feet. You aren't alone.
[fr3qbyj] (score 8, diepte 1) Sting is triggered.
[fr3ika6] (score 7, diepte 0) I got adidas NMDS for Christmas and I’m never going back to any other shoe for work .. expensive yes but it cured my aches and pains . I also invested in some shoe insoles from amazon for plantar fasciitis .
[fr3iqh1] (score 6, diepte 1) Search WALK·HERO COMFORT AND SUPPORT on amazon . Best 18 bucks you’ll spend
[fr3jldq] (score 6, diepte 0) old man cart pusher with flat feet here. Its awful. It does get better after a while. I got really good shoes and insole to go in those shoes. Pop an ibuprofen and go to work. 15 miles a day on the feet is brutal, but after a while you kinda go numb to it. The worst is when it is cold or raining. The pain is almost unbearable.
[fr3hn7d] (score 3, diepte 0) Flat feet makes long term comfort a real challenge but, I noticed I tend to tense up as my feet hurt more. The only habit I've managed to make a difference with is not doing that, so that I get sore more slowly. I would check the flat feet subreddit for in depth advice though
[fr3jxil] (score 3, diepte 1 OP) I agree 100% about the tensing thing. I have that issue as well. But when I sit / lie down, it seems like they always tense up without me noticing and then when I try to bend them, it's too late and insanely painful, and sometimes downright impossible to move.
[fr3jrtq] (score 3, diepte 1 OP) As crazy as this may sound, and I'm sure almost everybody would disagree with me, but I think picking is actually the least painful of the options for me. Because 1. It's easier when I am almost always moving and never standing in one place. And 2. When I am walking while picking, I can lean on the cart to take some weight off while I'm pushing it. My worst days are days that I have to dispense. I appreciate the advice about transferring. My only fear is that seemingly everyone in every other department / cap team seem to absolutely hate their jobs. Everybody in our department talks about how good we have it compared to everyone else, and to be honest, I kinda see where they're coming from when they bring up certain points. If I transferred into a department and kept having pain, I'd beat myself up for giving up what I had. But again, I genuinely appreciate you taking the time to suggest these things.
[fr4hg7e] (score 3, diepte 0) I have been dealing with the exact same feet pain for 5 months now, ever since I got hired to work in pharmacy. I finally went to go see a podiatrist last week. 

He took xrays. I got diagnosed with plantar faciitis, the tendons that runs over my heels down the side of my feet are both damaged, and a bone on the top of my feet that is supposed to be pointing inward towards my feet are pointed outward. The cause being my extreme flat footedness and those damn concrete floors at work. 

He's put me on physical therapy, but he has to make sure that my insurance will help. After that, he's going to order custom insoles made for my feet. But until all of this happens (prob over 3 months), I have to keep working. It. Is. Excruciating. 

I have to have my husband help me stand and walk cause the pain is so bad. Like you, in the mornings I have to stumble and use the walls to help me get around. Its now going from just my feet to up to my knees and hips. Dont wait forever to take action like I did.
[fr3hyry] (score 2, diepte 0) Not much is going to help. Ogp is the hardest on your feet. Transfer may be your best option. Maybe transferring into a department, cap or even going from picker to dispenser.
[fr3k0n4] (score 2, diepte 2 OP) I'll definitely look into those products. Appreciate the reccomendations!
[fr3k8oz] (score 2, diepte 1 OP) I also have wide feet so I know it's always a struggle to find wide shoes. I'll check in on these things. I appreciate it.
[fr3kdvx] (score 2, diepte 0) Not a doctor obviously but if its plantar fasciitis stretch your foot up towards your body to stretch the ligaments when you're resting. 
When walking wear a compression sock which can help and don't get cheap with footwear but you don't have to spends hundreds either. Asics seem to be popular with associates with foot problems in my stores but its different for everyone. Best of luck
[fr4a5ul] (score 2, diepte 0) Team Orange here (I come in peace and with experience). I've gone through the same thing you are. Try to get an appointment with a proper foot doctor and ask for an x-ray and an MRI. It could be bone structure or it could be a serious muscular issue. Mine was both, with the latter being the main cause of the pain. Do you have any swelling, discoloration or stiffness (unable to tilt foot/ankle due to extreme pain)? It could be posterior tibliosis or something like that. My condition was a damaged muscle under the foot that connects the heel and big toe area. Like you, I was first diagnosed with plantar facitis. To eliminate all doubts, try stretching each morning and before each shift. If pain sets in, try to roll your heel along something cylindrical like a frozen water bottle or a broom handle. 

Physical therapy will also help rule things out and narrow down the problems. Your therapist will work with you to develop exercises that can help mitigate the damage. If that doesn't work, move onto an MRI. Between that and the X-ray something will give you answers. If you can, take time off to deal with it. Working through that pain isn't worth it. I'm not completely over my issues, but I know first hand how much torture it is to need to run to the bathroom in the middle of the night, barely able to stand and walk, or having to hop on one foot to get around at times. The other issue I had was what my doctor called a coalition; meaning my foot bones hadn't properly separated at childhood so the grinding and lack of cartilage will lead to early arthritis.

The most important thing is to get your foot back on track. You don't want to have to deal with this pain for years like I have.
[fr69stq] (score 2, diepte 0 OP) I appreciate all the responses to this with people trying to help. I honestly didn't know if anyone would take the time to even read it, but I appreciate everyone who did. Obviously, I'm not gonna reply to all of you (as you have all greatly exceeded my expectations with your many in-depth responses) but I've read all of your advice and will look into many of your proposed solutions!
[fw0n93q] (score 1, diepte 3) Did these products help any for your plantar fasciitis? Do you still feel like glass is busting in your feet?
[fwfeo64] (score 1, diepte 4 OP) I'm not gonna lie. Yeah, they still hurt pretty badly. I'm on my third pair of shoes, gave up on the ankle braces, tried a couple of different inserts, etc. I feel like I've gotten better at tolerating the pain at work, but when I sit down and they stiff up, they hurt about as badly as they ever have. That's not to say that you won't be able to find something that helps you though.
[fr3iojy] (score 1, diepte 0) I have it too, I switched from shoes to modern combat boots (Timberland Pro Valor Tactical I think they were called) and it made 99.99% of the pain go away other than really hard days (pulling lots of heavy pallets for example). They finally wore out so I just switched to a pair of Skechers hiking boot style boots and other than being a bit narrow (I have wide feet, they didn't have any wide sizes left) they feel amazing. Now that they're pretty much broken in I can't even tell that they're not wide width as they've conformed to my feet where needed.
[fr3ojak] (score 1, diepte 2) Zappos.com is a good place to buy shoes, usually good price and good free shipping.
[fr6ky94] (score 1, diepte 1) Hopefully you don’t pop an ibuprofen everyday! But yeah I totally agree this job is painful on the feet at times. What really sucks right now is the sweaty socks! Smells like garbage when I get home! A month and a half ago my socks would be dry when I got home because it was cold then, now it’s the opposite cause it’s warm outside.
[fr3q0rk] (score 1, diepte 0) When I started the pain was unbearable but it gets better
[fr3rfzm] (score 1, diepte 0) Have you considered a massage therapist or chiropractor just for your feet? 



You may have to try different things till you find something that works.   Remember, any orthotic you try you must break in first for at least 2 weeks.   Start with 15 minutes every 3 hours and go from there.   Your feet need time to adjust to the orthotic. 



Good luck.
[fr3s78a] (score 1, diepte 0) I'm gonna buy compression socks and see if it'll work
[fr3t51s] (score 1, diepte 0) Plantar fasciitis. Horrible pain, could barely walk. Ended up with cortisone shots in my foot. Been a few years and it hasn't( knock on wood) come back.
[fr3u5hy] (score 1, diepte 0) I went through every recommended shoe possible. Skechers were the biggest joke. Your typical Adidas or Nike running shoe doesnt have all the necessary foot tech to last more than a month. Asics were great at the $60 price point for a few months but they're cheaply made and wear out fast. New Balance definitely works regarding the 860s and 990s but foot pain wont be entirely gone. Brooks... Brooks kills it. Brooks makes life easy.

I've also been through 6 brands of insoles. I dont use any separately purchased insoles in my Brooks shoes. Yeah they're so good you just wear the shoe and no additional inserts are necessary.

In the end paying $100+ for shoes is a good investment as they last longer and bring more to the table. 

There are other shoes worth getting and the more expensive Asics, Nike, and Adidas will work but you need to find shoes categorized for 'stability' if you have low arches or flat feet and 'cushioned' provide extra comfort. Throw out the idea that your shoe should be light. You also consequently will have wide feet if you have flat feet and you need to compensate for inflammation the longer you stand on your feet so getting the widest possible size might be in your interest. Lastly check the toe box or read up on reviews because some shoes even wide have narrow toe boxes that will squeeze your feet to death. 

I used to take about 20 ibuprofen a day and soak my feet in Epsom salt 3 hours a day. I dont do any of that anymore. Good shoes literally solved my problems.

Edit - I wear Brooks Beast. Theres a female equivalent with a different name but dont recall it for any interested. The best time to buy shoes is in February, March, August, and September for sales.
[fr3z95p] (score 1, diepte 0) As a CSM I'm constantly on the go, and as such end up walking a lot. My right heel used to hurt all the time, but I recently started wearing Hoka Bondi 6 shoes. They have a version for men and women. They are extremely cushioned and my feet don't hurt don't hurt anymore. They have a wide version and I found they ran really long. I had to send them back twice to get a whole size smaller than I usually wear, and actually think 1.5 sizes smaller would be an even better fit. They have other shoes that supposedly are good too, but the Bondi 6 is supposed to be the most plush and cushioned. I just ordered the Hoka Clifton 6 too but that hasn't arrived yet. I've also heard good things about Brooks shoes but I've yet to try those.
[fr46qrv] (score 1, diepte 0) Finding a shoe that works is the hardest part.  Depending on what you have going on like fallen arches or flat feet, you have to find the combination of inserts and shoe brand/style that works.

I use a style of New Balance that I replace every 6 months.  I only put in about 10k steps per day and the rest is stretching for topstock, on my knees, on the floor, etc. so they provide enough comfort for the light amount of walking I do.  Being an OGP picker is going to be much different in the amount of abuse your feet take.
[fr476f3] (score 1, diepte 0) I broke my foot when I was a kid. Nobody ever said I would need to be careful with it in the future. I wore heels all the time as a teen/young adult. Now the bones in that foot are collapsing in on themselves. Only fix is surgery. Surgery puts you off the foot for a minimum of three months. I can’t afford to be getting reduced pay from short term disability for that long. So until the bones fully collapse and I physically can’t walk on it, no surgery. I wear tall boots and use good insoles. But I’m still in so much pain by the end of a shift that I’ve had close calls making it 20ft from my bed to the bathroom.
[fr47h20] (score 1, diepte 0) I ended up having to get surgery on both feet for that but I got relief finally.
[fr4dt99] (score 1, diepte 0) Plantar fasciitis. Google the stretches, they help and find the right shoes FOR YOU! Mine was caused by skechers memory foam, switched  to aisics (two sole styles, one is harder and doesn't bend (no good) and the other is more bendable). My feet haven't hurt since.....
[fw0ntjj] (score 1, diepte 1) Did your inserts cost anything? I went to the podiatrist here in town and was basically told that I would have to pay $130 for his inserts and they're basically hard rocks to shape my flat feet better. I don't have the money simply for this. I also have state insurance since I don't make much (my wife stays at home with the baby and we have my one Walmart income)
[fw0tpdx] (score 1, diepte 2) I'm still going through physical therapy, but I'm supposed to get my inserts in a few more weeks. The doc said it depends on my insurance. Without any coverage it'd be $500. Seeing as my Walmart insurance isn't even helping cover my PT, I'd be surprised if they helped with the inserts...
[fr4jk0z] (score 1, diepte 0) This sounds like plantar Faciitis as many people have already mentioned. There’s 3 things you can do to help. 

1. Stretch! Your calves are most likely extremely tight from walking so much and pull on your Achilles’ tendon which pulls on your plantar fascia  as well. Google “runners stretch” and do this literally as much as you can whenever you can. They looser your calf muscle is the less it’ll pull going down and the pain will decrease over time. Stretching is by far the most important thing. 

2. Breaking up scar tissue. Over time with increase inflammation you’ll have a ton of scar tissue. Use a golf ball, place it on the ground, and roll it up and down your foot and hard in your hell as well. It’ll hurt doing it and but over time it’ll feel better and help loosing that plantar fascia. 

3. Use tape if it’s really bad. There’s a number of tape jobs to do on the foot, but the best one is simply lifting the arch up. Get athletic tape, should just be plain white athletic tape. Johnson’s is the best brand to me but everyone is different. Place the start of the tape on the top of your foot and wrap the tape around going under bottom of your foot one time and then back to the top where your starting point was again, and then rip the tape and tape it on. If the tape feels loose then you can wrap around again. 

Pro tip: switch up your shoes every 3-4 months, most shoes are designed to just last that amount of time. Brooks and new balance are really good. Also if you can get orthotics, those help as well. 

PF is a bitch. But doing these things helps tremendously, it never really goes ago but you can bring pain to a minimal notice. And again, Stretch your calf muscle!
[fr4rec5] (score 1, diepte 0) I got some of the Dr Scholls “custom” insoles that we sell upfront by the pharmacy and I’ve noticed major improvements!!
[fr5cyal] (score 1, diepte 0) You probably have planterfaciatis  Poor spelling but get shoes with good arch support stand on a curb and push your heel down to stretch you calf’s and bottom of your feet. Freeze a 20oz water bottle and roll the bottom of your feet over it after work to stretch it out. That’s what I did
[fr5j38m] (score 1, diepte 0) I have plantar fasciitis, flat feet, & work in OGP. Arch support is important, however it can also weaken your feet if you rely on it too much. My doctor told me to never walk barefoot, even around the house because that will make it worse.  There are exercises you can do that help. Make sure to stretch your feet before, & after walking or getting ready for bed. Take Aleive before your shift, & before bed. It takes forever, but eventually if you take better care of your feet they will improve.
[fr72wc9] (score 1, diepte 0) When I first started my feet hurt alot. But it got better over time. If you have intense pain probably should see a doc
[fr8kwya] (score 1, diepte 0) If you can swing the big price tag go to the Brooks running website. There is a questionnaire there that will ask you some questions about how you walk, foot type, etc. Then they will recommend a shoe model they make. I bought one of the recommended shoes and they are the most comfortable pair I have ever used for work. I average probably around 8-10m a shift. I have large, flat feet, and over pronate mildly. Feet don't hurt anymore with the shoes I chose.  If the Brooks are too pricey at least answer the questions, and then use the recommendation to research similar shoes from other companies.
[fw0kzv2] (score 1, diepte 0) This is me. I feel like bawling the pain is so tremendous in my feet and legs. Feels like glass. Is there any remedy?

