# Label-batch batch_0231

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
Schrijf het resultaat naar `batch_0231.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: my377x, 1b5v20j, 1mgp0c5, 8joxw0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD my377x ===
SUBREDDIT: r/Supplements
DATUM: 2021-04-25  SCORE: 2  REACTIES: 14
TITEL: Looking for advice on my supplements and advice of what my symptoms might be a sign of
POST (source_id=post):
Hi everyone!

Thanks for taking the time to read this, first of all I'll talk about my symptoms. My main symptom is constant joint and muscle aches in both my legs. Definitely more of an ache than a pain. None of my joints or muscles have any tender points or anything like that. When I'm laying down I can barely notice it, it is most noticeable when I've been on my feet a long time or riding my bike. Before I had these aches I used to cycle about 6 days a week all year. Now I just ride to work, which is a short ride. This all started about 3 years ago with a very very minor ache in my legs, which I assumed was because I was riding my bicycle so much with out much stretching or anything. It then grew over time to what it is now and how become quite frustrating. About 4 years ago I went vegan so I think it could be something to do with that. I stopped being vegan about 6 months ago to try and get a more complete diet (and have changed my opinion on the whole thing, that's a whole other story). I haven't gone fully back into eating animal products with every meal though. My other more minor symptoms and are somewhat irregular fatigue, jaw tension and anxiety. 

My fatigue actually used to be worse which is why I decided to see a doctor who decided to get me onto a supplement regime. After some blood test my doctor decided to get me on to this:

Magnesium chelate, 1500mg daily

B12, 600 mcg daily

Iron, (ferrous sulfate 325mg, sodium ascorbate 562.4mg)

Zinc, 75mg daily

SAMe, 400mg daily

SB Floractiv, 1 capsule daily

B Complex, 1 daily

Vitamin D3, 3000ui daily

I stayed on this regime for about a year and tried to trust my doctor, but as my conditions started to get worse and became harder and harder to trust her. A stool test also turned up blastocystis hominis which my doctor treated me with antibiotics. This didn't get rid of the parasite and I thin it may have been the wrong decision. After some research on this forum I think the zinc dose also may have been too much for too long? I'd like to hear peoples thoughts. My doctor really seems to think its a magnesium deficiency, but I would have thought that much mg for that long would have shown some improvement. Some things I have considered are protein deficiency, zinc I've take putting my copper out of balance or taking the vitamin D without K2. I have, for now, decided to stop taking all supplements and see a new doctor.

I would be very thankful for anyone's advice.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gvwj1n8] (score 2, diepte 1 OP) Probably not that high too be honest. I’ve cut out a lot of processed and take away foods and I don’t really add that much to my cooking. Thanks for the reply. I’ll keep that in mind.
[gvsqcet] (score 1, diepte 0) Do you walk or exercise regularly? Do you use the foam roller on your legs eveey few days or have  sports massages on them?Do you stretch regularly? Im wondering if it is possibly circulation and mysofasical adhesion related?? Excessively knotted muscles and connective tissue and poor blood supply to the areas. Especially if you sit all day...
[gvsrlsa] (score 1, diepte 1 OP) Thank you for your reply, I ride my bike to work 5 days a week which is about 12km a day. Previous to these aches I was riding a lot more. I forgot to mention in the post that I have seen a physio and he didn't notice anything too unusual. I currently stretch a few times a week and use a roller maybe once a week. I'd like to use it more. I dont get massages, mainly due to the cost. At work I'm probably 50/50 sitting/moving
[gvt1ycy] (score 1, diepte 2) Your activity rules out that possible cause. I'll keep pondering...
[gvswa0t] (score 1, diepte 0) Biking is one of the better exercise for the lower body, strange that your having those symptoms and you bike so much. 
You should have a strong low core

I was told anything over 50M of zinc per day is toxic to the body. 
Also the food you eat can play a factor in the joints and muscle (high inflammation food) 
Also since you bike a lot your burning a lot of calories and muscle mass, so taking a look at your daily protein intake to refuel those muscle is something you may have to look into
I did a plant base only diet for 1 month and added meat after for more protein. I did clean good meats only; salmon, chicken, some turkey. I paid the extra bucks to get quality meat. I did this for 6 month and it was the best 6 month of my life.
Your age and weight plays a factor as well.
Adding collagen, calcium to your supplement maybe something you want to ask your doctor.
[gvwjde6] (score 1, diepte 1 OP) Thanks for your reply. I think the vegan diet wasn’t for me as well. I shouldn’t have stayed with it for as long as I did. I’m also trying to eat high quality meat. I think I’ll try the collagen, I’ve heard some good things about it.
[gvtsaix] (score 1, diepte 0) You could do a 24 hour cortisol saliva test. You can find kits online and do it yourself from home. The symptoms you’re describing are sometimes associated with adrenal insufficiency. How do your minerals show up on bloodwork? Are they all mid-range? Have you been taking the magnesium for a long time, or did you just start that?
[gvwj90o] (score 1, diepte 1 OP) Overall my minerals were good. My zinc/cooper balance was a bit out according to my doctor. She didn’t raise any other issues. I’ve been taking magnesium for about a year. I’ll look into the adrenal insufficiency. Thanks for the reply.
[gvuymt3] (score 1, diepte 0) There are some great reviews on MSM (sulfur) for joint health. Sulfur is a mineral rich in meat so your vegan diet could have possibly caused a deficiency. I would combine MSM powder and hydrolyzed collagen peptide powder with a morning juice on an empty stomach.
[gvwj4du] (score 1, diepte 1 OP) Thank you for the reply! I’ll look into that. I normally have a protein shake in the morning, do you think it would be smart to add it to that? Or would juice be better?
[gvve88r] (score 1, diepte 0) What is your salt intake?  I’ve recently read that salt deficiency can cause a lot of fatigue and some of the other things you mentioned.   Check out the book called The Salt Fix.
[gvvwk0l] (score 1, diepte 0) Lol why would your doctor tell you that you have a mag deficiency when you take 1500mg a day..
[gvwiyrg] (score 1, diepte 1 OP) That’s what she advised I take, I was not taking it before I saw her and she thinks it’s just taking a long time to correct
[gvwhs6g] (score 1, diepte 0) Definitely try the hydrolyzed collagen the other comments mentioned (it's also called collagen peptides). 8-12 grams a day really helps with joint aches ([source](https://www.healthline.com/nutrition/collagen-benefits#3.-Could-prevent-bone-loss)), and as it comes from animal sources you may need to supplement after eating vegan for over 3 years.

I have heard from other people who supplemented zinc without copper that it was the worst decision for their overall health in a long time. I would suggest trying to eat foods high in copper everyday for a couple months to help correct the deficiency slowly and safely.

I hope you are able to get a better doctor and get this all sorted out quickly!

=== THREAD 1b5v20j ===
SUBREDDIT: r/Supplements
DATUM: 2024-03-03  SCORE: 13  REACTIES: 14
TITEL: Do I need/have to take copper if I take 30mg of zinc?
POST (source_id=post):
I’ve been taking 15 mg of zinc but I’ve been seeing a lot of video of people saying that the recommended dosage is from 20-30mg, and other say to take 50mg if you work out but idk if 50mg is too much? I’m a fit male workout 3-4 times a week. Some of them take copper and some don’t. I want to know y’all’s opinion on this. Thank you for the responses.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kt91nrs] (score 8, diepte 0) Don't fuck with your copper levels.  Get a blood draw to see if you are deficient at your annual physical.
[kt8fcm0] (score 5, diepte 2) I would also say that while some people use zinc for working out, other people swear by copper.  The root cause protocol is all about copper and it gives people tons of energy. Having those in balance is important. If you don't know if you're deficient in something and you're feeling fine and you start supplementing, you might throw off the balance. Is there a particular reason you're supplementing zinc?  Or just because?
[kt7vdn4] (score 4, diepte 0) I get symptoms of copper deficiency from just 15mg of zinc daily. My workouts definitely suffer.

I would say try it and see if you have symptoms of copper deficiency. If you don't you're probably fine.
[kt845xx] (score 4, diepte 0) Don't do zink unless you have a known deficiency. I for one had a copper deficiency and was good on zink. Supplementing it would have depleted my copper even more. Check your levels. Hair/blood.
[kt8azux] (score 3, diepte 2) I feel weaker, unable to contract my muscles quite as hard. My muscles feel less tense overall. I have way less cardio endurance. I get cold more easily.  I feel more lethargic and less motivated in general.
[kt87cus] (score 3, diepte 0) I wouldn't. I've experimented with a bunch of supplements over the years. Some safe ones stay, I eliminate some because they make me feel weird. I was taking copper once a week, but I didn't notice benefits, even if I do take some zinc without it. Plus it makes me nauseous unless I'm really careful about having a full stomach before I ingest it.
[kt8bdin] (score 3, diepte 2) Both, but zinc I'm used to, and it seems maybe more forgiving, as far as needing food. Or maybe it's just that I down my supplements in the morning in a rush, and the idea of another thing I have to time, with food, was annoying. Copper definitely makes me nauseous.
[kt9fow9] (score 2, diepte 0) Jarrow has a zinc balance that gives the right ratio of copper to zinc

[https://www.amazon.com/Jarrow-Formulas-milligrams-Capsules-Bottles/dp/B001U3QT24](https://www.amazon.com/Jarrow-Formulas-milligrams-Capsules-Bottles/dp/B001U3QT24)
[kt7tubp] (score 1, diepte 0) Rules of r/supplements 

1.
Do Not Suggest Prescription Drugs
Posts & Comments
Reported as: Do Not Suggest Prescription Drugs
Prescription drugs are not Supplements; do not recommend prescription medication. 
Sensible/Suggest talking to DR. can be allowable etc
                  

2.
Dangerous Grey Area Substance
Posts & Comments
Reported as: Dangerous Grey Area Substance
Potentially dangerous grey area substances can not be recommended.


3.
Be Polite
Posts & Comments
Reported as: Rude/Personal Attacks
You shouldn't ever be personally attacking another user in this subreddit.


4.
No Advertisements
Posts & Comments
Reported as: Advertisement. No selling / buying / trading posts
No advertisements. No selling/trading posts between users.”


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Supplements) if you have any questions or concerns.*
[kt89uul] (score 1, diepte 1 OP) What are the symptoms?
[kt8mfii] (score 1, diepte 3 OP) I just see videos that men should take 20-30 mg for overall health so I felt like if I was underdosing
[kt7xcsc] (score 1, diepte 0) Yes
[kt89xjy] (score 1, diepte 1 OP) The zinc make you nauseous or the copper?
[ktei3ki] (score 1, diepte 0) I’ve researched this topic and came to conclusion that its “better” to use a supplement containing both zinc 25mg and copper 1.5mg. Seems like a general consensus.
Surely its a good idea to check your deficiencies before supplementing copper, but if u dive into the topic of zinc-iron-copper relationships u will find that specifically copper is a common limitation in this equation. Ppl start to use loads of heme iron for their anemia and results are often not so good, because of copper.
[ktfpwbf] (score 1, diepte 0) Make sure your not getting the zinc from your food.  I eat lots of eggs daily and after adding up my intake I was way over 50mg.  I was wondering why I was drinking tons of water and pissing all night.  After I stopped supplementing everything went back to normal.  Also if you are drinking heavy ground water your prolly consuming the metals there as well.  I also started turning my socks green from sweating it out.  I still take a dose every so often but not daily.

=== THREAD 1mgp0c5 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-08-03  SCORE: 1061  REACTIES: 297
TITEL: Told my dad I was having leg and foot pain to which he asked me, “What kind of shoes are you wearing?” …These are my kitchen shoes.
POST (source_id=post):
They’ve been replaced as of this morning.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n6q7nad] (score 1502, diepte 0) Do you work en pointe?
[n6q9io7] (score 1091, diepte 0) Why are they curled like the wicked witch of the wests shoes after the house falls on her
[n6qtg8j] (score 585, diepte 2) Listen to your dad.

There’s something in your posture, stride, physical dimensions, and/or standing pose that is waaaaaay off.  You might consider seeing a podiatrist if you can to get a real solution, but something needs to be done.

It will only get worse from here.
[n6qbxr1] (score 475, diepte 1) Wide feet. If a shoe is too narrow but it fits length-wise, the toe box will lift up as the shoe breaks in. The material on the sides stretch wider but has to "pull" that extra material from somewhere so it makes the toes go up. Recipie for pain esp long term use. I work in kitchens and since noticing this have sized up by 1.5 over the years as my feet have adjusted to actually having enough room in my shoes. Went from a 7.5 to a 9.
[n6q7rqp] (score 415, diepte 1 OP) Bit of a heel dragger actually
[n6q9n1c] (score 402, diepte 0) Do you part time make toys for Santa
[n6qbvv2] (score 227, diepte 0) Two things to never cheap out on, shoes and your mattress.
[n6r28h8] (score 211, diepte 4) Find a different doctor.

If your feet are fucked up your entire life is fucked up, and there’s no reason to keep suffering through it.

Maybe next time do t ask for an opinion, just ask for a referral to a podiatrist.  Take it out of your family doctor’s care and spend the extra $50 on a specialist copay.

IT. Will. Not. Get. Better. Ever.
[n6qee8a] (score 183, diepte 0) https://preview.redd.it/y2j0fuc3hugf1.jpeg?width=735&format=pjpg&auto=webp&s=822e1719105613b65a37a364bffa2e31902f4c11
[n6qdf7c] (score 178, diepte 2) They make wide shoes. Have you tried those.
[n6q8fzs] (score 149, diepte 0) My back hurts just looking at this
[n6qeh4j] (score 125, diepte 3) Selections get pretty limited in the wider shoes. :(
[n6qbtvg] (score 107, diepte 0) When blowing the owner, put your feet flat on the floor toes stretched out instead of keeping your toes curled under for traction.
[n6r1k0r] (score 90, diepte 3) Im not op but i have foot and leg pain and any time i bring it up to a doctor its brushed off and waved away and never taken seriously.
[n6qfgc4] (score 84, diepte 1) And skydiving equipment.
[n6qira5] (score 83, diepte 2) I've heard it as anything that separates you from the ground. Shoes, furniture (especially beds), tires on your car...

Never thought about skydiving equipment but it definitely fits criteria lol
[n6qfnsn] (score 76, diepte 4) You only need two of them
[n6qewxk] (score 73, diepte 0) This your restaurant?

https://preview.redd.it/5r05pxqmhugf1.jpeg?width=500&format=pjpg&auto=webp&s=d02b150f9496edea875edd8da9da523ef7a0e1ab
[n6q9e63] (score 64, diepte 0) I just don’t understand how you let it get this far.
[n6qf7gw] (score 59, diepte 4) Fitville! (thefitville.com)


Lots of choice for wides and extra wides. I have hiking shoes and chunky sole trainers, both awesome!
[n6qb59p] (score 52, diepte 0) Do yourself a favor and buy some high quality non-slip work boots. You might get ribbed about it but your feet won’t hurt.
[n6qbyto] (score 47, diepte 0) Bro got arch failure so bad the shits started reversing 😭
[n6qb1h5] (score 40, diepte 0) You been at clown college?
[n6qubo3] (score 36, diepte 5) Oh wow, women's shoes that come in wide and aren't chunky monstrosities? And the pricing ain't too bad, thank you friend
[n6qe9l2] (score 32, diepte 3) Time for some New Balances or Sketchers
[n6qb6m7] (score 31, diepte 0) Go see a podiatrist, yesterday.
[n6r8ny1] (score 28, diepte 5) 😅 i have brought this up to a couple different d9ctors in the us before i moved to europe and ive now seen 3 different doctors in europe with plans for another in the next week or 2 so i hope this one listens.
[n6qdk1v] (score 28, diepte 1) You live so recklessly yet you risk the eyes of everyone with dangerous comments like this. You never know what the fuck is in shoes like that
[n6qbmbk] (score 27, diepte 0) Never seen blue collar elf shoes before.
[n6qf4gt] (score 24, diepte 4) Or hokas.. I could barely walk after getting home but yhe Hokas.. my feet dont hurt anymore.
[n6qk9u7] (score 23, diepte 2) Or being poor? In my case it’s definitely that one…
[n6sloy4] (score 21, diepte 6) Try emphasizing the ways in which it prevents you from meeting responsibilities at work and at home. I am definitely jaded, but a lot of docs (in the US) don't give a fuck about pain or about stuff that is difficult to diagnose unless it affects other people and not just you, unfortunately. Especially if you are a woman and/or black.
[n6qdr98] (score 21, diepte 1) Same here but my back hurts all the time anyway.
[n6qaxw2] (score 21, diepte 0) I cant even fathom what youve done to these shoes to get this result is this due to water exposure or?
[n6qcjo6] (score 21, diepte 0) First time I'm genuinely curious for feet pics. Are you squatting on your toes all day?
[n6qb6oz] (score 17, diepte 1) Like bro theres no way your foot did this or do you rock in the wind when stood still?
[n6qiq7r] (score 16, diepte 2) What a needless comment bereft of empathy.  I hope your day gets better than when you posted that.
[n6qhc97] (score 16, diepte 2) Holy shit, I would have almost guessed you worked in footwear design. That’s a great analysis. Only thing I’d add is just how bad wear on your outsoles and sock liners screw up bone alignment. It’s so hard on joints - and that includes the spine.
[n6qc8z2] (score 16, diepte 1) Bahahahahaha
[n6s212p] (score 16, diepte 2) Free cat toes? In this economy? And not nearly as fibonacci as I expected
[n6qknr1] (score 16, diepte 0) Damn bro, you’re going to try to throw those things away and they’re going to boomerang back to you
[n6ql081] (score 15, diepte 1) OP has wide feet and shoes for narrow footed peeps. This curling is a result of improper tension at points where the fabric/leather isn't made to fit OP.
[n6qk6zx] (score 14, diepte 2) Nor the power of poverty.

And assholery.
[n6qfzjf] (score 13, diepte 1) Oily floors curl mine but I’m a toe walker and I am trying to break the habit
[n6qk0eo] (score 13, diepte 3) Skydiving gear doesn’t separate entirely, just slows the general encounter lol
[n6rzdv9] (score 12, diepte 1 OP) Ask and you shall receive. My cat wanted to be included as well

https://preview.redd.it/nmoxgi6wyvgf1.jpeg?width=3611&format=pjpg&auto=webp&s=32012848b089526d44fa1340b31f8728eb1fe422
[n6su5ku] (score 11, diepte 12) I would highly discourage you from imputing personal health information into chat GPT.
[n6qog8m] (score 11, diepte 5) My fiance has weird wide feet, and Brooks also fixed him. They go up to 4E I believe. If anyone reading this is part of the weird wide foot club, go to the fancy shoe store in your town and have them help measure and find a good pair for you. 

It's worth it. Hell, you can have them fit you for a pair and then leave the store and try to find the same exact shoes for cheaper online.
[n6qyz19] (score 11, diepte 1) Or get knee pads
[n6qyhtp] (score 11, diepte 2) What's the difference between a bad ginger and a bad skydiver?

>!A bad golfer goes *whack* "Shit."!<    
>!A bad skydiver goes "SHIT!" *whack*!<
[n6qcwhe] (score 11, diepte 0) Hit up a podiatrist. You’d be amazed what they can do for you to ensure you end up in the perfect shoe for your particular physiology.
[n6qggbv] (score 10, diepte 4) Sketchers wide left me feeling like I was headed for foot surgery. 

Hokas are a little better, but I still have a few sore spots. Plus Hokas are really fucking expensive.
[n6qb8w9] (score 10, diepte 0) Mr. Tumnus?
[n6qcrxq] (score 10, diepte 0) Start a gofundme we can crowdfund you new feet??
[n6rsecz] (score 9, diepte 8) In an effort to prevent someone from having to use AI, what exactly are your symptoms? What are you telling the doctor?
[n6soqgi] (score 9, diepte 12) If that calculator was raping our planet as much as AI does then I’d have a problem. I pretty much take issue with it in general. The human effort required doesn’t outweigh the environmental cost of using AI. I advocate against it because in this moment there is no light usage, companies see that AI is popular and implement it. I want to squash it and prevent them seeing the numbers and blindly growing it. Sorta like salting the earth so no weeds can grow. Yes some good will be lost but if the weed is bad enough it’s worth it.
[n6r521a] (score 9, diepte 2) Still a matter of foot geometry, toes under vs toes flat.
[n6qo6s4] (score 9, diepte 1) Anything that comes between you and the ground. 
- Shoes
- Mattress
- Tires
- Office Chair
[n6qiwbg] (score 9, diepte 0) Shoes For Crews. I’m not sure how the quality is anymore - but as a fellow big footer (15 EEE) - their boots always worked for me when I was on the line, were waterproof, supportive, non slip, and lasted me a bit before I had to replace them.
[n6rvw6q] (score 8, diepte 10) Sure but if I can expend a small amount of human effort to prevent it then that's even better. I'm not saying to not use it no matter what, I'm taking a crack at the problem first with HI.
[n6rl1g6] (score 8, diepte 5) This.  I’ve been in pain for 20+ years of it getting progressively worse and seeing doctor after doctor after specialist after specialist. I finally found someone who does this MFR technique(myofascial release) and it’s the one thing that helps a little - although it been a six-month journey. 

Point of the story is find what works for you and tell that doctor who tells you to stretch more to fuck themselves.
[n6qfm4n] (score 8, diepte 3) As a person with wide feet, they still are usually too small unless i go a size up. Certain brands like sketchers work for me tho since they make double wide.
[n6qboqu] (score 8, diepte 0) Those shoes look like they aren't allowed within 500 feet of a school.
[n6qe3ch] (score 8, diepte 0) There should be Continue Education classes about proper shoes because they end up hurting the rest of your body, and you won't feel those aches and pain until it's too late.  Also, high end places should absolutely have quality work shoes as part of the benefits.
[n6ro382] (score 7, diepte 5) It’s so nice to see someone else that gets it. When your feet are fucked, it will 100% effective every other part of your body.
[n6rojpm] (score 7, diepte 2) Get steel tip and strong soles, something about the way you stand is wrong and your body tries to balance itself. Could visit a podologist or even a neurologist if it's balance related.
[n6qkau7] (score 7, diepte 5) am not a kitchen person but definitely love Hokas. 

Add Super Feet inserts if you have pronation.
[n6qvkm0] (score 7, diepte 6) I have wide feet and awful old people style bunions. Literally the only shoes I can wear without pain are crocs. Luckily they make non-slip but I’m screwed if I ever have to dress up.
[n6qglct] (score 7, diepte 4) Feel your pain. Even with the widest available boots which is an H I think in the us still are slightly too small. I need like custom shoes
[n6ql065] (score 7, diepte 4) Try brooks they fixed me
[n6r2zfr] (score 6, diepte 4) Depending on your insurance (assuming the US), you're pretty likely to be able to see a specialist of your choosing without your primary care doc referring you (this could be different if you're on an HMO plan, or pretty much any kind of government-funded plan). A podiatrist may be able to help you, but if not, a physical therapist should be able to help get you sorted. If not, they'll be able to steer you to a specialty that can get you more clarity. Hope you get some answers and relief!
[n6qpfxx] (score 6, diepte 5) Hokas are expensive but they also have no break in period for me, they're always comfortable out of the box. l feel like that's somehow giving me extra value
[n6qso7e] (score 6, diepte 4) Was gonna say. I'm on my 3rd pair of Sketchers, 10.5 wide with arch support. Fucking 16000 steps a day on average with no foot pain.
[n6riduv] (score 6, diepte 6) If you need nonslip, most real combat boots are, especially those designed for the navy, and they come in most sizes.
[n6qlkfy] (score 6, diepte 4) I'll leave this here, try runrepeat .com, they actually measure the width and toebox width of lots of shoes, going by their measurements finally got me a pair of fitting shoes after trying for ages. Highly recommend
[n6qdy5m] (score 6, diepte 1) I would say water and not dried correctly afterward.
[n6qo4b4] (score 6, diepte 3) I like this, tires is one that I will find deals but never buy cheap, even tho every car I have has multiple wheels. Also replace every 5-7 years regardless of wear, that's how Paul Walker died
[n6r7ont] (score 6, diepte 3) As someone who reads the last half of sentences first, that typo made this very confusing.
[n6qdcr4] (score 6, diepte 0) you just gave Balanciega their next trend
[n6t1qie] (score 5, diepte 13) Yeah also this. I didn't even get to the privacy concerns.
(229 reacties met lagere score weggelaten)

=== THREAD 8joxw0 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2018-05-15  SCORE: 948  REACTIES: 99
TITEL: Burned my foot and a lovely customer videotaped me attending to the wound
POST (source_id=post):
Just woke up to a text message from my boss. He sent me a link to a YouTube video from a few months back. It seems some lovely soul out there hid in his car and filmed me picking at my foot for three minutes and then returning to work and touching peoples food without washing my hands... or at least that’s what he basically said in his video.

In reality, I had just been making tea, scalding hot water had just landed on my foot and caused a lovely second degree burn, I went outside to the parking lot to attend to my painful injury so I wouldn’t do it around people and disturb their breakfast, then went inside and told my work I would have to leave as I can barely walk without feeling intense pain. This pain lasted for two weeks. I had to constantly bandage and put ointment on my foot to heal it.

I cannot believe how awful people are. This sick individual just sat and recorded me and commented how disgusting I am instead of coming up to me, asking me what happened and maybe helping me (because I REALLY could have used help at that moment!) and posted it on YouTube like some undercover hero and acted like I had attempted to contaminate his food like he was a victim.

Customer service with a smile.

Edit: all right, I reported him for invasion of privacy. Let’s see what happens. I really wish that this person could just reach out to me and we could talk it over.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dz1m5ol] (score 330, diepte 0) He's probably one of those 'professional victims' who looks at everything as 'how can I get some attention for this'. That's the only way I can think of that someone would see somebody tending to a wound and then without proof claim they went back inside and touched food without washing their hands. I'm betting his channel is full of him 'uncovering conspiracies' and 'catching the bad guys' and just anything so that he can feel like he's important and brilliant rather than a sicko who doesn't have the brains to come up with a legitimate channel theme.
[dz1qndc] (score 156, diepte 1 OP) I reported it as invasion of privacy and the responding page listed a whole bunch of things they need to prove its me and that I have the right to take it down. It’s weird but yeah I’m emailing them when I get home to my computer and can write it out better.
[dz1n6w1] (score 137, diepte 1 OP) He has only one other video about oxygenating a rare breed of fish. XD
[dz1pvs4] (score 124, diepte 0) Can't you have YouTube take a video down if you are in it and didn't authorize it?  Maybe email YouTube and ask them.
[dz1bvh8] (score 91, diepte 1 OP) First off thank you for the kind comment. It was months ago so thankfully I’m much better (but do have a scar to remind me to be extra careful with hot water lol)

Second, I didn’t comment but my boss and his daughter (who doesn’t even live in the country anymore so that makes me feel embarrassed because obviously there was some kind of family message about me discussing this video with each other) did and they defended me and said what happened. I tried to message this guy personally and ask him to please respect that he had no idea what happened to me and to please take it down but YouTube has a rule now that you can’t get messages unless you confirm your identity with them. He hasn’t so I can’t message him. So in a way, they’re protecting HIS privacy and not mine.

Third, I’ve reported the video and asked a small few I know personally to do the same. I appreciate your offering the support to do it too but the vid only has like 40 views and I’d frankly like to keep it that small and not garner more attention haha. So even if he refuses to take it down, whatever it won’t affect me anymore as it really hasn’t affected me at work or any of our customers (we’re still craaaazy busy lol). I just wanted to vent about how crazy and unkind people can be. Thank you for being the exact opposite though! <3
[dz1r8mn] (score 80, diepte 2) What a horrible thing for someone to have to say.
" I couldn’t afford to go to the hospital "

America is a failed state
[dz1bb5b] (score 77, diepte 0) Omg :( first off I hope your foot is better second please tell me you commented on the video saying what actually happened! Second if you want more people to comment saying that he is horrible for filming you while you were obviously in pain  and injured rather then helping I will be more than happy to! It makes me sick to my stomach that this is what society has become filming people rather than helping (seen lots where bystanders film accidents etc rather then helping) not to mention making up a story rather then finding out what's actually happening!
[dz22mrd] (score 72, diepte 0) I also got a 3rd degree burn from the coffee/tea maker. 
205 degree water from the spout all down my chest, permanent scarring. 
My boss said “I can’t find the burn cream, do you want to try rubbing mustard on it?”  
Drove to the next door grocery store to get burn cream because it was 6am and he didn’t want me to leave until someone else arrived. They didn’t have any but offered me cooling HEMORRHOID  cream. I had to call my mom to come and get me because I was in *so* much pain. At the hospital, my boss texted me and said “when will you be back?” 

I can’t make this up, y’all.
[dz1yb09] (score 59, diepte 0) Good thing you didn't step on a Foreman grill
[dz22lza] (score 56, diepte 2) What a sick fuck! Doesn’t he know that fish need *water*, not oxygen?!
[dz1r08h] (score 53, diepte 0) That's a whole new level of fuck head I've never experienced.  You poor thing. I hope your foot feels better.
[dz29ubh] (score 52, diepte 2) Youtube rules are little different than the Government's rules. YouTube standards of conduct operate independently from any single countries law (though it may seek to follow it on occasion).
[dz1hgpl] (score 48, diepte 1 OP) I had just lost my insurance under my parents. I couldn’t afford to go to the hospital.
[dz1yoo5] (score 47, diepte 0) How could he even think that you didn't wash your hands? How could he see in the kitchens to tell whether that happened? Wouldn't he go immdeiately to your manager and report you then and there? Absolute coward.
[dz26w5f] (score 42, diepte 2) A customer took a picture of my coworkers and I and posted it on yelp saying that we were lazy and hanging around talking while there were empty tables. In reality I was the host and I was discussing with my manager a seating issue. The other person in the picture wasn’t even talking to us. He was making drinks.

When I saw that it infuriated me. The vast majority of customers not only have NO CLUE how a restaurant works but also assume that they are always in the right when judging a situation they don’t truly understand.

My coworkers and I all work our asses off as do the majority of servers because that is what the job requires of you. But customers just don’t get that.

Long story short I feel your pain!!
[dz1rj4e] (score 38, diepte 3) Correct! I can't afford to go to the dentist lol
[dz25yjz] (score 35, diepte 2) If you did this at work, it falls under workers comp. Your job pays for everything including time you have to take off for the injury.
[dz1zqim] (score 33, diepte 1 OP) I wish he would have come up to ME and complained if that’s what he thought. Like what is this bs going around that if you think a server is doing something wrong you just take a picture and then shame them for it? How is that helping anyone or anything??
[dz272v7] (score 28, diepte 4) I knew a guy who couldn't afford to go to the dentist.

**Knew.** Abscesses are no joke.

He's not even the only person I personally knew who died from lack of insurance.
[dz1wrxi] (score 26, diepte 4) Right?  Isn't degree deternined by the depth of the tissue damage?  Bone exposure has nothing to do with it.
[dz1w07g] (score 25, diepte 3) This isn’t accurate...
[dz26c1b] (score 25, diepte 1) Who doesn’t like waking up to the smell of fresh cooked bacon?
[dz2cek0] (score 24, diepte 2) Might not get it down for privacy reasons, but libel laws may be worth looking into.  
    
edit: JDeEnemy pointed out my crappy spelling of libel. (spelt it liable). Fixed now. Thank you.
[dz1u9gn] (score 24, diepte 1 OP) Thank you very much for that. My foot is fine just branded for life lol. XD
[dz2adeh] (score 21, diepte 4) Not all all. I've worked with people who've cut their hands cutting fruit, falling down stairs, burn themselves, and a cook who some how managed to stab himself in the stomach with a knife. That one was pretty scary. The only person to miss work was the cook and he was out for 2 weeks but was paid for it.

Doesn't matter how you did it. The only thing that really matters is if you were intoxicated or under the influence of some dope when the injury occured. Even then most places won't do a drop.

Legally every restaurant has to have insurance to cover problems like this. I just hurt my shoulder at work a few weeks ago and been seeing doctors that are all covered through my workers comp claim.

If they don't, they can get into some major shit.
[dz23egk] (score 21, diepte 1) All that great medical advice, and no one offered you butter?
[dz1mdfn] (score 19, diepte 3 OP) Then I am probably mistaken as bone was not showing (thankfully).
[dz2hu2c] (score 16, diepte 3) Bout to make them even more rare
[dz1gwir] (score 13, diepte 0) You got a third degree burn and didn't go to the hospital?
[dz1zov3] (score 13, diepte 4) I’ve had a third degree burn the skin was black and white gooey a little deep, but no where near the bone. This is from webmd “Second-degree burns (partial thickness burns) affect the epidermis and the dermis (lower layer of skin). They cause pain, redness, swelling, and blistering. Third-degree burns (full thickness burns) go through the dermis and affect deeper tissues. They result in white or blackened, charred skin that may be numb.”
[dz2kc6d] (score 12, diepte 2) Never use butter- no matter how much someone says it'll help- IT WON'T!! Stop the burn with running cold water or a bag of Ice or frozen peas wrapped in soft dish towel (never put anything not made for burn relief directly on the burn!)
[dz2a41g] (score 9, diepte 3) Does it really? I mean, id think theyd consider how OP was holding it and the procedure they used to do it compared to the handbook and wouldn't give workers comp. It seems almost farfetched unless they was hurt by someone other than theirself. I could be wrong.
[dz21u7f] (score 8, diepte 1) And then cook man meat on it.
[dz2t3as] (score 8, diepte 0) Another thing people who do this need to think about is they could be putting the worker in real danger. Maybe the retail/service worker is hiding from a stalker, or an abusive ex, or even (this may sound extreme but it's still a possibility) is in the witness protection program and here they go recording and then blasting a person's image, where they work, and in a lot of cases their location to the public.
I had an ex who became a huge drug addict & ended up stalking me and his other ex girlfriend, followed me all over town, forced his way into my apartment twice & tried to sexually assault me, called from different cell numbers all day & night, went to my parent's house multiple times trying to convince them to convince me to get back with him. When I got a job opportunity in another state and moved, I'd finally gotten away, I definitely didn't want him to know where I lived. He went crazy, asked all my friends where I was, went to my parents again, he was a nightmare. He's in jail now after assaulting someone else.
On Facebook & in the news I've seen videos where people film workers or take their pics and post it as part of their complaint, with the worker's face & name tag visible and of course the location is always mentioned, I cringe for them.

*Edited to delete a rogue comma that didn't belong.
[dz2aiqi] (score 6, diepte 5) That's so crazy. I think im used to everyone being blamed after my last factory job. They don't wanna pay out lol. I mean, if you use your boxcutter the wrong way then i wouldnt expect you to get workers comp but rather fired. Thats why i applied it to your comment.

Maybe they did get it but obviously.HR wont tell. Thanks for the info!
[dz2ny8w] (score 6, diepte 3) It’s actually very easy to get videos taken down if you are featured in them without your permission. Even if you are just in the background sometimes.
[dz2p23r] (score 6, diepte 4) Pretty sure it was a cannibal trying to get out of jail time. 

"Oh this? This totally isn't want you think, he just sort of burned himself on the stove, yeah? And this butter will help treat it!"
[dz2m334] (score 5, diepte 6) >I mean, if you use your boxcutter the wrong way then i wouldnt expect you to get workers comp but rather fired

you could get fired, sure, but they'd still have to pay workers comp since you were still their employee at the time of the accident
[dz30ybu] (score 5, diepte 4) Yes, that was sarcasm.
[dz2l4go] (score 5, diepte 4) Yes. I totally am. Will add an edit. Thanks.
[dz2tl2u] (score 5, diepte 1 OP) That’s awful! I’m sorry you had to go through that! That’s such an awful thing to fear. :(
[dz2alyi] (score 4, diepte 6) Anytime.
[dz2cf2z] (score 4, diepte 0) Keep us updated!
[dz2o455] (score 4, diepte 0) If legal action doesn’t help, send him over to the Facebook group “Entitlement is Stil a Disease”. They’ll harass him for you. That kind of behavior is just not right.
[dz209pn] (score 3, diepte 4) Perhaps a bit of an exaggeration, but still third dgree burns would need to be treated by a medical professional. From what I heard those are primarily cauded by fires and such.
[dz2jtbi] (score 3, diepte 3) You're thinking of libel, not liable
[dz2ojaf] (score 3, diepte 4) Then yay. Good stuff.
[dz3lerj] (score 3, diepte 3 OP) So I went through the removal attempt process last night. Apparently they have to contact him and ask him to remove it first. If he doesn’t do anything for 48 hours, I think they’re going to review it themselves and see if it violates their privacy standards. Soooo fingers crossed
[dz1zjcx] (score 3, diepte 1 OP) 😂😂😂
[dz28vnj] (score 3, diepte 2) Especially if you have Country Crock
[dz2ltfw] (score 3, diepte 3) I’m pretty sure they were being sarcastic. No idea what possessed people to put butter on burns years ago. It’s not helping, it’s just marinading the burn!
[dz2h72x] (score 3, diepte 1) OMG. So so sorry.  That's horrible.
[dz2r08a] (score 3, diepte 3) Nope, I just burned myself frequently in my years in the kitchen.
[dz2sjh2] (score 3, diepte 5) https://pubchem.ncbi.nlm.nih.gov/compound/allyl_isothiocyanate#section=Mechanism-of-Action

Allyl Isothiocyante (the taste in mustard) has anti-inflammatory qualities. If you have nothing else you use mustard until you get something better. 

For non-life threatening situations, simple remedies can work. 

Honey is great for a sore throat, and when sick with a cold, chicken soup has loads of vitamins and plenty of sodium to help with dehydration.
[dz3bvn3] (score 3, diepte 1) Yeaaaa I hope you gave them two massive middle fingers for not calling an ambulance or the manager going to the store to buy burn cream. Also a poorly stocked medical cabinet is now against the law in my state at least. So it’s mandatory to have an outside provider on site a lot of the time provide medical supplies unless you have proof that you do it yourself when an inspector comes through.
[dz2bxeg] (score 3, diepte 0) If it makes you feel any better. I can't find it on YouTube given the information.
[dz2h464] (score 3, diepte 0) What can you do about it? Can you claim defamation?  So sorry. I know how you feel. 
I was just getting into my car one say when I saw a young man having a nose bleed in the parking lot. We're talking huge nosebleed. It was just pouring out and all he had were his hands ....I had a huge stack of napkins in my car so I got out and gave them to him.  I asked if he was ok.  I wish this dumb jerk had done the same for you. I know how much that hurt!
[dz2p8uj] (score 3, diepte 1 OP) See THATS how people should be! Helping others and checking on them. Not hiding in the shadows filming them like some freak
[dz2h9g5] (score 3, diepte 0) Stay strong. 

  Absolutely do not let this affect your performance and well-being. 

  His action was obnoxious, however the only thing left to do now is to simply rock your job and do not mind the foolish people who believe everything they see on the internet. 

  Stress and nervousness is a subconscious manifestation of vigilance, of alertness, of the desire to do something - the thing is, there is nothing you can do about this. You reported him and maybe you'll win, but one of the things is that nothing ever gets entirely deleted from the internet (you can always find it, if you know some tricks) and the other thing is that people are getting more and more naive and easily manipulable. Perhaps you have one client (or even more) who secretly hates you and he spreads rumors about your work and you don't even know about it - you can bet that there are going to be enough people who are going to believe whatever BS he spreads about you.

  I've learned this from a lawyer actually, when I told him I'm interested what he considers to be the best trick to deal with people and he told me "Well, you've got to wake up in the morning and imagine that the whole world has the worst opinion about you, that they talk crap behind your back, that you've got to consider that many of them possibly don't love you and then after you realize all these things, you either crack or you become free." - He was right. 

  It's tough to bite the bullet, but the world is becoming dumber and dumber and no matter what all the motivational cliches claim, most of us can't do anything about it. 

  So **the paradigm shift is this: it's not about changing foolish people, it's about handling foolish people**.
[dz2pjxm] (score 3, diepte 1 OP) You’re so right. I will not let this guy get to me. And I know that none of my regulars will ever let this stupid thing affect how they see me (this guy isn’t a regular. I know who he was. We had just opened when this all happened and I only served his family and one other couple so he made it obvious who he was. Don’t recall seeing him again). Also I love your lawyers advice. :)
[dz2jsx4] (score 3, diepte 0) I wish I knew where this was and just harrass the poster.
[dz2ppfz] (score 3, diepte 1 OP) Looooove that page XD <3
[dz2q4cu] (score 3, diepte 2) Fun times indeed!
[dz2suiq] (score 3, diepte 0) u/Belle-ET-La-Bete Im sorry you had to go through that, I find your story is especially awful and aggravating because as if first filming you, but also filming you out of context, then posting that to publicly shame you without ever investigating if the situation he perceived was what was really happening wasn't bad enough, you were actually injured! He filmed and humiliated an injured person in pain publicly because he wrongly assumed something and didn't bother to confirm it or talk to management first. This incident really got me more irked than usual, I feel really upset and agitated for you.
[dz358j8] (score 3, diepte 1 OP) Agreed. I always try to look at the big picture on things like this. I seriously can’t even figure out how he got this idea in the first place. It’s not like I took my shoe off in the server alley and stuck it up by the window.
(33 reacties met lagere score weggelaten)

