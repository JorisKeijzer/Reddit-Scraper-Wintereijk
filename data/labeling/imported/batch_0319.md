# Label-batch batch_0319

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
Schrijf het resultaat naar `batch_0319.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1wj7ilv, 12r53vx, 164laka, 3zrl0r).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1wj7ilv ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-09-17  SCORE: 6  REACTIES: 39
TITEL: Is AmazonFC a way of getting your foot in the door?
POST (source_id=post):
Trying to keep this brief because I tend to over explain.  I, like many, was laid off this year.  I'm in my mid 30s with an MBA and a lot of corporate experience.  Been doing contract work since February but having trouble landing a "permanent" position (what job is really permanent anymore?).

A number of years ago, I was laid off from a defense contractor and wanted to do something totally different.  Sort of had a 1/3 life crisis and opened an arcade bar.  While I was waiting for construction to finish I got a job at an Amazon FC because it had been many years since I'd worked on my feet all day and I wanted to challenge myself and needed something to occupy my time.  The guy who did my groups' training eventually bugged me enough about taking advantage of the tuition reimbursement program that I admitted that I had a masters.  He immediately said that they couldn't have me picking and he started trying to take me to talk to someone about getting me in a different role.

  
So... I've gotten a lot of interviews but no concrete offers.  Some companies have told me to apply to a particular position but I get auto rejected.  Would it be totally crazy to work at an FC again with the hopes that my education and work history might get someone's attention?  The problem seems to be getting in front of the right people and this might be a way to get in front of someone.

  
Appreciate any advice in advance and I'm prepared to get roasted for this being unrelatable!

Oh, and that arcade bar had to be shut down.  The inflation following covid made it untenable.  So that isn't a source of income or anything.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pagfs4v] (score 25, diepte 0) Nope. We just pack boxes here. Would you like fries with that today?
[pagibe8] (score 18, diepte 0) Why not just apply to be an area manager?
[pagjord] (score 10, diepte 0) In your case you're better off applying externally for an AM or OM position. You already have a leg up the college graduates they usually hire. They also love ex military, I imagine defense work is also attractive to them. If anything, trying to get attention internally is just a waste of time.
[pagn5tm] (score 7, diepte 3) So I’m helping a family friend with something like this right now, dudes retired from the military (did logistics for the navy seals during his term) and he’s looking for work in San Diego. Told him to apply to the higher end roles, working 25 years in navy logistics is far more experience than anyone applying for the L5 and L6 roles so he’ll get in no issue. 

I know in my state(nj) we’ve had plenty of military vets in high roles because Amazon does value that experience. Just emphasize your expertise in your resume and apply to as many openings as you can find within your area. 

Don’t waste your time applying for a tier 1 role, sure you’ll get a job but you’re probably very overqualified and should start at the very least as an L4 area manager.
[pagiuj5] (score 6, diepte 1) This. Or some sort of other higher/coeporate role. Apply to some before you become a T1
[pagq3l1] (score 6, diepte 3) Because they don’t want managers that understand the struggle…
[pagyzal] (score 6, diepte 0) A lot of people try to do this and get pissed off when they eventually get it through their head that nobody cares where they come from or their educational background. For the good and bad, I like to view Amazon FC’s as an equalizer of sorts.

It’s not a bad gig to hold you over until you get back into your career though. 

But your train of thought will only lead to years wasted, with poor return even if things worked in your favor. You’d be disgusted by how badly internal hires are lowballed.
[pagi8nf] (score 5, diepte 1 OP) That made me laugh - I figured it would probably be useless but maybe I'll go anyway.  Its a lot less stressful than the other jobs I've done.
[pagkfy1] (score 5, diepte 0) We had plenty of tier ones with bachelors degrees and advanced degrees. I was one of them for a bit (I just studied useless shit in the early 2000s so it's irrelevant for any "real" job). As a manager I had one that was ABD and he was pretty miserable and then a couple of people with masters. I think the notion that some ambassador/trainer finding out you had a degree and deciding you were too good to pick is really really corny. 

Now, to be fair, if you do start as a tier one you will probably move up faster if you keep applying for things. But the culture is also shit. On like my third day I approached some manager to ask them about how promotions worked and express interest in moving up and later that day another manager came up to tell me it "looked bad" for a "tier one to be that forward" and that I shouldn't have brought up a promotion to a manager so early. I guess the one I talked to was so disgusted with me that they ran and told all the other managers I asked? I did end up getting promoted several times but when they opened the t3 apps initially something like 60% of the applicants had at least a bachelors degree, and several hundred in my building were applying for like, 20 open spots.
[pah1lt8] (score 5, diepte 0) If your just coming in as a t1 your masters means nothing you will be packing dildos like everyone else
[pagkvmz] (score 4, diepte 0) Prospective employers do not like to see job gaps on resumes (the old line about how it’s easier to get a job when you have a job). It’s ridiculous for that attitude to exist in today’s economy, with so many people out of work, but it does.

While working at a job like Amazon may not give you much of a boost in getting a white collar job at least it’s better than being completely out of work. And of course you will be making some money. Finally, there might even be some prospective employers who will reward your initiative, though of course you can’t count on that.

One thing to be aware of is that while networking is absolutely essential to job hunting these days, Amazon is not likely to be of much use in that regard. You will have to rely on other sources.
[pagj8qi] (score 3, diepte 1 OP) I have.  Took the assessments and never heard anything back.  Did the Area Manager and Operations Manager assessments, actually.  No feedback, nothing.  I have a strange work history so maybe whatever AI they use doesn't know what to do with me.
[pagl85c] (score 3, diepte 2) Nah they tend to hire ones that are straight out of college for some reason. Why's it like that? Don't ask me but its just based on observation. They are even reluctant to hire someone who has been a warehouse associate who then gets a degree and wants to become a manager.
[pah1cq5] (score 3, diepte 0) I wouldn't recommend starting as a t1 if you plan to move up and have an mba. Realistically your degree should open the door to L5 or L6 depending on experience. My recommendation would be either keep applying to those or if you really want in apply for a L4 position. May I ask if you want to do warehouse or Corp position?
[paiuk9m] (score 3, diepte 0) You seem directionless, you’ll fit right in.
[paggg3g] (score 2, diepte 1) That's funny
[pagol5b] (score 2, diepte 4 OP) Yeah I guess I should just keep applying.  Good advice about tailoring the resume - I haven't been doing that too much so far.  I actually was getting more call-backs without customizing it for each application but specifically for these it would probably be good to emphasize the defense experience and leadership roles.  Thanks!
[pags1n7] (score 2, diepte 5) Yeah no problem, Amazon for some reason prefers the resumes to be one page long so squeeze in what you can and taylor it to the role. That should get you interviews.
[pagv7y3] (score 2, diepte 6 OP) Do you know if they prefer an emphasis on skills with a brief work history or all work history with skills highlighted in that context?  I actually heard that from a recruiter with National Geospatial Intelligence.  They said resumes longer than two pages just get filtered out.  WTF lol.  Seems like a great way to accidentally filter out a LOT of good people.
[pagyzd0] (score 2, diepte 7) They want to know skills and responsibilities you had at jobs, like number of people you managed, and what things you did to improve your work. 

If you take the test and don't get rejected in 48 hours that means you pass, and it is good for 6/9 months before you have to retake it.
[pah0686] (score 2, diepte 7) Emphasize what you did at your previous jobs that improved workflow. Amazon loves numbers, so for example saying you led a project that resulted in 50% improvement in inventory turnover looks better than saying I led a project that improved inventory turnover.
[pah0ks8] (score 2, diepte 8 OP) Heard that from a few recruiters I spoke with as well.  Don't say "managed projects" say "managed 35 projects per year" or whatever else.  This is all really helpful and specific advice and I really appreciate it!
[pagk1wn] (score 2, diepte 1 OP) I appreciate the suggestion and I've applied for both positions and done the assessments.  Just never heard anything back.  No idea if I screwed up in the tests or just was overlooked for a better candidate.  I guess I can just keep applying - seems like there are always reqs out there for them.
[pagmh7s] (score 2, diepte 1 OP) Yeah, luckily I was already doing some AI testing and evaluation on the side with one company and got a contract with another shortly after my layoff so technically I don't have a gap but what you're saying has definitely crossed my mind.  I also agree with the networking thing unfortunately.  Seems to be the only way to actually get eyes on your resume.
[pagzzxb] (score 2, diepte 1 OP) Thanks for the clear answer.  I might do it again to have something to do if my contracts dry up.  I did kind of enjoy it.  There were times where I got into the flow of it and was just sort of on autopilot and then when I was done, I was done.  No company phone or calls outside working hours.  Kinda nice.

Wouldn't have thought about them lowballing internal candidates but I guess it makes sense since they know what you're coming from.
[pah4cw3] (score 2, diepte 2) Ok I would try for corp jobs as they pay better than  warehouse. With IT positions I would be careful as we have been cutting a bunch of jobs in the past year. No point in getting the job just be cut right after 😅
[pageyco] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[paghkpd] (score 1, diepte 0) I usually lead with my right foot when going through the revolving door.
[pagibll] (score 1, diepte 1 OP) Good form lol.
[pagzirg] (score 1, diepte 8 OP) Thank you.  I really appreciate you taking the time to answer my questions.  And I applied for another operations manager position while I was reading and responding on here and it didn't ask me to take the assessment again so I guess thats a good sign.
[pah5mo6] (score 1, diepte 9) Yeah no problem, good luck and hopefully you get interviews. There’s tons of info on how to prep for them online, just google it. Amazon follows the STAR interview method so just get yourself ready for that with 8-16 unique answers ready to go.
[pagmxow] (score 1, diepte 3 OP) Interesting.  I've seen something like that once before when I was just starting college.  Applied to the Geek Squad at Best Buy and when they asked if I had the A+ certification and I said I did and actually taught the course for it at the community college.  That stopped the interview dead.  They specifically wanted people who knew what they were doing to a point but not to the point that they might experiment or go beyond the script.
[paglwfk] (score 1, diepte 1 OP) Good point.  My story really did happen.  I figured it would be unlikely that much would come of this guy wanting to let management know about my education but I asked him to keep it to himself either way.  I've applied for a number of other positions at Amazon but never got any responses.

When I was there, there were definitely people older than me and some that seemed just as experienced.  It was interesting how many reasons people had for being there when I started talking to people before the shift and during lunch.  Some found the work kind of relaxing because you can just go home and not worry about it at the end of a shift.  Some did it seasonally.  Some were doing it on the side to make extra cash for the holidays.  Surely there are plenty of people with educations just like mine there for numerous reasons.  I appreciate the reality check.
[pah37kd] (score 1, diepte 1 OP) I'm not entirely sure I have a preference.  I've done a lot of different jobs but I've spent most of my time as a project manager in an IT organization.  Based on that, corporate probably makes more sense but I've also been a manager and managed teams of people so AM or OM in a warehouse are not out of the realm of what I would be comfortable with.
[pah3ffl] (score 1, diepte 1 OP) I do remember that... picking and seeing the pictures of what you're grabbing.  Saw some interesting product photos despite the fact that the actual products were in nondescript white boxes.  Thank you for bringing that memory back lol
[pakpxpj] (score 1, diepte 1 OP) Kinda funny you say that. My brother got tired of being a kitchen manager and went to work at a jeep dealership. He’s worked at 3 different ones now and said they’re all full of people with strange backgrounds who got tired of them and wanted to try something else. Makes sense Amazon might be the same way.
[pankfyf] (score 1, diepte 0) I know several people who started as tier 1s after being laid off from management and similar positions at other companies during COVID. If you get hired as seasonal, though, you won’t be able to get promoted until you’re converted blue badge.
[pagk8mq] (score 0, diepte 2 OP) Have done.  Never hear anything back.  Thats why I'm wondering if getting in this way might make it easier to get someone's attention.

=== THREAD 12r53vx ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-04-18  SCORE: 7  REACTIES: 39
TITEL: safety shoes
POST (source_id=post):
my year working with amazon is coming up meaning i can get another pair of shoes. i originally had reebok and they hurt like HELL, i traded those in immediately for sketchers and they were fine up till maybe five months. my heel couldn’t last 30 minutes wearing them anymore so i had to buy some insoles. their ok now till the last two hours of shift but i want to know some recommendations on comfy shoes because there’s no worse feeling than feeling ur feet give out on you barely starting a shift

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jgsyi83] (score 11, diepte 0) Timberland Pros
[jgsw2xg] (score 8, diepte 0) I hate those damn shoes. Never had any issues with my raggedy ass Skechers all the years I've been wearing them at Amazon. I have Reeboks, the grey ones with purple side stripes. They're not the most comfy and they're ugly, but I tolerate them during my 4 hour shift. It's hard to recommend since everyone's feet are different. It's frustrating as hell.
[jgtejw4] (score 8, diepte 2) Hey, I'm at a sort center! Our short hours matter, too 😂Clearly, it's no 12 hours, but almost everyone's feet hurt. One girl ended up getting surgery because the shoes messed up her left foot. She's the only one in our now exempt from the "safety shoe" rule.
[jgt8uts] (score 7, diepte 2) >Timberland Pros

yeah timberland's also come in sneakers mine are Day "one safety drive train low composite safety toe timberland pro " make sure you get  them wide even if you don't go with these shoes
[jgtdiv4] (score 5, diepte 0) I only wear boots at this point. Yes, they’re heavier than sneakers. But they do not hurt one bit, after every single pair of sneakers I tried rubbing my toes all night long. Boots usually have really big square toe boxes. 

My favorite brand is Avengers CT Wedge, replace the insert once every two months, I have zero foot pain.
[jgvkyob] (score 4, diepte 1) I have 2 reebok and 1 timerbland pros and the pros are ass and hurt my feet. I stopped wearing them after 1 time because they hurt my feet so badly.
[jgszx3j] (score 4, diepte 0) I've found inserts make the shoe far more comfortable. I don't even notice any foot discomfort
[jgterv9] (score 3, diepte 3) Yea I should have known everyone feet are different and I need to make my feet hurt and get surgery to get exempt 😂
[jgt3f9k] (score 3, diepte 1 OP) i would but hot weather around the corner 😓
[jgtk6h2] (score 3, diepte 0) Get good inserts. Not the ones you get for $10 at Walgreens. 

Either the custom Dr. Scholl's inserts, or something similar from another maker. 

Custom insoles make a world of difference.

Take care of your feet.
[jgtv9zp] (score 3, diepte 0) Skechers & Reebok have been good shoes for me w/Dr. Scholl's inserts but after an 8,10 or 12 shift regardless of shoe your feet are gonna hurt it's just the way it is when you on them hard ass floors.
[jgtx6we] (score 3, diepte 0) Shoe covers
[jmno8ep] (score 3, diepte 0) In my personal opinion Proxon's formal safety shoes excel in both style and protection, making them my top choice for individuals seeking a perfect blend of sophistication and safety in their footwear. With their sleek design and advanced safety features, Proxon sets the standard for premium formal safety shoes in the market.
[jgt70fg] (score 2, diepte 1) Bro 4 hours 🤣 I have the red reeboks and there completely comfortable I work 12 hour shift no problem been working 4 12s and my feet feel good
[jgtvh3i] (score 2, diepte 1) Facts! I get the Dr. Scholl's heavy duty inserts and they really make a difference.
[jgtw4j1] (score 2, diepte 0) Bro I've tried the reebok timberland pro and carhart. Returned em all and rock 20$ walmart shoes they're flat soles which I heard is better for so many steps on the concrete? They're Brahma brand. I still try to wear my amazon shoes (more carharts) sometimes in the early shift in hopes they will "break in" . I really dislike the whole shoe thing online. It took me like a week in between returns . Gl and let us know what you go with.
[jgu34af] (score 2, diepte 0) Dykhmily on Amazon! They're the only shoes I've been able to wear that are comfy. 💕
[jmpr2ma] (score 2, diepte 1 OP) damn r u in marketing
[jgsrz1e] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[jgt8bq6] (score 1, diepte 2) My tim pros are like sneakers
[jgtkivc] (score 1, diepte 1) Those are what i ordered based on the reviews. They really feel like a regular sneeker.
[jgt6dg4] (score 1, diepte 0) I have the timberland pro sneakers.
[jguhjcp] (score 1, diepte 1) New Balance 989v1 tried all the sneaker shoes that were in my size said fuck it and went with some boots never looked back. Also try wide width if you find all pairs you try to be uncomfortable
[jgteijg] (score 1, diepte 0) I have a style of nikes that i perfer, so I bought my own turbo toes and it's been a game changer...Not perfect, but way better than anything I've gotten from zappos.
[jgtgpg3] (score 1, diepte 0) The timberland pro sneakers worked the best out of every other shoe I tried that they give.
[jgtm9t3] (score 1, diepte 0) Keen is quite good but wear then around the house and send them back if they aren't comfortable. It's just finding one that fits comfortably.
[jgtzbss] (score 1, diepte 0) Unless this has changed, I believe the shoe credit resets every calendar year. I’ve heard some warehouses allow a new credit every 6 months? Although, I’m not sure if that is true. I’ve heard that for the 2 pairs a year, the credit resets in July too.
[jgu4ync] (score 1, diepte 0) You get shoes every 6 months
[jgubtii] (score 1, diepte 0) Keens are what my orthopedic surgeon recommends and I haven’t had a problem with them
[jgud2e3] (score 1, diepte 0) I have a pair of reebok. Had to break them in a little to feel comfortable but I love them now
[jgufstj] (score 1, diepte 0) Adidas ultraboost 5.0
[jguqlh4] (score 1, diepte 0) Keen Utility PERIOD
[jguy74d] (score 1, diepte 0) I am on my fifth pair of safety shoes, and these are easily far and away the best of the those I have tried. I'm ship dock and doing 18-20 miles a night wearing these is almost like it was prior to the safety shoe mandate. 

https://www.zappos.com/p/reebok-work-fusion-flexweave-work-eh-comp-toe-blue/product/9518186/color/158
[jgvj767] (score 1, diepte 0) Keen. I have two pairs of Reeboks and they're horrible. 

Keen makes a really comfortable work shoe.
[jgwkay9] (score 1, diepte 0) Sketchers work are my favorite but I also have the Tim Pros. I feel much better at the end of the week if I rotate them instead of the same pair everyday. My new Zappos came up just like a month after I bought a new pair.
[jgt1vyb] (score 0, diepte 0) I have the caterpillar ones and they are great
[jgtszs7] (score 0, diepte 0) I'm pretty sure you can get two pairs of safety shoes per year.

=== THREAD 164laka ===
SUBREDDIT: r/Disneyland
DATUM: 2023-08-29  SCORE: 186  REACTIES: 39
TITEL: 2 days of Disney, almost 30 miles of pain 🫡 My feet and thighs are not happy.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jy8v0zv] (score 56, diepte 0) Disney-Cardio.  Allows us to eat ALL the corn dogs.
[jy8xlp1] (score 19, diepte 0) SMILES per Hour
[jya37xp] (score 16, diepte 1) This is the weigh
[jy8w6w3] (score 15, diepte 1) This is the way a
[jy8qbx7] (score 13, diepte 0) We call it the “death march of fun” 😂
[jy8wpa9] (score 13, diepte 0) Yep. That’s about right. My sister won’t go to the parks with me any more. Yes, my 50something old sister won’t come with me because I walk too many steps.
[jy8zz9a] (score 13, diepte 0) Gold bound anti friction will be your best friend.
[jy9khd5] (score 10, diepte 0) Anti friction stick. Anti blister stick.  Feetures.  Hokas.  That's my first aid kit for Disney.
[jy9dc9f] (score 9, diepte 1) Seems pretty accurate to me for what I have seen. I would guess that this is just the calories burned from movement. 30,000 steps (or about 14 miles) works out to about a little less than 100 calories burned per mile walked which is pretty standard from what I have seen. Obviously, individual bodies will vary in addition to one’s height, weight, and metabolism.
[jyc6537] (score 7, diepte 2) You're not wrong. Some of the meals are a little iffy.  The quick-service restaurants are good for a quick grab & go.  Me - I rarely eat more than two meals when at the parks, and unless I'm with friends/family, I pretty much stick to a specific two: 

Lunch - the Mexican Chicken Caesar from Rancho del Zocalo. It's reasonably priced, and is lite enough to not weigh me down for the rest of my park-hopping.  

Dinner: The Jolly Holiday Combo at the JH Bakery.  A grilled cheese with tomato bisque.  Again, reasonably priced.  The sandwich is tasty, and the soup is piping hot.  Perfect for dunking.  Then I grab a few of the cookies from Marceline's Confectionery for the trip home.
[jybf5yw] (score 5, diepte 0) I feel you... every time me and my daughter go, we walk about 12 miles per day and I wouldn't have it any other way.  We try and maximize our trips every time. We have our January plans ready to and my new shoes waiting for their show in the spot light.
[jyapf9k] (score 4, diepte 0) Steps are most likely correct, distances not.

You don’t take full steps while you’re in a crowd/queue but your device assumes you are. So if it thinks your step is normally 3 ft but you’re talking a lot of 1 ft steps while in queue, your distance is only 1/3 of the total.
[jy8wzvv] (score 3, diepte 0) My kids did this, I was amazed.
[jyaefbk] (score 3, diepte 2) Took me a few times of walking around EPCOT like a cowboy, to learn my lesson.
[jyb8llh] (score 3, diepte 1) I’d like to add Salonpas patches! We used them on our backs and calves (or whatever else was hurting) and it helped reset them so much!
[jyab1ed] (score 3, diepte 0) My mileage from the Star Wars night
I started at 8am
[jyc17ac] (score 3, diepte 1 OP) I have DAS because I'm unable to stand in the sun for more than 10ish minutes without fainting, on top of us buying a Genie+ pass. So I mever waited more than 10 minutes, with the exception of Alice in Wonderland suprisingly (I almost fainted in queue and had to slump over the railing because I was stuck in DAS exit line entry for like 20 minutes... was honestly scary but the only bad part of the trip!)
[jyc1frc] (score 2, diepte 1 OP) Sadly, Disneyland saps away my hunger 😭 I couldnt stomach more than one meal a day. I wish I could enjoy the food there.
[jya6arf] (score 2, diepte 1) That stick saved my thighs BIG TIME when I was at Disney!! Gold Bond is DEFINITELY the way to go!
[jy974pu] (score 2, diepte 0) Wow I did 30k steps the day (only time) I went there on my own. That included Cali Adventure, Disneyland and DT Disney
[jy97x84] (score 2, diepte 0) The price of having fun in the parks. Hope you get some rest now
[jy9fo02] (score 2, diepte 0) Disney walking was my recovery day yesterday, I ran 12 miles on Sunday
[jy9mf96] (score 2, diepte 0) its much easier to do when its not so damn hot . I was struggling on Sunday just kept sitting down in ac areas lol
[jyazd7m] (score 2, diepte 0) This tracks.  I did a week at WDW: 182k steps, 90 miles.
[jyb2lsl] (score 2, diepte 1) Mastery level
[jyciu5f] (score 2, diepte 0) Bring a message gun for when you get to your hotel. Use it on your feet and legs before bed. You will be a lot happier in the morning.
[jyeutrl] (score 2, diepte 1 OP) We were off property! The first day we walked back around 2 because I was ready to pass out, so we wouldve had even more if I hadnt had to rest for like 3 hours. Its probably because we had park hoppers, DAS, and Genie+. We were doing full laps of both parks, lol.
[jy9924i] (score 1, diepte 0) Whatever this thing is that you're wearing, it's not tracking your calories right.  30,000 steps and 1,173 calories? Huh?
[jyaq79s] (score 1, diepte 1) Well yeah, no wearable tech is actually tracking burned calories. It's all just guestimates based on height, weight, steps, heartrate, yadda yadda.
[jyc1pob] (score 1, diepte 1 OP) Its just my phone's Samsung Health, its probably inaccurate in the calorie section because I still have my weight set to when I was a lot heavier.
[jydvoil] (score 1, diepte 2) We run some Deep Blue on our calves and feet when we get into bed each night after a Disney day. If we’re not too tired we even give each other foot massages with it. We’re still sore the next day, but more mobile ready lol
[jy9ody1] (score 1, diepte 0) it wasn’t what your feet wanted but it was what you’re feet needed 😝
[jya42ra] (score 1, diepte 0) But how’s your soul? Probably feeling pretty MAGICAL ✨✨ that’s a lot of steps!
[jya65an] (score 1, diepte 0) It suddenly makes a lot more sense why my feet hurt at the end of the day
[jyacjqq] (score 1, diepte 0) I know your pain. Did 4 days Universal and 4 days Disney…we ended up staying an extra day at the Embassy Suites to rest
[jybkrjo] (score 1, diepte 0) We were there Sunday / Monday, and my step count is almost exactly the same! 💕. So totally worth it.
[jycgqq4] (score 1, diepte 0) I'm going to start swimming again in order to strengthen my stamina
[jycmo67] (score 1, diepte 0) Yep, I get around 25k steps per day when I go. It’s good pain. Went tonight for like 3-4 hours and did 6 miles
[jyd2u54] (score 1, diepte 0) I’m amazed you did this in Disneyland. My highest total I had in Dland was 18k steps… highest total in disneyworld was 38k. Four park challenge day where we started the day in Epcot. 

Disneyland was so small in footprint and with our hotel being on property we just didn’t get the same total of steps in.
[jyfylp9] (score 1, diepte 0) Were you wearing comfortable shoes?
[jyg07ev] (score 1, diepte 1 OP) Crocs, they were 20x better than my tennis shoes!
[jygjbfy] (score 1, diepte 0) Not bad at all! I used to do 20k-25k steps at work at my last job and lost 20lbs in 7 months with no diet changes. I need to start back up on the Disney workout. I thought about going to Disney today to do Toy Story mania and have dinner, but nah, it's too far.
[jyhb4iz] (score 1, diepte 1 OP) What job were you working?? Dang. I both need it and would be miserable haha.
[jyiofxe] (score 1, diepte 2) Bakery manager at a grocery store. Worst job ever, not paid enough. The freezer for my department was on the completely opposite side of the grocery store and everything we stocked and baked came in frozen. I also got fit breaking down shipments. 💪🏻 Disney is a lot more fun than that.
[jyk6hh1] (score 1, diepte 0) Vans in the morning and slides in the evening. Thats the trick
[jyaw6ep] (score -2, diepte 2) I get that, but this isn't even close.

=== THREAD 3zrl0r ===
SUBREDDIT: r/Fitness
DATUM: 2016-01-06  SCORE: 0  REACTIES: 39
TITEL: Where can I do situps in the gym such that my feet don't fly straight up during the exercise?
POST (source_id=post):
Topic title-- aside from a decline bench I'm not sure where I can do it (can't do many decline situps right now). Thanks

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyofmll] (score 9, diepte 0) Do them nowhere. They suck. Do Dragon flags, ab wheel roll out, hanging leg raises, planks, pallof presses
[cyofsvt] (score 9, diepte 0) Unless you're doing them for a very specific reason, like they're required for a PT test you're preparing for, you shouldn't worry about this and worry instead about finding some different, better ab exercises.
[cyol50i] (score 7, diepte 2) Science is opposed to situps. They're inefficient and bad for your back.

http://www.health.harvard.edu/staying-healthy/want-a-stronger-core-skip-the-sit-ups
[cyogf4c] (score 4, diepte 0) Just slap a weight on them.
[cyogi6p] (score 2, diepte 0) There are plenty of other ab moves you can try (as everyone else has noted), but if you really want to do sit ups, try doing them at home with your toes under the couch.  Its a great way to spend ad breaks during TV (mix in some stretching too, can't hurt).
[cyoky9l] (score 2, diepte 1 OP) Hmm OK I might try this, though unfortunately my gym doesn't have a flat wall (has those foam pads which create an uneven surface), but it may still be possible.

Have you found that it works out the same as an ordinary pushup position?
[cyol9fm] (score 2, diepte 2) i have found, in my long life...that there are MANY, MANY muscles that need to get worked in situps.  this is also from ballet and modern dance classes.

this particular exercise will kill you at first, but i think you will find that you're working the muscles right at the top of your pelvis...and maybe just a bit above.

try one of the killer modern dance ab exercises:  sit on your bum, make a "V" with your body...arms either fully out to side away from your body, or in and crossed over your chest.  keep your knees straight (not necessarily locked).  continue breathing.  hold this for 60 seconds by the clock.

do this again, but either tighten the "V", or relax the "V" and let your legs and torso down a bit closer to the ground.  just make sure to keep the legs straight.  breathe.  60 seconds.

do a variation on the "V":  slowly rotate the torso from left to right...while leaving the legs in place.  try for 60 seconds, but probably not, for the first few times.

i have more, if you want them...including one for the Adonis Belt thingies.

EDIT:  also, i should mention that i don't do normal situps, and i DEFINITELY don't do the Bikram yoga situps that we were supposed to do during class.  i have to much respect for my back, after going through 7 years of back pain during my 20s.  AWFUL, and needless.
[cyolu7n] (score 2, diepte 3 OP) Do you have a video of this exercise? It sounds like what my phys ed. teacher used to make us do (keep your legs in air), and it would kill my abs back then, so I'll add that to my regimen.
[cyolzmc] (score 2, diepte 5 OP) It would kill my abs, not my legs really. They were closer to dragon flags than anything else
[cyozxcc] (score 2, diepte 7 OP) Hmm OK so I gave this exercise a go today and I wanted to ask, how long are you supposed to keep your legs in the air, and should I be doing this exercise in sets? I managed to do only 3 sets, lasting 20 seconds each before I felt pooped-- this might also be because I did my ab exercises after my leg ones, which generally leave me exhausted and without any energy.

I didn't keep my legs in a "V" position, though. I kept them straight and right by one another and raised them to about a 45 degree angle and kept them there.
[cyphpnj] (score 2, diepte 11 OP) Ohhh OK, so I did have the right idea originally, except I kept my legs in the air and torso on the ground. Some of these videos are vastly different though, and some definitely look harder than others, so for now I'm just going with this:

https://www.youtube.com/watch?v=aviRfr_y4N4

I just wanted a suggestion for reps/sets that I should aim around so that I'm not way off base with where I start. Thanks again for the help

Also I wanted to ask-- when do you do your ab exercises? Like, on what day? I mainly do strength for leg days once a week and upper body/back two days, and I feel like doing ab exercises after either of these becomes incredibly hard due to a lack of energy. Should I relegate a separate day just for this, or just do it on the same day as cardio or something?
[cyq3x71] (score 2, diepte 12) for the reps, i would try for five sets of three of those sit ups.  i would try to do those as slowly as possible...and be alert for lower back pain.

if you are doing them in slow and controlled motion, then you should be able to avoid lower back pain.

regarding when i do my abs:  i do my full yoga series every single day...and my abs (not counting the abdominal work that the yoga poses require) are after the standing series and before the floor series.

the middle section of my yoga is devoted to stretching in a sitting position, about 6-8 minutes, then flipping over on my back and doing abdominal work...bout 6 minutes total.

mind you, there is abdominal control all through yoga, but that middle section is sort of exclusively for abdominal stuff.

so, i guess the short answer is:  every day.

i wanted to ask about something you wrote earlier.

do you live with other people, so you're not able to do these ab exercises at home either naked or in your underwear...since you don't like to make your clothes sweaty?

if you *DO* have to take others into consideration...try keeping a t-shirt and a pair of shorts handy, and encourage the others in the household to join you in doing the ab exercises...then maybe flipping over to add a few planks, too.

it is sort of like living in an apartment and throwing a party...so you invite your neighbors to the party so they won't complain about the noise.
[cyqdfa6] (score 2, diepte 13 OP) > for the reps, i would try for five sets of three of those sit ups.

I know that comparing myself to others isn't the right thing to do, but I am asking out of curiosity since a lot of these videos show people doing a lot more reps per set-- should I start this small and scale my way up? Because 3 sit ups per set seems very small, no?

Regarding your question, lol, I guess I could do them naked in my room but I generally just do exercise at the gym and not at home. I also hate getting sweaty once I've showered-- I feel gross. As a funny bonus I don't like the idea of being naked, sweaty and grunting in my room, giving my family some bad ideas in the process hahahaha.
[cyr7xiy] (score 2, diepte 14) for reps...just find your own, personal baseline.  do a SINGLE set to exhaustion...just to see how many reps you can do right this moment...today.  then, adjust this number back a bit, because you're going to do THREE sets.

now, as for being naked in your room and sweaty, and sending possible fap signals to your family...how about this?

try breaking your rule about doing exercise at home, and you can *still* shower after you've exercised...just before bed.  the goal is to be doing this every single day.

you say family, so i'm assuming there are siblings, too.  do you guys spend time watching the television at night before you go to bed?  if so, then find that pair of shorts and a t-shirt...and impress everyone during TV-time with your new-found exercise activities.

at the very worst, they'll scoff at you.  ignore them.

at the very best, they'll join you...and get off that couch.

this is a win-win situation, if you'll let it be.
[cyr8vhv] (score 2, diepte 15 OP) > the goal is to be doing this every single day.

I thought that you should allow for *at least* one rest day for muscles to repair in between, no?

I'll see if I can just fit it into my gym routine on a cardio day. I'm just trying hard to fit it in somewhere where I'm not completely exhausted. On leg days, for example, I have absolutely zero energy after I'm done doing leg presses. On upper body days I have a little more energy but I'm still pretty wasted. I like doing just cardio on my cardio days but if I have to compromise I'll see if I can do it then. Only problem is that I wear shorts when doing cardio and leg raises might cause a little social embarassment in the gym, lol.
[cyrmkih] (score 2, diepte 17 OP) > regarding one day for muscle repair: i do yoga and some very specific weight exercises and pushups and situps as my routine. i don't do anything that pushes me so far that i feel as though i have no energy...but i DO gradually increase the level of each of the poses i'm doing...and i do the same for the situps, pushups, and the weight exercises.

I'm not sure if your male/female or if you lift at all, but I was mostly referring to how my muscles feel "fatigued" such that I get DOMS (usually very little once I've been doing them for weeks on end) and general weakness til the muscles are healed in 1-3 days. That's usually what you're supposed to aim for, from what I understand, to strengthen any muscle, given adequate macros and caloric surplus.

I currently wear less-than-optimally fitted shorts (usually very tight and show off my private bits if I'm not careful) because I'm still losing weight and don't want to buy clothes yet, so I'll try to keep some extra sweatpants available for these days, I guess.
[cys3uzr] (score 2, diepte 19 OP) Got it, got it-- thanks a lot for the help, will update this week as I try this out.
[cyol1cl] (score 1, diepte 1 OP) Dragon flags, hanging leg raises and situps are what I'm currently doing while I work on my deadlift form-- why is this sub opposed to situps, though? I thought they were a pretty good exercise for your abs?
[cyolqxs] (score 1, diepte 3 OP) Hmm interesting, I'll try to learn planks then instead of focusing on situps.
[cyolu1j] (score 1, diepte 4) Planks are good because they're intense. They're much better at targeted improvement over traditional crunches/situps, though I still think people think lowly of crunches and what have you due to how easy it is to do them incorrectly.
[cyokzpg] (score 1, diepte 1 OP) What weight do you usually lose? Can 45 pounds do the trick?
[cyolwvx] (score 1, diepte 2) 20lb/10kg per leg sounds like more than enough to stabilize you, but it depends on your strength n body weight. You just need enough to prevent the initial lift of your thighs so you utilize your core more directly.
[cyogz9s] (score 1, diepte 1 OP) Yeah that's actually what I've been doing since I cannot find a single spot in my gym where I can do it, but it sucks getting sweaty when I'm not in gym mode and have gym clothing on.
[cyohyya] (score 1, diepte 0) if there's an open stretch of wall, you could always do them with your butt right up against the wall, and your legs flat on the wall...either in a "V" or together.  do these slowly...no jerking...hands up towards your feet, or arms crossed over your chest.
[cyolxkj] (score 1, diepte 4) i don't...but if your phys ed teacher was killing your legs back in the day...then you were doing it correctly!  just remember to mix it up with slight variations, so that you work a varied group of muscles.

also...slow and steady breathing, and no face-scrunching...just a buddha face...calm.

EDIT:  also, you can start by doing this with your hands on the floor to support your torso if you need to.  just keeping the legs up at various angles to the floor is going to be *quite* enough to work your abs to begin with.
[cyom3ys] (score 1, diepte 6) yeah...the work is going to be done in your abs, but this position is a lot easier if you don't keep your legs straight.

you *will* get some benefit, though, even if you *DO* do the exercise with legs bent at the knee...sort of in a "tuck" position.  you could even start with this position...and slowly work your way out to fully-extended legs.

all of it will kill your abs, until you're used to it...then it will just be uncomfortable.
[cyp0gtx] (score 1, diepte 8) good start.  now you have your baseline.

when i said a "V" position, i was talking about your whole body...when viewed from the side.  you were right to keep your legs straight, but together.

doing this "V" exercise, with your legs in their own separate "V" would be *REALLY* hard.

i would say:  build on what you did today...trying to extend the duration of each of your 3 sets.  then, after that, you can vary the tightness of your body's "V" shape from completely closed (torso against thighs...in the air...just your butt on ground) to really wide open (body almost flat on the ground).  after that, the motion between completely closed and completely open...but maintaining a flat torso and straight legs.

good for you, man!  i can't wait to hear how your abs feel when you wake up tomorrow morning.
[cyp2dye] (score 1, diepte 9 OP) Ohhhh wow I was laying on my back raising them like a halfway dragon flag, didn't know you meant lay on my side and make a V.

So wait, if I lay on my side and do that, does that mean that I should  lay on both sides between sets to balance it out? 

As for my sets/duration I just wanted to know what you do as a sort of idea as to what I should be aiming for. I know that the exercise I did today as well as the planks made my body shake like an epileptic, so I guess my abs are weaker than I thought 

I'm just a little confused about this body placement that you're describing. If you could find any YouTube video that shows it I would really appreciate it, and thanks for the helpfulness
[cyp5dcq] (score 1, diepte 10) i have *DEFINITELY* confused you.  i will start looking through youtube videos.

also...muscles shaking like an epileptic is a very GOOD thing.  it means they're madly trying to communicate after having not done so in a long time.  good on you!, as they say in the Harry Potter books.

i'm going to start looking now.
[cyp5qx1] (score 1, diepte 10) ok.  4:05AM thurs.  here is the page i found on youtube:  https://www.youtube.com/results?search_query=v+sit+ups

there are several videos that look good on this page.

remember...these are most effective if they are done in a slow and controlled way...rather than quick, jerky motions.

also...try to take your back out of the equation...and concentrate on where these exercises are killing your abs.  always treat your back as though it is made of glass...and your back will be nice to you in return.

take a look through some of these, and let me know if this clears things up for you.

also, if there are flat benches in the weight area of your gym, you can get a *REALLY* good workout if you lay on your back, then bend your legs over the side and hook your feet around the legs of the bench...then do a flat-back sit up *VERY* slowly up and very slowly down...very slowly up...and very slowly down.

did i mention that you should be breathing steadily through all of these exercises...and not necessarily in exact rhythm with the situps.  you can mix up your breathing a little bit, as long as it is slow and controlled.  i try to do it in and out through my nose...to avoid sending the "I'm panting!  I'm in trouble." message to my brain.

ok.  keep me posted.
[cyrkfcy] (score 1, diepte 16) well...i'm sure you'll work something out.

regarding one day for muscle repair:  i do yoga and some very specific weight exercises and pushups and situps as my routine.  i don't do *anything* that pushes me so far that i feel as though i have no energy...but i *DO* gradually increase the level of each of the poses i'm doing...and i do the same for the situps, pushups, and the weight exercises.

regarding showing off private parts:  i guess i'm just used to the people at my gym.  everyone wears either long pants of some sort, or, if they wear shorts, they wear either a spandex something or the boxer-brief type of underwear underneath.

i'm also sensing that you don't want to introduce these exercises at home...so i'll let that go.
[cyrmz7r] (score 1, diepte 18) i am male (63).

i grew up in the days when soreness was attributed to lactic acid, but i just read the wikipedia page, and it seems that this theory has been discarded because soreness couldn't be reproduced using lactic acid.

i also grew up with the idea that the best way to work through soreness was by warming up the muscle and working it, but perhaps to quite the extent that had caused the soreness.

i get sore from my situps...and i added planks tonight...front, side, back, side, front...and i *know* i will be sore from the back one when i wake up later today.

so...i'm from a completely different school than you and your weightlifting buddies.

also, i come from a dance background in ballet and modern...and doing a daily barre routine...the beginning of any ballet class...was a sort of religion for ballet dancers...weekends and holidays included.

i also work out with a guy who just *KILLS* with his core control, doing stuff like what you will see on the BarStarzz website...and Juan tells me to do lower weights and more reps...then increase the weights very gradually.  here is a link to BarStarzz:  https://www.youtube.com/user/OfficialBarstarzz

this may not be the thing you are shooting for in your weightlifting, but their core strength is quite astonishing.

keep going.  i will still say...try for every day, but you do whatever will keep you going on this path of physical activity.
[cyoj20a] (score 1, diepte 0) Put a plate on your toes.
[cyokz8c] (score 1, diepte 1 OP) What weight plate do you usually put? 45 pounds good enough to keep them pinned down usually?
[cyolv9o] (score 1, diepte 2) Yes.
[cyoqr1e] (score 1, diepte 0) The only reason I ever did sit-ups was because they were required for the Army PT test.

I have a heavy upper body so I would rock and kick my feet up like you.  Find a couple heavy dumbbells and bring them over to the mat, stick your feet under each one and boo-yeah impromptu sit-up bar.

As others stated sit-ups are fairly useless unless your goal is to be good at sit-ups.
[cyolo07] (score 0, diepte 3) u aint helpin with dat one
[cyoh07h] (score -1, diepte 1 OP) I've been doing dragon flags and hanging leg raises along with (imperfect) situps, so I know what you're saying, but I wanted to add them to my regimen regardless.
[cyoke5v] (score -2, diepte 2) Ummmm....sure

