# Label-batch batch_0187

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
Schrijf het resultaat naar `batch_0187.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1vzdelp, 184awn2, leatrp, 1d13m32).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1vzdelp ===
SUBREDDIT: r/bartenders
DATUM: 2026-08-26  SCORE: 117  REACTIES: 55
TITEL: I just had to tell a trainee to keep their shoes on
POST (source_id=post):
This past weekend I was training a newbie to hospitality work in general. Not thrilled, but I can deal with that, Ive seen some people come through and turn out to be great after a few months. This time though, this time was way different. It was her final day of training, and was ready to give a mild pass, as in keep them on slow shifts at least to start. It gets to the end of the shift, and they start to complain that their feet hurt, and I basically say, yeah, that will happen while you are getting used to it, a lacrosse ball is helpful. A little while later, she asks if its OK to take her shoes off, WHILE BEHIND THE BAR. It must've been the tone of my voice, because they didnt ask again. A couple days later, I was talking to a coworker who had trained them a couple days before, and she said the same thing happened. I honestly dont know how else to describe it. Flummoxed. Bewildered. Safe to say, I have my doubts about seeing this person again.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p6433ev] (score 84, diepte 0) Had to tell an "experienced" bartender that they couldn't walk around barefoot. They actually tried to defend themselves
[p642xr8] (score 63, diepte 0) The post covid staff is honestly kinda wild as someone who started at 16 as a dishie like 16 years ago. We were hiring someone new and doing trainings and hes great but before him over a month or so like 7 people didnt make rhe cut with the cream of the crop saying "I dont do that" to restocking at the end of the night
[p66e0d6] (score 41, diepte 1) Jesus you couldn't pay me enough to walk around a bar barefoot
[p64c9p7] (score 26, diepte 1) Oh my goodness I just went through this! We had this new guy that was supposed to be very experienced and I’m explaining -yanno- how we do things so everyone stays on the same page. He said “yeah. I’m not doing that.” Like FOUR times. Ffs.
[p64e90d] (score 26, diepte 0) Oh my god finding myself suddenly barefoot behind the bar is a fairly frequent nightmare I have what the fuck
[p641alc] (score 24, diepte 0) That is both disgusting and unsafe in general. How did she get to day 2?!? That's the real question. Pretty privilege or fear of crazy?
[p645upx] (score 23, diepte 3) Mmm somewhat alarming how clueless and cavalier you're being about something that sits dead centre at the triangle of "unprofessional", "unsafe" and "unhygienic" lmfaooo
[p6597s7] (score 22, diepte 3) oh....my god...????

I remember at my last restaurant, during covid in the winter of 2020-2021, some lady took her whole ass BOOTS AAAAND SOCKS OFF and when I told her to keep her fuckin shit on, she tried me with "but there's nObOdY hErE" as if us employees weren't also people......?
[p642bet] (score 20, diepte 1 OP) Im not talking about sitting in the stool in the storage room, im talking about for walking around, behind thr bar, where they saw a wine glass break minutes earlier.
[p64nr9o] (score 19, diepte 2) That there were no customers currently in the bar.
[p64fkmd] (score 17, diepte 1) “You don’t do that? You’re right. You don’t do anything here. There’s the door. Cya”
[p65b8xf] (score 14, diepte 1) Nope. That's considered a hazardous material, at least in my state, and they can't make an employee not certified in handling hazardous waste clean it up
[p642i6z] (score 13, diepte 1 OP) Corporate restaurant where everything takes way too long to do.
[p64irdx] (score 13, diepte 2) Ya know I think this time you could just tell people to read your username and it would be fair
[p654sau] (score 13, diepte 2) Four times? That’s a one timer for me. You don’t get three more
[p654fo0] (score 11, diepte 5) Can you read? This person was not “taking their foot out of their shoe to stretch it”, and even if they were doing it behind a bar, that would still be fucking disgusting!
[p65j8qz] (score 11, diepte 1) I would say that is a manager’s job. Or the night crew, trained in cleaning and paid well to do it.
[p64nbj2] (score 9, diepte 1) what was their defense???
[p64ikzk] (score 9, diepte 0) I was doing a private traveling gig one time for a VIP Billionaire client including travel on the Private Jet and a week on a residence on a private island. I was obviously dressed in fresh pressed chef's coat, pants, proper shoes. Then the woman I hired as my sous shows up at the plane wearing fu\*cking flip flops, tye die T and some kind of quilted hippie jacket. I was like WTF? Ended up paying an air service catering chef like $200 to buy her shoes and uniform jacket off her before the client showed up.
[p66kp2g] (score 8, diepte 1) whoever got fired for giving a guest FOOD FROM THE TRASH absolutely deserved being fired, btw.

something about how common sense ain't so common or what have you
[p64qbwy] (score 8, diepte 0) I had a seasoned bartender take his shirt off after close and pack down the bar topless. Mind you, this was at 11pm, the restaurant is located in the city centre and the only thing separating the bar and the street were giant glass panels. It was warm (25C/77F) but not that hot. Remaining staff on shift were struggling to process what happened.
[p658oy4] (score 7, diepte 5) The quotes are to imply the three titled points on the triangle as I can't just draw it for you on a napkin lol.... figure of speech. I'd give you the benefit of the doubt, but you're still arguing that taking your shoe off at work isn't a crime, despite multiple people pointing out to you that that's not what the post is about lol. So I suspect you're just a moron :(
[p66kzxh] (score 7, diepte 2) and before you say something stupid like "what if they didn't have food service experience" or, regardless of that, "people make mistakes" or remotely implying it's not that bad if it hadn't been smushed down in the bin and so on...

use your fucking brain
[p68bmll] (score 7, diepte 2) Because service was expected to begin on the flight. I dress somewhat more casually sometimes with long-term clients but this one was a brand-new referral.
[p68617i] (score 5, diepte 3) I definitely let my boss know but it’s not up to me. He was gone like a month later.
[p6ab31q] (score 5, diepte 0) I used to work at a bar with a volleyball court and I had to constantly tell customers to put their shoes on and their cigarettes out when they came inside to order drinks… but a coworker doing it is next level nonsense lol
[p65afxa] (score 4, diepte 1) Absolutely not during a training shift??? That’s insane lmao
[p65hasj] (score 4, diepte 2) No I do get gigs like this occasionally. I'm in San Francisco we have the largest concentration of Billionaires in the world.
[p67svox] (score 4, diepte 4) My guy, "we are doing a private client and flying on his jet to the island" not communicate "be fucking professional" to you?
[p68b3h4] (score 4, diepte 3) No I didn't think I would have to. This lady I had known for 10 years. She was 45 years old and a fellow professional I had worked with at French Laundry and Bottega. But I learned not to make assumptions.
[p69dbno] (score 4, diepte 0) Hospitality training really does come with some unexpected challenges
[p67hxj0] (score 3, diepte 2) Right!!
[p68dbje] (score 3, diepte 3) I mean, it's very likely just some missed communication. This person likely thought they were catching a comfortable flight to their destination, where they would settle in and be able to get cleaned up and dressed for service.
[p6b6n5q] (score 2, diepte 5) my "sorry to come at you so hard" was obviously not enough on my part to indicate that my rant was not meant to be a personal attack, but rather a general grievance inspired by the thread so far. you're right, it's not that deep, and I could have been a lot clearer that my dramatic overreaction wasn't intended to be a character assassination accusing you of otherworldly stupidity lmao - sorry!!!!
[p67o5wd] (score 2, diepte 3) And you don’t communicate to the people working under you are supposed to wear?
[p64yv77] (score 2, diepte 0) Well, let me ask you this; as a bartender, what would you do if your manager came to you midshift and told you to go clean the human feces on the floor of the restroom?  Do you do it or not?
[p6c4tmx] (score 1, diepte 7) I just gotta tack on here that taking a shoe off mid service behind the bar is fucking wild and unfathomable
[p6c3893] (score 1, diepte 7) well at this point, we're just splitting hairs. I was absolutely feeling a type of way (and certainly expressing it) but I'd argue it wasn't over "nothing," because there's a lot to be frustrated about re: people these days. 

either way, I owned up to my possibly insulting you and apologized, you don't need to accept any apologies, but you also don't need to keep going like there's a prize at the end of this conversation. coulda just been like, "lol" or not replied at all but it seems you want the attention for some reason or another. 

hope you're doing well! literally no snark happening here! genuinely no reason on your end to keep being like that! it's all okay!
[p67k84g] (score 1, diepte 1) Why tf would a chef travel in their work uniform? That's weird yo
[p68aehn] (score 0, diepte 6) I realize. I'm the one who said taking your foot out and stretching it isn't a big deal. 

It's a silly question to ask, but it's not that dramatic.
[p689bk9] (score 0, diepte 6) That's also not what a figure of speech is.
[p6cdle7] (score 0, diepte 8) You need a better imagination. Lol
[p6lblag] (score 0, diepte 7) It is, you pedantic weenie
[p69v073] (score 0, diepte 3) what do you think a subreddit dedicated to a particular line of work is for? how much bar experience do you actually have? you do know that venting about the job is like... a fully normal and not remotely insane thing to do, right? if making a "whole post" about a question is insane, then so is posting a photo of yourself on your Instagram. imagine someone commenting on your selfie or food pic or pet photo with "making a whole post about (insert regular life stuff here) is insane." like, do you know that this is social media? 

sorry to come at you so hard, but I see this sort of thing happen in all the service industry subs every time there's a disagreement. do you think people who work, like, data entry 9-5 jobs go on THEIR subs and NOT vent or whine about the minutae of their workplace? 

what about r/gardening? would it be insane to make a whole post about one tomato? would it also be insane to post on r/makeup to share a brief story of how someone asked you what eyeliner you wear? is it insane to go on r/dogs and post "someone asked me if my German shepherd was a husky today, lol eye roll" ????
[p6cdikl] (score 0, diepte 8) Take a breather.
[p689tk5] (score -1, diepte 2) It's really not that deep. Making a whole post about a question is insane.
[p6aadza] (score -1, diepte 4) You alright? It's not that deep.
[p6bpq35] (score -1, diepte 6) I didn't take it personally
[p68aklc] (score -1, diepte 3) It's your chance to teach.
[p655380] (score -5, diepte 1) Uh huh. Sure ya were. What color is the sky in your world? It’s mostly blue or grey here
[p643cgg] (score -11, diepte 0) As the trainer reddits.. Lol
[p64kpfl] (score -15, diepte 4) Taking your foot out of your shoe to simply stretch it for a second isn't any of those things. 

Also why are you using quotes? No one said those things.
[p643kzy] (score -25, diepte 2) I would tell them that and move on. You're stressing over something mild.
[p641ae6] (score -34, diepte 0) Okay? That doesn't even strike me as all that odd. They didn't know if it was allowed or not and asked. I know new people who have gotten fired because they got a box of food back out of the trash and have it to the guest that forgot it. 

Taking your shoes off and stretching your foot a bit is relatively mild if offensive at all.

=== THREAD 184awn2 ===
SUBREDDIT: r/Target
DATUM: 2023-11-26  SCORE: 48  REACTIES: 55
TITEL: tips for avoiding foot pain?
POST (source_id=post):
I just started my job at target in the fulfillment department, going from 100 steps a day to 15,000 steps a day is killing me lol my feet hurt so bad at the end of each 8 hour shift. What have you guys done to help foot pain?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kauft1f] (score 42, diepte 0) Depends what shoes you wear. I remember my first week I decided to wear vans and it was HORRIBLE. There is no cushioning or any kind of support for walking and climbing everywhere. I suggest wearing the big thick white socks and wearing some comfortable shoes like some adidas ultra boost. You could also buy a sole insert for your shoes. You'll eventually get used to walking around a lot also.
[kau91y5] (score 36, diepte 0) You can't avoid it, you just make it hurt less and get used to it. 
My tips, running shoes, under armor is good for me. 
Lose weight if you are on the heavier side. That will effect it the most. 
Take your breaks. That fifteen off if your feet can help you continue the rest of the day.
[kauajm9] (score 21, diepte 0) Welcome to the fulfillment team! Please invest in a quality pair of shoes. I've heard good things about compression socks, too. And your body will adjust. I think it was about a month before my feet and knees finally accepted this new norm. Best wishes and big hugs to you!
[kausxmb] (score 20, diepte 0) I just started a month ago and had the same issue, but now my feet are adjusted. Here’s what I did that really helped: 
1. Make sure you have a good shoes, if you can have multiple. It’s better to switch them out then just to wear one imo
2. Hot Epsom salt feet soaks for 15 minutes every night, good lord these were saving my life!
3. Foot massage, I did it my self, but it helped a lot with easing the pain and what not
4. Foot stretches are good too, I have a YouTuber who has a 5 minute video for yoga for feet and honestly it did help a bit. (Name: Yoga with Bird) other stretches help too, like standing on your toes
5. Pain meds for the days it’s bad 
Will this solve things over night? No. But will it help you get through each shift a little bit better? Yes. It’ll be exhausting to do every night but so worth it
[kau8s8v] (score 16, diepte 0) Your body will adapt after a while, even though it sucks. (about a month is average). 

Get a good pair of sturdy, comfortable shoes with the right type of arch support for your feet. 

With that average of 15k steps, you're looking at 6-7 miles of wear a day going on them; replace your shoes at 500 miles, which is basically gonna be every 90 days at that rate. 

Wearing old worn-out shoes can be real, real bad for your feet.
[kau6m87] (score 14, diepte 0) I still have foot pain but I did get a pair of good compression socks and it’s helped a ton.
[kav9155] (score 8, diepte 1) I can confirm weight loss helps if you are heavier! I have recently lost 80 pounds, and it takes a *lot* longer for the foot/knee pain to kick in than it used to.
[kauccva] (score 6, diepte 0) Hokas Bondi running shoe. Expensive, but game changing. When you look down at them, you see all of the lateral support coming off of the shoe. 

Another person said getting shoes that match your feet. For me, that's shoes that come in wide, and that fit flat feet. My feet are like spatchulas (sp?).

I am 62 and rather overweight. I average 11,000 - 14,000 steps a work day. I also get down on my knees a lot to reach back onto lower deep shelves.

Another person said to replace the shoes at 90 day intervals. I don't have that kind of money, dude!

Target really should carry about 5-6 brands of shoes (including Hokas) and sell them to us at cost.
[kavlc3d] (score 6, diepte 2) I did it once and my knees were killing me from no support. I can walk around in vans when I'm off work but when it comes to work I have to wear some kind of athletic or running shoes
[kauhxmp] (score 6, diepte 0) Buy some very comfortable shoes don’t waste time caring how they look get good socks and get a healthy amount of sleep for recovery
[kauo2r7] (score 6, diepte 0) I know everyone said shoes and that’s the best thing you can do. I actually injured my foot last year and got plantar fasciitis which is super painful and you can’t walk until it heals. After that I bought Cloves, they are made for nurses and doctors because there on their feet all day and it has made a world of difference. I ended up buying a couple of pairs and switch them out every few days in rotation. Hope this helps and good luck
[kauaswi] (score 5, diepte 0) Good shoes (Brooks), Aspercreme, lots of NSAIDs and Tylenol. And a wrist support thing for your dominant hand so you don’t get tendinitis.
[kav8hse] (score 5, diepte 1) LOL I’m currently lying on my couch with my feet up because I wore knockoff Vans to work today 😆  you are soooooo right! 

Ugh, why must Vans be so cute?! Great for fashion, terrible for working.
[kaupmkx] (score 5, diepte 0) Invest in some good shoes and elevate your feet for 30 minutes as soon as you get home. Your body will get used to it but it will take about a month to get there.
[kaubdvc] (score 4, diepte 0) Your body will adapt I have hokas which are really good shoes. They probably won't help 100% but after getting really good she isn't working for a week or two. Hopefully it won't be an issue anymore.
[kav7rub] (score 4, diepte 0) I’ve got 10+ years on-and-off experience in this field, my fellow Wearer of Red 😎 I gotchu! 

1. If you’re able to prop your feet while on break, do it. (Just don’t hog the last chair in the break room to do it— that is rude.) This will redirect the blood flow away from your soles, which is a large part of what is making them hurt so much. 

2. Little yoga trick I learned: after work, lie down on the floor with a chair or stool in front of you, prop your legs and calves on it, and stay there with your legs up for at least 5 minutes. It works *wonders,* let me tell you. 

3. Freeze a plastic bottle of water at home. When you get off work, take out the bottle and sit down. Take off your shoes and roll the frozen bottle with the bottoms of your feet. (I strongly suggest keeping your socks on, unless freezing your skin sounds like a party to you 😂) 

4. You can also do #3 with a small solid ball— I have a baseball I use for this. I know a guy who uses a golf ball, but I personally think that is too painful so I just stick to the baseball. I don’t recommend tennis balls because they usually aren’t solid enough. 

5. If you haven’t already, invest in some good insoles to put in your shoes. I notice a *huge* difference on the days I do not wear them v. when I do. 

6. Wear compression socks. I can’t personally handle this because I have sensory issues (autistic lol), but I’ve been told it helps while on-the-job. 

These things collectively will help you feel better, and can even make your next shift less painful if you are consistent with it. 

Also worth mentioning: it never gets “easier” per se, but you get stronger.
[kauf32p] (score 3, diepte 0) I went to a local running store and had them do foot scans (usually free) so I could get insoles that helped tremendously and they also gave shoe recommendations based on the shape of my foot/arch information and I walked out with insoles and a great pair of shoes that I wore almost daily 😂
[kaugg6c] (score 3, diepte 0) Hot Epsom salt foot bath after work every day and massage with a tennis ball. And good shoes or Dr Scholl's style insole
[kaunpre] (score 3, diepte 0) Memory foam shoe inserts also do wonders. I have them and I hardly ever get home from work with sore feet anymore
[kav3xfv] (score 3, diepte 0) Compressing socks, arch support insoles good shoes or both. I've been wearing Skechers for years with good results.
[kav92yt] (score 3, diepte 0) Alongside good shoes (I personally wear hiking shoes, they’re more durable, especially if you risk getting your toes run over by carts), taking time to adjust to the new activity level, and taking meds to reduce inflammation after work, I’ve a few more tips. 

Stay hydrated! Working so much is gonna wear you down more. And being hydrated helps your muscles and joints recover from strain better. I don’t drink nearly as much water as I should, especially when busy working, but staying hydrated will help you maintain energy while you work. 

Also, eat as well as you can. I’ve worked a few jobs that require a lot of manual labor, and it’s always helped me to make sure I’ve had enough food. If you’re low on any vitamins, it can make you more exhausted, or can make pain from strains worse and take longer to recover. 

Lastly, try to get into a good habit of stretching. I still struggle to form a habit for it, but it helps release pressure, strengthen joints, and reduce risk of injury.
[kaudjkn] (score 2, diepte 0) Invest in good shoes for walking or running, and wear compression/cushioned socks. I buy a branded shoe for this- it's worth the money. And get replace the flat inner shoe sole with a new one for walking/work soles, the gel ones are a dream.

A coworker swears by foot soaks, I swear by ibuprofen.

But yeah, it's going to take a couple for your feet to get acclimated.
[kauodwu] (score 2, diepte 0) thick socks helped more than any shoe i tried, i just wear whatever shoes i want now.
[kaux0ol] (score 2, diepte 0) Hokas are amazing. Expensive, but well worth it.
[kavf5ep] (score 2, diepte 0) Better shoes (like hokas or Brooks) and inserts! I have a special insert for my arch, because my sunken arch was giving me message foot and joint pain
[kavif6c] (score 2, diepte 0) I promoted myself to member a while back but when I still worked retail I would swear by the sketchers air cooled memory foam. They may not have been the coolest but they helped a lot.
[kavnxds] (score 2, diepte 0) Having worked in retail for so long, most important thing I can say is definitely good arch supporting shoes or insoles and weird as it sounds stretch your feet, or get a roller for your arches, and just stretch in general!
[kavov5q] (score 2, diepte 0) my hokas are my lifesavers!!! the first few weeks of working at target, i would go home and my feet would feel terrible. over time, your body will def get used to it, i promise!
[kauczsi] (score 1, diepte 0) I got some new balance running shoes and they are HEAVEN on my feet!
[kawxipg] (score 1, diepte 1) i did this too!! i got insoles to put in shoes i already had & my feet don’t start hurting until like 5-6 hrs until my shifts now. they were like $75 but worth it
[kaujfke] (score 1, diepte 0) I had a lot of foot pain too, until I bought a pair of Merrell hiking boots. That plus a good pair of Dr. Scholl’s work insoles got rid of all pain for me.
[kauywsf] (score 1, diepte 0) For me:

Hokas, custom insoles, compression socks, a ton of motrin, a frozen spoon,  and a ton of tears. 

I went from a sedentary office position to walking 20k ish steps.  Id literally make it 6 hours and spend the last 3 hours of work nearly in tears. 

Took about a month to get used to.  
Good luck!
[kav1xl8] (score 1, diepte 0) As just about every other comment has mentioned, good shoes that fit properly. Also understand that they will not last forever, and the exterior appearance is no indication of that, your feet will tell you when. Yes it be on investment regularly replacing shoes, I was doing so somewhere between 6 months to a year depending upon specific shoe models, but I wasn't doing hokkas or like either (and yes I butchered the spelling there).
Bottom line invest in what your feet need, it's worth it, pain isn't.
[kav4tbh] (score 1, diepte 0) I wear hiking boots.
[kave9vp] (score 1, diepte 0) Work insoles the dr sholls ones work great for me
[kavsm9n] (score 1, diepte 0) I wear brooks. Sometimes I wear vans because I really like the looo of them, but I truly feel no pain leaving a 10 hour shift after wearing these shoes. The shoe I wear most is the Brooks Ghost 15.
[kavv4cq] (score 1, diepte 0) I went to Red Wings and got some shoes and insoles! I messed around with different insoles and advice for a bit, but I found that just biting the bullet and buying a nice pair of work shoes is the only thing that helped. Also, epsom salt baths every week or so. All the best!
[kaw1452] (score 1, diepte 0) It depends on your body. For a lot of people shoes like adidas ultra boosts or NB fresh foams help a lot with all that cushion. For me the extreme cushion and lack of arch support during long shifts actually hurts my knees and back. Once broken in a wedge sole boot with a leather insole really helped my body and now I have a pair with lots of arch support and when I wear them I feel MUCH better
[kaw68oi] (score 1, diepte 0) Asics Gel Nibus 25, get a pair. They feel better then Adidas Ultra boost, Nike React, and New Balance Fresh Foam X. They absolutely feel like walking on marshmallows, but in a good way.
[kawlgkj] (score 1, diepte 0) Inbound member here. I average 20-22k steps a day. Highly recommend adidas or hoka running shoes. The adidas with Michelin tire bottoms are even better.
[kawnlh6] (score 1, diepte 0) It gets some time to get used to it.  I remember on my first week of working at Target, I was like crying - my hip was killing me, and my feet were killing me. Bought a new pair of shoes - Nike Air Max, made a big difference but I had to take 800 mg of ibuprofen for my hip.  I found out that I have arthritis but when I walk around, it goes away.  I'm in my 7th month and my feet are fine but my hip. jeez, darn arthritis.
[kawwoo9] (score 1, diepte 0) I got work crocs and it saved my feet and knees from horrible pain.   Crocs are the best.   These aren’t the summer ones.
[kawydh2] (score 1, diepte 0) Really good shoes. Good shock absorbing insole and outsole. Removable washable insole if possible.  But no matter what don't expect it to last more than 3 to 4 months. Just do a search for running shoe.
[kax7omx] (score 1, diepte 0) Make sure you have some really good shoes. I have some ASICS. Also make sure you have some good shoe insoles. It’s also important to make sure your shoes are well broken in. My feet were killing me for like 2 weeks breaking in a new pair of shoes I had gotten, but after that they were fine. Epsom salt soaks help, too. Elevate feet after work as well to help reduce inflammation.
[kax8tzv] (score 1, diepte 0) Get Hokas and look In stretches for feet
[kaxhqru] (score 1, diepte 0) I went and got fitted for new shoes at a shoe store, told them how much I’d be walking, what I’d be doing, and they picked out a perfect shoe.
[kaxhueo] (score 1, diepte 0) even dollar store insoles will help
[kaxk5yd] (score 1, diepte 0) My feet and legs stopped hurting after the first month or two. Just took time for my muscles to get used to it. I was pretty sedentary before. A nice warm bath when I got home helped.
[kaxm5i0] (score 1, diepte 0) Find a supportive shoe. I've been in retail and Customer service for close to 20 years clocking at least 20-30k steps a day.  Flat shoes will kill you.  Crocs (if you can get away with it ) are a dream.  I wear new balance usually and made the mistake on a different flat shoe.  The tendon in my ankle feels like it's tearing. 

Do foot stretches daily.  They help a lot.
[kaxq6b5] (score 1, diepte 0) I take Aleve
[kaybbo6] (score 1, diepte 0) Take it from me; don't ignore chronic foot pain if you're working at Target.  Get to a specialist and make sure you don't have torn muscles or other injuries.  If it happened because  of Target, hold them accountable.

The longer you wait, the less likely the store is to be held accountable for any injuries.  My store refused to aknowledge that my foot related injury could've possibly happened under their roof.  Refused to give reasonable accomodations or follow doctor orders pre and post surgery as well. I will walk with a cane the rest of my life and I wish I knew my rights beforehand.
[kaz0at6] (score 1, diepte 0) There are two reasons why your feet could hurt. 

First one is just plain overuse because you’re not used to that amount of steps in that short period of time, so get good shoes and give it some time and your body will adjust. 
Secondly, you have to work on your posterior chain. People think their feet hurt because they’re on their feet too much when usually the issue is a muscle group farther up the chain. To give you an example, I had shoulder pain for a year and a half that was caused by a weak right glute,  so the moment that I started doing glute exercises my shoulder pain went away, you have to remember your entire body is connected. My point is that a weak back may cause your calves to be overwhelmed thus causing foot pain.
[kazmfwc] (score 1, diepte 0) Take glucosamine and buy a foot “thing”   See photo. I roll my arches in the morning and after a shift.

https://preview.redd.it/vtls4i231x2c1.png?width=2422&format=png&auto=webp&s=a2322c19cef367e468b2351a6b8d41eea3fab2b9

Helps with inflammation.
[kazv861] (score 1, diepte 0) hiking boots
[kb07c4k] (score 1, diepte 0) pop 3/4 tyanol and walk it off.. maybe new shoes?
[kbffv0k] (score 1, diepte 1) This post was automatically removed because your account is less than 1 day old. 

Don't panic though! If you have read our FAQ below as well our subreddit's rules, you may message our moderators about getting your comment restored.

In the meantime, check out our FAQ for Future/Potential Employees [here](https://www.reddit.com/r/Target/wiki/futureemployeefaq) and our FAQ for Current Team Members [here](https://www.reddit.com/r/Target/wiki/futureemployeefaq).    


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Target) if you have any questions or concerns.*

=== THREAD leatrp ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-02-07  SCORE: 225  REACTIES: 55
TITEL: When you realize there's people that make twice as much you do selling feet and butthole pics on OnlyFans while losing a piece of yourself every shift.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gmbxp87] (score 36, diepte 0) As a ugly man I don't know how it feels to be wanted but I can safely say I can hit pack rate and resist VTO so I got that going for me.
[gmb78sn] (score 32, diepte 0) Meh, I'd prefer to keep my dignity

EDIT: of course, that's assuming anyone would actually pay to see my nasty ass feet
[gmb9943] (score 30, diepte 0) So dramatic. 

I think someone doing porn loses a lot more than I do.
[gmbtf3j] (score 19, diepte 3) On the other side though, there are tons of people that live in third world countries that work just as hard as we do but can barely afford basic necessities like water/food, let alone a place to live
[gmc2yae] (score 18, diepte 0) Nothing stopping you from getting into sex work lmao.
[gmbqe46] (score 17, diepte 0) You mean kids on YouTube making more than you
[gmb8ifb] (score 16, diepte 2) There are people who do even less making more money than you and I could ever imagine. It's just the way the world is.
[gmbocos] (score 16, diepte 0) Change your perspective. For starters: *If your friend had better options do you think they would still be doing it?*

One of the reasons why I enjoy working at my fulfillment center is being able to interact and connect with my colleagues. Everyone has their own case on why they are working there. And why they have been at it N years.

But after asking many colleagues the same two questions. *How long have you been working here? How do you like it?* I noticed that their responses share the similar structure of starting off with the negatives and gradually transition into the positives. It's tell-taleing and an honest reminder that there are positives to your job and frankly–to any job. Here are some of mine that you may relate to:

* I look at myself in the mirror and I've noticed an increase in muscle mass
* I get to interact and have meaningful conversation with hard working people who are nearly twice my age. They share their wisdom and solid life advice
* I have excellent health, dental and vision insurance at a great rate–did you know BCBS standard plan gives you 18 visits to an acupuncturist? Great for your back. I go once every 2 weeks.
* I have taught many young adults the rudimentary understandings of a 401k, Roth IRA, and dollar cost averaging the market. It makes me feel good knowing I can help someone young invest into their future at a younger age
* I saved money on a expensive gift purchase for a family member with my Amazon discounts
* I get 3 days off and if the option is available I can pick up extra work and receive a pay and a half
* If I'm still here after a year I can enroll myself into a super expensive coding bootcamp and not worry about the tuition cost
* I can operate my side business without having to feel like it's one big giant risk
* Again, the health, dental, and vision insurance!
* I can take a free covid test while I'm on the clock and I do it all the time. I give the free mask out to my neighbors and family members
* I got bumped up to take the vaccine because I'm an essential worker according to the hospital that provided the shot
* 4% match on 401k. Yes I know its vested. Even though I most likely will not be with Amazon in 3-4 years, I still contribute because its free money if I end up here long-term
* My parents use the reflector vests when they go out for walks at night
* I spend less money because I work
* Can work overtime and use that OT money to contribute to my personal investment portfolio
* The list goes on. I like this job. It keeps me busy and it's a stepping stone to something better.

Change your perspective!
[gmbc8h6] (score 15, diepte 1) Someone who went to Highschool with me, after graduating, was dating a guy for 2 years and then he proposed to her. Some time after, someone else sent a bunch of links to him that were every porn video she did before they started dating (I got sent them too, and only looked at one out of curiosity.. there were at least 12). He called off the wedding and they broke up.

&#x200B;

Putting myself in her shoes, the pure agony I'd feel after that would be unmeasurable. No amount of money would make me FoF (at least as a female).
[gmbwqan] (score 14, diepte 0) I mean...they don’t get benefits like we do, or the consistent pay.

Let’s be honest. An OF poster is not going to automatically make $10k for showing asshole, ass, tits, pussy or their face. Only a few make that amount, and the rest make nowhere near as much monthly.
[gmdyb74] (score 12, diepte 1 OP) Post it in chime
[gmb7p0s] (score 10, diepte 1 OP) Nothing wrong with that. 

I just feel like life is unfair at times. Here I am working these long hours while going to school for my BA and here is my friend making twice what I'm making staying at home all day.
[gmbushb] (score 10, diepte 4) Very true. I make more money at Amazon than a lot of people in my home country do, even some those who hold college degrees
[gmda67j] (score 8, diepte 3) *bonk* Horny jail you go
[gmevibc] (score 6, diepte 1) It depends on your long term plans. They can't run for office. We can't run without ibuprofen.
[gme410x] (score 6, diepte 3 OP) Yeah that's crazy. Hope his parents don't spend it all.
[gmd15k4] (score 5, diepte 1) How nasty are we talking 👀
[gmbrpyq] (score 5, diepte 1 OP) Didn't that change with the new rules?
[gmevby3] (score 5, diepte 2) ...and now I’ve been promoted to customer.
[gmc0gpi] (score 4, diepte 2) Life is unfair if you think life is unfair. For me, life is challenging–similar to the work at an Amazon FC. It's challenging to be standing, moving, and operating the way we do, but you persist and get through it.

In the end, the ball is in your court. Every option you take in life is a bet. Your more likely to take a bad bet, but the best way to improve your odds is to choose the option that gives you the most options. In my opinion, Amazon gives you many options and that is clear as day if you do the due diligence.
[gmhef8k] (score 4, diepte 2) Tbh she did that to herself. She should’ve told him her old profession from the rip (I’m assuming she stopped filming). Some guys wouldn’t care at all, others would do what he did and break it off. However, hiding something like that is just a poor decision that’s bound to backfire sooner or later, whether it be immediately or 10 years down the line. The more time passes before the significant other finds out, the worse the reaction will be. It just opens that Pandora’s box of “you’ve been hiding this from me what else have you been hiding?”.
[gme9r0t] (score 4, diepte 1) 💎🙌🏽
[gmd34a5] (score 3, diepte 3) Dang. A man and you work at amazon . Must be pretty filthy. Hmu when you got the premium snapchat /s as fuck
[gmdvktt] (score 3, diepte 5) You don't like your own feet? Or are they just some nasty ass things
[gmbnx8r] (score 3, diepte 0) I prefer to have self respect
[gmedaqq] (score 3, diepte 2) It's only misogynistic when you refer only to the women in sex work and not the men.
[gmdafes] (score 3, diepte 2) Have you seen how much that Ryan kid makes?!?
[gmduxef] (score 3, diepte 0) But nobody wants to pay me $30/hr to see my hairy butthole though  :(
[gmb9bfl] (score 2, diepte 3 OP) Yeah you're 100% correct on that one.
[gmd2uek] (score 2, diepte 2) They're men's feet.
[gmhehdz] (score 2, diepte 2) I mean that's not surprising though. Most men don't want to marry women whose occupation is having sex with multiple men. As a woman you take that risk entering that line of work.
[gmdy5ef] (score 2, diepte 1) The only problem with that is there are jobs within the fulfilment centre where you don’t get to interact with other people, 6months Iv been doing pick now, 40 hours a week standing on your own is not fun, and that’s coming from someone who would call themselves an introvert
[gmgemep] (score 2, diepte 1) Exactly. Let's see how these OF folks are doing 20-30 years from now when they're old and can no longer get by on their looks and struggle to find decent work due to not developing employable skills during their youth or can't get past that employer background check.
[gmdwbag] (score 2, diepte 0) The worst thing about it is they actually think it’s hard work, I used to work in a busy strip club/nightclub for minimum wage, the strippers were making 500-1000 a night average, and they thought they worked harder than us and deserved it, most of them only did a 4-5hour shift
[gmfb3cj] (score 2, diepte 0) That bubble is gonna pop eventually
[gqp5ool] (score 2, diepte 0) I’m strongly considering it lately. No face just feet, maybe some nudes. Would anyone here be interested?
[gmcd9hj] (score 1, diepte 2) Who's your friend?
[gmg7noe] (score 1, diepte 6) My feet are nasty af from working at amazon lol
[gmhawju] (score 1, diepte 6) i hate all feet
[gmh91xy] (score 1, diepte 2) Ive met a few employees that transferred to shipdock from pick. You can transfer in and out between different departments, why not give it a try?
[gmhdevr] (score 1, diepte 3) I applied for a transfer to a different site closer to where I live so was waiting for that first, although that was over a month ago
[gmhl28i] (score 1, diepte 4) I would write an email to HR expressing that you are more than ready to move into a \*new department\*. Include in the email that you have put in a transfer over a month ago and you have been patiently waiting for a follow up. You can also consider mentioning that you believe you have outgrown your current role as a picker and would like to understand how \*role at new department\* works by taking up a position in \*new department\*. If I were you, I would send out a friendly email reminder to HR every week until they reply back to me with a final date and start date at new department.

HR's sole job is to be the voice of the employees. Yes they have a lot of people to take care of, but the more you show presence in their inbox and work day– then it is likely you'll receive the help you need. If HR tells you to look through job finder to find available job opportunities–you have to tell them that job finder is not working out in your favor but you know that you are qualified because of reason a, b, and c. In the corporate world, your only friend may be HR. Let them figure out the nuances for you.
[gmi3z49] (score 1, diepte 5) Thanks for the advice, I always thought it was your managers job to move you to a different department? I always ask if there’s any cross training available and they always said after peaks over, well it’s been over a while now
[gmjfrj9] (score 1, diepte 6) If you’re an obedient worker then a manager would want to keep you doing whatever you are doing for as long as possible. If you’re performance is lacking then a manager would want to move you. They would write you up and submit it to HR. The manager’s sole responsibility is to manage the people that work under them. Your manager probably does not care if you want to leave or not. That’s up to you to decide and you need to request it through HR. The manager is only useful when you need someone to vouch for your good performance and when you need to learn something about the job. It’s considered professional to let your manager know that you have been trying to transfer out. Keep them in the loop but it’s not necessary for them to get involved.
[gmjb7b0] (score 1, diepte 2) Uh oh, I upset the simps because I called them out. Oops.
[gmd0v6g] (score 1, diepte 0) Invest in ADA Cardano. Let your money work for you. I've got a 25% return in the last 24hr
[gmebdt7] (score 1, diepte 2) YESS. When ADA hits 10$ we buying Amazon
[gmd0yvh] (score 1, diepte 0) r/SatoshiStreetBets
[gmdc3on] (score 1, diepte 0) OK, people need to stop disrespecting sex work. It’s only looked down upon, mainly out of misogyny and conservative close-mindedness. Yes, porn is female dominated because males are usually the main consumers. If it were the reverse, we’d probably have porn awards as big as the golden globes.

Secondly, yes, change your perspective. There are kids who make more than we make in a year just *playing with toys*. I’m an actor — I studied theater and screenplays left and right and graduated before the guy who is prominent in multiple Marvel movies and he didn’t even want to be an actor.

Life is unfair or life is challenging — however you call it. Not everyone is dealt a winning hand in life but if you can’t play the game with the cards you’re dealt, then you will surely. Always. Lose
[gmg7v9l] (score 1, diepte 0) Hey atleast we make sure their butt plugs and vibrators get to them on time as.... Amazonians
[gmh70s8] (score 1, diepte 0) Nothings stopping you from being a sex worker....
[gmd3cja] (score 0, diepte 4) Men's feet are gross bruh. Like I'm grossed out by my own feet.
[gmbh57a] (score 0, diepte 1) Long term they have no future; long term, I have nothing but future.
[gmj9z1t] (score 0, diepte 1) You mean you're too ugly and no one would pay you lol
[gmc1oik] (score -2, diepte 0) Well for one i'd prefer my dignity intact and not to have a bunch of creepy megavirgin neckbeard fanboys simping out for me and stalking me in the vain attempt at trying to get with me, so fuckit. This might be painful, but at least I'm not getting stalked.

=== THREAD 1d13m32 ===
SUBREDDIT: r/Construction
DATUM: 2024-05-26  SCORE: 0  REACTIES: 55
TITEL: When measuring, do you use decimal feet, feet and inches, just inches, or what?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l5r85hw] (score 38, diepte 0) i measure in cunt hairs
[l5r8kje] (score 18, diepte 0) Excavator, what the fuck even is an inch?
[l5racug] (score 7, diepte 1) Just 2 red cunt hairs off
[l5r9jge] (score 7, diepte 0) Millimeters
[l5raadm] (score 7, diepte 0) If you’re calling cuts it’s always in inches and fractions.
[l5rc4w4] (score 6, diepte 1) I do road ex with excavators and will paint a 1/8 " cut and our guys will barely take the paint off.  They make our life so easy.
[l5rq3cz] (score 6, diepte 1) It's what I slip me missus
[l5rb6ek] (score 5, diepte 1) I worked on a bunch of different framing crews. Each one was different. Some called cuts in feet and inches some just inches. What was really confusing was a crew that called all of their fraction in 1/8s. Imagine hearing ( 134 & 6 ) the 1st time.
[l5rcsea] (score 4, diepte 0) I use a mix of metres/centimetres/millimetres as well as feet and inches everyday. It’s hard to explain, but I have a preference for one system over the other for various distances/lengths, and certain situations.

I’m in Canada, so most drawings are in metric, but sometimes you’ll have the odd one that’s imperial. Depends on where the architects and engineers designing the thing are from. We have lots of Canada/US collaboration on projects.
[l5rizyj] (score 4, diepte 0) Metric
[l5ra5a5] (score 3, diepte 1) 146 1/4” is easier than 12’ 2 1/4” imo.
[l5rmypb] (score 3, diepte 2) That’s actually genius. When rough framing when would you ever need to be more than an 1/8 in accuracy?
[l5rcj20] (score 3, diepte 0) Cubits and cubits "plus"
[l5rfb4s] (score 3, diepte 0) Metric
[l5rmfgb] (score 3, diepte 0) Freedom units can stay where all the freedom is kept.
[l5rq7wo] (score 3, diepte 0) Ive never heard of a decimal foot
[l5r7iah] (score 2, diepte 0) “yeah that looks close enough”
[l5r83n8] (score 2, diepte 0) Depends on what you're doing... measuring roof layout we use ft/in... if hanging material 20ft or under I prefer inches so mental math is easier.. I've worked w guys who use ft/in for everything tho so good to be good at both
[l5rzqfs] (score 2, diepte 2) Length or width of those hairs?
[l5vlabk] (score 2, diepte 3) Depends on whether you’re reading up and down or left to right.
[l5win5x] (score 2, diepte 4) 🤣🤣
1989 basic training, during inspection, the Major told my bunk mate his bed collar was off a cunt hair... he asked my bunk mate how big is a cunt hair... in the loudest voice and straightest face he replied "length or width sir?"
[l5rlsjo] (score 2, diepte 1) Red or black?
[l5swlco] (score 2, diepte 2) It’s because we work in 10ths and 100ths, inches are for nailbenders and architects.
[l5rbpbj] (score 2, diepte 0) I use just inches and fractions of inches. It's just much easier to use and yell out measurements for other people to use. Saying 50 inches is easier than saying 4 feet, 2 inches. When I get to measurements that are longer than my 25 foot measuring tape, I start using a mix of feet and inches because it's going to be at least 2 separate times of measuring.
[l5rpzhb] (score 2, diepte 1) A cubit strong
[l5t5lp7] (score 2, diepte 1) I was a geotech in Canada. All field work was done in imperial (US made equipment & standards) but all reporting is done in metric. Just all kinds of ways to mess up unit conversions, thankfully nothing we did was that precise to matter beyond an inch or so.
[l5rx4ih] (score 2, diepte 1) Decimal feet are the common measurement used by surveyors (USA)
[l5rr8ip] (score 2, diepte 0) Decimal feet
[l5rx9xh] (score 1, diepte 1) This but unironically, most of the shit I do is out three decimal places lol
[l5s57lw] (score 1, diepte 1) Ask a skilled excavator operator, they'll teach ya
[l5r9pka] (score 1, diepte 0) Inches
[l5rsn6r] (score 1, diepte 2) I do the same thing, but I call 1/16s. So much easier, although "122 and 14" does sound odd
[l5rvxoa] (score 1, diepte 3) I just use 1/8ths and if it really needs to be that accrue call it “heavy” or “light”.
[l5s8vuc] (score 1, diepte 4) I just use plus or minus if it needs to be accurate to 1/16th. So 5/16th would be 1/4+. Occasionally, it would be called a big quarter.
[l5ryop9] (score 1, diepte 2) Drywaller talk
[l5rfyti] (score 1, diepte 0) Interior installations. Metric. Millimeters.
[l5rk97z] (score 1, diepte 0) just inches but both ways of measuring is visibly on the tape usually
[l5rmkil] (score 1, diepte 0) I'm a soil tech. I used to be a skylight installer and fabricator. When doing a perc/ infil test I used to round to the nearest quarter inch but they would have me doing them for hours and hours (you need atleast 3 repeating measurements on the water level. ) now I round to the inch and get to end the test alot sooner. 
I think my engineer would just look for a halfsecond on my data sheet to see if they were repeating or not.
[l5rxoum] (score 1, diepte 2) Trust the septics to bastardise British measurements. Is it because we torched the Whitehouse? Or the tea thing?
[l5t636y] (score 1, diepte 1) I stole tape measures from our surveyors to use decimal feet.

I did geotech work in Canada, the field equipment measured in Imperial but had to report in metric. It is alot easier to convert 1.24ft to metric then 1' 2 7/8".
[l5t9hm4] (score 1, diepte 2) I'd have to sit in the corner with a bar of soap in my mouth if I used anything decimal or metricised. "Whats that in English boy?" We didn't win the war just so you could go using that stuff. You'll be speaking German next." I lived my grandad. He shot down three German airplanes you know.  It was 1974 but like he said, you never can be to careful...
[l5ta31u] (score 1, diepte 1) Lot surveys are usually in decimal feet. So are surveyor's tape measures.
[l5rs8qe] (score 1, diepte 0) Red or blond C hairs
[l5rtppc] (score 1, diepte 0) I only deal in furlongs.
[l5rukn0] (score 1, diepte 0) Inches for walls/sheeting,  feet and inches for floors/layout
[l5run01] (score 1, diepte 0) Feet and inches.  That tells me exactly the length of material I need to grab without having to pause and think.
[l5rxawh] (score 1, diepte 0) I measure in bananas and football fields.
[l5ryz5u] (score 1, diepte 0) Sometimes I'll call out inches and mm, just to fuck with my cut guy.

I'm terrible at keeping my sockets at home organized, so I'm pretty good with my conversions
[l5s08bk] (score 1, diepte 0) A former framer and now a renovator here. Used inches primarily in framing except laying out the floor, which the print would always be in feet and inches. Now I am a renovator it's typically the same. Feet and inches for layout and inches only for measuring actual pieces of material. Also, use metric if a product comes in metric or in some other certain circumstances.

I am Canadian, by the way.
[l5s0xy7] (score 1, diepte 0) Millimeters.
[l5s3g0b] (score 1, diepte 0) Millimetres, unless it's a length or deep cut then metres. Don't need to reinvent the wheel
[l5s3uio] (score 1, diepte 0) In the US measurements are always feeding in inches even though I'm beginning to think straight inches is better. And even better is decimals but no one uses them because it's too easy.
[l5s4698] (score 1, diepte 0) Feet-inch-fraction for horizontal measurements and decimal feet for vertical.
[l5s5d92] (score 1, diepte 0) Depends on the tape measure and the project. It's just a matter of configuring 'units' in CAD and converting.
[l5s6zr0] (score 1, diepte 0) My beginning construction students give me answers with all of them- feet, inches,  centimeters, millimeters, decimals, fractions.  All in the same answer and none of them are correct.  SMH. 

Now entering year three with the "new" construction math program that nobody understands. *SMH again*
[l5s8hiu] (score 1, diepte 0) Feet and inches when I have to call out measurements and rough stuff. Millimeters if I’m gauging brick courses or doing my own cutting.
[l5tyl2g] (score 1, diepte 0) Kropogs and fractions thereof
[l5wmbot] (score 1, diepte 0) Meters, centimeters en millimeters
[l62hj14] (score 1, diepte 0) Millimeters or when its bigger centimeters

