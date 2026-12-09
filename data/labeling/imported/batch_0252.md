# Label-batch batch_0252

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
Schrijf het resultaat naar `batch_0252.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1cf1u9n, 1ilwty0, 75ka0q, bzkh6r, taopsi).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cf1u9n ===
SUBREDDIT: r/VetTech
DATUM: 2024-04-28  SCORE: 14  REACTIES: 45
TITEL: Nurses, techs, VAs…what do you wear on your feet at work? I’m thinking of getting these in black for work…but as well know, our shoes need to be as comfy as possible, so: croc wearers, do you recommend? 
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l1madqz] (score 39, diepte 0) I’ve done Nikes, crocs, cloves and the only shoes that I can wear during a 12-14hr shift that will keep my feet from hurting are hokas. They are $$$ but 100% worth it
[l1my5jf] (score 23, diepte 0) ER med here: these wouldn’t be allowed for clinical staff like techs or VAs and you’d probably snap your ankle anyways. If you’re gonna go crocs, just go with the classics. I wear basic adidas samba style.
[l1mcj5f] (score 10, diepte 1 OP) Hmm Hokas! I’m gonna look them up. I was very tempted to buy a pair of blundies just for working but I just can’t justify it. I love the brand too much lol
[l1mndlq] (score 10, diepte 2) I purchased a pair of Hokas. Nice, but they didn't last with all the footwork I did. A shame really.
[l1mnhv6] (score 8, diepte 0) Hoka!!
[l1mem9b] (score 6, diepte 1 OP) The cleaning thing is a huge reason why I want to get a pair for work. I did some anal glands on the floor the other day. They were very full, with blood tinge and watery consistency. Like just feral. It got on my expensive runners and I smelled like ass juice for the rest of the day and the cleaning process was awful.
[l1nkdyh] (score 4, diepte 2) Poshmark and ThredUp are some other good apps for second hand shoes 😊
[l1me98b] (score 4, diepte 0) I honestly wear crocs, not the best things ever but they get the job done and they tend to be very wide so less issues with toe cramming lol. Also super easy to clean which is a huge plus
[l1ncvqj] (score 3, diepte 1) I bought hokas for the first time last summer and I won't wear any other brand at work now! Mine still have a lot of life left in them too. I'm casually looking around on Facebook marketplace for a 2nd pair so I can rotate my shoes. 

I highly recommend getting your first pair from a running shoe store because they measured my foot and asked what I was looking for in a shoe to make sure I got the most comfortable one. If I had just ordered online I'm sure I would have purchased the wrong size
[l1md6zt] (score 3, diepte 0) I love my Brooks adrenaline. I tried the first version of Cloves in 2020 and hated them but I’ve heard good things about the newer versions. I think I’m going to try them again when I need new shoes
[l1njsaa] (score 3, diepte 2) Cloves are super easy to wipe off too! I want to say they are also machine washable. And no holes so things can’t seep through 😅
[l1muj8e] (score 3, diepte 0) Brooks running shoes with super feet Trail Blazers inserts. I do ten hour shifts, feet feel great.
[l1mt27w] (score 2, diepte 3) I’ve had them since Christmas and so far they are holding up okay but they have a lot of stains idk how to get out
[l1qmail] (score 2, diepte 1) I own Hokas for my nursing shifts. Sometimes I am in surgery for 12 hour's start to finish. They have saved my feet.
[l1oqyxp] (score 2, diepte 1) Another vote for brooks! Literally the only shoe I've found that gets me through my whole day without pain
[l1mr1up] (score 2, diepte 0) I have a pair of Sketchers and Hoka I wear. Both serve my feet well. I had plantar fasciitis pain, and the shoes plus my stretch routine did the trick!
[l1ngrr2] (score 2, diepte 0) Flux!  They are waterproof also!
[l1puvwi] (score 2, diepte 0) I’d think you’d need something with a back so it stays securely on your foot!

I’ve used the budget washable Sketchers, and I’ve got a pair of Hylos that I love. They’re not technically washable, but I do throw them in the wash anyway.

Honestly, the biggest piece is working on my foot and ankle strength. If you need super supportive shoes, that’s great, but all the cushioning/structure/support won’t help if you have weak foot/ankle muscles and poor mobility. There’s lots of YouTube advice on how to do this, and you can do it while watching TV!
[l1q3ux0] (score 2, diepte 0) Those do Not look comfortable. You at least need something with a back strap that won’t slide off.  I love my On Cloud.  Sketchers were a favorite for many years and Brooks Ghost.
[l1m86yn] (score 1, diepte 0) Welcome to /r/VetTech! This is a place for veterinary technicians/veterinary nurses and other veterinary support staff to gather, chat, and grow! We welcome pet owners as well, **however we do ask pet owners to refrain from asking for medical advice**; if you have any concerns regarding your pet, please contact the closest veterinarian near you.

Please thoroughly read and follow the rules before posting and commenting. If you believe that a user is engaging in any rule-breaking behavior, please submit a report so that the moderators can review and remove the posts/comments if needed. Also, please check out the sidebar for CE and answers to commonly asked questions. Thank you for reading!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/VetTech) if you have any questions or concerns.*
[l1nlhpm] (score 1, diepte 3) Yeah same for me. Mine bottomed out in 3 months. I personally would never get these shoes again :( it’s a shame really.
[l1ns6ba] (score 1, diepte 4) I had these: https://www.efootwear.com/images/product/large/11703.jpg

It was the first time I got "fun" colored sneakers.
[l1ngdtn] (score 1, diepte 1) Same! They changed my life and lasted 2 years!
[l1njkks] (score 1, diepte 1) I didn’t try the older Cloves version but I love mine I got this year! I have custom orthotic inserts I use and they feel amazing in my Cloves. My feet never hurt!
[l1mk6sy] (score 1, diepte 0) I’m overall not a fan of Dansko’s nor the “medical clog” style of shoe BUT I have a pair of their Kanes that have lasted me for years with no damage or stinkiness. They’re very lightweight compared to their regular shoes, made of foam or something, but it’s coated so you can still rinse all the nasty right off of them like Crocs.
[l1pu6zu] (score 1, diepte 1) I second the Dansko Kanes! I’ve had mine for 4 years and they haven’t shown any wear and are as comfy as ever.
[l1mnb0o] (score 1, diepte 0) I got a pair of Danskos when I used to work in the field. The most comfortable and long lasting footwear EVER.
[l1mqlmh] (score 1, diepte 0) Cloves!
[l1mtck0] (score 1, diepte 0) Nikes, adidas, crocs, new balance and danskos. I rolled my ankle and probably sprained it in danskos so I hate them now lol. My favorite are crocs.
[l1mylx0] (score 1, diepte 0) Steel toed are required here, so a bit heavier, but I had a pair of Dakota shoes that I wore until the very end and they were the most comfortable shoes I've had. Wore them everyday for about 5 years until I had to retire them!
[l1n7xil] (score 1, diepte 0) Check out Hey Dudes! They're slip on, full toe coverage, machine washable, and really light weight. I can do a 12hr shift in those if I'm not in my crocs.
[l1n9kcc] (score 1, diepte 0) Reg Crocs aren't allowed at my clinic but I did get the ok for the bistro ones. Non-slip bottoms and no holes. They're very comfy, but no ventilation so my feet get really sweaty. 

They stay at work as my "work shoes" and if they get messy I just throw them in the big sink and scrub them down with soap and water, one wipe of a towel and they're dry.
[l1nk2hp] (score 1, diepte 0) I have Sticky shoes and I love them so much. My feet barely ever hurt, they’re waterproof and easy to clean, and they’re affordable
[l1o3flh] (score 1, diepte 0) I bought some croc clogs that weee closed toe like this but they wrapped further up the heel and (in theory) had more arch support. I do like them from a comfort standpoint, but they’re tight to my foot and made of plastic so my feet sweat like CRAZY and there’s no breath ability.
[l1o8giw] (score 1, diepte 0) Croc bistros all the way. Comfortable, feet never hurt, waterproof, and have an anti-slip tread on the bottoms
[l1pjwgm] (score 1, diepte 1 OP) I just asked a question, grumpy.
[l1oy8cl] (score 1, diepte 0) Totes have an excellent shoe with arch support and the soles are thicker. I got mine at Sam's club for $17
[l1p0urz] (score 1, diepte 0) I wear the low top all black converse
[l1p6420] (score 1, diepte 0) I wear the ASICS Gel Kayano (version 28 or 29, not tried the 30 yet). They’re a stability/support sneaker with max cushion, structured heel cup, support through the arch without being stiff, flared soles for stability. I think they’re true to size with a generous toe box. I tried the Hoka stability models and found them to not have enough give for me. 
I have some old dance injuries in my feet and almost never get sore in these shoes. Only mentally sore 🥴

I purchase the ASICS on Amazon prime for between $65 and $80, sometimes less if there’s an open box deal. I replace every 6 months due to how many hours straight I’m on my feet (10-12 hr days, no sitting). By that point the cushioning is mushed down, though they usually still look ok otherwise. I’m pretty rough on them, lots of kneeling/squatting and such. I recycle them at a local co-op so I feel slightly less bad. 

The laces are decent and stay tied for me. 
I wear Feetures Max Cushion socks or REI/Smartwool cushioned hiking socks.
They’re not waterproof but dry out quickly imo. Some colorways disguise stains and pet hair well. 

Caveats: I’m short and petite so may not be a viable example of average shoe user. These shoes aren’t the coolest-looking BUT they aren’t ugly and go with many scrub colors.
[l1q5bvk] (score 1, diepte 0) i love my cloves. 12 hour shifts no problem!
[l1q5thx] (score 1, diepte 0) Graduated compression socks and soloman hiking shoes. 1000% worth it. Better thank hokas or oncloud.
[l1qjeix] (score 1, diepte 0) Hokas are my preference! Brooks and New Balance are good, too.
[l1ulv28] (score 1, diepte 0) I’ve had hokas, adidas and other shoes and the best one for me is… crocs with compression socks. Never had any leg or foot pain with this combo lol
[l1mwvff] (score 0, diepte 0) Nikes or skechers.  I used to buy really expensive shoes but I still need to replace them every 4-6 months so I go with something a bit more budget friendly.
[l1nlxqr] (score 0, diepte 0) Used to wear Nike sneakers now I prefer slip on/off (b/c I’ve become lazy in my old age) dansko clogs. Love them
[l1ox1bt] (score -2, diepte 0) How about closed toe sneakers like a normal person.

=== THREAD 1ilwty0 ===
SUBREDDIT: r/cna
DATUM: 2025-02-10  SCORE: 18  REACTIES: 45
TITEL: How do you guys get through 12 hour shifts and what shoes do yall recommend?
POST (source_id=post):
i’ve been doing 0700-1500 for a while but a lot of CNAs left so they started scheduling me 0700-1900 unfortunately. Mentally i’m usually doing okay but physically i just hurt. I get achey, feet, hips and knees usually hurt by around 9-10 hours in 😭. 

I was thinking of trying cloves since they’re not fabric and If I get peed on somehow or anything spills it won’t soak into my shoes. I’ve heard mixed opinions though on whether they’re good or bad. 

Haven’t tried brookes but if they’re really good I might give them a try. 

I currently have hokas and tbf it is time for new ones i’ve had them about a year and a half now. i could try a different pair of hokas but im not sure.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mbylj2t] (score 27, diepte 0) It’s more than just the shoes, you gotta invest like 15 minutes before shift, in the middle of shift and after shift to stretch your body parts. Feet, legs, arms, shoulders, back, all of it. It’s how I get through my doubles. Stretching throughout the day. Not just once in the morning or after shift.
[mbylcey] (score 15, diepte 0) Slow it down the last two hours lol
[mbymyls] (score 14, diepte 0) I highly suggest getting compression socks.. Seriously they are a big game changer.

  
I've been wearing Skechers Arch Fit 2.0's now for almost two+ years, and I am looking to get some new shoes myself. 

  
I've narrowed it down to New Balance or Brooks.  Something with a high enough arch  and a big toe box that won't make me feel like I'm having a serious squeeze - I just need a chance to go and try some on \[Live in a small town\].  

  
I -like- the Skechers and they're a sturdy and strong shoe with a long lasting power \[as proof in the time I've worn them.. working 12s in a hospital\], but the new slip in technology rubs funky on my ankle, so I'm looking at other offerings as well.
[mbyjj4x] (score 8, diepte 0) Cloves are okay. But not great for long term. They work for showers, if you don’t get soaked. But I wore them for 2 years each shift, they wore and made my feet smell. They were very comfortable to start. I suggest whatever shoes you choose, get separate insoles to help make them more effective and comfortable.
[mbz0rv7] (score 8, diepte 1) That's something I forgot to mention - definitely compression socks. The Walmart closest to me has some for those with large calves, which may help with the discomfort when they come off - but they work wonders to prevent edema from developing due to being on your feet all day.
[mbz42dk] (score 7, diepte 1 OP) it’s tough to i work in a hospital on the cardiac unit and usually we’re given one whole hallway. sometimes i’ll get a good hall where they call appropriately and sometimes i get those who call for any and every reason 😭 ive never worked in a nursing home or anywhere but a hospital so idk how it works there but we consider everyone “high fall risk” so they have to call anytime they want to get up etc
[mbylgwx] (score 7, diepte 0) Skechers. Anything Skecher’s that slips right on. My feet have never felt better. I’ve tried adidas, crocs, not Hoka’s or clove’s but I’ve seen that clove’s seem more stiff but imo Skechers are the best for a comfy feel. Good ankle and arch support too. 

I have worked 16 hr shifts and 18 hour shifts.
[mbyt5r3] (score 7, diepte 0) I wear Dansko sneakers....love them....comfy and supportive. Gets me through my 12 hr shifts
[mbz4asy] (score 5, diepte 1) I mentally made fun of my trainer who told me to get some, when I was a brand new aide and my feet hurt so bad I wanted to cry.  I finally bought some because I saw cute ones online.  First shift I wore them, same shoes as usual, I had almost literally NO pain.
[mbyubvh] (score 5, diepte 0) I wear cloves
[mbypsty] (score 4, diepte 0) I like new balance. But it's all a personal preference thing. I do like the Dr scholls custom fit insoles. They are a little pricey, but they work for me. I typically replace mine every 3-4 months. 

I am not currently a cna but have worked many years on my feet walking on concrete.
[mbyv3cb] (score 4, diepte 0) I would honestly get inserts and wear compression socks as well. I also wear hokas and these two things make a big difference for me. I don’t ever notice my feet or legs hurting
[mbylamo] (score 3, diepte 0) I heard hokas don’t last long , if you use them everyday. Have you tried wearing shoe inserts might help with all those issues. I have a hip issue and I can tell the difference when I don’t use mine. Also, going to a chiropractor and release tension in the body might help as well.
[mbz1cx1] (score 3, diepte 2) Oh heck yes they are the best and I truly wish I had invested in them sooner.

  
The walmart closest to me has Mukluk compressions on sale right now.. I wish they had -more- compression, but they do the job well enough, I also have some from Amazon that are good too.  

  
We walk on concrete floors covered in tile.. it is so unforgiving for our poor feet and legs..
[mbz1rra] (score 3, diepte 2) It took a few days to break in but theyre super comfy now
[mbz1o98] (score 3, diepte 0) I wear brooks. They do the job. Have the extra cushion. Plus I live in Seattle and go to the outlet with last seasons colors for cheap. 


Compression socks are a must! First few shifts you NEED to stretch.
[mbzo904] (score 3, diepte 0) Hokas are so good. 😊 
I kick box then wear them to work right after. I’m on my 119th shift streak now so that should say a lot. Also machine washable. (White color)
[mc016co] (score 3, diepte 0) Compression socks make such a difference. I haven't had mine the last few shifts (lost them) and I can feel the difference in my feet/legs towards the end of the day. Also get new good shoes. I love on cloud cloudmonsters. The shoes should be swapped out every 6 months or so.
[mbzonuz] (score 2, diepte 1 OP) that sucks i actually liked the material cloves were made of but it’s wtv i think i might try some brooks with insoles
[mbyw0g7] (score 2, diepte 1 OP) yea i do wear them nearly everyday. i might try inserts though!
[mbyw76e] (score 2, diepte 1 OP) i’ve heard they can be stiff and uncomfortable, how do they feel for you?
[mbz0d7b] (score 2, diepte 0) If you can, crocs, 100%. They're a bit pricey, but *so* worth it, and they're typically cheaper than official nursing shoes. Just check to see what kinds *are* allowed (i.e., I couldn’t wear crocs at the SNF, because of ventilation holes, but was allowed to at the ALMC I worked at before then.) Scrubs that properly fit and *breathe*. I think even scrubstar at Walmart can be decent, although the fit seems to make a difference.

Otherwise coffee, something filling before your shift (i.e. oatmeal), something with protein to snack on throughout the day (cuz lord knows that even in areas with legally mandated lunch breaks, you aren't likely to get that break in reality.) Some kind of meal replacement drink is also good, to at least ensure you are still getting some needed calories, easily.

I also highly recommend a LARGE (like 40+ Oz if possible) water bottle of some kind. It makes it *so much* easier to stay hydrated if you aren't constantly having to stop to find a way to get water - even better if it is insulated and you can either get ice or refrigerated water for it. Dehydration will also absolutely *EXHAUST YOU*, and also makes it significantly easier to end up with a muscle tear - which in this line of work, is absolutely *not* something you can afford to have happen.

If possible, this may be common sense, but really get to know your residents/patients temperaments, so you can schedule around them, and have a relatively seemless experience in their assists.

As someone else has already stated, stretching throughout your shift. Magnesium helps with muscle aches, so a supplement and/or Epson salt baths can work wonders. Keeping up with your hygiene, because feeling gross can also just straight up be exhausting (and keeping an extra set of scrubs and socks on you, so you can change if need be.) This is an obvious, but getting enough sleep is absolutely vital to get through those long days (which I know, can be a lot easier said than done.)

That said, 12 hour shifts also often means working fewer days, or otherwise getting some hellacious overtime pay, which can help make them seem worth it.
[mbz62c0] (score 2, diepte 0) Hoka
[mbz825f] (score 2, diepte 0) I wear steel toe boots for 16 hour shifts but that's what works for me. The biggest game changer was buying these cloud insoles that absorb impact and provide amazing cushion. After my first shift with them I felt an immediate difference and was able to actually walk on my days off. I can send you the link if interested.
[mc2cigw] (score 2, diepte 2) https://shopcloudsole.com/products/cloudsole-insoles

Here is the link. They are decently priced and I ordered mine the week of christmas and got them the same week so the shipping is extremely fast.
[mc3kv81] (score 2, diepte 3 OP) thank you!
[mbzc9b3] (score 2, diepte 0) I found cloves to be overpriced, hot, and hard.  I bought high arch sketchers with memory foam and I love them.
[mbzjns4] (score 2, diepte 0) brooks glycerine and stretch breaks. hydration. compression socks some times. walk slowly and with intention. no need to be rushing around for me since i work night shift.
[mbzzf4s] (score 2, diepte 0) Chef of 20 years.
16 hour days often.

Crocs.

Also a second pair that are very comfy but support the arch to stretch it out, switch the shoes out mid shift & then back again the last 2 hours.

At home, roll a tennis ball sized hard rubber ball (dog one/lacrosse one) under your feet for 5 mins each foot each night.

Helps loads.
[mbzzl3o] (score 2, diepte 0) I love my Cloves!
[mbzzm71] (score 2, diepte 1) Get them on FB marketplace though. I got mine for $10 lol
[mc07xhh] (score 2, diepte 0) I liked cloves! I recommend people to up half a size if they get them. I’m a 7 usually so I order a 7.5.
[mc0901h] (score 2, diepte 0) I wear hoka's. Also, schedule is important. We're allowed to make our own schedules, for the most part. I work week3nda for the differential, Wednesdays, and an 8 hour shift every other Monday (ideally). I found that if I have more than 3 days off in a row it throws my rythmn off, as by the second night I'm going to bed and waking up whenever.

All in all, good planning, sleep, meals, and shoes are all important. Also, stay hydrated and stretch.
[mc0dofp] (score 2, diepte 0) Hokas. I’ve had these babies for 2 years and wear them daily (work or not). They’re fantastic. I have wide feet and they’re perfect. 

Sleep as much as you can prior. I’m not a coffee drinker, work overnight 12s and still am not. Make sure you get a good meal. I haven’t invested in compression socks yet. This is also a small thing, but if your workplace allows: I don’t wear scrub tops anymore. I wear the scrub pants, but I’ll wear a plain long sleeve now. More comfy.
[mc2tskj] (score 2, diepte 0) I wear On Clouds (: my feet have a high arch so they feel really supported throughout my shift
[mbys5c1] (score 1, diepte 0) I've always used good ole asics and some compression socks.
[mbyz5au] (score 1, diepte 0) Knock off crocs from Amazon. They are a rubber material, have a fleece lining but no holes like crocs. I just searched waterproof clogs on amazon.  They were less than $30 and I have multiple pairs so I don’t wear the same pair every day.
[mbz6dih] (score 1, diepte 1 OP) i’ve thought about crocs im just worried ill buy them and end up not working for me. the scrubs that i normally wear are carhartt which i feel are stretchy and comfortable but i do get a little warm sometimes. i also have a 40 oz stanley i got gifted which has immensely helped my water intake. but thank you so much for the advice ill try all of these.
[mc29dzp] (score 1, diepte 1 OP) what’s the brand of the insoles?
[mbzj73d] (score 1, diepte 0) My coworkers wear Crocs. I wear hey dudes some days, cowboy boots others.
[mc3n754] (score 1, diepte 1 OP) i work day shift so i gotta run sometimes 😭
[mc14jcg] (score 1, diepte 1) Say what?119 shift?!
[mc30n7c] (score 1, diepte 1 OP) so do i and i think thats why my feet tend to ache so bad lol
[mcb5a3f] (score 1, diepte 2) i would try out a shoe with more of a support then! i hope you find the most comfortable shoe:)
[mc3jy0q] (score 1, diepte 0) Brooks ghost 2 have been a lifesaver for me
[mc3li0j] (score 1, diepte 0) i just wear adidas! mine were $15 at an outlet. i don't work 12s, but i'll have to start doubles soon, so i'm looking at this thread too lol.
[mc9r9t3] (score 1, diepte 0) I do physical therapy exercises to help with my pain. 


I highly recommend Hinge Health. The low-intensity exercises target specific muscles. It has helped get rid of my hip and back pain.
[mcay9ce] (score 1, diepte 0) ugg tasmans
[mccebee] (score 1, diepte 0) I’ve been wearing crocs with compression socks to work for like 2 years and they feel great
[mbyjuqh] (score -2, diepte 0) 12 hours isn’t hard for me honestly. I work in healthcare so that’s a normal shift. I used to be able to work 16s back to back without issue but there’s no way I could do that now. I don’t even work OT now lol. Your best friend is going to be coffee is you’re just starting out.

=== THREAD 75ka0q ===
SUBREDDIT: r/Chefit
DATUM: 2017-10-10  SCORE: 7  REACTIES: 45
TITEL: Chefs of reddit, best shoes for men standing cooking all day?
POST (source_id=post):
My friend is a cook who stands for about 10-12 hours on his feet a day and has leg and feet pain from wearing the wrong type of shoes. I want to get him some good work shoes as a present. We live in the north and he walks to work so he will be walking through snow or ice I don’t know if that factors at all but please advise me on good men’s shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[do6tqxx] (score 11, diepte 0) I wear Birkenstock profi clogs, after the initial break in period they are fantastic, but they aren’t cheap.
[do6ulqj] (score 5, diepte 0) In general, I like Dansko. I know a ton of people who love Birkenstocks, but the couple of pairs I've had were too narrow for me, so that might be something to consider.
[do6vnq0] (score 4, diepte 0) I like the bistro Crocs. Are they as durable as danskos? No. But they're cheap and last me long enough, and very light. Also, I have wide and flat feet, which they are great for.
[do6y53m] (score 3, diepte 1) They aren't cheap, but they're worth every penny, and the price is pretty stable. I bought my first pair probably 13 years ago for around $90.00 USD. I bought my third pair last week for $88.00 USD. 

3 pairs in 13 years, and all at about the same price. Worth every penny.
[do6vj9p] (score 3, diepte 2) I wear the Dansko Wil clogs and love them.
[do6vt3h] (score 3, diepte 0) So I've tried a fair number of the usual suspects; dansko, birkies, krocs, shoes for crews, and mozos. And each has their pros and cons. But my favorite was my last pair by a company called Keen. I think I came across them here on chefit. From what I can tell, they mainly make shoes marketed towards nurses/medical. With a couple of chef specific shoes. Definitely look into the medical shoes as I believe that most of them are non-slip as well. They had the best fit, build, and comfort that I've seen in awhile. I'm not sure how they would hold up walking to work, but I'd imagine decently.
[do728ic] (score 2, diepte 0) I wear a $40 pair of skechers. They last me a year and a half usually and I put in 70 hours a week on average. They're made of rubber with removable insoles so I'm able to run them through my dish machine last thing at night to keep them clean and I've never slipped. I don't personally like danskos bc they're expensive and everyone I've known has rolled an ankle with then due to the narrow wedge shape they're designed with.
[do76ngw] (score 2, diepte 0) I just got a pair of the Forza Mozo from Shoes for Crews; Super comfy, good support, and great non-slip. Only real problem with SfC is they tend to collect debris pretty quickly
[do76ttn] (score 2, diepte 0) I wear Birkenstocks. I used to have a pair of Danskos but I was always falling over in them because the base is so high. I know some people that just get cheap shoes from Walmart and then change them monthly.
[do7932l] (score 2, diepte 0) Sanita clogs. FTW.  I've tried birkenstock, danskos, shoes for crews, you name it. But IMO Sanita clogs are the best. Great arch support, keeps your weight on the forefoot, and no back aches.
[do7sy3n] (score 2, diepte 0) Merrell Jungle Moc Pro Grips! It's the same brand all my hiking boots are so I was really excited when I found out they make a kitchen clog. I've been wearing them for 3 years now and they're the best work shoes I've ever had!
[dof6r8n] (score 1, diepte 2) They last for frickin ever. And the ability to sort of lift your foot out a bit, stretch you foot, and then back into the clog is a godsend.
[do7a6qr] (score 1, diepte 1) They aren't corksole right? I checked them out but was wondering why the base was the typical black rubber.
[do7nw1j] (score 1, diepte 2) No, the shoe itself is a black rubber material, the insole is cork that molds to your feet.
[do7r9yv] (score 1, diepte 2) Roughly a month of wearing them every day, the first few weeks are the worst, so I don't suggest wearing them to work during that time, wear them around the house.
[do6umxy] (score 1, diepte 1 OP) I used to wear dansko when I stood all day at work at a movie theater. What specific dansko shoe is good though for chefs? Dansko has a billion shoes
[do6votb] (score 1, diepte 3 OP) Thanks I’ll look into those ones :)
[doclum8] (score 1, diepte 2) I like dansko walkers. They are normal shoes not clogs.
[do6vxan] (score 1, diepte 1) I don't wear my shoes to work, only wear them in the kitchen, but mozos have been my favorite. I haven't tried keen or Birkenstock, but they work for me. I get the clogs and they are like pillows.
[do6w8t7] (score 1, diepte 2) I had the candy skull mozos, they held up pretty well. But they just didn't equal the comfort I got out of the keens after a 12-16 hour day. Would still recommend them overall. Although I would definitely research makes as I think I recall that they changed manufacturers awhile back to meet demand and the newer ones just weren't as well made.
[do6whbb] (score 1, diepte 2 OP) I looked into Mozos and while the general consensus is that they are comfortable I feel like every review I’ve read on them people who wear them a lot say they fall apart fast and they’ve gone through up to 2 pairs a year. My dansko lasted forever when I worked a job standing for hours before they finally got holes in the heels. Keen, broken, dansko, mozo... wish it was easy lol so many damn options
[do6wsde] (score 1, diepte 3) Yeah, in the end it's all trial and error. Find what works for your foot and walking style. I keep mine in my bag until shift, but I still end up walking on the streets. I have a few brands to try, but money is tight and Mozos are reasonable. I know people who work in fucking chucks and vans. And those special kitchen vans were no different from normal ones. I like them, but they aren't really slip resistant.
[do6wy9u] (score 1, diepte 4 OP) I asked him if he’d wear clogs and he said no lol he won’t trade comfort for style apparently. There even any good chef shoes that aren’t clogs?
[do77s38] (score 1, diepte 5) I like clogs because I'm lazy. The mozo ones look classy. Otherwise, you can find some cool looking ones, they will just be more expensive.
[do6wc3l] (score 1, diepte 0) I've lost two pairs to toe-flop. But in six years, I've had three pairs of mozos and one pair of crocs. I've been disappointed in every other pair besides those.
[do6wv1a] (score 1, diepte 0) The best pair I ever had were Redwings. They were about $200 but they changed my life. Also, I'm 6' and 300lbs.
[do6wv3j] (score 1, diepte 1) 300 lb ≈ 140 kg

^metric ^units ^bot ^| [^feedback](https://redd.it/73edn2) ^| [^source](https://github.com/cannawen/metric_units_reddit_bot) ^| [^hacktoberfest](https://redd.it/73ef7e) ^| [^block](https://www.reddit.com/message/compose?to=metric_units&subject=block&message=Please%20click%20'block%20user'%20below%20and%20you%20will%20not%20see%20any%20more%20conversions%20from%20this%20bot.%0A%0ASo%20long%2C%20and%20thanks%20for%20all%20the%20fish) ^| [^refresh ^conversion](https://www.reddit.com/message/compose?to=metric_units&subject=refresh%20t1_do6wv1a&message=Please%20click%20'send'%20below%20and%20I%20will%20update%20my%20comment%20to%20convert%20any%20new%20or%20updated%20values%20in%20your%20comment.) ^| ^v0.11.10
[do6wzzb] (score 1, diepte 0) I've destroyed numerous kitchen shoes ranging from $20-$100 over the years. A couple years ago I got a cheap pair of non-slip walmart croc style shoes, they are solid rubber and take a couple months to break in but they are a perfect mold of my feet now, have just enough give and are damn near indestructable.
[do6x7pn] (score 1, diepte 1 OP) He is completely against clogs of any good apparently
[do6xir9] (score 1, diepte 2) While I know a lot of guys who feel that way they dont know what they're missing out on. You might check out shoesforcrews.com though, huge variety of non-slip kicks.
[do6xjqd] (score 1, diepte 3 OP) Yeah I loved my clogs when I was on my feet all day, shake he isn’t willing to consider trying a pair
[do75b5e] (score 1, diepte 4) Well, if he's anti clog shoes for crews does a bunch of sneaker style shoes that are pretty good.  They don't hold up as long as some of the others mentioned but they're comfy, relatively cheap, and less dorky looking than crocs.
[do735xb] (score 1, diepte 1 OP) You use inserts? He was saying doctor scholls has shoes when I’m trying to but him nice shoes lol
[do73vls] (score 1, diepte 2) The shoes I use have Dr. Scholls inserts when you buy them. However, when you spend hours on your feet, those run out quickly. I replace my gel inserts ever 3 months.
[do743np] (score 1, diepte 3 OP) Can you tell me the name of the shoes you have that come with them?
[do75ewo] (score 1, diepte 0) I find it helpful to have two pairs of shoes and good insoles. Not the cheap dr schols but something in the 30-50 dollar range. I’ve a pair of blundstone boots and a pair of clogs made by bragard. I’ll either go a full shift in one pair or switch out half way though my day. It really seems to help the sore feet thing

Edit: if they’re walking through cold weather I highly recommend a pair of blundstones. They’re expensive but I’ve had mine for 2+ years now
[do7iqhm] (score 1, diepte 1) Second Mozos, no clogs for me!
[do77l52] (score 1, diepte 0) These are great for getting schwifty in the kitchen 

[Shoes ](https://m.shoes.com/dr-martens-norfolk-slip-on-shoe/552943/1662856)
[do7aft8] (score 1, diepte 1) Man, I scored an $80 pair of Sanitas last summer and they were my favorite work shoes ever. Never felt sore, had tons of room for my wide feet and never slipped on anything. Unfortunately, they got worn to the ground. :(
[do7afd1] (score 1, diepte 0) Shoes in this industry are VERY important.  I've worn Blundstone for the past 6 years, and am on my 2nd pair.  The first pair lasted 4 years.  I replace my insoles every year with ones for planar fasciitis to help stave that off.  They're slightly more expensive but one thing I learned from my grandfather who was a lineman for the electric company.

"Buy good shoes, and buy a good bed.  You'll be in one or the other the majority of your life."
[do7naqw] (score 1, diepte 0) Keens are by far the most comfortable and resilient that I have worn, out of many different brands
[do80jl9] (score 1, diepte 0) Doctor Martens.
Also they seem to be grippy on greasy floors.
[do8vx9m] (score 1, diepte 0) I wear Redbacks, their slip on boots are super comfortable and durable, They also have the best non slip sole I've walked upon. They're a bit heavy and hot on my feet but with the leather insoles that Redback sells they last me 3 to 5 years. They are unfortunately about 190 bucks.
[do9ihnt] (score 1, diepte 0) Couple of years ago I bought a pair of black Reebok nonslips as part of a BOGO deal. They were ugly and I just wanted a backup pair in the trunk of my car. Never used 'em and kept buying what I normally used.

Couple months ago my regular shoes started "talking" midshift and I grabbed the Reeboks. They turned out to be really comfortable and are holding up amazingly well.
[dtudzme] (score 1, diepte 0) There are a special model for cooks. 

See here: https://www.amazon.es/sp?_encoding=UTF8&asin=B00AFT6VMM&isAmazonFulfilled=0&isCBA=&marketplaceID=A1RKKUPIHCS9HS&orderID=&seller=A1OEXTO1WLQ5F1&tab=&vasStoreID=

www.rastrillico.com/web
There are a special model for cooks. 

Soon: 
www.smilestorewebfriends.es
[do7fh6z] (score 0, diepte 0) I'm no chef, but I worked security. I love and still wear Deer Stags SUPRO stock. Super comfortable and nice looking dress shoes.

=== THREAD bzkh6r ===
SUBREDDIT: r/Serverlife
DATUM: 2019-06-12  SCORE: 33  REACTIES: 45
TITEL: What do you do for immense pain in your legs/feet after multiple doubles day after day?
POST (source_id=post):
I’m in so much pain it hurts to fucking STAND right now and it’s insane. What do you all do for pain like this? Are there any preventative measures you’re able to take?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eqt266a] (score 38, diepte 0) Better shoes is the biggest thing.
[eqt3ame] (score 13, diepte 0) If you can’t afford quality shoes buy insoles. And if you already have nice shoes and insoles then just ride it out. It will hurt sometimes but it’s nothing a few glasses of water and a few hundred bucks in your pocket from working can’t cure :)
[eqt3ju9] (score 12, diepte 0 OP) Gimme good shoe brands you guys! Slip proof because I don’t wanna die!
[eqt5tg9] (score 7, diepte 0) Better shoes or buy some insoles.

Posture is a big thing.

Don’t lock your legs at tables or during side work (unless you can sit during side work).

Tiger balm works well for some, or any topical joint med that you find helps you.

Light calisthenics during the shift has helped me immensely if there’s somewhere you can do it out of view of your guests. Simple leg/hamstring/calf stretches have done wonders for me, as well as a light yoga routine before or after work if you have the time.
[eqt6f6d] (score 7, diepte 0) What I did that really helped was get an office job :) 

Haha. All jokes, but really, invest in some quality non slips. I’d recommend getting a foot massager too
[eqt76hd] (score 6, diepte 1) I use sketchers non slip plus dr scholls inserts from walmart. If I’m going to be working doubles, I also make sure to drink tons of water and I take two excedrin right before my shift. Lastly, I have a wood foot roller that I roll under my feet after doubles.
[eqt4wuy] (score 4, diepte 1) Shoes for crews. I’ve been using them probably 10-15 years now. Excellent when it comes to non-slip, most are pretty comfortable and durable as well. I usually swap out the insoles for some Dr Scholl’s for hard working feet too. Hope this helps!
[eqto7w0] (score 4, diepte 1) Fuck that shoes for crews shit.. don’t go cheap..   merrell- that’s what the nurses wear on those hard hospital floors for 12+ hrs at a time...  and I do to-don’t hurt at all...  get quality shoes made specifically for this purpose... shoes for crews exists for the purpose of your restaurant saving on insurance(being able to prove all employees are wearing non slip) and shoes for crews selling cheap crap to take advantage of the agreement they have with the restaurant..   just do your homework and whatever u do..
[eqtrq7e] (score 4, diepte 2) 2nd the nurse shoes route. I switched out from the shoes for crews route after spending 150-250 a year on crappy shoes. Spent 160 on nursing shoes and it changed the game. You can't go cheap on the feet.
[eqt64o0] (score 3, diepte 0) Compression socks! Give them like a month trial, I noticed an immense difference. They help with circulation in your legs and feet
[eqt6xo9] (score 3, diepte 1) I tried using compression socks and they hurt SO badly for some reason 😞
[eqt83yj] (score 3, diepte 2) Huh, I guess ya gotta go with what works for you! Another bartender recommended them to me when I was having hip problems and believe it or not, it worked!  I find that they help in general with leg soreness as well, at least for me.
[equ2fwp] (score 3, diepte 2) They come in different sizes, maybe they're too tight? And you're not supposed to wear them for long periods of time, maybe do trial and error with a few sizes and only an hour at a time or so
[eqt6tzv] (score 3, diepte 0) My feet/legs hurt SO bad after long shifts, and it was so much worse for the first year that I served. My feet and legs swell up and a couple of weeks ago my back hurt so bad that I would wake up during the night constantly in pain. 
What sort of helped me was taking ibuprofen (because it’s an anti inflammatory) before my shifts started and then during the shift and after. Taking it before the pain starts helped prevent it for longer. 
After work I also would take bubble baths with epson salt, and they make kinds especially for achy feet. Massaging my feet with lotion works, but they also have those nice heated foot spa’s at target or Walmart for about $25, and I personally have an electric foot massager that feels so nice. 
My friend who was also a server told me that she would just put her feet on a heating pad and it helped her a lot. They also make little stick on heating pads that I think you could put on your joints if you’re in pain.
[eqv2uw0] (score 3, diepte 0) Yoga with Adrienne has a video aimed at servers which I find helpful after a long day..worth a shot to stretch out those muscles :)
[equwyrw] (score 2, diepte 1) I love my Blundstones! They are around $200 but are so so worth it. They come with a lifetime warranty and are nonslip and have shock absorbers in the sole.
[eqzpl38] (score 2, diepte 1) Dang man.. sounds like you need to start working on a permanent exit strategy... if you aren’t already..
[eqt7seo] (score 2, diepte 0) Taking a bath in Epsom salts can help relax sore muscles. Also, massages if you can afford them or have a willing friend or partner.
[eqt98p7] (score 2, diepte 0) Buy a lacrosse ball and roll it on the bottom of your foot as you sit after work. It helps to relax the muscles and crack joints that are tight!
[eqtbnnq] (score 2, diepte 0) Danskos! They are expensive but worth it. Google Dansko outlet for a discount.
[eqvlf1f] (score 2, diepte 1) Dansko wearer for life! I wore cheap crocs for a while, but soon realized the huge difference in shock absorption. Worth every cent!
[eqtduzl] (score 2, diepte 0) Get insoles. They are a huge lifesaver, invest in ones that fit to your foot as well. Though some other general things to help, I like to keep muscle lotion, or tiger balm with me. When it gets bad during a shift run to the bathroom put some on and get some relief.
[eqtvq0p] (score 2, diepte 0) Drink lots of water and try stretching before work, as a preventative measure.
[erh354r] (score 2, diepte 1) love that video!
[eqvw62z] (score 2, diepte 0) I usually double Thurs, Fri, Sat, and then work Sunday brunch. I know it's blasphemy but I try to limit the drinking and going out if I'm pulling 2x or 3x doubles. Good quality sleep is necessary during those marathon sessions.
[eqt3ivd] (score 1, diepte 0) Tiger balm helps! Also lots of water and like everyone else said, better shoes. Goes a long way
[eqtsf07] (score 1, diepte 3) Thank you
[eqvin2h] (score 1, diepte 2) too*
[eqzoy47] (score 1, diepte 3) U got me
[eqvr462] (score 1, diepte 1) Just tried a new brand after my “non slip” Nike’s got a hole by the toe. The box said IndestructibleShoe on it. Saw them on FB and mom asked me what I wanted for my b day in late May. I sent her the link, they have steel toe, non slip bottoms, and claim to be hammer, axe, and knife proof so I’m gonna give them a shot. Will be buying Dr. Scholls in soles for them after this weekend. Other then the shipping being very slow I think around 2-3 weeks the product looks very nice, high quality. I’ll know for sure after a few months lol.
[eqvuoro] (score 1, diepte 1) Keen, merril, and blundstones are the only ones I know of that actually work. I only used keens though. 

Got shoes for crews for a while, had Walmart ones, both didn't do it for me. Keens kitchen shows are the only ones that have ever lasted me more than 3 to 6 mo. My last pair is at about 2 years right now and my pair before this took 2 and a half years. They last longer if you take care of the leather too (I'm a bit lazy about that. I've seen some some people use crocs they hold up well but aren't that comfy in my opinion.
[eqt3otq] (score 1, diepte 0) I have bad bunions so I bought these braces off amazon for like 15 dollars and they work wonders for aching feet in general. I put them on every night after a long shift and they’re great
[equ6qf9] (score 1, diepte 3) Okay I’ll try that!! Thank you so much!
[eqzx26t] (score 1, diepte 2) But I love my job 😅
[eqt7nsv] (score 1, diepte 0) QUALITY shoes: Dansko Work Wonders or the really good ones from timberland-I think they’re called Renova. Expensive but worth every cent.
For those on a budget, Reebok makes black slip/oil resistant sneakers that are really comfortable and can take insoles or orthotics
[eqt85ee] (score 1, diepte 0) Take a really hot bath. It'll help the soreness!
[eqt8x0k] (score 1, diepte 0) Hot bath with Epsom salt, soak for at least 30 min. Massage your feet, calves, etc
I also get professional massages. If you can afford it, do a 90-minute massage split between feet/legs and your back. I go to a sports massage place.
[eqtaau9] (score 1, diepte 1 OP) Last time I got a massage I felt like shit for a week
[eqtgu7c] (score 1, diepte 2) Ya gotta drink a TON of water before and after
[eqtmvy6] (score 1, diepte 0) I have sketchers and insoles, I also get a pedicure every two weeks and do Epsom salts in the meantime. Also helps me to stretch every so often during the shift.
[eqtoddc] (score 1, diepte 0) I have plantar fasciitis and I wear crocs or sketchers every day. When I get home I massage my feet and elevate them.
[eqtr15z] (score 1, diepte 0) I have gotten some critical plantar fasciitis from my job. I finally had to get some physical therapy. I've taken the stretches and exercises they gave me and adapted them to what works best. I also wear a brace on my right foot many nights. For you I recommend looking up appropriate stretches for the pain you're going through and try those out.
[eqttidj] (score 1, diepte 0) Elevate your feet and rub hips and legs down towards your feet with lotion. Finish off with foot massage. I use a tennis ball for massage when super tired. Just roll it around mindlessly over sore spots and for foot massage.
[eqvsv7q] (score 1, diepte 0) Better shoes and compression socks! Compression socks are a life saver!
[eqvweia] (score 1, diepte 1 OP) Straight edge and no friends so no worries there!

=== THREAD taopsi ===
SUBREDDIT: r/Serverlife
DATUM: 2022-03-10  SCORE: 21  REACTIES: 45
TITEL: What are the best shoes to wear for serving? My feet are killing me, plz help. Looking for recommendations! Perhaps there’s a nurse or doctor who could list some shoe recommendations too for their long shifts! (Not the same of course, but also are on their feet all day)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i027msx] (score 22, diepte 0) Not shoes, but compression socks are amazing for long shifts!
[i027so3] (score 10, diepte 0) Dansko Clogs
[i02gsfi] (score 7, diepte 0) Danskos take forever to break in, but they’re great. I wear crocs mostly and they may be ugly as fuck but I’m never in pain!
[i02ffe6] (score 5, diepte 1) Was coming here to say this!! I got some on Amazon that go a little above my ankle and stop without covering my toes and they’ve made a HUGE difference
[i02isli] (score 5, diepte 2) I've got knee highs, and ones that go all the way up to my butt. Those are NICE in the winter, especially with cute skirts or shorts. I hated wearing pants when I'd serve, I usually rocked shorts and skirts, so the extreme thigh highs were perfect. Not too warm, but kept you from being totally cold, slimming appearance, and less fatigue on my legs and feet at the end of the day!
[i02dwn2] (score 5, diepte 0) Sketchers Nampa slip ons 50 bucks so comfy and non slip
[i03t9lu] (score 5, diepte 0) I work 12hour shifts and would recommend any running shoes.
[i026f7x] (score 4, diepte 0) I wear the clove nursing shoes and they are a little pricy but worth it once you break them in! I do doubles that are 14-15 hours long and they are the only thing that saves me!
[i038zpz] (score 4, diepte 0) Dansko
[i051vwo] (score 4, diepte 0) I recently got the New Balance Fresh Foam Roav, a friend of mine recommended them. I didn't have any serious foot pain before, but since I got these ones, it started feeling like I am walking on clouds all day.

But whatever you decide to do, I would only recommend you not to order online, but instead visit a professional shoe store where they can measure your feet and arch properly and give you to try something special that will fit your shape, since everyone's feet is different.

It will definitely help you, so don't hesitate at all about investing some extra dollars into them.
[i028yye] (score 3, diepte 0) Shit, my $20 pair of Walmart shoes have been doing me right now that I’ve had enough time to break them in.

If not that, my adidas “swift run” sneakers were pretty comfortable. Likewise, the older New balance and nike shoes are pretty comfortable as well, although they still tend to be kinda pricey, albeit they’re most stylish and durable.
[i041h28] (score 3, diepte 1) I kept burning through those in 2 weeks. Lol they work well but I destroyed them lol
[i03xomu] (score 3, diepte 0) Sketchers non slip, they have a whole line of them, I usually change the insoles every 2 months, the shoes last about 6-8 months, I’m on my feet 40-60 hours a week and they’ve never been more comfy since getting these about 4 years ago
[i02lhyl] (score 2, diepte 1) This.
[i04hlyy] (score 2, diepte 1) And dansko break ins are thee WORST! I have super high arches and thought danskos were right for me, but idk. My feet killed me, however danskos were life 🥴
[i02hef7] (score 2, diepte 0) New balance non slip from shoes for crews a little pricey but well worth it.
[i02idw5] (score 2, diepte 0) I love the nonslip crocs!!
[i02kcrp] (score 2, diepte 0) Nike Reposto plus Dr. Scholls runner’s insoles, does magic for my feet
[i02tlxs] (score 2, diepte 0) I wear .mil style boots, composite toe, side zipper, slip resistant for years my feet dont hurt.
[i03kzbd] (score 2, diepte 0) Another vote for sketchers. If you're allowed to wear cloth shoes I like the adidas slip on running shoes. Running shoes are key, they're lightweight and extra cushioned.
[i03zsc5] (score 2, diepte 0) I wear barefoot shoes exclusively at work and it has changed my life. I used to have horrifying back, knee, foot, and shoulder pain. Barefoot shoes have allowed me to work 12 hour shifts with almost zero discomfort. I do not miss having constant pain. I highly recommend Xero Shoes and Vivo Barefoot as far as brands go.
[i041d2z] (score 2, diepte 0) I used to do 16 hr days every day as a server then manager. Over 20k steps a day. I did danskos but they hurts the top of my feet. My non slip docs though!! The cushion in the Soles. Don't get me wrong the first 2 weeks are rough. But extra socks and I actually got a size up cuz my toes tend to rub weird in all shoes. But I will never buy anything else and I highly doubt I'll need a new pair anytime in the near future.
[i176abg] (score 2, diepte 1) Which ones do you have? Eyeing the Chelsea boots
[i177cr0] (score 2, diepte 2) [these ones](https://www.drmartens.com/us/en/p/24382001)

I think the Chelsea come in slip resistant too. I swear by these after I broke them in. Seriously. I did about 20-22k steps on fairly busy day regularly without my feet absolutely killing me. I even decided on these to wear to Disneyland when I got a weekend off. Best decision ever. I was the only one not dying and we did over 25k steps each of the 2 days we were there. No blisters or anything. After broken in of course.
[i17clwy] (score 2, diepte 3) Great to know, I think I'm pulling the trigger on these! Love my 1460s too. Did you put an insole in yours?
[i17cyc0] (score 2, diepte 4) Nope whatever air ride thingy that came standard. Mostly cuz my toes fit just so. But I bet adding a gel insole would make it like walking on air. Just wear extra extra socks the first couple weeks. The back heal was the worst for me. But a bandaid before the day saves the day.
[i17fxgu] (score 2, diepte 5) Awesome, thanks for the advice!!
[i17gapj] (score 2, diepte 6) Anytime
[i046swi] (score 2, diepte 0) New Balance Fresh Foam 1080. They’re $150 but worth EVERY single penny!!! I am on my second pair for work. I can do 3 straight doubles with these babies
[i049kct] (score 2, diepte 0) Get insoles for your shoes!!! I had super comfy adidas cloud foam shoes but even for me after a few days my feet were killing me. Insoles helped so much and my feet don’t hurt anymore
[i06a5az] (score 2, diepte 0) Adidas ultra boosts, the only pair of shoes I wear to work anymore. They're fantastic.
[i02ewfp] (score 1, diepte 0) I been using Skechers with thick socks. Thinking about some Docs.
[i02k2f7] (score 1, diepte 0) I learned quickly to buy the shitty $20 nonslips from Walmart because I wear through them so quickly and invest in the dr scholl foot map inserts
[i02t8nx] (score 1, diepte 0) Shoes for crews. I broke my fought years ago and I buy the same exact shoe every 6ish months for the past 6 or 7 years. Only work shoes that don't make my feet ache.
[i03e8oe] (score 1, diepte 0) I have the same problem , and finally went to a podiatrist a couple weeks ago. She recommended New Balance, Asics or Vionics. I got some New Balance non slips, and they help a lot!
[i04lvji] (score 1, diepte 1) I fell in love with Brooks after a week of 10 hour shifts. Now I don't buy any other shoes for work or exercise. 

Idk if Brooks makes a non slip shoe, but maybe OP doesn't need that.
[i04iuqj] (score 1, diepte 0) sanita clogs ❤️
[i04n6l4] (score 1, diepte 0) Blundstones have been great to me so far! They take a while to break in but once they do they're good as gold. Waterproof, nonslip, all in all a great versatile boot!
[i04usnl] (score 1, diepte 0) I’ve had surgery on my left foot and have had trouble finding some good ones but I use sketchers work max they have good cushion. Love em
[i04zhk3] (score 1, diepte 0) my job requires us to wear converse (RIP) but buying Dr. Scholls heavy duty work insoles have save my feet
[i055g4o] (score 1, diepte 0) Go to your local rubbing company and have them size you for shoes, but imo get insoles, can wear whatever you want and they’ll still be comfy
[i059n8r] (score 1, diepte 0) I use sneakers from sketchers and out in Dr scholls insoles, and wear different compression socks each night!
[i05vwpa] (score 1, diepte 0) Sketchers work 9/10 times.  Extreme cases get HOKAS
[i06bg16] (score 1, diepte 0) I wear Nike huraches, they’re really damn nice.
[i02qme1] (score 0, diepte 0) Been wearing chuck Taylor's for 5 years. Biggest difference was to keep my weight on my toes, don't lock my knees and stretch my calves all the time

Edit: had to get deep tissue injections once for plantar fascitis and changed my stance not my shoes. Haven't had the problem again

