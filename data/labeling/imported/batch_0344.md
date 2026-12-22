# Label-batch batch_0344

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
Schrijf het resultaat naar `batch_0344.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1m72gdd, yj8stt, qhjj48, ppemkf, jpc3zt).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1m72gdd ===
SUBREDDIT: r/xxfitness
DATUM: 2025-07-23  SCORE: 30  REACTIES: 36
TITEL: Short women - how to bench press when your feet don’t touch the ground?
POST (source_id=post):
I’m 5’0” and my feet don’t touch the ground when my back is on the bench for a bench press. I’ve tried putting a risers/step underneath, but this was really bulky and time consuming to set up on both sides and honestly didn’t feel super stable. I end up just putting my feet up on the bench with my back flat, but I have been told that isn’t the best form. I’m transitioning from dumbbells to the barbell, and wanted to make sure I was lifting safely before making the jump! Would be grateful for any tips you might have!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n4oftyc] (score 46, diepte 0) I put them on the bench.  My trainer said it was a perfectly valid option when he introduced me to the exercise.  He got me from bare bar to 150lb RM without injury this way.


Speaking generally, "The Best" is a stupid concept I see people asking about all over this platform constantly.  There is no single best product, technique, or provider for anything.  Just find what works for you.
[n4r1o1d] (score 39, diepte 0) I put 45lb bumper plates next to the bench so I can press my feet into those.
[n4t12x3] (score 38, diepte 0) Throw some 45s on the ground to put your feet on
[n4otss6] (score 27, diepte 0) I put yoga blocks under my feet.
[n4pjrum] (score 20, diepte 0) I put bumper plates on the ground- stack them if you need to
[n4ssv54] (score 20, diepte 0) Hi friend just wanted to say it’s not exactly bad form to put your feet on the bench it’s just a different kind of exercise called a Larsen Press.  There are benefits to a Larsen Press because it takes out leg drive and fully puts the activation in your upper.  It’s so easy to get caught up in the “bad form brigade” but here’s the thing… the BIGGEST factor is mind muscle connection.  If you feel it in the target muscles then keep doing you!  All the cues for form in the world can’t beat actually FEELING the activation of your target muscles.  Form can be very important for safety but any Pro will tell you mind muscle connection is NUMBER one! Form cues are just ways to help get you connected to your muscles and help keep you safe.

PS girls that bench are badass if I say so myself ( a wannabe female powerlifter who is also short 🥹)
[n4ofygx] (score 17, diepte 1) I put my feet up on the bench too. Leas faffing about with organizing plates for my feet.
[n4qfgzv] (score 17, diepte 0) i just put my feet up on the bench and it works just fine
[n4ux2i0] (score 17, diepte 0) You can bench press with your feet up on the bench - I used to do this when I started learning BP because it just felt comfortable to me. My old gym had a riser/step but I found it really wobbly and I used to just use plates. My new gym has bench press stations with risers built in (I was so happy to see that!)
[n4o8y2p] (score 16, diepte 0) Can you find a lower bench? In some gyms there's a variety of heights. Often the benches with the built in racks are lower than the "free" benches that you'd move into a rack.

If that doesn't work, my next suggestion would be to find a different setup to raise your feet. Bumper plates if there are some with a reasonably flat surface, rubber mats, I don't know what your gym has.

And finally, if none of that works, there's nothing wrong with having your feet on the bench. It's great for training, it just takes out the leg drive so you'll be pushing a little less weight than with your feet down, but in terms of training stimulus, you're getting in good work. You'll just want to still keep a small arch through the thoracic spine to keep the shoulders pinned down - so not a completely flat back. Feel free to post a video if you want a form check.
[n4pwwc9] (score 15, diepte 0) Is this at a fixed benching setup? I use the rubber weight plates under my feet. The 45 lb ones add about 3” of height to each foot. 

Alternatively does your gym have any adjustable benches where you can reach the ground if you lie on it? If so, you can drag it into a squat rack and set the safeties appropriately and use the squat rack to bench.
[n4ql6tu] (score 15, diepte 0) At my gym they have blocks for this. Some others I’ve seen using plates. I’m short too - but I recently learned I should use one block rather than two. So that in full arched position, I’m JUST making contact enough to press fully into the floor
[n4pu57a] (score 14, diepte 0) I have my feet and butt on the bench, arched back as best I can. 

I tried putting blocks, plates, steps, etc.  None of that worked for me.  

I've had trainers in my gym give me the thumbs up for this modification.
[n4ofm2x] (score 13, diepte 0) I put a plate on the ground and put my feet on top of the. I use a larger plate so it's a good size for my feet. Doesn't take too much longer to set up because the plates are there anyway :)
[n4pk5ej] (score 12, diepte 0) My favorite is sliding an aerobic stepper platform under the bench. If i can't get to the room where those are, weight plates or pull blocks.
[n4oa4qv] (score 11, diepte 0) I always use weight plates
[n4og6x8] (score 11, diepte 2) Ain't nobody got time for feet plates!
[n4qc2zc] (score 9, diepte 0) Weirdly I never even thought about putting something on the floor. I just Larsen press.
[n4r9u4p] (score 9, diepte 2) Larsen press! Good exercise to see how strong your arms are without using leg drive at all. My bench is like 30-40lb weaker in the Larsen setup, but some people at my gym are almost as strong in Larsen as in usual bench!
[n50pfig] (score 9, diepte 0) Feet on the bench is not bad form. If I bench it’s how I do it because it’s better for my back, so for my case it is “better form” for my body.

Also there’s benefit to continuing DBs as well as barbell
[n4qypew] (score 8, diepte 1) I do the same - I don't even *need t*o (I'm about 5'5" and my feet touch the floor, it's just not always the most comfortable). I find it more comfortable!
[n4pi55u] (score 7, diepte 0) I put my feet on the bench or the small bar that juts out in front of the bench (I think it’s a handle to move the bench but my little feet fit on it, feels stable.)
[n4pv4e9] (score 4, diepte 1) This is what I do. Much lighter and easier to move around than stacking a bunch of heavy weight. 


Also my gym has a variety of benches. The purple looking ones I can reach the ground on, the black ones I can't, so if I have the opportunity to swap my bench I'll go pull the purple one lol.
[n4pff5q] (score 3, diepte 0) Larsen press
[n4qcb0h] (score 3, diepte 1) My trainer does this too - the thicker 45 plate. Lets my feet touch the ground.
[n4qf2g0] (score 3, diepte 0) I used to use a stepper under the bench.
[n4ra36g] (score 3, diepte 1) I do this as well
[n4vg81i] (score 3, diepte 1) This is the way
[n4x3oqe] (score 3, diepte 1) This is what I do.
[n56bzww] (score 3, diepte 0) I pull.over two aerobics steps. Place one on each side of the bench, put my feet on those. 

Note: should you ever get into powerlifting, they'll have similar blocks at the meets for us shorties whose feet don't touch the ground but the rule book mandates feet on the ground.
[n4orv3d] (score 2, diepte 0) I put [these](https://treadmillfactory.ca/products/step-aerobic-stepper?currency=CAD&utm_source=google&utm_medium=cpc&utm_campaign=Google%20Shopping&stkn=fc5a37a8705e&tw_source=google&tw_adid=762858652969&tw_campaign=22771085462&tw_kwdid=pla-2429637003839&gad_source=1&gad_campaignid=22771085462&gbraid=0AAAAAD-LxSioXSWXnEPE5sKEjr9e94P4T&gclid=Cj0KCQjwkILEBhDeARIsAL--pjxf9nytgA9xIpXfP--uUz7ASAPMNEeM8aAhLOwCjVXSR0MHlOgfvuAaAkA0EALw_wcB) under the bench or stack plates on each side lol
[n4qjcm6] (score 2, diepte 1) That’s what I do, keeping yoga blocks in my workout room has come in handy for so many things
[n4trmoj] (score 2, diepte 1) Me too! I thought I was the only one!!
[n4xhene] (score 2, diepte 1) There is a lot of reduced leg drive so it forces your stability, but you do have the benefit of more chest and shoulder activation. Honestly I forgot about this so I might try it more often than not!
[n5159j3] (score 2, diepte 0) You can Larsen, bench with your feet on the ground or put a block on the floor or weights! You can also ask someone for a lift off to help you unrack and rerack it! Most gym rats will help, I usually try to see who’s benching and ask someone that’s a bit older or someone who knows what their doing lol I do recommend telling them how you want your lift off though ( I usually say I’ll let you know when I’m ready, I need a lift off, and please let it go slow )
[n4o6can] (score 1, diepte 0) ^    ***Please read [the FAQ](https://www.reddit.com/r/xxfitness/wiki/main), [the rules and content guidelines](https://www.reddit.com/r/xxfitness/wiki/new_rules), and [current frozen topics](https://www.reddit.com/r/xxfitness/wiki/frozen-topics) before [contacting the mod team](https://www.reddit.com/message/compose?to=%2Fr%2Fxxfitness)***. This comment is a copy of your post so mods can see the original text if your post is edited or removed.
>u/waterbottle579
I’m 5’0” and my feet don’t touch the ground when my back is on the bench for a bench press. I’ve tried putting a risers/step underneath, but this was really bulky and time consuming to set up on both sides and honestly didn’t feel super stable. I end up just putting my feet up on the bench with my back flat, but I have been told that isn’t the best form. I’m transitioning from dumbbells to the barbell, and wanted to make sure I was lifting safely before making the jump! Would be grateful for any tips you might have! 

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/xxfitness) if you have any questions or concerns.*
[n4p9fdt] (score 1, diepte 1) Same!!! Tried and true technique i guess!
[n4qncmn] (score 1, diepte 2) I use the cork ones which are denser and heavier than foam. Useful in more than just elevating feet for bench.
[n4pqj8n] (score 1, diepte 1) This is the way!
[n546rmo] (score 1, diepte 1) This is the way
[n520i9m] (score 1, diepte 1) Actually I prefer putting feet on the bench. It helps to stabilise your body and prevents arching your back too much.
[n61ftz1] (score 1, diepte 2) I do it too; I was taught this way. I get some Looks in my powerlifter gym but I so don't care, haha.
[n5mgg6f] (score 1, diepte 0) Plates under your feet? Some benches are low enough (I am 5'1") amd can puty feet on the ground but then unracking is awkward af so had to saw the inserts of the rack so they could go lower. Doable with either a metal saw or angle grinder. Gotta love small people problems.

=== THREAD yj8stt ===
SUBREDDIT: r/rheumatoid
DATUM: 2022-11-01  SCORE: 9  REACTIES: 36
TITEL: Bottom of foot pain?
POST (source_id=post):
Any else experience pain in the metatarsal area of the foot, in the bottom of the foot? It feels like I’m walking on a bruise below my 3rd and 4th toe…and aches constantly when at rest.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iunetwe] (score 5, diepte 0) I have RA and get that. When my RA is more controlled, it goes away. Just another joint under attack.
[iun7qji] (score 4, diepte 0) Unfortunately I can’t help but I think I know your pain. My feet are terrible!! Bottom metatarsal. I told my doc but she never really made much of it. It is stopping me from going on walks, the only exercise I get. When I walk it’s like a popping of mid joint in my bottom left and now starting in my right. They always feel swollen and my ankles are so stiff. I am going to insist on Seeing a professional foot doc next week.
[iumgep2] (score 3, diepte 0) Sounds like Morton’s Neuroma but could be other things like RA, osteoarthritis, non-specific metatarsalgia and others.

The clinical review and exam would be most helpful.  Be sure to talk to your rheumatologist.
[iumrh4g] (score 3, diepte 0) Start wearing orthopedic insoles.
[iumsey1] (score 3, diepte 1 OP) I do. In my Hokas which are very cushy. This pain started suddenly about 2 weeks ago.
[iumvy5g] (score 3, diepte 1 OP) Yes. And gout.
[iumiqzt] (score 2, diepte 1 OP) Yes, will certainly talk to my doc. I have RA and atypical gout, so I’m just considering where it could potentially be either of those. Thanks for your response!
[iumvp38] (score 2, diepte 2) Good luck!  Foot pains are tough.
[iuphbqo] (score 2, diepte 5 OP) Thanks for that information! I will considering asking about that diagnosis if my doctor’s determine it’s not related to my RA or my gout directly. Degrading bone from lack of blood supply does not sound fun! 😬
[iumynqg] (score 2, diepte 1 OP) Did my post mention “surprise?” I’m asking about others’ experiences because this pain is new to me in the last few weeks, and my disease has been well-controlled. Please don’t reply if you aren’t here to be helpful or supportive. Living with RA is enough hassle in life without us being unkind to one another.
[iunbeoq] (score 2, diepte 1 OP) This sounds very similar to my experience. I’m sorry you’re going through it too! A podiatrist is a good idea…I will keep that in mind in case my rheumatologist can’t help.
[iuo7gs2] (score 2, diepte 1 OP) Hmmm, maybe this is a sign that my disease is less under control now. :(
[iuohhm4] (score 2, diepte 2) Worth mentioning to your doctor and maybe some fresh labs. My feet have always been a problem with my RA but it may not be for others
[iuph95p] (score 2, diepte 0) Sometimes the ball of my feet and my heels hurt so badly I feel like there’s nothing between my raw nerve endings and rocks
[iupt3e1] (score 2, diepte 0) Ask your doctor about gout.  I have RA and gout.  It doesn't always start in the big tow.  Mine usually hits ithe inside of my right foot behind the ball, but it has popped up elsewhere.  Simple blood test to diagnose.
[iuqchrc] (score 2, diepte 0) That sounds like a Morton’s Neuroma.  The nerves get irritated and you don’t have to have RA to have it but inflammation can definitely worsen or agitate.
[iunjgf6] (score 1, diepte 2) Just a heads up, I have PsA but prior to finding that out I had pain in the exact same area. My doctors were fully convinced it was a Morton's Neuroma even though I didn't show a couple of the signs. It wasn't until I had an MRI scan that they actually found out it was something called a Freiberg Infraction/disease. Do you find it more comfortable walking barefoot or with shoes? Does it hurt if you pinch all of your toes together?
[iuo7c0t] (score 1, diepte 3 OP) I can’t walk barefoot at all…it’s much too painful. When I’m at home around the house, I wear my Hoka recovery sandals that at very pillowy. No pain when I pinch my toes together (as best as I can pinch them together).
[iuo9b1h] (score 1, diepte 4) Ahh so with a Morton's Neuroma, most people find walking barefoot MORE comfortable and pinching your toes together SHOULD hurt. They were the two signs that made my podiatrist think I may have something other than a Neuroma, so yeah, I certainly wouldn't be surprised if you had a Freiberg Infraction. It's a type of avascular necrosis which is when the blood supply to a bone stops working properly and the bone can't 'replenish' itself properly so starts to degrade, then when the bloody supply starts back up again you suddenly start to feel pain in the area. 

I'm not even slightly a medical professional, this is just my opinion based on my experience. I had a steroid injection in my foot 2 weeks ago and it has helped immsensly with the pain. I
[iupvb3q] (score 1, diepte 4) Are those sandals worth it? I’m looking for something to wear walking around the house with space around my ankles
[iuqwnux] (score 1, diepte 5 OP) I absolutely love my Hokas! Both my sneakers (Bondi 8 model - super plush) and the recovery sandals. I like that if you order through their website, they allow you 30 days to try out the shoes (inside and outside, any activity) and will allow you to return them if they aren’t right for you. But if you have a specialty running store anywhere near you, they likely carry Hoka so that you can try them out before buying, if you’d prefer.
[iusc2oa] (score 1, diepte 6) Great info, thank you!
[iumsktc] (score 1, diepte 0) Do you have RA??
[iuoxrbe] (score 1, diepte 2) I see a podiatrist when it really got bad but I wasn’t aware at that time RA had anything to do with it so it never came up. At that time he massaged my feet and got me to walk so he could observe. My knee was acting up at the time so diagnosis was kind of blamed on changes how I was bearing my weight. Told to buy supportive shoes. Helped but feet are progressively worse. Good shoes absolutely helped in comfort but sadly not in progression.
[iuntx6t] (score 1, diepte 1) exactly!
[iunibhb] (score 1, diepte 0) My feet cause me so much grief. I know exactly what you’re talking about. When my ra was at its worse my feet would swell constantly and I couldn’t tolerate closed toes at all. My ra is better controlled now and my feet still hurt a lot, but it is improved. But yeah, I totally feel you
[iuo6xu9] (score 1, diepte 1 OP) So sorry you go through this too!!
[iuoqcuh] (score 1, diepte 0) Undiagnosed but I'm pretty certain I have Peroneal Tendonitis, suffer with a lot of tendonitis and it goes from knee to foot and is sharp and painful. Could be that?
[iupda0m] (score 1, diepte 0) Yep, this is exactly where my RA started. Unfortunately I left it untreated too long and ended up with erosions in the area. My left foot constantly hurts now, just not so bad that I can’t walk on it anymore. I wear soft soled shoes all the time to take the edge off. I absolutely cannot walk bare foot.
[iuqwxp2] (score 1, diepte 1 OP) I am diagnosed with gout (in addition to RA) because I do have tophi in my big toes that were visible on ultrasound. But I hadn’t had any gout-like flares, oddly. We are taking a wait and see approach with the gout because my UA has been 2.7-3.4 over the past year. My doc has wanted to get my Humira dose correct before adding allopurinol.
[iuqd3qe] (score 1, diepte 0) I've had foot pain since my teens, but in my mid 30's my fiance (now husband) took me to his podiatrist, and surprise! my right foot was not fractured as I suspected, it had bone erosion's all over. First off I'd never even heard of bone erosion, but when I saw them it totally made sense why they called them that. Second they sent me to my first rheumy, and also a guy who made me an orthotic that took care of a lot of the pain for about 10 years. OP I really think with both ra & gout it's worth it to ask about an orthotic, mine help my soft tissue like tendons and I don't get Mortons neuromas anymore. Later I started having symptoms of peripheral neuropathy. That was no big surprise because my mom had idiopathic peripheral neuropathy from her 50's on until she died, and it got progressively worse over time. The only difference is they can blame mine on my ra, or spinal stenosis. Like mom's mine has been progressing, but mine started in my 40's. My feet are basically numb, except they can get crawly hot on bottom, and I get sensations of hot pokers stabbing into the tops of my feet. It's a painful and annoying symptom treated with antidepressants or epilepsy drugs, which carry their own special side effects. As my husband says, I always know how to have the most fun, lol. There is so much more to this story OP, as you can see just by all of us having a different one, but I think its worth it to try to pin down some of your symptoms to see if there is some relief for you in our experiences, or in what your doctors might have. Good luck my friend!
[iuqxr1v] (score 1, diepte 1 OP) Thank you for your really detailed and helpful response! I’ve had foot pain my entire life…Literally from childhood. I can’t recall ever NOT having some kind of foot pain. I remember my mom taking me to podiatrists for orthotics because my foot pain inhibited my activity and kept me awake at night. I was born with severe out-toeing and wore casts and braces for the first year of my life, so my pain was always attributed to that. XRays always looked normal, but sometimes I wonder now whether little me was actually developing JIA back then. I’ll get a referral to a good podiatrist and get some orthotics back in my life. :)
[iurjsmh] (score 1, diepte 2) I've always wondered if I have JIA as well. One rheum I had for a short time before she moved on thought it was possible. It's probably not important now though, my current doctor gets me and my diseases so we work well together. Good luck!
[iur1kg4] (score 1, diepte 0) This saved me from that foot pain.  There are 2 ways to tape your foot to reduce some of the pain. https://www.vivehealth.com/blogs/resources/metatarsalgia-taping or you can try this method  https://www.physio-network.com/blog/plantar-plate-injury-assessment-and-management-by-nick-knight/
[iw8wsmp] (score 1, diepte 0) Yes I have this in both my feet and have had it for the last 2 years. My issues are just RA joint related, not gout or anything else described in the above comments. 

My pain gets worse when I have a flare, and I always have flares in both feet (i.e. if my wrist is flaring both my feet are too). 

In terms of management I have just had to find more supportive shoes and can’t wear high heels. 

In saying that when I don’t have a flare I am able to manage the low grade pain quite well. I can run 10km and still be fine the next day - albeit I think at this point I am just used to living with pain that a low pain day feels like pre-RA life to me :)

=== THREAD qhjj48 ===
SUBREDDIT: r/gout
DATUM: 2021-10-28  SCORE: 6  REACTIES: 36
TITEL: How long did it take for gout to take hold of both feet? I’m 3 years into my diagnosis and starting to feel that gradual pain in my left toe now. One foot was enough I can’t imagine having an attack in both. I’m on 300mg of allo a day and have been for a year.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hidvpla] (score 5, diepte 0) Ten years, I've had it in both toe joints. Not at the same time, but my experience has been gout favors one foot, but the other isn't off limits. I've been on Allopurinol for maybe two years now, and experienced a minor flare during the adjustment period, but since then it's been smooth sailing. Well, except for the time I broke my toe which caused a flare up. Other than that, yeah, it only took me about a month to adjust to Allo, I've read that some people go well over a year experiencing flare ups before things get under control.

Are you dealing with/addressing any factors that maybe be exacerbating your gout?  Like for me, I have gout, and in the beginning my flare ups were more frequent due to weight and diet. I know there's a lot of debate here about diet so to be clear, my poor diet and extra weight didn't give me gout. Genetically I have gout, and the poor diet and extra weight are contributing factors to me having more UA in my blood, which leads to the flare ups. The reason I'm saying that is, for me, part of keeping myself flare up free is not relying on Allopurinol alone to keep my UA in the safe zone. I go to the gym, walk my dog, bike hike, and I'm still careful with my diet. No alcohol in eight years. Alcohol spiked my UA like crazy, and I like not experiencing flare ups more than I like beer, so for me, easy choice. Just throwing that out there.
[hid7of5] (score 3, diepte 0) 10 years in and it's never touched my left foot but has gotten my left knee in the last 2 years and this last week hit my right ankle for the first time. Just opened a dialogue with my doc about starting allo.
[hidqj96] (score 3, diepte 0) I've been living with gout for over a decade, and it affects both my feet, but thankfully I have never had it on both feet at the same time. I really cannot imagine how id handle that !
[hid953e] (score 2, diepte 2) Needle phobia! Worked on it in therapy lol. Still not psyched for frequent blood tests the first year. My UA was a 12 in the one test I took.
[jcstj98] (score 2, diepte 6) Sounds like your backstory is similar to mine then! Don’t despair about the post allo flare, it WILL pass but can take a few months! Felt like a very frustrating albeit tolerable moderate flare in all of my usual flare locations. I’ve heard it can take years to clear entirely so crossing my fingers the occasional aches and tingles when I’ve been naughty will also disappear. Good luck and all the best! In a year you’ll be knocking back a six-pack and some barbecue, stress free :)
[hidyx8r] (score 2, diepte 0) my last big, well, mega huge, flareup was both ankles in January 2017. It was the worst week of my life, crawling to the bathroom, no sleep, insane pain. Before that it was always only right ankle, not sure why it hit both that time and has never happened again, thank god for that. i contemplated suicide many times that week to get away from the pain.
[hielzro] (score 2, diepte 0) Ask about probenecid. It’s a medicine that helps your body pee out the uric acid so it doesn’t build up in the first place. I was having attacks every couple months and then I started that and haven’t had one since. I’m supposed to take it every day but I slacked and figured out I can take it only when I start getting that little sore feeling you get before an attack and it works well I never flare up. I haven’t even taken it in months now
[hif9ate] (score 2, diepte 1) Can you tell me why people who has 12 ua not having gout attack since there are subjects who has ua 4 or 5 having continues attacks.
Its not the uric acid all alone its something else..
Its inflammation i guess or the metobolic sendrom!!
[hign64j] (score 2, diepte 2) Most likely, the people having attacks at 4 or 5 haven't eliminated their crystal load yet. It can take a few years if they have been building for many years.

As for why some people with high UA never flare, the answer is simple: genetics. Its the details that are complicated, and I don't think we know those yet.
[hifscjh] (score 2, diepte 1) I have been taking probenecid for almost two years now and no flares yet. UA was 6 ish down from 8 after just a few months. I switched due to allopurinol sensitivity. 

Just gotta make sure you stay hydrated because if you don't it can cause kidney stones.
[hid8yqs] (score 1, diepte 1 OP) Yikes. Yeah hopefully he will prescribe that for you. I can’t believe you’ve gone this long without it!
[jcr8zye] (score 1, diepte 3) Can we get a year update?
[jcsncjk] (score 1, diepte 4) Sure! 100mg brought it down a few points but a month later upping to 300mg brought it into the green zone. 

Exposure is really the trick with needles I guess - much less nervous each time as my brain slowly learned that it’s no big deal. 

Aside from one long almost-flare for like a month or two after starting I’ve not had any flares! 

I notice classic warning signs still like aches in the old places like toe, ankle or knee if I’ve had a heavy night out, so then I just take it a little easier the next couple days… 

I swear it’s made my hangovers milder too, from absolutely crushing/debilitating and bedridden like I’m dying until 5pm - to what other people have been describing theirs as all this time; little bit of a headache/nausea and generally unwell but more or less nipped in the bud with a painkiller and functional again a little after breakfast. 

Not tried intentionally pushing it but it seems like I would probably be able to induce a flare if I went to a 3 day long beer and cured meat festival or something. 

Major boost to my quality of life that I can go to an event and eat anything and have quite a bit of alcohol and be fine. 

I also since learned from family members having done gene sequencing ancestry services that a gout susceptibility mutation runs on my mothers side, which gives a little peace of mind that it’s probably just an enzyme issue and not kidney/liver disease, super high blood pressure, pre diabetes etc.
[jcspyke] (score 1, diepte 5) Thank you sooo much for the update!!! So glad you’re doin better!! I love this for you!! Started 300mg Allo two weeks ago, currently suffering flare in both feet… I hear it’s common to flare while on Allo…. Just so ready to get my QUALITY OF LIFE BACK. But I know I gotta be patient &amp; let the meds do it’s thing… gout sufferer since 2015, not officially diagnosed til 2020/2021, was on indomethacin 50mg, it was ok, but I really needed to get this under control, couple major flares that lasted 4-5 weeks… Made my GP send in two prescriptions for the flares IF/When they came… I wanted an emergency stash at home, so glad I picked it up Wednesday night… cuz now look at me smh lol
[jcsurt6] (score 1, diepte 7) Thank you sooo much!! That’s definitely my goal! Get my life back! You’ve given me hope! Thanks for the update!! Glad to see you’re thriving
[hidcn0u] (score 1, diepte 0) I went just about ten years or so with only ever having a flare up in my right big toe. After the first flare up in my left big toe for some reason it was so much worse than the right foot that I went to the doc. And that visit started me on daily Allo and things have been great since then. That was about two years ago. I wish I had started the meds sooner as each year I had more flares than the year prior.
[hidyxj4] (score 1, diepte 1 OP) That’s the thing, I’m one of those who before my first gout attack came on I was in the best shape of my life. Exercise daily, was eating a mostly vegetarian diet, little booze etc… then Bam, thought I fractured my foot or something while running. It’s also genetic too for me unfortunately. I still live the same way but even more health conscious than before. I’ve tried acupuncture to give it a shot.. that actually made me flare, I’m thinking about a food diary next. I had a few extra IPAs this weekend which is definitely why I feel it a little more. I’m really hoping it’s not slowly just progressing into other joints.
[hie1vpn] (score 1, diepte 2) Aw nuts, in my opinion what you're describing is the gout worst case scenario. At least in my case I had some obvious red flags to address, and I think that's the most common scenario here, but it feels like there's an uptick in absolutely fit persons suffering with gout. That blows. Honestly though, I'd consider putting down alcohol to see if that helps improve your situation. Yeah it sucks, but IMO gout sucks worse than no booze. Best of luck man.
[hie67bx] (score 1, diepte 2) How much water do you drink daily?
[hiedjws] (score 1, diepte 3 OP) I would say about a gallon.
[higka61] (score 1, diepte 2) Hydration is your key to success.
[higmx3a] (score 1, diepte 2) Everyone should keep a food and activity diary IMO, at least around flares. Without it you might never know whether you have food triggers or not and what they are. It took me several years of recording what I had eaten in the days before my flares to recognize my triggers, although I should have noticed it sooner.  For me it was the usual suspects. Fish and seafood, and exercise without proper hydration.
[hidz9pq] (score 1, diepte 1 OP) Oh man! That sounds absolutely terrible. Hopefully you have it under control now. What a shitty disease we have.
[hie55zv] (score 1, diepte 0) I found out what was exacerbating my flares: freaking tomatoes. Ugh, they are everywhere! And I love them. So when I cut out tomatoes, it finally started calming down. After a year I thought, well, I’m controlled on allo, my UA is 4.8, let me try tomatoes again! Big. Mistake. Am having my first flare in a year, and kicking myself for doing it to myself. So yes, food diary should help.
[hiedgz1] (score 1, diepte 1 OP) Wow that’s crazy, I’d be so mad if tomatoes made me flare lol. So weird how some foods and drinks effect the UA levels for people differently.
[hie7sqd] (score 1, diepte 0) Diagnosed in 2008.  Just hit my left foot for the first time this year.
[hieb4r8] (score 1, diepte 0) For me it usually attacks 1 feet over the 3-4 years i had gout (unofficially diagnosed). A couple of weeks ago both feet and especially both big toes. 

Finally officially diagnosed with gout and have already started my allo.
[hiee49i] (score 1, diepte 0) My first flare came and went in one foot without me realizing it was a flare; I thought it was a bad sprain. My second flare was identical, but it was followed immediately by another. My fourth flare, immediately after the third, was in the other foot.

So for me, it didn't take long at all.
[hieixgj] (score 1, diepte 0) It's not a matter of "taking hold."   You're not guaranteed to always flare in the same joint, though previous injury or damage from extended flares in a specific spot, can definitely make that spot a "favored" location.    But sad to say, I've had gout move between ankles/knees and switch joints during the same flare.
[hiemyrf] (score 1, diepte 1 OP) So frustrating. I even have slight pain in my wrists and they will even suddenly give out if lifting something and I move them the wrong way.
[hiemoei] (score 1, diepte 1 OP) Nice! I’ve never heard of this. Will definitely check it out. Thanks!
[hiev3w7] (score 1, diepte 2) Yep np! My doctor described it to me as “pulling the plug on a barhtub”
[hiftbnb] (score 1, diepte 2) lol dude I’m not a doctor don’t ask me. Everyone else says it’s uric acid buildup
[hii8l0t] (score 1, diepte 3) Agree with you completely we dont know a lot about the body..so as there are different experiences my way is to follow diets and see which suits you best.
[hiftcj7] (score 1, diepte 2) Works awesome right. I was also told to drink a lot of water with it
[hifu1g7] (score 1, diepte 3) Yep! I am a fan - I think it is underused. And much cheaper than uloric.
[hif53hn] (score 1, diepte 0) I’ve had it for over ten years, both toes, both ankles, bones on top of foot. But it’s never hit both sides at the same time thank god!
[hifi0jg] (score 1, diepte 0) I've never had it in both feet at the same time.

At the same time I restarted allopurinol a couple of years ago, I had a major trigger (extreme job stress) that greatly exacerbated the normal flareups that happen when you start/restart the medication. I had flareups in my right foot (toe/ankle) that moved to my right wrist, then over to my left wrist, and finally my left foot before I begged for some colchicine. Fortunately it was never in multiple limbs at the same time.
[hig6ez6] (score 1, diepte 0) I had my first gout attack almost 20 years ago. Had an attack in both feet about 2 months ago. YMMV
[hignqsa] (score 1, diepte 0) Hopefully never.
[hihf3tp] (score 1, diepte 0) Both feet right now, and in the center too!

=== THREAD ppemkf ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2021-09-16  SCORE: 31  REACTIES: 36
TITEL: Foot pain
POST (source_id=post):
You can see from my history that I've posted about foot pain before and have tried lots of insoles, heel/toe support etc.

I had a flash from the past last night and remembered an old Irish remedy; it's supposed to help with cold/flu but I thought it was worth a try. 

I covered my feet in Vics vaporub and put cotton socks on then went to bed. 

This morning, my feet feel a lot better. The burning in my heels has stopped, the pain btwn my toes and the ball of my feet is almost gone and the general bruised feeling is much better too. 

I'm going to keep doing it at night and will update after a week or so. 

If you try it yourself, would you leave a comment please?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hd32kej] (score 11, diepte 0) Vics has menthol in it which is a common topical for pain. Biofreeze, icyhot have menthol as their main ingredient.
[hd33cch] (score 7, diepte 1 OP) I've never liked the cold of biofreeze etc but this doesn't feel as cold although it's the same principle
[hd3djac] (score 7, diepte 0) Someone in another online group shared these compression socks & a few people have them & say they’re great for pain. I haven’t tried personally, but wanted to share here. They also do compression gloves I see (had no idea such a thing existed!). 

[COMPRESSION SOCKS](http://www.finecompress.com)
[hd3inaf] (score 6, diepte 0) It's called Plantar fasciitis I used to suffer really bad with it. What I found that helps is cycle socks from Aldi helped they have special areas that support the foot better. I bought Hotter slippers which I spend most time in and that really helped. I discovered the vics on the feet trick when I used it for cold and cough, helped the pain and lovely soft skin too. Gentle stretches helped which was standing on a book with the heels hanging over and letting them sink to the floor, as the pain gets better you use thicker books. I also use Votrol rub, or Emu oil was great too.
[hd37myw] (score 4, diepte 2) Probably vics has a weaker concentration than biofreeze since it's not being relied on for pain relief. But if it helps, it helps.
[hd3c2v3] (score 4, diepte 0) I had a custom set of insoles made years ago called orthodics.  There kind of beat looking but the form of my foot never changes.  They are hard not very comfy for a week, then you feel better.  Wear them for a month, then stop wearing them because they start to hurt again.  So you go back to soft and fluffy shoes.
[hd3h5wl] (score 4, diepte 4) I thought it must’ve been American. I’m in Australia…
[hd33dm3] (score 3, diepte 1 OP) Let me know what you think
[hd33q9s] (score 3, diepte 2) I will. I spent all morning with an ice pack on my feet after standing all night at work. My whole feet are angry. lol
[hd58sk4] (score 3, diepte 2) Orthodics are made to a cast of your foot, it’s basically leather on plastic but it is worth it if your in a lot of pain.  See a podiatrist
[hd3gm9q] (score 3, diepte 2) What is tommy copper?
[hd3w2dr] (score 3, diepte 1 OP) The Dr said I had that but insoles didn't help. I've tried voltarol, deep heat, massage etc but this is the first thing that worked so quickly
[hd3wj6g] (score 3, diepte 2) It's probably the warming effect that relaxed the tendon. I found sleeping with one of those heat pads that last 10hrs in my socks at night helped too. Use whatever helps you. 
I found insoles made mine worse.
[hd47r8r] (score 3, diepte 0) Chronic plantar fasciitis here. 

Multiple times I've had cortisone shots in both heels to help the pain. 

This last time was only a month ago and I'm miserable again. We are trying a Prednisone taper and if that doesn't help doc says it's the boot again and off work this time for at least 4 weeks.... yayyyy
 (the physicalness of my work is really getting to me but if the doctor takes me off I get a small weekly stipend).

If that doesn't work then it's time for surgery...boooo
He said it's only maybe 60% effective
[hd4jetf] (score 3, diepte 0) Foot pain, especially in my left foot, used to be one of my primary symptoms. If it’s any consolation, it went away completely eventually during one of my fibro’s many random symptom shuffles. I thought it was plantar fasciitis also. Now I think it was just my fibro mimicking it. 

Fibro honestly seems like a disorder that subconsciously has knowledge of how every disease and disorder is supposed to feel and seems to really enjoy mimicking them almost completely at random.
[hd32fjd] (score 2, diepte 0) Thanks for this. I’m going to try it.
[hd45b8i] (score 2, diepte 3 OP) I can't really remember, just that they were awful and my family still laughs at me!
[hd495c4] (score 2, diepte 4) I was imagining maybe a dream of being eaten by a monster toes first, lol.
[hd3kwhh] (score 2, diepte 0) I’m going to try it.  My feet are always in the most pain
[hd4vr9r] (score 2, diepte 0) Thank you, to all of you who posted here. I’ve been walking in pain for months…occasionally needing to use a cane and I’m going to try your methods and hopefully get back to normal.
[hd5fqs3] (score 2, diepte 1 OP) Oh, I hope you find something that helps 🙂
[hd5h85x] (score 2, diepte 1 OP) Thank you for this. 
Fortunately I have an excellent GP who is well versed in fibro and often just as frustrated at the lack of help 

She knows I can't take codeine or brufen based meds bc of my IBS, so paracetamol is the only pain relief available to me. She had a bit of a rant about that, and how no alternative pain treatment has been developed in 17yrs! 

She always advocates for me to try different things (even things I've read/heard from others) bc she knows proper treatment isn't out there. I always tell her when I find anything new so she can pass it on. 

She's fantastic with my meds and will chop and change them until she's sure I'm on the best combination too. 

I'm glad you were able to get a working solution for at least one symptom, some pain can really get you down more than others. 

That's why I wanted to share my wee tip. It doesn't seem like much, but if it helps one other person I'll be glad.
[hd3vpyt] (score 1, diepte 1 OP) Yeah, I got insoles to raise my arch but they just gave me a different type of pain and made my knees sore too.
[hd3gh86] (score 1, diepte 1) I'm always seeing all sorts of compression things from tommy copper, I'm no longer surprised by any compression garments 😂
[hd3vh39] (score 1, diepte 1 OP) I tried these bf and had nightmares all night!
[hd40q1v] (score 1, diepte 2) Weird. What were the nightmares? Stuff that featured your body being squeezed?
[hd4k458] (score 1, diepte 5 OP) I've always had crazy dreams, but these were actual nightmares
[hd64b5v] (score 1, diepte 2) Orthotics! They will legit change your life. See a podiatrist. My feet were so bad and getting these made helped so much!
[hd4k0j9] (score 1, diepte 1 OP) This is very true
[hd4prm7] (score 1, diepte 0) Salanpas.

They are a game changer
[hd52gy7] (score 1, diepte 0) I really feel for you, after my fibro trigger (virus) six years ago I started getting foot pains, walking hurt and standing still or a mix of still and walking like in shops was literal agony, I was almost crying from shopping for 15 minutes with my girlfriend, was diagnosed with plantar fascilitis, did all the excercises and personally found they did not help me.

Then after another two years I had a random lightbulb moment, to stop wearing comfy trainers and swap over to my high ankle support hiking boots and gel insoles, this combination changed my life, I do still get very bad foot pain and occasionally Achilles tendon pains but this is a manageable amount of pain and the only times it is not is when I have been out for 3 or 4 hours hikes. 

This works for me but may not for others but mine were relatively cheap at £40 and last me 18 months to two years, at that point they are not supportive enough and I am back to near constant agony, also thick hiking socks help me too, it sucks not wearing trainers but I would rather not be in pain! 

Also worth mentioning is that I have hypermobility so this solution could be unique to me BUT the pain started with my fibro, hypermobility has been there my whole life but is a common fibro co morbid condition so check out the symptoms, mine got way worse with fibro, earlier this year I decided to say screw it and start using a walking stick at 36 years old, it lets me go further for longer with less pain and symptoms after I stop and in the following days, I do not get the stares that I expected and my friends and family have all been super cool and supportive about it, I am proud I had the bravery to do it.

Also here is a somewhat relevant ranty thing about my experiences with adaptations over healthcare and how powerful it has been to give myself some agency over my recovery 

After five years with this damn disease I have learned to start looking for adaptations to make my life better now and prioritise that along with pacing and long term changes that is sustainable to me slowly improving, doctor's have literally called me crazy, told me I am making up symptoms in my head and I have left too many specialists and Dr's appointments in tears and had a resulting flare that I said for me it is better to say fuck them, I will do what I can for myself and not rely on you Dicks and regain as much ability for myself and seek help inbetween this so that all my hopes are not pinned on the Doctor's.

Don't get me wrong if people can deal with that treatment then go kick their ass to get the treatment you need, it just did not work for me.

Good luck, I hope you find a solution that works for you as this pain is crap and sucks the fun out of you.
[hd542tu] (score 1, diepte 0) I have chronic plantar fasciitis. Never wall barefoot, especially in the house. Honesty? I bought Crocs. Game changer.
[hd5hkps] (score 1, diepte 1 OP) My feet are too narrow for crocs, so I feel like I have to grip them on with my toes. I wear quite sturdy slippers at home, we call them 'going out to the bin slippers' bc they have  a  proper sole, don't get wet etc!
[hd7bvyn] (score 1, diepte 2) if that's the case I also have slippers (and shoes) from Vionic. They're specifically made for plantar fasciitis and they helped a lot as well!
[hd5lq1q] (score 1, diepte 0) I agree with people that it could be plantar fasciitis. BUT if you also have back problems be aware that it could also be a herniated disc causing that heal and toe pain. Sciatica that goes down your leg and into your foot.
[hd3gtr7] (score 0, diepte 3) I don't know where you are, but it's some sort of company that makes compression socks, shirts, knee sleeves, all sorts of things in the US. (I assume it's a nationwide thing, but could be wrong)

=== THREAD jpc3zt ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2020-11-06  SCORE: 9  REACTIES: 36
TITEL: Supportive shoes??
POST (source_id=post):
For those that deal with fibro foot pain, have you found any super awesome shoes? I want some that are supportive but also feel like walking on a cloud. Would be a vast improvement than feeling like walking barbed wire.  Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gbdz14k] (score 7, diepte 0) Sketchers, they are supportive, memory foam soles and i love them. The winter boots are so warm but so lightweight too it doesnt feel like you are dragging your feet around. So so comfy, i will never go back
[gbe4bqj] (score 3, diepte 1 OP) Ugh! Isn’t it the worst!! I hobble like an old lady because my feet hurt all the time
[gbe069d] (score 3, diepte 1) One of the main things that my physical therapist said is to also use shoes with arch support, and if it doesn't, add inserts to it if you can. Also, ankle support is really important too.
[gbe0dyp] (score 3, diepte 0) Altra shoes are the absolute best! Here’s one model that’s extra cushy: https://smile.amazon.com/dp/B082PZ1MZJ/ref=cm_sw_r_cp_api_fabc_s9BPFbWSJVK08?psc=1

Cloud boots are super comfortable as well.
[gbe159n] (score 3, diepte 0) I second sketchers their memory foam trainers are the best. They've also massively alleviated my husbands lower back pain.
[gbeaxf1] (score 3, diepte 0) I third the Skechers - I work a full time and a part time job on my feet, and getting a pair with the memory foam soles was life changing. I won’t wear anything else to work. Have noticed significant difference in leg/knee/hip pain!
[gbebl7u] (score 3, diepte 0) I can’t believe I’m the only one suggesting Hokas so far! Since I’ve started wearing them daily (for work and exercise) with super feet insoles, I no longer have foot pain.
[gbeev8p] (score 3, diepte 0) I really like Shoes for Crews. I wear them both for work and for daily wear. I also really like Skechers.
[gbenko6] (score 3, diepte 0) There's literally a company called walking on a cloud lol, it's all comfort brand shoes. I know I love my rockport winter zip up boots. I find a cute looking shoe is the hardest to find, especially in my budget and size.
[gbetgm2] (score 3, diepte 0) Honestly I have orthotics and would be fucked at work without them. You should look into them :)
[gbdwavm] (score 2, diepte 0) Me too!
[gbebl9t] (score 2, diepte 2) When I was in person teaching elementary music, I walked like I had doubled in age. It’s better being home currently, but I would like to move a bit easier with good, comfortable shoes.
[gbee474] (score 2, diepte 3 OP) My niece, who is young and doesn’t fully understand, with hunch over and hobble and say “I look like auntie” it’s funny because she’s cute and hilarious but also sad because I’m in my 30s. We have to find some good shoes!!
[gbee8bk] (score 2, diepte 4) I’m in my early 40s. Let’s see if we can find something good!
[gbetuo7] (score 2, diepte 1) I was going to say the same thing. I have a lot of Sketchers and I will wear them to death.
[gbdzwph] (score 2, diepte 0) Before I was diagnosed, I was going to physical therapy and they recommended the Asics Kayano line (the other Asics styles are not as good). It did actually help with my hip pain. However, it's over $100 a pair, and personally I feel that the older versions (Kayano 19/20/21) are WAY more comfortable, but harder to find and more expensive. Their new ones are more thin and have less support and security.

Also, despite their rep for being ugly, Crocs has some good ass footwear. I recommend the "Crocband Flip" style for sandals (I use mine all the time), and also their "Capri Flips". They sometimes have decent looking high heels that are comfortable, believe it or not. Also, their "Classic Clogs" are pretty comfortable, but I do recommend wearing socks with them (fuzzy socks are the best). They have sales often too.
[gbe4hbz] (score 2, diepte 1 OP) Thanks for the link!
[gbeeo4f] (score 2, diepte 2) I prefer the flex thin or run comfort. I used to use the flex thin in my work shoes and run comfort for running/walking, but I love the run comfort so much that I’ve put them in my work shoes too.
[gbeyo5w] (score 2, diepte 2) I suggest signing up for emails and shopping sales. Especially with American black Friday coming up. Great time to buy shoes. Same with boxing day. I like a shoe that is easy to get on too. Like, I love my Dr Martens but some of them can be a struggle.
[gberigu] (score 2, diepte 0) I like Clark's Cloud Steppers. I have a couple of pairs of their really supportive flip-flops that can be adjusted in case your feet swell, Brinkley is one style but there are a lot on shoes.com and Zappos. They also have some cloth sneakers and boat shoes that are pretty cute. Some of them you can definitely tell are orthopedic shoes, but I managed to find a couple pairs that looked like regular shoes and weren't too expensive.

I've also read a lot of people mentioning Vibrams in old threads, but I've never tried them myself.
[gbewlc5] (score 2, diepte 1 OP) Thank you! I had some longer ago, prior to having fibro and they were helpful for my back issues. I’ll look into this.
[gbf7t8x] (score 2, diepte 0) First thing is you should go to a running shoe shop and get them to look at your feet, and determine what type of foot you have, i.e high arch, low arch etc.

For support, cushion is king and New Balance is probably one of the softest shoes on the market. Remarkably softer than all the top line runnings/casual shoes such as Asics, Nike, Adidas etc.  Wider toe box too which is better for support and their shoes come in heaps of models and variations to cater specifically to your foot.
[gbf8zyr] (score 2, diepte 0) I can't recommend Z-coils enough! I've tried EVERYTHING else. I tried (and spent so much money) on different shoes that my podiatrist recommended with little to no relief. Birkenstocks were my go to (even in winter) until I found these. Best. Shoes. Ever. They are pricy, but you just replace different parts, and the shoes last forever. I've worn them everyday for two years and haven't had to replace anything yet. Hope you find something that helps even if it isn't zcoil. www.zcoil.com. Incredibly supportive and by far the best at cushioning!
[gbfa5ar] (score 2, diepte 0) Yes! My right foot has been hurting nonstop since last Thanksgiving thanks to a family trip to Disney and a pair of “Go Walk” (ha!) Sketchers. The ONLY thing that helps is wearing comfortable shoes with a very slight wedge. My mom’s foot doctor told her to wear those type of shoes years ago and she told me to do the same, and no joke it actually worked! 

Also I never walk barefoot. I have foam insoles slippers for inside the house and a pair of slip on comfy shoes with a small wedge. A bandage type foot brace from Amazon has also been really helpful on days when I need extra support.
[gbham75] (score 2, diepte 1 OP) Thank you for that info! I hurt so much more after walking barefoot, which I personally love to do. I may need to invest in some slippers like you are talking about
[gbsrs10] (score 2, diepte 0) I bought a pair a Fila disruptors because they came in holographic silver color (lol) I was pleasantly surprised at how comfortable they are, I wear them at work all the time now.
[gbyjflg] (score 2, diepte 1 OP) Holo and comfy! Now you are speaking my language haha
[gc08dsu] (score 2, diepte 0) Danskos for work. 100% worth the price and I"m going on 18 months with the same pair.
[gbeefrk] (score 1, diepte 1 OP) I looked up the insoles. What style do you like/find most helpful?
[gbeezt9] (score 1, diepte 3 OP) Thank you!
[gbej2pu] (score 1, diepte 1) Came here to recommend this too!!
[gbeh0li] (score 1, diepte 0) Oofos.
[gbewbu6] (score 1, diepte 1 OP) Haha now that seems like a company I need to look into!  Ugh I have the same problem. I want a simple slip on but in like 5 colors. $150 each isn’t going to work
[gbf90z2] (score 1, diepte 1) **I found links in your comment that were not hyperlinked:**

* [www.zcoil.com](https://www.zcoil.com)

*I did the honors for you.*

***

^[delete](https://www.reddit.com/message/compose?to=%2Fu%2FLinkifyBot&subject=delete%20gbf8zyr&message=Click%20the%20send%20button%20to%20delete%20the%20false%20positive.) ^| ^[information](https://np.reddit.com/u/LinkifyBot/comments/gkkf7p) ^| ^<3
[gbhabh5] (score 1, diepte 2 OP) Good bot
[gbhaaez] (score 1, diepte 1 OP) Thank you so much for the info!

