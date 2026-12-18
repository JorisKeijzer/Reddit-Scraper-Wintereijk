# Label-batch batch_0313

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
Schrijf het resultaat naar `batch_0313.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1tpqps6, n69z87, 3dujme).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1tpqps6 ===
SUBREDDIT: r/AskDocs
DATUM: 2026-05-28  SCORE: 243  REACTIES: 46
TITEL: Please help with my undiagnosed (6+ yr) blue feet! I need a miracle
POST (source_id=post):
21F, taking clomipramine, adderall, cetirizine, testosterone, viagra, gabapentin. BMI 20, Symptoms occured before and off of any of these meds (I've done lots of trials with them on and off to be sure). Diagnosed with intermittent asthma and chronic urticaria. 

This is a long one, so thank you to anyone who reads it. I have been dealing with this for 6 years, and it's gotten progressively worse. I posted a pic in r/medizzy, where people told me to post here, so here goes. This is my 4th time posting here. I have seen 25+ doctors and gone to specialty medical centers like UCLA.

My feet are constantly purple and swollen. It triggers upon standing or sitting in one position for about a minute. It is \*\*not\*\* temperature related. Wiggling my toes makes it go away. Lifting them makes them turn pale and numb, like the blood has left. 

Standing for longer than \~5 minutes causes severe discomfort. Walking for more than 15 causes pain. I’d describe it as having deep bruises on the soles of my feet. It lasts for about 24 hours, in which time any walking or pressure is 7/10 painful.

My toes and ankles now have some brown, dry discoloration, which I think could be from the venous stasis. Hot showers and standing quickly will cause the blood to rush down, causing bulging veins, a bright red color, and a painful burning sensation.

6 years ago, when it began, it was just purple discoloration upon standing for a long time. I don't think there was any triggering event, I just began to notice the color in the shower and thought it was interesting. I don't even remember when it began, but 2019 was the date of the first photo I ever took of it. Over the years, it began to become very painful. 

Now, I can't function well in daily life. My legs fall asleep in every position. In the past year, I began experiencing dizzy spells and tingling, which my doctors have called presyncope. I also began experiencing chronic tachycardia (around 110 at rest, I think?) and mildly elevated BP. As for any other autonomic symptoms, I have constant hot flashes and night sweats, and I also experience difficulty swallowing. (However, I am on testosterone, and get acid reflux, which could explain these). I have chilblains in the winter. 

3 years in, I contacted a doctor and received a venous ultrasound. It showed severe reflux, and I was diagnosed with Chronic Venous Insufficiency. I subsequently had my GSV surgically ablated. The symptoms did not resolve. Later venous ultrasounds showed either reflux in entirely different areas, or no reflux at all. 

Since then, I have not received anything close to a diagnosis. I've had lovely doctors who have tried everything they can think of, but no one has an answer. I have seen nearly every specialty besides Cardio. I asked for cardio 3+ times, but my PCP said no because he didn't want to "bother" them. I do finally have a tilt table test coming up that I begged him to order, and a kind rheumatologist I saw last week ordered me an echocardiogram in a month. My dad has severe heart disease (received a quadruple bypass!) 

I have had 150+ blood tests in the past 3 years. The only unusual result I had recently was low copper and a detected ANA, and I discussed it with a rheumatologist who did not think it was related. She also ordered repeat tests which I think came back normal. 

I have had an arterial ultrasound, a CT angiogram, a CT venogram, and an MRI of the head and spine. I have had an EKG. I have had a blood vessel biopsy. I have had a rheumatologist look at the blood vessels in my nails. I recently did an orthostatic BP reading which was normal. I've seen the vascular department at UCLA, including their head surgeon.

I had a small fiber nerve biopsy which returned decreased small nerve fibers distally, but the neurologist did not believe it was small fiber neuropathy. (Perhaps the nerves died because of the blood flow, not the other way around.) I've had a neuro workup.

Prescription compression socks at 30-40mmHg helped when I wore them for a week straight several years ago, but I don't know if they will now. Pain meds don't work, because the pain is from the blood pooling and swelling. I've tried Gabapentin, Lyrica, and Mobic. Viagra hasn't done anything, but I restarted it recently just to see. 

This condition has caused my life to basically stagnate. I have a hard time picturing my future, because I don't know who will hire me if I can't stand for 5 minutes. I feel miles away from my peers. I feel ashamed all of the time about my abilities. 

I don't know how much worse my condition will get. Just a year ago, I experienced discoloration after 10 minutes— now, it takes about 1. A little over a year ago, I stubbed my toe, and a huge chunk of skin painlessly sloughed off. I'm scared.

Please, if you have any ideas, I would love to hear them. Thank you. I will answer any questions.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oob29ap] (score 244, diepte 0) I will first say you are a very peculiar case and I'm terribly sorry for you. So blue discoloration in the feet can happen from either too little blood flow to the feet or too little blood flow from the feet. Any vascular surgeon should be able to dx major arterial or venous issues, so it's not that. If the blue color blanches when you press on it and then immediately turns back to blue I have seen it related to Raynaud's phenomenon. A common secondary Raynaud's phenomenon overlooked is neurogenic which we see severe cases in paraplegic patients. Could the numbness be a concomitant symptom instead of secondary to the discoloration? Have you had imaging of your spine or emg studies performed?
I had one paraplegic patient with similar feet told by two other doctors to have amputations. My recommendation was active rewarming and prevention of cooling of the feet. Now I know you say it's not associated with temperature but the picture is of your bare feet on the floor and I presume with the color change your feet become cool. So really my suggestion is consider electric socks for skiing, potentially over compression socks to see if it helps, then neurogenic work up. If my guess is right is love a dm or follow up. Good luck and reach out if you'd like.
[oobh9w2] (score 78, diepte 2) The issue seems to be due to improper contraction and or dilation of healthy blood vessels from improper nerve signaling. Autonomic neuropathy. 
Seems an emg may still be needed as it can be linked to small nerve fibers.
Compression, elevation and additional venous work up or treatment may be appropriate as well. Maybe it's just severe chronic venous insufficiency, but I would expect multi level disease like abdominal and peripheral issues.
[oobcahf] (score 76, diepte 1 OP) Hi, thank you so much for the long comment! Really interesting about Raynaud's due to something other than temperature. Can it be ruled out with a capillaroscopy? The rheum I just visited took a look at the blood vessels in my fingernails and said they looked healthy. I've also had healthy MRIs of the spine and brain.

Also, you may be surprised to know that they actually remain pretty warm when they look like this! It's surprised all of the doctors I've visited.
[ooauyia] (score 63, diepte 0) Feom your post, my first thought is you have poor venous return. Those are common signs and symptoms, although yours are very profound. Have you been worked up for POTS? I see you haven't seen a cardiologist, however they are the ones you need to see to rule out whether it is your heart not pumping your blood against gravity well, or if an autonomic thing like POTS could be contributing. Your PCP needs to seriously get over themselves and give you that referral. 

I highly recommend compression socks in the mean time. With the venous reflux as well, something is happening where your blood is pooling and not returning. Especially concerning you are now having compensatory symptoms that you are noticing and feeling (tachycardia) and feeling dizzy (your brain is not getting blood). Compression socks provide that constriction to aid in return. There are cheap ones online, I'm unsure what this subreddits policy on brand recommendations so I won't post what brand I have, but they are 30-40 mmHg and not prescription required. They are a bit spendy, but I do think they will give a little bit of relief in the meantime with these symptoms.
[oobimtb] (score 29, diepte 3 OP) Oh I did do an EMG as well! And a small nerve fiber biopsy. The biopsy showed reduced SNFs, but the neuro didnt think it was SFN. They've done everything they can with veins and arteries, it seems... but I still have some cardiology stuff to do. My PCP refused it 3+ times but I finally managed to convince him to just let me do a consult. I also have an echo coming up that a nice rheumatologist I saw last week ordered.
[ooaxkz1] (score 27, diepte 1 OP) Hi, thank you for the response!! I'm getting a tilt table done next week. I've had some orthostatic BPs done that were normal, but I pressed for the TT just in case. And yeah, I probably should wear them again. I just haven't since the last time I got relief from them, I had to wear the 30-40 ones for like 4 days straight. I'll have to buy new ones too, but we have a supplier in town thankfully.
[oocqlf6] (score 27, diepte 0) From your lab tests, what was your vitamin b12 level? what about ferritin? 

Both of these can be labeled "normal" at levels low enough to cause problems.
[oobor7b] (score 12, diepte 2) Glad you're getting a tilt table test done! My feet turn pretty exciting shades of purple, too. My Raynauds is secondary to POT S and ME. I can't tolerate compression socks due to skin issues, but keeping my feet elevated and warm helps a lot. I am mostly bedbound, so I have a wedge pillow and a heating pad for my feet and that keeps them more comfortable.
[oockgwb] (score 12, diepte 2) Do you have monetary conditions to buy multiple pairs at once? You complained you stop wearing them in part due to how hard they were to clean, so having multiple pairs can make it easier since you are in no rush to get a single pair cleaned
[oocg8aa] (score 10, diepte 4) 1a) Is there an issue tolerating compression treatment? 1b) If there is, and its numbness worsening from compression, is it just on the legs(s) that have had GSV ablation? 1c) Is the numbness on the inner leg or the outer leg? 2)When was your last blood count and what was your hematocrit? 3)What did the EMG/ nerve conduction study say? 4) Did the most recent US of your leg show recanalization of GSV?

If there is just bad venous stasis consider velcro based compression or intermittnet pneumatic compression at home. Maybe these would be more tolerable treatments that would cause less numbness and hopefully improve your tolerance for standing/walking. An inner leg predominant numbness would maybe be the result of gsv ablation related nerve damage compounding with compression that gets applied, and if thats the case the saphenous nerve would be more affected on your nerve conduction testing in the post op limb. Testosterone could raise blood cell mass increasing propensity for more noticeable disease and if so you'd have a high hematocrit on your blood count.
[oofit8m] (score 7, diepte 4) Unless I'm misunderstanding something, it sounds like you got relief of your symptoms from the compression socks. Why wouldn't you continue wearing them if they were working? 

I get the cost concerns about the socks, but surely (assuming you're in the US) all the additional testing and doctors visits have been far more expensive than a few pairs of compression socks.
[ooggoh5] (score 7, diepte 6) Kind of like medications for chronic problems, compression socks need to be used consistently for proper effect, so it's not surprising that you needed to use them for a week to get any kind of real benefit. And then I'd recommend continuing to wear them daily once you start to see an effect to see if things continue to improve.
[ooegget] (score 7, diepte 2) My raynauds is more related to my emotions than the temp. Its wild.
[ooat30c] (score 6, diepte 3) If that’s the only thing that’s helped I think it’s worth trying again. Hope you find answers and get relief!
[oofctk4] (score 6, diepte 2 OP) I put in the first part of the post that this began long before I ever started Adderall, and I've done trials without it to make sure
[oodam9r] (score 5, diepte 1) NAD: Isn’t Raynaud’s also a side effect of stimulant medication like OPs adderall?
[ooas9oh] (score 4, diepte 1) Can I ask why you stopped wearing compression socks?
[oof4c7y] (score 4, diepte 2) Is there breathing difficulties? How active are you? 

Is there swelling in your feet or just colour change?

You mention asthma, how was it diagnosed?

Is there any family history of heart disease?

Have you ever been told you have a heart murmur?
[ooaskz5] (score 3, diepte 2 OP) They weren't doing anything when I wore them all day, and they were really hard to clean. I only experienced relief when wearing them for like 4-5 days straight. I should probably start doing it again, though
[oofefsl] (score 3, diepte 3 OP) I do have breathing difficulties with exercise and in some weather conditions. I was diagnosed with asthma just by explaining this. My feet do swell (you can see it in the image, so its not toooo much). My dad has severe heart disease. No heart murmur
[oog69s0] (score 3, diepte 6) Gotcha thanks.  The ct/mr venography included which body parts?
[oofclxn] (score 3, diepte 1 OP) Hi, they were both okay! I had doctors review them and they weren't low
[oock4b7] (score 2, diepte 1) NAD your pcp is pissing me off. You show clear autonomic symptoms with clear cardiac related symptoms and you have family history of cardiac diseases but they still do not want to refer you to cardiology? Jesus christ you are lucky this isn't heart failure.


That doctor in the main thread is definitely onto something with non temperature related raynaunds and dysautonomia but also: If all other tests come back negative it might be worth it to consider genetic syndromes affecting the vascular and cardiac syndromes . Yes, they are really rare,  but once you were already accessed unsuccessfully all other diferencial diagnosis from "common" to "rare", "really rare" is what comes next on the list.
[oofcjo6] (score 2, diepte 3 OP) They cost $75 apiece for the personally fitted ones! So yeah, it is hesitance due to the money. But I can shell it out
[oofk6xk] (score 2, diepte 5 OP) Well, they weren't working, the only time they did give some relief was when I had to wear them for a week straight several years ago. So I guess I just put it out of my mind, since the idea of asking my parents to spend $200+ on a bunch more pairs of stockings that might not work sounded unpleasant. (They pay for everything, and almost all of the medical care is covered by insurance, except for these.) But I know it's not very logical, and I should try everything. I can't really explain well why I haven't done it besides that.
[oqqzu4d] (score 2, diepte 3 OP) No tilt table was done since they apparently don't do them anymore! 🥺 So I just showed up to the appt and they gave me a consult with a cardiologist instead. He said he thought I might have Inappropriate Sinus Tachycardia to explain my chronically high BP/HR but had no ideas about my feet. He said he was sure I didn't have POTS as I didn't have any symptoms.
[oofdflz] (score 2, diepte 5 OP) My hematocrit is good, and the EMG didnt show anything. The leg with the GSV removal is no different from the other one. I actually have pneumatic compression boots, but they only provide relief when I have them on— once they're off, I just turn blue again. My hesitance with compression socks is mostly monetary ($75 apiece), and worry that they won't work, since the last time they did was 3 years ago.
[ooaqaze] (score 1, diepte 0) Thank you for your submission. **Please note that a response does not constitute a doctor-patient relationship.** This subreddit is for informal second opinions and casual information. The mod team does their best to remove bad information, but we do not catch all of it. Always visit a doctor in real life if you have any concerns about your health. Never use this subreddit as your first and final source of information regarding your question. By posting, you are agreeing to our [Terms of Use](https://www.reddit.com/r/AskDocs/wiki/terms_of_use) and understand that all information is taken at your own risk.
**Reply here if you are an unverified user wishing to give advice. Top level comments by laypeople are automatically removed.** 

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AskDocs) if you have any questions or concerns.*
[ooazt2n] (score 1, diepte 2 OP) I put it in the post! It makes them turn white and numb
[oqqu8wq] (score 1, diepte 2) Hey, OP, any updates?
[ooaxtzc] (score 0, diepte 3) Sounds like you should be wearing them more to me
[ooaxx4p] (score -2, diepte 1) Do you ever elevate your feet? Like laying on the floor with your legs going up the wall or elevated on pillows well above your heart and body
[ooctq6g] (score -9, diepte 1) Not a doctor but this looks like Acrocyanosis to me. I have the exactly the same issue. Stress can worsen it as well as not eating enough.
[ooca9gp] (score -12, diepte 4) Not a doctor OP, but I haven't seen it mentioned yet.  
Do you ingest oral colloidal silver, or use a topical cream with colloidal silver in it?  If so, this is argyria - a form of heavy metal poisoning that turns your skin blue.

=== THREAD n69z87 ===
SUBREDDIT: r/Construction
DATUM: 2021-05-06  SCORE: 34  REACTIES: 11
TITEL: Construction Dictionary
POST (source_id=post):
A A A 

A.W.O.S. - A Waist Of Skin (heard by miners and ironworkers)

Adaired - when your ajoining signal maintainer steals your overtime

Aimer - truck driver

Alarmist - when a worker makes a huge deal out of nothing

Alcohol Stick - 6 or 8 inch level

Anal Ease - anti seeze

Anal Glacoma - when you just can't see your ass getting to work

Anti-dog - leveling device used while bending offsets in conduit on a large table or cyclone type bender

Apprenticeaurus - grey haired apprentice

Arc-starter - imaginary aerosol can that you send greenhands after

Ass Gasket - toilet seat cover

Assface - term used for unindentured (helper) whose name you don't remember

Asshole Grips - what tinknockers call c clamps

Asshole - loop in the wire your trying to pull

Asshole - piece of wood with a hole on top of a solid piece to keep scaffold from scratching the floor

Assholes - anti shorts for mc cable

Attic Rat - HVAC/R's

Aunt Claddy - gossip

B B B

Babe #1 - spart-bart

Back Door Bandit - person didn't do an apprenticeship

Back Door Mutt - non union labor that does what every the boss tell him to do = a company man

Back-booking - working out of town while continuing to resign at your own local

Badges - hard hat stickers

Bag of hammers: - Mythical assault device reputed to cause one's hangover-based discomfort.

Bakers Rack - shelving used to store fasteners/consumables

Balsagna - a meal or platter served to a suckass, usually from the foreman

Bam-Bam - 1-1/2 drive impact gun used by millwrights

Band Aid - temporary pipe coupling

Bats - Brothers Against Travelling Suckasses

BDMF - back door mother f**ker - one who bought their card without serving an apprenticeship

Beamer - tie-off point that is portable and affixes to a steel beam

Bear Shit - roofing mastic

Beater - electrician's flat screw driver that is used for everything (chisel, pry bar, etc.)

Beater - 4-8-or 20lbs. sledge hammer

Belly Up - broke, busted, no money until next paycheck

BFH - big f-ing Hammer

BFHD - big f-ing hammer drill

BFR - big f***ing rock

Big Hole - conductor/trainman who opens the angle cock between the cars too quickly causing the locomotive to go in to an emergency brake application.

Big Jigger - sawzall

Bird Dog - a foreman (or higher up) who stands around or tries to hide and watches you work

Birds Nest - tangle of tie wire, usually an attempt at an awkward tie by an apprentice

Blister - someone that shows up when all the hard work is done

Block - chain block aka chain fall

Blocked - when the load lifting block in your rigging or your crane is as high or as far as it can travel together

Blue Lagoon - porta-potty, honey bucket, shitter

Blue Monday - 20# beater

Blue Room - portapotty

Boa - brother of apprenticeship

Board Stretcher: - Mythical device used to stretch a board that was cut too short.

Bob Marley - badly done cable fitting leaving wire braid hanging out bottom of fitting

Bobs Your Uncle - everything will be okay

Bogart - to borrow someone else's tools

BOHICA - "Bend Over...Here It Comes Again!"(When the company screws you or when the union comes back from the bargaining table with a shitty contract.)

Boiler Dog - someone who works during spring & fall outages in the powerhouse boilers

Boiler God - prima-donna; a boiler dog who wants preferential treatment

Bolthead - ironworker

Bone Pile - conduit that has been wasted

booger parade - Exclamation used to express disappointment.

Book Buyer - someone who doesn't go through an apprenticeship

Boom Out - work out of town

Boomer - traveler

Boomhand - sideboom operator

Boot - shitty bricklayer

Booty - $$ from scrapped copper

Bore Whore - person who travels with directional drilling crews

Bosshole - foreman

Bottle Flu - when someone misses work because of a hangover

Bow Wow - dog leg in conduit offset

Boy Butter - lubricant for grooved pipe fittings and gaskets

Boy Butter - never-seez tread lube

Bra - reflective safety vest

Brain Bucket - hard hat

Brain Condom - hardhat

Brain Saver - hard hat

Brickie - bricklayer

Bridge Hat - brown wide brim hardhat

Brother F*#ker - shoppie/foreman that does not stand for the CBA

Bubble In Your Ass - bulldozer operator's ability to run grade

Bubble Stick - any type of level (usually a torpedo level)

Bubble - torpedo level

Bubble-o-meter - torpedo level or other larger levels

Bucket Dumper - front endloader operator

Bucket of Ohms - something to tell your apprentice to get you (WARNING: smart ones just might come back with a 5 gallon mud bucket filled with 2 hole conduit straps! LOL)

Bug - IBEW logo

Bull gear: - The largest or strongest toothed driving gear of a set.

Bull Prick - spud wrench

Bulldogs - tinsnips for cutting heavy guage metal

Bullets - screws

Bunny Gun - one handed cable cutters

Bunny - scrap copper

Busted Out - failed a job site weld test

Buster Brown - UPS driver

Button Punch - used by tinners to fasten standing seam roof panels

Buy-In - someone who did not go through the apprenticeship and bought their union book

C C C

C**t Hair - tiny bit off its mark

Cacasucka - truck that sucks shit out of the portopotty

Caker - another name for sheetrock tapers

Canadian Plywood - drywall

Capitan America - useless guy who thinks he knows it all and is the best

Captain Cord Cap - safety professional

Captain - railroad conductor

Carpenturd - carpenter

Carpitrician - carpenter trying to do electrical work

Cat's Ass - something extremely good

Cat's Paw - small nail puller

Cedar Monkey - Lineman

Cedar Tick - lineman

Cementos - concrete workers aka alcoholics

Channies - channel lock pliers

Charlie Card - someone who bought their card and did not serve an apprenticeship-usually a hack and always a suckass

Chasing the Mason - electrician installing conduit in block wall

Cheater - clear, magnified welding lense (for old farts)

Cheater - large pipe slipped over the handle of a wrench used for leverage on a stubborn pipe or bolt.

Cheese Eater - aka rat

Cheeze Wench - wife smiling at you on payday

Chicken Band - zip tie

Chicken Chaser - v-shaped hand dolly for moving pipe

Chicken Dick - pickle fork shaped pry bar used to hold rebar in place until tied

Chicken Head - scaffold connector, system to tube

Chimes of Ignorance - clanging of spud wrenches when an ironhead walks

Chinamart - Walmart

Chinese Sparkler - 6010 welding rod

Cinder block: - A person who has become dazed and simple-minded, a burnout. Also see pckeiths.

Circling the drain: - Anything lingering on the brink of dying, especially any third party material suppliers.

Cloon: - To impact the ground with one's head. See also: Cranial Disharmony.

clowns - group of workers who don't do much of anything at work, leave early, talk all day.

Cocknil - master electrician who works on a job that doesn't recognize/pay extra for the credentials

Come Spring - when the next job starts

come-along - (1) A winch (2) A device for pushing wet concrete (3) A tool is used to assist in delicate alignments and adjustments of structural members, sometimes known as a sledgehammer.

Concreton - concrete worker/ finisher

Coolers - a type of nail

Corn Dog - small pneumatic chisel

Corndog - dude who looks bad ass but inside he's just a weiner

Counterfitter - that there ain't no pipefitter, he a counterfitter!

cowboy: - A scraper operator.

Cowboys - adjustable, quick release C-clamps, usually means a pair

Crane Greaser - hot chick that works in the trades - gets the crane to move

Cranial Disharmony: - Severe headache and/or mental disorientation, usually do to impact. See also: Cloon.

Crapper - general contractor's trailer/office

Crescent Hammer - crescent wrench being used as a hammer

Crescent Wrench - term for worker that slips off every time you try to get him to work

CUB - new apprentice "Completely Useless Bastard"

Curved Washer - good looking woman hanging around

Cushioning - throwing ass gaskets, toilet paper and other debris into the shitter to avoid smurf kisses

Cuz - Brother Ironworker

D D D

Darwin: - To die due to one's own stupidity or lack of adaptability. Often used to describe failed construction companies.

Data Dawg - installer of network cabling

Dead - not energized, no electricity flowing

Dead-nuts - achieving a high level of accuracy in measurement

Deck Butts - when your pack of cigarettes get smashed

Dick Greaser - a equipment greaser

Dick Scratcher - Dispatcher

Dickin' the Dog - slow walking your foreman

Dikes - diagonal cutting pliers

DILLIGAF - "Do I look like I give a f**k?"

Dime Piece - woman that's a "10"

Dinner Bucket - lunch pail

Dirt Dog - excavator, usually the stick holder

dirt jockey - A heavy equipment operator who runs dirt machines.

Dirt Wrench - a broom

Ditch Banger - pipeline worker

Ditch Witch - mechanical trench digger

Dog Dick - glob of metal hanging of a pipeweld

Dog Guard - toilet paper put down on front of toilet seat so your junk dont touch anything nasty

Dog Lag - turn to the left or right in an offset in electrical conduit

Dog Leg - when one of the two bends in an offset are not in line with each other

Dogs (1) - hand made brackets tacked to pipe to align a joint to be welded

Dogs (2) - channel locks

Donkey Dick - scaffold frame connector

Dookie - lunch bucket

Double Booker - a person who works in someone else's local, but is still on another local's books.

Double Jack - sledge hammer with a cut down handle usually used for laying rail In a tunnel

Drag Bag - bag of personal tools to take home when quitting

Drag Up Dust - the first snow of the year

Drag up - quit or ask to get closer to home or a better job

Drag - quitting a union job

Dragin Fever - wanting to quit a job.

Drag-up Drops - sweat

Drawings - blueprints

Dress - reflective safety vest

Drippy - so young you barely made it out of the old mans loins..

Drop a Deuce - Take a crap

Duct monkey - HVAC duct installer

Dug Grant - wormy worker who chastises others for standing up to the man

Dummy Leg - open ended pipe welded to a piping system solely as a support

Dunage - blocks of wood

Dutchman - temporary support

Dutchman - a single tube repair in a boiler

E E E

Eagle Shits Today - payday

Eighty Eight - what you yell out when the safety man is approaching

Elbow grease: - physical effort, work.

Extensher - cheater pipe

F F F

Fart Skin - anti short bushing used in installation of flexible metal conduit.

Fart-fan - bathroom exhaust fan

Felcher - kisser of the bosses ass

Fergie - scrap copper

Fergie - scrape material $$$

Fiber Jockey - telecom tech

Finch - one foot extention cord

Fire Wrench - oxy-acetylene torch

First Year J-man - second most dangerous person on a job next to a first year appretice thinks he/she knows EVERYTHING

Fitsalls - channel lock pliers - tongue and groove pliers

Fitwright - millwright doing fitters work

Flabster - operator who trys doing finisher laborer and teamster work

Flaggers - work boots made in USA showing the American flag on them

Flange-head - steamfitter

Flat Head - lineman electrician

Flex Bender - imaginary object, flex doesn't need a bender, thus the name flex

Flip Flop - hypocrite journeyman who acts like one of the guys until he makes foreman than he's a company man

Float - flatbed trailer

FLUBS - f*#ing lazy union bastards

FM - f*#ing Magic (when you fixed an electrical problem but you don't know what you did or how you did it!)

FNG - the f-ing new guy

FNG - F**king New Guy

Fools Blood - sweat

Foreman Kit - knee pads

Foreman-itis - condition of acting like a boss when you are not

Foremans Helper - two door front opening job box

Foreskin - foreman

Foreskin - foreman

Forks - another word for grad-all

FOT - fucking out of towners

Foursquare - common 4" x 4" junction box

Fox and Hound - electrical toner

French Broom - sheetrock square

French Fry - apprentice electrician who forgets to ground himself first day

Frog Eyes - two light emergency pack

Frog - f-ing ratty organized guy

Frog - formerly a rat organized guy

From-To - any type of adapter to connect two different items together.

FTD - f***king the dog - screwing over the boss

Fubar - "when something can't be fixed its F-ed Up Beyond All Repair"

Fujay - f**kin' junior journeyman

Funny Papers - blueprints or a resemblance to some sort of plan

FYI - f*#k you idiot

G G G

Gaffer - job foreman

Gaggin Wagon - lunch truck

Gang Box Baby - worm that has worked for only one contractor ever

Gang box Lawyer - union member who rants on-and-on about union politics and rules

Gang Box - lockable box used to store company and/or personal tools

Garbage Truck - the roach coach

Gas Axe - cutting torch

Gear Jammer - truck driver

Gear jammer: - A truck driver.

Gem Box - 2 x 3 device box

Get-er-done - watch while I f#*k this up!

Getting Popped - failing drug test

GF - usually means general foreman; in this case it means general f#%k stick

Ginnie Hopper: - An aprentice grade-checker or surveyor.

Glass Stomach - so you can see when you have your head up your ass

Glorified Fence Builder - Lineman

Glory hole: - (1) In mining, a slang expression for a vertical pit whose mined material drops into a shaft below the bottom of the pit. (2) A small shaft excavated to assess the quality of an ore.

Go Arounder - screw gun

Golden Arm - welder who thinks he is the best

Golden Arm - premadonna welder; usually a pipefitter

Golden Arm - usually a pipefitter - 'cause they're that good

Goon Spoon - shovel

Gopher - no good for anything but fetching

Gowies - channel locks

Grab Iron - rungs of a ladder on the side of a freight car or locomotive.

Grand Pappy Cable - larger multi conductor feeder cable

Grease Monkey - mechanic only good at greasing shit

Greek Tragedy - when nothing on a job seems to go right

Green (Horn) - person that is inexperienced

Green Room - Portable toilets. See also: Blue Room.

Green - early for lunch, knocking off

Grip - what railroad conductors and engineers call their luggage/equipment bags

Ground Pounder - railroad conductor

Grunt: - A common laborer or an apprentice lineman.

Gunner - short piece of pipe used for measuring

Gut Truck - food truck

Gut Wagon - food truck guy that comes at break and lunch

Guzinta - pipe trade term for the measurement of how far a pipe penetrates the fitting "Are you sure you added the guzinta when calling out that measurement?"

Gypsy - non-union travelling tradesmen

H H H

Hack - some one who thinks he's good at his trade, but IS NOT

Hack: - (Wood Butcher) a person(carpenter) who is very bad at his/her job.

Hacksaw - way of pointing out a good looking woman without being obvious

Hag - foreman that's always on your case - for no reason

Half-a-Fitter - HVAC technician

Half-watt - low voltage/communications technician

Hall Dog - slow, no skills, off the list worker; usually rides the list until big jobs come up

Hall Rats - workers who work exclusively out of the union hall

Hall Trash - good union member (opposite of a shoppie)

Hammer Mechanic - sheetmetal worker with no finesse

Hand Shoes - leather gloves

Hand Socks - gloves

Hard Ass - tough, mean, hard to get along with

Hard Head - lag bolt

Hardware Store - bar

Hatchet Knot - poorly tied knot that can only be untied using a hatchet

Hatepaign - A campaign of hate against a small crew with perks

Haybag - woman you're shacking up with

Headache Box - type of gang box with an upper door that is supported above your head

Heat Wrench - blow torch

Heated Up - energizing equipment

Heat's in the tools - when someone is bitchin about the cold and needs to start working with the tools

Height Adjuster - step ladder/extension ladder

Hell Dog - large pneumatic chisel

Henway - imaginary tool you send your greenhand after

Hershey Factory - job johnnie

Hickey - hand tool for bending conduit

Hit it like you live! - hitting a wedge or bull pin hard and fast

Hit it with your purse! - yelled at someone who is love tapping a wedge or bull pin/drift pin, when they should be hitting it with all they've got.

Hoe Hand - overweight operator

Hoehand - excavator operator

Hog In The Corn - boss in area

Hoghead - locomotive engineer

Holiday - pipeline payday

Honey Bucket - porta potty

Honey Sucker - person who cleans port-a-potties

Honey Wagon: - Port-O-Potty maintenance truck.

Hoopie - southern boomer

Hootnanie - flyable porta potty

HorseCock - water tight conduit

hot - A live or electrically charged wire or other electrical component.

Hot Box (1) - PVC conduit bender

Hot Box (2) - box built with lightbulbs used to heat meals over several hours

Hot Rail - warns track workers that a train is coming

Hot wrench: - To use a torch for cutting a bolt when a wrench won't work.

House Roper - electrician who is only good at residential work

Hub Cap - someone that is always talking to the big bosses

Hurdy Gurdy - pipe cutting/beveling tool

I I I

ID-10T Rod - ID IOT (test to see if your foreman knows what he's doing)

Idiot Stick - non-contact voltage tester

Indiana Round Ladder - a bucket

Instant Ticket Winner - journeyman that did not go through the apprentice program

Iron Hump - ironworker; a term normally used by tinknockers

Iron Nikes - 8" Thorogood soft toe wedge style work boots

Irondog - rodbuster

Ironhead - ironworker

Irontermite - carpenter wannabe ironworker

Itchulation: - Insulation.

Itchy - insulator

It's A "Feature": - Ironic exclamation used to pretend that a defect of some kind was intentional.

J J - junior journeyman ...someone with less than three years in the field as a journeyman

J J J

Jack leg: - unlicensed contractor (jack leg plumber)

Jackpot - trouble on a job that is gonna seriously screw up the progress

JAFA - Just A F**king Apprentice

JAFA - just another fing apprentice

Jag - undefined amount or quantity that everyone knows how much it is

Jaggoff - idiot

Jedi-Apprenti - apprentice in training

Jeep - just enough experience to pass

Jesus Slippers - knee pads

Jitter Bug - needle gun

Joe - village (jobsite) idiot

Joed Up - to screw up something or somthing being fabricated wrong

Johnson Bar - used for leverage to lift and move heavy equipment

juice a brick - To recharge a battery or other rechargeable.

Juice Rig - hydraulic crane

Juice - electrical current

Jumping the Book - someone who bypasses the referral system and goes in front of other members

K K K

Kid - apprentice

kip - (1) A unit of weight equal to 1,000 pounds. (2) Slang term for a bunkhouse on a construction site.

Kitten - woman on the jobsite

Klein's - rodbuster pliers and dikes

Klien's - lineman's pliers

Knock Knock - impact drill

Knock Wrench - wrench made to be hit with a hammer

Knot Wrench - knife

L.R.T. - little red thing (anti-short) for mc cable

Laborator - laborer that's related to the company that just drives around the yard all day while we're all in the ditch

Laborer - person who thinks he is an electrician, carpenter, plumber, iron worker or tin knocker

Labrador - laborer

Ladyfitter - refrigeration technician

Lagger - insulator

Last Supper - when the boss/shop buys lunch for the crew = layoff's are coming.

Lay Off Dust - Chico sealing compound

lead pusher - An engineer or designer.

Leaveitright - "It's all good!" (Leave it right where it is.)

Left-handed Pipewrench - worthless apprentice

Legacy - second plus generation union member

Lemon - railroad worker term who is a useless worker

lemonhead: - An electrician.

Lerp - useless worker

Lever B - heavy equipment operator advice to other trades trying to run equipment

Lever Puller - heavy equipment operator

Liberal Scumbag - union organizer (ouch!)

Light Guage Ironworker - sheet metal worker

Linesmans - 9" side cutting pliers

Liquid Wheels - Sent an apprentice to get a bucket of liquid wheels while your in the middle of moving switch gear

Little Jigger - jig saw

Living the Dream - exaggerated term for when your on the road working and hating it

LL L

Load - lazy, worthless individual

Loafer - person who does nothing all day

Long Weight - what you send your apprentice to grab - it can take a very long time

Low Hy - 7018 welding wire (low hydrogen)

Lucky - electrician

Lum Foot - your partners foot when used to hold something down or in place until you can tie it or weld it.

Lumberg - guy that walks around with a cup of coffee and does nothing all day

Lung Condom - Respirator

M M M

Maggot Wagon: - Lunchmobile; usually a specially-modified van with a kitchenette that cooks up short-order food at a job location. See: Roach Coach

Magnetass - railroad worker term of a worker who sits on their ass

Manual Backhoe - shovel

Marsupial Boots - metatarsal boots

Martini - newbie ironworker's first on-the-job balancing act; looks drunk

Matterdaddy - tell your greenhorn apprentice to get one. He'll say "what's a matterdaddy?" Nothin sonny.

M-Dog - back door electrician that did not go through the apprenticeship

Meat Mallets - using your hands to beat on something rather than a hammer

Meat - name for person whose real name you've forgotten

Millbilly - millwright

Millrats - many millwrights

Millwrong - unskilled millwright

Misfitters - pipefitter service guys

Moan Back! - Exclamation: Come on back.

Modify: - To alter by accident, e.g., "Boss, I just modified your fender with my dozer."

Molten Metal Mechanic - welder

Monday Morning Screwdriver - common head screwdriver used to hold a screw firmly to the tip

Money Makers - linemans Hooks

Money Rock - millwright's honing stone

Mongo - scrap copper

Monkey on a stick - a friction jack used in fencing and in the automotive collision repair trade

Monkey Shit (1) - liquid nails adhesive

Monkey Shit (2) - putty used to seal electrical pipe/fittings

More Than Half a Bubble Off: - (1) Someone not quite "on the level" or honest. (2) Someone not stable. See also: On The Bubble.

Mother's Day - payday: gotta pay this mother f**ker and that mother f**ker

Motion Lotion - grease or lubricating oil

Muck-box - train car designated for removing muck, or earth from a mine or tunnel

Muckers - laborers on a concrete crew

Mucket - pipefitter fab bench

Muck-stick - shovel

Mud Puppies - carpenters and laborers on a footing crew

Mud Wrench - shovel

Mud: - (1) Wet concrete. (2) Drywall joint compound.

Multiplier - cheater pipe

Mutt - man with no backbone, does whatever the company wants; company man

Muttflex - flexible non metallic tubing

Muttmaster - foreman that came in backdoor

N N N

N.O.B. - Newly organized brother

N.O.W. - Newly organized worm

Nagger - jobsite security metal detector

Nail Bender - carpenter; a term normally used by ironworkers

Nail bender: - A carpenter. also see: JY.

Narrowback - inside wireman

Needle Scaler - needle gun

Never Sneeze - Anti-Sieze

New York screwdriver: - A very large hammer.

New York - to overtighten bolts, able clamps, screws, etc.

NFG - no f**king good

Nice Weld - what you say to pipefitter with an IQ of 60

Nipple - short piece of conduit (24" or less)

No Dog - a small level device used by electricians to bend offsets correctly

Non-skid - toilette paper

Noon Balloon - leaving early; catching a ride on the "noon balloon".

Nooner (1) - to get paid double time to work through lunch

Nooner (2) - going out for lunch and not coming back

Nose Bag - lunch box

Nose - the end of a wire pushed through conduit

NPVA - No Practical Vertical Application, generally used to mean someone not skilled in a conventional trade.

Nuclear Hold - an all stop condition at a nuclear power plant when plans change or project put on hold

Nuclear Nomad - nuke plant outage worker

Numbnuts - ironworker

Nutsy - jobsite goofball

Oakley Jupiter Squared - a job the requires serious focus and discipline, Oakley Jupiter Squared http://www.ebuyaccessories.com

Obtainium - Materials or tools that one may not necessarily have paid for.

ODB - Old Dirty Basterd

OE - operating engineer

Old-Timer - grey haired and outta their time since way-back-when

On The Bubble: - (1) Perfectly level or plumb. (2) Honest. See also: More Than Half a Bubble Off.

One Shot - large hydraulic conduit bender

One Way - only thinks of himself

OO O

Opie - operating engineer (newbie)

OTM - "On The Money" measurement; perfect

Out of your time - finished your apprenticeship

Outage - when a power plant goes out of service for maintenance, or(nuke)refueling

P P P

Pack Sand - shutup and stick it up your butt and pack sand around it

PacPac - cordeless impact driver

Panther Piss - Pb blaster

Peanut Butter - grooved pipe lube

Pecker Tong Protectors - leather gloves

Pecker-head - junction box on a motor where the leads are

Percussive Maintenance - Banging on a malfunctioning device with one's fist or blunt object in an attempt to make it work.

Personal Drainer - plumber

Persuader - hammer

Peter Length - 6-12 inches away "we are just a peter length short"

PFM - pure f**king magic

PH Operator - pine-handle operator

Phase Conductor - something you send your first year apprentice to look for - knowing it will never be found

Phone Booth - port-o-potty on a no-phone allowed job

Phone Booth - porta potty

Pickle Swinger - on-site suck up

Pickpocket - the guy who always borrows money for the lunch truck

Pie Knife - large gauge wire cutter or lopper

Pigeon on a Stick - teriyaki chicken stick off the roach coach

Pile Butt - pile driver

Pimp - person who gets misc. for welders

Pineapple - well-meaning but useless co-worker

Pink Ticket - SMWIA union dues receipt

Pipe Dope - thread lube/sealing compound (Gasoila)

Pipe Liar - bad pipelayer

Pipe Soap - lubricant used to pulled wire through conduit

Pipestein - know it all pipefitter

Piss Ditch - the invert or bottom of the tunnel

Piss Pot - brown wide brim hard hat (a 'bridge' hat)

Piss Test - drug test

Pita - pain in the ass

Plablem - problems on a PLA (project labor agreement) job

Plitter - plumber that comes a jobsite to do fitter work

Plumb Stick - torpedo level

Plumbed Up - set straight in his thinking, in tune with reality

Plumber: - A grave insult to a pipefitter.

Plunger - plumber

Pocket Rocket - pocket level/torpedo level

Pogo Stick - jack hammer

Polish a turd - make shitty work look good

Pookey - duct sealant

Potato Wrench - spud wrench

Pressure Check - callout for everyone to check out the hot chick on job

Promoted to Customer - getingt fired

Promotion Pads - knee pads

Puddlers - laborers shoveling/moving concrete

Pull The Pin - quit/drag Up

Pull the Pin - retire

Pumfakma - pucker up mother f**ker and kiss my ass

Pump Pliers - channellock pliers - 440s 460s 480s, etc.

Pump up the volume: - work faster, work more efficiently.

Punk - apprentice ironworker

Punk - apprentice

Punkin - new apprentice

Pup (1) - young apprentice

Pup (2) - short piece of pipe

Puppy Dick - medium voltage cable insulation

Purple Wire Nuts - management or safety people

Pusher - acts like a foreman to keep guys working, also a suckass

Pylon - worker who stands around doing nothing

Q Q Q

Quarter Labor - worthless labor that's only a quarter of a good one

Queen - someone left in charge when the Foreman has to leave early or is going to take a few days off

R R R

Rabbit Gun - large gauge wire cutters/loppers

Rabbit - scrap copper wire

Rammy - to be in a hurry and rush things, which usually leads to errors and mistakes

Ram-rod - 1) n: same as pusher 2) v: to forcibly push a job forward, often wrecklessly

Ranger - shop rocket/suck pump

Rat Shop - non-union contractor

Rat - non-union on union jobsite

Ratbastard - Ironworkers

Ratchet Jaw - someone who wont shut up

Rat-mart - another name for wal-mart

Rattle Gun - impact wrench

Ratty - work that's done shitty; looks like crap; no craftsmanship, as if a non union RAT did it

Reach Around - a wrap for large pipe

red knot - A knot caused by cutting through a live pine branch.

Red Rodding - downhilling a pipe weld with 5P welding rod

Redass - someone angered to the point that production is severely slowed

Reds - a pair of Red Wing boots

Referdick - refrigeration mechanic

Rembrandt - painter

Rights and Lefts - separate tinsnips - one cuts to the right and the other to the left

Ringer - working a full week.

River Bend - messed up bend on a piece of tubing that gets thrown in the river to hide the evidence

Road Trash - working out of town in another local, or a traveler

Rob Roy (1) - type of feeder cable, typically used in industrial applications

Rob Roy (2) - PVC coated rigid conduit

Rock Smoother - cement mason

Rod God - experienced ironworker or rodbuster foreman

Rod Ranger - welder that insists on saving half used welding rods

Rod Wrench - pliers to tie rebar

ROD - retired on duty

Rodburner - someone who is trying to weld but it aint happening

Rodbuster - ironworker who works in the rebar trade

Roll of Screws - HVAC installer term for duct tape

Roll Up - time to go, end of work for the day

ROMF - "run off mother f**ker"

Root Ranger - weld inspector

Rope - romex

Rug Burner - new guy who kisses up to foreman/contractor

Rug - residential upgrade

Run - to operate heavy equipment proficently, safely and productively

Runner - person who rushes through a job right for the unemployment line/union hall. ("No running allowed"-is my motto)

S S S

Sac Tick - apprentice

Safety Snitch - plant safety man that is just a wholeless suckhole

SAG - stumble around guy [they dont accomplish anything]

Sally - crybaby apprentice

San Francisco Slippers - knee pads

Sand Hog - tunnel worker

Sara Lee - person who loafs around for full 8 hour shift

Sarsy - hangover shits

Sawzmuch - sawzall

Scab (1) - union worker who crosses a picket line

Scab (2) - non-union worker on a union job

Scaff Dawg - acomplished scaffold erector

Scaffoleer - Carpenter

Scarlet Rectumitis - a case of the red ass

Schwenked - getting laid off out of turn (usually after calling out a shoppie or a suckass for being a worm)

Scissordicks - communications worker (aka sparky)

Scumbags - what all trades call carpenters

Scumbuckets - what all carpenters call all the other trades

Security Guard - worker that stands around with his/her arms crossed looking at everybody else working

Serve - when someone attaches cables to rope to be pulled in conduit

sewer surgeon: - One who operates on sewage systems, e.g. a plumber.

Shanty - where we eat lunch and get dressed

Shinning A Turd - taper that makes carpenters shitty drywall look perfect

Shit Block - A scrap block about 12 inches long long. Used to place ontop of portalet seat when having to take a dump.

Shit box - porta-potty

Shit Chaser - Plumber

Shit Fitter - plumber

Shit Pit - another term for the sewage ejector in a building

Shit Sauna - porta potty in the summer sun

Shit The Bed - when a device or other object has stopped working

Shit Tickets - toilet paper

Shitbag - apprentice

Shitrocker - painters who hang sheetrock.

Shitshow - job gone bad

Shoe Shine Boy - person who sucks up to the Man

Sho-Fly - pipeline access road

Shooter - ramset gun

shooter: - A nail gun.

Shop Cat - a steady Eddie, the guy whos been with the shop so long hes never seen the hall

Shop Flop - someone who works in the fab shop that could make it in the field

Shop Rocket - a person who busts there ass for the shop and gets jobs done quickly (a hero more or less)

Shop Stupid - shop steward

Shoppie Shoes - knee pads

Shovel jockey: - A laborer. Also see buck o five calk boy.

Side Cutters - lineman's pliers

Sidewalk superintendent: - The neighborhood guy that comes around

Sidewinder - type of electronically controlled conduit bender

Single Jack - 8 lb sledge hammer

SIWAC - "say it with a check!"

Six Inch Reach-around - imaginary tools that you send a first year looking for

Skid Lid - hard hat

Skid - equipment that comes as a package on a metal frame

Skids - work boots

Skillethead - ironworker

Skull Bucket - hardhat

Slam Artist - electrician who does quality work, but its not pleasing to the eye

Sledge - ironworker's tape measure

Sliver Picker - carpenter

Slug Buster - knock out set

Slug Tit - worthless worker who happens to have man boobs

Slug - slow/useless worker

Sluggo - short handled 10 lb sledgehammer

Slurpee - useless apprentice

Slurtule - someone who is faster then a snail and slower then a turtle

Smoke Test - first time new equipment is heated up

Smoke Wrench - cutting torch

Smoking Lounge - porta potty

Smurf Kiss - when the blue water in the porta-potty splashes your ass

SNAFU - situation normal all f**cked up

Sofa King - so f@#king good at what you do

Sooner - plan on leaving at lunch/noon or sooner usually day before a holiday weekend

Sorepeter - another name for a torpedo level

Spanky - electrician

Sparkfitter - electrician running conduit

Sparkler - welder

Sparky - electrician

Splittail Sparky - woman electrical apprentice

Spook the Book - hang up on a call in to take a new call

Squaw Piss - Canadian version of WD-40

Steady - Union worker who works for the same contractor all the time

Steel Monkey - ironworker - usually connector

Steering Wheel Holder - stupid truck driver

Stemwacker - greenhorn firefighter who when told to "hit the hydrant" jumps out of the truck and literally starts hitting the hydrant

Step Overs - C clamp vise grips

Stew Magoo - shop steward that doesn't see anything wrong

Stew - shop steward

Stick Holder - operating engineer

Stick - Carpenter

Stinger - electrode holder

Stink-pipe: - The soil stack's rooftop waste vent.

Stir The Pot - to instigate

Stool Pigeon - kiss-ass who lets the boss know who is taking too long of a break

Store Bought - organized member who didn't serve apprenticeship

Story Pole - a piece of pipe, wood, or conduit with markings on it used when making the same measurement over and over ex. Laying out hangers

Straw Boss - person pretending to be a foreman but isn't

Stump Jumper - lineman

Stupidvisor - derogatory term used when boss says or does something arbitrary to mess up your workplace

Suck Ass - union worker who never turns down overtime

Suck Pump - shop rocket

Suggestion Sheet - blueprint (usually followed by FUBAR)

Super Tramp - wireman that travels his entire career

Swag Method - Scientific Wild Ass Guess

Swamp Ass - when your sweat/juice all runs down into your pants and underwear...that's having swamp ass

Swamper - pipeline laborer

Swingin Dick - project manager or general contractor (a suit)

T T T

Tack it: - to temporarily affix or secure.

Tampon - plug used to prevent apprentices from dropping shit down boiler tubes being prepped

Tank Shoe - metatarsal boots

Taper - the person taping sheetrock joints

Taponya - "Do you have any tape on you?"

Tardis - porta-potty (UK version of blue lagoon)

Tarpenters - carpenters doing weather protection

Tele Tubby - tele/data technician

Tennessee Tennis Shoes - shmuck who shows up for work without the proper gear on

Termite - carpenter

Testicle Breath - apprentice

The Skipper - job foreman

Thingem - anything that you don't know the name for

Three Wire Monkey - lineman on a pole

Tic Tracer - voltage tester

Ticket Jammer - a person who's a traveller, trying to become a book-one member in a local that is not his home local

Tickle Tester - rookie electrician getting zapped multiple times

Tiger - women foreman on the jobsite

TILAM - "Take It Like A Man!" (Used after getting screwed by the company or the union.)

Time Machine - porta potty

Time - overtime

Tin Basher - sheetmetal worker

Tin Ferries - what Ironworkers call tinners

Tin Fitter - HVAC/R service guy

Tinknocker - sheetmetal worker

Tinners - sheet metal workers

Tinologist - sheet metal worker general foreman

Tinsulator - sheet metal worker who insulates duct when work is slow

Toad - trade member that does the work of another trade and doesn't care

Token - The only Mexican that can speak English that works as a translator for the jobsite.

Tonka Jock - crane operator

Tool Bag - what you say to your tool buddy when your guys are jaggin with each other or worthless person

Top Commie - union president

Topped Out - finished your apprenticeship

Topper - top floor ironworker (anything over 20 floors)

Touchin' Cotton - gotta take a dump as soon as possible

Touching Cloth - I just shit on myself

Track Donkey - railroad track department employee

Tractor Ass - laborer who won't leave the lull

Trailer - an exstension cord

Travel Trash - out of town workers - "travelers"

Triple Nickel - Greenlee 555 conduit bender

Trophy Rack - junk pile of trashed conduit that was bent wrong

Tug-boats - madison hangers

Tulsa Cutter - Mathey Dearman hand crank pipe beveler

Turd Chaser - plumber/pipefitter

Turd Herder - plumber

Turd Puncher - pipefitter/plumber

Turtle F**k - when two hardhats clunk together

Turtle - trade newbie

Turtle - mobile cart used to pull spools of BX from

Two Blocked - no head room when lifting load

Two-block - An unflattering nickname for a crane operator who has, through negligence, hoisted the crane's ball and hook into its boom.

Two-Way Shit Strainer - union draftsman/planner

U U U

U-hoss - hand truck

Up and Down Wrench - hammer

User Problem - A technical malfunction that turns out to have been caused by the user's incompetence.

V V V

Van Dude - HVAC/R service fitter

Van Jag - pipefitter with service van

V-Back - lineman (all muscle, nothin' on top)

Vermetti - jack for hoisting large ductwork

W W W

Walk of Shame - when company fires a manager and escorts him to the parking lot

Wannabe - tele/data tech term for inside wireman

WASP - Welders Against Stupid Pipefitters

Waterteamster - barge pilot

Weasel Piss - WD 40

Weed Weasel - railroad official

West Pointer - electrician that has gone through the apprenticeship

Westcott - adjustable wrench

Whip - welding term for the electrode holder

Whiskey Stick - 4' level

Whistle Bit - to loose track of time and work into or through break or quitting time

Whistle Dick - WD-40

White Leg - carpenter

White Paper - tradesman working for a union shop who is not a union member

White paper - non-union worker paying dues to work on union job

Whitney - hand held punch used by sheetmetal workers

Whiz Quiz - drug test

Whores Antler - the horizontal pieces in a curtain wall frame

widow maker - A poorly-constructed scaffold or staging platform.

Widow Maker - no contact voltage tester (tic tracer)

Wiggly - flex (flexible metal conduit)

Wiggy - voltage tester

Windshield - safety glasses

Windsock - useless worker, stands around staring at other guys working

Wing Nut - jobsite foreman

Wingnut - goofy or not very smart tradesman

Wire Extender - look in your toolbox

Wire Nut - electrician

Wire Puller - electrician

Wire Shinner - electrician

Wire Tree - upright cart used to hold wire reels in place while pulling the wire off of them

Wire Twister - Inside Wireman

Wobble - to cause enough of the workforce to quit the job bringing the project to a standstill

Wobblelater - impact universal joint

Wobbler - universal impact attachment

Wood Butcher - carpenter

Wood Tick - carpenter

Wood Welder - carpenter

Woodcarver - residential electrician

Woodpecker - carpenter

Woodpussies - what ironworkers call carpenters

Woodrat - Carpenter

Worm Bag - Tool box/bag

Worm - someone who doesn't stand up for themselves

Y Y Y

Yagoff - tradesman who is constantly screwing around and doesn't know what he is doing

Yapa - young ass punk apprentice

yard ape - Person in charge of the equipment yard.

yard sale: - A catastrophic crash or fall that scatters one's gear and tools all over the ground as if on display for a yard sale.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
(14 reacties met lagere score weggelaten)

=== THREAD 3dujme ===
SUBREDDIT: r/AskDocs
DATUM: 2015-07-19  SCORE: 1  REACTIES: 0
TITEL: Compression for tennis elbow?
POST (source_id=post):
Does a compression sleeve, like the Tommy copper stuff, provide enough compression to ease the pain of tennis elbow?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

