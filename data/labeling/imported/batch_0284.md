# Label-batch batch_0284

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
Schrijf het resultaat naar `batch_0284.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 32e743, 5knvb7, 48w78b).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 32e743 ===
SUBREDDIT: r/nursing
DATUM: 2015-04-13  SCORE: 5  REACTIES: 11
TITEL: RN's of Cincinnati, anyone work for Mercy or other large networks?
POST (source_id=post):
Hey there, I'm an RN currently settled in WV with 1 year of rehab and just under  1 year of critical care experience. The bf has procured a job in Covington, KY which means I'll likely be looking at jobs in Cincy. After getting my feet wet at a level 1 trauma center with Magnet certification,  I'd like to (most likely) continue my career growth in critical care with a different patient population. I've got my ACLS, but I'm still just under the mark for my CCRN just yet (I can test starting in June). It looks as if Mercy Health and TriHealth are good options online, but I've come to find that what is stated online isn't quite accurate to the day to day life of the dear RN's.

Anyone work for these hospitals or others in the area? How is it truly? Any incite/advice would be greatly appreciate. My move will likely be in May (hooray for competing with grads), so if in the meantime we talk a good bit and I end up somewhere with an employee referral program, there could be some money in it for you. Hope to hear from you. Go Bengals?...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cqao6ey] (score 5, diepte 0) I am at UCMC right now. It's a large academic center. Many parts of the hospital are a little...underwhelming...but the ICUs are fantastic. Great community of professionals in the ICUs. The hospital doesn't have the worlds best reviews, or outcomes, but you get the regions sickest and most injured patients. 

If you are interested in Peds, Cincinnati Children's is a FANTASTIC place to work. 

I cannot speak for Christ, other than saying the residents that I know there seem to like the hospital system.

I've never heard anything good about Kentucky's St. Elizabeth system. 

Feel free to send me a PM with questions if you have any!
[cqb0a5x] (score 3, diepte 0) I work at Bethesda North which is a part of the TriHealth network. It's located in the suburbs of Cincinnati, so I don't know if that's an option for you but I love it! I think it's a great hospital. There is a lot of flexibility in this hospital and room for growth.
We have great competitive pay and a variety of units (ICU, TCU, tele, med/surg oncology, renal, urology, ortho, rehab, etc). 
I can't speak for other floors or shifts, but the teamwork on my floor is awesome, we get along great. The other main hospital in our network is Good Samaritan, which I have also heard good things about.
I wouldn't recommend Mercy facilities, I did all of my clinical rotations in their facilities and from what I observed it's not the best environment for nurses.
UCMC is ideal for anyone wanting critical care/trauma. Shriners is awesome if you want a burn unit. Children's for peds. There are also a few psych facilities as well (deaconess for example). 
If you have anymore questions feel free to ask!
[cqaifox] (score 2, diepte 0) I'm a PCA and graduating nursing student over at The Christ Hospital Health Network - we're certainly not perfect, but we're a well-respected and popular hospital, for employees and patients alike. There's a brand new spine hospital opening up pretty soon, so you might want to give TCH a look. Just sayin'.
[cqawyll] (score 2, diepte 2) If you apply to CCHMC, keep your eye out for "SRU." It's the hospital float team, and it is a rock solid unit.
[cqaoeog] (score 2, diepte 0) Native Cincinnatian here! I just left University of Cincinnati Medical Center's (UCMC) SICU and ER back in January to move to California. I also worked 4 years at Cincinnati Children's in their ER. The big 3 hospitals are Christ, Good Sam, and UCMC. UCMC is the only level 1 in the area and they have three helicopters serving the area. 

UCMC:
Level 1 trauma, super busy ER, high acuity, we train the Air Force MDs (C-STARS)
Only Level 1 one hour north and two hours all other directions
Tertiary care/safety net hospital - you will see EVERYONE, regardless of insurance status or socioeconomic background
Top ER, ENT, and neuro programs
ICUs: MICU (24 beds), SICU (34), neuro (20), CVICU (12), burns/ENT (10)
Union - see some of the posts regarding unions and their benefits, starting pay is generally less but you have guaranteed raises negotiated in your contract
No pediatrics (Children's is across the street)
Chronic staffing roller coaster
Can be picky about BSN
I LOVED my job in the SICU.

Christ:
I've had a couple friends work there who LOVED it. They're known for treating their staff really well. 
Great cardiac program 
BSN ONLY

Mercy Hospitals:
STAY FAR AWAY
We dreaded transfers from Mercy.

St. Elizabeth:
Hospital network in NKY
Location hit and miss
Transfer all traumas to UCMC

Please feel free to PM me with questions!

Honestly, growing up I resented Cincinnati, but having moved away I've come to realize that it's actually a great town. You have a LOT of options when it comes to jobs, especially not being a new grad. I miss Skyline so much!
[cqapzxn] (score 2, diepte 1 OP) Thanks so much from the great input! I've learned to take shiny corporate websites with a grain of salt from my first job... hence my asking about Mercy. I'll avoid any religious - based institution that isn't the best of the best. 

I've gotten lucky that my current hospital WVUH has a combined SICU/MICU. I've seen almost everything in just my first 11 months... even some cardiac. I am having a hard time deciding which specialty I'd choose if I don't have the option to mix it up!
[cqbgh9q] (score 2, diepte 0) I work for mercy health in grand Rapids and they are under the tri health umbrella.  I think they are a great company to work for.  I used to work for Spectrum health and they were way too corporate and didn't care about their employees.  Although mercy health is a religious institution, they don't expect their employees to be.  It is apart of their core values.  The only thing I don't like about mercy is because they are a religious institution they don't pay for birth control. I can only speak for the Grand Rapids mercy health though.
[cqctzdq] (score 2, diepte 0) I just left Cincinnati. I wasn't working in healthcare while I lived there, but I did volunteer and know people. (It's a Cincinnati thing. You just end up...knowing a lot of people and places. You'll see when you get there.) I volunteered at Good Sam, and it was wonderful. The nurses seemed very happy. They treat their volunteers better than some places treat nurses. I also used a TriHealth doctor, and was always happy with TriHealth services. I spent a little time in the ED at UCMC with the SANE nurses, and I know an RN who works in the ICU. Both left very good impressions, and the nurse told me she was happy with her employer. You could not pay me to go to or send a loved on to a Mercy hospital, and I would go to a Christ hospital very reluctantly. (I can't say I'm a Bengals fan, but Andy Dalton is a nice guy and his kid is *adorable*.)
[cqaq1fh] (score 1, diepte 1 OP) Thanks!!
[cqaq17x] (score 1, diepte 1 OP) Thank you so much! UC is certainly seeming like the place to be for critical care. I did get a minor in child development and family studies, and my senior rotation (in 2012) was in peds... so I may put in an app at children's just for kicks.
[cqcvx4m] (score 1, diepte 1 OP) Good honest opinion. Honestly I'll take a patient's opinion just as highly as a nurse's for where to seek a job. If the nurses are happy but the patient's aren't, that's just as much of a problem as employee dissatisfaction. The best part of the nursing profession is the satisfaction of care. Thanks for the input!

=== THREAD 5knvb7 ===
SUBREDDIT: r/Fitness
DATUM: 2016-12-28  SCORE: 1196  REACTIES: 245
TITEL: Lifting shoes for someone with a collapsed arch?
POST (source_id=post):
I have flat feet with zero arch. That makes the sides of all of my shoes collapse over the sides of the soles when I'm wearing them. 


Any wide lifting shoes that would make it so my arch collapses onto sole instead of the edge of the sole? I have orthotics but they do not fit in shoes that do not have a large, removable insert.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dbpbji6] (score 389, diepte 0) Upvoting because hopefully someone answers
[dbpk0q2] (score 82, diepte 1) Lift barefoot but fix those feet.

You need to get some arch supports to start, will help with some pain and control.

New Balance makes some motion control shoes with roll bars. They are legit shoes and covered by some health plans. They don't look amazing but they will lock your foot in place. I believe Brooks and a few other makers have pretty rigid shoes as well. None are cheap. 

Beyond lifting you need good shoes and you aren't going to really find business shoes, although NB makes a post office version that is slightly dressy and some boots. The arches and shoes are the only thing keeping your foot somewhat safe.

If you are young start working with a doctor now, there are some corrective surgeries to help prevent long term damage. They are painful, pricey, and have around a three month no weight bearing on each foot and have to be done one at a time. The longer you wait the more likely you will need a fusion and some sort of walking aide or chair to get around.

If your feet are truly flat the surgery can help with balance, lifting, stamina, etc. 

Source: My feet are fucked, strengthening them did nothing, literally flat as pancakes, destroyed my cartilage, ligaments, and tendons trying "fixes". Seriously I mean flat feet, wet tile was like ice for me.

http://www.newbalance.com/pd/new-balance-1540v2/M1540-V2.html#color=Black_with_Silver
[dbpehoa] (score 54, diepte 0) I've got flat feet too, along with chronic plantar fasciitis.  My custom orthotics are carved out to create a more natural-looking shape in regular shoes.  Most of it comes from creating a more natural arch and shifting the weight to the outside of the foot.

I do find it more difficult to find slip-on shoes and sandals, mostly because I need to pull the insole out so I can insert my orthotics.  Lots of slip-on shoes and sandals have to have the insole glued in.  Sometimes I can pull it out without a problem, but there are some where the insole needs to be glued in or they slip or come out.
[dbpe1fq] (score 38, diepte 0) Instead of relying on the shoes for flat feet, I am working on strengthing my arches following dr. Jacob harden's routines on his ig page. So far it is helping me a lot.
[dbpmm3m] (score 35, diepte 2) Can flat feet really make that big of a negative impact on your body? I'm 17 and my feet are quite flat, but I've never really had any problems with them at all while doing any sort of  physical activity so far. Would they really impact me so much as to where I'd have trouble walking as I grow older?
[dbpo5ad] (score 34, diepte 3) When you stand (or walk or run), you want your feet, knees and hips to be aligned. Most people with flat feet will have their feet roll inwards, which causes a lot of stress and eventually injury to the knee.

If your feet, knees and hips stay aligned when you walk even if you have no arch, you probably won't have any problems. The podiatrist I saw made my orthotics to fit my arch when my foot isn't bearing weight. If you have barely any arch when not bearing weight on your feet, that's probably just your natural foot shape and it won't cause problems. Of course, if you're concerned, see a professional.

My flat feet caused aching knees but my feet themselves felt fine. It wasn't until I had orthotics and my knees stopped aching that I realised the issues my feet caused. I thought my knees were just painful since they'd hurt for as long as I can remember.
[dbpqfja] (score 29, diepte 4) Physio here. Can agree to most of this. It really depends on your goal. Getting shoes that help maintain your arch with physical pressure will only work as a bandaid and ultimately not change anything. Your best bet is to work on alignment around the ankle, knee, hip and back to bring those arches back to life. 

Most the time (but not always) activating glutes with external rotation "screwing your feet into the floor" can help with this. Flat shoes usually give you a good base to generate this force which is why they are often suggested. 

This is a lengthy topic to talk about but flat feet will generally influence your squat in a negative way increasing risk of injury and decreasing force leading to less efficient lifts. 

There's a physical therapist popular in the states named Kelly Starrett who speaks about this topic in a number of his videos on a website called mwod.com or in his books 'Deskbound' and 'Becoming a Supple Leopard'.
[dbpg3at] (score 23, diepte 0) Have you been to a podiatrist? I think custom orthotics could work in any shoe, including lifting shoes.
[dbpixhb] (score 22, diepte 2) My advice as someone who has had flat feet his whole life (first custom orthotics at age 12, I'm 40 now) is to start to strengthen your feet and eventually wean yourself off of the inserts.  After years of plantar fasciitis and every insert you can think of I started doing yoga (which helped stretch and bring balance to my body) and wearing barefoot running shoes.  Eventually my feet got strong enough to do some backpacking in barefoot shoes.  After that trip where I carried 35+ pounds and had to use every muscle in my feet I was able to play soccer without inserts for the first time in 5 years.  Haven't had to go back since although it takes continued stretching and strengthening exercises.  Good luck.
[dbpicvj] (score 20, diepte 2) I just got a pair of Nike romaleos 2 and they have removable soles. I also have really wide feet and they fit me well!
[dbphefx] (score 20, diepte 1) I want to believe this but I mostly don't think you really have flat feet.
[dbpj8vt] (score 18, diepte 0) I had the exact problem you describe.  I have my theory about what caused it, but I have had it since earliest childhood. Anyway, I crushed the inside walls of my shoes completely flat, they looked terrible. My mom spent all kinds of money on special shoes that I hated, uncomfortable,  and they never did any good. When I was 19 or 20, I took a ballet class, just for fun. Just one dance class my first ever, beginning, of course, and spent an hour at least a day running around on my tippy toes, doing plies, leg stretches, etc. Maybe it was 2 hours, every day, i got into it. And I kid you not, it gave me perfect arches in a few months time. Over the decades since, my arches have fallen a very little, but the flat feet never returned, and I never ever crush the inner walls of my shoes down like I used to do. I also did some ice skating prior to that time, but I wasn't at all an athlete, and I didn't continue with the ballet.  I always thought it was because of the dancing on tippy toes (but not in toe shoes "en pointe").  It occurred to me to google fix flat feet with ballet, and there are a lot of hits. Most say it helps but doesn't cure flat feet, but I promise you, it fixed mine. If you have success with this, i'd love to hear back about it.
[dbpg6ox] (score 17, diepte 2) https://www.instagram.com/p/BHTFdi1gESd/
[dbphq1i] (score 13, diepte 1 OP) I do have a set but they raise my foot too high in most shoes.
[dbphear] (score 13, diepte 0) I don't have flat feet, but could you lift barefoot? Works well for me, I tried lifting shoes for 6 months and barefoot ended up feeling and being better for me.
[dbpmd1t] (score 13, diepte 1) Problem with having really flat feet is that it forces the leg to collapse inwards and puts pressure where there shouldn't be. Makes you go all knock-kneed.
[dbphom7] (score 12, diepte 0) My feet are completely flat. No arch whatsoever. I just use some Adidas Powerlifts and they work beautifully. Never had any pain, no problems with fit, I couldn't be happier.
[dbph97f] (score 11, diepte 0) I have flat feet with plantar fasciitis as well. I recommend Vionic shoes, particularly the slippers. They are expensive but they have saved me. 

I bought the $$$ orthotics but they were very expensive and made things worse. It was really upsetting.
[dbpqmfp] (score 10, diepte 5) I'm a newbie lifter, but I have flat feet. My ankles roll in, people have told me my feet look broken. It's very embarrassing. 

I've noticed that while my other lifts have gone up, I've always struggled hard with my squat- could my feet be to blame? 

I've talked to a couple doctors about my feet and they've just kind of shrugged it off and said that since it's not hurting me it's not a problem.
[dbpljwu] (score 10, diepte 6) Yeah sure. So let's say we're working on your left foot. So, stand on your left foot, straight up, facing forward. Focus on the muscles in your arch helping you balance as you turn your body (like rotate your head+body) best you can 90 degrees to the left, then back to facing straight forward. Repeat until your arches are exhausted. Then do with your other foot.

Edit: ALSO, another great exercise is the one legged deadlift. You can start doing this one without the weights, just focus on the balance.
[dbpk3ik] (score 10, diepte 3) Glad that worked for you, but my work to strengthen mine tore them up faster. Everyone is different, talk to a Doctor, get some xrays, literally see where you stand.
[dbpeowi] (score 9, diepte 1) I'd recommend doing this too, mostly because it helps prevent plantar fasciitis. If I had known about this before I injured my feet, I probably would have never injured them in the first place.  I'd still recommend using custom orthotics while doing intense activities because the beating you can put your feet through. Don't waste your money on those insoles at the store.
[dbpn4uh] (score 8, diepte 3) Yes. It changes the angle of your ankle which you tend to compensate for with your knees, hip, and back. Over time you CAN develop problems with any of them. The feet are the foundation of your stature. 

Totally manageable, but don't ignore it.
[dbpftqz] (score 8, diepte 1) Link please? I could really use this
[dbphp9x] (score 8, diepte 1 OP) I also have inserts so unfortunately I know the struggle.
[dbpjbxb] (score 8, diepte 4) Here's a good one. Stand on one foot, and while balancing yourself twist back and forth in a controlled manner for as many reps as you can. Do this every single day. It helped me a ton in strengthening my arches to fix my shin splints.
[dbpntf6] (score 7, diepte 3) My flat feet caused horrible back problems for over 10 years. Are you on your feet a lot?
[dbproyb] (score 7, diepte 3) Definitely dude. I was 17 with flat feet and no it didn't bother me, as I'm growing older, im 23 now I can see where it affects me when lifting and running. My knees aren't aligned as they should be and when wearing shoes with zero support I can feel my feet and knees getting fatigued
[dbq01xr] (score 7, diepte 4) Having flat feet doesn't mean you can't run fast. Many athletes are flat-footed. It just means you're more prone to bad posture and injuries.
[dbpsyj3] (score 7, diepte 0) My feet are flat from bad genetics. My mom literally walks on her ankles.

I have made huge differences by doing calf raises. I also hurt myself by doing calf raises when I first started them. The lesson was stretch your feet a lot. Also start low weight high rep on those calf raises. I actually have some semblance of an arch now. Nothing amazing by any means, but almost, which is a big improvement.

edit: also do those calf raises barefoot on flat ground, and try to make sure you are activating the inner calf by pushing with your smaller toes on the outside edge of your foot. Strengthening the ligament and muscle that actually creates the arch and pulls your feet outward instead of letting them collapse inward.
[dbphral] (score 6, diepte 1 OP) Brooks shoes with a high stability rating are great. Pricey and ugly, but very comfortable.
[dbpi8jz] (score 6, diepte 1) Those are not lifting shoes.
[dbpk6z6] (score 6, diepte 5) Could you elaborate on "twist back and forth"?
[dbpg6pr] (score 5, diepte 0) Birkenstock makes great insoles that mold to your feet over time. Tons cheaper than custom orthotics and feel amazing. Once your feet get used to the arch support, your feet will be trained to walk properly on the outside edge of your foot and not collapse inwards. If I walk barefoot now I feel the difference in my stride.
[dbpo6lr] (score 5, diepte 0) Sorry I don't answer your question, but...I think that fixing your flat feet should become a major priority. 

I don't know how bad yours are but I had flat feet up until about 22 years old. They affected the way I performed sports and exercises and became a bottleneck in my progression. I managed to fix this and now have much better balance and coordination in my footwork in sports, also less problems with lifting.

Don't view it as something you must live with.

Best exercises for correcting flat feet: 

* Balance on one foot. Different variations like leg in front, leg behind you. Don't wave your hands around to balance! Do it using the muscles in your feet! Focus on them. Develop the mind-muscle connection.
* Single leg deadlift (kettlebell)
* pistol squat
* barefoot running (grass, sand)

when you are standing around waiting for the bus or whatever... try to tense those muscles, raise the arch, experiment.. good luck.
[dbpxv57] (score 4, diepte 3) I'm 27 with very flat feet. I'm starting to develop some serious hip pain, my hip joints frequently pop and Crack, and my knees have been experiencing all of that since I was a child. It's aggravated by my being overweight, but the answer is yes, as you get older, your feet will begin causing problems for your leg joints and maybe even your lower back.
[dbptjui] (score 4, diepte 1) As are mine. I don't have the Powerlifts, but I do have a pair of the Adipower Lifters and I'd assume they are similar.
[dbptxui] (score 3, diepte 3) You will never be able to prevent pronation with shoes. Supportive shoes may help you get by but it is fixing a symptom not the cause. Your foot is an arch, which is a strong structure *if* you push down on it. If you get under the arch and push up, then it falls apart. That's what these shoes are doing. 

To get your arch back, you have to strengthen the feet by doing things barefoot.
[dbq0tiw] (score 3, diepte 5) Based on my experience, doing anything barefoot will help. After about six months of barefoot running, my arches were back. Other good things are yoga, any type of martial art, slacklining, walking, weightlifting, etc. 


When I used to make a footprint like with wet feet on pavement, my whole sole was touching the ground and you could see that my arch was flat. Now my footprints look the way they should where the toes, ball, outer, and heel are touching but the arch is not.
[dbpr3mw] (score 3, diepte 5) Can't upvote this enough. Proper muscle activation and mobility can go a long way to correct flat feet.
[dbpqqb2] (score 3, diepte 3) Yes. Flat feet can weaken ankles, knees, and hips. Lots of torques being created due to unnecessary rotations at the joints.

Too in depth to give an easy reply. But look at hyperpronation and medial rotation of the anterior Tibialis and ankles due to flat feet. Two common problems that can cause a domino affect of injuries.
[dbpt2ip] (score 3, diepte 3) I have extremely flat feet. It was never an issue until just after college when I was working in a gym cafe. Apparently, my right leg is also slightly longer than my left, causing my right leg to lean in to compensate. Standing for 8+ hours a day along with rugby caused a tear in my posterior tibial tendon to the point where I could barely walk without limping. It took me nearly 2 years to recover.
[dbpztpp] (score 3, diepte 4) Same here. I have extremely flat feet, never had any problems. Used to run 10+ miles at least 3 times a week with no pain. Now I'm more into powerlifting and the only problem I've run into is finding a squat  position where I'm comfortable under heavy weights.
[dbpq2bz] (score 3, diepte 2) As a post office employee,  not a soul wears the NB post office shors. We all opt for others. I have bad feet as well and opt for others with the help of my podiatrist
[dbpkjnv] (score 3, diepte 1) Nike are definitely wider than Adidas. 

Source: have used a variety of shows from both companies including lifting shoes, and the Nikes are way fatter. 

I also have flat feet (though I doubt it's anywhere as bad as OP) and use Nike Romaleos without any issue. There are even fatter lifting shoes out there but they cost a ridiculous amount.
[dbpo1pv] (score 3, diepte 2) I have brooks walking shoes and they're seriously the most supportive/best shoe I've had for my fallen arches. They are ugly as sin though.
[dbpj6qr] (score 3, diepte 3) Any recommendations on where to find exercises to build up those muscles? I'm getting my first pair of orthotics soon for my flat feet. It's caused me to have chronic tendonitis and it's seriously limited my workout abilities. I've always wondered if there were ways for me to build up ankle and foot strength to try to combat my problems.
[dbpo1dd] (score 3, diepte 7) We do a lot of single leg stance stiff in our clinic for ankle and knee rehab. The most challenging is the ball toss into a trampoline. Easy way to replicate this would be tennis ball against a wall. While it won't have the weight of the medicine balls we use the tennis ball won't go through drywall.
[dbq0br3] (score 3, diepte 3) > ch helped stretch and bring balance to my body) and wearing barefoot running shoes. Eventually my feet got strong enough to do some backpacking in barefoot shoes. After that trip where I carried 35+ pounds and had to use every muscle in my feet I was able to play soccer without inserts for the first time in 5 years. Haven't had to go back since although it takes continued stretching and strengthening exercises. Good luck.

Interesting I was told by podiatrist I absolutely should never go back to barefoot running shoes (the only shoes i'd ever been able to run in) and not even be barefoot in the house, and get night splints. Source?
[dbpi45q] (score 3, diepte 2) try buying a brand of shoe with an innersole that is easily removable on purchase. New Balance are usually pretty good - I have orthotics and once the original innersole is remove it give the orthotic enough room to make sure by foot isnt to high in the shoe.
[dbptlrr] (score 3, diepte 3) I use orthotics in my Romaleos instead of the insoles the shoes come with, and they fit fine. The shoes are built for insoles.
[dbpkwd6] (score 3, diepte 1) Interestingly, Vionics also work great if you have very high arches (like me). Wearing Vionic slippers around the house instead of going barefoot has really helped my issues with my Achilles tendon (due to my high arches).

I've also noticed feeling better in Vionic shoes compared to using the custom made orthotics I got from my podiatrist. Somehow they're not robust enough to do much.
[dbq2pyi] (score 3, diepte 3) Wow you're right, sorry I totally forgot about the "arch muscle of the foot" that I learned about in anatomy class.  

But I was also talking about how it's a bad idea to "jump into just lifting without shoes" when you have serious foot problems.  That's like a person recovering from shoulder issues going out and overhead pressing 315 lbs.
[dbpmaj7] (score 2, diepte 2) God damn, I've been looking for a pair of trainers to prevent overpronation for so long, and these aren't on the UK webstore :'(
(191 reacties met lagere score weggelaten)

=== THREAD 48w78b ===
SUBREDDIT: r/Fitness
DATUM: 2016-03-04  SCORE: 322  REACTIES: 194
TITEL: Squat: turning feet out or not?
POST (source_id=post):
Hi I've been following stronglifts 5x5 and turning my feet out 30 degrees during squatting. Alan Thrall said to do that too

However, a buddy of mine told me the proper form is with straight feet. There's some proponents to this like Kelly Starret from mobilitywod.com

Im not sure what to believe anymore...and I don't want to squat anymore... I can't think for myself because I'm not an expert on the subject 

I just want to protect myself from injury.

Which is the right way: straight toes or not?

**EDIT**: I want to thank you all for the sound advice and I hope others have benefited from this as much as I have. God bless

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0n49sa] (score 195, diepte 0) Depends on your genetics and shit like how your hips are put together. 

The golden rule is whatever is most comfortable and effective!
[d0n3orf] (score 188, diepte 0) It's fine if they go out as long as your knee tracking is in line with your feet.
[d0naymf] (score 103, diepte 1) With respect, telling someone who knows little of mechanics and /or physiology to do whatever is comfy is poor advice; many people end up with faulty mechanics because their body does whatever to lift a weight and the person identifies that as success.
[d0nct1s] (score 87, diepte 3) When you lower yourself, your knees should be moving forward in the direction your feet are pointing. 

Some people angle their feet out, but their knees go straight forward and straight back. That will fuck you up.
[d0n9w22] (score 86, diepte 2) If only you could have shown him your approval with some sort of comment rating system.
[d0n9auw] (score 84, diepte 0) Go into a third world squat with your body relaxed as if you are going to take a crap in the woods.  Move your feet around until you feel most comfortable.

Boom you just found your ideal squatting position.
[d0n9xk7] (score 55, diepte 1) This is so huge. I was getting back into it and started getting knee pain from the squats. Turns out, my form was all wrong. Now that my knees are in the right place, all is well. Foot position won't matter that much after getting the knees in the right place.
[d0ngaiv] (score 46, diepte 2) > I was struggling with this very problem this morning.

Do you drink enough water? Eat enough fiber? Maybe some mag-citrate to get things going.
[d0ne0gp] (score 41, diepte 1) "what do you mean I'm squatting wrong? This is how I poop."

no but in all seriousness I might try this. I was struggling with this very problem this morning.
[d0nc2nd] (score 38, diepte 2) This is a good point.  I think "do what feels comfortable" often has an implied "as long as it's within to confines of what is still proper form".  Like, you don't want the barbell drifting forward on squats, so if what feels good to you allows that to happen, your shits fucked up.  Along those same lines, there is more than one style of back squatting that allows the bar to travel in a straight path.

Edit: That implied portion doesn't really go without saying when your talking to someone that is just starting to learn the movements.
[d0n4bs4] (score 30, diepte 0) [relevant](http://70sbig.com/blog/2011/12/foot-awareness/)  

tldr; excessive turning out of the foot is compensatory for a number of things including tight hips, poor dorsiflexion, and/or weak arches. Is inefficient mechanically and *possibly* more dangerous over time  

however; the population of people that can painlessly and perfectly squat to depth with neutral feet is laughably low. most people have one or more of the above issues (myself included), or their ideal squat stance is dictated by something morphological like femoral articulation with the acetabulum.  

thus it's okay to point your feet wherever you need to to squat deep without pain and/or losing balance, however it's probably smart to locate whatever possible issue that's responsible for making that adjustment in the first place, and work on it over time.
[d0n7oww] (score 23, diepte 1) this, I think that rule also applies to stance and grip width...
[d0n318p] (score 20, diepte 0) 2 words, body mechanics. Feet angled slightly outwards is definitely fine since everybody's body is built differently. Find the foot position that is most comfortable for you. 

As for Kstar, nobody will ever be as supple as he is, sadly.
[d0ncax4] (score 20, diepte 2) can you clarify what you mean with the knees?
[d0n8s1i] (score 19, diepte 1) Seconded.  For instance, I squat with my heels slighter wider than shoulder width and my toes pointed out.  My GF squats with her heels about shoulder width and her toes straight.  If I tried to squat like her my knees would valgus like a mo fo.
[d0n7eg0] (score 19, diepte 0) >Im not sure what to believe anymore...and I don't want to squat anymore

One thing I have learnt about fitness is that it is absolutely necessary to just close your ears to most sources of information. Pick a couple of reliable sources (for me it was the SS book and Alan Thrall's videos) and follow their advice. There is just too much fitness advice out there, and much of it is conflicting and a lot of it is just outright wrong. Besides, it is more important to be consistent and working hard in the gym than to get everything exactly 100% right. Of course, I would look for advice if something doesn't feel right or if I am not progressing in my lifts, but if things are going well, I would ignore as much advice as I can, for the sake of my sanity.
[d0na3mz] (score 17, diepte 3) I agree completely
[d0nbdpa] (score 17, diepte 4) what this guy said
[d0n5sf2] (score 16, diepte 0) > a buddy of mine told me the proper form is with straight feet

Maybe he confuses squats with deadlifts.  

I'd listen to Allan Thrall. He also says that everyone's squat and deadlift is going to look different, because people are build differently.

If you turn your feet out or have them straight during squats doesn't really matter as long as your knees move in the direction of your feet / don't cave in. However, it seems to be more convenient for most people to turn them slightly out. It also depends on your stance. The wider your stance is, the more your feet should point outwards.
[d0ndnp8] (score 15, diepte 0) Missed the opportunity to properly title this thread: Turn out for squat?
[d0nabgt] (score 13, diepte 4) What this guy said.
[d0ncx5n] (score 12, diepte 4) And it literally contributed nothing, which is why you're getting shit on with downvotes.
[d0n6gd7] (score 10, diepte 0) Keep your feet at an angle that to the greatest extent that allows your knee to track over your foot, instead of caving in or blowing off to the sides.  If, and how much your toes need pointing is, as people are saying, is down to biomechanical factors.

Knees out are perfectly fine. So is feet pointed forward. I googled some examples of people actually performing at an elite level for you: 

* [Ray Williams](https://www.youtube.com/watch?v=H0MWlCz0eOY)
* [Michael Mighton](http://www.prstrengthclub.com/wp-content/uploads/2015/07/885589_10204378205600423_4369438905197712933_o.jpg)
* [Ana Castellain](https://www.youtube.com/watch?v=FRYaUJUJEpU)
* [Marte Elverum](https://www.youtube.com/watch?v=jDt2nf5ok4Q)
* [Stian Walgermo](https://www.youtube.com/watch?v=8K5ebRfSthU)

Notice how there is a fairly big variation in both stance width and how much the toes are pointing out?
[d0nb8tq] (score 9, diepte 3) Right.....which is why we squat differently.
[d0nbtdy] (score 9, diepte 3) You agreed with him but made it sound like you didn't lol
[d0nbsw5] (score 9, diepte 2) I've tried that too and I think it's fine.  I personally feel my method is more consistent and it's easier to coach.
[d0nfmw3] (score 8, diepte 1) This. It's a lot easier to track your knees out than straight forward. Also, make sure your stance is wide enough.
[d0ngjdn] (score 8, diepte 3) Your toes and knees should always point in the same direction.  If you are pointing your toes out the knees should follow
[d0nbdc1] (score 8, diepte 0) > I just want to protect myself from injury.

Then take the time to understand how the body works/moves instead of just listening to what people says.

Both of the things you heard are correct. This is because your knee is a **hinge joint**, as opposed to a ball-and-socket joint like you're shoulder. So, as you squat you want to ensure your quad, shin, and foot remain in line with one another so as not to twist your knee. What happens when you twist a door hinge? It breaks. So will your knee if you're twisting it as you squat.

So, how do you position your feet? Depends how wide your squat stance is. If your feet are right under your pelvic, then you can point your feet forward because your quads and shins will likely be going forward, too. As you widen your stance, you begin pointing your toes out further and further in order to keep your quads, shins, and feet all in line as your squat.

EDIT: [Further reading](http://www.catalystathletics.com/article/113/Proper-Foot-Position-in-the-Squat/) since I'm being down boated
[d0njzzy] (score 7, diepte 4) That is exactly right. I did this for a very long time and developed a muscle imbalance; that is, my medialis developed by themselves and my lateralis are now underdeveloped. I have a well defined "teardrop" and no "outer sweep". I've been fixing my form for a while now and can definitely tell the difference and seeing results. I wish I had proper form from the beginning, it is incredibly important.
[d0nc4m0] (score 7, diepte 2) "Go ahead and load the bar up with a lot of weight and just see what happens. That's your optimum form."
[d0nbkob] (score 7, diepte 1) i hate him so much ;(

https://www.youtube.com/watch?v=46EDDftgFZI

he's just sitting there, in a perfect 3rd world squat, feet straight, back straight, ATG, like it's nothing ;(
[d0niewl] (score 7, diepte 3) Sleeping pills in your coffee helps.
[d0nlmga] (score 6, diepte 6) Proper form really. I make sure my knees follow the line of the toes. It will be a bit weird at first and you'll have to focus on "pushing" your knees out of the way to squat low. 

With that form you'll be as strong as your weaker muscle since all four quads will be working together, so don't lift too heavy and focus on form alone. For instance, today I did 10x10 @ 135 and I got the pump of my life on the lateralis.
[d0nashx] (score 6, diepte 2) She probably has better ankle flexibility than you. I squat the same way you do to compensate for poor mobility
[d0neo42] (score 6, diepte 2) and he's got average to good mobility. if you want to hate yourself and also marvel at the differences in the human body, watch chinese weightlifters perform in the training hall.   

https://www.youtube.com/watch?v=EagASna6Ez8
[d0nbhrw] (score 6, diepte 2) I was being dead serious.  I'm very serious about squats.
[d0nahi0] (score 5, diepte 5) Second this
[d0narkc] (score 5, diepte 6) Bump
[d0njdep] (score 5, diepte 5) Wow, this comment rating thing is certainly ingenious!
[d0nufqa] (score 5, diepte 4) > i refuse to use weightlifting shoes.

dumb but okay.
[d0nbtw9] (score 5, diepte 4) That was addressed in the first sentence of his post.
[d0na1tq] (score 5, diepte 0) The best way I was told to find your feet position is to jump up in the air and the way your feet land is the position you should squat in. Personally, pointing my feet outward helps keep the weight on my heels and stops my knees from buckling inward.
[d0n31tp] (score 4, diepte 0) Turn them out, no question
[d0nl6ue] (score 4, diepte 5) Literally this
[d0nk3su] (score 4, diepte 4) I'm still using the same old pair of Chucks.
[d0n87xl] (score 4, diepte 2) > Deadlifts you definitely do not point your toes at a 30 degree angle

That's exactly what i said. The Recommendation for deadlifts is to point your feet straight forward.
[d0nctri] (score 3, diepte 2) Agree 100%. As someone who's had knee problems in the past, I'm only "comfortable" when my knees and toes are pointing in a similar direction. That's why I leave my toes slightly open.
[d0nkzgm] (score 3, diepte 3) You've also got to take into account that many of the Olympic lifters have optimal dimensions to squat and all of them are squatting with weightlifting shoes.
[d0nb4oy] (score 3, diepte 1) This is perfect, close the thread.
[d0nman2] (score 3, diepte 1) Alan has the best video explanations out there, in my opinion. Helped me so much.
[d0nbp1z] (score 3, diepte 1) even easier: stand up, picture a line in front of you, step onto it and stand up straight how you normally would.  boom--there's your feet position.  your body will always try to keep you in the strongest position possible, but it will also compensate for imbalances, impingements, tightness, soreness, etc.

so, assuming you're not tight or impinged anywhere, the bottom of the squat should also feel most comfortable in that position.  personally, if i don't stretch first, my bottom position will not be ideal due to hip and ankle mobility issues.  i have to do some mobility work for my normal stance to feel comfortable at the bottom.
[d0nr09g] (score 3, diepte 2) I have always been a fan of "do a little jump in place" and where your feet land is your good power position.
[d0ndh1g] (score 3, diepte 1) Eh, I curve my back when I third world squat (it's a part of my stretch routine). My squat stance is much wider.
[d0na7pz] (score 3, diepte 0) I'm pretty sure it is literally impossible to get into deep squat without turning your feet out (if your kneeds are tracking overy your toes lIke they should). Your femur will run into the illiac crest on your hip bone if you don't move your leg bone to the side.
[d0n6aez] (score 2, diepte 1) I'm a big believer in finding what feels right for you, I've been through this with my OHP, my squat, everything - start out with reasonable advice but find what lets you lift without awkwardness or pain or uneven pressure, it will be different for everyone
[d0n3kqw] (score 2, diepte 1) That'd be deadlifts, man.
[d0n3mb4] (score 2, diepte 2) Well I'm a dipshit. 

Haha, still. It doesn't matter. 

As long as your feet stay flat, and no joint paint, it don't matter.
[d0nd1oy] (score 2, diepte 4) thanks.
[d0ndmyj] (score 2, diepte 4) Awesome. Thanks!
[d0nl2n3] (score 2, diepte 5) What are you doing to fix this? Im in the same boat but also have atrophy on lateralis from a surgery so i really need to focus on my sweep.
[d0nmag3] (score 2, diepte 4) This. Just thinking about someone lowering and their knees going lopsided makes me cringe.. probably due to knowing a few people that have gotten knee surgery and aren't doing very well because of it.
[d0ntp2s] (score 2, diepte 5) A guy at my old gym buckled his knees inward while squatting.  I normally let people be but I had say something that time.
[d0nv7co] (score 2, diepte 5) i just did an air squat to see what that guy was talking about and i dont see how anybody would do that with weight on their back. feels terrible
[d0ns8zz] (score 2, diepte 4) Wow, thank you for this. 

I'm never sure if I should try to narrow my stance and angle my feet less, but I just tried it and my knees only track correctly with a wide stance and feet at an angle.
[d0ny91j] (score 2, diepte 4) I squat without shoes on
[d0nawto] (score 2, diepte 2) Men and women's hips are not disposed the same so you shouldn't compare us. They have a wider angle (for birth ofc) so it can change how their posture can be.

But I agree too with the "do what feels comfortable".
[d0ncjf5] (score 2, diepte 2) I have short tendons and can't even bend my legs 90 degrees and keep my heels flat if my feet are straight. To get down that down I have to take a wide stance and have my feet turned out about 45 degrees. It almost looks like I'm [doing a plie](https://www.google.com/search?q=ballet+move+plie&source=lnms&tbm=isch&sa=X&ved=0ahUKEwj0uYKvoKfLAhVR9mMKHejMDLIQ_AUIBygB&biw=1280&bih=899#imgrc=_).
[d0nf1f8] (score 2, diepte 3) Same here. I stand like a duck. So I squat like a duck.
[d0nm87c] (score 2, diepte 4) Yeah, I agree. That's what I was suggesting.
[d0nbukl] (score 2, diepte 1) Exactly. I started off at shoulder width and was having hip impingement pain. I went to a sports medicine doc and figured out that I need to do a pretty wide stance due to how my hips are structured. Everyone is different.
[d0ncwgf] (score 2, diepte 2) I was like, "shit, I can do that"

Tried it.

Can't do it.  Nope.
[d0nj8n2] (score 2, diepte 3) >average

hmm I wonder what the average truly is given how much of the world's population is in China and India
[d0nukxx] (score 2, diepte 6) Weightlifting shoes are a tool used in a sport. Considering them 'cheating' is utterly retarded and thinking that they're performance enhancing in any way is a real stretch of logic. If anything, they're performance *enabling*.  

this is like wanting to play golf but not change clubs ever and go 18 holes with a putter or something.
[d0n5ppm] (score 2, diepte 0) 0. Spend a minute limbering up your posterior chain, hips, adductors, and ankles.
1. Get down into the bottom of your squat.
2. Spread your legs / get your knees out as far as you are able.
3. Rotate your feet until you feel no twisting force at your knee or ankle. 

Most people will end up with their toes pointing out.
[d0ntjqy] (score 2, diepte 1) I stopped going to the gym for this reason:

Some guy would come up and correct my form. OK, I'll try it that way.

A second guy will then come up and correct my form back to the way that I was doing it. And so on.
[d0nby05] (score 2, diepte 3) ^ This guy squats.
[d0ngykz] (score 2, diepte 2) You don't go fully ass to grass when you do a barbell squat like you do when you third world squat, and you stay tight.  I have found that a really wide stance is often just a short term fix for bigger mobility issues.
[d0ns0hm] (score 2, diepte 4) Yes you CAN, but the question is: should you? Way more patellofemoral stressors that will cause wear and tear faster due to high contact area underneath patella - when you can get just about 90 degrees (parallel) and have much less stress/wear and tear underneath your patella with the same positive effect on your quads & glutes
[d0nw5ca] (score 2, diepte 3) Keto helps.

Never trust a keto fart.
(116 reacties met lagere score weggelaten)

