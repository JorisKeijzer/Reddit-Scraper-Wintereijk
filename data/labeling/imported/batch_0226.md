# Label-batch batch_0226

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
Schrijf het resultaat naar `batch_0226.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1planqm, 133xwh6, cyi1fm, o59c7j, zjza9m).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1planqm ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-12-13  SCORE: 47  REACTIES: 48
TITEL: I hit my limit with the constant back pain and spent a ridiculous amount of money on work shoes.
POST (source_id=post):
I ordered some Dansko XP 2.0 Clogs and Superfeet Green insoles. Total cost, $240. I sincerely hope it’s worth it. I’ve never owned clogs before. Can anyone vouch for the shoes or insoles or am I just a dunce?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ntr6gea] (score 107, diepte 0) When it comes to shoes, and mattresses, spare no expense.
[ntr7ruv] (score 69, diepte 0) I hope this is not out of kin, I just want to share also that a major driver of back pain is lack of core muscles. The muscles in your abdomen, your sides, your shoulders and pecs are the ones that support the spine. If they are not engaging the spine has to do all it's heavy lifting with no back up. These muscles  literally support your core. 

I don't know what kind of back pain you have or the reasons why (other than repetitive work for long shifts on your feet!) however the impact of some basic planks or pushups to engage the core can be significant. Even 10 pushups and a 1 minute plank in the morning and evening will start to fire those muscles. It's super easy in this industry to pull 12 hour shifts and count it as exercise cause it's on your feet, but it's not turning on your support muscles. 

Yes shoes and mattresses help, but they are aftercare. Preventative exercise is the matching piece.
Signed, an old waitress who learned the hard way.
[ntr6lio] (score 50, diepte 0) Anything between you and the ground  - beds, shoes, tires - buy the best quality you can afford.
[ntrfj1p] (score 23, diepte 1) Yep. There's a reason why exercise that's designed to reduce back pain is all core training. 

Just a little stretching and a little exercise can go a long way, but being on your feet is brutal for sure without good shoes or a work mat.
[ntrckxw] (score 17, diepte 1) Tires people!  Tires! I know so many people who cheap out on tires it makes me fucking crazy! I've tried explaining the importance of good tires but nope. YOUR BRAKES AIN'T SHIT WITHOUT GOOD TIRES!!! Sorry for the rant.
[ntrm9x0] (score 10, diepte 1) If this isn't truth, I don't know what is. Super mega like this.
[ntruvms] (score 10, diepte 2) Good tires can shorten your stopping by up to 50% compared to shit wrong-season tires. That can be $400 you spend on _not totaling your car_. 

Now, if your car is only worth $400...
[nts0kwo] (score 8, diepte 2) #YIN YOGA! 

SPECIFICALLY *YIN* STYLE YOGA gave me an extra decade on the line.
[ntr9bjc] (score 8, diepte 0) Custom orthotics is a game changer.
[ntrqs17] (score 8, diepte 0) I am a big dude 6-2 200lbs I have been using the hoka Bondi sr with the green insoles.  The danskos are ankle breakers.  I would rather use the berkinstock Boston chef clog.
[ntt86bo] (score 6, diepte 1) >spare no expense.

And dinosaur islands
[ntr7t74] (score 5, diepte 0) finding the right kitchen shoes is akin to the search for the grail. Hope these work for you!
[nts7y7w] (score 5, diepte 0) There is only one answer. Hoka Bondi SR, best kitchens i have ever worn for back pain.
[nts1v7e] (score 4, diepte 3) It still might stop you from hitting another person's car. I certainly couldn't afford an accident when I was driving a beater.
[ntrk1ki] (score 4, diepte 0) My routine is to buy two pairs of the same shoes. Rotate them. Also new insoles every year or 6 months if you've got the cash.

Honestly, until the cheapo Dr. Scholls every year have helped me the most.
[ntrvqf4] (score 4, diepte 1) Birkenstock Bostons work great for me too past the break in week, same issue with danskos also, i found them unstable.
[ntrs7u8] (score 3, diepte 1) Tent footprint
[ntt7a6f] (score 3, diepte 1) I was going to comment something similar, but also bring up a SLOW transition to barefoot shoes and doing some research into how it effects posture and see if that resonates =)
[ntrsjct] (score 3, diepte 0) Struggled with the Plantar’s for years after breaking my feet w Crocs. Superfeet/Treadlabs didn’t have the cushioning I needed, but there’s insoles on the Amazon (‘Lexniush’, no links allowed) that have a deep heel cup, good arch support, and gel under the ball and heel. About $14, last 3-4 months. I put them in good running shoes, took about a year but the feet finally healed(lol) up. Good luck!
[ntrsyif] (score 3, diepte 0) Early in my career Is wear whatever footwear was available.  Then I caught serious heck from one of the best, kindest, and most talented chefs I ever worked for.  I bought my first pair of Dansko - 6 years pain free and then replaced them.  I still wear the Dansko clogs even though I escaped the kitchen.  Excluding puppy vs. footwear incidents they last forever.  You're making an investment and I'mT the long run it will be cheaper.

As an aside from Sir Pterry Pratchett - The Vimes theory of economics via boot costs - amusing and accurate to read.  Pretty certain you can find lengthy exposition on r/Discworld 😊
[nttffew] (score 2, diepte 1) And tires. Anything that goes between you and the ground.
[nttxqlz] (score 2, diepte 2) And brakes. Never go cheap on brakes..
[ntuiv0a] (score 2, diepte 3) If the brakes don't stop me, the car in front of me will
[ntt9h6b] (score 2, diepte 3) Not me running off to get lost in research.
[ntrxq2u] (score 2, diepte 1) i have some fucked up feet and custom orthotics are literally the best. one of the few things that truly earns its absurd price tag
[ntrbv8w] (score 2, diepte 0) dansko xp 2's are amazing, pairs would last me a year + and i only ever started to feel the wear when the bottoms were sanded flat from use. i had to get new shoes recently, just some walmart nonslips, and the difference is night and day, in that even the worn through danskos feel comfy  in comparison.
[ntve257] (score 2, diepte 1) I'll second the Hoka Bondi SR. I tried damn near every single hyped kitchen shoe over the years, and the Bondi SR was easily the best by a wide mile. I saved my Birkenstock Boston Super Grips for home use.
[nts81d2] (score 2, diepte 0) Yoga.  Shoes will help, especially good clogs, but yoga will strengthen your core and stretch out your hammies and legs.  Spent weeks and months and years until I started stretching and yoga is now a discipline.
[ntsm6g5] (score 2, diepte 0) Never cheap out on: Shoes, Bed, Drugs, Hookers.


Follow me for more pro tips.
[ntt1fuf] (score 2, diepte 0) Things that exist between me and the ground I don’t cheap out on. Shoes, beds, tires. Good on ya Op, I hope your ibuprofen usage reduces greatly.
[nu7hqfh] (score 2, diepte 1) Compression socks are great! They don’t even have to be fancy. I got Avias in a multi pack and wear them almost daily. They make a big difference for me.
[nu2s0ud] (score 2, diepte 0) I opted for the same set up after a plantar fasciitis diagnosis, like, dang 10 yrs ago. I do think that they're helpful, there's definite pros and cons. One thing I've learned is since they are tall shoes, it can be easy to roll your ankle from edges of mats. Also, I think I might benefit personally from leaving my work shoes at work and changing into them once I get there instead of wearing them all day. Hope your feet start to feel better soon!
[nukxk5p] (score 1, diepte 3) \*shrugs\* I just downshift
[nttuv60] (score 1, diepte 4) This speaks to my other pet peeve or more like wisdom. Poor people can't afford to buy cheap things. Buy once cry once!
[nts3b4i] (score 1, diepte 2) I am blessed enough to have a really good health plan and mine are covered. I've been outta the kitchen game for a while now but if I had them on the line back then
😙👌
[ntrzmzp] (score 1, diepte 0) I was in the same boat and got talk into Dansko clogs.  Mine didn't even last a year. :(
[nts3rgb] (score 1, diepte 0) When I worked in the hospital these shoes were a lifesaver for 12 hours shifts. My entire leg muscles and back felt better. There's a reason like 50% wore this exact shoe. Also, they last forever.
[nttpdjq] (score 1, diepte 1 OP) Not in kitchens they won’t lol grease murders shoes
[ntxf9oy] (score 1, diepte 2) They have ones that are for kitchens that are anti slip, anti grease that are also extremely comfortable.
[nu9uxt1] (score 1, diepte 1) Strong agree. They’re great for plantar fasciitis too. I’m so grateful I found them.
[ntsju3w] (score 1, diepte 0) Once I went clogs my back pain went away and I’ve never went back.
[ntt5o2e] (score 1, diepte 0) Start doing back extensions every day. This will completely fix your shit. Might take months but I can not even begin to tell you how good these are

https://www.youtube.com/watch?v=mzIgrFwhjPc
[ntt5oaa] (score 1, diepte 0) For the insole I'd vouch for "yoursole". They're also recommended in the buy it for life sub.

We don't often use clogs here so I can't recommend any, it's usually steel toed shoes for us.
[ntt6uj8] (score 1, diepte 0) I wish you the best in your shoes, let us know how it goes! Ive considered spending up in the hopes of saving myself some pain but am afraid it might be pointless.
[ntt9jfm] (score 1, diepte 0) My first pair of Dansko’s I had for over three years and they were perfect the whole time. The only reason they’re gone is bc a disgruntled employee threw out a bunch of peoples’ stuff when they got fired. 

I got a second pair, they weren’t as comfortable but whatever. 

The third pair, I got last year, and was the XP 2.0 clog, fucking sucked. I’ve never had a pair wear so unevenly and fuck up my knee. I’d been standing the same way on all shoes and none of them have such screwy wear patterns. 

The bottom of one wore through in six months. 

I was a Dansko loyalist for seven years… I got a pair of those bistrot crocs with the orange insole, I’m NEVER going back to danskos 

$40 and they are so comfortable, insole is great, knees feel great, wear pattern is good so far
[nttfpwq] (score 1, diepte 0) I've never tried these clogs before, but the Hoka Bondi saved my body. Been wearing them for years now and run circles around younger kids still. Recently paired them with compression socks and wow. What a difference. Also op, don't forget to stretch regularly and drink lots of water.
[nttnfir] (score 1, diepte 0) Old guy here.

My back pain got insanely better when I started going to the gym and training my lower back.

I have my routines split into days...leg day, chest day, etc.
On back day I have exercises for specifically my lower back. Sometimes barbell Good Mornings, sometimes the back extension machine. 

As my lower back gets stronger, my pain is vanishing.
[ntttnkw] (score 1, diepte 0) Also, you’re gunna hate this. But try to work on core strength. (20 Years of Back pain and kyphosis diagnosis).

No amount of shoes and bed spending will alleviate the need for strength and conditioning. Took me a long time to come around and face that music. 

That said. Good shoes good bed are the best to temporarily offer relief and stamina. But they won’t ’fix it’.
[ntu39nz] (score 1, diepte 0) A few simple stretches every day totally changed my life
[nts860f] (score 0, diepte 1) I had Dansko XP 2.0, no insoles. They hurt my feet and I didnt always want to stand how they force you to stand, on the balls of your feet.
[ntsfbil] (score 0, diepte 0) Dansko are the best!!
[ntv051h] (score 0, diepte 0) People may roast me, but kratom really helped with my back pain.  I do not recommend it at all if you're the type of person to develop chemical dependencies though.

=== THREAD 133xwh6 ===
SUBREDDIT: r/retailhell
DATUM: 2023-04-30  SCORE: 8  REACTIES: 48
TITEL: Any tips for my feet killing me?
POST (source_id=post):
I just started at a store, concrete floors, on my feet for like 8 hours a day. First week my feet were killing me, which I expected. My coworkers and friends said it would get better and my feet would get use to it just give it some time. Second week there I got a pair of comfortable ADIDAS shoes hoping that would help. I have been here for 1 month and 1 week now and my feet hurt just like they did the first week. Nothing seems to help. When will "my feet get use to it"? Any tips or help you can suggestion? 

I actually like this job but I dont know how much more pain I can take. I normally work 4 days a week and have 3 days to rest. The 3 days off my feet hurt most of the time and just start feeling better the night before I have to go back to work. I am starting to get miserble between having my feet hurt during days I work and then not being able to do anything on days off because of the foot pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jibxyw2] (score 10, diepte 0) Three things:

1) Good shoes

2) Good shoes

3) Good shoes
[jicmmk3] (score 6, diepte 0) Retail 40+ years (really!) Last 15 years I've worn new balance, from a shoe store that actually measures feet. They can make recommendations, stretch out for bunions, etc. I pay over $150, but 15 hr days are lots of miles on concrete. I replace yearly, when I notice my feet hurting. I usually go with a higher end insole as well. You just started retail, so you might just upgrade as able until you don't feel the pain. It'll also alleviate back pain as well!
[jibxsy0] (score 5, diepte 0) In addition to compression socks, shoe inserts may help. Downside of that, you may go through a lot of them before you find one that works.
[jibz2e5] (score 5, diepte 2) You need shoes designed for long periods of standing with extra support and cushoning.  Adidas I can't really comment on except that you're paying for the brand.

Personally I found that Sketchers has some excellent work shoes with memory foam and comfortable fits for under $100.  My current pair has lasted a good 6 months so far.
[jic6lh4] (score 4, diepte 4) I use sketchers D'lux walkers, the sole is very thick (it makes me almost an inch taller) and theyre airy and comfortable to me. I also have a pair of arch flex sketchers I alternate into, but thats optional because these shoes arent really cheap. They do work great, I went through the same exact thing and after a couple days my feet didnt and still dont hurt anymore. 

That being said, if you dont like these or cant find them to try them on, I suggest looking up shoes that nurses reccomend. Thats how I found these, but theres tons of options.
[jic3s6y] (score 4, diepte 0) I use brooks running shoes. They are expensive though. But, the most comfortable shoe I've ever had. And I normally averaged about 4-5 miles a day at my retail job ( before I just got layed off)
[jicc741] (score 4, diepte 0) Wear a different pair of shoes each day, like rotate between 2-3 pairs, it’ll help!!
[jibvxwa] (score 3, diepte 0) Dansko shoes and compression socks were a life saver when I worked in restaurants
[jibx9ax] (score 3, diepte 1 OP) Compression socks were already on the list, I'll definitely look into those, thanks!
[jibyc0l] (score 3, diepte 1 OP) I was looking at Dr  Scholls Heavy Duty on Amazon, They are rated good and some of the reviews have mentioned very similar problems that I've had and it helped them, I'll probably get them on payday
[jibylyw] (score 3, diepte 2) If you have a drugstore or two nearby, you may want to check them first. Prices are creeping up on Amazon, it’s no longer a given that they have stuff cheaper.
[jibz7id] (score 3, diepte 3 OP) I will look into those,thanks for the tip
[jid7tq9] (score 3, diepte 1) They are really expensive aren't they? I just got a new pair on clearance for like $70 lol 

But they're so comfy it feels so nice and like floaty/cushiony walking on them
[jicbspt] (score 3, diepte 0) I’m on my feet 8 hours a day on a concrete floor. I wear Skechers for work. They normally last 6 to 12 months, and I watch for them to go on sale at Amazon or buy them on eBay. They’re available in both regular and wide widths. Stretch your feet every night before going to sleep, and again before getting up.
[jidtn37] (score 3, diepte 1) I actually change shoes at lunch time! It does help!
[jicc9qg] (score 3, diepte 0) Yeah, another vote for Skechers here. I’m 52 and my feet and legs killed me until I switched to Skechers.
[jicutg1] (score 3, diepte 1) Yeah, I like New Balance.

I myself never had luck with Skechers. No arch support and they just didn't fit me well.

My sister, who is a PRN, told me to stop using them and get New Balance or Brookes. And give it about 4-6 weeks.

Sure enough, the pain went away.

Gave my skechers to Good Will. Lol

I do suffer from plantar fasciitis, but it's now mainly my right foot when it flares up.

I just wrap it up with sports tape to give it more support, and it really helps.
[jidr281] (score 2, diepte 2) Check their website for a kiosk near you. They have recommendations based on your foot pressure plces and answers to a short questionaire. Took me like 5 mins to get insoles better suited to my needs and i wish I'd tried it years ago.
[jibyn4r] (score 2, diepte 1 OP) So I'm assuming the adidas I got aren't "good shoes"? For the record I'm a Walmart shoe man myself and the premium I paid for the Adidas I thought they would be good lol
[jic7xqk] (score 2, diepte 5 OP) That's good idea, thanks
[jicjmm8] (score 2, diepte 4) Everyone where I work also recommends and prefers sketchers. Their Arch Fit and Max Cushion shoes are pretty good, and helped the pain in my feet instantly.
[jid51na] (score 2, diepte 4) I wear sketches air walk with arch fit support and they are amazing. I work 10 hour days and my first pair lasted me over a year.
[jid7o7c] (score 2, diepte 2) I use Brooks brand shoes. And I use Dr. Scholl's gel insoles for Work too. My feet still hurt at the end of the day, but it's not an insane amount of pain, and when I'm home and chilling, after an hour or so the pain's gone.
[jidlvv6] (score 2, diepte 2) Good luck looking into those. I’m in the same bot pain and schedule wise and no matter what shoe (Skechers , new balance, etc…) I bought, nothing worked. So I went to the podiatrist for another opinion, plantar fasciitis + heel spurs was the diagnosis.
[jiert0o] (score 2, diepte 1) Look into your local workwear store for construction type boots. I got Mongrel brand 
 sneakers with a steel cap but also footlogics workmate insoles. Next pair around I will get boots just for the ankle support. 
Concrete floors are no joke!!
[jifd6bc] (score 2, diepte 3) It's kind of like a half cap in my shoes, the weight isn't dissimilar to another work type shoe but definitely heavier than a canvas sneaker. My timberland boots are heavier.
If you're moving pallets around a lot I recommend it.
[jifjc7p] (score 2, diepte 4) Oh for sure.  Protect those toesies!
[jic3wh2] (score 2, diepte 0) There are these items I found at Wallmart. Slip over your socks and the have like a cushion in the middle. Found where they sell shoe inserts.
[jicdplg] (score 2, diepte 0) I have been using my teva sandals for 3 years now, haven't ever had pain with them, get something with a thick sole and if you choose shoes instead of sandals invest in a custom insole, it's well worth the money, but concrete floors are really terrible for feet
[jicfly5] (score 2, diepte 0) Your feet will get used to it after a year. Personally I recommend New Balance. They can actually find where you’re putting the most pressure on your feet and give you shoes and/or insoles to help correct that.
[jictug5] (score 2, diepte 0) New Balance are good.

You might can try putting good insoles in the shoes -- with good arch support. That's what I did on a couple of mine.

I now wear Ryka sneakers. 

And I suffer from plantar fasciitis and wrap my foot when it acts up with sports tape. It helps give it support and relieve pain along the plantar. 


But good shoes, with thick soles and good arch support.
[jidc0ep] (score 2, diepte 0) Definitely get some shoe inserts.  Look at the ones at Walmart.  Our Walmart has the machine you stand on and it tells you which ones are the best fit.  If you are flat footed the pain doesn’t go away, you just get used to it.  Eventually your back will start hurting.
[jidnckr] (score 2, diepte 0) I have a pair of Brooks, a pair of Mizunos, a pair of Hokas, and a pair of Kurus that I rotate throughout the week 
Good shoes and good inserts are the best thing for your feet.
[jidqsvx] (score 2, diepte 0) I had crippling pain in my feet when i stood for work for even an hour. I'd cry from it. Could barely walk by the end of the day. I had a vitamin d deficiency, learned because of bloodwork with my doc. I take a multivitamin now (just to cover my bases) and it's completely gone.
[jiehrad] (score 2, diepte 0) A soak in a hot bath helps. Anti inflammatory meds an hour before work, every 4-6 hours during, and one after if it's being particularly intolerable. Eventually you get used to it. The muscles get stronger and you get more tolerant of the pain. Normal young people the pain seems to go away.
[jif2h7w] (score 2, diepte 0) concrete floors...

I should be grateful

I work in a small business.... retail ....on carpet floors...

have you tried floormats?

what breaks do they give you - how long is the lunch break?
[jifx65k] (score 2, diepte 0) I find shoes geared toward nursing (they usually have mens and womens) often are the best but pricey currently trying Hoka for the first time their bondi sr (my dept I need slip resistant shoes) cost way more than I’ve ever paid for shoes before but it’s helped my planars fasciitis
[jikp5mf] (score 2, diepte 0) I rub my girls feet everyday after work.
[jie9qnu] (score 1, diepte 2) I have fallen arches, so I'll just save you two decades of frustration I went through that Dr Scholl's just didn't work for me, even the heavy duty ones. I used Power Step orthotics for a long while until just recently when I had to move to prescription ones. If you have flattish feet or are on the heavy side, I recommend trying Power Step.
[jibze9l] (score 1, diepte 4) Just looked and mine are the Massage Fit slip ons
[jidkkoo] (score 1, diepte 2) I literally wear low cut hiking boots, because I had the same problem. I got them at REI for about $60. Enough support for your ankles (which is most definitely adding into your foot pain.) and designed for long wear. Another thing I do is sometimes just step in place or try to walk around (if possible). Movement tends to help, at least for me.
[jifa8m9] (score 1, diepte 2) It should be noted that steel toes are heavy and somewhat uncomfortable at first.  Still - if you're in a work space where something heavy could land on your feet, they're definitely worth it!
[jicecsp] (score 1, diepte 0) Acidophilus Acid. I like Natures Made get it at Walmart.  Keeps the cramping, burning feeling down. Especially at night.
[jiefr27] (score 1, diepte 0) Depending what kind of store you work, I got $200 work boots and claimed them on tax, plus super thick socks, worked a treat.
[jih611d] (score 1, diepte 0) I wear Crocs but they also provide floor mats at my store for the cashier's to stand on.
[jih61ps] (score 1, diepte 0) I wear Crocs but they also provide floor mats at my store for the cashier's to stand on.
[jii99p4] (score 1, diepte 0) Dr Scholls insoles are only about $15 on Amazon.  I change mine every 6 weeks.  I weigh 165lbs and the insoles are for a 200lb person.  Hope that helps.
[jiithmq] (score 1, diepte 0) How old are you?  My feet used to hurt terribly, like I was walking on glass all the time.  But as I've gotten older its just gotten to be something I live with and my brain sort of tunes it out. 

Weed helps.  So does a drink or two throughout the day.

=== THREAD cyi1fm ===
SUBREDDIT: r/Target
DATUM: 2019-09-02  SCORE: 12  REACTIES: 48
TITEL: What shoes do you guys wear?
POST (source_id=post):
My feet are killing me. 😭 No more Chucks for me. 🤦🏻‍♀️

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eys2rhq] (score 16, diepte 0) Not so much the shoes but get some dr scholls insoles. I put some in my shoes a month after starting and the difference was insane. Keep your chucks. Buy the insole.
[eys33zh] (score 9, diepte 0) Nike is life.
[eys44o3] (score 9, diepte 0) Running shoes that FIT.

I need a wide toe box, and I have narrow heels. Luckily, ASICS makes a fairly inexpensive shoe for folks like me.

It's worth a visit to a runner specialty shop, if any are in your area.

A decent running shoe should already have good insoles, but otherwise the Scholls inserts are a good option (remember to rip out the existing insert, somehow I forgot once and that was NOT good for my feet.)
[eys5a6q] (score 6, diepte 0) I just bought Adidas shoes, they're...ok.

But dude I had a pair of c9 shoes where my feet. LITERALLY. NEVER. HURT. Nomatter how long a shift was.

...Had to retire them. After two years they fell apart....rip. I should have bought a 2nd pair while I had the chance.... The other c9 shoes don't measure up to that particular style.
[eysdtbl] (score 5, diepte 0) I got sketchers with memory foam from shoes during my lunch a couple weeks ago. My feet honestly hurt less and they were about half the price of sketchers from the sketchers store + 15% off. I have some c9’s that I really like too. Put some insoles that I got from rite aid in them for extra support. 

I’ve heard lots of people suggest New Balance as well.
[eys3by4] (score 4, diepte 1 OP) Thank you, I'll look into that
[eys4xl9] (score 4, diepte 0) I wear shoes from [Merrell](https://www.merrell.com/US/en/home)  which is like a running/outdoor/hiking shoe company. Majority of their shoes are very comfortable, especially if you have flat feet like me. They are fairly expensive ($100-$150) but are very comfortable and don’t have me feeling sore at the end of the day.
[eyt4b7t] (score 4, diepte 2 OP) Nice! That is awesome! Sadly my feet likes shoes size 9 1/2 or 10 women's 😭
[eys5k5y] (score 4, diepte 0) Nike running shoes
[eys7gq1] (score 3, diepte 1) Thanks to this topic, I was motivated to look on poshmark... And I found THE shoes! New without tags, 25 (they were 36 when I bought my first pair)
Half a size bigger but....I'll make it work.

Literally the best shoes to ever bless my feet. Feels like I'm wearing nothing, but with *just the right amount of arch support.*

Now if only I bothered to look before spending $60 on adidas.

Edit: if anyone is a womens size 6 or 7 I can send a link to the same shoes (new without tags) in those sizes!
[eys6nhn] (score 3, diepte 0) birkenstock london edition. [birkenstock london edition](https://www.birkenstock.com/us/london-suede-leather/london-heritage-suedeleather-0-eva-u.html?dwvar_london-heritage-suedeleather-0-eva-u_color=27)  always so comfortable and my feet never hurt. alternatively,  if you want to keep the converse, you can buy a birkenstock insole.
[eys8fyg] (score 3, diepte 1) Hmmm, I LOVE my Arizonas would love to be able to wear them to work but all their closed toe shoes are just not my style... Have you used the insoles yourself? I just don't see how they could come close to the actual shoes.
[eys8ah5] (score 3, diepte 0) Currently, Vans with the ultracush insole, normal Vans are too hard for 5hr+ shifts. But seriously, just buy the best running sneakers you can afford, I always seem to get good deals at Kohl's. I found Nike's fit me super well, but adidas are the worst for my feet, so definitely try a lot on and don't settle, it's important to take care of your feet.
[eysc8g3] (score 3, diepte 0) Big fan of Vans’ Ultra Range running shoes!
[eystolp] (score 3, diepte 0) vans 😳
[eyt3qcw] (score 2, diepte 1 OP) You're lucky, lol I'm weary on flats now bc my left foot is about 9 1/2 and my right is 9. One foot end up hurts more or feels like it about to slip off
[eys4bz1] (score 2, diepte 0) Shoes for crews.

Designed for Target-like jobs.

Trust me on this.
[eys5jh0] (score 2, diepte 0) chucks. my feet don’t hurt anymore because i’ve worn them for years.
[eys6ko8] (score 2, diepte 0) C9 champions works for me.
[eysew3s] (score 2, diepte 1) I never knew they just made insoles... thank you!
[eys95fw] (score 2, diepte 0) Depends where I worked. When I used to work backroom I wore CAT boots but when I worked flex or anything that forced me to walk as fast as I could run I wore c9 sneakers with dr scholls.
[eysazx0] (score 2, diepte 0) Brooks because I have flat feet and they are all that work.
[eysf7ag] (score 2, diepte 0) honestly i just wear vans lol
[eysfk7p] (score 2, diepte 0) Brooks with superfeet insoles. The insoles are the only thing that make working on my feet bearable
[eyshncm] (score 2, diepte 0) Brooks or Asics
[eysjox5] (score 2, diepte 0) recently got a pair of asics gel venture 7 after trying on 10+ running shoes from skechers to brooks, I really like them so far and I hope they last a good time (also noticed a lot of tms wearing asics) 

before that I would go through pair after pair of skechers after barely 3 months

I also like new balance I've had a couple really good pairs from them
[eytrita] (score 2, diepte 0) Bought this Grey/Red Nike Renew sneakers and they’ve been hella comfy the for the 8-9 hour shifts I’ve been getting. I’d say check out what running sneakers Nike has on clearance if you get the chance to. Also I’ve had some C9 sneakers are comfy but I personally never tried it yet
[eyttuvk] (score 2, diepte 0) Idk if anyone else said it, but Vans with the comfy cush insoles. They're amazing. I bought like 3 pairs just for work and to have different colors. Feet feel great after an 8 hour shift of running around
[eyuefdc] (score 2, diepte 0) Vans slip ons with ultra Cush insole but I have flat feet
[eyvc19i] (score 2, diepte 0) I only wear Brooks. Feet don't get sore until I'm working 12+ hours.
[eyxadnn] (score 2, diepte 0) I've had good luck with Sketchers with memory foam. I was wearing some c9 because they were on clearance but they killed my feet.
[eys31by] (score 1, diepte 0) I buy Sketcher's work shoes and they are very comfortable through 20k+ steps/day as well as looking professional.  I work in Tech, if I did flex as my main role I'd potentially upgrade to a shoe that does 30k+ daily and keeps comfort
[eys3e69] (score 1, diepte 1 OP) Cool, I'll def. look into sketcher's, I appreciate your response!
[eys3gkz] (score 1, diepte 1 OP) I had some Nikes when I worked at Walmart, turns out I been wearing the wrong size shoes. Have to look into some new ones and right size. Lol
[eys414v] (score 1, diepte 0) I straight up just wear some generic black ballet flats. They're surprisingly comfortable and I don't have any issues wearing them.
[eyt3mib] (score 1, diepte 1 OP) Cool, I'll look into them. My feet aren't wide persay but just slightly wide enough. That some shoes pinch. I might need asics
Thank goodness you said that bc my dumb ass would've just put the new inserts on top of whatever the shoes come with lol.
[eys4658] (score 1, diepte 0) I switch it up between Nike Air max reacts and my trusty old Adidas Cloudfoam pures. I can’t recommend them ENOUGH because I easily clear 30k steps a shift and you’ll definitely feel the difference in your feet while wearing a decent shoe.
[eyt3w9k] (score 1, diepte 1 OP) I always see cloudfoams at the Nordstrom rack, hopefully they have some in my size! Lol thank you
[eyt471x] (score 1, diepte 2 OP) Same here!
[eyuedgv] (score 1, diepte 1) Vans 4 life
[eys91uz] (score 1, diepte 0) Chucks are torture. Vans are marginally better.
[eyt4573] (score 1, diepte 1 OP) Lol they sure are.. Vans might've been the most recommended on here..
[eyt7ikx] (score 1, diepte 0) Steel toe work boots. Sounds like total overkill, but they’re incredibly comfortable
[eytmyfn] (score 1, diepte 0 OP) Definitely 😂 but if it's comfortable, who cares?
[eyu1ewq] (score 1, diepte 1 OP) At this point probably any thing will do... C9 has been suggested quite a bit
[eyu1kpx] (score 1, diepte 0 OP) Vans Nike and C9 have been suggested quite a bit.. I didn't know Vans had comfy cush soles..
[eyzkzwj] (score 1, diepte 0 OP) Interesting bc c9 was suggested a few times on here

=== THREAD o59c7j ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-06-22  SCORE: 72  REACTIES: 48
TITEL: Damn never again with those Zappos shoes. My feet are on fire. My nikes feel so much better.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h2lk8dq] (score 22, diepte 0) I got the black Reeboks with the blue sole and they rubbed the skin off the back of my heel down to the bone just walking from the parking lot to *almost* the main entry. Thank God I brought back up shoes. Also they're not true to size so I have to figure out how to exchange them. Who the fuck buys shoes online. 

When I get my bonus I'm going straight to Redwing and getting legit warehouse boots. They're like $189 but I'll pay anything to not be in severe pain from my knees down by 4pm.
[h2lp3t7] (score 21, diepte 0) Yeah they are complete ass and none of the veterans at my DS use them from what I’ve seen.

My manager recommended Hokas, they have a TON of padding. I bought a pair and super recommend them if you’re willing to spend over $100 on shoes. 

I suggest going in person to a shoes store if you can, so you can get the right fit and see how they feel before buying them
[h2lvvub] (score 12, diepte 0) Just buy insoles. The shoes dont matter. I wear Van's and 2 pairs of insoles. I have had no problems standing through my shift.
[h2lxv1l] (score 11, diepte 1) I bought the Hoka Bali's for 150. Best damn money I've ever spent on shoes. And I'm a cheap ass. But enough was enough.
[h2mgpkq] (score 11, diepte 0) The Zappos shoes really aren't worth it if you don't deal with heavy boxes/pallets a lot. I'd say only water spiders and people working on the dock at least in an FC would benefit from the safety shoes for the safety toe. People who walk around or stand around more would be better off with good athletic shoes. They really need to revamp the shoe program with a better selection.
[h2lpzr4] (score 7, diepte 0) We get 30% off sketchers if you show your badge to the cashier. I wear sketchers work shoes, which have memory foam insoles, with a pair of the cheap flat insoles from target on top, and then a pair of shaped Dr Scholl’s on top of those. Had to try a few dif type of Scholl’s but I found one that feels good.
[h2m4o6o] (score 6, diepte 0) Zappos doesn't make shoes, they're a retailer.

What brand of shoes are you actually wearing?
[h2lwhj9] (score 5, diepte 1) Yeah real warehouse boots are extremely worth it
[h2mrldt] (score 5, diepte 2) I don't know if Redwing is national or just an Ohio thing but I saw on their website they offer free maintence for the life of the shoes. Like you drop them off and they inspect them for any repairs and clean them and all that. So, to me they're worth $200 because they'll probably last for years.
[h2lxnnp] (score 5, diepte 1) I got $54 New Balance shoes off Amazon.  Prefer them, bigly, to the free zappos shoes.
[h2mrpcm] (score 5, diepte 2) I hate buying shoes. It's such a leap of faith because you never know if they're good until you wear them for a whole day.
[h2lscwo] (score 5, diepte 0) Same. I have 3 pairs of the Zappos but have been only wearing my nikes. The only half way decent ones are the pair of danners I got this last time around. I’m gonna start wearing them though because I dropped totes on my toes 3 times yesterday and it literally brought tears to my eyes.
[h2o4ts1] (score 5, diepte 0) Tp everyone who wore their shoes once - work shoes/boots often take some time to break in, similar to hiking boots. For the first week I wore my work shoes through the first half of my shift and then switched to comfier athletic shoes during first or second break. After that first week I had no problems with them. They're heavy, but I got used to the weight pretty quick. 

Don't discount a shoe just because it's a little painful at first. Give it a little time to break in.
[h2mx8os] (score 4, diepte 1) I got Redwings my 2nd week, best money I've ever spent.
[h2m1dtv] (score 4, diepte 0) getting shoes from zappos is a big no-no. Only ever get the boots as it's more value. Especially if you choose to pay a little more out of pocket and grab a premium set. Been at it for 7 years with timberland pros. Swapped between rocky and carhartt a few times as well. I also grew up on boots so it's preference but never have had a good shoe experience from zappos even on the consumer edge.
[h2nk3ic] (score 3, diepte 2) Do they help with swelling? My ankles have swollen up like balloons and my skin is all red like a heat rash. I thought maybe switching to boots would help since they have more ankle support
[h2pkq5x] (score 3, diepte 1) I got some boots off Zappos just to work around the house lol my running shoes are more comfortable.
[h2lqkg9] (score 3, diepte 0) They messed up my order and gave me hecka small shoes so I'm hoping I can get a new pair in 2 weeks
[h2lveyl] (score 3, diepte 0) Mine in in the back of the closet...where they do me the best.
Yes, they suck ass
[h2p7weh] (score 2, diepte 4) My doctor suggested compression socks but you got me fucked up if you think I'm walking around in capris/shorts with compression socks like some kind of diabetic 60 year old. Maybe in the winter if I wear long yoga pants. 😅😂
[h2u301u] (score 2, diepte 3) They did, what also helped was compression socks! I know they look silly but they saved my ass.
[h2u3p2j] (score 2, diepte 4) She gave me some prescription water pills that seem to be starting to work, thank God. My vanity just can't handle compression socks at 28. 😂 I'd rather have temporary cankles than be caught dead in those things.
[h2olalm] (score 2, diepte 1) Those are the ones I have too....did you return them to zappos? Considering returning mine.
[h2p7058] (score 2, diepte 2) I've been too tired after work to give a fuck to look into how to return them but when I do I will reply here to let you know what I find out
[h2mxb6d] (score 2, diepte 1) OOO I did not know we got a skechers discount! Thank you!
[h2pjkwx] (score 2, diepte 1) You wear two pairs of insoles ??? Like one stacked in another ?!

I didn’t know that was a thing !!!
[h2m7tkl] (score 2, diepte 0) You're doing it wrong.  There are plenty of great, comfortable shoes available through the promotion.  Did you ask for opinions?
[h2n92yn] (score 2, diepte 0) Go to a podiatrist and get a custom orthotic insert. You're getting these health insurance benefits so you might as well use them.
[h2p3yh1] (score 2, diepte 0) You're not alone in this opinion. We currently have a solid 20+ 5 foot tall pallets of zappos returns scattered around our FC 🤣🤣🤣
[h2pk556] (score 2, diepte 0) I had to realize.. amazon wouldn’t be giving us anything beneficial for FREE!
[h7ui765] (score 2, diepte 0) our site has now made it a requirement to have zappo shoes by end of the month.  


  
oh, my poor feet are going to be on fire now SOB!
[h2p2cia] (score 1, diepte 3) This was happening to someone I know. Just putting in different insoles fixed it
[hip91v6] (score 1, diepte 3) It's simple. Call the zappo's 888 number and tell them to send you the link for a qr code and you just take them to ups
[hrzfr5d] (score 1, diepte 1) Dang bro you had me laughing so hard I was crying reading this post , you said grinded your skin down to the bone just from walking to the main entry from the parking lot , I was dying laughing and the compression socks grandma comment bruh I couldn’t stop laughing
[h2looc6] (score 1, diepte 0) Got a random pair of sketchers come to find out they have a memory foam insole. Easily the best shoe ive warn to work. sometimes my heels end up hurting after 8 hours but way better than my air cushion lebrons with an "gel" insole. And a million times better than the time i wore my hiking boots to work and could barely move by the end of the night
[h2lsl1r] (score 1, diepte 0) I had the reeboks and the sketchers but I’m back to wearing my NMDs because those have more grip on our polished concrete. I’m like walking on ice with said work shoes.
[h2lxz2k] (score 1, diepte 0) I just got the Timberland Pros from Zappos, but I love my Hoka shoes so much I don't even want to try them on. So far the Reebok's and Sketchers from Zappos sucked ass.
[h2mq0cj] (score 1, diepte 1) You can also opt out the shoe program. I had to cause it really was like once a week id hear about it.
[h2s34zm] (score 1, diepte 1) That’s what found too. Those work shoes suck when picking.
[h2mkrgl] (score 1, diepte 0) I got them. Wore them once…they sit on my shoe rack and I have a pair of new balances that need new insoles and that’s it. I’ve had the shoes for about 2 1/2 years now…needing a new pair of shoes haha
[h2n2176] (score 1, diepte 0) I got the boots they have their really comfortable and I can also use them when I go hiking. If your gonna get a pair of Zappos safety shoes I’d highly recommend their boots
[hv2navk] (score 1, diepte 1) Which ones did you get?
[h2o90ei] (score 1, diepte 0) Do Timberland Pro safety shoes ever get broken in. My feet hurt so bad when I wear them a shift. I even put ariat insoles in them. Any tips??? I have 2 pairs.  My new balance $50 with insoles have been the best.
[h2oittq] (score 1, diepte 0) I have had good experience with the Timberland Pro safety shoes that I got through the Zappos promotion.
[h2ol7ha] (score 1, diepte 0) Yeah mine (reebok with composite steel toe) suck too.
[h2ouai0] (score 1, diepte 0) I the orange and timberlands from zappos I hate them I have a pair of steel toed timberlands that are way better than the ones from zappos
[h2pi1ue] (score 1, diepte 0) I wear hi top vans and haven’t had any issues on my feet like I did with the Adidas work shoes I had lol
[h2plxf7] (score 1, diepte 0) Gotta get the Carhartt boots like a real Warehouse Worker™
[h2pqwph] (score 1, diepte 0) Just remembered I had a ordered a pair last year when I started.  Never even tried them on.
[h2pv6hz] (score 1, diepte 0) Order the Zappos shoes in a random size and donate them. You are better off getting good insoles (go to Walmart, spend anywhere from 12-50 for dr scholls insoles). You can put them in any of you shoes. I alternate between new balance fresh foams SUPER COMFORTABLE, nike and adidas :) Both are great
[h2tjjf5] (score 1, diepte 0) I got some kind of Terra shoes, took a few days to break them in but they're alright. At least I don't have to worry about getting bleach on my good shoes (RIP my Merrells)
[h2mbv8r] (score 0, diepte 0) Yeah the Zappos shoes are shit. Mine felt like cinder blocks. They were so damn stiff and hard on my feet, it hurt just to walk 10 feet in them. I’m sticking with my Nike Running shoes that I got at the outlet store for $30 from now on. Screw Zappo. Only reason I ordered the shoes from them is so the annoying ass LA would shut up and stop asking why I haven’t gotten my shoes yet.

=== THREAD zjza9m ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-12-12  SCORE: 46  REACTIES: 48
TITEL: Amazon thinks working 60 hours a week on your feet is “fun”.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[izxb02w] (score 38, diepte 0) Because they’re sat up at their desks all cozy like while we bust ass for $17
[izxnb4g] (score 17, diepte 1) Once you add up the 30 minute unpaid breaks, and the 30 minutes of prep for work and post-work, then youre actually working more than 60 hours even though youre only on the floor 55 hours. Stop gobbling that bezos dick.
[izxwg7f] (score 5, diepte 1) We’ve been working 60 hours for 3 weeks. Figure out if what you’re about to say is true and accurate before saying it. I know it may be hard for you but I believe in you.
[izz9v7r] (score 5, diepte 1) Cuck
[izz0xi8] (score 4, diepte 1) Actually a lot of folks in Seattle take a few weeks off right around now
[izy8y2o] (score 4, diepte 1) Bruh people are literally hitting 60 and getting sent home.
[izziwqc] (score 4, diepte 0) Woah. Yal get 17? I'm at 16
[j014kj8] (score 3, diepte 2) All the corporate people of course make more money than us, they hate their job. Nobody likes working for Amazon unless you're at the very top.
[izzjdrr] (score 3, diepte 1) 59hours 45mins. They dont like us going past 60.
[izzkajz] (score 2, diepte 1) And got an Amazon blanket tossed over there shoulders. I'm actually making $19.
[j00u2sa] (score 2, diepte 3) 2 MET days...what vet?
[j00pot3] (score 2, diepte 1) what do they say about you?
[j00u8c4] (score 2, diepte 2) It's a combination of random petty insults. And someone digging through my past for shit 8+ years ago so they can stir up drama. And people actually actually eat it up. I think I'm just going to find a few people with seniority that are good at calling out bullshit and get them to help me out.
[j00w0ju] (score 2, diepte 2) Imagine being ostracized/ alienated by everyone at your job. You ask a developer a question. They won't even speak to you. So you ask a little louder. They just make a disgusted face and continue walking away. Your supposed to hop in a fucking truck to mow lawns. Yet every crew your told to go with sends you away to a different crew. They all stare at you and laugh from a distance. They all exclusively make disrespectful jokes toward you to your face. And so much more I don't want to type because it's getting kinda long. My life never used to be like that. And it did begin happening very abruptly. Nobody would last a day like this yet I was forced to do it for months/ years now. I've never done anything that warrants this behavior towards me. So someone is intentionally manufacturing things (bullshit) to convince people to play their game. And again I'm not stupid. I can tell when someone is fucking with me. I can tell by their behavior that someone has told them some bullshit to influence their opinion of me. And I'm sure most people can as well. And now it's happened at Amazon. A place that claims it is against such alienation. If we were allowed to record I probably could get sufficient evidence.
[j020sip] (score 2, diepte 4) It's not just "fuck them" most people would fuck someone up for the shit I had to go through. It's not normal to be disrespected to that extent #1. 
#2 it's nobody's job to put up with any disrespect. The way things are people have enough shit to deal with.
[j01cpaa] (score 2, diepte 1) I’m at 16 and I’m overnight AND weekend 💀💀
[izzjz18] (score 2, diepte 0) It is fun. I'm living my best life
[izwx6w1] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[j01p191] (score 1, diepte 3) Some of us like it for a totally different reason.
[j00jkse] (score 1, diepte 3) And the little kid shows his colors, surprise. What an embarrassment of a human being.
[j00kh0a] (score 1, diepte 4) Lol you ain’t tell me I had someone dick in my mouth you coward
[j00kl0a] (score 1, diepte 4) I know you live with your parents that’s ok bro
[j001n6o] (score 1, diepte 3) Lol don’t like get another job cupcake
[j0028lo] (score 1, diepte 2) We’re they given two extra days of vet or just one is what I’m asking thank you for the reasonable response to bro have a good night
[j00n0rf] (score 1, diepte 3) Two days.
[j011gkj] (score 1, diepte 4) Thank you I literally didn’t know
[j001z0e] (score 1, diepte 2) Lol bitch you think I’m clicking a link for your Reddit scrolling ass?
[j02ldua] (score 1, diepte 3) You are so fucking stupid
[j0tpjfd] (score 1, diepte 3) No you first 💀
[j002i1z] (score 1, diepte 2) We’re you given two extra vet days or just 1?
[j011f3t] (score 1, diepte 4) Nobody’s being given 2 extra days of met a week this is ludicrous idk any  fc where this happens ?
[j01k6s2] (score 1, diepte 5) Wow make sense please.
[j01wbu8] (score 1, diepte 6) You need to get it together buddy go back to school and come up with something more well thought out than wow make sense please
[j01wxwo] (score 1, diepte 7) Having read your comments, do you even work at amazon? Your childish remarks aren’t welcome here.
[j0206mo] (score 1, diepte 8) Have a good day
[izzc5wv] (score 1, diepte 0) So I used to live in another town. But after having an antagonist spread bullshit defamation about me I had to leave the town that I loved. I moved to a bigger city and started working here. However these antagonist kept following me. And now they're collaborating with particular people at Amazon to spread defamation against me. Some people in afe are already intentionally fucking with me. They then turn around to pretend to not understand why I'm frustrated as a form of gas lighting. Is there anything I can do???
[j01qe37] (score 1, diepte 3) F them.
[j020xh9] (score 1, diepte 5) Idk how the second part got emboldened but what I had to deal with is Not Normal. I don't think people understand..
[j02op1v] (score 1, diepte 5) True.
[izyw2lm] (score 0, diepte 1) https://youtu.be/OLpeX4RRo28
[j002coe] (score 0, diepte 2) I’m on suicide watch so kys lmao 🤣
[j002eta] (score 0, diepte 2) Lol with a picture of a cat
[j001lah] (score -2, diepte 2) So they gave you two extra days of vet not 1 ?
[j0018rg] (score -4, diepte 2) Yeah little bitch move out you’re parents fucking house and grow tf up when you apply for the job they tell you you won’t be paid for travel time to and from work your momma can suck my dick
[izy9oec] (score -4, diepte 0) 🥱
[izxglh9] (score -20, diepte 0) You don’t work 60 hours even with the extra day they add on at most it would be 55 hours unless you pick up vet make it make sense

