# Label-batch batch_0285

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
Schrijf het resultaat naar `batch_0285.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 3zsgsi, 47cf15, 3y6l9n).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3zsgsi ===
SUBREDDIT: r/Fitness
DATUM: 2016-01-06  SCORE: 473  REACTIES: 182
TITEL: Do anyone else's feet start to tingle/fall asleep when sitting in a 'third world' squat for a long time?
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyoqf43] (score 275, diepte 0) I lived in a country where squatting is common... 15 minutes of squatting is a bit much even for people who've done it all their life. Except slavs. 

edit: to add, our coach would make us squat when he was talking to us. After about 10 minutes everyone started getting fidgety.
[cyowowm] (score 184, diepte 0) PT student here! In that particular position, your knee is in an extreme amount of flexion. There's a large blood vessel (tibial artery) that runs behind your knee and supplies blood to the lower leg. When your knee is flexed that much for that long that artery doesn't get as much blood to your lower legs, hence the tingling! I don't think you're doing anything wrong, hope this sheds some light on the problem for you!

Edit: sorry, it's your popliteal artery, your tibial nerve runs right beside it.
[cyp2qpo] (score 106, diepte 2) You stand up to get something. e.g. more sunflower seeds.
[cyp5g7z] (score 80, diepte 3) That's usually only at the Catholic institutions.
[cyouv94] (score 64, diepte 0) ....thought this was a reference to pooping...and lol'd because my feet are currently tingling from sitting on the toilet reading reddit.

I'm embarrassed, but not enough to NOT exploit potential comment karma.
[cyozpj9] (score 62, diepte 2) [Slavs.](http://i2.kym-cdn.com/photos/images/masonry/000/673/555/4e4.jpg)
[cyoyfcc] (score 53, diepte 1) The tibial nerve is correct. It goes on to innervate the bottom of the foot and is a branch of the sciatic nerve running down the back of your leg. When you're in that squatting position for an extended amount of time, the tibial nerve is being pinched and causes that tingling feeling. Contrary to popular belief, the blood flow isn't going to be blocked from squatting and cause the tingling, there are other alternate routes for the blood to flow to the foot. 

Source: Med student
[cyozj8y] (score 35, diepte 1) What do they do if they want to hang around and sit for more than 10 minutes? Do they stand up and down?
[cyp6ph3] (score 35, diepte 3) Haha, my Georgian friend always joked about squatting, sunflower seeds and Adidas clothes. I thought it's just his wild imagination.
[cyp0zn2] (score 28, diepte 3) Is that the bully's toadie from A Christmas Story?
[cyp2a3r] (score 28, diepte 0) No. Am slav. Can squat indefinitely. It's like chair-without-chair.
[cyp6yew] (score 22, diepte 3) Complaining about kneeling?  Must be Air Force.
[cyova4o] (score 22, diepte 1) Get a squatty potty, bro. Change your life.

Or just get a stepstool. Same thing.
[cyp3z3s] (score 21, diepte 2) Both knees?
[cypadem] (score 17, diepte 4) Penn State is a Catholic school?
[cyoziit] (score 15, diepte 1) Hamstrings are likely the wrong area.  Instead, stretch your calves and your hip flexors.  

For calves, try this one (from a redditor): https://www.youtube.com/watch?v=27hP-Y0ED_8&feature=youtu.be

For hip flexors, do a lunge stretch: http://saveourbones.com/weekend-challenge-the-lunge-stretch/ (you can do the second variation by leaning your back leg against a bench)

It takes time, but a few times a day and you will see progress gradually.  I started out being completely unable to keep my heels on the ground.  A year later, I'm not completely comfortable with it, but I can get in the position and hold for about a minute.  It's not much but it's a huge improvement from where I was before.  Be patient and good luck.
[cyp6h6d] (score 15, diepte 2) Does your wife think your improvements will make a difference?
[cyp37tu] (score 14, diepte 1) In America our coaches make us take a knee.
[cyp0n5w] (score 13, diepte 3) What... The fuck
[cyozuaz] (score 13, diepte 2) /r/slavs_squatting
[cyoznpi] (score 11, diepte 2) It's called the Slavic squat for a reason.
[cyp5nru] (score 11, diepte 3) If its Coach McFondle yeah
[cyp1vbp] (score 11, diepte 3) Possibly, but if the compression was at the level of the gluteal region, you would probably have tingling all down the back of the leg. OP states his tingling is at the soles of his feet, so that leads me to think the compression is happening at the knee or lower
[cyoy27u] (score 11, diepte 0) Is there anybody who went from being categorically unable to do this with heels on the ground and everything to assuming this position comfortably? I just... can't, and I wonder if theres any hope. 

I had a lot of trouble being able to low-bar squat to full depth when I first started lifting and it took some concentrated practice to get to that point. I have no idea how anyone can do an olympic squat; it honestly feels like I don't bend that way. Any advice I've seen seems to take it as a given that people can do this and basically amounts to "just stretch your hamstrings until it's more comfortable bro"
[cyp1cat] (score 10, diepte 4) As a Romanian who has many Russian and Bosnian friends, I can say that our cultures are not too far apart. Though yes, we are technically of Latin descent, not Slavic.
[cyp2tmh] (score 10, diepte 6) From Latin therefor it is a romance language.
[cyoy5s2] (score 10, diepte 1) The sensation is known as paresthesia (paraesthesia if ur in the UK) and is due to NERVE compression (sciatic nerve and its branches specifically) in the context we are discussing not obstruction/decrease in blood flow. Paraesthesias can occur in the setting of chronic peripheral vascular disease, but the concept that a limb tingling/falling asleep is due to cutting off blood flow in the acute setting is not accurate unless we are talking about a blood clot which would be accompanied by excruciating pain
[cyp4rw8] (score 10, diepte 2) I bet the person who discovered the cause of pins and needles really innervated the whole field.
[cyoztl5] (score 9, diepte 2) They also wear track suits a lot. Search squatting Slavs in track suits.

https://www.reddit.com/r/slavs_squatting
[cyp4022] (score 9, diepte 3) If you want, ya.
[cyowqve] (score 9, diepte 1) Nah brah, that's from pushing too much and not eating your veggies ^.^
[cyoxvvu] (score 9, diepte 0) i think u mean a slav squat
[cyp8s4u] (score 7, diepte 0) Sort of. The kind of pants you wear make a difference in how long you can squat for, because the fabric bunches up in the hollow of your knee and compresses nerves or restricts blood flow. The thickness of fabric is key, hence why slavs can squat forever in Adidas tracksuits, while people wearing jeans are gonna have a bad time.
[cyp03px] (score 6, diepte 3) Romanians are Eastern European, and not slavs.
[cypb1ix] (score 6, diepte 4) Nah shoeboxes are for our cum
[cypbaj7] (score 6, diepte 6) I understand that you seem to get off on feeling superior, but there is a good reason I've asked the question - and it's not because I don't understand how to work the google machine.

For those who do shibari (japanese rope bondage), in particular suspension, it's extremely common to lose feeling in restricted body parts. For the most part, rope bottoms (the person being tied) look for obvious symptoms of nerve compression (patches of numbness, particularly due to radial nerve compression in the upper arm - a common placement area for rope). Anyone with symptoms of nerve compression comes out of rope immediately, for obvious reasons. Numbness caused by lack of circulation is treated less seriously.

I was asking because numbness itself doesn't tend to tell us very much, unless it's in areas we know are 'danger spots'. Numbness caused by loss of circulation is common and not generally considered a point of concern - something my doctors have echoed when I've spoken to them after nerve compression incidents.

Is there a particular nerve likely to cause compression when squatting that gives the specific symptoms expressed by the OP? Or is there simply some sort of better indication of circulation loss v nerve compression?

I'm not doubting your knowledge, nor lacking my own. I'm asking because you seem to know things from a perspective I haven't heard.
[cyp93hc] (score 6, diepte 1) Slav here, the only time i won't wear a tracksuit is at funerals or weddings.  

Can confirm.

Edit: now that i think about it, actually i once wore a tracksuit at a funeral...
[cyp9fyf] (score 5, diepte 4) All if it's true.
[cyp7y79] (score 5, diepte 3) From the bottom of my Slavic heart, I truly and genuinely thank you for your role in bringing knowledge of that subreddit into my life.
[cyp1aqm] (score 5, diepte 2) I almost bought into that and then I realized a shoebox would do just fine.  It totally does.
[cyp7o0h] (score 5, diepte 4) You didn't actually answer the question.

What about the symptoms indicates nerve compression as the cause, over loss of circulation?
[cyp8gaf] (score 5, diepte 0) I am a quarter Russian, I've always been able to squat for long periods of time. Get Russian blood. Not from me.
[cypdfjq] (score 4, diepte 4) Little known fact: Slavs dont wear clothes. Their skin is naturally patterned like Adidas jumpsuits
[cypabz4] (score 4, diepte 3) You are incorrect. Slav does not originate from the word slave. It has a completely different root entirely, which is slovos. Kind of an interesting etymology.
[cypbf3r] (score 4, diepte 4) Thanks for correcting me.
[cyp9h2j] (score 4, diepte 4) Shit was the absolute worst. I think that was the only thing I got in trouble for in BMT, because taking a knee on asphault is worse than being throat punched.
[cyp6nqw] (score 4, diepte 2) Tonya Harding?
[cyozkhf] (score 4, diepte 2) You never fully appreciate the squatty potty until you don't have one
[cyp83ue] (score 4, diepte 3) I had to Google image search "squatty potty" because these comments make it sound like y'all are pooping into shoeboxes.

Makes more sense now, lol
[cyp9vh4] (score 4, diepte 4) >Thats the cool part of being a doctor! I see a certain effect and can determine the cause based on experience and other learned information.

To be fair, doctors (humans) are evidently fallible. There's an important distinction between certainty and fact.
[cypasy8] (score 4, diepte 4) Take your foot off the pedal a little bit, fella. If I paraphrase your response, it reads "I KNOW because I'm a doctor and doctors know stuff because we know a lot about stuff and I'm amazing!"

I'm a doctor too. Claiming that alone as your free pass to people believing you in this age diminishes your title.
[cyoy98k] (score 4, diepte 1) So how do residents if areas where this is widely practiced use the position comfortably?
[cyoygjz] (score 4, diepte 2) Practice? / your body adapt
[cyozv0r] (score 4, diepte 1) Yes. I've been squatting in preparation for pregnancy/ birth and I could not for the life of me squat heels down. About 6 months of solid squat practice and I can. And I'm pretty stable.
[cyp1ifl] (score 4, diepte 1) I would highly encourage you to pick this as an achievable goal. About a year ago, I could not comfortably get into a third world squat but somehow felt it's something I should be able to do. So every day, like OP said just try to get down into that position while you're browsing reddit or eating a banana or whatever. 

Even if you can only handle a few seconds at first, you'll be amazed at how quickly that will improve. After awhile, and I won't say how long since it probably depends on a lot of thins, you'll find yourself LOVING hanging out down there. And then you can have the good problem that OP is having where after 15 minutes his feet tingle. Good problem. 

I now do this every morning as I am waking up, really feels like a nice stretch and gets me ready for the day. Plus now it feels like I always have a chair if I need one. 

Good luck buddy, it's worth it.
[cyp3qwf] (score 4, diepte 0) Lately I've had the sneaking suspicion that I'm not a real person, and this thread is proving that theory true.
[cyp3rxo] (score 4, diepte 0) Sorry but... Whats a third world squat? Never heard of this exercise sorry.
[cyozo1w] (score 3, diepte 2) Slavic people... Eastern Europeans
[cyp43sk] (score 3, diepte 6) As another Romanian, no, the language is Latin-based. 

Also, to answer Ienzo, yes some cultural elements have crossed over, but we are fundamentally different than the sea of Slavs that surround our Latin island.
[cyozset] (score 3, diepte 2) Are you really a Choctaw native?
[cyp38ym] (score 3, diepte 3) Whoa! NSFW!
[cyp5yh6] (score 3, diepte 2) They did that to us in military basic training, shits awful
[cyows0c] (score 3, diepte 1) Work those kegels!
[cyoxg9c] (score 3, diepte 2) I second this
[cyp526f] (score 3, diepte 3) I used an amazon box for a while. It was OK but didn't provide enough rigidity, and it slid across the floor. I purchased a legit one because it's something I use every day and why the hell not own something called a "squatty potty"?
[cyouxcu] (score 3, diepte 0) I've only experienced that "feet tingle" when taking a solid shit..
[cyoyp97] (score 3, diepte 2) Adding to this - a common mistake for people performing squats is high degrees of dorsiflexion (bringing shins closer to the top of the foot) which may compress the tibial nerve (a branch of the sciatic nerve)
[cyp15pg] (score 3, diepte 2) another PT student: this is the correct answer. Although the compression of the nerve is likely happening at the posterior hip due to extreme hip flexion putting tension on the gluteals, piriformis, etc.
[cyp2rau] (score 3, diepte 4) Good point!
[cyp0hdq] (score 3, diepte 2) Same kind of mechanism, when you sit on the toilet you compress your sciatic nerve. Sit there long enough you start getting numbness and tingling in your legs.
[cyp7n95] (score 3, diepte 4) www.squattypotty.com
[cyp4j30] (score 3, diepte 1 OP) Thank you! I did not expect this thread to blow up as it has and sifting through some of these responses has been a little overwhelming lol. This is clear and helpful
[cypan05] (score 3, diepte 2) That's orthostatic hypotension. Drink more water. It's not considered serious unless it's sudden in onset or you actually start fainting.
[cyopjwi] (score 2, diepte 0) If you're just sitting in a squat it's not bad I think it's just like your feet are falling asleep like RiggerJigger said.  The 'third world' squat, which I think is another name for Olympic style squats, is a completely natural motion.  

I think what you're experiencing is roughly equivalent to leaning on your arm too long and feeling pins and needles
[cyp2ewo] (score 2, diepte 5) Is Romanian a Slavic language though? Not sure.
[cyp2g7z] (score 2, diepte 6) I'm glad this comment is here
[cyp4fsv] (score 2, diepte 7) Thank you! TIL
[cyp38ls] (score 2, diepte 4) Indeed. The fuck.
[cyp48lb] (score 2, diepte 3) One knee
[cypbgxu] (score 2, diepte 4) I was an infantryman in the Army. Taking a knee sucks. I would have much rather had to sit in a squat
(101 reacties met lagere score weggelaten)

=== THREAD 47cf15 ===
SUBREDDIT: r/Fitness
DATUM: 2016-02-24  SCORE: 87  REACTIES: 106
TITEL: Bench press but with feet on the bench?
POST (source_id=post):
I see a few people do this. 

Is there an advantage to do this? Does it focus the weight on the upper body more? Is it nonsense? Should I try it?

EDIT: Thank you everyone! It seems that the consensus is that it's an isolation move for the upper body and core to stabilize the weight without the legs. I'm still a beginner, so I'll keep benching with my legs on the floor, and consider trying this out when I get to the stage where I need to isolate my upper body. I'm only benching 50KGs atm. Haha. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0bvdw4] (score 114, diepte 0) if you don't use your feet, you can't use leg drive. if you can't use leg drive your pecs have to do more work.

i think it is a reasonable bench press variation but from experience I'd say most of the "gym bros" have no clue why they are doing feet up bench.
[d0bxess] (score 45, diepte 0) Natty 435 bencher here with 6.5" wrists @215lbs. I use this benching method frequently and it does in fact help. 

After about 275lbs on bench, it all becomes about stability. If you have not built up shoulder and core stability, you cannot keep the weight in the plain of motion required to actually press it. That being said, you can have someone who can press well over 400 on a good smith press machine, but cannot even come close to touching 315 on barbell bench because he cannot stabilize it well enough to bench it properly. The smith press is completely stabilizing it, so now all he has to do is press. 

Pressing without feet does a few things, but most importantly it engages your core, shoulder, and chest stability muscles more than standard bench. Your legs not only help drive the weight and a tight form, but they also are the foundation of stability for the press. The wider the legs of a table are, the harder it is to flip over. Same with your bench set up. 

TL;DR: There are many stability muscles in your core, shoulders, and chest, that are used during bench; benching without feet works these particular muscles much much more than standard bench. You will want to *supplement* your chest workout with this exercise if you are having trouble stabilizing the weight you are benching.
[d0bwcmc] (score 39, diepte 1) That is the first explanation of this I have seen that makes even a little sense, but you're probably right about the fact that most people have no idea why they do it.
[d0c9oa4] (score 34, diepte 5) Not really though..
[d0bymf5] (score 20, diepte 2) it gives you and idea of his frame size. IIRC, 6.5 inch wrists are on the smaller size, so it makes the bench that much more impressive.
[d0bz496] (score 18, diepte 3) I use it as an accessory to build up the pecs and anterior delts, usually 3-4 sets of 6-8 reps a week. BUT here's the kicker, because you lose most of the protective effect of a solid base and proper arch the weight used is drastically reduced.

Generally use 330-375lbs with a max bench of 530lbs ~62%-70%
[d0bv9sd] (score 17, diepte 0) I've generally assumed that people do it because they don't like being stable and prefer to engage their core more to prevent themselves from rolling off the bench, but I don't actually know.
[d0bvewh] (score 15, diepte 1) Arching is proper form.
[d0cb354] (score 13, diepte 5) "2+2=4"

"Source please" -redditor
[d0bx5bp] (score 12, diepte 2) This is the reasoning why people do it for sure. But real power  lifters don't use it that often or at all. Maybe a body building type thing? But I'm not sure
[d0c1tsk] (score 12, diepte 2) Wrist size is often used in calculating genetic potential.
[d0capq1] (score 9, diepte 3) Try landing the bar lower on your torso, then try lowering the bar toward your shoulders.  Different motions require different activation, no matter how small.  No source required, just common sense.
[d0bxpkn] (score 9, diepte 1) I don't see what your wrist size has to do with this?
[d0cbbv2] (score 7, diepte 1) While the first part of this sentence is true, the second part is not true unless you're bouncing off the chest, which no properly trained lifter is going to do.

The leg drive prevents you from losing the arch in your back as you reach the turnaround point, aka the part where the bar touches your gym shirt, but it should actually forces your pecs to momentarily work harder by recruiting more fibers via an enhanced stretch reflex.

This is obviously not true if you're making serious bar-chest contact during the leg drive, but you shouldn't be doing that anyways.

If anything, the legs up forces a fairly flat spine, which will reduce the range of motion for a lot of people but will also load the muscles from a different angle thus forcing a different distribution of loading. 

It also removes your primary stabilization, which is why a lot of people say it is dangerous to put your legs up. If anything bumps the bar, you're going with it right off the bench.

Having said that, because removing leg drive does weaken you a bit people tend to use lighter weights and higher reps, and a lot of people like the way it feels.

You can get basically the same recruitment with heavier weights by using a normal feet down and arched back flat bench form on a 5-20 degree incline. The angle you need will depend on what makes your sternum more-or-less parallel with the ground.
[d0c722n] (score 6, diepte 4) I use it because it makes me look cool as hell
[d0bzc0w] (score 6, diepte 3) Josh Hancott, Layne Norton and Brett Gibbs all use this as a variation and they're all pretty successful powerlifters. They just keep it pretty light.
[d0cqbjr] (score 5, diepte 4) You bench 375 with your feet off the ground?

WHY DO I HAVE SUCH A POVERTY BENCH!?
[d0cqcst] (score 5, diepte 2) You know what else makes the pecs work harder?  Lifting more weight.
[d0c71sm] (score 5, diepte 4) With a tape measure. 6.5 is kind of small, but the average wrist size is 7-8 inches.
[d0c7mij] (score 5, diepte 6) Here's one: http://ajcn.nutrition.org/content/75/6/1012.long

and another: http://www.ncbi.nlm.nih.gov/pubmed/8450591 that are kind of related. 

This article is really helpful as well: http://www.strengtheory.com/your-drug-free-muscle-and-strength-potential-part-1/
[d0c7xuu] (score 3, diepte 1) You will engage your core much more by using leg drive and therefore lifting heavier weight.
[d0c98uq] (score 3, diepte 2) wouldn't "leg drive" indicate leg use instead of core?
[d0byurc] (score 3, diepte 3) My powerlifting coach has me doing it
[d0c2kvn] (score 3, diepte 3) Apparently Greg Nuckols benches that way in training fairly often.
[d0caxlu] (score 3, diepte 4) It's no different than adjusting your stance when squating. I'm not sure why this is confusing to anyone
[d0cmpdy] (score 3, diepte 3) Go on...
[d0cjlvj] (score 3, diepte 3) It can be, I never said it's less for everyone, but a lot of people actually transfer the motion to a different component of the shoulder joint and end up setting themselves for problems down the road.

It doesn't have to be that way, but it often is that way. Being careful to really control the lift and only use the ROM that you can control properly avoids that problem.

As long as you feel good and there aren't any shoulder problems popping up, and you aren't rolling the shoulders at the bottom, you shouldn't have any problems.

I always preferred the slight incline, even though you can't do that with every bench, because I didn't like how my shoulders felt with the feet up. I was also on a ship most of the time, and you basically have to be suicidal to do that on a moving platform lol :)

Totally agree about the set up, but the leg drive is a part of that and helps keep things tight and stable on the bench... regardless of what your mind tells you or what it feels like it's doing, you can look at the body structure and watch on video and see the difference. It's nothing more than part of effectively bracing during the reversal of momentum to maximize overall power and efficiency.
[d0cip3v] (score 3, diepte 2) > which will **reduce the range of motion** for a lot of people 

you mean increase the range of motion...
[d0c5qm0] (score 3, diepte 1) > Natty 435 bencher here with 6.5" wrists @215lbs.   

Damn.  There goes my excuse!  I have 7" wrists and small forearms and always blame them for my sucky bench.  Very nice!
[d0c3g9l] (score 3, diepte 0) First of all, there is something to it since u have more core engagement due to the lack of your legs stabilising your body.
Since the benchpress is supposed to be an exercise for your whole body working as a a chain, lifting the legs takes away the chain aspects. You have nothing to push against and cannot create an arch or tension that gives you an advantageous and stable position.

It does not focus the weight on the upper body, but will let you bench far less than you could with proper technique. Thus the stimulus for strength gains will be limited to be under the treshold of your normal bench.

It can help you to train your core, but if you want to train your core, do core exercises, not a benchpress.

A Legitimate reason to do a benchpress with you legs on the bench or even raised could be an injury of the lower back and legs which prohibits tension and compression.

If you really want to work on your ability to stabilize your shoulder girdle and core during the benchpress you can do that with lower weight and dumbbells. 

I am proud to help you out with a nice drawing of an exercise that is far more beneficial. [Imgur](http://i.imgur.com/VR02oHn.png?1)
A one armed Dumbbell press with only a part of your body on the bench. You core will be engaged as fuck and i recommend to use quite a light weight to start with. It also helps to see and adress imbalances in form and development.
[d0c2p4v] (score 2, diepte 2) I kinda thought people doing this would intuitively know this, because it's way harder to bench without your legs than it is with them.
[d0c2ihr] (score 2, diepte 1) I love putting my feet up. Anything you can do to make the pecs work harder is a good thing. Adjusting where the bar lands on pecs can affect how the pecs engage by decreasing or increasing the activation of the delts and triceps also
[d0kou1v] (score 2, diepte 5) Allopathic, but you guys can probably guess that I have a more multidisciplinary approach to medicine, health, and pretty much everything, than my classmates.
[d0cjckp] (score 2, diepte 3) Well, it depends. A lot of people end up rolling the shoulders around when they do this, and that's not increasing glenohumeral motion but rather scapulothoracic motion, and that is a problem because it sets up anterior impingements.

Some people don't do that, but I see it a lot. The thicker your chest is, and the bigger your thoracic arch, the less likely it is to happen.

You're right though, some people have such a big arch that they will definitely gain ROM in the glenohumeral joint as well. As long as their shoulderblades stay properly set and they don't feel uncomfortable this shouldn't be a problem, but that's tough to do when you don't use leg drive, especially as you get stronger (seems paradoxical, right?) because the stronger you are the more weight you use, and that weight is below the scapula  for at least the bottom half of the ROM when you bench correctly. That actually ends up reducing the scapular pressure against the bench and encourages the anterior tilt movement that I described as "rolling the shoulders around."
[d0cs4fe] (score 2, diepte 1) It also keeps your lower back in a more neutral position, I did this for a while when I was having back issues due to a weak core.
[d0bvekn] (score 2, diepte 0) I am sure there are some benefits. Not for training maximally though.
[d0c1czb] (score 2, diepte 1) This guy knows what hes talking about, listen to him.
[d0clgnn] (score 2, diepte 2) Hmm. No idea why I got downvoted. Maybe I didn't express myself clearly? Nothing wrong with arching! That's the proper way to go about it.

Feet planted on the floor, butt planted on the bench, slight arch in the back, shoulder blades contracted, arms a little past shoulder width—the guideline being that when the bar hits your upper abdomen/lower chest your arms should be pretty much perpendicular to the floor—, wrists relatively straight and unrack. At least that's the way I was taught.

I just mentioned it because I usually see people benching completely flat against the support bench.
[d0c0n9g] (score 2, diepte 0) I personally began doing a slight variation of it (legs completely off the bench) as I was recovering from ACL surgery but  still wanted to bench (not allowed to use legs). I still do it for my warmup sets at lighter weights, but when I get to the heavier working weights I put my legs on the ground now to take advantage of leg drive.
[d0cs238] (score 2, diepte 1 OP) Would you go as far and say...

"Weightlifting coaches HATE this trick!"
[d0ca15d] (score 1, diepte 3) The origin of the abdominals is on the pelvis.

When strength training on bench I feel like I'm benching with my abs. It's pretty intense, definitely could never get close to that with my feet in the air.
[d0bvidi] (score 1, diepte 2) I've edited.
[d0bwcfi] (score 1, diepte 2) True, but some of us have some persistent back tightness/soreness from arching for years.  I do my accessory bench work with feet up to limit strain on my lower back.  My guess is some other people do too.
[d0bvg1w] (score 1, diepte 1) arching is definitely no reason for improper form if you can stay tight during your set
[d0bvi9h] (score 1, diepte 2) I've edited.
[d0byz2b] (score 1, diepte 4) Well he would definitely know more than me haha. I'm just going by the competitors I know from my gym, but I train oly lifts and rarely bench so I won't argue that's for sure.
[d0d4ihz] (score 1, diepte 5) It's just used because of what my weak points are (actual pressing strength). I get quite a lot of weight out of the traditional bench technique (arched back, leg drive, etc)
[d0d2l4u] (score 1, diepte 5) You don't (I assume).  He just has an amazing bench press.
[d0c2mg7] (score 1, diepte 3) Benching is a full-body exercise, and one that does use quite a bit of leg power; my hamstrings sometimes cramp if I'm going for near-max efforts.

Taking the legs away forces your lats and delts to work harder to stabilize the weight and your pecs to push harder to get the weight up. It's more of an isolation exercise.
[d0c73u4] (score 1, diepte 3) It's a [Vince Gironda](http://chestsculpting.com/the-neck-press/) idea. It's really worked for me though. When you think about it the basic press is the clean and press. The bench press is a variation. How to you increase your bench? You work tris, delts, pec, and so on. You essentially turn the bench press into an isolation exercise doing this.
[d0crq2r] (score 1, diepte 3) This is true, but not if you are compensating by engaging the triceps or delts more. More weight is great, but the form has to be targeted to the pecs. I would suggest that lots of people only work their pecs directly through isolation exercises because their bench press focuses too much on other muscles.
[d0ct6b5] (score 1, diepte 5) I totally agree
[d0c70y6] (score 1, diepte 1) I've also found that for many beginners it's a lot easier for them to get the type of arch in their back that is critical to good bench form when they start off with feet on the bench.
[d0cehuy] (score 1, diepte 2) Thanks for you in depth reply. When I'm doing feet up bench press i always notice that the range of motion for me and my powerlifting colleagues is greater than the rom with the arch, especially from the bottom position. 

Bouncing is a no-go even for touch'n'go bench. As for the sinking in I see the problem mostly in the setup; when your tight enough the stopping at the turnaround point usually isn't a big deal.

I do a variation of feet up bench, 3 ct pause bench, wide grip bench to get stronger from the chest, ie strengthening the pecs while having almost the same movement pattern as in my competition lift.
[d0kid6k] (score 1, diepte 4) my question comes out of nowhere...are you going to Allopathic or Osteopathic branch of med school? just curious
[d0kuluu] (score 1, diepte 6) yep and it's awesome, I mean you're :-D 

I too am interested in Kinesiology/Exercise Science -->Osteopathic medicine --> Psychiatry or Neurology
[d0ci5nu] (score 1, diepte 1) Not hard to logic out the reason, I thought it removed Leg drive the first time I saw it but IMO it's not that great, Leg drive just helps you bench more and uses other muscles, as if the legs can ever get enough exercise.
[d0cinn1] (score 1, diepte 1) I wouldn't say most people don't know this, it's fairly obvious when you start the movement.  You're  FORCED to engage your core and pecs more
[d0csmcq] (score 1, diepte 1) http://m.youtube.com/watch?v=JVBUgvsMNtk

Unless you're a powerlifter, your main focus should be to use leg drive for tightness, not to reduce pec work.
[d0cznmo] (score 1, diepte 1) Got to do leg lifts while benching. It's fun stuff. People look at you line you're crazy.
[d0c7ed3] (score 1, diepte 5) Hmmm... that's interesting, do you happen to know what I could Google or a link to see the studies on how this affects your lifting. I am stronger than most and have a larger wrist so I would be open to taking a look at that study.
[d0bzys9] (score 1, diepte 0) There's probably people who use it as a proper variation to the standard bench press, but more often I tend to see people do it when their feet can't reach the floor, which is probably a bad idea. It's better to just put plates under your feet so you can plant them firmly.

But then again, I was taught to arch during the bench and all that.
[d0cdn3n] (score 1, diepte 1) What's wrong with an arch? Or have I misunderstood?
[d0d3tgq] (score 1, diepte 3) This is spot on. For the record, I didn't downvote you, just asked a question 😉
[d0c268e] (score 1, diepte 0) I was recommended I do this by my chiropractor for my back. As I understand it, putting feet on the ground puts unnecessary strain on certain muscles in one's back. Granted, my lower back (L5 vertebrae area) is pretty fubar.
[d0c2gzx] (score 1, diepte 0) I saw someone tip over sideways while doing this once.

If you're thinking of doing this, just watch your balance.
[d0c3bc3] (score 1, diepte 0) If you're using dumbbells in this position, it takes any leg drive out of the equation. Doing so causes the body to utilize more of the pectoral muscle throughout the range of the exercise. 

If your goal is chest development, I would give it a try....although not with a barbell.
[d0rsbl6] (score 1, diepte 1) Detailed and well reasoned advice. Kudos!
[d0c3mg7] (score 1, diepte 0) I do the feet up, almost like a crunch type position, and i feel like it works my chest more. You can also do then straight out ( like you would on leg raises) and it works your abs pretty well.
[d0c4cio] (score 1, diepte 0) It teaches you to have a consistent bar path and more control over the bar in general.
[d0c4h56] (score 1, diepte 0) Feet on bench shorten the hip flexor and allow the abdominal muscles to maintain stronger flexion, this can help keep the lumbar reinforced. This is a good way to secure an otherwise arched spine for better isolation of the chest on a flat bench. *competition lifts are a completely different story, please don't confuse competition and conventional* if you want to do some homework research "anterior functional chain" I'm too lazy to look it up since I'm on my phone.
[d0c8h1r] (score 1, diepte 0) I put my feet up on the bench because it stops me from arching my back so much.
[d0c94ca] (score 1, diepte 2) its fine to arch, but i do it too far
[d0c9kif] (score 1, diepte 0) It is the same as running with your eyes closed,  yes, technically it is more difficult but it doesn't have real benefit.
(31 reacties met lagere score weggelaten)

=== THREAD 3y6l9n ===
SUBREDDIT: r/Fitness
DATUM: 2015-12-25  SCORE: 94  REACTIES: 76
TITEL: What are some "hacks" for keeping your legs feeling fresh for squats after a long day of being on you feet?
POST (source_id=post):
I'm tired of planning on going to the gym after work, only to find out that my feet and legs feel like garbage at the end of a 12-hour shift. Aside from better shoes, what other kinds of things can be done to ensure that I don't miss a lifting day because I don't have the energy to complete it?

I want to do squats, damnit!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyaz4p2] (score 89, diepte 0) Try faking an injury and go to work in a wheelchair
[cyaylpx] (score 69, diepte 0) This is why pre workouts were created.  

Mix, chug, and feel like a God for 1 hour.
[cyb3fq8] (score 66, diepte 3) The shake giveth, the shake taketh away. Alas
[cyaz0pk] (score 40, diepte 1) Can confirm, am a God.
[cyb1mlm] (score 30, diepte 0) Just time there, your legs will get used to being on your feet all the time. Dont skip workouts, thats part of the conditioning for your legs.  

Source - 3 years of 70 hour work weeks, all physical labor, constantly on my feet, still lifted 4-5 times a week after work. It gets easier
[cyb3ex3] (score 20, diepte 2 OP) But only for 1 hour
[cyay5hv] (score 17, diepte 0) When I'm on break from any walking, I take my shoes off, and roll a tennis ball under my feet when I'm sitting on a chair. It stretches the tendons in the feet, and helps prevent plantar fasciaitis (which hurts like a bitch). Also where possible, stretch your legs as you would for a warm up, but not as intense.

My legs feel better afterwards and allow me to keep going.

My experience is not from being on my feet all day but from learning to walk again after a horrible accident. The same principle applies.
[cyb06ts] (score 14, diepte 1 OP) I'd like to be able to sleep after the workout
[cyb5ei3] (score 10, diepte 2) Stimulant-free preworkouts!
BSN has a great one
[cyb5eyl] (score 7, diepte 0) Foam roll
[cybam74] (score 6, diepte 4 OP) So.. be a really shitty God for a long time. Got it.
[cyb0o0o] (score 4, diepte 2) Find one with a lower caffeine content.
[cyb6wpz] (score 4, diepte 1) Ice bath
[cyb1fj2] (score 4, diepte 0) Invest in a higher caliber of shoes and keep moving if you can. 12 hours of walking around isn't nearly as bad as standing still for 12 hours.
[cyb9mjw] (score 3, diepte 2) Just learn to sleep standing up and then you don't even need to do the squats.
[cyazkv4] (score 3, diepte 0) Are you able to lift before work?
[cyb5sml] (score 3, diepte 1) 100% this! I foam roll religiously for 15 minutes after every work out and I cannot emphasize the amount of benefits there are to this. I do legs 3 times a week with some form of squat worked into each day, and the foam rolling enables me to do this.
[cyblrw5] (score 3, diepte 1) No, *everything* must be a hack or <something>porn.
[cyb8ovx] (score 3, diepte 1 OP) No... I can't.

My gym doesn't open that early. The closest one that does is too far away.
[cyay44a] (score 2, diepte 0) Squat on the weekend?
[cyb07az] (score 2, diepte 1 OP) Well it's more than just my feet. I do the same thing with a rolling pin. My legs are the main thing that's exhausted.
[cyb8fjv] (score 2, diepte 2) Trust me. Take care of the feet as I said, and the leg stretches as I said, your legs will feel better.
[cyb79es] (score 2, diepte 1) Try a lacrosse ball, even better than the tennis ball.
[cyb9jss] (score 2, diepte 3) Lacrosse ball=sweet, sweet pain

Similar size, but hard and sticky/tacky (rubber)
[cyb8fro] (score 2, diepte 2) Learn something new every day
[cybrawr] (score 2, diepte 2) Keep doing it, it'll get better. Your feet need to get used to it. They've probably never been stretched like that before.
[cybfbr4] (score 2, diepte 1) Preworkouts have no effect on me D; I cant feel any difference after drinking it. I mean I am always motivated but no change on the mood.

Or feeling really pumped for a set. No godmode D:
[cyb06dv] (score 2, diepte 1 OP) Nope. The gym doesn't open that early :(
[cybnbzr] (score 2, diepte 1) I second you on that. Consistency is the key. Also stretching pre-workout really really helps.
[cyb3wmj] (score 2, diepte 0) Ephedrine and a cup of coffee will perk you up
[cyb86fe] (score 2, diepte 0) Not wearing panties to work Alice.
[cyb93ly] (score 2, diepte 0) i always prep my leg day with body weight squats here and there throughout the day.
[cyb9ef4] (score 2, diepte 0) Get a powerlifting wheel chair
[cyb8etz] (score 1, diepte 2) I'll have to pick one up and try. I use a tennis ball because it's just the right size for the arch of my foot to roll comfortably
[cyb9md9] (score 1, diepte 3) lacrosse ball is the same size and has no give.  Its a great way to go once a tennis ball is no longer effective.  A golf ball is pretty cool for precision.  I was spending $$ for massages to heal my plantar fasciaitis and all sorts of problems with my back and a $3 lacrosse ball fixed everything.
[cyb8byv] (score 1, diepte 1) That's good for bunions, too.
[cybf11r] (score 1, diepte 3) I'm 21 and have horrible bunions. Stretching your toes out is great for your feet also
[cybr3v4] (score 1, diepte 1) Rolling out my feet hurts like a motherfucker.
[cybsiqn] (score 1, diepte 3) I'm one of the lucky ones who gets energy from non-caffeine Hemavol or HemaVO2 Max.  Get a great workout and then can fall asleep as soon as I step out of the shower.
[cyazjth] (score 1, diepte 0) Compression socks (http://www.sigvaris.com/usa/en-us/products/sigvaris-sports)

Compression tights are also very useful.

Wear them at work under your work clothes.
[cyb06n3] (score 1, diepte 1 OP) I tried some of those. Didn't help at all, unfortunately.
[cyb4fh0] (score 1, diepte 0) I wouldn't know (  ͡° ͜ʖ ͡°)
[cyb6u1l] (score 1, diepte 2 OP) I will definitely try this out
[cyb79fh] (score 1, diepte 3) Just make sure to utilize appropriate technique because it's worthless without it. Also pain is okay. It is the manipulation of the muscle and fascia that causes the pain so it's alright if feel a little.
[cyb9o1f] (score 1, diepte 2) Any foam rollers you'd recommend?
[cyba9t1] (score 1, diepte 3) I have the orange one that's like 40 bucks in Amazon. It's real solid. Worth the investment.
[cybfbkh] (score 1, diepte 3) The GoFit extreme massage roller is one I would recommend.
[cybpc48] (score 1, diepte 3) PVC pipe, only hardcore.
[cybr7yx] (score 1, diepte 1) Just for info: foam roll slowly, deliberately. Stop on tender spots, breathe through the pain and involve some movement (flex your leg when roling out the IT band and hitting a tender spot). If you don't feel anything when rolling out a particular muscle group, it is time to either get a roller with less give for that muscle group or change your technique. Don't waste your time rolling it if you don't feel anything.
[cyb6re8] (score 1, diepte 0) On those days where you ache go do legs. Then your legs get stronger an you remain fresher next time
[cyb70is] (score 1, diepte 0) Wear compression stockings.
[cyb7ia0] (score 1, diepte 0) Have you tired a really good BCCAA intrawokout?
[cyb7quo] (score 1, diepte 0) Never take the stairs.  Never walk anywhere.  But most of all, never take the stairs.  Always find an elevator.
[cyb8ozf] (score 1, diepte 1 OP) LISTEN LINDA.
[cyb8dr2] (score 1, diepte 0) Something that helped me personally was taking a 20-30 minute power nap with my legs and feet slightly elevated. Not the best option time-wise, but it always left my legs and back feeling recharged and ready to go.
[cyb91a6] (score 1, diepte 0) Take a 30min walk then light stretch.  Don't stop during your walk, lengthen your stride and focus on good posture.  You'll sleep better and your tendons will be nice and stretched.  This also helps circulate the lactic acid from standing all day.  Of course stay hydrated and well fed.
[cyb93sy] (score 1, diepte 0) Bicycle for a bit or stationary bike for lactic acid
[cyb9aya] (score 1, diepte 0) For me, no matter how I feel going into it, once I finish warming up with lower weight, I'm ready. I think it's mental every bit as much as it is physical.

Source: Am mover. Have gone on to many a workout after having moved furniture all day. In the rain. To the third floor. No elevator. Also, old man (approaching 40).
[cybkgde] (score 1, diepte 1) Oh yeah it's the worst when you have to work out but old man.
[cyb9g17] (score 1, diepte 0) If possible you could go before work.  It sucks getting used to waking up earlier but it's the only way I was able to work out without being tired after a day in the pharmacy.
[cyb9hkt] (score 1, diepte 0) squat more often
[cyb9j4o] (score 1, diepte 0) Roller foam
[cyba72b] (score 1, diepte 0) Have you tried stretching through out the day? Or also foam rolling your legs prior to your workout?
[cyba9wd] (score 1, diepte 0) Lying on my back and putting my legs up against the wall. Let the blood flow out of your legs. I also hyperventilate when I do this... hoping this will help me get fresh blood into my legs. Deep breathing is always good none the less.
[cybc8bl] (score 1, diepte 0) Work out before work. It's the only way. Especially a twelve hour shift on your feet.
[cybcz09] (score 1, diepte 0) Foot wear, pre workout, a good diet, good rest and most of all... Good motivation/determination. The body is really sensitive, could be impossible to stop tenderness and ache. Unless it's bad then only your motivation can get you to do that workout. Nothing else.
[cybeqoz] (score 1, diepte 0) I guess whenever I'm not feeling up to squats I just do low weight and do a few reps. Then come back to it after finishing warming up.
[cybhi6y] (score 1, diepte 0) Hot shower and a longer warmup to get a good sweat going to wake up. 

12 hour shift standing still would be brutal though, I would try to stretch out as often as you can. 

If your doing 12 hour shifts I imagine you don't work everyday I would honestly just save leg day for one of your days off.
[cybhj2z] (score 1, diepte 0) May be counter intuitive but I find sitting in a squat and sets of ten body weight squats through out the day very helpful. Also running in place for s couple minutes.  Feels like it loosens everything up and gets the blood flowing
[cybiaaj] (score 1, diepte 0) just laying down for a few minutes and chilling right after work always helped me.
[cybnd9g] (score 1, diepte 0) Trenbolone.
[cybmqcv] (score 0, diepte 3) Or just make you're own,  I personally just got creatine beta alanine citrulline and BCAAs(only have the BCAAs because I train fasted).
[cyb6dam] (score 0, diepte 0) Stop calling things like this "hacks".
[cyb87p2] (score -1, diepte 0) You....can work out in the morning
[cyblsd9] (score -1, diepte 2) Well stop being a wussy man and deal with it.
[cyb6zbo] (score -3, diepte 0) Don't go to work and get that Obama money.

