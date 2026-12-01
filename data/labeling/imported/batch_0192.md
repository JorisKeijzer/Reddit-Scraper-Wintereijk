# Label-batch batch_0192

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
Schrijf het resultaat naar `batch_0192.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: u92foh, 5g97m9, 1193jym).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD u92foh ===
SUBREDDIT: r/USPS
DATUM: 2022-04-22  SCORE: 10  REACTIES: 54
TITEL: Feet care
POST (source_id=post):
The title says it all but I have truly failed at keeping my feet right idk if there’s some different socks or maybe I should change them through out the day but the blisters ion my feet are crazy I’ve never had so many I played football for 9 years and and ran track and have never had blisters like this jus looking for some pointers or some knowledge

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i5oy50g] (score 11, diepte 0) Socks that are too loose or if your feet are getting overly wet or sweaty will both cause issues. I personally stick to smartwool or wigwam socks exclusively at work. I haven’t had a single issue with them but they cost a pretty penny too. If your feet are getting too sweaty might want to rethink your shoes to something more breathable.
[i5p5rg9] (score 5, diepte 2) After 5 years of this and being dedicated to the New Balance shoes, once they went off the market, I finally went off script and bought the Nike Air Monarchs. Not gonna look back. Night and day. Went from daily pain to walking on clouds. I do a modified lace-up because I have good arches and these shoes tend to cut off the circulation to my toes if I do the standard left over right.
[i5p0l1i] (score 5, diepte 0) I use Bombas socks and I’ll never go back. I’m not a USPS worker, but I am a preschool teacher and I’m on my feet 12+ a day between work and home life. They’re amazing. Compression socks are also an amazing invention. Make sure your socks - and shoes - fit properly, and replace your shoes preferably every 3-4 months. The insoles will wear out far faster than the outer soles, if you’re anything like me.

Moleskin for now for existing blisters. I DESTROYED my feet at Disney one year to the point that I literally couldn’t stand without sobbing. My sister went to target and came back with that magical, magical, MAGICALLLLLLLL product, and it was like nothing even happened. It even helped relieve the pressure points that caused pain.
[i5p1nt7] (score 4, diepte 2) Foxriver makes really good socks. I wore them all through my enlistment and with the postal service. No issues with blisters. The key is making sure everything fits. Spend the money and the time getting it right and it will pay off. Shoe size is also super important and worth getting fitted. Just my two cents.

Edit. I also but wool socks from Costco. They're cheap and last a looooong time.
[i5oyefk] (score 4, diepte 1) I also had really bad blisters for like the first 4 or 5 months as a CCA.  I basically just wrapped my feet with moleskin and lambs wool everyday and eventually I developed calluses.
[i5ozn28] (score 4, diepte 0) Better fitting shoes?

Tape and band aid the blisters and wear double socks.
[i5p1q35] (score 4, diepte 0) Bombas socks + Hoka Bondi did the trick for me. 12 mile walking route and I was *suffering*
[i5oy9yo] (score 3, diepte 0) I really like Balega socks.
[i5oyy8e] (score 3, diepte 2 OP) Noted 📝
[i5pe17c] (score 3, diepte 0) I sold workwear for two years and with that came having to know about socks. Just like shirts, pure cotton is so goddamn fucking horrible for your skin and it isn’t as good for you as they say it is. It actually also doesn’t breathe as well once it’s wet and it doesn’t dry. Cotton just absorbs. It has no moisture wicking properties. You could go for a smartwool sock but IMO they’re pretty heavy especially if you’re waking a lot. I would simply recommend a cotton poly blend. The polyester wicks moisture and will keep your feet nice and dry. 

Fox river has some good socks. Wouldn’t really recommend carhartt cause they run kinda small.

Just basically anything that isn’t 100% cotton should do it for you. I know some people see polyester as the devil but for the sake of your feet, it will be a blessing. Especially if you’re wearing leather/waterproof boots. Your feet don’t breathe in either, which creates excess moisture and can’t dry effectively when there’s no air. Which is where the moisture wicking comes in.
[i5p4j0p] (score 2, diepte 3) I do it all the time but then again I was a wound care tech and use the right stuff but you are correct still. its better to just cover it up if you can.  Issue here is if it pops on it own from the stress of walking you'll have an even better chance at infection since you cant clean it up right away.
[i5qmqtu] (score 2, diepte 1) Get Band-Aid brand blister bandages.  They are expensive, around a dollar each, but they will stay put, and have extra cushion for blisters.
[i5r4llj] (score 2, diepte 2) I was surprised how well the double sock thing actually worked. I only do it on really rainy days, now that it's starting to heat up my feet are getting sweaty and by the end of 9 hours, I feel like I'm about to get some blisters, but haven't so far (knock on wood).

*Moisture wicking compression socks*!!! I bit the bullet and bought 3 packs of different types of them and they're expensive but absolutely worth it. I'm only buying this type from now on. Brand doesn't seem to matter for me, I've got thicker & taller ones for winter, crew socks and the shorty summer socks. Hiking or athletic sock companies will have these, just check for that. 

The leather shoe is great for winter & rain, but holy crap it's not great for warm weather! Get something more breathable. Gortex stuff often has elements that allow air flow, much moreso than leather. Can't believe this is a postal regulation. Most folks at my station don't wear the postal shoes at all, they're too expensive and not worth it. Spend your allotment on gear and invest some money in good shoes - you can deduct them from your taxes if you keep receipts btw.
[i5p0d9b] (score 2, diepte 0) you need better fitting shoes
[i5qhasv] (score 2, diepte 2) Get a note from your foot doctor so you can wear whatever shoe you need/want. Stay away from cotton socks. I also try to cycle my boots every other day so they can “rest”. Also a boot dryer has saved my life. Lol
[i5p0dqd] (score 2, diepte 0) Blisters? Compeed. Nothing is better, take it from a former Army medic.
[i5p1y5z] (score 2, diepte 1) Gsw? Change socks, drink water. 😉
[i5p0kpk] (score 2, diepte 0) Probably need different shoes if youre getting blisters
[i5p4fxq] (score 2, diepte 2) Yeah I feel that. Insides of my feet, big toes. The Hoka Bondi SRs have traction and a leather look, all black. They are pricey but I doubt management would say anything about them because they’re literally work shoes. I was using moleskin and blister band aids but I think it’s actually better to try to let them breathe when they can. Bombas are also expensive BUT for 5 pairs/$100 I can wash them every few days and have a pair ready for every shift. The merino wool helps keep your feet dry. Expensive but I’d rather fix my feet and be able to work without wanting to blow my head off.

Also forgot to mention Bombas has lifetime warranty. Replacements for any reason (even lost I believe). And Hoka 30 day return, even if you beat them to hell in those 30 days
[i5p1wjm] (score 2, diepte 0) 100% cotton socks. Polyester allows your feet to squirm around too much.
[i5phg88] (score 2, diepte 0) Big fan of bomba and puma ankle socks. I have super sweater feet so ill bring a change of socks if I have to. 

Moleskin is great for covering blisters.
[i5qdvcv] (score 2, diepte 0) I’m testing a pack of Dickies, moisture resistant socks right now. So far so good, but my favorite socks are new balance with arch support. My shoes are Nike air Monarch’s.
[i5oywdf] (score 1, diepte 1 OP) Appreciate it definitely will look into those socks
[i5ri1ec] (score 1, diepte 1) Why do I wear wigwam and smart wool too 😂 They’re definitely good socks, not that cheap shit.
[i5qmno2] (score 1, diepte 2) This. My blisters wouldn’t stop coming so basically just tried everything I could to keep them clean if they burst, went through LOTS of bandaids lol. Now I just have calluses, I can’t remember the last time I got a blister. I haven’t even changed shoes since then!
[i5p15jd] (score 1, diepte 2 OP) Ik have been making my life living hell😭
[i5p3wer] (score 1, diepte 3 OP) Pardon
[i5p0t19] (score 1, diepte 1 OP) Any suggestions I’m open because there jus pushing me to buy the USPS approved shoes
[i5p41lv] (score 1, diepte 2) Get a pair of shoes that fit you. Whatever you're wearing now is either too small too big not wide enough etc
[i5pio9d] (score 1, diepte 2) Trial and error worked for me. Took me 11 different pairs before I found ones that worked for me. 

Many suggest Nike Air Max, but I've been using Sketchers Afterburn
[i5p4m66] (score 1, diepte 2) Suck it up, Buttercup and move on.
[i5p6xh6] (score 1, diepte 3) And "MPH" goes into the medical record.
[i5p0u65] (score 1, diepte 1 OP) Any suggestions I’m open because there jus pushing me to buy the USPS approved shoes
[i5pgj1m] (score 1, diepte 3) This guy is right^^ Nike Air Monarchs are the tits, very  comfortable.
[i5pge4r] (score 1, diepte 2) my office isn't very strict with dress code, i pay outta pocket for these https://www.keenfootwear.com/p/M-PTC-OXFORD.html?dwvar_M-PTC-OXFORD_color=1006980&cgid=mens_footwear_shoes

I got wide feet and the wide toe box did wonders for me, I used to get blisters on the sides of my toes and on the side of my heel.
[i5qb8ie] (score 1, diepte 2) Nike Revolution and New Balance (really any running model) work for me. Make sure they’re not tight in the toes but with no movement in the heel. They both offer wide widths as well.
[i5p400a] (score 1, diepte 1 OP) That’s what I have it’s abt 12miles and rn my life is living hell because of these blisters
[i5pfv4s] (score 1, diepte 3) I’ve had my Bombas over 3 years now. So while expensive… they LAST. They’re still in great shape. I had one develop a hole, they send me two replacements. I can’t speak highly enough about them. Prior, I only liked very thin, low cut socks. I’m a true convert lol
[i5p75v8] (score 1, diepte 0) You have to wrap the toes with cloth tape until they heal.  Once you get a blister you have to keep the toes from rubbing until it's healed.
Yeah go for smart wool, doesn't make your feet sweat apparently.
[i5pecic] (score 1, diepte 0) Get a better fitting shoe or boot. As far as socks I only wear Cotton or Wool. Polyester or acrylic make my feet sweat and in turn get blisters.
[i5pfqud] (score 1, diepte 0) At least keep a pair of the approved ones in your truck, so if you're super jacked up, you can crawl back and switch shoes. 

Because that is the first thing they will take pictures of if there's an issue. 

But, I digress. I would maybe recommend panty hose  under the socks you wear to prevent the sock causing friction against your skin, hence eliminating blisters. 

I can vouch for it, as I rucked 135lbs 15 miles several times a month while in the Army. 
This works. 

And I recommend to the new CCAs, as well. No issues.
[i5ph1mb] (score 1, diepte 0) My feet hurt the first year so much that I tried many products. You get used to it. Eventually you forget about all of the foot products. Feet still hurt but nothing like the first year.
[i5pm9yh] (score 1, diepte 0) Darn Tough socks are great. They are pricey but they do come with a lifetime warranty.
[i5pqdll] (score 1, diepte 0) you can put goldbond in your shoes to help keep the moister down.
[i5pvwse] (score 1, diepte 0) Go to a foot doctor please. A podiatrist can make shoe forms to insert in your shoes and our insurance pays 100% for one set each year. This podiatrist can also recommend good shoes for you to wear. I wear boots  with my inserts so they support my ankles.
[i5q5mep] (score 1, diepte 0) Better socks, and better fitting shoes with insoles. If you have a uniform store near you that does USPS uniforms, go in and try on what they have for shoes. I personally like the Reebok ones.

ETA: If you’re going to use non-uniform shoes get a doctors note and give it to management. Cover yourself.
[i5qazc9] (score 1, diepte 0) Hydrocolloid bandages over your blisters will help. They stay on through multiple showers so leave them on until they start to come off by themselves, then clean your blisters gently and replace until you’re healed. 

I have had one blister in a year, and it was from a wet, loose sock ruffing on the heel of a too-large shoe in heavy rain. Thinner, tighter socks work better if your shoes are loose, and it sounds like your shoes are the problem vs socks because even cotton socks shouldn’t blister if your shoes fit well. 

I’ve tried many shoes - walk around in the store and if they’re properly tied and move at all around your heel, they don’t fit right.
[i5qdxvd] (score 1, diepte 0) I agree with the fox river suggestion.  I personally go with Fox River Outdoor Wick Dry Alturas Ultra-Lightweight Liner Socks with just a more basic sock over it. It helps by wicking the moisture through to the thicker cotton sock, as well as eliminating all the friction between your foot and the nylon sock. Any friction that occurs is between the socks. It took me years of trying different socks to find my current combo, so take your time don't buy too many of one sock until you know it's going to work for you. I tried so many different ones that were comfortable and prevented blisters, but they'd have a hole in about a month.
[i5qea0a] (score 1, diepte 0) The shoes should be those high top black postal shoes.  Keep my feet blister free. Put on some powder before putting on shoes..... Wash feet often
[i5qglk3] (score 1, diepte 0) Soak your feet in Epsom salt at least once a week and then use a scraper to get the dead skin off. Then apply lotion.
[i5qhc0j] (score 1, diepte 0) I can't figure out how to post a picture of my foot bath tub, Suave lotion and scraper. The best part of my day, along with Maxwell House coffee.
[i5s2idk] (score 1, diepte 0) For my money, Adidas sport socks have been incredible. They're a good price, last a long time and don't shift around on my feet like cotton socks do.
[i5tqx1y] (score 1, diepte 0) APTYID socks are the best. Used them on deployments and this job. Get some nice soles for your shoes as well.
[i5p0n4q] (score -6, diepte 1) Pop the blisters and clean them well with antimicrobe soap and sterilize with band aid after. not popping those bitches will just give you hell.

=== THREAD 5g97m9 ===
SUBREDDIT: r/running
DATUM: 2016-12-03  SCORE: 27  REACTIES: 54
TITEL: How to actively cure plantar fasciitis
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[daqg68m] (score 11, diepte 0) I think that several different injuries are classes as pf. I get it from tight calve muscles. I've suffered to varying degrees for a few years now. The way I went about curing it was to avoid road running at all costs. I only trail run now. I make sure to do plenty of calve and soleus stretches after every run. Yoga has really helped to loosen things up. Look up Yoga with Adrienne on YouTube.  She's the least annoying yoga teacher I have found and has a running specific cool down video that leaves your legs feeling great after a run.
[daqhmpu] (score 6, diepte 2) It's an acronym. It's standard for injuries -- you can read about it online.

Rest
Ice
Compression
Elevation

Also my podiatrist said that insoles help but shoes are more important. He told me to go to a running shoe store, tell them I had PF, and have them suggest shoes for me.
[daqgrh9] (score 3, diepte 2) Only one yoga pose helped put an end to PF, Hero's Pose (tucked and untucked). Just do it right and yes its very uncomfortable at first but when you finally start feeling comfortable, PF is gone. 

I understand the frustration with not being able to run the many miles we want, i struggled with PF for two years. 

Hope yours gets better soon.
[daqh4sj] (score 3, diepte 0) I had it for a long time and nothing got rid of it except yoga and good shoes. My podiatrist's nurse took my running shoes and folded them in half. She said that they should not fold anywhere except the toe box. As for yoga, I recommended doing calf and hip stretches. I read that it can also be a hip issue because once those get tight it affects the other muscles in the leg. Now I notice my feet getting tight if my hips are also tight.  

EDIT: Also RICE.
[daqj1oi] (score 3, diepte 1) I don't know if that's good shoe advice for running.
[daqgk7p] (score 2, diepte 1 OP) Thanks for the response
[daqh61r] (score 2, diepte 3) I totally agree with the yoga suggestion, but hero pose is difficult for a yoga beginner. OP, don't kill your knees to save your feet.
[daqgvvy] (score 2, diepte 0) Yeah, mine flares and goes away. Stretch, ice. The day to day maintenance I do is to sleep with my feet hanging off the end of the bed; it's a little weird, but it works.
[daqhi6e] (score 2, diepte 1 OP) Rice....?


And i wont be able to see a podiatrist for atleast 6 months but a doctor was the one who suggested the insoles i currently have
[daqiu7z] (score 2, diepte 0) Copied here from a previous post:

Oh the planty fashits, my old friend and enemy. In my experience, it does not necessarily mean you stop must stop running if you take treatment seriously and have a little pain tolerance. 

Roll the foot and the calf. Ice your heel daily or every other day if it aches or feels inflamed. Avoid walking around barefoot! But what was most effective for me was a Strasburg sock to wear when sleeping (but not too tight). This helps with the morning pain and the first onset of pain when you begin a run.

I have found that rotating these treatments has been effective to keep me running since my PF cropped up last spring. It is sometimes still uncomfortable as I warm up into my first mile, but then no problems. The treatment steps require patience and discipline, but with a little pain tolerance you may be able to push through it and keep running. Best of luck, comrade!
[daqy6ny] (score 2, diepte 2) This guy has the right of it. I was crippled with PF in both feet for some time. Every morning I'd do a standing pike in the shower to stretch the hamstrings, then deep calf drops for the calves, then the hip flexors (this video is great https://www.youtube.com/watch?v=UGEpQ1BRx-4)
There's a few responses talking about not walking barefoot. I disagree. The barefoot hype train wasn't all hype, it just wasn't fully explained. Walking gently about barefoot forces your feet to strengthen and return to the state that they're supposed to be in ie: not constrained by shoes and artificially supported. It helped me greatly
[daqj2sm] (score 1, diepte 1) > Yoga with Adrienne

It's Adriene. [Here's the link](https://www.youtube.com/watch?v=nzCMptGGZt8&list=PLOqJt4kkqujVDQs5281sBqwIAJ99-4PKE).
[daqg72b] (score 1, diepte 0) The pain will go away eventually.

Something I realized about PF is that there is no single cure that works. You got to try all "treatments" till you find out which works for you.

I stopped running for a full year, PF did not go away.
I tried those socks that suppose to keep your feet stretch while you sleep, PF did not go away.
I tried acupuncture, PF did not go away.
I tried all sorts of oral medication, PF did not go away.
I tried taking shots of medication injected straight into my feet, PF did not go away. 
I tried frozen golf balls, PF did not go away.
I tried cold/hot treatments, PF did not go away.

Finally I tried yoga. BLOODY HELL! THAT WORKS!! I am back to running now and PF have not returned in the last 2 years.
[daqgjvt] (score 1, diepte 1 OP) So....any particular yoga?

And so if i keep running and feel pain...what should I do?
[daqgvfz] (score 1, diepte 3 OP) So my question is


How often should i do the yoga?

Should i start off by running 2x a week and keep gradually building my run?


By june i will run 2 miles in 13 minutes, but i want to do it without reinjuring myself, but i dont know the best path to take. What do i do to find the correct path?
[daqh98m] (score 1, diepte 4) Do it whenever you can. Theres not overdose of yoga.

As for how to get back to running, i do not know the answer to that. What happened to me was, PF stopped me running completely for almost 2 years so it was easy to get back without reinjuring myself i guess. I had to start from zero when i started running again.
[daqgyb1] (score 1, diepte 1 OP) Have you ever tried the sock?
[daqj1u1] (score 1, diepte 2) not OP, but assume you are referring to the Straussberg Sock?  I have Achillies Tendonitis and the sock helped me tremendously.  But I personally found that it was poorly designed and uncomfortable.  I made some adjustments to it myself to make it more comfortable, and that helped a lot.  

Recently I ran across [this brace](https://www.amazon.com/gp/product/B0057M3TWC/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1) a few months ago, and like it much better.  

ETA:  also, yoga is awesome too
[daqsxga] (score 1, diepte 3 OP) Yea...people keep mentioning the yoga....ive done it before but didnt......enjoy the "practice" and classes......but if it helps ill do the stretches on my own WITHOUT classes
[daqolj0] (score 1, diepte 2) Yeah, that didn't work for me. I sleep in my stomach, so hanging my feet and having them be at 90 degrees really helps. If you're having a flare, be proactive about stretching and icing for like a week straight.
[daqt4u0] (score 1, diepte 3 OP) Yea...i got specialty shoes before i left (before i had pf so these were just designed for me to run) but i didnt have proper insoles until recently which was part of the problem
[daqhdvd] (score 1, diepte 0) Ouch! I understand your pain. I have PF in one foot. Mine started about 4 months ago. It came out of nowhere. I had to stop running entirely. I started wearing slippers in the house. I started lifting more. I stretched. I did yoga. Everything helped incrementally, but nothing cured it. After 8 weeks, I was bored with lifting and anxious to start running again. Initially, I ran a couple times per week, short distances. The pain was intense for the first 1/2 mile, but diminished with distance. After 2 weeks or so, I started taping my foot with Kinesiology Tape. Wow! That made a BIG difference. (Found a video on YT for correct application.) I've been using the tape consistently for 8 weeks. I've continued to run short distances, 3-4 miles, 3-4 times per week. This week I've noticed that the pain has subsided completely and is truly only soreness now. I'll keep using the tape and running short distances until Im confident I won't relapse. Keep us posted on your progress.
[daqhg7s] (score 1, diepte 1 OP) So ive heard about the tape, i just have a few questions 


So i just wear it before running?


Also my fear is, I DONT WANT TO BECOME DEPENDENT ON IT, meaning I want to get to the point i wont have to wear it. Does wearing it make my body "addicted" to it so ill always have to wear it? Or do i just gradually stop wearing it?
[dar30pg] (score 1, diepte 2) I wear it only when I run. It's too expensive to become dependent. 😉 I'm teasing. You won't become addicted. It's effective because of the stretch of the tape and the appliction technique. I've noticed a significant difference in my heel when I'm wearing the tape. I would not recommend it if I didn't see progress. Honestly, in the last week or so I realized I have 75% less pain than I did 8 weeks ago. I attribute to the tape. But, it could just be the natural progression of recovery.


Get a generic brand roll - CVS and Walgreens both have a generic option. Watch the KT YouTube instruction. Try it out.
[dar3cpy] (score 1, diepte 3 OP) Well thats what im saying...have you or when will you run without it?
[darwebw] (score 1, diepte 4) Not, yet. When I use the last of my current roll, I'll probably run without it a few times and re-assess.
[daqi78x] (score 1, diepte 0) YMMV -- I found the cure to my PF was a combination of rest, foam rolling, calf exercises.
[daqt2sx] (score 1, diepte 1 OP) So....calf exercises as in calf raises with weight?
[daqu3ex] (score 1, diepte 2) Yes. I just did them standing on the steps without additional weight; 10 reps on one leg, 10 on the other. Repeat as often as you are able.
[daqie5e] (score 1, diepte 0) So I had PF and although it didn't affect my running at all I had a fair bit of pain first thing in the morning getting out of bed and heading down the stairs. My GP was fairly dismissive of my complaint and suggested I monitor it for a few months and he would refer me to a physio - because it wasn't stopping me doing things.  I was away on holiday a couple months back and anecdotally it seems that 3 weeks wandering around barefoot on sandy beaches has made a world of difference!
[daqt25k] (score 1, diepte 1 OP) Im in a desert....but not walking barefoot through it
[daqk14a] (score 1, diepte 1) I completely agree with all of these. I also found that rolling my foot over a short piece of 2.5" PVC pipe I had laying around REALLY helped! The foam just did not seem to be getting at it, so once I switched to the hard pipe it finally started working the affected muscle.
[daqt10z] (score 1, diepte 1 OP) See i dont have the morning pain anymore...just sometimes have occasional random pain throughout the day....and if I run too fast
[daqt148] (score 1, diepte 1 OP) See i dont have the morning pain anymore...just sometimes have occasional random pain throughout the day....and if I run too fast
[daqj0fv] (score 1, diepte 0) I'm not suggesting a fix, but I'll tell my story.
I was running 6 miles a day (about 7mph) on a treadmill in ASICs. I decided if I was going to do this every day, I should go get some fancy distance running insoles to protect my knees. They had an arch. As I ran, that arch was pushing up on my arch and I got PF. I had to go to the podiatrist and she gave me prescription insoles that were very flat. They cost $150 apiece.

Like you, I worked back up to some distance. When the insoles and shoes wore out, I didn't want to spend all that money again, so I tried running barefoot on my treadmill. After a couple years, I started running outside barefoot. Then I started running farther (and in the dark, rain etc) and I bought Vibrams. No more problems, lots more distance.
[daqj3b5] (score 1, diepte 0) Keep it stretched out. I cycle too so I started just running a couple days while cycling the rest, helped keep me in shape and keep my feet strong without too much stress. 

I also roll it on a spikey ball occasionally. Just ended my second bout with it.
[daqstyp] (score 1, diepte 1 OP) So....in a separate post i was told seperate cardio from lifting....but i used to always do bike after legs...how should i bike?
[daqjgqi] (score 1, diepte 0) My chiropractor was a godsend for me with PF. First treatment was probably 50% improvement and after about 3 month of going , weekly at first now I go about every 6 weeks there's no pain at all.
[daqssfn] (score 1, diepte 1 OP) I dont have access to nor personally believe in most chiropractors after first hand experience, but i appreciate the response
[daqjqwd] (score 1, diepte 0) I suffered a bit early in the year and eventually found that when I stopped doing the bulk of my mileage in my Salmon sense pro it eased up significantly.  

They're reasonably low (4mm) drop lightweight shoes that for a long time I enjoyed running in but I must have hit about 500 miles in them and suddenly started getting pf. 

Retired those shoes and now do a lot more of my mileage at the moment on road instead of trail and in Adidas adizero 3 (9mm) drop and it's gone away entirely. 

I do think a lot of the time the cause is somehow related to an issue in the calves but I did find some quick fixes in swapping out my day to day training shoes so if you're suffering that might be worth looking at.
[daqsrec] (score 1, diepte 1 OP) Yea i got new insoles and shoes that have been helping, it still hurts randomly
[daqjs0z] (score 1, diepte 0) I developed plantar fasciitis and achilles tendonitis in *both* feet shortly after i started running (via c25k). It took a really annoyingly long time, but eventually it went away completely.
[daqsq8l] (score 1, diepte 1 OP) Did you fully stop running or did you continue running...?
[daqt07j] (score 1, diepte 2) fully stopped. i was under the impression that conventional wisdom said to completely stop until there's no trace of the pain left, so that's what i did. BTW, when I said "annoyingly long time", it was about 2 months, maybe even a little less. If you've been running at all over the past 4 months, that may be why the pain isn't gone yet.
[daqt6t6] (score 1, diepte 3 OP) No, i havent been running in the 4 months just lifting.....im just trying to start running because i have barely any pain its just "tender" occasionally but i have to start running again
[daqk37c] (score 1, diepte 0) Roll your foot on a frozen water bottle every day.
[daqspkj] (score 1, diepte 1 OP) Will a cold water bottle work? I dont have access to a freezer...
[daqspnv] (score 1, diepte 1 OP) Will a cold water bottle work? I dont have access to a freezer...
[daqvpy0] (score 1, diepte 2) The colder the better. The idea being you get your ice and rolling at the same time.
[daqkd0e] (score 1, diepte 0) I had great advice for this, and actually fixed it pretty quickly. Buy some Crocs - or even better buy several pairs. Then you never, ever walk barefoot. Never. Keep your Crocs all over your house. When you get in, remove your outside shoes, and on go the Crocs you keep by the door. Going to the bathroom in the middle of the night? Slip on the Crocs you keep by the bed. Going out into the garden? Slip off your indoor Crocs, and on go the garden Crocs you keep by the back door. Crocs Crocs Crocs. Even when the pain is gone, you follow the Croc regime. Ugly bastard shoes, yes - but so is PF. These things were designed to fix it, and they work.
[daqkodq] (score 1, diepte 0) I've been looking at a book that describes all the fascial connections all over the body. There is one line of fascia that starts on your sacrum (just above your tailbone), runs down your hammies, calves, Achilles, and ends at your toes. You need to stretch that entire line to relieve the tension on the plantar fascia.


Also lol at the Crocs guy. Wtf?
[daqqvfv] (score 1, diepte 1 OP) I mean....i wear crocs at home....but idc how that affects pf
[dar1yhm] (score 1, diepte 3 OP) What about walking around in crocs?

Im not in an area im going to walk barefoot in.....anywhere
[dar2uax] (score 1, diepte 4) No idea about Crocs. You need something that offers the foot the ability to function as if it were barefoot. Something like the Xero line of footwear

=== THREAD 1193jym ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2023-02-22  SCORE: 15  REACTIES: 54
TITEL: Orthotics
POST (source_id=post):
Hello! Long time lurker first time poster. Is anyone here running with orthotics? Specifically for arch support? I recently received a custom pair to fix some arch pain/posterior shin shin splints but they don’t really fit in my current daily trainer. I’ve been doing most of my miles in Hoka Rincons, but the stock insole is so thin that adding this more substantial one makes the shoe too small. I slipped them into my Asics NoosaTri and they fit pretty well… but I hate that shoe haha. 

Mu question is if you’re using orthotics what orthotics are you using and what shoes are you using them in. Also, any best practices for picking shoes to pair with orthotics? 

Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j9l3z8a] (score 30, diepte 0) They are a resource to use while we recover from an injury related to the arch, etc but I would suggest to avoid using them longer term. 

Too long of reliance and parts of your biomechanics atrophy because the arch is doing all the support and work for those parts. It’s good for recovery and support, but we don’t want to become entirely reliant.

IMO, once the pain has settled, slowly wean yourself off of it and reintroduce the arch/tendons/ligaments to work through progressive loading, while listening to your body.

Consider doing a foot/ankle/leg/hip strengthening routine a few times a week to strengthen your chain. Consider doing them barefoot or in shoes without the custom orthotics. There are plenty of good routines for runners for injury prevention and rehab. And go see physio if you can and learn & practice the exercises they give.
[j9ksxzd] (score 15, diepte 2 OP) Oh yea sorry to waste your pixels
[j9kc6cy] (score 9, diepte 0 OP) Why is this getting downvoted lol
[j9kbqwl] (score 7, diepte 0) Yeah, it’s a problem. 

Shoes that fit a higher volume foot tend to work better for orthotics. For shoes that have a “performance fit” snug upper, I will often size up a half size or a width to get a better fit with the orthotic in, and add a heel lock to combat slippage. 

Offhand, the Saucony Triumph does well with my semi-custom flexible orthotics and my rigid RX orthotics with no modifications to size or lacing. The NB 1080 was fine on size but needed a lacing change.
[j9l76gz] (score 7, diepte 1) Best answer here 🙌
[j9lcyun] (score 5, diepte 3) Definitely not going to downvote and I think it is reasonable place to ask these questions. That said, I wonder how much of these foot issues are related to having weak and untrained feet. Like, if I said my legs were tired from running we wouldn’t try to make it easier on my legs with some new technology - We would say that they will get stronger with training. Right or wrong, we take the opposite approach with feet and try to cater to make it easier on them. Cater is being too subtle I think; We are talking about the newest technology for shoes and then talking about custom inserts. We really baby our feet... I am personally skeptical that this is the right approach for most people. Just starting a conversation here, not trying to convert anybody.
[j9n2ibh] (score 5, diepte 1) Foot/ankle doc here. This is really great advice. There’s a good amount of literature out there that supports that long-term orthotic use results in intrinsic muscle atrophy of the foot, resulting in even more reliance on the orthotics. It’s a pretty aggressive cycle that develops. Contrast that with a long-term muscle strengthening program (for free, btw)… Don’t let orthotics become a crutch for you. Instead fix the problem, and the symptoms will follow.
[j9kd2xz] (score 4, diepte 0) Back-of-the-pack runner here... Been wearing orthotics most of my life for heel pain. I wore stiff, high-arched Powerstep insoles in Asics stability shoes for a long time, which was definitely an overcorrection. After substantial foot pain from my first marathon training cycle, I decided to really spend some time finding a shoe/orthotic combo that would give me the best support and mechanics. So I bought a couple different pairs of shoes and 4 different insoles off Amazon, and returned what I didn't like. Landed on the Superfeet Adapt Run insoles in Asics Nimbus, a neutral shoe.

Point being - there's no one-size-fits-all answer. But I think a good rule of thumb, at least, is to not add orthotics to a stability shoe.
[j9kmjmk] (score 3, diepte 1) I agree with everything above; great answer. I wear custom rigid orthotics in all my shoes (athletic and otherwise). Heel lock is key. I have high arches and toe problems in my left foot that, long story short, lead to a hammer toe and pain like Morton’s neuroma. I have found that Newton Motions are the best for both fitting my orthotic and keeping me running (40-55 miles/week). Your mileage will definitely vary, but wanted to add in my experience in case there are any similarities you’re trying to navigate.
[j9l6g25] (score 3, diepte 3) As an utter oversimplification from someone with very high arches, orthotic inserts seem kind of like a crutch that can help with acute issues in the short term, but aren't really necessary or even desired in the long term. I've also had more negative experiences with arch supports than positive ones. Ideally you can address your issues with PT/strength so that you don't need them in the first place.

They also seem to be over-recommended by podiatrists, who tend to optimize for "eliminating complaints of pain" rather than "effective, painless performant running" and IME are not very keyed into running.

Please no one take out your arch supports because of this comment or anything, I'm just a random dumbass spewing my one set of anecdotes.
[j9kkpwk] (score 3, diepte 0) I've been running for a little over 15 years with various distances and speeds. I'm 48
I, 6ft, and now weighing about 165. I've been prescribed custom orthotics through the years that were way too hard and painful depending on who made them and how they were made. I tried numerous OTCs as well. I then developed PF and AT at the beginning of last spring and started to get relief in late November after months of PT, seeing various podiatrists to undergo shockwave and laser therapy, and a chiropractor. I have fallen arches and pronate. A back injury two years ago led to my kinetic chain getting way out of whack and causing major instability that showed itself through the PF I developed. With all that said, there a few things I'm doing as I get into my next HM training block: lots of mobility, stability and strength work for the legs, hips and glute, and I came across two orthotics that work really well for me. The first are a pair of custom orthotics made by a company in Texas called URthotics. They worked with me through each detail to get the right pair. They are a little thick due to the eva cover so they won't fit in your rincons. The second, which I'm using much more frequently, are an OTC pair called treadlabs. You can change top cover yourself and they should fit in your shoes without a problem. I mentioned everything else before because I'm finding that the more I work on my strength, mechanics, stability, etc., the less dependent I am on the orthotics. Hope that helps and good luck.
[j9kqd5z] (score 3, diepte 0) Bring them with you to a specialty running store, the people working there will have a decent idea of high foot volume shoe options and you can try on a bunch of shoes to see what works for you.
[j9kyaih] (score 3, diepte 0) No and I refuse unless it's post surgery or something. I work on strengthening my feet. Running in motion control shoes are just going to cause other issues. I've spent years with chronic injury issues before I realized I need to do away with any orthotics.
[j9kbmg9] (score 2, diepte 0) I’ve been wearing custom ones since I was 4, and I bring them shoe shopping. I wear brooks glycerins and Salomon speedcross
[j9lvbj3] (score 2, diepte 2) Fwiw, there is a strong anti-orthotic bias among serious runners, and with good cause. Many people wear them as someone above said: as a crutch to avoid dealing with certain weaknesses. And some podiatrists are lousy and prescribe them to everyone and then just fiddle with some
Superfeet inserts. BUT, some people do have genuine biomechanical abnormalities that require this kind of treatment. Make sure you know which one is you—it will take some work figuring out.
[j9lmzyt] (score 2, diepte 4 OP) I am not disagreeing with you! I’ve been realizing over the last 6 months (since I got injured lol) how weak my feet, hips and hamstrings are. I’m planning on using the orthotics as sort of a recovery tool and not a permanent solution.
[j9kgjsg] (score 2, diepte 1 OP) That makes sense! Thank you
[j9kneaw] (score 2, diepte 2) I don't really know, different shoes? Also worked with a PT for awhile, I wasn't very balanced/athletic and I think I got alot out of doing some basic PT excercises
[j9lofkl] (score 2, diepte 5) You really need to see a running-focused PT. A good one will give you exercises that are specific to your issues. I’ve got a laundry list at this point (that I don’t do enough of), but they’re mostly quite specific to me. 

Unfortunately this type of PT is rarely covered by insurance, and isn’t cheap. I spent nearly a year not running and trying to work through it with generic treatment, but didn’t really get anywhere until I went to a running specialist.
[j9kgkps] (score 2, diepte 0) i wear custom orthotics in my brooks adrenalines
[j9lw10b] (score 2, diepte 1) I've found over the years that my orthotics fit best in Brooks shoes!
[j9kkqz2] (score 2, diepte 0) My son and I both use orthotics in Asics GT-4000s, and I also rotate in some Brooks Glycerin GTS.
[j9kvld3] (score 2, diepte 0) I have been running with rigid custom orthotics since I was a teenager.  My arches are really high, as in, when my wet foot lands on the bathmat, my footprint is in two separate pieces.

Just bring the orthotics with you when shoe shopping.  If you buy online, be willing to return them.  Racing shoes should be bought 1/2 size up; I have size 8 feet and use an 8.5 in those.

Note that if your orthotics are correcting your stride, you may be able to go from stability sneakers to neutral sneakers.
[j9oyu86] (score 2, diepte 2) I have spent a lot of time in PT strengthening my core, hips, lower legs, and ankles to help support my feet. Hip circles, monster walks with bands, bridging, toe crunches, tibalis anterior exercises. 

I have embraced not wearing any shoes around the house as often as possible, minimalist daily walking shoes with zero drop, and wearing neutral running shoes. 

I also have noticed quite the improvement in strength as I've become an ultrarunner and do a lot more trail running. 

Sometimes doing this requires very slowly changing footwear or gearing activity back and restarting to an extent. For example if you are having some issues at 50mpw with a current stability shoe set up. Try adding some neutral shoes for recovery runs. If you are having issues back off to 20 miles a week and just add mileage as tolerated. 

Force your body to work as it should with controlled exposure to activity and increase it. 

Also make sure you are doing some form of strength training. You would be shocked how much foot problems are due to poor hip strength and poor core strength. Just because the symptoms are in your feet doesn't mean the problem is there.
[j9p92rg] (score 2, diepte 3 OP) Amazing, that’s a great breakdown. So the goal is just to be strong enough to run in a neutral shoe long term?
[j9pcg6l] (score 2, diepte 4) That and avoid injury from biomechanics issues. 

I've gone from very expensive custom fit orthotics to now I wear zero drop minimalist neutral shoes as an ultra runner.
[j9qelfz] (score 2, diepte 6) I would say the neutral part. 

Zero drop is a different thing that I just embraced over time as well. I've gone to zero drop mostly because I'm primarily a trail runner as this point and I've stopped being able to tolerate heel drop on the road while having zero drop on trails.
[j9lnakw] (score 2, diepte 1 OP) Is there a specific program/group of exercises and stretches you’d recommend? I hear the advice all the time to get stronger and more flexible (and I know that’s the right path) but I never get the specifics down
[j9m1bxm] (score 2, diepte 2) I really like Jay Johnson’s SAM days 1-2 (easy and hard), maybe 3 easy day. & I really like doing them barefooted.

Look it up on YouTube as he has a channel for these. Also his pre-run lunge matrix and leg swings. Listen to and understand what they are saying and watch the full videos/demonstrations. Try to imitate and learn those. Be patient. If a certain day is too hard, go back to the others and come back to the harder one in a few weeks.

People here often don’t like the leg swings because they feel like it’s too easy/not doing anything. Initially I was basically in agreement, but I think they are misunderstanding the purpose. 

The purpose for the leg swings is not building strength. It’s both mobility(which some people do realize) and one of the coaches talking on the video talk about this “pumping motion”/idea where you’re basically lubricating the joint and to my understanding you’re warming them up and getting the blood flowing through them. Veins are much better at returning deoxygenated blood to the heart and removing waste products when we move. That’s primarily how it returns. 

Does that make sense? Sorry for long explanation, but we are much more likely to stick to a practice and even to actually see benefits, if we understand the why.

Another couple practices I like to throw in are single, alternate eccentric calf raises (key word eccentric; focus on slow decline) & single leg pistol squats. With pistol squats, focus on the foot tripod, keeping your core and body strong, and breathing.
[j9mqjob] (score 2, diepte 3 OP) Thank you so much for all this info. I’m going to look him up on YouTube tonight!! Great response, really appreciate it
[j9mr06u] (score 2, diepte 4) Take care! I wish you an ideal outcome and journey for this 😊
[j9vh8gi] (score 2, diepte 5 OP) Did the jay johnson programming today before and after my run… the hip stuff was a lot harder than I expected it to be. That probably means it’s worth doing as I’m obviously pretty weak through there. Thanks again!
[j9lncjr] (score 2, diepte 1 OP) Also thank you for your thorough answer! I really appreciate it
[j9m1emv] (score 2, diepte 2) No problem, glad to hear
[j9v4d52] (score 2, diepte 2) Thank you for the validation on my understanding. 

I had a lot of professionals not take the time to tell me nearly any of this (or the opposite sometimes 😒)and had to try to piece it together for myself while experiencing suffering because of not being informed. Caveat: Obviously take what you read online with a large grain of salt
[j9ob0gh] (score 2, diepte 0) I wear custom orthotics with a metatarsal pad to help with a fallen metatarsal arch, otherwise i get burning pain in my toes and ball of foot. I have never really had an issue with them fitting in any of my running shoes across almost all major brands, other than a few pair of super shoes when the factory insoles don’t come out.
[j9vdesa] (score 2, diepte 0) I've been running with Superfeet Black orthotics in neutral shoes for years and am now in the process of weening myself off them. This is the routine I was recommended by a PT for PTT (post tib tendonitis) that I've started back up: [https://www.semanticscholar.org/paper/Efficacy-of-a-progressive-resistance-exercise-to-in-Mickle-Caputi/bf598a832c5f5d1e395d5bf9aeea4f37307a940e/figure/0](https://www.semanticscholar.org/paper/Efficacy-of-a-progressive-resistance-exercise-to-in-Mickle-Caputi/bf598a832c5f5d1e395d5bf9aeea4f37307a940e/figure/0)

Edit: For neutral shoes, I've had luck with the Hoka Mach 4, Puma Velocity Nitro 2 and a few Saucony shoes recently (Kinvara, Endorphin Speed, Guide). I've found anything with a knit or inflexible upper (Adios Pro/Takumi Sen) to be too tight and irritate the top of my foot.
[j9kc5c8] (score 1, diepte 1 OP) Yea I’ve heard good things about the glycerins. I’ll check those out!
[j9kc2zu] (score 1, diepte 1 OP) Thanks for the input. Amazing, I’ll check those out.
[j9ksvjg] (score 1, diepte 2 OP) Thank you! That’s very helpful
[j9kgfa9] (score 1, diepte 0) I had a podiatrist tell me with absolute certainty that I needed orthotics to run without foot pain when I was 20. I got 2 different fittings from him that left me in a ton of pain and were completely useless. So your results may vary
[j9kgm2l] (score 1, diepte 1 OP) How did you get over it?
[j9legg5] (score 1, diepte 4) I am generally skeptical of shoe analysis for this reason. If its comfortable, I wear it.
[j9lnp8e] (score 1, diepte 4 OP) Any specific programming for the exercises and stretches you’d recommend? I agree with you all of this, but what I’ve been doing has only gotten me so far. I’m planning on using the orthotics as a temporary measure to get back to running while I get stronger
[j9mqult] (score 1, diepte 6 OP) Rats. Yea… I’m looking for free resources atm.
[j9o8yqi] (score 1, diepte 1) This. I put custom-made orthotics in my old shoes and they were doing more harm than  good. After some time, I brought the orthotics to a good running store, tried like 10 pairs of shoes,  ran on a treadmill and recorded short videos of me running with each of those, and finally found the 2 pairs that maximised my stability.

Is the combination of orthotics and shoes that will fix your biomechanics so either you buy orthotics based on the shoes that you have (worse option IMHO), or you get custom-made orthotics and **then** buy the shoes that will work best with them.
[j9mqoot] (score 1, diepte 1 OP) What do you do to strengthen your feet? I want strong feet, definitely don’t want to wear orthotics if I don’t need to
[j9pjumb] (score 1, diepte 5 OP) Is the important thing the neutral shoe or the zero drop height? I’m not sure I’ve ever ran in a 0 drop shoe, but both of my current daily trainers (Hoka rincon and ASIC Noosa Tri) are technically “neutral” shoes with a 5mm drop
[j9p9lok] (score 1, diepte 3 OP) Also, any specific recommendation on a neutral running shoe? I don’t think I’ve EVER ran in a truly neutral shoe. But I know that’s kind of broad term and probably gets a little murky when marketing comes into play
[j9qd2hz] (score 1, diepte 4) I have used the Saucony Rides in the past. 

I now wear Altras and Topos. Altra Riveras and Torins are my favs now, but those are zero drop and take some transition as well.
[j9w7c1g] (score 1, diepte 6) Awesome! Great to hear. A little progress is made every time 😊
[j9m7wwp] (score 1, diepte 0) Use custom orthotics.  In my Hoka Rincons.  i take the stock insole out
[j9mqwu8] (score 1, diepte 1 OP) They didn’t fit at all in mine, way too bulky!
[j9kral4] (score -10, diepte 1) A question for the daily thread at best 👎

