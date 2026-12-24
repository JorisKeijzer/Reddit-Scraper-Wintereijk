# Label-batch batch_0353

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
Schrijf het resultaat naar `batch_0353.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1kgd0u1, llsuu8, y8fyg8, y2dek9, 1s0emi8, oalhay).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1kgd0u1 ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-05-06  SCORE: 17  REACTIES: 35
TITEL: Foot pain
POST (source_id=post):
How long did it take everyone to get used to standing for 10 hours? I'm usually fine until the last 3 hours of shift then it's just unbearable. I bought new soles but I know those take a few weeks to actually break in. 
Any shoe recs? (I have reebok)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mqxy5r6] (score 9, diepte 0) Hey fam, I'm diagnosed with plantar fasciitis. The tldr is I have bad heel/ankle pain. Normal composite toe shoes have my feet hurting within an hour, much less 10 hours. There's a brand called orthofeet and is available on zappos. I have one of their boots and it is phenomenal and I would not be able to finish a week of shifts without immense pain with normal composite toe shoes. I can highly recommend their brand. Haven't tried a regular shoe since I need ankle support but it's been a good experience with their shoes so far. GL.
[mqxs0yy] (score 7, diepte 0) Airwalk Mongo comp toe are extremely comfortable. I’ve been wearing them for the past 6 months and it’s like walking on a pillow.

https://preview.redd.it/q31ig4o3q7ze1.jpeg?width=1170&format=pjpg&auto=webp&s=16759d2fb17d68c6937365bc8107243f35e2a93d
[mqxxxfy] (score 7, diepte 0) I got safety shoes a half size bigger than my usual and some basic dr scholls heel cushion insoles. other than that it just takes time to adapt. i remember my feet KILLING me to the point of tears for weeks and then suddenly one day it just wasn’t as bad. :/ soak and massage your feet after work for some relief.
[mqxw3ho] (score 3, diepte 0) did u get those green outline insoles .. they helped a ton
[mqyh0xd] (score 3, diepte 0) Have you thought about good insoles? that's been more helpful for me than shoes or most anything i have tried for my pain. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and knee pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[mqy1ucf] (score 2, diepte 1 OP) I did. Just recently though.
[mqzvqz8] (score 2, diepte 1) Same but instead I get steroid injections. I'm also at the point where I may need shots for my wrist too. I can't believe this place has ruined by body in such a short time. (2years)  It's like I aged 5+ years.
[mqy7qao] (score 2, diepte 0) Depends on your foot type but I like the Volcom Evolve and the Volcom Vitals. I recommend asking people who do the same job as you about their shoes. Some are better for different jobs. I do pick and ANR and have to walk a lot so I like shoes that are flexible. I’ve noticed if they have a little bit of a platform like the Volcom shoes, they’re easier to stand in one spot when I do pack. The platform creates a separation from the floor and is like a cushion mat in itself. 

I figured out what worked for me because I started asking everybody around me about their shoes and paying attention to how people walked around. If they were limping and walking slow leaving the building - I definitely didn’t want those shoes lol
[mqy9e0r] (score 2, diepte 0) It's gonna partially depend on what surface you're standing on and how stationary you are.  But I will say the Skechers and the Pumas have not let me down on that pavement. Skechers moreso.
[mqyjuwy] (score 2, diepte 0) get a lacrosse ball.  once you get home from your shift, put it in the floor, stand on it, work it around, massaging the arch/instep of your foot.  do that for like 60 seconds, each foot.  it helps.
[mqym7e5] (score 2, diepte 0) Get your feet measured with a brannock device and get an insole based on your arch type
[mr079gl] (score 2, diepte 1 OP) No. I'm pretty average weight, healthy. I might try a different brand of shoes honestly.
[mr181rh] (score 2, diepte 1) You suck!
[mqxpvr7] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[mr2jjxc] (score 1, diepte 3) Probably because everyone's body is different. I have a foot condition probably since I went to work out of high school. At my peak I worked 3 jobs, 20 hours a day, 7 days a week, for 2 months, at 20 years old. Since then I've mostly held restaurant management positions, which require you to be on your feet for 8-16 hours. 14 years of this lead to the tendon in my foot becoming enflamed and it's going to take some work with my podiatrist to get it to revert to normal. I have to do specialized stretches every morning and every break. I have to soak my feet for a minimum of 20 mins with Epsom salt after work. I have to wear shoes 100% of the time unless I'm lying down. I can't go for a run because it aggravates my condition. I didn't even mention (due to relevancy) that I also have a bad back from doing dead lifts and bad wrists. So even if I wanted to work (per your suggestion) I would have to be extremely careful not to hurt any of my multiple injuries. So no, working out isn't always the answer and you're using your own subjective and anecdotal experience to suggest what's good for others. If this person is getting steroid shots, they've probably already been to a doctor and I think their doctor probably knows what's better for this individual than you. Just saying.
[mr5bmbh] (score 1, diepte 5) My point is eating right and working out doesn't fix everything. I stated I worked 3 jobs 14 years ago. I didn't work out at the time as I spent up to 20 hours a day working an average of 90-110 hours a week. Why? Because I like money. 5k a month. That pays the avg rent for a year with 2 months of work. More because rent was cheaper 12 years ago. Easy way to start your savings account with a good amount (what I did) or even start investing. When I was in college 2016-2019 I did work out because I had time and threw my back out even though I was using a belt and wrist straps.  
  
The intent of explaining how I ended up with my foot condition is to make you understand. I'm 32 years old and have been working for 14 years. Being on your feet that long for extended periods of time will damage your feet and ankles. I was also using it as an analogy for other people who may have a similar story. That doesn't even cover other types of diseases and conditions people can be born with that affect how well they can do physical activity. Scoliosis comes to mind. Show me a story of a person born with scoliosis who worked out and ate right enough to fix their condition.  
  
Btw even though I don't work out now, I still track macros and calorie intake. I make sure I eat 3 meals a day, drink a gallon of water a day, and eat healthy snacks in between meals to help increase metabolism, I don't drink soda or sugary drinks, I don't eat sweets or desserts, I make sure I eat fruits and vegetables and not too much bread, it didn't stop my plantar fascia from becoming inflamed. You are making baseless assumptions about other people because you have some preconceived notion that people who have developed conditions over time would've been prevented had they eaten right and worked out.
[mqyqlg4] (score 1, diepte 0) theres not getting used to it you get the same foot damage from day 1 all the way until your last day or it just gets worse
[mqywae8] (score 1, diepte 0) Danner have been the best for my wide feet and I went up a full size. I walk the floor all shift and my feet don’t hate me. Hope this helps.
[mqyxewm] (score 1, diepte 0) Go get custom insoles. If you have a doctor you can sometimes get them to send you then it would be covered by insurance.
[mqzebdq] (score 1, diepte 1) And weed
[mr2vs7c] (score 1, diepte 2) probably got downvotes from people who drown themselves in alcohol every night..
[mqzecea] (score 1, diepte 0) Start wearing boots
[mr0b9y2] (score 1, diepte 0) Toe wedges helped the top of my feet stop hurting so much
[mr0prdy] (score 1, diepte 1) Yes i get pain in the top of the foot. Do you mean the little rubber toe separator things?
[mr0panz] (score 1, diepte 0) u need better insoles.. stop buying the 5 dollar insoles from walmart those are crap
[mr0qcnz] (score 1, diepte 0) Honestly never lol. But I have foot and back issues so I'm always in pain. I've tried like 20 different shoes from Zappos. My last pair are the only ones that have actually been really comfortable for me. They're the Reebok floatzig
[n1m49kl] (score 1, diepte 1) What size did you get those? I tried them and my toes was super cramped and rubbing against the composite toe.
[n1mtb97] (score 1, diepte 2) I always order wide and if they don't have wide I do a half size up.
[mr0v3rp] (score 1, diepte 0) That's everyday.   Change into a different pair of shoes or insoles  :)
[mr0v6xz] (score 1, diepte 0) Look into knee high thick compression socks. The blood is flowing to your feet and the compression helps alleviate some of that inflammation.
[mr1pcax] (score 1, diepte 0) I went through multiple pairs of safety shoes, but none of them were comfortable. I started getting knee pain from stepping on the deadman peddle on OPs all shift. Also, the inner part of my big toes started getting nerve pain. 

I ended up getting the Hoka Bondi SR shoes. They are not safety shoes but look just like them. No one has told me anything. My pain is gone and I can work all shift without my feet being in pain. I don't even have to wear any stupid insoles. 

  
I know they're not "safety" shoes, but if you're willing to risk it, I recommend them. They're also kind of expensive.
[ms647eh] (score 1, diepte 0) have you thought about insoles? in my experience thats been the most helpful thing for preventing pain. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and knee pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[mr3r4jy] (score 0, diepte 4) And you can just trust a doctor? You know the ones that treat the symptoms and not the problem as a whole? Because why do hospitals need you whole when they can give you shots to pay for?

You still workout by being on your feet 8-16 hours. If you don’t eat right you set yourself up for failure. What circumstances required you to work 3 jobs? Why on earth would you do that?

And probably because everyone’s body different. 🤣🤣guess what I said word for word “unless you have a medical condition or work multiple jobs” which you fall under both. So you starting off your sentence like that is pointless. Why? Cause I already brought up those points. 

Eat like shit. Treat your body like shit(even if you don’t mean too) that’s a recipe for fucked yo body
[mr7ebzi] (score 0, diepte 6) Still a pointless comment. The scoliosis analogy was used for what? The exception being medical conditions includes scoliosis. 

You like money. You were greedy. You hurt your body for money. 

I don’t like money. I do need money. I work for money. I make my money work for me. 5k a month is a small price to pay for your physical health I guess 🤷‍♂️
[mqyvsu0] (score 0, diepte 0) I hate Reebok cause it got me very pain 🦶.   I got safely shoe from Puma.  They are better than Reekbok.
[mr11fp2] (score 0, diepte 0) Standing for 10 hours isn't that big of a deal because of what I did before Amazon, and even the more physically intensive aspect isn't that bad for me, which i attribute to Muay Thai training. Being awake for my shift schedule and and actually tolerating the mind-numbing boredom is another issue though that I struggle with daily.
[mr1gsn5] (score -1, diepte 2) ? How about you try working out everyday for 30mins-2hours. 

Guarantee you can prolly find the time too you just spend it on other things that don’t benefit your body physically. Working out is the answer. Unless you have untold medical problems/2 jobs and 5 kids
[mqz4lbo] (score -1, diepte 0) opioids.
[mr05av6] (score -5, diepte 0) Are you fat? Some of us don’t get foot pain

=== THREAD llsuu8 ===
SUBREDDIT: r/Teachers
DATUM: 2021-02-17  SCORE: 82  REACTIES: 35
TITEL: I guess now my students can be three feet apart? As long as we are babysitters.
POST (source_id=post):
My district is desperate to get kids back into the building. They want **all** kids back by the beginning of March(so the baby-sitting can continue). In order to do so my district decided that they no longer need to be six feet apart but, three is fine. I have coworkers who are incredibly immunocompromised who now will be forced back to work. But, the school board made this decision on a zoom call.  We have the more contagious UK variant in our state, and staff won't get vaccines until maybe next year. It's all shit and I'm so pissed off right now. Fuck the CDC, fuck my school district. I'm not going to see all the kids until I have the vaccine.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gnr9gfw] (score 30, diepte 0) What state are you in? And yes, fuck them. Tell the school board you’ll do it if every one of them willl work full time in a classroom as a paraprofessional
[gnr9lf4] (score 22, diepte 1 OP) Wisconsin. We keep getting pushed back for the vaccine. My mother who works at a hospital and never sees people got the vaccine before I did.
[gnrj3pr] (score 15, diepte 0) it's SUCH a cool trick how school boards and admins can instantaneously transform themselves into physicians and contamination experts. 

#anybody know the words to this spell?
[gnrsqvh] (score 13, diepte 0) I teach band. My current "compromise" for f2f teaching is that band is happening like the precovid days, but I'm allowed to pack them as tightly together as possible to maintain a 10' distance from myself and the nearest student. That's actually what the school board, families, and admin signed off on. 

My admin is so tired of the community not caring that the official policy in my room is an actualization of the phrase, "screw them. Give them what they want, but protect yourself."

One positive case in my class will result in the quarantine of 20% of the school's student population.
[gnrcedi] (score 12, diepte 0) We've been open since July, and they're no longer even quarantining kids who were 3 feet apart of a covid+ case..

Yeah, it's a shit show. I'm sorry you have to join in on it :(
[gnra2xb] (score 10, diepte 2) Yes i have a friend who is a real estate attorney for a hospital group, wfh, she already has the shot. LA county is opening up the shot for educators March 1. Google says Wisconsin will start vaccinating teachers early March as well.
[gnraj4n] (score 10, diepte 3 OP) I'll believe it when I see it. Our district told us not to hold our breath that it was going to happen. It's been so rocky and unpredictable I expect fully healthy people who live in their basements will get it before us.
[gns23af] (score 9, diepte 0) This year has been incredibly freeing in a way-I no longer feel that I have to work for hours outside my contract each week to do the best possible job. As a professional babysitter, keeping the kids occupied and alive (safe is something I can't guarantee these days, since I don't know who in the room could be COIVD+) is more than enough. Those resources provided by the district that weren't good enough for me to use last year? They look totally fine to me now!
[gnrkk25] (score 8, diepte 0) You are right and other teachers are relying on you, find what support you can and fight back against unsafe working conditions.

Which will you regret more, getting fired or getting out of the way and watching a colleague die?

You do have support in the community outside of a minority of rabid parents. Keeping social distance is a basic requirement agreed to by all serious public health officials. If they want to break that, y’all need vaccines.
[gns4aud] (score 6, diepte 3) I know a few wfh corporate lawyers who were vaccinated weeks ago! Still no shot for teachers sharing a small room with 20+ kids everyday as they eat breakfast, lunch and snack.
[gnsl2kn] (score 5, diepte 1) What state are you in? We have been open F2F , and have had more cases than I can count. The kids wear masks, and sit 3ft apart. About 1/2 of the teachers have had it so far (including me). I think the freshmen class has reached herd immunity because there has been so many. I think parents aren’t telling the school about their kids positive tests anymore . Other parents get mad at them if their kid has to quarantine.
[gns9zpg] (score 5, diepte 1) No Its time to get real leadership no death for daycare. The uncessary commute is just added risk but needless hours on   infection island are  not in anyway safe. I value my life and more so my wife's life. I signed up to  an educator not a kamikaze pilot
[gnraowp] (score 4, diepte 4) I know it is frustrating. I’m Sorry. It is going to happen, and it’s going to happen sooner rather than later. I just wish parents would stop pressuring schools. We’re not your social safety net.
[gnrn4ga] (score 3, diepte 2) Ugh, I feel this, our board is contemplating the same decision tonight and it just makes me sick.

Really wish Evers could do something but his hands are tied.
[gnrqyc3] (score 3, diepte 0) We are in person since september 1, no spacing between kids (full class sizes), kids do not wear masks, only washing and sanitizing hands. Keeping a social distance between us and the kids is impossible (elementary school). Also the new UK strain (50% of cases) here. We keep windows and doors open all the time (even when it's freezing). So far we had 2 cases. 

Ventilation is important. I think that if kids had to wear masks, maybe even 1 of those 2 cases could have been avoided. If your kids wear masks, and you keep windows and door open at all times, and you wear a good mask all the time, it could go well. I was scared a few months ago, and again this year with the new strain, but ventilation really makes a difference.
[gnsci0r] (score 3, diepte 1) The venting does help. But I wonder how many kids did have it. I work in a middle school. If my kids got it, they wouldn't show symptoms. If you're young enough you might get it and have thought it was the flu. Several teachers were out for weeks this year with "the worst flu I've ever had" but we're too afraid to get covid tested because a positive case means ratting out anyone they had lunch with, and getting yelled at by the super.
[gnsb2so] (score 3, diepte 0) Parent complaints are apparently over cdc guidelines.

Hello? Yes this is Karen I’d like to speak to Coronas manager please
[gnt641r] (score 3, diepte 0) In minnesota and the kids are literally all coming together on the carpet for morning meeting and read alouds. Then they go to their seats which are clustered with 3-4 together. Teachers and admin have just given up.
[gnt9u6l] (score 3, diepte 0) Same. And it starts next week. And they've been obviously covering up / lying about cases. Suddenly they just... disappeared. Yet kids are gone for 2 weeks at a time for medical reasons, but not covid, nah, not that.
[gnthdjc] (score 2, diepte 4) In California for the most part we are not in person. But ita. Teachers should be first along with front line health care or no in persob
[gntwnvk] (score 2, diepte 1) Cdc  opened pandora's box by being spineless and not going stfu Karen there wont be death for daycare. Center for disease continuation was a joke under the dump//devos regime and sadly as promised 😞 nothing has changed with the Fauxgressive  Biden regime  They are even using the same garbage "research" to justify passing out death sentences

Only differences  is the new version is more flowery and less boorish. Plus the the new take on the  same olde  💩 is now being  gobbled by airheads who had  previously been accidentally  responsible because of politics😞
[gnsqvs6] (score 2, diepte 0) My students are allowed to be within six inches of each other as long as they're all facing the same direction... it's all a joke. I teach remote and in person kids at the same time. It's exhausting.
[gntvgph] (score 2, diepte 1) Same here they actially admitted looming increased capacity is about testing season not even.pretense of ItS saFe NoW all because remote hypocrites wont waive testing. 

The  Same out of touch zoom trash that won't fund districts that don't offer death for daycare.
[gns3s52] (score 1, diepte 1) I’ve heard similar stories from a friend of mine who works in a daycare (I know it’s different from pub schools—but still wild). She’s said that the school knows there’s a positive case and won’t close down, won’t quarantine the kids (only the positive case)... they also don’t report it/don’t tell the teachers.. they fired one of the teachers who knew there was a positive case and who was in direct contact because they simply didn’t want her to say anything and they didn’t want to pay her.

To make matters worse they have people who work in local government are helping them navigate  “hypothetical” situations in order to avoid closing due to exposure or positive covid cases..
[gnrr6b0] (score 1, diepte 1) Forgot to mention: no vaccines either over here. I guess we just don't have an elementary job (although schools and food stores were the only things that had to stay open during lock down...)
[gnwals6] (score 1, diepte 3) I had to do some research on Belgium. As for the rules, I live in an urban part of a red state, and I commute to a rural part, so the rules are different. Masks are not required in public places in the community, and not many community members “believe” in the virus. The nearest town happens to be a college town, so as soon as all the students came from everywhere, cases skyrocketed. There is no kind of lock down. I have high schoolers, and have since the first of the year. Also, I can’t open my windows. They were drafty, and instead of fixing them, they glue them shut.
[gnzmj46] (score 1, diepte 4) Yeah, that will not be helpfull. Under those circumstances I would be afraid too.
[gnstr41] (score 1, diepte 0) F2f in my district.  They just had to quarantine an entire grade at the elementary school for two weeks  because all the teachers in that grade got quarantined.  We’ve had at least 4 outbreaks in my own school — one of which nearly closed down the school because of the number of staff testing positive and lack of subs.  At this point I don’t know if I’ve been lucky or asymptotic.
[gntzqrw] (score 1, diepte 0) This is us - started this way in January.  The magic plexiglass will save us all.  The kids hate it- they are basically e-learning in plexi pods at school
[gnuncn6] (score 1, diepte 1) E- LeArNiNg CaUsEs SuCiDeS. Plexiglass  is like a seatbelt having physical daycare right now or in the coming weeks is like riding  with a drunk driver for hours a day what could go wrong?
[gnv1nx6] (score 0, diepte 2) There was a stomac flu going around in my class. It could be covid but GP's don't always test for it. If there is a case (kid), most schools would close this class and test everyone before opening again. If a teacher gets covid, I guess most teachers will have to get tested because we sit together during lunch or coffee.
[gnv291f] (score 0, diepte 2) Belgium (Europe). Kids sit next to each other, not even 3 feet apart, no masks. With the new strain schools react quicker: if 1 kid tests positive, most schools will shut down the class and test everyone before opening again in a week or 10 days. 

How are the rules in the rest of your region? We have a semi lockdown here: stores are open and since last week hairsalons too, and elementary schools. But everyone else has to work from home. Students in middle school have in person classes half the time, older students are fully remote. We can have 1 'knuffelcontact' outside our own household (cuddle contact, for example 1 grandparent or 1 friend) whom we can have close contact with. Outside you can walk with maximum 4, all wearing masks if they don't live under one roof. So very strict rules. That is possibly why there aren't so many cases in schools.
[gnsakry] (score -5, diepte 2) >real leadership

Like what? The governors who have turned entire regions into welfare states?

Nobody is asking you to die for your job. This isn't the Beaches at Normandy.  Wear a mask, keep your distance, wash your hands.
[gns04sf] (score -8, diepte 0) My heart goes out to you, but it might be time to find a new line of work if it causes you this kind of mental anguish.

Parents are desperate to get kids back in the school because they need to make a living.  I would be desperate as well if my livelihood was on the line.  

We have been face to face for the entire year. We've only had a handful of staff cases, most of which were the result of infection from outside the school.

Wear a mask, keep your distance the best of your ability, sanitize your hands.  Unless you have underlying health conditions, you are probably in worse danger from your commute than from the virus.

=== THREAD y8fyg8 ===
SUBREDDIT: r/Teachers
DATUM: 2022-10-19  SCORE: 8  REACTIES: 35
TITEL: Does the foot pain ever get better?
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iszvsuy] (score 23, diepte 0) Get better shoes
[iszw8g8] (score 16, diepte 0) I second getting better shoes. Spend the money for a good pair or two. 

Also I sit in front of my students all the time. I have a stool up front with my podium, I’ll sit on a table in the back of the room…I’m not going to stand all day.
[iszu3i1] (score 13, diepte 0) Sitting is not lazy. Also look into getting some rubber mats for the areas you stand the most (by the board, at a podium, etc). They make a huge difference—but ask around if the school might have some laying around somewhere before paying for your own.
[iszxozm] (score 13, diepte 0) It does when you get better shoes.  I almost never sit because I’m moving around the classroom too much, or standing at my desk planning things.  I barely notice it, except on days where I have to wear boots to work due to the weather.

That said, it’s not lazy to sit. I prefer to stand because I like to be able to see the entire room, and have the class able to see me, but sitting down for a few minutes because your feet hurt is not lazy.  It’s human.
[it04v7s] (score 12, diepte 0) Piggybacking on all the “new shoes” comments to say: arch support. I never knew that arch support would actually matter for me, until I started teaching. I recommend sketchers. They have a lot of non-sneakerish professional styles.
[iszv1fn] (score 6, diepte 0) No, sitting isn’t lazy.
[iszx6s0] (score 6, diepte 0) It’s ok to sit when you need! You can sit while you run a kahoot, sit while you conference with students about their grades, sit while you work with small groups, sit while students give presentations, sit while you offer direct instruction to the class, etc. Totally ok!


Good shoes help a bit, but there’s also a period of adjustment. The room I was in last year had concrete floors and it was brutal. My feet killed me, even with expensive shoes and dr scholls inserts and lots of sitting breaks. I think by around thanksgiving I finally adjusted. I know a few teachers even put memory foam mats in front of areas they stood a lot! It’s a real problem, especially if you have classes that need you to constantly circulate in order to keep them on track and out of trouble.
[iszy92l] (score 6, diepte 0) Sitting isn’t lazy. But personally I never do. I worked in retail and house painting before I was a teacher and I never sat in those jobs either. Most I ever sat at work was during distance learning from covid and it felt weird as hell honestly.

Everyone’s body is different but for me I don’t need to sit
[it0bnm7] (score 4, diepte 1) I use Hey Dudes/Sketchers and have Dr. Scholls arch supports. Major difference in back pain/foot swelling at the end of the day. It also takes a few weeks for you to get used to being on your feet all day. Soak your feet in epsom salt.
[it0u8k8] (score 4, diepte 0) First of all, sitting is not lazy teaching. Does she think people in wheelchairs or who can’t stand for long periods for medical reasons are lazy teachers? That’s just dumb.

I wear compression socks, which are a Godsend. I teach in comfy shoes (usually sneakers, Birks, or Crocs). I have put some area rugs around the room so I’m not on the hard floors when I do stand for long periods. I also use a stool and a lectern from time to time.
[it06ed1] (score 3, diepte 0) Really good shoes. Also, I sit when students are in the room. 

I have a stool at my standing desk where my doc cam is. I also have a chair where I sit and conference with small groups about their work. It would be super weird if I just stood over them while trying to talk to them about their work and I can’t squat all day.
[it0omkb] (score 3, diepte 0) I have plantars fasciatis. That is the pain I feel. A quick shot could take care of it.  I ended up with insoles and now no problem at all! Try new shoes first, then see a doctor. Don’t wait!
[it0dfp0] (score 2, diepte 1) PS Don't buy into any martyr stereotypes and don't listen to the the "you get used to it". (This is general advice, and hard to follow...)
[it0ldml] (score 2, diepte 0) Better shoes and/or shoe orthodics help a ton. I recommend Hoka One if they allow sneakers, perfect shoe for being on a hard floor all day.
[it0pe22] (score 2, diepte 0) Wear shoes with a wide toe box. I don’t get sore feet at all and walk all day. Your feet need to be able to spread out totally in order for the pressure to be evenly dispersed throughout the foot. Check out Xero brand shoes.
[it0qo9b] (score 2, diepte 0) The first week of every year is the worst, even on my good orthotics in my good running shoes. It does get better. But don't cheap out on good shoes.
[it0t3m1] (score 2, diepte 0) Damn i sit all day, at my desk, on the stool on the top of the bookcase hell I’ll pull up the blue chair and park it while lecturing.
[it0upau] (score 2, diepte 0) Never stand when you can sit.
[it13dra] (score 2, diepte 0) You need better shoes and maybe a doctor visit
[iszxnbw] (score 1, diepte 0) Give it a couple more weeks and you’ll be fine. Promise.
[it08dea] (score 1, diepte 0) I might be looking at the shoes I am wearing.     Long ago, I learned, fashion, especially in shoes is NOT a teachers friend.    I find the most comfortable shoes and I wear them... ALL THE TIME !!   While I do get up and "wander" because that is what I do, I have seen just as many really really really GREAT teachers who have some how managed to figure out classroom management while seated!!
[it0dbtx] (score 1, diepte 0) You have to get serious shoes- like Danskos, Mephistos, etc or wear sneakers that work for you. I used to always be standing and have leg pains....now I'm older (and in a more peaceful environment) I try to sit as much as possible, and elevate my legs when I'm off/at home.
[it0dz0p] (score 1, diepte 0 OP) Mine hurt horribly first thing in the morning. By second hour I guess I'm just numb.
[it0jaj4] (score 1, diepte 0) My feet always hurt so badly the first few weeks of September when I’m getting back into teaching after the summer, but it stops after that.  Also, you absolutely can sit.  Circulating is important, but it doesn’t have to be constantly.
[it0qhbh] (score 1, diepte 0) I like to sit on random (empty) desks, tables, etc. while leading class rather than in a chair, as I feel it reads as casually professorial and holds the students' attention, where sitting in a chair can sometimes lower the energy and lose them.
[it0rs55] (score 1, diepte 0) Oofos, Clark’s, Børn, Sketchers and tons more really help.
[it1ldpg] (score 1, diepte 0) I do stand for most of the day, but I don't think it's lazy at all to sit sometimes.  I sit part of the time when kids are working well.  I'll keep an eye out for kids who are struggling, they're welcome to come to me with questions, and I'll get up periodically to check in.  I also sit on a stool in front sometimes, especially if I'm doing a read aloud (I'm in early elementary).  I also need to sit sometimes to bring things up on the computer easier.

If the school has a zero-sitting rule and check up on teachers then you may need to stand as much as you can, but if you're in pain and need to sit for a short break then you need to be able to do that, too.  And make sure you're wearing comfortable shoes, as others have said.  When your supervisor comes to observe make sure you're not sitting since she will likely mark you down for that, but in general I'd do what you need to do to take care of yourself.
[it1tjd7] (score 1, diepte 0) I have arthritis in one foot and used to get cortisone shots. This was until I bought a pair of Merell sneakers and Birkenstock shoes and boots. These 2 brands have made it much easier for me to stand in the classroom for long periods of time.
[it2ornk] (score 1, diepte 0) I am 57 years old, wrecked my body when I was younger, and need to sit sometimes. I have several health issues and get tired in the afternoon.  No self judgment.  I will say that shenanigans are more likely to happen when I'm sitting at my desk, so I try to space my sitting down out so I can stay on top of classroom management. 

I am receiving accommodations under ADA and the admin knows I need the breaks, so that is not a concern.  They are just grateful to have a science/social studies/sped certified teacher in the building and are willing to give me what I need to do my job. So I can sit without worrying that it will affect my evaluations.
[it2zzyr] (score 1, diepte 0) No, and it was a part, not a major part, but a part, of why I quit lol
[it36y2f] (score 1, diepte 0) 1. Your feet will somewhat get used to it over time, but the first few weeks of the school year are always hard. I say that even as a marathon runner. Doesn't matter, standing is just different. 
2. Better shoes will help.
3. Your professor is an idiot. I stand all day some days and sit most of the day some days. It totally depends on what's going on in your classroom and doesn't affect your efficiency. Anybody with actual classroom experience knows that.
[it46pzk] (score 1, diepte 0) I spend about 75% of my day standing or walking but that's because I like to and it makes my lessons more engaging. I sit for grading, lunch, emails, etc. Get better shoes! I wear tevas 90% of the time, comfort over fashion
[it08s68] (score 0, diepte 0) the foot pain is going to be bad if you end up at a school that really pushes "good teachers don't teach from the desks," try to bring up that your feet hurt in the interview, so they understand you are going to sit down sometimes and are a human being and can't stand all day everyday

=== THREAD y2dek9 ===
SUBREDDIT: r/Barber
DATUM: 2022-10-12  SCORE: 5  REACTIES: 35
TITEL: What shoes do y’all wear?
POST (source_id=post):
I’m curious to know what the other barbers are wearing when it comes to being on your feet for so long everyday. I’m about 2 months in at my first shop and been wearing the same shoes the whole time due to comfort and I could really use some recommendations on what you guys wear and what you guys found is the most comfortable and anti fatiguing. Thanks y’all

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[is2egra] (score 7, diepte 0) Docs or vans. Typically docs tho. The air cushion soles are pretty legit. Plus they don't collect hair so that's a plus
[is314q2] (score 3, diepte 0) Vans comfy cush line hands down. Feels like you’re walking on clouds 😍
[is37bx3] (score 3, diepte 0) Hokas
[is3ll5w] (score 3, diepte 0) Air max 97
[is2kn5g] (score 2, diepte 0) Doc marten boots, Chuck's or sketchers depending on my mood. My boots give me the best support but can get a little heavy after a long day. The Chuck's are hair magnets. I feel like I'm constantly cleaning them off.
[is2r0kf] (score 2, diepte 0) I would use insoles. Find one that works best for you. My go to’s were SuperFeet blue. But Amazon has a ton and I ended up getting some with arch support and they made a big difference! It allowed me to wear whatever shoe I wanted and still be comfortable for hours
[is3l92r] (score 2, diepte 0) Blundstones, or the wide Chucks high top. Gotta keep the hair out of my shoes!
[is3miqv] (score 2, diepte 0) Yeezys. Stupid comfortable.
[is3rhlp] (score 2, diepte 0) Whatever looks best with what I’m wearing
[is2ff3w] (score 1, diepte 1 OP) Air cushion sole sounds dope thank you ima look into those. Also which vans would you recommend? I’ve only owned old skools they’re a bit worn so I haven’t even considered trying them out for a day of work
[is2l9wa] (score 1, diepte 2) Any leather docs will do you well man. They literally make so many options that it's impossible for you to find a pair to you don't like. I personally have always wore the 1490's
[is2ohbt] (score 1, diepte 2) i wear vans almost everyday. i know they aren’t the best support etc but as long as i rotate which pairs i wear i’m good. i usually switch between slip ons and old skools. only time i really feel it is if i wear the same pair more than like two days in a row.
[is3ihsj] (score 1, diepte 3) Check out Vans Made for Makers. They do all the classic styles but with thicker soles and support. I have 2 pairs and love them
[is3wc92] (score 1, diepte 4) I wear vans ultra range I think and they have nonslip soles and are super comfy and wide. Doc's seem like a good idea though!
[is5k7pr] (score 1, diepte 2) Because they are comfortable and help with my back pain
[is5l18d] (score 1, diepte 3) You must not be doing many cuts because after two haircuts there has got to be an uncomfortable amount of hair all up in your shit.
[is6arhd] (score 1, diepte 4) I thought that would be an issue too but surprisingly it isn’t at all. I do 8-12 a day and have no issues because not all crocs have holes in them
[is2g8dt] (score 1, diepte 0) All birds have been working for me but they don't deflect hair at all
[is2iscn] (score 1, diepte 0) I've been in some Skechers Archfit clogs for around six months. They get a little sweaty since they're unvented rubber but they're crazy comfortable.
[is317v1] (score 1, diepte 0) Blundstones every day!
[is36pyp] (score 1, diepte 0) Vans with ComfyCush... The ultimate in comfort is definitely the UltraRange with ComfyCush insoles.
[isb24rs] (score 1, diepte 1) Hokas are 🔥. Soft as hell and confortable.
[isbrtyp] (score 1, diepte 2) Fr i recommend to every barber. With bad ankles it helps me last a minute
[is3udjl] (score 1, diepte 0) Chucks or redwings.
[is3yvqn] (score 1, diepte 0) I wear blundstones, docs or vans :) all with comfy insoles
[is42675] (score 1, diepte 1) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has 0 or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[is51lxd] (score 1, diepte 0) I have severe Plantar Fasciitis, and have to be very selective when it comes to shoes. 

I mostly wear Kuru shoes. They’re expensive, but the range of styles is pretty diverse considering they’re not a fashion shoe. I also wear Chacos for sandals. I don’t know how, but I don’t get hair splinters in my feet so I enjoy wearing sandals.
[is5lvit] (score 1, diepte 0) Yezzys, by far the most comfortable shoes to stand in all day
[is6g6xa] (score 1, diepte 0) Black on Black Ozweegos,
Super comfortable for the long hours which is a must imo
[is71p03] (score 1, diepte 0) Vans or Yeezys. Sometimes I feel weird wearing Yeezys, some clients feel a type of way knowing your wearing $300+ shoes, I feel like they think I don’t deserve a good tip or something weird. Plus Yeezys are really comfortable but for some reason they hurt my toes after a long day lol
[is7icm9] (score 1, diepte 0) Sketcher Shape Ups. They look like grandma shoes but that’s fine if you pull gramma’s
[is3r7u0] (score 0, diepte 1) Why would you wear crocs to cut hair?
[is2qclb] (score 0, diepte 0) Vans or Chucks!
[is2f6kg] (score -1, diepte 0) Crocs or foam runners

=== THREAD 1s0emi8 ===
SUBREDDIT: r/flightattendants
DATUM: 2026-03-22  SCORE: 38  REACTIES: 35
TITEL: Would yall address this? I see feet issues a lot in first class and it feels SO awkward to address 😭
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[obsqbzk] (score 123, diepte 0) Yes, I just walk up and say feet belong on the floor. People need to be shamed for their bad behavior
[obsu0wx] (score 90, diepte 0) I once had an asshole that did this on my flight from KEF - MUC. It was an extremely rude, racist person and when I asked nicely twice, she and her partner responded aggressively that they paid for the seat and they could place their feet as they pleased. After that I informed the cabin crew and she told them to remove their feet and she did very briefly and then it was again on my arm rest. I requested hot coffee and I poured it on her feet with an 'oops sorry' She went on her racist tirade about assault etc till the cabin crew intervened and told her it was not the land of the free and asked if she wanted to go out in cuffs in Munich. She piped down real quick after that. I received a few death stares from them at the baggage carousel.  Some people have no manners.
[obsvcug] (score 50, diepte 2) Pax in first class still remain equally bound by the rules and expectations that apply to everyone else on the aircraft, they paid a premium for enhanced comfort and service, it doesnt entitle them to behave with impunity. Let them complain 🤷‍♀️
[obsvn13] (score 48, diepte 1) >I requested hot coffee and I poured it on her feet with an 'oops sorry'

![gif](giphy|UcVesAccMWjRpeFrK8)
[obu0dc3] (score 40, diepte 0) As a flight attendant, I'll tell the pax to please respect the person in front of them by not putting their feet near them. As a PAX, and if they are stockless, I'll intertwine my fingers with their toes. You can always wash your hands, you can never wash the feeling of someone doing what's going on in the gif I shared with your toes

![gif](giphy|3xJ7VFOwBKr2TmiD1M)
[obu0d6h] (score 19, diepte 0) Your feet are in my space. You didn't pay for my space. Keep your feet in your space.
[obssb3z] (score 13, diepte 0) Acquire finger barrier. 

Tickle foot. 

No problem here!
[obugqul] (score 12, diepte 0) When I see stuff like this I embarrass them with a smile, something like “not you with your dogs on the seats!” 
They usually laugh and put them down- everyone keeps a good mood and you still get them to behave!!
[obur9ub] (score 11, diepte 1) Bonus points if you put lots of moisturiser on your hands first.
[obuinvz] (score 10, diepte 1) I bring one of those foot straps on the plane so I get the same effect without bothering ppl with my nasty feet haha
[obtjrqm] (score 9, diepte 1) I say pour a drink on their feet! You did the right thing
[obsqb1c] (score 8, diepte 0) I would and I have
[obuapfk] (score 7, diepte 0) as the passenger, I would shame them loudly by telling them their feet smell and to remove them from the vicinity of my nose.
[obwc1iy] (score 6, diepte 2) The foot hammock is banned at my airline
[obstk3m] (score 6, diepte 0) Yup. I would say something. Initially polite then escalate if no change.
[obvior9] (score 5, diepte 2) Well, that gosh darn turbulence.
[obtl0ki] (score 5, diepte 0) I told people to put their feet down when the person in front of them has asked. They do. Haven’t gotten into an argument about it lol.
[obuk68q] (score 4, diepte 2) Except you’re bothering the passenger in front of you. 

Please reconsider using a foot sling.
[obwo0ed] (score 3, diepte 3) Yeah so far United and Eva Air have not given me any issues 😅
[obu5w1d] (score 3, diepte 0) Send the piggies to the market
[obux7xn] (score 3, diepte 1) *turns around in seat*
Loudly: you know, my ex’s feet smelled kinda like yours and he had to get a prescription for that fungus before it went away.
[obuc2n2] (score 3, diepte 0) Elbow those feet.

![gif](giphy|l4FGH39reYwhwWMBW)
[obw0d0z] (score 3, diepte 0) Yes. I tell them to put their feet down, it’s on someone’s arm rest. The one time it happened to me as a passenger, I turned around and told her to move her feet away from me and that her behavior was gross. I was in uniform and I think she was surprised I said something 🤷🏽‍♀️.
[obuc1q1] (score 2, diepte 0) Yeah...that's a big "hell no" for me.  I would 100% be saying something.
[obuvw6i] (score 2, diepte 0) Say something loudly. If they don’t move tell a flight attendant.
[obv3b9q] (score 2, diepte 0) Once tied a foot that was sticking between the seats to an armrest with dental floss. Few moments panic there lol I just got up and left.
[oc2as2k] (score 2, diepte 0) For takeoff and landing, I advise feet should be on the floor for an evac. During the sky... I would probably let the passenger handle it unless they asked me to intervene in which case I would politely ask the passenger.
[oc2xrbe] (score 2, diepte 0) I once had such a situation in Business Class on a LH flight and I said this isn’t acceptable. Pax then removed their feet.
[obsxmmp] (score 1, diepte 1) loooove this!!!! genius!!!
[obvowed] (score 1, diepte 1) Happy 🍰day!!!
[obule92] (score 1, diepte 0) Ummm, by turning around and telling them to get their foot away from my personal space…
[obv5mko] (score 1, diepte 0) Oh, did my elbow break your toe?  So sorry they made contact!  Or, I would wipe down that foot with the wet wipes I always carry “just to sanitize something that is coming so close to my head”.
[obviwue] (score 1, diepte 0) The audacity of people
[od10pr9] (score 1, diepte 0) Had 1B clipping his toe nails before beverage service. Haven't changed in 60 years or more
[obvlf31] (score -3, diepte 0) That’s also a very large foot for a woman
[obun5mx] (score -4, diepte 3) Well thankfully Im a very lightweight xxs person so it does not affect the seat in a any way. Definitely dont use these on seats that cant hold them! 

Ive never had an issue for long haul flights though, because usually those seats are sturdier and a bit larger anyways.
[obsr6ub] (score -21, diepte 1 OP) lol agree!! But since it’s first class and the whole public shame factor— I’d be very afraid they would complain.

=== THREAD oalhay ===
SUBREDDIT: r/securityguards
DATUM: 2021-06-30  SCORE: 8  REACTIES: 35
TITEL: What shoes do you recommend for being on your feet all day?
POST (source_id=post):
Years ago, I used to wear bates boots and do 14 hour shifts and my feet wouldn't hurt as long as I kept walking.

Since the pandemic, I've been sitting down a lot more, but we are reopened and I'm back on my feet, still wearing my bates, but I can't be on my feet for more than an hour without my feet screaming

Maybe get rid of the bates and try something else?
FYI, I also wear thick wool socks, ( they don't help)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h3ibmla] (score 7, diepte 0) Ok so first off I’d say fuck dress shoes, if they want you on your feet for any amount of time you’ll need to wear actual shoes.

I strongly recommend trying out Merrell’s line of “tactical” boots. I have the MOAB whatever it’s called and it’s one of the comfiest boots I’ve ever worn.

Under Armor also makes really comfy stuff, but I’m not sure what sort of mileage you’ll get. At the end of the day you’re going to want to spend around 200+ on something and then augment with some insoles (look for memory foam) that you swap out every 6 months or so. Don’t cheap out on footware, your body will thank you down the road
[h3i7elc] (score 3, diepte 0) I prefer rockports idk if they even make those anymore to be honest
[h3jtysx] (score 3, diepte 2) “100% made in Britain”

Well there’s your problem.
[h3ilhey] (score 3, diepte 0) I have always worn black Nike Air Force 1's. Comfortable and affordable. I buy a new pair every year at tax time.
[h3j0o38] (score 3, diepte 0) Adidas GSG, Salomon and Haix
[h3i7s33] (score 2, diepte 2) Bummer man. I’m on concrete all and these are about the only things that don’t have me wanting to saw my feet off at the ankle when I get home.
[h3iys41] (score 2, diepte 1) I spent a fuckton on a pair of Solovairs. They were supposed to be like Doc Martens on steroids. 

A year and a half, and one has a hole in the side from wear where my foot bends as I walk. This is with weekly clean/polish/leather conditioner. 

Expensive doesn’t mean good. It sucks to have had to spend so much to learn that.
[h3jgew7] (score 2, diepte 1) I'm guessing nobody ever fucks with you 🤣
[h3j1ry7] (score 2, diepte 3) Try the lighter Underarmor boots I switched from Solomons as my main boots to under armor and it's been great. I keep the Solomons around for spares and stuff tho cause I still love them
[h3jw1ah] (score 2, diepte 0) Get two pairs of shoes and alternate.  Gives the cushioning time to recover
[h3i79q1] (score 1, diepte 0) Depends on your uniform requirements, but I wear a pair of black sketchers boots. They have memory foam which helps a lot. I do 10-14 hour days at a prison and they do the job
[h3i7msw] (score 1, diepte 1 OP) I've tried those at a post for a construction site, they didn't help at all. 

I work in a high rise office building, and we're supposed to wear dress shoes, but I've worn my boots for years and no one has ever said anything
[h3ib97f] (score 1, diepte 0) I've always  enjoyed underarmour
[h3igdav] (score 1, diepte 1 OP) Like I said, I've never worn dress shoes and no one has said anything. I've tried the memory foam before, but found it didn't really help but maybe because I cheaped out a bit. 

I'll take a look at the stuff you recommended.

Thanks
[h3s4k73] (score 1, diepte 3) Put those shoes with the rest of the fire
[h3jw320] (score 1, diepte 1) I have a pair of the MOABs, the first two months or more they absolutely killed my feet. The break in period was brutal for me. But after that, they felt amazing.
[h3jxpl1] (score 1, diepte 2) I had a similar experience but I realized that I was letting part of the tongue fold in on itself causing it to grind into my foot
[h3ilmav] (score 1, diepte 0) Solomons.
[h3inrpi] (score 1, diepte 1) Ah yes Solomons are good too
[h3ir6f6] (score 1, diepte 2) I’m on my sixth pair. The sole wears out after about 12-15 months. Never had an issue with the uppers.
[h3inpp3] (score 1, diepte 0) Anything by underarmor love their boots. If you require steel/composite, the 5.11s are nice too but slightly less ergonomic imo

Edit: another user mentioned Solomon, I agree with him too if you want a very lightweight boot. I forgot I had a pair lol. Too many boots? Nah!

I'd still go with underarmor though
[h3iunve] (score 1, diepte 0) Are those the same pair of boots? Not just the same brand and model, but the same pair? If so, that's a very, very, very, very (get my point) likely cause of the problem. The soles on most boots not made for hiking have an EVA midsole. That very soft material also used in running, and other athletic shoes. It also wears out very quickly. In three hundred miles of movement or the equivalent standing.  If they are worn, then you have no more cushion. 

 You could try replacing the insole too. Sometimes those provide a lot of the cushion and wear out faster. [https://www.spencofootwear.com/category.aspx?catid=2](https://www.spencofootwear.com/category.aspx?catid=2) are great insoles I've been using for years.

Since you are supposed to wear "dress" shoes, you could look at the ones that are made with cushioning. Bates and Altama have some oxfords that have pretty good cushioning.

Bates also makes a pair of boots they say were made for the SEALS. No idea the truth to that, but they are pretty damn comfortable boots.
[h3j0lim] (score 1, diepte 0) Dammn I just realized I'm working w 20$ boots for the last 4 months 😂
[h3j31xd] (score 1, diepte 0) The brand isn't around anymore but I have a pair of side zip boots that's lasted years. The soles are as flexible as running shoes.  I bought them one size larger and put in an extra pair of gel insoles.
[h3j3v43] (score 1, diepte 0) $50 pair of Walmart boots ended up being the best pair ive ever worn
[h3j7qfk] (score 1, diepte 0) I only got these once, CQR Men's Military Tactical Boots on Amazon. I thought they were great. Granted I wasn't walking 10 miles or for 8 hours, but I was standing and doing foot patrols. Not sure they are the exact same kind like amazon stops the listing then it pops up again. Seem to be more pricey now. Anyway I got rid of them I thought they started to stink. I might try them again. I always put in work insoles.
[h3j9cme] (score 1, diepte 0) OC shoes.  Expensive but I'm told these are amazing for people with foot issues.
[h3jglo3] (score 1, diepte 0) We get Adidas GSG boots as standard issue, and I love those! They feel like a good running shoe on your feet.
[h3jjix1] (score 1, diepte 0) I’ve been wearing the 5.11 ATAC Shield for years. Safety toe, water resistant, oil and slip resistant, blood-borne pathogen resistant (a potential problem at my post), and super comfortable. But here’s the real secret hack: invest in a really good pair of inserts. Go find a specialty shoe store, or somewhere similar, and give them an idea of how long you’ll be on your feet each day, the type of flooring, etc. Get someone to help you find the best inserts for your job, and they’ll go a LONG way in helping you stay comfortable. A bad pair of shoes can fuck you up all over, so don’t be afraid to spend what’s necessary. Don’t go bankrupt, but don’t try to get by with less than you need. If you can get by on a $20 pair of cheapies from a big box store, then good! But don’t settle for any less than what you need. Your feet/legs/back will thank you.
[h3jk6kj] (score 1, diepte 0) I wear black sketchers slip ons, they look the part but feel great.

For me, memory foam and a small bit of a heel changed the game.

Fuck dress shoes.
[h3jwkvs] (score 1, diepte 0) I’ve worn two pairs of Rocky’s, a pair of Merrell MOABs, and a pair of union made Thorogood’s. Out of those, Thorogood was my favorite boot. They have a tactical boot that runs around $150, but you can usually find them a little cheaper on Amazon. But, unfortunately, in the end I’ve never found any pair of boots that didn’t make my feet hurt after about 8-10 hours into my shift.

My absolute favorite shoe I ever had was a pair of $40 Saucony running shoes. One of the most comfortable shoes I’ve ever owned, but they were almost entirely mesh and not great in the rain or mud.
[h3k1qz5] (score 1, diepte 0) Gotta get used to being on your feet again, if nothing changed except sitting for long periods it's not the boots it is physical conditioning.
[h3kwcwg] (score 1, diepte 0) [Merrell Boots](https://www.merrell.com/US/en/home) MOAB.

Edit: try and sign up for a experticity/expertvoice account, great discounts on all types of equipment
[h3nto8e] (score 1, diepte 0) Red Wing boots with a custom fit insole. Darn Tough cushioned Merino wool socks.
[h3s4p1y] (score 1, diepte 0) I’m still wearing some dinky non-slips from my auto job. Wish I could find the boots I had when I was in JROTC cuz those were bumping w/e they were

