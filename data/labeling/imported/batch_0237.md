# Label-batch batch_0237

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
Schrijf het resultaat naar `batch_0237.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1mbn6o3, 17rpcut, 1efqlnq, 1pt7ges).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1mbn6o3 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-07-28  SCORE: 32  REACTIES: 47
TITEL: 🦶 Is there a shoe like this? Or do we need to invent one?
POST (source_id=post):
Hey friends — I’m hypermobile (99.999% hEDS just waiting for genetics appt June 2026!) and looking for a shoe that… as far as I can tell… doesn’t exist?

I was listening to Bendy Bodies because of my hip dysplasia/chronic pain and Dr Chopra 

https://open.spotify.com/episode/0FOxpH9NmmxUh9c6zoyyIQ?si=sdk6buzOTyaljzQzaVNeng

spoke about flat feet and unstable ankles as being two major factors:


Which led to wonder about their shoe suggestions, and how I want something that combines:
	•	Ankle support — like a high-top or brace, ideally lace-up
	•	Cushion + arch support — like a Hoka or orthopedic sneaker
	•	Decent tread — for walking or even light training, not flat like Converse
	•	Lightweight & wearable — not a full hiking boot or clunky orthopedic vibe

I’ve tried everything from basketball shoes (flat and heavy), hiking boots (too stiff), to Hokas (great cushion, but no ankle support). Nothing hits all the marks.

Does anyone know of a shoe like this?

Or… would a shoe like this be helpful for others too? I’m genuinely wondering if there’s a need to design or prototype something here — especially for folks with EDS/POTS/ankle instability who still want to walk, train, or move with a bit more stability and support.

Would love:
	•	Rec’s for anything that fits this combo
	•	Thoughts on whether others would want something like this
	•	Design ideas or deal-breakers

Thanks so much in advance — you all get it. 🙏

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n5nh214] (score 17, diepte 1) Docs are waaaay too heavy for me. 😖😭
[n5ns1fs] (score 16, diepte 1) i think their doctor is making them rule out the other forms of EDS before diagnosing with the hypermobile subtype. some doctors do this (my moms did) while others do not (mine did not)
[n5nh18c] (score 15, diepte 0) https://www.merrell.com/US/en/wrapt-mid-waterproof/50942W.html?dwvar_50942W_color=J008644#cgid=women-footwear-sneakers&prefn1=isOnSale&prefv1=false&prefn2=itemStyle&prefv2=Boots&start=1
[n5nj603] (score 14, diepte 0) I love Vionic. They make casual, dress, and lite athletic styles.  

I also, surprisingly, am obsessed with Crocs Cozzzy sandals. My hips and spine literally settle into their proper position when I slip them on.  I use them as house shoes.
[n5nejd2] (score 13, diepte 0) I like my Doc Martens for ankle support and style. Although they are a bit heavy.
[n5o4sbo] (score 13, diepte 1) This is infuriating as someone who was originally diagnosed as hEDS but ended up with clEDS which has vascular fragility. 


Don’t tell people not to get tests ffs. You don’t know their genetics.
[n5nhez1] (score 11, diepte 1) I have the slip on and got my EDS teenager the high top. Super comfy, I think their soles are perfect because I realize anything with a “bounce” causes double the strain on my joints. These are great (I’m a a fan of many of their shoes)
[n5o9o2j] (score 10, diepte 0) Honestly getting insoles fitted at a running/sports store is a game changer. You just fit whatever shoes you want in the future to the insoles and you're good. An ankle sneaker with minimal  support would be a good place to start, that way your insole doesn't have to sit over built in arch support. Converse actually has some cool platforms that are ankle height with good grip, and if you try them on in store with whatever insoles you get you could absolutely make those work.
[n5nt3g1] (score 8, diepte 0) Altra hiking boots
[n5oaobm] (score 7, diepte 0) Hey! I’m hyper mobile too, and I have had several ankle and foot injuries. For me, ankle and foot exercises are just as important as good shoes. The good thing about most ankle exercises is that you can do them even in bed! The stronger the ankle, the less it will give you trouble. If you are prone to roll your ankle inward or outward I would try to work on the opposite side to try to correct your alignment. 

Then I would recommend visiting a specialized store to get some shoes. In my area, there are several small shops/stores that analyze your foot strike as well as your gate and suggest appropriate footwear to put your body in alignment. These places have an array of footwear and will put you in something that is really best for you. I’ve been going to one for maybe 25yrs now. Personally, some of the brands mentioned above like Converse, Dr Martens, Brooks, Sorell actually have far too little support, padding and are too narrow in the toe box (the footpad by the toes). I have loved Ultra for the wide toe box and plush cushioning. I wish my style had more arch support, and they were more resistant to dirt stains. They are so comfy though, I really love them. I wore Saucony for maybe 10yrs before getting the Ultras. I started having trouble with Saucony after they discontinued the zero drop and had to make the switch. Saucony and Hoka have great arch support, but I just can’t do a big drop (the differential between the heel and toe). My husband loves his Hoka. I’ve never tried them. When I tried the Ultra on I fell in love! I really need a flat shoe and not one made for running to propel someone forward. Those mess up the joints in my foot so much which is why I got the Ultras. I’ve tried boots in various forms, but they destroy wherever the shoe ends on me. I end up bruised around my legs or having raw spots from them tearing up my skin. About 20yrs ago I had many pair of Dr Martens, and I had to always wear my insoles from a podiatrist. If I had the money today, I would go see one again to get another analysis and insoles made. Those insoles have been life changing for me. I wear them to this day despite how old and grubby they are. They can make almost any shoe the shoe I need!!
[n5ny6tl] (score 6, diepte 2 OP) Yes!
[n5o7hiy] (score 4, diepte 2) part of hEDS diagnosis is ruling out the other Types. I'm so glad they found your clEDS for you.
[n5nhwgj] (score 4, diepte 0) Yes! For me it's the Sorel brand - either the Out n About III sneaker or the Out n About IV boot. Both have a slightly elevated heel, good arch support (although I've also added an insole and it's just as comfy). These shoes have completely taken away my hip pain when walking (torn labrums on both sides). You can often find them on their website or A**zon for 50% off.
[n5o4jcn] (score 4, diepte 1) They were good but their quality is dropping. They’re basically releasing knockoffs of their own originals.
[n5o4m7a] (score 3, diepte 1) My docs tear up my ankles no matter how much I pad and protect 😭
[n5pdfwt] (score 3, diepte 3) I have been searching for good shoes for 10 years especially since my knee surgery. I really don’t own a since pair of Merrells that haven’t been good for me. I try to limit myself to 2 a year (I love the sandals and the even the snow boots). But I am very jealous of my son’s pair! I have a lot knee, ankle back issues and I catch myself saying “damn these feel good” when I’m walking in them
[n5nr7gv] (score 3, diepte 0) I like Rykas for sneakers and everyday. I saved up and got Propèt boots for the ankle support. I wear my boots to get in the car to support my ankles, my sneakers get worn out around the house as house shoes.
[n5og6sb] (score 3, diepte 2) I just bought my first pair of Altras (loan peak alpine in green) and am in love. I also have peripheral neuropathy in my feet so when I say I love them, it's even extra serious! First time in years I haven't had a blister within minutes.
[n5o53sm] (score 3, diepte 0) I know you said you don't like basketball shoes but for me a really good pair of these with the insoles replaced have been the absolute winners. I agree many basketball high tops are way too heavy but there's a big difference between brands and lines, Nikes that are mostly fabric rather than leather-based ai my faves, I bought a pair of second hand Kyries for £50 on stock X years ago and have basically lived in them since I have flip flops that weigh more than them and the ankle support is snug on my bony ankles like nothing else I've tried.
[n5ojc1z] (score 3, diepte 1) I second the conversation platforms. The "Run Star Hike" style works so well for me, and fits all the needs of sole support, ankle support, and a wide base with good tread.


I also have a pair of high top vans that provide similar support.


Caterpillar makes shoes too, not just work wear ones.  Some of the options have a very wide base, that it's nearly impossible to roll an ankle. And the footprints look like tractor treads and that very cool.
[n5niyff] (score 2, diepte 1) I second this! I wear the chelsea style ones and they are great for ankle support
[n5nitdl] (score 2, diepte 1) I'm intrigued!!!
[n5nm1jb] (score 2, diepte 0) For summer I have a pair of chunky converse high tops with a removable insole that I put my custom orthotics into. The orthotist I am seeing said that combo is basically the same as the lightweight AFOs we have discussed me eventually having.
[n5od7yt] (score 2, diepte 1) All my shoes are Altras. They’re wonderful.
[n5nv5ag] (score 2, diepte 0) Lace up boots with an arch support insoles?
My mum swears by Fly boots as apparently their sole support is excellent. I'm a big fan of ankle work boots (my faves are CAT brand suede lace ups) as well as my 90s New Rocks and motorbiking boots. Basically, anything that is designed to be durable tends to have good ankle support. Feet change so drastically based on people's individual needs that insoles make sense.
[n5nws2s] (score 2, diepte 0) My "best" shoes are diving shoes. 3mm neoprene with a thin sole. Good for the garden, but they're not up to long marches on concrete.   
If it wouldn't ruin them I'd go everywhere in socks. My feet prefer to do their thing without "stuff" in the way.
[n5nz6tm] (score 2, diepte 0) I wear Asics Cumulus and add an ankle brace when I need extra ankle support. Luckily, my ankles are more stable, its my knees and hips that have no idea where they're supposed to be.
[n5obgw6] (score 2, diepte 0) My current fav - which technically are listed as a hiking boot but are super light weight (compared to other boots) and best daily use for me:


Columbia Women's Discontinued Newton Ridge Plus Waterproof Amped Hiking Boot


My other go-to at the moment - nowhere near as good for ankle support or my hips but are even lighter weight and give that "springy step" feeling:


Under Armour Women's Charged Assert 10 Shoes



I'm not sure there is a perfect answer, as we all have different needs and preferences.. but I do hope you find what you are looking for and what helps you the most!!
[n5odg8s] (score 2, diepte 0) Altra
[n5ok5o4] (score 2, diepte 0) I loved my Wolverine 1000 Mile leather work boots. My cane days went from 3-5/mo to 3-5/yr with those shoes.

They were just plain leather soles to start with, but they're made so that they can be resoled.
[n5r6cax] (score 1, diepte 2) I have a weird thing that happens when they get too worn in. My socks slip on the leather sole and generate heat. (I’ve never heard of anyone else having this problem, so it could really be just me.)
[n5pwsez] (score 1, diepte 1) Agrees. I just ordered a new pair yesterday. I love my docs. I added insoles and they're so comfy.
[n5pyltb] (score 1, diepte 1) same! the breaking-in was brutal but now they're pretty much the only shoe I wear
[n5os341] (score 1, diepte 2) This comment is irrelevant to my point. The first sentence says they’re sure it’s hEDS and waiting for genetic testing. The implication is to confirm with genetics, but it can’t be confirmed with genetics. I wasn’t saying testing is useless or not to get tested for other types, but I guess some people need to be infuriated to be happy.
[n5o7i6p] (score 1, diepte 2) I second checking these out! Just happened across the low-top Wrapt shoes at the store, and ended up ordering the mids from Merrill directly online. They have a very supportive sole, but aren't super heavy like most 'stability' shoes. And I think they're helping my knees feel a bit better.
[n5ob16g] (score 1, diepte 1) I love merrells!!
[n5qgrn7] (score 1, diepte 1) Should it be the mid or could the slip on be supportive enough?
[n5rv24h] (score 1, diepte 2) I have the slip on ones, the soles are nice, almost like a barefoot shoe with support. The higher they are the more ankle support they’ll have
[n5r6mtl] (score 1, diepte 1) Oh no. TIL that hips have labrums too. 😭 

(I’m in shoulder hell ATM, all starting at the labrum. And I’ve subluxed a hip, so… goody.)
[n5o7ed9] (score 1, diepte 0) Depends on your price range/needs/taste I guess. I only have a couple pairs of shoes so they're all pretty spendy but definitely worth it. Allen Edmonds dress boots for my "nice shoes" and Scarpa alpine boots for my "all terrain shoes." Would gladly recommend both altho I know OP doesn't want hiking boots.

 I know a lot of folks on here are women, but imo much of AE's stuff looks very gender neutral and they're so damn comfy (plus you can often find a good sale like these ones when I just looked: https://www.allenedmonds.com/product/mens-higgins-mill-weatherproof-zip-boot-with-lug-sole-3029237/husk-suede-ec4500813 )
[n5ok88r] (score 1, diepte 2) Not the exact ones I have, but example links:
https://www.converse.com/shop/p/custom-run-star-hike-platform-by-you-unisex-high-top-shoe/A03154CFA25_universityred_COC.html


https://www.vans.com/en-us/p/shoes/icons/sk8-hi-5325/sk8-hi-waterproof-insulated-shoe-VN000CVRZA6


https://www.catfootwear.com/US/en/intruder-mid-shoe/50507U.html
[n5ub2rx] (score 1, diepte 1 OP) Sooooo helpful. Totally agree!! Will look into the exercises!!
[n5on5eh] (score 1, diepte 0) I have an uneven arch, my right foot is flat, and my left has a slight arch
[n5ool37] (score 1, diepte 0) Just fyi Hoka makes a few different models in mid and high top
[n5pq6dm] (score 1, diepte 0) I was a free range child of the 80s.
[n5rd09k] (score 1, diepte 0) Try volleyball shoes.
[n5smkal] (score 1, diepte 0) For the cushion + arch support: Aetrex orthotics for flat feet. I put them in my Altra Experience Flows that are a “barefoot” stability shoe and that’s the best I’ve been able to do so far. Would love to find a high top to support my unstable ankles.
[n5sydlw] (score 1, diepte 0) What kind of hiking boot did you try because If you got one that feels too stiff then you got the wrong type for the application you're doing And did you lace it properly for someone with angle hypermobility because if you laced it traditionally, it's going to feel extremely stiff Because your bone moves around more lacing it incorrectly would provide too much pressure 

Typically The heavy boots are only used for people who know they're going to be hiking through extreme conditions and is a common beginner misconception To get heavier boots because you'll think they last longer most people should be using a lighter design. People with mobility issues typically  from my experience being on a bunch of disability hiking support groups actually prefer boots designed for trail runners which would be far more about stability and fixing flat feet And probably more what you're looking for It honestly sounds like you were not wearing the correct type of boot If you think they are chunky and too heavy
[n5u9lwp] (score 1, diepte 0) We aren't a shoe, but we do strap on over most shoes. I *can* say that we provide insane ankle stability! [https://taycobrace.com/products/athleticx-brace](https://taycobrace.com/products/athleticx-brace) If you'd like a promo code, feel free to send us a message. I'm happy to share!
[n5newma] (score -5, diepte 0) Don’t waste time on genetics, unless they’ve come up with a genetic test for hEDS recently.

=== THREAD 17rpcut ===
SUBREDDIT: r/Biohackers
DATUM: 2023-11-09  SCORE: 16  REACTIES: 47
TITEL: Cold hands and feet
POST (source_id=post):
I always have cold hands and feet despite having a normal thyroid. How can I help this? I’m not overweight at all, I lift 4 times a week minimum and I go on 1 hr walks daily.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k8kqt01] (score 13, diepte 0) I know they look crazy but I have one of those steam tent saunas I bought online. I use it almost everyday in the winter and I strongly believe it has helped the circulation in my hands and feet on top of it being very relaxing. Previous years before having it I would be bundled up head to toe and refused to be outside. Now I don’t have to and don’t really feel all that chilly. You only have to be in it 10-15mins each time as well so it’s not a huge time consuming thing to add to your routine. There’s lots of info on YouTube and online about them and the benefits of using a sauna for circulation. I hope this helps!
[k8kvc5w] (score 9, diepte 0) You checked out the possibility of Reynaud’s Syndrome before? Basically vasoconstriction in the hands and feet that gets really bad in cooler temperatures and turns your extremities white and stiff once it kinda “activates” due to temperature. I appear to have it (runs in family, exact same symptoms) and my hands / feet run cold year round.
[k8kif0u] (score 5, diepte 1 OP) Did some blood work. Got my A1C and it was great at 5.1, my cholesterol was literally perfection, no liver damage, tsh was 1.5 and my blood levels were perfect too.
[k8lm2h8] (score 5, diepte 2) Yes, I’ve had low ferritin and perfect everything else
[k8kpt7h] (score 4, diepte 0) Look into a shake plate and think about trying it out. Helps boost circulation and bone strength.
[k8kzsc1] (score 4, diepte 0) Raynauds possibly.
[k8njk9e] (score 3, diepte 2) Yes! I’m glad for you! I recommend them to everyone I know. Living in the Midwest the winters are brutal but having one has made my quality of life so much better. Super great for sore muscles and any body aches as well so there’s benefits far beyond circulation.
[k8kulg0] (score 3, diepte 1 OP) I take Cialis, still doesn’t help :(
[k8kur8g] (score 3, diepte 2) Maybe you have reynauds syndrome? Idk might be worth looking into
[k8lr13f] (score 3, diepte 6) I've never been anemic but I've had IV iron several times for iron deficiency, which I didn't know was a thing. My hemoglobin is always great. I had covid last spring and getting iron after took me from basically bed ridden to feeling better than I have in years. I don't know if it will help with the circulation and sweating at all but I have heard of people not being able to sweat post covid.

Anyway YMMV of course but I thought I would pass this along!
[k8mk136] (score 2, diepte 1) I bought one too! Game changer.
[k8p4wj7] (score 2, diepte 5) Awesome! Thanks for the info!
[k8oxzh5] (score 2, diepte 3) Yup, im training for a half marathon 5 months from now and its helping me a lot!
[k8ktmx8] (score 2, diepte 0) Cialis. Increased blood flow EVERYWHERE
[k8msjrb] (score 2, diepte 2) Same here. Tried Cialis for exact same condition.

Net result was I was walking around with an erection but still cold feet.

I would have preferred a cold penis but stiff feet, but whatever.

Checked all my bloods, nothing wrong.

Am scheduled for a nerve conduction test soon.

What I find strange is that my hands and feet are cold all day, but come 10pm they suddenly warm up.

Also when in a shower the warm water seems to burn my feet.
[kanhd6s] (score 2, diepte 5 OP) I was confident it was a thyroid problem but my ft4 and my ft3 along with tsh came out perfect. My cholesterol is perfect, my A1c is good, my comprehensive blood count tests were perfect. I’m just as stumped as you, I don’t have any heart issues or autoimmune problems so I’m lost. Even did an EKG and that came out great BOTH times. 
If it’s not neuropathic for you then we both might be fucked haha
[kani3ww] (score 2, diepte 7 OP) Yeah I’m stumped I’m 20M, in the best shape of my life and idk what’s going on. My doc has given up COMPLETELY atp and is convinced it’s an anxiety issue, but I stg some days my hands and feet will function greatly but most days they don’t
[k8kzy5z] (score 2, diepte 0) How much water do you drink? If it's excessive, you could consider reducing it some or adding electrolytes to the water you are drinking.
[k8l01ri] (score 2, diepte 1 OP) I drink a little over a gallon a day. Maybe that could be it, I didn’t know water intake can affect body temperature. However I got my sodium potassium balance back in my blood work and they were both in perfect range as well
[k8l18kw] (score 2, diepte 2) Yeah 128 oz of water a day is a lot, especially if you're not adding electrolytes to it. 

Matt Stone is quite controversial, but his 2013 book "Eat for Heat" was a game changer for me. At the very least, you could try adding 1 or 2 packets of LMNT to your intake. But I still think you should experiment with reducing intake somewhat. Matt's rule of thumb is that you should be peeing once every 4 hours during the day (and never during sleep), not every 1-2 hours.
[k8l2nhs] (score 2, diepte 5) Thanks,. Yeah, I mix my own unrefined sea salt and potassium citrate. But I do a much different ratio. That product seems mostly just salt.
[k8l1myp] (score 2, diepte 0) Have you had your ferritin checked?
[k8l5z7v] (score 2, diepte 0) You could try getting a lymphatic drainage massage or any type of massage to get your circulation moving more effectively.
[k8m5ail] (score 2, diepte 0) l citrulline
[k8oni5q] (score 2, diepte 1 OP) It started maybe 2 years ago? And has gotten really noticeable about a yearish ago. I am not underweight and have a decent amount of body fat, and also not anemic.
[k8knnpy] (score 1, diepte 2) Hmm. Well as I’m sure you think too that it still sounds like it’s circulatory in nature which could be a BP thing 🤷🏽‍♂️, I’m sure it’s pretty fixable whatever it is if all your other numbers are looking good
[k8oxoph] (score 1, diepte 3) Any brand recommendations?
[k8p47zk] (score 1, diepte 4) Sorry I’m not sure what brand mine is, I bought it a while ago off of Amazon. If you search for ‘steam tent sauna’ you’ll find quite a few that look just like mine that are shorter with head and arm holes where the arm holes zip up as an option. Some come with a little chair stool to sit on, mine did not but I use a little plastic stool to sit on most often. Other times I like to be fully in it with a towel over the head hole (I like to use this option when I’m congested, great for sinuses). I’ve seen other options that are taller instead of short like mine. They’ve come out with quite a few different types so it just depends on your preference and space I suppose. 

Another tidbit of advice for anyone considering purchasing one, never leave it sit out wet and always wipe it out after use otherwise it can mold which makes it unusable and unsafe. Sometimes the bottom of mine can get wet even though the tent is waterproof but this happens if I leave it to steam for a while before getting in it. After use I always wipe it out and tilt it on its side to ensure the bottom of it dries and turn the fan on in the room. It dries pretty quickly with this method. The tent is also washable in a washing machine so I do this weekly with a tiny bit of unscented free and clear washing liquid, any scented washing liquid will remain in the tent and and combined with the steam it will be unpleasant. Using a tiny bit of liquid also makes sure there’s no soap residue in the tent combining with the steam. Sorry for the wall of info but I hope it helps anyone considering purchasing one.
[k8kr6u8] (score 1, diepte 0) Look through your diet and make sure your are not taking anything that would cause vasoconstriction. You may want to seek a physician(s) if this is a perpetual problem as it may be a health issue. FYI smoking is particularly bad for circulation.
[k8kv373] (score 1, diepte 3 OP) It only started about a year or 2 ago, I don’t even sweat anymore even when I lift.
[k8laxca] (score 1, diepte 4) Have you had covid? What's your ferritin?
[k8ldmbg] (score 1, diepte 5 OP) I have had covid. I didn’t get my ferritin checked but I’m not anemic at all
[k8nyjj3] (score 1, diepte 6) Covid has been shown to damage capillaries in some people.  Did you have it bad at all?
[kanfskn] (score 1, diepte 3 OP) Everything you have described is the EXACT same as mine including the 10PM thing! Did you figure out what it was?
[kanh2ws] (score 1, diepte 4) I just had thorough blood tests on pretty much everything you can imagine. Even did a weird cold plasma test on too of that, and I had to chase up a pathology who did that as it was a rare test.

All blood tests came back normal.

I have since had an Ultra Sound on my legs and feet, and apparently all is good, so it may not be vascular.

Also had an EKG on my heart and blood test for heart markers, and all is fine.

Have one more test to do which is for neuropathy. My specialist is so far stumped and even called a colleague who studies strange medical symptoms for his thoughts.

If its not neuropathic, then they don’t know what to do next.

I have in fact tried neuropathic medicines in the past with zero impact, so would not be surprised if its not even neuropathic.

Have you had any tests done. You wanna connect with me so we can keep each other updated?
[kanhwl5] (score 1, diepte 6) My thyroid was checked too. No issue

No cholesterol, A1c perfect. 

I tried supplementing in the past just in case with Ferritin, Vit D, plus a whole assortment of micro-nutrients. No change. Nada!

I am also not overweight. 

This has been so bad that I even purchased battery-heated socks and gloves. Unfortunately the mild increase in heat does not help me
[k8lokuu] (score 1, diepte 1) Does it even help with blood flow in your feet? JW because I am trying to heal an Achilles tendon injury, which has little blood flow. If Cialis can help get more blood to that then I'm all for it!
[k8l1r9z] (score 1, diepte 3) What is lmnt?
[k8l2d0l] (score 1, diepte 4) One of the most popular electrolyte powder products. 1000 mg sodium, 200 mg potassium, 60 mg magnesium.
[k8l45l1] (score 1, diepte 1 OP) No, but my hemoglobin and my blood was perfect. Can it still be low despite that?
[k8ls9oh] (score 1, diepte 3 OP) Gotcha, I’ll ask for that
[k8nnwa7] (score 1, diepte 3) What were your levels and symptoms?
[k8o8prn] (score 1, diepte 4) Cold hands & feet, brain fog, heart palpitations, lower energy, sometimes heavy head - they weren’t constant or all at the same time but maybe also because I just got used to it? 

My levels were 22 ug/L - in Canada they want a minimum of 40. 

Once I got my Monoferric IV those symptoms all went away….and my levels went up to 134 and I feel more alive if that makes sense lol
[k8l319j] (score 1, diepte 0) Is your breathing shallow? Do you have an anxiety issue?
[k8qvt4b] (score 1, diepte 1) Not him but i think i do
[k8qwo4z] (score 1, diepte 2) When I was in high school I had this issue and I attributed it to shallow breathing due to anxiety. Now when I catch myself in that breathing pattern, I always take a bunch of deep breaths and it seems to help.
[k8la0bb] (score 1, diepte 0) - Check your heart health and get clearance to workout
- Lift heavy weights (start slow/buildup)

- Do you eat red meat?
[k8ltinx] (score 1, diepte 0) You can try switching from cold to hot in the shower a few times. It will cause your veins to dilate/constrict which can help with circulation. Also, if you regularly take hot showers try taking cold ones, or ending on cold if you switch the temp back and forth.
[k8mkrvt] (score 1, diepte 0) Did you have a full thyroid panel done or only TSH?
[k8ond8y] (score 1, diepte 1 OP) Full thyroid panel, here are the results. 

Free t4 1.32ng/dl on a scale of 0.93-1.6
Free t3  3.1pg/ml on a scale of 2.3-5
Total t4 5.7ug/dl on a scale of 4.5-12
Total t3 92 ng/dl on a scale of 71-180
TSH 1.570 uIU/ml on a scale of 0.45-4.5
[k8o3ndf] (score 1, diepte 0) Is it a new symptom for you? Or lifelong.  

Any chance you are underweight? 

Anemia maybe.
[k8r1p4u] (score 1, diepte 0) Lugol’s iodine from Amazon helped cure my cold hands and feet. My thyroid levels are fine except my TSH was 2.7. Should be close to 1 but most labs have a wide reference range which makes ppl think it’s fine to be off. Most of the reference ranges for thyroid is way too loose.
[k8rkwgt] (score 1, diepte 0) Just try Wim Hof method for cold hands and feet. Submerge them in ice cold water for two minutes. After 1 minute you should start experiencing the warmth in them. Do it in the morning and you're good for the rest of the day.
[k8ki65h] (score -2, diepte 0) Could be a number of things like poor circulation or diabetes or something benign as well. Maybe clean up your diet and do more cardio and see if it improves. Or get a blood test and maybe get your heart checked

=== THREAD 1efqlnq ===
SUBREDDIT: r/nederlands
DATUM: 2024-07-30  SCORE: 12  REACTIES: 47
TITEL: Ik kan geen slippers dragen?
POST (source_id=post):
Ik kan hier niks over vinden en niemand weet waar ik het over heb, maar altijd als ik slippers draag dan glijdt m’n hak/de hele achterkant van mijn voet naar het midden toe van de slipper af. Dus na 5 minuten loop ik echt half op de grond dan. Ligt dit aan de vorm van mijn voeten? Wat kan ik hiertegen doen?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lfmup9g] (score 86, diepte 0) Dit is meestal één van de kernsymptomen van AIDS. Ik raad aan je direct te melden bij de lokale paprikaboer.
[lfms92t] (score 61, diepte 0) Slippers met betere pasvorm
[lfmwk6l] (score 45, diepte 0) Slippers zijn overduidelijk jouw Achilleshiel.
[lfmt4vl] (score 17, diepte 0) Geinig, dacht eerder ook dat het aan mij lag. Enkel door krampachtig tenen te krommen leek de slipper aan te blijven.Trappenlopen op die dingen was zowiezo onmogelijk. Dit veranderde toen ik landen ging wonen waar iedereen constant op slippers liep. Heb toen simpelweg een model genomen wat minder leek te glijden, ze moeten namelijk wel goed passen, en na wat langer ermee lopen ging het verder vanzelf. Het is een soort gewenning.
[lfn1lf1] (score 15, diepte 1) Ik hoor dat het nog weleens wil helpen 3 wortels in je kont te doen en dan heel hard PATRICIA PAAY te roepen. De behandelmethode van de paprika over ben ik minder bekend mee.
[lfn31sh] (score 8, diepte 2) Dat is over het algemeen ook effectief. Het probleem is dat de wortels wel eens wat willen losmaken bij mensen en de Rijksoverheid heeft recent toch wat proberen te reguleren op dat gebied. De paprikamethode is wat dat betreft effectiever. Dat gaat als volgt: neem een hele paprika en duw deze vol in je anus (steeltje eerst). Terwijl je dit doet roep je heel hard GERARD JOLING. Een stuk verantwoorder allemaal en effectiever bovendien
[lfmz8ya] (score 8, diepte 0) Dat heb ik ook, maar alleen met slippers die totaal geen goed voetbed hebben. Dus dat zijn slippers waarbij eigenlijk op een soort plankje loopt 😅
[lfn6110] (score 6, diepte 0) Misschien fatsoenlijke slippers kopen.
[lfo0bie] (score 6, diepte 0) Birkenstocks for life!
[lfmw88s] (score 5, diepte 0) Ik heb precies het zelfde. Daarom draag ik foam runners en crocs. Lekker stevig en loopt als geile boter.
[lfn46s5] (score 5, diepte 0) Ik haat slippers.... Ik heb liever gewoon "normale" schoenen met sokken. En als ik op een camping ben ofzo loop ik wel op bloten voeten door het gras (als er geen grint ofzo ligt.) en anders kleine kleine stukjes op slippers maar ik haat ze over het algemeen...
[lfmutm5] (score 4, diepte 0) zelf draag ik altijd slippers met een strap voor de achterkant omdat ik anders te veel mijn voeten aanspan (die van mij glijden ook graag)

zoiets als dit dus [https://lunasandals.com/collections/bestsellers-overall/products/venado-2-0?zCountry=DE](https://lunasandals.com/collections/bestsellers-overall/products/venado-2-0?zCountry=DE)
[lfnmcxo] (score 4, diepte 0) Ze heten ook slippers en niet goed-vast-blijven-zitters
[lfmyiv9] (score 3, diepte 1) Dat is echt iets heeeel anders.
[lfn9wvz] (score 3, diepte 1) LLM antwoord
[lfogdk5] (score 3, diepte 1) Crocs is m'n vriendin ook echt he-le-maal weg van haha. Ik houd het zelf bij heerlijke adidas slippers.
[lfn33yq] (score 3, diepte 0) Ik heb hetzelfde, ik draag buitenshuis gewoon sandalen. Met of zonder sokken.
[lfn494b] (score 3, diepte 1) Toch wel witte sokken? /s
[lfnjmsk] (score 2, diepte 2) Dient wel in de openbare ruimte te gebeuren. Anders heeft het geen effect.
[lfmyri2] (score 2, diepte 0) Heb je dit bij zowel teenslippers als de modellen met een strap over de bovenkant van je voet heen? Teenslippers vind ik zelf sowieso vreselijk ongemakkelijk. Die andere kan ik prima op lopen en zelfs traplopen zonder tenenkrommen
[lfn4zg6] (score 2, diepte 2) Alleen als ik mijn stoute ~~schoenen~~ sandalen aantrek
[lfnavnb] (score 2, diepte 2) Wat is er mis met witte sokken? Zwarte sokken zijn juist raar.
[lfn3k7o] (score 2, diepte 0) Ben je man of vrouw? 

Ik heb als man een hele lage wreef en een smalle voet dus heren slippers passen mij niet. Probeer eens dames slippers, werkt voor mij. 

Gewoon van die adiletten (van die Sjonnie adidas slippers) zitten heel chill of anders misschien Reef? 

Mocht dat niet baten, wellicht zoeken op verstelbare slippers of tailor made?
[lfpsvm6] (score 2, diepte 1) Badslippers zijn exht geweldig voor dat

Je kunt zowel met als zonder sokken als je ff snel wat aan je voeten moet doen en je hebt niets snijden tussen je tenen of tenen aankrampen
[lfnf80r] (score 2, diepte 0) Heb hetzelfde. Oplossing: sandalen of equivalenten.
[lfnolxf] (score 2, diepte 0) Degelijke slippers kopen met een goed voetbed. Op die goedkope dingen loop ik er ook altijd naast (geldt ook voor schoenen).
[lfos982] (score 2, diepte 0) Fitflops, crocs, skechers, oofos, birkenstocks. Zijn slippers met een ergonomisch voetbed, waar je voeten meer in een voorgevormde zool wordt gedrukt. Een wat bredere band over de wreef (liefst verstelbaar) zorgt ervoor dat de slipper stevig blijft zitten en je dus ook niet met grijptenen hoeft te lopen. Van die platte schuimrubberen plankjes met plastic touwtjes over je tenen zijn echt funest voor je voeten.
[lfpsf3q] (score 2, diepte 0) Dat kan inderdaad aan de stand van je voeten liggen, waarschijnlijk doorgezakte voeten/spreidvoeten

Maar slippers staan ook niet bekend om de meest comfortabele of ondersteunend schoeisel
[lfmt9xz] (score 1, diepte 0) Komt het omdat je vochtige voeten hebt?
[lfnolp5] (score 1, diepte 1) Hier nog zo iemand, kan niet op die krengen lopen. “Ja dan moet je een set kopen met zo’n flos tussen je tenen, veeeeel stabieler”…

Er ligt nu dus een set Reef slippers al jaren in de kast omdat het ronduit ruk is en ik ben overgestapt op moccasins in de zomer.
[lfn8g6b] (score 1, diepte 0) heb etzelfde, maar crocs zijn ook wel chill
[lfn9mv5] (score 1, diepte 0) Heb dit bij sommige slippers ook.  

Kan zijn dat je snel zweterige voeten hebt en t glad word. Of dat je misschien je voet scheef zet bij t lopen.   
Bij fatsoenlijke slippers heb ik hier geen last van en kan ik over het algemeen hele dagen op lopen zonder last van wat dan ook.

Voor thuis heb ik Reef slippers en voor buitenhuis heb ik slippere van Sketchers. Lopen erg fijn.
[lfncz8x] (score 1, diepte 0) Misschien slippers met een bandje bij de enkel kopen, dan kan het denk ik niet meer schuiven.
[lfni0w0] (score 1, diepte 0) Ik heb het zelfde probleem.
Dus toen kocht ik crocs. Probleem opgelost.
[lfnmt09] (score 1, diepte 0) Ditch de slippers en draag crocs of sandalen 👍
[lfnqqq5] (score 1, diepte 0) Hier hetzelfde probleem maar dan met een voet, na een aantal meter lopen heb ik het gevoel dat die krengen zo ongeveer haaks onder mijn voet staat. Helft van de voet nog in de slipper andere helft staat er gewoon naast
[lfnrx9o] (score 1, diepte 0) Dat heb ik ook, dan is het voor mij tijd nieuwe slippers te kopen, aangezien ze dan versleten zijn.
[lfnv19b] (score 1, diepte 0) Pobeer Birkenstocks. Die hebben een voorgevormde hiel en zijn wat steviger.
[lfnwz2t] (score 1, diepte 0) Wellicht is een Archies wat voor jou
[lfo2k2s] (score 1, diepte 0) Crocs heeft ook slippers maar dan met een voorgevormd dikker voetbed en Birkenstock ook al geprobeerd?
[lfok9cd] (score 1, diepte 0) Witte sokken, hoog opgetrokken.

Helpt altijd, thank me later
[lfous10] (score 1, diepte 0) Ik heb slippers nooit gesnapt. Al helemaal geen teenslippers. Ze glijden de hele tijd onder je voeten weg, je moet verkrampt lopen om ze aan te houden, je kan niet lekker doorlopen, het bied geen enkele ondersteuning. Geef mij maar lekker sandalen. Kan je nog een sprintje mee trekken als het nodig is.
[lfp1y1o] (score 1, diepte 0) Sandalen?
[lfpf884] (score 1, diepte 0) Teva's in alle soorten en maten zijn top. Was ook een slechte slipperaar tot ik de Olowahu van Teva ontdekte. Dikke aanrader!
[lfrt4v3] (score 1, diepte 0) Met teenslippers heb ik het ook. Bij badslippers geen probleem.
[lfnl9iq] (score 0, diepte 0) Birkenstock slippers kopen
[lfms38n] (score -4, diepte 0) Dan heb je klompvoeten

=== THREAD 1pt7ges ===
SUBREDDIT: r/nederlands
DATUM: 2025-12-22  SCORE: 0  REACTIES: 47
TITEL: Voetfetish - AMA!
POST (source_id=post):
Throwaway account, en bespaar me alle grapjes, die ken ik allang..

Ik (man, 32) heb een voetfetish en het is best interessant waarom dat zo is. Een neurologische verklaring komt van de “somatosensorische homunculus” in de hersenen, dat is een soort kaart in de ‘pariëtale kwab’ waar alle lichaamsdelen vertegenwoordigd zijn op basis van hoe gevoelig ze zijn.

Op die kaart liggen de gebieden voor de voeten direct naast het gebied voor de genitaliën. Neurologen suggereren dat er bij sommige mensen een soort “kruisverbinding” kan ontstaan.

Ik vind het gewoon een ‘normaal’ deel van mijn seksualiteit en schaam me er niet voor. Ik merk soms dat dit soort fetisjen nog best wel taboe zijn en eigenlijk is het helemaal niet nodig, het komt super vaak voor. Dus vraag me gerust alles! 

En ik ben superbenieuwd naar jullie ervaringen. Hebben jullie ook een voetfetish? Of je (bed)partner, of een ex? Hoe ontdekten jullie het, en hoe gaan jullie ermee om? Deel gerust als je wilt!

Groetjes 😊

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nvex18i] (score 14, diepte 0) Hey luister als sekswerker kan ik je vertellen dat een van de tamste fetishes is, en dat je er niet voor hoeft te schamen. Zolang je het maar respectvol houdt.

Ehh dan voor een vraag. Waarom een AMA post?
[nveweyp] (score 5, diepte 1) Hij heeft gewoon geen zin in Untermenschen die hem gaan stalken voor zijn rare fetish.
[nvex800] (score 5, diepte 1 OP) Ik heb ooit een soortgelijke post geplaatst met mijn normale account, maar daar ontving ik naast enkele hele leuke reacties ook enkele gekkie-reacties in mijn DM. Niet zo’n zin in. (post heb ik inmiddels verwijderd)
[nvfogs3] (score 5, diepte 1 OP) De golvende vorm. De bovenkant. Of in combinatie met schoeisel dat ik aantrekkelijk vind.
[nvewoor] (score 4, diepte 0) Ieder zijn fetish.

Ik persoonlijk, nee, voeten doen helemaal niks voor me. Echt 0%  
Maar ik heb zeker mijn fetishes hoor, andere lichaamsdelen.

Waarom?

Ik heb geen flauw idee waarom. Zoiets gebeurd gewoon en ik kan het niet verklaren met een reden.
[nvfbfyc] (score 4, diepte 0) Lol, dit is echt de meest standaard fetish. Dat is net alsof je zegt dat peper en zout te exotisch zijn
[nvezjtg] (score 3, diepte 1) Ik ben eigenlijk wel benieuwd wat écht pittige fetshhes zijn
[nvex0c1] (score 2, diepte 1 OP) Waar het vroeger meer een kink was, begint het met de jaren langzaam steeds meer op een fetisj te lijken. Het lukt nog wel om in de mood te komen zonder, maar wordt beetje bij beetje steeds lastiger. Even aanraken, masseren etc. gebeurt meestal terloops wel even. Laat ik het een soort kink+ noemen..
[nvexmfp] (score 2, diepte 1 OP) Wist ik ‘t maar precies… Die rare kruisverbinding in de hersenen maakt het opwindend. Wat er precies mooi aan is weet ik ook niet (net als bij geslachtsdelen). Mooi verzorgd is wel een enorme +
[nvfqa9k] (score 2, diepte 2) En de vraag welk soort schoeisel je aantrekkelijk vindt heb je elders al beantwoord.  Fijne avond!
[nvf7pvf] (score 2, diepte 1 OP) Echt schamen doe ik me er niet voor, maar het stukje onbegrip dat ik her en der merk doet toch nog wel wat met me. Maar als vrienden vragen of ik een fetisj heb (is wel eens gebeurd), antwoord ik gewoon eerlijk.
[nvig2ce] (score 2, diepte 1 OP) Verschrikkelijk vind ik badslippers(bandslippers), crocs, sommige soorten ouderwetse sandalen (al kunnen sommige sandalen ook juist weer geweldig zijn).
[nvigo8p] (score 2, diepte 1 OP) Overigens is ‘wat voor schoenen ik leuk vind’ nog wel wat breder dan wat ik eerder postte, maar dat zou een hele lap tekst worden haha
[nvim2s1] (score 2, diepte 3 OP) Mocht je geïnteresseerd zijn in de uitgebreide lijst stuur me gerust een bericht..
[nviszyi] (score 2, diepte 1 OP) Dank voor het delen van je ervaring! Leuk!
[nvewclk] (score 1, diepte 0) Is het een fetisj of een kink voor je?
Als in, kan je absoluut niet in de mood komen zonder dat er voeten in het spel komen?
[nvfz5zy] (score 1, diepte 2) Interessant, bedankt voor je open antwoord! Wat vind je daar zelf van, van die ontwikkeling? Ik kan me voorstellen dat er zowel nadelen als voordelen aan zitten.


En wat vind je (als je het kent) van het concept van Spuiten en Slikken 'Jurres Date?"
[nvg0a8l] (score 1, diepte 3 OP) De ontwikkeling is op het ene moment fijner dan op het andere moment. Zeker als je ‘even snel wat wilt’ maar er niet helemaal lekker in raakt omdat je die specifieke prikkel mist.  
Jurre’s Date ken ik zeker! Leuke items, mensen kunnen op een open manier hun verhaal doen zonder op een bepaalde manier weggezet te worden.
[nvewnaz] (score 1, diepte 0) ![gif](giphy|bum2UBz4nR9IxZmWde)
[nvewsut] (score 1, diepte 0) Rare vraag, maar wat is er aantrekkelijk aan voeten?
[nvf78jt] (score 1, diepte 2) Ik wil niet gebanned worden van deze sub, dus mijn DM's staan open(Help?)
[nvph5m3] (score 1, diepte 3) FF ter info; DMs worden door Reddit automatisch gescanned en als er iets in voorkomt wat ze zien als 'verboten' dan gaat een niet-Nederlands persoon er naar kijken, en is de kans enorm groot dat je een ban krijgt.

Ik heb een perm-ban gehad die ik met grote moeite terug heb laten draaien omdat ik via DM zat te klagen over nare shit die iemand anders mij via DM gestuurd had.
[nvexje2] (score 1, diepte 0) Ik ben nieuwsgierig! Bij deze:
* Zijn voeten in schoenen of legging (oid) even sexy als blote voeten?
* Is het zien van voeten al voldoende of moet je ze voelen of anderszins zintuiglijk waarnemen?
* Zijn voeten sexy omdat je dat nou gewoon voelt of heeft het ook te maken met iets van dominantie/onderdanigheid?
[nvey7dc] (score 1, diepte 1 OP) - Bepaalde schoenen dragen wel bij. Maar dan wel vooral bepaalde sandalen of teenslippers die dan dienen als een soort sieraad voor de voet. 
- Zien kan voldoende zijn om enige opwinding te voelen. Anders zintuiglijk waarnemen versterkt dat verder. Beetje hetzelfde als bij geslachtsdelen, borsten etc. 
- Bij mij puur dat laatste, al denk ik dat het bij sommigen wellicht ook met dominantie/onderdanigheid te maken heeft.
[nvey9u7] (score 1, diepte 0) Aangezien zowel mannen als vrouwen voeten hebben, is de aantrekkingskracht bij de één groter dan bij de ander? Maakt het nog uit hoe de voeten eruit zien, hoe groot ze zijn, hoe zacht, hoe stevig, etc?
[nveyl25] (score 1, diepte 1 OP) Ja, ik val voornamelijk op vrouwen en merk dat het dus ook voornamelijk alleen bij vrouwen werkt voor mij. Onverzorgd of lelijk werkt voor mij averechts. Het plaatje moet wel een beetje kloppen..
[nvezkah] (score 1, diepte 0) Maar wat vind je dan opwindend? Tenen? Glimmende laarzen? De golvende vorm van voeten? Iets heel anders?
[nvf14sj] (score 1, diepte 0) Is dit iets om geld mee te verdienen?
[nvf2jst] (score 1, diepte 1 OP) Als je me kunt vertellen hoe heel graag 😂😂😂
[nvf20ng] (score 1, diepte 0) Ik kan het ook echt niet begrijpen. Met alle respect.

- Maar wat zijn jou stoutste dromen dan met voeten?

- En wat geeft jou het ultime bevredigende gevoel ten opzichte van de voeten?
[nvf3tme] (score 1, diepte 1 OP) - M’n stoutste dromen vind ik best heftig om hier out in the open te delen, ook lastig om het dan netjes genoeg te houden… die vraag wil ik best beantwoorden maar dan moet je me even een berichtje sturen. 
- Het aanraken van mijn voeten voelt voor mij hetzelfde als dat andere intieme delen worden aangeraakt. Het aangeraakt worden of aanraken door/van de voeten van een vrouw is daarom ook opwindend. Voeten zijn opwindend voor mij.
[nvf35vf] (score 1, diepte 0) Verhaal is best duidelijk, geen verdere vragen.
[nvf5yhm] (score 1, diepte 0) schone voeten of zweetkakkies?
[nvf7ftk] (score 1, diepte 1 OP) Persoonlijke vraag, maar ik zou overal eerlijk op antwoorden. Liefst schoon of met een licht geurtje, heftige zweetgeur is een no go.
[o1woez0] (score 1, diepte 2) Dat laatste heb ik dan ook geen moeite mee
[nvf76rn] (score 1, diepte 0) Waarom kies je ervoor om in de schaduw te blijven en niet uit je schaduw te stappen? Wat maakt dat je je schaamt voor je fetisj?
[nvfvgaa] (score 1, diepte 0) Ik heb meerdere fetishes. Vrouwen met harige oksels. Extreem harige schaamstreken. Vrouwen die leggings dragen. Ook heel veel perverse fantasieën. Maar voetfetisch heb ik nooit begrepen waarom dat geil kan zijn. Maar goed,ieder zijn ding.
[nvgydze] (score 1, diepte 0) Wat valt voor jou onder aantrekkelijke of mooie voeten?

Ben hier wel benieuwd naar, want ik vind voeten echt nooit mooi. Knap dat je hier open over bent trouwens
[nvhzaf5] (score 1, diepte 1 OP) Het liefst redelijk slank, mooi ‘smooth’ van vorm. Verzorgd, en dingen als een nagellakje zijn heel welkom. En dank! 😊
[nvi0aol] (score 1, diepte 0) Ik heb ook een voet fetish, maar ik geloof niet in de verklaring van die hersengebieden. Voor zover ik heb kunnen achterhalen is dat vooral speculatie en is er vooralsnog geen wetenschappelijke verklaring. Wat de verklaring wel is weet ik niet maar intersseert me ook niet. Ik ben gewoon gek op voeten en ik hoef geen verklaring.
[nvief8f] (score 1, diepte 0) Ik zag je antwoord op welke schoenen je leuk vindt. Maar wat voor schoenen zijn in jouw mening verschrikkelijk?
[nvil1pf] (score 1, diepte 2) Snap ik 🤣 maar wel goed dat je hier open over kan zijn.
[nviiyzp] (score 1, diepte 0) Ik ben pas 1x een stel voeten tegen gekomen waarvan ik dacht:

WOW, wat een schattige voetjes. Het was een Aziatische dame met maatje 36 en donkerrode nagellak. 

Gelukkig stond ze er open voor om er eens mee te dollen. 

Het voelde voor mij meer als: "Check" heb ik dat ook weer eens uitgeprobeerd / gedaan en niet als een "Let's do that again".
[nvimwo5] (score 1, diepte 0) Ziek. Nee dank je
[nvlfcb6] (score 1, diepte 0) heb je ooit al eens een footjob ontvangen?
[nvljhbb] (score 1, diepte 1 OP) Zeker! Heerlijk. Wel al een tijd geleden inmiddels helaas
[nvlxdff] (score 1, diepte 1 OP) Prima als iemand zich daar fijn bij voelt.. ik zelf doe het nooit. En prefereer ook wel de sokken uit tijdens de daad. Maar slapen met sokken is prima als de ander zij daar comfy bij voelt
[o1wnwr5] (score 1, diepte 0) Ik heb het ook maar bij mij is het vooral kink, ik kan genieten van seks zonder daar voeten nodig te hebben
[nvew7o0] (score 0, diepte 0) Je schaamt je er niet voor maar post dit wel met een throwaway account
[nvlvu8n] (score 0, diepte 0) Wat vind je van slapen met sokken in bed?

