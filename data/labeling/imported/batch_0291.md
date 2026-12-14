# Label-batch batch_0291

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
Schrijf het resultaat naar `batch_0291.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: arux3p, xkaf2y).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD arux3p ===
SUBREDDIT: r/army
DATUM: 2019-02-18  SCORE: 13  REACTIES: 41
TITEL: Tight hip flexors, calves, and undiagnosed plantar fasciitis or heel spurs.
POST (source_id=post):
Howdy Reddit.  


This is the first post I have ever made so I hope I can receive good feedback.  I am on a quick ship with 27 days left to relief my issues with my legs.  I have been big on fitness for a long time but my body has been tight for quite some while.  I need some advice to open up my legs.  I can run fairly well but I am currently in crunch time and my performance has started to lack at the worst of times.  I would religiously accept advice to keep my legs in shape for the next month to ensure that my body is as capable as my mind is in regards to basic.  I am headed to Fort Sill on March 18th.  I am accepted into 14G and I am extremely excited to make sure that I can climb the mountain that is basic and AiT to complete a desired staple of completion in my life. 

I am 26 and my body is fit (easily 8% body fat) but I am underweight and I am now seeing that lack of proper diet routine and stretching is putting me in front of a cannon that I refuse not to face.  5'9" 148 pounds (guess you could say soaking wet).  This feels like a mental gain but I know that my body under my hips is straining because of my restaurant job that does not feed me well yet keeps me moving like crazy (for two years).  I need to unlock my feet, calves, and hips.  I can still squat 225 with some effort and I keep weights light.  Does anyone have possible diet recommendations, supplement suggestions, and stretch routines (if painful works I will do it)?  Please help a brother out.  This is something that I have wanted to do since I was 17.  

One year ago I could sprint like the wind.  I can push past the bullshit and face the forceful fact that my body may be facing consequence of training with no proper diet behind it previously.  I need to know how to get deep into my flexors, calves, heels and feet to ensure 9 weeks goes by smoothly.  Please let me know.  

&#x200B;

Side note:  Please link educational videos or sites that helped you overcome leg issues before, during, or even after your experience with the military.  I'm a sponge.  I am a grateful sponge.  Thank you tremendously and I hope to apply myself as something great to the service of our country.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[egpyu0r] (score 15, diepte 0) This dude is super awesome his videos are on point and have always worked for me. 

https://youtu.be/72p58Iy6u7M
[egq65jh] (score 8, diepte 0) I read you said your sister is a yoga instructor. Ever try hot yoga? It’s getting my life right. Caveat being, I don’t try and do everything 110% in there. Also had a planter fleshitus thing that popped up post MEPS, actually, and hot/Bikram yoga is keeping it right. Good luck! Oh, and if you’re anything like me, resist the stress test mentality and really rest the thing.
[egpx8h2] (score 3, diepte 1 OP) Fantastic.  I'll do a before and after on it all man.  Thank you for your insight.
[egpv9ew] (score 2, diepte 0) I don’t think any amount of editing or additional explanation will change this so don’t bother on my account, but I read three paragraphs and I’m still honestly hazy on what’s wrong with your body. Next time, less words and more to the point.

If you had more time I’d say get into yoga, right now. And stop eating like crap. If that didn’t help a doctor would be a good resource to recommend any supplements for mobility/joint/CT health. But a quick(er) fix is probably romwod. It’s as painful as you want to make it, and you do it at home. If you’re having pain from exercising and being on your feet, I’d cut that stuff out a decent amount if not 100% and give your body time to heal before basic.

Edit: and I’m 6’0” and I’ve been 150lbs before. Did some pretty crazy stuff in the Army, being skinny didn’t hurt me. I wouldn’t sweat your weight.
[egpwn3e] (score 2, diepte 0) I had plantar fasciitis at the ending of basic training what I recommend is having the doctor prescribe you some heel cups/ foot inserts to help you, this will save your life. My feet are so flat they probably would have got me disqualified from joining the Army in the olden days I wear inserts in my boots and in my running shoes. Since it was the ending of basic the doctor told me to get one of those narrow shaving cream bottles and roll it on my foot to stretch that muscle out which hurt like a bitch but still helped. I am pretty sure foot problems escalated to the rest of your legs ( not a professional). Go on YouTube to learn some other stretching techniques in regard to your legs/hips. 


 I love my current inserts because they are not the whole length of the shoe and stop about mid foot so your foot is not squished into what ever shoe you are wearing. 

https://www.drscholls.com/products/pain-relief/custom-fit-orthotic-inserts/
[egq4s0k] (score 2, diepte 0) Physical therapy. Chiropractor. You're hips sound like they are out of alignment.  When you pick up a legl, it should never just "turn" in either direction. Son had the same issue. It's a core thing. PT guy had it fixed in 4 sessions. His lower core was compensating for the bad alignment.  Therefore ...shortening...one side which causes the whole mess...head is connected to the neck..connected to the shoulder...yadda yadda yadda.
[egqv1ew] (score 2, diepte 1 OP) Thanks a ton man.  I'm buying all the gadgets today.
[egquvaf] (score 2, diepte 1 OP) I just mentioned it to her today thanks to you man.  Much obliged.  I thought I was going to work until the week of but I'm putting in my two weeks this Wednesday so I can really try and cool off my body.
[egqwbl2] (score 2, diepte 2) I had some bad luck right before I commissioned. Had cracked rib, torn intercostal,  messed up shoulder (Brazilian jiu jitsu, ill say no more!) so it’s been just yoga and friggin Pilates. I look high speed, but truth is I’m a little busted up! As a result, can’t max the push ups right now (the shoulder) or the sit-ups (the ribs). So I’m doing suuuuuuper light weight and running
[egsfuwe] (score 2, diepte 4) Tsp is normal 401k that you collect at age 59.5.  Just is a really good one... Blended retirement system is another one you pay into. But I believe you collect at 20 years. I honestly didn't pay attention to the training and kept the traditional and got out with my pension. 

Irr means nothing. Very little chance of being recalled to active unless major shtf. Not likely.... 
If you re-up for the second 4. The name of the game is bonuses. You can prolly collect another 10-20k and a good duty station. It's a bargaining chip.  
Ft sill is fun. I spent a lot of time there and didn't even have a car because the cabs were cheap and I walked everywhere. A bike and carpool in the morning when it's fucking cold is a must though. 

Enjoy being a 14 series. Prolly one of the most deployed mos in the army.
[egsgai8] (score 2, diepte 6) Yeah 14 series is definitely a niche! Lol
you do you bro. Number one thing is looking out for yourself. BC no-one else will. 
As for the heel spurs. I'm being serious on passing a pt test at your ait unit. Do the first one and knock it out and get that shit taken care of. They'll be forced to ship you to duty station on profile, instead of being stuck there and recovering from surgery. I've seen kids stuck at those units for years over torn acl's, and everything under the sun. 

If you can stick it out till your first duty station. Do that too, but sometimes that's always the option of grinding it out. Pun intended
[egtllfz] (score 2, diepte 8) In ait? The only real shit that can happen to you is a serious injury and becoming stuck there. 

Just don't tear an acl or a spinal cord injury from falling off a platform.
[egx71op] (score 2, diepte 1 OP) Thank you man.
[egpx75b] (score 1, diepte 1 OP) Thank you.  It's annoying that I haven't fixed my wordiness yet.  My English teachers all used to give me shit.  My sister is a yoga instructor so there goes the cure for your response.  Thank you for responding.
[egpxa8n] (score 1, diepte 1 OP) Also sorry i realize I didn't give any depth into what I said.  My shit is locked up.  Feels like I'm running on tightened rubber bands.  My calves despise me at the moment. \*edit\* and my plantar fascia hates me.  When I lift my right leg it bends inwards while my foot currently bends outwards.  I can lift my left leg and all points true north.
[egskq7e] (score 1, diepte 2) To stretch your gastrocnemius, find a set of stairs, put the front half of your foot one step up, hold the handrail, and step up while relaxing your step-up foot and shifting your weight slowly on to it. Should feel that baby stretch right out. My favorite stretch.
[egtdzxy] (score 1, diepte 3 OP) Awesome man.  I just learned what the hell a gastrocnemius was last night. Thank you!
[egq819n] (score 1, diepte 1) This. I have chronic plantar fasciitis from my Army time and while I will probably never be cured of it, the right shoe inserts make a huge difference in the pain level. Make sure you have them for not just your running shoes, but your boots and low quarters as well. Stretch your arch before you get out bed each morning, pulling your toes towards your body.
[egquy5d] (score 1, diepte 2 OP) I'm going to buy inserts right now.  Thank you man.
[egquw8g] (score 1, diepte 1 OP) My Boy Jeff :D!
[egq5pbs] (score 1, diepte 0) Look up Plantar Fasciitis night splints. They help me out when my calves get tight.
[egqv68e] (score 1, diepte 2) I'm wearing one right now!
[egrahp8] (score 1, diepte 3 OP) Before you commissioned to what I’m sorry?  I hope you recover well :).
[egrpq7h] (score 1, diepte 4) 2LT chaplain candidate, 56x
[egq8esq] (score 1, diepte 0) [give this product a shot](https://pso-rite.com) 

hurts like a bitch but works wonders tbh
[egqv21n] (score 1, diepte 1 OP) I'm going to look into it thank you!
[egqa785] (score 1, diepte 0) 14g you're going to go to Korea son. 
That and you'll be right next to the dfac....


Anyways. The heel spurs. Get the donut insert. Or get them ground off. Nothing like a little surgery to make ait easier. My advice is to pass your first pt test so you can't get stuck in iet land. 

Start stretching before you get the ib band all fucked up. That shit makes shin splints feel like an organism. 


Last what's your bonus/ years?
[egquqgv] (score 1, diepte 1 OP) 23k on a four year contract (8 years total).  I want to make the ARMY my thing for the 20 retire.  Are odds likely to end up in Korea for 14G?
[egqvstg] (score 1, diepte 2) Everyone that I know that did the G/H went to 
Korea as first duty station. 

23k ain't bad for 4. The T/E are the same with 6 at 40k. 

The army dropped the normal style pensions for 20 years that has been the same since the 1940's in 2017/2018. It's all tsp now, and blended if you make it to that mile marker. That said in 4 years. Dump all your money in the tsp. Get out with like 10-20k cash. Go to school. Get a degree. Become a highway cop with a 100k+ pension. Green to gold if you want to still serve....
[egse8uw] (score 1, diepte 3 OP) Thank you man.  Didn’t know about all of that.  Dump the money but if I keep serving the last four active or go for the full 20 what then?
[egsfzf4] (score 1, diepte 5 OP) Well I’m glad to have found my niche then.  I will take your advise cautiously.
[egsgerg] (score 1, diepte 7 OP) I quote myself when I say, “self awareness is key, it does not mean you know the solution, but you know is there is an answer.”  Are you implying shit is about to get real?
[egqvkuc] (score 1, diepte 0) Limber 11 works for most people.
[egqz9px] (score 1, diepte 1 OP) Love you man.  Gonna try this out.
[egqzgnq] (score 1, diepte 0) Your not 8% body fat, or at least I hope. If you are, get some fat, Bro. Living at 8% is mad unhealthy and probably why your having so much pain.
[egr0zmc] (score 1, diepte 1 OP) Interesting thought.  No I actually am under 10.  I have been training consistently for two and a half years and I monitor my diet heavily.  The one thing my dumb ass hasn't been doing is stretching enough.
[egr1d9o] (score 1, diepte 2) That low and your body isn’t going to have the fuel to keep up with the demands placed on it by repetitive impact activities like running. Not as much cushion between the joints. It might be time for a refresher bulk. I ain’t saying 30%+, or anything, no that’s equally bad. But maybe a small surplus of calories while you try to get this sorted would help the body heal.
[egr9q44] (score 1, diepte 3 OP) Definitely.  I’ve gained a bit of weight this week already.  Thank you for your advice man.  Going to up the calories.
[egsdq9n] (score 1, diepte 0 OP) Thank you all for your time to comment.  I’m going to do beyond my best.  I feel obsessed at the moment.
[egtlp1g] (score 1, diepte 0 OP) Duly noted man.  Thanks!
[egx4vmq] (score 1, diepte 0) Hey bud,

I have a soldier with your EXACT body dimensions and hip flexor problems. He came to us from OSUT all tore up. PLEASE, for the love of god dont do heavy weights before basic, you'll need strength, but you'll need cardio and endurance more than anything. you won't keep any of the muscle you've built prior to going.

Try some hot yoga and the video is the first link in the comments section, Jeff is rad.
[eo7xh5x] (score 1, diepte 0) Hey,

I am really concerned about your tight calves and plantar fasciitis and heel spur because it becomes very difficult to walk around with this type of problem. All the time you can feel sensations or inflammations in the affected area due to pain. After reading all your problem I would like to recommend you a [Strassburg Socks](https://www.homehealthcareshoppe.com/strassburg-sock). It is mainly designed to eliminate pain in your tight calves, plantar fasciitis or heel spurs. It is breathable night sock splint so you can wear it overnight and come out fresh and without pain from bed in the morning. It also speeds up the recovery time from plantar fasciitis. It is pretty easy to wear and it also doesn't lock your joint movement. 

If you have any other question related this sock you can ask me. I' ll be happy to help:)

=== THREAD xkaf2y ===
SUBREDDIT: r/hiking
DATUM: 2022-09-21  SCORE: 3  REACTIES: 41
TITEL: Plantar Fasciitis is killing my hiking!
POST (source_id=post):
I’ve been dealing with this for 7 months. Started as burning between my 4th and 5th metatarsal on the top of my feet and then it moved underneath my foot (in the same area just on the bottom). Then the burning arches and heel pain started. I’ve had 6 sessions of shockwave, 6 weeks of PT who gave me really lame exercises that I could YouTube. Deep tissue massages and lots of stretching. I got custom orthotics from podiatrist, but they are so uncomfortable and feel like a mountain under my feet. My massage therapist says I have tight piriformis muscles that are irritating my sciatica which is causing the burning in my feet, but I have no burning going down the backs of my legs, so I’m not too sure about this diagnosis. I only walked 3 miles yesterday and my feet are on fire today. Does anyone else have plantar fasciitis and deal with burning after hiking? It usually lasts about 48 hours. I’ve added piriformis stretches to the mix, but not optimistic it’s going to help with this burning. I miss hiking so much. I even moved to the mountains a few years ago to be closer to the trails. Thanks in advance for any tips you can give me.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ipct391] (score 8, diepte 0) Had a bad bout of PF a few years ago. Custom insoles did feel like mountains - hugely uncomfortable - but I stuck it out through them and the issues resolved after about 6 months. Don't have to wear the insoles any more.
[ipdjqs4] (score 5, diepte 0) Coming from a physical therapy assistant, PF is often best treated with ice, rest, and those lame stretches lol. It's extremely hard to heal a body part like the foot when you need to be on it to do anything at all. Continuing to hike when your symptoms are this exacerbated will likely only make it worse.

The diagnosis that it may be from your piriformis may be true. You do describe the pain as a burn, which is a better way to describe nerve pain. If you have very exacerbated symptoms then it is normal for you to only feel this burn at the end of your nerve and not throughout your entire leg. As it gets better, you'd notice the burning leaving your foot and going back to its source, your back. If this is the actual diagnosis then stretching your piriformis, icing, and doing core exercises are your best bet.
[ipcrawc] (score 3, diepte 0) Hey I just had surgery because of identical issues. Was a herniated disc in my lower back.. which was leading to issues with my left foot mostly. I've had sciatica issues as well, but this wasn't that. I've also had piriformus syndrome, and this is not that based on what you're saying in my opinion but I'm not a professional. I would recommend going to see an orthopedic surgeon/doctor and getting checked out to see if there's an issue with your spine, if left unchecked it can lead to serious nerve damage. 

Hope you get back on the trails soon.
[ipdd0eb] (score 3, diepte 0) I used to suffer so bad from plantar fasciitis that I had to have steroid shots in my feet. They hurt almost worse than the problem itself. I'd go through rounds of shots, taping, the stupid night splints that made it impossible to sleep, expensive custom orthotics, etc.  I also have issues with my lower back from hauling around loads that were too heavy for me in a pet store where the power pallet jack was always blocked in and we were always short-staffed. The orthotics helped some but I had to wear shoes anytime I wasn't asleep and the pain still flared up whenever I walked a bunch. Finally, I ran across something that posited that plantar fasciitis is a problem with overly tight calf muscles and not a problem in the feet. The article suggested the simple remedy of letting your heels drop off the edge of a small ledge/step for 30 seconds at a time, multiple times a day, combined with foam rolling the calves and ice massage as needed. I tried it and it worked for me. The other change I made is that I stopped wearing sneakers and switched to a zero-drop shoe (think Vibram) which improved both my feet and my back problems. I still wear sneakers occasionally if the weather calls for it, but they feel like wearing high heels. Not worth the pain to do it regularly
[ipejcuf] (score 3, diepte 10) Ok I wasn't going to say anything, but chiropractors just aren't it lol there's a time and a place for them, but most times people need therapy or actual medical testing done to then decide on treatment. They just throw anything out there and for some reason people continue going. I googled shockwave therapy because I had never heard of it and it sounds amazing, but so full of shit. I also don't think acupuncture is going to help you. They just want your copay.

No you wouldn't have pain all of the time. Think about when you sleep, you're resting and giving your body a chance to heal. The inflammation can go down, you could be doing better until you irritate the nerve again. It's hard to say if it's from your back or something like baxters nerve entrapment. Although, another reason I think its your back is because of how quick this injury happened and that it hasn't gone away despite you doing so much for your feet. As you've stated, you have strong legs and feet from hiking. The likelihood of you developing something like baxters nerve entrapment is way slimmer since you're conditioned to these sorts of extremes. Backs are more delicate. Over years the wear and tear that occurs on your discs increases. Because you said you did an extremely long hike down a steep mountain makes me think you put so so much strain on your low back and that's where the issue is. It also lines up with the fact that you've treated your feet a ton and haven't had relief.
[ipcv2lh] (score 2, diepte 2) Piriformis syndrome is a right pain in the a**e. I’ve had tight piriformis for years and some additional back pain and have recently developed plantar faciitis.  I hadn’t linked the three but I’m starting to think they are having an effect on each other.
[ipe31ir] (score 2, diepte 2) Nerve pain is tricky. When it's at its worse, you'll feel it in your extremities (wherever the nerve path is). That's called peripheralization. The goal is to get your nerve pain to "centralize" which means going back to the source (typically the spine) and when it does, youll feel an increase in pain in your back for example, but thats a good thing - its closer to healing. I actually think the sciatica diagnosis could be your actual issue, which you dont need a tight piriformis to have sciatica. Its a disc issue. You can have a bulging disc yet only experience foot pain and scratch your head wondering what the heck is going on. A bulging disc irritates whatever spinal nerve it is associated with and that causes the inflammation, which manifests in aches, pain, tingles, etc. 

I'd suggest finding a different physical therapist who will hopefully prescribe traction if they agree that it's a lumbar issue, which is a great method to treating disc issues. You can tell them you've already done X, Y, and Z and have reason to believe it may be a lumbar issue. The good thing about going to a PT (at least in the US) is they can treat you without all the fancy tests - xray and MRI - but they can also refer you out to get those done if needed. Whereas going to your doctor they can only really refer you to a specialist. A MRI might be beneficial to you, but typically there's a ton of hoops to jump through to get one so that's why I suggest seeking another PT.
[ipe69pt] (score 2, diepte 4) Its crazy what can throw your body off track. Hiking at different elevations definitely puts a lot of stress on your back and if youre doing a descent for that long of a time, you could have definitely exacerbated your low back. Based on your description, it sounds more like nerve pain coming from a lumbar issue. PF is usually pain in the arch of your foot, sometimes more towards the origin point in the heel. A chiro should be able to diagnose and treat as long as they have a traction table. I think most PT clinics have traction tables and that's what you need IMO if it is a lumbar issue. Obviously, I'm biased to PT, but I have my reasons lol
[ipeaufe] (score 2, diepte 6) Thats really frustrating for sure. Have you been back to PT to follow up? Both a PT and a chiropractor can refer you to get a MRI I think. I'd go back to PT or a different one and bring up that you think it could all be coming from your back. They can do tests to see what exacerbates the pain and go from there. The lovely thing about the body is if you hurt one thing then you're likely to hurt another because everything is connected. I feel like your back flared up from that last hike you had and you unknowingly (maybe knowingly) walked differently because of the initial pain and boom, now you have PF. Steer clear of the podiatrists because all they know is feet. They very well could be treating PF, but if that's not the root of the cause they likely won't know what to do next because it's not their specialty.
[ipeswvp] (score 2, diepte 12) I don't think a massage therapist can diagnose you. A physical therapist definitely can and would have the means to treat you. A chiropractor should be able to too, but again I side with PT way more. A bulging disc typically displays with nerve pain and to me it sounds like you described nerve pain and now also may be suffering from PF since the initial pain caused you to walk differently which then caused the PF. If you don't like the PT you went to, find another one and explain all courses of action you've already taken. If it is coming from your back, traction is the best thing to do. It's a machine you get hooked up to that gently pulls your legs and your torso to increase the space in between your vertebrae to give that nerve more space to move and calm down. It's about 20 mins long and you'd do it a couple times a week for a few weeks. You'd be supplemented with some core exercises and probably similar stretches you're already doing. If that didn't work, but it was confirmed that it was your low back then maybe a corticosteroid shot? That's also an option for PF, but again, if you got shots in your feet but that's not the root of the pain then you'd still be in pain. They'd probably try to get a MRI done before they gave you steroid shots to make sure you do in fact has a disc issue. Let me know if you have any other questions!
[iphpfy2] (score 2, diepte 14) I hope you find some of what I said useful! I think they should run tests before just doing steroid shots, but they aren't useful if they aren't targeting the right area. Back pain can go undetected for so long because if you don't have back pain then why would you think something was wrong ya know? Lol same goes with hand/wrist issues. It can deff be caused from neck issues! Another good thing to do to address PF is freezing a plastic water bottle and then rolling your foot over it. It helps ice the area while also massaging it. Not a cure all, but a good way to ice!
[ipl4lzs] (score 2, diepte 16) That burning you're talking about doesn't sound like PF. I'm glad you were able to do something outdoors still!
[ipe5ijm] (score 2, diepte 0) My PF wasn’t nearly this bad but wearing Hoka recovery slides in my house helped a lot
[ipcs8rd] (score 1, diepte 1) As someone who has had piriformus issues, my heart goes out to you.
[ipdvx8o] (score 1, diepte 3) I'm dealing with plantar fasciitis right now and there's honestly no rhyme or reason to it.

I'm good for several days and then it comes back with a vengeance.  I think my new hiking boots may be alleviating some of it but only time will tell.
[ipdlg12] (score 1, diepte 1 OP) Did you have pain in your back?
[ipe0kkx] (score 1, diepte 2) Nah not at all, just in my foot and leg
[ipeygod] (score 1, diepte 1 OP) Did they increase your pain in the beginning?
[ipdjh3e] (score 1, diepte 1) Did you get the tiny needles jabbed in your calves? My PT did that with a tiny acupuncture type needle looking for the nerve and boy when she found it i jumped like I was tazed, but it worked.
[ipdlux2] (score 1, diepte 2 OP) Did you get acupuncture or dry needling? My chiropractor wants to try acupuncture on Friday.
[ipdpt6w] (score 1, diepte 3) It was dry needling, not like acupuncture where the needles are left in, in my case she jabbed over and over looking for the nerve it didn't hurt a lot though just like a shock when she got the nerve that released the muscle which was kind of amazing afterwards. I went to a Physical Therapist if that makes a difference.
[ipdrg40] (score 1, diepte 2) Never tried it. I was working with what my basic insurance would cover. I did find some relief with a TENS unit though.  I use that thing for everything now lol
[ipdlpv9] (score 1, diepte 1 OP) I was doing calf raises and hanging my feet off the stairs, but wasn’t sure if it was making the burning worse in my feet.
[ipdr7r7] (score 1, diepte 2) It will hurt like hell for awhile. Start slow with a small drop or by using a towel around the balls of your feet to pull back. I'd skip the calf raises for now since strength probably isn't the issue and just focus on getting loose.  Some yoga poses for tight calves that might help too: [https://www.yogajournal.com/poses/anatomy/legs/yoga-for-tight-calves/](https://www.yogajournal.com/poses/anatomy/legs/yoga-for-tight-calves/)
[ipdiloi] (score 1, diepte 0) I had it in both feet at different times, sucked so bad.  One foot was about 90% better immediately after my cortisone shot, however that was THE most painful shot I have ever had.  The other foot was only 60% after and took about another month or two to get to 100%. That shot was worse because I knew what was coming, but in the end that's what fixed them both it when everything else didn't work.
[ipdmm7b] (score 1, diepte 1 OP) What’s weird is I have no pain in my piriformis and it doesn’t feel tight me until he starts working on it and I nearly go through the roof. Can you explain to me further why I wouldn’t feel burning in my legs? If I stay off my feet for 4-5 days, the burning goes away. Then comes raging back in addition to sore arches/heel pain if I walk more than a mile. My plantar fascia gets tight in the attachment areas. It feels like I have plantar fasciitis from everything I’ve read, but massage therapist said having the tight muscles can make it feel like I have Plantar Fasciitis. I’m so confused and all I do is stretch.
[ipe53iu] (score 1, diepte 3 OP) Thanks for your detailed answer. This all started after I came down a rocky 16 mile hike in the Smokies. I typically do 1-2 of these a week in addition to one smaller hike, so I’ve deep down always thought it was PF, but didn’t know if you get burning with PF. Can a chiropractor pick up on a disc issue? One podiatrist said that I could keep hiking, but reduce my mileage but it got to where my fascia was so tight that I thought it was going to tear. Would this happen with a disc issue? Doctor told me I have strained my feet. I have a strained plantar fascia, but not typically plantar fasciitis. I’ve never been able to get answers for the lateral arch pain and the burning. For the last 4 months, I haven’t hiked more than 3 miles because I pay for it so much the next two days.
[ipe7ocn] (score 1, diepte 5 OP) That’s what’s frustrating. I do have arch pain (right where it meets the heel) and outer heel pain. I don’t have the burning if I’m not active. The burning is always accompanied with increased pain in my arch too. I have been to 3 podiatrists and they were useless. I was handed off to the PT assistant where I did standing wall stretches and exercises that increased the strength of my toes and feet. My massage therapist told me I have strong feet and legs from all my hiking. He also told me I’m flexible, but some of my muscles are tight. The stretches he gives me always feel easy, but when he works on me it’s really painful. I’m at a loss.
[ipece6j] (score 1, diepte 7 OP) I go back to the chiropractor for a follow up from the shockwave on Friday. Come to think of it, the burning used to be concentrated more on the top of my foot and arch before I got that. Now it’s my whole feet. Even though I had no pain in my back after that hike, do you still think it could have done something?
[ipedk7j] (score 1, diepte 8) I assume the chiro is doing the shockwave therapy to your feet? When you first experienced the pain was it just one foot or both? The hike definitely could have still done something. Maybe not a fully bulged disc, but it could have slightly bulged and then irritated your nerve and because the focus has been on the feet, the root of the problem isn't being treated.
[ipeheb4] (score 1, diepte 9 OP) Yes. Although the chiropractor that did it saw me for a whole of two minutes and told me that this had a 90% chance of curing me. 🙄 He has left now and I’m seeing another chiropractor at the office. She thinks she can help by doing acupuncture, but I’m not convinced. If this was an entrapped nerve, would it hurt all the time or only when I was on my feet too much? I keep reading about Baxters nerve entrapment and tarsal tunnel. I feel like I could be a freaking podiatrist with how much I’ve reached. Thanks again for your answers! They are much appreciated. Oh, and it’s always been in both feet.
[ipennk6] (score 1, diepte 11 OP) How do I get this diagnosed? Is this Something my massage therapist can check for? So a bulging disc can cause burning feet and display plantar fasciitis like symptoms? Even to the point of my plantar fascia feeling like it was going to tear at one point? My plantar fascia has settled down, but I still have that stabbing inner arch/heel pain. I also can’t walk bare foot either because it hurts my heels. Sorry for all my questions. I just miss hiking so much!! It was a huge part of my life. And If this is coming from my back, how do I fix it?
[ipewcfb] (score 1, diepte 13 OP) You have been a great help. This all started with getting up in the middle of the night to go to the bathroom after my big hike and felt burning between my 4th and 5th metatarsal on the top of my feet. Went out a few days later and did another 15 miler and when we stopped for a break half way through it, my feet just hurt but I couldn’t articulate what it was. Took a couple of weeks off and then that’s when the arch pain started and standing in the shower killed my heels. The shockwave helped some with the heel pain, but the nagging arch pain and burning and just feeling like I can’t move my feet properly when they get like this is so frustrating. I feel like I have more than one issue going on. I hope this is coming from my back so I can fix it. It’s hard to fix something when no one knows what it is. I’ve yet to try steroid shots. It’s on the list. Lol.
[ipk1ko8] (score 1, diepte 15 OP) Definitely! Thanks again. If the pain was just in my arch I would do steroid shots, but the fact that I have lateral plantar fasciitis pain and the burning…I’m not sure they can address it. I kayaked today so thankfully the burning has subsided for the most part. I still have a little burning in the metatarsals.
[ipe5z5m] (score 1, diepte 0) I have always felt the insoles made it worse, I would sleep with a PF night sock… it allows the feet to heal in the flexed position. Freeze a couple water bottles and roll your feet over them before bed (I do this while watching tv on and off for about an hour) 
Most important thing I do is to wear shoes like sandals, non restrictive shoes, and walk barefoot as often as possible the combination of walking unrestricted and small gravel will strengthen your feet and thats the best way I’ve found to get through it
(6 reacties met lagere score weggelaten)

