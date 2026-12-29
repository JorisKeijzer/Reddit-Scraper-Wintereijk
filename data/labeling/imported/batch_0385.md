# Label-batch batch_0385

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
Schrijf het resultaat naar `batch_0385.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1hwubl1, 1mopzrx, 3dte9s, 93ocms).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1hwubl1 ===
SUBREDDIT: r/Construction
DATUM: 2025-01-08  SCORE: 69  REACTIES: 32
TITEL: Insoles for flat feet - Any recommendations?
POST (source_id=post):
I work a long 9-5 where I'm standing and kneeling all the time. By the afternoon my arches are absolutely killing me. I used to have dr. Scholl's, but they honestly didn't help. What are some good brands that will ideally last over a year?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m64akol] (score 7, diepte 0) Go see a podiatrist, I had custom inserts made and it’s been a game changer.
[m663ffc] (score 3, diepte 0) Best to see a podiatrist! I would avoid the high price I used to get charged in person, and now I just do it all online with Stride Soles. Really easy purchase process with their app.
[m664kyz] (score 2, diepte 4) Make sure you're using good quality boots and shoes and socks too. It all helps. They're pricey but you only got one body.
[m64d4ec] (score 2, diepte 0) Go to a podiatrist, they’ll take images and have ones made specifically for your foot. Mine were completely covered by insurance. Make a huge difference in my experience after trying a number of off the shelf products.
[m641skm] (score 1, diepte 0) You should look for a better quality work boot. Hiker boots may be better to support your feet.
[m64e7ae] (score 1, diepte 1 OP) Any recommendations?
[m647tpc] (score 1, diepte 0) keen makes a couple different types, new balance was my go-to for a while
[m691sq1] (score 1, diepte 1 OP) For how much?
[m6a6c08] (score 1, diepte 2) latelt i'm using the first ones-$45

[https://www.amazon.com/gp/product/B01N4KEYXW/ref=ppx\_yo\_dt\_b\_search\_asin\_title](https://www.amazon.com/gp/product/B01N4KEYXW/ref=ppx_yo_dt_b_search_asin_title)

[https://www.amazon.com/gp/product/B01N4KEXMC/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&th=1](https://www.amazon.com/gp/product/B01N4KEXMC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1)

[https://www.amazon.com/gp/product/B000XY9NYW/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&th=1](https://www.amazon.com/gp/product/B000XY9NYW/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1)

[https://www.amazon.com/New-Balance-Inserts-Metatarsal-Poseidon/dp/B09HN3QVKY/ref=pd\_ci\_mcx\_pspc\_dp\_2\_t\_3](https://www.amazon.com/New-Balance-Inserts-Metatarsal-Poseidon/dp/B09HN3QVKY/ref=pd_ci_mcx_pspc_dp_2_t_3)
[m64e6h4] (score 1, diepte 1 OP) What was the process like?
[m64ganp] (score 1, diepte 2) They scanned my feet, then uses some device that makes a mold and she adjusted it based on how I stand, walk etc. took about 30 minutes and I got my inserts a couple weeks later. Feet, ankles, knees back feel much better.
[m64nic2] (score 1, diepte 3 OP) How much?!
[m64ohbx] (score 1, diepte 4) Depends on your insurance. $500-$1000?
[m653ole] (score 1, diepte 4) I just had some made and it was about 600 dollars. Thankfully my insurance paid for it..
[m653h65] (score 1, diepte 3) Omg I'm having such bad knee problems, too the point I could barely walk. Physical therapy made it more aggravated. Finally saw a comment about insoles and I made an appointment and had them formed in this weird foam last Tuesday. Your comment gives me hope because this has been very frustrating.
[m665vbo] (score 1, diepte 5) I do. Well shoes anyways. Should definitely get new socks.
[m64ankf] (score 1, diepte 0) Check the our superfeet, they might sell something to accommodate your needs. Little pricey but worth it.
[m64e8li] (score 1, diepte 1 OP) What is the cost though?
[m64eqb0] (score 1, diepte 2) No idea the exact amount, $10 co-pay and that’s all I saw on paperwork for that visit. I want to say I remember the doctor saying they were a few hundred without insurance but I don’t remember exactly.
[m64stbb] (score 1, diepte 0) Some shoe shops will do a complimentary foot scan where they have you run on a treadmill and look at how pressure is distributed over your foot, and the motion of your arch through a step. 

A shoe can then be chosen to compliment your existing foot.

Insoles have worked for me. I ordered some from an Australian online retailer, and haven't had issues. You can also find them at pharmacies, and even supermarkets. 

Podiatrist can be worthwhile. They can tailor an insert to fit you more precisely.
[m691x7v] (score 1, diepte 1 OP) Haven't heard of the treadmill process. What stores do that?!
[m6ah9zb] (score 1, diepte 2) [The Running Company](https://www.therunningcompany.com.au/)
[m64x8z7] (score 1, diepte 0) I went to a podiatrist and he sold me Birkenstock insoles.  They’re stiff and work to put the arch back into your feet to take the pressure off of the plantar tendon. About $80 I think, last a year+. Need new ones once they lose too much of their stiffness.
[m64xe66] (score 1, diepte 0) Just got some from red wing dealer after they scanned my feet. Reasonable price compared to podiatrist. Wore all day today and feel good
[m64xo36] (score 1, diepte 0) Copied over from r/cowboyboots as you requested: 

First things first what boots are you wearing? Depending on the last and the arch shape built into the boot, it might be the boot rather than the insoles that are the issue. Signed, fellow flat-footer.
[m64yx9i] (score 1, diepte 1 OP) I wear Caterpillers, but in my free time i'm in Nike's so ideally it fits in both...
[m657n2z] (score 1, diepte 0) Get custom orthotics -- make sure they write down your weight. ADD 20lbs ... that way when you stand up - they should be set as thick enough that they do not collapse...

if cannot afford that - try Treadlabs -- 5 arch heights - pick one - $70 -- but i nowhere near a custom orthotic IF it is made correctly.
[m65mq86] (score 1, diepte 0) I wear running shoes OP - like, go to a specialty running store, tell them you don’t run but need good shoes/have shitty feet. The running people
know foot stuff, not as good as podiatrist but close second. Shoes are pricy (150ish for me) but I usually get about a year out of a pair doing hvac work.
[m65r93l] (score 1, diepte 0) Spenco polysorbs
[mae1z8e] (score 1, diepte 1) These work great for my (flat as a pancake) feet.
[mphfhwr] (score 1, diepte 2) Do you have pain?
[m65s0bg] (score 1, diepte 0) I have super flat feet and have alternated between the “Superfeet” green insoles and orange insoles for years and they’ve helped a ton.
[mlson9c] (score 1, diepte 1) I know this is kinda late but I see so much conflicting information. 

Are the super green insoles really good for flat feet? I thought it might be for high arches? 

I have flat feet too and I've considered this orthotic
[mlsuuxw] (score 1, diepte 2) I can’t speak for everyone else, but I’ve been using the super greens for probably 10 years. I have pretty flat feet  and I literally wouldn’t be able to function without them. I’m on my feet all day (construction).
[m668lbp] (score 1, diepte 0) https://fpinsoles.com/product/kingfoam-orthotics-test/

https://fpinsoles.com/product/gamechangers-elite/

I recommend either of these in the 3mm versions to keep them as close to the stock insole, especially if the boots already fit you great.

Kingfoams will probably suit your needs best as you will probably be switch between the two boots. They mold to your feet just using your body heat and walking around. They seem to have a bit more squish initially, while game changer soften up while you wear them .

The Gamechangers can be molded using body heat but using their instructions for using the oven will give you a better mold. However it is recommended to do the remolding process whenever you switch them to a new shoe.

The Kingfoams just needing to be slid in and molding within an hour or so.
[m68w7w5] (score 1, diepte 0) Good feet store is legit. Maybe one near you.
[m6ndczg] (score 1, diepte 0) I swear by these Skechers.. they’re the most comfortable insole I’ve ever owned, it’s a light but sturdy boot, and it was steel toe but you can’t even tell when wearing them. $80 https://www.skechers.com/work-tapter-st/77537_BRS.html?campaigntype=shopping&src=paidmedia&gad_source=1&gbraid=0AAAAAD-OiPJtFIO-lE2yWG68jEAsdlPbF&gclid=EAIaIQobChMI9Yvdj9zuigMVnzNECB1rJSn8EAQYByABEgJ2AvD_BwE
[m6sggbi] (score 1, diepte 0) I would go see a podiatrist. You could go to your local clinic, or even go online. My wife had a good experience with both, but the ones she got from Stride Soles online were a lot cheaper. There isn't as much gait analysis, but price to value with them is really on point.
[m75zntj] (score 1, diepte 0) Yesss!!  I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[me94s17] (score 1, diepte 0) Well, Usually, superfeet OTC insoles might just work for most people. But for my flat feet in safety shoes, I ended up trying some AFFORDABLE custom insoles around $80?: fitmyfeet, sprinsole, sooley, etc, which works just as good as those from clinicis to provide firm and comfortable arch support to reduce my foot pain after all day walking in warehouse.

=== THREAD 1mopzrx ===
SUBREDDIT: r/Teachers
DATUM: 2025-08-13  SCORE: 13  REACTIES: 32
TITEL: How do I get my feet under me?
POST (source_id=post):
So, I started my first teaching job last week. I did not student teach. This is my first experience teaching in a classroom — full stop. I am also in a master’s program. In the classroom, things have gone fairly well thus far. That’s not where I’m having issues. Where I’m having issues is pretty much everything beyond the classroom. I just genuinely have no idea how to get my feet under me when it comes to lesson planning/prep. I am the only teacher for my subject at my grade level. It doesn’t help matters that I’m working with a brand new curriculum (i.e., there’s no model to go off of until I get more settled in). I guess what I’m asking is this: Am I completely doomed to 16-18 hour days (pretty much including weekends) for the next year of my life until I have a curriculum put together? Do I have any hope of rest before Thanksgiving?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n8dxj8o] (score 21, diepte 0) I would plan on the fly, no more than a few days in advance, because things may not work how you thought they would anyway
[n8dyo7o] (score 11, diepte 0) I would also talk to someone who’s over you and your department. Someone who teaches your content or grade level. Get some support. If you’re a first year teacher, you should have some sort of support. Do not, I repeat. Do not try to do this all yourself. You will get sick. Set some healthy boundaries now. My first few years I found out who the person was over me and over them. I also found a mentor at another campus who taught what I did because I was the only one where I taught.
[n8e0cw6] (score 6, diepte 1) I feel that’s a good idea especially since OP doesn’t have a curriculum from the sounds of it. Just researching and trying stuff can help develop a repertoire.

Like the old saying goes: the only way to gain 20 years of experience, is to get experience for 20years.
[n8e0m88] (score 6, diepte 0) Every new teacher feels like they’re barely keeping their head above water. You’ve got the triple whammy of being brand new, solo in your subject, and working with a fresh curriculum. The good news? You don’t have to reinvent the wheel. Borrow shamelessly from online teacher forums, TPT, and district resources
[n8e0h2v] (score 5, diepte 1) Yes! You absolutely should be relaying on your colleagues to help you get through! Team, department, PLC, AP whoever you are working with directly.  If there isn’t a PLC, reach out to your admin team and ask them to recommend a mentor.

Not sure if your grade level but as a middle school teacher I can’t stress enough having policies and procedures in your classroom.  Your colleagues can help you develop these policies and procedures if you need help.  

Consistency is essential and never make threats if you can’t / won’t follow through. 

Finally, just remember that teaching is an extremely difficult job.  You are constantly making quick decisions.  Even veterans / strong teachers have really bad days and make the wrong decisions sometimes.  Shake it off and keep going.  You’ve got this!
[n8fx1c2] (score 2, diepte 1) Reach out to the teachers in other schools.
[n8dzunc] (score 2, diepte 0) I genuinely feel for you. I started teaching 6th grade ELA without any prior experience about 5 years ago. Thankfully, I had two teachers who were in my grade-level and teaching the same subject as me, so they helped a lot. I actually think you may have a bit of an advantage being the only one there because you can do whatever YOU want. This is your first year, so don’t go too hard on yourself. Keep it simple. There are things you are going to do that FLOP and you’ll be frustrated and then other things that you try out that go PERFECTLY! Took me a few years before I finally felt like I had some lessons I could repeat in the same way the next year, so don’t be too tough. 

The most important thing is establishing some type of relationship with your students. They will trust you and then be willing to put in more effort. Have a solid classroom management plan and stick to it and then do your best! If the kids feels like they can trust and respect you, they will do whatever they can to please you and do well! 

First year teaching SUCKS, hang in there! You got this!
[n8e2l0j] (score 2, diepte 0) Plug it into Ai! Use it for good, now don’t let it teach your class but just let it do the extra work. It’ll make it look real pretty too
[n8fg9tw] (score 2, diepte 1) I was also going to mention AI. 

Here are some AI tools that we were given last week in PD. Some seemed pretty useful. This was a sped presentation, so I wrote down notes applicable to me. 

Magic School AI - behavior intervention and accommodation strategies 
Chat GPT - step by step guides, IEP goals, PLAAFP, format matches our behavior support plan
Ludia - UDL formatted responses 
Napkin AI - create visuals from paragraph of text

Others mentioned - khanmigo, difit, brisk, almanack, padlet, peardeck assessment, cymath, and typeform (create quiz).

Canva and Edshed are two other great tools I learned about in PD this summer. They both offer a lot of great resources on their sites for free.
[n8e815c] (score 2, diepte 0) Been there, done that. My best advice is to arrange everything in the best way for YOU. You don't have a team, so feel free to try different things. Have a flashy lesson plan in your back pocket in case Admin drops in, but mainly get to know the kids and take notes for yourself.

Bad point: you are alone.
Good point: you are alone.

If folks seem a little standoffish, don't worry...turns out they are mainly jealous. Just be friendly, but be prepared to find friends elsewhere.

I volunteer for school events when there's something that seems desperate for help. Like maybe twice a year. Otherwise, get there on time (5 minutes early if that makes you too nervous), leave on time.

No one wants you to fail, but they're probably too busy to worry much about it.   Try not to look too confused and stay out of the way.

All will become clear eventually.
[n8fbhuw] (score 2, diepte 0) Every school has their own Google Drive of lesson plans from the previous years just ask for it
[n8fq8s0] (score 2, diepte 0) Many teachers regard planning as a pain, but to me, it was a help to keep me focused on the objectives and timing, rather than just filling class time with mindless "hands on" activities.

Your first year is going to be brutal in terms of the time required.  But, if you teach the same schedule next year, it will be better.  Many people think that teaching is "9 to 3 and summers free", but it is quite the opposite, if you want to teach well.

The way I viewed planning was to start from a broad overview and zoom inward to how the in-class time was spent, plus homework.   So you have, say, 20 main units to cover for the year, with "x" number of weeks, minus disruptions like standardized testing weeks, class trips, etc.   So you figure out how long to spend on each unit, on average. 

Then zoom inward to the learning objectives -- what are they and how do you accomplish them?   "The students will learn such and such content or demonstrate these skills"   -- how will you accomplish this objective?   In-class lecture?  Videos?  Assigned reading? What activities and HW helps with the objectives?  So you break things down to weekly and then daily plans.  

Then zoom in further to plan for segments of in-class time -- HW review 10 minutes, new material 20 minutes, activities, quiz/test time, etc.  Focus on having everything you plan relate to the objectives of the course, not just stuff to fill the time.  

I also learned to put the HW assignments on the board and have kids write it down as I took attendance, because I'd find that the class ended and it was a scramble to assign HW.  So do it first!

Keep copies of the plans you make this year because then next year if you teach the same course(s), you can re-use and improve the plans, refine the timing, and adjust the HW and activities done.

Also -- I sometimes had 2 sets of plans -- the school had a formal lesson plan format to be submitted, which differed from the nuts-and-bolts plans that I needed to actually run my lessons.  I wrote my nuts and bolts lesson plans, then pulled objectives etc to format them for administration.  Keep copies of the administrative lesson plans too -- you can copy/edit/paste them again next year to save time.

You are lucky being the only teacher of the subject -- having to keep pace with other teachers who have done it for years is really difficult, on top of everything else.  It may be that you don't finish the entire curriculum your first year, which is fine as long as there's no standardized testing involved.

Good Luck!
[n8e098w] (score 1, diepte 0) Use Reddit to find the content that you need. So many helpful posts out there. You do not need to reinvent the wheel because I’m sure someone out there has used or is using what you will be using.
[n8guqxa] (score 1, diepte 2) Doubling down on:
1. Teachers Pay Teachers (TPT). Saved my arse more than once.
2. Just stay a couple/few days ahead with planning as someone else mentioned. 

RE AI:
I would add Brisk AI and DeepSeek. 

I use Brisk for making tests or guided notes from YouTube videos and there are lots of other uses. It’s cool because you can adjust the reading grade level. 

Additionally, I have somewhat successfully used DeepSeek to create step by step instructions for my students. Just remember to proofread and double check any AI products. They are good, not perfect.
[n8ebqoa] (score 1, diepte 0) Buy shit off TPT if you have to, don’t re invent the wheel, and you absolutely MUST NOT work 12-16 hour days. 

If you left at contract time, what is the worst that would happen? Start from there and move backward. 

It takes teachers YEARS to refine and develop systems that help things flow smoothly. 

If you have a curriculum, read what you need for the next day, and if it means TPT so be it. Do the minimum required to get your lessons in, your first year will never be about the most wonderful engaging lessons. It takes so much time to get to a point where you can dive deep into lessons and activities. Right now your priority is keeping your head above water and ticking the boxes to get thru the day. 

You won’t have the most amazing lessons right now and that’s okay. 

Follow the teachers manual, prep what you need for the next day, and go home.
[n8el0kk] (score 1, diepte 0) Ughhh message me because I have great advice.
[n8emkcj] (score 1, diepte 0) You need to reach out to other teachers: in your district, in your masters cohort, from the curriculum company... Fund someone who will give you enough to slap together. It's going to be 12 hour days for a while (October is a slump for everyone)
[n8eztyg] (score 1, diepte 0) What grade are you teaching or if you're in high school, what high school class are you teaching (and at what grade level)?
[n8f09i4] (score 1, diepte 0) Get a few routines that you are comfortable with from Project Zero's Thinking Routines. Teach those routines to your students. Most of your teaching will fit into those routines. When planning note the routine you are going to use. All your materials are there to support your routines. As the students learn the first few and you are comfortable add more routines that you can use. 

The key is to not reinvent the wheel every time you plan. It should be plug and play. If one component isn't working like you want, pull it and plug in the new routine. Once you have that much of the planning becomes a post-it note and a general direction to move the students in.
[n8f20q4] (score 1, diepte 0) I've been switched around almost every year and need to start fresh/ build a curriculum. It's a ton of work! I used AI as much as possible, which helped, but it was still very time consuming. If you're luckier than me and get to continue teaching the same subject for years, your sacrifice should pay off. 

If you can find a curriculum on TPT that actually meets the standards, you can use that as a guide while you're creating yours, or just adapt theirs to fit your style/student needs.
[n8f6kd7] (score 1, diepte 0) First, I’m wondering what on earth possessed you to start a masters program before you have even taught a year. If it’s in education, what you learn will be pretty much meaningless bc you have no real life foundation. It may not be an option, but I’d recommend putting the masters on the back burner for a year or two

Second, get real familiar with AI. There’s dozens of them. Use them to get you started then fill in. For example, tell ChatGPT that you need a 10 day unit on the solar system. Then break it down by day. Ask for a detailed lesson plan that introduces the unit. Include a notes page and a fun activity.
[n8f8i2e] (score 1, diepte 0) I did a lot of Google searches for slides and assignments my first year. (Hell, 15 years later I still do). Then I modify them to fit what I'm doing. 

Saved me a lot of time, but yeah, first year or two I had to put a lot of hours into getting stuff ready.
[n8fgm2m] (score 1, diepte 0) Short answer: no. There is no hope. Your first year almost always sucks.
[n8g6nla] (score 1, diepte 0) Yes. It took me 5 hours of my weekend to plan.
[n8g7rt1] (score 1, diepte 0) Plan one-two days at a time for the first few weeks.  You need time to figure out what the students can do, how the learn best, and modifications you have to make for them. Some days lessons will be amazing. Some days they flop and you have to reteach the material in a different way.   After each day make notes about what worked or didn’t work and attach it to the lesson. I use capstone note for this and keep a paper binder of the lessons in the order I do them.  Then you’ll have a resource for the next time you teach it. You won’t have to start from scratch forever. 

Talk to the experienced teachers.  They can help you figure out how to get everything  done during the school day. You can learn what works for them and what doesn’t work for them.  That will save you some of the frustration you are feeling. 

You do not t have to grade everything the kids do.   If you wait along enough to look at them you won’t have to grade them at all. 😂

I would stick to working no more than an extra hour outside the regular school day. You could dedicate a couple of hours to work over the weekend, but please don’t do 18 hour days. Enjoy your evenings.  Go out and have fun on the weekends. To be a good teacher you must take time to rest, rejuvenate, decompress and have a personal life. That’s important to keep from burning out and crashing.  

It sounds like you only have one subject to teach. Imagine how hard it would be if you had two or three!
[n8gmzkn] (score 1, diepte 0) You mention a brand new curriculum with no model and then talk about putting together the curriculum. Did the district adopt a packaged program, or just adopt a set of standards/outcomes expecting each teacher to come up with something? If it’s a package, the publisher should have materials or even a support website available. If it’s more a set of standards, I would definitely start looking at AI to help set up a scope and sequence, as well as units/lessons. TPT resources would be great as you could probably find something that would keep the class engaged and learning while you figure everything out. Kind of like chips and salsa (and a margarita) to keep you eating while the chef creates your appetizer and entree.
[n8gq6ct] (score 1, diepte 0) First you must have some sort of frameworks to follow. Use that for your start. At least you can break it into sections. Then try ChatGPT. It’s crazy what you will find from that. Type in lesson plan for … and add grade level … week1 -2-3 or by the day. I’ve found it very helpful
[n8hsmon] (score 1, diepte 0) Reach out to nearby schools and teachers to see what you can develop or see what the state standards are for your grade level and subject
[n8k2ph5] (score 1, diepte 0 OP) Thank you to everyone for the advice. Some extremely helpful stuff.
[n8laz9b] (score 1, diepte 0) What subject do you teach? I started teaching in the exact same scenario. I didn’t student teach and was teaching a subject I didn’t have a degree in. I rarely worked outside of contract hours. I also had no textbooks or curriculum and I was the only teacher for that grade and subject. I think what helped me was doing a lot of research and finding things other people had already made. There are a lot of resources out there depending on your subject.
[n8lb779] (score 1, diepte 1) Also, I never planed more than a week ahead. You honestly just have to be one step ahead of the students. After this year you can take what works and what doesn’t and it’ll get easier

=== THREAD 3dte9s ===
SUBREDDIT: r/Teachers
DATUM: 2015-07-19  SCORE: 8  REACTIES: 32
TITEL: Are Toms shoes professional enough? (Female)
POST (source_id=post):
I'm teaching middle school and am wondering whether Toms shoes are professional enough. (If it makes a difference, I'm teaching in a Title I school and it is my first year teaching. I'm 24 but look younger. And also, normal dress shoes give me excruciating pain due to bunions and other fun structural problems in my feet ...)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ct8k5jy] (score 10, diepte 0) I wear nothing but TOMS. 
  
Most schools won't get on you for your footwear- teaching is a job where you're on your feet *all* day. A good administration recognizes this and acknowledges it. If your admin is harping on something like shoes, it might be time to find a different school; focusing on professional dress is often a sign that administration has little "control" in other aspects of the school day.
[ct8hzdo] (score 9, diepte 0) I've heard clarks are comfortable

People at my school wear toms and we're supposedly "business casual", but i would start more formal and feel it out based on what other teachers wear. don't wanna be the only ultra casual noob
[ct8qpzb] (score 9, diepte 1) Thanks, Dwight.
[ct8ozhm] (score 8, diepte 1) With that logic, Toms are a better choice than heels or dress shoes.
[ct8p8af] (score 7, diepte 0) I'm a huge advocate for Danskos. I resisted for a long time because I didn't want to spend the money but their clogs are so comfortable and last me at least two years with everyday wear.
[ct8xi3s] (score 4, diepte 0) In my experience, Title I schools expect teachers to dress more professionally than other schools. (I was told that this is because many students do not have the opportunity to see people in professional dress whereas students at more affluent schools have parents who wear suits to work everyday). Also, the higher the grade level, the higher the expectation for professional dress. 

I would not invest in buying a lot before school starts that way you can get a feel for what is acceptable for your school.  

At my daughter's school, Tom's, Chacos, and Yellow Box flip-flops are the norm for teachers. At my school, dressier shoes are required. 

I've found that Easy Spirit makes a lot of flats that literally feel like sneakers. They are so comfortable. While most of their shoes look "old lady," they have a lot of plan flats that don't look any different than more stylish brands, but they feel so much better.
[ct8hpad] (score 3, diepte 0) I wore toms almost all the time.

You might want to check some of the merrell barefoot flats. Super comfortable, neutral support and look more professional. They are great for the issues I have with my ankle.
[ct8krlq] (score 3, diepte 1) The only exception to this is open toe shoes. Those can be a ssfety risk for the teacher quite easily, depending on the classroom/population. If you are in SPED I wouldn't be mad if admin spoke to you about wearing open toes.
[ct8oolj] (score 3, diepte 1) > focusing on professional dress is often a sign that administration has little "control" in other aspects of the school day.

Sometimes. My admin cares about professional dress A Lot, but gives a great degree of freedom in the classroom. One day I asked him why , he told me (and we're in a high poverty urban area), that we have to sell education. We're competing against a lot of bad influences in the neighborhood with gangs and drugs that sell a very easy yet attractive lifestyle. The best thing, and I tend to agree, in such situation is to be respectful, be kind, and be sharp. He does the same with school uniforms. I stepped up my game after that.

This is a traditional public school, mind you. No fancy uniform games like I see in the charters. Though something can be said for it.
[ct8rgah] (score 3, diepte 2) I've never seen the office, but I have had to run with an incapacitated student (high school) in my arms, performed the Heimlich on a 300+ lb student,  tackle and subdue a student, and disarm students with knives.  Soft shoes, flip flops and leather soled dress shoes are a liability.
[ct8sri7] (score 3, diepte 1) I love my danskos as well.
[ct8vlxi] (score 3, diepte 0) I bought black Toms for student teaching/subbing and they're great. I think keeping them a simple color (black, brown, etc) make them look less casual with your otherwise very professional outfit.
[ct8iqft] (score 2, diepte 0) Well... I wear a lot of ballet flats, but I feel they are a little more formal than espadrilles. Personally, I'd play it by ear and wait to see what everyone else wears before buying new shoes. Some schools are quite formal while others are much more relaxed. As an example, at some schools I've worked in sandals were fine; in others, that was the kind of thing that would get you talked to by admin about appropriate workwear. 

If you do need a pair of more formal shoes (I dress formally on Mondays, and for parent-teacher interviews etc.) you could try shopping for shoes targeted at nurses. There are plenty of plain black shoes designed for people who are on their feet all day - maybe try a trip to the Athlete's Foot or somewhere of the like to try on a few pairs and see if there are any that don't cause you pain?
[ct92kau] (score 2, diepte 2) I spent the last three years working in Title 1 schools, and I completely agree. As a man and a coach I wear a full suit and tie every Monday at a minimum, and sometimes 2-3 times during a week. 

(1) Inevitability I get complemented on my "tuxedo" when I wear my charcoal grey three-piece. I take this as a brief learning opportunity to show and explain the difference in both type and appropriateness to students. 

(2) Pay attention to classroom management on days where you dress professional, it is far easier. Some of my teacher besties, who still dress like they are undergrads, often need me to step into their room to regain control, typically the suit does the job for me.

(3)  Poor or wealthy school, you are selling Education. Often times in the US, the professionalism and capabilities of teachers get called into question, especially in more affluent areas. If you are dressed like you are going to a ballgame at your job, you create a less than professional image of yourself to students and parents, and reflect poorly upon the profession.
[ct9dndf] (score 2, diepte 3) Exactly. I did notice a definite change in the way students respond to teachers who dress more formally. I don't tend to wear ties, particularly in the hotter months, but a suit without the tie does the same. I wear a suit four days a week now. As an ESL teacher, I've had the same students since year 1, so the transformation in behavior was not as swift. But I can tell a difference when I walk down the hall.
[ct8mfgr] (score 2, diepte 0) I wore some stormtrooper Vans when I couldn't find my work shoes one morning. Both students and staff got a laugh out of it.
[ct8mhox] (score 2, diepte 0) Male teacher here, but they make the exact same shoe for females.  I wear Birkenstock Boston clogs.  Closed toe, leather, super comfortable, and they last a reasonably long time if you take care of them.  I've owned the shoes for at least 6 years.  Best 80 Euro I've ever spent.  In a title I school myself, worn them for 2 years now and no one's said anything.  I've NEVER worn dress shoes to school.
Something to consider though: If you've got foot problems, see if you can get a doctor's note and wear tennis shoes.  Talk to your principal about your foot problems and see if you can get an exemption to wear a nice, professional looking pair of comfortable tennis shoes.
[ct8tkgc] (score 2, diepte 3) Care to expound on that?
[ct8sr5m] (score 2, diepte 1) ....you can do all that in Toms. Do you even know what Toms are??
[ct8t876] (score 2, diepte 1) Toms are comfy shoes. You can definitely run (not that you're supposed to), search a room for survivors, and evacuate in those shoes.

Also, "search a room for survivors"? You aren't a firefighter. Your only duty is to get kids outta there, not to go back in and look under burning beams of titanium for missing children.
[ct8xgwz] (score 2, diepte 1) I live in my Danskos. And they last for frickin' ages. I splurged on a pair or two every year for a couple years at the beginning of my career and I still have ALL of them now. My closet looks like a Dansko store...
[ct8xlzi] (score 2, diepte 0) When I was in college getting my teaching degree, I worked at a shoe store. I got to see the result of people not wearing comfortable or supportive shoes in their careers, and so when I started teaching, I wore what felt best on my feet (Danskos, Birkenstocks, Earth shoes, etc.).  However, because I had worked at the shoe store, I found all sorts of weird styles in crazy colors through old contacts. People (students and staff) notice my footwear (it's hard not to), but I've never had a problem in terms of it being labeled unprofessional attire.  I do have some TOMS, Jambu, Teva (yes, flip-flops!), and Simple GreenToe shoes that I've added into the rotation over the years.  I think if they feel good and the shoes go with the rest of your attire, then you're good to go!
[ct8krfy] (score 1, diepte 0) If I didn't have bone spurs that made my feet look weird I'd wear Toms. :(

I think they're fine.
[ct8mixw] (score 1, diepte 0) I'd say they are probably fine, as long as they are clean/look nice. Check out what other people are wearing as well.   I taught with people who wire Toms and people who wore heels everyday.
[ct8ogus] (score 1, diepte 0) Not a lady, but co-workers wear Toms all the time. The wedges seem popular with my co-workers right now. I'd say they're business casual. I'm big on comfortable footwear. Teachers, like chefs, nurses, and doctors, should wear comfortable shoes. For the men out there, they're expensive, but Allen Edmonds and slip of foam insoles are amazing. A leather foot bed that forms to your feet and a slice of airy dreams, you can't get much better than that. Ladies, if there is some sort of analogue, that's what I would suggest.
[ct8qs3h] (score 1, diepte 1) If you're an admin then maybe you should watch what shoes you were for that type of stuff. But I'm pretty sure you can do all of that in Toms.
[ct8tceg] (score 1, diepte 0) I have colleagues who wear Toms. My go-to comfortable shoes for work are Sanuks.
[ct8tr5t] (score 1, diepte 0) There are women's' crocks that are very very comfortable and look like typical ballet flats. My dog has eaten two pairs though, but they're my favorite!
[ct9cixl] (score 1, diepte 0) I thought you were asking if your coworker, Tom, was wearing appropriate shoes at first and was like, "She must be terrible to work with..."
[ctb35xv] (score 1, diepte 0) I think Toms are fine. You can dress them up or down. I actually have a pair of all black, suede Coach tennis shoes that I wear a lot, too, and with the right outfit they definitely look dressy and professional. I bought them after the first time I got knocked on my ass breaking up a fight in cute flats!
[ct8pqcj] (score 0, diepte 2) Yes.  And cross trainers better than toms and boots the best.
[ct8r8yg] (score -2, diepte 2) Most teachers dress inappropriately to perform their duties.
[ct8olar] (score -4, diepte 0) No!  You should be able to run, search a room for survivors after a natural disaster, and evacuate a classroom in your shoes.  Emergency response is a duty of a teacher, your dress and physical fitness should reflect this.

=== THREAD 93ocms ===
SUBREDDIT: r/Teachers
DATUM: 2018-08-01  SCORE: 4  REACTIES: 32
TITEL: Female teacher shoe discussion
POST (source_id=post):
I'm sure we have all heard the wise veteran teacher tell the new teachers to take care of their feet and knees. When I started this adventure everyone raved about Clark's. I have found their quality and support lacking in recent months. 

So ladies what shoes do you swear by?

Especially plus size ladies I need to hear from you. 

If it helps I wear a US size 11 shoe.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e3ep23s] (score 11, diepte 0) Birkenstocks. All day everyday. Expensive, but they last, have just the right amount of support, and have handled the size fluctuations through 3 separate pregnancies.
[e3eojld] (score 7, diepte 0) Bass!  I wear clunky clog looking kind of shoes from there and they last me all year.  I wear them almost every day.  You cute heel wearing teachers can shove your style up your rear! ;)
[e3ep2t8] (score 5, diepte 0) I wear Skechers GoWalk in the slip on style, this is a newer version of what I have https://www.skechers.com/en-us/style/15732/skechers-gowalk-evolution-ultra-dedicate/bkw

They're comfy and I don't have to wear specific socks, I'm all about the convenient comfort! I have to wear socks though, otherwise the shoes smell so bad haha.
[e3er51f] (score 4, diepte 0) Always said I would never buy a pair of shoes over $60...and I haven't. My staple black flat was originally found at Macy's, but now can be found online for less than $30. Bandolino simple black flats. I have had 2 pair in the past four years, which is pretty great for a pair of flats.

There is a shoe outlet store that had a wonderful sale (still going on) near me. The store is called "Shoe Sensation". They have a website, if you want to check for a local outlet! My haul from this store last week:

I found some Clark's sandals on sale. I paid $35 and am in love.

Rialto ankle boots, also have had 2 pair in the last 4 years (just bought second pair last week). They were on sale for $25.

Sketchers parallel trapezoid wedges are heckin' comfy, very slimming on the foot, and only $20.

All are exceptionally comfortable and I am happy to have gotten 3 pairs of shoes to cover all of the midwest's seasons for less than $75.
[e3ev4fd] (score 4, diepte 0) I am a size 10 and it is hard to find shoes that are not boats! I just bought a pair of SAS loafers and a pair of Rockports. While not super attractive, I spent two days at a Walking Depot trying on every shoe under the sun and they were the only ones that had the right support and fit. Danskos were not for me (I hate the feeling of them "falling off my feet" which they are supposed to do, apparently) and most others were either too hard in the arch or had not arch support at all. 

I had Clark's for student teaching and by the end of the four months, they felt worn out in the support. I bought Superfeet inserts (pricey, but worth it) for them so that I can still use them in the rotation.
[e3ewdtc] (score 4, diepte 0) When it’s warm out, I live in footbed sandals.  The kids always ask me if they’re Birkenstocks.  Nope.  They were like $12 on clearance at Kohls.
[e3f09td] (score 4, diepte 0) Keens. I have loads of sandals but have been investing in dressier loafers and flats. I bought a pair of “hiking” shoes off amazon and they look like really cute flats.
[e3f1coi] (score 4, diepte 0) I wear my Birkenstocks a lot. I also have a pair of awesome Doc Martens 1461s that are velvet brocade that I wear often.
[e3eo9hs] (score 3, diepte 0) Bob's/Tom's are my favorites. I prefer flats, anything with too much arch support hurts my feet.  

But I've also been told I'm weird for that.
[e3eof29] (score 3, diepte 0) People seem to love Dansko, I'm to try this year.
[e3f5jev] (score 3, diepte 1) Seconded! And you can repair them. I bought my first pair at 17 and resoled them for ~$30 maybe 2-3 times before I bought a new pair at 28. I'm 3 years into that pair and no repairs yet! Not even close. 

Oh, and I still wear the original pair when we go camping. Still feel great, they just look the age they are.
[e3ey0ud] (score 3, diepte 0) I have a pair of sandals from Eurosoft that I LOVE! I’ve had them for a year or so and they’ve held up OK but I wear them almost everyday of Spring/Summer and into early fall. They’re so comfy and inexpensive. I mean I wear them everywhere, to work, to the beach, the park, I wore them in a lake. I have ones with elastic bands and the bands have worn a bit (frayed some) but otherwise they have stayed up well. I’ll definitely buy another pair. I get a lot of compliments on them too (except from my mom, she thinks they’re ugly lol!).
[e3f1tii] (score 3, diepte 0) We are apparently not supposed to wear sandals with no back on them (used to be women couldn't wear sandals without heels!) so I think my Birks might be out.. they're not super professional looking anyway.

I was living in Target flats but my feet are having trouble now so I need to find a stylish flat with room for my custom orthotic. I'll be on the lookout for that soon.
[e3f5te3] (score 3, diepte 0) Croc flats
[e3fb7ht] (score 3, diepte 0) Plus sized teacher here- I started wearing sneakers and it has seriously changed my life! My feet used to ache every day after school and now they never hurt. 

By sneakers I don’t mean running shoes, more like slip on Vans or Keds or Converse so I can still wear cute (but casual) outfits.
[e3epmrx] (score 2, diepte 1 OP) That is unique. I used to feel the same way. I lived in Converse. My knees won't let me do that anymore. Something about turning 30 blah blah blah.
[e3etjbk] (score 2, diepte 2) I live in my Converse!
[e3epkv8] (score 2, diepte 1 OP) I like their Mary Jane's. So cute.
[e3esq7p] (score 2, diepte 1) I wear skechers flats. look like flats but feel like sneakers.
[e3ep76u] (score 2, diepte 0) Tieks. They are pricy, but they are the most comfortable shoes I’ve found.
[e3er3gv] (score 2, diepte 0) I wear Coach, Birkenstocks and Boden shoes. All well made, pretty and very supportive. I avoid thin soled shoes and thin heeled shoes. I stick with thickly soled flats that have some padding inside and supportive enough on the outside. I have tried Steven madden and easy spirit before ( I think made by hush puppies) they didn’t last long but were comfortable. The coach, bikensticks and Boden shoes have been a great investment because they have lasted for years, not mere months before falling apart.
[e3erght] (score 2, diepte 1) Same. I have very wide feet and the cheaper shoe is usually made with material that stretches more easily. I also only buy shoes that I can slip on and that I don't have to wear a sock. I have two sets of black shoes I purchased from Target. One is a flat and the other has a slight heal. I stay away from buying navy shoes as when you are in a hurry, navy and black look too similar and yes, I have made mistakes in the past.
[e3erqha] (score 2, diepte 0) I love Toms—I go through a pair of black and a pair of navy each school year.
[e3etk7f] (score 2, diepte 0) We have to wear dress shoes so I wear: sofft, pikolinos, earth, rockports... 
on Fridays I wear my hiking boots ( scarpa ) or my running shoes. 

If your feet are hurting, try bringing an extra pair of shoes and socks / nylons to change into mid day.
[e3i81ik] (score 2, diepte 1) Claim that the burks are for back support? It might fly! (One woman I work with wears them DAILY)
[e3f6m8m] (score 2, diepte 0) I'm a dude, but my wife and I both swear by SAS shoes. She's a average size lady who works in a pharmacy, and I'm a larger dude who teaches. The shoes are expensive, but the support is OUTSTANDING.
[e3gkz5a] (score 2, diepte 0) I still love Clark's but just got some new shoes I'm testing out this year. One was a pair of these cute Dr. Scholl's wedge sandals ([https://www.zappos.com/p/dr-scholls-barton-oxide-snake-print/product/9032745/color/735289](https://www.zappos.com/p/dr-scholls-barton-oxide-snake-print/product/9032745/color/735289)) and my go-to's all summer have been a pair of Natralizer sandals (they have straps so they can be worn at work too). ([https://www.zappos.com/p/naturalizer-canary/product/8947758?ref=pd\_vh](https://www.zappos.com/p/naturalizer-canary/product/8947758?ref=pd_vh))  

My pro-tip would be to shop Zappos because what I ended up doing there was buying five pairs and picking the two that worked best after wearing them in the house. The rest I did no hassle returns on.
[e3gxabe] (score 2, diepte 0) Vionic. They’re pricey but great. And cute sandals  etc.
[e3i7ykd] (score 2, diepte 0) Size 11 wide ! I have flatter feet, and love minnetonka moccasins (hard soled kilty), so soft and nice. They basically mold the suede to your foot! 
I also have some inexpensive champion sneakers with memory foam insoles,( payless or amazon), comfy, supportive, and easily replaced when they wear out. I wore through a pair of converse the first year I taught, and they cost twice as much to replace! 

Unsure of the dresscode expectations where you are at, but I wear a lot of sandals and it is acceptable where I am. I enjoy sanuk yoga sling sandals- comfy, cute, and the insole is made of yoga mats!!! Not my favorite for long distance walking or days running around campus- but amazing for in the room moving and standing.
[e3eoke2] (score 1, diepte 1) Weird.  Flats make he hurt all over from my toes to my head!
[e3fa25e] (score 1, diepte 2) I still love my converse for more casual days!
[e3epubi] (score 1, diepte 1 OP) My grandmother loved those but her shoes developed a funk and she always wears socks.
[eard55y] (score 1, diepte 0) I swear by Rothy's for cute flats. I'm recovering from a chronic foot injury and Rothy's are the only cute flats that accommodate my stupid, bulky orthotics. 

If you're tempted to try them, at least take $20 off.: http://share.rothys.com/x/9SoZVk

