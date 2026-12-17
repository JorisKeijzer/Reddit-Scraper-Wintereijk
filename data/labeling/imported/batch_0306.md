# Label-batch batch_0306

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
Schrijf het resultaat naar `batch_0306.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 66ld58, oitzg5, 152bx2h, 1qjfi2a).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 66ld58 ===
SUBREDDIT: r/AskDocs
DATUM: 2017-04-20  SCORE: 1  REACTIES: 0
TITEL: Bad reaction to Bladder Instillations - Paging Urologists
POST (source_id=post):
I'm a 20F. Now, I know if this gets worse to go to urgent care or the hospital, so please don't freak out about me not doing so. I just got a $1000 bill this week from the last time I went from bursting cysts and don't really feel mentally very good about being expensively alive right now. 

I'm also extremely woozy so this may not make a ton of sense.

I have IC and endometriosis among other things. I've been officially diagnosed since last June. I have tried urelle and elmiron andhad no relief. I'm worse. Last week I tried my first bladder instillation. 

It hurt of course. Had a lot of people shove things up my genitals for medical purposes but never a catheter. I thought I'd be fine afterwards since, lying down after the procedure, I felt nothing wrong. Soon as I stood up, symptoms started setting in: numb mouth, numb lips, dizzy, nauseated, offbalance. I thought, wow, my body is a very sensitive asshole so this is probably backlash to having a catheter, kind of like how awful I felt after Mirena insertion (which I DO NOT have anymore). I shook it off and it improved after I was driven home and peed. That was about 30 minutes of symptoms.

This time, today, it was pouring rain. Traffic was bad. Got an instillation about 4:15pm. Stayed rolling around as instructed on the table for a few minutes, maybe 10, I was on facebook and lost track of time. I got my pants and shoes back on and right away noticed a numb mouth. Then I sat down next to my mom who was waiting for me and suddenly felt like gravity had been turned WAY up (I still do, at 6:50PM). On the way to the car and then home, which due to traffic took until 5:20PM, my head got lighter, I had severely slurred speech, I felt dissociated (sort of still do), more numb than before (including whole face), tired, and like I couldn't hear myself very well and frustrated that I sounded like a drunk when my thoughts and typing are pretty ok. 

On the way home I called an on-call DR and he said lidocaine reactions from this are less than 1% as it shouldn't be released into the blood stream, I should look out for swelling and fever, and go to the er. I got home and finslly peed and it was really bloody. I have peed again since and it was pretty clear/light yellow. Since finally peeing I feel finally SOMEWHAT/cognitively better, but my mouth is still numb and I still feel intensely magnetized to the ground with a burning urethra.

I am posting here not for some miracle insight and I'm sure I'll get told to go to urgent care again (I will if this doesn't get continually better or gets worse... but I'm feeling like my life has a price tag right now and being unemployed and disabled I'm not very eager), but I want to know since the internet isn't helping me: IS THIS AT ALL A LIDOCAINE ALLERGY? Or Heparin? Is this heard of??? I have direct causation as it set in both times at the same instance (standing up after the procedure), had eaten and taken ibuprofen prior to either so I wasn't empty, and have no infections. I'm tired of having allergies that are 1 in a million but I would really like to know if that is what this is. I'm going to stop instillations obviously as this is worse than the last one.

Tl;dr can a lidocaine or heparin allergy from a bladder instillation cause numbness of the MOUTH and face, slurred speech, intense dizziness and vertigo?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

=== THREAD oitzg5 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2021-07-12  SCORE: 55  REACTIES: 47
TITEL: High Arch Support?
POST (source_id=post):
I know most EDS folks have flat or collapsing arches. But mine are very high and the top of my foot is very high too where it even makes boot shopping hard because my foot is angled in a way I literally can’t position it to slide into boots with no zippers. I also get numb toes if a shoe presses on the top of my foot. 

I used to LOVE Adidas ultra boost X sneakers but they are discontinued and the regular ultra boost is not as high in the arch. 

Anyone know of sneakers and insoles that are good for very high arches? I might try to get custom but insurance sucks and might not pay.

ETA: I did ballet en pointe for most of my childhood. Not sure if that’s what caused this?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h4xzaio] (score 12, diepte 0) I have similar feet, high arches, high top of foot because arches, and numbness from even a little pressure.  I have hated shoe shopping my entire life. I am female and have very large feet on top of everything else. Very long, skinny, super arch feet, and finger toes. The only shoes I have been able to wear for any longevity have been skate shoes. Yes, almost all of them have absolutely no arch support, but it's best to get something custom anyways. The large, puffy tongue doesn't cause the numbness. Just to be clear, I'm talking 2003 etnies/DC style shoes. Another perk: they tend to cut really low around the ankles which makes wearing an AFO or any ankle support so much more comfortable. I currently have some DCs that are really cool looking and comfy. They also have a steel toe type deal with helps greatly to protect my feet from injury due to my increasingly awful neuropathy.
[h4y4uy4] (score 11, diepte 0) Hi fellow high archer! It may be a good idea to get some form of gait analysis done. For what you need, a specialty running store should work. Why would that matter? Great question! 

I have high arches and I tend to be more weight bearing on the outside of my feet. I had a really hard time with “appropriate” arch supports for my high arches, but it put more of my weight on the outside of my foot, which caused a myriad of other problems. 


I found by working on the strength of my foot and it’s arches, my need for arch support changed.
[h4y52x9] (score 8, diepte 0) I have EDS and did ballet for 15ish years. It took a long time for me to get dx with EDS because I thought my injuries were all because of ballet. I actually have what my Ortho says is “ballet foot deformity”, where my arch is super high and my foot naturally curves into a pointe shape. It also makes my toes numb and hurts if anything presses on the top of my foot. Might be worth looking into?

I think I’m going to have to have orthopedic inserts made. I use a vionic insole to raise my arch in a normal shoe, but I haven’t had luck finding anything off the rack that works, and the vionic isn’t quite enough.
[h4y92mm] (score 7, diepte 0) custom orthotics. Then you can just get any shoe with a removable footbed (sneaker, boot, anything) and switch it out with your orthotics. If buying in person, take the orthotics with you when you go to shop for shoes.

sometimes it can take a couple tries to get an orthotic that works just right, but a good orthotic is worth it imo.
[h4xuh6p] (score 6, diepte 1 OP) Are they really that good?! I hear them recommended a lot but when I was in junior high there was a fad of clog shoes that had the same looking bottom and they were so hard.
[h4xxp4x] (score 6, diepte 2) Their arch support is really good but if you roll your ankles a lot this apparently like makes it worse
[h4y3svu] (score 6, diepte 3) I was excited for a moment until this, LOL. I roll my ankles by just breathing.
[h4xxrul] (score 6, diepte 0) i've only got one pair so far but vionics are amazing (did a lot of research into which might work best / highly recommended by podiatrists). they also have inserts that work quite well fitted into your fav shoe.
[h4xwmr5] (score 5, diepte 0) I know they are ugly but I wear crocs mostly due to high arches also I bought a cheap pair of work boots from Walmart that were high impact they have zippers on the sides
[h4y5xj0] (score 5, diepte 0) I also have high arches, and combined with EXTREMELY small feet, it makes shopping for shoes pretty hard. BUT! I'm here to help show what helps me, a person with a high arch, plantar fascitis, achilles tendintis, AND turf's toe:

I used to always wear converse,  but then this always caused me to walk in-toed.

My every day shoe is similar to this but an older style/colour:

[https://www.thenorthface.com/shop/shoes-womens-hiking/womens-ultra-fastpack-iv-mid-futurelight-nf0a46bv?variationId=0WD](https://www.thenorthface.com/shop/shoes-womens-hiking/womens-ultra-fastpack-iv-mid-futurelight-nf0a46bv?variationId=0WD)

I absolutely love it. I can go on very long hikes without pain. As an early childhood educator I'm pretty much always on my feet, but never an issue anymore because of these. They're also waterproof, so I can step in puddles without worrying about getting my feet wet. The North Face is 100% the brand I'm going to continue to buy.

As for winter boots I have two kinds. One is a brand that isn't the best for high arches, I use this thick winter insole on the inside to make it work. When they wear out I'll be buying boots from The North Face. The thicker cushion helps support my foot. The other one is:

[https://www.manitobah.ca/collections/the-waterproof-collection/products/waterproof-snowy-owl-mukluk](https://www.manitobah.ca/collections/the-waterproof-collection/products/waterproof-snowy-owl-mukluk)

The sole is so thick and cushiony it fits to my foot so well. You can also buy an additional insole: [https://www.manitobah.ca/collections/womens-accessories/products/sheepskin-insoles](https://www.manitobah.ca/collections/womens-accessories/products/sheepskin-insoles) which can help with the cushion.

When I used to work security and had to wear steel-toed boots I would often put this specific type of insole in them, they were by Dr. Scholl's I think and they were hard to find. They looked like this: [https://www.walmart.ca/en/ip/drscholls-air-pillo-insoles/6000016938601](https://www.walmart.ca/en/ip/drscholls-air-pillo-insoles/6000016938601) but they were VERY thick. I never liked any of the other ones that advertise for high arch or whatever because they had hard spots that would make my toes or heel hurt. This really thick one like this was my go-to, and I would change it out about every 3 months.
[h4yevoo] (score 4, diepte 1) Same here, super high arches, looooong finger toes, I also tend to go for skate shoes, Vans usually in my case. I get custom insoles that I swap into whichever shoes I’m wearing. I also used to dance for years just like OP, ballet, jazz, and tap for me, my doctor suspects this may be why my arches are so high. I also found crocs and adidas sandals are the most comfortable casual shoes for me, my adidas slides have a really comfortable high arch in them and the crocs are just easy (taking my tighter shoes on and off causes some ankle pain).
[h4yco9w] (score 3, diepte 4) Awwww sorry to be the bearer of bad news😂
[h4yxe0d] (score 3, diepte 5) It's okay! I really like The North Face shoes/boots. Absolutely amazing!
[h4zavho] (score 3, diepte 2) I have really small feet for my height, and high arches with the top of my foot being high, so many shoes give me pins and needles in my toes. You can leave most sneakers to have a gap over the highest point of your foot which makes it better but doesn’t do anything for arch support
[h4y7x7w] (score 3, diepte 1 OP) Great tip! I will look for a running store. Thanks!
[h4y712g] (score 3, diepte 0) Orthera Orthotic Vita Uno Insoles | Costco https://www.costco.com/orthera-orthotic-vita-uno-insoles.product.100469518.html

These are one of the best things to happen to me. Can’t recommend enough, as a former ballet student.
[h4y7vuk] (score 3, diepte 0 OP) I have crazy high arches and I wear wedged heels for the most part (2 in max). I noticed it helps my hips stay in place better as well. For tennis shoes, I have to have insert soles. I did the Machine Walmart used to have way back when and get the soles based off of those. Otherwise getting a prescription sole could work since it could be considered EDS related.
[h4yahxp] (score 3, diepte 0) Custom orthotics. If you cant do that then OTC inserts. I've found even proper running shoes weren't high enough. I wear converse (they have a really wide variety including winter boots now) and add extra inserts. I use the Dr. Scholls for slip on flats (little half moon silicone things) under the arch of my full foot dr. Scholls inserts. Guy at the running store told me its too much support but my podiatrist is fine with it due it compensating for my ankle pronation. Ultimately though your best option is custom orthotics from your podiatrist.
[h4ym8is] (score 3, diepte 0) Same issue here! My current solution is stability shoes and putting squishy insoles in with gel arches taped to the bottom. The super flexible insoles that are just foam are great because it can actually be painful having things push on your arches when you are used to them never touching your insole. I would also look up roo runs insoles on amazon they have a great high arch partial insole that is the highest I’ve managed to find. Good luck and lmk if you find good shoes! I have yet to find a pair that don’t need adjusting.
[h4ysqik] (score 3, diepte 0) i have orthotics. they're for the collapsing kind but you can get them for high arches too. they're the only reason i can walk.
[h4yu525] (score 2, diepte 1) I got super flat feet but it's weird cause I'll get that kinda numbness/pain even from wearing socks that hit my ankle in the wrong way (low and in the front).
[h4y8e1w] (score 2, diepte 1 OP) Thanks so much for this info! I did ballet about the same amount of time as you. I remember trying so hard to bend my foot into the “perfect arch.” I wasn’t even a hardcore dancer because of being a sickly kid. But now I’m wondering if it was enough to cause this deformity because what you say sounds very much like me!
[h50hv9m] (score 2, diepte 2) I'm 45 and mostly bedridden. But my good foot, that I still have full feeling in, will still do the perfect curved point. And it still makes me happy to see it for some dumb reason.
[h4y54dd] (score 2, diepte 0) Vionic and Telic! You can find them on ebay as well 😉
[h4y8z20] (score 2, diepte 1 OP) Awesome thanks!!
[h4yc20k] (score 2, diepte 0) I’m similar (or was until recently). I also have wide feet so it’s hard shoe shopping. Doubly so with ankle braces now! 

When I get home in a few days I’ll look at the sneakers I got. I love them because they have amazing arch support, don’t make my toes go numb, and are super light (so they never stressed my ankles out pre-braces even when they were getting pretty bad). :)
[h4zmmh1] (score 2, diepte 0) Talk to a podiatrist - you may have flexible arches despite the high arch. My podiatrist explained that the foot shape is the best to have if you're gonna have bendy everything else, because it tends to be more stable. But that doesn't mean that you don't have lax tendons & ligaments in your feet anyway.
[h5031bp] (score 2, diepte 0) You might want to try HOKA brand shoes! I have some similar issues to what you described and I absolutely love mine.
[h5158k1] (score 2, diepte 2) I have the HOKA bondi 7s and it feels like I’m walking on clouds. I also have a crazy high instep and they’ve never given me problems and I haven’t had any numb toes! My feet are also really wide and they have a bunch of different options to accommodate width as well!
[h5097ny] (score 2, diepte 0) I have high arches, long thin flexible feet and finger toes, and buying shoes is a nightmare because often they just can't fasten tight enough.

CUSTOM ORTHOTICS! I got them on the NHS but if I had to pay it would be worth it. I put them into all shoes I wear at all times, without them I'm uncomfortable in minutes. Don't know how I coped the first 25 years or so without them!

Loving this thread for tips so thankyou! Might have to buy some new shoes....
[h509pda] (score 2, diepte 0) I also have ballet feet, though I only did pointe briefly in my teens. You should Not have been on point before age 12/13 because your feet aren't solid enough. But I have to cut the straps of sandals sometimes because of my high arch/high instep.
[h50giym] (score 2, diepte 1 OP) I think I was 12. Yes I have points on top of my feet so I know what you mean. I have been liking my [Birkenstock Gizeh sandals](https://www.birkenstock.com/us/gizeh-birko-flor-nubuck/gizeh-brushedveg-birkoflornubuck-0-eva-w_1323.html#cgid=inspiration-collections-vegan&prefn1=sizeName&prefv1=&prefn2=refinementColor&prefv2=Pink&lastfilterset=undefined) a lot! It has good arch support and an adjustable strap on top.
[h50ihv6] (score 2, diepte 2) Yes, I should dig out my Birks, I wore them all the time 20 years ago. Not sure why I stopped.
[h51gbld] (score 1, diepte 3) My mother loves her clogs, and I used to slip them on to take out the trash or compost.  My ankles would roll all over the place in those things!
[h4y885h] (score 1, diepte 1) Literide crocs are especially great for high arches.
[h50hcvk] (score 1, diepte 1 OP) I’m too clumsy to be allowed in crocs anymore. They’re so wide I bump into everything and trip all the time in them! 😆
[h50zoat] (score 1, diepte 2) I have very wide feet so they fit perfectly. I got ugly feet
[h4zbca1] (score 1, diepte 3) I usually wear a 42.5 and am only 165cm tall lol so kinda the opposite. I gotta wear shoes with like 0 arch support (vans and converse have been the best and look awesome!) cause otherwise I'll roll my ankle constantly. Didn't realize that's not normal till some kids at school had it happen and it was a big deal to them when I usually recovered from it within minutes to seconds by just kinda shaking my foot a bit till it clicked (didn't realize that's not normal either lol)
[h4zc6ci] (score 1, diepte 4) I love my converse as well! I normally wear about a 35/36 and I’m about 5’5, I am very used to my ankles just giving way and continuing on lol!
[h50h8in] (score 1, diepte 1 OP) Thanks! Is there a comparable style to the 2003 pair that’s currently being sold? I’m on their site but can’t quite figure out what to look for. I’m assuming the insoles are removable then!
[h50ixdt] (score 1, diepte 3 OP) Yup, I feel ya.
[h4y8sas] (score 1, diepte 1 OP) Thank you so much!! I’ll check all these out!
[h4ydsq6] (score 1, diepte 1 OP) Same here! My feet got wider after having my babies. And I broke my ankle a couple years ago and it’s a mess.
[h4ytgn5] (score 1, diepte 1 OP) Thanks!! I have used these insoles called 10 second insoles for a few years and I they are rigid but also have a foam top and are the highest I’ve found. But I wasn’t sure if they’re the right thing to use. https://www.tenseconds.com/collections/all
[h50glrg] (score 1, diepte 1 OP) I’m looking now! What style do you like most. I want heel cushioning too if possible.
[h52r96f] (score 1, diepte 3 OP) Awesome! Definitely trying these.

=== THREAD 152bx2h ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-07-17  SCORE: 19  REACTIES: 45
TITEL: what do you even do about foot pain
POST (source_id=post):
this is a new development, i started experiencing pain and noticed my feet hitting the ground in a unfamiliar way about 2 months ago. my heels especially hurt from standing or walking any distance.

 my pt (who told me my arches appear to be collapsing) recommended a specific, expensive type of insoles- they dont help at all. i try k taping arches and that barely helps either. the only thing that helps a tad is wearing crocs, but obviously i dont want to wear crocs 24/7 :/

im really depressed because i feel like i cant do anything that requires standing or walking for more than 20 minutes without hot, numbing, pulsating pain.  my pt said its possible to get the arches to return to their original position but idk if i believe that. im so exhausted of having to confront more and more issues and losses with each passing month..

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jsd6jv6] (score 16, diepte 0) Exercise. There are foot strengthening exercises you can do to help protect the arch. @hypermobilitydoctor on Instagram posts some good exercises for all parts of the body, plus research stuff. I definitely recommend her. She also posted a study from 2014 that showed that people with hypermobile feet should wear minimal drop shoes, meaning that the heel to toe height difference is less than 6mm. If we wear shoes with a thicker heel, it decreases our proprioception in relation to the ground, which is destabilizing. Also, I agree with those who have said to sought out specialists. There are so many complications/comorbidities with EDS that can affect our extremities. It never hurts to make sure there isn’t something else going on.
[jsd6sab] (score 8, diepte 1 OP) sounds dumb but i really didnt know it was possible to directly strengthen your feet, thank you so much
[jsd1yz9] (score 6, diepte 0) I love my crocs, try finding more shoes with the built in arches or foam, try crocs sandals.

I roll my feet with tennis balls and ice water bottles. Also stretching my feet and cavs. I stand on a stair with my toes and do calf raises.

It's mostly temporary relief, not a cure all by any means.
[jsd77tc] (score 5, diepte 2) I totally understand! It’s weird to think about if it’s never come up before! That’s why I love following hypermobility specialists and physical therapists on social media. They post some really useful stuff!
[jsdw71s] (score 5, diepte 0) My arches collapsed more than a decade ago. I have extremely flat feet. It was extremely painful. My feet would throb and swell up.

I am happy to say that I can walk, cycle and do moderate hikes now. I am extremely limited to supportive footwear - shoes that won't let my ankles roll in. Hiking shoes, combat boots, Mary Janes, clogs, high top shoes etc are great! My favorite find was socks with compression and cushion - feetures makes my favorite kind!

Foot exercises helped a great deal - pushing your foot against a rolled towel. I also bought a air pressure circulation leg massager on Amazon - excellent for pain. Compression socks are fantastic too. I've used an inexpensive TENS machine in the past, but don't need it as much now. You can also buy a collapsible bucket and some Epsom/magnesium salt. Works wonders. 

The approach I found works best for me is stability + strengthening. Stability will come through your choice of socks, insoles and shoes. Strengthening will come through exercises. Pain management helps a ton. 

Don't lose hope and hang in there. I've been able to hike glaciers, cycle to mountain passes, and lead a very fulfilling and adventurous life.
[jsd8j9a] (score 4, diepte 0) Crocs and well fitting running shoes are my secret to success. I basically live in shoes because it made such a difference.
[jsdp9ht] (score 4, diepte 2) I think the Hoka Clifton is really comfortable. The Nike Air Pegasus is also really soft. I'm not wild about OnClouds and think they are super hard and not ideal despite my doctor pushing me toward a stability shoe.  

I have flexible flat feet and have personally determined that I find insoles and firm arch support kind of painful. I basically look for highly cushioned sneakers because they have that soft give that I love. My crocs that I pretty much live in when in my house are the glitter platform ones because I found the platform ones to be even squishier than basic ones.
[jsdbjpx] (score 4, diepte 2) I also find that switching shoes based on what support I like helps. I wear different shoes everyday to mix up which part of my feet get “tired” if that makes sense. I’ll wear supportive sandals one day, gym shoes the next, different gym shoes the next, etc.
[jsd5x9d] (score 2, diepte 2) My cousin has EDS related SFN so I can’t really say what it feels like or what all the treatment options are but I know that she was perscribed a TENS unit to use on her feet that has helped her a LOT
[jsd30rc] (score 2, diepte 2) I have had insoles before that cushion my heels, I forget what they were called.. think they were by Dr schols. They weren't very expensive, they built basically a heel and then your heel rested in the heel, and forced your arch to work. They were nice and how I was able to be on my feet all day in a pharmacy.
[jsg7szy] (score 2, diepte 1) All of this! I’ve had the same foot pain, it’s still there but not as bad after PT and keeping up with it at home.


I can highly recommend a BOSA Board and Correct Toes.

Strengthen the sides of your hips.

But biggest of all-  be mindful of how you stand! We often over-flex our legs and this will stretch the Achilles tendon and cause it to freak out in pain all the way down to the feet.
[jslqyn7] (score 2, diepte 3) Spelled it wrong! It’s MOBO Board: https://www.moboboard.com/exercises
[jsdm1u8] (score 2, diepte 1 OP) i already got the dont work and be poor part down to a tee😅 but yea now that you mention it i feel like hoka sneakers would be a good fit
[jsdpw8e] (score 2, diepte 2) I asked a shoe store guy at REI what shoes what make me feel like I was walking on a cloud and he pointed to HOKAS. He was correct. I had “Arthrex” ankle stabilization surgery and it even helped my hip on that side. Doc said that the ATFL tear didn’t show but when he did opened it up, the ATFL was like frayed rope and was totaled.
[jsdjjlk] (score 2, diepte 0) I feel this dude. I had chronic foot pain starting at 17. I taped my feet daily and got custom orthotics. That lasted until I was 20 and I caved in and got foot surgery on my right foot.

For me personally, it was life changing. My chronic pain was gone immediately after recovering. It may not be a long term solution but i will do as much as i can to stay on my feet for as long as possible, even if it just is by a few years.

I'm 24 now and only have minor pain on occasion, usually just on busy days. However, i definitely need new orthotics as my feet have changed and i think i hold my weight differently
[jsdlx0s] (score 2, diepte 1 OP) thats awesome, glad it worked out for you. at this point i need total jaw joint replacement and cubital+carpal tunnel releases, im delaying all
of them bc i dont have the energy to fight with insurance. but i hope if it comes to that for my feet i can have the same relief
[jsdn01c] (score 2, diepte 2) Yes i was very lucky and had exceptional insurance at the time. Not the case anymore sadly. Good luck and I'll keep u in my thoughts. You can do this!
[jsdxuyi] (score 2, diepte 1 OP) wow this is amazing to hear, thank you so much
[jsf31d4] (score 2, diepte 1 OP) thats a good point, ill keep that in mind for sure. thanks for sharing!
[jse83wc] (score 2, diepte 0) I have a lot of experience with this. It was a drama that lasted about 2 years longer than it should’ve. I ended up needing arch reconstruction from two ligaments detaching from my arch. I’ve linked the pattern of taping that worked best for me. In the video he uses a lot of layers but I just did the ‘X’ on the bottom of my foot that wrapped around my heal that he shows in the beginning of the video. [taping for posterior tibial tendon dysfunction](https://youtu.be/OqHbg7OQkds) you can modify this to suit you. 

It was very painful and I’m sorry your going through this. In my case I know when my ligaments detached bc I heard and felt a loud pop. So painful and I was told nothing was wrong until I saw a very knowledgeable surgeon. Even the tech that read my mri said it was normal. I’m doing very well now though three years after surgery. I can walk without pain finally!
[jsg85a1] (score 2, diepte 1) Whoa! So glad you’re feeling better - was this in one foot or both feet?
[jsgc70a] (score 2, diepte 2) Thankfully just one foot. It was a difficult recovery for me. But like I said I’m doing very well now. I hope you can find a solution in these great suggestions and comments
[jsej7sy] (score 2, diepte 0) The insoles, the ones moulded for you can kind of actually help if you use them enough. Losing weight must help bc gaining weight only hurts me. I think it's all just systemic. My feet are so hypermomobile that when i gain weight and am not in my best shape and am inflamed and also not moving around much it's all SO bad. When I'm not in shape but I go for walks in bad shoes, my feel are sore for days. It'll take at least 30 minutes in the morning for my feet to be able to brace me and I've not even been "on them"! I'm in the worst shape I've been in my life these past 2 yrs, and I have to say that it's contributed SO much to my overall EDS pain, especially my feet and knees.
[jsd0flv] (score 1, diepte 0) The OP flaired their post as "Questions". Please keep any and all comments to **personal experiences only**. If any factual information or advice is provided, please cite a **reputable website or study** linked within your post. No one in this sub is a *verified* medical professional, and as such, we do not allow medical advice to be given or asked for.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[jsd1om1] (score 1, diepte 0) Based on what you're describing I'd say go see a neurologist (preferably a neuromuscular specialist) and get tested for Small Fiber Neuropathy
[jsd28hm] (score 1, diepte 1 OP) are there any treatments for it? i cant afford to see any more doctors for conditions that have no treatment or cure
[jsd68t2] (score 1, diepte 2) Your post or comment has been removed by the moderators of r/ehlersdanlos for the following reason:

**• Rule #1 - We Aren't Doctors**

The rule can be read in depth on our wiki at the following link:

https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_1._we_aren.27t_doctors.

This is an automated message. If you have any further questions as to why your post or comment was removed, please contact us at the link below:

https://www.reddit.com/message/compose?to=%2Fr%2Fehlersdanlos
[jsd6wjr] (score 1, diepte 2 OP) i have a TENS unit! never tried it on my feet but definitely will today
[jsd6a0h] (score 1, diepte 1) Your post or comment has been removed by the moderators of r/ehlersdanlos for the following reason:

**• Rule #1 - We Aren't Doctors**

The rule can be read in depth on our wiki at the following link:

https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_1._we_aren.27t_doctors.

This is an automated message. If you have any further questions as to why your post or comment was removed, please contact us at the link below:

https://www.reddit.com/message/compose?to=%2Fr%2Fehlersdanlos
[jsd2dlw] (score 1, diepte 1 OP) yeah i wonder if i can find insoles that are super cushioned, the ones i have are really stiff
[jsd432z] (score 1, diepte 3 OP) cool thank you, ill look into it :)
[jsfzavp] (score 1, diepte 1) Op, don't be afraid to wear your crocs with socks!! No blisters!! And crocs now comes in many styles besides the clogs if you want to be more discrete. 

I only wear Crocs now. Nothing else gives me the pain relief I need.
[jsll0mj] (score 1, diepte 2) Can you drop a link for bosa board?
[jsdafhh] (score 1, diepte 1 OP) i wish i could find running shoes that are as spongey/cushioned as crocs on the inside, that really seems to be whats most important for me
[jsdaspv] (score 1, diepte 0) Memory foam inserts? I know Skechers make some really comfy plushy shoes.
[jsdb0wf] (score 1, diepte 1 OP) good idea ill look into it :)
[jsdes76] (score 1, diepte 0) Surgery by a knowledgeable surgeon. Hoka sneakers. Don’t work and be poor. Elevate them as much as possible.
[jse5hz9] (score 1, diepte 0) Disclaimer: I wear women’s shoes, so my advice is coming from that perspective.

I’ve had flat feet my whole life. Severely flat feet, at that. Flat enough that people have noticed and asked why my feet look so weird. Not once have I used one of those really expensive insoles. I find it easier to invest that money in at least one nice pair of shoes with really good cushioned arch support. For me, it’s a pair of gym shoes that have lasted me four years. I got them on sale too. I can check the brand if you’d like.

When I’m not wearing those sneakers, I’ll wear:
—Wedge/platform flip flops or sandals with good arch support (I like Cloud Steppers)
—Wedge/platform boots, especially the kind with extra cushioning (I can check what brand my favorite boots are if you’d like)
—Heels (they’re not great, but when I need to dress up, they’re more comfortable than flats)

Flats or regular flip flops are hell. Every time I’ve worn them I’ve regretted it. I’ll wear Vans or Converse sometimes because they look nice, but they’re not comfortable either. If you want to wear shoes like that, high tops are usually the lesser evil for me.

Basically anything that keeps your feet (and especially the middle part of my feet, where the arch should be) as far from the ground as possible is going to be best, especially if there’s some extra cushioning as well. Almost all of my shoes make me an inch (or more) taller.
[jse6brp] (score 1, diepte 1) Oh, I also have specific shoes that I wear around the house now (Adidas slides) and it’s made a huge difference. Crocs shower shoes are good if you don’t want to get your slides wet after showering.
[jsfseof] (score 1, diepte 0) Same issue. Wear during the day not at night. Gentle relief. Helped after one day. Saw a specialist referred by my EDS doc. Gentle relief. Will absolutely help. Will help you work your way into the insoles, maybe? I got it only two days ago. Helping tremendously already. Amazon. They have many. Hope this helps! ❤️
[jsfzpgz] (score 1, diepte 0) Hi Op!!

Everyone has great suggestions!

As for me, after almost a decade of foot pain, I finally got a mobility scooter. That's probably the thing that reduced my pain THE MOST because my body simply does not care to stand to walk with no pain anymore.

I was born with collapsed arches so it was always pain management for me. Compression socks that go up to your knees do wonders!

Wish you the best!
[jsg3yc9] (score 1, diepte 0) I started wearing platforms for this exact reason. Being close to the ground even in shoes is excruciating - especially because I have shortened tendons because of my toe walking
[jsgbqel] (score 1, diepte 0) Consult a podiatrist. I had no idea my horrible knee pain was sourced from overpronating until a podiatrist figured it out. They got me custom orthotics (which thankfully my insurance covered).

If you’re in the US but don’t have insurance, Red Wing (the leather boot company) has locations with a fancy machine that measures and maps your feet to create a custom orthotic. It’s around $100-$150 IIRC and comes within a few weeks.
[jsk8lip] (score 1, diepte 0) I have very flat feet.  I have custom insoles, or I buy bjorn or dansko shoes from st vinnies or ebay.  My feet have started bruising in the exact center of the sole now—am thinking it’s planters fasciitis but don’t know for sure.  

It’s very painful and I lie down a lot when I’m at home.
[jspux6h] (score 1, diepte 0) Stretches everyday (20 mins plus).  An adjustable boot for when u sleep.  I have plantar fibromatosis.

=== THREAD 1qjfi2a ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2026-01-22  SCORE: 34  REACTIES: 45
TITEL: Toes smashing against shoes, need advice
POST (source_id=post):
I have custom insoles but they aren't enough. No matter how wide my shoes are, my toes smash against the sides. I've truly tried it all. Compression socks make it worse and my toes will smash together and blister in them. I live up north in the cold and need to wear warm boots. I wear timbs which are very wide, even too big and still, I have this issue. 

I'm at a loss. Shoe shopping has always been a nightmare. My feet are NEVER happy. 

Looking for what's worked for others, any and all questions and suggestions welcome!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o0ylbku] (score 21, diepte 0) I have weirdly skinny sloped ankles that just slide around in shoes unless they're laced very high up the foot. Toe bashing and everything. Maybe something with an ability to secure it better around the top of the foot/low ankle (so no rubbing) would help? I wish I could send a picture of my tennies with the extra holes. Good luck!
[o0ymnxz] (score 16, diepte 1) Have you tried a heel lock lacing method? I have really narrow heels (and a very wide midfoot), foot-shaped shoes with that lacing are the only thing that’s remotely comfortable and secure.
[o0ysso6] (score 16, diepte 0) just out of curiosity and this may seem weird, have you tried putting a barrier cream between your toes? im autistic and have severe sensory issues about my toes touching one another and this has been the life saver for me. maybe with toe socks and barefoot shoes aswell?
[o0yqo8a] (score 9, diepte 0) Here's what has worked for me, I haven't had blisters or hurting feet since I've switched. Socks made from natural fibers, cotton or wool no polyester. Barefoot shoes, they're foot-shaped and flexible so I don't get rubbing or pinching. Different brands work for different foot shapes. Lacing techniques for the right fit that doesn't move around on me. My winter setup is Peerko Go combat boots with wool inserts, laced tight on the foot and looser at the ankle.
[o0yvhel] (score 9, diepte 1 OP) I use a powder and it helps with blisters and smell but it does not stop them from smashing up against the shoe.
[o0yl6f5] (score 8, diepte 1) My injinjis were absolutely life changing. It took a while to get used to the in between the toes thing, but now I can't stand my toes touching. 😄
[o0yrwfv] (score 8, diepte 0) I always have issues with my pinky toes rubbing in any shoes. No matter what kind. Within the past few years I have found slides that help a lot of my feet issues. I realize that’s not ideal for you. But the thing that caught my attention is your toes against each other. One foot recently, my pinky toe is almost going under the toe beside it. To the point that visible skin layers are missing on both. Have you all experienced this? I have avoided closed toe shoes for 4+ years.
[o0ypcpg] (score 7, diepte 1 OP) Not in 20 years, no
[o0yzxi7] (score 7, diepte 1) Same. 

Shoe shopping has become an adventure, to say the least. 

Pinky toes squished and buried underneath the the toe next to it.

Big toe swelling, compression, and knife-like stabbing.

Have always had a long, narrow foot with a high arch.

All of which has been steadily collapsing and breaking down over the decade.

With a more rapid degeneration marking the last couple of years.

I'm 48. 

But my breakdown is on par with those in their late 70's and early 80's.


Hugs to everyone trying to find proper support and steadfast understanding.
[o0z4qds] (score 7, diepte 0) The north? Say no more fam. https://muckbootcompany.com/collections/womens-boots/products/wcht000?variant=51587704357146

Though not an everyday wear type shoe, I’ve had mine for 5 years and they are as solid as the day I got them. It’s like walking with leg braces lol, but somehow the boot perfectly cushions and molds to your foot immediately. Please try them! Great for rain & snow and shitty northern weather!
[o0yn378] (score 6, diepte 2) I just looked it up and I haven't! That would solve the tortuous experience of shoe shopping though, at least some of it. Thank you!
[o0yk0t5] (score 5, diepte 0) Have you ever tried toe socks?
[o0zdqjk] (score 5, diepte 2) THIS!!! I recently purchased wool toe socks and they are an absolute game changer!!
[o0yvcaw] (score 5, diepte 1 OP) YES that's exactly what's happening here. Any shoe it happens
[o0yy6q3] (score 5, diepte 2) in your post you said the shoe is so wide you have a lot of space, is the issue the feeling of it being smashed up and that sensory bit drives you mad or that the side of the show is making contact with your toe and causing issues still?

if its the first issue if you have time now use some barrier cream with a thicker sock and see how it feels. and make it a thick later of barrier cream or oil.

if its the second still do the barrier cream but use a comfortable slippery stocking and then a thicker fleece sock for frotection.
[o0yrtfu] (score 4, diepte 0) Have you been to a real shoe store where they measure your feet. Not sure where you are located. 

They also carry sizes up to 7 extra wide. And different brands do different fits unfortunately.
[o0yytct] (score 4, diepte 3 OP) No it's not a sensory thing, it's causing pain and sometimes blistering. When I say smash, I mean smash. I wear thick boot socks and use powder on my toes. It helps but it does not fix the issue.
[o10xqgq] (score 4, diepte 4) okay… if you go to your orthopedic shop can you ask them to try those silicone things for bunions and modify them for your toes to keep them from blistering?
[o0yx4xt] (score 4, diepte 0) Order Hoka extra wide. If you have a dicks sporting goods sometimes they have the wide you can try on in store but the extra wide I've only found online.
[o0yzjg5] (score 3, diepte 0) I have this problem to the point that I keep busting the toebox out of my shoes.

I had a pair of vibram five fingers in college and I'm seriously thinking about going back to the toe shoes

toe socks + doc martens also have worked for me in the past
[o0z0lvn] (score 3, diepte 1 OP) The doctor said they're not actually wide so they probably are collapsing
[o0z7v80] (score 3, diepte 2) My mom’s feet do this, and I suspect mine will later. Docs have suggested getting fitted for shoes, as well as physical therapy (of course) to strengthen your muscles around those collapsing tendons. My mom was wearing shoes three sizes too big for her and was still experiencing the same as you until her PT helped her get new shoes. 

I’m sorry. It all sucks and it all costs money none of us have.
[o0zebs1] (score 3, diepte 0) I think I understand what issue you’re having (I may be wrong though since I’m more of a visual person haha). But the same thing happens with me because my transverse arch is very weak so that part collapses when I put any weight on my feet and my toes spread. Because of this, I also have hammer toes because they’ve been crunched up in shoes for years. This may be an odd suggestion, but have you tried ballet toe separators? There’s ones, I think they’re called cocoons, that go over the pinky toes and down past the bunion area to keep your toes from smashing into each other when inside a pointe shoe (but they can be used in other instances as well! Such as in regular shoes..). They’re also gel padded so there’s some cushioning as well. You could put them on, then your sock, then your shoe.
[o0zp9bx] (score 3, diepte 0) Steger mukluks. I’ve got canoe oars for feet and they’re the best. If you need like a work-boot boot, I’ve got the Earth combat boots, and ::if you remember to take out the stock insole before you put the orthotics innnnn:: they work really well.
[o10jr91] (score 2, diepte 3) Do they make compression versions? Do I want that
[o0yry9l] (score 2, diepte 1) Thank you for articulating that! Very helpful.
[o0zmb2l] (score 2, diepte 2) Sounds like you need barefoot shoes. Some companies make them more padded so walking on concrete doesn't hurt you. Start slow; follow the guides on how to get acclimated.
[o106ojy] (score 2, diepte 2) Even barefoot shoes? They have winter models too.
[o10szh9] (score 2, diepte 3) I can’t wear those type of shoes due to my other foot issues. If I don’t have these specific foam type soles then I literally won’t be able to walk after a couple hours. My heel starts with the strong pain, cramps under my foot in the middle, my tendons/ligaments connected to my toes will start popping out of place.
[o112umx] (score 2, diepte 4) Understandable. For that reason my best shoes right now are a pair of studded winter boots with suprisingly wide toe box but thick soles and ankle support, and a pair of Skechers wide fit worn with wool socks if I'm gonna walk far or be on my feet a lot. They're cushiony, but a soft enough top so they could widen with use and fit my wide "natural" feet. I have feet that look like they've been barefoot forever, which they kind of have been (I've always bought zero drop, stretchable top, often a size or two too big before barefoot shoes arrived). Wide fronts, high arches, long active toes. Folded under short pinkies but it's genetic (I've checked relatives feet haha). But now at 38 I seem to need more cushion than the barefooters can provide.

The wide fits exist tho! And in plenty of good brands, you just gotta find the right model.
[o0z505s] (score 2, diepte 0) Keene shoes have a wide toe box that fits my toes without needing to get a wider shoe at the middle
[o0z8a5t] (score 2, diepte 0) id strongly suggest trying out Topos brand sneakers and wearing them with a heel lock style lace if you haven't already! I have very narrow feet and ankles but my toes splay and they actually keep my feet in place without my toes getting pinched.
[o1dqq5c] (score 2, diepte 1) This was going to be my suggestion too, Topo Athletic brand shoes with heel lock lacing. My feet are narrow but totally splat into pancakes when I weight bear, and pinky toes get jammed. But when my heel is locked into the correct position in Topos, the toe box is ROOMY AS HELL and it feels so good.
[o0zi74c] (score 2, diepte 0) Injinji (maybe I spelled that wrong) makes socks with pockets for each individual toe. That could help your blisters if your toes aren’t touching each other. 
Different lacing patterns can make a huge difference. I’ve even seen one where different laces are used towards to toes versus towards the ankle so they can be adjusted separately.
[o0zsqo1] (score 2, diepte 0) Have you ever tried on the Dr. Martens Airwair Combs Boots? The inner sole is super thick foam padding, the inner sides are pretty padded too, and they’re almost comically wide. I don’t think I can post pictures here, but I’ll see if I can message you some! Years ago an EDS specialist okayed using them in place of the $700 custom orthotic/boot set we had been looking at, since they basically accomplished the same thing, and I’ve been yapping about them to ANYONE who will listen ever since😁
[o0zuhpv] (score 2, diepte 0) This happens to me on the outside pinkie toe side and the inner big toe bunion (thanks, mom!) side.

It seems to only happen under very specific circumstances. I have May-Thurner syndrome (compression of my ilac vein) and it's made venous return from my lower half to my heart an issue.

When I'm well compressed from my tummy to my toes (socks, pants/leggings) and have on flat shoes, I tend to get some rubbing but mostly, oddly feels like the toes are doing nothing more than touching the shoes and they are burning/aching from that alone. It happens when I'm sitting and then when I stand up and try to walk, I'll flex and stretch my toes, go up and down on them. Nothing works until I take them off and stretch my legs out.

I'm still experimenting with what works. I think that my issue is mainly from venous return to the heart/POTS type symptoms, so my one suggestion would be to ask does hydration help at all? 

At times some part of my body feels weak or unable to stand external pressure  (e.g. I can't open a jar or my pants feel like they're suffocating me). Typically that means that I need to hydrate with sodium. Usually after that, my body feels better: as if it comes closer to equalizing internal and external pressures. More blood travels upward and opening that damn jar no longer seems like a Herculean task. Maybe additional hydration could help to "fill out" your toes.

Hope that makes sense and doesn't sound too crazy! 😅
[o10jktn] (score 2, diepte 0) Wait the same exact thing is happening to me and my toe joints hurt so bad the compression makes it 1000% worse

I literally wore nothing but Birkenstock sandals with compression socks all year that’s how desperate I am. Really hoping there’s some good ideas here
[o11im87] (score 2, diepte 0) First - I like altras for a wide toe box, highly recommend trying them out if you haven’t yet. 

Second - I totally feel your pain!! My feet hurt constantly and I’ve given up on “cute” or fancy shoes completely this year. The fragile skin component is enough to destroy any chance at breaking the shoes in and eventually not blistering. And every day the soles and arches of my feet ache. I’m still trying to figure out how to take care of myself, wishing you the best of luck with the same.
[o11po2m] (score 2, diepte 0) While Timberlands may sometimes have a wider toe box than many brands, they're not going to be anywhere near as wide as brands that specifically make wide toe box shoes. There are a significant number of brands doing that, and you can easily Google them.
[o12lu7d] (score 2, diepte 0) My absolute favorite shoes are a pair of keens steel toed targhee shoes (not the boots) with a stiff overpronation insole tucked under the built in padding. The insole is rigid enough to hold my arches in place so my feet can’t go careening forward, and the steel toe keeps the toe box firmly away from the sides of my feet. I also (very carefully) flatten down the steel toe to be a bit thinner and wider to better fit my feet. I’ve never had a sub or dislocation in my toes wearing a pair of these, but I have in literally every other shoe I own. Including crocs and flip flops somehow 🤷‍♂️
[o1443zq] (score 2, diepte 0) I totally get the frustration with toes smashing against shoes. I've found that choosing shoes with a wider toe box can make a big difference, allowing more room for movement. Lacing techniques that secure the shoe without compressing the toes might also help.
[o1eyodr] (score 2, diepte 0) I’d try something that has more of a heel drop. I like my Hokas because of this and they help my leg feel anchored.
[o0ykoop] (score 1, diepte 0) Maybe custom shoes? If you have tried extra wide ones already, that might be the only remaining option.
[o13z63o] (score 1, diepte 2) Wow that literally described everything about my feet. I’m 29. I think that’s what happening to my feet. I used to have high arches, long skinny feet. Now they kinda are flat footed and I walk on my toes/ball of foot more without realizing. (I’m also AuDHD). But reading your comment really just blew my mind and hit home.
[o0z04dw] (score 1, diepte 0) Are your feet wide all the time, or do they spread out in your shoe when you step down?
[o13cts6] (score 1, diepte 0) My toes curl up, like elf shoes. I went out drinking almost a year ago. My nails turned back and one of them fell off the other day.
[o1cgkwm] (score 1, diepte 0) I always wear the open toe compression socks, for what that's worth.
[o1ke95p] (score 1, diepte 0) Have you tried the equivalent for your insole of a men's or the wide size it might not be aligning with your box toe. You can even measure and compare with the brand sizing information
[o1kmyv6] (score 1, diepte 1 OP) I've paid more attention to it and in the morning it's okay, but as my feet get tired my toes splay out and bang against the sides and it gets worse the longer I walk
[o0zo9gn] (score 0, diepte 0) My dude, I think you just need wider shoes and toe socks

