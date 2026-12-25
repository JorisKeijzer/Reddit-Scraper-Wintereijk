# Label-batch batch_0360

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
Schrijf het resultaat naar `batch_0360.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 12oac6x, 1gnh38t, 1fcuv7q, 1ikh89c, 1len9bu, wfrekj).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 12oac6x ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2023-04-16  SCORE: 7  REACTIES: 34
TITEL: Non slip recommendations for line cooks to help with foot pain?
POST (source_id=post):
My boyfriend’s shoes are awful for his feet. He has flat feet too so he definitely needs something with support. His current shoes are one of the standard ones from Walmart and probably were fine at some point, but now they are ancient and inadequate.

He’s been pretty stubborn about this over the past year. He says of course his feet hurt, he’s often on them 14 hours consecutively and hell yeah I agree he’ll have foot pain regardless. But I can see how bad it is for him and after a weekend of work he literally can barely walk in the morning and hobbles around in what must be severe pain. Sometimes there’s bruising on the bottoms of his feet which concerns me. I think it’s important that he try to take care of his feet so he can be more comfortable and have less long term damage.

I’m going to buy him some quality shoes. I’m a server, so I know good serving shoes, but obviously the kitchen environment is different. Any recs?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jghitio] (score 9, diepte 0) Also get him Insoles. Doc scholls has been taking care of my feet for years.
[jghjyg7] (score 5, diepte 0) they're expensive, but a small canadian company called mephisto makes shoes for people with foot problems and back pain, including some non slip ones for professionals like chefs, surgeons and nurses who stand all day. 

i personally like a fully enclosed shoe like the mobils line but i know lots of chefs who love these. 

[https://mephistocanada.com/collections/men/products/zaverio-fit](https://mephistocanada.com/collections/men/products/zaverio-fit)

again, expensive but they are ruggedly made with high quality materials. not just paying for a brand name.
[jgij8x9] (score 4, diepte 1) I been using the profi-birki. Tread doesn’t last long for heavier people like me, but it’s definitely better than I was getting.

Hardest part is getting sized.
[jghicmd] (score 3, diepte 0) Birkenstock Boston supergrip. Expensive but worth every penny
[jghjm3n] (score 3, diepte 1 OP) Thanks! I don’t mind investing in expensive shoes at all. They’ll get worn more than any of his other shoes and quality of life improvements are worth a lot.
[jghjsw1] (score 3, diepte 1 OP) Good idea! I wish I could take him to a podiatrist and get custom insoles. One can only dream.
[jgjvq2z] (score 3, diepte 0) New Balance makes kitchen shoes. I highly recommend them.
[jgkltlj] (score 3, diepte 0) New balance non slips been treating me well after Yeats of shit shoes
[jgiquo5] (score 2, diepte 2) They are beyond worth it. I have both the the profi clogs and the super grip Boston’s. Prefer the bostons, but both will do well and have the cork bottom or insert for comfort/support.
[jghrdmz] (score 2, diepte 2) One of the many benefits of being part of a union is that they negotiate the shit out of our health insurance benefits, and they include free monthly chiropractic adjustments and custom orthotics every year. When I found out I didn't even have to pay a copay to the podiatrist for my insoles, I was so mad it had taken me that long to go see one. I've been telling all my coworkers to go get a pair ever since, like the nerdiest peer pressure possible. 

I don't know what his health insurance situation is like – for as much wear and tear we put on our bodies, the insurance in the industry is often really shitty – but I would really recommend seeing a podiatrist and figuring out if he can swing the cost for custom orthotics. They're much sturdier and last longer than the ones you purchase in a store, and the comfort difference is honestly unbelievable. Especially if he has flat feet! I don't know how realistic it is, if he won't even buy decent shoes, but it's really worth it. I've been in the industry for 14 years, I've worn every possible kitchen shoe with a million different inserts in a search for something that won't leave me hobbling by the end of a 14 hour day – shoes for crews, crocs, rockports, danskos, new balance, doc martens – but the custom orthotics made the biggest immediate difference.
[jgi8yg2] (score 2, diepte 0) I’ve been wearing Sika for years. They are life changing for anyone on their feet all day.  I buy them online, each pair lasts me about 3 years.
[jgie0gx] (score 2, diepte 0) I can not recommend crocs enough.  They have wide toe boxes and no heel drop which is great for people with foot pain.  They don't offer much arch support which might be a deal breaker here.  Blundstones (or similar) with insoles might be a good choice if he doesn't have wide feet.

Check out Knees Over Toes and Squat University for exercises and tips on strengthening foot muscles.  This is by far the best and cheapest way to deal with foot problems.  So much can be done to prevent foot pain by strengthening the supportive muscles in the foot.  There's actually a lot of literature on fixing flat footedness with physical therapy.  It has really turned my life around.  I lived for a decade with really intense tendinitis and arthritis and now I only have a few flare ups a year when I get lax about stretching and doing the exercises.
[jgmaiv7] (score 2, diepte 0) I’m flat footed and slip on slip resistant docs with an insert is money after the break in of course
[jgmguq6] (score 2, diepte 0) Also look at getting him a shiatsu foot massager for home. One you can stick your feet into. It’s honestly so nice after a long shift to use the foot massager
[jgijnel] (score 1, diepte 2) Profi birk are rubber trash made in china, gotta get the German leather ones
[jgili1x] (score 1, diepte 3) I believe it.

Unfortunately, my kitchen requires black shoes, closed toe and no open back.
[jgiqep1] (score 1, diepte 4) Check out the Birkenstock QO 400 slip on! These are my new favorites. They don’t look like clogs, closer to a Vans slip on, waterproof, closed back & EU CE non slip sole
[jgiqxzu] (score 1, diepte 5) $160. Ow. Lol But thank you. I’ll make that the next pair once my Profi’s are twisting my ankle.
[jgivht7] (score 1, diepte 6) I pick up an open box pair for $100 including shipping on EBay.
[jghk7yl] (score 1, diepte 1 OP) Ooo! Thanks!
[jghl7x8] (score 1, diepte 0) Dankso clogs changed my life.
[jghntdp] (score 1, diepte 1 OP) Thanks!
[jghpdk6] (score 1, diepte 0) If he refuses to get new better shoes, then you can get him some insoles. I have 2 different insoles in my daily-wear boots. And my boots just feel weird without them. 

As for the boots I wear, I went with some construction boots.
[jghu15k] (score 1, diepte 0) I have been out of the game for a minute (about to head back in) but [KLOGS](https://klogsfootwear.com) changed my life. They take a bit of adjustment and you might get a case of shin splints in the first couple of days, but after that, it’s like walking on a cloud. 12 hour opening team shifts were nothing. I always did the Walmart shoes, too. I was broke and our company required shoes with laces. As soon as they did away with that, one coworker ordered KLOGS. Soon after, we ALL followed.

After a little reading, I think I am going with the Crocs On the Clock model this time. Similar idea, but less than $50. Maybe 2x the cost of the cheapest Walmart model and leaps and bounds better.
[jgj2qkj] (score 1, diepte 1 OP) These look exactly what he would like
[jgj32n6] (score 1, diepte 1 OP) Are they pretty wide?
[jglw1n9] (score 1, diepte 2) I think they are average.
[jgmbpib] (score 1, diepte 1 OP) I don’t know if he’d make it through the break in phase tbh! He’ll wear them at first bc I gave them to him but if they cause him more pain instead of less he’s gonna be like hell naw my other shoes are already broke in.
[jgmd7el] (score 1, diepte 2) Understandable. I also use the crocs kitchen shoe not the traditional but the kitchen clog they make. Before that Klogs brand clogs we’re my favorite. Both worked for me I just switched to the docs because I can’t move fast in them if I needed to.
[jgmdccd] (score 1, diepte 3 OP) Thanks! I had been considering the crocs a bit. I’ll look into them.
[jgmmgzv] (score 1, diepte 1 OP) Maybe for his birthday!

=== THREAD 1gnh38t ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-11-09  SCORE: 2  REACTIES: 34
TITEL: What none slip shoes do you like ?
POST (source_id=post):
I work as a lunch server at a local school , I got none slip shoes from Walmart in August when I started working there and they are already falling apart inside . 
We were told we had special non slip floor and to just wear any closed toe shoes . So since they are falling apart I wore my regular shoes last week and I kept slipping 😹😹
Are there any decent quality none slip shoes that don’t hurt really bad . 
I wish they let me use crocs but my manger said it’s not allowed ?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lwajlop] (score 9, diepte 0) I like Sketchers non-slip food service sneakers.  They are comfortable and last a pretty decent while.  They all eventually start to wear at some point, but the Sketchers last noticeably longer than cheaper ones like the Walmart kind for instance.

  
Everyone seems different, some like clogs or Crocs, some like sneakers, etc.  I've personally tried the Bistro Crocs and I hated them, they hurt my ankles and achilles area really bad, to the point where I would be limping when I got home at night.

  
I move around a lot in the kitchen and back areas during the work day, so I definitely prefer sneakers as they seem much better suited for constant walking and movement throughout the day.

  
Also important to get yourself a good set of insoles.  I'm a bigger guy, so I like the heavy duty all day support kind.
[lwam8yr] (score 6, diepte 0) Hoka Bondi non slips!  They are the most comfortable non slip I’ve had.
[lwamuqg] (score 6, diepte 0) I have a pair of Keen shoes that have working fantastic for me
[lwaqqbu] (score 5, diepte 1) I love my Hokas… and so do 3 of my other coworkers that asked me what kind of shoe I was wearing. Not the snazziest looking things but my god are they comfy.
[lwagihq] (score 3, diepte 0) https://www.birkenstock.com/us/super-birki-polyurethane/superbirki-core-polyurethane-0-pu-u_3866.html?dwvar_superbirki-core-polyurethane-0-pu-u__3866_width=N&dwvar_superbirki-core-polyurethane-0-pu-u__3866_size=270&gad_source=1&gclid=Cj0KCQiArby5BhCDARIsAIJvjIQVNDV9bh4ChVoEpVx5OZM4iTsi1NNZ4_TGfr-V35FjdktolV6FyOQaAnrTEALw_wcB
[lwahfhf] (score 3, diepte 0) I like new balance. Comfy and last a long time
[lwaj6hu] (score 3, diepte 0) I usually buy Shoes for Crews rubber clogs. Like 50 bucks and they last a decent amount of time.
[lwah1r4] (score 2, diepte 0) If I could buy none-slip shoes, that would be amazing! All I can find around here are non slip and they are only marginally ok in the kitchen. s/
[lwaltbg] (score 2, diepte 1) This is my answer. The Mid626v2 size 13 6E is the most comfortable shoe I've found.
[lwalzzz] (score 2, diepte 2) Yeah they're the only 14 6e shoe I can find. So my options are not expansive
[lwahq6x] (score 2, diepte 0) Merrells are my one and only’s.
[lwaiqr1] (score 2, diepte 0) They have closed toe kitchen Crocs. Ugly as hell but quite comfy
[lwaticb] (score 2, diepte 1 OP) Oh I didn’t know they had those :o I just had my regular crocs one day and my manger said no 😭
[lwattvi] (score 2, diepte 1 OP) I actually got some Inserts last week ! They been good . It’s more the shoe falling apart. 
I’m also in the kitchen long hours prepping and serving then cleaning 😂I walk like a 98 year old when I’m home 🤣
[lwatyc4] (score 2, diepte 2) They are so ugly but so comfy.  I’ve been in a kitchen for 30 years and I’ve tried every shoe, these are the best.
[lwaoxjv] (score 2, diepte 0) The all rubber non slips from Walmart are the fuckin best.
[lwbx366] (score 2, diepte 0) Absolutely don’t buy the cheap arse brands like you find at Walmart or Shoes for Crews. Sketchers ands Sears were my go to back in my kitchen daze.

Terry Pratchett hit the nail on the head
https://terrypratchett.com/explore-discworld/sam-vimes-boots-theory-of-socio-economic-unfairness/
[lwsxtkm] (score 1, diepte 2) They have nonslip soles too, specifically for kitchens. 


I think they call them bistros
[lwb09ct] (score 1, diepte 1) They hold together pretty well until you splash degreaser on them while scrubbing the floors
[lwalwje] (score 1, diepte 0) Look at SRMax.com.  I've been buying my non-slip kitchen shoes from there for years.
[lwayr8n] (score 1, diepte 1) They're remarkably long-lasting. The shoe gets frumpy but the sole is still solid.
[lwe09kl] (score 1, diepte 2) 4 months is long lasting for a $200 shoe?  The $40 pair lasts 6 months
Not nearly as comfortable but that’s what insoles are for
[lwamtnk] (score 1, diepte 0) Birki Boston non slips with heel strap.
[lwb9nj3] (score 1, diepte 1) I like Keen but their shoes always crap out on me after a year or so. Currently searching for an alternative, which I hate but if I'm gonna drop $120+ on shoes, I'll need them to last longer.
[lwf4qyx] (score 1, diepte 2) $120 is a lot and I agree, I wish paying that much that they should last longer.  But I've found that around 1 year seems pretty standard for the limit until a shoe really starts to show it's wear, of all the types I've tried.

  
Kitchens can be a rough place for shoes especially.  Lots of walking, getting bleach and chemicals, hot and cold water, oil, food, sauces, etc. on them from time to time.  I've come to terms that even paying $100+ for a good pair, they very likely will need to be replaced within a year or so.
[lwange6] (score 1, diepte 0) Dansko is my preference.
[lwapg3p] (score 1, diepte 0) i have a pair of those foam dansko clogs. lots of padding for being on my feet all day, lightweight, wipe clean pretty easily
[lwaqkmb] (score 1, diepte 0) I just got a pair of (these)[https://www.skechers.com/work-relaxed-fit-sudler---colobus-sr/108012_BLK.html?campaigntype=shopping&src=paidmedia&gad_source=1] and put (these)[https://a.co/d/gFFPvW3] in them. They're great.
[lwb3p0y] (score 1, diepte 0) I've been in kitchens 25 years and used to swear by Birkenstocks, then sketchers and now I'm on a New Balance kick. I love mine and they last longer than sketchers.
[lwb7pfz] (score 1, diepte 0) I just went to marks work warehouse on Thursday , got some good kitchen shoes for 80 bucks. I used yo do the Walmart shoes but they usually only last a few months then start falling apart.

Spend abit extra and get something nice,  and get gel insoles.
[lwbhcfd] (score 1, diepte 0) Bistro Crocs, I've cooked for nearly 25 years and the last 15 I've worn nothing else. Last for ages, non-slip and non-marking so you can walk on a mopped floor without leaving footprints and not fall over.. Got them for 35 quid and they last for years, they do all sorts of funky styles printed on them so you can get something that you really like. 

You can get 420 Edition ones with Cannabis leaves on [https://www.ebay.co.uk/itm/294262038510](https://www.ebay.co.uk/itm/294262038510)
[lwbpxea] (score 1, diepte 0) Birkenstock clogs are the best imo
[lwbqhak] (score 1, diepte 0) Based one username, if you’re wearing women’s shoes, I LOVE my Dansko clogs. They’re expensive, but absolutely worth it. My current pair are a year old and barely showing tread wear.
[lwco8cd] (score 1, diepte 0) I have a pair of Nikes that are basically non slip. Lightweight and comfortable

=== THREAD 1fcuv7q ===
SUBREDDIT: r/Chefit
DATUM: 2024-09-09  SCORE: 0  REACTIES: 34
TITEL: How to stop your feet from hurting 
POST (source_id=post):
I'm currently in culinary school and my hope is to become a cheff but everytime I'm in the kitchen my feet start to really hurt after afew hours and I don't know how to fix that.
Can anyone tell me how I can help this.
For some context I am a bit overweight so I think maybe if I lose some weight then I it will be less stress on my feet but anything other advice would be helpful.
Thank you in advance.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lmb5ihm] (score 9, diepte 0) Compression sleeves and Birks
[lmb11cj] (score 8, diepte 0) Get the most comfortable shoes you can find and put really cushy gel or memory foam insoles in them.
[lmb1m1v] (score 8, diepte 0) Watch your posture and don’t lock your knees. Yoga is great for correcting poor posture and will help with foot/knee/back pain. The key is finding an instructor who will go around the class and correct posture when needed. You don’t want a hippy dippy relaxation class. It will also help with weight loss and any form of exercise will typically help your sleep cycle, too.
[lmb4dvo] (score 6, diepte 0) I am a bit overweight and also a chef. After 12 hours in a kitchen, you'll feel like you'll never want to walk again, but force yourself through 2 weeks of that and your feet will feel as fresh after a full day as they do when you first arrive at work. 

Though I do now have tendonitis in both feet so they hurt pretty much consistently, even if I'm lying down.
[lmct8ed] (score 6, diepte 0) You get used to it. Pain in general lol.
[lmbbsd1] (score 5, diepte 0) 1st good shoes. You can also bring a second pair. Just putting a different pair on once they start hurting helps a lot. 2nd is just time. They quit hurting after a while. That’s my super power now. I can just stand for 12 hours.
[lmb1no4] (score 3, diepte 1 OP) I am definitely planning on getting comfey shoes, but right now, we have to wear these specific shoes that have steal toes. But I'll definitely put memory foam in them. That's a really good idea. Thanks
[lmcufs2] (score 3, diepte 2) It depends on how much room is in your shoes
[lmb1v4u] (score 3, diepte 1 OP) That's a good idea. I never thought of yoga. Thank you
[lmcw4j7] (score 3, diepte 2) Check out the Yoga with Adriene YouTube channel.
[lmb9rcm] (score 3, diepte 2) It does get better. You'll find also when you take a holiday, the first couple of days back will take a toll on the feet, but you'll recover more quickly. 

One thing I would actively avoid if you like being able to walk like a human being, kneeling on the floor in a walk in freezer while you do stock takes. Get a mat, a chair, a stool, anything. Or you'll fuck up your knees long term.
[lmd0rc1] (score 3, diepte 0) lose the weight. this job is way easier if you can actually walk
[lmcdjb9] (score 2, diepte 1) Do you take out the old soles, and put the new ones in it? Or do you just put the new ones in on top of the original?
[lmemr1x] (score 2, diepte 2) Yoga will improve your core a LOT. 
If you improve your core, you improve yiur posture.
If you improve your posture, you'll improve your standing positions.

Do try to work on weight too. You have to carry them extra pounds on your feet. To get an idea, pick up a 25 lb bag of rice and walk around with it for long as you can. Then, set it down. Feel the difference.  If yiu need to lose 25 lbs, it's the same exact thing. Just use that for motivation to cut out sugars, extra carbs etc. Try your best, it can only help.

And yes, good shoes. 

Hang in there!
[lmb8ewd] (score 2, diepte 1 OP) Thank you. Just knowing that it will get better is extremely reassuring
[lmbucui] (score 2, diepte 0) Wear two pairs of socks. One pair of compression socks, then a pair of those cushioned socks runners wear.
[lmc7fn8] (score 2, diepte 0) These insoles changed my life

https://a.co/d/25EEAPd
[lmc9unp] (score 2, diepte 0) If I stand too long I start to hurt, move around don't just sit flat footed. I'm usually dancing in my kitchen.
[lmcjjpi] (score 2, diepte 0) I got used to it, I also don't wear cheap shoes. Birks and hokas work well for me, Crocs and cheaper varieties don't
[lmcophn] (score 2, diepte 0) Insoles for sure. I also slip into slippers immediately when I get home
[lmcvpid] (score 2, diepte 0) How long are you already doing? My constant pain got away after about a month in the the kitchen. It was just my muscles that had to get used to it
[lmcxt9h] (score 2, diepte 0) Shoe inserts and compression socks
[lmd3dd1] (score 2, diepte 0) Good shoes. Birkenstocks and Red Wings work for me. YMMV. Don't be afraid to spend money here.

Also: Foot rollers, like the wooden massage things that you press you feet into. 

I've had friends who swore by the drug storer spa bath plastic things. Didn't do much for me.

Buy some good socks, something with a little wool, just enough to help wick. Plastic tends to stink.  Don't to wash well and dust with cornstarch every day.
[lmdo42f] (score 2, diepte 0) Shoes are the first start. I've tried so many shoes; danskos, Crocs, shoes for crews, Birkenstocks, etc. I switched to wide feet shoes, and found comfort and relief in Skechers. They were light, wide, and had the support and safety I needed in the kitchen. I'm not recommending Skechers by all means, it's what worked for me. I've gotten so many recommendations that people swear by and found my feet, legs and back were worse than before or not comfortable enough. So definitely shop around and find a pair that works for you. And make sure you're using anti fatigue safety mats at your work station.
[lmds7fw] (score 2, diepte 0) Not just good shoes. They need to be replaced regularly too. And how often will depend on the brand a lot, and how hard you wear them. 

I only wear Keens utility line. They last me about a year. 

Also, try not to just stand in one place. Even when you have to, shift your weight around. I had a bad habit of sinking into my left hip, and it gave me a lot of troubles. I shift weight, rolls my hips. Take the time to stretch every hour. Even for a minute or two.
[lme1o96] (score 2, diepte 0) As everyone else said, good shoes, good insoles, good posture. My other suggestion is to not sit down. Totally counterintuitive, I know, but if you have a break, stay on your feet. I’ve been giving newbies this warning for decades. They don’t listen, then when it’s time to get back on their feet, they’re in even more pain than they were before. Aside from that, it’s mostly about time. You will adjust to it eventually.
[lmedw3b] (score 2, diepte 0) I’ve been working in kitchens for almost 30 years. I can tell you that the most important thing in your knife bag is your health. Swim, ride a bike, do something low impact when you’re not working. Wear great shoes. Spend more than you think you should. Have your employer get rubber floor mats. Use them. Stretch before and after your shift. Learn some yoga poses that are good for your legs and back. Get yourself a posture brace and wear it. I’m 6’4” and I have yet to work in a kitchen designed for someone my height. Get a really good mattress and sleep. Sure, you’ll miss the nights out drinking with the crew, but you’re less likely to do the things that will give you longevity when you’re hung over. Eat a nice healthy meal before going to work. You won’t be as tempted to eat as much at work. Tasting is one thing, but I’m sure you’ve already figured out that we typically aren’t focused on making healthy food for our customers. We mount our sauces with butter to make them shine. We season everything. People come to our restaurants to splurge. Eating like that every day is not good for you. I put on 40 lbs right when I started working in kitchens, because I wasn’t as active as I was before, and I’ve only lost it and keep myself reasonably healthy because I put in the effort. I rode my bike to work when I could. I take my kids to the pool. I go hiking on my days off. Take some Advil when it hurts, but take the time to make your body strong and flexible.
[lmf6ox3] (score 2, diepte 0) I use Dansko clogs. I'm a fat chef, with a bad knee. They keep me going throughout service.
[lmfgdfr] (score 2, diepte 0) As stupid as it sounds, long neck socks helped me a lot with my legs hurting (help with the bloodflow). 

But apart from that, did you ever see a podiatrist? I have false-flatfoot ( my feet's arches flattens when walking). The medical soles cost a lot, but its well worth it.
[lmgbn5o] (score 2, diepte 0) * Shoe insoles for "working" or "construction" designed for you to stand all day

* compression socks
[lmh06st] (score 2, diepte 0) Arch support in both shoes and inserts. 
Mats on the floor. 
See a Podietrist. 

I almost left the industry due to crippling pain 10 years ago, then with the right shoes I can see myself doing this another 15
years.
[lmba0a9] (score 1, diepte 3 OP) I never thought of that. Thank you
[lmfhah2] (score 1, diepte 1) I was gonna say the same thing, shoes with lots of padding and just powering through
[lmcvcxw] (score 1, diepte 0) This
[lmk51lm] (score 1, diepte 1) This is so true.

A chef friend of main used to have excruciating pain after each shift. I bought him compression socks which helped a bit. He then proceeded to lose 30kg in  about 6months. The pain is practically gone and has a lot more energy.
[lnd5gv0] (score 1, diepte 2) It's a little counter intuitive, but working out on top of work actually makes it easier. It doesn't need to be anything crazy either. A good walk or jog is sometimes all ya need
[lnd6hax] (score 1, diepte 3) He did exactly that! And cozy time with the partner can also count. That’s how he claims to have lost the first 15kg.
[lmpjiyd] (score 1, diepte 0) Don't drink alcohol, it causes inflammation that will make your body hurt.
If you're chunky, lose weight.
Buy good shoes.
Compression socks.
Stretch your feet with reistance bands, do some basic exercises like standing on your tip toes and slowly coming back down to a normal stance.

I have done/am doing all of this myself. It's turned a lot of my issues around.

=== THREAD 1ikh89c ===
SUBREDDIT: r/Chefit
DATUM: 2025-02-08  SCORE: 6  REACTIES: 34
TITEL: Best Kitchen Footwear?
POST (source_id=post):
I've (30f) have been rocking the Crocs Bistro Literide for some time and my feet start killing after 6-8 hours. 
There is so many conflicting opinions from those I know. Some say Birks, Docs, Hoka, etc

What is, in your opinion the best kitchen shoes?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mbmdxfv] (score 7, diepte 0) Birks got that cork soul. Saved my body.

Get the 80 dollar ones with the low back.
[mbmmlfh] (score 5, diepte 0) Dansko 2.0 or Sanita. 

Make sure you get the right size and allow it to break in. I wear them as my everyday shoes outside of work and have been for the last 10 or so years
[mbmldlu] (score 4, diepte 0) Try not to wear shoes/boots with laces. 

If something goes wrong, the extra time spent trying to hurriedly undo laces might mean the difference between a first and third degree burn.

Ask me how I know 😿
[mbmdpb3] (score 2, diepte 0) Feet are all different. You have to experiment.
[mbmdrqf] (score 2, diepte 1 OP) Wish I had that kind of money to do that. :(
[mbs8v70] (score 2, diepte 3) I'm on my 10th pair of Birkenstock's they are not cheap but the only thing to wear for 15 hours back to back shifts.
[mbmenii] (score 2, diepte 0) I've tried so many different things and after years of looking have finally been happy with Blundstone boots. I got ones with chemical and heat resistant soles which has been awesome. Enclosed boot in case of a spill. Slip on and off easy. The get comfier every day, I swear.



So many people suggest Birks but I had a terrible time with them. Tried both the superbirkies and Bostons and both fell apart on me so fast despite the lofty price tag. Decided that clogs ain't it after a piece of charcoal from the hibachi roasted the top of my foot in the middle of service. I tried a Birkenstock boot instead and literally wore a hole through the bottom in a month. Neither the store nor corporate seemed to think this was an issue.
[mbmgwns] (score 2, diepte 3 OP) That's always tough for sure. Every foot is different and needs different support. I totally get that. 
I've done sketchers when I worked different jobs back in the day. The one i tried was good!
Shitty part is I live in a small town, so trying on is hard. 
The best I can do is buy, trying and send back if needed. 
I appreciate your input! I'll keep those on my list!
[mbmgk8o] (score 2, diepte 1 OP) That's what a lot say!!! I've come close, but then a few reviews always keep me questioning!
[mbmiw1a] (score 2, diepte 6) I really should be sponsored. Lol. They just really are that good though. This question comes up here a bunch, and I always have to shill for them. The pain and discomfort they've provided for me is my payment.
[mbmiyrx] (score 2, diepte 0) Birkenstocks “Super Birki’s”
[mbmv2ps] (score 2, diepte 0) Super Birkies been wearing them for 30 years.
[mbme0g6] (score 1, diepte 2) It’s just how it is. My feet are pretty flat. I wear Vans and Chucks. Put me in Danskos and I’ll die but they may be what _you_ need.
[mbmegis] (score 1, diepte 3 OP) Ah, fair enough. I'm definitely not flat footed. I wear boots/heels when I'm not working. 
Maybe I should have clarified that in my post then!! Thank you!
[mbmfhd3] (score 1, diepte 5 OP) Oh, of course not, but I'm just looking for opinions from people also in the industry to help. Spending $200+ on shoes for me is a purchase to put thought into.
I live in a remote area, so trying shoes on isn't much of an option here. 
The bistro crocs were only $80. No harm no foul there. 
I appreciate your input!
[mbmg0f9] (score 1, diepte 6) Welcome! Best I can say is Vans and Chucks work for me. They aren’t nonslip but that isn’t an issue in my kitchen.
[mbmm3ml] (score 1, diepte 6) $80 is a foul and harm to me. Are y'all hiring? 
I binged on the Birks once and they were great. Ordered the new replacement cork soles for them and they went to Goodwill. You never can tell.
[mbmg97m] (score 1, diepte 1 OP) Great. I'll keep those in mind in my search!
[mbpjgzr] (score 1, diepte 2) I’ll second Birks they are the best kitchen shoe I’ve ever owned and it’s not even close. You just have to make sure that they fit perfectly though. Otherwise they will fuck up your feet. Because the sole is very hard. The tend to run a little small too from what I found. I’m normally a 13 or 14. My Birki’s are 15s, and they fit perfect.
[mbmezm7] (score 1, diepte 1 OP) I've heard great things about Blundstones! They have been on my radar for sure! I'll continue to check those for sure. Thank you!
[mbmf129] (score 1, diepte 0) Crocs Bistro  
Weight and Comfortable 9/10   
Durability 7/10 (It would last a year before the outer bottom sole start to tear apart and flapping because the glue not strong enough. Been use that for past 5 years because lightweight and super comfy for long hours in kitchen. But  need to replace every year.

Super Birki  
Weight and Comfortable 7/10 (Need to break in the shoes for first 2 weeks until it molded to your feet, after that its quiet comfy)  
Durability 9/10 (Build quality its make to last but sacrificing a bit of comfortability and weight. Been using this for a year now no sign of tear on the outside. Based on many reviewers they are using super birki for years and still hold up.
[mbmft8u] (score 1, diepte 1 OP) Super interesting and thoughtful input. I really appreciate it! 
I loved the crocs bistro when I got them, but maybe not the right one for me now that I've worn them for a few months!
[mbmgah8] (score 1, diepte 2) Yup sometimes we got different shapes of feet and not suitable for certain shoes. Might consider Skechers as well they also have kitchen shoes. 

SKECHERS 108048 - WOMEN'S EVAA SR SLIP-ON CLOG. Would be better you check on their store and try em before you buy it based on your preference.
[mbmg29a] (score 1, diepte 1 OP) Quick check online and I'll continue to look into those! Never heard of them before. Great option. Thank you!
[mbmgf1j] (score 1, diepte 0) Hoka Bondi. Just pony up and pay the price. They have absolutely changed my life.
[mbmh06f] (score 1, diepte 2) Don't question it. I promise they're worth it. They also used to do a 30-day return, no questions asked. They might still do it thru their website. I'm about to be 42 and I run circles around the kids. I won't put anything else on my feet. My only regret is not finding them until a couple years ago.
[mbmhvka] (score 1, diepte 3 OP) Thank you! I'll hold you to it. They're on backorder but a good return policy is important to me, since I can't try anything in person because of where I live.
[mbmiadb] (score 1, diepte 4) Same for me. I tried. It's why I ordered my first pair from them a couple years back. You gotta make sure they fit right and are comfy. The best part is you really don't need to break them in at all either. There's one place here on Maui that I know that sells them, but they've never had my size in stock. So I just order direct from Hoka. I also have their slippers too. Or flip flops depending on where you are. Amazing footwear.
[mbmil24] (score 1, diepte 5 OP) Damn, are you sponsored? You should be if you aren't! 
Not having to break in a shoe, especially during service, would be awesome!
[mbof5xq] (score 1, diepte 0) They don't get mentioned much, but I have been wearing Klogs for a few years and have really liked them. I have tried the Klog Bistros and Zests and they are both good. They are rubber like Crocs and easy to clean but they are designed to have inserts which make them pretty comfortable. You can easily modify with your own inserts also. The Bistros have more of a heel lift if you like that 

The Hoka Bondi SR are also really comfortable, though expensive and probably don't usually last as long in a kitchen. I have a pair of these also that I usually use more on days I am walking around doing admin stuff instead of cooking.
[mbmt6h3] (score 0, diepte 0) Doc martins all leather uppers.... unless you like hot oil on them piggies every once in a blue moon.
[mbmv1zp] (score 0, diepte 0) they make crocs feel like concrete [everything else is trash](https://www.oofos.com/products/womens-oomg-canvas-low-shoe-black)
[mbmeztq] (score -1, diepte 4) Flat footed or not, it doesn’t matter. No internet strangers can tell you which shoes will be the best for your feet.
[mbmfivm] (score -1, diepte 0) Snibbs

=== THREAD 1len9bu ===
SUBREDDIT: r/Chefit
DATUM: 2025-06-18  SCORE: 0  REACTIES: 34
TITEL: Any good mushy shoes for long shifts in the kitchen?
POST (source_id=post):
Hi I work 10-12 hour days 6 days a week in the kitchen at an Italian restaurant my feet get so sore that I gotta stop what I’m doing to rub my feet. It hurts to walk and the pain gets severe I need the perfect mushy shoes that feel like crocs because crocs never hurt my feet anything like them?? Please help I go back to work on Friday

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[myhy1gy] (score 12, diepte 0) FYI. If your soreness is in the middle of your feet or arches, then your problem isnt lack of softness, its lack of arch support.

Get yourself kitchen shoes with arch support, such as danskos. Raising your heels slightly helps balance your weight onto the balls of your feet. If you get shin splints, this also helps with that.
[myhiw44] (score 6, diepte 0) They sell crocs for the kitchen maybe get those
[myit9s2] (score 5, diepte 1) And spend the $10 more for the Lite Ride version,
It's got a built-in Eva insole for more cushioning
[myhrm0a] (score 4, diepte 0) Hear me out… how about crocs?
[myhxuhj] (score 4, diepte 0) get the fifty buck kitchen crocs, made my foot pain go away
[myi4554] (score 4, diepte 0) Have you gone to a podiatrist? This sounds like plantar fasciatis. Mushy shoes are not the answer. Correct arch support and knowing the right shoes for your gait is.
[myj0bua] (score 3, diepte 1) I left the kitchens about 5 years ago but still have my Dansko’s. I’ve probably walked over 1000 miles in them since. Still going strong.
[myibre7] (score 3, diepte 0) I think the best type of shoe for each individual varies a lot depending on different factors.  We're all built a bit differently physically and what exact type of job you have in the kitchen makes a huge difference.

  
I started out with kitchen sneakers but still had some minor issues.  So I decided to try Clogs and Bistro crocs because they seemed to be so highly recommended across chef/kitchen subreddits.

  
They were absolutely not for me and made things much, much worse.  I work in a somewhat smaller kitchen with a small crew.  We have to multitask and perform lots of different roles throughout the day, so I'm constantly walking and moving around a lot, rushing around the kitchen and back of house.

  
I definitely don't think Crocs/Clogs are made for that type of work.  From what I could tell, they have little to no heel support.  I thought maybe I just needed to give them time to adjust or break them in, but after about 2 months I was literally limping by the end of my shifts and by the time I got home, I would basically collapse onto my chair because I could hardly walk anymore.

  
I assume if you work in a kitchen where you have more of a singular role on the line and are standing for long periods and not walking around much, clogs and crocs are probably pretty nice.  I still wear my bistro crocs at home sometimes when I'm lounging or not walking around much and they are fairly comfy for that.

  
I ended up switching back to kitchen sneakers and it was the best decision I ever made for myself personally.  I'm currently wearing Sketchers cessnock non-slip food service sneakers with Dr. Shoals heavy duty work insoles and I've found that to be the best combination for me personally.

  
My feet and back are feeling much better again overall, not perfect, but good enough.  So for me personally I'm sticking with the kitchen sneaker type shoes.

  
I would say the best option is to weigh some of these different factors and possibly talk to a professional about what type of shoe would be best.  Or if you are willing to spend the money, buy a couple different types of shoes and test them out for long enough doing some trial and error to see if they are right for you.

  
I wouldn't pick a shoe simply based off what other people recommend works for them, because it's not a guarantee it will work well for you.
[myhpu6x] (score 2, diepte 0) Keens utility
[myhx0ds] (score 2, diepte 1) But do those feel like crocs?
[myhryl7] (score 2, diepte 0) Hoka
[myo4l52] (score 2, diepte 0) Sketchers for crews , non slip , memory foam soles. 50 bucks. Just but them once a year. 
I switched from the Birkenstock Tokyo super non slip (about 250 bucks) and I didn't regret a thing. 

I even bought some for my kitchen crew. The guy from Nepal said it's like walking on clouds, he would know being from Nepal and all.
[myhkw4t] (score 1, diepte 1) They aren't perfect, but they are definitely my preference.
[myhugrr] (score 1, diepte 1) +1 for kitchen crocs. I used to spend over $100 and get the Birki clogs but somewhere along the line I feel like the quality went down and they don’t survive as long. And then I’d have to put the special insole in them too.

Crocs on the Clock are like $50ish and they are the first work shoe I’ve ever bought that are legitimately comfortable AF with the stock insoles and they last a good while too for the price.
[myib1qf] (score 1, diepte 2) Nope
[myi7qpn] (score 1, diepte 1) The fully cushion ones are incredible
[myhux42] (score 1, diepte 0) Crocs are shit.  If you want squishy, Klogs are the way to go, either their Edge or Boca models.

Birkenstock Boston or Tokio suoergrip are the best for me though.  They aren't squishy but their support and shape make a 12 hour day pretty easy.
[myo520g] (score 1, diepte 1) Try sketchers for crews. I changed from Birkenstock Tokyo super non slip as they would only last me about 12 to 18 months. 
About 8 months for the non slip to wear off
[myo8dea] (score 1, diepte 2) Every one of my birks last 3 years
[myrbrs2] (score 1, diepte 3) Good for you. The longest lasting of the 5 Birkenstocks I've had was 18 months.
[myhwjo0] (score 1, diepte 0) Birkis all day for me. Crocs didn't last half a shift.
[myka6i4] (score 1, diepte 2) agreed that’s the ones i got
[myi1t0s] (score 1, diepte 0) Put your feet up on the wall after every shift for like 20 minutes.
[myilthu] (score 1, diepte 0) im crocs for life. on third pair now after 15 years
[myj4f82] (score 1, diepte 0) It would be worth it to go to a podiatrist and get custom inserts you can put in many different shoes. I would recommend Asics but the doc will recommend some shoes too for your work. You can expect inserts to be about $400 but I really mean it when I say it's worth it.
[myjim41] (score 1, diepte 0) Why not just get bistro crocs???
[mylesws] (score 1, diepte 0) oofos make crocs feel like concrete and have awesome arch support. try [this one](https://www.oofos.com/products/mens-oomg-sport-low-shoe-black) if you have to wear black or search the websight for other flavors
[mymf3gk] (score 1, diepte 0) Why mushy? I’ve been working in fine dining my entire career working anywhere between 12-16 hours a day. get cork bottom shoes. They adapt to your feet and are super comfy. My personal favorite, Birkenstock Tokio super grips. Mushy shoes aren’t good for your back, knees or posture.
[mymgxbq] (score 1, diepte 0) You do t want mushy it will cause planar facitis.
[myq3akz] (score 1, diepte 0) My favorite are the Skechers Max Cushioning slip resistant clog, but they apparently don't make those exact ones anymore. My feet never hurt at work. They now sell the Max Cushioning Foamies clog but they don't seem to be slip resistant.
[na4qdtd] (score 1, diepte 1) Hi, 

I got tired of my regular kitchen shoes and decided to buy something like Hoka. And I found the model that you are talking about. 

But I'm not sure which one I should choose leather one or synthetic/mesh.

Why not sure ? I used to have Hoka Bondi Leather and when I was going home after work my finger was a little past not black. Only with time did I realize that because of sweat the colour is going out of the leather.
[myv29xr] (score 1, diepte 0) I just got arch support inserts for my shoes to help with sore feet which also helps with sore back. It is both cushier for my feet but also firmer and more supported. 

Beyond that changing your shoes often is a must. We are on our feet all the time so we wear out (ware out?) shoes fast like runners with running shoes or race cares with tires. Treat your feet right and try to not go budget.
[mywsxs3] (score 1, diepte 0) Not sure mushy is the answer- you may need more support not softer if your feet are hurting after standing a long time. I recently switched from Danskos to Calzuro clogs for work in a kitchen . I wore Danskos for over ten years but I  had some quality issues with the last few pairs I’ve bought and Danskos are too expensive to have to replace every few months so I was looking for something new. Calzuro are washable like crocs but are stiffer rubber- not as spongy and I have had no issues with slipping in them on the kitchen floor. They don’t have as good arch support as Danskos- that’s definitely the biggest drawback for me but adding an insert helps a lot. If your feet ache after working on your feet in the center of your foot you may need a shoe with better arch support or an insert in your shoe.
[mzl5i5y] (score 1, diepte 0) DON"T WORRY ABOUT SHOE COMFORT. WORRY ABOUT TRACTION. Then get a nice $60-80 insole!
[myhoznl] (score 0, diepte 0) Skechers kitchen clogs. My personal favourite
[myi11kx] (score 0, diepte 0) Naot fiord clogs. So much more comfortable than birks for a long shift
[myi183c] (score 0, diepte 0) I suffered from gout for a ridiculously long time and looking back there were signs but because mine manifests starting in the ankle, my whole foot would become swollen and angry not just the telltale toe bump shown in illustrations.

So for that mushy shoes is smart. If it’s not that, mushy is probably a contributor to pain and inflammation. A firm footbed and sole will actually lessen pain. I rocked Danskos for a long time and never had foot pain.

Anyhow, something worth talking to a podiatrist about. Definitely worth a trip in my eyes, anyhow.
[myi2xzo] (score 0, diepte 0) Shoes for Crews has a full line of Croc style clogs, both solid and strap back, all non-slip. They run $50+ and I’ve gotten good wear out of them. For me, I switch between a few pairs of shoes, trying not to wear the same type two days in a row. The changing seems to make my feet much happier.

=== THREAD wfrekj ===
SUBREDDIT: r/retailhell
DATUM: 2022-08-04  SCORE: 24  REACTIES: 34
TITEL: Foot pain help?
POST (source_id=post):
Out of curiosity, I’m wondering what people do to relax their legs and feet after a day of work. I’m in so much pain. I also have wide feet and high arches, so any shoe recs are great. I’m limping, lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iivlaet] (score 17, diepte 0) What I recommend for relaxing your feet is elevate your legs. I do that since I stand for a few hours. Make sure your comfortable when elevating.
[iivyc8t] (score 12, diepte 1) I lie on my back with my legs straight up the wall. I also stretch and flex my legs and feet in this position. It helps SO much!

I've attached a link with some other benefits. It's hands down the best thing I've found for aching legs and feet.

https://www.doyou.com/6-benefits-of-legs-up-the-wall-pose-48440/#:~:text=Elevating%20the%20legs%20promotes%20drainage,or%20cramped%20legs%20and%20feet.
[iivw2lc] (score 10, diepte 0) If you’re working in a retail job that requires you to wear dressy shoes, get a doctors note so you can wear sneakers! 

Also, I like the Pro Foot Miracle cushions! 

(Before that I would use the dr scholls gel insoles + layer a second regular squishy one on top - I had to wear shoes that had decent give/were kind of stretchy in order for my whole foot to fit, but that really helped too).
[iivp6ts] (score 9, diepte 0) Squishy insoles always helped me. Sometimes I'd soak my feet in Epsom salts too.
[iivx8og] (score 9, diepte 0) Look up platar fascitis, is to do with the calf muscles and the tendons that go under ur foot.  I'm limping from it too and its common in retail jobs
[iivq6ak] (score 8, diepte 0) Foot soaks and comfy shoes are my go too also when I have time I go get a pedicure just for the foot rub ☺️
[iivojeg] (score 7, diepte 1 OP) Do you elevate them with anything in particular? Stacked pillows, a foam roller? And about how high?
[iiwxpqy] (score 7, diepte 3) The rare win for autocorrect.
[iivz7f6] (score 6, diepte 0) I have wide feet and flat arches. I wear brooks shoes check out their website. No pain at all after that just sore from moving around all day lol. Skechers pretty good too. I wore it when i used to work in restaurant.
[iiww2u5] (score 5, diepte 1) This right here. Plantar fasciitis compression socks at night and shoe inserts with high arch support helped me.
[iiwdl15] (score 5, diepte 0) Okay first of all a warm soak in Epsom salt can work some wonders until your feet get used to what you're doing now.  If you have a standard bed put some thick books if you have them under the feet of your bed so you sleep with them elevated. Ibuprofren is also your friend.  Dr Scholls inserts worked wonders for me and good shoes are a must.  By the time my feet got in 'retail shape' I wound up switching over to my beloved Justin Ropers and did just fine.
[iiwfn8f] (score 5, diepte 0) I feel your pain dude, foot pain sucks especially if you have to walk home after your shift. But I really like the adidas gazelle shoes for work as they give a lot of arch support. 

Here’s a link to them. 

https://m.jdsports.co.uk/collection/adidas-originals-gazelle/
[iivonm5] (score 4, diepte 2) Pillows can help when you sit on a couch. In a straight line too.
[iivrz1u] (score 4, diepte 0) Epsom salt baths, ice baths. But also look into simple stretches as well. Stretches that focus on your Achilles tendon I find particularly helpful.
[iiww84u] (score 4, diepte 2) I could never spell it
[iix9oky] (score 4, diepte 0) I wear New Balance 928. Only shoes that keep my feet from screaming at the end of the day. About $140 but worth every penny.
[iiw176a] (score 3, diepte 0) honestly, i went to minimalist shoes and fox walking (look it up on yt) and my feet / back / knees feel so much better
[iiw3wnd] (score 3, diepte 0) SAS shoes are expensive but you can literally get any width you want. I'm a heat person and not a cool person, so I do a foot bath or a flax heating bag and then elevate my feet.
ETA: if your store doesn't have padded floor mats behind the till,.request them
ETA+ I also like Bob's because they're soft and cheap.
[iiweeae] (score 3, diepte 0) I worked retail for a decade.... selling shoes!  

My favorite insole that everyone can usually find is Sole brand. Get the ones with extra padding (boot or work styles), and put them straight into a pair of shoes that aren't broken down. Don't heat them unless there are sore spots after wearing them for an hour. Most feet get plenty warm enough to mold them over time, and with a high arch already, you should skip that step.

Go to a 'sit & fit' shoe store. You know the ones that measure your feet every visit, and won't let you tie your own shoes? Pick one that carries what you need for dress code. They will probably also have a couple of brands of insoles you can try out as well.

If you haven't ever bought good shoes before, make sure you have budgeted appropriately. Expect to spend at least $140 on shoes, $60-$150 on insoles...and another $90 on socks. 

Yup, socks. Get good compression socks made out of as much natural fiber as possible (synthetics always held on to odor in my experience). You don't even have to get the tall ones, no show compression socks are still better than regular socks!

Good luck! I know it's expensive, and you can do it for cheaper workout sacrificing comfort and quality if you hit promos and such..
[iiwexuy] (score 3, diepte 0) If you can find a foot bath machine with actual vibration, those are very helpful.
[iiwfax5] (score 3, diepte 0) Do plenty of stretches. You can do a hot and cold regime. Cold loosens everything up and heat will make everything contract. Might try to splurge on yourself and go get a foot massage from somewhere. Putting your feet up will help your exhaustion and let everything rest which helps. Soaking your feet in epsom salt would be useful also.
[iiymi0y] (score 3, diepte 0) I wear nursing Crocs.  I have feet like yours too. You have to order them from Crocs, and the cool thing about them, is that they are designed for orthotic inserts when the provided ones from them wear out.

Compression socks!  They are also a game changer.  If you have large calves that the standard sizes don't fit, you can order ones that will fit online.

Get a pair of comfortable sandals ot sneakers, and as soon as your done working, change into them.  The different shoe will help your feet fast.  I keep my Crocs in my car and change out of my sandals when I get to work, and I was surprised how much of a difference it made.

The advice about getting balls to work out your arches when you get home is solid advice and really works......  As long as you don't have a dog that will take possession of them, hahaha
[iiwpumy] (score 2, diepte 0) As someone who has flat feet and can't wear just any shoe, I recommend Dr Scholls (or however you spell it)
[iiwwgxa] (score 2, diepte 0) https://www.reddit.com/r/Chefit/comments/wdvl3i/a_guide_to_shoes_and_foot_care_for_hospitality/?utm_source=share&utm_medium=ios_app&utm_name=iossmf

This is a guide I wrote that answers 99% of all shoe and foot related questions for those working in the hospitality industry. It has some info on shoe brands that don’t really work for wide feet as well as some that do. It might be helpful for retail workers.
[iixz5q3] (score 2, diepte 0) Lots of good advice here but two things I didn’t see is to take a magnesium supplement, you can also apply it topically and it really helps. Also get a lacrosse ball and roll out your feet after work. They’re super firm and you can replicate a pretty good kneading massage with minimal effort.
[iiy0poz] (score 2, diepte 0) I really liked my Dansko shoes. I got mine from a place that scanned my feet to give me the type of insole I needed for my foot type. They did hurt a bit for a couple of weeks but after that they were great!
[iiy5qcl] (score 2, diepte 0) Dansko shoes were always my go to.
[iiy64qq] (score 2, diepte 0) Do you have insoles?  I walk around on concrete in a big box store for my shifts, and insoles have been invaluable to me.
[iiyruo5] (score 2, diepte 0) I literally swear by Stance socks athletic line. I worked for them for a while and haven't worked there for a long time and I still always always recommend them. The infiknit program has a lifetime guarantee and if you ever get holes you can replace them. Their socks are labeled left or right because they're made for your feet. My feet pain from standing all day working retail diminished significantly.
[ij06una] (score 2, diepte 0) I had a lot of pain in my foot. My symptoms were similar to planters fasciitis. So I got insoles for my shoes meant for planters. Fully cured my foot pain.
[ij0h3uw] (score 2, diepte 0) I dunno about feet but for legs use a foam roller.
[ij0qo1g] (score 2, diepte 0) Fellow wide foot-haver here. I love New Balance and Sketchers. The more dad-like they look, the more comfy and supportive they’ll be. Also, even though it feels like the last thing you want to do after a day of work, exercise helps. Stretching and taking an easy walk help you loosen up and feel so much better.
[ijaqnvy] (score 2, diepte 0) Shoe inserts like Dr. Scholls helps me. I would recommend buying inserts before a new shoe to save a bit of money.
[ij5z1h3] (score 1, diepte 0 OP) Thank you for all of the advice here, I’ll look into some of the options you all have suggested! This thread is going to save my legs and feet for sure, thank you.

