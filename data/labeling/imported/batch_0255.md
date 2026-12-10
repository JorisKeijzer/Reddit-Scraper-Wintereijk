# Label-batch batch_0255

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
Schrijf het resultaat naar `batch_0255.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 16h1d0r, 1f63lz1, 11sgh25, 16qcun0, 6ynf8h, 1vwz988).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 16h1d0r ===
SUBREDDIT: r/CampingandHiking
DATUM: 2023-09-12  SCORE: 27  REACTIES: 45
TITEL: Regularly pulling a muscle in the bottom of my foot?
POST (source_id=post):
Howdy, y'all. I'm hoping to hike the Appalachian Trail at some point in the next year or two, and I've got myself a job that gets me walking about 10-16 miles a day, so I'm getting some practice in and my feet are getting harder like they were before the pandemic.

However, my left foot keeps stretching this muscle right along the center of the bottom of my foot, and it doesn't seem to heal or recover fully. It runs from between the balls of my feet and along the arch of my foot.

Is there a stretch I can do to help relieve it, or do I need better arch support or something? I get the same pain in my right foot sometimes, but not as persistent as in my left.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k0b3wb8] (score 71, diepte 0) Sounds like plantar fasciitis to me. 

If so, there is no shortcut to healing. For me, good orthotic insoles helped me heal, and have prevented recurrence. 

It might be something else, but look into it.
[k0b1w2c] (score 18, diepte 0) Dr might give a better read but it sounds like what I experience with plantar fasciitis.

Essentially doc told me to massage it with one of those cheep plastic water bottles frozen solid and got me some higher arch insoles. Significantly better after.
[k0b0bqs] (score 9, diepte 0) Potentially your shoes aren't fitting correctly? Not sure about stretching but might be an idea to visit a podiatrist as it's a repeat issue.
[k0b2jq4] (score 8, diepte 0) Calf stretches also stretch the plantar ligament in the foot, which may be your problem.

You have nothing to lose from giving them a try and itay sort your problem.

Good luck.
[k0b5enb] (score 7, diepte 0) Arch support insoles and stretching with the frozen water bottle is the cure
You're shoes aren't supporting your arch correctly
[k0b7g1i] (score 7, diepte 0) Sounds like plantar as others have mentioned. I worked at a sporting goods store and customers came in asking for Hookas because their podiatrist told them they are good for plantar.  Well, they are Hokas, not Hookas, and they are all i wear. So comfortable. The reason they help with plantar is they are so thick-soled they don’t bend, and therefore it does not stretch your arch. Do not do stretches until pain is gone.  Ice, ice, ice. It takes time to heal plantar.
[k0biwkn] (score 6, diepte 1) This is it. I have this too, and unfortunately it took years to settle out. There are a few stretches that greatly helped but I had to do them every day and I also had to buy good, supportive shoes. 
Stand normally with your feet about shoulder width apart, do a slight bend in your knees and then lift your toes up, keeping the rest of the foot on the ground. Do that like 20-40 times. Nice and slow. Doc told me to do it while brushing my teeth haha. Other stretch is to pick your foot up (while sitting), cross it over your other leg and use your hands on your feet to pull your toes back, hold it for 30 secs, switch, do that twice. I also massaged my feet. You will also want to stretch your calves and hamstrings, as they all connect.
[k0b8h0i] (score 5, diepte 0) As someone who has had both plantar fasciitis in both feet, and debilitating tendinitis in both big toes, I cannot echo enough everyone’s sentiment about prioritizing healing your feet.  Good arch support, inserts, and stretching not just the foot but also the whole calf.

A few additional tips that I’ve found to work for me:  
(1) rolling a golf ball/tennis ball under your foot to massage the tendon and break up the inflammation; and 
(2) filling a large bowl with ice water and soaking the foot/feet for 10-15 minutes twice a day.  The ice baths work wonders for my feet.  I also purchased these ice packs that look like socks to ice meet after the day/exercise is done.  You just pull them on like a sock and can chill for 20 or so minutes.

Good luck!
[k0bb0jh] (score 5, diepte 0) As a runner who has had similar issues it sounds like **peroneal tendonitis**.

I always refer back [to this video](https://youtu.be/gzw7zufAiw0?si=HyNnOyTR89yVzUnZ) when ever it flares up and I can get it to go away in around a week.
[k0bd53s] (score 3, diepte 0) How long does it last? In other words if it is just overnight, then you are cramping. Which could be from dehydration, or the wrong insoles, or tying your shoes to tight...

But if it doesn't go away then what the others have already replied probably applies.
[k0bgrqk] (score 3, diepte 0) Go see a podiatrist. Changed my life.
[k0bnqck] (score 3, diepte 0) Plantar fascitis. There's a bunch of rehab you can do on it to help.  Acute care: freeze a can of vegetables and roll your foot over it repeatedly to reduce inflammation & break up the crud (scar infiltrated muscle). Stretching, resistance training, balance board/ wobble board & myofascial therapy (gua sha) Theres also a technique i started using in my practice 15 yrs. ago called Graston. Best to have a pro do it but you'll get suprising benefit even if you have no training. Bunches of you tubes available. Heres the tool you want   https://www.amazon.com/Medical-Stainless-Massage-Therapy-Shoulder/dp/B076P9CQMD/ref=mp_s_a_1_7_sspa?crid=R673TCQBLOMU&keywords=gua+sha+facial+tools+stainless+steel&qid=1694557056&sprefix=gua+sha+facial+tools+stainless%2Caps%2C396&sr=8-7-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9waG9uZV9zZWFyY2hfbXRm&psc=1
[k0bu3fj] (score 3, diepte 0) Enough people here have said it already but yeah that’s textbook plantar fasciitis. There are tricks to help alleviate it like rolling a tennis ball or a frozen water bottle under your foot, but mine did not go away for good until my podiatrist gave me an injection - can’t remember if it was cortisol or some other type of steroid but it was quick and painless and it went away within a day or two after that and thankfully never came back even almost 15 years later.
[k0bxps9] (score 3, diepte 0) https://m.youtube.com/channel/UCGybO-bWZ3W6URh42sdMQiw


This guy's movements completely healed my plantar fascia pain.
[k0er1om] (score 3, diepte 0) Nothing to add other than a gentle correction that the medical term is "ball" not "balls".
[k0ez42x] (score 3, diepte 2) Ah, I get how you were using it now. Thought it was just the left foot. You are right, it's just an awkward phrase, haha.
[k0zuj54] (score 2, diepte 1) I'd agree; if you have to pay for medical consultation then firstly go to an outdoors place where they can advise you on how to choose a boot or shoe that fits correctly.

Typically if your shoe is too narrow or you're tying them too tightly you'll get pain across the sole of your foot that feels like a pulled muscle.

If your footwear fits correctly but you still have issues, then look at foot support or insoles

Failing that, then go down the medical route.
[k0ceau3] (score 2, diepte 1) Golf ball in a sock works too.
[k0foqbb] (score 2, diepte 3) That’s because a ball doesn’t help it heal. Only time will do that. A ball will help it feel better, but what you really need is time. And during that time, you need to make sure you don’t re-injure it, or exacerbate it. 

After it does heal, you need to prevent it recurring.
[k0cntsd] (score 2, diepte 1) I had planters once. It's not going to instantly heal but one of the best reliefs I found was freezing a can of beans and rolling it under my food on the floor for 15-30 minutes sitting while reading, playing video games or watching TV. Good luck!
[k0drhvh] (score 2, diepte 2) I found relief rolling mine on a tennis ball, and also stretching my toes out every night. It hurt SO much, but finally brought improvement after months of severe pain.
[k0clu49] (score 2, diepte 1) This. I did the same. Foot is much better now.
[k0bj13n] (score 2, diepte 0) Good advice here. It’s probably due to your shoes. I had a pair I loved but I’d get PF when I wore them for a few days.
[k0bn8it] (score 2, diepte 0) There’s all kinds of foot exercises you can do to help the sole. Plantar fasciitis is an inflammation (-itis) and from your case it sounds like it’s from overuse. Talk to a PT.
[k0by663] (score 2, diepte 0) Get Hoka shoes for everyday, they’ve healed my feet, it was crazy how much of a difference they have made.
[k0c922o] (score 2, diepte 0) Sounds like planar fasciitis.
[k0cb0w6] (score 2, diepte 0) Pick up a wooden dowel rod about 3/4 inch to 1"1/2. Use your weight to press down all the length of your foot. Game changer, a rolfer worked my PF out. Commercial urban landscaping, 10-20 miles a day climbing in and out of multi different terrain. Use it like a foam roller like you would do on your legs
[k0ctjll] (score 2, diepte 0) Strausberg Sock!
[k0cw4xd] (score 2, diepte 0) Sounds like you’re gripping with your toes.  Or plantar fasciitis.
[k0dbacz] (score 2, diepte 0) I thought I had developed planter fasciitis but it was just a small muscle pull right in the middle of my foot that radiated back. I see a soft tissue manipulation therapist that does fascia work and I haven’t had any issues with my foot since she started working on it. I highly recommend this type of therapy for an entire body reset.
[k0dy5cz] (score 2, diepte 0) Yoga can help rehab plantar fasciitis, especially if you focus a lot on your "pada bandha", so "foot engagement", in all of your poses. Not all teachers will cue for it, but if you read up on it and keep it in mind yourself, it is great. You need to practice 30 to 90 minutes 3 to 5 times per week. Also, switching to Troentorp clogs as my casual shoes was an important part of my personal journey to healing. Everyone finds their own "healing" shoes, whether thats inserts or something else. Just keep looking for something supportive and "restful" for your arches. And in the meantime, do lots of rehab stuff, calf stretches, yoga, Strasbourg sock, etc.
[k0euhfp] (score 2, diepte 1) Wouldn't it be:
Ball of my foot - singular
Balls of feet - plural
[k0fio3n] (score 2, diepte 0) I had plantar fasciitis a couple years ago and went to physio for it. They gave me some stretching exercises to do, but I also had several rounds of laser therapy on it, which seemed to help because I'm pain-free now.
[k0hhhmm] (score 2, diepte 0) I think I used to have what you have. I changed to a forefoot running technique for other reasons (where I gently land on the front pad of my foot while I'm running), and my arches got WAY stronger from running that way. I used to get those bottom of the foot muscle pull things all the time before that, and haven't had it once since I switched my running technique like 10 years ago. Everyone's body is different but maybe strengthening your arches might help.
[k0l9m4x] (score 2, diepte 0) Could also be Posterior Tibial Tendinitis (similar to plantar). Good arch supporting inserts have helped me a lot. Also, look into KT tape. There are video tutorials on YouTube.
[k0t4ujc] (score 2, diepte 0) non-insertional (midfoot) plantar fasciitis (technically should be fasciopathy but semantics)

all the advice for insertional (heel) plantar fasciitis applies
[kjeb8g2] (score 2, diepte 0) Curious to hear how you are doing now?
[k0ceyn4] (score 1, diepte 2 OP) I've been using a squash ball that I bring with me. It helps, but doesn't help indefinitely.
[k0cxsgl] (score 1, diepte 1) Calf stretches are also a must
[k0cysk5] (score 1, diepte 2) This was a lifesaver for me.   I used a frozen water bottle.
[k0efze5] (score 1, diepte 1) Some insurances will cover orthotics especially if there’s a diagnosis like PF. Worth looking into!
[k0gb3r3] (score 1, diepte 2) I went years....with GREAT INSURANCE...before I said to myself, "fingers, you have GREAT INSURANCE...USE IT!"

Dr. x rayed my feet and said, "How are you still walking...your heel spurs are HUGE?!"
[k0i9l0h] (score 1, diepte 1) Hi, I’m Vetted AI Bot! I researched the **'STICKON Stainless Steel Gua Sha Scraping Massage Tool'** and I thought you might find the following analysis helpful.

**Users liked:**
* Relieves tight muscles and pain (backed by 6 comments)
* Breaks up scar tissue and promotes healing (backed by 6 comments)
* Easy and comfortable to use (backed by 6 comments)

**Users disliked:**
* Product arrives in poor condition (backed by 1 comment)
* Product may be unsafe for those on blood thinners (backed by 1 comment)
* Product edges are sharp (backed by 1 comment)


If you'd like to **summon me to ask about a product**, just make a post with its link and tag me, [like in this example.](https://www.reddit.com/r/tablets/comments/1444zdn/comment/joqd89c/) 

This message was generated by a (very smart) bot. If you found it helpful, let us know with an upvote and a “good bot!” reply and please feel free to provide feedback on how it can be improved.

 *Powered by* [*vetted.ai*](http://vetted.ai/reddit)
[k0bqag7] (score 1, diepte 0) You need better shoes homie
[k0ceob4] (score 1, diepte 0) You need proper footwear, good arch support, and to stretch and strengthen your calves. Almost certainly plantar fasciitis. I started wearing new balances with quality arch inserts (3810s?). Has helped immensely. Takes time to heal tendons though.
[k0clk0e] (score 1, diepte 0) You need proper arch support.  That and time will help heal at least some of the damage you have in your foot.
[kjehpc7] (score 1, diepte 1 OP) Much better. Turns out all I needed was a few days *not* at work, where I actually had a chance to heal.

=== THREAD 1f63lz1 ===
SUBREDDIT: r/pregnant
DATUM: 2024-09-01  SCORE: 2  REACTIES: 45
TITEL: Moms, soon to be moms! Please tell me what type of shoe you're wearing around the house!
POST (source_id=post):
28 weeks currently and well, my feet are beginning to hurt sadly. Bought some bedroom shoes, they just aren't doing it.

I would love if you ladies shared what shoes you're wearing around the house for comfort. Specific brands, styles, you name it!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lkxhjg7] (score 39, diepte 0) Ya"ll are wearing shoes?
[lkxhxtl] (score 10, diepte 0) I walk barefoot around the house. Best comfort ever for inside the house!!
[lkxnkls] (score 10, diepte 2) Germs from the street? It’s nasty as hell to be walking inside the house with same shoes that are meant to be worn outside. I’m in the USA, not Japan, and anyone who comes in my house either takes their shoes off by the entrance and walk around with socks on or barefoot.
[lkxgebi] (score 6, diepte 0) Before this pregnancy my podiatrist recommended birkenstock for plantar fasciitis and they are amazing. I wear them year round and have an indoor pair.  With this pregnancy my feet swell quite a bit so I wear teva and love them. They are great for wide feet.
[lkxkljs] (score 5, diepte 0) Oofos slides
[lkxfpgd] (score 4, diepte 0) My podiatrist recommended crocs with the heel strap down for ankle support. I definitely feel a difference when I wear them! Super easy to clean and forgiving for swelling feet.
[lkyep4o] (score 4, diepte 2) Yeah. We are a take your shoes of at the door people. If it's cold here's some hand knitted wooden socks
[lkxqnh1] (score 4, diepte 0) Not to hop on  but- do all Americans really wear shoes in the house? Do you take them off before a shower and put them back on? Wearing shoes in the house in Canada would be quite strange and rude.. I just can’t picture it!
[lky2b82] (score 4, diepte 0 OP) Bedroom shoes are just house slippers, sorry I’m from the south and around me it’s just referred as that.

Also, in my home we don’t wear shoes. That’s why I was looking to specifically buy something to wear just in the house. I’m in refusal to wear anything that’s been outside my home on my floors. I have hardwood floors in my main rooms so barefoot is just simply hurting my feet.

Hopefully this explains and helps a little bit. :)
[lkxo1a4] (score 3, diepte 1) If I walk barefoot, I will be in so much pain lol
[lkxhw4u] (score 3, diepte 0) Crocs are life 🐊
[lkxi5d9] (score 3, diepte 0) Birkenstocks
[lkxiwys] (score 3, diepte 0) Fluffy @ss house slippers. I don't go out much either so. Yeah. Fluffy memory foam house slippers😂 and pj's since I don't go out much.
[lkxt2gh] (score 3, diepte 1) YES! I love my oofos slides as house shoes! 22 weeks pregnant and I am more comfortable doing kitchen tasks like dishes or cooking when I have them on (vs barefoot). Comfortable, supportive, and lightweight!
[lkxt0st] (score 3, diepte 1) No not all Americans wear shoes in the house
[lkza3y7] (score 3, diepte 1) Of course everyone takes off outdoor shoes when they come inside, we're not gross. I have Birkenstocks that are for in the house only, because I'm not lucky enough to have joints that would allow me to go barefoot. My Japanese boss also wears Birkenstocks in the home, and the Japanese are even stricter about no shoes indoors than y'all are.
[lkxvh20] (score 2, diepte 1) LOL we are a barefoot household, I'm perfectly ok with keeping it that way😁
[lkz9inx] (score 2, diepte 3) So are we, which is why I have house shoes. I wish I was lucky enough to have joints that would allow going barefoot.
[lkz9n8s] (score 2, diepte 1) This is the way
[ll76626] (score 2, diepte 2) https://amzn.eu/d/hf6KZIq
[lkxnchv] (score 2, diepte 0) My feet can get hot and gross so I stick with just socks most of the time. However, if you also have a high arch that gives trouble, I like the fluffy Vionic Orthotic Support Slippers on Amazon.
[lkxrxz3] (score 2, diepte 1) I will only wear slippers in the house (I’m also Canadian). I don’t know anybody who wears actually shoes inside🫠
[ll9w282] (score 2, diepte 2) I’m Canadian too and my in-laws do 😭 I find it so weird and it’s such a massive pet peeve of mine. But they’re elderly (it’s a whole ordeal for my MIL to take shoes on and off) and my husband refuses to have any boundaries with them so I bite my tongue and cry on the inside every time they come over 🥲
[lkxr9uy] (score 2, diepte 0) Crocs with the fuzzy inside or Birkenstocks!
[lkxthge] (score 2, diepte 0) Crocs!!!
[lkxeboq] (score 1, diepte 0) Welcome to /r/pregnant! This is a space for everyone. We are pro-choice, pro-LGBTQIA, pro-science, proudly feminist and believe that Black Lives Matter. Wear your masks, wash your hands, and be excellent to each other. Anti-choice activists, intactivists, anti-vaxxers, homophobes, transphobes, racists, sexists, etc. are not welcome here.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/pregnant) if you have any questions or concerns.*
[lkxfuyx] (score 1, diepte 0) Crocs. I have two pairs of the mega crush sandals and they have been carrying me through this pregnancy
[lkxjrxk] (score 1, diepte 1) I was wearing my ASICS (doctor recommended) until about a month ago and I officially can’t fit into anything now. So just bought a size up on slippers.
[lkxiuth] (score 1, diepte 0) Idk what bedroom shoes are but those viral Korean cloud slippers are amazing. SO comfortable and easy to clean bc they’re like rubber or sumn so u can just wash them in the sink or whatever. Amazon, highly highly recommend.
[lkyw77q] (score 1, diepte 1) Ooh. Link please?
[lkxm61b] (score 1, diepte 0) During my last pregnancy I had a lot of foot pain and swelling and my podiatrist recommended sandals with an EVA sole. I wore Tevas but I think some Birkenstocks also have that type of sole.
[lkxmnhc] (score 1, diepte 0) Barefoot and also knock off Birkenstocks!
[lkzaand] (score 1, diepte 1) They're also great slippers for those of us with no arch, lol
[lkxnegt] (score 1, diepte 0) Adidas slides - the ones that are adjustable
[ll26lu0] (score 1, diepte 1) In my not pregnant state I would be barefoot! But my feet have been getting sore so I bought a pair of supportive slides that are my in the house only shoes!
[lkxrrx8] (score 1, diepte 0) Socks or just some cheap Walmart slippers for me🤷🏻‍♀️
[lkxx9bj] (score 1, diepte 0) I'm in Canada. 

So to me, shoes in the house sounds super abnormal lol. 

We've got the concept of house slippers for sure, but for me those things cause a TON of foot pain especially in my arches because I have half fallen arches. So no arches support hurts, but standard arch support also hurts. 

So barefoot is my jam

I think if I were somewhere where everyone was wearing shoes in the house I would just be getting stuff like [this](https://www.underarmour.ca/en-ca/p/socks/womens_ua_breathe_balance_2-pack_socks/1373336.html?dwvar_1373336_color=015&dwvar_1373336_size=MD&country=CA&currency=CAD&cid=PLA_OMD_CA_500_D5Lbn4GQowU&gad_source=1&gclid=Cj0KCQjw_sq2BhCUARIsAIVqmQvU6c8Nbegn12R8sDbp1EUKOnLVjSVy6Pw-qC8Bie2yR8bHkqcAAFUaAkEiEALw_wcB&gclsrc=aw.ds) or maybe [this](https://www.walmart.ca/en/ip/george-womens-softy-slippers-2-pack-black/6000204705219?offerId=6000204705219&region_id=202200&cmpid=SEM_CA_31725_B9IQVTSVB1&utm_id=SEM_CA_31725_B9IQVTSVB1&utm_medium=paid_search&utm_source=google&utm_campaign=always_on&gad_source=1&gclid=Cj0KCQjw_sq2BhCUARIsAIVqmQvEJrWlnsYBk0_fRipF4KLQAZp31RnezqhdzcmguROqfx2zfsXwqwMaAnXeEALw_wcB&gclsrc=aw.ds) if a sole with a tiny bit more protection is desired. 

I know a lot of my friends became addicted to [these lovely things](https://www.crocs.ca/baya-clog/10126,en_CA,pd.html?cid=5PR&adid=PerformanceMax_Google_CA_x_x_x&gad_source=1&gclid=Cj0KCQjw_sq2BhCUARIsAIVqmQsE5lz0IwZQ-xGJdFy3Peanhd8XJXngTZpg_-Hf8gbwWMmUm5Ng6XoaAvBjEALw_wcB) lol and have not stopped wearing them in basically every color since their pregnancy whether that was a decade ago or a year ago.

I vowed to myself in middle school that I would NEVER EVER EVER lower myself to crocs wearing and I'm still getting away with regular runners when I leave the house, so my resolve hasn't been tested yet lol. But probably the most popular suggestion I keep getting about something I MUST pick up now that I'm in 3rd trimester or for the hospital stay is the crocs.
[lkxz0ti] (score 1, diepte 0) I don’t wear shoes in the house. I’m Asian.
[lkyam71] (score 1, diepte 0) Compression socks are a lifesaver. Wear them barefoot or with slippers
[lkyaw1b] (score 1, diepte 0) I’m Swedish so we don’t really wear shoes indoors aside from slippers (usually only old people do), but I actually had to for the last five weeks of pregnancy because of incredible foot pain (which I unfortunately still have while EBF for 14 weeks, hoping it will go away after I stop). I wore pillow slides indoors and still do occasionally - they saved my life.
[lkyl7ex] (score 1, diepte 0) Barefoot, Birkenstocks, or these rubber cloud sliders from Amazon that I basically live in now.
[lkz2lc9] (score 1, diepte 0) We have indoor and outdoor shoes, if we're coming from the street, we take it off at the door and wear slippers.

I used to wear slippers before pregnancy but they started bothering my feet so most of the time I'm barefoot, unless I'm cleaning, using electric devices at the kitchen or using hoover (I just feel safer this way).
[lkz9dds] (score 1, diepte 0) We are an outdoor shoes off at the door family. My house shoes are Birkenstocks. I had to loosen them by 1 buckle hole when pregnant, but they were still good for pregnancy.
[lkzc0j7] (score 1, diepte 0) Slip in Sketchers are all I ever wear now.
[ll1vfia] (score 1, diepte 0) I have hardwood floors and my feet were killing me constantly. I bought myself Ugg Coquette Slipper and I’m super happy with them. Get something that has a rubber sole when buying your slipper.
[lkxla8a] (score -2, diepte 1) Barefoot only works if everyone in the household is barefoot too, like in Japan. Otherwise, OP will be stepping on the germs everyone else brought from the street.
[lkxp3xc] (score -2, diepte 3) Yeah, and unless OP's household is on the same page about it, she shouldn't go barefoot by herself. At the very least, house slippers/house shoes.

=== THREAD 11sgh25 ===
SUBREDDIT: r/rheumatoid
DATUM: 2023-03-16  SCORE: 66  REACTIES: 45
TITEL: My dad’s feet. He’s had rheumatoid arthritis for about 20 years.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jcdo9mq] (score 32, diepte 0) Has he been receiving treatment for 20yrs? I'm assuming that since I caught mine early and am being effectively treated that it will never progress to something like this.
[jce3seu] (score 32, diepte 1) My RA hasn't responded to meds since 2016, when I had a toxic reaction to a popular RA biologic. My large joints were impacted first... I've had RA since I was a little kid...but my feet are headed in this direction. I'm in my 40's, but I'm a realist. Luckily my hands still allow me to paint, craft, and crochet. Your dad might feel better with some joint repair. I know he's hurting and he's a warrior. Send him our RA warrior love and support. 💜💜💜
[jcdmm5a] (score 22, diepte 0) Well, thanks for the nightmares!
[jcdq5xu] (score 20, diepte 2) I hope it helps him too!

I generally try to not look at images of advanced RA deformities just because it really stresses me out. It helps to remember that the treatments available now are much better than they were a generation ago.
[jcdrkzy] (score 18, diepte 0) sweet, something to be afraid of.
[jcdph2i] (score 17, diepte 1) It shouldn’t with modern medicine . His dad likely didn’t have all that or body rejected the medicine at time or he didn’t take .
[jcdnf8s] (score 16, diepte 1 OP) I’m sorry! It pains me to look at these feet. His rheumatologist referred him to an orthopedic surgeon recently. Hopefully they can help.
[jcdu7f8] (score 16, diepte 0) Surprisingly it can probably be significantly improved by fusing the big toe joint. Mine weren't quite as bad but still nasty looking and was corrected to about 95%. Quite painful but foot surgery always is.
[jcg1l3r] (score 16, diepte 0) I’m so sorry your dad is dealing with this. I do want to assure younger RA warriors that I’ve been on RA meds for 25+ years, I’m 65 and my feet have no visible deformities at all, although I do get some pain occasionally. My mom is 85 and was medicated for 50+ years ( She hasn’t needed to take much RA medication since her 70s, just pain medication) and her feet do not look like this at all. She lives about a mile from my house and walks over frequently without any issues.
[jcdzo32] (score 10, diepte 2) Well I personally have no limitations but then again I'm not running marathons or climbing mountains. One thing for certain, once you get the fusion the bunion isn't coming back. I tell everyone that it takes a good year to fully heal. Doctors won't tell you this but having had both feet done you really must not rush the healing process.
[jcfsqyg] (score 10, diepte 0) OP are you asking for advice for your dad? Otherwise you are just scaring people…
[jce25hs] (score 8, diepte 0) This is what terrifies me 😫 I don't want something like this to happen
[jcdsoy5] (score 5, diepte 0) I’m sorry. This looks really painful. I hope the surgery helps.
[jcgihzw] (score 5, diepte 0) I'm in my 50s, and one of my grandparents' friends had RA when I was a kid in the 70s. His entire body was like this. I can't even imagine what life was like for people like us back then. He died very young, probably about the age I am now, from complications of RA.  I was diagnosed 20 years ago (symptoms for over 30 years) and I don't have any joints this bad. I'm so sorry your dad has to deal with this.
[jcf986g] (score 4, diepte 1) My dr assures me this won't happen to me. I was diagnosed 4 years ago at 31. I've been thru 5 meds (on Xeljanz now) and even tho I've failed several drugs, I haven't accrued more damage.
[jcdycyg] (score 4, diepte 1) I have needed bunion surgery for a while - I've started to notice I'm losing flexion when I lunge or even on runs and it jacks my ankle up. What limitations do you have with a fused joint?
[jcfbhfr] (score 4, diepte 0) My mother had a very successful bunion/hammertoe surgery last year. He should consider it.
[jcfglbm] (score 4, diepte 0) Oh no!  This is my future based on how mine look currently.
[jcigp9x] (score 3, diepte 2 OP) The medical treatment at the VA hasn’t seemed to be the best
[jcdsm37] (score 3, diepte 1) I’m hoping for this too
[jcht2ir] (score 3, diepte 1) I’ve had RA for almost 15 years (now I feel old) with modern treatment and my hands are only a little wonky, due to a 3 year med break I took due to pregnancies.
[jcdy5yi] (score 3, diepte 0) Ok I had decent bunions pre-RA and I have been thinking about surgery now that I'm in remission. I just showed my husband this and he was like "uhhh how about you get your feet fixed like yesterday??" 

poor guy!!! How does he even walk??
[jcf0plz] (score 3, diepte 0) Bless his sweet heart (said with empathy for him, not with snarky southern sarcasm). Please give him a hug from our sub!
[jci681z] (score 3, diepte 0) I have RA and also bunions, I have had the one on my right removed and will get the left done in good time. He should definitely get the surgery, it will be life changing. In my experience, the pain of bunions (burning and aching INSIDE the bones) is not the same as the pain from rheumatoid (I had the bunion removed 4 years before I had any RA symptoms).
[jciq7rv] (score 2, diepte 3) I don’t think VA covers non service related injuries though ? Curious you say this though , did he have this post military or during ? I developed very early un diagnosed vasculitis and it was post military .
[jchmlq5] (score 2, diepte 1) Weirdly, I’ve had it since I was 11 for 30 years now, haven’t been on medication for about 15 years and my feet aren’t like that. His may be due to bunions. (Also not advocating not being on meds, I’ve just been symptom free for ages so I’m avoiding for a few more years).
[jcigki8] (score 2, diepte 2 OP) He was on humira for a long time, methotrexate, folic acid. Now he does an infusion every 6 months, which he says make him feel like a new man.
[jce9ltq] (score 2, diepte 0) Mine look the same
[jcf1xnm] (score 2, diepte 0) Bless him
[jcf7sny] (score 2, diepte 0) My toes are like that, maybe a bit worse. I can’t find any shoes that fit. Any ideas where I can find shoes? 

I am sorry your dad’s feet are like that.
[jcigbvi] (score 2, diepte 1 OP) He had a special pair of shoes made through his podiatrist at the VA, but he wears regular shoes too
[jcih7nu] (score 2, diepte 1 OP) I didn’t mean to frighten anyone. It hurts me to look at these and I wanted to share them so that others could chime in with their own insights and experiences.
[jckbyuf] (score 2, diepte 2) I bet that the orthopedist can do surgery to straighten Dad’s toes… I wish him the very best, and you too. I would imagine that Dad’s feet don’t hurt anymore, in the shape they are in right now?
[jcnhqo6] (score 2, diepte 3 OP) Thanks, he says they don’t hurt. I don’t see how. He’s super tough though and doesn’t complain about anything.
[jcg2tn8] (score 2, diepte 0) 😲😲 HOPE my feet don't turn out like this. No offense. Looks painful
[jch1gje] (score 2, diepte 0) I would have thought it was bunions. His poor feet!
[jciqdvl] (score 2, diepte 0) Be grateful. My mom was diagnosed 15 years ago and shes at the point now where she is either getting her ankle &amp; foot fused, or an amputation, due to her rheumatoid arthritis. Her foot looks way worse than this. Nearly every toe is broken. She has special shoes. Unfortunately, Its very difficult to get committed doctors in Canada due to the "free healthcare" and i couldnt tell you how backwards the system is to allow my mom to get to that point. She can hardly walk. They've been giving her the bare minimum for years now.

3 months ago the specialist told her there is nothing that they could do for her. She is 56 years old and is expected just to take pain meds for the pain and that they couldnt risk surgery or anything to fix the damage. Because the other drugs had failed/rejected, she didnt want to explore any other options. Didnt give her any advice- and had the nerve to say "goodluck getting pain meds though"

2 weeks ago another specialist in Toronto told her all the additional options they could do for her including surgery and trying new drugs.

Its so sad.
[jcngyfd] (score 1, diepte 4 OP) Well, he’s a Vietnam era vet. I think they have some additional coverage. He developed this post military by a couple of decades.
[jcifpux] (score 1, diepte 1 OP) He’s been treated through the VA during this time with a number of different treatments, but I can’t speak for his consistency. He has been a smoker for most of his life and has cut back a good bit but hasn’t stopped. He’s 70 now. He still manages to work on side projects in the wrought iron industry; he’s retired from his main job.
[jfsw1zx] (score 1, diepte 3) What kind of infusions?
[jcj107a] (score 1, diepte 3) Thanks! How long did you wait between feet?
[jcifzwb] (score 1, diepte 1 OP) We will look into this! I would love to help him
[jcigvng] (score 1, diepte 1 OP) He had his second toe removed last year because the bones were running together and causing issues
[jciv4o1] (score 1, diepte 1) I’m wondering but thinking mine too. My left toe joint has begun this for awhile now but not as prominent. It is painful though and the joint doesn’t want to bend :(
[jcp4nse] (score 1, diepte 4) After a while the damage progresses to its fullest, and then there is terrible disfigurement yet no pain.
[jf5enno] (score 1, diepte 0) Does stinging nettle or infrared light really help as some people claim?
[kbz2gzm] (score 1, diepte 0) So what would happen if you just puuuuulled on that big toe..?

=== THREAD 16qcun0 ===
SUBREDDIT: r/nederlands
DATUM: 2023-09-23  SCORE: 9  REACTIES: 45
TITEL: mannen met grote voeten waar kopen jullie je schoenen?
POST (source_id=post):
ikzelf heb maat 48 in bijna alle schoenenwinkels vindt ik geen leuke schoenen. alleen een paar oude lullen schoenen maar that’s it. online is de keuze reuze maar ik ben iemand die liever schoenen past voordat ik ze koop.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k1w6979] (score 12, diepte 0) Ik koop mijn magnum condooms bij de Kruidvat
[k1w6li5] (score 12, diepte 1) 64? Als je nog groter wilt kom je bij www.beldock.nl terecht?
[k1wcx3m] (score 8, diepte 4) Nou en, jij bent degene met de magnum dong
[k1wfyg0] (score 7, diepte 5) Of ik doe gewoon waar ik me goed bij voel zonder dat daar een waardeoordeel aan hoeft te hangen👋
[k1w92pv] (score 7, diepte 0) 49,5 hier , my go is gewoon Nike.com en over het algemeen webshops , nette schoenen kom ik meestal bij Ecco uit.
[k1w6h12] (score 6, diepte 0) Wessels in Vreden, Duitsland, tot maat 64 of zo.
[k1wa6qz] (score 6, diepte 0) Welke regio? Ik neem aan dat Den Helder wat ver is, als je in Maastricht woont.
Ik ken deze in Bergambacht: https://oskamschoenen.nl/
[k1wbdnn] (score 3, diepte 3) Minder awkward bij de kassa
[k1x4vvm] (score 3, diepte 6) Deze man heeft seks
[k1w6mjb] (score 3, diepte 0) As je ze online bestelt kun je ze thuis passen voor je ze koopt. Klopt het plaatje weer toch 😀
[k1wkoue] (score 3, diepte 0) Van Wonderen in Hilversum. Die is erin gespecialiseerd. Helaas niet in jouw regio, maar wellicht kan je er een dagje uit van maken. Het ligt bovendien praktisch tegenover het station.
[k1w7b5j] (score 2, diepte 1) Condoomanoniem.nl is beter.
[k1wbnti] (score 2, diepte 4) Als je condooms kopen awkward vind ben je niet klaar voor sex.
[k1wvm1v] (score 2, diepte 5) Nah. Seks is iets intiems tussen jou en je partner. Je mag het best awkward vinden dat de caissière ook precies weet wat jij vanavond gaat doen. 

Als je het daardoor niet koopt, dan ben je niet klaar voor seks. Maar awkward vinden is gewoon menselijk.
[k1wg9z1] (score 2, diepte 3) Ook. Meer keuze en ik hoef de deur niet uit.
[k1w92w7] (score 2, diepte 0) Toen de Verolme werf nog bestond, was het een stuk makkelijke om mijn schuiten te bestellen
[k1wd0lq] (score 2, diepte 1) Kan bij Damen ook gewoon hoor.
[k1wiqal] (score 2, diepte 0) Ecco heb je meestal wel wat keuze, Van Lier zijn vaak wat nettere schoenen.

Veel meer keuze heb ik ook niet
[k1wwsoa] (score 2, diepte 1) Ik ben zelf 2.05 meter er 150 kilo met maat 50. Ik en mijn enkels zweren bij ecco trax
[k1wjffo] (score 2, diepte 1 OP) ik weet niet weet je moeder wel gezien.
[k1wmm4w] (score 2, diepte 0) Online.... Adidas en nike voor de speakers. Manfield en van lier voor de net...
[k1xlgna] (score 2, diepte 0) Ik koop al jaren alleen legerkisten (maat 49), dus ik kan dat advies enigzins niet geven 😅 maar ik weet wel dat men in het noorden van Nederland wel vaak grotere maten op voorraad heeft.
[k1wb3jl] (score 1, diepte 2) Qua prijs?
[k1weyu0] (score 1, diepte 5) Dat zei je moeder gisteren ook
[k1xwtmq] (score 1, diepte 6) Dus ik moet en me  partner ontmaagden, mijzelf en de caissière... weet niet of ze daar content mee is
[k1z1s7x] (score 1, diepte 1) Ik mijn magnums bij de ah.
[k1yp2vm] (score 1, diepte 2) Ecco is een winkel
[k1wingc] (score 1, diepte 0) Schuurman Schoenen hebben ze vaak een prima assortiment in grote maten
[k1ylo0j] (score 1, diepte 2) Nu graag in begrijpelijk Nederlands, platvoetje 😍
[k1wntwl] (score 1, diepte 1) Gelukkig hebben ze ook een website https://grotemaatschoenen.nl/
[k1wrt4i] (score 1, diepte 0) 49.5, Zalando
[k1wt81s] (score 1, diepte 0) Zalando
[k1wu4ta] (score 1, diepte 0) Dr martens? Super vet en ze lopen goed! Succes!
[k1y94fc] (score 1, diepte 0) Ik heb online geen enkel probleem met maat 48. Maar ik koop Asics.
[k1yyilp] (score 1, diepte 0) Spac sport (nijmegen) of andere outdoor zaken zoals bever.
[k1z50ib] (score 1, diepte 0) Maar 48/49. Met een beetje zoeken kun je online echt wel wat vinden bij grote winkels
[k1z5aj2] (score 1, diepte 1 OP) nou ben vorige week in 6 winkels geweest en niks gevonden.
[k1z5yff] (score 1, diepte 2) Online, zei ik ook 😉
Wehkamp, Zalando, Amazon, Bol, dat werk. Fysieke winkel moet het vaak alsnog speciaal voor je bestellen en is beperkt tot hum eigen assortiment, of dat van de keten waar ze onder vallen.

Het is helaas zo dat veel modellen maar tot maat 46/47 gaan, maar met een beetje zoeken kun je echt wel wat leuks vinden.
[k1z6din] (score 1, diepte 0) nike paar leuke nikes, je hebt ook nette varianten
[k1z8qlt] (score 1, diepte 0) Maat 47 hier, moet zeggen dat het de laatste jaren niet zo’n probleem meer is. Ik ga bijna altijd in Rotterdam shoppen. Voor casual Sevenply en Footlocker, voor zakelijk de Bijenkorf. Kom altijd wel tevreden thuis.
[k1z8wnx] (score 1, diepte 1 OP) 47 vindt je ook meestal nog gewoon in winkels bij 48 wordt het een probleem.
[k1zg5hn] (score 1, diepte 0) 46, Schuurman schoenen
[k2129m3] (score 1, diepte 0) Vivo barefoot is geweldig voor mij
[k22ntcm] (score 1, diepte 0) Online bestellen. Passen. Past niet? Retouren. Zo moeilijk is het leven niet gappie..
[ld7j5zp] (score 1, diepte 0) Vaevo op tiktok
[k1wy35q] (score 0, diepte 1) Hij zegt online is de keuze reuze oftewel daar heeft die geen hulp bij nodig. Gaat om fysiek kopen. En jij komt met een site aan.
[k1wj98s] (score 0, diepte 0) Is dit de bijeenkomst van platvoet en zijn vriendjes 😍

=== THREAD 6ynf8h ===
SUBREDDIT: r/Austria
DATUM: 2017-09-07  SCORE: 425  REACTIES: 45
TITEL: Füße hoch der kommt kurz
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dmor534] (score 93, diepte 0) Sagt das der Kurz oder das kleine Mädchen?
[dmovbce] (score 72, diepte 0 OP) Eure Armut kotzt uns an. 

LG Euer Team Kurz
[dmox9rs] (score 35, diepte 0) Mich wundert ganz ehrlich, dass Kurz diese Argumentation noch nie gebracht hat. "Warum sollen Schulen gratis sein? Die Kinder haben doch noch nie ins Sozialsystem eingezahlt!?"
[dmoyzlz] (score 28, diepte 0) Ein Jolly. Das des noch gibt..
[dmozt10] (score 22, diepte 1) Jolly = bester Stoff
[dmpln8o] (score 21, diepte 1) Wenn's mit dem Kanzler nichts wird muss man sich doch zumindest noch den Posten als Klassensprecher offen halten.
[dmp8d7u] (score 20, diepte 1) De Klane schaut eh aus wie so a EU-Ausländer Kind. Für de gibts gar nix!

XOXO Sebi
[dmov8fk] (score 17, diepte 0) So ein schmieriger Widerling, mir grauts vor den Typen. Wäh
[dmp5tsc] (score 15, diepte 1) Pass auf, was du über unseren (hoffentlich nicht) bald Gottkanzler, den Heiligen Basti sagst... die finden dich!
[dmpvqwz] (score 14, diepte 2) Ach cpt obvious. Das kann man übrigens über jeden sagen der Sozialleistungen bezieht
[dmq16ra] (score 14, diepte 1) Woher willst du bezahlte Vaupe eigentlich wissen, dass die Eltern keine Geringverdiener sind und somit unterm Strich nix einbezahlen sondern herausbekommen, oder dass es sich nicht überhaupt gleich um ein Waisenkind handelt?
[dmq0ma1] (score 13, diepte 1) r/600Euro
[dmq2e08] (score 11, diepte 1) Wenn die Eltern Kohle hätten, hättns dem Kind a Magnum gekauft.
[dmorcxa] (score 10, diepte 1) Der Kameramann
[dmpo2l0] (score 8, diepte 1) Wird man eigentlich gut bezahlt so als social media Wahlkampf Typ?
[dmq0mmj] (score 8, diepte 2) Ist es wirklich so schwer einen Scherz unter einem Scherzbild zu erkennen, ohne dass man gleich dann von "linker Hysterie" redet?
[dmp149f] (score 7, diepte 2) Ich wollt dir zuerst was anbieten aber ich glaub das brauch ich nimmer /u/captain_cocain_
[dmpvs9s] (score 7, diepte 1) ((((((links))))))
[dmpc71b] (score 6, diepte 1) Mag schon sein. Welche Wahrheit sprichst du in diesem Fall an?
[dmpvnvo] (score 5, diepte 1) Na, die FPÖ macht sowas natürlich nicht. Die machen sowas nicht die ganze zeit und ganz besonders damals als in der regierung warn
[dmq0o1k] (score 5, diepte 1) Willst du sagen, OP wurde von der SPÖ bezahlt?
[dmq0z26] (score 4, diepte 4) Außer als möglicherweise billige Arbeitskraft, die sich mit zunehmender Automatisierung und DoItYourself-Lösungen aber eh langsam erübrigt, würde sich kein einziger Nettobezieher "auszahlen", wenn man mal kurz die Nationalität vergisst...
[dmp8fiu] (score 4, diepte 1) I hab jetzt sogar mal a Twinni in freier Wildbahn gesehen!
[dmq2ybn] (score 3, diepte 2) Die affilierte Werbung dieses Subs geht in unsere Parteikassa.
[dmq1big] (score 3, diepte 2) Fragen? Keine!
[dmq3cp3] (score 3, diepte 2) Oder einen Becher Ben & Jerry's!
[dmq7zte] (score 3, diepte 2) Genau, Wassereis is für Plebs!
[dmpbj77] (score 2, diepte 1) What?
[dmq0orp] (score 2, diepte 1) [whoosh](http://i0.kym-cdn.com/photos/images/newsfeed/000/992/401/e37.png)
[dmq842p] (score 1, diepte 1) Der SPÖ ThinkTank dem der Twitter Account gehört ;)
[dmpz6fn] (score 1, diepte 3) Leider nicht, wenn man den kosten/nutzen faktor rechnen würde würde sich kaum ein flüchtling sich auszahlen, wenn man mal kurz die Menschlichkeit vergisst...
[dmq4f9p] (score 1, diepte 5) Das glaube ich nicht, nach der industriealisierung hat sich ein Mittelstand neben den Adeligen und Arbeitern geschaffen, man hat damals auch geglaubt das wir keine arbeiter brauchen, wir werden vil. Für rinige tätichkeiten keine mehr brauchen, aber es werden sich andere spaten auftun...
[dmqyo25] (score 1, diepte 6) Du glaubst also ernsthaft, dass in Zukunft die Nachfrage nach Personen, die jetzt schon wegrationalisiert wurden, bzw deren Fähigkeitsprofil primär für manuelle Tätigkeiten reicht, wieder so stark ansteigt, dass wir schlussendlich alle zu Nettozahlern werden und gemeinsam in den nationalen Sonnenaufgang reiten?
[dmp0w0s] (score 1, diepte 0) 3/5 Der zweite Satz wirkt irgendwie erzwungen, bzw. dass es 2 Sätze sind. Vl. eher sowas wie "Eis gibts nur für Leute die was leisten!"
[dmqmg0j] (score 1, diepte 3) Was hat dir denn am besten gefallen? Die Privatisierung, die kurzfristig (sehr wenig) geld gebracht hat aber schon mittelfristig gesehen absoluter bullshit war?
[dmqxeve] (score 1, diepte 2) na gott sei dank vergisst sich die intellektuelle elite nicht selbst zu beweihräuchern 😂
[dmq0lkd] (score 0, diepte 1) Weil die ÖVP konservativ ist, nicht liberal/libertär. Ihr Problem mit Sozialleistungen für Ausländer ist, dass die einen Anreiz sind für genau jene darstellen, die nicht vorhaben gesellschaftlich beizutragen, zu kommen und sie in Anspruch zu nehmen. Die ÖVP hat kein Problem mit dem Sozialsystem per se und hat, entgegen der linken Hysterie, noch nie dessen Abschaffung gefordert. Warum die Prämisse dieses Witzes auch Unsinn ist. Die sind nicht aus ideologischen Gründen gegen die Form und Größe gewisser Programme, sondern weil ihnen Anreizprobleme bewusst und Treffsicherheit wichtig sind. Ergo gibt es aus deren Sicht keinen Grund sich gegen gratis Bildung (ausgenommen tertiär) zu stellen. Oder von dem Kind erst einen Beitrag zu fordern.

Und ich persönlich bin gegen öffentliche Schulen und den Sozialstaat, also ist das wohl kaum ein Versuch die Schwarzen gut aussehen zu lassen, aus meiner Sicht. Nur ist die ÖVP nicht ansatzweise radikal.
[dmqrh7c] (score 0, diepte 4) So wie so ziemlich alles von Rot?
[dmq2co8] (score 0, diepte 1) Ich glaub die Linken sind alle klug genug um zu verstehen, dass das ein Scherz ist. Mit Ausnahme von dir, wahrscheinlich auch alle Rechten.
[dmq3eu3] (score -2, diepte 3) Wenn die Prämisse frei erfunden ist und nicht der Wirklichkeit entspricht, ja.
[dmphes6] (score -8, diepte 1) Weil sie es nach der schule hoffentlich werden?
[dmq0dl8] (score -8, diepte 0) Bezahlte Sozn mal wieder am Werk. Das kleine Kind hat Eltern, die haben ins System einbezahlt u zahlen darüber hinaus für die Sachen welche für ihre Kinder anfallen.

War jetzt nicht so schwer.

Nice try!
[dmpx9pe] (score -13, diepte 2) Bessere Zeiten. Um einiges.
[dmpat9h] (score -33, diepte 0) Lügen und Blödsinn erzählen, die Wahrheit nicht anerkennen wollen. Das sind die Stärken von Links

=== THREAD 1vwz988 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-08-24  SCORE: 0  REACTIES: 45
TITEL: Fußfetisch einer Kollegin oder alles normal?
POST (source_id=post):
Hallo,

es geht um meine Kollegin (44). Ich bin M 30 und wir sind beide verheiratet. Ich kenne meine Kollegin seit 6 Jahren, aber alles fing vor 4 Jahren an. Ich gebe zu, dass ich einen Fußfetisch habe, aber bei ihr nie drauf geachtet habe, da sie am Anfang auch eine Rolle für mich inne hatte, die mich eher bewertet hat. Aber es fing damit an, dass wir auf dem Parkplatz nach der Arbeit quatschen und wir kamen darauf, dass sie Knieprobleme hat und Einlagen tragen musste und sie eh nicht alle Schuhe tragen könne. Darauf sagte ich, dass das schon doof sei und viele Frauen eh ihre Füße nicht mögen würden. Sie sagte dann: "Ich finde schon, dass ich schöne Füße habe. Kannst dich im Sommer ja Mal davon überzeugen." Seitdem war dann mein Interesse geweckt. Also ich meine Referendarzeit bestanden hatte schenkte sie mir zusammen mit einer Kollegin eine Kiste. Darauf waren sie und die Kollegin. Ich kann es schlecht beschreiben... Darauf stand mein Vorname und "Schatz". Jetzt kann man das lesen als sei es mein Schatz oder ich wäre der Schatz.

Im Laufe der Zeit hat sie immer wieder etwas gebracht bzgl. Füßen. Auch in einer Besprechung sagte sie, dass sie kein Fußproblem hätte... Alle schauten sie an. Sie kommt halt immer auf Füße und Schuhe zu sprechen, aber sagt dann gleichzeitig, dass sie keine Schuhe hätte die schick seien und sie da auch gar nicht so wäre.

Vor paar Wochen brachte sie dreimal hintereinander etwas. 1 Woche: Sie sagte, dass sie keine schönen Schuhe hätte für so einen Anlass und sie auch nicht gewusst hätte was sie anzieht. 2. Woche: Sie würde in ihrem Garten immer Barfuß laufen, außer an einer Stelle wo nun ihr Mann von einer Biene gestochen wurde. Dabei lachte sie 3. Woche: Sie hatte Birkenstock an und sagte dann zu einem Kollegen : "Ich hab extra meine Ausgeh-Birkenstock an!" und er war total verwundert und es interessierte ihn null, sie sagte : "Ich dachte bei dir kann ich das machen, der nimmt mir das nicht übel."

Zuvor waren meine Kollegin und ich zusammen draußen, da kam meine Frau ich winkte ihr und sagte zu meiner Kolleg: Die kenn ich doch.. und meine Kollegin: "Die mit den schönen Beinen..."

Auch als es so heiß war mit 38 Grad hatte sie immer geschlossene Schuhe an bis auf den letzten Tag vor dem Urlaub, wir waren bei einer Besprechung allein und sie hatte die Birkenstock an. Als ich zu ihr ins Büro ging saß sie mir gegenüber und machte die Tür zu, obwohl wir ganz allein im Gebäude waren.

Es gibt noch mehr seltsames Verhalten. Auch anderen ist das aufgefallen. Was denkt ihr? Provoziert sie extra? Ist es einfach unbedarft?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p5kqo4r] (score 27, diepte 0) Für Fanfiction gibt es extra Unter
[p5kqr5e] (score 20, diepte 0) Was zum fick bin ich lesend
[p5kr1at] (score 13, diepte 0) Du reagierst stärker auf alles, was mit Füßen zu tun hat, weil du darauf stehst. 

Das ist wie der Effekt, wen man überall schwangere Frauen sieht, weil man selbst ein Kind möchte. 

Das mit der Schatzkiste ist unbedarft. 


Insgesamt wirkt sie wie eine Frau, die gerne & vermutlich viel Schmarrn über den Tag verteilt redet und du springst darauf an, weil du auf Füße stehst. Its not that deep.
[p5kqzog] (score 10, diepte 0) ![gif](giphy|A2g00mnknAwCxg2ams)
[p5kqwcg] (score 8, diepte 0) Hand aus der Hose beim Schreiben!
[p5kr1ln] (score 7, diepte 0) https://preview.redd.it/1l805dk8zalh1.jpeg?width=640&format=pjpg&auto=webp&s=2a5389576b0b1658d9f8b8a8fe29181095f6e549
[p5kqvdn] (score 6, diepte 0) Ran da. Sie will, dass du ihre Füße leckst
[p5ks6y7] (score 5, diepte 0) Oh boy, du interpretierst da zu viel rein.    
Nein, sie will nicht das du ihre Füße begrabscht.
[p5kqwdp] (score 4, diepte 0) Oh man, bin ja auch selber Schuld dass ich ein Smartphone habe….
[p5kr1oi] (score 4, diepte 0) Ich glaube eher du lebst hier deinen Fetisch aus mit dieser Geschichte.
[p5kqzyb] (score 3, diepte 0) Ich glaub du bist fußgeil und sie achtet einfach aufs äußere aussehen. Lese da kein „bitte achte auf meine füße“ deiner kollegin
[p5krajs] (score 3, diepte 0) Digitaler Fußabdruck!
[p5kt979] (score 3, diepte 0) ![gif](giphy|TI3Gq5V0x748kuYaHT)
[p5ku7yz] (score 2, diepte 2) sagt einer, der in einer Fantasiewelt lebt.
[p5l5awl] (score 2, diepte 4) Beitrag durch Moderator entfernt sagt alles.
[p5l6w9x] (score 2, diepte 6) Ich hab gar nichts gemeldet. Aber offenbar bin ich nicht der einzige, der deinen Post als geistigen Dünnschiss gehalten hat.
[p5l8kft] (score 2, diepte 8) Alles gut soweit bei mir. Und jetzt kusch kusch mach den gleichen Beitrag auf in irgendeinem anderen Sub um bisschen Karma zu farmen (oder was auch immer).
[p5kr917] (score 2, diepte 0) Also ich kann mit Füßen gar nix anfangen. Insofern betrachte ich das emotionslos. Kann es sein, dass du das einfach deutlich überbewertest aufgrund deines Fetisch.

Ich habe eine Abneigung gegen Füße und kriege im Sommer das Kotzen. Aber mit ist aufgefallen, wie präsent das Thema auch in der Kommunikation ist. 

Und falls es kein Zufall ist: Will sie dich vielleicht nur etwas ärgern, aus der Reserve locken?

Andererseits: du bist verheiratet, was juckt es dich?
[p5kswyu] (score 2, diepte 1 OP) Wie gesagt es fällt auch anderen auf!
[p5krmwe] (score 2, diepte 0) Man kann nicht wissen, ob das alles Projektionen eines Fußfetischisten waren, oder ob sie tatsächlich „provoziert“. Jedenfalls hat sie keine Abneigung ihren Füßen gegenüber. Du könntest ja ein Kompliment an ihre Füße bringen und schauen, wie sie das findet :) Vielleicht werdet ihr ja eines Tages Fußmassagen-Partner
[p5krwe8] (score 2, diepte 0) ![gif](giphy|26xByFvrI1MQvtlDO)
[p5kv2ag] (score 2, diepte 1) Anal? Ich dachte du stehst auf Füße?
[p5kxc8e] (score 2, diepte 2 OP) Danke, dass du meinen Kommentar über Textverständnis so schnell und fehlerfrei bestätigt hast.
[p5n2x1e] (score 1, diepte 1) Dein Beitrag wurde gelöscht weil er die Grenzen des guten Geschmacks überschritten hat oder dem Thema des Threads nicht angemessen ist.

Satire und Ironie sollte möglichst mit einem /s gekennzeichnet werden. Das schützt aber nicht grundsätzlich vor Löschung.

(Regel 6: Bleibt anständig!)

Wenn du glaubst, dass es sich um ein Missverständnis handelt, kannst du dich gerne beim Mod-Team melden.
[p5mey1i] (score 1, diepte 7) Dein Beitrag wurde gelöscht weil er die Grenzen des guten Geschmacks überschritten hat oder dem Thema des Threads nicht angemessen ist.

Satire und Ironie sollte möglichst mit einem /s gekennzeichnet werden. Das schützt aber nicht grundsätzlich vor Löschung.

(Regel 6: Bleibt anständig!)

Wenn du glaubst, dass es sich um ein Missverständnis handelt, kannst du dich gerne beim Mod-Team melden.
[p5kt0df] (score 1, diepte 1 OP) Hmm seltsam, dass es auch anderen auffällt die wohl keinen Fetisch haben
[p5ktfmr] (score 1, diepte 2) Okay.
[p5n6bll] (score 1, diepte 2) Auffallen ja aber ich mag es zu bezweifeln dass die sich so viele Gedanken darüber machen wie du es gerade machst.
[p5kttb6] (score 1, diepte 1) Der war gut.
[p5kteep] (score 1, diepte 1 OP) Können hier eigentlich manche nicht lesen!? Es fällt auch anderen auf und die haben mich gefragt, ob mir das aufgefallen wäre.
[p5kxvrx] (score 1, diepte 0) Wenn es allen anderen auffällt, warum brauchst du dann die Validierung durch random dudes auf Reddit. Vergiss mal kurz deine Ehe weil die Füße ja so geil sind, lutsch sie wund und alles ist gut
[p5kybai] (score 1, diepte 1 OP) Wieso so aggressiv? Wieso sind alle so aggressiv und herablassend? Ich habe hier nichts geschrieben, dass ich iwas lutschen will etc. Manche Situationen war mir auch unangenehm... Tolle Subs in denen man 0 Austausch erfährt
[p5kzf4u] (score 1, diepte 2) KEINER der Kommentatoren hier ist ist der Ansicht, dass ihr Verhalten gezielt ist.

Die entsprechenden Antwort nimmst du offensichtlich nicht für voll. So kommt es rüber. 

Und natürlich werden die Kommentare dann irgendwann weniger wohlwollend. Warum postest du hier, wenn du alle Antworten negierst? 

Entweder nimmst du die Antworten und hinterfragst deine Einschätzung (und die deiner Kollegen) oder du verzichtest hier drauf zu Posten und machst mit den Füßen was auch immer du mir Füßen machst. 

Wobei für mich die ganze Diskussion hinfällig wäre, wenn ich verheiratet wäre.
[p5l00i1] (score 1, diepte 3 OP) Es waren 0,1 Antworten die iwie Sinn machten und die direkt aggressiv antworteten, ohne das ich darauf reagiert habe. Zumal dann die Behauptung aufgestellt wurde, es wäre nur meine Sicht. Unter den Kollegen sind auch Frauen, die das Verhalten sehr seltsam finden. Darauf wird überhaupt nicht eingegangen... Dann Behauptungen alles sei erfunden. Ich hab das geschildert, wie es passiert ist. Iwas hinzuerfunden habe ich nicht.
[p5l1go0] (score 1, diepte 5 OP) Und was machst du? Also ich hab heute einen freien Tag und war eh in der Bahn 🤷🏼‍♂️😅
[p5ln1v1] (score 1, diepte 6) Bin arbeitslos xD
[p5lgwu4] (score 1, diepte 0) Dein Beitrag wurde entfernt, da er gegen unsere Regel zu sexuellen Inhalten verstößt.

Beiträge mit übertrieben sexuellem Fokus oder Fetisch-Inhalten sind bei r/fragtmaenner nicht erlaubt.
Das schließt auch Fragen ein, die eher auf Reiz als auf Austausch abzielen.

(Regel 5: übertriebene Fetischfragen, übertrieben sexuelle Inhalte)

Wenn du Fragen zur Entscheidung hast, melde dich gern beim Mod-Team.
[p5kt1gc] (score 0, diepte 1 OP) Wenn du kein Leben hast
[p5kuqg2] (score 0, diepte 3 OP) Wenn das für dich schon eine Fantasiewelt ist, muss dein Alltag echt verdammt langweilig sein.
[p5l6lca] (score 0, diepte 5 OP) Sagt vor allem alles über deine Reddit-Kenntnisse. Der Bot löscht automatisch, wenn Trolle wie du einen Post massenhaft melden, weil sie mit der Realität nicht klarkommen.
[p5l7ujl] (score 0, diepte 7 OP) Hoffentlich konntest du mit diesem Kommentar dein Ego für heute wieder ein bisschen aufbauen
[p5kt7w5] (score 0, diepte 1 OP) Nö
[p5l130a] (score 0, diepte 4) Na was erwartest du auf Reddit? Wer am Montag Vormittag auf deinen Post antwortet ist entweder arbeitslos oder begeht Arbeitszeitbetrug. Alle anderen Möglichkeiten (Urlaub, freiberuf) halte ich für fast ausgeschlossen, weil solche Leute besseres zu tun haben.
[p5kt62c] (score -1, diepte 1 OP) Ah cool, dass du dich offenbarst... Danke
[p5kt491] (score -1, diepte 1 OP) Dann ließ richtig, anderen fällt es auch auf
[p5kth06] (score -3, diepte 0 OP) Ich glaube, dass hier ganz viele Analphabeten schreiben und lesen

