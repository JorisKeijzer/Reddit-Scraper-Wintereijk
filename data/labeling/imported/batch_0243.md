# Label-batch batch_0243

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
Schrijf het resultaat naar `batch_0243.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1xu71de, 1synr0j, 4jnsdl, 1i2vgeo, 1o1fqn6).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1xu71de ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-11-12  SCORE: 17  REACTIES: 48
TITEL: First month at an FC and my feet/legs are destroyed. Does it get better?
POST (source_id=post):
Been at an FC about a month now, 10 hour shifts on concrete. I knew it'd be rough but my feet and calves hurt in ways I didn't know they could. First two weeks I thought I'd quit every night.

Good insoles helped my feet maybe 30%. I stretch on breaks. Still, by hour 8 my legs feel like concrete blocks and by the time I get home I can barely stand long enough to cook.

Does your body actually adapt to this or do you just get used to hurting? What's in your after-shift routine that actually works? Not trying to sound dramatic, just want to know if I'm missing something obvious.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sikl7akarno] (score 24, diepte 0) Try wearing compression socks too
[19sipilavnclg] (score 24, diepte 0) The root cause is fluid pooling in your feet and lower legs. 

When you get home after shift, lay down on your back and put your legs straight up against the wall. This will help relieve a lot of that extra pressure in your feet. If your site has a stretching zone, you may be able to do that during break. 

Compression socks will help. Long term, going to the gym and lifting weights can help by increasing the strength of your heart pumping.
[19siyie8yda4j] (score 8, diepte 0) my feet don’t even bother me anymore. It’s my hands wrists and forearms.
[19siz16r5mutf] (score 7, diepte 2) I've done this exact thing in the wellness zone/stretch area at multiple sites. 

Because if 10 minutes on my break makes the rest of shift materially easier, I'm gonna pop a towel down and lay right tf down.
[19siqmdxxwhog] (score 7, diepte 0) When you come home, put your feet up. Get your feet above your heart for 10 minutes. A lot of the pain is vascular. Compression socks (tall ones up to the knee) will help during the shift, but can cause their own discomforts over time.

Make use of the Zappos return policy and try a bunch of different safety shoes. 

Take care of your feet. Even if you aren't going to shower right away, wash them. Epsom salt soaks. Moleskin. Change socks twice a day. 

Yes, it gets better. After long enough it gets worse again. Your body will adapt, but it isn't indestructible.
[19sikiwn4zxxg] (score 6, diepte 0) Yes it'll get better
[19siuslkphjlw] (score 3, diepte 1) Lmao you wanna lay on your back anywhere in an amazon building?
[19sj0we64v1q8] (score 3, diepte 1) Same, 5 years in and I have a shoulder that’s constantly “stuck”. My hands and elbows bother me everyday. If it weren’t for my partner being an LMT I would have quit years ago 😭
[19sin18zt2phc] (score 2, diepte 1) Just don’t take ibuprofen on an empty stomach. Always eat something even if it’s like a banana. Shit will fuck you up. I ended up in the ER cause I was taking it for shoulder pain I had and was tryna make it through the work week and  Tylenol/acetaminophen wasn’t helping and more than once I took it on an empty stomach and made my stomach hurt so damn bad. 

I was on a bland liquid diet for almost a week. 

Just different flavored broth, tea, water basically. After a few days I was allowed jello and Ice cream. Then after that bland diet and absolutely nothing acidic.
[19sixxdua12th] (score 2, diepte 0) I’ve worked there for 7 years and my feet still come home hurting. 

Right now, it’s probably thanks to the shoes I have because they’re so worn out and I can’t get new ones for free until next year 🙄🙄

They’ll always be aching by the time you get home, but the actual pain of it will ebb the more you work there. You gotta find shoes that work for you mostly
[19sijz7qymmpx] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[19siofjnmw2gw] (score 1, diepte 0) Gotta get insoles man there’s some on TikTok that feels like your walking on clouds they’re so good!
[19siqynto9g91] (score 1, diepte 0) Yeah it gets better GET INSOLES!!!! ASAP!!

Also also never limp or slow walk. Walk your normal pace or you're forcing your body to use extra energy to slow it down and put unwanted force on your muscles
[19sirj32tb2io] (score 1, diepte 0) Wear two layers of socks and take a hot bath every night it helps and try to bend and lift in certain positions
[19sis17sv4io0] (score 1, diepte 0) Yup. My feet are a bit sore but the end of the week but thats about ut
[19sis60enaef6] (score 1, diepte 0) As others have said: insoles and compression socks. But if you’re walking a lot in your path, moleskin and hydrocolloid bandages wrapped around your toes. Anywhere friction occurs, tape it. I also purchased a foot spa that bubbles and heats, and I put a little Epsom salt in it after a shift and watch a show while I let them boil. It helps a ton. 

Stretch and wiggle your feet through the pain a bit to get them moving again. That stiffness will last until you flex the muscles and work the joints. 

Best luck!
[19sis66yf7ddt] (score 1, diepte 0) 4D cloud insoles. It gets better.
[19sivgb8lr4w5] (score 1, diepte 0) remove your shoes on your breaks. it helps a lot.
[19siw780vsxad] (score 1, diepte 0) What is your role?
[19sjuxlcp8xvm] (score 1, diepte 1) You can return your work shoes at any time for any reason. Return them for new ones and you will still get your next pair when it’s time.
[19siyfan76s1s] (score 1, diepte 0) for me it didn't but i got better at managing the after effects. elevation and compression socks for sure but also ice & STRETCHING. tight calves can cause foot pain.

now i have some cold wraps but i used to put a trash bag on my feet and stick them in an ice bath.

i think i cried the first time bc it felt so good
[19sj0duk8br7m] (score 1, diepte 0) It depends on what you're doing and how much you walk. For me, i'm not as young as I was so it takes about a month/month and a half of consistently moving to get used to it again starting from no activity. I'd think you're on the tail end of it. If you walk more than 30 miles a day though maybe not. That's the most I adjust to.
[19sj0ohbzfr7n] (score 1, diepte 0) Compression socks, get Hoka’s and put the shields on them, yes it’s allowed, and get a foot massager machine, absolute game changer.
[19sj0vll0p18h] (score 1, diepte 0) Its Gets 100× better you get stronger,faster more energy and you feel good doing it!
[19sj137lgylqa] (score 1, diepte 0) If your able, You might check out combat stretch & 90 90 stretch. Up protien intake. If possible.
[19sj35l4hq0lh] (score 1, diepte 0) Try standing on your toes by leaning forward a bit. I have a bad tendency to put all my weight on my heels snd this helps alot
[19sj4xazyeyyt] (score 1, diepte 0) A couple months and your feet will be okay.
[19sj6efxlkfwl] (score 1, diepte 0) After at year at idx even the hard days dont bother me much. It hasnt paid off much wallet wise but ive gained quite a bit of muscle I guess
[19sj6iu8r5f2b] (score 1, diepte 0) Look into getting some work shoes or work boots. It will make an amazing difference. Plus buy wool socks or hiking socks. Also some cheap driving shoes that will let your feet breathe after long shifts. Or just some old sandal. 


Before I got some work shoes. I tried three different type of insoles and most of them only lasted me 8 hours before I started to feel "golf ball" type pressure on my feet.
[19sj826x0d3er] (score 1, diepte 0) Yes it’s normal because you are using muscles and bones that you’re not used to using, it will go away with time. Your body will hurt tremendously.  Give it time, it will go away and you will get used to it again
[19sjactxkje6b] (score 1, diepte 0) I love when people say im getting jacked from this job....you mean getting carpel tunnel...you won't be able to stay jacked when ur body stop moving right.
[19sjbminv6ao1] (score 1, diepte 0) Get cloud insoles and buy foot ginger pads it will help a lot
[19sjclmzrhait] (score 1, diepte 0) I’m grateful for everyone who provides feedback here.  I’m a nubee to Amazon and warehouse work.  Here are my initial lessons learned:

1.  Know your feet.  Are they flat?  Not everyone has high arches, so keep that in mind when choosing shoes and insoles.  I have flat feet and like the U-Power Neon or Arrow (true to size and should feel roomier than normal shoes) combined with SuperFeet Run Cushion Low arch.  (I have not tried the free Protalus insoles yet.). Make sure you’re using your Amazon discount on Zappos!

1A.  Get good breathable socks to ward off blisters.  I did research on these Amazon FC Reddits and found many recommended the Balega Blister-Resist socks (regular not light).  They’re $$$, but I’ve tried many brands and these Balegas are winners.  Bundle and save plus look for sales.

2. Know what your feet look like when they’re not hurting.  You should be able to see swelling.  If it is pain due to swelling, be cautious if you have heart or circulation problems.  (See a doctor.)  But a general rule of thumb is to elevate your feet above your heart so the fluid drains out of the feet and gets circulated by the heart.

3.  Stretch.  I don’t follow my own advice always.  Stretching may look goofy, but it’s really important for recovery.

4.  Ignore others that call us “pussies.”  My boyfriend of 20 years is a construction worker (technically HVAC journeyman) - that culture is brutally mean.  We’re all humans from different backgrounds sharing the same experience (at Amazon).  Give yourself credit for trying.  Not all of us grew up doing manual labor.
[19sjcu7x75f28] (score 1, diepte 0) Once I bought separate insoles to put in my shoes, it’s been 100% better. If your shoes have no support, then they’ll always not have support. Your feet can get used to the job, but it’ll still hurt from lack of support.
[19sjd8mufip34] (score 1, diepte 0) The first month is absolutely going to be the most brutal adjustment period. I remember crying in the bathroom because my feet and calves were in such pain. But after that your body gets accustomed to it and it's not anywhere near as bad. You'll still get sore from doing repetitive labor on your feet all day, but it won't feel like your body is being stabbed.
[19sjln6s6hk74] (score 1, diepte 0) Yeah you’ll get used to it. I use my shifts as free cardio😎😎😎.   


https://i.redd.it/75zkcx3n891i1.jpeg
[19sjmaqtbhv2b] (score 1, diepte 0) On top of resting with your feet up, don't overlook a hot bath with Epson salt. It genuinely helps
[19sjmk5rxgtj6] (score 1, diepte 0) Means you're not in shape
[19sjur7m3xy82] (score 1, diepte 0) Compression socks, good shoes, stretching before bed. Alleve at bedtime.
[19sjwfniqimwy] (score 1, diepte 0) 6 years in. your body adapts, but not as much as you want it to lol. What actually changed things for me: the insoles (which you have), compression socks during shift, and FitKing air compression boot at home. 20 mins on the couch with it and my calves stop throbbing. IT's the one after-shift thing that keeps me functional for the next day. Concrete is just rude to your body, period.
[19sk7jxf9v9fn] (score 1, diepte 0) It does not get better. Everything at Amazon is worse than the day before. After a year or so of working there, you would rather play in the street and go to work. It is a bit like working at a daycare.
[19skydlkhr2io] (score 1, diepte 0) No it never get better. My knees and finger joints hurt now. Amazon will work you to the bones. Good luck fellow Amazonian
[19sikdrpyuwlh] (score 0, diepte 0) It gets better. Good shoes and insoles go a long way. Stretching is very important too if you do pick. I recommend flexweave for shoes. I get the male version because it fits better than women's. Some Dr. Scholls insoles also do the trick. Lastly, Ibruprofen is a lifesaver.
[19sj0kemnmc8y] (score 0, diepte 0) It gets better
[19sj2rqad7k3k] (score 0, diepte 0) Y’all are pussies. I have cerebral palsy and I’ve done this for years. As far as manual labor goes it’s really easy. Just get some shoe inserts and maybe some compression socks and suck it up
[19sj47wvivh4y] (score 0, diepte 0) ![gif](giphy|d2ZcfODrNWlA5Gg0)
[19siv0ggcj0qq] (score -1, diepte 0) It gets worse

=== THREAD 1synr0j ===
SUBREDDIT: r/walmart
DATUM: 2026-04-29  SCORE: 16  REACTIES: 47
TITEL: My feet hurt so bad how can i ease this at work
POST (source_id=post):
I just started working at walmart for the first time as a stocker (this is my first job) and my feet hurt like a motherfucker. I know its probably my shoes being one of the reasons and i carry a bottle of ibuprohen with me. What are some things that can help with this?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oivnaa3] (score 13, diepte 0) Hooka shoes.  Worth it
[oivr908] (score 11, diepte 0) My feet hurt bad for the first couple weeks, standing/walking on that hard floor sucks when you’re not conditioned to it. My feet eventually got used to it.
[oivzv1i] (score 9, diepte 0) Don't get hoka. They're 150+ per pair and will get destroyed in months working as a stocker. I fell for this trap and am still upset about it. Get some decent steel toe work shoes and then get *good quality* insoles and compression socks. I recommend Superfeet. Only 60 bucks a pair and they last over a year. This combo has practically cured my foot pain. I'm still a little sore at the end of the day but it's not agonizing pain any more.
[oixtj1v] (score 6, diepte 1) I'll piggyback on the anti hoka message, any shoes you'll wear will be destroyed in 4-8 months,  so unless you're willing to drop 200-300 dollars a year on work shoes alone you're better off getting some New Balances or something
[oiwp17a] (score 5, diepte 1) I bought some last week 250$ on Amazon 🤣 they are worth it, yes.
[oivutqq] (score 5, diepte 0) hokas!!!!!!!! they are expensive but they are so worth it.
[oivphk4] (score 4, diepte 0) Hoka or get some really good insoles.
[oivx4il] (score 4, diepte 0) Gel insoles to start with. After a while your feet get tough. I walk 25-30k steps a day and i wear vans
[oixp95t] (score 4, diepte 0) Go get your feet scanned at a running store (usually free) and find out what shoes or insoles your feet need.  I recently did this and the plantar fasciitis that i’ve had for two years is  mostly gone

Asics, Hooka, onclouds, Brooks are all great shoes for walmart floors. Hell even some sketchers can be good with the right insoles.
[oix50w2] (score 3, diepte 2) No longer at Walmart, but a lot of the nurses I work with have them, so I gave them a go. Their website might not have the best deals, but 15% off if you have a nurse family member (or first responder, podiatrist, personal trainer). The membership is awesome - free to join, free shipping, and free returns in 60 days - even if you've clearly worn them.
[oiw7c0t] (score 3, diepte 0) I agree with the gel sole comments but if you’re okay with spending money, Hoka Bondi’s.
I prefer their wide toe bondi 9, I have a pair of Clifton’s but at the end of the day my feet are still sore with those. The bondi 9s I own make my entire shift bearable! It’s way better than killing your liver with ibuprofen. I also did a lot of foot care when I first started, your feet are going to have blisters and be the sorest ever getting use to being on them for HOURS.
[oiwerro] (score 3, diepte 0) hokas and new balance are very good
[oiwewjj] (score 3, diepte 0) 7 out of 10 people buy the wrong size shoes.
Ball of foot in widest part of shoe.
Can put a finger in heel of shoe although not easy.
You did not grow up in the era of a shoesalesman.
[oixq2u8] (score 3, diepte 1) this is true! I recently went to a running store where they scanned my feet, i’ve been wearing shoes that are too small and using insoles that were for the wrong arch type
[oiyfmio] (score 3, diepte 0) Nice shoes will definitely help. If you can’t afford them yet, they can be expensive, just a decent pair of insoles will help for now. Everyone will recommend Hokas, and I do as well, but there are other brands that are just as good. Find a good model for walking, try to find them on. Old models often go on sale and are worth buying despite being “outdated.” I wear Hoka and Brooks. Started for running, transitioned into work shoes. I prefer the brooks but that’s just a matter of how they fit me. Highly recommend both. Hoka are known for their max cushion which is probably why everyone loves them and recommend them for standing all day.

Just look into any serious running shoe brand and you’ll probably find something worth checking out. Some models are better for standing and walking so do a bit of research, lots of good running shoe review websites with TONS of information.
[oivmhi5] (score 2, diepte 0) Will suck especially bad first 2 weeks. Feet get used to it more or less. They start hurting in the mornings but go to normal when you actually start working.

I did buy new shoes but they weren't expensive; my last ones were so used they didnt have insoles anymore.
[oivmn17] (score 2, diepte 0) wear comfortable shoes, also, try soaking your feet on warm water with epsom salt after work,

I wear converse shoes coz it has a soft insoles and does not hurt my feet much,
[oj1ygxq] (score 2, diepte 2) >your feet will be bigger and swollen at the end of the night

This is exactly why I recommend compression socks for the job. It helps so much with the swelling and fatigue by keeping the blood moving
[oj1zvou] (score 2, diepte 2) For safety. I've been here nearly 3 years and I can't even count the number of times my feet have been saved by the steel toe shoes I wear. Whether it's a pallet, cart, or freight falling on them I've saved myself so much pain. After a week you get used to it.

[I use these which are available at Walmart stores.](https://i.imgur.com/IvWGV52.png)  They look like regular shoes and they're inexpensive (40 dollars). For their price point they're super durable; I'm on the same pair for about 14 months now
[oj306r0] (score 2, diepte 4) Dawg if it works for them and every situation is different its not a big deal 😭
[oiw1ctd] (score 2, diepte 0) https://preview.redd.it/bhhad3bvj2yg1.jpeg?width=960&format=pjpg&auto=webp&s=69304d5943332d2379f2486048f14e85b5f5aacf

Spray feet with this before you put socks on
[oiwhojj] (score 2, diepte 0) Same. What helped me was getting some insoles . I did try the best/most expensive solely walmart had. Works but my feet still felt really sore. Pro tip: get compression socks - doesn't have to legitimately be known for compression per se (I just wore my "more" expensive Nike socks - they have some compression) and get memory foam insoles. 

My favorite, although hardly any protection, were "hey dudes".I started from there, with their comfy soles. I slowly added them to my shoes - that's just not steel toe and got used to different shoes. Once I recognized that, I just mixed and matched - also combined it with a memory foam insole I bought from Amazon. For someone who's not used to it, I took me almost 3 months before I wasn't limping or sore no more. I still needed to add my Amazon foam insole to shoes I wore, but I wasn't, again, sore or had to go easy. I bought used Nike dad shoes (tekno m2) and wore basic Nike shoes most days (af2, air maxes, etc) with insoles and it never bothered me  so much. Again, it takes getting used to, but your sole imo is what matters the most. Get some good ones and most shoes can be undefeated in this field with the right support (I wore Nike af1s mostly once I found the right soles).
[oiwt9va] (score 2, diepte 0) find the right shoes. it could be trial and error. I kept getting brooks (160$ each) because of the high praise for foot pain and they just werent the right support for my particular feet. Cheap asics ended up immensely improving my foot pain at work. Also dont let callouses build up on your feet if that ends up happening, they will cause more pain
[oizux60] (score 2, diepte 2) he needs to do a foot soak and scrape all the dead skin off
[oix3kpz] (score 2, diepte 0) On cloud
[oix580p] (score 2, diepte 0) Make sure your socks are good
[oixgbcg] (score 2, diepte 0) Hoka bondi 9 works for me

https://preview.redd.it/ki9u8mewj4yg1.png?width=1080&format=png&auto=webp&s=263c469eabf006a3399f9a930838fbc3fb38cbda
[oizjnp0] (score 2, diepte 0) Altra shoes. Wide toe box, good arch support. Less than Hokas. You can find them on clearance online or at your local REI.
[oivnsx3] (score 1, diepte 0) Genuinely get good shoes. Your feet are responsible for a surprising amount of foot back and knee pain if they're worn out or badly fitted.
[oivvo0i] (score 1, diepte 0) I wear gdefy energias.  Great for the feet and knees.  Still expensive unless you can find an off season or lightly used pair on ebay.
[oivzd3s] (score 1, diepte 1) Been wearing vans the whole time but just got a new pair and replaced with z liners Insoles hadn't been a week yet but so far it is not ideal for insoles
[oj1ej7x] (score 1, diepte 1) Why do you want steeltoe boots for working at Walmart. That is just adding to your fatigue.
[oj21tm2] (score 1, diepte 3) If you are dropping pallets on your feet then you need to be way more careful cause that shouldn't happen. I've been here for 2 years not and I've worked 3 separate jobs at two different Walmarts and the only time I had anything close to crushing my feet was when we were moving entire aisles with rollers. Freight and carts aren't a big enough deal to need steel toes and just regular boots would be more than enough to protect against that. I wore steel toes for a few years and it felt so great to get those weights off of my feet once I got a new pair of boots. If you are buying cheap boots then don't expect too much from them but if you can save up around $300 for a pair of real work boots they will do wonders and last for years. My last pair lasted for around 6-7 years and I abused the ever loving shit out of them while I was doing dirt work and they still lasted me for a long time and I wore them every day since they were my only pair of shoes.
[oj63f1w] (score 1, diepte 5) And like the whole point of my post was trying to save money versus buying Hoka and bro over here like "just save up 300 for some work boots"
[oiw2pua] (score 1, diepte 0) I double up on insoles. I use a gel insoles on top of a Dr. Scholl's Air-pillos.
[oiw7pzj] (score 1, diepte 1) I should have added you can find out what type of arch you have! That’s honestly the best thing to do so you don’t waste money. I have a high arch and hokas really support it and the movement. If you have a flat foot, hokas can feel like any other shoe to you.
[oiw88np] (score 1, diepte 0) I walk 40k+ steps a day, just get some gel souls to put in your shoes. I wear cheap Walmart brand shoes with the gel souls and my feet don’t hurt at all.
[oiw8h5n] (score 1, diepte 0) Shoes dont matter for me.
I use snow boots for most of the year as I like the ankle support.

Inserts are a must have, though your legs are going to kill you for at leasy 2 weeks while they get used to all the walking.

My legs still sometimes hate me and ive been doing it for over half a year at this point. 

Drinking Gatorade helpped me when my legs really hated me.
And when they start to hurt again, i drink some and it fixes the issue.
[oiwcr30] (score 1, diepte 0) If it's your first job, I assume you're a relatively young person or maybe even a young person. In which case, read this and benefit:

Your feet swell up from hours and hours of standing. It's ever so slightly but it happens. To that end I say, buy a hi top pair of shoes 2 sizes up and stuff two of the same exact insole in there. The more expensive the insole, generally the better the support. 

In my case I'm screwed but Ive spent 25 years skateboarding, so consider this information to be very relevant to your problem. You can also wear compression socks, and if you're worried about the style of said compression socks, look no further than oldbonestherapy.com.

Good luck. Don't quit a job just because your feet hurt. Get it under control.
[oiwla3b] (score 1, diepte 0) I went through 6 pairs of shoes. Its the cement floors. I bought some hokas and put some insoles in and now have a fallen arch. (Which may or may not be due to the cement floors) Good luck!  Its been a year and a half for me.
[oizqti5] (score 1, diepte 1) We have a cap 2 guy that can barely walk due to callous on his feet.  From wearing cheap work boots for 30yrs.
[oiwzwue] (score 1, diepte 0) Inserts are a lifesaver and get the good ones. Usually more expensive but they will help your feet
[oix041g] (score 1, diepte 0) I used my timbs with insoles
[oixfwmg] (score 1, diepte 0) If there's room in your shoe, 2 per shoe

https://preview.redd.it/yqh16oqhj4yg1.png?width=1080&format=png&auto=webp&s=4b244e58c9a00564f4e2aeebdc38de531fc963e4
[oixshsv] (score 1, diepte 0) Not the hokas noooooo use the Nike vermos!! WAY BETTER QUALITY HOKAS ARE SCAMMMMM SCAMMMM ! GET NIKE VERMOSSS
[oizprcr] (score 1, diepte 0) compression socks with the shoes.
[oizxhzw] (score 1, diepte 0) Sketchers Memory foam sneakers. Im a cart pusher so I walk A TON. I pay like $60 a pair and they last between 9-12 months. Longer if I really push them.
[oj1kap9] (score 1, diepte 0) Go to a running store and get fitted. I wear Brooks. Not the best looking shoe I own, but my feet feel great all day. I paid just over $100 as they were on sale. I refuse to buy the Hokas. There are a lot of options but going to be fitted is important.
[ojbpzvg] (score 1, diepte 0) My first two weeks at Walmart , I couldn’t walk.  Could barely step up on my porch.   It did get better with time as I got use to. Definitely get good pair of shoes with good support.  None of those flat shoes.
[p3w5n27] (score 1, diepte 0) Trust me, you will get used to it

=== THREAD 4jnsdl ===
SUBREDDIT: r/Frugal
DATUM: 2016-05-16  SCORE: 38  REACTIES: 46
TITEL: What are some fairly cheap, but great work shoes for someone on their feet for 8 hours
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d383y4d] (score 13, diepte 0) Dansko clogs
[d384cur] (score 7, diepte 0) Ok, former shoe store employee of many years here.

My personal favorites are Asics, Merrells, Brooks & Saucony. These are a little pricy but you can catch them on clearance sometimes and your feet will thank you.

In a general sense here are some things to think about. In an 8 hour shift, your feet will sweat. Something mesh and breathable will be a big help. Don't get the holes TOO big or they'll be prone to tearing. 
Also, look for built in gel in the soles of the shoes. I'm not talking about the insole, that's replaceable, I mean the actual sole of the shoe. Great for impact and shock absorption. 

There are a lot of other things to look for based on your needs. If you tend to pronate (walk on one side of your foot or the other), possibly a reinforced arch would help.

Last thing I'll say, in my opinion shoes are like tires on a car, and after so many miles put on them they need to be replaced. So invest in a good pair but maybe start saving up to get your next ones when the time rolls around.
[d383aeb] (score 5, diepte 1) This was my thought. I pay $300 for red wings, because $50 shoes last 6 months. See: Sam Vimes’ ‘Boots’ Theory of Socioeconomic Unfairness.
[d383ja8] (score 5, diepte 0) Seriously?  Crocs.  I know they're ugly as sin, but they last forever and work well for supporting your feet.  I even wear them as slippers, but they were popular at the hospital I used to work at.
[d38s92g] (score 5, diepte 2) They're kind of clunky and heavy but the support and how sturdy they are more than makes up for it. You get used to it. Another thing about them that seems counter-intuitive is that they have zero padding in the bed of the shoe. 

I waited tables for 10 years and wore Dansko clogs (the same pair) for the last 7 of them. 6-8 hours of walking on concrete floors, 4 nights a week can really mess you up. Plus I usually took the mezzanine so I was doing 30-50 flights of stairs a night too. All while carrying loads. I literally could not have done it without my clogs. 

There's a reason why they're so popular in restaurants and hospitals.
[d384hwi] (score 5, diepte 0) Keens.
[d389exx] (score 4, diepte 0) Pay me now or pay me later. If you're on your feet for 8 hours a day, don't cheep out on shoes!
[d38jqn8] (score 3, diepte 1) I googled it and I gotta ask in the most polite way: How are these in any way shape or form comfortable? They look so clunky and heavy. 

But looks can be deceiving right?
[d38a88l] (score 2, diepte 2) Upvote for Pratchett reference.
[d3879eo] (score 2, diepte 1) I didn't feel terribly fashionable but I wore a pair throughout pregnancy, also finding them comfy enough for use as slippers. Given that they showed pretty much no signs of wear I think they're an excellent value. Shame about the aesthetics, but, it's one hell of a practical shoe. In any situation with a built-in excuse like a job that kept me on my feet, I'd go straight back for another pair of Crocs.

My kid wears various styles of them and I notice she can put hard kid-style wear on them and they get passed on instead of thrown out -- I suspect the durability is a major advantage of the brand name over some of the imitations.
[d386wtk] (score 2, diepte 1) I LOVE these, Sanita, too.
[d38kikg] (score 2, diepte 2) The sole is shaped to conform to your foot. It's the support which provides comfort, not a squishy sole.
[d384pjj] (score 2, diepte 0) I found some of the memory foam Skechers on Amazon for $30 ish! They provide a lot of arch support, definitely made my work day easier!
[d386v3d] (score 2, diepte 1) Seconded. Girlfriend got a pair, if they fit my feet I'd be wearing them allllllllll the time.
[d38d7y9] (score 2, diepte 1) Came here to recommend these! I work in a hospital...I'm on my feet all the time. The ones I have are mesh on the sides and are very cool for being memory foam. One $40 pair usually lasts me almost a year and a half. Great shoes!
[d385i7w] (score 2, diepte 0) SASS shoes are worth the cost.
[d388vqs] (score 2, diepte 0) You didn't mention the style. 

Cheap is a subjective term. I bought a pair of Ecco's three years ago that I've worn 4 days a week since. They are comfortable and look like new (almost). The initial cost wasn't cheap, but the TCO is incredibly low. If I recall, they were $180, $60/yr so far. Hard to find a cheap pair that are that cost effective.
[d3832dh] (score 1, diepte 0) If I knew, I'd be wearing them instead of these expensive Red Wings.

That said, sometimes the cheaper option is to go for an excellent insole. I like superfeet. ~$50, but they do the job for a year.  They mold themselves to your soles over a couple of days, then they're golden.
[d3845pe] (score 1, diepte 1) I came here to mention superfeet. They'll take almost any shoe and make it supportive. They wear out pretty fast though. 8hrs per day on feet I'd say you'll have to replace them every couple months.
[d3862e8] (score 1, diepte 2) I'll take your word.  I'm not on my feet all the time anymore.  I take a couple of good walks a day, but not eight hours worth.
[d386j4a] (score 1, diepte 3) Sometimes they go on sale. Personally, I buy OK boots then when the insole gives out I pull it out and replace it with superfeet ad infinitum. Especially walking on slick concrete warehouse floor (90% of on-your-feet jobs outside of restaurants and retail), the soles basically never wear out. 

You can buy $150 boots and replace the superfeet 2 times a year, and in about 2 years you've spent as much as you would have on $300 boots, but by the 2 year mark $300 boots have to be re-insoled, but that costs more than the superfeet. $150 dollar boots generally have easily removable insoles. I've found the cheap boots + superfeet to be cheaper in the long run.
[d38m90b] (score 1, diepte 1) A ton of the full time career servers I know wear these. So do the cooks. They make loads of different styles and they are so comfy. These are my travel shoe of choice. I just spent two weeks in Europe rocking a pair.
[d387tcd] (score 1, diepte 2) Sanita is where it's at.  Dansko originally was an import company. They lost the rights to the original shoes. Sanita is still the original quality.

Calzurro is good too
[d38sbb0] (score 1, diepte 2) I've never tried those. Never needed to as my Dansko clogs will.not.die.
[d38txyj] (score 1, diepte 3) The only ones I ever had trouble with are the wool clogs.  I had a pair split down the side, which was unfortunate.  They were my favorite.  I get tired of the sandals after a few years and sell them for half what I paid on ebay and buy a new pair.
[d38bppt] (score 1, diepte 1) The heels on my Saucony shoes wore out after only a month. I wonder if it's because I wear an ankle brace, but even then, I put on my shoes carefully.
[d39jk4w] (score 1, diepte 2) Are you using a shoe horn? They make some longer ones that are good for using if you have a brace. (assuming you mean the back of the shoe wore out)
[d39jvbf] (score 1, diepte 3) I haven't tried the shoe horn, but maybe I'll look into the higher ones!
[d39dqgq] (score 1, diepte 1) I had to buy a new set of these 4 months into em. The memory foam caved in that time but they were like walking on clouds when I used them.
[d3860a7] (score 1, diepte 0) Dickies makes shoes and boots. They sell them at Walmart and they are really good for the price
[d388xlo] (score 1, diepte 0) Skechers go walk . I love them. For walking anyway.  I assume they work just as well standing.
[d38b6od] (score 1, diepte 0) Skechers ☺
[d38c4ug] (score 1, diepte 0) I wear cons.

I like the flat soles, after the intial break in (of your feet) you're golden.

Your feet are made to flex and *support their own arches*. Unless your feet are borked. Then you need something special.
[d38g8v6] (score 1, diepte 0) I quit using cheap shoes when I was working, now retired, invested in MBT's with helped me a lot (bilateral knee replacements.)
[d38ibd6] (score 1, diepte 0) I'd ask what are your work shoe requirements? If your like me and in a restaurant, then crocs and clogs are useless too as they do not meet the work safety requirements. Too be honest, I use to buy cheap shoes that would fall apart within a year of work, and just decided to buy me a pair of Alegria shoes. 125 for the pair but going on 2 years strong, and I work in a busy restaurant. Work shoes are one of those I'd say is worth spending the money on for a good pair, especially if you're on the feet for 8 hrs a day, 5 days a week. It makes a difference.
[d38rlrv] (score 1, diepte 1 OP) i work at a deli, and am on my feet most of my day
[d3b5ram] (score 1, diepte 2) Try the plain black sketchers work shoes.  They have slip and oil resistance and feel great.  They look sort of OK.
[d38pucp] (score 1, diepte 0) i know nurses wear compression socks
[d38urtd] (score 1, diepte 0) Honestly, i would invest in custom orthodics. That way you can just switch out the insoles to whatever cheap shoes you want and your body will suffer less.
[d3960ti] (score 1, diepte 0) I worked in a shoe store for five years and my mom has spent most of her life in the comfort footwear industry so these are my suggestions: 
SAS, made in Texas, seem expensive but they are built to last and are some of the most comfortable shoes I've ever worn. They are technically orthopedic, and you can tell that some of the styles are for those 65+, but dig around and you can get a great neutral shoe from them. 

I also rec Saucony Jazz, those old school style ones, the insole is extremely comfortable and you can snag a pair of 'em on sale for about $30. 
Merrel, Dankso, Naot, Sketchers go walks, and Crocs have always worked amazing for me too.
[d39cruc] (score 1, diepte 0) Crocs.  Try them on, they're very comfortable but won't last very long if you're walking a lot on rough surfaces.  About $30/pair.
[d39gdou] (score 1, diepte 0) Wolverine makes good boots, as does RedWing.
[d39pjqn] (score 1, diepte 0) I just got Fila Memory Foam work shoes. No slip, memory foam, and only $40 or $50 on Amazon. Majority of reviews are saying they're great.

So far, I love them. Lots of comfort. Good support. Works great for my 12 hour days. My feet still hurt, of course. But I no longer feel like my muscles are on fire.
[d39r8hh] (score 1, diepte 0) Don't mean to sound vain, but are there any fashionable shoes to wear for standing on your feet? I really don't want Keens, crocs, or Dansko clogs.

=== THREAD 1i2vgeo ===
SUBREDDIT: r/Frugal
DATUM: 2025-01-16  SCORE: 26  REACTIES: 46
TITEL: Cheapest way to protect hardwood flooring from bed's feet?
POST (source_id=post):
I have tried the felt pads before but maybe the ones I got were too small because eventually we noticed the bed shifted. I thought to just get an area rug but then I read they also require felt rug mats underneath to protect the floor. Rugs are expensive enough already without adding that. Anything else I'm not thinking of? I'm renting and don't want to ruin the floors and get charged for it on move out.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m7hq1q5] (score 45, diepte 0) If you want the cheapest option aka free, you can get a carpet square sample and use those under the legs ?
[m7hq540] (score 28, diepte 0) Rubber furniture coaster\cups


And using VHB tape to keep them attached to the legs is sometimes necessary, for us it is....
[m7i73uv] (score 12, diepte 0) Turn the bed over. Put the mattress side down.
[m7hpak9] (score 9, diepte 0) Could tennis balls work for your bed's feet?
[m7hqeso] (score 8, diepte 0) socks?
[m7hvcq7] (score 8, diepte 0) $1.25. Dollar Tree sells a set of multiple sizes of furniture protectors, or buy a rug there and cut it to fit underneath (soft side down).
[m7hy8wk] (score 6, diepte 0) Furniture coasters would be a low priced and easy option. Some that aren’t designed to slide around would be ideal.
[m7i33yw] (score 5, diepte 1) Came here to say this - There is a floor covering warehouse near me and they occasionally throw out non-slip carpeted floor covering squares. They would be perfect in this situation.
[m7i659f] (score 5, diepte 0) Put a carpet under the bed
[m7hoyjl] (score 4, diepte 0) there are mats to put under your desk chair to protect your floor from damage when rolling around, maybe that is an option
[m7hy44t] (score 3, diepte 1) Would work great to prevent scuffing but would also make the bed slide around easily.
[m7hr2do] (score 3, diepte 0) My local hardware store has 24" x  24" squares of commercial grade carpet. They are very thin like many office buildings have but super durable. Buy four of those for like $10 total
[m7hvl0b] (score 3, diepte 0) Baby mitts or socks from the dollar store?
[m7iggnr] (score 3, diepte 0) Coasters!   Get a set of coasters with a lip on them.  You can often really nice ones at a thrift shop.
[m7ioan0] (score 3, diepte 0) For a no cost stylish way ...   
Pop into you local big box hardware store, got to the laminate flooring aisle.   
They usually have these free 3 inch by 2 inch samples, often with a foam backing that prevents slippage, and they are hard enough to protect the underlying floor.
[m7j31vg] (score 3, diepte 0) Caster Cups, especially for pianos, would come in large sizes. Casters are the opposite of glides. They're to prevent movement and cushion a floor. I see them as all the hardware stores, but when we moved, I bought everything we needed from Amazon in a bajillion materials and sizes. Including for our piano, it has double wheels on each leg.
[m7kecqo] (score 3, diepte 1) Wheels can damage a floor too
[m7hs32t] (score 2, diepte 1) Bloody good Idea 💡
[m7i3bni] (score 2, diepte 1) This is the best answer by far.
[m7i5hw0] (score 2, diepte 1) This is the way
[m7hxefr] (score 2, diepte 1) Yeah I bought some of that grippy mat stuff you put on shelves or in cupboards and cut squares of it for the bed legs.
[m7hv481] (score 2, diepte 0) Floor rug
[m7hvcki] (score 2, diepte 0) Most aesthetic is carpet, cheapest probably a furniture padding
[m7hwvuq] (score 2, diepte 0) Try an area rug or if you want really cheaper free go find some discarded carpet remnants
[m7hwxig] (score 2, diepte 0) Cheapest? A wad of toilet paper or a rag.

Inexpensive and aesthetic probably a coaster or a moving slider.
[m7i0zn6] (score 2, diepte 1 OP) Thanks I'm looking into that because it pretty much worked before except for an area where it came off
[m7i2sth] (score 2, diepte 0) Old t-shirts and towels,  get some gym floor pads
[m7i8f94] (score 2, diepte 0) Cardboard gaskets
[m7ivxpt] (score 2, diepte 0) put an old sock (or two) underneath each leg if you want a truly frugal option that wont shift.
[m7hpfxw] (score 1, diepte 0) I recommend 2 small runners and some of the nonskid shelf liner. It’s nonskid, rug, and frame. The nonskid protects the floor and stops sliding.
[m7lpw3f] (score 1, diepte 1) Wow, that is a great idea, it's literally an exact match solution. How did you come up with?
[m7lald2] (score 1, diepte 1) Chair socks:  https://www.youtube.com/watch?v=eVUTxp3nhV8
[m7hvecx] (score 1, diepte 0) You are overthinking it. Initially I thought you have these expensive or antique flooring but it’s a rental! Get a rug and be done with it, I’ve never used a rug mat under mine. Try Amazon, they should have some cheap rugs. The purpose of those is more for very thin rugs not to slide around. Or just get some bigger felt pads that cover the leg.
[m7hwffw] (score 1, diepte 1 OP) Am I? I thought a rug would do the trick too but then I was reading online about how they damage the flooring. Idk how.
[m7i7od4] (score 1, diepte 2) Unless you have high gloss laminate or high gloss hardwood flooring then the “damage” would be minimal as in microscopic scratches. It’s the same risk as wearing shoes inside and may scratch the flooring. Laminate is very resistant so if you don’t mop your floors with excessive water then they should stay in good condition for a long time
[m7ltcq5] (score 1, diepte 1) I have some Flor™️ squares under the legs of my adjustable bed, flipped so the carpet side is towards the hardwood. That allows the bed to slide when needed, but not with a gentle push.
[m7i6n53] (score 1, diepte 0) You fan buy rubber caster cups on Amazon
[m7oxaeo] (score 1, diepte 1) 🤣🤣❤️
[m7jh1ec] (score 1, diepte 0) replace the bed frame with one with wheels
[m7jz6vn] (score 1, diepte 0) What are you protecting the floor from? Scratches?

Look at your bed feet. Is there anything not smooth about them? File it down.

I've had hard wood floors all my half century of life and beds and have never had the feet of my bed scratch my floor.
[m7k49j4] (score 1, diepte 0) I've used cardboard successfully - folded into four layers slightly bigger than each leg. I use mini sliders now but only because I had extra.
[m7ks2am] (score 1, diepte 0) tennis balls. Just make an incision like a plus sign and put the leg in it.
[m7lh2kl] (score 1, diepte 0) Card board. You can add a few layers under each foot.
[m7moa55] (score 1, diepte 0) Big blocks of wood under each foot to expand the surface area of the compression..
[m7mwg0d] (score 1, diepte 0) Shoes.
[m7mxr6h] (score 1, diepte 0) My bed has feet that are sort of like big cones that are circular at the bottom, and I too could not find sticky felt pads the right size & shape. I ended up getting packs of laeger rectangular felt pads and cutting them to fit. I believe I was able to trace 2 circles per pad. I used an exacto knife and cutting board. It was a bother but they work. It has been almost 9 years now and they have held up.
[m7vt7m4] (score 1, diepte 0) The slipstick gorilla pads. You can cut them up into desired sizes and they DO NOT MOVE
[m8e5j5w] (score 1, diepte 0) Liquid nail and a felt pad. The cheapest option would be going to the landfill and getting some old carpet to put under it.
[m8tmysx] (score 1, diepte 0) risers

=== THREAD 1o1fqn6 ===
SUBREDDIT: r/nursing
DATUM: 2025-10-08  SCORE: 268  REACTIES: 46
TITEL: My manager wanted me to come back to work… with a broken foot.
POST (source_id=post):
To preface, I have a broken foot. It hurts like hell and I can't walk without severe pain. I already tried to work on it once with the post-op shoe and it made it so much WORSE. So, my primary care provider wants me to stay off the foot as much I can until I can see ortho this week & she put me on urgent leave til then.

Cool. I let my nursing manager(s) know that I put in the leave with the third party company that does our leave management, but per my physician, I won't be able to work and just wanted to give them a heads up. 

She replies, “Well, it’s still pending, so I’m gonna call them and clarify if you need to return to work until it’s approved.” 

GIRL. WHAT. Be so for real. HOW. What’s the vision here? You want me to crawl? I can’t even make it from the bedroom to the restroom without wanting to scream, and you think I’m gonna pass meds, lift patients, and do compressions? 

Like okay, sure. I can picture it now, “Sorry Lisa, I know you’re dying, but it’s gonna take me two minutes to get to that code button.” Let me just hobble to the crash cart real quick.

Of course, they told her no, my leave is immediate even if not approved yet. I'd only have to work if it was denied. Because it's emergent. 

This job is psychotic. The system is deranged. I can’t wait to claw my way out of this toxic-ass nightmare that is bedside nursing and never look back.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nig6iy5] (score 190, diepte 0) Your manager is a bitch. Even in the complete and utter shit show that is healthcare I don’t think any of my managers past or present would have pulled this shit.
[nig95bb] (score 76, diepte 0) Why do so many nurse managers suck ?? Speedy recovery OP
[nigc6b4] (score 49, diepte 1) It's the bitches that get the job.  You have to be willing to tell your staff to politely go fuck themselves and get the job done with whatever resources are available.   Good managers in nursing are few and far between.  Treasure them if you have them. I have seen them, I know they exist but they are the exception not the rule
[nig8piz] (score 45, diepte 0) That's insane. I broke my foot, healed, and then asked to come back to work. The hoops I had to jump through!! I basically had to beg and insist I was good to go. This was in Canada.

The one big thing they were concerned about was my cast being an infection control risk - try that angle??
[nigapie] (score 33, diepte 0) I would show up to work with a cast, cane, walker, crutches or those scooter thing. 😂🤣😂🤣 one time they asked me to show up to work sick, and I did. Went to the manager for a “meeting” while I was sneezing and coughing left and right.. guess who got sick days after?!?! Everyone on my trail- 4 people in the admin area.
[nigeplw] (score 32, diepte 0) Can't you just hop around on one foot??? You have two????


Your manager sucks. Hope you have a quick recovery.
[nihjolc] (score 23, diepte 1) There are a lot of managers who will treat their employees shitty when it comes to a medical issue because they don’t understand the severity or complexity, but there’s absolutely no excuse for healthcare workers. So I’m saying this is a higher level of bitchiness that I cannot comprehend.
[nigns95] (score 23, diepte 0) Last year where I work, sickness was bad. Like, BAD bad. So many staff members getting sick - fever, malaise, cough, you name it - and our official policy is “cannot return to work until fever free without the aid of medication for at least 24 hrs.” I got sick, felt like death, had a fever of almost 103, called at like 2pm and said “hey, I’m running a 103 fever, won’t be in to work tomorrow” and they were like “oh well it’s too early to call in, try getting rest and see how you feel in the morning.” Like, no? I know my body, and I know that when I feel barely well enough to get up to pee, I won’t be able to work a 12 hour shift the next day. It’s also against policy to work within 24 hrs of a fever. I was just like “no, I won’t be there.” Done.
[nigzs7o] (score 16, diepte 1) Every now and then there are exceptions. I was off work for 3 weeks after cancer surgery. They left my pto alone and paid me my regular pay while I was off. I was absolutely shocked
[nignffu] (score 16, diepte 1) Doing the lords work.
[niggj17] (score 11, diepte 0) I hate that FMLA or temporary disability is done through a 3rd party at some companies these days. I had to take some time off work for medical reasons similar to you and this FMLASource company that they outsourced it to was rude, asked for more info than they were entitled to, and when I said “no, you don’t need to know anything more than my doc said don’t work” they pitched a fit but ultimately dropped it and gave me the time. I quit soon after because unit culture sucked there but that was definitely a contributing factor
[nih7o68] (score 10, diepte 2) My old boss did the same for me when I was sick. But alas they pushed her out eventually. The good ones never last.
[niiwbq9] (score 10, diepte 2) I had a heart attack that resulted in a triple bi-pass. I used up my PTO and sick time. I couldn’t take FMLA because I was employed by this company just short of a year. When I went back to work, I was told by my manager that I wasn’t eligible for light duty because I hadn’t injured myself on the job. Despite being told by HR that I would be on light duty until I was able to go back in the field.I lost my job, my insurance ran out. It was a nightmare. Thank God for good friends. My best friend flew from Kansas to New Jersey and signed me up for Medicare and disability. Others brought me food and checked up on me.
All my manager had to do was allow my light duty for a while and I would have been fine. Unacceptable as a human being
[nigo905] (score 10, diepte 0) I had one like that. She wouldn't switch roles when I blew out my knee, so I showed up on crutches to do patient care. Got reassigned really fast.
[nijv9dp] (score 7, diepte 1) They just need that little scooter that keeps the leg elevated. I've seen some doctors zoom around on it. I'd be having the time of my life zooming around. Zoooooooom.
[nigv8gn] (score 7, diepte 0) Get FMLA paperwork asap. Let HR know what your pos manager is doing. Besides being cruel, it’s also illegal. Keep your head up. Look for another job or at the very least a transfer.
[nigwr00] (score 6, diepte 1 OP) The hilarous thing is she was just off earlier this year for a stress fracture in her leg. She was off work for WEEKS.
[nigst3a] (score 6, diepte 0) Man the way I’d go STRAIGHT to the local news…
[nii6dr0] (score 6, diepte 0) Only go through HR not your manager from now on. When I put people on a Leave I  tell them your manager gets to know nothing the only person you talk to is HR.
[niii01a] (score 6, diepte 0) One of my roommates has surgery on her foot and was originally prescribed 2 weeks of rest/leave from the surgeon. “What do you do for work again? OR nurse? You’re taking 6 weeks off.” That’s for a reason
[nij3cqf] (score 5, diepte 2) That’s exactly what I did. Called at like 5 pm the night before. “I’m still sick, have a fever. Won’t be there.”
[nil88jn] (score 4, diepte 2) The way I would immediately crash into a wall on one of those suckers lol.
[nigit9q] (score 4, diepte 0) Please find a different job. They cannot possibly be that stupid?
[niizjtf] (score 4, diepte 1) Also fuck that because I’d be calling out early so I can go the fuck to sleep and not wake up two hours before my shift to call out
[nihpkq2] (score 4, diepte 0) You could be in your deathbed and your manager would expect you to work.
[nighbto] (score 3, diepte 0) I would crawl on the ground and then start crying for mass effect and really make a scene
[nigq00s] (score 3, diepte 0) if my job was that bad i would’ve been like “have you worked with a broke. foot before? were you able to reach the crash cart during a code??”

i’d been looking for a new job.
[nih24i4] (score 3, diepte 0) That is the kind of shit that would push me to apply for jobs during leave.
[nih6k0l] (score 3, diepte 0) I had severe morning sickness, nauseous and vomiting on and off.  My manager told me to just pull a trash can over and vomit whenever I need to.  Plenty of trash cans.  Crazy woman.
[nikp5g5] (score 3, diepte 1) I forgot where, but I saw a scene/skit in something about the manager showing up to the worker’s funeral to ask their relatives to cover their shifts 😭
[niix8i8] (score 3, diepte 1) I wished I had known this back when I had the heart attack
[nij3bld] (score 3, diepte 2) Sadly, no one ever tells patients this.
[niii4dc] (score 3, diepte 0) I broke my tibia, fibula, and posterior malleolus on July 27th. Surgery July 30th. Out 7 weeks, returned to work Sept 22nd, felt pressured and stressed about going back. Felt like I could've used 1-2 more weeks off. This is my 3rd week back. Still hobbling and limping, uncomfortable all the time. Swelling by end of day needing hours of elevating and icing. Definitely no running to any emergencies any time in the near future.


Your manager is insane. Do not go back and further injure yourself.
[nigd56g] (score 2, diepte 0) I once had a contract cancelled because I broke my foot. I cannot believe a manager is trying to get you to come in!!!
[niljeot] (score 2, diepte 3) I already crash beds into walls, so it wouldn't be new for me 🤣
[nigiod0] (score 2, diepte 0) Can you reach out to your employee health people/dept?
[nih4hc2] (score 2, diepte 2) Please add this to the main post. The audacity of this woman!
[nihs070] (score 2, diepte 0) I have a broken foot right now. I've been off for four weeks in a splint and will be off for another four in a boot, and that is all per my doctor. I'm not able to push, pull, pivot, or drive. Tell your boss to stick it and take the time you need. Depending on where the fracture is, it may take longer to heal, especially if you're pushing yourself. You really didn't want to make it worse.
[niib11i] (score 2, diepte 0) Your manager is an asshole. I’d report this shit to HR.
[nijsg1d] (score 2, diepte 0) I’m so sorry she tried to do that to you. Bedside nursing will steal any joy you once had for your job. It’s so awful and toxic so much of the time. 

   I had a manager like this once. I had lots of issues with him but this was my main one. I had picked up a couple extra hours before my 3-11 cause we were super understaffed. So one of our other LPNs was working the floor as a CNA and she was wheeling someone back to their room from the shower and didn’t realize she had left a trail of water. I came walking down the hallway, slipped and landed hard on my ankle. So I’m sitting there hoping the swelling will go down when the 3-11 supervisor comes in. And he’s told by the 7-3 manager that I’m gonna have to go to at least urgent care to get it checked out per facility policy. And he’s like “oh well I cut my thumb so I can’t do much with it and I need her to pass meds. I can’t work the cart like this.” So the other manager looks at him and just says you’re not serious right now right? How is she supposed to push the cart when she can’t even stand?” Then he told me to leave and go get it checked out. Thankfully they didn’t see anything broken on the X-ray. But I was told to be off my foot for awhile before getting sent to ortho who sent me to PT which didn’t really help. I was forced back to work but thankfully at least kept off the cart for a bit.
[nimh6ul] (score 1, diepte 4) True, i'm already a terrible bed driver.
[nigtx0a] (score 1, diepte 0) Do nurses also take the do no harm oath?
[nik25m7] (score 1, diepte 0) That’s absolutely ridiculous expecting someone with a broken foot to come back before ortho clears them is unsafe for you and your patients. Managers like that are exactly why so many nurses are done with bedside. Glad HR and your provider backed you up. Take care of yourself first.
[nikdosb] (score 1, diepte 0) Oh hell no. Fuck your manager. That’s some BS.
Take your leave and use that time to look elsewhere. It’s so much better out there.
[nikj20z] (score 1, diepte 0) I have to constantly remind myself that no one wants their job. Nurse manager is a shitty job a majority of the time anyway, they get shit from both ends.

I just go in expecting shit from them, so I don't feel offended when I see it coming.
[nikzj04] (score 1, diepte 0) Unless you’re a proficient hand walker, nope. Has the nursing world list its last thread of dignity?

