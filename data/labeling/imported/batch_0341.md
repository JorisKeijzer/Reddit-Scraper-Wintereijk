# Label-batch batch_0341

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
Schrijf het resultaat naar `batch_0341.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1146ztn, 1jmelv5, 1wtjln4, 1kged9t, 150i3jg, 16wt3h9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1146ztn ===
SUBREDDIT: r/physicaltherapy
DATUM: 2023-02-17  SCORE: 18  REACTIES: 36
TITEL: Plantar fasciitis
POST (source_id=post):
For whatever reason, I have a ton of patients with B plantar fasciitis. Besides improving talocrural mobility, loosening up calf, foot instrinsic strengthening; are there any other recommendations for treatment?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j8ulfq9] (score 41, diepte 0) Night splints have a surprising amount of evidence supporting their use. But make sure they actually have plantar fasciitis as it is often misdiagnosed. (Pain first step in the morning, calcaneal tubercle pain) versus Achilles tendinopathy etc.)
[j8uo3om] (score 30, diepte 0) Definitely gonna second the possibility of misdiagnosis. Posterior tib strain/tightness often presents as heel pain. When in doubt strengthening hips does wonders for closed chain stability.
[j8uqfgq] (score 15, diepte 0) Big toe (1st MTP) mobility, improving extension if it is limited 

Gradual loading of the plantar fascia:
https://www.instagram.com/p/BjgMh7PFbBe/?igshid=YmMyMTA2M2Y
[j8v5hx2] (score 12, diepte 0) [CPG for heel pain plantar fasciitis](https://www.google.com/url?sa=t&source=web&rct=j&url=https://www.jospt.org/doi/pdf/10.2519/jospt.2014.0303&ved=2ahUKEwiz_r_01pv9AhWSkIkEHZQPAuUQFnoECAsQAQ&usg=AOvVaw0Wj8nKpsMIURKFErW5y9pC)
[j8v8rzi] (score 11, diepte 0) Fix the movement not the body part
[j8vdsac] (score 11, diepte 0) Always check the spine
[j8uvp6t] (score 10, diepte 1) Core control in heel strike?
[j8uqn3y] (score 9, diepte 0) Calf raises with toes elevated
[j8uz9yo] (score 8, diepte 1) A classic and reliable fail safe
[j8uravp] (score 6, diepte 0) Bilateral is worse prognosis especially if they are heavy, have a longer duration of symptoms and work on their feet.  In that situation, they can definitely plateau at a level they are not satisfied with, or more likely find temporary relief with frequent flare ups related to activity. In these cases, where they are not able to do relative rest, I set expectations low and focus on training for flare up management rather then long term resolution of symptoms. 

Shoeware is also key including what they wear inside the house.  Switching out a flip flop for a well supported sneaker goes a long way with an over pronator. Brooks has good motion control shoes but are a little pricy. I don't touch orthotics, results seem mixed including some negative outcomes. night splints are good for tough cases, though patients often hate them and compliance is not great if used in a broader population.
[j8xosm8] (score 6, diepte 0) Radiculopathy
[j8yg06t] (score 4, diepte 1) Yes totally agree, the patients I have that use night splints vs the ones who don't I see big differences
[j8wtsj0] (score 4, diepte 1) Not sure why you're down voted, but 100% this. Not plantar fasciitis, but I had a woman once come in after getting her calcaneus trimmed due to an apparent growth. Still had a lot of pain in the area, surgery didn't really help. 

I screen lumbar spine and whaddyaknow, her pain reduces with lumbar extension. So she probably did in fact have some calcium deposit or whatever, but that wasn't driving her pain. Some type of radiculopathy was. 

It shouldn't take more than 30s to a minute to screen.
[j8xp60t] (score 4, diepte 1) 100%. Every patient I've had with plantar fasciitis that's been difficult to resolve through many rounds for injections, footwear changes, splints, orthotics, surgeries, etc have been able to get very quick relief by addressing the thoracolumbar region, usually into extension.
[j8v93rp] (score 3, diepte 0) Check subtalar, forefoot and calcaneal joint mobility
[j8wxpwy] (score 2, diepte 2) Yes it’s not just the contralateral hip involved in controlling the quality of heel strike. It’s also the ipsilateral trunk eccentrics (ql, obliques, lats). The fact that my comment above got downvotes and your question got many upvotes shows a lot of ignorance. Walking is not simply a lower body activity. Hard, uncontrolled heel strike is a contributor to plantar fasciitis and it’s one we have more power to change than someone’s weight.
[j8uvwke] (score 2, diepte 0) In my own experience, time was a big factor. One year like an idiot I wore flip flops when we were visiting Washington DC and developed plantar fasciitis. I did everything "right" to treat it and I have a strong proprioceptive sense as well. It still took about 4-5 months to be completely pain free. You may want to set expectations for the patient accordingly and let them know that a lot of therapy is ensuring they don't exacerbate the condition, but complete healing takes time.
[j8xp7xi] (score 2, diepte 2) Yup. Totally.
[j8vjcv5] (score 2, diepte 0) Others have already stated good suggestions so I won’t repeat that. If you or another PT in the practice do dry needling, try it. I have had great results with dry needling as an adjunct to exercises.
[j8vkyrc] (score 2, diepte 0) You definitely gotta prescribe insoles for the flat foot arch they‘ve been having their entire life🌚🌚👍🏼 *sarcasm off*
[j8vla4r] (score 2, diepte 0) Night splint 1-3 month use, low dye/anti pronation taping for short term relief, foot orthoses, shoe rotation during the week
[j8y6icu] (score 2, diepte 1) *I have had a lot*

*Of luck with doing cupping.*

*The hard plastic cups*

\- Davidwc523

---

^(I detect haikus. And sometimes, successfully.) ^[Learn&#32;more&#32;about&#32;me.](https://www.reddit.com/r/haikusbot/)

^(Opt out of replies: "haikusbot opt out" | Delete my comment: "haikusbot delete")
[j8ukvnm] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[jo0b6mc] (score 1, diepte 2) i realize this an older post but could you share your go to night splint? looking to pick some up for our clinic.
[jo0g677] (score 1, diepte 3) Typically I recommend them ask the referring physician who is typically a Poditrist since they are mroe specialized than I am. But the ones I have noticed to get the best results are something that looks like this: [https://www.braceability.com/products/plantar-fasciitis-soft-night-sock](https://www.braceability.com/products/plantar-fasciitis-soft-night-sock)

Something that pulls back on the toes. Most patients hate wearing them because it is weird to sleep in but it does work.
[jo2ihtx] (score 1, diepte 4) Thank you for the link!
[jo0b66c] (score 1, diepte 1) i realize this an older post but could you share your go to night splint? looking to pick some up for our clinic.
[joazfno] (score 1, diepte 2) Honestly just ones off Amazon, and I will usually order them for patients they are around $10 each I think
[j8wttgx] (score 1, diepte 1) Nice
[jjk5eqx] (score 1, diepte 2) I am not giving a prescription to a patient I have not evaluated
[j8v6276] (score 1, diepte 0) In a lot of cases, you can't just focus on interventions i.e. exercise, manual techniques because it's more complicated than just weakness if it truly is plantar fasciitis. For a lot of patients it is a rude thing to bring up, but them losing weight would help alleviate the pain over time. But with these type of conditions a lot if the time it is regression to the mean that helps the most.
[j8w5pfj] (score 1, diepte 0) Behavioral modification ie footwear selection and load management (any increase in climbing walking recently) for symptom control. Don’t be afraid to hammer PF strengthening. It’s not always a mobility deficit.
[j8wap2r] (score 1, diepte 0) Orthotics or low dye arch tape has always worked for me
[j8wo4ku] (score 1, diepte 0) I found some success with a tough patient with footwear discussion and education - Pt liked wearing tennis shoes from a higher end shoe store that just weren’t supportive enough. We transitioned to some good, supportive merrels and his pain cleared up fairly quickly. Active, healthy older (68) male who did trail walking, paved street walking with his wife, and habitat for humanity multiple days a week

Bottom line: footwear inspection (twist test for sole integrity) and movement screen with hip and intrinsic work - also stretching on incline board.
[j8x1e7p] (score 1, diepte 0) It’s funny I’ve had Achilles pain for years from running and recently my left knee started hurting medial side.  I started seeing pt and the best exercise has been calf raises but with focus on pushing through the big toe.  As someone who has dealt with Achilles pain, I’ve always had to do calf raises, but focusing on pushing through my big toe has made all the difference.  Also when I stand for extended periods of time making sure to distribute my weight evenly and through my big toe. Addicted to PT can’t wait to run again.
[j8xpotl] (score 1, diepte 0) From my understanding, bilateral plantar fasciitis is pretty uncommon. I was once cited that <15% of patients present with bil plantar fasciitis (I can’t remember the study to share, so if someone can help prove/disprove that please do). If that’s true, then most these patients are likely being misdiagnosed. I’d return to your differential diagnosis. Achilles issues, tight posterior chain, heel spurs, mid foot sprains, calcaneus fx (often missed of imaging), and screen the low back for a radiculopathy.
[j8ydww7] (score 1, diepte 0) Definitely thoracolumbar junction if you haven't been at that. 
And check the hip mobility if you haven't.
[j8zjjlj] (score 1, diepte 0) It’s bilateral. Look at the low back and hips
[j8uuzdb] (score 0, diepte 0) I am interested in this conversation on several fronts. I am a fairly recently graduated PTA, work primarily in Acute Care Rehab which means I spend the vast majority of my workday on my feet, I am also a runner (ultra distance, high mileage) and I have started having fits with this (Bilateral) since I started working all the time. I feel like I do all the things (although maybe not as consistently as I should) and it's a struggle. I also coach ultra distance runners and it's a not infrequent issue - although they can often get it to resolve easier than I can 😏 I haven't yet tried the night splints - mostly because I am not a great sleeper and I'm hesitant to add something that will possibly make that worse. Any feedback/ treatment tips appreciated
[j8uzmyt] (score 0, diepte 0) Throwing in a zebra….screen history for cat scratch/Bartonella or tick born disease
[j8y6h0d] (score 0, diepte 0) I have had a lot of luck with doing cupping. The hard plastic cups
[j8utyun] (score -3, diepte 0) Eval gait, esp core control in heel strike, single leg stance control generally, overall LE strength (if in question, balance between ant/post if not in question), ask "lifestyle" questions to make sure they aren't living their lives in the sensory deprivation chambers that are the original hokas, and are getting enough daily movement.

=== THREAD 1jmelv5 ===
SUBREDDIT: r/cna
DATUM: 2025-03-29  SCORE: 5  REACTIES: 36
TITEL: CNA Shoe Recs—Tried Hokas & ONs, Still Dying. Help!
POST (source_id=post):
My experience:
30's male. Not grossly overweight but a bit chunky(context for the rest of the story)I just finished my first week as a CNA and my feet *a c h e* !! I wear boots from my previous job in food service. They wouldn't hurt like they do now. My feet feel like they don't have enough space by the pinky toes. But the boots really irritate and inflame the tendons on the hind foot (lower shin/ front part of foot)

New shoe hunt:
I was just at Dick's sporting goods because I heard so many good things about Hoka shoes; and well.. the just didn't cut it. So much foam rigidity. It felt like a nice comfortable shoe but it wasn't a magical moment of relief. Like when I first tried some Eddie Bauer walking shoe a few years ago. Same for the ON shoes(although they do wrap around the ankle in a really nice way) I feel like the new balance fresh foam is a huge runner-up( unintended pun) but most model types had a heavy emphasis on fore-foot support, and just didn't do it. So I left empty handed. 

Wish list on a shoe:
-coushy heel foam
-roomy by the toe
Bonus if: waterproof, or non-slip (for obvious cna reasons)

Recommendations welcome and appreciated from all healthcare workers!

TLDR; First week as a CNA. feet are destroyed. Tried Hokas & ONs, no luck. Need shoes with cushy heel, roomy toe box, and ideally waterproof/non-slip. Help!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mkb7lbj] (score 5, diepte 0) Try brooks. Are you flat footed? You can also go to a specialty runner shoe store and they’ll help you find one that works with your gait and arch. I have brooks with inserts
[mkcu8lf] (score 5, diepte 0) I strongly suggest wearing compression socks. The difference in my feet wearing them vs when not is insane
[mkcgofa] (score 3, diepte 2) I really like brooks, Im not flat footws though. My feet havent been tired feeling after i switched to brooks
[mkbuoxs] (score 3, diepte 0) Brooks.
[mkbz8jc] (score 3, diepte 0) Honestly the BEST shoes I’ve ever worn for healthcare are my slip on vans!! I can throw down 22k steps in a 12hr shift in them and my feet feel fine!!
[mkdcejm] (score 3, diepte 0) When I worked MedSurg, the nurses overwhelmingly wore Asics, followed by Hoka. After reading your wants, I think Asics would have something that would work for you. Also wear a compression sock with whatever you find that works.
[mkdovj9] (score 3, diepte 0) Compression socks and get fitted at a running shoe store. 

I have New Balance and they are great.
[mkdjncv] (score 2, diepte 2) I LOVE my altras. Their footbed is wide and they have a zero drop. I used to get bad foot pain and back pain at work and I never have it at all any more. I also wear compression socks everyday. The altra hill is one I will die on lol
[mkb8r5x] (score 2, diepte 0) Altra Via Olympus 2. Best. Shoe. Ever. Not waterproof, but is everything else that you want! There is also Via Olympus 1, less plush.
[mkdeq6i] (score 2, diepte 1 OP) Thanks for the recommendation friend, I'll have to try them!
[mkbaj3j] (score 2, diepte 0) Custom insoles! I had to get them for my hokas and it made a world of difference
[mkdhxhs] (score 2, diepte 2) I went to a store that did a 3D scan of your feet and then matched you with some options they had and you just cut them to fit your foot and answered a few questions to pick the best ones took maybe 30min. It was called feet fleet and around $60-100 depending on what you chose
[mkbn61x] (score 2, diepte 0) Try Adidas.
[mke77kc] (score 2, diepte 2) I like the cloud foam!
[mkbsfoq] (score 2, diepte 0) I've got Skechers Arch Fit 2.0 and it's got a roomy toe box and helps with the arch support as well.  They have mens shoes... Definitely go and try them out, your heel/arch/squished toes sounds like what I dealt with.

Granted I'm on the hunt for new shoes too.

Also congratulations on your new career path!  Ask any questions you have, there are no stupid questions, promise.
[mkfcnpe] (score 2, diepte 2) Let me know if they work out and you're very welcome!

You got this
[mkbw08j] (score 2, diepte 0) That's may seem counterintuitive, but give the barefoot shoes a try! I always had trouble with shoes in my feet cuz I always hurt all the time, it took a bit before I got used to them, but once I did I can make a whole shift on a single pair of shoes without having to swap out and "confuse" my feet.
[mklocre] (score 2, diepte 1) not for giving showers. wearing my slip on vans overtime caused a sore to develop. not saying they're bad since i loved mine but don't wear them everyday. nothing worse than getting wet feet at 7am and having to work through the day!
[mkcqd7j] (score 2, diepte 0) I have same problem and been using Orthofeet. Can only be purchased online at orthofeet.com On my second pair and real happy with them. 
I want to try Clove one day...heard good things about them.
Good luck!
[mkcthxx] (score 2, diepte 0) I’ve been wearing Cloves for 3 years now and they’ve been a lifesaver for me. I have flat feet and am in my 40s, and while my feet are tired at the end of the day, they don’t hurt. I’m not sure how cushy you’re needing, but I feel like they support my feet pretty well. They’re also slip-resistant and waterproof! Hope you find something that works for you!
[mkdbmm8] (score 2, diepte 1 OP) I love the waterproof, slip resistant and squeak-resistant details they mention on their site. Which shoe model do you have?
[mkdglpy] (score 2, diepte 2) Currently, I’m wearing the Men’s Classic Pops model, tho have also worn Men’s Classic Core and feel as tho they are very similar in feel (enough that I suspect the naming distinction it is purely a difference of aesthetics).
[mkdc01i] (score 2, diepte 1 OP) I'll add this to my list! Thanks friend!
[mn2gbpq] (score 2, diepte 2) I always just get mine off of Amazon! I just use the ones that look like super long socks and so far that has been just fine for me!
[mkdbrnr] (score 2, diepte 0) Look into Altra shoes. They make a zero drop open toe box style running shoe. I use them the Torin for my job. 40 plus hours a week standing on cement floor. I use the Lone Peak for backpacking and trail running. Total life saver
[mkdctx4] (score 2, diepte 1 OP) I'll have to see what they have then. 🤔 Thanks friend!
[mkdf6m5] (score 2, diepte 0) Sketchers memory foam, or Nike airforce max.
[mke8cki] (score 2, diepte 0) Altra Lone Peak with some Dr. Scholl's  plantar fascitis inserts
[mkijbla] (score 2, diepte 0) I know this is a minority choice, but I’d recommend trying on Dansko XP. They don’t work for everyone, and I expected to hate them. But coupled with compression socks, I have zero pain at the end of a 12 hour shift. 
I’ve had foot issues all my life, and wish I had discovered them a long time ago.
[mklo1ew] (score 2, diepte 0) have been doing it 2.5 years and some days my feet are just exaughsted. i LOVE my work crocs. (the ones that are slip proof/have no holes) the straps are adjustable so it fits like a glove and my foot doesn't move around. they stay dry while giving showers. I actually had a sore develop between my 4th and 5th toe due to bad shoes. the crocs have changed my work life.
[ml4k2bf] (score 2, diepte 0) What worked for me: Zero drop shoes. Lots of shoes have a slightly elevated heel which ever so slightly changes my gait and makes me step heel-first without a lot of mindful effort to step otherwise.

Zero drop shoes can be comfy, have cushioning, have fat soles, they just need a level heel with the rest of the shoe to be zero drop.

I've walked and worked 8+ hours in zero-drop, minimalist shoes and they've done better for me than thick padded sketchers made for working that I was told by other CNAs help them. I have arched feet too. I recommend trying to zero drop shoes.

However if you've had non-zero drop shoes for years your feet might need a 2 week adjustment. It took me 3-9 days and it was painful the first three days. Smooth sailing ever since. My shoes cost me 27 bucks or so.
[mkb7pzz] (score 1, diepte 1 OP) Might be flat footed

![gif](giphy|WpaVhEcp3Qo2TjwyI1)
[mkddssy] (score 1, diepte 3 OP) 🤔 do you happen to know the model type?
[mkg7wss] (score 1, diepte 1) I buy brooks because I have super high arches! They got me through 8hr shifts as a barista during pregnancy and have been a dream during my CNA practicum.
[mkdgf89] (score 1, diepte 1 OP) 🤔 hmm. How long is the process for custom insoles and what did that roughly cost?
[mzqln80] (score 1, diepte 1) Did you have to size up on the hokas to fit your insoles?
[mzqmsmu] (score 1, diepte 2) No you just cut the insole to fit
[mkdeuny] (score 1, diepte 1 OP) Hey friend! Which model would you recommend I try first?
[mkdg73o] (score 1, diepte 1 OP) Thanks for the recommendations friend! I'll definitely try them later today 🤔

I appreciate your comment, and the helpfulness of this community 🫡
[mkdf8g9] (score 1, diepte 1 OP) You bring up an interesting point. I have been hearing a lot of people favoring bare-foot style shoes. Thanks friend!
[mkdfrhh] (score 1, diepte 1 OP) Thanks for the comment friend! Vans have been my casual wear shoe since I was 12 ahaha high tops, classics, slip ons. The older i get the less I favor them, especially if I know I'll be out for more than 6 hours. Do you wear insoles?
[mllab2e] (score 1, diepte 1) New CNA here! I'm going to try those too! Should I start with the OTC ones, or do I need a prescription for the higher-pressure ones?
[mkdckzw] (score 1, diepte 1 OP) I'll add them to my "shoes to try" list. that sounds promising 🤔 thanks friend!

=== THREAD 1wtjln4 ===
SUBREDDIT: r/Target
DATUM: 2026-09-29  SCORE: 56  REACTIES: 36
TITEL: My feet hurt 😩
POST (source_id=post):
I recently started fulfillment My feet are ACHING I wore comfortable slippers on my first. day and they literally sent me back home. They said I had to wear clothes hard shoes what cheap comfortable shoes do you guys recommend? ..(Also 20k steps today I’m actually so impressed 😭🤍

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pcuw5df] (score 17, diepte 0) Don't cheap out on your shoes or you will regret it immensely
[pcuqlcg] (score 16, diepte 0) get some Hoka running shoes. I use the Bondi 9s, i have a few pairs that I alternate and my foot pains have really cleared up. Consider doing a foot bath after work and/or massaging your calves (possibly with your massage gun)

While 7 miles is nothing to sneeze at, I usually push over 9 on a day where I spend it mostly picking, so managing the pain is going to be essential going forward.
[pcut3av] (score 12, diepte 0) Any decent hiking shoe worked for me, that's a light day for a busy 8 hour shift.
[pcut4st] (score 8, diepte 0) On days I do guest service/drive up, I usually hit 20k+ steps

When I do check lane/cashier it’s only around 5-6k  


https://preview.redd.it/z6qraauqiish1.jpeg?width=1179&format=pjpg&auto=webp&s=9031b588dfc80bb53bea7893892852e3d27725a1
[pcvr23q] (score 6, diepte 1) Hoka Bondis and compression socks have saved me at this job.
[pcv8qb1] (score 5, diepte 0) Cart attendant at a 2 story store is soo shit makes you appreciate good shoes

https://preview.redd.it/1fleku7ytish1.jpeg?width=1168&format=pjpg&auto=webp&s=d232213b19fa832abf92fd3ca589810f9c3e106e
[pcwklse] (score 3, diepte 1) Same hokas I have! Worth the money!
[pd1kac2] (score 2, diepte 1) i have never felt so seen
[pcuzjle] (score 2, diepte 0) If you work for fulfillment pick, you can easily rack up 10 to 12 miles a day. I know, as I did, and got planier fascitis... Nevermind the fact that I have a bad ankle that I fractured on the job... Lol .. like they care... Sorry, we have to send you up... Nice
[pcwfiq2] (score 2, diepte 0) Hey I started last month and I’m also average 20k+ steps! Lol you can see on the days I don’t work I literally just don’t move 😭 my feet hurt like crazy the first week so I invested in Hoka Bondi 9. They are MAGIC. I highly recommend you getting those, spend big on shoes because they will save your feet… else you won’t be able to make it through your shift!! You’ll know what I mean once you try those shoes on, they are very cushioned and make the pain either go away or so much less significant.   


https://preview.redd.it/iuhmzq1utjsh1.jpeg?width=1179&format=pjpg&auto=webp&s=ee558a45f0a566ebcbd5b07267522a578fb406a4
[pd0njvq] (score 2, diepte 2) Its the samsung health app!
[pcuro6k] (score 1, diepte 1) I’ve heard hoka is really good, my mom uses them for her other job she doesn’t work at Target tho I do.
[pdkdt7r] (score 1, diepte 1) damn 6.75 miles is no joke, i would be limping after that
[pcutag6] (score 1, diepte 0) I’ve been using new balance shoes and they work well for me as long as long as I switch out the insoles. The ones they come with are not very supportive, but they come in x-wide and are cheap and comfortable.
[pcuuxgy] (score 1, diepte 0) It may seem counterintuitive at first, but a shoe like the Nike blazers worked really well for me when I was at target. Normal running shoes didn't work as well.
[pcuv5bn] (score 1, diepte 0) Get some nicer shoes and insoles. I do these numbers essentially every day and my feet feel fine when I get home
[pcuvpqt] (score 1, diepte 1) Oh and to actually answer your question lol I wear Nike walking shoes and CloudSole insoles
[pcv3t0u] (score 1, diepte 0) That is how how it is for me during a 10 hour shift of doing Fulfillment when not scheduled Fulfillment.
[pcv8cw0] (score 1, diepte 0) Look up Joe's new balance outlet online. I recommend either 990v6, 993, or 2002r
[pd0mb1i] (score 1, diepte 1) i like how yours is a heart
[pcvgb1r] (score 1, diepte 0) That distance feels low compared to the step count. At 20k steps I'm at about 10 miles. Are you very tall or is this from a smart watch?
[pcvl9mm] (score 1, diepte 0) i was just checking my steps too  
and i’m averaging 18k on my work days 😭
[pcvo80r] (score 1, diepte 0) Up and about at midnight?
[pcwf3fl] (score 1, diepte 0) I use flex shoes and they’re amazing
[pcwnn2q] (score 1, diepte 0) I highly recommend New Balances. Also keep three shoes in rotation so you won't burn your shoes out quickly. I thought sole inserts were a joke, but I highly recommend that you get soles that can give you all-day comfort and support. Also check your soles occasionally. I had to call out sometimes because of blisters, but it's just me neglecting my soles.  
  
My OPU Steppers\* :  
NB Fresh Foam X Kaiha  
NB Fresh Foam X Garoe V2  
NB 460 V4  

\*All insoles using "245-06-0791"
[pcxgdug] (score 1, diepte 0) now push carts and walk about 13 miles a day
[pcxj3eu] (score 1, diepte 0) That’s all? That’s an easy day here
[pcxpnat] (score 1, diepte 0) Please get yourself a pair of hokas or brooks trust me
[pcy5g5f] (score 1, diepte 0) OH youre short short. 😅 im 5'10 and hit about 8 miles at 14-15k steps. Respectfully of course, OP.
[pczd9zb] (score 1, diepte 0) That’s what I do daily lol
[pczn212] (score 1, diepte 0) I fell it also

https://preview.redd.it/wcev0pxxhnsh1.jpeg?width=1440&format=pjpg&auto=webp&s=5672963c6821b74eef293822768bb59543fac318
[pd0437k] (score 1, diepte 1) Ooooh!!! What app/tracker do you use?
[pd01ygd] (score 1, diepte 0) Why are we coming to work in open toed slippers?
[pd03aai] (score 1, diepte 0) Holds were awful for me (FFT). Although just recently I realized compression socks might help so I’ll be trying those later this week. ASICS are best for me. But whatever you do don’t use just cheap shoes. You get what you pay for and on straight concrete like these target floors you need cushion.
[pd50a6g] (score 1, diepte 0) https://preview.redd.it/7chnbsjzxrsh1.jpeg?width=1179&format=pjpg&auto=webp&s=0b56568a9060ce548c27ad6175ce686e7236af00

  
guest service tingz
[pd56z1y] (score 1, diepte 0) The non slip shoes you can buy at Walmart are usually really good and last for a really long time. I know they are really good for standing but do not know for walking. I don’t work for target this was just randomly on my feed and I had a thought.
[pdwels6] (score 1, diepte 0) I started 2 months ago and it’s rough but good for me. Had to buy some pricey new balances and insoles. Wasn’t used to getting 20k a day but I’ve gone from 193lbs to 178 in two months (got a bit fat when out of work for six months when my last job closed down)
[pcw8cdb] (score 0, diepte 0) Seriously!! I'm inbound and thats and easy day for me😭 I wear Asics or Huka with WalkHero insoles and they save me!!
[pcur29h] (score -5, diepte 0) There are people who would enjoy your feet after 20k steps

=== THREAD 1kged9t ===
SUBREDDIT: r/starbucks
DATUM: 2025-05-06  SCORE: 10  REACTIES: 36
TITEL: i’m DESPERATE for shoe recs
POST (source_id=post):
so even before the new dress code came out, my shoes weren’t really allowed lol they’re the sketchers work relaxed fit: max cushioning elite sr and i swear they were so comfortable off the rip. i’ve had them for two years and absolutely wore them out…. and got away with them not being in dress code. 
now that we are cracking down on it, i’ve tried buying new ones. one pair, i couldn’t even get through a whole day with them. they hurt so bad. i got another pair and i tried convincing myself i just need to break them in but they hurt so so bad, i have pain shooting up to my knee after an 8 hour shift. i really need help finding some nice, affordable, comfortable shoes that fit out new dress code ): 
i’m not worried about price. more so worried about COMFORT. i need to be able to stand and run around without pain. 
i have tried the work crocs in the past and i wasn’t sold on them /: i didn’t find them very comfortable but i might’ve got the wrong size.. anyway, please let me know your tried and true!! i’ve heard about vessi but i’m not sure if they actually count as waterproof since they are still like mesh? thank you (:

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mqy29ke] (score 24, diepte 0) i love the crocs non slip bistro clogs! comfy and super easy to clean & can be quickly wiped down with a sani wipe if needed
[mqy4cq9] (score 13, diepte 0) non slip 1460 docs ☝🏻will be a bit painful while you break them in but once youre past that..... comfiest work shoes ever tbh
[mqy21xq] (score 8, diepte 0) brooks ghost max, i have genetic foot issues among others w my arch, not to mention i wear a women’s 11 1/2 with really wide feet so i understand the struggle. brooks shoes in general are the BEST, a bit on the pricey end but for me it’s absolutely worth it. the adrenalines also arnt bad but not as good as the ghosts. there different models for the ghosts but the maxs are my favorite. i usually replace them every 6 months
[mqy95s5] (score 8, diepte 0) I swear by the Hoka Bondi SR's they are all leather and non slip and the most comfortable work shoes I've ever had. They come in black or white. I love them. They are a little pricier ($200 🇨🇦) but worth it
[mqyly58] (score 5, diepte 0) A bit on the pricey side, but the brand Mise has shoes specifically designed for a back of house kitchen environment- non slip, durable waterproof material, the inner soles are interchangeable so you can wash them, and the wide footbed keeps toes from getting squashed! The exterior of the shoe wipes off perfectly with a sani wipe I’ve found, and as a person who usually limps home after work from extreme foot pain, these have never once caused me discomfort or pain! Highly recommend!
[mqy2ld9] (score 4, diepte 1) Second, I got the lite rides with the proper heel, absolutely love them
[mqy4ctp] (score 3, diepte 1) Don’t the Ghosts have mesh?  It was my understanding mesh isn’t allowed.  Could just be an store/dist thing though.
[mqy3pa5] (score 3, diepte 0) I really love my Merrell Jungle Moc 2 Pros :) they’re leather clogs, have really amazing high arch support and cushion, and are slip resistant! I like that they don’t look too much like a work shoe, and they’re super comfortable working a full 8 hour shift. I’ve tried many shoes working as a barista for the past 6 years and I can confidently say that these shoes are a game changer!
[mqzdkws] (score 3, diepte 1) i second this, i wore these for the entire three years i worked there and they were amazing! i also suggest adding insoles as well!
[mqy7fu2] (score 3, diepte 0) If you’re not worried about price and want maximum comfort and support. 
HOKA Bondi SR 

My dogs are happy. 😂
[mqyf1w8] (score 3, diepte 0) Just wanna add my 2 cents. Walmart TredSafe women's nonslip shoes called piper. I've worn them for starbucks for 3 years. Only slipped 1 time ☝️ plus they're pretty affordable
[mqykye3] (score 3, diepte 0) If you want comfort, Hokas are the move! They make ONE water and slip resistant shoe. And I will tell you it is the UGLIEST shoe ever. But my god it’s the comfiest to exist! Expensive, but worth it.
[mqy8x14] (score 2, diepte 0) If you look on the website shoes for crews they have some options and you can look at the shoes and just purchase on Amazon. I ordered fila women’s memory workshift slip resistant shoe.
[mqyf6ui] (score 2, diepte 0) Whatever shoe you get, I’d recommend getting a work insert (should be available at your nearest Walmart if you have those) and changing it out semi regularly once it gets flat, they’re a life saver
[mr07l6g] (score 2, diepte 1) I’ll throw another vote for Mise, v comfy and quite durable!
[mqyqxzk] (score 2, diepte 0) I bought the slip resistant skechers shoes through Perks at Work and not only are they comfortable, but they're 30% off with the partner discount!
[mqyvws4] (score 2, diepte 0) Barefoot/wide toe shoes from Amazon!
[mqz86zd] (score 1, diepte 2) tech yes, it’s more for safety like if you split hot liquid on your shoes you wouldn’t get burned, i never had that issue. you can also buy reinforcements that go under the mesh. as far as it act being in-forced? never had an issue, they’re usually more concerned with the color
[mqycbj5] (score 1, diepte 0) I just get the work shoes from Walmart. I got a combat style because it was on rollback. They’re pretty nice in my opinion
[mqygt5t] (score 1, diepte 0) Since price isn’t an issue, I would recommend Keen’s PTC Oxfords. They’re nonslip, water resistant, and last long. You’ll just have to replace the insoles when they start to wear down. Which is nice because if you need specific insoles (which may be a possibility because you mentioned the pain shouting up your knee) then it’s easy to swap them.
[mqyhdig] (score 1, diepte 0) Go to sketchers they have the work shoe
[mr8vycd] (score 1, diepte 1 OP) i’m so interested by these!! is there a certain style you prefer?
[mra6z4o] (score 1, diepte 2) I have the “all day” style in white, and I love them! They maybe aren’t the cutest shoe but they’re kinda cool I think! I really like them because of their durability, and I like that with that style you can take out the inner sole to wash it or replace it! I’ve had my eye on their Chelsea boots for winter and might get a pair of those at some point! And I will say the amount of cold brew and syrup and who even knows what else I’ve spilled on them is insane and with a quick scrub they look nearly new again!
[mra7lua] (score 1, diepte 2) The biggest thing for me ultimately though is how I feel after a shift, and I was shocked at how little my feet and knees hurt at the end of the day! It’s been a long ongoing struggle in by SBUX career to find good shoes that don’t fall apart and have actual support, and these hit the mark on both!
[mqyo6n7] (score 1, diepte 0) I started wearing some sketchers work shoes last week because everyone recommends them. My shoes have already come untied 4 times 😂 I also don’t find them super comfy. I mainly wear boots that I love so much I have two pairs in case one breaks. They’re from Chaco. I don’t remember the exact name sadly. But they meet the requirements on water resistance, cover all of the foot and ankle, do not have any heel, and have pretty good traction because they’re made for hiking. Plus chacos last forever.
[mqytuqm] (score 1, diepte 0) i just get nonslip shoes from burlington/marshalls/tjmaxx with memory foam theyre pretty affordable
[mqywj6y] (score 1, diepte 0) I love my keen utility restaurant shoes, they have a nice wide fit for my toes
[mqz3gtp] (score 1, diepte 0) Okay definitely on the pricey side but Clove are amazing. Bought my pair for 145$ and they are made for nurses who work 12 hour shifts. Work amazing. Haven’t had pain after the switch.
[mqz3msa] (score 1, diepte 1) Also no shoelaces. Just a tightening twist tie. Which I love not having to stop to retie during peak.
[mqz434u] (score 1, diepte 0) I got the crocs work tennis shoe! As someone who was able to wear crocs (the normal ones) at my old job, these work shoes are nonslip, waterproof, and sooooo comfy!
[mqz7jhh] (score 1, diepte 0) As someone who also wore those same sketchers down… I wear New Balance 623 v3. I’ve had them for only like 4 months now but they’re absolutely lovely! And I think around $50-60!
[mqzlgz4] (score 1, diepte 0) Honestly I love my blundstone Chelsea boot at work. They’re leather, and they’re the most comfortable boots right out of the box. I’ve had mine for 4 years and replace the insole every 6ish months but use them both in and out of work, just wipe off the coffee when I’m done.
[mqzq4yp] (score 1, diepte 0) crocs on the clock literide slip on clogs are dress code approved (with strap NOT approved) they’re really comfortable , durable , & easy to clean 10/10 recommended !!!!
[mqzz5p4] (score 1, diepte 0) MOZO from shoes for crews- I work 40 hrs/wk and they last a year or more and I find them very comfortable without having to break them in
[mr07zum] (score 1, diepte 0) i wore the pembrooke shoes from shoesfoecrews with the high tops and paired it with some insoles and they lasted me a pretty long time. i got the leather ones and the nonslip was good too, made me a lot faster on bar.
[mr0d0xg] (score 1, diepte 0) did you buy the work crocs with the support in them? i got mine like that, and as someone who’s been all over the board with shoes (converse, vans, docs, sketchers, walmart), they are hands down the comfiest pair of shoes ive had for work EVER. my feet/legs dont hurt, and neither does my back.
[mr37g2i] (score 1, diepte 0) I have a pair of Vans slip ons that are not canvas. They’re very comfortable, they were on sale at Kohl’s. They’re like a faux leather.

Google this style if you can’t find your size on sale at Kohl’s. I love them.

https://www.kohls.com/product/prd-3033461/product.jsp
[mr3hbha] (score 1, diepte 0) pls get the work crocs (without the strap) they are a game changer and make work so much easier. plus, you barely slip in them so if your store is high volume or there’s a pond on the floor, you’ll barely feel it.
[mr5kbrc] (score 1, diepte 0) Redwing iron rangers. Mine are going on 15 years strong. Expensive up front, but you never need to buy another pair of work shoes.
[mqyb886] (score 0, diepte 0) easy, quit

=== THREAD 150i3jg ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-07-15  SCORE: 53  REACTIES: 36
TITEL: I highly recommend using medical tape on your feet.
POST (source_id=post):
I started taping parts of my feet after watching some YouTube videos and I must say I feel a complete difference. I am able to get through my shift with more comfort. I have less friction on my pinky toe rubbing against the shoe as well. I also double sock. One ankle sock and a crew sock over it. My feet are literally thanking me. Try it!! I am a waterspider so I am consistently on the move.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[js3ijxb] (score 18, diepte 0) All of this. 

The double sock works wonders for preventing blisters! My days of doing long distance trail running in minimalist footwear and learning how to help my feet be healthy have been a huge help at Amazon. 

Everyone is always pushing insoles, but sometimes it’s more about protection in the right spots to assist your feet in maintaining their most natural gait in a painless way that means the rest of your body hurts less too.
[js3sjxl] (score 8, diepte 1 OP) Nope, shoe size is perfect. I have two pairs. One the correct size and the other a half size up. It’s literally from walking/moving for hours.
[js3riai] (score 7, diepte 0) I would solve what is causing the issue first. Most likely too small of a shoe.
[js4peac] (score 5, diepte 0) I didn’t even think to do this. I think I’m going to go pick up some medical tape tomorrow for sure. I’m gonna need it with these 12 hr shifts coming up. Still remember how bad my feet felt during Peak lol
[js58mdc] (score 5, diepte 0) Bro my all my toes are that white color when you stay in the water too long but from friction I was cursing my life this morning, will be buying some tape tonight.
[js401w4] (score 4, diepte 0) I’m a picker and I gotta say my feet are usually killer by half time and then my shift just drags on and on after lunch so I think I’ll try this and see how it goes
[js53c4u] (score 4, diepte 1) Epson salt, warm water soaks help after long shifts. 15-30 minute soaks. Dry off completely. Helped me survive PEAK.
[js3whb3] (score 3, diepte 1 OP) Yes the double socks do help!! I was doing that at first. Now I feel like I’m gliding when I walk with the tape and the socks lol I get the thick comfy ankle ones and the crew are kinda regular. I don’t want my feet to sweat too much so I keep that one kinda thin. 

The insoles were killling my feet!! I was like oh hell nah!! Lol they only work when I’m wearing high heels 👠 lol
[js4wgqe] (score 3, diepte 4) Yes... weak attempt at humour
[js4x9gl] (score 3, diepte 5 OP) Lmao hey on this app sometimes you never know but yea I did laugh lol
[js3w6hn] (score 3, diepte 1 OP) I go from the side of my big toe, around my heel, then to my pinky toe. Then one strip from my heel to the middle of my foot. Then to secure it I put a strip across my heel just below my ankle. 

My boyfriend tapes his differently. It honestly depends on where your feeling the most discomfort in your feet. Look up taping for plantar fasciitis on YouTube.
[js7iuy1] (score 3, diepte 1) There are different reasons for foot pain. Yours was due to lack of arch and insole support. If the pain is due to rubbing against the metal in the safety shoes the tape may make a huge difference
[js41ygl] (score 3, diepte 0) Timberland socks are SO worth the extra couple $
[js4vfy0] (score 3, diepte 0) So blisters are why my feet hurt in specific spots my big toe
[js53lia] (score 3, diepte 0) Yes!!! I tape every day! My pinky toes roll under my other toes and I end up literally stepping on them 8hrs a day. Taping them has been an absolute life saver. I have the cheap $8-$9 athletic tape on subscription, lol.
[js7ie6h] (score 3, diepte 1) Then you should try 100 % cotton socks and foot powder. The white is because you have sweat accumulate during your shift and that will cause a plethora of problems. The cotton will allow your feet to breath. Polyester and nylon are awful material for socks and moisture wicking. The moisture could make you form blisters, callouses and blisters
[js5c56f] (score 3, diepte 0) I think you are right.  I have the same problem but never try it.  Next time, I will try it out.
[js5gaqn] (score 3, diepte 0) I used Leukotape when I had new shoes that I had to break in when I was new there. Combined with bandaids and neosporin for blisters when they pop or get sensitive.
[js7j974] (score 3, diepte 0) Thank you so much for the info! I've been collecting tips for making these mf safety shoes more comfortable. My feet ache so bad sometimes the first thing I do when I get in my car is slide them hoes off and breathe a sigh of relief
[js3zyrx] (score 2, diepte 0) I have PF and the taping does not work at all for me. I had it done as a diagnostic from my podiatrists office. He told me to wear it for 24 hours and share the results on my next appointment.

I experienced considerable pain between my arch and heel from the taping. At one point, I was limping in the middle of my shift. When I took the tape off after 24 hours, I ended up getting pain in my calf muscles and heel and could barely walk.

I basically ended up with achilles tendonitis because my heel was not supported enough by my shoes or the tape. I needed to get insoles so that my heel and arch were properly supported, and so that my pronation/supination were adjusted accordingly.

I'm not saying that taping doesn't work, but it's important that it's done correctly, and that you understand the reasons why taping works and why it might not work for some.
[js40we7] (score 2, diepte 2) Yeah, I do too. On the bright side though, Amazon's paying for my insoles so I've got that going for me. :)

Hope Prime week hasn't been too rough for you.
[js8oczp] (score 2, diepte 2) Mhm. I didn't want to come across as negative, just wanted to share the other side of why it may or may not work. It's great for those who it works for, but at the end of the day, it's a process for everyone.
[js4z81y] (score 2, diepte 1 OP) Let me know 😊
[js7s16q] (score 2, diepte 2 OP) Going to give this a try after work tomorrow
[js4t22k] (score 2, diepte 1 OP) Try the athletic sports tape. It will last longer
[js54ey3] (score 2, diepte 1 OP) Get the one that’s like $15 I promise it’s a lil difference. But yesss life saver!! Lol
[js5btnv] (score 2, diepte 0) This is great until your feet swell so bad that they swell around the tape and cause even more pain. I can't tape/wrap my wrists, either, because even loosely wrapped for minor support will trigger my hands to swell to the point that I can't bend my fingers.
[js7rsgo] (score 2, diepte 1 OP) Yes yes I know the feeling!! If you remember lmk how it works for you
[js7sc91] (score 2, diepte 2) Yes ma'am. I will
[js38w6a] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[js4tc19] (score 1, diepte 3 OP) I’m a woman
[js3v9eq] (score 1, diepte 0) Just the feet or do you go ankles down
[js40j71] (score 1, diepte 1 OP) Yea I totally understand. I wish it did work for you because we all know having feet pain is miserable at times!! I’m flat footed myself so when I’m wearing heels I feel it more.
[jta0xat] (score 1, diepte 2) Yoooo I have to thank you a lot. My timberland safety shoes had worn out at the heels and the torn material was rubbing blisters on my heels. It was torture. I'm waiting for some replacement shoes now. But I triple layer taped my heels and  was pain free ! I'm gonna also do the tape over the side of my big toe and pinky toe next. Those 3 areas seem to get the most punishment. I can't stand my feet feeling beat up and this method is most helpful than any socks or insoles I've tried. 🙏
[jthd6rf] (score 1, diepte 3 OP) Yay!! I hope it helped some. Just make sure the tape is comfortable and don’t over due it lol
[js4dxez] (score 0, diepte 2) Dude says what!!!

=== THREAD 16wt3h9 ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-10-01  SCORE: 23  REACTIES: 36
TITEL: My feet are killing me :,)
POST (source_id=post):
Any suggestions for insoles or other comp toe shoes that are good for flat feet and just standing in one place primarily for hours.  Any help would be appreciated!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k2yw9k1] (score 13, diepte 0) I use biofreeze foot cream before I go into work. Put a good amount on the bottom of my feet. Icyhot, Blue-Emu, Lidocaine works great too. Also carry it around my backpack for my lower back just in case. 

Also, I recently tried SOFCOMFORT Memory Work Insoles Women's 5-11 from Walmart. I have used them for a week it's been amazing so far.

I have timberland composite boots from Zappos that are decent but my favorite pair of shoes are the Keen Utility Women's Vista Energy Low Height Sneakers. Reason is because they do feel light on my feet. Comparing to others I have purchased from Zappos. 

I have been in Amazon for 4 years and these are the best tips I got. I hope it helps!
[k2z6vj4] (score 12, diepte 0) Take your shoes off at lunch, in your car tho. Makes a giant difference.  It's would feel even better if you had a 2nd pair of shoes to swap out at lunch. That and making sure you get good socks, without a seam sitting on your toes. 

Epsom salt soaks daily and anti blister balm. I use body glide. Haven't had a blister since. Keep up on scraping any access buildup on the bottom of your feet. After you soak hit them with a callus removing foot brush.

Swap out your insoles monthly.
[k2zlu7c] (score 8, diepte 0) Buy a really nice massage gun and use the flat head attachment. Do 3-5 minutes on each foot. Works wonders. A cold soak of the feet for 15 mins also is good.
[k2yx1ac] (score 7, diepte 0) Soak your feet in Epsom salt every night.  It helps tremendously!
[k2yxoh4] (score 5, diepte 1 OP) Oh yes this!!! Thank you, I'm glad I actually have some Epsom salt on hand actually.
[k2z90e4] (score 5, diepte 0) If yu wear same shoes all the time that happens … rotate the shoes … sketchers are really comfy … get two pair of comfy shoes and rotate them mid shift or every shift … may or may not work …but just my opinion
[k2yva08] (score 4, diepte 1 OP) thankfully we have the ergo mats, I just really start to feel it in the middle and near the end of my shift. the mats help but only so much.
[k2yvkqr] (score 4, diepte 0) felt the same especially during my first week which was expected but recently i found that doubling my socks helped reduce the friction. just sharing what worked for me. your feet will get calluses and corns as time passes and it’ll get used to it
[k2yz8i7] (score 4, diepte 2) Superfeet insoles
[k2yw4wb] (score 3, diepte 1 OP) yeah i'm on my second week right now, it's something i'll have to get used to ofc. it's just hell at the moment during my shifts but i normally feel completely fine when i'm moving around after being stationary for so long.
[k2yxfxm] (score 3, diepte 2) it took me about 3 weeks to get used to it but you’ll get there! just gotta keep pushin thru
[k2yxjtb] (score 3, diepte 1 OP) Thank you so much! I'll take a look at everything you suggested :) I think my shoes are a little too heavy so the Keen sneakers look promising.
[k2zkxje] (score 3, diepte 0) New balance shoes with insoles in them should help.
[k2zrecp] (score 3, diepte 0) Thorogood comfort 125 insoles
[k2zvoon] (score 3, diepte 0) I recommend z - liners. My feet use to hurt when I started I bought z liners and my feet don’t hurt anymore even after a straight 4 days 10 hours
[k3063qs] (score 3, diepte 0) Get insoles or better insoles if your feet are still hurting. My feet were hurting until I got good insoles.  The more expensive, the better.
[k30qd3t] (score 3, diepte 0) I just bought the Dr Schools massaging gel work insoles from Walmart for like $17 and they make a night and day difference. They don’t really feel like they give you any more support or comfort but I do notice by the end of the day my feet and knees hurt far less, and by the time I’m going to sleep they actually feel like they’ve recovered instead of just still hurting.
[k3178uy] (score 3, diepte 0) Timberland Pro radius composite safety toe. I tried a decent amount of Zappos shoes and these were the best. I did try the keen utility and while they were good at first the toe spring ended up being a big problem. My toes were being pushed upwards and my feet were quite sore. Not sure if they were a bad pair. A big plus with the Timberlands is they come with decent insoles on top of being a good shoe right out of the box.
[k2yuhf6] (score 2, diepte 0) If you're standing on concrete and no rubber mat, no insoles or shoes will take the foot pain away
[k2yy1y2] (score 2, diepte 2) Yeah, some shoes do feel heavier than others. My first composite shoes were Reeboks from the Zappos website and I felt like I was dragging my feet. Thick socks help too! Best of luck 🤞🏽
[k2z69c4] (score 2, diepte 0) Try Skechers shoes.  They have puffy padding inside that can really help support the arches.  Also, zap the inside of your socks with a cooling foot powder before putting them on.  The Epsom salts others mention can greatly reduce pain and inflammation because of the magnesium content.  You can take magnesium supplements as well to alleviate foot pain (just start slowly as they can give you the poops).
[k30hi0z] (score 2, diepte 1) I get double wide so the composite toe doesn't rub or crush my feet.  I also get all foam insoles, no hard plastic or gel circles.
[k3025vt] (score 2, diepte 0) For inserts try some super feet. For shoes maybe try a little wider one.
[k318ab8] (score 2, diepte 1) Another good tip is to wear thicker socks. And having another insole on hand is always good so you can switch them out when the other wears out.
[k31tn27] (score 2, diepte 0) Pain is the only thing that reminds me I still have legs... and a butt, but the second one hurts once every payday.
[k323jbj] (score 2, diepte 0) If you want to spend $150 you can get the Carolina boots they're very comfortable
[k3282as] (score 2, diepte 0) How long have you been at amazon? My first week was terrible, got those cheap "do the best" safety shoes, first day wearing them was amazing then next few days there was minor foot pain but not unbearable. After 2 weeks I have no foot pain at all. I'm size 11.5, I wear size 12 in the shoes I bought, I have wide feet too.
[k32lwh6] (score 2, diepte 0) Personally, I really like Merrill work fullbench cf (composite toe) for standing. It's got enough give in the whole shift to feel comfortable the whole shift 
I personally don't like the insoles with the ridged edges but I use a thick cushioned insole from Walmart
[k3a02tc] (score 2, diepte 0) I have these good insoles and i have achy feet. Since using them, my feet have not hurt once!! Theyre called provonic with copper.
[k2ys5j0] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[k2zlvhm] (score 1, diepte 2) There is a company called OrthoFeet. They make the most comfortable shoes I have ever worn. They come with the orthotics and they make safety shoes. They’re not cheap but they are durable and comfortable. You should check them out.
[k34pimt] (score 1, diepte 1) It worked for me
[k2zuchx] (score 1, diepte 0) how strict is management on wearing the zappos shoe?
[k30ho4w] (score 1, diepte 1) A store for just work boots is good too
[k33hfi6] (score 1, diepte 0 OP) Thank you guys so much for the suggestions! Hopefully these help some other people out as well :)
[k34fub4] (score 1, diepte 0) Foot massager machine, I use it at lunch time in my car

