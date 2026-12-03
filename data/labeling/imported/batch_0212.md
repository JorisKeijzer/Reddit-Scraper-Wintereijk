# Label-batch batch_0212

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
Schrijf het resultaat naar `batch_0212.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 9eri9h, fff2p4, qc1k6x, 1mnaf0k, 1rrdcb6).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 9eri9h ===
SUBREDDIT: r/rheumatoid
DATUM: 2018-09-10  SCORE: 20  REACTIES: 50
TITEL: I’m hurting so bad. I woke up with my hands and fingers just absolutely throbbing. Now pain is in jaw, hips, feet, shoulders, back, and worse in hands. I’m crying.
POST (source_id=post):
I sent a message to my rheumatologist. He suggested I go ahead and go to the emergency room. I hate to go because I’ll be looked at as pain med seeker I’m sure due to the region I’m in. Do I go anyway? I’m miserable. I don’t want to spend anytime in a crowded ER but my pain is intense. Have any of you ever gone to ER for your RA pain?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e5r0m45] (score 20, diepte 0) If you can take it, ask for prednisone. After having gone through a recent flare it’s probably the best thing to quickly address acute inflammation pain.
[e5r1rgx] (score 10, diepte 0) Also, if you happen to be anywhere near this stupid hurricane that’s barreling toward the Carolinas, that’s probably where your pain is coming from. I currently feel like I’ve gone 9 rounds with a transfer truck. I hope your pain eases soon!
[e5r632b] (score 9, diepte 1 OP) Thank you. I have a love/hate relationship with prednisone. It works sometimes but it always makes me ill. I haven’t decided what I’m doing yet because I really don’t want to go to ER. Thank you for the advice. It makes all the difference when i know there are others just a few clicks away who understand how I feel.
[e5r1unf] (score 9, diepte 0) This. Prednisone >20/25mg or a IM corticosteroid shot (betametasone, dexametasone). That has nothing to do with pain meds and you shouldn’t be seen as one for asking for them.
[e5r1nu1] (score 5, diepte 1) I second this suggestion.
[e5rr7q9] (score 5, diepte 2) Yes, my RA pain has ratcheted up with the weather. I know they say it’s unproven that we can feel the weather in our pain, but they are wrong.
[e5rw2yx] (score 5, diepte 1) ER nurse here (who also has RA) - in the US at least, due to the opioid crisis, it is unfortunate but anyone who presents to the ED looking for pain relief without an easily confirmed and/or obvious problem (broken bone, serious laceration, cardiac issue proven by ekg/labs etc), is going to be scrutinized as a potential narcotic seeker. you may get a sympathetic doctor who will give you a dose of an opioid medication while you are in the ER, but most of the time the most you are going to get is an iv NSAID and discharge instructions to follow up with your specialist. 

people with chronic issues that cause intermittent pain really need to follow closely with their specialists and have backup medication at home.
[e5ruypn] (score 4, diepte 2) And those understanding others are absolutely on your side, rooting for you all the way. I hope your pain in addressed in a timely manner and you’re feeling better soon. Pain so bad you’re crying is nothing to feel bad about, asking for help with your pain is not something you should hesitate to do. ❤️
[e5riud5] (score 3, diepte 2) Thirded
[e5r7abo] (score 3, diepte 1 OP) Im about 2 states away from the coast but it’s been raining a lot here and we’ve had flooding in my area. My son’s girlfriend’s uncle is actually missing in a flooded river. My son didn’t have school today because of all the flooded roads. I hope you feel better soon too and that the hurricane stays out of your path!
[e5r81ym] (score 3, diepte 3 OP) We are fine, live on a hill. It’s been 3 days now since the Uncle went missing after his boat overturned but I told son’s gf that she can’t lose hope (even though ..... it’s been 3 days). Positive vibes headed your way!! 💜 Hoping you stay safe as well.
[e5so4t1] (score 3, diepte 3) Hogwash! Anybody living in a southern coastal state will tell you that. My sciatica problems and my daughter's lupus flares every time a low pressure system even considers entering the gulf.
[e5r6vvo] (score 3, diepte 1 OP) Thank you so much for the good advice and just taking the time to reply! I hate prednisone but I know it has its uses in RA treatment. I’m not sure if I’m going to ER. I live in a small town and the hospital isn’t much. But I have an awesome primary physician who I’ll call first thing in morning. He will get me in and give me an IM corticosteroid shot.
[e5r6b02] (score 3, diepte 0) Can you go to an urgent care instead of ER?
[e5rinb0] (score 3, diepte 0) Never been to the ER for RA pain. What would or could they even do?

In my worst times I just hunker down with heating pads & ice packs (alternating) and alternate ibuprofen & Tylenol, and I pray for the barometric pressure to change. :(
[e5rtzmq] (score 3, diepte 1) I went to ER once and they couldn’t do anything. I asked about injections but they said I had to go through the rheumatologist which can take weeks. 
I take ibuprofen and top it up with paracetamol if it’s impossible to sleep. It sometimes works. We just had 2 weeks of stormy weather where I live so it’s been bad, but knowing it’s the weather helps as I know it will pass. I try especially hard to avoid trigger foods when the weather is bad and don’t make too many plans. Sometimes you have to tough it out and spend the night prowling the house, breathing through the pain and being exhausted for a while.
[e5rvqvr] (score 2, diepte 3) Fourthed
[e5tgaa7] (score 2, diepte 4 OP) Got a corticosteroid shot today!! Plus a script for steroid dose pack to start tomorrow if no better.
[e5r1i12] (score 2, diepte 0) I have before I knew I had RA and other than the fact that they didn't even think to check for RA they treated me like a drug seeker. So. I know how u feel. I am so so sorry. Ask for prednisone is you can and take nsaids if u can. Do u have access to a hot tub or tub? I feel instant relief in hot water. At least get in the shower, sit on the floor if u have to or put a water safe,chair in there and just let hot water run on u. It will help u.
[e5r7lis] (score 2, diepte 2) Omg, I hope that you guys are safe, too. Blessings to the Uncle and his family 😢 That doesn’t exactly sound promising, but I hope against hope that he’s okay.  (As I’m typing this, it has started thundering. Yay. Weather changes screw with me so much. )
[e5rtsgr] (score 2, diepte 3) It’s stupid to say it’s unproven when it’s so obviously true!
[e5tju3r] (score 2, diepte 2) Get some rest and be patient and it’ll resolve out. Shots (depending on which one they gave you) may take a bit longer to act but require no tampering, which is very convenient. Hope you feel better soon. Rest helps so much during flares, I can’t overstate that.
[e5r66hy] (score 2, diepte 0) compression gloves, hot bath with epson salt. Prednisone and motrin
[e5tgo6p] (score 2, diepte 3 OP) I was able to get a corticosteroid shot today! I’m hoping it will start working soon! Thanks!!
[e5r9df2] (score 2, diepte 1 OP) I have one in my town but I wouldn’t go there. It IS all druggies that go there. I’m going to try to get though night and call my primary physician first thing in morning. He will get me in (my rheumy didn’t offer) and get me a steroid shot at least. I can count on him. Thank you for responding though!
[e5r9mfj] (score 2, diepte 2) Dang :( when my back gets bad urgent care will give me a shot.
[e5r9590] (score 2, diepte 0) I'm eating a shitty bowl of home made miso soup, preparing for a juice fast. I've had a bad flare that is going on 3 months now, desperate for something. I have toooons of prednisone in the cabinet but am trying to find a way around it. I do however take it when I have an active and rare week, which is racing for me. Good luck. I also consume a bunch of marijuana.
[e5r9hch] (score 2, diepte 1) Just realized I'm grouchy and venting on here, didn't answer your question. No, I've never gone to the ER for the pain but I have gone to my pain cabinet at the house. It's rare I take pain pills that aren't prescribed but there are days I would rather eat them and sleep.
[e5rj3fm] (score 2, diepte 3) Try CBD oil. Any kind of marijuana containing THC also makes me anxious, but CBD has the opposite effect on me. It seems to help my inflammation and pain. It's not a panacea, and doesn't take the place of steroids for a flare, but helps take the edge off. Of course, I don't know where you live and if you can even get CBD there; I'm lucky enough to live in California where you can get it all over the place.
[e7fhv0p] (score 2, diepte 3) If it’s increasing your anxiety, you’re probably using the wrong strain (a sativa). The indica strains are the pain-relieving ones. Although for sure, if you’re in an illegal state like most of us you have zero ability to choose the strains you get. 😔
[e7hn99s] (score 2, diepte 4 OP) Thanks! That’s good info to have if I ever get to a legal state!
[e5rl6gd] (score 2, diepte 1 OP) I don’t know. I was thinking some type of pain control but it’d be only temporary. I’ve decided to just wait out the night with heat/cold and one of my husband’s pain medications. Thanks for advice!
[e5rn2pf] (score 2, diepte 2) Sure thing. I really hope you’re feeling better soon!
[e5uwj7z] (score 2, diepte 3) glad you got in! i really was feeling bad for you when i read your original post. hope you are back to normal soon. <3
[e5rxt5o] (score 2, diepte 0) The last time I went to the ER they offered me no help except for a pamphlet explaining anxiety attacks and local churches who offer free counseling, along with an 800$ bill to hear the doctor say in as generic tone "I understand pain, I have pain, too, you'll feel better". Months later and I still can only sleep in one specific position and life is pain. I have insurance but no money for primary care. Fuck this life. I feel for ya! I keep hoping some AI guided breakthrough will create some super vitamin or something to help us all out of pain.
[e5ry0i7] (score 2, diepte 0) Not been to the ER, but to urgent care. Even then, it was mostly because I knew one of the doctors there (I used to work there) and he is a rheumatologist who has his own practice during the weekdays and moonlights at the Urgent Care clinic nights/weekends. If he wasn’t there, I wouldn’t have bothered. I had a few tablets of emergency pain meds left at home. 

If you feel it’s bad enough to go to the ER, absolutely do it. ERs are used to identifying drug seeking behavior. The first sign is coming in for “dental pain.” (Kidding, but not really) They will take you seriously unless there is reason not to. If your joints are red and visibly swollen, that’s pretty obvious proof. Let them know you have a confirmed RA diagnosis and your rheumatologist <name> recommended you go in. 

I’ve worked in hospitals for years, and this is a valid reason to come in if there are no other options. People come in every day for much less.
[e5s3p3t] (score 2, diepte 0) I'm so sorry :(  I hope that you are getting some relief today!
[e5r7ncb] (score 1, diepte 1 OP) No hot tub ☹️ and I can’t get down in a bathtub either. But I can sit in the shower. I can try that. I’ve also decided to try to hold out until tomorrow morning to call my primary physician. He will give me a corticosteroid shot for sure. Drug abuse is so bad in my community that I feel the ER will just send me back home with nothing and I’d have sat there, miserable, for hours. Thank you! ❤️
[e5tgdsh] (score 1, diepte 1 OP) Got a corticosteroid shot today!! Hasn’t helped yet but I’m hoping it does soon.
[e5r9sow] (score 1, diepte 1 OP) I have compression gloves. They aren’t great but will do. Can’t get down into tub. I’ll be able to get prednisone first thing in the morning. I can’t take Motrin due to gastritis and it does nothing to help anyway. I really appreciate your advice though. It’s good advice!
[e5rr9a5] (score 1, diepte 2) Kratom has been a lifesaver for me.
[e5su6t5] (score 1, diepte 2) Prednisone will work quickly. Make ur gloves are tight when swelled up or u won’t get the relief. Also wear at night. Take hot showers instead of bath and use wrist braces. Cbd oil rub is good too. Good luck! I was there a year ago
[e5rapx9] (score 1, diepte 3 OP) Yeah it sucks how bad drugs are around here. Glad you can get relief when you need it!
[e5rc0rl] (score 1, diepte 2 OP) Totally get it. I’m prescribed ultram but it’s just not cutting it right now. I finally relented and took one of my husband’s pain pills (he’s had 3 back surgeries with rods and screws). I’ve tried marijuana in several forms but for some reason it causes an increase in my anxiety. Sucks.
[e5rlp0q] (score 1, diepte 4 OP) That’s a great idea that I’ve been thinking of trying but haven’t yet. I’m in Kentucky and I know of one place I can get it here. I’m going to look more into this. Thanks for the great advice!!
[e5tgjzx] (score 1, diepte 2 OP) I was able to see my primary physician today and got a corticosteroid shot and a script for steroid pack if I’m still not better by tomorrow. Thanks so much for the info.
[e5vssqt] (score 1, diepte 4 OP) Thanks! I’m still hurting but not as bad as I was thank goodness. I don’t remember feeling that bad for a long time. I’m resting but also trying to get up move around so I don’t get too stiff. Thanks for checking on me!
[e5rm6o0] (score 1, diepte 0) In Texas and having my first really bad pain in about 9 months :( I'm not insured right now so it's tylenol or trees for me.
[jcbnbqs] (score 1, diepte 1) Aleve (2 morning and 1 at night) began reducing my fevers and overall inflammation a bit before I started Meloxicam again which luckily I still have an Rx for after leg surgery. I went from literally unable to move suddenly and a severe inflammation headache to at least being able to move sometimes. It also helped more with my fevers than Meloxicam does. I have insurance but am still waiting for proper care because of wait times. Took 2 months to get into my GP and it will be another month to see a rheumy.
[e5th07o] (score 1, diepte 1 OP) That’s what I figured would happen at the ER. I didn’t go because I can’t afford another hospital bill. I finally saw my primary physician today and got a steroid shot. I hope that super vitamin is created soon! Hope you find some relief!
[e5th6kc] (score 1, diepte 1 OP) I made it thru the night and got in to see my primary physician this morning. He gave me a steroid shot and steroid dose pack to start taking tomorrow if I’m still hurting. Thanks for your advice!!

=== THREAD fff2p4 ===
SUBREDDIT: r/rheumatoid
DATUM: 2020-03-08  SCORE: 14  REACTIES: 50
TITEL: Best activewear shoes for swollen feet?
POST (source_id=post):
I am trying to be active but my feet have been so swollen I can't tie my shoes. What shoes work for your RA feet? Men's or women's doesn't matter I am desperate.

&#x200B;

Thanks all.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fjy46lf] (score 10, diepte 0) I think it’s probably a personal thing, what shoes works best. I’ve found Sketchers to be just what my feet will tolerate even when bad. However, I am not super active when my feet are at their worst, but I do keep to regular walking as I believe that even if it’s for a shorter walk on bad days it’s still good. I keep 2 pairs of sneakers, one pair purchased during heavy swelling and the other on a not so swollen day. Seems to be roughly a shoe size difference plus wide vs regular. 

I started using crocs around the house a few years back, and it’s been such an improvement on my feet. We walk around a lot more than we think just by puttering around the house. I hope you find what works for you to allow you to be more active 😊
[fjyn57d] (score 10, diepte 0) I love Skechers.  They’re very comfortable & have a lot of different styles without laces.
[fjxzph8] (score 9, diepte 0) Hi.

My feet were wrecked by RA quite a while ago, but I did my best to keep going on them.

That was a bit of a mistake.  Allow me to explain:

What RA did to my feet was to attack the joint space and synovium, which also damaged nearby tendon and legiment  surfaces, which lead to my arches collapsing, and some bone deformity.  It was getting worse the more I walked, but I really had no choice.  

I told my RA doc I was shopping for a wheelchair because I was spent.  That got me the attention of a surgeon.

Three surgeries, two years, and a lot of terrible pain later, I can walk pretty well now, but not far.  The more I carry, the shorter the trip I can make.

Being athletic while having RA attacking your feet, to me sounds like playing volleyball with a broken hand.  

I am worried you may do more damage to yourself by trying to keep healthy.    

&#x200B;

Either way, I hope this word of caution helps.
[fjy91ry] (score 7, diepte 1) > Sketchers 

Ditto! I've had good luck with the GOGA Max and Ultra Flex ones especially.
[fjyd9k9] (score 5, diepte 0) Skechers! Or however it’s spelled. They make slip on memory foam shoes that I wear to long shifts at the ER where I’m up and down the whole time. Only shoes I found that work as well as my nursing clogs did
[fjyfn71] (score 3, diepte 4 OP) gentle hugs. We will figure this out.
[fjy3msi] (score 3, diepte 1 OP) I am sorry you went through that. I really feel this. it is hard to walk to the restroom most days but somehow I have to get exercise. I don't know what else to do though. I need to lose some weight. I will be as gentle with myself as I can and take lots of breaks.
[fjy5636] (score 3, diepte 2) Water, swimming pools? Something where gravity isn’t a factor?  I don’t have easy access to a pool. If I did, I think it’s best exercise choice.
[fjy547s] (score 3, diepte 1) I love Sketchers. They have all styles of flats. I even got a pair of ankle boots that are so comfy and stylish. Their walking shoes also rock, and I have some cute enough for work. 

They have a high toebox and don’t squash the top of my feet. I usually wear wide to WW but I can get a regular width with these. 

I catch them on sale on Amazon. They also have them at Famous Footwear.
[fjynsto] (score 3, diepte 1 OP) This seems to be everyones go to. Without laces would be perfect. like an athletic slip on.
[fjyo49s] (score 3, diepte 0) I live in Sketchers go-walks.  I usually wear a wide, but I can wear their standard width.  

Lots of cushioning.  A bit of stretch in the uppers.
[fjzwxlz] (score 3, diepte 0) Lots of people are recommending squishy Sketchers, but if those don't work for you, consider going in the opposite direction: Doc Martens. They're pretty roomy but they also keep your feet nice and stable inside because the soles are so stiff and thick. That's especially good if you're walking outside on uneven surfaces, like a gravel walking path. Sometimes you can feel those things through the Sketchers, and the flex-y, foamy soles translate to more joint movement and pressure points.
[fjydr8l] (score 2, diepte 2 OP) I am so sorry, I am new to this and don't fully understand when I should push myself and when I shouldn't yet. I was honestly under the impression that the swelling was a permanent thing from now on. My wife just suggested chair cardio so I will try to do something off my feet. I will take your advice and look into pools too.
[fjybjme] (score 2, diepte 3 OP) same, unfortunately :(  there's just nothing around me. I'll research though. you are right that would be a better option.
[fjz2b6j] (score 2, diepte 3) Local YMCA?
[fjyacnp] (score 2, diepte 0) I like adidas cloudfoam. The inside has soft memory foam, which is great for the pain on the bottoms of my feet. The shoe seems like it can stretch to accommodate swollen feet.
[fjyc96x] (score 2, diepte 0) If you have a speciality running/walking store near you, they might be able to help with this!  I’m sorry you’re suffering and hope you find something that helps.
[fjycr07] (score 2, diepte 2) Yes good luck!  Back when I was a runner, I got fit at one of these for shoes that matched my hair/foot type and it was really helpful.  Also their return policies were good if things really weren’t working.
[fk0c0c8] (score 2, diepte 4) Hehe yes.
[fjyin1w] (score 2, diepte 0) North face or Merrell’s hiking boots or hiking style athletic shoes with vibram soles for stability.  These types of shoes have support, cushion, and sole stability and they are lightweight.
[fjzggtw] (score 2, diepte 1) There's something to be said for a stiffer sole if your toes hurt.  But like many other shoes that otherwise work for me, the heels in merrells are a bit large.  Not as large as some, so YMMV.  And don't get the minimal sole merrells.  That purchase was a mistake for me. But Merrell hiking boots = good, with some heel slippage.

Some models of keens work for me, but not all.  They're great for preventing too much toe bending, just make sure you get a model that matches up with the width and positioning of your forefoot.
[fjz39bs] (score 2, diepte 0) ASICS!
[fjz55p8] (score 2, diepte 0) Fitflops
[fjzd9z3] (score 2, diepte 0) Check out Brooks Glycerin. They have very good cushion and their toe box is wide.
[fk0g2k8] (score 2, diepte 1) I’ve just ordered some DM brogues for work because of recurrent foot pain. I’m hoping the air cushioned sole will help.
[fjy0z85] (score 1, diepte 1) I’m sorry to absolutely agree with this: I know I will regret it if I push myself. 
It really sucks for us. I think the path is not using joints when they are swollen and going slowly and carefully when they are free from inflammation. 
I tried to keep going on my right knee for 2 years, and damaged it further and further because my immune system was attacking from the inside. I didn’t understand. 
Now, my left big toe area had been so painful and swollen, then I began a new medication and felt immediately better for a week and some days, so I dropped my cane on that toe and it is incredibly painful and swollen again. Grrr. 
I’m back on the couch watching the news constantly in our upside down world. 
🤣
[fjy2c17] (score 1, diepte 2) Yeah, and with low activity and steriods, I put on about 25lbs.
I have changed my diet and  try to do what I can, which isn't much.

Slowly I am losing the weight, but every now & then, some jerk in the bakery dept at the grocery store puts Portuguese custard tarts on sale, and I'm taking a few steps back.  ;)
[fjyf8ej] (score 1, diepte 3) Yes, I’m new to RA as well and I feel woefully undone by it all so far. I’m trying to pay attention and figure it out. Right now I feel like I’ve been shoved into a dark unfriendly and unfamiliar existence and I’m in panic mode but have to sit still or I’ll break. Anyway, I can’t run. 😭It has been very rough going. I’m still looking for remission and the right meds. Someone on here told me to not push myself too. As I’m writing this to you I realize I say this and I’m the one who has needed and still needs to hear it. Anyway, thank you for your post my friend. ❤️❤️❤️
[fjy1k7u] (score 1, diepte 0) Dansko makes the most comfortable shoes. I had bought 2 pairs of fitflops and both started to literally fall apart within 10 uses; and their customer service didn’t care.
[fjy33li] (score 1, diepte 1 OP) I am not seeing a whole lot on there website other than clogs. I am not sure how flip flops would work on a treadmill.
[fjyf0r1] (score 1, diepte 2) Dansko? I own all sorts of tennis and workout shoes from them. If you’re close to a Dillard’s go in and try on a few pairs to get your size.


https://www.dansko.com


https://outlet.dansko.com
[fjzgpz7] (score 1, diepte 2) Danskos have the biggest heel I've ever seen on a shoe.  Like clown-shoe large.  I think they work best on very tall or very overweight people.
[fjy5osw] (score 1, diepte 0) I love ASICS! I feel like I’m walking on clouds, relieves so much of my pain, wish I could wear them to work!
[fjy87pg] (score 1, diepte 0) I went to get my feet put in a machine in a specialist running / sports shop. From there they tell you which are best for your feet. They had really wide ones and ones with high arch support. I paid about £80 but very worth it. They also had a machine that made personalised insoles. They were £40 but I put them in all my regular shoes. When my feet were really swollen I would buy regular shoes and boots from plus size women's shops as they were wider.
[fjyclmi] (score 1, diepte 1 OP) that is a very good idea. I just searched and there is one in the mall outside of town.
[fjzx3r9] (score 1, diepte 3) > shoes that matched my hair/foot type   

I'm going to assume *hair* was an autocorrect error for... gait??
[fjzg72q] (score 1, diepte 1) In my experience no.  Normal people have no idea what abnormal feet are like.  I've had no luck at numerous shoe/running stores.  Had to figure it out on my own.
[fjyykct] (score 1, diepte 0) I love my Allbirds!
[fjzbv7p] (score 1, diepte 0) I had a similar issue and I went to a shoe looking for rocker bottom shoes. Luckily , the shoe store had an extremely informative and helpful woman who had a background with feet and shoes. (I believe she had a title of some sort but I don’t remember) She measured my feet and noted that when I stand my arches collapse and that with my “correct” shoe size my feet hurt too much. She also showed me how to lace my laces which would make my shoe not as tight on my forefoot.  I need to get use to them but I glad I got them. 

Our feet require a lot of thought and upkeep. I’m actually going to a podiatrist tomorrow because the shoes alone won’t fix my specific problem. For the record, they are new balance.
[fjzgmjo] (score 1, diepte 1) Tagging onto this, I've recently noted that some models of Brooks have an orgasmically perfect arch fit to my foot.  Way better than any other shoes I've tried on (re: arch fit).
[fjzd2px] (score 1, diepte 0) I had a similar issue and I went to a shoe looking for rocker bottom shoes. Luckily , the shoe store had an extremely informative and helpful woman who had a background with feet and shoes. (I believe she had a title of some sort but I don’t remember) She measured my feet and noted that when I stand my arches collapse and that with my “correct” shoe size my feet hurt too much. She also showed me how to lace my laces which would make my shoe not as tight on my forefoot.  I need to get use to them but I glad I got them. 

Our feet require a lot of thought and upkeep. I’m actually going to a podiatrist tomorrow because the shoes alone won’t fix my specific problem. For the record, they are new balance.
[fjzmrrp] (score 1, diepte 1) Yes. Great shoe. Get a half size bigger.
[fk2cmdk] (score 1, diepte 1) \+1 on Brooks, the support is really a life-saver for me
[fjzg15r] (score 1, diepte 0) In my opinion, altras. But only if your heels aren't super-narrow. I can't use them because of the aforementioned heel issue, but they're the most comfortable shoes I've ever owned for arthritic, swollen toes.

They're not cute, but by God they're the only foot-shaped show I know of, and I'll take that first any day.
[fjzg3x5] (score 1, diepte 0) I love my merrel's hiking boots. Enough support and enough give to accommodate swelling. For regular running type shoes, I've loved my Brooks - there's give and support and they help a lot.
[fjzmley] (score 1, diepte 0) Brooks. You can order some of them wide and I buy them a half size bigger.
[fjzu2d5] (score 1, diepte 0) Depending upon what kind of and how active, these have been my favorite. [olukai](https://www.schulershoes.com/mens-nohea-moku-by-olukai-mensnoheamokuolukai.html#296=51148&299=59652&303=60028). I'm not a shill, I am a fan because the backs fold down to make them a slip ons. The laces are decorative so they are stylish and require no tying. And the fabric is all elastic so it stretches around your feet regardless of the day you're having. I have worn them in an office setting, and as my medication has improved used them at the zoo, walking the dog, and hopefully on the disc golf course this spring. My case is severe so this is a testament to both my medication and the flexibility of these shoes!
[fk9lkep] (score 1, diepte 0) Skechers Go Walk are life-savers!
[frn19km] (score 1, diepte 0) Brooks beasts 4E width
[jca6a9k] (score 1, diepte 0) If you're struggling with swollen feet and looking for activewear shoes that can accommodate your condition, you may want to consider some options designed specifically for people with swollen feet. Look for shoes that are designed to provide extra width, cushioning, and support to alleviate discomfort and prevent further inflammation.  One resource you may find helpful is the article https://buniondr.com/best-shoes-for-swollen-feet-and-ankles/. This article provides a comprehensive guide to choosing the best shoes for swollen feet, including recommendations for specific brands and models.  In addition to using specialized shoes, you may also want to try some other strategies to manage your swelling, such as compression socks or wraps, elevating your feet when sitting, and staying hydrated. It's also important to consult with a healthcare provider to determine the underlying cause of your swelling and to develop an appropriate treatment plan.  Remember, taking care of your feet is an essential part of staying active and healthy. By choosing the right shoes and taking steps to manage your swelling, you can continue to pursue your fitness goals and maintain a high quality of life.
[jdhzum6] (score 1, diepte 0) I'm sorry to hear that you're experiencing swelling in your feet and having difficulty finding suitable activewear shoes. It can be frustrating when you're motivated to exercise but physical limitations get in the way. However, there are options available to you! Have you considered trying shoes that are specifically designed for swollen feet and ankles? I recommend checking out this helpful article on the best shoes for swollen feet and ankles: [https://buniondr.com/best-shoes-for-swollen-feet-and-ankles/](https://buniondr.com/best-shoes-for-swollen-feet-and-ankles/) , which may offer some guidance and solutions for your needs. Keep up your motivation and determination to stay active, and I'm sure you'll find a solution that works for you!
[fjy15e2] (score 0, diepte 0) I only wear shoes from the brand FitFlop. Their soles are extra cushioned and built to spread the pressure off the joints and on to the muscles instead. Supposedly giving your behind an extra workout when you walk. I don’t think it does much for my behind, but my feet and knees are forever thankful! I wear them at all times and have slippers for indoors.
[fjy2eeq] (score 0, diepte 0) For non-active I really love Birkenstock’s because they are incredibly supportive and the straps are adjustable, making them perfect during periods of heightened inflammation. Also lots of styles so you can avoid straps falling in places that may trigger additional inflammation.

=== THREAD qc1k6x ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2021-10-20  SCORE: 68  REACTIES: 50
TITEL: Does anyone else get foot pain?
POST (source_id=post):
I have been having pain on the tendon at the top of both of my feet and also my ankles for a few months now . It worsens after walking long periods but is even present when I am at home working. Has anyone else experienced this? I am wondering if I may have arthritis as well.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hhdnajk] (score 9, diepte 0) My sister is a massage therapist and pointed out that my arch and inner ankle/calf pain are all connected. The muscles there are constantly tight and locked up, so the nerves are pinching and walking hurts. Doing regular deep tissue massage for this area has really alleviated the pain and now I can work on strengthening those muscles so I don’t end up there again. It’s definitely worth getting treatment, wether you have an injury or deconditioning. 💕
[hhd4bvg] (score 7, diepte 0) Yes .
[hhd93qy] (score 5, diepte 2) Gabapentin... I only take 300mg/day as I found higher doses caused side effects with no added pain relief.
[hhdf8rq] (score 5, diepte 0) I experience this. My ankles and feet are some of my most painful spots
[hhdp8m7] (score 4, diepte 0) Sounds like it could be extensor tendonitis. I learned about it when I had foot pain I attributed to just another fibromyalgia pain to add to the list. Turns out I had plantar fasciitis
[hhd8192] (score 3, diepte 0) Yeah, I get foot pain. My medication has reduced it tremendously, but my left foot still has a constant ache in one spot.

If you are worried it might be arthritis though, you can always talk to your doctor. You just never know I suppose
[hhdi2ny] (score 3, diepte 4) Just like made my head feel fuzzy and loopy, if that makes sense. And given it didn't increase pain relief, I just went back down in dosage.
[hhdibc0] (score 3, diepte 2) I'm hoping it's a lack of potassium thing & have re-started using nu-salt but I do have a [virtual] VA appt this month & I'll tell my Dr about it ty!
[hhdou88] (score 3, diepte 1) My PT showed me how to use silicone cups and a muscle scraping tool to help loosen up my painful/tight muscles and figure out which muscles are causing pain -- it's often the muscle that directly opposes the painful one that's the issue.  


I found that getting a proper ergonomic foot rest for my desk helped a lot with my foot and leg pain, because my feet were constantly hanging down and causing tight calves/weak shin muscles.
[hhdq46x] (score 3, diepte 2) Fantastic! One of my issues is that my arches are a bit high and I was not wearing shoes that support them enough. 😭 It’s amazing to see how the human body works together and how to self care for those things. Your PT sounds amazing!
[hhfmk0x] (score 3, diepte 1) My foot pain was so bad that I thought it was a stress fracture, but it was tendonitis. I wore a boot for a while and stayed off of it, and it did heal up. I think bc of fibro it just hurts so much more.
[hhdr7gb] (score 3, diepte 0) Topicin cream or voltaren gel are the snakes hips for that pain.
[hhdyzox] (score 2, diepte 4) Gabapentin made me want to peel my skin off. That stuff is scary. Caused my bff to have a psychotic break.
[hhenzii] (score 2, diepte 5) Gabas weird. It made me insanely itchy but no hives or allergy symptoms. I too wanted to remove my skin
[hhd9tpb] (score 2, diepte 0) Yes I do.  It gives me nausea.
[hhddjwv] (score 2, diepte 0) I have foot pain on the top of my feet also...and the bottom, and inner ankle of one foot...
[hhdhao1] (score 2, diepte 1 OP) Good to know i am not alone.
[hhdg55l] (score 2, diepte 0) mine cramp so bad I have to use my hands to pull them back into normal shape!
[hhdhe5w] (score 2, diepte 1 OP) My podiatrist has my feet wrapped up in a supportive medical tape atm.
[hhdze6m] (score 2, diepte 1 OP) Thanks for the info!
[hhdq3k8] (score 2, diepte 0) i got shots in my heels, my pcp sent me to a specialist and said i had heel spurs but i do not. the shots numbed my feet though.
[hhdqioy] (score 2, diepte 0) God, yes.  My feet always feel like I've worked a 10 hour shift on them and then someone beat the bottoms with a 2x4.

I can't even wear regular shoes anymore, I can only wear crocs.
[hhdvktu] (score 2, diepte 0) Dealing with this for months. It was so bad went to urgent care. I was given a boot and they told me it’s planter fasciitis. I went to a specialist he said I have small tears on both Achilles’ tendons and not to use the boot. He sent me to physical therapy. The pain is worse on one leg and pain has traveled up my shin. Going back to Dr next week. The back and forth drives me nuts.
[hhdymbx] (score 2, diepte 0) The need for orthotics is common with fibro sufferers, which can greatly effect the feet, knees and/or low back and hips.
[hhe5k71] (score 2, diepte 2) I recommend ALL fibro sufferers start at the feet. I would guess that a TON of fibro gets it start due to the need for orthotics, even cases that appear to be from car accidents etc. When I had fibro I used to think it was mainly from car accidents but I started to think my car accidents would have healed way better or completely if I did not have high arches and thus an improper gait function. Orthotics helped my low back a lot. I would never have healed without them. I will say there are lots of terrible orthotic providers out there so make sure whoever provides them also provides a no questions satisfaction guarantee they will be effective. I don’t provide orthotics at my clinic any more but when I did I always provided that guarantee.
[hhe8axn] (score 2, diepte 0) I have plantar fasciitis that flares up a lot. Not sure if it’s connected to the fibromyalgia or not.
[hheespy] (score 2, diepte 1 OP) How long does it usually last?
[hheb8ea] (score 2, diepte 0) Man this forum make me feel not so alone my foot pain sux so bad
[hheo9hr] (score 2, diepte 0) I have horrendous left foot pain. I have tried orthotics, walking boots, physical therapy, anti-inflammatory and numbing creams, you name it. I walk with trekking poles to keep my weight off of it.
[hheotz7] (score 2, diepte 0) Funny you should say that …lol. 
Mine is a lot worse for feet sitting at work and if I lay down at home my jaw hurts. No rest from the pain. 
When I walk sometimes the top of my foot hurts. My ankles ache some days. I get the odd shooting burning pain in feet. Lots of burning. It’s not horrific pain but just uncomfortable. Sorry to hear you feel the same.
[hhew6uu] (score 2, diepte 0) I do, mostly in my left foot/ankle.

The physio at my GP believes it's due to a sudden and unexplained degeneration of the muscle and or tendon but I have to be seen by biomechanics/orthotics to figure out which it is as the physios at the GP aren't fully equipped to diagnose accurately.
[hhf47p6] (score 2, diepte 0) Yes. Cutting out carbs and sugar and alcohol helps the most. Foot strengthening exercises also help.
[hhg6x07] (score 2, diepte 0) I've torn my peroneas brevis tendon because of my fibro and how fragile it's made my entire body. Because of that my entire right side of my body suffered muscle waste because when I went to the Dr they blew my pain off as nothing and didn't discover the torn tendon for years until I had to have an mri while in the hospital with covid last year. They finally realized their mistake and how bad all the muscles have become from me still going through all my daily exercise and routines, etc. It's definitely made my fibro and pain so much worse. My wife likes to call me Mrs Glass.
[hhgkibu] (score 2, diepte 0) Tendinitis?
[hhgsgqs] (score 2, diepte 0) Yes
[hhd8qya] (score 1, diepte 1 OP) May I ask you which medication?
[hhdclqt] (score 1, diepte 3) What side effects?
[hhdiqig] (score 1, diepte 5) Okay thanks
[hhdhi3i] (score 1, diepte 3 OP) I liked gabapetin a lot but caused some weight gain unfortunately...
[hhdi93k] (score 1, diepte 4) Yeah, I hear a lot of people say that. Oddly, I've lost 30 pounds while on it. I was trying to lose though, so I don't think I lost weight because of the medication.
[hhe0efw] (score 1, diepte 1 OP) My podiatrist said its possible its tendonitis. He has me using orthotics.
[hhe0g56] (score 1, diepte 1 OP) How long did it last?
[hlil632] (score 1, diepte 2) i got these 2-3 years ago and they're just now somewhat wearing off
[hhe057z] (score 1, diepte 1 OP) Thanks. i will look into those!
[hhe08os] (score 1, diepte 1 OP) Interesting. The orthotics seemed to help in the past week with the pain quite a bit.
[hheff11] (score 1, diepte 2) Usually a PF flare up lasts around a month for me on average, and I tend to have about 3-4 flare ups a year at least.
[hhmg0n3] (score 1, diepte 1 OP) Mine are both feet on the top of my foot.
[hhmfx7y] (score 1, diepte 1 OP) Thanks for the advice!
[hhg6f43] (score 1, diepte 0) Very much so
[hk3mvce] (score 1, diepte 0) I definitely recommend replacing the insoles in your shoes. I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my foot pain went away (and back and knee pain too). These are made from cork so they mold to your arch and absorb shock/impact. and obviously way more affordable than custom, and really comfortable.

=== THREAD 1mnaf0k ===
SUBREDDIT: r/nederlands
DATUM: 2025-08-11  SCORE: 0  REACTIES: 50
TITEL: Help mij van mijn zweetvoeten af
POST (source_id=post):
Ik heb last van zweetvoeten. Dermate erg dat het onfris ruikt terwijl ik schoenen aan heb. Als ik dit zelf ruik, kunnen anderen het ook ruiken, en dat wil ik niet. 

Ik heb sprays gebruikt om schoenen te verfrissen, schoenendrogers, schoenen in de zon gezet, schoenen in de vriezer gegooid: niets helpt lang genoeg. Vrijwel meteen na aantrekken krijg ik zweetvoeten en na enkele uren in mijn schoenen wordt het weer onfris. Het liefst draag ik daardoor niet ademende schoenen. Hoewel ik hierin alleen maar meer zweet, blijven de luchtjes tenminste beter in de schoen. Schoenen worden na een tijdje zo vies dat ik ze niet meer draag, terwijl deze nog lang niet versleten zijn. Ik kan niet de enige zijn die hier last van heeft, heeft iemand tips voor me? 

Ik ben een man van 34. Ik was mijn voeten dagelijks met water en zeep. Ik trek sowieso elke dag nieuwe (schone) sokken aan, maar op een werkdag van 8+ uur is tussentijds wisselen niet handig. Ik heb eens een middeltje gebruikt wat zweten tegen zou moeten gaan, maar dat hielp niet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n83erpo] (score 13, diepte 0) Dit spul: www.bol.com/nl/nl/p/pedicare-zalf-100-garantie-tegen-zweetvoeten/9200000066148457

Bron: mijn beide ouders werken met voeten.
[n83gyyb] (score 10, diepte 0) Okee. Van welk materiaal zijn je schoenen gemaakt (zie symbolen op schoen/labels), wat voor sokken draag je (welk materiaal), hoe was je je sokken (>60° om microben te doden) en wat is de oorzaak van mogelijke (overmatige) transpiratie. 

Vaak ontstaat een transpiratiegeur niet door de daadwerkelijke eigenaar zelf, maar door het bevochtigen van in (synthetische) vezels huizende micro-organismen. Schoenen zijn vooral (‘s zomers) een notoire veroorzaker aangezien je voeten warm zijn, vanwege zweet vochtig en zowel sokken als voeten in contact komen met vloeren, vuil en dus allerlei microben. 

Net zoals in bepaalde kledij (bijvoorbeeld oksels zijn berucht) zekere plaatsen warmer en vochtiger worden dan andere, kunnen in (vooral holle, synthetische) vezels dan bacteriën huizen die makkelijk wasjes tot en met 60° overleven. De oksels van shirts stomen met een strijkijzer helpt dan bijvoorbeeld erg goed, of natuurlijk een >90° was draaien.

Huist eenmaal een kolonie in het materiaal van je schoenen, dan kun je deze uiteraard moeilijk op >60° wassen: dat overleven ze niet. Je zou de binnenzijde met een ‘stoomeend’ kunnen ontsmetten, maar helaas is het vaak eenvoudiger en net zo simpel om dan andere schoenen te zoeken. Bacteriën zijn immers ware overlevers. 

Tenslotte kan ik je een wasteiltje en een dagelijks warm voetenbad met zout of [voetenzeep](https://www.pedimed.nl/product/voetbad-osea-500ml/#:~:text=VOETBAD%20O'SEA%20500ml%20werkt,Eveneens%20geschikt%20voor%20diabetici) aanbevelen.
[n83ein7] (score 8, diepte 0) Botox behandeling voor zweetvoeten.
[n83r9wx] (score 8, diepte 2) De expert zegt onzin haha.
[n83i3v4] (score 7, diepte 0) Stoppen met zeep...
[n83ehlc] (score 6, diepte 0) Heb je wel eens heel erg ademende schoenen geprobeerd zoals hardloopschoenen? Duurde bij mij heel lang voordat die begonnen te stinken
[n83yrh6] (score 4, diepte 1 OP) Thanks voor de tip, besteld om te proberen
[n83f63g] (score 4, diepte 0) Lederen schoenen en katoenen sokken, dat is een begin. Anders kun je altijd nog je voeten amputeren en een rolstoel kopen.
[n83w36q] (score 3, diepte 1) Ik moest wel gniffelen om "niet om in te nemen".
[n83g15l] (score 3, diepte 1) Zijn er mensen die niet elke dag schone sokken aandoen dan...?
[n83gtoo] (score 3, diepte 0) Botox behandeling idd. 

Draag je altijd dezelfde schoenen? Het kan helpen om 2-3 paar schoenen te hebben waartussen je rouleert. Zo kunnen de schoenen ook goed luchten en opdrogen tussendoor. Het kan ook zijn dat de geur gewoon teveel in je huidige paar schoenen zit en je deze sowieso zal moeten vervangen.
[n83dzg5] (score 2, diepte 0) Talkpoeder valt nog te proberen
[n83yy77] (score 2, diepte 1 OP) Ik heb van die nikes gehad waarvan alles (behalve zool) bestond uit zo’n mesh, als het waaide kreeg ik daar koude voeten in. Resultaat: vieze luchtjes ontsnappen makkelijker -> nog meer klachten
[n841m4y] (score 2, diepte 2) Heel gek. Heb je dat ook bij je oksels? Misschien zit er een soort bacterie op je voet die de geuren veroorzaakt? Of iets in je sokken?
[n83r4q0] (score 2, diepte 1) Omdat jullie de voeten experts zijn. Ik zag ook wel eens voorbij komen dat mensen een soort sticker op de onderkant van hun voet plakken en daarmee slapen. En dan trekt die allemaal viezigheid uit je voeten. Heeft dat ook iets te maken met transpireren of is dat iets anders en werkt het haha
[n83zkro] (score 2, diepte 1) Hoeveel leveren die foto’s nou op per maand?
[n83zy40] (score 2, diepte 2) Hahahaha
[n83f0uj] (score 2, diepte 0) Pedicure zalf tegen transpirerende voeten
Nieuwe schoenen, want waarschijnlijk zit die geur er inmiddels in. Dan ventilerende variant en minimaal 2 paar zodat je kan afwisselen. Elke dag dezelfde schoenen is niet goed.
Geurvretende zooltjes 
Thuis op blote voeten lopen
Katoenen of wollen sokken
[n83g0mq] (score 2, diepte 0) Heb je last van echt natte voeten of stinken ze voornamelijk heel erg? Voor het een kan je Botox overwegen, voor het andere zou ik even langs de huisarts; kennelijk leven er hardnekkige schimmels en/of bacteriën tussen je tenen.
[n83livt] (score 2, diepte 0) Zijn je sokken en schoenen van 100% natuurlijke materialen? Dus geen mix sokken en leren schoenen met kunststof onderdelen.
[n83qu3l] (score 2, diepte 0) Geen sneakers! Loafers, leren schoenen. Het liefste van hogere qualiteit. Sinds ik geen sneakers meer draag zijn m'n zweetvoeten verdwenen.
[n83z14s] (score 1, diepte 1 OP) Klinkt als iets vrij ingrijpends, maar ik ga het wel overwegen, bedankt voor de tip
[omh7ujb] (score 1, diepte 2) Welke tip?
[omhb5if] (score 1, diepte 3 OP) Dat was een of andere voetenzalf. Mij heeft het niet geholpen in ieder geval. Daarna nog zalf en tabletten via de huisarts gehad, maar nog altijd niks opgeschoten
[n8mf1g8] (score 1, diepte 1) Precies dit. Ik had tot een jaar of 25 geleden flinke zweetvoeten. Ik heb toen dit spul een paar weken gesmeerd en sindsdien heb ik nooit meer zweetvoeten gehad
[n8mf85h] (score 1, diepte 1) Precies dit. Ik had tot een jaar of 20 geleden flinke zweetvoeten. Toen heb ik dit spul een paar weken op mijn voeten gesmeerd en sindsdien heb ik nooit meer last van zweetvoeten gehad. Ik heb geen idee hoe dat kan, maar het is wel zo.
[n9hf6p7] (score 1, diepte 1) Deze post speciaal teruggezocht om te zeggen dat ik dit product ook had besteld om te proberen en het werkt echt fantastisch! Bizar. Heel erg bedankt!
[n83f70n] (score 1, diepte 0) Talkpoeder in je schoenen, dat hielp mij. Ook elke dag schone sokken.
[n83j66h] (score 1, diepte 2) Nee, ik niet althans. Loop veel op mijn blote voeten thus of in schoenen. Of, als ik sokken draag van hele goede kwaliteit, maar dat vinden mijn honden ook, gezien de extra gaten. Hahahahah
[n83ytvj] (score 1, diepte 3) Mijn reactie doelde niet zo zeer dat je elke dag sokken aan moet. Meer als je je sokken gewoon de hele dag gedragen hebt, dan doe je morgen toch schone aan...
[n83g5wo] (score 1, diepte 0) Enigste deftige ding is Nuud. Dit zal je leven veranderen
[n83ot04] (score 1, diepte 1) Mja, die Nuud is toch echt wel puur vergif man.
[n83qqgg] (score 1, diepte 1) *Enige
[n83g7qk] (score 1, diepte 0) Sowieso: andere schoenen waarin geen synthetisch materiaal zit.

En voor nu: je voeten iedere ochtend wassen, iedere dag schone sokken,.je schoenen inspuiten met een ani bacteriële spray tegen geurtjes in je schoenen (dus geen schoen parfum). Ik gebruik deze ook voor mijn motorlaarzen.
[n83gqnw] (score 1, diepte 0) Begin eens met niet wassen van voeten met zeep. En alleen met water. 

Verder, ademende schoenen. Lichte goretex bijvoorbeeld.
[n83hee2] (score 1, diepte 0) Meerdere paren schoenen rouleren en de andere op een droogstandaard hebben staan is aan te raden. En wat voor zeep gebruik je om je voeten te wassen? Gekke tip misschien, maar probeer eens acnezeep met salicylzuur specifiek. Heb je daarnaast wel eens een voet poeder met aluin geprobeerd?
[n83jn1e] (score 1, diepte 0) Ik krijg altijd stinkvoeten in goedkope schoenen.  In leren, buiten- en binnenkant heb ik nergens last van.
[n83ki9l] (score 1, diepte 0) als de geur helemaal in de schoen is gekropen dan zal het elke keer als je ze draagt opnieuw worden geactiveerd. Als niks anders helpt kan je nog HG schimmelreiniger voor de badkamer proberen. Dat is feitelijk een verdunde bleek spray. Haal de binnenzool uit de schoen, spray die in aan beide kanten, spray de schoenen van binnen helemaal in en daarna alles heel goed uitspoelen. Langer dan je denkt dat nodig is, omdat je geen bleek residu in je schoenen en binnenzolen wil laten zitten. Daarna in de volle zon goed laten drogen. 

Door de bleek kan het niet bij alle schoenen, maar als de geur zo heftig is dat je er last van hebt en werkelijk niks anders helpt heb je toch eigenlijk niks meer te verliezen. Deze methode heeft in ieder geval geholpen bij mijn wandelschoenen die zo erg stonken dat in het hele huis een misselijkmakende walm van voetstank hing.
[n88xhg1] (score 1, diepte 1) Idd 100% katoen! Als ik sokkken draagt met iets van polyamide erin, krijg ik ook erg  snel last van zweetvoeten.
[n83r7o2] (score 1, diepte 0) Gebruik wollen sokken!

Je denkt van tevoren dat je meer gaat zweten maar het is juist veel minder doordat het ademt. Ik zou die plastic schoenen daarom ook laten.

Daarnaast is het niet goed om elke dag je voeten met zeep te wassen, maar als ze erg stinken dan snap ik dat je dat graag wil. Het punt is dat je daarmee alle bacteriën van je voeten haalt, en de slechte stinkende bacteriën kunnen veel sneller voortplanten dan de goede bacteriën die ook allemaal dood waren gegaan. Daardoor is er een onbalans ontstaan.
[n83sz33] (score 1, diepte 0) Een kennis van mij had dit ook zo erg, hij heeft botox gehad in zijn voeten en dat hielp heel goed. Moet volgens mij wel herhaald worden en spuiten in de voeten lijkt me geen pretje. Hij vond het het in ieder geval wel waard.
[n83yaq7] (score 1, diepte 0) BAMBOO BASICS SOKKEN. ik zweer hierbij
[n83yp7v] (score 1, diepte 1 OP) Ik heb bamboo sokken, en ik vind ze super fijn zitten, maar heb het idee dat het daarmee alleen maar erger wordt…
[n843gke] (score 1, diepte 0) Barefoot schoenen
[n84afn2] (score 1, diepte 0) Ik zweer bij Transmuteer. 1 van de eerste Google resultatrn hieronder. Af en toe een klein beetje in he schoenen en je klachten zijn weg. 

https://janvanvelden.nl/voetcare-transmuteer
[n84gd1t] (score 1, diepte 0) Ik smeer tegenwoordig zinkzalf en dat werkt best aardig! Ze zweten dan nog wel meer de geur is echt veel minder!!
[n84udj0] (score 1, diepte 0) Week je sokken een uurtje in kristalsoda (zak bij supermarkt, 80 cent of zo) voordat je ze wast op normale temperatuur. Zorg dat ze vrij vlot drogen na het wassen.
[n84vs0z] (score 1, diepte 0) De binnenkant van je schoenen en (uitneembare) zolen insprayen met ethanolspay dat dood schimmels en bacteriën en dan je voeten,ook tussen de tenen, inwrijven met menthol talkpoeder.
[n8510rj] (score 1, diepte 0) Gewoon talkpoeder
[n85510f] (score 1, diepte 0) De zweetvoetenman uit de Rotterdamse UB, ben jij het
[n8axl3z] (score 1, diepte 0) Amputatie vanaf de heup
[n8cmzq4] (score 1, diepte 0) Benckmar geurvreters inlegzooltjes (bol punt com, rood+witte verpakking). Ik zweer al jaren bij die dingen en ze gaan per paar flink lang mee, maanden! Ik bestel ze altijd per 8 verpakkingen en stop ze in al m'n schoenen.
https://www.bol.com/nl/p/benckmar-geurvreters-inlegzooltjes-comfort-enige-echte/9200000005174687?referrer=socialshare_pdp_androidapp
[n8k2kv4] (score 1, diepte 0) Misschien Polarwise proberen? Die hebben ook crème voor hand- en zweetvoeten. Ik heb geen zweetvoeten, maar wel okselzweet dat na een tijdje niet zo lekker ruikt en geen enkele deo hielp. Nu gebruik ik Polarwise altijd voor het slapen gaan en zweet ik daar gewoon 5 dagen niet meer onder, echt een uitkomst. Geen ervaring met de voetencrème dus, maar wie weet is die net zo goed als hun okselspul!
[n8lkqzk] (score 1, diepte 0) En wat voor schoenen draag je, en hoe lang al?
[n8tznlr] (score 1, diepte 0) Hoeveel schoenen heb je? Ik rouleer zelf flink en draag een paar schoenen meestal maar 1x/week en nooit twee dagen achtereen.

Dat scheelt echt in hoe onfris mijn schoenen en voeten zijn.
[n8uplpt] (score 1, diepte 0) Boorzuur schilfers gaan halen bij de apotheek. Enkele dagen in je schoenen doen.
[n83eotu] (score 0, diepte 0) Je moet ook niet aan je schoenen ruiken na 8+ uren werken / lopen in je schoenen
[n8oymiu] (score 0, diepte 0) je bent en mens wees blij dat je tenminste kan lopen
[n8oyqri] (score 0, diepte 1) die zweetvoeten boeit me naar kaas zeker

=== THREAD 1rrdcb6 ===
SUBREDDIT: r/Austria
DATUM: 2026-03-12  SCORE: 206  REACTIES: 50
TITEL: Wer kam auf die Idee Füße als Schlecker zu verkaufen?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o9z39ty] (score 334, diepte 0) ![gif](giphy|zHG0Gm3xfwkO4)
[o9zpn44] (score 125, diepte 0) Sowas gab's früher nicht … 

https://preview.redd.it/6qeawg5mxjog1.png?width=600&format=png&auto=webp&s=05450b944ca56bf33372ee95029542103fef34d7
[o9zpt01] (score 82, diepte 1) ![gif](giphy|26xByFvrI1MQvtlDO|downsized)
[o9yql7b] (score 77, diepte 0) Quintin Tarantino 

Dan Scheider 

Hideo Kojima
[o9zmju1] (score 31, diepte 0) Wow lost childhood memory unlocked. Gibts die noch immer? Das letzte Mal vor 25 Jahren oder so gegessen
[o9zvrfl] (score 31, diepte 0) Ich lass das hier jetzt einfach mal so stehen. (Ja die gibt's wirklich)

https://preview.redd.it/l7znvgom7kog1.jpeg?width=979&format=pjpg&auto=webp&s=ae42ec5993b00b5f07570d7f7b47dae01661fcae
[o9yq9wv] (score 20, diepte 0) Wo Österreich-Bezug?

Und würde kaufen. Ich mag Füße :3
[o9yte3c] (score 18, diepte 0) Daniel Schneider, Kameramann für Events aus L.E. (Langenzersdorf)
[o9zoh8t] (score 17, diepte 0) Fußfetischisten?
[oa06fk1] (score 14, diepte 2) Diesen widerwärtigen Drecksack in der Liste zu erwähnen wäre eine Schande
[o9zpk71] (score 14, diepte 1) Oh ja, hab ich erst mit meiner Tochter gegessen,  sind noch immer geil :D
[oa072lv] (score 13, diepte 3) Eher Zehennägel
[o9zzf01] (score 12, diepte 2) das kinn kann glas schneiden
[o9zu5fk] (score 12, diepte 2) ![gif](giphy|Zd5widi4dgNrxwhxbk|downsized)
[o9zva04] (score 7, diepte 1) Ich-Karlich
[o9zq9ju] (score 7, diepte 1) Die einzig richtige Antwort.
[o9zshbq] (score 7, diepte 0) Ich fand als Kind das Fußeis immer cool. Das spricht glaub ich schon auch Kinder an...
[o9yr0d6] (score 6, diepte 1) die dinger schmecken anders geil
[o9ytj2m] (score 6, diepte 1) Stimmt… dachte es geht um dieses Eis
[oa0v03j] (score 6, diepte 3) und Dan Schneider ist vollkommen okay?
[oa0brf2] (score 6, diepte 2) Plattfuß kam 1981 auf den Markt.
[oa0q34d] (score 5, diepte 1) Omg das war mein Lieblingseis als Kind! Schon ewig nicht mehr daran gedacht!
[oa0f18l] (score 4, diepte 2) Sag mir, dass du GenZ bist ohne zu sagen, dass du GenZ bist.
[oa056vk] (score 4, diepte 1) das eis fand ich immer voll lecker aber den Namen iwann sehr komisch
[o9yqehf] (score 3, diepte 0) Jemand mit Fußfetisch hätte man früher gesagt. Heute wissen wir die person hatte es wahrscheinlich wirklich 🗿
[oa23aq8] (score 3, diepte 2) internetzTscharli

iKoali
[oa0qaez] (score 3, diepte 1) Appreciation Eis für alle Leute die Plattfüße haben Yay 🤩
[oa02uz7] (score 3, diepte 0) ![gif](giphy|J1XRNM2NpzcyC1Eg4m)
[oa0y4lr] (score 2, diepte 4) Nein genauso ein widerwärtiger Pedo
[oa09uh5] (score 2, diepte 1) Crazy Dips kam 1988 auf den Markt. Plattfuß 2015.
[oa0frgb] (score 2, diepte 3) Kommentar des tages 😁
[o9zq3yv] (score 2, diepte 0) Soweit ich mich erinnern kann, gab's Füße auch als Eis in meiner Jugend. War auch allen wurscht.
[oa00b2w] (score 2, diepte 0) eskimo - langese (ka in welchen sub ich gerade bin)
[oa02jat] (score 2, diepte 0) Oder gar als Eis!
[oa1ohkp] (score 2, diepte 0) ![gif](giphy|26xByFvrI1MQvtlDO)
[oa02ngp] (score 1, diepte 1) Epstein vergessen
[oa34y4z] (score 1, diepte 2) Senkfüße haben mittlerweile in reichen Ländern sogar die meisten von jahrzehntelang falschen Schuhen und nur auf Beton gehen…
[oo05d5l] (score 1, diepte 2) Vllt mit anderen sachen kombinieren? Fuss-Pilz-Risotto klingt doch lecker.
[oajpxf0] (score 1, diepte 1) die kamen immer richtig gut und erfrischend im eigenen anus. nostalgie…
[oa35apc] (score 1, diepte 1) Langesersdorf
[oa00imf] (score 1, diepte 0) Hab das nie hinterfragt, aber jetzt, wo du es sagst..
[oa010pr] (score 1, diepte 0) Google mal "ed von schleck" in der Bildersuche...
[oa02ti1] (score 1, diepte 0) Weil das Kinder (Zielgruppe) lustig finden
[oa02uqg] (score 1, diepte 0) Dan Schneider
[oa0n3ye] (score 1, diepte 0) Chupa Chups
[oa0o67k] (score 1, diepte 0) ![gif](giphy|26xByFvrI1MQvtlDO)
[oa0pxaw] (score 1, diepte 0) Gibts diese teile noch? Ich hab iwi wieder bock auf eins
[oa1qegb] (score 1, diepte 0) Quentin Tarantino
[oa2d2z9] (score 1, diepte 0) https://preview.redd.it/ietpeajo6nog1.jpeg?width=750&format=pjpg&auto=webp&s=6009a2e60b1134cd4b2953d092358af3dec222b6
[oa3aytm] (score 1, diepte 0) Nächste Stufe sind dann Leckmuscheln

https://de.wikipedia.org/wiki/Schleckmuschel
[oa63su3] (score 1, diepte 0) Jaja, das war damals in den 80ern. In Österreich hieß der Hersteller Eskimo und das Eis Plattfuß. Auf jedem Staberl war ein Witz zu lesen und der Geschmack war Erdbeere/Vanille.
[oajyuin] (score 1, diepte 0) Chuba chups
[oarcezh] (score 1, diepte 0) Die vermiss ich voll
[oa057w7] (score 0, diepte 1) Pfui. „Fußeis“…  🤢

