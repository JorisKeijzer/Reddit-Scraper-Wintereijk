# Label-batch batch_0299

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
Schrijf het resultaat naar `batch_0299.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 5g0ghd, 1hj3y15, 1j3ksgy).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5g0ghd ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2016-12-02  SCORE: 13  REACTIES: 28
TITEL: So, I probably have Fibromyalgia, and I'm utterly lost....
POST (source_id=post):
To put things into perspective a bit, I am a 30 year old single father of a 7 year old boy. 2 years ago I was working as a sous-chef at a busy pub, and I had a great social life.  
For the last 7 years or so, I have been experience pain every so often, mostly in my chest, legs and knees. Over the last 2 years, the pain continued to get worse and worse and worse, until it got to the point where it was everywhere and I could not longer make it through a full 8 hour shift.  
So here I am now, unemployed, in pain, gaining weight, with no social life to speak of, and apparently, there is no end in sight. 
I'm going through the elimination process right now and nothing has been found.  My Doctor has prescribed me Lyrica and increased the dosage slowly. But by the time I got to 3 times a day (still a low dosage apparently) I was done for. I couldn't move off the couch. I had no motivation at all I started getting big white sores all over my mouth. After lowering the dosage back down to 2/day, the negative side effects disappeared...mostly, but I was still experiencing drowsiness/confusion/trouble concentrating/balance issues, as well as many other negative side effects, and there was ZERO pain reduction. The worst part is, that apparently this drug only works if you take it for a long time and just deal with the shitty side effects. He wanted me to take an anti-depressant along with the Lyrica, but that is a world that I will NEVER ever again. Anti-depressants ruined my life for a good decade or so. Then he introduced Nabilone, and well that is pretty terrible too.  
I absolutely hate these side effects mostly because I have had a very rough time dealing with side effects/withdrawl of medication in the past, and really want to avoid going through that ever again.  
People have been recommending everything from drinking lemon water to hitting the gym everyday. Of course I know that eating healthy and exercise will help out a bunch sure, but I can barely even write this post. The thought of “hitting the gym” or making meals from scratch everyday terrifies me. Even doing a bit of stretching or walking/biking across town is excruciating and completely drains me. 

So far, in the last 2 months, I've had bloodwork done, an MRI, and I'm going for some kind of Electro-magnetic-something-or-other test at the end of December. But this process is super slow going and so far all the treatment I've had has been largely ineffective, and the side effects far outweigh the benefits.

I don't know if it is “fibro-fog” or the shitty meds but my memory is completely shot. To the point where I will forget what I am doing as I'm doing it, start doing something else, and completely forget about that, and by the time I look back, I've started cleaning out my fridge, filled the sink for dishes, started watching Netflix and then It's four hours later and I still haven't finished folding laundry from 2 days ago. The water in the sink is cold and I only got a quarter of the dishes done. Hell, even writing this has taken me 3 days because I keep forgetting that I'm writing it, while I'm writing it. I feel like I am going crazy, misspelling or forgetting common words. Socializing is painful mentally. Everyone just says how lucky I am to not have to work, and how great it would be to have all this free time. When really, all I ever do is sit on my computer. I couldn't even tell you what I actually do... Every day is wasted and I don't know how to get out of this cycle. 

I know that this diagnosis means I'm going to have to change how I do things, but I'm completely at a loss. See, I'm a chef... That means I'm on my feet for 8 hours a day, it's busy, it's fast paced, it's intense... I love it, I'm good at it, and I can't think of doing anything else. However, the thought of ever doing that again terrifies me. The fact that it terrifies me, also terrifies me. It is literally the only thing I can do for money. So where do I go from here?

Everything that I've read basically says that I'm screwed. All the advice of people around me makes me furious. Of course I've tried taking Tylenol... Thanks for asking...

MMJ is certainly where I want to get to because I hate prescription meds. I like smoking pot, and it helps, but I hate getting melt-into-the-couch-high-af, and well that's the only stuff I have access to. This is not an option when I have to be in Dad-mode anyway.  I am desperate to try some high CBD low THC, or CBD pills/oil/whatever but my doctor doesn't prescribe it, and I can't get approved by another doctor until I have a piece of paper “documenting a pre-existing condition” which my doctor wont do until he rules out everything that it could be.
I don't want to go behind my doctor on this because he's the only doctor that has helped me at all in the last 7 years. Even if I do get approved, and it helps, I don't know if it will help enough to let me get back to the kitchen, especially in the same capacity as before. But I don't know if I can afford to go back to work at anything less then I had before. Being a single father is kinda expensive.  
I just want all of this to be over. I want my life back.  

TL;DR: I'm dizzy all the time, in pain constantly, basically incapable of completing tasks, and I have no idea what to do. Meds are terrible.  
I can't sit on unemployment forever, yet I can't think of any job that I could reasonably do at the moment. In addition, all the stuff that I'm “supposed to do” to make me feel better seems completely beyond my grasp and I'm drowning in it all.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[daommjm] (score 5, diepte 0) *gentle hugs* I'm sorry it sounds like you are in a really rough spot now. One thing that might be helpful is to find a counselor who deals with chronic pain patients. You might also ask your doctor for a referral to a pain management program if that's an option. I feel your pain on the meds. I really can't take anything without getting the entire list if side effects. MMJ can be helpful. I have found micro dosing one way to avoid major couch lock. Try just a puff or two and then stop. Granted this might not be enough on some days but it can help and you won't be as out if it. For brain fog, write it down. I write everything down. Carry the pad of paper with you if needed. Make lists. If you have a smart phone set reminders on it. For the exercise, yes it will help but you need to start slowly. You might need to start with a 5 minute walk and slowly increase. Right now your job is figuring out what works for you to feel better. You may need to reach out to family or friends for help to get through some tough patches but  don't be afraid to ask for help if needed.
[dap0wgi] (score 5, diepte 2) If you think you can power through working and raising a child when you have fibromyalgia you are heading for a disaster.  It would be best to choose one of them now, rather than let your fibro make the choice for you later.  Which is more important to you?  Raising your son or working?

Assuming you choose to raise your son, you have to live within your means.  If that means moving somewhere cheaper, so be it.  It is better to make changes now, rather than wait until you completely run out of money.

For someone with experience in a kitchen, a good job might be working for a company that makes pre-packaged meals.   They generally only need part time workers, so you might be able to work one or two days a week while your son is at school.  Don't try to over do it though, you already have 2 other full time jobs: raising a child and dealing with fibro.

> And what? I "get" to sit around all day wasting away?

One day per week should be spent cleaning the house, one day per week getting exercise like swimming, and one day per week should be spent lying on the sofa unable to do anything.  How you spend the other 2 days is up to you ;)
[daopae2] (score 3, diepte 0) >  The worst part is, that apparently this drug only works if you take it for a long time and just deal with the shitty side effects. 

I don't think that is true for Lyrica.  For me, I could tell that it was helping after a few days.  Sure, the most pain relief from it might take a while, but it doesn't take months before it *starts* to work.  It doesn't sound like it is working for you.  My advice is to try something else.

Tramadol is the single best drug for fibro that I have tried.  It helps me stay functional enough to keep my life together.  Not enough to go back to work, but enough to get by.  There is a risk of dependency, but for some people it is worth the risk.

From what you have described, I wouldn't hire you, and neither would anybody else.  I know that applying for a disability pension is really tough, but at some point I think you will need to do it.  I don't think there are any treatments in existence that can get you back to full time work.  It might be best to accept that your old life isn't coming back, and instead focus on carving out a new existence.  Your lifestyle needs to suit your fibro.  You can't make your fibro suit your lifestyle.

For exercise, I focus on using a foam roller and various massage balls to apply pressure to anywhere it hurts (everywhere), every day.  Over time my muscles become desensitized and more functional, which makes normal exercise and daily tasks more feasible.
[daor0o8] (score 3, diepte 0) I also used to work restaurants until my fibro pain made me too slow in the kitchen. That fatigue feeling is terrible! I'm so sorry you have to deal with that. I've had to stop working entirely now and am disability insurance. I am doing a lot of emotional and psych work as well as exercise and meditation, breathing exercises.

In California we have dedicated MMJ doctors you can go to without having to rely on a primary care physician or whatnot. If I were you I would get a recommendation however you need and not worry about hurting your other doc's feelings. I like indica for pain and sleep and sativa for energy and anti-depressant properties.
[daosigj] (score 3, diepte 0) I'm the significant other of a fibro patient, and I just wanted to chime in on the medicine issue because my gal has had good results with two pain meds not generally on the radar for fibro: Levorphanol, which was given to her in a drug study of fibro patients and which helped her for a few years (FYI, most pharmacies don't have it on hand), and Buprenorphine, which she switched to as part of a pain clinic, and which she's found even more effective. Both have been much better for her than Lyrica, Cymbalta, etc. Can't speak to the costs, I'm afraid, as she's considered permanently disabled, and her meds are covered by Medicare & MediCal.

I wish I had more to contribute to the conversation, but I'm a noob in this sub, and all my experience is second-hand, so I don't want to overstep.

The one other thing I will suggest is that you read about the Spoon Theory, which may help you think about how to locate your energy, and help you explain your condition to others. It's a bit of a slog before it zeroes in on the point, but it's very much worth reading: https://butyoudontlooksick.com/articles/written-by-christine/the-spoon-theory/
[daosv8p] (score 3, diepte 1 OP) I did read that spoon Theory tonight. Not going to lie, It made me tear up. That's exactly what it feels like.  
As for the meds I've tried, and the meds that I may try in the future, I've already spent $300 that I don't actually have on drugs that don't actually work and hurt more than help. This doesn't make me too eager to try new expensive drugs, or cheap drugs for that matter. I will look into those two you have suggested. Thank you.
[dapakko] (score 3, diepte 0) Take a deep breathe.  You will figure this out.  You will find the light at the end of this long dark tunnel. It takes a lot of work and a lot of micro managing everything to function normally with fibro. I am a mother of four children, we own 2 businesses, a farm, and I have had fibro for about 25 years. I am 37 years old. 3 years ago I tore a ligament in my knee that sent my fibro on an uncontrolled roller coaster. I completely understand what you're going through and I have tried Lyrica as well. I found for me the same side effects with very little help and respect to pain. I was drowsy and completely not with it all of the time. Since then I have switched from that to Tramadol and tramacet. Tramadol is for all day pain and tramacet is for breakthrough pain. When I was 1st and finally diagnosed I was on 14 different pills in a day and now I take two maybe three and a much more functioning. I'm finally back to running on the treadmill and losing some of the 60 pounds I gained after my injury. I cannot stress this enough . start stretching. My daily regime includes about two hours of stretching throughout the day. Your muscles get tight all over your body and when that tightness gets too much you start getting intense pain. Stretch stretch stretch . stretch everything. Start talking to people it really helps with depression when you can talk to other people and have them understand what you're going through. For myself I have found that using a step counter also helps me balance and figure out when I have done too much in a day. It is so easy to do too much when you're feeling good and send yourself into a flare up. Basically you are trying to not only train your body between your fibro to be able to do what you could do before. You can do it, but it is a long process. I was only diagnosed 2 years ago. It is taken me that long to get back to being able to consider exercise. I highly suggest trying other medications . Talk to your dr. because there are other things out there that may work better for you and be more suitable for you. Now take a deep breath , there are a lot worse things out there. You will get through this. Take this as an opportunity to show your kids how to deal with things when things get rough, and how to deal with life when life gets tough. Now go stretch !
[daoi509] (score 2, diepte 0) I feel your pain & mine as well.

The only med that abates my pain is hydrocodone and the way I found out that was through a dental procedure prescription.

My doctor did me the same as you more or less and it almost destroyed my life. 

I will post more when I can compose myself. 

tl;dr I hurt all over and am worn out.
[daooh6g] (score 2, diepte 1 OP) Thank you for the kind words. I have started going to a counselor, but I have no health insurance, so I only get 4 free sessions. As for pain management, there is apparently a pain management program starting up a block away from me in the new year.  
And it is funny that you say to write stuff down as I've got 15+ post it notes all around me right now and have started carrying a pocket journal just for that reason. If I don't write a to-do list in a day, nothing gets done. I often have to write everyday tasks like "take shower" and "brush teeth" just to figure out how to fit them into my day. I even need to write down things I want to do like "play video games" or "draw something" Most days only a quarter of my list will ever get done.  
This is all a big change from what I am used to, and I hate it. I've been trying to at the very least get out of the house every day, but I am finding it hard to find reasons to get out of bed, let alone the house.  
My family has been a great help, mostly my mom, who's just the best ever.  
All in all, life sucks, trying sucks, and I don't want to try anymore, but lying in bed all day also sucks.
[dapev8n] (score 2, diepte 2) It all sucks and will continue to suck.  Your control lies in how much you suck and how often you let it beat you.

Some days 25% of your life getting done is a major win.  Some days not letting your frustration and anger not build up enough to take it out on your family, son, friends or pet is a major win.  Some days it may be your only win, some days not even that.

It's tough man, no BS.  You can get through it though if you don't look too far forward.  

The post it notes, the little journal - all good ideas. I do the same.

Dealing with fibro on your own or mostly on your own is mentally taxing.  You have to be able to win the mental battles in order to stave off as much depression as you can.  Enjoy what you can, love to the extent you are able too and don't cheat yourself.  If you are giving as much effort as possible and only taking the days "off" you need too that's all you can really be accountable for.
[daosajt] (score 2, diepte 1 OP) >I wouldn't hire you, and neither would anybody else. I know that applying for a disability pension is really tough, but at some point I think you will need to do it. I don't think there are any treatments in existence that can get you back to full time work. It might be best to accept that your old life isn't coming back, and instead focus on carving out a new existence.

Well, since you put it that way...  
Seriously though, what kind of an existence is left? If I go on disability, I can't afford my bills. And what? I "get" to sit around all day wasting away? My Dad has been on and off disability for the last 20 years with way worse than fibro so I've seen how little they actually give.  
I'm happy changing career paths, but I just have no idea where to turn, or how to get there. Not working isn't an option I want to consider.  
I'm not trying to lash out at you, because I appreciate your feedback, but I don't know if I can accept that kind of life.
[dap12i5] (score 2, diepte 2) Lyrica is probably the most expensive drug you could be on.  Gabapentin is a similar drug, although probably not as good as Lyrica, but it has the advantage of being generic and therefore much cheaper.

If you were going to keep taking Lyrica, Pfizer offers a discount for people who have difficulty affording it.
[daovcw9] (score 2, diepte 0) Hi, Luckily, I live in a state where MJ is legal. I found this bath salt which has cannabis in it. It's sold on Amazon. It's pricy, bug works!!! 
https://www.amazon.com/dp/B00A6SW9XC/ref=cm_sw_r_cp_awdb_JBsqyb99ATGQ7

I like biofreeze gel...it numbs nerve endings with menthol.
I use tanning bed in the Bc the heat feels amazing and helps the pain, but only do a couple months in the year.This week I started hot yoga. The heat works like the tanning bed would, while I get exercise and stretching in. The mediation helps, too. I have only been doing it for 4 days and can tell difference in my mood, energy and pain level!

I currently am using cymbalta and have tried most prescriptions for fibromyalgia. I also take weekly vitamin B12 injections. 

Good luck!
(12 reacties met lagere score weggelaten)

=== THREAD 1hj3y15 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2024-12-21  SCORE: 71  REACTIES: 108
TITEL: What shoes make your feet and legs and hips and everything feel the least ouchie? 
POST (source_id=post):
I’ve always had bad hurting flat feet, I have worn sensible shoes my entire life. I was shopping at orthopaedic senior focused shoe stores since I was a teen! function has always been much mor important than fashion for my footwear. 

What are the  comfiest shoes you’ve owned? What shoes make your legs and feet hurt the least? 

Before you suggest orthotics, I wore them for many years. They helped for many years until they didn’t. Sturdy shoes are what I prefer now.

Give me your shoe brand recs please. 

Thank you in advance.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m33q37w] (score 29, diepte 0) I wear HOKA brand shoes and they're the only thing that can help me. I wear the Bondi 8 shoes and their recovery slides.
[m33p7rk] (score 19, diepte 0) Nike Air Force ones were recommended by my podiatrist, especially for walking my dogs. They fixed my feet. She told me they are very supportive sneakers, high tops**

I would highly recommend anything on the podiatrist list but I have wide feet and didn’t feel like paying $300 for shoes so I went for the air forces. I’ll upload a picture of the list if you’re interested, let me know!
[m34b4rt] (score 19, diepte 0) Birkenstocks around the house and in summer, take care to avoid fakes online though as they’re very common unfortunately. New Balance trainers for general daily wear- recommended by my podiatrist. You may need to size up as they run small but they last well. Avoid Sketchers. The Pro 2 orthotic insoles from Amazon are very supportive for flat feet and don’t lose their shape.
[m33ppkj] (score 14, diepte 0) I'm not recommending these to anyone..

but I wear Xero's minimal barefoot shoes. Super light weight, some of them look like normal shoes.

They aren't for everyone though if you feel you need lots of arch support these have none. They are more like wearing flip flops that are pretending to be sneakers.
[m33txb9] (score 14, diepte 0) I have tried everything and because I also have plantar fasciitis, I struggle wearing anything other Brooks running trainers.
[m340lxn] (score 11, diepte 0) **Orthofeet** - the only shoes I can wear these days that don't cause me pain (can't even handle Hoka). They have some decently cute ones, and most of all they have an excellent return policy of a 60 day wear test (so you can wear a while to see if will work out). They are always having sales, right now 25% off. 
I live in their slip on sneakers: https://www.orthofeet.com/products/kita-hands-free-shoe-rose 
And Paloma sandals in summer: https://www.orthofeet.com/products/paloma-two-way-strap-camel
[m3477y2] (score 8, diepte 1 OP) Def converse is the las brand i expected  to see listed here. Interesting.

But if ankle support is what you need that does make sense, I def need more arch support and impact absorption but I am very jealous I love the look of converse
[m33u5t7] (score 6, diepte 0) Hoka.
[m33xeax] (score 6, diepte 0) I have really bad scoliosis which makes my hips, knees and feet “turn to the inside”. Honestly, I wear Converse every day, the ones that cover your ankles. My ankles can be very wobbly and I love the support. I bought Ugg boots this winter and they are really warm but there’s not much support so I find my ankles hurting by the end of the day. I used to wear Vans but they made my feet hurt. 

I’m have two family members with rheumatoid and skeletal problems and they got custom made insoles that you can put in different pairs of shoes which makes everything better. I’ve been looking into getting some for me.
[m35ns8p] (score 5, diepte 1) Interesting. Personally, I found the AF1s too heavy/clunky and wasn't a fan for how they made my soles feel. However, I live in my Air Jordan 1 mids/high and I love the hi dunks as well. I find the insoles more comfy for my feet.
[m34b67k] (score 5, diepte 1) I wear HOKA brand shoes as well.   Though I have custom made orthotic inserts for them.
[m34y9y9] (score 5, diepte 2) I also have used HOKA, but they didn’t last very long, even with inserts. I only used them for work and they lasted 6 months. I now use sketchers slip ons with max cushion. The only problem with them is the sizes aren’t accurate from different styles. Some fit perfectly and some are too big. But I can get around a year out of them before the stock insert flattens and the treads wear.
[m343kxi] (score 5, diepte 1) I wear the converse that have the crazy high cushion - I can’t wear anything else right now that cushioning helps so much. I can’t do the regular converse anymore.
[m34g9v6] (score 5, diepte 3) Just seconding - has anyone got a link for supportive converse? I haven't worn them in years because of the lack of support...
[m346wra] (score 4, diepte 1 OP) Ooh great tip on the podiatrist recs!
[m347di1] (score 4, diepte 2 OP) There are converse with a lot of cushion? That must be new -ish?
[m33y92m] (score 4, diepte 0) Hokas and Oofos have saved me
[m35b6ki] (score 4, diepte 0) Clark’s. Was my go to. Many many years ago. They are not the same quality. So now I have try on several to find one good pair. I do still purchase Clarks boots with the 1”-1”/2” heels.
[m33qpef] (score 3, diepte 1) People that love the xeros swear by them! I get it if feeling barefoot is more comfortable than shoes tho!
[m34c8n7] (score 3, diepte 2) I'd love custom made inserts too tbh, but unfortunately my insurance won't approve them and there's no way I can afford them on my own
[m36l0hn] (score 3, diepte 1) I would recommend HOKA too, unless you have wide feet! 
I got a pair and I loved them, but recently my pinky toe goes numb in them. I’ve never needed to get wide shoes, I don’t even know if hoka makes wide shoes, but it’s something to note! 
They give great support and hold the foot super well.
[m33r9dw] (score 3, diepte 0) Klouds shoes are fantastic, I have wide, very flat feet as well, and these have removable soles to accommodate orthotics. Leave the soles in though and you will get good arch support.

Archie's thongs are great too, they have reasonable arch support and aren't too pricey.

I shop in the oldies shoe shops too! Much more sensible! I have zero care factor what other people think, I'm not built for the latest fashion trends so I don't bother trying. Having fibromyalgia means it has to be comfortable before I worry about fashion.
[m33x5e5] (score 3, diepte 0) I've recently discovered Kuru sneakers and I love them. Very supportive, and they correct my supination which makes my knees hurt less.
[m33zdfz] (score 3, diepte 2) I’ve been wanting to get that model! I currently have two pairs of “Chuck Taylor All Star Platform”… I love them. They’re comfortable and pretty plus they make me look a tiny bit taller lol. My cousin has RA and he also loves Converse. I have Fibro, scoliosis with lordosis and arthritis in my wrist :)
[m34looa] (score 3, diepte 2) I’ve always wanted converse high tops but never bought them. This sounds like the perfect excuse to finally get some. I also have RA and fibro
[m36t30m] (score 3, diepte 3) Converse Women’s Chuck Taylor All Star Lift Sneakers
[m33yfg6] (score 3, diepte 0) Ive been using sketchers max cushion. Has made my shopping trips to the mall so much more bearable. Although ive noticed my legs hurt more now when I’m not wearing them, unsure if its related.
[m33ykc7] (score 3, diepte 0) Flat feet are a whole mess. Might want to look at r/flatfeet for their favorite shoes. I usually wear birkinstock sandals and I'm using ankle braces for overpronation caused by my "flexible" flat feet. I do have EDS so the relief I get might not be the same for everyone.
[m345x9o] (score 3, diepte 0) Fly London boots. They are the only ones that support my ankles, and have never given me blisters. 

Other boots, I get blisters on my little toes.

Sketchers, blisters under my ankle bone. 

Sandals, blisters on the balls of my feet. 

Most other shoe types, blisters on my heels. 

I now own approx 8 pairs of Fly boots, bought over the course of 10 yrs. The first pair is laced with a zip at the side...look tatty but fab for dog walks in the forest when I'm on a good day (i do live right in the forest...as in walk out of my front door, I'm in the forest). 
I have different colours and heights depending on outfit. But all are well loved.
[m349h7z] (score 3, diepte 0) I have to wear ASICS MID sneakers for walking or my ankles cramp, and I also love anything Dansko. I have Dansko garden clogs and they’re dreamy. They are high quality also.
[m38zl8k] (score 3, diepte 1) Love my Birkenstocks! So much so that in the winter I just wear them with socks
[m3anauh] (score 3, diepte 2) Me too!
[m3ee20v] (score 3, diepte 1) I like Birks, too, but only the ones with soft footbeds.
[m34uv1h] (score 3, diepte 0) I will recommend ASICS as long as I live. I have two pairs of the exact same shoes in the exact same color because they are the only shoes that don’t make me cry at the end of my 8 hour standing shift.
They are the ASICS Gel Kayano
[m35jtcn] (score 3, diepte 0) I’m a vionic evangelist and am so surprised this brand is basically never mentioned in these threads. Other than Birkenstocks, they’re like the only brand outside of high end tennis shoes that work for me. They have a ton of variety and are actually cute. 

For reference, I’ve got fibro with hyper mobility and flat feet. I also have POTS so I’m dizzy and clumsy lmao. I need good stability with quality arch support and have sorta wide feet.
[m362vrw] (score 3, diepte 0) I've sworn by sketchers most of my life, but now I'm in my crocs era
[m3876wi] (score 2, diepte 2) This probably of no help but Nike actually makes a great shoe just for this problem. My brain isn’t braining so please forgive me! But they are my favorite, go to shoes!!!  Light weight, supportive, help my back feel better aligned, pressure off my hips & knees. My feet don’t ache as much.
[m3j1d6l] (score 2, diepte 3) Luigi!!
[m33qgo3] (score 2, diepte 0) Same on foot & hip pain. Same on shopping for comfy foot wear for sooooo many yrs. The only thing i ever liked was Scarpa hiking boots with an insole foot extra padding. I can't afford a new pair now tho! Following this thread for recs. Thanks for posting OP!
[m33qk2q] (score 2, diepte 0) I wear Nike Air Zoom for walking my dog and then Archie’s thongs for any other walking.
[m33tv2p] (score 2, diepte 0) Merrell I like the trail gloves and jungle mocs.
[m38hd87] (score 2, diepte 1) Those are my go to as well! Ghost 14s I think.
[m3eebc9] (score 2, diepte 1) Brooks are the best! I have a pair of Ghost 15 and a pair of Revel 6.
[m33utai] (score 2, diepte 0) Ziera shoes… after 2 foot surgeries my podiatrist recommended them and I’ve never looked back.
[m33ux83] (score 2, diepte 0) Honestly my comfiest shoes are my Merrells. They are classed as a walking shoe, but look like chunky trainers. Pop some gel orthotic insoles in and they are even better.
[m33yg11] (score 2, diepte 1) I too wear converse high tops. The comfort ones. Love them and got four pair in different colors lol. I have RA and fibro
[m38ir05] (score 2, diepte 3) Yes! I bought a couple of pairs this summer and love them! The soles are like an inch thick! I also love Dansko’s and I recently discovered SAS shoes. Now, they aren’t super stylish, but they have great support and are really comfortable AND they come in Narrow, regular, and up to WWW widths, and their wide is wider than normal shoes. I also have a couple of pairs of Skechers that are comfy, but I don’t rely on them if I have to be on my feet all day. Those days I strictly rely on my Danskos.
[m340iz9] (score 2, diepte 0) Orthofeet
[m343fwl] (score 2, diepte 0) Supportive shoes w arch support snd not flat shoes
[m344gvr] (score 2, diepte 0) Sketchers ! Specifically the Jammers. They're the only shoe I've been able to wear for an 8 hr standing shift without gel inserts
[m344x5u] (score 2, diepte 0) Sketchers
[m347iqj] (score 2, diepte 0) Any type of wide toe box, bare foot minimal shoe was a game changer. Throw in a foam or insulated insert (no arch support) and it's heaven. Mind you, takes about a week to get used to them. Xero's are way too pricey for me. I am on SS, I go with Whitin and such and love them.
[m34af70] (score 2, diepte 0) Extra wide New Balance.
[m34d224] (score 2, diepte 0) I like New Balance shoes for comfort.
[m354hd9] (score 2, diepte 0) So, previously, I had a pair of Nike Infinity that were amazing. But, they've recently changed their react foam and their upper material, so they don't work for me now. But still, I mention it because it might be great for others. 

I ended up getting Brooks Glycerin this time, and so far, they've been great. Before I found the Brooks, I tried on cloud for a few days. Let me tell you, they were amazing, but the uppers on the left foot were rubbing the top of my foot, no matter how I laced them. I was very sad because other than that, they were so comfortable. They're definitely worth trying since everyone has different feet. I do plan to try them again next time I need shoes to see if there's any with a better fot for me.
[m374psp] (score 2, diepte 1) I was going to mention Vionic! I found them this year and they’re amazing if you have high arches too. I’ve never had enough arch support in my life, buying ortho inserts too (at the store, not $400 custom). There was no break in period for me with these and I adore them. I’m going to buy a 1/2 size up next time though.
[m375n2c] (score 2, diepte 2) I’m saying! Even the heels they make I can wear all day- though I admit my legs hurt the next day, but still leaps and bounds better than any alternative I’ve found especially for business and dress shoes when I can’t wear my birks or sneakers.
[m36ugri] (score 2, diepte 0) I have fibro and osteoarthritis in my spine and I also work at a shoe store as a manager . I stand for about 10-12 hours a day in my NB 530s I also love my Nike vomero 5s those have been my favorite as of lately. Anything else hurts my feet after 3-5 hours of wear.
[m351gvg] (score 1, diepte 1) I just shared about these lol! They are so much better for me!
[m37p1dm] (score 1, diepte 1) I actually wear the Xero hiking sneakers that have some cushion in them, so not 'barefoot' technically but still zero drop and very light and flexible. I have super high arches so I use Power Step insoles in them. This has allowed me to work a demanding physical job on my feet all day and not have any pain from doing so! I haven't tried Orthofeet yet but I want to because it looks like they are also offer padded zero drop shoes. 

If you are wondering why I go for a zero drop shoe at all if I need cushion and arch support: I have bad posture, have been very lordotic since puberty, and used to have a lot of low back pain. Also some scoliosis. I found out through a lot of PT and trial and error that a shoe with a heel higher than the front forces my pelvis forward and reinforces my bad posture and pain. Wearing zero drop shoes means my pelvis and hips are not forced to rotate forward as much and my back pain disappeared. 

I'm still working on improving my posture because there are still some other issues, zero drop shoes aren't a magic posture fix, but it was a change that felt magical when I started wearing them because of how much better I felt. Hope this helps someone else out there!
[m36r45l] (score 1, diepte 2) I think they do make wide ones! I can't say for sure or if it's a recent development, but I do remember seeing some.
[m3aofpo] (score 1, diepte 2) They definitely make wide sizes. I ended up buying wide men sizes instead of women sizes. Men sizes are slightly wider by default, and then some styles have actual wide sizes. I bought them from HOKA's website.
[m33t3po] (score 1, diepte 0) I got a pair of Hey Dude Wallys a few months ago for half of store price on amazon. They've been pretty great for casual use. Little in way of support, but very light and comfy
[m33tule] (score 1, diepte 0) Hey Dudes are really light and comfy.  I wear fleece lined knock off crocs from Amazon at work.  They don’t have all the holes in them.  I originally got a pair to walk my dog and then started wearing them to work.
[m33wh2u] (score 1, diepte 0) I've found wearing insoles in my shoes and slippers helped me the most. Then only wearing shoes with thick soles for outside walking. I tend to buy work boots for walking my dog as they have thick soles and some ankle support. I miss the days where I could just slip on a pair of casual summer shoes.
[m34n510] (score 1, diepte 3) Me too
[m3eepoz] (score 1, diepte 4) I wear my Dansko clogs if I am going to have to be on my feet for quite a while but not doing a lot of walking. For instance, if I'm doing something in the kitchen.
[m33xv48] (score 1, diepte 0) Most people think they're ugly but fila disruptors have been my go to for years!
[m340u49] (score 1, diepte 0) I wear the Nike air max TWs almost every day. They are incredibly comfortable
[m34271m] (score 1, diepte 0) Hoka Bondi 8
[m342e9y] (score 1, diepte 0) ASICS brand ~ I can walk all day in them.  They also work for me because they fit below my ankle bone!
[m342lea] (score 1, diepte 0) Depending on your preference and needs. If you need a firmer one, many suggested HOKA

I personally prefer cushioned, light, and still maintain the shape well. I find sketchers fits me best..
[m34610b] (score 1, diepte 0) I bounce around tremendously, sometimes I’ll even bring changes of shoes. 

I’ve enjoyed saucony (a discontinued model), asics (gt-2000), right now I’m in a brooks shoe that I hope they make forever. 

But I mix in a pair of Olukai flip flops, ancient chocos sandals or straight up barefoot if I can. For me it seems the constant same spot pressure or gait  from the same shoe is what causes a lot of discomfort. And by mixing it up, things hurt less by the end of the day.
[m347l1t] (score 1, diepte 0 OP) Ok I have to go to bed but I’m super grateful for the responses and I’m going to make a list tomorrow and start look into these suggestions. So many different brands to check out! Sounds like I may have a good chance of finding something that i even like how they look given the variety of options I’m seeing listed.

Yay thanks my fibro friends!!!!
[m36ii9c] (score 1, diepte 1) It it’s warm weather, Birkenstocks all day, every day! Otherwise, Dansko, Taos, or Vionic.
[m34a3wb] (score 1, diepte 0) I absolutely love the quality, the comfort and the fit of The hoff skyline sneakers (and I have two of their other models too and they are both wonderful too).

https://thehoffbrand.com/en-nl/collections/zapatillas-mujer
[m34e3fp] (score 1, diepte 0) For some reason I have only been able to comfortably wear Adidas sneakers. I think it’s because they’re softer around the ankle than other brand sneakers. I also really like the way they look which is helpful!

For flip flops I can only wear Havaianas. They’re well cushioned and have a lot of grip; I’m quite clumsy and tend to fall and these put me at the least fall risk. I live in Brazil so these are plentiful here.

Thjs post has me thinking about trying insoles or braces again though. My ankles roll in when I walk (probably why the softness of Adidas work actually) and while I did insoles as a child, I only did them for a brief time for some reason? My parents were sort of lackadaisical about my health so 🤷🏻‍♀️
[m34iu5c] (score 1, diepte 0) The best shoes I have are the Brooks Glycerin 21. They help SO much.
(42 reacties met lagere score weggelaten)

=== THREAD 1j3ksgy ===
SUBREDDIT: r/diabetes_t2
DATUM: 2025-03-04  SCORE: 17  REACTIES: 56
TITEL: I am legit scared to do anything normal because I don’t want to hurt my feet. What’s happening to me 😭
POST (source_id=post):
My health anxiety has ruined me this past winter. I feel safe and in control at home. I can't risk injuring my feet. I'm scared to take off my sneakers. I am quitting hiking. I'll only walk. I do not plan on going outside this summer. 

The fact I already know what my death certificate is going to say is so depressing as well 😔 

Why can't I just be normal?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mg1090b] (score 58, diepte 0) It might be helpful to look for a therapist specializing in health anxiety.
[mg0ys1h] (score 30, diepte 0) Do you actually have issues with your feet and slow wound healing, or are you just panicking over what might happen some day?

Go hiking.  Wear supportive footwear and good socks.  Check your feet afterward.  

I also lotion/check my feet after I shower every day.  Your foot won’t fall off overnight.

Exercise is good for managing diabetes. You can live your life even with diabetes.
[mg188om] (score 22, diepte 1 OP) I am. I actually, just got off the phone with my insurance company and they’re going to send me some resources.
[mg15vnl] (score 19, diepte 2) Yeah but sitting at home and not moving will make your health and diabetes worse.

You have no idea what you will intimately die of.  You might die tomorrow by tripping over your cat or choking on a peanut or by a freak gas explosion or by an airplane falling on your house or…or…or.

You might die in your bed at 103.
[mg13fea] (score 12, diepte 0) I was paranoid about my feet for a while, but my doctor said it's only a concern if my levels are out of control long-term. She still checks them every year, and I do take normal precautions, but I don't go overboard.
[mg0zpz5] (score 11, diepte 1 OP) I’m getting a medical pedicure tomorrow. I don’t think I have issues but just the possibilities are wild to even think about.
[mg18dwk] (score 10, diepte 3 OP) I went for a walk today. In my neighborhood. 

Treadmill in the basement too.
[mg18flh] (score 9, diepte 0) If it helps to ease your fears — My BS hasn’t been under control in a long time. In that time, I’ve broken a toe and had numerous scratches, bumps, bruises, etc. My feet are still complete (even though my poor toe will never be straight again). I trim my own nails and occasionally use the pumice stone when they get to feeling like hooves. So far, so good. 

Everyone’s experience and body is different, so I’m not saying AT ALL that it’s okay to be as negligent as I have been. But unless you’ve got some wild foot action going *and* you are eating sugar like crazy, I wouldn’t let it stress you out or change your usual activities. Hiking is a great activity that will keep you healthy!! Get back to it!
[mg14shv] (score 8, diepte 0) I get my feet checked every year by a podiatrist. She checks the blood pressure in my feet, tests for nerve damage, looks at general foot health. I check my feet every night when I go to bed and also apply lotion after my shower. My feet are in excellent condition. 
If you get your sugars under control, exercise and monitor your feet, you minimise the risk of gangrene. My podiatrist’s advice is to always wear well fitting shoes so you don’t get cuts or blisters, reducing the likelihood of infection. 
Don’t panic. Do the best you can to look after yourself.
[mg18vdo] (score 7, diepte 2) That sounds like a good first step. I hope you get to feeling better about things soon.
[mg2z2yy] (score 5, diepte 0) My dad was in your position.  How he copes:

- Wears house shoes around the house unless he’s in bed or showering.
- Wears good shoes outside the house.
- Inspects his feet twice daily.

He has found wounds on his feet three times in ~15 years.  He has always caught them soon enough that they’re not an issue.  He’s caught two infections very early as well and gotten antibiotic treatment for them quickly.

Following his regimen, he’s gained the confidence that he can live a 99% normal life as long as he keeps to his regimen and takes care of his feet.

By his age, his dad had lost both legs up to the knee.  My dad’s feet, other than losing sensation, are in really good shape and he should keep them for the rest of his life (he’s in his late 60’s).

It’s ok to be paranoid.  You can overcome it with planning and time.
[mg19i0b] (score 4, diepte 2) No need to think that to be honest. Not every diabetic develops problems with their feet, my doc sends me to a podiatrist twice a year, insists on a good dental clean twice a year and focuses on my 3 month bloods. If your levels are stable and you keep an eye on feet and teeth you have very little risk more than the average person.
[mg1470q] (score 4, diepte 2) That’s really a tough spot to be in mentally. The good news is that if you want to avoid problems with your feet you can do the things you’re stopping yourself from doing. Hiking is such great exercise and the more you do it, the less likely you’ll have problems. Sitting at home sounds like a recipe for disaster.
[mg1omp3] (score 4, diepte 6) So, what do you want then?  This thread feels like you going "Poor me.  Pity me."  But, in other threads you're looking for actual advice.  The thing is, I get both.  There are days where I feel like shit and just want wallow and other days where I feel like swinging a hammer at my problems all day.  I think it's important to be honest with yourself though, so... what are you trying to accomplish by posting this?
[mg18yjs] (score 4, diepte 1 OP) Thanks. That helps. I can’t wait to start therapy.
[mg2ovkg] (score 4, diepte 0) If you can feel your feet, no neuropathy, and can inspect your feet for injuries daily, you don't have anything to be overly concerned about. I have been type 2 for 20 years and still go barefoot on occasion.
[mg3wexc] (score 4, diepte 0) At 5.5 or even 6.3 A1c, your anxiety is a bigger problem than your diabetes. I have both but take a medication that reduces anxiety. I had worse effects from anxiety than diabetes. Anxiety affects mood, relationships, sleep, work, activity levels, stress level, joy, and zest for life among the many other anxiety symptoms. Talk with your primary care doctor and ask for a trial RX for anxiety.  After a few weeks, you will likely be amazed at feeling like a weight has been lifted off your shoulders. You won’t regret it.
BTW-chronic intermittent stress from anxiety can actually raise your A1c.
[mg1lusx] (score 3, diepte 2) I hope the medical pedicure will feel nice and help you feel good about your feet. It sounds like you are on the right track with taking walks and owning a treadmill. I want a treadmill or a stationary bike for bad weather days. Anyhoo, wishing you continued progress, a good appointment, and calm regarding your feet!✨
[mg1fe4r] (score 3, diepte 2) Then what are you worried about? Your A1c isn’t some fantasy number that gives you feelings about how you’re feeling - it gives you information.  I know that everybody’s different, but when your A1c is that low, you’re not gonna run into a lot of the issues caused by worsened circulation.
[mg1iif3] (score 3, diepte 4) Seek therapy.  Nobody here can give you the advice and strategy that you need.
[mg1qpb3] (score 3, diepte 8) Don't be sorry.  "Knowing I'm not alone" is a valid reason to reach out into the void.  I will say that your feet and healing are probably not your issue and I wouldn't worry too much about it.  The anxiety, depression, and fear is where I'd look.  Best of luck :)
[mg19rku] (score 3, diepte 2) It’s a terrible disease for mental health. I think that’s something a lot of non-diabetics can’t understand. We are always wondering what will make it worse, make it better, when x symptoms will start, etc. And since everyone’s experience is so freaking different, there is no way to know exactly how to help it. 

Therapy will help, I hope. But please don’t let the fear keep you from the activities that *will* help you!
[mg1b5ps] (score 3, diepte 0) You only need to worry about getting a wound. Diabetics don't always heal very fast. My A1C was high in December due to insurance and not getting my medication. So I just take care of any wounds very well. If your A1C is not too high, you shouldn't have to worry.
[mg1tqad] (score 3, diepte 2) I go to my regular place.   They’re clean.   I still my dr for checks once a year and my blood sugar is very well controlled.
[mg1pijw] (score 3, diepte 0) Exercise is actually better for your circulation/feet. As someone else here said, just keep an eye on your feet and take care of them. The dr will routinely check them for any loss of feeling. You have your A1C to a great level. Live life !
[mg3ewwx] (score 3, diepte 0) Unless your sugars are wildly out of control all the time you’re fine!! The horror stories we see are people who ignore their Drs, don’t  take medicine and eat like crap all day.
[mg44krj] (score 3, diepte 0) Live your life. I had serious foot cracking/pain/infections before diagnosis. After diagnosis I got serious about my diet and health, lost a shit ton of weight, and all of it has gone away, from high blood sugar to foot problems. When I go to the beach I walk around barefoot. I wear shoes/flip flops 100% of the time if I’m outside but 95%+ of the time in my own home I am barefoot on my tile floors. If you have your shit together and are living a healthy life now I think you’re fine.
[mg0y0kk] (score 2, diepte 0) Do you already have neuropathy in your feet? I feel like I got a different message from my wellness team.
[mg159oj] (score 2, diepte 0) Yeah I was like that too at first, but I've gotten my feet hurt pretty good a few times already and haven't had any issues from it. Matter of fact, haven't had much issue with slow healing or anything like that? I know not everyone is the same, but being diabetic doesn't automatically mean you're gonna get a toe chopped off if you so much as get a papercut on it. It's more if you're sugar is out of control for a good while that you'll see issues arising.

As long as you're keeping your sugar under control and take it seriously, you shouldn't really have to be too worried about it. It's mostly if you develop neuropathy or circulation issues that you should be concerned, from my understanding.
[mg1867p] (score 2, diepte 1 OP) 5.5 in January.
[mgafg4j] (score 2, diepte 1) Hahah I must have been uncontrolled for a awhile before diagnosis. Blisters, dropped a 2 litre pop bottle on foot, athletes foot, in grown nails. I was still okay. Now I know what to look for as mom had issues but not till later on in life after having it forever. So OP if you see this it will be okay. Just pay attention to your feet and keep your numbers good and you’ll be good :)
[mg1o5uv] (score 2, diepte 0) You can pry my pedicures from my cold dead hands.
[mg1qhj3] (score 2, diepte 1 OP) Is there treatment for lost feeling or does that mean people just need to be more careful?
[mg21v6g] (score 2, diepte 2) I think the treatment would be physical therapy in conjunction with getting your diabetes under control. You seem to have it very well under control which really works in your favor. My numbers are higher than yours and I’ve had no foot issues, play tennis, hike. I think you’re in a pretty good position right now 🙂
[mg2czow] (score 2, diepte 0) Is your diabetes well controlled? And how is your circulation in your feet? Have you had issues with healing wounds due to circulation?

I can't answer your question but I hope my questions will help us all discuss. I would not say that I have anxiety to the degree you do, but since I had a grave incident related to my diabetes and spent time with people who were suffering late term effects, I think about it more than ever. And I take good care of them now.

I used to have beach foot... soles of leather because I always went bare foot if I could. When I got home from the hospital I put my zories (flip-flops) in the back of the closet thinking they would never come out. I wear socks always and shoes if I leave the house at all. I think I could wear the zorries but I have diabetic neuropathy. So I have to wear something because a single grain of rice shoots bolts through me if I step on it. But my circulation is alright. I do heal slower but I do heal. 

Tip that may help you, I found beach slippers to be a good compromise. They cover and protect the foot, have a rubberized sole so they help with traction, rinse and dry to clean or toss in the wash, are priced under $15 and come in a variety of colors and sizes. Even for me with my Sasquatch feet.

I hope you manage your health anxiety better, soon. I went thru a long period of health worries beginning in 2021 and finally feel ok. I am the best me left of what's left of me. Try for that, friend.
[mg2mv08] (score 2, diepte 0) If you don't have foot problems now, try not to worry about them happening.  Continue hiking etc and enjoy life.  Just check your feet when taking a shower to make sure there's nothing out of the ordinary happening.

I'm barefoot any time I'm at home and often walk barefoot on the beach so my feet occasionally get cut or blisters.  I just make sure to clean and monitor any cuts and take it easy until they heal to reduce any risk of infection or further damage.  Cut on my foot?  I'll wear a sock for the first few days so the cut can be protected while it starts healing and won't go to the beach until it's fully healed.

This despite my A1C being higher than yours, 6.8 at my last checkup, down from over 10 a year and a half ago (had been off meds for 2 years).
[mg7ihsv] (score 2, diepte 2) Lexapro. But talk with your doctor because some medications are more effective for some than they are for others. It’s a trial and error process. I had Type 2 diabetes for over 25 years. It’s manageable. I have neuropathy from time to time but take nerve medication for 2 or 3 nights until it goes away. I even had double knee replacement and other surgeries and healed with no problems at all despite being diabetic for years. I hope this helps anyone who needs support.
[mg6whpl] (score 2, diepte 0) I was super concerned. I work outdoors a lot. One day I put a nail in my foot and freaked out. Cleaned it up, it healed, and I am fine.

You want to avoid injury but it's really only a problem if it isn't properly cared for AND you have issues with getting injuries to heal.
[mg2i9n3] (score 1, diepte 1) “Your foot won’t fall off overnight.” I can’t stop laughing at this line. 🤣🤣🤣
[mg17h3l] (score 1, diepte 0) What’s your A1C?
[mg1iv5c] (score 1, diepte 5 OP) I am but I feel like they don’t care. 

And it’s just an hour a week.
[mg1qapr] (score 1, diepte 7 OP) Just gathering insight. Knowing I’m not alone helps. That’s all. 

Sorry.
[mg3fey4] (score 1, diepte 4) My Dr would say that’s still under control. You should seek therapy because all this anxiety will cause more issues than your controlled diabetes.
[mg1q6nv] (score 1, diepte 1 OP) Do you go to a medical place or a typical nail salon?
[mg22y7y] (score 1, diepte 3 OP) Good to hear. 

What’s your numbers at?
[mg2n5lo] (score 1, diepte 1) >I have diabetic neuropathy. So I have to wear something because a single grain of rice shoots bolts through me if I step on it

I always heard diabetic neuropathy meant you lost feeling?  Or is that when it's more advanced?
[mg2rpzp] (score 1, diepte 2) It's the worst 'foot fell asleep in the barbeque' feeling. Mine is complicated by a grave spate of severe sepsis. It feels like I am walking with my feet wrapped in bubble wrap, but not in a good way.
[mg2ps68] (score 1, diepte 1 OP) Yes controlled. 

I did have a few bad meals last year but my A1C has never been back in the official diabetic range since diagnosis. 

I try my best but I was very depressed last year. Long story. 

Also…I had/have plantar fasciitis in my left foot so that freaks me out sometimes. 

Glad you’re okay!!
[mg2oio8] (score 1, diepte 1 OP) They told me under 7 was the goal. 

Is that still true?
[mg5jwfg] (score 1, diepte 1) Can I ask what medication you take that's been helping? Mine doesn't seem to helping me much anymore at all.
[mg5j9l6] (score 1, diepte 0) I've had D for a few years and my feet are fine!  In fact, I think I'll hop on the treadmill right now!
[mg5od8k] (score 1, diepte 0) I see a podiatrist every year. One thing they tell me to do is wear close toed shoes. My feet run hot. I never wear close toed shoes except once in a bluemoon, not even in winter in 32 degrees weather
[mg1g5ww] (score 0, diepte 3 OP) Well. It was 6.3 before that. SMH.
[mg1g9oe] (score -1, diepte 3 OP) Well. It was 6.3 before that. SMH.
[mg0yf07] (score -8, diepte 1 OP) I don’t think so. I had plantar fasciitis this year though but physical therapy really helped. 

I just have to accept that I’m cooked either way.

