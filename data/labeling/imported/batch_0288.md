# Label-batch batch_0288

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
Schrijf het resultaat naar `batch_0288.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 2yxmdm, 1q5rywa, 6mb5zf, 7wdbk3).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 2yxmdm ===
SUBREDDIT: r/Frugal
DATUM: 2015-03-13  SCORE: 78  REACTIES: 41
TITEL: Good quality running shoes?
POST (source_id=post):
My husband and I really need good running shoes. I have flat feet, and we're both obese, so slamming our feet down on cement I know is damaging our already unhealthy bodies. My husband is unemployed right now and really anxious about buying expensive shoes, anything over $40 he will not be happy about. I, on the other hand, am anxious about running with poor quality shoes that don't accommodate flat feet and messing up my knees. The shoes I'm looking at (pacer's running shoe store) the cheapest in $77. 



Edit:
Thanks for all the advice, and I'm sure others will benefit from reading your advice as well. I went to a local specialty running shoe store. The salesperson videotaped me as I ran on the treadmill in neutral running shoes and said I slightly over-pronate. She recommended a few shoes that I tried on, I chose the one that was the most comfortable, and then paid $120. I went for a jog immediately after and the difference was huge. I let myself sprint until I ran out of breath, and I felt no shin or knee pain. That felt amazing.

My husband refused to buy any of the shoes, but I convinced him that his two-year-old shoes still needed to be replaced. He said he'll buy reasonably price but decent-quality shoes online.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cpdwo36] (score 24, diepte 0) I can't tell you what a good shoe is because it's very personal. As a beginner runner myself, last spring I was running in old New Balance I got cheap at TJ MAXX but I started to have knee pain. 

I went to a running store and got fitted, they were very respectful that I was on a budget and I ended up with Saucony Omni 12 which is about $110, which is the lower end for quality running shoes.  Since getting these shoes I am injury- and pain-free and even ran two 5k races! Whatever shoes you buy, use them ONLY for running and they will last you 300-500 miles. 

Medical bills are more expensive than running shoes. Never cheap out on protective gear, it's "penny wise, pound foolish."  Get fitted so you're not taking a shot in the dark. 

Good for you for starting an exercise program! Invest in yourself, you'll be happy you did. 

PS- if you are looking into a training program I can't recommend couch-to-5k highly enough. It's easy, it's free, it takes you step-by-step, and it really works.
[cpdwcv0] (score 6, diepte 1 OP) We've been walking regularly for the past year, and now we're attempting jogging, so I know good quality running shoes won't go to waste.
[cpe5hhl] (score 6, diepte 0) I've had runners tell me they never spend over $100 on their shoes. But I also know they probably wouldn't spend $40. Unless they found them on sale. Check out http://6pm.com which sometimes has good deals on shoes.
[cpdw2h8] (score 5, diepte 0) I have been exercising or running is Asics brand shoes for 20 plus years.  I am always very happy with the quality and have outperformed the higher priced shoes I have bought on rare occasion.  I generally spend about 70 for a pair at my local sporting goods store (Big 5) and occasionally they have them at my local "shoe connection" place where I get other shoes at.  Not terribly expensive for a really great shoe in my opinion and I generally get a year out of a pair using them 4 times a week.
[cpe4n4v] (score 5, diepte 0) My girlfriend works in a specialty running shoe store, I'll send your post over to her and hopefully she'll be able to chime in.

I doubt that you'll love the answer though, my understanding is that the sweet spot for running shoe price is $120, pay more and you're paying for features you probably don't need, pay less and you're probably getting inferior foam that will break down faster than the good foam (which should last about 500 miles). 

Once you're actually looking at purpose built running shoes it's the fit that matters more than the brand, different shoes will affect your stride differently and I suggest you try to find a running shop in your area that will do something to analyze your stride as you try different shoes on, one place around here puts you on a treadmill, the place my girlfriend works at just has you jog up and down the store, the important thing is that they can see if you're over pronating or supinating (Google it).

Lastly, make sure to take it easy and listen to your body as you work on increasing your mileage. I'm a 200lb guy myself and every pound brings up the risk of injury a little more. I've been battling shin splints for a few months now and I'm learning to hold myself back to avoid injury, it's hard for me to hold myself back but I can also feel the pressure taken off my legs as I drop some weight.

Sorry for the long rambling, hopefully it helps :)
[cpe5n23] (score 4, diepte 2) Just keep this in mind. Since you said you're obese, remember losing weight is 90% diet and 10% exercise. Think of it this way, you can go jog for 30mins, think of how tiring or exhausting that is. Now instead of that, don't eat one doughnut. The willpower to not eat one little doughnut and you don't have to jog for 30mins. 

Start thinking of food as fuel only and don't fill your tank with more than you need. Count your calories.
[cpdzbod] (score 4, diepte 1) Wow I totally disagree, if your over 30 shoes are everything.
[cpdvzmy] (score 3, diepte 0) I'm a big fan of the idea that if you want to do it, you'll do it without fancy stuff first. I.e., not buying stuff or joining a gym unless you're already maxing out what you can do on your own. Like, start with lifting gallon jugs of milk, or getting a couple of dumbells at the store, and if you outgrow them, then join the gym. Because I've found that simply throwing money at a problem doesn't actually facilitate solving the problem, if the problem is your own motivation. I've got an $80 heart monitor languishing in a drawer, case in point.

Start with the cheap shoes, see if you actually run in them. If you run for a couple of months, consistently, then you can justify the upgrade to your husband. Back in the 90's, when I started running, I just grabbed what I had (which was actually a pair of Keds, if you can believe it) and got out the door. Once I realized I was going to keep doing it, I went to a running store and got fitted with a pair of shoes that made me feel like I was flying. 

I also made "stuff" a reward. If I lost 25lbs, I got a new iPod shuffle. If I went to the gym consistently, I got to buy new gym clothes. That kind of thing.
[cpe516b] (score 3, diepte 1) This post should be higher, I know we're in /r/frugal but trying to get into running when overweight you need all the help you can get to avoid injury, and the first step is getting a good fitting at a specialty running shoe store.

100% agree, medical bills are more expensive than $110-$120 running shoes.

OP could always keep walking and very carefully mix in some jogging while they save for a proper pair of running shoes.
[cpe16ji] (score 3, diepte 2) Hell, I'm in my early 20s & shoes make a huge difference.
[cpefqw4] (score 3, diepte 1) Also, once you had a pair fitted,  no one's stopping you from buying a second identical pair on sale somewhere. I've had shoes that where so good I later regretted not looking for a second pair when they where out of stock everywhere.
[cpe7r76] (score 3, diepte 0) This website [http://www.runningwarehouse.com/](http://www.runningwarehouse.com/)has great deals if you check out their sale shoes. They have a huge selection, and great prices. Their customer service is also incredible.
[cpeafcv] (score 3, diepte 0) I really like asics. There was a pair at meijer for $35 today with Mperks. You might not know what meijer is.  Don't get nike!! Every single time I buy them I regret them and they hurt! I am a big girl that jogs occasionally) I like to buy off 6pm sometimes they have like a 10% off coupon, free shipping. 
Asics are very true to size, it's nice to try them on at the store to see how the brand sizes run. 
I'd stick with asics and new balance.
[cpdweh2] (score 2, diepte 2) Ah. I see. I like Saucony and New Balance.
[cpe6bov] (score 2, diepte 2) It took probably 4 weeks of running/hiking 15-20 miles/week before I was really comfortable in them.  Keep in mind I had severe knee pain going in, and which started lessening about a week in.  The 'pain' was pretty much all in my calves.  It's kind of bizarre how most running shoes are engineered so that you don't really use your calves at all.  Also, it wasn't really pain, like, not like the knee pain I had which was real pain.  The 'pain' is pretty much analogous to the pain you get in your muscles when you start lifting weights again after not lifting for a year or two.
[cpe8axd] (score 2, diepte 5) I'm 5'2" and about 135-140. I've recently gained some weight but don't own a scale so I'm not sure exactly at the moment. I think form is a lot of my issue. I was a little ham as a kid and despite getting my gym membership at 14 I ran my first mile at the ripe old age of 20! I'm not very good at it and I can tell my form needs work when I do run on the treadmill. It's hard to describe, but as the run gets longer I can just feel that my form isn't right no matter what I do and the shoes don't feel right. I definitely don't think they'll be a cure all, but they will probably be better than what I've been using!
[cpdzuj8] (score 2, diepte 1 OP) I'm not morbidly obese to the point where high-quality shoes would be torn apart by my weight. My doctor said I had flat feet and recommended high-quality shoes with arch support, so no offense, but I'm going with what my doctor recommends.
[cpe4am6] (score 2, diepte 2) The commenter you replied to had one bit of advice that is worth listening to, though.  If you walk without shoes (or jog lightly) ... Even on a treadmill ... You will find out if you are guilty of landing too hard on your heels or not.  Some types of running shoes have so much heel cushion and support that they don't let you feel HOW you are running, which can lead to too much heel strike.  It's a mistake you feel almost instantly if you jog is sock feet or barefoot for a couple minutes.

I used to get shin splints really bad when I ran or even just walked too fast for too long (more than a mile) on pavement.  When I started running in vibram shoes (weird shoes with toes and minimal support) outside and barefoot on my treadmill, that stopped.  It made me run differently than I had been running in the past.  The rest of my joints seem to feel better too (knees and hips, especially, but honestly even my shoulders would ache from the jarring effect of landing on my heels).

Just something to think about, we all think running is so natural that it doesn't involve any technique, but it's possible to run in ways that are bad for your body.
[cpe0sia] (score 2, diepte 0) My advice is to find some other area where you can cut back your expenditures and get proper running shoes.  Especially if you are concerned about your knees, getting fitted for shoes at a running shop is a really great idea to avoid injury.  At a minimum, people with low arches tend to over-pronate, so look for some quality stability running shoes (I've seen the Asics GT-2000 2 for pretty cheap online, but not for $40).
[cpe5iva] (score 2, diepte 0) When my husband first started running to lose weight we went to the New Balance factory outlet store. If you have one of these in your area, sign up for the mailing list so you know when they're having a sale. He wears his running shoes down regularly, but we have been able to get 2 pairs for $50 on a good sale. This would probably work with factory outlet stores for other brands also, as long as you aren't concerned with having this years model.
[cpew0rt] (score 1, diepte 3) Such a good thread, I find its all down to motivation. And don't forget counting calories is also Frugal!
[cpdwr4v] (score 1, diepte 0) For heavy runner, brooks beast. Invest in a good pair of running shoes are good for your knees and health care as well.
[cpdybmg] (score 1, diepte 0) In my experience, you really just need to try out different shoes and see what works for you.  I jumped on the minimalist shoes bandwagon three years ago and have been running in New Balance Minimus-variety shoes ever since.  I've only bought two pairs.  They last a really long time (I run 20-30 miles per week), I mean, they're totally beat to shit at this point and have holes in them but the soles are still intact and they're comfortable so whatever.

Before that I was running in Asics, mostly because they have so much support.  Around this time I started developing bad knee pain in my right knee, which is why I made the switch over to the minimalist shoes, because everyone was raving about how they help out with knee pain.

My knee pain is virtually gone now, but it probably has more to do with my weight than anything.  I was 40 pounds overweight when I started developing the bad knee pain and now I'm at a healthy BMI for my height.

I'd recommend either New Balance or Asics.  I bought a pair of Nikes 4 months ago and started developing knee pain again, which was definitely do to the shoes for whatever reason.
[cpe5bkd] (score 1, diepte 1) Did you find it took you a while to get used to minimalist running shoes? Was there pain at first?
[cpe6zcs] (score 1, diepte 3) This is so helpful,  thank you! I've had really bad knee pain for almost 10 years now, (I'm 21....) I've been going to the gym since I was 14 but I've never been able to really run because my knees/ankles just hurt too much. I will definitely have to try these shoes.
[cpe7cbk] (score 1, diepte 4) No problem.  My advice for you would be to first check your weight.  I'm pretty confident that most of my knee problems stemmed from being 40 pounds overweight.  I dunno what country you live in but in the United States we've got this measurement called the 'BMI' (Body Mass Index).  Once I reached my target BMI, my knee pain virtually disappeared.  These days I only get knee pain after a multi-day backpacking trip or days where I hike 15+ miles.

One thing to note though - minimalist shoes are not some kind of miracle technology that will solve all of your problems.  They just have engineering that make it so that you naturally run with decent form, whereas most other running shoes you have to constantly check your form.  There's quite a bit that goes into form for running, but what it all comes down to is:

heel strike = bad form
fore foot/bridge strike = good form

Ever try a heel strike in a minimalist shoe?  Holy fucking shit it hurts and you're body's natural response is to not do that again.
[cpenq6o] (score 1, diepte 1) Similar story here, overweight runner, switched to zero drop shoes and found I stopped getting tendonitis in my ankles. I have Merrell dash glove shoes, picked up a pair 18 months ago for cheap because the style was being discontinued, I liked them so much I went back and snapped up the last pair in the shop as a backup. The first pair have seen me through 3 marathons and multiple shorter events (including training for em, of course) and I only finally broke out the second pair 3 weeks ago (because my purple ones are full of sandy mud and need a good clean)
[cpdza8p] (score 1, diepte 0) Go to a good sport shoe store, gazelles or a small local shop and get fitted and property sized and pick out a last years model then take all the data, leave go home and by that exact shoe online from Amazon for $60.  
 
I'ts a bit rude but your in a pinch right now just be sure if your using a local store to buy some stuff from them in the future.
[cpezr8p] (score 1, diepte 1) This really is a dick move but if you don't money you gotta do what you have to do.
[cpedd5q] (score 1, diepte 2) I get the underwear but why shoes?
[cpe41pf] (score 1, diepte 0) Don't buy cheap shoes. Find the shoes that are right for your feet, then shop around for the best possible price. 

I like Nike Lunarglide. The current version (6) retails for about $110, but you can sometimes find closeouts of earlier models online or in the clearance racks at DSW.
[cpe4bkr] (score 1, diepte 0) Fitting insoles. Here across the pond I can get insoles made for my feet for 20. I wear those in all my shoes.

Or you try this barefoot running thing, are they called vibrams? The ones with toes, ninja like.

And talk to a doctor, jogging is tough on knees even for skinny me.

Cycling maybe? Takes longer for a workout, is a bit more costly, but easier on the bones and you get to see the country.
[cpe54og] (score 1, diepte 0) Go to an outlet nike store!
[cpe8qfe] (score 1, diepte 0) Check TJ Maxx for some New Balance or Mizuno shoes. I got a few pairs of Brooks at Ross for $30 each a few months ago (regularly priced at $120).
[cpebkxk] (score 1, diepte 0) I'll throw in my two cents here...[SKECHERS GO RUN ULTRA](https://www.youtube.com/watch?v=YyKS0h3PzVs).  This shoe has the most cushioning on any shoe I have ever owned (I used to run in Mizunos and Brooks) and is great for trails.  

Disclaimer: I am not a ginger.
[cpegai9] (score 1, diepte 0) I have been buying training shoes from Reebok.  You can sign up for emails and get a coupon, I think it is 15%.  They have also been adding a $20 off $65 coupon in the shipments that I have received.

I recently purchased Asics from running warehouse. I performed a Google search for the shoes I wanted and the site happened to have a coupon code.

Outside of those we hit sporting goods stores and look for clearance. These are a few options, however fit is key so YMMV.

http://www.reebok.com



http://www.runningwarehouse.com
[cpeltk0] (score 1, diepte 0) I managed to get a good deal on Mizuno running shoes on Amazon, they range in price from $37 - $150, many different styles for men and women. Mine are very comfortable and I've been extremely pleased with the purchase. Good quality shoe.
[cpfbyje] (score 1, diepte 0) I would check out Amazon.  I used to spend the ticket price at some of the local places but found that if I bought one model back you can save almost 50% off the price.  I've purchased a few pairs of Asics Noosa Tri shoes for 70-80 dollars shipped to my hours, (due to Amazon prime).
[cpe1foc] (score 0, diepte 0) Honestly I go to goodwill and thrift stores and find shoes that would retail 100-200, make sure they're not worn down much, and buy them plus a new insert. Comes out to 20-30 usually, just takes time to find your size/not extremely worn
[cpe9wp1] (score -1, diepte 1) I'd rather be homeless than wear second hand shoes or underwear
[cpekgfh] (score -1, diepte 3) Never walk in another man's shoes

=== THREAD 1q5rywa ===
SUBREDDIT: r/Frugal
DATUM: 2026-01-06  SCORE: 11  REACTIES: 41
TITEL: Does anyone replace the insoles of their shoes?
POST (source_id=post):
My shoes always hurt my feet after a while and the outer soles are always fine and not worn down but I’m thinking it’s the inner soles that have worn down and need replacing. 

Is it worth to change the insoles if the outside is still good? I can’t afford to buy a new pair of shoes  right now so if I could find a way to not make my feet hurt in what I have then that would be great. 

On that note is there a brand of insoles that anyone recommends?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ny27b39] (score 15, diepte 0) I put powerstep insoles in my work shoes as soon as I get them. They aren't inexpensive though.
[ny29a4l] (score 12, diepte 0) being frugal is cool. being comfortable is ever cooler-er.
[ny2auii] (score 7, diepte 0) I have found that even good quality shoes don’t have good insoles these days. There are exceptions like Hoka and Orthofeet but many others just seem to use cheap foam insoles. I almost always replace the insoles as soon as I buy them. Now I have a stack of foam insoles that I’m looking for a use for.
[ny2g8oe] (score 6, diepte 0) You need new shoes if they are hurting you. Also we don't know what kind of shoes we are talking about here. Have you ever had your feet properly measured? Are they narrow or wide? If you are wearing shoes that pinch your toes and your feet are wide you are going to have issues. Especially if you are an adult and you are wearing too narrow shoes your whole life.  A ton of adults are often found to be wearing the wrong size shoe surprisingly.

Note that most shoes on the market have narrow toeboxes because that is what the shoe makers make but its not good for our feet as our feet are not shaped like a point at the end (this applies to both running shoes and things like mens dress shoes not necessarily just women's high heels).

If we are talking about a dress shoe those don't have midsoles and cushioning in general so its likely you are wearing the wrong size or wrong width.

If we are talking about soft sole shoes like running shoes or boots or something that has padding in it then the midsole on your shoe is likely broken down and ready for replacing. You can't fix a broken or worn out insole. New insoles will not fix this problem.

Also don't just have one pair of shoes, shoes need time to dry out inbetween wears, get at least 2, and rotate.

Feet are not something you cheap out on.
[ny2bkkx] (score 5, diepte 2) There are many versions and many considerations. Particularly with steel toe boots, you must be careful that the insoles aren’t too thick so their foot presses against that piece of steel. Also, is the arch support in the boot adequate or do they need good arch support with the insoles?
[ny4nji9] (score 4, diepte 1) Agreed. 

To answer OP's question: yes!

As soon as I get new shoes, I immediately remove the flimsy insoles that come inside the shoes and replace with "Sports" soles like Dr Scholls. 

I use the old insert as a guide to cut the new ones. Then inside into the shoe and they're good for about a year or so. Replace as often as needed, by feel. 

Seems expensive to be putting a $20 insole into new shoes, but like the common reddit saying on here: spend money on whatever you spend your time on. Either shoes, beds, or office chairs. 

Will save you a whole lot of health problems.
[ny276mr] (score 3, diepte 0) The part of the shoe that usually dies first is the midsole, not the insole. Replacing the insole won't fix a worn out midsole.
[ny286oh] (score 3, diepte 2) The insole is the part that touches your foot. The midsole is in between the insole and the outsole. You cannot replace the midsole, you just need to get new shoes basically.
[ny27cvn] (score 3, diepte 0) I change mine, because I tend to wear through them. I haven't found any brands I'd say are particularly good. Recently I've started just tracing the old ones onto an old piece of leather I've got, cutting it out, and using those as insoles.
[ny27nf7] (score 3, diepte 0) Yes, fresh insoles are a game changer.  Make sure to get ones with the cushioning and support you need.  Some are good for low impact walking others for running, some are good for walking on hard surfaces all day for work etc.
[ny2aypt] (score 3, diepte 0) All the time. I do feel insoles are an individual thing, though. It depends a lot on how you walk and your arches. You'll find ones you like but you might have to try a few.
[ny2a3nb] (score 2, diepte 1 OP) What type of work do you do? I need to look into good ones for my partner since he’s on his feet in steel toes for work
[ny35gt9] (score 2, diepte 3 OP) Ah okay. He works in a warehouse on hard floors and on and off forklift type machines all day. I’ll see if that brand works well for him
[ny2jt0v] (score 2, diepte 1) Hokas are my running shoes & they’re the only shoes I always replace the insole.
[ny38lec] (score 2, diepte 3) No, I replace them immediately. I buy new ones when I get new sneakers. The insoles I get also help stabilize my gait.
[ny2pp4e] (score 2, diepte 0) I should in my work boots,  but i generally tear the outside of them up enough that they need replaced completely.  

Like right now,  you can see the steel toes on both boots after a few years of constantly kicking stuff at work.
[ny2qtl2] (score 2, diepte 0) I'm a fairly big guy and walk a lot, so I replace the original insole and then replace those until the soles start to go...I use Superfeet all pupose high arch...
[ny2svmd] (score 2, diepte 0) Its not just the insole, the foam breaks down as well. When I ran i would get 700k out a par. They looked perfect, except the padding was destroyed. 

Treat your feet
[ny2x0y1] (score 2, diepte 0) Dr Scoll insoles fo in my shoes as soon as I buy a new pair. There's almost always not enough support otherwise..
[ny2y2mv] (score 2, diepte 0) I have a pair of Superfeet insoles I use in my shoes. Definitely worth the investment.
[ny30woz] (score 2, diepte 0) It’s not so much the insoles that wear down, but the shoe’s ability to absorb impact that breaks down and wears out over time, some faster than other based on shoe quality and material.
[ny27hyf] (score 1, diepte 1 OP) Oh then maybe I don’t have my wording correct. Im guessing the part im talking about is the midsole, the part the foot goes on?
[ny359e9] (score 1, diepte 3 OP) I’ll keep those in mind for when I look for them for him.
[ny2fl6v] (score 1, diepte 2) I work in a government building and am on my feet on hard floors most of the day.
[nyfsnab] (score 1, diepte 1) I will also speak up for the thin power steps in women’s formal shoes!
[ny27dmf] (score 1, diepte 0) Yes, change the insoles, even if the shoes look fine on the outside. Often, it is the wear and tear of the inner layer that causes pain. New insoles will provide significant relief without the need to buy new shoes.  In shoes
[ny2mvjl] (score 1, diepte 1 OP) I’ll look into those thank you.   I’m convinced now and will give it try. Hopefully it works for me so I can extend the life of my shoes. I hate throwing out shoes when the outsides aren’t worn down at all but they hurt my feet.
[ny34ye0] (score 1, diepte 2) Do you replace them immediately? Or are you saying that after wearing for a while, you find they need new insoles?
[ny39fuv] (score 1, diepte 4) I have heard that all the cushioning that feels so good for our feet is not the best thing for stability. What you are saying seems to support that.
[ny2tg07] (score 1, diepte 0) I always change the insole so I have better arch support
[ny2x75j] (score 1, diepte 1) I get the sport insoles.
[ny2yokj] (score 1, diepte 0) Does anyone replace insoles? Clearly yes, or they would not be sold so widely.

Personally, I tend to replace the ones in boots more often. It depends on the specific shoe/boot and what came in them.  I like the gel ones with a bit of arch support.
[ny352ug] (score 1, diepte 1 OP) That’s what I’m afraid of 😫 hopefully I can extend the life of my shoes with an inner sole replacement.
[ny358f0] (score 1, diepte 0) I prefer ASICS shoes for support after trying many other brands.  I then wanted even more comfort and found gel inserts on Amazon that I like more than the ones in ASICS so I immediately replace.
[ny3oiwk] (score 1, diepte 0) I put replace insoles almost as soon as I get shoes because I need more arch support than most of them provide. I’ve used Dr. Scholls (OK), Spenco (better but hard to come by) and Physiks (?) that I got from Amazon. They are much better than the others. I replace them too if they wear out and the shoes are still good.
[ny3rkbi] (score 1, diepte 0) I do this always - the insole is the place where most worn-out events occur.  If it is a heel-screaping issue, then adhesive moleskin available everywhere!
[ny3ukvi] (score 1, diepte 0) I put birkinstock soles in as many of my shoes as possible.
[ny3zips] (score 1, diepte 0) I have high arches and got custom orthotics through my podiatrist. I slip them into whatever shoe I am wearing.
[ny451ll] (score 1, diepte 0) Seconding the recommendation for power step end souls. I prefer the hiker version, they have the best cushioning. They tend to last about a year and then I'll transfer them to another pair of shoes that I might not wear as often.
[ny59nw8] (score 1, diepte 0) I pull the stock BS insoles and put in aftermarket ones immediately. I get ‘Lexniush’ off Amazon, deep heel cup, high but not too stiff arch, gel under the ball and heel. Last about 4-6 months as a highway/outdoor worker. 9/10 stars, would recommend.
[nycdl9g] (score 1, diepte 0) My podiatrist strongly recommended superfeet insoles. I like them.
[nywtgz4] (score 1, diepte 0) Well, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: sprinsole, fitmyfoot, sooley, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.

=== THREAD 6mb5zf ===
SUBREDDIT: r/nursing
DATUM: 2017-07-10  SCORE: 7  REACTIES: 41
TITEL: Best shoes for Nursing?
POST (source_id=post):
I'm a new nurse and have been working for almost a month now. I've been wearing my Nikes I wear all the time and they're older and starting to feel uncomfortable and I notice my feet are hurting more often after work. I want to upgrade to a "work only" shoe where I'll only wear those shoes while working. What are the best brands/specific shoes to wear that will withstand my 12 hour shifts? I'm a guy if that makes a difference. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dk09ti0] (score 11, diepte 0) lol it definitely makes a difference if you’re a guy. I’m a guy too and we really get limited to the comfortable “nursing shoes”. I’ve seen guys wear crocs lmfao. 

I wear nike air pegasus’s with the “air” bubble insert and they’re amazing for 12 hour shifts. The nike shoes with the air bubbles are kinda pricey but definitely worth it. If you’re willing to ball out on socks too invest in a pair of Stance Fusion socks, they’re great for long shifts and extremely comfortable.
[dk0a7p9] (score 8, diepte 0) Brooks! And compression socks make a huge difference. Once you try brooks you'll never go back.
[dk09znr] (score 7, diepte 0) I wear the Nike free flyknits and they are the most comfortable shoes I've ever worn. They're literally just like a sock with a running shoe bottom. I alternate occasionally with two pairs of Air Max but there's still nothing better than those. https://store.nike.com/us/en_us/pd/free-rn-flyknit-2017-womens-running-shoe/pid-11591063/pgid-12005072 (there's also a mens version)

Danskos made my back hurt like hell.
[dk0fgwl] (score 7, diepte 1) Protip from sneakerhead, if you have any Nike outlets around you, you can usually find flyknits for half the price.
[dk0a0vk] (score 6, diepte 0) Dansko. Hands down. They're expensive, but well worth it. Very, very durable and the arch support is second to none. Only thing is, they're a dorky looking clog, the soles are rock hard (ankle roll hazard if you're not careful) and they will wreak havoc on your feet until they're broken in.
[dk0diiu] (score 6, diepte 1) I like them, but it's worth noting that some people find them too heavy.
[dk0nvbc] (score 5, diepte 1) Fox river socks are the best,hands down. They're kinda pricey but omg it's like wearing a second shoe
[dk09s1q] (score 4, diepte 0) I love my Danskos! But they aren't for everyone. I also really loved my Birkenstocks. But again, not for everyone.
[dk0b4k0] (score 4, diepte 0) I have wider feet and really like Klogs and Springstep slip-on shoes.
[dk0gs7z] (score 3, diepte 2) OMG... my bank account didn't need to know that info!! There's at least two that I can think of!
[dk0dcks] (score 3, diepte 0) Pro-tip: don't tie your shoes. Find shoes that fit well without needing to be laced tightly. Your feet will thank you. I haven't had foot discomfort since my second week of nursing school. I think this is why a lot of nurses like clogs. I'm a dude but not Mario Batali. Pass
[dk0fihx] (score 3, diepte 0) Anything ECCO. Got turned onto these by a CV surgeon. I wear ECCO New Jersey's with A-Line inserts. They hold up well, comfortable, easy to slip on and off, and professional looking.
[dk0l7ep] (score 3, diepte 0) Adidas Ultraboosts. Clouds on ur feet. you're welcome.
[dk2emp7] (score 2, diepte 1) check out vitalsox. https://www.amazon.com/Vitalsox-Patented-Graduated-Compression-VT1211/dp/B004BKIPXO

my buddy in the ED swears by them, picked up a few pairs myself and aint turning back. They don't offer much in the cushioning department but that graduated compression really makes a difference
[dk400sr] (score 2, diepte 1) I must ask: with cloth shoes, aren't you worried that you'll have bodily fluids stain and seep through?
[dk0fle3] (score 2, diepte 2) Yes, that too, thank you!
[dk0ilkc] (score 2, diepte 1) So, I have a pair of dansko that seem to be broken in wrong? I guess, like they make my feet super probated. 
Is there any way to save them?
[dk0b6u3] (score 2, diepte 1) I LOVE myBrooks Adrenaline GTS 17.  They are the best fitting sneakersnive ever had in my life.
[dk0etvc] (score 2, diepte 1) I did like Klogs for a while too. Like Danskos, but not rock hard.
[dk0hmvf] (score 2, diepte 0) I swear by Klogs in the style Naples. They are like walking on clouds. You don't have to "wear them in" at all. They have amazing arch and heel support. I have never had sore feet at work and I work 12 hour shifts in sets of four. I love that I can wipe them off as well.
[dk69ijv] (score 2, diepte 1) Love my boosts for casual, but any fluid on those things will be on/in them forever. Plus, if you've ever worn them after a rain, you'll know that fluid you're walking on is getting quickly absorbed through the sole.
[dk0lczj] (score 2, diepte 0) I over pronate, so I look for a shoe with good stability. My all time favorite shoe was the Brooks adrenaline gts11. I wore those for 5 years. And if it wasn't for them looking kind of gross and worn out, I'd still wear them. I tried New balance 990s v4, which feel amazing at first, but found them to lack cushioning which caused my feet to hurt by the end of the day. The shoe that I've been wearing for the past couple of years are a pair of Nike structures. I have both the structure 17 and 20. both provide stability and are well cushioned. I agree compression socks make a huge difference as well. Not a huge clog fan, as they are too stiff and I've rolled my ankle a few times wearing them.
[dkpat20] (score 2, diepte 1) I'm in desperate need for shoes for my job.  
 
I was looking at the Brooks adrenaline gts11. Is the mesh an issue? I feel like if I got any fluids on them then it would seep right through. Or are there non-mesh ones? Still recommend?
[dkps0c1] (score 2, diepte 2) Here is a cautionary tale. After I retired my brooks adrenaline gts11, I got a pair of the gts14 on eBay. They did not compare, but since they were my only shoes other than a pair of clogs, I wore them. One day I was transferring a patient from the bed to a bedside commode. She was having loose stools with urgency. Luckily the transfer was quick, but as I was exiting the room I had notice that stool had got on the mesh of my shoe, then I could feel it slowly seeping down into my sock. I tossed the shoes and was wearing my clogs until I found a replacement. 

So yes, mesh is an issue, the Nike structures that I wear to work have a tighter knit synthetic upper, but I am just super careful when dealing with bodily fluids, but we all know we cannot control where things end up sometimes.

I would imagine you could find a good athletic shoe with a gortex finish that would add to protecting your feet from the nasties.
[dk2fbdy] (score 1, diepte 1) Shoe twins! 

I get the sport insoles from Finish Line. They're $25, but they have a year warranty on them. Save your receipt, trade 'em in q3-6months.
[dk0b8d0] (score 1, diepte 2) Exactly what I have!!!
[dk0hajl] (score 1, diepte 2) Same, love these with compression socks. My feet haven't been tired since I discovered this combo!
[dk0arv9] (score 1, diepte 0) I only do Skechers. The ones with the memory foam. They've seen me through many 12 hour shifts.
[dkpa4n4] (score 1, diepte 1) What do you wear?
[dk0gru4] (score 1, diepte 0) I swear by my Alegria shoes. You can but replacement soles fit them for like 30 dollars.
[dk2o5u7] (score 1, diepte 1) I tried so hard to like mine, but my feet hate them. =(
[dk0jx74] (score 1, diepte 0) I like Finns.  Dansko has a very hard bottom and are not flexible.
[dkpvfmz] (score 1, diepte 3) Moral of this story: Don't buy mesh shoes to work in.  
 
Got it. 
 
 :-(  
 
What was your replacement?  
 
I had a pair of New Balance that I was wearing. They were okay, except for the fact that they caused blisters. The second pair of New balance. Also okay (no blisters) but they have no real support so they're fine for going to store but not to work in for 12 hours. 
 
I just don't know what to buy.
[dkq09so] (score 1, diepte 4) I am wearing the Nike Structure 20 now, before that it was the structure 18. They are pretty comfortable with good support. Which new balances did you have? I had a pair of the 990 v4, which felt like a solid shoe with good support, but the lack of cushioning killed my feet towards the end of the day.
[dk0n7tv] (score 1, diepte 0) If you want a sneaker type shoe...look at the Adidas Ultraboost or Pureboost. The LIGHTEST shoe I've ever worn, and the arch support is amazing.
[dk0ycgi] (score 1, diepte 0) Nike Air Monarch. You never know when you need to run to (or from) a patient.
[dk191go] (score 1, diepte 0) Asics Nimbus work for me, great fit, lots of stability and cushioning, they cup the heel really well which I like compared to a lot of other sneakers I own/have owned.
[dk2likr] (score 1, diepte 0) Best shoes I've ever worn for work were my Saucony Jazz, unfortunately, they've discontinued that line. Currently wearing Reebok Zagteck, the one with the squiggly sole. I stand by wearing running shoes, more cushion and ankle stabilization. As a male, I just feel more comfortable in sneakers.
[dk3wv48] (score 1, diepte 0) [MBT](http://www.mbt.com/en-sg/homepage). I wear these exclusively. I own five pair.
[dk41kbj] (score 1, diepte 0) not so much as you’d think. I actually haven’t gotten any fluids besides water on them surprisingly
[do1pfoq] (score 1, diepte 0) Nothing shorter than a 4inch heel.. [for men](https://www.stethoexpert.com/best-nursing-shoes/).

I just wear nikes. It's truly whatever is most comfortable for you.
[do1pfqj] (score 1, diepte 1) 4 inches ≈ 10 cm

^metric ^units ^bot ^| ^[feedback](https://www.reddit.com/r/metric_units/comments/73edn2/constructive_feedback_thread/) ^| ^[source](https://github.com/cannawen/metric_units_reddit_bot) ^| ^[hacktoberfest](https://www.reddit.com/r/metric_units/comments/73ef7e/contribute_to_metric_units/) ^| ^[block](https://www.reddit.com/message/compose?to=metric_units&subject=stop&message=If%20you%20would%20like%20to%20stop%20seeing%20this%20bot%27s%20comments%2C%20please%20send%20this%20private%20message%20with%20the%20subject%20%27stop%27.%20If%20you%20are%20a%20moderator%2C%20please%20go%20to%20https%3A%2F%2Fwww.reddit.com%2Fr%2Fnursing%2Fabout%2Fbanned%2F) ^| ^v0.11.8

=== THREAD 7wdbk3 ===
SUBREDDIT: r/pharmacy
DATUM: 2018-02-09  SCORE: 19  REACTIES: 41
TITEL: Best shoes and post work treatments for retail pharmacists
POST (source_id=post):
Hello! 

I was wondering what shoes and post-work treatments everyone recommends for retail pharmacists? 

I'm currently on my retail rotation and I'm starting to feel the toll on my feet and back. 

Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dtzjxpx] (score 39, diepte 0) https://media1.tenor.com/images/b33018db899589ece227716673f4ffc0/tenor.gif?itemid=4849082
[dtzjv2t] (score 30, diepte 0) Compression socks were a game changer for me
[du0f4dw] (score 22, diepte 0) Step 1: Request a chair and a 30 minute meal break.

Step 2: Get fired and replaced by a fresh new grad.

Step 3: Spend your days of unemployment face down in bed in a pool of despair.

Step 4: Happy feet :)
[dtzhp6e] (score 12, diepte 0) Danskos are pretty great
[dtzevmi] (score 10, diepte 0) My grandfather has been a pharmacist for over 60 yrs and I’m following his footsteps, no pun intended. A few things he recommended were: compression socks and gel inserts for work, the occasional foot soak with Epson salt after work for the long days, but before each shift, take 5 g. of beet root crystallized powder and mix with water. More free circulating nitric oxide helps to maintain circulation, especially in the extremities (like feet and toes). 

I’ve noticed doing these three things has helped me personally since I too work some long hours in the pharmacy. The compression socks and gel soles I got at my pharmacy for a nice employee discount, and the beet root powder I order off Amazon. 

Hope this helps.
[dtzh0nl] (score 7, diepte 0) I use new balance shoes because I have bad ankles and plantar fasciitis and their wide sizes and solid construction help with foot issues.  And make sure you buy new shoes every few months.  If it gets bad I'll take ibuprofen and ice them after work.
[du06obz] (score 7, diepte 0) Custom shoe orthotics did the trick for me.  $325, but my insurance covered and cost me $60.  When I work my 12 hour shifts, I bring 2 sets of shoes and swap at hour 6.  A little trick I learned from the podiatrist.  Our brains and our fast moving feet are our money makers, gotta take care of both!
[du0lfog] (score 5, diepte 1) Depressingly realistic. Thanks for the laughs
[dtzjwrr] (score 4, diepte 0) I wore sketchers go walks through all of my rotations and just bought a new pair for my full time floater position. My feet never hurt when I get home. Just worked 13 hours yesterday and my feet are great today.
[dtzujp5] (score 4, diepte 0) So I've tried inserts and all different kinds of tennis shoes, by far the best combination I've found to work those 12-14 hour days is compression socks and danskos. Don't get me wrong, you're still going to "feel" your day but my legs are far less achey and fatigued. I wear procompression socks (20-30 mmhg) and I absolutely love them. Plus...they come in fun colors so that always helps too.
[du0qjsl] (score 4, diepte 2) Oooo where are you working to get a meal break? I sometimes don't even pee for 12 hours!
[du0qwk7] (score 4, diepte 3) Walmart. We have a bathroom inside the pharmacy too so we can sneak a quick leak if needed, although we usually don't really have time anyway. When there's only one pharmacist for the day, we close for lunch.
[dtzmu5o] (score 3, diepte 2) I’m on my mobile, but I use the Human^N beet root powder. It tastes great, comes with a scooper, and seems to give me great energy when taken as directed each afternoon (1-2pm). 

P.s. all that available nitric oxide has given me a noticeable effect in the bedroom too 😏. Hope that’s not TMI Ha!
[dtzobm0] (score 3, diepte 0) A little different than requested, but I got A=Line insoles. They're extremely comfortable and let you adapt your current shoes. Only downside is they are thicker than some others, and will require extra room.

If you go to an authorized reseller, they have this device they'll use to measure if your knees align properly to your ankles, and ajust the insoles to help.

[ALINE](https://aline.com)
[du145n8] (score 3, diepte 2) >>stool requires a doctor’s note.

Ah yes, the highest paid person in the building can’t be seen sitting on the job, how foolish and sloth they’d appear if they sat down.
[du1tzkj] (score 3, diepte 3) Honestly I wouldn't use it anyway, have to move around too much and it gets in the way for everyone
[dtzi3ej] (score 2, diepte 1) do you have an link to which beet root product you use? I tried many beet root products, none have seemed to do anything for me...
[du047ic] (score 2, diepte 1 OP) This is great. Do you recommend any particular inserts?
[du093xx] (score 2, diepte 1) As true as this is, I've known several pharmacists in an AA program so please be careful, folks....
[dtzmkm4] (score 2, diepte 0) I have tailors bunionette's, anyone recommend a good sleeve, protector for this? I've been alternating my footwear each day, rotating between Doc Marten's, sketchers wides and a pair of slippers on Helly Hanson's. All have gel inserts, and moleskin inside.
[dtztby1] (score 2, diepte 0) new balance running shoes work great for me!
[du32es9] (score 2, diepte 1) yep, that also helped me.

but they have to be replaced every so often especially if you're using them regularly like i am.  i've noticed my feet started to hurt again after a 1.5 year regular use of my orthotics cause they've pretty much gone flat.
[du09nax] (score 2, diepte 0) https://www.adidas.com/us/ultraboost-uncaged-shoes/BB4486.html
[du0pfxo] (score 2, diepte 1) We get the meal break already, but the stool requires a doctor's note
[du1mr54] (score 2, diepte 3) You're paid enough to afford a catheter Dammit!
[du3282z] (score 2, diepte 5) it's stupid as hell cause cashiers in europe pretty much all get a chair.  cause their employers recognize that standing for 30+ hours a week is retarded as fuck and can't be good for you long term.

but yea, you hit it on the head.  gotta keep up appearances.  the guy/gal that makes 6 figures can't look lazy.  well, you know what, i don't care.  i sit on a stool as much as i can at work.  like today.  i work 14 hours.  i am NOT standing for all of that especially if it's not busy enough to be wandering around the dispensary all day.
[du0vcud] (score 2, diepte 1) Step 5: Profi- Wait.
[du0h4m3] (score 2, diepte 0) https://i.imgur.com/O8eTVCI.mp4
[du0klqb] (score 1, diepte 2) I found no difference between my generic inserts from the three letters to the name brand. Gel Soles FOR SURE tho, but everyone has some variation to their feet, so it never hurts to buy one, try it, then return it if they don’t work. I’ve had to do this buy-return strategy till I found what works best for me.
[du07v81] (score 1, diepte 0) Just a tech here (So I've got that time-on-feet thing..)

But spend some good money on good work footwear, I wear work boots that were rather expensive (redwings) paired with runners insoles from amazon for support.

Feet don't ache like they used to back when I wore shoes.
[du3yi5g] (score 1, diepte 4) Oooo I forgot Walmart has lunch and a bathroom! Very nice haha!
[du3yl6x] (score 1, diepte 4) Don't say that too loudly hahahaha! You might give them ideas!
[du1w5mj] (score 1, diepte 4) I agree, but its the fact that it isn’t even an option that bothers me. I’d be okay if it was discouraged, but it’s a chair. It seems absurd.
[du0f4fa] (score 1, diepte 0) Gel inserts are all you need
[du1l727] (score 1, diepte 1) what is this magical contraption and where do I get one

Update: it's literally called wearable chair (who would've guessed)..and this particular design goes for $890 on [ebay](https://www.google.com/search?q=wearable+chair&rlz=1C1CHBD_enUS773US773&source=lnms&tbm=shop&sa=X&ved=0ahUKEwiggNjT-5vZAhUN0FMKHZNVDAgQ_AUICigB&biw=1681&bih=792#spd=0).
[du0ou79] (score 1, diepte 0) * anti-fatigue standing mats

* compression socks

* custom orthotics

* calf stretches
[du47w4l] (score 1, diepte 0) Dansko
[du0ksw6] (score -1, diepte 0) These are a bit expensive but when you put them on and compare them to what you are wearing now you'll buy a second pair because you'll get worried that they will be discontinued when you go to buy another pair in 3-4 years. I'm not kidding. [Clarks Unstructured. ](http://www.clarksusa.com/us/mens-collections/mens-wide-width/un-seal-black-leather/p/26085031)Bookmark this comment and feed me karma in a week or two when you love them.
[dtzmtj3] (score -3, diepte 0) I use a foam roller type thing to roll my feet out after work. And gel inserts in my shoes too. 

I have my staff pharmacist shit for bringing a stool to work, and now I can’t ever use it or I’ll look like a hypocritical ass.
[du0ti5d] (score -3, diepte 1) I want my Karma... I'm not kidding... Give me my first gold bc this comment is going to fix your foot problem until you jump for joy after you realize your feet don't hurt anymore. I'm extremely confident with this suggestion. I want my karma... [2 Gold Karma] (https://www.youtube.com/watch?v=FsxJfcFVnpo)
[du0tsxw] (score -5, diepte 2) I'll even accept Karma and Reddit Gold from others that aren't necessarily the OP. I realize that there are a lot of semi-good contributions that pretty much amount to 'use an insole.' No one is giving any real specifics, let alone a direct link to the magic that will take your mind away from the day to day and let you figure out a better way to fake your death and cheat your student loans. I'm a pharmacist and I understand your pain. I'm here for you but I refuse to buy Reddit Gold for myself purely on principal. Buy the shoes, try them out for a week or two and then buy me excessive amounts of Reddit Gold. Take me seriously when I post anything else on this sub. Love BGD

