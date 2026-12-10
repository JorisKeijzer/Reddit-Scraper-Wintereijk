# Label-batch batch_0256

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
Schrijf het resultaat naar `batch_0256.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1njuklx, 1x95z1f, 1y5f29q, 15gpmt2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1njuklx ===
SUBREDDIT: r/bunions
DATUM: 2025-09-18  SCORE: 28  REACTIES: 45
TITEL: Getting bunion surgery in a couple weeks- recovery and workout advice?
POST (source_id=post):
I am getting a midfoot metatarsal fusion on my right foot and tailor bunion correction. Doc says 8 weeks non weight bearing. I have knee scooter, shower chair, crutches, wedge pillow to elevate. Anything else? Also I’m a very active person, I’m planning to focus on core, upper body, and Pilates mat (obviously not on my foot) to workout: should I be considering something else?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[netbkes] (score 13, diepte 0) Make sure to have a cover for your cast in the shower, ice packs for swelling, easy to make meals, a table/tray next to your bed for your meds, your favorite snacks, magazines, games, etc.  I got a cup/phone holder for my scooter, which came in handy.

I've worked out since childhood and waa very concerned about missing my workouts. I'll be honest with you, the first few weeks it was actually the last thing on my mind. I did start lifting weights for my upper body around the 4th week.  I was NWB for six weeks and was allowed to use an exercise bike after that.  I had lapidus surgery, with akin osteotomy and EHL tendon lengthening on July 1.  I ride the exercise bike daily and continue to lift weights.  I started physical therapy the day after I was allowed to bear weight on the foot.  It has bern very helpful.

It's been a long recovery.
[netcylv] (score 5, diepte 0) I always like to caution the gym-goers (especially) to make sure you get a referral for PT. The exercises are not intuitive, not anything like you're used to, and you need the professional eyes on your stance and gait as you're going to have brand new mechanics to train and don't want to continue bad habits. 

For post-op recovery time, I recommend a shower boot and chair, shower wand, and a large container of antimicrobial soap (I prefer the foaming pump version from Walgreens). A pair of Crocs to wear out of the house. Also, a few pair of those super stretchy and fuzzy socks - you want the cheap ones that stretch out to cover your toes and foot while it's healing and chilly. 

Most importantly, ICE! For the first two months, I stayed connected to a cyrotherapy (an automatic water-circulating ice chest with tubing connected to a tubed pad I could put behind my knee). Then, I lived in the Forefoot Cooling Gel icepacks in the evenings. This was from about 8 weeks to 6 Mos post-op when I was heavy into my PT and needed the relief from achy joints just long enough to drift off to sleep.

If you have an HSA (health savings account), you can purchase all of the supplies, including the post-op orthotic shoes with pre-Payroll Tax dollars. Rules are different for FSA, so if you have that, you'd have to verify the rules. Best wishes!
[netjpox] (score 3, diepte 0) If you get that fixed right don't put any weight on is 8 to 10 weeks.
[neunpw8] (score 3, diepte 0) Wet wipes. For the first week, showering will feel like too much effort.
[nf1beg5] (score 2, diepte 6) That's what I'm thinking.  The need for more calories to heal. I'm not even someone who loses weight easily.  I work out everyday and eat mostly well to maintain.  I'm barely 5'2", so 10 pounds on me is a lot.  Plus, I'm just over 50 years old.  The only other change is that I cut all alcohol, not that I drink a ton to begin with.  I know alcohol affects healing and I wanted to have the best possible outcome.  However, I've read stories where some people gained weight.
[ney51au] (score 2, diepte 1 OP) We still have the ice machine thing from my husband’s ACL surgery- is this possibly the same thing?
[ney539l] (score 2, diepte 1 OP) Thank you!
[neyp79x] (score 2, diepte 4) I'm in Pa., Pittsburgh area. Why don't you do some research on this thing, and if you think you will use it, you pay the shipping and I'll give it to you!
[nf296hh] (score 2, diepte 5 OP) That’s very kind of you!
[ney5g0u] (score 2, diepte 1 OP) Yes I’m thinking it won’t be until around week 2
[neuw13i] (score 2, diepte 1) I see that he has a scooter.  I put the brake on my scooter and used it to assist me getting on and off the toilet, as well as getting into the shower.
[ney5o6w] (score 2, diepte 1 OP) Oh interesting- we have a small bathroom with the sink right next to the toilet so I might get by without it but will def consider this!
[neyc9dm] (score 2, diepte 0) I bought a cross body drink holder and a thermal cup with screw lid greatly beneficial for getting hot drinks from one room to the other. Getting meals from the microwave to any other room was more challenging, I don't have a table in my kitchen.  Carrying meals in large lidded containers in a carrier bag or using a perch stool in the kitchen were the only options for me.  I did get a cheap knee scooter and that was great, even though I didn't have enough turning space for it in my home. I had one foot done and was PWB, but I managed to get off the scooter to turn it round.  Not ideal but better than trying to move things around my home on crutches.  I have ME and long Covid, so I'm very short of energy most of the time, but I got through it.  I had a scarf osteotomy, 3.5 ms ago. The pain was controlled with morphine in hospital the first day and codeine since then and was never too bad as a result. I got myself unnecessarily anxious about what the pain would be like but I never experienced the extreme agony that I was expecting! 
I wish I had done some exercises in bed, because my butt disappeared completely during the six weeks I was in bed!
[netnk7s] (score 1, diepte 1) Doing the same surgery soon and thinking about the iWalk and a backpack to provide more mobility options. Good luck!
[ney4p49] (score 1, diepte 1 OP) I have the shower bag and got a laptop desk (like a breakfast tray but for laptops). I’m going to meal prep too- did you do full meals prepped or components and put together? I’m thinking full meals to make reheating easier.
[ney5o93] (score 1, diepte 2) I cooked components and then vacuum sealed them and placed them in the freezer.  I also have a little microwave steamer that I used for vegetable sides.  I kept boxes of protein bars on a table next to my bed and protein shakes in the fridge.  I had to switch to a higher calorie protein shake because I dropped about 10 pounds.
[ney74uv] (score 1, diepte 3 OP) Good to know. I’m adjusting my macros bc the decline in activity I’ll be doing but don’t want to lose too much muscle. Although it’s a moment in time- just don’t want to be weak afterwards
[neyjsqw] (score 1, diepte 4) I was a little surprised by the weight loss. It was probably the lowest I have been my entire adult life. I've been working on trying to get it back now. I did lose a good deal of muscle in my glutes and of course in the calf of the foot that was operated on.  I don't really think that I lost a lot of muscle in my upper body because I was always using it to lift myself up.

I forgot to mention earlier that I also bought a big bag of boiled eggs from Sam's Club. Inside of the bag, they have individual two packs of boiled eggs, which make a handy snack. I also like to buy the individual greek yogurt cases from their also.  Costco has some good sous vide egg bites that were easy to heat up in the toaster oven.  I also bought a wound healing drink called arganaid off Amazon and drank it twice a day.
[nf0gjmk] (score 1, diepte 5) I'm curious about the weight loss. I lost at least 10 lbs when I fractured my sacrum in 2012. At the same amount of food except for the first few days. When I talk about weight loss I'm talking how my clothes fit. I only get on a scale when I go to a doctor's office. So, it's not about atrophy, although it's rampant. Then in 2023 I suffered a trimalleolar fracture and lost at least ten. No changes in food. Now three weeks out of bunion surgery and I've lost weight. Again, I am eating no differently. I've a friend who has experienced the same. Does the body go into overdrive to heal?
[nf4rms5] (score 1, diepte 7) I cut out the alcohol as well until I can ambulate on two feet with confidence. It's been  replaced it with a dish of ice cream, peanut butter and chocolate chips, so eating fewer calories doesn't seem to be the cause, lol.
[ney70ba] (score 1, diepte 2) Yep - check if it's still working, and then the pad included will work for your needs. While you can ice your foot directly, I found that made my foot achy, so only iced behind the knee. You could also buy a different pad attachment.
[ney7b04] (score 1, diepte 3 OP) Got it- thanks!
[netd5vu] (score 1, diepte 0) Fantastic that you are thinking ahead this way. 
Even with the scooter, your left leg is going to be doing a lot of lifting. Literally. Keep those quads and glutes strong too! 
Good luck.
[netnt3g] (score 1, diepte 0) Doing the same surgery soon and thinking about the iWalk and a backpack to provide more mobility options. Good luck!
[ney591y] (score 1, diepte 1 OP) I’ll have to look into the iWalk- I haven’t heard of that before
[neyei8j] (score 1, diepte 2) Where are you located, Allyson? I bought an iWalk prior to my reconstruction 6 yrs ago, and never used it. Still new in the box! I was just too unsteady, as a senior, to chance a fall with it, but the concept is genius!
[neyggp1] (score 1, diepte 3 OP) I live in NJ
[nezncmg] (score 1, diepte 2) The Iwalk was extremely helpful for me. It allows you to be hands free. Moving around the kitchen and house was way easier and if I went to kids concerts or sports games.
[nf294co] (score 1, diepte 3 OP) Something to consider!
[nett6v2] (score 1, diepte 0) Get everything mentioned so far! The cooling gel booty or slippers are fantastic for icing. Add, a leg elevation pillow. My scooter has a basket, but I also bought a $5 backpack if I need to carry more stuff. I put my meals in covered plasticware, and drinks in my water bottle so that I can transport them via basket on my scooter. 

As you’re athletic you might want to look into the Freedom Leg. I’ve not tried the iWalk. The leg is spendy, but a true morale saver for NWB — your hands are free and you’re upright. Up and down steps, no problem. I cleared paths on my sloped acre and go for  walks with my kitten. I’ll be staining the trim on my windows soon, and plan to mow my tiny weed patch with a reel mower in a couple of days. Oh, and I’ve danced wearing it. I could go on. I got it for a tib/fib fracture in 2023 and am now back on it for 6 weeks NWB for bunion and what I call foot reconstruction surgery. Insurance may cover it for you — the maker has the code. Check out their website FreedomLeg3.0. There’s video of a woman walking on the beach with it and she was able to go to the gym and lift. 
 
Best to you on your surgery and healing!
[ney5crp] (score 1, diepte 1 OP) Thank you!
[neudege] (score 1, diepte 0) Just remember with Pilates that it will be difficult to get up and down off the floor. I’ve just had both tailor’s done plus a bone spur ostectomy on big toe. I am weight bearing and found it hard to get on the floor for core exercises. Was at least 10 days before I attempted it.
[neudf28] (score 1, diepte 0) Just remember with Pilates that it will be difficult to get up and down off the floor. I’ve just had both tailor’s done plus a bone spur ostectomy on big toe. I am weight bearing and found it hard to get on the floor for core exercises. Was at least 10 days before I attempted it.
[ney526m] (score 1, diepte 1 OP) Good call!
[neuomn8] (score 1, diepte 0) I absolutely needed a toilet seat riser WITH handle bars on each side to push me up enough to even grab a crutch. My doctors office didn’t mention this on the paperwork, but thankfully a loved one noticed - and I was able to get one install installed the day before surgery.  I would’ve had absolutely no way to possibly get up and down off the toilet at first without it. The seat bars are also handy to hold onto while I’m setting myself down on the shower chair due to the bathroom floor layout (it’s a shower tub combo so I have the tub height hurdle clearance to overcome lol)
[nezlvbo] (score 1, diepte 2) Yep, you’re right, that would work too! My bathroom doesn’t have enough usable floor space but that’s a great idea!
[nezlypy] (score 1, diepte 2) Give it a trial run :) best wishes to you!
[newd7d4] (score 1, diepte 0) Make sure you have a good support system. Those first couple of days are brutal. Make sure you can easily get in and out of the bathroom. If not, you might want to practice
[ney5sfy] (score 1, diepte 1 OP) Good call!
[neygbko] (score 1, diepte 1 OP) Yea I’m slightly concerned about losing too much muscle but know it’s a moment in time!
[nezq3ps] (score 1, diepte 1) Same.  I was so suprised how flat my butt was.  I couldn't even keep my pants up.
[nf02qxy] (score 1, diepte 0) I am 17 weeks post op and still healing. I am in theraphy and when I went to my follow up today with my foot doctor he bent my toe real good and I almost jumped out of the chair because it hurt so bad. He said it was due to the scar tissue.  Honestly your mind is not going to be on wanting to work out. It is a long recovery. This is my third bunion operation.Good luck.
[nf289qo] (score 1, diepte 1 OP) Oh wow- third! Same foot?
[nf3cwp5] (score 1, diepte 2) Once on my Right foot and twice on my left foot
[nfwcckg] (score 1, diepte 3) Why twice on the left?
[nfydhzf] (score 1, diepte 4) It came back because the 1st doctor who did it didn't do it correctly. Also the quack of a doctor with the 1st one wanted me to walk on it right when he was done doing it. I think the 1st doctor didn't know what he was doing.
[nhhx38w] (score 1, diepte 5) Might be worth getting a second opinion.  I’m 16 weeks post op and no pain when it’s bent.  It’s odd that you are hurting.  What’s that pain like?
[nf06wjd] (score 1, diepte 0) Do you have pain? And is insurance covering it?
[nf287cd] (score 1, diepte 1 OP) Yes and at the top of my foot because it’s causing my step to be off. Insurance is covering
[nf234qe] (score 1, diepte 0) I forgot to mention before, but another thing that came in handy was a grabber tool to pick up hard to reach things. I even used it to pick up my doordash orders off the front porch. Also, I have tall ceilings in my bedroom with heavy curtains, so I ended up getting a drapery pull rod that could push the curtains open for me without too much work.  I took arnica tablets to help with bruising and used a cast scratcher while in my splint.
[nf284nn] (score 1, diepte 1 OP) That’s not a bad call!
[nfbgfmy] (score 1, diepte 0) I had bilateral SCARF osteotomy less than 48 hours ago. The pain has become more manageable after the first 24 hours. I get around the house using a computer chair, which makes sliding onto a toilet easier than a knee scooter. Have kept my feet elevated and stay mostly in bed, but I plan on doing upper body exercises and alternate leg lifts soon for improved circulation. Hydration helps a lot with the swelling. Good luck!  This, for me, has been one of the best decisions I have ever made. Your right foot bunion looks pretty much the same as my left foot protrusion. It was already dislocated by ortho standards and resulted in a plantar plate tear because of the instability
[nfc3hb4] (score 1, diepte 1 OP) Thank you for the tips!! Wishing you a speedy recovery!
[nfc66rx] (score 1, diepte 2) Thanks and you as well!
[nfjc0sk] (score 1, diepte 0) Best thing that I can add to this conversation is the following that you should get for the shower cover for your legs 

Visit the Store, Mighty-X
Mighty-X
Visit the Store
4.4
4.4 out of 5 stars
(3,303)
100% Waterproof Cast Covers for Shower Leg - Tight Seal - 2pk Reusable Adult Full Leg Cast Protectors - Thigh, Knee, Ankle, Foot - Strong and Durable
Amazon's Choice
1K+ bought in past month

I had bunion surgery done 1 year, I had Taylor bunions done and a ligament replaced on both feet second year, third year I just had four toes on both feet and a redo on the ligament of the second toe on my left foot and I used the same shower bags for both my feet for all three surgeries. When you get them you're going to think it's not going to work but trust me these bags do not allow any water in at all.
[nfqy7nq] (score 1, diepte 1 OP) Thank you! I got one but if it doesn’t work out I’ll order the one you suggested
[nhhy1j1] (score 1, diepte 0) I would add that there are workouts you can do lying down.  Front leg lifts while tightening the thighs, side leg lifts while on cast /boot.  Ankle pumps that strengthens your calves, do a lot on both legs.  Leg up in the air for Vs and Us.  On your tummy (later) and back leg lifts for your butt, supermans, leg bends.  Keeping lower body from muscle atrophy will help you recover faster.  When you feel heat, ice and elevate and do them in smaller increments.  10 min, 10 min rest etc all day.  That’s how I stayed sane while watching breaking bad again.  You’ll be able to do some sitting workouts and this is where you might see swelling.  Not necessarily bad just don’t let it linger too long.  Elevate, ice foot above knee, knee below the heart.  Hope you got a wedge that makes this easier.
[njjup5s] (score 1, diepte 0) I ordered factor meals and they’re really good.
[pen4n8g] (score 1, diepte 1 OP) I wore regular shoes bc other than where my bunion was, I don’t have wide feet and wide shoes were too big. I just had to find shoes that either my bunion wasn’t sticking out of (bc I personally can’t stand that look) or shoes that weren’t super tight where my bunion was.
[peny574] (score 1, diepte 3 OP) For running/working out I wear brooks. For “nice” work shoes, I got some comfortable flats from vivaia. Also old lady brand aerosoles actually had some cute platforms!
[pekl9x5] (score 0, diepte 0) What shoes were you able to wear here?
[penx1v6] (score 0, diepte 2) So what brands were those that meant all of those specifications? Do you happen to have a picture of any of them?

=== THREAD 1x95z1f ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-10-18  SCORE: 0  REACTIES: 45
TITEL: Question about shoe accommodation
POST (source_id=post):
Just curious, does anyone here who works at Amazon, have an accommodation for wearing those plastic shoe caps that you lace up, because you cannot wear the safety shoes? Im asking because I'd like to know exactly what type of foot problems you have (if that is something you are willing to share,  if not please DM me if needed) to see if its something I am currently going through with my feet and see if its possible to get the shoe cap covers  (not toe caps )Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[phihzz8] (score 8, diepte 0) You can get accoms, but what is pictured are metatarsal guards and do not provide required protection for the toe box technically.
[phiprp5] (score 8, diepte 0) Yes, I have these accommodations. I have planters fasciitis and tendinitis in both feet. My podiatrist told me to immediately stop wearing the composite toed shoes and said they're terrible for our feet.
[phiopw9] (score 7, diepte 0) Just wear the shoes bro
[phipvp6] (score 6, diepte 0) There are people who have gotten them for cases of severe plantar fasciitis or other issues like cerebral palsy or foot surgeries that I know of but it’s going to depend on the facility and the management.
[phihsmz] (score 4, diepte 0) That's going to be a hard no
[phirbrm] (score 4, diepte 2) It's a lot of pain that pain reliever doesn't take away. It can take months and months for your feet to heal and with these shoes, they never will. I ended up using a place called Fleet Feet and they measured me for better shoes and I got insoles. A bit pricey but worth it.
[phii7zl] (score 3, diepte 2) Wtf really? Safety wouldn't even allow outside hearing protection at my site. That's just crazy world
[phitppl] (score 3, diepte 3) Well, I'm sure there's a partial truth. OP is telling it, but the other employees they've seen wearing them, stating they were "approved as accoms" are probably wearing ones that aren't, kinda like people buying their own Orange Headphones and saying their Amazon approved (Because they're orange)
[phixgtl] (score 3, diepte 2) You can return the shoes for a whole calendar year IIRC. You can literally try as many as you want to find the right ones. They’re not horrible for you, you just don’t know how to shop for shoes that fit you😭😭
[phizggt] (score 3, diepte 3) Oh hell yeah, I have been thinking about going to fleet feet for soles. It's either there or the red wing boot store. They offer something similar using a machine to measure the pressure points of your feet and then recommend insoles based upon results. I'm def going to fleet feet, there's one 5 min away from me. THX, ENJOY YOUR WEEEEKEND 😎🤟.
[phingsc] (score 2, diepte 4) They won't even allow ones with no audio at mine. Guess it shows how different sites can be. We do get the approved headphones with music they sell of course. But only the specific stuff they sell or approve.
[phioqdp] (score 2, diepte 5 OP) I'm just glad i can listen to music tbh, for years it was prohibited until they came up with these headphones
[phitz9e] (score 2, diepte 4) I need to transfer there..WYA?
[phj0eri] (score 2, diepte 5) Many fc you can listen to music as long as you buy the headphones they sell. Some departments will not allow them at all though. Most things on dock you need the awareness for example
[phihzd7] (score 2, diepte 0) Some people do at my site. I don’t have any information about it though.
[phioehf] (score 2, diepte 2) Not true.
[phiot9g] (score 2, diepte 3 OP) What's not true?
[phivyz0] (score 2, diepte 2) You just need to find the right fit and shoe for you then stick with it

Size an entire size up
[phiou5i] (score 2, diepte 0) Ex- specialist here: its a case by case basis, because many people are diagnosed with many foot problems that straight up cause them pain, its going to vary how long it takes for you to be approved for metarsal guards. It doesnt protect your foot like an actual composite toe but it at least helps things falling down on it.
You're not gonna get a diagnosis from people because unless you've got a tight relationship with your doctor, hinting to making them diagnose you with something isnt going to make the paper push faster. The doctor has to rule that you straight up cannot wear the safety shoes.
Amazon should accommodate you at that point because it becomes "injury prevention" more than accommodating any potential foot "problems" you have.
[phiqfx0] (score 2, diepte 1 OP) Thank you sm! Yes, they are I noticed a huge difference when I got my walking shoes and started wearing thr caps, the pain is gone (i wore caps because they were considered okay and now they are trying to say the FC made a mistake and you cant wear them anymore unless you have an accommodation " thats why I'm going through all this
[phjm0xz] (score 2, diepte 3 OP) That sounds awful, I will definitely avoid those then
[phiyv4b] (score 2, diepte 0) I tend to wear my metguard redwing boots. Nobody bats an eye. I mean, if you decide to wear a "safer" pair of shoes or boots I don't necessarily see an issue. Sure you have to make an "accomodation" for it, but for the most part they don't really care... Well at my facility they don't. It's not like someone is in the warehouse constantly staring at people's shoes or boots to make sure it came from a check list of shoes from zappos. Ultimately though, I'd just wear what they offer because you don't really need more than safety toe, metguard is a bit overkill and what you posted would be beyond cumbersome.
[phigc84] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[phiirqa] (score 1, diepte 3 OP) Yeah and also here at my FC they allow people to wear outside hearing protection.  As long as its not over the head headphones like Beats, you can bring your own
[phk9i0l] (score 1, diepte 4) "Allowed" as in approved, or allowed as in "no one says or does anything until they suddenly decide to crack down"? I guarantee the _official_ policy has never been announced as "It's okay to wear whatever you want as long as it's not over the ear", especially since over the ear is allowed as long as they're the approved models.
[phivf9z] (score 1, diepte 1) Why do you reply with confidence when you're completely unaware of how amazon accommodations work? You're wrong. So respectfully STFU.
[phikb52] (score 1, diepte 0) Im severely flat footed and only wear completely flat shoes as any tiny arching in the shoes kills me. Even woth thia I couldn't get an accommodation and just settled on steel toe skate sneakers.
[philpm9] (score 1, diepte 1 OP) Ugh thats awful, I fuckin hate these shoes
[phj9yr1] (score 1, diepte 3) Yes. This!!!! I tried 4 pairs before I found one i liked. I get the skate shoes and get a wide version. Volcom or DC.
[phirvo3] (score 1, diepte 1) > Amazon should accommodate you at that point because it becomes "injury prevention" more than accommodating any potential foot "problems" you have.

Not too sure about that. The last time my site had associates with doctor's orders that they couldn't wear safety shoes, they were simply placed on MLOA/unable to accommodate.
[phm7vez] (score 1, diepte 2) It heavily depends on if the safety manager wants to avoid a recordable injury.
[phm8a0k] (score 1, diepte 3) That doesn't make sense. If the restriction is not due to a work related incident, and the associate is placed on MLOA, how does a recordable injury occur if AA isn't even on site?
[phm8t0y] (score 1, diepte 4) An AA can literally say "the work aggravated my foot and my site wont accomodate me", (of course if theyre on LOA theyre not at work) but theres plenty of times when the AA will deny leave, work without accommodations because they need the money, and say they have an injury related to work.
[phmfnsd] (score 1, diepte 5) Fraudulently claiming a workplace injury is fraud.

Maybe this will fly in states like California. Where I'm from we simply conduct an investigation and if found fraudulent, report them to the labor board/workforce commission.

My previous site frequently denied safety shoe restrictions - in my nearly 2 years there I can't recall a single case we approved. No issues.
[phmgddz] (score 1, diepte 6) Not necessarily. I recommend you read the wellness policy and read the osha policy. This has happened dozens of times. Actually read the shoe policy too, because it specifically states in there that all options have to be exhausted in this process, not "send them home if they cant be accommodated for shoes"
[phjh501] (score 1, diepte 2) I have the shoe accomodations. But the picture shown above is not allowed in Amazon. The learning team will provide you different Amazon approved metatarsal guard which is more heavy than the composite shoe. Which you have to wear on the top of the regular shoe..it was more heavy and caused so much discomfort. You can't move fast to hit the rate. So I told them I don't want the protection and I am managing with light weight composite toe shoes itself .
[phiqm9d] (score 1, diepte 1 OP) Ty!
[phii0mz] (score 0, diepte 1 OP) There are people at my fc that wear them and they have accommodations, like over 50 people
[phj02j9] (score 0, diepte 2) Well what is pictured is actually not allowed at all. They are actually speaking of a similar toe protection. So maybe stfu yourself. The ones pictured do not protect the toe whatsoever and are not allowed in the facility involved. Additionally I'm confident absolutely no one in my fc will ever get that accommodation approved.
[phip90h] (score 0, diepte 1 OP) Thank you for this!
[phii834] (score -1, diepte 1 OP) Ty!
[phigrjm] (score -2, diepte 0) You need to wear the safety shoes
[phij9iw] (score -5, diepte 1 OP) These are the exact ones people are wearing here, they showed me. But don't have accommodations they just wear them cause other people who actually have accommodations wear them and they can't look into your medical file unless you are a L7 or something
[phip00l] (score -15, diepte 1 OP) Stfu, they are horrible for your body BRO ,and If i can get accommodations I will

=== THREAD 1y5f29q ===
SUBREDDIT: r/Construction
DATUM: 2026-11-25  SCORE: 8  REACTIES: 45
TITEL: Cold feet all the time, help!
POST (source_id=post):
I mean other than seeing a doctor, I can be moving and sweating and I'll have cold feet, especially in the morning.

Tips and tricks? Some food or spices you swear by?

Thanks in advance!

Cold in Canada

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19t6jgaols4g1] (score 26, diepte 0) Get your vascular circulation checked out. Most commonly hands and feet will be cold if you have poor circulation.
[19t6josjs6lj5] (score 9, diepte 1) Get your blood pressure checked too, my cold hands and feet were caused by my blood pressure being too high, and getting on blood pressure medication solved it.
[19t704atgcl8i] (score 6, diepte 0) What it is moist feet. Get you some vapor barrier socks and wear them under your regular socks. Its not for everyone but having your hot wet feet sweat not evaporate is the goal
[19t6jq9wj3tdx] (score 5, diepte 0) See a doctor, your blood pressure is probably super high

There are no 'food or spices' that will fix this
[19t6k6p9tpif5] (score 5, diepte 0) Get your circulation checked.

I have poor circulation and mild Reynauds that I just live with. In the winter it's making sure my feet are warm at all times so I don't accidentally break toes. 

I buy my boots slightly big and wear compression socks and wool socks year round. Damp feet will easily become cold feet. The compression socks help me so much. I have fairly narrow ankles compared to calf but if I don't wear them I have sausages by end of day
[19t6ufqql1e2o] (score 5, diepte 2) If you can find them get the NATO army socks, there is a thin sock liner and thick 78%wool outer sock  they are thick so you need an insulated boot one size larger than normal. One other thing,  take your insulated boot liner out at night to dry.
[19t6lnqnmk29x] (score 5, diepte 1 OP) Instructions unclear, boots fell off while climbing ladder
[19t6kaxyd0zuo] (score 4, diepte 0) Toe warmers
[19t707i60st4x] (score 4, diepte 1) Bingo, aside from just poor circulation they are probably getting hot either working or the drive in, feet start sweating and the socks get damp then it's game over.
[19t6jl97ha64g] (score 3, diepte 0) Double foot beds will help with insulation.
[19t6m29kdlbid] (score 3, diepte 2) Can also buy seperate boots for winter slightly bigger and double the wool socks. Buy good insulated boots. Wool is key to keeping your feet dry and cozy
[19t70c2i6t7r4] (score 3, diepte 2) Yep its the drive in, the defrost/foot setting that starts it off
[19t6keg8m83np] (score 2, diepte 4) Get them entirely off the floor. A mat is just going to get cold too.
[19t6jqtwg3b0l] (score 2, diepte 0) I have wide feet and I dont want my toes to touch the front of my boots this leaves room for thicker socks. But yeah man Canada is cold, I dont think you can stay warm in regular work boots without warm up breaks or foot warmers
[19t6l252w71c2] (score 2, diepte 1 OP) I'll look into compression socks
[19t6l0hgqoo76] (score 2, diepte 0) One exercise that may help increase circulation.  Sit with your feet up ( like in a recliner) with your feet overhanging.  Imagine your big toe as if it was the tip of a pencil and draw out each letter of the alphabet, first lower then uppercase A-Z. Twice a day both feet.
[19t6lccyhcneo] (score 2, diepte 0) Stop lacing your boots up so tight.
[19t6ne1p2n0xx] (score 2, diepte 0) I’ve got some socks called “sealskins” they’re fucking warm as shit and waterproof. Uncomfortably warm sometimes.
[19t6no8wga2dg] (score 2, diepte 0) wool socks
[19tch9zd0bvya] (score 2, diepte 1 OP) Love it!
[19t6jc7qkkg3k] (score 1, diepte 0) Are your boots stored in the cold?
[19t6ji1v0ksqq] (score 1, diepte 1 OP) Nope, stored in ambient (15-20 degree celcius) temp.

Not hot but not cold
[19t6kcu08fwjm] (score 1, diepte 3 OP) Yup, so maybe a mat below them would help?
[19t6ki3cfd8ci] (score 1, diepte 5 OP) Will do
[19t6maeu7o7eq] (score 1, diepte 1) Yeah my first thought was, are they keeping them in their trunk overnight?
[19t6mk9tkg60y] (score 1, diepte 1) I bought some sheepskin boot liners last winter. I was amazed at the difference in the warmth of my feet.
[19t8l7vzvc41v] (score 1, diepte 1) Alpaca socks help immensely - from another canadian
[19t6x8wiz7zib] (score 1, diepte 1) I use them on my early morning bike ride, no more cold feet
[19t6m4rdy5dog] (score 1, diepte 0) Your problem seems bigger than mine, my feet aren’t cold when I’m walking. I just got heated socks I’ll turn them on for like 30 mins at a time to get my feet back to normal.
[19t6qtksxl4eb] (score 1, diepte 0) Too thick of sock also could be a problem  sweating too much
[19t6v7xa14qyq] (score 1, diepte 0) Bama socks
[19t70l8elsio5] (score 1, diepte 0) Wash your feet and dry them thoroughly. You can wash them with 70%-90% rubbing alcohol too. Get some very powerful anti-perspirant, not deodorant … anti-perspirant.  
Not a spray. A roll on, or a stick.  
Rub it liberally on the soles of your feet and all over and between your toes.  
Wear knitted wool socks. Home made are best.  
This should hold you 10-12 hours in the cold.
[19t75o50nrblt] (score 1, diepte 0) Smart wool socks !! Even when wet your feet will be warm
[19t77coa1xa4h] (score 1, diepte 0) Timed release niacin.
[19t78s4p44ubn] (score 1, diepte 0) Alpaca Socks, they changed my life as I have the same problem.  Alpaca socks from Chetwyn Farms and Gleerup slivers have made like 100x better and I am regretful it took me so long to discover both.  Hope that helps from a fellow icefoot.
[19t7ni4cu43uq] (score 1, diepte 0) Long Johns. Never go out without them
[19t86o87svslc] (score 1, diepte 0) I use a product called Carpe that inhbits my foot sweat and I bring a second pair of socks to change in to. A liner under a wool sock helps a lot also because it wicks the moisture away from the foot. If I am going to be at a job for a couple of days or more, I also bring my boot dryer so I can put in a warm pair of socks and gloves when I need them.
[19t8vjefupgn9] (score 1, diepte 0) My dad had the same issue. It went away when he started wearing white socks. The dye in colored socks made his feet sweat.
[19tcdmaba12th] (score 1, diepte 0) Yes. I have the same circulation issues as you. 

Go to the grocery store and buy a container of cheyenne pepper.

#1 Sprinkle it in your socks and put them on along with your boots.

#2 (most importantly) wash your hands so you're not inadvertently rubbing your eyes or face or you'll be sorry. 🔥

You'll definitely feel the heat but you will need to reapply it the next morning as it will only last for the day.

Funny. It was my Canadian friend that gave me this tip!

Hope this helps you! 😃
[19tgrlp00soec] (score 1, diepte 2) that's terrible advice (funny tho), but doubling socks or buying nicer ones can help
[19thoowpz5wg4] (score 1, diepte 0) Cork insoles. Sole makes some, they are great.
[19thr193821z6] (score 1, diepte 0) Change your socks man. Might not seem like it but the tiny amount of sweat from being warm for a short time will freeze you. I change mine 2-3 times a day in Canadian winter. Also Bama socks. Swear theyre incredible.
[19t6jmkrs6f7o] (score 0, diepte 2) On a concrete floor?
[19t6vwda73nup] (score 0, diepte 0) Garbage bags. 

Sounds dumb, but they help retain heat. Now that creates sweaty feet, so there’s a follow-up problem. Myself personally I keep reusable hot packs in the truck and then stuff them into my socks near my ankles if it’s really cold.

=== THREAD 15gpmt2 ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2023-08-03  SCORE: 27  REACTIES: 44
TITEL: AP3: love em, but can I deal with toe discomfort?
POST (source_id=post):
TL;DR: AP3’s are my first super shoe, and they definitely delivered on speed, but due to wide feet and the cursed eyelet, i have two hotspots and not sure if I should keep them. Would love ideas about how to reduce issues, or whether i should try the Saucony EP3’s instead 
——
I’ve been exclusively using Nike Pegs for the last several years for all workouts, long runs, and races because they fit my wide, flat feet well and can accommodate the custom orthotics I wear really well. I’m running my first marathon this year, and decided I’d like to get a pair of proper racing shoes. Given my feet and orthotics I narrowed it down to the AP3’s and EP3’s, and decided to go with the AP3’s during the recent adidas sale. 

Out of the box, I was stoked to find that my orthotics fit well, and just walking around the apartment, the shoe felt great! I had never tried on a shoe with fancy foam, carbon fiber, or a steep rocker, so it was a completely new experience and I was super excited to try them out. 

My workout was a 9 mile run with 5 of them being at HMP (which for me, I convert to a max 163 bpm HR). I typically do this type of run with a warm up, then the HMP run, then a mile cool down, so 3-5-1 in this case. 

3 mile warmup: I was worried the easy miles would feel too unstable cuz I’ve had a history of rolled ankles, but I didn’t really have any problem. There is a blind 90 degree turn on my route which i was nervous about, but I took it slow going into it and felt fine. I noticed my pace was faster and my HR lower than typical, but humidity and temps have dropped a ton in NYC, so hard to attribute it solely to the shoes. 

5 miles at HMP: My first mile was about ~6:30/mile at 156bpm (which again was faster at lower HR), so I just kept rolling. My next mile was similar, but then my 3rd dropped to 6:15. This is where I fell into a bit of irrational exuberance. My next two miles were back in the 6:40 range but at my 163 bpm target. For comparison I had done a similar workout 2 weeks prior, that wasn’t nearly as good, but same humidity disclaimer: (4 miles @ HMP as part of an 8 mile run, but ran 6:45+ for 3 miles and then over 7 for the last). I think it was during this 5th mile that I started to feel the hotspot on my right pinky toe, where the eyelets are. It wasn’t unbearable by any means, but definitely some discomfort. 

1 mile cooldown: During this cooldown, I could feel the eyelet issue more. Perhaps cuz I was just focusing on it more, but overall cooldown went well. 

After removing the shoes, I definitely felt relief, but it wasn’t till later in that day and the following, that I realized beyond the eyelet problem on my right pinky toe, the more persistent irritation was on a callus I already have on my second toe on my right foot where it rubs against my big toe while running. I guess the AP3’s are pushing my toes together more than my Pegs do. 

Decision to make: Is there a way to alleviate the hotspots, or should I return them and try the Saucony EP3’s?

My plan at the moment is to take the AP3’s on my long run this weekend (18 miles w/ 10 at MP). 

Any tips for how I might adjust lacing? I do have a thicker pair of socks I can wear which I think they may help the pinky toe issue, but they may not help the second toe issue. 

The other thing I may try is getting a better heel lock-in. I think my right foot may have slid forward and this might’ve led to some smashing in the toe box. I used to always use a runner’s lock, but on the last Peg model, it was messing up the top of my ankle, and on the AP3’s the laces are so short, im not sure they’d even work. 

Any other ideas?

Would love y’all’s thoughts! I have another ~20 days to trial them in case it’d make sense to try other things after the long run this weekend.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jukjau4] (score 44, diepte 0) World’s longest TLDR.
[julivn2] (score 11, diepte 1) The TLDR needs a TLDR.
[jukmggi] (score 7, diepte 0) I found the Saucony EP3 to be narrower and firmer than AP3. Got consistent blisters on my Achilles heel in the EP3 and nothing in the AP3, although the material itself is soft in the EP3
[jukbm9k] (score 6, diepte 0) I’m surprised orthotics work with this shoe because of the lack of height in the upper. Definitely wouldn’t keep them if your toes are rubbing together. Did you buy your Pegs in wide? I had the 37 and it was the narrowest most uncomfortable shoe I’ve ever owned (and I’ve had half a dozen pairs of Hokas).

The Endorphin Speed 3 is roomier that the AP3 but I think the EP3s are narrower.
[jul3w3n] (score 5, diepte 0) LOL on the comment above about world longest TLDR.

  
I am also surprised you could get your orthotics in the shoe considering most super shoes dont have much room to have anything more than the ultra thin soles it comes with.   


Just to share my experience with the AP3, i have similar hotspots around the toe near the eyelet in my first 5-10k run. It was very uncomfortable in these first ruN that i thought this shoe was not meant for me. However after the initial run, the hotspot seem to have gone in my subsequent run and the longer i ran with it, the better the shoe felt. i have about 80ks in the AP3 now and think that this is one of the best shoe in terms of fit for me. For the same size shoe, the vaporfly 2% and SC elite v3 seem to be significantly narrower than the AP3. 

&#x200B;

Since you have another 20 days of trial in them, i would suggest you do another 3 to 5 runs in them and see if you like them in the end. Would be interesting to know if you have the same result as me where the shoe just feels better after the initial phase. This colourway is fire btw!
[jum3fzs] (score 3, diepte 0) FWIW, I have wide feet and bought AP3's (same colorway!) a few weeks ago. I developed a blister on the outside of my left pinky toe during my first run (5 miler). Since then I've taken them on a couple of 7 milers and no blistering or discomfort issues. Others have reported the same. I think they break in and stretch a bit during the first couple of runs. It might be worth a second or third run in them to confirm, after you heal up.
[julj810] (score 2, diepte 2 OP) lol, brevity is not my strong suit. somehow i lost a paragraph break where the little line of dashes was
[jukn09n] (score 2, diepte 1) I thought the EP3 were softer than the AP3. I’m glad I went with the AP in that case
[juks0c6] (score 2, diepte 2) I thought so too, but my experience with them was either firmness or rigid but either way no soft/squish bounce feeling
[juks67m] (score 2, diepte 3) Interesting, I love the ES3 and thought they would feel somehow similar if not more squishy and bouncy
[jul8tin] (score 2, diepte 1) Same for me I tried ep3 in a couple of sizes and just weren't wide enough. Gone with ap3 and quite roomy.
[jukrmju] (score 2, diepte 0) Try stretching the upper, it worked for me.
[juliz6x] (score 2, diepte 1 OP) how’d you do it? stuff with socks?
[julkcx7] (score 2, diepte 2) I did it with a lot of paper (the kind that came with some new shoes), but I guess that other things will work as well.
[jul8wvm] (score 2, diepte 1) Same for me with the runners knot. I also find it's hard to get it right due to the length of the laces. Will swap mine out for some longer ones
[julkhyh] (score 2, diepte 1 OP) yeah, looks like i need to sub laces. shouldn’t have been so quick to recycle old pairs. 

i’m hesitant to not wear orthotics, i developed really awful pain prior to starting them several years ago so have been using them since. i guess the only exception is dress shoes which i’ve probably worn for a cumulative 20 hours over many years
[jum9xj8] (score 2, diepte 0) Wide foot and wear a whole size up at size 14. Only my right foot gets a hotspot from eyelet on my toe next to pinky. Bandaid it and everything goes great. Favorite shoe of all time. Have many Speed 2's, Pro 2, Takumi, SL, Topo, NB. Love my AP3 the most and only hassle is one bandaid.
[jumhm5o] (score 2, diepte 0) I've had good luck with applying a little lubricant on trouble spots (aquaphor, body glide, gold bond anti-chafe) before runs when I have a hot spot. After a few runs, the shoe will either resolve the issue, a callus will form, or some combination of the two makes the problem go away. 

I almost expect a minor hot spot or two in new shoes, so I'll take them out for a shorter run to figure out how to lace them correctly for my foot and find where the hot spots are. Then add the lubricant for a couple runs, then never have to worry about them again for the life of the shoe.
[jumi8n6] (score 2, diepte 0) Try toe socks like Injini’s for the toe blister, and skipping the bottom row of eyelets for the pinky issue. I am still able to get good lockdown while skipping that. I also use elastic laces, which help with lockdown while making the upper more forgiving
[jumjz1r] (score 2, diepte 2) [Here you go](https://www.locklaces.com/). They’re on Amazon as well.
[jv7ya6n] (score 2, diepte 4) Damn you should reach out to Injinji about a refund
[junhuz7] (score 2, diepte 2) You can pull the laces tight without having severe lace bite. The elasticity keeps the feet snug without constricting.
[jun0u3a] (score 2, diepte 1) I really tested this out.  Background: Normal foot & arch. I have 2 different sizes of this model. I normally had been using Feetures Elite Ultralights but had heel lockdown issues with the ADP3. I tried a muck thicker sock with Balega blister resistance socks.  Big help on lockdowns. Also helped with blister prevention at the pointier shoe edges for my outside toes. The downside is they are much hotter. The mohair is great in them.
[junk2qo] (score 2, diepte 1 OP) my first run was with just some crappy asics socks from amazon. this weekend, i’m gonna try some thicker balega socks i have. i only have 1 pair or would’ve used them earlier this week. if it works out, i’ll prob get more lol
[junapg9] (score 2, diepte 0) I had the exact same issue with the Pro3's. Actually bled through them during my first two runs. 

I laced them without using the first two eyelets, and ran with a bandaid over my big toe knuckles for the next few runs. That gave time to break them in and stretch out the upper. I no longer have any discomfort in these shoes. Hopefully this helps!
[juo69c6] (score 2, diepte 1 OP) definitely not an expert on this, but i triangulated some heart rate zones using two things:
1. In Advanced Marathoning by Pfitzinger and Douglas, they provide a few ways to measure out your zones for their workouts. I did the heart rate reserve method using data from my apple watch for resting and max
2. I used my heart rate from my last half marathon. Technically my average was 169 according to my watch, so maybe could be going harder than 163 but the zone i have for those workouts is technically 153-168 based on 1, so I think im prob still getting good stimulus

would love to actually do lactate testing, but realistically, will never do it lol
[jv70gbq] (score 2, diepte 1 OP) haha, i was gonna link you to another thread, then realized you started it. hope the AP3’s work out for you!
[juk2euz] (score 1, diepte 0) Hi there! Thanks for sharing your experience with your running shoes on r/runningshoegeeks. To make your post more helpful to others, please try to include the following information:

- The size and fit of the shoe
- The type of running you used the shoe for (e.g. road, trail, track)
- The distance ran in the shoe (e.g. 10k, half marathon, etc.)
- Your personal experience with the shoe (e.g. comfort, durability, support)

For detailed reviews who have run more than 30 miles(48km), please use the "Review" flair. For first run experiences, please use the "First Run" flair. For a few runs done, please use the "Initial Thoughts" flair. This information will give others a better understanding of your experience with the shoe and help them make informed purchasing decisions. Thanks again for sharing!

Note: This comment has been locked to ensure that the information remains at the top of the comments section and is not buried by other comments.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/RunningShoeGeeks) if you have any questions or concerns.*
[juljpl0] (score 1, diepte 1 OP) fwiw, my orthotics are slim profile carbon fiber ones and they’re only in the back half just past the arch, so maybe that helps? i haven’t needed to get my pegs in wide, and just looked at my strava and it had five pairs of the 37’s haha. good to know about the EP3s!
[juljuqu] (score 1, diepte 1 OP) thanks, good to know about the EP3!
[julk429] (score 1, diepte 1 OP) hopefully i get the same experience with you as i take them out a few more times!

re: orthotics, mine are quite slim carbon fiber ones that only go a bit past the arch, so maybe that helps
[jul6jh4] (score 1, diepte 0) I got a pair of the same colorway today and took them out for a 19K run with 13K at marathon pace. I also have wide feet (slightly wide forefoot, fairly wide midfoot) and didn't experience any of the toe/eyelet discomfort. I did swapped the laces with those from an old pair of Endorphin Speed 2s. I also left the front section of the laces pretty loose.

I did have issues with lockdown. With the runner's knot, if I don't tie the knot tight enough, my heel slipped a bit. If I tightened too much, I could ready feel the knot on the top of my foot. Aside from that, the shoes felt amazing.
[julj28t] (score 1, diepte 2 OP) good idea. what kind of laces do you get? never had to buy new laces for a running shoe
[jul9o7j] (score 1, diepte 0) Wait for Adios Pro 4, they're coming.
[jumh9a5] (score 1, diepte 1 OP) good call, may try some bandaids/tape on the hotspots
[jumjhoh] (score 1, diepte 1 OP) have a link or name for the elastic laces you use?
[jv127ol] (score 1, diepte 3 OP) tried the injinji’s today, but both my big toe toenails busted through haha. also, my callus on my right second toe looks quite a bit larger after the long run today. gonna be a fun day today. i skipped the two bottom holes on my right, and that seemed to help a bit. i got the lock laces but didn’t try them today, was worried i’d mess em up and would be miles away from home with no laces at all
[jv82rpx] (score 1, diepte 5 OP) yeah, i already returned them to amazon and got a refund. in a twist, i saw a youtube video comparing the AP3 and the Vaporfly 3 which said the vaporflys had a much roomier toe box, so i just ordered some and should have like a week overlap before i have to make a final call on the AP3’s
[jumzabp] (score 1, diepte 1) Just curious - how do these laces provide good heel lockdown? I have to use a runner's loop on my ADP3's. The adidas laces are tough - too short and frail. Looking for an alternative. Appreciate any feedback.
[jumwkqx] (score 1, diepte 0) What socks do you guys run in these? I have 2 pairs of AP3 and love them but can’t say I have 100% confidence in any of the socks I’ve tried with them.
[junqy7m] (score 1, diepte 0) Can you go into the system you have to convert your HMP into a heart rate zone? New to marathon training and kinda unsure how to structure my long runs at pace/HR zone that isn't pure zone2.
[jv6jubl] (score 1, diepte 0) Can anyone suggest if AP3 are a good idea for people with flat feet that want to dabble into a super shoe but normally run in Stable Neutral shoes?
[jw1ollo] (score 1, diepte 0 OP) UPDATE: The solution to the issues i had with the AP3’s were to switch to the Nike Vaporfly 3’s.

For my type of narrow heel and wide flat foot with orthotics, the VF3’s upper is just night and day compared to the AP3’s. Took them
out for a 15 miler with the last 6 at marathon pace effort, and didn’t have any fit issues whatsoever. While standing still, the VP3’s have substantially more squish compared to the AP3’s, which probably isn’t everyone’s thing, but I didn’t mind it once I started moving. 

Did most miles around 7:30, and then down to 6:50’s for the MO effort. Didn’t do a threshold run in these like I did with the AP3’s and am guessing maybe I might feel slightly faster in the AP3’s, but its a relief not having to deal with all the socks, lacing, and other blister-mitigation tactics anymore. 

If/when adidas updates the uppers, may give them a shot again, but for now will be sticking with the Vaporflys. Maybe should’ve just gone straight to these given I use Pegs for my trainers, but I think I mixed up what I read about the narrow feeling on the Alphflys which led me to cut Nike from consideration, but wasn’t till some youtube videos and then subsequent searching on this sub, that I saw that the VF3’s had quite a roomy toe box.

