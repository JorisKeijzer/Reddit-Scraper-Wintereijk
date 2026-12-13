# Label-batch batch_0280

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
Schrijf het resultaat naar `batch_0280.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: sefrx4, 7kyan3, 1wlznjq, 1wyiw4f, 1fd9puy, 1dnf01j).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD sefrx4 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2022-01-28  SCORE: 23  REACTIES: 42
TITEL: How much do your feet hurt (or not hurt?
POST (source_id=post):
The title says it all. 

I just finished a double - OH MY FEET. I thought I had good shoes… new balances which I purchased recently. 

I’m just trying to gauge what’s “normal” for us in the service industry and what isn’t. Maybe I’m just being dramatic.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[huj2hjz] (score 22, diepte 0) Danskos….feet hurt like hell after busy doubles.  It’s the running your ass off that hurts, no shoe will absorb the impact of 20k steps in a shift haha.
[huj4lsh] (score 12, diepte 0) Builder here. I went from a landscaping job which was mostly on dirt and turf or wooden decks, to a kitchen show room job. Only concrete. No carpets no rubber mats nothing. I was carrying probably 15 pounds less in my tool belt because I had a place to set things like my drill, hammer down. But my feet! I was doing 9 hour days, but on the concrete by about 2pm (6 hours) I could barely walk.

I ended up with thick woolen socks, 2 inner soles in each shoe and a new pair of $150 cross trainers. I still came home with sore feet, but I didn't have to crawl hands and knees through the front door.

These desk jockeys with their gas strut, leather and lumbar support chairs will never know our pain.
[hujpd87] (score 11, diepte 0) Horror story here from back when the dinosaurs roamed aka 1980's...while in college, I worked at a tiny restaurant as a waitress, hostess, salad maker, and cashier. Usually worked all by myself. The dress requirement for yours truly? Dress and heels. I still remember that foot pain to this day. Sad part was using my tip money to pop by the college bar and spend it on pain relief.
[huj2p2s] (score 7, diepte 1 OP) That’s kind of what I’ve been wondering like what’s the “normal” amount of pain after a double haha. 

I just ordered some Reboks if this doesn’t work, Dansko, Brooks, and Vans are on the list.
[huj4fla] (score 6, diepte 2) Danskos are the absolute best. None of the sneakers come close in giving you the proper posture and support for being on your feet all day. Danskos are designed to do that. Treat yourself!
[hujo1gp] (score 6, diepte 2) Switching shoes midway through can help a lot. I also have arch support compression bands that help but they’re kind of tight so I usually wear them when I get home
[hujqqft] (score 5, diepte 0) my feet don't HURT per se, but they peel.. it's really gross. like my feet sweat too much and get swampy during the day, then the skin falls off. idk what to do.
[huk971p] (score 5, diepte 1) Exfoliate. I work in nurseries and get swamp foot from watering, I usually go home and soak and scrub all the dead skin off.
[huk93x6] (score 3, diepte 3) I so disagree, Danskos we’re agony. But I attribute my issues to the shape of my feet, I have very long big toes, and theyd get crushed and numb in under an hour. Find shoes that fit the shape of your feet
[huj5d3q] (score 3, diepte 0) when i served i loved my black doc martens. i had a pair that were more like oxfords, i put my own insoles in them and they did a great job for years until i had to retire them.
[huk3t8g] (score 3, diepte 1) I'm the same, but I've also been doing this for almost 18 years. My shoes are Mozo 'Floyd' slip-ons. I used to do the Walmart shoes + Dr Sholl's inserts, that set up was sub par. It's worth it to spend more for well fitting comfortable shoes that last a while (for me usually 1 year, 35 hours a week)
[hujv0zk] (score 3, diepte 0) The first time I stand up again after sitting down at the end of the day my feet always SCREAM at me.  It tends to be significantly better by the next day except for the longest shifts.
[huk7rce] (score 3, diepte 0) MAKE. SURE. YOUR. SHOES. FIT. RIGHT. It's the most important thing in that situation. I had some that didn't work right and good god I could barely move at the end of a shift.
[huje3e2] (score 2, diepte 0) Yes.
[hujhvsq] (score 2, diepte 0) I bought myself a pair of the crocs flats and seriously - it’s such a game changer. Little rough to break in (had to wear bunion bandaids around my ankles for a month while my feet healed) and if you have sweaty feet (tmi) they squeak but other than that - 10/10 worth it
[huk682z] (score 2, diepte 0) Got back into the industry after some time away, first month was foot pain city. Now that my body has adjusted, it's not much of an issue, even on back to back doubles.

I wear Skechers work shoes. The brand gets ragged on a lot, but I worked there when I was younger and swear by their work line.
[huk8g98] (score 2, diepte 0) Folks, let me clue you in.

Good shoes are optimized for their purpose.

Sometimes it's dead obvious- you wouldn't wear soccer cleats or rubber boots to work, right?  No, of course not, those are optimized for traction on grass and slogging slowly through otherwise impassable sludge, right?

That specialization continues on.  The brand is only part of the picture.

Shoes made to maximize your speed on sprints or in games of limited duration will do you very little good in the sixteen hour walking speed with constant direction changes that is your job.

Find a reputable shoe store and ask them what average-speed marathon runners wear, because that's what you are doing:  ultralong endurance.
[hukjint] (score 2, diepte 0) Depends on age, shoes, how busy, and what the floors are made of. 

Age- in my teens and 20s, I could do a triple double no problem. 

Shoes- depends on your feet, what shoes work for you. Some people swear by danskos. I find them clunky and dislike you can’t tighten them. I like Nike running shoes.  Dr Scholls gelly inserts I like a lot too. 

How busy- I find long slow days of standing hurt my feet more than running around. 

Floors- hardwood floors, carpeted floors, or working on Matts ( like behind a bar) absorb impact. Feet will usually feel ok. When I worked at a restaurant with a stone slate floor, OW. MY GOSH. I would bring loose slippers to change into for my train ride home, my feet and ankles would get so swollen it would be difficult to take my shoes off. I spent a lot of money on Epsom salts.
[hulxrdb] (score 2, diepte 0) Used to always tell my staff, "Take care of your feet and they'll take care of you."  Took turns treating them to pedicures and encouraged them to spend the extra money on shoes, insoles, and good socks.  

You know what I didn't preach and didn't realize?  Take care of your damned bladder and kidneys too.  The more time you spend holding it because you "don't have time for a bathroom break." the more you'll regret it in your later years.
[huj8lz4] (score 1, diepte 0) All depends on the quality and support of your shoes
[huonodg] (score 1, diepte 2) thank you! do you exfoliate like with a pumice stone?? i need to fix this ASAP it's been going on for years and seriously bothers me
[huoo18y] (score 1, diepte 3) Pumice stone and scrubby brush. I soak in epsom salt water for awhile first to soften up all that lovely dead skin.
[hujru4y] (score 1, diepte 0) Even after my weekly 13 hour shift with 0 breaks: my feet/legs don't hurt at all tbh.
[hujvh0b] (score 1, diepte 0) Advil! My shoes are great but my feet are bad to begin with. I only get through a shift with Advil, sad to say.
[hujy6vl] (score 1, diepte 0) Machinist here. Arch supports may help you out.
[huk2hak] (score 1, diepte 0) I recently had this issue. But my feet didn’t hurt as much, it was more my calves and knees (knees were really killing me). I rotate 4-5 different types of shoes (my restaurant doesn’t require slip resistant shoes so we can wear any color/any type) but what I found it helps me and really makes a difference is insoles! I got some cheap ones from tjmaxx and it was definitely a game changer! For reference, I’m 28F and my doubles usually go from 9:30am-11:30pm
[huk37mr] (score 1, diepte 0) I wear Jordan 1’s, with an insole, feet don’t hurt after a double, but mostly just feel tired.
[huk3f8b] (score 1, diepte 0) hear me out - crocs. game changer. you don’t even have to put them in sport mode 🤣
[hum4noq] (score 1, diepte 1) Agreed. Sometimes my feet will ache but they never hurt now that I wear crocs
[hum9o3b] (score 1, diepte 2) no fr!! i really have to be rocking and rolling for my feet to hurt in my crocs. and my crocs are from five below so you don’t even have to break the bank to get nice shoes for waitressing!!
[huny1z1] (score 1, diepte 1) Wore them when I worked for cvs game changer
[hutj8xc] (score 1, diepte 1) I’ve had 2-3 months off every spring for the past three years.  The first week back was agony
[huk8ep3] (score 1, diepte 0) I am no longer a server but a few years ago I attempted to escape the little dive bar place I was working at and got a job at a sushi place that tricked me into committing to 12-13 hour doubles 3-4 days in a row. I made it two weeks before I quit, for a variety of reasons, but mY GOD the foot pain! It took about a month to recover and still haunts me to this day. I didn’t have good shoes but they worked just fine for the 5-6 hour shifts that I went back to :)
[huk8zr8] (score 1, diepte 0) I used to come home with horrible pain in my feet, swollen ankles and I thought it was normal for years. Turns out it’s not normal to walk on pins and needles..I was recently diagnosed with a tarsal coalition. Foot bone issues
[hukc6z1] (score 1, diepte 0) After a few doubles my feet ache but don't hurt. Early on my mentors taught me that it was wise to spend money on good footwear
[humz38s] (score 1, diepte 0) Sketchers usually have plenty of wide sizes available at their outlet if you have wide feet like me
[hun9p75] (score 1, diepte 0) Comparison socks and a good foot bath at the end (sorry if I miss spelled that work I work in short hand)
[huodtef] (score 1, diepte 0) Shoes make all the difference. Algeria is my go-to brand, they have hella arch support, which takes a while to get used to but are worth it.  They’re also non-slip. My mom used to wear them as a nurse and they saved her feet during her 12 hour shifts.
[huu6l1x] (score 1, diepte 0) So I bought these super fancy 150$ shoes once. It was constant back pain and kept telling myself they’d break in. I jerked my back so hard I had to get physical therapy. Went back to my sketchers with nice inserts along with daily core exercises because of PT.

Engage your core! Holy shit. Changed my life.
[hvcte9h] (score 1, diepte 0) Fuck this noise. As a middle aged woman, I’ve become an expert at this. If you have some arches left, try Vionics. They make a sneaker that is practically orgasmic. They also make inserts to fit other shoes and I use them in my work boots for the shop. Lots of standing. Lots of ass kicking. No pain.

=== THREAD 7kyan3 ===
SUBREDDIT: r/bartenders
DATUM: 2017-12-20  SCORE: 8  REACTIES: 42
TITEL: Best shoes for being on your feet four hours are?? GO!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[drierpk] (score 11, diepte 0) Danskos are the best. I swear by them. Ask almost any chef or nurse what they wear. 9/10 it’ll be Danskos.
[dri3goj] (score 7, diepte 0) New Balance
[dri5fuu] (score 7, diepte 0) Shoes for crews has 1 pair are modeled like vans authentics. They’re awesome. No slipping ever and look good.
[dric56a] (score 7, diepte 0) Best advice I have ever received regards foot ware. Buy two good pairs of shoes and wear one pair the first day, the other pair the second day etc etc. this will make two pairs of shoes last as long as three pairs of shoes. I also recommend buying Clark’s shoes. They do two pairs for $100 in January. Well worth the money.
[dri3rlk] (score 6, diepte 0) Shoes for Crews don't have great arch support, but they're the best I've found for long shifts. I think walking confidently w non slips beats heel/arch support.
[dridp3s] (score 6, diepte 0) I know they're not amazing for your feet, but I work in crowded spaces with big guys, and steel toe boots have saved my feet so many times at work. Between dropping chairs, getting stepped on and moving kegs, I don't wear any other shoes besides steel toe work boots. Carolina boots are great, very comfortable too.
[drj1ikz] (score 5, diepte 2) Your shoes literally need time to decompress and relax.  By alternating they get an even wear.
[driyw43] (score 5, diepte 1) Man if you have wide feet danskos suck
[dri426s] (score 4, diepte 0) I rock Keen non-slips designed for restaurant work. Thick, comfy soles, waterproof leather,  and decent toe protection without being steel. Support is decent, but I always throw in a set of Dr. Scholl’s running insoles because I have high arches. My shifts average 10 hours, and that combo keeps my feet very happy.
[driex2b] (score 4, diepte 1) How does that work?
[drj65eg] (score 3, diepte 1) It was a collab I believe
[dricn64] (score 3, diepte 0) Red wing Beckmans, wedge sole sanded flat with an oil-resisting outsole cemented on, Powerstep orthotic insoles. (I'm a cobbler and a bartender).
[drj34ql] (score 3, diepte 1) Red Wing, MN (where the company is based) was also ranked as Drunkest Town in Minnesota a few years ago, so it feels only appropriate.
[driesa7] (score 3, diepte 1) Came here to say this.  Work boots, always.  Not pretty, but they make cute sneaker-style steel toes now
[drify9w] (score 3, diepte 0) Clark’s kills it.
[driwwgr] (score 3, diepte 0) When I worked retail for 10 years, I only wore skate shoes (DC, Airwalk, Vans, etc... PacSun, Fishbone or an actual skate store) and I'd swear by them. I saw a while back that (Vans?) were making special non slip, waterproof shoes for some young "star" chef, if they released them for real, they'd be awesome for comfort and OSHA/Health Inspector rules (here, FOH + BOH have to have non slip, BOH need liquid proof too. I encourage "quick off" too, drop  something super hot or sharp in your shoe you want it off NOW)

Working in restaurants I tried various $30-60 nonslip shoes. I saw kitchen crocs (non slip sole, solid shoe w/o vent holes) on sale for $20 and thought a shoe for cooking 12+ hours a day I can run through the dish washer to clean, and if they wear out in 3-6 months... They were $20. 5 years later they are still my go-to shoe in and out of work. About 2 years ago I bought some $10 inserts because the heel had depressed from constant body weight and was causing shin pain. I think I had to put a dab of shoe-glue on the sole because 1" was separating (the whole shoe is one piece, with the non slip sole glued on) at some point.  Yeah, I know, they're crocs, they are goofy and ugly. But over time the rest of the guys got them (Chef got the orange Mario Batali edition because... he's a twat) and many of the female servers got them (lady crocs with non slip come in Black, snake skin, and a few other choices. Guy non slip crocs come in black and "Batali Orange").

I'm no podiatrist or even "shoe guy", but I'm in my mid 30's and have worked on my feet for 20 years.

TL;DR - skate shoes or kitchen crocs (solid black, no vent holes). Maybe with a insert. I've always had jobs 100% on my feet for the past ~20 years, those with the best
[dri3zs0] (score 2, diepte 1) I also wear NB.
[dri451c] (score 2, diepte 2) Actually I wear DC's because I'm poor and can't afford new shoes
[dri9fdr] (score 2, diepte 1) I loved Keens at first, but the quality has been slipping such that they begin to fall apart in under 6 months. Seams popping, insole shredding, bottom rubber coming apart. Had to stop buying them. 

Right now sporting Clark's Unstructured shoes.
[dri62lc] (score 2, diepte 0) Blundstone boots! They are a little pricey but I found a pair for half off. I would buy them 1000 times over. Don’t go cheap if you’re racking up serious hours on your feet. I tried shoes for crews and threw them in the garbage after 2 months. SFC was absolutely not worth the money or the sciatic nerve pain.
[dridq4t] (score 2, diepte 1) came here to say this! super versatile shoes.
[drij5bc] (score 2, diepte 1) r/theydidntdothemath
[drie1z4] (score 2, diepte 0) Rockports for higher-end restaurants, don't go with just any dress shoe no matter how expensive. Spend a reasonable amount on Rockports with the best fit possible
[drj4rwc] (score 2, diepte 2) Birks are better for wide feet!
[drj71h7] (score 2, diepte 3) Ooh good to know. I’m back to the shoes for crews.
[drn6amk] (score 1, diepte 1) The walking shoe is best shoe.
[dri5qcq] (score 1, diepte 0) allen edmonds or crocket & jones. if i work when they play techno, i weae dr martens
[dri7nzj] (score 1, diepte 0) Whatever random shit I put my orthotic insoles in. 

I can’t imagine what I did before them. Money well spent, even if I had to pay full price I’d get another set after this one wears out. It’s been two years now. They’ve been in many a set of shoes. Cheap shit for the bar tending gig, nice hikers or runners for my day job, you get the idea.
[drixxci] (score 1, diepte 2) Two good pairs would last as long as three cheap pairs is what I meant
[drij5gn] (score 1, diepte 2) Here's a sneak peek of /r/theydidntdothemath using the [top posts](https://np.reddit.com/r/theydidntdothemath/top/?sort=top&t=year) of the year!

\#1: [Close enough](http://i.imgur.com/tojPc7S.gif) | [15 comments](https://np.reddit.com/r/theydidntdothemath/comments/5jczal/close_enough/)  
\#2: [A bad representation of 25%.](http://i.imgur.com/0cn9evL.png) | [13 comments](https://np.reddit.com/r/theydidntdothemath/comments/641img/a_bad_representation_of_25/)  
\#3: [Basic math: counting to 5.](https://i.redd.it/si5bfbabjtez.jpg) | [12 comments](https://np.reddit.com/r/theydidntdothemath/comments/6srxnq/basic_math_counting_to_5/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| [^^Contact ^^me](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| [^^Info](https://np.reddit.com/r/sneakpeekbot/) ^^| [^^Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/6l7i0m/blacklist/)
[drl4r8o] (score 1, diepte 1) I'm rocking some Thorogood wedge oil and water slip resistant boots.  They are so comfortable long term
[drlszjj] (score 1, diepte 2) I'm trying to find the hookup on those oil resisting wedges. None of my distributors seem to carry them. (not the boots themselves, just the soles)
[driewd1] (score 1, diepte 2) I like the logger style myself. My job lets me dress however I want, so I don't have to worry about being professional.
[drj1ez3] (score 1, diepte 2) Yeah, they wear out on me quick as fuck.  I do sketchers now.
[driifou] (score 1, diepte 0) I got them Dr. Scholls insoles that you stand on the fancy machine to pick them. They in they third pair of shoes. And like it was night and day comfort wise. 

As for shoes I look for steel toes and slip resistant. Brahmans are my preferred ones.
[drisopm] (score 1, diepte 0) Wear shoes that you are comfortable in, but I'd recommend inserts to help shift weight on your sole and protect against chronic pain. Shoes are vary personal though so what is the answer for one person might not work for you.
[drisuu8] (score 1, diepte 0) Timberland pros non slip and steel toe, they are leather so give them some time to break in but I've bought three pairs now each lasts about 1.5 years
[drj5kz9] (score 1, diepte 0) Any shoe with a decent insert.
[drj7hvw] (score 1, diepte 0) Specific question related to the post:

Recommendations for shoes that are also fashionable, and come in all (or close to all) black? Nikes have very little cushion or support.
[drjfp7u] (score 1, diepte 0 OP) Thanks for the advice!
[dri6swe] (score -2, diepte 0) Birkenstock
[dri99lc] (score -2, diepte 0) Vivobarefoot. Your feet will be tired but they will hurt less and less as you build up what has been neglected from modern footware. And eventually you'll start to answer these questions on Reddit. Come into the light.

=== THREAD 1wlznjq ===
SUBREDDIT: r/Construction
DATUM: 2026-09-21  SCORE: 11  REACTIES: 42
TITEL: Quick one - how do you guys deal with sweaty feet in long shifts?
POST (source_id=post):
Body: G'day legends, quick one for ya. Just started a new gig in Industry, e.g., mining, and these 12-hour shifts are an absolute shocker for my feet. I'm rocking standard work boots, but the sweat buildup is mental. My feet feel properly swampy by midday and the stink is becoming a bit of a problem.

Anyone found a solid pair of socks that actually wicks moisture and doesn't just act like a sponge? Cheers.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pb311cw] (score 26, diepte 0) Merino wool. I don't know what kind of climate you're in but summer and winter in Alberta, Canada and I rock merino wool socks every day.
[pb310wv] (score 16, diepte 0) Bring a second pair of socks, and switch them at lunch.
[pb31656] (score 9, diepte 0) Darn tough socks. Merino wool, wore them all summer. No sweaty feet
[pb30zsv] (score 6, diepte 0) Im not a sweaty person at all, like, I sweat way less than the average person. When I used to go in for 12's or sometimes emergency shifts that lasted way longer Id go back to my car and change socks periodically. The only thing that really bothered me, for whatever reason, after working tons of hours was having gross socks.
[pb31fdk] (score 5, diepte 1) Sock swap and if you can find a place to chill alone and let your feet air out and dry some helps. Put on those fresh socks and it can make you feel a little better for the second half of the day.
[pb31bax] (score 4, diepte 0) guessing you're in Oz so I don't deal with the same heat as y'all over there but medium thick wool socks are the best I've found for sweaty feet, I pretty muck wear wool socks year round, hot or cold, Darn Tough are good but Idk what brands y'all got over there
[pb32152] (score 4, diepte 0) Merino wool socks, Darntough or smartwool. Personally I buy the Kirkland ones from Costco. Bring multiple pairs and change them out on your breaks. Ideally have 2 pairs of boots that you alternate daily. Foot Powder like Gold Bond or equivalent makes a real difference too.
[pb30zsy] (score 3, diepte 0) change socks
[pb31en5] (score 3, diepte 1) Definitely the best option 

But down here in south Texas, even my merinos get changed at least once a day during the summer.
[pb34es5] (score 3, diepte 2) Alpaca socks are good too
[pb31azq] (score 3, diepte 0) Certain Dri Antiperspirant Foot Lotion.
[pb31728] (score 2, diepte 1) Also it's gotta be as close to 100% as possible. You can get away with a little other material for stretchiness but they won't be as good.
[pb3282q] (score 2, diepte 0) Not sure if it would help you but there are these things from Europe called Bama Sokkets which go over your socks and draw the moisture away from them. I believe they're intended for use with rubber boots though
[pb32fhd] (score 2, diepte 0) Smart Wool socks!
[pb39hrh] (score 2, diepte 0) On top of swapping socks, you should have 2 pairs of boots and alternate your shoes. Every other day. This gives each pair time to air out between uses.
[pb3cma4] (score 1, diepte 1) go to [sierra.com](http://sierra.com) and buy good merino socks. It worked for me. Smartwool, patagonia, etc.
[pb3106l] (score 1, diepte 0) Change your socks at lunch?
[pb31xym] (score 1, diepte 1) This is the answer, but I honestly stopped doing this years ago. Now I just let it ride. Socks and pants stay in the garage when I get home. 🤮
[pb3fa8q] (score 1, diepte 1) I find the Marino wool a pretty shocking answer. Seems like they’d make my feet even more sweaty.
[pb31d77] (score 1, diepte 0) Fellow sweaty foot brother, im afraid there’s nothing to completely stop the discomfort. However, products like goldbond or carpe foot lotion can help a lot:

Also bring pair of sandals or something to change into on drives / breaks
[pb3bst3] (score 1, diepte 1) Yes!! This, if I drive, shoes off and socks off (once you deal with the foot stink situation) and let them air dry with air con on the feet.
[pb32pdq] (score 1, diepte 0) I switched from the Dickies dritech socks to the real tree ultimate Carolina sock. They have a couple different models and with the merino wool seem to work well. I get em at blains farm and home for a decent price.
[pb33ahx] (score 1, diepte 0) Baby powder or gold bond in the socks helps a lot
[pb33oaa] (score 1, diepte 1) Tinactin foot powder helps too
[pb3bxes] (score 1, diepte 2) He’s Aussie, we don’t have fast actin tinactin, but I gave him some local options.
[pb34ayf] (score 1, diepte 0) Alpaca socks or merino wool
[pb34kkq] (score 1, diepte 0) Get a boot dryer to start every day off with a pair of dry boots. It makes a big difference in both moistness and stank.

Everyone always says to use wool socks, but when I tried them, it made my feet go nuclear with sweat.
[pb3c7mj] (score 1, diepte 1) The reason why they work is because they have natural anti-bac and fungal properties in the fibre. You sweat, but it helps with the stink part of the sweat if that makes sense and they generally don’t over load with sweat (Thats why it feels like it’s still on your foot) like cotton does.
[pb34kn7] (score 1, diepte 0) Change your socks during the day. I pack spare socks when I know it's hot as balls.
[pb350kf] (score 1, diepte 0) You need that wool of alpaca. I'm the complete opposite of the other guy. Like God damn aqua man. Not the good lookin' one either. The misfit mutant politician that Magneto hooked up to that machine in X-Men. Then he just started melting like water. 🫠 I can't even do it anymore. I would need to be paid waay too much money. 4 shirts, 3 pants, 2 pair socks. Daily. 😞
[pb35jqa] (score 1, diepte 0) I feel for you. I also have hot feet. I learned on my PCT hike you have to take your shoes off when you break. Even if its 10 minutes. Also change into dry sox once per shift at minimum. For the smell, open the boots up as much as possible and place in direct sunlight whenever possible. Go swimming or soak your feet in a pool if you have access. I would get terrible athletes foot in high school until one summer we moved into a house with a pool. It all cleared up after that thank God.
[pb35ukl] (score 1, diepte 0) Everybody saying to get Merino or Alpaca wool socks is absolutely correct. But also get a pair of thin stretchy dress socks. Fill each with silica gel and tie off the top of it. Whenever your foot isn’t in the boot, a silica sock should be.

Getting silica gel in those quantities requires tearing open 1.2 squillion of those little packets, or buying one box of expensive kitty litter.
[pb3cn1y] (score 1, diepte 1) We have these things at Bunnings (big box hardware store) like a room drier that sucks moisture out of the air. They’d be good for this. Only like $10
[pb36uc1] (score 1, diepte 0) Change of socks (wool, I get mine from REI) and boots. I alternate and change at lunch.
[pb36yac] (score 1, diepte 0) Certain dri or similar “once a month at night” antiperspirant all over your feet. Switch socks out at lunch/break. Boot dryer when you get home. 

I also make a spray with 100% essential oils of tee tree oil, eucalyptus, and mint to spread in there before I put them on the boot dryer.

If they really start stinking or your feet are itching do a course of anti fungal too.
[pb39sor] (score 1, diepte 0) Man, at 12 hours, you’re not looking for moisture-wicking socks anymore. You’re looking for two pairs of socks, a midday change, and a legally binding agreement with your boots to stop creating their own ecosystem. 😂
[pb3bkg3] (score 1, diepte 0) As a fellow Aussie, I use merino socks or even just a pair of explorers are ok (look out for colesworth specials from 30-50% off), supportive insoles and 2 pairs of boots to swap between to let them dry out (Mongrels are Aussie made and owned as a branch of Rossi boots along with Redback who were recently bought by an offshore capital firm and they have durable vibram sole models as well) I also use the canesten anti bac and anti fungal wash rinse for the washing machine, I scrape dead skin off my feet in the shower and I use a dot of canesten cream between between the toes. Also get a shower scrubber to really get in between the toes and clean them out as well as keeping the nails clipped and fresh. I know Thats a lot of work but the absolute worst smell I get now is a little salt and vinegar chip smell before I have a shower after work which is just the acidic salts in your sweat. Trust me, sweaty foot roofer and reformed stinky foot man.
[pb3d3z2] (score 1, diepte 0) Do you have to wear boots? There are a lot of composite toe work/hiking shoes out there that keep you feet cooler. I’m around horses a lot and I switched to sketchers slipin with composite toe and they are a game changer. I was getting these weird blisters on the bottoms of my feet. Switched to these shoes and put lotion on after a shower and all good now.
[pb3dcjy] (score 1, diepte 0) Just let em get sweaty. It be like that sometimes.
[pb3dm5m] (score 1, diepte 0) In addition to all the sock recommendations, an acidic environment is helpful for the stink and athletes foot prevention.
[pb3v7rd] (score 1, diepte 0) Post a pic of said dogs so I have a better idea to help
[pb3hzwi] (score 0, diepte 0) Change sock. Use goldban.  Pee on your feet in the shower.

=== THREAD 1wyiw4f ===
SUBREDDIT: r/Construction
DATUM: 2026-10-05  SCORE: 0  REACTIES: 42
TITEL: Both feet are swollen and covered in blisters toes soles everything any tips or advice?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pe32in6] (score 23, diepte 0) Get the right size boots and don’t wear synthetic fiber socks
[pe324kx] (score 11, diepte 0) Giving us the good stuff for free, bro.
[pe35s5b] (score 7, diepte 2) Is it safe to say they are broken in now?  
Also username checks out
[pe336m6] (score 5, diepte 1 OP) I do have the right size boots, I just never broke them in and then took 27k+ steps in 100+ degree weather 😭
[pe35hhd] (score 5, diepte 1) New boot goofin!
[pe33w9y] (score 5, diepte 2) You break in new boots by wearing them for a few hours then trying again later not by butchering your feet
[pe354ya] (score 5, diepte 0) Change your socks at lunch
[pe32pvg] (score 4, diepte 1 OP) Got you bro lmaoo
[pe3377v] (score 4, diepte 0) Nothing to do but stay off them until the swelling goes down.  The R in RICE but do the other 3 too.  At some point they just won't repair themselves while you're on them.  I'd be mixing up boots, change socks more than once a day, new insoles, all of it.
[pe32lxs] (score 3, diepte 0) Wool socks
[pe34c78] (score 3, diepte 3 OP) lmaoo I worked ot and didn’t have other boots that were broken in didn’t have a choice and it was 105 outside
[pe3385i] (score 2, diepte 1 OP) Nah
[pe32mwi] (score 2, diepte 0 OP) I just started construction and did about 27k steps on Saturday in 100+ degree weather. I’m a cement mason and was shoveling and getting stakes most of the time. My feet are now extremely swollen and covered in blisters.
[pe33imi] (score 2, diepte 0) Wool socks, get comfortable fitted boots like redwings with soles, constant foot powder and shower regularly especially clean and scrub on your foot
[pe33rv4] (score 2, diepte 1 OP) I have thorogoods but I didn’t break them in and took 26k+ steps when it was 100 degrees
[pe35hgh] (score 2, diepte 0) Could wear to layers of socks. A real thin sock liner and then your regular sock over it. That way when your boot moves your sock, your sock is rubbing against the thinner sock liner and not your skin. And change your socks often.
[pe360z2] (score 2, diepte 1) JFC, finally a reasonable answer. 

Just foot powder, change socks during the shift, and think about thin sock liners. 

Let them breath and dry after work. 

People are acting like he is going to need his feet cut off at the hospital.
[pe32lc2] (score 1, diepte 0) Hoispital
[pe33bai] (score 1, diepte 1 OP) Brand new boots have to break them in
[pe36vc4] (score 1, diepte 4) >didn't have a choice

There's always a choice. I know this sub is filled with young people who are eager to do a good job but you guys need to remember to take care of your bodies.
[pe36zfe] (score 1, diepte 4) 105 huh? Heh, they got you doing the easy work. When I was your age I was taking 50k steps/day on the surface of the sun buddy. Yup, 10,000 degrees in Freedom units. 3rd degree burns on 90% of my body, and you know what I did? Zyn juice and Coors. You new fellas need to grow some cajones!!!
[pe33gwf] (score 1, diepte 1 OP) I have thorogoods
[pe33vul] (score 1, diepte 0) Bring 2 pairs of wool socks to work if your feet gets sweaty. When I do pours my feet usually gets wet within a couple hours and if and when I get a chance I change out my socks quick and use my makita blower in the boots to dry out quick
[pe35cmz] (score 1, diepte 0) Seems to me like you’re boots are in shit condition & your feet are wet most of the day. Get a better pair of boots & figure out how to keep your feet dry
[pe38vv2] (score 1, diepte 1 OP) I have thorogoods I just never broke them in and I took 25k+ steps in 100 degree weather
[pe39ova] (score 1, diepte 2) That explains that. Gotta alternate between new boots & broken in boots until the new one are broken in. Think 4 hours of new boots & then switch to old ones for rest of the day. Takes a week or two to break boots in well. Keeping the feet dry is gunna be an adventure. Gunna have to try a combo of various socks & moisture absorption (baby powder, foot deodorants, etc)
[pe38iqo] (score 1, diepte 2 OP) Lmaoo
[pe35oy6] (score 1, diepte 0) Dry feet are happy feet. Change your socks as many times as you need to during the day, and use good foot powder.

Also, if you can afford it, buy a second pair of identical boots (once you're sure the ones you have are the right ones for **your** feet) and rotate them every day, letting them air and dry out between wearings. That serves the dual purpose of helping your feet stay drier, and making your boots last much longer.
[pe36get] (score 1, diepte 0) Yep. Your feet are too wet. You need a change of socks during your shift, keep them dry with baby powder (including between the toes). Tape up the active blisters with moleskin, and plunge your feet in cold water when you get home. It’ll feel great, and actively prevent more blisters forming. Your feet will adjust, take good care of them in the meanwhile.
[pe36rfx] (score 1, diepte 1) Also, let the dogs breathe as possible at home in the meanwhile
[pe388ko] (score 1, diepte 1 OP) Thanks bro appreciate the advice 🫡
[pe36mit] (score 1, diepte 0) Put them on a boot dryer at the end of every day. I wear two pairs of thinner wool socks everyday and I do not get blisters, ever. I don’t get blisters when hiking for miles at a time either (different boots same plan). Typically buy new Carolinas in the $250 range with the upgraded sole every year in April.
[pe36t0w] (score 1, diepte 0) Wear a liner sock and change your socks throughout the day. Get some good boot or hiking socks too.
[pe37n32] (score 1, diepte 1 OP) I have thorogoods just didn’t break them in and took over 20k+ steps in 100+ degree weather
[pe37g9r] (score 1, diepte 1 OP) Yeah it is
[peb9raw] (score 1, diepte 2) Ok then youre body just isnt broken into manual labor.
[pe37l6s] (score 1, diepte 0) Old carpenter once told me “spend good money on a bed and work boots, because if you’re not in one your in the other.”
[pe37xdp] (score 1, diepte 1 OP) I have thorogoods just never broke them in and took over 20k steps in 100+ degree weather
[pe3ela9] (score 1, diepte 0) gentlemen
[pe36vio] (score 0, diepte 0) Is this the first time youve ever worn boots and worked in hot weather?

=== THREAD 1fd9puy ===
SUBREDDIT: r/Barber
DATUM: 2024-09-10  SCORE: 16  REACTIES: 42
TITEL: Oldheads, how yall taking care of your feet?
POST (source_id=post):
I'm 8 years into the trade and I am in my mid 30s. I've been experiencing some pain in my heels (almost like walking on a bruise) and achilles tendons the last six months or so. I wear red wing boots or sneakers with upgraded insoles. I generally try to spend a couple minutes stretching before my shift. When I wake up, my achilles tendons are SUPER tight. I am worried about a potential injury keeping me out of work. So I'm not sure what else I ought to be doing. Is this just part of getting older and being on your feet all day? Anyone experienced something similar? I appreciate any suggestions. Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lme6ucb] (score 15, diepte 0) I'm a cosmo of 11 years, about to start barber school. My instructors stressed the importance of vein health and compression socks.  A PT I saw a few years ago had me doing exercises to strengthen the heels as well.  Go up on your tip toes in reps if 12, then roll back on your heel and hold for ten seconds.  Works wonders for me.
[lmedynz] (score 13, diepte 0) I'm 54 and have been working for 34 years. I wear dress shoes and am on hardwood floors with no mat (the past 9 years). I have zero problems with standing (40+hours a week). All that just to say that health is a huge part of it.
I cycle everywhere and train jiu-jitsu 3 to 5 times per week. Shoes, mats, etc. are all well and good but stay a healthy weight and keep your circulation moving as much as possible.
[lme8el4] (score 11, diepte 0) I ain’t old but new balance 990 v5 changed my life
[lmezgvb] (score 10, diepte 0) My barber mate swears by Hoka as do lots of nurses and medical people. 

Also start doing some stretches or physio. You’ll find the pain is there but could be because of something else in the chain struggling. 

I was struggling with my knees and shin but it was because of bad hips 😂
[lme687w] (score 9, diepte 0) get multiple pairs of shoes that your feet like and rotate wearing them. take advantage of breaks to sit. buy double thicc chair mat. dont wear flip flops ever--they apparently cause bone spurs. massage them thangs. lpt; thc infused coconut oil on feet before work day.
[lmeex13] (score 8, diepte 1 OP) This is probably the best advice. I'm not in terrible shape, but I need to be getting more exercise and more sleep.
[lme8uik] (score 7, diepte 0) It’s not a potential injury it sounds like you have plantar fasciitis already my friend.. I describe it for me as I’m stepping on a steel spike it’s always really bad in the morning or after sitting a while. It’s a bitch. There’s exercises you can do to help but it’s pretty much always going to be there. I use a massage gun on my calf and foot a walk barefoot in the grass as often as possible it helps but still always bad days
[lmeed34] (score 6, diepte 1 OP) I tried some on recently. Like damn cadillacs for your feet!
[lmgaj33] (score 5, diepte 2) Yeah this is number 1. I’m year 4 in the game and work 7 days a week. Always have. The biggest difference between people who have back, feet and leg pain and people who don’t, is the exercise one does on the daily. I work out 5x a week  and run 6x a week. Never felt no type of pain. The guys at the shop who are in constant pain are always the ones “yea I need to start working out”.
[lme97ni] (score 4, diepte 0) Get the thickest mat and comfortable shoes, I keep an extra pair in the shop to swap if one starts bothering me. I keep flip flops too sometimes (I don’t wear these the entire day, maybe the last hour or so of a long day when I need to stretch my toes). If my feet hurt real bad and I forget my flops I’ll finish the last 1 or 2 in my socks idc lol. Posture: keep your posture and stand balanced, bring the client to you, don’t go to the client, they only have to sit there max 1 hour, you’ll be standing there all day. Bend with your knees or spread your stance if you need to get lower, do not get into a habit of bending over. Work out, hit the gym, you won’t ache as much after long days and sit in between clients, just not in your chair, it’ll wear out quicker.
[lme9tv9] (score 4, diepte 1) And I don’t get the Achilles pain but on the back half of long days I do get the heel pain, I normally shift to standing on my toes.
[lmeciok] (score 3, diepte 0) Look into vivo barefoot shoes or just barefoot type shoes. My hip strain, calf strain disappeared. Have a PT told me to utilize and build more feet strength as it your solid foundation for everything.
[lmff0ro] (score 3, diepte 1) I second this!! Barefoot style shoes allow your feet to do what they’re supposed to do without constraints. Toe splay and strengthened muscles will provide you stability. Calf raises on a stair step (for full range of motion) will help stretch your Achilles. 

I wear barefoot shoes everyday, stand on a hardwood floor 40hrs, no mat, and I have no pain (I had knee surgery when I was 18 so to have no pain now feels like a miracle). They’re definitely not for everyone, it seems like people either need minimal support (barefoot shoes) or a lot of support (normal shoes), but they’re 100% worth looking into
[lmedq6a] (score 2, diepte 1 OP) I'll definitely try it. Thank you!
[lmee9m8] (score 2, diepte 1 OP) I kinda wondered about that. I saw the symptoms online, but I didn't want to self diagnose.
[lmft6b8] (score 2, diepte 1) Yup for a while I just just buying more and more and more cushion until I couldn't get anymore and realized that maybe cushion isn't the answer. So I spent time building myself up into barefoot shoes and my feet/back have never felt so good. It definitely takes time to build your muscles into it but it's worth it
[lmenkk7] (score 2, diepte 0) See a podiatrist.  I was seeing one for a damaged toenail but I learned more about my feet from those visits than I ever thought possible even down to the type of shoe I should be wearing.
[lmf0l14] (score 2, diepte 0) Try some darn tough socks as well with full cushion.
[lmfb3v7] (score 2, diepte 0) Get the shoes you see nurses in! Ditch the flashy sneakers. Asics, new balance and sketchers are the way to go lol
[lmfgx93] (score 2, diepte 0) Sounds like you have Plantar Fasciatis or Bone Spurs. You need very cushiony shoes. More recovery time on weekends. Sometimes I have to wear an airboot on the foot that's really bad. I used to work 80 hrs a week for a horrid woman who had concrete floors and no anti fatigue mats. Now I work for myself and my feet have healed. But I was diagnosed with the above issues.
[lmfh92h] (score 2, diepte 0) Also I take a hot shower or bath every morning to relax the tight feet so they can work. Epsom salt baths after work.
[lmfi2d6] (score 2, diepte 0) Lots of good advice but keep in mind that basically everyone is different. Maybe you could say each human falls into a few different categories concerning their feet structure ankles and knees. For instance some people are saying wear barefoot shoes. I have flat feet, bowed legs, and knees that tend to hurt if I don't wear running shoes with a thick comfortable sole. 
Standing on a floor mat makes a great difference for my structure. If I'm not standing on a mat my knees start hurting within the hour. Second, I can only wear expensive running shoes such as Nike Brooks or New balance or Hoka. 
Also experimented with socks. The best socks that provide some compression and cushioning are called Nike basketball elite. They're about $15 a pair. 
The combination of standing on a mat, expensive $120 running shoes, and the Nike elite basketball socks allows me to work relatively pain-free which is a miracle for me. 
Sounds like you might have plantar fasciitis on top of everything else. Go on YouTube to try to get advice. And good luck
[lmfwslx] (score 2, diepte 0) When you’re sitting down put your legs out one at a time stretch your heel down then up down up , do that like ten times repeat with other leg. Start strength training at least twice a week, eat good protein! -advice from my PT
[lmgk4kr] (score 2, diepte 1 OP) Trying this as I type lol.
[lmfzoqd] (score 2, diepte 0) 61 years. Good quality Anti-fatigue mats are the answer.
[lmg8xdp] (score 2, diepte 0) New balance 9060’s 👌🏻
[lmhcgf9] (score 2, diepte 0) 1. Anti fatigue mat at least 1/2 in.
2. Crocs recovery clogs. 
3. Knee high socks
4. Drink water

Definitely had helped me. Best combo I've found after 17 years behind a chair, 8 hours straight 5 days a week. I dont take breaks.
[lmib8jk] (score 2, diepte 2) Yeah but more for my legs than for my feet. Also the regular knee high socks I use aren't as tight as regular compression socks. Regular compression socks irritate my legs by the end of the day.
[lmielw0] (score 2, diepte 0) Been doing this 15 years now and still haven’t figured it out lol, I’m not a small dude (not fat just big 6’7”) and I destroy shoes, spent unknown amounts of money on shoes to collapse them in 2 weeks or the ones that feel good add too much height to my already tall self so they kill my back. Having custom orthotics made this week so we will see how that goes.
[lmj7rv1] (score 1, diepte 1) Why would you go into barber school after doing cosmo? Just watch YouTube tutorials…school teaches nothing lol
[lmyz4gs] (score 1, diepte 2) License.
[lmeea64] (score 1, diepte 1 OP) I kinda wondered about that. I saw the symptoms online, but I didn't want to self diagnose.
[lmedvij] (score 1, diepte 2 OP) Definitely good advice. I really appreciate it.
[lmee1ov] (score 1, diepte 1 OP) Interesting. Do you wear these every day at work or in a rotation?
[lmeh83q] (score 1, diepte 2) Everyday
[lmitc86] (score 1, diepte 2) I second this!
[loytuzw] (score 1, diepte 2) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[lmf3rpw] (score 1, diepte 0) I wear brooks, they help a lot because I have wide feet and high arches so there aren't a lot of shoes that support while being wide enough to not squish my pinky toes. I also try and just get a pedicure every few months when I have time, I just really hate going to nail salons because none of them ever follow state boards sanitation guidelines so you're always gambling on whether you'll get a fungus or infection. Costco sells a really nice foot massager that rubs, heats, and compresses your feet, I got that as a Christmas present when working at great clips and that helped immensely.
[lmfemsr] (score 1, diepte 0) 11 years in. I’ve done vans, docs, barefoot. Now I just wear Croc mules. Nurses shoes. It’s the truth.
[lmi24zx] (score 1, diepte 1 OP) Thank you for the recommendations. Are the knee high socks for compression?
[lmiwmhp] (score 1, diepte 0) I’m in my mid-40s. I’ve been a barber since 2010. I wear insoles, I work on a padded mat, I try to keep good posture, and a get a pedi once a month.
[lmjh82w] (score 1, diepte 0) Brotha I swear by staying in shape, and I swear by cowboy boots and a good pair of socks. I also have Ariat work insoles in them.  I can stand all day and I’m way more don’t than tennis shoes.  Sneakers killed my feet so I started with cowboy boots like I used to wear and it solved every problem
[lmjqtrg] (score 1, diepte 0) Because I can.🙃 Because legally I have to have a barber's license in order to use some of your guys's specific tools.
[lmjwfgq] (score 1, diepte 1) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*

=== THREAD 1dnf01j ===
SUBREDDIT: r/USPS
DATUM: 2024-06-24  SCORE: 56  REACTIES: 42
TITEL: Don’t want to wear Postal shoes anymore excuse
POST (source_id=post):
I’m going to the my podiatrist to grab a new pair of insoles tomorrow. I’ve heard many carriers state that they’ve gotten a note to excuse them for wearing the incredibly uncomfortable and overpriced green tag postal shoes. If I can manage to grab a note from the doctor, how is the best way to have it worded so I no longer have to decide if I want to my feet to hurt in Rocky’s or Reeboks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[la22nz9] (score 87, diepte 0) I’ll never buy them, my excuse is they are too fucking expensive and I need shirts and shorts.
[la21xbm] (score 53, diepte 0) Sucks that your station actually enforces this policy on ya. But to answer your question. Have the doctor write something along the lines of -Patient  has x issue and because of it they have to wear Y shoes for the rest of their duration at the job.
[la2bcbk] (score 37, diepte 1) It’s a HIPPA violation to disclose information.  My doctor simply wrote :   Due to a chronic disease my patient cannot wear postal issued shoes.  If any further discussion is needed, please do not hesitate to contact my office.
[la2s1oz] (score 24, diepte 4) HIPAA is about consent. If you give your doctor consent to disclose that information then it’s not a violation. This should be common sense. How do you think that medical charts work?
[la3p0k3] (score 24, diepte 1) Same. I've literally asked managers, what's important, wearing postal shoes that are literally half my allotment (due to my shoes size) or having the proper shirts & pants, cuz I'll deliver the mail butt ass naked, if you want me to. They usually walk away at the last part & drop the subject.
[la2gyii] (score 18, diepte 2) It's not a HIPPA violation to volunteer information. Any normal person can share their medical info if they want. You can ask a doctor to write the note and that's okay for them to give the note to you if that's what you want. 

Doctors can just go telling others "Jon T from  post office can on the other day. They have xyz"

The amount of info you disclose is up to you.
[la2ern8] (score 11, diepte 0) Dont worry too much about wording. Just explain the situation to the doctor and he will know what to do. 


I'm a veteran with tons of issues with my feet. I see a podiatrist at least twice a year. Since ive been out of the service ive had 8 surgeries on my feet. 2 if them while at the post office. 


I wear brooks because they are the only shoes that dont hurt my feet. 


Fortunately i havent had to have a note yet. But I've had the talk with my VA doctor, VA podiatrist and my local podiatrist. They know exactly what to give me to wear "sneakers". Im sure your podiatrist will know too.
[la3ncig] (score 10, diepte 3) HIPPOBOT 9000 v 3.1 FOUND A HIPPO. 1,670,161,670 COMMENTS SEARCHED. 33,941 HIPPOS FOUND. YOUR COMMENT CONTAINS THE WORD HIPPO.
[la29bk0] (score 10, diepte 0) One pair of shoes take almost an entire allowance. The carriers in our office especially new ones told our supervisors we can get identifiable shirts/uniforms or we can get the shoes that will need replaced before my next allowance
[la2bgnx] (score 9, diepte 1 OP) I did that last year. Grabbed two pairs. I think it left me with enough to grab a single shirt. I’m not doing that again.
[la30o9s] (score 8, diepte 0) My feet are wide and also have a wife toe box. Very difficult to find comfortable shoes. Fuck the green tag.
[la2p0go] (score 6, diepte 0) Say you are vegan and it is against your moral religious belief to wear leather.
[la3cm58] (score 4, diepte 0) Mine says “must wear shoes of comfort”.
[la2tlo3] (score 3, diepte 4) I had a typo - edited comment.
[la3fv5d] (score 3, diepte 0) What are “postal shoes”? 

I kid. I’ve purchased one pair through the allowance program. Got MAYBE 8 weeks out of them for $190. Never again.
[la3l5k7] (score 2, diepte 4) You're still incorrect about HIPAA.
[la55mo5] (score 2, diepte 5) I used to work in the legal realm of healthcare, so this is in my wheelhouse.

1 - patient can disclose w/e they want to whoever they want.

2 - doctor/provider can provide info, only with a signed Authorization of medical records release form, with designated individual or entities listed with who the info will be provided to.  Also on the form, the amount and type of info that is specified for release, aka leg injury notes but no psych notes etc.

There are some other things, but those two are typically the main aspects.

TPO exception is for billing, but does not display notes, only billing codes ala ICD10 and CPT codes.

I hope this post is somewhat helpful.  Have a good one, and remember advos make good firepit starter
[la3nb61] (score 2, diepte 2) Actually notes are supposed to go to the OHNA and it's not a hippo violation it's going medical to medical with your consent. 

The ohna does need DX paperwork to bless reasonable accommodations and shoes are something they can send you to DRAC for, so DX to the ohna is best
[la54b9s] (score 2, diepte 2) My safety captain wears regular tennis shoes that aren't even black lol.  I feel for some stations
[la32rv7] (score 2, diepte 1) The manual states :  leather or leather-like shoes.
[la3n1ra] (score 2, diepte 0) My note is very generic. 

May wear any shoe/may use leather toe cap covers. 

Usps has never provided me with leather toe cap covers and you aren't required to provide your own reasonable accommodations.  I'll provide my own shoes tho cuz that's different lol
[la4qikc] (score 2, diepte 0) Half of our stations wears hiking boots. I couldn't imagine wearing shoes walking 14 miles through uneven grass, hills, steps. Hiking boots are the way to go. I have timberland ones that are light weight and support my ankle and rock. My feet never hurt and my knees are thanking them everyday
[la55r2c] (score 2, diepte 0) I wear black sketcher worker shoes.  They are better than anything else for my fat wide feet.
[la478jm] (score 1, diepte 1) I wear a size 12, but can't find shoes that fit. One pedorthist said I was at least a 6 EE, if not bigger. I swear I have an elephant foot....As wide as it is long.
[la36lbo] (score 1, diepte 0) Those shoes don’t even breath! Makes my feet stink after 12 hour days. I’ve been lucky my station doesn’t care too much about shoes…. Can’t believe they monitor shoes, as long as it’s black and non slip. Good luck
[la3glt6] (score 1, diepte 0) Nike and Adidas and alike spend billions on research and development, Nah! we're good, we prefer our uncomfortable antiquated designs. Same prices though.
[la3rqxv] (score 1, diepte 0) New Blance 840

Comes in black leather. I bought wide and went up half a size. Pricey but worth it.
[la43qo1] (score 1, diepte 0) I got custom insoles through my podiatrist and it has been life changing. I wear the leather brooks, they are expensive but also hold their value in longevity.
[la49w5s] (score 1, diepte 0) Switch craft to RCA
[la4jdej] (score 1, diepte 0) ELM 939.12 Exceptions
[la4y543] (score 1, diepte 0) My note from my doctor says I should be allowed to wear regular athletic shoes due to chronic foot pain
[la7ypu4] (score 1, diepte 1) I bought maybe 2 pairs of postal shoes in 10 years. After that all I bought was New Balance or Sketchers.
[la55vo4] (score 1, diepte 0) Literally no one at our station wears them.
[la5as0m] (score 1, diepte 0) I never had too, never had to wear the uniform either.
[la5maog] (score 1, diepte 0) Tell your sup the shoes suck an just start wearing airmax or hokas..  I have my shies in a bga just incase shit goes down tho I can switch hehe
[la5s4az] (score 1, diepte 0) Mine says "due to chronic condition will be allowed to wear non regulation foot wear"
[laa91pl] (score 1, diepte 0) Our PM simply requires all black leather.
[la38i3g] (score 0, diepte 1) Theres only one supervisor who gives a shit. Not even my postmaster gives a shit. The problem is the custodian/safety captain will regularly patrol the office while we case and report shoes to that one supervisor.
[la3h23l] (score 0, diepte 1 OP) That’s always been my thought process. If you trust the guy you’re paying an 8 figure salary to sprint up and down a sweat covered court in a pair of Nikes, we shouldn’t need special shoes to walk on never slippery concrete & asphalt. Plus they are just as slippery as any other shoe when it comes to ice and wet leaves.
[la448ha] (score 0, diepte 1 OP) This is my second pair I’m picking up. Definitely made a huge difference but at the end of the day, sneakers are still more comfortable.
[la446sx] (score 0, diepte 0) Switch them out in your vehicle on your way out, put them back on when you come back
[la2ojw8] (score -19, diepte 3) I don’t agree with you nor does my doctor.  Do whatever you want 🤷🏻‍♀️

