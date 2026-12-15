# Label-batch batch_0294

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
Schrijf het resultaat naar `batch_0294.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: wmtsp4, 8zg3c7, 1wa8fgy, 14n1e31).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD wmtsp4 ===
SUBREDDIT: r/rheumatoid
DATUM: 2022-08-12  SCORE: 11  REACTIES: 41
TITEL: Mostly my feet and ankles bother me but I have low level pains in my fingers and hands. I can’t tell if they’re swollen - sometimes they look a little puffy. My wrists hurt always. Would you say fingers are swollen though?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ik1kjx1] (score 11, diepte 0) Every time something feels sore or swollen, take a picture. Eventually you will have a good sense of what swollen looks like for YOU, if that makes sense. 

FWIW: The knuckles look red but your fingers are missing the shine that swelling will give as the skin is stretched tighter. Did you take any Tylenol or Motrin today?
[ik1cn6h] (score 7, diepte 0) No they don’t strike me as swollen
[ik1fgpd] (score 6, diepte 0) Does it feel stiff while making a fist ? That would be a test. 

 My first finger is swollen but not visible at first sight. I can’t make a fist like you have in your second pic. My index finger closes only 95% I would say.
[ik1l6q5] (score 6, diepte 0) My dr looks at the space between my knuckles when I make a fist to determine swelling. That may help you.
[ik2f7lr] (score 4, diepte 0) Look normal but normal ranges for everyone, friend. If it feels weird, you're in the driver's seat and know your body better than anyone. Wishing you well
[ik2s5gn] (score 3, diepte 2) RA is a systemic disease. You might be showing more swelling in certain parts of the body but it affects the body as a whole. You can’t just have it in one finger or an ankle. You might see swelling only in those places but it is still a disease of the body.
[ik7g9u3] (score 3, diepte 6) So, I was going to suggest Stills Disease, which is what I have, when you mentioned your wrists and ankles, specifically. But I don’t think your other symptoms meet the diagnostic criteria. I hope you get it figured out, though, or at least get in to see a rheumatologist soon! If it’s autoimmune/autoinflammatory, they can get you started on a treatment like Methotrexate or Prednisone, even if they can’t give you a specific diagnosis yet.
[ik1nvt7] (score 3, diepte 1 OP) Tylenol last night nothing today
[ik2jssh] (score 3, diepte 1) Yes this! You know what your non swollen hand looks like. Save the pics for your doctor too
[ik1x9h0] (score 3, diepte 0 OP) I also get random pains that are extremely sharp in different fingers. Because I’ve had so many issues with my feet and ankles, I’ve just ignored my hands because it doesn’t bother me as much. I like to go walking and hiking a lot so my quality of life is more affected my the feet issues. The hand pain comes and goes. 

I’ve always had cramps and lots of pain when I write with pens or pencils. Computers were a godsend, and I was in high school in the 90’s so they came just in time for me to utilize them to their fullest! 

I have broken my right arm- right above my wrist THREE TIMES in my life! Once when I was 9. 

Most recently in 2017 broke it really bad, had to have surgery screws and plates.

Had extreme nerve pain. Begged to have hardware removed one year after the fracture.

Nerve pain did get quite a bit better but never fully went away.

A year later I was on a roller coaster holding on tight when the coaster “clicked” and jolted. It was the first ride at knotts berry farms and I didn’t want to admit it was broken, so I went on another ride and didn’t hold onto ANYTHING in the cart-  just held my arm 😂😂

Went to the “saloon” had a couple beers and waited for my family to finish having fun. Went to urgent care, where they confirmed I did indeed break my arm in the exact place it broke before.

It never seemed to heal after that and eventually I gave up and stopped going to my orthopedic doctor. I had had the cast removed but X-rays later confirmed it was a chronic fracture :-( I still think it’s broken, I can feel ridges on the bone. So now not only do I have a little nerve pain but I have the fracture pain there as well.

I’m able to just ignore it though because it’s not nearly as bad as my foot and ankle pain.

Anyone else experience chronic or slow to heal fractures? Apparently it was very abnormal that it broke in the same location- I think normally bone that has healed is supposed to be stronger? I hate a bone density scan - completely my idea as the doctors didn’t think density was the issue and they were correct my bone density is great! The doctor had warned me that removing the hardware can be risking and can result in rebreaks but it was still surprising as it seemed like it was fully healed and a year had gone by! And hardly any pressure was out on it! I literally was just holding onto the railing on the inside of a roller coaster, I think maybe it’s because my arms were tense and fully extended. I won’t go on roller coasters anymore.

I now experience pain in my LEFT for arm in the same location as the break and pain that’s on the right. I think it might be psychological though- like sympathetic pain haha! It mimics the pain that’s on the right side.
[ik2vh85] (score 3, diepte 1) I disclocated and fractured my pinkie toe in mid March. A month later I had an X-ray to confirm it was healing correctly. The X-ray showed it had JUST begun to mend. It has been 5 months and it is still crooked at the fracture and swollen. My doctor said my RA medication would slow down healing but wow. I can’t believe it is STILL healing.
[ik2gplj] (score 3, diepte 0) If it helps, I am not much of a sweller. It took a couple months from the initial onset of RA for my hands to actually look as bad as they felt. I still have swelling off and on 9 months later, but my pain is pretty consistent.
[ik2hz4z] (score 3, diepte 0) It’s easier to see swelling if you make a fist and then check your knuckles. You should be able to feel and see each bump. When mine are swollen it’s  basically a smooth soft line.

i was taught the 30 days hath september rhyme as a kid. I can’t do it in a flare 😂 https://www.theteacherscorner.net/calendars/number-of-days.php
[ik35f5x] (score 3, diepte 0) i can’t say without knowing what your hands usually look like/ did before RA. I’ve always had fat knuckles so my fingers already kinda resembled those of someone with arthritis before it actually set in. 

now my left middle and ring fingers are permanently swollen ever since January 2021, after accidentally stabbing myself cutting an avocado lol. i already dealt with finger/ hand/ wrist and elbow swelling, stiffness, and pain before then. but I think stabbing myself somehow triggered my arthritis and it just never got better in those two fingers. 

my pain is worsened when I’m more swollen, but I’m also always in pain in certain joints- hands/fingers, elbows and knees are the worst. I also get pain and swelling in my feet and ankles pretty regularly now, so I feel your pain. it feels like they’re broken and makes walking hell. I hope you find a treatment that works for you soon!
[ik1dg4w] (score 2, diepte 1 OP) Ok thanks! It’s probably not possible to have RA just in my feet and ankles and not hands I assume it would be showing up here too right? Waiting on my referral but I’ve had issues so long and I don’t know what’s causing it. Lots of tissue damage on MRI of feet and ankles.
[ik42mta] (score 2, diepte 4) What other symptoms do you have? Do you run high fevers or get any rashes? Your joint involvement sounds like a specific type of arthritis to me.
[ik7k6pe] (score 2, diepte 7 OP) Thank you! 🙂🙂🙂
[ik1e9aj] (score 2, diepte 0) I’d say your knuckles do look red.
[ik1ntn4] (score 2, diepte 1 OP) Yeah that happens quite a bit but it’s kind of new like maybe the last couple months.
[ik2hpf3] (score 2, diepte 2) Yeah, it’s not a good sign. My doc made a point to comment on my red knuckles being a sign.
[ik1nzsg] (score 2, diepte 1 OP) Yes stiff and sometimes my fingers feel stuck I have to manually move them to bend or straighten
[ik3fuya] (score 2, diepte 1) This! I usually will make a fist and the amount of white and red I see I can determine how bad my inflammation is. Or even if I can actually make a fist at all 😅
[ik1u4bp] (score 2, diepte 0) Possibly your middle finger and pointer finger but I’m not 100% sure. Definitely bring up your stiffness to your RA doctor.
[ik3l7ib] (score 2, diepte 2 OP) Wow! How did you manage to dislocate and fracture just one toe 😅 It sucks there’s no medication yet that encourages the body to heal. I know there’s a lot of experimental stuff but hard to know who to trust and it’s all so expensive.
[ik3lhn3] (score 2, diepte 3) I broke it spectacularly by jumping off a boat in Hawaii. I just caught the edge of the boat with my toe which kinda spun me a little. It was literally pointing sideways. Luckily we were on a sand bar and my husband yoinked it back into place quickly. It honestly didn’t hurt until it started healing lol.
[ik3rxd5] (score 2, diepte 4 OP) OH My GOODNESS! That still sounds painful and kinda scary!

I just now noticed your name is travel turtle! I friggin love the turtles in hawaii! Why do these accidents always have to happen on vacation… especially hawaii!?! I want to live there some day! The warmth melts a lot of my pain away 🫠🫠🫠
[ik5znae] (score 2, diepte 5) Hawaii is the only location I truly feel my best. I feel like what remission might feel like. And I WAS swimming with the turtles when I broke it lol. I love turtles.
[ik62qb5] (score 2, diepte 6 OP) Same. 😍😍😍 It’s literally what I’m working for- to save to someday live there so I can maybe feel ok and sometimes even GOOD!!!! If reincarnation is real- I want to be a sea turtle! They get to swim with fish and munch on their favorite snacks all day! 😅
[ik62zcu] (score 2, diepte 6 OP) I live in the PNW- and although I LOVE the NW beauty and nature, the winter and LONG non-spring are horribly painful to me.
[ik637ti] (score 2, diepte 7) I just moved to the Midwest from the Seattle area. It’s weird how much I missed sunshine.
[ik66jmo] (score 2, diepte 8 OP) We have a lot in common! Midwest though? Hmmmm not sure I can be far from the ocean- might feel landlocked or something 😂😂😂😂
[ik3mdgm] (score 1, diepte 3 OP) Well my whole body hurts but I also have fibro so that makes it all confusing 😂😂😂 both ankles and feet have soft tissue damage and swell up, old ligament tears and spots without cartilage. Thinning spaces between joints. Haven’t imaged knees in a long time but they’re missing cartilage and they are swollen and they hurt all the time. Wake up sooooo stiff every freaking day for the last two years or so. Crp is usually 4/5. It’s looking like I might get into the Rheumatologist in September rather than October if I’m willing to drive a bit! So hopefully I’ll get some type of answer soon.
[ik50trz] (score 1, diepte 5 OP) Low grade fevers that have no rhyme or reason- like 99.5 when my base temp is 97.8 on same thermometer. But I’ll go a month Without having one and then sometimes have them daily! Night sweats for the past five years though so I don’t know what happens at night. They’re very extreme- have to get up change sheets or sometimes sleep on towels. I’ve been told could be hormonal started age 35 ish

The only rash I’ve ever had was from a sun allergy on my chest. I don’t get it as bad now but for a few years I would get raised red bumps that were extremely itchy. It was awful! I found a special sunscreen for sun allergy and after using that for a couple years I don’t get the rash even if I forget it. I still wear sunscreen if directly in the sun of course or if im going to be exposed for more than 30 min - but don’t always need to use the special sunscreen!
[ik5iqsr] (score 1, diepte 6) Yep. Sounding more like dermatomyositis.
[ik5mxz3] (score 1, diepte 7 OP) Did a google image search- doesn’t match. Most my issue is in my ankles. Was just posting my hands because I was curious if the puffiness is considered swelling. They’re painful but I don’t think they’re swollen. 

Thank you though! I do have some blood work in that will check for antibodies that would likely show up for any of these diseases so if it is something along this lines, I hope to figure it out.
[ik5nypq] (score 1, diepte 8) So your chest rash sounds like a V sign and you have gottrons papules on your hands. This can be a slight flush but overtime there can be shiny plaques. 

It’s not normal to only have a symmetrical rash on your knuckles, the only disease this occurs in is DM, or some weird contact allergy but this is unlikely. 

Some photos on google images are only the rash in full bloom. It can be calmer than that. Your photo is what my hands look like 80% of the time. DM is also photosensitive. 

It can also co occur with other AI diseases. It’s more likely actually. 

You don’t have swelling but you have color. I’d go to a dermatologist.
[ik5pp9w] (score 1, diepte 9 OP) Ok thank you for the information! I definitely have muscle weakness and pain. My eyes are photo sensitive 😅 not sure if that matters! Skin has gotten better. Use to use topical steroids but don’t have to anymore. Definitely worth exploring.
[ik5ipe4] (score 1, diepte 2) Look into dermatomyositis. This was me.
[ik1nq8h] (score 1, diepte 1 OP) Ok thank you! I guess I just need to be patient 😅 I’m so eager to figure out and possibly stop further damage and pain.
[ik2o5id] (score 1, diepte 1 OP) I remember that! I learned that when I did some accounting work 😄😄😄 I Definitely can see my knuckles
[ik3lqan] (score 1, diepte 1 OP) I’m diagnosed with fibromyalgia and i absolutely think a lot of my pain is from it. But the reason I’m curious about RA is the amount of soft tissue damage I have in my feet. I’m not a doctor or an expert- so perhaps I’m wrong but when I read all their findings and feel the amount of pain I have that’s only getting worse- it makes me want to figure out WHY. Fibromyalgia doesn’t cause damage to any soft tissues (at least I don’t think it does) And the fibro pain I’ve experienced in the past was never so specific to what I feel in my feet! I do still have the over all body pain from fibro and tender points in my hips and elsewhere. I get some crazy leg pain that I would attribute to fibromyalgia. 

But my understanding of RA is it would be attacking my hands too. And I don’t think they look swollen, however they are stiff. So that’s why I was curious - if others thought they looked swollen or not. Curious if I’m even on the right path. I know I’m missing cartilage in various parts of my body- and have narrowing spaces between joints. Perhaps it’s osteoarthritis. Hopefully I’ll find out soon 😊
[ik3kz1p] (score 1, diepte 1 OP) Thanks! I should’ve clarified I don’t have an RA dx- but I am pushing doctors to find out WHY I have so much damage in my MRIs of my feet. My primary was like “I don’t know but we just have to deal with it”

And then it got worse! Had ankle reconstruction and the surgeon said one area had absolutely zero cartilage remaining but in other areas the cartilage was fine. MRI shows tenosynovitis, tendinitis, chronic tears, cysts, osteochondral defects and more. Latest X-rays show possible bone spur and always there is swelling. I have instability - I think both my knees and ankles would be what ehler Danlos patients look like but I don’t present that way everywhere. (Hyper mobile) 

They’ve checked my blood for RA  a few years ago and it was negative and have never checked again. My CRP hangs out around 4/5.

So I have a referral to the rheumatologist and I want to look at RA and other inflammatory diseases. Or maybe it’s just regular arthritis.

They initially say everything is fibromyalgia. I had to push for foot MRIs and then it was like - oh no this pain is not fibro you have torn ligaments and old fractures and plantar fasciitis! 

I’m looking at my hands now because I assume to have RA my hands would need to show it too. I do experience pain and stiffness and some red knuckles. But it’s NOTHING compared to the pain in my ankles. I had knee surgery in my late 20’s to re align them (lots of patellafemoral pain) and the surgeon said he was surprised to see the amount of arthritis I had at such a young age. I don’t know if he meant I HAVE arthritis or just that there is missing cartilage. My knees didn’t feel much better after that surgery and in fact I have other issues with my tibia protruding (they cut and moved my tibia) so it’s very painful and I can’t do a lot of yoga that requires kneeing etc. 

I fall down a lot, I think it’s due to the instability in my ankles but now my left ankle has been made sturdier with the surgery. My knees lock when I walk, stairs are kinda difficult because of that. I still stay fairly active with walking and other activities but I obviously can’t run! I used to love dance aerobics but can’t do that right now. I’m 41 and I am not ready to just give up and say “it is what it is” I feel certain there has to be more I can do to make my joints feel better. Tried lots of PT and acupuncture. And other therapies. The foot pain used to just be on the inside of my ankles. Now I also get it on the top of my foot. Especially the left side since I recently fell and sorta put more weight as I was falling forward and bent my foot. I think that might be where the bone spur is…

That sucks your finger never got better ! I hope some day it does- perhaps you’ll find the right medication or therapy! I’m very slow to heal too- but it seems like eventually things get a little better with time. Damn avocado!!!!
[iknmqus] (score 1, diepte 0) calcium and dont lift heavy stuff also rest also meds may be causing this
[ik31em0] (score 0, diepte 0) You might have fibromyalgia

=== THREAD 8zg3c7 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2018-07-16  SCORE: 7  REACTIES: 41
TITEL: What brand shoes do you wear to help with pain management?
POST (source_id=post):
When you're on your feet too much, and the pain crawls up your legs to your back and the hobbling starts, it really makes a difference in how quickly that pain comes based on what your footwear is. 

I can't walk barefoot for too long or the bonespurs start up. My lower back feels like it's going to snap in half. My legs are on fire and I'm limping. Uugghhh! 

So....what are the best sandals and athletic shoes for walking, standing, or moving about as painlessly as possible??

The best arch support. 

The best ankle support. 

The best balance for standing too long. 

The best "I'm going to hurt real bad later" shoes that have helped you?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e2ivyxy] (score 5, diepte 0) I found that shoes made specifically for hiking work great. They are meant to be comfy and supporting in bad terrain, and they do a great job for me. Keen, Merrel, and others fron Atmosphere, a spin off outdoor store from Sportcheck. Not cheap, but I can stand all day in my Keens.
[e2ihc9z] (score 4, diepte 0) For me it’s Skechers. They wear out fast but are very comfortable.
[e2ij9lp] (score 4, diepte 0) I like Born. They are orthopedic, not super high arch, good materials, and you can find them on sale for a good price (two I bought on sale were $35 and $65). Vionic is good also.
[e2ix159] (score 3, diepte 0) Merrell Jungle Mocs
[e2ify9q] (score 2, diepte 0) I’ve found adidas are pretty comfortable. I have super high arches and the cloud foam ones are comfortable enough for me to walk around during smaller flares. 
Other than that, I’m on the lookout myself! Kind of tired of just wearing tennis shoes lol but what else can you do when “glass foot” is a thing 😅
[e2ig7n5] (score 2, diepte 2) Ouch! Any kind that have cloudfoam, it’s memory foam padding and it helps so much!
[e2igci5] (score 2, diepte 4) Glad I could help!
[e2ikemy] (score 2, diepte 0) Birkenstocks, Orthoheel, Clarks
[e2jgsxn] (score 2, diepte 2) They are!
[e2jjdtc] (score 2, diepte 3 OP) Googling..... Thank you!
[e2iubuk] (score 2, diepte 0) ASICS but I use power step inserts. Each shoe brand (some styles) are different due to pronation. Unless the shoe has foam I replace the insole with power step. Blue insoles with jelly heel if you have heel spurs and burgundy if just foot pain.
[e2iwamf] (score 2, diepte 1 OP) I have the inserts. The kind where you step on this gel thing and you find out what size/dimension is best but it makes my heel higher which causes slippage. :/ 

I haven't tried the actual gel inserts tho thank you!
[e2iy8mp] (score 2, diepte 2) These are different. They have metal running through the insert. The insert is soft. They don’t take time to break in. The gel heel is just the heel. Many compounding pharmacies sell them. You can call around locally. I recommend go in when your feet are killing you. I felt immediate relief. You can also try the gel heel and the no gel seeing which you prefer. They run 33 here and sometimes I can get them for 22 on Amazon. I paid 33 the day I tried them they really helped. My physical therapist recommended them.
[e2iypc3] (score 2, diepte 3 OP) That sounds like a good recommendation then from a PT :)
[e2iwn0w] (score 2, diepte 2) Thats also what I like, they are durable even for everyday life. Usually I will trash a pair of shoes in 6-12 months, but my Keens are doing great 2 years in. Need new insole inserts, but on the outside they aren't falling apart.
[e2iyjht] (score 2, diepte 3 OP) I'm loving their website. I've definitely seen those shoes before and they even look soooo comfy!
[e2iyqqo] (score 2, diepte 0) I have Toms, Birkenstocks, and eccos. Some people get in more pain with Burkies though.
[e2izzee] (score 2, diepte 0) I use ballerinas from Crocs for most of the year, since finding these my walking has been so much easier.
[e2jbqiv] (score 2, diepte 0) Fit Flops and Crocs dual comfort flip flops have helped me the most.  They work better for me than Abeo, Skechers Birkinstock or Merrill oh and vionics.  Tried sooooo many.  Professional orthotics didn't help either and actually hurt my back.
[e2jjcww] (score 2, diepte 1 OP) Fit Flops. That sounds like comfort!
[e2jiks0] (score 2, diepte 0) New Balance or Ryka sneakers. I do wear regular Nike foot flops, but  if my feet act up, they're back in sneakers again. Was told not to wear foot flops anymore, but it's summer and I hate shoes :)
[e2jlxdl] (score 2, diepte 2) For me, New Balance are the best sneakers ever. No breaking in period either. Comfy straight from the box. I also have custom orthotics I wear in them that cushion my feet and help immensely
[e2jl823] (score 2, diepte 0) Orthoheel, also called vionic, are the only shoes I've been able to find that actually help me. Good luck!
[e2jn4pk] (score 2, diepte 0) During the summer I wear Birkenstocks. They’re supportive and feel amazing.
[e2jo7ej] (score 2, diepte 0) My physical therapist made me get Asics 6000s. But she had a list of options and I tried on a bunch to find ones that properly supports me, and it's diff for each person. But these shoes have really changed me! No more pain.
[e2kj1ef] (score 2, diepte 0) My favorites have been Under Armor running shoes (they discontinued Long Runs which is what I got last time, good thing I bought 3 pair), and specifically [Nike Air Zoom Pegasus 35 Premium](https://www.nike.com/t/air-zoom-pegasus-35-premium-womens-running-shoe-8MAy2z/AH8392-001).  

For me, my biggest need is light weight.  If I wear a heavy shoe, my knees and hips are total trash within an hour.  The soles on both the shoes I have are soft enough to not make my feet feel bruised, but not so mushy that I feel unstable (or rather more so :-| )  I also have high arches, and these support me very well.  They breath well too, so I don't get sweaty feet which makes them ache.  Overall, I am very picky, and it took me hours to find these.  I love them.
[e2mcs8k] (score 2, diepte 2) I find them very comfortable for standing because I don't get pressure point sensitivity on the bottoms of my feet, and the material has give to it so I don't feel like my feet are being compressed into a singularity.  The only downside of wearing a running shoe there is no ankle support, but I am very pressure sensitive and don't have many joint stability issues, so it's fine for me.  I also really like that running shoes are just a smidgeon higher in the heals than other shoe styles I've tried as it reduces the aches I get in my calves.

A lot of people really like the running shoes with memory foam inserts, but I think they collapse/compress too much, get hard when they do, are way too heavy, and when the insert compresses after walking around for a few minutes the shoes feel too loose on my feet.  All the support I felt at first is gone after a few hours of wear and doesn't come back.  I way prefer a shoe that has inserts that conform to your feet over a few hours-days and stays that way, and has a high quality softer sole to provide the give and pressure relief.  Overall, that combination makes me feel way more stable and supported when walking or standing than having the insert mush around on me feeling slippery.

Edit: My husband has the Nike's I linked also.  He spends most of his day standing while doing lab and clinic work in dental school, and he loves them.  They are his favorite shoes so far for standing a lot.
[e2s7lte] (score 2, diepte 0) Crocs are my go to.
[e2ig5ii] (score 1, diepte 1 OP) Ya, I got low arches but need arch support for my heel spurs and standing is almost intolerable. Ankle injuries and back problems on top of fibro are so fun! 

Any type of Adidas?
[e2igbhn] (score 1, diepte 3 OP) Cloudfoam. Thank you!
[e2iioc4] (score 1, diepte 1 OP) I'll try those too. Thanks!
[e2iw6mu] (score 1, diepte 1 OP) I'm not familiar with Clark's. I'll check those out thank you!
[e2iu6et] (score 1, diepte 0) Clark’s, Børn, b.o.c, Sofft
[e2iw7q9] (score 1, diepte 1 OP) Are those sold in U.S.? I've never heard of them.
[e2iwcnu] (score 1, diepte 1 OP) Nice! I like that idea. I need a more durable rugged type but not to heavy either. Never heard of Keen either. Thank you!
[e2j0wfw] (score 1, diepte 3) They look really nice. I order shoes a half size bigger to put the insoles in my shoes. I’ll check out the keen too. They look great.
[e2q5scy] (score 1, diepte 1) I agree. I bought a pair of Oboz for a hiking trip and they have become my “every day” shoes.
[e2iyo0j] (score 1, diepte 0 OP) It's hard to shop for because the shoes are advertised for Running or Walking. I just need to be able to stand, or walk around the house, grocery shop, cook....basic stuff that hurts everywhere. I figured whatever nurses wear are best.
[e2jjohe] (score 1, diepte 1 OP) I was barefoot a lot. I love the sensation on my feet of grass, sand, dirt lol but it has led to so many problems. Low arches and heel spurs. Ugh. Then not having proper wear led to lots of back problems. I wear cushion flip flops but I have to wear my tennis shoes to do dishes or anything I have to stand more than 5 minutes. I dont want multiple pairs too. I'm a "that one works, dont change it" type. I have champion slip on tennis shoes now but I can tell I need to really invest before I cant walk at all. I'll try New Balance and it sounded familiar to me for people on their feet all day type.
[e2jozos] (score 1, diepte 1 OP) Awesome! Thank you :)
[e2kliff] (score 1, diepte 1 OP) That's awesome. And they are comfy for just standing too?

=== THREAD 1wa8fgy ===
SUBREDDIT: r/Hypermobility
DATUM: 2026-09-07  SCORE: 23  REACTIES: 41
TITEL: My feet constantly hurt
POST (source_id=post):
I (f31) was diagnosed with hypermobility a few years ago, last year I was given foot insoles to wear at all times.

I recently gained a job as a barista, I'm now on my feet all day. I find that wearing any shoe with my insoles are comfy until three or four hours into a shift, which makes walking back to my car painful after work. So I decided to try sketchers with my insoles, but found the arch in the sketchers makes the arch in my insoles too high, so I've tried sketchers without the insoles and at the beginning they were fine, had no problem, was comfortable all the way through my shifts, felt like my feet were fine, until about a month ago. As soon as I take mt sketchers odd after work the arches of my feet hurt, to the point that sometimes the pain travels to my ankle. 

I did a quick Google search for some answers, and I found that Sketchers are too soft for those with hypermobility. They don't give the support the foot needs to stabilise the rest of your body. 

So my question is, has anyone found any comfortable shoes to wear at work, suitable for a barista (we are allowed any foot wear as long as it covers the toes) with hypermobility issues, that will also be comfortable with insoles in them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p8ghxy0] (score 21, diepte 0) I highly recommend getting fitted for shoes at a local running store. Take your insoles with you. You don't need to be a runner to get good shoes. Every foot is different, but tell the associate what issues you have. Ask specifically to try on a "stability" shoe. Personally, Hoka Arahis have been a game changer for me, but your mileage will vary. 
It is recommended to alternate shoes daily so one has time to dry out.
[p8gckss] (score 13, diepte 0) I work in a restaurant and wear Vans old skool with the removeable pop cush insoles. 

I find they work quite well with custom insoles. You also will need to replace your insoles every 6 months or so. 

Other than that, you’ll want to soak your feet in hot water when you get home. Another server’s trick is to switch shoes halfway through your shift. 

I can always tell when I need new ones because my knee starts being a problem.
[p8gz235] (score 11, diepte 0) Change you shoes midshift. I worked temporary jobs that would require many hours of standing and I could never get used to it. My feet would hurt so badly, like someone removed all the cushion from underneath and all I felt was my bones on the floor. Someone gave me the tip to have two pairs of shoes at work, and when my feet would start to hurt, I would wear the other pair. Something about different pressure points with different shoes, and how your foot rests on it. I don’t know exactly why, but it works great!
[p8j2wq1] (score 6, diepte 0) Many great recs here. 

Going to add some ankle strengthening exercises and ice.
[p8i64f0] (score 5, diepte 1) Hoka Arahi’s are the best shoes I’ve found as well
[p8h23kj] (score 5, diepte 0) Many of the recs you're getting will cause issues down the road-by using shoes with narrow toes and a heel-toe drop you'll allow some muscles to just not be used almost ever.

This summer I've been transitioning to barefoot shoes and doing a lot of pt exercises for my feet and ankles (exercises I get from insta and YouTube usually). 

Unfortunately there are some growing pains with wanting to switch, but overall strengthening and using your feet and ankles will benefit you in the long run!
[p8hjpz5] (score 4, diepte 0) Wear compression socks!
[p8hmmg8] (score 4, diepte 0) I used to bring an extra pair or two when I worked in a restaurant. I also HIGHLY recommend Oofos. My podiatrist recommended them to me. They are “recovery” shoes for athletes or after an injury/surgery so they are a little expensive but very much worth it ($80-140/pair). They have sales from time to time and that’s when I get a new pair.  
Why I like them: They make me lean back on my heels instead of always leaning forward which made my toes do all the balancing work AND support. It has helped a lot and I feel steadier.  
They are soft but so supportive.   
My podiatrist also recommended that I get new shoes every year.
[p8ivufx] (score 3, diepte 1) I also like vans with removable insoles, I 3d print my own out of a material called Peba Foam. Could be worth looking into for anyone with any 3d modeling experience. I also make custom neck pillows, and chair cushions for my work truck….. and arm wrests and gas pedals I have a problem okay!!?
[p8hxbt9] (score 3, diepte 1) I only got my hypermobility diagnosis this week (although I've suspected it for a long time), and I love my barefoot shoes. I used to live in birks, and now they kill my feet. There was definitely a transition period, but absolutely worth it, I feel far more stable in them.
[p8izemh] (score 3, diepte 0) Foot 👏 strength 👏 exercises 👏

Katie Bowman’s website has lots of good tutorials. Cushioning isn’t really the answer and you’ve found out why… it’s a bandaid solution that wears off.
[p8gexj1] (score 2, diepte 0) I always prefer boots and Superfeet insoles if I have to be standing on concrete for more than a couple hours. Bates did well for me for a few years.
[p8gg7o0] (score 2, diepte 0) I overpronate and have relatively narrow feet. I basically live in my Mizuno Wave Inspire running shoes. I am not even remotely a runner, they're just my daily sneakers.
[p8haquf] (score 2, diepte 1) This is the way.
[p8kxfmo] (score 2, diepte 2) And the nice thing about using a specialty store is they typically offer exchanges or returns if the shoes are clean/not worn outside.
[p8h3n9c] (score 2, diepte 1) I was just thinking of suggesting varying which shoes you wear to work but this is a great idea too!
[p8h1021] (score 2, diepte 0) Hokas (I got fitted on the machine at Fleet Feet) with Aetrix orthotics (I got fitted on the machine at my shoe store) inside. Or any Birkenstock.
[p8hat8x] (score 2, diepte 1) This is my answer to foot pain, too. I transitioned years ago, when I was in my 20's and working a job that had me walking and on my feet. The daily pain was unreal! But once my feet and ankles got stronger, they've never hurt like that again. It makes sense, we do physical therapy for the rest of our bodies.
[p8hd4or] (score 2, diepte 2) Amazing! I'm so glad to hear from a hypermobile someone who has been doing the barefoot thing for a while!

Did/do you do any exercises for the feet and ankles? I like the ones I do, but I'm still struggling to really activate the flexors and tibialis posterior in my left foot - I constantly feel like I'm walking improperly:/
[p8hf9p5] (score 2, diepte 3) I probably didn't do much for the transition, honestly. I got away with it by being in my 20's at the time. Have you checked with a physical therapist? Everything's connected, could be a hip/knee thing impacting how your feet move. But yeah, this is one of the better things I've done for myself. Stick with it, it only gets better with strength! And barefoot shoes actually look nice now!
[p8ht7v4] (score 2, diepte 4) I've been to pt twice and have gotten some good exercises but they didn't seem to understand that cues for hypermobile bodies are different :/ I didn't know it at the time either so I would use the cues they gave me and only recently have realized that it has caused more problems than helped :'(
[p8h887e] (score 2, diepte 0) My feet constantly hurt too. I went to a running store and the best pair I found for me was the asics gel nimbus. They work great with my insoles.   
I also got dr scholls Madison cloud slip on sneakers. They don’t really work with my insoles but I just wanted something that isn’t a running shoe
[p8kzhun] (score 2, diepte 1) I absolutely love my Oofos and wear them as my house shoes. They have saved my high arches and fussy knees. 

One note about Oofos if anyone tries them: I found the sizing to be a bit off, so try them on in a store if you can. I went up a half size (I have a wide, high foot) and they fit great in the store, but I neglected to take into consideration the fact that I also have RA and am prone to swelling, so that's something to keep in mind if you need any wiggle room. 

They also have versions with the velcro top that you can adjust as needed, which is what I will probably go with next time I buy a pair.
[p8mp30s] (score 2, diepte 2) I 100% agree with this! Definitely try on in store. I had to go up a full size in one of their sandals but I was fine in my regular size in a different style sandal. I also need wider shoes because of my bunions and missing foot bone
[p8ilces] (score 2, diepte 0) Try cork soles. I’ve been wearing heels from this brand called reef and they use cork material to make their soles and I have had no pain even after standing/walking for 6+ hours
[p8it596] (score 2, diepte 0) i walk all day as a mailman, and have dealt with foot pain for years.  however, i recently found that zero-drop, wide toe box shoes basically make the pain nonexistant.  perhaps they'd help you similarly
[p92z8yn] (score 2, diepte 0) Shoes are good, but you also need to strengthen your feet. I bought an excessive amount of shoes while working retail, but none of it fixed the problem.

Two things to try:

Lay a rag on the floor, stand at the edge and use your toes to scrunch it up under your foot. Pull it all in, to engage your arch muscles. 

Stand on one foot and toss a weight back and forth to work ankle stability.
[p8kwjyu] (score 1, diepte 1) Seconded. My local store sent me home with a pair of Asics Gel-Nimbus 28s and they work well with my custom insoles and are available in wide. These may be a little too cushiony for OP if the Sketchers are too soft, but it couldn't hurt to try.
[p8l7wwm] (score 1, diepte 3) Yes, that's a huge plus! I also love that they will assess things like your gait so they can help pinpoint other factors that could be contributing to pain aside from mechanical issues with the foot itself. They had a lot of really helpful advice for me when I went.
[p8gntf1] (score 1, diepte 0) Do you have callouses? I get painfull feet if I don't file them every week. I don't even have really bad ones but they change the way I walk just enough for me to hurt.
[p8j0oct] (score 1, diepte 1) Definitely stability training in whichever parts contribute. I have hypermobile hips that radiate pain all the way to my toes, so core training for me. Walking barefoot at home (if able) counts towards strengthening them. 

Also, years ago I started with off-the-shelf insoles that didn't do it for me at all. Have custom made ones from a podiatrist that compensate for everything potentially causing pain from sunk arches to my walking/standing style. But be aware: there's a massive difference in quality. In the past, I've walked away (much poorer) from podiatrist that clearly didn't know how to deal with my feet. 

Get shoes that are specifically made for insoles, so you're working with a flat surface beneath the insoles. Also, cushiony shoes are great for knees, while "harder" shoes tend to work better for feet.
[p8hhbwq] (score 1, diepte 0) Try kiziks
[p8llfch] (score 1, diepte 1) What brand / style do you wear?  
I love my altras! I don’t think the new ones are nearly as comfy and am dreading the day when mine fall apart. You have to start slow w zero drop shoes if you’re not used to them but they are significantly more comfy for me!
[p8melt6] (score 1, diepte 2) I just went to the local running store and tried on what they had u til I found one I like (Topos).
[p9bramx] (score 1, diepte 1 OP) Thank you! I'll take a look at the website. I'm still learning a lot about hypermobility :)
[p8l1byv] (score 1, diepte 1) Seconding exercises (be sure to throw some achilles tendon stretches in there) and for the ice, I have some ice "socks" that have been lifesavers for me. 

The ones I've had for years are NatraCure Cold Therapy Socks, but there are all sorts of different types you can try. I like that these have an elastic compression type band that goes around the arch and feels very supportive while you're using them.
[p8j9gbj] (score 1, diepte 0) My work requires no slip and water resistant 😭 can’t find anything that meets all criteria without setting off toe pain or my Morton’s neuroma
[p8jxi2z] (score 1, diepte 0) Are you able to access physical therapy? I had foot issues and it turns out strengthening my hips helped immensely.
[p8kal7q] (score 1, diepte 0) Hypermobile and service industry worker of 17 years here. I have chronic foot pain, and there's nothing better than the non slip croc type shoe. Replace them every 6-9 months. They aren't exactly stylish, but I can work 11 hours on my feet in them.
[p8kdq5l] (score 1, diepte 0) I've done great Hokas but I hate shoes with ties. Slip on Rykas work well for me too. I can do all day at Disney in them. 

And my feet are a mess...
[p8kimcl] (score 1, diepte 0) When I was working a fast food job I needed flat shoes because everything with any support that I tried killed my feet. I found Xero brand barefoot shoes that are non-slip and they were the only shoe that didn’t make my feet ache all day.
[p8mhegw] (score 1, diepte 0) If not already mentioned, a foot rolling massager could help at the end of day or beginning of day; I like my trigger point one but there’s lots of types, it’s been helpful for me—in both a relief sense and a therapeutic sense. The latter being, I am more aware of my footing and adjust my muscles a little better

Good luck!
[p9bqz8l] (score 1, diepte 1 OP) Thank you, I will definitely give this a try. I never thought of exercises for feet to be honest.
[p8i9fb3] (score 0, diepte 0) There’s no answer except short shifts or a different job which allows some sitting, unfortunately. That’s the truth of it.

=== THREAD 14n1e31 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-06-30  SCORE: 22  REACTIES: 41
TITEL: Plantar Fasciitis?
POST (source_id=post):
I (F17) have had CRAZY plantar fasciitis since mid-May. It. Never. Stops. Standing still is the worst, walking and crouching down are pretty bad too. Even when I'm sitting or lying down, my feet hurt horribly. Swimming is the only thing that makes the pain manageable for a few hours, but its hard to get to the pool because it hurts to walk and drive. Not being able to exercise normally is making the rest of my body hurt too. 

I've been trying to get my sleep schedule under control, since I'm narcoleptic and my doctor finally found a medicaton cocktail that works for me, and my feet hurt SO BAD in the morning that I can't bring myself to get up on time. Even if I'm not tired, I just roll over and try to go back to sleep because of my d*mn feet. I'm really frustrated, because it feels like once I get one thing under control, everything else goes to hell. 

This entire thing is testing my patience so, so hard. The pain seems to get worse every day. Ive not had a depressive spell since I found my new narcolepsy medication in early June, but I woke up at 4:55am and Ive not been able to get out of bed because of both foot pain and depression. Its 10:06 now.

So, all that said, what do you guys do for foot pain? My doctor says that plantar fasciitis is super common in the EDS community. So far, I've been doing hot water/epsom salt soaks at night and Tens-unit therapy throughout the day when I'm sitting at my desk. Both of these things temporarily make me feel better, but it never sticks. Painkillers dont work either ofc. My shoes have thick memory foam and good arch support. Im desperate to find something that works.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jq504e3] (score 13, diepte 0) I had PF and PT, better shoes and a cortisone shot seemed to help until the pain came back. And then didn’t go away with any of the above.  

A podiatrist did an MRI and confirmed a Baxter’s Nerve entrapment. A nerve had literally slipped between ligaments in my foot and become trapped there.  

I had surgery to release the nerve - the recovery was a lot but worth it.  I’m now two years out and no recurrence of the pain.
[jq537c2] (score 9, diepte 0) I've been dealing with this since the beginning of the year. I got some stupid advice to use incline treadmill for exercise and it left me unable to stand when I got up in the morning. 

I bought some [insoles](https://a.co/d/3uV2QMQ) for my shoes that seemed to help. Also wearing shoes pretty much all the time seems to help. If I'm going to be standing at home for more than a few minutes I put on shoes. 

I also bought a theragun which provides immediate relief if the pain is very bad but I don't know if it's helping it get better. I thought breaking up all the scar tissue in my feet would solve the problem but nothing has made it go away completely.
[jq50fr5] (score 7, diepte 1 OP) Oh god, what a dreadful experience. I will talk to my PCP about getting a referral to an EDS-informed podiatrist. Thank you for sharing.
[jq4vdy3] (score 6, diepte 0) I had mine for over 6 months - decades ago, during my wedding. It was miserable. Mine was caused by a tiny little bone spur. I tried everything to try and get it to go away before my wedding -  I even had a steroid injection in my heel - it did nothing. In the end it just went away - I can't tell you if it was the stretches they had me doing or what, but I have been fine every since.
[jq6kvtk] (score 5, diepte 1) New fear unlocked. Holy god that sounds awful. 

I have a Morton’s neuroma that is tolerable until it’s not and this may be the encouragement I needed to get it fixed.
[jq55igf] (score 4, diepte 0) I do stretches in bed before a wake up or else it feels like I'm walking on two unsteady balls of white hot pain instead of feet. It's a bastardization of a stretch that a PT showed me years ago.

Basically, lay on your back with your legs straight. Pillow below your knees if you tend toward hyperextension there. Point your toes toward the end of your bed and push, curling your toes toward your feet. Keep your legs straight, hold it for a few seconds. You should feel it in your calves, ankles, and thighs.

Then reverse it. Keeping your legs straight, "pull" your toes toward your head. Flatten your foot and have your toes pointing straight at the ceiling, then keep engaging foot and ankle muscles to try to make them point toward your head. They probably won't and that's fine. You should feel some major muscle action in the back of your calves. Hold it for a few seconds, then do the point again.

I do this back and forth for a few minutes at least. There's still pain when I get up, but it's less agony to get to the toilet. I was told that the pain comes from muscle tightness in your calves. There are other very low impact stretches you can work into your day to help keep them looser and reduce pain to something more manageable. I hope this helps.
[jq6lnj0] (score 3, diepte 2) Seriously, the nerve pain I was having disappeared 💯 with the surgery.  

It was well worth it.
[jq58fym] (score 3, diepte 2) [This](https://a.co/d/51H6U97) is the gun I got. Real theraguns are hundreds of dollars but I am poor. 🥲 

It also helps me release muscle knots which is an added bonus.
[jq75frw] (score 3, diepte 1) Much like u/Psychological-One701 I use insoles and have a foot massager. I have these [socks](https://www.amazon.com/gp/product/B07434MJT5/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) and these [slippers](https://www.amazon.com/gp/product/B00594LRPY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1&psc=1). I alternate between wearing my indoor sneakers and the slippers when I'm home. I've been dealing with PF for about 4 years. If I stop using or doing any of these things the pain comes back within 24 hours.
[jq55yup] (score 3, diepte 1 OP) Thank you!!! I will try this! Also, you gave me an idea -- instead of using my tens unit only on my feet, I should try using it on my calves, if thats where the inflammation can come from. Thank you again!
[jq5q5c9] (score 3, diepte 0) Orthotic shoes and an electronic foot massaging machine have saved me! My husband got it from Amazon and when it flares up I use it and it hurts so much but also helps so much.
[jq680or] (score 3, diepte 1) Could you post info about which foot massager you use?
[jq5sah6] (score 3, diepte 0) Others covered my main points about stretching, wearing shoes at all times, etc. but the best thing that helped me in addition to everything you’re already doing is [arch bandages](https://www.pedifix.com/p-310-arch-support-bandages-p60.aspx) They helped me sooo much. For us with high arches and EDS it seems to help hold the parts of your foot together a little better. 

Try to be sure you’re keeping your feet bent and not with toes pointed while you lie in bed. Stretch calf muscles as often as possible. Also try out shoes for wide feet or men’s sizing, wearing a men’s shoe is much more comfortable for me than women’s because of the shape of my foot. 

Good luck and I hope you find relief very soon, plantar fasciitis is the absolute worst 🤍
[jq5sonf] (score 3, diepte 0) I have had planters with various pain levels for years. One thing I do is I always wear shoes, even to walk around the house. I have a set of crocs for in the house, because I'm cheap 😅 they are cushy with ok arch support.

Next is I massage the arch of my foot with tennis balls, it's not the most comfortable, but it does help. So does frozen water bottles. 

Also there are some exercises, I will stand on the edge of the stairs and do toe raises. 

I got these from a physical therapist, there was nothing wrong with my feet otherwise, we didn't know I had EDS at the time. I wear arch supports that cushion my heel as well, and that helps particularly if I am going to be standing a lot. I do my best to avoid standing in one place though. Cooking is a very difficult task for me 😅

Oh I also had a foot massager when I worked at a pharmacy and spent a lot of time standing. It hurt like hell but it worked. Made sleeping bearable. I had restless legs at the time from the meds I was one, and wearing high heels actually helped from the stretch in my feet and cavs. Which is similar to the stretch on the stairs.
[jq4u3ex] (score 2, diepte 1 OP) Rolling your foot out? Ive never heard of that. Nor using toe seperators. Ill look into both! I have always kicked my blankets off in my sleep. I forget what brand of shoes I wear, but theres a small shoe store in my town and a guy with EDS works there; he helped me pick out my shoes with the understanding that I needed EDS-friendly shoes. Ive worn them for over a year without any problem until mid-May. 

I used to get restless leg too, but my clonazepam prescription fortunately put an end to that. I hope youre able to get out and do some walking today :)
[jq53vly] (score 2, diepte 1 OP) Thank you for your input, and Im so sorry this is affecting you too. PF is the WORST. I will check out the theragun and the insoles!
[jq797p3] (score 2, diepte 2) I love those socks. Definitely going to get some. Thank you for posting
[jq61ab8] (score 2, diepte 2) If links are allowed here, this is an easier way to explain the other stretch I do throughout the day, usually while brushing my teeth or cooking: https://www.mayoclinic.org/diseases-conditions/plantar-fasciitis/multimedia/foot-stretches-to-prevent-plantar-fasciitis/img-20008230 the one starting at "Right:..." I've not done the others so no experience there but the "Right:..." one will tell you immediately if your calves are tight and causing tension down in your heels. Again, hope it helps and good luck! You are not alone!
[jq58chq] (score 2, diepte 0) YES it’s been over a year for me, but finally finding answers.
I have a habit - as many hyper mobile people do - of standing with my knees over extended, like a flamingo. I’m trying to be more conscious to not stand like that or hyper extend, as it stretches the tendon running down to the feet.
The other things I can recommend are a Bosa Board and Correct toes. 
A good podiatrist and a physical therapist can also do wonders.
[jq59qbt] (score 2, diepte 1 OP) I used to do PT but they graduated me when I stopped making progress, since I do my exercises at home. I also have hypermobile knee tendencies -- I'll start paying closer attention to that! Ill also check out bosa boards and correct toes. Thanks!
[jq5a8dw] (score 2, diepte 1 OP) Omg yeah the wait can be awful for a diagnosis. Stick with it! Its unbelievable how few medical proessionals are educated about connective tissue disorders. I am also autistic, so I def feel you there. Hopefully some of the other comments can offer help with your PF too.
[jq5af6z] (score 2, diepte 1 OP) I was a marching band kid myself! Nope -- I have high scottish arches. Like, so high I have to get custom insoles. Its weird.
[jq5h9k6] (score 2, diepte 2) Wild! Mine look like I have an arch but as soon as I put weight on them it flattens out.
[jq5b2y9] (score 2, diepte 0) Mine started at your age. In 26 now and it's gotten some better (after it got worse durring my retail years) use a frozen bottle to help with the pain and stretch the muscles back out from tightening. Also a golf ball works wonders for massaging that. 
Then get you some insoles that are fitted to you. For a stand in the dr Scholls with the foot map are great. Get the inflammation down with somthing either from your dr or alieve then try to keep it from getting there.
[jq6ad60] (score 2, diepte 2) The brand is Renpho and it does heat and kneading and it has various length, intensity, and temperature settings. It’s like a box you put both your feet in. I think the one currently on Amazon is the newer version of mine (I’ve had mine 2.5 years now). I don’t know if I’m allowed to post links here but that information should be enough to find it!
[jq6lu9b] (score 2, diepte 3) Thank you. Yes, I found it on Amazon.
[jq5qyxr] (score 2, diepte 0) I suffered for over 2 years and then stupid Adidas slides cured me.
[jq4t01w] (score 1, diepte 0) I roll my foot out at night and wear toe separators. I have worn foot braces in the past and made to sure my blanket wasn’t weighing my feet down. The biggest change is proper footwear - what are you wearing? I wear Hokas. 

I also have very painful Restless Leg Syndrome, which is made worse when I don’t exercise and walk a lot, so I get stuck in a vicious cycle if my plantar pain prevents me from walking - then my legs throb, bubble, and sting all night. (Like last night :( )
[jrbfqhv] (score 1, diepte 2) thank you :) 

i like the silicone toe separators but i have compounding foot pain so i can’t tell if it actually stretches my plantar out or if my narrow foot makes the plantar pain worse so spreading out my toes helps it. 

and i roll my foot out in a therapeutic ball almost every night. it’s like how you might foam roll a sore muscle!
[jq4tb0c] (score 1, diepte 0) I am right there with you. I wish I had some answers.

Getting a cortisone shot in my heel has helped in the past. I’ve done everything else under the sun though, and I still really struggle with this. I’m so sorry.
[jq4ugsr] (score 1, diepte 1 OP) God, I'm sorry you're dealing with this too. I wouldn't wish this on my worst enemy. I'll look into cortisone shots.
[jq58pd9] (score 1, diepte 0) I'm pursuing a diagnosis for HSD/EDS and am right there with you. I'm 31 and have had it for about a decade now and only just learned of HSD/EDS (I'm autistic and learned there is an overlap in conditions that I very much relate to). I barely leave the house now because of my crappy heels so I'm glad you're learning about this sooner than I did!!!
[jq5a45o] (score 1, diepte 0) People with EDS tend to be flat footed as well- if you are wearing high arched shoes, it could be making things worse. Learned that the hard way when I used to do color guard lol
[jq67rtp] (score 1, diepte 2) I also have freakishly high arches...and PF for over a year now. 

You may need to pay for a few out of network PT sessions with a foot specialist. After a year, I just finally got PT in network specifically with a foot PT specialist. 

Also, I roll out with a frozen water bottle (right now, in fact) three or more times per day. That works way better than heat.

And once per week I get chiropractic adjustments in my feet & knees...but be careful! Only if the chiro has a lot of experience with feet (my guy worked with a podiatrist for several years. So I trust him).

Anyway,  I'm following this thread as well bc my feet have a few good days and then back to horrible. I'm hoping to read something new here
[jq5naut] (score 1, diepte 0) My first suggestion would be to have your foot measured by a professional.   I think most of us have oddly shaped feet.  I wore shoes 1.5 sizes too small because I was measuring from tip of  toe to heel instead of heel to the ball of the big toe. 

That simple fix made all of my shoes so much more comfortable and almost eliminated my issues with PF.

Edit: accidentally hit post before I was ready.
[jq6mdg2] (score 1, diepte 4) Honestly worth every penny. It’s one of my favourite things for foot and ankle pain. Also if my knees hurt it seems to help! Not sure how that works but it absolutely does.
[jq5zsdn] (score 1, diepte 0) Look into plantar fasciitis night splint (if you haven’t already). They keep the foot in a good position that keeps the tendons and fascia from getting so hypertonic overnight. 

Hope you get relief soon.
[jq6mpjc] (score 1, diepte 0) I had this for years. The stretches feel really good (like standing on a step with the front half of the foot and letting the heel drop down as far as you can, oh the relief) but don’t help the long term problem. Better insoles and supportive shoes are essential. It takes a long time to heal but mine went away with making sure every shoe had proper insoles. In summer when I wear less supportive shoes sometimes- I notice the pain again, but no where near as bad as it was when I wore shitty shoes with no support all the time.
[jq75ovo] (score 1, diepte 0) I've always done physical therapy and cortisone shots. It'd be worth it to bring either of those options up with your doctor. I have custom orthotics and my PF pain just came back recently. Good footwear is essential but doesn't keep the pain away for me. Also you can freeze a plastic water bottle and roll it under your foot while standing, applying some pressure and it can give you some relief.
[jq7amqo] (score 1, diepte 0) I had it last year for about 6 months.  It's awful.  I got some pillow slides and it helped alot for walking around.  But I basically just had to tough it out.  Sorry you are going through it too
[jq7j1u5] (score 1, diepte 0) I worked part time on my feet for 7 mos last year. As my ligaments would loosen and my feet spread, I'd have horrible plantar fasciitis pain. These [compression socks](https://www.amazon.com/Plantar-Fasciitis-Compression-Sleeves-Support/dp/B08LSV98R8/ref=mp_s_a_1_1_sspa?crid=20ODSCI1LN85Q&keywords=socks+for+plantar+fasciitis+women&qid=1688174994&sprefix=socks+for+pl%2Caps%2C240&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9waG9uZV9zZWFyY2hfYXRm&psc=1) helped a lot, but I decided the job wasn't worth the foot and hip joint pain, rolling ankles and slipping ribs.
[jq7klgt] (score 1, diepte 0) I had plantar issues for more than 2 years. I tried a lot of things, but I think getting new custom orthotics (with a metatarsal pad) is what has gotten me back to normal-ish, where I can tolerate doing the exercises that keep it away. 

Look into night splints too! Even sleeping in compression socks helped me. Don't forget to address the calf muscles that are connected to your foot.

Hot tip: don't do your toe yoga so hard that you pop your medial cuneiform (the big bone on top of your foot), that was  excruciating.
[jq9k4ul] (score 1, diepte 0) Most people wear shoes too small. No flip flops or sandals without serious support. 

Get a strasberg boot. That finally fixes it for most people

