# Label-batch batch_0205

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
Schrijf het resultaat naar `batch_0205.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: fnlbut, w6vym1).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD fnlbut ===
SUBREDDIT: r/Costco
DATUM: 2020-03-23  SCORE: 32  REACTIES: 51
TITEL: Just got hired on as emergency seasonal help. Was told to wear comfortable shoes and wore my favorite skater shoes. Now my feet are dying! Recommendations?
POST (source_id=post):
Basically title. It's been two days and they are basically two balls of cramps and soreness. My shoes are very comfortable to wear but not supportive so that's where I messed up. Please send me links of your favorite shoes and where to buy them? Bonus if I can just pick some up at work!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fla481q] (score 13, diepte 0) I don’t have links, but I have always been a fan of Keen.  If you are front end and don’t need steel toes they’ve got em.  If you are merch, and do need them, they are your huckleberry.  I’ve had no break in time with them, just comfort straight out of the box.
[fla8rmy] (score 8, diepte 2) Don’t worry, that’s the norm for costco even outside of emergencies 😂. You just learn as you go.
[fla5fyh] (score 7, diepte 2) As for orthotics, I highly recommend the Dr. Scholl's CustomFit orthotic inserts.  You've probably seen those commercials with the machine that can map your foot.  They're only at Walmart and the inserts are $50 a pair, but they're sooooooo worth it.  Way better than the $8 ones most people get.

I don't do a lot of standing or walking, but I do use my feet a lot when I'm driving (75 miles one-way to and from work) and sometimes they hurt like hell.  Bought some inserts meant for plantar fasciitis and they helped some, but only for maybe a week.  I've had these for a month and they're still just like new.
[flaqcta] (score 7, diepte 0) Insoles are more important. 

I went to Walmart and stood on that gross machine that gave me my Dr. SCHOLL'S  specific number for my feet. 

Then ordered that specific number insole on amazon. 

Changed my life.
[flaimu7] (score 6, diepte 0) Any New Balance running or walking sneaker/shoe not the fashion style. And after work I use frozen water bottles with or without socks. Roll the bottle with your foot back and forth from toes to heel. Do this for a few minutes each foot or until the cold temp gets to you. FE cashier.
[fla4m6f] (score 5, diepte 0) I have lower back issues. A local doctor recommended that I use the Hruska Clinic's shoe list. 

[https://www.hruskaclinic.com/shoe-list.html](https://www.hruskaclinic.com/shoe-list.html)

[PDF of the list](https://www.hruskaclinic.com/file_download/71321244-e770-4a2c-be50-5dc81e34b0f4) and a [YouTube video](https://www.youtube.com/watch?v=ldaGgz1Rlho&feature=emb_title)

I wear Brooks Ghost 12 and New Balance 840 and I'm able to be on my feet for hours every day (I average about 20k steps/day, which is \~8 miles). They're not cheap but good shoes are worth it. Where to buy them? Stores like Dick's.
[fla60cb] (score 5, diepte 1 OP) I have 40 this week and the scheduler just gave me it directly. I'll be honest it's been really weird because I got interviewed Friday night and started Saturday morning and haven't had an ounce of formal training. Been really different experience.
[fla9gu8] (score 5, diepte 0) Hoka One One Bondi 6 - They are worn by runners and are approved by The American Podiatric Medical Association (Foot Dr's) to offer proper support. This specific model has the highest level of cushioning that they have to offer, which is important to built distance between the concrete and your feet. I wear them for 8hr shifts for a few months now and I have zero foot/leg pain. They are expensive, but worth it because you will not need several pairs of shoes to try out instead of one good pair. 

Women's - [here](https://www.hokaoneone.com/women-view-all/bondi-6/1019270.html) (Size 5-12 available)

Men's - [here](https://www.hokaoneone.com/men-view-all/bondi-6/1019269.html?dwvar_1019269_color=ASGY) (Size 7-15 available)
[flaids1] (score 5, diepte 0) Adidas Ultraboost IMO are the most comfy shoes ever, they're expensive but worth it and will usually last a long time.
[fla4k86] (score 4, diepte 1) Seconded

I strained the Plantar Fascia muscle in my foot last summer.
My doctor suggested Keen boots in concert with orthotics. 
The boots made such a difference I didn’t need the inserts. Your local sporting goods store should carry a few models, I got mine at Duluth Trading. They’re expensive but so worth it.
[flahfyn] (score 4, diepte 0) Super feet green insoles, New Balance shoes.
[fla4zg5] (score 3, diepte 1) I used Keen too when I did merch.  They work great and look nice too!  If you’re front end, any comfortable running sneaker works.  Just watch out for wheels - a wagon or flat with water is sole crushing...
[fla5gej] (score 3, diepte 0) For nicer shoes, I started wearing Teva shoes and boots this year. I'm usually on my feet all day and they still feel fantastic after the work week. I've also had good luck with Clarks and Baretraps in the past. 

However, if you don't have to worry about having nice-looking footwear, I'm obsessed with the ASICS Gel Kayano shoes. Even though they are designed for running, they offer incredible foot support and cushioning.
[fla9w60] (score 3, diepte 4) You’ll pick it all up. Just ask questions and learn from people you work with. Thanks for the help. Best of luck.
[fla9nal] (score 3, diepte 0) Pretty funny because that was my exact situation at my first retail job. Wore vans and my feet were killing me.

You can spend more if you want but any athletic shoe with decent support would get the job done. 

And if you're going to spend, spend money on proper insoles like superfeet.
[flacyto] (score 3, diepte 1 OP) Never heard of them I'll look into it thank you!
[flaj7m7] (score 3, diepte 0) It just depends on your feet really, it might be that you’re just not used to being on your feet?(don’t mean to presume just running through the possibility) but I need arch support personally so I wear either training shoes like the nike air monarch IV, or basketball shoes. You can usually find cheap pairs at factory stores. But usually I find things like vans or converse are too flat and just fuck up some feet haha. Good luck out here though.
[flam1vd] (score 3, diepte 2) I worked at GameStop as an SGA a couple years ago so I know exactly how you mean haha yeah it’s a whole different beast at Costco, simply because the ground is much harder being concrete. It makes a big difference in how your feet react. I could wear vans at GS and be dope, at Costco you need some soft but supportive foot ware for sure.
[flaofih] (score 3, diepte 0) Keen or Clarks!
[fla660e] (score 2, diepte 2 OP) Never heard of them so I'll definitely look into them
[fla5q92] (score 2, diepte 0) I am also seasonal. How many hours do you have per week and how are they letting you know of your schedule?
[fla6i43] (score 2, diepte 2) Today will be my third day and I understand you too! They usually put me on traffic control and greeter.
[flb2kpm] (score 2, diepte 3) Wow, they really needed people if you got a job there that fast!
[fla8xig] (score 2, diepte 3 OP) Good to know! I'll stop expecting some formal training haha.
[flb3q7x] (score 2, diepte 1 OP) Thanks for providing links that's very helpful!
[flf8qd5] (score 2, diepte 1) I can vouch for Hoka Bondis.  They're not the most stylish but boy does it feel like you're walking on air.  Totally worth the price!
[flab16b] (score 2, diepte 0) If you can afford the investment, Allegia makes shoes designed for nurses. Cork memory foam replaceable inserts, make and female styles.
[flaf82d] (score 2, diepte 0) Insoles with good arch supports. 
“PCSsole Orthotic Arch Support Shoe Inserts Insoles“ that’s the title of the listing on Amazon. I tried a few kinds last year and those were the best. They made a bigger difference for me than the type of shoe I was wearing. New Balance are my go-to for shoes.
Use ice packs after work to ease inflammation on your hurting soles. Twenty minutes ice no more than three times in an evening. Let your feet warm up again before you try to walk around. 
Best of luck to you, I have SO been there.
[flahkls] (score 2, diepte 1 OP) Thanks for the suggestion!
[flalq2r] (score 2, diepte 1 OP) That's a perfectly reasonable presumption! I also work as a shift manager at GameStop and I'm never sitting there but we have those comfy pads to stand on and it's mostly carpet so I'm thinking that's got to play a part. I like your suggestions I'll check those out!
[flaolxp] (score 2, diepte 0) You've got enough ideas for the shoes. But what about the pain?

Freeze a 16oz water bottle, then roll it under your socked feet (don't want Frost bite!) Back and forth, heel to toe, over and over, with increasing pressure. Thank me later.
[flasqbe] (score 2, diepte 0) Croc loafers.  Saved my ass. Wear nothing else to work now
[flaxul0] (score 2, diepte 0) I work tire shop so I need steel toe but I swear by my red wings. They're more comfortable standing and walking than any sneaker I've ever owned.
[flb1pgw] (score 2, diepte 0) Doctor Scholls inserts saved my feet
[flb1z5x] (score 2, diepte 0) How did u get this job?
[flb939f] (score 2, diepte 2) U just called in and asked for an interview
[flb9m5w] (score 2, diepte 3 OP) Literally used the words "hey I heard you guys are hiring how can I come work for you?"
[flca897] (score 2, diepte 0) Been working at Costco since 2012, the best thing I have found is to rotate through my different shoes & add some $20 insoles from wherever. Lately my Blundstones have been great, rotating with whatever cheap sneakers they are selling there. The blundies get hot in the summer though, but have good toe and ankle protection for the carts jumping on your foot.
[flhe4vn] (score 2, diepte 0) There’s shoes made that a lot of Costco employees buy specifically designed for standing on concrete all day. I personally wouldn’t recommend them for temporary work. I myself (been at Costco 12 years) just buy insoles like these https://www.amazon.com/dp/B01M7VGCTI/ref=cm_sw_r_cp_api_i_Ol6EEbTRSH65A
[flcbm3v] (score 1, diepte 3) If your insurance covers it, custom carbon fiber orthotics are great.
[fla64mo] (score 1, diepte 1 OP) Those sound interesting I'll have to look into them
[flb88a1] (score 1, diepte 2) You're very welcome. Good luck!
[flb3owx] (score 1, diepte 1 OP) I'll look into it thank you!
[flb88ca] (score 1, diepte 2) When I was on my feet all day - those gel insoles were great - consider going up  a 1/2 size for insoles / thicker socks.  (if getting blisters, consider thin inner sock and outer sock - also tape friction spots)
[flnxd0m] (score 1, diepte 1) They are expensive unless you get a good deal. I have 2 pairs but I found them 1/2 off. And it was a treat for myself for running a 5k - 1 for the run, 1 as reward for finishing training and the run all that (2nd pair was even cheaper, good sale). They feel like clouds. But too expensive, I feel like I’m wasting money when I wear them to work.
[flb3n6v] (score 1, diepte 1 OP) That sounds amazing I'm going to do that
[flb3l83] (score 1, diepte 1 OP) Applied online last year. Never heard a thing. Talked to an employee last week who said they were hiring and told me to "refresh my resume" and then to call in and ask directly for an interview.
[flb4ttz] (score 1, diepte 0) Powerstep pinnacle insert on Amazon for $30. Helps fatigue and all my knee, foot, ankle and back pain. No joke. Won’t wear my shoes without em now. Highly recommend.
[flc1e21] (score 1, diepte 0) A pair of Hoke One One shoes & a pair of Sole inserts. Or a pair of good quality hiking boots, like Oboz, Merrill, etc, & the Sole inserts. REI sells them.
[fldg9gz] (score 1, diepte 0) I realize most people don't like to drop a lot of money on shoes, but it is essential when working on concrete all day. I've been with Costco awhile and been through about ten different boots/shoes. Carolina Moc toes are the only ones soft enough to make my feet happy, but supportive enough for my back. Even better than Red Wing, Thorogood, etc. Lightweight and slip resistant. From the lot to the Meat dept. No, I don't work for them, but I would be proud if I did.   
[https://workingperson.com/carolina-boots-men-s-brown-ca7002-usa-made-moc-toe-eh-wedge-boots.html](https://workingperson.com/carolina-boots-men-s-brown-ca7002-usa-made-moc-toe-eh-wedge-boots.html)
[flnx4wm] (score 1, diepte 0) Buy the Adidas slip-ons at Costco. They are on sale right now. And Adidas tends to be comfortable to me.

=== THREAD w6vym1 ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-07-24  SCORE: 15  REACTIES: 51
TITEL: So I’m a full time blue badge employee. Are there any benefits I can use that allows is to get like a massage or chiropractor or anything of that sort? My back/legs/feet hurt majority of the shift!!🤦‍♂️
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ihg4h41] (score 37, diepte 0) Your waterspider will be glad to give you a massage in the bathroom or in your car at break time...
[ihh77cn] (score 23, diepte 1) Happy Endings are extra.
[ihg5e3x] (score 20, diepte 0) You might be eligible through your insurance. I have blue cross and they cover 90% of up to 18 visits for massage therapy.
[ihgbbc5] (score 6, diepte 2) Hey if it’s free bro…
[ihg4yd8] (score 5, diepte 1 OP) 😂
[ihg6vo4] (score 5, diepte 2) I hear ya. In that case, I have found some pretty good deals though Groupon and a massage gun helps too.
[ihggod7] (score 5, diepte 1) Wait what????? I’m gonna have to ask my massage therapist if she takes blue cross insurance. I get massages once a month.
[ihg70oi] (score 5, diepte 0) Check your insurance plan
[ihg73ub] (score 5, diepte 0) I have blue cross on the standard plan and get like 24 visits covered at 90% for the chiropractor. A lot of chiros charge out of pocket now for the massage with a massage therapist but you may have luck with that
[ihk8uok] (score 5, diepte 2) It's weird to describe, but think like a Dr's office/physical therapy place, but all they do is serve employees for different companies instead of the general public. So you can go and see a GP about back pain, or a therapist, or a physical therapist about how to reduce arthritis pain. They don't offer all services in each location, but they have one of each type of place near each other.
[ihg5bnb] (score 4, diepte 0) Well you get a nice 8-10 hour break depending on your shift patterns.
[ihh0shw] (score 4, diepte 2) Then check with the insurance that you do have…
[ihhb2rg] (score 4, diepte 0) If you live where there's a crossover Healthcare you can get one per week for 4.50 after you hit your deductible, $45 before that.
[ihl7nmz] (score 3, diepte 2) Hello Dixi Normous, I am Holden Tudix!
[ihk6h0k] (score 3, diepte 1 OP) What is crossover healthcare?
[ihi6iby] (score 3, diepte 0) Seems like nobody knows about the Amazon extras where you literally get discounts to pretty much anything I think you’ll what your looking for there
[ihgjpae] (score 2, diepte 0) Blue badge, full time…. My sympathies. 😔
[ihh5os7] (score 2, diepte 0) I have Aetna, and if you have met your deductible chiropractic care is covered, but it depends on which insurance carrier you have.
[ihkclnz] (score 2, diepte 2) Yeah I went with crossover I think it’s around 30 where I live(California) if you have insurance through amazon and 50 if you don’t but it was worth it!!
[ihhdm5x] (score 2, diepte 0) Ask your supervisor for complementary massage
[ihhivan] (score 2, diepte 0) If your body is hurting try taking a hot Epsom salt bath when you get home. That should help with your aches and pains. (at least for me, my family, and my wife it helps)
[ihi979n] (score 2, diepte 0) Ask your water spider. He’ll give you a full body massage completely free! You just have to show him your tits
[ihigd8y] (score 2, diepte 0) It takes a while of consistently doing it, but actually stretching out (not just a 30 second lip service to the idea), especially before the start of each shift (better if you also do it at the end of the shift and sometimes on off days), really helps.
[ihirwx9] (score 2, diepte 0) No, but there should be. On site.
[ihk16h0] (score 2, diepte 0) Where are you from. Here in cali we get crossover health. And it's only 25 bucks for a chiropractor
[ihkp74h] (score 2, diepte 2) https://crossoverhealth.com

It's easy to start one. Hopefully there's a clinic near you.
Just make sure you use your own personal email when registering
[ihkw2ey] (score 2, diepte 4) Depending if you have your own benefits with Amazon. Like you are signed up with kaiser or something else they have different pricing for certain services. The beauty of it all. Therapy is free for the first 3 sessions if your ever want to use that.
[ihkwpy2] (score 2, diepte 6) Then it's not a problem. Just because you work for amazon you already get discounted services. I don't know the pricing.... I know they hand out pamphlets at work about cross over. I think the most you would ever spend is less than 55$
[ihl879x] (score 2, diepte 0) Not sure why I was down voted. People are lazy. There are maybe 3 people out of hundreds who have any type of hustle. To top ot off they have us working for only 3 hrs a day. If you can't handle it, you've got major issues.
[ihmki4j] (score 2, diepte 1 OP) Me?  Are you saying I can’t handle it?  I’ve literally been with amazon for almost 3 years bro. So I’m Perry sure I can handle it😂🤦‍♂️. (Wasn’t me who downvoted)
[ihx3h7k] (score 2, diepte 2) No I meant people in general. I was just pulled into a meeting today for insight on how to get people to work like they give a damn. I just want my day to go smoothly using the processes put in place. Also, I'm not a bro.
[ihpykkz] (score 2, diepte 0) There’s a discount for gyms on Amazon extras. And some gyms have massage beds/chairs. Just a thought. Feel better OP 🌸
[ihu6hd5] (score 2, diepte 1 OP) Thank you!!  I’ll check that out as well!!
[inmipw4] (score 2, diepte 0) Did you ever go to the Amazon cross over? I finally found information of the one here.
[ihg44gs] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[ihg5nmn] (score 1, diepte 1 OP) I don’t have medical through amazon. I’m still on my dads plan lol. I’m trynna stay with him till the maximum age limit lmao.  But thank you for your comment😊
[ihhdddq] (score 1, diepte 3 OP) Thank you 😊
[ihg6u1c] (score 1, diepte 0) Granted, it's still your money, you're paying with, but the flex spending account can be used for this. 

Only real benefit to it is that it's part of your pay tax freee in a savings account and they can and I believe DO keep the remai ING balance at the end of the year (biggest downside to any FSA)
[ihk9de8] (score 1, diepte 3 OP) Ohh I see. I will definitely check it out. Thank you!
[ihkpk3t] (score 1, diepte 3 OP) Yeah I don’t have healthcare through amazon. I’m still on my dads plan lol. What was worth it? What did you do?
[imms0qv] (score 1, diepte 1) Yeah lmfaoo tell that to someone doing that shit for years.
[ihjvi7i] (score 1, diepte 0) Give it 3 years I don't even think my feet having feeling in them anymore
[ihk6d8c] (score 1, diepte 1 OP) Yes I’m in CA as well!  How do I use the crossover health??
[ihkvll8] (score 1, diepte 3 OP) There’s one down the street from my building lol. Perfect!!  Ok soo say I want to schedule an appt, how much would I be paying? For example a annual physical exam. Are they all the same price? (And thank you for your help!😊)
[ihkw7e2] (score 1, diepte 5 OP) Ohhh ok. Umm I don’t have medical through amazon. I have it through my dads job
[ihmk7lw] (score 1, diepte 7 OP) Ohh ok. Great!  I’ll see if my building has some. Thank you!
[ihxzomk] (score 1, diepte 3 OP) Ahhh I see😄. What were some of the ways to get people to give a damn? Lol. Also, don’t mind the “bro”, I call everyone that lol
[ii0438k] (score 1, diepte 4) I don't think anyone knows the answer to that. It's like the riddle of the Sphinx. I just hate it personally bc my brain hates when my sequence of work is interrupted. I feel like I have work OCD. I definitely don't have it anywhere else in life.
[inqzun0] (score 1, diepte 1 OP) no I did not go lol
[ihg5dwh] (score 0, diepte 1 OP) Not enough
[ihhiaqj] (score 0, diepte 0) How do u become a blue badge?
[ihh9lxy] (score -1, diepte 1) I'm always a water spider, and that is nonsense. Most of the people I work with are lazy af
[ihg5fs9] (score -2, diepte 2) It’s your break from poverty, enjoy it while it lasts!

