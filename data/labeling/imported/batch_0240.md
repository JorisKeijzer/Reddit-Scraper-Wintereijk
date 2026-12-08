# Label-batch batch_0240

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
Schrijf het resultaat naar `batch_0240.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1y5dzrn, 1vz3grk, 14y93lg).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1y5dzrn ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-11-25  SCORE: 126  REACTIES: 192
TITEL: The safety shoes are so bad for our feet
POST (source_id=post):
Been with Amazon for years. Recently I got away with wearing normal tennis shoes for about a month. It was heaven. Felt like I was walking on clouds and the words foot pain were non existent. Ended up getting caught and had to drag the ole safety shoes out and after one day my shit is back to hurting. Fuck amazon

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19t6iloq4d9c0] (score 91, diepte 0) I use my safety shoes for everything. They are my casual shoes now. You gotta know your fit.

"Got away with wearing tennis shoes" yeah cuz smashing your toes with a box is healthier for your feet huh
[19t6hvmctk3nn] (score 46, diepte 0) Pretty sure it’s an osha thing
[19t6k5s4l7urp] (score 41, diepte 2) That's cause some AAs are stupid and will drop shit on their toes on purpose trying to get an LOA or try to sue. Now we all gotta pay the price .
[19t6jmo1ln72b] (score 27, diepte 0) You made a bad choice on shoes and cry. The Puma suedes with insoles are like wearing any other low top tennis shoe.
[19t6mizmq1q4h] (score 25, diepte 2) It is an OSHA requirement. It depends on what type of hazards are in the building. Then the safety shoes themselves have to meet certain ratings like "ASTM F2412"

https://i.redd.it/9k590qq6ct3i1.jpeg
[19t6pzax603no] (score 22, diepte 0) You could try on your next shoe order to get a size up when ordering or get extra wide so you toes and feet have room, but idk not an expert, I would assume wide would help somewhat
[19t6i9p546s90] (score 20, diepte 0) There’s something weird about them. I finally bought a cheap pair of Walmart safety shoes and they’re a thousand times better but the damage is done
[19t6jg5qtih6p] (score 17, diepte 0) get better shoes. jesus you people cry bout everything
[19t6rpgklgzgg] (score 16, diepte 1) \+ 6 months of toenails growing back.. 

IF they do grow back
[19t6jlwquubnp] (score 16, diepte 0) I wear safety shoes and I soft beautiful feet. No bunions , fungus or callouses. High arches too , it’s all about proper fit and foot placement when you walk and also not being overweight
[19t6thnwxlnr4] (score 16, diepte 0) I’ve worked at a number of different warehouses over the last 10 years. I started at Amazon and was there for 4-5 years. Amazon AA’s are by far the most annoying employees and they complain the most. They want the entire company to bow down to every last demand. It’s ridiculous. You’re literally complaining about shoes. Shoes that you picked out. It’s crazy how people complain about being on their feet for a 10hr shift. People are soft af. Stop complaining, be thankful you have a job and just work. If you don’t like it, then just leave lol. There’s plenty of far better jobs out there.
[19t6i2sahcnt1] (score 14, diepte 0) I work in pick. Trust me, it beats the alternative. And. They literally pay for it. Any warehouse is gonna require safety shoes.
[19t6imod1puo3] (score 14, diepte 0) You ever drop a heavy ass box of kitty litter on your foot? Yeah bitch I’m thankful for these safety shoes
[19t6hr4n0ylc4] (score 13, diepte 0) Lmao how is this Amazon's fault? They pay for the safety shoes. The only reason they do this is to prevent people like you from suing them.

If they didn't require it, this subreddit would be up in arms about how Amazon is trying to kill its employees.

Y'all did it to yourselves.
[19t6uhpeyv6gx] (score 11, diepte 2) Pretty sure any warehouse that has people using pallet jacks near other people require safety shoes. There is a reasonable danger of getting your foot ran over
[19t6k2pfkpfus] (score 11, diepte 0) You bought the wrong shoes. Choose comfort, not style.
[19t6iulrqb3ia] (score 10, diepte 0) Look at pair of Airwalk composite toes....get them in wide. Easly rhe most comfortable shoes iv worn other then my crocs 😅
[19t6jh1jvpthf] (score 8, diepte 1) It's not. I've worked in other very similar warehouses and there was no requirement for any of this safety shoe nonsense.
[19t6s6or0nywx] (score 8, diepte 4) I make more money than you do for half the work.
[19t75m4xrzszm] (score 8, diepte 1) I always go up a size and wide to comfortably add my insoles!
[19t7qt31tnxxd] (score 7, diepte 2) every single warehouse and factory ever has had these requirements for decades. i was gonna ask what kind of experience you have and i see an outside hire AM fresh outta college. lol.

so zero experience. and your first instinct is to LARP it isnt a thing? bizarre, but i see how your amazon career is gonna go so that's entertaining at least
[19t6yntecshok] (score 7, diepte 1) Lol throwing shots
[19t6nu0nzqum9] (score 6, diepte 1) Yeah. I wore my normal shoes once because I thought they would be less painful. I ended up dropping a heavy ass box on my feet and it didn’t even help with the pain. My feet still hurt.
[19t6xa6bj7pmo] (score 6, diepte 3) I don’t buy the Zappos shoes they suck
[19t7khz4r4qyq] (score 6, diepte 2) I've lost multiple toenails to ill fitting Zappos shoes. One of my pinky toes didn't grow back :(
[19t6k84hfrsle] (score 6, diepte 1) I struggled to break the low top suedes in, but the mid tops are great. Shame puma hasn't made regular mid top suede in years
[19t6jzzb7jmo3] (score 6, diepte 0) People wearing trainers are all laughing until a crate lands on their foot
[19t6l5b205thg] (score 6, diepte 1) And then they'll proceed to blame anything and anyone but themselves. They're so soft and entitled it's hilarious
[19t6l6lmm9aps] (score 6, diepte 0) Get Timberland Pros
[19t6niuzet5s2] (score 6, diepte 0) Take advantage of the extended current return policy at Amazon. Try some new shoes. I just did that and lucked out first try. I had zappos Reeboks but the toe box was too narrow. 

\-Get a half size up!   
\-Get wide toes (W or EE)   
\-Find shoes with asymmetric composite. Our feet are L/R and our shoes are L/R so the toe composite/steel needs to be L/R!   
\- No insole will last 10 hours of compression (if you are on a PIT), so unfortunately we may have to swap every 5 hours but at least they will last longer!   
\- Epsom salts every night, massages, and eating plenty of food speeds recovery  
\- Be mindful of any pain, these are the only feet you get dont push through anything longer than a week or two.   
\- Take as many foot breaks as you can while working. Theres many ways some better/safer than others.   
\- Get off your feet for as much of break as possible. Recovery time + breaking up any extended standing/vibrating/balancing

May your feet recover and any numbness/sparkly pain go away!
[19t6r8e7irn9f] (score 6, diepte 0) Just wait. One day you will leave Amazon, your body will start to heal and you will wonder out loud why and how you put up with it for as long as you did. Getting shoes wider than you might think you need, with a thick moisture wicking boot sock helps. Gives feet room to spread out and swell over the course of a shift, and cushioning against the inflexible safety bits. Experiment with different insoles until you find some that really help. I used to use very firm, supportive Superfeet insoles designed for hiking boots when I was waterspidering. You can also try:

Epsom salt soaks, not letting callouses get too thick by grinding them down regularly, elevate your feet above the level of your heart for 10-20 minutes after your shift, massage and foam rollers on the plantar surface, and keep them clean and the skin healthy (10 hours of foot sweat in plastic shoes can lead to athletes foot and other skin issues).
[19t6ntn0e88si] (score 5, diepte 1) I wear my boots everyday all day and am comfortable as heck(they're broken in). Steel/composite toed tennis shoes would be like regular shoes.
[19t85lgkmzrlw] (score 5, diepte 2) I am not surrounded by bumblef\*ck coworkers at home so my feet are safe. I am not operating pallet jacks at home.

Our warehouse does have helmets for everyone, actually. Because of the tards throwing boxes in trailers, a guy got hit in the face by one bouncing back at him.
[19t6k0j5i9caq] (score 5, diepte 0) Grab the wide Volcoms, thank me later. Literally have told everyone to grab them, bout 40 people at my location did so. In the first year i spent $500 bucks on multiple safety shoes that ALL HURT MY FEET. The second year i found the Volcoms, now i have been wearing the same shoes for 2+ years and they are just comfy af strait out the box. Day 1 felt amazing No Pain just comfort. After the insoles wear out about a year in grab some Old Bones Insoles for the next year, or buy the shoes again and throw the others away(idk im not wasteful like that, my shoes still look nice as hell). Im flat footed and wear custom orthotics to shape my foot, trust me when i say i know foot pain, for life ive known it, But these shoes i can wear on the daily, skate in em no less, and not be in pain Thankfully
[19t6m0116p4ea] (score 5, diepte 0) You better wear them damn shoes I’ve heard of some horrific shit from NOT wearing them. I had some nice suede Reebok ones, your feet get used to to them afterwards.
[19t6x1s60vmo2] (score 4, diepte 1) The warehouse I work at now requires regular running/tennis style shoes.  We handle a variety of items including boxes over 200 lbs that require 2 people to move.
[19t7kql0f5s3o] (score 4, diepte 3) Do you have a specific shoe model or code by chance? I want to get the right one.
I just want to be comfy
[19t7kue9ft75s] (score 4, diepte 4) Bro im telling you, any Airwalk Brand shoe. Iv worn like 3 different ones so far. Its not the specific shoe, its the whole brand 😅
[19t6kycyle7wj] (score 4, diepte 2) I don’t even work there anymore after putting in 44 months. I still wear my puma suedes to work because they’re broken in and protect my toes.
[19t6s5age0ltw] (score 4, diepte 4) I make more money than you do for half the work.
[19t78k1amtksk] (score 4, diepte 6) You asked.
[19t6s2at0ar9g] (score 4, diepte 1) I've got a couple different styles of Pumas. They're comfortable, but the fact they weigh a ton is my only complaint.
[19t6l9l65ds3p] (score 4, diepte 0) I got the black timb boots and they're comfy af. I sized up from 10.5 to 11 tho 


I try to avoid workplace sneakers. They're always awful and tight. I only get boots now. Worst case scenario I put in cheap inserts and I'm walking on clouds for 2-3 months
[19t6mdyowbx4x] (score 4, diepte 0) I wear Reebok alloy toes with Protalus insoles as my regular street shoes.

I love those things.  They are as comfortable as a pair of house shoes.

I don't wear them to my DS though because they don't provide enough ankle support.  I wear some NB mid-cut comp toes to work.  Also very comfortable but kind of bulky for street shoes.
[19t6l1792gd51] (score 3, diepte 2) Yeah, because there's not a reasonable risk of heavy items or carts falling or rolling on someones feet, but it's not common. Doesn't change my point, op can keep crying, not changing anything 😂
[19t6l5thk6s8w] (score 3, diepte 3) That’s what I’m saying they get something back  tax time
[19t86d1qn441v] (score 3, diepte 3) I’m confused though because this wasn’t a requirement at my building until about 4 years ago
[19t6khk9msght] (score 3, diepte 1) Nah the ups I was at last didn’t require any specific shoes nor did the last warehouse before that. It just depends on the main product, past incidents, and location but it’s definitely not “any warehouse” lol
[19t6nfvmbx8jp] (score 3, diepte 1) Fedex doesn't
[19t6i4z1dd56r] (score 3, diepte 0) I got a bunion from wearing their work boots that hasn’t gone away since
[19t6i66tsa938] (score 3, diepte 0) Get some dr Scholls inserts
[19t6i8vgvm0sl] (score 3, diepte 0) My shoes are comfy af, u just have to break them in like any shoe. Its for safety reasons
[19t6ze3d9q8w4] (score 3, diepte 1) the air walks are the best
[19t827y7a3t6o] (score 3, diepte 5) Ok thanks
[19t7bxydmxgn9] (score 3, diepte 1) Which one did you get?
[19t6twx2ezeyr] (score 3, diepte 5) Hah
[19t6nni3d0jnk] (score 3, diepte 1) I think they’re pretty durable and protective, but I would never want to break in another pair of tims, esp with no back up safety shoes . I’ve since broken mine in and gotten accustomed to wearing them 40 hours a week but if I pick up any vet my feet are still killing me by the end of the week or I need to swap for my Reeboks (not my go to for a few reasons but not as painful even with the factory insoles)
[19t6py1qwuxdv] (score 3, diepte 1) That’s the dumbest comment made by the dumbest associates. They can EASILY fire more people if they wanted to with little effort. Most people fire themselves. Peak hasn’t even started. They wouldn’t have hired people if they wanted to fire them before Peak. GD idiots on these threads.
[19t6smu5v37nk] (score 3, diepte 0) Yes FedEx does in Massachusetts
[19t73kbok2f0k] (score 3, diepte 2) Always wore either steel toe or composite toe
[19t7zxkrknuyr] (score 3, diepte 1) Right. It’s funny hearing all these people complain about Zappos shoes being shit…. They don’t make the shoes, they’re just a retailer and honestly have a pretty large selection of shoes….is Amazon perfect, no, but bitching about the free work shoes/boots they provide makes you lose creditability. Some jobs require you to wear work boots and don’t pay for them.
[19t6yn203vqtf] (score 3, diepte 0) Agreed. My steel toed shoes are more comfortable than these “composite toe” sneakers. Too bad we have to go through metal detectors for some stupid reason. I have two different pairs and neither of them are comfortable.
[19t752cdz83up] (score 3, diepte 0) size up , compression socks , roll your feet at night and in the morning , make sure toenails are trimmed ! i also do ankle raises in between half hour periods which helps get the blood flowing more.
[19t7n21194ww0] (score 3, diepte 0) You’re the one who kept ill fitting shoes. You could get a replacement pretty easily. Even if you don’t have that option because you’ve had them too long, talk to your safety guys. I’m pretty sure they can issue additional credits. And get some shoes that fit this time.
[19t7wfb97yrut] (score 3, diepte 0) Always buy a 0.5 or 1 above your usual size
[19t6kr61f1mrp] (score 2, diepte 2) Amazon owns zappos lol
[19t6l7lefnqf9] (score 2, diepte 4) Unfortunately, Amazon must accommodate to the lowest common denominator, and this is the outcome. That's just the way it goes.
[19t8pmtpbbede] (score 2, diepte 4) It's because it literally isn't a requirement at most facilities. Walmart for instance does not require them at the vast majority of DCs.
[19t6in8envurm] (score 2, diepte 1) I wear normal running shoes at walmart, but its a fashion DC so its just clothing/shoes/blankets/towels etc
[19t6k8i1y5x1h] (score 2, diepte 2) No, most warehouses do not. I have worked at multiple warehouses over the past 10 years and never had to wear safety shoes. I worked Walmart DC and worked up to 13-14 hours a day and never had issues with my feet wearing Hokas.  Now work at Amazon for a year and am developing plantar fasciitis due to the shoes.  Looking for another job before I ruin my feet.
[19t9tjzotjedh] (score 2, diepte 4) If it's documented with your doctor, you can get an accommodation for plantar fasciatis. I wear the plastic shoe covers because of it.
[19t6tu22g7kp0] (score 2, diepte 3) Well sure, but that’s my point. Not everywhere requires them across the board just because it’s a warehouse
[19t6lvyxzhbpe] (score 2, diepte 1) Not all warehouses require safety shoes this is the first warehouse I’ve been in that it’s required
[19t83uwp5c803] (score 2, diepte 1) Amazon didn't even require them until 2021
[19t6ifj8wh3lw] (score 2, diepte 0) It’s not that bad. Just find the right shoe and size. Most likely an EE wide and size up 5.-1 size
[19t9leeey53t1] (score 2, diepte 3) Wait, what? That can happen? Does your toenail never come back again? I never heard of that.
[19t8wgr3ig22o] (score 2, diepte 1) For the most part I agree with this, but Zappos has pretty limited offerings. Their shoes are only so wide, and getting a larger size doesn’t always accommodate wider feet.
[19t7bx4p4d3t0] (score 2, diepte 1) Which Airwalks? The low tops or mid?
[19t7fbmkosk1w] (score 2, diepte 2) Doesnt matter. Its the insoles that make it comfortable. Even the midsole is cushioned.
[19t83s1tin1c5] (score 2, diepte 1) literally not possible for me to get them in a wider size. I wear 12 4E
(108 reacties met lagere score weggelaten)

=== THREAD 1vz3grk ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-08-26  SCORE: 136  REACTIES: 190
TITEL: I SAW A FELLOW ASSOCIATE WASHING HIS BARE FEET IN THE MENS ROOM SINK THIS MORNING
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p61qubc] (score 112, diepte 0) At our facility, we have a feet washing station and yet they still use the sink. 🤷
[p61pm38] (score 70, diepte 0) Yeah that's usually a Muslim thing. Also side note how would you wash feet if they weren't bare? Does anyone wash their feet with stuff on them? 😂😅
[p61qdjr] (score 55, diepte 0) First day?
[p61roct] (score 42, diepte 1) I'll have you know that I like to roll into the warehouse with wet socks. It keeps me cool. And only a couple of my toenails have fallen off... no big deal.
[p61t2fd] (score 38, diepte 0) It’s fuckin gross no matter why they do it. Wash your feet in the sink but not your hands after shitting?? Gtfo
[p61rk3e] (score 36, diepte 0) Better than doing it in the kitchen (break room) sink.   
  
And yes, that has happened before (sadly).
[p6209fs] (score 34, diepte 1) Might be a Muslim thing but it’s disrespectful to everyone else and gross. And disrespectful to the cleaning crew and a safety hazard when splashing water all over the floor in your bare feet which is fucking disgusting.
[p63iw83] (score 24, diepte 0) Washing feet but not armpits is crazy.
[p64kago] (score 22, diepte 1) We have a whole ablution room by the *main* nursing mothers' room
[p61ys3k] (score 21, diepte 2) There was actually a study about a decade ago that revealed 25% of Americans don't wash their hands after shitting
[p62ejw0] (score 18, diepte 3) Oh just like they aren’t showing respect to the workers who have to clean up after them after drenching the floor with water or to the people washing their hands and splashing water everywhere and getting it on other people, but I forgot it’s their culture so it’s perfectly fine. Fuck outta here dude.
[p61vg6u] (score 16, diepte 1) Who doesn’t wash their hands after shitting?
[p63rnxr] (score 14, diepte 2) When you and everyone else takes a shit, do you wash your hands? I would hope so but keep that in mind when worrying about someone’s feet in the sink. I’ve seen people brush their teeth and wash their ass in the sink I’m not saying it’s right but just wash your hands and move along Jack it’s not that serious to be stressing over.
[p62in22] (score 11, diepte 5) It’s called having respect for other people. People on the cleaning crew at my building complain all the time about people dumping a ton of water on the ground or the people complaining about being splashed with water while walking in the bathroom or washing their hands. Learn to have respect for others.
[p64ljd3] (score 11, diepte 1) Same at ours. Still find water bottles next to the toilet too
[p61w7h6] (score 11, diepte 0) What’s the difference between washing your hands and washing your feet in the sink? That’s the entire purpose of a sink. By your logic you should be appalled that people wash their hands in the sink after they wipe their asses, which is objectively far less sanitary.
[p63kkq6] (score 10, diepte 2) The people complaining about people washing their feet. They're just mad anybody is washing anything. Running the water messes up the dry sink.
[p657dhb] (score 9, diepte 1) Must be🥀😭
[p6302wc] (score 9, diepte 1) That’s just sad
[p61ugdp] (score 8, diepte 0) I’ve see AA take water bottles to the stalls and come out with it and emptied out. DIY bidet ig lol
[p6a2efs] (score 7, diepte 3) No, I have never gotten water on the floor while washing my hands. That’s stupid and careless. Washing your hands in the sink, with paper towels right next to the faucet is a sure way to prevent that.
[p659tiv] (score 7, diepte 2) To be fair, it's likely because we have to enforce that only a single associate can use the room at one time, because people are animals.
[p61vlh7] (score 6, diepte 1) You’re not ethnic? You have no ethnicity?
[p62hcza] (score 6, diepte 3) Well that culture ain’t the norm here.
[p64zb02] (score 6, diepte 2) I remember when I was nursing and pumping, I didnt have a designated safe space without being bothered constantly by people knocking, or using as a break room.
[p63k0hm] (score 6, diepte 1) It's a world wide thing lol I've worked at 2 fcs and a ds and muslims do this everywhere
[p64htpb] (score 6, diepte 0) I frequently walk into the bathroom and see immigrants without their shirts on bathing themselves with the sink water.
[p63ipw3] (score 5, diepte 2) Huh? It's a sink in a bathroom. Is your bathroom sink somewhere else? And disrespectful to the cleaning crew? How? A safety hazard with water on the floor? You've never gotten water on the floor after washing your hands? Now disgusting is relative but I don't think so. I'd be impressed that he got his feet up there to wash them. I thought I was the only one who could do that.
[p68h7ea] (score 5, diepte 1) Didn’t even know that was a thing. We don’t have that privilege at my facility 😂😭
[p61qzll] (score 5, diepte 0) yea that's not new, that's why some sites have an ablution room.
[p61zadv] (score 5, diepte 3) Lmao that’s wild.
[p62iqs0] (score 5, diepte 2) A lot of people.
[p62qsrk] (score 5, diepte 2) Wipe your ass and smell your hand.
[p634k1x] (score 5, diepte 3) My mom always taught me to use toilet paper and not my hand…
[p623q3j] (score 5, diepte 0) Never wash your feet with your shoes on. The moisture can cause trench foot.
[p67cpdd] (score 4, diepte 2) No one wants to watch you washing your feet, especially not while eating. Also don't just prop your foot up on the toilet seat and pour water all over it unless you're going to dry off the toilet seat before leaving the stall. It's extremely rude to make a mess and leave it for the next person.
[p61sase] (score 4, diepte 0) But handling your phone while you're sitting on the can is fine, right? As long as you're watching Amazon Prime videos?
[p62xmio] (score 4, diepte 4) Funny that you think a couple layers of thin and porous paper is enough protection for your hand.

Secondly, why do you think feet are somehow less sanitary than an asshole? Like, we wear socks and shoes to make sure they don’t contact the ground, the only thing the feet get dirty with are sweat. Which our hands also get dirty with because we have to wear gloves. And I know people wear fresh socks more often than fresh gloves. Not to mention the fact that our phones often end up covered in shit particles when we use the bathroom. But we don’t bother washing those every time use the restroom, or before we eat food while texting or watching a video on them.

Ultimately, feet washing isn’t any less sanitary than hand washing. You just don’t like it because you’re from a different culture than the people who do it.
[p64myzv] (score 4, diepte 3) What? What does a religion have to do with race? Any race can be a religion
[p65h3ar] (score 4, diepte 0) Feet are just the hands of the legs I guess...
[p67sgkn] (score 3, diepte 2) 😂😂😂
[p66z7p8] (score 3, diepte 3) Lmao so this is why I always find an employee in the flex bathroom yapping on the phone at the urinal.
[p65u163] (score 3, diepte 6) At least read a little before you start speaking bs. This has nothing to do with taking or wiping shit. It's just islamic tradition to shake right hand. It's also taught to eat with right hand. They say that you angels on both sides of shoulders, the right side one is writing your good deeds and the left one is writing your sins. And in islam good hygiene is encouraged again and again. You're required to wash your hands, face, arms, feet 5 times a day before every prayer. Islam is probably the most hygienic religion there is.

I was raised a muslim but became and atheist, never thought I would be defending islam like this lol
[p627n3b] (score 3, diepte 1) Take off your shoes and smell your feet....that's enough reason to not wash them in a sink or a kitchen area....
[p62z0gu] (score 3, diepte 6) So sweat. Which is less dirty than the sweat AND shit we have on our hands when we wash them.
[p63f467] (score 3, diepte 1) Nah some peoples feet will stank bad especially during a shift and what do they do just leave their damp socks on the counter while they wash?
[p63m0e1] (score 3, diepte 2) Objectively, some people's shit stinks bad during a shift and what do they do just shit in their draws and leave their shitty draws on the counter while they wash?
[p620475] (score 3, diepte 0) I saw that yesterday
[p621dg3] (score 3, diepte 0) You new here?
[p633byk] (score 3, diepte 0) There was a dude taking a shit with his shoes and socks off the other day. Entire bathroom smelled like the most disgusting feet ever and we were only 3 hours into the shift it was during first break 😭😭😭
[p639nvi] (score 3, diepte 0) Was that in Kentucky? Because I saw a dude also this morning so I’m not sure if we’re seeing a same dude.
[p63lc7u] (score 3, diepte 0) So he’s using the sink to clean up when half you mofos don’t wash ya ahh after 10.5 hours let alone forty SYBAU
[p6454zt] (score 3, diepte 0) i’ve seen a muslim coworker swish the sink water in his mouth while bathroom smells of shit idk how anyone can do that
[p647f7q] (score 3, diepte 0) Nasty
[p64ispn] (score 3, diepte 0) Some facilities accomadate more foregin freedom than others.
[p64y5el] (score 3, diepte 0) The cultural ignorance is astounding on here. Muslim women use water bottles when they go to the restroom like a bidet. People wash their feet eyes ears hands nose and mouth before they pray. Like yall are worrying about the wrong things
[p68zigv] (score 3, diepte 0) You guys wanted this. You all call everyone racist non-stop over the past 6 years and now here we are.
[p63999r] (score 2, diepte 6) Not you talking about having respect for others directly under the comment where you were absolutely disrespectful to Muslims. Dafuq?
[p674gia] (score 2, diepte 6) it’s a religious obligation for them and have you just been ignoring other comments? Most who are doing it are doing it in a civilized way to the point where they barely splash water to the floor. I bet you there are some people who wash their hands and splash more water…. And then you call it disgusting as if people don’t literally wash their hands after making contact with their feces i don’t know what’s more disgusting than that.
[p6a8okf] (score 2, diepte 4) The same goes for washing your feet.
[p67dt9h] (score 2, diepte 2) I know who you voted for, ugly.
[p63a3cv] (score 2, diepte 1) Something to do with their prayer rituals.
[p65fl4z] (score 2, diepte 3) I used to work at another company where they had a shower head in a bathroom stall. They also had a separate sink for hand or arm washing. I asked someone there about it.
[p697mmw] (score 2, diepte 1) Ive seen security keep their socks on while washing their feet. He was a weird guy.
[p61q50b] (score 2, diepte 0) The muslims do it at my job before they pray
[p61qots] (score 2, diepte 0) Oh good, I hate when folks don't wash up.
[p6a3lrl] (score 2, diepte 2) We used to have that problem at my DS but then they installed bidets two months ago and the problem stopped
[p61uurq] (score 2, diepte 1) Next time I get a phone write up I'll tell them I was watching Prime 🤣
[p65g0u0] (score 2, diepte 5) in islam they say you have an angel on your right shoulder and a demon on your left watching you and recording all the good/bad things you do. they say youre supposed to eat, drink, shake hands etc with your right hand because of this
[p646597] (score 2, diepte 3) Fucking dead 😂
[p625yu6] (score 2, diepte 1) ![gif](giphy|duM6JZemPlOjUyqmxd)
[p62lk96] (score 2, diepte 3) You cant just kill fungus with soap, especially the soap they provide and it can spread to your hands....
[p62zi4p] (score 2, diepte 7) https://www.cdc.gov/clean-hands/about/index.html
[p62zte4] (score 2, diepte 8) And where did I say washing hands wasnt effective? Can’t defend your point so you just make shit up.
[p61zqto] (score 2, diepte 0) atleast it’s not the sink next to the microwaves. i can deal with the bathroom foot washing but next to the food prep area is a no no
[p6266o9] (score 2, diepte 1) I learned thats how you make the perfect fitting cowboy boot
[p627q94] (score 2, diepte 0) Must of been running 🏃 a little Behind lol 🤣
[p63a67i] (score 2, diepte 0) Does your site not have a payer room? Ours does but I’ve spoken to a few Associates and asked them if they knew about the prayer room. Most often they do and it ends up being a logistical thing. The distance of the prayer room to where they are stationed. i’ve observed that this is a very American reaction to seeing this. I don’t get it myself, but maybe that’s just me. I guarantee you their feet are cleaner than any of ours. Now in the break room or something I could see having that reaction. And I know that that has happened. 

Recently a sign  appeared above the sinks in our break rooms, indicating that we weren’t supposed to use it to brush your teeth. I missed whatever took place that necessitated that sign being put up, lol. 😆
[p65w5mu] (score 2, diepte 1) Muslims are supposed to wash their feet before praying, it's called wudu (at least in my language). Some sects say that if you're wearing socks and don't want to take them off and wear it again then you can just rub your socks covered feet with wet hands and it's good enough. It's kind of a conflict as some sects think that this loophole doesn't satisfy the requirements but some think it does
[p63li0w] (score 2, diepte 0) Yeah try walking into the restaurant and see shoe prints on the toilet seat and a huge log behind the toilet. Mfs are squatting on top of the actual toilet seat.
(114 reacties met lagere score weggelaten)

=== THREAD 14y93lg ===
SUBREDDIT: r/walmart
DATUM: 2023-07-13  SCORE: 73  REACTIES: 150
TITEL: WHAT DO YALL DO ABOUT FEET PAIN???
POST (source_id=post):
I have bruises all over me and my muscles and back are super sore, but the foot pain is on a whole other level.


Also, would love to know what shoes other women here wear!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jrs92dm] (score 53, diepte 0) Good shoes and good inserts are worth the money. That few hundred dollars will save your life. I buy $200 shoes every 6 months and it's so worth it. I recommend for massages like reflexology and soak your feet on Epsom salt. It's worth it.
[jrreast] (score 39, diepte 0) Most insurances including walmarts cover foot doctors. They can make a custom orthotic that will be life changing. I used to limp as i went home every day. Not anymore.
[jrs57wa] (score 13, diepte 0) Woman here, but I wear Skechers Go Walk for men. My feet are wide and fit men's shoes better. Give me a woman's shoe and my pinky toe will be playing peek-a-boo out of the side soon. 

I used to be an Asics addict, but once I tried those, I was done with them.
[jrsegc5] (score 13, diepte 0) Woman here, I use Brooks running shoes as they came highly recommended by my vet tech coworkers. They worked a day because I’m pretty sure I have chronic pain due to walking on my toes as a kid. The quality is great though and I definitely hurt less than I was hurting.

Also, the vet tech in me is saying to go to the doctor if you can afford it and make sure you’re not walking on a foot that needs a rest to get better.
[jrrqogn] (score 10, diepte 1) a warning would’ve been cool
[jrrkqg1] (score 9, diepte 0) The Dr scholls machine fixed my feet pain immediately. Not NEARLY as bad as it was before I bought those inserts. Worth every penny!
[jrstgey] (score 7, diepte 1) Second this..  sketchers are like walking on air! Suckers are great!!
[jrtaev1] (score 7, diepte 1) Jones BBQ and Foot Massage!  Jones BBQ and Foot Massage!!!
[jrswkzu] (score 6, diepte 1) With our insurance down here it's $75 a visit to specialists. I wore a boot for a while. I have since started using an instep with extremely rigid arch support, better than the dr. Scholls. Also bought some new balance shoes because they have a shank to help with rigidity.
[jrsxlfi] (score 6, diepte 2) No it's not. I'm 140 lbs at 5'11" my feet would hurt so bad I could barely walk at home.  It's from pounding concrete all day long with crappy shoes.
[jrsen8k] (score 6, diepte 0) Hokas dude. Like walking on pillows. Go over to pharmacy and you'll see at least one of us wearing them. With 13 hr days we all found the good shoes. That and your favorite NSAID will do the trick. Advil, ibuprofen, aleve. Whatever you like best. And compression socks if its still a problem. Hell do compression socks anyways, all the time.
[jrt6qzi] (score 6, diepte 0) Uh, I should start a bbq and foot massage type thing.  We could all win a little
[jrrjj1e] (score 5, diepte 0) Good shoes or boots with a nice insert helps a lot, Iv seen ppl come in to the warehouse wearing converses and they be complaining be end of shift. Always see them come in with new shoe after payday lol
[jrrukys] (score 5, diepte 0) I walked to and from work when I was at Walmart. The walk home was hell sometimes. I would ice my heels when I got home and avoided standing as much as I could when I was home.
[jrrk7q9] (score 4, diepte 0) Dr. Scholl's is overpriced. My brother recommended ENER-GEL Cushion Maxx insoles. Got them on Amazon, and they worked like a charm.
[jrsbdin] (score 4, diepte 0) losing a little weight and getting hoka bondi 8 worked for me. didn't fix it completely but it's not nearly as bad as before.
[jrsw85n] (score 4, diepte 1) I bought a pair of Brooks Ghost 14s about two weeks ago. they are the best shoe purchase I have ever made!!

the foot and knee pain I used to have wearing my old shoes is completely gone.
[jrteisl] (score 4, diepte 1) Also HOKA, they maybe a little pricing but they saved me from quitting my job due to the pain and inability to walk after a shift
[jrrb8hv] (score 3, diepte 0) Quit Walmart+finding different job=better life
[jrs6dd1] (score 3, diepte 1) NSFL warning on link
[jrs2d96] (score 3, diepte 1) How long do they last before you need a new one?
[jrrlngm] (score 3, diepte 0) Adidas boost
[jrrvhq3] (score 3, diepte 0) Jesus go to the doctor
[jrsv51b] (score 3, diepte 1) I also wear Skechers women's wide (because of end of day foot swelling). Don't use the cheap foam insoles sold at store!!
[jrs5xo3] (score 3, diepte 0) You’ve got to start exercising and change your diet. Stretching, foot massages, maybe arch support. You have muscles in your feet that need to be strengthened. Start walking on the ball of your feet, stretch your toes out and have overall good foot posture so it can support the weight of your body.
[jrsuu78] (score 3, diepte 1) As someone who's feet are just shy of entirely flat, arch support doesn't really help me. I do make an effort to walk properly, rolling from heel to toes. And I have one of those rolling foot massagers that really helps. But for my work I wear a pair of cowboy boots, because I need something waterproof yet easy to take off. Somehow they're mostly good once the leather gets worn in. For my regular shoes I got the Dr. Scholl's inserts and those help a lot.
[jrulxai] (score 3, diepte 1) New balance 990s? Those are my go-to.
[jruqe0c] (score 3, diepte 1) I just have some amazon steele toed (asics?) Shoes. My double soul incert works well. (I also prefer heavey shoes.)
[jrvcvpr] (score 3, diepte 2) What brand insert 👀
[jrswin6] (score 3, diepte 1) Seconding Hokas!! They are pricey, but worth it. My BF swear by them and got me a pair of the SRs for Christmas 2021 and another for my birthday this year when they wore out. They are amazing.
[jrsf0xh] (score 3, diepte 0) I wear my pair of Brooks sneakers.
[jrrlj3j] (score 2, diepte 0) Kuru quantum shoes
[jrrpsj1] (score 2, diepte 0) i wear any of my chunky adidas shoes plus cheap foam inserts lol and i’m pretty good
[jrrt10g] (score 2, diepte 0) I just put my feet in my cold ass pool lol.
[jrsv2pp] (score 2, diepte 5) Imo, the main thing is never go to a chiro who says he can fix everything by poking and prodding your skeleton from the outside. I've been to one and his mission w a s to get me enough relief from my sciatica that I could stretch more on my own and exercise my way to better health.
[jrssch3] (score 2, diepte 4) Why would anyone trust a study done by the insurance industry? Talk about a sham...
[jrs52pa] (score 2, diepte 0) Good shoes. I am a larger person and the shoes ASICS help a lot. Also if you do a stationary position it might be that movement is was you need. I also found these patches at Walmart, they’re in a box that’s black and yellow colored. For heel and top of foot. And there are women’s memory foam inserts I have used that are a HUGE help. I get those at Walmart. It’s cheap but a big help. Especially on those crappy floors
[jrtiv2s] (score 2, diepte 2) Agree I wear them with custom insoles there great
[jrt494y] (score 2, diepte 2) This!!!! The cheap instore ones I think might have actually made things WORSE for me!
[jrti2pu] (score 2, diepte 2) Don’t use the shoes they sell in the store! I wore them for my first week and my feet hurt so much!
[jrt97uu] (score 2, diepte 1) I’m wearing a pair of skechers that are still somehow chugging along after 2 years. They’re not crazy comfortable but they’re so sturdy I’m scared of the day I’ll have to replace them.
[jrv8us5] (score 2, diepte 1) Go walk goga mat ALL DAY EVERY DAY
[jrvgkh1] (score 2, diepte 3) Dr Scholls.
[jrswclm] (score 2, diepte 1) bought a pair of Brooks about 2 weeks ago. wish I had known about them prior to that. most comfortable shoes I have ever worked in.
[jrtpcv3] (score 2, diepte 0) "Get over it."
-Management
[jru1hdt] (score 2, diepte 0) Your feet need structure not more cushion. I had the same problem for years until I started wearing Hokas. They are kinda expensive but worth it. I buy mine when I get my tax refund. They have a thick sole that doesn’t wear down easily. They are not cushioned so they may seem uncomfortable at first but once you adjust to the feel you will definitely notice the foot, back, and leg pain relief. I’m still sore with walking several miles a day but not in complete physical pain like I was before. Save your receipt. I’m pretty sure they have a return policy, even if you have wore them for up to 30 days. Just google Hoka. You can get them directly from their website but there’s a lot of other places that carry them too. Definitely don’t waste your money on inserts.
[jru6een] (score 2, diepte 0) This is literally why everyone at Walmart limps...
[jrva5y0] (score 1, diepte 1) My fiancé just decided to play this game. It hasn’t went very well. And she’s got a decade of management experience. The job market sucks ass right now, at least in NY.
[jrvndnm] (score 1, diepte 3) > and getting *paid* more than

FTFY.

Although *payed* exists (the reason why autocorrection didn't help you), it is only correct in:

 * Nautical context, when it means to paint a surface, or to cover with something like tar or resin in order to make it waterproof or corrosion-resistant. *The deck is yet to be payed.*

 * *Payed out* when letting strings, cables or ropes out, by slacking them. *The rope is payed out! You can pull now.*

Unfortunately, I was unable to find nautical or rope-related words in your comment.

*Beep, boop, I'm a bot*
[jrsm6n6] (score 1, diepte 1) Looks good mate
[jrvct44] (score 1, diepte 1) rofl.... wearing converse at the dc sounds like a miserable idea
[jrrkxi9] (score 1, diepte 0) Name brand shoes aren’t just a logo they usually have better quality and comfort. I buy $40 Nikes from the Nike outlet store and they’re very comfortable.
[js10if2] (score 1, diepte 3) Always learn the various midsole companies use (Boost, Air, Zoom Air, Flow, Hovr, etc) and don't cheapen up (100-130 starting price is generally the money spot of reliability and affordability.)
[jrry206] (score 1, diepte 0) If it’s bad and you are able, I recommend seeing a podiatrist to get a handle on your foot situation and a chiropractor for the back situation. They should be able to help and advise you and hopefully treat your symptoms. As for what shoes to wear, it varies from person to person. I work up front and I have coworkers swear by Hey Dudes shoes. I tried em and it was no better than my converse. I use Nike running shoes with gel inserts and they work pretty well. I’ve taken to wearing a pair of Nike Go Flyease as my daily work pair. I’ll usually wear a different pair of shoes to work and if my feet get sore or I need to do a lot of walking I switch because I keep the Nikes in my bag. They’re a bit pricey at $125 but they work great for me. Just be ready for a weird experience since they don’t lace, they fold. The heel folds down so you can slide your foot in and press your heel down to close em. They stay on great and are breathable. More than anything though, I would consult a podiatrist on your feet as you could have bad arches or other issues.
[jrrz6t3] (score 1, diepte 2) Yet there’s been proven studies that the fields applications can be used to treat certain and specific types of pain and issues? I’ve been going to one for 2 years now and there is a noticeable and tangible positive impact from going for my back pain.
[jrsdjy0] (score 1, diepte 4) Well I don’t look at studies by the insurance industry, and when you’ve gone to one for over 2 years, and have known over 20+ people who’ve gone to a chiropractor for over 5 years on average and all of whom have noticeable and tangible results it’s pretty easy to see it’s not fake. Just because the field isn’t fully understood, doesn’t make it bullshit.
[jrs50d6] (score 1, diepte 0) My best advice is to just keep trying different shoes. I have several holes in mine because I can't find others that don't hurt my feet after awhile. I've bought brand names, tried suggestions, the only thing that worked was buying some random shoes at our local shoe shop. I'm a female with a wide foot so that definitely matters
[jrsc1em] (score 1, diepte 0) You have to find the shoes that fit your foot. For me it is Rykä walking shoes. I went to Famous Footwear and tried several different brands and styles until I found the ones that were the closest to the shape of my foot. In the past I've had success with Dr. Scholl's and Skechers shoes also.
[jrsc5n0] (score 1, diepte 0) Dr. Shoals is expensive, I get the big feet ones for $60 but they are definitely worth it as I never experience foot pain using them. I say swap them out every few months though
[jrscjt1] (score 1, diepte 0) Chop them off
[jrt7fdi] (score 1, diepte 1 OP) I wish
[jrtdp1u] (score 1, diepte 2) These are the shoes I got. Never looked back. Best money ever spent. My feet are no longer crying at the end of the day
[jrsgxba] (score 1, diepte 0) Dr scholls was a waste of money for me. $90 inserts that did nothing! I’ve had better luck buying good shoes. New balances came highly recommended but did nothing. I’ve got sketchers with goba mat soles and they are helping greatly but only lasting maybe 6 months
[jrsgy95] (score 1, diepte 0) Pretend the pain feels good till it does.
[jrumh2s] (score 1, diepte 1) Lmao
[jrshe4r] (score 1, diepte 0) Get some gel inserts from the pharmacy department. Also, as far as bruises, the frozen spoon method works a bit, to reduce swelling take some motrin/ibuprofen. Also, if you bruise easily, look into where your iron levels are. I'm anemic as all get out and I work the trucks. I'm constantly tripping and have bruises that are bruised... but ya girl gets it done 😅

We also have this tiger balm stuff that helps with muscle pains.... idk if it works on feet, but it helps with sore back, shoulder, and thigh/knee pain. (Icey Hot works too)


P
[jrsjd9o] (score 1, diepte 0) **Skechers GoWalks** are really good for when you have to spend a lot of time on your feet. You can also buy a massager with various attachments and massage your feet daily. 

I used to get a tinge of pain in this *very* tiny area under my right foot toward the end of the day when working pick in OGP. I'd dig right into it with the massager at night. Hitting it directly with the pointed massager attachment felt painful and relieving at the same time, lol, but it would always be completely gone the next morning. 

My pain was nothing more than a level-one annoyance, though. Almost ignorable, but not quite. I don't get it anymore, but I don't do the same amount of walking, either.
[jrsjptr] (score 1, diepte 0) Brooks is a great brand. Can be pricey, but amzon has them on sale sometimes. It was night and day compared to the Nike running shoes I was wearing.
[jrsjsw7] (score 1, diepte 0) I only buy Nike shoes from Khols.  I stock up and buy a bunch when they are on sale black Friday deals used to mean I could pick them up for 30 bucks a pair but they typically cost me 50 bucks on sale now.  

Typically they last 2 months then I gotta replace them. NEVER have feet pain.  Oh and I usually wear thicker socks on Thursday and Friday given I'm more tired, that helps too. 

Splurge in good quality shoes such as Nike running shoes OR another brand you value I would NEVER EVER EVER wear Walmart shoes or budget shoes. It makes a massive difference  I won't even wear flip flops anymore cause my trusty Nike running shoes I love to walk in. 

Oh and track your steps so you know how much you are working your feet, that way you know if your feet are hurting more and you are NOT walking more might be time for a new pair. 

As for shirts and pants I will gladly buy walmart brand, just NEVER shoes. I see my peers wearing Walmart shoes and they are typically the ones who don't walk much... there IS a correlation. 

Next time you see a co-worker busting their butt look what shoes THEY got on! Don't be shy ask them too. If they have tons of energy and are in good sprites they likely are gatekeeping the good shoes so check out the brand and pick up a pair! ;) Happy walking!
[jrsk4pq] (score 1, diepte 0) Genuinely get some nice running shoes they'll save your feet.
[jrsk5zd] (score 1, diepte 0) My first month there was horrible. Inflamed feet, was tippie toeing. After a month and after I got inserts things got better. No issues since
[jrskhga] (score 1, diepte 0) I always trust sketchers, goga mat is the best. I have a air compression leg massager, does wonders for my sore feet and wish I got it years ago. I also sleep with a wrapped ice pack near my feet to help all the inflammation. I been desperate before and cold ice water helped in very bad, rare cases of extreme foot pain. I thought it was bone spurs, but I was just very overweight for too long. It was worth shedding all the extra weight. Use compression socks as well, no one told me how much it would help. Stretching before work and in the morning helps me feel less tense and sore. Later I would use a massage gun if it gets bad enough. I do pelvic muscle exercises for my bad back, it’s done wonders. All the money and energy I poured into these items make it all worth it to deal with the pain.
[jrsl9li] (score 1, diepte 0) Good shoes, good inserts.  You get what you pay for.
Don’t buy shoes with really soft soles as they just get beat down in an hour or two.  Currently wearing sketchers slip ons and have been quite happy with them.
[jrslndm] (score 1, diepte 0) A lot of good (expensive) walking shoes that should take care of that, I’ve heard hoka is a good brand
[jrsma4q] (score 1, diepte 0) the flattest widest shoes always do me well.
[jrsngu7] (score 1, diepte 0) Do your feet loosen up as you walk but get worse standing up after a break? Might be plantar fasciitis. I'm in the same boat as an ACC associate. I dread needing to do any shopping as I leave because I'm usually just so desperate to get home and rest.
[jrsrmvi] (score 1, diepte 0) I usually wear two pairs of cushiony socks with my sketchers, it seems to work really well. Tylenol or Ibuprofen will help also.
[jrssooj] (score 1, diepte 0) Compression socks for circulation
[jrswhtw] (score 1, diepte 0) Many women (myself included) at my store wear Skechers.  I have 3 pairs and rotate wearing them to keep them fresh. 
I also take Meloxicam. It's prescription. Worth it.
[jrsx1vj] (score 1, diepte 0) So I wear work boots, thick socks and recently got arch support inserts.  They are like heaven.  One arch was swollen for days, hurt so much to walk.  I still get an occasional pain or Charlie horse, but not nearly as bad.  I also soak them in Epsom salts and use a cooling foot lotion at bedtime, with a bit of a foot massage.

Wanted to add that my knees and back also feel better with the inserts.
(70 reacties met lagere score weggelaten)

