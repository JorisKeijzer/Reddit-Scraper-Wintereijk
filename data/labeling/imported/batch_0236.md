# Label-batch batch_0236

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
Schrijf het resultaat naar `batch_0236.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 3eiu6u, 70hbn5, x3d3d5).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3eiu6u ===
SUBREDDIT: r/loseit
DATUM: 2015-07-25  SCORE: 0  REACTIES: 47
TITEL: I have flat feet and it makes running way too hard.
POST (source_id=post):
I have really flat feet and anyone who has this condition knows how bad it is and those who don't imaging running on burning gravel in socks. I weigh almost three hundred lbs so that makes it even worse. 

And the sad truth behind it is that no special shoes or inserts can make my feet be any less flat.

So my question is what are some good cardio workouts that will help me drop some weight so make running less painful.

And for people with flat feet what are some things you do to alleviate the pain or at least hold it off a little.

And for all the hateful people i am not using this as and excuse to not run or work out I want to run because it has the best results but i can't run very far as it is.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ctfcst6] (score 8, diepte 2) Let me back up: read the faq.
[ctfcpet] (score 7, diepte 0) Eat less. Lose weight. Forget about running if you can't run. Eat less.
[ctfd501] (score 7, diepte 4) If dieting is "not enough", then you're not doing it right. Weight loss happens in the kitchen, not the gym.
[ctfi9ti] (score 5, diepte 6) Nearly everyone on this sub learns that diet is the biggest part of losing weight. It can be difficult for some to start but it is not hard to get the hang of. Calories in < calories out = weight loss.
[ctfd73w] (score 4, diepte 2) > eating less doesn't provide adequate results

Oh yes it does, it provides the best results. I'm 80 lbs lighter because of it and it's sustainable through injury and illness. 

> it i just continue to eat less with out a good work out then my metabolism will adapt and i will stop seeing progress

Nope, if you lose weight your body needs less. This means food requirements go down as you progress. It takes a very long time for metabolical changes.

Take up running if you want to be a better runner, adjust your diet if you want to lose weight.
[ctfj8fj] (score 4, diepte 4) Everyone here is trying to help you, why are you getting defensive?  They are 100% right.  

It’s impossible to gain weight in a calorie deficit (eating less that you burn), and it’s impossible to lose weight in a calorie surplus (vice versa).  You argue that you don't have to fix your diet and want to lose weight with cardio.  Cardio does burn calories. But not many compared to what we eat. A 35min run at 6.7mph will help you burn roughly 400 calories, equivalent to a muffin.  35 minutes of cardio just to burn a muffin.  So you can exercise all you want, but you see if you're eating too much, you're not going to lose weight.  You're not a special snowflake, unless you have some rare medical condition, your body isn't burning calories faster/slower than anyone else (at a rate that would affect weight loss to a great extent).  

If you calculate and measure your calories every time you put something in your mouth, eating 500 less calories a day you could lose a pound in a week.  How is that sitting around waiting for a diet to help you lose weight?  You can still eat whatever you want.  Eat your muffin, eat your ice cream.  Just eat less of it if your goal is to lose weight.
[ctfd5tr] (score 3, diepte 2) > my metabolism will adapt and i will stop seeing progress

No. It won't. Please read the FAQ, use an app like My Fitness Pal to track every single bite you eat. Eat at a deficit and you WILL lose weight. Just make sure you're honest with yourself and you are prepared to stick it with for a year.
[ctfe7i1] (score 3, diepte 4) If you haven't lost weight from diet alone in the past, then you weren't dieting correctly. Were you counting calories? Using a food scale to make sure your portions were logged correctly? Using a sedentary activity level to determine your daily calorie goal? It is very easy to make dietary changes that don't create a calorie deficit, either by making healthy swaps that have more nutrients but are equally caloric, or by estimating portion sizes.
[ctfrd2h] (score 3, diepte 6) You asked the question "what good cardio workouts will help me drop the weight"

There is no such thing, just workouts that burn calories. It's like asking what hammer do you use to screw in a screw and be shocked that people tell you to use a screwdriver instead.
[ctg319p] (score 3, diepte 8) Well enjoy wasting your time, you wasted everyone else's here. You seem to know it all so you obviously you don't need anything.

Don't say people didn't try to help you, come back one day when you **actually** want to lose weight and become fit.
[ctfd37a] (score 3, diepte 0) I have flat feet and when I started running, it was really painful. My soles would hurt a LOT.. like my foot was getting torn in two.

The only solution is to start out slow, but be steady. Like any other muscle, your foot will also get stronger.

Don't wear shoes that have that weird arch support.. it will gouge into your foot every time you take a step. My personal favorites are the Reebok Realflex. I love these shoes... very bendy, decent sole and they work with my feet.
[ctfdzpg] (score 2, diepte 6) > So you are saying that if i never do anything physical but diet ill get healthy? That is not true.

YES! It is very true! I don't know why you have a hard time believing this and until you do you are up for an uphill battle with weight loss.

Let's do some math here:

3500 calories in 1lb of fat. Let's assume you burn 600 calories running an hour a day, you would have to run 6 days a week for an hour each day to lose 1lb from running.

I lost 2lbs/week from not eating 1000 calories of excess every single day. 

Tell me what method is faster? Which method is sustainable? 

What if you did both? Well now you have to start eating more to make up for the running and you are still looking at 2lbs/week.

But what about being healthy? After the weight is gone you will much healthier, your blood pressure will be lower, you'll have more energy and stronger just from the power to weight ratio.
[ctfet9h] (score 2, diepte 6) Get to a healthy weight, absolutely. Exercise is fantastic for cardiovascular health and thus for overall healthy, but you weren't saying that diet was inadequate for improving your overall health, you said it was not giving you the weight loss that you desired. 

Your metabolism does *not* adapt when you eat less. Have you read the [FAQ](http://www.reddit.com/r/loseit/wiki/faq)?
[ctfreu1] (score 2, diepte 8) Most foot pain is caused by weight and theres not much you can do except lose it. You can try and fix posture though. Flex your butt and hamstrings together while standing and see if you feel your hips and thighs rotate outwards, which should move your weight to the balls of yourfeet. Thats what has helped me most, trying to maintain glute and hamstring tightness. Also, scrunch up paper or pul on a towel with your toes, flaring them, then scrunching them up, and repeating. Do calf raises on the edge of a step and dont let your heel go.below the step. 

As for cardio maybe you should wait a bit if it hurts your feet. Swim, bike, or walk. Better? But listen, diet and exercise ae two sides of the same coin. The weight comes off and on because of the food you eat, it takes a lot of exercise to even compare. Cardio amd weight lifting are fo fitness, not weight loss.
[ctfd6r7] (score 2, diepte 4) Even if you run for 3 miles... thats just about 300 - 400 cals that you'd have burnt up. Its easy to eat more than that just as a snack. 

If you want to lose weight, then diet is everything.
[ctfd74i] (score 2, diepte 5) [^(**Mouseover** to view the metric conversion for this comment)](#3 miles = 4.8 km
 "3 miles = 4.8 km
Post feedback in /r/ToMetric")
[ctfdubt] (score 2, diepte 6) Walking
[ctfno41] (score 2, diepte 8) [Walking provides all the benefits of running](http://www.npr.org/sections/health-shots/2015/06/23/416482690/take-a-hike-to-do-your-heart-and-spirit-good), without the risks of injury that come with high-impact exercise. Those risks are especially pronounced for someone who is seriously overweight, as when you run, you hit the ground with twice your body weight.

You keep complaining that people aren't giving you good advice, but you also keep dismissing the advice as if you know better, which you obviously do not. It's been said several times, but I'll say it again. Check out the FAQ, and do some reading on your own, because you are suffering from a number of misconceptions.
[ctg3ufv] (score 2, diepte 10) No need to be a dick and start name calling.

You really think I'm lazy? In one year I dropped over 1/3 of my body weight, competed in 2 open water distance swim races and did an olympic triathlon in under 2:30 and will be competing in 2 more this year. I dropped the weight the first 6 months THEN I started training, then again what do I know about fitness and weight loss.

There are methods to this madness, there are reasons why you challenge weight loss and fitness as two distinct goals and when you are ready to throw out all of your preconceived notions on how this all works I would gladly go over how you can go from overweight to athletic in the fastest way possible.

I really hope you pull it off because that would be amazing.
[ctg6b7k] (score 2, diepte 12) So I'm a lazy liar now? WTF

Fine: [results](https://www.sportstats.ca/display-results.xhtml?raceid=26199&bib=234)

[Bike Portion](http://i.imgur.com/IMZSVHU.jpg),  [Finish](http://i.imgur.com/r5qUFru.jpg)

And me around my [heaviest](http://i.imgur.com/cHaGzH7.jpg)

Again prove me wrong some day, use this as motivation to come back and say "hey I did it, you were wrong!" because I would be cool with the idea that you did it. Aim to beat my 10k time in that triathlon alone (47min), and if you can't run then bike, beat me at my 38k ride (1:08) or even my 1.5k swim (27min). I did this in 10 months, I challenge you to do it in under a year. Bonus points if you can beat all three times, extra bonus points if you can beat all three back to back.
[ctgf36g] (score 2, diepte 14) Look you came in here saying its painful for you to run to lose weight. So everyone is telling you to concentrate on losing weight *first* so your feet and knees can handle running. But you refuse to take any advice and just shit on everyone trying to help you.  Shit I think its more important for you to drop the attitude than your weight.

Btw /u/garthomite your progress is fucking amazing and inspiring!
[cth3c9o] (score 2, diepte 16) They have given you an answer, you just wont accept it. Lose weight first, and then when your body can handle it, start exercising.
[ctfcz45] (score 2, diepte 0) swimming is the best all over exercise you can do.. swimming uses way more muscles than running and is no impact and a big calorie burner.... now on to the second part... you do not need to exercise to lose weight. weight lost is 80% diet. I was sick and had to have surgery at the first of the year and have not been able to exercise yet... I have lost 57 pounds I am a 50 year old woman with a crappy metabolism... so there is that... it is not easy to cut back. but remember to feed your stomach not your head ... that head hunger will kill you...:)
[ctfdkg3] (score 2, diepte 4) cheese does not need to be refrigerated. and neither do the shakes.. I drink mine right off the shelf... eggs are fine for the day too... you know if you really want you can pack a small cooler with blue ice... but I keep string cheese and jerky in my purse all the time..
[ctfr7s6] (score 1, diepte 8) Sigh, one day you'll figure this out.

Lifting something off the ground comes from the legs. If you weigh 50lbs less that is 50lbs your legs do not have to lift anymore. Also when you are lighter your stamina will increase as your heart has to work less to provide for your body.

I'm not debating this trying to prove that I'm right, I genuinely want you to hit your goals like everyone else here but instead you think you know everything.
[ctg0bjk] (score 1, diepte 10) [^(**Mouseover** to view the metric conversion for this comment)](#200 lbs = 90.7 kg
 "200 lbs = 90.7 kg
Post feedback in /r/ToMetric")
[ctz0hj1] (score 1, diepte 10) I think you're a literal idiot.
[ctfpefa] (score 1, diepte 9) Walking is definitely good for weight loss. I have managed to lose around 22kg so far just from walking everyday for an hour in conjunction with a proper diet and calorie counting. If you feel that walking is not strenuous enough then go walking in a hilly neighbourhood or park which is what I do. 

But as everyone else is saying diet and calorie counting is the most important aspect of weight loss. You cant outrun your fork.
[ctgcrol] (score 1, diepte 10) For weight loss, pretty much yes. For cardiovascular health, if you like to run, do it.

However, you said you couldn't run, but wanted to lose weight so maybe you could. The board responded by telling you that the primary way to lose weight (and experience less pain) is to eat less and walk in the meantime.
[ctfdg1z] (score 1, diepte 2) high protein is your best bet to stave off hunger. I like string cheese, boiled eggs, and jerky are my go to snack. also look on amazon I order some high protein chips from there that are good... there are also ready made protein drinks that you can take...
[ctfdu1x] (score 1, diepte 2) No idea... perhaps visit a store and check it out.
[ctfm2vg] (score -1, diepte 7) Power to weight ratio does not make me stronger, it makes me the same strength with a skewed calculation. Say i can lift 150lbs now, if i lose weight with out going to do any work out In two months ill be able to lift 155lbs because my muscles would have weakened due to lack of use.
[ctg0bbk] (score -2, diepte 9) yes but lets say that my max lifting weight is 100 pounds when when i weigh 300 pounds. Your logic states that if i do nothing to build or sustain my muscles i will automatically be able to lift 200 lbs when i weigh 200 lbs.
[ctfdhqy] (score -2, diepte 3) Yes but you have to understand that I am in a hot truck so cheese and eggs and shakes are gonna do more harm than good, but those chips might be a good idea.
[ctg0dn3] (score -3, diepte 9) According to well everyone on this subreddit, running is useless to do because you only lose 100 calories per mile there for walking is not a good work out because is "provides all the benefits of running" there for it is just as useless as this subreddit says running is.
[ctfdil2] (score -4, diepte 5) on so my question about good cardio work outs is just gonna be ignored?
[ctfdbbd] (score -4, diepte 3) Not everyone is the same when it comes to weight lose but the biggest issue is that I can't just sit around waiting for a diet to help me lose weight I need to get in to shape for a job i want in the near future.
[ctg06mp] (score -4, diepte 7) Oh my god, breaking news " There is no such thing as a work out that helps lose weight, everyone is just wasting their time" Why haven't you told the world about your findings? you will be a hero among men.
[ctfd9fn] (score -4, diepte 1) I do swim i love it it is so easy and relaxing compared to anything else, as for diet, i do have a good diet set up, but my problem is I work for fedex, very physically demanding, but not enough for a complete work out, so I need to take in enough calories for the day which I am still working on because it is a now job, but my main problem is that if I don't eat enough and I get hungry while I am running around and moving packages I get very nauseous so what do you recommend for that? I bring a back pack with me in my truck with water so what kind of snack would you recommend for situation where I have to snack on the go.
[ctfdkmm] (score -4, diepte 1) Do you know if those come in wide? I were a very wide shoe (4-5E)so finding shoes is hard, but i do like those squishy soles.
[ctfm0bm] (score -5, diepte 7) I am aware, but i didn't ask about diets, I asked about cardio work outs and how to alleviate foot pain for flat feet, if I wanted to ask about diets I would have but I know about diets.

I didn't come her to get told that dieting is the only important part I'm just irritated that most people here ignored my question treated me like i am an idiot who has never heard of a diet.
[ctfm332] (score -5, diepte 7) thats not a good work out
[ctflyws] (score -5, diepte 5) Im defensive because people don't know how to answer questions

What are some good cardio workouts? "DIET READ THE FAQ DIET WORK OUTS DON HEL YOU HAVE TO DIET"

Im not an idiot i know how to diet I didn't ask about diets, I asked about cardio work outs the people here are no different that people on other subreddits who try to treat me like an idiot because I asked about simple work outs.
[ctfdg9w] (score -7, diepte 5) So you are saying that if i never do anything physical but diet ill get healthy? That is not true. Now if you want to answer my question i will ask again: what are some good cardio workouts
[ctfd2fn] (score -8, diepte 3) yes but diet is not a problem, i have a good diet of cutting back my junk food calories and carbs, but when I, am saying is dieting is not enough, not even close.
[ctfcqt8] (score -12, diepte 1) eating less doesn't provide adequate results, it only does so much but it i just continue to eat less with out a good work out then my metabolism will adapt and i will stop seeing progress
[ctfdefp] (score -13, diepte 3) ok because people keep saying diet is the most important thing and metabolism won't change I know my body better than you i have dealt with it for years and I know that my weight doesn't respond to a diet with no exercise now if you want to answer my question I will ask it again: what are some good cardio workouts

=== THREAD 70hbn5 ===
SUBREDDIT: r/weddingplanning
DATUM: 2017-09-16  SCORE: 22  REACTIES: 47
TITEL: Already married brides: tell me your feet situation from the wedding
POST (source_id=post):
Did you start off with big heels or wedges? Did you change into flats? Did you go barefoot and it go okay? Did you get fitted with your heels and was it fine when you took them off? I just want to see come comments about the whole shoe aspect of a bride's day.  I bought wedges and flats - I'm not the most graceful in wedges or heels but I need the height. I also get a couple drinks in me and want to fling off my earrings and shoes ALL THE TIME.  So give me some intel!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dn34tha] (score 17, diepte 0) I wore 2" heels for the ceremony and switched into glitter keds for the reception...and actually the keds were super uncomfortable!!!  There's something bulging/scratchy on the arch of the foot. I was hoping I would want to wear them around sometimes after the wedding but nope. Painful.
[dn33qcz] (score 14, diepte 0) I wore flats the whole night! I got sparkly ones from Aldo. I just wanted something that wouldn't slip off my feet, that wouldn't be uncomfortable. I was open to heels if I found the right ones but I felt the most secure in these. The flats were also good because our venue had a beautiful grassy outdoor area with gardens, etc and I didn't have to worry about heels sinking into the ground.
[dn3i52j] (score 14, diepte 3 OP) Queen!!
[dn357ag] (score 10, diepte 0) I wore strappy heels for photos and the ceremony (total of 3.5 hours) and flats at the reception. I did not break my heels in beforehand, and I don't wear heels a lot, so it wasn't fun. I forgot my solemates for pics and we had to take some photos in grass which resulted in me standing on the balls of my feet so I wouldn't sink, which made it worse. I always feel fancier in heels so I don't regret it, but wedges would have been a better choice for me. Also, my dress was too long at the reception, but it was a flowy sheath so I could just hold it.
[dn35ckq] (score 10, diepte 0) 2.5 inch heeled ankle boots the whole day! Super comfortable and no one could tell under the dress anyway.
[dn3dzh5] (score 8, diepte 2) 6 inch.
[dn3rp4g] (score 7, diepte 4) good bot
[dn365mq] (score 6, diepte 0) My husband gifted me a pair of sparkly flats that I had been eyeing way before the wedding. I wore those. And because I hadn't really broken them in prior to the day, they started to pinch by the time the reception came around. Once the dancing started, I was barefoot until it was time to head back to the hotel.
[dn39rn5] (score 6, diepte 0) I wore my heels all night.
[dn3rqnb] (score 6, diepte 5) Yay ٩(&#94;ᴗ&#94;)۶
[dn3gsmv] (score 6, diepte 3) Damn girl. You deserve an award for that! I wish I had that kind of leg strength! 😂
[dn39v7h] (score 6, diepte 0) I wore flats the whole time because I'd fall over in wedges or heels (and be super uncomfortable). Why do you need the height?
[dn37pty] (score 5, diepte 2) It was a [lightweight skirt](https://www.lulus.com/products/forever-and-always-white-lace-maxi-dress/419472.html) so I just kinda gathered it up with one hand when I walked across the room. I had it hemmed to my heel height so it was about 2-2.5 in too long in flats but I don't remember it being a big deal on the night of. It might be tougher for someone with like a ballroom style of course so I think it depends on the dress!   
One caveat is that I didn't do any dancing/partying in the wedding dress- we went home to change before our after party because my shapewear was killing me, lol
[dn36it5] (score 5, diepte 0) I wore 2" block heels and they were comfy all day! We didn't have dancing at my wedding but I think they would have been comfy for dancing too. 

[Link to the shoes. ](https://www.amazon.com/dp/B06WLMBP6V/ref=cm_sw_r_cp_tai_gYuVzb5F19YAB)
[dn3bmay] (score 5, diepte 0) I wore 3.5 inch wedges for the pictures and ceremony that were uncomfortable but dressy and in one of my wedding colors.

For the reception I changed in to my go-to, comfy, 3 inch wedges that didn't mess with my hem.
[dn3948d] (score 4, diepte 2) I'm planning to post a recap soon, once we've sorted through photos! There are some with my boots showing, though mostly when I'm lifting my dress to walk.
[dn3k4ik] (score 3, diepte 1) Were these the Kate Spade keds? I've been eyballing these.
[dn390yb] (score 3, diepte 1) That sounds funky and cute...
[dn3i6n7] (score 3, diepte 2) Eh, while that may be, I think you should wear what you're comfortable in.
[dn3jv90] (score 3, diepte 0) I did my ceremony in heels then transitioned to wedges in the same height. You don't really want to switch from heels or wedges to flats because then you'll be tripping over your hemline. My advice... pick the heels or wedges you like for height and just practice walking in them. I wore my wedding shoes around the apartment for a good month before the wedding. Just while I was doing dishes or laundry so I got the feel for being in them for long periods of time.
[dn3k7mo] (score 2, diepte 2) Yeah, they are super cute but mine hurt like hell. I haven't seen any other reviews that mentioned this problem, though, so maybe I got a wonky pair or I have wonky feet.
[dn35efy] (score 2, diepte 1) How did it work with heels then flats? Were you tripping on your dress the whole night?
[dn3dzje] (score 2, diepte 3) 6 inches ≈ 15 cm

^metric ^units ^bot ^| ^[feedback](https://np.reddit.com/message/compose?to=cannawen&subject=metric%20units%20bot&message=I%20think%20your%20bot%20is...%20%5BPlease%20include%20a%20link%20if%20you%20are%20reporting%20a%20bug%20about%20a%20specific%20comment!%5D) ^| ^[source](https://github.com/cannawen/metric_units_reddit_bot) ^| ^[block](https://np.reddit.com/message/compose?to=metric_units&subject=stop&message=If%20you%20would%20like%20to%20stop%20seeing%20this%20bot%27s%20comments%2C%20please%20send%20this%20private%20message%20with%20the%20subject%20%27stop%27.%20If%20you%20are%20a%20moderator%2C%20please%20go%20to%20https%3A%2F%2Fwww.reddit.com%2Fr%2Fweddingplanning%2Fabout%2Fbanned%2F) ^| ^v0.8.3
[dn3wsyf] (score 2, diepte 3) OMG I bow down to you.
[dn3bloo] (score 2, diepte 1 OP) I'm actually not short but my mom thinks it "elongates the dress"
[dn3ni80] (score 2, diepte 0) I wore 4" wedges, which would have been totally fine. But, our photographer kept dragging us around for pictures and the tiny pebbles in the walkways kept getting stuck under the ball of my feet. By cocktail hour my feet felt like they were on fire! I kept them on because my dress was too long otherwise and taking them off didn't make a difference in how my feet felt. So two things to take away:
1) Stop to fix your shoes/dress/whatever if you are uncomfortable. Don't be so worried about staying "on schedule" as me.
2) Practice a lot! My husband wanted to do a fully choreographed dance so I spent hours in those shoes leading up to our wedding (probably 3 hours at a time, 1-2x per week). Other than the balls of my feet hurting (they hurt even with the shoes off!), they were perfectly comfortable.
[dn4d3hi] (score 1, diepte 2) I just bought the leopard ones for my reception! So excited About them!
[dn4d3kl] (score 1, diepte 2) I just bought the leopard ones for my reception! So excited About them!
[dn36x84] (score 1, diepte 1 OP) Seems like the perfect compromise! Heels for pics, keds for comfort!
[dn35x8l] (score 1, diepte 0) I wore 5" heels for most of the night, but we had a ~faux exit~ because it was a Sunday and a lot of our guests had to leave at 8/8:30. After that I changed into my "exit" dress and Chacos. I loved my heels, but I'm not wearing them of I don't have to.
[dn35zgo] (score 1, diepte 0) i wore heels for the ceremony and some photos, but i was barefoot for most of the reception [outdoors on lush comfy grass].
[dn36yqy] (score 1, diepte 0) I bought cute heels to wear but I couldn't even stand in them, they hurt so bad. So I switched to a pair of wedges that I already had for the ceremony and first dance. After that, I was barefoot the rest of the night except during the garter toss. I put the cute shoes on (since I just had to sit anyway).
[dn3bkv8] (score 1, diepte 1 OP) What was the height?
[dn3bmdr] (score 1, diepte 1) 3.5 inches ≈ 9 cm

^metric ^units ^bot ^| ^[feedback](https://np.reddit.com/message/compose?to=cannawen&subject=metric%20units%20bot&message=I%20think%20your%20bot%20is...%20%5BPlease%20include%20a%20link%20if%20you%20are%20reporting%20a%20bug%20about%20a%20specific%20comment!%5D) ^| ^[source](https://github.com/cannawen/metric_units_reddit_bot) ^| ^[block](https://np.reddit.com/message/compose?to=metric_units&subject=stop&message=If%20you%20would%20like%20to%20stop%20seeing%20this%20bot%27s%20comments%2C%20please%20send%20this%20private%20message%20with%20the%20subject%20%27stop%27.%20If%20you%20are%20a%20moderator%2C%20please%20go%20to%20https%3A%2F%2Fwww.reddit.com%2Fr%2Fweddingplanning%2Fabout%2Fbanned%2F) ^| ^v0.8.3
[dn4z6wy] (score 1, diepte 1) I'm looking for wedges since we'll be having our outdoor ceremony on grass. Any chance you can share links or photos of your wedges? Thanks!
[dn52z1q] (score 1, diepte 2) The wedges for the ceremony were on super duper discontinued discount at David's Bridal. That was one of the reasons I was okay with spending the money (all $12 of it) on uncomfortable shoes. I can't figure out how to add a photo through my phone :-/ 

These are the comfy wedges I changed in to: https://www.amazon.com/dp/B00EVDYYGS/ref=cm_sw_r_cp_api_ceUVzbQKCXNKN
[dn3c6m1] (score 1, diepte 0) Wore heels for the ceremony, I bought sparkly sandals for the reception but they kept getting caught in the tulle on my dress so I was barefoot for 90% of the day :P. I definitely didn't want heels on again and I didn't want to tear my dress either, so it was my tennis shoes or no shoes
[dn3d0n1] (score 1, diepte 0) I wore my Tom's the whole day and it was perfect
[dn3etsl] (score 1, diepte 0) I had 3 pairs of shoes. Wore the tall sparkly heels for the ceremony and pics and first dance. Changed into the lower heels for the rest of the reception. For the after reception I changed into my old navy white flip flops.
[dn3fcpf] (score 1, diepte 0) I wore fancy flats then changed into gold converse for the reception :)
[dn3q8kg] (score 1, diepte 1 OP) Great advice!
[dn3km7q] (score 1, diepte 0) Flats the whole time (didn't change dresses) - they were comfortable and I'm pretty sure no one saw them anyway. I am a short lady, and I'm ok with it.
[dn3m5u3] (score 1, diepte 0) 2" heels with gel ball-of-foot things for the first look through the beginning of the reception, then changed into flats. My heels were relatively comfortable, but I was in them from 1pm to about 5, when I took them off as we ran away from the ceremony ("quick, hide before everyone wants to talk to us!") and then back on for cocktail hour. My feet were very happy to switch to flats, 5 hours in heels, even comfortable ones, was too much for me. I get my dress hemmed for flats, so my shoes were fairly visible, but in a subtle and not obnoxious way.
[dn3umty] (score 1, diepte 0) Started with [these wedges](https://i.imgur.com/8cpYlhQ.jpg) and wore them for four hours through pictures, the ceremony, receiving line, and family pictures, then snuck away for a little moment with my husband and took the opportunity to change into cute and super comfy white sandals. I was on my feet all night except for eating/speeches, and even though my wedges were fairly comfortable, I just did not want to deal with sore feet. Happy feet, happy wife!
[dn3yg3b] (score 1, diepte 0) 3.5" heels all day, and then changed into the flipflops we provided for guests for dancing.
[dn3zma3] (score 1, diepte 0) I had a floor length dress and wore some sparkly purple vans. It was perfect.
[dn4odh5] (score 1, diepte 0) I wore Tieks the entire time.  Loved them, and I have worn them a ton of times since.
[dn8apju] (score 1, diepte 1) Second the Tieks! Expensive, but they are so comfy!
[dn642p0] (score 1, diepte 0) I had one pair of 2" heels for the ceremony (they were block heels in order to be able to walk on the grass where the ceremony was held)

I changed into 5cm/2.2" dance shoes for the reception. The dance shoes are so comfortable and we're wonderful to dance in all night. I'd highly recommend looking at dance heels in general since they're made to be walked and danced in!
[dn5mwqm] (score 0, diepte 1) 4 inches ≈ 10 cm

^metric ^units ^bot ^| ^[feedback](https://np.reddit.com/message/compose?to=cannawen&subject=metric%20units%20bot&message=I%20think%20your%20bot%20is...%20%5BPlease%20include%20a%20link%20if%20you%20are%20reporting%20a%20bug%20about%20a%20specific%20comment!%5D) ^| ^[source](https://github.com/cannawen/metric_units_reddit_bot) ^| ^[block](https://np.reddit.com/message/compose?to=metric_units&subject=stop&message=If%20you%20would%20like%20to%20stop%20seeing%20this%20bot%27s%20comments%2C%20please%20send%20this%20private%20message%20with%20the%20subject%20%27stop%27.%20If%20you%20are%20a%20moderator%2C%20please%20go%20to%20https%3A%2F%2Fwww.reddit.com%2Fr%2Fweddingplanning%2Fabout%2Fbanned%2F) ^| ^v0.8.3

=== THREAD x3d3d5 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2022-09-01  SCORE: 68  REACTIES: 47
TITEL: Does anyone else have really bad ankle and foot pain?
POST (source_id=post):
I have been having very extreme aching and burning pain in my feet and ankles and I was wondering if this is common, or if it may be something i should bring up with my doctor. I have pain all over my body but its wayy worse in my feet and ankles, keeping me up at night with how bad it is. Is this a common symptom of fibromyalgia?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[imow0yb] (score 11, diepte 0) Yes. For me it's pressure related. I have to try and crack my ankles to relieve some of the pain. Sometimes it's due to overexertion of certain muscles. 

I have recently started to go to the chiropractor and it has made a world of difference.
[imppbv6] (score 9, diepte 1) Shoes are the w o r s t
[imoyxnr] (score 8, diepte 0) Yes, it was worst in my feet and ankles. I did physical therapy, and the PT recognized that the way I walked was being affected by my tight calves and lack of ankle flexion. Not saying that’s your issue, but there is hope if you go down that route. It really helped me!
[impt241] (score 8, diepte 2) Omg yes!!! No one in my life understands my aversion to shoes lol
[impc28i] (score 6, diepte 1) I have similar problems, tight calves, weak ankles plus some plantar fasciitis and a Morton's neuroma. Good shoes help a lot and doing daily calf stretches and ankle strengthening. The Morton's neuroma is fine as long as I don't wear heels or pointy shoes.
[imp3d0g] (score 6, diepte 0) My ankles are the most intense area on my legs. It feels like I have crackling ankle bracelets on, sometimes that sensation goes up my legs. I would ask to have an evaluation for neuropathy, they can make sure the sensation in your feet isn’t something else, and make sure you are getting proper circulation etc.
[imph9gz] (score 6, diepte 0) Burning: every night my feet get hot as hades. No reason why, they just…get hot.

Pain: I noticed my first year of Fibro that the first few steps when getting up and walking around is ALWAYS painful, for absolutely no reason. It’s one of my most consistent pains. I should probably go to a podiatrist but I’m too lazy.
[impoayl] (score 5, diepte 0) My feet are definitely the worst part of my body. They hurt more than any where else. I have hyper sensitivity so can only wear shoes for a short period of time…flip flops are much better. I also can’t have the duvet touching my feet. And on really bad days I have to dangle them off the bed cos I can’t even rest them on the mattress. I also get bad pins and needles in my feet and burning pain in them. There are days I would happily have them amputated they are that bad.
[imougsv] (score 4, diepte 0) I have a burning pain in my big toe side of my foot. I thought Id hurt it moving house, although I dont actually remember doing that. Then I thought it could be gout, but Ive ruled that out. ATM I can wiggle my toe up and down with no pain, but I know if I catch it wrong it'll hurt like heck. Maybe it is because of fibro.. but I cant actually say for sure.
[imoofb7] (score 3, diepte 0) Yep that's me. Don't know if it's fibromyalgia related though. But I did talk to my Dr about it before my fibromyalgia diagnosis. Did x-rays said he didn't see anything that would cause pain in my knees and ankles.
[imp79og] (score 3, diepte 1) I also had calf and ankle problems. Weakness and tight. Eventually figured out some of the problem was as high as my hips. PT helped a lot but biking has been a huge help.
[imp8gvg] (score 3, diepte 0) See a board certified podiatrist to rule put a mechanical problem that could be fixed/helped with orthotics.
[imq31ar] (score 3, diepte 3) You are soooo understood! I feel you on an emotional (and physical) level.

I have slipper socks for my office when I don’t want to wear shoes but have to… move, lol. Along with a rolling foot massager. My faculty look at me like I’ve lost my damn mind! Hah!!
[imq7nln] (score 3, diepte 4) I totally get this. I run my own business and spend a lot of time in a warehouse. When I’m in the office I have flip flops on. When I have stuff to do in the warehouse I put trainers on. And they come off and the first opportunity 😅
[imprt2v] (score 3, diepte 0) I’ve not been officially diagnosed with fibromyalgia yet but it’s suspected, that said, I’ve had a burning sensation in my feet for years, mostly at night. About 6-9 months ago, my feet started to get pins and needles and all sorts of weird little pains pretty much 24/7. I’ve been to a neurologist and rheumatologist and they have no answers and seem to not be concerned. I do not have diabetes btw (everyone automatically assumes diabetic neuropathy).
[impyft6] (score 3, diepte 0) My fibromyalgia started in my feet. I’ve also had a round of gout and what I called angry foot for about a year. A visit to the podiatrist reveled my angry foot was due to how I was walking and inserts made a HUGE difference. I would recommend a visit to a podiatrist as you don’t need a referral to see one and they can rule out if there anything that might be exacerbating your oain
[imq49ci] (score 3, diepte 0) Yeppers, I went to a podiatrist when it was at its worse. Turns out my ankles are hypermobile and were not supporting my weight well and I was very close to tearing some connective tissue.  Orthotics and physio helped lots. Also, I went to a chiropractor recently that uses a split scale to see if your body posture is putting more weight on one side or the other. My posture was causing me to put 11lbs more weight on my left side. Pretty happy to address that issue because my left knee and ankle are always the bad ones.
[imopn9w] (score 2, diepte 2) Yea that was a rheumatologist. But not the one that diagnosed me. I ended up getting diagnosed by a Dr at the VA.  The civilian Dr I think was reluctant to go with fibromyalgia probably since I'm a male. But it's quite common among veterans.
[imor6sj] (score 2, diepte 0) I get that sometimes where it feels like I have to overextend the joint to make it hurt less but then it hurts more when I relax it. It sucks and I haven’t found a solution
[imp1oqo] (score 2, diepte 0) Yeah my feet and ankles are the worst. One of my ankles actually swells, and I’m convinced it’s a different issue to fibro but my GP doesn’t want to investigate it. It’s different pain. I’ve seen a physio who suggested steroid injections but haven’t heard back about that at all
[impbs44] (score 2, diepte 0) I have issues with my heels. One heel is because of a bone spur and the other I'm thinking could be from fibro. I can't walk barefoot anymore. I have to wear house shoes when I'm home.
[impmee4] (score 2, diepte 0) Yes, I have plantar fasicitis, it's fibro related. I've tried so many different things, but the only thing that really made a difference was a pair of Skechers
[impqfzx] (score 2, diepte 0) I assumed it was just Fibro, so I’ve been trying to deal with it, in more & more pain when I walk… 

Apparently it’s plantar fasciitis. Doc gave me stretches to do, a script for an anti-inflammatory, and walked me through how to make it feel better while waiting for the stretches to start working.
[imq2gww] (score 2, diepte 0) Yes but I also have plantar fasciitis so I never know which is which hurting me anymore. I am on fire every morning from it all lol
[imqvvcu] (score 2, diepte 1) SAME oh my word
[imrpiqj] (score 2, diepte 2) It’s just the best xD
[imq3qxf] (score 2, diepte 0) My leg stop working but basically all my muscles contracted. My foot almost became a clubbed foot. I had this insane pain going across the top of my ankle, where you tie your laces. I massaged it everyday and it seems to be getting better. I had X-rays and showed nothing.
[imq8vim] (score 2, diepte 0) So, from what I can tell, it seems a lot of us with fibro hold a lot of tension in our legs and that creates trigger points. I think this is why a lot of us have similar stories growing up about having pain in our legs that our parents wrote off as growing pains but it was too painful to just be that. A lot of referred pain from trigger points in the calf muscles can cause ankle and foot pain. If you can release the trigger points in your legs, your ankle and foot pain will probably go with it.
[imrzh9w] (score 2, diepte 0) Yes. Mine has been ongoing for a little over 4 years now. I can only stand for up to about 15 minutes in one spot before I have to sit down. The pain starts in the feet and moves up through the legs and up my back if I continue to stand, and eventually I am likely to collapse.

I'm a 30 year old female.

I have been to the podiatrist a couple of years ago, and he claimed that it was plantar fasciitis and that it should "only last up to a year," however I have spent countless amounts of money and time to counteract this and yet here we are...

I change shoes multiple times per day and it ain't for fashion. I love to rub the bottom of my feet on hard corners (like a cement curb) as an intense massage. I find that it feels good. *If you like the feeling of being barefoot and feeling rocks under your feet (etc) I highly recommend the Vibram Five Fingers shoes.* Since I LIKE the intensity of the hard cement curb rubbing on my feet, I love my barefoot shoes, plus I feel like it gives my feet and toes a much wider range of motion when I am actually able to get out for a walk. They're amphibious, too, so they're perfect for wearing them into the water at the beach for a nice cold foot soak. I hope this is able to help someone.
[imsknfc] (score 2, diepte 0) Yessss
[imop90r] (score 1, diepte 1 OP) Hmm, interesting. I’m going to my rheumatologist on the 13th, so i’ll ask about it. If i get any answers I’ll update
[imov00k] (score 1, diepte 1 OP) Ive noticed for me my ankles feel better when i wear a brace, so im not really sure what thats about.
[imwjijd] (score 1, diepte 1) My PT said I had the same thing. I have a tight calve, a tight hip and weak ankles🙃 how fun right
[ks9l7ch] (score 1, diepte 2) Did it get better?
[le9ce8o] (score 1, diepte 2) Did you do anything that helps?
[imrr861] (score 1, diepte 1) This is exactly how my feet feel. The only time in the last 2 years where I didn't feel that pain was when I took low dose psilocybin. Pain in my feet disappeared for 6 hours and it was magical.
[imu5dvu] (score 1, diepte 2) Interesting! I like microdosing for my adhd (it’s seriously the perfect med for it) and didn’t even notice pain. Hmmm.
[imq2sx2] (score 1, diepte 2) I just bought a pair of Brooks glycerine and the passing is excellent. I have the worst pain in my feet and lower legs so this matters to me.
[imry7xe] (score 1, diepte 4) They're rubbing shoes
[le9ekh9] (score 1, diepte 1) How did you fix evening out your weight to both feet?
[lfwuzg4] (score 1, diepte 2) I met with the chiropractor weekly and she did adjustments on my body until I started to have a consistent weight balance. She didn't give me exercises to work on, so I think I just needed better overall alignment.
[imqc0w1] (score 1, diepte 0) First time I see someone testifying about that and YES I do too. I can barely walk due to this. It burns under my feet and mostly the right one, sometimes it also burns inside and some other times I feel like o have something broken in my feet (this lasted for years…)

I also can flex my ankle
[imqsazt] (score 1, diepte 0) Yes.  My ankles regularly feel like someone is drilling into them from the front.  It sucks.
[imqxbmy] (score 1, diepte 0) On my feet, yes. Most of the time, when they're hurting, it feels like muscles are being ripped apart.
[imqxqpo] (score 1, diepte 0) Not my ankles but the bottoms of my feet feel like pins and needles. An OT showed me this stretch that ALWAYS takes the pain away. It’s a calve stretch, put your toes up against the wall and lean against it to feel the stretch in your calve. Hold it for at least 30 seconds. Apparently there is some ligament there idk, but it works!
[imqy9xx] (score 1, diepte 0) My fibromyalgia is permanently in my ankles :(
[imr7xpt] (score 1, diepte 0) Don’t know how common it is but my ankles always hurt. Weather changes make them ache, flying and car travel makes them swell and I always have cramps in my calf muscles. It sucks!
[imr9yoc] (score 1, diepte 0) Mine is mostly in my calves. One thing I found that helped? Lidocaine ointment. I had some leftover from my last knee replacement, and whenever my fibro acts up, I put a thin layer of Lidocaine on. It stops the burning long enough to get back to sleep. I'm glad I never threw it away just because my knee finally felt better.
[imt3tdr] (score 1, diepte 0) I would bring it up to your doctor.
[imtdlfb] (score 1, diepte 0) I do to, the best things for me are compression socks and doing very light  cardio on the spin bike.
[lk8rkw4] (score 1, diepte 0) Just off the back of this question, does anyone have chronic ankle weakness and frequent ankle sprains alongside their fibro?
[imq7o96] (score 0, diepte 3) What are those?

