# Label-batch batch_0286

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
Schrijf het resultaat naar `batch_0286.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: faf84a, 1wirko1, 2vpfxb).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD faf84a ===
SUBREDDIT: r/loseit
DATUM: 2020-02-27  SCORE: 11  REACTIES: 65
TITEL: I'm 336 lbs. and my left foot is in constant pain because I'm morbidly obese. I need help.
POST (source_id=post):
Hello everyone. I've hit a point in my life where I'm asking the kind folks of Reddit for weight loss advice. I'm currently 336 pounds, 5'8", and 37 years old. I was just diagnosed with a Jones Fracture in my left foot due to many years of extended stress and pressure. I need to lose weight to alleviate the pain, but nothing I've ever tried seems to work. I'll provide some backstory:

I've been overweight since I started first grade. I ballooned up at age 5 and it's been that way ever since.

Both of my parents smoked. My mom smoked while she was pregnant with me. I have severe asthma and my lungs have the capacity of a 9-10 year old boy. I get winded very easily. I've never smoked and I don't hang around smokers. Exercise is very hard for me, especially cardio or anything involving me getting on the floor.

By 2013, I was 30 years old and 343 pounds.

Between 2013 and 2016, I exercised over 2 hours each day and ate less than a 1000 calories. I did this for four years straight. I lost 102 pounds, but I was miserable. I stayed cold and often couldn't think straight.

In late Fall of 2016, I caught severe chronic Bronchitis. I was sick for 18 months, coughing constantly. Of course, my weight immediately came back because I couldn't exercise at the same level.

Since the summer of 2018, my weight has crept even higher, right back to where I am now. I watch what I eat, count calories, avoid carbs, and use dumbell weights to exercise with. My left foot gradually got worse over time, though.

Today, the Jones Fracture causes severe pain on the outer edge of my left foot. I also have plantar fasciitis in that same foot. My arches are very high and I have a very hard time finding shoes that fit me. As if I didn't already have enough problems, I have kyphosis in my back and my left arm has a nerve issue which causes me severe pain when I raise it above the nipple line.

My blood work is solid. I don't have high blood sugar. I'm not pre-diabetic. I have low cholesterol. If not for being morbidly obese and an asthmatic, I'd be relatively healthy.

Can anybody help me? I don't know what to do. Any guidance would be appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fixt603] (score 26, diepte 0) Exercise is irrelevant to weight loss.

Eat 1500 calories a day. That means getting a food scale and weighing absolutely everything you consume that isn't water. Get nutrition data from the USDA food database. Record every stolen french fry or handful of grapes. Record it in an app like Myfitnesspal or Lose It or Cronometer.

If you aren't losing weight then you aren't eating 1000 calories, end of story. You are not the exception to the law of thermodynamics. You're eating too many calories.
[fixrjcx] (score 19, diepte 0) Hi Jared ...

**How to get started losing weight:**  https://www.reddit.com/r/loseit/wiki/quick_start_guide

I suggest to you to follow that guide and that timing.  It's how I lost my weight and it's mostly how I'm keeping it off for almost 5 years now ... same method with small variations that don't matter much.  

I was 51 when I started.  I did have diabetes and a lot of base education on both exercise physiology and nutrition.  As a constant weight fighter, I've picked up a lot of knowledge.   One thing that helped me was to **presume that I don't actually know everything that I think that I know.**   As you can't teach someone anything if they already think they know all about it, to be open minded about something is to understand your knowledge is incomplete and not yet solid.  

For example, you did not gain weight in 2016-2018 for lack of exercise while eating 1000 Calories a day.  I'm sure that you're sure that you did, and I'm also sure that you were eating much more than that.  

For another example, I was 298 pound 15-year diabetic twice educated with 10-week nutrition and lifestyle courses (that I did well in).  I was sure, absolutely sure, that my genes and physiology were preventing weight loss.   When I started to succeed at this in 2014, I thought it very likely that any weight loss would be limited and temporary (but I was starting to hope because I met all these fine people online who had the same impressions and yet found lasting success).  

I assert to you that you can lose all of your excess weight without any additional exercise.  Weight loss is in the control of your food, no additional exercise is required.   People in a coma can lose weight with calorie control.  

This isn't to say that exercise or regular physical activity of some kind isn't necessary for good health, but that it simply isn't necessary for weight loss.   Weight management and fitness management are two different challenges with two different solutions -- we humans frequently conflate them in our head.

I hope this helps and welcome to /r/loseit!
[fiy7bs8] (score 17, diepte 6) Respectfully, if you’re gaining weight, you’re not doing calorie counting accurately. This subreddit is focused primarily on weight loss, not fitness, which is why people are telling you that you don’t need to exercise to lose weight (which you don’t). If you want exercise advice with your injury, there are a number of subreddits more focused on fitness that may have suggestions. 

Just know that your OP is very emblematic of something seen constantly on this sub, which is people insisting that they’re gaining weight in spite of doing CICO, when 99.999% of the time, they are not accurately or correctly doing CICO.
[fiy9i7r] (score 16, diepte 2) You're right, that was poor wording on my part.

I was just thinking that here's a person who needs to stop focusing on working out and handle their food intake as a primary goal.

But "irrelevant" is not the right way to say that.
[fixpi2p] (score 15, diepte 0) I would try to work with a doctor and nutritionist.
[fixyp09] (score 13, diepte 2) You should be losing a bit of weight on 1500cal/day, even with little to no exercise. Either you're not tracking accurately (weigh everything on a scale in grams to be sure), or something much more medical is wrong.
[fiyv8sa] (score 13, diepte 2) 330lb people don’t starve. 

They might be malnourished if they aren’t getting the full range of vitamins and minerals, they might be hungry as hell, and they might be miserable. But they don’t starve. 

The reason we can survive at a calorie deficit is because we ‘pre-ate’ the food we needed and stored it for later.
[fiy18ho] (score 12, diepte 6) Exercise cups are not remotely accurate. You're eating more than you think.

You want advice for exercise but you can't out run a bad diet.
[fixrjyr] (score 10, diepte 2) If a doctor has been no help, you either arent helping them treat you enough, or you should find a new doctor to work with.
[fixu1gi] (score 10, diepte 2) Then you aren't tracking accurately. Are you sure you track all your liquids, condiments, oils, etc.?
[fixx3ql] (score 8, diepte 4) Are you weighing your food?
[fixrgur] (score 7, diepte 0) Dude.
Diets dont work.  Dont diet.

You dont need to diet to lose weight.
Track your calories.
Your first step is 2000 cals In daily limit.
200 cals Out in dedicated activity (see what you can do, google its work (cals used) get started.

Realistically stick to that. No food restrictions, calorie limits.  In 2-4 weeks, try reducing your cals IN to 1800 and your cals OUT to 400 or even 500.

And keep at it, in 2-4 weeks adjust again.

Your long term goal should be 1500-2000 cals in daily max, and 1000-2000cals out in dedicated activity. (Not normal daily body use, not walking at work, activity you commit to to use calories).

Honestly its going to be hard in the beginning, but after several months and 100lbs gone you will be seeing the changes to motivate you and your body will have new strength and metabolism to help you as well.  

Everything that makes it harder for you is either an excuse you use, or an adaptation you make, it doesnt matter how valid.  

The best personal advice I can offer that worked for me is everytime you want to eat over your cals or need a break and a snack, use up the calories FIRST!  Dont tell yourself you will burn the cals after.  In the beginning it helped me stay on track, now half a year in it means 7/10 times i want to over eat or under perform I dont because i use the calories first, and wait hours or a day to get the treat and usually dont want it by then.
[fiy9civ] (score 7, diepte 1) Second comment because it is not related to my first.  Exercise is NOT irrelevant to weight loss.  It is not necessary for weight loss, but it is definitely not irrelevant.
[fiy8p0c] (score 7, diepte 0) Exercise won’t help you lose much weight and you risk damaging your foot further by trying to exercise. 

Weight loss happens through eating less food. If you were truly eating 1500 calories a day you would be losing weight at a good rate already. How long have you been eating 1500 a day for?
[fiyay4q] (score 6, diepte 8) Sorry, autocorrect fail. I'm on my phone.

Measuring cups are not remotely accurate. You have no idea if your meal is 1000 calories if you only use measuring cups.
[fiz3d37] (score 6, diepte 8) How exactly? Measuring cups *aren't* accurate, and stating that fact isn't dickish.
[fiy93dn] (score 6, diepte 2) A 1500 calorie limit is  way too low at 330 lb.  Start with at least 2000 calories.

If you have been eating 1500 calories a day for more than a  couple of weeks, and you are not losing weight, then you are definitely not eating 1500 calories a day, and you need to measure your food far more accurately.

As far as weighing goes, weigh yourself every day on a reliable digital scale, first thing after you pee.  Ignore the number, but write it down, and keep a running average.   You will then be able to accurately be able to see how fast you are losing.
[fiymcv4] (score 5, diepte 10) Take that half cup full of yogurt and weigh it. I bet it doesn't equal the grams/serving on the side of the container.
[fixtkng] (score 5, diepte 0) Look on YouTube for exercises to do while sitting.   If you get winded in 10 seconds, then go 20 seconds the next day.  It’s the only way to get better.

My asthma symptoms have decreased greatly since I’ve been exercising regularly.  When I started I could only do 20 minutes on a treadmill at 1.5 mph.  I also have the same kind of fracture (did it twice!) and plantar fasciitis.  There are also foot yoga or plantar fasciitis exercises that would help you. 

You have to remember you’re only competing/improving yourself.  Don’t go all out at first because you will fail.  

Small changes win the race.  Good luck to you.
[fizzp9s] (score 4, diepte 0) 1000 calories a day for 4 years plus intense daily exercise and you only lost 0.5 lbs a week starting from 340? 

[x] doubt
[fiycvn4] (score 3, diepte 10) Can you be sure that there's no air bubbles? Is it perfectly even to the top of the cup? What about solids that can't perfectly fill the cup? Are you sure that measuring cup Brand A holds the same amount as Brand B? Since nutritional data is computed officially by weight are you sure that whoever told you what calories are in 1 cup of yogurt is correct?
[fj0faw2] (score 3, diepte 3) Agreed.  However, a 1500 calorie a day diet for someone who is 330 lb is a very bad idea.   At 330 lb, you can lose 3-4 lb per week (once it gets moving) at 2400 calories a day.   

I was trying to emphasize how bad the 1500 calorie a day advice is, and I used the wrong wording.
[fiyagcl] (score 3, diepte 3) Thank u for b pointing that out
[fiy1h76] (score 3, diepte 2) I agree with the seated exercises - and you can always up them by adding weight (hell soup cans can be an added hand weight).  I started at 360 and then got to 336 before joining weight watchers and now I’m down to 210 (switched to CICO), so it’s totally doable.  My philosophy these days is that I’m eating for the weight I want to be and loving myself all the way down the scale and being patient with the process.
[fiybp6w] (score 3, diepte 4) Its light movement in the water. It's easy on your joints and not stressful on your body.
[fiyfsg1] (score 3, diepte 5 OP) I'll see if I can find a local pool. Thank you.
[fiyb0q7] (score 3, diepte 1 OP) What is macro ratio? Never heard of it.
[fixp9rs] (score 2, diepte 0) Any advice from doctors?
[fj0pqa3] (score 2, diepte 4) I’d say ‘not necessary’ rather than ’a very bad idea’. 

If it’s manageable, then it’s not dangerous. The problem is that dropping to 1500 from the sort of level that gets you to 330lbs might be difficult psychologically, which might mean they binge or quit entirely. 

What works is what’s sustainable. If 1500 is sustainable (short term, for weight loss) then it’s fine. If it’s not sustainable then it doesn’t work and should be avoided.
[fj0r5wi] (score 2, diepte 5) I guess I just disagree with you.  I look at people on this subreddit who are 300 plus pounds and starting at 1500 calories a day, none of whom are achieving any better weight loss then I achieved at 285 lb and 2400 calories a day, and I say that 1500 calories is just ridiculous.
[fixyv82] (score 2, diepte 1) Good idea. There are plenty of seated exercise routines out there, and movement is movement.
[fiyxwkj] (score 2, diepte 6) You should check out any exercise classes they do at your pool. My pool runs a number of different classes, and they attract people of all ages, abilities and body types. Exercising in the water is very low impact, and many of the classes I’ve seen are in the shallow end of the pool - meaning that you don’t actually need to know how to swim.


You should also check with your doctor for recommendations ion what types of activity are suitable, given your injuries.

Good luck! You’ve got this :)
[fizcgi0] (score 2, diepte 8) I’m so sorry that you’re feeling discouraged by the response. You’re doing great by seeking advice and starting to make changes to improve your health!

Something thing to keep in mind... sometimes people are trying to be helpful, but they don’t realise that their tone is condescending (especially on the internet). When someone says something that I find overly critical or otherwise hurts me, I try to consider that maybe they didn’t have the intent that I ascribed to their words/actions. It helps alleviate some of the ‘sting’.

A few more tips, in case any of it is of use...

-I’ve heard of people that have physical limitations walk in the shallow end of the pool. It is lower impact than normal walking. You could also use some kind of floatation device (e.g. pool noodle, flutter board) to take more weight off of your feet and legs.

-A fitness tracker, like a Fitbit, might make your fitness journey more fun. I have one that has heart rate monitor, so it (roughly) tracks all activity not just walking. The calorie counts are notoriously inaccurate, so I don’t really rely on them to modify my eating. I just like seeing my increased activity translate into burning more calories. 

-On calorie counting... if you’re sure that you’re counting accurately (I.e. tracking everything and weighing everything out) and you’ve plateaued over a few weeks, lower your calories some more. I think a slow and steady approach is more sustainable in the long run. So you could lower by 100 calories for a couple of weeks, and see how it works. Then lower some more.

-Remember that weight loss is not linear. I like to weigh myself daily and keep track of averages. 

-In terms of controlling caloric intake, I’ve found that:
1) intermittent fasting can help. I don’t have a strict window like some people, but I find that having fewer meals (that are a bit bigger) is more satisfying.

2) Protien keeps me fuller for longer. Chicken breast and eggs are great!

3) vegetables. Make sure that they are a part of every meal. 

You’ve got this!
[fiyax20] (score 2, diepte 0) Just wanna point that macro ratio is very important , don't give up , everyone is giving good advice 🙏
[fiyg10q] (score 1, diepte 12) In cups. I've never seen that, except with a weight beside it.
[fiys5z7] (score 1, diepte 8) I'm not the person calling people dicks. Maybe look in the mirror for this advice.
[fiz24vw] (score 1, diepte 9) Well since I haven't ridiculed anyone who came to this sub asking for advice, I feel pretty confident that I am not. Or do you think pointing out bad behavior is the same thing as bad behavior? How irrational.
[fj1h02x] (score 1, diepte 10) i agree, i also thought this guy was pretty pretty douche with his answers. The guy is going through a tough time, the least u could do is use a little compassion with your answers.
[fiz59vc] (score 1, diepte 10) I don't think they were making fun of OP. I think it's obvious OP is in denial about their calorie intake- maybe they need less nonsense.
[fj0s8gk] (score 1, diepte 6) We probably don’t disagree that much. I’d prefer to lose weight on more food too. But just because it’s not our preference, doesn’t mean it’s bad.
[fj0sl05] (score 1, diepte 7) It's not just about preference.  It's about results.  If you lose 3.5 lb a week on 2400 calories a day, and 3.6 lb a week on 1500 calories a day, it can easily be concluded that 1500 calories a day is well below the point of diminishing returns.   When you are depriving yourself with no additional benefit, that is a bad thing.
[fj11ark] (score 1, diepte 8) Meh, you can never really tell how much actual fat someone is losing given the variables.
[fiy9y1c] (score 1, diepte 3) Continuing your train of thought...

It takes time for your body to recruit fat cells to start providing energy.  In the meantime, your body will shut down as much as it possibly can.  Exercise at the beginning of a calorie deficit is self-defeating because your body will fight you tooth and nail every step of the way. 

You are best to wait to lose about 20 lb, and then start adding walking as exercise, or in the case of someone with an injured foot, I might lean toward something like aquafit until it heals.
[fiy5qxu] (score 1, diepte 0) Try swimming. Aquafit classes are still great excercises  and low impact.
[fiyavqk] (score 1, diepte 1 OP) Unfortunately, I can't swim. I've tried to learn multiple times.
[fiyazql] (score 1, diepte 2) You dont really need to know how. It's usually in the shallow end and you can stand at the bottom.
[fiyb6ao] (score 1, diepte 2) Probably my English , I apologise , knowing your protein / fats / carbohydrates
(17 reacties met lagere score weggelaten)

=== THREAD 1wirko1 ===
SUBREDDIT: r/weddingplanning
DATUM: 2026-09-17  SCORE: 37  REACTIES: 63
TITEL: Shoe Dilemma
POST (source_id=post):
I’m a 6’3” future bride with size 13 feet, and I’m seriously struggling with what shoes to wear on my wedding day. I really don’t want to wear heels because I don’t want to be even taller than my soon to be husband  
.  
I was planning on wearing a brand-new pair of white Birkenstocks with my fancy wedding dress, but everyone is giving me shit for it. I’ve been having such a hard time finding flats or even a cute kitten heel in my size that I actually like.

Do I ignore everyone and rock the Birks, or find something inexpensive to wear for the ceremony/pictures and change into the Birks afterward?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pacnffp] (score 82, diepte 0) Everyone else can, kindly and with the utmost respect, fuck off. Shoes are not a communal decision. Presumably you'll have a long gown that will cover them anyway?

This choice affects no one else. Do they want to pick your underwear too?

I hope you wear the birks and stay comfy, friend!
[pacr34d] (score 25, diepte 0) https://preview.redd.it/iw3vcnttn2qh1.jpeg?width=1206&format=pjpg&auto=webp&s=7096a058d843d6af1e702d545402b64a9f2ee3cb

  
i love this style for an elevated birk
[pacw5k8] (score 25, diepte 0) Light up sketchers
[pacti1h] (score 18, diepte 1) https://preview.redd.it/v8c4lfr3q2qh1.jpeg?width=3523&format=pjpg&auto=webp&s=9351633a7a90a7aac88fd54d94c62a62dbdf94a3

  
I wore valentines converse with my dress and I couldn’t have been happier with that choice!!
[pacq0m8] (score 15, diepte 0) I’m wearing converse with my dress 🤷‍♀️ wear what you want
[pacw0yj] (score 9, diepte 0) I wore doc martens with my dress. Do what makes you comfy and happy 😊
[pacnzro] (score 8, diepte 0) See if there’s anything like a summer sandal that’s comfy to walk in and girly enough to go on your wedding day. 

Ultimately it’s your wedding day and you do what you want to. I opted for heeled abd because my skirt covered it anyways, I took them off halfway through photos because my feet were crying. If wear whatever shoe you’re opting for in to make sure you’re happy to keep them on for hours 

Congrats and I’m sure you’ll look stunning on the day! x
[pact43l] (score 8, diepte 0) I’m wearing Birkenstocks, too!! Do what you want. It’s YOUR wedding.
[pad2h70] (score 7, diepte 1) I wore these little heels for photos & the ceremony and then immediately switched to converse 🙂‍↕️ zero regrets here!

https://preview.redd.it/93mr5gn8y2qh1.jpeg?width=5725&format=pjpg&auto=webp&s=e00e5e81a951739ee32c277c37b61f095e70fbb9
[padogbg] (score 7, diepte 1) Heelys 🤔
[pad04y0] (score 7, diepte 0) Birk it out girl and kindly fuck what everyone else has to say. If they have such a problem with your footwear you can have less plates to pay for
[pacp12s] (score 6, diepte 1) Those are so cool but the prices are insane. You can get designer heels for those prices lol
[pacyqzs] (score 6, diepte 2) I think you could craft something just as pretty if you have a limited amount of craftiness and save 99% of the money.
[pad1yxu] (score 5, diepte 3) Etsy also sells clip on flowers and other things to jazz up shoes, even easier haha
[paddflg] (score 5, diepte 0) I wore white vans covered in pearls! Cute and comfy. Got them off Etsy. I’ve even worn them after the wedding a couple times. I love them.
[pacmkad] (score 4, diepte 0) My local shoe repair place has some solid options in women's shoes, over size 10
[padaasl] (score 4, diepte 1) This is what I wore to my wedding!
[pacx4z0] (score 4, diepte 0) Wear what you want . It’s your day. I wore lime green boots lol.
[paco6wv] (score 3, diepte 0) If you have the budget for it, Danielle Frankel did a collection of beautiful [bridal Birkenstocks](https://www.daniellefrankelstudio.com/collections/birkenstock-x-danielle-frankel) ☺️
[pacruxb] (score 3, diepte 0) Ignore them! Get what you want.
[pad2b8h] (score 3, diepte 0) Look for ballet flats…lots of brides are switching to them for the reception.
[padovql] (score 3, diepte 1) I also wore white vans! And I had the guys all wear black vans. That was part of the groomsmen gifts, win win!
[padb4vc] (score 2, diepte 2) Love it! i had a pair and i always thought they were so beautiful, the shade of pearl is just perfect
[pacrou8] (score 2, diepte 0) Size 11 with a shorter spouse checking in. I'm wearing embroidered converse I ordered from Etsy. It's no one else's business what shoes you wear. Be comfortable and enjoy that you'll be able to wear your Birks again.
[pacrxjf] (score 2, diepte 0) I’m wearing a small heeled sandal but changing into converse after the ceremony. Truthfully I don’t think anyone will even see my first pair of shoes! 

Wear what makes YOU comfortable! Heels are definitely not a requirement. A lot of brides wear cowboy boots and no one complains about that. Why couldn’t you wear a shoe that you like and are comfortable in too??
[pactzx3] (score 2, diepte 0) I wore sneakers and no one knew until I showed them off. Wear whatever you’ll be comfortable in.
[pacu9xd] (score 2, diepte 0) I wore imported from Europe healthcare worker birks! Better grip, and came in black with a red stripe near the bottom (my wedding colour)
[pacvf20] (score 2, diepte 0) Wear the white Birks, sis. It’s very you and anyone who is giving you a hard time for it doesn’t know you very well 😉
[pacyiic] (score 2, diepte 0) Have you checked on Betsey Johnson’s site? I think some of hers go up to a size 13 and she has a bridal line. 

I sometimes have luck at Nordstrom rack too. 

As a fellow woman with big feet…. Wear what’s comfortable and fits! 🤍
[pad26bs] (score 2, diepte 0) I wore glittery keds with my gown. Rock the comfy shoes babe. The only person that choice affects is YOU and it’s lovely not having to have aching feet from an entire day of heels.
[pad765m] (score 2, diepte 0) wear whatever you want and everyone else can deal with it lol. I plan on wearing sneakers. I want to be comfortable and my dress is literally 7 layers of tulle nobody is seeing ANYTHING under my poofy girl.  And if they do? IDC I would rather wear a pair of shoes IK my feet can tolerate then be a grump 30 mins into my day.
[paco8ja] (score 1, diepte 0) There are tons of cute options for flats. Can we see the dress?
[pacoquy] (score 1, diepte 0) Nobody will see them anyway. If you want to wear birks, go for it! But if you want some flats maybe we can help find some
[padid4f] (score 1, diepte 1) I did this too (except my sandals were flat)
[pacrz74] (score 1, diepte 0) What about a pair of flats or dressy sandals? Personally I felt like my shoes showed a lot during the day, like during our dance and in pictures. I also had a fitted dress with a slit so that was part of why. If you have an a-line dress that will totally cover your shoes or your wedding fits the birks vibe (mine wouldn't have) then go for it!
[pactajm] (score 1, diepte 0) Don't worry about your height. Just wear what makes you happy and comfortable! I wore sparkly white sneakers underneath of my wedding dress. But I only put those on once we went out. I actually walked barefoot down the aisle. Because I've never been able to stand shoes. :)
[pacv6ye] (score 1, diepte 0) Get the birks!!! I wish I did. I got the same reaction and ended up not getting them and I regret it. No one even really saw my shoes until I showed them. It’s better to be comfortable
[pacwbvo] (score 1, diepte 1) Excellent contribution.
[pad15lv] (score 1, diepte 0) Something like this, if you like it!  [https://www.dsw.com/product/touch-ups-by-benjamin-walk-paula-sandal/502302?activeColor=710](https://www.dsw.com/product/touch-ups-by-benjamin-walk-paula-sandal/502302?activeColor=710)
[pad19nn] (score 1, diepte 0) I’m wearing shiny gold adidas runners. You’re the bride. You literally get to do whatever you want, including deciding on your footwear. Birks sound comfy AF tbh 💁‍♀️
[pad248l] (score 1, diepte 0) Definitely go with the Birks, but make sure to wear them around your house for a few weeks before to break them in.
[pad391p] (score 1, diepte 0) It rained on my wedding day and I wore my docs and forgot to change out of them when we got to the reception venue. I realized half way through the first dance that I was wearing the wrong shoes. 

In hindsight those were the only shoes that actually made sense for me to wear lmao they're my favorite. 

WEAR THE SHOES. Get a cute pedi to match
[pad3o85] (score 1, diepte 0) Wear whatever you want. I love the idea of Birks.
[pad4h2c] (score 1, diepte 0) I got a pair of suede emerald green converse to match my velvet emerald green bridesmaids dresses
[pad7uo2] (score 1, diepte 0) Some ballerina slipper-like shoes would be super cute. White satin flats!
[padhaow] (score 1, diepte 0) I am wearing heels for my ceremony but then immediately changing into white platform vans with little pearls on them. If I have any discomfort or doubts on the heels, I am wearing the vans the whole time. You do you!
[padiq9o] (score 1, diepte 0) Ignore the haters! I'm planning to swap to those white rubber birks for my reception so I can dance without any foot pain! Nobody will even see the shoes in your gown!
[padkozs] (score 1, diepte 0) Is a barefoot or pretty flat sandal an option?
[paduawa] (score 1, diepte 0) Wear whatever you're comfortable in! 

I'm planning to get sparkly sneakers because I'm a klutz and don't want to risk falling on my big day.
[padxq8x] (score 1, diepte 0) Wear what you want. Other people don't get to shame you for it
[paepln8] (score 1, diepte 0) White high tops with rhinestones
[paewiqi] (score 1, diepte 0) Is the dress long? If so, go with the birks. No one is going to see them.

Remember it's your day. It's not theirs. They are coming to celebrate your marriage. You do you.

Wear something you are comfortable in.
[paezrx9] (score 1, diepte 0) No one focuses on the shoes.   

I'd actually see if I could find ballet flats.   They have no heels and look good with a white dress.
[paferh7] (score 1, diepte 0) Wedding photographer here, truly shoes don't matter except for your detail and getting ready pictures. Otherwise, I never see them in photos. You could have a cute pair just for those photos if you wanted, unless you don't care about those, then just do something comfy to actually wear for the day, especially if a long or big dress and you won't see them. I actually had two brides just go barefoot even during their ceremony, couldn't even tell, know one knew except her bridesmaids and photo/video.

I understand your dilemma personally though too. I'm engaged and my fiancé is the same height as me. I'm probably just going to find a cute pair of sandals/flats that are comfy. Then will change into fun white sneakers and a shorter/fun dress for the reception because I love to dance but not in a ballgown and heels.
[pafmkuf] (score 1, diepte 0) If you're a sneaker gal you can customize a set of wedding converse! I'm the exact opposite at 5'1" lol but I've got a set of boots for the ceremony and a GORGEOUS pair of customized white converse for the reception that I'm so excited about.
[pafoop5] (score 1, diepte 0) If you want to wear the Birkenstocks, I say wear them. You want to be comfy and feel like you.

My husband is the same height as me so I wore a short block heel for the ceremony only and then changed into custom dunks in our wedding colors for all of our other pics - my dress was short since we eloped in Vegas and I wanted to be able to move around comfortably. 

You do you!!!
[pagijch] (score 1, diepte 0) danielle frankel birkenstocks are on sale 😭
[pagq7kj] (score 1, diepte 0) I bought a beautiful pair of heels that I loved so so much, and not a single person saw them because my dress was so long and then my feet hurt so bad that I switched to a pair of ugly flip flops for the reception lol. Wear whatever you want! No one noticed my shoes.
[pagry5s] (score 1, diepte 0) BRIDAL CROCS
[pah9sum] (score 1, diepte 0) My daughter wore custom Chuck Taylor Converse for her wedding day. They were her something blue and had the date, married name etc… Her dress was very elegant. The shoes were very her. She told me that was the best decision she made when it came to her wedding. She ordered them online. She and her husband are the same height.
[pahc1sa] (score 1, diepte 0) Do what makes YOU happy and comfy. They'll have their chance to wear whatever fuckin shoes they want at their weddings, this one is yours. I wore converse high tops and my husband wore air force 1s, there's no rules and the only ones who get an actual say in the whole thing are the bride and groom, everyone else can fuck off 😁😁
[pahcdo4] (score 1, diepte 1) https://preview.redd.it/ecvlo557f6qh1.jpeg?width=6016&format=pjpg&auto=webp&s=f73f7d99175fc602f33a9a44bf93c10ade35d988
[paioq7a] (score 1, diepte 0) Dolce Vita, Sam Edelman, Long Tall Sally, Macys, and Nordstrom all stock cute size 13 flats. Amazon also has some good options. I just found FSJ shoes specifically for bridal flats, I haven’t tried them but I’m going to order some. I’m a size 14 so I truly feel your pain.
[pao6ccs] (score 1, diepte 0) Wear the birks! 100% comfort is more important, and I think they’ll look fine (not that they’ll be all that visible anyway.
[papcz8a] (score 1, diepte 0) Your choice! Rock the birks! 
Some other ideas...check out Pinterest, Etsy...you might be surprised!
I did barefoot wedding shoes myself as I'm 6'0.
[pdzl178] (score 0, diepte 0) Hi! First of all, do not let anyone make you feel bad about wanting to be comfortable! However, you definitely do not have to settle for Birkenstocks just because it is incredibly hard to find beautiful size 13 flats or kitten heels off the rack.

I highly recommend going the custom route. We commissioned our wedding shoes from Prome and Theus, and it was honestly the best decision. They cater specifically to unique sizing and special requirements, so designing a gorgeous, elegant flat or kitten heel for a size 13 is absolutely no problem for them.

What makes them unmatched is that they have a licensed foot and ankle specialist on the team. Their shoes are orthotic-informed with biomechanical arch support, meaning they do a precise clinical assessment to create a beautifully engineered design perfectly tailored to your feet. I actually survived 6 plus hours of standing, walking, and dancing on my wedding day without any foot pain!

Also, since you mentioned not wanting to be taller than your soon-to-be husband, they can actually solve that exact problem! They custom-built a discreet "Quiet Elevation" lift into my husband's shoes so he had perfect posture and felt totally confident standing next to me. This means you could even wear a small heel if you wanted to, and they can adjust his shoes so he matches your height perfectly!

They offer incredibly thorough remote measurement consultations, so you can get a perfectly fitted pair no matter where you are located. They also recently relocated to a fantastic new factory and showroom headquarters in Marikina. Skipping the shoe struggle and investing in true master craftsmanship that will make both of you look and feel amazing is 100 percent worth it!

=== THREAD 2vpfxb ===
SUBREDDIT: r/Fitness
DATUM: 2015-02-12  SCORE: 71  REACTIES: 59
TITEL: Want some new workout shoes? Amazon has 25% off sale for President's Day this weekend.
POST (source_id=post):
I've had my eyes on the [Adidas Adipower weightlifting shoe](http://www.amazon.com/adidas-Performance-Adipower-Weightlift-Trainer/dp/B00Q047LLQ) for some time now as several guys at my gym swear by them, so I finally picked them up today for about $140 shipped + tax (stupid interstate commerce finally kicking in). If you were looking at the "step down" model – [the Powerlift](http://www.amazon.com/gp/product/B00ASSEXP2/ref=ox_sc_act_title_1?ie=UTF8&psc=1&smid=ATVPDKIKX0DER), that gets even cheaper ($68 for the black).

Anyway, the discount text says "Shop shoes and get 25% off Presidents Day Sale items Enter code 25OFFPRES at checkout. [Here's how](http://www.amazon.com/gp/promotions/details/popup/A1DOD5KJA777JA) (restrictions apply)"

The main restriction is that it obviously needs to be in stock and sold from Amazon, not third party.  [Here's the full listing of eligible items.](http://www.amazon.com/l/10778477011/ref=amb_link_429937642_3?_encoding=UTF8&rh=p_6%3AATVPDKIKX0DER&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=hero-quick-promo&pf_rd_r=1Y5ATF67AVNJX29G83EP&pf_rd_t=201&pf_rd_p=2037185282&pf_rd_i=B00Q047LLQ)

Hope this helps someone else!  Finally, I have no idea if this works outside the U.S. If so, drink a beer for our dead presidents and go treat your feet!

EDIT: Mini-review: Just wore the Adipowers for the first time this morning.  As others have stated, there is a noticeable increase in grip and stability.  The last few reps of the last few sets I notice sometimes my knees don't travel in an straight line, sometimes coming inward and/or wobbling slightly (doesn't feel great, and I know its not good form).  That did not happen today.  
My main reason for purchasing these was that I wanted to take weightlifting more seriously after having some fuckarounditis for years.  FWIW I also got some blue rehband knee sleeves about two weeks ago (many others on fittit and my gym have recommended) and together with the shoes, squats felt great today.  Perhaps I'm overcompensating?  Maybe, but I sure as shit didn't enjoy the tickle that used to hit what I assume is a tendon in my left knee while in the hole.  After dropping the weight, working on form, and getting some fancy gear, I feel great, and that's all that matters to me.  

Oh and I PRed deads today, so I enjoyed a protein cupcake the woman at front desk offered me.  High fives for everyone.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cok113p] (score 7, diepte 1) Because weightlifting shoes are fucking awesome for lifting weights. Who cares what your gym shoes look like?
[cojqqpm] (score 5, diepte 0) They don't ship to Quebec. Can I still have a beer? I'll make sure it's American
[cojqqs4] (score 5, diepte 0) Just want to throw in my unsolicited advice and say I love my powerlifts more than my adipowers.
[cokeah7] (score 5, diepte 1) If I was to pay 40 for a regular "sports shoe," why not just go up the extra 25 for the POWERLIFTS?
[cojy14v] (score 4, diepte 1) Hmm, can you say why?
[cojyosb] (score 3, diepte 2) I love my adipowers, totally worth the $200 I paid.
[cok384h] (score 3, diepte 2) i like the smaller heel height.  this is very subjective, the adipowers definitely feel more stable but the height just changes my levers to much.
[cok37dr] (score 3, diepte 2) my adipowers are half a size to big, but that doesnt seem to be an issue because my feet dont move around at all.  The reason i like the powerlifts is because they have a smaller heel.  I find my knees try to shoot out to much or something in adipowers.  Im sure if i used them more it would get better.
[cojwty4] (score 3, diepte 0) I have a pair of the Adipowers. You are going to love the incline they give and the stability of a non-compressing flat sole. 

Squatting ATG feels amazing with these.
[cojy0jg] (score 3, diepte 0) Dude! Awesome, thank you! This is what I've been waiting for since I missed the Christmas sales. Ordering now.
[cok1ft2] (score 3, diepte 3) The raised heel makes squatting more mechanically efficient and allows most people to go deeper that they would be able to otherwise. They're also great for pressing because they given you more stability on the floor. They're worn by basically 100% of elite Olympic weightlifters for good reason.
[cojr0go] (score 2, diepte 1 OP) Noted.  I've only ever squatted in Nike Frees (hated it) or PF Flyer Bob Cousy's (not bad), but I thought I'd try something new as I'm trying to take this a bit more seriously these days.
[cokeyjj] (score 2, diepte 3) Thanks for answering, that makes perfect sense.
[cok15x6] (score 2, diepte 1) Why do you like them better? Also is there any notable size difference? I accidentally went too small on my powerlifts and am worried sizing up on adipowers would be a mistake if they run larger.
[cokcaq1] (score 2, diepte 3) Sorry to bug you, but are you saying that the adipowers run half a size *larger* than the powerlifts?

Or are you saying that they run half a size larger than your normal size?
[cokdltf] (score 2, diepte 4) half size larger than what i normally wear.
[cok1de5] (score 2, diepte 1) I've *heard* that the Powerlifts start to have some give up around 400#. I wouldn't know firsthand though because I don't squat nearly that much. Just something to consider.
[cok36o5] (score 2, diepte 2) Im only at 350 squat right now, and the adipowers feel more stable but it just has to much heel for the way i squat.
[cokadw0] (score 2, diepte 1) What's the difference between the Adipowers and the Powerlifts? I don't quite have the cheddar to buy the Adipowers on a whim.
[cojz2l7] (score 2, diepte 0) Upvote for sale, but sad it doesn't include red Adipowers or Romaleos either
[cokb24z] (score 2, diepte 1 OP) I don't mind how they look actually, they're better than the shotput/discus shoes I wore in high school, lol.

More importantly, if they serve a function and help me squat more weight, with more confidence and better form, why should I give a shit what they look like?  I wear the a version of the same shirt to the gym every time because I have like 8 copies of it (Apple retail store employee shirt).  I've never put it on and thought "man, I hope people don't give me shit for wearing this Apple shirt again".
[cokemjm] (score 2, diepte 1) Inzer
[cok3l7l] (score 2, diepte 0) Are chucks eligible?
[cokb7sk] (score 2, diepte 1 OP) [Doesn't look like it](https://www.dropbox.com/s/v9m6rpqllbzekdc/Screenshot%202015-02-13%2008.57.23.png?dl=0) :( 

I enjoy my PF's for flat soles, low ankle though.  [Depending on your size they can be as low as 20 bucks](http://www.amazon.com/PF-Flyers-Unisex-Sneaker-Womens/dp/B0015MLWHM/ref=sr_1_1?s=apparel&ie=UTF8&qid=1423839530&sr=1-1&keywords=pf+flyer+cousy), and you can pretend like you're in The Sandlot.
[cok68tl] (score 2, diepte 1) Absolutely worth it.
[cokbgdq] (score 2, diepte 0) Thinking about getting the powerlifts but everything I am seeing is to go a half size up, true?
[cokeb0q] (score 2, diepte 1) I wear a size 12 and decided to just buy a 12 and see what happens.
[cokcker] (score 2, diepte 0) Well I just treated myself. Thanks!
[cokg8z3] (score 2, diepte 0) Thanks for the link and code. I've been waiting for these to go on sale and $140 is a steal! I don't think these go on sale often and when it does, it's only around $25 off.

I'm a size 8 in chucks and I ordered a size 8 in these. Think it'll be a good fit?
[cokkcha] (score 2, diepte 1 OP) I think so - guy at the gym said he ordered same size as his chucks.  I got same size as my PF Flyers and I just tried them on.  They fit quite nice (even though I'm wearing medium wool socks today).  They're not super stiff around sides - they kinda fit like [adiracers](http://www.estiliamoda.com/1386-2183-thickbox/adidas-adi-racer-low-zapatillas.jpg)
[cokiwvg] (score 2, diepte 0) Hello friend, I just purchased some powerlifts for myself. Gotta throw some thanks your way. I've been thinking about buying a pair of shoes for lifting in for a while, but the price tag was annoying me. Previously I'd been lifting in low-top Chucks. Excited to get these on Tuesday.
[cokkvj3] (score 2, diepte 0) Sometimes I hate living in Canada.
[cojqvua] (score 1, diepte 1 OP) Brother if I could ship you some [Brew Free! or Die](http://21st-amendment.com/beers/brew-free/), I would, but I can only get it when I visit friends out west.
[cojqxwt] (score 1, diepte 2) That's always been one of my favorite cans. Haven't got to try it yet though
[cokn132] (score 1, diepte 2) You'll be fine with the powerlifts.
[cojyjjs] (score 1, diepte 0) Man, I was really hoping to pick up a pair of the new Damian Lillards
[cokdlnd] (score 1, diepte 4) Ok now i can see why people would buy it,if it pushes you a little farther and makes things easier i guess its worth it,the thing that i don´t like is that strap at the top,if it were laces only i would dig it,are they good for running too or pretty much exclusively for weightlifting?
[cokedoc] (score 1, diepte 5) They are exclusively used for weightlifting. When running you want your shoes to somewhat cushion your footfalls as opposed to weightlifting where you want no cushion.
[colvh7v] (score 1, diepte 5) The strap is important, it keeps your heel on the ground when you're squatting.
[cokkkfr] (score 1, diepte 3 OP) I would **not** recommend running any serious distance in weightlifting shoes (like the adipower or powerlift).  I don't run regularly but my friends that do all wear some sort of shoe specifically for running or at least a general purpose cross trainer that are generally lightweight, flexible and provide decent cushioning.  [This is a shop in Chicago](http://www.fleetfeetchicago.com/men-s-running-shoes-pages-53.php) that specializes in running shoes for instance, and they even have sub-categories for every kind of person.
[colcozb] (score 1, diepte 4) Ok i was just interested in knowing if they were good for running too.I don´t run too much either,maybe 10 minutes when i arrive at the gym just to warm up the body a bit,but i do like having decent shoes for running,specially on treadmill,or otherwise it just feels weird.ya these weighlifting shoes look hard on the cushion area,probably so you´ll stay stable while doing squats or lifting heavy.will check that site out,been wanting new running shoes for a while,thx.
[cok1zvn] (score 1, diepte 0) Does anybody know a great weightlifting belt brand for competition
[cok3y9o] (score 1, diepte 0) I've been lifting in New Balance Minimus trail running shoes and was wondering if it's worth switching to Adipowers or Powerlifts. Has anyone made a similar transition? Any recommendations going from near barefoot to a raised heel?
[cokavz4] (score 1, diepte 1 OP) I'll let you know how it goes!  Hopefully they get delivered to work before I leave for the day so I can use em tonight.

EDIT:  They have arrived!  I'll try to post back initial impressions.
[cokeriq] (score 1, diepte 2) I wear a 12 as well, shit, can't wait til you get them to figure it out. Guess I will roll the dice here and pick a size.
[cokgu3a] (score 1, diepte 3) I've returned shoes with amazon before due to size.
They're pretty good with it.
Never have given me issues withn returns at all actually.
[coke3te] (score 1, diepte 1) what the hell are sports shoes?
[coke5dn] (score 1, diepte 1) Why do you say that?
[cokdtcb] (score 1, diepte 0) Does anyone know any stores in Canada that actually carry the Adipower weightlifting shoes? 

I'm hesitant to buy online because of sizing, but am really getting tired of using 5 pound plates under my heels in order to get depth.
[cokkmdz] (score 1, diepte 1) Try the Adidas website, they have a 15% off promotion and easy returns I think.
[coki776] (score 1, diepte 0) For a gym-goer who can't reach parallel and hasn't trained squats at the rack (yet) but has done frequent ankle/hip/glut mobility exercises, including goblet squats and third world squats, are the Adipowers a good investment to accelerate this process?

Also, can they be used for deadlifting as well or should I go back to my flat sole shoe?
[cokvrkk] (score 1, diepte 0) I wear a size 10 in Chucks and I've got wiggle room in my size 10 Wei-Rui Warriors. What sizes should I look at in the adipowers?
[cokx1ng] (score 1, diepte 1 OP) I wear a 10 in my PF Flyers, and ordered 10.5 for the adidas.  I'd say they fit like any other adidas shoe I've owned.  Even if roomy, the strap can help tighten things up.  As others have mentioned, returns are free to amazon luckily.

FWIW, just doing bodyweight squats on my wood floors, the grip and stability is insane.  I totally see why people say they feel "rooted".  Can't wait to through some iron on and see how they perform tomorrow morning.
[conmvjb] (score 1, diepte 1) I'm somewhere between a 9 and a 9.5, depending on your preference for roominess. I'd probably go with a size 10 Adidas shoe for just walking around town, though.
[coke232] (score 0, diepte 2) My big turn off with it is that strap across it at the top,apart from that its not that ugly,the white looks nicer actually.
I never really thought about shoes helping out on squats and weightlifting,whenever i buy gym shoes i always just think running shoes.Ya if they help then i guess it worth it and looks doesn't 
matter,oh dont worry man im not judging what people wear at the gym,i wear the same shit to the gym a lot,not one of those guys.but are they any good for running?
[cokcn4r] (score -2, diepte 0) Sorry, unless you are a competitive lifter, you are still wasting your money on lifting shoes when a 30-40 dollar pair of regular sports shoes will suffice.
[cok1bn8] (score -3, diepte 2) But why?how are they awesome?
[cok0u63] (score -13, diepte 0) These shoes look fucking ugly,why would you guys buy this?

