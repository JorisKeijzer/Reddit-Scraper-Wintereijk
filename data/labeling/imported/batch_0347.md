# Label-batch batch_0347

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
Schrijf het resultaat naar `batch_0347.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: rgb301, 1xfydql, 1o7vyls, dppyfk).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD rgb301 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2021-12-14  SCORE: 14  REACTIES: 36
TITEL: Heat intolerance in feet drive me insane
POST (source_id=post):
Disclaimer: obviously not asking for medical advice, but hoping to get some perspective from fellow runners.

I have been running somewhat serious for about three years now. About 18 months ago I started having trouble sleeping due to hot / tingling feet. Doc thought it might be athlete's foot and gave some treatment. I cooled my feat before sleeping and after the summer had passed my problems slowly went away. This was despite increasing mileage significantly over this period (from 30 to 50-60).

In the beginning of this year the symptoms returned, but this time they where a lot worse. I had the same trouble at night, but also got issues with heat intolerance in the daytime. Can't wear shoes for more than a few hours, the situation also aggravated when I was in a hotter climate. Running, something I really loved doing, has become unbearable after 10-15 minutes due to my feet getting extremely hot and irritated, even now that the temperature is lower (0-10 Celcius). My quality of life has seriously declined.

I have consulted every specialist I can think off (general practitioner, orthopedist / dermatologist / neurologist). Athlete's foot is ruled out, as well as vitamin deficiencies and diabetes. The symptoms are always symmetric so although diabetes is ruled out, neuropathy is definitely not.

The thing I am really struggling with: should I continue running at all? What are the chances that stubbornly continuing will worsen the situation? Is there any other possible causes for my symptoms that I am missing? I am really desperate, so any direction is appreciated.

&#x200B;

**edit**: After a long search I stumbled upon the condition erythromelalgia, the symptoms seemed to really allign with what I am experiencing. This lead me to [Bob's protocol](https://www.youtube.com/watch?v=8hZDwCHRiYQ) which I have followed and really helped aleviating my symptoms. I am not there yet, but managed to go from a 3 to a 7 on a daily basis.

Leaving this here in the hope that it might benefit people finding this thread via search engines etc.

Edit2: someone wit 94 is his name sent me a dm on the topic and i accidentally marketing it spam and thereby deleting it. Resend for Antwerpen plz

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hojk7yp] (score 15, diepte 0) Hm. I had these exact symptoms and ended up in for nerve and blood testing. For me, it actually was a B12 deficiency - my B12 levels were “borderline” but literally as soon as I started regularly taking B12, it immediately got better. Doctor said that B12-deficient peripheral neuropathy is likely what i had, but luckily it mostly went away. 

I know you said you’ve ruled out vitamin deficiencies, but it does sound like peripheral neuropathy, which obviously has multiple causes. Have you had blood/nerve testing? The first doctor I saw didn’t think to test my B12 levels (or if she did, she didn’t flag it) but the second one flagged it immediately.

Edit: lol, I meant B12, not B14. B14 is a term we use at work and I guess it was stuck in my head.
[hoj3lpc] (score 8, diepte 0) That sounds bizarre! Are there any other symptoms that suggest that your feet are hot (eg excessive sweating)? I ask because it may be different discomfort that is perceived as heat. It could be circulation. Have you tried elevating your legs up the wall? After harder workouts and longer runs I get a vague throbbing in my legs like growing pains. 

If it is, indeed, overheating feet syndrome, then I recommend Luna Sandals. But I cannot imagine that that is it. My logic refuses to bend.
[homhr1e] (score 7, diepte 1 OP) You say B14, but all my google searches than lead me to B12 deficiency. This comes with a lot of symptoms I recognize, so definitely worth looking into. 

One thing that occurred to me is that I was blood tested recently and no B12 deficiencies showed up. I have been taking vitamins for 6 weeks now. So maybe my levels where low the year before and have risen due to my vitamin intake recently. I will start taking supplements, hopefully it helps, since most of the other causes look grim and incurable.
[homq8i5] (score 5, diepte 2) I'd also consider increasing animal food intake. I think supplemental B12 doesn't always get absorbed properly.
[homsyvf] (score 5, diepte 2) lol, I definitely meant B12. We have something at my work called a B14 and I guess the term was stuck in my head! My bad - I’ve fixed it. 

Obviously it might not be that, but the symptoms do sound like peripheral neuropathy more broadly.
[hoj0879] (score 3, diepte 0) Weird! What changes have you tried making? Different socks/shoes? Using powder like Goldbond? I have generally sweaty feet so thin wool socks and Goldbond help on hot days, but I haven’t experienced anything like you’re dealing with
[hokf9er] (score 3, diepte 2) This is a non medical response, but I wanted to share that my feet are often my primary cooling system. I hate hot feet. I can’t sleep ever if my feet are hot. I have stood in snow to cool them, or will run them under cold water. Summers are hard as it’s hard to get my feet happily icy. I also have mild raynauds- so my circulation isn’t always great. This is a dumb suggestion, so feel free to ignore… but what if you pre-chilled your feet and then do everything you can to cool yourself while you run. Dress one layer lighter, lots of fluids, run on the windiest days? Or like,.. you say there is very little sweating- what if that is the actual issue? And your feet are working overtime because you’re not as sweaty as your body wants to be? Perhaps try misting yourself? Pre soaking a hat? I might be crazy- but if your feet are at all like mine, maybe they’re being asked to do more cooking than they are capable of.

Edit- more cooling, not cooking ahahah. Sweat is there to cool you… poor feet can’t make up the difference if you aren’t sweating.
[hoj3udm] (score 3, diepte 0) Is it your whole foot?

Have you ever had frostbite/had cold, wet feet?

Neuropathy is my first guess. 

And, any chance you’re allergic to socks, shoes, body wash, lotion, etc? Have you tried changing them?

Edit to add: my skin allergies/irritation get worse when I sweat or get hot even if it’s not super hot out. Sometimes I’ll react to lotion I don’t think I’m even allergic to when sweaty.
[hojbc9l] (score 3, diepte 0) Ah, that sucks! I had (and still have) something similar, though not so extreme. My feet get hot, but my legs do too - so much that it's hard to sit down at night. My legs and feet just burn. My podiatrist did some tests and found it was tarsal tunnel - basically carpal tunnel but in the feet. Orthotics helped TREMENDOUSLY - I rarely even walk around without them now.  Sometimes it flares up again. I swim and bike as well as run and sometimes doing too much of that without stretching causes problems. 

Interestingly, neuropathy runs in my family, and the symptoms sound similar. But this is sort of the opposite (in my non-medical opinion) - it's more feeling, not less.
[hon0qfx] (score 3, diepte 2) I’m glad you’re going to get the nerve conduction study. Maybe consider a vascular workup (ultrasound would probably be where they would start) to rule that out too if you haven’t done it yet?
[hon4524] (score 3, diepte 3 OP) good one, vascular check in feet will be conducted in one week. Hopefully it will yield some result.
[hon6bqn] (score 3, diepte 4) Good luck! This must be so frustrating, I hope you get some answers.
[hokp6ie] (score 3, diepte 0) Howdie, have you tried a cardiologist? New research has recently surfaced expressing something pretty obvious but substantial - while dogs their tongues and we have armpits as cooling devices, our palms and feet are the equivalent of heat sinks. What that means is that the blood at both the soles of the feet and palms are densely packed with tiny blood vessels. While you may feel the most uncomfortable at the feet it may actually be caused by full body overheating and most accurately perceived at your feet!
Because you’ve begun running intensely you may have actually increased the capillary density in your feet substantially causing an increased blood density and therefore heat there.

I don’t necessarily have a solution for you except for moving to a cooler part of the world but more fluids and less carbohydrates may help? 

Typed this on my phone so please forgive all the grammar.
[homkc69] (score 3, diepte 1 OP) Punch biopsy has been done to make sure my symptoms where not caused by athlete's foot, which turned out not to be the case.

I have done a nerve conduction test (not fun) to see if this is neuropathic. I am expecting results in a week from now.
[hojekku] (score 2, diepte 1 OP) When I have been running my feet get red in the forefoot and toes. The same happens when I take a hot shower or any other things that heats up my feet. There is no excessive sweating, I'd say there is very little sweating, even when my feet get hot.

Circulation might be a problem. I have always been very prone to cold feet and hands. I never had issues with heat tolerance apart from the fact that it impacted me a little bit more than the average runner.
[hojic49] (score 2, diepte 2) Allergies or reynauds is all I’ve got for you outside of a neuropathy guess. Best of luck to finding something that’ll keep you comfortable!!
[hojcpoz] (score 2, diepte 0) I have/had this condition as well. Didn't seek medical advice though. It started in 2017 when I gained a lot of weight, but it is much better now when I have lost it. I was 180 lbs, went up to 205, and am now down to 185. There were two problems: 1. Unbearable hot feet and 2. Losing my feeling/pain in the toes of my right foot. 

It helped a lot to lose the weight, but it's still not 100 percent. Hiking in mountain boots is problematic, especially downhill. Also running in the heat. What helped me in the meantime was to increase my shoe size from 41 to 42 in running shoes and to 43 in skiing boots. Also I think it helped to run more.
[hojn0ss] (score 2, diepte 2) Of course losing weight won't help if you're not overweight. I started lifting weights in the autumn of 2016, but I didn't run that much until the next summer, so I don't know exactly when it happened. Also it is quite cold in the winter where I live, so it is mainly a summer problem. It is worth noticing that my feet get extremely cold when I am cold and extremly warm when I get warm. I ran the Frankfurt marathon in 2017 with almost no training at 96 kg bodyweight, and the main problem was the hot feet. I tried a lot of different shoes, but the only thing that worked was to increase the shoe size to allow for a lot of room. The shoes felt completely fine in the store, but as my feet got hot I started get a lot of pain. Luckily I don't get blisters from loose shoes. I had the same problem with skiing, and had to try many different shoes when I prepared for a Greenland Ice sheet crossing in 2018. I started running again last summer and I was mostly fine a year later except from the hottest days. I hope to be even better next summer. Running on a treadmill and at the local indoor track is however still problematic when exceeding an hour.
[hojkd03] (score 2, diepte 0) CRPS (chronic regional pain syndrome) maybe? This seems neuropathic to me...
[homk6pm] (score 2, diepte 1 OP) CRPS seems ruled out since I dont have any pain, just really severe and crippling discomfort. Neuropathy seems to be the most likely cause.
[i357i9o] (score 2, diepte 6) Thanks :) I have started this protocol myself a week ago. Too soon to tell if its working but I pray it does so I can go back to sports. i used to love running , spinning boxing etc and now its unbearable after about 15 mins 😰
[hom6qp2] (score 2, diepte 0) Have you done a punch biopsy and nerve conduction test?
[homte1o] (score 2, diepte 2) I had one done a few years ago and it sucked. You have my sympathies!
[hop8w6k] (score 2, diepte 2) Punch biopsy should have checked for small fiber neuropathy too
[hop919a] (score 2, diepte 2) Also are your feet swelling when they get hot? Do they get red or purple? You could be having blood pooling. Try a good medical grade compression stocking on your next run and see what happens
[hojf139] (score 1, diepte 1 OP) Different socks: wool, silver, diabetic socks

different shoes: leather, breathing shoes. Heat intolerance happens in all my shoes (tennis, running, indoor, sneakers etc). It seems to make little difference although wider better breathing shoes are somewhat better

Powder: anti funghi powder

Nothing seems to help notably.
[homjtvc] (score 1, diepte 3 OP) I have tried to pre cool my feet, it helps a bit, although not to much. When I am physically active my feat get hotter, but often my feet feel hot while they are actually not warm at all, so in these cases it doesn't help me.

Dressing lighter is something is also tried, but it just results in a cold upper body / arms and hot feet. For some reason the excess of heat in one part of my body is not used to warm up another part.. 

Raynauds is also a good one to look into, although it seems to always come in 'waves' and that is not something I experience at all.
[hojgbst] (score 1, diepte 1 OP) It is in my whole foot, although sometimes some areas are a little more affected, especially regarding heat intolerance. It is never aboven my ankle and often foot sole, upper part of my foot and the area of the toes, never a specific area only.

Cold feet have happened in the past to me. I have always been quick to react to cold, something that never bothered me to much. It was only a problem with cold, never with heat (until recently).

Allergy is also a good one. I haven't changed anything that I know of, but it is definitely something worth investigating.
[homjzxf] (score 1, diepte 3 OP) Thanks, all the good answers in this thread gave me a lot of directions to follow up upon. Neuropathy is also something the specialist find most probable, just hoping the underlying cause is not something untreatable / severe.
[hojfp8j] (score 1, diepte 1 OP) My podiatrist did not think of Tarsal tunnel syndrome and thought neuropathy was the most likely cause. I haven't ruled it out, worth investigating if other tests give no answer.

Orthotics are an option, there were some things that could be corrected. The podiatrist did'nt think my symptoms where caused by these problems, but worth fixing, who knows.
[hojgrwc] (score 1, diepte 1 OP) I don't think I can lose to much weight, currently 81Kg for a length of 1.90. A BMI of 22. I can loose 5Kg, but anymore does not seem like a good idea. My shoes are already fairly spacey, my running shoes as wel as my sneakers I wear daily.

Did it start really sudden for you, or progress over time? How fast did it go away when you lost weight?
[i2z4ugz] (score 1, diepte 4) Hey did you find out whats causing your issues? I have the same problem
[i312uwi] (score 1, diepte 5 OP) I have, Read more in main post edit. Tldr: erythromelalgia, partly solved by using 'bobs 'heating protocol'
[i35b0on] (score 1, diepte 7 OP) The one thing that is the hardest but so important. No cooling ever. Sometimes you really need relief from the heat, but your body needs to do temperature regulation itself.
[homll34] (score 1, diepte 1 OP) I have not visited a cardiologist, but that is something I might do in the future if no cause is found. 

Capillary density has definitely increased the past two years, I got a lot faster from building volume, I think that is partly because of this. I would think that this increase would be evenly distributed over my body, but maybe it is the cause for some problems in my feet, worth investigating.

=== THREAD 1xfydql ===
SUBREDDIT: r/walking
DATUM: 2026-10-26  SCORE: 22  REACTIES: 36
TITEL: Is it OK to walk with Plantar fasciitis?
POST (source_id=post):
Recently developed PF. Is it ok to continue walking, as this is the only exercise I have been doing for decades?  
I don’t want to make it worse. Doing physio, but still love to hear from anyone who suffered with pf.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rorrnxx0c78] (score 27, diepte 0) I walked so much on mine that I ironically healed it because the fascia actually ruptured a bit, which according to my orthopedist, is basically what they would do in a fascia release surgery.
[19ropko64iwu9] (score 26, diepte 0) Waking didn’t worsen mine. But putting my feet up when chilling on the sofa made it worse. Weirdly.
[19rosqst4s2bo] (score 12, diepte 0) Stretch, stretch and stretch again. I had to take a break from walking with my PF. 

A PF night brace has been a game changer for me. I’d recommend the soft style cuff with strap that goes to a soft foot plate. The hard plastic styles just end up scratching you and-or your partner in bed at night. 

The brace keeps your PF stretched overnight so you that first step in the morning isn’t murderously painful.

The stretching was SO important. Several times a day. I was always on my stairs stretching those calves. 

Best of luck. I know how tough PF can be.
[19roqk40xpqdc] (score 10, diepte 0) When i've had PF,  i find the best thing to do when walking is to stay on softer surfaces.  Grass, dirt, gravel.   Those felt like i'm stretching a bit, and are pain-free.

Then get new properly-supporting shoes or good arch-support insoles.   ✌🏼
[19roprcwrhc5h] (score 9, diepte 1) That's because the fascia tightens up while sitting/reclining, and when you stand up to walk it stretches it out again and yanks on the heel bone. Whenever I'm reclining or sitting for extended times I either wear the night splint boot thing on my foot, or elevate the front of my foot on a few books, or a yoga block, so that the fascia stays stretched out.
[19rowj4n0riki] (score 5, diepte 1) That's awesome. I also had a doctor and a pt tell me that irritating it helps because it causes the platelets in your blood to go there and heal it. But mainly it takes a ton of patience!
[19rotzjbwh5mp] (score 4, diepte 1) I stupidly banged my foot against my metal bed frame in the middle of the night a while back. I think I must have gotten a hairline fracture or something bc it took the longest time to fully heal. But what was weird was that it never bothered me when I was walking (thankfully). I felt it usually when I was relaxing on my couch or sometimes in bed. Haven’t felt it in a while now so I think it’s fully healed but don’t want to jinx myself.
[19roq20prkts4] (score 4, diepte 0) I found that I needed to make sure I stretched before and after walking and it eased it quite a bit. And then when I laid down I put pillows under my knees to not hyperextend my legs.
[19ropy74tev9d] (score 3, diepte 0) I've had this off and on for 24 years. As long as I'm wearing my orthotics and proper running shoes I can power through it as long as it's not hurting while I'm walking. The important part is when I go home and sit around, I have to elevate the front of the foot, leaving the heel on the ground while the front of the foot rests on a couple of books, or something like a yoga block. This allows the fascia to stay stretched out while resting. Otherwise we can re-injure the fascia when we stand up and start walking again because the fascia shortens up and then yanks on the heel bone again. When my foot is really bad I wear a night splint for PF which makes a huge difference in healing.
[19rtf504bsxc0] (score 3, diepte 0) Hoka recovery slides on my feet anytime I’m not wearing other shoes, never barefoot. That’s what helped me the most outside of calf and hip work/orthotics etc.
[19rophs87drd1] (score 2, diepte 0) It is best to rest until you recover. So you don't make it worse. However, i continued running when i had cellulitis and shin splints, so, you know what's best for you. But healing is often easier with rest
[19roqb4sghb5v] (score 2, diepte 0) It depends? What kind of footwear do you have? Have you obtained prescription orthotics since your diagnosis)? Has the physiotherapist prescribed any daily exercises? Are you doing the exercises? Have you tried getting a massage that treats muscles that could improve your condition (tight calf muscles or tight achilles tendon)?
[19roril4xqyma] (score 2, diepte 0) Walking was fine for me but I got good shoes and custom inserts
[19roses3m8vcx] (score 2, diepte 0) As a long time PF sufferer here are my tips.
-Change shoes regularly. As soon as your foot starts to hurt again, buy new shoes.
-Do calf and hamstring stretches regularly.
-Get compression sleeves or braces to wear overnight.    
-Ice, ice, ice! Especially after a workout.
-Find a step goal number that you can do regularly without your feet bothering you. For me it is 8K.
[19rp14xbqtayq] (score 2, diepte 0) I did everything people recommended in the comments for the last 6 months and made no improvement. I got a steroid shot for PF on Friday and has taken the pain away at least.
[19rplt0hws69w] (score 2, diepte 0) I also developed plantar fasciitis and I went to Fleet Feet and they suggested Hoka Bondi 9s and I haven’t looked back. I have NO more foot pain and walking doesn’t make the rest of my day miserable! I am on my fourth pair now, they are pricey, but in my opinion well worth it
[19rorp5kn93up] (score 1, diepte 0) If your on the physio regime its probably best to ask them. Im currently on week 7 recovering from a back issue. It was 1 week of full rest with short walks round the house and outside as pain allowed.

Second week I could start physio exercises and adding in slightly longer walks (1-1.5 mile) 

week 3-8 I'm allowed to do longer walks (3-5 mile) and brisk walking aswell as my daily physio exercises. 

And the next couple of weeks I'm allowed to start doing run/walks like Couch to 5k but to stop if pain starts again. 

So the advice would be ask your physio, try a walk but if it starts to be more than regular muscle aches and is sharp pain then stop immediately and rest.
[19ros6d5qkb0g] (score 1, diepte 0) Stretch your calves.  Put your toe up against a door frame and your heel an inch or two out, pull yourself towards the door frame until you can feel the stretch, hold for 15 to 20 seconds, pull yourself in until you feel a good stretch again, hold for 15 to 20 seconds.  Do this before, after and every couple of miles (can use a fence post or tree).  Totally cured my PF.  Physio did absolutely nothing for me.
[19rosd86w2950] (score 1, diepte 0) Definitely check your footwear.  A new pair of shoes can almost bring immediate relief and speed up recovery if your existing shoe soles and padding are gone
[19rotkgocu284] (score 1, diepte 0) No, you have to rest. And you should get orthotic insoles. Don't walk through it. I ended up getting surgery for mine
[19rotwei7bykg] (score 1, diepte 0) Orthotics and specific exercises.
[19row5wef6k79] (score 1, diepte 0) As long as you don’t overload it, you’ll actually slowly strengthen your foot muscles by walking’
[19roxzh9jccsi] (score 1, diepte 0) I would say yes. What worked for me was to get rid of all non supportive shoes, inserts can help, but for me arch support is key. I like Asics and crocs. 

Frozen water bottle to roll under arch and what I think helped the most was a splint that holds your foot at 90* when you sleep and keeps your muscles from getting to tight when you sleep. Good luck 

No bare footing 🙁
[19roz6ls1fdfo] (score 1, diepte 0) Stretching will be your saving grace aside from seeking medical attention.
[19rp0d97i9f41] (score 1, diepte 0) I've PF for years and years, and likely will have it until I retire in 3 years; as I have to walk a lot at my job. I just keep walking. The pain usually goes away a few minutes after starting.
[19rp0gcoc54n7] (score 1, diepte 0) I would seek advice from your physio, not reddit
[19rp1h67c55fn] (score 1, diepte 0) I used to suffer from pf and continued walking/working out, stretched it daily following my pt routine, and wore wedge shoes day and night. Over time, it improved by like 95%.
[19rp3m8oesam8] (score 1, diepte 0) Walking is absolutely the best thing you *can* do. It help maintain flexibility and reduces inflammation in your joints.
[19rp6pdkgptqd] (score 1, diepte 0) I was told I have plantar fasciitis and later injured my foot at some point and both times the doctor said that it’s fine to keep walking and working. On average I’d walk around 15,000-20,000 steps at work. They just suggested getting better shoes or insoles. 

I ended up getting cadence brand insoles and altra wide toe box shoes
[19rp81q4m4a85] (score 1, diepte 0) PF suffer-er. Developed in my 30s from walking on concrete floors at work plus cheap shoes and heels for work.   
I did PT at three different locations, custom insoles, and fluffy shoes.  None of them worked. Here’s what did:  
Yoga: stretching the whole body, especially the lower back, hips,hamstrings, and calves.   
Magnesium Spray: get a large bag of flakes off Amazon, a spray bottle, and make it yourself (1 part flakes to 1 or 1.5 parts water). Get a 2+ cup glass measuring cup, add 1 cup flakes plus 1 cup hot to boiling water, mix until clear, let it cool, and put it in a spray bottle. Every time you get out of the shower/bath, while wet, liberally spray your front and back body. First time will sting a bit but afterwards it will be fine. While you’re at it, post-spray,  add body lotion bc the spray is drying. Then towel dry.   
Shoes: Dansko Professional Clogs. I needed something hard, like a cast, instead of soft.   
Time: you need to be religious on yoga, magnesium, and shoes - forever.
[19rpi32z7hqdf] (score 1, diepte 0) I am so sorry you have PF. I suffered few years back. But invest in good shoes, roll a frozen water bottle under your feet after walks and the PT excercises. Trust me it will take time but you will be ok
[19rqsc8w4nlxe] (score 1, diepte 0) I learned that PF is as much a calf issue as a fascia issue. Get in the habit of stretching your calves and don't stop. My wife likes to give me the "can't take you anywhere" look many times a day because I'm constantly doing goofy stretches. I don't want it coming back!
[19rz8tb9ugibn] (score 1, diepte 0) Made it worse for me. Finally went to a podiatrist who made me some custom inserts.  Saved the day...now thinking about starting to run again.
[19roqq6qnei85] (score 0, diepte 0) Get custom orthotics. I had pf and it hurt like hell. Stretches helped but getting orthotics for my shoes solved the problem.

New problem is that I work from home and don’t wear shoes in my house.
[19rp5i3dkowjp] (score 0, diepte 0) Take a step back and think why have suddenly developed PF?

=== THREAD 1o7vyls ===
SUBREDDIT: r/diabetes_t2
DATUM: 2025-10-16  SCORE: 194  REACTIES: 36
TITEL: Seriously, check your feet!
POST (source_id=post):
I'm very grateful to be the people in this sub who warned me to check my feet daily and so I'm passing on the message!

A couple of days ago, I found a tiny hard bump in my heel. About the size of a pinhead. It's painless and I can't feel it when walking,  so I wouldn't notice it unless I was actively checking. I went to the doctor today, and it's a corn.

It needs to be removed, because a corn can ulcerate. And because it was discovered so small and at such an early stage, I can treat it at home with urea lotion to soften it and let it slough. I won't need to have anything invasive done that could lead to nerve damage in my foot or infection of a surgical site. 

So absolutely check. And if you find anything that you don't understand, even if it's painless and seems minor, get it checked. I felt a bit ridiculous going to the doctor with a tiny, painless heel bump, but it turned out to be absolutely the right move. It's always better to know what you've got!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njsh4yh] (score 62, diepte 0) My husband lost his life due to ignoring a foot wound. Finally went in, needed a partial big toe amputation. Got a blood clot laying in bed while they gave him antibiotics as he tried to delay the amputation. Finally had the surgery. Came out fine. They gave him a shot, probably blood thinner. He passed a blood clot from his pelvis, to his kungs/heart and died. Take care of your feet right away!  Good reminder.
[njqp7e6] (score 17, diepte 0) Thanks. YouTube has shown me how bad it can get.
[njqsa68] (score 17, diepte 0) So glad that you got it checked out and took action. Excellent message to pass along!
[njrws8t] (score 17, diepte 1) You know what helps too? A blow-dryer. It's great for creases and other parts that are hard to properly reach and dry with a towel. Was given that little tip by my nurses at the hospital and it's worked wonders.
[njt8290] (score 15, diepte 1) I'll take your word. Can't ever unsee that.
[njrb8uh] (score 14, diepte 0) Foot care nurse told me to wash my feet carefully each day (ideal time to check) and towel-dry between the toes. Any remaining moisture can lead to fissures. It’s OK to use foot powder like Gold Bond—or even plain cornstarch—if you’re prone to damp feet. Urea cream is great for the soles and any calluses or bunions, just don’t put it between the toes.
[njs5zkz] (score 13, diepte 0) All of this. I had a callus split and get infected. I was cleaning it daily, but it still happened. When it turned purple, I went to the hospital and almost died from the infection. I lost my right big toe to it, and 15 months later I'm still dealing with the aftermath.
[njsb8pe] (score 12, diepte 0) I’m so paranoid of this, a very good friend of who was a MMA fighter lost both his legs to this . He was diabetic and the local nurse came to look after feet , she cut his big toe nail too short and his toe tracked an infection which cost him a big toe but then the infection returned and that cost him his lower leg. I lost contact from him when I moved but I was saddened to find he had also lost his other leg to infection. Lumps , bumps and sores on feet and legs cannot be overlooked with diabetes. This shit is real and it is fairly common with T2 so please look after yourselves. I’ve just had a monumental bollocking from my wife when she found small holes that were bleeding and was hot to the touch in my heal 3 weeks ago , she took charge and now they are fine but the worrying part was I was not in pain with this at all and I didn’t know they were there until I felt them …
[njshm0v] (score 8, diepte 0) I am male and get a pedicure once a month
[njvjou9] (score 8, diepte 2) Just be sure to screen the nail salon to be sure they sterilize equipment between clients.  😊
[njrgf2s] (score 6, diepte 4) By keeping the area between/under the toes dry. Foot powder or baby powder can help with that, if you’re prone to damp feet. And having socks that breathe/wick away moisture is a good idea (e.g. Darn Tough or Smartwool are good, as are Coolmesh socks). 

And in general, avoid having bare feet - always wear shoes or slippers, including indoors. I’ve heard it said we should avoid sandals, too, but as I said to the foot nurse, hot summers are a thing! She recommended the Keen sandals that cover the toes (like the Newport II model) because of the excellent protection.
[njtoot1] (score 6, diepte 2) Yes! I do that too sometimes, especially if I’m blow-drying my hair after a shower. Very fast and effective. Thank you for pointing this out!
[njrc4ch] (score 4, diepte 1) Thanks for this info! I have had splits in the webbing in the past
[njswr1h] (score 4, diepte 0) My feet were how I found out I was diabetic. My calf got sore and then my foot went numb.
[njx59nw] (score 4, diepte 2) The $300 was easy to spot me right 🤣
[njrcqzs] (score 3, diepte 2) You’re welcome! I’m prone to getting a fissure in the crease under one of my little toes. It was helpful to learn how to avoid that.
[njrdxae] (score 3, diepte 3) How does one avoid those?  They never told me anything about avoiding them when I had one treated.
[njtq5vd] (score 3, diepte 2) I haven’t heard instructions on this scenario so I’m a little reluctant to guess. But guess I will ;) 

I think it would be OK to put on the lotion between the toes as long as it is thoroughly absorbed and has dried prior to you going about your day. Maybe moisturize while you’re sitting down watching TV so you can spread your toes and give them plenty of time to dry. 

The other thing is to wear socks, in case you are in a warm climate and mostly you don’t. My heels are always dry and a little chafed in summer because I’m in sandals so much, but that goes away once it’s autumn and I’ve been wearing socks continually for a few weeks. (I also wear kid-mohair socks in bed as I’m prone to cold feet. Foot nurse thought that was good.)
[njzhj1w] (score 3, diepte 2) Yes, exactly. Even a small foot injury, the kind most people wouldn’t think of twice, can turn into something more worrisome in someone with diabetes.

My granddad (who was blind due to diabetes) had a toe injury that he couldn’t see, and it turned gangrenous, claiming first his leg, then his life. So I take foot care pretty seriously.
[njttdpy] (score 3, diepte 1) I was going to recommend this. It’s not “girly.” I get them done to prevent ingrown toenails, which I’m prone to.
[njwxhzg] (score 3, diepte 1 OP) Are you American?
[njx697j] (score 3, diepte 3 OP) Yeah, I'm sorry. Coping with diabetes is hard enough. I can't imagine what it must be like without the NHI, having to weigh health against budget all the time.

I feel so bad for American diabetics. I live on a tiny island that most of the world can't/won't acknowledge is a country. But I can see a doctor whenever I need and get my meds for free. Every diabetic should have that.
[njrgu0j] (score 2, diepte 5) All of that is news to me, aside from the general caution about never going barefoot.  Thank you for taking the time to write it out!
[njsgraq] (score 2, diepte 1) I have terribly dry skin on my feet and lather lotion on, around, and in-between my toes. Should I stop doing that? Do you know of an alternative?
[njtoi9l] (score 2, diepte 2) Seems like between the toes is not good. When yourfeet start to sweat that's about the first place so.... damp and likely to stay that way just like bacteria likes it. 

I would go light on the toes as they never seem as dry and husky as the rest of the foot esp. in the colder weather
[nk19oct] (score 2, diepte 4) Preferable to cracks and bleeding of course! But moisture in between the toes apparently can be a problem. (Ah, Hawaii! A tiny surge of envy here! When my feet are cold this this autumn, as I put on my shoes and socks I shall think of you coping well with the humidity and having to lotion up on visits to this dry and arid mainland!)
[nk2zvex] (score 2, diepte 5) Hawaii for me has JUST the right level of humidity, Keeps my skin nice, but not  uncomfortable most of the time. 

Glad drying my feet has been a habit. That and air circulation seems to help. 

LOL, as much as I enjoy visiting the mainland, upping my lotion and drinking hydration so much is a bit of a bother :D.
[njzfirg] (score 2, diepte 2) Thank you. It's been devasting for me and our kids.
[njwhplm] (score 2, diepte 3) I’ve been to this salon for 20 years so at this point, I have confidence in them. I had kind of a severe ingrown nail and one of their guys must have been a podiatrist in Vietnam because he did an amazing job without injuring me.
[nk9ed59] (score 2, diepte 2) Just go, you will be happy you did
[njspfk0] (score 2, diepte 0) My doctor checks my feet during every appointment, and I keep an eye on them as well. I do get calluses on occasion. They can be so painful. I now have a plethora of padding of various sizes to use on different areas as needed. The padding needs to be around the callus so that the callus is open but untouched. Then it can dry out and slough off more easily.
[njumeks] (score 2, diepte 0) I lotion my feet daily after a shower with a nice urea cream.  It keeps my feet baby soft and gives me a chance to inspect them.
[nk0eu82] (score 2, diepte 2) Heel creams include urea because it moisturizes and exfoliates dead, thick skin which as i'm sure you probably know already, is a common side effect for diabetics.
[nk309fa] (score 2, diepte 3) Sadly for me, I have a very dry right foot from a medication side effect I had 25 yrs ago! My left is dry, but if my left was a desert, the right is mars. 

I just went and bought a urea-containing moisturizer. Hoping it helps! Thanks!
[njwvwtk] (score 2, diepte 0) Sadly that visit would run me about $300.
[njzd9q5] (score 2, diepte 1 OP) Honestly, ask your doctor. It's going to depend so much on the state of your feet and also your general health. Any neuropathy, circulation issues  impaired healing, etc.

One thing I've been told, though, is to be absolutely certain any tools used or sterilized in an autoclave.
[nk03vmi] (score 1, diepte 3) My only concern is that my feet are very dry and dryness leads to cracks and wounds. 

I live in Hawaii, so most of the day is barefoot inside or “ slippahs” (flip flops) outside. If I wear shoes and socks my feet then stay very damp. It’s humid here. 

I put lotion on my feet most days but when I travel to California or Utah (regularly) I have to because the dry are will end up making my feet crack enough to hurt and sometimes bleed.
[njwd96r] (score 1, diepte 2) My nurse told me to use Vaseline instead of lotion
[njy8l1x] (score 1, diepte 1) I was told by the nurse no more walking around bare footed even in the house as I have a dog , I now wear flip flops greatly
[nk04bdo] (score 1, diepte 2) :(. That’d be such a faux pas here in Hawaii. I always barefoot in the house (mine or others). Perhaps have house slippers :(
[njz2l19] (score 1, diepte 1) I’m so sorry for your loss. 🥺
[njzz5qf] (score 1, diepte 3) I can’t even imagine. 🙏🏻😥
[nk13glg] (score 1, diepte 4) Good.
[nk04r2h] (score 1, diepte 1) I’ve considered this but my toes are ugly and feet dry. Always embarrassed
[njws9cd] (score 1, diepte 0) I use Cerave healing ointment every day. I also have heels cream with urea but I use it occasionally because it's more expensive.
[nk06gj4] (score 1, diepte 1) I’ve read urea twice now. Why urea?
[nk066em] (score 1, diepte 4) The sad thing is in the US is it’s expensive and hit and miss. I’m ‘lucky’ in that my insurance (Medicare) costs 387/month (which might seem high for some, but considering it was 1800/month on the ACA market (subsidized!), I was so anxious to get on Medicare (last year, 65). 

My luck is that the coverage is extensive and I’ve not been denied a thing. It’s been great care for both my husband and I. We do live in an island with some limited facilities so the fly us to the big city (another island), but the two times that had to happen, it was all covered.
[njzbrh6] (score 1, diepte 0) What about getting pedicures? Is it safe, are there any things to tell the tech to avoid doing?
[nk1764k] (score 1, diepte 2) I will ask about that. They dig a bit around one area (ingrown nail area) and it's always tender.
[nk2j22l] (score 1, diepte 3 OP) Is your doctor aware of that ingrown nail and the tenderness? That's something that really should get sorted out.
[nnzd7g0] (score 1, diepte 0) This is the foot routine I use and it saved my feet. I had deep cracks and now after a few months they are like new:

1) Scrape https://amzn.to/49aZR7e
2) Shower 
3) Apply Acid  https://amzn.to/4nPX3jF
4) Dry your feet
5) Apply Urea cream https://amzn.to/4qXWJCb
6) Slather on Vaseline https://amzn.to/4iam8EN
7) Sock https://amzn.to/47z7Nhr
8) Sleep

=== THREAD dppyfk ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-10-31  SCORE: 21  REACTIES: 35
TITEL: Does anyone have any recommendations for winter weather ‘barefoot’ shoes? Minimalistic shoes often serve no insulation purpose due to their nature. I’m looking for some that would keep my feet warm(ish) in possible snow temperatures.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f5xfqbd] (score 15, diepte 0) Second vote for the Lems boulder boot leather. Have black and brown pair. They’re about to come out with a waterproof version too.

Edit: I will never understand the random downvote(s) when someone respectfully adds information or an opinion that is both accurate and relevant to the discussion at hand. Some people, I swear.
[f5xjo51] (score 11, diepte 0) Buy better socks. Used to work outdoors at night in CO, boots matter but socks more so. Smart wool trekking heavy socks are my favorite, with vivo Scott's or the Lems boots you should be fine unless it's stupid cold.
[f5xi7x2] (score 9, diepte 0) Vivobarefoot just released a "snow" version of the tracker boot. Nubuk leather, thermo insole and so on...
[f5yfwhb] (score 6, diepte 2) Looks like OP asked for barefoot style winter shoes, and indicates that they feel as though minimalist shoes have little insulation ability (presumably they mean to the sole of the foot) due to their inherent nature. Either you or I misunderstand the nature of the post and the Lems company’s products. As far as I know, Lems are indeed barefoot style (zero drop, wide toe box, ultralight construction), but the soles are a bit on the thick side so not strictly minimalist. Do you own any, out of curiosity? The soles of my feet are never cold in them, unless there’s actual snow on the ground and I’m out in it a while.
[f5yha85] (score 5, diepte 0) My main problem is that all the minimalist shoes I could buy for winter are out of my budget :( It's hard!
[f5xkmjp] (score 4, diepte 0) Vibram fivefingers has an insulated pair, which I wore in the lower Himalayas.
Light ice and snow, but it was awesome for that - with good socks too.
[f5xquf9] (score 4, diepte 0) I have the model 4 of the Kuuva by Feelmax, see Bday review here for the 5: https://birthdayshoes.com/review-m-feelmax-kuuva-5-and-kuuva-trek.
[f5yqw59] (score 4, diepte 0) Have a look at the Furoshikis by Vibram. I have a pair of them and have been wearing them with thick socks even in deep snow winter and never felt cold.
[f5xenr6] (score 3, diepte 0) I found Lems leather boulder boot to be very warm.  I don’t like the toe lift, but there aren’t many options I suppose.
[f5xidtb] (score 3, diepte 1) Even their Gobi comes with an optional cork insole for insulation.
[f5xil7x] (score 3, diepte 0) Consider a two-prong solution: go unshod as much as you can in cooler and cooler weather gradually adapting your feet. Don't put yourself in danger of frostbite but gradually adapt your feet to handle colder and colder conditions. When it's too cold for unshod and you do put shoes on you'll need less insulation. Doing that means my feet are nice and toasty in a pair of Luna Tabu split-toe booties and huarache sandals even at 0 degrees F.
[f5xjj0m] (score 3, diepte 0) For running or for general use?  For winter running I would say anything closed with a decent sock should handle it.  For general winter wear there are lots of boot options.  Check out Feelmax, Vivo, and Lems for a start.
[f5zacsj] (score 3, diepte 1) What's your budget range?
[f5yy1hu] (score 3, diepte 0) Has anyone tried the Xero Denver boot? They look great, the sort of boot I’d happily wear casually without being too self conscious about the look. Price is holding me back at the moment ($200AUD) but would love some feedback if anyone can provide it?
[f5ybdz3] (score 2, diepte 1) I hope the waterproof version does not have a cotton lining.
[f5yei71] (score 2, diepte 2) They’re going to have a breathable waterproof membrane supposedly, and an oiled leather outer material.
[f5zuzh7] (score 2, diepte 1) This would have been my vote a few years ago, but their quality has really gone down hill. Also they're very slippery.
[f60xhq2] (score 2, diepte 2) > their quality has really gone down hill

I agree, and I've owned 5 pair.
[fob1o9y] (score 2, diepte 3) I used the reddit search engine because I'm looking for an insulated pair of minimalist shoes... and ended up here. Totally legit stuff.

Stay safe and happy quarantine.
[f5zcana] (score 2, diepte 0) Lifestyle, there are winterized options, but for running, there is not really anything.  Especially if you're looking for something with proper traction for ice.  I enjoy running zero drop, but on the icy and snow covered days myself, I'll be unfortunately running in Saucony shoes with a 4mm drop simply for the fact that they have Vibram's artic grip.  I'm honestly just happy that at least Saucony made it a low drop shoe so it won't be too bad.  I could just use the treadmill in my apartments gym on those days and stick to zero, but I've yet to ever use it and the idea of running in place just seems about as fun as watching paint dry.
[f5zey7r] (score 2, diepte 0) I wear the Gobi IIs. It's been 10 here, but with wool costco socks, my feet have been fine.
[f5yqahc] (score 1, diepte 2) I water sealed my own boulder boot two years ago. Works great as long as it doesn’t submerge all the way.

Sigh....the truly waterproofed ones would be nice tho....
[f6fnwy0] (score 1, diepte 3) I've been wearing Lems for 5 years, 7 pairs. Last February, I bought a pair of that fell apart first week of wear. Hadn't started wearing them immediately, and the return window had expired.  I bought another pair in June that has been just fine. I figured it was a temporary issue, bad batch. What has your bad experience been?
[f6gicjt] (score 1, diepte 4) Well, the all cordura black ones have no issues with durability, the sole stays put because the cordura flexes with it a lot more. The leather ones soles separate from the upper at the ball of the foot every time, prematurely. And on all of them the sole material is not very long lasting, I average 1 year, if the upper doesn't separate first. When they were closer to $100 I could tolerate the sole life. At $150? Nah.

BTW I got xero daylight hikers, they feel good!
[fo90emc] (score 1, diepte 1) > Edit: I will never understand the random downvote(s) when someone respectfully adds information or an opinion that is both accurate and relevant to the discussion at hand. Some people, I swear.

Maybe those people have realized what you haven't yet: Lems are all but minimalist shoes, unlike what their marketing says.
[foar34c] (score 1, diepte 2) The downvote button is not a disagree button though, unless you’re lazy. Other commenters had the decency to comment about their experiences with some of the quality control issues and price increases on Lems products.  My comment basically said that due to my experience with owning two pairs of the Lems boulder boots I would endorse them as a good winter boot. Nothing about that is factually wrong (because it’s opinion/experience based), inflammatory, offensive, or off topic, which is what the downvote button is for.

By the way this thread is about 6 months old, and I’ve since changed my mind on Lems as a brand in general, but why are you digging up old threads/comments just to start stuff? Seems to me like the quarantine has got you pretty bored and searching for a way to take out your pent up snarkiness.
[fobc7lu] (score 1, diepte 4) Ah, well, please excuse my conclusion jumping then. I just figured the worst due to the common snark on Reddit in general and an old post being dug up. Sorry!

Edit: and good luck with your search!
[f5zqryc] (score 1, diepte 1) Me too! Love them!
[f5xuza1] (score 1, diepte 0) I was looking at a pair of wide toe box zero drop Otzi Conody boots but the whole company seems to have suddenly disappeared!
[f6iw4sk] (score 1, diepte 2) As low as possible really. My feet grew when I had a baby so I have to replace all my shoes. Ideally less than $60. I'd love to buy the wilding shoes but I'll probably get some minimalist sneakers off Amazon and just wear thick socks.
[f6lrn1i] (score 1, diepte 1) I've got the same problem. Building them yourself is a lot cheaper, and really satisfying though, if you have some time to spare.
[f60py9g] (score 1, diepte 1) You ever wear gobi in the snow yet ?
[f61fdj1] (score 1, diepte 2) I have, and they're very waterproof.
[f61fv4m] (score 1, diepte 3) Mmmm I’m guessing rain too? Gonna look for a pair of so! They look good for work too.
[f608d8h] (score 1, diepte 0) I usually wear my Vivo Hikers with some thicker socks. This was warm enough for me for winters in the Iowa/Minnesota and Iceland in November. They came with a thermal insole which I usually take out during the other seasons. I also just bought the new Waterproof Lems Boulder Boots - haven't received them yet but it seems like quite a few people like the Boulder Boot for winter wear.
[f6a9lgj] (score 1, diepte 0) My winter gear for running and hiking: Xero Z-Trek sandals and Bridgedale water- & windproof Stormsocks.  
[https://i.postimg.cc/VLp9Ys4z/Winter-Gear.jpg](https://i.postimg.cc/VLp9Ys4z/Winter-Gear.jpg)

Edit: Just walked through puddles, soaking wet grass, even scooped up some clods of mud accidentally, not a drop came through, works great for me. My hands were also a lot colder than my feet, I need better gloves.
[f6lr7js] (score 1, diepte 0) Check https://d37xhsy3fcg6j6.cloudfront.net/wp-content/uploads/2013/06/1606-Winter-Mocs-Lower-Version2.0.pdf
Remove you insoles and replace them with real wool insoles. Wear a couple of layers of socks (all 100% wool). It's what Native Americans wear in winter. They seem to work up to -40° C according to the above instructions. (The shoes themselves are made of rather thin leather that does not provide a lot of insulation)
[fdg41vk] (score 1, diepte 0) Leguano has a winter boot now:
https://leguanoshoes.com/product/husky/
[f5ybbqt] (score -2, diepte 1) OP asked for minimalist shoes. Lems are by no means minimalist.

