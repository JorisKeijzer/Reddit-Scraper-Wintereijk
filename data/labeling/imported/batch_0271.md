# Label-batch batch_0271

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
Schrijf het resultaat naar `batch_0271.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1jj8nwi, 1xj4tj2, 9iz5gv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1jj8nwi ===
SUBREDDIT: r/walking
DATUM: 2025-03-25  SCORE: 30  REACTIES: 53
TITEL: Pain when walking, knock knees and flat feet
POST (source_id=post):
Hello everyone, 
I’m currently on a health journey and weigh 257lbs down from 264 in two weeks . I’m working on improving my fitness more — I currently walk 0.8 miles a day and plan to start going to the gym three times a week. I’d love to walk more, but knock knees and flexible flat feet cause painful arches, which slows me down. I’ve got about 30 minutes to an hour extra each day for walking if I can figure out how to make it more comfortable.

I’m considering:
	•	Supportive shoes — not sure which brands/types are best for this combo of issues.
	•	Orthotic insoles — I’ve tried some, but they either feel awkward or make the pain worse.
	•	Stretches or strengthening exercises — I’m open to suggestions that might help long-term.

If anyone has dealt with something similar, I’d love to hear what worked for you — especially with shoes or exercises that helped improve comfort over time.

Thanks for any advice or encouragement — I’m committed to sticking with this!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mjlh9bg] (score 52, diepte 0) I’d consider doing some appointments with a physical therapist who works with athletes- they can help you find ways to make various workouts safe and more comfortable for you. Shoes may not be the correct solution for you.
[mjl8hzu] (score 22, diepte 0) for knock knees u wanna look for shoes with; arch support, deep heel cups, firm midsoles and medial posting. insoles.com have some good ones! 

my mother had knock knees and she did side lunges, butterfly flutters and sumo squats and hers are pretty much gone!

good luck! :-)
[mjlmae8] (score 8, diepte 0) Work with your PCP to refer you to someone to look at your feet (you may need a podiatrist) and refer you out to someone to help with rehabilitation/physical therapy (get a medical referral rather than a sports person).

You need quality shoes made for walking but start with medical help.

Consistency matters over distance. Do only what you can today that you can repeat tomorrow. Add distance when you can mange what you’re doing reliably.
[mjlg9gi] (score 6, diepte 0) Super feet 🦶 insoles- they are found at rei and Dicks etc. they are worth it! Work up to them a little each day. Keep walking!
[mjloafl] (score 5, diepte 2) Here are vids to help with knock/valgus knees and flat feet if you haven't or won't see a specialist. I had mobility issues for years, and a podiatrist helped immensely, but I understand putting it off. 

https://youtu.be/-6PBNTLDtaI?si=yPGDKBt3N3LxzScz

https://youtu.be/MHqMLLjmDPI?si=guexqspWDzOeEX78
[mjmux3o] (score 5, diepte 1 OP) What an odd comment. He is a full blooded golden and happened to be laying there while i’m taking a photo. I also walk with him so kinda related.
[mjmwhca] (score 5, diepte 2) I wanted to comment 'dog 😍'....big love to him and to you too, proud dog owner! And good walkies to you 🙏
[mjla2tw] (score 4, diepte 0) Congrats on the weight loss so far. Keep it up!!!
[mjlht38] (score 4, diepte 1 OP) Great point, i’ve tried so many different shoes and never can find anything that doesnt cause pain
[mjnsmpp] (score 4, diepte 0) If you have a shoe store that will watch you walk, they can recommend walking shoes for you. Runners World does it in my state. I eventually went to a Pedorthic (a professional who makes custom orthotics). That person gave me the best and most thorough foot exam ever. I got the custom orthotics and regained so much mobility. I learned if your feet are out of alignment, it effects your whole spine. I had knee and hip and low back pain before. Now they are less of an issue. Good luck finding something that works for you. This was not an inexpensive option ($700.00) but I probably spent that much in a few years searching for cheaper alternatives.
[mjldo6q] (score 3, diepte 1 OP) Actually yes, i was thinking this might have something to do with it but I had flat feet and knock knees my whole life too so yes weight doesnt help but knock knees happen regardless of weight. There’s many skinny people with knock knees and flat feet.
[mjlpssl] (score 3, diepte 2) I’d focus on just repeating a short distance and dropping weight.

Try to repeat the distance every day, most days. When you can do that reliably, go a little further, not a lot further.

Weight loss is a battle won mostly at the table. Any little bit you can ditch will help your feet.

Having gone through a recent recovery process, I’d stick with walking and add a gym for strength training when you can manage 5k to 7k steps per day.

I like New Balance shoes for walking, a good, sturdy, leather pair rather than the lighter weight fabric options.
[mjn2y51] (score 3, diepte 1) Why do dog haters feel the need to breathe?
[mjleqyp] (score 2, diepte 2) As you lose weight things will improve. I only asked cause I had a few friends in highschool with knock knees and flat feet cause of having this issue young. Good luck✊ just chip at it. It's a marathon not a race.
[mjmobni] (score 2, diepte 2) I remember going to the doctor when I was very young because of that. You didn't go to the doctor? I remember using orthopedic shoes and walking on my toes and walking a lot in the sand barefoot... this was in the 90's, im 33. I remember for years I would have fun walking on my toes but seriously I can't tell you if this is supported by science or not. Just something i remember.
[mjmv6ba] (score 2, diepte 3 OP) I’ve always been medically ignored in my family, had major medical issues in high school too. My mom had mentioned my doctor actually recommended special shoes when i was little but they ignored it.
[mjmvgb6] (score 2, diepte 4) Im so sorry! I see you have a lot of suggestions, I hope those help. 

It sucks your family didn't put u first when u were a child, I hope you know u are important and make urself ur first concern as an adult as u deserve.
[mjmytm1] (score 2, diepte 5 OP) Thank you!!!
[mjlgkgt] (score 2, diepte 0) Clarks WAVE shoes!!!!
[mjlmgej] (score 2, diepte 1 OP) Unfortunately, I won’t have healthcare until mid August.
[mjmdc1b] (score 2, diepte 0) Fellow flat footer here. It helped me a ton to see a podiatrist. Turns out I desperately needed orthotic inserts. That’s really helped decrease the pain when walking (at least at the bottom of my feet shooting upwards). Seeing a PT like someone mentioned would also help. A good trick I was taught by the docs is freeze a full water bottle and then use it on your feet by rolling it from heel to toes. Seems to really help with any pain.
[mjmmjtw] (score 2, diepte 0) Book an appointment with a podiatrist. They'll advise you on what shoes to wear and exercises/techniques for your gait and posture. 

Don't keep walking if it's causing pain until you have the go ahead from a podiatrist. 

You could be causing wear on your joints that could lead to arthritis later.
[mjo1nmm] (score 2, diepte 2) The $700 included the exam and the custom orthotics. I bought my own shoes (Hokas work well for me). So in all, it was an $800 investment. I believe the exam would have been $300 if I decided not to buy the orthotics. They gave me the molded cast and will remake a new pair if necessary. Also, if I need adjustments along the way, those are also covered.
[mjqajmt] (score 2, diepte 1) This is the way. Getting the right shoe will make a world of difference.
[mjntffw] (score 2, diepte 0) Today I found out that there's a name for the way I stand. Wow.. I hadn't heard of knock knees until this very moment so thanks for educating me. My doctor just told me I had under-pronated feet but not the reason why.
[mjruj7m] (score 2, diepte 0) Strengthen your core and glutes. I got a stress fracture on my ankle when I was running cross country and it’s the biggest piece of advice my physical therapist gave me. If you’re weak up top then your knees, shins, ankles, and feet will pay for it. Focus on losing weight through diet while you work on strengthening those muscles. My brother was also born with clubbed feet and has no arches. He’d agree that those muscles are the most important as well as good shoes and some squishy insoles if your feet get sore.

I might get flack for this but I think orthotics are a waste of money. I rarely ended up using my own and they don’t actually solve any problems. They’re also hard as a rock and just not comfortable which may make you even less inclined to walk. If money is an issue for you then I don’t even think you need to visit with a podiatrist or physical therapist. 

Buy a pair of resistance bands and either a medicine ball or just a plastic jug of water. Look up how to do clamshells with the resistance bands as they target some butt muscles that are otherwise very hard to activate. Then look up or ask advice on reddit for various other exercises you can do - feel free to message me if you want me to go more in depth on the exercises my physical therapist taught me!
[mjxd0as] (score 2, diepte 0) Honestly, one of the main things you should work on is strengthening your glutes, which will in turn help with your knees. One of the main contributors to "knock knees" is weak hips and glutes. Strong glutes help keep your knees tracking properly during movement, reducing inward collapse.

An easy way to start is with resistance bands that go around your knees. They come in different colors, each indicating a different strength. Start with the lightest band (usually green or yellow) and perform clamshells and unweighted squats. Then gradually increase the band strength and add weight to squats as tolerated. Just make sure you stay consistent—glute strengthening takes time, but it's totally worth it.

It would be great if you could get in with a physical therapist for a full evaluation and tailored exercise plan, especially if you’re new to exercise — they can help ensure proper form and prevent long-term injuries.

Additionally, there's a device I’ve recently been trying for form correction while running called "Aletheia Run." It can also be used for walking, as far as I know. It monitors your overall form symmetry through an app, highlights strength imbalances that may lead to injury, and offers specific exercises to correct them. I’m still new to it, but I like it so far and would recommend it.
[mjngei7] (score 1, diepte 1) I also have knock knees and flat feet, which caused my ankles to over pronate. I noticed that whenever I’d wear my Asics running shoes I would have way less pain. Eventually discovered that Asics has specific models that have the arch support built in. I currently have the GT 2000 12 and the Gel Kayano 31. Still put insoles in them, for even more arch support but my pain has disappeared. Of course, I’m no professional. I have tried  different doctors when I was younger, but had given up because it kept hurting. Really happy this worked for me. Maybe it might work for you as well.
[mjleul6] (score 1, diepte 3 OP) Yes that’s what I’m hoping for!! Thank you!!
[mjleo71] (score 1, diepte 0) God bless you ❤️
[mjm57v9] (score 1, diepte 0) Do you have Ehlers Danlos syndrome, by any chance? I have a cousin like this and this is what she has. 

https://www.mayoclinic.org/diseases-conditions/ehlers-danlos-syndrome/symptoms-causes/syc-20362125
[mjm6wwy] (score 1, diepte 1) I have Ehlers Danlos and at one point my legs/feet were exactly like this. I have worked hard on strengthening my body - with EDS you need to work on your whole body, including exercises for foot strength - not just targeted areas. But also just want to say that discovering Birkenstocks trainers, shoes and sandals transformed my life. I honestly don't wear anything else. I still live with pain every day but I  can walk further now than I ever thought possible, although still a work in progress!
[mjm5yu6] (score 1, diepte 0) Leg strengthening exercises will absolutely help long term!
[mk0kb4p] (score 1, diepte 3 OP) Please go touch some grass.
[mjn52pn] (score 1, diepte 0) If getting to a PT is hard, there are lots of PT folks on YouTube with videos on knock knees and flat feet. Obviously don't do any exercise that hurts or seems harmful. But it might be worth a try to do some of these exercises for a bit to see if it helps? Example: https://youtu.be/MHqMLLjmDPI?si=dpTh8xFNycRa1g6d
[mjn52t2] (score 1, diepte 1) Hello /u/Substantial_Math_775, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[mjn5l7j] (score 1, diepte 0) Fellow bow legged/knock knee human here! 👋 I've been like this my whole life and as I'm nearing my 40s it's getting painful.

Try and find a shoe company that will measure your feet and arches using this fancy tech and recommend shoes for your foot and build your own insoles. I have a $200 pair of Hoka sneakers with insoles and I feel it's really made a difference. 

Also if insurance will pay for it, try and get a referral for physical therapy.
[mjnvna5] (score 1, diepte 1 OP) Did the $700 include the shoes or just the exam?
[mjo63d6] (score 1, diepte 3 OP) Honestly not a terrible deal considering the price of healthcare. I live in FL so hopefully i could find something similar!
[mjpy6be] (score 1, diepte 4) I hope you find something! Good luck!
[mjubgto] (score 1, diepte 5) I second this! Look into some orthotics to help with your feet to start there. They definitely have an effect all the way up your spine. I go to a chiropractor and they do foot scans and sell Foot Levelers. They're custom orthotics and are roughly $300 for a pair. I got a set and they made a world of difference with both foot and and back pain. When not wearing them for a while I can definitely feel the difference. That might be a more affordable option if you can find a provider that supplies them.
[mjp7gst] (score 1, diepte 0) My advice is to visit a podiatrist or orthopaedic doctor and ask them about it. You might get prescription orthotics or something that can help.
[mjqha1n] (score 1, diepte 0) You need “stability” shoes. Many brands offer them, you just need to research. I know the following brands have a stability walking/running shoe: 
Asics, Brooks, New Balance, and Hoka. Try Toad Runner Sports if there’s one by where you live. They also have a website.
[mjr3yax] (score 1, diepte 0) Physical therapist first and foremost
[mjr446m] (score 1, diepte 1 OP) Sadly I dont have health insurance until August
[mjr5pzs] (score 1, diepte 2) Some places offer free consultations
[mjtkusq] (score 1, diepte 0) Agree on orthopedic inserts and seeing a physical therapist. I am NAD, and I can’t see you  from head to toe so I could be way off, but it looks to me like one of your hips might be dragging too so some neuromuscular massage therapy might help your hips settle back into place which can reduce pain.
[mju3rcj] (score 1, diepte 1 OP) I have had hip pain recently so you’re probably right! Thank you!
[mjxsrnm] (score 1, diepte 2) Neuromuscular massage has truly changed my life in every way. It’s helped resolve substantial back and hip pain that at one point was causing leg numbness and prevented me from bending over. I hope you find a good masseuse and feel a wonderful benefit! My masseuse also frequently uses kinetic tape on me, and it’s been majorly helpful for a sprained ankle and for adding more stability in my lower back. In addition to finding solutions for the knock knees and flat feet. Best of luck!
[mjwyti9] (score 1, diepte 0) Hey! Odd question but do you have flexible joints or limbs? Noticed by stance, lmk if wrong just throwing it out there
[mjxco3b] (score 1, diepte 1 OP) I do! I dont have any tension much anywhere, i am pretty young. Almost 27. I can touch my toes and bring my foot up to my stomach.
[mjxe4gd] (score 1, diepte 2) Gonna sound odd but I have eds, so my joints are hyper flexible. Do your knees stretch or move backwards more than they should without pain?
[mk0knsk] (score 1, diepte 3 OP) Yes they go backwards, i dont have any pain in my knees much at all. Mainly in the arch.
[mjzt64h] (score 1, diepte 0) As an orthotic wearer, I would strongly encourage you to explore them. They’ve kept me running for over 30 years. All the best on your journey!!
[pc5tvgp] (score 1, diepte 0) I was knock kneed bad. I had surgery. They broke both of my legs. I was bed bound for about 2 months. Lot of therapy but I LOVEEE my new legs. I had to do alot of research to find a doctor that would correct my misalignments. I had bilateral tibial osteotomies
[mjlcdq1] (score 0, diepte 0) Has your weight been high since you have been even a little kid?
[mjm83pq] (score 0, diepte 3) Easily searchable but here's the link https://www.birkenstock.com/gb
[mjspvfj] (score 0, diepte 2) This is what I despise about your kind. You equate beasts as equal to human life. How disillusioned.
[mjm7s7c] (score -1, diepte 2) Link?
[mjloag6] (score -2, diepte 3) Hello /u/IKill4Food21, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[mjm8722] (score -2, diepte 4) So was the link I provided. Thanks.
[mjm8gs3] (score -2, diepte 4) Obviously I can Google Birkenstock, but you mentioned a Birkenstock "trainable" that I'm not finding on the link you provided. I asked because I assumed it was something different. Maybe I assumed wrong. Is it?
[mjm6nb6] (score -2, diepte 0) Loose 30 pounds, x legs will dissapear i had the same issue
[mjm7yrm] (score -10, diepte 0) Why do dog owners feel the need to include the mut in non-dog related posts?

=== THREAD 1xj4tj2 ===
SUBREDDIT: r/walking
DATUM: 2026-10-30  SCORE: 17  REACTIES: 52
TITEL: Shoes for walking for planter fasciitis
POST (source_id=post):
Hello, i always feel pain in my heel I git diagnosed with Plantar Fasciitis, could you please recommend a shoes that are VERY comfortable for heels and for walking long distances?  
Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rv1errton9c] (score 11, diepte 0) Let me put it this way… I donated 60 pairs of shoes and bought 6 pairs of Brooks. That is all I wear. If I’m invited somewhere that I cannot wear brooks, I’m not going lol
[19rv1wua7hoea] (score 4, diepte 0) Brooks ghost max helped mine
[19rv5wl82uax1] (score 4, diepte 0) I too have it and wear Hokas everyday. Go to a running store and find what fits best for you.
[19rv93mta4lok] (score 3, diepte 0) Will always recommend getting your feet scanned at a running store if possible and a personal recommendation. 

ASICS Gels, the very big ones, with inserts worked for me. 

Seeing people recommend Brooks and Hoka - both are great I’m sure - they did not work for my foot structure though lol. 

If scanning isn’t possible, then yea trying out commonly loved brands mentioned (the Brooks, Hokas, ASICS etc) and see how they feel for you and also perhaps try inserts too which help that heel cup. 

Good luck!
[19rvjebywcvy8] (score 3, diepte 0) I used to have really bad planter fasciitis. I now wear Finn comfort shoes, but I want to tell you something that I did that I think helped more than the shoes. I bought a product off of Amazon called a prostretch. It is something that you put your foot on and rotate it up and down so that you’re stretching the tendons in the back of your calf. I used it every morning when I came home from work and before I went to bed, but each treatment was only two or three minutes I believe this is what cured my plantar fasciitis.

ChatGPT’s explanation of a pro stretcher

The **ProStretch** is a foot-shaped stretching device with a curved rocker base. You place your foot on it and gently rock backward to stretch your calf, Achilles tendon, and the bottom of your foot. It’s essentially a small rocking platform that helps you control and deepen the stretch.
[19rvzsmpb8ddu] (score 3, diepte 1) They’re saying their heels are painful not they wear heels
[19rvq08x8c2pw] (score 3, diepte 0) I had it. Wore Orthofit shoes for a solid year. I don't have PF anymore.

No affiliation with the company. But they worked for me.
[19rvztxqlwfr6] (score 3, diepte 0) Make sure you get fitted properly. The shoes that helped my plantar fasciitis had me develop Achilles tendinitis 💀 aka hokas
[19rvjjvu7mf2b] (score 2, diepte 1) I feel the same way about Finn comfort shoes. I’ve given away everything else and these are the only shoes I wear now.
[19rvsieivjh6s] (score 2, diepte 1) What's crazy is that a pair of Brooks have me my last case of PF 😬 they didn't work for me. I use Hoka with Sole Insole brand inserts.
[19rva3lg2c7uo] (score 2, diepte 0) The Hoka Bondi 9 might be a good option for you, but it is best to go to a running store and have your feet measured.
[19rvv6fxwj1z8] (score 2, diepte 1) I’m looking it up right now! It really works? I’m going to suggest it to someone I know with this issue!
[19rw1bcmwq210] (score 2, diepte 1) This makes sense. Ever since I started doing weighted calf raises my pf does not act up as much before.
[19rvm7i8pc05e] (score 2, diepte 0) I wear ASICS Gel for walking and Ecco or Cole Haan for work. Ecco shoes tend to last longer and Cole Haan tend to be more stylish.
[19rxq2dwlv934] (score 2, diepte 1) I’ve tried so many Brands and lines within X brand and nothing touches my ASIC Gel-Nimbus with PowerStep insoles.
[19rvnlfxk4q0w] (score 2, diepte 0) im a new convert to ON cloudwave 2.
[19rvnslvvnbgk] (score 2, diepte 0) Danskos, Birkenstocks for slippers in the house.
[19rvp2y9aopfp] (score 2, diepte 0) I’m rocking the Bondi 9 with inserts.
[19rvq4teo4rlu] (score 2, diepte 0) I have debilitating PF. The only thing that works for me is hard plastic heel cups. It was instant relief. All others pale in comparison. When I wear sandals I buy the mephisto Helen’s.   


https://i.redd.it/wwu9jcjgqlyh1.jpeg
[19rvw6poihkn7] (score 2, diepte 0) one suggestion I might make is when you do find the shoes that work, bear in mind the shoe generally changes with ongoing versions. I found a new balance shoe that just works for whatever reason compared to others. I also own 4 pairs of the shoe now. At one point initially I had a glycerin shoe that was perfect only to find later the newer version did not work at all. 🙄
[19rvwa52axjuo] (score 2, diepte 0) Orthofeet
[19rvyjndefdmq] (score 2, diepte 0) Super feet green inserts have worked for me.   
I also recently got a pair of Hokas and my feet and knees and legs have never felt better.
[19rw2moaldk8w] (score 2, diepte 0) Birkenstock sandals changed my life. I was constantly suffering because of the shoes I wore until I bought a pair. Between those, New Balance, and Hoka, I haven’t had a single flare-up in a year.
[19rw9seokbutf] (score 2, diepte 1) Yes, seconding Birkenstocks. I alternate between the sandals in summer and the clogs when it gets colder. Haven’t had issues.
[19rwvviehqbb7] (score 2, diepte 0) Hoka recovery shoes at all times in the house. Outside must have arch support and a salon lift a the heel. My podiatrist told me never ever to walk barefoot or even in slippers. I wear the Hoka slides in the house and they’ve made a huge difference
[19rztfdm404w3] (score 2, diepte 0) Dr Berg’s YouTube video on plantar fasciitis was what cured mine. No insoles or shoes, actually cured it with some stretching. That was years ago and it hasn’t returned.
[19rv2n7y9rl51] (score 1, diepte 0) look up shoes that have a “guard rail”
[19rw3h125zv0l] (score 1, diepte 1) I have problem Achilles heel. My foot doctor suggested Hoka Bondi.
[19rw5h82jwpmt] (score 1, diepte 2) It’s a very comfortable shoe to wear and walk on
[19s3yx6zqupxf] (score 1, diepte 2) I absolutely believe it works.  It was a permanent fix for me.
[19rvmebgpz9oh] (score 1, diepte 0) I just use inserts and pretty much any shoes will work for me if I do that. I’ve logged a ton of miles in my Fly London wedge-heel Mary Janes without inserts, though, if you want something you can wear to work or with “dressier” clothes.
[19rvpye4hc4w4] (score 1, diepte 1) So is my daughter. Might buy some next time but I am over my shoe budget for the year!
[19s60re43mqx0] (score 1, diepte 1) Those are the two that cured mine! Danskos for work and birkies for casual/summer
[19rvopf5vzni8] (score 1, diepte 0) I found that wearing hard shoes, like hiking shoes, for street walks made it worse.
[19rvpvu7kubb6] (score 1, diepte 0) No heals. Stop with the heels unless they are platform type.
[19rw1gubk6p4w] (score 1, diepte 2) Gotcha!
[19rvvzfw5kzb5] (score 1, diepte 1) Heel cups worked for me! The other thing? Rolling a frozen water bottle under my foot every night. The shoes I bought never mattered as much as these!
[19rvv6ra0ots4] (score 1, diepte 0) Best slip on athletic shoes? I can't bend to the shoes because of a bad back. I wear ON clouds 6 now but looking for comfortable alternatives
[19rvxwrqgyx8i] (score 1, diepte 0) Not speaking from firsthand experience, but I had 2 separate people tell me that their podiatrists recommended Crocs for plantar fasciitis.
[19rw6qksiv9oi] (score 1, diepte 1 OP) How is that?
[19rw7c1e998lh] (score 1, diepte 2) Basically cushioned shoes that help with PF can put too much strain on your Achilles (usually because of the high heel drop). Obviously might not be your case but just something to be aware of! I like on cloud the best if you don’t have any over pronation issues. ASICS are what I’m currently in
[19rw58oyrti9t] (score 1, diepte 0) I thnk I'd look for shoes with good cushioning and arch support and try a few pairs to see what feels best. You could compare Nike and Adidas walking options at shopwss. They also have adidas promo this November, including full family fleece if you need some extra gear for the colder months. I'd also check with yorr podiatrist about what supports works best for your feet
[19rwpq20llolg] (score 1, diepte 0) Hoka brand
[19s5su4u0h9z7] (score 1, diepte 1) Me too!  I also wear hokas walking shoes with a very thick sole and an orthotic insert the podiatrist gave me. It was a insert they sold at the office ($50) not something that had to be molded to my feet.  Also please look for stretches to help with pain.
[19ry8ih03869x] (score 1, diepte 0) After years with this issue it seems New Balance 990v6 solved within two weeks. Relief was immediate same day.
[19ryta7qfo7us] (score 1, diepte 0) What about boots? What kind of winter or casual all weather boots that function like a blundstone (which are not great)
[19s06walzjwzk] (score 1, diepte 0) Hoka Bondis did it for me.
[19s0703rpl5mp] (score 1, diepte 0) When I had mine, I wore the Birkenstock slippers all winter even at work… Zermatt. I pretty much wore them for an entire year. lol.
[19s174igiyim8] (score 1, diepte 0) I switched from Hokas to Nike Vomero 18 and I no longer have any ankle or heel pain. These aren't even "walking" shoes, but they have been amazing for my walks. I typically walk 8-10 miles per day. I walked 15 miles recently and had absolutely no discomfort.
[19s26iob2qmyq] (score 1, diepte 0) For indoors or summertime I like Birkenstocks or the Hoka recovery slides.   
For runners there’s a few I’ve liked. My absolute favourite are the Brooks Glycerin GTS. I’ve also used and like the Saucony Guide, Hoka Arahi and New Balance 860. 

Wearing Birkenstocks or Hoka slides around the house was a huge game changer for me as I didn’t realized how much being barefoot was messing me up.
[19s6owwfihbyc] (score 1, diepte 0) I like the Super Feet men's inserts. It helped a bunch on plantar fascitis.

I use stability running shoes. I'm using Nike Structure 26. Saucony Hurricane & Hoka Arahi worth a look.

=== THREAD 9iz5gv ===
SUBREDDIT: r/running
DATUM: 2018-09-26  SCORE: 30  REACTIES: 51
TITEL: Recently started running 3 times a week. Developed a lot of pain on the bottom arch of my left foot. After 2 weeks of stubbornness I went to the doctor, he said I have very high arches and when I land it’s putting a lot of stress on my foot. He recommended proper running shoes and insoles.
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e6njgz6] (score 30, diepte 0) Was your doctor a podiatrist? If not, get a referral to one who can get custom orthotics made for you. That’s probably what he meant by “insoles.” I have very high arches and no over the counter options worked for me. Insurance paid for them 100%. Find a pair of running shoes you like, replace the stick insoles with your new custom orthotics, and you’re good to go. The difference is staggering.
[e6nlg7z] (score 11, diepte 1) My insurance won't pay for mine and my arches are also incredibly high.

I'm practically a velociraptor

How long do the insoles last?
[e6nli68] (score 8, diepte 0) Reduce miles, increase stretches and strengthening for feet and lower leg muscles. See a physical therapy and foot doctor.
[e6nu8oy] (score 7, diepte 0) Plantar fasc? That’s my guess from my own experience. I roll my feet out with a tennis ball/shiatsu foot massager.
[e6nrcuv] (score 5, diepte 0) Go look at barefoot running sub too. I changed to front foot gait. Took a while to get used to, but loving it. Also, use C25K for gradual increase in running.
My Hoka shoes disintegrated after 200km - total waste of money. Bought a cheap pair of trail shoes from Decathlon and just as good.
[e6nv6il] (score 5, diepte 0) I have very high arches and do not need insoles - just get a decent pair of neutral running shoes.

The pain you have is probably Plantar Fasciitis - a very common running injury- get yourself some spiky massage balls and roll your foot on the whenever you are sat down. Also, stretch your Soleus muscle.
[e6nt0eu] (score 4, diepte 0) Was this a GP or a physio? I wouldn't trust a GP with running injuries, my physio understands running and run-specific injuries (and remedies) much better than my GP.

Good luck finding good shoes!
[e6nt15d] (score 4, diepte 0) I'd suggest looking into barefoot running.  It allows your foot to move naturally, and will build strength throughout your foot and leg muscles.
Options like vibram FiveFingers are great for protecting your skin/soles without cushioning/restricting your foot movement
[e6nwdlq] (score 4, diepte 0) You just started running.  Things are going to hurt in the beginning.

I have super high arches as well and I also developed some PF when I got back into running.  With a little bit of maintenance you can take care of that.  As your feet get stronger and you become a better runner this will probably all become just a memory.

Every runner is different, so take this for what it is worth.  I found that part of keeping my high arched feet happy was choosing a running shoe with little in the way of support.  Something like a Saucony Kinvera, New Balance Zante, Sketchers GoRun, etc.  If I try to run in shoes with more tech included I can feel my feet starting to complain.  Similarly, running insoles don't seem to help much (thank goodness).

I tried the super expensive custom orthotics from a podiatrist as well.  They were terrible for running in but they were nice in my work shoes I guess.  In the end it seemed like a waste of $400 out of pocket.  I certainly wouldn't do it again and my podiatrist warned me ahead of time that I probably wouldn't want to run in them.  He was right.
[e6nngqu] (score 3, diepte 2) That’s crummy, I’m sorry. I’m not sure how long they will last but they are incredibly sturdy (I move them around to all my shoes) and I will be shocked if they don’t last years.
[e6nky2s] (score 3, diepte 0) Definitely just get proper running shoes with insoles. In my experience this works great.

Source: have super high arches

Edit: Proper running shoe brands: Nike, Saucony, Brooks, Hoka are the ones I've had most experience with. Asics and New balance also do lighter shoes. Google around your area there may be a running store near you, there's typically on in any reasonable sized city. I know fleet feet is a chain they have near me. At there they'll fit you and make sure you get the right shoe. Be careful with nike new balance and asics if you decide to not go to a running store as they have many shoes that aren't super great for running despite maybe looking it.
[e6nwb08] (score 3, diepte 2) While I agree that the doctor is obviously more qualified to diagnose and treat, doctors don’t typically have good knowledge of running shoes on the market. I worked in a running store for years and our medical partners in the community would often refer patients to us. Sometimes they would recommend a particular shoe but would often leave it up to us to make recommendations based on the diagnosis and what they thought might help (wide platform, stiff or flexible, etc). One of our podiatrists was well known for recommending the Brooks Addiction and otc insoles for pretty much EVERYONE. The Addiction is a stiff, heavy, wide based, motion control shoe that is better suited for overweight walkers or people with severely pronated feet, but he would recommend it for middle school cross country kids with shin splints because he thought of it as a support shoe. 

The employees at a specialty running store won’t be able to diagnose or tell you anything that a doctor or physical therapist would, but their recommendations on footwear and other products can be very valuable. But their 3D foot scanner/treadmill/gimmick won’t tell you anything about your anatomy that your doctor didn’t already tell you.

TLDR talk to lots of people and get lots of advice about products on the market. Only let a doctor diagnose.
[e6nv8je] (score 3, diepte 1) Yes, I agree - this thread is blowing it all out of proportion imho
[e6nwiw0] (score 3, diepte 1) I agree, investing time on the foam roller and foot massager would probably be more worthwhile than going out and searching for a shoe that will magically cure what ails ya.
[e6nquxu] (score 2, diepte 2) I've had two different types of insoles and both have lasted several years. My first pair lasted around 6 years I think, and I've been on my second pair for 3-4 years now. And I wear them in almost all my shoes, so they get used a lot.
[e6nswno] (score 2, diepte 1) I have the opposite problem - super flat feet.

I went to a running shop and got some gait analysis done. Took about 15 minutes. Bought a really good pair of Brooks running shoes and I've been using them with no problems for months now.

They guy in the shop did say that insoles are a bad idea though. He said if you buy the right shoes, you shouldn't need them.
[e6nwsyw] (score 2, diepte 3) Assuming competence all around, a medical professional has informed OP of the particular type of support needed.  The running store has organized, labeled, and priced their shoes so that OP can try several pairs of the requisite type to find the pair that feels comfortable and fits their budget.  So where is the value from the  running store sales person other than anicdotal knowledge of this seasons minor changes from, say, Launch 4s to 5s?  Is there specialty training they receive or is this something akin to the wisdom of the masses from run club?

This sub fetishizes local running stores and honestly, they’re terrific from a “supporting the sport” perspective but the constant referrals are just silly, especially here in light of a pre-existing medical diagnosis.
[e6ny3tw] (score 2, diepte 4) It depends on the store, but all Fleet Feet staff receive ongoing training on common foot pathology, footwear technology, and why a shoe is categorized as neutral, stability, or motion control. Brand reps come in on a monthly basis to train on new models and brand tech. The only advantage these stores have over buying cheaper options online is staff that’s informed, so they do their best to be as trained as possible. It is really not the same as reading reviews online or your local run clubs anecdotal experience. 

But you’re absolutely right, a lot of what people are hyping (the treadmills, gait analysis, pronation assessment, 3D foot scans) are gimmicks used to get you in the door. A “gait analysis” from a running store employee will not be very enlightening. They’re looking for simple, common signs of pronation (lengthening arches, curved Achilles) in order to make a recommendation for a neutral or stability shoe. There’s no way that they’ll be able to tell definitively why OP’s arch hurts.
[e6oalo6] (score 2, diepte 3) That’s all I meant - that doctors know feet but runners that work at a running shoe store know shoes. Doctors don’t know shoes. It just works hand in hand. The runner/shoe expert can tell you which shoe more padded or neutral or which has no arch support etc. no offense but my doctor wouldn’t know the first thing about which shoe to tell me to get. I also have high arches...
[e6nvo2g] (score 2, diepte 1) This.
 
I had pain in my feet too until I went to Vibram Five Fingers.
 
Just don't be foolish and try running 2 miles in them day one. Your calves need time to grow and strengthen.
 
But I've been running in Vibrams for almost 8 years now and I have:  
 
* Never twisted an ankle despite slipping in icy conditions (I used to twist an ankle almost yearly).
* Stopped having back pain after every run
* Stopped having knee pain after longer runs
* Improved my times over running in regular running shoes
 
Minimalist shoes are not perfect.  They have their issues (I've been out several times due to calf pain).  But if you learn how to run in them, and get your body used to them - they are amazing.  Your injuries typically go from long term "bone" injuries to short term "muscle" injuries.
[e6nt2a8] (score 2, diepte 0) You will not find good solution here. You have to find some professional advice from physiotherapist, sport doctor,  and/or running coach. In any case you have to start with strength training, yoga and stretch. Also, you need make test to understood you pronation and buy correct running shoes.
[e6nvg64] (score 2, diepte 0) What kinds of shoes were you running in and how old were they?

One tip that I never would have thought of before walking into a proper running store and having an expert help me pick out new shoes is to be conscious of foot splay. When you run, that pressure you put on your forefoot causes everything to smoosh out, which means you need more space in the shoe than you would while you're walking. For this reason, it's important to go about a half-size up from what you'd normally want in a shoe. I *suspect* that this effect is even greater in people with high arches.

Like a lot of people said, you should really get to a proper running store where you can get help from an expert. I personally have the opposite situation from you, so I can't really recommend any particular products. The good news is that a lot of the better shoes out there on the market are designed for people like you. The bad news is that those shoes tend to be more expensive. At a running store, you're likely to pay a bit of a premium, but honestly it's worth it to get your shoes there at least once just for the sake of the advice you'll get.

One other thing, if they try to sell you on superfeet insoles, don't be put off by the $40 price tag, especially if you end up going for a cheaper option in shoes. Though they're several times the price of the usual insoles you can find in a pharmacy, they're an entirely different ball game.
[e6nw0u4] (score 2, diepte 0) How far was each run and how much running have you done in the past?
[e6nrlzh] (score 1, diepte 2) I've had mine for over 5 years. They are the hard plastic type with a softer covering. I've been really happy with them. Every so often (2-3 years) I get them checked to make sure they still are doing their job and minor adjustments made.
[e6nueky] (score 1, diepte 2) My dad has the same problem, he runs 3 times a week and his customs insoles were made like 5 years ago. If you take good care of them they can last a long while I think.
[e6nuxks] (score 1, diepte 2) My insurance paid for mine and after looking at the bill I can understand why you wouldn't without instance. If i remember right it was 500 dollars per insert and i got 2 sets
[e6nkc8l] (score 1, diepte 0) Obviously everyone is different, but I too have high arches and struggled with arch pain. Your doctor is the best resource, but have you gotten your stride analyzed?

If you're comfortable trying a cushioned shoe, the Brooks Glycerin line has worked wonders for me. I've gone through three pairs in the last four years and never had an issue, aside from tendinitis from overtraining.
[e6o27ih] (score 1, diepte 1 OP) Been looking at the Brooks Glycerin! It seems well-liked. Thanks for the advice.
[e6o934v] (score 1, diepte 2) That really depends on the problem. The majority of people don't have high arches and high arch support in a shoe for someone without them would be super uncomfortable. Most shoes favor flat footedness in my experience. Most other problems can be solved with shoes but not arch pain, I've been running with insoles about a month now and they've helped a ton
[e6o20ep] (score 1, diepte 1 OP) Sounds easy enough. I’m definitely going to look into a running shop and see if they can fit me, I’m in the Columbus, Ohio area so I bet we have something around.
[e6nmvbf] (score 1, diepte 0) Go to a real running shoe store - the one owned by runners. They sometimes watch you run to see your gait and then will match accordingly to a shoe. They will also have the best knowledge for which shoe you need and all the specs therein and whether you need additional insoles etc.
[e6nsy84] (score 1, diepte 1) Agree with this one for sure
[e6ny1ce] (score 1, diepte 1) If OP is going to go the minimalist route, check out Katy Bowman's Whole Body Barefoot book (heck, check ot out even if you aren't). She explains the anatomy of the foot and provides exercises to improve the mechanics of the foot. 

Don't jump into minimalist shoes without preparing for it. That could lead to other injuries. I would not run in barefoot-style shoes without walking in them first, and I would not wear then as everyday shoes without gradually building up to it. After wearing positive-heeled shoes for a lifetime, the achilles may be too weak to handle the extra demands of barefoot running right away.
[e6nw2g9] (score 1, diepte 1) This should be higher. It just sounds like plantar fasciitis and either the doctor didnt explain it very well or his patient didnt listen very well. Not that this really the doctors area anyway, definitely better off seeing a podiatrist for foot issues.
[e6nwci4] (score 1, diepte 1) This this this.
[e6nvwc2] (score 1, diepte 0) You might try foam rolling your calves and Achilles’ tendon and massaging the bottom of your arch with a tennis ball or a foot massager. Your arch is high because the muscle/fascia that holds it together is tight and rigid, so if you can massage it and the connecting network on the back of your leg (calves, etc) you might find some relief once the muscle loosens and lengthens. Do you have tightness anywhere else on your body?
[e6o23ci] (score 1, diepte 1 OP) Average run was about 4 miles as I was still in the building stages of my distance. I haven’t really run before. Did some sports in highschool which would’ve been like 6 years ago.
[e6o7pku] (score 1, diepte 2) Yeah that sounds like too much, too fast.
[e6qamuz] (score 1, diepte 2) OK, this is way too much. Some people can get away with things like this but you obviously can't.  There are a couple different approaches you can take, but I would suggest you start absurdly slow and short. Wait until you're healed before you restart. Find a short distance you can do 3-4 times per week, for at least a month with no pain. Then increase distance 10% per week. Everyone is different and you may need help from a doctor, always smart to follow all the general advice, etc. But going from not running to running 3-4 times per week, 3-4 miles per run is obviously too much for your body.

&#x200B;

Just my 2 cents, but i've done a few marathons and a few Ironman triathlons so i've dealt with my share of pain and injuries.
[e6qcfye] (score 1, diepte 3 OP) I never thought a 4 mile run would be too much. I’m really happy you all pointed this out. If I’m doing 2 short runs and a long run would you suggest like 2 miles, 2 miles, 4 miles to start with?? Or 1, 2, 4?
[e6whedz] (score 1, diepte 4) You need to find a short distance you can run consistently without pain. I don't know what that is, but shorter is probably better. 

Once your pain is gone, maybe start with 2,2,2. Do that a couple weeks and make sure you can do it pain free. Then increase 10% per week. You can increase one run slowly, and that will become your long run. But there's no sense doing a long run yet if you can't even run a couple miles consistently without pain.
[e6o1u44] (score 1, diepte 1 OP) Thanks for the advice. I’ve been looking at the Saucony Kinvera 16’s and that’s what I think I’m gonna go with.
[e6ocqhu] (score 1, diepte 2) The latest Kinvera is the 9 and I like it quite a bit.  If you are purchasing blind, just make sure you can return them as everyone has different preferences.  Good luck!
[e6nxtqz] (score 1, diepte 0) If the doctor did not refer you for any physical therapy, that is a red flag. Undoubtedly, you have some muscle imbalances that will not improve by just slapping orthotics on it. You can even find physical therapy programs for various conditions online and try them to see if they help. The book Build Your Running Body has an injury prevention index that refers the reader to specific exercises for different conditions. 

Do you have a strength training program? Most running injuries are due to some combination of weak or immobile hips and ankles. Check out Jay Dicharry's books for help. Anatomy for Runners will help you diagnose your individual issues and give you recommended exercises tailored to those issues. Running Rewired provides different strength workouts to target the key areas runners need to avoid injury and improve performance. 

Finally, I heartily second the other suggestions to roll out your feet and calves with some kind of roller. It helps, and if you notice some tenderness when you do it, that is a sign you may have a problem upstream that your foot is compensating for.
[e6o264y] (score 1, diepte 1 OP) I do strength train 5 days a week. Thank you for all the resources you suggested and I’m definitely going to get a foam roller.
[e6nl2d2] (score 0, diepte 0) It can be difficult to find a shoe with a very high arch. Don’t get me wrong, there are shoes with high arches but I find an insert more effective.  Good running shoes will make a big difference. If you have a local running store near you I’d go there to get fitted for a quality running shoe and insert.
[e6nvaqf] (score 0, diepte 1) This. If there’s a fleet feet near by they have this machine you stand on and it reads your feet. Arches, where your weight stands, how long your feet are etc.
[e6nq9x5] (score 0, diepte 0) Go to a proper running store and get your gait analysis done. Mention the high arch issue and try on insoles. They should be able to get you sorted.
[e6nted6] (score 0, diepte 0) Try finding a store specifically for running as they will have a treadmill for you to go on so that they can see how you land on your feet while running and what the best shoes would be for you
(2 reacties met lagere score weggelaten)

