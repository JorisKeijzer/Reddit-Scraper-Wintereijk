# Label-batch batch_0283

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
Schrijf het resultaat naar `batch_0283.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: d75egr, 1ng54sj, wng912, qkrhzv, 5rkqu9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD d75egr ===
SUBREDDIT: r/rheumatoid
DATUM: 2019-09-21  SCORE: 17  REACTIES: 42
TITEL: 30f looking for cute footwear
POST (source_id=post):
Hey all,
My RA has progressed fairly strongly. I feel like I keep on buying the wrong shoes! Anyway, I definitely own ASICS and put my orthotics in those and wear them almost always but has anyone had any luck with boots, dressier work shoes? TIA!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f0xlkj8] (score 6, diepte 0) Dansko! My feet were screaming at work each day until I got the Dansko Shaina clog. Made a huge difference.
[f0xob62] (score 6, diepte 0) Ecco is expensive but comfortable styles they tend to put extra space around the toes
[f0xm08f] (score 5, diepte 0) 25f

DOC MARTENS Yas for work and for casual

I also have hopped all the way on the platform sandal trend this year because my feet have changed shape a few times since my diagnosis (4y ago) and my right foot won't bend backwards AT ALL (I literally can't even put on a heel over 1 in)
[f0xu9qn] (score 5, diepte 0) [Fly London ](https://www.zappos.com/p/fly-london-yip-diesel-oil-suede/product/8795697/color/660977)  Can be found on sale at 6pm and eBay.

[Cork Ease](https://www.zappos.com/p/kork-ease-myrna-2-0-natural-full-grain-leather/product/8509622/color/16143) The most comfortable sandals I’ve worn in a long time (and I’m a Dansko devotee)

[Blondo boots](https://www.zappos.com/p/blondo-liam-waterproof-bootie-mushroom-suede/product/8971155/color/38405) Waterproof, Canadian(?), secure walking on ice, comfy.

[Palladium](https://www.zappos.com/p/palladium-pampa-hi-originale-black-black/product/8829395/color/183092) French army boots.

[Taryn Rose](https://www.zappos.com/p/taryn-rose-babs-doe-suede/product/9021356/color/120518) Shoes designed by a female orthopedic surgeon.

[Vionic](https://www.zappos.com/p/vionic-caroll-cherry/product/9068388/color/2133) 

OTBT

Jambu

[edit: check out all styles within each brand, with some exceptions, they are mostly foot friendly. Many are expensive but I’ve had luck on eBay, shoes.com, 6pm, DSW, even Amazon sometimes!] 

Good luck!
[edit: a word]
[f0xnb0x] (score 4, diepte 1 OP) Holy shizz . Do you think you’ll get surgery? Maybe I haven’t tried Docs in awhile but I had always thought they were too heavy. I wish I could wear any sort of heel but never again
[f0xnzde] (score 4, diepte 0) New Balance has some
[f0xlb6i] (score 3, diepte 0) I have a pair of Fry boot that are really comfy, they didn't make my feet or knees hurt. They tend to be really expensive.
[f0xlna2] (score 3, diepte 0) I like Clarks and Born for dressy shoes. They are expensive, but they don’t hurt me. Boots are still tricky for me. For casual clothes, I love Doc Martens. When I need to dress up a little, I’ve found a couple of pairs of UGG booties that don’t kill my feet. 

I have become the world’s best bargain shopper because of this stupid disease. I don’t like to pay full price for all the shoes I am buying to replace what I used to be able to wear.
[f0xmxba] (score 3, diepte 1) Love Born.  Clarks makes my favorite walking shoes called Privo. Eileen Fisher makes great booties.
[f0xniz2] (score 3, diepte 2) I thought about it but I'm afraid it might not heal right so I'm just over it
They can be heavy, but I can't hurt my foot in them (I sometimes accidentally ram my foot into things and just cry from soreness). My 1914s are retired forever, but I wear 1461s to work and I almost live in 1460s
[f0xnqgt] (score 3, diepte 0) Uggs actually helped me at my worst! They make moccasins and clogs that I (F23) was able to wear when my RA was bad enough to not be able to fit into my shoes. I work as a vet tech so wearing tennis shoes at work is less of an issue for me, but I wear Vans shoes a lot (my mom [F58] wears her orthopedics in hers) and they don't bother my feet. They're definitely targeted towards millennials as a skate brand (I'm not sure where you work) but they have all black shoes and work-appropriate options. I've had good luck with Reebok as well (as with my mom) and I wear Birkenstocks (another option depending on where you work) almost exclusively. I've found soft, suede boots are great and you can find them without heels or with low heels (which is GREAT because they look cute but aren't hard on my feet). The boots I wear to events are always low heel and (with the exception of one pair) soft suede. These are really easy to find almost anywhere, but you can snag a pair of Fry boots (excellent quality) on Poshmark for a reasonable price to try and see if it's a good fit (hah). 

In all seriousness, I was diagnosed at 18 as a freshman in college and it was, if nothing else, incredibly heartbreaking to not get to wear /my/ shoes. I know how it feels to not feel like even that is something you cannot control, and it sucks. I can empathize and just want to say that, the more brands and types of shoes you try, you'll find something that works for you.
[f0xqlqx] (score 3, diepte 0) Keen's makes some really good casual shoes
[f0xxem5] (score 3, diepte 1) Thanks for the collection and links!
[f0xn220] (score 2, diepte 1 OP) I actually have a pair. I don’t recall the style name but they kill me! They’re just too heavy on my toes. Super for posture but that’s it.
[f0xnmc9] (score 2, diepte 2) Heavy was my major complaint about them too when I wore them through clinicals a few years ago. 😞
[f0xnbjp] (score 2, diepte 2 OP) Oo thank you so much!
[f0xn733] (score 2, diepte 1 OP) Thank you so much. I do love Born but recently I’ve found they bother me and I just can’t wear them for too long. I will definitely check out Clarks! Also, have Docs.. too heavy on my toes. I’ve own Uggs and thought they were too flat lol. But thank you so much!! Onto Clarks !
[f0xtk4j] (score 2, diepte 2) Skechers for me
[f0xpoiw] (score 2, diepte 0) Crocs yo! Ugly as all hell but THEY ARE SO COMFORTABLE!! And I'm lucky enough that on bad days my boss is cool with me wearing them 🤷🏾‍♀️
[f0z8oj5] (score 2, diepte 1) I love Keens! I find they run a bit small, so I go up half a size, fwiw.
[f0xquvv] (score 2, diepte 0) Ecco, Django and juliette are my go to. I need really soft, light shoes else I end up in pain. I wear good quality runners a lot as they fit my orthotics well.
[f0xxeot] (score 2, diepte 0) Where do you live? I really like Gabor, but I have no idea if they're even a thing outside the Netherlands. 
Good, pretty shoes are so difficult to find! I hope you find a cute, comfy pair soon :)
[f0xxf31] (score 2, diepte 0) Fitflop.com their shoes are the best! It’s like walking on clouds!
[f2stdii] (score 2, diepte 1 OP) Awesome! Thank you
[f0y736n] (score 2, diepte 0) Ecco's Biom line is very supportive and never needs to be worn in. I wear them in my daily life. They are very casual though. For formal wear Ecco also has some great shoes, still much more comfortable than other shoe companies, whom I've never managed to find a good looking AND comfortable enough shoe, but not as much comfortable as the Biom line. If you want some heels, Ecco's Shape line makes the best bang for your buck ergonomic heels on the market. They have a very classic style that fits everything, though I'm personally not a big fan of their Shape collection this season because of the block heels. The last season's boot Shapes I found were very cute. This season's pump Shapes are cute though. Keep in mind they often have 3 different types of material on the same shoe model, ask for them: leather, suede and nubuck. The latter two are most gentle to your feet. If you don't fit any of the current season's models, Amazon also often has previous years' models for sale, which often has a different fit.
[f0yfzvb] (score 2, diepte 0) It depends on your feet, but I have managed to find a couple of pairs of dressier shoes. You just have to hunt and hunt. Most big cities have a specialist shoe shop for people with defective feet.
[f0ygyyi] (score 2, diepte 0) I have a few pairs of Eurosoft shoes that work and find Anne Klein Sport flats are tolerable for an 8 hour day
[f0yv91o] (score 2, diepte 0) You have to.invest in good shoes. I work at a bank and bought quality flat shoes with arch support. I like aerosoles. Outside of work I wear Clark's, vionics. Wedges are a good way to get some height without comprising you joints. I was devastated when I had to get rid of all.of my heels. You'll find some that you end up lovibg... I promise.
[f0z17tx] (score 2, diepte 0) Coach leather loafers!  On the pricier side but worth it.  They were all I could wear to work when my feet were swollen and tender.
[f0z43tn] (score 2, diepte 0) I like Vionic, they have lots of cute styles and they are orthopedic. I also like Born: cute and comfortable, different styles including boots. I can’t wear anything with heels, but Born has boots with less than 1” heel that are comfy and cute! On really bad days, I wear Adidas Cloudfoam. They’re really soft memory foam, helps me through my worst days.  They’re not as cute as the other two brands I mentioned, but I still get away with wearing them at my office :)
[f0z7ieg] (score 2, diepte 0) I’m 51, and mine has only progressed to change my footwear options in the last 5-7 years. Shoes were my favorite things. I’ve donated or given away at least 200 pairs, and it was doing this that made me realize how shitty this disease is. 

The only boots I have are my fake Uggs, aka Fuggs 😂 They are super comfortable, but not dressy.

I have a couple of pairs of Birkenstocks that have been amazing. The Arizona and Mayari sandals are my favorite, but I wouldn’t call them dressy unless you got one of the snazzy metallics.

I ordered some Everlane flats online, and they are the most expensive I’ve gotten since RA. They were simple, beautiful flats, in a blush leather, but way too small. At $123 with tax, I don’t know I’ll try again. Which is a lie, if they had a local retailer, I’d definitely try them again.
[f186hja] (score 2, diepte 0) Full length, Nike Air Zoom or Nike Air Max.
[f0yu54x] (score 1, diepte 1) Love my docs!! Can be heavy, but same, they offer some much safety for my feet, and ankles.
[f0yuaj0] (score 1, diepte 1) I pretty much only wear my docs! They're my power shoes and I can put nice orthotics in them. They're the most comfortable shoes I own and will never go out of style. I also just bought a "nicer" pair of Chuck Taylors that have removable insoles, so I can put orthotics in. Very excited to be able to wear chucks again.
[f0xmziy] (score 1, diepte 0 OP) I’ll check them out! I don’t mind the cost, I don’t have the money but the pain is too much! Thank you!
[f0xnk87] (score 1, diepte 0) Do you need something with cushion? Arch support? 

I was at kohls today and saw a brand called ortholite that may be worth checking into. I didn't try them on but some of the styles were cute and maybe they'll be better designed.
[f10fxvh] (score 1, diepte 0) FITFLOPS ARE A GODSEND
[f2sstm7] (score 1, diepte 1 OP) Thank you so much, sorry for my delay
[f2sso2x] (score 1, diepte 0 OP) Thank you so much, sorry for my delay
[f2ssxkm] (score 1, diepte 0 OP) Thank you so much for this and pardon my delay!!
[f2st3dz] (score 1, diepte 0 OP) Thank you so much for this, and pardon my delay!
[f2stcf8] (score 1, diepte 0 OP) Wow wee! I appreciate all this info and I apologize for my delay!
[f2su34g] (score 1, diepte 0 OP) Sweet, thank you so much for this info and please pardon my delay!
[ohfn5pv] (score 1, diepte 0) https://www.simonsshoes.com/

=== THREAD 1ng54sj ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-13  SCORE: 172  REACTIES: 42
TITEL: Beware of foot fetish people messaging you!
POST (source_id=post):
Someone messaged me because I posted here a few days ago. They were VERY insistent on seeing a picture of both my feet. I got weird vibes so I looked up their profile. Lo and behold they have foot fetish. The same person has apparently been messaging people in the bunion sub as well.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ne1f38h] (score 51, diepte 0) Wow that’s gross. Also insanely upsetting. Some people here might actually be desperately looking for help with their pain and then there’s weirdos like this. 🤦‍♂️🤦‍♂️
[ne1ebx2] (score 42, diepte 0) lol yeah I just got that too and didn’t accept the request
[ne1jqi6] (score 40, diepte 0) If they would offer to like throw a couple bucks my way, I'd be more than willing 🤷🏻‍♂️

Not like most of us have pretty, perfect feet anyways
[ne1k4nn] (score 30, diepte 0) I mean, for the right price…
[ne1fmxo] (score 28, diepte 0) When I posted pictures asking for help I got 2/3 messages of people asking if I'd send feet pics.
[ne1v0em] (score 18, diepte 1) If I found a way to tap into the market for big ugly feet pics I'd make bank because I am absolutely not too proud to sell feet pics. Money is money.
[ne1lvkw] (score 16, diepte 0) I'd send them some pics...after they pay me $50
[ne1kqom] (score 12, diepte 0) Lmao this is making me laugh so much I’m sorry if it bothers ppl but I find it funny.
[ne1pnwd] (score 12, diepte 0) If any foot fetish people are reading this, I'll send you pictures of my dogs. 42M. Be prepared to pay handsomely for these prime, virgin tootsies. 

/s
[ne23yxk] (score 9, diepte 0) Lmfao. I know this is serious, but it’s also hilarious.

I’m cracking up at the fact they tried to sound like they were genuinely interested in helping you.
[ne1vx0j] (score 8, diepte 0) Y'all, is it that hard to find feet pics that they have to resort to these measures? They're in every swimwear mag?
[ne2de1t] (score 7, diepte 0) I’d love to find a man with a foot fetish! Never ending foot massages! Maybe love could finally fix my plantar fasciitis 😂🥺
[ne1n74i] (score 6, diepte 0) Hilarious! The lengths some ppl will go to. Amazing!
[ne1t0zf] (score 5, diepte 0) I've gotten messages like that on the beard and bigmanfashionadvice subreddits. Shits crazy
[ne377v4] (score 4, diepte 1) Nah, that’s too cheap. I’m only selling for $100 per pic per foot. $150 for a pic of both feet together lol
[ne3hnkz] (score 3, diepte 1) I was just thinking this
[ne2tcpx] (score 3, diepte 1) One persons pain is another’s pleasure 😁
[ne1oli4] (score 3, diepte 0) Omg lmao this is my sign to get off the internet for the day hah
[ne1qow4] (score 3, diepte 0) I’m dead
[ne2begq] (score 3, diepte 0) Oh for goodness sake
[ne2i2d6] (score 3, diepte 0) 😄 The trying to be sneaky about it by acting concerned is what made it funny for me. 😄
[ne3cbp6] (score 3, diepte 0) NO FREE FEET PICS!
[ne3ezvh] (score 2, diepte 1) I was thinking the same thing.
[ne433qg] (score 2, diepte 2) I haven't had any takers yet. I may have to slash my price.
[ne70wt5] (score 2, diepte 1) For real. Especially when you’re already on reddit.
[ne2e1sf] (score 2, diepte 1) Now there’s an idea!  I need to find me a foot man!
[ne3s984] (score 2, diepte 0) Shiiit ill send anyone feet pics for $$ hmu i aint no kink shamer
[ne70r09] (score 1, diepte 2) There’s a market for everything. Could look into giantess stuff
[ne40d3j] (score 1, diepte 2) Different strokes for different folks
[ne2geql] (score 1, diepte 0) The Spanish comments too. Bro is bilingual horny wtf 🤣
[ne2gwn2] (score 1, diepte 0) thats just so funny
[ne2hx95] (score 1, diepte 0) I mean , for a price,yeah.
[ne2ifss] (score 1, diepte 0) I'd take the money but not send any pics. Then I'd block them.
[ne2vmbl] (score 1, diepte 0) Good grief. WTF!
[ne2zqy3] (score 1, diepte 0) 😂 this is so not expected!! WTF?!
[ne35clm] (score 1, diepte 0) Ew
[ne3b6hr] (score 1, diepte 0) If they wanna pay inbox is open lol
[ne3eioa] (score 1, diepte 0) Am actually in tears 😂, what is wrong with people
[ne5tblu] (score 1, diepte 0) So pathetic and disgusting that men feel comfortable doing this bs.
[ne62sse] (score 1, diepte 0) Ew
[ne63a1p] (score 1, diepte 0) Ask for money 🤣🤣🤣
[ne70m0n] (score 1, diepte 0) It’s so crazy because there are soo many feet pics online they can access, yet they choose to be a creep
[nea8ucs] (score 1, diepte 0) This woulda pissed me off
[neex7nw] (score 1, diepte 0) Ridiculous feet loving mf s 😤
[nepuifc] (score 1, diepte 0) Thank you, she's now banned, don't hesitate to reach out to mods via our mod mail to keep our community secured! 🫂

=== THREAD wng912 ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2022-08-13  SCORE: 24  REACTIES: 42
TITEL: Do you tend to go to a running store and get recommendations when you want to buy a new shoe? Do you think their recommendations are useful? Or do you just buy online?
POST (source_id=post):
I'm curious what others do when they want to get new shoes. When I started running I would always go to a running store and get their recommendation based on watching my walk, etc...

After doing this for years it didn't seem useful because I would get recommended the same 4-5 shoes each time. Usually the popular stability shoes in a few brands. (Mizuno Inspire, Asics GT-2000, Saucony Guide, Brooks Adrenaline).

Eventually I stopped going into stores and just read reviews online before buying. I usually had a good idea of what I was looking for anyway, so it's worked for me for now. I also tried neutral shoes for a while as well, and they've been working out well for me.

I'm wondering if I should go into a running store to get recommendations since it's been years since I've gone? It feels like the shoe lineup has changed so much in the past 5-10 years that I'm a little less familiar with some of the brands.

Do others think running shoe stores recommendations are useful? I think they tend to over recommend stability shoes and insoles for some reason. The selection at stores also are sometimes limiting.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ik5a8ax] (score 95, diepte 0) I thought everyone here just bought Speeds at 50% off. There are other shoes?
[ik58wem] (score 34, diepte 0) FWIW, I do try to buy from local stores because I appreciate a local running shop. I walk in knowing what I want to try on, but I like to wear shoes before I buy them. And hype online doesn’t always translate to what’s comfortable on my own foot. Stores are great for that.
[ik5wotx] (score 24, diepte 1 OP) Yes there are Speeds v2 and now Speeds v3.
[ik4z9in] (score 21, diepte 0) I've never liked a shoe that's been recommended to me at a running store.   I spend way too much time reading reviews online and just order now.
[ik58stw] (score 19, diepte 1) To be fair, it'd be kind of silly if they recommended something that you couldn't try out right then and there. What else would be the point of going to a brick and mortar shop?
[ik53qk6] (score 17, diepte 0) This sub is where I look when I need new shoes. I’d rather crowd source my info than get it from a single, potentially biased person at a running store.  I also have a few YouTubers that i look to that seem to have similar tastes and successes as me.
[ik59gw5] (score 16, diepte 0) I find it totally depends not just store to store but employee to employee. I've been to the same store and received great advice from one person and flatout wrong information from another. Best thing you can do is go back to the knowledgeable people, regardless of store. 

I find that, on average, standalone stores have better knowledge. Every time I go to a fleet feet it feels more and more like the Dicks running department. 

I really try not to sample shoes online. I don't suggest keeping shoes you don't like, but returning shoes (and a lot of things purchased online) is often akin to throwing them away. They often don't re-enter the market because the cost of restocking is so high.
[ik7c0xp] (score 10, diepte 1) So your go-to move is to walk into a small business and waste the employees’ time before giving your business elsewhere … and you think the employees are the rude ones? 🤨
[ik5c15p] (score 8, diepte 0) I always have purchased shoes online (I know what I like and want to stick with it.) Recently went to a local running shop and I told them I loved asics, they didnt have any and got me numerous pairs of other brans to try but I ended up with some Sauconys (forget the model). Needless to say as much as I love my asics they helped me understand what my foot needs and running is so much more fun and comfortable with my new shoes! They also helped my BF switch from support shoes to neutral shoes (which he needed but didnt know!). So we were two very happy campers! I would definitely go back after my experience bc I found the staff very knowledgeable and helpful
[ik6t8gm] (score 8, diepte 0) Their recommendations are useful if I’m looking to buy a pair of last season’s Brooks Adrenaline 💁🏻‍♂️
[ik5u7kb] (score 5, diepte 1) NB Rebel V2!
[ik6748p] (score 5, diepte 0) From my experience running stores seem to put every body in either a hoka clifton or a Brooke's ghost lol. They usually just will pick a generic daily trainer that most people do ok in.

Another thing is I feel like they over emphasize the relevance of pronation/supination and need for stability v neutral trainers. Most people over pronate and do just fine in neutral trainers. Just a matter of strengthening ankles which comes in time.
[ik671oq] (score 4, diepte 1) There is definitely a spread with running stores. When I’ve been and sat with one of the older guys, stability stability stability, all in a size 1.5 too large. Visit with a younger staff member and they’re generally more open to what I’m interested in, as well as responding to how they’re fitting my feet
[ik62mn6] (score 4, diepte 1) Yes this!! I'm admittedly biased since I work in run retail, but going to small stores will generally help you get a little better insight, but it varies a ton. Trying as many different shoes on in person is the most helpful I think, just remember to stick with your gut on whether something feels off and don't let any sales people push you in a direction that's just not working.

And agree with what someone else said about over-recommending stability or insoles. Take any biomechanical advice they give you with a huge grain of salt unless they are a PT.
[ik4vhkm] (score 3, diepte 0) I just buy online. Because the stores hardly ever carry 4E widths.
[ik71ml1] (score 3, diepte 1 OP) To be fair that can be helpful if someone is just starting running. But it is annoying when you've been running for a while and you already know your gait.
[ik4v1k4] (score 2, diepte 0) You ever notice that you get recommendations for the shoes they have in store only? I’m not saying they aren’t well meaning but they are salesmen at the end of the day. I’ve had better luck learning on my own what works for me
[ik9qu9y] (score 2, diepte 1 OP) That’s a good point. Doing research ahead of time then going into try sounds good. 

Buying online can suck if you get something that doesn’t work because it takes so long to return and get something else.
[ik596v6] (score 2, diepte 0) All my shoe choices have been from online research. Only time I go onto a store is if I want to try it out first. Also went into an outlet once - fun and dangerous!
[ik5fgy0] (score 2, diepte 1 OP) Yes I've definitely had some good experiences in stores. Although currently there are mainly Fleet Feet stores near me, so I wish I had a better local store to go to.
[ikc1xut] (score 2, diepte 1) I'm so sorry you had this experience, that sucks. I wish this wasn't the case and totally get why you avoid them now :)
[ikc5m68] (score 2, diepte 2) Thank you! I know running seems to be getting more inclusive. I just have to find the right groups.
[ik6g6h9] (score 2, diepte 0) Generally I know what I want . Sometimes I look for recommendations
[ik6i6i0] (score 2, diepte 0) I’ve always thought it’s better to get more than one opinion. No matter how good the store is, you’re only going to be shopping with one salesperson and there are two things that can happen. One, they absolutely love a brand and want to put you into them. For example, I told a salesperson once that I do not like a really high stack shoe and was running in Kinvara’s. I was then suggested Cliftons. The other issue is them pushing you away from a shoe because they do not have the size and want you to buy something. I saw a store employee tell a female that a pair of Mizuno mens shoes were absolutely PERFECT for her feet. All that to say watching/reading the reviews online and looking at this forum will help you narrow it down to a few choices and then you can go from there.
[ik6wgew] (score 2, diepte 1 OP) Yes I think I've always been recommended the Adrenaline.
[ik50x19] (score 1, diepte 0) At the beginning I went to the local running shoe store and got whatever they recommened but by now I am spending way too much time on youtube watching shoe reviews, on runrepeat and on this sub.

So now I‘m just checking a couple sites and waiting for sales for shoes which I find interesting. 

I got an adidas adios pro 2 and the Nb rebel v2 for the same price I spent on the nimbus 23 the at the store.
[ik5ckom] (score 1, diepte 0) I watch the YouTube channels: Run Like Heller, Believe in the Run, Running Warehouse, The Running Channel, Running Shoe Geek, kofuzi and The Run Testers to keep up with the shoes that I am interested in. I also read opinions here on shoes. I only buy New Balance so it cuts way down on the models that I look at.

I have bigger than 4e feet so going into a store is usually not useful.
[ik5u1o7] (score 1, diepte 0) My local running shop selection is average at best and over priced. I don't think I've bought a pair of shoes from any of them in the past 15 years. I only buy online or at clearance stores (where the people working there wouldn't have a clue what the shoes are anyway).
[ik5wdcb] (score 1, diepte 0) I do like to support my local running store, but always feel out of place and almost frowned upon when I shop there. I’m not the typical looking  small runner, but a bit larger than average. I’ve been running regularly for five years, even running every day for a whole year totaling over 1000 miles. So I really hate being frowned upon when trying to support my local store. They are just pretty unfriendly. I just bought a pair of half off Hoka Rockets there, and had the same dismissive treatment. Those weren’t what I was originally looking for as I needed a new daily runner. I’m glad I found this Reddit as I went through all the recommendations and ended up purchasing a pair of Saucony Torrents. They feel great! Excited to branch out from my Hoka Machs and try a new brand. Thank you!
[ik5z8jb] (score 1, diepte 0) I do both. I do research ahead of time and come in with a couple pairs that I want to try on but I also try on a few shoes that they recommend. If it's a reputable running store and employee, the can usually provide feedback based on what other customers have said to them rather than just the few reviews I've read online. It's a good mix.
[ik60qnt] (score 1, diepte 0) Size 15 here. A local store will likely have two of the following:

Brooks Ghost

Hoka Clifton

Saucony Guide


...and some 14s they ask me to try on that 100% won't fit. They will likely tell me to get the Guides (or whatever random stability shoe they have lying around) because I'm a big guy. I'm a very neutral runner, so...


Anyway, I just scope runrepeat and google for deals and go that way. No problem buying online as long as they have a good return policy.
[ik652u3] (score 1, diepte 0) Yes and no. 

I take the advice and kind of meld it with my own research and reviews I have seen. 

They have been good at pointing me away from shoes that won’t be good, but not always spot on with shoes that will be good if that makes sense. 

Like they can tell me what brands will be too narrow because of the scan, but of the ones that will fit well they haven’t really been reliable at finding the right ones for me. It usually still comes down to trial and error. 

The personalized fit is definitely the biggest perk, but as far as shoe knowledge goes, most of them are no different than the average well research user here or YouTube reviewer. Both get to try shoes early, but in the end they aren’t getting my secret knowledge that we or anyone else can’t find. 

As for them being more experienced, it’s just not the case really these days. The average shoe store employee around me is a hot out of school running enthusiast not a former shoe manufacture employee or sponsored athlete or anything of the sort of that makes sense. Again online reviewers probably have more experience than half or more the shoe store employees out there. 

Bottom line for me, is I still value their input because I can bounce questions back and forth quickly, but I don’t take it as an end all be all and do a lot of my own poking around and review reading/watching from long-standing reviewers. In the end trial and error is really the only way.
[ik8lm93] (score 1, diepte 2) If they have my size and color I buy it there, but they rarely do
[ik7lhsa] (score 1, diepte 0) I kinda do both. Usually I have 3 pairs in rotation if I’m training for a race. 2 pairs when running for fun. I want to support local running store so I always dedicate 1 pair for them. I’m in between of stability and neutral. Usually they recommend stability I might bargain to light stability. I then use it as my daily trainer for easy runs. The other 1 or 2 pairs are dedicated to my own interest. I follow this sub and watch lots of YouTube videos so I always have my preference usually it’s faster shoes, like speed 2 and Mach 4, and I’ll use it for workouts. I’ll get that pair online and usually online has better discount too. I might also get my favored shoes from local stores if they have it to support them even though online has better deals.
I find it work pretty well for me
[ik8iiu3] (score 1, diepte 0) I’m open to buying from my local store, but honestly there isn’t a good running shoe store near me.  

I usually know what I want, so it’s easier to buy online.
[ikbsmra] (score 1, diepte 0) I’m a pretty firm supporter of the local running stores. A shoe fitment has helped tremendously in multiple ventures for me (thru-hiking and running). 

My last pair of shoes was my first pair getting back into running and told them crew at my local store my goals. I have an incredibly high arch and need a lot of support under them. We tried the whole saucony line and I landed on the Kinvara.
[ik5bgwy] (score 0, diepte 0) I kept getting hoka recommendations from my local store and the ones they suggest never fit me well or not in size. Its comical. and they just seem to recommend a totally different model of hoka that has nothing to do with anything but that they think have my size, and they don’t fit either.
[ik5w2rh] (score 0, diepte 0) no because I think YouTube reviewers do a way better job giving you the low down on a shoe.
[ik61hxh] (score 0, diepte 0) I go into stores and annoy employees and talk to them about this subreddit and usually leave with nothing

Here’s a recent experience: in Melbourne for work for a week last week (from USA) went to nine factory store 3 days in a row. Was close to my hotel. Ended up buying zoomx tempo next for $70usd after discounts and currency conversion. It was hard to convince myself to buy them. I usually buy online but when traveling to countries with good exchange rates I like to buy. 

I usually wait for discounts after trying on in stores lol
[ik6y2vo] (score 0, diepte 0) I hate the "Can you run over there I wanna look at how you run". 
I came in to try a model before I order the correct size/color online, that's it
[ik58mi6] (score -1, diepte 0) Like in Parks and Recreation's Ron Swanson famous one liner:

*Enters Lowes and an employee comes near*

"Hi there! Is there a project you're working on?"

" I know more than you."

*Walks away*

(Jk, I always appreciate young employee's comments, but I think I know better)
[ik58z6q] (score -7, diepte 2) That’s true but I have had shoe stores try to say “we will order it for you!” So I can buy something. I guess my point was they are just trying to sell shoes

=== THREAD qkrhzv ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-11-02  SCORE: 13  REACTIES: 41
TITEL: Plantar Freakinitis
POST (source_id=post):
Anyone have any tips to treat plantar fasciitis?  

At this point, I can run 10 km with zero pain, but wearing socks and shoes for five minutes and my arch and heal are in serious pain. 

Golf ball massage and ice, lots of stretching, but little improvement in a week. I could really use some suggestions!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hiyq8qq] (score 10, diepte 0) I used to get this when I'd wear shoes that didn't have a wide toe box. 

I've since begun accumulating shoes with wide toeboxes.
[hiyc4ar] (score 8, diepte 0) Magnesium supplement? My spouse suffered from plantar fasciitis and had a steroid injection, but taking even 200 mg of magnesium glycinate daily has kept them from having to have another injection.
[hiyhnve] (score 7, diepte 0) Same! I can run marathons unshod with no issues but can't do a single mile in shoes, even minimal ones, without my arch hurting like hell. I have never figured it out so I just stay unshod pretty much all the time. I use Skinners for walking around in winter which are more socks than shoes so not painful.
[hiyxi8q] (score 5, diepte 0) change the socks. I have xeros too but get toe socks. also something is either too tight or too weak in your surrounding feet muscles. it's not enough to stretch something, but to have the supporting muscles you want stretched, strong enough to hold those muscles in a stretched position. actually do foot exercises. lay a towel flat on the floor and crunch it with your toes until it's bundled. take resistance bands and do static holds with each toe. do tibialis raises. good luck.
[hiznx8e] (score 5, diepte 0) Go see a podiatrist. I spent all of 2020 running in minimalist shoes/unshod and in early 2021 developed PF. The docs will tell you to never go barefoot during the healing process. I really tried bucking their advice because many suggest that you need to strengthen the foot. I spent months doing stretches, wearing a night brace and various compression socks.. I finally gave in, stopped going barefoot and purchased new specific shoes and inserts. Within 1 month my PF pain decreased considerably.  

Recommendations: Hoka Cliftons, Superfeet Green Inserts & Oofos slides for around the house.  

I'm working my way back to barefoot running because I really enjoyed it. I'm not sure how I developed PF, but I imagine it was an accumulation of too many miles and ramping up my speed during training in early 2021.  I have been able to go out in minimalist shoes lately for quick 3-5 mile runs with no pain, but I don't want to push it so I'm easing my way back. For now I'm running in an old pair of Altras, which hasn't been causing any pain.  I still walk around daily in my Hokas and around the house my Oofos. I never go barefoot, for now at least. 

It's really weird to go back to shoes after completely transitioning to barefoot for a full year, but it is what helped me.  

If it becomes an ongoing issue, check out r/PlantarFasciitis. Great community with a lot of helpful tips. 

Best of luck to you.
[hizv0bt] (score 5, diepte 1 OP) I hear you. That’s maybe a last resort, but I will keep it in mind. 

I’m about 13 years in on bare footing and love it - so many chronic injuries disappeared, so I’m hoping I can work through this one.
[hiyd17t] (score 4, diepte 1 OP) Thanks!  I was taking that stuff consistently for a while and stopped a month ago - coincidence?  Maybe not!
[hiykgth] (score 4, diepte 1 OP) Are you me?  I’ve been avoiding regular shoes for a month now, but snowboard season is coming up and I need to be able to wear boots!

I can truck around all day in my xeros, but sooner or later I’m gonna have to fix this.
[hiyb7od] (score 3, diepte 0) I’ve suffered from plantar fasciitis from time to time. I had a doctor that had the same problem and suggested using a prostretch 3x a day. I used it in the morning after work and just before bed.  I felt better after a week or two. It’s the least evasive option. You can find it on Amazon. I bought the single because it’s easier to use.  There’s a video in the Amazon link that will show you how to use it 

Here’s an link to Amazon: 

ProStretch The Original Calf Stretcher and Foot Rocker for Plantar Fasciitis, Achilles Tendonitis and Tight Calves, Made in USA https://www.amazon.com/dp/B000GAAXGK/ref=cm_sw_r_awdo_navT_a_7BZK5R232E7ECEJ4WFRW
[hizyj7u] (score 3, diepte 2) Probably not a coincidence. I take magnesium for migraines also, and we ran out for a few days before I got more. In just a few days, I noticed a buildup of tension / tightness in my calves, that I can't attribute to anything besides lack of magnesium. 🤷‍♀️
[hiyo8tk] (score 3, diepte 2) We don't get snow here beyond a miserable couple of days of slush per year, so I've given up on fixing it.
[hizvf13] (score 3, diepte 1 OP) It could be my choice in casual shoes too. I’m starting to wonder if 18 months of working from home has let my feet grow too wide for work shoes!

Wide toe boxes - googling…
[hj02gqj] (score 3, diepte 2) EU has tons of options for wide toe box shoes.

Honestly the only segment that barefoot shoes haven't really figured out yet are robust boots/winter boots. 

Like they have hiking boots but nothing insulated. 

Honestly I'd take the form factor of minimalist shoes but stiff like traditional boots even if there's just a little bit of give relative to my Danners.
[hiyrw9y] (score 3, diepte 0) Maybe tight calves or hamstrings? It's all connected
[hj041pa] (score 3, diepte 0) Strength building if often the answer to pain. Do you do calf raises?
[hj0w9ij] (score 2, diepte 3) I use vivo trackers in the winter & snow. They're definitely a hiking boot, but they're waterproof and if you get a roomy size I've found them quite warm with thick wool socks. I noticed that they recently released actual snowboots for kids-- maybe they'll make their way to adults?
[hj0luzr] (score 2, diepte 2) Just look for barefoot shoes that are suitable for work.  There's loads of options nowadays.
[hiyr4st] (score 2, diepte 0) jacknobber II massage tool.  20-30 seconds on each foot in morning and night. or as often as you can.  Just as hard and fast as you can until it gets hot from friction.  years of stretching and rolling did nothing but that little thing cured me in about 2 weeks.
edit - to be clear - hold in your hand and rub it on your foot.
[hizxovw] (score 2, diepte 2) yea tell me about it.  I'm trying to sit in a squatting position as much as possible to loosen up the hips and ankles
[hiznk0j] (score 2, diepte 0) On a verge of desperation, after months of pain, I tried everything, including very expensive pseudo-scientific treatments like TECAR, which of course did nothing.

The only thing that help immediately and then solved the issue for good was:  


[https://www.youtube.com/watch?v=En7UXWRyKvM](https://www.youtube.com/watch?v=En7UXWRyKvM)  


Spoiler alert: it is painful!!!
[hizvvqd] (score 2, diepte 2) I read you original message, but I was wondering if a golf ball isn't too hard. The spikes in the massage ball really worked some magic for me.
With this ball I was even standing on it with one leg. All the body's weight on it.
[hizylva] (score 2, diepte 0) Put a broomstick with no broom in the corner of a room. Press down and explore pain. Solved 3 years of PF.
[hj0f6wl] (score 2, diepte 2) https://youtu.be/1eAOMrxO75I
[hj0d1sm] (score 2, diepte 1 OP) I’m in the second week of rest and getting antsy!  I’m the worst patient when it comes to being patient.
[hj0aadm] (score 2, diepte 0) I've gotten myself into minimalist shoes with zero drop in addition to some daily ankle exercises with calf stretching. Just be sure you're not heel striking.  Doesn't have to be super strenuous but just consistent.
[hj11dsm] (score 2, diepte 0) Hamstring stretches whenever you feel it and half of the time when you don’t. I have the same issue- can run miles in VFFs but can’t stand on a hard flat floor for very long. 

I saw the toe box comment, I’ll be trying that too. When I run in vapor gloves I get PF pain too. Maybe the narrower toe box is the issue.
[idiizch] (score 2, diepte 0) I swear by Sketchers arch fit shoes. I am on my feet all day amd these are the only shoes I can wear.  I tried every insert, exercise,  supplement.  Never had a shot and want to avoid it.
[hiyduca] (score 1, diepte 1 OP) Thanks!  Goggling now….
[hj1wz63] (score 1, diepte 1) I have exactly the same issue. I turned barefoot 6 years ago and I cannot wear shod at all. My knees hurt so bad,my feet aches. Is skinners waterproof?
[hk17srk] (score 1, diepte 1) Give Whitin brand a shot. Amazon usually has them, 35 bucks you cant go wrong.
[hk19i33] (score 1, diepte 2) I have those. They're ok on trail but a mile on road and I have to stop because of the pain.
[hj11de5] (score 1, diepte 4) I might drop the $$$ and get the softstar boots. Their shoes aren't for me but these boots look like they might hit the spot. Just go up a half size to double up on socks. I just found those 15 minutes ago though lol.
[hizvbxq] (score 1, diepte 1 OP) Googling!  Thanks!
[hizv9lo] (score 1, diepte 1 OP) That’s what my instincts said too. My calf’s are strong as heck but a lot less flexible than when I was younger.
[hizv7qy] (score 1, diepte 1 OP) I assumed too tight, but too weak could be true too/instead.  Thanks!
[hizvmfx] (score 1, diepte 1 OP) I’ve been doing that with a golf ball under my desk. First couple of days sucked, but the pain is very focused in one area and it feels good to roll it. 

The rest of the pain comes back with shoes though, but I’m hoping it’s progress. 

Thanks!
[hizx2sd] (score 1, diepte 3 OP) I imagine they’d also help get traction so the ball doesn’t slide around as much.  Maybe I should upgrade the ball.
[hj0d7jv] (score 1, diepte 1 OP) Standing on it?  Massaging my foot?
[hj0d4gp] (score 1, diepte 1 OP) I figured running 50km a week was enough to strengthen my calves, but maybe it’s not enough.
[hj08xg8] (score 1, diepte 0) Take a week or two off? Sometime the most painful option, but if it was something acute which started the pain, time off can let that heal so you can come back without pain.
[idjmpm7] (score 1, diepte 0 OP) I ended up just resting for three months. I’m 100% now and back running and hoping it doesn’t come back.

=== THREAD 5rkqu9 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2017-02-02  SCORE: 8  REACTIES: 41
TITEL: Need bifl shoe help. Big heavy abused. Suggestions?
POST (source_id=post):
I am 6'4" 400 pounds. Size 13 widd. I destroy shoes. Believe it or not the only light weight shoes i can wear that last more than 2 months (barely) without hurting my feet is crocs. I must keep 10 plus pair on hand when i can het them on sale but damn are they expensive as i burn through 5 or 6 pair a year even on sale.

The problem is not the shoe surviving. I have never worn through a sole or ripped a toe or side.

I literally destroy the internal structure of the sole or something and my feet begin to hurt. Bad.

Insoles only help so much and last 3 to 5 weeks tops. Though i love the insoles in my thoroughgood boots. Gonnanhave to try and get more of those.

My thoroughgoods and chippewas are absoslutely amazing but they are too heavy and a pain to put on daily. Their mass and sheer size make it a pain to get in and out of the car daily.

I am a delivery driver so i walk 6 or 7 miles daily and worse have to get into and out of the car 50 plus times daily. This is where the boots just suck.

I am looking for bifl shoes that can hold up to my mass. I would be ecstatic to get a year out of a pair of shoes if i could get them for under $150 which is about what i spend on crocs yearly.

Remember. Most of my shoes still look fine even new when i give them away. I think i am crushing the soles themselves to the point where they stop properly supporting my feet which causes my feet to stary hurting and its time to replace them.

For example. New balance are probably some of the most comfortable shoes i have ever worn. They last 2 maune 3 weeks and they are toast. They just fall apart and i crush them.

Those freaking things are super expensive when you cant even get a month out of them. Ouch. At $70 a pair i would need to get a solid 6 months from them.

I wanted to try some chippewa oxfords but holy shit over $200. If i KNEW for certain i could get say 18 months from them i would but i cant afford to gamble that much on an unknown.

Suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dd84tq9] (score 36, diepte 0) Honestly dude I'll just say it-- at 6'4 and 400lbs, you're obese and arguably in the category for being morbidly obese. Your next pair of boots can be made of mithril and they'll fall apart.

Now if you're walking 6-7 miles per day, you're clearly doing a solid amount of daily exercise so what you need to do is work on your diet. Reduce portions and you'll lose weight-- simple as that.

Believe me, I hate posts where people get sidetracked like what I'm doing right now but I'm telling you, at 6'4 and 400lbs you won't find a pair of boots that aren't going to fall apart and unless you're in crazy good shape, the L part of BIFL is being needlessly shortened. I'm not trying to sound like a dick or anything like that-- just trying to offer the most realistic advice.

Edit: /r/fitness is a great place to start by the way. I noticed in an older post you acknowledged your state and wanted to work on your weight. Better late than never, and I really hope you follow through on working on your weight. Do it for whatever reason motivates you, whether it be health or vanity.

Edit 2: Shit I'll actually help you out if you need any basic advice and you just want to communicate via PM. I'm no expert but I used to be a varsity athlete on a few teams so I know my way around basic fitness/diets. Best of luck man, really.
[dd8iypm] (score 9, diepte 2) Try a keto diet, that essentially removes hunger pangs from existence.
[dd89bzy] (score 6, diepte 2) Weight Watchers works.  You're killing your feet and yourself.  Save the money you're wasting on shoes and do this for yourself.  I can guarantee that you can cheat up to 3X your "points" per day and you will still lose weight.  If you don't want to try this (although WW is fantastic, great people) see if your local hospital has a group weight loss program.  Usually no charge.  You need the help.  Good luck, and God bless you.  I have been in your shoes, my friend.
[dd8smml] (score 6, diepte 0) Formerly 500+ lb man here, 6'2'' and have had the same issues and experience.

I was going through shoes at an alarming rate as well, but because of being unemployed wasn't able to replace them often. 

Lucked out and found a spanking new pair of Doc Martins in my size. My back and feet felt better in two days and most of my posture issues disappeared as well.  Those shoes lasted me 10 months. 


shout out to /r/keto helping me lose about 170 lbs in the last two years.
[dd8m31i] (score 5, diepte 3 OP) I cant afford programs (money really is that tight insnely so) i never thought of checking for hospital programs that is a fantastic idea to look into.!

Besides the mass i am very healthy (doctor did a full workup and was surprised probably because of how active i am but it cant last at this weight diabetes or simple strain will get me eventually. so i assume my issue is not biological but phsycological alas i have no health care so i cant see anyone about it.

Thankfully i dont have a sweet tooth like my pop but a savory tooth. Burgers pasta steak. Part of my problem is that i work such insane hours (80+ a week) that i have no real time to cook. Which means unhealthy foods a lot of the time. A big problem is pizza. Alas it is extremely hard too turn down free when you dont have any money does not even taste that good but.... Free. Very hard.

And now that pop has died and left me a lovely $225k in debt on my $18k a year wages that bankruptcy cant help me with..... Yeah life sucks.

Just so god damned tired of spending $150 a year on freaking crocs.

Mind you i am working the problem. I am 440 pounds down from nearly 500. But its so excruciatingly painfully slow a progress. I was making decent progress when i was riding but i work so many hours now i cant even enjoy that anymore. 

Drives me insane.
[dda5f8b] (score 4, diepte 4) It takes about a week to adjust but it is a hugely successful diet and will definitely eliminate hunger pangs
[dd9u1n7] (score 4, diepte 0) I wore Keens when I was 6'6 360lbs and they never wore out, now down to 220 and still wear the same pair I had for years and years. I wear a size 16 wide and they are the most comfortable, durable shoes I've ever owned - friends dad who is a contractor turned me on to them after years of work boots wearing out. It is all that he wears now and so do most of his employees. The every day walking around pair that I love is called the Portsmouth shoe, but they have tons of styles.
[dd880m2] (score 3, diepte 1 OP) All great advice. Alas its of no use to my foot problem which will remain a problem for the years it will take me to lose weight. I need to solve the foot problem now in a format that wont bankrupt me. 

Any advice on quelling hunger?

Fitness is not my problem eating is my problem.
[dd93lza] (score 3, diepte 4) You work 80+ hrs a week and make 18k a year? Jesus.
[dd8cskt] (score 3, diepte 2) Try r/loseit 

It may have ideas.
[dd9bcqz] (score 3, diepte 3) Seconding keto, ESPECIALLY if you have a savory tooth.
[dd9obn2] (score 3, diepte 3 OP) now that got my attention as I am assuming the hunger drive is what is doing me in.

let me explain how fucked up this is. I will sometimes make lunch 7-11. 2 hot dogs no buns with some sourkraut.

I stopped. I did a mental check ok what did I eat today? just breakfast?

I pull down the visor to get my money and a receipt falls out. the receipt for the 2 hots dogs I already bought 2 hours earlier. completely GONE from my memory as if it never happened until I saw that receipt. how fucked up is that? I wanted to destroy something in that moment I was so steaming mad.

its like my god damned mind is screwing with me.
[ddajsdk] (score 3, diepte 0) I'm a big dude and I feel your pain on this. I'm a huge fan of Red Wing shoes. I'm not in my feet all day, but I've been wearing their Oxford shoes 14 EE for two years. The pair before that lasted four years. They are pricey, but so comfy and worth every penny. About 12000 of them to be exact.
[dd8t8rr] (score 2, diepte 4) Good for you working on it man. My rec is look at uniform stores. I've got weird feet and when I was walking all day I got some nurse shoes. Similar to NB. Designed for standing and walking all day and they were cheaper. 

Also made due with dr scholls inserts for a while. I still had issues but a little padding made a decent difference for me.
[dd90jv7] (score 2, diepte 4) How much do you eat a day? You can't stay fat if you don't eat enough to maintain that mass.
[ddbffgo] (score 2, diepte 4) Just curious: why do you say you've inherited your father's debts?
[dd8xzcz] (score 2, diepte 4) You need a calorie counter. It's an in and out balance.
[dd9c5hq] (score 2, diepte 4) As long as you feel fine you should be okay. There was a man who ate nothing for a year and was fine.
[dd8es5h] (score 2, diepte 1) Gotta get them rune boots not the mithril ones
[dd8xsv3] (score 2, diepte 0) Instead of replacing, spend some time and money on insoles.  Maybe even see if you can try insoles in the store and walk around for 10 min in each pair.  I like Superfeet, but I don't have the same concerns.  If it comes down to it, get custom insoles.  If the rest of the shoe fits (instep, width, length, etc), there's no need to replace.

As for losing weight, I recommend something like [DIY Soylent/Schmilk](https://diy.soylent.com/recipes/schmilk).  Replace dinner with a shake, and/or carry some in the vehicle.  It's fairly filling, healthy, cheap, and much less calories than pretty much whatever you're eating.  After a while, you get less hungry and can take other steps to losing weight, if you so desire.  

You're doing plenty of exercise, so don't worry about that.
[dd818mr] (score 1, diepte 0 OP) Rules say i should flair but i dont see a way to do that. No options have the word flair anywhere? Is that something i can only do from a desktop browser?
[dd9o226] (score 1, diepte 5 OP) well from what I understand the math says I must be eating around 4500 cals a day just to stay the same weight and the math can't lie.
[dd9o1d5] (score 1, diepte 5 OP) 40 hours a week unpaid. the family business can't afford to pay me anything (I own it now) without it however we are screwed. a blessing would be surviving long enough to sell it which would wipe out all teh damned debts hanging around my neck.
[dd9cou1] (score 1, diepte 4) It sounds to me like you've got a good head on your shoulders and are making progress against some pretty big challenges.  I am also a purchaser of Crocs, SAS, Birkenstocks, whatever in an attempt to keep my feet happy.  Have 2 pr of custom orthotics too.  Pre-diabetic.  I am telling you all this so you are reassured that I spoke from a place of care, not bashing you.  Found out about the hospital program when my back doctor referred me to it.  I have a couple of herniated disks.  Anyway, good luck my friend.  You are not alone with these issues.  And CONGRATULATIONS on losing 60 lbs.  My God, that is an insane accomplishment!
[ddbm4nv] (score 1, diepte 5 OP) well technically I did not inherit them. technically (legally) they are "my" debts as they are in my name.

I wish to dear god they were in his name because then they would have died with him.

the worst is the business that he put in my name without telling me. sales and use tax attaches personally. so that $77k debt is attached to me personally. Can't even declare bankruptcy. won't effect it at all.
[ddbpcom] (score 1, diepte 6) Okay, it sounds like you may have discussed this with a lawyer, but if you haven't, please do.
[ddc9x4j] (score 1, diepte 7 OP) I am looking at options. his accountant was surprised to find it was all in my name and is looking into it. I am very doubtful anything can be done as they will not so readily let such a debt slip away if they can prevent it and I literally can't afford to pay a lawyer a damned thing.

he has pretty important lawyer friends. assuming I do end up needing one I am uncertain as to how much help I can expect from them and at what cost. maybe none. I will have to wait to see what the accountant discovers.
[dd8e37a] (score 1, diepte 2) Drink water when you feel hungry to try and slow down hunger. Look for food replacements online for any peculiar or strong cravings you have, your body may say "eat sweets" but there may be an associated dietary deficiency your body is actually looking for and your brain associates it with sweets (not specifically sweets we get all kinds of cravings where our bodies are looking for something specific). Don't buy unhealthy snack foods, if they're readily available then you will be tempted. Don't food shop when you're hungry, it's a slippery slope. Learn to cook if you don't already know how. Take pictures of yourself in your underwear and put them up where you will see them. If possible on your fridge and/or food cabinet doors or at least on your bathroom mirror. If you find you are using food as a coping mechanism to deal with stress/depression/anxiety or any other emotions you may want to seek therapy or some kind of professional help to create new coping mechanisms.
[dd8ma18] (score 1, diepte 3 OP) I probably need some form of professionl help. Since i have a good body i assume my issue is physcological alas that requires health care which i do not have  

Yes. Drinking water does help! And its cheap too :-) but only so much before it does nothing for the hunger and i piss like a race horse. I must go through a gallon a Day sometimes. Less in the winter.

Oddly enough fasting seems to actually work well. The hunger pangs die down quite a bit after day 2 but with my size and activity level i am deathly afraid of hurting myself without a doctor.
[dd9nyph] (score 1, diepte 5 OP) I just have to be careful. the consequences to me if I get sick are quite severe. one week out of work and I would quite literally be ruined.
[ddebj7g] (score 1, diepte 2) Sometimes you can find big bags of baby carrots for really cheap. Even though they're boring, if I have them handy I snack on them rather than buying a candy bar or junk food. I also recommend buying frozen broccoli and peas as something cheap, healthy and easy to make at home to add to a meal in place of something worse.

Sorry I don't have any shoe recs!
[ddeeyq0] (score 1, diepte 3 OP) I hate uncooked carrots. nasty. but cooked one of my favorites of all time. god I love carrots (cooked)
[dd8qzjv] (score 1, diepte 0) Have you tried hiking shoes? 

Something like the Danner Trailtek or Mountain?
[dd9o8wj] (score 1, diepte 1 OP) hehehe yeah. trail runners. DESTROY them. sometimes in DAYS not weeks.

I have read about danner's I might look into them.
[dd9o89k] (score 1, diepte 1 OP) 10 months is a bit on the expensive side (that would be more than $150 a year) but its good to know good boots CAN at least hold up that long.

what gave out on them?
[ddi0ef6] (score 1, diepte 2) my ankles roll outward easily and especially while I'm driving dirt on the floor of my car wore through the side of the leather. 

It's asthetics and all this damn snow that keeps me from wearing them, the soles are still great.
[ddk5c1a] (score 1, diepte 3 OP) hmm never wore a pair out like that. the soles break down and stop supporting me long before that kind of wear can set it.
[ddl4a58] (score 1, diepte 4) that's why i'm a fan.  too bad their only 4e widths are steel toe.
[dd9o6r0] (score 1, diepte 1 OP) the insoles are not the problem. at least I don't think they are. its the structure between the insole and the foot that I am destroying so I no longer get support and my feet start to hurt.

even the material the crocs are made of eventually "breaks down" or something under the load and just don't "support" anymore and the feet start to hurt again.

and I don't mean "an ache" that is annoying. I mean debilitating I need to sick down now and get off my feet pain. fresh shoes? I can walk all day no problem.

I might have to just take a risk and trying wearing my chippewa's daily and "see what happens" I would just hate to destroy such nice boots quickly.

I will look into the shake thing. less hungry and CHEAP are just the words I like to see.
[dd9nzw7] (score 1, diepte 1 OP) probably my favorite meal to eat. very expensive but so delicious and thankfully not a dressing pig. i love vinegrette's

alas as mentioned salad is quite expensive and you can't store it.
[dd9ah2s] (score -1, diepte 0) Maybe try a salad

