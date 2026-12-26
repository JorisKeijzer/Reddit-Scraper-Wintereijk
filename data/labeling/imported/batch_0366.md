# Label-batch batch_0366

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
Schrijf het resultaat naar `batch_0366.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: xpxl8r, 1u9jahx, 1ir8ea8, ltaakc, 3s1uqq, 1mddath, 1puerik).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD xpxl8r ===
SUBREDDIT: r/walmart
DATUM: 2022-09-28  SCORE: 6  REACTIES: 34
TITEL: OGP shoes and pain advice
POST (source_id=post):
I started working in OGP recently (less than a month), and I'm also not used to standing/walking for 8 hours a day either, but I've tried multiple pairs of shoes new balance fresh foam series, converse high tops (yeah I regretted that day), Adidas cloud foam shoes and tried dr. Scholl work insoles and my feet still begin to start killing me 4-5 hours in and if I take a break or sit down for 30 minutes as part of my lunch it's so hard to try to stand up and start walking again  


I tried various pain medicines Tylenol and aspercreme cream & roll on but nothing seems to work...I don't really know if this is due to my shoes or if it's natural retail pain and I'm just being a dumb crybaby complaining for nothing

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iq6ec6d] (score 5, diepte 0) New Balance and Skechers are great shoes for being on your feet all day. If you're not used to working retail (or walking/standing for 8 hours a day in general), it's going to take your lower body some time to adjust. If things don't improve after a few more weeks, it may be time to seek medical help to be sure there isn't something else going on.
[iq6i9ds] (score 4, diepte 0) My coworker swears by Hokas
[iq6fand] (score 3, diepte 1) That's what I wear, Skechers. Best shoes so far.
[iq6gx9j] (score 3, diepte 0) I started about a month ago. I’ve tried so many pairs of shoes in that month. I cycled through all the shoes I own. My mom gifted me a pair of sketchers max cushion about 5 days ago and they have really made a difference. I am no longer limping to my car. The thicker sole on the max cushions helps so much!
[iq6rnl2] (score 3, diepte 3 OP) Old people on Walmart scooters drive faster than me as I walk all the way to the back of the store at the end of my shift. LOL  
I'm like "is driving a giant car-size hole through the wall just so I can get to my bedroom REALLY that bad?" or googling how much walkers cost  
there is an amazon near me lol
[iq7otbp] (score 3, diepte 0) I am on cap 2 been there four years about three years ago I started wearing Nike air monarch shoes they cost about $80 they are very comfortable and will help with all the walking you do. And it sounds like you maybe getting planter fasciitis and trust me that's extremely painful at times I have had it before but not while working at walmart.
[iq6ptbp] (score 2, diepte 1 OP) That's what I keep hearing from my family "takes time to adjust" yet I went through multiple pairs of shoes and now my current one new balance fresh foam are not really working and it's been like almost 3 weeks since I've had them and my family is just "well, you haven't broken them in" "your feet are swelling cause your not used to your shoes!"
[iq6wvl1] (score 2, diepte 2) If your feet are swelling, compression socks help!
[iq6p87h] (score 2, diepte 1 OP) I have quickly ran out of shoe options I have on hand. I'm somehow able to walk at the speed of a turtle to grab my backpack and lunch after my shift ends but then I get home and suddenly I've turned into an elder turtle needing to lean on everything and waddle like a turtle inside of my house.  
My parents told me that and I tried new balance fresh foam series since that was like the thickest sole I could find on Amazon
[iq6q2w4] (score 2, diepte 2) The turtle thing really got me. If I had to stop anywhere on my way when I would get out the car that’s how I felt lol . Try the max cushions. They are pretty cheap at meijer usually if there is one by you. 50 at the meijer by me.
[iq6liqk] (score 2, diepte 0) I swear by Naot brand shoes. Always super comfortable.  
I have plantar fasciitis so I bought some inserts specifically for that and they really help.   


I've also found Vans to be comfy.  


I made the Converse mistake too, won't ever do that again.
[iq6me3d] (score 2, diepte 0) I've been in OGP for a year (unfortunately), and usually my back would only really hurt if I was dispensing instead of picking, but lately I've been working more and my feet, knees, and back are killing me. One of many reasons I'm in the process of finding a new job. Idrk what advice to offer though, other than maybe talking to your doctor if you have one.
[iq6oel8] (score 2, diepte 0) I went from working desk jobs going into OGP ... I know the struggle because the first couple months will hurt unless you're used to the nonstop walking and/or lifting. For shoes: get a pair of Adidas with the strongest possible canvas soles. Gel cushions may work for you (I used em only once and they tend to bunch up around my toes so I don't really use those regularly).
[iq6pz6y] (score 2, diepte 0) New balance works for me
[iq6slfq] (score 2, diepte 0) I think there is probably a lot of good advice but if you take this seriously your gonna need to see afoot doctor or go to a place that measure the right shoe for you.
[iq73xvk] (score 2, diepte 0) Someone I used to work with recommended bringing two pairs of shoes, and switching half way through the day. Maybe you could try doing that with your two, comfiest pairs of shoes. You’re not being a crybaby either, I don’t think it’s normal to be in so much pain everyday like that.
[iq821wv] (score 2, diepte 0) I had this same issue. It got better after a month or so. But man did it hurt to take a step. I looked it up I think it's swelling in the feet. Even in my days off it was tough. But now they don't hurt. Either got used to them or these scholl insert things are working. Guessing it's more I've gotten used to walking in concrete all day
[iq6q7qv] (score 1, diepte 2) They’re too expensive in my opinion if it makes any difference, i wear sketchers with memory foam inserts, and it’s not painful and relatively affordable. But I also used to run around wearing vans all day for 8+ hours so I think anything is comfier than those
[iq6ou2y] (score 1, diepte 1 OP) I've been designated as 'tote person' by both my TL's only management hates if I only do totes and because my hours are currently later in the day I'm mostly staying in place doing totes I'm trying for the earliest hours if I don't switch departments cause then it's so so much easier to keep totes caught up and I can do deliveries
[iq6smcf] (score 1, diepte 0) Honestly it took me a good couple months to get used to it. I have all kinds of shoes 2 Hoka, 3 different brooks, 4 different adidas, asics, ranging from $45-170 they are all about the same. I used memory foam inserts and arch support.
[iq6tztl] (score 1, diepte 0) I wear skechers max cushioning and I also add some very supportive arch insoles. It helps alot. But honestly, you will have to tough it out for a while for your body to adjust to your new job as well. 2 months at least.
[jz5flyn] (score 1, diepte 1) i second this, i was in so much pain there was this time i was convinced my big toe and ring toe broke and i was walking on it ''broken'' i end up doing a soak and survived enough to sleep because i couldnt even sleep from the pain in the vverryy beginning, anywho i go through another 2 1/2 weeks of slight pain and i just needed to be off my feet for 3 minutes but it just stopped one day, i get aches on my last hour idk why so.
[iqbrwlv] (score 1, diepte 1) Who ever downvoted doesn't even know what zero drop is.  They are flat basically like  level so extra pressure isn't out on your forefoot and especially toes.

If the op tried everything which I doubt there has to be a sneaker out there for you.  If not you gotta get a sit on your ass job instead
[iq8zfh8] (score 1, diepte 1 OP) I don't really know it kind of is from standing in place while doing totes cause I noticed if I'm doing a lot of depense or picking like I am today I don't really have a lot of pain unless I sit for a couple minutes
[iq8nlly] (score 1, diepte 0) You a boots person? Just recently got me some thorogoods and fuckin love em. Kind of expensive tho. Other than that my other favorite pair of shoes were from Rockport. Step away from your designer shoes, look up what nurses and runners use. There's a pair of sketchers that have a biiig sole, kinda rounded, its a runners shoe. But like im sure most people have said, you just have to get used to it. Ive been in retail for like 9 years, my feet do not care anymore lol
[iq9b5ye] (score 1, diepte 0) Made in American new balance are the ones my podiatrist recommended to me. They are expensive but they will help and the last a long time.
[iqa11pl] (score 1, diepte 0) If Insoles don't help it's just something that you'll have to wait to go away. your body will eventually adjust.

Some things that could also be:
Do you have flat feet or a high arch?
You could, maybe have poor circulation to your legs/feet.
Are you a very heavy person? Very tall? Tall people tend to have aching feet more than short people, and well, heavy people for obvious reasons.

There is no magic pair of shoes that will fix this entirely. Fact is standing so long without rest is very unnatural and it takes time for the body to get used to it. Good luck.
[le7wjhj] (score 1, diepte 0) Hykes Pinnacle are great if your on your feet all day.
[lfbw5zv] (score 1, diepte 1) Don't listen to this person, they post exclusively about Monsia or Hykes and nothing else because they are working on behalf of Monsia/Hykes. Moreover, they are a rip-off of other products (such as Monsia being a complete knock-off of Jolie), word-for-word, picture-for picture. Look at their comment history to see how all comments are about "being a customer" for Hykes or Monsia.

Do not trust anything this account says, or anything on their website.

Proof: [https://imgur.com/a/tNKaNMe](https://imgur.com/a/tNKaNMe)

All the below users are part of the same scam, and you can check all their comments will either be about Monsia or Hykes products - they're all paid-for bot accounts pushing crap-quality Chinese knock-offs:

[u/Ok\_Lengthiness179](https://www.reddit.com/user/Ok_Lengthiness179/)

[u/krisco1234](https://www.reddit.com/user/krisco1234/)

[u/AlbatrossHot1435](https://www.reddit.com/user/AlbatrossHot1435/)

[u/Ok\_Tea\_437](https://www.reddit.com/user/Ok_Tea_437/)

u/[Remarkable\_Total\_504](https://www.reddit.com/user/Remarkable_Total_504/)
[iq6hwlt] (score 0, diepte 0) Hoka Bondi
[iq6peq9] (score 0, diepte 1 OP) ;; my feet are too big for that company very sadly
[iq6rt79] (score 0, diepte 3 OP) welp maybe I need to suffer months of vans and then change to actual shoes and I will feel like heaven has touched my feet lol
[iq706wl] (score 0, diepte 0) I bought nice work boots for another job, took the inserts out and slapped them over the inserts in my shoes. Those work boot guys know what they are doing! Double inserts baby! I walk on clouds all day.
[iq71h7f] (score 0, diepte 0) I love our work shoes and I put our generic $7 inserts in them.  I walk 8 miles a day avg and I’ve never had tired legs or feet.  I’m 62!
[iq79jbz] (score 0, diepte 0) I had to switch to zero drop style sneakers.  Altra is the name.  Altra Escalante

I had pain in my big toe and this solved it
[iq7dsrj] (score 0, diepte 0) Cloudfoam pancakes too fast for me. Boost by Adidas is better, or Lightstrike. Hovr and Flow by Under Armour is amazing. Air Strobel by Nike is also really good
[iq7j8qs] (score 0, diepte 0) you could get a ton of shoe recommendations here, but honestly just try to take care of your actual feet when you are home. Get rest whenever you can, put on some compression socks either after a shift or try them during too! foot baths, use the ball massage technique like [this one here](https://youtu.be/TJJlrs_z41A) and start doing some stretches before you go to work. Try to do some on your break too.
[iq80j7g] (score 0, diepte 0) Sometimes orthotics are the answer. If you’re flat footed or your legs aren’t lined up you can walk weirdly which makes you hurt. 

Also changing jobs and activity level can be super painful for a few weeks until you get used to it. 

If you still hurt after a few weeks maybe look for a chiropractor or whoever in your area to see if you walk funny.

=== THREAD 1u9jahx ===
SUBREDDIT: r/walmart
DATUM: 2026-06-18  SCORE: 13  REACTIES: 34
TITEL: spent 170 on warehouse shoes and my feet still hurt by lunch
POST (source_id=post):
started at the DC about 6 months ago. thought i'd invest in good shoes upfront. bought some boots marketed for warehouse work. heavy, supportive, 170 down the drain. by 11am my arches are on fire. tried insoles too, another 50 still hurts. i'm limping to my car most days.

any other stockers found something that actually lasts on these floors? or am i just doomed to hurt forever.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[osgrrmb] (score 27, diepte 0) Compression socks
[osgpjxr] (score 18, diepte 0) Hokas. I walk around 5 - 10 miles a day and have flat feet and every shoe and boot I've tried makes me hobble out the doors at close. I bought Hokas with support and no more pain for me. It's what nurses and doctors wear so they're perfect for being on your feet and running around for 12 hours.
[osgz557] (score 11, diepte 0) I'm a Brooks fan but I've tried on Hokas and they seem really good too and I have friends that wear them. Either way you'll be spending about $150 but if you can, might I suggest buying 2 pair of whichever you choose and switch them out daily. Good for both your get and the shoes.
[osh0fpj] (score 7, diepte 0) Many people buy the wrong size shoes/boots.
If you gonna drop that kinda cash for work.
Go to a pro to get the right fit.
If you did take them back
[osgvz7x] (score 6, diepte 1) Gotta say, I see all the nurses wearing them. Look at people who spend their day on their feet and see what they're wearing.
[oshdzdc] (score 4, diepte 0) Brooks shoes are good
[osic9nk] (score 3, diepte 2) I got the Graviota 6 after taking their short little quiz and it's what was recommended by them and I love them. I put in "For my job" and "Medical profession" in the two questions that ask.
[osgo9ul] (score 2, diepte 0) Get you some of those shoes that chefs and kitchen staff wear. They're made for being on your feet all day. You could also try hiking shoes.
[osgp7w8] (score 2, diepte 0) Been walking from one end of a supercenter to the other all day long for years, and the hokas I treated myself with for my bday are the best thing I've ever owned. I no longer hobble from my car to my front door after a shift.
[oshyor5] (score 2, diepte 1) Did you get the walking or working variety?  (Im not sure if it even makes a difference)
[osjg0eq] (score 2, diepte 1) I am a recent convert to the Hoka cult at our DC. I bought some after talking to others who had them. Bought the Bondi 9, wore them to work that night. Immediate life changer, no more back and leg pain after a 10 hour shift.
[osh6pc3] (score 2, diepte 0) On cloud.
[osh70iu] (score 2, diepte 0) Compression socks will be your best friend. Trust me.
[osscb27] (score 1, diepte 1 OP) Hokas are a solid recommendation. i know a lot of nurses and docs who swear by them for long shifts. worth the investment if they keep you off the floor
[oss8e4v] (score 1, diepte 1 OP) thats a solid suggestion. compression socks can make a huge difference for foot fatigue on those concrete floors. definitely worth a shot
[osgvhc8] (score 1, diepte 0) Balega socks. oboz shoes. Get good socks.
[osgxbcv] (score 1, diepte 0) I use to have issues with my feet. But since I have been wearing “Whites Perry select boots” I haven’t had an issue. They are $344 right now but completely worth it. Mine are 2 years old, I just replace the insoles every year, clean and oil thoroughly every 3 months.
[osgxvpt] (score 1, diepte 0) New Balance 1080 is what I wear and they’re very comfortable.
[osse0me] (score 1, diepte 1 OP) good point about Brooks too. rotating two pairs is solid advice, helps both your feet and the shoes last longer. smart move
[osgzg96] (score 1, diepte 0) I work stocking at my store. I’ve found lightweight is better than stability. I have [Skechers Men's Max Cushioning Endeavour Sneaker](https://www.amazon.com/icdp/B0D5SMDC91?icdpClientId=buyAgain&icdpRequest=rePurchase&icdpExp=T4&ref_=pd_bap_m_grid_rp_0_1_ec_gf_icdp_ba_msp_ingress&clientRefMarker=pd_bap_m_grid_rp_0_1_ec_gf&heartsTeamIdentifier=buyagain&psc=1&heartDisabled=false#)
[ossfra4] (score 1, diepte 1 OP) getting a proper fitting is key. most people wear the wrong size and dont realize it until its too late. worth the trip to a pro
[osh20u9] (score 1, diepte 0) Adidas. I try on multiple pairs til i find the right ones
[osh4kfk] (score 1, diepte 0) Merrell.
[oshspn8] (score 1, diepte 1) Seconding on cloud, I've been enjoying mine
[oshtbon] (score 1, diepte 1) Agreed! If your feet swell, they will hurt.
[oshblad] (score 1, diepte 0) I wear Sketchers with Dr.Schols plantar fasciitis inserts. I also keep a steady supply of Tylenol in my lunchbox and I take prescription arthritis medicine daily so I have a bit of a edge on the pain front. Change out the inserts every 3 months if you can afford it. I'm overdue to get new ones but I just got brand new shoes a month ago.
[ossk5za] (score 1, diepte 1 OP) Brooks are solid. i know a lot of people on their feet all day who swear by them. worth looking into for sure
[oshfjpb] (score 1, diepte 0) Boots take a while to break in. They will hurt you for a couple weeks but then will last a couple years or more. Especially if they’re timberland
[oshj15q] (score 1, diepte 0) Go get your feet scanned at a running shoe store. I did and I was wearing shoes a size too small and found out I was using the wrong arch support
[osiadtu] (score 1, diepte 1) THIS
[oshlxxy] (score 1, diepte 0) Moc toe wedge boots with steel toe. Try a few different brands, but ya you will drop at least $150 or more on a good pair. On the bright side, they will last you a minimum of two years. I have thin feet so I threw just a cheap pair of foam insoles in them to keep everything snug. I have no problems walking the concrete floors all day.
[osht2cl] (score 1, diepte 0) If the shoes hurt you, can you send them back?
[oshxl8q] (score 1, diepte 0) I agree with the people saying Hoka or Brooks.  You might have went in the wrong direction with the boots.  Both Hoka and Brooks are very light and fluffy and I can't imagine whatever you bought marketed as a boot is anything but heavy and clunky.  

I personally work on my feet all day and own 2 pairs of Brooks Ghosts.  They are so light it doesn't feel like wearing much at all in the morning.  By the end of the day only a few light aches.  I do need arch support as well, but those cheap half insoles are fine.  I imagine you went with boots to protect your feet from heavy falling objects.  The lighter sneakers will do nothing in that regard, but I guess you can't have everything.

I didn't personally like Hoka, but I know people who own and swear by them.
[osibkyo] (score 1, diepte 0) Honestly I always did best with Running shoes, both Nikes and Brooks. Plus don't forget decent insoles because it helps IMO. I also go for nice wool socks but that may just be preference. Sadly, your feet will take time to get used to being on your feet all day
[osigimm] (score 1, diepte 0) I have Orthocomfort shoes. I got a bone spur on my left heel from poorly insulated shoes. Every step hurt. Bought these and my foot pain went away. Mind you after half a year they're already wearing down enough I should get a new pair, but they were only like $80 instead of $150-200 for fancier shoe brands. They're technically made for diabetics I think, but I've never had comfier shoes, especially at this price point.
[osihibh] (score 1, diepte 0) I bought tennis shoes from Walmart and my feet never hurt
[osis69u] (score 1, diepte 0) Im in to barefoot shoea but im super cheap so i get the Whitin transitional barefoot shoes on amazon. Had a corn on my toe for like 3 years and its now totally gone. Just wore out my fifth pair, bout to get some more.
[osjag95] (score 1, diepte 0) I just wear some Nike running shoes. Nice and light.
[osm3v5b] (score 1, diepte 0) Compression socks (light compression) plzzz go to a good shoe store that does foot scans for free

=== THREAD 1ir8ea8 ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-02-17  SCORE: 1  REACTIES: 34
TITEL: Safety shoes
POST (source_id=post):
Is there a way to get an accommodation to not have to wear safety shoes, I don't even know if the shoes are the problem, I've tried 5 different ones and the pain on my foot is excruciating, tried a bunch of insoles and pads for the arch and heels but still in awfull pain, my arch is swelling and even got little veins showing up when there wasn't any visible ones there

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[md6eh47] (score 6, diepte 0) Go to a podiatrist and have them measure your feet and the shape of your feet and have them recommend shoes

Then get yourself a pair of external composite toe protectors 

That is what I do and I got these

https://a.co/d/0YIOYnA

My feet feel awesome now

I use my Zappos credits to buy nice comfy socks and insoles
[md6dyfc] (score 5, diepte 0) What do your regular shoes look like? Like tennis shoes? Vans, docs, Nike? This sounds more like you should go and see a podiatrist rather than blaming the shoes.
[md6kycy] (score 4, diepte 2) With my Amazon insurance it was a $30 copay

If you have a "Good Feet Store" near you they have free fittings and recommendations by pedorthists who are trained people just in shoe fittings. They have all kinds of gadgets to measure your feet and the shape of your feet
[md6cww1] (score 3, diepte 0) I doubt it. They are mandatory and nobody wants to wear them. I suppose if you could find a doctor to give you a note that says you can’t wear them then maybe it’s possible to get an accommodation. Seems like a long shot though.
[md6gg6u] (score 3, diepte 0) No, they're a necessity in the warehouses. But feet hurt because of standing still so much. When you're walking it's less painful. So take walks and like everyone else says, see a podiatrist.
[md6icy9] (score 3, diepte 0) Using too much arch support is a big mistake if you don't have high foot arches, and most people don't have high arches. You're basically torturing yourself for no good reason if this is the case for you.
[md6dadq] (score 2, diepte 1) You can't get an accomodation for not wearing safety shoes. They are mandatory at any place in the building
[md8490q] (score 2, diepte 2) I have an accommodation to wear metatarsal covers over my regular shoes.
[md6dc5i] (score 2, diepte 0) Apply for a corporate position or customer service remote position they got tier 3 and 4 corporate positions and tier 3 customer service remote jobs also
[md6l985] (score 2, diepte 3 OP) Thank you, now that I know the co pay average Im going to see if I can make an appointment, thank you so much
[md6okia] (score 2, diepte 0) Get your shoes like 1 or 2  sizes big. I wear a 6 1/2 and got a 8 in the reeboks. Feels like I'm barefoot it's heaven.
[md6c6su] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[md6u20c] (score 1, diepte 2) They are only mandatory for people without accommodations. People with accommodations will wear a different type of toe protection
[mdava2c] (score 1, diepte 3) So in other words you have safety shoes and you don't really need an accomodation for those anyone can use them as when you have them on you have OSHA certified foot protection
[md7ni6w] (score 1, diepte 1 OP) Yea, I will go next month, I have have save up a few hundreds, I know they will tell recommend me a shoe for whatever I have, I really want to get my feet scan, it's insane, I never had this issue before it was the first day at the warehouse that it happened
[md6k4q2] (score 1, diepte 1 OP) How much have you spent on a podiatrist? I really want to know cause I don't have any money, I just got insurance from Amazon, i really want to go but my financial situation
[md6pjrg] (score 1, diepte 4) No problem, good luck to you
[md6fej6] (score 1, diepte 0) Get a note from a podiatrist saying you can't wear safety shoes because.... have them fill in the blank
[md7nbh0] (score 1, diepte 1 OP) It brings a tiny bit of relief, without it it's worse, I have to apply diclofenac cream before work and at lunch, it's crazy
[md7o0pq] (score 1, diepte 2) You have to wash that stuff off before you put more on or it doesn't work
[md6lot3] (score 1, diepte 0) Is it possible you have flatter feet and too high of arches?
[md7n72o] (score 1, diepte 1 OP) It's hard to tell, I'm going to try and go to a professional soon, just can't right away financially, paycheck to paycheck sadly
[md7mw79] (score 1, diepte 1 OP) Im 9 and I'm currently wearing a 10.5 😔 I keep trying everything, it's sad honestly
[md7n2c9] (score 1, diepte 1 OP) The weirdest part is that I still have issues with my toes as well, like how is that possible, it's a huge shoe,  it's supposed to be wide but it doesn't look like it
[md6sn4h] (score 1, diepte 0) You can get an accommodation if you have something like plantar fasciitis I believe but you would have to have a pair of the shoe covers for your toes.
[md6ulat] (score 1, diepte 0) I like the keens. 

Insoles are crucial. Don't mess with anything that says "arch support" unless it says "low arch." I find the orthotics more comfortable than the gel Dr shols. Lastly, some insoles are too thick and the tighter fit can cause foot injury esp on uneven surfaces.
[md73am4] (score 1, diepte 0) Have you tried Keen ?? They’re the most comfortable, widest toe box . Opt for the wide and size up one or 1.5 sizes.
[md7mro0] (score 1, diepte 1 OP) Those were the firsts ones I bought from zappos, I have 2 of those
[md75hum] (score 1, diepte 0) Have you tried compression socks as well? Those helped me a ton with insoles. I have flat feet.
[md7mpmg] (score 1, diepte 1 OP) Yeah, sadly it doesn't help
[md7oh3d] (score 1, diepte 2) Dang, sounds like you need to go to the pros. I was stagnant not active and when I joined an FC my legs and feet were killing me. I couldn't get up the next day.

I quit after a week and joined a DS. Same pain came back but I hugged it out and after a week or two I either got used to it or adapted to it. But I did lose a lot of weight.

I went with Wide shoes, plantar fasciitis insoles, compression socks. Those three helped.

Hopefully you find a solution!
[md7oltv] (score 1, diepte 3 OP) Thank you, hopefully soon I'll go see a podiatrist, fingers crossed
[md6j3j6] (score 0, diepte 0) The location offers external composite shoe covers. They're ugly, but you can wear normal shoes & just put those on over em. Ask your HR or AM where they're located. They should have a cabinet full of em.
[md705so] (score -1, diepte 3) Yes the shoe covers but anyone can wear them as they are OSHA approved you don't need an accomodation to wear them

You however can not be on the floor without safety shoes

I went round and round and round with HR, Safety, Sr Leadership, my Building GM, Corporate HR, DLS and anyone else who would listen 

I had a note from my podiatrist, and my foot surgeon. 

So now I wear the shoe covers on my toe and they are fine

=== THREAD ltaakc ===
SUBREDDIT: r/FedEx
DATUM: 2021-02-26  SCORE: 13  REACTIES: 34
TITEL: My package has been in El Paso for over a week. Praying for everyone in Texas. Satellite just shows white. Whole state must be buried under feet of snow by now.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gowny6x] (score 3, diepte 0) Thoughts and prayers
[goz267t] (score 3, diepte 5) My Alienware PC has been in El Paso since February 18.  2-day express shipping too.  FRUSTRATED!
[goxku27] (score 3, diepte 6) Best wishes. Memphis has an absolute crap load of inbound, and out bound flights tonight. I’ve never seen so many. They’re really digging out of this mess this weekend. Thanks for the award btw, I appreciate it :)
[goxmefe] (score 3, diepte 0) My Dell PC shipped on the 18th has been sitting there with no update as well. It's been 70+ degrees for a week. I understand delays but this with no info at all about any possible clue about when I might expect it is unacceptable IMO.
[goxe71h] (score 2, diepte 0) Any updates? I plane from El Paso arrived in Memphis 6hr 37min ago.
[goxf3pd] (score 2, diepte 3 OP) Thank you, I really appreciate it. I saw someone else in the same situation, with the same purchase had theirs scanned in Memphis.
[goxfuk9] (score 2, diepte 4) Good, well they’re supposed to start speeding things up a lot this weekend. I figure you’ll have it no later than Monday or Tuesday. I’ll keep an eye out for any Memphis bound planes from El Paso for you.
[gp8h1y4] (score 2, diepte 6 OP) You get updates on your PC yet?
[goxkbg4] (score 2, diepte 5 OP) Nice. Hopefully my PC is on there. I just want it to not be "pending" anymore
[gp1nllh] (score 2, diepte 9 OP) I'll let you know. At this point it is almost comical. Basically like "Yoo my PC is in El Paso, never would've guessed!" 

Still no movement as of now. I guess I'll have to contact FedEx if theres nothing by Monday
[gp2g9fh] (score 2, diepte 9 OP) Just landed in Indianapolis! I had 2 day shipping, so now it is just a matter of whether they stick to that or it gets stuck again
[gp2i0rj] (score 2, diepte 11 OP) Do you happen to know if it is likely for me to get a new delivery date or will it be pending until it arrives?
[gp2mqqc] (score 2, diepte 13 OP) Nope. In WV, so its still got a way to go
[gp2qc7o] (score 2, diepte 15 OP) Probs Pittsburgh. That seems to be where everything goes. Thanks for looking into it though. I'm just glad its not lost
[gp8ihz6] (score 2, diepte 19 OP) Good luck. It's definitely tough waiting for something when you don't know what's going on with it. Especially the more expensive/valuable things. Thanks for following up
[gpda59f] (score 2, diepte 21 OP) I did! I got it a couple hours ago. It was in 4 boxes one inside of the other. Lolol.  Everything I wanted!
[goxei98] (score 1, diepte 1 OP) Nope. I still have nothing. That would be a long latency, but maybe it'll get scanned there. Did you have something going through El Paso as well?
[goxey3i] (score 1, diepte 2) No, I haven’t. I just figured I’d check for you. It’s possible they may not scan your package, or sometimes the updates take a long time to come through.
[gp8maic] (score 1, diepte 7) I did finally last night at 10:35pm..its in Memphis now
[gp8me74] (score 1, diepte 8 OP) Nice. I think mine will be delivered tomorrow. Best of luck, let's hope they work and stayed dry
[goxibtj] (score 1, diepte 4) There is a FedEx plane coming from El Paso scheduled to land at Memphis at 11:22pm tonight.
[goy6t2a] (score 1, diepte 6) Any updates? El Paso flight is 20min away from Memphis.
[gozjkfo] (score 1, diepte 7 OP) Still nothing as of this morning. Seems like people with packages stuck longer and shorter have seen it move. Hopefully today is the day
[gp1mrwj] (score 1, diepte 8) Not trying to get your hopes up again, but a plane from El Paso is 7min out of Memphis rn.
[gp2gi2m] (score 1, diepte 10) Lol, good. I saw that plane earlier, I didn’t wanna bother you with false hope again though. Hope it gets to you soon.
[gp2lt96] (score 1, diepte 12) It will likely be pending until it gets to the destination facility, or on the truck for delivery. I believe FedEx has made almost everybody’s scheduled deliveries pending, due to the substantial delays. It’s possible it stays pending up until it’s on your doorstep though, just unlikely. Do you live in Indiana btw?
[gp2q16a] (score 1, diepte 14) Ok, I checked multiple airports. Including Yeager which is apparently the largest airport in WV. I’m not seeing any flights heading that way, but I’m not very familiar with that area so I could’ve overlooked it. Anyway Indianapolis isn’t to far from WV, so it may be shipped the rest of the way on an 18-wheeler. I can’t see a big FedEx plane traveling such a short distance, when they have a very large fleet of 18-wheelers that are perfectly capable. I’ll still keep an eye out though.
[gp8gugl] (score 1, diepte 16) Any updates?
[gp8gzcc] (score 1, diepte 17 OP) Yes it made it to Pittsburgh this morning. Assuming it'll be out for delivery tomorrow. Now the only hoping is that it'll show up in 1 piece
[gp8hi31] (score 1, diepte 18) Yeah, that’s definitely a concern. Now, I just need my package to leave Memphis. I wish I could get them to put my package on my plane when I go back there, unlikely though😆
[gpd6hr5] (score 1, diepte 20) So, ya got it yet?
[gpdad4v] (score 1, diepte 22) Great to hear! You’re not gonna believe where mine is... Memphis. Crazy right? Who could have any idea?!
[gpdisgd] (score 1, diepte 23 OP) Its gotta catch that Grizzlies game. Good luck!
[goxp8ao] (score 1, diepte 1 OP) I agree. If they had said it would be 2 weeks and then moved ahead of schedule I would have felt better knowing at least theyre covering stuff

=== THREAD 3s1uqq ===
SUBREDDIT: r/running
DATUM: 2015-11-08  SCORE: 59  REACTIES: 34
TITEL: After running 5k today, my toes were numb and it felt like liquid was sloshing around in my feet. What can I do?
POST (source_id=post):
I'm assuming it has something to do with poor circulation, because my Achilles tendons were very tight even though I stopped a couple times to stretch. But toward the end of my run, like I said, my toes were numb and my feet felt sloshy. I walked about half a mile afterward to cool down, then went to the gym and stretched some more before the workout. It took about 20 minutes for the numbness and tightness to go away. Did I just not stretch enough before I ran, or what do you think?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cwtj5j0] (score 22, diepte 0) Had this problem a few months back. Experiment with different ways of lacing your shoes. Should do the trick.
[cwtc70e] (score 10, diepte 0) were your toes/feet really pale afterwards? it does sound like poor circulation or mild frostbite
[cwtfrwu] (score 8, diepte 0) I've had problems with foot numbness, and changing to [straight bar lacing](http://www.fieggen.com/shoelace/straightbarlacing.htm) has helped. By the way, I've read that numbness usually results from pinching a nerve rather than circulatory problems.
[cwtmd9i] (score 5, diepte 1 OP) I didn't check while they were numb since I went to the gym after the run, and they weren't numb by the time I left the gym. It was only about 60F (15C) during the run, so it wasn't frostbite. My ankles and calves felt abnormally tight so I think I didn't stretch enough before/during.
[cwtm9ci] (score 5, diepte 0) I would recommend getting checked out by a doctor. Nerve/circulation problems shouldn't be ignored. At the very least you'll get some peace of mind from knowing either way. Even if nothing has really changed since your XC days, getting checked out would still be a good idea. 

Do you get this problem when walking or just running?


EDIT: for the tightness in the gastrocnemius and calcaneal tendon, you may try moist heat before running. Don't heat for more than 10-15 minutes.
[cwtbjb8] (score 4, diepte 0) were your shoes too tight?
[cwthuzs] (score 4, diepte 2) Feet swell up when you run. I also easily slip my shoes on before I run but I wear a size and half larger then normal shoes. My feet swell so much when I run that I have to go much larger then normal.
[cwtodhd] (score 4, diepte 2) Definitely stretch more. I use a lacrosse ball on my lower legs regularly.
[cwtjqb0] (score 3, diepte 1) There are several different lacing options that are good depending on the kind of pain you have.  I found Lydiard Lacing good for pain related to tightness near the top of the shoe.
[cwtgn39] (score 3, diepte 0) get some compression socks. it will help promote venous blood return back to the heart. the numbness is a nerve issue, but if there is bad circulation with no return you might be third spacing and affecting the nerves.
[cwtmksg] (score 3, diepte 1 OP) It seems so obvious now. I should have known.
[cwtbp2z] (score 2, diepte 1 OP) I don't think so. I slip them on, actually. My feet are very narrow and flat. But I used to run xcountry in high school 7 years ago, and this is only the second time this has ever happened. The first time was a couple weeks ago. I don't think I'm doing anything different than during the thousands of previous miles.
[cwtmfps] (score 2, diepte 1 OP) Thanks for the advice, I'll try it out!
[cwtme8i] (score 2, diepte 1 OP) Thanks :)
[cwtkd34] (score 2, diepte 0) I get this if my laces are too tight, pinched nerve maybe?
[cwtn6o4] (score 2, diepte 0) I had a similar issue while running on concrete, switching to asphalt/dirt helped. It was the repetitive trauma for me and would always happen around mile 5. Your case might be different but worth a try.
[cwtnra8] (score 2, diepte 0) As others have said could be the laces. I have those elastic ones and I get this when I get new shoes and have done them up too tightly. However if it happens a lot I guess it could be a Mortons neuroma and you should see your dr. 
https://en.m.wikipedia.org/wiki/Morton%27s_neuroma
[cwtoiiy] (score 2, diepte 0) i was having the same problem, i loostened the laces around my toebox and it fixed it right up, even if you can slip your shoes on the lacing down by your toes may still be to tight
[cwtoy9z] (score 2, diepte 0) I used to have toe numbness in college (it would get so bad that it would extend up into my calves eventually).  As one commenter guessed regarding your condition, mine was brought on by nerve inflammation.  A doctor prescribed orthodics to fix it.

20 years later, I picked up running about 8 months ago, and my nerve problem flared up again.  Went to the doctor, he gave me metatarsal pads to put in my shoes.

Also, as has been mentioned, you are probably lacing too tight.  Easing up on the laces has helped me too.
[cwtqnne] (score 2, diepte 0) I actually leave my laces somewhat loose. Sometimes I use those bunji laces and they help for this problem as well.
[cwtrco8] (score 2, diepte 0) What kind of stretches are you going pre-run? It is important to do dynamic stretches before exercise and static stretched afterwards.
[cwtreox] (score 2, diepte 0) Well I hurt my back sitting in a car of all things and basically I pinched my static nerve.   My right foot is half numb and my leg is weak.   I can no longer run but maybe you have something similar?
[cwtupew] (score 2, diepte 0) Try really thin socks  - for some reason I always get this when I use proper running socks (which are quite thick)
[cwwak7w] (score 2, diepte 0) I had what sounds like a similar problem for the longest time. Every time I hit 2.75 miles, my feet would go numb, and if I continued running, it would spread up my legs. I tried different shoes, socks, and everything I could think of to no avail. School then ended for the year, and I worked in a warehouse where I wore surprisingly comfortable boots all day instead of my normal daytime Adidas Fashion Athletic flat-bottomed shoes with no support (I wore them all day, but never for running).

The numbness stopped and I eventually started running 7 miles a day with zero problems. At the end of the summer, I went back to school, started wearing my same old daytime shoes with no support all day, and the numbness while running came back.

I try to wear cheaper running shoes as daily shoes now, and when I do, the numbness stays away. When I go back to my other shoes for a few days in a row, the numbness comes back. It's kind of weird.
[cwtmfb9] (score 1, diepte 1 OP) Good idea, I'll get some. Thanks!
[cwtme14] (score 1, diepte 1 OP) My shoes are loose enough to slip on, so I don't think it was that :/
[cwtm4qv] (score 1, diepte 0) >After running 5k today, my toes were numb and it felt like liquid was sloshing around in my feet. What can I do? 

Avoid running through puddles.
[cwtmjxi] (score 1, diepte 1 OP) I'll go to the campus doctor tomorrow. I don't remember ever having this problem. I saw a chiropractor a few years ago, and he said my tendons were pulled abnormally tight through my legs, so it might be related to that? It never happens when walking, which I do a lot of. I've recently been running a lot less to try and bulk a bit, but the weather was nice so I went today. I might have just done too much with stretching too little, but I'll see what the doc has to say tomorrow.
[cwtn9wg] (score 1, diepte 1 OP) The cross country track I run on is a mowed path around a field so the problem isn't the surface :/
[cwtp2qk] (score 1, diepte 1 OP) I'll try that, thanks!
[cwtp416] (score 1, diepte 1 OP) Thanks for the tip. I'll see the doc tomorrow and maybe he'll recommend something.
[cwtywus] (score 1, diepte 1 OP) I did dynamic, but admittedly not much. Just about 1 minute of them. Can insufficient stretching cause this?
[cwtp264] (score 0, diepte 3 OP) You're the first haha
[cwttbmk] (score 0, diepte 0) Stop running on the beach.

=== THREAD 1mddath ===
SUBREDDIT: r/walking
DATUM: 2025-07-30  SCORE: 20  REACTIES: 34
TITEL: What shoes did you get to walk long distance
POST (source_id=post):
I need a new pair of shoes, my feet hurt so much after I walk. I currently walk around 4-5km a day. What are the best affordable shoes for walking?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n60p39s] (score 11, diepte 0) My husband turned me onto Brooks sneakers. I got myself a pair of Brooks Ghost 2(?) I forget exactly which ghost ones I got but I love them. They are breathable, incredibly comfortable, I don’t get foot cramps in them and I’ve had them for over a year and they still look brand new.
[n60ugif] (score 8, diepte 1) Seconded. I Brooks Ghost have been awesome for me. I’ve got a few hundred miles on my first pair and recently forgot to take them on an overnight trip so I stopped in a DSW and grabbed an identical pair which I’m holding as a backup.
[n621unn] (score 8, diepte 2) I third this. If you have high arches, Brooks Ghost is the most comfortable shoe. I can get 20k steps in and my feet don’t hurt.
[n610l6l] (score 8, diepte 1) I do walk every morning. My old Skechers, though looked in great shape still, lost their comfort.  All of a sudden both my metatarsals were killing me.  I went to a running store near me, got a free foot assessment, bought Brooks Glycerin sneakers, Currex insoles and Oofos recovery shoes.  It made a difference.  Not cheap, but I am a firm believer you should never be cheap\* on shoes.  Your feet are very important.  Look at last year models, they are usually on sale.  You may not have the same issue I have or need all.

I do buy 1/2 size larger in sneakers because your toes need room.

\*Three things I always say you can't be cheap on - shoes, mattress, or insurance.  You want quality.
[n60vm7z] (score 5, diepte 0) I would second the recommendation that you get assessed at a running shoe store. I didn’t love their recommendation for me exactly but it led me to a comfortable New Balance sneaker that I wear now and prompted a doctor’s visit.
[n60xmi6] (score 5, diepte 0) Asics Nimbus. It’s like walking on a cloud but with decent structural and arch support. Ymmv because everyone’s arch and pronation type are different, but I love shoes with extra cushion.
[n60wp1v] (score 4, diepte 0) If there is a running store in your town, go visit it. They do a free assessment of your walking stride and pressure points and recommend you models of shoes that will help you with foot pain. You don't have to buy shoes from them but right down the shoes that feel good and see if you can order them online for cheaper, especially if they are an out of season color. 

For me, Brooks Adrenaline series and New Balance Fresh foam provide amazing stability and comfort. It changes my whole body alignment.
[n60pwgm] (score 3, diepte 1 OP) Cool I look at those
[n631vzc] (score 3, diepte 1) Came to say Brooks Ghost 2. Wearing out my first pair with a second pair ready to go.
[n656ufw] (score 3, diepte 1) I have Brooks Ghost Max and have never been able to find a shoe that fits my wide toe-box and I can confidently say these are THE SHOE. I will never purchase any other lol
[n60t0n6] (score 3, diepte 0) What kind of pain are you experiencing? Soreness or something else? I would make sure the shoes you pick are good or you - try a running store with the foot analysis; you may need specific support.
[n61crve] (score 3, diepte 2) I wear Altras and their wider toebox is great.
[n60xn02] (score 3, diepte 0) Hokas (both Bondi & Clifton models) have been a game changer for me. I definitely recommend trying them at a store first.
[n6575bc] (score 2, diepte 2) My credentials: My monthly average for steps in July was 25k! Prior to Brooks, I wore Hoka Clifton’s and these are better 100%
[n61dhzt] (score 2, diepte 3) That's the words I was looking for, wider toebox.
[n60w7rd] (score 2, diepte 0) I have the Nike Motiva waking sneakers. Super comfy rocker sole m. Can walk in them for miles and miles without making my feet tired.
[n6140tn] (score 2, diepte 0) Oncloud Cloudflyer 5 + Hoka Bondi 9
[n614dx7] (score 2, diepte 0) I agree with everyone to have your walk evaluated and the shoes that work best for you. Also some nicer shoes allow you to try for 30days to see if you like them. This really helps to ensure you get a good fit. I had to switch a shoe that didn’t fit right after walking in them for a week. 

Personally, when I first started adding distance I noticed my feet hurt even through the shoes looked good. I learned that they probably lost their support even though they looked nice. I walk about 100k steps a week and do ~20mi a week of actual walking. Shoes last me about 5-6 months before I need a new pair.
[n61ojgc] (score 2, diepte 0) I'm loving my Adidas Ultra Boost. Hard to beat. They have them in sell often.
[n64fv9r] (score 1, diepte 2) Did u have the first version by any chance ?
[n67c05m] (score 1, diepte 3) Nope
[n66zrbo] (score 1, diepte 2) Literally same here! Second everything.
[n60rodx] (score 1, diepte 0) during walks i wear comfortable sneakers with a low platform
[n62duse] (score 1, diepte 1) New Balance are amazing.
[n61eq4y] (score 1, diepte 0) Hoka Clifton 9s are great
[n61n8rk] (score 1, diepte 0) I wear hokas or new balance for long walks!
[n61vfsa] (score 1, diepte 0) I personally like Hokas. Since I pronate I buy Arahis or Gaviotas. I have also bought Bondis. I'd recommend you try some Hokas.
[n62bkte] (score 1, diepte 0) Hoka is the best imo. I use them for long walks and also marathon training. The wide base and tall stack height make them super comfy
[n62pbx8] (score 1, diepte 0) I like Topos and ASICS
[n62vs1a] (score 1, diepte 0) Brookes glycerin. I like the ghost fit.
[n63647g] (score 1, diepte 0) I got New Balance Fresh Foam and they are amazing!! It feels like you're walking on moon shoes. They are so coushy and bouncy! I will never get a different kind of shoe for walking!! Highly recommend.
[n63k0o4] (score 1, diepte 0) you should check out asics gel nimbus 26, its pretty comfortable and great for its price
[n660q3d] (score 1, diepte 0) Leaning between the New Balance 1080 V14 and More V5!
[n694u0l] (score 1, diepte 0) Love ASICS Nimbus - it has great support and cushioning.  I’ve worn Brooks and Hoka’s, but keep coming back to the Nimbus with no regrets.
[n6gk8q8] (score 1, diepte 0) I wear Chacos in warm weather. They are the best footwear for my feet. I have high arches. But better than any shoe or boot I've tried. 

Last year I got Birkenstock insoles for my shoes and boots. Another brand that is good for high arches.
[n6rw1ef] (score 1, diepte 0) Alta, Brooks and Adidas Cloudfoam..

=== THREAD 1puerik ===
SUBREDDIT: r/Disneyland
DATUM: 2025-12-24  SCORE: 1054  REACTIES: 34
TITEL: My feet after 5 days at the parks
POST (source_id=post):
I needed a couple days rest when I got home lol. Disney is no joke when it comes to steps

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nvo49j1] (score 77, diepte 0) I wish I could unsee this image lol 😭
[nvo3vhs] (score 37, diepte 0) Getting on pirates to relax and take in the scenery is a blessing I love it
[nvo37kr] (score 36, diepte 0) Lol the belly buttons
[nvoomnz] (score 20, diepte 0) https://preview.redd.it/ko70sp0dy39g1.jpeg?width=1022&format=pjpg&auto=webp&s=b786096da020b3ad47f3a22a974d31b3c078faf8
[nvomhyf] (score 14, diepte 2 OP) No kidding. But once you actually get in the building it’s not so bad. I swear that smell is aroma therapy. I wish I could have it pumped into my house lol.
[nvo3c7e] (score 9, diepte 0) Literally me when I first went. You don’t feel it until it’s time go 😂
[nvqo4d9] (score 9, diepte 0) Yeah except those aren't abs, they're blisters. Please send halp.
[nvo3qfd] (score 7, diepte 0) Get Nike Pegasus trail running shoes! They will absolutely save your feet and give you less fatigue and aches so you can enjoy the park more and get more out of your visit! I’ve hiked hundreds of miles in them and they worked beautifully in Disneyland!
[nvqhmbb] (score 7, diepte 0) I bring these to the park: https://www.drscholls.com/products/tired-achy-feet-soothing-reviving-foot-mask-1-pair-warming-booties
[nvomnmd] (score 6, diepte 1 OP) lol! So true! I did an epsom salt soak everynight when we got home lol.
[nvom4w0] (score 6, diepte 1) After the hour with of course
[nvqk6ro] (score 6, diepte 3) [breathe it in](https://parkscents.com/search?type=product&options%5Bprefix%5D=last&options%5Bunavailable_products%5D=last&q=pirates+of+the+caribbean&gc_id=14069947134&h_ad_id=536185222710&gad_source=1&gad_campaignid=14069947134&gbraid=0AAAAACMh54ilwPz6SuKuMhrXboMmhm0LR)
[nvph14u] (score 5, diepte 3) Just got back from Disney world and we did 94k steps between Wednesday and Saturday end of day…..
Walked over 55 km
[nvooq28] (score 5, diepte 0) ![gif](giphy|XI805ZSie6we7BNux7)
[nvomclk] (score 3, diepte 1 OP) This is great advice! I will for sure check them out next year when we visit! My wife swears by crocs. But I don’t get it.
[nvr2iat] (score 3, diepte 4 OP) Have you purchased this before?! I’ve seen it but have my doubts it’s actually similar to the ride. If anyone can verify it does I’m purchasing today! Lol
[nvpl8r3] (score 3, diepte 1) Absolutely, my feet are totally shredded as a frequent park goer
[nvplio8] (score 3, diepte 0) Yeah right. All y’all feet look more like this

![gif](giphy|ZSkX3V6wNhEMU)
[nvqw3wv] (score 3, diepte 0) r/thanksihateit
[nvuenoy] (score 3, diepte 0) https://preview.redd.it/inyfrqlo8b9g1.jpeg?width=657&format=pjpg&auto=webp&s=01dc87972ce7fc02569ae7643774e213bf30d4e3
[nvrnz7q] (score 2, diepte 4) Serious question: Is that Disneyland or Disney World scenes? The two are entirely different. As a So Cal native, WDW gives me the ick.
[nvoqjf5] (score 2, diepte 0) Fabs
[nvq0d03] (score 2, diepte 0) sooooo good.

hilarious!!!!
[nvq4y5y] (score 2, diepte 0) 😭😭😭😭
[nvqbsi5] (score 2, diepte 0) Lmao
[nvvy2rx] (score 2, diepte 0) No one walks like Gaston
[nw1jsyu] (score 2, diepte 0) 🤣🤣💜
[nvulawy] (score 1, diepte 1) nooOooOooo... why did you point that out 😭😂
[ny4cuat] (score 1, diepte 1) Don't forget Nemo's Submarine voyage too! 👍
[nvxhrly] (score 1, diepte 1) For real yet so accurate 🤠🤣
[nvowaun] (score 1, diepte 0) Both hilarious and true! I always make sure I have ibuprofen for when I stop in the evenings and my feet remind me of how much abuse they've endured all day.
[nvp0inu] (score 1, diepte 0) Is this real can this actually happen
[nvrthhp] (score 1, diepte 0) Wait until you go to Epcot
[nvrxhbt] (score 1, diepte 0) ![gif](giphy|aWPGuTlDqq2yc)
[nvxhp3q] (score 1, diepte 0) 💀😅🙏🏼
[nw21bor] (score 1, diepte 0) Wow my feet were like ….

![gif](giphy|uU2Nx1YnuJH5Ymy5Zg)
[nvr9uwn] (score 0, diepte 1) I have an Amazon subscription on the three pack of these.
[nvrj4oy] (score -1, diepte 0) AI 👎
[nvo2p4s] (score -31, diepte 0) Aaand blocked.

