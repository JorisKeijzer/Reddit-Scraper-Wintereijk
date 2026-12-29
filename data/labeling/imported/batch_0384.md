# Label-batch batch_0384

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
Schrijf het resultaat naar `batch_0384.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(8 threads: 48vu70, 8wwk4z, m8ijgj, sr6pk1, x27squ, 1v3rnky, 1v6n1ki, 10nrtvk).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 48vu70 ===
SUBREDDIT: r/bartenders
DATUM: 2016-03-04  SCORE: 3  REACTIES: 32
TITEL: What kind of shoes do you guys wear?
POST (source_id=post):
So I just started working my first barbacking gig on Tuesday (Thanks for all the help/advice btw), and my feet are killing me. I have some insoles that help a bit, but I was just looking to see what kind of shoes you guys wear.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0n9aua] (score 6, diepte 0) I wear my trusty doc marten boots with some super padded insoles. Can stand for hours, mats or no mats. Pricey but if you're in for the long haul, worth it.
[d0n7gdg] (score 4, diepte 0) [mozo](http://mozoshoes.com/slip-resistant-work-shoes-mens-maverick-canvas-black-black/) best kicks I have ever had for behind the stick. Water proof. Slip proof. Same fit as Vans. They look clunky but you reach a point where you realize you would rather walk when you are 40 than care about what people think of your foot fashion when you are in your 20s. Give them a try. Take 20 bucks every night you work this week and order a pair. I give them my full support and they without a doubt support me.
[d0nhnel] (score 3, diepte 1) Yup, same here, although my next pair (probably in another year or so when I've finally worn through the sole on these) will be the lifetime ones. Like £50 extra but they'll replace them for life. One of the bigger guys at work that gets loaded with the cellar maintenance and keg moving has the steel cap but even the normal ones will stop a lot of injuries. I would say if you've got joint pains - knees and hips I've heard - then docs are too heavy apparently. Not a problem for myself but heard complaints from others.
[d0mzrtd] (score 2, diepte 0) Are there floor mats? Mats are a game changer, I can start feeling the difference on a bare floor after about three hours. This kills the back. Right now I've got insoles in a trusty well worn pair of boots, but as time goes on I think I may finally drop style and go for the old kitchen crocs.
[d0nixsm] (score 2, diepte 2) Barbacking is tough work. Lots of running and stairs ugh. I'd say buy pro converses. You have to get them at a nice skate shop or order them. They have really think, comfy insoles and they're only $20 more than regular cons.
[d0n2gq3] (score 2, diepte 0) Hiking shoes with molded insoles. Right now have a pair of Merrills
[d0nhpat] (score 2, diepte 1) This is how I'm getting around behind a bar. And since they are leather, as long as I keep them clean and retreat then from time to time it just repels all of the beer, liquor and sugar, that rains down on them all night.
[d0mzuxz] (score 1, diepte 1 OP) Yeah, there are mats behind both bars. The problem is that my place has 2 bars. 1 upstairs, and 1 downstairs. I also have to go down another flight of stairs to bring down bustubs (we don't have busboys). So I'm not actually behind the bar a lot of the time.
[d0n1zup] (score 1, diepte 0) i wear asics running shoes.  I originally bought a pair of nike cross trainers because I needed all black and I found a pair at the outlet and it was a huge mistake.

I also got some prescription insoles through my insurance that are nice but the running shoes vs the trainers were a massive difference
[d0n2d95] (score 1, diepte 0) I wear sanita or dansko clogs. They feel great and last a very long time.
[d0n3997] (score 1, diepte 0) Danskos are the shit! comfy and durable
[d0nfvda] (score 1, diepte 1 OP) Wow, I think you really sold me there. Thanks.
[d0nyiml] (score 1, diepte 1) Red Wing iron rangers til I die.
[d0n8cdq] (score 1, diepte 0) New Balance 501s, cheap and comfy..  No floor mats where I work
[d0nfveb] (score 1, diepte 0) 3 hole Grinders
[d0ngo4g] (score 1, diepte 0) Cole Haans black wing tips. I'm in a fine casual establishment and nice looking leather shoes are mandatory. Thankfully the soles/padding on these prevent injury unless I have longer than a 12 hour day.
[d0ni9ml] (score 1, diepte 0) I use [these shoes](http://www.payless.com/mens-able-leather-plain-toe-oxford/76266.html?dwvar_76266_color=black#start=15) from Safe-T-Step. My restaurant is a little upscale so i have to wear the dress shoes, but I'm sure the other Safe-T-Steps work great. I wear mine all the time for doubles and dont have any foot or back pain.
[d0ninhn] (score 1, diepte 0) I wear sketchers non slip. I bought a pair 5 years ago and havent needed to replace yet. $70 well spent.
[d0nl9sq] (score 1, diepte 0) Oh my god. Oooooh myyyy gooood I just found the BEST shoes ever. I thought I would NEVER find comfortable, decent looking shoes but I did just yesterday. I've worn them for two full shifts now and my feet don't hurt for the first time since I started working in bars. 

Found on clearance at Gordmans 
http://i.imgur.com/JmQTf46.jpg

Didn't even need to put Dr. Scholls in them. Hug my feet perfectly and feel like they're already broken in. Can't believe I've never tried a pair of DC shoes before.
[d11qi8h] (score 1, diepte 1) Wait a month and see if you still feel the same
[d11qixf] (score 1, diepte 2) Well it's been 11 days with maybe 2 of those off and still going strong. But yeah maybe once they start wearing down they'll be less comfy. Still more comfortable initially than literally every other sneaker I've tried
[d0nmotu] (score 1, diepte 0) I've just gotten some Clark's recently. Huge improvement over the vans. I almost got Doc Martens, still might, but the boots were a gift. If you're not doing fine dining, clogs are supposed to be great.
[d0np0kf] (score 1, diepte 0) Clarks boots. they are comfy after break-in
[d0nusvf] (score 1, diepte 0) Military boots. I've managed to stand for hours at a time without any mats. The worst part is that due to the lack of circulation and any ability to clean them, they can end up smelling pretty bad without proper care.

No pains anywhere.
[d0nwut6] (score 1, diepte 0) I have super flat feet so I have custom orthotics, but have had decent luck with off the shelf dr scholls.

I usually wear sketchers non-slip shoes, they're about 50 bucks a pair and will last through a solid year of 5-6 shifts a week service. They come in a variety of styles, and work well at the non-slip part.
[d0o2jsv] (score 1, diepte 0) Steel cap mack workboots. They're like a fortress for my feet and can handle regular 15 hour shifts.
[d0okkzr] (score 1, diepte 0) I just wear basic Safe T Step nonslip shoes from Payless. When you're first starting out good shoes can help, sure, but mostly you're just going to need to tough it out for a week or two. You could have shoes made from clouds and unicorn tears and your feet and legs will still kill you since you're simply not used to that kind of running around.

Give it time. Elevate your feet at the end of the day, drink a lot of water. You'll be fine with most shoes and inserts.
[d0onn0e] (score 1, diepte 0) Keens are the most comfortable ones I've ever worn. 3-5 hole low tops. Not incredibly attractive but have gotten me through power doubles.
[d0q07h5] (score 1, diepte 1) amen.  these are the most comfortable non-slips i've ever had
http://www.zappos.com/keen-utility-destin-ptc-slip-on-black
[d0oos0m] (score 1, diepte 0) Danskos. Has anyone mentioned danskos? You should wear danskos.
[d0qx97g] (score 1, diepte 0) I wear Converse, but with those gel insole things you can get at the pharmacy. My feet feel fine, and I stand for 6+ hours and walk a lot.
[d0qxq7q] (score 1, diepte 0) Nike Janoskis, they're a reasonable price, my first pair lasted me 4 years (not in bar work) and my bar pair lasted nearly a year, they're comfy and my feet never really ache, even with no mats

=== THREAD 8wwk4z ===
SUBREDDIT: r/bartenders
DATUM: 2018-07-07  SCORE: 2  REACTIES: 32
TITEL: Anyone found the best shoes for serving/bartending?
POST (source_id=post):
I have to wear all black shoes to both my service industry jobs. I feel like I’ve tried every variety, but have never found something comfy and sturdy enough to really do the trick. 

Anybody have shoes that save their feet from throbbing and arches from aching after 8-12 hour shifts? 

Thanks!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e1zr67b] (score 6, diepte 0) Doc martens. Just get some insoles and you'll look sexy and be comfy.
[e1z78qe] (score 5, diepte 0) Buy two good pairs of shoes and wear each pair on alternate shifts. You find your shoes will last a lot longer and will also will look after your feet better.
[e1z1d4m] (score 3, diepte 0) Danskos are the best imo
[e20aq0k] (score 3, diepte 0) If you haven’t thought about getting orthopaedic insoles, I would suggest thinking about that now (and I’m not talking about Dr. Scholl’s, I’m talking about going to a foot doctor and getting real ones). They are quite costly (around $600 IIRC) but if you have an insurance plan, I think most cover at least $400 of it.

I got them ten years ago and they are still kicking around. Not only do they change the way your feet absorb the constant damage of walking 10k steps in a day, they also change your posture.

Changed my life:
[e1z0ey8] (score 2, diepte 0) It was nike roshes, now it'd be nike free rn?

Like walking on clouds.
[e1z2met] (score 2, diepte 0) Danskos. 

Ugly AF, comfy as hell.
[e2e40q4] (score 2, diepte 1 OP) Haha I love that tag line. Their marketing department should adopt it.
[e1zb49p] (score 2, diepte 0) ASICS Gel Lytes
[e1zka4k] (score 2, diepte 0) i seem to have been blessed with good foot genes. been tending bar for around 15 years and classic vans have always been good enough for me. not calling anyone out for needing different arch support just got lucky. after a 15 hour shift my dogs still bark but on an average 8-9 hour shift i'm good with just regular shoes. 

edit- realized i did exactly nothing to help you or actually contribute to the conversation. 

some of my bartender friends swear by crocs but i can't bring myself to wear them. danska's are pretty solid though.
[e1zn3ne] (score 2, diepte 0) Chuck's 4 life.
[e1zqu7e] (score 2, diepte 0) there are insoles by Dr scholls for standing, they have pressure dots, if def rec them
[e1zvc1x] (score 2, diepte 0) For one I'm a big dude and a been a bartender for several years. My go to have been new balance walking shoes. They come with very effective gel insoles. They come in all black; drawback is they are not non slick. Really tho behind a bar footwear to me has to functional more than stylish.
[e1zxhvi] (score 2, diepte 0) Nike sfb boots...work all day in them
[e214b0l] (score 2, diepte 0) Crocs bistros.  Just trust me
[e2e45ni] (score 2, diepte 1 OP) Haha I looked them up...the ones with hot chiles on them are the sexiest thing I’ve seen in my life
[e21vf6d] (score 2, diepte 0) Crocs, easy to clean, comfy af.
[e2217z2] (score 2, diepte 0) Grafters combat/patrol boots. You can get the same style by other brands but if you polish them regularly they wont degrade and ive never had foot pain after working with them.
[e22boou] (score 2, diepte 0) Shoes for crews. I swear by them www.shoesforcrews.com
[e26vt37] (score 2, diepte 0) vans lightweight models all i use these days...
[e2e3zk9] (score 1, diepte 1 OP) I loved my Nike frees when I had some. Just gotta find them in all black
[e2exlbx] (score 1, diepte 2) You can do the nike id thing on their website and customise them however you want, including all black.
[e1zwm90] (score 1, diepte 1) They are. Solid material that hasn’t shown any amount of wear yet
[e2e3wqj] (score 1, diepte 2 OP) I have a coworker who has suggested these also. Thanks for the recommendation!
[e2e3xf3] (score 1, diepte 1 OP) That’s a genius idea and I don’t know why I haven’t thought of this yet. Thanks!
[e2e42gu] (score 1, diepte 1 OP) Haha you are helpful. If anything, I’ve learned a new phrase to use when my feet hurt. “Ugh the dogs are really barking after today’s double.” Love it
[e2e42wu] (score 1, diepte 1 OP) I’ll look into it! Thanks
[e23fuet] (score 1, diepte 1) Came here to say this. They're also non-slip which is great.
[e2e3w04] (score 1, diepte 2 OP) Thanks! Haha all about looking sexy on the clock. I’ll check it out
[e2e44ev] (score 1, diepte 1 OP) New balances are the tits. I’m kinda worried my employers would say something about athletic shoes, but if that wasn’t a concern, I’d go new balance all the way all day
[e2e3yop] (score 1, diepte 1 OP) As soon as I have real money, I’m going to do this. It’s so worth it to prevent further damage and have to pay the big bucks later on.
[e2e476g] (score 1, diepte 1 OP) I’ve heard skater shoes are great and sturdy for working on your feet
[e1z7moy] (score -1, diepte 0) This question is asked about every month. Try searching.

=== THREAD m8ijgj ===
SUBREDDIT: r/walmart
DATUM: 2021-03-19  SCORE: 4  REACTIES: 32
TITEL: What’s best to reduce foot pain while in ogp?
POST (source_id=post):
I have flat feet, and my feet are literally killing me before I get to lunch lmao. Whats a good solution? Insoles or a specific shoe?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[grhh7xr] (score 15, diepte 0) Quit
[grhi9ld] (score 5, diepte 0) I walk 70 miles a week. 

New Balance are the best. 

New pair every 3 months. I alternate 2 different pairs. This week pair 1. Next week pair 2
[grhyojr] (score 5, diepte 1) Good heavens, invest in some Asics or something.  High-impact running shoes.  They'll last you much longer!!
[grhxyfa] (score 4, diepte 0) First, forget tennis shoes. Get some good work boots. I wear Timberland Pros. Super comfortable. I have worn Keens and they are comfortable also. Georgia's are good too. Steel toes are nice because then you can kick stuff without hurting your feet. And probably some arch support insoles. Good luck
[grhofvw] (score 3, diepte 1) if you're getting blisters... you're doing it wrong dude.
I'm not sure what you do-- but i haven't been getting blisters since my five months working as a cart pusher.
[grhq2l3] (score 3, diepte 0) New Balance is DEFINITELY the way to go.  Asics isn’t a bad choice either.
[gri89to] (score 2, diepte 1) [https://www.stevemadden.com/pages/search-results/quit%20shoes](https://www.stevemadden.com/pages/search-results/quit%20shoes)

&#x200B;

edit: these are here for joke, not a recommendation for working shoes
[grhiar8] (score 2, diepte 1) 70 miles is 112.65 km
[gridhrp] (score 2, diepte 2) I can tell when it's time for a new pair. My knees start to hurt.
[grhujmz] (score 2, diepte 1) Absolutely.  Any pair of decent running shoes work well.  Wearing regular sneakers can still be rough on your feet, with the concrete floors
[gri7ys5] (score 2, diepte 2) Yeah, I have worn $400 sneakers to $20 shoes with good gel soles.  The best I have ever worn were New Balance or ASICS.  They are worth every penny.  Me having Plantar Fasciitis in both feet doesn’t help either.  The New Balance and ASICS both make me forget I have it....most days.
[grhzb31] (score 2, diepte 0) Redwing Boots, don’t waste your time on gym shoes, those are beyond terrible for 8+ hours on concrete.
[grjixzn] (score 2, diepte 0) I wear Brooks running shoes. They’re amazing. The only shoes I’ve ever worn for a long shift where my feet don’t hurt at all afterwards/during
[grk3aa7] (score 2, diepte 0) Honestly, good shoes and inserts, plus taking care of your feet.  I'm taking a break from healthcare and I got used to working sixteen hours without breaks on concrete floors, so I feel for the foot pain.

I love Brooks, Clark's, and of course, Crocs. (They make sneakers and actual professional clogs now!)  Hoka is good if you want to pay for them, and my hubby loves his Timberland Pro boots (he works in the ACC on those concrete floors), but not cheap.

Soaking your feet in Epsom salts and stretching everything out after a shift also helps a TON.  Investing in a muscle roller also helped a lot.

If you have serious foot pain, definitely see a podiatrist.   I thought my feet were just tender and it turned out that I had two bone chips and plantar fascitis in my left foot.  The chips aren't requiring surgery and may wear themselves out, and PF needed physical therapy.

Take care of those feet!
[grhi3e5] (score 1, diepte 0) Stretching, Quality pair of shoes, and Quality insoles.
[grhin7v] (score 1, diepte 1) This. And here's a tip, The higher the number is on NB shoes the more support they have.
[grid9u7] (score 1, diepte 2) Once in a while NB are on sale on eBay for sensational sales. Like 2 pair for $20.
[grhimv9] (score 1, diepte 0) Cart pusher here who walks 14-18 miles daily, I wear two pairs of socks, some nice boots (Survivors from walmart, they're only about $40 but are amazing.) And some nice-ish insoles, so far it has minimized the pain though I do occasionally still get blisters, which I tend to drain then bandage to minimize the pain.
[gri7btr] (score 1, diepte 2) I only get them on my long weeks (as in 5-7 days in a row).
[grihe7i] (score 1, diepte 3) i can't understand bc management always cuts my hours to the point where im not even able to get a lunch.
[grijxik] (score 1, diepte 4) Tell me about it, my store is a shit show, recently one of the cart pushers started Classes again, problem is, he was usually the guy who came in at 10 or 11, so he changed his availability to go back to school instead of firing him or changing the hours of the opener, they have both him and the regular opener Hispanic guy both come in at 7, so we know have 2 openers at 7, to 4, then we have closer come in at 2 to 4, since we have both guys doing the same shift there is no one to cover the closer cart pushers meal and we need either maintenance or someone from front end usually the wco To go out and push carts.
[grivr2s] (score 1, diepte 5) we have this cool hispanic dude who goes from 5am-2pm, which is nice because there's just a load of crap in the parking lot from last night. what i appreciate slightly from management, is how they put us individually between other cart pusher shifts ( hispanic guy starts at 5am or another guy starts at 7, i start 8am, then there's like two cart pushers who clock in the roughly the same time so that the afternoon rushes are controlled, and have a guy clock in at 4pm to midnight). the thing that I hated the most is that management schedules literally the worst people for each time period. 

like we all have that one co-worker who literally does not give a shit about the job, and that type of person is always the one who closes at midnight. he will literally take his 1 hour lunch, his two breaks, and plus 20 minutes for his social life.

i stg if one person calls in, we're fucked for the day, and tomorrow. 
*no carts in the bay*
*60+ carts in the corrails*
*customer-made corrails*
*uncharged mules*
[grjc8d0] (score 1, diepte 6) 5am-2pm cart pusher shift? When does your store open cause that shift would be amazing lol, our earliest is 7.
[grjdemv] (score 1, diepte 7) we open at 7 too. not sure why they scheduled him on a godly schedule, but i theorize that it's to make sure that theres less crap in the parking lot when the afternoon rushes start coming

apparently it's been a tradition for several years at my walmart to leave crap overnight in the parking lot, so they just got a guy to cleanup early in the morning
[grjd62i] (score 1, diepte 4) Start volunteering around the store when it's slow or when there's a lot of cart pushers, make sure they know your reliable, and come to depend on you during those hours then you'll likely not get cut hours. Be sure to also communicate with your team leads and coach, become friends- it goes a long way.
[grje3hq] (score 1, diepte 5) I'm the cart pusher who acts like they pay me 50 an hour. besides, my availability is a 3pm-9pm on the weekdays, and theyre prioritizing me for the weekends when there's hell outside.
[griizbq] (score 1, diepte 1) I wear double socks as well, and I used to get blisters, sounds like your shoes are too tight, I would try out a pair of wide, also labeled E, I have big feet so I wear 13 wide.
[grjdmwy] (score 1, diepte 2) Big feet here too, but nah the shoes fit perfectly- The blisters tend to be in awkward places like the bottom of my toes. I'm sure it's due to the friction from my toes rubbing together so one of these days I'm going to go ahead and try toe-socks and see if those help.
[grsyb4n] (score 1, diepte 1) I wear Viktos “Johnny Combats”. Fit comfortable like Danner boots, lightweight like Converse. Have two pairs, and I rotate them
[griqy28] (score 1, diepte 0) I use shoes called Kuru. They are about 85-150 dollars for a pot. They are orthopedic. I work cap and my other job is at DD and I’ve noticed a big difference in how my back knees and feet feel.
[grk32jk] (score 1, diepte 0) Get a reasonable accommodation to ride on a Segway. Reap the benefits of not walking and also looking like a fucking legend.
[gvil16u] (score 1, diepte 0) See a doctor about it and get custom inserts for your feet

=== THREAD sr6pk1 ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-02-13  SCORE: 423  REACTIES: 32
TITEL: RIP my feet
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hwqb6l0] (score 73, diepte 0) I will never understand why US companies think low wage employees sitting is a sin.

This is why I respect Aldi's.
[hwq84hk] (score 51, diepte 0) lmfao foreal no sitting anywhere
[hwqanvx] (score 28, diepte 0) The blessed step ladders strategically placed around the building help SO much
[hwqiqxv] (score 20, diepte 1) Aldi lets cashiers sit but requires them to scan a crazy amount of items per minutes, or else they’ll get written up! Have you wondered why their cashiers are sitting but moving uncomfortably fast?
[hws7tit] (score 13, diepte 2) No, don't blame the customers who complain, blame the shitty management and owners who think capitulating to their asinine complaints is a good call.
[hwqhggb] (score 12, diepte 1) Perspective.

In retail, they want to present a good face, and sitting is seen as lazy. Shitty, but that’s retail, and you can blame customers (mainly Karen’s) for that).

For warehouse, it’s more liability. If you’re sitting in an active work area, there’s a chance (albeit in some cases, very small) you can get hurt, and that’s the start of legal issues.
[hwr7j9k] (score 11, diepte 1) I got written up for sitting on one while waiting for work
[hws2hk0] (score 11, diepte 0) I was on accommodations, I had a chair on the floor. Managers were surly pissed but there was nothing they could do
[hwsb479] (score 8, diepte 0) America is the only country that had villianized sitting at work. I don't know why so many jobs think it's such an issue.
[hwridlz] (score 7, diepte 0) I almost wish. These mfs at my FC get away with murder. Stealing chairs and tables from the break room just to sit the whole shift at a stow station with a full sled of work.
[hwsbdpk] (score 7, diepte 1) Or, just a possibility, they have an accommodation for a physical injury/limitation that requires them to sit periodically. 

Also, gonna disagree with you on the idea that physically wearing out your work force is "good policy."
[hwqxvhd] (score 6, diepte 0) Seems funny, but makes me sad
[hwqax26] (score 5, diepte 1) Aluminum  gold!
[hwtgs94] (score 5, diepte 3) Way to take it from normal disciplinary paperwork to getting walked out in one foul swoop!
[hwu1ocy] (score 4, diepte 2) At my warehouse there's a manager in front that got his desk customized to where he has to stand up to use it. He was like "If yall have to stand up 10 hours a day, then so do I." I was like damn, thats dedication to the cause but definitely wouldn't be me if I was a manager. Fk that, I'm enjoying that chair😂
[hwsfzl5] (score 4, diepte 3) “The customer is always right!”

Funny how management doesn’t even know the meaning of the same phrases they like to use. Customers are always right when it comes to what they want to buy, and how it’s important to cater to their purchasing wants, not about bowing down to their every wish and command.
[hx6j1zm] (score 3, diepte 3) Honestly, I respect people that lead from the front.
[hwsblpz] (score 3, diepte 1) With how many people apply to Amazon I'm amazed they bother keeping those people. They could more than likely find a replacement in an hour if they really wanted to.
[hwt0v31] (score 3, diepte 3) I got the point you made, but wanted to be sure people maintained perspective. You can't tell who is disabled or hurt at a glance.

Also I think OP was more making fun of management being anti-chairs.
[hwsbv4r] (score 3, diepte 1) I was just about to comment and say how this coment shows just how brainwashed workers are in US into thinking shitty work environments are a positive but then I saw the /s. Lmao
[hwrhr61] (score 2, diepte 2) Don’t sign that shit
[hwsbegh] (score 2, diepte 2) It's easy to blame the Karen but it for sure has all to do with maximizing profits and nothing else. They want you to work as much as humanly possible and don't want anything to jeopardize productivity by even 3 seconds.
[hx1h9zp] (score 2, diepte 1) I had this same level of admiration for European companies treating their employees like human beings until I read articles say they have cashiers sit because studies say sitting helps them scan faster, not for their comfort. Maybe those articles are faulty and biased but it makes sense considering the capitalistic nature of business wanting maximum efficiency with no regard for the worker. The chair, sitting just happens to improve scan rate and comfort is a byproduct they can use as good pr.
[hx2zx2x] (score 2, diepte 2) Honestly? I wouldn't care as long as I got to sit in a chair my legs hurtttt
[hzm3dsh] (score 2, diepte 3) Yeah. Something can be good for both employer and employee.
[hwqvghr] (score 2, diepte 0) LMAOOOOO fr tho
[hwpzney] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[hwthl8z] (score 1, diepte 2) Its worth keeping trash than possibility of a bad press firing them. It costs less.
[hwsc0ht] (score 1, diepte 2) Of course, there are exceptions for those with temp or permanent disabilities, but that's not what OP is talking about, nor was I.  

I think you're missing the point.
[hwtol55] (score 1, diepte 0) Its funny, theyll take away the chairs and tell us not to sit on bins, but then my induct station has 2 bins stacked upside down for us....in the spot where theres supposed to be a chair
[hwu3dnz] (score 1, diepte 0) Just use a tote. Everyone else does 🤷🏻‍♀️
[hws6hq3] (score -6, diepte 0) I think its a good policy.  

Most everyone has to stand all day to do their jobs here.  If we see someone sitting, they're most likely going to be either bullshitting with others, on their phones, or generally pouring salt on our laboring wounds. 

I think no chairs on the floor helps overall morale. It's one small thing that helps us all appear equal in that aspect, we all gotta stand for 10 hours.  except for those in management out of view, in the office, they probably do nothing but chat, have lunch parties, and watch prime video all day while sitting on their chairs /s.

=== THREAD x27squ ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-08-31  SCORE: 3  REACTIES: 32
TITEL: Foot pain ! 😩
POST (source_id=post):
Please help me ! I been at Amazon 9 months now & still having foot pain . How do y’all do it ???

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[imib07y] (score 8, diepte 0) I was having an issue finding the right sock shoe combo and my feet were not happy...about a week ago I gave a ride to a couple who were hiking up the Pacific Coast Trail and she had an extra pair of these socks, called Darn Tough (available at rei for sure) and I am telling you they have CHANGED my life...right now until labor day REI has them on sale as they are a bit spendy but they have a lifetime warranty...they actually encourage you to turn them in for replacement because they study the old socks to see where they are wearing more than others and use that to improve the product!!
[imie2uy] (score 5, diepte 0) I just stopped wearing those safety shews, I wear under armors no one said anything if they did I’d tell em to fk off
[imhxpao] (score 3, diepte 0) Compression socks are a life saver. I also prefer harder soled hiking shoes vs more cushioned shoes.
[imi4507] (score 3, diepte 2) Are you using safety shoes because those from Zappo are not comfortable. Are you able to wiggle your toes easily inside your shoe? Are they wide enough? You should try fitting shoes at the end of your work day. If you know your shoes are the right fit, you might want to get custom orthotics made by a podiatrist because foot pain is usually manageable and you shouldn't need to suffer unnecessarily.
[imibbqb] (score 3, diepte 1 OP) Thank you so much for the info I’m fenna try it I’ll do anything to get rid of this pain!
[imja47n] (score 3, diepte 2) Yes I did and luckily the Keen still fit on my heels, but they also have a cuff around the ankle that keeps them in place. I also bought the Keen Seattle Romeo boots on eBay, again in wide a half size up and they were new. I guess I’m a small person with duck feet, because it’s not just the toes, it’s the whole front part of my feet, super wide and normal shoes just crunch my front bones together. Before this whole safety shoe thing, I was happily wearing Dansko clogs, the clogs that doctors and nurses wear. Unfortunately they do not come in safety toe
[imikji3] (score 3, diepte 0) Get a custom made Orthotics for your feet if you can.
[imi2zu0] (score 2, diepte 1 OP) But we have to wear steel toe shoes .?
[imic21z] (score 2, diepte 0) Extra bathroom breaks, indirect roles, making sure you aren’t in the bottom 5 percent but not that much higher. Epsom salt on bad days.
[imj1qu6] (score 2, diepte 1) When you ordered, did you go up a 1/2 size as well ? I have the timberland pro wide, and I have to use the zen toes and boot socks. My toes are the issues.
[imiwkxd] (score 2, diepte 0) Put good insoles on top of the insoles that you already have in there. Or just go two layers of new, good insoles. My feet haven’t hurt bad since I started doing this. Something about having that second layer.
[imiy57t] (score 2, diepte 0) If i had to guess your doing a lot of walking. if it’s your heel. try not to drive you foot into the ground so hard. plus heel support helps. if it’s the over all foot. Then try some arch support insoles. Also those foam mats do help.
[imj431y] (score 2, diepte 0) Orthodics, soak feet in Epsom salt. Maybe see a podiatrist or chiropractor. I know there is an exercise you can do by rolling a tennis ball with  ur foot.
[imk3hse] (score 2, diepte 2) Do you feel like you have to be politically correct at all times? I think the OP understands what I’m saying. And I realize Zappos are the company not the BRANDS. But all the safety shoes are uncomfortable. Don’t try to belittle others over Reddit.
[imjipsi] (score 2, diepte 0) Darn Tough compression socks and insoles (SuperFeet or Dr.Scholl's) are what relieved mine. I have been at Amazon for five years and these are the only reason I made it this far.
[imjxl5k] (score 2, diepte 0) Advil.
[imhvg02] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[imi33ze] (score 1, diepte 1 OP) I’ve tried compression socks I think it’s these boots & I put soles in them .
[imi5mnr] (score 1, diepte 1 OP) Right I’ve gotten shoes in my size from Zappos not know you supposed to get a size up. So I got me some steel toe boots from Walmart a size up & it’s the same pain I’ve gotten used to it but it hurts too bad that I don’t even want to do anything else when I get off because my feet hurt. & I know some ppl feet don’t even be hurting because they tell me at work so ima take your advice on that thank you so much !
[imih0uu] (score 1, diepte 1 OP) I do the bath salt bath sometimes .
[imikt6m] (score 1, diepte 3 OP) Exactly & they got me for tot & idle time too so I’m trying to stand most of my shift . & yea that’s why I’m still here ! They have too many benefits to let go right now .
[imiggo0] (score 1, diepte 0) What part of your feet hurt? If it’s the front, consider Keen shoes. When we switched to safety shoes everything hurt until I realized I need a lot of room in the front half of my shoe and Keen Utility shoes in wide made all the difference
[imigy2g] (score 1, diepte 1 OP) My heels hurts the front is fine some time I stand on my tip toes a little to help with the pain .
[imihmm7] (score 1, diepte 2) Oh wow! I had made an appointment with a podiatrist and planned to take in my shoes. I was hoping a foot doctor could help. Maybe that would help you?
[immfc7q] (score 1, diepte 1 OP) Okok I will try that
[imj9ows] (score 1, diepte 0) Are you wearing Zappos?
[imk35eg] (score 1, diepte 1) zappos don't make shoes... don't understand why people keep thinking this
[imk5qch] (score 1, diepte 3) you're not the first person to make that statement  :rollingeyes
[imke8fb] (score 1, diepte 4) Uh maybe because at work they refer to them as safety/Zappos shoes.
[imihh72] (score 0, diepte 2) Sad thing is Amazon is one of the better shit jobs when you look at the big picture so a lot of us just have to deal with the grueling nature of it.

=== THREAD 1v3rnky ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-07-22  SCORE: 15  REACTIES: 32
TITEL: New insoles
POST (source_id=post):
New insoles of the same brand.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oz5d1ar] (score 7, diepte 0) How good are those? I use MOVE All Day insoles but don’t want to pay 50 bucks for another pair
[oz5n11q] (score 6, diepte 2) The protalus insoles hurt my feet. I tried them for a month to see if I needed to break them in but it kept hurting the same.
[oz5pevj] (score 5, diepte 3) Yeah same. Protalus are made for supper high arch feet.
[oz78i1b] (score 5, diepte 7) What is the joke bro lmao
[oz8faap] (score 5, diepte 9) Then why even post that meme if it really isn’t a joke
[oz5e811] (score 4, diepte 1) Ur site should offer free insoles if you ask. Just talk to safety.
[oz5h0h8] (score 3, diepte 1 OP) Pretty comfortable got them for 10 bucks they last a good while, had these for 3 months.
[oz5hx57] (score 2, diepte 0) You should get free 60 dollar protalus insoles from zappos.
[oz5lv0y] (score 2, diepte 1) I love my protalus insoles 💚
[oz5mqzu] (score 2, diepte 1 OP) What
[oz5qlcx] (score 2, diepte 3 OP) What do you mean by that?
[oz675vw] (score 2, diepte 5 OP) I know what AI is I'm just asking why does that correlate to the post, are you asking if the photo is ai if so then no its not ai
[oz67do8] (score 2, diepte 2) They do not. The have a high arch support that doesn't "go away" if you feet don't look like the McDonald's arch's. Basically, for protalus insoles to work, your wet foot print needs to look like just the toes and heel, nothing else.
[oz5bgsr] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[oz5wvdo] (score 1, diepte 4) That explains why they work for me. I immediately have to remove insoles from new safety shoes and put those in
[oz8ilxu] (score 1, diepte 11) Bro 🤣 you drop the lamest joke in the world that did not land, not my problem
[oz5mspi] (score 1, diepte 0) Waaay better than the protalus insoles. 

The protalus insoles assume everyone has a high as hell arch foot (kinda stupid) if you don't have a foot that's arched to the point that your toes barely touch the ground, those things dig into the side of your foot aggressively.

Those look like normal insoles. I would choose those over protalus, any day of the week.
[oz5rbye] (score 1, diepte 1) They form to your feet though
[oz6tq8o] (score 1, diepte 3) Nah man. I remember the instructions in the box said something like: “initially may cause discomfort for 2-4 weeks while material forms to your natural arches”
[oz6wkfe] (score 1, diepte 4) If your feet are normal, they dig into the sides of your feet, indefinitely.

If you have a high arch in your feet, you'll be fine.
[oz5pnsx] (score 1, diepte 0) That old pair saw some serious warehouse miles, you might want to check if your boots need replacing too while you're at it.
[oz7w1u4] (score 1, diepte 0) Lemme buy em
[oz8hl2k] (score 1, diepte 0) You need clouds
[oz8fu7m] (score 0, diepte 10) To further have to explain the narrative. I was *hoping* youd at least pick up on that.  But it seems you really want to drag out a dead horse.  So i kept going.  Now the joke is maybe some people really do need a.i in literally everything.
[oz6nakk] (score -1, diepte 2) Me too, t1000 for the win
[oz8e8i7] (score -1, diepte 8) The joke was "do they havi ai?" Because everything else does.  Not really a "joke" per say just a random comment.   Man those new soles sure look comfortable, I hope they're worth every penny
[oz6cen2] (score -2, diepte 6) ![gif](giphy|CtT8N3x1opKRZ3if6Z)
[oz680rn] (score -3, diepte 6) No...  do the soles have ai?  If they dont amazon needs to up their shit.
Honestly, im talking out of my ass
[oz5k05f] (score -4, diepte 0) Do they has ai?
[oz5nun0] (score -6, diepte 2) A.i.  do they have it?
[oz5ra7f] (score -7, diepte 4) Artificial intelligence

=== THREAD 1v6n1ki ===
SUBREDDIT: r/Warehouseworkers
DATUM: 2026-07-25  SCORE: 13  REACTIES: 32
TITEL: Shoes for work. I’m desperate.
POST (source_id=post):
I’ve been obsessively searching the internet and locally for shoes with leather uppers for work. I’m only doing 10-11 hour shifts but my body is falling apart and I’m only 30 years old. I keep thinking I’m just being a baby but I’m a completely different person I don’t want to be.   
Basically, I need better shoes and inserts because my feet, ankles, knees, back hurt so bad I can’t sleep at night or move around hardly when I’m not at work. I’m putting in 15-20k steps a day and after a few hours I’m moving extremely slow and I feel like I look weak and people think I’m a sissy. These guys are way tougher than I am I’ll admit.   
I’ve seen the brands orthofeet and dr feet with mixed reviews. I don’t care how much they cost at this point. I just need something better. Most I’ve spent on inserts is 65 (superfeet brand) so far and they seem ok. Way better than dr scholls inserts. I don’t have wide or narrow feet (I’m pretty sure).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ozvbibn] (score 5, diepte 2) It will. I’ve been at my warehouse since 2013 (I’m a desk jockey now but I was in the warehouse for 10 years). When I first started, I’d get home, shower eat, pass out and my feet always hurt even on the weekends. But after a while you get used to the steps, just like anything else. Don’t think too hard about the shoes, just make sure they have arch support and feel relatively comfortable. Your feet will get accustomed to walking more, I can promise that. 

And don’t go too hard on exercises, you’re getting plenty with all the walking and your muscles need to recover in your off time. Stretching is definitely good though, especially before work.
[ozrwfdh] (score 4, diepte 1 OP) Not as crazy as them having a star rating for high class dining establishments lol
[ozrr4lm] (score 3, diepte 0) Sounds crazy, but michelin makes work boots. I'm 40 and these have been the best so far. Didnt even have to change the soles. Had them for maybe 1.5 years and still great.
[ozrtr10] (score 3, diepte 1) Can you not just buy gabapentin online anymore?
[ozsynaa] (score 3, diepte 2) when i was a younger man i played a lot of softball and hockey. when i hit my 30s i found i needed to stretch not just before games but also after to help reduce soreness. maybe try a little post work stretching.
[ozscin0] (score 3, diepte 0) Not the shoes... get the insoles
[ozrpi4c] (score 2, diepte 0 OP) Is there any stretches or exercises that yall recommend? Im doing the calf raises and pretty in depth full body stretching. I guess I’m hoping for some special secret tips as foolish as that might sound. I really am desperate lol
[ozw8iye] (score 2, diepte 1) I'm flat footed and have plantar fascitis as well as having injured my back a few years ago. You might be doing some of these already but they've worked wonders for me. 

Freeze a water bottle and roll your feet on it after work everyday. A tennis ball or something similar feels good to roll into your arches. If you have a bathtub, take a good hot soak with Epsom salts. Basic ones are fine but I'm in love with the nice Dr. Teals salts. They have lavender scented ones and actually make a foot soak epsom salt that's like minty or mentholy that feels real nice on sore feet. 

Brace your hands against the wall and position your legs like you're doing a lunge. Do about 20-30 heel raises with your back foot. Swap sides and do it on your other foot. 

How's your posture? Toe touches are a wonder. Even just bending over as far you can and let your arms hang loose.
Interlock your fingers behind your back and keep your arms straight. Straighten your back and push your shoulders back.
Laying on a hard floor after work can be amazing on your back. Keeping your arms flat by your side, raising them straight above your head flat on the floor, keeping your legs flat, bend your knees up. They all feel a bit different and help stretch you out.
"Happy baby" stretch is great. Like you lay flat on your back and pull your knees to your chest, wrap your arms around, and gently roll a little side to side.

Does your work have daily shift stretches? If they don't look up a basic stretch routine and do it every day before you start your work on your own. I've worked at two warehouse that have some kind of EMT/PT on staff. My current work has an "injury prevention specialist" and she's amazing at recommending stretches and exercises to help people put when they're sore and have strains. If yours has something like, please don't hesitate to ask them for advice. 

Place your hands on either side of a door frame, bend your elbows and lean forward without moving your feet so you're like bracing/pushing your shoulders backwards. Feels good on the shoulders and back. 

Basic yoga is great to vary a stretch routine. I do a normal stretch routine everyday but added some yoga poses into it. 

If you're new, give yourself time to adjust. It can take a few months. Aleve and heating pads were a life saver when I started.
[p05grma] (score 2, diepte 3) I don’t know who downvoted you, seems like a legit answer
[ozskyh0] (score 2, diepte 0) Truck driving pays 45-55k first year. You are not home much and can live in a hotel during training and in the truck the rest of the time and never pay rent or rent related bills again and just stack cash in the bank. If you are drug free for at least the last 4 to 5 months and have a clean driving record. It is lonely and it is 11-14 hour days with 10 hours sleep time daily and at the end of 5.5 days you have 34 hours off to reset your 70 hour clock to restart the next week. It is a way out of low income paying jobs and a way not to pay rent. It is literally house money in 5-6 years and local driving after that. 60-65k second year. and 10k more third year. Good luck and I wish you have good rest.
[ozsoyc3] (score 2, diepte 0) I just switched to superfeet insoles myself and the support and has been helpful I average 22-25k steps in 8 hours and one thing I’d look at is are you eating well and hydrating enough? I’ve been on a weight loss journey while doing this new job so just eating better has been very helpful as well for keeping the energy up. If I start feeling sluggish I’ll eat a clif bar or some protein bar or a bag of skittles to get through the last couple hours
[ozw1816] (score 2, diepte 0) Sometimes shoes stores have a sales person who can do a foot scan to see what shoes work best for you warehouse work can be brutal good luck hope something works out for you.
[p3n8rnh] (score 2, diepte 0) I wear Ariat work boots and they are the most comfortable shoes I’ve ever owned. Bought them at Tractor Supply.
[ozsols1] (score 1, diepte 1) I do calf raises. You could cut diamonds on my calves.

\[IMG-2155.jpg\](https://postimg.cc/zLk9k8cx).

Also what size are? I have a pair of redwings in size 13 I’d trying to get rid of. Redwings are great boots. I just don’t like them. I haven’t broken them in yet. Probably wore them for a week, for half a shift a day. The break in period just sucks.
[p08oy41] (score 1, diepte 2) Well its not as crazy as you think. They made that as a way to get people to cross country travel ie use their tires up to buy more tires.
[ozyfjrh] (score 1, diepte 1) Which one do you recommend there’s so many
[ozyjy53] (score 1, diepte 2) >I have the Michelin® Sledge Steel Toe Metatarsal Work Boots 6". I do factory work so they require the metatarsal.
[ozrrkar] (score 1, diepte 0) I went to the pain management clinic and they prescribed me gabapentin. At least I can sleep at night.
[ozru3n3] (score 1, diepte 0) What kind are you wearing now?
I would recommend Keens
[ozrw9l6] (score 1, diepte 1 OP) Brand is called Eddie Bauer. I’m checking the brand you recommended right now. https://www.kohls.com/product/prd-6137112/eddie-bauer-stahl-peak-mens-leather-boots.jsp
[ozrxlvm] (score 1, diepte 2) I have worn that type of work boots (moc toe) before and hated them. For me there is no support in the ankles.  
You have to wear leather?
[ozs970d] (score 1, diepte 3 OP) Yeah, my position requires leather uppers unfortunately.
[ozry23q] (score 1, diepte 1) I too wear keen but I don't really have to walk much at work.
[ozrwoxl] (score 1, diepte 0) how long have you been doing this kind of work? it can a body time to adjust to it.
[ozs9j33] (score 1, diepte 1 OP) Only 4 months now. I’m hoping my body is still adjusting. I feel confident that if I stick it out it’ll get better.
[ozs61j0] (score 1, diepte 0) Go to a Red Wing shoe store. They are a full service shoe store. Their shoes are expensive but are worth it.
[ozsfygd] (score 1, diepte 1) What does this mean?   They check my oil too?
[ozsp0vk] (score 1, diepte 1) Yeah. I actually have a pair of redwing electrum #5611 I’m trying to get rid of. They’re size 13. Basically brand new, I haven’t broken them in and only wore them a handful of times.
[ozsh9i0] (score 1, diepte 0) r/boots r/workboots
[ozskwwe] (score 1, diepte 0) New Balance Fresh Foam comp toes. Amazing!
[p2ijb4o] (score 1, diepte 1) I've tried superfeet before (both the orange and green insoles) and they felt like there was barely any cushion at all. Good support but the bottom of my feet feel beat up wearing them.

My favorite shoes are Hoka (a lot of softness and bounce) but my employer requires a hard toe shoe or boot so that's not an option.
[ozsqcit] (score 1, diepte 0) Did you just start the job. I'm 43. It took my feet and body a solid 90 days to stop hurting so much and adjust to 12-20k steps and all the new movement. At this point I have a pair of Keen safety shoes with some Dr. Scholls "Walk Longer" inserts and my feet stay pretty comfortable.
[ozswsft] (score 1, diepte 0) Chelsea style slip on work boots are amazing.

They’re often very comfortable, often lighter in weight and take next to no time and minimal effort to put them on before an early morning start when you’re still waking up. 

And they slip right off when you’re get back home.
[ozuubg2] (score 1, diepte 0) I use megacomfort brand insoles.
[ozv65uy] (score 1, diepte 0) Keen brand 'Dover' boots extremely comfortable and durable
[ozv6ays] (score 1, diepte 0) Sketchers! I was a receiver in a warehouse and walked up and down and these shoes are clutch. The are the Cankton shoes.
[ozwwlrf] (score 1, diepte 0) The thing about shoes is everyone is different. I wear only OCs my hubby only wears sketchers.

 On a side note when my legs and feet started hurting really bad i started using creatine. Now they feel so much better. I can actually walk when I get up the next day. If you're hurting that bad it may be something to look into.
[p03ners] (score 1, diepte 1 OP) Interesting! That’s a new kind of suggestion. Will definitely look into that 🙂
[p09ys2u] (score 1, diepte 0) How much u weigh ? Use to search all over for relief for back pain and foot pain before losing 70lbs , all the pain a lot of the time is related to inflammation and being overweight !
[p0bt586] (score 1, diepte 1 OP) I’m about 130 and 5’11. I think that it part of the problem though. I need to gain more muscle to support my body better. I’ve lost about 7 pounds since starting the job and try my best to snack and even use mass gainer shakes every day. I’ve always had this damned metabolism.
[ozsqth5] (score -1, diepte 2) Walking into a Red Wing Shoe Store centers around the signature "Ultimate Fit Experience," featuring high-tech foot scanners, specialized digital pressure plates, and trained staff who measure your arch, size, and gait to recommend optimal work or heritage boots. 
The In-Store ProcessDigital Foot Scan: Specialists have you stand on a specialized scanner to map your foot dimensions and weight distribution.
Personalized Recommendations: Staff use scan data to match you with specific safety-toe, waterproof, or heritage models.
Insole Matching: Recommendations often include custom or prefabricated insoles to fix alignment or discomfort.
Ongoing Perks and ServicesFree Lifetime Maintenance: Most stores offer complimentary boot oiling, conditioning, and replacement laces for the life of your boots. Repairs: Many locations facilitate professional resoling and stitching repairs to extend your footwear's lifespan.

=== THREAD 10nrtvk ===
SUBREDDIT: r/Construction
DATUM: 2023-01-28  SCORE: 3  REACTIES: 32
TITEL: Is this just bad ventilation? Happening after normal length showers with fan on (fan works and vents fine but is a few feet away)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j6amrme] (score 19, diepte 0) Try replacing the bathroom vent with a bigger, faster, more powerful one.
[j6aodkd] (score 6, diepte 0) Need more CFM
[j6aojgp] (score 5, diepte 1 OP) Yeah I suppose that’s the only answer really.  Thank you 🙏🏼
[j6ax670] (score 5, diepte 2) I highly recommend going into the higher tiers (I know Panasonic makes some great models). 

Self functioning, impossibly quite, detects motion or moisture and responds correctly etc. 

If you can afford the $100-200 increase over a basic Broan - the whole room will be better off for it imo
[j6ai8t0] (score 4, diepte 0) Is the ceiling cold?
[j6aj3j9] (score 2, diepte 1 OP) Not unusually.  It’s on the first floor of a 2 story and in the middle of a house
[j6as8wz] (score 2, diepte 0) Could use bigger fan, but also make sure the fan is properly vented, that the ceiling is properly insulated and that the fan is ran for 15minutes after your shower is over.
[j6bhllk] (score 2, diepte 1 OP) It’s drywall.  Built in the 80s I believe
[j6bbf0l] (score 2, diepte 0) Make sure vent flap is opening up and not taped shut from packaging.
[j6d4f9e] (score 2, diepte 0) In this thread, the best comment so far was the guy who just asked if the ceiling is cold. That’s where you start.  I recommend calling your utility company and asking them if they have any cost sharing programs that would help you pay for a complete energy audit.  The best energy audits include a pressure door test and may be going around with an infrared camera or smoke source looking for all the leaks. A good energy audit also takes infrared pictures of your existing situation.  In a house that has never been detailed to prevent “stack effect” the cumulative leaks often amount to a window being open.  So if you want a full and complete answer, that’s the way to get it.   My baby step answer is to go back to that ceiling. To really know if you have a surface that is excessively prone to condensation you have to know what’s going on behind the finished surface.  You could easily have spaces between the ceiling joists that connect to an outside wall with little to no insulation.  If that’s the case, the air just on the other side of your bathroom ceiling could be considerably colder than your 65° on the thermostat.  If you have some DIY home remodel skills, maybe you can figure it out without the professional audit.  If your “ thermal envelope “ really does go around your bathroom ceiling to protect your bathroom ceiling from colder temperatures that it’s time to look at ventilation.  It’s true you need make up air for an exhaust fan to work and it’s true that a bigger exhaust fan will move more of your warm house air into your bathroom to evaporate the moisture off the ceiling.   In my opinion, those solutions are like using a bigger bucket to bail the boat instead of finding out how bad the leak is and fixing it first.  BTW, Have you verified that the vent pipe and exhaust port are not blocked up with a bird nest or wasp nest or dead squirrel or something?
[j6d8n7g] (score 2, diepte 1 OP) Going to get into the attic today and make sure that vent is pushing air all the way up but no obstruction at the vent itself after pulling it and checking there.  The cold air between the joists seems plausible.  Maybe I’ll pull the vent out entirely and see what the insulation looks like between the joists holding it.  Should give some idea at least.  Probably going to replace the vent regardless.  Fan works fine but it’s def a lower end broan and just testing it with a piece of tissue paper last night revealed it’s really not sucking much air. Some for sure, but it’s pretty weak
[j6d9dzi] (score 2, diepte 3 OP) Thanks.  I will update if I find anything interesting.  Appreciate the detailed post!
[j6d9vf7] (score 2, diepte 3 OP) And just to add more weight to the cold air theory, I’m realizing that I don’t even always run the fan in our master bath and I get nothing close to this level of condensation.  It’s a bigger bathroom so it definitely dissipates more but I agree it seems like more than just a weak fan issue
[j6d5446] (score 1, diepte 2) Assumption, see my comment elsewhere in this thread
[j6d52nk] (score 1, diepte 1) First things first. Best answer.
[j6akzc1] (score 1, diepte 0) Yes
[j6b4ig8] (score 1, diepte 0) Is the ceiling plaster? Is it an old house?
[j6b5ej8] (score 1, diepte 0) Bigger fan and maybe turn the heat up a bit before showering if you keep it cold inside? I have a friend who keeps his house at like 50 degrees. Everyone there takes long hot showers to cope in a pine board bathroom. Everything gets soaked because it's so cold. Drives me nuts lol
[j6bhpej] (score 1, diepte 1 OP) That’s a thought. We keep it around 65 in the winter so not too cold but not super warm either
[j6bi2pa] (score 1, diepte 1 OP) Yeah I pulled the fan out and checked that the vent was working properly without obstruction.  Seems to be
[j6bcgqp] (score 1, diepte 0) How long does it stay wet?
Does it dry out if the door is open?
Does the door have a gap at the bottom?  There needs to be some way for the bathroom to get makeup air.
[j6bhu7s] (score 1, diepte 1 OP) It drys out eventually but it takes a bit as it gets pretty wet.  There is a gap under the door yes
[j6bfssu] (score 1, diepte 0) Can you crack a window while showering?
[j6bhxto] (score 1, diepte 1 OP) We could but it’s also winter here so would be pretty unpleasant when you get out of the shower.  But doable yes
[j6bkzno] (score 1, diepte 0) Does the fan have a sufficient make up air source to replace the air it's pulling without it trying to pull on a vacuum?
[j6bn8hn] (score 1, diepte 0) Look into a heated fan
[j6bphmv] (score 1, diepte 0) You can’t push air out if there is no air coming in from somewhere. But opening a window and allowing cold air into the bathroom could make it worse. Better your make up air comes from the house. That is a lot of moisture
[j6bx77y] (score 1, diepte 0) Go with a higher CFM Panasonic fan. If you have an existing 4 inch duct, upgrade it to a 6 inch duct. Less air resistance and less back pressure. Fan will be way more effective. 

Avoid any sharp bends and have at least 16 inches of horizontal duct as it exits the fan body for the airflow to be able to gain enough velocity before going up (if it’s exhausting up).
[j6d8uhp] (score 1, diepte 2) Good luck, I’d be interested to hear follow up
[j6d9pdb] (score 1, diepte 4) You’re most welcome, by the way, does your house form  icicles in the winter?  If yes, check out this article… for an open attic an easy thing for any DIYer. https://www.familyhandyman.com/project/how-to-seal-attic-air-leaks/
[j6d66zu] (score 1, diepte 0) Does it happen only after showers? Could also be ductwork condensation if you have cold air infiltrating your walls, traveling through your floor joists.
[j6d7g5k] (score 1, diepte 1 OP) Yeah definitely just after showers

