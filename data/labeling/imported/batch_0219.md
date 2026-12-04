# Label-batch batch_0219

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
Schrijf het resultaat naar `batch_0219.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: z86s40, 1hxicz3, asgvan).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD z86s40 ===
SUBREDDIT: r/Construction
DATUM: 2022-11-29  SCORE: 14  REACTIES: 49
TITEL: Winter heat tips for feet
POST (source_id=post):
What do you do to keep your feets hot at work? I Work outside and its winter and negative temperature outside and have already tripled and woolen socks. It doesn’t do much. Any tips please ?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iya1prq] (score 28, diepte 0) Merino wool socks
[iya4jnt] (score 27, diepte 0) Do not I repeat do not layer up on socks as it traps in the cold air and when they get wet from the sweat they stay cold and wet, only from experience, I honestly found just not thinking about it or doing extra steps if you have a second
[iya40r2] (score 17, diepte 1) Hello there! I am a bot raising awareness of Alpacas
 
 Here is an Alpaca Fact:
 
 Alpaca gestation last about 11.5 months. They live about twenty years.

 
 ______ 
 
| [Info](https://github.com/soham96/AlpacaBot/blob/master/README.md)| [Code](https://github.com/soham96/AlpacaBot)| [Feedback](http://np.reddit.com/message/compose/?to=JustAnAlpacaBot&subject=Feedback)| [Contribute Fact](http://np.reddit.com/message/compose/?to=JustAnAlpacaBot&subject=Fact)
 
 ###### You don't get a fact, you earn it. If you got this fact then AlpacaBot thinks you deserved it!
[iyaf9aj] (score 9, diepte 0) Change your socks throughout the day. Wet socks are your enemy.
[iya3eac] (score 8, diepte 0) I wear Autocastle 4000mAh Heated Socks.  I used their old ones, tried some other brand that sucked, then this season I have 3 pairs of these.  They last all day on green, probably like 8 hrs on orange (temp I use) then I have another pack ready.  I just wash them in the washing machine, not great for the wires bending as much but they last a couple winters until they break.  My feet were always cold all winter before I started using electric socks.
[iyb8546] (score 8, diepte 2) Well a heated sock doesn't carry enough amps and voltage to electrocute you.  A lithium battery could explode which I guess is a risk you take, although you also take that with your phone in a pocket.
[iyav1g5] (score 8, diepte 1) That slimy/sweaty cold feet feeling is the worst
[iyb2py1] (score 8, diepte 1) Truth! It's QUALITY over QUANTITY when it comes to socks in the winter. A good breathable liner and a phenomenal pair of wool socks have always worked for me
[iyazqqo] (score 6, diepte 1) I have to wear the thin liner socks underneath for me to get the maximum benefit
[iya3zne] (score 5, diepte 0) When I hunt in low digit weather. Insulated boots and alpaca socks are key. You want to make sure you do not wear cotton or cheap socks. Alpaca is best but merino wool is good too. They are moisture wicking. Moisture is your enemy if you are working in the cold your feet likely sweat cause then to get cold.
[iya72h0] (score 5, diepte 0) Chemical reactive toe warmers.  

Good socks help but don't wear mulitple pair or two thick a sock in your normal shoes/boots because you don't want to restrict the circulation in your feet, which makes it so much worse.  

If you have job you're stuck in the same area for a while, wool insulated snow boots are fantastic (Sorel with wool liner), if you can get away with using those. But if you humping stuff around, then you can't wear them--and probably don't need them either.

Also, I used to work on platforms that were exposed on all sides.  Anyway you can stop the wind helps a lot.  Put cardboard down on metal grates.  Put up a tarp held by paracord on a couple sides to cut back on wind.
[iyaf3qj] (score 5, diepte 1) Foot/toe warmer pads. They are a game changer
[iyai1n7] (score 4, diepte 1) Here ya go. Change the socks AND boots/shoes if you can.
[iyapeve] (score 4, diepte 0) What weight thinsulate are your boots
[iyb4oy5] (score 3, diepte 1) Damn, heated socks, we really have thought of everything
[iyaqppc] (score 3, diepte 0) Hot hands toe and foot warmers. Merino wool socks and if you have them, a second pair of boots.
[iyb05y8] (score 3, diepte 0) Don’t layer socks-it compresses your feet too much and restricts blood flow-hence cold feet. 
Just bring an extra pair of socks and change them out at break time-this way your socks stay dry.
[iyb2xjt] (score 2, diepte 1) I was down for the electric socks until my dad lost his leg do to an electrical burn that couldn't heal properly on his foot (lost his foot first, but the infection has already spread up his leg so they had to take his leg too)
[iyeozke] (score 2, diepte 5) I hear you - but AA batteries are 1.5 volts - give me one of those and a piece of aluminum foil and I can start a fire.
[iycjfeu] (score 2, diepte 1) Also, tight = bad! You want a somewhat loose fit so you don't compress your feet in your shoes. Compression makes bloodflow worse, and bloodflow brings warmth. Naturally not so your shoes fall off or anything, but don't overtighten your laces, and don't overstuff your shoes with layers and layers of socks.
[iybe54s] (score 2, diepte 2) Made the mistake of putting them thing on the bottom of my socks the first time I used them. What a long day.
[iyaoxxt] (score 2, diepte 0) Get insulated rubber boots (muck, bogs, Dunlop, etc), size up a half to a full size larger than you’d normally wear. Wool socks against your skin, and then either cotton socks or bama socks over top of the wool socks. The cotton wicks all the moisture out of the wool socks and keeps your feet dry, when they start to get damp and cold change out the outer layer of sock and they’ll stay dry and warm.
[iyare53] (score 2, diepte 0) Air flow, decent boots and one pair of socks.. keep moving
[iyb0jvo] (score 2, diepte 0) Insulated insoles can help, but make sure nothing clamps down on your feet at all. Even the smallest amount of pressure can restrict bloodflow to toes
[iyb1hn6] (score 2, diepte 0) Muck Arctic ST boots. Insanely warm, and still have a steel toe.
[iyb1lxz] (score 2, diepte 0) Its 90 percent about your boots. Get some bogs boots (or something like it) the warmeat ones you can find with a composite toe, ond some good socks
[iyb4gva] (score 2, diepte 0) Change your socks at least twice a day. Let the dry. Your feet get cold because they sweat. Changing socks and putting on a dry pair work wonders. If you really want, but them on the defroster vents in your vehicle for 5 minutes with the heat blowing. Get ‘‘em nice and warm before you put them on.
[iyb4ziy] (score 2, diepte 0) The monster Helly Hansen winter moon boots.
[iyb50qz] (score 2, diepte 0) Do not layer socks. Get insulated boots. Try a composite toe instead of a steel toe. 

There are chemical and battery powered warmers. But if you dress right you shouldn’t need them.
[iycfhqg] (score 2, diepte 0) Neoprene toe warmers. It’s scuba suit material that goes over your socks. Always come in clutch for the winter
[iycndi2] (score 1, diepte 1) Yep!  Wool socks (Merino is best for comfort but does little for warmth) with the thin 'liner' socks that are meant to wick moisture away.  It doesn't seem like they'd help, but they do.  You could try waiting to put on your work gear till you are actually going outside to work, and in extreme cases, have a spare pair of socks and boots to switch to at lunch time.  Make sure your boots are drying completely at night too!
[iycu2rc] (score 1, diepte 3) He’s not referring to electrocution - he stated heat burn (that wouldn’t heal). Electric socks certainly have enough juice to burn you should they malfunction. Not saying I wouldn’t wear then my self - but I understand what he’s saying.
[iyen7ds] (score 1, diepte 4) I had a sock that the coil broke on, could feel it sting a little but didn't leave a mark or anything.  I really don't think there is enough power to burn you with these like how you can't really hurt yourself with a car battery.  These are 3.7 volts.
[iyesuhp] (score 1, diepte 6) true, point taken
[iyahc8x] (score 1, diepte 0) My answer to cold feet is get in my truck and drive south until there not cold anymore. Lol. Over the years I had my fair share of cold feet, I feel you pain.
[iyaqclc] (score 1, diepte 0) I start by keeping my core temperature warm, layer up starting with a moisture wicking under layer then insulated pants lined hoodie and wind breaker jacket wool socks and insulated muck boots. My feet stay pretty toasty.
[iyb5psv] (score 1, diepte 0) Insulated work boots.  Wool socks (and don't forget the liner socks!)
[iybc8z0] (score 1, diepte 0) My feet (and fingers) freeze no matter what I wear. Eventually the boots are just holding cold air and my toes go numb, then it's pain and then my brain panics. Lol. I had heated insoles from Amazon that worked well but the heel was super uncomfortable and they only lasted about 4 weeks until one of the. Stopped charging. I have had some luck with heated socks on there though. Have a pair from last year that I've used a couple times this year when it was pretty cold and I was in a lift setting steel trusses. They are about $30-40 and have a little chargeable battery pack for each sock. Planning on buying another pair.
[iybcn0l] (score 1, diepte 0) I would wear thick wool socks. Also, trade your steel toe for a composite toe boot if you're able. Makes a hell of a difference.
[iybcug6] (score 1, diepte 0) Little Hotties toe warmers. I buy 3 of the 60ct packs from Costco. Keeps my feet nice and warm all winter. I would suggest a thin/medium merino wool sock. Typically when the body is cold, heat will start to leave the extremities. Make sure you are dressing appropriately for the conditions and don’t forget a beanie.
[iybferw] (score 1, diepte 0) This will sound weird but if you wear a belt consider suspenders or overalls. It worked for me - not having something cinched around my waist that affects blood flow has helped my feet stay warm.
[iybnxll] (score 1, diepte 0) Check out the boot brand (Baffin) who stand on snow all day helping people on to ski lifts. I have a pair and I never get cold feet.
[iybozkv] (score 1, diepte 0) Don’t get calorie deficient or dehydrated. 2 pairs of boots so you can rotate from day to day. That way they dry completely. Merino blend socks. Change them at lunch time. Quality long johns. Gaiters help a lot. Nothing tight. Tight boots kill feet. If your feet get cold warm them NOW
[iybwqht] (score 1, diepte 0) A nice warm pair of boots and wool socks.
[iyc3037] (score 1, diepte 0) 20 pairs of socks
[iyccpgy] (score 1, diepte 0) Remember moisture is the enemy. Not the cold.
[iycidfn] (score 1, diepte 0) My friend turned me onto these things called Hot Sockees, which are basically just little neoprene toe covers made of wetsuit fabric. Changed my entire winter construction experience--no more frozen toes! Especially when paired with merino wool or other warm winter socks.
[iye18t2] (score 1, diepte 0) Get a good pair of heavily insulated boots. Save those for especially cold days. Thick wool socks help too if it's in the negatives I'll pair the warm boots with warm socks but rarely need both
[iyktqad] (score 1, diepte 0) double/tripled socks only work if the boots are oversized. Insulation only works when there is pockets of air trapped in between.
[iybby05] (score 0, diepte 0) Put plastic bags over your socks.

=== THREAD 1hxicz3 ===
SUBREDDIT: r/Plumbing
DATUM: 2025-01-09  SCORE: 96  REACTIES: 49
TITEL: Best Insoles for Plantar Fasciitis... Need a good rec!
POST (source_id=post):
I'm on my foot most of the day and I get really bad Plantar Fasciitis pain, especially in my left foot. The pain is getting unbearable, especially in the morning. Should I go with Dr. Scholl's, or do you have other thoughts?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n4934fg] (score 22, diepte 0) Seems like Stride is getting a lot of love these days? Maybe check them out?
[m69bvcs] (score 18, diepte 0) Do NOT use Good Feet Store. Have some custom made through a podiatrist. Trust me.
[m6itkj1] (score 11, diepte 0) love
[m69izaz] (score 7, diepte 2) its generally a scam, youll pay for them to give you something you can get from a walgreen dr scholls machine.   
dr scholls is okay at best i wouldnt recommend against it because its easy. 

i wear hokas all day every day due to my PF i also have to stretch regularly to keep in in check, PF is 100% unique to everyone theres no clear cut "this is what you should buy" answer. go to a specialist and get what they recommend. 

hokas are my everyday wear, in the army i had carbon fiber arch supports for my boots. very rigid and made my feet hurt but stopped them from seizing up not being able ot move around

also pay attention to how you sleep, i used to sleep on my stomach with my feet outstretched so when i stood up my tendons (i think thats what it is) didnt want to stretch into the standing position because they spent the last 8 hours pointed out. i now sleep on my side and almost never had PF issues
[meq7hdk] (score 6, diepte 0) I really like my Stride Soles as well. They sold out of the colors I wanted, but still been helpful for my plantar fasciitis
[m69ew1b] (score 5, diepte 0) Plantar fasciitis sucks….. Common to have months of pain.
1.  Step 1:  quality shoe or boot.  I love my meindyls.   Inserts are useless in shit footware.  I find the factory insole quite good in this boot and they sell replacements.  There are other good companies.
2.  Inserts if you need more.  Studies show that cheap OTC insoles will be equivalent to spending hundreds on custom insoles over 90% of the time.  The insole will have to match up with the footwear and feel good on your foot.  Bring the footwear  into the store with you.  There is no precise formula here.  Every foot is different.  You will probably have more luck with good fit going to a specialty store that actually knows how to fit shoes/boots, or a durable medical equipment place with the same knowledge.
3.  Stretch that plantar fascia multiple times daily.  Some people benefit from doing soft tissue work on the arch too.  
4.  Long term:  If you’re fat, drop the weight.
5.  If you faithfully execute the above for months and are not starting to get improvement, then it may be appropriate to consider more aggressive treatments and custom insoles.

Good luck!
I am a doctor and don’t consider this formal medical advice.  I’m american so I have to say this because there’s too many sue happy bastards out there.
[m6apsxd] (score 5, diepte 0) I'm a podiatrist. I recommend Superfeet insoles to my patients. If those are not supportive enough, a podiatrist can make you a custom orthotic.
[mfw50dq] (score 5, diepte 0) Hello, Dr. Cartun MD here. I would not recommend Dr. Scholls. Unfortunately, they are made with flimsy materials and will not last more than a month with every day use. Furthermore, they have lackluster arch support and not much of a heel cup.   
  
I would like to personally recommend my company Stride Soles. We are a digital podiatry clinic allowing patients to get top notch orthotics from the comfort of their home via our 3D scanning app. We have orthotics specifically for Plantar Fasciitis, which have a cut out in the Plantar Fasciia area for maximum comfort.
[mg4d96l] (score 5, diepte 0) Have you tried Stride Soles? I got a pair for my wife and she loves them. There is an app for foot scanning that is the same as you'd get at the Podiatrist, just at a OTC price.
[m69kh7j] (score 3, diepte 2) They are off the shelf insoles. I had mine made through my Kaiser insurance and they are phenomenal.
[m6arjdi] (score 3, diepte 1) I was recommended superfeet and hoka by my foot surgeon when I had ankle surgery. Superfeet blue are fantastic.
[m6afmwl] (score 2, diepte 3) Kaiser made you custom orthotics?
[m6aftmv] (score 2, diepte 4) Yes. My podiatrist referred me.
[m6ai2gg] (score 2, diepte 5) Nice, all I got was a  shot of cortisone in the heel that I'm still not mentally over. Like hey buddy come over here and step on this nail, well aren't you going to use some numbing? Sure you just think happy thoughts and look over there and then OUCH.
[m6e0j23] (score 2, diepte 2) I second this - i had disabling PF for a couple of years, and it didn't start relieving until I started taping. I found a YouTube video, bought the tape, and did it for about a month. This, along with better footwear, allowed my PF to heal, and now, aside from slight flair ups when using new footwear (you don't know until you try new footwear , sometimes they are good, sometimes not) i have been pretty pain free for the last couple of years. When I was in the midst of that couple of years, I tried EVERYTHING - inserts, footwear, braces, painkillers, socks, pads, stretches - i stopped short of getting steroid shots. Taping, wide Merrills or Clark's and being proactive when I feel a flair up is the only thing that really helped.
[m6a4tel] (score 2, diepte 1) Thanks Doc.  I appreciate your willingness to share your insight.
[m69xnk9] (score 2, diepte 0) My doctors recommended spenco.  Available at amazon here :  https://a.co/d/45K1Dc7
[m6ac3gw] (score 2, diepte 1) Also yoursole.com sells cork insoles if you have shoes you love but don't want to get rid of yet.  They are basically like Birkenstock's sole.  I bought some recently after having a few years of PF and they completely eliminated my foot pain.
[m6aqvms] (score 2, diepte 0) I cured my Plantar Fasciitis with a set of foot braces I got on Amazon for like $30. I wore them every night for about 2 months and it honestly cured it. They took a little while to get used to, but it was well worth it. Might be worth a shot for you. They were similar to this:

https://www.amazon.com/gp/product/B0C2Z3KJSK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1
[m6asj4a] (score 2, diepte 0) Copper fit balance insoles helped mine. Stretching and exercise cured it. Now I have a bunion I'm working on. 

Mske sure you have the right sized shoe. Too many people wearing too small of a shoe.
[m69c2b8] (score 1, diepte 1 OP) Why is that?
[mqtbvow] (score 1, diepte 6) I just got a shot last week for the plantar fasciitis.  The doctor offered me the shot and in less than 60 seconds sprayed a numbing solution, pulled out a one inch baby needle and just slowly pushed it sideways, all the way in.  I honestly did not feel a thing!
[mqwm2st] (score 1, diepte 7) Maybe my Dr just doesn't know what she is doing. Because it was not the first cortisone shot I have received but it may be the last at least with that DR
[m6f6qmf] (score 1, diepte 1) Disagree. Good Feet arch lifts helped me more than custom orthotics.
[m69pdgs] (score 1, diepte 1) I'll add that once it is bad, it is harder to make go away. I only began to have relief after taping my arches (leukotape). A podiatrist did this the first time and it completely destressed my arch. This allowed them to heal. It took me a bit to get the taping down but there are good videos on youtube showing how. A tape job would last 2-3 days and I would take it off in the evening for the skin to have a break, then retape in the morning. After a month or so, I was good enough with arch support. Good luck
[m6ao3us] (score 1, diepte 1) As a former sufferer, you are so right when it comes to stretching. You could better describe the stretch than I could.
[m6beqkr] (score 1, diepte 1) number 4 ... GRRR!
[m6xz8an] (score 1, diepte 1) You did  it mention the boot or scraping.  Those are really pretty big omissions.  I’ve had PF a few times in my life.  The above suggestions did not help me one bit.  The boot and raking were the real fixes!

PS, going barefoot for six months fixed my PF years after my first episode.   Not every e can get away with bare feet however!
[m70gbc9] (score 1, diepte 2) I could write pages of options for the OP.  The point was to give them some of the basic, cheap, building blocks for treatment without dropping hundreds on treatments (at least initially) that may not be necessary.
[m69o4jk] (score 1, diepte 0) Have you seen a doctor? I thought I had plantar fasciitis and would just deal with the pain. Until it got unbearable. I went to the podiatrist and he said it was gout.
[m69o9ye] (score 1, diepte 1 OP) Did he give you any insoles?
[m69q2do] (score 1, diepte 2) No. He gave me oral steroids to deal with the immediate flare-up and that worked very well. Then I bought good quality, supportive, athletic shoes and that is a little bit helpful when I have a flare-up. Mostly I have modified my died to avoid gout foods, and started getting regular exercise. I rarely have flare-ups now.

There are medication to help with chronic gout, but I'm not on any.
[m69qnm0] (score 1, diepte 0) Mount strength from Amazon... don't get ripped off by the foot clinics
[m6aa001] (score 1, diepte 1) that's the name of the company?
[m6b9tms] (score 1, diepte 2) Easyfeet
[m6b1hwy] (score 1, diepte 1) plus one for Spenco, their slides are awesome
[m6a8t6r] (score 1, diepte 0) Just start wearing BIRKENSTOCKS.
They have shoes not just sandals.
[m6ab8x2] (score 1, diepte 0) I am wearing OnClouds and these have done great things for my feet. Great arch support and feet are fresh all day. One thing to check and I thought BS when an employee told me this, is to get your width checked. Getting a wide shoe has made such a difference in my foot soreness I can't believe it. Wide OnClouds have really been an amazing combo
[m6adh3k] (score 1, diepte 0) Keep a water bottle in the freezer and take it out first thing in the morning and roll out your arches on it. Hurts so good.
[m6agnqn] (score 1, diepte 0) Powerstep Pinnacle
[m6ahmpd] (score 1, diepte 0) I have plantar fasciitis and I switched to new balance 990 V6 shoes. The one made in the states with extra thick soles. My plantar fasciitis disappeared in two months.  I get new shoes every 8 months or so. They are expensive but given that I am on my feet all day totally worth it. 

Don’t buy them at a big box store since they are not the same shoes as are sold in an actual new balance shoe store. Made in USA only. 

Since they are so expensive I always put them on my bday and Christmas lists.
[m6ahyb2] (score 1, diepte 0) I bought Good Feet supports in 2012 and I’m still using them now. They work great and they solved my problem.
[m6ait98] (score 1, diepte 0) Brooks Adrenaline or Glycerin models are highly supportive
[m6ao9di] (score 1, diepte 1) Brooks beast is better.
[m6aji3s] (score 1, diepte 0) If you go for orthopedic inserts, make sure to get a well reviewed shop to make them. 

If you decide on store bought, don't get the "cut to fit" insoles. They are krap. Get the ones that are 3/4 length. If you need to, use double sided tape to keep them in position. I have to change mine every 3 - 6 months because my requires i walk a lot. I wear Sketchers shoes almost exclusively. They start out with pretty good support and the insert makes them great. I have very flat feet and many of the Sketchers have extra wide sizes.

Streeeeetch your calves. Leeann against a door or wall, One set feet flat on the ground and a set for toes curled up. 

Be careful about your ankles. When my feet hurt I tend to walk with my feet curled left or right. That is a great setup for a sprain. And that starts another whole set of problems. 

It does get better. Keep the faith.
[m6an6o0] (score 1, diepte 0) If you haven't seen a podiatrist yet you probably should. What has worked for me is Super Feet insoles. My podiatrist recommended them about 8 years ago and I've been using them ever since. I use the black ones. I just replaced mine this week, they cost about $55 on Amazon. Of course, each person's pain is different and may need different support. Super Feet are not super soft, but they do provide a bit of heel padding and arch support which makes walking pretty much pain free for me. You could also try rolling your foot on a frozen water bottle to help relieve inflammation. Only walk barefoot when absolutely necessary. Good luck.
[m6ckfi7] (score 1, diepte 1) I second this. I had bad PF for almost two years. Was advised to use Superfeet and tried them. Have been using them for almost 15 years and have not had pain since.
[m6asyxl] (score 1, diepte 0) Sit down, put tennis balls under your feet and run them heel yo toe and back repeatedly for a couple minutes a few times a day. Made mine go away
[m6xzlou] (score 1, diepte 1) Excellent suggestion.  Combine this with the boot and even the worst case will disappear.
[n2fi9iy] (score 1, diepte 2) Sadly, this will not make "even the worst case" disappear. I've been struggling with PF for almost a year, had shockwave therapy, physio, IMS, stretching, exercises, rolling on ball, insoles, good quality stiff boots, cushioned shoes recommened for PF, etc. The only thing that brings relief is taping. If rolling on a ball is all you need to fix your PF then you are lucky and you must have had a relatively minor case.
[m6b05fl] (score 1, diepte 0) Op,  check into shockwave therapy.  It cured my plantar.  I tried everything else with little relief(insoles, steroid shots and rehab)
[m6b10cs] (score 1, diepte 0) For me, relief came not with inserts for my work boots, but with a combination of 2 things which would provide months of pain relief after a week of diligent adherence. 1- ice the arches with pressure, I would freeze a bottle of water with smooth straight sides [Sparkling Ice bottles are perfect](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi5.walmartimages.com%2Fasr%2Ff19a0c4f-cafa-482a-b41c-e92e13f2009c_1.e1c2c73dc78c58be94363b08d798abaf.jpeg&f=1&nofb=1&ipt=939f3799857fe3e5dea7ced77c98e8a1456f4a4afbfbc24ce9b52a50f3dd4179&ipo=images) and roll my foot applying pressure until I could not bear the cold, then switch to the other foot or take a break if it did not require the therapy. I would do this two or three times each evening between getting home from work and bedtime. 2- Buy a pair of [Spenco slides](https://www.amazon.com/Spenco-Kholo-Sandal-Carbon-Pewter/dp/B01DXIQID8?dib=eyJ2IjoiMSJ9.XX56Kyv6lFGeK4kjJh3IbjAu9_M0u949Lg90ipbCT9WiTFdojrWbIWEmoiBHwWoT01-5oKxh8oiMS-te4bu_6gFFR31o81IyqObKcuKgjahm3JgGce0lL-mganTKgzHueYuXb3PBoQWRDxqbPEtZ-ByzvwjRdLciX76IkAombNt8rlCsuHRbkNvoDGe5huLhWW_FXdZrJhIe_uFM1k1hzPiPcbx7JegZOaXHfOirBwCCBfnrCEEPqjKh9zP6b2J0dqtGDwtBEdV9gkemD-43fA3ATSeiep01tB2nPJ0M6rtN1vCcuRSHb-GW2Y0ifaRhNw2H2PL_4YxuKE_xyT4Tx2AD2RCgn3dfXwbcEEFj0CEvH8S-8ZQ2y1S_DmZssYxeQ3oKC6BMVjR-elyQUssdAENTX6FgXZ4k5jw4EiBP3QqTTr1_VdzrlF-NbmWbo19y.cokHDWOiB0-C3adtq2AjryDBwRH0yrKUm6zwV_bWhCQ&dib_tag=se&keywords=spenco+slides+for+men&qid=1736459661&sr=8-5) and wear them around the house and anytime you go out and don't need specific foot wear.

Do make sure to get quality work boots, but IMO don't get sucked in to spending the ridiculous $$$ they want for insoles to treat plantar fasciitis.
[m6b56b7] (score 1, diepte 0) I had awful pain. Got so bad I had to go to the er thinking I had broken my foot or something.

I was able to completely resolve it with wider shoes. I did get insoles ( here is the one I got Footlogics 3/4 Length Orthotic Shoe Insoles with Built-in Raise for Ball of Foot Pain, Morton’s Neuroma, Flat Feet - Metatarsalgia (L (Men's 10-11.5, Women's 11.5-13) https://a.co/d/blXF5xp)

And it helped some. But getting extra wide sketchers shoes with better arch support helped way more. No more pain at all now.
[m6bebrr] (score 1, diepte 0) go to a podiatrist and get a custom made orthotic insert.

  
I had agonizing plantar fasciitis. It just showed up one day and stayed for a long long time until I got the orthotics, then it disappeared a week later and has never come back.
[m6bhkok] (score 1, diepte 0) I had it. It sucked. I have high arches and one was basically caving in. I got green superfeet insoles. And I got the soft boot to sleep in. It has to be a soft one. It keeps your ankle at 90 degrees all night. After a couple weeks I was fixed. This is after 6 months of all kinds of stretching and all types of bullshit exercising that the doctors told me to do.  It was the fucking boot that fixed it.
[m6d4b1o] (score 1, diepte 0) Insoles work wonders. I have some in my boots and all my pain has went away
[m6f6f68] (score 1, diepte 0) I had a foot doctor make a custom orthotic, it was ok and helped. But the arch lifts from the Good Feet Store made all the difference. They aren’t cheap, but they’re worth it in my opinion. For me losing weight, stretching my legs out and rolling a frozen 16 oz in plastic coke bottle helped me as well.
[m6fqkho] (score 1, diepte 0) PLEASE READ EVERYONE WITH PLANTAR FASCIITIS.  

I had this for over a year the first time. Couldn't get rid of it. Sleeping boots, foot stretchers, excercises, rolling my foot on frozen waterbottles. Etc.....

Went to the beach and walked on the sand off and on for a week on vacation. On day 4 it was gone. I mean gone. Wondered for 2 years if it was something about walking on the sand barefoot. I say 2 years because that's when it came back. I had it all week and on the weekend I went to a lake nearby that has sand beaches since I wasn't on vacation. I walked barefoot on the beach and played with my dog for about an hour each day after work. By the next weekend it was gone again. 

I have done this 3 times in 10 years. 

I don't know if it's because the sand pushes on every inch of your foot. Massaging it, or what. But I just want to throw this out there. Because if it works for anyone else that would be awesome.
[m6is0mn] (score 1, diepte 0) About 15 years ago I went from wearing cheap boots to expensive boots at work. I don't think I have plantar fasciitis yet, but man did my feet feel better. I went to a podiatrist about 3 years ago and got insoles from her. They're not custom, were only a little more than the Dr Scholl's custom insoles, but were a lot more comfortable than them. Last year I started wearing Hoka shoes and unless I'm just standing still for long periods my feet have been feeling pretty good.
[m6jm36c] (score 1, diepte 1) I also went with them and have had a great experience so far... I was between them and Upstep, but ultimately decided that the phone scanner was more accurate and convenient than waiting for some foam box to arrive.
[m6oagjx] (score 1, diepte 0) Try Salomen shoes if you can. Only thing I wear now.
[m6trqww] (score 1, diepte 0) Hey

I know EXACTLY how you feel. 

I went for years undiagnosed. Went to a pediatrist and they made a mould. However, they now sell them generic brands. 


Go to Amazon. 
Buy 1/2 length medium support to start. 

They’ll take about 3 weeks to start to work. 

If you run, (or wear trainers) buy trainers that you can remove the insole fully. Then buy full length orthotics. Use the insole as a template to cut the orthotic. 

You don’t need to high brand but you do need the support. Avoid soft foam. You need them to push the arch up. 

Buy several pairs. You can try different ones. One for each pair of shoes.  You never have to mess around changing them. 

Don’t worry too much about the best. Just buy some and get them in. 

I’ve had many makes. Price does not match quality.
[m6v25c3] (score 1, diepte 0) What have you tried to date?
[m6zivof] (score 1, diepte 0) WalkHero insoles from Amazon worked for me
[m70xax1] (score 1, diepte 0) Dr Scholls are the best I’ve found. Super soft foam sloes on my boots are important too.
(4 reacties met lagere score weggelaten)

=== THREAD asgvan ===
SUBREDDIT: r/USPS
DATUM: 2019-02-19  SCORE: 0  REACTIES: 49
TITEL: If y’all could just go at a steady pace today wouldn’t have sucked. Everyone who drags their feet to dip into V time needs to just do the job and not try to play games. Understand this is a 40 hour a week job not a job that guarantees OT
POST (source_id=post):
And what I mean by that is you need allocate your money as if you only make 40 hours instead of relying on OT.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eguef5h] (score 10, diepte 0) No reason to ever go above and beyond or kill myself rushing because I just end up being sent out to help others when I get back.  So I end up doing more work for the same or less pay.

Also no point in destroying your body for no reason.  We have a carrier in my office who is GOGOGOGO all the time and he has had multiple surgeries on his knees / shoulders etc. And is now in constant pain.   But hey he usually gets to go home an hour before me everyday so totally worth it.
[egu8wx3] (score 9, diepte 0) the way the routes are designed, half the days are easy and the other half you have to kill yourself to make time. its dumb as hell. the time given to carriers with all this amazon needs to be looked at much better than it has been.

&#x200B;

you cant assign a blanket amount of time it takes to deliver a parcel, when in city areas you step out of the LLV at the mailbox and drop the parcel at the door, but in rural areas, every fucking driveway is .499999 miles long with 2 dogs and mud.
[egu9d3b] (score 9, diepte 0) Spoken like a true supervisor.
[egu8i4n] (score 8, diepte 0) Then how about management stops yelling at people that are actively trying to finish in 8. Or don't yell when medical emergency issues come up.  Or don't yell if a carrier goes over by an hour because there was advo and third bundle and double average dps.  But management says there is under time and gives extra anyway.  Then yells when you go over 8....


Gonna say.  Those people dragging feet to slow down.  Aren't doing it for overtime. They are doing it because so many of these managers wouldn't qualify to manage a McDonald's.
[egu9wtk] (score 8, diepte 1 OP) I’m not even getting at the times they give us or anything like that. I simply just want my coworkers to do their job at a steady pace instead of trying to drag out their route to the point they need help.
[egubltz] (score 8, diepte 3 OP) Ha maybe by name I’m an assistant but we work like regulars who get a pivot every day and then have to help people. Which is part of the problem, so many more CCAs would be converted if we followed the rules.
[egus89u] (score 8, diepte 2) I ask this respectfully: how did you come up with the idea that delivering mail is a 'team effort'?  You've been doing this a short time, right?  Jacob6875 is absolutely correct- the reward for hard work is MORE work; the entire system is backwards, and that's why games are played.  It's sheer self-preservation, something someone learns early on, if not after their tenth plus year.
[egu9uhg] (score 7, diepte 0) it takes what it takes. kick rocks
[egubqmt] (score 5, diepte 1 OP) Same and that’s why I’m mad about it. I’m still a CCA and I bust my ass daily because that’s just how I work. I can’t understand people who drag ass because they think it’s getting back at management. I understand fully the job takes what it takes but I personally don’t agree with people going slower to drag out their route.
[egucsqa] (score 5, diepte 0) Some life advice:

Trying to control the behavior of other people is a fruitless endeavor that's only going to make you more miserable. Source: Was married to an alcoholic for 5 years. Different context, but the same core concept applies.  People are not going to do what you want them to do. They just aren't. 
This is hard to do as postal assistants, as others behavior will effect us. But we can always choose how we respond.
[egu9i4t] (score 4, diepte 1 OP) While I 100% agree with you about them pushing 8 when it isn’t possible, trust I’m a union guy forever and I understand the battle. But I also see regulars and CCAs go as slow as possible to get over time and brag about it. People with your mindset I feel go too far the other way while management obviously tries to push too far the opposite way. That’s why I’m saying if we can all just do our jobs instead of fucking around we would work in a well oiled machine. As much as management pushes us there are plenty of regulars who play with management. 

EDIT I’d like to add “getting back at management” only hurts your fellow employees. They aren’t the ones staying out until 6-7 when they just want to get home.
[eguaou3] (score 4, diepte 2) If management would let me do my job with out yelling, I would be on your side.  I'm turning in an 8 hour medical note tomorrow to help mitigate the bullshit. *Shrug*

The station I ended up in when I converted makes me regret converting.  Being an overworked CCA at my old station was better.  They just didn't have anything open on the residual list.
[egu9su7] (score 3, diepte 1 OP) Nope just a frustrated CCA watching people drag ass in routes I know are short. I’ve working in 2 offices so far and it happens in both. I don’t think it’s wrong to expect your coworkers to do their job. It’s the same thing as a group project in school
[egubvep] (score 3, diepte 5 OP) I understand this and I do follow the rules both good and bad for the office. It’s the people who break the rules to go faster and slower who are the problem. Skipping lunch and breaks everyone tells you stop. Taking 15 minute breaks for your 10s and everyone says good job. It’s just aggravating
[egup1ic] (score 3, diepte 6) The thing that rural does a lot of to help with time that aggravates me is fingering mail while driving. 


It's basically the fucking definition of distracted driving and is extremely dangerous. I've shadowed with 3 rural carriers and they all do this. Accelerate like madmen from box to box, while fingering the mail and looking for packages, sometimes scanning SPRs, and then slamming on the brakes at the next box. 


It's the least safe driving I've ever seen. I hope I never do my job like that.
[egu9yfv] (score 3, diepte 1 OP) Exactly, no more and no less. A fair days pay right?
[eguam64] (score 3, diepte 2) And it just so happens to take until management sends CCAs to take half my route and get my slug ass off the clock.
[eguslr4] (score 3, diepte 2) Absolutely specious phrase; you think the station manager or supervisors are working deligently while we're on the street?  Shit, we didn't have something as simple as rubber bands for months, and the bathrooms looked like something out of Bangladesh.  Couldn't even get a 3982 printed out because they were so hard at work. /s
[eguaub0] (score 3, diepte 0) Well, there's all kinds of situations.  Me, I bust my ass and go as fast as I can every day, mostly to make up for one very slow carrier.  I would like there to be more balance, but no one in management can touch the carrier for their pace, they know the rules and refuse to go faster.  A larger office would absorb it, but in my small office it very definitely translates to me being pushed to my limit every day.
Still, i don't resent it.  I enjoy the challenge, and ultimately the overtime.  In any case, the standards for speed, if there are any, are very lax.  The postal service does not promote based on merit, and this is one of the results.  Just have to take the situation as it is.
[egudjmr] (score 3, diepte 1 OP) You’re right, I was 100% venting with this post, I do mean what I said tho. Today was just bad since I got yelled at for getting back late when I had finished my route and was helping someone else. The reg I went to help just laughed and told me not to worry not understanding that my hours are at stake when he is untouchable
[egubogp] (score 2, diepte 4) Follow the rules. they’re there for a reason
[eh00r35] (score 2, diepte 15) They also tell you to curb your wheels in a flat parking lot, kiddo. Appealing to USPS authority is worse than your pitiful observation of reckless driving. Be more mad.
[egui0fm] (score 2, diepte 0) You said it. And we need to attempt all signature packages and not sign for anything. I signed a few in December but I'm done with that business.
[egupe51] (score 2, diepte 0) This post seems to be getting downvoted but I agree with what you're saying. 


Call me old-fashioned, but I believe in work ethic and an honest day's pay.
[egvcj4e] (score 2, diepte 0) Yeah, cities kind of suck for that.
[eguaotl] (score 1, diepte 2) It isn’t a group project. You are an assistant. you are there to help, not whinge.
[egyya0f] (score 1, diepte 7) Spoken like a person who takes 13 hours to do an 8 hour route.
[egzke3f] (score 1, diepte 9) Then you're needlessly admonishing people for doing their job quickly.

Simply because you're biased due to tragic circumstances doesn't mean everybody else is driving recklessly.
[egztmuk] (score 1, diepte 11) "Safe" is subjective, and if you truly cared about being safe, you wouldn't drive a single minute more in your life -- let alone active engage in a profession with the prerequisite of doing it for a minimum of 4+ hours daily.

In addition, you were likely sitting in the back of a 30+ year old LLV going 10-15 MPH on average between boxes. You're exaggerating the severity of risk by fingering mail, mitigating the effects of experience, and over-embellishing your ability to distinguish any real danger from the back of an LLV from a perspective that doesn't give you a field of view to speak of whatsoever.
[egzwrpt] (score 1, diepte 13) Of course I'm going belittle the opinion of someone new who criticizes something they don't fully understand. Poor posting isn't worthy of praise.
[egvhmg1] (score 1, diepte 2) I hear ya. I have a couple "problem children" keeping me busy right now(FTR, PSE and management alike). I wish they would get with the program. Maybe they'll get it together at one point, maybe they won't. It does me no good to get spun up about it, though I still do sometimes.
[egui5gk] (score 1, diepte 0) This is why I love my station lol. Mutual respect all around, we all work together to get the job done.
[egus8c6] (score 1, diepte 0) If this is just a vent, vent away.  Otherwise, might as well wish for world peace as that would happen at the same time...along with hell freezing over.  I just became a custodian in the same office I was a carrier for 17 years, and 7 as a clerk before that.  No more worries about that slug on XX route and having to go help him/her everyday.  Or my sub who will not deliver certifieds on the route.  Nope, just push my broom around and smile.

Seriously, some carriers (people) are like that and will not change.  They get help everyday (or get the V time), so why should they stop.  This isn't in defense of the slugs (term used in my office) but their reasoning.
[egusg0g] (score 1, diepte 1 OP) I know. And I expected backlash but I’m surprised at the overwhelming amount of people who support carriers like that.
[ehcx5h7] (score 1, diepte 0) I have absolutely no sympathy for management crying about too much overtime.  If they want 8 hour days then have 8-hour routes.
[ehcy7gt] (score 1, diepte 1 OP) Dragging ass doesn’t effect management, it affects CCAs who just want to go home  if you go out there and it takes more than 8 hours because there is that much volume that’s fine but on light or regular days it’s not ok
[ehd10d4] (score 1, diepte 2) If these people are truly dragging ass then management has ever incentive in the world to catch them and they will. Enjoy your ot.
[ehd143u] (score 1, diepte 2) Furthermore have you considered that maybe some of these routes can't be completed in 8 hours ever. We have a few of those at our station.
[ehd1ufw] (score 1, diepte 3 OP) I’ve done every single route in the office. I know exactly what they take
[ehd2xrg] (score 1, diepte 4) Well there you go.
[eguoc9y] (score 0, diepte 2) City carriers suck for this.
[egzrbzz] (score 0, diepte 10) I was speaking to the three I have shadowed with. 


They were absolutely reckless. 


Distracted driving is not something to fuck around with. 


I have no problem with them doing their job quickly. I want to be quicker as well. But I want to be quick while being safe. And the three I have shadowed with were not safe.
[egzu789] (score 0, diepte 12) 1 was in an LLV but the majority of her route is highway. 


The other 2 were in PoVs. 


Anyway it doesn't matter. I gave my opinion, which was'nt even directed at you, and you're trying to belittle it. I'm done with you.
[egzyufe] (score 0, diepte 14) I understand safe driving practices, which is all I was commenting on. 


Being new has nothing to do with it. I was even told in every step of my training "don't finger the mail while driving."


Anyway, fuck off.
[eguaouz] (score 0, diepte 0) Everyone knows that if you don't put at least 12 hours on the clock daily then you're managements little bitch runner. Thems just the facts.
[egup6f0] (score 0, diepte 1) I'm not saying people should rush, but I would personally love to see less complaining about helping others. 


It's supposed to be a team effort.
[eguszb7] (score 0, diepte 3) Yes I am new.


To me, if I have to help someone who is slow, there is a chance neither of us will be out past dark. Being out in the dark becomes a safety issue on many levels. So, if I help him (or vice versa) finish faster, maybe he won't be out past dark. Otherwise, there might be that one poor guy out until 8 o'clock, trying to deliver Amazon, bitter because no one was sent to help him. 

Also, I have 9 years time on Active Duty in the Marine Corps. It is part of our culture that basically every task is a team effort. If one person suffers, we all suffer. 


Maybe mail shouldn't be a team effort, but my mindset is that it is. 


And in terms of getting more work, I also don't understand not being ok with this. We're getting paid for that work, and in the case of the city side, getting overtime past 8 hours. Of course, if you're working 12 hour days EVERY day, then you're not spending time with your family, so there has to be a balance. 


The only people who work for free are rural who don't finish their route in evaluation.
[egz5o3u] (score -1, diepte 8) I'm definitely not the fastest, but I'm brand new. 


I'm trying to be safe. I've been in one major car accident before, and have a TBI and PTSD from it. Once is enough for me, thanks.
[egup3ec] (score -1, diepte 3) Username checks out.

