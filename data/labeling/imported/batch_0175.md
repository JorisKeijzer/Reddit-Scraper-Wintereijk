# Label-batch batch_0175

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
Schrijf het resultaat naar `batch_0175.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1398qvu, 17my4r8, 17snprf, 19e6i09, 1kznpfj).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1398qvu ===
SUBREDDIT: r/pharmacy
DATUM: 2023-05-06  SCORE: 16  REACTIES: 57
TITEL: Shoes hell
POST (source_id=post):
My feet can't take it anymore.   I wear compression socks and they did the trick for a long time.   Anyone have any advice for a black dress shoe or plain black shoe that will remove some of this for pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jj20244] (score 29, diepte 1) As a customer I am not 100% convinced the pharmacists even have legs. You could be completely naked below the waist and I would not notice.
[jj1om6n] (score 23, diepte 0) Find a good podiatrist.
Then buy yourself some black Hokas.
And get recovery sandals to wear at home.

My feet are a disaster from 25+ years of pharmacy (although like an idiot I ran around in heels for years).
[jj1p8dr] (score 19, diepte 0) I wore dress shoes in school and then found a black shoe that was worn by postal workers and did that for a couple years. At $120 a pair and my feet still hurt, I decided that nobody cares what I wear except me who is standing on their feet for 8+ hours and now wear tennis shoes with my dress clothes. 

Nobody has said a word in 4+ years. If they try, I’ll tell them how many patients have said something: 0.
[jj1lwed] (score 18, diepte 2) Too much effort when you’re on your feet all day
[jj1u45s] (score 18, diepte 0) Just pull up a stool. I don't see anywhere in company policy that pharmacists must stand all day for 12 hours straight
[jj1khy4] (score 17, diepte 0) We are pharmacist, no one expects us to be in a suit. If you’re dressing up I’d still stick with sneakers or Hokas. Black pants and white sneakers looks good.
[jj20kww] (score 8, diepte 0) I got such bad plantar fasciitis when I was standing all day behind the counter that I had to rotate being casted and using air casts on both feet for 9 mos. I looked like a pirate. It was absolutely miserable. 

Never again will I just deal with it. I use New Balance 880 with inserts and I replace them every 8-10 weeks. No problems with the PF and my back feels so much better.
[jj1letp] (score 7, diepte 1 OP) I can wear scrubs.   I've just always worn kind of dressy clothes.   I like dressing up,  the old ladies dig that shit.
[jj1zjn5] (score 7, diepte 1) Seconded this recommendation. Hokas, Brooks, and Asics are all great; I wear Asics with insoles I got made at an awesome local running store, so (more) comfortable to stand all day, and then I use them when I lift at the gym, so dual purpose. Dress shoes are just too clunky and heavy after 12 hours.
[jj1lddl] (score 6, diepte 0) Brooks do it for me. They take a little getting used to, but go a long way…. And come in all black
[jj1pc2i] (score 6, diepte 0) Hoka one one bondi 8. They also have a professional style with non slip and leather version of the bondi. For dress shoes, I wear Cole Hans
[jj31jhd] (score 5, diepte 1) I wear the ugliest, most orthotic looking black Hokas and they are life changing.
[jj507jm] (score 5, diepte 1) My company has a policy against stools. So 10 hours on concrete floors and terribly designed work stations.
[jj1k72m] (score 4, diepte 0) Can you wear scrubs and sneakers
[jj3kldo] (score 4, diepte 1) I got a pair of Hoka Arahi 6 and some recovery slippers for home.  Haven’t had heel pain for a few months now. 🤩
[jj1pbpj] (score 4, diepte 0) Not a pharmacist but as a nurse I would die without my Hokas or ASICS. It’s barbaric to spend a whole day walking on concrete without them.
[jj2tg00] (score 4, diepte 0) Doc martens are the only "dress shoe" that I could ever wear for 8 hours that won't make my feet hurt. I suggest looking on their website and finding a pair that suits you - not all pairs are combat boots!
[jj1mdmg] (score 3, diepte 1 OP) Looks like they mostly make running or walking shoes.   That's what you talking about?
[jj1nxww] (score 3, diepte 0) I’d like to know also. Dress shoes preferred that are comfy.
[jj3rhua] (score 3, diepte 2) I saw a lot of recommendations for them, and my Adidas Kaptir 2.0 were worn out so it was time to get a new pair. I saw more and more pharmacists and techs wearing Hokas, so I went for it. I hated them for a while because they seem to force a different posture than I'm used to, and they have cushion that instead of stopping at the side of the shoe they kind of curve up it and my feet rubbed on it as well. My feet hurt when I wore them, but I stuck with them. After a while, they started to break in and I got used to it, so now as long as I don't wear socks that are too thin to allow rubbing on the side near the back where the cushion curves up, I don't have any issues wearing them. My feet don't feel as bad at the end of the day. I like them, but if you go for Hokas you might hate them to start like I did.
[jj2v8v6] (score 3, diepte 0) Find a nice looking pair of sneakers. They look good even when you dress up.
[jj3dq2l] (score 3, diepte 0) Ultraboosts: The Official Sneakers of Retail Pharmacists
[jj3e2uu] (score 3, diepte 1 OP) I'll check out out
[jj5mjjl] (score 3, diepte 0) I wear the Croc professional line (Neria Pro II are the ones I specifically wear) and they’re the only thing that works for my feet. I’m hospital, not retail, but I can be walking all over the place/standing making IVs/etc. all day with no issue.
[jj1jej6] (score 2, diepte 0) Do you have flat feet?
[jj2p3if] (score 2, diepte 2) Yea, they work well to give you support even when standing.
[jj43b30] (score 2, diepte 2) Asics are the best for me too.
[jj1q85g] (score 2, diepte 1 OP) I think I'm gonna give a pair of these ASICS a shot before I break down and spend the money on some Hokas.  Thanks for the recommendation.
[jj23e96] (score 2, diepte 2) Your welcome! Gel nimbus are my favorite. If you order some from last season they are cheaper.
[jj2scug] (score 2, diepte 1 OP) Alot of these Hoka recommendations
[jj2sf4d] (score 2, diepte 1 OP) Omg!
[jj21m25] (score 2, diepte 0) Wolf and Shepherd. They’re expensive but worth it, like walking on a cloud
[jj2qw2d] (score 2, diepte 0) In addition to investing in shoes, get a foot massager.
[jj2u4c4] (score 2, diepte 1 OP) Thanks.   I'm not really a shoe person,  I had no idea they made so many combat boots.  But they have some good looking shoes too that aren't crazy expensive.
[jj2vlw8] (score 2, diepte 0) I Caved in and bought $130 Danskos years ago and have not looked back. life changer.
[jj3rqud] (score 2, diepte 0) 10/10 recommend all black adidas ultraboosts. They’re a god send for people on their feet all day. 

Dress shoes check out the Cole Haan lineup
[jj5m7zi] (score 2, diepte 1 OP) Maybe I'll grab some of those insoles.  I'm thinking maybe I'll start switching back and forth between shoes.
[jj61bx5] (score 2, diepte 1 OP) Nice.  All I need is 11 hours.
[jj8kged] (score 2, diepte 0) I always wore Danskos when I was in retail.
[jj1jlwp] (score 1, diepte 1 OP) No
[jj41g0h] (score 1, diepte 3) I can second this, Brooks Beast are the best work shoes I’ve ever had
[jj1smrv] (score 1, diepte 0) Female?  Try Munro shoe with a custom orthotic. Many widths.
[jj22xhu] (score 1, diepte 0) I wear Pontos and haven’t had much feet problems since buying them. They’re dressier but feel like a sneaker. Highly recommend! I do find that they run a 1/2 size small.
[jj2pjzi] (score 1, diepte 0) I used to wear Dansko Walkers. Have a mix of standing and sitting now so I don’t need them anymore.
[jj37j82] (score 1, diepte 0) Nike air max, I work retail and if I gotta stand for 12 hours I’m wearing a shoe that works for me, if I’m going to a meeting or event I’ll dress the part there.
[jj3jqkc] (score 1, diepte 0) Look into zero-drop, foot-shaped (wide toe box) shoes with some cushioning. Altra is one great brand. Topo, Lems, Flux are some others. Also try rolling your feet over a tennis ball after shifts…so much ahhhhh. Katy Bowman has a great book on foot pain, and Petra Fisher has a foot strengthening e-mail course that I think is free. This job is hard on feet, no doubt, but good footwear and some tlc via simple exercises help a lot!
[jj41wzo] (score 1, diepte 0) Proper goodyear welted (Allen Edmund etc) shoes with podiatrist fitted inserts if dress shoes needed.
[jj54r1p] (score 1, diepte 0) I love Softwalk clogs.  They’re super soft and supportive.
[jj5lyfb] (score 1, diepte 0) I wear a normal dressy shoes but I use Dr. scholl’s float on air foot insoles .. heaven .. I don’t feel anything .. also make sure you use the anti fatigue mats on the floor and don’t over straighten your knees to the back coz some people do and it’s so harmful ..
[jj615vw] (score 1, diepte 0) Doc Martens. I’m in retail and I can do a 12-13 hr shift without any feet issues.
[jj8vmna] (score 1, diepte 0) I wear Nike Roshe Runs. They’re great. Give ‘em a try
[jj9dd04] (score 1, diepte 0) Crocs give me zero pain during the day and the least amount of pain after the long day. Hokas are second best for me and feel fine all day with them but a bit of pain after the long day. My biggest issues are plantar fasciitis, weak ankles,  and I'll get pain around top and sides of my feet. Crocs put the least amount of pressure on any part of my foot, and hokas are better for my ankles. So I wear one for a day or two then alternate the next day or two. Keep emergency hoka "recovery" slip ons (just very light plush shoe) in my bag in case of foot pain or wet/dirty shoes, and keep ankle compression thingy in my bag in case of ankle pain. Have had to use each of them and was so very happy I had them available. Work 12 hour days on my feet running back and forth for hours with minimal breaks sometimes.
[jj9dufq] (score 1, diepte 1 OP) What are these ankle things?  I wear compression socks that go almost knee high.
[jj9p0bo] (score 1, diepte 2) Ankle Brace Compression Support Sleeve (1 Pair) - BEST Ankle Compression Socks for Plantar Fasciitis, Arch Support, Foot & Ankle Swelling, Achilles Tendon, Joint Pain, Injury Recovery, Heel Spurs https://a.co/d/aggVuzb I have old ankle injuries that act up and make my ankles swell sometimes.
[jjaje3o] (score 1, diepte 0) Clark's, it's all I wear!
[jjc0beo] (score 1, diepte 0) My hokas get worn out quick… idk if I’d recommend them like everyone else here, although when I first got them they were great. 

I’m curious is anyone here knows of a shoe that also lasts a long time?

=== THREAD 17my4r8 ===
SUBREDDIT: r/cna
DATUM: 2023-11-03  SCORE: 15  REACTIES: 57
TITEL: Shoe recs please!
POST (source_id=post):
I am curious what shoes and/or insoles people wear? I currently wear my Under Armour trainers, which are great for the gym but not for being on my feet for 8-12 hours. I have high arches and a previous lower back injury that still causes some pain. Budget is ~$200. Tyi!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k7o3j5c] (score 10, diepte 0) Adidas ultraboost have never failed me. Once they’re broken in my feet are never sore
[k7o5ao2] (score 8, diepte 0) The nurses on my medsurg floor overwhelmingly wore Asics, the only shoe I wear for work. Be sure to wear good quality compression socks, too!
[k7pkpd7] (score 8, diepte 1) Compression socks are life!!!
[k7oce84] (score 6, diepte 0) Not a CNA, but I work 12+ hooves on my feet in a factory with concrete floors. 

What works for me: Keens Targhee and superfeet green insoles. Green is for high arches- they have lots of different styles. I have a narrow heel but a wide forefoot (bunions) and use the “extra” lace hole near the top of the tongue to cinch the heel so my foot doesn’t move around and cause blisters.
[k7o2tpp] (score 4, diepte 0) I hear great things about crocs work style ones!
[k7oe2nk] (score 4, diepte 0) I just got the HOKA bondai 8’s and I love them before these I always swore by ASICS
[k7ofw1f] (score 4, diepte 0) Sketchers!
[k7pmqnq] (score 3, diepte 1) I wear ‘em cause they’re comfy and great for giving resident showers. I have to apply anti fungus foot powder like crazy if I wear cloth-shoes.
[k7oc0hr] (score 2, diepte 0) Brooks
[k7qv3sp] (score 2, diepte 1) Brooks Ghost
[k7t05cx] (score 2, diepte 1) 100000% 
I’ve never had any foot pain AT ALL🙌🏻 since I started working as a PCT in a hospital, on my feet for literally 12 hours a day. I’ve only ever worn HOKA bondai 8s  

I don’t love how wide they are, but I’m not complaining because I don’t feel a thing all day. It’s like walking on clouds
[k7oep3j] (score 2, diepte 0) I stick with skechers memory foam cuz they're so light, but I've heard heavier people say there's not enough support 🤷‍♀️
[k7pi3ds] (score 2, diepte 0) Crocs without holes!
[k7prf3h] (score 2, diepte 0) Asics are super comfy and come in wide width for my big feet LOL. I recently bought compression socks and it's a game changer!! I pair them with removable gel insoles (cheap ones you can buy at CVS) and it's great!
[k7qmqe0] (score 2, diepte 0) Sketchers online. There is a whole line of either arch support or double thick bottoms.
[k7rqymt] (score 2, diepte 0) Dansko clogs. A little heavy but great arch support, plus waterproof and slip resistant. I honestly know I need a new pair only when the slip resistant treads wear down.
[k7o8jgb] (score 1, diepte 0) I’m currently wearing a pair of on running shoes that I found on sale in a wide width. I use power step insoles that I purchased on Amazon. I also wear compression socks and I put a little jelly spacer between my big and second toe because I think a bunion is in my future. This job is killer on the feet. 😅
[k7su84q] (score 1, diepte 1) Brooks ghost
[k7opc54] (score 1, diepte 0) Hoka or Brooks. Even crocs sometimes.
[k7os0zn] (score 1, diepte 0) Asics or brooks. Sketchers walking shoes because they're often washable. That came in handy a lot.
[k7oyq3q] (score 1, diepte 0) Kuru footwear
[k7p0jx1] (score 1, diepte 0) Hoka Bondi SR
[k7p2o41] (score 1, diepte 0) I wear Brooks running shoes, they have a little test to follow so that they can assess which shoes are right for you and I’ve also heard great things about Hoka shoes
[k7pe11v] (score 1, diepte 0) Sketchers, Danskos, or Crocs (even the generic AirWalk versions). Get a Dr. Scholls or ProFoot insert. Also compression socks will help.
[k7pj4bx] (score 1, diepte 0) Brooks! I got a pair of glycerin and haven’t looked back. It was a hell of an investment, but every penny of the $170 I spent (including tax) has been worth it.
[k7pk8mp] (score 1, diepte 0) Hoka
[k7q1zyf] (score 1, diepte 0) HOKAs
[k7q28x3] (score 1, diepte 0) I wear regular Nike’s with Dr. Scholls insoles but I really wanna get a pair of Brooks Ghost shoes. My dad works in the ER wears them and several other people I know who work in healthcare wear them and they all say they’re amazing but can be a bit on the pricier side just depending on where you get them (the pair sitting in my Amazon wishlist is only about $85)
[k7q31vp] (score 1, diepte 0) Crocs without holes. Waterproof for resident showers and extremely comfortable. One thing I will say is there isn’t a ton of ventilation so make sure you have really good socks on and you may want to powder your shoes/feet/socks.
[k7q3942] (score 1, diepte 0) Crocs
[k7q8wj1] (score 1, diepte 0) I have level 4 bunion Deformities on both feet and a high arch. The only shoes I can wear are
Sketchers for high arches. I can’t praise sketchers enough!
[k7q9xnm] (score 1, diepte 0) Hoka!
[k7qravl] (score 1, diepte 0) I honestly wear crocs on my 12hr shifts. If I’m picking up a 4 whatever paid off nike or adidas I grab from the closet.
[k7quoqh] (score 1, diepte 0) Just bought me a new pair of work clogs from DSW shoes on the app. Super comfey they are Easy works by Easy street one, have built in cusion, slip proof bottoms, they slip-on, water proof (outside), anti microbial, and fun decorations on them! I just had a pair of Springstep work clogs also same but sold out of the pair I wanted. They so have a pricer place Alegrias, and Klogs both confey and have the same benifits as the ones I bought. I looks for thrse kinds I've have 5 pairs and swear by them.
[k7r789b] (score 1, diepte 0) i wear hoka rincons and hoka gaviota interchangeably
[k7r8mvx] (score 1, diepte 0) Hoka, there's a reason you see so many nursing staff wearing them
[k7zmixm] (score 1, diepte 1) Plus, They can afford them 😆 but fr....
[k7r9kco] (score 1, diepte 0) I love my ASICS, and I pair them with compression socks. I have no leg or foot pain after my 12.5 hr shifts.
[k7rcikt] (score 1, diepte 0) Sketchers with compression socks
[k7rcxrq] (score 1, diepte 0) Honestly I wear regular old crocs and never experience feet/leg pain, even wearing them on long shifts. I would definitely recommend some without holes tho because I’ve had some unpleasant fluid spill onto mine before lol. I do have have do get new ones quite often tho because the bottoms on mine wear down quick.
[k7rnpss] (score 1, diepte 0) Asics Gel Nimbus
[k86801v] (score 1, diepte 1) Love my danskos....even the tennis shoe types work great
[k7sg1wi] (score 1, diepte 0) Nike Pegasus, or Vomero if Peg’s are N/A.
[k7t1vfu] (score 1, diepte 0) Sketchers delight are my go to also Hey Dudes shoes are so comfy.
[k7t4kk6] (score 1, diepte 0) Brooks.
[k7u2msw] (score 1, diepte 0) Everyone says hokas but they hurt my feet I wear new balance 880 fresh foams we all are different it’s tough to find the right ones fleet feet has a 30 day return policy
[k7uihfc] (score 1, diepte 0) Cloves! I cannot recommend this brand enough. They're amazing. I've tried so many different shoes and these are the only ones that leave me without foot/knee/back pain even after being on my feet for 12+ hours.
[k7uqraz] (score 1, diepte 0) Hokas all the way!!!! And compression socks. My feet have never hurt after a 12
[k7uyedj] (score 1, diepte 0) I fell into the hoka train and I do not regret it. First time my feet, calves, and back do not hurt. I have the rincons and I love them
[k8i0cfe] (score 1, diepte 0) On clouds!

=== THREAD 17snprf ===
SUBREDDIT: r/ems
DATUM: 2023-11-11  SCORE: 18  REACTIES: 57
TITEL: How do you stop your feet from stinking after your shift?
POST (source_id=post):
After a full shift my foot smell is capable of killing a full grown moose. I think it’s from wearing boots all day. What can I do?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k8qzv3c] (score 63, diepte 0) Wool socks
[k8r11ik] (score 24, diepte 0) Unlined boots

2 pairs, never wear the same pair two days in a row

moisture-wicking, thin inner sock - cushioning, thicker outer sock
[k8r3cqh] (score 19, diepte 0) Boot dryer. Bonus for winter time toasty toes first thing in the morning.
[k8r8d6u] (score 19, diepte 0) I scrub my feet with a pumice stone in the shower. Dead layers of skin hold onto the stinky bacteria fed by sweat, and as a result my feet basically have no odor now. Plus my wife appreciates my hoofs much smoother when it's snuggle time
[k8s1mr0] (score 14, diepte 1) Honestly this is it. Shower regularly (including cleaning your feet), wool socks (which you wash between each shift), and airing your boots out between shifts.
[k8r47kq] (score 10, diepte 0) Foot antiperspirant. Works the same as pit deodorant. Blocks the sweat glands and thus the sweat. Should help you out.
[k8r5lar] (score 9, diepte 1) Lume deodorant is designed for feet and other stinky body parts
[k8r26ez] (score 7, diepte 1) And change your socks mid-shift.
[k8sjkcr] (score 6, diepte 0) I microwave my feet for 2 minutes on high. After that they don’t smell of work but they smell like a steak.
[k8r9h6g] (score 5, diepte 0) I use foot powder in my boots after every shift. It's there when I start the next shift. I leave it in. Seems to work.

Before that my feet were a 2 week DOA gnarly
[k8ucj52] (score 5, diepte 0) Go to Amazon dot com. Search “nail debrider.” Buy whichever one you want. Shower/wash your feet. Use the debrider on the callouses of your feel while they’re still soft. This removes a lot of dead skin that holds moisture, which is where all the fungus and bacteria grow. 

I also air my feet out any chance I get.
[k8u9glt] (score 4, diepte 2) I do all this and my feet still stink by mid shift :/
[k8r0sf3] (score 4, diepte 1 OP) Obviously I do. The odor comes from the chemical breakdown of sweat. Washing before shift doesn’t prevent that
[k8t6zg8] (score 4, diepte 1) i collect skin flakes from the stretcher so i can add extra seasoning when i get home.
[k8s9hd9] (score 3, diepte 1) have been rocking copper infused marino blend with outstanding results
[k8r0mo3] (score 3, diepte 0) Wash your feet?
[k8r1n4d] (score 3, diepte 0) I put those charcoal inserts in my boots when I'm not wearing them, that helps a bit. 

On a busy shift I'll change socks half way through sometimes.
[k8rtgk7] (score 3, diepte 0) Ditch the all leather boots and get something that breathes. My Danners made my feet smell like jungle rot. Switched to Under Armor and now I can eat with my feet and my partner doesn’t even care.
[k8s2p4z] (score 3, diepte 0) Darn Tough socks and Haix boots
[k8r158m] (score 2, diepte 0) Might be your actual shoes/boots. They sell some shoe freshening shit at the pharmacy. Also change your socks at least every 12 hours. I usually wash my feet once every 12 hours too so they don't smell like literal death when I take my shoes off
[k8r9pa3] (score 2, diepte 0) I've known medics who don't wear their boots between calls to prevent that, couldn't tell you if that worked or not.
[k8vqxk6] (score 2, diepte 2) Worked with a guy who had hi-vis crocs for around the fire house. We responded to an accident on the expressway. He forgot to change the crocs. The supervisor was not pleased, even tho hi-vis is great road way safety
[k8vvy2z] (score 2, diepte 3) Knowing him, probably not.
[k8rdqrf] (score 2, diepte 0) I had this issue and figured it was my boots. I ended up switching to Smart Wool socks exclusively and stinky boots stopped.  Their pricy but so worth it. Skip everything else. I tried it. Get better socks.
[k8w4j2h] (score 2, diepte 1) Smart wool for the win! And you can find them on ebay for way cheaper.
[k8tefub] (score 2, diepte 1) Haix are legit.
[k8sxgrs] (score 2, diepte 0) 1) two pair of boots. Rotate them every shift so they can dry out between wearings. 
2) foot powder every day
[k8te93h] (score 2, diepte 0) Good boots that breath and taking care of them. Dirty boots don't breath. Using kiwi polish can reduce the leather's ability to breath.

Good socks.
[k8tgeji] (score 2, diepte 0) Replacement feet…change them daily
[k8tjx26] (score 2, diepte 0) Wool socks and station shoes so you can give your boots a break
[k8tjzdq] (score 2, diepte 0) Foot powder 
A good scrub with exfoliation when showering. I like sugar scrubs that come in a little tub. Then dry thoroughly. Add some foot cream if you like.
Change of socks.
Air the boots out. Change insoles if they are removable.
[k8vwbp1] (score 2, diepte 0) Just get rid of the stinky feet
[k8wdda9] (score 1, diepte 3) Multiple pairs of wool socks and antiperspirant spray for your feet.
[k8r3s9m] (score 1, diepte 1) Shortens boot life, but worth it.
[k8sebk0] (score 1, diepte 1) Can you recommend one? It's been on my list for a while but haven't picked one up yet
[k9vt4fz] (score 1, diepte 2) [Moose Savers](https://www.llbean.com/llb/shop/33564?productId=452651&attrValue_0=Black&sku=0UW0510000&pla1=0&qs=3155276&gad_source=1&gclid=CjwKCAiAgeeqBhBAEiwAoDDhn_NT3ZXDJYLZbBMsOapRF6Jd9uZpEdhm4F9Qdm3MtwdAeHzy3q5FMBoCcboQAvD_BwE&gclsrc=aw.ds)
[k8r7clc] (score 1, diepte 0) https://a.co/d/hwlkpXm

This works for me. After spraying open the boots up for as much airflow as possible
[k8teeaa] (score 1, diepte 1) I've seen those same medics walk into calls wearing house slippers.
[k8teyzg] (score 1, diepte 2) I knew a female medic who came in to work barefooted and left barefooted, she just hated wearing anything that covered her feet.
[k8vvodj] (score 1, diepte 2) On accident I’m assuming?
[k8rd6lf] (score 1, diepte 0) Boot dryer!
[k8reqxb] (score 1, diepte 0) Your python boot is too tight
[k8ro1py] (score 1, diepte 0) I swear by bamboo Redback socks. They’re the only ones I wear
[k8roo5c] (score 1, diepte 0) i always air my feet out mid shift...
[k8rzz83] (score 1, diepte 0) Foot odor is because of fungal growth, stopping it takes a few steps. 

Get a boot dryer, and use it daily. The dark, warm, moist environment in your boots promotes the growth of all sorts of stuff. 

Use an antifungal spray for a good long while

Change socks midnshift. 

I use to have brutal foot odor as well, using these steps that has gone away :)  the boot dryer is the best part, it makes boots feel brand new. I never realized just how disgusting and damp mine always were.
[k8s2or1] (score 1, diepte 0) I take my shoes off frequently cause my feet sweat lol wash your feet in the shower! Like with soap! And actually bend down and wash them don’t just let the water rinse them off, stinky feet is usually caused by bacteria.
[k8tiugc] (score 1, diepte 1) This is my combo too, works wonders.
[k903qwl] (score 1, diepte 1) Darn Tough also offers first responder discounts!
[k8sgre6] (score 1, diepte 0) I put odor powder in my boots at night, and use lume on my feet before shift. Works great for me!
[k8ukvec] (score 1, diepte 0) I recommend boot spray. I typically grab it from the shoe section or the pharmacy section of a store. Lysol also works. My favorite boot spray is only available wholesale through SVST but if you work near ski areas you could probably order it through a ski shop.

I used to use boot powder religiously until after several months noticed my boots were just kind of filling up with the stuff.
[k8v2m30] (score 1, diepte 0) Spray your boots with [Funk Away.](https://www.amazon.com/FunkAway-Eliminating-Eliminator-Satisfaction-Guaranteed/dp/B071FGL83N/ref=asc_df_B071FGL83N/?tag=hyprod-20&linkCode=df0&hvadid=309832782859&hvpos=&hvnetw=g&hvrand=8500380029648036478&hvpone=&hvptwo=&hvqmt=&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9021214&hvtargid=pla-568057238056&psc=1&mcid=697fce7e07ec3d90867d565afdda4f4b&tag=&ref=&adgrpid=70155173188&hvpone=&hvptwo=&hvadid=309832782859&hvpos=&hvnetw=g&hvrand=8500380029648036478&hvqmt=&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9021214&hvtargid=pla-568057238056)
[k8vhy3v] (score 1, diepte 0) Carpe on the feet keeps them from sweating. Lume keeps the bacteria down. Changing your socks every 4-6 hours helps keep things dry. Have 2 pair of work boots and alternate the shifts you wear them.
[k8vjkni] (score 1, diepte 0) How long are your shifts?
[k8vo9cl] (score 1, diepte 0) Buy good boots like Rocky’s!  Or add those order eating sole pieces
[k8vug4h] (score 1, diepte 0) Throw the boots away, there’s no saving them unfortunately:/ 
Don’t wear multiple shoes without also changing socks . You can better isolate the stink to one shoe by buy a PEET boot drier, they kick  ass
I delivered mail for 9 years went thru tons of shoes before I figured out a way to not have smelly feet.
[k8vvfen] (score 1, diepte 0) I just don’t interact with anyone before I shower after getting off shift and am not close enough to anyone without shoes on shift that they would notice/care. When is this becoming a problem for you?
[k8w73xi] (score 1, diepte 0) We work 24s so I always pack an extra pair of socks and usually have time for a shower.
[k8x0alt] (score 1, diepte 0) Shower
[k8yud2n] (score 1, diepte 0) As moisterOyster said. Get some CVS brand foot powder. At the end of your shift put a little in your boot and for your next shift put them on the boots on. Repeat. Always at the end of shift.  It will take some time, like a week, for the smell to go away completely.
[k95haff] (score 1, diepte 0) take a shower
[k9vt0qc] (score 1, diepte 0) [Moose Savers](https://www.llbean.com/llb/shop/33564?productId=452651&attrValue_0=Black&sku=0UW0510000&pla1=0&qs=3155276&gad_source=1&gclid=CjwKCAiAgeeqBhBAEiwAoDDhn_NT3ZXDJYLZbBMsOapRF6Jd9uZpEdhm4F9Qdm3MtwdAeHzy3q5FMBoCcboQAvD_BwE&gclsrc=aw.ds)
[k8tdnvu] (score -4, diepte 0) Have you tried showering?

=== THREAD 19e6i09 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-01-24  SCORE: 39  REACTIES: 57
TITEL: My feet hurt. What insoles do you swear by?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kjamr64] (score 65, diepte 0) If you're pulling 60+ hour weeks on your feet, it might be worth it to consult with a podiatrist and get some custom ones. It'll probably save you some joint/back issues down the road too.
[kjaslv3] (score 17, diepte 1) This. 
Also make sure you have good shoes and not just good insoles.
[kjao9oc] (score 13, diepte 0) if it's your feet that hurt I get the dr Scholl's plantar fasciitis insoles and those help keep my feet from hurting. i also have hella flat feet so ymmv, worth a shot though if you haven't tried them. my back still feels like shit but my feet never hurt
[kjcfqpr] (score 12, diepte 1) also a lot of people actualy have "abnormal" build of their feet due to what ever reason like bad shoes at one point in your life they will make u the best god damn soles ever no more pain standing long days. they are kinda expensive i paid 280 euros for my set and they only last about a year but it saves me coming home in pain.
[kjaz576] (score 7, diepte 0) Skechers work shoes are great, especially if you have wide feet.
[kjb40vw] (score 7, diepte 0) My berks work for me but I’m not pulling hours like you. Think customs like others have suggested would be better in the long run.
[kjaojo2] (score 5, diepte 1) they are like 12 bucks on amazon so even if they don't work for u it's not like you just dropped 220 on some crazy customs that aren't fixing the problem
[kjasroo] (score 5, diepte 0) Get custom ones made, they can correct a lot of issues beyond just offer support. 

Footlevelers.com find a provider, they scan your feet. It’s super easy.
[kjckdr6] (score 4, diepte 2) Worth the cost, no doubt
[kjba7m1] (score 4, diepte 1) I swear that said footlovers.com
[kjatrki] (score 4, diepte 0) Superfeet green 100%. They are way firmer and will not feel cushy the way dr scholls do, but that’s not what you want. They’re supportive and have been great for me in over a decade of full time work on my feet (bartender). 

As others have said, see a podiatrist if you can though for a custom solution, particularly if you have any serious pain already.
[kjb03n7] (score 4, diepte 0) Get some light compression socks as well!
[kjc9892] (score 3, diepte 1) "that guy wasted a lot of time at school, I would have bought that shit from a Mr. Scholl"
[kjb5g4z] (score 3, diepte 0) I have plantar fasciitis... I'm a km. Stand in the window about 10hrs a day. I use the easy feet 230lb plus insoles off amazon. They're just high arch. No padding and like $30. Ditched the clogs for new balance shoes for crews. They reek but my feet are so much better
[kjbvg1k] (score 2, diepte 2) Crazy custom ones *do* fix the problem. 

Unless you buy them from some shoddy shop.

I'm flat foot and my calfs are rock fucking solid because they are compensating for my feet not having the correct angle. I wasn't aware of this until I went to a certified podiatrist. In Norway you also get partially refunded the cost of these if the problem is considerable.

I told the podiatrist I was working as a cook and he added extra padding to the heel.
[kjcfvso] (score 2, diepte 2) >220 on some crazy customs that aren't fixing the problem.

like the other dude said go to a actual podiatrist and get your feet scanned.
[kjav3it] (score 2, diepte 0) This really depends on the arch of your feet and how you walk/ stand. Shoes in general are super important not just insoles. You need something that’s gonna mold well with that part of your foot. The flatter the arch, the flatter the shoe/ insole and vice versa. Since you’re on your feet all day I’d get as close to custom as possible. If you can’t do custom, at the very least find out about your arch and such, get recommendations from there.
[kjax4xu] (score 2, diepte 0) Sika clogs. Insoles are made of balsa wood and will mold to your feet after a few shifts. They provide *excellent* support. Stop buying anything else.
[kjax6ei] (score 2, diepte 0) I’ve been using Spenco and love them but haven’t explored other brands yet
[kjb2l9d] (score 2, diepte 1) The little bit of memory foam is nice.
[kjb1goq] (score 2, diepte 0) I used to wear some insoles in my shoes that weren’t just part of the shoe, they ended up doing some damage after a few weeks and I took them out. Never again
[kjb2e5l] (score 2, diepte 0) PowerStep. I get mine from a local orthopedic shoe store since I don’t  wanna order from Amazon. They’re $80 but worth it considering I get great support.
[kjb2sqx] (score 2, diepte 0) Oh what! I get chewd out if i got .001 over fucking 38 hrs
[kjb793j] (score 2, diepte 0) I've always used some variety of the scholls heavy duty insoles. The full plastic ones are a bit too rigid but the gel ones are great. Also like other people have said, good shoes are a must. I swear by [these shoes by Snibbs](https://snibbs.co/collections/spacecloud-premium), they advertise mostly to health care but are amazing kitchen shoes. The premium are great just for the waterproof shell. Don't want anything that can let liquid in. I spill too much
[kpn1nwj] (score 2, diepte 1 OP) This is the second recommendation for these bad boys, I’m definitely considering them. Thank you!
[kjd98n7] (score 1, diepte 1) Check out inStryde insoles. They're expensive, but custom and the best I've used by far. https://getinstryde.com/
[kpmypn7] (score 1, diepte 1 OP) I think you’re right. There’s a place in town that does full feet scans, I’m going to make an appointment there.
[kpmza1p] (score 1, diepte 1 OP) There’s a place in my town that does full feet scans, I’m gonna see what’s up! I know little about my feet, so starting there seems good. Thank you for the advice!
[kpmzc2x] (score 1, diepte 1 OP) Never heard of these and looking into them - thank you!
[kjaylw3] (score 1, diepte 0) Not really a favorite chef of mine and also not an insole, but the shoes Emril Lagasse designed are like walking on a friggin pillow. A tight snug soft pillow wrapped around both feet.
[kpmz3x8] (score 1, diepte 1 OP) Just looked into them, never heard of them before. Thank you! With insole/better shoe/light compression socks, I think I’ll be golden
[kpmzgef] (score 1, diepte 1 OP) Were they customs? This is definitely a concern
[kpmzkic] (score 1, diepte 1 OP) $80 isn’t bad for a dependable work shoe, honestly. I’ll look into them, thank you!
[kjb2f7s] (score 1, diepte 0) We don't just hand out sympathy with a half-assed time card! Lol


Get some rest!
[kpmyxdg] (score 1, diepte 1 OP) I wear doc martins, but I’ve worn them down so much. Better shoes with customs seems to be the way
[kpmzw9p] (score 1, diepte 1 OP) Waterproof is also oil proof, and I definitely need that. Thank you for the suggestion, out of the ones I’ve looked at these and their reviews look great
[kjb9qz7] (score 1, diepte 0) I rock some GW hokkas with a good pair of insoles
[kjbf2al] (score 1, diepte 0) Typical working hour in this industry. Truly is Amazing hardwork for those who have work in this industry for many many years.
[kjbf3vn] (score 1, diepte 0) I use super feet copper. There are many different lines and thicknesses. I wear a size 11.5 normal shoe and the insole that fit my foot arch was the "size 14" so try several sizes to find the one that fits your foot shape. They last me about 12 months.
[kjbjsqc] (score 1, diepte 0) I used to buy Dr Scholls regularly. There was a pressure pad at Walmart that I stood on and it told me which number I needed. Made a huge difference but I probably bought a new pair every 6 months because of how frequently I was standing lol
[kjbqr91] (score 1, diepte 0) I remember my first part-time gig, buddy
[kjbsa4w] (score 1, diepte 0) Wear high cut boots too, helps your ankles
[kpn055a] (score 1, diepte 1 OP) That’s why I love my docs, they’re just wearing out a bit
[kjbw3hf] (score 1, diepte 0) It’s not what you wear on your feet at work that matters, but out of work: I have awesome foot health and I attribute a LOT of it to the company Vibram. They’re the ones who make those weird looking toe shoe gloves. I used to wear those for about 5 years straight, now I wear their other shoes/boots without the individual toes (albeit I still wear toe socks which helps wick away moisture between your toes and avoids blisters from forming). Their shoes are amazing because the soles are VERY THIN, not thick like a lot of other shoes. 

The reason this is amazing is because the thin sole helps you worn out your own foot muscles so you literally get stronger by walking in them. Humans did not evolve over thousands of years wearing super thick shoes, and the thickness gives us extra height, extra height gives our legs a longer stride, which can in turn damage our feet/leg muscles over time. 

By wearing thinner sole/shorter shoes outside of work, it will help strengthen your feet far more than insoles will help your feet. I don’t even wear insoles anymore and can do 10 hours on my feet no problem, I literally NEVER sit down at work and my feet rarely if ever hurt me. Been in restaurants for nearly 20 years and can’t recommend actual foot care enough.
[kpn10c0] (score 1, diepte 1 OP) Interesting advice for sure, but to be completely honest with you, I absolutely detest those toe shoes and toe socks are unbearable and unwearable for me. Hate that feeling of my toes being wrapped like that. But the foot muscle aspect is interesting, and as someone interested in evolutionary studies, I’m definitely going to look further into this. Thanks!
[kjbx8ea] (score 1, diepte 0) YouTube small foot exercises. Just like yoga, get some range of motion in everyday. 

It is my current challenge. 

Besides those exercises, I rotate through multiple pairs of shoes. It helps a lot !
[kpn1bj8] (score 1, diepte 1 OP) I didn’t even THINK about this. It’s so obvious and smart. I have the little rubber massage ball, but should incorporate little foot exercises into my routine. I was a dancer for a decade as a kid, it’ll be nostalgic
[kjbz4d7] (score 1, diepte 0) Helly Hansen heavy duty.
[kjbzm6q] (score 1, diepte 0) No insoles just a nice pair of Hoka running shoes. Trust me
[kjc5dv2] (score 1, diepte 0) I like combat boots the best
When you break em in they're super comfy
People usually complain but I don't work in fine dining anymore so I don't hafta be fancy n if you do a good job people look the other way
[kpn0aa4] (score 1, diepte 1 OP) Haha I’ve been wearing my doc martins to work for like a year now! I love them as work shoes, but they’ve worn down so much and I have to retire them soon
[kjcmehw] (score 1, diepte 0) Rockroosters memo anti fatigue pu insoles are great I can be on my feet 12+ hours all week with no pain
[kjcoth9] (score 1, diepte 0) I use upsteps, a bit pricey but if you can get them during the holidays that’s when you can save the money
[kjcr7qo] (score 1, diepte 0) Docs and Vans for the Makers are my go-tos. I’m not working these hours anymore but we have concrete floors, and it was brutal for a while there.
[kpn0hkw] (score 1, diepte 1 OP) Amen to the docs! That’s what I have now, but they’re in need of replacing. Not sure if I should do new docs with customs or one of the other more specified work shoes
[kjcr97h] (score 1, diepte 0) Docs and Vans for the Makers are my go-tos. I’m not working these hours anymore but we have concrete floors, and it was brutal for a while there.
[kjcxv6i] (score 1, diepte 0) Non of that gel shit. Get foam insoles. Finally make sure you take your vitamins with food.
[kpn1f76] (score 1, diepte 1 OP) I take a multivitamin daily. Anything additional you would recommend?
[kpokmgt] (score 1, diepte 2) A good diet and solid sleep is recommended.  Always have fruits with your meals you might need extra vitamins if you're stressed so a b-complex might be good on a lunch break. No junk food.

Also it can help to see a doctor on how your iron levels are. 

Finally when you on break breath the outside air. Mentally get that oxygen.
[kjd6fug] (score 1, diepte 0) Birkenstocks my man and replace the inner sole regularly.
[kjd9345] (score 1, diepte 0) They're expensive, but inStryde insoles are the best I've ever used by far. https://getinstryde.com/
[kjdk0na] (score 1, diepte 0) Stay away from running shoes, look for WALKING shoes

Running shoes have to be firm do you don’t roll your ankles on high impact landings, but walking shoes are for standing and walking, low/no impact, and so have much better support and can have cushion and soft soles and lots of comfortable stuff that is impractical for running shoes

You can apply a no slip coating to any shoe, they sell like a spray, if you find a really nice one that doesn’t have a kitchen model
[kpn1i9v] (score 1, diepte 1 OP) This is excellent advice, thank you!
[kjdqj45] (score 1, diepte 0) All these insole recommendations meanwhile I’m rocking worn down shoes for crews held together by super glue on the bottom. My feet are numb to pain at this point
[kjeq579] (score 1, diepte 0) [Power steps](https://www.amazon.com/dp/B000V0BKDK?ref=ppx_pop_mob_ap_share). I have flat feet, I run every day, and I’m on my feet 40-60 hrs a week. I’m on probably my third pair in 10ish years.
[kjetmfb] (score 1, diepte 0) Doc Martens Airwair. I got nylon woven instead of leather because I was working in a kitchen at the time and they are going strong 8 years later with daily wear. I can't recommend them enough. Even though I get a fancy rolly chair at my cushy desk job now, I still wear them every day. I swear by them.
[kjf8g7v] (score 1, diepte 0) SOLE Performance. They're made of cork so they form to your feet over time. My feet never hurt anymore since I started using them.
[kjfbf4t] (score 1, diepte 0) I've taken to using orthotic shoes with external no slip booties. I have two pairs I rotate between daily.
[koab65x] (score 1, diepte 0) Ecco shoes with scholl gel work insoles worked for me

=== THREAD 1kznpfj ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-05-31  SCORE: 76  REACTIES: 57
TITEL: Do your feet hurt?
POST (source_id=post):
I have been working at the same restaurant for the past 3 years, and my feet hurt like a motherfucker after every shift, my shoes are the non-slip crocs and fuck fridays for the half priced wings.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mv6vfoi] (score 97, diepte 0) Crocs have really poor arch support, even though they feel cushy as fuck. Switching to Birkenstock really saved my dawgs
[mv77m5k] (score 45, diepte 3) Mods for wings... Extra hot, extra wet, no sauce, half BBQ half buffalo, extra crispy, extra soft, add fries, all flats, all drums, cook twice, come to my table and chew them up for me and spit them into my mouth like I'm a baby bird and you're my mama.
[mv6uhqe] (score 32, diepte 0) Wing night on a Friday sounds like ass
[mv6w53f] (score 30, diepte 2) Yup. They call them super grip. I got the tokio model. Sorta pricey but worth it for real.
[mv6vxud] (score 20, diepte 1 OP) Birkenstock has nonslip shoes
[mv6w3lf] (score 18, diepte 1 OP) It fucking is, the screen are always full of wings and then there are mods and fryers don't have enough space for the wings.
[mv7dcna] (score 10, diepte 2) I wear super birkis, a kitchen birkenstock. the Culinary crocs deformed the ball of my foot, hurt so much. briks are the way bro
[mv6z1sr] (score 9, diepte 0) Idk man I recommend kitchen crocs to everyone cuz my Dawgs were literally saved by them. You might wanna talk to someone who really fucks with feet, like on a medical level.
[mv95q5y] (score 8, diepte 3) Never skimp on the things that superate you from the floor.
[mv77nzo] (score 7, diepte 4) Lmaoooo not the baby bird
[mv6xiht] (score 7, diepte 1) We run Fish and Chips as a special on Friday, fry stations gets Fuucked. Its a competition on who’s tonights loser working fry on friday lol
[mv7j7dx] (score 7, diepte 2) Soak your feet in COLD water- I worked while pregnant and this saved my life. 

Also, I'm super fond of merrils and keens for kitchen shoes. They are aimed at hikers but they are both great for what we do, just be sure they are non slip.
[mv71w90] (score 7, diepte 0) I wear a pair of timberland water resistant high top boots. The hightop gives your ankles some support, and the sole is good and firm, which feels uncomfortable at first but is much better for my feet at least in terms of being sore after the fact. They are not non slip, but you can get a can of something similar to spray paint on Amazon that you spray on the treads of any shoe to make it skid and slip resistant. Works pretty alright. I'll probably get another pair when I wear these out. I had birkenstocks prior, and they were nice too, but I prefer the high top hiking boot fit for the added ankle support.
[mvaftbs] (score 6, diepte 1) Will now forever be referring to every kind of doctor as ‘someone who fucks with *body part* on a medical level’
[mv6zmj5] (score 5, diepte 0) Just to piggyback on the Birkenstocks. Yes they’re great but try some cushionaire brand clogs they are pretty much as great. And 1/3 the price of Birkenstock. I just got some and love them. I also wear Duluth compression socks which also held with foot fatigue. 

https://cushionaire.com/products/haze-cork-footbed-clog?variant=44094669455605&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gad_source=1&gad_campaignid=21698337757&gbraid=0AAAAAB8DO2slSUyD1Dqq1KjveeQg7qGbO
[mv72wsm] (score 5, diepte 0) Compression socks help too.
[mv7uiuq] (score 5, diepte 0) Invest in your feet!
[mv7843m] (score 4, diepte 4) Daytona style, aka, fuck fry, AND fuck grill.
[mv6weqq] (score 3, diepte 0) Is this a Montanas?
[mv81q1a] (score 3, diepte 1) I wore crocs for a little bit but they were killing my feet. Switched to Danskos and haven’t had a problem since. Pricier but absolutely worth it for me. Everyone has differently shaped feet so what works for some won’t work for everyone.
[mv8egcv] (score 3, diepte 0) Ranch?! You should personally slap every one of those people across the face.
[mv8ntzd] (score 2, diepte 2) Skechers also has a whole work line with slip resistant and arch support
[mv70fmv] (score 2, diepte 1) i'm waiting on my next paycheck for this because fuck croc bistros.
[mv70o44] (score 2, diepte 2) They’re fucking trash! The birki model is cheaper but more of a traditional clog style. Like crocs without the sport mode. I personally move around so much I really appreciate having the heel strap the tokio offers. Haven’t looked back since.
[mv7k2uf] (score 2, diepte 1) I wear (heavily discounted) pumas and when someone hassles me about my "fancy shoes" I ask em how their back is doing
[mv6wtkj] (score 2, diepte 1 OP) Can't tell confidentiality
[mv6x8zp] (score 2, diepte 2) How could I forget silly me
[mv79lhz] (score 2, diepte 1) I bought the timberland pro non slip and they're even more cushy than regular ones
[mv751ks] (score 2, diepte 0) Birkenstock makes great non-slip kitchen clogs. They slip on and off, so it's real easy to kick them off and stretch out your toes if you're standing idle for a few seconds. The arch support is amazing. And the insoles come out to you can spray the shoes off to keep them clean, dry them off and pop the insole back in. I paid about $200 Canadian for my last pair but they lasted me about 8 years of HEAVY (12-14 hour days) use. Good shoes will make or break you in this industry. A cheaper option that I've also used are Sketchers non slip work shoes with a gel Dr Scholl's insole. The Birks are by far my top choice though.
[mv7fcom] (score 2, diepte 0) I walk home, take uber to work. And some cocksucker just stole my shoes and food, + charger. 


I'm GOD DAMN  NEAR JOHN WICK.   IF MY HEIFER WOULDVE BEEN HUNGRY IT WOULDVE BEEN OVER. 

so yeah, I'd say I'm back.
[mv7nb9p] (score 2, diepte 0) I been using for years the crocs bistro pro in sport mode and it’s really comfy
[mv7uove] (score 2, diepte 0) SAS guardians plus losing some weight did it for me
[mv8npfn] (score 2, diepte 1) Scrolled way too far long to find this
[mv8mt9e] (score 2, diepte 0) I love wing night. It's an adrenaline rush. I'd solo myself at one job and sell like 60kg in a hour. Servers were fascinated with how fast I moved haha I love that. It's been like 3 years and still brings a smile to me when I remember that chaos. 

Then there's the a hole who orders fish and chips on wing night in a packed place. He's waiting like 40mins lol
[mv9oa9o] (score 2, diepte 0) A restaurant that has the same sauces, same layout on the KDS, and same menu items as this picture. Everything screams Montanas about this picture.  So rip of chains?
[mv9peos] (score 2, diepte 2) It’s owned by “Recipe Unlimited Corporation is Canada’s leading full service restaurant company. We are a nationally recognized franchisor of choice with 1200+ restaurants located in more than 300 communities across Canada, including many international locations. Home to such iconic brands as Swiss Chalet, Harvey’s, St.Hubert, The Keg, Montana’s, Kelseys, Bier Markt, East Side Mario’s, Landing Group, New York Fries, The Pickle Barrel & Catering, State and Main, Elephant and Castle, Original Joe’s, The Burgers Priest, Fresh, Blanco Cantina and Añejo “
[mv9pmhn] (score 2, diepte 2) Also you should get insoles for your shoes, I have non slip crocs as well but they came with jel pads in them
[mva72bs] (score 2, diepte 0) Get the croc lite rides combo work shoe they just came out with. So nice
[mvdpv9m] (score 2, diepte 0) I've worked hospitality, food service, and retail jobs and my feet hurt no matter what shoes I'm wearing. Mainly the reason is probably because I have insanely flat feet.
[mv75tv7] (score 1, diepte 2) What kind of mods do you get? I swear the only mod I ever get is “no tomatos” so I either have to make a flatbread or a little pasta dish protein pan real quick.  Not a big deal but I always scream about the tomato bitches for laughs. Jefe loves to see me in pain I think
[mv774eh] (score 1, diepte 3) Mods for wings... Half BBQ half buffalo, extra crispy, only flats, only drums, extra soft, cook them 5 times, add fries, light sauce, extra wet, come to my table and chew my wings then spit them into my mouth like I'm a baby bird and you're my mom.
[mv9fd7q] (score 1, diepte 4) This is exactly why it's a pain in the ass. No matter how many fryers you have, it's the worst.
[mv75ze0] (score 1, diepte 2) Do yall do a fresh battered fish or what? For a long time at red lobster that’s what we did and it was damn near long John silvers style, I liked it. But we switched to pre breaded cod unfortunately. I’m sure it’s a cost thing. But it’s not really terrible either.
[mv8i1d6] (score 1, diepte 2 OP) I also started doing the same but after 3 days of wearing them my hurt same as they would with crocs
[mv9o3ah] (score 1, diepte 3) Weird. Running shoes are the only thing that work for me.
[mv76d8t] (score 1, diepte 1) I think crocs are great cause the vets in my kitchen vouch for them and if I wasn’t back there sloshing around in muck at closing I’d wear them but I use non slip boots.  Tecovas makes a nice non slip cowboy boot called “the jason” don’t buy this for daily wear unless you are willing to get a new non slip put on when you wear them out. But they are good and kept my feet 100% dry.  Doc marten non slips are great and mostly keep my feet dry. Walmart now has a doc marten knock off non slip for like 1/8th the cost or something so I’m prolly gonna buy a pair of those too so I can actually rotate my boots.
[mv7bqi8] (score 1, diepte 0) What is that type of squeeze bottles called?
[mv8iplw] (score 1, diepte 1 OP) Idk but they are trash, like squeeze top is too wide and loose.
[mv9iyah] (score 1, diepte 0) Montanas
[mv9nkuj] (score 1, diepte 0) I haven’t had any problems with my nonslip HOKAs
[mv9olku] (score 1, diepte 1 OP) Is that an American chain
[mv9u6q2] (score 1, diepte 3 OP) My restaurant is a British one
[mva124o] (score 1, diepte 4) Elephant & castle?
[mva527n] (score 1, diepte 6) Don’t post your work place. To
Obvious.
[mvigln6] (score 1, diepte 1) It’s the donut and kapow combo for me
[mv9wefe] (score 1, diepte 0) Hoka Bondi non slip are the shit..birkies are comfortable for a while.. better for wearing in the house when not working in my opinion.
[mvcd4sa] (score 1, diepte 1) Second the Hoka Bondi SR's. Legs and feet no longer hurt during work, recover faster after work, and the shoes are comfy as fuck.
[mv9lyrd] (score 0, diepte 1 OP) What is that?
[mva17k8] (score 0, diepte 5 OP) Dude you are on reddit anonymity is a thing here.

