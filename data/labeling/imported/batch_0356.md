# Label-batch batch_0356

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
Schrijf het resultaat naar `batch_0356.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1l12nr5, 17vkw0v, 1ogcmhv, 513yku, 1jhi61c, 1nvl793, 11ruyce).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1l12nr5 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2025-06-01  SCORE: 20  REACTIES: 35
TITEL: Is there anything you guys have found helpful for foot pain?
POST (source_id=post):
It's one of the areas I struggle a lot with when I have to do some walking. My feet feel like I'm walking on raw nerves without any padding. I've tried looking into cushioned shoes and insoles. The problem I've found is most general insoles will only focus on one area or the other on the bottom of the feet, never completely protecting the entirety top to bottom. The supposedly massaging Fibromyalgia targeted insoles I found online were completely useless and flat. 

I have to work on de-cluttering the home ready for a move as my mum is coming to the end of her life and I'm not allowed to stay on here. I sorted a little bit of my room this weekend with my boyfriend then took the rubbish to the tip and did a small amount of food shopping - not a full weeks worth, just dinner for the night and some essentials. My legs and feet were on fire, being around the freezer ailes was agony. By the time we got home, I had to pull a chair up to the sink to do washing up since it felt like I had just done a crazy marathon barefoot, my feet were so sensitive and sore. I don't have the ability to let my body rest though when there's so much to do. 

Thank you in advance for any recommendations 💜

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mvi0h4b] (score 7, diepte 0) I had to start wearing heavily cushioned shoes all the time, including in the house. I was used to going barefoot in the house so it was a big adjustment. I bought some expensive Hoka and Oofos slides, but the Adidas are just as good and much cheaper. Even the super cheap, thick soled slides from Walmart are better than barefoot.

I also did a course of a prescription anti-inflammatory. Helped a ton.
[mvj1byn] (score 7, diepte 0) I wear compression socks all day everyday now. That helps a lot
[mvi5a90] (score 4, diepte 0) A wonderful person recommended magnesium oil to me just a few weeks ago, I bought it and used it I can honestly say that it definitely helps in making my feet much more bearable and comfortable from the throbbing plantar fascia pain a.k.a fibro feet, it's the last place in my body to be affected by fibromyalgia.. try a good brand it can be used during the day as well as night.
[mvi0yye] (score 3, diepte 0) I recommend finding out what kind of foot needs you have. High arches or flat feet? Bunions? Wide feet? Narrow feet? And then get good quality, supportive shoes and/or orthotic inserts. I have high arches, wide feet, and bunions. I live in Crocs or Doc Martins with an orthopedic insert. It is actually more comfortable for me to wear Crocs, than being barefoot.
[mvj94ou] (score 3, diepte 1) While you're right, OP was asking for anything that might help. They may very well know they should see a podiatrist but either don't have the time or money to do so. Your comment comes off as unnecessarily blunt.
[mvi5ec5] (score 3, diepte 0) I have fibro n Plantar Fasciitis. My hack is to apply pain patches to the soles of my feet. I also have a podiatrist n custom inserts. See if your calves are too tight. Loosening them will change your life.
[mviugel] (score 3, diepte 0) I have a pair of 20oz soda bottles that I filled with water and freeze for ice massages. Rolling them under my feet feels nice after work.
[mvlgrxu] (score 2, diepte 1) I love mag oil/lotions. It really helps with leg/foot pain.
[p3l0x49] (score 2, diepte 1) Any rec's on a brand? I looked but there's so many I don't want to lose money with trial & error😢❤️
[mvip3dq] (score 2, diepte 0) ive been wearing hiking shoes with insoles in them and its honestly been a lifechanger, it provides so much support to my ankles and it reduces the pain significantly. i was wearing high ankle winter boots before that which also worked, but im finding that the thick sole and sides of hiking boots are even better.

as for managing the pain, i also try and massage my ankle at night if the pain's been really bad and have found that pain gels also help a little. also try and do some ankle exercises in the morning, can definitely feel the difference if i dont do them (they're very simple - just a few rotations + stretching my foot forward as far as it can go and then back up, which also stretches my calves). if you're interested in more detailed stretches this might be of use? https://youtu.be/08lriTiwyss?si=BkLtDKq3Z1Q1QDuj. i haven't been able to create a routine with these yet so can't say for sure but they seem useful? they do take up spoons and energy though so they might not be the best to do before walking. 

lastly i've started using a cane and it's been the most helpful thing ive ever done for my feet, it takes a lot of weight and pressure off my bad ankle and i can lean on it/catch myself if i start losing balance because of the pain. i really recommend looking into mobility aids if they're something you can afford 💜💜 even a brace can go so far (i use cheap knee ones)
[mvir70q] (score 2, diepte 0) It wasn't fibro, but wrapping ankles helped me with foot problems once.  I had to stop running because of mild chronic illness.  A few years later, not understanding what was wrong with me I tried to get back into running slowly.  After two weeks my feet and ankles swelled and it was very painful to put pressure on my feet.  Whatever I did took months to heal, but I needed to walk. I got very wide shoes and ace bandages and wrapped my feet before walking.  I would unwrap them in my office.  Then wrap them at the end of the day again to get home.  Something about the extra support reduced movement of the ankle and helped.  I hope you find something that works.
[mvk02dm] (score 2, diepte 0) Hot foot bath, and a short massage with nice smelling cream. And then I thank them for carrying my sorry ass around all day. Hope that helps
[mvlgnzf] (score 2, diepte 0) Crocs. I have 20 pairs and don't really wear any other footwear.
[mvliyi7] (score 2, diepte 0) https://preview.redd.it/ffwkfbia2j4f1.jpeg?width=720&format=pjpg&auto=webp&s=204ef043d82cde591cb0db167b38bc18f37771d5

These hideous things are heavenly! I have zero foot pain when wearing these. Ugly af, but absolutely worth it.
[mvn276z] (score 2, diepte 1) Agree!
[p3l0su7] (score 1, diepte 1) Sorry I know this post is old but which Adidas helped? I use the Walmart ones but lately they've come harder than they used to :(
[p3opy7j] (score 1, diepte 2) I was using the classic slides with the black and white stripes. I don’t use those anymore, and instead use cheap slides from 32 Degrees Cool. Very cushy!
[mvi270d] (score 1, diepte 0) There are over 200 issues associated with with Fibromyalgia.  Foot issues are part of that.  See a board certified podiatrist and have an evaluation done.  Not everything is Fibromyalgia.
[mvlkzwo] (score 1, diepte 2) Nah I think their thing about underlying issues is super important. I've realized recently that a lot of my underlying issues aren't fibromyalgia and I am living a much much easier life after addressing those. Ppl on here are you doing a lot of pain and not having good days
[mvn4asx] (score 1, diepte 2) There are a lot of people in this group that assign every new ache or pain to Fibromyalgia.  Rather than taking the time to educate themselves and being proactive about getting care.  It’s scary and ridiculous.  Thinking that everything is immediately  attributable to Fibromyalgia can get you killed when it turns out to be something a lot more serious.  I’ve had Fibromyalgia for almost 60 years.  Knowledge is power.
[p3ujbzg] (score 1, diepte 2) I'm not sure where you live hopefully they sell this in your country, the brand I use is life.flo Amazon sell it.
[mvkkz44] (score 1, diepte 1) Any tips for loosening calves? Mine are like rocks. Can't figure out if the problem is my feet, calves, or both.
[mvkyh6q] (score 1, diepte 2) Lunges will loosen your calves. Check out YouTube for stretches.
[mvnaj44] (score 1, diepte 3) I should perhaps clarify - I'm familiar with exercise and exercises recommended by physios. I was wondering more about other methods.
[mvnu6tg] (score 1, diepte 4) That one n heel n toe stretching helped alot. Try heating pads to help loosen the muscles too.
[mvlkhp0] (score 1, diepte 1) Do you use lidocaine patches? That's what work for me when I was working on concrete
[mvll6ac] (score 1, diepte 2) Yes. Prescription strength 5%
[mvlm6oc] (score 1, diepte 3) Where'd you get that
[mvlodnn] (score 1, diepte 4) Got a prescription from my neurologist. The dollar store sells 4% lidocaine patches, however mine last for 12 hours.
[mvih0lp] (score 1, diepte 0) I wear crocs in the house. I like the fleece lined ones.

Outside the house I wear Saucony sneakers that have good support to prevent me from pronating my feet. If I need a bit more cushion, I just get cheap memory foam insoles. It's important to get shoes that have the correct support or use orthotics with the correct support for your foot structure. Then if you just want some extra pillowing, use the plainest, least special memory foam inserts you can find. They can be hard to find in store because they're dirt cheap. I usually find them at the pharmacy.
[mvj56bg] (score 1, diepte 1) Compression socks really help. Especially with the burning and tingling. You’ll need a prescription for medical grade stockings. The OTC ones aren’t that great.
[mvjedcm] (score 1, diepte 0) I've found compression socks and good insoles help a ton. I really like the Remind insoles I picked up a few months ago. I recently ordered a couple more pairs to go into other shoes.
[mvjun02] (score 1, diepte 0) My partner has foot pain like yourself, he’s brought compression socks and we use algesal cream and extra strength volterol. Unfortunately he really can’t spend too much time standing and walking anymore. Sketchers help a bit.
[mvk36p8] (score 1, diepte 0) CBD lotion helps a lot. The brand I used just stopped selling in the US so I’ll be looking for a new one. Lots on the market though.
[mvkt6t7] (score 1, diepte 0) Powerstep insoles
[mvlibjq] (score 1, diepte 0) Look up metatarsal pads and heal pads. Orthofeet has shoes with the pads built in. But they also sell a set of just pads and lifts to give you a somewhat costum fit at an affordable price.

If you haven't had your spine checked out consider doing that too.
[mvmdmr0] (score 1, diepte 0) Hiking socks (extra cushion in the toe and heel + mild compression) and very supportive sneakers (I have Hokas hiking boot sneaker hybrid because I have other mechanical foot issues separate from the fibro from being a dancer)
[mvmgoi6] (score 1, diepte 0) Have you tried orthotics? I was in so much pain in my feet I broke down and decided to try them. I bought Orthofeet “slippers” - they are clogs really but lined so keep my feet warm. Anyway, they have helped my feet so much! They come with a few heel slip ins so you can adjust them to fit your needs. They have a wide variety of shoes too. There are other brands, this is just what I chose. Good luck, I hope you find something that helps!
[ocktctb] (score 1, diepte 0) I’ve had arthritis in my feet too and FP Australia insoles really help with cushioning and support, makes walking and standing much easier throughout the day
[mvhy7dc] (score -1, diepte 0) Punch your calfs, if it hurts it means they need it. The pain's from tight muscles pulling on the tendon, which pulls a joint out of alignment, and then the joint hurts whenever you put any weight on it. When you're done punching your calf you should be able to stretch your calf and foot properly, some joints might crack into place.

=== THREAD 17vkw0v ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2023-11-15  SCORE: 7  REACTIES: 35
TITEL: Plantar Fasciitis
POST (source_id=post):
I have it bad in my right heel. I got gel insoles for my shoes and I love them. But what about when I'm at home walking around? Do I need to wear shoes inside now? 
It's pretty swollen and I can't just lay down until it heals. 

I know this is a fibro sub, which I have. I figure you guys may know about this stuff too.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k9bf6n9] (score 9, diepte 0) Best thing I ever did for my Plantars Fasciitis was these stretches (and the first one was really the key). And trust me, I tried *everything.* This is the only thing that helps. The first three days it felt hard, but the relief after that was incredible. It was the first time in over a year that I didn’t have such bad pain.

https://youtu.be/RRDC8erSNqw?si=C-GzgJtOPKM9u9PS

Hope it helps you (and anyone who tries). I actually originally found the link on the PF subreddit.
[k9bd5y8] (score 7, diepte 0) I got mine under control with crocs. I have indoor pairs and outdoor pairs. Has mostly alleviated my foot pain and can wear them all day. They are tacky asf but I would rather be the person walking in tacky ugly shoes than in a wheelchair in fashionable shoes.
[k9bfyyh] (score 3, diepte 0) I’ve had them. Lots of stretching and a night brace will help but the only thing that finally made it go away was physical therapy.
[k9bays5] (score 2, diepte 0) I’m so sorry you’re dealing with that. Someone in my life is a marathon runner & has struggled with it, heavily impacting their running.  I know they did some different stretches & exercises which helped.  If you want more info I’m happy to pick their brain when I see them later in the week. 🖤✨
[k9bbakb] (score 2, diepte 0) i clicked this so fast. my plantar fasciitis gets SO bad some days. if i have a day im on my feet a lot w shoes on and come home take shoes off i literally cannot walk, or it just feels swollen/painful. i tend to use a rolly chair on hardwood floors to travel or i get those fluffy cushion slides and use them only for indoors. those tend to help a ton. walking on my bare feet is sometimes a no can do
[k9bbyzz] (score 2, diepte 0) I get my shoes and slippers from a company called Kuru. They are expensive but they are worth it.
[k9fp89h] (score 2, diepte 1 OP) I'm gonna give er a go!
[k9cr635] (score 2, diepte 0) Yes, you need to wear shoes at all times.  Hard soled shoes to be exact so you don’t create anymore micro tears in the tendon that runs the length of your foot.      No sandals or open backed shoes either.

Plantar Fasciitis is very painful and can result in bone spurs and other issues.   You would be better served to see a podiatrist and get treatment.  You may need to have orthotics made.
[k9eyluy] (score 2, diepte 4) A frozen water bottle works well.  You can roll it back and forth under your foot to help with the tendon inflammation.
[k9euuhm] (score 2, diepte 0) My podiatrist recommend Hoka recovery slides and they're so comfy and supportive.
[k9euybx] (score 2, diepte 1 OP) But are they expensive? And do I have to order online?.
[k9evwju] (score 2, diepte 3 OP) Ahh, I have low arches. Not quite flat feet.
[k9evzat] (score 2, diepte 3 OP) What's the shoe store? I'm in Canada.
[k9ev0fq] (score 2, diepte 1 OP) Love the username BTW.
[k9evgq3] (score 2, diepte 2) 😂 Thank you
[k9bbcd6] (score 1, diepte 1) also what gel insoles do u use i cant seem to find a good one. dr. scholls is always sold out where im at
[k9bezet] (score 1, diepte 2 OP) I got the last pair of Dr Scholls.
[k9bbprj] (score 1, diepte 0) I think stretching movement can be done for it.  In fibro, the contracted muscles put pressure on the tendons
[k9bf6fy] (score 1, diepte 0 OP) I live downstairs too so I sometimes do a lot of stairs. Looks like I need to get a pair of crocs.
[k9n2l7c] (score 1, diepte 1) The runner in my life did these stretches & also used an adjustable yoga strap (though I suppose a belt or silk scarf would work) & would then while seated would loop the strap around the knee & ball of foot & gently tighten into a passive stretch while seated & watching something on tv.  It’s hard to describe exactly how they did it, but I think if you play around with it you’ll find something that works. 

They also used one of those nubby foot rollers while standing to apply gentle  pressure and gradually increased as they rolled their foot 

I hope OP finds relief. ❤️🌀
[k9bqalm] (score 1, diepte 0) I had it for a few years. I definitely suggest stretching. For now I would suggest wearing shoes with insoles. Be mindful of how you walk, make sure not to place weight on the insides of your feet (flat foot). Consider sleeping in a foot brace that keeps your foot bent. Toe spreaders also work. 

When it gets better then I'd suggest shoes with no support (0 rise) and work on strengthening your feet.
[k9c2qu2] (score 1, diepte 0) I did alllll the stretching, but what finally helped was strengthening my calves. So, calf raises with straight leg and bent leg, and then adding weights. I would also do raises (unweighted) with the balls of my feet on the stairs and my heels hanging down so I could combine the raise with a stretch.
[k9c2z1t] (score 1, diepte 1) I also wear shoes 99% of the time. This includes in the house (special house shoes not my outdoor ones ha) and when it was really bad I had to wear special shower shoes, as I couldn't cope with a hard, tiled floor for any period of time! My podiatrist told me to put my shoes on as soon as I wake up, and get out of bed. Even if I get up to go to the loo in the night, I'm slipping on my foamy slides or house Birkenstocks.
[k9c7heo] (score 1, diepte 0) I get this all the time and you can get elasticated support socks to wear inside instead of shoe insoles, they really helped me out.
[k9cgsvm] (score 1, diepte 0) I bought some planters fasciitis socks off Amazon.  I don't like wearing shoes inside.  Foot exercises can help, too.
[k9cjkas] (score 1, diepte 0) Fixed mine with Birkenstocks. The arch support is the best. I was to the point I could hardly walk and within a week I was healed. I do have to wear them indoors because I have hard floors and ruined my feet by not wearing shoes inside. I just wear the Bostons because they are easy to slip on and off.
[k9cz9qz] (score 1, diepte 1 OP) Next time, I'll ask my doc for a referral.
[k9d0kvy] (score 1, diepte 2) I’ve had PF for years.  I ended up with permanent damage in one foot because I wasn’t able to get treatment.  It’s a horrible condition/so painful.  Ice your foot too.
[k9e8tbj] (score 1, diepte 3 OP) I'm always rocking the icy hot.
Just not usually on my feet. Lmao.
[k9ezfw7] (score 1, diepte 5 OP) Oooh I may have one kicking around.
[k9evbn9] (score 1, diepte 2) Around $50 USD and one of my local shoe stores had them. I have high arches and plantar fasciitis. So much less pain since wearing them.
[k9ew2jd] (score 1, diepte 3 OP) Meh, just weed and my initials.
[k9eviq2] (score 1, diepte 0) I tried many things. I had a splint to wear at night, custom inserts for my shoes, but the only thing that helped me was Crocs! My feet never hit the ground without my Crocs on.
[k9fpcy2] (score 1, diepte 0 OP) Thank you everyone for the suggestions!
 It's appreciated.
[k9gbdpt] (score 1, diepte 0) Crocs I swear by them. I wear mine around the house all the time. Going barefoot is horrible with plantar fasciitis
[k9gc34u] (score 1, diepte 1 OP) Tell me about it. Concrete, tiles oh my!

=== THREAD 1ogcmhv ===
SUBREDDIT: r/Biohackers
DATUM: 2025-10-26  SCORE: 15  REACTIES: 35
TITEL: Standing on your feet hacks
POST (source_id=post):
Gimmie your feet hacks for standing at long concerts or going to Disneyland for a few days. 

Anything you got at all.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nlfmwub] (score 26, diepte 0) Compression socks. Calf, ankle, tibialis, foot work in the gym. Never underestimate the relief of a good foot massage.
[nlfq6zt] (score 20, diepte 0) Lose weight. A human should be able to stand.
[nlforhi] (score 16, diepte 0) Your favorite shoes. Just did 20 hours, in two days at Disney in my vans with no socks. Totally fine in my well-loved vans.
[nlfme23] (score 14, diepte 0) Excellent arch-support sole inserts. Thank you for coming to my TED talk.
[nlgafsp] (score 10, diepte 1) Hoka
[nlgk6c2] (score 9, diepte 1) Not always true! I'm 6ft and 160lbs and can't stand in a still position for more than 20 minutes. I have lordosis so my lower back starts spasming if I dont decompress it in some way. But for that I focus on strengthening my local core muscles so that I create a more solid base. But it still hurts without some sort of motion.
[nlgqcqu] (score 9, diepte 0) Not everyone needs them but wide toe box shoes were life changing for me. I walk and stand way longer now with no foot pain where I used to be wrecked after a shift on my feet. For a good wide toe box shoe with good arch support and a familiar amount of cushion I'd recommend topo shoes, however if you're adventurous try barefoot shoes, again, not for everyone and it might sound crazy but letting the muscles in your feet grow by walking around with zero support will lead to stronger healthier feet, at least it did for me, that said I've never experienced a good barefoot shoes with adequate arch support so consider grabbing arch support insoles with them if you decide to give it a try, also not all at once, try them for some walks your first couple weeks, your gait has to adjust and your feet are going to ache at first from how much harder they're working without support, but I'm full time barefoot now unless I need running shoes or boots for an activity.
[nliw65c] (score 8, diepte 1) No socks???
[nlhi3xk] (score 4, diepte 1) I weigh 130lbs at 5’10, and have ruined my feet through extreme sports. I wish standing on my feet was easy! Gotta wear the best shoes and keep moving… And then, maybe… just maybe… I stand a chance!
[nlghfu3] (score 3, diepte 1) Superfeet my beloved!


---


See a physiotherapist to address your specific aches and pains. Not generic exercises and stretches, but prescribed ones based on analysis.
[nlk9ot0] (score 3, diepte 3) Yeah I think I’d probably try every grey market peptide I could find before doing that
[nlg39pm] (score 3, diepte 0) Very good shoes. I bought the top of the line Nike air running shoes for a recent trip to Italy. We were often doing 10-20,000 steps per day. Those shoes saved my ass.
[nli36na] (score 3, diepte 0) Birks blue have been my go to for years. Cured my own plantar fasciitis with those and a rehab program I devised. They’re in every shoe I wear.
[nlji6dw] (score 3, diepte 0) You probably have some postural issues as well you can look into some correct postures and get a friend to take good photos of you so you can see where the posture issues are. A common one is locking your knees. You might have POTs and you may wish to investigate that. 

Orthotics help. Magnesium potassium and electrolytes. Topricin lotion to massage. 

Conscientiously be aware of your posture as well. Try to check on your core strength. 

I’ve been there working long hours on my feet. My issues are excessive back curvature and incorrect knee hyper extension.
[nlfs7fo] (score 2, diepte 0) Hooka shoes.
[nlhc9nq] (score 2, diepte 0) When buying new shoes, put a 80lb sack of Quickrete into a backpack and walk around. If your feet still feel good, they'll feel good in those shoes standing without Quickrete for long time.
[nli1qu8] (score 2, diepte 0) Compression socks or hose
[nnt6cwp] (score 2, diepte 4) https://preview.redd.it/y1kihax8030g1.jpeg?width=1170&format=pjpg&auto=webp&s=ae71df0ef151a541ffa230f2922d5f7d6605bd46
[nlimrfi] (score 2, diepte 0) Practice standing meditation aka zhan zhuang. Work up to 20-30 minutes a day without moving, totally relaxed. It will do much more for you than just let you stand for a long time, it will also fix your emotions and your bodily tensions and stresses too. See the book *The Way of Energy* by Lam Kam Chuen, or the YouTube series Stand Still, Be Fit.
[nlflcx0] (score 1, diepte 0) Thanks for posting in /r/Biohackers! This post is automatically generated for all posts. Remember to upvote this post if you think it is relevant and suitable content for this sub and to downvote if it is not. Only report posts if they violate community guidelines - Let's democratize our moderation. If a post or comment was valuable to you then please reply with !thanks show them your support!
If you would like to get involved in project groups and upcoming opportunities, fill out our onboarding form here: https://uo5nnx2m4l0.typeform.com/to/cA1KinKJ Let's democratize our moderation. You can join our forums here: https://biohacking.forum/invites/1wQPgxwHkw, our Telegram group here: https://t.me/biohackerlounge and our Discord server here: https://discord.gg/BHsTzUSb3S
~ Josh Universe

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Biohackers) if you have any questions or concerns.*
[nlkmgib] (score 1, diepte 4) That's cool. To each their own. Good luck with that.
[nlkojze] (score 1, diepte 5) I meant that jokingly

Do you do the toe box thing ever
[nlkp5aq] (score 1, diepte 6) I know. I wear mostly barefoot shoes like Vivobarefoot
[nlfr4rt] (score 1, diepte 0) train, those who have a job where they walk/stand a lot have no issue there
[nljfcjn] (score 1, diepte 2) Those too
[nlfvwlt] (score 1, diepte 0) Thick soled hiking shoes.
[nlg8zxd] (score 1, diepte 0) Hmm I’ve waited tables for almost 20 years and go to concerts all the time. Despite having some lower back issues and other health concerns being on my feet doesn’t hurt my feet. If I’m standing completely still my lower back will hurt but if I keep moving I’m fine. 
So maybe my advice would be.. to just do more of it and you might get used to it.
[nnpnzus] (score 1, diepte 1) what are they? or are you saying Birkenstock?
[nnpofm0] (score 1, diepte 2) You can Google it, Birks blue are footbeds. I swear by them. Cork.
[nnsy81s] (score 1, diepte 3) I had googled it and all I found was Birkenstocks lol but I figured they are footbeds like you said
[nljw2xa] (score 1, diepte 1 OP) I asked for hacks. Not shoe advice. Maybe someone knows how to hook up a car battery to their socks for maximum comfort.
[nlk1r8n] (score 1, diepte 3 OP) Now I wanna look into your weird ass post history. I'm absolutely sure you don't have a clue how a car works. Don't have much weight to lose son, I'm sub 12% bf. You probably have more fat surrounding your brain causing all the short circuits.
[nlly5gq] (score 1, diepte 0) Laying down with your legs slightly elevated (feet above heart) for 10min, a few times day can be good for blood flow and feels quite good.
[nlji30q] (score -1, diepte 2) I hate socks. I rarely ever wear them with shoes. Luckily my feet never smell.
[nliq3h5] (score -1, diepte 0) What's your biggest concern? Veins? Energy? Weight? Your question is a bit too broad for helping you out
[nljuom5] (score -2, diepte 0) Bro....This is biohackers. Not wear old man New Balance sneaker reddit for comfort
[nljy7d7] (score -2, diepte 2) Maybe your a weirdo looking into my post history. Thats cool. I know how a car works. Maybe get a brain on how to walk and maybe lose some weight fatass
[nlgdktj] (score -7, diepte 1) This, like wtf? Standing isn't difficult unless you have a disability.

=== THREAD 513yku ===
SUBREDDIT: r/thenetherlands
DATUM: 2016-09-04  SCORE: 8  REACTIES: 35
TITEL: Nette schoenen voor grote platvoeten
POST (source_id=post):
Hoi hoi,

Na veel jaren verschillende type Vans en andere skateschoenen te hebben gedragen ben ik eigenlijk wel toe aan een ander soort schoenen. Ik begin te merken dat ik het prettig vind om bij sollicitatiegesprekken, bruiloften of weet ik veel wat nette schoenen te hebben.

Het liefst zou ik nette herenschoenen dragen, maar ik heb niet alleen grote voeten (maat 47, of size 13 bij de meeste skateschoenen) maar ook platvoeten en een grote voorvoet. Dat zorgt er eigenlijk voor dat ik in elke winkel zeer beperkt ben in mijn keus, en als er een schoen in mijn maat is de schoen eigenlijk niet lekker zit. 

Onder het mom 'inlopen' wordt dan door verkopers verteld dat na een paar dagen je daar geen last meer van hebt, maar na een gesprek met mijn podoloog (een soort voetendokter) ben ik er achter gekomen dat het gewoon lastig is om geschikte schoenen te vinden voor mijn type voet. De podoloog raadt me daarom ook aan geen nette herenschoenen te dragen. Daar heb ik vrede mee, maar ik zie het ook niet zo zitten om altijd maar op gympen te lopen.

Mijn probleem is dus dat ik steunzooltjes heb, een grote maat, grote voorvoeten en platvoeten. Daardoor passen de meeste nette herenschoenen niet. Toen ik me dat nog niet realiseerde ondervond ik dat het dragen van zulke schoenen lijdt tot blaren (oa. op m'n hiel, een beetje zoals vrouwen dat hebben bij pumps). 

Is er iemand die zelf ook dit type voeten heeft en een goed merk of winkel kent die hierin gespecialiseerd is?

Groetjes,
Tjeul

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d794it0] (score 13, diepte 1) > Ecco's ... zien er meestal netjes uit.

Ik kan het niet meer met je oneens zijn, Ecco maakt misschien wel de allerlelijkste schoenen. Ze zien er altijd zo goedkoop uit met lelijk leer, lompe vormen en afwerking en dan zetten ze ook nog altijd hun logo in het leer, iets dat bij een nette schoen echt niet kan.
[d792skq] (score 5, diepte 0) Koop in ieder geval niet bij winkels die zeggen 'je gaat er na het inlopen wel inpassen'. Schoenen worden nooit miraculeus een maat groter oid. Ze gaan iets meer naar je voet staan zodat het minder schuurt, maar zodra het een beetje 'kneust' moet je naar een andere schoen gaan kijken.
[d795dz9] (score 5, diepte 2) Wat ik me nu bedenk, ik hoor wel eens mensen die naar Duitsland gaan voor schoenen met onmogelijke maten. Misschien een idee voor je? Gewoon een dagje uit van maken!
[d795kgo] (score 5, diepte 2) Ik moest meteen aan mijn leraar Engels van de middelbare school denken toen ik [dit exemplaar voorbij zag komen](https://www.vanalphenschoenen.com/media/catalog/product/cache/1/image/1200x1200/9df78eab33525d08d6e5fb8d27136e95/e/c/ecco_trackii_bison-bison_2.jpg)...
[d794b6l] (score 4, diepte 0) Ligt een beetje aan je budget, als je geld te over hebt is bespoke/op maat gemaakt natuurlijk een optie en dan past het sowieso perfect maar wel met een prijskaartje van zeker €750-1250 (plus het kost maanden).

En voor een veel minder absurde optie: [Allen Edmonds](http://www.allenedmonds.com/home) maakt schoenen in verschillende breedtes, je bent nog wel een behoorlijk bedrag kwijt ($400 voor de schoenen + ~$40 voor shoenenstrekkers, borstel, etc + shipping) maar dan heb je wel schoenen die een leven lang mee gaan en mooi blijven. 

Er zijn wel meer merken die dit doen zoals Alden (en die liggen ook [in Nederland in de winkel](http://www.aldenshoe.com/DrawStoreSearch.aspx?PageID=3) maar wel ~€750) maar het is iets van voornamelijk de betere shoenenmerken.
[d797srn] (score 3, diepte 1) > Laat nette, zwarte, neutrale herenschoenen op maat maken bij een speciaalzaak.

Niet zwart, nooit zwart als dat je enige paar nette schoenen zijn. Zwart is een super formele en alles behalve flexibele kleur en dan zit je bijna meteen vast aan een grijs, zwart, donkerbruin of donkerblauw pak. Bruine schoenen zijn veel flexibeler en minder formeel dus makkelijker te dragen zonder meteen een pak aan te doen.
[d79f6lm] (score 3, diepte 0) Probeer /r/malefashion of /r/malefashionadvice of bij wanhoop /r/streetwear maar ben bang dat je daar niet veel hulp vind.
[d79j1mg] (score 3, diepte 0) Hi, Ik ben zelf nogal het tegenovergestelde met maat 36, maar mijn vriend heft erg vergelijkbare voeten met die van jou. Hij heeft een tijdje geleden de klassieke desert boots van clarks gekocht, die werken voor hem erg goed. Ze zijn redelijk netjes, maar niet te, en gemaakt van heel soepel leer of suede dus ze vormen zich goed naar je voet. Ze zijn ook nog eens heel budget vriendelijk, met 160 euro. Ze staan alleen wel beter onder een spijkerbroek dan bij een pak, imo. Ik hoop dat je hier wat aan hebt!
[d795n3q] (score 2, diepte 3) Je kan er mee weg komen maar dat zou in mijn optiek niet mogen, ook niet bij een spijkerbroek en shirt. Ze maken je, zoals je zegt, ronduit onaantrekkelijk (zo niet afstotelijk) en je hebt voor misschien een paar tientjes meer zo veel mooiere schoenen.
[d795jer] (score 2, diepte 2) Wat zijn dan wel merken waar ik naar zou moeten kijken? <€200 bij voorkeur.
[d79khjk] (score 2, diepte 4) >inclusief verzending

Uit ervaring kan ik je vertellen dat wanneer je lastige voeten hebt, schoenen bestellen op het internet zo'n beetje het laatste is wat je moet doen.
Tenzij je het niet erg vindt om er 20 tegelijk te bestellen, en ze alle 20 weer terug te moeten sturen, natuurlijk.
[d795s9e] (score 2, diepte 3) Kill it, kill it with fire.
[d793p8y] (score 2, diepte 0) Volgens mij is wittepoel een schoenenwinkel die zich wel echt op moeilijke voeten richt en voet ondersteuning voor mensen met zelfs veel extremere voet-afwijkingen
[d79bx33] (score 2, diepte 3) Nette zwarte schoenen onder een spijkerbroek gaat echt niet en bij heel veel andere dingen ook zo veel lastiger dan bruine schoenen. En het is simpelweg een feit dat zwart de meest formele kleur is voor herenschoenen, herenmode en zeker pakken en schoenen hangt van tradities en etiquette aan elkaar* en kleur en waar dat hoort is daar een onderdeel van.


^(*we kunnen bijvoordbeeld het onderste knoopje van ons pak niet dicht doen omdat King Edward VII daar eind 19^e eeuw te dik voor was en men dat uit beleefdheid ging kopiëren.)
[d798hp2] (score 2, diepte 0) Ik heb exact het zelde probleem als jij. Ook dezelfde maat ;-)!

Voor mij werken "Van Bommels" en "Van Liers" erg goed. Maar nu ik in Amerika woon ben ik geswitcht naar cowboy boots. Dikke plus! Die geven gewoon 2 maten: lengte x breedte. 

Ze kunnen duur zijn maar gaan echt een levenslang mee.

Edit: overigens werken laarzen erg positief. Ze zijn erg netjes maar toch ook een tikkeltje "ruig". Ik heb zelf lucchese's en eigenlijk draag ik ze altijd (muv als ik slippers aan kan haha)
[d7a2ef4] (score 2, diepte 0) Een vriend van mij heeft ook maat 47. Toevallig hadden wij het van het weekend over kleren. Ik had het over dat ik tegenwoordig alles bij zalando bestel omdat ik kleren kopen altijd vervelend vind. Hij had het over dat hij alles bij asos.com besteld. Het zelfde idee, met gratis verzenden en makkelijk/gratis terug sturen en veel in grote maten. Ik ga binnenkort ook daar proberen.
[d7a5lmh] (score 2, diepte 2) Ja dat is arelaxt. Misschien loont het dan om voor volgend jaar een uitgebreidere verzekering te zoeken- bij mij bijvoorbeeld wel (1-2 paar steunzolen per jaar en nog wat andere gezondheidsdingen). En alles wat uit je aanvullende verzekering gaat, valt buiten het eigen risico (98% zeker, controleer het dus wel even). Dus je betaalt echt alleen meer per maand.
[d792tbx] (score 1, diepte 1 OP) Absoluut waar, dat is ook een les die ik inmiddels wel heb geleerd..
[d7959pg] (score 1, diepte 2) Het zijn absoluut lompe schoenen, maar zolang je niet in de al-te-nette-schoenen-dragende wereld rondhangt kom je er echt wel mee weg. Genoeg kantoortypes die die dingen dragen.

Maar het getuigt absoluut niet van smaak en onder een pak kun je ze beter niet aandoen. Bij een spijkerbroek + shirt of een vergelijkbaar basiskantooruniform is het geen probleem. Zorg wel dat je van tevoren al een vriendin (of vriend) hebt en bespreek met haar (of hem) dat je vanaf nu onaantrekkelijk bent.
[d795z5e] (score 1, diepte 3) Onder de €200 is het wat lastig goede nette schoenen te vinden maar [Meermin](https://www.meermin.es/) is een goed budget merk. €180 voor de meeste schoenen inclusief verzending* en maar €100-150 meer voor hun hand gestikte [luxe lijn](https://www.meermin.es/catalogo.php?idFamilia4=7). Ze zijn een van de meest aangeraden merken voor een goede prijs/kwaliteit verhouding al komt dat wel ten koste van fysieke winkels. €45-75 voor een riem van hetzelfde leer is trouwens ook echt geen slechte deal.


^(*tel daar wel ~€40-50 bij op voor schoenenstrekkers, bijenwas, een doekje en een borstel voor de verzorging, een beetje aandacht en liefde houdt de schoenen veel langer mooi.)
[d7a0lv2] (score 1, diepte 5) Dit was dan ook antwoord op degene boven mij en niet de OP.
[d795iin] (score 1, diepte 0) Waarschijnlijk zul je moeten investeren in een paar op maat gemaakte schoenen. Nadeel: het is erg duur, want handwerk. Voordeel: goede handgemaakte schoenen gaan heel lang mee. Kies voor een neutrale kleur, dan kun je ze bij zowel nette (pak) als meer casual kleding (spijkerbroek) dragen.

Wanneer jouw werkgever het goed vindt dat je op neutrale sneakers of skateschoenen loopt, is dat natuurlijk geen enkel probleem ;-)
[d796d1t] (score 1, diepte 0) Ik heb dezelfde voeten, nog een half maatje groter zelfs, en ik heb hetzelfde probleem. Ik heb het al opgegeven; ik koop m'n schoenen online want in de winkels is niets te krijgen, en 'nette' schoenen met van die punten zien er belachelijk uit want Pipo, de rest vind ik spuuglelijk. Dus ik houd het bij sneakers (Adidas, die zijn breder) en Blackstone werkschoenen met stalen neus.
Wat je zou kunnen proberen is online werkkledingwinkels (horeca), die hebben nog wel eens betaalbare grote maten.
[d798hz6] (score 1, diepte 0) Ik heb hetzelfde probleem: skateschoenen in maat 47/48, kisten maat 185b (45 breed) en nette schoenen liefst maat 45

Skateschoenen vallen vrijwel altijd kleiner door de grote hoeveelheid padding die erin zit. Nette schoenen met platte neus willen ook nog wel eens breed vallen bij de voorvoet, prettig voor mensen met brede poten. Let erop dat je bij nette schoenen eerder last krijgt van je wreef omdat je niet zo'n 'lip' hebt die dempt.

De enige manier om erachter te komen wat lekker zit is gewoon te passen, loop gewoon een schoenenwinkel in en probeer van alles aan, dit kan ook prima bij de Scapino bijv.
[d79cbyr] (score 1, diepte 0) Hebben jullie ook Hotter or Clark's in Nederland? Hotter levert de meest comfortabele schoenen die ik in jaren gedragen heb.
[d79d8rz] (score 1, diepte 0) Ik loop zelf op [Hi-Tecs](http://www.hi-tec.nl/), en ik heb ook nogal lastige voeten. Hebben een prettig voetbed en zijn -afhankelijk van model- best breed.

Edigt: ze hebben ook schoenen die niet op hun webwinkel staan, de "magnum" reeks. Van laag tot legerkist, en leverbaar in net zwart. Google is daarvoor je vriend.
[d7a0dkb] (score 1, diepte 1) I feel you... Het is moeilijk mooie damesschoenen te vinden in maat 35 zonder roze glitters. Schoenen volstoppen met een laag zooltjes helpt mij altijd wel!
[d7a1hj8] (score 1, diepte 0) Ik zou eens naar een schoenenwinkel gaan voor grote maten. Vaak zijn het winkels met grote maten en ook juist hele kleine maten. Ik ken er eentje in Beek, Limburg; maar ze zitten door het hele land.
[d7a4z7g] (score 1, diepte 0) Ik zou eens met je verzekering en podoloog of huisarts overleggen of je op recept van een orthopeed orthopedische schoenen kan laten maken. Want zoals iedereen al zegt zijn die krengen erg duur- afhankelijk van je verzekering wordt er (misschien) wel (een deel) vergoed. Declareer je je steunzolen ook?
[d7a50kk] (score 1, diepte 1 OP) Yes, maar ik heb een heel minimale verzekering. Dat was dus fijn 200 euro ophoesten, 100 voor normale zolen en 100 voor de sportzolen. Voor nette herenschoenen zou ik volgens mijn podoloog ook nog aparte zolen moeten laten maken. Vrij debiel omdat ik zonder die dingen constant pijn in m'n voeten en benen heb.
[d7an219] (score 1, diepte 0) Mijn broer heeft schoenen op maat laten maken, maar ik weet niet wat je budget is.
[d7b97u1] (score 1, diepte 0) Zoek naar winkels die schoenen in grotere maten hebben, die hebben soms nog wel eens de wat raardere maten liggen
[d793fr5] (score 0, diepte 0) Je kunt misschien Ecco's proberen. Die zijn over het algemeen wat breder en zien er meestal netjes uit.
[d79eren] (score 0, diepte 2) Nee daar ben ik het niet mee eens, als je maar een paar hebt kun je beter voor zwart gaan. Er zijn een hoop situaties (vooral professionele) waarin bruin erg ongepast zou zijn, terwijl je zwarte schoenen op zich ook nog wel met iets meer casual kleding kunt dragen. Het beste is echter om gewoon 1 bruin en 1 zwart paar te hebben.

=== THREAD 1jhi61c ===
SUBREDDIT: r/nederlands
DATUM: 2025-03-22  SCORE: 0  REACTIES: 35
TITEL: Wat vinden jullie van een voeten fetish?
POST (source_id=post):
Tenen ruiken of voetzolen likken. Het is zo’n meme tegenwoordig dat iedereen het wel kent. Dus wat vinden jullie ervan?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mj7dfpk] (score 9, diepte 0) Word er niet warm of koud van, Leah heeft veel mooiere kwaliteiten dan haar voeten als ik eerlijk ben.
[mj7drz1] (score 7, diepte 0) 'Don't yuck someone's yum'.
[mj7eui4] (score 7, diepte 0) Heb het niet, maar lekker boeiend als iemand het wel heeft. Ik ben de laatste die gaat kinkshamen
[mj7smpy] (score 7, diepte 0) Sommige vinden het geweldig, sommige vinden het niks.. het is teen of 't ander.
[mj7ent8] (score 6, diepte 0) Het is niet een vraag waar ik aan dacht toen ik deze site opende
[mj7gen7] (score 5, diepte 2) neuj
[mj7e6n6] (score 5, diepte 0) Totaaaaaal niet mijn ding! Maar ieder zijn ding!
[mj7fh3m] (score 5, diepte 1) Verstandig, met jouw bizarre kinks.
[mj7uxjv] (score 4, diepte 1 OP) Leah is gewoon goddelijk
[mj7l1se] (score 4, diepte 2) Geslachtsdelen zijn inderdaad ook lelijke dingen.
[mj7e92v] (score 3, diepte 0) Heb zelf alleen dat ik footjobs fijn vind daar blijft het bij.
[mj7hz5j] (score 3, diepte 0) Ik heb er naar gekeken met een open mind...

Maar ik voel hem niet.

Anderzijds, mensen die hem wel voelen: lekker blijven doen.
[mj7ec4d] (score 2, diepte 0) Ik heb het wel eens overwogen ‘KUD.’ 

Maar in alle eerlijkheid. Masseren is wel leuk. Soms een keer de teen in me mond doen voor de grap is ook leuk. Maar opgewonden wordt ik er niet van. 

Ik kan overigens wel mensen begrijpen die het wel doen. 
Want ik hou zelf heel erg van bovenbenen en schouders. Dus voeten zal ook een ding zijn
[mj7eyov] (score 2, diepte 0) Ik snap m niet, da's het enige. Lijkt me wel chill als je het wel hebt, dan is de zomer goud met al die slippers!
[mj7naw7] (score 2, diepte 4) Gelukkig nog nooit een geslachtsdeel meegemaakt die naar ammoniak ruikt of met HPV is overladen.
[mj7nn3a] (score 2, diepte 0) Instap tier fetish. Woordspeling met opzet.
[mj80u98] (score 2, diepte 0) Als het iemand gelukkig maakt lekker doen. 😝
[mj7jshk] (score 1, diepte 1) Don't cluck someone's cum
[mj7fer2] (score 1, diepte 0) Hoezo “meme” 😁
[mj7j16w] (score 1, diepte 0) Gevalletje ieder zijn ding denk ik. Voeten doen mij zelf niks.
[mj9y8g0] (score 1, diepte 4) Gaat het?
[mj7mtmy] (score 1, diepte 0) Voeten echt het meest gore onderdeel van iemands lijf
[mj7nznk] (score 1, diepte 0) Fetisj.
[mjaskam] (score 1, diepte 0) Nou ja ik ben zelf zo iemand dus ik vind het geweldig!
[mjawozd] (score 1, diepte 1 OP) Welke celeb heeft volgens jou de mooiste voeten dan? Emma Watson oid?
[mji6acw] (score 1, diepte 2) Goede vraag waar ik even over na moest denken want eerlijk gezegd volg ik celebs helemaal niet. Het is meer dat ik gewoon mooie voeten (of niet) zie, op straat of op internet maar ze hoeven niet van een celebrity te zijn.

Maar Emma Watson heeft zeker mooie voeten. Ook Kristen Stewart en Margot Robbie hebben heel aantrekkelijke voeten.
[mjdvqjs] (score 1, diepte 0) Ik weet niet of iemand dit nog gaat lezen maar ach... Het proberen waard.


In het menselijk brein zit het gedeelte wat over de voeten gaat precies naast het gedeelte in het brein wat over seksuele gevoelens gaat. 


Bij sommige mensen zitten deze gedeelten in het brein echter zo dicht tegen elkaar aan dat het signalen uitwisselt.


Mensen met een voeten fetish zijn fysiek anders dan mensen die dat niet hebben.



Ik sprak laast toevallig met iemand die een voeten fetish had en vertelde hem dit.
Hij vond het interessant omdat hij specifiek van hielen opgewonden werd en zijn partner juist specifiek van tenen.
Waarop ik mij weer afvraag of dat dus te maken heeft met de manier waarop deze gedeeltes elkaar aanraken.


Fijne avond
[mpzs1qd] (score 1, diepte 0) Ik hed een voet fetish
[na9ecbx] (score 1, diepte 0) Wie wil onder marokkaanse voeten behoren? Dm me
[nh0es9b] (score 1, diepte 0) Ik vind het heerlijk om aan stinkvoetjes te snuiven en sokken is gwn mmm
[o3xujay] (score 1, diepte 0) Ik heb vanaf mijn 5e een voet fetish, in het begin had ik het er moeilijk mee maar nu ben ik er blij mee. Al je er niet ongemakkelijk over doet dan zijn er echt wel vrouwen die erin mee willen gaan.
[oj3o24c] (score 1, diepte 0) I like it and it's a bonus, IMHO.
[otb4uvu] (score 1, diepte 0) Paar jaar onderdrukt maar ik heb nu weer een dame ontmoet op FF die het helemaal bij mij aanwakkert opnieuw😅
[p3hjalf] (score 1, diepte 0) Ik snap het wel... Zweet is een afrodisiacum... Als een persoon daar geil van wordt, is dat heel gezond. Samen is uiteraard het beste, dus praat over je seksualiteit, zweetvoetjes horen er bij... OOK voor meisjes... Ontkennen is schaamte, schaamte is niet nodig en ongezond. 
Leer te genieten van geile geurtjes en elkaar .. voetjes, kutjes, piemeltjes... All the same
[mj7dnrk] (score 0, diepte 0) Raar doet me niks
[mj7eb8r] (score 0, diepte 1) Wel
[mj7udm4] (score 0, diepte 1 OP) Te laat
[mj7kh6i] (score 0, diepte 0) Eigenlijk best wel ranzig tbh.
[mj7o3gg] (score 0, diepte 1) Dan heb je mijn aars nog niet gelikt
[mj7dpg7] (score -1, diepte 0) Iedereen het wel kent? Eeeeeehm ok, fijne avond
[mj7f4xu] (score -1, diepte 0) >iedereen het wel kent

Nee ik ken dit niet en wil het ook niet kennen
[mj7jutt] (score -1, diepte 0) Beetje raar. Ik vind voeten echt smerige en lelijke dingen.

Maar ieder zijn ding.
[mj7h76k] (score -2, diepte 0) Ja, het is toch heerlijk om die gore kalknagels, tenenkaas en misvormde tenen te zien! /s
[mj7khwu] (score -3, diepte 1) Heb je wel eens een vagina gezien? Alsof je een bal shoarma met extra flappen ziet.
[mj7mzca] (score -4, diepte 3) Ja gadverdamme die hpv virus overladen ammoniak stinkende slijmgleuven en slangen

=== THREAD 1nvl793 ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-10-01  SCORE: 5  REACTIES: 35
TITEL: What house shoes work best for you?
POST (source_id=post):
Not slippers. I like to wear indoor slide on shoes like crocs. Thanks

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nh9dkui] (score 22, diepte 0) Oofos slides
[nh9exus] (score 8, diepte 0) I wear Birkenstocks around the house
[nh9esz3] (score 6, diepte 2) Yes
[nh9fi7x] (score 4, diepte 1) +1 for Oofos slides
[nh9gnxd] (score 3, diepte 0) Oofos slides
[nh9ozss] (score 3, diepte 0) Hoka recovery slides are AMAZING for support in the house.
[nheskrv] (score 3, diepte 0) Oofos thongs/flip flops.

I’ve tried the Oofos slides, but they are too wide for my feet, as they are sized for both men and women
[nh9e5d3] (score 2, diepte 0) Crocs work great for me and sometimes I forget to change and go out in them too
[nh9etfk] (score 2, diepte 1 OP) Are Crocs actually good for this? I am wearing some now haha but not sure?
[nhawo17] (score 2, diepte 2) My podiatrist recommended Crocs to me. I can’t do Oofos because I have bunions but I love my Crocs! I was firmly against them prior to my PF because I thought they were so ugly, but now they’re all I wear!
[nh9tk70] (score 2, diepte 1) This!!!
[nh9gy8e] (score 2, diepte 0) Oofos clogs is the only answer
[nh9qmca] (score 2, diepte 0) I like the brand 'Archies', I personally prefer their flip flops but I also have some of their slides for when I want to wear socks
[nhabut6] (score 2, diepte 0) Oofos mules
[nhafe2y] (score 2, diepte 0) The Healing Sole and Oofos
[nhgmnrs] (score 2, diepte 1) Yeah, Oofos flip flops work for me. Shockingly comfortable.
[nh9ervs] (score 1, diepte 1 OP) Better than Crocs?
[nhdcebq] (score 1, diepte 1) Agree
[nhnlst6] (score 1, diepte 1) this
[nha5xoa] (score 1, diepte 1) Same
[nh9gfkf] (score 1, diepte 0) Adidas Addissage
[nh9k51d] (score 1, diepte 0) I wear Birks or some Amazon knockoff oofos
[nh9o950] (score 1, diepte 0) I love my Cloud Shark slides!
[nhxxb27] (score 1, diepte 1) https://preview.redd.it/utuaus1rectf1.jpeg?width=3024&format=pjpg&auto=webp&s=57447428708313c7eb01bfb22dbc301530ce79ac
[nh9z9ww] (score 1, diepte 1 OP) Thanks! I guess the Clogs too?
[nh9t3tv] (score 1, diepte 0) Crocs
[nha4zk5] (score 1, diepte 0) Stegmann clogs.
[nhdeba4] (score 1, diepte 1) How wide are the toe box on these? I keep getting IG ads for them and they’re so cute!
[nhjuvi6] (score 1, diepte 2) Ohh I love them so much ❤️ I have two pairs at home for house shoes and one at school to wear when I take my boots off in the winter 😂

I have a pair of these eco wool ones and the others are the original 108s and I find the fit the same in both versions, just a different aesthetic.

I have had Birk Bostons in the past and the toe box is a very similar width - it is nice and wide, I wear a 7 women’s US and a 38 EU in both Stegmann and Birk, and in other brands I wear a medium or standard width.

Something about the toe bar on the footbed in Birkenstock doesn’t cooperate with my feet anymore, it gives me tingling and nerve pain in my big toes. Stegmann has a very similar cork type footbed, but I don’t have the same problem with their footbed as Birks for some reason. Possibly because the cork footbed layer that I stand on is also lined with the same wool as the upper, for a little extra cushion, but that is just a theory.

Anyway, they’re pricey but I personally think they’re worth it, plus they do have sales and discounts for certain professions that you can stack. (I’m a teacher so I always email for a code to stack an extra 12% off for some reason? It’s a weird number but whatever.)

https://preview.redd.it/mw0nepw8pwsf1.jpeg?width=1179&format=pjpg&auto=webp&s=5036b2043f77e767744bfa3009ec69da578ec2b1
[nhan5on] (score 1, diepte 0) Crocs works well for me and in the shower too. I tried hokas for half a year and almost sprained my ankles many times.
[nhaqyq0] (score 1, diepte 0) Flip flops
[nhartue] (score 1, diepte 0) GPOS Mens Sport Recovery Sandals... https://www.amazon.com/dp/B0B2L738XD?ref=ppx_pop_mob_ap_share
[nhb1z52] (score 1, diepte 0) Cheap plastic old navy slides. They're molded  one-piece slices with excellent arch support and the perfect amount of give and springiness under the heel.
[nhb59b2] (score 1, diepte 0) Hoka Recovery slides
[nhbhdf3] (score 1, diepte 0) I switched from oofos to Birkenstocks, i wish i did this earlier
[nhcraec] (score 1, diepte 1) Just wondering, why do you like them better? Is it the arch support or something else?
[nhdux09] (score 1, diepte 0) Oofos slides
[nhg7hgk] (score 1, diepte 0) Archies
[nhhwmwy] (score 1, diepte 0) I like crocs
Sometime wear them in the shower
[nhjjyu5] (score 1, diepte 0) Topos Recovery have been awesome for me. They’re breathable wool and intended to be worn barefoot but you can wear with socks too. Wide toe box and soft support for my constantly aching heel. I wear Birks too but after a while they feel too firm. Oofos were too stiff for me and I hate the rubber feel. Topos are pricey but worth every penny!!
[nhnejpz] (score 1, diepte 1) Just posted my recommendation for these - love mine!
[nhnefhf] (score 1, diepte 0) Oofo slides are great but be very careful about wearing them outside if it's wet.  They get very slippery. I came seriously close to falling in them on wet grass.  I recommend Topo Rekovr shoes.
[nhnyhil] (score 1, diepte 0) Dansko Kandi sandals.
[o3sfa2i] (score 1, diepte 0) 100000% fulton house shoes, they were basically designed for plantar fasciitis

=== THREAD 11ruyce ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-03-15  SCORE: 7  REACTIES: 35
TITEL: What is the most comfortable shoe from Zappos in your opinion?
POST (source_id=post):
Just wondering what other people's opinions are on the most comfortable shoe for being on your feet for 11+ hours a night are. I've been working at Amazon for a little over 7 months now and the shoes I got aren't terrible with the Dr. Scholl's insoles I got for them. But I'm sure there are better options out there from people with more experience.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jcaue7o] (score 15, diepte 0) Reebok flexweave
[jcabzxe] (score 7, diepte 0) Best? That's debatable. One thing for sure... stay away from the Avengers brand
[jcal5y7] (score 4, diepte 0) New balance 589 works for me but the extra wide I wear a 15 and the extra wide is the best it’s going to get
[jcaqr4u] (score 4, diepte 0) Stay away from the Reebok men’s high tops composite toe.  Worst shoe on the planet!
[jcaiggn] (score 3, diepte 0) I’m in the timberland pros and they are to heavy for me
[jcawekk] (score 3, diepte 0) Keen Utility shoes.
[jcb8f0q] (score 3, diepte 0) The Reebok Flexweave are by far the comfiest and most light weight pair that I’ve found so far. And a lot of ppl on here usually recommend them as well. I’m about to send my pair back I think because they’re a little tight and I wish to have them more wide than they came so keep that in mind if you choose them. 

Because of my width issue, I’ve been switching back to an old pair which is Nautilus Spark CT. I like these ones but in comparison to others they are much heavier but they slip on the first time very easily and we’re comfortable else wise.
[jcb7gs2] (score 2, diepte 2) I ordered some of y size and installed some insoles... there was NO space in there. I was going to upgrade the size by .5 but the biggest they had was 11
[jcadiu4] (score 2, diepte 0) I bought some suadex shoes off Amazon. 50ish bucks.  Like them so far. My second favorite are the timberland pros off zappos.  Those are pretty ugly tho.
[jcaoze9] (score 2, diepte 1) deadass B?
[jcavn11] (score 2, diepte 1) This right here ^
[jcbjhsd] (score 2, diepte 0) I like my Reebok's
[jcbsyqs] (score 2, diepte 0) I got reeboks this year and they’re far more comfortable then the timberlands I got last year. That’s the only comparison I have
[jccd79t] (score 2, diepte 0) Timberland pro reaxion
[jca9suf] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[jcavgb8] (score 1, diepte 1) really?? i got boots from that brand and they are so comfortable. better than any pair of sneakers i’ve tried.
[jcl4gx2] (score 1, diepte 2) The composite toe is too small for the shoe, I and other coworkers that I see at work with them I’ve asked how they like them, they all say the same thing about the composite toe.  Only way to wear them is to not tie the shoe laces, so you’ll see guys with them on flopping around
[jcasil2] (score 1, diepte 0) Irish Setter Nisswa Oxford's
It took me 3 pairs but I finally found one that is comfortable and not heavy! Highly recommend.
[jcbct23] (score 1, diepte 1) I've had the Irish Setter Kasota boots for about 2 years and they are still holding up.  I've went through a few pairs of insoles but other than that Irish Setters are great boots. 

Unfortunately Zappos doesn't carry the Kasota model anymore.
[jdfzl9j] (score 1, diepte 1) How do the flex weaves fit compared to your normal shoe size? I've downsized in all other safety shoes I've had.
[jdh2cwt] (score 1, diepte 2) I had to go up a full size. They run small.
[jhn9yke] (score 1, diepte 3) What size would you recommend if I usually wear a 9.5 in men’s?
[jcbfznz] (score 1, diepte 0) Timberland Pro Knit, I had to size half a size down and wear higher socks to protect my Achilles from a high heel rise but overall defiantly worth it imo. They’re like wearing compression socks with soles on them
[jcbgibx] (score 1, diepte 0) My personal favorite is the [Caterpillar Quake Mid CT](https://www.zappos.com/p/caterpillar-quake-mid-ct-black/product/9684632/color/3) shoe. I have narrow feet but I got the shoes in Wide width, I think this makes a huge difference 🙌🏽 by far the most comfortable shoes I’ve owned. And they’re high top type of shoes, so my ankle has support too

Edit: stay away from [these](https://www.zappos.com/p/avenger-work-boots-alley-black-white/product/9732409/color/151). These shoes were torture and cut the back of my ankles so bad
[jcbgnqy] (score 1, diepte 0) Keens utility. I got wide feet that need toe space
[jcby19j] (score 1, diepte 0) Keen Utility
[jcc0upp] (score 1, diepte 0) I have gotten 3 different brands from Zappos and all have been shit imo. The only shoes I have loved came from Amazon website not Zappos. The shoes are the ‘do your best’ ones and are so amazing. Sold my soul to amazon in sep 2021 to CRETs and they are just now breaking at the toe on the outside but are still wearable and got the still good to wear by safety at my building. 

My husband however got some boots branded from guyhard and says that they are pretty comfortable and he doesn’t have insoles in them. He just got these in November/December and he works in the gaurd shack.
[jcc5l7h] (score 1, diepte 0) None.
[jccbxbo] (score 1, diepte 0) Rockport works
[jcczwd7] (score 1, diepte 0) My site has this bozo sponsoring Zappos on the VOA like stfu 🤦🏽‍♂️
[jcdjjwb] (score 1, diepte 0) make sure you get an e or ee width size shoes. this will give your feet room to swell. without your feet feeling cramped.
[jce0ycd] (score 1, diepte 0) Yea u gotta get the wide fit because those composite toes hurt your toes😭
[jcb79rd] (score 0, diepte 1) How? In terms of longevity probably
[jcce0c8] (score 0, diepte 0) Try the Redbox SubLite. Not exactly *comfortable* but at least they're not too heavy.

