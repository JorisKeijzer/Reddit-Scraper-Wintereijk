# Label-batch batch_0316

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
Schrijf het resultaat naar `batch_0316.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: e57i6r, 13jy1kj, 3v5p8v, 3fh844).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD e57i6r ===
SUBREDDIT: r/travel
DATUM: 2019-12-02  SCORE: 4  REACTIES: 39
TITEL: Does hiking shoes really help city walk foot fatigue?
POST (source_id=post):
I'm about 20 lbs over the "ideal weight" for my height. Sometimes when touring a city, after walking a whole day (20k-30k steps according to my phone), the bottom of my feet area bruised, causing me to limp the next day. This is especially true if I carry a 15 lb back pack. Different shoes bruise my feet in different spots. So far, my solution is a cushioned pair of running shoes, and use Dr Scroll's insoles for extra padding. If If my feet get bruised too much, I'd take the insoles out so the next day I'd bruise a different spot instead.

I heard somewhere that a good pair of hiking shoes would help. Is this true? Do hiking shoes have extra cushioning that running shoes don't, so it it would bruise my feet less?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f9i6qkh] (score 6, diepte 0) Having some proper custom made orthotics would probably help if you’re doing that much walking and bruising.
[f9i7i6q] (score 3, diepte 0) Having good shoes with support, as opposed to flat shoes makes a big difference. You don't necessarily need or even want hiking boots for that.  
 
Be careful on the insoles you use, some can be detrimental to long-term foot health.   
 
Generally, just having supportive shoes, and getting used to walking a lot will do the trick. I've never had bruised feet before from walking, I don't think being 20lbs overweight is the issue related to that, you might have less average shaped feet which need a custom shoe for, but first, try walking for 4+ hours a day for a few weeks and see if you get used to it, if you are not used to walking hours a day every day, then ofc you will not be used to it and have issues.
[f9i88wa] (score 3, diepte 0) Darn Toughs are the hiking socks you're looking for. Very durable and have a lifetime warranty. As for shoes, I'd recommend finding out exactly type of support you need (more cushion, better arch support, a wider toe box for swollen feet, etc.) Used to walk roughly 50km a day (every day) and I learned there's a lot of little things you can do to protect your feet if you're carrying too much weight. Pay attention to your stride and see if you bounce upward with your steps rather than simply move forward. Once you've identified the 'problems' you can correct some and appropriately treat others without spending too much money frivolously
[f9i7mb9] (score 2, diepte 1 OP) Just Googled them, they're like $400 from running stores, are they the ones you were referring to?  Fortunately, I don't walk and bruise that much, only when I travel, maybe once a year, and 3 days out of each travel week would be "walking days".
[f9ikoq9] (score 2, diepte 11 OP) Thanks again
[f9icx20] (score 2, diepte 2) Depending on your insurance situation, they might be free. I got them from a podiatrist and it cost me a $35 copay. Your situation sounds like a good thing to discuss with a podiatrist regardless.
[f9iedw3] (score 2, diepte 3 OP) Thank you for this, I really appreciate it.
[f9jc1gj] (score 2, diepte 2 OP) I agree, I live in the suburbs where I drive everywhere, and have a desk job.
[f9ib6rj] (score 2, diepte 3 OP) Thank you for this, I really appreciate it.
[f9ia2yv] (score 1, diepte 2) That price sounds about right.  I use them to help with my running

It just doesn't make sense that you're bruising.  Are you using newish shoes?
[f9iao0g] (score 1, diepte 3 OP) No, not wearing new shoes.  My current shoes that I hurts the bottom of my feet the least is this guy here, it's starting to fall apart, it's 2.5 years old.  Not sure if I should've bought the next size up, but when I put extra Dr Scroll's cushion in, it feels "tight".  But during my urban walking days, better for feet to feel cramped/squished, than for the bottom of my feet to be tender/swell from walking too much on it.

 [https://www.amazon.com/gp/product/B01N6GSZU4/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B01N6GSZU4/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
[f9ibthc] (score 1, diepte 4) Those are trainers - they were never intended for long days of walking.  At best they're good for a warm up run around the track before you start lifting weights.
[f9ic7y1] (score 1, diepte 5 OP) I didn't know "trainer shoes" were a thing, just Googled it.  Thank you.  So.....I should be on the look out for "running shoes" instead?
[f9ico4h] (score 1, diepte 6) Not unless you're running.  Athletic shoes such as trainers and runners are built to allow for the transfer of the maximum power between the athlete and the ground and typically over shorter  distances. Long distance runners aside, those people don't want energy expended on shock absorption or foot protection.

You want walking shoes
[f9iejt6] (score 1, diepte 7 OP) Didn't realize Walking Shoes exists, thank you.  Would something like this be worth trying?

 [https://www.amazon.com/New-Balance-MW411v2-Walking-Black/dp/B00V3MLMEW](https://www.amazon.com/New-Balance-MW411v2-Walking-Black/dp/B00V3MLMEW)
[f9iie9x] (score 1, diepte 8) I actually prefer New Balance shoes for running and when 8 yr old my daughter got interested in cross country running she got NB as well.  I don’t know that model specifically but the reviews are certainly positive.  

As an aside.  I’ve started get really fussy about getting the right width as a shoe that is too tight really hurts after a long run.  I make sure my forefoot and toes have a comfortable amount of space.  You can almost feel it when you get the right width.
[f9iion6] (score 1, diepte 9 OP) Thanks for this, I really appreciate it.
[f9ikjme] (score 1, diepte 10) I hope it’s really helpful.  I’ve found that whatever you do, If your feet are not comfortable your not going to be at your best or enjoy it fully.
[f9is6g3] (score 1, diepte 1) OP doesn't need (expensive) orthotics, they need to increase their daily activity level to a point where they're comfortable with walking long distances.
[f9ivwwt] (score 1, diepte 1) OP, don’t spend your money on custom orthotics as most insurance companies don’t cover them. Most feet/shoe stores lead you in the wrong direction to buy their “special, custom orthotics.” Expensive. 

Get a pair of green super feet ($50) Good mid foot support for all day walking and standing. Don’t get anything with cushion or memory foam- false marketing and will flatten out in a day, worsening midfoot fatigue. Work out to improve your endurance, go on walks. 

Credibility: foot and ankle surgery for 10+ years. Orthopedic, not silly podiatry
[f9jc4pt] (score 1, diepte 2 OP) Thanks for the tip.  Superfeet Green insoles - do I need to buy bigger shoes than I need so my feet don't squeeze when I put insoles into the shoes?
[f9jmmzg] (score 1, diepte 3) Not necessarily. Make sure you take out the native insole. The green ones may add a couple mm of volume and should be fine with most lace up shoes. The orange ones have the same support but I believe are thinner.
[f9kebii] (score 1, diepte 4 OP) Thanks for this, really appreciate the help.
[f9i7c10] (score 1, diepte 0) I use hiking socks, and have had a good experience with them. I’m a bigger person, so any extra support for my feet is a great thing.
[f9i7ihh] (score 1, diepte 1 OP) Hiking socks, huh?  I've never heard of them.  Looking into them now.  Thank you.
[f9i7k2u] (score 1, diepte 2) I found mine at Cabela’s, but I’m sure they have them online.
[f9i8fwj] (score 1, diepte 3 OP) Thank you for this.  Is this similar to what you have?  They look like the typical thick wool socks I have to keep warm and maybe cushion newer dress shoes - newer dress shoes rub my feet and blister the side/back of my feet.  But I'll give it a shot, maybe there's something special about "hiking socks" that would help.

 [https://www.amazon.com/Pairs-Thermal-Hiking-Winter-Athletic/dp/B07CLZ49V5/ref=sr\_1\_3\_sspa](https://www.amazon.com/Pairs-Thermal-Hiking-Winter-Athletic/dp/B07CLZ49V5/ref=sr_1_3_sspa)
[f9i7wi3] (score 1, diepte 1 OP) Yeah, I'm not used to walking.  I live in the suburbs, drive everywhere, and work in an office.  I also normally wear dress shoes that hurt my feet if I wear them for long.

What is a good pair of shoes with support?  Can you recommend something?
[f9i89bd] (score 1, diepte 2) One type of shoe can work for someone and not for the other person, you really gotta just try on them to see. Dress shoes are generally not good for walking, nor flat-shoes like skater shoes and stuff. Running shoes or hiking shoes, and some others can be good.
[f9i909p] (score 1, diepte 3 OP) Thanks for this, I really appreciate it.
[f9i92iu] (score 1, diepte 3) You can try shoes that nurse/ doctors wear. They're comfortable!
[f9iccw9] (score 1, diepte 4 OP) How do I know what shoes Doctors/Nurses wear?  Do I literally Google "Doctor's shoes"?
[f9i8y1a] (score 1, diepte 1 OP) Thank you for this, I really appreciate it.  I just looked into Darn Toughs, it's hard to spend $18 on one pair of socks, but if it helps me travel, totally worth it.

What are the best ways to figure out what type of support I need?  I have no idea what I need or what it means to "bounce upwards" when I walk, where do you think I can go to get some professional help, that wouldn't be selling me a super expensive pair of shoes?
[f9iayrd] (score 1, diepte 2) They are pricey, but if they wear out you can actually get them to replace the socks for free. There's a few places you could probably go to try to talk to someone who isn't going to upsell you. REI has really knowledgeable employees that could hear you out and point you in the right direction. Some athletic shoe stores like Fleet Feet will actually track your walking pattern and tell you if they notice specific pronation of your feet. Not sure of your location but hopefully there are at least similar businesses in your area. Hope that helps!
[f9i8ia5] (score 1, diepte 0) Similar. Mine are ankle socks, but I think that’s the brand!
[f9i91bi] (score 1, diepte 1 OP) Thank you.
[f9jc6nc] (score 1, diepte 1 OP) Thank you for the tip, I'll definitely tell my doctor next time I get a physical.
[f9in5ra] (score 1, diepte 0) The biggest tip I can give is to have two (different) pairs of shoes and rotate them every day or two. It makes a huge difference when doing lots of walking.  
I Would also recommend that one of them be hiking, trail running, or running shoes. They really can help a ton with foot fatigue and cutting back on soreness/bruising.

Also, as someone else mentioned, orthopedics. I have had extremely flat feet my entire life. I have gotten $300 inserts from the podiatrist/orthopedist (they are not covered by most medical insurance in my experience) and I have gotten cheap $10 over the counter ones.  For the money, I recommend "Dr. Scholl's Custom Fit Orthotics", there is a machine you stand on that checks your foot arch, weight distro, etc. and then tells you which insert is the best fit. They can be found at Bed Bath and Beyond, some CVS and Wal-Mart stores. They have been just as useful/effective as the $300 ones in my experience for 10% of the price and much better than the generic $10-15 ones.
[f9jc8nj] (score 1, diepte 1 OP) Yeah, I tried to mimic that with my sneakers, insoles in vs insoles out so they hurt different part of my feet.

Thanks for the tip on the Dr Scholl's custom fit machines.  I'll look into it.

=== THREAD 13jy1kj ===
SUBREDDIT: r/solotravel
DATUM: 2023-05-17  SCORE: 24  REACTIES: 39
TITEL: Waterproof Shoes - Lesson Learned
POST (source_id=post):
I’m currently in the Balkans without waterproof shoes. It’s been raining on and off and all the streets are full of puddles. The feeling of wet feet sucks. I’m in one of those in between exploring/travel days so I’ll be on a bus until late at night. I like the feel of zero drop shoes but I lacked the foresight in accounting for the elements with them. I did some on the fly research and ordered a pair of Adidas Terrex.

I’m having a blast here but thought I’d share my lesson learned for anyone on the fence about what kind of shoes to get/bring.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jkhgykt] (score 33, diepte 0) What are your current, soggy shoes now? I find rather than water proof shoes, which never really are, quick drying shoes (or sandals) are the way to go.
[jkhhxkb] (score 8, diepte 0) yeah, waterproof shoes are a big plus.  especially if hiking around relatively filthy city streets in the rain
[jkif3p9] (score 7, diepte 0) What helps a bit to dry them out overnight is if you get some newpaper that you can just crunch together into balls and fill the wet shoe with it. The paper soaks up alot of the moisture overnight.

Alternatively you could head to a shoe store and treat your shoes with water&dirt repellant(if they offer that) Its not a perfect solution but might help a bit. I'm not talking about the obtainable sprays or sth, in my country shoe shops offer a heat-chemical treatment or something with a machine and it really helps from my experience. Not sure if thats available where you are though
[jkhhkfv] (score 6, diepte 1 OP) I have some zero drop shoes similar to vibram but not the toe version. The brand is Whitin on Amazon. They do dry relatively quickly but I have nowhere to dry them until I get to the next city tonight. Good call on the sandals. I could throw a pair in my pack for the next trip.
[jkih664] (score 6, diepte 1) >  which never really are, quick drying shoes (or sandals) are the way to go.

They can be okay in warm conditions but are miserable in cold damp climates.
[jki90rm] (score 6, diepte 0) Adidas Terrex shoes are great and lightweight. I had them last year. The only downside for me is that they lasted only about 3-4 months before the sole lost its traction.
[jkhx79j] (score 4, diepte 0) Vessi has good shoes and they have boots as well. For them, it the material that's waterproof not a coating on it.
[jkhks3y] (score 3, diepte 1) I have a pair of Asolo hiking shoes that work for city walking too , and was surprised how water resistant they are compared to other shoes I’ve worn, I’ve trudged through a lot and have yet to get wet feet. Don’t know how everyone would define “waterprooof” , but I’d absolutely go for shoes like this again Vs just relying on quick drying
[jkifk53] (score 3, diepte 0) Gortex is good for waterproofness in shoes, any brand really. You'll have to occasionally reproof them though. Also, waterproof socks are useful if you want more lightweight shoes and dry feet
[jkisg9n] (score 3, diepte 3 OP) It is! I was in Tirana last week. The rain and clouds added an eerie feeling when I was up in the mountains by Kruje. It was very cool.
[jkhkva4] (score 2, diepte 2) I have a knit pair of Whitins and, yeah, they wouldn't stop a light drizzle. Enjoy the trip. :-)
[jkhkxwt] (score 2, diepte 3 OP) Bad decision by me. Thanks!
[jkihor1] (score 2, diepte 1) I found my scarpa approach shoes were nicely waterproof, right to the point if you go to deep they fill like buckets.
[jkhp55b] (score 2, diepte 0) Research well for shoes. I bought a nice pair of North Face hiking shoes bc I’ll budget everything else but good shoes are worth it and within a week of me being in Costa Rica (stop 1) they had already become bad about letting in water. I had another 2 months of Brazil and Colombia rain to contend with.
[jkhuvju] (score 2, diepte 0) I'm in the Baltics right now and had the exact same thought today!
[jki59c1] (score 2, diepte 2) I just got my second pair of Vessis - love them!
[jki5ske] (score 2, diepte 1) I have had three pairs of Vessis and find the build quality is not good long term. They start to wear out after about six months of wear.
[jki98d9] (score 2, diepte 1 OP) The first part sounded great lol. Hopefully mine last.
[jkifarg] (score 2, diepte 1 OP) Thank you! I had no idea about the newspaper trick. I’ll do it tonight.
[jkifwf8] (score 2, diepte 2) works also with toilet paper i guess, almost any form of paper works
[jkjg7fw] (score 2, diepte 1) Also you can put your shoes in rice!

/s
[jkjyd2n] (score 2, diepte 2) only if you dare to eat the rice afterwards xD
[jkir9mi] (score 2, diepte 0) I’m also travelling in the Balkans at the moment and out of the last 3 weeks I’ve had just 2 days where it hasn’t rained!
I only ever travel with one pair of shoes… in my case a pair of canvas adidas trainers… they’re soaked right now but I’m not too fussed as they should dry out by tomorrow morning.
[jkirlem] (score 2, diepte 1 OP) Depending on where you are it’s supposed to clear up the rest of the week and into the weekend. Hope you’re enjoying your trip!
[jkirw82] (score 2, diepte 2) I’m in Tirana right now but heading home on Saturday so I’ll just tough it out!
I’m having a great time thanks and hope you are too… it’s an amazing part of the world isn’t it!
[jkm9sv8] (score 2, diepte 0) You need a pair of Australian All Terrains. Otherwise known as thongs/flipflops/jangles/pluggers.
[jkiolvn] (score 1, diepte 1) I mean, I have waterproof shoes and despite walking through a lot of rain and mud, I have yet to experience wet feet in them. I'm sure there are lots of shoes that are just "waterproof" and not actually waterproof, but the ones that really survive heavy rain do exist.
[jkjaxjf] (score 1, diepte 1) > water proof shoes, which never really are

There's a huge difference between walking with feet constantly submerged in water, and occasionally stepping in a puddle. For the second situation, waterproof shoes work great.
[jkhmkh3] (score 1, diepte 0) I have worn Ecco Track ll  lows for years. Gore-Tex does a great job of keeping my feet dry in a great all purpose travel shoe.
[jkp0yx4] (score 1, diepte 1) How’s Ecco shoes nowadays? I remember them back in a day being comfortable, very durable and ugly as hell
[jkp2wmn] (score 1, diepte 2) The Track ll is comfortable, very durable, and judge for yourself:

https://i.imgur.com/o9d30A2.jpg
[jkhnruv] (score 1, diepte 0) Just get some waterproof socks.
[jki0hct] (score 1, diepte 1) I wore Vessi sneakers for 10 days in Ireland and they were perfect. Sooo comfortable and kept my feet totally dry in all the weather that I encountered.
[k4pb642] (score 1, diepte 1) Curious - how well do they stay dirt free? Are they easy to clean?

I'm a simp for white shoes, and am looking for the perfect all white travel shoe. Typically I wear leather minimal white sneakers, which clean easily and are waterproof. Only issue with this approach is they don't do well for athletics
[jki9ila] (score 1, diepte 2) I think is because the sole is made of a softer material to help with the traction.
[jkp0f31] (score 1, diepte 3) Dunno why but newspapers seem to work particularly good
[jkig439] (score 1, diepte 1 OP) True, I have some Hey Dudes that I can throw in my bag and wear the waterproof ones while traveling.
[jkjhzhy] (score 1, diepte 0) Has anyone use waterproof shoe covers (like a rubber cover that goes over the shoe), I'm fussy about what shoes I find comfortable so would like something I can just use over my regular shoes
[jkjx1gp] (score 1, diepte 0) I had a pair of Terrex that were fantastic in wet/slippery conditions, but I had to get rid of them because they absolutely STUNK after a couple of months of city walks and hikes. I am not a smelly footed person at all generally (I am also travelling with a pair of boots that I've walked thousands of kilometres in over 4 years, and they smell fresh as can be). There was nothing I could do to remove the stink. It was so bad, I definitely couldn't bring them into dorms. I hope your experience is different, OP.
[jkm7ncg] (score 1, diepte 0) I just got some Vessis and they are really cool

=== THREAD 3v5p8v ===
SUBREDDIT: r/xxfitness
DATUM: 2015-12-02  SCORE: 39  REACTIES: 39
TITEL: Am I too fat to run or do I need new shoes?
POST (source_id=post):
Hi! This is super embarrassing for me to ask. Over the past couple years I gained about 25 lbs going from around 155 to hovering around 180 (I'm 5'6) from issues with depression and being on anti depressants. I absolutely hate what my body has become, and it's not exactly helping with the anxiety and depression recovery. I used to love running. I was never a marathoner, but I loved doing a few miles a day about 5 times a week. 

Fast forward 2ish years and 25 lbs later and I'd like to get back into it and get my body back in shape after coming off the medication/getting my life in order. I've been eating well and doing the bike/elliptical to keep from gaining any more weight, but I've been unable to actively lose again.  I started doing the Couch to 5K program to ease back into running and it's been going well for about a month. I've been repeating weeks to reeeeally ease into it. Last Friday and this Monday I noticed some hip joint, knee, and foot pain whilst running. Nothing too bad, but enough to make me stop. 

I thought maybe my shoes were the culprit so I replaced them and I'll try them out today. I'm just terrified that I've ruined my body to the point of not being able to run comfortably, and I'm wondering if I should hold off on the running until I can get my weight a little bit more under control. This whole thing has been such a battle over the past few years.

Help!!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxkiktp] (score 65, diepte 0) I doubt its your weight, there are plenty of overweight runners. I would have your gait analyzed at a running store.
[cxkk5pv] (score 23, diepte 1) This! I hope you haven't thrown your old shoes away. They can tell a lot from the patterns of wear on your existing shoes and find an appropriate pair.
[cxki7bd] (score 18, diepte 0) You haven't ruined anything - there are people out there running who are much heavier, and running in my experience is especially good from the mental health side of things too. So don't give up :)

Is the pain on one side, or both? If you're running outdoors and pain's on one side, road camber may be the culprit.

You say you ran in the past. How's your form now? Focusing on that may be really helpful.

Of course with all this said, old worn out shoes won't do you any favours. Plus, new shoes!

Keep your head up. Pace yourself, be body-mindful, and keep moving.
[cxkx4k7] (score 16, diepte 1) As someone who works at a running store, I'm going to piggyback off of this a bit. Gaining or losing even 10 lbs can dramatically change your gait and pronation, so the shoe that used to be perfect for you, might not be the right one anymore. Here is the list of the top 50 running stores (mentioned a few comments down) from 2014. 2015 comes out sometime this month. http://running.competitor.com/2014/11/news/50-best-running-stores-america-2014_118753 

Just a few tips for your first trip to a running store:
1) Bring your old shoes. We can tell a lot about your stride from them. 2) Wear the socks that you normally run in. 3) Be prepared to take your shoes for a test run. Don't wear dress clothes. 4) Make sure they measure your foot! 5) If the sales person doesn't ask you if you have pain, make sure you tell them where your pain is.

Good Luck and Happy Running!

Edit: Here is 2015...http://running.competitor.com/2015/11/50-best-running-stores/the-50-best-running-stores-in-america-for-2015_140602
[cxkl4qt] (score 13, diepte 2) I've had mixed results with running stores.....Strength training is also very important for running. So while you look into new shoes, look for a strength program for runners (usually for weak hips and glutes). Running leaves a lot of muscles out. I do a few exercises post run but before my stretching.
[cxklkop] (score 8, diepte 2) If it were me, I'd go there and tell them what's up. A good running store will be able to analyze your gait and make recommendations.  Good luck!
[cxklmg9] (score 8, diepte 0) Do you stretch at all? Stretching and foam rolling really helps with the running aches. I used to get shin splints and it band issues while running on and off for years. That's why I was so inconsistent, always taking time out for healing. But once I discovered stretching and foam rolling, my problems stopped. I've been stretching daily for splits and all the stretches has really improved my running. I found especially that having tight hips causes a lot of other issues in the legs.
[cxkjmbh] (score 7, diepte 0) As an overweight girl also working on mental health recovery, my recommendation is that if something hurts don't do it. Whether it's shoes, needing a different running surface, a higher impact on your joints than they are used to, or something totally different, if it's painful you are significantly less likely to keep it up and to stick with it. 

**You need to find something that doesn't hurt, something that you like right now.** Maybe someday you will get back to running, or maybe this time around you will find you like Zumba, or water aerobics, or long sessions on the elliptical trainer doing intervals with really high incline and resistance (my favorite), or maybe something else. If it isn't working out after a few weeks, then you should try something else to find something that feels good (minus the day after soreness of course). 

On another side note, when you are exercising in the face of mental illness, consistency and higher intensity have been proven to be more effective. It's hard to get yourself off the couch, but you need to get those good chemicals into your brain and keep them there. For me to feel good (emotionally and mentally) it takes at least 30 minutes of an elevated heart rate, 5 times a week, with no more than a one day break. This sounds like a lot of work, but if it works and you see a positive impact on your mental state of mind then you won't ever want to go back to they way you felt before. 

*Edited, cause this is important to me and I wanted to add more.
[cxknv6q] (score 7, diepte 0) I don't believe you can be too overweight to run. I started running when I was really overweight. 

If you were running in old shoes or shoes that weren't made for running (there are some "cross training" shoes that are pretty much fashion garbage) that could have been it. Other causes may be your form. Are you "heel striking"? This is when you are trying to go fast so you reach your leading foot too far in front and end up landing on your heal instead of your mid- or forefoot. Heel striking can bang up feet and joints pretty badly. Try to land with your feet *just* in front of you. 

When I started running I would have some hip flexor pain and also flirted with plantar fasciitis (foot pain). I think stretching and strength workouts really help me avoid any injury and helped me recover from what I got when I first started.
[cxkj20s] (score 6, diepte 1 OP) Huh. I had no idea there were running stores. Learn something new every day.
[cxkj5su] (score 4, diepte 1 OP) Thank you :) It's just hard to want to improve when I let myself slip so much. And you're right, I've found running helps way more with anxiety than other forms of cardio.
[cxkoayl] (score 4, diepte 1) I agree with you.  Getting the right shoes for your gait and your feet helps a lot.  It can also help a lot to be sure you're lacing the shoes right for your feet.  I have to do specific, unusual things with my laces to keep my feet from falling asleep when I run, while also keeping them tight enough in the heel to keep from getting blisters on my heels.  Changing my lacing got rid of all my foot discomfort.

Making sure that you run with proper form also helps tremendously.  There are plenty of things you can do wrong form wise that will cause these kinds of things.
[cxknkjt] (score 4, diepte 0) There are many options for shoe inserts including off the  shelf as well as custom orthotics. As a preventative measure I would add to your routine some strengthening for your hip musculature including your hip extensors (butt muscles) and hip abductors (more butt muscles) that will help support your joints when running. Take notice if you are running with your feet and knees falling in or not, that can create a lot of stress up the chain. 


Here are some resources 
http://www.physioadvisor.com.au/8118650/hip-strengthening-exercises-hip-rehabilitation-e.htm
[cxkqv27] (score 4, diepte 0) Hey, I gained a bit less than you and started experiencing some terrible knee pain. Basically, a lot of weight is hard on your joints. There are lots of larger runners, but I'll never be one of them. My joints are simply too sensitive to the weight. I have arthritis but was asymptomatic until I gained the weight. If that's the most significant change, then it's probably causing the problem.    
This threw me for a loop because the only way I've known to manage my weight was working out. Not being able to do that made me feel trapped. Luckily, I was able to make some changes.  
I did get a pair of new shoes. I just jog up and down in the store with them and pick whatever feels right.  
I downloaded myfitnesspal and started losing weight through caloric restriction. I aim for 1 pound per week or 500 calories/day deficit. I really hate it, but it works. I'm down 20 pounds in 6 months.  
I started walking to appointments, basically everywhere I had enough time. Only after a month of walking did I start a bit of jog/walk outings and then finally jogging.  
I started lifting weights using the stronglifts 5x5. To balance the walking and running, I also did leg extensions and strengthened my glutes with monster walks.  
I felt the difference after losing only 5-10 pounds. Today I ran 15k with no sign of knee pain at all. It feels like night and day.
[cxkjzmk] (score 3, diepte 2) I know, it can be really, really discouraging. But it's so worth sticking with it.

As far as stationary stuff, yeah. Spinning or elliptical just don't get the bugs out in the same way. I've also found some treadmills can push your strike back if you're not paying attention. Maybe give a slight incline a try. Like, very very slight. If you're landing on your heels, that fraction may help you land more midfoot, which will be easier on your joints. And of course the right shoes. If you over/under pronate, your shoes can help/hurt you there. Follow the other advice here and have your gait looked at (but don't let them pressure you into buying the most expensive shoes in the shop - just get the info and go from there).

And you want some serious therapy? When you've got a nice base from all this awesome gym training you're doing, give xc mountain biking and/or trail running a try. I swear it's like a reset button for my brain.
[cxkiin5] (score 3, diepte 0) Keep going, you haven't ruined your body, you're only making it better and stronger now.  Maybe try changing the surface you are running on, asphalt is terrible for your joints and for impact.  If you can run on grass for a bit.  If that doesn't work, maybe do some water running for a bit until your joint pain is a non-issue, I'm post ACL surgery and not cleared for real running yet but I am allowed to water run.  

Also, how is your stretching regime right now?  It could be that you just need a good stretch or massage.
[cxkol4a] (score 3, diepte 1) Asphalt isn't great, but it's only a little worse than a treadmill.  It's concrete that's really bad.

Grass is definitely fantastic for running on, way better than a treadmill, roads, sidewalks, etc -- if you have stable ankles, or the ground is pretty even.  If she can find it, it's good to try.
[cxkj7b0] (score 3, diepte 0) You do not have to wait to start running again. I suggest starting out with interval runs such as run 1min/ walk 30 seconds for 30 mins 3 days a week. As you progress cut down the walk time, however if you are looking to lose weight then interval running is similar to HITT training where you'll burn more calories than non stop running which burns fat. Also sign up for a 5k and focus on completing that, always have a goal to focus on and before you know it you'll be back on track. 

It's important that you stretch and if your job required sitting most of the day then ensure you stretch your hip flexors daily. Yoga is great as well for runners, youtube has a ton of videos for beginners, runners, etc. Epsom salt and massages are great as well. 

Be patient, positive and persistent. Keep your focus on your goal, you got this! Keep us posted on any future races you sign up and train for.
[cxkpno3] (score 3, diepte 0) Great support in these comments, but have to add one more - work on your overall strength and core! I am in a similar situation (about 20lbs heavier than my old fighting weight) and struggled to get back into running. I did Les Mills classes (bodypump and cxworx) for about 6 months, just one of each class a week give or take, and it's helped my running pain TREMENDOUSLY. My hips, knees and lower back have been WAY better lately, I'm about 6 weeks into a c25k-ish program.
[cxks3e5] (score 3, diepte 0) I had very similar issues back when I ran more and wasn't overweight. For reference I was 5'7 155lbs. I found my issue was the lack of muscle around my knees and hips. Women unfortunately tend to have less muscle in that region. So I started to use the stationary bike to build muscle in my knees, I would turn the weight up and peddle like I was going up a steep incline without standing. I then also took up weightlifting, squatting, lunges and many other exercises have helped me build muscle in my anterior and posterior chains that have eliminated all joint pain.
[cxkitx1] (score 2, diepte 0) How often are you running?  If you are running more than 3 times a week cut back down to 3 times until you finish the C25k program.
[cxkj2sp] (score 2, diepte 0) I am 204 pounds, 5'3 and I am doing C25K, on Week 8. And I know even fatter people that have used the program. So I would say that you are not too fat to run. Run slower. Don't think that you are more advanced than you are. Utilize the rest days. Take more if you need them. If nothing improves, then it may be your shoes.
[cxko65k] (score 2, diepte 1) Yes this is a big one!  As my BF learned in his kinesiology class, you cannot stretch your IT Band like all your other muscles - it has to be rolled/massaged.  Tight muscles are pretty much the normal cause of the dreaded runner's knee and many other weird joint pains you might feel.  Listen to greentreeclouds and add good stretching/foam rolling sessions to your routine!
[cxkv5wh] (score 2, diepte 0) Definitely check a local running store! If you lived here, I'd know exactly where to send you. Competitor does a top 50 list each year, there may be one in your area. 

Most likely it's your shoes and as someone else, strength training should help as well. Keep your routine well rounded.
[cxkx2ij] (score 2, diepte 0) I hurt for the first half of the C25K program. 

25lbs is nothing that can ruin your body, you can lose a 1/4 of that during one really nice bathroom trip!
[cxl5h4m] (score 2, diepte 0) Also, You are not alone. I gained the same amount of weight a few years ago and since weight gain have run three half marathons and countless 5 and 10K races. Getting my stride looked at helped, as did compression sleeves for my calves. head over to r/running for more ideas. I will say that running alone hasn't helped me lose weight, I really have to monitor what I'm eating for that --- also couldn't hurt to go to a doctor either -- I have PCOS and weight loss is slow.
[cxl6zju] (score 2, diepte 0) I did my first warrior dash at 225 5'7" in minimalist shoes (basically just a rubber sole, no padding). Definitely go get your gait/technique checked out.
[cxlf100] (score 2, diepte 0) I'm going to be brutally honest here, as a physical therapist. I really do not recommend running as a beginning for you to lose weight, it absolutely IS hard on your joints. Of course there are some heavy set runners but that doesn't necessarily mean they're doing their bodies a favour. Just because you can doesn't always mean you should. But, sometimes that means you shouldn't do it right now but work up to it for later. 

Of course you can start running now but that is a choice and risk you make, it will absolutely put undue strain on your joints and ligaments. You will be able to do it, but there will likely be long-term fallout. 

Yes, there are certainly leaner but still heavy muscular people who run and arguably put the same strain on their joints. However, they have one advantage: muscle stability. Building up a strong muscle support base will help brace and cushion the joints a bit. This is another reason why I recommend waiting a little to begin running- become a bit lighter but also more stable ait  strong first. It will give you more longevity and decreased risk of injury once you do begin running. 

On another note, the surface you run on plays a huge role in the amount of force delivered back into your body. Pavement like roads and sidewalk has no give, absorbs none of the force, and sends all of it back into your legs at a jarring rate. Grass, rubber track, sand, hard packed dirt and such softer surfaces absorb some of the shock and don't jolt your body quite as much. Furthermore, something like trail running can be a lot more fun as well as being a functional challenge for your brain because you have to navigate and balance over obstacles and uneven ground. 

Either way, I would wait a bit on running and chose something lower impact like zumba, pilates, barre, kettle bell classes, trx classes, spinning classes, swimming, biking, cross country skiing, power yoga- whatever floats your boat that isn't a lot of running on a hard surface. You should have fun while doing it and not feel much pain after. Muscle ache is ok, joint pain is not.
[cxmnfj8] (score 2, diepte 0) I am 5'6 and 220 lbs on the same mission as you. Running is fine for me usually. The right shoes make a HUGE difference in how you feel when you are running. It's your shoes, not you.
[cxkj41f] (score 1, diepte 1 OP) I'm currently using a treadmill. And I could definitely use some more flexibility. I've been doing yoga a lot to improve that, but a massage sounds super nice too.
[cxl5dnl] (score 1, diepte 1) I second this. Get your gait analyzed and make sure you are in the right shoes. There are plenty of runners much heavier than you.
[cxkj1h0] (score 1, diepte 1 OP) Only the 3 times a week. I've been using the elliptical and the bike on the other 2 days. Yoga on the rest days and some of the other days as well.
[cxksljh] (score 1, diepte 1) foam rollers changed my life! I found I couldn't sleep at night after a run because my legs would feel tight and restless.  not so much now! The stretching too helps a lot.
[cxksnon] (score 1, diepte 1) This website looks promising! Thanks for the link-I'll be using this
[cxko32i] (score 1, diepte 0) I am much heavier (albeit taller) than you, and I'm almost finished C25K! I'm pretty amazed at myself that I've been able to do it; always thought I hated running (but of course, just trying to run 10K with no training is almost impossible! And it felt that way!).  If you've had your shoes for a long time, yes you could need new ones, and specifically running shoes.
[cxkt677] (score 1, diepte 0) I'll definitely second comments by others that (a) weight is really hard on joints and (b) weaker muscles are now supporting the weight.

Also, it might be worthwhile to reassess your shoe needs. The weight gain and time may mean that a different type or size of shoe is a better for your current needs.
(5 reacties met lagere score weggelaten)

=== THREAD 3fh844 ===
SUBREDDIT: r/Fitness
DATUM: 2015-08-02  SCORE: 8  REACTIES: 39
TITEL: I work on my feet all day and have plantar fasciitis, so when I come home I can barely walk. I'm 270lbs and want to exercise, but it seems impossible with my job. Help?
POST (source_id=post):
It's not severe pain, but being overweight is either the cause of my plantar fasciitis, or just aggravates it. Either way, I want to exercise, but I'm too tired at the end of the day to do anything besides lay down. I could workout before work, but then I probably wouldn't make it through half the day and that can't happen. I'm 270lbs, male, 5'9. My diet is pretty okay now and I've lost 10lbs from work and diet alone, but I'm thinking of dropping it to 800 calories a day for 5+ months. Anyone in a similar situation? I'd really appreciate some advice.

Edit: 1200-1500 cals, not 800.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ctoks4l] (score 12, diepte 0) Think longer term and try eating 500 calories less than what you burn each day. http://www.healthstatus.com/calculate/cbc

Buy a food scale and count/log calories religiously. If you aren't losing weight after a month, it means you overestimated what you burn a day, and you should cut more calories from your diet. Give yourself a year doing this. You will see significant results, but be patient. 

Your proposal is too extreme, though I feel your frustration brother.  If you only eat 800 cals you will quickly quit,  not to mention you will slow your metabolism down considerably and just generally feel like shit. 

Edited the first paragraph for clarity.
[ctolp7e] (score 5, diepte 0) You can purchase shoe liners/insoles that are made specifically for people with plantar fasciitis, I'd look into getting some (pretty cheap, like $10-40)
[ctokwmx] (score 4, diepte 1 OP) True, thank you.
[ctokinw] (score 3, diepte 0) Get a stationary bike and put it in front of your TV. You have no excuse.
[ctol05l] (score 3, diepte 2) Read the wiki, learn about TDEE and macros and set a calorie goal that is appropriate for your circumstances instead of picking an arbitrary number.

Your health is worth the investment of seeing a doctor/physiotherapist. Doubly so if it is affecting your lifestyle to the point where you need to ask online for help.
[ctol9ux] (score 3, diepte 0) Get a bike and ride it! I work on my feet all day too, but I'm never too tired for a bike ride.
[ctoll3l] (score 2, diepte 4) Where did you get the figure of 1480 from?

5' 9", 19yr, 270lbs using Mifflin-St Jeor gives a TDEE estimate of 2679.

1480 is ~1200 less than that and may be a deficit you will struggle to sustain for an extended period of time.

Edit: 

>I get paid this week so maybe I'll end up buying a decent one.

So you have enough money to buy a decent bike but not for a single session with a physio to get a proper diagnosis and treatment plan. Wat.
[cts1ncp] (score 2, diepte 6) An office visit to my doctor is $35, and that's here in L.A. She charges me the least her group will allow when I'm not insured. You can find a doctor cheaper than $200! At least to confirm the diagnosis.

That said... When I was 217lbs (I'm 5'2", female) I had lots of foot pain, especially if I was wearing the wrong shoes. Not heels, just flat shoes without much cushion. As the weight dropped the foot pain got better. You may not have plantar fasciitis, you may just be carrying too much weight on those feet for now. If it is plantar fasciitis the weight loss won't help eliminate it, I had a very skinny friend with it.

If your feet hurt too much/you're too tired to exercise, focus on diet first. I lost 50 pounds before I really started to work out seriously. Glad to hear you're not going to do 800 calories a day, but 1200-1500 still isn't much at your size. Over the past several years I gained back 40 of my 70 pound loss; I'm back on the wagon and at 187-ish now I'm at 1320 calories a day, and that's for a sedentary person! Don't starve yourself. It won't happen overnight, use MyFitnessPal or LoseIt! to track everything you eat - everything - and stick with it. You can deal with the feet later. 

One more thing, at 270lbs you may not be able to find a sturdy enough bike for $200. They do make them, but they're not cheap. I'm not trying to be an asshole, I know this from looking into a bike for my son who's about your size.

You can find a way! But focus on diet first. Good luck!
[ctol3zd] (score 2, diepte 0) Hi! I've had plantar fasciitis but I was not in your current situation. What helped FOR ME was stretching and foam rolling your calves as the tightness is connected to your heel pain. You can also roll out the junk in your heels with a lacrosse ball as well. Good luck!
[ctoubty] (score 2, diepte 2) Yeah, bikes are pretty low impact. Another thing worth considering is swimming. If you can get access to a good rec center with an Olympic pool, swimming is a phenomenal full body workout that's low impact.
[ctolop8] (score 2, diepte 0) Use myfitnesspal for calorie counting. And to be honest, unless the economics/childcare are the factor, you have to sacrifice and exercise in spite of your exhaustion. Start by walking. You'll be running in no time and realize that a major reason you end up exhausted is from the lack of activity.
You can do it!
[ctos8uw] (score 2, diepte 1) Second! Perhaps even better, you can get chstom molded ones that are fit for your foot. Way more expensive, and I cant speak to their effectiveness for plantar fascitis, but they are certainly an arch/forefoot support godsend.
[ctolya4] (score 2, diepte 0) Swimming would be awesome for you. Yoga as well. You need better sleep, and exercise will actually give you energy. Could you bike to work? Another good option that's integrated into your daily routine.
[ctom68a] (score 2, diepte 1 OP) It's 13 mins by car so I'm assuming it wouldn't be the best option.
[ctomisc] (score 2, diepte 2) How many kilometres? A beginner cyclist can tackle 20 km in an hour.
[ctor0ue] (score 2, diepte 2) It really depends on how urban/rural the route is, and if you're forced to use streets instead of sidewalks, and the kind of traffic on said streets. Personal story at least, I have taken since late May to feel confident and competent enough to bike to work. However, I may never do so because 1) the drive time is 20mins, which at a comfortable pace at which I won't show up to work so sweaty I'd need a shower would require an hour on my bike 2) The optimal routes either go past a stone quarry or the landfill, with no sidewalks so many cement mixers, dump trucks, and garbage trucks.
If I lived somewhere like Chicago or Boston or LA, it probably would be more feasible.
However you choose, if you get a bike I hope you love it, its made a great change for my psychological well being and my plantar fascia, although not healed, feel slightly better after some weight loss and light stressing vs heavy run stress.
PS. Sorry for mobile formatting.
[ctoorse] (score 2, diepte 0) Turn your job into your workout. You said you lift boxes all day at work. while your moving them do a few squats while holding them. Anything you can do at work to burn more calories. While walking at work walk faster than normal. If there's stairs at work do calf raises while your waking up them. I try to think of work as being paid to workout.
[ctpdddt] (score 2, diepte 0) You can do it! Don't get discouraged. I am battling the same issues. I started logging what I eat and try to make the healthiest choices I can when eating. Focus on your long term goals. It may take a while to see changes but as you eat better you may find you have more energy and that will allow you to do more this just lay around. I have much more energy now and am in a better overall mood. I wish you the best of luck!
[cvnpfsm] (score 2, diepte 0) I think your best bet is to lose weight but there is a lot you can do in the mean time.  First of all, I had PF for 8 months solid in both feet and tried literally everything. I was training for an event so I had to keep running - the pain was so excruciating it made me want to cry during every training run.     

I won't go into everything I tried but the things that **didn't** work for me: custom orthotics, ibuprofen, injections, and inserts.    

What did work for me?  
&nbsp;

  1. Reducing inflammation - you have to get obsessive: 2-3 times a day, completely submerged in ice water for 10-15 minutes. 
&nbsp;

  2. Night splints - every night without exception, this stretches your plantar as it heals overnight. 
&nbsp;
  3. Foot Stretches - tons of videos on youtube about this.  [Here is a really good one.](https://youtu.be/hauyuX-uCq8)
&nbsp;

  4. Foot Strengthening - AFTER the inflammation is down and pain has subsided, DO NOT LET UP or it will come back - look for videos like the toe crunch and towel pickup for ideas. [Here is a really good one.](https://youtu.be/2OOJ9AQ1AEg)  
&nbsp;

Here is a good blog on the subject: [How we cured my Plantar Fasciitis](http://www.runandtrirb.com/blogs/news/45848451-how-we-cured-my-plantar-fasciitis)
[ctokk0t] (score 1, diepte 0) Exercise is not necessary for weight loss. Your diet is by far the most important thing. However, 800 calories is not enough. It's recommended that men should eat at least 1500. Read the wiki to calculate how much you should be eating.
[cts9dfe] (score 1, diepte 7 OP) Thank you :)
[ctoldkg] (score 1, diepte 1 OP) Oh my god that was so obvious! I get paid this week so maybe I'll end up buying a decent one. Can't believe I didn't think of that.
[ctolky2] (score 1, diepte 2) I also find that after riding my bike home after work (about a fifteen minute ride) I'm able to get back on my feet and go for a run, whereas if I run immediately after standing all day my legs kill me. I guess just getting off your feet while getting your blood moving makes a big difference (I can provide no science behind this, it's just what I've noticed).
[ctom5ia] (score 1, diepte 1 OP) It's not exhaustion, I could keep lifting and stacking boxes all day at work, but walking around on the hard floors fuck me up man.
[ctounwk] (score 1, diepte 2) One thing I've found with foot pain are arch supports. Even the cheap ones work, you just have to replace then every so often.
[ctolzud] (score 1, diepte 0) Hoka One One Bondi 4s (or 3s for cheaper) -- they'll change your life!
[ctom2aj] (score 1, diepte 1 OP) Are those shoes or insoles?
[ctotq42] (score 1, diepte 2) They're maximalist shoes. Excellent for heavy out injured runners.
[ctosgr0] (score 1, diepte 0) I had plantar fasciitis.  Buy good shoes that provide proper support (maybe go and get your gait assessed if you don't want to pay for insoles so you can at least correct something) and eat less.  Those two things combined led to no more pain in my foot and the new ability to do whatever exercise I wanted!
[ctov8ef] (score 1, diepte 0) In the end, weight loss is all about calories in and calories out. You might want to lose some weight first through dieting. You should have an easier time with exercise once your body isn't carrying as much weight around during the day.
Saying that, I had a friend who couldn't do a single push up when he started and can now do 35. Baby steps. Maybe start with 5 minutes (1 or 2 exercises) a day and build from there.
[ctoxzsk] (score 1, diepte 0) Have you tried wearing compression socks during your work hours? I too work on my feet for about 12 hours at a time and it's made a really significant difference for me.
[ctpdxfg] (score 1, diepte 1 OP) What do they do?
[ctozyfi] (score 1, diepte 0) These are some of the stretches I use and it helped my plantar fasciitis a lot.
http://www.aofas.org/footcaremd/conditions/ailments-of-the-heel/Pages/Plantar-Fasciitis.aspx/
[ctpdwzm] (score 1, diepte 1 OP) Thanks man
[ctpdwti] (score 1, diepte 1 OP) Thank you so much!
[cyaadla] (score 1, diepte 0) Jesus 5 foot 9 and 270. Hope you loose some weight dont want obesity to kill you man. Its very unhealthy in many ways my man.
[ctokmpn] (score 0, diepte 0) >It's not severe pain, but being overweight is either the cause of my plantar fasciitis, or just aggravates it.

I'm assuming that this has been diagnosed by a medical professional so what treatment are you currently undergoing? Plantar fasciitis is very treatable with a high success rate so surely this should be your highest priority here?

There are plenty of forms of exercise you could do that shouldn't aggravate your condition like swimming.

>Either way, I want to exercise, but I'm too tired at the end of the day to do anything besides lay down. I could workout before work, but then I probably wouldn't make it through half the day and that can't happen.

So you've already decided that you can't (read: don't want to) exercise... what exactly do you want people here to help you with again?

>I'm thinking of dropping it to 800 calories a day for 5+ months.

That's fucking stupid. Read the wiki on how to adjust your diet for fat loss.
[ctom4oq] (score 0, diepte 5 OP) I know the 1480 is from something but I guess it's not my TDEE. A decent bike shouldn't be more $200, a visit to the doctor, without insurance could be far more. Honestly I don't know but assuming from the crazy medical expenses I see all the time, I think it won't be very affordable for me. Especially if I go for treatment.
[ctol6gb] (score -1, diepte 3 OP) I already have. 1480 was my recommended. I'm only 19 and have no insurance. I don't even have a bank account. If I could, I totally would.
[ctoks9a] (score -2, diepte 1 OP) 1500 is my standard now but I feel like maybe 1200 for a short period would be good?
[ctokvzm] (score -3, diepte 1 OP) Im not wealthy enough to afford anything you just mentioned. I diagnosed on the Internet like a true doctor. Heel pain, flat feet, arch pain = plantar fasciitis. I can't afford a gym, I can't go swimming anywhere, and the only treatment I possibly have is weight-loss. 800 calories may be pretty stupid, I'll go with 1200-1500.

