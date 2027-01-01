# Label-batch batch_0406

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
Schrijf het resultaat naar `batch_0406.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 3u7n7d, zywm4t, 16t3g85).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3u7n7d ===
SUBREDDIT: r/Frugal
DATUM: 2015-11-25  SCORE: 139  REACTIES: 30
TITEL: How to fix the Achilles notch on a pair of running shoes.
POST (source_id=post):
Hi. I have a pair of running shoes that are in ok condition except for (I had to google this) the Achilles notch, the part of the shoe at the very back where your Achilles tendon is

http://www.runningshoesadvice.com/wp-content/uploads/2014/11/shoe-parts.png

is damaged from wear on one of my shoes and it's chafing my foot to the point where I just gave up yesterday. The shoes are in good condition otherwise. Does anyone know of anything I could do like glueing padding or using duct tape of something to get them to last a bit longer?

Edit: Thanks everyone for your help, I've managed to fix them. The fabric and padding behind my right ankle was worn down in an uneven pattern. What I did was cut out a square so there was no padding behind my ankle at all just the outer layer of the shoe. I got some "Foam Padding" designed for feet with blisters ect and cut out two squares matching the shape of what I cut out and stuck them into where I cut out the padding doubling up.

http://imgur.com/tT3MSY5

Then I cut it to match the existing layout of the notch. It's a far more tidy job than it sounds and very comfortable.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxckyey] (score 13, diepte 0) When mine does that, it's because the fabric is worn out - you can use some moleskin and it helps the chafing!
[cxckxwn] (score 12, diepte 1) Metal? Among the shoes I've worn through that part of the fabric, all have been plastic. I've heard it's a thermo-formed plastic ("thermoplast"), which can be re-molded by putting your shoe in a gallon Ziploc bag and dipping it in near-boiling water. Then you can reshape the plastic in the heel of the shoe, maybe even to not dig into the back of your ankle. This may not work with off-brand ziplocs - they don't all stand up to hot water as well as Ziploc brand.

Alternatively, take it to a shoe repair place and ask their advice. They may be able to fix it for $10 or so, or at least tell you a good DIY solution. I will add that it's *not* a great fix to glue fabric with Shoe Goo over the worn spot - it hardens too much when the glue dries and does the same damage as the exposed plastic.
[cxcrldp] (score 9, diepte 0) Plenty of advice here about how to fix them, and it may be common knowledge but...

If they're over a year old, I'd just replace them. Even when visibly ok, shoes wear out and good ones are important for injury prevention. If you haven't done so before, go to a running store, have them watch you walk/run, and get suggestions for which kind of shoes would work best for you.
[cxckrf0] (score 5, diepte 0) In many shoes there is a small piece of metal in the Achilles notch that helps the shoe stand up right.  You probably bend it a bunch a times by putting your shoes on without uniting them.  Get a vise-grip and pinch tightly a bunch of times to bend that metal back into less of an accordion shape.
[cxcotem] (score 5, diepte 2) moleskin can be found pretty much anywhere that has a pharmacy. Ive purchased it from walmart near the Dr. Scholls inserts.
[cxcl2hh] (score 5, diepte 0) Shoemaker. That repair is a standard procedure from my longtime trusted shoemaker.
[cxcs4mf] (score 5, diepte 0) For future reference, tie your shoes a new way to reduce this: http://www.popularmechanics.com/adventure/sports/how-to/a15492/how-to-tie-running-shoes/
[cxcl048] (score 4, diepte 1 OP) Well I kind of wore away the fabric and there seems to be some kind of plastic in there, maybe a plastic equivalent of what you're talking about. I wonder if I can just cut it out. I'm not sure what that back bit of you shoe is for anyway.
[cxcl26r] (score 3, diepte 1 OP) Cool, that's exactly what happened, the fabric wore away. Can I get moleskin in a pharmacist? I've never used it.
[cxcy0al] (score 3, diepte 1) Follow up question for you if you don't mind me asking since I've never had shoes repaired before. How much does something like this cost to get repaired? This seems like it makes sense to do with my nice shoes but is it cost effective to get my $40 pair of boots repaired?
[cxcnobd] (score 3, diepte 0) Go to the women's section of the shoe dept of Target. They will have a pad you can stick on the back of the shoe. They come in beige and black.

[Like this one](http://www.belk.com/AST/Main/Belk_Primary/PRD~390029582101/Implus+Sof+Sole+Heel+Liner+2+Pack+br+.jsp?navPath=Shoes/Shop/Womens/ShoeAccessories&cm_mmc=Search%20-%20Google-_-PLA%20Basic%20Campaign-_-PLA%20Primary%20AdGroup-_-AutoTargets&kpid=0400699492771&gclid=CIfpo9n1q8kCFcUXHwodxnsDFw).

I have a pair of these in my shoes right now. Feels great.
[cxd1v1s] (score 3, diepte 1) A real shoe store though. Not some Dick's Sporting Goods or Footlocker or something. You will not find an expert at those big box places unless the staff just happen to be runners.
[cxcqdbx] (score 2, diepte 2) If you are a runner, that notch helps align the foot in the shoe if you heal strike.  This in turn is supposed to help protect your knees
[cxcuijm] (score 2, diepte 2) i find mine at dollar tree, personally.
[cxdxdmw] (score 2, diepte 2) Probably not in a pharmacist... they might not like that. But - any target, walmart, fabric store, etc...
[cxcl42v] (score 2, diepte 1 OP) Ok, I'll give it a go.
[cxcqnay] (score 2, diepte 0) Depending on the shoe you can just cut it out with a knife and some elbow grease. If you get yourself a speedy stitcher from Tandy leather you can fix stuff like this. It allows you to sew through thick things like canvas or leather or in this case, a shoe. You could sew a a patch over it.
[cxcxq4t] (score 2, diepte 1) Agreed, I'd rather spend a $100 on a nice pair of new running shoes than risk injury and waste money in other ways (needing to go to the gym for fitness if I can't run, needing to go to the doctor's if the injury is bad enough, etc.)
[cxd6ofa] (score 2, diepte 2) My son breaks down his shoes at that spot. It's not too hard to repair, but requires a little bit of hand-sewing. The last time I fixed them, I used a little piece of foam from a worn-out mattress topper and some fabric from a black t-shirt. Stuffed the foam inside the worn place until it felt comfortably padded, cut a piece of t-shirt material to cover the hole and stitched it down with black thread.
[cxd0spf] (score 2, diepte 0) If they're Nike running shoes, check the tag on the tongue for the manufacturing date. If you're within 2 years of that date , you can send them in to Nike Warranty, and they'll send you a new pair of equal quality/price point for FREE. http://help-en-us.nike.com/app/answers/detail/a_id/53421/kw/Warranty/related/1
Source: my $350 Nike snowboard boots wore out in one season (75 days on snow as a snowboard instructor), sent them in to warranty, they sent back a brand new pair of the same style (different colour way). They accidentally sent a mens size 7 instead of women's at first, but they covered the cost to ship them back and had the new pair shipped to me before the next ski season.
[cxd13d1] (score 2, diepte 1 OP) Excellent to know thanks. They're older than that but handy to know for next time.
[cxcqfwy] (score 1, diepte 3 OP) Ah, interesting, thanks.
[cxczpxc] (score 1, diepte 2) Hmm, that depends I guess. Here it is 12€ fixed price, another shop two streets over could be 25, I noticed the prices vary greatly.
Maybe ask in a local subreddit
[cxcnq2b] (score 1, diepte 1 OP) Oh cool. We don't have target but I think I know where I can get these. That's good thanks.
[cxcuk39] (score 1, diepte 2) yup, one of those, and some moleskin over it to help with chafing, and i think you're good to go.
[cxcumds] (score 1, diepte 1) I had a pair in which that spot that OP is describing had worn out, the sneakers were perfect otherwise. I made a little 'pillow' from some fabric and interfacing and padding, and sewed it into the lining of the shoe with an upholstery needle. worked great.
[cxdk8tq] (score 1, diepte 2) which are example of real shoe stores?
[cxdncd8] (score 1, diepte 3) A local sports equipment shop that specializes in high end running and hiking gear. 

They can look at your stride, the wear on your current shoes, and find something that offers the support you need to prevent injuries because that's what they focus on.
[cxdvxqe] (score 1, diepte 3) I can only speak for the Boston area, but they tend to be smaller stores. Marathon Sports is a popular one in the city, and there are a bunch of other small, running enthusiast stores in Mass that I can recommend if anyone is interested.
[cxd15xe] (score 1, diepte 1 OP) True, I've been injured like that, not fun. I wouldn't bother but they're in good nick otherwise, I kind of only want them to last another couple of months.

=== THREAD zywm4t ===
SUBREDDIT: r/Frugal
DATUM: 2022-12-30  SCORE: 5  REACTIES: 30
TITEL: Frugal runners of Reddit, how do you manage your running shoes?
POST (source_id=post):
The past two years, I found myself getting into running, ran 2 half marathons this year, and will be running another one in 3 months. I bought my running shoes 2 years ago, and at my last HM they feel way worse than they have been. Since there are bald spots on the outer sole already, I'm going to put them into retirement and use them as trainer/gym shoes. Still, I feel a bit wasteful.

Do you guys have any ideas how to prolong the life of running shoes? 

Perhaps there are good insoles that can compensate the lost of cushioning? Any recommendation?

How do you keep new running shoes prime for longer? 

Thanks!

edit: 
Thanks for the advices!
In summary, don't cheap out on shoes. It will be cheaper than surgeries to fix the injuries.
Thank you all for the advices, I'll keep my old shoes for non-running purposes only.

Happy new year folks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j287b8w] (score 39, diepte 0) The only thing you can really do is have several pairs of shoes that you rotate for training. But that mostly preserves the uppers and insoles. Not much you can do about the cushioning and soles. Only wear them for running.

I can't imagine training and running half marathons on shoes that are that old. You can seriously hurt yourself. To save money, find sales, closeouts, even slightly worn shoes on ebay.
[j28nu6l] (score 10, diepte 0) I’m a frugal runner. But I’ve made it to 40 years old and still run daily. So I get the ASICS Kayanos every 500. It’s my splurge.
[j2888iv] (score 9, diepte 1 OP) Learning the hard way.

After last HM my left plantar fascia hurts for a week, but doesn't hurt as much when wearing a new pair of running shoes. 

For the new shoes I'm getting a generation behind the latest ones, not a bad deal I guess.
[j28oxsf] (score 8, diepte 0) I run in Hokas and manage to log between 750-900 miles per pair. 

Use the older pairs for off road and muddy running. When they don't feel good / I get weird niggles in a pair I throw them out.

Plus I only buy shoes that are from two seasons ago when they are 50% off or more. Whenever I see a good deal I get them.
[j291zez] (score 7, diepte 0) Um don't cheap out on something that can mess up your feet real bad in running those distances. I made that mistake once and never again. Just buy last year's models on clearance.  They wear out and there is nothing you can do about it.  Also if you need to wash them don't put them in the dryer as that can shorten their life.
[j28pfmt] (score 6, diepte 0) Yikes, 2 years? 

I rotate two pairs of shoes and throw them away after 6-months (I also supinate, heavily, outside wears out quickly). So, I am getting 3 months per pair.

How do I do it? Stock up when they go on sale. I run in Mizuno Wave Riders and Saucony Ride. By purchasing previous year models, my average shoe cost is about $65 per. For example the Saucony was just under $40 this past Thanksgiving and I bought 4-pairs.

I have about 5 years of running shoes in my closet.  

I have deal alerts on Slickdeals and that is where I end up finding the good deals.
[j294kjo] (score 6, diepte 0) My husband is an avid runner and one thing you don’t skimp on is shoes because they affect your whole body and can impact your body when you get older. You should invest is good shoes. Retire them after 500 miles. By that I mean switch them over to “everyday shoes” or “yard shoes.”  Find a good pair you like and just buy the older model of the same shoe. You can often find them on sale when a new version comes out so just keep an eye on the websites that sell those shoes.

Keep in mind the frugality is meant so you can splurge on things you want/need. So consider shoes an area where you aren’t frugal.
[j28l1um] (score 5, diepte 2) check into your health insurance options man, im not a runner but i know you might be able to get some realllllly nice custom inserts or something for really cheap or free. If you can do that, you can talk to the foot doc about your concerns etc and get a really nice set up.
[j28oyjt] (score 5, diepte 0) Buy them now!
[j286zsb] (score 4, diepte 0) Let them dry out completely between runs.
[j29nw65] (score 4, diepte 0) Play the long term frugal game by saving on therapy and medical expenses - spend the extra cash on good shoes.
[j28jy69] (score 3, diepte 0) replace shoes about every 500 miles , new balance 903
[j28qr6c] (score 3, diepte 0) I’m newer to running casually and got Brooks Adrenalines off of eBay for about half the retail cost. I can check the bottom tread on photos and never have had a problem so far.
[j29k4kh] (score 3, diepte 0) Shoes are far cheaper than copays for orthopedic doctors, unless you have platinum health insurance. I buy about three times a year, but know runners who buy twice as often. If you find a brand and size you like, look at online discount vendors.
[j29vacw] (score 3, diepte 0) Don’t cheap out on running shoes!  Any money you save will be offset by the knee replacements you’ll need when you age. Replace after 200-300 miles.
[j2889ve] (score 2, diepte 1 OP) Never really thought of the moisture problems, I'll keep it in mind!
[j29lqg4] (score 2, diepte 1 OP) Yeah you're right. I hope your injury wasn't bad...
[j29lf6b] (score 2, diepte 1 OP) It's a bit hard to retire shoes "early" despite the long term benefit of not avoiding costly injuries. I'll keep it in mind though, I got myself a new pair already, thanks!
[j29mb5u] (score 2, diepte 0) I usually rotate between 2 shoes. I don’t wear my running shoes for things other than running. I replace them when they begin to wear out, which I can tell by the difference in how they feel and whether I start to get soreness and aches. Usually I replace around 300-500 miles depending on the shoe.  When I find a shoe I really like, I buy a pair or two of that model on sale if I can still find them.  If I can’t buy the same model anymore, I go to my local running store and get fitted again.  I retire my old running shoes to walking shoes.  I don’t cheap out on shoes. I buy the shoes that fit me the best regardless of cost. I’ve had injuries from running in shoes that don’t fit well in the past, and I’m not making that mistake again.
[j2a557m] (score 2, diepte 0) Check out www.runrepeat.com when you need to purchase a new pair.  If you have a particular shoe that you like, it will show the cheapest seller.  I also recommend buying past models of shoes for added savings.
[j2abzlo] (score 2, diepte 0) Cost of new shoes vs cost of medical bills. Easy.
[j2axta6] (score 2, diepte 0) Setting aside a few bucks every month is cheaper than a gym membership & good shoes will save you from injury and the costs that could incur!
[j2clr2o] (score 2, diepte 0) My SO runs. We get his shoes when they go on sale (typically 2x a year) and buy multiple pair at once. He typically rotates them to regular shoes after 5-6 mo and to yard/painting shoes after that. Black Friday he bought next year's supply (2 or 3 pair).
[j2b3nhk] (score 1, diepte 2) I’d recommend having multiple pairs of casual daily shoes also. It’s never good to wear the same shoe everyday. They need some time to breathe and air out in between!
[j28inv9] (score 1, diepte 0) I love my Smartfeet insoles. Between those, rotating uses, and drying them thoroughly, I can usually get a year or more out of two pairs of shoes. I don't run marathons, though.

I also buy mine during the Amazon Prime sales. I'm not picky about color, so I usually get two pairs of my preferred brand for the price of one.
[j29ktry] (score 1, diepte 1 OP) Yepp got myself a new pair already!
[j29n2dt] (score 1, diepte 2) I was able to run the half I was doing but finished in lots of pain and could barely walk.  I also had pain throughout training. Took 2-3 weeks to feel normal with no running afterwards.  I did a full last year with good shoes and only had normal soreness for a few days.  No pain during training either.  I rotated shoes through training to help as well.
[j2ayfjn] (score 1, diepte 0) I found a pair that I like and find older models on 6pm and eBay. I’ll even buy cheap used ones on eBay if the soles are pristine.
[j2c1tkf] (score 1, diepte 0) I am sure this has ALL been said a number of times, so likely just repeats:

* rotate out shoes every 600-800 km's
* shoes are pretty personal, so it's not just the brand or the cost
   * I use Hoka for trail, new balance for road (but I bought a pair of ON Cloudmonsters, so I'll see how they do!)
* cycle through 2 pairs instead of just having one pair
   * it helps the longevity, but also will work your body differently
* listen to your body, and don't be afraid to stop a race early or slow down training
[j2cy1ig] (score 1, diepte 0) Barefoot on the treadmill. If I'm outside just something light and cheap.

=== THREAD 16t3g85 ===
SUBREDDIT: r/WorkBoots
DATUM: 2023-09-26  SCORE: 8  REACTIES: 30
TITEL: How do you keep your feet from sweating and stinking
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k2curo3] (score 22, diepte 0) Merino wool socks.  I personally wear People Socks for their higher percentage of wool at a reasonable price, but the majority of people on this board will tell you to buy darn tough.
It sounds counter intuitive but wool regulates the temp of your feet, wicks the moisture away better than cotton or synthetic and has some anti microbial properties to keep the funk at bay.
[k2cyrzt] (score 13, diepte 0) Get a boot dryer and dry your boots every night
[k2do1aa] (score 4, diepte 1) This is what I do every night for the past 9 years. Also, putting you boots in a freezer once in a while within a trash bag will help kill bacteria. Like over a weekend
[k2culmi] (score 3, diepte 0) Darn tough william Jarvis full cushion socks
[k2hglb6] (score 3, diepte 2) I get that, but I find it extremely hard to justify spending $25/$30 1 pair of socks that has a lifetime warranty when I can get 4 pairs of socks that have a higher wool percentage and last just as long for the same price.
[k2cxmcl] (score 3, diepte 0) Material matters more than anything else. Polyester socks tend to grow microbes and smell more easily, and don’t breathe very well causing you to sweat more to cool off. 

Merino Wool is the best material I’ve found so far when it comes to “this doesn’t make me sweat” or “this wicks sweat away from my feet, allowing me to sweat without it all staying at my feet”. 

Best brand: darn tough socks. 

I’ve found I also like to add-in Injinji 5-toe wool sock liners, as these help to wick sweat out from in between my toes as well, allowing for even better sweat control (I recommend ordering these a size up than they recommend)

Bamboo is softer and still very comfortable, but most bamboo socks are lyocell based fiber instead of mechanically separated fiber, so they lose their “anti-microbial” advantages. I’d put them right above cotton. 

My favorite brand of these is “Eco-sox”.

Additionally: 

1. Wash your feet. Not just a shower wash, but a deep clean. Like, get a gallon of 70+% isopropyl alcohol and put it in a shallow bucket. Put your feet in. Get a brush that has thin bristles to get under your toe nails. Scrub hard. Do this at least once a month, preferably weekly if you are in your boots often. Let your feet soak for 15-30 minutes while enjoying some tv or video games. 
Estimated cost:

Shallow Bucket: $5 (you can use a Home Depot bucket but you won’t be able to fit both feet at once in one bucket so buy 2)

Isopropyl alcohol: $10

Soap: (optional) $3

Foot brush (to be reserved only for YOUR feet. Do not share): $3-10
[k2d7s94] (score 2, diepte 1) This is the way
[k2gmqei] (score 2, diepte 1) darn tough has that nice lifetime warranty. haven't needed to use it yet but hard to beat.
[k2d2ymz] (score 2, diepte 0) Those tips above are exactly what you need. I saw a podiatrist and skin doctor a few years ago.  
I had to go on an anti fungal pill and throw my socks & boots away. It sucked. 

If the boots have a fungus inside you need to kill that first (spray or UV light) ….or you are going to keep chasing your tail. It’s expensive up front, but will be worth it.  If that doesn’t work then unfortunately might have to toss the boots. 

A few other tips:

-use CVS foaming antiseptic skin cleanser on just my feet at night. 

-use “10 second spray” a few times a week. You don’t want to use too much spray inside the boots, it will damage the leather and/or liner. 

-UV light  was recommended by my podiatrist. It was expensive, but have had it for years and it’s helped extend the life of my boots.
[k2da9r2] (score 2, diepte 0) Wool socks. 

Make sure the percentage of wool is above 50%. Preferably 70-90%. Beware that most socks labeled wool sometimes only have 5%. Basically useless.

Its antimicrobial in nature, so kills the stank bacteria. 

Might be a big warmer, so you might still sweat, but if they are think it should absorb most of that sweat and kill its smell.
[l9j4zir] (score 1, diepte 1) Je n'arrive pas à trouver un lien pour les chaussettes People. Pouvez-vous me dire où vous les avez achetées ?
[k2cwosg] (score 1, diepte 0) Merino wool socks and if those aren’t enough, foot powder
[k2d63c4] (score 1, diepte 0) Alternative to merino wool that I’ve had people swear by but don’t have any personal experience (these people are experienced outdoorsman, mountaineers, backpackers and such that spend long hours in boots and sweating) is alpaca! If anyone else can attest to alpaca wool socks please let me know, still deciding if I should try them out or not myself.
[k2dbsi5] (score 1, diepte 1) I have 100% alpaca socks, and I only wear them in bed…my feet get too sweaty in them. I’d probably be fine with a blend.

I’ve also heard of “buffalo wool”, which I have yet to try.
[oydm30w] (score 1, diepte 1) Alpaca wool is nice and very soft, because of this, they tend to be less durable than other options. Just something to think about, depending on what you’re needs are
[k2dc2gj] (score 1, diepte 0) I have been exclusively wearing merino/blend socks for the past 15 years, and the benefits are year-round c
[k2djohb] (score 1, diepte 0) Cabela's wool socks are good and resonably priced
[k2dlwvq] (score 1, diepte 0) Change socks when feet get sweaty. Let boots air out daily. Wash feet thoroughly. Get a pedicure now and then.
[k2dml3z] (score 1, diepte 0) I have a little anti-bacterial/anti-fungal shoe spray that I spray in my boots whenever I take them off.       
 Also, I never warm my boots up. My dad has rank feet, and whenever I'm doing anything with him in the morning he keeps his boots on the radiator and then blasts hot air down into the van footwell when we leave. It makes my feet immediately sweat and my toes feel wet, then I have swamp foot then my feet get cold and they stink terrible at the end of the day. Same in summer. Let your feet warm up your boots.          

It's definitely the sweat, so wool socks will save you, but antifungal shoe spray also helps plus some antifungal/antibacterial foot powder. Oh and you can get innersoles with holes in them to help airflow, change your innersoles yearly, they're cheap.
[k2dttpp] (score 1, diepte 0) Pit stop
[k2epw8j] (score 1, diepte 0) Good socks and boot dryers
[k2g88g0] (score 1, diepte 0) Amazon boot dryer. 
Removes any stink you accumulate during the day, and when you put them on in the morning they feel fresh and soft.
Used it for a year straight on my old boots, they never got too hot or melted the glue or anything.
Just leave them on overnight and problem solved.
[k2gh31z] (score 1, diepte 0) On really hot days i use carpe foot lotion
[k2igx1u] (score 1, diepte 0) I rotate at least 2 pairs of boots so they can totally dry out (also use a dryer) between wears. Merino socks help, too
[k2kjctd] (score 1, diepte 0) Wear white or Grey socks. Don't wear colored socks
[k2nvz8z] (score 1, diepte 0) Rotate multiple pairs if possible
[kp0ir4h] (score 1, diepte 0) I need the answer to this as well. I've tried every form of lightweight to ultra lightweight wool socks I can find. My feet are sweaty when I wear them. Every time I Google it I get told that my feet aren't sweaty and that merino wool is the best way. They're my damn feet, I know if they're sweaty or not. How is Google gonna sit there and gaslight me over socks. I can wear just an average pair of cotton socks for the day and nothing. I wear ultralight weight or lightweight wool socks and I just get that clammy feeling.
[mhkb3et] (score 1, diepte 1) Clammy is the right way to describe feeling. I put my socks on, drop the kid off at school and drive to work (30 minutes) and now I’m sitting here letting my feet air out, after taking off my 2 weeks old Red Wings. A cotton sock does me better but I want the anti-microbial that wool offers. Boot dryer, bathe every night and scrub my feet. I’m extremely sensitive to my feet too so I’m just fed up.
[mhm8wsm] (score 1, diepte 2) Coming back to this ... It's such an odd thing. I posted that a year ago and realized that maybe I wasn't describing it correctly. Clammy is definitely a better description overall but they just feel sweaty. When I take the socks off, my feet are actually dry. I don't get it. Maybe I am crazy and Google was right lol. I did however just fight through the weirdness and took them on my out-of-country trip trying to pack as little as possible. I used Darn Tough brand and after the fact, couldn't have been happier. I ended up wearing them several days in a row without them really losing shape or having any smell to them whatsoever.
[m68fmdu] (score 1, diepte 0) (Shoes smell WITHOUT CHANGING your normal routine) show deodorant spray @ ***Lavilin shoe spray*** Works — absolutely no odors ***absorbed into skin*** — until you use shoes @ again 2+ time (bottle lasts 6+ months = past 1 year for single pair of shoes)


***mainly dold on Amazon and manufacturer direct***


(Regular) https://chichlavin.com/en/product-category/hlavin/lavilin-deodorants/


(Extra strength)
https://chichlavin.com/en/product-category/hlavin/lavilin-top/


_____


(Feet ODOR)


***I fully endorse LAVILIN DEODORANTS*** —Cream tubs — are hypoallergenic and were present long before LUMÉ (BOTH arm/foot deodorant were guaranteed for upwards of 7 days = 40+ years ago) since then they added liquid deodorant and entire body products (shampoo, body wash, lotion, shoe) 




-***Lavilin foot deodorant*** 3-7 days odor free (Total Odor Protection — extra strength version — lasts a full week) ***note will leave white marks toes*** (lasts 30 uses = 4-7 months)


-***Lavilin foot lotion*** (LUMÉ type of lotion = apply odor free for ENTIRE day)


-***Lavilin T.O.P. spray deodorant*** (meant for underarms but can be used on feet = absolutely no visible marks) 


____


(Shoes)
- Peet boot dryer *DAILY* (dry shoes at-least on a regular shoe rack = then spray with febreze) Lavilin shoe spray works better


- Merino wool socks during winter ($15+ each)


- breathable —mesh — socks with arch support during summer ($10+ each)
[nl8uxxs] (score 1, diepte 0) Hi:

  
I developed Dryello (on Amazon) and it's great for foot odor and athletes foot. It is a dry stick formulation so it goes on dry and stays dry.  Use it daily. Since I am a dermatologist I developed this for sweaty smelly feet which I also have. Give it a chance-it makes family life a lot better too!

  
Dr. Carl 

Board Certified Dermatologist
[nlb5b7m] (score 1, diepte 0) Maybe try Dryello (Amazon) for your feet. We have women's soccer teams and triathletes using it and they're quite happy about it. I use it for hiking and we go for 15 to up to 18 hour hikes in very rugged terrain. It's a dry stick so it goes on dry and there's no messy powder or spray. You just rub the bottom of your feet and around the base of your toes and then just kind of rub your feet together. It's worth trying and it might really help you out. Also it helps with foot drastically and it's approved as a way of preventing athletes foot.

Street
[oydlb9v] (score 1, diepte 0) The stink is usually from bacteria or fungus. If you soak your feet in a 50/50 mix of apple cider vinegar and the hottest water you can tolerate a 2-3 times a week, it will help keep fungal load down. (Rinse off in cold water to prevent the vinegar smell from lingering). Switch to wool or cotton socks, wool is best (at least 50%) and you’ll notice a significant change.
[k2icku5] (score 0, diepte 2) This is the way
[k2dk7iu] (score -1, diepte 0) Showers

