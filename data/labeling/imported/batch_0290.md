# Label-batch batch_0290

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
Schrijf het resultaat naar `batch_0290.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1jswpw2, uxw8nh, 1qk26cz, 1u5o2nf, 6kw7v2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1jswpw2 ===
SUBREDDIT: r/bartenders
DATUM: 2025-04-06  SCORE: 17  REACTIES: 41
TITEL: My legs and feet ache after every shift. Can someone help?
POST (source_id=post):
18 year old male fresh bar tender here, based in the UK.

I work an average of 9 hours a day and I have never experienced problems with shoes causing me to ache or pain in my knees. I need some help and recommendations with insoles or shoes that are somewhat affordable and look the part! (Nothing to fancy i work in a rural pub) 

I’ve been wearing my Jordan 3’s and 4’s for the ankle support but it hasnt seemed to help.

Many thanks 👊

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mlpqv61] (score 40, diepte 0) Support/compression socks are a life saver. They help big time with circulation, which in turn prevents swelling, soreness, and fatigue.
[mlprxu6] (score 28, diepte 0) How do I say this nicely? 

* Why the fuck are you wearing basketball shoes behind a bar?!

Okay, got that out of my system.

Go invest in some proper work shoes/boots. Non-slip, sturdy, restaurant quality work shoes. They don't look the best, but they are built like that for a reason. If you can afford it, get two pairs. Everyday use compacts the sole/liner and being able to alternate them allows the cushion to breathe and reset, which helps with your feet. 

Second, hit the gym. You're 18, your body is still growing and changing. Build leg muscle. Some of the best ways to protect your knees is to work them out; muscle protects the joints. 

There's a reason why if you ever get a knee injury and you have to go to physical therapy/rehab... It's just straight up working out. It's just a bunch of squats and leg presses. They do it slowly but surely, but that's all they're doing. Because building up those muscles that connect to and surround your knee, protects it and puts less stress on the ligaments and meniscus.
[mlprwvs] (score 22, diepte 0) Good work shoes, for starters. I like Skechers, but docs are popular, too. New shoes every year or so. Regular sneakers are no good for this work, in my experience.

Insoles. Replace every six months. 

I recently started wearing soft, volleyball style knee pads, and they're a wonder for opening and closing, since I'm on my knees getting out/putting away bottles. Also seems to help with knee soreness due to the compression factor, I'm guessing. 

Stretch. Do yoga, or some other form of good stretching, before and after shifts. 

Drink more water. Now have another glass of water. 


Source: rapidly approaching 40 bartender on the stick for 15 years.
[mlpvavm] (score 9, diepte 0) HOKA nonslip and compression socks
[mlprle1] (score 7, diepte 1 OP) Cheers mate, really appreciate that 👊
[mlr9cbl] (score 7, diepte 1) Seconding water, water, *MORE* water, EVEN more water, stretching, and exercising outside of work-even if you just go for a quick walk or run. I know working your tired legs more seems counter intuitive, but trust me it does wonders.

Source: 38 yo bartender, also about 15 years in.

Good luck OP!
[mlrfg9h] (score 4, diepte 1) Came here to say this, when my company got rid of our rubber floor mats I had this same problem and switched to compression socks, total lifesaver.
[mlptaco] (score 4, diepte 0) Also Birkenstock shoes anything with the cork footbed.

If you don't sort this out asap you can have long lasting problems trust me
[mlpxtkt] (score 4, diepte 0) Time will toughen you . Buy really comfy shoes no matter the price
[mlql2n4] (score 4, diepte 0) Don't wear Jordans behind the bar, get comfy and solid shoes instead
[mlufvit] (score 3, diepte 2) I’m more than double your age. If it helps me, it will certainly help you. Haha.
[mls9lrz] (score 3, diepte 1 OP) Hi mate, im wearing basketball shoes because Ive recently started and theyre the only shoes i had that I thought would work. But yes, ive been going to the gym for 3 years, muscle is not an issue its standing around all the time. But i do appreciate the response
[mlpt107] (score 3, diepte 0) Shoes that are meant for standing/walking will help you more than ones meant for running/jumping
[mltipxe] (score 3, diepte 1) They make insoles. The best thing I’ve ever done was throw a pair of their insoles in a pair of Docs. My back, feet and knees literally never hurt anymore and that’s saying a lot. I’m 41, have chronic back issues, a connective tissue disorder that causes chronic joint pain and have had one of my knees partially reconstructed.
[mlpv9ga] (score 3, diepte 0) Memory foam insoles
[mlq2zii] (score 3, diepte 1) Ding ding ding
[mlrghke] (score 3, diepte 0) I wear Vans but with insoles. 

You gotta remember as well, you're probably using muscles you haven't used properly in a while 

It does get better.
[mlrr4gb] (score 3, diepte 0) Takes time to get used to it, I’m old and weigh more than I should, and I’ve been bartending in Jordans (mostly 1s) and Cortezes for damn near 15 years. Obviously better shoes and insoles will work in the short term, but with enough time you get used to it either way.
[mlutumf] (score 2, diepte 2) Exercise is huge.  I cleaned out my work locker the other day and found a brace for just about every joint on the human body.  I haven’t needed them at all in the last couple years of hitting the gym regularly
[mls9qmb] (score 2, diepte 1 OP) Thanks mate x
[mlq0hdg] (score 2, diepte 0) Compression socks!! I can’t say it enough!! They will save your legs!
[mlves2r] (score 2, diepte 4) Its better you don't know
[mlt5kym] (score 2, diepte 2) Just because your shoes/feet  aren’t bothering you in the moment, it doesn’t mean they’re supporting your body properly. Your shoes are more than likely the problem!

Get nonslip shoes / boots with support, they’re safer and worth the investment. Can be pricy, but so are Jordans ;)

I really love my Clark’s pro pace. I can work 8+ hours and my joints are happy. Just got boots from shoes for crews, $115 CAD. Super comfy so far.
[mlsbvjr] (score 2, diepte 0) I swtitched from Sketchers to Hokas and have been very happy. Occasionally my feet are sore after a long shift, but I find that the best remedy is to lay on the floor with your butt against the wall & elevate your feet!! I usually do it until my feet are tingly and then i get up!! 

When I first started Serving/Bartending i started going on 5-6 mile walks on my days off. Helped build core & leg muscles that support me throughout my shift!
[mlsi7wl] (score 2, diepte 0) I potentially disagree with the poster who said that you shouldn't get running shoes - I've been buying Asics Kayanos for years and they have been excellent. Given, my role is dual, as I wait tables at least as much as I bartend, but the cushioning and arch support are the best I've found. 

They are expensive though, and as I walk further because I'm serving tables I have to replace them every 6-9 months to maintain the benefits.

Personally I don't think that ankle support is important or useful, you need to start right at the foot, and the higher topped shoes restrict natural movement which can have repercussions all the way up your body.

As soon as I started wearing Kayanos I had improvement in the shin pain I was getting (and realised I had had ankle, knee and back pain that I was just used to!)

Asics do other cheaper "models" like the Nimbus, which I didn't find as good but TBH I think I might have been put together from spare parts and someone with better conformation might be fine; also if you aren't walking the same mileage as its 100% bar that might make a difference.

If you are interested in them try some in a shop then go to Asics Outlet online; cheaper. Also never buy this year's version; you can get the ones from the last 2 years -a lot cheaper. Finally - you're in luck because of your Y chromosome! Men's trainers (at least at Asics) are a bit cheaper for some reason. I'm female but I buy the men's ones for this reason, as well as my spare-part wide feet.

I have heard good things about Sketchers and they are much cheaper, but I cannot break my expensive Kayano habit because they are so damn good!

Good luck whatever you choose. Just realised it's been about 8 months so I'm going shopping....
[mltdnam] (score 2, diepte 0) I’m on the outlier here on this one, been in the industry 20 yrs 15 of those behind the bar.  33,m

I switched to barefoot/minimalist, wide toebox, zero drop shoes a few years ago and I barely feel fatigue in my legs/feet anymore, it would have to be a 16+ hour shift, My knees & back are thanking
me everyday. And I found some that are non slip!
[mltptaa] (score 2, diepte 0) Compression socks, dr Scholls insoles, good shoes that you change regularly, and stretching. Stretching can make a huge difference in foot, leg, and back pain.
[mls9pf5] (score 1, diepte 2 OP) Thank you brother, appreciate it x
[mlqbtjb] (score 1, diepte 0) How much money do you net after a 9h bartending shift in the UK ?
[mls9zg2] (score 1, diepte 1 OP) Minimum wage just went up to £10 and hour so £90 👍
[mlukn0o] (score 1, diepte 2) Jesus christ ...
[mluq7eg] (score 1, diepte 3 OP) What about yourself?
[mlvevzb] (score 1, diepte 5 OP) 🤣🤣🤣 i need to bro, please 😭
[mlvp6s8] (score 1, diepte 6) I worked fri/sat last weekend for 18h@20$CAD + 1370 cash
[mlvex6j] (score 1, diepte 5 OP) 🤣🤣🤣 i need to bro, please 😭
[mls9sjx] (score 1, diepte 1 OP) I find them comfy and the support helps tbf , but thank you
[mlrc5y2] (score 1, diepte 0) I got these super cheap George brand shoes that are non slip and have that padding insert. You can get those in the UK too. It looks nice for 15$ and pretty durable
[mls9wz7] (score 1, diepte 1 OP) Cheers mate, i’ll have a look
[mlwz69d] (score 1, diepte 1) Second this. Vans w comfy cush insoles are good enough for skateboarders why wouldn’t they be perfect for bartenders?
[mls9uzm] (score 1, diepte 1 OP) Cheers mate, everyone replying seems to have an issue with what shoes im wearing 🤣
[mlru3gw] (score 1, diepte 0) Honestly in addition to what people have already said;

Get used to it. 

My first 4-6 months behind a bar my legs were always sore it didn’t matter what I did, it’s a lot of new small muscles and ligaments most people aren’t used to using. 

Your body will get stronger and in combination with good shoes will have an easier recovery
[mlyj58q] (score 1, diepte 0) Not sure if it's the same there, but I'm in Aus and the selection of insoles is pathetic, both in terms of larger sizes and heavy duty designed for workers on their feet all day. We have the same brand just crappy range. So I order in from the states. Not cheap but absolutely worth every cent. I wear them with Air Maxs
[mm2ai3i] (score 1, diepte 0) Solid recommendations being given already- my 2 cents is get the waterproof version of whatever shoe you buy. Ive been saved from soggy socks so many times by doing this. Good luck!
[mmc2kzb] (score 1, diepte 0) I wear doc martens 1460s with compression sock (truly a game changer) and dr sholls inserts. 

Also, on the recommendation of my partner, I started using a lacross ball to do deep tissue massage on my thighs and back. You just place it between your body and tbe wall or floor, and let your body weight do the work. Highly recommend.
[mlubzp0] (score 0, diepte 0) Better shoes. Stretch

=== THREAD uxw8nh ===
SUBREDDIT: r/Target
DATUM: 2022-05-26  SCORE: 14  REACTIES: 41
TITEL: Best shoes for fulfillment tm?
POST (source_id=post):
I’m starting as a fulfillment tm soon and was told that fulfillment would be a lot of walking, which I’m not worried about (my last job was at an online retailer’s warehouse where I was picking orders for 10 hours straight on my feet), but wanted some opinions from people on what they think is a good shoe for being on feet and walking around for a extended periods of time? I’ve never really had a good experience/felt a difference with insoles, so I’d really appreciate some advice!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ia0n7ld] (score 14, diepte 0) I like wearing Nike Air Max, literally feels like I’m walking on clouds.. my feet never hurt when I’m at work
[ia0glbx] (score 12, diepte 0) Sounds like we should be asking you that question tbh. 

Personally I had a pair of hokas that worked well. Not the best looking shoes but the thick sole made a huge difference
[ia1q7hd] (score 7, diepte 0) Ultraboosts
[ia0pz3n] (score 6, diepte 0) I used to think fulfillment was the only department that walked a lot but after comparing my steps in GM and Style to fulfillment, there’s honestly not a huge difference
[ia0rxnm] (score 5, diepte 1 OP) I’ll keep this in mind when I try on shoes!! Didn’t think about air maxes for work, I’ve always thought of them as like “style shoes” if that makes sense!
[ia0o9yh] (score 5, diepte 0) any shoe that doesn't give you blisters +the dr Scholls for work inserts works perfect
[ia0sopo] (score 4, diepte 1 OP) Those inserts are putting in work with converse… what type of Dr Scholl’s do you use?
[ia0j078] (score 3, diepte 0) Adidas have never failed me. I have some Nike trail runners right now that are awesome because they have extra toe room (chronic ingrown toenails 😞). But with any shoes I always wear insoles with really good arch support!
[ia0kuss] (score 3, diepte 0) I started in fulfillment, to tell you the truth it’s all about what type of arch you have. I have low arches(flat footed). A stability shoe is what I used. Any good sporting good store can tell you what type you need. Cushion or stability
[ia0ncgy] (score 3, diepte 0) i wear converse with dr scholls inserts and it works super well. 25k steps with little to no pain
[ia100jv] (score 3, diepte 0) adidas ultraboost!
[ia19hc8] (score 3, diepte 0) I've been wearing Hokas for like 8 months now and they are great. They're not cheap but not super pricey- I think mine were around $130/pair and they last well
[ia2qsv3] (score 3, diepte 0) Another vote for Hoka. I wear the Bondi 7 and they’re cushy. I ended up with plantar fasciitis from working in fulfillment in the wrong shoes. Hokas saved me. What I ended up doing was instead of getting a pair and completely wearing them out I’d purchase a pair every 2-3 months using Afterpay. I just built the payment into my budget since I didn’t want to shell out that much at once. And if you rotate shoes they last so much longer. Also, the resale value on Hokas is pretty good on eBay so you could potentially recoup some of the cost of a fairly expensive shoe. If you’re only wearing them at work they tend to stay pretty decent looking. I think the most important thing is to stay on top of foot health because it’s so hard to come back from an injury.
[ia0gzpa] (score 2, diepte 1 OP) I actually used to wear a pair of new balance hiking shoes which I really liked but they ripped really quickly, stopped supporting my feet as well and I can’t find them on my past Amazon orders x.x appreciate the reply though, will be looking into some!!
[ia0srjc] (score 2, diepte 1) I use hoka clifton & bondi's myself and average about 40k steps a day. They are super comfy, ultra light and hold up pretty well.
[ia0jhzm] (score 2, diepte 0) I love my skechers!
[ia0jnyz] (score 2, diepte 0) Altras with super feet insoles we’re my favorite. Like hokas they are not the best looking, but very comfortable. I would suggest going to REI and buying a super nice pair of shoes, if they don’t work for you, just take them back.
[ia0t215] (score 2, diepte 1 OP) I don’t doubt that, I honestly just wanted to do fulfillment since I technically have the most experience for it, the department specific ones were also super high on the list but my location wasn’t hiring :(
[ia140w5] (score 2, diepte 0) fulfillment is also a good department if you’re trying to break into your new shoes for like winter yk doc martens or timberland ( off topics ) i wouldn’t recommend vans in my opinion just cuz the flatness (?) so anything really with cushion feel :)
[ia0f6mp] (score 1, diepte 0) Welcome to Target!!

You might be interested in our [Guide to Store Roles](https://www.reddit.com/r/Target/wiki/storeroleindex) - an index which answers to "What's it like to be a ____?" for every job inside a Target store, written by Target employees.

Also, be sure to check out our [Frequently Asked Questions](https://www.reddit.com/r/Target/wiki/futureemployeefaq) to see if your question is already answered.

We hope you find the answer your looking for! Good luck at Target and on r/Target!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Target) if you have any questions or concerns.*
[ioray52] (score 1, diepte 2) 40k damn
[ia0s8wa] (score 1, diepte 1 OP) I used to wear nmd’s to the warehouse job but they would get SO messed up from all the random, sudden appearing grime all the floor and I’d slip a lot :( but they were mega comfy! obviously you for sure didn’t have nmd’s in mind but that’s my only experience with adidas… any sort of nike running shoe tho I’ve had not bad but not good experiences with… I’ll look into trail runners!
[ia0sk0s] (score 1, diepte 1 OP) Skechers are usually really good!! Do you recommend a specific style?
[ia0ssrg] (score 1, diepte 1 OP) I actually adore the way altras look, do you have a specific style you recommend?
[ia2cwod] (score 1, diepte 2) I do think they are one of the better looking high end shoes, it’s just hard to get used to how wide the toe box is. They were a life saver though, my big toe nails had turned black and were probably about to fall off when I was wearing a basic pair of new balance’s. 
I wear the Torins, but this is definitely specific to the person what you think is the most comfortable. Any of their walking or running shoes would be good, just not the trail runners.
[ia0te6d] (score 1, diepte 1 OP) I actually have no clue what kind of arch I have (my foot isn’t exactly flat but it’s not exactly… arched. It might just be the hypochondriac in me though) what kind of stability shoe did you use?
[ia0v5hc] (score 1, diepte 2) Brooks Adrenaline or Nike Structure
[ia0vb3u] (score 1, diepte 2) A good shoe store can fit you, Dicks Sporting Goods or a running store should be able to
[ia0to4c] (score 1, diepte 1 OP) Thankfully I don’t get blisters or anything but I will definitely be buying a pair of Dr. Scholls (in as many different styles I can possibly find teehee)
[ia0w922] (score 1, diepte 0) Nike AirMax 200
[ia0wd9k] (score 1, diepte 0) I wear Vans SK8-HI GORE-TEX MET-3 and I love them. I go hiking in them too. Snow, mud, rain, sun. My favorite pair of shoes by far. The price is worth it
[ia0yknc] (score 1, diepte 0) New balance fresh foam 1080v12 and Nike zoom x invincible runs.
[ie6lioe] (score 1, diepte 1) Baller with the Nike zoom x
[ia10mqp] (score 1, diepte 0) Best shoes I’ve ever worn for work have been adidas with Boost. The Boost is the important part, not all adidas have it. Most recently I’ve been wearing adidas NiteJoggers, but UltraBoost or NMDs might look more appealing to you. No insoles needed in my experience
[ia18yl9] (score 1, diepte 0) if you can, go get fitted at a running store to get the best support possible
[ia1aql2] (score 1, diepte 0) Ditto on Hokas. If you’re near an REI and a coop member, you can return them for up to 12 mo. You won’t return them unless they’re incorrectly sized. Love my Hokas Speed Goat.
[ia1fskt] (score 1, diepte 0) I was wearing Adidas but eventually your feet become so worn down that no shoe makes a difference. Now wear chucks
[ia1p8f7] (score 1, diepte 0) I splurged and ordered from OrthoFeet. They had arch options and cushion, I love them and they saved my feet
[ia2n46j] (score 1, diepte 0) Nike tanjun are great for about 6 months of fulfillment. But they are cheaper so replacing them isn’t a huge issue
[ia2qabg] (score 1, diepte 0) i work on the truckline and on the style floor pad and run around a lot and i wear adidas with orthotic soles i think it is and they help,but any kind of thicker sole shoes honestly. whoever said air max is good too i agree
[ia2swem] (score 1, diepte 0) vans ultrarange have done better for my feet than any actual running shoes
[ia3pthl] (score 1, diepte 0) i love my new balance 990s but i replaced the insoles with some dr scholls ones and it’s def made a difference, hope you find a pair that works for you ! :)

=== THREAD 1qk26cz ===
SUBREDDIT: r/Construction
DATUM: 2026-01-22  SCORE: 11  REACTIES: 41
TITEL: What actually helps with foot pain after standing on concrete all day?
POST (source_id=post):
I’ve worked construction for years and have tried different boots, insoles, mats, etc.

Some things help for a while, but most seem to flatten out or stop making a difference.

For those of you on concrete all day, what actually helped long term, and what was a total waste of money?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o13rcea] (score 12, diepte 0) Put your feet up, like way up. Helps my knees and  calves too
[o14gzpk] (score 7, diepte 0) Beer
[o14egit] (score 4, diepte 1) This plus a foam roller on the calves changed my life honestly. Didnt realize how much tight calves were contributing to my foot pain until I started rolling them out at night. Hurts so good.

Also replacing insoles way more often than you think you need to. I used to run them into the ground but now I swap em out every few months and it makes a noticeable difference. They compress and lose support way before they look worn out.
[o13uyo3] (score 3, diepte 0) I usually run through a pair of superfeet orange by fall and get another pair. Good boots help as well. It might be time to see a doctor though, and see if you need special insoles made for your feet. It can get expensive, but you'll make no money if you fuck up your feet.
[o140muh] (score 3, diepte 0) A little foldable stool or chair. Preferably one with a shoulder strap of some kind. If it can fit in a work bucket/bag, even better. 

Why run when you can walk? Why stand when you can sit?

And, if you're at all worried about what others think? Fuck em. They will be so jelous of your dumb lil chair Im telling you lol.
[o18gv20] (score 3, diepte 1 OP) I really appreciate the advice. And so far it seems more money = foot comfort. It’s such a world wide problem it seems
[o16ln1d] (score 2, diepte 2) Rather than using a foam roller, I just use a section of 3" PVC pipe. It's a little bit more painful, which I figure means working better.

But the ultimate is to use an Olympic barbell, which weighs 45 pounds. Slide that along your calves and you'll be crying.
[o145a9u] (score 2, diepte 0) Rotating insoles, solid boots, and anti-fatigue mats helped our crew most. Stretch breaks matter too
[o18h66i] (score 2, diepte 1 OP) Thank you!!
[o14xmcd] (score 2, diepte 0) I solved it by not buying cheap shitty boots anymore. Redwings, Thorogoods, Keens, Danners, Timberlands, etc. basically all the 100-200$ level boots that I had to replace every six to eight months because they wore out. Spent the money on a couple pairs of Nicks and a pair of Whites. Any of the PNW brands mostly from Spokane, Washington area are fantastic. All leather traditional construction made by true Craftsman Cobblers by hand. Non of that fabric or fake plastic garbage. The last so much longer and are so much more comfortable. No more cheap insoles either since they literally mold to your foot over time and get more comfortable the more you wear them. Pricey but after a couple years you're money ahead. 

[https://nicksboots.com/](https://nicksboots.com/)

And to check them out and ask questions of the very knowledgeable staff like [u/Stoic\_sasquatch](https://www.reddit.com/user/Stoic_sasquatch/) or u/BigStetson  and even the owner u/Smowe  who are very active in the sub r/NicksHandmadeBoots
[o16m1kw] (score 2, diepte 0) Smoking a couple fatties always helps.
[o18upn9] (score 2, diepte 0) Compression socks!… yes, the ones seniors wear.  Sounds silly but good insoles and compression socks was a game changer.
[o1db44a] (score 2, diepte 0) Check your boot size.
I was a regular for years.  Then with age arches started falling.  Now i need a wide.
[o13aj2i] (score 1, diepte 0 OP) Why was my post removed?
[o13pywg] (score 1, diepte 1) A good question, from a wise jedi
[oapklbx] (score 1, diepte 2) the calf rolling thing took me years to figure out. always thought foot pain was a foot problem but the calves are doing half the work holding you up all day, soon as they tighten up everything downstream suffers.

the insole point is dead on too. most blokes run them until they're visibly stuffed. problem is once the foam compresses flat it doesn't spring back, you're basically standing on cardboard. six to eight weeks and i'm out, feels wasteful but the difference is real. your feet notice before your eyes do.
[o141xpm] (score 1, diepte 0) Do you lock your knees? That might be making things worse: [https://effortlessposture.com/blog/dont-lock-your-knees/](https://effortlessposture.com/blog/dont-lock-your-knees/)
[o1434bn] (score 1, diepte 0) Amazon ultra sound machine has helped me.
[o16axuw] (score 1, diepte 1) Which one did you get?
[o148wkk] (score 1, diepte 0) Do you have those "The Good Feet Store" commercials on tv in your area? It's probably a regional thing but it might be worth looking into?
[o14errj] (score 1, diepte 0) Heroin
[o14fg3q] (score 1, diepte 0) Have you tried custom orthotics. Took me years to try but it eliminated foot pain on long days, knee pain which surprised me and most lower back pain. 

I didn’t realize I walked on the insides of my feet. The orthotics rolled my feet out so it’s spread across.
[o18h24j] (score 1, diepte 1 OP) That seems to be the route to go, they can be a bit pricey as well
[o18lfca] (score 1, diepte 2) It is. Think here in Canada it was close to 400$ and my medical plan covered half or a bit more. 


But you take that and divide it by the amount of hours on your feet at work and it’s cheap. 

Another think they mentioned is that really shouldn’t keep even good boots for more then a year. What happens is you wear your soles out based on your walk and then it builds on itself how your walking. 


But after orthotics and I’d grab my work it’s any day over any other footwear just because it’s so comfortable.
[o14fg93] (score 1, diepte 0) Yoga and or working out is what solved it for me.

Also those Adidas slides with the textured soles
[o14gkl9] (score 1, diepte 0) Take a shower, het relaxes and sit in a chair, take a basketball and roll it under your feet back and forth. It kinda massages and relieves the pain somehow. Its one of those crazy things an old man at work told me and it works.
[o14gobf] (score 1, diepte 0) New shoes/boots. Everybody has their favorite brand, so I am not going to bother with that specific, but throughout my working life...

 pain = buy new footwear.

As a rough framer that meant new cross trainers 3-4 times a year. That job is pretty rough, on concrete 95% of the time, and tore up shoes in a hurry.

Factory worker currently, on concrete 100% of the day. New boots about every 9 months.

As soon as I feel knee pain or foot/ankle... off to the shoe store.

Pops was a used car salesman, and I off hand mentioned my knees hurt back in my mid-20's. He's like, go buy new shoes dumb ass. I've met so many people that buy cheap shit foot wear and it is the one thing manual labor can not afford to cheat on.
[o14r5x9] (score 1, diepte 0) Foot rollers for the bottoms, but I found most of my pain to be on top of my feet. Firm little lumps that hurt when touched, but broke up quickly. I was actually able to do stuff after work
[o14ucqi] (score 1, diepte 0) Exercise and trying to lose a bit of weight of possible, I tore my meniscus at work couple years ago started doing physio. The simple exercises took my back pain, knee pain away and helped with the feet. ALSO good arch supports. I went and saw a podiatrist years ago when I was lifting weights my feet were flat he said. Belive it or not my wife scoffed and said just get some Birkenstocks. I said " I ain't wearing no dykenstocks!!". Now I recommend them to absolutely everyone that says they have sore feet! Best sandals in the world and I wear them all the time when not working. Haven't had foot pain in a while. I currently wear timberland work boots with the orange foamy insoles and replace as soon as I feel the slightest pain. Also unfortunately I replace my boots once a year my wife and different shoe places I went to they all said replace often  mid soles and out soles screw your feet up when they break down.
[o18hjhk] (score 1, diepte 1 OP) I’m 5’9 and 150 lbs it’s definitely not a weight issue, and I also find myself replacing boots or insole more often than I should. Birkenstocks eh? Interesting
[o19weus] (score 1, diepte 2) Ya man, Birkenstocks I didn't believe her but I absolutely swear by them now. They actually last quite a while also. They're a bit of an adjustment when they are brand new they are pretty stiff and solid but after the leather and cork soften a touch they are the best! I wear the two strap black leather ones. Birks also makes inserts for shoes but I've never tried them. They also make shoes in just realized I have two pairs of birk shoes now also. Curious of your feedback if you try that route for your feet good luck man!
[o14x7qi] (score 1, diepte 0) I had pretty bad planter.  I went to redwings shoe store and did their orthotic machine test (it's free) and bought the insoles they recommended.  I also bought some new Irish setters, my preference,  and my pain was gone within a week.   Been solid for the last 3 months.
[o15cyeb] (score 1, diepte 0) Good boots; blundstones 
Insoles; high arch for me
Stretching/ exercise 
Rest and 👌
I had bad plantar fasciitis for 18 months and only rest after work and good footwear made me better✌️
[o15kdr9] (score 1, diepte 0) Wedge sole boots.
Yes they are heavy but they almost completely eliminated my foot pain and night time cramps, and i weigh 280 and sprint up stairs and jump out of my truck bed.
[o15rpu9] (score 1, diepte 0) Sitting
[o15xo91] (score 1, diepte 0) Med massage. It’s a vibrating foot massager.
[o163i8r] (score 1, diepte 0) I swapped to ariat Rebar lift boots and haven’t looked back. I was walking 60 miles a week on concrete and asphalt in those things and my feet never hurt. I can stand on steel all day and same thing. I used to put insoles in every single boot I ever owned till I bought those. They have a plushness to them like a running shoe.
[o16dbtb] (score 1, diepte 0) Foot massager from Amazon https://a.co/d/2M2UUUX worth every penny I swear 

Also do this after you shower so you don’t stink it up 🤣
[o16u9y6] (score 1, diepte 0) Golf ball rolling under your foot.  Epsom salt soak in warm to hot water.
Those insoles wear out replace often.
[o18m3gx] (score 1, diepte 0) Danner boots…I never turned back.
[o1bu4y6] (score 1, diepte 0) You ever go to a foot doctor in get real in soles not crap the boot store sells or your local drug store.There worth the money if your feet are shit and your insurance covers it mine covers two pairs every two years.
[o1h3gur] (score 1, diepte 0) Switched boots and got the inserts you put in the oven to form to your feet. My feet used to sting after work being on concrete all day. Switched to the Redwing Kingtoe waterproof composite toe paired with the redwing oven inserts. That was 10 years ago havnt had an issue since and tell everyone who complains about foot pain to try this route.
[o1hsdfv] (score 1, diepte 0) Better boots
[o1ktqf4] (score 1, diepte 0) I've worked in a warehouse and also at a hospital in the past. Both jobs involved walking on concrete floors for 9-10 hours a day. My solution: get an oilfield job, where I am walking on dirt/gravel most of the time. Even in -45C windchill, it's still better than walking on concrete.
[o1oz6yg] (score 1, diepte 0) My girlfriend of 5 years rubs my feet and calves almost every night to put me to sleep
[o1sazw8] (score 1, diepte 0) I work in construction and I wear high quality running shoes.. granted I'm an installer and don't have to worry about smashed toes but all my peers that wear work boots are always complaining about foot pain and I'm flat footed and never have any. Nike or brooks
[o1tecqo] (score 1, diepte 0) Go to a podiatrist
[o1ve0l7] (score 1, diepte 0) I’ve worked on concrete for 40 years and I only wear Wolverine composite toe.  Make sure they are the style that is a Durashock or equivalent.  Made for concrete.  Change out the insoles every 6 months.  I used to wear them 3-4 years but as I get older I change 18 months.  Every pair that I have given to younger people who buy cheap boots have thanked me.
[o80qi46] (score 1, diepte 0) ive been doing construction for over 20 years and foot pain on concrete wears you down different than most think. most guys spend money on boots when the problem isnt really the boot. the boots just sit on top. whats underneath matters way more. ive tried every combo you can imagine. cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. need insoles that maintain their structure through a full shift. most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again. the real killer is when your arch collapses. once the arch flattens, the pressure redistributes to your heel and ball of foot and thats when pain starts escalating. spent years thinking i just had bad feet until i realized the insole support was the bottleneck. switched to insoles designed to hold heel cup structure and arch support all day without flattening. within a week the difference was night and day. pain during work dropped like 60 percent. thats not from better boots. thats from insoles that actually hold their shape. the arch support matters most. when the insole locks the arch, your foot stops moving around inside the boot, pressure distributes evenly, and the fascia doesnt keep overstretching. been in construction long enough to know most solutions are half measures. but insoles with real engineering actually work. not the soft foam garbage. need the kind that maintain integrity through 8 to 12 hour days.
[o8633ew] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o866ua0] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o867a15] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o867egs] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o867kxt] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o8681a4] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o8686b1] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o868b68] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
[o868g6x] (score 1, diepte 0) oblem isnt really the boot. the boots just sit on top. whats underneath matters way more.

  
ive tried every combo you can imagine. Cushioned soles, gel inserts, expensive boots, all that stuff. here is what actually made the difference. Most insoles compress after a few hours on concrete and then youre basically walking on a hard floor again.

  
when the insole locks the arch, your foot stops moving around inside the boot and pressure distributes evenly. Been in construction long enough to know most solutions are half measures. But insoles with real engineering actually work.
(3 reacties met lagere score weggelaten)

=== THREAD 1u5o2nf ===
SUBREDDIT: r/flightattendants
DATUM: 2026-06-14  SCORE: 5  REACTIES: 41
TITEL: My poor feet
POST (source_id=post):
I've been a flight attendant for a few months now, and I was wondering how you all deal with sore feet given the footwear requirements. Do any of you see a reflexologist? Do compression socks work? Insoles? My feet need serious help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[orm8yfb] (score 18, diepte 0) I switched to wearing an extremely low chunky heel (Clark’s) the entire work day. They aren’t the cutest but they are uniform compliant at my airline and I don’t have to mess with changing shoes all the time and there is no metal on them so no worrying about taking them off when I get randomed. Keeping it simple makes the work day easier. They don’t beat my feet up at all so it sounds like you just haven’t found the right shoe yet! It takes time to figure out what works for you
[orm9z1n] (score 17, diepte 0) Change into flats, put your heels by the door, they'll get really cold. When you change back for landing the cold shoes will feel really good on your feet.
[orm789t] (score 11, diepte 0) as soon as the door closes,  
change into what works for you
[orofow9] (score 7, diepte 2) Up in the air you can't? I mean I know at my airline we definitely couldn't for taxi takeoff landing, but up in the air we have carts out and open, people in the exit row have their trays down and bags out, etc
[orm6omu] (score 5, diepte 0) Compression socks really work and not only for swollen feet! I get compression tights prescribed by a doctor, my feet still sometimes hurt on long flights but I don’t feel like I’m going to die. Also if you fly on an aircraft that has floor heating, maybe your feet hurt because of that (I noticed that mine hurt more when the floor is heated).
[orodj4j] (score 5, diepte 1) We cannot put shoes or anything by the door as you're blocking the exits in case of an emergency...
[ormtdv2] (score 5, diepte 0) Jobst makes compression stockings that look like a knee-high.  They are pricey, but they work great.

I had custom inserts made at roadrunner sports.  They customize them while you wait.  And they are a lifesaver.  Please ensure you can remove your shoes inserts if you want to use customized ones. Good luck!
[orm7aqp] (score 3, diepte 0) At my airline we can wear athletic shoes in the pant. I carry two pair and change each day. Are you able to change into a service shoe in the cabin? Aldo dr scholls inserts make help.
[ormojtz] (score 3, diepte 0) Insoles + low heels works for me
[orn5zm6] (score 3, diepte 0) Compression tights and GOOD shoes. My shoes are like $150/pair. They’re by Artrex, expensive, but 100% worth it. They’re sooooooooo comfy! I can wear them for a 12 hour day and be fine. I have insanely high arches, so I need shoes with GOOD arch support. I’d recommend seeing a podiatrist and possibly getting custom orthotics.
[ornce23] (score 3, diepte 0) Good shoes is a must
[orp00ob] (score 2, diepte 3) You're right. I read the comment too fast, didn't see them mentioning putting the shoes back on before landing😊
[orpywd5] (score 2, diepte 4) That was the whole point of my comment, you put them back on when they're cold.
[orpyo47] (score 2, diepte 3) Not to mention some FAs literally stick things between the door and handle on Boeings and on top of the hinge of the Airbus.
[orozu5d] (score 2, diepte 2) I don’t change my shoes anymore but I did for years and always placed them tucked in by the door. I had them out of view and easy to move if necessary. They were never in the way
[orpy8ul] (score 2, diepte 2) You're not opening doors inflight.
[ormiunm] (score 2, diepte 0) I have ugly ass Kuru shoes i wear when the door is closed (made for people with messed up feet like me) you can use your hsa $ to pay for them. 

I also wear compression socks from Feetures under my tights (also paid for with hsa $)
[oroganq] (score 2, diepte 0) I wear platform loafers made by Naturalizer, as in about a 1 inch platform, 2 inch heel, fantastic shoes. No need for insoles. I walk 3-5 miles every work day and never have a problem. I also wear calf length compression socks and Sigvaris compression tights.
[ort1hrk] (score 2, diepte 0) Fix your shoes and you’ll fix your foot issues. 

I wear Dansko “Fawna” with a an insert that I bought from my podiatrist that was like $80. It’s not custom but helps with plantar fasciitis. 

I think nobody is mentioning that they see a reflexologist because nobody does. 

My foot pain/issues also improved dramatically when I lost a little bit of weight.
[oru6ol8] (score 2, diepte 0) I love the look of heels, but it will never stop making me laugh that we are apparently “there for safety” yet required to wear shoes which are 100% unsafe. We are a million times more likely to get injured in heels. 

I love that much of corporate America has embraced suits with a clean pair of Nike Air Forces. Hopefully one of these days, the airlines will catch up. Even girls going to prom and brides are doing cute sneakers with their dresses!
[orv776e] (score 2, diepte 1) totally agree with you. it's a joke that we are safety professionals but supposed to wear shoes that will actually slow us down in an evacuation. there's definitely still some misogyny here when women are supposed to look like dainty girls in high heels. can't wait for aviation to catch up!
[os3nv8r] (score 2, diepte 1 OP) The problem with most reflexologists is that they offer a meh foot rub. However, through a coworker, I found a place where they work from the knees down to the toes and don't practice that foot chart mumbo jumbo. Unfortunately, I am not always in that city.

​But when I am, I swear they give me a new pair. Their work lasts for days.
[p5j5fal] (score 1, diepte 1) Hello what sort of doctor?
[p5kcjhm] (score 1, diepte 2) By a general practitioner! I just said that I’m a flight attendant and need medical grade compression tights. In my country we get a few pairs a year covered by medical insurance, that’s why I ask a doctor
[orm8ark] (score 1, diepte 0) Def talk to a podiatrist!! They can help get you compression tights or suggest shoes/insoles that better fit your feet.
[orni6s9] (score 1, diepte 1) Plantar fasciitis?
[orobh69] (score 1, diepte 2) Yep. And flat feet.
[orocsvo] (score 1, diepte 3) Same here- I'm not a FA (yet) and the footwear restrictions have me a little worried, but I figure I'd cross that bridge whenever it's my time to get there.
[orps0x4] (score 1, diepte 3 OP) Do you wear orthotics or use insoles?
[orps6c6] (score 1, diepte 4) No. With Kuru I don’t need them!! Best shoes ever. I have 4 styles
[orw937s] (score 1, diepte 1) I have really high arches too. Any chance you could post the shoe name?
[orwalfy] (score 1, diepte 2) They’re the Aetrex Mary Jane’s. :) I don’t remember the name, but they’re soooooooo comfy.
[p3fwgz5] (score 1, diepte 1) Hey just curious, I’m looking on the Aetrex website and was wondering, do they hold up well against the carts? I got a pair of Vionic uptown Mary Jane’s a couple months ago for service shoes and I LOVE how they feel and how flexible they are, but unfortunately my right shoe is already significantly chewed up from the brakes. The Aetrex Erica casual sneakers look like a dream, but I don’t wanna end up in the same situation I’m in now with the leather peeling. 

https://preview.redd.it/dmjh8j30a5jh1.jpeg?width=1179&format=pjpg&auto=webp&s=53a5bf81957bd818c682ec2b5f31dd61196d999e
[p3gpt60] (score 1, diepte 2) I’ve had no issues with my Atrexs on the cart!
[p3gybr4] (score 1, diepte 3) Thank you that’s so great to hear! My poor vionics 😭(well the right one anyways lol) this is after 2 months   


https://preview.redd.it/op8apx9b36jh1.jpeg?width=3024&format=pjpg&auto=webp&s=e48bad275db8711d6d47c802659be1133f491c7f
[ornpfkg] (score 1, diepte 0) I wear Dansko clogs in flight. They’re like $150 but well worth it.
[orod5j6] (score 1, diepte 0) I wear compression stockings, do pedicure (remove all the calluses etc), change into flats for serving, during layovers I put on relief patches on my soles and sleep with them, I also have some voltaren gel to put on my leg muscles
[p5j5khy] (score 1, diepte 1) Which naturalizers?
[orpsu3x] (score 1, diepte 0) I see a podiatrist. I wear custom made insoles. I feel much better now. I remember getting to the hotel everyday with my feet unbelievably sore.
[orsedqa] (score 1, diepte 0) Compression stockings/socks.
[oruihk9] (score 1, diepte 0) Ok so I got the Clark’s pumps, and the thin cloth covered gel insoles off Amazon. For 20$ and it’s amazing compared to before! I’ve tried many different expensive shoes and those work the combo relieved my heel and ball of my foot pain but I’d say about month 5 the pain is not so noticeable but I also wear flats in service that helps so so much!!!!!
[oruruwc] (score 1, diepte 0) All depends on what shoes work for your feet! You need to really go through a few to find your perfect pair. Ive been buying the same pairs for about 10yrs now and its because I know they work. And you also need to get a good pair on service shoes to wear for service. And great layover shoes! Your going to have to really invest in your feet for this job otherwise you'll you wont make it long term. Try the Sofft brand! They are pricey and very rarely go on sale but as a girl with plantar fasciitis I can work in all day!
[orw8cxz] (score 1, diepte 0) Medical compression tights, Clark's Emslie Lulin Pumps, and orthotics from Aetrex. I can work 12 hour days in my heels no problem.
[orxfwfo] (score 1, diepte 0) As a non flight attendant but as someone who walks miles every day in safety compliant but less than stellar footwear… yes- insoles help, compression socks help, and a visit to a podiatrist is an excellent idea! If you have the time and funds a pedicure and/or a back, butt, legs and feet massage is well worth it- when you make the massage appointment tell them what you do and what hurts- then make sure to repeat this information to your massage therapist at the very beginning of your session. I learned that while the front desk can match you with the most appropriate therapist they don’t always tell the therapist. 

I have always believed that reflexology was about treating other parts of the body by manipulating the hands and feet. The rest of me is fine, I need my hands and feet cared for.
[os41ief] (score 1, diepte 2) That sounds amazing! I have a local massage therapist who ‘gets’  the situation and a chiropractor (of all things) who uses heat and e-stim to relax and soften the muscles before “adjusting”- I don’t buy into most of the chiropractic mumbo jumbo but this guy… I’ve gone in unable to stand straight or reach to put socks on and left feeling perfectly normal. 

If you find yourself on an extended stay- EWR, PHL, TTN, or TEB- I know a guy and a gal…
[os6w95b] (score 1, diepte 0) I happen upon a pair of shoes on marketplace for $13 and I said OK cool let me just give them a try because I had been buying them on Amazon and they were like 50 bucks. They have been some of the most comfortable shoes I have ever worn and it’s because they have a combination of a chunky heel, 2 1/2 inches, and a small platform on the toe. So that cuts down the actual stress on my arch and how much my foot is forced into the high heel position. I still change out of them while I’m on the plane and into my flats, but when I’m in the market for another pair of shoes I will be looking for the same combination. Lower chunky heel, and a bit of a platform on the toe
[ormc4ed] (score 0, diepte 0) My feet hurt the first 6 months but idk if I used to it now or numb but it’s not as bad a year in a half in.
[ormetxx] (score 0, diepte 0) I bought nice looking dress style shoes, but made for people on their feet all day.  Also bought some nice, quality compression socks from Wellow.   And TreadLab insoles since I have super high arches.   And ever since then (this was 4 weeks ago that I bought the stuff), my feet never hurt after long flights.     Well worth the money.
[ormh4ne] (score 0, diepte 0) I wear low chucky heels..the one I wear is Mary Jane style by Earth… they are pretty comfortable honestly. & tend to have deals often so I got them for around $30.

Then as soon as the door closes, change into flats. Sometimes I would opt for pants instead so I don’t have to wear heels. This gives my feet a rest.
[ormi52e] (score -2, diepte 0 OP) Is there any reason why no one so far has posted that they see a reflexologist?

=== THREAD 6kw7v2 ===
SUBREDDIT: r/army
DATUM: 2017-07-02  SCORE: 24  REACTIES: 41
TITEL: Does anyone else's feet fall asleep at 2 miles into rucks?
POST (source_id=post):
I got Air Assault in a couple weeks and as I prepare, my feet always fall asleep after mile 2. Obviously I keep rucking but it's merely annoying. Anyone have any suggestions or tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[djp9bdq] (score 61, diepte 0) Boots are too tight. If you're trying to prevent blisters, just double up socks
[djp9x03] (score 44, diepte 0) Anyone elses dick get hard when doing Amry stuff?
[djp9y6c] (score 43, diepte 1 OP) Only during SHARP briefs
[djpcl48] (score 25, diepte 1) Only when the dick flap on my IOTV hits my junk repeatedly
[djp9ipv] (score 24, diepte 1) Gloves are too tight
[djp9f5q] (score 20, diepte 1 OP) Hm, I see whatcha mean. I'll loosen the laces next time
[djpb04f] (score 15, diepte 4) If you wink at me again you better be prepared to kiss me.
[djp9jan] (score 13, diepte 2) Nice.
[djpcsca] (score 13, diepte 5) 😘
[djp9v8g] (score 12, diepte 2) Well the trick is not to use the same socks. Use the black dress socks, then slip some green issue socks or whatever over them. I used to do that but I switched boots and never needed to again.
[djp9d57] (score 11, diepte 0) My hands used to when we carried weapons
[djp9i3o] (score 9, diepte 2) Also, look up different ways to lace your boots. As long as it's in regs, you can do what works for you
[djpah5s] (score 8, diepte 3) An older dude I worked with used to use 550 for laces. He would lace from the bottom eyelets to the hinge part of the boot and tie that off. He'd use a different length of 550 to tie from the hinged part of the eyelets to the top. He said that he liked them different tighnesses for rucking long distances. Never tried it myself.
[djp9msc] (score 7, diepte 3) ;)
[djp9sfy] (score 5, diepte 1) I never tried this.  I was always worried about bunching causing blisters.
[djpc0z4] (score 5, diepte 3) This is what I did during BCT and every ruck since then.
[djp9laj] (score 5, diepte 3) I recommend the opposite. Use old boots for 6 and 12 mile march, use the newer ones for all the other days.
[djpxqvr] (score 4, diepte 2) Isnt all Army stuff Amry stuff, but not all Amry stuff is Army stuff?
[djp9dl6] (score 3, diepte 0 OP) Edit: these are also newish boots as well
[djp9g8g] (score 3, diepte 1) The AASLT school recommends you not to break in new boots during the course. Find your old comfy boots, get them to a tightness that's comfortable and use them. New boots have a chance of getting wrecked in school
[djp9p70] (score 2, diepte 4 OP) Gotcha. I'll still continue to attempt to break in these new boots prior to going because running in them is much better lol
[djpd7vr] (score 2, diepte 6) > Deglopper

As in [This Guy](https://en.wikipedia.org/wiki/Charles_N._DeGlopper)?
[djpd7yi] (score 2, diepte 7) **Charles N. DeGlopper**

Charles Neilans DeGlopper (November 30, 1921–June 9, 1944) was a soldier of the United States Army who posthumously received the Medal of Honor, the highest award of the U.S. military, for his heroic actions and sacrifice of life during the early stages of the Battle of Normandy in World War II.

A Grand Island, New York native, DeGlopper was the only soldier from the 325th Glider Infantry Regiment to receive the Medal of Honor. He was also the only World War II soldier from the 82nd Airborne Division of the U.S. Army to receive the award for action during the Normandy Campaign.

***

^[ [^PM](https://www.reddit.com/message/compose?to=kittens_from_space) ^| [^Exclude ^me](https://reddit.com/message/compose?to=WikiTextBot&message=Excludeme&subject=Excludeme) ^| [^Exclude ^from ^subreddit](https://np.reddit.com/r/army/about/banned) ^| [^FAQ ^/ ^Information](https://np.reddit.com/r/WikiTextBot/wiki/index) ^| [^Source](https://github.com/kittenswolf/WikiTextBot)   ^]
^Downvote ^to ^remove ^| ^v0.24
[djpe5pt] (score 2, diepte 7) Yep yep
[djpebn1] (score 2, diepte 8) Cool
[djqtxck] (score 2, diepte 2) :)

Hi, I'm new here. Can you show me where the conexes are?
[djqf2z5] (score 2, diepte 0) I don't know about feet but I've been liable to start falling asleep on night rucks longer than 12 miles...
[djqw4rs] (score 2, diepte 0) That's happening because your feet are swelling (totally normal) and you tied your boots too tight. Tie them normally and wear two pairs of socks if you wanna stop blisters 

You should stop you after about 2 - 3 miles and loosen them up to comfort according to how much your feet swelled
[djpcvef] (score 1, diepte 4) Interesting
[djpeir2] (score 1, diepte 5) I know, I thought about it and figured that since he was a batt boy back in the 90s he knew what he was doing, but I wear Garmonts and they have the ball bearing eyelet at the ankle and that does the same thing so I never tried it.
[djpek28] (score 1, diepte 6) I have the nikes and plan on getting another pair. Haven't had to change the laces or lace pattern on em
[djpg2ha] (score 1, diepte 2) Liner socks or knee high panty hose under your rucking socks will do the trick. 

Some guys do a liberal amount of lotion to avoid blisters. Never personally tried it. I go for the panty hose route and haven't had a blister in a hot minute
[djpcr3x] (score 1, diepte 1) I wear a pair of toe socks underneath my normal socks. Works like a charm.
[djp9srx] (score 1, diepte 5) Of course break in the boots. You do have a couple weeks like you said. If you have any of questions let me know. I graduated at Bragg this year.
[djp9vly] (score 1, diepte 6 OP) Awesome. Thank you man. I'll for sure hit you up about your experience with the lay out on day 0 later lol
[djpbjey] (score 1, diepte 2) 2-44th?
[djpcs00] (score 1, diepte 3) Nope
[djpd46x] (score 1, diepte 4) At Campbell?
[djpd4ou] (score 1, diepte 5) Deglopper at Bragg
[dlura7a] (score 1, diepte 0) If you want to spend $12 for a pair of socks, Darn Tough and Fox River are both excellent
[djp9j18] (score 0, diepte 2 OP) For sure. That was my plan. The newish boots were mostly for the ruck as I hate the clunkyness of my old comfy boots
[djpoqk3] (score 0, diepte 1) Not sure about Amry but maybe army stuff yeah

