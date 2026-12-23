# Label-batch batch_0352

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
Schrijf het resultaat naar `batch_0352.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: va3txr, uvawn4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD va3txr ===
SUBREDDIT: r/walmart
DATUM: 2022-06-11  SCORE: 8  REACTIES: 35
TITEL: Did anyone else experience excruciating foot & ankle pain the first few weeks of working stocking?
POST (source_id=post):
I'm working as an overnight stocker starting at 32 hours a week. 

I'm on week 2, and ive already had to call out once last week and once this week. The pain is legitimately so severe that I wasn't even able to walk back to the break room for lunch yesterday. I had to CRAWL in front of my coworkers 😂 it was humiliating. 

My heels and feet are still hurting extremely bad, and feel bruised and stabby, so I'm wondering if this is like a normal thing for starting here or if maybe I fractured my ankle or something 😂.

**Edit to add: I was wearing Hoka sneakers with arch support and some $60 insoles that you get from those foot scanner things, the issue wasn't footwear as far as I believe.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ic04iw5] (score 8, diepte 0) See a doctor when possible, because that sounds like what I have, plantar fasciitis. It's basically fucked up tendons connecting your heel to the ball of your foot along the arch. It's painful as hell and if left untreated, can cause back and hip pain. I use compression socks and orthopedic shoes which help the pain a lot, but I still feel it when I get home. But a doctor will know for sure and can offer additional treatments for it.
[ic050i4] (score 4, diepte 0) Mine started when I transferred to OGP. I have plantar fasciitis, Achilles tendinitis, and arthritis now and it’s excruciating. My doctor suggested a list of shoes and I chose Asics and put dr scholls stabilizing inserts in and even though it still hurts pretty bad, I can actually walk now.
[ic0eex2] (score 4, diepte 0) If your feet hurt while working, its your shoes. You are walking a couple miles a night on concrete and shitty shoes from Walmart ain't gonna cut it. Get your ass to a real running store and spend some money on a good pair of running shoes. Depending on how they feel on YOUR FEET, you could be wearing Hoka, Nike, New Balance, etc. and no they are not cheap. Bite the bullet since you only get one pair of feet in a lifetime.

Plantar fasciitis is when your feet hurt like hell when initially getting out of bed since your tendons that re-healed while sleeping tear when standing up. If you've got that problem, [sleeping in one of these helps.](https://www.walmart.com/ip/Equate-Plantar-Fasciitis-Adjustable-Stabilizer-Boot-One-Size/236709216)
[ic03pws] (score 3, diepte 0) My feet hurt but my back pain usually gets me first. You should get some shoes with good support. Also lidocaine spray really helps. I like the one in pharmacy called “stop pain”. But I think if you’re in this much pain you should really go to a doctor. Also try stretching before and throughout your shift if you can. This really helps. Hope you feel better
[ic0j7b7] (score 3, diepte 1) Much better off getting a $50 pair of New Balance from Kohls
[ic130wk] (score 2, diepte 2) Tried $60 sketchers made it worse.. 

The 20$ Walmart shoes does wat i need.. if not broken not going to try an fix it
[ic0fmi1] (score 2, diepte 1 OP) I was wearing brand new $130 Hoka sneakers with $60 insoles that I got from the foot scanning machine 😅
[ic0ssdt] (score 2, diepte 5) Same here. I must have bought 10 pairs of shoes before I found ones that worked for me. I tried different brands, various insoles and types (work, hiking, running, athletic) and found that only certain types of Sketchers work for me. Even if I wear another brand for 1 day my feet hurt at the end of my shift 😫.
[ic1i3t8] (score 2, diepte 2) Everyone's feet are different. Did you pick the Hoka shoes just because someone told you to buy Hoka, or did you select your shoe model based upon whether you are a supinator or a overpronator? If you don't overpronate, and you bought stability shoes for example, your feet are going to hurt like hell after a few hours because they will change your natural gait.
[ic0vyjd] (score 2, diepte 1 OP) no clue what you mean, but sounds like you're trying to be funny, so ha? Ha?
[ic03vn4] (score 1, diepte 0) Yep had soft feet when i started.

$16 Walmart brand shoes n $10 insoles fixed it til feet got tough enough i didn't need insoles anymore
[ic15xaj] (score 1, diepte 3) Sketchers are for kids tho

New Balance are for adults
[ic1b6w8] (score 1, diepte 4) if not broken not going to try an fix it..
[ic4mvvi] (score 1, diepte 1) Yes agreed sounds like plantar fasciitis.  Couple quick things that help put foot/toes on a step then stretch out the tendon.   Get a one liter bottle and fill with water and freeze thoroughly, then roll that along foot/tendon.  Mornings are the worst when you first get up, important to stretch the tendon.   I would see  podiatrist (foot doctor) first.
[ic0hwkd] (score 1, diepte 1 OP) I have Hoka shoes and insoles I got from a foot scan recommendation thingy
[ic0hz5k] (score 1, diepte 2) Might be best to try out better ones. Go to a shoe store and try some on, for me it made an instant difference before I even purchased them
[ic0i8op] (score 1, diepte 3 OP) They were the best shoes in the store, according to the store worker, and when I tried them on, they felt great. After walking 8hrs in them, they killed me. I am assuming the problem isn't in the shoes, it's in my feet
[ic0jfvl] (score 1, diepte 4) I've had to buy two pairs of brand new shoes before I found some that didn't kill my feet. Even bought a pair that was recommended by my friend who worked there longer than I did and they didn't work. Wore a pair that my sister gave me that she claimed were great and I was still walking crippled afterwards. Eventually I started wearing some beat up shoes that an old friend of mine let me wear and finally felt some relief. It's definitely the shoes
[ic45zyo] (score 1, diepte 2) Came here to recommend Hoka too. I work in healthcare, legit no back or leg pains.
[ic4b7th] (score 1, diepte 3 OP) yeah, they didn't work for me for some reason
[ic0howh] (score 1, diepte 0) Oh god yes. It was terrible, I couldn't walk straight at all for the first couple of months, each step was like smacking the side of a bed frame with my pinky toe. It's very important to get good shoes
[ic0khup] (score 1, diepte 0) Buy the best shoes for hard concrete floors!
[ic0rwoh] (score 1, diepte 0) 🙋‍♀️ I had horrible foot pain when I worked as an ON TL. My feet were throbbing after my 4 day rotation, all I could do is lay on my sofa for 1 day. My problem is arthritis though. I have it in both my feet. What helped me was the Tommie Copper sport compression socks from sporting goods, sketchers shoes, and loosing 30lbs.
[ic0s062] (score 1, diepte 0) Yes
[ic1xi2o] (score 1, diepte 1) It’s pussyitis, don’t ruin an old joke with your shitty version.
[ic8y2fi] (score 1, diepte 2) Oh My bad man. Didn't realize the swear cop was on duty. The funny part is that my feet and ankles hurt like hell for a month when I started here. Sorry for trying  to bust your balls a Lil buddy.
[ic0vr14] (score 1, diepte 0) Try the Dr Scholl's little kiosk at Walmart. Literally changed my life getting that orthotic for flat feet
[ic10soy] (score 1, diepte 0) Mine was gone after a few days but I had worked retail for years prior and had taken a gap in a different industy
[ic1395b] (score 1, diepte 0) My first 2 weeks were excruciating. After the 2nd week I decided that the next week I worked I was going to use my first paycheck on something from the Dr Scholls machine, but the start of the 3rd week I had no more pain and saved the $50.
[ic1xqfo] (score 1, diepte 0) Everyone’s saying shoes which could definitely be it but…

Are you overweight?

Do you often carry and or lift heavy objects?

Do you do much walking?

Being overweight can cause problems and any significant change in daily routine will cause problems. On top of that do as others have suggested and seek medical advice from a doctor.

I personally wear shoes that everyone seems to speak against; Converse sneakers. Everyone’s different.
[ic1ykhb] (score 1, diepte 1 OP) Yeah, I'm morbidly obese and I was sedentary for 5 years before randomly deciding to start working as an overnight stocker. I had no idea it was going to be so much walking, I thought people just put things on shelves. 😂
[ic1ypyg] (score 1, diepte 2) That’s likely your problem it was hell for me too early on. It feels like your heel has shattered but it does go away with time. Think after a month I was fine.
[ic33yk5] (score 1, diepte 0) my feet hurt alot at the beginning even with good shoes and supports. Eventually it calms down some but there is still soreness. its possible your new footwear is taking some adjusting time to get used to. its also possible your shoe and support choices could be wrong for your stride and causing excessive motions you are not used to doing. Add in you are walking more in a night then you probably did for months before this and it adds up quick. I have tried numerous shoes and have leaned to HOKA ONE and BROOKS. My best setup now is Brooks Adrenaline 2022 gts extra wide with some scholls inserts. Pain almost completely gone.  
Stabby pain sounds like tendonitis
[ic03pam] (score -1, diepte 0) Ya cause u work at Walmart .. soo much pain everysday🤣😅
[ic0tza9] (score -3, diepte 0) It might just be a symptom of “vagitosis”…..very common amongst newbs…

=== THREAD uvawn4 ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-05-22  SCORE: 89  REACTIES: 35
TITEL: Stop bribing the work force with candy and crap. Do you think we can afford oncologists? Just buy us those feet vibrating things that are in the mall if you want to make a difference in retention and building moral with the help.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i9k90f1] (score 24, diepte 0) If we’re requesting things that vibrate, I have some suggestions…..
[i9konf2] (score 20, diepte 3) That's ironic as fuck for a company with a fetish against earbuds lol
[i9ka1da] (score 17, diepte 1) You guys get AirPods and $50 gift cards?
[i9k9x8n] (score 12, diepte 0) They bribe us with AirPods, $50 gift cards, and a bunch of other electronics
[i9k97pe] (score 11, diepte 0 OP) Giggity
[i9kef3e] (score 11, diepte 1) This has got to be a sly reference to a 5-finger discount, because the rest of us most definitely aren't getting any of those things.
[i9l67yh] (score 6, diepte 0) I’m thinking something a bit less extravagant, perhaps fans at the stations, water coolers that are cleaned occasionally, electrolyte solution packets readily available…
[i9kem4r] (score 5, diepte 1) Damn, and I thought them moving away from almost expired chips and candy and going for soft pretzels was a step up. My facility doesn’t do shit.
[i9kbo12] (score 5, diepte 0) Yeah I second this why not do something nice like provide us with icy hot and body massagers now that would motivate me to work harder lol 😝
[i9kuk8i] (score 5, diepte 0) I saw a sign at one advertising "the wellness zone now has massage balls". Boy, if that facility had any dyslexic people, that sign could be taken very differently.
[i9llami] (score 5, diepte 0) Sales have slowed down, they want to get rid of people, so low morale is their friend
[i9kgb7d] (score 4, diepte 0) Those massaging chairs and hydro massage capsules would be amazing. Can you imagine the line to get 5 minutes in either during breaks. The peeps would take a bit of UPT while others are working just for a few minutes, and many would do the same after clocking out after their shift. I know I would.
[i9l89bx] (score 4, diepte 0) Who said they care about retention and morale?
[i9kcpl9] (score 3, diepte 2) Yes, sometimes just swagbucks, but most of the time air pods and gift cards
[i9kg54k] (score 3, diepte 3) Just what it sounded like. :P

Is it a contest or raffle or something? I can't remember the last time our FC did something other than a couple swagbucks for dressing up or stow contests.  


Edit: First week I was at my FC, they had bundt cakes to celebrate an anniversary. Second week a manager bought pizza for everyone that helped at the dock. Set my expectations a bit too high...
[i9kemat] (score 2, diepte 2) Are you suggesting we are stealing those things lmao our warehouse literally does this every month
[i9khshj] (score 2, diepte 4) Contests for best rates for the month and amount of packages processed

We often get jimmy Johns sandwiches, pastries, food trucks every month as well. (Everyone gets food) It’s been this way for over 3 years
[i9krk3a] (score 2, diepte 1) Is there not Biofreeze in your med kits?
[i9kw21m] (score 2, diepte 3) I (Safety) don't restrict my AA to "just injuries" for Biofreeze.
[i9l1221] (score 2, diepte 5) "Real Time Pain Relief cream" is better than BioFreeze
[i9lgqkp] (score 2, diepte 6) Thank you for the recommendation!!!
[i9mshc1] (score 2, diepte 0) Apparently (according to our site) Managers are no longer allowed incentivize good rates or any successes with any sort of prize. Apparently that’s no longer allowed due to the PR nightmare that happened during Easter at that one other site…
[i9o0jlp] (score 2, diepte 1) This is correct, nor are we allowed to incentivize UPT use or attendance. That doesn’t mean you don’t have to make rate or you won’t lose your job if you go negative. But we’re not allowed to use those as prize standards
[i9k6zwz] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[i9ocikv] (score 1, diepte 1) That would help with stress at least.
[i9ll4r1] (score 1, diepte 4) Lol uh, we get candy and shit multiple times a month at nine, sometimes popcorn and chips, catered meals for Easter, Thanksgiving, and Christmas
[i9l89cy] (score 1, diepte 2) They got us soft pretzels once, then proceeded to leave the boxes said pretzels in the break rooms for 4 days. Turned those pretzels into murder weapons
[i9kvblv] (score 1, diepte 2) They don’t give those to us at my fc unless we have suffered an injury, I’ve tried asking for some but they asked if I was injured and I said no just sore and they meaning safety said it was for injures only
[i9kw6ma] (score 1, diepte 4) I wish I worked at your location 😞
[i9nskvn] (score 1, diepte 1) You guys don't have fans???
[i9onom6] (score 1, diepte 2) Last summer, many of the pack stations had small, 2-speed clip-on fans. Over winter, many disappeared. Now we’re headed back into summer, many AAs carry their own USB fans, but it would be nice if the employer provided some to make the work area bearable. 

Side note: a couple of weeks ago a vest was walking around with a laptop asking about what could be done to make summer more bearable at the pack stations. We had a nice conversation about fans, making sure stations have either Kleenex or paper towels (to wipe down sweaty faces), and making electrolyte solution available. Since then, most of our pack stations have a roll of paper towels in the PS tote along with the surface wipes, hand sanitizer, and extra tape rolls.
[i9oco49] (score 1, diepte 1) I am pushing for that at mine right now.
[i9rs6fd] (score 1, diepte 2) Yeah it’s honestly kinda dumb… like before if you didn’t use UPT in a month they gave you swag bucks. Now there’s really no other way to reward any sort of god work. (I know it’s a job and all, but just saying, recognition is always good no matter what.)
[i9kqssm] (score 0, diepte 0) We don’t get anything for high rates, no catering nothing. Just yelled at constantly for our ToT 😂

