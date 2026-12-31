# Label-batch batch_0396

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
Schrijf het resultaat naar `batch_0396.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1ldef3s, 1xhb1v0, 1jpe264, 17llsft, 1n0kl6g, 1uayd5z).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ldef3s ===
SUBREDDIT: r/bartenders
DATUM: 2025-06-17  SCORE: 0  REACTIES: 31
TITEL: What’s wrong with my feet that makes converse w/ inserts the best bar shoe?
POST (source_id=post):
Guys. I have spent $$$ on many different sneakers & restaurant shoes, including the on (cloud?) brand. No matter what, I am the most comfortable in regular ol converse. Like, I work a 12 hour shift running around and somehow my feet feel totally fine. They're supposed to be shit shoes. Should I see a podiatrist? What's wrong with my feet??

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[my7nld2] (score 7, diepte 0) Similarly, I can’t make sense of why Vans Sk8-Hi’s are the most comfortable shoes I’ve ever bartended in. I’ve tried a variety of running shoes from Nike, Hoka, and Adidas but these damn skate shoes are the ones I’ve never had pain wearing for entire shifts.
[my7ngxe] (score 6, diepte 0) I find converse flat and personally need arch support. Clearly you just have zero arches.
[my7nfeu] (score 5, diepte 0) Everyone's feet are different. You found what's comfortable to you. Why do you think Converse are shit shoes?
[my8c89x] (score 3, diepte 3 OP) They’re Spenco, 20 bucks. Probably should switch them out every 6 months but I do it closer to a year. I love them and have used for years
[myacp94] (score 3, diepte 1) For me it's the vans or converse. Both of which I always thought of as shit for arches. And with the converse, I use random CVS inserts and they're comfortable. I think I never even put any in the vans and while they're not as immediately comfortable, my feet feel better after a long Saturday shift than with the cons
[my9fts5] (score 3, diepte 0) People wear chicks to lift weights because they’re very flat. Perhaps your feet prefer flat shoes and a lot of the shoes like ON and Hoka are very supportive. I wore vans most of my career and my feet are fucked after 20 years. So, just because your feet like them now doesn’t mean they’ll feel good later in life. When you’re young you can get away with so much more physically.
[my7x2gt] (score 2, diepte 1 OP) I’m realizing I think I was indoctrinated by my mother as a child when she would tell me they’re unsupportive & like cardboard
[my7x8du] (score 2, diepte 2) Yeah, there's a lot of different schools of thought on what's good or bad about a shoe.
[my7p3ri] (score 2, diepte 1) I have flat feet, and can't do Converse because of it.
[my807jg] (score 2, diepte 2) What inserts? I'm having trouble finding what works for me abs I'm thinking of getting some.
[my7zp6u] (score 2, diepte 1) I’ve heard redwing recced a few times, esp on the bluecollarwomen sub. 

Personally I’m an insoles into every set of work shoes kinda gal. 14 years tending and my knees are starting to give out to me when it’s cold out
[my99sfg] (score 2, diepte 0) I wear docs with a cavas upper so it feels the same but non slip. I almost died in a kitchen in converse so never again for me.
[my7w461] (score 1, diepte 1 OP) I always thought I had high arches, I have no idea. The inserts I use are super comfy & supportive. Who knows!
[my7rhbk] (score 1, diepte 0) Bc there is a misconception that soft=good. When in reality, soft might feel a little better on your feet, but it is worse for your body. 

I wear Redwing and Allen Edmonds boots to work and I try to convert everyone. No one believes me but I’ve been rotating these two pairs for 6 years and having a solid sole reduces a lot of body pains and saves you money in the long run. 

My coworkers ask me about my boots and I swear by them, yet they turn around and buy the softest tennis shoes they can get every six months and complain about being in pain all the time even though I’m older than all of them.
[my82tzh] (score 1, diepte 2) I use prescription insoles through my insurance. They are awesome but they also aren’t soft.
[my8fywc] (score 1, diepte 1 OP) Good to know I’m not crazy then!
[my7tija] (score 1, diepte 0) I wore converse all of the time bartending.
[my7yrvj] (score 1, diepte 0) My best bar shoes are platform converse. I have flat skinny feet. Amazon sells generic versions for $25 ish if you don’t wanna run thru brand too fast.
[my83sl1] (score 1, diepte 0) Did you only buy inserts for the converse and go with factory insoles for the rest? It might just be that you need to buy inserts for other shoes and it'll be the exact same as with converse
[my8cgws] (score 1, diepte 1 OP) Nope, I have like 10 pairs of the same inserts so each shoe has one! I truly have no idea why converse are ~the ones~
[my8csrq] (score 1, diepte 2) Crazy, im the opposite. Doesn't matter what shoe i get i need the 14$ Dr. Scholes inserts that you cut to size or it kills my feet
[my8g339] (score 1, diepte 3 OP) Bodies are weird. I feel like it’s hard to know if something feels good so it’s right…or if something feels good it means it’s wrong
[my9c45i] (score 1, diepte 0) Non slip oil and water resistant are the best way to go.
[myb3b74] (score 1, diepte 1 OP) That’s what I’m worried about, but when I’ve worn hokas & on my feet are genuinely in soooo much pain. I wore my on sneakers for 6 months before I realized they were totally making my baby bunion worse:( I prob will go see someone eventually to see what’s up. I’m 27 but have a lot of chronic health issues & I’m sober so I’m really serious about taking care of my body
[myb8ecb] (score 1, diepte 2) We can’t diagnose your foot needs but a pro can. Head to a running store and have your foot measured. They’re the folks that will tell you what to wear. Cheaper than a podiatrist unless you have good insurance. All of my friends that are older and still work in their feet in multiple different industries have already or are moving over to more supportive shoes. I have a baby bunion too and it didn’t come from my ASICS gel nimbus I’ll tell ya that.
[mybi525] (score 1, diepte 3 OP) Oh great idea, thank you so much!!!
[mybrwt5] (score 1, diepte 4) Best of luck and take care of your non-luxury bones!
[mya1r6k] (score 1, diepte 0) Yup. All the support shoes are a struggle for me in terms of balance and comfort. But give me a pair of vans or converse and I can be on my feet 12+ hours with no issues.
[myaw94s] (score 1, diepte 0) There’s a fair amount of research out there suggests that cushy, supportive shoes are bad for your feet and cause a lot of the foot problems people have. I switched to barefoot shoes years ago, and my feet, ankles, knees, hips, and back are thankful for it. Unfortunately the only thing I’ve found close to barefoot nonslip are $160 Birkenstock professionals. Nice wide toe box, zero or near zero drop, and just the classic cork footbed. Some narrow-ass chucks would KILL my feet
[myaxshr] (score 1, diepte 0) Glad they work for you but personally my feet would be weeping without my palladiums.
[mybglzi] (score 1, diepte 0) Vans and converse are old school restaurant shoes! Vans especially
[mylow9y] (score 1, diepte 0) It's what I wear. They are custom and have custom insoles but they are comfy and look great.

=== THREAD 1xhb1v0 ===
SUBREDDIT: r/Target
DATUM: 2026-10-28  SCORE: 3  REACTIES: 31
TITEL: My left foot is killing me.
POST (source_id=post):
I just started fulfillment, and on my second day, my left foot is causing me to limp with pain every step I take. The pain is located around the navicular bone, like a spot on my right side of my left foot. I don’t know what to do at this point. I can’t just keep limping all the time, and I’m worried this’ll eventually go from inconvenience to problematic. I genuinely need solutions, what shoes? How do I deal with something that starts experiencing pain the moment I walk or apply weight to it? And I need solutions that aren’t expensive. Sorry, but I just can’t afford a 150$ ACICS shoes, I something that I can actually afford without taking over a 100$ to spend. Please help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rrcgh090u03] (score 12, diepte 0) Welcome to retail. One day you’re like “man, my feet hurt today” and then it kinda just never goes away. Ever.
[19rrblns6qkmd] (score 8, diepte 0) the premium option is HOKA bondis and good insoles but those are over 100$ per pair. i got some relief with some cheap running shoes when i started FF this time last year.

stretch your calves. get a massage gun.i got one for 10dollars and it's lasted a year of daily use.
[19rrdsclu8rtv] (score 4, diepte 2) Gel insoles, but nothing so large that it makes your shoes too tight. I have to wear “wide” shoe sizes to add more comfort. 

I bought a medium sized plastic Rubbermaid tub. I fill it with hot (but still tolerable) water and add Epsom salts. Soak for like fifteen minutes most nights. Eases a lot of pains.
[19rrg7s2t1tk0] (score 3, diepte 2) massage your calves, heels, arches, achilles, wherever it's tight, all the feet muscles are connected so relieving the pressure is a systemic project.

I use Dr Scholls' "Work" inserts, you cut them to your size with scissors.
[19rrd56rdh5uq] (score 3, diepte 0) Try Dr. Scholl insert for support.
[19rs63bt2tk2p] (score 3, diepte 0) I never knew what plantar fasciitis was until I started working at Target, even though I’ve been a server on my feet in restaurants before. Maybe I’m just getting older, but until I knew what it was I was thoroughly confused as to what was happening and it did get in the way of my walking ability during work. What I did: started stretching out really well before a shift and up’d my hydration, also got a $30 electronic foot massager for afterwards, and yes, started taking my sneaker shoe choice more seriously- getting orthopedic-minded brands/shoes over fashion. At first, I found sketchers gowalk line to be my favorite and more affordable than asics, though I do like those the best of athletic shoes. Mine weren’t more than $70 though, just got last seasons style instead of newest version, and they hold up better than some others I’ve tried.
[19rsel5ijy3fk] (score 3, diepte 0) Buy the Skechers we sell. Also you’ll get used to it if you aren’t used to running around like that. Look for the cart that isn’t too heavy and the wheels are light when you pull and push it. When using a tight heavier cart you’re bracing your foot on the ground more than when you moves easily
[19rrdcb1iotet] (score 2, diepte 0) I've bought Valsole orthotic insoles on Amazon multiple times. I'm sure you can find similar made-in-china type orthotic inserts. They are amazing. You feet feel stiff and sore in the beginning, but that's because they aren't used to be held in place for 8-12 hours at a time. They 100% help me.

This works with ANY shoe, but I also buy Brooks shoes now too. The insoles they come with last a few months, usually.
[19rrds9guc4px] (score 2, diepte 1 OP) What Brooks model was it? I’m checking their website, but I’m not sure which of them is which?
[19rriitd5u8rp] (score 2, diepte 1) I use valsoles too and they are great!
[19rrdkqv9tqlg] (score 2, diepte 0) If you can't quite afford to invest in a good pair of shoes yet,  I suggest a good pair of insoles for the time being. It'll help for a quick solution. I also suggest soaking feet in an epsom salt bath. Start saving a bit here and there to eventually get a nice pair of shoes for work. This is what I did. I lucked out and found a pair of Brooks that were on discount on their site... going into the holiday season, especially,  there's all sorts of great deals online - keep an eye out! I got them for a great price, and the pain went away. I freaking love those shoes lol, definitely a life (foot?) saver
[19rreeer6upya] (score 2, diepte 0) I run and get a lot of my shoes on ebay. There are some really good sellers and you can find some nearly new Hokas for $50-75. You can always go to a shoe store or running store and try some on. If you have a fleet feet they have a fancy machine to make recommendations. Any running store can help you get fitted.
[19rrsht86tzvo] (score 2, diepte 0) FWIW, if you wear women’s shoes, I’ve found the brand Ryka to work phenomenally well for me. Better support than I’ve ever had in a shoe for what I’m willing to spend, they run $60-70.
[19rsg98caevhh] (score 2, diepte 1) I completely agree! I recently got myself a pair of sport sketchers with memory foam for $41 after my discount (normally like $45). They’re very comfortable and affordable
[19rrbprtouhno] (score 1, diepte 1 OP) Edit: I already have a massage gun luckily, I think?  
Where would you suggest to place the massage gun on the foot to help deal with the pain near the navicular bone area? Just touching that one small spot drives me nuts. I heard that Dr Scholls gel insoles should help? I have like a 9.5 size? Would a 8-14 size work?
[19rs75g3wmi1v] (score 1, diepte 3) the dr scholls work inserts are nice, i mean they’re probably the most comfortable out of all dr scholls inserts, i recommend!

(especially if you have a dog that loves to take out your shoe inserts sigh)
[19rshd16bmtb6] (score 1, diepte 2) Dr. Scholls inserts work amazing and they sell them at  Target. But if you have some money to spend, I would also highly recommend a pair of Hokas. You won’t need Dr. Scholls if you get a pair of Hokas because it’s literally like walking on a cloud
[19rrcl7o7rvts] (score 1, diepte 1 OP) So solutions? Like what do I do about that? Cause it’s not just a matter of annoying pain, it’s a matter of my performance and what it’ll do to my left foot if I keep moving around? What happens if bruising starts appearing? I just want solutions that are affordable for a low income individual😭  
Edit: plus it’s caused me to start limping today, I still can get around, but limping as a result slows me down a bit, and I don’t have time to afford going slow during a grocery batch for example.
[19rretdzfr8x1] (score 1, diepte 2) I have been getting the Revel. I have the 7 and 8.
[19rrm9fp22lsx] (score 1, diepte 0) Just rest up real good on your day off. Unless you injured it. Then you gotta report it.
[19rs9tau8ebc2] (score 1, diepte 1) Seconding Rykas. I have a wide foot and I feel like they actually design their shoes accordingly and don't just add a little extra material to make them wide width
[19rsnvo0fylls] (score 1, diepte 1) Oh fr? I got.like $55 sketchers slip ons and within 6 weeks they were flat

My new asicx lasted about 2.5 months and now my feet hurt at the end of a shift. Google suggested a stability shoe but idk
[19rso95n4sstd] (score 1, diepte 2) Same!! The Skechers we sell are the only shoes I’ll buy to wear at work. I got several pairs to rotate daily so they won’t wear out quite as quickly. They’re inexpensive and amazingly cushy!
[19rselnc4d8m8] (score 1, diepte 0) Shoes: Asics, New Balance,  or Clark's 

Socks: Copper Toe compression socks or Walgreens compression socks

Insoles: Dr.Scholls or Spenco


Look up exercises for Sprained Ankle or Tendinitis. Do them before bed each night.

Rest your ankle, elevate it and use a hot or cold compress.
[19rsen2k1nvms] (score 1, diepte 0) Klogs by Klogs have been a life saver for me. Look into shoes that nurses/Healthcare workers use. I bought a pair of Verostep shoes and they are comfy. Also, add compression socks (i wasn't a fan until I broke my ankle) and it helps with blood circulation.
[19rsentdmevhf] (score 1, diepte 0) Have you walked a lot before ? Maybe you just need to get use to it. I can’t literally where any shoes, from dr martens, Uggs, to new balances and I’ve never had an issue. Just wear shoes that are broken in .
[19rsh68kkkyqp] (score 1, diepte 0) Shoes make a huge difference. That being said you get what you pay for so get good shoes as soon as you can financially afford it.
[19rskr1vcpf4y] (score 1, diepte 0) There's a brand of insoles I started buying for all of my shoes called superfeet. They do run more expensive than what you can buy at the store, but i put them in vans and heydudes which are known flat feet shoes and worn them to work just fine. (Also have worn them casual hiking or on trips with a lot of waking involved)

Compression socks, put your feet up on breaks if you can. You can get away with cheap shoes if you can get decent insoles.
[19rsnhdoom677] (score 1, diepte 0) Get checked for Plantar fasciitis; it is not alway onyl heel pain, and It will only get worse and lead to potential permanent injury and pain if you don't treat it.
[19rsnjk78yu3m] (score 1, diepte 0) I bought GoWalk Max Cushion Skechers from the outlet. They cost about $60 and are the best walking shoes I’ve ever owned. They’re slip-ons but can be converted to regular laces. Highly recommend. I wore them all weekend walking around Boston and only felt minor aches and pains towards the very end, but I was seriously on my feet walking around 24/7 for 3 days straight, so I call that a success.
[19rspzbpc6291] (score 1, diepte 0) insoles. have you tried insoles?? I've tried every brand on the market. Ultimately, I switched from my custom orthotics to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact & add stability. a bit pricey but obviously way more affordable than custom, and really comfortable.
[19rrd52g3je1w] (score 0, diepte 0) Once a year (twice if it’s really bad) I do a 5 day foot detox with herbal detox pads. I wear Ryka (this is a brand for women) but I’ve seen lots of other brands intended for retail workers and nurses. Occasionally I wear an ankle brace for extra support. And lots of stretching my feet

=== THREAD 1jpe264 ===
SUBREDDIT: r/Target
DATUM: 2025-04-02  SCORE: 3  REACTIES: 31
TITEL: shoes...
POST (source_id=post):
as a fulfillment worker my Hoka's are no longer cutting it, i have insoles but they're still not working and i'm in a lot of pain... so i'm looking at getting new shoes, i'd love to hear some brand recommendations please!!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mkyq37u] (score 3, diepte 0) Idk if it works for anyone else - I’ve managed to get used to my Nike AirMax 90s with dr scholls 24hr energy multipurpose insoles.
[mkyv0xn] (score 3, diepte 0) I went from Hoka to Brooks. Love'em. Got the GTS 23
[mkyzudh] (score 3, diepte 0) How long have you been wearing them? Could they just be worn out?

Do you have insurance where you could see a podiatrist for recommendations? That’s what I’m looking into rn.
[ml2on7w] (score 3, diepte 1 OP) i took this advice and you're right, my shoes have been too big and i had to downsize which is a HUGE factor into this, i found the perfect brooks!
[mkyq643] (score 2, diepte 1 OP) thank you!!! ill check them out!
[mkyzz67] (score 2, diepte 1 OP) im thinking worn out!! i've had them for almost 6 months and wore them every day- i work a ton of hours. i'm thinking of asking about a podiatrist!!
[ml3jnuh] (score 2, diepte 2) Definitely time for a new pair if you’re full time doing fulfillment. Of course, hoka may not be the shoe for you as well.
I’m die hard brooks. There are others I like too that are quite comfy, but when it comes to constantly walking and climbing the support brooks glycerin gives me is a must.
The 22s actually I don’t care a lot for as I find them too cushioned. The 21s are spot on.
[mkzuguy] (score 2, diepte 0) I saw you saying you’re thinking of a podiatrist, 100% do it. My podiatrist is the best thing that’s happened to me. Got custom inserts molded to my feet, made for my exact problems. She’s also the one who first diagnosed my arthritis, but that’s besides the point. Without a doubt, go to a podiatrist!
[ml0mtgo] (score 2, diepte 0) Good QUALITY  running shoes last 400-500 miles.
If you are walking 8 miles a day doing fulfillment you'll get about 3 months out of them if you work 5 days a week.
So you would be dropping $150 or so every 3-4 months on good shoes.
Yeah that sucks but you won't be limping around at 50 with knee's and foot pain...
[ml3wgh5] (score 2, diepte 0) I wore my hokas for a year and they were the best now I use sketchers go flex with dr. Scholl’s walk longer insoles and I am just as happy walking around for 6+ hours. Hokas are nice but expensive.
[mkyqc3g] (score 1, diepte 2) Of course! Not an expert, but hope it helps !!
[mkyqpuv] (score 1, diepte 0) I use Merrell Nova with insoles. Switching to hiking boots really helped my foot pain.
[ml0yfej] (score 1, diepte 1) I’ve heard good things about Brooks GTS too!
[ml3k33t] (score 1, diepte 3 OP) thank you! i just got fitted for the brooks ghost max with insoles so i'm hoping those will help- i'll probably get a second pair to go back and forth on since i do 30 hours of fulfillment a week mainly in OPUs😅
[ml3uyh5] (score 1, diepte 4) I’ve owned a couple pairs in my time. I’ve tried the ghost max and they just don’t compare to the glycerin. I so wanted to love em sadly.
Hoping they are amazing for you! The front rock to the shoe might do you well. Glycerin has it as well but on a much smaller scale. I personally felt more comfortable with the stability of the glycerin as well.
Keep us updated on how they compare to the hokas after the first few shifts.
[ml3vjtu] (score 1, diepte 5) Also another tid bit, maybe since you’re getting a second pair do one max and one glycerin so you will know going forward. It’s also best if you can to have at least a couple pair of shoes to rotate. Wearing the same pair of shoes day in and out are not good for your feet and overall wellness. 
I think you may definitely get some relief. Good luck!
[ml4pcqb] (score 1, diepte 6 OP) thats smart!! im definitely going to look at glycerin too! thank you!!!
[ml46unt] (score 1, diepte 1) My podiatrist told me that Target's insurance only covers anything insole related if you're diabetic. He joking told me to "get a little more hefty and come back, maybe they'll do the trick" 🙃
[mkz51j4] (score 1, diepte 0) ON shoes, insoles, and compression socks is what I'm rockin.

I drink a ton of water too. Important to snack throughout the shift when you can. Protein bar, banana, stuff to keep you going.
[mkzbse3] (score 1, diepte 0) I've gone about 3 years on cheap, lightweight shoes from Walmart.  They only cost $20-25 and have tended to last at least 9 months or so.
[ml0s1to] (score 1, diepte 0) Get a pair of on clouds
[ml0ynnp] (score 1, diepte 0) I recommend Brooks, but I also more specifically recommend you go to a store which specializes in walking/hiking/running shoes, and you have a professional size your feet. If your feet are *really* killing you that much wearing a pair of shoes *that* well-regarded, *with* insoles... I know it sounds goofy, but hear me out: you might not know your correct shoe size. I had this humbling realization that I'd been wearing the wrong-sized shoes for YEARS when I went to a running shoe store for the first time, and I had my feet measured for the first time since I was a teenager. They recommended an 8 1/2 when I'd been wearing a 7 1/2 for years. I felt so goofy, but my feet are very grateful for the correction. They also said that this happens *all* the time, and that most people don't realize how their sneakers are supposed to fit them. I know, it sounds silly, but your feet will thank you.
[ml2q89k] (score 1, diepte 2) I'm so happy for you! Yeah, I felt a little silly when I realized it, but I guess a lot of people are a little silly because a lot of people don't know their own shoe size. 🙃
[ml1aap0] (score 1, diepte 0) I say this every time someone asks. I have tried every brand name shoe out there….hoka, Nike, sketchers, on cloud….none of them work. What does work for me is an off brand from Amazon called HKR. I wear these constantly. I have worked 12 hour drive up shifts at target with zero pain. They are the most amazing shoe ever
[ml2rpl1] (score 1, diepte 1) My theory is that this is connected to the observation in my previous comment; that experts at shoe stores say most people don't know their correct shoe size. Sizing for cheap, imported, online clothing tends to be very iffy, which is something people usually complain about. So perhaps the shoes you found on Amazon are just a slightly different size than they're reported to be - slightly bigger or smaller than your usual go-to shoe size that you ordered - and *that's* actually why you find them more comfortable?
[ml2spws] (score 1, diepte 2) Could be. I ordered them a half size bigger than I usually wear but whatever it is it is the only shoe that I can work in comfortably. They are a dream to work in
[ml25595] (score 1, diepte 0) I wore my Hokas out working in fulfillment. I switched to Saucony triumph, they have a ton of cushion and I got custom insoles because I have high arches. Definitely go with something with lots of cushion!
[ml2duqr] (score 1, diepte 0) I like brooks but make sure you get the right model for your foot or else they'll hurt!
[ml2sh8i] (score 1, diepte 1) I'm curious since I bought the first pair of Brooks I tried on if you could elaborate on this.
[ml2vngp] (score 1, diepte 2) Like each model has different support. I used to be a brooks rep so I know a lot about them (or did). The Adrelaline model has a lot of pronation support (inside of foot) for those who need. The Ghosts are neutral so they have standard arch support. The Adrenaline GTS have the most arch support. They'll feel good but if you buy one's with too much support you'll feel it after a few hours. 

There's more models but that's just the basic 3 I typically sold
[ml42eqj] (score 1, diepte 0) Asics Gel Nimbus 26!! I work fulfillment full time and these saved my feet
[mlj8ogi] (score 1, diepte 0) Brooks trace 2, 3 or 4. I wear these all day 10 hour shifts no pain. Also have another pair to wear leisurely
[mkynz20] (score 0, diepte 0) Be aware that MyTime is unavailable for those who are on LOA for any reason. It is also common for MyTime to be temporarily unavailable on Thursday nights.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Target) if you have any questions or concerns.*

=== THREAD 17llsft ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-11-01  SCORE: 10  REACTIES: 31
TITEL: Newbie in Amazon , extreme feet / bones pain
POST (source_id=post):
Hi , this is my second week working at Amazon ,   its my first job  and i feel like quiting . I work 3 days a week ,  Standing for 10 hours makes my feet and bones hurt so bad i can barely walk   idk if i need more time to adjust to standing for long periods of times  but its really bad .  The job itself is very easy  im from Europe  i get just paid around 6,50 euros a hour  wich in my country is pretty good  considering other Places pay less .    Any tips for the feet pain will help  thank you

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k7f23w6] (score 9, diepte 0) Foot massager
[k7f90qb] (score 9, diepte 0) Use anti-blister balm. Soak your feet in Epsom salt every work night when you get home. Insoles are 20 bucks. Get new ones monthly. Compression socks with no lining over the toes. Go to your vehicle at lunch and take your shoes off. Then change I to a different pair of safety shoes. Stretch, hydrate and take a multivitamin. Taking your shoes off at lunch is key.
[k7f4sqr] (score 5, diepte 0) Good shoes. Do you guys also have to wear safety shoes?

Buy some new insoles. 

Roll your foot on a tennis ball at night when you get home. 

Epsom salt soaks
[k7f8mru] (score 5, diepte 0) As someone who ended up with planters fasciitis when I started.

Get some Epson salt to soak after work every day and get a foot messager.
During work stretch your calves every hour for 20 seconds for each leg.
Get insoles and comfortable safety shoes. They do let you send them back if they're not comfortable. Take advantage of that.
Drink water and stay hydrated.

If it still hurts after a month, go to a doctor and tell them what's going on. I had to get custom insoles, took 2 rounds of steroids, and eventually getting shots in both my feet. I was crying every day at my station from pain. After all that, I'm good now. I was doing so well that I ended up doing amnesty and walking and doing so much more.


Good luck though.
[k7f5njx] (score 3, diepte 0) It took me probably 2 weeks to adjust & I work 12 hour shifts lol but you should get use to it
[k7fiiu7] (score 3, diepte 1) Maybe try upping a half size or consider wide shoes
[k7gm8bm] (score 3, diepte 1) shoes usually come with insoles already in them. make sure u remove those ones before putting in the ones u bought! i made this mistake lol
[k7hfo1h] (score 3, diepte 1) If you're doing lots of stretches and drinking water you shouldn't be feeling that much pain after a month. Also depends on prior fitness level. Some people also tend to put all their weight in the heels of their feet which causes sore feet. Posture is everything
[k7f2fju] (score 2, diepte 1 OP) Good call !  but i meant  like how to have less pain when im working . Generally when i come home  the pain goes away after like 2 hours  but the whole time im  limping  lol
[k7hf9ao] (score 2, diepte 2) Tylenol ibuprofen combo, soaking your feet, and double socking are all helpful too.
[k7feau9] (score 2, diepte 0) Insoles… insoles aaaaaaand once again, insoles. Find them asap.
[k7fg8ut] (score 2, diepte 0 OP) EDIT- Thank guys for all the tips ,  im gonna buy insoles next week ,  but i gotta say i never wore them because my feet always felt tight in shoes with them .  But im gonna give them another try !
[k7gwt5y] (score 2, diepte 1) you can take out the original insoles from the shoe if theyre too tight! i left mine in and added the dr scholls over top for double the insole/padding, because my shoes had a bit of room anyway and werent too tight. if they were too tight i would remove the shoes original insole and replace with the dr scholl:) and wear thinner socks because that makes a difference too
[k7fjddn] (score 2, diepte 0) Get insoles, I got the Dr scholls work gel massage insoles and they're great. When I started my shoes felt heavy towards the end of the day and my feet hurt but I'm more used to it now. 

I have bone pain in my hands and that's just from all the gripping and pulling heavy bags. Wrist support braces help I hear.
[k7g019d] (score 2, diepte 0) It does get better. When I first started my feet hurt so bad I almost quit. Now, I don’t even notice them anymore. 

The things that helped me were

1) Get a pair of insoles to add to your shoes. At least in the US, if you have any of your credit for safety shoes left, you can use it for insoles. But, even a cheap pair will help

2) If you can afford to, get a second pair of shoes and switch them out at lunch. 

3) Soak your feet when you get home, as other people have suggested.

4) Get a pair of compression socks and wear them to bed. Or if you can do that, prop feet up on a pillow while you’re sleeping so they are higher than you chest (this will help with swelling) 

Good luck!
[k7hgwwb] (score 2, diepte 1) I like inducting, but OMG, my back ends up hurting. Come to find out, my hip was out of alignment, so now I go the chiropractor about once a week to get adjusted. My neck, too.
[k7k9uxb] (score 2, diepte 1 OP) Working on C Ret   Rn
[k7h6ns0] (score 2, diepte 0) RME here. Quality insoles are worth every penny. Spend the money, you won't regret it.
[k7hclyg] (score 2, diepte 0) A lot of people here say the pain gets better over time, I guess it did in their case. In my case, I’ve been here over a month and I’m still in extreme amounts of pain/discomfort by the end of my shift. I do get through it, but it doesn’t seem like the pain is going away lol. I have the anti fatigue timberlands.
[k7hggku] (score 2, diepte 0) Your body and feet will adjust, but it is very important to stay hydrated and get plenty of rest. Make sure you have Tylenol, Aleve, or Ibuprofen with you at work. I prefer Tylenol Arthritis because it comes in 500MG to 650MG capsules. When I feel the pain coming on, I take one. I don't wait until I am in 100% throbbing pain.

Get you some, Dr. Scholl's shoe inserts. I get the heavy-duty kind.

Stretch. Stretch. Stretch. Stretch.

I know I look goofy doing my stretches at work (No one cares, I'm just saying), but stretching is very important. 

When you get home, take a hot Epson salt bath.

Elevate your legs for about 10-15 minutes against the wall to allow the circulation to flow.

If you get any muscle spasms at any time, eat some mustard and wash it down with water. Those spasms will be gone in seconds!

If you have access to chiropractic care, take advantage of it. Your hip will likely come out of alignment, and it is painful.

Always get at least 8+ hours of sleep after working. Your body needs to recover. 

If you have a significant other ask for a foot massage, you will need it.

Shit, I told my wife Amazon is in peak season, and so is she! Her peak season is to make sure I am in top shape to work these long hours, and my feet will need to be massaged, not every day, but there will be a need. We a team right?

Hang in there! Your body will adjust 💪
[k7k9msr] (score 2, diepte 1 OP) Got home from work now ... its so bad lol  could barely go to the kitchen  to eat , feels like im walking on stones   + my knees hurt   gonna take ibuprofen next time :D
[k7ezn5l] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[k7hgo6f] (score 1, diepte 3) Thanks for the tip about wearing two pairs of socks. I am going to start doing that now 🫡
[k7ilsyu] (score 1, diepte 1) Which safety shoes do you have??
[k7gwe8t] (score 1, diepte 0) get some dr. scholls shoe inserts . they make some for "work day" or something like that .they have so many different kinds but the working kind did help my whole body . not 100% but they absolutely take the edge off of my back and foot pain. 

im not sure what department you currently work in, but if youre able to transfer to outbound ship dock (assuming youre at a fulfilment center like me) than youll be constantly moving around . walking etc... which can still make your body sore at the end of the day, lol ...but for me its honestly more painful to stand in one spot all night than to walk all night.  when i get sent to flat inducting on the dock, or upstairs to packing, its standing in one spot and my back gets so tight and neck, i can hardly stand it
[k7kluty] (score 1, diepte 2) same I like it ,but my body doesn't lol. I used to see a chiropractor before I started this job, been meaning to start again but always so tired from work it's hard to find time. to go
[k7ns8zg] (score 1, diepte 3) You ain't lying ... I am too tired to do 💩
[k7imdmh] (score 1, diepte 2) True i also find that if you walk more you get less pain after working 2 different positions, and that only works if you have light safety shoes that fit perfectly.
[k7hdxj6] (score 1, diepte 0) Put the cash into good shoes and insoles. Get nice thick ones that will last, and make sure they fit the shape of your foot (specifically the arch, as that's what causes 90% of your foot pain). I can't recommend the RME way which is grow very very thick calluses. That takes too long
[k7imbsw] (score 1, diepte 0) The composite shoes are terrible at supporting your feet. You are never really gonna get rid of the pain until you switch to steel toe boots. Ya'll keep coming up with different ways to treat the symptoms. It won't solve the issue. After i switched I never have pain and can walk 10+ miles, no issues. It is not cheap but why suffer every shift

=== THREAD 1n0kl6g ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-08-26  SCORE: 1  REACTIES: 31
TITEL: Feet pain 😫
POST (source_id=post):
What do you do to alleviate feet pain? I've been doing this awhile, but my feet still hurt after every shift, some days worse than others. Maybe it's my insoles or something? But right now it feels like back on my first path day and they hurt so bad I can't sleep. If I start taking ibuprofen like half way, will that help? What insoles do you use? Anything else you recommend?
Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nar9m6w] (score 9, diepte 0) BioFreeze on the bottom of your feet before you put your socks and shoes on. I do this prior to every shift.
[nar7xcj] (score 4, diepte 0) Someone posted on here before recommending ice pack socks, elevating feet above your heart, and wear them for 10-30 minutes. This helps with inflammation and some pain.


I actually got them and tried it out. I woke up the next morning with no pain.
[nasemt0] (score 4, diepte 0) **Compression Socks** I cannot express enough how much compression socks have helped my feet and my calves. I was originally instructed to wear them because of developing varicose veins, however they have also helped with a lot of foot pain I was having. They increase blood flow and help reduce swelling. I highly recommend them but make sure to consult your doctor if you have certain medical conditions that they would not be good for, ex: heart conditions and nerve conditions.

**Re-tie Your Shoes** This is another thing that can help. Make sure your shoes are properly fitted to your feet. As the night goes on the laces loosen up which can give your feet a lot more room to wiggle around and give them bad posture. I re-tie my shoes at each break. Don't do them too tight but make sure they're snug.

**Shoe Strercher** I would recommend this if you have wide feet or find that the composite toe digs into your toes. Stretch the shoes for 24-48hrs. The safety shoes offered on Zappos are kinda ass and sometimes they're not made great. I do really like the Nautilus brand but it seems like they now have very reduced availability. I have tried 2 different Reebok styles and both were garbage and a waste of time. My partner like the AirWalk brand and says they are comfortable.

Elevate your feet at home, ice your feet to reduce swelling, get good insoles for your shoes. If you're experiencing severe pain to the point that ibuprofen or acetaminophen cannot help reduce it I would recommend seeing a doctor or specialist because there may be other factors causing you such pain.
[nar5x02] (score 3, diepte 0) find out your arch type and buy insoles based on that.
[nar7lz4] (score 3, diepte 0) I get the runners dr scholls insoles. Made a big difference.
[nar8ip3] (score 3, diepte 1 OP) Ice pack socks sound so amazing rn! I'll look into them. Thank you so much.
[naswreo] (score 3, diepte 1) Interesting idea I’ll have to try this
[naraab3] (score 3, diepte 0) After many years of ICQA, PS, Amnesty, Facilities... believe it or not, tennis balls.  Cold pop cans.  Place them underneath your feet and slowly rock your feet back and forth.  Also proper stretching your legs and feet.

At least that always seemed to help me.  Hope it helps.
[nasne1l] (score 3, diepte 0) For me, I live have a disease that deteriorates the cartilage in my whole body so my feet are really wrecked already. Pain is a constant for me. It took me forever to find a fit of shoes that works. I’ve tried many the brands because of my feet, and none of them worked for me until I got to the Nautilus brand, but they obsolete those so now I had to find some new shoes this year and now wearing Keens.

My combination is a pair of men’s keens the Vista energy in their EE wide fit. If you feel your toes are crowded in your shoes you may need a wider fit. Normal men’s widths are women’s wide. For me it’s 1.5 times smaller sizing from the women’s shoes to the men’s extra wide. I also have a pair of the PROTALUS shoe insoles and they are great. I’ve tried others as well but I like these ones best with my keens.

As far as before, and after work foot care sometimes before I go to work, I’ll use a foot massager, I have a snailax brand foot massager that does kneading, air compression, vibration and heat. I set all on all on high that tends to work out the pain in your feet especially in the heals. After I come back from work I’ll use it like two times in a row cause it’ll stop after 15 minutes and then turn off.

I also use Epsom salt soaks because it helps to relax the muscles as well as I take electrolytes that include magnesium, potassium, and sodium and drink lots of water. Helps with muscle cramps in my feet and I do a lot of stretching.

Dr. Schols also sells a spray that’s got lidocaine in it that helps to numb your feet. If you really have that much pain when you come home that you can’t tolerate it or as others have said you can ice your feet. 

You just have to find the right combination of what works for you but take everything everyone else has said and figure out what works for you and what doesn’t and you’ll find the sweet spot.

I’m not gonna lie, you’re still gonna have foot pain while you’re at work I make it almost to the end of my shift and my feet are already hurting. Then it’s just the maintenance care afterwards.
[nar5s0g] (score 2, diepte 0) I got the rebook flex shoes, with the insoles that they give you for free . The most comfortable ones I've had yet. I've been at amazon three years.  They seem to be the best ones for me.  But yeah my feet still hurt at times.  Hope this helps a little
[narmly8] (score 2, diepte 1) Gonna try these thanks
[narj97u] (score 2, diepte 2) You're welcome! Just make sure you don't have any circulation issues, diabetes, neuropathy, etc before using them. They can get COLD, so definitely don't try to stick it out if they get intolerable. 


I hope they help!
[nargw97] (score 2, diepte 0) I’ve been pregnant and also pregnant now at Amazon and my feet get so swollen and in a lot of pain , I use the lacrosse massage balls! I use them during breaks , after my shift, just whenever my feet hurt or is super swollen they have literally saved my upt lol I also just recently started using gel insoles it’s only been a week but I’m liking them a lot so far
[nar4yas] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[nasoiwr] (score 1, diepte 2) Anytime my friend
[nar61fc] (score 1, diepte 0) Im not sure if would help but try a thicker height increase insole. They only other suggestion I can think of is to lose some weight
[nar8dy4] (score 1, diepte 1 OP) I've actually lost over 60lbs since I started working at Amazon and am considered underweight now. But I'll look into the insoles. Thank you.
[nar9laa] (score 1, diepte 0) I can't say enough good things about timberland anti fatigue insoles.  I believe they're in most if not all of their safety shoes.  I have even purchased them out of my own pocket because they work that well for me. Also try doubling your socks, that has helped break in new shoes.
[nara1pn] (score 1, diepte 0) I was like that for the first few months, I spent a lot of money in different shoes, orthopedic shoes helped but they're not the safety approved shoes, if you need orthopedic shoes you will need an accommodation. But those shoes were so expensive (over $300) and lasted only for 3 months so I went back to the amazon safety shoes, the pain came back and then my feet just got used to it. Before the pain was like 95%-80% and now it is just like 20% I can at least walk, before I could hardly walk to the bus stop...so either try different shoes (then again most of new shoes will hurt in the beginning) or go to a doctor for orthopedic shoes and get an accommodation or just resist the pain until it doesn't hurt anymore (like I did) and your amazon shoes are completely broken in and then you can buy insoles and feel better (like I do now).
[narc95r] (score 1, diepte 1) dolomite by orthofeet are orthopedic safety shoes.   they are on the heavy side though
[narccsz] (score 1, diepte 0) New balance no special insoles.
10 hour shifts are a breeze with no foot pain.
[narr2zd] (score 1, diepte 1) Which ones
[narvbro] (score 1, diepte 2) https://a.co/d/7g19WF6
[narkb3q] (score 1, diepte 0) take a hot shower, then get better shoes/insoles
[narvt9u] (score 1, diepte 0) I’m not sure how Amazon insurance is outside of Canada. But if they have it with your insurance plan, you could look at getting custom insoles for your work shoes to help and have insurance cover most of the cost
[nas3lhs] (score 1, diepte 0) Go to your foot doc and make sure it's nothing within the structure of your feet.  I had foot problems and always assumed it was the shoes which coincidentally didn't start until we had to wear safety shoes.
[nask7tu] (score 1, diepte 1) This
[naszucx] (score 1, diepte 0) i'm in AFE and just bought a small wooden foot roller off amzn for 8 bucks. imma pull that out on thursday and hope i dont burn through the rest of my UPT. :)
[nauim3s] (score 1, diepte 0) Compression socks! And Dr. Scholls insoles.
[navmd3x] (score 1, diepte 0) Zentoes metatarsal gel footpads saved my feet and I actually dont need them all the time anymore. https://a.co/d/4huxfko
[nawjuya] (score 1, diepte 0) knee length compression socks and a soak in an ice bath after every shift if possible.

they make toeless styles if they squeeze your toes too much and the ice bath should bring tears of relief to your eyes lol  elevation while you sleep might help too.
[naynplz] (score 1, diepte 0) Ankle support and dont use to soft of cushioning insoles it will make your feet weaker over time. Use firm ones with support. You will always be in pain. You can make it worse later on by doing temp fixes that feel good at the time but  your feet will not build padding right.
[nb4trwt] (score 1, diepte 0) Strengthen and mobility are the best for long term foot health! This guide written by a Pod helped me immensely. Also talks about footwear and other treatments [https://www.etsy.com/ca/listing/4347522633/plantar-fasciitis-tracker-and-journal](https://www.etsy.com/ca/listing/4347522633/plantar-fasciitis-tracker-and-journal)
[nbcvaua] (score 1, diepte 0) Have you thought about insoles? your pain could definitely be related to unstable ankles/overpronation. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and knee pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[ndlsfyg] (score 1, diepte 0) Ugh, I feel you, long shifts really kill my feet too. Good insoles or orthotics help a lot, and rolling your feet on a tennis ball or frozen bottle after work works wonders. Compression socks and putting your feet up whenever possible also make a difference. You can check brands like betterhood or Dr. Ortho for insoles. Ibuprofen helps for a bit, but it’s not a permanent fix. If it keeps acting up, seeing a podiatrist is definitely worth it.

=== THREAD 1uayd5z ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-06-20  SCORE: 4  REACTIES: 31
TITEL: Help with sore aching feet?
POST (source_id=post):
I am coming up on my one month and I’m a Picker and I average 30-35,000 steps per day and am wondering the best way to help with foot pain and aches? I’ve soaked in epsom salt, smoked weed, Tylenol lol there’s gotta be something that helps better because it makes it hard to sleep

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[osruu0h] (score 9, diepte 0) 1. Compression socks.   
They will make a world of difference. Also help with blood flow. 

2. Gel inserts.   
Try and buy several different types at alternate during your shift. Some of the foot pain is the shoe hitting the name spot again and again or how you step; alternating the insoles will change up the pressure points. The more you change within a given day the less pain you’ll have.
[osrzi1b] (score 6, diepte 2) Because your feet swell throughout the day.
[osrvnkd] (score 5, diepte 0) Make sure your safety shoes are a half size bigger than your street shoes.
[osrusqf] (score 4, diepte 0) good shoes. insoles. you’ll get used to it here in a week or two. took about 40-45 days for my feet to stop being sore
[osryexi] (score 3, diepte 2) https://a.co/d/07XE2gg9

See if others have a better recommendation, I love these and haven’t researched any other brand. Also there may be a prime day deal so get ready to pick up what you need then.
[osry3z7] (score 3, diepte 0) What helps me with pain after work is rolling my foot on a frozen bottled water when I get home. Feels good and relieves pain. Find a good pair of shoes. I found one from amazon. Brand is spiez. It’s more comfy than new balance and carhartt that I have.
[ost0q78] (score 3, diepte 0) In about a year or two you won't even notice your feet anymore
[oss00dp] (score 2, diepte 3) You gave the most baseline info for feet health that I’m sure they have heard 100x a change of socks halfway through the shift to reduce friction from your feet being sweaty or making sure you wash them well afterwards also helps. Sheesh
[osrwwzv] (score 2, diepte 0) Foot pain will come and go in my experience.  The inserts they give with zappos are ok for 6 or so months but be prepared to get some better ones before too long. Epson salt foot baths may help, try to sleep with your feet slightly elevated if you can.
[osryyha] (score 2, diepte 0) The break in of the shoes suck. I suggest make sure you have GREAT FITTED SHOES FIRST AND FOREMOST. Afterwards, I suggest compression socks, they are usually tight and hard to put on but work so good . Dynamic stretches before work and static stretches after. If it’s sore, get a roller at home or a frozen water bottle or a massage chair at the gym so you can smoothe the pain out. Trust, this will work.
[oss3b9o] (score 2, diepte 0) Good shoes. My fc isn’t militant about safety shoes so I have comfy cushioned nursing shoes (Hokas) and they’ve been amazing. Also give yourself a foot rub when you get home, really working the fascia and tendons. Makes a huge difference.
[ossxu5w] (score 2, diepte 0) Hey I started as an AFM at one of the largest FCs there is and did that for 2 years. I consistently walked 12 - 15 miles every day and worked a lot of OT so around 50 hours each week. My trick was getting hightop safety shoes 1 half size up from my regular shoes. You HAVE to break them in first though so its going to be painful to wear them no matter what you do for about a week - 2 weeks until they break in a bit. The high tops dont lose foam around the ankles like the low top shoes do so they dont end up scraping against your heel. The extra size up is due to foot swelling and also youll rub the inside of your big toe a lot when your breaking them is which sucks but there was no way around this for me. Once they are broken in just wear them to death.
[ost6kwb] (score 2, diepte 0) First couple of months are hard but try one of those foot rollers forsure and rest importantly. I also got my shoes a whole size bigger wide
[osrth6w] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[osrv72l] (score 1, diepte 1 OP) True that thank you! I had ordered the Reebok ones but they’re not that comfortable in June the shoe credit reset and I ordered some New Balance which are much better and I ordered the Protalus inserts that they allow us to order, are there ones that are better?
[oss0ycu] (score 1, diepte 2) Keen are the best shoes imo. new balance a close second. get custom fitted insoles though the protalus ones aren’t great i have them in my spare pair and they didn’t do much for me tbh
[osrw4qm] (score 1, diepte 1) Week or two or 45 days? 😂 pick one
[osruxjz] (score 1, diepte 1 OP) Thanks for the tips!!
[osrw9v1] (score 1, diepte 1 OP) Any brand recommendations on compression socks?
[osrxiw0] (score 1, diepte 2) I wear a set I bought on Amazon. I threw the packaging away but will look on my account and post. Compression socks are literally a life saver for long shifts on your feet.
[osrz7ij] (score 1, diepte 1) Why? I got a size 11.5, was hurting, got a 11, was hurting as well, and I just got a 10.5 (my actual size) hopefully it helps bc foot pain just started outta no wear before prime smh 🤦‍♂️
[oss0bl0] (score 1, diepte 0) Insoles and biofreeze.
[oss92bv] (score 1, diepte 0) Got to get something that will allow you to roll them out. Does wonders for my feet
[ossh5mz] (score 1, diepte 0) I have tried everything stated in here and I already made peace with the fact that my feet will always hurt. The problem for me is the shoes, the shoes provided by zappos are not good for me and I have tried so many...right now my feet are hurting lol and I work in amazon since 2023
[osstciy] (score 1, diepte 1) I’ve been here part time as flex for 4 years. I’ve tried everything imaginable too, but my feet ALWAYS start hurting around the 4.5 hour mark. I can even work 5 days in a row and my feet will be fine each day until the end of every shift.
[ossho5w] (score 1, diepte 0) Iramy ankle compression socks bought on Amazon.  I read this in another post.  They are medium thick so not hot but protect toes and edges of feet as they shift around in shoe. Shoes half size up and wide...very important Pick the light weight ones.   Ibuprofen not Tylenol.   When picking limit your movement.  Just.do side slides to side of pod you are picking and to last two far totes you put items in.  Make sure totes are full B4 pushing them down (75 percent or nothing else fits...dont rearrange items).   Soak in Epsom daily.  Use coconut oil to keep them soft daily.   Use the Amazon free insoles (remove insoles your shoes come with first).  Take off your shoes during breaks.
[ossoc0q] (score 1, diepte 0) All the shoes you can get with the shoe credit just suck. I tried everything people are mentioning and nothing really helped. 

Try Furuian on Amazon, the shoes cost around 30 bucks. Went from daily foot pain for years to none whatsoever. It's all I will wear atp
[osstip1] (score 1, diepte 0) Compression socks, weekly pedis and/or reflexology appointments, gentle exercises for your feet throughout your shift, before and after your shift and on days off, roll frozen water bottles with the bottom of your foot, arnica and peppermint foot cream and keep your feet elevated after work. Get yourself a good pair of sports recovery slides to wear outside of work.
[ossy1wq] (score 1, diepte 1) I also wear compression socks
[osupmuq] (score 1, diepte 0) If you learn anything from the comments its there is no true way. Just find a way that works for you, although you'll never really prevent it only learn to deal with it.
[osv7l0f] (score 1, diepte 0) Depends what's hurting. I used the Melt Method for feet when i first started for whole foot pain. Look it up, it really works. Its where you press on a small ball with your weight and move it around, it feels so good, like heaven and relieves the pain. They are small hard balls, find something similar  and try it. Sometimes my toes hurt but that happens if I wear the wrong socks, ones with too much padding in the toes. You definitely need good socks, your feet need to breathe.
[osryg4w] (score 0, diepte 2) you must not be able to read huh? OP said it’s been a MONTH already FOR THEM. Mine stopped after 45 days or so, which is why it would probably be A WEEK OR TWO MORE FOR THEM. sheesh get lost hater

