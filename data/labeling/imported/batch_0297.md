# Label-batch batch_0297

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
Schrijf het resultaat naar `batch_0297.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1gy2qgh, 1i4k8z4, 1karrag, omxti2, p0p3jp, v2lb3p, jay69q).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1gy2qgh ===
SUBREDDIT: r/Chefit
DATUM: 2024-11-23  SCORE: 0  REACTIES: 40
TITEL: does anybody has a recommendation for chef shoes
POST (source_id=post):
im tired of feeling my feet super tight i feel i get more tired because of it

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lylfycv] (score 9, diepte 0) I gave up on finding a good pair. It doesn't matter how much I spend on them, they still fall apart within a year. Or they don't have good arch support, and if they do it costs $120 bucks.

I've started buying the shittiest black nonslips I can find at Walmart/target and then I go to a show store to buy good insoles. The insoles need to be replaced every two to three months for me, but they are pretty cheap. And most importantly my back doesn't feel 30 years older than the rest of my body.

Good luck in your search!
[lyliyzk] (score 6, diepte 0) Birkenstocks.
Saved me from a lot of agony I had for 4 years.
I started with the superbirkies but they literally fell apart after weeks.
Getting the money back was never an issue , support is good.
Now went for more expensive pair,  hope they last longer.
[lylhmre] (score 5, diepte 0) I liked the shoes 4 crews. The leather Ollie were water proof enough for spills or cleaning the floor and have a removable insole if you want to get something with more support
[lyloap2] (score 4, diepte 0) This question gets asked all the time. There are several good answers, but the best advice I ever got is to get a second pair and rotate them daily. Shoes take a day or two to relax after being stood on all day.
[lymbyov] (score 2, diepte 1) Dr. Martens is the way to go. Much more comfortable, durable and kind of fashionable too. My Birks pair broke after a few months. I currently have leather shoes that are made for long hours standing up. Worth the money.
[lylmmq0] (score 2, diepte 0) I never had success long term with any kitchen shoes. They just fall apart or get greasy or crack.  I highly recommend Sika clogs if you are going to be on your feet for 12 hours a day.  They are hard to break in for the first time, but I will never go back after. I think I have had the same pair since 2011 but I could be wrong. Better than Birkenstocks also.
[lylwptb] (score 2, diepte 2) I just wipe them off with a towel.  They are birchwood soles so the insides are always clean.  The leather is super easy to clean with a wet cloth.
[lynldke] (score 2, diepte 0) Keen waterproof mid size Chelsea boot. Have mine for 3 years still in great shape
[lyofclo] (score 2, diepte 0) I runn around on boots all day lol. 
Red wings all day son
[lyoluox] (score 2, diepte 0) I am about 4 years into a pair of Merrell Jungle Moc nonslip leather slipons. Great R.O.I. at that $140 price, but I will have to replace around March of next year because the soles are almost worn off, not detached or anything, just not much tread depth remaining
[lylvowi] (score 1, diepte 1) How do you clean them??
[lymuzxt] (score 1, diepte 3) Wow that's awesome!!
[lynmdx4] (score 1, diepte 1) This is key
[ok062ma] (score 1, diepte 1) I also change out my socks.
[lylpkgb] (score 1, diepte 0) Birkenstocks
[lylqo41] (score 1, diepte 0) Keens or Merrell's
[lylrwr8] (score 1, diepte 0) For the price of any other recommendation in this thread you could get like 5 pairs of Sketcher’s and rotate them out so they never get old. Maybe make it 4 instead and buy some nice insoles too.
[lylubsv] (score 1, diepte 0) I've been happy with the shoes from Mark's Men's Warehouse. The Dakota brand has a wide range of non slip shoes made for kitchen workers. They all hover around $100cnd
[lyluc8h] (score 1, diepte 0) doc martens chelseas.  the soles are stitched on so they dont fall off.  they have the best non slip tech ive used.   they are pricey but theres a black friday sale going right now so you can get a pair 40% off.  No half sizes tho, so go up half a size if you need a half size or they will be too small.
[lylujsx] (score 1, diepte 0) 32 years, no issues, Birkenstocks Tokyo or Boston, if poor profi birky
[lym4zlw] (score 1, diepte 0) Birkinstock Professional Clogs, to be precise.  You do have to replace at least the insoles every 1-2 years, but I've been wearing that model for more than 20 years now, and they're great.  Depends a bit on what your workday looks like, though:  They are great for standing and not so good for walking around.  Extremely wide, so maybe not the best if you have narrow feet.  People with narrow feet I've talked to seem to like the Dansko clogs.  Better arch support on those.
[lym5ca7] (score 1, diepte 0) Steelites slip ons. They last a couple of years, but at £40 a go, I'm quite happy. Steel toe, non slip sole, kick them off if you get drips in. Easy!
[lym7fff] (score 1, diepte 0) I got the Dr. Scholls Harrington II

They're quite comfy and tough, however they're starting to "peel off" and I purchased them in April
[lymc403] (score 1, diepte 0) Sika footwear has been good to me
[lymicxg] (score 1, diepte 0) I heard berks are good or crocs do some. 

I personally can’t get anything good because they don’t have the right arch support
[lymjrl2] (score 1, diepte 0) Gerba.
[lymkvkk] (score 1, diepte 0) I tried the Super Birki two separate times, both times they cracked right where they should flex in the front, right by your big toe, within two weeks of buying.

I’ve worn Dansko, crocs, and Doc’s over the years but none have done me as good when it comes to comfort and slip resistance than the Shoes for Crews Bloodstone clogs.  They are taller with a lot of padding, but not narrow which make it easy to roll your ankle if you need to move around quickly.  And they also are able to be cleaned out with the sprayer in the sink.  Just take the insoles out, and I believe you can run them through the dish machine (don’t quote me on that)
[lymyddf] (score 1, diepte 0) I've tried them all. Bout to buy Crocs on the clock Sneaker for the 2nd time because I like them that much. They cost about $60. Super worth it.
[lyn0urn] (score 1, diepte 1 OP) yeah thats the winning option for me i will get them today and for christmas some Birkenstock  to be at home lol
[lyna7uw] (score 1, diepte 0) Crocs. Pretty comfy and lightweight. No ventilation tho so my feet just gets sweaty. But comfy. Don't buy Walmart ones they last like 2-3 months.
[lynbzzy] (score 1, diepte 0) Unfortunately, there's no 'right' answer - it's different for everyone. That said, I wore Crocs for damn near 20 years, till I developed plantar fasciitis in my left foot. Bought some Birks that did pretty well, but I'm thinking of trying something with a little more cushion. Maybe Snibbs or Mise.
[lyned44] (score 1, diepte 0) I just got a pair of keens non slips and they are amazing. Don't know how long they will last but I'm going to buy a second pair to switch them out daily.
[lyned7f] (score 1, diepte 0) Dude, this topic is here every week, why not search for it, before you make a post
[lynm2n5] (score 1, diepte 0 OP) i usually don't get back pain but the company i work with gave me some new balance from shoes for crews and i been suffering lower back pain since then im 29  i don't think it can get worst from using crocs
[lyo2n6o] (score 1, diepte 0) Shoesforcrews.com
[lypmcu4] (score 1, diepte 0) About 90% of the kitchen world use Kitchen Crocs. Wear them all day, hose them down at the end of the shift and let dry for the next day.
[lypyen2] (score 1, diepte 0) For me Croc Bistros have served the best. I can’t handle the break-in period for birkies. 

My current pair of crocs have been going for close to 2 years of daily use and they’re still in great condition. I also find them super comfy. I include a gel in-sole for extra comfort and support.
[lyqn9er] (score 1, diepte 0) i wear snibbs and they are a lot of money.  however, i work 50+ hours a week and able to keep running all day because of the orthopedic support.
[lyul7nc] (score 1, diepte 0) I’ve been using a pair of doc martens for over a year now. Going to have to replace it soon due to treads but it’s held up great.
[lynpbpk] (score -2, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

https://www.reddit.com/r/Chefit/s/DB0kHdKUdU

https://www.reddit.com/r/Chefit/s/bXzm89wFCA

https://www.reddit.com/r/Chefit/s/8x7OZ49wg0

https://www.reddit.com/r/Chefit/s/N7PgSDyX8M

https://www.reddit.com/r/Chefit/s/QrbqQe0Vug

https://www.reddit.com/r/Chefit/s/QyalflDH1v

https://www.reddit.com/r/Chefit/s/9vl8XcakBB

https://www.reddit.com/r/Chefit/s/DQVeE7ICon

https://www.reddit.com/r/Chefit/s/duaAnJE5Fx

https://www.reddit.com/r/Chefit/s/pqAR9Sv6T5

https://www.reddit.com/r/Chefit/s/TyWnn2VeZa

https://www.reddit.com/r/Chefit/s/YcxAkXmfKm

https://www.reddit.com/r/Chefit/s/zIdyJoIPwO

https://www.reddit.com/r/Chefit/s/2tnpLCsYfJ

https://www.reddit.com/r/Chefit/s/gcrw9mMXVO

https://www.reddit.com/r/Chefit/s/0WHXaBpxdK

https://www.reddit.com/r/Chefit/s/GRDIppJjox

https://www.reddit.com/r/Chefit/s/8S2ACejsBH

https://www.reddit.com/r/Chefit/s/tWtr1IryC0

https://www.reddit.com/r/Chefit/s/AGOuNbWgxo

https://www.reddit.com/r/Chefit/s/60IvZexMks

https://www.reddit.com/r/Chefit/s/Nf0KbY7TGQ
[lylgg65] (score -3, diepte 1 OP) thank you i think i will do the same with maybe some walmart clogs

=== THREAD 1i4k8z4 ===
SUBREDDIT: r/Chefit
DATUM: 2025-01-18  SCORE: 11  REACTIES: 40
TITEL: Most COMFORTABLE shoe for chefs 
POST (source_id=post):
I am looking to get new shoes for work, and I always struggle with finding ones that are actually comfortable to wear for hours on end. I recently bought a pair of Sketchers kitchen shoes and my feet BURN they hurt so bad from those shoes. I have pretty flat feet, and the arch support in those shoes are so high and tough ( at least for my feet) that my feet hurt after about an hour in my shift. 

 And no I’m not new in the industry. I’ve been a restaurant manager for 15 years and prior to that I have always worked in restaurants/kitchens so I’m used to being on my feet. What is everyone’s favorite shoe comfort wise? 

I know that no shoe is going to 100% eliminate how sore our feet feel at the end of the shift but I’d like something that will make it way more tolerable. Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m7vw293] (score 8, diepte 0) Two options come to mind: Blundstones and Birkenstocks WITH SuperFeet insoles for either.

The Blundstones will take some time to break in, but they look classy and presentable in the dining room and will hold up in the kitchen.

Birkenstocks (depending on the particular model) are easier to break in and offer more comfort.

Try using some insoles that offer arch support as well, see if that doesn't solve your problem.
[m7vyg4b] (score 6, diepte 1) I would not recommend Danskos for anyone with flat feet. I wore a pair for a week and it took quite a few more for my back and feet to stop hurting after wearing them.
[m7w4l8f] (score 6, diepte 0) Birkenstock
[m7vwgav] (score 5, diepte 1 OP) I’ve heard a few good things about the Birkenstock ones. I have flat feet, so any sort of arch support really hurts my foot. I know arch support is what they recommend for flat feet but it does more harm than good for me.
[m7wa434] (score 4, diepte 0) I’ve been wearing Birkenstock clogs for 20 years and my feet are the only part of me that doesn’t hurt lol
[m7x75nz] (score 4, diepte 0) The Hoka ones are like walking on a cloud, they’re so nice, and they come in wide too which very few of the other shoes do
[m7xa8g4] (score 4, diepte 0) Hokas. Discovered them a year ago after many other expensive options. Walking on clouds and amazing slip resistance. Amazing 

https://www.hoka.com/en/us/mens-recovery-comfort-shoes/bondi-sr/1110520.html?dwvar_1110520_color=BBLC
[m7wdqpa] (score 3, diepte 1) 2 months of misery. And you’re fucked if you have wide feet, even with wide sizes. Tried it.
[m7wyeni] (score 3, diepte 0) Hoka Bondi. Life changing for me
[m7xajuk] (score 3, diepte 1) Same! Try em and tell everyone!
[m7zjmwo] (score 2, diepte 2) Dude. Go to a podiatrist and get your feet properly assessed. Or don’t I don’t give a hoot.

I am unable to go barefoot for longer than a few minutes without intense pain. Always wearing stupid clogs everywhere. 

Arch support is a bit uncomfortable but it is worth it in the long term. 

Time and gravity are unavoidable forces. If you deal with it sooner it hurts less.
[m7zmq1k] (score 2, diepte 3 OP) The sarcasm in your comment was pretty unnecessary. It’s not a matter of going to a podiatrist. I was born with hip dysplasia and had to wear metal braces on my legs/feet until I was 5, and due to that it gave me permanent issues with my feet. I have professional custom insoles made for my feet every few years and I use those and it helps. My post was literally just asking everyone’s opinions on what the most comfortable shoe is. So save the negative feedback.
[m7wfz8e] (score 2, diepte 1) What kind of blundstones? I go to the work section and they all seem more construction oriented
[m8b3v5e] (score 2, diepte 2) Buy any Blundstone vibram that fits your style.
[m7wzisu] (score 2, diepte 2) Thanks for the info. I am an old broken down chef on my last pair of shoes so I am not longer looking to buy new ones but will stop pushing Dansko
[m7wdio0] (score 2, diepte 1) Just wore my first pair shoes for crews yesterday. Not sure the model but they are like a classy leather converse looking thing. Rubbed the back of my ankles raw for the first 3 hours but I finished the shift feeling like I was walking on clouds. The insoles are amazing.
[m7w12tk] (score 2, diepte 0) I have big Hawaiian luau feet and right is half size smaller than left cuz toes. I just got snibbs slip ons and love them. I wear for endurance because I destroy my gear. That’s what they are made for.
[m7we5gk] (score 2, diepte 0) I’ve tried a bunch of shoe brands over the past ten years, like Birkenstocks, crew for shoes, Crocs, etc. But in the last couple of years, I’ve switched to Doctor Marten boots, and I’m totally blown away. They’re super tough and super comfortable, even all day long.provide exceptional comfort throughout the day.
[m7wnuz4] (score 2, diepte 0) New Balance non slips from SR Max and Superfeet insoles. 10+hrs before you remember you have feet.
[m7xq8qc] (score 1, diepte 2) Blundstone 510s. I had to get a pair for my stage at Fäviken years ago. I've been a convert since then.
[m7vwfi8] (score 1, diepte 0) Dansko Professional.  Great once broken in but it is a challenge until then
[m7vywh0] (score 1, diepte 2) That's the break in. Once broken in, they are the most comfortable kitchen shoes i have ever owned. 
--avoided the draft in 1972 due to flat feet
[m7wfsca] (score 1, diepte 3) How long does it take to break them in? I gave up after 500 miserable hours
[m7wlb5s] (score 1, diepte 4) They should be good by 500 hours.  

I love Dansko but have issues with Birkenstock.

What's important is get good shoes. Pay the price up front. I am facing knee replacement for too many years wearing $30 walmart shoes
[m7wyide] (score 1, diepte 1) The Dansko brand was sold to a Chinese manufacturer. The company based in Europe that still uses the original Dansko manufacturing is called Sanita.
[m7xts3a] (score 1, diepte 1) I wore Danskos for about 7 years before I realized they were making my low back super stiff and tired by the end of the day. Started wearing my On cross trainers every day instead and the back stiffness vanished.
[m7vz2du] (score 1, diepte 0) I switched from clogs to safety sneakers a few years ago and my feet feel so much better. I really love shoes for crews and have been wearing the Everlights for a few years now. I also rotate between a pair of NB sneakers. I find my feet feel better when I switch up what I’m wearing.
[m7w2cti] (score 1, diepte 0) Big fan of my merrels.
[m7w3mmn] (score 1, diepte 0) Dansko XP 2.0 
Sanita professional 

Those are my two favs. 

The XP 2.0 were a pain to break in but so worth
[m7xggac] (score 1, diepte 1) I've been using Birkenstocks for a few years and you're right, my feet don't hurt either and I'm up like 10 hours a day.
[mvcg6bl] (score 1, diepte 1) What type?
[mvflepf] (score 1, diepte 2) I’ve always worn the Profi-Birki. They’re a tiny bit more expensive then the super-birki but I think they’re supposed to be more durable and designed for kitchens rather then gardening. 

I’ve never worn the Super-Birki though so I’m not sure how they compare.
[m7wasgf] (score 1, diepte 0) Been rocking the professional crocs. Super comfy
[m7wbmrn] (score 1, diepte 0) New Balence chef shoes from Shoesforcrews.com
[m7wdn1i] (score 1, diepte 0) Krocs. Trust me.
[m7weivs] (score 1, diepte 0) I have Birkenstock Boston supergrip, favorite shoes ever. Klogs brand are more comfortable, but the don’t breath and they don’t last as long.
[m7wem9e] (score 1, diepte 0) There’s a Puma shoe with a Shoes for Crews sole that rocks, they last me about 18 months.
[m7wv4hp] (score 1, diepte 0) Crocs, take like 0 time to break in and they are inexpensive and easy to clean
[m7wzz38] (score 1, diepte 0) I just buy sketchers and toss them every 6 months or so
[m7x3wqf] (score 1, diepte 0) Birkenstocks
[m7x6g8d] (score 1, diepte 0) my non slip new balances are super comfy
[m7xyywg] (score 1, diepte 0) HOKAS NON SLIP IDGAF I DIE ON THIS HILL I LOOK LIKE A SCHOOL NURSE AND I DONT SLIP AND MY BACK FEET AND KNEES THANK ME
[m7yrnvr] (score 1, diepte 0) Bistro crocs. Comfy, non slip and easy to clean. Can get plain black or ones with designs on them if you’re workplace is cool like mine 😅 I have the pepper ones
[m85d3gg] (score 1, diepte 0) Birkenstock with custom fit orthotics. Your body will thank you.
[nk7pla1] (score 1, diepte 0) After one shift in birkenstock tokios my feet already feel less pain after 12hrs standing.

=== THREAD 1karrag ===
SUBREDDIT: r/Chefit
DATUM: 2025-04-29  SCORE: 7  REACTIES: 40
TITEL: Work shoes for chef
POST (source_id=post):
Hi I’m a sushi chef and my job requires me to stand more than 10 hours. What shoes do you guys recommend? I have an arch feet and wide toes so finding shoes that meets these conditions is tricky.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mpojutw] (score 11, diepte 0) Birks or crocs
[mpojm4h] (score 9, diepte 0) Shoes for crews, give them a call if you need assistance but I've yet to go wrong
[mpomcc1] (score 8, diepte 0) Dansko's ate wide clogs with arch support. Very popular with chefs and nurses.
[mpojjk5] (score 7, diepte 0) I rotate between bistro crocs and danskos (having multiple pairs of shoes really helps with durability & smell)
[mpplciy] (score 5, diepte 0) KEEN makes a great wide kitchen shoe. Also, Merrell.
[mpoty8b] (score 3, diepte 0) The super birkis are very good, I have a bad knee and I-ve had back pain in the past but I can stand 8-12 hours ans feel like a charm. And you can change the soles incident the clog when they're done
[mpqp4qa] (score 3, diepte 0) Birkenstock Tokio super grip
[mpqczsa] (score 2, diepte 1) Get that commercial poster on the back wall of Dennys ass shit out of here lmfao. Shoes for crews is literally the wal mart of work shoes.
[mpookaw] (score 2, diepte 0) My favorite are danskos so far 

[danskos ](https://dansko.com/products/xp-2-0-mens-black-burnished-nubuck)

Birkenstocks Tokio - good shoe but not very sturdy  (especially the tread if you work on textured floors it will last 3 months max) 

Birkenstocks air 2.0 - horrible, broke in half in 2 months 

Doc martens non slip - painful break in period and they are little heavy/hot if you work on a hot line 

Shoes for crews vans/converse models - low quality material, tends to look scraggly very quickly 

I've heard glowing reviews of the super birki especially for comfortability/long lasting but they look a little bit dorky IMO
[mpov8cm] (score 2, diepte 0) Hokas
[mpp0i5w] (score 2, diepte 0) I wear mozo. They will fall apart on you, but they are comfortable and cheap enough to replace once a year
[mpqg4qh] (score 2, diepte 1) +1. Not super long lasting, but comfy & look like normal street shoes.
[mppeyel] (score 2, diepte 0) Birkins are the best first few days are pure torture due to having to break them in but after they're amazing
[mppjps8] (score 2, diepte 0) I rocked dansko pro 2.0 for a long while. Good support, solid durability. Kinda pricey, and they do take a little getting used to, but worth it imo. 

Also, as another commenter mentioned, alternating between 2 pairs drastically improves longevity and odor control. Instead of a pair wearing out in 1.5-2 years, alternating shoes last upwards of 5.
[mppto8r] (score 2, diepte 1) merrell ftw 🙌
[mppnoyj] (score 2, diepte 0) Birkenstocks for sure. You’d think a squishier footbed is better but it actually gives me more fatique the longer I wear them
[mppvnya] (score 2, diepte 0) Birkenstock rubber clogs worked for me. Wide toe area, good non slip tread and my back problems also disappeared.
[mprqrp0] (score 2, diepte 1) What this guy said 👆
[mpsho9m] (score 2, diepte 0) theres some sort of eco material croc out at the moment with a wavy pattern on the bottom. Comfiest thing I have ever worn in the kitchen. Light, grippy etc. There is 1 air vent on the side and not lots of holes as some have. I find birkies not very comy, over priced and too heavy. Sketchers are also good but they're not really chef shoes
[mpqnkc4] (score 1, diepte 1) If any employer has a Shoes for Crews contract, run. They're cheap bastards that would rather pay a middle man for a shit product than put actual effort and payroll into their labor costs. 

They contract with Shoes for Crews because they know they can't pay people a living wage, and this is a cheaper way to entice people on the fringes to be able to legally work for them when the business owner knows *damn* well that the vast majority of their employees can only be take advantage of for a couple months at best. 

"Why bother paying to properly outfit them with appropriate safety gear when they'll be gone in 3 months because I refuse to pay more than $10/hr? That means I have to wait another year to get my boat!"
[mpujz86] (score 1, diepte 1) Birks have been my kitchen shoes for almost 20 years.
[mpom81s] (score 1, diepte 0) One suggestion that may be a bit out there... I'd get knee issues. When I tried to run for exercise, it got worse. I found a pro running store... Not like Dick's with shoes in the back, but they get you on a treadmill and observe your footfall..., back over 20 years ago, they eyeballed it, now they have tablets to record and measure. Turned out, I over-pronate, all my weight on one side of my foot when I move, which puts strain on the knee. 22 years later, still use the same model running shoe for exercise, no knee issues.

Not saying tennis shoes. But for work, there are many insoles you can add in to adjust. Get checked out, find shoes you like, and add in insoles to make them work best.... Everytime I get new shoes, I get new insoles.
[mpomp1y] (score 1, diepte 0) High end slip resistant Dockers.
[mpor67g] (score 1, diepte 0) crocs seem to be what everyone in my kitchen is wearing, they don't work for me. I am a odd duck I wear merril moab 2s, the wides. They're the only thing that keeps me going 10-15 hrs on the line
[mpwrde2] (score 1, diepte 1) 2 months into my Super Birkis and I love them. Spent the first three weeks swapping them with my old shoes halfway through the shift to help with the break in process. At the end of my Saturday shift, I take the soles out and run them through the dish machine to clean them. I have wider, fairly flat feet. Highly recommend!
[mppbr94] (score 1, diepte 0) Has anyone tried the nursing oriented hokas? They’re slip proof and I’ve been looking for feed back but they’ve never been mentioned here, I don’t think
[mppl3gv] (score 1, diepte 0) I got the MISE chef shoes and they're pretty wide, interchangeable insoles (you have to buy extras) and they've been great for me for the past 4 months. Except the ventilation sucks and I have stinky feet.
[mpq795b] (score 1, diepte 1) They haven’t had their jungle moc slip resistant in black for about a year. I really want to buy them but the version they have with the composite toe doesn’t fit well.
[mpv660y] (score 1, diepte 2) That's a bummer. That was the exact shoe I was going to recommend. I have 2 pairs, but they are beat to death. 
This is my suggestion:

https://www.keenfootwear.com/products/mens-ptc-slip-on-ii-black
[mpwjvw7] (score 1, diepte 3) Those were also good in the past. The last pair of them I had the soles were noticeably harder composite making them less slip resistant and only lasted me about 6 months. Probably the best option out there in my opinion. I’ve tried a few different timberlands with poor success recently.
[mpprqfc] (score 1, diepte 0) Skechers work shoes with laces only. Down with slip on.
[mpq7bci] (score 1, diepte 1) I like the elastic laces on my sketchers.
[mpqnl8o] (score 1, diepte 0) I'm a fan of mellowwalk boots. I'm a fan of no laces and a composite cap, plus they're comfy and long lasting.
[mpqw827] (score 1, diepte 0) Doc Martens Utility Reeder
[mpr02uq] (score 1, diepte 0) I just got STAND+ and they’re the best kitchen shoes I’ve worn in 10+ years. I have plantar fasciitis, and high arches. I got the “anti-grav2”
[mpr96b9] (score 1, diepte 0) Hokas are the most comfortable shoes I’ve ever worn for standing 10+ hours a day
[mpslkdm] (score 1, diepte 0) Birkenstock bostons.
[mptce6x] (score 1, diepte 0) Recently found out crocs made a none slip sneaker. Been wearing them for a couple of months now, very comfy.
[mpxsj7g] (score 1, diepte 0) Brooks.
[mpp4j0u] (score 0, diepte 0) crocs

=== THREAD omxti2 ===
SUBREDDIT: r/Chefit
DATUM: 2021-07-18  SCORE: 8  REACTIES: 40
TITEL: Most comfy non slip shoes or inserts? Tips for body aches?
POST (source_id=post):
I got a new job! And I’ll be working 24 hour weekends (two 10-12 hour shifts). Got any suggestions for good, comfy non slip shoes, or inserts to put in basic ones from Walmart? Any tips for how you keep your body comfy? I’m thinking of investing in a massage once a week once payment rolls in 😅
Edit: there are lots of comments here! Thanks guys! I’ve just ordered some no slip birks online, really praying about the arch support some have mentioned. I found a store that sells danskos, so I’ll go try those on and hope they’re on sale~ love this sub

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h5o9k20] (score 6, diepte 0) Firm foot beds are the key. Birkenstock for example. If your foot is supported, your back is supported too. Memory foam and the like may feel nice for a while, but isn’t supportive. And it compresses down. There’s a reason why nurses and chefs wear danish clogs and Birkenstocks. I’d go with a modern Birkenstock with a cork footbed, maybe a leather clog style like the Boston. Check Nordstrom Rack for the best price. There are some decent foam inserts to check out too - just make sure it has an arch and is firm not spongy.
[h5of1k8] (score 6, diepte 1) I second this! Don’t fuck around, get Birkenstock’s. 

Also I just invested in a reflexology book and tools to give myself deep tissue foot massages. I’ll report back how it goes.
[h5ony7m] (score 4, diepte 1) I live by my nonslip, kitchen crocs
[h5oblso] (score 4, diepte 0) Shoesforcrews.com
[h5ocenr] (score 4, diepte 0) Keens commercial footwear. They run a little wide which is why I started wearing them. Very comfortable shoes.
[h5ofau9] (score 3, diepte 2) >Also I’m caffeine free😴

Were. You *were* caffeine free, but not anymore.

&#x200B;

J/k and congrats on the job!
[h5ososh] (score 3, diepte 2) The croc style called Bistro is made for food service jobs. Super comfortable and nonslip.
[h5og9z6] (score 3, diepte 2) Crocs makes a shoe called "on the cloc" and I get a insert made by Birkenstock.

https://www.amazon.com/dp/B0728CNXZR/ref=cm_sw_r_cp_apa_glt_fabc_ZTW9J8HMXASZT3TH729P

https://www.amazon.com/dp/B001HE1S7C/ref=cm_sw_r_cp_apa_glt_fabc_TEZMY550THDD6GRVHZP8

This combi has relieved a bunch of problems for me.
[h5oskgy] (score 3, diepte 0) Not a popular opinion, but I live by my dansko, the first two weeks are hell breaking them in but after that they are amazing. I prefer them because they have the most arch support which I need  after that my friends have recommended Birkenstock and snibbs
[h5owaja] (score 3, diepte 0) Vitamin D and CBD for mood, glucosamine and fish oil supplements for joint support, and a daily dose of aspirin as a general pain killer an anti inflammatory. 

Shoes For Crews has some of the best footwear that doesn't require two or three aching shifts of sore feet to break in. Depending on where you work, your employer might also cover some of the cost for them.
[h5o38eb] (score 2, diepte 0) 12s actually fly by. You'll be good as long as you actually sleep the night before and have a decent breakfast.

Good old clogs I can't recomend enough. Usually like 60 bucks from a supplier or kitchen store. The weight is wierd at first but the solid wood and solid arch support are fcking great when your on line.
[h5o83la] (score 2, diepte 0) I work 24-30 hr shifts regularly. I’ve found crocs or Birkenstock clogs to be the most comfortable. The cork in the birks are great but start to smell after a while, and you don’t don’t want to wear them every day or they don’t have a chance to dry out between shifts.  The crocs are great because washing is a snap. Obv you don’t want the holes in the top if around hot liquids, but they make some with holes in the sides only, which also allows them to breathe some, but still protect from liquids. 

Make sure you drink plenty of water with your caffeine of choice. Dehydration is real problem on longer suifts
[h5obdfi] (score 2, diepte 1 OP) Are crocs and birks non slip? Also I’m caffeine free😴
[h5of33e] (score 2, diepte 0) I like just buying regular shoes and put on overshoes- like this:

&#x200B;

https://www.shoesforcrews.com/?changeWebsite=US\_en&route=c\_store.browseProductsByProductGroup&productGroupId=pg3
[h5q4l56] (score 2, diepte 1) Yeah I've been wearing Dansko for ten years now. They make me so tall but have helped with lower back pain and overall foot fatigue.
[h5ofbiv] (score 1, diepte 1 OP) Do you think most “clog style” shoes have a wooden inside? Could you link to the ones you wear? I’m looking at no slip clogs but can’t tel if they’re wooden inside
[h5ommfg] (score 1, diepte 2) Crocs I would def classify as non slip. Good point on the birks though - they aren’t. The Superberkies are pretty non-slip though, but don’t breathe at all, so feet get sweaty
[h5owlhw] (score 1, diepte 3) Crocs aren't necessarily non slip, but they do have a specific non slip section on their website and I've had pretty good luck with them!
[h5p45vj] (score 1, diepte 4) Birkenstock has a professional section that has non slip options
[h5p411q] (score 1, diepte 2) [These Birks are non slip](https://www.birkenstock.com/us/tokio-natural-leather/tokio-core-naturalleather-0-evarubbersupergrip-u_19.html)
[h5pdlwa] (score 1, diepte 2) I third this! fat guy here that pulls 12+ and has multiple buildings 5-6 days a week. Get a good pair of Birkenstock clogs, if you still have aches after 3 weeks get insoles made and hopefully insurance covers the majority. Also as lolalamb224 said, stretch. Stretch, stay hydrated.
[h5og1nq] (score 1, diepte 1 OP) Leather shoes in the kitchen?
[h5omlxm] (score 1, diepte 2) Yes, they make a synthetic upper as well, or a leather with coating.
[h5op1yt] (score 1, diepte 2) I was going to mention those too. I haven’t tried them myself.
[h5q47b0] (score 1, diepte 2) Birks all the way. After a 12 hour shift in crocs you end up slipping in your own sweat.
[h5tdwwr] (score 1, diepte 3) My feet don't sweat that much and the breathability of Crocs help keep it dry unless you spill water in it or something
[h5uj0xf] (score 1, diepte 4) Maybe it's just me having stinky feet
[h5pjqw4] (score 1, diepte 1) I fourth this! Love my birkies
[h5pwstc] (score 1, diepte 1) Would this help flat footed people?

Not going for spongey insoles I mean
[h5qax8n] (score 1, diepte 2) It’s less of an issue for sure. For flatter arches dansko clogs or less arched but firm foam style inserts (like super feet) might be a good choice.I would still suggest trying out some Birkenstocks at a store and see what you think.
[h5od5ap] (score 1, diepte 0) Croc on the clocks with Birkenstock footbeds is money
[h5odouu] (score 1, diepte 1 OP) What do you mean?
[h5offic] (score 1, diepte 0) Get yourself real inserts not the crap that gets suggested by a machine in the mall. Go see a foot doctor (never can remember the proper name), they will cost a lot but will last for decades as opposed to shoes that will last a year. Also buy the best knickers you can afford and keep your crotch dry.
[h5ok9l6] (score 1, diepte 0) most will tell you to get birkens. they are not wrong, but some nice insoles are a more affordable temporary solution. Dr Scholl does good work.
[h5op6iu] (score 1, diepte 0) I went with the hard rubber Birkie with the cork foot bed.  They are a little expensive but good shoes are important.  I liked the fact that the cork foot beds could be replaced.
[h5oqr5x] (score 1, diepte 0) I have gotten mine from shoes for crews and love them. Little expensive but they run sales alot.
[h5ou486] (score 1, diepte 0) Invest in your bed, tires and shoes. I started with birks, then a couple danskos and my last 10 pairs or so have all been the Merrell jungle Moc. I got about a year out of all of them except danskos (the whole shoe felt different everytime). Birks didn't fit my arch well and I can't even wear them anymore. 
Go somewhere you can try them on, walk a few laps and stand still for a few minutes then imagine whatever you feel then but after your fifth 12 hour shift in a row.
[h5r2qjm] (score 1, diepte 0) I cannot recommend Birkenstock enough. I also got a cheap pair of crocs to rotate between. I find currently if I switch between hard Birkenstock and soft crocs every other day it keeps the rest of my body fresh.
[h5s9gik] (score 1, diepte 0) I got a set of wind river hikers that have non-slip tread(that "tarantula grip" tread) i've had them for 2 months, and they have been amazing.
[h87g9i6] (score 1, diepte 0) Shoes for Crews Men's Freestyle II Non Slip Food Service Work Shoes https://www.amazon.com/dp/B072F4CMD2/ref=cm_sw_r_apan_glt_fabc_D1N3K87TJTW5EZ8DCSBJ?_encoding=UTF8&psc=1

Very comfortable shoe, the hipsters won't think they're cool but they are great shoes. I hate dansko/birks personally

=== THREAD p0p3jp ===
SUBREDDIT: r/Target
DATUM: 2021-08-08  SCORE: 208  REACTIES: 40
TITEL: My feet hurt
POST (source_id=post):
Shout out to anybody else who’s feet hurt.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h881uvv] (score 78, diepte 0) My feet also emotionally hurt too
[h88et7s] (score 35, diepte 0) Cry's in plantar fasciitis
[h8820tb] (score 34, diepte 0) i have immigrant feet they used to the struggle lmao
[h88frid] (score 28, diepte 0) cries in sock slipping down my ankle and subsequently having my ankle rubbed raw
[h88fu1i] (score 19, diepte 1) Spend the first 15 minutes of my shift limping every day until I can get into it 🤪🏃‍♀️
[h88u1hv] (score 15, diepte 0) Sprained my ankle yesterday and they said it would be unexcused if I called out because I didn't go to the doctor and get a note.*

*Have played tennis for going on 15 years and am familiar with what a sprained ankle feels like and the treatment of such. Absolutely not going to the Dr for them to bill me for the privilege of being told of the wonders of Ibuprofen and ice
[h892o99] (score 11, diepte 0) When I started working at Target, it made me realize that your feet are usually one of the major factors between being happy or being miserable. (Amongst many other factors). If there's one thing that I've learned from working at Target, you can't spend too much money on your feet. Get comfortable shoes, quality socks, and so on. Will make a huge difference.
[h881zzg] (score 10, diepte 1 OP) 😔
[h88lk1j] (score 7, diepte 0) My legs hurt because some ice tried to nerf me in Starbucks yesterday
[h88wank] (score 7, diepte 0) Fulfillment here, I didn't know it was possible to wear out insoles this fast.
[h89fpzl] (score 6, diepte 0) We had a new guy ask over the walkie yesterday if it would be ok if he sat down for a little while because his feet hurt. Like lol welcome to the club buddy
[h8amw3b] (score 5, diepte 1) ☠️
[h88om40] (score 5, diepte 0) Dropped a desk on my big toe today so my feet hurt more than usual lmao
[h892s3v] (score 5, diepte 2) Crocs are kind of like Birkenstocks in that their styling isn't appealing to everyone but those who wear them swear by them. I'm not into Crocs myself but I've consistently heard they are very comfortable. They are most known for those rather large plastic shoes, but they do offer different styles.
[h88xl1h] (score 5, diepte 0) My feet and knees have not felt the same since I started working here again
[h8952q3] (score 4, diepte 1) I’ve been through 10 total insoles 3 total shoes since Nov. 2020 🥲
[h891un1] (score 4, diepte 0) My first paycheck was spent entirely on good running shoes and orthopedic insoles.
[h8c2thv] (score 4, diepte 0) Mine were like this after every shift. I bought some adidas ultraboost and they are worth it!
[h8asfdw] (score 3, diepte 1) Have you tried a nice pair of supportive brooks or ASICS?
[h8bai5z] (score 3, diepte 1) Yep, look at how many steps a shoe has. Normally, they can last a year for runners and walkers. Us, maybe a few months.
[h8amv5f] (score 2, diepte 2) 🤪🤪🤪🤪
[h88z6a5] (score 2, diepte 1) lol people at my store wear crocs while working. are they really that comfortable?
[h8a2n4q] (score 2, diepte 0) Ugh i think I twisted my ankle
[h8aoimh] (score 2, diepte 0) I'm on my 4th 10hr opu shift yupp
[h8c9nv6] (score 2, diepte 0) I've had chronic foot pain for the 4 years I've been here.
[h8cdiwc] (score 2, diepte 0) Sprained my ankle really badly on the job, been a week on crutches and filling out paperwork. In other words, mine hurt too!
[h8hg00t] (score 1, diepte 2) Im currently wearing brooks but my foot still hurts
[h88oq03] (score 1, diepte 0) same, theyre cryingggg
[h88ravv] (score 1, diepte 0) Buy crocs! They’re great for after work shenanigans
[h88ryrh] (score 1, diepte 0) that makes two of us bud
[h8eibhs] (score 1, diepte 2) As a runner you usually want to replace your shoes every 300-500 miles
[hkob30c] (score 1, diepte 1) I started working fulfillment in October. My feet get so sore. I wake up every morning and they hurt until I start walking again! Heelp?!? I need good shoes! Any recs?
[hkonarc] (score 1, diepte 2) Go for walking shoes, and get some of those gel insoles, I personally use Skechers arch fits and insoles with good heel support but the exact type you want is gonna vary depending on how you walk and the shape of your feet.
[h894kvg] (score 1, diepte 0) Have you tried getting a foot massage?
[h89clta] (score 1, diepte 0) I have ehlers danlos syndrome so all my meds help my feet a lot. The thigh chafing on the other hand
[h89n18k] (score 1, diepte 0) Mine were killing me yesterday lol. I plan to invest in some good shoes soon, I’m hoping that helps a lot. I’ve just been wearing converse.
[h8arfau] (score 1, diepte 0) how’d you know
[h8badfv] (score 1, diepte 0) Yes, Asics are my go-to, ice and Epsom salts. Also, stretch those hamstrings and ankles.
[h8bqmcn] (score 1, diepte 0) Are your shoes old? Tread worn down? My feet were killing me. Then I got some $10 sneaker from Walmart and that alleviated some of the pain. Added a pair of compression socks was the perfect addition.
[h8cbcgk] (score 1, diepte 0) I love my Redwing boots, help with my feet a lot. Composite toe though, steel a bit too heavy.

=== THREAD v2lb3p ===
SUBREDDIT: r/starbucks
DATUM: 2022-06-01  SCORE: 9  REACTIES: 40
TITEL: What shoes do you wear for a 8hr shift at work? Currently using converse platform and they make my feet hurt 😩
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iat2op1] (score 13, diepte 0) Get dedicated non-slip work shoes - they’re not cute but they will save your body. Yikes @ working in converse 😫 I wear Sketchers, plus perks at work (through sbux) gives us a discount 🙃
[iat9t89] (score 3, diepte 1) Shoes4crews has semi cute non slip shoes just so y’all know
[iaszarb] (score 2, diepte 0) I was thinking of trying the airmax 270? Anyone used them before ?
[iat7q1n] (score 2, diepte 1) i like the brooks ghost 13 for tennis shoes but i wouldn't classify them as non-slip
[iatui43] (score 2, diepte 8) I guess I’ll have to see 😭🥹
[iat8upp] (score 2, diepte 2) I second these! My husband wears them for running marathons and working long retail shifts.
[iat2u1e] (score 2, diepte 1) Which sketchers do you recommend?? We don’t have the discount in the uk I think 😩
[iat3o8q] (score 2, diepte 1) 100% this. Also some advice, if you have planted positions without the fatigue mats, ask your manager to order more. Every planted position should have a mat to stand on.
[iauvnnj] (score 2, diepte 2) Fatigue mats???? What the heck are those??
[iavz9hw] (score 2, diepte 3) Cushion mats made of ergonomic rubber.  It doesn't feel like it helps, but once you work 8 hours on one, you'll never look back.
[iaw6l4p] (score 2, diepte 5) We ran them through the dish washer every other day.  Ours fit exactly in the pegs when folded so they can be sanitized. Other than that, they can be mopped over.
[iatn6jk] (score 2, diepte 1) Thank you so much for your comment, I decided to buy the hoka bondi hopefully they’re good 🙌
[iat4bt3] (score 1, diepte 1) those are not comfortable. at all.
[iat4dvg] (score 1, diepte 2) Please help 😭🤣
[iat86ai] (score 1, diepte 2) do they provide cushioning?
[iat8fuf] (score 1, diepte 3) yes
[iat8jm7] (score 1, diepte 4) It may just be me but they look like hard plastic ? Wouldn’t that hurt ?
[iatikzb] (score 1, diepte 5) the brooks or the nikes???
[iatn1fm] (score 1, diepte 6) the brooks but I bought ones the Hoka bondi hopefully they’re nice 🙌
[iatuehv] (score 1, diepte 7) the brooks are not plasticy. they are extremely cushioned. i have the hokas too, but i prefer my brooks. the hokas are a bit bulky.
[iatvh1x] (score 1, diepte 9) people love the hokas so unless you're extremely picky like me you'll probably like them haha
[iatvvi6] (score 1, diepte 10) I mean the main thing for me is the heel support I always feel like after while my heel feels like it’s on the floor shoeless
[iatvw4j] (score 1, diepte 10) It hurts so damn bad 😭
[iaw6fs9] (score 1, diepte 4) How do you clean them?? My store doesn't have any
[iat7r28] (score 1, diepte 0) I used to wear canvas slip resistant shoes that I bought from Shoes for Crews. They may look cute but they aren’t so cute if you’re wearing them for long shifts.
[iat88pa] (score 1, diepte 1) so are the canvas good or not? 😩
[iatbn4t] (score 1, diepte 2) I will say no
[iatc2z2] (score 1, diepte 3) Damn I can’t win
[iau7mba] (score 1, diepte 1) the ones that look like high top converse, right? all black? 

i have purchased 2 pairs of those from shoes for crews. not good for the heels. i have 2 jobs and work 55 hours a week and my heels are in so much pain lol. i used to have dr. scholls gel heel inserts that helped a lot. but alas i havent bought more
[iathoo9] (score 1, diepte 0) I have timberland non slip work boots. They're awesome.
[iatmynn] (score 1, diepte 1) Thank you for the recommendation I ended up going with the hoka bondi 😊 thank you again
[iatligt] (score 1, diepte 0) My girlfriend gets the Sketcher's non-slip sneakers. Don't know exactly what they are called, but she recently ordered a new pair so they must be decent enough to buy again.
[iatn3ec] (score 1, diepte 1) Thank you, I just went with the hoka bondi 🙌
[iatlyv8] (score 1, diepte 0) I rotate back and forth between a pair of work croc clogs and non-slip Skechers. I'm a klutz supreme and not wearing non-slip is a no go for me.   


The Crocs are Women's Neria Pro II Clog | Slip Resistant Work Shoes and the Skechers are WORK RELAXED FIT: SURE TRACK - ERATH SR
[iau1c2c] (score 1, diepte 0) Any made in USA new balance. 
990s, 991s, 992s 993s 1500s. 
Not cheap but nothing will be as comfortable.
[iaue956] (score 1, diepte 1) 🫶
[iau25ht] (score 1, diepte 0) Professional edition (nonslip) Dansko clogs. I’ve worked many 12 hour workdays in them, and they are mvp.
[iaue899] (score 1, diepte 1) 🫶
[iav8h7v] (score 1, diepte 0) Carhartt steel toes. Style CMH4251
Best feeling ever. After like a year the insoles need to be replaced but they’re awesome boots. It was like walking on air when I started wearing them
[iavmpig] (score 1, diepte 0) I’ve been wearing the same pair of doc Martins for 2 years I need to get new ones. they’re the only ones that don’t have my feet hurting 2 hours in :.;

=== THREAD jay69q ===
SUBREDDIT: r/AmazonFC
DATUM: 2020-10-14  SCORE: 135  REACTIES: 40
TITEL: "Six feet"
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g8t7w6j] (score 54, diepte 0) Dam is this a Amazon nightclub? Tf are you at?
[g8seugf] (score 41, diepte 0) Where AMs hang out is usually worse
[g8sfjpj] (score 41, diepte 1 OP) "Leadership"
[g8sbhu6] (score 28, diepte 1 OP) That's the joke. Amazon only "cares" when its inside the building
[g8skshy] (score 25, diepte 0) That entrance looks like a nightmare.
[g8saeaj] (score 15, diepte 0) Tbf they are outside
[g8t733g] (score 13, diepte 2) Mine doesn’t even care inside the building lmao
[g8svpft] (score 13, diepte 0) This looks better than my FC. We got some "legacy" mods that are basically just one long aisle next to a conveyor with just barely enough space for 2 carts to pass each other (two stow carts can't pass). Stow will send 4-6 stowers to that same aisle and of course the picking software will send an equal amount of pickers. We could maybe stay 6 feet apart if no one moves, but in actuality the pickers have to pass within inches of a stower every 15-20 seconds... there just isn't another way for anyone to work.  The best part is they have a social distance camera set up right outside the mod! Amazon doesn't care. It's all just a show. People will pull their mask down to talk to a manager.
[g8tmobx] (score 13, diepte 0) Where the fuck is this? Amazon hotel in Vegas?
[g8ulxr2] (score 12, diepte 1) $5.00 entry fee
[g8st3gl] (score 11, diepte 1) Entrance and exit are the worst especially when the people who are getting off are all trying to go through the door it’s horrible
[g8sblfd] (score 10, diepte 3) 12 inches is 30.48 cm
[g8shjcn] (score 10, diepte 0) Yeah 6 feet ... UNDER soon lol
[g8t72gm] (score 9, diepte 0) What’re the performers for?
[g8tkjzg] (score 7, diepte 1) I have a manager that pulls mask down to talk to me. . . Then in same breath he says I need to make sure everyone wearing there masks
[g8sbko4] (score 5, diepte 2) So does the government though. Like my states guidelines are wear a mask outside only if you can't be 6 feet apart. So basically if you can, you're good outside at 12 inches from each other
[g8swbmy] (score 5, diepte 2) What are your thoughts on Amazon management?
[g8vvqfz] (score 3, diepte 2) Don’t give Bezos any ideas
[g8u70va] (score 3, diepte 1) You work there too?
[g8tv7dn] (score 3, diepte 0) Funny thing too is that “Leadership” gets offended when called out 💀 I called out one SA and she refused to give me an ambassador vest because according to her I have an “attitude” problem
[g8v4y41] (score 2, diepte 3) Jokes.
[g8x3t2y] (score 2, diepte 5) Nobody at your building can see you individual connections answers.

All they can see is the number of people that gave each answer.

The only people that can see your individual answers are at the corporate connections office.

To be an L4 you need
1. a bachelor's degree or 2 years Amazon experience.
2. To pass 3 interviews.
3. An open L4 slot to be placed into.
And that's basically it
[g8x96jy] (score 2, diepte 6) Btw I did know all that, but I see now that my original comment reads differently a bit.

I meant more "do we have willing interested candidates for XYZ position in such and such depts in this building? Is it worthwhile to look into how to develop for those internal candidates under pandemic circumstances?"

If literally no one is interested in l4 safety at a site, don't bother adapting the path to the position for a while.
[g8tu432] (score 2, diepte 2) I've noticed it's like that on day shift but I work night shift and it's never crazy çoming In or out
[g8v53q3] (score 2, diepte 2) I like my FC's idea. force everyone getting off to use TWO turnstiles  in the middle of a pandemic. Just TWO. Entrance get's the other six.
[g8ts84z] (score 2, diepte 0) Is this CLE2? Lol
[g8u5w86] (score 2, diepte 0) We hear “6 FEET” all day
[g8uhget] (score 2, diepte 0) There’s like 7 people max outside my FC lmfao wtf bro shot looks like a party
[g94b5fn] (score 1, diepte 2) Mine actually came n told us to stay 6ft apart when we were talking outside of the FC
[g8vw8bw] (score 1, diepte 4) I got that connection question myself.

I think it's because they're trying to figure out the value of trying to communicate and interview internal vs external candidates. They never sent out that question before and I've been here three years, so that is not a question used to actually choose you to develop.

They're just getting a feel for who would be interested in what, if they took the time to find out how to develop during a pandemic. And the follow up question about what type of role also helps because I have never heard of internal candidates getting a permanent safety dept role at my site.
[g8ud43p] (score 1, diepte 1) Lol I think so
[g8uq664] (score 1, diepte 1 OP) Did you FC have the same thing?
[g8v08zk] (score 1, diepte 2) No, I’ll be working at ACK1, the new one opening in Akron, but I went to CLE2 last week to do a drug test and OOF it was extremely packed lol
[g8v23qu] (score 1, diepte 3) Gotcha. I plan on switching to that one eventually so I don't have drive an hour to CLE2 4 days a week. And yeah this place has so many people. There's always about 15-25 people every morning who get vto on my path because theres no where to put them. And they still hire people all the time.
[g8tukqr] (score 1, diepte 0) Ive seen AMXL team members bunch up in one trailer just to unload
[g8ueq2l] (score 1, diepte 1) same thing happened to me. he rolled his eyes lmao like how you gonna enforce rules for some employees and not yourself 🤣
[g8ty0cg] (score 1, diepte 0) Good old MIA1
[g8uo43s] (score 1, diepte 1 OP) What makes you think that?
[g8ualu2] (score 1, diepte 0) I am so over hearing 6 feet. But yours looks like a mess to get in and out off. Ours is smaller so not as many going and coming.
[g8v7t85] (score 0, diepte 3) I'm guessing they get their spots easy logged into my pack station and got the survey questions and like 3 were about different opportunities including do I want a T4 position.....I was just like sure....only been here like 7 weeks....so either they look at your resume later on or they just find people willing.

