# Label-batch batch_0267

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
Schrijf het resultaat naar `batch_0267.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1rxbm1q, 1tv9wuu, 1u54lly, scwlx3, wq9gau, 4w28z3).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1rxbm1q ===
SUBREDDIT: r/Target
DATUM: 2026-03-18  SCORE: 76  REACTIES: 43
TITEL: Anybody else’s feet hurt?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ob5v5xo] (score 26, diepte 0) I do at least 16k and 18k steps as a ff expert. I wear good sketchers so they dont hurt while on the shift, only a little bit after I get home.
[ob5veny] (score 14, diepte 0) Mine))  and you can see when I’m home 🫠

https://preview.redd.it/ssxsvpq6jupg1.jpeg?width=1320&format=pjpg&auto=webp&s=230b8d9db865bc4942019d2f1a72209478df0c09
[ob5voru] (score 14, diepte 1 OP) Lolll one time during q4 i had 24k steps one day then 200 on my off day 😀
[ob5wltz] (score 13, diepte 0) https://preview.redd.it/fxrxdvk5kupg1.jpeg?width=1170&format=pjpg&auto=webp&s=dcd0c051be31738420d623e1d7054c334d41a661

I feel ya! I wear my Nike Air Force’s and feel very comfortable wearing them!
[ob5vj34] (score 10, diepte 1 OP) Day-after foot and back pain is real. Not having 2 consecutive off days is not sustainable bc i spend the first day recovering and the second day actually doing things lol
[ob5wabt] (score 9, diepte 0) My feet hurt at first, but I got over that...Now, it's my back
[ob5xiuc] (score 8, diepte 0) DU tm here, I do about 25-35k steps on average
[ob5y41z] (score 6, diepte 2) On q4 I just started working in consumables, and my hand and back was crying.
[ob5veoy] (score 6, diepte 0) In style here, so I know those steps well. Feet,knees, hips, back lol
[ob6vcj8] (score 5, diepte 0) https://preview.redd.it/0kcvur17dvpg1.jpeg?width=1179&format=pjpg&auto=webp&s=0eb504c1b355299bef4d840afdec4a7151b563d7

My feet don’t hurt much these days. But my god, my HIPS ache like I’m 90 at the end of the day. I’m not even 30. 😭 there are days where I’ll just sit in the bathtub full of hot water just to soak my bones.
[ob6n9qi] (score 4, diepte 2) I wear 8” high steel toed boots and have the calves of a Greek God because of it.
[ob6bwa9] (score 4, diepte 0) My record this year

https://preview.redd.it/hog32bh2xupg1.jpeg?width=1170&format=pjpg&auto=webp&s=b005047f4d7ed21c7ace61a35d7c21273b651d7c
[ob5ugmk] (score 3, diepte 0) they used hurt to when i wore vans or converse. on days when i know ill be walking a lot, i wear rotate between 3 nike shoes i have that are really comfy. when im working somewhere chill like service desk or tech, then i wear my “cuter” shoes.
[ob5v9vo] (score 3, diepte 1 OP) i loved my hokas then shredded them into oblivion after 2 years of working gm. just got reeboks wit da straps and they get the job done
[ob6ms48] (score 3, diepte 1) My Air Forces are way too heavy for long days. But I could live in my Dunks
[ob6tiog] (score 3, diepte 0) I bought the most amazingly comfortable shoes on Amazon. Not a big brand name, mesh tops and sides, so my feet don’t get sweaty. A set of Scholl’s sneaker inserts inside, and I can walk for days in them.
Shoes were only 40.00. I have two pairs, which I alternate every other day.
[ob7caut] (score 3, diepte 0) I managed to find some ASICS for just under 60 off of Amazon so my feet hurt much less but before then i couldn't walk after my shifts
[ob7keim] (score 3, diepte 0) Inventory shifts are literal murder on my feet

https://preview.redd.it/tyzmm3wc0wpg1.jpeg?width=720&format=pjpg&auto=webp&s=7302830a4c642e5f08771fdc5b17fcaa9dd81885
[ob7llwx] (score 3, diepte 0) My highest step count for a full day was last summer when I was a FOSA on Sundays. 39,000 steps in a 7-3:30 shift because when I'm a FOSA, I don't stop walking unless I'm on break.
[ob7yj70] (score 3, diepte 0) No but my quads are always tired no matter what 😂
[ob5v17t] (score 2, diepte 0) Hokas....saved my feet
[ob5xm1j] (score 2, diepte 2) 😂
[ob5wajt] (score 2, diepte 0) i used to bartend and waitress at a casino with two floors i’ve learned to love slip on Skechers lol def recommend
[ob5wi0y] (score 2, diepte 0) Oof. I had numbers like that as fulfillment. 
Now my hips thank me for doing about half of it.
[ob5zbln] (score 2, diepte 0) I avg 15k-20k everyday.

https://preview.redd.it/y3x3mgrjmupg1.jpeg?width=1080&format=pjpg&auto=webp&s=2f312be6cdee8086d21476fc74051dcd19d8a43f
[ob5zkge] (score 2, diepte 0) Lol. I do 25k steps a day
[ob64kt8] (score 2, diepte 0) Yup. Thanks to recurrent pain in my feet (especially my right foot), I can't work as many hours as I used to.
[ob6p35o] (score 2, diepte 0) Insoles and quality running/walking shoes are your friend!!!!
[ob6wxdb] (score 2, diepte 0) Being at Self Checkout every shift these are my usual steps.
[ob705ux] (score 2, diepte 0) My daily average is 25k, truck and F&B
[ob75328] (score 2, diepte 0) https://preview.redd.it/32h4q2ktlvpg1.jpeg?width=1170&format=pjpg&auto=webp&s=fd646d58fc2d938e29f2019c058f7bac7fbb4cd3

yes
[ob8x6sp] (score 2, diepte 0) https://preview.redd.it/40iexab4gxpg1.jpeg?width=1170&format=pjpg&auto=webp&s=da8b210d54a28fd357ae21e896a3c183bf792edf

last friday
[ob90bnr] (score 2, diepte 0) My feet got used to it. Now it’s my knee that’s killing me. It’s kind of getting worst lately oof
[oba0zua] (score 1, diepte 1) I do so many steps at work I dont wear it at home 😂
[obbd69t] (score 1, diepte 1) What’s the link!!!!
[ob8eae7] (score 1, diepte 0) https://preview.redd.it/rh63if9cuwpg1.jpeg?width=1440&format=pjpg&auto=webp&s=029b0660d126ae3972720a4f6abf808667c5235d

Yesterday from doing Drive up
[ob8ehdq] (score 1, diepte 0) Hokas have been a godsend
[ob8h6hd] (score 1, diepte 0) Yuuup

https://preview.redd.it/025uncscxwpg1.png?width=1080&format=png&auto=webp&s=62bd764ed7fda7eea46b0204ce0d5730c3f11b3b
[ob8my51] (score 1, diepte 0) my biggest day this month (it was my day off)

https://preview.redd.it/vv71ht7n3xpg1.jpeg?width=1080&format=pjpg&auto=webp&s=8eb903e0699ccfb31dc3925c40563b1b4adb858d
[ob8qvw9] (score 1, diepte 0) Trust, a good pair of walking/running shoes makes it so much better
[ob9vdrc] (score 1, diepte 0) this was just yesterday 😭

https://preview.redd.it/tjl6f5ptzypg1.jpeg?width=1170&format=pjpg&auto=webp&s=990bf28a602e7c67509562aca74824f3a068c97a
[oba1hv3] (score 1, diepte 0) You're getting those steps in! My problem with my feet for a long time was my shoes were a half size too small. Check your shoe size if youre having issues with multiple types of shoes. If its really bad and getting worse, please go to a foot doctor so they can help you as well.
[obai3o6] (score 1, diepte 0) I did 25K steps in the FITTING ROOM one day
[obbbfrx] (score 1, diepte 0) Just need good shoes. I average 25k in drive up on busy days, 14k on an average day. I go through 3 pairs of sneakers a year.
[obg2ujl] (score 1, diepte 0) Mine my last shift. I did drive ups and carts lol.

https://preview.redd.it/lxa0anrxh5qg1.png?width=1080&format=png&auto=webp&s=6482fe5e6a79e4d9a5da5dc81b9bf9d3d53a4013
[obk2v3z] (score 1, diepte 0) I run 4-5 days a week either before or after work. Sometimes I run up a mountain before I can and work a closing shift. Ran 4 miles after work in 80F, good shoes are a key, need to replace my work shoes soon and replace my running shoes every 300 miles.

=== THREAD 1tv9wuu ===
SUBREDDIT: r/Costco
DATUM: 2026-06-03  SCORE: 487  REACTIES: 43
TITEL: Guess someone got cold feet 🥶🦶
POST (source_id=post):
Guess someone got cold feet and abandoned their shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[opfetxx] (score 59, diepte 0) This post is grounds for pun'ishment.
[opffc1o] (score 29, diepte 0) Looks like there’s a mystery a foot
[opfuees] (score 21, diepte 1) Looks like they may have been at the wrong meating place.
[opfftab] (score 21, diepte 0) No, someone was Raptured in the Costco meat aisle, obviously.
[opg0m3l] (score 15, diepte 2 OP) I but-cher right.
[opfevnw] (score 12, diepte 0) r/angryupvote
[opioaye] (score 10, diepte 3) https://preview.redd.it/hndo673as25h1.jpeg?width=640&format=pjpg&auto=webp&s=f14f9ae3c53dd946cfc622ddb1f53e31b2fb7289
[opfg2wy] (score 10, diepte 1) But they were only wearing shoes?  Costco after dark.
[opfzhid] (score 9, diepte 1) https://preview.redd.it/ln8t7ypxgz4h1.jpeg?width=1080&format=pjpg&auto=webp&s=ad154e1ef17d321596b151bba5b4a4bfe5a2484a
[opffyfm] (score 9, diepte 0) God damnit, take my up vote
[opfhcs3] (score 7, diepte 0) https://preview.redd.it/dkqofbq3yy4h1.jpeg?width=400&format=pjpg&auto=webp&s=2744c1caa55bc686e9aa4779776aff6585bfd83c
[opl7j87] (score 6, diepte 4) https://preview.redd.it/65od5bros45h1.jpeg?width=592&format=pjpg&auto=webp&s=01692fdb06f371d61183b3f66e8fb7fef2ed7f8a
[opfe5ua] (score 3, diepte 0) Thanks for the laugh, you made my day.
[opfmeyk] (score 3, diepte 1) Finds a miss-marked ribeye back. “This is great! God, take me now!”
[opfxhev] (score 3, diepte 1) AaaOoo!
[opfjzk3] (score 3, diepte 0) That's a weird looking cart
[opfnrq6] (score 3, diepte 1 OP) Standard issue in SoCal.
[oq1v2t2] (score 3, diepte 3) It's a really big one, but they'll put inmates 20 to a cell.
[opff13r] (score 2, diepte 0) 😂🤣😂
[opffryb] (score 2, diepte 0) Hiyoooooooo!
[opwazj0] (score 2, diepte 1) It is a good place for a spiritual moment...
[opfhkgy] (score 2, diepte 0) OP standing in the meat section in barefoot
[opfm7yz] (score 2, diepte 0) No. Not in the refrigerator section
[opfodlu] (score 2, diepte 0) Least it's not a chicken.
[opfrpgo] (score 2, diepte 0) OP after posting this. lol gave me a chuckle.

https://preview.redd.it/2tg1p6so8z4h1.jpeg?width=300&format=pjpg&auto=webp&s=37ab5641bfc8988801b317b663d968761793a7b5
[opi9x5w] (score 2, diepte 0 OP) Someone left to go sole searching.
[opjgv8w] (score 2, diepte 1 OP) Nasty. They should spend time in a Kirkland jail cell.
[oq2wgn5] (score 2, diepte 0) WARNING-the meat here is tough.  Kinda like shoe leather
[opfdnk3] (score 1, diepte 0) Posts that do not follow r/Costco subreddit rules **MAY** be subject to removal. 

**Reminder: No vague non-descriptive post titles or availability questions.**

When applicable, please make sure that you're using a descriptive post title with product name(s) and/or exact question mentioned as it yields better subreddit search results. 

**Including item number, price, and approximate location or region where found is also helpful since product availability can vary.**


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Costco) if you have any questions or concerns.*
[opfep1y] (score 1, diepte 0) Ditch the feet, grab some meat!
[opok06s] (score 1, diepte 2) yoink
[oq1uynb] (score 1, diepte 1) How so?
[opfk6kq] (score 1, diepte 0) what is the deal with that cart??
[opflmgy] (score 1, diepte 0) Well done

Also those adidas are very comfy but is half size larger than you would think
[opflmnl] (score 1, diepte 0) Ba dum tss
[opflv1l] (score 1, diepte 0) I was hoping it would be socks
[opfocaa] (score 1, diepte 0) Run Forest run!
[opmhyiz] (score 1, diepte 1) That's what I was just thinking. Shoes is fine to change your mind and leave, but the perishable food stuff is terrible. Especially when it's meat.
[opmzjtt] (score 1, diepte 2) The chicken was put where the shoes were.
[opfv3im] (score 1, diepte 0) Wish the brought back the old adidas shoes. These look weird.
[opgw0xt] (score 1, diepte 0) Saw the price of beef.
[oph049u] (score 1, diepte 0) As long as they didn’t abandon the meat along with the shoes, I’ll let it go!
[ophkzbx] (score 1, diepte 0) Or else they ran off with the rotisserie chicken,???
[opjflu7] (score 1, diepte 0) Not as bad someone leaving their old flip flops in a shoebox and taking off with the new shoes. I was looking for my size and opened the box and saw that someone made a quick exchange and a quick getaway in their new adidas. Leaving their worn crusty flip flops behind.
[opjr5md] (score 1, diepte 2) Kirkland jail cell! Wish that was a real thing.
[opk1gvw] (score 1, diepte 0) 🤣🤣🤣
[opkhwoq] (score 1, diepte 0) Definitely someone who came in the store thinking it was just a fart when they walked in and believed they could push through a quick shopping trip.  But unfortunately had to retreat to the restroom or go home to their favorite toilet and toilet paper.
[opu189e] (score 1, diepte 0) I would walk five hundred miles.
[oq1ur68] (score 1, diepte 0) Nice 😆

=== THREAD 1u54lly ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-06-13  SCORE: 58  REACTIES: 43
TITEL: currently hiding my feet are about to fall off 🫩 12 hr schedule
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ori0fwe] (score 37, diepte 0) Huh where's your safety shoes?

![gif](giphy|RlMhoTfWK8NkHIDSrk)
[orimo3f] (score 18, diepte 0) Socks make a big difference I’m not joking. Find some decent ones you like and buy enough for the week at least. Worth the investment.
[orj3zkf] (score 8, diepte 1) They’re called blisters my friend
[orim2r9] (score 7, diepte 2) You made a poor choice in safety shoes. Timberland pro radius are my recommendation, people also like the Reebok shoes that everyone wears. Volcom are comfortable but not great for moving around a bunch.
[ori3avz] (score 6, diepte 1 OP) those are safety shoes 🫩
[ormrced] (score 6, diepte 0) haha same   


https://preview.redd.it/km5ea6ev6a7h1.jpeg?width=3024&format=pjpg&auto=webp&s=a1d2fa6c208c6d063255215f36133cdec46e3ffa
[ori7c43] (score 5, diepte 2) They look too big either way, no wonder your feet hurt so bad
[orjvjqi] (score 5, diepte 2) Foot bubbles
[oriw1fp] (score 5, diepte 0) Compressed Socks and Numbing feet lotion ! Saved me many nights
[orj374x] (score 5, diepte 0) Poor souls. I thank the higher power above for having me fired and finding this new job. I work for 4 hours and then get to do whatever I want for the other 4 hours, last week I played Fortnite at work most of the days 😂 it’s M-F off weekends but I’m blessed af. And in a month already got a raise making what I made at Amazon after being there for 3 years! 

Fuck Amazon.
[orjwkwl] (score 4, diepte 0) https://preview.redd.it/kmj2nbstx67h1.jpeg?width=300&format=pjpg&auto=webp&s=fa2a20049c981b56c1fb4321b16cba5140af7014
[orjoaj9] (score 3, diepte 0) I worked 3 12s as my schedule when I worked there. The Reebok shoes never hurt my feet. I wore them the whole 4 and 1/2 years I was there and always got the same ones when my Zappos renewal came.
[orii6eq] (score 2, diepte 3 OP) they look big cos i was pressing them down w my feet lol
[orjbxef] (score 2, diepte 8) i’m glad you realized 😭😭 my feet hurt terribly the first year i worked here cuz i got a half size too big. get well fitting shoes it’ll change your life
[oriq09h] (score 2, diepte 1 OP) ughhh thats the worst, im sorry
[oripz6e] (score 2, diepte 1 OP) yea 3rd time working at amazon within the past few years and i always manage to wear the thinnest socks ever
[orn3w7n] (score 2, diepte 2) I only wear stance classic crew socks at work. I just buy them 3 at a time when I need to replace some. You want something with some cushion but not super soft.
[orj6yi8] (score 2, diepte 1 OP) bruhhhh where
[orozutf] (score 2, diepte 2) A private shipping company that ships only to AT&T stores, boxes of phones, tablets, chargers, and cases. Legit got lucky when I found it. 

After I got fired I applied everywhere online and on Craigslists.   
This job I got was posted on craigslist, most smaller private owned companies will still post on Craigslist, you might find you something similar. Benefits won’t be nothing compared to Amazon but most still give basic health ins.
[orjg32q] (score 2, diepte 0) Safety shoes are crap, they are going to destroy your feet. As soon as I left Amazon I got some walking shoes and my feet feel great at my new job. Free your feet!
[ormcf62] (score 2, diepte 0) Stretch. Especially if you water spider.  My feet are literal concrete after water spidering for almost 2 years straight. But if you don’t stretch you’ll have a terrible time lol.
[orhxo70] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[orikbhq] (score 1, diepte 0) You’re not alone, bud. I just took my shoes off and I have bubbles on my toes. Gotta put bandages on them so that they don’t burst.
[orjjb3s] (score 1, diepte 1) Also good shoe inserts. I don't work for Amazon but I am on my feet all day and a good pair of insoles made a world of difference.
[orp38x5] (score 1, diepte 3 OP) congrats to u man 😭
[orjlfwh] (score 1, diepte 0) Compression socks help some
[orjyv0q] (score 1, diepte 0) My safety shoes from God himself feet literally never hurt, most I get is general fatigue
[ork6lxp] (score 1, diepte 0) My nig toes went numb working those 12s. You want your shoes to be wide and loose anyway so idk why people are mentioning they may be too big. You don't want them form fitting or they'll compress your toes too much. Your toes are gonna be compressed either way if youre stationary standing like pick and stow. That shit sucked, worse as pit and induct and probably pack too.
[orkbsdz] (score 1, diepte 0) Get some spiked massage balls and roll your feet after work for 15 minutes. If you can’t find ones designed for feet, a spiked dog ball or dryer ball will work
[orl13qq] (score 1, diepte 0) Make sure you get your safety shoes a half size bigger than your street shoes.  Also if you go outside on your break, take your shoes off for that half hour.
[orn3w4l] (score 1, diepte 2 OP) boooohoo cry about it
[orlga0d] (score 1, diepte 0) Whenever I walk in the bathroom I always say " I already saw your feet man, can't hide it now" 😅
[ornjr0a] (score 1, diepte 0) Darn Tough makes work socks and they’re awesome.
[orqckql] (score 1, diepte 0) Take advantage of the free Protalus insoles from Zappos, they make a difference.  Get some good compression socks too.  I got some from crazycompression.com for a good price.
[orxwo81] (score 1, diepte 0) They’re a bit pricier but I purchased 2 pairs of Brunt Marin boots almost three years ago. One black pair and one brown pair… I still wear them, and they’re still comfortable! I have plantar fasciitis and most safety shoes wreck my feet. These are so comfortable I can wear them out and about too! I do need to buy new insoles, but after three years of damn near 60 hours a week, and wear and tear from damn near every single department, that’s not bad
[orjahcn] (score 0, diepte 6) you can’t flatten out the soles bro 😭 they’re too big
[oritjl2] (score 0, diepte 2) It’s all good. I appreciate you
[orjb8ha] (score -2, diepte 7 OP) ngl i jus put my foot next to them rn and they are def too big lmao but not by a lot >\_>
[orm38f5] (score -2, diepte 1) Fr people like this are the reason most of us have to work harder or get labor shares, we have people at my site that LITERALLY sit on the bathroom floor on their phones, like why would you want to hang out in a bathroom? People piss and crap all over, do your business and leave unless you’re trynna catch something, there’s an entire warehouse of hiding spots and y’all choose the most unsanitary place to “hide”, go find a easier job if working at the easiest job on the planet is too rough
[orja181] (score -3, diepte 5 OP) take a pair of ur shoes and step on them they will flatten out trust meeee THEYRE NOT THAT BIG 😭
[orl8scc] (score -3, diepte 0) What a wimp
[orj9uub] (score -5, diepte 4) nah those shoes are absolutely too big for your feet gang
[orikjsp] (score -7, diepte 4) Feet pics for proof?   
![gif](giphy|ckmhahaIFX19PHZiaC)

=== THREAD scwlx3 ===
SUBREDDIT: r/FASCAmazon
DATUM: 2022-01-26  SCORE: 12  REACTIES: 43
TITEL: Safety shoe mandate
POST (source_id=post):
My FC is going to mandate the safety shoes. For those of you who work at a site that mandate the safety shoes how do they enforce it? Do they walk around checking people’s shoes or something? Also are there people who don’t wear the safety shoes? Do they get in trouble? I have flat feet the the steal toe shoes really hurt my feet

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hu9axx4] (score 11, diepte 0) Just wear the toe covers for 2 weeks and like everything else, they will stop preaching about it and nobody will care anymore
[hu9cojc] (score 10, diepte 0) I work at an AMXL building so you would be pretty stupid to not wear them. Most people either where steel toe shoes or they put on the steel to covers the offer at the front of the building. It’s usually pretty obvious when someone isn’t wearing safety shoes or covers so they get called out pretty quick at my site
[hua3ckn] (score 10, diepte 0) Yeah those shitty steel toe Reebok sneakers gave me a literal bunion at 29 yrs old. I was wearing them when they were optional. Dr told me to switch to lightweight sneakers and I got ultra boosts and haven’t had an issue since. I don’t see how they can check all of our shoes. Seriously I have a specific pair of shoes that are working for my messed up feet and they want us to change them? Nah I’m good
[hu97jpp] (score 9, diepte 0) Get skechers safety shoes by marks. Doesn't hurt at all. I even wear them outside work sometimes. Aluminum toe are light.
[huac8gi] (score 9, diepte 0) First they grab a hammer.
[hua3668] (score 5, diepte 1) Some people have actual issues exacerbated by steel toes tho. Bunions etc. insoles rarely have anything to do with that
[hudvfkb] (score 5, diepte 0) At my FC they have people from safety stand near the entrance and look at your shoes . If your shoes don’t look like they are safety shoes then they will stop and ask you.
[hu98sf1] (score 4, diepte 1) I have those exact shoes and hate them.
[hu97dkx] (score 4, diepte 0) We have shoe covers so idk why they are wven saying this unless therre getting rid of those too
[hu9ohel] (score 4, diepte 0) Safety walks around and check randomly
[hua4gbl] (score 4, diepte 0) No one us going to step on the toes of every employee who works in the building.  It's the only way to check if your wearing them.
[huau6i0] (score 3, diepte 1) Yeah.. I would hope so. Could you imagine an XL box falling on your flexy nikes? Ooooooof!!!! But nothings worse than water spidering, not having the right shoes on and the pallet jack runs over your foot. 🤡
[huatxoj] (score 3, diepte 1) OH MY GOD. I wore them ONCE. People said “break them in!” I’m like no. A GOOD pair of SNEAKERS don’t need to be “broken” in. I purchased a pair of dr martens and will never go back. They are heavier than a pot of sneakers but a lot more comfortable.
[huatsm2] (score 3, diepte 2) Not on the ones I am currently wearing, I just looked for some kind of identification.
[huaaxei] (score 3, diepte 0) It’s required at my FC but they sometimes enforce it. They at remind us every morning to make sure we have it
[huati45] (score 2, diepte 1) Uhhh u do know safety shoes have a little symbol that is visible usually a green or yellow triangle sometimes a blue square depending on the material used
[hudmpqt] (score 2, diepte 2) Huh. Wonder where that's standard. My composite toe boots definitely don't have any markings like that
[huw3bk1] (score 2, diepte 3) And I wonder if it can be, er, reproduced.
[huw38fj] (score 2, diepte 1) And that violates social distancing/COVID protocol. That's gonna be the first thing out of my mouth if they try that. Nobody but my bf gets within 4 feet of me. Fuck that.
[huaru1a] (score 2, diepte 0) Composite toes are better, visit a red wings store. They should guide you better. Also you have to have the right 5ype of socks. Otherwise, the damage to your feet is a lot. Last part is eating. If you don't maintain. Enough calories, it will take months to fix if possible any damage that occurs. Pain in toes, sensitivity in legs, when putting socks etc. I typically have 2 to 3 pairs at any given time. The reason is that I walk alot, but am on the construction side now. The concert floor, is typically the reason why, so much shock damage occurs.
[huw5gq0] (score 2, diepte 2) The socks s typically 100 percent cotton, with less elasticity.  If you go to a red wings store (they are everywhere)  they can not only tell you the right size shoe that you should have (they have a machine fitting for that), but also the recommended socks to use. I typically go to Walmart and look through the construction 🚧 inventory they have, and found some work socks there. So far though the pairs of socks I bought from red wings are a whole lot better than Walmart. Reviews on Amazon may help to figure what to buy, but first I would try to get fitted. Reason why it's free, and enough Research, saves headaches of wasting money later.
[hubt47i] (score 2, diepte 0) They told us yesterday that they're gonna roll it out slowly. During the grace period, if you show up without your safety shoes, they'll give you those clown-ass, steel toe slip-ons to put over your shoes. After the grace period ends and you're still not wearing them, it'll be documented. if you continue not to wear them, eventually they’re gonna fire you.
[hu90kfe] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[hu92lpt] (score 1, diepte 0) Yes they will check up. See the other posts with photos of what some had to wear. Second the shows aren’t steel toe they are composite. Get the timberland pro low cut. Don’t assume all safety shoes are the same
[hu95o2c] (score 1, diepte 0) Get good inserts and cushiony socks it will help a ton. Also the shoes will eventually feel a lot better after you’ve broken them in from wearing them a couple of weeks.
[huchbv7] (score 1, diepte 2) I used to Water Spider, wore these dumb safety shoes every shift, and would get the squared part of the pallet jack to smash me right under the steel plate (usually because someone with no weight cut off a person with weight) fucking hurt every time. I got to the point I wouldn’t be quiet in pain anymore, and would as loudly as I could scream out something (usually a string of expletives) and startle the fuck out of everybody in 100 ft, but people gave me room after that when they saw me coming with weight.
[huw3ona] (score 1, diepte 3) Or get an accomodation.
[hux1nty] (score 1, diepte 4) Let me know how that works out for you 😂
[huxswgr] (score 1, diepte 5) We'll see. I don't spend much of my shift around super heavy stuff, and most of the tasks I do don't require that I haul pallets or anything else. I am older, and work in returns and fraud. I'm about as likely to get hurt there as someone in HR.
[huzyzt2] (score 1, diepte 6) Yeah, I just got promoted, and frankly I don't care. I hope your little doctor game works out for you. Doesn't effect me either way  😜
[hv03bth] (score 1, diepte 7) I don't know what your promotion has to do with any of this, but for your information, my seeking accommodations isn't a game; it is yet another attempt on my part to survive a mentally and physically challenging workplace. I'm pushing 60, made some questionable choices as a younger person, and am unable to find any sort of menial manual labor job that pays close to what this one does, so please don't tell me to leave if I don't like or can't hack it. I'm stuck here.

If your promotion involves managing other humans (some do not), here's hoping that you can exercise more compassion and breadth of mind than you have here. Otherwise, congratulations.
[huw3m84] (score 1, diepte 1) Brand name?
[hux1i9s] (score 1, diepte 2) Inocep Heat Formable Orthotic Insoles
[hua0n0o] (score 1, diepte 0) I have to get box toe steel toes. They seem to be harder to find but are higher up and dont cram toes together
[huw3kbc] (score 1, diepte 2) What Doc Martens? I wore Docs for 30 years until my bunions got so big I had to start wearing regular stretchy Skechers.
[hudxx1d] (score 1, diepte 3) your site safety team should give you this little clip.. I just went through it. I told them I didn't want to put it on, they said I had to. so it would be easy to identify that I was wearing the safety shoes
[huw31as] (score 1, diepte 1) Can you elaborate about the socks? Second time I've heard this
[hub5gh7] (score 1, diepte 0) Safety is supposed to check.  It’s a level three safety violation for not wearing them.   (I got a verbal warning)
[huzu2m6] (score 1, diepte 1) I'll win that unemployment claim since I cannot order them still. I can't get the otp it's not showing up In my email at all.
[hu90xsk] (score 0, diepte 0) No. It’s don’t have to. I have what I have my sneakers instead order that one but up to you if you want to. Also, they don’t check up on your shoes at all.
[hu9u8jd] (score -1, diepte 0) You can buy insoles, and you get what you pay for. "But mah feet hurt!" is an excuse.

My feet were killing me until I finally found good insoles (I bought the kind that you put in the oven for 6 minutes then put in your shoes and walk around for a few minutes). They were like 40 bucks. You can decide on your own how much you're worth to yourself.
[hua68of] (score -3, diepte 2) Then see a doctor, or find another job. The reality is, we have to wear them. People can whine and complain, or they can see a problem and find a solution from among the many easy ones available.

=== THREAD wq9gau ===
SUBREDDIT: r/army
DATUM: 2022-08-16  SCORE: 14  REACTIES: 43
TITEL: plantar fasciitis
POST (source_id=post):
Im in AIT and have had a bad case of plantar fasciitis since week 4 of basic training. I can no longer run, jog, walk, or stand without my foot feeling broken for a couple days afterwards. My question is, will I eventually get discharged, etc if my superiors (later down the line) see I cant run or even ruck at a 25min pace? Ive tried a few exercises to treat my condition but get discouraged after a few days because the pain seems to increase. 
Im quite bummed about this, i was in pretty decent shape and had a positive outlook on things before the army (and during basic training when I didnt have this problem). Now I feel like im not really earning my pay, or carrying my weight; I almost want to quit altogether because of this alone. Im supposed to go to airborne school after AIT, but I dont know if that would help me recover. I wanted to do SFAS, or something of the sort, and was totally willing to train myself up to their standard.
Can all this have come from the boots we're issued at basic?
I dont know what to do. I apreciate any comments or advice.


EDIT: 5 comments in, and I'm noticing there's PLENTY of things I havent tried yet. THANK YOU BATTLE BUDDIES!!

EDIT 2: Superfeet PF insoles are definitely helpful, but I'm not quite there yet... TMC people also said I had to wait 'till the end of AIT to see a podiatrist...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ikl86bg] (score 17, diepte 0) There are treatments for this.  A proper insert in my boots or shoes helped me out a lot
[ikl9jl1] (score 12, diepte 0) Lots of calves stretching before and after any kind of run or ruck
[ikla011] (score 9, diepte 1 OP) I have inserts but they only relieve the pain for a while... they do feel very comfortable
[iklpu62] (score 9, diepte 2) More important than stretching is strengthening. Lots of calf raises. Start double leg then move to single leg. 

Weak calves and feet are a root cause of many running injuries. I’ve had too many needless calf strains, plantar fasciitis, and shin splints over the years.
[iklcmqt] (score 8, diepte 0) Plantar Fasciitis is completely, 100% treatable.  Even severe cases.  You need time to heal, stretch, and build-up stabilizing muscles.  Proper inserts will help like heal dampeners, OTS like Superfeet, etc.
[iklavi6] (score 7, diepte 1 OP) I noticed just last week that the calf stretches make a big difference. Definitely will do more of these
[iklcf4k] (score 7, diepte 0) It’s pretty common and treatable, your career isn’t over. You can always go to sick call too, get more info on stretching and maybe some night splints that help. Good news is it does get better. Bad news is you have to be consistent and it can take 6 or more months. And yes, I would try other boots or at least inserts.
[ikm9286] (score 5, diepte 1) This. I had PF for about a week as a teenager before I found out about taping for it. It was gone within 3 days. I have also seen it work for other people after I showed it to them. 
The only time I haven't seen it work was after some had been dealing with it for nearly 10 years. They had so mich scar tissue built up they had to undergo some weird sonic treatment that put them on a 9 month profile. They were back to 100% after that though.
Since I learned about it as a teenager though, I haven't met anyone else that was aware of it.

Basically start at the inside ball of your foot, then go across your foot, around your heel, and back to the other side of your foot. Do that a few times and then wrap another piece around your arch a few times. It feels so good right away.
OP, if you can't find anyone that can help you, send me a DM and I can try to give you more specific instructions if you need it.
[iklj8en] (score 4, diepte 0) Dude it’s plantar fasciitis, it fucking hurts, you need to heal and recover. We have all had it and you literally can’t walk on it, it fucking sucks. You need rest hopefully the docs get you that. It’s also not your fault or you aren’t in good shape.
[iklrpf9] (score 4, diepte 0) If you can, talk to an athletic trainer or anyone who knows how to apply KT tape. I had PF really bad, got tape put on and it went away within a day. It just stretched the muscle just right. Kept it on for maybe a month and now haven't had any problems in over a year.
[iklaanp] (score 3, diepte 2) Invest in good ones, not those $12.99 in Walmart. Make sure everything is documented
[ikl9ofi] (score 3, diepte 0) proper inserts for shoes and boots and extra stretching will help a lot.  it takes time. 

Do yourself a huge favor.  go get a pair of Oofos sandals. You are gonna love them.
[iklcmmd] (score 3, diepte 0) Don't lose hope dude. We've been in that very spot and it felt impossible, some people will think you are a shitbag because you are hurt, but ignore them. I tell you what I tell my hopeless self 3 years ago "Fuck man, if only you could see yourself now"

You'll need inserts specifically get these https://www.superfeet.com/en-us/run-pain-relief

Only inserts you'll ever need. As soon as you get them, ease into running while doing stretching/foam rolling/icing(if possible) after each run.
[iklfsl1] (score 3, diepte 2) You need to see a podiatrist, and if they aren't getting you into a stretching and resistance training regime involving large rubber bands and other very precise movements that remind me of yoga, then you aren't getting the right treatment.

You can even verify what they say is bullshit or not because PF is a very, very common ailment and there are tons of videos on YT about regimes to follow.  But you need to see a doctor to get it all on record first.
[ikmphqp] (score 2, diepte 2) Don't buy them. The army can issue you them.
[ikla2op] (score 2, diepte 1 OP) Okay. i havent done much icing so Ill try this.
[iklcgv5] (score 2, diepte 2) Yeah there's a ton of them on YouTube, it's a chore but I stretch them whenever I can. First thing when I wake up, before and after physical activity and before bed. And remember it takes time to heal, a band with microscopic tears, and it can retear if one day you go all out without stretching and warming up properly. 
Also find the right pair of shoes for running and cushion insoles for your boots
[iklbygg] (score 2, diepte 2) never.  I am 50ish and if my lazy ass does to much and dont stretch or wear the right footwear it will creep back in on me. They did it before the army so its not their fault. I knew i had flat feet when i joined.  It was caught at meps but the dude next to me in line stepped back thinking the dr pointed at him and i didnt move and nobody said shit to me. 

When it flares up and gets bad it can take a month plus of stretching and limited use for them heal back up.  When i left rip ( a long time ago) they were bad.  45 days or so later when i got to a new unit they were better again  if i kept doing the things i am supposed to do
[ikldlc7] (score 2, diepte 1 OP) Thank you for your advice. This is reassuring!
[ikm7605] (score 2, diepte 2) Green super feet cured me.  I wear them in everything now.  They’re just $40, which sucks.
[ikledr1] (score 2, diepte 0) I’ve been dealing with PF for over a year now and I feel the frustration you’re in. I’ve tried custom inserts, physical therapy, night splints (they suck), and most recently shockwave surgery. I still have lots of pain…

There’s really only two things left that can be done for me at this point; Platelet Rich Plasma injections (which I’m getting done in two weeks), and a plantar release (which I will refuse and just take the permanent profile). I’m confident I will eventually get better but be prepared it may be a long road to recovery. In the meantime lots and lots of stretching and always wear good arch supports. Best of luck!
[ikltw51] (score 2, diepte 1 OP) Thank you for your response and understanding. Maybe you could benefit from some advice in the comments? Thats what im worried about... the long recovery. And every time i reach a stable state, theres some PT session that brings me right back to square 1. Best of luck to you as well! Ill come back to this post when I make improvements or discover something. Cheers.
[iklh27j] (score 2, diepte 0) Better boots, better fitting boots, better insoles, role bottom of feet out with a dedicated roller or shaving cream bottle. Stretching didn’t really do shit for me since you can’t really seriously stretch the bottom of your foot. Also same thing for running shoes as for boots, other than that, get tougher feet, and get off them or rest them as much as possible. Significantly longer than usual standing is what really causes that, other than just gonna have to work through it for a few weeks
[ikluwgn] (score 2, diepte 1 OP) Yes. It does hurt a fuckload. I apreciate your sympathy.

Yes, in fact, i was wondering if i havent gotten slightly out of shape (basic training was somehwere 30% as hard as my workouts back home) and from that developed PF, now holding me back from getting into shape again...
[iklsyko] (score 2, diepte 1 OP) Wow! This sounds pretty intense. I dont know if the our battalion athletic trainer would have this tape, but I ll make sure to ask, along with ankle splints and stability exercises.. cheers, Forward-Astronomer58!
[iklt2lk] (score 2, diepte 2) If they are any athletic trainer they will. Good luck!
[ikm8sz8] (score 2, diepte 1) I'll agree that doing some self-care helps a LOT too.  I used a tennis ball when I developed it in both feet at NTC (fun!).  Just roll the tennis ball along the arches of your feet, then the heel, then the ball.  Bro, that shit felt sooooo good and definitely helped get me back to running.
[ikmbmw9] (score 2, diepte 0) Use a massage machine to hit the muscle on the thigh starting from above the knee. Find a long muscle that run on is About three fingers away from the middle of the knee. Then use the machine or hand the rub till you get to the hip. YouTube it if this is to confusing. Do it for 60 secs  for a few day and you should be good... I know it's the bottom of the foot that hurts just trust me.
[ikmtyo7] (score 2, diepte 0) I just got surgery for this, try using some custom inserts and change up the shoes for dedicated running shoes. Record if it keeps being persistent, try icing your foot as much as you can. Hopefully it’s not too bad since the surgery recovery sucks as of now lol
[ikm41w1] (score 1, diepte 3) Agree - my reco is fulton insoles - way better than anything else out there (even custom!!)
[ikl8q8t] (score 1, diepte 0) Inserts work wonders.  Also, if you can get access to a frozen bottle of water, roll that from your heel to the ball of your foot for 15 minutes or so.
[iklb1xw] (score 1, diepte 1 OP) Okay. How long did you take to recover if you dont mind my asking?

Ill check the sandals out, thanks.
[ikludbq] (score 1, diepte 1 OP) Definitely getting better boots asap. Yes. The standing. That is the problem. The standing in line for chow. Parade rest. And throbbing foot.

Appreciate the advice!
[iknq7m1] (score 1, diepte 2 OP) Okay. Ill probably ask about this tomorrow... and order insoles + Oofos sandals. Maybe a lacrosse ball... freeze a water bottle, and find good stretches. This hopefully will mitigate the tearing.

Ill come back here if necessary. Thank you for your help.
[in7kdzw] (score 1, diepte 1 OP) I have ordered some KT tape since the TMC says they themselves cannot do it...

[https://www.youtube.com/watch?v=WTSOQg680mc](https://www.youtube.com/watch?v=WTSOQg680mc)

[https://www.youtube.com/watch?v=Ge\_K98lmUJc&t=2s](https://www.youtube.com/watch?v=Ge_K98lmUJc&t=2s)

do these tutorials correspond with the way you had your foot taped?
[in7kkyu] (score 1, diepte 2) The first one yes, but I never had that 3rd strip (the pink one). Only the first two and it worked for me.
[iklsyqs] (score 1, diepte 0) I’ve dealt with it for 8 years and I’m still in. Got a profile initially and didn’t know how to deal with it at first. You’ll figure it out. Try some different insoles and listen to your body.
[iklvjhl] (score 1, diepte 1 OP) Roger. How did you manage over the years? What about during FTXs, PT, etc? Im going to order the Superfeet insoles and see how those go. Thanks for the comment!
[ikn6qy8] (score 1, diepte 2) I bought insoles for boots and running shoes. I tried multiple brands over the years. Avoid shoes with no support, like flip flops for anything longer than a few minutes. I learned my body’s limit with running over the years and rarely have a problem with it now. Also helps to loose some weight if you’re a little heavy.
[iklwiw1] (score 1, diepte 0) Yea.   Stretch is a must.  But also warmup those legs before stretching too.
[iklwx9g] (score 1, diepte 0) Also massage the bottom of your feet. Use a lacrosse ball or theragun. It worked wonders for me
[iklzxjy] (score 1, diepte 0) 100% disability…go!
[iknjav6] (score 1, diepte 0) My dude freeze yourself a water bottle. Stand on it and roll it back-and-forth under your feet frequently multiple times a day.

=== THREAD 4w28z3 ===
SUBREDDIT: r/diabetes
DATUM: 2016-08-04  SCORE: 16  REACTIES: 43
TITEL: How do YOU moisturize your feet?
POST (source_id=post):
T1D for 19 years, started developing super painful open/almost bleeding cracks along the bottom half of my heel.

My podiatrist told me it's really common in most people, but that it occurs much more often in diabetics. I mean.. I always knew diabetics had feet issues, but I always thought it was circulation related!

Anywho, here I am, at age 26, putting antibiotic cream on my feet, then wrapping them in plastic wrap, then shoving that mess into a sock..

Is there an easier way to do this? How do you, personally, go about moisturizing?!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d63nixr] (score 11, diepte 0) This is a thing? Never knew. Being on this sub makes me think I'm going to wake up one day with fucked up feet and a nonfunctional dick.
[d63svti] (score 10, diepte 1) Same and I don't even have one.
[d63ga8b] (score 6, diepte 0) I had this. I don't mean to be snarky but it got better when my blood Sugars improved. I use Burts bees coconut foot cream and get a pedicure once a month. It's definitely a luxury and expensive to do so but I honestly think it helps me keep my feet well taken care of...
[d63eqk0] (score 5, diepte 0) Pumice stone in the shower and then before bed I put eucalyptus lotion on my feet and then put socks on right after. Pedicures help too, I just bring my own tools.
[d63dtbq] (score 4, diepte 0) That.

Sounds.

Unpleasant.
[d63dwpd] (score 4, diepte 1 OP) It's incredibly unpleasant, and even more unattractive 😭
[d63j7ld] (score 4, diepte 0) I don't, but I've never had circulation issues. I credit my high activity level for that. My A1C isn't as low as I'd like but working out at least 5 days a week has helped me avoid complications.
[d63tih1] (score 3, diepte 2) Lol, I have neuropathy, so I don't feel much on my feet.
[d63r876] (score 3, diepte 1 OP) That's definitely not snarky :) I just gotta try harder... After 19 years. What's your a1c?
[d64j6wu] (score 3, diepte 2) I'm so sorry to hear that. That's as nonfunctional as it gets :/
[d63j623] (score 2, diepte 1) Yes, definitely bring your own tools and make sure they sanitize the tubs after every use.  If you shave your legs, don't for st least a couple of days before you go.  Even careful shaving creates tiny abrasions in the skin that can make you more prone to infection.
[d63tu8f] (score 2, diepte 2) Now I'm down to a 6.7 not amazing but better than I was. I used to be around a 9 while I was in college and that's when I had problems with my feet.  I've been diabetic for 13 years now and I just got serious about it the last 5 or so. :/
[d63tjsw] (score 2, diepte 1 OP) Am I missing something here...?
[d63whf0] (score 2, diepte 2) HBO's The Night Of. John Turturro plays a lawyer with severe psoriasis on his feet.  He has to cover his feet in crisco and wrap plastic wrap around them.
[d63e3c2] (score 1, diepte 0) My podiatrist wrote a prescription for a compounded cream I had to apply, then sleep with cotton socks on.  It helped a decent bit.
[d63tbk1] (score 1, diepte 1) I would probably lose my shit. First, creamy feet in cotton socks? I'm shuttering thinking about how annoying that'd make me feel, but then to try to sleep like that? Gross.
[d63vlfl] (score 1, diepte 2 OP) Lol that's what I'm doing..  Only wrapping them in plastic wrap too v_v
[d63f5ys] (score 1, diepte 0) Kerasal, if that doesn't work it's time to see a doctor.
[d63ft3w] (score 1, diepte 0) I use a chemical exfoliant 2-3 times a week (Stridex pads are cheap and easy to use), followed by a thick cream like Aquaphor or Freeman's overnight foot cream and then cotton socks.  My feet have never been softer and I don't have to physically exfoliate with a pumice stone or scrubs anymore.
[d63ijjc] (score 1, diepte 0) I use Cetaphil cream on my whole body every day (I live in Utah where it's very dry), and pay special attention to my feet/heels. Seems to work most of the time although they do get a little crackly in the summer when I wear flip flops all the time.
[d63t9g4] (score 1, diepte 1) I think we're exactly the same. I just can't get my a1c under 7 (it's close but the best it's ever been is 6.8 one time, then always 7.2 or 7.4) but I exercise every weekday morning except Weds and run on average 3-5 miles every Sat morning. I think that keeps everything working "normally" for now. Without that my a1c would probably be more around 8, I'd imagine.
[d63j7rl] (score 1, diepte 0) Cutemol works best for me, but any emollient cream should help.  I apply it morning and night and work on preventing any calluses from building up.  I use an Amope Pedi Perfect, but I wouldn't recommend that if you have any open wounds (or neuropathy).... but trying to keep the calluses from getting bad with just never worked well enough for me.
[d6406dv] (score 1, diepte 2) You don't have feet? :p
[d63sc4r] (score 1, diepte 0) I use this stuff and it works pretty well. The tube lasts a while too because you only need a little bit daily.

http://www.neutrogena.com/product/mobile/foot+cream.do
[d63t5o7] (score 1, diepte 0) I slather my feet in olive oil, then put socks on before I go to bed. Works great, all natural and cheap.
[d63tk24] (score 1, diepte 1 OP) Does that not super leak through your socks?!
[d63vnpj] (score 1, diepte 2) The first time I did it I was expecting it too, but it doesn't. I use a little less than a tablespoon of oil per foot and pop the socks on. No greasy spots on my furniture, floors or sheets.
[d63xant] (score 1, diepte 2) I do the sock thing too, but with unrefined shea butter. Very moisturizing and also very healing!
[d63x0ti] (score 1, diepte 3 OP) Oh lol.. I feel crisco would help a lot, but not with an open sore <_<
[d63v00d] (score 1, diepte 0) just put a lotion on the feet and it should be fine
[d63vfvh] (score 1, diepte 0) I'm obsessed with foot products/moisturizers, though my feet look like a callused mess (thank you, nursing and my constant need to be on my feet doing something). I found that Gold Bond's diabetic foot cream is really good for when I need an intensive moisturizer -many of the callus remover creams that I have contain dimethicone (a silicone-based lubricant), and the Gold Bond foot cream has the highest percentage of dimethicone that I have found (3% dimethicone vs 1% in the callus removers). I also like their regular diabetic lotion for when I still need something intense but not as intense as the foot lotion.
[d63zy41] (score 1, diepte 0) All of the women in my family have rough, dry, cracked heels, so we have tried everything.

The winner:
https://www.amazon.com/COLOPLAST-CORPORATION-Atrac-Tain-Moisturizing-Cream/dp/B003TXVZRM  THIS. STUFF. ROCKS.

If you have open cracks, mix a little tea tree oil in it for anti-bacterial awesomeness.

Also it's worth checking to see if you may have moccasin-style athlete's foot (although your doctor probably checked for that).
[d6428do] (score 1, diepte 0) While we're on foot care, start getting a lacrosse ball and roll out the soles of your feet. One, they're probably tight and it'll hurt like the devil. Two, it helps with circulation.
[d645uo7] (score 1, diepte 0) Eucerin has a foot cream that's great.  If I get a cracked that's particularly painful, I'll put a bandage on it that's made for foot blisters during the day. They're cushioned so they make walking on it less painful.
[d646civ] (score 1, diepte 0) You can actually get special socks to help with this like https://www.amazon.com/Soft-Touch-Premium-Moisturizing-Socks/dp/B01GU41LHK/ref=zg_bs_390141011_12
[d64kmfa] (score 1, diepte 0) I rarely do anything but sometimes I get dry feet in the winter. For that I use [O'Keeffe's](https://www.amazon.com/OKeeffes-Healthy-Feet-Cream-3-2oz/dp/B0002QB9NE) before bed. I go through their hand cream much faster, but I also deal with cardboard boxes at work so it dries my hands out much faster.
[d64pbte] (score 1, diepte 0) I exfoliate with a loofah sponge. It's not as harsh. I used Eucerin and Aquaphor to get them in better shape, but now use a lighter cream. I can't wear socks in this warm weather, it kicks my neuropathy and my feet hurt and swell.
[d64sd9q] (score 1, diepte 0) I really don't. I'm the worst diabetic in this regard. Things on my feet make me really angry, so my feet are dirty and barefoot a lot of the time. Walking the dog? Who needs shoes!? 

I do attribute my good skin to washing with tea tree oil soap every day. Over the years I'd start to get dry skin on my heels, or would inevitably injure myself and it just kind of... goes away. Of course if my blood sugar is weird it takes longer to heal, but never escalates. My grandpa uses both the soap and the lotion and also has never had any long term feet or general skin issues, and his neuropathy makes healing really hard for him.
[d64zswm] (score 1, diepte 0) After each shower I rub in lotion and then put on socks. I wear the socks all the time.  Doctor said another reason for rubbing in the lotion is to check for sores on areas of my feet that I can't see.
[d63ei7v] (score 0, diepte 0) Use Beeswax.
[d63t71e] (score -2, diepte 0) Are you, by chance, a lawyer representing a muslim college student charged with first degree murder?

