# Label-batch batch_0395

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
Schrijf het resultaat naar `batch_0395.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(8 threads: 1c1n3ft, u5o9nr, 1frfbpn, y2mhah, 108nfk2, 53c4rn, 1rmj1gw, 156w6mx).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1c1n3ft ===
SUBREDDIT: r/Residency
DATUM: 2024-04-11  SCORE: 9  REACTIES: 31
TITEL: MUST-HAVE shoes!!!
POST (source_id=post):
So I start residency this July! I want to invest in a great pair of shoes. Any recommendations? I usually get bad plantar fasciitis so if any shoes that help alleviate that discomfort would be a bonus, if not I’ll get insoles (recommendations for those too please)! Thanks :))

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kz4hifv] (score 26, diepte 0) Podiatry fellow here. I swear by brooks, with their varying stability options, you’d be hard-pressed to find a line that works for your foot type. Hoka’s are OK but they overdo it with the cushioning imo. If you’re in a surgical residency, Dansko’s are good for long days in the OR, but not great for walking a lot.
[kz4ecse] (score 12, diepte 0) Some people love Hokas, but personally, I don’t care for them. If I wear tennis shoes, I like Altra. Lots of extra toe room and good arch support. But tbh, I’m a clog person. Danskos have great arch support.
[kz4dnx1] (score 11, diepte 0) Crocs, preferably camo ones.
[kz4ocm0] (score 8, diepte 0) I’m a big fan of my ultraboosts
[kz4o069] (score 6, diepte 0) Asics!! Or go to Fleet Feet if you have any near you. They use a machine to actually find the best matches of shoes based on your feet
[kz4ikyj] (score 5, diepte 1) I see someone else is cultured in the anesthesia sub lol
[kz4fwkl] (score 5, diepte 1) Altras go hard
[kz4ijqm] (score 4, diepte 1) Didn’t see the last part about inserts: powersteps! Amazon or most running/shoe stores. You’ll have to try a couple of combos out with stability shoes +/- the inserts. Sometimes any shoe with inserts does the trick, sometimes stability shoes and inserts can be too much. Trial and error.
[kz4ofjo] (score 4, diepte 1) As a Family Medicine Resident and Marathon Runner, I agree.
[kz5ntuq] (score 4, diepte 0) Not gonna lie, Yeezys are comfortable as HELL.
[kz5fvm2] (score 3, diepte 0) Vans all day
[kz68724] (score 2, diepte 1) Calzuro > dansko all day every day
[kz6bnrl] (score 2, diepte 2) I have calzuros too! I swap out every now and again. I will say, while I like the arch support on the danskos, I find myself wearing my bright organe calzuros more 😂
[kz5mqiq] (score 2, diepte 3) Technically yes. If you have specific deformities/require accommodations. Also customs will typically last a lot longer. But the literature suggests that across the board there is minimal difference for normalish feet (Tran 2019). Customs can be very pricey too unless covered by insurance (most commercial insurances will cover them btw). Sooooooo idk. Yeah? Hahah
[kz5lejv] (score 2, diepte 1) Woooooot! Glad I went with the right choice
[kz4m6ef] (score 2, diepte 0) Mephisto Rainbow are super comfortable

As are Finn Comfort Vaasa

I have many pairs of expensive dress shoes and am willing to spend on shoes. I have also sought out the most comfortable work shoes, price not considered,  and these are the winners for me.
[kz5ipy3] (score 2, diepte 1) Omg I’ve never heard of Fleet Feet until your comment, 100% gonna go check that out!
[kz4ozpa] (score 2, diepte 0) I alternate between Brooks sneakers and Birkenstock Boston clogs (I’m peds, and it makes me laugh that my teenage patients now think they’re cool)
[kz4t1ez] (score 2, diepte 0) Brooks for wards (lots of walking), Alegrios for surgery or L&D or clinic (anywhere where there’s lots of standing but not a lot of walking).
[kz5i6pu] (score 2, diepte 0) As a PT — Best thing for plantar fasciitis is calf stretching!
[kz5ncvc] (score 2, diepte 0) Asics 2000 or NB with their beige insole
[kz5xu5z] (score 2, diepte 0) ASICS gel nimbus 25 are like clouds, prefer them to hokas
[kz6bwfw] (score 2, diepte 0) Surgery - Birkenstocks
[kz5lh1b] (score 1, diepte 2) Are there any benefits to custom?
[kz6858t] (score 1, diepte 1) Dansko’s smell like anus. Calzuro’s are the high breed.
[kz5eex8] (score 1, diepte 0) Brooks Ghosts have been my go to for my prev job where I walked a lot everyday and now in residency. They also help me run away from my problems.
[kz5gln5] (score 1, diepte 0) Brooks yo
[kz6r2wk] (score 1, diepte 0) Surgeon of 40 years I found new balance to be best for me. Lots of cushion and support.
[kz4appb] (score 0, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[kz6828f] (score -1, diepte 0) What an interesting post that’s never been asked on this subreddit.

=== THREAD u5o9nr ===
SUBREDDIT: r/pharmacy
DATUM: 2022-04-17  SCORE: 4  REACTIES: 31
TITEL: Expensive sneakers vs cheaper shoes with insoles
POST (source_id=post):
Is wearing a reasonably priced pair of shoes with dr scholls or superfeet insoles just as good as a pair of ultra post for example?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i53i67w] (score 12, diepte 0) hoka shoes if youre a nerd

if not, i put insoles in my dress shoes (yes i wore dress shoes only when i used to work in retail)

&#x200B;

DONT FORGET THE COMPRESSION SOCKS (get the graduated ones from amazon \~15mmHg). your feet and legs will thank you -TRUST ME
[i537yoy] (score 8, diepte 0) I have expensive shoes with insoles .after standing on my feet for 10 pls hours ,i wanna make sure my feet are protected .ultraboost ,btw,where NOT   for me even though everyone recommended it
[i53gqq5] (score 7, diepte 0) I prefer relatively expensive shoes vs cheap ones with insoles.  I like Hoka One Ones ... The huge amount of cushion really seems to help
[i53yayv] (score 4, diepte 1) It took 6 months for my ultraboost to break in. They hurt my feet for that long then all of a sudden it became the most comfortable shoes I own.
[i55off7] (score 4, diepte 0) I chose the "why not both" route and bought some nice boots and super feet insoles. I was sick of walking through my cheap sneakers in a few months and the insoles worked wonders on my sore feet.
[i53i9xv] (score 3, diepte 1) >ultraboost 

dont forget the graduated compression socks too
[i58ol6n] (score 3, diepte 1) I guess I’m a nerd. Probably should have known.
[i542wp5] (score 3, diepte 0) I had super bad plantar fasciitis at one time. I then switched over to hokas and haven’t looked back. I have no foot pain at all anymore
[i54s9dj] (score 3, diepte 0) Ultra Boosts worked for me, but like medication everyBODY is different.

Edit: While I don't use compression socks(yet) I vet my socks weekly. Any signs of wear and I chuck them.
[i55m4he] (score 3, diepte 2) They were recommended to me by someone else and I have been wearing them daily since October. I can say that they are worth it.

But definitely don't forget the compression socks. I wear Sockwell that I get from Amazon.
[i55yy7l] (score 3, diepte 0) Ultraboosts + compressions 👌🏻
[i5g4nis] (score 2, diepte 1) which style of hoka did you get?
[i55kc3i] (score 2, diepte 2) They helped mine. I'm 350lbs, finding shoes that fit and don't just hurt is a challenge. I've had three pair of Hoka's and really do love them. My last pair i was disappointed because the back of the shoe wore out really fast, but that was me not wearing them properly (sliding them on and off instead of lacing them up). My first two I wore them till they fell apart.   


Another recommendation if you don't like the super cushy sole but like the support and not achy feet (at least for me) is the Brooks Glycerine.
[i55mqcv] (score 2, diepte 4) Almost a year. I'm very hard on my shoes/feet. I don't run but I have a long gait, I walk swiftly, and beyond being big, I carry heavy things around often. I should change shoes more often, but I tend to wear a shoe all day, from about 530/6am to 1030p at night. I wear the same shoe to work out that I wear to work. If I can get 7 or 8 months out of a pair of shoes I'll recommend them to anyone.
[i5g4kcy] (score 2, diepte 5) which style did you get? i’m thinking between the bondi and clifton. not sure which is better
[i5i9i8t] (score 2, diepte 7) hmm do you have the wide or the regular size? my feet are pretty wide but most athletic shoes are fine, converse are tight on the sides for me though, I would go for wide but I kind of want the white bondi’s but they only have it available in regular size, but of course if the regular is too tight i’d rather get it for comfort
[i5khtyo] (score 2, diepte 8) I have the regular and it's not bad. I am sized for a wide but they were accommodating enough. My next pair I will be getting the wide though.   


I'd go with wide if you are a wide width, and make sure of the return policy :)
[i5kot3x] (score 2, diepte 9) thank you for answering all my questions ☺️
[i55eq7q] (score 2, diepte 0) I wear Kuru Quantum with compression socks and it has made all the difference in the world. My legs and back are no longer achy after 10 hour days.
[i55mwfs] (score 2, diepte 3) I have both compression socks and diabetic socks for those rougher days. I'll look at the Sockwell's though. I can't believe the difference just socks make!
[i5akhxb] (score 2, diepte 0) definitely invest in insoles IMO. I feel like even expensive shoes don't necessarily have good insoles. Wouldn't consider dr.scholls or superfeet quality insoles though. i've tried every brand of insoles/orthotics on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walfulton.com) and immediately all my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[i544btr] (score 1, diepte 1) dang my flat feet are pretty bad too, i recently heard of hokas and was considering buying them but looks like 3 commenters mentioned it too. definitely gonna buy in the future. 

are you saying it helped with your arch support too?
[i55kk00] (score 1, diepte 3) how long would you say it lasted you?
[i5h9y1n] (score 1, diepte 6) I got the Bondi. I was able to try them on and walk around in both. The Bondi had a bit more cushion and just all around fit my feet better. Even after a year and the fabric on the back of the heel being torn up, they still feel great on my feet.
[i5m1huv] (score 1, diepte 10) You're welcome.
[i55ko20] (score 1, diepte 1) I really need to get a pair of these. I have only seen them in the wild once, and they were on a nurse. She loved them, said it was her third pair. Currently I'm in New Balance 880's and Hoka Bondi 7's and they are both dying.
[i55sqey] (score 1, diepte 4) Seriously?! They aren't just for little old ladies. LOL
[i57cjz2] (score 1, diepte 1) Just ordered my second pair of Kuru Atoms after having spent 3 months with my first pair and needing to rotate them out. Kurus are awesome!
[i56hzgr] (score 1, diepte 0) Crocs
[i57hf2o] (score 1, diepte 0) I wear crocs with my scrubs ¯\_(ツ)_/¯
[i5ftli2] (score 1, diepte 0) Expensive

=== THREAD 1frfbpn ===
SUBREDDIT: r/physicaltherapy
DATUM: 2024-09-28  SCORE: 4  REACTIES: 31
TITEL: Fun question: Starting IP Rehab, what are your scrub and shoe recommendations 
POST (source_id=post):
Especially for shoe recs I want something comfortable for my plantar fasciitis BUT maybe waterproof for incoming rain and poop storms????

Maybe I’m overthinking? Haha

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lpchqtf] (score 12, diepte 0) Fabletics has great scrubs. You can sign up for a free membership  for like 2 weeks to get their member prices on your first order. I’d say they are more comfy than figs. Just make sure you cancel it. Shoe wise, I’m not sure of waterproof shoes but Hokas or Brooks are very comfy. We get 40% off Brooks if you sign up with your license number. I work in IP rehab and wear the brands and haven’t had problems yet.
[lpclb2d] (score 8, diepte 0) I work in IPR, honestly not too bad as far as rain/poop goes, certainly not on the scale of acute care :D

I don't usually wear scrubs but 2nd the rec for Brooks. Hokas are nice too, but my feet feel good after a full day in Brooks and the 40% off is awesome.
[lpcuyei] (score 4, diepte 2) I think it's the sport medicine ambassador program somewhere on the brooks site, sign up with your license #.
[lpcvpma] (score 3, diepte 1) You can also skip the member credit every month so you don’t pay anything but still have the member price when you want
[lpco5ze] (score 3, diepte 0) I use figs and tennis shoes (Nike pegasus) with spare scrubs in the trunk. You may want to go to a running store and get fitted for the appropriate shoe.
[lpdhmmh] (score 3, diepte 0) Brooks because 40% off for PT/PTAs. I have flat feet and like their adrenaline and glycerin line. Hospital provides scrubs so can’t help you there :)
[lpdp506] (score 3, diepte 0) Brooks is the only answer.
[lpcwel6] (score 2, diepte 2) That’s what I usually do but have forgotten a few times.
[lpcxgya] (score 2, diepte 1 OP) Thanks! Can’t beat 40% off!!
[lpcxvsj] (score 2, diepte 1 OP) Thanks, there is a great running shop near me.
[lpeoj91] (score 2, diepte 1) I agree having a spare pair of scrubs in the trunk, I was puked on one time it’s rare. But I had to borrow a coworkers scrubs she had in her trunk and learned. It’s a nice thing to have.
[lpcvnwa] (score 2, diepte 0) I have Asics, Adidas, Hokas and Brooks. I think Adidas are the comfiest. One time, a toilet filled with poop overflowed while the patient was on the toilet with me and the physical therapist present. We had to get the patient back to bed and fortunately patient just thought it was funny. In home health, I had to help a patient with hygiene in bed and it took forever. Daughter would throw wet rags really close to me and soiled my shoes. Thought about putting those shoes in the laundry machine, but I ended up throwing them away.
[lpcxsw1] (score 2, diepte 1 OP) Thanks. I’ve heard people swear by addias. Whew thanks for the cautionary tale. I may go up to the acute floors so trying to keep that in mind……
[lpd5j5q] (score 2, diepte 0) Wink joggers are my fave purely for the pockets and they fact they don’t collect dog hair 🙃
[lpdaylw] (score 2, diepte 0) I go for Jannuu scrubs and Crocs Dylan Clogs. While they don’t have the absolute best arch support out there I find them to be comfortable and super easy to clean! Jannuu scrubs are adorable and go on sale kind of often too. They’re high quality and look hella good
[lpdhxrh] (score 2, diepte 0) I love Hokas!! I had a lot of foot pain in my outpatient clinical and switched to Hokas Gaviotas for the 100% cushion and support. In acute care, with my Hokas I have no foot pain during the day - but I get to sit a little more. I do think I'm getting a little bit of PF right now, but I don't think thats the Hokas fault, I just need to work on stretching my gastrocs. 
Mine aren't waterproof and I did get peed on recently, but I just put them through the wash over the weekend and they dried quickly. 


I don't really have scrub recs. But I do wear target joggers and love them!
[lpdoaj4] (score 2, diepte 0) Figs for scrubs! 

Clove shoes if you want waterproof. APL techlooms for style. I replaced the insoles with a green superfeet insole for more support!
[lpe0ln1] (score 2, diepte 0) Mandala scrubs have the figs look for a fraction of the cost. Brooks for the sports ambassador discount and comfiness
[lpf8tkv] (score 2, diepte 0) I wear an old pair of Brooks, I did spray them with scotch guard to make them a little water resistant but honestly if they get soiled I'm probably just throwing them out. 




For scrubs I prefer jogger style, they're never hanging down or swooping into the way and then stay clear off the floor at all times. Can't recommend them enough.
[lpg7fc4] (score 2, diepte 0) I wore Cloves, but then I was experiencing tingling in my heels. I switched to Flux and haven't had any issues.
[lphzsfp] (score 2, diepte 0) I work in acute, but I wear Dickies Dynamix scrubs. Waaay cheaper than Figs or Fabletics, but super comfortable and stretchy and I personally like that the pants are joggers so I don't worry about my pants scraping the ground or anything.

Also, it's personal preference but I like scrub tops with front pockets as it's always nice to have an extra place to shove something when you need it.

I wear Brooks shoes both because they're comfortable and because of the 40% off for rehab professionals. It's a hella good deal and they're great shoes to boot.
[lpis6o6] (score 2, diepte 0) All birds has really good shoes and they have some waterproof ones though I’ve never tried that type. They’re regular shoes are great
[lpccmzw] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[lpcxccg] (score 1, diepte 1 OP) Thanks so much! This is very helpful. I would not have thought of Fabletics
[lpcqquj] (score 1, diepte 1) How do you get 40% off of brooks? How have I never heard about this?
[lphk3dw] (score 1, diepte 2) Sign up as a medical professional at id.me
[lpef0io] (score 1, diepte 2) Brooks with the discount from their professionals program. My feet have never bothered me in a pair of Brooks, even after putting miles and miles on them running. I would recommend them for work or activity
[lpia4b6] (score 1, diepte 1 OP) Thanks, scotch guard is a good idea. Otherwise I’ll plan to dodge incoming packages if possible while maintaining patient safety haha
[lpfixij] (score 1, diepte 0) On clouds!!!!!
[lpi9ry8] (score 1, diepte 1 OP) Thank you! I’ll check out Dickies. Nice to have some cheaper options
[lpjjk5p] (score 1, diepte 1 OP) Thanks!

=== THREAD y2mhah ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2022-10-13  SCORE: 12  REACTIES: 31
TITEL: what is your to save for hurting feet on the line
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[is3ub5y] (score 13, diepte 0) I've had plantar fasciitis for over a decade. I use two lacrosse balls to massage and stretch out the bottoms of my feet before I put on any pair of shoes; often when I take shoes off too. That and lots of achilles/calf/hamstring stretching. 

Keep two 16 oz water bottles in your freezer for the really bad days.
[is3yips] (score 9, diepte 0) Good shoes(yes they’re fucking expensive, just do it), long hot showers and baths, working out on your days off
[is4cjb3] (score 7, diepte 0) Lay on your back with your butt as close to a wall as you can get it, then elevate your feet against the wall for 10-15 mins. All the blood will flow back into your upper body and release tension on your feet. 

Rolling them out with lacrosse balls was mentioned as well, that’s a great one. 

Epsom salt soaks help also.

Edit: a word
[is3zf86] (score 6, diepte 0) I’m usually gearing towards the preventative side. Compression socks and two pairs of shoes (changing halfway through a shift helps somehow, dunno the science)
[is5feip] (score 5, diepte 0) I had plantar fasciitis in both feet for years. Changed my diet, rolled my feet every day on a golf ball, eventually went away. Don't skimp on shoes, and get insoles.
[is3shgp] (score 4, diepte 0) Warm epson soak and rub
[is3wzk8] (score 4, diepte 1) That sounds miserable. What are lacrosse balls subsitutes? Do the stance strech and toe hold stretch on the regs? Maybe do the lower back twist strech too.
[is42z4v] (score 4, diepte 0) My go-to was eucalyptus epson salt in hot water and just soak my feet for awhile... Also, advil.
[is45mca] (score 4, diepte 0) If you can afford it, I recommend seeing a podiatrist and getting orthotics (but who of us can afford those?) I found birkenstock insoles to be a godsend.

Soaking your feet in Epsom salts helps, too.
[is53fd0] (score 4, diepte 0) Rock some wide toebox, zero drop shoes. Xero makes a fantastic pair of minimalist non slip shoes. Your feet will still get sore, but the discomfort is more akin to muscle soreness than true pain. Your back, knees, and ankles will also thank you.
[is3xvej] (score 3, diepte 2) It can be intense, but I sit on the couch to do it. I don't try to stand on them. I live in Maryland, so the dog and I regularly find lacrosse balls on the street. Baseballs and field hockey balls would work too; softballs are too big and golf balls are too small. 

I'm in my 40s and I run every day, so yoga and stretching are also a part of my morning routine. 

Another one for free: do calf stretches against a table leg or wall during lulls on the line. It loosens up everything from your toes to the middle of your back.
[is3z42g] (score 3, diepte 3) You are as inshape as you can. Listen to this fucker. That toe up lean forward stretch only does so much. Pretty sure a tendon is gonna snap someday.
[is3vd0m] (score 3, diepte 0) I rock cons, arkansas feet ive been told. Aside from gel inserts or something, ibuprofen? Warm bath seems good but no elevation. You need relaxation and a rub. Maybe just a fuckton of motrin so you can die of liver failure before it really starts to hurt.
[is3wit9] (score 3, diepte 0) Zero drop shoes resolved all of my foot and knee pain
[is4a5pa] (score 3, diepte 0) I buy a new pair of Dr. Scholls every few months.
[is50xn4] (score 3, diepte 0) Shoes with memory foam, that most likely are designed for flat feet I assume you have.  
Get an extra pair of soles that are also made with memory foam.  
Make sure they're fucking slip proof, water resistant.  


I also found changing socks mid shift, a 5min break does a lot.  


This might set u back 100-500$ depending on country but its ur feet, ur health.  Shoesforcrews make shoes like this.
[is5kmoh] (score 3, diepte 0) Use an ice bath for 15 minutes every night: just enough for the bottoms of your feet

Had plantar fasciitis for a year, nothing worked until I went with the ice water

Also switched to New Balance slip proof shoes for the last couple of years — much better on the feet than typical kitchen clogs (in my case)
[is609vs] (score 2, diepte 3) Have you tried massaging your calf? Like outside muscles. Sorry if I sound dumb but I too have/had plantar. I randomly was working knots out on the upper midline of my calf and felt my big toe relax some. Took a few weeks but it got better.
[is7uyif] (score 2, diepte 1) I am a poor man, but I do have $230 eccos, and these suckers r pillows upon my feet.
[is44rc6] (score 2, diepte 0) Hash no I'm not joking best thing I discovered in years
[is44vd3] (score 2, diepte 1) Hitting the dab pen 🖊 as I type
[is45hjy] (score 2, diepte 4) I was in the same boat but when I was finally able to get it again I realized why I missed it so much. If your in Canada you can have it delivered to your door in the morning
[is6a818] (score 2, diepte 0) Compression helps for sure. I really like the Superfeet DMP insoles as well.

Edit: the copper ones are very similar.
[is7n5nz] (score 2, diepte 0) Aftermarket/prescription Insoles
[is83abc] (score 2, diepte 0) Shoes feel like 80-90% of the battle. I have to get real non slips soon (started at a new kitchen) but i have an old pair of nike bball shoes that work great, can do 14-15 hr days w no problems/pain to speak of
[is8bubr] (score 1, diepte 2) Less expensive than the shit shoes that fall apart mid service and you gotta replace every 5 months
[is451cg] (score 1, diepte 2) For me personally it has to be hash it's something about the high that just relives the pain in my feet
[is459yv] (score 1, diepte 3) I don't think I've tried hash since high school it's worth a shot. It seems lately it's just been worse and worse I keep adding new mats to the supply list lol
[is5axi8] (score 1, diepte 0) Get a pedicure.
[is70oue] (score 1, diepte 0) Ice water. Submerge your feet into the water for like 5-8 mins or until you can't take it anymore. It hurts but afterwards your feet feel great.
[is7a8oe] (score 1, diepte 0) Update I dug out my old SAS nonslips and stole the mats from the drink area. All I want for Xmas is my own floor mat 😫

=== THREAD 108nfk2 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2023-01-10  SCORE: 10  REACTIES: 31
TITEL: Hit me with your aching feet advice
POST (source_id=post):
I have worked on my feet since I was 15… I remember the first days when foot pain was unbearable, then got used to it. Sore feet was a reality and it would always go away. 

Last October I gave birth to a ten pound baby. Near the end I was so uncomfortable and now I know why, that was quite a lot of extra weight. 

Had to go back to the kitchen recently, for many reasons, it’s my husband’s and my business, I’m the food person, and also working in a busy kitchen is much easier than taking care of the kids. 

But damn. The foot pain now is on another level. It doesn’t go away when I put them up at home. It hits hard when I step out of bed. 

Need to treat them and get new shoes. 
 I think plunging them in ice might help but I don’t know if I can handle that!

What do y’all do for your feet? Thanks if you have read this far.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j3tb8u7] (score 11, diepte 0) Roll them on a tennis ball, work your way to something firmer like a lacrosse ball, and finally a golf ball. Hurts at first but slowly it helps a lot.
[j3ts3au] (score 10, diepte 0) Epsom salt foot baths and sleep with your feet elevated on a pillow all night, really helps when things are bad
[j3tddaf] (score 8, diepte 0) Insoles in your shoes for sure but I also now swear by comfort mats after I started using them. They're the mats similar to bartenders or dish pit mats, but they're solid instead of hole-y. The company that provides your kitchen linens should be able to send mats if you request them.

Most people bitch about having to clean them, especially if you don't have a dish machine or only a single bay dish machine, but they're worth the clean-up time for my back not killing me all the time.
[j3tsd78] (score 5, diepte 0) Your shoe size can actually increase when you're pregnant, it's one of the few things that doesn't ever "bounce back." Are you still wearing the same size as pre-pregnancy? Might help to go up a half size. I don't have any advice otherwise. I flip between Tom's crocs and docs. My slightly wide feet and high arches just don't like service work.
[j3tdtv9] (score 4, diepte 1 OP) Hate the ones with the holes, I’ll look into mats.
[j3veeox] (score 4, diepte 0) I'm not huge into yoga but there is a lady on YouTube names Adrienne who made a whole series of videos for poses and stretches that are targeted for food service workers that really really help. I get really bad pains in my shoulders and this is the only thing I've found that helps relax them through the day. Some of her videos focus on feet and ankle stretches and strengthening. 

Ngl, you feel kinda dumb the first couple of times you do it but the relief is pretty immediate.
[j3txdo2] (score 3, diepte 2) Lacrosse ball works better. It’s harder than a tennis ball so you can really stand on it when you roll for max pressure. Helped my plantar fasciitis
[j3tei8d] (score 3, diepte 2) The ones with holes are awful, comfort mats are actually squishy.

I only added one mat to our first request for them because we juice turmeric and it stains the floor. After everyone worked on the mat, they all wanted one for their stations as well. I wish I had been working on these things many years ago.
[j3tcbky] (score 2, diepte 1 OP) Wow thanks so much! We actually have quite a lot of tennis balls so I’m gonna try that right now.
[j3te34h] (score 2, diepte 0) I massage my own feet after work. It’s blissful. Proper soles for the shape of your foot will help too
[j3tihhn] (score 2, diepte 0) Do drugs until you can feel your feet/body.
[j3tw7mh] (score 2, diepte 1 OP) Once I’m done breastfeeding I think I’ll try this
[j3u7337] (score 2, diepte 0) Dr. sholls work insoles. Trim to fit. Change them out several times a year.
[j3updo2] (score 2, diepte 2) The ones I wear are a full leather upper. The croc style clogs they have don’t have a replaceable sole, but are still a very solid shoe. I wore them for a bit also.
[j3y1352] (score 2, diepte 2) Hey just to add, I recently switched from crocs to birks and it's been night and day.  I had severe pain in my metatarsal behind my 2nd and 3rd toe from too much forward pressure on my foot and couldn't even go for a walk without it hurting.  

Also with Birkenstocks you can replace the insole which is a big game changer too
[j3va1ah] (score 2, diepte 0) Sounds like Plantar Fasciitis. Freeze a plastic water bottle, put it on the ground, and roll it with your foot with decent pressure.

Does your kitchen have mats?
[j3xgsng] (score 2, diepte 0) Get kitchen crocs and put some thick insoles in .
[j3tatz9] (score 1, diepte 0) Hey there, we need your help!  Please help us find the best posts to the community last year!  Nominate and/or vote in the annual Best of the Subreddit contest.  You can nominate the best posts, users, and comments to the community in 2022.  Go here to nominate and vote: https://www.reddit.com/r/KitchenConfidential/comments/zzwi0s/hey_rkitchenconfidential_what_were_the_best_posts/

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/KitchenConfidential) if you have any questions or concerns.*
[j3tkmle] (score 1, diepte 0) When you relax on the couch stretch your hamstrings by flexing your feet up towards your shins. Spread your toes out as you do it. Do little circle exercises with your ankles. When I get home at night I wiggle my feet constantly to work at the muscles that were only working in one way all day. The ball mentioned earlier is good. They make them with little spikes to massage your feet if you want to take it up a notch. I also have compression socks with separate toes that are nice when my feet need help during the day.
[j3tmk6l] (score 1, diepte 0) Paraffin baths are so nice, learned about them from my mom for her arthritis and started borrowing hers whenever I visited before getting one myself great for both the hands and feet after a long shift
[j3tw8gp] (score 1, diepte 1 OP) That’s great thanks
[j3tzox4] (score 1, diepte 0) Get some really good shoes. Once you get home lie on your back and put your feet up on a wall helps with swelling and pain.
[j3ug6ay] (score 1, diepte 0) I’m a fan of the Birkenstock line of kitchen shoes. Spendy but worth it. Personally I wear the Linz. The cork footbed lasts forever, has actual support not just squishy foam that breaks down, and when you wear out the non slip a cobbler can replace them. I’m on two pairs over the last decade, and the old pair are still in my office as perfectly good backups.
[j3up2rz] (score 1, diepte 1 OP) Pleasantly surprised to see that these contain no leather! I have been looking for something like this. I’m a big fan of Crocs as they have lasting power, but their soles go smooth after a while. These look like a top-quality option.
[j3uqu6t] (score 1, diepte 0) One thing I really like, that help my feet/lower legs are compression boots.   You can get a pair on Amazon for like $50.  Nice to put on for a half hour after getting home.
[j3vmyh1] (score 1, diepte 1 OP) Wow great recommendation. 

Spent the last few months doing yoga to prepare for childbirth so I assume the embarrassment is along the same lines.
[j3w5t7j] (score 1, diepte 1) Seconding this. Everyone is right about the tennis balls too but nothing has helped daily aches and pains like yoga.
[j3vgw0e] (score 1, diepte 0) I have a foot massager machine! It squeezes my feet so tight it's such a release 🤣  
Also investing in good shoes with inner soles to suit
[j3wq1ti] (score 1, diepte 0) Ice baths is quite extreme, try to at least finish your shower with a cold stream on your legs and feet ! I absolutely second the advice on yoga with Adrienne, it was a life saver for me. You can also ask your pharmacist for cream for feet that give an icy feeling it really make the massaging easier. And finally, compression socks ! Prescription is better because they take your exact measurements but you can also find non prescription ones that really help.
[j3zvtih] (score 1, diepte 0) Go to Walmart and stand on that machine that measures your feet for the insoles. They’re $50 but 100% worth it. I couldn’t even walk when I got home after work, then someone told me about them. In 10 years I’m on my second pair. I’ve gone through maybe 15 pairs of shoes, but each time stick those insoles in the new pair and they’re automatically comfortable. Haven’t had foot pain in 10 years!

=== THREAD 53c4rn ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2016-09-18  SCORE: 4  REACTIES: 31
TITEL: What kind of slip resistant shoes do you wear?
POST (source_id=post):
I usually just go for the cheapest at Walmart, but those only last maybe 4 months.  They also kill my feet even with insoles. Is there a kind of shoe that you like?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d7rqbip] (score 5, diepte 0) Crocs are great.
[d7rwxpc] (score 3, diepte 0) Danskos
[d7s581e] (score 3, diepte 0) Mozos
[d7rt0c8] (score 2, diepte 0) I'm all about the Birk's free insoles for life. Worth it.
[d7rw3kt] (score 2, diepte 1) > free insoles for life

How does that work? I just bought a pair of Super Birkis but threw out the box and receipt.
[d7s06li] (score 2, diepte 2) I haven't had to do it yet, but my coworker did about a month ago. I'll ask him tonight though
[d7swn0i] (score 2, diepte 1) whosever down voting this is crazy. Danskos take a couple weeks to break in but will last 5 years.
[d7s34tq] (score 2, diepte 0) In my country safety shoes (for stuff like dropping knives or splashes of fry oil) are obligated in the kitchen. So I wear the standard issue hot weather army boots. Made for heavy duty standing and walking, good support for feet and ankles, and safe too. 80 euro's for two to three years of use, which the boss pays for.
[d7spavx] (score 2, diepte 2) My mozos did not last as long as I would hope, the glue started peeling off the front along with the part of the toe.
[d7s1foy] (score 1, diepte 1) I've been wearing the same pair of Crocs for 5 years. The first time I wore them, I shuffled my feet and broke off on of those straps, but I don't like them anyways. Only now is the heel almost treadless and part of the sole is starting to come off. I'm considering throwing down some good cash on something that could be more comfortable, but medium comfort and years of durability for less than $40 is very appealing.
[d7sz95i] (score 1, diepte 1) yep and they're cheap on Amazon. I wear the Bistro ones. They have a nonslip sole and no openings in the top. Quite comfortable and they were only about $32.

ETA details
[d7tqa2j] (score 1, diepte 1) That welded sole always seemed to come off mine. Rolling in some new balance sure grips now. They rock.
[d7u6wfo] (score 1, diepte 2) I had that happen two pairs ago.  I chalk it up to the cleaning/degreasing chemicals I was using in that particular kitchen at that particular time.
[d7rzjr8] (score 1, diepte 1) I've never heard of the free insoles thing, how do you go about taking advantage of that? My insoles are shredded.
[d7sg2nb] (score 1, diepte 3) Also interested.

My super birkies insoles probably only have 6 months left in em
[d7sp0aa] (score 1, diepte 3) Great name!
[d7rv398] (score 1, diepte 0) Redback Alpine boots. If they payed me I'd shill for them. Steel toe or no, slip resistant, comfy as fuck, and last for years without maintenance, more or less forever with maintenance. The kind of boot you can wear indefinitely and not have sore feet. The kind of boot I would plate because fuck you it's that good just take it and go.

Crocs are cool too tho.
[d7sxh4i] (score 1, diepte 2) Yeah for real. The pain was terrible when I was breaking them in
[d7t6q45] (score 1, diepte 3) I've had mine a year or so now and they have become some of my most comfortable shoes. Some people just can't hang I guess...
[d7slqi2] (score 1, diepte 1) I obviously don't know your country, but the hot weather army boots from when I was in the US army had absolutely no traction. I would be ice skating through the kitchen if I wore them to work now.
[d7s7lol] (score 1, diepte 1) Mozos here too. They're great. The tread is still great after a year and the ones I have don't need to be laced so they slip on and off but are tight enough to keep my feet comfy.
[d7tpaz6] (score 1, diepte 3) One of my toes is trying to bust through, there's a tiny hole. I think next I'm gonna get Crocs. I just need to find some that aren't so wide.
[d7sil82] (score 1, diepte 0) I've been wearing froggz clogs for about a year now and they've done me right. I got mine for about 40 bucks. You're feet will smell pretty rough at the end of the night though.
[d7sp1k5] (score 1, diepte 1) The shoes for crews ones, you mean?
[d7suq1r] (score 1, diepte 0) Regular work boots. I slip sometimes
[d7syrly] (score 1, diepte 0) [those](https://www.bestatterkleidung.com/media/image/product/81238/md/sicherheits-halbschuh-s3.jpg)
[d7t4i0y] (score 1, diepte 0) Clogs, Keen Utility
[d7trqk9] (score 1, diepte 0) The safetsteps from payless
[d7u2k0r] (score 1, diepte 0) I like the Dexter steeltoe hikers from Payless.  I've worn the same pair for 2 years and they still don't even need insoles.
[d7rwa7n] (score 0, diepte 1) Yeah they are
[d7ryvqy] (score 0, diepte 0) Crocs

=== THREAD 1rmj1gw ===
SUBREDDIT: r/Chefit
DATUM: 2026-03-06  SCORE: 0  REACTIES: 31
TITEL: Is it possible to become a chef if you cook with your feet?
POST (source_id=post):
I'm wondering if there is any regulations or licenses against cooking with feet as a professional chef?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o8zw3me] (score 14, diepte 0) Before anyone makes any more jokes at this woman’s expense it should be noted that she’s legitimately an armless woman. As chefs we know this is pretty untenable for a professional kitchen however simply wondering and wanting to not limit herself from potential opportunities is completely valid.
[o8zr5nw] (score 10, diepte 0) I think you'd have a hard time finding a place willing or able to accommodate someone who has to use their feet to cook.

Cant think of anything in particular that would prevent it regulations wise, you'd just have to be able to maintain sanitation standards, which again, is probably pretty difficult to do practically.
[o8zxx20] (score 9, diepte 1 OP) Thank you for saying this, I probably should've include it in my post.
[o905pec] (score 3, diepte 2) Do you already know how to cook with your feet
[o90dk3s] (score 3, diepte 4) Unfortunately it’s going to be very difficult to find a commercial kitchen where you can build these skills while you work. Start working on it at home. I will never say never. Everyone deserves a shot and the kitchen is one of the last places where all people are created equal until they prove themselves.

If you came into my kitchen and demonstrated how you could efficiently move and work, with ease and skill, I’d give you a spot on prep. I don’t know how working a line would work given the accommodations you would need. 

There are content creators who cook using their feet, I’m sure you’ve seen them but studying their content for ideas on how to build skills and technique would be great. Maybe even reach out to them personally and see if they have any tips. Or consider creating content yourself! I’d watch videos of someone learning to cook with their feet completely from scratch, that would be very interesting.

If anything, I encourage you to just practice at home. Cooking, both professionally and personally, can be very fulfilling.

Further, I don’t know how my health department representative would respond and they are the final word on what is acceptable as far as health and food safety.
[o90dss5] (score 3, diepte 4) Mostly because of the ease of movement required. It’s potentially a trip hazard for others working with you as well.
[o8zsr9x] (score 3, diepte 0) Would need to find custom foot gloves lol
[o90c7s1] (score 2, diepte 3 OP) How so?
[o90e2zb] (score 2, diepte 4) It's a chaotic and often tightly spaced environment. What if someone bumps into you? What if you fall? Would you be able to react quickly enough or with enough range of motion to avoid injuries? Knife handling is another concern, though dexterity and strength is going to vary by person.

I want to be clear, I'm not saying someone can't or shouldn't. Just that there's *a lot* of variables and a significant amount of places tend to limit risks ask much as possible. 

These are just things I thought of off the top of my head, I've spent a considerable amount of time as an owner/operator and chef for reference on my perspective.
[o90bp5f] (score 2, diepte 2) I think precision and speed are necessary in most commercial kitchens. Restaurants want dishes to come out uniformly no matter who is on shift. If one day my favorite soup has 1/2" carrot chunks instead of carrots sliced 1/8" on the bias, it would be noticeable.
[o8zy2e6] (score 2, diepte 1 OP) Do they actually exist, it would be really helpful if they are.
[o8zswyn] (score 2, diepte 0) No.
[o90b2cw] (score 2, diepte 1) A reality game show is not representative of an actual workplace environment.
[o90eobw] (score 2, diepte 2) Ok thank you. Then realistically no. At least state side, employers are asks to provide reasonable accommodations and having to adjust all table heights, stoves and prep processes would not be reasonable. 

I’m not saying you can’t do it from home, but from a logistics stand point, I wouldn’t hire you. I’m sorry to be so blunt, but between sanitation practices (I don’t think they make foot gloves), physical layouts of facilities (we can fit a chair on the line), and the constant variance in tasks it is too much yo ask an operator to take on for you, whom I don’t know.

I can appreciate keeping your options open, but so may restaurants and chefs run razor thin margins and the perceived increase in costs and decrease in productivity wouldn’t be worth it
[o90ec0q] (score 1, diepte 5) Excellent comment
[o90ee1s] (score 1, diepte 5 OP) Thank you for being honest. I've always found feet dirty and used my prosthetics unless it's a must. I'm trying to make peace with it. I actually have never seen anyone cook using their feet, would really appreciate it if you could lemme know where to find such tutorial/guidence.
[o90gccp] (score 1, diepte 6) [here’s](https://youtu.be/UTLTknsm67g?si=O8jf-X_v6TFBdca0) one video I found. If you search “cooking with no arms” you’ll be able to find some content.
[o91ts05] (score 1, diepte 7 OP) Thanks, will go look that up.
[o900kkn] (score 1, diepte 2) I honestly couldn’t tell you if they do or don’t
[o90c6yg] (score 1, diepte 2) Yeah obviously…I worked in kitchens for 20 years. I’m just saying I wouldn’t let a disability automatically disqualify you from anything at face value. (I’m saying this as someone with disabilities that has been discredited a lot)
[o90f1l1] (score 1, diepte 3) And realistically, how would a kitchen even overcome OPs disability? Empty platitudes are nice, but they don’t provide any actual practical value.
[o90ch4i] (score 1, diepte 0) I don’t want to sound insensitive, but do you not have hands or arms?

Genuinely curious so I can give a legit reason if this is a legit question
[o90d2of] (score 1, diepte 1 OP) I lost my arms three years ago, I do have prosthetics or as I still call them arms but they are sometimes hard to use.
[o90ck7f] (score 1, diepte 0) I can't see why it wouldn't be allowed, it's completely 'armless.
[o9avyyq] (score 1, diepte 0) I would hope not.  Iirc there’s nothing specific in there but an ahole inspector could say that your method contaminates food bc your feet touch the floor and you’re not wearing gloves.  Theres a bare hand policy already.  Finding appropriate gloves a problem?  Idk.  

My step uncle was armless and became an artist, he drew with his feet better than I can with my hands and I’m pretty good.
[o8zri39] (score 0, diepte 1) 🦶
[o8zyjg7] (score 0, diepte 1 OP) I see, for maintaining sanitation standards a moveable chair will probably be all I need so I don't have to walk around. Another concern I had the entire time is dexterity, is it possible to cook without doing things that requires precise control?
[o90c73j] (score 0, diepte 3 OP) If microwave skills count, I can cook very simple things with my prosthetics but it still takes a long time. For a chef level I would definitely have to learn through the process.
[o909yj9] (score 0, diepte 2) See, I think the chair would be the biggest issue. That's a safety risk for you and others.
[o90c203] (score 0, diepte 1) Possibly a personal chef, and all jokes aside someone with a fetish... That could be some big money lol
[o90456l] (score 0, diepte 0) There was a woman who won Masterchef who was blind, so I believe anything is possible after seeing her!
[o901eoe] (score -2, diepte 2) I saw a video of a women with no arms and she cooked with her feet only her setup was cool abd she cooked good
[o8zuww3] (score -6, diepte 0) This must be the foot fetish thing I keep hearing about

=== THREAD 156w6mx ===
SUBREDDIT: r/Serverlife
DATUM: 2023-07-22  SCORE: 13  REACTIES: 31
TITEL: how to relieve plantar fasciitis if on feet everyday?
POST (source_id=post):
most of the recommendations i have been getting are to rest my legs/feet but i work 4 days in a row this week. the pain is not super intense but like a dull ache when standing and makes me severely nauseous. thank you for reading and send any advice if possible! <3

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jt1rbdl] (score 10, diepte 0) I also suffer from p.f.  i found a combo of better shoes plus an insole made for p.f. has helped tremendously. I walk 2 miles daily & can & often am on my feet all day with no or only very minor discomfort
[jt21ysi] (score 3, diepte 2) Not the original commenter, but I have heard Hoka is the way to go. Definitely take pf seriously, it can get really bad. My ex was in a boot for over a year on and off because she pushed through the pain.
[jt290vv] (score 3, diepte 3) OP here & I've also heard great things about Hoka
Will probably try them when my current Brooks wear out. They're pricey but if they make my feet happy they're worth it
[jt25nd4] (score 3, diepte 2) Hoka is great, and I’ve been recommended Orthofeet
[jt1t5dn] (score 3, diepte 0) I would get a Solemender foot roller (I have one). Its better than other regular foot rollers out there. You can do it before and after work, it helps. Get some Hoka Bondi SR shoes - shoes do really make a difference. You can also get socks for plantar fasciitis, helps as well. I bought a Shiatsu Foot Massager for after work too and go get foot reflexolgy massages once a week. Hope this helps!
[jt1usc3] (score 3, diepte 1 OP) thank you so much!
[jt1v5bp] (score 3, diepte 0) Make an appointment with a podiatrist.
[jt215sk] (score 3, diepte 2) Btw, you can use a soda can to roll on, I probably wouldn't buy anything special.
[jt2owui] (score 3, diepte 3) I literally used an empty wine bottle and rolled it under my feet for 10 minutes 3 times an evening for a week and it was gone in about 9 days. Try it.
[jt21odh] (score 3, diepte 0) First off- are you wearing proper work shoes? The number of servers I see show up in fucking converse or vans pains me. You want something slip resistant, good structure, wide toe box, and good insoles that mold with the curve of your feet, not just some flat sneakers. And not running shoes either.
[jt1sr69] (score 2, diepte 1 OP) thank you! do have any shoe or insole recs??
[jt28qkd] (score 2, diepte 2) The shoes that work for me are from Brooks. I have ones with almost no arch support. With my flat feet, arch support hurts more than helps. 

I found the insoles on Amazon.  Go to the WalkHero store & search around for their p.f.insoles. They're @$20 & Amazon labels them the #1 best seller
[jt1vhrd] (score 2, diepte 0) Are you sure it's plantar fasciitis?   I wouldn't describe it as dull pain.   I have experienced it as sharp, and in a very specific spot.

If it is, There are stretches for it (use Google) which, knock on wood, have always resolved it for me (along with replacing shoes as necessary.   Shoes can look good but be worn out.
[jt1zcbn] (score 2, diepte 1 OP) i’ve been experiencing it for a few weeks now and it’s now become a dull ache! whenever i stand or first wake up, it does feel as though i am waking through nails on fire. thank you for the advice though i do appreciate it! i’ve been looking into getting new shoes to see if it’ll help me:)
[jt5laco] (score 2, diepte 4) Much better idea than a soda can!
[jt26rq3] (score 2, diepte 1 OP) i’ve got sketchers that are non slip but they might not be working for me
[jt280yq] (score 2, diepte 0) I got plantar fasciitis really bad around August 2017 and didn’t fully get rid of it until around May or June of 2020 because I wasn’t working due to the pandemic

My advice? Find a different job where you aren’t on you feet all day long. If only for a few months to let it heal. I feel really dumb in retrospect making myself miserable for years just cause I was too stubborn to just find a job doing something different and taking a temporary pay cut.
[jt294nm] (score 2, diepte 0) I’m not in the industry anymore but still on my feet working 10-12 hours a day. 

I have a pair of Hoka’s that were recommended to me by a specialty shoe store. Haven’t broken into them yet. They also recommended Sucony (might be misspelled) and I love them. Those are two brands I would look into. Not sure if they have slip resistant ones or not. 

The other thing I would get would be a calf stretcher. Helps stretch the foot out as well. Still use it even after my bout of plantar fasciitis.
[jt2atyg] (score 2, diepte 0) I had it and I got the doctor scholls inserts from Walgreens. I wear them in my work shoes and I felt better after a couple days and it has not come back.
[jt2bkkh] (score 2, diepte 0) I used to roll a tennis ball under my arch in the am & pm. And I had a foot soaker with bubbles for after work.
[jt2dt6e] (score 2, diepte 0) I got one of those cheap foot bath tubs with massager for the end of the night. Helps out a ton with the aches. Also highly recommend some new shoes and/or insoles intended for pf. When it starts to get bad, a half dose of pain killer helps out for the shift.
[jt2nyno] (score 2, diepte 0) I got some Kuru shoes. There expensive anti slip 160$ but they work great for p.f.
[jt2rv5k] (score 2, diepte 0) I just use tennis balls to roll my feet and make sure I have some good shoes with arch support or good inserts.
[jt2tvn8] (score 2, diepte 0) Had similar issues and different shoes and changing my diet helped
[jt2ze8r] (score 2, diepte 0) My podiatrist told me to get some Asics Gel Kayano so I bought an all black one. It's not non slip but fuck it idc it looks like it is
[jt31ka9] (score 2, diepte 0) The only thing that helped me was steroid shots from my podiatrist, but those last like 3 months and only take a few days to fully take effect.
[jt33jv1] (score 2, diepte 0) Search for and try Taping for plantar fasciitis.

https://pubmed.ncbi.nlm.nih.gov/24867905/
[jt382pv] (score 2, diepte 0) I had that for maybe 3 or 4 years and nothing helped. Then randomly went to a footage doctor on walking past on a high street. She recomended Asics Gel Nimbus runners. After a couple months pain wa gone. Highly recommend
[jt3mj0q] (score 2, diepte 0) I wear dansko xp 2.0. They are insanely comfortable. Both for standing and walking.
[jt53ymk] (score 2, diepte 0) My doctor told me to stretch as much as I can. And I have found one particular stretch does wonders for me. Go to some stairs and while holding on to the railing, drop one heel down while pressing your toes to the edge of the stairs. Do that several times for about 15 secs apiece for both feet. It will hurt at first but the ligaments will start getting looser and the pain will go away.
[jt5kwz7] (score 2, diepte 0) A nice pair on insoles and shoes made a world of difference for me. Definitely worth the investment.
[jt6gxbr] (score 1, diepte 0) Dude. I have an MRI of my knees find me a knees, each other and producing particles of both and that was decades ago. Apparently there's no solution. I just got a deal. 
So your advice as well he did, and I will act accordingly.

