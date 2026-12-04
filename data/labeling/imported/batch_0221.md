# Label-batch batch_0221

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
Schrijf het resultaat naar `batch_0221.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: lakrk0, bvl5pq, 1g9n41i).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD lakrk0 ===
SUBREDDIT: r/diabetes
DATUM: 2021-02-02  SCORE: 19  REACTIES: 49
TITEL: Hot burning feet
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[glojcnr] (score 12, diepte 1) I think you should take him to see a doctor.
[glokaos] (score 10, diepte 0) Obligatory, not a doctor, not medical advice

Is the redness warm to the touch?  Possible infection?  Is he feverish, do anti-inflammatories effect it at all? AFAIK neuropathy doesn’t present visually.  Example, you shouldn’t be able to feel the burning sensation when you touch his feet.
[gloitdn] (score 6, diepte 0 OP) Husband diagnosed as a type 1 diabetic back in mind November of 2020. Diagnosed with neuropathy beginning of January 2020. First week of January complains feet start to feel hot and pressure pain. Sometimes can’t bare to walk on them - has to crawl to the tub to soak them in cool water. This is one of the only way he find relief. He keeps them elevated and cool most of the day - has not slept under a blanket since mid January from the weird feeling. It is progressively getting worse and worse. Does anyone have any idea what this is?? Has also developed a rash on ankles (I think it’s from soaking in cool water and then not putting on lotion after - but lotion clogs up his pores and makes them heat up quickly). Please help. It is agony for him.
[glosd1g] (score 6, diepte 3) Might be worth getting dermatology's input as well
[glot944] (score 6, diepte 0) Not a doctor, not well educated in diabeties yet either. I was diagnosed T1d 1 yr ago, my first two months I had major adverse reactions to the type of insulin I was first prescribed. After many calls and being told to keep in range, staying in close to range as possible and being miserable I finally got my insulin reduced and changed. My odema stopped within a few days and all my symptoms were gone in a few weeks all together.
Maybe try to find out if it is a reaction to the type of insulin, all I can really say is just stay diligent and keep trying to find something that helps. Hopefully something works for yall soon.
[glor049] (score 3, diepte 1) Any new medications or meds recently started? I get an odd allergic reaction with a few meds that my feet swell, get hot and itch. Just check and be sure it isn’t an actual allergic reaction. Look at anything new from meds, lotion, fabric softener and such.
[glomp7s] (score 3, diepte 1 OP) When the redness is present it is warm - but it does not always look like this. We have tried aspirin and it worked at first - but now it seems to cause it to flare.
[glorwhq] (score 3, diepte 0) Also not a doctor, but have experienced something kinda similar.  As I'm certain you know, a diabetic's feet are sensitive to everything life has around you, because we're awesome like that.  Have you tried anything antifungal?  

Granted, I do not know the timeline since this began to happen to you, but I had a fungal infection as a kid that lasted for a few weeks around my toes before needing additional help.  Not trying to cause alarm, but if you haven't factored fungal infection as a probable cause, it may be worth a trip to a local shop and pick up some cream.

Good luck, and whatever it may be I hope you resolve this soon.
[gloswff] (score 3, diepte 0) When I zoomed in on the photos, the feet in particular the left one looks like there are burn marks. My guess is an allergic reaction to something. It can be from foods, medicine, and even fabrics worn, etc..

Also it looks like winter dry skin that diabetics often get on their feet and hands during the cold winters. If left without lotion and moisturizer the areas become irritated and look like the photos almost.


Get a 2nd, 3rd opinion from different podiatrists, because the one you went to didn’t seem like much help. Also perhaps get an allergy test. 

I hope your husband gets this taken care, best of luck!!
[gloulpr] (score 3, diepte 0) This looks similar to gout to me. Gets incredibly ref and hurts to even have air blow across it. family members who deal with gout said the same thing when I showed them the picture and your description. I don't know muchore about it other than what family tells/shows me. I wouldn't rule it out completely though. Good luck figuring it out.y husband and I hope he gets some relief as that looks miserable for him.
[glow0wb] (score 3, diepte 1) Gonna weigh in on this. My doctor thought I had gout in my foot a while back. It was red, warm to the touch, swollen (his don't look swollen really though), and hurt like hell at all times. We started treating it for gout but nothing got better. Went to a podiatrist and she compared x-rays with the other foot (which was completely fine) and determined it was charcot arthropathy. Basically the joints were trying to separate. If his were swollen I would say it might be that. Worth checking out anyway.
[glojsdj] (score 2, diepte 2 OP) Thank you - he has been seen by an endocrinologist, his GP & and podiatrist. Endo and Podiatrist say it’s neuropathy and his GP is so confused and at a loss for what it is. Said it could be Erythromelalgia.
[glp1lhd] (score 2, diepte 4 OP) Thank you! We have that scheduled for tomorrow morning!
[glp1pnl] (score 2, diepte 2 OP) He just started new vitamins because he was deficient in some - and I just checked a bottle and it was expired. I bought it from the doctors office directly - do you think it could cause this? He was just started on gabapentin and tramadol for the pain this past month.
[glp02br] (score 2, diepte 1) I also have neuropathy, but not quite this bad. I was at first prescribed with Gabapentin and I couldn't even sleep at night, no matter how much they increased my nightly dosage. I started taking Amitriptyline after some time and it's actually bearable.

Obviously you should speak to your doctors and follow their guidance, but I suggest you propose trying a new medication for neuropathy and see if it helps.
[glqv96a] (score 2, diepte 2) Are you by chance taking niacin? Niacin causes a severe flushing reaction in me. There are formulas with enzymes to help the intolerance if it's related.
[glp21zn] (score 2, diepte 1 OP) Thank you! We haven’t tried an anti fungal yet. But it’s on the list. We are seeing a dermatologist tomorrow - so I am hoping they can help us figure this out too.
[glp2e3z] (score 2, diepte 2) Look into diabetic lotions, there are at least half a dozen choices at any pharmacy/online store which may fix the inflammation. 

Also the podiatrist should be able to recommend or prescribe lotions for your husband’s needs.
[glp3yew] (score 2, diepte 5) Any time. Stress is the biggest enemy of a diabetic. It's hard to deal with sometimes, but you all can do it.
[gloxfij] (score 2, diepte 0) ouch
[glp2arb] (score 2, diepte 1 OP) Same.
[glp4qrp] (score 2, diepte 1 OP) Podiatrist didn’t think so because he doesn’t get the cold feet with no blood. Just the opposite
[glp7pa2] (score 2, diepte 0) Not a doctor, not medical advice.

Do you live somewhere with cold winters? Is he walking around the house barefoot/with socks only?

My wife, a very well controlled T1D, had something similar (warm feeling, pain and inflammation) but limited to her toes. Only appeared during winter. We figured that it might be some cold damage exacerbated by lower blood circulation. Seems dumb/counter-intuitive at first, but I convinced her to wear warm slippers at all times and it actually went away pretty quickly. 

Do continue to try to get second opinions. Perfectly competent healthcare professionals are often very badly equiped/trained for diabetes-related issues like this one.
[glp7w34] (score 2, diepte 1 OP) This is very interesting! We do live in a pretty cold climate. But even more than that he has been keeping his feet extra cool by sleeping with the fan open and a fan on them. He won’t cover them with a blanket. However he feels like whenever they get warm (even in the shower) they get really painful and hot. But we could be pushing his feet the wrong way by keeping them cold. Definitely something to look into. Thank you!
[glpe0ow] (score 2, diepte 0) I'm so sorry  :( . get well soon, god give healing.
[glqc7lj] (score 2, diepte 1 OP) Thank you - we’ve seen a few doctors. Luckily they don’t look like this all the time. Just during a flare up. But they are constantly red.
[glp4wsx] (score 1, diepte 3) It could be any of the three. Check with the dr on rotation how to check. So for example if you pull gabapentin for a few weeks and it leaves he’s allergic to gabapentin. Vitamins in general tend to be fine until they start adding herbs and other things. Think things like bee pollen, echinacea and such. They are meant to last past the expiration. But there are some supplement interactions. Stevia for example I can only have in very small amounts. Just an FYI it’s best to add one new item at a time but that doesn’t always work.
[glp1tb3] (score 1, diepte 2 OP) I’ve heard of amitriptyline - did you have any similar symptoms to him? Like hot feet? Thanks for the recommendation - anything helps at this point!
[glp64t0] (score 1, diepte 3) I would describe my neuropathy as a sudden and sharp pain, kinda like a needle or electricity. I feel like I remembered my feet feeling pretty burnt, I was actually worried I was burning them because of how frequently I would take really hot showers (it was my only way to relax). It was miserable, I felt like I was going crazy.

It's been about 5 months since I've been on my medicine, so I cant remember exactly what it felt like. I don't wanna mislead you into believing that new medicine will definitely work or my medicine specifically.

My doctor was gonna have me go to neurology if the medicine didn't work, which I believe would be a way to confirm I actually have neuropathy.
[glpuvz5] (score 1, diepte 1) I have neuropathy pain as well as general pain in my legs more likely due to post-thrombotic syndrome and not type 2 (my A1C is not that high) and when on a recent visit to my son’s podiatrist I asked if there was anything to help with the pain and tingly feeling. He said vitamin b complex. I started taking that around the same time I cut out all alcohol (because that caused fluid retention making the pain worse) and I have not had to use a walker since. I am not sure if it will help your husband but it is something to run by the doctor.
[glp1zyw] (score 1, diepte 1 OP) It was actually a rash/really dry skin. But it totally could have been a reaction to something. The problem is any moisturizers we have tried have instantly inflamed his skin. We def will go get more opinions because it’s just not right.
[glp2lj4] (score 1, diepte 3 OP) Thank you! We have the gold bond diabetic lotion and the Cerave diabetic lotion and both seem to still make him react. But we will ask his podiatrist for recommendations. We also are going to see a dermatologist tomorrow - hopefully they can help too.
[glov9zw] (score 1, diepte 1 OP) That is very interesting! We wondered about this. What insulin was it?
[glp29ge] (score 1, diepte 2 OP) We will definitely check this out. He had some major swelling but elevating and doing calf raises seems to help lower it.
[glp32mf] (score 1, diepte 3) Yes do that. If that's the case, all my treatment entailed was wearing a support boot for a few months so they could heal without putting pressure on the foot, then I got a fitted brace to wear afterwards that cradles the arch. The doctor told me that where the joints were trying to separate it would have collapsed the arch, so the brace is there to make sure normal walking doesn't do that again. 

It's been nearly two years now since I first got the boot. It doesn't hurt any more, its not as swollen (still moreso than the other foot for some reason), and not red. However, when I have a bad day with my blood sugar I can absolutely feel it in that foot. This past holiday season, with all the feasting and whatnot, I had more than a few days with higher numbers. It started to hurt again at that point, but I backed off and became more vigilant to keep it under control. 

Best of luck to you both. Better to get it fixed early if that's what it is. And tell your husband that diabetes isn't the end of the world. We may have it harder than some, but it's totally manageable and when we do well with it is just us proving how awesome we are lol.
[glp3pv2] (score 1, diepte 4 OP) Good to know! We are definitely trying to figure this out as quickly as we can as the pain is just so debilitating. 

We have just noticed that it seems the pain and heat and swelling really seems to happen whenever his blood sugars are rising. We try to keep him
In tight control - but the stress is so hard to control. 

Thank you for all your kind words and help! It really means a lot knowing there are more people who have dealt with something like this.
[glp27be] (score 1, diepte 1 OP) Thank you! The weirdest part about his feet is at one point the left can be totally normal (slight redness/discoloration) and the right can be swelling and looking red/purple. And then it just switches. Or the best time both are all inflammed. It is so inconsistent
[glp2b4i] (score 1, diepte 1 OP) Yeh.
[gloxw4k] (score 1, diepte 0) Is he allergic to insulin?  Hope not, but....
[glp2ahc] (score 1, diepte 1 OP) It’s definitely something I’m looking into....
[glqlc6s] (score 1, diepte 2) Man, I hope you find the answer soon. I get some bad itching on my lower legs and I couldn’t fathom that turning to burning. Good luck!
[glp45jy] (score 1, diepte 0) They ruled out Raynaud's disease?
[glp5fc7] (score 1, diepte 0) I had something almost identical years ago. Went to dermatologist, had allergy testing done, and turns out I was allergic (or rather developed an allergy) to disperse dye. As in, my socks and shoes. The looser fitting clothes didn’t make me break out as bad as shoes and socks, as the latter are tighter fitting and hot and moist throughout the day. I also found out I was allergic to propylene glycol, which is in many lotions and creams.
[glp6887] (score 1, diepte 1 OP) Good to know! He has only been wearing sandals when he goes out - but it could be in something else for sure. We will definitely ask for allergy testing.
[glq1q6m] (score 1, diepte 0) Those feet are looking pretty gnarly. If you haven't seen a doc yet, I definitely would make it a priority.
[glq877j] (score 1, diepte 0) Sorry to hear he has this going on.... I saw below someone mentioned an allergy test that was going to be what I would look for next. God bless and hope for healing soon!

  
**not medical advice \*\*\***

Sounds dumb, but if I were him I would be willing to try anything at his point, guided breathing has some promising results for inflammation relief of some kinds. Not sure if it would help him or not but maybe worth a shot..  
[article on anti inflammatory](https://www.wimhofmethod.com/natural-anti-inflammatory)  
[Guided breathing session - 11 mins](https://www.youtube.com/watch?v=tybOi4hjZFQ)
[glql3l8] (score 1, diepte 0) I get this in my feet, hands and head. It. Is. AWFUL. I'm type 2 and my doctor chalks it up to neuropathy. If I do chores around the house for a bit, I get hot and it sets it off. If I go out and walk a fair bit, it sets it off in my feet. If I take a hot shower, it sets it off. If my feet are covered up very long, it sets it off. I take gabepentin daily as well as vitamin B, doc says it helps to repair nerves. Nothing really helps though, except ice packs and keeping a fan on me.
[go9g557] (score 1, diepte 0) You could investigate autoimmune issues. Erythromelalgia can cause this and so can MCAS and can both be secondary to diabetes. Also POTS can cause this appearance because it can cause blood to pool, generally should improve if you lie down if it's POTS. MCAS would explain why aspirin aggravates it too even though it helped at first.
[h1omn3j] (score 1, diepte 0) Erythromelalgia
[glp1oqg] (score 0, diepte 0) hurting me alot...i cant watch it

=== THREAD bvl5pq ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-06-01  SCORE: 12  REACTIES: 48
TITEL: 3 moths walking in Vivobarefoot. My feet hurt like crazy.
POST (source_id=post):
Hi everyone.  
I have searched both here and on Google, but have yet to find answers.  

I have very wide feet at my toes. My feet are shaped like the shoes from vivobarefoot, and I love not feeling like my feet are squished together as they are in most other shoes I have owned in my life.  

However after 3 months of walking in my Vivos, my feet are still super sore.  
I haven't even walked much as in to and from my studies and randomly around campus - it's not hours and hours on my feet and I sit still most days besides from when I'm getting coffee and stuff.  

My knees and heels are fine, the pain is in the front of the feet as well as the arch.  

Is this normal? Do I just have to tough it out until I feel light as a feather like all the stories I read about minimalist shoes? Should I get some transition shoues, and if yes, what kind of shoes?  

tbh I don't really care about the no coushioning, all I want is that wide toe box. Have looked at various brands, and have worn the Nike Free 5.0 and found them amazing but they don't make them anymore.  

People also say that New Balance has models with wider-than-usual toe box, like the minimus, but that looks to be the trail version only.  


Any help and tips would be much appriciated!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[epqkbbj] (score 11, diepte 1) Not sure I understand your logic. Shoes have only been around a small portion of humans existence and on top of that most of the time humans have had shoes, would be minimal. 

The whole cushiony shoes with soles really only came about in the more modern era. 

One thing people tend to forget when switching to barefoot is that you have to retrain other sections of your mobility chain. Just getting minimalist shoes isn’t going to fix anything. You also have to work on you hip positions and be conscious of which muscle groups are being activated. 

I say this because I’ve been wearing minimalist shoes for over 5 years but have been developing knee issues. Just recently started physical therapy and found out I have trouble activating my glutes and have a sever posterior pelvic tilt. Working on corrective exercises and stretches.
[epqdneo] (score 7, diepte 0) Have you tried stretching your calf muscles? Lean against a wall with your feet flat, hands flat on the wall in front of you and then push forward towards your hands while keeping your feet flat. Then sit on the floor and reach forward to touch your toes. It sounds like your calves are just really tight - thats what might be making your feet and arches sore. All those muscles and tendons are connected. You should try doing stretches every morning for a while.
[epqxcek] (score 7, diepte 2) Well that stretches the soleus. It's important to stretch with a straight leg for the gastrocnemius
[epqnseq] (score 6, diepte 0) Read/watch all the how-to's on Xeroshoes website, because it sounds like you need to train differently?  Also maybe you're not doing it enough?

A lot of transitioning is paying more attention to how your foot feels rather than following any specific technique.  Everyone will be different - for me I went full-in with fivefingers for 3 full days of walking around an amusement park, never looked back, but that's pretty extreme.  Take it at whatever pace feels right for you.
[epqbac3] (score 5, diepte 0) I would suggest you get a pair with more stack height. Some of the vivo shoes are thicker than others, and a good brand that's a little more padded is Lems. Additonally, a metatarsal pad may help ease your arch into this type of gait.
[epqdw30] (score 4, diepte 2) Altra does, but try stretching your calves heavily, might help with top of the foot soreness
[epqzib2] (score 4, diepte 0) Your feet are probably adjusting to the lack of support. As long as you are walking with good form your arches and feet will strengthen and you'll feel better soon. If you haven't already, look at some barefoot walking/running videos and make sure you're using a good stride and not heel striking. When I started wearing vivos at work (and I walk many miles at work) my feet were sore after work for a good couple of months. It went away after a few hours. I could tell it was a strengthening/tired sore though, and not an injury kind of soreness. I hope that helps!
[epq6ch3] (score 3, diepte 0) You could look into Altra's casual shoes. They're more cushioned, but still have a wide toe box
[epra7zu] (score 3, diepte 3) > However they weren’t distance running barefoot on concrete.  

Concrete is very "soft" for bare feet.  By virtue of being hard and flat the mechanical springs in your legs get to work at maximal efficiency. Hard surfaces let our bodies unload their weight through the skeletal system with minimal 
 extra effort.

Humans are mammals.  Ever seen a dog or cat collapse from pain because they were walking on  a hardwood floor?  


> The human foot may be fine for walking (or running short distances) on soft surfaces, but not concrete.

... so... stone is a thing.  Humans run on rocks, stones, mountains, hard plains, hard trees, and everything in between.  Lots.  Loooots and lots and lots.  Hard packed salt plains, crusty trails, and solid stone.

We do not need soft surfaces.  We need forces that our joints are adapted to, and proper technique that relies on happy physics and not busting joints.

> Paleolithic and Neolithic life expectancies were aprox 35 years ... most of us would be dead (disease, plague, starvation) by the time foot issues showed up

Nope.  Modern foot issues are highly visible before that time, so it would be an unmitigated improvement even if that were how feet work.  They don't, that's not how the body works, that's not how age impacts performance.  Also, there are oodles of observable examples of people who have done this far into their old age.

----

The physics here are straight forward and  unambiguous.  The biological case is unequivocal. These things don't work the way you think they do, which is why [medical doctors with marathon times that put all of us to shame](https://www.youtube.com/watch?v=zSIDRHUWlVo) have a very different view of them.
[epqawrx] (score 3, diepte 0) Your feet are probably still ajusting
[epqmghl] (score 3, diepte 1) Be sure to keep a bend in the knee of the calf that you are stretching. Easy modification, maximum results.
[epttm3l] (score 3, diepte 2) Oh forgot 1 thing, if you have had difficulty in the squat, that is often an indicator of limited ankle or hip range. 

If you have limitations there, walking with unsupported footwear will overload your feet.

Sounds like your feet may be in decent shape, so hips would be next.  Once you have some hip movement from the figure 4 stretch, eventually you could try the 90 90 position.  

When you think you're ready, heres some hip info from the same functional range context as that foot vid:

https://www.youtube.com/watch?v=nLuvQCTPrcY

For most people, these movements are very challenging at first, so make sure you get your prerequisites in first before trying something beyond your capacity.  Over time, if you can get to this position comfortably, I think you'll be amazed how much load your hips can take away from feet and knees.
[epsq5g0] (score 2, diepte 1 OP) If it was just for running I wouldn't mind wearing altras, but jesus every shoe thet ever made looks absolutey horrible imo.  
Vivos at least look somewhat nice.
[epre5rx] (score 2, diepte 3) The human foot is an amazing piece of engineering by nature. It’s ability to adapt to different surfaces and situations is nothing short of amazing. It also took hundreds of thousands of years to develop. 

Humans can learn how to walk and run on concrete. The key is “learn”. We are not born with the ability but it can adapt. 

Just like when modern day shoes came about, our feet adapted to the shoes as well. Unfortunately that came at a cost. We pretty much use them as crutches now. 

Modern day, we are born into shoes that create all the support for us, so our feet don’t have to do the work. So to go barefoot today means you have to retrain your feet and whole posterior chain to reflect those changes as well. 

If you think just switching to minimalist shoes and not working on the rest of on your form will do the trick, you may come to be surprised. When I switched to minimalist shoes I only worked on my heel strikes. 

Now I’m looking at everything to my hip placement to my gait and have discovered I have bad form in a lot of areas. Not due to my shoes, but due to just bad form.
[epqxq5s] (score 2, diepte 2) Posterior pelvic tilt sounds like strong glutes, typically weak glutes lead to anterior pelvic tilt, which is a much more common problem.
[epsq1vf] (score 2, diepte 1 OP) >  metatarsal pad

Is that something I put into my shoes?
[epsr4w6] (score 2, diepte 3 OP) Thanks a lot buddy, I'll look into it :)
[etqlbxy] (score 2, diepte 3 OP) I dont use them anymore, and my feet feel normal again.

I bought regular shoes but with a wide toeboax. Tonnes of cushioning and a super high drop ... so as far from this subs recommendations as possible ;)  

I guess barefoot either isnt for everyone or requires more work than I'm willing to put into it.
[eprwnxv] (score 2, diepte 0) Are your feet sore when you walk barefoot or just when you have shoes on?
[epryztp] (score 2, diepte 0) The shoes aren't magic, if you are bringing poor foot and walking mechanics into using less supportive shoes, that may just strengthen the bad mechanics.  And if you have bad mechanics, that will cause issues at some point.

It might be helpful if you could post shots of your feet/ankles, otherwise my best advice would be to just make sure all the pieces are working right.  Big toe, midfoot, ankle, tibia, hips etc - evaluate them all and improve your weakest links.  Most people have fairly immobile feet and hips which can make it easy to go past your capacity with minimal shoes.

Here's some foot strengthening info:

[https://www.youtube.com/watch?v=2OOJ9AQ1AEg](https://www.youtube.com/watch?v=2OOJ9AQ1AEg)

Beyond that, the hips are often a good place to start checking your joint capacity.  Consider looking into your internal and external hip rotation and improving there.  The figure 4 stretch can be a good place to start.  Remember that strong feet start with strong hips!
[ept60db] (score 2, diepte 0) My feet and body were helped greatly by the original Altra Sampsons--really thin.  But, the pounding of just walking around took a toll on my nerve endings.  Over time, I found it destroying my feet.  I've gone through a dozen brands with similar results.

Concrete really did it in, especially when we traveled and walked all day around cities.  I was wearing Merrell Bare Access and realized the thinness of the sole was the issue.  I bought gel inserts and it helped.  When I got home, I bought a pair of Vapor Gloves that are a tad thicker and it made all of the difference.

As other have said, stretching it everything.  I never do it and I suffer from that neglect.  I have bunions, so think spacers.
[epq4czj] (score 1, diepte 0) If that's how they feel now, I don't think they'll magically feel better all of a sudden. When I first bought Vivobarefoot shoes, they felt nice from day one. Sounds like the shoes are not for you. However, I would like to note that I've had Vivo shoes for more than five years now, and e each of them feel very different. One pair (my second) I didn't like at all and never used because they hurt. So maybe you should look into other shoes and see how they feel.
[epq5u33] (score 1, diepte 2) What I say is that even within the Vivobarefoot brand, the shoes can feel quite different. If possible, go to a store and try different shoes.
[epsr9e9] (score 1, diepte 3 OP) Sadly Altra makes the ugliest shoes known to man ;)  
I'll try stretching more, thank you for your input!
[ept9590] (score 1, diepte 2) Haha fair point
[epr89jm] (score 1, diepte 3) While most PPT does indicate strong glutes, there can be cases where it’s due to weak glutes. The more I dive into the information and research out there the more I realize it’s not so cut and dry. 

One of the principles I’m becoming aware about is that there are guidelines, but it will ultimately come down to your awareness of your own body and how it is moving and feeling.
[epsqg9p] (score 1, diepte 2) There are some great options out there and more than a few stick on the insole of you shoes. My preferred pads are the Strutz brand as they wrap around your foot via an elastic band. Take it *very* slow, and you may even consider some padded heel cups if you are experiencing bruising or soreness there as well.
[epss5wq] (score 1, diepte 4) Sure thing, good luck!
[epsq16s] (score 1, diepte 1 OP) Been working on it since I read your post. My legs are pretty bad, never been able to full squad or even come close to touching my toes. And naturally stretching my calves feels like I'm doing very uncomfortable yoga ... will keep doing that, seems like it's good for me foot pain or not! :D
[ept1pl5] (score 1, diepte 2) Try this challange. It was a game changer in terms of mobility for me:
http://placeofpersistence.com/30-30-squat-challenge-by-ido-portal/
[epsr7pv] (score 1, diepte 1 OP) Thanks, great stuff on the xero site!
[epqtjbf] (score 1, diepte 0) It took me many months to adjust to my Vivo's, but now it's all I ever want to wear. When I first started, I used them to walk less than a mile to work, then I would change into "work shoes". During that time, the concrete felt so hard on my feet, I'd actively searching for grass patches for some relief. But now I am transitioning into long distance running with them, taking it just as slow, and loving it. I do "toe-ga" and roll out using lacrosse balls and fitting my fingers in-between my toes. My toe splay is much better now. Keep gently working on it!
[epsq3uv] (score 1, diepte 1 OP) I really would love for this to work out for me, I dread putting my feet back into a regular pair of sneakers but I think I'll need to wear something else for a few days while my feet heal a bit.
[etqjebg] (score 1, diepte 2) How is it going,  my feet hurt sometimes too.
[eprcbz3] (score 1, diepte 0) > However after 3 months of walking in my Vivos, my feet are still super sore... My knees and heels are fine, the pain is in the front of the feet as well as the arch.

Vivos have an extra wide toe box attached to a more-or-less normal shoe.  I'm very happy with mine, but they 'pinch' slightly on my one foot.  This feels a bit like squeezing behind the knuckles of your hand, and results in soreness.

If that's what's causing your discomfort then stretching the mod-foot shoe portion (hot air dryer, squeezing your hand in there hard, etc), might help :)
[epsp9vg] (score 1, diepte 1 OP) Wouldn't know, I always wear shoes except when I'm home. It's still to cold to even wear sandals around here. But I don't feel the shoes chafing or being uncomfortable in any way.
[epspy00] (score 1, diepte 1 OP) Thank you for the detailed response!  
I looked through the video and tried the exercises, could do them all fairly easy - except the full squad (never been able to do that) and the lift on the stairs (felt pretty uncomfortable).  

What would you use pictures of my feet for?  
I dont mind snapping a few and posting them however wierd it feels! :D
[eptqqwl] (score 1, diepte 2) Not necessarily photos of just feet, though anything along those lines can help.  The appearance of your feet/toes and the way your feet. ankles, shins, knees align when standing can sometimes provide a lot of information about your default movements.

In lieu of knowing exactly which joints have which types of problems, it may offer some additional info. 

Heres the type of thing I mean, this account tends to have a lot of good info - you could browse around and see if anything may connect with you:

https://www.instagram.com/p/Bvpka10nU3k/
[eprzh0q] (score 1, diepte 0) if you are just looking for wide toe box, altra has some wide toe box shoes with some cushioning
[eps1ms9] (score 1, diepte 0) Mushrooms are great for building new strong hamstrings...  I had your problem for a year and now it’s improving.
[epukdlc] (score 1, diepte 1) Go... on...
[epulkgv] (score 1, diepte 2) I’m not a pro vegan yet.  I dunno much more.
[epsyvaj] (score 1, diepte 0) I wear the minimus trail v10 casually. Some of the comfiest shoes I own. Ran about 300miles in them first mind you but I reckon they're worth a shot. As much room as my five fingers nearly I think, definitely more than Merrells.
[epsyxum] (score 1, diepte 0) Lems boulder boot is hella wide, and also has a significant cushion which compresses so it’s not like walking on a hard surface. Also very warm. That was my first minimal shoe. Might suit your situation. 

I was sore under the ball and arch for awhile at first. Took a few months to go away, but now my feet are much stronger, and my old shoes are the ones I can’t comfortably wear. Maybe just ease into it, it’s like starting a new exercise. I wish i had done it when i was younger (or had never warped my feet in the first place). 
Good luck
[esexe5w] (score 1, diepte 0) Can get small stress fractures in your metatarsals if the shock absorbing function in your leg isn't developed enough.
[epq4pc4] (score 0, diepte 1 OP) It's not the shoes that hurt. My feet hurt if I wear them or not. As long as I am not walking anywhere they feel great on my feet.  
  
What you are saying then is that minimal shoes are not for me, and I need that cushioning for my feet not to hurt ... and that kinda sucks because no brands really produce shoes with a wide toe box that aren't zero drop, zero cushioning shoes.  

Anyways, thank you for your input!
[epqmplz] (score -6, diepte 2) To your first point: I’ve thought quite a bit about the first statement, and my conclusion like you is that yes humans didn’t have cushioned shoes until recently and were either barefoot or in moccasin type shoes.  However they weren’t distance running barefoot on concrete.  The human foot may be fine for walking (or running short distances) on soft surfaces, but not concrete.  

 also Paleolithic and Neolithic life expectancies were aprox 35 years.  Now, it’s anecdotal but I’ve heard plenty of people say age 35 is where recovery rates change, and injuries start to show up (that was also my experience). 

Point being, most of us would be dead (disease, plague, starvation) by the time foot issues showed up.  so maybe people had plenty of foot problems in the olden days, or they were dead before the issues came up.  

I think you should be at least open to the idea that barefooting is causing your knee problems.  See if it goes away of you stop.  Just saying that because I was stubborn about this for three years, and got rapid results when I let go of my rigid grip around the barefoot idea
(1 reacties met lagere score weggelaten)

=== THREAD 1g9n41i ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-10-22  SCORE: 0  REACTIES: 48
TITEL: Best house slippers for high arch support under $50 and washable?
POST (source_id=post):
Other threads suggested slippers in the $80-150 range. I wear slippers most of the day and find they tend to wear out pretty quickly. I am looking for something with a higher arch support and preferably washable.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lt7ahz2] (score 64, diepte 0) Pro Tip: Any shoe can be a house-slipper -- so long as you only wear it inside.

You don't have to box yourself into looking at JUST "slippers".
[lt79dtw] (score 19, diepte 0) Birkenstocks have decent arches, and i believe maybe have a model specifically for high arches. 

you can have every component replaced when they wear out. 

yes, they are expensive, and so is a quality cobbler. but that’s because you pay for quality.
[lt96avj] (score 19, diepte 3) as an Asian, just letting you know that we don't call this ocd, we call this normal domestic hygiene
[lt8ehs1] (score 16, diepte 0) Oofos, strong arch support as they are considered recovery shoes and often recommended for plantar fasciitis. Like wearing clouds. They are not BIFL however, since the material is very soft and wear down over time. Mine lasted 6 years before the heel portion wore out too much.
[lt7bio4] (score 12, diepte 1 OP) very true. A colleague today was telling me about the idea of getting a pair of sneakers just for indoors. She's a primary care physician and this is something that has helped a lot of her patients with PF. Not as comfortable as slippers, but for the sake of keeping my feet healthy, it is an option.
[lt8h751] (score 9, diepte 2) This is exactly what I do.  I have a pair of sneakers for the upstairs (carpeted), a me for the main floor LVP, and one for the concrete basement.  I have yard shoes for walking the yard collecting dog deposits, and then I have regular outdoor shoes.  Yes really, and yes, I have OCD secondary to PTSD.  I’m so fucking fun to be around 😂🤣
[lt84mad] (score 5, diepte 0) I just put insoles in slippers.
[lt9fd1l] (score 5, diepte 1) Oofos are definitely the way to go! I used to buy the cheap flip flops and toss them every year until I tried on some Oofos sandals. I would honestly never go back. 

My last pair lasted me great for about 4 years (it was a life saver through my pregnancy). So for about $15 a year, it’s definitely worth the price to me!
[lt7arl2] (score 4, diepte 1 OP) I've been looking into the Birkenstock Zermatts. I've heard many good things on this subreddit
[lt7homj] (score 4, diepte 0) Maybe try some crocs. I think they’re comfy but maybe not what you’re looking for
[lt7pajz] (score 4, diepte 1) I want to second Crocs.  I was hesitant when I ordered my insulated Crocs, but they have been the best slippers I have ever owned.  They may not officially be machine washable (although I doubt a trip in the machine would hurt them much), but they are easy to spot clean.
[lt9i1ns] (score 4, diepte 1) Another vote for crocs. I have a pair for the house and they last quite a long time.
[lt836n8] (score 4, diepte 0) Crocs
[lt8dtd7] (score 3, diepte 2) Just got them a couple weeks ago and am very happy with them! In fact I’m wearing them right now. 

I recently joined the custom orthotic life to take pressure off of painful bunions and it’s working well but realized I needed better support when at home. So these have been doing a good job of keeping my foot in a decent position for WFH days when I’m just padding around the house.
[ltbdiko] (score 3, diepte 4) Thank you. That was needed.
[lt8zigo] (score 3, diepte 2) I buy Toms slip ons for home. Good structure, not super expensive, and very comfortable.
[lt7wk3k] (score 3, diepte 2) >Shoes are sold with length and width metrics

*However,* you can find shoes that are both stiffer through the arch and that are built to prevent incorrect pronation (overpronation or supination) which will support correct alignment of the foot and may help with issues that arise from that. Shoe technology has come a LONG way.

Find a store that has certified pedorthists (as well as a good number of brands they carry) and make an appointment. Your feet will be much happier!
[lt7cwr7] (score 3, diepte 0) I would recommend checking Birkenstock sales. I know at full price they are above your budget but I got my bostons for around that price from an outlet and they are perfect
[lt7jk1o] (score 3, diepte 0) I work from home, so I also just need slippers most days. I also have very high arches. My house shoes are Crocs. Not the big fugly puffy rubber shoes...They're like canvas loafers. 

Crocs Santa Cruz Loafer is what they're called. They're like Hey Dudes, but much better made and they have Crocs comfort. I can't wear the Hey Dudes very long. They're flat and have zero support. I just got a second pair after my first pair (like 6 years old) tore a little bit along a seam.
[lt8d0uu] (score 3, diepte 0) We LOVE our Oofos slides for around the house - great support; so comfortable. Both of us find a traditional slipper too hot for our feet. We wear socks almost year-round except in the hottest parts of summer
[lt9nk2n] (score 3, diepte 1) This is what my podiatrist recommends!
[lt9ne6w] (score 3, diepte 0) Crocs
[lt9smyg] (score 2, diepte 3) Ok I have a pair for the garage, one for the yard and indoor ones and I definitely don't have OCD.
[lta5122] (score 2, diepte 2) Hell yeah. I have really wide feet, so crocs are basically the comfiest shoes I own.
[lt7iq5q] (score 2, diepte 0) Aetrex
[o9vfmqb] (score 2, diepte 1) I have crocs clogs that I swear by.  I love them so much.
[lt8534r] (score 2, diepte 0) Rogue but... yeezy slides. I borrowed my friends spare pair three years ago and they were so comfortable i bought them off him. I've been wearing them around the home ever since - stepping into them after a day on my feet is like getting into bed (for my arches)
[m9lashy] (score 2, diepte 1) Honestly, nothing compares to Oofos in this regard. I don't know how they make a shoe with such a high arch that is still soft and squishy, but not too much. Hoka recovery slides also have a high arch but aren't even half as comfortable.
[lt9zuw0] (score 2, diepte 0) You could always add insoles. Or pick a quality brand and splurge and remember that you’re going to get a TON of wear out of them. Better to buy one $150 pair of slippers that last 10 years than 5 $50 pairs over 10 years.
[lt8zptc] (score 1, diepte 2) They're way out of OPs price range.
[lt7a8sd] (score 1, diepte 0) Check PowerStep. They make their own, but I ended up buying Olu Kai and using the PowerStep insole. Not sure if either will match your budget.
[m9lajga] (score 1, diepte 4) You couldn't be more wrong. High arch support in shoes is absolutely a thing. Birkenstock, Oofos, and Hoka, just to name a few, are designed specifically to have high arches. Even if you have a high arch, you will feel it dig in, and that's a good thing. There are many other brands as well that specifically tailor their insole to high arch just like an orthotic.
[m9mfbmf] (score 1, diepte 5) If it is a thing, which its not, state the ISO/ASTM which states the metrics of arch height.  Teach us all rather than stating I'm wrong as I'm giving you the benefit of the doubt to say you are right.
[m9mg2te] (score 1, diepte 6) Who's us lol. You got nothing but down votes everyone knows you're wrong and talking out of your ass.
[m9mij0h] (score 1, diepte 7) Jokes on you, I heart downvotes.

If I'm talking out my ass, I'll pay you $20 to prove your point when you post ISO/ASTM or other industry arch metrics for shoes.  I'll pay you to prove me wrong.  But you won't.
[ltc47qu] (score 1, diepte 1) You can bring them in the shower with you and wash them. I’ve got white-sole crocs I do this with.
[lt7io72] (score 1, diepte 0) Orthotics in uggs.
[lt9opqv] (score 1, diepte 1) Seconding. They also make excellent inserts.
[ltdx1gi] (score 1, diepte 1 OP) I’ll have to look into this I didn’t know Crocs made loafers! I’ve always associated them with the ugly clogs
[lte5a1y] (score 1, diepte 2) They're on Amazon for like 40 bucks!
[mx00fcp] (score 1, diepte 1) Maybe because of the name being wrong (literide) or that they thought they didn't have high arch support? Idk
[lt7ozw3] (score 1, diepte 0) Haflingers are great house slippers with good arch support. These are the ones I use: [Haflinger USA - GZH - 714003](https://haflingerusa.com/collections/men-clog/products/714003-gzh?variant=42456099913918)
[lt81sdm] (score 1, diepte 0) Olukai moloa slippers. Insoles are replaceable and washable. Crazy comfortable and great arch support.
[ohr34ed] (score 1, diepte 1) crocs have no arch support
[nkm2bie] (score 1, diepte 1) Now how does that work?
[m2iz7e8] (score 1, diepte 2) I over pronate so my ankles are weak, they tend to turn in, thus pulling on my leg, knees etc.

painful after standing in the  house. thus I need a good arch support. I don't know about planter problems​
[nkm2957] (score 1, diepte 3) I have the same issue...What slippers did you end up buying?
[mf9lv5l] (score 1, diepte 2) I know this is an old thread.....but speaking from experience, I actively have PF. My podiatrist made me custom shoe inserts to help recovery and to keep my very high arches from causing future problems. The inserts that were made are considered a medical need and I used my health insurance to help with the cost. These inserts have incredibly solid, high arches.

My podiatrist told me to 
1. Stop walking around the house barefoot!!!!
2. Wear the custom inserts in my shoes daily 
3. Avoid flat soled shoes at all cost
4. Use this weird plastic, rolling, half arch thing to stretch my arch and get it back into the right shape.
[lt8vdux] (score 1, diepte 0) My podiatrist recommended these arch support slings that wrap around your foot and hold your arch up instead of orthotics and honestly they have been a huge game changer for me. They have helped where custom inserts and special shoes have failed. Now I just wear one of these with whatever shoe, including a pair of crocks or Glerups inside.

[Futuro Arch Support from 3M](https://www.target.com/p/futuro-adjustable-therapeutic-arch-support-2-56oz/-/A-15118226)
[lt97kgu] (score 1, diepte 0) I have a pair of house crocs that I wear. I don’t know about high arch but they keep my feet from hurting when standing in the house doing chores all day. Under $50 and I wash them in the sink or shower using a sprayer head and dish soap. Pro tip, angle the toes up when drying. If any water is pooled inside and you prematurely try to put them on you will see it instead of it soaking in between your toes.
[lt9e8b4] (score 1, diepte 0) Oofos Cloog clog slippers have amazing arch support. I can't go back to fabric slippers.
[lt9glq6] (score 1, diepte 0) I know it's not what you've asked, but plantar fasciitis can be caused by or exacerbated by higher blood glucose levels and it causes a higher a1c than your pcp may be comfortable with leaving.. if they haven't made the connection by now it might be time to request some testing. It reduced the pain from my pf without needing house slippers.
[ltdwg4q] (score 1, diepte 1 OP) There has not been any data that suggests diabetes is involved in the pathogenesis of plantar fasciitis. May I ask where you got this info from?
[lzy0eca] (score 1, diepte 2) Advanced glycation end products absolutely affect the worsening of plantar fasciitis. The NIH have published studies on this, significantly the biggest in 2019. Also, Corona foot and ankle group are advising their patients about the importance of keeping their a1c within defined limits. Significant data within the first citahl search of "plantar fasciitis" and "blood glucose".
[ltdwqdr] (score 1, diepte 1 OP) This seems like the most viable option for myself. I think having the option to trial different insoles in a cheaper slipper makes the most sense
[nkm2kas] (score 1, diepte 1) How do you add insoles to slippers?
[nkmvw9b] (score 1, diepte 2) Just like you would a normal shoe! It honestly helps cut down on them getting dirty inside too. But I don’t mind because even in the winter I feel like my feet sweat in my slippers.  I really like these https://www.drscholls.com/products/tri-comfort-insoles-3-pack
[nknhj5x] (score 1, diepte 3) What I mean is, how do they stay put?
[nko1qs3] (score 1, diepte 4) This style just does stay put
[lta4pmh] (score 1, diepte 0) I looove my Vionic slippers. I love all my Vionic shoes. I only wear “comfort” shoes and vionics have the best arch support. (Their flip flops are great too)
[lta4qzz] (score 1, diepte 0) Vionic!
[lta4rb2] (score 1, diepte 0) Vionic!
[ltarvk3] (score 1, diepte 0) Crocs. With or without the liner.
[ltcg8cb] (score 1, diepte 0) Thibfs that go between yourself and the ground are NEVER buy it for life. Things wear down when youre walking on them every day
[ltj5rr8] (score 1, diepte 0) I got the plastic birk flipflops on a discount
[m9lb7ab] (score 1, diepte 0) I've bought pretty much all of them. Nothing compares to Oofos. Birkenstocks are also a great option for high arches, but they are extremely hard. Hoka recovery slides also have a good arch but aren't as comfortable as Oofos, but are way more comfortable than Birkenstocks. It's definitely subjective and depends on preference. Somehow, Oofos was able to make a soft, squishy slide that also has a noticeable high arch.
[mermt1i] (score 1, diepte 0) I would like to know too! I buy Vionics ($80 a pair) and they only last 2-3 months for me.
[npsugk4] (score 1, diepte 1) I probably have a dozen vionics sandals and shoes. They wear well for me. I've had some of them for more than 5 years, some longer
[ngu4zyv] (score 1, diepte 0) Liz
[nrh7x8b] (score 1, diepte 0) i got [these](https://www.walkfulton.com/products/the-house-shoe) from fulton, and truly never been happier with a purchase in my life. I've been a fan of their insoles for years, but the slippers are even better. not under $50, but worth every penny
[odj8xvz] (score 1, diepte 0) ive got plantar fasciitis so ive been eyeing high arch slippers for home as well. ive got a great pair of sneakers that my brother bought that have a really nice arch but i cant wear them indoors sadly. i figured out tho, that getting a high arch insole with a wide slipper is pretty effective. it's a small diy thing to try out, just get some good insoles ([these ones](https://d3qx84f12xgz1p.cloudfront.net/?q=reddit.HelpNode719/best_house_slippers_) are good) and stick them on to a pair of slippers. won't come off after washing either so it works great
[oq503bx] (score 1, diepte 0) i have high arches and the expensive specialty slippers never gave me what i needed. ended up with Fulton house shoes after a recommendation from someone on a similar thread and they've been worth every cent. the cork footbed is the key difference vs most options in this price range. it actually conforms to your arch over time rather than giving you the same generic foam support as a $15 pair. i've replaced cheaper slippers every 4-5 months for years and these have outlasted all of them. [fultoninsoles.com](http://fultoninsoles.com) if you want to compare and they have a few different styles depending on what you're looking for.
[p77hkvw] (score 1, diepte 0) Oofos
[lt7ncmc] (score 0, diepte 0) liteslide crocs maybe?
[ltah9rk] (score 0, diepte 1) Arch support is really bad for plantar fasciitis because it weakens your foot and takes it out of the equation when walking. What you'd want is a zero drop shoe that does not elevate your heel, because the heel elevation puts your calf in a position of constant tension, which further tightens up your ankle and tendons.
[lt8zj33] (score -1, diepte 2) I buy Toms slip ons for home. Good structure, not super expensive, and very comfortable.
[lt7bwvr] (score -6, diepte 1) This.  And your search for high arch support is in vain as that's not a thing.  Arch support is a metric for custom insoles, not shoes of any type as high is not quantifiable.  Shoes are sold with length and width metrics.
[lt81pqu] (score -7, diepte 3) While you are correct, this addition bear no role in arch support in shoes.  Again, not a thing.

