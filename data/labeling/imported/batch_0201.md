# Label-batch batch_0201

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
Schrijf het resultaat naar `batch_0201.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1dfx7ma, 1gq2li3, v9ebe9, 504pnf).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1dfx7ma ===
SUBREDDIT: r/Chefit
DATUM: 2024-06-14  SCORE: 30  REACTIES: 52
TITEL: How do you guys exercise before/after being on your feet all day?
POST (source_id=post):
I've recently lost a bit of weight and want to start building muscle.   
I clock at least 20k steps per day (which is probably making me lose more weight - not something I wanna do), but am often just too tired from all the leaning, walking, turning, bending, etc to lift weights after a shift.  
  
I've tried lifting after a shift before and I feel I can lift more because my body is already all hyped up, but I'm literally in the worst physical pain the next day - not just the burns (which I kinda enjoy after lifting), but every part of my body aches. 

Do any of you do strength/muscle workouts an have any tips? Would be really grateful. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l8m5pri] (score 32, diepte 0) Swimming
[l8mexmm] (score 21, diepte 0) 1pm start means I can wake up at 9, train for an hour and a half, and still have time to relax & eat something before I go into work.

Jiu jitsu 4 days a week and 1-2 strength & conditioning days. 

My mental clarity, focus, and stamina feel noticeably better on days I train before work. But that's just what works for me. Find what works for you and commit to it.

Those of you who train after work, I respect you and fear you.
[l8mbae5] (score 12, diepte 0) Adderall
[l8nqz95] (score 10, diepte 1) Prep cook here. I work at 6 am but then lift at 4 pm.
[l8mrlev] (score 8, diepte 0) By working out in the morning. I have to be in 5/7 days a week at 6AM. So I workout and shower by then. I get up around 4AM every morning. 

Our job is incredibly tiring. If I left exercising till the end of the day, I’d never do it. I literally HAVE to work, so if I’m already by the time I have to work, I just get numb to it, and get the day over with.
[l8mvw2y] (score 6, diepte 2) Aside from general muscle tone, you’ll utilize a large range of movement and get some cardio.
[l8nqw28] (score 6, diepte 2) Try swimming in jeans.
[l8mauzj] (score 6, diepte 0) On top of exercise it’s important to bulk up with high protein foods. My chef usually makes himself an avocado smoothie and maybe some eggs. Avocados are super high in calories and a simple smoothie with:

Avocado

Milk

Sugar

Ice

Is a good way to keep your calorie intake high.
[l8m6cek] (score 5, diepte 1 OP) I enjoy swimming, thanks for the suggestion! Does swimming build much muscle, though?
[l8neao9] (score 5, diepte 2) Yes!!  After losing a bunch of weight and breaking a foot. My leg muscles are back to looking like I train for the your de France. 

Also try yoga or pilates. They help limber you up. 

I use a rower and will go mountain bike or kayak on the weekends.
[l8m7xcq] (score 5, diepte 0) Yoga
[l8mhpaz] (score 5, diepte 0) If you're "in the worst physical pain" the next day, you're probably hitting the gym too hard, especially if you're not already into a solid lifting program/routine. It's okay to start lighter: work on your form, muscle/core stability, and overall strength instead of trying to hit big numbers like the next guy over. Honestly, there's a ton of stuff that you can do with just body weight that'll give you a great workout while reducing the injury risk that comes with something like major barbell lifts.
[l8ng5a1] (score 5, diepte 1) A good sleep after a good dump after a hardcore day like that is incredible. And bare feet in front of a fan on the way to sleep, oh lord.
[l8nbeaj] (score 3, diepte 2) What are your goals? It builds great muscle tone. It doesn’t do nearly as much for glamor muscles. But the reality is there is nothing healthy about being “swole”. If you want to look like a buff gym rat, it won’t be the best. If you want to be healthy, absolutely nothing beats swimmings- muscle tone, cardio health, and is much better for your joints than almost any other option.
[l8m6ygm] (score 3, diepte 0) I belong to a rock climbing gym and keep weights in our bedroom so I can lift whenever. I also hike a few times a week before work.
[l8mbow1] (score 3, diepte 0) I do yoga, ride a stationary bike, lift weights and swim. I have found all my workout equipment on FB marketplace, or at garage sales. My homie is a personal trainer, and made me a workout regiment. That takes 45 minutes to an hour to do. PM me and I’ll send it to you.
[l8nb2gd] (score 3, diepte 0) Negotiate your hours down. Whether you leave earlier or come in later, you need time to exercise. When I was a cook working 50-55 hours every week I always had an hour a day to get exercise. Usually 6 gym days and one day just doing cardio outside. But I'm pushing 70+ hour weeks now and there's just no time for it, and I'm getting fat as a result. This is the first year I'm not going to ask for more money, I'm going to ask for more of my time back and getting exercise is one of the main reasons for that.
[l8nfo1b] (score 3, diepte 0) Your described symptoms say to me that you're probably both going too hard too soon, and have a bad prep/recovery routine, especially in terms of diet. I don't mean this in a mean way, I did too.
[l8m6p6h] (score 2, diepte 2) Water provides the resistance. it’s not like your lifting weights but it gets you off your feet.  Hit the hot tub after wards and then a cold plunge if your spot has one.
[l8s2w4e] (score 2, diepte 3 OP) I'm definitely not looking for glamor muscles or to get swole - not bothered about that. Just looking to get healthy (first priority) and get a little toned. I'm 37y/o, 5'8 and l40lbs at the moment (used to be 210 a couple of years ago).

I do enjoy swimming. Got any tips/strokes to build muscle for someone who's only good at front crawl and breaststroke? Does it make you overly achey the next day?

Thanks for your reply! You've given me some motivation. Also, there's a Hilton with a nice pool pretty much next door to my work, haha
[l982hrn] (score 2, diepte 4) These are good questions! I am not particularly qualified to answer your questions about strokes, because I mostly do it because it’s the exercise I enjoy the most. It’s entirely possible that there are better/more “efficient” ones, but those are my preferences too. I know that butterfly is harder and exhausts me much, much more quickly than the others, but I don’t know how butterfly to exhaustion compares to swimming front and breast further.

One of the things I like about it is it uses so many minor muscles, so you will more than likely find your bottleneck points via achiness the next day. But that goes away surprisingly quickly. Your capacity will probably increase pretty quickly at first as well. So you can increase your distances more slowly over time, or you can push yourself and suffer more achiness but progress surprisingly quickly. Even then, the achiness will likely diminish- unless you’re a cardio champion already held back only by new muscles. Does that make sense?

I don’t know if you have an Apple Watch or something similar, but it’s such a great swimming companion. It tracks your time, laps, splits, and even how much of individual strokes you did, by time and by laps. The waterproofing has lasted me for years of swimming and only gotten better since mine (SE 1).

I also just got a new swimming gadget, bone conduction headphones, for $60 that have worked well too!
[l9aclo5] (score 2, diepte 5 OP) Your replies have really gotten me more interested in swimming and hyped up to start. For real, thank you!

Deffo will look into a smart watch. And I DEFINITELY need those headphones - personally, I can't workout without music.

Thank you so much for the inspiration at tips :)
[l8q3yxf] (score 2, diepte 1) We should probably step away from this mentality as chefs
[l8tzvao] (score 2, diepte 1) I’ll run at 3 am if I have too. Time is just a constraint. Free will is a powerful son of a bitch.
[l8mm6go] (score 2, diepte 0) The only way I have the energy for it is by eating healthy. I am so sluggish if I eat too much sodium or animal fats. Carbs are fine for me when it’s balanced with lots of veggies and protein. 

But yeah, I try to do a quick round of calisthenics (squats, pushups, planks, etc) when I first wake up, and keep a couple barbells handy that I can pump here and there. Nothing too crazy but it helps with my stamina. 

I don’t find much time to go to the gym.
[l8pswtb] (score 2, diepte 1) After work is impossible physically. Eating healthy and getting to bed early has helped big time.
[l8mwjw6] (score 2, diepte 0) For me it actually helps my feet when I’m consistently working out, and in have flat feet. Idk if it helps that I’m strengthening and stretching my muscles or what but it def has made a difference in my endurance
[l8o6u2n] (score 2, diepte 0) Seriously after a 10-12 hour day at work the only way I can exercise is on the way home - once I sit down it is ALL OVER.
[l8oa19g] (score 2, diepte 0) Yep I lift weights 4 days a week. I don’t go in until between 10-12 depending on the day. I usually workout in the morning before work. As the exec chef my time on the line is not every day so it’s a little easier on my body
[l9bqf2b] (score 1, diepte 6) You’re welcome! Swimming is the one activity that got me motivated to actually join and regularly attend a gym after some false starts realizing I don’t want to lift weights so I’m happy to share!
[l9cyb8k] (score 1, diepte 6) My tip as you consider getting started: give it a good go for the first time and see how it feels. Give yourself a long time, because as you first start, you might feel winded after literally 3 minutes but be able to keep going for an hour. The same is true as you continue- go in with a little goal that you’d be happy to meet, but also, consider trying to keep going a little further once you meet it! You’ll surprise yourself, I think.
[l8s1l74] (score 1, diepte 3 OP) It's happened once or twice. Not outta choice haha
[l8mepni] (score 1, diepte 0) I usually lift weights before my shift or after my shift. I do a variety of cardio and calisthenics with the weight training. Stretching helps but also when you get home it seems dumb but getting in the shower and adjusting the temp from hot to cold and repeating helps the muscles a lot. A couple cooks at my job also rock climb before worl
[l8mh3su] (score 1, diepte 0) Let's see. Once a week, I stop on my way home for curbside pickup of groceries. I get out of the car as a courtesy to the store employee, most of whom I know. When I get home I walk from the garage to the mailbox at the end of the driveway to collect my mail. There is laundry. Taking the trash to the bins a few times a week and once a week taking the bins to the curb. About once a month I have to change the propane tank on our grill. There is the occasional honey-do chore. 

That's about it for me.
[l8ngbw3] (score 1, diepte 1) How much do you grill, out of curiousity? I thought we grilled pretty often.
[l8oeyta] (score 1, diepte 2) A lot. Most days, some days twice. More in warm weather but year round. Some are long cooks e.g. baked potatoes. A covered grill is an oven, so things like chicken pot pie and lasagna go on the grill in warm weather. 

Don't put too much weight on our switching tanks once a month. I'm not sure. It's something like that.
[l8s4rb4] (score 1, diepte 3) Man hell yeah. Why pump the heat inside the house most of the year tbh.
[l8mhoal] (score 1, diepte 0) I do about 13k steps a day at work and I just have to force myself to workout. A little mental pep talk / talking shit to myself helps “get up. Don’t be a little bit h just go do it! You’ll enjoy once you get started”. Just got out of the shower after a great workout. Happy I did it, and I hope you find the motivation!
[l8ne124] (score 1, diepte 0) Deep elbow bends sitting on a barstool.
[l8nj45v] (score 1, diepte 0) I ride my bike to and from work 3.5 miles.
[l8njdhg] (score 1, diepte 0) Functional body massage. It’s the only way my body is still intact. 

I’m not talking about the ‘day spa’ places. Look for myofascial release or lymphatic drainage. 

It’s considered ‘alternative medicine’ but I was at a point where carpal tunnel was about to end my career. I have a 90 minute massage, once a month, and though I have some aches and pains, I do not have the intense issues I had before.
[l8nt3po] (score 1, diepte 0) Yoga.  1/2 hour every night
[l8nutbn] (score 1, diepte 0) I ride a road bike 8 km to work, lift 45 minutes, work then ride back. More than enough for me. I can't bring myself to lift after work, always before.
[l8nwkqf] (score 1, diepte 0) I did squat once on my day off, not a heavy one but proper, my hips, legs and thighs were destroyed. Can’t even go up the stairs. Never again, i feel like at work every day is a leg day. Now i just focus on upper body and cardio, add in yoga is super beneficial too. Whenever i have enough sleep, i always wake up at 5AM, do a deep stretch, some calisthenic workout and a quick power nap after before my kiddo wakes up. Couple days a week i go to community centre gym after school drop off in the morning, then cold shower and straight to work. It’s a nice little routine.
[l8o3fkt] (score 1, diepte 0) Idk man I just do it. I do 1hr gym cardio/kettle bell/calisthenics twice a week and boulder 3 times a week and usually ride my bmx bike at least once and try to get a couple 5k’s in too 😂

The motivation is that a year ago I couldn’t run basically at all and I felt weak and clumsy. Connected a bunch of dots and realized the ROI on a gym membership is basically infinite.
[l8o7ghq] (score 1, diepte 0) Wake up 5 hours before shift and ride stationary bike for half hour and do some weight lifting. If not stationary bike then rowing machine. I also do DDP yoga that I want to incorporate to my after work routine so I can stretch out muscles that have been used all day standing or exerted on a busy shift.
[l8o7lx9] (score 1, diepte 0) Given your goals, don't write off lifting weights just yet... examine why it might be making you achy. You can experiment with different types of exercises, amount of weight etc (perhaps decrease weight and increase reps). If you do machines, try free weights. It might be an issue of flexibility. If you can't figure it out with some experimentation, consider talking to a (good) trainer who might be able to help you figure out the problem.

Everybody is different. For me, full body exercises like kettlebells solved the aches problem
[l8pgzy6] (score 1, diepte 0) If you’re going to lift and work, you need to be eating sufficiently. I’m assuming that you’re also trying to lose weight?

Strength training is a great mechanism for improving your base metabolism to improve weight loss, but building muscle (aside from the earliest months, maybe a year) of growth requires significant dietary control. 

So, if you’re working, lifting, and eating at a deficit, you’re not providing your body with the nutrition to repair. It’s not just soreness, you’re risking injury. 

This can be a difficult road to navigate - you don’t want a crash diet, but you don’t want to drag out the weight loss process.

I can get more in depth if you want, but I generally recommend two approaches:

1. Calculate calories to include the workout, which means that you’re eating slightly more on lifting days, and your deficit should only be 500 under maintenance. 

2. Buy bulk Tylenol and suck it up. Moderate workouts so you’re not overdoing it. Unless you have significant experience, a push/pull/leg plan at 3-4 days a week is more than sufficient. Overtraining is a thing.
[l8pvvwr] (score 1, diepte 0) I got a M-F corporate gig from 5:30am-2pm. Able to workout every day when I get back, but it gets significantly harder come Friday! Try to set a routine and stay disciplined about it.
[l8q0hki] (score 1, diepte 0) I would focus on cardio: biking, swimming, running, etc. If you have the time you can go long distances and if you have no time short sprints. It’s all about heart rate. Both workouts have a calming effect and will make you feel good about yourself.
[l8q4apj] (score 1, diepte 0) Maintain your diet with good carbs, sugars, and fats and that will help give you some energy. I just started taking a multivitamin and ashwagandha to help get me to the energy levels I need.
[l8qgxib] (score 1, diepte 0) i can ride my bike without putting more pressure on my joints after working the prep line all day.  it actually feels good, especially once you ride for a bit and get some endorphins pumping.
[l8qn3pe] (score 1, diepte 0) Heavy bag
[l8r1f8w] (score 1, diepte 0) Coffee and running after my kids before a shift helps, hell just goin outside and doin something around the house is a good way to limber up before work
[l8t1i73] (score 1, diepte 0) 16 Oz beer every time
[l8t2dkw] (score 1, diepte 0) Get some good vitamins I do a testosterone boosting one and then just do your thing you have cardio covered so legs arms it’s kinda get on a schedule
[l8x9aib] (score 1, diepte 0) Low impact exercises like swimming and biking.
[l94iub9] (score 1, diepte 0) Weightlifting is a must but do it with sense.
There is no use in doing too much weight and hindering your daily movement so take it slow and think of the long term instead of wanting big results early.

I recommend weight lifting before work becouse if done right, it really helps with alertness and overall performance at work.
[l97lpk7] (score 1, diepte 0) Before the shift.

Basic bodyweight.

Pushups, pullups, bodyweight squats. tib raises, flat floor calf raises.
[l9891u9] (score 1, diepte 0) Mountain bike riding
[l8q06e2] (score 0, diepte 2) Take a look at competition swimmers' bodies. They're strong as gorilla's.

=== THREAD 1gq2li3 ===
SUBREDDIT: r/Chefit
DATUM: 2024-11-13  SCORE: 11  REACTIES: 52
TITEL: What’s the Best Shoes For Preventing Feet Pain from long hours of standing 
POST (source_id=post):
Asking for my dad he came home from a 16 hour day. And I put some pain relief cream on his back and feet but feel he probably needs better foot wear. I don’t work in the industry so any advice before I get them for him as a gift would be really appreciated

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lwv5usy] (score 21, diepte 0) Multiple pairs of shoes has been a game changer for me. Only learned about it recently, but the soles compress over time and need time to decompress. I have gym shoes, daytime shoes, service shoes and night time slides. It's costly, but worth it. They last longer this way as well.
[lwv246f] (score 11, diepte 0) Hoka chef shoes. Comfortable slip resistant waterproof and durable.
[lwutzym] (score 9, diepte 0) Tough question. Everybody and their mother swears by something. I've tried Danskos, they shifted the pain from my feet to my back. I've tried Blundstones, they're good for awhile but they're expensive to replace when they wear out. I've found my sweet spot is Doc Martin's with insoles when I can. 

What's really, really important is training yourself to distribute your weight evenly between your feet and avoiding leaning this way and that. 

Also pick up your feet when you move on the line, especially when you're pivoting from your mis to your equipment. Easy to wreck your knees if you don't.
[lwuxmkr] (score 9, diepte 0) In my experience the best shoes to wear in kitchens are whatever ones you didn’t wear yesterday.  Get 3-4 different sets from shoes for crews and he needs to rotate them daily and not wear the same pair back to back.  I have a pair of black nonslip sneaker that are light and comfy for when my back hurts or I know I have a long prep day or something.  I have clogs I wear a bunch for regular stuff. I have a pair of dress shoes for meeting heavy days and days where I’ll be at a desk.  I have a pair of different sneakers, another pair of nonslip vans, and another of more different clogs.  Shoes for crews has like 200 different pairs to choose from and they’re all nonslip for kitchens, even the dress shoes and sneakers.
[lwuyw79] (score 8, diepte 0) After 35 years only one shoe is good for Chefs standing all day. Burki clogs from Birkenstock. https://www.birkenstock.com/us/super-birki-polyurethane/superbirki-core-polyurethane-0-pu-u_3866.html?dwvar_superbirki-core-polyurethane-0-pu-u__3866_width=N&dwvar_superbirki-core-polyurethane-0-pu-u__3866_size=280&gad_source=1&gbraid=0AAAAADPjTNxaLjIf08uVZ-sYlbR2Ns2k9&gclid=EAIaIQobChMI-JKX8KrYiQMVFkt_AB1z7zthEAQYAiABEgKyfPD_BwE
[lwvkzfq] (score 8, diepte 0) As much hate as they get Crocs bistro clogs are the best chef shoes I've ever worn.
[lwxbmk8] (score 3, diepte 1) I came here to say Brooks. Hoka is just as good. But for my foot shape it all about Brooks. My daughter wears Hokas.
[lwuutr0] (score 2, diepte 1 OP) Yeah I probably should avoid Danskos then because he has a bad back he had a compression fracture in his back that he recently recovered from so don’t need more pain on his back lol
[lwvml43] (score 2, diepte 1) Honestly (I know this is just for me but it did alot) is the mise shoes brand. Spendy, but my feet do not hurt amd my back is free from pain as well. After wearing these for months they have been a god send. 
https://www.misefootwear.com/?gad_source=1&gclid=Cj0KCQiAlsy5BhDeARIsABRc6Zs9mB99K0nyv_3ZvAoH6HR6-twAUciTyXsUssxP7CreqhcZ77k7wkMaArnwEALw_wcB
[lwweowk] (score 2, diepte 1) I'm breaking in a pair of blundstones right now and it has been pretty brutal so keep that in mind
[lwuuj0s] (score 2, diepte 0) I did Dansko with inserts for heavy people
[lwuzgfs] (score 2, diepte 2) Very good. I’m not a heavy person, but the extra stiffness of the insoles made the combo top tier
[lwvmuub] (score 2, diepte 1) also this is good advice outside of the kitchen. always good to rotate shoes for back/feet muscles
[lwuzm26] (score 2, diepte 0) Almost changed careers years ago due to constant foot pain until I found these. They are a life saver! https://yoursole.com/us?srsltid=AfmBOoo9CBBD8oUEtMIovjkYsPXWYYSsCLyJAK11RfJBE2s8OfwQQBDF
[lwv2rtl] (score 2, diepte 0) Personally I like my doc marten nonslip boots, I like knowing boiling oil and falling knives won’t hit my toes, they’re also very comfortable long term
[lwv3hcp] (score 2, diepte 0) My two cents…

If he’s able to wear sneakers… Hoka or Kuru, depending on foot pain. Hoka has great all around cushion and support. Kuru is better for heel pain and stability.

If new shoes are a temporary financial hurdle, it’s worth looking into insoles for the shoes he has. The Sole brand is really good, but run about $40 to $60 depending on what he needs. He should be able to try them out at most running/athletic shoe stores.
[lwvpmc5] (score 2, diepte 0) I’ll say Birkenstocks. I’d also encourage him to go to a podiatrist. I’d also encourage him to keep fit and slim and work on his core. Cooking is fucking hard.
[lwxsa9o] (score 2, diepte 0) I'm in the same thought process of rotation of shoes is best.  Super costly but my feet are worth it since I have flat feet.

1. Blundstones boots with work insoles to start.
2. Mise culinary shoes slip on for day three to four.
3. Birkenstock London clog day five to six.
4. Kingston McKnight's clogs for admin duty. 

I also purchased more supportive socks that provide compression and support in heel and ankle areas.

I will do two days in each pair and keep on rotating them.  I can work weeks without my feet getting pressure point fatigue. 

I am an executive chef and work about 60 to 70 hours a week. I have a stand up computer desk close to my kitchen and work at a 230-acre equestrian Park.  I get about 8 to 12 miles worth of steps a day depending on weekdays vs weekends.  My feet are pretty happy. I also get a full body massage once a week.  

Hope that helps.
[lwvn2im] (score 1, diepte 1) Damn, wish someone had given me that advice about the knees. Solid tips
[lwuuwtg] (score 1, diepte 1 OP) Have they been affective for you?
[lwvhs11] (score 1, diepte 1) I have heel insoles that have helped me tremendously.  I also have a pair of clogs that are non slip kitchen shoes from Walmart they're fortyish dollars and they have helped.  I have plantar fasciitis so my heels and ankles sometimes would hurt after long days but the insoles really have solved this for me they were cheap on Amazon
[lww68qj] (score 1, diepte 2) Do you have a link to the ones you use?
[lww9aik] (score 1, diepte 3) I can't find the exact one, my wife bought it on her Amazon account and dont want to wake her atm.

But mine is similar to this one but mine is grey with honeycomb pattern on the bottom.
 
Heel That Pain GEL Plantar Fasciitis Insoles | Heel Seats Foot Orthotic Inserts, Heel Cups for Heel Pain and Heel Spurs | Patented, Clinically Proven, 100% Guaranteed | Medium (W 10.5-13, M 8.5-12) https://a.co/d/biq86TZ
[lwuxc8y] (score 1, diepte 0) I bought a pair of redwings with their custom insert about a year and a half ago. They are expensive, but they are the comfiest things I've had on my feet. Significantly helped with my foot and lower back pains while working long hours.
[lwuzy6f] (score 1, diepte 0) Sketchers slip on loafers with an addEd Dr scholls insert.
[lwvcq48] (score 1, diepte 0) Sikas
[lwvhin2] (score 1, diepte 0) I got a pair of non slip shoes from Walmart with slightly raised heels and it works really well for me.
[lwviw1o] (score 1, diepte 0) Birkenstock are live savers. 
Won't go back to other work shoes
[lwwxrzl] (score 1, diepte 1) Second this, started wearing them about three years ago and they are miles ahead of any boot I wore previously.
[lwx58ow] (score 1, diepte 1) Third. I loathe crocs but in the kitchen… brilliant.
[lwxero7] (score 1, diepte 1) I love mine. My only complaint is how little they breathe, but that's just to be expected.
[lwvoivq] (score 1, diepte 0) I mainly wear Birkenstocks, I have like 5 pairs. I also have a pair of non slip Doc Martens that I’ll occasionally wear but i don’t like wearing such a heavy boot when I’m working for 12+ hours. My new favorite is the Snibbs Clog. Great traction and super comfortable.
[lwvtygc] (score 1, diepte 0) I know several chefs who use Dutch wooden shoes. Haven't got a clue why, but apparently they are really great for posture.
[lww092x] (score 1, diepte 0) New Balance has some decent work shoes
[lww690r] (score 1, diepte 0) I use new balance with aftermarket insoles for my flat feet. It's nice because you can swap out the insoles and extend the life of your shoe.
[lwwbtpn] (score 1, diepte 0) It really depends on the person.  I like my hokas (they make nonslips) & I pair them with Dr motion arch support compression socks.
[lwwgxzn] (score 1, diepte 0) I love the shoes for crews brand. I think the model is called Bloodstone. 
I have bad knees and a growing bad back.  These things seem to be the only thing that helps.  
I’ve tried Birkis, but they have broken in weeks every time I’ve tried.  Docs weren’t non slip enough for me, danskos were ok for me, but if you have to move a lot they are easy to roll your ankles in
[lwwpkya] (score 1, diepte 0) Good shoes to rotate if you're doing long days and insoles! Take him to get measured and he'll feel like he's walking on a cloud.
[lwwt9ot] (score 1, diepte 0) I mean shoes are one thing, the the root of the issue is 16 hour days. On occasion, yes of course, we sometimes have to. If it’s a regular occurrence, then look for an other position that has reasonable working hours.
[lwwummo] (score 1, diepte 0) First, you need a proper fitting. 

You would be surprised at how many people have the wrong sizing with their.
shoes.

Second; socks. Good medium compression socks. They help with the aches & they definitely help with the swelling & tiredness.
[lwwvyef] (score 1, diepte 0) I highly recommend using  Snibbs. Since I have switched to them my knee pain at work has gone away. I’m on my 4th pair of them now, and I don’t see myself switching brands.
[lwx13s2] (score 1, diepte 0) Not a chef but I use a stand up desk and have found that Fitflops are ideal for standing all day.
[lwxmugd] (score 1, diepte 0) I’m sold on Timberland Pro safety with composite toe. I normally walk thorough two pairs of expensive safety shoes a year right down to the metal. Timberland really holds up well. They have a fantastic tread super support and slip ons.
[lwxx89y] (score 1, diepte 0) Birki and merrell
[lwyr774] (score 1, diepte 0) I’m 6 foot 5, the dr.scholls work shoes( they look like low top doc martins ) I no longer have lower back pain unless I’m bending over a lot.
[lwyraiy] (score 1, diepte 1) Also somewhat affordable.
[lwyvp7p] (score 1, diepte 0) I have always liked Sika footwear
[lwz2vj5] (score 1, diepte 0) I swear by birkenstocks but I'm trying new shows from shoes for crews
[lx05khk] (score 1, diepte 0) Birkenstocks my boy
[lx0bwl1] (score 1, diepte 0) Birkenstock a630 is awesome
[lxd0qta] (score 1, diepte 0) I keep 3 pairs of shoes I'll change depending on my day. I alway start in dansko clogs, if I'm working more then 13 hours I shift to birkies with gel inserts, if I'm running around hard between outlets I'll switch to sketchers non slips.
[lwvydla] (score 0, diepte 0) Shoes for crews has a great return policy. Once, I bought 5 pairs to try and sent back what i didn't like after a week of trying it out for a full refund. 

Crocs are good. Recommend wool socks cause last time i got a fungal infection on my foot. Once i changed it it left.

The current shoe is Klogs Springfield clog. 

Has been the best yet. I work 70/80 hour weeks. Stand about 300. They last at least a year.
[lwvbnna] (score -1, diepte 0) Shoes for crews https://www.shoesforcrews.com/
They have something for everyone, in any hospitality position. They also send nice gel insoles with every pair.

=== THREAD v9ebe9 ===
SUBREDDIT: r/Serverlife
DATUM: 2022-06-10  SCORE: 21  REACTIES: 52
TITEL: Does anyone else’s feet hurt a lot every day?
POST (source_id=post):
I work 7 hours a day, 5 days a week and my feet always kill me! I’ve gotten good shoes and good insoles and tried different ones but nothing seems to help lol. Any advice for people who have been in the industry for years? Does it get better? 😂😂

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ibvxw71] (score 14, diepte 0) Try compression socks! They won't fix the problem but they help
[ibw17my] (score 7, diepte 0) I put extra insoles on top of the nice insoles they came with. That solved my issues.
[ibwahth] (score 6, diepte 0) As a nurse…. COMPRESSION STOCKINGS!! They’re your new best friend.
[ibwqouk] (score 6, diepte 0) I wear the ugly dansko shoes and they really help
[ibw74ay] (score 5, diepte 2) You can check your local drug store like CVS. They are usually in the aisle with insoles and stuff. A little pricey but they do feel good.
[ibw67bp] (score 5, diepte 1) This. Buy your shoes one size larger than needed, and use two insoles. I use one super cheap fluffy kind on bottom, then a set of superfeet green on top. Feet don't hurt anymore and I'm wearing leather chukka boots 5 shifts a week.
[ibwhy6q] (score 4, diepte 2) I mean I get it, but the 60-80 hours I work a week destroys me. It does feel like a work out. But if you don't go to the gym, just work (which is what I do) your body just hurts and feel run over. I feel like I'm 50 years old not 30. I should really go to the gym, but man I'm so tired. It's not gonna happen, but I want it to happen.
[ibxue0q] (score 4, diepte 0) While everyone is sayin shoes and stuff a good deal of it too is your posture and the way you carry your weight the entire time that you’re on your feet. 

So, I would also suggest some sit-ups and push-ups and squats each morning to build some strength. You get your cardio in by being on your feet so much as long as you’re not over eating, but that’s not gonna build strength and bad habits will likely still form, causing feet and back pain. But some basic exercises even just for about 10 mins a day (or even just every other day!) will help you clear that up and feel stronger overall.
[ibwakkn] (score 3, diepte 2) I buy mine on Amazon. Or any scrub store.
[ibwfsdb] (score 3, diepte 2) Amazon sells long ones 3 packs for 13 dollars. 

I don't serve anymore, I'm a gm now, but I'm on my feet 14 to 16 hours a day, 6 days a week. There was a point where I had absolutely no feeling in my feet at all, and I mean none. I stepped on a nail once when I was rebuilding my shed after a storm, didn't feel it till it popped through the top. Compression socks are a life saver.
[ibwepht] (score 3, diepte 3) You seem like a real dick.
[ibwfh20] (score 3, diepte 7) Are you upset right now? You seem upset… I didn’t mean to hurt you’re feelings!
[ibwab2s] (score 3, diepte 0) For me after work I like to soak my feet in warm water it's feels good and the pain goes away I also put some Aspercreme afterwards. Helps me maybe it could help with your pain too.
[ibwk82v] (score 3, diepte 0) Get Dansk shoes - they are made for serving. Life changing, but they do feel weird the first few minutes
[ibwko2l] (score 3, diepte 0) Acupressure mat!!!!!!!!!!!!!!!! And a foot massager if you feel like splurging
[ibwlhac] (score 3, diepte 0) dude platform vans. i get plantar fasciitis and i don’t even need insert with them. game changer when you have long shifts. i’ve tried everything and i’ll swear by these.
[ibxd3kr] (score 3, diepte 0) I had shin splints, plantar fasciitis and the dogs just fucking hurt. Went to a professional running store for a "gait analysis." Turns out I needed "motion control" shoes for pronation, plus serious insoles for high archs. And not the cheap ass insoles, but the $50 Superfeet. Worth EVERY PENNY. 

Those insoles last 10 pairs of shoes. I have 4 different sets of those insoles and the first thing I do for my work/dress/boots/running shoes is pull the cheap insole and put in the superfeet.

20 years later I was doing full shifts in the kitchen and then going and reffing a soccer game. You can never take enough care of your feet. Spend the money to enjoy your life.
[ibxqce6] (score 3, diepte 1) Second superfeet. I have a pair in my roller skates (for roller derby, not serving) and they were game changers. I also second going to a running store and having them check out your feet to see what you really need. 

I worked a job where I was walking all the time, and I tried a bunch of different shoes. The best ones I found were a pair of Nike hiking sneakers. Not sure if they are the NS soles though.
[ibvy1s7] (score 2, diepte 1 OP) I do wear thick socks but where do you get compression socks?? I’ve tried sports stores but no one knows what I’m talking about 😂
[ibxabfa] (score 2, diepte 2) This is the way, size up double inserts.
[ibxr2ci] (score 2, diepte 5) He’s a 19 year old idiot.
[ibworrh] (score 2, diepte 1) This is your company, of course you would recommend it.
[ibww7ug] (score 2, diepte 0) I went through the same thing! Terrible pain everyday, I got every product to try to fix it, every hideous orthopedic shoe. Turned out I had a hairline fracture. I hope you don’t have that.
[ibxe8k0] (score 2, diepte 0) Get better shoes. 25$ sketchers have done me better than any other shoe. Being young and pretty skinny also helps I suppose. Give it time. You will get used to hitting above 10k steps per day but if there is any issues you should probably voice them
[ibxpscs] (score 2, diepte 0) I got sketchers because everyone raved about how great they are. I was better off wearing an old pair of sneakers. They are supposed to be memory foam, but they are so uncomfortable.
[ibxy5qx] (score 2, diepte 0) Weirdly, the only thing that has helped as been insoles but also correcting posture via my Physical Therapists advice. So standing up straight, with shoulders down and back. I don't know why exactly that has helped my feet, but they no longer hurt after work. Also, getting enough sleep.
[iby1cz3] (score 2, diepte 0) I buy running shoes (they are expensive and not non slip) but they are made for all the steps we do!
[ibvy96k] (score 1, diepte 2) Try a medical supply store or even online. I've seen them at places that sell scrubs and the like because HCP use them a lot as well
[ibvylgq] (score 1, diepte 3 OP) Oooo good idea! Thank you!!!
[ibwf53b] (score 1, diepte 5) Same to you!
[ibwfllg] (score 1, diepte 8) There’s the river!
[ibx51uq] (score 1, diepte 4) He actually posted to r/amipregnant lol, he’s gone full blown retard
[ibxr9r4] (score 1, diepte 2) How do you know? (I believe you, just curious how you figured it out.)
[ibxq094] (score 1, diepte 1) I have a pain in my right foot that I suspect may be a stress fracture, because it’s on the top of my foot. I really need to get to a doctor.
[ibxsgk7] (score 1, diepte 2) For me the pain got worse if I gently squeezed my foot. That’s a good indication. I hope you don’t have it!!
[ibxsjld] (score 1, diepte 3) Just squeezed my foot. Yep, pain got worse. 

I need to get out of this industry.
[ibxsnbw] (score 1, diepte 4) Well that sucks! I feel your pain!
[ibzou7x] (score 1, diepte 1) I paid close to 100 for my sketchers and it was the best investment ever. I can work long shifts now without being crippled when I get home.
[ibxqepq] (score 1, diepte 0) does anyone have advice for navicular accessory syndrome??
[iby4vj1] (score 1, diepte 0) I wear dr. Martens jadons (they’re broken in) and my feet are still sore and swollen, I run them through cold water sometimes lol
[ic5cyt4] (score 1, diepte 1) I used to wear those and would advise against it. They were comfy broken in but the heaviness of the shoe is not it!!
[ic5d377] (score 1, diepte 2) They’re too cute not to wear them ☺️
[ic5d5oy] (score 1, diepte 3) If my current restaurant let me wear mine still, I probably would. Godspeed!
[ibyh6hq] (score 1, diepte 0) I do 8 plus hours a day and the only thing that seems to be comfortable is Nike air max, as long as it’s got a bubble, Nike 95 are my go to
[ibyxo36] (score 1, diepte 0) 1 minute plank every day helps me a lot. Also stretching and drinking a lot of water
[ic0158i] (score 1, diepte 0) Stretch your feet before after and during your shift. Sleep with your feet hanging off the bed. Freeze a bottle of water and roll it under your feet after work. Soak your feet in a hot bath with Epsom salt.
[ibw6wap] (score 0, diepte 0) Start working out
[ibw7xke] (score 0, diepte 1) 35 hours a week running around is a workout.
[ibwexfz] (score 0, diepte 4) Sorry the truth hurts…
[ibwkjrs] (score 0, diepte 0) I think insoles/good shoes are key. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[ibwfehl] (score -2, diepte 6) Cry me a river
[ibw85lb] (score -6, diepte 2) Not really, and if it is then I’ve found your problem.

=== THREAD 504pnf ===
SUBREDDIT: r/ProtectAndServe
DATUM: 2016-08-29  SCORE: 270  REACTIES: 52
TITEL: [MEME] MFW we use 5 doses of Narcan, on a person in near respiratory arrest and they wake up they deny any drug use..... with a baggie of heroin at their feet.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d71e1u0] (score 25, diepte 0) We had a guy last week laying in the street, flat on his back wearing  nothing but raggedy shorts, bloody feet. My partner hits him with Narcan and he goes "I was just relaxing."
[d717n7i] (score 22, diepte 0) Why is he chocolate?
[d719qsm] (score 22, diepte 1) Somebody who wasn't paying attention is definitely going to call you racist
[d71f3yo] (score 20, diepte 1 OP) At 10mg she was still out of it and IIRC she actually started to revert back to shit breathing to medics did what they did.

Don't look at me, I just work here.
[d71jzj1] (score 14, diepte 3 OP) Yes.

The iron hand of government made her inhale that brown sugar up her nose.

And for the record she was not prosecuted for her activities and in fact, was admitted into rehab paid for by the gov't.
[d71desf] (score 12, diepte 0) Titrate to adequate respiration and assist with bagging. No use waking them up and have them fight or puke in the back of the rig.
[d722m92] (score 11, diepte 1) Dept near me had their first PD deployed narcan and "saved" a guy on heroin od. The next day he overdosed while driving and killed a mother in a head on wreck. 

I hate the free pass with zero remorse addicts who exploit it.
[d71w3g6] (score 10, diepte 1) I mean, he was technically telling the truth.
[d71jwbm] (score 10, diepte 0) Just watched as a medic used it on a guy Friday. Best response ever to it but really surprised it was said in public. He was asked when he got out of the back of the buggy if the guy made it. He nodded and said "you know, sometimes I wish that drug wouldn't work. Tired of this waste of time."
[d71f7ag] (score 7, diepte 2) >Don't look at me, I just work here.

Hey, that's my line!
[d71icw9] (score 7, diepte 0) Or they wake up and flip out on EMS for ruining their high. How dare you save my fucking life do you understand how boring sobriety is?
[d718t4b] (score 6, diepte 1) Because that's the gif that was most hilarious?
[d71985z] (score 6, diepte 1 OP) After 16mg of Narcan they still were pretty out of it.  Between PD and me we have 10mg and medics gave the rest via carotid vein.
[d71ahxx] (score 6, diepte 2) Crazy sauce.   We max at around 4 mg in our protocols.   Some weird frigging reactions, one of last times gave it patient started hyperventilating and screaming while her HR went through the roof.   More pucker factor than just the snoring respirations...those we can deal with.
[d71axso] (score 6, diepte 3 OP) Yea, it was a..... unique call. PD can give 4mg max but I got on scene and was advised she had been given 6mg but she had snoring respiration's. I gave my 4mg and she still barely could breath so ALS used their max. Honestly I was scared she would be combative. 

Guess she had a lot of heroin....
[d71f1rv] (score 6, diepte 5 OP) As per her she was cleaning her place "and found a baggie with something in it" so she decided "to snort it to make sure it was safe". She went onto say it "could be heroin or vicodin" 

My guess is it was a combo of both. Also everyone is different with tolerances to opiates.
[d71kzr3] (score 6, diepte 5 OP) > If you do deny it, you ought to educate yourself on policies 

You need to look at the policing of the activities from the bottom up and on a community basis. My community excels insuring that people get the help they need. Look at the micro level to see how "enforcement" is done. 

If you think policy in your community is shit get off reddit and go talk to your local politicians.
[d71bcih] (score 5, diepte 4) Go big or go home I guess
[d71nj9m] (score 5, diepte 1) Best response yet.  Had an OD in the back with me and my partner once. He hit him with the nasal Narcan and dude came right out and damn near knocked my partner out.  I told him we should've put restraints on him first.
[d71jcjg] (score 5, diepte 0) A symptom of a terrible drug policy
[d71nqby] (score 5, diepte 5) >The majority of addicts end up in prison.

This is horseshit. The majority of addicts end up at the hospitals.
[d720u2z] (score 5, diepte 7) You should, because while in the grand scheme of things the person may eventually be arrested, very few get prison time. Most are deferred and most are given rehab depending on their condition at the time of arrest. 

In any case, that's not what we were talking about since the OP said she wasn't prosecuted. Most people aren't. Out of the 14,000,000 arrests by law enforcement, there would be far more than the 2 - 3,000,000 or so in prison if that were the case.
[d71rrvv] (score 5, diepte 3) Actually in my state the law says that you cannot prosecute someone who had EMS called for them because of an overdose.
[d718tqj] (score 4, diepte 0) Easier bagging them than restraining them.
[d71dna8] (score 4, diepte 4) Would fentanyl in the heroin require that much narcan or would she have just done a fuck load of heroin?
[d71nrjf] (score 4, diepte 0) Nathan should come in a pump sprayer like one would use to spray weeds. Hook it up with a 22/15 to the tube or with an IV hub. Pump till they go from blue to a nice ashy grey. 5 gallon sprayer call it the " multi-doser".
[d71xt1e] (score 3, diepte 1) Racist 

Do I win?
[d71b0rr] (score 3, diepte 3) Max at 2mg where I am.
[d71dczc] (score 3, diepte 0) Also MRW the victim of an obvious drug rip denies any drug involvement in his "totally random" armed robbery.
[d71qwhv] (score 3, diepte 2) Yup. Fuck that noise.
[d71jmwn] (score 3, diepte 1 OP) Wat.
[d71x7wv] (score 3, diepte 7 OP) Don't do the crime if you can't do the time
[d71ubfe] (score 3, diepte 6) I won't deny that most addicts probably do end up in prison, but that's because of crimes related to the drugs. Thefts, non compliance with releases, FTAs, etc.
[d71qz6a] (score 2, diepte 2) I'm counting on it
[d723u6q] (score 2, diepte 6) "Hmmm, this is a random baggie of powder. BETTER SNORT IT."

Smfh.
[d71miwm] (score 2, diepte 2) I'd be very interested to hear/read your protocol for drug administration through the carotid, I've never heard of a service allowing that before, even External Jugular cannulation isn't allowed where I work.
[d71msj5] (score 2, diepte 3 OP) In NJ there is separation of BLS and ALS. Towns provide BLS (mostly) with hospitals picking up the slack. 

A non-hospital service cannot provide ALS level service. 

As I am a basic bitch, and not part of the organization, I really cannot tell you much as this is the one, and only time I had EVER seen that preformed. IIRC they were unable to get a standard IV access arm placement, and IO would not have done shit, so carotid was indicated. Really cannot tell you much more than this as I really do not know much more.
[d71qr7c] (score 2, diepte 4) That's interesting, I've never seen it done either. For us the preferred drug route for narcan is an IM injection because it's just as effective as IV, so I'm not seeing the thought process of going through an artery before doing that, but I wasn't there so I'm not going to play armchair medic. Definitely a cool thing to get to see.

Also it's always interesting to see how different services work in the states. I'm from Alberta Canada, and EMS is provincially run by Alberta Health Services across the entire province, so we're all the same service,with the exception of a few companies that are contracted to provide EMS. All of our ambulances are (in theory) exactly the same, and there's ALS in almost every municipality with an ambulance station.
[d71wj71] (score 2, diepte 2) > medics gave the rest via carotid vein

Lol thats a real bad day there
[d724bwp] (score 2, diepte 5) Stop trying to compare apples with oranges.
[d71pxp3] (score 2, diepte 0) I just wanna punch everyone crowding around asking what bag he was using in the fucking face every time I see an OD. It's nuts watching them all flow to the same corner.
[d71nwgr] (score 1, diepte 4) What is snoring respirations?
[d71cyt2] (score 1, diepte 4 OP) Why so low? You cannot OD on Narcan so do what /u/Circusmidget said and go big or go home.
[d721lis] (score 1, diepte 8) That's fair and "most" obviously wasn't a good word to use.
[d71nvb4] (score 1, diepte 3) You don't go to jail for being an addict or being high. You do go to jail for possession, but the majority of overdose stories like this don't get any action other than a bill from the responding EMS agency.
[d721dsn] (score 1, diepte 3) Take that empathy elsewhere. What does bagging them is easier mean?
[d71odkg] (score 1, diepte 1) Exactly.
[d72xkr1] (score 0, diepte 1) Anything you say can and **will** be used **against** you in the court of law.
[d722doi] (score -1, diepte 8) cliched aphorisms aside, putting people in jail for possession of a drug is ludicrous by any standard.
[d71jvlg] (score -7, diepte 2) An addict with obvious problems is afraid to admit it because the only "help" they will recieve is a pair of bracelets.
[d71uplj] (score -7, diepte 6) Wherever you live, your state is still arresting people for possession of a drug and that is ridiculous by any measure.
[d71ku6m] (score -8, diepte 4) That's the exception. The majority of addicts end up in prison. 

You can't deny that the drug policy in the US is God awful. If you do deny it, you ought to educate yourself on policies in other countries and view the statistics. Start with Switzerland.

