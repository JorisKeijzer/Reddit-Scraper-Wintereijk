# Label-batch batch_0333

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
Schrijf het resultaat naar `batch_0333.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1pj4p66, nwcmvm, 1rat00t).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1pj4p66 ===
SUBREDDIT: r/walking
DATUM: 2025-12-10  SCORE: 27  REACTIES: 37
TITEL: are best walking shoes for women even real or just a myth?
POST (source_id=post):
been trying to get back into my daily 10k steps routine and every single pair of so called comfortable shoes i previously owned has led me to eitherr:
* blisters at side of the feet or toes
* heel pain (will tell the reason ahead why)
* or they start squeaking like a rubber duck in a library (most annoying, kinda have to step like bugs bunny


btw for context i don’t even run. just walk. fast. pavement, parks, some uneven sidewalks. i’m not looking for marathon gear, just shoes that don’t make me think about my foot at all.
stuff that actually matters to me:
* decent cushioning (i’ve got slightly flat feet)


* doesn’t feel like i’m walking on a yoga mat after a month


* breathable enough


* not shaped like orthopedic clogs (pls)


* bonus if they don’t $$$$$


i’ve seen people mention brooks, altra, hokas, and asics, but i want reviews from frugal spenders like me?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ntb5ffb] (score 16, diepte 0) I went to a running/walking shop and I got fitted for my shoes. They also got me insoles because I had some arch.
[ntasec5] (score 9, diepte 0) Personally I’m a big girl with fat wide feet I walk a ton at least 4-5 miles a day asics gel have been a life saver for me my foot pain is completely gone they aren’t the cutest but just cute enough 
I used to be into new balance but I just outgrew their style
[ntaxbz4] (score 8, diepte 0) I have plantar fasciitis, and now only have Hokas.  The podiatrist recommended them, AFTER he gave my foot a shot of something for the pain, and I'm pretty sure I screamed so loud from that shot that people in the waiting room heard me.  Just get the shoes, skip the shot.
[ntb0ths] (score 8, diepte 0) i don’t mean this to be rude, but you’re probably not going to find something that meets your criteria that’s cheaper than a hoka. best option is to find them on sale on nordstrom’s website or at nordstrom rack, sometimes the brighter color options are available at a discount. i also walk very quickly on pavement and uneven sidewalks (and i have a notoriously heavy footfall lol) and i basically have to replace my hokas annually at this point. i don’t pay for a gym membership and i use my partner’s peloton account so i consider my annual shoe purchase my “annual fee.” i just went on the nordstrom website and there are a ton of options on sale. i’ve been wearing the clifton 9 this year - i have a slim, long foot. my bestie has a wider long foot and she wears the same kind comfortably. looking forward to trying the clifton 10’s soon ! also your comment about having to step like bugs bunny cracked me up. good luck !
[ntd6nj2] (score 6, diepte 1) Best answer. What works for one person may not work for someone else.
[ntbd5os] (score 6, diepte 0) Fitting shoes is an individual problem with individual solutions. Each person's feet are different from every other person's feet. Best shoes "for women" are different for each woman. Your criteria are not unusual. They are no more than what the rest of us want. Plenty of people have found shoes that fit them well enough that we don't have the problems you mention. To me, specific suggestions in this thread are borderline silly, IMO, because "this worked for me personally" should immediately be appended with, "therefore it might not work for you because you and I are different humans with different feet." What brand? Figure it out for yourself, with your personal feet. What price? Probably not budget. Shoes are the single most important piece of equipment any walking person can consider, more important than the car or the socks or the baby stroller or the candy bar. They're rightly expensive. If you're lucky you may find a budget pair which fulfills your requirements. That's highly unlikely. I suggest that, if you're in a market similar to mine (North America, major urban, order via internet), you should currently expect to spend from US$75 to $150 per pair, and should expect each pair to last no more than 400 miles of walking, probably more like 250. 

Some problem-solving strategies --

You may find the solution by continuing to try on zillions of shoes until eventually you find something that works for you. 

You may want to use one of the many internet tools to get accurate measurements of the many dimensions of your own feet. Not just length and width, but also depth and height, arch height, and variance in width at specific points, among others. You may wish to take foot impressions or do the wet-on-cardboard footprint to share with manufacturers' customer service people. 

You may want to read the reviews at various non-affiliated websites (if you have wide feet, I recommend [anyasreviews.com](http://anyasreviews.com) , for example). 

You may want to learn more about orthotic and custom-molded insoles. 

You may want to buy an extra size or half-size larger. Feet swell during extended walking. I measure as a high 8-and-a-half or low 9 (men's US). I buy 9-and-a-halfs. 

You may want to stop worrying about what they look like or sound like at all. Therefore, I suggest, you may want to dissociate entirely from the world of things called "walking shoes" because, at least from what I've experienced, manufacturers usually design "walking shoes" to be poorly considered cross-overs -- shoes which appear to be casual business-office-friendly shoes but have slightly more cushy soles. They end up with the worst of both worlds, neither very dressy looking nor very good for walking. Usually they're not durable enough for more than two miles a day. For any distance greater than that, you'll need real walking shoes, either trail runners or standard running shoes. These will not properly accompany professional business attire and may look like "orthopedic clogs" so you simply have to suck it up and ignore the appearance. My current runners are luminescent chartreuse with aqua cyan and orange trim, are shaped like a duck's flippers, and squeak louder than that selfsame duck. 

You may want to assess a pair's durability in terms of miles walked rather than in terms of months owned. I get about 250 to 400 miles out of a pair of good branded trail runners. 

Additionally, for blisters --

They really shouldn't happen at all. First, if you sense ANY hot-spot indicating that they've started, stop immediately to apply a band-aid (a.k.a. "plaster" in the UK and some other parts of the English-speaking world) or strongly adhesive athletic tape (f.e. Leukotape). Try proper-fitting for-purpose-made well-sized dedicated hiking socks. Try Smartwool or Darn Tough brand, which are merino wool socks. Try Injinji (or another brand) toe socks. Try wearing two pairs of socks at a time, one interior (perhaps the toe socks) for rubbing against your feet, the other exterior for rubbing against the shoes. Try lubricating your feet well (loads of Vaseline, f.e.) before walking. Try preventative plasters or Leukotape before blisters start. Try puncturing but not removing blister-caps, to keep the dead skin as protection. 

For heel pain --

Your shoes don't fit. You should feel no pain ever, except general fatigue across your entire body including your feet after approximately 75% of your personal reasonable duration.
[ntbe99x] (score 6, diepte 0) Honestly any of those brands will work but I wanna stress the importance of socks. If your socks are thin, worn, shorter than ankle length you will get blisters. You want to get merino wool socks or just newer socks that still have their plush on them will work and I love socks that are ankle or crew length. I’ve dealt with so many ankle or Achilles blisters but with socks that cover the at area it’s less likely. But know that u will wear through socks quicker if you walk 10k a day 🫠
[ntdor51] (score 5, diepte 1) I did the same thing. We live in a walkable city and I was not gonna tear my feet up for a couple of bucks. Got great walking shoes and walking boots for my feet. Worth it!
[ntbl8qb] (score 4, diepte 1) I have feet that tend toward being flat, and tend to get random pain and especially pain on the top of the foot. ASICS gel Nimbus are my salvation. Yes they cost a lot of money and yes, I have to replace them frequently. But it’s worth it when your feet don’t hurt.  I used to buy a cheaper style by the same company and the difference between those and Nimbus is incredible.
[ntatnnk] (score 4, diepte 0) Look at Ryka shoes.   Made for women's feet, not shrink it and pink it.

Men's feet are more rectangular while women's feet are more pie slice shape.
[ntcawqw] (score 3, diepte 0) I strongly recommend a specialized walking/running shoe store where they image your feet and measure your walking pressures.

Pay the big bucks for the shoe you decide works - and the staff will be able to explain why they have you try on each specific shoe and why it is a good choice for you.

Then for about two years just keep buying the same shoe online when you see a sale.

After two years have your feet images again - because shoe models change and feet change.

I was a dedicated Brooks girl for 15 years and have switched to Hokas because I need a flatter line between heel and toe to keep pressure off the ball of my foot.
[ntcnjzm] (score 2, diepte 1) Do you have any recommendations for socks?
[ntef2cn] (score 2, diepte 2) I like the nike training socks that you can get in a 6 pack. I have both the ankle and the crew length. There’s fancier brands like smartwool, balegas and feetures but you’ll get one pair for the price of the Nike 6 pack 😫
[ntf1xvp] (score 2, diepte 2) Darn tough and smartwool!
[ntbwllp] (score 2, diepte 0) I switched to HOKA when I realized I was getting 13,000+ steps a day at work and I love them. They're a bit like walking on trampolines for the first few days but I've had one pair about a year and still wear them for a daily walk with zero issues.
[ntb3p38] (score 1, diepte 0) I use hike barefoot shoes with dr scholls custom orthotics. I have a flatter foot and had heel pain prior to adding in the orthotics. With the barefoot shoes, I have no blisters and they are extremely light and airy. Worth a shot.
[ntb6ke3] (score 1, diepte 0) Try nike structure 26 . I walk around 10k steps everyday. This was my first expensive shoe. And it feels extremely good. They are very comfortable but not cushion overkill.
I tried motiva first but didn’t like them .
Nike generally have a 30 days no questions asked return policy if you dont have a store around.

So you can order , try in home and return if you dont like them.
But You will need to pay delivery fee when ordering , that is unfortunately non refundable.
[ntb7onc] (score 1, diepte 0) I'm heavy and a women's size 11 wide. I believe wholeheartedly that the best shoes are men's shoes. They're made better and endure more weight and last longer at a lower price point than women's. I wear Columbia men's hiking shoes even for everyday walking. They're $70, $50 on sale, and worth it. I pop in Coso towers arch support insoles (recommended by my podiatrist) and wear regular socks in summer and wool ankle socks in winter. I am very happy with my set up. I've tried far more expensive walking shoes with less satisfaction. 

If that's a little out of your price range, Camel Crown makes reasonable men's hiking shoes as well. They're not particularly pretty. My feet--tonight or in 30 years--do not care if they're "pretty," just that they're well taken care of.
[ntbc3rq] (score 1, diepte 1) Yeah, that’s a good point. I don’t even know my shoe size in a women’s fit because I’ve been wearing men’s exclusively since my late teens.
[ntbbu1z] (score 1, diepte 0) I use asics and find them good value, especially if you buy from their online outlet in the sales.
[ntbqjch] (score 1, diepte 0) Brooks - Adrenaline.  They often have last season's on sale.  Woman here, with flat, narrow feet and I've been wearing these for 10 years. They're pricey, but as my frugal parents say: spend good money on good shoes and a good mattress - it's always worth it.
[ntbyp55] (score 1, diepte 0) Have you checked out Reef walking shoes?  

It sounds like your feet aren’t getting the support they need. You could try seeing if your insurance covers custom insoles by seeing a podiatrist and getting a prescription for them.
[ntc0gs8] (score 1, diepte 0) I recently bought some saucony shoes on sale for a vacation at around $60 and they have been AMAZING. Walked 20k steps everyday for 3 weeks without any issues. Some days I event went up to 40k steps and even though my legs were a bit sore. My feet were extremely comfortable.
[ntc41lq] (score 1, diepte 0) I have wide feet with annoying ingrown toenail probs on 1 foot.  I love the Asics Gel.
[ntc8r2x] (score 1, diepte 0) I love my Hoka Clifton 10s. I had a different model of Hokas and had horrible foot pain, but since getting these, the pain is all gone and I can walk like 10 miles with ease. They were around $150, which isn’t as bad as some others. Very worth it, though. Good luck!!
[ntcei9p] (score 1, diepte 0) Brooks are my holy grails, but my best friend swears by her Hokas. I know you want to be frugal (I am too) but I went through so much headache and wasted so much money on bad shoes before I just sucked it up and invested in a good pair. I went from a $40 pair of addidas and knee and hip pain after a couple of miles to Brooks Adrenaline and completed 12 miles of walking with no pain. Better shoes are worth the investment.
[ntck0d4] (score 1, diepte 0) After a few days of breaking them in, I LOVE my brooks ghost 16 weatherized. I've bought 2 so far, I walked so much between May and October (think 10 miles on weekend days, 3 miles on weekdays). I used to be a Nike tanjun girl (10 years) but the wet feet got me this spring :(
[ntcnhx6] (score 1, diepte 0) If you are getting blisters on your toes, then you need something with a wide toe box. I hike regularly and my toes were a mess in every shoe I tried because of the narrow toe box.

Almost all wide toe box shoes are barefootshoes with no cushion. Alteras are the only brand with a wide toe box and cushion.  Although you can get other cheaper brands and add an insole.

However you may want to look into barefootshoes and training your feet. A lot of people benefit from going this direction... it doesn't matter if you have flat feet. You have to transition slowly and do lots of foot exercises regularly.  It really fixed most of my foot pain as I think most of my pain ( I had a lot of pain for years) was caused by weak feet. 

Now I mostly wear Xeros in a size up from my normal size. They are very spacious, so my toes can spread. No blisters and they never need "broken in". I can walk 30k steps in a new pair right away. Any shoe that needs broken in is a bad fit, IMO.
[ntd4a6k] (score 1, diepte 0) I’d go to a shoe store and get fitted properly. A place in Australia scans your feet and makes you walk on a little treadmill thing. My asics and my hokas are amazing. Hoka’s got me through 20k steps a day in Japan.
[ntd6vul] (score 1, diepte 0) My recommendation would be to go to a Running store for a fitting. Try on a few shoes to see what you like, then comparison shop for price online or factory store if that’s available to you. I went a few years back and found that New Balance stability shoes were beneficial for me (860) at that time I did purchase from them since they helped me out but now that I needed a new pair I went to a factory store and got the updated model on clearance for 50% off. It wasn’t the color I would typically chose but they fit well and that’s the important bit.
[ntdgck5] (score 1, diepte 0) Will always recommend the ABEO MXV Shift! They feel so nice on my feet, and my feet are pretty wide/flat too.
[ntdhiqh] (score 1, diepte 0) Brooks are my go-to walking sneakers.
[ntdjhrd] (score 1, diepte 0) I bought some brooks off vinted for £5, so I could try them out. They are great! Might be worth a look on there or eBay.
[nte8ow5] (score 1, diepte 0) If all of the shoes you try don't work maybe the problem isn't your shoes. See a foot doctor
[nteff7r] (score 1, diepte 0) Nortiv 8's. I order mine from Amazon. They feel the same as  Hokas and cost about a third of the price. Everyone I've recommended them to who has tried them loves them.
[ntehta9] (score 1, diepte 0) I tried everything I could get my hands on. My blisters had blisters. I developed blisters under my nails causing loss of the nails. This was last march and my feet still look tore up because the nails are still growing back. 

I eventually got tired of all the experimenting and the pain that never stopped, just moved to different spots. I went to a podiatrist and had custom shoes and orthotics made. My insurance covered all of it or I wouldn’t have been able to do it so I was lucky there. The shoes and orthotics are custom made by Brooks. They look like your average sneaker. Not my idea of cute or fashionable (I prefer bright colors) but not like the ugly beige shoes my aunt used to wear either. 

If you feel like you’ve tried everything and aren’t getting anywhere, it’s definitely worth looking into. Especially if you’re already spending a ton of money on brand name fancy shoes that aren’t working. 

Also - I got them back in April and I walk 10+ miles a day. They don’t look new anymore but they’re still going strong. If I can get a full year out of them with the mileage I do, I’ll be impressed. My insurance covers a pair of shoes and a pair of orthotics once a year.
[ntfv92n] (score 1, diepte 0) Don’t cheap out on shoes. You can buy the nicer shoes when they go on sale. I prefer asics myself as they have shoes that are right for my foot and body structure. (Plus very low arches which helps as mine are actually in different places on each foot so brooks and other higher arches which helps shoes are out.)
[nttzc6c] (score 1, diepte 0) ASICS all the way. I lost 70 pounds over the last year, closing to 18000 steps on most days. So cumulatively 3 hours of use, every single day and ASICS did not disappoint. No blisters, corns, knee or heel pain.  
Walking on clouds is how I can describe. This is the one I have - [https://amzn.to/48MKS1m](https://amzn.to/48MKS1m)  
I don't see myself changing shoes every year, so one time investment and it's worth it
[ntuazvo] (score 1, diepte 0) I was a tour guide and walked over 20 miles a day sometimes on concrete mostly. Brooks made a huge difference for me!
[og2ggq5] (score 1, diepte 0) i mean all walking shoes are almost the same, but the few things that do matter in this case i think are the arch and if they're open from the front. Now alot of shoes don't actually come with an arch so you might have to get a separate insole to go along with them
id recommend project cloud, they fit what you want but again, for the heel problem, definitely get an insole to go with it. I have similiar problems with OP (the exact same as OP actually) so i get the whole problems so many walking shoes (or shoes in general) do have. In this one, the wide front doesn't cause blisters, and although this one has a small arch, it's enough to not cause the heel pain.
(1 reacties met lagere score weggelaten)

=== THREAD nwcmvm ===
SUBREDDIT: r/solotravel
DATUM: 2021-06-10  SCORE: 9  REACTIES: 37
TITEL: In need of a reset and soul searching
POST (source_id=post):
Hey everyone. Long story short I'm a 34 year old guy getting back on my feet after ending a 13 year relationship almost 2 years ago. 

I'm finally feeling like I'm in a good mental space to move on with my life, but before I go out on my own (been staying with family), buy a house, and restart my life I want to travel somewhere outside the US to just experience something completely different from my normal life and find myself.

In a perfect world I'm looking to take at least 3 weeks to a month off sometime next spring (mid-late spring) for this trip. Originally I was thinking of backpacking through Italy and maybe I'm being ignorant, but soul searching and Italy doesn't seem like a good "fit". 

I've thought about somewhere in South America or SEA? If I can be honest I'm not a fan of the heat. But I absolutely love the scenery in the tropics, relaxing vibes, and varied cuisines (I love food).

I definitely need something off the beaten path where I can just let go and that will push me outside of my comfort zone. I definitely don't want to go to a major/highly populated European city or anything filled with tourists. On a basic and fundamental level I'm looking for chill positive vibes where my mind can wonder and let loose. 

I've struggled with depression, PTSD, anxiety, BPD my whole life and while I've come along way after years of therapy these demons still have a hold on me I desperately want to finally break or at least control better.

I can't image a single trip would "cure" me or solve all my problems. It's just I left an extremely toxic relationship/marriage and after years of abuse and neglect I want to spoil myself just one time.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h19hsod] (score 10, diepte 1) NZ isn’t going to be welcoming tourists anytime soon.
[h19itlt] (score 10, diepte 0) I would totally recommend Albania, it is the best place for mental healing, the people are friendly, great nature, with beautiful beaches and mountains and not too much tourists like in other Eu countries and the good thing is that as an Us citizen you can stay up to 1 year without a visa or residence permit
[h1c3b7a] (score 7, diepte 3 OP) Can't take that kind of time off of work, don't have that kind of time banked up even if work would allow that, I can't see myself being away from my son that long.

That's just what I can list off the top of my head lol.
[h19miu2] (score 5, diepte 2) Yep it is a great place, Greece is great too. Well those who say that usually are people who haven't been anywhere I think and probably believe that the earth is flat also lol
[h19wqc7] (score 5, diepte 0) I know you say you're not a fan of the heat, but I highly recommend traveling to south east Asia. It will most likely blow your mind and offer you very different perspectives on life. You could really learn a lot (if you want to and are open to it).
[h1a5myu] (score 5, diepte 0) Europe is the only place I can think of that's semi-open.

SEA = heat. 

Keep going to therapy once a week.
[h19knl0] (score 4, diepte 1 OP) Scandinavia is is on my list of possibilities. So far I've some done minimal research for this trip and a lot of people say it's an expensive place to visit. I'm at a point in my life where I have a lot of financial leaway so overall I'm not terribly concerned about that aspect.

I absolutely love being surrounded by nature. I regularly hike/go fishing/explore locally so it's pretty high on my list. Also the chance of seeing the northern lights just sounds incredible.

The idea of chilling in some small, quaint fishing village for a few weeks exploring fjords and mountain ranges just sounds amazing.
[h19loes] (score 4, diepte 1) I'm planning on going to Albania when I go travelling....from what I've seen on YouTube, it basically looks like a much cheaper version of Greece with far less tourists....only problem is that I get people telling me I must be crazy to want to go to a 'risky' country like that, even though they've never been or done any research on Albania.
[h19ryz0] (score 3, diepte 3 OP) Oh okay, that's not too bad (in my opinion at least). My ex and I used to go to NYC once a year for years so those prices are "normal" in my eyes.

While I'm not looking to stay in 5 star hotels or break the bank I'm not overly concerned with the financial side of things. I'm pretty committed to just going somewhere to have a once in a lifetime experience.
[h19m36k] (score 3, diepte 2) For hiking the best is the north part of the country https://youtu.be/BO2blZqXlLc
[h1b6ouu] (score 3, diepte 1) Hi, would you say Albania is safe to travel as a woman?o
[h1cbgor] (score 3, diepte 2) 100%! I have seen there many women from all around the world and many hitchhikers also and I have never heard any of them complaining
[h19zjvr] (score 3, diepte 1 OP) SEA is definitely still a top contender regardless of the heat. I'm a mailman so I'm used to being outside for 10+ hours a day regardless of the weather lol.

I've always been interested in that region for the culture, cuisine, and landscape.

I see Thailand, Vietnam and Malaysia being brought up quite a bit. I'm not looking for a party scene or really a beach vibe. I want to explore, see things, and just lose myself in the moment.
[h1a2kir] (score 3, diepte 2) All three of those countries are amazing! Vietnam and Malaysia particularly have a special place in my heart. All three do have the party stuff, but like anywhere that’s just one option. You can just as easily find more low key things to do, or immerse yourself in the food, nature etc, so I wouldn’t worry about that. You’ll find out what the big party spots are and you can easily avoid them. Malaysia will be more low key with that stuff due to it being a Muslim country where public intoxication is very much frowned upon, drugs are very illegal and booze is expensive. 

I would also highly recommend Laos. It’s a beautiful, very rural country. Laos is famous among backpackers for partying in certain towns but there’s so so much more to it than that. When I went I tried to get off the beaten path and was not disappointed. 

Like I said, these places blew my mind and have permanently changed the way I look at life. Having being to other western countries, while that was fun and definitely insightful, I learned way more in a place like SE Asia.
[h19ac37] (score 2, diepte 0) Good on you to take that step on knowing yourself better through a solo adventure ! 
I would recommend New Zealand. It’s safe (no dangerous animals) but there is plenty of wilderness especially in the South Island. 
A multi day hike would probably give you enough time to reflect on yourself. Bonus : the landscape are fantastic and the trails well maintained
[h19fye8] (score 2, diepte 0) I would definitely recommend Scandinavia; lovely this time of year, very quiet and peaceful, amazing scenery where you can reconnect with yourself, really safe. I have a soft spot for Norway myself. Expensive tho 😞
[h19pr2e] (score 2, diepte 2) It’s quite expensive, perhaps a bit more than Manhattan in the cities.
[h1c2nmn] (score 2, diepte 2) Tons in all of SE Europe. Albania, all of the former Yugoslavian nations, Bulgaria, Romania, Moldova…even into western Ukraine.
[h19sz5p] (score 2, diepte 1 OP) Thank you very much. When I first started thinking about a trip like this it seemed crazy.

But giving my past and just where I'm at in life I really think I need something crazy to help break myself out of this rut and grow as a person.

I get the whole "traveling to change yourself" thing is cliche, but I've spent my whole adult life basically just going with the flow and following the lead of a person who just didn't have my best interests in mind.

I really want to/need to do something completely on my own and challange my very way of thinking about life.
[h1afcfy] (score 2, diepte 0) My advice? Firstly, ditch the 3 week plan. Take off a whole year and backpack SEA, Europe and South America. It's a life changer.

Getting a year of travel under your belt will put a lifetime behind you and where you've come from.

Do it now while you're still young. You're right on the cusp of being the creepy older dude in the Hostel.

You'll need around 25,000 USD to do it (or 15 grand and 2 x 5 grand credit cards). Pretty easily saved in a year or so for most people by taking extra hours, and cutting out luxuries and selling a bunch of shit.
[h1c05kd] (score 2, diepte 1 OP) That sounds incredible, but that's just not a possibility for me.
[h1b2k8j] (score 2, diepte 0) Sounds like somewhere that is a little more comfortable (and conversely less possibility of stress) would be great.  It also sounds like it may be a first or second backpacking trip for you.  I wouldn't write off Italy given that.

Depending on budget, Europe or somewhere a little more developed in Asia might be your best bet.  I got over the untimely death of my dad during a month in South Africa, but I won't pretend like it wasn't stressful in several instances and wouldn't honestly recommend it for someone looking for relaxation and reset.  It was fun, challenging, and distracting, but it wasn't all that chill.  SE Asia would probably be similar with the language barrier, the infrastructure, etc.  Also, everywhere in SE Asia that backpackers go will be crowded.  No personal experience with South America, but I don't get the sense it's not as easy to get around and may not be best for a newer backpacker on a budget.  I know Cusco, Rio de Janeiro, Torres del Paine, etc. get very crowded and tend to be expensive.

I mostly recommend Europe given your list because it's very easy to get the full backpacker experience without a) needing to stay in the crowded touristy areas; b) needing a personal vehicle or tour; and c) taking on risks of being stranded, language barriers, danger, etc.  Given how the public transit runs throughout the continent, it's very easy to have a chill experience away from the cities and crowded areas.  You can't really say the same in SE Asia, South America, etc. without spending some serious cash and having to use tour groups to get around.  Other options that offer similar experiences are Taiwan and Japan, but you will encounter crowds more often in both places, even outside of the major cities.
[h1c17mw] (score 2, diepte 0) Consider that instead of “one time”, you pivot your entire life towards experiences. Unless your career is your passion, think about what you could do to make your entire life an adventure of saying “yes” to new experiences. 

That said, huge swaths of South America are temperate. Look at Chile, Argentina, and parts of Brazil, Bolivia, Peru, Paraguay, Uruguay, Ecuador, and even Colombia. And, as others have said, huge opportunities for budget adventures in places like Albania, Bulgaria, Georgia, and Armenia.
[h1hg7s3] (score 2, diepte 0) Balkans or Morocco
[h1975wr] (score 1, diepte 0) Hey, lettercarrier86, it looks like you are writing about possible mental health issues. As always, a reminder that for people struggling with mental health, solo travel is not a substitute for professional help--and that the stress of travel (unfamiliar surroundings/languages, culture shock, lack of a support network) can sometimes exacerbate these issues. If you are experiencing a genuine mental health crisis, please reach out to your nearest crisis centre/counselor/hotline. Meanwhile, we have an [excellent post about solo travel and mental health](https://www.reddit.com/r/solotravel/wiki/mentalhealth) in our Wiki that you might find worth reading.
[h1di8bz] (score 1, diepte 2) As far as I know they want to reopen in 2022
[h19xn4c] (score 1, diepte 2) You probably won’t see the Northern lights at this time of the year but a someone who also needs a little headspace every now and again, the north is my go to place. You won’t regret it
[h19l6na] (score 1, diepte 1 OP) That's an interesting recommendation. I honestly hadn't considered anything in the Balkans. I might have to look into that.

I'm not a beach person. I do enjoy being outside though. Hiking, exploring, just like seeing and experiencing things in general.
[h1dfn1g] (score 1, diepte 3) Cool! Thankd
[h1hr2e0] (score 1, diepte 4) Why would Albania be unsafe to travel to as a woman? This isn't Honduras. Strange.
[h19mahu] (score 1, diepte 0) Next year spring -  chill positive vibes where yr mind can wander, not Europe,, off the beaten path, love tropics scenery, spoil yourself, varied cuisine ....  **BALI** .   By next year spring they ought to be open.   They'll be screaming for tourists as it's their largest industry.  It's beautiful gorgeous, everybody in the industry speaks English so you won't have communication problems, it's not very confronting for a first time out of USA, luxurious accommodations very  economical, small area easy to get around, tons of great cheap restaurants, gorgeous beaches stunning temples architecture gardens... 

 Or Thailand - similar but even better food, and major museums / galleries / etc in Bangkok.  Stunning island paradise beaches & resorts.  

 Idk, do a google image search, see what you think.    Bali doesn't have like major museums or art galleries to go visit, but plenty to see.  Rent a cheap motor-scooter & off you go, carefully!!   But yeh, it's far from the States.  

  Or then, Mexico on the beach, south of Cancun are some pretty chill places.  good luck, you deserve a lush holiday for yourself!
[h19poaf] (score 1, diepte 0) No specific advice but I applaud your reasonable measured plan and wish you the best of luck.
[h19pyk0] (score 1, diepte 0) I know a Thai family in Vancouver.  The father would regularly his 3 boys (when they were teenagers) on meditation retreats at a monastery in Thailand.  I thought the boys hated the trips but they loved it.  You should look into this and can do good for your soul.
[h1c2t23] (score 1, diepte 2) If you dont mind me asking, how come?
[h1d3bly] (score 1, diepte 4) The 'son' was the real kicker there.
[h1dkj4s] (score 1, diepte 0) Serious mental health issues aside there is something about distance and being in a completely different timezone that makes it clear you are away from the normal day to day of your life. I know I switch off much more on international holidays than domestic. I've never had a workplace be a problem in this way, but when I know I can't help out or be a part of what is happening I just let it fade out of my head.

It sounds like getting out of your comfort zone is your priority. Maybe south east Asia or Japan would be a good fit - travel restrictions notwithstanding. If you are looking for a contrast to the US I think they are good options.

=== THREAD 1rat00t ===
SUBREDDIT: r/AgingParents
DATUM: 2026-02-21  SCORE: 54  REACTIES: 37
TITEL: My 78-year-old boss is getting two toes amputated and insists he’ll be back immediately. Am I stuck in a bad situation?
POST (source_id=post):
I need outside perspective because I feel like I’m in a catch-22.
I’ve struggled with rent this year. It’s been tight and stressful, and I took this job quickly because I needed steady income. It wasn’t some long-term career move — it was survival.
It’s a very small business owned by a 78-year-old man and his wife. No HR. No formal onboarding. No paperwork signed yet. He writes physical checks — no direct deposit, no real systems.
From the beginning, the environment has been tense. He expects me to learn everything immediately and gets frustrated if I don’t get processes right on the first try. If I miss something small (like forgetting to change one word in a printed booklet), it turns into a bigger issue than it probably needs to be.
He also expects me to stay as long as he stays. If I leave at 4 after being there all day (sometimes without a proper break), he questions me like I’m doing something wrong. “Where are you going? Another interview?” No — I’m going home because it’s the end of the workday.
Now here’s the new layer:
He and his wife both have foot infections. His infection is bad enough that he’s having two toes amputated on Monday. He’s acting like it’s a quick “snip snip, grab a boot, and I’ll be back at work immediately” situation.
From what I understand, toe amputation due to infection at his age isn’t minor. There’s recovery, wound care, possible complications. He’s already high-stress and reactive before surgery. I’m honestly nervous about what this workplace looks like if he comes back in pain, on medication, or frustrated.
But here’s what’s really stressing me out:
He writes paper checks. If he’s not physically there, I don’t know how payroll works. There’s no backup system that I know of. Best case scenario, he comes in and everything continues as normal. Worst case, he’s out for a while and I don’t know when or how I’m getting paid.
That uncertainty is hard when money is already tight for me.
So now I’m stuck between:
Staying in what feels like an increasingly unstable environment
Or leaving and taking on financial risk
The surgery itself isn’t what scares me — it’s the instability around it. The whole setup feels fragile.
Am I overreacting?
Is this just normal “small business with an aging owner” stuff?
Or are these legitimate red flags about financial and workplace stability?
I’m not afraid of hard work. I just don’t want to get caught in a situation where my paycheck depends entirely on whether a 78-year-old recovering from surgery can physically make it into the office.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o6lxy6l] (score 173, diepte 0) You need to start hunting for a new job. Even beyond this surgery, there are multiple red flags here. You need a stable income? Find a job with direct deposit.
[o6lz0ez] (score 73, diepte 0) I mean..78 and clearly health isnt a priority. It’s only a matter of time before you are searching for a job. Start your search.
[o6lykqe] (score 60, diepte 0) I've worked in very small businesses, and my last place had 5 employees.  

There are so, so many red flags in your post.  The problem with these really small companies is that the faults of the owner end up becoming the faults/problems of the company.  Then the owner is like a little king and can just fire or push out anyone who tries to correct/fix/change anything. 

You are not overreacting and it is a very fragile set up.  Especially if the owner is the only person who can issue payments to anyone.  

I would seriously recommend searching for a new position.  Also, keep meticulous records regarding your paystubs and paychecks.  Take photos of every check.  Keep every paystub.  Record every payment.  It is very possible he is not doing your paycheck withholdings correctly if he is still in the analog world.  In my state, there is no way to pay payroll taxes anyway but online. 

Good luck.
[o6ly9id] (score 27, diepte 0) Not the right sub, but have you asked him about it? 

It doesn’t sound like you have a choice, but to stay. I also am betting that he doesn’t have a choice but to keep you. He will not be capable of manual labor and I bet he feels very pressured to get you “up to speed” to cover his ass and keep the business going. 

Can you get his commitment to your payroll in writing, and also a system to clearly document your hours so there is not doubt about the “contract”. 

Then, if worse comes to worst you can take him to small claims court. 

What is happening with your payroll taxes?? Are they being paid? Would you have access to confirm that? 

The job market is an absolute disaster right now. You need to focus on keeping income coming in here, until you can get another job.
[o6lxgkk] (score 24, diepte 0) 🚩🚩🚩🚩🚩🚩🚩🚩🚩🚩
[o6mofh7] (score 24, diepte 1) > The problem with these really small companies is that the faults of the owner end up becoming the faults/problems of the company.

OP, reread this.  It's the key problem.  Your company's owner is controlling, picky, nosy, and almost certainly not complying with labor law. *He* may not take a break, but you're legally entitled to one, every state I've ever worked in.

>  No paperwork signed yet.

I would be very, VERY concerned that he hasn't been paying your Social Security taxes, and hasn't been withholding your Federal income taxes.  That could lead to a nasty surprise at the end of the year.

>  From the beginning, the environment has been tense.

Do you think it's going to get less tense?   What do you base that belief on?
[o6mavi7] (score 24, diepte 0) Bigger question is what happens if he doesn’t make it through the surgery. What happens if he does make it through the surgery and fast forward a few months passes away from natural causes. Start looking for a new job. You’re not getting proper Social Security and everything taken out of you. Apparently everything’s under under the books. It’s all great to pay your bills, but you must also think about your future, and if they pass away, the business shuts down.
[o6mz7gt] (score 13, diepte 1) There's no way this guy is on the up-and-up as far as payroll taxes, Social Security and Medicare contributions, etc. (which is going to screw OP over when they get to retirement age). I know it's a terrible job market but they really need to find a new job ASAP.
[o6m3mad] (score 12, diepte 0) Run so far away from this.
[o6mcgxr] (score 12, diepte 0) I work for a small business which has been terrific as I've learned new skills and the owner encourages and rewards me. The owner trusted me with her company while she had cancer treatment and I successfully muddled through so it can be a learning opportunity. 

We still do paper checks, but I do the payroll and it's not worth the cost for direct deposit or a payroll service. 

All that said, I would go with your gut. If the owner is just treating you like a day laborer -- especially since he already thinks you're looking for another job -- then you should look for something more stable.
[o6m36rb] (score 9, diepte 1) I assumed it was from another chronic condition he and his wife have from not being in good health...diabetes? What kind of foot infection requires toe amputation? Ew.
[o6mpp86] (score 8, diepte 0) Start your job hunt ASAP.

This is exactly the kind of small business that I refuse to work with. An owner taking out their insecurity on everyone around them. He might know the subject of what he built the company on, but he doesn’t understand business and too egotistical to ask for help. He’s conflated his self-image into it in a manner that ensures it’ll never be successful. 

Even if he comes through the health issue with flying colors, there is nothing for you here long term. He’s too possessive to give you authorship over any process, so you’ll never advance, even when you move on. He’s too resentful to teach you, and too controlling to let you grow in the job. Get out as fast as you can.
[o6n40jn] (score 7, diepte 0) GET A NEW JOB NOW. This old weirdo is one mini stroke away from firing you anyway. I worked for a very small family owned publisher once and similar story was barked at all day long especially over money. I'd hand him my invoice (I was paid by the hour) and he'd sigh and bitch over it like I was cheating him, though he was in the room with me every hour I worked regardless. Finally, he would just take me to the bank and withdrew cash for my monthly paycheck and eyed me the whole time like I was robbing him. Insane. Give me a corp with HR please. ANY DAY.
[o6n2hlp] (score 6, diepte 0) What does any of this have to do with Aging Parents?
[o6mopl7] (score 5, diepte 1) More likely both foot infections are due to uncontrolled diabetes.
[o6mxwg3] (score 5, diepte 0) He needs to sign a couple of checks in advance for you. Either he trusts you or he doesn’t.

A bit off topic, but not managing one’s blood sugar has dire consequences, especially for the elderly. Those toes getting lopped off? I venture a guess that lack of circulation is why, meaning healing is going to be a problem. There is no more “bounce back” in one’s seventh decade on earth.

I admire you for doing what you had to do to bring in a paycheck! 🙌
[o6m2zip] (score 4, diepte 0) Definitely start looking for a new job. If he doesn't show up after the surgery and doesn't pay you then he is a breach of your "verbal" employment agreement. At that point you should be able to apply for unemployment. 

Good luck and let us all know how it works out for you.
[o6n3vf0] (score 3, diepte 2) Oh absolutely agreed. I said it to try to encourage him to start thinking about that. Without blowing up his income stream. 

I really really hope he learns marketable skills and can maintain his income till he can move on.
[o6mopl8] (score 3, diepte 0) You’re not overreacting, those are real red flags, and the pay risk is the part to treat as urgent. Before Monday, get clarity in writing on who can sign checks, when payroll happens, and what the backup plan is if he’s out, and quietly start applying elsewhere so you’re not trapped by one fragile setup.

“I need to confirm payroll coverage while you’re recovering, who can issue checks, and the exact pay date, because I can’t afford any gaps.”
[o6p42qc] (score 3, diepte 0) Never ends with two toes. Soon will be full foot amputation or below the knee amputation. Sorry but this can progress quickly with lots of complications.  You need to be looking for employment elsewhere. This is not a stable situation
[o6pveyh] (score 3, diepte 0) You're going to need to bounce. Being 78 and still working seems insane to me let alone running a business. He's not going to be back to work, any surgery kicks you in the ass and you need to rest and heal.
[o6py3xa] (score 2, diepte 1) Nada
[o6namc0] (score 2, diepte 0) Try to find something before he and/or his wife dies so they can be a reference if you need it in your next job.
[o6r4ui8] (score 2, diepte 0) Business and payroll red flags aside, having toes *so* infected that they require amputation is a huge indicator that this guy is not healthy and likely has one or more minimally controlled or uncontrolled systemic diseases going on. At his age, the chances of him keeling over from a heart attack or stroke due to these uncontrolled problems is pretty high. If he doesn't have a back up plan in place for when he faces health troubles, where does that leave you? This situation sounds like a ticking time bomb... Get out while you can!
[o6mcmg4] (score 1, diepte 0) Risky position you’re in.  Unlike others I’d consider turning this into an opportunity- is this a learnable business that you can take over or do better yourself (with or without their permission)??

Simultaneously you should really try to become a formal employee - you might have to do work to get this setup right and he may not go along with it anyway.

And of course be ready for everything to fall apart and to not even get a few weeks of pay.
[o6mmd5k] (score 1, diepte 1) This. If you are actually learning a real “skill” vs just having a job, it may be worth hanging in there, but only you would know that. 

You’d be surprised what happens when you actually discover a career (vs a job). I’m getting ready to retire and I stumbled into something in my 20s that turned into a solid long-term career and I’m in a better place and my younger self couldn’t have even dreamed it. 

But if this is grunt labor, anyone could do it - forget it.
[o6molxc] (score 1, diepte 1) How on earth does OP "take over" this business?
[o6n6mdx] (score 1, diepte 3) OP:

> It’s been tight and stressful, and I took this job quickly because I needed steady income. It wasn’t some long-term career move — it was survival. 

"Buy them out"?  With what?
[o6n84dn] (score 1, diepte 4) Ongoing profit.  Clearly there’s enough money for three people operating in a pretty outdated way.
[o6rsi7l] (score 1, diepte 1 OP) I needed advice about how to deal with elderly ppl and this was the best sub for it 🤷‍♀️
[o6nbyeh] (score 1, diepte 0) just get out of there - the details don't matter too much
[o6p6jnz] (score 1, diepte 0) Please look for something else.
[o6py6l7] (score 1, diepte 0) This isn’t an aging parents issue, SMH.
[o6qot1c] (score 1, diepte 0) This is a question for Ask a Manager, unless your boss is also your parent.

But also, I would be looking for a new job because your boss does not make good decisions.

PS Claude, is that you?
[o6mv1eu] (score 0, diepte 2) Ask what they do and take over the work and buy them out.  If they’re not aligned and the opportunity is good quit and start a new business in the same market.
[o6rv4ja] (score 0, diepte 1) Because they're is no r/AgingBoss sub

I can understand why OP checked in here. Their boss is their work parent.

OP needs to go NC and stat!
[o6m1hkv] (score -4, diepte 0) No one is concerned about the infectious foot disease he is bringing into the office every day?  Get outta there before it spreads to the office.  He's in poor health because he works too much.

