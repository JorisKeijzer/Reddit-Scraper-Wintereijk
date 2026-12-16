# Label-batch batch_0305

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
Schrijf het resultaat naar `batch_0305.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: khv51u, n0hdyf, 1vf2lks).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD khv51u ===
SUBREDDIT: r/army
DATUM: 2020-12-22  SCORE: 4  REACTIES: 40
TITEL: UPDATE: Feet after walking almost 70 miles. ( Yes im stupid ).
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ggnb6gd] (score 21, diepte 0) You fucking retard
[ggnfy74] (score 10, diepte 0) Crowd consensus:

50% retarded

50% tough

You’ll do ok in the army 👍🏼
[ggnbq40] (score 9, diepte 0) I’m impressed but holy shit you’re retarded, I’m glad you didn’t fucking die but stupid ass shit like this is not what you need to be doing. 

Honestly dude I’m sure a good majority of people on here could’ve spotted you money for the cab, you could’ve called local PD and explained your situation and I’m sure someone would’ve helped you figure shit out without your unit finding out
[ggndft9] (score 8, diepte 0) You are 100% one of the biggest retards I’ve ever heard of, but I’m also mildly impressed.
[ggnar35] (score 7, diepte 0 OP) Yea guys I just made it back home this morning (8:14pm) right now. A lot of walking but some guy was able to give me a ride for about 10 miles since we were headed the right direction. Yeah and someone mentioned asking my parents for cash but when I did call a taxi they quoted me $300 to get to where im going ( I was already 20 some miles into my destination ) My parents are struggling as it is and I just got home so they definitely wouldnt have been able to pay for it. If anyone was on I95 in the east coast area and saw someone with OCP bottoms, nike roshes, wet weather jacket, beanie, gloves on and carrying two green duffels that was me. I ended up just melting snow in a plastic bag to drink as water. I also had cheez its, a muffin and crackers complimentary of me saving it from my Delta Airlines flight. my feet are really fucked up. ***To my SDS. If you end up seeing this fuck you I hate walking***
[ggneedm] (score 7, diepte 1) Remind me why you're blaming your drills? What did they have to do with you not calling your chain of command?

Also: don't ever, ever do anything even remotely similar to this again, unless you're trapped behind enemy lines in WW2. You're asking to become the latest missing/dead person reported posted to this sub. You are truly an idiot, please get smarter before you get to your unit.
[ggne60s] (score 5, diepte 1) This is the motto of r/army
[ggncrfr] (score 3, diepte 1) Please don't be the guy responsible for bringing TRIPS back.
[ggnflnz] (score 3, diepte 1 OP) Yeah idk I was carrying two duffels so not the best
[ggngjmr] (score 3, diepte 1 OP) thanks
[ggnvcu8] (score 3, diepte 0) Dude u walked 70 miles with duffel bags in a ww top bc you were nervous your unit would judge you for getting stranded somehow. So instead you walked and melted snow to drink inside of a bag instead of paying money.. 

Idk man if I was ur Sgt I would say what the fuck is wrong with you
[ggo099f] (score 3, diepte 6) Ok man you need to learn to survive on ur own for real. You’re a man now. You must have realized you lost your wallet at the airport because that’s when you went to call your Uber? There is a USO open that will 100% help you out. You were for sure given numbers for your chain of command. I hate to say it dude but it’s lookin like people like you are why retarded rules are made
[ggnfy18] (score 2, diepte 1 OP) Yeah I didnt tell my parents I just did all this shit they would probably say the same thing
[ggnbmii] (score 2, diepte 0) Lol good for you pal!
[ggnh7zn] (score 2, diepte 1) I would’ve venmo’d him money for the cab on the spot rather than see this dude walk 70 fucking miles during winter on the east coast.
[ggnda7r] (score 2, diepte 0) Your feet look really good for 70 miles
[ggnfkan] (score 2, diepte 1 OP) Yea I walked a few miles in standard issues and I was like fuck this shit ( they were even broken in used it throughout all of OSUT. ) I decided to switch to my roshes after that. It was way worse this morning at like 2am. I went to bed an hour I got home and set a fan on my feet to dry up and popped some blisters. Skin did come off my ankle though so thats fucked up
[ggnvya5] (score 2, diepte 1) Yea I am with u on that. He said he had 2 duffel bags too
[ggnepxw] (score 2, diepte 2) Facts
[ggnemyr] (score 2, diepte 0) Jesus dude
[ggnevi1] (score 2, diepte 0) What kind of walk/stride were you doing? I've walked quite a bit (several dozen miles at a stretch) but my feet never looked like that. Is this something snow does to you? I have never encountered snow. 

Not sarcasm, just looking for info.
[ggojkme] (score 2, diepte 2) How on earth do you carry two duffels without one of them being in your hands? Aren't duffels big enough to climb into? You got skills, bro.
[ggngjd1] (score 2, diepte 0) God damn dude I'd send you the money had I know it was this bad. Shit.
[ggni35t] (score 2, diepte 2) Well, if you ever get into trouble again don't be afraid to ask for help. I get the same way and hard headed.
[ggnhiat] (score 2, diepte 0) Can some explain the whole situation I can’t find it, why where were you and where did u walk to?
[ggnmdte] (score 2, diepte 0) Tbh my feet gave looked worse after a five mile run.
[ggnynin] (score 2, diepte 2) Yea man there’s a difference between not being a bitch and not being a retard lol. Take care of yourself dude
[ggnzhaw] (score 2, diepte 4) Ur good man ur probably young I’m guessing. Toughing it out is great, embracing the suck all great skills to have. But realizing when ur SOL and need to figure shit out is also something u gotta think about. $300 or walk 70 miles with 2 duffel bags drinking snow water? Catch me in a taxi dawg.
[ggovsi2] (score 2, diepte 10) Lol man I have so many questions. That sucks dude but at least ur on the other side. Happy holidays stay safe
[ggo01cw] (score 2, diepte 0 OP) If anyone can help me find out what the process is for getting a new cac would appreciate it. Also does it matter if I threw out both of my standard issue boots, an few sets of broken OCPs away. I ended up tossing them on the side of the highway when I was walking to save weight. Idk if I have to pay that back or return them at my unit cause 30th issued me them
[ggodc2s] (score 2, diepte 1) Ur gonna need to have boots at ur unit dawg. Also call the airline and see if you can get your wallet back, if not, PM me what base ur going to and I'll give you a 24 hour staff duty number for their replacement dudes, so you can give them a call and make sure they're tracking.


If the airline doesn't have your wallet, cancel your cards and get new ones ASAP.


Also, what the fuck is your MOS
[ggnfche] (score 1, diepte 2 OP) Yea i dont blame my drills just saying i hate walking lol
[ggnfgrc] (score 1, diepte 1 OP) Thats my biggest fear I was really having anxiety walking the entire way home. My drills made it a point to make a good impression at my first unit so I didnt wanna chance getting fucked up for this by telling any government authority or whatever. I just dont know whens the time to ask for help after being told to stop being a bitch and embracing the suck for so long
[ggnyeup] (score 1, diepte 2 OP) Nike running shoes an changing fox rivers with socks work wonders an I also have alot of calus built up so
[ggoys67] (score 1, diepte 3 OP) Well not me im like 5’8 so I wouldnt fit in. I took out a lot of stuff that I got issued at 30th and dumped them on the side of the road to save weight and tossed my personal bag too
[ggngvci] (score 1, diepte 1 OP) Yeah its ok man I probably wouldnt have accepted it anyway thank you
[ggnhrn4] (score 1, diepte 1 OP) Yea man just check my reddit history posts
[ggnyqaw] (score 1, diepte 1 OP) w t f
[ggnyhe7] (score 1, diepte 1 OP) Yeah it was bad this morning like swelling. But I also am native of Hawai’i so genes give me islander feet have a lot of calus built up
[ggnyk58] (score 1, diepte 1 OP) Idk man been told to not be a bitch so i didnt bitch or cried about it
[ggnz2oz] (score 1, diepte 3 OP) Yea I get it now just hard to ask for help or judge when I need help when it comes to this stuff.  I still have the mindset of being in OSUT thinking I can just toughen shit out an embrace the suck but thank you
[ggnzodi] (score 1, diepte 5 OP) Yea im 18  so I left my wallet in the plane no card no cac no nothing. I didnt have any money neither did I have the urge to ask for any. Only thing I couldve really done was walk it was already like 11pm so a lot of places were closed anyway couldnt go to anyone
[ggo6dod] (score 1, diepte 7 OP) Def agree now that its all said n done but no wasnt given any numbers to call. I know people are supposed to get orders and stuff but all they gave me was a paper sealed in a sheet protector saying to report to this yada yada place before 00:00 something something on this date so yeah
[ggo6jp4] (score 1, diepte 8) Dude ur full of shit lmao. They don’t let you leave that place without a thousand checks and places to call. Good luck
[ggobq4u] (score 1, diepte 9 OP) Before we even got to gold phase we had a lot of papers given out but none where orders the last day we got just the unit to report to no numbers like seriously lol just the units number no sponsor or tl nothing
[ggoz52a] (score 1, diepte 2 OP) PM sent man
[ggnk7g4] (score -1, diepte 0) My wife’s feet look the same. Yum.

=== THREAD n0hdyf ===
SUBREDDIT: r/hiking
DATUM: 2021-04-28  SCORE: 773  REACTIES: 40
TITEL: Sweet gel insoles
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gw6vr83] (score 74, diepte 0) r/forbiddensnacks
[gw77cqh] (score 73, diepte 0) The r/Ultralight crowd uses sugar free gummy bears.
[gw7wxm0] (score 35, diepte 0) You can tell this is fake because they are wearing cotton socks.
[gw7v5v6] (score 30, diepte 0) Peach Rings for those pesky bunions and  blisters.
[gw7984j] (score 19, diepte 1) Bahahaha. Gotta trim that weight by any means.
[gw7a72b] (score 16, diepte 2) But if you know that you're going to be having the sugar free shits every couple hours doesn't that mean you have to pack a bunch of tp and a portable spade like The Deuce? Surely that will add too much weight!
[gw7zgkx] (score 15, diepte 3) Yeah, but frequent violent diarrhea will result in losing a bunch of weight! It's just a matter of short vs long term ultralight!
[gw72l1e] (score 14, diepte 0) I think I saw this on 5 Minute Crafts on YouTube.
[gw7232k] (score 13, diepte 1) Nope
[gw7aojj] (score 13, diepte 0) "Grandpa why do the sweets smell like feet?"

"Funny story, i was hiking 200 miles from Kathmandu..."
[gw7zwcu] (score 13, diepte 1) I was going to say I am more disturbed by the Hanes socks than the idea of eating bears out of your shoes.
[gw6uetu] (score 9, diepte 0) This gave me a good laugh, thank you :)
[gw7hhc1] (score 7, diepte 0) This post is cursed.
[gw8hq8o] (score 7, diepte 0) r/shittylifeprotips
[gw8vo9o] (score 6, diepte 1) r/HikerTrashMeals
[gw7ila0] (score 6, diepte 2) Awesome! Thanks
[gw7vl0m] (score 6, diepte 0) Step 4: Get eaten by bear.
[gw6y7m5] (score 5, diepte 0) cheesy gummy.
[gw7isrl] (score 5, diepte 0) That's how you get ants!
[gw7tgzd] (score 5, diepte 0) for an added bonus, you use weed gummy bears
[gw8migq] (score 5, diepte 0) Feet hurt? Just grin and bear it.
[gw7ccmb] (score 4, diepte 0) TIHI.
[gw6l4bq] (score 3, diepte 0) U can eat em after they wear out.
[gwaqrg8] (score 3, diepte 3) Cotton socks are overwhelmingly awful for hiking, they hold moisture and sweat like a towel and contribute to blisters and trench foot because they don't wick moisture and take forever to dry. As off as it sounds, even in warm environments, wool is the best option. Most people prefer a Merino type of wool for lack of itchiness. Darn Tough, Smart Wool, etc. Available in a huge variety of thickness and length and cushion.
[gw7znpt] (score 3, diepte 0) Reminds me of the scene at the end of Ferris Bullet's Day Off when the principal is sitting on the school bus and the girl he's sitting next to pulls out a warm gummy bear from her pocket and offers it to him
[gw6x844] (score 2, diepte 0) They don’t melt or get all sticky?
[gw6y6xc] (score 2, diepte 0) Made my day 😂 thank you!
[gw6zroy] (score 2, diepte 0) r/survival
[gw9zqcp] (score 2, diepte 2) Wait I wear Hanes everywhere. Are there more comfortable socks?
[gwai7n4] (score 2, diepte 3) Oh there's a whole wide world of better socks out there!
[gw8zwyz] (score 2, diepte 1) Maybe you just need a different color; they have varying density, like Superfeet insoles.
[gw9sycu] (score 2, diepte 0) If those are Haribo brand they'll last a lifetime.
[gwag85r] (score 1, diepte 3) Darn Tough.
[gw8024v] (score 1, diepte 0) Mmmm vodka soaked gummy bears, sub the vodka for foot sweat
[gw81alw] (score 1, diepte 0) Sweet and tangy.
[gw8sf6l] (score 1, diepte 0) 😂😂😂
[gw953ll] (score 1, diepte 0) Also for a real treat,  add skittles to your trail mix with m&m's.
[gw9gm8t] (score 1, diepte 0) I mean depending on how clean it is
[gw9vrph] (score 1, diepte 0) Also attract every real bear within a mile...
[gw6ka61] (score -1, diepte 0) I see you've posted an image.  Thanks for your contribution!

*Did you included the* ***required*** *title information?*  **[Your text.] [Most Specific place], [Specific place], [General place], [COUNTRY].**  
      
If you didn't include this information, please delete your post and resubmit it.  **Your post will be removed without warning if it does not follow this rule!**


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/hiking) if you have any questions or concerns.*

=== THREAD 1vf2lks ===
SUBREDDIT: r/Disneyland
DATUM: 2026-08-04  SCORE: 10  REACTIES: 40
TITEL: DCA hurts my feet more
POST (source_id=post):
I thought this phenomena happened because I would usually go to DCA on day 2 so my feet would be more tired from a day in Disneyland. Until this weekend.

This trip I did 2 full days in Disneyland, 1 day in DCA, and 1 last day hopping between the two. 

My feet surprisingly were not as tired on my last day as they were waiting in lines for DCA rides. Like feet hurting so bad I needed to lean on anything because my feet could not support my weight any longer.

I feel like the ground over there is just so much harder and kills my feet faster than standing and walking in Disneyland.

Thoughts? Observations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p1louu6] (score 115, diepte 0) Maybe it’s because you spent 4 straight days at the parks
[p1lphzf] (score 51, diepte 0) Disneyland side has a lot more pavers whereas DCA is a lot of concrete. Not sure if that would really make a lot of difference but its worth noting.
[p1lpsvw] (score 38, diepte 0) I feel like it’s a lot more spread out. So you’re probably walking a lot more in between rides. If you ride guardians it’s so out of the way from everything else.
[p1lqk7s] (score 30, diepte 1) Part of DL is covered in asphalt (Main St to the castle).  Which is gentler to walk on than concrete.  Then there are the pavers you mention spread around the park.  So yeah overall it’s better for walking, and some stuff is closer together.
[p1lvu6o] (score 22, diepte 1) DCA is also not as flat.
[p1m9xrc] (score 19, diepte 1) Not helped by the Cars/Avengers Campus connection being closed due to construction.
[p1lthfr] (score 17, diepte 0) Have a second pair of shoes to switch into halfway through the day.

It makes all the difference.
[p1nrox4] (score 13, diepte 1) They went to DCA on the 3rd day and it hurt less on the 4th day which was hopping between both parks.
[p1m5zm2] (score 13, diepte 0) I've had less issues since switching to Hokas and I bring extra socks with me to change into every few hours. 

But I don't think DCA is the problem. I don't know how active you are regularly but most people don't do Disney miles every day of the week and that's what shreds up their feet and muscles those first few days. 

I'm on my feet all day for work so I know what phenomenon you're talking about. And it happens because your body is adjusting. 

Like after taking a few days off, the first-third day are my body getting more and more worn out because we haven't done this level of activity in a while, but by day four and five Im in a groove. My body is used to it and it's not as painful as the first few days.

So yeah it's not some mystical difference in flooring, it's just muscle stuff.
[p1m4927] (score 11, diepte 1) And if you can't afford the space to carry a second pair of shoes, frequent sock changes are a good alternative. I always bring at least two extra pairs of socks and a ziplock to hold the dirty ones.
[p1mawp2] (score 6, diepte 0) My guess is that this is a combination of longer waits and higher distances between attractions at DCA vs. Disneyland.

I noticed that this past trip, when I could get LLs for Guardians and America Soarin' (which I like a lot more than World Soarin'), I spent more time at DCA than normal. It feels to me like there aren't enough worthwhile attractions in the middle of the park, as everything I personally care about and do regularly is jammed at one end of the park or other except Cars Land. There are also paths like the one next to Mermaid that I have to remind myself not to take because it will make my walk longer for no reason in most cases. There are also more attractions at DCA that make you exit an attraction by immediately climbing a set of stairs, something that I find really annoying. All of this can make DCA more frustrating to navigate to me compared to DL IMO.
[p1lq591] (score 5, diepte 0) You might have had a point (although a small one) many years ago when Disneyland still had "slurry coat" covering asphalt for vast section of the park.  That's simply no longer the case and is now almost entirely covered in concrete or paving brick pretty much the same as California Adventure.

Slurry coat covered asphalt did in fact give slightly, very, very slightly.  Not so much it would matter if you fell face first on it, but you could, if you were paying attention, notice the difference when walking with hard soled shoes.

I can't say for certain what to attribute your feeling to, but I will say that if a mind is occupied with other sensation and paying attention to other things, pain can be perceived to be less.  Meanwhile, just standing in line, yeah, much less other stimulation there so it's easier to be annoyed by the exact same pain you may have otherwise forgiven while distracted.
[p1lr66f] (score 5, diepte 0) Our feet our so tired from DCA, but I think it’s because everything is so spread out.
[p1uu7ui] (score 3, diepte 1 OP) That’s what I thought too! But day 4 hopping from DCA to DL was not nearly as tiresome as spending the whole day in DCA
[p1lxaws] (score 3, diepte 1) This could make sense. The foam could be fatiguing and/or sweat/moisture build-up.
[p1nqzpv] (score 3, diepte 0) DCA is not designed the same way Disneyland is. Disneyland is a hub and spoke shape. DCA is like a strange figure eight, or it was when it opened, like half of a Disneyland in a way. That's changed but the effects of that change, on walking, on disability, on orienting. It's not a bad park, but it doesn't spread out neatly from one point like Disneyland does and I feel like that has an impact on the experience for sure, if not a huge one.
[p1rlj38] (score 2, diepte 1) Hoka
[p1lz4fe] (score 2, diepte 0) Buy a cane chair. But also make sure you have their FAQ on cane chairs ready to go on your phone in case you get the security guy that thinks they are against the rules. It’s about 1/4 of them it seems.
[p1mk62v] (score 2, diepte 2) A cane that folds out into a seat.
[p1m2132] (score 2, diepte 0) Maybe the ground makes a difference but I feel like a great fitting show makes all the difference. My feet used to hurt too but I invested in shoes that worked with my feet type. My feet have never hurt since and I frequent DCA more than Disneyland.
[p1uvmsk] (score 2, diepte 2) This is what I was about to say - what hurts my feet more is standing around vs. walking!
[p1rt0sq] (score 2, diepte 2) Also Midway Mania, RSR, Sky School, and half of the riders on Incredicoaster. And while it isn't stairs, you also go up a long ramp to exit Soarin'.

It's not even that many rides, I realize, but it's all of the rides that I do regularly. I'm sure lots of people don't notice and/or don't give it a second thought, but it irrationally bothers me. 

I also get disproportionately assigned the upstairs queue for Guardians and that irrationally irritates me too.
[p1nmrwp] (score 2, diepte 0) I have no idea whether it's true, but I've read that Disneyland has special asphalt with rubber mixed into it that makes it softer on the feet. Or it could just be that asphalt in general is a little easier to walk on than straight concrete. Plus DCA seems (at least to me) to have more walking between attractions and fewer places to sit. I never noticed it before because I always have Disneyland as my first (and last) park, too. When I went a few weeks ago we only had two days so we did DCA first day and Disneyland second day, and I got blisters in DCA (I must've put my socks back on too soon after Grizzly). Even with blisters my feet didn't hurt as much the second day.
[p1nvpqv] (score 2, diepte 0) This is a real thing. Concrete Vs asphalt, the difference is real.  I have back issues and now had to use a scooter. I never thought I would have to do this. But I just cant walk the park anymore.
[p23tz3k] (score 2, diepte 0) I think it's from standing still. My feet hurt more on days when I'm standing still for long periods of time than they do when I'm walking.
[p1loamt] (score 1, diepte 0) Hello! Your post has been removed because it looks like you’re asking for advice or have a question about the parks. Take a moment to read our FAQ and any pinned posts. If you have further questions you may ask in the weekly questions/advice thread or visit /r/DisneyPlanning.
#**If you believe that this is an error, **please wait 24 hours before messaging the mods**. This has been placed in the modqueue and we are on the subreddit multiple times a day to double check submissions.
Thank you!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Disneyland) if you have any questions or concerns.*
[p1mbidn] (score 1, diepte 1) What is a cane chair?
[p1s44ev] (score 1, diepte 2) I get really sore feet when standing in line due to plantar fasciitis. A cane chair helps immensely.
[p1uup5w] (score 1, diepte 1 OP) I recently switched to barefoot style sneakers. I wore shoes from Splay and I think they held up really well! I think it really comes down to DCA having fewer rides and longer lines that don’t move as quickly as the rides in DCA so all that standing still kills my feet
[p1rday8] (score 1, diepte 1) I guess you do climb stairs when you exit Grizzly River and Incredicoaster. What else?
[p1ng3mv] (score 1, diepte 0) Adidas Ultraboost all day
[p1ofxky] (score 1, diepte 0) I have sandals that have good arch support and switch to them in the PM. My sneakers are lightweight with good arch support. I can be on my feet all day with no planters fasciitis pain.
[p1ooxik] (score 1, diepte 0) support socks. 
also daily walks can help you acclimate
[p1oxl9d] (score 1, diepte 0) So, if I read this correctly, this time you did 2 days at Disneyland before California Adventure, whereas you would usually do 1? And you're wondering why you were more tired this time? I'd say it's the additional day at Disneyland before California Adventure. I feel like I must be missing something.
[p1uto1v] (score 1, diepte 1 OP) I thought doing the 2 days at DL before DCA is why my feet were so tired on day 3 at DCA. But when I did day 4 hopping between the two parks with more time spent at DL my feet were definitely not as tired as day 3. Could also be that my body was acclimated to all of the standing and walking by then. But even day 2 in DL was not as tiresome as the day in DCA
[p1p1duv] (score 1, diepte 0) Orthotic insoles from a podiatrist have saved my life. FWIW I am 28 and normal weight but my feet and ankle just don’t cooperate naturally
[p1p5vpa] (score 1, diepte 0) Seems to me dca is more spread out and I do more walking there. But I could be wrong.  Kinda hard to check as we normally go to both parks in the same day so I can’t really check my steps.
[p1pmyyr] (score 1, diepte 0) I switch my shoes halfway through the day and take an hour in the hotel and my feet have all but stopped hurting. The standing gets me more than the walking.
[p1rcjgf] (score 1, diepte 0) DCA always means more walking since there is no hub. You have to go all the way around the park so many times. I have to manage my walking in DCA, whereas I don’t in DL.
[p1sf7sr] (score 1, diepte 0) I find my feet hurt more from standing in lines stationary for extended periods of time than they do from getting massive step totals but being on the move more often than not. Perhaps it has to do with waiting in the lines at DCA?
[p1lxeha] (score 0, diepte 1) Vomero Plus would be better.
[p1lrfi5] (score -3, diepte 0) Nike Pegasus running shoes, you’re welcome  
![gif](giphy|dmxDxaAg1Wb6w)

