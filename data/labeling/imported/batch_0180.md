# Label-batch batch_0180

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
Schrijf het resultaat naar `batch_0180.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 62zzh2, 1g2gjd7, 1o6jnib, 1h0g9j9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 62zzh2 ===
SUBREDDIT: r/pharmacy
DATUM: 2017-04-02  SCORE: 35  REACTIES: 56
TITEL: What shoes for retail pharmacy? Looking for specific models ( Ecco, Clarks...etc).
POST (source_id=post):
Hi,

I'm a male who stands for 9 hours straight in a retail pharmacy job. My biggest issue is heel pain with dress shoes because of the raised heel in a dress(ier) shoe (pharmacy doesn't allow sneakers). I've read a number of threads about shoes saying Clarks, Ecco and Rockports were good shoes. What I was wondering what specific model you recommend since you can't get a sense of what they'll feel like after 6 hours when trying them on in store for five minutes? Something like the ecco helsinki slipons? Clarks Unstructured line? Any others?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dfqg1of] (score 40, diepte 0) Yeezy 350 Boost
[dfr0kih] (score 14, diepte 0) i wear asics runners.

stores that insist you wear dress shoes are just uptight assholes.  your feet can't survive long-term if you're standing in dress shoes all day.  fuck asthetics, go with function.  our store dress code is absolutely fine with black runners - after all which patients actually stare at your feet when you're behind the counter most of the time?
[dfqpqt0] (score 11, diepte 0) I like the shoe suggestions in here, I also really like wearing compression socks for those long shifts. Makes your legs and feet feel amazing later in the day.
[dfqwhlp] (score 6, diepte 2) They're the canvas ones. I put a link above. They look a little like boat shoes. Not the fugly regular crock things.
[dfqubro] (score 5, diepte 3) I don't wear them outside my house haha, I stick to oxfords with insoles at work
[dfqey3d] (score 5, diepte 0) Ecco's were a life saver for me. Not cheap but mine have lasted around 2 years of daily use.
[dfr11fm] (score 5, diepte 1) 🌊🌊🌊
[dfr2unp] (score 4, diepte 0) I suffered with heel pain and eventually numbness in my large toe from standing so long in dress shoes. My doctor told me to buy a "zero-drop" shoe- meaning it does not have a raised heel. A brand called Altra exclusively makes zero-drop shoes. They've been amazing for me. [These](https://www.altrarunning.com/men/desert-boot) could certainly pass for dress shoes. I wear the "Everyday Instinct." They probably won't pass as dress shoes and they're somewhat goofy looking, but damn are they comfortable. Zero heel pain. Good luck.
[dfqi2m2] (score 3, diepte 0) Cole Hann has some extremely high quality shoes with support. Then go to Walmart and use the Dr scholls custom inserts machine. 

You'll likely spend $300 or so but if your working 40 hours a week it will be well worth the investment plus the shoes are so much higher quality than the brands you  later that they will last much much longer.
[dfr3thk] (score 3, diepte 0) Cole Haan ZeroGrand
[dfqua12] (score 2, diepte 2) Do customers see your feet at your pharmacy?
[dfqkqa9] (score 2, diepte 0) Dansko clogs, open or closed heel doesn't make a difference. If you do choose to try these know that they don't feel cushy or soft on your soles so wear thick comfy socks. What they are good for is your arches and knees and posture for Long shifts. If you just want comfy and soft yeezys or just ultraboosts.
[dfr7axt] (score 2, diepte 1) Haan**.    But agreed.  

I wear prescription orthotics in most running shoes.  2 day conference one weekend and a night of wedding dancing the next in the Cole Haan ZeroGrand and zero foot pain or issues.  I got the ones that are like $100-ish from Amazon; fit is TTS.
[dfqai1e] (score 1, diepte 0) Do you guys get the scholl  there? 
I wear ecco dress shoes to work. And for me it helped with  scholl rubber soles.
[dfqcq84] (score 1, diepte 0) My boss wears Crocs like [these](http://www.crocs.com/c/men/footwear/dress-shoes) for his 10 hr shifts.
[dfqyno8] (score 1, diepte 1) Ecco's are great.  Super comfy and nice looking.  Good for walking and standing all day.
[djjzoac] (score 1, diepte 1) We sell yeezyboost350v2 only us$120 now and freeshipping from pkfactory. Pls add my instagram account:( pkfactoryru) or whatsapp:(+8617081421916) or wechat微信号:(pkfactory) . you will see PKfactory update yeezyboost, adidas shoes,nike shoes,nikefootball,adidasfootball,jordanshoes,nikemax, eccoshoes,carfootwear,clothing everyday,PK factory directly sale to set up long-term cooperate. pls review Our web: http://www.pkfactory.ru/ http://www.pkfactory.ru/Yeezy--350-V2-boost-zebra-basf-s138.html http://www.pkfactory.ru/Latest-Yeezy-350-V2-boost-zebra-basf-s156.html
[dfqfo0a] (score 1, diepte 0) Birkenstock shoes (closed heel) did wonders for me.
[dfqm0d0] (score 1, diepte 1) I was coming here to suggest Birkenstocks. Buddy of mine wears clogs and stands on his feet all day. Says they're always comfy.
[dfr007z] (score 1, diepte 1) And here I thought I was the only one that actually did that
[dfqhqo2] (score 1, diepte 0) I just buy gel inserts for my shoes and its been working wonders for years now.
[dfqp069] (score 1, diepte 1) I honestly think the Dr scholls are a waste of money, they're too squishy and don't provide enough support. They feel great, but my feet still hurt after 8 hours.
[dfqqtra] (score 1, diepte 2) The custom inserts that are like $50?

Normal ones I agree but those custom one worked great for me
[dfr2dsi] (score 1, diepte 3) My podiatrist recommends ProStep insoles.

Of course, he's treating me for plantar fasciitis, Achilles tendonitis, and a heel spur. And I cannot wear cute shoes right now, either. Which pisses me right off.

But, that's his recommendation. $25/pair. I get them at one of our local independents.
[dfqpov4] (score 1, diepte 0) If your PiC or store manager doesn't care, rock some Adidas Ultra Boosts like I do
Saves my wide ass feet from fatigue lol
It does set in if you're running all over the place though.

But otherwise I heard that the dress shoe brand that Nike owns is pretty good (Rockport?)
[dftize5] (score 1, diepte 1) I second this. I've tried just about every shoe brand, but it wasn't until I started wearing compression socks that my legs stopped aching.
[dfwf5xx] (score 1, diepte 2) What pressure rating did you get? Like in terms of mmHg
[dfqz6i2] (score 1, diepte 0) Johnston and Murphy with the trampoline sole system. I bought two pairs of shoes when I graduated. I get them resoled every year. Still look new with proper care and standing for 12 hours is fine.
[dfr4sp0] (score 1, diepte 1) Holla atta playa! I'm rocking those Asics too. No supervisor had ever said a word about it.
[dfr8au0] (score 1, diepte 2) lol the only time i ever wore dress shoes is when i started this job 3 years ago.  after seeing everyone else rocking runners, i ditched them and wore runners since.
[djjznd4] (score 1, diepte 3) We sell yeezyboost350v2 only us$120 now and freeshipping from pkfactory. Pls add my instagram account:( pkfactoryru) or whatsapp:(+8617081421916) or wechat微信号:(pkfactory) . you will see PKfactory update yeezyboost, adidas shoes,nike shoes,nikefootball,adidasfootball,jordanshoes,nikemax, eccoshoes,carfootwear,clothing everyday,PK factory directly sale to set up long-term cooperate. pls review Our web: http://www.pkfactory.ru/ http://www.pkfactory.ru/Yeezy--350-V2-boost-zebra-basf-s138.html http://www.pkfactory.ru/Latest-Yeezy-350-V2-boost-zebra-basf-s156.html
[dfr5qa5] (score 1, diepte 1) I would always go to running store that was extremely picky on what shoes they recommended. You like a pair and they would bring out 3 others like it. Best investments I've ever made.
[dfr26m3] (score 1, diepte 0) I gave up on dress shoes. I have a pair of black and a pair of brown Nike Janoskis. They are great. I've been rocking them for about 2 years now and they are still going strong.
[dfr2i3t] (score 1, diepte 0) Rockports
[dfsehop] (score 1, diepte 2) yeah my arches slightly collapse so even with decently cushioned runners, the top of my feet get super achy and painful after a long day of standing.  with custom orthotics, that has gotten so much better.  it's not cheap, but definitely worth looking into if shoes hasn't fixed your foot issues.
[dfr8yp7] (score 1, diepte 0) adidas ultraboost
[dfrb7ay] (score 1, diepte 0) Born
[dfrcjzg] (score 1, diepte 0) I have a couple of Sanitas clogs I like to wear. If it's not wet outside I'll wear one of my Nike Airs or Free Runs. Once in a while I'll take out my LLBean boots with inserts (I use Super Feet).
[djjzouk] (score 1, diepte 1) We sell yeezyboost350v2 only us$120 now and freeshipping from pkfactory. Pls add my instagram account:( pkfactoryru) or whatsapp:(+8617081421916) or wechat微信号:(pkfactory) . you will see PKfactory update yeezyboost, adidas shoes,nike shoes,nikefootball,adidasfootball,jordanshoes,nikemax, eccoshoes,carfootwear,clothing everyday,PK factory directly sale to set up long-term cooperate. pls review Our web: http://www.pkfactory.ru/ http://www.pkfactory.ru/Yeezy--350-V2-boost-zebra-basf-s138.html http://www.pkfactory.ru/Latest-Yeezy-350-V2-boost-zebra-basf-s156.html
[dl9faro] (score 1, diepte 2) Go away. Jeezy
[dfrof8u] (score 1, diepte 0) Johnston Murphy's. Look good and are comfortable.
[dfrofvt] (score 1, diepte 0) I wear Clark's,  I probably wouldn't suggest the full dress styles but the casual dressy Oxfords.
[dfrpdtc] (score 1, diepte 0) I recently started wearing mizuno wave runners and those work great for me
[dfs8eva] (score 1, diepte 0) I also wear Asics running shoes.  I found a style that was comfortable for me and bought 2 pairs.  I alternate pairs daily giving the padding some time to expand.  Granted my place of employment is 10k sq ft so i do more walking than standing.
[dft792l] (score 1, diepte 0) SAS. San Antonio Shoes. need to be fitted, but best $240 I ever spent. 14 hr. days verified.
[dfu600g] (score 1, diepte 0) If you don't buy yourself enough good quality compression socks (10-20mmHg is ideal IMHO) to get through a full work schedule, you're shooting yourself in the foot. I don't know about men's compression socks, but I actually bought my women's compression socks from Preggers and never looked back.
[djjzn3m] (score 1, diepte 0) We sell yeezyboost350v2 only us$120 now and freeshipping from pkfactory. Pls add my instagram account:( pkfactoryru) or whatsapp:(+8617081421916) or wechat微信号:(pkfactory) . you will see PKfactory update yeezyboost, adidas shoes,nike shoes,nikefootball,adidasfootball,jordanshoes,nikemax, eccoshoes,carfootwear,clothing everyday,PK factory directly sale to set up long-term cooperate. pls review Our web: http://www.pkfactory.ru/ http://www.pkfactory.ru/Yeezy--350-V2-boost-zebra-basf-s138.html http://www.pkfactory.ru/Latest-Yeezy-350-V2-boost-zebra-basf-s156.html
[dfqp1k1] (score 0, diepte 1) Crocs are ugly but shockingly comfortable. I don't think its an appropriate work shoe though.
[dfqejvk] (score 0, diepte 0) I wear adidas pure boosts right now, but probably will switch once these shoes get worn out
[dfqo5zq] (score 0, diepte 2) Yeah, I started off with clogs but went to their shoes after I was (politely) informed the clogs didn't conform to dress code. Whateva, the footbeds and soles are the same, ergo the comfort level is the same.
[dfqgs56] (score 0, diepte 0) I don't know the brand but I got some orthotic dress shoes and use Superfeet green insole in them
[dfqkiy8] (score 0, diepte 0) Nike Air Zoom Pegasus 33
[dfquwtj] (score 0, diepte 1) I second this opinion. Do you think inserts will help?
[dfqpmma] (score 0, diepte 0) Nike Air Max for me. And if the bubble pops, there is a 2 year warranty from the date on the inside of the tongue. I've gotten 3 pairs replaced since I started wearing them in 2009.
[dfqsxgc] (score 0, diepte 0) I just wear knockoff Uggs (don't want that sheep skin) and my feet have been great wearing them.
[dfqu9h0] (score 0, diepte 0) Nike Running.
[dfquykz] (score 0, diepte 0) Ecco Helsinki
I used to wear those when I was pulling 14 hour shifts in retail.  They were perfect.
[dfr4x8c] (score 0, diepte 0) I own 2 pairs of Klog clogs. I thiiiink they make men's shoes too but not positive. If you have a specialty shoe store nearby try them on. They feel the same after 9 hours as they do after 9 minutes. I've done back to back 12's in them and can't complain. 

But honestly I would go to the doctor and see if they'll write you a doctors note so that you can wear whatever shoes you want.
[dfqr66i] (score -1, diepte 3) Yup, had them one year because my feet were killing me. They helped a lot, but didn't quite fix the pain. I ended up getting A-Line insoles and I love them. They're like rigid, but molded to the arches so you have so much support. They also have mid arch support from the left to right in the middle of the sole.

Don't get me wrong, the dr scholls helped me out, but I'll never go back from my A-lines.
[dfqmabw] (score -1, diepte 0) Air Jordan Eclipse or rock ports for more professional days
[dfqoxvp] (score -1, diepte 0) I personally am a big fan of buying uncomfortable shoes a half size up and putting A-Line insoles in. They're the best insoles I've ever bought and bring Birkenstocks comfort to a professional shoe.

=== THREAD 1g2gjd7 ===
SUBREDDIT: r/retailhell
DATUM: 2024-10-13  SCORE: 22  REACTIES: 56
TITEL: How to handle sore feet from walking around all day?
POST (source_id=post):
I’ve been working the same sales / retail job for the past few months now, but recently I’ve been bumped up to 9 hour shifts. I’m grateful, but there’s one issue - my feet feel HORRIBLE after walking the shop floor all day. By the way it’s halfway through the day I feel like crying in pain. I also get super dizzy and lightheaded, even though I drink water and eat. So! I’m coming to ask for advice from anybody who’s worked a job where you’re walking all day - how exactly do you combat the sore feet? Are there specific socks or shoes, things you do on your breaks to alleviate the pain, etc?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lro1eqe] (score 15, diepte 0) Epsom salt soak for 20 minutes a day after work, expensive insoles (I will update when I find the brand here) I could only find at a specialty store, and buying shoes more often than I feel I need to + about a year of time to get used to it. Try to get more sleep too.
[lro65vv] (score 6, diepte 0) Good shoes (I like Sketchers), Epsom salts,  and an arnica roller stick. Arnica is homeopathic,  non-sticky, and doesn't smell. I was skeptical at first because it's homeopathic,  but it really works. I have both fasciitis and bone spurs, but my feet no longer hurt at the end of the day if I use these things.
[lrodmid] (score 6, diepte 0) Do you have flat feet?  This was a problem for me, I use the Dr Scholls arch support inserts which used to help a lot.  I say used to because now as I’ve gotten older, my heel also bothers me lately so now I need to figure that out too lol

But compression socks are also good, I’ve found.  I don’t wear them all of the time, but when I’m up on my feet and walking constantly they really help.
[lrorwm9] (score 5, diepte 0) Ibuprofen gel in the morning evening massaged into the soles of your feet. Reduces the swelling and is a painkiller.
[lrojpiw] (score 4, diepte 1 OP) Ty for this! Genuinely never thought about the frequency in which I buy my shoes - the current pair I wear are probably over a year old. I have Skechers already, so could be good to look into buying some work ones. Great advice I will look into.
[lroyqz1] (score 4, diepte 1) the last edit— i used to wear sketchers in the morning, and then i had work crocs i would wear in the afternoon. it was like a total cinderella moment with my perfect fit 😭 my toes would get smushed with the sketchers and have room to stretch in my crocs. it helped a lot!!
[lrop4aw] (score 4, diepte 0) Oof I’ll probably be experiencing this soon (my first retail job starts the 22nd)

I’ve used orthotics for as long as I can remember (apparently you aren’t supposed to feel pain withto regular walking (?) I might need to get some medical grade ones soon RIP my wallet
[lrpppvj] (score 3, diepte 2) I recommend buying 2-3 pairs of the same/similar shoes and switching them off
[lrpunqw] (score 3, diepte 3) I did extensive reading on the subject.  The particular foot structure that we are discussing is called Mortons Toe.  It's usually hereditary.  There are a few different types of foot structures...  this is just one of them.  I like to think that it's important to do research before posting for these types of topics.  If you're interested, there are tons of articles about it.
[lrpvto6] (score 3, diepte 5) Yeah I also read about Plantar fasciitis too.  Bought a bunch of stuff on Amazon to try to cope.  I am also looking at Toe Spacers.  They are supposed to help align the toes better in the foot, usually for people with long toes.  I might give them a whirl.
[lrpnp2u] (score 3, diepte 1) I got Xero shoes this year.

As a long-distance runner of 20 years now, they gave me the biggest pains of all. I was trying to go for a full forefoot running stance and barefoot shoes in one year, and it was too much. I'm still dealing with the tail end of an Achilles heel by doing the only thing that works, stretches, ice, heat and rehab.

They are OK shoes, the quality is there, but you have to really ease into them. The 0 heel drop is surprisingly hard to adjust to, as the shoes we've been wearing all our lives have a bit of a heel in them. But most bloggers and shoe heads with a few pixels on the internet will mention it. You need to ease into those. 30 minutes a day for a week, then an hour a day for another week. The soles are supposed to last 2000 miles, but I don't know about that. Mine look pretty used for having only done maybe 150.

Running and walking shoes are meant to be changed after about 400 to 600 miles if you weigh around 180 lbs. And working retail, we put in a lot of miles. As soon as you are over 200, you start cutting down on shoe endurance dramatically.

Get wide toe box shoes, that I feel you will get a much more immediate benefit from. You can select for that in most websites. Having your toes spread will help strengthen your foot. 

Light to mid compression socks are also great. 

I know this comment is going to get downvoted... but Skechers aren't good shoes. What they lack in quality they make up with marketing.
[lrpljtm] (score 3, diepte 1) Best wishes.   Your legs will probably hurt too, at first, if you are not used to standing/walking so many hours at a time.   

Treat yourself to new sneakers.  Well, maybe.  I don't know anything about orthodics.   

(Do you perhaps have plantar fasciitis?)
[lro0wcd] (score 2, diepte 0) I would get better work shoes from Amazon. They have some pretty good deals. I have slip on non-slip shoes and they’re very comfortable. 

If you don’t want to do that I would definitely buy some gel insoles from a store.
[lrp39bn] (score 2, diepte 1) Just adding an alternative to the epson soak.. Foot spa. 

They can get a little pricey but reasonably cheap options are out there they just aren't quite as nice (but still heavenly).
[lro2sk6] (score 2, diepte 0) I get walking shoes and I put either 'arthritis' inserts or 'heel and toe pain' inserts into them.

Make sure your work provides mats for any area you might be required to stand still in for any length of time.

You might need to see a specialist if nothing helps.  Specialized shoes could help more.
[lro4n5r] (score 2, diepte 0) Along with what already has been mentioned about the shoes and insoles get yourself some light to mid compression socks .
[lrojzbl] (score 2, diepte 1 OP) I've heard of compression socks but was unsure if they'd help me with my problem, glad to know they might, I'll grab a pair when I next get the chance!
[lrp4wwk] (score 2, diepte 1) Yes! They help my feet and also help prevent varicose veins from blood pooling in your legs.
[lrt9rs1] (score 2, diepte 4) I buy a roll-on bottle of it at Walmart for $5.74.
[lrplycs] (score 2, diepte 2) I think most people have second toe longer than first.   Mine actually go in descending order, which seems to be what's unusual.
[lrpv2nj] (score 2, diepte 4) Fair point!
[lrpmpkl] (score 2, diepte 1) Do you perhaps have plantar fasciitis?  Google that if you don't know about it,see if it fits.    I don't think a doctor can solve it.   I have read people try physical therapy but success is rare/minimal.  I have insurance but I haven't even bothered seeing anyone about it.

Key for me is stretches and not going bare foot.  I wear compression arch support straps around the house (rather than barefoot) and I flex and point my feet several reps before getting out of bed and any time I think of it.  

Hitachi wand to massage helps too.  Probably more effective in less time than using your hands.  But, like you, I rarely actually do that.
[lrpoy7e] (score 2, diepte 2) No, I literally just inherited the worst of my parents joint problems plus low muscle tone (hard to gain muscle, eat to gain fat)
[lrpudwq] (score 2, diepte 3) Best wishes
[lrpvcje] (score 2, diepte 4) Thank you my friend!
[lrvc85w] (score 2, diepte 2) I did it when I went to NYC and Prague as I was averaging 11 miles on my feet each day. I’m European so used to walking everywhere but that level was making my foot soles so sore.
[lrp23xk] (score 2, diepte 0) Brooks Ghost Max with Dr Scholl's insoles for Work is usually all I need. On the other hand, my hip pain from bursitis also usually is bad enough I don't even notice my feet hurting.
[lrp41fs] (score 2, diepte 0) HOKA Gaviotas. Hands down the most comfortable shoes I've ever put on. I understand why they are so freaking expensive. I've been wearing sketchers for many years, and they all feel like I am wearing rocks on my feet compared to the HOKA's. My job, retail, requires me to either be standing or walking my entire shift. 13k-15k steps per day, just at work. They do take some getting used to for driving, specifically manual transmissions.
[lrp8nvb] (score 2, diepte 0) I find that switching out my shoes halfway through the day helps with foot pain. I keep an extra pair of shoes in my locker.
[lrpbi36] (score 2, diepte 0) Compression socks and Dansko clogs are my go-to. Haven't had any issues, and I'm 8+ hours on concrete floors, AND I'm over 40.
[lrpi0gi] (score 2, diepte 0) Have at least three or four pairs of shoes in your rotation. Avoid wearing the same pair of shoes two days in a row.
[lrpkv03] (score 2, diepte 0) Most helpful, assuming you aren't wearing terrible shoes, is time to adjust.   It's like adding a new workout, your muscles aren't used to it.

Next, SHOES.   Sneakers can look fine, but actually the footbed is worn out and you need new shoes, even though they don't look worn out.  (Maybe still wear them when going other places). I have New Balance.   I have heard good things about Asics.
[lrplqs0] (score 2, diepte 0) You need to change your shoes everyday or about halfway thru your shift.
[lrpm7mc] (score 2, diepte 0) Epson salt is a must, also massage your feet and stretch them. I’ve even put socks in the freezer and wore them for 20 mins.
[lrposit] (score 2, diepte 0) I was always told to put quality in the two places you spend the most time in: your shoes and your bed.
[lrpq4go] (score 2, diepte 0) I also wear skechers work shoes
[lrqch3a] (score 2, diepte 0) I've found my feet and ankles feet sore no matter what shoes or insoles I've tried, buuut....I feel a bit of saying this lol....compression socks. I just use ankle height. My ankles are more of an issue than my actual feet, but they've been helping with both for me!
[lrqgjjo] (score 2, diepte 0) I’ve had trouble with my feet for a long time,I’m tall and I have a bone spur in one foot,but I found that good shoes like New Balance or SAS are WELL worth the money they cost.
[lrr8xgt] (score 2, diepte 0) You need insoles meant for standing for long hours. After shift elevate your legs for a while. If you're not already, wear graduated compression socks. Stretch your foot and toes during breaks.
[lrrbnig] (score 2, diepte 0) Do stretches when you can/it starts hurting. Hiking boots can be a good idea. Put your feet up above your head when you get home. Keep some ibuprofen or Aleve on you in case it gets really bad.
[lrrhr3x] (score 2, diepte 0) Been using Z-Liners in my work shoes for the last few years. When I was full time, I’d put down 10-15 miles at work on concrete floors and wouldn’t feel a thing.
[lrt7exc] (score 2, diepte 0) Thick soled sneakers! I worked at hob lob and got another part time job at crackin barrel and found these thicccccc restaurant sneakers. They had at least 1.5 inches between my foot and the concrete floor. My feet still hurt but not nearly as bad.
[lrtdie9] (score 2, diepte 0) Shoes for Crews brand shoes. They’re made for the restaurant industry and are non-slip. I worked retail on concrete all day and my feet were killing me until I got these.
[lrojt75] (score 1, diepte 1 OP) Ty! Will def look into that.
[lrpl95b] (score 1, diepte 1) What is it you are referring to as non-sticky?  I have facitis too.  I am able to keep the pain moderate/tolerable with stretches and compression arch support straps, but certainly up for additional methods.
[lrt6fxe] (score 1, diepte 2) The arnica roller stick is non-sticky and not greasy like Icy Hot, and some topicals can be.
[lrt7myi] (score 1, diepte 3) oh!   I thought you were talking about a physical item to roll on the foot!   Like the roll foot on a ball thing!

Thank you
[lro8heo] (score 1, diepte 0) I am in the same boat as OP and have been searching frantically for a solution.

I've tried buying new shoes, trying multiple inserts (some which were rather pricy and was determined by that Dr. Sholls machine thingy at Walmart), and finally resorting to massaging my feet.  The massaging sometimes calms it down.  But unfortunately due to time restraints I don't have time to do this every day.  I literally need to devote a couple hours of rubbing it out for it to take any effect.

Right now I don't have insurance because of a mix up at my new job which I am trying to get straightened out.  Even though on my end I enrolled, but it never did register on their side...

Anyway, yes I will be paying attention to this thread.

I did do some research on my feet since I have really long toes...  and my second toe is longer than my big toe just a hair, so I did see that for me it can contribute to foot pain.  I dont know if this is OP's issue.

Still I am struggling to find something that works for me on my own til my medical gets straightened out.
[lrok3tf] (score 1, diepte 1 OP) I have the same issue, I think! Really long toes, second bigger than the big toe. That's interesting, I'll read up on it a bit and see if that's my issue, ty!
[lrqkkko] (score 1, diepte 6) Best wishes!  I hope you find a good solution!
[lrocr8o] (score 1, diepte 0) This is a bit different from the other replies, but you might keep it in mind if those don't work for you: my coworker who is pretty knowledgeable SWEARS by wearing barefoot shoes. The company she buys from is Xero shoes, but you can just search barefoot shoes and find a lot of brands. 

The whole idea behind them is that your feet can move and flex naturally instead of being locked into one or two constraining positions all day. I've always relied on "comfortable" shoes and inserts before, but even those don't stop my feet and hips from hurting after a long shift, so I plan to give the barefoot shoes a chance when I can afford to.
[lroopke] (score 1, diepte 0) Good shoes will help massively. Don't buy them online, go to a store in person and try them on. I wear sketchers but I can't recommend it because everyone's feet are different. But one day I walked into a shoe store, hardly able to walk and I tried on a good pair and immediately felt relief.
[lror4jm] (score 1, diepte 0) I make sure I stretch my calves throughly before my shifts and that helps me alot!
[lrtfdr6] (score 1, diepte 1 OP) This sounds like a good one, I'll pick some up when I can and see how it works!
[lrtfry5] (score 1, diepte 1 OP) I've seen this a few times, I'll test it out on my next shift, ty!
[lrtojf4] (score 1, diepte 0) All great advice !   I have tried many brands of compression socks and my favorite is NurseMates wide-calf.  I usually buy on Amazon but have found locally in uniform/scrub stores.   I have a large wide foot and the best shoes for me are Orthofeet and Kuru.  I tried Skechers, Hoka, Merrill, Clove and others but kept going back to those 2 brands.

=== THREAD 1o6jnib ===
SUBREDDIT: r/Target
DATUM: 2025-10-14  SCORE: 17  REACTIES: 56
TITEL: What shoes do you use?
POST (source_id=post):
I started this week, and I thought I had good walking shoes, boy was I wrong! I need recommendations for shoes and insoles that yall recommend. I have some old new balances but they don’t seem to be doing the trick.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njgxsjk] (score 24, diepte 0) New Balances are quality walking shoes. Either they're *too* old, and you should replace them with a fresh pair, orrrrrr (stay with me) : have you ever been to a running shoe/athletic shoe store and had your feet professionally sized?  

  I know this sounds goofy, but I did this, and found out that I'd been wearing the wrong shoe size for years, and when I told the lady that I thought this was wild to learn and that I feel silly, because *how could I not know how shoes are supposed to fit*? She told me that this happens **all the time** and that *most people don't really understand how their shoes are supposed to fit*. As goofy as it sounds, it's possible you're not wearing the right sized shoes, and it didn't cause a problem for you until you were walking around all day.
[njh1vlf] (score 16, diepte 0) Hoka's.  They are expensive, but worth it!
[njhoszm] (score 9, diepte 0) I’m cheap: I just wear Sketchers. 

But honestly? Sketchers are one of the better “cheap” brands IMO. They get the job done and have a fairly decent insole for the price. Not the best option, but if you are tight on cash, they do get the job done.
[njgw6gw] (score 7, diepte 0) Dr Scholls insoles + compression socks 

Thank me later.
[njgwybx] (score 7, diepte 0) I’m probably gonna get downvoted for this but I wear jordans lol. I’ve tried shoes for crews, new balance, brooks you name it I’ve probably tried it. Mostly from my running days. Jordan’s are the only thing i feel comfortable in idk why.
[njh5wz4] (score 6, diepte 1) YOU ARE A HERO! This is the only advice you need!
[njheia3] (score 6, diepte 1) Thank you for the info!! I deal with this constantly at work. I am going to go get my feet sized!!
[njhjp1b] (score 6, diepte 0) lol i wear non slip crocs, i know it's not allowed but nobody at my store cares and they are the only shoes i have that don't hurt my feet after working long shifts due to a condition i have
[njgxenw] (score 5, diepte 0) Closing Expert here: I wear broken in timberland work boots with compression socks.
[njh676h] (score 5, diepte 0) Not dissing any previous recommendations but hands down if at all possible I highly recommend having your feet mapped and buying shoes based on your foot type instead of brand!

I DO NOT RECOMMEND BRANDS, ONLY FEET MAPPING FIRST!!!!!

I have hereditary joint problems that run in my family in addition to a bad ankle and plantar fasciitis and when I first started at my store I was constantly having to use my knee brace/braces, ankle brace, and sometimes additionally shopping carts/vehicles to help me just to walk around without pain/limping.

The difference in my entire body happened overnight once I had my feet mapped to see what shoes best fit them based on their shape and my gait/how I walk/pressure points and it was like striking liquid gold of the ergonomic lottery where my entire body was better aligned and my pain cleared up almost instantaneously and I almost completely stopped using my braces except for occasional times when I aggravated a muscle or something and needed the brace for support temporarily.

In addition to feet mapping I also highly recommend using two pairs of shoes that you alternate between wearing everyday to lengthen their lifespan and help your feet because it allows them to retain their shape better which gives better support, even better than that is alternating between when you replace them so that you’re always breaking one pair in while wearing out the other and not wearing both out simultaneously, that’s a huge difference too on top of everything else!

Best of luck!

If you don’t have a running store with a feet mapping machine nearby like I do maybe a specialized orthopedic place will or there’s some online technology that can help you.
[njhsdjc] (score 4, diepte 0) I bought Brooks Ghost Max 2 back in May, after my Sketchers started giving me ankle issues :/ I'm on my second pair and it's definitely reduced my foot and ankle pain.
[njgwcpl] (score 3, diepte 1 OP) Compression socks for sure already wear! But got to look at those insoles! 😅 My feet need something
[njhsynh] (score 3, diepte 1) I have a coworker who said they’re heavy and make his legs hurt, but everyone’s different. Something I like in my shoes is that they’re cushioned but lightweight.
[njindyz] (score 3, diepte 1) Same! I had no idea my shoes were the wrong size
[njh4ayg] (score 3, diepte 0) Merrell's hiking sneakers. I walk up to 40k steps a day and they're the only ones I've found that can hold up to that.
[njgzjjq] (score 2, diepte 0) Nike p6000s but I'm replacing the insoles next paycheck
[njhn511] (score 2, diepte 1) I swear by Hokas!
[njhp6um] (score 2, diepte 1) How long do your Hokas last?
[njhzal1] (score 2, diepte 2) Been wearing mine for almost a year, with no wear and tear, and i wear  them every day
[njha3y3] (score 2, diepte 0) Ultraboost 22 I think? It's like walking on clouds.
[njharxn] (score 2, diepte 0) i'm a DU/GS/FF TM and i swear by just regular converse with dr scholls inserts (specifically the prevent pain ones)
[njn0l3v] (score 2, diepte 1) I’m a skater and reluctantly got sketchers to replace my old shoes and they’ve been great. Good price and the cushioning is better than pricier brands. My TL uses them too :P In produce dept so I definitely get my fair share of steps in.
[njta2ng] (score 2, diepte 1) I second this I got the go walk and added dr Scholl’s walk longer insoles game changer
[nji9zaa] (score 2, diepte 0) Doc Martins or Muck Boots, sometimes riding boots if i wanna be extra. Other then that, I dunno, I don't wear tennis shoes
[njirq3x] (score 2, diepte 2) The Brooks have more support, they’re cushier. Merrills did me well for my first 3 years in FF but i am old and need kore support now.
[njj1rgl] (score 2, diepte 0) Brooks are amazing, don’t need any inserts
[njhu7r2] (score 1, diepte 2) I think it might depend on the shape of your foot!
[njkgc56] (score 1, diepte 1) I second this! As someone who used to do online shopping for another retail store, my feet always hurt with Nike or adidas and even sketchers running/walking shoes! 
I made the investment into Hokas (they average $120+) but man I can kill 20k steps and my feet don’t ache anymore. 

So worth it I promise!
[njh3v2e] (score 1, diepte 0) Nike dunks
[njhn658] (score 1, diepte 1) I wore those for years but they made my feet sweat something horrible. Great shoes though.
[nji9ise] (score 1, diepte 2) You have to get the ones that aren't water proof. They breathe better for sure
[njj5f9i] (score 1, diepte 3) You know I never thought of that. I always bought them because that was  nice for winter when dealing with snow.
[njh5uue] (score 1, diepte 0) A lot of people recommend Hoka, but I've got good experience with Nortiv 8 shoes. They're a hoka knock-off and theyve been life savers, but thats also with compression socks.

New Balance are also pretty good and one of my favorites but I can't afford them unless theyre on sale.
[njh7mw5] (score 1, diepte 0) Cole Haan Grand
[njhblax] (score 1, diepte 0) i use Kyle Walker vans model and surprisingly my feet don’t hurt as much as they would if i wore any other model after you break them in. More comfortable than my new balances dare i say.
[njhk20s] (score 1, diepte 0) I'm in Nikes.
[njhmsrl] (score 1, diepte 0) I wear Aasics or Keen hiking boots
[njho79b] (score 1, diepte 0) Currently wearing Jordans. After breaking them in they're really comfortable to me. Loved my Merreells but they made my feet sweat something horrible and after having athlete's foot from hell these are so much better for me.
[njhqq8k] (score 1, diepte 0) Adidas cloud foam and when they get worn down I buy another pair. Go through about 2 pairs ish a year with all the walking but they do great for me.
[njklazv] (score 1, diepte 1) Came here to say this. Only shoes I’ve tried that I can handle working long shifts in after knee surgery
[njhspxi] (score 1, diepte 0) I have worn Clarks Cloudsteppers for about the past 10 years in retail. Their insoles are great, but don’t last long, so I replace them with memory foam insoles from Dr. Scholls.
[njhtfhm] (score 1, diepte 0) I wore the Hokas and just eventually just Converse 70 chucks. I got used to it
[njhxznt] (score 1, diepte 0) Tread Labs insoles are excellent, Hoka, Brooks and On Cloud are probably the 3 most recommended brands for shoes in no particular order.
[njqr7ut] (score 1, diepte 1) I cannot WAIT for winter to wear my Doc’s😍😍😍
[njicdhw] (score 1, diepte 0) I’ve been wearing Merrills but am switching to Brooks. I find myself reaching for my Brooks almost everyday now.
[njipab4] (score 1, diepte 1) Is there a physical reason or just vibes? I keep hearing about both, but idk which to try first
[njichtj] (score 1, diepte 0) I’ve been wearing Merrills but am switching to Brooks. I find myself reaching for my Brooks almost everyday now.
[njii89e] (score 1, diepte 0) I use men's New Balance and Brooks Trail Runner styles only.
[njj4h5r] (score 1, diepte 0) i wear hokas, i use them for gym too, my dailies at this point
[njj4qk7] (score 1, diepte 0) Brooks Ghost for my wide feet
[njj6k0y] (score 1, diepte 0) Hokas
[njje7qo] (score 1, diepte 0) i’m a driveup tm at a busy location, i love my nike vomeros! i also wear new balances
[njjiow6] (score 1, diepte 0) I wear hey dudes to work. I average around 30k steps a day. My feet never hurt
[njjx00k] (score 1, diepte 0) Brooks Glycerin
[njk4obc] (score 1, diepte 0) Anything + insoles works. Dr Scholl is always safe. 
Give em the squish test. And don't be cheap.
[njk8o8q] (score 1, diepte 0) i wear my 2 year old filas, i have a pair of new balances i’ll wear every now and again but they kill my feet too. the fila disruptor though is that i have, it’s padded on the inside and the bottom is almost squishy and soft, im all over my store and sometimes walk upwards of 6 miles total and they save me from not being able to walk the next day
[njkeerm] (score 1, diepte 0) Steel toe. One for each foot.
[njkm1ou] (score 1, diepte 0) Hokas for sure or Sketchers
[njib76f] (score 0, diepte 0) Sketchers

=== THREAD 1h0g9j9 ===
SUBREDDIT: r/walmart
DATUM: 2024-11-26  SCORE: 17  REACTIES: 56
TITEL: Shoe debate overnight stocking??
POST (source_id=post):
So I don’t have flat feet I got good arches and the concrete is killing me. Been doing it for a year now. I’ve tried Nike, Adidas etc. Most co workers recommend Heydudes but after doing research they have 0 arch support. I’ve heard about brooks and some others. So do I get heydudes with insoles or what? Some people I work with say they’ve spent thousands on shoes and never found a good one 🤦🏻‍♂️ let’s settle this once and for all what’s the best shoe for the 10-12 hour shifts if you’re NOT flat footed??

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lz3kgn7] (score 9, diepte 0) I'm a boot wearer for the most part, other shoes too at times, literally nothing has helped me much (also not flat footed) but I got some gel inserts that have been better on my feet, maybe that's an option to look into.
[lz3lh99] (score 6, diepte 0) I found the best shoes for concrete are diabetic ones.   Since they are made for those with sensitive feet, they tend to have extra and softer space on the inside for when your feet swells from a lot of walking.
[lz3lk8c] (score 5, diepte 0) Not flat footed but found a combination that makes it doable. feet still ache a bit but not like previously. Once my feet and knees start to ache alot I know its time for a new pair. I get 3-5 months out of them but I easily walk 5 miles or more a day  
Brooks Men's Adrenaline GTS 22 Supportive Running Shoe (# is year so probably 24 or 25 now)  
[https://www.amazon.com/gp/product/B08QTQSWHK/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B08QTQSWHK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

Dr. Scholl's Heavy Duty Support Insole Orthotics  
[https://www.amazon.com/gp/product/B01M8O5HLY/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&th=1](https://www.amazon.com/gp/product/B01M8O5HLY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1)

Been using this combo for over 2 years with good results
[lz3kwwz] (score 4, diepte 1 OP) Most shoes I’ve tried have been “active” or “running” shoes and I buy inserts and the shoes are too tight to have inserts till you stretch them out.. So do I go for a wider bigger size up to fit insoles or find a different shoe type?
[lz3ptnp] (score 4, diepte 2) Dude buy the inserts and take them with you to try on shoes. I do it . 150 for a pair of shoes , they better not say anything.
[lz3n6wu] (score 3, diepte 2) Honestly I would, yes but that's just me.
[lz4p3zy] (score 3, diepte 4) That's the issue you're having then. I learned the hard way you gotta take out the original insoles and replace them with your new insoles, or else they don't fit right.
[lz3l3mt] (score 3, diepte 0) Same. Been through all brands of shoes. At this point I just buy great value double padded coushins and just keep replacing when they wear out
[lz3n9v3] (score 3, diepte 1 OP) Any brands you go for?
[lz51dnv] (score 3, diepte 0) Brooks or Ascis for me. I also will wear my cowboy boots super comfortable. I used to be an ONTL and that's what I always wore, I also never wore the same shoes every day, rotation is key.
[lz3po4e] (score 2, diepte 2) Do you take the insoles that come with the shoes out?
[lz51c1o] (score 2, diepte 5) Ahh well that does make some sense lol
[lz6tzpd] (score 2, diepte 2) You can buy shoe stretchers to make them a bit wider and deeper, too.
[lz3pzdh] (score 2, diepte 2) Zappos online runs some decent deals also  
[https://www.zappos.com/p/mens-brooks-adrenaline-gts-23-black-hawaiian-ocean-green/product/9876440/color/1047738](https://www.zappos.com/p/mens-brooks-adrenaline-gts-23-black-hawaiian-ocean-green/product/9876440/color/1047738)

In my opinion Hoka Bondis are much more cushioned but the foot base sits high and makes it weird to get used to and they tend to fall apart faster
[lz7djjf] (score 2, diepte 1) I agree with this. Brooks are great, i get a couple pair at a time so i can switch them out. I got 4 pair last February and they’re all still going strong. I’m on my feet all day (cap2) and my feet very rarely hurt.
[lz3o6mu] (score 2, diepte 0) Buy insoles. Personally find the gel ones to be best. I wear the cheap Walmart shoes with them and never have feet pain. I also walk home 3 miles every morning. Almost 4 years overnight
[lz3sboj] (score 2, diepte 0) KEEN has been pretty damn good, but they don't last much over a year before you have to replace the insoles.
[lz3tqyc] (score 2, diepte 0) I’ve tried the Heydudes after my kids told me how comfortable they are while working at Walmart . I did it for one day . Never again . Not sure there really is much that can hold up against those damn floors at Walmart . In the beginning I would actually take a couple of Advil or some other meds an hour before my shift . That helped some . Shoe wise believe it or the best ones I found where the cheap no tie shoes from Walmart . Like the little $ 15  ones . Or my Adidas .
[lz3wu7b] (score 2, diepte 0) Go with dr scholls
[lz3wx2q] (score 2, diepte 0) Dr Scholls Orthotics in Pharmacy. Find the fit for your foot, and they'll turn any shoe into a wearable shoe. You'll just have to find a shoe that is built well enough to last longer than 3-4 months. 

They're not going to be good for everyone, but they worked wonders for me and made my plantar fasciitis a distant memory.
[lz41dty] (score 1, diepte 3) I leave the original insoles in
[lz53bqm] (score 1, diepte 3) Yes generally that’s the recommendation.
[lz47kj1] (score 1, diepte 2) Orthofeet insoles! Their actual shoes are not very good looking so just buy any decent shoe and add the insoles. Game changer
[lz3n5qk] (score 1, diepte 1 OP) Thank you
[lz3og60] (score 1, diepte 2) np they are a bit pricey but if you get 4+ months out of them its $1/day and I bet most people would pay $1 day to have their feet hurt less :)  
When the next year model comes out or if you arent color dedicated you can find these on sale at $89-99 quite often
[lz3m5un] (score 1, diepte 0) I know how you feel. 1 yr O/N here, bought several $30 Adidas from website. Because feet hurt bad around 4am, thought it was the shoes that wore out in less than 2 months. Nope, new ones did not work. One morning we swarmed OTC, vitamins and saw the GEL insoles. Bought the cheapy ones to try out. THEY WORKED for me. I had bought the arch support and many others at a previous job were I had to wear work boots. I swear, give the gel ones a try for $5 Airplus Super Gel.
[lz3n0pd] (score 1, diepte 1 OP) I’ll definitely check them out i normally stock HBA by myself all night. I gotta figure out something or I’m gonna have to find a new job I’m not gonna destroy my feet and body for Walmart. You only get one set and can never replace or repair them.
[lz3p1n1] (score 1, diepte 0) I wear new balance with comfort insoles.  13 years know this, they help with foot pain
[lz4bs6j] (score 1, diepte 1) That's what I used to wear. A good walking shoe. They helped prevent that lasting foot pain after getting home.
[lz3p6nr] (score 1, diepte 0) I have high arches and I like memory foam shoes. My favorite is the Avia brand. There’s a black pair for like $20 that I get like every 6 months or so. They are women’s shoes though so idk what you need exactly
[lz3qoro] (score 1, diepte 0) The only shoes that don't hurt my feet while working are restaurant slip resistant shoes. They saved my feet.
[lz3rx92] (score 1, diepte 0) Get good work boots. Non-steel toed. Shoes just shred on concrete. Boots have better soles, and will allow you to add an insert. They'll provide ankle support that will help with k ee and back pain.

Mostly though, pay attention to how you walk. Most people never think about it, but we tend to slam our feet i to the grpund, rather than lightly stepping. It adds up to foot pain
[lz3y49b] (score 1, diepte 0) I've been to orthopedics many times because of insane pain in my feet and legs and they recommend sturdy shoes. You should not be able to bend them with your hands.
[lz3ypg5] (score 1, diepte 0) My wife has arched feet too, she only wears boots with insoles (she also has ligament and tendon troubles, so boots help her not roll her ankles)
[lz8w7is] (score 1, diepte 1 OP) But what confuses me is there super comfortable but flat with no arch in the middle right? So 10 hours a day of gravity pushing my arch into that shoe could it damage my feet and cause my arch to collapse?
[lz412ej] (score 1, diepte 0) I tried ASICS are really great for me
[lz42o8p] (score 1, diepte 0) My favorite are sketchers arch fit or max cushion
[lz42yok] (score 1, diepte 0) I have worn every brand of shoe you can imagine, and none of them are good for working on cement floors. Last summer we were flooded out of our apartment and had to buy everything we needed. I bought a cheap pair of Avia shoes from Walmart, and they have actually been better than all the big brands I've worn for work.
[lz4ics5] (score 1, diepte 0) Nikes. Filas. Rotate shows every other shift. Insoles and inserts honestly guck you up more in the long run.
[lz4l2om] (score 1, diepte 0) Skechers! I work 12s in the hospital and Skechers are my go-to. They have shoes that offer arch support as well! I personally like the ones that also have good heel support too.
[lz4tc6h] (score 1, diepte 0) I also have high arches I work in the bakery as a cake decorator on the concrete and have worked in kitchens and one thing I learned is there is a such thing as too much arch support and if to supported for to long it weakens think of it like a muscle don’t use it you lose it but honestly I wear doc martens and vans to work every day it’s almost more important how the overall shoe fits I’ve got wide feet so stretch is a must for me
[lz4vs56] (score 1, diepte 0) I have severe issues with foot and leg pain from having neuropathy, and brooks are the best shoes that have ever touched my feet. Like when I tried them on, I couldn’t believe how much easier it was on my legs and feet. It’s like walking on air. The only issue I have is a part of the logo is peeling off, but its been about six months since I bought them, and I take around 20k steps a day, so most of my shoes fall apart around the 6 month period on average.
[lz4weed] (score 1, diepte 0) I wear Skechers with Dr. schol's plantar fasciitis insoles. I'm in OGP so I put in the miles on this godforsaken floor. Good inserts will do wonders for your feet, legs, and back. Do some research and find what would be best for you.
[lz4x7xj] (score 1, diepte 0) For those who haven't found a sneaker that works even with inserts (like me), try a hard-soled work boot or work shoe. After my first 2 weeks of pain so bad I was inventing nasty words, I dug out my tactical boots, put in the arch support inserts, and never had foot pain after that. I got the boots at Gall's online for about $60 and had already used them for a year, and they lasted the three years I was at Walmart. The leather was a little scratched and scuffed, but they otherwise held up very well and stayed comfortable. Get a pair with a side zipper, you won't regret it.
[lz534sn] (score 1, diepte 0) Hokas are the GOAT. There’s a reason why emergency room workers and Medical residents wear these when they’re doing 24 hour shifts.
[lz5eo62] (score 1, diepte 0) On cloud. The end.
[lz5fzwu] (score 1, diepte 0) Saucony!
[lz5qgbl] (score 1, diepte 0) When doing mods, I wear new balance sneakers because I feel they are comfortable to stand around in. But if I am throwing freight, I wear timberland boots because of the pallets.
[lz5xrxb] (score 1, diepte 0) Everyone at my store swears by hokas.
[lz75jdi] (score 1, diepte 1) This is the way. I also have a pair of Salamon hiking shoes that I wear and they work well too!!
[lz64rcg] (score 1, diepte 0) I tried running shoes which didn't help at all. I actually got Kizik's which did help and I was a teamlead putting in 30k to 50k steps each day.
[lz74yoo] (score 1, diepte 0) Hoka was the answer for me. My feet don't hurt anymore. Just my hips and back 😭😭
[lz7z7w9] (score 1, diepte 0) I have sketchers, but every three months or so I buy new insoles from hba. That would be my recommendation.
[lz84ic2] (score 1, diepte 0) Asics or hoka
[lz8v0hj] (score 1, diepte 0) Get some arch support inserts. I personally recommend superfeet. Their [All-purpose high arch supports](https://www.superfeet.com/products/all-purpose-support-high-arch) have been wonders for my feet. As for shoes I HIGHLY RECOMMEND a steel toe work boot. I've dropped so much freight and had many other run-ins that would've resulted in serious injury to my feet without that steel toe.

After switching to the superfeet from the crap we have in store I have barely any foot pain at the end of my shifts. It's just the rest of me that aches from throwing freight all night lol
[lz8x7hu] (score 1, diepte 0) I wear 5.11 tactical boots made for corrections officers walking on concrete all day. Definitely recommend them. Zero issues since day one and it’s been 6+ months.
[lza12rz] (score 1, diepte 0) O/N winter I wear leather boots with inserts that are supposed to help support leg joints, in the summer I wear sketchers
[lz3ztv3] (score 0, diepte 0) i wear heydude’s like my life depends on it. i had the same issue as you, i did overnight 6months and have been in apparel almost 1 year now and heydude’s literally saved my feet.

