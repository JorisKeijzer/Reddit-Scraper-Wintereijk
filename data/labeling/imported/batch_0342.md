# Label-batch batch_0342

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
Schrijf het resultaat naar `batch_0342.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1h2h3xt, lscndq, 127tug3, 1xeoeql, 1iimt86, 428ljo, qcd88d).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1h2h3xt ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-11-29  SCORE: 5  REACTIES: 36
TITEL: What socks do you guys wear to keep your feet from sweating and stinking? 
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lzj9z0f] (score 5, diepte 0) No socks raw dog it
[lzjir6n] (score 5, diepte 1) You get it. No socks, no insoles. Secret shit
[lzjan9s] (score 4, diepte 1 OP) Crazyyyyyyy work
[lzjizw7] (score 4, diepte 0) I get my safety shoes 2 sizes up so it feels like im barefoot. No sweating and no scrunched up feet. I feel like most peoole dont realize all their foot problems are because their feet have no space to be feet.
[lzj8e4m] (score 3, diepte 0) Merino wool socks
[lzjbom5] (score 3, diepte 0) I come home everyday and before i shower I take off my socks to see either 1 or both has newfound holes...
[lzjcpnl] (score 3, diepte 1 OP) I usually just take my insoles out and spray them with alcohol. I’m not a sweaty person, just my feet unfortunately. I’ll look into the socks and dry tote pouch. Appreciate it.
[lzju0y0] (score 3, diepte 0) Dickeys moisture wick socks. They work like a charm.
[lzkea3a] (score 3, diepte 0) I'm not going to lie I put deodorant on my feet to help that I have bad stress sweat so it really works for me so my shoes and feet won't smell if I use deodorant on my feet
[lzjk4jz] (score 2, diepte 0) 5 toe socks
[lzjnbi3] (score 2, diepte 0) Not so much for sweating and stink but I wear compression socks these days with some good arch support insoles has worked wonders for my aching feet, but used to have the moisture wicking socks bamboo fibre ones I think
[lzjx3sg] (score 2, diepte 1) Second this - I sweat heavily and my feet are always dry at shift end.
[lzk3qif] (score 2, diepte 1) I hope you're talking about people who eat in their cars. No way I'd eat in a lunchroom full of sweaty warehouse workers feet.
[lzkbhbm] (score 2, diepte 2) When people do it in the lunchroom it’s disgusting
[lzkkgfz] (score 2, diepte 0) No socks, I raw dog it
[lzl0j0j] (score 2, diepte 2) Lmaoo same , honestly I’m happy they enforced them safety shoes. When I used to work for a delivery station those big metal carts you pull around at the end of shift to put the tote bags and boxes in, I would accidentally run over my toes same with the pallet jack and that shit would hurt like a mf I never complained though bc it was obviously my fault and I didn’t wanna cause any safety problems lol
[lzj6pgp] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[lzj78zb] (score 1, diepte 0) Puma
[lzj82ad] (score 1, diepte 0) Darn tough + shoes that vent.
[lzj8mx4] (score 1, diepte 0) Stance🫣
[lzkthb4] (score 1, diepte 1) My heels would be tore up 🤣
[lzku4tv] (score 1, diepte 1) I see
[lzjcaq8] (score 1, diepte 0) Work Socks by Hot Feet and Odor Eaters powder. I toss Dry Tote desiccant pouch in the shoe at night to absorb moisture passively. They do make shoe dryers but i've never tried them. I am a very sweaty person.
[lzm1bqr] (score 1, diepte 1) Yup, people form bunions form wearing shoes that “perfectly” fit their feet size. A perfectly fitting shoe should be one you can spread all ur toes out, not squish ur toes and force them to each other. People do not understand the body changes over time in response to whatever you  put it through.
[lzjmxfq] (score 1, diepte 0) Air Garb the most comfortable socks I loved their ankle socks collection
[lzjoev7] (score 1, diepte 0) The ones I bought from Sam's club 2 years ago. They aren't name brand. I don't think they are Member's Mark.
[lzjydqs] (score 1, diepte 0) Add baking soda to your shoes. It works.
[lzkeecc] (score 1, diepte 0) Look up the brand Darn Rough. They make very good socks, but they are expensive like one pair per your hourly wage.
[lzkz7el] (score 1, diepte 1) Before safety shoes, I was raw dawgin vans
[lzku8bt] (score 1, diepte 0) Wool socks or bamboo fabric.
I also add shower to shower on my feet.
[lzkz4wk] (score 1, diepte 0) Costco ladies puma ankle socks
[lzmaz55] (score 1, diepte 0) Puma socks will absorb sweat.  Hanes is good for comfort.
[lzk2v35] (score 0, diepte 1) Trash.
[lzjykrw] (score 0, diepte 0) You can’t, most people take their shoes off during lunch to let their feet breathe and they tend to sweat less than those who don’t take them off. You can get that gold’s bond spray to make your shoes smell better, but just take your shoes off during lunch to let them breathe and dry a bit.
[lzjabc7] (score -1, diepte 0) Guy like me loves to suck on sweaty toes
[lzjhn9z] (score -1, diepte 0) My feet don't stink lbs.

=== THREAD lscndq ===
SUBREDDIT: r/FASCAmazon
DATUM: 2021-02-25  SCORE: 274  REACTIES: 36
TITEL: Me walking into work after my first couple of days and my feet are killing me...
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[goqscz0] (score 19, diepte 0) You work at Pedozon?
[gorj14u] (score 15, diepte 0) Hambubger 👨🏼‍🦲
[gosqrm4] (score 15, diepte 0) So, those few days turned you into a Pedo?
[goqvqms] (score 13, diepte 0) I still feel that when I get out of the car after work. You should have seen me going up and down the stairs in my first week... Oof
[goqlv77] (score 9, diepte 0) get the free work shoes as soon as you can, a little extra support will go so far
[goqrvxp] (score 9, diepte 0) God damn I felt this during my first week.. 😣
[gor9m6x] (score 9, diepte 0) I bought better shoes, compression socks and insoles. Helped 90%
[goredhk] (score 7, diepte 0) I gotta agree with everyone else. Get some good shoes or insoles. It’ll change your life
[gotehps] (score 7, diepte 1) You realize it was a joke right?
[got4cuk] (score 7, diepte 0) I feel this very strongly rn, just worked 6 10 hour shifts and my body is just broken. Lower back is out, knees are popin, and my calf muscles haven't relaxed since Tuesday.
[goswe80] (score 6, diepte 1 OP) No.  Just walked like Hambubger.  That’s it.
[gor7yh7] (score 5, diepte 0) invest in insoles if you're in it for the long run
[gorrxlf] (score 5, diepte 2) For me personally I like the sketchers memory foam. They’ll run you about $60 and will last you a good while
[gorgc1a] (score 5, diepte 0) I had to take four days off bc my car was outta commission and this is exactly how I felt walking in the house today
[gos7vlz] (score 5, diepte 0) 100% rn sheesh
[gor5au8] (score 4, diepte 3) No, no one gave a shit but you. Tf
[goqupwu] (score 3, diepte 0) So true.
[gorh2mh] (score 3, diepte 0) Double socks!!
[gosb343] (score 3, diepte 1) Hiking socks!
[gorq6gp] (score 3, diepte 0) The Zappos look ugly but help
[gorzy9c] (score 3, diepte 0) This made me laugh sooo hard
[goswh0s] (score 3, diepte 1 OP) Yep.  Veryyyyyyyy familiar with the TCAP community.  Only comparing walking styles.  😂
[gosyl1q] (score 3, diepte 2) Your name checks out!
[gosz6te] (score 3, diepte 1) LMAO!!!
[goqhbqp] (score 2, diepte 0) Omg the accuracy.
[gorrc2w] (score 2, diepte 1) Any recommendations
[gorxj2j] (score 2, diepte 3) I second that
[gorwqcu] (score 2, diepte 0) Literally me rn
[gosf9ly] (score 2, diepte 0) You do realize this is a video of a convicted serial child molester that died in prison right.
[gou23uk] (score 2, diepte 2 OP) Can’t tell sometimes.  I’ve been addicted to TCAP / Hansen stuff ever since it all originally aired.  The cult following on YouTube never cease to amaze me.
[govgsgk] (score 2, diepte 0) I look like that when I get home but I need those ot hours. This job only starts paying after 40 hours.
[gp3z6q3] (score 2, diepte 0) Brooo that was me on my first week! I Miss amazon tbh
[gpgre5o] (score 2, diepte 0) Accurate! This made me CRY laughing. Thank you!!!
[h0e1x57] (score 2, diepte 0) Just literally cried laughing
[gox2fk9] (score 1, diepte 0) Brookes I swear by them.
[grax19m] (score 1, diepte 1) The best!!!

=== THREAD 127tug3 ===
SUBREDDIT: r/FASCAmazon
DATUM: 2023-03-31  SCORE: 56  REACTIES: 36
TITEL: Minimizing Worker Foot Pain: proper shoe size; insoles; standing on anti-fatigue mats; periodic stretches &amp; position change; proper socks; cushioned toe-separators; after work care
POST (source_id=post):
🔗https://www.ccohs.ca/oshanswers/prevention/ppe/foot_com.html

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jege59u] (score 22, diepte 0) Buy wide shoes. Get one size larger. Use aspercreme to avoid inflammation. Pain is inflammation. Rub aspercreme on your feet everyday. Safety shoes will make your feet hot. Use lots of foot powder like Lotrimin to avoid sweat and a foot fungus. Change socks during your shift if you need to. Also take your insoles out of your shoes each night to make sure they dry and wash them when necessary.
[jegxi4p] (score 17, diepte 0) I was doing just fine before they made us wear safety shoes.  😒
[jegcpcj] (score 14, diepte 0) Tote Runners/waterspiders/non-inventory AA's should get an extra Zappos Voucher. Im a tote runner and my feet are starting to bleed again from shoes/insoles not lasting very long.
[jehu246] (score 12, diepte 0) Ever since those safety shoes became mandatory I developed plantar fibromas one on the bottom of each foot. Very VERY freaking painful.  It sucks that I can hardly walk after working only 5 hours .  
Fuck these damn shoes. I have good reflexes. What the hell I need to wear these damn things for anyway
[jeg5lta] (score 11, diepte 0) Feet can just be the start of trouble!
[jegw3zl] (score 8, diepte 0) It’s even worse in some sort/DS. Those facilities are like 98% walking
[jeh4ahk] (score 8, diepte 0) Fck the safety shoes!!!!! That's all.
[jegikdt] (score 7, diepte 0) I don't know, maybe they shouldn't have associates walking 25-30 miles a fucking day.  They wonder why people get hurt.  I didn't even put in these types of miles as a college athlete and they took MUCH  better care from us in our "wellness" center.  My only experience in the amazon wellness center made me never want to come back.
[jeh95fr] (score 6, diepte 0) I got planter fasciitis in both feet. They gave me 3 months off, new custom shoes, and an accommodation to limit my walking.
[jegjdm7] (score 5, diepte 1) I’m at knees
[jek0hlr] (score 3, diepte 0) We had our anti-fatigue mats taken away because the tape wore off. Corporate said we wouldn’t be getting any more.
[jegy8a5] (score 2, diepte 1) Mines 100% walking.
[jei4oah] (score 2, diepte 1) I did pick to buffer and left two hours before my shift ended and had walked 13.3 miles
[jeh2svh] (score 2, diepte 0) Dumbass making packer wear work boots like our job is that dangerous literally trying to prevent injuries while causing it at the same time
[jeh90jw] (score 2, diepte 1) You don’t have to wear work boots. Just has to have a safety toe. Get some sneakers with a composite toe.
[jez7yzs] (score 2, diepte 2) Got mine from football.
[jei4mml] (score 2, diepte 1) How did you manage 3 months off?
[jez7wrc] (score 2, diepte 2) Mind you I'm fine in my shoes but. Compromise your comfort with thicker socks, time with a foot care routine, and money for insoles and socks. 

I get why people are slightly miffed.
[jemiyrp] (score 2, diepte 1 OP) File it as a safety issue on MyHR & VOA. Amazon has been fined several times by OSHA for ergonomic safety issues.

US Department of Labor finds Amazon exposed workers to unsafe conditions, ergonomic hazards at three more warehouses

https://www.osha.gov/news/newsreleases/national/02012023

Canadian OSHA 🔗https://www.ccohs.ca/oshanswers/ergonomics/mats.html

[Scholarly studies](https://scholar.google.com/scholar?hl=en&as_sdt=0,10&as_ylo=2019&q=anti-fatigue+mats+for+injury+costs+benefits)
[jefr5ks] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[jeh1fxz] (score 1, diepte 1) This, right here!
[jehs23y] (score 1, diepte 1 OP) It is not only Amazon. The infographic was produced for all workers who spend the entire day on their feet including servers, teachers, construction, healthcare professionals, factories, & the wide world of warehousing.
[jejbrlt] (score 1, diepte 2) As someone who spent 14yrs in education....my feet never took a beating like they do now.  That's even with coaching varsity sports.  Educators get to wear whatever shoes they like, I wore my colehaans daily and never had the issues I have now.
[jemo0vw] (score 1, diepte 3 OP) But did you bend, lift, reach, & carry all day for 8-10 hours. Foot problems are the result of inflammation from repetition and poor foot care, including stretching exercises just like wrist & hand carpal tundra syndrome.

Requires wider shoes, insoles for concrete floor, right socks to wick moisture, regular wiggling of toes, and exercises 🔗https://www.feetfeet.co.uk/blogs/heel-pain/10-best-plantar-fasciitis-exercises
[jen8bz2] (score 1, diepte 4) You.must be one of those "wellness" center folks.
[jepbkkm] (score 1, diepte 5 OP) No. But nothing is more miserable than your feet hurting except chronic back pain.
[jemlw3b] (score 1, diepte 1 OP) If you accidently drop a heavy box on you toe, then its your fault if it breaks or injures the foot except you'll blame Amazon. They are doing their due dilengence and there are plenty of foot care prevention methods. 🔗https://proletept.com/what-triggers-plantar-fasciitis-and-how-can-i-prevent-it/
[jejxsa4] (score 1, diepte 2) Safety shoes/boots doesn't matter they're all garbage.
[jemmrv4] (score 1, diepte 1 OP) 20% of industrial workers develop plantar fasciitis; 10-22% of runners develop plantar fascilitas and 10% of the general population. It is **not the safety shoes** by over use of foot and ankle ligaments without a proper foot care routine including [right exercises]( https://www.feetfeet.co.uk/blogs/heel-pain/10-best-plantar-fasciitis-exercises)
[jei4p6k] (score 1, diepte 2) They gave me medical LOA with a Dr filled paper.
[jej6nys] (score 1, diepte 3) Did you get paid for it?
[jej9ki4] (score 1, diepte 4) No
[jemlhey] (score 1, diepte 1 OP) Right Socks, insoles, wider shoes, & foot care regime after work
[jezd9fa] (score 1, diepte 3 OP) You are more understanding than me. Safety shoes are **insurance** from a serious injury. It happens. One team lift done by oneself resulted in injured toes (rather than broken); great AMs, let person sit down regularly, elevate legs,  and ice instead of taking UPT for three days.
[jegy5om] (score -1, diepte 0) Orrr we can wear whatever God damn shoes we want? I've never been close to fucking up my feet at work.

=== THREAD 1xeoeql ===
SUBREDDIT: r/Warehouseworkers
DATUM: 2026-10-25  SCORE: 7  REACTIES: 36
TITEL: My feet are becoming sick
POST (source_id=post):
I started to work around 11 days ago, i got my shoes 5 days ago and my feet are starting to be deformed (bunions). My feet are almost purple and pumping after i take them. The manager told me she wont change my shoes because they couldnt give my shoes to another person (understable). This was my second time changing them due to the past size being incredibly large, and i dont know what is worse. I want to know if i can send them to shoemaker to fix them and make them wide. However, any recomendation? Whats the best thing to mantain me for walking for more days?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rlw7ap7ahts] (score 14, diepte 0) They give you shoes? Can you just wear your own?
[19rlzj7d1mn5w] (score 12, diepte 0) Go to a doctor and get a new job. Wtf.
[19rlyml7l3vlv] (score 8, diepte 2) Get shoe stretchers, or quit. It takes a few weeks to get used to it but they shouldn't... Be turning purple...
[19rlx5wtxq8qq] (score 7, diepte 0) Are you.. paid? for this work?
[19rlxk40swvk5] (score 7, diepte 1) Kind of. At the end of the week the boss will let me give him a blow job if I did good work all week. It keeps me motivated but I’m afraid I won’t be able to give him anymore blow jobs if my feet continue to worsen.
[19rlxflg6bhl1] (score 5, diepte 0) Can't do picture unfortunately. On Amazon you can get moleskin for blisters, which is just a piece of thick fabric like material that you put over your blister to stop it from rubbing against and making the blister worse. 

Also you need different insoles. Dr scholls "work all day" insoles have been my go to for insoles. The extra padding helps substantially. 

Both of these are 30$ combined but the assistance they both provide, I'd shell out 100$ + and I'm only making 21 an hour. So they are damn good. 


Even with these, your feet will hurt week after week but the pain gets substantially more tolerable. 

Basically you just beat the living piss out of your feet. It takes time for them to "heal." But with these two items, you will never feel the level of pain you currently do. 

Also check out what to do to help ease the pain of your feet after work. One idea is elevate them for a period of time, soak in some form of powder, but there are things you can do to ease the pain. 


Your shoes laces need to be tight so your feet arent sliding around, but you still want some room in the toe box to wiggle the piggies.




Edit: stop changing shoes. I understand you current ones may not be the best size for you, but until you have some rest on your off days and get back feeling fresh, you won't be able to tell. 

But the more you change your shoes the worse it is going to get.
[19rlzyizwmls5] (score 4, diepte 0) Buy a few pair of winter socks that are thick as hell and put a good pair of gel inserts in the boots.
[19rm4cqvudxab] (score 4, diepte 0) What country is this happening in? Can't trade your shoes in because they can't give them to someone else? Are you kidding me with this? Are you in some formerly Communist country in Eastern Europe, or in some 4th world country somewhere? And you're asking if you "can send them to the shoemaker to fix them and make them wide"... are you kidding me with this?! 

Dude, seriously, where are you at? Send them to the shoemaker....?
[19rlwe47ribwh] (score 3, diepte 1 OP) I cant wear my own shoes for safety reasons and the company politics. I might need to take an appointment to the doctor for it and my manager seems tired of this issue and i dont want more problems.
[19rlx3o6er7b7] (score 3, diepte 0) What shoes do they give you?
[19rlyqrumnwsk] (score 3, diepte 0) What job is this?
[19rm0aid8vao2] (score 3, diepte 0) see a doctor; get new job
[19rm3r2ptbfet] (score 3, diepte 0) I would definitely try shoe stretchers or like you said try a shoemaker. Also if they are made of leather try using leather conditioner to soften which will help break the shoes in. Best of Luck
[19rm66a9sgiwz] (score 3, diepte 1) Lmao … seriously.
[19rolyl05ioxx] (score 2, diepte 2) I take it they just have to be steal toes...? Never heard if a place giving a shite once u got the steel toes on.
[19rmi5uph0lvn] (score 2, diepte 3) I gotta use my feet to do the work silly goose. We only get paid in giving blow jobs after the work is done.
[19rm64nptna2r] (score 2, diepte 0) I work a warehouse job and am on my feet 8-9 hours a day lifting thousands of pounds. I’m 6’1 215 … no blisters , callouses , fungus or bunions. Take care of your feet by any means necessary. Better socks , insoles , proper fitting shoes.
[19rn58roxhhhd] (score 2, diepte 2) That's why your feet are having problems. YOU WILL CONTINUE to have problems till you get a proper shoe size. Keep talking to your leadership.
[19rmqxy67aqiq] (score 2, diepte 0) wtf kind of shoes are you being given?

If you can, get some nice heavy duty insole inserts OR if you can, get Hoka shoes - they make a world of difference standing on concrete all day
[19rmyq7ux0hxg] (score 2, diepte 0) Are your shoes too small?
[19rn4yuqkuf2c] (score 2, diepte 0) Sounds like to be me you wide feet. You need wide (EE) with your normal shoe size. Otherwise it will be tight around the front of your foot and cause issues like bunions. If you are wearing size 10 and you’re 10.5 it shouldn’t be that painful unless you have wide feet 

Not sure where you live but this wouldn’t fly in Canada.
[19rn3x45o7ohu] (score 1, diepte 1 OP) Ador unisex shoes.
[19rmcb97ulww1] (score 1, diepte 2) I'm no expert but I'm pretty sure you're doing it wrong if you need your feet for that.
[19rn3vxmb7n42] (score 1, diepte 4) Whats the lunch room like?
[19rn3obkyhe4j] (score 1, diepte 2 OP) There you have!
[19rn3wj2j2lds] (score 1, diepte 1 OP) Thank you very much for replying! I will buy your recomendations. Yeah, my wide feet can't tolerate most of the shoes. I have three pairs of sporty snakers and flip flops, nothing else. I tried soaking them in warm water, it got better. However, i will try to buy my owns, but now i wont change them and try to keep going until i get used.
[19rlyk2n4w5he] (score 1, diepte 0) Takes longer than that, you'll be fine
[19rn3xyyhn26a] (score 1, diepte 1 OP) I work part of picking but i also i heavy lift boxes and clean the place
[19rm1zq05m478] (score 1, diepte 0) Da helly
[19rn42aypue2o] (score 1, diepte 1 OP) Thank you!!!
[19rnelg3ahzgj] (score 1, diepte 2) You’re Welcome
[19rn43o6btupw] (score 1, diepte 1 OP) Kinda off, south america. The fact they gave me shoes is too much.
[19rmmza9mbn44] (score 1, diepte 0) Where do you work? What country? Don't dox yourself.

Since they offer shoes, do they offer the correct size? Are you wearing your correct size?
[19rn4d4ew6k78] (score 1, diepte 1 OP) I compared them with my common shoes and they are not even my proper size. I am 10.5, they are 10.
[19rn3l1xo5800] (score 1, diepte 1 OP) Ador unisex shoes, brazilian made. They are strong, the tip is strong for protection. Well, my feet are shattered. I feel follow your advice, thx.

=== THREAD 1iimt86 ===
SUBREDDIT: r/Teachers
DATUM: 2025-02-05  SCORE: 277  REACTIES: 36
TITEL: Folks, we're the staff in the lower-decks of the Titanic.  The iceberg has struck.  I know we're professionals and our job still needs doing, but I have to say that my feet are starting to feel really damp.  So, maybe the way I polish the brass-work shouldn't be our chief concern, at the moment?
POST (source_id=post):
Last week my school had a student-free PD day; it's been on the schedule for a year.  The agenda projected on the screen was centered around our district's current broad-stroke expectation for us (lets hear it for Content and Language Objectives, everyone!).  As a 17-year classroom veteran, it was rote PD slop and nothing exceptional.  

Not on that schedule, though, was the matter that admin first addressed.   

When the start time came, before anything else, our principal acknowledged the ICE raids and the fear of student safety on campus.  Her assurance that our district would not comply with ICE was reassuring, but then someone separately brought up what might happen to kids whose families are taken way, and a whole new wave of anxiety rushed over us as it sunk in further how cruel these policies are.  Eventually there were no more questions and we sat in stunned silence. 

Our principal then moved onto the pre-planned agenda and slides, after which we broke into our Teams and spent the remainder of the day filling out their silly little charts.  

It all felt so surreal. 

In my mind, I pictured us on the Titanic.  At first, I remembered the band who famously played on until the final moments of the ship, doing what little they could out of a sense of grim acceptance and noble duty.  But then I realized that even that comparison would be too glamorizing of what this feels like. 

In a proper comparison, I wouldn't even be above deck.  Instead, I feel like I'd be a lowly member of staff below decks, tasked with some menial duty- folding bedsheets or polishing flatware.  

And even as the icy water laps at my ankles, I still have  some idiot (\*cough\* District specialists \*cough\*) leaning over my shoulder and telling me how to "more effectively" do my job.

Stop the simulation, please.  I wanna get off.

SAFE WORD SAFE WORD!! "Arugala!"

Escape!  Escape!  Control-Alt-Delete!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mb6y8yp] (score 86, diepte 0) I'm stealing a lifeboat, filling it with the good booze from the first class section, and heading out to see.
[mb7dqfn] (score 58, diepte 0) IIRC: If anyone ever wondered how the electric lights on the Titanic stayed lit up until the final plunge, it was because below-decks, engine-room men were asked to keep the electricity going until the last possible moment, so that the scene up top wouldn't turn into absolute chaos in total darkness other than a few flashlights and flares. Even knowing that this was an even more probable death sentence than they already were facing, enough electricians, technicians, and coal-heavers answered the call and went down in the belly of the monstrous ship, with not even a fighting chance to get to a lifeboat. That's how I recall it anyway. 

In the 1950s movie *Titanic*, an officer tells the request to a senior engineer down in the engine room and adds this probably meant they would go down with the ship. He answers in working-class English: "Well, sir, that's the way of it sometimes." (from memory, but the gist is accurate. 

I hope we don't break up and sink to the bottom of the sea, although damned if this government might not do it to us ourselves. But in the meantime if it helps, think of oneself not as below decks folding sheets or polishing flatware, but someone even farther down in the ship -- keeping the lights on until the last possible moment.
[mb7cxol] (score 38, diepte 0) I said as much to the district/network reps last week. I snapped. I absolutely snapped and raised my voice because these two high heel high horse 🐝itches came in screaming at us about a policy that was allegedly always the rule that they were now cracking down on. They were made we had made ZERO uploads for documentation and I flipped a shit because I said they have no idea how we really take care of kids and families who are too afraid too even show up to school, and that despite my kids dropping like flies because they’re afraid to leave their homes or shelters, that they (network) were in fact the data police and that they were belittling and degrading us by screaming at us to do more
[mb7evud] (score 32, diepte 0) Anyone spreading rumors about icebergs will be disciplined
[mb72f19] (score 25, diepte 1 OP) Those who can are doing exactly that.
[mb7dg84] (score 18, diepte 0) Work hasn’t been my chief concern since my third year of teaching maybe. That’s when I realized it’s simply a job and I’m not going to be able to change lives as the system will always be broken and admin will always expect us to be better. But I get what you’re saying, if I ever need to quit I am ready!
[mb7lg1h] (score 15, diepte 0) I’m teaching about totalitarianism and pulling no punches with connections to today.
[mb8i1qu] (score 13, diepte 2) They weren’t doing a metaphor, it’s just their plans for the weekend.
[mb8gyyq] (score 12, diepte 0) We do a big amusement park field trip for our eighth graders, and for a lot of our kids… *especially our ELs*… this is the first and perhaps only time they will go to an amusement park until they are adults (if they even go then!). 

As we’re finalizing funding and attendance planning, a huge chunk of them dropped out. Kids who were so excited, worked so hard to earn it, walking away. Every single kid had two questions for us. 

“How do I know that if I go, I’ll come back?”

“What if I come home, and my parents or siblings are gone?”

I’m so livid at the state of the country that these kids have to stress about these things instead of enjoying these activities.
[mb7mg7h] (score 10, diepte 0) Yeah. We had district doing walkthroughs today. They seem more concerned about about whether teachers have the right information on their configuration boards \[Like students even read them?\] than what is actually going on regarding classroom instruction.
[mb7rmnq] (score 8, diepte 2) Well, they're also setting fire to the ship while it sinks.
[mb7y72f] (score 7, diepte 0) Today our PD was broken into two. The first half was planning for state testing. The second half was protocol on how to handle ICE coming on campus. Our principal wisely allowed us to leave early because everyone was anxious and hurt for our scholars. I had a student ask me for three hugs today, I barely know her, but her anxiety was palpable. I mentioned in our meeting that it is important for us to take care of our own mental health because we're pulled in so many directions. We're expected to bodily protect our students in case of an active shooter. Now we're expected to protect them from being taken by border patrol. There's a possibility of reductions in force because of the lack of funding with the department of education possibly being dismantled. This is the perfect storm for a mental health breakdown by educators. Please take care of yourselves. 🤍
[mb7ydgl] (score 6, diepte 1) Angry upvote⬆️
[mb9c0no] (score 4, diepte 1) I hope this was received as intended.
[mb9k2mr] (score 4, diepte 1) Answer not a fool according to his folly, lest ye become like him. Answer a fool according to his folly, lest he become wise in his own eyes.

Totally support you yelling back. 

But next time, also consider having some fun with such fools. They're mad, really? How's yelling working for them as a personnel  management strategy? What a perfect occasion for restorative justice, positive motivation, creating relationships, and anything remotely connected with whatever you all were supposed to be "documenting." Passive aggressive, but seriously: are there spaces on these documents where you can enter the information you cite in your "flipped" objection? If you have tenure, yell, and play it every way in front of an audience. Don't even bother talking about their behavior, just do a monologue about your own classroom experiences. 

Thank you for speaking up for your students. Keep it up.
[mb8xo3a] (score 3, diepte 1) That’s the spirit 🫡
[mbem6e4] (score 2, diepte 2) I am not tenured but after I spoke my AP doubled down on our behalf because she’s seen first hand the work I personally do (I was assisting with a lot of family/community engagement) and told the networks instead of doing over a thousand uploads (2 per objective with 38 objectives per child in a class of 16) we would collab with kindergarten to focus on the most critical elements for the transition to next year. I do like your strategy, this just wasn’t my first showdown with one of the 🐝s. I also recall us trying to goad them/do the passive aggressive approach before and it literally goes over their head that we’re being sarcastic or passive aggressive. Every one of those suits got their job from knowing someone else, and they’ve repeatedly told us they’re new to pre-k (so they genuinely have no clue what we do)
[mblo4w0] (score 2, diepte 3) Get your tenure asap. We need you!
[mblqjt0] (score 2, diepte 4) I am trying 😭 my last school put many obstacles in my way, people were cliquey, and when I tried to find out who was spreading rumors about me one of the veterans said “I’m not revealing my sources” unironically. I decided to leave that place despite putting 4 hard years of work in. I really hope I can earn my tenure at my new school because I can see myself here for a lot longer than the last place
[mblrnj0] (score 2, diepte 5) I still say: We need folks like you going forward these days. Just stick to the rubric, stick to whatever is written on the official forms. 

But please keep secret notes on such things as "I'm not revealing my sources"!!! Because it is stunning in the moment, because it is so laughable. But then, you must face the fact that this personal asking is after somebody who can expose them for doing something really wrong!!!

Who knew?
[mb9bokw] (score 2, diepte 1) The proper course of action is to make ice cubes. We have to get through this somehow.
[mb7kizt] (score 2, diepte 0) All PD that is not related to this year’s state testing, is part of state required PD, or addresses current concerns should be canceled from here on out.
[mbae3p7] (score 2, diepte 1) That's not till April for me, it's gonna be a long couple of months 😞
[mb8aewh] (score 2, diepte 0) Keep shoveling that coal, you sots.  We need to pour on the steam.
[mb8vo5q] (score 2, diepte 0) You teach English, don’t you?
[mb9348a] (score 2, diepte 0) Wow!! Your admin actually acknowledges things?!? Amazing!/S 

Mine is a waste of space that hides in his office. Zero leadership, all fluff.
[mbb49ex] (score 2, diepte 0) I show up, I teach, I go home. I didn't create the problem and I sure as hell am not responsible for any solutions to it other than voting against Trump which I did.
[mbch0eb] (score 1, diepte 2) This has been helping me a lot to understand both how to personally process everything, as well as how to communicate to others what is happening: [the rubicon](https://youtu.be/0YFdwfNh5vs?si=a9t340sMYHxkOUrP)

(Full Link)
https://youtu.be/0YFdwfNh5vs?si=a9t340sMYHxkOUrP
[mbd6up3] (score 1, diepte 2) Yes, I know a family that moved to Canada
[mbdgwn0] (score 1, diepte 3 OP) If things get really bad, Canada is not going to be far enough away.
[mbf1l8n] (score 1, diepte 4) Your right
[mb86d21] (score 1, diepte 1) Wait…what is this in RL?
[mbengzh] (score 1, diepte 2) Twice I was singled out, one time I was being sarcastic and one of the reps yelled at me to repeat what I said, so I said it with my chest 😉. The second time was after I said what I said (my coworkers said I was composed so maybe I just felt like I was losing my mind?) and the reps tried to intimidate me by focusing on my language “I’m focusing on your words, because you said ~I’m~ belittling you?” And so I again emphatically said yes 😂 I really was shaking inside but my team said I handled myself well 🤷🏽‍♀️
[mb9kfsk] (score 1, diepte 1) What is on the spreadsheet that gets them dinged and what gets them points? Not learning outcomes, and not even "high stakes" test scores! Nothing happens when the whole school is below expectations, but the admin and the district officials keep on cashing those checks!
[mb9kwcc] (score 1, diepte 1) They let you hug your students without suffering repercussions, and they don't penalize you for discussing students' anxiety? You must have tenure, bc untenured teachers get fired for compassion.
[mb9l0fa] (score 0, diepte 1) And well paid, always on time, with no mistakes from payroll!

=== THREAD 428ljo ===
SUBREDDIT: r/Teachers
DATUM: 2016-01-23  SCORE: 13  REACTIES: 36
TITEL: What shoes are best for teaching?
POST (source_id=post):
Just finished my first full day in the classroom and my feet are killing me!!! We are talking throbbing horrible pain here... So as silly as this post may seem, what shoes do you guys wear that are both professional and comfortable all day long? Thanks so much!

Edit: Thank you everyone for your suggestions and advice!! I put an order in for some that I hope work out, but if not I will try others that were suggested... Excited to have some happy feet now!❤️

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cz8gzfm] (score 8, diepte 0) Dansko even though everyone will make fun of them, Mephisto, Born, etc.
[cz8n0zo] (score 6, diepte 0) Clark's baby.  2 years and going strong.  They look better as they age.
[cz8mkvq] (score 5, diepte 0) I'm a dude. Im also disabled (mild cerebral palsy) and I work in Education. I refuse to wear dress shoes to teach in. Somebody important coming to campus I might have suit on but I've got dark colored sneakers on my feet. If your doing your job well nobody's going to be looking at your feet anyway.

Look into Merrell or Clarks brand shoes- theyre super comfortable. I'm not sure if they have professional styles for women- but I would highly recommend them. Definitely buy some for off-duty footwear. I'm of the opinion that your shoes shouldnt draw too much attention.... sneakers are fine just dont make them neon or red etc.
[cz8l427] (score 4, diepte 2) I used to wear Dansko but switched to Sanitas which are still made in Switzerland instead of China and seem to last even longer and are cheaper. Recommend buying at REI so you can return if you hate them and their excellent staff can help you with the fit and then future pairs at 6pm.com
[cz8k39w] (score 3, diepte 0) Shoesforcrews.com makes shoes for people on their feet all day.  A little expensive,  but they're well worth the money when you're crawling home because of how bad your feet hurt.  I invested in a pair after two weeks of working in a hardware store walking between 6 and 8 miles a day.  The shoes were a godsend
[cz8l8j6] (score 3, diepte 0) I love me my Clarks.  They're expensive, but they last.
[cz8lolm] (score 3, diepte 0) Clarks
[cz9fff2] (score 2, diepte 3) I wear Danskos or UGGS and they both are fabulous.  Danskos last years if you take care of them and polish them regularly.  In the past few years Dansko has been producing some really cute ones.  In the beginning they all looked like nursing shoes.  Check them out!
[cz8i3b6] (score 2, diepte 0) Dunno if you need boy shoes, or girl shoes.

For boys, Ecco is good. The Cole Haan with the Nike Air soles are pricey, but totally worth it if you can afford them.

For either gender, I highly recommend checking out SuperFeet Insoles. All the world of difference.
[cz8prii] (score 2, diepte 1) I wear my Bushacre 2s almost everyday
[cz8lhrm] (score 2, diepte 0) I got a few pairs of nice faux leather boots that have no heel and a nice cushy sole. They work great for me!
[cz8lm9d] (score 2, diepte 0) Born if you have to wear closed toe shoes, Chacos if you work at a school that is a bit more relaxed in its dress code.
[cz8mf5i] (score 2, diepte 0) I wear doc martens
[cz8oe1z] (score 2, diepte 0) i wear vans but i dress pretty laid back so i dont know if that would fit your style.  also my floor is carpet which helps
[cz8oi8q] (score 2, diepte 0) I get a lot of my shoes at DSW - just got a pair of cute patent leather flats by Dr. Scholls and they're super comfy, along with some "loafers" by Tahari. Both high quality shoes, both such reports comfortable.
[cz8t9zz] (score 2, diepte 0) Brooks addiction Black sneakers. They rock so much. I have now moved to Noats as their mary-janes look better with work clothes but the Scholl ones are good.
[cz8vaqg] (score 2, diepte 0) I love Frankie4 shoes, not sure if they are readily available in places other than Australia but well worth a look if they are.
[cz8xb9y] (score 2, diepte 0) I actually wear columbia hiking boots most of the time but we have a fairly lax dress code.
[cz8xtlo] (score 2, diepte 0) I wear skirts and dresses a lot, so I love to wear boots. Aerosoles makes really comfortable boots that look stylish but don't hurt my feet.
[cz8y29w] (score 2, diepte 0) I use shoes that are for sports
[cz8y444] (score 2, diepte 0) Love my element topaz shoes !
[cz8yu46] (score 2, diepte 0) I swear by these:  http://www.tunefootwear.com/
[cz8zy6i] (score 2, diepte 0) Cobb Hill, They're made by the new balance company so it's like sneaker flats.  This pair is my favorite http://www.cobbhillshoes.com/Cobb-Hill-Emma-CH/CAH13,default,pd.html?dwvar_CAH13_color=Black&start=19&cgid=10000
[cz90x42] (score 2, diepte 0) Dr. Martins. They make a lot of different styles, and they're comfortable and supportive. Plus they last forever (I'm on year 3 of every day wear with my work pair, and I have boots from them that are 10 years old).
[cz92wxo] (score 2, diepte 0) In winter, boots are fantastic. Not only do they look less frumpy, but they can take the weather outside. My Borns are super comfortable and with a little leather care, have held up for years. In warmer weather, I'm a big fan of the athletic shoe, even with dressier clothes. Blame Ellen, but you can get some sweet kicks that hold up to all that standing.
[cz978je] (score 2, diepte 0) I only wear sperry's.
[czatqtt] (score 2, diepte 0) I alternate between Nike Free's and Sperry's.
[cz8hay6] (score 1, diepte 1 OP) Thank you!!!!
[cz8pb1n] (score 1, diepte 1) Mephisto is the bees knees!
[cz8jcka] (score 1, diepte 1 OP) Sorry I should have specified... I am looking for females shoes! But I will check out those insoles. Thank you!
[czdik8o] (score 1, diepte 1) Personally I had a terrible experience with shoesforcrews when I had to get them when I worked for a restaurant, but I'm sure not all styles would be that bad. Mine made my ankles bleed and my feet hurt for days after only a couple hours. Yikes!

Really glad to hear that they work for others though! Maybe I just got a bad pair then
[czdiwwt] (score 1, diepte 2) Definitely not good! I'm glad I avoided that.  Ouch.
[cz918hx] (score 1, diepte 1) Seidman?
[cz91vf8] (score 1, diepte 2) > Seidman

Context?
[cz955fy] (score 1, diepte 0) I hope this doesn't come across the wrong way, but honestly the gym will make more of a difference than any brand of shoes. Since I started going regularly and doing leg exercises more often, my legs and feet never hurt after a day teaching.
[cz9hiah] (score 1, diepte 1 OP) Don't worry, I don't take offense, and that is definitely on my to do list... I know that a very big part of the problem is related to the fact that I need to get in shape! The start of student teaching has shown me that I really need to work on my stamina in order to give my best all day long. So much to do!!

=== THREAD qcd88d ===
SUBREDDIT: r/USPS
DATUM: 2021-10-20  SCORE: 3  REACTIES: 36
TITEL: Foot pain. CCA. What to do?
POST (source_id=post):
So today on my route I started to experience pain in my heel. I've never had anything like it before. I'm a CCA with a year in and being worked 10+ hours a day. All walking. I work 6 days all delivering mail, they give me Amazon Sunday off because one person on our bracket is out for injury. 

We're being sent to another office every day that has these giant walking loops. Last night they gave me 6 of them. I'm not exaggerating about the 10 hours a day. Saturday I was sent to another office, Monday, and Tuesday.

I took Advil and limped through the day, finishing my hold down and an hour 30 extra.

When I was about to leave somebody asked me about it, so the supervisor had me fill out a form. They asked me if I wanted to go to urgent care. I said I hope it goes away by tomorrow.

What are you supposed to do in that situation?

If this doesn't go away there is no way I can continue to push through it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hhfd1jr] (score 17, diepte 0) Go to the doctor. Get a note. 

Secondly, if your are driving your personal vehicle to the other office while on the clock, then stop doing that. When they try sending you, tell them you’ll take the work truck or they can give you a ride. See how fast they let you go home. 

Fuck management. Your health is more important than them and this job. Go get looked at and get a note. Call out right now.
[hhf8xa5] (score 9, diepte 0) How often are you buying new shoes and new inserts? If you're walking 5 miles a day, that means a shoe designed for 500 miles of use (that's most 'athletic' style shoes), you go through that usage in just over 3 months. If you're doing 10 miles a day, that's just 1.5 months.

Start splurging on shoes. You make your money on your feet, they deserve some of that OT and PT money.
[hhfqbr0] (score 6, diepte 1) I love this attitude! Second that motion.  Management gives zero shits about you.  Fuck em
[hhfcc6a] (score 5, diepte 3) Or a heel spur. I've had both unfortunately. For the plantar I used to roll my foot on a golf ball. You can also try soaking your foot in Epsom salt and if you can get the swelling down find some stretches to do for it. I ended up getting custom orthotics after the plantar and the extra arch support helped a ton
[hhf9uy9] (score 4, diepte 2) You got a fitbit or something? Odds are you're going through the 500 mile life of the shoes in under 2 months, so that's why they're lasting 2 months or less. I personally like the Rocky TMC postal boots, others say it's overkill, but I'll change the inserts once every couple weeks when I'm over 10 miles a day. The Nike Air Monarchs are good in a dry climate, wet areas they get eaten up very quickly.

Perhaps others have other suggestions, but I'd personally act like you're a shoes hound and always have a few pairs on hand to swap out of say when a pair didn't dry right overnight, etc.
[hhflq4g] (score 3, diepte 4) Socks, more socks, and even more socks, to be perfectly honest. Get some real socks, not just what's sitting in your drawer.

https://smile.amazon.com/Carhartt-Mens-Pack-All-Terrain-Socks/dp/B01AHVZZFG/  - for me, socks make all the difference, they make up for me sometimes not bothering to order shoes. :)
[hhkgrz2] (score 3, diepte 3) I wasn’t at fault. A lady rear ended my personal vehicle on the clock. Immediately called the union president because he works in my office so I’m super close with him. He came out, along with my supervisor at the time, to take pictures since cops didn’t come out. Since I was rear ended, she was 100% at fault. Her insurance covered the damage to my car (about $1300ish in damage) and then usps covered medical. I called the union president first because I knew it would be an issue since it was my personal vehicle but I was on work time. He’s the one that urged me to never take my personal vehicle anywhere after that. He even had the district manager tell him he’s not allowed to take his personal vehicle from the office to the union hall to do union work—he should be taking his work truck. 

Another thing to note: I once got a parking violation at work. My city gets normal rental minivans with regular plates during peak season. For some reason I got stuck with one that did not have a usps magnet on it like all the others. Didn’t realize it until I parked in a no parking zone, not thinking about it because I do it all the time in a work truck, and got a fine. It was only ~$30 but management said I had to pay it because I knowingly and willingly parked in a no parking zone in an unmarked vehicle. Union president came at them hard because it wasn’t my fault I got an unmarked van. Won that one real quick and got reimbursed. 

I hear a lot on here about how their union stewards/officers suck. I don’t know what I’d do if I didn’t have my steward. I’m the most unlucky person and he’s helped me out in so many unique situations where I do nothing wrong but management is just stupid. Because I’m so close with my union president, I feel like I get kind of special treatment because they know I’ll immediately go straight to the president and he’ll grieve it. I feel kinda bad for other CCAs in my city, but I’m also basically the only CCA at my station (out of seven in the city) who has been there for more than just a couple months, so I kind of have nobody to stick up for me if I need it.
[hhffycm] (score 3, diepte 0) Get to a podiatrist. 
I used to have bursitis in my heels.  It wadms excruciating.
[hhf9dqa] (score 2, diepte 1 OP) I go through shoes like bananas. Seem to get 2 months before something is worn out.

What do you recommend?
[hhg0s36] (score 2, diepte 6) no cotton socks
[hhgl0ov] (score 2, diepte 6) You could try https://darntough.com  their socks are pricy, but they are well made and have a lifetime replacement guarantee.
[hhfa0r9] (score 2, diepte 2) Nike Air Monarch.
and/or arch supports.
What you've got is plantar fasciitis.
Google it.
[hhg7qub] (score 2, diepte 2) Fuck management 10k times! Take care of your body. If you want to be a mailman, you have to be able to survive doing it for atleast 25 years. 

SLOW DOWN
[hhjnjfc] (score 2, diepte 1) Agreed on taking your own vehicle. I got rear ended in my personal vehicle on the way to another office and it caused a lot of problems with insurance and who covers what. I rarely get sent to other offices now, but whenever I do, I tell them I will only go if I can take a work truck after my accident. More than likely, they’ll tell me yes, plus, depending on where I’m going, I’ll get at least an extra 15 minutes of pay to bring the truck back and pick up my personal vehicle.
[hhkkzzy] (score 2, diepte 4) Well done. Thank you for this. 

It’s funny how anal the PO is about safety checks but are willling to send you out on the clock in an unregulated vehicle. 

The word needs to be spread to ccas that they should never use their personal vehicles.
[hhfqg39] (score 2, diepte 0) Your health is more important.  Fuck management.  We are all numbers.
[hhg09xq] (score 2, diepte 1) Heard good things about Hoka. Had eyes on the Clifton 7 edition. Which one do you have?
[hhg1m6n] (score 2, diepte 2) I've been using the Bondi SR.  They are pretty cushy feeling.  I like them in combination with the green superfeet a lot.
[hhfrd9d] (score 2, diepte 0) Heel pain can mean just about anything. Try looking up “Planar Fasciitis Stretches” and do those every morning before you get up, and periodically throughout the day. But if you can’t walk at all, then it could be something else. Like people say...

Go to a doctor.
[hhfyksr] (score 2, diepte 0) Honestly, if you’re really in that much pain call out and see a podiatrist. In the meantime, lots of ice. Take care of yourself first.
[hhfymh8] (score 2, diepte 0) https://www.amazon.com/gp/aw/d/B07BHHL8LL?psc=1&ref=ppx_pop_mob_b_asin_title check these kicks out! I walk 11+ miles a day and these things are a blessing, haven’t had a problem!
[hhgb81p] (score 2, diepte 0) Short term, you need to do what's best for you. That may involve taking a day off or two from work and going to the doctor.

Some Long term advice. Wear more comfortable shoes. Try sneakers if you're not already using them. Expensive =/= better for shoes. Skechers is pretty legit. Get insoles for your shoes. In most cases, expensive = better here. Dr Scholl's is a legit brand. When you get home, soak your feet in HOT water. This helped me a lot. A final piece of advice, try this simple exercise which was recommended to me by a coworker. Get a Tennis Ball and roll it under your (bare) feet while you're at home sitting down. You can use one for each foot if you got 2. Sounds stupid but it's surprisingly effective. At first that will feel painful, but the more you do it, the better your feet will feel overall.
[hhfhr97] (score 1, diepte 3) starting soon(ish\*) and I do live in a wetter climate, great lakes region.  until I get the 90 days in and a uniform allowance what would be a decent enough shoe till then.  Air Monarchs are the recommended I always see for CCA starting out,  but if they wont last the 90 in this are anything else you could recommend that is new CCA budget friendly?  I prefer boots due to the are I am in.   


\*-in the background check holding pattern offer phase (ext) going on month 2.
[hhfwd57] (score 1, diepte 5) that does make a lot of sense.  I have some hunting socks but not a lot.  looks like it will be on my first paycheck shopping list.
[hhgkpbi] (score 1, diepte 7) Also, every time you buy new shoes - get 2 pair of the same ones and rotate them everyday so they can air out for a whole day in between uses.
[hhgm5qo] (score 1, diepte 7) Winters around here can go from calm to below zero in no time flat due to the lakes, when it gets colder I will have no issue paying top dollar for good socks and thermals.
[hhfed7d] (score 1, diepte 4) true. when your feet hurt it can change your gait which can cause more problems with the knees and hips and back. gotta take care of your feet man.
[hhjpigp] (score 1, diepte 4 OP) What did you do for the heel spur?
[hhl497i] (score 1, diepte 5) Ice packs, vitamin I (ibuprofen), and light stretching until the pain went away, but the actual spur is probably still there. I think they need to be surgically removed but if you can get rid of the pain and inflammation thats kinda the key. I'm not a doctor though, just sharing my experiences, so do take it with a grain of salt.
[hhkdoxs] (score 1, diepte 2) Wow. So what happened with the insurance? Who paid? 

I was bullied for so long to use my personal vehicle by management and now I know that it is my right to not volunteer to use it. 

You are the prime example of why this is in our contract. If you care to explain how everything panned out, I would be grateful. If not, I’ll just continue to tell the 204b to go fuck Himself. Lmao.
[hhfll5j] (score 1, diepte 0) Agree w/ u/kingu42 on checking your footwear first, socks included.

Is the pain in one foot or both feet?  If it’s primarily your satchel carrying side; I’d start bugging my supe for a new shoulder pad and carrying less weight in there when possible.
[hhfptis] (score 1, diepte 1 OP) It's my right foot, satchel side.. Just came out of nowhere today.

Thought it was getting better but just went to get food and still hurting.
[hhfr52a] (score 1, diepte 0) I really like my Hoka shoes with the green superfeet insoles.  Not sure if this will help your issue.  May want to go to a doctor and have them check it out.
[hhfrtlc] (score 1, diepte 1 OP) I think it's related to heel spur. I definitely have one. It just has never bothered me.
[hhh61oc] (score 1, diepte 0) roll a tennis ball around under your heels when you get home
[hhhljpv] (score 1, diepte 0) Sounds like plantar fasciitis. Did your heel hurt extremely bad upon getting out of bed and taking steps? I was off a week for this and am still battling it. Look up samurai shoe inserts on Amazon and invest in copper fit compression sleeves they cost ten bucks a pair. I had to take a prescription strength steroid and they gave me stretches to do. The heel pain cleared up but I still hurt like a son of a bitch where my toes connect to my foot.
[hhi4661] (score 1, diepte 0) I would post a question on Reddit. Do not bother to see a podiatrist; that would be a waste of time. Those doctors think they know everything because they study medicine for a bunch of years, but people here know more.
[hhjpb6a] (score 1, diepte 0) Try high end hiking boots - Salomon, Vasque, Eddie Bauer.  They made a huge difference for me and the cost isn't really that bad because they last longer.
If it's your heel it's probably a tendon.  Massage your calf deeply.
[hk3n2n8] (score 1, diepte 0) I definitely recommend replacing the insoles in your shoes. I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my foot pain went away (and back and knee pain too). These are made from cork so they mold to your arch and absorb shock/impact. and obviously way more affordable than custom, and really comfortable.

