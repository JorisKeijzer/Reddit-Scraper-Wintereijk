# Label-batch batch_0185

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
Schrijf het resultaat naar `batch_0185.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1l1wgst, 2uz1r3, 189vp54).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1l1wgst ===
SUBREDDIT: r/UPS
DATUM: 2025-06-02  SCORE: 47  REACTIES: 56
TITEL: UPS broke pc and is now dragging their feet, options to speed it up?
POST (source_id=post):
So my boyfriend shipped me his PC and dropped it off at UPS for them to package and ship out, paid for insurance, the box, and the packaging. 

It arrived silently, as in the driver didn’t stay to get a signature even though it was part of the insurance, just left it flat inside the front porch.

So I grab it, bring it inside, lay it down gently in the same position it was when it arrived and set up my phone to record opening it. It was of course on its side, minimal padding on only one side, 1”-1.5” of space between it and the sides of the box, one of the feet shattered, two screws bent almost past 45 degrees angle, and some internal parts no longer secured and free floating. The PC itself was wrapped in a layer of bubble wrap and a thin layer of skinny cardboard taped around it. 

Tried booting it up and there’s a myriad of problems now. Anyways onto the reason of the post, it’s taking a long ass time for them to get back after meeting all the needed piece for the insurance claim is there anyway to speed it up past mentioning a lawyer?

I can only share 1 photo so I’m using the one showing how it was packaged

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mvoh98i] (score 47, diepte 0) Regardless of its UPS or the UPS Store for the claim, claims aren’t done overnight or generally within a couple weeks. You will be waiting a while. As for lawyering up, just figure it’s gonnna cost you more than that PC to obtain one, even longer by legal timelines and you won’t be able to get recovery for your legal costs. Simply not worth it.
[mvoi55r] (score 39, diepte 0) I wouldn't be blaming the driver or ups if it was packed like garbage. That's on the store that packed it. Our guidelines for packing fragile, expensive items like that are there for a reason. Pcs from actual companies are packed with several inches of rubber and foam on every corner and on every edge
[mvof7j4] (score 18, diepte 0) UPS Store have the pack and ship guarantee but you'll need to file it with the UPS store.

An UPS access point MAY offer packing services but are not covered by this. 

Regardless, you'd need to reach out to the store.
[mvodh3j] (score 15, diepte 0) Did you contact UPS or the store it was shipped from? UPS stores are privately owned franchises, you need to contact that store because they are the shipper and the ones who sold you the pack and ship guarantee. I'm understanding right that the store packed it for your boyfriend right? They did a terrible job, it wasn't packed properly, also your boyfriend should have removed any removable internal components and individually packaged them.

Mentioning a lawyer won't scare UPS but that's cute lol
[mvozvdt] (score 8, diepte 1) third point - it's required for all claims. if a shipments is not properly packed, UPS is not going to accept liability for a claim. it's not only IF there is damage, but that the damage is their fault. i've literally seen people ship glass bottles loose in a box then be upset they got shattered lol
[mvocqiy] (score 8, diepte 0) When you say you filed an insurance claim, was it with UPS or the UPS store? They are completely different entities, and this would be on the UPS store for improperly packing and they are who you need to talk to. UPS won’t do anything but tell you it should have been packed better
[mvp63ne] (score 8, diepte 1) This is the correct answer. If your bf had the UPS Store pack and ship the item then they are the ones responsible for this poor packaging and you need to file an insurance claim with that particular TUPSS franchise under their pack and ship guarantee claim.
[mvpqwv1] (score 8, diepte 1) The "can't be put on its side" is not a thing. There is no such service that guarantees the orientation of a box, and if you ever witness a UPS sort, you'll know why immediately. If someone promised you that, you were flat out lied to. Doubt there's any carrier that would promise that.
[mvojo1h] (score 7, diepte 0) I am confused. Did the UPS store pack the computer like this?  There is empty space everywhere.  That computer is just going to slam around in the box.  I really hope you removed gpu and heatsink before shipping. It is pretty standard in the shipping industry that a package has to be able to withstand multiple drops from three to four feet. This package would not be ok after one drop. It is poorly packaged.  If you paid UPS store to pack and ship, you have a chance at getting a settlement because they did not pack it correctly.  If you just dropped it off at UPS store, you will be out of luck.  UPS will not pay for poorly packed package.
[mvoydj4] (score 6, diepte 1) This is the correct answer.
[mvp7w4r] (score 6, diepte 0) First you don't ship a PC with internals connected like the GPU on any heavy coolers or cards on the board
[mvpeqgv] (score 5, diepte 1) Can't be put on its side 🤣 anything that genuinely can't be put on its side should not be shipped. Basically no package is right way up based on the orientation arrows through the whole journey.
[mvonykf] (score 4, diepte 1) Who wouldn’t?
[mvoptxt] (score 4, diepte 1) better off buying a new PC than lawyering up
[mvoneba] (score 4, diepte 0) Mention lawyer will slow it down and limit contact. If it was packed by the store have him contact the store since they are at fault
[mvokk7z] (score 3, diepte 1) Gotta keep it all. Without the third, I’d plan on being denied
[mvoh4j3] (score 3, diepte 0) I would never pack anything in a box so it could move around. It would be taped to the inside of the box and then filled with packing…
[mvonl3g] (score 3, diepte 0) I’ll be super honest with you. I’m a 21 year ups driver. Ups is going to try to deny the claim saying it was incorrectly packaged. There is no defense that a ups store packaged it because ups stores are not actually part of ups. They’re franchises. They just paid for the ability to use the logo. According to ups a package must be able to survive a 5 foot fall without damage or it was packaged incorrectly. Honestly. Mentioning a lawyer is probably a bad idea. Ups has fleets of high priced attorneys. This isn’t truly your issue. It’s the shippers. Have you contacted the shipper?
[mvowkly] (score 3, diepte 0) PC should have been disassembled and wrapped in anti-static bubble. You can't ship something ground and expect it to not get tossed or kicked.
[mvqzdfa] (score 3, diepte 1) No way a company would be able to guarantee that a box wouldn't be on its side at any point in its journey. They have huge conveyor belts, and packages roll all the time.
[mvovyhe] (score 2, diepte 0) Who packed this abomination? They did an absolute terrible job.
[mvoxaju] (score 2, diepte 0) Who packed this… should have been taken apart and packed more securely. How much declared value did they put on it.
[mvp4jur] (score 2, diepte 1) lol unless your bf put the insurance amount at how much the pc is worth, chances are ups will cover the whole thing. but if he didn’t, they can deny it even if the ups store packaged it. also you cant lawyer up, its apart of the terms and conditions your boyfriend signed
[mvrfzz1] (score 2, diepte 2) Only freight carriers can do that and if it's already packaged when they pick it up.
[mvobc7g] (score 1, diepte 0) Please make sure to read the common questions. If you are posting tracking info don't include your tracking number as it contains personal information. 
https://www.reddit.com/r/UPS/about/sticky?num=1 


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/UPS) if you have any questions or concerns.*
[mvobx4n] (score 1, diepte 0 OP) Here’s the additional information that was asked for 

: photos of the six sides of the box
: close up of the tracking label
: photos to show how merchandise was packed in the box showing the product placement inside the box with the packaging materials that were used in packaging

It’s the third one that makes me suspicious cause who keeps ALL the packaging material almost 2 weeks after contacting them and not hearing anything back?
[mvrfub0] (score 1, diepte 2) A lot don't.
[mvqkfvz] (score 1, diepte 1) anyone who is filing a claim for something like this. You dont throw anything away.
[mvrothe] (score 1, diepte 1) You should be able to grab screenshots from your video, since you took a video of it.
[mvosb70] (score 1, diepte 0) Where did you file a claim? UPS Capital?
[mvotrb6] (score 1, diepte 0) Sounds like whoever put that PC in a box and didn’t unseat the GPU or fill the voids with Instapak is an idiot. Good luck. Terrible packaging is the senders problem. Case closed.
[mvoytgx] (score 1, diepte 0) Definitely hire a lawyer. Sue for 2 trillion dollars.
[mvozjwd] (score 1, diepte 0) The absolute most you will be compensated for is the case. Its unrealistic to think the internal components would survive shipment.
[mvp2a97] (score 1, diepte 0) Don’t buy from a store that can’t properly package and label what it ships.
[mvpfax9] (score 1, diepte 0) As a person who build's PC's, who in there right mind would ship a PC without securing the component's internally? Do you just assume the GPU is going to be OK with bouncing up and down?
[mvqszy0] (score 1, diepte 0) Next time physcially go into a store and buy a PC instead of having a private shipping company deliver it
[mvr1239] (score 1, diepte 0) i have a hard time believing ups would pack it like that unless your bf didnt want to pay for fragile packing.   and fragile packing for that size is expensive..
[mvrpp4a] (score 1, diepte 0) There's an interesting piece by JayzTwoCents on shipping PCs where he actually talks about letting the postal service pack it: https://youtu.be/t6LeOqkgV6s?feature=shared

Yup, don't let them pack it because they have no idea what they're doing
[mvsxlwj] (score 1, diepte 0) Don’t feel bad UPS lost the $3000 computer from cyber power PC. I went to drop my PC off at the UPS store to get it fixed to have them send it to cyber power while the lady behind my wife had clothes the UPS guy at the front counter, put the ladies clothes sticker on my PC and the ladies close my PC sticker went on the ladies clothes so my PC store got a bag of clothes and the clothing store got my PC and it’s been 2 1/2 months and I still haven’t heard anything yet from them about getting my money back good luck on trying to get your money back. They keep giving me the runaround. They don’t wanna give me my three grand back and they know they messed up. It’s even on camera. It was a new worker. They said it was their fault that they’ll fix it and still haven’t fixed it yet.
[mvtzf73] (score 1, diepte 0) Send a noterized notice of intent to sue, include the tracking in the notice. Last time they tried to screw me I sent it and within 2 days of delivery I was paid.
[mvutp6e] (score 1, diepte 0) I can tell you that that was not packaged properly
[mvuvt4r] (score 1, diepte 0) I manage a UPS Store, hopefully he used one to ship it. Should be easy to find out, literally call the place he paid to pack it and ask. Should take 5 minutes. 

If the ups store was paid to pack AND ship it, the claim is guaranteed to be paid out for whatever value he chose to insure it for, but no higher. If it’s a $3,000 PC and he only insured it for $500, he’s only getting $500. There’s also a special website to file ups store claims that’s on the bottom of his receipts. It’s a more expedited process than normal UPS claims, most of my customers ckaims take less than a week to be paid. 

I’m the event the claim is denied (can happen to ups stores for improper packaging, which this is the case) the UPS Store is required to pay you the insurance value out of their own pocket. If they don’t, you sue them. You’ll win, they breached their contract with UPS. A reasonable owner will pay you 

If your bf packed it and is lying to you. Y’all are cooked, you’re getting nothing back based on this packing. 

If it was a third party shipping center or access point that did it, they aren’t covered under the same guarantee. Depending on the value it might be worth getting a consultation with a lawyer. But I’m not sure, I don’t have any experience dealing with them or their claims process. 

Good Luck!
[mvx075b] (score 1, diepte 0) Start by making a claim provide detail & take photos of the damage components. Usually claims take about a week or a bit longer. (investigation & review go into play within that following week or two) Once they accepted the claim they will usually send a statement through your email to fill out your information & reimburse you especially since you had it covered by insurance. 

usually ups does reimburse 90% of the time. I had to recently make a claim about a month ago for a $450 unit. That was no longer powering on upon arrival I had my issue resolved within that same month.  


So happy you insurance for you package!! usually people fail to do this part which result in UPS only paying out no more than $100 :-(
[mvxax2f] (score 1, diepte 0) OP 100% packaged that mess lol.
[mwablzq] (score 1, diepte 0) That pc looks very poorly packaged. I’m going to bet the gpu also was left in when shipped, causing damage to the pcie slot.
[mwikej6] (score 1, diepte 0) My order from dell came in a brown box with thin strips of Styrofoam on the sides and inside the laptop box the top and bottom had thick Styrofoam.
[mzrotm9] (score 1, diepte 0 OP) I can’t figure out how to share the picture but if anyone is still interested in this here’s an update (not a full conclusion cause UPS is still saying we haven’t sent all the requested info even though it’s been sent multiple times): brought it to a computer repair place with an awesome reputation and after they took a look and diagnostic here’s the report 

“Diagnostic Summary

Graphics Card Failure:
The system displayed severe graphical artifacts (lines and glitches) in the BIOS screen, a symptom indicative of GPU failure. The issue appeared despite minimal processing load, confirming the graphics card is 100% defective. To validate this, a working GPU from the technician's inventory was tested in place of the EVGA 3060 Ti, and the system booted without issue, confirming the original GPU as the primary failure point.

Power or Motherboard Instability:
After successfully booting with the replacement GPU, the
PC powered down on its own unexpectedly. This behavior points to a secondary issue, likely stemming from either:
- A falling power supply, or
- A faulty motherboard, both of which can cause spontaneous shutdowns.

Drive Health:
Storage drive diagnostics were performed, and no issues were detected with the drive health.
Conclusion
Due to:
- Confirmed failure of the graphics card,
- Probable failure of either the power supply or motherboard,
- And the total cost of replacement parts likely exceeding the value of the original system,
Repair is not recommended. The technician has concluded that replacing the system would be more cost-effective than attempting to repair it.”
[n1pz8yf] (score 1, diepte 1 OP) Update to the update 

The requested info that was sent was denied as “it wasn’t in PDF form and didn’t have the company’s logo in the report” so computer repair company was contacted and they resent the report with those requirements fulfilled about a week ago and the adjuster still hasn’t updated the claim report. 


I figure no one’s really interested in this anymore but I want to keep it going till resolution so there’s an actual ending to this (so far) month and a half long saga
[mvogti3] (score 0, diepte 0) Ups wont pay it, and I bet they ups store will weasel their way out of it.
[mvrgxdq] (score 0, diepte 2) What half brain dead take is this?!? "Just get a laptop lolz" let alone a *macbook*?? Say you know nothing about computers louder for those in the back.
[mvufr5l] (score 0, diepte 1) Corner blocks, crushable expanded foam all sides to two inches per thirty pounds of weight minimum, immobilizing void fill inside the case where possible, and foam sheet and glassine over anything scratchable, and a layer of bubble wrap over the wide sides to keep impact from transferring through the XPF. 

If the customer is able and asks ahead, we get them to remove the graphics card and pack it in its box to be included in its own foam shell because otherwise it's a heavy, delicate lever arm pulling on sweet fuck all; same with big air coolers. Hell, if you're going to the same place as your computer, pack the GPU in carry-on. And consider handcuffs for it with the prices still as high as they are...
[mvx0sl8] (score 0, diepte 1) Also with the lawyer part, they would most likely just side eye you. You won’t be talking to any higher ups mainly people hired by the hour, they would only reassure you to wait for a response or update via email or through the ups claims page. 

This wouldn’t do any justice for you or speed things up. UPS has hundreds if not millions of claims to go through. Use your insurance and get that reimbursement. Best of luck to you.
[mvp2awm] (score -2, diepte 0 OP) *Update edit:* 

Ok realizing I wasn’t clear as I thought originally, I’m not the one who’s filing the claim, boyfriend did that.

I currently don’t know about whether it was UPS or a UPS store but I did make sure to pass that info along. 

The person they talked to, and this is what made him choose to go with UPS, guaranteed that it would be shipped safely and could not put on its side cause it was water cooled (seeing I forgot to mention this before, sorry)

And most importantly (in my mind) he didn’t package it up, wherever/whichever place he dropped it off he paid to have them to package it up and the box to ship it from there
[mvpxw73] (score -5, diepte 1) That’s why you just gotta bite the bullet and get a laptop, my company shipped me a laptop in a huge box with some wadded up brown paper inside. Or maybe that company just didn’t care about their laptops (but it was a nice MacBook so idk)

=== THREAD 2uz1r3 ===
SUBREDDIT: r/weddingplanning
DATUM: 2015-02-06  SCORE: 33  REACTIES: 56
TITEL: Brides looking for pretty feet!
POST (source_id=post):
You guys. I have terrible feet.  I'm callused, dry and just over all not *pretty* down there (feet).   I heard about this product (Baby Foot) while watching the Today show, from Kathy Lee and I thought I would give it a try now waaaay before the big day (in case it turned out shitty).  [I soaked my feet](http://m.imgur.com/3JVCRiu) then [I put on the booties.](http://m.imgur.com/NL0G2CH).   It's supposed to make your feet shed like a snake, and only leave beautiful, soft skin.  We'll see!!  Are any of you guys doing any extreme beauty regimens for the big day?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cod0eli] (score 19, diepte 0) I used this! I had horrible icky winter feet (wasn't keeping up with using my pumice stone) and this product WORKS. You will be shedding for a couple weeks, so definitely keep socks on or else you'll be leaving a trail of skin flakes everywhere. I did it a month before I was flying out for my wedding and my feet were gorgeously smooth for all the swimming in hot springs we did. Definitely going to use it again!
[cod18ku] (score 12, diepte 0) my feet are disgusting.  i'm a distance runner.  i've lost toe nails.  i have callouses i can knock on.  they are bruised, deformed, sad things.  i have sections of my feet that no longer experience sensation lol. 

i tasked professionals to make them beautiful.  and they did.
[cod3fyf] (score 7, diepte 1) Preach. Fellow distance runner here. Every time I go to the salon the poor technician working on my feet just shakes her head like the sight of them physically pains her.
[cod4u2y] (score 6, diepte 0) I'm at "Day 5" (did mine during Super Bowl) today of my baby foot treatment.  I've done it once before and it's done wonders on my feet.  Today or tomorrow is when things get crazy.  The tops of my feet have already peeled!
[cod3q3m] (score 5, diepte 0) So this will sound super gross, but the most effective way to get rid of horrible foot calluses is to attack them with a microplane and scrape them the hell off. This is essentially exactly what they do when you go in for a professional pedicure and ask for extra callus removal. 

Unfortunately, no matter what fancy products you use to remove them, if you're prone to callused feet, especially if you're a distance runner or you have a job where you work on your feet all the time, they are just going to grow right back. The good old gross foot-scraping method is the cheapest, most effective way to keep your tootsies smooth.
[cod29k4] (score 4, diepte 0) I use Vaseline and socks every night because my feet are just ridiculously dry. It works really well but it just re-hydrates the skin rather than shed the old. I should try this Baby Foot product...
[cod5xb4] (score 4, diepte 0) Extreme? Well, maybe. I'm getting my whole... area... waxed and tweezed. I did the home regimen ten days ago and as unbearably painful as it was, it freakin' worked. I'll probably do it again the weekend of the 21st. 

I will tell you- it took about four days for the redness to completely go down and I don't have sensitive skin. So don't go ripping out delicate hairs with hot wax the day before your honeymoon.
[codtsnw] (score 3, diepte 1 OP) Do you remember how long your feet stayed smooth after you used it?!  I've read up to three months, but I'm skeptical because when I get pedicures, the skin on my feet start to harden usually before the end of the week!
[cod3rqc] (score 3, diepte 2) What salon do you use? (I'm near BMore too!) I need to start now to get my feet pretty for my wedding because I too run (not long distances [training for a 10k now] because of screws in my knees, but I run 4-5 times a week) and they are nasty with all kinds of callouses and what not.
[cod3l2i] (score 3, diepte 0) I used the stuff last summer to free my feet of the cracked hard heels that hurt like crazy and it freaking worked. I didn't see anything for a few days and then is started falling off like crazy. This stuff is for real. I wish I had taken pictures!
[cod3pol] (score 3, diepte 0) I run. A lot. Like 5 times a week (training for a 10k). Plus I have gross feet from winter. Do you think this would work?! My wedding isn't until September but I'll try anything haha.
[cod4mkg] (score 2, diepte 4) Thanks :) I have them because I had a problem with my knees where they grew so that my patellas weren't actually in the center of my knees, they were shifted towards the outside of my leg a bit. So once they finally gave me pain, I had surgery to get them realigned correctly. It took till 2013 for me to be cleared to run again (one surgery was in 2010 and the other in 2012) but I do it because I love it and it doesn't currently hurt any more. Eventually I will need knee replacements since I don't have cartilage but I'm going to wait as long as possible because I'm not even (but almost!) 26 yet.
[cod4jh0] (score 2, diepte 3) Kim's Day Spa in Federal Hill is pretty good. It's girly and fun - they're always playing something like the Sex and the City movie on the TV and they pass out free wine. Some of the techs are better than others but in general they do good work and the prices can't be beat. I usually go there, or if I really want to treat myself I'll go to the spa at the Four Seasons in Harbor East. It costs a fortune but they massage your feet for like an hour, and you get to use the hotel's beautiful rooftop pool for the day with any spa service.
[codtlk4] (score 2, diepte 1 OP) From what I've read, most people have smoother feet after using it, some people have to do more then one treatment though, and you can use it every two weeks until you get the desired feel.  But as /u/MelCaladhiel suggested there's also [this product](http://www.amazon.com/TONYMOLY-Shiny-SUPER-Peeling-Liquid/dp/B00BCHME3G) that is essentially the same thing, but waaaayyyy cheaper, if you wanted to try it out!
[codtika] (score 2, diepte 1 OP) I've had them bust out the dremel tool on my heels, and skin goes flying everywhere!
[codtgzz] (score 2, diepte 1 OP) Will do! I've actually read a lot of blogs about people who've used it and most have had positive outcomes, so here's hoping I will as well!
[codtena] (score 2, diepte 1 OP) You are a brave soul.....
[coe6twa] (score 2, diepte 1) Eventually your body gets used to it! The first time I had a "fun area" wax, it was red for a few days. However, between switching salons and getting used to getting it done every other month, I rarely see redness anymore after the first hour!
[codtc9s] (score 2, diepte 1 OP) Yissssssss! I can't wait for the peeling to begin!  Also, I'll have to try this one the next time I do it because it is waaayyyyy cheaper, and looks like it has the same results!  Thanks for the advice. :)
[coeuf7q] (score 2, diepte 3 OP) It was $25!
[codta85] (score 2, diepte 1 OP) I honestly can't wait for the peeling to begin!  It just looks SOOO satisfying.  But I'm one of those sickos who loves to peel other people's backs when they get a sunburn! :P
[cod9x4x] (score 2, diepte 0) My plan is to not have my feet photographed... I'll be wearing a long dress, so unless I ask for a close up of my shoes while they are on my feet I don't think they'll be in many of the photos.  

I'm very paranoid about my arms looking bad in my strapless dress though, and I've added lifting some 5 lb weights to my exercise routine.  I bought a "make a body part look trim in minutes!" kit a long time ago (I think it uses a clay mixture or something that takes water out of the area).  I'm considering using it on my upper arms for the day of.  Not sure about it though since I'd like to test it, but I don't think there's enough product to test it and use it on the day of.
[codt7h3] (score 2, diepte 1 OP) I've had eyelash extensions before, and they were AWESOME!  I highly recommend them if you can work them into the budget.  I don't know what it is about them, but they just made me feel extra pretty and girly.  I would love to do Invisalign! But I think The most I'll pamper my teeth is maybe one really good whitener.
[coe97ub] (score 2, diepte 3) Just a word of warning: I know multiple people who have had a bad reaction to the glue and ended up with no eyelashes, requiring medications and doctor consults to get them to grow back in
[codei5n] (score 2, diepte 1) No, it doesn't burn the skin off. It dries the dead skin out more, causing it to loosen and shed completely. It doesn't burn or tickle or anything when you have the booties on. It just feels like you're sticking your feet in gel. 

Nothing even happens for a few days after. I did my most recent treatment this past Sunday (2/1), and I started peeling a tiny bit on Tuesday (2/3) night. By Wednesday night, I definitely had a lot of "picking" I could do at the skin (again, doesn't hurt at all, just gross). Then again last night (2/5), there was a lot more. I'm impatient so I peel it all off and scrub it off, but if you just leave it alone it will come off naturally. I'd say I've got about 90% of the peeling off of my right foot, and about 75% off of my left foot - in 5 days. Most people's take longer, around the two weeks to get the 100% because they aren't as obsessive about picking it all off.

Also, some people don't see any peeling for about a full week, but the trick is that you soak your feet for an hour before the treatment, and then an hour after the treatment, and then for 10-15 minutes each day after that.
[codt51h] (score 2, diepte 1 OP) It actually didn't feel like anything other then just gooey!  It's made with all natural plant extracts, and I guess the way it works is it breaks down the dead skin cells causing it to shed off.  No pain at all, just lots of shedding!
[cod4eg6] (score 1, diepte 3) not from Bmore, but i'm very impressed with your dedication to running with screws in your knee.  i almost quit my last half marathon  when i smacked my knee on the fridge door.  i'm a big baby when it comes to knee pain.
[cod4o46] (score 1, diepte 4) interesting. I might have to plan a girl's day with my BFF. I'm not very girly at all but I guess I could try it for a day :) Thanks for the recommendation!
[codowju] (score 1, diepte 5) go to Scrub in Fells Point! It's kind of in the middle of Kim's and the Four Seasons. I am not a big fan of Kim's, I always go in thinking I'll have a great time and my nails/feet never look as good as I hope. 

Jasmine, the owner of Scrub, is awesome, and their pedi is totally worth the few extra bucks
[codsub5] (score 1, diepte 6) hm, interesting. I'm not too far from the airport but I might be able to convince the fiance to do a dinner night in Fells (he used to live in Fed) after I get a pedi done. There is a nice place near my parents in Crofton though that did a great gel set for me. Idk, so many place to try :) Just under 7 months to go! :D
[codtr7u] (score 1, diepte 1 OP) Yay for professionals!!  God bless the people who are brave enough to touch other people's nasty feet for a living :D
[codtp31] (score 1, diepte 1 OP) I'll let you know how it goes!  I soaked my feet for an hour prior, and then put the booties on for two hours (as most of the reviews suggested to make it work better) and for me it was TORTURE because I hate having dreams or anything on my feet.  I tried doing this really thick lotion with socks on overnight, and I ended up ripping them off and washing my feet because it was driving me nuts!  But if you're used to stuff on your feet, doing the foot peel will be a walk in the park for you!
[codtmtk] (score 1, diepte 1 OP) That's AWESOME!  I wish you had taken pictures too!  My favorite thing right now is googling pictures of people's shedding feet and thinking how satisfying it will be when it starts happening to mine :D
[code81y] (score 1, diepte 1) It really does work. Its gross. You also probably need several treatments, and it doesn't last forever - dead skin/calluses will build back up.
[codzwnk] (score 1, diepte 2) I definitely had to do a few treatments closer together in the beginning to get rid of my initial callouses.
[cod44rk] (score 1, diepte 0) I've had a look on amazon, and it seems to have mixed reviews. Interested to see how you find it - keep us updated!
[codtg18] (score 1, diepte 1 OP) I'm hoping I'm one of the lucky ones who starts peeling like crazy on day 3!
[coe3c2a] (score 1, diepte 2) I read a review on Amazon that suggested soaking your feet for about an 1/2 to an hour every other day for like 2 weeks.  I've been doing that--sitting at the couch after work with my Surface (nice and relaxing!)--and yesterday a LOT of the bottoms and in between toes came off.  I think the acids actually take off multiple layers so you'll possibly peel multiple times over 2-3 weeks.
[cod5nvx] (score 1, diepte 0) I use Heel of Approval from Bath and Body Works, it works really well for my dry/cracked feet.
[codtfhp] (score 1, diepte 1 OP) I'll have to check it out!
[cod7ukv] (score 1, diepte 0) OH my goodness oh my goodness. I am so excited that you have tried a foot peel! They are my favorite things ever!

I have never used Baby Foot, but I regularly (app once every 1.5 months) use a similar product: [TonyMoly Shiny Foot](http://www.amazon.com/TONYMOLY-Shiny-SUPER-Peeling-Liquid/dp/B00BCHME3G). Here is a [review with pictures](http://www.fanserviced-b.com/review-tonymoly-shiny-foot-super-peeling-liquid/) by someone from July of last year. (**WARNING: fairly gross images of the snake-like shedding that you refer to in your post**) My feet looked exactly like that when they shed-entire calluses came right off my heels.

Some words of advice based on my experience: Nothing will happen for the first few days. Don't be concerned. Mine always start peeling around the third or fourth day after I've done the soak/booties. 

I recommend wearing socks around a lot as your feet are shedding, or there will be skin all over the floor. Also, because the chemical foot peel essentially dries out the top few layers of your skin entirely, I find that if I moisturize my feet at night and put socks on, the skin peels of much easier and quicker. 

My boyfriend does these now too. Foot peels rock!
[codzy2x] (score 1, diepte 2) Ooh, is it?! How much was the Baby Foot, if you don't mind me asking? I am happy at the prospect of having found you a cheaper foot peel! You feet will be perfect on your big day :)
[codec8l] (score 1, diepte 1) >I'm also didn't think it got rid of my really tough callouses in a lasting way.

You need several treatments to get rid of the calluses. Also, you generally have calluses for a reason (walking/running a lot, being overweight, just having bad feet), so they area always going to come back. This definitely isn't a permanent solution.
[codt94b] (score 1, diepte 1 OP) I'm also worried about my arms, which is why I'm considering a dress with 3/4 sleeves.  Also, I'm not sure if it's your thing but from what I hear, a spray tan (a light one--not jersey shore orange!) can help make you look even more toned?
[codtjg6] (score 1, diepte 2) I've seen pretty dresses with 3/4 sleeves and little lace jacket-thingies that can be added to strapless dresses!  (and not really my thing to get a tan, but I appreciate the advice!)
[codtwtn] (score 1, diepte 3 OP) [I'm thinking something like this](http://media.theknot.com/ImageStage/Objects/0031/0139958/main_image.jpg) I like that the lace shows some of the arm, but I think it'll help *suck in* and shape my arms so I won't feel as self conscience.  Plus, I'm getting married in November in Massachusetts so I'm hoping it'll also keep me a little warmer.
[coe25y5] (score 1, diepte 4) Really pretty!  And a great idea for November!  A big reason I'm probably not going to look for something like that is it will be too hot in July.
[codbpq7] (score 1, diepte 0) I recently learned about eyelash extensions and am really tempted to try them out but they are like $300. Also, if we're talking about extreme I'm thinking about Invisalign. It's something I've wanted to do for years but the impetus of being photographed at my wedding is makes me want to get started now.

There will be no pretty feet for me. I have seriously ugly feet and no amount of pampering is going to fix my weird hammer toes. And I know I am probably alone on this but I hate the idea of getting a pedicure. They skeeve me out. So, I'll make sure my toenails are trimmed and paint them some unobtrusive but opaque color myself to cover up how gross my toenails are underneath.
[coe2oir] (score 1, diepte 2) How long did the lash extensions last? Because it seems like it's only for like a month  (if I read correctly) and cost around  $300. Or at least they do in my area.
[coeufsf] (score 1, diepte 3 OP) That sounds about right.
[codc1as] (score 1, diepte 0) Does it chemically burn the skin off?!?! Looks scary! Did it burn or tickle?
[codemmz] (score 1, diepte 2) Well that's a relief. I personally think I wouldn't do that as the chemical thing seems to bother me for some reason - but it does sound pretty neat!
[code66j] (score 1, diepte 0) Baby Foot definitely works! Its also incredibly disgusting. Make sure you soak your feet every day for about 10-15 minutes. I just plug the drain in the shower. 

Also, you'll probably need multiple treatments in order to get significant results. One treatment works, but if you have fairly significant calluses, three-four treatments will do wonders.
[codt43l] (score 1, diepte 1 OP) I just finished soaking my feet for today, no peeling yet but my skin does feel a little tighter then normal.  I can't wait for the gross shedding! :D
[codter1] (score 1, diepte 2) When did you use the booties? I just did my last treatment this past Sunday, saw a tiny bit of peeling Tuesday, more Wednesday, and A LOT on Thursday. I'm pretty much done peeling now actually.
[codtue3] (score 1, diepte 3 OP) I used them last night!  So I'm hoping to be peeling by Sunday.  I did soak my feet an hour before using, and left the booties on for 2 hours.  And today I soaked my feet for 20 minutes.

=== THREAD 189vp54 ===
SUBREDDIT: r/weddingplanning
DATUM: 2023-12-03  SCORE: 148  REACTIES: 56
TITEL: Do you think those shoes would come out of my feet while dancing at my wedding since there is no back support?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kbtns7u] (score 402, diepte 0) I’d be careful with these shoes mainly because the stones on the front will catch on your dress
[kbu63tp] (score 395, diepte 0) Former shoe fitter checking in. Backless shoes in a wedding dress are the best possible recipe for a sprained or broken ankle imaginable. Do not take the chance!

If you're willing to spring for Manolos, there must be dozens of gorgeous shoes that have straps that you can get instead. Please don't risk a backless shoe with a wedding dress.
[kbtpr96] (score 254, diepte 0) Even if they don't come off, your feet will be tired and aching. It takes a whole different set of muscles to keep mules on. You could have a shoemaker add an ankle strap.
[kbtq4nr] (score 139, diepte 1) This. My mother had crystal gems on her shoes and instantly ripped up the front of her dress. We had to sew it back together at the reception.
[kbttq9z] (score 83, diepte 0) What everyone else is saying is true- you do use different muscles with mules and normally I’d say the crystals would convert me. BUT. I (way more in the past than I am now) am a bit of a shoe person lol and Manolo Blahniks are by far the best made shoes I’ve ever worn. They really do take things like structure and quality into account. Go try them on if you can, and you can bring some fabric and kind of see if it gets stuck, if that makes sense? And definitely move in them!
[kbu9sje] (score 48, diepte 1) Yes, this!! I wore flats with crystals on the front and they kept catching on my dress as I walked. I kept having to kick my feet loose until I was able to switch shoes. Definitely take that into consideration!
[kbtpc4e] (score 38, diepte 0) So I haven’t worn these shoes personally but I did wear mules to another wedding and they were fine for dancing. The heel was thicker though. I’d be more concerned with no back and the skinny heel (I prefer a closed shoe or strap with a heel like that).

With manolo’s I don’t find the beading too sharp but there is a risk it will catch on tulle, crepe, and other softer or textured materials. It would be fine with something like silk mikado or materials like that.
[kbuqooq] (score 31, diepte 1) Just came here to say this! I wore these for my wedding and couldn’t walk at all because the stones kept catching on my dress. I had to change into some spare shoes my friend. Apparently painting the gems with clear nail polish can help.
[kbu76s2] (score 23, diepte 1) If I’m spending that much money on a shoe, I’m not having a clear strap added 😂
[kbtw1ru] (score 22, diepte 0) I have these shoes in emerald green and they’re the most comfortable pair of heels I own. I’d go with a lower heel though.
[kbtxbf4] (score 21, diepte 0) I have these pairs. Theyre comfortable but just be mindful of the material of your dress as the rhinestones can get caught in it
[kbv02hm] (score 18, diepte 1) Flat mules yes, gravity alone will keep these on. And you in pain!
[kbv5sx8] (score 16, diepte 1) Yeah I wore a pair of very similar Manolo Blahniks for my wedding (although they had a back) and had no issues with the crystals sticking. And I had an all lace dress too which you’d think would be more prone to that!
[kbvyx0w] (score 13, diepte 1) Happy Cake Day!
[kbu092d] (score 12, diepte 0) I think these shoes are going to come off your feet just walking down the aisle!
[kbup4im] (score 9, diepte 0) I tried this pair in store and they were horribly uncomfortable. I also noticed that even in my right size, the shoe felt loose because the top part with the jewels was too large for my foot and is not adjustable.
[kbu8n0n] (score 8, diepte 0) I don't think they would but what I do think is that your feet are gonna be sore af. I would try to bring a 2nd pair of other shoes, maybe flats or sneakers, to change into during the reception if your feet don't last the entire time
[kby37nw] (score 7, diepte 2) I am going with backless cause shoes always hurt the back of my feet. But I am also not wearing a traditional dress with a train or anything. It's just ankle length, so I should be alright not to trip.
[kbvv8ra] (score 6, diepte 1) Seconded. I had to switch shoes because the ones I bought were tearing my dress up, even from just standing in them at the fittings
[kbvbhqx] (score 6, diepte 2) I agree. They are very nicely made shoes. Once you hit that 800+ range for shoes, the construction is much more comfortable. Though mules and ball gown kinda suck. In a short dress those are fine. OP should get the OG manolo’s. Comfy, good quality. The version similar (I believe badgley mischka) are also nice. I kinda prefer their sequin look too 😤
[kbucwrk] (score 6, diepte 2) I mean, better a clear strap that no one knows is there, than an awkward tumble and broken ankle mid dance
[kbum28u] (score 6, diepte 3) A piece of plastic is not going to support the foot in any case.

I guess it's my age or something but I just don't understand why people can't see the risk here. From what I can tell, none of the commenters that seem to think this is okay have worn their backless high stiletto heeled shoes with a wedding dress that has a train.🤷🏼‍♀️ These shoes are not safe to wear for that purpose. NOT. SAFE.
[kbuuhvi] (score 6, diepte 4) I just got married and wore backless stilettos and had no problem walking in my train, but they definitely made my feet sore because walking so much for pictures meant that my feet were tired sooner. But I had a change of dress and a shoe change to go along with it. I wouldn’t have wanted to wear them all night, I wore them for just four and a half hours and was so ready to change shoes.
[kbu1il3] (score 6, diepte 0) Agreeing w everyone else. U could also switch to flats for the receotion/dancing. And those shield for the rest of the time.
[kbua2m4] (score 6, diepte 0) I wore these at my wedding and had a change of block heels just for my first dance. It was choreographed and had a lot of turns so I didn’t want to risk my heels getting caught in my dress. I did change back into my Manolos for the rest of the night and it was fine during open dancing although they’re not the most comfortable. I have no regrets choosing these though because they really popped in the detail shots!
[kbuexbk] (score 5, diepte 0) I tried these shows on at the store. They are the most comfortable pair of shoes I have ever worn. The rule about mules does not apply when you’re talking about manolo blahniks
[kbuey3g] (score 5, diepte 0) I would wear different shoes while dancing.
[kby9nqd] (score 5, diepte 0) Ballroom dancer here.

If I'm being honest, those shoes are what my nightmares are made of.

A good dancing shoe has strong heels, great back support, is flexible, and allows beautiful gliding with the perfect grip.

Character Shoes are extremely versatile and great for dancing. Latin shoes are arguably a little more stylish though.

My advice would be to wear these shoes if you like them (just watch out that the jewels don't tear your dress) and then slide on a pair of character, latin or ballroom shoes once the dancing begins. 

(As a side note, PLEASE remember to break in your wedding shoes! The best way to do it is during your dancing lessons, if you're taking any.)
[kbucn7u] (score 4, diepte 0) I switched to sneakers for my dance time
[kbvwl8l] (score 4, diepte 0) I own a pair and I never wear them with a long skirt- you could rip your dress and pull it a stone- would be GORGEOUS for a tea length gown however!
[kbtyzu5] (score 3, diepte 0) You cpuld get an invisible (clear) ankle strap attached
[kbw7u6x] (score 3, diepte 2) Thanks :)
[kbulgxx] (score 3, diepte 0) Yes, and I don't think those shoes are made for dancing. Or walking. Or standing. That skinny heel looks very uncomfortable.
[kbv3xvu] (score 3, diepte 0) These look like a nightmare to move around in to be honest. If I ever wear heels out, I wear chunky heels with straps around my ankle. I’m clumsy and would definitely break an ankle otherwise.
[kbv76kn] (score 3, diepte 0) You should really have two separate pairs of shoes for your wedding: one for the ceremony, one for after the ceremony. You don't want the reason you remember that day to be because of the pain you felt while walking lol
[kbvhrxs] (score 3, diepte 0) I want manolo’s for my wedding too! Great taste
[kbvjenv] (score 3, diepte 0) Maybe you could wear it to a different occasion during the week of the wedding ?
[kbwti92] (score 3, diepte 0) Id consider getting different shoes for dancing :)
[kbxiw39] (score 2, diepte 1) Yep, this is true! But seamstresses can sometimes fix it by adding a ribbon along the bottom. Source: it happened to me
[kbvfsbs] (score 2, diepte 4) There are whole entire shoes made of clear plastic that support the foot lol so idk what you’re on about. Plus, these are Blahniks. They will support a foot just fine on their own. A stretchy clear strap can be added to the back just to prevent the unlikely event it may slip off. 

Idk what age has to do with it. But imagining that an extremely well-crafted shoe is akin to wearing a fire hula hoop down the aisle, just because it doesn’t have a .5 inch tiny little strap around an ankle, is kinda toddler behavior.
[kc5l81e] (score 2, diepte 3) I have the same issue with the back of my feet. I had a ballgown with a train and it was fine for me with my bejeweled shoes. Not sure why the downvotes. Just my experience.
[kbutx5u] (score 2, diepte 0) I had shoes similar to these but flats, as soon as I got to the reception I ended up just going barefooted
[kbuzpyl] (score 2, diepte 0) Could you switch to a reception shoe? I do think this would be harder to dance in if drunk but I really want to enable this purchase because I love this shoe lol
[kbvs09x] (score 2, diepte 1) Lmao what
[kbww533] (score 2, diepte 0) My cousin’s fiancée wore similar shoes to the rehearsal/rehearsal dinner - I feel like that might be a safer option while still including them in the wedding festivities!
[kbxnwi8] (score 2, diepte 0) I’m going to wear flats. That’s it!
[kbxx1xt] (score 2, diepte 0) Girl you will want to change trust me. I got pearl sneakers and they saved me. My husband had to go get my shoes in the middle of pics bc I was miserable.
[kby2jgn] (score 2, diepte 0) Between the actual heel itself and being open like that, I’d consider a different shoe. I wore the absolute “comfiest” heels I could find which was the [Naturalizer Vera](https://www.naturalizer.com/product/womens-vera-dress-sandal-3019511/creme-brulee-leather-ec0226867?currency=USD&partnerid=paid_search_google_pla_pmax-heels&gad_source=1&gclid=CjwKCAiAjrarBhAWEiwA2qWdCKndO_Jqz8HogvLJ2Gl-jHpOY9kIUDzWCB7qjhTzfdYdRcOz0SYEohoCud4QAvD_BwE&gclsrc=aw.ds) sandal - block heel, lots of cushioning - and I was so ready to be done wearing them after all of the photos and the ceremony. I ended up swapping them out for white Birkenstocks for the reception.
[kby7ot3] (score 2, diepte 0) You could try tit tape on the inside to glue them on a bit?
[kc0cm0b] (score 2, diepte 0) I had these exact shoes for my wedding! ❤️ they were perfect and so comfortable for all day through photos and even into the reception. I never ended up taking them off and was able to dance just fine. As long as you size yourself perfectly in the shoe it won’t come off. Manolos are a little finicky with sizing but if you have a narrow or normal foot width you should be good to go!
[kc0d1xe] (score 1, diepte 1) I wore these exact shoes to my wedding and the bottom of my dress was all tulle and was very long. The only time it ever caught was when I went up a long flight of stairs but the rest of the day went totally fine. You can always wrap clear Saran Wrap around the hems and the base of the shoe for walking down the aisle if you’re nervous about it catching at that point and then remove it for photos and dancing. I didn’t bother though and it was fine.
[kbyiflt] (score 1, diepte 2) I don't know why you're being downvoted for your actual experience lol. I can't wear most heels unless they are backless. It's just what my body and feet do best in.
[kc5l33k] (score 1, diepte 3) I get downvoted for everything on here! 😂 But yeah same — I get horrific blisters on my feet so backless was a great move for me.
[kbufpy1] (score 1, diepte 0) No but they look extremely uncomfortable
[kbus4wt] (score 1, diepte 0) I cannot recommend enough getting ankle support. I got these and I wore them my entire wedding and reception, I didn’t even switch into my sneakers until cleanup! https://www.italist.com/ca/women/shoes/high-heeled-shoes/mirabel-flex-pump-pumps-in-beige-leather/13613801/13781492/michael-kors/?sembox_source=GoogleCA&sembox_content=Feed&gad_source=1&gclid=Cj0KCQiA67CrBhC1ARIsACKAa8S-QjfKYkjgF6O-AD9aehPL9ajgk_jcarzrV_Et18EKXe3fQHFYq1gaAtvDEALw_wcB
[kbvro8r] (score 1, diepte 0) She will wear once. If it was summa, I’d say do the bare feet thing with the fancy lace thong for your feet and ankles. They’re gorgeous.  Find some kind of beautiful flat with straps. You’re only gonna wear them once so you don’t need to spend a bunch of money.
[kc4yuuj] (score 1, diepte 0) I help with weddings and had a bridesmaid walk out of her backless heels down the aisle on Saturday! So I definitely recommending a back and/or straps for support.
[kbvh587] (score -3, diepte 0) Ah, the age old conundrum of people hating on things for no real reason other than they are popular or trendy. Please don’t listen to 99% of these comments. I think Blahnik has figured out how to design a mule that will support and stay on a foot by now. Seems to be lots of people in here that want you in a chunky orthopedic Velcro shoe because they, themselves, like to be contrarian hipsters that would never justify a pair of shoes that expensive.
[kbxiuuz] (score -5, diepte 1) I had backless Jimmy Choos and it was totally fine. They were also stilettos and I was married on decking lol.

