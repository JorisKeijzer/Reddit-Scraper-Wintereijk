# Label-batch batch_0367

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
Schrijf het resultaat naar `batch_0367.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1k3oy34, 1w82grs, 1lluj44, uw9srx).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1k3oy34 ===
SUBREDDIT: r/diabetes_t2
DATUM: 2025-04-20  SCORE: 38  REACTIES: 34
TITEL: Do diabetics generally lose all sensation in their feet/legs before they get an amputation?
POST (source_id=post):
I read about diabetics losing all sensation in their feet, and when an infection set in they didn't feel a thing, even though they would have been in a lot of pain if they felt the infection.

The infection can then spread, thus requiring an amputation. Is that how it works?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mo3wqwc] (score 43, diepte 0) I think your description mixes up cause and effect a bit. Fundamentally, the complications of uncontrolled diabetes come from having too much glucose in the bloodstream. One major thing that happens is that the blood cells can no longer get into all the blood vessels that supply oxygen to the cells (the glucose attaches to red blood cells and makes them too big to fit in capillaries).

Once cells stop receiving oxygen, they die, and that’s the problem. If it’s a nerve cell that dies, feeling can be altered or lost, but that’s not required to need an amputation. Nor is an infection. If enough regular cells in a foot die, gangrene can occur and require an amputation. What you describe is one way a diabetic with uncontrolled blood sugar might lose a foot, it’s not the only way.
[mo3r3kd] (score 32, diepte 0) that's how it usually work if you are diabetics and DO NOT CONTROL IT...

also, some unfortunate people have low personal hygiene and do not take care of their body.

They wil wear dirty socks/shoes or go shoeless not wash or check their feet 

that's the reason doctors tell you to take care of your feet.
[mo3wipi] (score 25, diepte 1) Diabetes can often go hand in hand with obesity and those people don't always have easy access to inspect their own feet. There are likely people out there who can't feel or see injuries to their toes.
[mo4chgp] (score 23, diepte 2) Im not overweight.    Took care of my feet.   Had constant infections.  What was weird was that I never had 1 issue with my left foot.  2 years after cutting off my right I started getting the same issues in my left.
[mo4bu3r] (score 23, diepte 0) I have had neuropathy for several years, since maybe 2014. In 2021 I was diagnosed diabetic and due to a case of severe sepsis nearly died. I worked hard on my habits to improve my health and better manage my diabetes. In part that is because I spent months in rehab healing after surgery to remove septic wounds and while there I met a few others dealing with the results of diabetes.

You need to understand that diabetes does is destroy the finest blood vessels in our bodies. The father the tissue is from the heart the more it is affected. The nerves aren't fed and they die but also damage is done to the myelin sheath which leads to pain and the numbness. I feel like I am walking on thick silicon rubber pads and I feel random burning, streaks of pain. What I saw in the recovery center were people who had lost parts of their feet up to a whole leg due to diabetes. In many cases there people had a poor attitude about diabetes and that contributed greatly to their misfortune. For example, I had a room mate who had an ankle injury and the wound wouldn't heal. It was bad enough that he had to be hospitalized, but that didn't change his habits. Even with a wound that had been open and threatening to kill him for 8 months.  He had people bringing him fast food... Big Mac, gallon of coke, and fruit pies... between meals. When they come to test his sugar... guess what... it would be like 240 and he would bitch about having to take big doses of insulin. That was nearly 4 years ago and sometimes I wonder how much leg that guy still has. The lesson I took away, diabetes is deadly serious. 

So I do watch my feet and rarely are they not in a nice pair of socks, they get washed daily, and I use a urea lotion to keep the skin soft and limit calluses. I don't wear flip-flops much but find beach slipper meet the need for protection and comfort.

It's not that we don't feel the infection, it's that our circulation is not good enough to support immune response.
[mo47lq6] (score 14, diepte 1) A) no you didn't.
B) this doesn't answer OP's question.
[mo4cbct] (score 13, diepte 0) Poor circulation making wounds unable to heal, along with loss of feeling from damaged nerves, and an impaired immune system making it hard to fight infected wounds in *uncontrolled* diabetics, yes.
[mo4ydkh] (score 11, diepte 3) Sorry to hear that. As an also not overweight and active T2, that shit scares me. Diabetes runs in my family and my grandfather had both legs amputated and lost his sight, so I've grown up with the reality of just how unforgiving it can be.
[mo54t5k] (score 9, diepte 0) Mom still had sensation, she felt every bit of it. A shoe rubbed a tiny sore on the top of her foot which was treated immediately. A year later they tried a skin graft, and 2 years later they took her leg off just below then knee. He sugar was decently controlled. Sometimes it just goes that way.
[mo4laot] (score 8, diepte 0) No. That's not exactly how it works. They can have sensation but need an amputation because of poor blood glucose control. It's not a straight line where you lose sensation then a wound then amputation. There are a thousand different scenarios that can result in amputations for diabetics
[mo77b11] (score 5, diepte 1) I really needed to hear this. I don’t have enough information about the possible worst case scenarios with diabetes.
[mo6il7w] (score 4, diepte 4) How controlled are your blood sugars?
[mo4ac47] (score 4, diepte 1) Ok Scarlett O'Hara
[mo6875r] (score 4, diepte 0) I work in Vascular Surgery and see tons of amps..try to get your diabetes under control and you should be fine. Sometime unfortunately because of poor circulation it just happens. Don't freak yourself out lifestyle change and staying on your meds will really really help!
[mo7x74a] (score 3, diepte 5) Better now. I was diagnosed 6 months ago and since then I've made major changes to my diet, which I will keep up for life.

mmol/L is now consistently below 7 (closer to 6) and my last blood test had my hbA1c down to 42, which is pre-diabetic levels (it was in the 90s when first diagnosed).
[mo7v8qr] (score 3, diepte 2) Eyes are another place where fine blood vessels are importantly, so another ‘worst case’ of unmanaged diabetes is blindness.
[mo7v4cc] (score 3, diepte 2) About 3x for T1 compared with T2. Most amputations are toe amputations.

https://pmc.ncbi.nlm.nih.gov/articles/PMC7318669/
[mo4flr1] (score 3, diepte 0) I always thought there was a circulation issue that caused sores to not heal and necrotic tissues. Then amputation to where the circulation is good. I’ve had neuropathy in my left foot for years and the diabetes doc checked it a year ago and said circulation is ok still; so I gathered it’s nerve damage and not circulation that causes that neuropathy. May not be that way in everyone though. And I could be wrong.
[mo821yd] (score 3, diepte 2) Yes. But the higher your blood sugar, the higher the chance of permanent damage. That goes for all is the diabetes complications.
[mo709dr] (score 3, diepte 0) Get a good good massage like professional ones from Costco! It helps with circulation and sore feet. Overall important to have at home for the fam
[mogww65] (score 3, diepte 0) My friend was diabetic for years, at work she stubbed her toe. It got infected, turned into gangrene and had to be amputated less than a year later she stubbed the other toe and the same thing happen before that she had the tingling in both legs.
[mo7qvyp] (score 2, diepte 3) Is your diabetes controlled? In the pre diabetes or non diabetes range? Ate you type 2?
[mp063oo] (score 2, diepte 2) I’m pretty sure that’s part of what can happen to kidneys too
[mo45voi] (score 2, diepte 1) 🙃🙃🙃
[mo4fhrk] (score 2, diepte 1) WHAT?!?!
[mo7fomq] (score 2, diepte 1) Be good: We aim to make /r/diabetes_t2 a friendly place, so treat your fellow humans with respect. Specifically: no verbal attacks, no hate speech, and no trolling.
[mo7qksk] (score 2, diepte 1) How often does that happen for T2 as opposed to T1?
[mo7rjhu] (score 2, diepte 1) R u saying, there’s a small chance that even well controlled or pre diabetes can lose limbs due to diabetes?
[mo9j6gi] (score 2, diepte 0) Well that happens if your blood sugar is out of control and you don't take care of your feet.


You always check your feet for cuts etc. And try not to walk around barefoot if you get neuropathy.
[moaocvt] (score 2, diepte 0) That is how it works for those who are unwilling to change. Diabetes (high BG) means the slow destruction of the body. Stopping carbohydrates will stop the progression. It is simple. However, the choice to follow through with a serious life change is too daunting for many.
[mo8gfqj] (score 1, diepte 6) Great.

yes, the changes may feel drastic at first but they become your new norm and there's nothing like feeling "healthy" again
[mocgldm] (score 1, diepte 4) Type 2.   Stayed in range for 84% the last 2 weeks.
[p71i4x1] (score 1, diepte 1) Oh wow didn’t know this. Yikes
[mo9jsl8] (score 1, diepte 0) Does anyone know if a Tens unit will  help with circulation?
[mom1prn] (score 1, diepte 1) According to Google yes the TENS unit improves circulation that’s a good extra option!
[mocqt97] (score 1, diepte 0) It is not as bad as you make it sound. Manage your diabetes well and you should be fine
[mogx3kw] (score 1, diepte 0) Just today, I was researching John Hopkins, I searched parasite that causes diabetes. You guys would be shocked what parasites do to us.
[mo3qgp0] (score -9, diepte 0) Ask your Dr.
[mo3x53k] (score -23, diepte 0) I went to a hospital where doctors where doing amputations, most patients were awake during the procedure (no anesthesia)

=== THREAD 1w82grs ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2026-09-05  SCORE: 13  REACTIES: 34
TITEL: In search of the perfect shoe...
POST (source_id=post):
...for vacation!

This is a tough one.  Most anything on my feet - socks, slippers, etc. - hurts after a while. I mostly wear Uggs clogs or bathroom slippers for a sandal, but even after a few hours my feet start to feel like they're choking and my legs start to cramp up. 

Me and my gf will be going on vacation in a few weeks to a city so there will be presumably a bit more walking than i'm used to. And just my luck, walking is also the thing that tires me out more than anything.

So, we've got me a portable stool and some very comfy clothes but now the real challenge is shoes - i need something that is supportive enough to walk in but also i guess, makes the least amount of contact with my skin.

I've searched through the sub and found a lot of sneaker recs but honestly sneakers tend to hurt me the most. 

Anybody have any ideas? Me and my feet will be forever grateful! 

  
Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p800pqq] (score 11, diepte 0) I would suggest an Ugg sandal or Birkenstock. I wear Birkenstocks constantly, breaking them in is tricky but while something with a more plush bottom might feel good initially, I pay the price later.

You might do well to go to more a footwear/podiatrist place and get fitted for proper make of sneakers etc.
[p800kw0] (score 10, diepte 0) Sketchers!

The different models differ a lot.
But I personally LOVE the ones that are súper lightweight (also the soles) and with a top part that is made from elastic fabric and fits almost like a sock and they have a memory foam inner sole to relieve pressure (you can also get inlays for that if they lack it).
My shoes have laces but they are mostly for show, so I can just slip them on leaving them tied.
(I don't have the slip in model with the special heel, those are perfecr for people that have more difficulty putting shoes on.)

There are quite stylish models available these days.
I'm telling you, I can not live without these shoes.
[p7zbpwu] (score 9, diepte 0) The allodynia struggle is real, trying to find something that doesn't feel like a vice grip after 20 minutes is a nightmare.
[p7zd7xg] (score 7, diepte 0) Crocs!! Depending on where you go you've got sports mode & the normal one. The only trainers I can wear are sketchers. Takes forever everytime I need to repurchase but it's worth it. I can't wear flip flops anymore. Sliders are uncomfortable. Flats/sandals are not an option for me. The only other shoes i wear are my chelsea boots (has an insole & that helped with my fibro pain - it helped change my gait & weight distribution on my feet which reduced the shocks shooting down my leg while walking so i wear these esp on long walks) or for the rare occasions, the comfiest pair of block heels with an additional heel support inside . I don't own anything else.
[p80k212] (score 5, diepte 1) Yup. I have several pairs of sketchers, including the slip in model, which is my daily driver. They’re indestructible and comfy. 

I’ve worn them throughout Europe (Italy, France, Switzerland, UK). I can walk 12 km per day in them, and also run through airports when needed. 

They’re simply black shoes with white soles. So you can wear them almost anywhere. Yes, you’ll look like a tourist, but so what - you won’t be miserable. Costco usually carries them for about $40.
[p819tb4] (score 5, diepte 1) Skechers are definitely the way to go! I only own a couple of pairs unfortunately but I will I could find more to fit me because they would be all I'd wear! They're so comfortable and zi adore them.

Also (I'm not sure where you are so I'm not sure if you'll get them) Clarks do a line called Cloud Steppers and i have found these to be wonderfully comfortable. They do both sandals and trainers and they're so good. I also suffer from really painful feet and these last the longest before my feet start hurting.
[p81pcmk] (score 5, diepte 0) Have had fibromyalgia for 30+ years.  Can’t stand for long but my go to besides New balance or ASICS are Dansko clogs.  They don’t grip around the ankle or heel.  The insides are hard, not cushy but I promise they work for me.
[p80549u] (score 3, diepte 0) Tevas and Chocos have the best arch support to the point that some more able bodies people even hike in these.  I get more full body pain when I dont have  any arch support. Although technically sandles, these fall into a very different category than traditional sandles/flats/flip-flops. 

Pavement walking sneakers are cushioned and supportive. I like Brooks. Look for sneakers that are specifically designed for this use

Lightweight midrise hiking boots support your ankle which supports your knee - hip - back.
[p805ozw] (score 3, diepte 0) I really struggle with this too. I often end up wearing mostly Crocs - very unglamorous I know. I have one pair of Ecco sandals I've had for years that I can tolerate on holidays if it's warm enough out. Yesterday I bought a pair of Brooks GTS 25 that might be ok. They were the only one of any sports shoes I tried on that didn't pinch somewhere. I had to get wide fitting and larger than my shoe size though. 

I have oodles of pairs of shoes and boots that seemed ok in the shop but became intolerable after I got them home. 🤬
[p809ytz] (score 3, diepte 0) I’m about to go home after 21 days in Scotland. My Vionic Rejuvenate sandals were amazing. I always pack a few different pairs of shoes to fit different conditions. (Even when I’m at home and going to work every day, I need to rotate my shoes because after a couple of days even my most comfortable ones start to bother my feet.) I wore my rejuvenates the most. They were great on cobblestones and lots of walking days. I bought a pair a few years ago and they’re my ‘house shoes’. When Vionic brought them back this year, I ordered 2 pairs so that I’ll have them for twice as long! I also wore my Vionic walking shoes (runner like) a lot and found them excellent.
[p80a3e4] (score 3, diepte 0) Allodynia makes this brutal. When even a sock feels like too much, "supportive but barely touching" is a real needle to thread. What tends to help most is a soft knit or seamless upper with a roomy toe box, so nothing presses across the top of your foot. And a lot of that "choking" feeling is lace tension cinching down. If you land in anything laced, elastic no-tie laces (full disclosure, our thing, but any brand works) let it sit at a gentle even tension all day instead of a tight knot. Smart call on the portable stool. Hope the trip's a good one.
[p80l5ts] (score 3, diepte 0) Honestly a pair of Nike slide sandals I got a decade ago are the most comfortable shoes I own. I know people suggest tennis shoes for walking, idk about you but my toes need to breathe. My feet get inflamed, red, and painful when I wear closed toe shoes for too long. Do your feet do this too with closed toe shoes? If so I’d recommend finding a comfortable flip-flop/slide/sandal 

I hope the rest of your vacation is fun!
[p80ytvn] (score 3, diepte 0) I bought a wonderful pair of knee high boots in Doc Martens about ten years ago. Unlike their usual models they were really soft and light weight and have a full zip up the side and are loose fitting. Every year I go back in to see if they are in back but see if that model is repeated but no joy. I got them resoled but after 10 years of wearing throughout the winter for walking the dogs they are pretty battered.
[p81pjaf] (score 3, diepte 0 OP) Thanks everyone so much for all your suggestions! i’m excited to try these! 

And for your kind comments! It’s so comforting to read how many of us deal with the same nonsense - thanks my fellow fibro warriors 💜
[p81x9o9] (score 3, diepte 0) Orthofeet is amazing, especially if you have wide feef. 

If you are going somewhere that is warm enough for sandals check out [these. ](https://www.orthofeet.com/products/chloe-tan?currency=USD&country=US&variant=40856904007751&stkn=e27b4697b002&hpt_source=google&hpt_network=g&hpt_campaign_id=21700083297&hpt_adgroup_id=168335752238&hpt_ad_id=713795590745&gad_source=1&gad_campaignid=21700083297&gbraid=0AAAAADhLgA6mjqyq3DKw0bdBcQHdwiEHL&gclid=Cj0KCQjw--7UBhCpARIsAGJBptgYLGRNv5E4Yt5EfZzmoahsPbzB43mctr5P9zsJLHVTyEFyeXfFe10aAr3fEALw_wcB) I bought a pair last summer. I wear them everywhere and they are unbelievably comfortable. There is an insert piece you can put under the insole for more arch support. 

I know you said no sneakers, so skip [these](https://www.orthofeet.com/products/wander-hands-free-white) if you want. However, they are the most comfortable sneakers I've ever had. They are also from orthofeet.
[p806mli] (score 2, diepte 1) I couldn't break in Birkenstocks. Love the look but the insole is torture. Uggs are too heavy. I saw a pair of suede Crocs yesterday and got excited but they turned out to have a ridge on the insole across the base of the toes that was very uncomfortable, unlike the classic Crocs.
[p80ljqy] (score 2, diepte 2) Yeah, same here regarding Birkenstocks. 

I wore them for years in my 20’s, but now, 20 years later they feel clunky and require more effort to break in. 

I’ve heard the brand was bought up by someone else, and now the shoes are not so high quality. 

Plus it seems the footbed has effectively been copied by other less expensive brands, so it’s possible to get a decent pair of knock offs for about $25.
[p80xojd] (score 2, diepte 3) Dunnes Stores did a great knock off version recently but only in men's sizes.
[p82go5g] (score 2, diepte 1) I use to wear Dansko clogs when I was working in the hospital for 12 hour nursing shifts.  That and compression socks.  My fibro was in the beginning stages then though, so I had mostly leg pain which this did help with.  Unfortunately as it worsened and after COVID I had to quit.
[p81t61b] (score 2, diepte 1) I started wearing Jackshibo shoes from Amazon. Very wide. My orthotics glide in easily. Affordable enough to try!
[p81tt99] (score 2, diepte 1) Hokas might also be worth a go! They’re the best I’ve found these days for walking comfort and sensory concerns. Hope you find the perfect ones and have fun!!
[p81uwfe] (score 2, diepte 0) Alegria shoes, specifically the Kayla or Kelli styles. They're expensive but the only shoes that don't hurt my feet. I try to buy them when they're on sale
[p8207i5] (score 2, diepte 0) Crocs.   
Once you get over how ugly they are, and you pop your feet into their spacious massagey interior, you will forget all life’s problems.   
Okay that’s a wee bitty of a lie, but I promise they are sooooo good for achey fibro feet
[p829ppi] (score 2, diepte 0) Hi, Archies flip flops were a game changer for me this summer. My feet used to hurt so bad and now they don’t. You can read all about them on their website, but I got my on Amazon.
[p82h72t] (score 2, diepte 0) I’m a woman. I wear men’s wide width Hey Dudes. I remove the insoles and put in aftermarket insoles by Spenco (they cost as much as the shoes but they make some really supportive options. During the summer i use FlatSocks instead of the standard merino wool socks I use during the winter. I love that this combo is super light and supportive.
[p82lmxm] (score 2, diepte 0) I only wear Birkenstocks. They’re the only shoe that works with my body.
[p82lzox] (score 2, diepte 0) cloud slides, if a slide is ok - there's a million brands and they vary a lot, so if you can i'd suggest ordering a few different pairs and returning the ones you don't like. i live in these at home 

palladium pallacruise sandals are EXCELLENT for something that looks more put together and has straps for walking. super squishy eva sole. the straps have padding so they don't chafe. these are my holy grail sandals, they are so so comfy.
[p82oi6c] (score 2, diepte 0) The only shoes I can wear for any length of time are Brooks, specifically the Glycerine model. They are very lightweight and have a knitted upper so they don't get too hot. Good luck.
[p82qflu] (score 2, diepte 0) Hey Dude! I did days in London doing 12k steps with no issues.
[p82wbhw] (score 2, diepte 0) I like my Hokas, they’re a tennis shoe but they feel roomy and comfortable, especially in my wide size. I also have some loafer Bobs that are comfortable I’d recommend
[p82xtmk] (score 2, diepte 0) I have two pairs that I like and work well for me.  I wear black crocs or a gray pair of HobbieBear  barefoot shoes. The HobbieBear have a wide toe box so my tootsies don't feel crushed.
[p83dr2t] (score 2, diepte 0) Skechers and Danskos are my go-tos, especially when I’m going to be doing a lot of walking. They both make very comfortable sandals so it’s not too much on your feet. I think I have collected at least 10 pairs of different types of danskos over the years, including the traditional clogs, mule clogs, sandals, boots, sneakers, etc. They are one of the only brands I have found to have consistent quality and sizing.
[p7zckfi] (score 1, diepte 1 OP) Ugh, thissssss!
[p88l2ar] (score 1, diepte 0) Ever since switching to orthopedic specific walking shoes it’s much more comfortable for me, but I don’t do a ton of walking in the first place.

=== THREAD 1lluj44 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-06-27  SCORE: 36  REACTIES: 34
TITEL: AITAH for crashing out over a pair of shoes?
POST (source_id=post):
I decided to post here instead of the AITAH sub, since folks here are likely to understand what my body’s going through better. I can move it if I need to.

Basically, my lower body is made of gravel, and that gravel walks funny. I overpronate, which causes problems with my knees, my hips, my back, etc, and I also need extra ankle support to prevent problems there. My feet are also shaped weird - everyone calls them huge, but really they’re just long and skinny with very long toes.

Because of all this, I’ve always struggled to find shoes that feel good for my body. Everyone in my life hates taking me shoe shopping because of how picky I am, and we usually hit eight stores before I find something that feels sort of comfortable. Usually, that comfortability doesn’t last as I wear them more and discover the sole is too soft, the shoe too wide, etc. However, in fall I hit the jackpot trying Converse with a pair of orthotic insoles recommended by my former running coach. I’d never tried Converse since everyone says they’re bad for your feet, but these were perfect, and I’d never been so pain-free while walking before. So we got two pairs, one for everyday to wear with orthotics, one to wear in the gym without orthotics.

Fast forward the school year. The shoes are actually amazing and I wear them everyday. I took them out to clean them a week or so ago and discovered that I’d worn straight through my insoles and worn a hole through the bottom of both shoes. There were also holes through the canvas. I was annoyed, but I tried putting my orthotics into my gym Converse (despite them also being in not-great condition) and found that since they were broken in for my feet alone, they wouldn’t fit my orthotics without forming a big lump in the centre.

I told my dad about it on the phone, and he said I needed new shoes. Of course I did. New orthotics too. When my biological mother (50f), who we’ll call L here - she is also a certified Zebra - came back from her weekend trip, she outright refused to buy me new shoes saying I had several pairs of “brand new” running shoes that were five times better than Converse for my body. I tried to explain reasonably that those shoes are bad for me for their various reasons; not enough support, too soft, creates shin splints, etc. She refused to agree because she’d read that Converse were bad, and she didn’t believe that my individual needs could vary from whatever some chiropractor online said. My older sister (25f) agreed with her.

The situation got progressively worse. I’ve been wearing my gym Converse for about two weeks now, constantly telling L that I’m in pain and need new shoes + orthotics, especially since she’s been refusing to take me into physio or chiro for several months. She tells me she’ll get me new orthotics, but not shoes. Again, I try to explain that my orthotics don’t work with me gym Converse, but then she just tells me to wear them with my old Asics because “we spend too much money on you, if you want shoes you have to earn them”. Now, just to be clear, it’s not a money problem. She never spends money on me. She gets mad when I ask for basic things like shampoo, a new bra, and so on, while spending actually thousands of dollars on my brother’s (14m) bike gear. She pulled me out of physio and several sports to save money, but she dumps the money on him like it’s nothing. And my family also has a really good income so we’ve never struggled for money before and definitely have enough for shoes.

As the situation gets more difficult, and my pain increases, I get more and more angry at L. I can’t buy myself shoes because I’m not allowed to have money, and she still refuses. She also still hasn’t bought orthotics. The other day we got in an argument about it where I ended up screaming at her, calling her an abuser, saying that she’s just forcing me to be in pain out of spite. She just keeps saying that if I want shoes, I have to earn them, and that just makes me more and more angry. She also recorded the entire exchange on her phone, despite me repeatedly telling her to put the camera down because I was wearing pretty skimpy pajamas- she said if I didn’t want to be recorded I could get out of her house. I in turn told her that one day, when I reported her to FACS, I’d  make sure to include this. If anyone should understand, I yelled, it should be her since she has EDS too.

AITAH for crashing out like that?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n02fnog] (score 43, diepte 0) NTA. I’m sorry you’re going through this. You’re smart for seeking outside opinions on what’s going on. 

What you’ve described sounds like it’s approaching medical neglect. If your parents have the resources and are nevertheless refusing to allow access to supportive (preventative!!) care, that’s a big issue. You can wait until things get worse or you can reach out for help now - entirely your call.
[n02e99y] (score 28, diepte 0) NTA-you're in pain, and it’s unfair for her to dismiss your needs and refuse basic support.
[n02gbq5] (score 28, diepte 0) No, that sounds like neglect. They’re refusing something you explicitly need to avoid pain because they don’t believe you “deserve” it, when pain isn’t something you need to “deserve” avoiding. Pulling you out of physio is also very questionable. You might want to speak to a trusted adult at school.
[n02gvom] (score 23, diepte 0) Tbh converse are the best I have found too. 

Have you tried taking the insoles out of your gym converse to see if the orthotics will fit better after that? It’s not ideal but it might give you some short term relief
[n02hu8u] (score 18, diepte 0) NTA, your moms an abusive asshole. If she’s a zebra and knows how you feel, that’s even worse. I’ll be 40 soon, my son is 19, if he needed anything like in this situation, I’d be at that store in a second.
[n02nnxb] (score 15, diepte 0) NTA, it sounds like you are being medically neglected, which is a form of abuse (i was too so solidarity)
[n02papw] (score 13, diepte 2) honestly ur best bet is to grey rock them when they get mad at you, and try to not let them trigger you into fighting back until you have a place to go away from them. def keep recording them when they do shit like this tho, bc if you do end up needing to call CPS/APS (context wise im guessing ur a minor still but i wasnt sure) the recordings can help prove abuse, which can def be harder to do in caes of neglect. keep the worn thru shoes too to show how they are not providing you with clothes properly. it took a long time and i still have to play nice with my parents (i rely on them partially for food and laundry plus some transportation now, but i at least live in a diff house and can see drs if i want to now)
[n039hk0] (score 12, diepte 1) This!  Your mom denying you physio is a huge red flag.  Would your dad let you live with him?  Idk if you're in the US but at a certain age, they take what children want into account and your mom denying you new shoes when the other have holes and not taking you to doctor appointments would not look great for her in court. 

 Do you have any other family members that could take you out to get the converse secretly?  You could hide them in a locker at school and change before coming home.  And long-term, it might be worthwhile to see a podiatrist and have them custom make orthotics for you.  They typically will hold up better and might aid with your pain more effectively.  I know that's probably not an option rn with your mom, but just so you know for the future.
[n02o0fm] (score 12, diepte 0) NTA and also I've found that my mom is one of the *least* supportive people about our shared chronic conditions. She kinda has the attitude of "well I suffered through it, so you should too" instead of "I suffered and I don't want you to go through that, so I will try to help you" 🙃

Not sure if your mom is in the same boat but I understand the frustration when your parent doesn't get behind you :/
[n02nsk2] (score 7, diepte 1 OP) Thanks. Any advice?
[n02mgys] (score 6, diepte 1 OP) My biggest thing about converse is the overall shape/design of the shoe. They’re nice and narrow for my long, narrow feet, they reach up my ankles for extra support, and best of all, I can tie them as tight as I need all the way up my ankle so that they’re nice and snug. Like a built in brace.
[n02pto7] (score 6, diepte 3 OP) I’ll do what I can… they don’t know I have a phone and if they did, it would definitely be destroyed, so the recording may be hard. But I’ll try.
[n034wss] (score 6, diepte 4) If you sense shit starting, set to record and hide the phone where it cant be seen but the microphone is somewhat exposed, at the least a n audio recording can help
[n031be1] (score 5, diepte 2) Hey, I'm sorry you're going through this. For what it's worth, I'm 41F with diagnosed hEDS and I live in chucks and have worn them since I was a teen for exactly the same reason you like them. The newer thicker/platform sole ones are especially supportive, I find. So don't let anyone tell you what feels good on your feet... they're yours, you live on them. I suggest what another poster here does - take the brand insole out and add your other ones (hopefully you get new ones soon) to buy you a little time. Sounds like your current ones are too worn down for it now, but you can order 'shoe goo' (that's what it's actually called, it's like a special rubber cement) to repair the soles when they start splitting. Maybe she'll let you have that, it's €12 where I live and extends the life of your shoes big time if you're proactive about it. I also keep mine looking fresh by cleaning the soles and outside with dish soap and a soft dish brush. I've tried every product out there and this actually works the best which is nice, price-wise. (Can you tell that I both really like shoe care and have been very poor at various times in my life?)

And, if she's so concerned about proper foot health (I say that with an eyeroll directed her way), she should know that to extend the life of shoes and your feet, it's a bad idea to wear the same pair every single day. They need to dry and air out to prevent bacteria and fungus build-up that is bad for your skin and for the materials of your shoes. You should have at least two pairs of shoes and insoles in good condition to alternate. When you're not wearing your shoes, put crumpled newspaper in them - that helps absorb any moisture and odor. If those are problems for you (if you have the dysautonomia many people with EDS have, you may sweat more) it will help, as will wearing 100% cotton socks (other natural fibres like wool and bamboo are also alright, but synthetics should be avoided if possible).

Good luck OP, you deserve better and I really hope you know that. You are worthy of care, love and respect, exactly as you are. Please don't let the way your family treats you take that knowledge away from you.
[n02oa2q] (score 5, diepte 1) also on potential shoe fronts, since i developed artheits in my big toe i started wearing the doc martins Reeder shoes, which are tennis shoe style with canvas/nonleather material and the thick rubber soles typical of standard docs. the stiffness of the rubber along with the air cushioning is a HUUUGE help, plus it fits my orthotics for fallen arches as well (i actually cant use converse for this reason, the rubber toe box is too restrictive on my feet w the inserts).

they also were super cheap for doc, i got them for like $99 (not on sale) at famous footware!
[n02lvev] (score 4, diepte 0) NTA, also I grew up in converse, I have had the same pair for 9 years now, and i can feel the ground I walk on, but the new pairs I’ve bought have fallen apart worse within a year or two. Manufacturing quality dropped off sometime between 2015-2020 and I’ve been so mad about it. I think flat shoes help us more tbh but didn’t make the connection until your post!
[n03jbpw] (score 4, diepte 0) NTA, and the situation sounds like it is bordering/ crossing the line into medical neglect and abuse with being denied physical therapy. 

Sadly, the “next steps” for that get drastic and scary (talking to school counselors about the problems getting proper medical support at home, etc), but sometimes just flexing the phrase “medical neglect” can get parents to snap out of their bullshit
[n02obpu] (score 3, diepte 1 OP) That actually makes a lot of sense, L is a big “just get over it” promoter so this adds up
[n038lac] (score 3, diepte 0) This sounds like you have a narcissistic parent. As in, NPD. I know several people who’ve had nearly identical experiences over the smallest of things. I can’t play armchair psychologist and diagnose her, but it sounds like experiences I’ve had and known friends to have
[n03laua] (score 2, diepte 1) OP says in the post that they're a student and not even allowed a phone or their own money.
[n0elmga] (score 2, diepte 3 OP) High school
[n02nkf3] (score 2, diepte 2) you’re making me realize things 😳
[n0354v7] (score 2, diepte 1 OP) She definitely wouldn’t let me sell them. Which I now realize is a pretty big red flag.
[n036ba8] (score 2, diepte 3 OP) Nope. She doesn’t elaborate.

But seriously, who needs to EARN shoes???
[n0em0h0] (score 1, diepte 1 OP) Idk if you read the whole post, if not I get that cause it’s pretty long, but then please don’t “assume you’re an adult with a job”. Right now I’m in high school, and a dependant in L’s household. I’m not allowed to have my own money or have a job. She won’t even let me use the money my grandpa left me when he passed to buy these shoes.
[n0ep3pi] (score 1, diepte 2) That's so awful!
[n0evj2m] (score 1, diepte 3 OP) 🤷‍♀️

I’m calling FACS this week. Hardest decision to make in my life but I think this just… sent me over the edge
[n0ew7nh] (score 1, diepte 4) Definitely talk to someone you trust at your school, like a counselor or teacher. Maybe they can help.
[n02odkf] (score 1, diepte 2) [https://www.drmartens.com/us/en/reeder-utility-shoes-black/p/27102001?gad\_source=1&gad\_campaignid=20362543609&gbraid=0AAAAAo4wykfiDL1LVSDvC73g5tt4lI8vJ&gclid=EAIaIQobChMIjruRueyRjgMV-lBHAR2a6yDFEAQYASABEgL2VfD\_BwE](https://www.drmartens.com/us/en/reeder-utility-shoes-black/p/27102001?gad_source=1&gad_campaignid=20362543609&gbraid=0AAAAAo4wykfiDL1LVSDvC73g5tt4lI8vJ&gclid=EAIaIQobChMIjruRueyRjgMV-lBHAR2a6yDFEAQYASABEgL2VfD_BwE)
[n02rlov] (score 1, diepte 0) I'm sorry, I'm not understanding your family situation very well. Why can't your dad, who agreed you need the new shoes, buy them for you?
[n0emlas] (score 1, diepte 1 OP) Well, for starters he lives in a different country. But also L convinced him I have other shoes and just want Converse because they look nice.
[n034vkj] (score 1, diepte 0) I'm sorry you're in this situation. This whole thing is very much above my pay grade so I have no useful advice about L...

In terms of shoes, would it be possible to sell any of the other shoes that you can't wear? If any of them are in fairly decent nick selling them might at least start you off on a shoe fund?
[n0363pu] (score 1, diepte 2) That sucks, I'm sorry.

Do you have an idea what she means by "earning them"?
[n036aoo] (score 1, diepte 0) I live in Converse - have a pair for every work outfit - because they're literally the only thing that doesn't make me want to chop my feet off. Basketball shoes are the only close second - Elena Delle Donne's "Deldon" line specifically. 

Absolutely asinine that this broad would pitch a fit over Converse. See if you have a Converse outlet, I usually get mine from our local one. I've only paid over $35 for a pair ever and it was because they were the weather resistant, slip proof, ones for when it rains. Even then, I snagged them for $50.

If she keeps it up, let me know, I'll cashapp you what I can to get you part way there. 

P.s. also check Poshmark/Mercari - sometimes you can find some that haven't been beat to hell and back for a lower price.
[n036mq3] (score 1, diepte 1 OP) Thanks :)
[n03f5ap] (score 1, diepte 0) Can you stay with your dad?
[n0elim7] (score 1, diepte 1 OP) My dad lives in a different country. However they are still together and dad, who knows nothing about my chronic illness and pain, thinks I’m just trying to wheedle for a new pair of Converse because they’re “the cool thing”
[n04rjt9] (score 1, diepte 0) This sucks. Nta. But I were you, I’d sell my old shoes she insists you use, and buy new ones with that money. And then learn you can’t depend on her. I’m so sorry.
[n04xy15] (score 1, diepte 1 OP) She won’t let me sell them
[n0ekoay] (score 1, diepte 2) Depending on the phone you have, don’t ask. Sell them online. You just need a way to get them shipped. 

Her options are she can provide you with the money for converses or you can sell your own stuff on ebay or amazon and earn the money as she’s suggesting. If she calls you a thief for selling shoes that don’t belong to you, then you’re right back to needing shoes—either they’re yours or they’re not yours. She can’t have it both ways.

Also, she is abusive. I’m glad you’re starting to realize it. I’m just sorry it’s your life right now.
[n0el04t] (score 1, diepte 3 OP) I really wish I could do that, but I can’t for two reasons - one, I don’t have wifi at home, and she doesn’t know I have a phone as far as I know. If she did know I had one, it would go missing.

Two, I edited this into my post, she has the shoes locked in her room
(5 reacties met lagere score weggelaten)

=== THREAD uw9srx ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-05-23  SCORE: 9  REACTIES: 33
TITEL: About a year ago I started having knee pain and I haven’t been able to get rid of it. I saw a foot specialist and they said that I was flat footed. I wanted to ask if I have overpronation at the foot? As I believe this is what causing my knee pain and what can I do to strengthen my feet?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i9qbvdq] (score 6, diepte 0) See also r/FootFunction \- a lot of knowledgeable folks over there who can give you good advice on how to address certain issues and increase foot strength, ankle dorsiflexion, hip flexibility, etc.
[i9qijzr] (score 5, diepte 2) I'd start with walking on smooth pavement barefoot if you can. You'll be surprised at how taxing this is and how sore you might be the next day. Slowly slowly build from there. And yep, it could help!
[i9q8ce3] (score 3, diepte 0) Personally I do feet abcs(the foot alphabet). Toe walks and a good amount of slower running in my barefoot shoes focusing on proper form to strengthen my feet and knees
[i9qlo86] (score 3, diepte 4) Yes, though a smooth, hard surface is actually better for form. Also harder to see what's lurking in grass.
[i9rn0q1] (score 3, diepte 2) Also you have to consider what your daily footwear is. Often most of those issues will stem from poor footwear pushing your foot into the wrong ways. Which often the solution is to sell you insoles and more gadgets rather than strengthen your body! r/FootFunction as mentioned is a GREAT resource.
[i9rn1ta] (score 3, diepte 3) Here's a sneak peek of /r/FootFunction using the [top posts](https://np.reddit.com/r/FootFunction/top/?sort=top&t=all) of all time!

\#1: [Happy New Year! Is 2021 the year to begin improving your feet? It takes time to create change, but the results can be very rewarding. It's always AMA around here, but maybe this comparison will get you thinking about something new.](https://i.imgur.com/xOJfBXI.jpg) | [52 comments](https://np.reddit.com/r/FootFunction/comments/kogf6n/happy_new_year_is_2021_the_year_to_begin/)  
\#2: [Anyone else going loincloth with their minimalist foot function-focused setup?](https://i.redd.it/hh1xthbn45x61.png) | [9 comments](https://np.reddit.com/r/FootFunction/comments/n4ykow/anyone_else_going_loincloth_with_their_minimalist/)  
\#3: [Knights... Zero drop and flexible, who knew?](https://i.redd.it/pixsd05xefj61.gif) | [5 comments](https://np.reddit.com/r/FootFunction/comments/lripe4/knights_zero_drop_and_flexible_who_knew/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| ^^[Contact](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| ^^[Info](https://np.reddit.com/r/sneakpeekbot/) ^^| ^^[Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/o8wk1r/blacklist_ix/) ^^| ^^[GitHub](https://github.com/ghnr/sneakpeekbot)
[i9uijbe] (score 3, diepte 2) Try to focus on the front on your foot touching the ground first instead of your heel. That will allow your ankle to take some of that wear and tear instead of it all being your knees
[i9qfwtf] (score 2, diepte 0) Did the knee pain occur while running/walking barefoot? Or are you looking to the barefoot community for strengthening exercises to fix this?
[i9rvlup] (score 2, diepte 0) You don’t look flat footed (imo) 
To get the most productive alignment for your feet, thus may help alleviate knee pain…Stand with feet directly below your hips and lifting up all 10 toes, this will create 4 points of contact for each of your feet, 2 on both sides of the ball of your foot and 2 on both sides of your heel, then place your toes back down.  Notice how it feels. 
Do it whenever you are standing, even when your in queue at the store.  It will help strengthen your feet and lift your arch.  
Also while standing try having a micro bend your knees, helps the joint stay fluid and expansive with integrity. 
Good luck with your feet and great post!
[i9w1fsw] (score 2, diepte 2) Judging from the medial photos no over pronation, it looks within the normal standard. 
The picture from behind, I’m noticing a little off with the foot on the right though, but that could be the angle of the photo or something else that’s irrelevant.
[i9u8dn8] (score 2, diepte 0) Just looking at your calf muscles, I would guess you are very much a heel striker. If you try to get up on your toes more, it should reduce the impact on your knees a bit.
[i9v4r6j] (score 2, diepte 0) If it is any inspiration I’ve been running in orthotics and stability shoes my whole life, and have been barefoot/minimal for 6 months. I am up to 3 miles a week barefoot. I am not a PT so cannot
tell you anything about your standing posture. Overpronation is a gait thing. There are rare cases where foot deformities actually require orthotics. In my case, my feet, ankles, and hips were weak and causing the overpronation. I found a running PT to help me with a strengthening program. You are standing at the edge of a huge rabbit hole :)
[i9y6i6a] (score 2, diepte 0) I had some minor knee pains/weakness as a runner. Never hindered much of anything besides not being able to do a full squat/put more than normal weight on them. That all slowly went away after going barefoot and sleeping on the bare floor. Don’t ask me how, but I can just squat and rest on my knees no problem now and it’s great. Bending down for things is easier. Was camping this weekend and cooking some hotdogs over the fire on a short stick and being able to squat low to avoid slowly burning my face was nice.
[i9q8l8c] (score 1, diepte 1 OP) Thank you. I’ve had knee pain for over a year now and I never had any problems before. I believe it could be the way my foot is planting on the ground which has gradually made my knees hurt. I’ve read a lot of stuff how overpronation effects gait a lot especially causing knee pain etc.
[i9q9ezu] (score 1, diepte 2) That can definitely play a factor!
[jg1ox48] (score 1, diepte 2) Hey did you ever fix your knee pain?
[jg2fr31] (score 1, diepte 3 OP) Hi yes kind of dm me
[kthgi2x] (score 1, diepte 4) Can I dm???
[k9fxfct] (score 1, diepte 2) How are you currently doing?
[i9qbzl5] (score 1, diepte 1 OP) Thank you
[i9qg0vb] (score 1, diepte 1 OP) Nope It did not occur barefoot. I’m looking to strengthen my feet so I can possibly help fix my knee issues and prevent further injuries in the future l.
[i9ql4cb] (score 1, diepte 3 OP) Would grass be good as well?
[i9sb0z5] (score 1, diepte 1 OP) Thank you 🙏🏻
[i9sb65j] (score 1, diepte 1 OP) Would you say have overpronation?
[i9u8z1d] (score 1, diepte 1 OP) How do you mean get up on your toes?
[i9ujj94] (score 1, diepte 3 OP) Okay so forefoot first then heel even when walking?
[i9vuz4v] (score 1, diepte 4) Yes but don't overdo it or you're just going to get a calf strain. Just short periods at first
[i9x0f2x] (score 1, diepte 5 OP) Is there any YouTube videos or something to learn how to do this properly?
[i9xwhqo] (score 1, diepte 6) https://youtu.be/KfS-0AjdZUo
[i9v4y01] (score 1, diepte 1 OP) What type of strengthening exercises were you doing?
[i9yqtri] (score 1, diepte 2) Your exercises will depend on your own weaknesses, and it would take me an hour to describe them all in a way where you might do them correctly. Think piriformis, glutes, calves, balance (through ankles and foot), and core. Going barefoot/minimal through daily life also helps. This book has a good program for general adaptation to minimal running: [http://runforyourlifebook.com/](http://runforyourlifebook.com/) .  This podcast is a good introduction to going minimal from arch supports: [https://podcastnotes.org/the-drive-with-dr-peter-attia/irene-davis-ph-d-evolution-of-the-foot-running-injuries-and-minimalist-shoes-the-drive-with-peter-attia-128/](https://podcastnotes.org/the-drive-with-dr-peter-attia/irene-davis-ph-d-evolution-of-the-foot-running-injuries-and-minimalist-shoes-the-drive-with-peter-attia-128/)
[ia1dsqo] (score 1, diepte 3 OP) If I just used minimalist shoes outside will that be enough to improve?
[ia2w1z8] (score 1, diepte 5 OP) Lol calm down I’m just asking for people’s opinion. I know myself that my gait and feet can be improved.
[ia2w8bi] (score 1, diepte 5 OP) Hence why I’m asking if I was to walk barefoot or with minimalistic shoes would my feet strengthen. It’s a simple yes or no answer
[ia3fb99] (score 1, diepte 6) Sorry if my answer was not nice, that was not my intent. I will go with answer c “I don’t know.”
[ia3ffq2] (score 1, diepte 7 OP) Looool alright smart ass 🤣
[ia2nzz0] (score 0, diepte 4) Only one way to find out. Asking a bunch of lay-people on the internet who haven't even seen your gait and then choosing the thing that is easiest for you does not sound promising to me.

