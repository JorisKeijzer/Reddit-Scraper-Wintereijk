# Label-batch batch_0324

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
Schrijf het resultaat naar `batch_0324.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1wr7sms, 1v9i1u5, ry4fuk, idgmq1, ushwyk, 1qssluf).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1wr7sms ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-09-27  SCORE: 25  REACTIES: 38
TITEL: What are some things you do to help with foot pain?
POST (source_id=post):
Only been in an FC for a year and the foot pain is unreal

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pcagp4y] (score 26, diepte 0) Work longer. The blood bags become a familiar squish. You won't notice it in a few years.
[pcaustv] (score 24, diepte 0) As weird as it sounds, compression socks, the girly ones that go all the way up your calf. And calf raises during the day. It sounds weird, but actually it’s a documented technique for jobs with long standing hours. Keeping blood from pooling in your ankles and feet helps more than you might think.
[pcb4n20] (score 13, diepte 1) YOU BE WHAT
[pcaqh0o] (score 11, diepte 0) Take a 15 min unpaid break during Q4
[pcaxxaw] (score 10, diepte 0) Gel insoles. Also depends on the shoes/boots you normally wear. It takes around a month to break them in
[pcbfmj3] (score 7, diepte 0) Amputation. No feet. No feet pain.
[pceh1vb] (score 7, diepte 0) Try size 'wide' shoes. Buy new insoles every few months. Wear thick, cushioned socks.
[pcacyre] (score 6, diepte 0) Ibuprofen
[pcafj51] (score 6, diepte 0) Bio freeze
[pcbqd6a] (score 6, diepte 1) In addition to calf raises, also do the opposite movement where you keep your heels on the ground and raise your toes
[pcb6sbl] (score 6, diepte 0) I’m a big person have been there for a couple of years and perform well. Personally compression socks are key. I find insoles uncomfortable with my choice of safety shoes. Oh and keep moving just keep moving. Don’t forget to stay hydrated properly too.
[pcdkm9y] (score 6, diepte 0) I will chime in to second (or third etc) what many have said :

1)compression socks - these will help you feel better and help prevent varicose veins long term.

2) insoles, I use the Protalus ones we are given as part of the credit each year, but make sure that what you use works for you. Specific needs may require a different approach.

3) shoes/boots: I have worn safety toe boots for a long time, so I am used to the weight of them. They generally give better ankle support than what a low top tennis shoe style will, obviously. Also, I wear Keen Cincinnati and the wedge sole on these is the most comfortable for me and more cushion for my feet so long term they feel better. They are above the yearly limit, but when you wear them 40+ hrs a week, it’s a good idea to spend a little extra to make sure your shoes/boots are comfortable for you.

4) speak with Amcare about any tips they may have, and they can possibly help see if there may be something beyond just normal pain from being on concrete floors all day, like plantar fasciitis etc. 

5) stay hydrated and use NSAIDS as needed, but don’t over do them. Constant pain or high levels of pain mean you likely need to find out the problem rather than just dulling the pain, and long term it will get worse and tear up your body. 

6) if you feel your safety shoes are worn out and need replacing before your new credit is available for Zappos, speak to your manager or Safety. They can write a ticket to get you a new credit to be able to order new shoes before the annual one shows up every January.

7)I also wear a knee brace, just a compression brace. It is a lot of lifting over a day/week etc and it can help your legs in general feel better. 

8)change your socks if needed during the day, whether they are compression or not. Dry socks part way through can be really nice if you are getting sweaty feet every day. Look into socks which let your feet breath better and don’t just soak up sweat and dry slowly. Cotton can be bad for this, and wool is much better for comfort and breathability. Yes, wool. Correctly made wool socks are great at regulating temps whether hot or cold, and keep you comfortable and not hot or cold. I wear wool compression socks (granted even the wool ones are typically a blend and also have other things like spandex etc with the wool so you may have to experiment with what works for you best) and my feet stay comfortable in heat and cold and they stay dry as well.
[pcb7xpc] (score 5, diepte 0) Get a lacrosse or tennis ball and use it to roll out the bottom of your feet which will relieve any tension and tightness. Also try soaking your feet in warm water with Epsom salts for 15 minutes.
[pcd5cg7] (score 4, diepte 1) this one, clock out and use the upt it helps a lot
[pcb6v1o] (score 4, diepte 1) I agree.
[pcaftvn] (score 3, diepte 0) Zappos offers free foot shoe insoles the $60 one.(Green).
[pcayp8g] (score 3, diepte 0) I buy memory foam insoles that helps
[pchwlet] (score 3, diepte 1) I can walk around all day. Standing still kills my feet
[pcbczx1] (score 3, diepte 0) Are your feet swelling?  I've been on my feet for 30 years now on jobs and that's just started to happen to me.   Get compression socks.  

Also make sure your safety shoes are the right size.  You may need a wide.  Getting a 4E wide if your safety shoes pinch is a gamechanger.  Safety shoes will \*\*murder\*\* your feet if they're the wrong size.  Also get a soft insole, or maybe 2.  I have 2 Dr Scholl's inserts in both of my shoes.
[pcdnmyk] (score 3, diepte 0) Fill a bottle with water and freeze it. Every day before and after work, roll it under your feet.
[pcg1ztj] (score 3, diepte 0) You need to raise your feet above your torso at night or before bed. And it alleviates all the foot pressure.  Also. Turmeric helps. It’s a supplement.   Also geln helps. The gel insoles. Also not doing the flamingo when standing. Keep the weight on both legs not one w your other on a step or footing place type thing.   Me mindful how youre walking and putting your weight.   If you are a flat footer or if you pigeon walk or dont heel roll into the front of the foot.  Practice walking foot placement for best weight support and lessoning inflammation. Dairy products create inflammation and make ligaments or joints stiff.  Buying shoes w arch support helps. Stop wearing sandals or walking barefoot.   If you go running. Stop running on pavement or cement and run on grass or dirt something not so solid like cement.   Fish oil helped me w joint soreness.  But you need to raise your feet higher than your torso to lessen the pressure on the feet.
[pcawnqu] (score 2, diepte 0) Diclofenac gel. NSAIDS before shift. Insoles. Steroid shots if none of the above work.
[pcbqgut] (score 2, diepte 0) Number one technique is rolling a ball or water bottle around with your feet and toes
[pcbyqzn] (score 2, diepte 0) Well where is the pain located? If its the tip of the toes you need a different pair of safety shoes.
[pccfk82] (score 2, diepte 0) When ordering your safety shoes, get a half size bigger than your street shoes. Your feet will swell throughout the day.
[pccjr4l] (score 2, diepte 0) A good pair of insoles for your foot type, yes. You need to know what type of feet you have and get the right insoles. Also, get extra-wide shoes. For the shoes, though, you may need to try different options and see what works best. Maybe you just need to go up a width, or maybe your regular width is fine. But trust me on the insoles. Don’t be cheap with those.
[pcclnp6] (score 2, diepte 0) People already mention compression socks, ibuprofen, insoles, proper shoes. I’ll add on salt soaks with vinegar after shift and try ankle ktape. It’s like $20 for 30 or something and they stay on several days. If your pain is from tendinitis that’s a game changer
[pcct4hd] (score 2, diepte 0) I do 30K+ steps every night and after 11 pairs of shoes I finally found the airwalk mongos. Im using them with the stock Insoles and have been complaining way less about my feet. If you’ve always struggled with foot pain you may want to research orthopedics.
[pcdcanc] (score 2, diepte 0) go to amcare and utilize them ice packs. or just purchase dr scholls
[pcg24k8] (score 2, diepte 1) Also rolling things w your foot like this person said is very beneficial.
[pcghrzz] (score 2, diepte 0) Wider shoes and insoles for sure!!! Dr. Scholes however you spell it.
[pch7il5] (score 2, diepte 0) Roll your feet out in wellness!
[pcackca] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[pcbhygu] (score 1, diepte 0) Keen Utility Boots (Any work Boots, Not that Zappo BS) and SuperFeet, I dont have foot pain anymore. Wearing shoes is cool and all but they don't have standing support which is important. Also get some Sweat Wcking work socks none of that Temu bullshit either.

And keep IB in your locker just in case. 

Oh one more thing you can add foam to the bottom of the boat sole is your feet are that sensitive but I dont find the need
[pcatowp] (score 0, diepte 0) Go to your doc and get forms filled out for a permanent accommodation to allow regular shoes with plastic metatarsal guards. For your plantar fasciitis or your flat feet or your whatever.  Then get some nice walking shoes like hoka or brooks.  

While you’re there get the permanent accommodation for bone conducting headphones so you can listen to music everywhere. Because of your anxiety or ptsd.
[peoe4sj] (score 0, diepte 0) On top of the compression socks and insoles, a foot massager mat at home made a big difference for me. After a long shift you just step on it — the raised nodules target pressure points on the soles and help with circulation. It's passive, so you can use it while watching TV or eating dinner. Here's the one I have: https://uja828-at.myshopify.com/products/walk-stone-foot-pain-relief-massager-mat
[pcbye7m] (score -1, diepte 0) Kratom

=== THREAD 1v9i1u5 ===
SUBREDDIT: r/Warehouseworkers
DATUM: 2026-07-29  SCORE: 13  REACTIES: 38
TITEL: Warehouse workers! What insoles actually saved your feet? Need insole recommendations for 10-14 hr shifts on concrete floors my feet are KILLING me
POST (source_id=post):
I just started working in a warehouse where I'm on concrete floors for 10-14 hours a day, the pain I have in my feet after a shift is literally unbearable. I feel the most pain mainly the heel and middle in the bottom of my feet. I'm looking for insole recommendations from people who work long shifts in warehouses, factories, places with concrete floors, or similar jobs. Reducing pain and comfort is my biggest priority. If you've found an insole that genuinely reduced foot pain, I'd love to know:

* ﻿﻿What brand/model do you use?
* ﻿﻿How long have they lasted?
* ﻿﻿Are they worth the price?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p0dzfni] (score 7, diepte 0) Reebok Sublite safety toe shoes with Dr Scholl's work insoles. Better than the original insoles, and waaaaaay better than Skechers Cankton steel toe shoes
[p0dw03a] (score 5, diepte 0) Getting good shoes or boots is the key, I prefer red wings myself. If you want expensive insoles i found foot levelers work quite well.
[p0em00i] (score 5, diepte 0) Quality think hiking socks will also save you.
[p0dxtew] (score 4, diepte 1 OP) Thanks! I’ve always worn shoes-trying boots did not even cross my mind, but at this point I’m open to trying anything and everything so I definitely will be giving boots a shot. I appreciate the advice!
[p0dxfkw] (score 3, diepte 0) I've said this before, but Michelin makes boots and they are my favorite. Still using the stock insoles after 1.5 years. If your company has a boot voucher get a pair.
[p0dz697] (score 2, diepte 1 OP) OK, I will definitely be taking a look at their website thank you!!
[p0e1dq6] (score 2, diepte 1 OP) I did purchase some Dr. scholls insoles right after work today. I Will try them out tomorrow and see how they feel. I will look into the Reebok, sublite safety toe shoes as well thanks for your advice!
[p0ejpm1] (score 2, diepte 1) This is the answer. I love my Reebok sublite with DS
[p0dzg7f] (score 2, diepte 0) Good shoes are going to matter more than insoles. What are you wearing? Are they shoes or boots? St33l/composite toes or unneeded? What kind of work are you doing and are you doing heavy lifting? I found boots are a lot better for my feet and ankles, but that's not the case for everyone. 

That said, I use heel pain insoles. Even the cheap Target brand ones have worked great for me but the Dr. Scholls onces have been the best. Read the packaging. I think they recommend replacing them every 3-6 months. I bought the expensive ones you get from standing on the machine and measuring your foot. Didn't really notice a difference.

Do you do any stretches or care for your feet after work? Roll them on a tennis ball or frozen water bottle. Sit on the floor with your legs straight, wrap a towel around toes/ball of your foot and gentle pull back towards your body on either towel end with your hands.
[p0dzlp3] (score 2, diepte 0) Thorogood wedge sole with a moccasin toe. Great on concrete and rough terrain.
[p0e2q3e] (score 2, diepte 1 OP) Definitely going to try getting some boots I will try the moccasin toe and see if it helps, thank you!!
[p0fkiuc] (score 2, diepte 2) Moc toe is the style.  The wedge sole is the important part.
[p0e2bs4] (score 2, diepte 1 OP) OK, I appreciate the warning. It didn’t cross my mind that it might take time to adjust, and that the pain could be because my feet aren’t used to it yet. I am definitely willing to try anything so I will be elevating my legs after work! Super appreciate the feedback!!
[p0e33de] (score 2, diepte 0) Red Wing Shoes offers a premium footwear experience defined by heavy-duty, American-made durability, tough initial break-in periods. 
                           ExperienceIn-Store Scanning: 
Stores utilize the Ultimate Fit Experience digital 3D scanner to map foot pressure, arch height, and stride characteristics.
Sizing Realities: 
Many classic models run large or narrow initially, requiring a notorious break-in phase where the thick leather and cork footbed slowly mold to your unique footprint.Performance & WearDurability: Built with heavy-grade oiled leathers and Goodyear welt construction, making them fully resoleable for years of extended life.
Sole Trade-offs: 
Soft wedge soles provide incredible all-day comfort on hard flat surfaces but tend to wear down faster than lugged heels.
[p0evow4] (score 2, diepte 0) I wear New Balance 626s and have for years
[p0fwcm8] (score 2, diepte 0) Also consider bringing a spare pair of socks and changing them halfway through your shift , or maybe changing shoes too .

I prefer boots over shoes because I like the ankle support 

My latest favorite is Keen Pittsburgh with the composite toe
[p0e1188] (score 1, diepte 1 OP) I’m wearing some random steel toe shoes I was given by the last manufacturers I worked with. There is occasional heavy lifting, but not much, mostly just walking and standing on my feet all day. I don’t do any stretches after work, but I will probably start thank you for the recommendation! I did purchase a doctor Scholls insole after work today at Walmart but haven’t tried them yet- I figured it’s worth starting out with something cheap rather than going straight for the expensive ones that might not even work for me.
[p0e4751] (score 1, diepte 2) If safety toes are required and they allow it, highly recommend composite toes. They're a lot lighter for walking. I also do some work in a freezer so the steel toes get cold. If you have the money for new shoes look for something with good arch and ankle support. I usually spend about $90-$150 on a decent pair of composite toes but my work also provides a stipend to replace them every year. Even if they're not super worn on the outside, the inside is usually pretty done after 6mo to a year. I cycle between two pairs so I make mine last closer to two years. The inserts definitely help but you need both a good shoe and good insole to really make a difference.

My work does stretches together as a group before starting the shift but highly recommend finding a full stretch routine for yourself at the end of the day. Also what they call "micro stretches" through out the day. They're as simple as pulling your fingers back to stretch your wrist or doing ten calf raises during a lull. Your legs and back will thank you for stretching, even if you don't think you're sore or tight there. I do a lot more foot and ankle stretches than a lot of people but I have some issues from injuries and being flat footed already.
[p0e02m0] (score 1, diepte 0) I wear Keen Arvadas w/superfeet insoles I bought cheap. I weigh 260 lbs and walk 8-10 miles a day in a factory and don't think about my feet much (I don't do much more than walk around though.)

If you just started it's gonna take a week or two to  get used to it. Elevating your legs after work can help your general wellbeing.
[p0e325n] (score 1, diepte 0) I started using superfeet insoles paired with darn tough wool socks a few years back and it’s been a life changer for me. Also try to add some stretching into your daily routine.
[p0e9rp0] (score 1, diepte 0) Good shoes are important, good insoles are important, but the single best thing you can do with insoles is to get two. 

Swap them out max every other day. The foam gets deformed after a 8-12 hour day and isn’t fully back to itself after 12 hours off your feet. If you swap them out you’d be amazed how long they stay feeling brand new.
[p0eeqqs] (score 1, diepte 0) Stepprs from Amazon lol, they’re nice and comfy, and I don’t have heel pain anymore after a long shift on my feet. I only got them because I saw the advertisement for them like 200 times. I think it was 25 bucks all together including shipping
[p0eer1t] (score 1, diepte 0) I rotate between Dr. Scholl's Heavy Duty, Adapts to You, and Work insoles.  My massive weight and working style causes me to wear out insoles fast so I purchase new ones at the end of the month.
[p0ejlv9] (score 1, diepte 0) Dr scholls active wear. I replace every work shoe with them.. before that, the arches of my feet would die everyday
[p0eldds] (score 1, diepte 0) Nothing works.  People are lying.  Your body is not designed for this level of abuse.  Only thing that objectively works is Tylenol or losing a lot of weight.  That’s it
[p0ez6ea] (score 1, diepte 1) True, I lost 15kg/33 lb and the problem went away . Put 7 or 8 kg back on and the pain came back as well.
[p0itg9d] (score 1, diepte 2) it's simple math.  these jobs are not sustainable but if you want to last you can at all be above 160 and even that's pushing it
[p3uu2od] (score 1, diepte 3) Tiny people in warehouses suck. They get all the easy lighter work while people that are even the same weight but don’t look like a toothpick get tasked with the more laborious tasks. Sorry random lil rant
[p0f2fad] (score 1, diepte 0) They aren’t insoles, but I got a pair of New Balance Fresh Foam 860’s about 3 months ago, and they are like walking on clouds. I got them at a Marshall’s for $60. I’m easily clearing 12-15k steps a day on the clock, I’d definitely say they’re worth the price. 

My warehouse doesn’t require steel-toes, though, so I’m not sure if insoles are your only options.
[p0ficgd] (score 1, diepte 0) Try Johnson Technologies in Nashville.  Their insoles are made exactly for this.  They work.
[p0fpprl] (score 1, diepte 0) Hoka Bondi 9
[p0fu6uy] (score 1, diepte 0) Dr schools pro made boots stop hurting my feet.
[p0g3g1b] (score 1, diepte 0) I do just fine on the Reebok memory tech ones they come with on the work shoes.
[p0g620o] (score 1, diepte 0) I like the timberland pros
[p0gpk7j] (score 1, diepte 0) Megacomfort insoles.
[p0hnryn] (score 1, diepte 0) Copper fit work insoles and New Balance Fresh Foam work boots
[p0ica4k] (score 1, diepte 0) Sorbothane double strike
[p0ksmbv] (score 1, diepte 0) Idk what they are but they're knock off Dr. Scholls work insoles that i found at the Dollar General store for 5 dollars! The package was yellow and black i believe.They were the best i ever had and I've tried them all, even some made for my feet. I haven't seen them in about a year so I'm sorry I can't tell you the brand but if I ever find them again I'm buying them up. It's not always about how expensive they are. Just try them all until you find the ones right for you.
[p0mbw1t] (score 1, diepte 0) Buy a pair of steel blue boots. Go into a store and get fitted for the correct size.

That single action will be the best single action you could possibly do, that will completely transform your comfort forever. 

Don't be concerned that in a very little amount of time, your notice your work boots turned into your everything boots, and spend close to 15 hours a day on your feet, and are the first choice of footwear for almost anything on weekends too.
[p1k5hir] (score 1, diepte 0) YES!! I've tried every brand of insoles on the market. Ultimately, I switched from my custom orthotics to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and knee pain). These are made from cork so they mold to your arch and absorb shock/impact & add stability. a bit pricey but obviously way more affordable than custom, and really comfortable. These lasted about 9 months for me.
[p1y45ri] (score 1, diepte 0) Before spending big on insoles, I’d check the safety shoes themselves. Randomly supplied shoes may simply be the wrong size or shape, and an insole can’t fix a poor fit. Look for one supportive insole rather than stacking anything over the original, and check it from the inside and front to make sure the arch actually reaches underneath your foot. A polyurethane foam usually holds up better than cheap soft foam across long shifts. Stretching and massaging the calves can also take some load off the heel and arch. Since you’ve described the pain as unbearable,
[pb7jvnr] (score 1, diepte 0) For ten- to fourteen-hour warehouse shifts, judge an insole by how it feels near the end of the day rather than by the first few minutes of cushioning. Make sure it keeps the heel secure and does not crowd the toes, and replace worn-out shoes when the midsole has broken down. For that much time on your feet, Stride Soles seems well worth considering. It's a custom orthotics company, and I've heard excellent things about its custom insoles for personalized fit and support through long workdays.

=== THREAD ry4fuk ===
SUBREDDIT: r/Construction
DATUM: 2022-01-07  SCORE: 5  REACTIES: 38
TITEL: Do you change boot insoles or deodorize them to avoid feet smell?
POST (source_id=post):
I need seasoned advice here, my hallways and room smell like cheese. Roommates aren't too happy either

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hrmn7lk] (score 11, diepte 0) 2 pairs of boots helps too
[hrms65e] (score 5, diepte 0) Nope, my boots are harmless no matter how long i keep them on and how sweaty i get. However, my armpits have been found to be non compliant with the Geneva treaty. Washing machine has to be certified by the NSA and  nuke codes must be dialed in before processing a single t-shirt from work
[hrmerol] (score 4, diepte 0) Put them on a boot dryer
[hrmmpmu] (score 4, diepte 0) Boot dryer every night after work
[hrn8mtf] (score 4, diepte 0) I use a boot dryer year round. And also use the gold bond kind of powder inside my shoes each day. Seems to keep my feet smelling okay and my shoes last longer. I love putting on warm shoes/boots each morning. Good way to start the day
[hro8nx2] (score 3, diepte 2) Yes. Everyday. It dries the sweat and prevents the smell
[hro1dys] (score 3, diepte 0) Gold bond footspray & drymax socks are a bulletproof combo for resolving this.
[hrmftyt] (score 2, diepte 1) Boot dryer for the win everytime
[hrns0x3] (score 2, diepte 2) Boot stores usually sell them idk exactly where I’m in the US. They’re worth it my boots don’t stink
[hrndyp2] (score 2, diepte 1) Boots needs rest!
[hrn55ka] (score 2, diepte 0) ...boot dryer. Another method is pulling out the insoles to allow a "better drying" of the boot and the insoles. Also perfect socks for you, ones where you are not sweating too much to create the extra stink.
[hrnlz53] (score 2, diepte 0) Boot dryer.. every day Best $30* spent. Boots will last longer and smell better. Bought two one for work boots and one for my shoes/slippers. To help with your feet smelling have you tried Wool socks? Darn though are highly praised, but I also like grip 6 socks too both come with a lifetime warranty.
[hrnohkf] (score 2, diepte 0) Pro tip: Freezing your boots will kill off the sweat loving fungus that’s smelling them up.
[hrntmcz] (score 2, diepte 0) Take a shower before going to work.

My boots have never smelled ever
[hro2iy2] (score 2, diepte 0) Deodorizing your boots won't do much if they're already stinky.

Personally, I have 3-4 good-quality insoles I rotate them every week or so. I use isopropyl alcohol to clean them in between (you can make your own or get rubbing alcohol like [this](https://www.amazon.com/MG-Chemicals-Isopropyl-Electronics-8241-475ML/dp/B085VHNTDK/ref=sr_1_10?crid=1LXOPOZSO17GW&keywords=rubbing+alcohol+spray+70%25&qid=1641578910&sprefix=rubbing+alcohol+spray+70%25%2Caps%2C123&sr=8-10) one.)

I make my own since it's cheaper and I use it a lot.

**It might sound like a little bit of work but it was worth it. Trust me, my feet use to stink badly and worse is that I would pass that stink to my other footwear.**

Not to mention the possibility athlete's foot infection. Two years ago it got so bad, my toes were bleeding from so much scratching.

If you get an alcohol spray you can use it to [disinfect the work boots](https://youtu.be/OJIIZuw7YS8) as well.  


*Post Edi*t: Also, just like others have mentioned, have a pair of boots too. It's the best investment you can do this year for sure.
[hroaoq2] (score 2, diepte 0) Disinfecting spray helps a lot. Lysol and the like
[hrobsj0] (score 2, diepte 0) My boots smell like weed it’s terrible.
I’m a PM so when I go from site to office everyone looks at me like I just smoked a fat one.
[hrpo26p] (score 2, diepte 0) I do neither, I wear real cotton socks then wool socks on the outside both minimum 80% natural fibers. My feet never smell anymore and they used to smell like death. Yes wool socks at summer they keep the heat out and wick water away from the skin.
[hrpqm1q] (score 2, diepte 0) Lotrimin powder or any brand that has “tolnaftate” in it. Good healthy sprinkling, then shake em around but close the top of the boot first. Then just put em on and go to work, few times a week should do it
[hrmdypn] (score 1, diepte 0) I put tea bags in mine…works good
[hrobrsr] (score 1, diepte 2) Wal-mart, some grocery stores, pretty much anywhere you can by boots and such. Although I don’t know about Canada eh. Also, I always just leave my work boots in my truck. In summer I wear my street shoes to the truck and back, in winter I have my slip on boots. If I’m not in a rush to get home, some times I’ll sit on the tailgate with my boots off and let the ol’ dogs air out a bit.
[hro3zzh] (score 1, diepte 1) Even when not wet?
[hrob4fu] (score 1, diepte 3) Good to know, thanks.
[hro37q8] (score 1, diepte 1) \^\^\^This
[hrmsh4g] (score 1, diepte 0) Boot dryer!
[hrn3ndm] (score 1, diepte 0) Try darn tough socks.
[hrn9p6k] (score 1, diepte 0) Wash your feet
[hrnbkol] (score 1, diepte 1 OP) Well, duh.
[hrneowt] (score 1, diepte 0) Odor eaters powder to start.

Tinactin or generic equivalent for your athletes foot.

Get going
[hrnf77s] (score 1, diepte 0) I use order eaters powder every so often. Seems to work.
[hrnldi3] (score 1, diepte 0) Foot Sense powder on Amazon works amazing
[hrnyzkc] (score 1, diepte 2) Your boots aren’t what’s smelling. It’s what’s inside the boots. Take a shower.

Sweat doesn’t smell. Bacteria does. Clean socks every day, shower before work to neutralize and remove bacteria and you will not have this issue.
[o2ufe3p] (score 1, diepte 3) gee it must be nice to be so perfect AND odor free
[hrqaxq5] (score 1, diepte 0) Though it’s not going to fix your issue, you should replace your insoles every 6 moths at the longest. If you only have one pair of boots probably change them sooner
[hrs14ik] (score 1, diepte 0) I’ve got two things. First, make sure you wear crew length socks. If your socks don’t extend a few inches above the top of your boots, they can’t wick the moisture up and out. Secondly, along the same lines as the boot dryer, lay your boots on their side when you take them off, and take the insoles out. The moisture can escape easier.  Wet boots will literally dry in half the time laying on their side vs. standing up. I don’t pull my insoles every time, usually a couple times per week, but definitely if I’ve gotten wet that day.
[hrt762d] (score 1, diepte 0) Yes change insoles often but also feminine pads work great for absorbing moisture and odor
[hrnnlad] (score 0, diepte 1 OP) Where do I get one not online? I'm in Toronto
[hrnni89] (score 0, diepte 2 OP) Noted
[hrnuetc] (score 0, diepte 1) Then You could’ve probably just kept scrolling

=== THREAD idgmq1 ===
SUBREDDIT: r/electricians
DATUM: 2020-08-20  SCORE: 40  REACTIES: 38
TITEL: After 2 years it was time for an upgrade! Electrical hazard rated and fire rated, but most of all they are damn comfortable. Take care of your feet guys.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g292tbk] (score 7, diepte 2) Ok thanks lol and I can't help I got big feet lol
[g28tqq9] (score 5, diepte 0) Timberland are pretty nice too though
[g28ucmv] (score 5, diepte 1 OP) I'm not a huge fan, that pair was a gift but they lasted 2 years so not going to knock 'em. Last month or so my feet started killing me after work. This is my first pair of keen's. So far I like them alot.
[g2922xs] (score 4, diepte 1 OP) Damn sasquatch! Lol I'm sure they do. And they were about $215 they are the Keen Philadelphia's
[g2912s9] (score 3, diepte 0) How much did they cost and do they go to a size 15
[g29icvr] (score 3, diepte 6) Lol yea shit sucks I was a size 14 my freshman year of highschool
[g29xwz3] (score 3, diepte 0) I’ve never had a pair of keens make it more than about 9 months before sole starts falling off. Current pair only made it 6 months, but luckily keen warranty department is pretty good.
[g2a42mm] (score 3, diepte 0) I've got the Philadelphia too! I find theyre a little warm for my taste but theyre damn comfortable. Not exactly attic boots though. I've also got Mt Vernons in 8 and Logandales in 6 and just in general i fuckin LOVE keens
[g2alwwu] (score 2, diepte 3) Mine split at the sole.  :\
[g294a59] (score 2, diepte 4) Oh I already know that haha I gotta do that for any shoe
[g29i5sp] (score 2, diepte 5) Here I thought I had it bad with size fourteen.
[g29naix] (score 2, diepte 0) Dood you wore those for 2 yrs !? Ouch.
[g29wwsq] (score 2, diepte 1) keen has the widest toe box around. Merrell is next best. 

i have wide feet, and claustrophobic toes. 

LPT - for every shoe size you go up, the shoe is wider than the previous size in triple E width.  I.E., a regular width 13 is wider than a 12EEE
[g29tezb] (score 2, diepte 0) Heavy boot, for heavy duty.  Not as comfortable as their hiking boots, which are hard to beat.  I bought a pair 9 months ago, and they show very little wear, even with full time construction use.
[g2ak9g3] (score 1, diepte 2) About 2 months ago hot myself a pair of keens waterproof work shoes . There great still comfortable n still keep my feet dry with no additional waterproofing
[g2am1n7] (score 1, diepte 4) That sucks
[g2blvui] (score 1, diepte 4) They’ll warranty em. Send you a new pair and you can shoe goo the old ones as a muck pair
[g293jo1] (score 1, diepte 3 OP) You're better of ordering them online rather than trying to find a size 15 in store.
[g294ky8] (score 1, diepte 5 OP) Hahaha yes I can imagine it's tough finding a size 12 sometimes let alone a 15. Good luck man.
[g2a9vgu] (score 1, diepte 3) There's six versions of that boot, goes up to a 15, regular and wide.

 [https://www.keenfootwear.com/mens-work-boots/f/carbon-fiber-toe/?prefn1=size&prefv1=15&pmin=200.00&pmax=9%2C999.00](https://www.keenfootwear.com/mens-work-boots/f/carbon-fiber-toe/?prefn1=size&prefv1=15&pmin=200.00&pmax=9%2C999.00)
[g29fi18] (score 1, diepte 1) Me neither, I walk on Sika Clogs so that my feet can breath.
[g29x5s6] (score 1, diepte 2) >Sika Clogs

how your feet breathing in a solid clog ?!

i've got a pair of keen WP targhee's with a hard toe as my winter work boot. my feet were still hot outside in -10 degrees ( ,\_,)
[g2b25ke] (score 1, diepte 3) Your feet are far more able to move around in a clog than in a shoe and air can come in from the large hole around the ankle.
[g29nzt8] (score 1, diepte 0) Does anyone have issues with expensive boots? I have small wider feet and only the cheap stuff works for me.
[g2az4lz] (score 1, diepte 2) > keen has the widest toe box around. 

I wouldn't agree with this. I'm a 10.5EEEE and I have tried keen hiking boots before and they don't cater to wide footed people because they don't offer anything over a EE
[g2bf8cr] (score 1, diepte 3) toe box is not shoe width. 

look how wide the toe box is on a keen boot VS redwing. 

FYI, a regular width size 11 may be wider than a 10.5EEEE. 

not sure how the math goes with half sizes and quad wide shoes... went to fancy shoe place once that measures your feet with a goofy machine, and the guy brought me the next size up in regular width, and i told him it'd be too narrow. he explained (and i'm fudging the numbers here) that for every E in width, it only adds 1/32, but each size up adds 1/4.
[g2dc88o] (score 1, diepte 4) I believe what you are saying is dependent on the manufacturer. Also i don't want a longer shoe as I don't want to slid back and forth in a boot anymore.
[g2iq2ce] (score 1, diepte 5) buddy, you can believe whatever you want. i'm just trying to help you find more options for your wide feet. the guy at the shoe shop didn't say the sizing was brand specific.

i was looking for 13EEE boots and they didn't have any options. guy measured my foot and told me that a 14 would be wider than a 13EEE. over shoe size 12 you don't even get half sizes. 

you can tighten laces to secure a longer boot, you can't loosen a narrow boot.
[g2ayy5v] (score 1, diepte 1) I go redwing 100% because they carry my exact size. I'm a 10.5EEEE/H so I have always bought cheap boots because I wear out the sides quickly. I decided one day to try out a proper fitting boot and my life has changed.
[g2bjkzz] (score 1, diepte 2) for the life of me i tried to switch to redwing. got a pair of leather boots, and wore them off an on for a month, could never get them broken in where they didn't beat the hell out of my ankles. 

and the toe boxes are too narrow, couldn't wiggle my toes. 

PLUS, they were frickin' murder on ice. i don't know what the soles were, but they turned to skates once it got below freezing.
[g2aly8k] (score 1, diepte 1) I bought some 3 months ago and they are coming apart at the sole.
[g2alz2e] (score 1, diepte 1) 3 here
[g2bj5ur] (score 1, diepte 1) i've had good life out of their targhee vent low... but i can't find if they're still selling it with a hard toe ? probably not enough boot for heavy construction, but i'm a fire / security tech. 

i keep hearing folks say their boots fail quickly
[g2a084t] (score 1, diepte 0) I have the Dover now, not near as comfortable or as cheap as the Detroit but they have held up way better
[g2aanjh] (score 1, diepte 0) Never had Keen, gotten on Thoroughgood made in USA and the most comfy boots I’ve ever worn. love them. Sorry if the spelling is wrong.
[g2b0lhr] (score 1, diepte 0) I can't stress this enough, take care of your feet guys!  
My company provides us with all clothinng, shoes and PPE we need. One boss we had was pretty cheap, so he bought LOTS of $40 shoes for everyone.  
There was no dampening at all in those shoes, it was like walking around on hockey pucks.  
So, i got both shin splints and heel spurs on both legs and feet.  
3 years later, the shins are fine, but my heels are still burning when i get up after sitting down and i walk like an 80-year old the first 30 feet, even though i'm only 28.  


Get good shoes with good dampening and support. A lot of you guys have many years to go, it's worth it.
[g2bedn0] (score 1, diepte 0) After owning 3 pairs of keens "industrial" line, spending hundreds of dollars and having all 3 pairs fall apart In 6 months or less I will NEVER buy or recommend keen. Keen can go suck all the fucks. Redwings or timb pros for me.
[g2955i5] (score 0, diepte 0) those look hot AF :(

nice boots though. i just don't know how y'all work in full leathers.

=== THREAD ushwyk ===
SUBREDDIT: r/electricians
DATUM: 2022-05-18  SCORE: 13  REACTIES: 38
TITEL: I may just owe my life to this thing..: after a spicy 400 v during a first year lab. Felt it from the top of my head to the bottom of my feet.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i93oz6s] (score 37, diepte 0) How did it save you? Its a fuse, surely the amount of time and amps required to blow is so high its basically useless at shock protection, hence why we have rcd/gfi
[i94j74h] (score 36, diepte 2) you might want to seriously consider getting another teacher, or a whole different school.

sounds like some sketch shit going on.
[i947oh2] (score 27, diepte 0) What are you doing with 400 volts in a first year lab lol good gravy
[i93jjpv] (score 18, diepte 1) I bet that is fused in your memory now
[i93pp3b] (score 17, diepte 0) The fuse is intact. It wouldn’t have prevented a shock at all.
[i94dzg6] (score 16, diepte 0) Fuses don't protect people. They protect cables.
[i94zkfy] (score 15, diepte 2) Stop talking dude. They will eat you alive on here.
[i941lvw] (score 12, diepte 2) If enough current to blow the fuse also ran through your body you'd have severe burns
[i93w2cm] (score 9, diepte 0) If the fuse is intact, then it didn't break the circuit. So how did it save your life?
[i93md02] (score 8, diepte 2) It’s electric, boogie woogie oogie
[i95kjbn] (score 6, diepte 4) I think his point is that, it is NEVER acceptable for this to happen. Lock outs should be verified by the J-Man or in this case, your instructor, every single time no matter what. It is 100 percent your instructors fault he didn't check your lockout before letting you proceed.
[i93x7zl] (score 5, diepte 1 OP) Just tested it.. it’s open. It’s fried. It blew when I arced the lab.
[i94hptc] (score 5, diepte 0) I am 100% certain that you were not the path to ground that caused that fuse to open. If you stood barefoot in a lake with 400 volts connected to one side of that fuse and the other side of that fuse connected to you, you’ll die before that fuse opens. 

Also, what type system are you using to have the potential of 400 volts to ground?
[i941nzu] (score 4, diepte 0) Bet you won’t do that again
[i94n3yp] (score 4, diepte 0) Sounds like your school isn't teaching you basics on safety. Maybe it's time to become a plumber
[i95hhc7] (score 4, diepte 0) You need a different career with this attitude - you don't know what you're doing AND you're remaining adamant with this bullshit lie. That's what will make you kill someone else on the job.
[i94hpwq] (score 3, diepte 0) Who the hell let’s a first year play with 400V?
[i94xhkr] (score 3, diepte 1) The real question. I've also never seen a 400V fuse that small but maybe I haven't seen everything yet.
[i94gzhe] (score 2, diepte 1 OP) Just double checked with my instructor. No breakers went. I litterally blew this fuse- and felt some of the arc with my body.  My hand only briefly touched the cable I had yanked out. There was a lot of smoke and a large light and then the fuse blew.
[i94ytbg] (score 2, diepte 2) Fuse died as the connection degraded and amps increased, you felt left over charged in that milliseconds nice luck dumass if u didn't pull it u be fried chicken right now
[i94v8rb] (score 2, diepte 0) its not the voltage that hurts you
[i96q1w5] (score 2, diepte 0) First year instructors should be the only ones turning on disconnects to check and then turning them off before you even touch it again.
[i94k99k] (score 1, diepte 1 OP) It was a motor control lab. The control portion was 120 v but the supply was 400 v - I remembered to test the control side before disassembly - but forgot to check the supply circuit - judging by the melted cable I did not take much of the arc. I was still standing after my brief contact. I feel fine.
[i94l9mt] (score 1, diepte 1 OP) I’d have to agree. I was not the path to ground. This was a 3 phase supply for a mcc.  My contact was brief - one of the leads is what received the brunt of it - had some nice char .
[i94pq34] (score 1, diepte 2) What’s the potential to ground? 415 phase to phase 240 to ground?
[i953xc1] (score 1, diepte 2) Meh. Never will. I can’t say I have either.
[i94sc5k] (score 1, diepte 0) Why are you using glass fuses for 400V? They're not time selay rated for inrush current. Also they have very low amp interruption rating so I find it hard to believe nothing upstream blew.
[i94xn55] (score 1, diepte 0) You now graduated to Sparky
[i95lxwd] (score 1, diepte 1) Absolutely.
[i95xx7f] (score 1, diepte 1 OP) No lies here mate. I’m almost 40 - already sold two businesses and I am doing this because I’m interested in solar. So get fucked.
[i93wx4o] (score 0, diepte 1 OP) It is broken further up where you can’t see it. It’s broken.
[i96pavd] (score 0, diepte 2) No, you're the one who is going to get fucked, or worse, someone else.
[i94qxov] (score -1, diepte 2) Union or non union
[i94lvq1] (score -1, diepte 1 OP) I think the briefness of my contact is what saved me / rubber soles. The fuse didn’t save the cable that’s for sure./ should have posted the lead because it’s absolutely fried.  EDIT- this fuse is one of three - one at each line terminal. Only 1 popped.
[i93kclq] (score -2, diepte 2) Kinda soon for that joke?
[i94o8qu] (score -4, diepte 3 OP) It was my lock out and I fucked up - wasn’t instructors fault - call me dumb and lucky mr sketch .
[i93xmcm] (score -4, diepte 1 OP) Yes in the picture it appears to be in tact. It is not in tact. We tested it with a meter and had to replace it because lab wasn’t working with it anymore.. if this isn’t the actually thing that saved me.. maybe it was my rubber soles.. meh. Power ceased after the arc… so If it wasn’t this.. I don’t know what it was. Maybe just the breaker. But I’m pretty sure we didn’t flip any breakers after replacing the fuse - and it worked again.
[i93htpc] (score -8, diepte 0 OP) This was a motor control lab. Thinking of getting this thing tattooed on my hand to remind myself to always double check sources.

=== THREAD 1qssluf ===
SUBREDDIT: r/securityguards
DATUM: 2026-02-01  SCORE: 107  REACTIES: 38
TITEL: Feet began hurting halfway into my 12 hours.. Figured out why.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o2xrmtk] (score 44, diepte 0 OP) Rushed my gear together since I had to pack for 2 night stay at my hospital (since calling out for weather is forbidden), didn't even realize I grabbed 2 different boots. My feet are never this sore! 

I may be the one.
[o2xruu8] (score 20, diepte 0) Rip good luck dude
[o2xxusx] (score 11, diepte 1) 06', working @ a warehouse, usually wore my horseshoes to work, change into my work shoes once I'm there .... I forgot my work shoes @ home. On my lunch, ran to a nearby shoe store & bought new shoes. 7+ hours in house shoes on concrete
[o2xtwf9] (score 10, diepte 0) Be careful man, that can seriously mess up your feet
[o2xwqim] (score 6, diepte 0) Now the shoe's on the other foot!!!
[o2y0aam] (score 5, diepte 2) Yeah, horseshoes will tend to make your feet hurt, primarily because they're designed for, you know, horses 😝
[o2xz5u3] (score 5, diepte 1 OP) Lol, I needed the laugh. I'm stuck here for 2 days with mismatched kicks now.
[o2xuzyr] (score 4, diepte 1 OP) On my right foot is a [Merrell Moab Tactical](https://www.merrell.com/US/en/moab-3-8-inch-tactical-zip-waterproof-wide-width/57855M.html?dwvar_57855M_color=J003907W#cgid=men-footwear-tactical&start=1).

On my left foot is a [Under Armour Valsetz Zip](https://www.underarmour.com/en-us/p/ua_valsetz_zip_mens_tactical_boots/3027383.html?dwvar_3027383_color=001).
[o30bd0s] (score 3, diepte 3) I remember random shit from 20 years ago in great detail all the time. If only I could remember where I put something down 3 minutes ago
[o2xv80t] (score 3, diepte 1 OP) These are both decent pairs. I prefer the Merrells over my Salomons even.
[o31axt3] (score 2, diepte 5) Ehh good enough for govt work
[o32ifw5] (score 2, diepte 1) The retard the prophecy foretold
[o2xtusr] (score 2, diepte 0) What boots are both?
[o2xui0q] (score 2, diepte 0) Invest in a good pair of boots
[o2xun6t] (score 2, diepte 0) That's actually funny.
[o2ycn5h] (score 2, diepte 0) There's nothing like the  added stress and  irritation that comes with winter storm/ inclement weather conditions coverage.  It's easy to forget to check what you have packed,  have in your car or that mental list of things you might still have in your locker.  Especially when you're trying to figure out how much earlier you will need to go in to be on time. Dealing with the fact that you're going to be stuck at work for an unknown period of time. For me, it's always the case that I can't get restorative sleep at work when I have to stay over.
[o2yf820] (score 2, diepte 0) POV you’re the lettuce at Burger King
[o2z6ebf] (score 2, diepte 0) Oh yeah, I see the problem; they’re not shiny at all! Mop & Glo those boys at once, officer.
[o30is5p] (score 2, diepte 0) I recommend every security guard look up what a heavy club is or kettlebell. Train with it ~30 mins a day and you’ll improve the stabilizing muscles in your body. I stand for 16 hours no problem wearing vivobarefoot. These shoes have 0 cushion, my feet glutes, and core are just strong.
[o2zf0qx] (score 1, diepte 2) >06'


Huh?
[o2zlmzj] (score 1, diepte 3) 2006
[o31asuj] (score 1, diepte 4) 🤔... that's not how contractions work.
[o31hy12] (score 1, diepte 6) 🤣
[o2xwimm] (score 1, diepte 2) I love the Moab 2's. The 3's just fall apart.
[o2ygp9g] (score 1, diepte 3) I just wore thru a pair of the 3s in the 5 months. Never again. I bought 3 pairs of the 2s over Christmas. 2 boot, 1 mid. I like the mids in summer. I should be good in work shoes for another year or so.
[o2y01hy] (score 1, diepte 2) Which you like the most?
[o2y2rgk] (score 1, diepte 3 OP) If I had to pick one of the two, it's the Merrells. They are comfy, rugged and offer great ankle support. 

However the UA boots are very light in comparison and feel better to wear on longer shifts.
[ol36hkn] (score 1, diepte 2) Are under armour better than merrily ?

I have Solomons those are deft combat style boots
[o2yrhf9] (score 1, diepte 0) Hope you have someone that can bring you the other shoes before the end of your 48 hour stay.
[o2ziylo] (score 1, diepte 0) I've done that plenty of times
[o2zybw0] (score 1, diepte 0) When my feet swell, I take the shoes off.
[o31nz65] (score 1, diepte 0) Bro got a vasectomy lol
[o327gfb] (score 1, diepte 0) I was saying the same thing today why Nike sponsoring athletes while the real hero are nurses and security personnel who wear the shoes/ sneakers for longer hours
[o32f349] (score 1, diepte 0) Go to Walmart and get some TredSafe boots, there nonslip and has a cushion at the bottom.
[o32vea0] (score 1, diepte 0) that’s funny man. Did the exact same thing myself once. Came to work and realized I had Brooks on one foot and Hokka on the other
[o34avl2] (score 1, diepte 0) My work boots live in my car, if I lived in a place with public transit, I'd probably keep my work boots in my work bag
[o36mrfx] (score 1, diepte 0) Black slacks! Do you work for Allied by any chance?
[o3k0exr] (score 1, diepte 0) You're wearing two different shoes. SMH 🙄
[ol369y4] (score 1, diepte 0) Under armour more comfortable?
[o2zpq0u] (score -5, diepte 2) Why tf do you remember a warehouse shift you worked at 20 years ago, and the notable thing you remember about it is you forgetting your shoes ? Has your life since then been that dull ?

