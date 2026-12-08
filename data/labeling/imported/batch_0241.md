# Label-batch batch_0241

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
Schrijf het resultaat naar `batch_0241.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: vkrrk3, 16qpfm4, 13gqsm4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD vkrrk3 ===
SUBREDDIT: r/walmart
DATUM: 2022-06-25  SCORE: 36  REACTIES: 137
TITEL: What shoes do you guys wear?
POST (source_id=post):
Shoes are one of the most important pieces of equipment that you carry with you each day, and after becoming a cashier, I've just now realized that. To my fellow retail workers, what shoes have you used to cure or treat your foot pain? I'd like to keep the budget down to $200 or less, but if really necessary, I'm willing to spend more. I've heard some good things about the Brooks and Hokas, but I just couldn't find my right size when I went to the sporting goods store today. 



And no, I'm not getting Dr. Scholl's. I've already tried them and they're fuckin ass.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[idr0ml0] (score 24, diepte 0) Hoka One One Bondi 7

They're like 150 bucks but they're the best shoes I've ever had.

Perfect for 12 hour days on extremely hard DC concrete floors.
[idqypi8] (score 18, diepte 0) New Balance with insoles
[idrcgx8] (score 16, diepte 1) Nikes are all show and no go, they are garbage for support, I’ve run hundreds of miles in many brands over a span of about 15 years and Nikes just can’t hold a candle to a good fit run shoe
[idrdvx0] (score 14, diepte 0) I’m out here with red high top vans while y’all are prepared for the apocalypse lol
[idqy8fz] (score 11, diepte 0) Sketchers max cushion.
[idqzdxh] (score 9, diepte 0) New Balance.  Dad Shoes are the best shoes—especially if you have wide feet.

Doesn’t hurt to get insoles though.  Extra comfort with roomier shoes are a solid plus.
[idr9n0y] (score 8, diepte 0) Steel toe boots, you get used to em eventually and I’d be down some toes without them
[idqzv5t] (score 6, diepte 0) i got nike air force ones with dr scholls memory foam slip ins over regular insoles, and my feet seem to be in the middle of size 11.5 to 12 so the size 12 with the double insole still has a little wiggle room and honestly as long as they don’t fall apart in a few months i’d say they’re amazing. i bought a pair of composite toe filas i believe for “outdoor” work right when i started but we had a storm one night and i stepped in a puddle and them shits fell apart like instantly. filas we’re like $60 and nikes were like $100. some scholls are ass tho, it’s all about your current shoe and what exact type of support your looking for. the gel and then the specific type pain like arthritis/knee are a real hit or miss tbh. i just got good ole regular memory foam cushion. but i run freight all night versus standing at the register so that could be a variable too. my feet would hurt more from standing vs walking, and i don’t think i could have any sort of shoe or insole support to fix that. id say you have a decent budget, i was going for the more “cheaper route” but when i realized the air forces were like $30 more than what i’d be paying for some dad shoes i just ran with them for the little “flex” and they’re not too bad on quality so far. i think i’ve had them for 3 months now.
[idrgy95] (score 6, diepte 1) I would absolutely love to see a BIG GUY at Walmart in his blue vest with his toe shoes on asking me if I need help.😭😂😂 I would absolutely die.
[idruc5h] (score 6, diepte 1) With Dr Scholl's work inserts and double socks. Can and have stood all day in those.
[idrc33y] (score 6, diepte 0) Steel toes the grey pair that you pay store cost for
[idrc9ij] (score 5, diepte 2) Or a good pair of brooks
[idrh6kv] (score 5, diepte 0) I can't tolerate a heavy shoe, they get hot and my feet land harder causing more strain on my legs and feet. I NEED breathable (thin) fabric lightweight shoes. I got this $70 shoes for crews shoe from Amazon that were also slip resistant and they are easily some of the better shoes I've used for Walmart.

I am a quiet walker and the one time I used heavier shoes, one of my peers literally asked me "why do I hear your footsteps?" That question caught me so off guard and that's when I realized the weight of my feet were causing me problems.
[idr598y] (score 4, diepte 1) Hoka is the only way to go
[idrj730] (score 4, diepte 1) This. I got mine from runningwarehouse during a sale. Shop previous years models to save money. The shoe tech is nearly the same.
[idr0xsr] (score 4, diepte 0) I’m in love with ASICS, that’s all I’ll buy now. I’m trying out a Dr Scholls stability insert right now, it’s better than no insert but I’m still trying to find something good for my Achilles tendonitis and plantar fasciitis
[idr1b0h] (score 4, diepte 0) Brooks and ASICS sneakers are in general great if you are pronating, but Nikes and new balances are comfortable as well.
[idrhnem] (score 4, diepte 0) Merrell Moab 2 mid ventilator with superfeet orange insoles. Buy the same shoes 1ce a year, and I feel no pain in my feet anymore even after walking 21000+ steps a night.
[idrhyqv] (score 3, diepte 2) That's what I had when I was working there. Not nearly as pricey as New Balance, and they supported my high arches. My back pain pretty much disappeared after I started wearing them. 

Still want a pair of New Balance, everyone keeps saying they are amazing.
[idrlhuc] (score 3, diepte 2) that's crazy cause they're so perfect to me for support. any type of air max, but has to be air max cause that support is just too nice
[idra4kn] (score 3, diepte 2) 110% this! I've got cerebral palsy and I've worn nothing but DC's for the past like 15 years because they are indestructible AF but it got super hard to walk in them but my hokas are amazing.... Way more expensive but way worth it in the end
[idr1cm7] (score 3, diepte 0) Brooks are good. To me the Launch are actually the most comfortable for working. Ghost/Adrenalines are pretty close behind but way more expensive.
[idr257n] (score 3, diepte 0) Merrell Moab 2
[idr2y5l] (score 3, diepte 0) I've got some $30 fake toe shoes and I love them. I'm the opposite of you guys. I can't have much cushion. I used to wear Vibram Five Fingers until I wore them out. I hate wearing real shoes and I'm not a small guy at all.
[ids95wd] (score 3, diepte 1) How them arches feeling right now? Pretty good I'm guessing /j
[idt7fvt] (score 3, diepte 2) Lol I probably should get something better since I am a door host
[idre9a5] (score 3, diepte 0) Sketchers, I bought from the Work specific line and they're nice. If you look they have cheaper options and I bet you could find coupons on honey (app/browser extension)
[idqww2r] (score 2, diepte 0) 2345in kids I'm a 44yrs old woman lol
[idrgh2e] (score 2, diepte 1) Yes these!!!!
[idroagb] (score 2, diepte 2) I’ve worn them for over 20 years, back before they were dad shoes.  Could only find them in sporting goods stores with straight up track shoes back then.
[idtfcmv] (score 2, diepte 3) I’m not talking about new balance dad shoes lol, I’m talking about brooks, Hokas, etc.  a good running shoe is going to be comfortable and if you need to “flex”, they run $150-200 a pair.
[idsczp0] (score 2, diepte 3) Yep. Brooks. Only downside to them is the mesh uppers tear easily if you catch the corner of a pallet or something...but still worth it if you can afford them. Your back will thank you
[idr4d2w] (score 2, diepte 0) I wear those treadsafe shoes that are like crocs but have a back. Most comfortable shoes ever
[idr4dku] (score 2, diepte 0) Vans
[idr54wb] (score 2, diepte 0) Any discount shoe from clearance with glue depending on how long I wear them for.
[idr8t34] (score 2, diepte 0) I used to only buy Asics, and they're great. But the most recent pair I bought was the Skechers arch fit and man...when it's time for a new pair of shoes, I'm buying the exact same pair again. 😩
[idraoyg] (score 2, diepte 0) I switch between Vans UltraRange and a pair of Cloud 5s by On Running. They both leave me feeling good at the end of the day.
[ids1996] (score 2, diepte 3) I use the Dr Scholl's work massaging gel ones, they do well enough and hold up for about 6 months before I have to replace them.
[ids1bzn] (score 2, diepte 4) I will look into those! Ty so much. I do so much walking I've worn out a pair of socks in a day at work.
[idrglrq] (score 2, diepte 0) Nike running shoes.
[idri1z4] (score 2, diepte 0) New balances!
[idriwr8] (score 2, diepte 0) I’m told I’m weird. For five years so far I’ve been wearing Vans with comfycush and I’ve never had any issues.
[idrjte3] (score 2, diepte 0) I wear vans or converse. The converse have a memory foam insole so they’re pretty comf. Or adidas pod s3.1 shoes. I have some adidas ultra boost but they hurt the arch on my feet. 
Goodluck
[idrt87m] (score 2, diepte 0) Work boots with a safety toe or steel toed boots/shoes. Really helps.
[idtrc0t] (score 1, diepte 3) I can’t wear them to be honest I’ve never found a pair with a god fit for me. I’m be tried quite a few times but never seem to find some I truly would be happy with. 

I’ve worn nothing but sketchers for the past 3 years now. My old job I wore crocs lol
[idrmfco] (score 1, diepte 1) This is the way
[idrpj0b] (score 1, diepte 2) that’s fair and i do believe taking care of shoes also plays a big role. but i’m definitely going to pick the $100 nikes over the shitty $60 dad shoes.
[idrpzgv] (score 1, diepte 2) but also that being said, i’m the type of 23 year old that wastes money on clothes. like $80-120 tees. i have two $350 average priced jackets. and it’s not even for show because i hardly have time to wear any of it since i work full time overnights.
[idu4qva] (score 1, diepte 3) It’s not a waste if you have the money, your bills are paid and you want to have it, no shame in that at all.
[idu57zn] (score 1, diepte 4) Yeah but that is a risk with any shoe honestly
[idrsuhq] (score 1, diepte 1) How long have they lasted?
[idse7in] (score 1, diepte 2) A pair will last me around a year. I do an average of 25000 steps a day.
[idswscf] (score 1, diepte 1) confirm. bought these 2 weeks ago and it changed my life
[idrdyhg] (score 1, diepte 1) I get protalus insoles. They are pricey, but they really help
[idskczb] (score 1, diepte 2) I’ve never heard of those, I’m going to have to look into those! It’s actually mainly at my talus where it hurts the worst. Thank you so much!
[ie0c0gd] (score 1, diepte 2) I used to pick paper towels off the bathroom floor with my shoes on and throw it away.
[idr3213] (score 1, diepte 0) Nike React Miller. I think they were about $150.
[idr33cz] (score 1, diepte 0) Any nike running shoes with insoles
[idr46dc] (score 1, diepte 0) ASICS GT 2000-9   Good socks too
[idr775e] (score 1, diepte 0) DC shoes
[idryj74] (score 1, diepte 2) I’m a stockman/cart attendant so yeah steel toe is a requirement I have given to my clumsy self.
[idrxuam] (score 1, diepte 1) Steel toes are good for maintenance, cart pushing, cap team or any other intense job.  Some folks feel they won't need steel toes.  I've found insoles work for foot pain.  Other techniques for pain are:  compression socks (used these after   they opened the Superstore 5 years ago), excellent for developing "Walmart feet"  akin to "sea legs".  Also massage soles after a shift (I favored golf balls, also a spiky firm plastic ball found in the Pet dept. works well).
[idry4us] (score 1, diepte 2) I want to get insoles but not sure what to get. I'm cap 1 so there's alot of pulling skids of freight, ladder work etc. Over 8hrs sometimes 12 with steeltoes on 😭
[idu58ee] (score 1, diepte 5) Da fuck. Dollar store socks?
[idu5j1i] (score 1, diepte 6) No haha the sports ones haha theres extra padding on the toes and heels. The heel part wears away really quickly.
[ids695l] (score 1, diepte 3) You could get custom-made ones from your chiropractor.  However, they *are* pricey (I was paying about $300 for those). Usually, I bought whatever was in footcare that I could afford that worked and would last longer than about a month.  Many folks like memory foam.  Haven't bought insoles since I left about 2 years ago.
[idu5bvp] (score 1, diepte 4) Chiropractors are quacks, as are naturopaths. Perhaps book an appointment with a podiatrist.
[idv3nep] (score 1, diepte 5) After a while, I quit buying the custom insoles because as I mentioned before, they're quite expensive also my foot pain was healed.

These days, I book ***neither*** a chiropractor nor a podiatrist.  Can't afford either since I no longer have health insurance.

Did you know there's a college dedicated to chiropractics?   It's Palmer College in Missouri.
[idrd6ub] (score 1, diepte 0) Skechers GoWalk
[idwnvca] (score 1, diepte 3) Umm yes?? That's as bad as cashiering, I'm OGP  now so at least I get to walk around 

Everyone recommending New Balance is right, you won't care about them as much as something nicer like Nikes or Jordans but they're respectable quality for the price point, my last pair were around $60 and clocked a year and a half while I was a cashier
[idvc1ie] (score 1, diepte 1) Same and my feet/back have been dying for months, which is why I came here to maybe finally make a change lmao
[idrgehn] (score 1, diepte 0) Sketchers for me
[idrgteh] (score 1, diepte 0) Sketchers but there’s so many options I’ll grab the name of my work pair now. Try a few on a do a walk in the store. Different styles have different amounts of foam inside. There’s even some with cooling technology lol but I have sweaty feet by end of shift and those were my fav. I’ll be going back to the cooling ones when I need another pair
[idrgyqn] (score 1, diepte 0) Boots with  special cushions. But I’m  cap 2 so I can kick stuff in boots.
[idrh7rw] (score 1, diepte 0) Adidas  Harden Stepback 2 Basketball Shoes good for the Parking lot just wish i had boughtin two pair cause i love how they used to look
[idssfw0] (score 1, diepte 1) If those are the shoes I’m thinking about it feels like they give your arch a nice hug. 10/10
[idrilgc] (score 1, diepte 0) Most of my DC co workers use air force 1's even the freezer guys
[idrjjej] (score 1, diepte 0) I wear new balance 990’s, but hoka’s are solid too
[idrk35q] (score 1, diepte 0) I wear composite toe boots because I drop things on my feet a ton and I wore them with super feet insets (the light blue ones) but then I got special inserts made for my feet from new balance
[idrkgtx] (score 1, diepte 0) Reebok Sublite Cushion, lightweight alloy toe shoes. After losing a toenail I'm always wearing comp toes.
(58 reacties met lagere score weggelaten)

=== THREAD 16qpfm4 ===
SUBREDDIT: r/walmart
DATUM: 2023-09-24  SCORE: 26  REACTIES: 71
TITEL: How do y’all deal with feet pain???
POST (source_id=post):
I’ve been working as a cashier officially for a month and jesus, I’m in so much pain! Originally only wore converse, my feet were sore after every shift so I grabbed some shoes with memory foam that were specifically made for walking/running…I wore them for 3 shifts before I literally couldn’t walk.  The shoes just were poorly fitted.  I’m back to converse, just bought some new insoles, and got some arch braces.

Like, I get it, I have plantar fasciitis and flat feet so I know I’m not going to be fully comfortable ever, but it just sucks that I’m in so much pain, especially when I don’t know if I’ll be happy to help, working self checkout, doing go backs, or working a register until my team lead tells me where they want me.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k1yk823] (score 28, diepte 0) Superfeet
[k1ykw6b] (score 17, diepte 0) Switch out your shoes when you go on lunch, and make sure both have good insoles. Not the cheap ones, the expensive ones that actually work. But switching out the shoes halfway through the day should go a long way
[k1z9at1] (score 11, diepte 0) Ok this may sound obvious and dumb, but tie your shoes super tight, and re-tie them when they come a little loose. I used to just slip on my sneakers and my feet would always hurt a couple hours into my shift. Then I realized they're super loose and tied them as tight as I can. Helped tremendously
[k1yle9r] (score 9, diepte 0) Floor pads. They don’t stop it but they make it barely tolerable
[k1zctl9] (score 8, diepte 0) I wear Hokas brand shoes, which are expensive, but they're worth it. I also have some arch support inserts made of hard plastic, so I'm not putting all my weight on the ball of my foot and my heels. 

It's the first time in years that my feet haven't ached at the end of every shift.
[k1z2etg] (score 7, diepte 1) >I honestly don't understand why there isn't chairs for cashiers... 

Because it lOoKs UnPrOfEsSiOnAl
[k1ykh0p] (score 6, diepte 0) Buy a pair of insoles, heavy duty or whatever they’re called. Take out the ones that came in the shoe and replace them with your new ones. You can use the ones in the shoe to cut your new ones to a better fit for your shoes. 

It will also take about a month for your body to get used to it. Anti-fatigue mats work. Every till should have one. 

Walk around your area whenever you have the chance. Redlining helps. If you have bathrooms at the front end, take a quick couple minutes to wash your hands. Cash is dirty, so are groceries. Cleaning works too. Telling a customer they can leave something in their cart and you’ll come around and scan it for them. Anything to get some steps in.
[k1yguhh] (score 5, diepte 0) I have PF and lupus and chronic Lyme too and my Hoka One One Bondi shoes help so much.
[k1yhb5q] (score 4, diepte 0) I honestly don't understand why there isn't chairs for cashiers... There really aught to be. Standing in place for several hours at a time is bad for the feet.

Just sit whenever you have your 15s and lunches. If your feet are particularly bad that day, let your lead know that you need an additional 5 minutes to your break.

The best thing I can offer for flat feet is memory foam shoes. When I found memory foam shoes, my feet started feeling so much better. Only wear them a few days out of the week, though, as they aren't meant to be worn long term.

Lotion on the feet before and after work also helps, especially if you massage your feet during so.
[k1ywzvh] (score 4, diepte 1) This helps
[k1yl80p] (score 3, diepte 0) Im an API so i dont stand all day but walk all day which has is ups and downs. I normally get around 30k steps a day 40 if im really busy. I got to 60k once but that was also a 15 hour day. 

I also wore converse for a long time and just put some doctor schuls insoles in and that worked. Also changing shoes midway through the day helps A TON. Just come back from lunch in a different pair of shoes and see.
[k20boq1] (score 3, diepte 1) Focus less on super tight and more on proper fitting. Sizes vary between brands and your sole won't rest correctly in poorly fitted shoes.
[k1ztwly] (score 2, diepte 1) I have a pair of house shoes in my locker just for my lunch
[k1ypivz] (score 2, diepte 0) Good shoes,  insoles, Tylenol.
[k1ysvio] (score 2, diepte 0) I had the same problem I purchased converse and put my Crocs work clog insole in them and no more foot pain
[k1ytvnk] (score 2, diepte 0) I adjusted after a couple months.. never get foot pain anymore. Now it's knee and lower back pain. Haha.
[k20t11l] (score 2, diepte 1 OP) Definitely easier said then done 💀 at self check, we’re not even allowed to crouch because corporate doesn’t like it and we’re in deep trouble and being watched.  And if you’re happy to help you’re just running around the entire store unlocking things with no time to sit lmao
[k24l5cy] (score 2, diepte 1) I have Planer Facitius also (thanks to concrete floors) Hoka Bondi shoes are the only thing that has saved my feet. I also add an extra padded insole as well.  Have gone through many many shoes, many many insoles - and this is the only shoe that seems to help consistently. I do have to replace about every 6 months, but I am in Deli, and put in 3-5 miles everyday on my shoes.

I still have foot issues, but at least I can walk now, and PF has stopped (google the exercises ans stretches you can do to help with this) - But I am also 59, so aging and constant walking on  concrete floors is part of the problem now I believe.
[k1zfjdn] (score 2, diepte 0) Custom orthotics.  Get a script, walmart insurance should cover part of their price. And buy real shoes like hoka one one or brooks. Don't buy shoes from Walmart lol.
[k1zn148] (score 2, diepte 0) Purchase a really good pair of shoes with arch support (any shoe that supports being on your feet for a long time. Google it) and Dr.Scholl's shoe inserts. Trust me you will not regret it. Also have a steady stash of Tylenol or Motrin for pain. Soak your feet when you get home and massage them after you dry them with foot lotion.

Source: I am OGP and I've had multiple foot surgeries including toe amputation and in pain every day.  This is how I deal with the pain on the daily
[k20gdo9] (score 2, diepte 1) It's because memory foam feels good the few minutes you try on a shoe, but once that foam compresses you basically have no support, it's too soft. And you're correct it's always in cheap poorly built shoes.
[k2360zj] (score 1, diepte 2) Actually they have stools at Aldi and it doesn’t look unprofessional.  It also makes more sense.
[k1yhdk0] (score 1, diepte 0) Converse aren't cushioned very well. Insoles do help. So does a couple months to acclimate to the job. A new pair of shoes can help if they fit properly and have good support and cushioning. Alternatively, many people love barefoot style shoes as they strengthen the foot over time. Good luck, foot pain sucks.
[k21nuv3] (score 1, diepte 1) Your all's floor pads actually help??? Ours are so worn out there's genuinely no difference until you stack like two together 🥲
[k226z4c] (score 1, diepte 2) They barely help, but I do notice a significant difference between “a lil sore” and “feels like they’re gonna f***ing fall off”
[k1yn7ov] (score 1, diepte 0) Adidas nmd's
[k1yrpwd] (score 1, diepte 0) You get used to it for sure, but it takes time. Better shoes or cushioned insoles definitely help
[k1ys3l7] (score 1, diepte 0) I spend bucks on my shoes but it is worth it. $150 and up. I also change them several times during the day which really seems to help. Finally, I am fortunate enough that I can move around my department so I only stand by the registers when ringing customers up.
[k1zbfb8] (score 1, diepte 0) I usually see reccomendations for New Ballance or Asic.  My hair dresser friend says she gets whatever new Ballance are cheapest at Kohl's, doesn't care what colors.  

Myself, I wear Sketchers Cool Luggs, which are a loafer made for walking/standing.   I don't know why, but I just don't like wearing sneakers.  

The idea of switching shoes sounds like a good one!    Time also helps!   

If it's actually plantar fasciitis, I have good results with the reccomended stretches online, whenever I start feeling plantar fasciitis, I start doing the stretches again, I don't usually do them regularly.

Best wishes
[k1zdofc] (score 1, diepte 0) I use a metal back scratcher and dig into my heels pretty hard. Then I use a menthol arthritis cream with hemp seed oil in it and plaster it all over my feet. It works wonders. I usually only have to do this once a week now.
[k1zguo9] (score 1, diepte 0) Everyone talks shit about Crocs but I’m telling you they’re a life saver. Get yourself a pair of Crocs “on the clock” shoes and they will change your life!
[k1zhq6t] (score 1, diepte 0) Might sound dumb but do stretching every day! Look up bob and brad videos on YouTube for helping plantar fasciitis. They’re super short videos and they helped me sooooo much it actually took away all my pain once I got into a stretching routine.
[k1zml5r] (score 1, diepte 0) I also have flat feet, and occasionally if I'm in a lot of pain I'll wear insoles, but generally it's just a matter of having to get used to it. That being said, cashiering imo is especially brutal since you're standing in one place so much, and when I was a cashier I'd just take opportunities between customers to stretch my legs a bit, if only to take the weight off one foot then the other for a moment. When it was really really slow I'd ask another cashier/employee near me to let me know when someone was walking up to my line and I'd just crouch down for a bit because that was a good bit more helpful with giving my feet as much of a break as I could, or if management asked for volunteers to do something that required leaving my stand, like stocking impulse purchases, I'd jump on it so I could walk a bit since that was easier.
[k1zneoh] (score 1, diepte 0) Purchase a really good pair of shoes with arch support (any shoe that supports being on your feet for a long time. Google it) and Dr.Scholl's shoe inserts. Trust me you will not regret it. Also have a steady stash of Tylenol or Motrin for pain. Soak your feet when you get home and massage them after you dry them with foot lotion.

Source: I am OGP and I've had multiple foot surgeries including toe amputation and in pain every day.  This is how I deal with the pain on the daily
[k1zrwkn] (score 1, diepte 0) Epsilon salt dr teal’s vitamin C
[k1ztq60] (score 1, diepte 0) I also have plantar fasciitis and flat feet.  I'm definitely on the chonky side.  I'm one of the cart pushers in my store.

Like you, I started with my chucks but then switched to hiking shoes.  After breaking them in, it's a world of difference.  To be fair, they are more expensive but the extra cost is worth the comfort it has given me.  Everyone is different but hopefully you will soon find the solution that works for you.
[k1zv60f] (score 1, diepte 0) I've got plantar fasciitis too, bad enough that I'd have my toes curled all day to flex my arch for some relief. I know someone said hard insoles but I tried some with a really aggressive arch support and felt like crying after the third day. Memory foam deforms after about a month but it felt a lot better than the hard ones to me.  


The thing that helped my pain the most was actually heel raises. It sounds dumb, but after trying to baby my feet (I'd get home, ice them, massage them, elevate them, etc) and nothing working, I tried heel raises when it was suggested as a way to strengthen the foot. After a few days I noticed the pain lessened. Also can't recommend compression socks enough especially if you're stationary. I stock so I'm on the move but even a day where I'm not working but have to walk or stand for a few hours I'll notice more pain if I'm not in compression socks.
[k1zx8y3] (score 1, diepte 0) I wear two pairs of socks for extra cushioning, and a good pair of sketchers.
[k1zxl2i] (score 1, diepte 0) Memory foam isn't that great.  It's just a marketing gimmick.  If some cheap sneakers that coast $25-$30 have them how good can it be?  Most $100  sneakers do no have any memory foam
[k200xdv] (score 1, diepte 0) Test of me hurst so much the feet don’t seem so bad.
A good pair of shoes helps, don’t get fooled by the ones with cushy soles as they will just be beaten flat by lunch.  Currently wearing sketcher slip-ons and they seem to be holding.
[k2038f5] (score 1, diepte 0) Inserts.
[k204tjg] (score 1, diepte 0) Compression socks
[k209ukr] (score 1, diepte 0) Thorlo work socks. They cost a lot, but well worth it.
[k20aewr] (score 1, diepte 0) I tried wearing my Vans, but I decided to wear the shoes I got from when I worked at Amazon as they’re steel toe and feel comfortable (for me).
[k20ah9i] (score 1, diepte 0) I would get your feet checked for plantar fascitis and go to a specialty shoe shop at that point. I had to do that when all the walking around just the Apparel areas became difficult with wearing $20 shoes every three to six months and getting arch specific medical wear. Like my mom, I have high arches that can easily get irritated without proper support and have to throw down $100 minimum for shoes that fit much better. My shoes, one year old Brooks shoes, are past the worn-out point for the insoles, but I have an extra set of insoles I use for my cosplay shoes to help with that and the shoes are still in one piece.
[k20d3lx] (score 1, diepte 0) Better shoes make a big difference.  Wore sketchers for years.  Had foot surgery and bought hokas.  Night and day difference.  I know they are spendy but are worth it:)
[k20e5nd] (score 1, diepte 0) Invest in a good pair if Brooks, New Balance or Fit Flop shoes. Purchase a half size bigger so you can cushion them more with an insole and socks. Ibuprofen & naproxen will help ease the pain too.
[k20f10i] (score 1, diepte 0) Memory foam is garbage. Converse basically has no support in their shoes. 

I recommend keen, you can get some work specific shoes or their hiking or walking shoes. They're expensive and ugly but they are built to last and to be comfortable. 

Socks are just as important as your shoe, get some compression or work specific socks that are reinforced and have extra padding for your foot.
[k20k38l] (score 1, diepte 0) Good fitting shoes and this part may sound odd but the dr sholes insoles that are meant for construction workers. Also every 10 days or so I’ll soak my feet in the hottest water I can stand with a cup or so of epsolm slay mixed in.
[k20ozyn] (score 1, diepte 0) Rotate at least six different pairs of shoes (never wear the same shoes two days in a row... I have five pairs of Skechers and three pairs of Athletic Works...all with mesh tops.) Also, $12.97 Dr. Scholl's Heel Pain inserts are your best friend. I change them out about every 6 or 8 months. Even if you're a woman, get the men's size inserts. They will not slide and they will correct your arch, as they did mine. I'm a picker in OGP since April 2021. Once I started doing the above, my feet stopped hurting completely and still don't. I walk 9 to 12 miles a day in OGP and I'm almost 52.
[k20vm88] (score 1, diepte 0) Many people wear Hoka
[k20vwzv] (score 1, diepte 0) Hoka
[k20wo79] (score 1, diepte 0) Where I worked some women had stools.
[k20zkzq] (score 1, diepte 0) Compression socks with decent shoes or insoles. Lots of stretching your Achilles.
[k20zzuh] (score 1, diepte 0) Yeah i used to feel like that but dropping weight helped alot,  the extra pounds even if its 5lbs adds alot of stress to the ankles
[k21a4lg] (score 1, diepte 0) I have plantar fasciitis as well and nothing hurt my feet more than walmart floors. But I found a pair of puma running shoes that were wonderful and replaced the insoles with some not terribly expensive dr. Scholls ones and it was much better.
[k21dhuf] (score 1, diepte 0) Standing in one spot for longer than 30mins kills my feet, but I finally found some shoes that work well. They were $175 and from a walking store at the mall but omg it was worth it! I put it on a credit card and almost have them paid off and my feet couldn’t be happier: honestly I may buy a second pair .
[k21o7zw] (score 1, diepte 0) Try to get some halfway decent shoes (check discount places like Ross or Burlington if you gotta) and some insoles. If you can't get both right away, get the insoles! I have a cheapie pair of shoes right now because my size was out of stock but the insoles help a great deal.
[k21vm73] (score 1, diepte 0) I like wide fit shoes I don't know if that would be any help for you
[k21xoqo] (score 1, diepte 0) I didn’t get foot pain as much as I got knee and calf pain and slathering my legs in icy hot was basically my only option
[k2275ep] (score 1, diepte 0) I like to wear compression socks to help keep your feet comfortable, those who are on their feet like nurses , doctors and athletes use them. Then get some good fitting shoes that suit you .
[k22bj3p] (score 1, diepte 0) Definitely get you some really good insoles. My feet would be killing me when I got home from work. I ended up buying some Dr. Scholl's Heavy Duty insoles off Amazon. They have done wonders for my feet.
[k22co43] (score 1, diepte 0) I went to a podiatrist. Got a shot in my foot for the plantar fascistis.  He made a mold of my feet and i got custom fit insoles. And I only buy New balance shoes rated above 600 (usually close to 800) at his recommendation.  No more cheap shoes for me.
[k22dvfp] (score 1, diepte 0) Copperfit socks
[k22izdu] (score 1, diepte 0) I wear merrells, kinda expensive at around $120 but they are super durable and comfy
[k22mbd2] (score 1, diepte 0) There are inserts specifically for plantar fasciitis

In pharmacy, there's Dr.Scholl's

In shoes, it's that generic name they stock

I have flat feet & bone spurs, I've worn both brands of insert for relief
[k22pzh0] (score 1, diepte 0) I am also a front end cashier and I recently got a pair of Hokas! Expensive but sooooo worth it, my feet don’t hardly hurt at all anymore!
[k233pgj] (score 1, diepte 0) Hokas at work , with good insoles (like others have said solid, firm insoles) and Oofos brand shoes outside of work.  They are recovery shoes and make it so you can put on shoes in the future.
[k23cjfe] (score 1, diepte 0) The hard insoles made my plantar faciitis worse. I went back to memory foam. I also wear compression socks. I wear Sketchers shoes. I had Shoes for Crews - which were designed for Healthcare professionals and kitchen workers, and they didn't make my feet feel any better than my Sketchers did. I also make sure to buy wide width shoes.
[k2545oe] (score 1, diepte 0) My feet used to hurt so bad even the next day I'd be sore walking right after I got out of bed. I wanted to cry! Get you some good brooks or acis. I also buy some insoles called protalus. It works great for me and my feet are not sore much at all. I'm a overnight team lead and walk around 20 miles or more a night. Good luck!
[k1zcf8y] (score 0, diepte 0) I would try sitting down.

=== THREAD 13gqsm4 ===
SUBREDDIT: r/bartenders
DATUM: 2023-05-13  SCORE: 184  REACTIES: 61
TITEL: Buy Insoles!
POST (source_id=post):
So I finally listened to all the people on here who reccomend getting insoles to help with foot/leg/back issues while at work. I've worn them for 2 shifts now and it's absolutely a game changer. Listen to the wise folks here faster than I did, I wish I had gotten insoles years ago when I first saw people talking about them. On God they're a game changer.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jk1akv9] (score 67, diepte 0) Insoles have gotten better than shoes and last Mitch longer! I started using Super Feet insoles on the recommendation of my podiatrist. Never buying over priced shoes again.
[jk1b2c7] (score 21, diepte 1 OP) I just got normie Dr. Schols and they are awesome I'll have to check out super feet in a couple months when these wear off after a month of 15k steps a day.
[jk1gd00] (score 15, diepte 0) Nice insoles in a pair of Brooks are *chef's kiss*
[jk24cpm] (score 13, diepte 0) Pro level: 2 pairs of shoes with insoles, rotate so the foam decompresses between shifts, and use lightweight wool running socks (don’t smell, don’t chafe when wet).
[jk1bxeu] (score 11, diepte 2) They're definitely a little pricier, but they're very durable. I've had my current at for going on 2 years.
[jk21ch8] (score 11, diepte 1 OP) Well personally I did years of construction and maintenance so I have worked a hard job. So how about you walk yourself out and quit being a bitch here?
[jk1c824] (score 10, diepte 1 OP) Correct shoes only go so far. Maybe because im a heavy (~235lb) athletic guy with large feet I find "correct" shoes to be a little cost prohibitive for work. Many places also require non-slip which narrows the choices significantly. Also a pair of $100 shoes+$12 insoles is better than $250+ shoes for how much time we spend on our feet.
[jk1ccsc] (score 7, diepte 3 OP) Oh shit ok that might really be worth looking into thank you!
[jk1ofju] (score 7, diepte 0) Anyone have opinions on "shoes for crews"? Like should I add insoles to them? They're already pretty decent shoes but just wondering if they could be improved
[jk1gf0o] (score 6, diepte 1 OP) Thats what im doing right now!
[jk1x4za] (score 5, diepte 1) Their durability is second to none. Will last years at least. I’m on my 2nd year with the same pair I’ve worn practically EVERY day and it easily has a years worth of life left. 

Comfort is the only issue…there’s a million pairs on the website so maybe it’s different than mine, but holy Christ these soles in shoesforcrew are absolute DOGSHIT.
I went with some Amazon recommendations for the soles and it’s been the perfect balance. ‘Yin Yang’ for my feet really. Soles have also lasted me almost two years and practically no difference since the first day.

Highly suggest finding the most practical and usable show first, then finding the best soles for your feet. It has been a game changer for me to find the right insoles…12 hour shift feels like nothing.
[jk24kt4] (score 4, diepte 1) Super Feet are an absolute life saver
[jk3czym] (score 4, diepte 2) Superfeet insoles are pretty much regarded as the gold standard for non-custom insoles. Expect to pay $50-60 for a pair of any brand though.

They have 4 models in the normal line I believe and then 2 models in their “pro” line. 

What I like the most about them is that they aren’t that bulky. I have some cheapie CopperFit insoles I wear in my work boots (used to be a carpenter) and I’ve had Dr. Scholls before, my main gripe other than them not being that great in general would be that they make my shoes all fit really poorly. The CopperFit ones I have make my heel pop out if I wear them with sneakers
[jk1klcx] (score 4, diepte 2) $150 before tax, currently lasting almost 2 years with barely any comfort or tread wear. Their regular shoes are life changing as well. Maybe for your next pair, they are more than worth the money!  Don't skimp on shoes, tires or mattresses.
[jk1s1pw] (score 4, diepte 2) I've worn them for a few months now and I'm still happy with them. So maybe lol
[jk2muql] (score 4, diepte 0) Went to podiatrist because of pain in back, feet and legs. Found out that my feet are not the same size, Got pro-level inserts and had to buy two pairs of work shoes to get one pair that fit. HEAVEN! Just never knew.
[jk2xtbt] (score 3, diepte 2) You should definitely look beyond Dr Schols. They might feel fine now but not sure they’ll hold up the best or even that they are that beneficial for your foot long term. Go to a proper running store or shoe store. You might be able to get your foot scanned to see how your arches are and what insoles would benefit you most. Pretty sure you’re encouraged to try your foot with the insoles as well.

Super feet are good but I also like my new balance insoles just as much and they were a little cheaper than super feet.
[jk1is3i] (score 3, diepte 0) Hoka work shoe is the best answer! No insoles needed
[jk1j44z] (score 3, diepte 0) Welcome to the club, my friend! It's great to hear that the insoles have made a huge difference in your work life. I totally feel you on wishing you had listened to the recommendations earlier - I was the same way. But hey, better late than never, right? Keep enjoying those happy, pain-free feet and keep on keepin' on!
[jk2y09p] (score 3, diepte 1) what’s that got to do with anything? why on earth would someone spend half their waking hours with uncomfortable feet when they could spend a couple quid and not?
[jk23drv] (score 3, diepte 0) Birkenstock sport insoles make every pair of shoes feel like sandals
[jk2dtgg] (score 3, diepte 0) powersteps are the way to go
[jk3d09y] (score 2, diepte 4) Super feet green! Had a ton of back issues till I listened to my coworker who had these. They’re expensive and not comfortable, but the rigidity helps support your arches for hours. Back pain was gone after a couple shifts and they lasted like 6-8 months on 5 shifts a week at 8 hours each. 

Probably could have gone longer on them but I considered them a cost of the job
[jk5hpta] (score 2, diepte 3) Which insole would you recommend? In their women's section they have three - one for everyday, one for running, and one for hiking. My Hokas are pretty comfortable to work in, but I would love to add a little more cushion and arch support!
[jk6jqq0] (score 2, diepte 4) I am in very good shape but I’m also heavy in terms of the number on the scale because I work out every day, college athlete yada yada yada. I wear the running one in most of my sneakers. This is the one I wear personally but I think it’s some type of special model for the running store near my house.

https://www.fleetfeet.com/products/superfeet-x-fleet-feet-dynamic-run-max

I don’t honestly know the difference between which sub-model of the different usages is best for you so I’d definitely go to a running store that stocks them and get checked out. You can always try different ones and see which are most comfortable.
[jk1ma61] (score 2, diepte 3 OP) Hmm maybe I should check online. I try to buy whatever I can from local shops so that might be the price difference.
[jk1nwxw] (score 2, diepte 4) Where do you live? I've purchased mine from local retailers. I have noticed a slight price increase with Hoka's popularity on the rise. Most shops price match the Hoka website, so it's good to check it out every now and again.
[jk2w9hq] (score 2, diepte 2) I work at a bar with no mats and shoes for crews are amazing for their non-slipability but the insoles wore down to nothing after just 4 months. I just put some dr scholes insoles in and they fit perfectly and so far I have no complaints.
[jk28nvw] (score 2, diepte 1 OP) I just bought them from a running shop I had to get big guy insoles
[jk3wgak] (score 2, diepte 1) Ooh I’m gna try this.
Also- compression socks work Fucking wonders, too.
[jk2ve3z] (score 2, diepte 1) Powersteps were my jam until I discovered Nazaroos. I pronate a lot and they fixed me up even better than the Powersteps did. The only drawback is the red dye comes off like nothin' else, so it looks like I've been walking through blood when I take my shoes off.
[jk416y2] (score 2, diepte 2) I just got a pair of hokas and added the powersteps to them, it's like I'm an angel floating on a cloud.....but I'll certainly try Nazaroos & see if I can float on
[jk2eewj] (score 2, diepte 0) Clarks nonslips come with insoles they are like clouds. I love my blacked out doc martins (no yellow stitching) but man those kill my feet insoles or not!
[jk39dzg] (score 2, diepte 2) This is TMI but I have absurdly wide feet. I believe that is the reason why. The docs are not too heavy IMO
[jk3a0aa] (score 2, diepte 3) Fair enough. Lol. I have very narrow, high-arch feet. They are absolutely murder on my feet, and I’m not a small person. I think they’re just too heavy for my feet. Which is kinda funny, because I used to umpire softball and my plate shoes were like 5 pounds and not nearly as painful.
[jk309ka] (score 2, diepte 0) Worked for a Michelin star restaurant last summer, and almost every chef was wearing Birkenstocks. Decided to ball out on my feet and get a pair, and dear god it was the best $150 I’ve ever spent.
[jk39s0n] (score 2, diepte 1) Who’da thunk. Birk sandals are the most comfortable sandal on the planet. It never crossed my mind that they’d make work shoes 🤷🏼‍♀️
[juwoqf1] (score 1, diepte 3) How much are they ?
[juwt0pq] (score 1, diepte 4) https://www.superfeet.com/en-us
[jk1gui8] (score 1, diepte 3 OP) Good luck on the stage! Kick some ass!
[jk23cvn] (score 1, diepte 1) Which insoles do you recommend?
[jk1jm4z] (score 1, diepte 1 OP) The only Hoka I've seen are $200+ so I'll stick with my brooks and insoles. Maybe that's just for my size/fit and location though so idk.
[jk1obb9] (score 1, diepte 5 OP) I'm in Washington and my local shop tried to sell me on them last time at like $220 so I stuck with the brooks I've worn for like 15yrs now
[jk35num] (score 1, diepte 6) You can get the slip resistant Hokas for $170 on their website. They're absolutely amazing. I love both Brooks and On Clouds as regular wear sneakers (I used to wear them to work), but both my wife and I now wear Hokas for work.
[jk3w9w1] (score 1, diepte 2) Expensive boots/shoes can be a legit life changer.  I rock blundstones, 60+ hours a week and they last for years.  Solved my knee problems
[jk1jhzr] (score 1, diepte 1 OP) Its a new era for me! So glad I did it!
[jk5fh16] (score 1, diepte 3) I've been wearing them for... 5 years or so?

Good durable shoes, but absolutely need insoles
[jk1xcr3] (score 1, diepte 0) Walk Hero inserts are my jam
[jk1zyc4] (score 1, diepte 0) A nice pair of running shoes are much better IMO. I wear Brooks Glycerin 20’s but I hear a lot of great things about Hoka, New Balance, and Sketchers.
[jk22tlc] (score 1, diepte 0) Question:  did you see a foot specialist or just buy them otc?
[jk233js] (score 1, diepte 0) Glad you posted this— I need to get some more next time I go to the store
[jk4ajq9] (score 1, diepte 1) Super super important !  This comment about rotating your shoes and the insoles, is so easy and so effective. If you are not letting your shoes rest for 24 hours between wearing them, you are inviting all sorts of other issues. And, it is important to let the insoles rest between wearings as well.
[jk27rv8] (score 1, diepte 0) Just wore a pair of memory foam ones today and it's night and day difference in comfort
[jk39akv] (score 1, diepte 1) I’ve decided it’s because Doc’s are too heavy 😬
[jk2lnow] (score 1, diepte 0) I have been debating and looking at shoes all week. I might stop on my way to work tomorrow 😹😹
[jk360mq] (score 1, diepte 0) If you’re lucky enough to have insurance go to a neuromuscular dr and get some advice or insoles specifically tailored to your needs. Is expensive, but markedly higher quality. Not for nothing, but the neuromuscular dr that I saw pinpointed my issue for me and gave me info that has helped me avoid serious back pain for nearly a decade
[jk904r2] (score 1, diepte 0) I am on the other side of this. I have bartended for over 15yrs and have worn minimalist shoes the entire time. My feet,back hips and all of that rarely hurt. At some of the bars I worked at i would remove the mats in my station because they would grip the ground and i for my meniscus sliding on a mat. 

While i was working with or without the mat other bartenders beside me had insoles or comfy shoes and they were always complaining about their back or hips or whatever. If you train your feet to be strong you don't need anything else.
[juwo8fg] (score 1, diepte 0) Hey everyone I’m not sure about the quality of the store bought brands but check out stride soles on instagram or Facebook. They make a an insole based off of the shape of your foot and they’re high quality!
[jz64as9] (score 1, diepte 0) oh yes preaching to the choir here. i would say insoles changed my life!

If i could make one more recommendation - it's the ones from a brand called [Fulton](https://walkfulton.com) (I tried them all, including custom orthotics)... these are the best!
[kfjma9f] (score 1, diepte 0) Came here to say I work a high volume bar that's also very narrow with 6 bodies moving behind it. Noticed a lot of my body movements and impact points on my feet are like a basketball player. So I bought some basketball shoes, LeBron witness 7s to be exact, and replaced the insoles with Move game day pro insoles and it was beyond a game changer. I'd already gone through 2 pairs of hokas in less than 2 years and decided to change the whole set up. If you have mats where slipping isn't a major concern, definitely consider the basketball shoes and insoles.
[kq7ihal] (score 1, diepte 0) Are VKTRY Insoles Legal: A Comprehensive Analysis 

https://guerrillapost.com/are-vktry-insoles-legal/
[lra5mg1] (score 1, diepte 0) Definitely, they help a lot.  I was looking for some decent OTC insoles, superfeet, powerstep are good. But later on I found OTC insoles hardly help that much since it is not supportive or the shape is not fitting well, then I tried to search custom insoles. Unfortunately, usually the custom insoles are way TOO expensive ($200-$300) from Doctors' even though product is 2x better than OTC.   
  
Good news is that nowadays there are custom orthotics online options like upstep and others. But if upstep is still too expensive (100-200) or their procedure of making foot impression is too tedious for you, I tried a decent product with affordable price, (60-70) called SprinSole. They allow your to scan feet via your phone (no tedious foot impression kit). I can immediately feel the support when standing on their insoles, which is just right and very smooth since it is matching well with my feet shape.
[n1kcqnp] (score 1, diepte 0) Totally agree, switching insoles changed everything for me too. I work long shifts and what really helped was FP Insoles  I used their foot scan at fpinsoles.com and got matched to the Kingfoam Orthotics. No heat molding needed, just solid arch support and serious shock absorption. Felt the difference by the end of the first shift.
[jk1onj4] (score 0, diepte 1 OP) I bought one pair of those at a place I was "required" to and threw them out after one shift and told my boss I won't sue them if I fall cause those sucked ass. Maybe they've gotten better now after 8years
[jk3fhpu] (score 0, diepte 0) I rock super flimsy Vans and make sure to get a lot of calcium.  Gotta build that bone density.  Like the monks that chop down trees with their shin.  Years of self abuse will get you there.
[jk20y13] (score -16, diepte 0) Dear god y’all sometimes sound like y’all’ve never worked a hard job in your life. Have you literally never done ANYTHING as hard as simply standing for eight hours?

