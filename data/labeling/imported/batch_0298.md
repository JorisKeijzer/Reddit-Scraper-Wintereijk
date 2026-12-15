# Label-batch batch_0298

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
Schrijf het resultaat naar `batch_0298.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: jvahyz, 1s8idud, u1xun1, 1fnysp2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD jvahyz ===
SUBREDDIT: r/AmazonFC
DATUM: 2020-11-16  SCORE: 34  REACTIES: 40
TITEL: Six feet rant.
POST (source_id=post):
So my friend got moved to six feet team and omg that shit is so corrupt. Not only do they get paid the same amount as us but they also get extra benefits. Their manager buys them lunch every so often for one. We’re talking buffalo wild wings, earl if sandwich ect. They also get free t shirts and extra raffle tickets. The worst part is, my friend told me her and several others of em like to take NAPS in the bathroom. 10-20 minutes long at several intervals. They’re all so incredibly lazy and treated so nicely its just disgusting and pisses off people like me who works hard and have no energy left when i clock out EOD. It makes it worse when i recognize some of em because i used to work with them knowing how awefully lazy they were on the floor. Half assing their jobs, texting all day, getting others to do their work for them or fix their fuckups. And now theyre treated like angels.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gcildfm] (score 31, diepte 0) It’s always the useless ones that get easy work. It’s bullshit
[gcj3inb] (score 18, diepte 0) Okay I’m hung up on the napping in the bathroom part. I couldn’t take a nap in the bathroom if I tried, and I don’t even want to.
[gcir9bf] (score 13, diepte 0) Damn just wait till somebody tells this guy about bezos
[gciwhgv] (score 12, diepte 0) ya'll complaining on here are DUMB AS SHIT, i'm sorry to say. In all seriousness, if ya'll are so SMART like some of you claim why can't you emulate these lazy peoples behaviors and get moved to greener pastures as you claim ? Or are you too dumb to do that? I work in pack AFE and guess what i did yesterday ? Ill tell you what i did ...After my name was called for high pack rate for one period i sat out the rest of the periods and slowed down my roll in a major way so at the end of the day im not at the bottom 5% nor at the top of the productivity stats. maybe that's what ya'll need to do instead of being at the TOP and making the same money as the person who is in the bottom 6% and still has their job and making same as you but not complaining as much as you because they didn't absolutely WRECK their bodies like you did. If you want to wreck your body start your own business, until then work like an employee not like an owner.
[gcj4vds] (score 9, diepte 1) Pacing yourself is child's play. How do we trick our managers into buying us buffalo wings?
[gcir74d] (score 7, diepte 1) My theory on that the useless ones don’t do good enough jobs so they get easier shit while us who can actually pull our own weight or the weight of others never get easy tasks
[gcis5ss] (score 7, diepte 3) Want me to piss you off even more, there are people who make more as seasonals then you as a blue badge, and you won’t reach their pay grade because they got hired on with that pay rate, for example some wearhouses I see you make about a 1.75 more an hour after being there for 3 years let’s just say you make 15, there’s seasonals who do the same job as you WHO MAKE 18
[gcjlp70] (score 6, diepte 1) r/iamverybadass
[gcjp9j5] (score 6, diepte 2) lol sorry I know I sound like an asshole but I'm just tired of the newbies working like a fucking SLAVE ... for what ??? I've been in AFE for 2 years now and want to be absolutely mediocre with my rates maybe even slightly lower as long as I'm above the 5% and get the SAME PAY as the top packer.
[gcjncz5] (score 6, diepte 0) YO THATS WHO IS IN THE BATHROOM WHEN I NEED TO SHIT
[gck3eth] (score 6, diepte 0) Man if you think that's good you've never been AFM.
[gcj0ux6] (score 5, diepte 2) It's not a theory, they can't fire those people without an excuse so they have to do something with them.
[gcjgm4y] (score 5, diepte 3) At will employment though. As long as they’re not fired solely for being a protected class, Amazon can fire you easily for performance issues. But this wouldn’t apply to the few states what aren’t at will.
[gcjgeis] (score 5, diepte 1) Ikr, how can you even fall asleep in a restroom of all places. A public one  at that
[gcil5f8] (score 4, diepte 0) You couldn't give me a damn raise to do that job. 

Other people on here have said the useless ones are often the ones that get that position.
[gcisg41] (score 4, diepte 4) I’ve been there 8 years. I make $16.80. It does piss me off knowing someone that don’t give a shit is making 18 plus a fucking large sign on bonus. It’s telling me that I ain’t worth shit to these people even tho I’m very knowledgeable at almost everything in the building.
[gcjkqz0] (score 4, diepte 1) It’s usually the loud mouths.  The squeaky wheel gets the oil.  The people who keep their head down and churn out the best numbers go no where.
[gcirk3s] (score 4, diepte 0) Seems like Amazon's version of the military "sgt major driver" lulz
[gcj7itr] (score 4, diepte 2) TENDIES TENDIES!!!!
[gcjtiai] (score 4, diepte 3) You got a point. I’m not gonna stress about other people when Im just gonna go home and forget about this place anyway
[gcirwnx] (score 3, diepte 2) Ugh...so frustrating. Drives me stupid. It’s a bitch to see all these people not working while I’m busting my ass just dying to be recognized for all I do. Im not asking to for a raise or anything, just a little appreciation. But of course, all the appreciation goes to people that never work.
[gckbxcr] (score 3, diepte 2) for real. it's the only way at amazon. the place is too freaking big with basically non-existent human Interaction to get noticed for any 'good' you are doing. I'm just there for the paycheck like everyone else not any laureates. we work in a fucking warehouse/factory where one doesnt even need an interview or resume to get in.... stop acting like y'all are finding the cure to cancer or some shit with your 'efforts' hahahaha
[gclya27] (score 3, diepte 2) I'll share something personal, I was in my feelings a lot too when the rebinner was lazy or the person packing next to me was lazy or the inductor was lazy or the water spider was lazy or the AM/PA was playing favorites. guess what.. there will ALWAYS be a reason to be in your feelings about. Until the day I decided to see things differently and just control what I could control. Now IDGAF what other ppl are doing. when I go into the FC my goal is to be just above the 5% and do the least harm to my body, that means sit/lean on the work desk as often as possible without getting caught to give my legs a rest and just focus on being absolutely mediocre. thats what I focus on putting my energy toward and guess what ? I feel GREAT through the shift and after the shift.
[gcj1o06] (score 3, diepte 0) Do you want to harass people to follow instructions all day? Welcome to ignored commands, annoyed looks, and general disdain. Seems pretty shitty to me. Also, what happens if and when the pandemic 'ends'? But hey a jobs a job. And they pay you to exchange your time for the task. I wonder what the turnover rate is for the covid team?
[gcjgenr] (score 3, diepte 1) Are you kidding? You're comparing ware house workers and drivers who work non stop for 10 hours to someone who just stands there and talks? Warehouse workers and drivers should be making double what these managers make. They don't do shit
[gckwhxn] (score 3, diepte 1) Lmao don't tell him; he'll detonate.
[gcjkx0d] (score 2, diepte 2) This is so true. I see so many awesome people be looked over.
[gckvl0r] (score 2, diepte 1 OP) I actually dig the work because i like the excersize. My body is all good, but it’s irritating when you have a fat slop ass lazy mf with a weave on, telling you how to do your job right after they just took a ten minute nap in the bathroom and complain about team members not social distancing saying we’re “dumb”.
[gclul4k] (score 2, diepte 1) Damn i wanna be mad,  but I respect this 💯 

Like... I'm usually in my bag about this shit but I can't even disagree with this.
[gcjifwi] (score 2, diepte 0) Okay, I don't know if I consider napping in the bathroom to be a perk, but I'm with you on the rest.
[gckvrdd] (score 2, diepte 1 OP) Yeah we win tvs and computers n shit bro. Im not joking either. Shitty part is though, all the social distancing team wins the shit because theyre the only ones really getting tickets
[gck3mru] (score 1, diepte 5) What state do you works in?

I'm at 3 years in Minnesota making almost $19
[gck7mqc] (score 1, diepte 6) Kentucky
[gcjljmw] (score 1, diepte 2) Sort of like a reverse Peter's principle. Where you get promoted for being too incompetent at your job
[gck6u3f] (score 1, diepte 1) Louder!!! #TeamLazy #Teamalwaysontheirphone #Teamdoesenoughjusttogetby
[gckfhg2] (score 1, diepte 3) Period
[gckvekc] (score 1, diepte 1 OP) Dude they do it. Mainly the girls, to my knowledge.
[gcl73q3] (score 1, diepte 2) Weird lmao
[gcjzrc2] (score 1, diepte 0) ....Y'all get raffle tickets?
[gck6dqt] (score 1, diepte 0) Lol I honestly stopped reading at lunch. My fatass might actually just join afterall😂😂

=== THREAD 1s8idud ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-03-31  SCORE: 22  REACTIES: 40
TITEL: My damn feet are on FIRE
POST (source_id=post):
Bought shoes and then bought insoles, neither of these mf are helping a bit lol

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[odgxld5] (score 15, diepte 0) the shoes do need to be broken in first. mine were straight up choking my feet at the middle until day 4
[odgyo7u] (score 5, diepte 0) Make sure your safety shoes are a 1/2 size bigger than your street shoes.  Your feet will swell throughout the day.
[odh1sd7] (score 5, diepte 0) Seriously too anyone who has this issue try compression socks Sketchers Memory foam Slip ins shoes... Works wonders for me.. I just keep my composite toes shoes in my book bag at all times... My site doesn't stay on your ass about it and each site can vary but if you can trust this works wonders...
[odj2frp] (score 4, diepte 2) if you using insoles get a size or 2 bigger.  There was another post the other day of an Amazon employee on reddit stating his toes turn black/blue after a 10++ hour shift.  Them toes are changing color cause there is no blood circulation going to them cause his toes are scrunched up in his shoe.  Could lead to more serious issues later.
[odhdqgb] (score 4, diepte 0) Yeah as others said compression socks. They worked for me. Also hot/warm epsom salt baths at home help too, you can just dip your feet too.
[odgyob2] (score 3, diepte 1 OP) That’s how it feels at the moment but the insoles make them even tighter. I’ve been thinking about getting another pair but a size bigger to see if that would help any.
[odhjip5] (score 3, diepte 4) The Reebok flex weave  is comfy.
[odh1f5c] (score 3, diepte 1 OP) That’s where I messed up, I got the same size as I normally wear.
[odh19ue] (score 3, diepte 1 OP) Brother samee. As soon as I got to the car these things were off. I got the volcom high tops and 4d cloud insoles cause everyone said they were like walking on clouds.. idk what clouds these people are walking on but this ain’t it lol
[odh2gvj] (score 3, diepte 1) Stack that UPT PTO most jobs in this world you can't just leave early when you want too and have to work the full shift and most jobs don't pay you go home early like amazon does... So be smart and stack that shit bro.. Like right now I hot 37 hrs UPT 12 hrs PTO... Soooooo much easier when you do this strategy for 2-3 months straight..... You be so much happier less stressed...
[odh3bka] (score 3, diepte 1 OP) I’ll keep this in mind if these shoes don’t work out. Our site isn’t bad but we have an older woman who goes out of her way to report people for whatever she can find. She already reported me on my second day for my hair barely slipping past my shoulders and I was coached yesterday. I’m sure if she noticed the shoes she’d report me for that as well lol
[odheurk] (score 2, diepte 2) Definitely go a size or 2 up and get 4D technology cloud insoles. They're like memory foam for your feet and a life saver.
[odhkabv] (score 2, diepte 5) Those cloud soles really work? Do I need to size up my shoes for them? I like my Keens, but  can't find a good insole
[odh24vc] (score 2, diepte 2) Haha 😆...I'm a girl btw 😉. But yeah I've been in these Reebok's since the beginning of the year, and I still haven't broke them in yet 😭
[odh3rq6] (score 2, diepte 3 OP) My bad lol I call everyone brother for some odd reason, trying to break that habit 😅
[odh07hn] (score 2, diepte 0) I have my new shoes sitting in a box since last week.  I looked at them and thought, "nah".

I already didn't want to go into work, but I was not ready to break in shoes again.  I also need to save this upt because last time they had me crying 😭

Edit: thought
[odk6tp0] (score 2, diepte 2) Yes, I totally understand and I am 32 so this is the first job I ever worked that was so flexible.  Unfortunately, I've had some serious stuff happening lately and had to use my time.  I'm blessed to have intermittent time.  I don't know how I would be able to do this right now if I didn't.  Of course, I only use the intermittent time for when it is needed and for what it is approved for.
[odh3vnr] (score 2, diepte 2) Yeah definitely don't do that... I really hate hear that she is so petty 🙄 idk why people have try make others lives so difficult just because they have the authority to do so and we just have to smile and bite our tongues so we can keep our jobs and pay bills... Sure hope things get better for you... try find compression socks and memory foam insoles and put them in you work shoes it will help 👍🏻
[odh9vas] (score 2, diepte 0) Compression socks while you sort your shoes out. They’re relatively cheap and will help now and later when you get a better fitting shoe. A lot of foot pain is swelling and compression socks are designed to reduce that
[odhfxeo] (score 2, diepte 0) It takes a minute mines took a year ..my feet are finally  broken in 😂🤣
[odhls2x] (score 2, diepte 0) 😬😬 I wear my normal shoes. In defense they aren’t name brand and my feet are so small it’s kinda hard to tell. I don’t think my <‘FC got anything up there butt from it but if they do I’m just gonna say I forgot walk out and deal with pain putting on steel toe. I have a lot of hip and back issues and surprisingly working wasn’t bothering it but the first two day the shoes were. They also tore apart my heels. I got 2 pairs one street shoes size and one a whole size up and they still are terrible
[odgx5a7] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[odhj2b4] (score 1, diepte 3) Is there a specific brand you would recommend?
[odkq042] (score 1, diepte 6) They worked for me. You can use them with any shoe. Theyre 10 bucks on Amazon so I do think it's worth a try. And I do suggest sizing up just in case you want to try mixing up different things. You can keep them tight with the laces.
[odjzh5y] (score 1, diepte 3 OP) Those are the insoles that I have
[odh3hi0] (score 1, diepte 2) Goto amcare, talk to safety NOW. You can get toe covers temp for your street shoes, work with Zappos for a size bigger. The toe protection means the shoe doesn’t break in like your street shoes, there is no give so that’s why you need a size up. Get it done now, or you will get into more pain. And you can look up how to alternative lace shoes to give more space.
[odh4xbc] (score 1, diepte 3 OP) I was planning on stopping by amcare when I go in tomorrow to see if they can do anything. They’ve given someone else a different pair of shoes and insoles because their previous ones they ordered didn’t work out, they’ve been fine ever since. We’ll see what happens.
[odgzyoa] (score 1, diepte 0) Nah ..felt this soooo real. Just got off my shift and couldn't wait to rip these mfs off and put my crocs on to drive home. I'm wearing Reebok's with the free insoles zappos gave me, a half size bigger.
[odhdhyq] (score 1, diepte 1) I don’t understand how people who drive to work don’t keep their regular shoes in the car when they go to work.

I change into my work shoes when I get there and immediately change out of them when I get off.
[odh16pp] (score 1, diepte 0) Skechers slip in shoes are so comfortable with memory foam... they save my feet from killing me... Also do your best not to walk hard and fast that will make your feet hurt twice as fast and twice as bad... I'm 46 years old I gotta find tricks to get me through the day any chance I can get to let me feet rest I will even if it's just 1 min I will try find a way give them a few minutes rest every hr...
[odk0vec] (score 1, diepte 1 OP) I’ve done the epsom salt soaks every time I come home, sadly it does nothing for me
[odi58ab] (score 1, diepte 0) What insoles you get? Protalus t100s are a life saver.
[odmlnt2] (score 1, diepte 1) I fell for the hype and ordered me a pair on Zappos.  Don't disappoint me bruh
[odi5bb3] (score 1, diepte 0) Feet issues is why I'm staying tf away from Amazon right now. Definitely take care if your feet. I'm learning now how much I've taken them for granted.
[odiett0] (score 1, diepte 0) Ask wellness for better insoles. Get tight socks that bind your toes together. Shoes need to be broken in. If they don't work out, ask wellness for another credit to buy another pair.
[odiqswn] (score 1, diepte 0) I’ve been double socking with insoles. I use compression socks and regular Nike socks as the outer layer. Thinking of trying the 4D everyone keeps mentioning.
[odjllny] (score 1, diepte 0) Get " heydudes ". They make composite toed ones now
[odjrhsp] (score 1, diepte 0) Roll your feet on a frozen water bottle.
[odkh370] (score 1, diepte 0) It will get better I promise. Everyone kept saying that to me when I first started and I thought nooo way. But then one day it didn’t bother me anymore. Give it time!!
[odh7g8v] (score 0, diepte 0) Consider trying shoe stretchers overnight to give your feet some breathing room. Sometimes a little extra space makes all the difference!

=== THREAD u1xun1 ===
SUBREDDIT: r/FASCAmazon
DATUM: 2022-04-12  SCORE: 0  REACTIES: 40
TITEL: Ridiculous Safety shoe alternatives
POST (source_id=post):
I'm beyond baffled and appaled by the way my FC has handled the safety shoe issue. 

Instead of continuing to go around and ask people if they've ordered safety shoes, they've chose to erroneously impede everyone in the morning. 

They've reduced our large entrance area to a small line to have our shoes checked, even if we have their little tag to say we have safety shoes. The safety person this morning was rude and her attitude was disgusting. This is not the first thing I want to encounter in the morning, let alone the morning after I come back from being sick. 

Their solution is to not only order shoes for folks, but to require ridiculous overshoes(either covers or actual boots). The boots I was given have their entire bottom scuffed. Shoes are supposed to have grip, I almost slipped multiple times from these boots. 

Why are they taking shoe safety so seriously when my job doesn't involved the use of my feet? Why don't they take broken hardware as seriously as this? Why won't they fix actual issues instead of coming up with arbitrary rules to harass folks with?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i4f6cyo] (score 9, diepte 0) You shouldn't work in a warehouse if you don't like safety shoes. Amazon is being a bitch because the media is being a bitch and highlighting injuries at Amazon. So they are going to be an ass to you and force you to wear those shoes which you were given free of charge.

You can only blame yourselves.
[i4f5ble] (score 6, diepte 0) Trust me, I'd rather wear my Nike shoes but why don't y'all just get your shoes? You know they're going to keep bugging you guys for it and everyone knows that they're going to be forced to wear clown shoes. Just find Zappos that are comfy and carry on.
[i4g5p84] (score 6, diepte 0) amazon is just trying to protect themselves from a potential OSHA violation/lawsuit. They’re gonna be on everyone for a while unfortunately
[i4inn74] (score 5, diepte 0) Welcome to a real job. 

I would get violated in the past if I didn't have a uniform, helmet ,safety glasses , ear protection, gloves, boots.
[i4g84eb] (score 4, diepte 2) Then you shouldn't work for Amazon. It's dumb people who don't wear their shoes who get injured which then makes the press shine a spotlight on something they clearly told you to do and then everyone cries with enforcement of SAFETY. Don't bitch about safety and then bitch when safety is enforced.
[i4f7cw7] (score 3, diepte 0) It’s probably due to the fines they’ve been receiving based on safety issues.
[i4ftbi6] (score 3, diepte 0) Had a manager stop me and asked “Are those safety shoes?”after telling him “Yes”He starts pressing on my toes In front of everyone after the turnstile.Like dude really??
[i4gji3m] (score 3, diepte 0) We have "spare" safety shoes that we loan out like a bowling alley..👀
[i4f78g2] (score 2, diepte 0) Lol really? Today was the first day that they were required at my site, i didn’t see anyone get questioned or stopped, and so much people just didn’t wear them. theres alot of composite toed shoes and boots that look exactly like their non safety counterparts, so idk how they can really know if they’re composite or not, you could just lie. How exactly are they checking?
[i4fq4h5] (score 2, diepte 1 OP) It's so unnecessary.
[i4gbb3h] (score 2, diepte 1 OP) Fuck dude
[i4gdy4q] (score 2, diepte 4) Whattttt tf that’s a new one y’all had all walls open ?
[i4gfu56] (score 2, diepte 5 OP) No like a third of the walls aren't open
[i4geiag] (score 2, diepte 0) I’m on safety at a small DS and I do check everyone in the morning but im nice about it and my coworkers there know that we make it a joke for me to step on toes or they get the turbo shoes. also we definitely have a lot more dangers there regarding foot safety since we deal with the products being packed already most are weights and kitty litter or furniture that isn’t built yet in a box so we do use our feet more because we are physically carrying those packages 📦
[i4gfxnp] (score 2, diepte 1 OP) At least you are nice about it :)

This entire post was how the safety person reacted/acted
[i4hnkea] (score 2, diepte 2) Ah yes most safety vests are Aholes don’t know why tho we are there to keep others safe some just get on a power trip
[i4iygai] (score 2, diepte 1 OP) lmao you have no idea

also not my first job
[i4jscs5] (score 2, diepte 0) Shoe Nazis are the new Social Distance Team
[i4f3opw] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If you are interested in learning or asking about anything related to covid leaves and its process, please visit our [Megathread](https://www.reddit.com/r/AmazonFC/comments/s1m1qr/all_about_covid_leave/). We also have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[i4jpm43] (score 1, diepte 1) Not trying to be mean but only injuries I have heard of is suicides and tornados. My 2nd job started enforcing composite toes after a fie mold fell on someone when he was trying to move it. The chains were broke for months so he was using a forklift and it fell off taking his leg off. No steel toe would have prevented it. Do to employers incompetence allowing him work without a chain for months it happened
[i4ju422] (score 1, diepte 2) Who says the forklift driver wasn't a whiner like you and saw that chain as pointless. I could care less if you use that chain. If I'm injured then I'm suing Amazon and I'm suing YOU TOO. I will take you both to the bank and then Amazon will sue you again to recover their losses that I just took from them.

You can't discharge that judgement in a bankruptcy. Your life is over because you thought a safety measure was pointless.
[i4k0f8a] (score 1, diepte 3) There was a work order in for months. In my area we worked with 1-2 inch power boards that weigh maybe an ounce. Because of accident in another building we all had to wear the shoes. They finally seen it was pointless in my building. Just closed toe shoes required again
[i4f7dj7] (score 1, diepte 1 OP) Yep. Some lady stopped me and asked me to like flex my shoe, lmao.
[i4f7wlb] (score 1, diepte 2) Do they check only by looking or do they also check by touching people shoe’s? lol

This seems like a really awkward interaction
[i4irmc8] (score 1, diepte 3) they had a lady at my fc stepping on peoples shoes as they walked in. she didn’t even ask before she did it.
[i4fpar6] (score 1, diepte 0) Dude I got sent home yesterday. These people have fucking lost it.
[i4fu1wt] (score 1, diepte 1 OP) They are really doing too much for no reason.
[i4g1ekq] (score 1, diepte 0) Y’all just order the Keen vista energy safety shoes.  It the closest thing to a sneaker safety shoe I found from 5 pairs.

We get a 10% discount on top of the credit, the shoes are just a couple bucks after that.
[i4g82bb] (score 1, diepte 0) Don’t forget about the buildings where we are amzXL. Let me refresh you on what they are, big big item building. No Amazon steel toe just regular ole steel boats training on pit. I almost my foot. I broke my metatarsal bone. The shoes weren’t Zappos and I was out for a year.
[i4gbv8k] (score 1, diepte 2) Yeah. Shit a nightmare. Can’t be standing long and not the ptsd from those machines don’t allow me to function right in the building
[i4gdlhi] (score 1, diepte 3 OP) Speaking of machines and functionality, one wall was down for an hour and a half and we weren't even restaffed. Just told to chill.
[i4jp5hd] (score 1, diepte 1) It shouldnt matter if they are zappos. They only order through them because amazon owns them. I start next week and i will wear my old steel toes. They are box toe...hard to find. Others dig into the sides of my feet and toes even if I order a size bigger.
[i4hnr97] (score 1, diepte 3 OP) Safety should honestly just be a thing managers take care of. Having an entire seperate role just to enforce arbitrary safety rules is kind of ridiculous.
[i4jt9y5] (score 1, diepte 3 OP) It's not the shoes, it's the way they handled it and the cunty attitude in the morning. Almost the exact way you're being right now.
[i4gw8hc] (score 1, diepte 0) I get it but we are at a soft sort and the a bunch of pickers all ready quit ....  10 hours running around picking clothes and such doesnt require this type of shoe.. But it is what it is...  A bunch of girls were sitting in the break room getting written up for idle time (tot) the one girl had a huge blister and she even showed the manager, he didn't care and told her to leave unexcused.. She quit on the spot.
[i4gmt1n] (score 0, diepte 1 OP) That's better than the dumb overshoes they're giving out
[i4iyen5] (score -2, diepte 0) If this bothers you so much, try working at McDonald's. You'll be begging to return back to Amazon after the first day. 

Welcome to your first job btw
[i4f5iqy] (score -3, diepte 1 OP) I've ordered a pair that will hopefully be okay. I had to return the last pair bc I literally could not walk by the end of the day.
[i4f6n9s] (score -7, diepte 1 OP) It became mandatory recently. They're being cunts towards people who walk in the door withour safety shoes. Their attitude is completely unacceptable.

=== THREAD 1fnysp2 ===
SUBREDDIT: r/Construction
DATUM: 2024-09-23  SCORE: 7  REACTIES: 40
TITEL: Best pair of boots for your feet 
POST (source_id=post):
I started a new job this week.  It looks like it’s gonna be 10 hour shifts five days a week in the fl heat . It’s gonna suck but it is what it is I’ll survive . I need a recommendation on a new pair of steel toes . My Walmart steel toes r horrible on my feet . Both of my feet r stupidly swollen .

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lom0h13] (score 7, diepte 0) Thorogood
[lom5b9x] (score 7, diepte 0) Thorogood.  Little to no break-in time.
[lomb4wt] (score 7, diepte 0) Redwings, hands down have been wearing them for years.
[lom91po] (score 3, diepte 0) For the hot weather 8in thorogood Mocs and when the rainy/cold weather comes around I switch to redwing traction tred 411 8in
[lom1z7c] (score 2, diepte 0 OP) Thank you for the suggestions. I would prefer to get payed but I’ll look at some this weekend.  One  other question what type do u have for the heat . I know when at work today for ten hours . I got 2 to cool off in the truck but still felt like shit .
[lonjuvk] (score 2, diepte 1) Redwing  I have been wearing them for years I'm In arizona. They will condition them for you and replace the laces if they need it every 2 mos
[lomvnu7] (score 2, diepte 1) A do-rag or a bandana around the head and neck helps a ton with keeping cool, I’ll also add water to the neck. I mix powdered Gatorade weakly with water and a chug about a gallon of that shit on a hot day working in the sun. Light coloured breathable shirt and a wide brim white hard hat helps too.
[lonk44q] (score 2, diepte 2) Liquid IV is good hydration costs less than gatorade
[lom8coi] (score 2, diepte 0) I bought a pair of Red Wings with a composite toe 2 yrs ago. I work 10 hr days and on an average walk 5 miles/day in them. They are so comfortable right from the store.
[lom8dxk] (score 2, diepte 0) Multiples and preferably from a company that supports American workers by walking the walk and staying domestic
[lomihu6] (score 2, diepte 0) Keens are pretty good right out of the box.
[lomrci5] (score 2, diepte 0) Keens are nice. Lightweight you a get with steel, composite, or carbon fiber toe but look goofy sometimes. Irish setters are nice too. Basically red wing at half the price
[lon063m] (score 2, diepte 0) Keene
[lon60q2] (score 2, diepte 0) Throgood. Redwings are for Chinese communist liberal sissy vaping tesla driving gay people and people who can't afford thorogoods. /s
[lom06ll] (score 1, diepte 0) Keen Braddock are so comfortable and made in Portland!
[lom2118] (score 1, diepte 0 OP) Thank you for the suggestions. I would prefer to get payed but I’ll look at some this weekend.  One  other question what type do u have for the heat . I know when at work today for ten hours . I got 2 to cool off in the truck but still felt I was dehydrated.
[lomeg92] (score 1, diepte 1) Most of the time it’s not the boots but the insoles, you can buy over the shelf insoles that vary in durability and if you still have problems you can upgrade to insoles from a chiropractor or podiatrist. In my case my insoles cost more than my boots but last three times longer than my boots. Change your socks at every break you get, it may seem counterintuitive but it brings more benefits than not. For hydration; water, water, water, pickle, water, water, water, hydration supplement (they’re mostly all bad but do have benefits) and more water. Hydration starts 24 hours before your shift so limit the alcohol and caffeine.
[lom3ysf] (score 1, diepte 0) I’m happy with my thorogoods. They were real comfortable right away and they are unlined, which I prefer for the dry California heat.  Id also recommend Timberland Pro Gridwork and Danner Vicious. 

And buy some decent socks if you don’t have any.
[lom3zif] (score 1, diepte 0) I’m happy with my thorogoods. They were real comfortable right away and they are unlined, which I prefer for the dry California heat.  Id also recommend Timberland Pro Gridwork and Danner Vicious. 

And buy some decent socks if you don’t have any.
[lom4l3c] (score 1, diepte 1 OP) Yeah California I would assume is worse than Florida .
[lom4lpc] (score 1, diepte 1 OP) Yeah California I would assume is worse than Florida .
[lom6v4d] (score 1, diepte 0) I only know of boots for my hands, sorry
[lom9i9l] (score 1, diepte 0) I get the Red Wings with the Boa system and wear them for a few years or so.  My current pair have lasted about 6 years so far but that's not with everyday wear.  They're heavy but I hate having to keep them tied, especially when climbing around grain facilities.  Make sure to get good socks, and liner socks.
[lomsvp9] (score 1, diepte 1) My first pair of redwings I bought in 2018 and only replaced them a few months ago. Aside from the leather on the toe finally wearing through from lots of crawlspaces, they are still in really good shape. My new redwings are the most comfortable pair of boots I've ever had, and if I get even close to the same amount of time as the first pair then I'll be stoked! Better than paying 100-150 every year in new boots
[lonkhfj] (score 1, diepte 2) Red wing will put epoxy of the toes to cover up the holes and you can't even scoff the epoxy up and red wings will condition the boots and put new laces in them everything you take them in
[lomae1h] (score 1, diepte 0) I have found BRUNT boots to be some of the most comfortable boots with little to no break-in period at all.  Because of this they only last about a year.  For the price I can’t find something comparable.  I’ve had two sets and they’re amazing.  Whole crew wears em.
[lomdfpa] (score 1, diepte 0) Thorogood moc toes are the best pair boots/shoes I’ve ever worn. The don’t feel like coulds but after 10 hour shifts in Florida heat my feet and legs don’t hurt.
[lomexup] (score 1, diepte 0) Thorogood and Danner are good. 

I mean personally back when Doc Marten made steel toe work boots…most comfortable. Wish they still made them.
[lomfwgz] (score 1, diepte 0) [https://www.reddit.com/r/Boots/comments/k8whrw/the\_ultimate\_guide\_to\_work\_boots/](https://www.reddit.com/r/Boots/comments/k8whrw/the_ultimate_guide_to_work_boots/)  I like my Thorogoods
[lomh8po] (score 1, diepte 0) I have redwings with boa laces, they're really comfortable and it's nice not having to tie my shoes all the time. They're pricey though
[lomu38u] (score 1, diepte 0) I’ve tried a few and really like the keen made in us line.
[lomveww] (score 1, diepte 0) I went from combat boots to Red Wings and  Red Wings are the only brand I've worn ever since.  ...since Jul '95. They make a damn good belt too.

The dealer will rubber cap the toes and oil them as well as provide new laces for the life of the boot.. and resoling them is very cheap and can be done as long as you don't wear the whepping(?) Welping(?) .. as long as they have something to attach it to.
[lon0mfm] (score 1, diepte 0) Couple of tips:

Steel toe or safety toe? Reasons to go both ways, but you will feel the extra weight of steel toes by the end of the day.

Get two pairs and rotate em. They’ll both last a lot longer.
[lonops1] (score 1, diepte 0) Redwings are fantastic. Dont skimp either. I spend $400 dollars on boots every 2 years or so and I regret nothing. Take care of your feet. Google Redwing to see if they have a store near you.
[lonti08] (score 1, diepte 0) Blundstones
[lonz9g7] (score 1, diepte 0) keen all day
[loo3pke] (score 1, diepte 0) If your primary concern is the heat, you should be looking at good wool socks to wick moisture away. Cheap thin poly/cotton blends are terrible. Darn Tough runs $27 a pair but they are definitely worth trying.
[loo4zyt] (score 1, diepte 0) I only deal in boots for your hands, sorry
[loqelyh] (score 1, diepte 0) #1 nicks #2 whites #3 thorogoods #4 all the rest. Danners redwings carolina etc
[lpfkabf] (score 1, diepte 0) Between timberlands and steel blues for sure. Don’t start about how timbs crumble into pieces within 3 months of wearing they are the most comfortable out there. Steel blues durable asf always got them on feet for groundwork
[lom02s4] (score 0, diepte 0) Timberland pit boss pros were always good in my opinion and pretty affordable. Also wolverine makes some good boots for good prices.

