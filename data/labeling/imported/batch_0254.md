# Label-batch batch_0254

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
Schrijf het resultaat naar `batch_0254.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1nqdns8, 1p17vvn, kckasp, 79iolw, 1smgsdt).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1nqdns8 ===
SUBREDDIT: r/Construction
DATUM: 2025-09-25  SCORE: 9  REACTIES: 45
TITEL: Desperately need suggestions for boots that are comfy with wide feet.
POST (source_id=post):
I’m new to commercial work so haven’t needed safety boots before and they’re killing my feet. I’m doing nearly 20,000 steps a day, i get to lunch time and they’re already hurting.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ng614d1] (score 9, diepte 0) Timberland Pros are my go to in NA. Idk if they are available in Europe though
[ng6skl5] (score 6, diepte 0) Keen. The toe box is made like crocs. I have wide feet and these are the only boots that fit me well.
[ng63p7k] (score 5, diepte 1) As a fellow wide foot having summa bitch, I can say that an insole isn't going to solve the problem of boots being to narrow for my feet.
[ng63qjk] (score 4, diepte 0) Another vote for Timberland Pro (wide version.) They are so comfortable I wear them when I don't need safety boots. My feet are flat and wide, especially big bunion lefty. I wish they would last longer, but they aren't terribly expensive either, I buy them about once a year.
[ng68cot] (score 4, diepte 0) ThoroGood. Best boots I've ever owned
[ng62bbw] (score 2, diepte 1 OP) I’d be very surprised if they aren’t, thank you.
[ng66iek] (score 2, diepte 1) I second this. My timberlands have been the most comfortable and most durable work boots I've ever had. I also used a leather conditioner and that's also extended their life quite a bit too. And the soles don't crack in the winter like my keens did!
[ng6w1lv] (score 2, diepte 1) Yep, I have fat and wide hobbit feet.  Timberland Pros are my go to.
[ng6oe5y] (score 2, diepte 1) Insoles are important even with high end boots
[ng64oo2] (score 2, diepte 0) Irish Setter wingshooters...

They are the most comfortable boots I have ever worn, and they are extremely popular on every construction site I go to....

They have very soft leather that stretches and conforms to your feet very easily.

The only issue is they have the Stitch across the toe, and they don't use the best thread... if you don't work on your knees or scrape your toe on the ground, it shouldn't be a problem. If you do, you should get some tough toe.

But as far as comfort I can almost guarantee they are the best option
[ng8g5et] (score 2, diepte 1) I second the Irish Setters.  I've got Fred Flintstone feet, and they're probably the most comfortable work boots I've ever worn
[ng67hik] (score 2, diepte 0) Duradero! Frigging toe box is so wide i actually went down a size from every other boot I've ever worn. Also comfy as hell and come with a free resole
[ng6a2jg] (score 2, diepte 0) Palladium boots.
[ngkd9h5] (score 2, diepte 0) Redwing King Toe
[ngkwhqr] (score 2, diepte 0) Redwing Kingtoe in 4E is my go to. Just got the Traction Tred Light which has been pretty good. I recommend getting your feet scanned and buying the insoles, well worth the money imo.
[ng6thh1] (score 1, diepte 4) I order a half size up in US, for you +1cm i guess
[ng6b0lg] (score 1, diepte 1) Just tried them and was pleasantly surprised.  Comfortable at first step.  Seem sturdy too.  Lots of cushion.
[ng6o7dg] (score 1, diepte 1) They are,Ijust got my first pair about 6 months ago and I'm very surprised, they are a lot better than I thought they'd be.  Danner makes an EXCELLENT boot and in my opinion  ARIAT IS TRASH.
[ng8c6ja] (score 1, diepte 2) Up voting hobbit feet.
[ngf36sk] (score 1, diepte 1) Another vote for this owned three pairs and feels like I’m not wearing boots. Last me about a year and a half to two years.
[ng6386i] (score 1, diepte 0) IMO you need to look at insoles before boots, I use superfeet, but go to a store and see which you find most comfortable, I go two sizes too big and then cut to fit, as that’s what best fits the arch of my foot
[ng6fb51] (score 1, diepte 1 OP) It isn’t the base of my feet that hurt it’s the outside so I’m assuming that’s because the boots are too narrow not that my insoles aren’t good.
[ng6g6ab] (score 1, diepte 2) Yes sorry, I totally missed the wide shoe need mb :/
[ng6gsth] (score 1, diepte 3 OP) No worries, thanks for trying anyway ahaha
[ng6fjq7] (score 1, diepte 1 OP) I’ll definitely have a look, fortunately I don’t get up to much toe scraping.
[ng6gwn6] (score 1, diepte 2) I do heavy construction, and it's pretty common that I might have to get on my knees. When on your knees, your toes constantly scrape on the ground. If that's not a problem for you, I would definitely check them out... I see a lot of people suggesting Timberland Pros.

They are good boots, but most come with hard plastic toe/heel guards, and they're very heavy.

The Irish Setters are pretty light for work boots and the most comfortable boots available straight out of the box....
[ng8hzal] (score 1, diepte 2) I was on a job that required safety toe (which they paid for because it's required safety equipment)

I hate safety toes and didn't like any of them.

The clerk recommended the Irish Setters. I immediately said these are the ones.

Hands down the most comfortable boots in the world fresh out of the box.

But the thread used for the toe Stitch is garbage. I've had two pairs, and it came unthreaded on both of them.
[ng66ebo] (score 1, diepte 0) I'm wearing Carhartt Rugged Flex. I don't know if they have European distribution, but I have wide feet, and I walk a ton for work, 6-7 miles some days over every kind of surface.   I'm in paved parking lots, roofs, dirt, and other days hiking hills and fields.

Lightest most comfortable boots I've worn.  I used to wear timberland pros and would go back if I had to, but these are lighter and more flexible.
[ng6g88x] (score 1, diepte 1 OP) I was looking at getting carhartt boots but you can only get them online and didn’t want to chance it. Others are suggesting the timberlands so if the carhartts are comfier I’ve found a winner, thank you.
[ng6gupg] (score 1, diepte 2) Sucks you can't try them on.  I won't buy boots unless I can feel them.  That's my disclaimer😁.  

The  Timberland Pros are a very nice boot if you can get them locally and don't want to take a flyer on the carhartts.
[ng68b6m] (score 1, diepte 0) I like danners you can order wide
[ngdhkr3] (score 1, diepte 1) Same. Concrete for far too long. I probably tried all the big brands and these were the best. Generally could get a full season out of beating the hell out of them.

Non waterproof, non insulated. My feet run hot anyways, so wool socks as needed. And the waterproof material always made them smell bad way faster.
[ng693nl] (score 1, diepte 0) Do you have Redwing in the UK?

If so they should be your first stop.
[ng6goi6] (score 1, diepte 1 OP) There’s a redwing but it doesnt look like they have work boots on there.
[ng6ahta] (score 1, diepte 0) I can not recommend New Balance Calibre enough.  They completely changed my feet over a 3 week period and I won’t ever go back
[ng6i4rs] (score 1, diepte 0 OP) I wasn’t being facetious, I knew what you meant about being on your knees and scraping the floor with your toe. I work outside on scaffolding so it’s not common I’m working on my knees, I’ll definitely have a look at them.
[ng6ildm] (score 1, diepte 0) Buy once cry once (Every two to three years).

Get custom, fitted for a pair of Nicks.. last pair I bought was 7-1/2” FFFF. Costs and arm and two legs, but there were the easiest to break in I’ve ever had.

Off the shelf I have to wear 9.5…
[ng6j8rk] (score 1, diepte 1 OP) Shit, you’ve got WIDE feet. I don’t think mine are that bad, maybe just wider than average.
[ng97p21] (score 1, diepte 2) I’m actually going to see  if they could make a pair at least a size or two wider where it would be zero stress break in.

these were about a week of half days and they were good to go but made right where I don’t roll the edge of the boot over the seam would be even better
[ng6ludu] (score 1, diepte 0) Redwing Boa’s with the custom  inserts. IMO, best boot I’ve ever worn. They take a beating and hold up
[ng6nwkp] (score 1, diepte 0) Rockrooster Chelsea boots. I always had stinging, stabbing pain on the top of my feet and just played through the pain. Made the switch 5 years ago and I'll never go back to laced boots.
[ng6poac] (score 1, diepte 0) I like catapiller wide boots.
[ng6tiqq] (score 1, diepte 0) Redwings are solid but I’ve had good luck with Keens for wide feet since the toe box gives a lot more room. If you can find a store that carries both it’s worth trying them side by side.
[ng6z5yj] (score 1, diepte 0) Good insoles. (All new shoes ship with flat insoles which is wrong for 90% of folks…. I used to work for a shoe manufacturer and I can tell you why in a sec). 

It’s not always about the boots. A good insole will change your life.

Also. Rotate your footwear. If you have 2 pairs of boots and you alternate them they’ll last longer because they’ll have time to come back after being compressed all day.

Insoles will feel weird at first but that’s because you’re used to worn out compressed insoles. But when you have good insoles they’ll support your foot properly and keep you going all day.

My feet are on the wider end of standard shoes, I always feel more comfortable in wide shoes tho (they have vertical volume so the extra material of the wide is nice. I personally prefer Ariat boots but I have to use an aftermarket insole. When I do that, I can run around in those things allllll damn day long. 

Ok. So why do manufacturers ship flat insoles instead of medium arch insoles that work for 70% of users?…. It’s because if they ship a shoe with a medium insole, pretty much everyone shopping for new shoes are like “nah. Don’t feel right” even though it’s right, they’re used to their old smashed down shoes…. But that’s hard to explain to them, and they move on….. doesn’t matter how right a shoe is if the customer thinks it’s wrong. PLUS, manufacturers see it as an additional revenue opportunity. Sell them shoes AND insoles.
[og94t9h] (score 1, diepte 1) What would you recommend for insoles to someone like me with wide feet who is currently struggling with severe foot pain by lunch time 🤣. I’ve wanted to get nice insoles in the past but searching around led to a lot of seemingly “best” options with no real answer.
[ogemfid] (score 1, diepte 2) Yeah. Insoles are a tricky one.

Hate to say it. But it’s one of those things ya just gotta try a bunch to see which one works best for you.

My recommendation if you want a professional opinion is to go to a running shop. They’ll have the tools to properly measure your arch heights and stuff. And go with their recommendation for starters. 

It may be a slightly more costly route, but you’ll 1) gain the most knowledge about your feet that way. And 2) you’ll find out what footwear is supposed to feel like (make sure you talk to a knowledgeable individual there.)

It’ll feel very different at first but you’ll be able to go all day on your feet. 

From there once you’re in a good insole for a week or so (This way you have a good baseline). I’d recommend just buying a buncha different ones off Amazon based on the spec you need and see which ones feel the most similar. Return the rest.
[ogfyul1] (score 1, diepte 3) Do you have any recommendations or brands in general, that I should look for? As far as quality and reputation goes I guess. That I can choose options from
[oggx6qj] (score 1, diepte 4) I’m actually from the cycling industry but in my boots I use insoles from specialized bicycles. They make probably the best footwear in the cycling industry. - they also do custom insoles. The caveat is that they can be a bit pricy.

If you go to a good running shop tho they should have a decent selection there. And a knowledgeable staff member to educate you on your feet. Honestly. The education part is more important than the brand or reputation.

Best bet would be to call ahead. Maybe call a couple and ask them what they have and what they recommend.
[ng77ksk] (score 1, diepte 0) Red wings are expensive but incredible. Expect 2-300 usd, but I'm 400lbs and have no problem staying on my feet 8-10 hrs a day. My current pair is a year old, my last pair lasted three.
[p748h2d] (score 1, diepte 1) You know what model you got
[p74dsmr] (score 1, diepte 2) I've used a few over the years. My reinforced were the king toe, I think. And the soft toes were the setter. The setters wore faster but had after soles. I still wore them every work day for two years without issue.
[nghq0vg] (score 1, diepte 0) Ariat rebar wide is the most comfy boot I’ve ever worn. I have the 6” comp toe version
[ngpwy4p] (score 1, diepte 0) Thorogood
[ng6fpdd] (score 0, diepte 3 OP) I’m a massive carhartt fan and was looking at those but didn’t want to risk them being too narrow.
[ng65439] (score -1, diepte 2) Or carhartt 6-inch composite toe boots. My last two pairs held up for almost a whole year each, and still plenty life left i still use them for backups.

Same problem with normal work boots, top of foot and toes are cramped.

=== THREAD 1p17vvn ===
SUBREDDIT: r/Teachers
DATUM: 2025-11-19  SCORE: 22  REACTIES: 45
TITEL: Feet are killing me!
POST (source_id=post):
Male teacher, 60, on my feet all day, seeking super comfortable and supportive shoes. Traditional sneakers not allowed (private school) though I have gotten away with “fashion sneakers” (no white walls). Anybody found an amazing magic shoe that looks snazzy, makes for happy feet, and costs under $100? Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[npo1e6h] (score 18, diepte 0) Foot pain is a health issue but not sure if in your case it would qualify as a disability. The ADA requires private employers with 15 or more employees to provide reasonable accommodations for employees with disabilities, unless it causes an undue hardship. Speak to your doctor about this and see if you qualify. I had a lumbar fusion, and I wear Hoka’s daily. I have four pairs (white, tan, black, gray) so I can match my outfits. I would have to sit in a chair to teach all day without proper shoes. I just don’t get why shoes matter, but I teach in a public school, so I didn’t need any accommodations. A lot of the staff wear tennis shoes or comfy Sketcher-type footwear.
[npo1pi5] (score 17, diepte 0) 61 yo female (just retired) teacher. I have one brand that is unisex : Clark’s. Most styles run about $100, and I’ve gotten my last two pairs from Amazon on sale for around $50.
[npo4sk1] (score 8, diepte 0) I recommend trying supportive insoles. Go to a running store and see if they can fit you for some if you don’t know your arch height. Then find any shoe with a removable insole and replace with the new one. I usually wear Birkenstocks at work which conform to my foot shape, but barring that, insoles are your friend.
[npo4azl] (score 7, diepte 0) Don't sleep on compression socks, they improve circulation and can make a huge difference.
[npoazke] (score 6, diepte 1 OP) I don’t think mine rose to the level of disability as yet but that’s good to know.
[npo20rg] (score 6, diepte 0) I have tons of foot problems and swear by Keens. They are all I wear. Good luck.
[npo5rg1] (score 5, diepte 0) Toms and sketchers, never wear the same shoe 2 days in a row.
[npofcib] (score 3, diepte 2) Spend the money on the shoes. I know they can be expensive, but it really is worth it. Even with the shoes, I have to sometimes sit and I hate sitting when I teach but at least I teach college so they're not totally feral. lol. Good luck! I had to do a lot of trial and error but found decent shoes eventually.
[npoat3k] (score 3, diepte 1 OP) I’d forgotten about Clark’s. Thank you.
[npocvev] (score 3, diepte 2) For some brands of shoes, you can remove the insoles and replace them with the more supportive ones.

Also, try going to a store that caters to other professionals who are on their feet all day—nurses, factory workers, retail. It can be expensive, but the salespeople are typically very knowledgeable about the brands. They also sell supportive insoles.
[npo93qh] (score 3, diepte 0) Rockport have dress shoes with good grip, good insoles, made of leather so they can mould to your feet. If you get them sized right they are like wearing docs
[npoauv0] (score 2, diepte 1 OP) Interesting - I’ll check them out.
[npoanhx] (score 2, diepte 1 OP) Full insoles or partial? I’m guessing I’ll have to buy bigger shoes to fit the insoles?
[npo5y0g] (score 2, diepte 0) I would recommend upping your amount to $200. A $100 pair of shoes these days is not going to be much better than a $50 pair of shoes. You deserve to feel good on your feet and the more expensive pair will last longer too.
[npoapoe] (score 2, diepte 1 OP) I expect you’re right.
[npo9nme] (score 2, diepte 0) The Skechers Max Cushion are my favorite! I have fibromyalgia and walk on carpet that was laid directly on concrete. A lot of my coworkers wear On Clouds.The Skechers brand is their version of On Clouds. You might be able to find some that are dressier versions.
[npoag4k] (score 2, diepte 1 OP) Thank you - I’ll check them out.
[npoa4if] (score 2, diepte 0) All the old people at my gym wear Hokas
[npojqee] (score 1, diepte 1) I absolutely LOVE my Hokas. It's the only brand I wear now. While teaching,  I wore Nikes and was always hurting after the many miles a day I walked. Now I can do 7 or more miles in Hokas and no issues. I also hear OnClouds are a great brand, however I can never find them in wide, in styles I like.
[npoqkt8] (score 1, diepte 2) The person below had it correct. There are many brands of shoes with removable insoles. I like the ones from Currex, which hold up well. They have ones meant for standing although I’ve found the ones I use for running are also fine for standing. I have high arches and need support or it’s too much pressure, but they don’t change the volume of the shoe if you swap it out for the removable insole.
[npoaj4c] (score 1, diepte 1 OP) Good point!
[npoahaw] (score 1, diepte 1 OP) Thanks.
[npqbe7r] (score 1, diepte 2) My husband loves his Rockport dress shoes. Some are also waterproof.
[npo9vkq] (score 1, diepte 0) You need good insoles first. I swear by Aetrex. A little on the pricey side, but you can put them in literally ANY shoe you already own. Make sure you go to a store to get fitted properly!
[npoaejx] (score 1, diepte 1 OP) What kind of store would fit them?
[npojbmx] (score 1, diepte 2) Fleet Feet maybe?
[nprk44d] (score 1, diepte 2) I got mine fitted at Tradehome Shoes in my local mall!
[npoaca0] (score 1, diepte 1 OP) Ouch!
[npohkq1] (score 1, diepte 2) Oh sorry I didn’t see the note ab gym shoes
[npoj4xx] (score 1, diepte 1) Hokas caused plantar fasciitis for me. Brooks Ghost healed it.
[npoas98] (score 1, diepte 0) My all black Ons! Expensive but so worth it!
[npoawo0] (score 1, diepte 0) When I was still in the classroom I wore black vans or black/white nike skate shoes. *technically* against dress code but no one ever said anything to me about it
[npobavi] (score 1, diepte 0) Cole Haan makes a number of Oxford-style shoes that have sneaker soles and midsoles. Some have stretchy fabric uppers, and some are leather. Look for the “Grand” designation in the model name. [One of the shoe models is on sale right now](https://www.colehaan.com/mens-2.zerogrand-stitchlite-wingtip-oxfords/C28527.html). With Black Friday coming up, there may be further discounts from their pricing, which typically runs $140-$200. 

I also agree with the previous poster who mentioned using reasonable accommodation to wear the footwear that’s best for you. If you can swing that, I recommend Altra athletic shoes. My husband and I have very different feet, and we both love our Altras. Before trying them, I had no idea what a difference a wide toe box could make for comfort. For my husband, wearing Altras has helped with low back pain as well as some neuropathy in his lower leg.

I’ve also read on this subreddit that some teachers are using rolling physicians’ stools as a way to stay mobile in the classroom while also getting off their feet more.
[npoc3e9] (score 1, diepte 0) Birkenstocks. 
Bostons can look nice if you get the smooth finish ones. 

They are used as recovery shoes for a reason. What you want is something that stops your foot from making constant micro movements because then you are never getting a rest. All of these max foam shoes and Hokas and all that are awful for what you are looking for because they are so soft that your foot is never super balanced and constantly tilting from side to side. It’s the same reason crocs are awful.

I have this talk with my athletes a lot. Just because something is soft and “comfy” doesn’t mean it’s helping you. It’s making it so your feet and legs never get a break. You need something supportive.
[npoerxw] (score 1, diepte 0) Check out REI’s lifetime membership. You get access to their returned and used products at a fraction of the price. I’ve gotten on clouds in excellent condition for $70. Their in-house brand of sneakers is also pretty comfortable and cost me $30.
[npof49f] (score 1, diepte 0) ahhhh, I have chronic pain and have similar issue. Here's what I've done: 1. compression socks, knee high compression socks. a godsend. 2. I went through several brands of shoes used by residents and doctors: HOka, Altra, Oofo, the latter worked best for me, and there were a couple others too but try them and see what works for you. I also do a lot of stretches in the evenings, and this is something in my previous career as a dancer that we used to do: throw a broom on the floor. Stand on it with just your toes and let your weight sink in for a bit. Then move to the ball of your foot, rest on it for 10-20 seconds, then through the instep, little by little, 10-20 seconds at a pop, all the way to the heel. it hurts like a devil, but is like a really mean foot massage that when it's done feels wonderful. I also use Magnesium cream on my legs and sometimes mix that with arnica and tiger balm.
[npojxku] (score 1, diepte 0) Add compression socks to your wardrobe.
[npongcb] (score 1, diepte 0) A few ideas:
More support. Get properly fitted for a brand like Keen, Merrell, Hoka. A place like REI can help. 

Supportive insoles. If you don’t want to pay bank for orthotics, try a good brand like Superfeet. You can also try them out at a place like REI. They’re a little spendy, but I’ve had them outlast shoes on the reg. They have lots of choices for fit and support needs. I have a pair in almost every pair of shoes. 

Compression socks or calf sleeves. I’ve gotten all the brands from cheap to pricy and found them all decent to good. They REALLY help on hard floors like tile or ceramic.
[npow7x4] (score 1, diepte 0) Are you allowed to buy clogs
[nppp2ir] (score 1, diepte 0) Go get custom insoles from a podiatrist. My insurance covered it. I wear sneakers because I prioritize my feet, but custom orthotics will fit in any shoe.
[nppsfjn] (score 1, diepte 0) Don’t skimp on shoes. $100 is not enough. SAS San Antonio Shoes are great, they are over 200/pair, but I don’t feel my feet. They are made in America and high quality. I buy a new pair at the end of each year with my balloon check.
[npq9vt4] (score 1, diepte 0) Clarks, Dansko, Birkenstock are all going to be your friend. Birks do come in not sandals
[npqn02x] (score 1, diepte 0) I had foot pain for the first few years I taught, and Crocs are what solved it for me. No pain for 15 years now.

They make some sneakers that might qualify for you, just plain black lace-ups. On the Clock Work Sneakers, they're called.
[npr8p9g] (score 1, diepte 0) ASICS Gel Nimbus (running shoe) in solid black-but the prices are anywhere between 60-160 depending on color and version you get.   Do not know the male version of the shoe too well, but the female gel-nimbus has a cushioned sole that is over an inch thick.  

I've worn them every day for years.
[nps4aot] (score 1, diepte 0) Blundstone Classic Chelsea Boots. REI and better shoe stores sell them. Only shoes I’ve worn at work for the better part of the last 8 years.

=== THREAD kckasp ===
SUBREDDIT: r/USPS
DATUM: 2020-12-13  SCORE: 4  REACTIES: 45
TITEL: Wet feet.
POST (source_id=post):
Just curious what everyone else does and to keep their feet dry in the winter. The waterproof USPS approved shoes aren’t really waterproof and the overshoes are to big, clunky and heavy. Anyone have any tips, or is it plastic bags between two pairs of socks?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gfr1ixe] (score 16, diepte 0) Embrace the suck and make the truck
[gfr3djj] (score 5, diepte 1 OP) Deep bro. Lol.
[gfr2jze] (score 3, diepte 0) Gore-tex socks
[gfr3lfp] (score 3, diepte 0) Amazon has water proof socks, wear some wool socks underneath, live saver
[gfr4bml] (score 3, diepte 0) https://www.zappos.com/p/asin/B00T4WXCMI
I’m very happy with these so far. Have stayed completely dry
[gfr3nnd] (score 2, diepte 1) Which ones do you have?
[gfr2srb] (score 2, diepte 0) It’s things like this that make me glad I’m an RCA that isn’t required to wear uniform, but I wear is a pair of Vans Sk8-Hi MTE 2.0 for work. They’re waterproof and keep my foot very warm with boot tread at the bottom too
[gfr49j6] (score 2, diepte 2) https://www.vans.com/shop/sk8-hi-mte-20-dx-woodland-camo-black?recs=grid-rv

hopefully your office isn’t too picky about the outsole being gum colored but they’re mostly black, and as far as comfortability goes I can walk in them all day just fine, especially on some routes where I have to walk up and down apartment complexes. They do have a pretty good thick cushioned insole already in them but if they’re not comfortable enough you could probably swap them out for other insoles. I do want to say I’m pretty biased though because I’m so used to wearing skate styled shoes all my life lol
[gfr5ejx] (score 2, diepte 3 OP) The ones I’ve been using are Reebok skate style shoes, I’m used to them too. Lol. Just can’t do anything as hard as chucks.
[gfr5nia] (score 2, diepte 4) then you would have no problem with the vans, they do have all black versions of them but without the heat retaining inner lining, I probably would recommend those too for spring and summer
[gfr64pv] (score 2, diepte 5 OP) Yeah I really like those vans, thanks for the recommendation. I appreciate it.
[gfr68rb] (score 2, diepte 6) no problem 👍🏼
[gfr5rb2] (score 2, diepte 3 OP) Tbh I love the look of those I’d probably wear them everyday lol.
[gfrap4d] (score 2, diepte 1) I got Vans Ultrarange but they aren't waterproof. Def most comfortable shoes I've ever wore. Guess I'll have to get waterproof MTE 2.0s.
[gfrccqw] (score 2, diepte 5) Dig it
[gfr545m] (score 2, diepte 0) As an RCA with no dress code, I rock DC Peary Lace Winter Boots and they've been wonderful. However, there are waterproof sneaker options like Vessi that you might try.
[gfr5jls] (score 2, diepte 2) I'm plagued by wide feet and the DC have been great for about 3 winter seasons so far.
[gfrlgn9] (score 2, diepte 0) You can also go extreme low tech and just wear gallon ziplock bags and rubber bands over your socks under your shoes. 

It really helped me keep my feet (mostly) dry and you can reuse the ziplock bags.
[gfrngdu] (score 2, diepte 0) Goretex chuck Taylor’s. They are fleece lined too
[gfroxpl] (score 2, diepte 0) Invest in a boot dryer as well. My soaking wet boots are completely dry by morning. The one I got was only
$20.
[gfs67gu] (score 2, diepte 2) Ah I hear ya there. I have tiny feet and they are still big boots! The socks I have are Lectra Sox. They were a good price and haven’t failed me yet :)
[gfr6494] (score 1, diepte 1) yeah I just get wet, waterproof shit is too heavy and slippery
[gfr6h1t] (score 1, diepte 2 OP) I second this, maybe throw up a link?
[gfr3jm2] (score 1, diepte 1 OP) Do they have them in solid black?
[gfr3lgt] (score 1, diepte 1 OP) And would they be comfy while walking 10ish miles a day?
[gfr5xm8] (score 1, diepte 4) I love my pair, they’ll do you good, I don’t regret buying them
[gfrbz3q] (score 1, diepte 2) you won’t regret it my guy
[gfrc1m0] (score 1, diepte 3) Do you have the ones you linked? What color you get?
[gfrc8um] (score 1, diepte 4) https://www.vans.com/shop/sk8-hi-mte-dx-sk8-hi-mte-dx

I have this pair, I personally like some color blocking with the white lol
[gfr9349] (score 1, diepte 1) These worked great for me yesterday trudging through shin-deep snow all day.  The "waterproof" boots I had on were wet inside when I got home but I never noticed and my feet were good and dry.
[gfr6e42] (score 1, diepte 1 OP) They look nice, thanks for the recommendation. I appreciate it.
[gfr6jyd] (score 1, diepte 1 OP) Thanks for the recommendation, I appreciate it.
[gfr58zz] (score 1, diepte 1 OP) Those look nice, how are the insoles?
[gfr6sg4] (score 1, diepte 3 OP) I’m with you I always have to get extra wide or like 1.5 sizes too big, or else they squeeze the crap out of my feet. I’m thinking these DCs are probably what I’ll get. Then the vans in the post above I’ll probably get for outside of work lol.
[gfr7f59] (score 1, diepte 4) Yep. I often find myself buying shoes that are 1-2 sizes too. My pinky toes like to dig their way out of the athletic mesh shoes. I like to try shoes on, online shopping is hard. It's some straight up horse shit. I have like one good pair that I paid an arm and a leg for which I had custom sized for my foot.
[gfr6uch] (score 1, diepte 3 OP) Thanks for the recommendation too, I appreciate it.
[gfr5woo] (score 1, diepte 1 OP) They’re all black too, I could probably get away with them.
[gfs6bfv] (score 1, diepte 1 OP) Lol. I used plastic bags from Safeway a couple days ago. Worked for a bit. But they just ripped lol.
[gft8i1c] (score 1, diepte 2) Definitely go for the ziplocs. They are very sturdy and they come in a pack of like a hundred. You can keep them in your vehicle and they have other uses than keeping your feet dry.
[gfs6cr9] (score 1, diepte 1 OP) Also, if I had any awards to give. I’d give it to you right now.
[gfro5vg] (score 1, diepte 0) They were recommended to me by a coworker who was military he swore by them. I've never bought any.
Checked Gore Wear's site 

https://www.gorewear.com/us/en-us/shop-men/accessories/socks/

Didn't have any waterproof socks there. But on Amazon and such there are waterproof socks that use Gore-tex.
[gfs6409] (score 1, diepte 1 OP) Thanks, I appreciate it.
[gfrqh80] (score 1, diepte 0) I use Arctic “Muck” boots with battery powered socks. Warmest year yet!
[gfs60ox] (score 1, diepte 1 OP) Man, I just can’t find muck boots that fit me right. I have to get a size or two too big because my feet are so wide that they end up being super clunky.  If I get the right size length wise they’re way too narrow and squeeze my feet too much. Lol. I like them around the farm for short periods.. but idk about walking 10-12 miles. 

The battery powered socks though, do you have a link? I’m intrigued lol.. 

Thanks for the recommendation though I appreciate it.
[gfs6hef] (score 1, diepte 0 OP) Awesome, thanks.

=== THREAD 79iolw ===
SUBREDDIT: r/army
DATUM: 2017-10-29  SCORE: 27  REACTIES: 45
TITEL: Minimalist runner looking for compliant shoes
POST (source_id=post):
I'm currently in AIT and I'm looking to replace the pair of shoes I got in basic (they are soon to be unserviceable) and was wandering how close I can get to minimalist shoes to fit within regulation. 

I have very flat feet, and have been running cross country for the past 4 years. The first two years were difficult for me until I forgot my shoes one day and ran barefoot. It was unbelievable how easy it was to run compared to how my legs and body felt with normal running shoes. I ran for the next two years wearing those "five fingered" shoes and it felt really easy and natural. In BCT I wore the new balance shoes I have now which have made running more... difficult for me is how I would have to put it, and I understand that the army doesn't allow anything like five fingered shoes. Is there a type of AR 670-1 approved shoes that are minimalist? I guess what I'm asking is what is the closest I can get? 

I've changed my form to the mid foot strike from striding out and it helped a little bit, but honestly minimalist running is just much more comfortable for me.

Am I out of luck?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dp29b2r] (score 50, diepte 0) As long as they aren't the actual five fingers, no one blinks twice at running shoes. And even then in some units you can get away with it.

Just buy whatever minimalist shoe suits your fancy
[dp28b8q] (score 27, diepte 0) I wore new balance minimus that were 670-1 compliant. I also wore Brooks pure flows, and pure cadence. They aren't as "minimally" as the new balance but they had a pretty small drop, 5mm if I remember right. And the minimus were 3 or 4mm i think. 

Edit: grammar
[dp29per] (score 9, diepte 0) Grab yourself a pair of [these](http://www.merrell.com/US/en/vapor-glove-3/29193M.html). Closest thing I've tried to my old Vibrams.
[dp2ga3u] (score 6, diepte 3) I’m buying light up shoes whenever I find some in my size. Only because Heelys are considered assistance.
[dp2gx6a] (score 6, diepte 5) I want actual, like, light up kids shoes. I haven’t seen anywhere in regs that specifically says “no light up shoes”. If I got bitched at I’d just argue that it’s for safety reasons.
[dp29295] (score 6, diepte 0) Get some inov8 shoes. Most anything should be fine so long as it’s not the toe shoes
[dp2cppo] (score 6, diepte 1) I need new shoes Daddy.
[dp2aibn] (score 6, diepte 1 OP) Read some reviews. Just ordered. I was originally looking at the Vapor Glove 2 but it seems like these are just made a little sturdier.
[dp29i4q] (score 5, diepte 0) If you want something super minimalist try the Merrell Vapor Glove. Thinnest shoe I've found. I use them for lifting but you might like running in them. Currently I run in the New Balance 10v4 but it might be too thick for you.
[dp28kzz] (score 4, diepte 0) Nobody really cares about your shoes as long as they're not huaraches or something. Nb minimalist trail zeros worked fine for me for a while. Also been through a couple pairs of vivobarefoots. If it's got laces, you probably won't get any questions. I think Merrell has some options too
[dp2sjk8] (score 4, diepte 6) It's a goddamn blinking glow-belt for your feet! That's like an automatic +7 safety rating.
[dp2ivf9] (score 3, diepte 1) Plus one for New Balance Minimus. Light as shit.
[dp2gbzh] (score 3, diepte 4) i almost bought light up laces. they have led ones that look pretty cool. maybe when i actually go to pt again i'll worry about it..
[dp2bg71] (score 3, diepte 2) I think the ones I have are 2s. No idea what the difference is but they feel just like the Vibrams (minus the toes) so fuck it.
[dp2qwzs] (score 3, diepte 1) Get a tattoo of shoes on your feet.
[dp2nq9u] (score 3, diepte 1 OP) Haha that was going to be my next question! I'll keep these in mind but going to look for other options too. Do they hold up well? Like have you done any activity in them (you say garrison, does that include field exercise, etc.)? Thanks for the suggestion.
[dp2oqhy] (score 3, diepte 0) It’s not zero drop and it’s not just a piece of vibram rubber like the merrels, but I swear by [inov-8 195s](https://www.amazon.com/s/?ie=UTF8&keywords=inov+8+195&tag=hydsma-20&index=aps&hvadid=178453279438&hvpos=1t1&hvnetw=g&hvrand=5483718891970969557&hvpone=&hvptwo=&hvqmt=e&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9023961&hvtargid=aud-349572068812:kwd-24709447901&ref=pd_sl_7sgpx2mxc6_e&gclid=CjwKCAjw-NXPBRB4EiwAVNRLKsSfMWTH95RHNlthe9HCnOWa1JyFPPStAjocRmpE9mH2X2Q9NacacxoCHcMQAvD_BwE). I’ve been wearing the same shoe for years after I had real bad plantar fasciitis in high school wearing normal running shoes. There’s like a 3mm heel -> toe drop, and a very minimal cushion, but I find it helps since we do most of our running on roads
[dp2evgi] (score 2, diepte 1) I’ve seen huaraches fly under the radar multiple times somehow. Hell, I’ve seen converses a few times (somehow). But the second you wear vans to pt on Monday it’s an issue. 

TLDR nobody gives a fuck what you wear as long as it doesn’t draw attention to yourself, at least that’s what I’ve seen.
[dp2g1qe] (score 2, diepte 2) > But the second you wear vans to pt on Monday it’s an issue.

haha. i had this exact problem. i dont get it. the reg doesnt say they cant be. I wore skate shoes in basic and was like 2nd fastest and didnt hear about it again..
[dp2fdqr] (score 2, diepte 1) Huarache like the shitty nike shoe or actual huaraches?
[dp2neva] (score 2, diepte 2) Ha, I didn't know Nike used the name for something. From the looks of it, no one should wear those for athletics regardless of regs. I was talking about the born to run kind
 https://xeroshoes.com/huaraches/how-to-wear-and-tie-tarahumara-huaraches-running-sandals/
[dp3gzlz] (score 2, diepte 1) Another vote for Vapor Gloves. ~~They're~~ ~~absolute~~ ~~minimalist~~ ~~running~~ ~~shoes~~, ~~so~~ ~~they~~ ~~are~~ ~~not~~ ~~compliant~~, ~~but~~ ~~they~~ ~~just~~ ~~look~~ ~~like~~ ~~shoes~~ ~~without~~ ~~too~~ ~~much~~ ~~scrutiny~~.

Edited...
[dp3h3po] (score 2, diepte 2) How are vapor gloves not compliant?
[dp2bmyz] (score 2, diepte 0) I've worn the New Balance Minimus as well as Inov-8 with no one saying anything negative.  As long as there is no separation between the toes and they are not homemade/look like a manufactured shoe (I'm guessing SoftStar wouldn't work) you'll be fine.
[dp2q376] (score 1, diepte 2) I loved those. Then I got in to trail running and got the new balance trail minimus which were also awesome.
[dp7ovba] (score 1, diepte 1) NB Minimus are legit. Also Merrell Vapor Glove - trail shoes that have Vibram soles, 0 drop.
[dp2vzel] (score 1, diepte 7) -20 stealth though.
[dp2m3cu] (score 1, diepte 2) If we're in the weight room for PT I wear chucks sometimes, it's never been an issue for me.
[dp2g2dq] (score 1, diepte 1) oh god please not the toe shoes!
[dp3ilhq] (score 1, diepte 3) I think you're correct. 

They must have pulled it out of the AR 670-1 rewrite.

It used to break down the types of commercial running shoes that were not authorized and that breakdown included minimalist shoes...
[dp3m0ee] (score 1, diepte 4) I'm pretty sure it only ever included shoes with separated toes.
[dp2fzw0] (score 1, diepte 0) cut the soles off your boots..
[dp2ma9v] (score 1, diepte 0) Try out the Nike barefoot shoes.
[dp2mcz3] (score 1, diepte 0) I'm flat footed as hell. Brooks work wonders for me
[dp2mvx8] (score 1, diepte 0) While you're at it, do yourself a favor and get some of [these](https://www.amazon.com/Belleville-TR105-Minimalist-Training-Coyote/dp/B0758GVRXR/ref=cts_sh_3_vtp?pf_rd_m=ATVPDKIKX0DER&pf_rd_p=2897711222&pf_rd_r=ff8617bd-bd0a-11e7-940d-f360dfb3f65c&pd_rd_wg=sqKHQ&pf_rd_s=desktop-detail-softlines&pf_rd_t=40701&pd_rd_i=B0758GVRXR&pd_rd_w=ehc2U&pf_rd_i=desktop-detail-softlines&pd_rd_r=ff8617bd-bd0a-11e7-940d-f360dfb3f65c&_encoding=UTF8). They've been my garrison boot for four years.
[dp3a6nb] (score 1, diepte 2) I SWEAR by mini-mils. They're the only boot I'll ever buy. They take a while longer to break in than other boots, but when they do they become the most comfortable boot I've ever owned. I ruck in them, take them to the field and I've taken them on two NTC rotations and two deployments. If you get them I recommend swapping the laces for some coyote 550 cord as I've always broken the laces on mine. I like to replace the insole as well, gives you a little cushion so you're not hurting walking over every pebble which helps when rucking on tank trails or going on patrol.
[dp2xa5y] (score 1, diepte 0) Good running shoes are generally worth the money.
[dp33cs4] (score 1, diepte 0) Nike Flyknit used to have a low heel drop minimalist shoe that I have been wearing, although looking now since I need to replace my pair they might not make the low heel drop version anymore...
[dp34gnk] (score 1, diepte 0) Altra running.  Zero drop, but they have some cushioning.
[dp38ct3] (score 1, diepte 0) I’ve used [On Cloudracers](https://www.amazon.com/gp/aw/s/ref=is_s_ss_i_1_10?k=on+cloudracer+shoes+men&sprefix=on+cloudra&crid=3042FMSP88NF3) for the past several years. Great for pavement, not so hot for trails (rocks and twigs get stuck in the bottom). Still, they were my first foray into “light” shoes and I don’t see myself getting anything else for a hot minute.
[dp3fmyf] (score 1, diepte 0) I see you already ordered shoes, however, I highly recommend the Altra One. I believe it is exactly what youre looking for. Youll feel completely at home in the footshape toe box, and the cushioning from the foam is non existant.
[dp3spab] (score 1, diepte 0) I was wearing Brooks Pure Connect/ Pure Flow for a couple years before switching back to Saucony Kinvaras (gained weight during pregnancy and wanted something with a little cushion). I think I'll switch back to the Brooks for my next pair, I like the minimal shoes, too. New Balance minimus were okay but didn't fit my foot as well (I do like how thin they are, though).
[dp54aw5] (score 1, diepte 0) I know this is late but how does one "forget their shoes"?
[dp5gs2e] (score 1, diepte 1 OP) It was cross country practice after school, I wore street shoes during school and had a pair of running shoes I would bring with me for practice. I just forgot them at home that morning.
[dp2eg18] (score 0, diepte 0) chucks

=== THREAD 1smgsdt ===
SUBREDDIT: r/army
DATUM: 2026-04-15  SCORE: 90  REACTIES: 45
TITEL: Invest in your feet
POST (source_id=post):
Seriously, stop buying the cheapest shit you can find and putting it on your feet. You're gonna be in for a lifetime of pain.

Get properly sized and good quality running shoes, replace them when theyre worn. Get properly sized boots and insoles for your own feet, wear your boots right. Get wool socks to wear with your boots, they're expensive but its worth the extra few dollars. Change your socks when they get wet. If you can do something barefoot or in sandals, do it. LET THOSE FUCKERS BREATH.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oge20g0] (score 117, diepte 0) >if you can do something barefoot or in sandals, do it. 


You almost had me OP. I was thinking this was a genuine PSA to help the troops, but then I got here and realized you’re just trying to lure us into unwittingly indulging your foot fetish. I’m onto you and you and won’t play into your kink. My boots are staying laced up tight from now on, lest you be lurking hoping to catch a glimpse of these little piggies.
[oge1t8u] (score 25, diepte 0) Let’s dm him pictures of our feet so he can make sure we’re FMC
[oge1ys6] (score 21, diepte 0) Okay Mr. Perfect Feet, since your feet are so perfectly maintained, why don’t you show us pictures of them?? 👀
[ogf5fek] (score 21, diepte 1) Lemme sniff dem tootsies boss
[oge1sej] (score 17, diepte 1) Need pics of your feet to gauge whether we should believe you.
[ogefbi7] (score 17, diepte 0) It took me 22 years to realize that a simple sock upgrade would give a huge QOL update for both PT and work. I was recommended darn tough socks and have finally stopped getting blisters when running long distances.

Also, you can get two pairs of molded insoles through your PCM/Tricare per year!

Heh. Better late than never I suppose.
[oge7flz] (score 11, diepte 0) How bout you invest in my feet huh? You sniffing what I’m farting, picking up what I’m putting down?
[oge5o9i] (score 10, diepte 1) Boy do I have a shocker for you.

Mind you theyre out of stock on.. REAL SIZES.. but yea

https://www.lemsshoes.com/products/mens-tactical-pro-tall-boot?variant=41066794549306&country=US
[ogf6671] (score 8, diepte 2) I’m scared. I need an adult.
[oge4csy] (score 7, diepte 0) I've found most Army boots have a relatively pointy toe, and the toe boxes are short, that is, the distance from the ball of the foot to the end of the foot is too short in Army boots.

Outside of the Belleville Mini-Mil, no one really makes an anatomically shaped boot for Army use.

[https://www.bellevilleboot.com/index.php?l=product\_detail&p=151](https://www.bellevilleboot.com/index.php?l=product_detail&p=151)
[oge189d] (score 5, diepte 0 OP) Anyone else got anything to add on the topic of feet?
[oge3vkb] (score 5, diepte 0) It is *always* worth investing in anything that separates you from the ground: shoes, mattresses (including an inflatable one for the field), tent, hammock, tires, chair, the list goes on
[ogev91v] (score 5, diepte 0) Show me those feet on OnlyJoes!
[ogew0g8] (score 5, diepte 1) OnlyToes would also be valid.
[ogfccdv] (score 4, diepte 1) Wait. I sent him feet pics so he can tell me what kind of shoes to wear. ….is he going to reply?
[ogeiwsg] (score 4, diepte 0) Just because of this post I’m gonna start putting cheaper shit on my feet.
[ogeubql] (score 4, diepte 0) If you wanted feet pics all you had to do was ask for the link man
[oge242s] (score 3, diepte 2 OP) You would be plenty disappointed. I only started taking care of them after I fucked them up
[ogf87jn] (score 3, diepte 2) Only after my ruck march
[ogfjrli] (score 3, diepte 1) I went from wearing issued boots for 6 years to finally splurging on some mini mils. Omg i was so mad at myself for not doing sooner I loved those suckers.
[ogf2eqa] (score 3, diepte 0) I wish I had people teach me how to take care of my feet when I joined. 22 years jammed into ill fitting footwear has left me with some messed up toes all jammed together misshaped toenails.
[ogfiegf] (score 3, diepte 0) The Mekong will eat a grunt's feet right off his legs.
[ogfpvlf] (score 3, diepte 1) Says the guy who ain't got no legs.
[oge5bc6] (score 2, diepte 3) Yea I get that. I broke two toes in basic and didn’t tell anyone because I didn’t want to be recycled. Sucked it up, did AIT (medic) then afterwards suffered for years before getting it looked at. 2/10 don’t recommend.
[ogflwr9] (score 2, diepte 1) +1 on wool socks. I only ever wore the USGI cotton socks, and cold weather was miserable. Even the cold weather boots didn't help me, and I never did find anything AR 670-1 compliant that would keep my feet warm enough. 

It wasn't until I started working construction that I realized wool socks were the shit.
[ogiy5vn] (score 2, diepte 2) Are you familiar with the Munson last?  It was developed after a study of Army foot problems circa 1910.  It was designed in response to the narrow, pointy toed shoes of the time and apparently worked pretty well.

It would be the standard last until around 1960, when it was replaced with a last developed at Ft Knox.  The Munson last was modified after WWII to remove the toe spring and give more room at the little toe.  I think it needed more sweep at the big toe, and a common complaint is the distance from the middle of the foot to the heel was too long, leading to sizing issues.

I'm just amazed the the Army used to spend so much time studying how to solve foot problems by making a better boot and just turned it over to industry to settle.  It could actually save on downtime due to injury and disability compensation if it would fund a better fitting boot.
[oge7ds0] (score 2, diepte 0) Does anyone remember the Good Feet store ads? Back pain? Look down at your feet! Knee pain? Look down at your feet! Wife doesn't love you anymore? Look down at your feet!

Seriously though, take care of your feet
[ogglwda] (score 2, diepte 1) Whaaaaaat. I didn't know this. Need to make an appointment then
[ogf5ceh] (score 2, diepte 0) Wish I’d changed out my running shoes a lot more back in my 20s when I was all into distance running. The knees are paying for it now.
[oge3sll] (score 1, diepte 3) What boots do you wear
[ogfl0t2] (score 1, diepte 1) Wide toe box, zero drop running shoes will change your life.
[ogopssl] (score 1, diepte 1) Go to one of those stores like Fleet Feet and get them to measure your feet. Bring your running shoes so they can look at the wear on the soles. These folks don’t get commissions so they spend like an hour per person helping you find the right shoes and insoles, test them in a run around the block, etc. It was amazing. 

Once I went in and told them I had a gift card to some online store but wanted their help finding shoes that I would then buy from somewhere else, and would that be ok with them since I didn’t want to waste their time. The guy said they get paid the same either way and were happy to help.
[ogkv6ix] (score 1, diepte 1) Hey troop uhhh… Gonna need you to come in and do your yearly physical. And yes… the duck walk will happen again, get them toes out for OP.
[oggxb23] (score 1, diepte 1) Yes narrow toe box, toe spring, too much cushion, changing your gait (the way you walk), Heel elevation all those features are in almost every single boot in the market. Why? Because in combat/field operations you need performance and speed not functionality and long term foot health. Our bodies didn’t adapt to walk on inches of foam on concrete, we used to run barefoot in the forests for miles, try running barefoot or even walking I doubt you make it far and that shows how weak our feet have gotten. The only boots authorized that are foot friendly that I know of are the mini mils, rebook zero and the Lems. 




I agree with letting your feet breathe after a long day I don’t understand how some people can wear the uniform all day then go into cowboy boots I need slides. 



Just google foot strength exercises on YouTube and you’ll have your mind blown.
[ogjhd7i] (score 1, diepte 3) I’ve heard of the study they did with WW1 soldiers complaining about how their feet were being distorted from the boots and being in the wet muddy trenches for so long. I remember in my basic so many of the issues people were having were from the basic issue boots and the PT shoes being so terrible. Family day I bought new boots immediately and I’ve never worn the basic issue ones since. I think a year ago I threw them on just to see what they feel like and the toe box was so cramped and tight
[ogeklkf] (score 1, diepte 0) Wide toe box. Seriously. It'll save you pain, infection, and toenail removal.

Altras are great wide toe box running shoes. Belleville MiniMils and Lems are good for toe boxes on boots. I love garmonts but they're quite narrow in the toes.
[ogem1a4] (score 1, diepte 0) And make sure your shoes have a wide toe box! Bunion surgery is embarrassing af and painful.
[ogemdpb] (score 1, diepte 0) Plus anything the army doesn't issue you and stuff you have to buy for work-related expenses can go on your tax return but also to add on to this I get it carrying an extra pair of boots sucks but get some light weight ones off of Amazon just check AR 670-1 compliant boots are authorized for US Army personnel, requiring 
8-inch, Coyote brown, rough-out leather boots with authorized soles and no mesh.
[ogezd4b] (score 1, diepte 0) Just swap out the insoles in your shoes and boots!!! And buy new socks!!!
[ogf42zh] (score 1, diepte 0) The Army book on fitting of Uniforms goes into great detail on how to properly measure feet. It is [TM 10-227](https://armypubs.army.mil/ProductMaps/PubForm/Details_Printer.aspx?PUB_ID=27606), Army Pubs used to let it be downloaded from the website but now you need to get it on AESIP (or google it). I actually have an imgur Gallery of the sections dedicated to the footwear linked [Here](https://imgur.com/a/fitting-of-army-combat-boots-aO98c).

I will also say, every Supply Room should have a set of Foot Measuring Devices. In Active Duty, this should likely be at BN or separate company supply room and in the Guard/Reserves be at every company. TM 10-227 has a list of NSN's for Men's, Women's and a combined Device. A Glove measuring device should also be present in supply rooms to ensure proper fit for not only normal tasks, but also to ensure proper fit for CBRN gear.
[ogj1wmh] (score 1, diepte 1) FIG 6-2 shows the problem with the shape of Army boots and shoes.  I have a theory that shoe lasts are made looking at people's hands, where the middle finger is generally the longest, versus the feet where the great toe is usually the longest.
[ogfj4g4] (score 1, diepte 0) Very true op bc You only get one pair
[ogfjcmv] (score 1, diepte 0) feet??😛😩
[ogfzvfo] (score 1, diepte 0) Are you the AI from DCC?
[ogiye4x] (score 1, diepte 0) Invest? How many shares of feet should I buy?

