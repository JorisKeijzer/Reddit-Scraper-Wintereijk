# Label-batch batch_0398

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
Schrijf het resultaat naar `batch_0398.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: vsn5hb, 1xp6842, 3mv4yk, 66rne3).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD vsn5hb ===
SUBREDDIT: r/CampingandHiking
DATUM: 2022-07-06  SCORE: 0  REACTIES: 31
TITEL: Moab 2s causing feet pain & possibly knee pain too. Any reccomendations for good hiking shoes for knees?
POST (source_id=post):
Moab 2 causing foot pain/ possibly knee pain too? Has anyone experienced similar?

After I started wearing the Moab 2s it seems like my feet hurt a lot. I never had this problem with my old cheap hiking shoes from decathlon. Those hurt my toes when walking downhill but these Moabs really hurt my feet as a whole/ especially around the arch. I heard so many good reviews about this brand so I’m quite confused. 

I also ended up with knee pain soon after getting these new pair of shoes so I’m starting to wonder whether the shoes could have caused knee pain as well. An alternative explanation could also be that I overexerted myself and hence my knees are not feeling good and as a result I’m walking differently and hurting my feet. But even walking around town in them hurts my feet. I have not been hiking in them just walking around!

Would anyone have recommendations for hiking shoes that are low ankle, good for knees, feet and don’t require much breaking into?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[if2q7jn] (score 3, diepte 0) North face ultra 109 The best hiking shoe I have come across I absolutely love them I have lower back pain and knee pain to begin with these shoes are incredible I just did a 26 mile loop over 2 days I’ve never felt better
[if2nfuh] (score 2, diepte 4) No! Both went straight to the trail for 30 mile backpack trip. Wear appropriate socks (my go-to is darn tough, heavy). Take regular breaks. I usually stop for a few minutes every 30 and let the sweat dry between the legs and even take off socks depending on exertion. Change to dry socks as needed.

Basically nothing different than broken-in boots on a strenuous hike. Im not usually trying to set speed or distance records so breaks are easy to work in to the day without causing stress. Take care of yourself so you can finish the trip.
[if2nhur] (score 2, diepte 4) I have the 2, low.
[if2ii3i] (score 2, diepte 7 OP) Do you use any random cheap poles or did you invest in one?
[if2l2yp] (score 2, diepte 8) Black Diamond poles. Don't know which ones. Had them for years now.
[if30hix] (score 2, diepte 0) I'm a runner/hiker/backpacker. I've tried so many hiking boots/trail runners over the past few years and finally found a pair that works for me - the new Merrell Moab Flights. Completely different than the moab 2 boots. They have the thin vibram sole which provides the right amount of protection and it still has that great slight cushioning of a road running shoe. No breaking in required. It's lightweight and breathable and holds up really well. I will be very upset if they discontinue it. 

If you're not a fan of the non-cushioning "hard" low to the ground trail runners, I'd highly recommend the Moab Flights.
[if3rhrh] (score 2, diepte 2) yup! they have the bottom sole like a hiking shoe but the comfort of a running shoe. they have a lot of reviews on the website if you want to read what people are saying. REI also sells them and has free returns even after you try them out if you don't like them. 

The shoe's basically what I've been looking for for years and I think it's great after trying out so many others.
[iyf75x9] (score 2, diepte 1) I had the same problam as op just now and started researching. I just wanted to say thank you for your answer, this is the most informative answer I've found so far.
[if28n2v] (score 1, diepte 0) MOAB is a Merrell yeah?  I can’t wear Merrells for all the same reasons you mention. Switched to Salomon and Vasque. So much better.
[if2awsv] (score 1, diepte 1 OP) Which Salomon’s and vasque’s have you used? And did you also have knee pain or just feet pain? Interested to know how you felt in them as well
[if2igmp] (score 1, diepte 2) Vasque Talus 3/4 boot and Salomon X Ultra hiking shoe.

I’ve been off the Merrell’s for so long I don’t remember the discomfort - 6 years ago. I went through 3 or 4 styles trying my best to like them before I ditched the brand and went to Salomon then Vasque. 

I also wore out a pair of Lowa’s over several years. They were supportive, comfortable and waterproof but I won’t re-buy the same style because they’re heavy and act like buckets during creek crossings. Also, for $400 I can buy 3 Salomons that are super light and dry quickly for low pack weight (35#) adventures from spring through autumn. 

US 13, med width.
[if2ivlw] (score 1, diepte 3 OP) Between Vasques and Salomon's do either need some time to adjust to/break into?
[if6vnp6] (score 1, diepte 5 OP) >Altra Lone Peaks

Could you share with me what socks you use?
[if2limb] (score 1, diepte 3 OP) Oh and the Salomon X Ultra hiking, do you mind sharing which versions of you do you like best? There are so many versions of it!
[if2ascw] (score 1, diepte 0) Had that problem as well. Changed the insoles and that cured the problem for me.
[if2bkpd] (score 1, diepte 2) Yes, but the edge version. I've got a sweaty feet problem, so prefer the non leather uppers.

Have had multiple sets of various Moabs through the years and always had that same issue before swapping insoles out.

FWIW I prefer trail runners if I'm out west, but I've found they get shredded too damn fast in NH/White Mountains, which is where I'm usually at.
[if2c55j] (score 1, diepte 3 OP) What do you swap the insoles to?
[if2c6m5] (score 1, diepte 3 OP) Also when you said you had the same problem, do you mean feet pain or knee pain as well when using this shoe?
[if2ddgw] (score 1, diepte 4) Feet. 

I've got a wonky knee, but unrelated to footwear. Blew it out playing sports years ago. 

I use these insoles:

Sof Sole Insoles Men's ATHLETE Performance Full-Length Gel Shoe Insert https://a.co/d/2T1WQvV
[if2f70z] (score 1, diepte 5 OP) >I use these insoles:  
>  
>Ok thanks a lot!! Also any tips to deal with a wonky knee while hiking? It's the first time I am dealing with knee pain so a little worried
[if2fv0u] (score 1, diepte 6) Trekking poles for the down portion of hikes helps immensely!

Felt like an old man when I bought them and then felt like an idiot for not having bought them previously once I used them...

Live and learn.
[if2bkju] (score 1, diepte 0) I have had 3 pairs of Moab 2, and been very happy. They are my first good hikers above standard tennis shoes.
[if2d781] (score 1, diepte 0) Altra Olympus
[if2m3eg] (score 1, diepte 0) Scarpa and Lowa are the best hiking boots ive found. Both imported in my area, $200-300 and they last me 2-3 years. Become work boots. And the cycle continues.
[if2mqy2] (score 1, diepte 0) Merrells are great beginner shoes but I wouldn’t recommend them to anyone who hikes more than a couple miles/times a year. Best shoes to get are Altra Lone Peaks. They are immediately comfortable, have a large toe box for toe spread, and have a drop heel that make you feel like you’re walking on barefoot clouds. Bulky boots are dead, light trail runners are where it’s at.
[if2pp03] (score 1, diepte 0) Oboz
[if2t2d8] (score 1, diepte 0) North face ultra 109 no break in at all! Ready to go!
[if34wir] (score 1, diepte 1 OP) Does this work well for long distance multi day hikes as well? I think I worry about wearing shoes that are completely trail runners as I have always worn some kind of low ankle hiking shoe. I never had this pain problem until these Moabs though...
[if3giq7] (score 1, diepte 0) There's no right answer. I've sold shoes for the past 5 years and with each shoe, some one either loves it or hates it. So you can NEVER trust shoe reviews on comfort because no one has your feet. I can't tell you how many times people come in with returns using the phrase "I read that these were supposed to be comfy and they hurt my feet".

The biggest things to look for in your shoes comfort wise is as you mentioned, where the arch is hitting. Everything else can get broken in and a little more comfy but not the arch. If its hitting weird then ditch the insole like someone mentioned above and find an arch support that works for you. If you do that, then most shoes become comfy and wearable because you have proper support. Sometimes the shoes structure has an arch and there's no way to change that, just buy another pair.

Its tedious and annoying but there's nothing wrong with buying a pair, walking around the house for a few hours a day then returning them if they hurt. You'll never know the true comfort in a shoe walking in the store for a few minutes. As long as they are in a re-sellable condition, there won't be a problem.

I can't whole heartedly recommend a particular shoe (especially since I wear the MOAB 😆) but your not the first person I've heard say they dislike these shoes.
[if3j9gf] (score 1, diepte 1 OP) Maybe could you recommend a few that I could buy on Amazon to try out? They allow free returns within 30 days so that gives me time to try them on and walk around in them
[if3jmno] (score 1, diepte 1 OP) I can never seem to find the right shoes… my old hiking shoes would make my toes hurt a lot but not at least my whole arch. These moabs make my arch hurt
[if2axrt] (score 0, diepte 1 OP) Did you have the Moab 2s?

=== THREAD 1xp6842 ===
SUBREDDIT: r/loseit
DATUM: 2026-11-06  SCORE: 2  REACTIES: 31
TITEL: Other ways of exercising with Plantar Fasciitis
POST (source_id=post):
I really want to try to lose weight but I’m having such a hard time keeping my calories in a deficit without exercising. However, within the first week of really trying to lose weight and commit to basic cardio, I strained a muscle in my foot and now have plantar fasciitis. I’ve never had this before and even after a month I can barely walk more than 10 minutes without being in a lot of pain.   
Are there any other types of exercises I can do in the meantime so I can burn some extra calories that won’t continue to worsen my foot? I went to the doctor and they pretty much just said wait for it to get better but my weight gain is just worsening as I’m being forced to remain sedentary.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19s7s08wg5kao] (score 9, diepte 0) push ups  
sit ups  
pull ups  
leg raises  
cycling  
swimming
[19s7rtg2xf30k] (score 7, diepte 0) Still walk while you’re treating the plantar fasciitis, if all you can manage is 10 mins then 10 mins it is. Do you have solid advice on walking technique, foot muscle exercises, calf exercises, calf releases? Barefoot shoes will also help you here (though not immediately) 

Weight training, cross trainer and stationary bike are great for this 

I had PF for probably 18 months total during pregnancy and post partum, it was awful
[19s82a0e7e9dx] (score 5, diepte 0) I just had a major flare up. Biking and weight training worked fine for me. Also do a lot of calf stretches. 

I waited three months and finally had to get a cortisone shot. Feel so much better now!

Also check out your shoes and inserts. You don’t want shoes that flex.
[19s7s26h4ca2q] (score 3, diepte 0) Can you get to a pool?

Water aerobics, swimming, or just walking in the pool are all great forms of exercise.
[19s7s29hforur] (score 2, diepte 0) Swimming maybe?
[19s7y468mc7b9] (score 2, diepte 2) What do you mean by making huge diet changes? Do you have access to a gym for exercise? Plantar fascitis is always going to be the worst in the morning when you wake up and will ease throughout the day as the tendon loosens up from normal activities. I work construction and had it for about 6 months. On my feet all day. Then one day it disappeared.
[19s82ljodfi0w] (score 2, diepte 0) Get some inserts for your walking/running shoes that help with PF. It was nice and day how much it helped me.
[19s8b7lrvjwg3] (score 2, diepte 0) For cardio: swimming or and most importantly **weight lifting.** It’s the only proven way to get rid of pf.
[19s8dk8708hdv] (score 2, diepte 0) I can’t express enough how rolling my foot on a frozen water bottle helped! 

My podiatrist was pretty blunt- replace worn out shoes - look for sole wear and stress patterns - and stretch. Lots more posterior chain stretches. It took me years to take the advice but I’m back running again
[19sa0h86tzdvm] (score 2, diepte 1 OP) Thank you so so much, I really appreciate this!!
[19s8aae68f4sg] (score 1, diepte 2) I was told by my podiatrist to never be barefoot. I use special arch support insoles (not the cheap ones from the grocery store) in my day to day shoes at all times, and minimize time in shoes that can't use those. The best brand I've found ((and the one the podiatrist suggested) is PowerStep. 

My podiatrist did not have me stop running, but he did have me spend extra time stretching my calves. 

I also got these metal balls that are supposed to be used in place of ice in certain types of drinks. You can store them in the freezer to get them cold, and they work a lot better than a frozen water bottle. I ice my foot while wearing socks, though, because I couldn't do it without. A couple times I used the metal balls without them being frozen, and they provided a little cooling while also being good for stretching the foot. 

It has gotten a lot better to wear it only bugs me occasionally after a long run.
[19s8bf7iigu0x] (score 1, diepte 3) I was also told to never be barefoot, and when I started following that advice, the PF got MUCH better. I wear asics sneakers from morning to bedtime some days—I swap between pairs so my in the house sneakers don’t go outside and vice versa.

I’d done everything from ice to PT to cortisone shots, but never being barefoot helped the most.
[19s8brlqxyhhg] (score 1, diepte 4) Yup. I put nice insoles in my retired running shoes, and I wear those all the time. Literally put them on when getting dressed, and take them off at bedtime.
[19s8wb8chelms] (score 1, diepte 2) Check this out, I found it very useful 

https://www.scribd.com/document/728306014/plantar-fasciitis-guide-dr-angela-walk-63f2a87a

Also, ice is good at the start/when there’s a flare up, but otherwise ice and NSAIDS can impede healing (inflammation is Important!)
[19s7wkr3pq96s] (score 1, diepte 0) You're having a hard time keeping your calories in a deficit because youre eating too much
[19s7ytef9kjr4] (score 1, diepte 4) If youre going to the gym switch from treadmill to the bike and do more strength training. Try to prioritize protein before fats and carbs in your diet as well. Make small changes like zero sugar drinks. Track your calories and leave yourself room for some indulgence. Consider insoles or better shoes as well.
[19s88ulks13wk] (score 1, diepte 0) Plantar is just the worst. It feels awful and aim sorry you’re going through this.

For me, weight loss has been the best medicine. I ended up running through my plantar and it wasn’t helping. I started calories restricting this year pretty significantly. I’ve lost 55lbs since May 2026 (SW: 254, CW: 196) and my plantar fasciitis is gone. Just gone.

I hope you can stick with your weight loss. I still am looking to lose another 30lbs but what I’ve lost so far has had an incredible difference for my quality of life.
[19s8cct2aos1v] (score 1, diepte 0) I have plantar fasciitis. Go see a podiatrist and a physical therapist.

Take ibuprofen to relieve the inflammation. There are tons of stretches and strength training exercises you can do to improve the plantar fasciitis. I do them daily to keep it under control. If it doesn’t improve on its own, a cortisone shot is very effective, but you’ll still need to keep doing the stretches and exercises to maintain improvement.

In the meantime, just keep an eye on what you’re eating. When you can’t be on your feet, it isn’t just deliberate exercise you’re missing out on, it’s the little things like walking to the corner post office box, or choosing to sit at a social function when you would normally be up and walking around, etc.
[19s8d0296k64l] (score 1, diepte 0) I had PF for over a year and every step was excruciating. I ended up using a brace at night and then supplementing magnesium--which I think was the final piece of the puzzle that cleared it up finally. I avoided walking as much as I could, but things like cycling didn't bother me.
[19s8h6oith7np] (score 1, diepte 0) do yoga!!! It completely fixed my plantar fasciitis!
[19s8nz8ymqwp0] (score 1, diepte 0) Oof, that's rough, I've been there. Swimming or water aerobics were a total game-changer for me when my PF was bad. Zero impact but still a great workout. Hang in there!
[19s8ra85v1uyo] (score 1, diepte 0) Go to YouTube and search in the YouTube search box for chair workouts. You can also search more specifically for chair yoga, chair workout with dumbbells, chair cardio, etc.
[19s8v6hnihfcw] (score 1, diepte 0) Shoes. I had it terrible on and off for 2 years. Once I got a proper set of shoes with extra support, the PF went away and has never come back.
[19s9fevpj6hoh] (score 1, diepte 0) The doctor shouldn't have said to just wait. You'll spend years in a vicious cycle of hurting - waiting - walking - hurting.

He should have given you the easy at home exercises to fix the plantar fasciitis like my podiatrist did. 

Like you, I was scared to aggravate it so I stopped walking. That was very wrong and tightening up the wrong stuff. The official exercises are in the next message as a link.
[19s9fhm2uh7gl] (score 1, diepte 1) Orthopedic surgeons packet on exercises to fix your foot: https://www.orthoinfo.org/globalassets/pdfs/2022-rehab_foot-and-ankle_final.pdf

Number 1 and 2 look easy but hurt like a mother with plantar fasciitis. If it hurts, you're doing it right. Just don't jerk or make the motion sudden.
[19s7ut97fd1xf] (score 0, diepte 1 OP) Idk why I’m getting down voted for this, can someone explain?
[19s7sb6vzcohs] (score 0, diepte 0) Cycling your legs upward while lying in bed can burn calories.
[19s7s94nsh3wl] (score -1, diepte 1 OP) Oh man I can NOT imagine dealing with this while pregnant, you are a soldier 😫 I wasn’t given any advice on stretches or exercises or anything though, I was just told to gently massage the bottom of my foot with a tennis ball and use an ice pack but the ice pack made it hurt more so I haven’t been doing that much. I was also recommended to use shoe inserts, but are barefoot shoes a better option?

As far as walking though I’m currently a college student so I do walk a bit but on the days where I have farther classes my foot hurts more later in the day and the next day as well so I kinda just assumed it’s best to walk as little as possible. My doctor told me “you know your body, you’ll know when to stop” but I honestly I have no idea when I should be stopping or when I should push through the pain. I’ve had joint problems all my life and have the tendency to push through the pain but it seems to only make my issues worse so I figured I’d try to stay conservative on my foot issue, but idk if that’s what I should be doing. My insurance is through my college so that’s the only doctor I can see without a referral, and they’re quite dismissive so I didn’t get much info on what I should be doing.  
Thank you for the feedback though!!
[19s7yed1tb01t] (score -1, diepte 3 OP) Damn I’m rly hoping mine just goes away like that :/ glad yours is gone tho. As far as huge diet changes, decreasing your calorie consumption by a third is, in my opinion, a pretty big diet change. I know I’m going to have to make diet changes (and I’m trying) but exercise makes it a lot easier. I’d rather eat 1,800 calories a day and burn 300 calories than only eat 1,500 and I know that’s what will be sustainable for me. For me though my foot doesn’t hurt at all in the morning and only hurts after I’ve started walking, so maybe I don’t actually have plantar fasciitis? Idk, I’m just going off what my doctor told me tbh, I don’t know much about feet lol
[19s7rla2swo3n] (score -2, diepte 0 OP) I also want to mention that GLP-1’s aren’t an option for me right now, as I had severe gut issues earlier this year and I do not want to risk it coming back. My gut motility is a bit messed up, and I’m too afraid of gastroparesis to go on any GLP-1 if it’s not required for diabetes/pre-diabetes.
[19s7xskdukh6s] (score -2, diepte 1 OP) I am aware, that’s why I’d like to exercise to burn excess calories and remain in a deficit without making huge diet changes and feeling overly restrictive. I’m a 5’ 3” woman, a deficit calorie range for me is like 1,200-1,500 calories. I know myself and staying at that calorie range without exercise isn’t realistic for me, especially long term.

=== THREAD 3mv4yk ===
SUBREDDIT: r/Fitness
DATUM: 2015-09-29  SCORE: 1  REACTIES: 31
TITEL: Gym wear (shoes more specifically)
POST (source_id=post):
I'm looking to upgrade from the crappy 20-30$ walmart shoes I bought which do a good job but I'm sure do not support my back/feet as some better designed shoes might.

My issue though also is where do you guys get affordable sportswear? New Balance and everything Nike/Adidas/Reebok starts off at 120$ and goes way up. How is there no mid-range price for sports shoes? I'm looking for better support for my back especially (hurt it one too many times) but not for olympic grade shoes. Any suggestions on where to buy or what brands to look for?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cvid2ma] (score 3, diepte 0) As often as this is asked, have you tried browsing previous threads?

https://www.reddit.com/r/Fitness/search?q=what+gym+shoes&restrict_sr=on
[cvihv7h] (score 2, diepte 2) wal mart actually sells like $12 shoes that are perfect for lifting, they look like chucks.
[cviebwx] (score 2, diepte 0) I wear Vibram Fivefinger Komodosports ($80ish) and Merell Vapor Glove 2s($80ish).  A plus is they don't wear out.  My vibrams are actually 100% washable, I just throw them in the washer.

Both have zero heel lift.  Whenever I suggest someone squat or deadlift in socks they instantly love it!
[cvij8to] (score 1, diepte 3 OP) 12$ Shoes are exactly what i'm trying to replace with some mid-range more serious gym comfort shoes lol.
[cvijatv] (score 1, diepte 4) what do you mean by 'comfort' though?  
the chucks style aren't uncomfortable.
[cvijqb6] (score 1, diepte 5 OP) I mean shoes that would be fitting more for gym workout and provide better comfort/stability that 20$ walmart shoes without slamming 120-180$ into Class A grade sport shoes.
[cvijy1m] (score 1, diepte 6) that's what i'm trying to tell you that you won't get any better stability than something like chucks,vans or $12 wal mart shoes and they are perfect for lifting due to their thin sole.   
the next step is getting lifting shoes like adipowers or romaloes.  
i think adidas sells not so great lifting shoes called powerlift 2.0
[cvihw1c] (score 1, diepte 2) Online worked for me. Adidas gave a coupon for their online store when you subscribed to their email.

I think there's a couple websites that have free return shipping if you live in America, but I don't so I can't recall what they are.
[cvidcgs] (score 1, diepte 0) I recently got some reebok crosscut nano 4.0s on Amazon for about $65. I tried them on at sports authority first. Reebok.com was recently running a sale on them too (search slickdeals.net  for more info)

Edit - I also got my adidas powerlifting 2.0s for about $60 at an adidas outlet store during a sale.
[cvidork] (score 1, diepte 0) Zappos homie! Always good deals. Set up some alerts on amazon for sales on athletic shoe brands that you like.
[cvjg34x] (score 1, diepte 1 OP) Damnit, the site is amazing overall but they don't ship to canada. All the good stuff is in the U.S ughhh
[cviefqw] (score 1, diepte 1 OP) Odd, wouldn't you want heal support while doing things such as squats? I'm just talking out of perspective i'm curious.
[cvig524] (score 1, diepte 3 OP) What do you recommend for gym workouts thought? It terms of shoe type/sole. As far as stability goes I dont do much more than squats and deadlifts and my goal is not to aim for Mr Universe, simply to improve muscle strengh. The rest of the exercises are rarely pressing on my feet with a substantial mount of weight. It's just regular weight training with cardio.
[cvihnhp] (score 1, diepte 4) On certain lifting days, like triceps/biceps for example, Ill just wear regular tennis shoes.  To prevent hurting your back don't pay a ton of attention to attire.  Look at form.  On things like OHP, squeeze your glutes to minimize the curve of your lower back.  On squats, only go as low as your hamstring flexibility allows before you get buttwink.  On deadlifts, keep a flat back...ish.  And when lifting up barbells always get low into a position where you are lifting it up with a flat back...ish.  I see this all the time, where people are lifting plates with a really curved back.  I can imagine it's not very good on your spine.

If you're really deadset on some olympic lift type shoes there are some midrange priced shoes.  I've always heard great things about the Wei-Rui lifting shoes.  http://www.maxbarbell.com/collections/weightlifting-shoes/products/warrior-wei-rui-weightlifting-shoes

But also, almost everyone agrees on a flat soled shoe for deadlifts.  The thicker the sole, the more deficit you're lifting from.  It's quite common for a tennis shoe to have a 1/4-1/2 inch lift on the heel compared to the toes.  This leads to more weight being shifted to the front of the foot which is not optimal (uses more quads). In addition to that, it's like you're lifting the bar from a half inch block compared to barefoot.  There's few people who deadlift in olympic lifting shoes.  

Oh my gosh, I've totally forgotten about Chuck Taylor shoes.  They're flat soled and solid rubber.  They are pretty thick and heavy, so there is a slight disadvantage on deadlifts (like a slight deficit deadlift).  But alot of powerlifters use them.  Just google "chuck taylor shoes powerlifting" and you'll see tons of results.
[cvifzfo] (score 1, diepte 4) Thank you!
[cvig22k] (score 1, diepte 3 OP) My goal is to have something that will support the poor abuse my back has had due to stupid/poor decisions i've made that have left me quitting the gym for a month every time. Granted it happened only 3-4 times in my life over the span of 6 years but it's still the shittiest feeling in the world lol
[cvigtez] (score 1, diepte 5 OP) It's not that complex lol. I've hurt my back, why is very traceable I did silly rookie mistakes at the gym. I just want shoes that are more catered sur supporting my weight but I guess that would go directly into getting lift sole shoes. That should be a no brainer I suppose. 

And yeah back healing takes forever i swear. I got a cold 3 weeks ago and the cough re-ignited my back pain for another 2 weeks when I had just gotten out of a month of healing and feeling ready to hit the gym. It just sucks.
[cviice4] (score 1, diepte 3) Lifting equipment is not the crutch you make it out to be.
[cvilgfe] (score 1, diepte 4) I make out it to be? Where did I say it's a crutch? Maybe that's what you think subconsciously?

That's pretty hilarious to see people get buthurt over something I wasn't even writing about.
[cvim2kq] (score 1, diepte 5) You say the elevated heel makes your strength specific to the lifts and less specific to anything else.
[cvimbzp] (score 1, diepte 6) Yes? What's wrong with this statement?

PS, i edited it, didn't make sense to me.
[cvimj3o] (score 1, diepte 7) I just don't subscribe the the belief that using tools such as belts, shoes, straps etc is sub-optimal in anyway. When used for their intended purposes they aid in overall strength
[cvin60i] (score 1, diepte 8) I never said using those tools is sub-optimal. One has to do stuff relatively specific to his goals and priorities. Strength is a skill. So is squating with or without shoes, with or without belt. Just my opinion.
[cvifuig] (score 1, diepte 0) Whatever your opinion on them, Reebok has a few different Crossfit branded shoes that are decent/low price point. 

I have [these](http://www.amazon.com/Reebok-Mens-Crossfit-LO-Training/dp/B00P2LDRH0) because I like a flat sole, but still wanted something stable. 

If you want an Oly style shoe, these go on sale occasionally, but right now are about $90 [LINK](http://www.amazon.com/Reebok-Mens-Crossfit-Lifter-Training/dp/B00RW1B9P0/ref=pd_srecs_cs_309_3?ie=UTF8&refRID=1Y957Y1JA7D3HA20AHZT&dpID=41xLKemSJqL&dpSrc=sims&preST=_SL500_AC_SR170%2C250_)

I've always thought Inov8s looked decent too, but never tried a pair [LINK](http://www.amazon.com/Inov-8-Fastlift-Weight-Lifting-Thyme-Orange/dp/B00QTCZFVC/ref=sr_1_2?s=apparel&ie=UTF8&qid=1443555424&sr=1-2&nodeID=7141123011&keywords=inov8)
[cvig9s0] (score 1, diepte 0) Nike store always has good deals in the clearance section for under 100
[cviivsj] (score 1, diepte 0) I lift in Vans Authentic Classics. $45 bucks, stable, and comfortable. No heel rise. Very similar to Chucks which are a cheap gym staple. 

http://www.zappos.com/vans-authentic-core-classics-black
[cvid7cp] (score 0, diepte 1 OP) My question is really more centric on where can I find mid-range priced sports shoes, more than the type of shoes I need. I can see all those threads about what shoes to get no so much where to get less wallet-raping shoes.
[cvifiku] (score 0, diepte 2) I've never had problems with ankle support.  And you're not always going to have squat shoes in everyday life.  But I only squat 275 for 1, so take that as you may.
[cvifp7z] (score 0, diepte 2) Better question, why WOULD you want it? It's an artificial thing making your strength more specific to the lifts and less ~~specific~~ **edit**: *universal* to anything else. If you're after the biggest weight on the bar and heels allow you to lift more, then it fits your goal. My goal is to use as less "help" as possible. This is why I deadlift and squat barefoot and wont ever use a belt, gloves or straps. There is zero point in it for me.

And if you're on a budget - socks will do ;)
[cvifx7b] (score 0, diepte 3) Perfect explanation
[cvig9jk] (score 0, diepte 4) Seems to me your issue is complex. I'm not completely sure if buying special equipment is the answer, personally I look a mistake in principles I use. Good luck to you with your back. I've hurt my lower back a month ago, still can't deadlift or squat. It heals so slow.

=== THREAD 66rne3 ===
SUBREDDIT: r/weddingplanning
DATUM: 2017-04-21  SCORE: 8  REACTIES: 31
TITEL: [VENT] I am seriously ready to cut off my feet. I never thought finding shoes would be so hard.
POST (source_id=post):
At this point I have ordered and returned more than 15 pairs of flats. As well as gone on three shopping outings where I tried on another 15+ pairs and I still don't have shoes. 

To make matters worse my lovely mother, who really just wants to help, made me an appointment to get my dress altered back in September. I didn't have me shoes yet and didn't realize how stupid that was. She hemmed my dressed to me wearing flip flops. So I can't get any shoe with more than .5in heel. I ordered and loved [these](http://www.bhldn.com/shop-shoes-accessories-shoes/jeni-flats/productoptionids/b8df1319-232a-4c6f-a05d-cdf74da57ed1) and with their .75 heel they are too tall. My feet stick out when I walk. :( 

I just want comfortable, beautiful, special wedding flats for under $200. Why does that feel impossible right now? I am ready to say screw it and just go barefoot!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dgkqi41] (score 9, diepte 0) Have you looked into [Shoes of Prey](https://www.shoesofprey.com/)? You can customize the shoe to suit your needs. I have no experience with it personally, but other people here have ordered from them!
[dgkqk7f] (score 5, diepte 0) What is it about them that is uncomfortable? They all seem like a very similar style with the almond toe.   Maybe try a different style? Open toe perhaps?
[dgl2yiq] (score 4, diepte 2) I think you're WAY overthinking this. I promise no one will be looking at your feet on your wedding day. Get whatever you love and are comfortable and if they show, so be it. No one will care or notice.
[dgkuw4m] (score 3, diepte 0) Okay, I see that everyone else has given you great advice, so I'll go a different way...  I love shoes.  Is it horrible if they show?  Maybe find a beautiful pair that you'd like to show off, as a peep show of the shoe (similar to a peep toe shoe).
[dgkyy9k] (score 3, diepte 0) I think you need to make sure whatever you find is cute and comfortable. I get the worry about the heel and the hem, but as someone who went to 5 weddings this past fall, I couldn't tell ya what a single bride wore shoes-wise, or where her hem fell. Don't let this stress you out anymore. You'll find something just right.
[dgkqbgj] (score 2, diepte 0 OP) * [shoe one](https://www.amazon.com/gp/product/B00WGV7IEC/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe two](https://www.amazon.com/gp/product/B01JIPHGDQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe three](https://www.amazon.com/gp/product/B015IO5IKY/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe four](https://www.amazon.com/gp/product/B00IA9V7CI/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe five](https://www.amazon.com/Betsey-Johnson-Womens-Ballet-Champagne/dp/B00E93ZH70/ref=sr_1_4?s=apparel&ie=UTF8&qid=1492805122&sr=1-4&nodeID=7141123011&psd=1&keywords=betsey+johnson+blue)
* [shoe six](https://www.amazon.com/gp/product/B01H4X8GQA/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe seven](https://www.amazon.com/gp/product/B01LW3O6TY/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe eight](https://www.amazon.com/gp/product/B00GO9E90S/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe nine](https://www.amazon.com/gp/product/B01M6X0WFU/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe ten](https://www.amazon.com/gp/product/B01M5CKPR5/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [shoe eleven](https://www.dsw.com/en/us/product/nina-windi-ballet-flat/398124?activeColor=276)
* [shoe twelve](https://www.thewalkingcompany.com/abeo-samantha-neutral-white/47558)
* [shoe thirteen](https://www.thewalkingcompany.com/abeo-sylvie-neutral-white/45873)
* [shoe fourteen](https://www.shopbop.com/melinda-flat-sandals-badgley-mischka/vp/v=1/1534382954.htm)
* [shoe fifteen](http://www.samedelman.com/en-US/Product/EC0223205-3010100/Sam+Edelman/Gold+Leather/Felicia+Ballet+Flat.aspx)

I have 4 more shoes on their way and if they don't work I don't know what to do. Any suggestions welcome!
[dgkz3hv] (score 2, diepte 1) I like 4 and 5 the best. I kinda agree with the person who posted and said maybe it's ok for the shoes to show a little (I know you said you returned the sparkly BHLDN ones).
[dgl50wd] (score 2, diepte 2 OP) I was convinced that 4 was going to be THE shoe. It was simple, elegant and had subtle gold in it. But when they arrived they were SO cheap feeling. Like the [ones](http://thumbs1.ebaystatic.com/d/l225/m/mKwgmmGJ0vwLx6NUbPDPatA.jpg) you find in Chinese markets. Don't get me wrong, I love those! They're usually cute and cheap. But these felt paper thin and loose. My foot kept falling out of them. It was so disappointing and I had to pay $20 on return shipping. :(
[dgkredp] (score 2, diepte 0) Modcloth has some cute wedding flats! [These](https://www.modcloth.com/shop/shoes-flats/thrill-you-be-mine%3F-flat/147823.html?dwvar_147823_color=MULTI&cgid=#q=Lily&lang=default&start=5) are sparkly and fun; and [these](https://www.modcloth.com/shop/shoes-flats/a-hug-and-a-kick-flat/136302.html?dwvar_136302_color=WHT&cgid=#q=Lily&lang=default&start=12) are just adorable. Good luck on your search!
[dgkw8ug] (score 2, diepte 1 OP) But with those it looked like a bad hem job. If I moved at all you could see them. I might be over thinking it but I wasn't a fan of how it looked. Maybe the gold was just too much contrast? [These flats in rose](http://www.kennethcole.com/women/shoes/willow-suede-flat-888452984990.html) are arriving on tuesday and I hope they work. I think they are simple and elegant..
[dgmlp3y] (score 2, diepte 1 OP) You are my new favorite person ever! I had only seen two of those before. Those Ellen flats are AMAZING. Adding more than one of these to my cart now... Sorry credit card.
[dgl5blx] (score 1, diepte 3) Aw that sucks :(
[dgkqw08] (score 1, diepte 1 OP) Ooooo no. This is dangerous!
[dgkqios] (score 1, diepte 0) The ones you linked are beautiful. Have you looked into having the heels removed? A cobbler would be able to make those sort of adjustments to shoes. I'm not sure the cost though.
[dgkqvf5] (score 1, diepte 1 OP) I didn't think of that and I already sent them back. :(
[dgkqvcw] (score 1, diepte 1 OP) They weren't all uncomfortable! some weren't great quality, or too stiff, or cut my feet in a weird way.. or showed too much toe cleavage. But I think you're right. Open toe or sandals might be best. The Badgley Mischka sandals were suuuuper comofrtable just a bit too narrow. I ordered a similar shoe by the same brand in the next size up to see if that makes a difference. Thank you for your advice!
[dgksn7n] (score 1, diepte 2) I found this closed toed pair of flats from Payless that I loved the look of, and even considered returning my Steve Madden Cache Sandals for them, but my bridesmaid told me that close toed flats always seem to cut into the top of your foot somehow or crush your toes that's why I decided to keep my shoes.
[dgkqpsh] (score 1, diepte 0) THANK YOU this is EXACTLY my struggle! Totally posted about this a while ago lol. 

I ordered the Nina flat too, it seemed promising but ran way too big for me. I ordered a half size smaller that I'm getting in the mail today, so I'm hoping that works out!!

Sam Edelman Felicia flats are seriously like, the best fitting flats in the world for me and so comfy, but there isn't a color/fabric I like enough to go with my dress. Tempted to wear my beat-up rose gold glitter ones that I got years ago. So sad they don't seem to make that color anymore. And, and, I feel like they make a COUPLE colors in silk or velvet, but not a nice ivory or champagne! Come on Sam Edelman...

Let me know how the Badgely Mischka flats (the Abella) feel. I keep looking at their flats and suspecting they wouldn't actually be as comfortable as I'd like so I'd love to hear about comfort and fit!!
[dgkr3ci] (score 1, diepte 1 OP) The Abella's run small and were not comfortable at all. And they felt cheap for the price. 

The Nina's fit okay but mine arrived stained.. and cut the side of my foot uncomfortably. 

I love the Sam Edelman flats but they just didn't feel special enough... maybe because I already have a few pairs that I wear to work all the time? So it just felt like I was wearing work shoes instead of wedding shoes? If they had some silk ivory ones I would be them today. 

I just keep comparing them to all the gorgeous wedding heels that I can't wear because FI is the same height as me and I don't want to look like bridezilla (get it?). :)
[dgkrif3] (score 1, diepte 1 OP) I LOVE those second ones!
[dgks7ys] (score 1, diepte 2) All the shoes from the Loly in the Sky brand have great reviews for comfort, and those second ones have cute little sayings printed on the bottom! (You can see more photos in the reviews)
[dgkrs1r] (score 1, diepte 0) You could try *actual* ballet slippers. They might be a little whimsical, but I think they're super pretty and definitely comfortable and not too tall!
[dgl56rx] (score 1, diepte 3 OP) I know that you're right. I definitely am. This is like the one thing that has me stressed out. Everything else has been pretty easy. I just keep thinking of all the wedding photos of shoes. And how the have to be pretty. :(
[dgl2ku1] (score 1, diepte 0) Have you tried the maple sugar coloured cole haan shoes?
[dgl551w] (score 1, diepte 1 OP) No I haven't! Maybe I should try them! Are they comfortable?
[dgp9o99] (score 1, diepte 2) They are one of the most comfortable brands out there. The bottoms arent made of cardboard (like many other brands of flats)
[dgl6jrz] (score 1, diepte 0) My shoes are the betsy johnson lucy flat in the rose gold color. Not sure if you are open to pointed toe. I had to go up a half size but they are comfy. They feel like they might dig into my heel a bit but nothing some heel protectors wont fix!
[dglebm8] (score 1, diepte 1) Shoe twin! They're perfect and so comfy!
[dgleae2] (score 1, diepte 0) [These](https://www.reddit.com/r/weddingplanning/comments/5ptalq/found_my_wedding_shoes_needed_flats_for_my/?st=J1STXECS&sh=5bd9f053) are my flats for the wedding. They are really comfortable. Not sure if they're what you have in mind but since you're trying all flats try these too!
[dgmlfx2] (score 1, diepte 0) Idk if you have other specifications besides a heel that is .5 inches or less. Maybe one of these will work for you!

1.  [one](http://www.zappos.com/p/calvin-klein-ghita-blush-patent/product/8703987/color/13242)
2. [two](http://www.zappos.com/p/tory-burch-jolie-ballet-light-oak/product/8819267/color/110642)
3. [three](http://www.zappos.com/p/tory-burch-blossom-ballet-silver/product/8814111/color/632)
4. [four](http://www.zappos.com/p/blue-by-betsey-johnson-lucy-blush-satin/product/8644207/color/13505)
5. [five](http://www.zappos.com/p/cole-haan-tali-bow-ballet-maple-sugar/product/8447107/color/69925)
6. [six](http://www.zappos.com/p/nine-west-starship-off-white-fabric/product/8680082/color/687497)
7. [seven](http://www.zappos.com/p/nine-west-marie-white-silver-leather/product/8879117/color/7800)
8. [eight](http://luxury.zappos.com/p/kate-spade-new-york-globe-powder-nappa/product/8778134/color/14426)
9. [nine](http://www.zappos.com/p/aldo-phay-metallic-miscellaneous/product/8929157/color/636916)
10. [ten](http://www.keds.com/en/women-ourshops-kedsxkatespadenewyork-1/?sma=sm.0000nouq1awazd80zth1t4nnn101c#prefn1=itemStyle&prefn2=material&prefv1=Champion&prefv2=Glitter%20and%20Shine)
11. [eleven] (http://www.zappos.com/p/ed-ellen-degeneres-langston-pink-leather/product/8917304/color/561?ef_id=WLMU5AAAAHzJDLfD:20170423024737:s)
[dgniycf] (score 1, diepte 0) So I just went to the Aldo store this weekend because I saw that they had some light pink satin embellished ballet flats with ribbon straps - which seemed like exactly what I was looking for. I went to a store near me because I saw they were in stock and I'm so tired of trying things on from ordering them online and not knowing if they would fit. When I got there I tried those shoes on but also some pink suede ballet flats covered with rhinestones that I decided to go with! Finally cute flats that are comfy and flexible that won't fall off my feet. Not only that, but they had a bunch of shoe accessories like shoe clips and I got some crystal-studded bow shoe clips. Thought I'd share since we were having the same shoe struggle!

