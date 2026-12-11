# Label-batch batch_0261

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
Schrijf het resultaat naar `batch_0261.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 5l0zd3, 1csrn6a, q9cys7, kl7tcq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5l0zd3 ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-12-30  SCORE: 7  REACTIES: 12
TITEL: having trouble finding shoes - help?
POST (source_id=post):
Okay, so I'm 5'1" and my FH is 6'4". I know I want to wear heels for my wedding day, not just because of the height difference, but also because I'm a plus size girl and the extra height really helps with my silhouette and the drape of my gown. The absolute most comfortable heels I've ever worn are [these](http://imgur.com/a/WA0Tg). They're discontinued now, I think, but they're from the LifeStride Velocity line. I can wear these puppies all day long at work (and I'm on my feet a lot, I work at an elementary school) and not feel a thing. They've got memory foam, they're wide enough for my feet, and they don't rub at all. If I could have these exact shoes in ivory or blue or gold, I'd be soooo happy - just because they're so damn comfortable. BUT they never made them in any color other than black. 

So here's what I need:

- height (2.5" - 4" with a platform)
- wedding-friendly color (gold, ivory, blue, rose-gold, or copper)
- comfortable as fuck (I can wear them ALL day without having to change out of them)
- no stiletto heel (I'd prefer a chunky tapered heel, much more stable, and takes the weight off the balls of my feet)
- extra points if they're sort of vintage-inspired (I'm also considering [these](http://www.modcloth.com/shop/shoes-heels/the-zest-is-history-heel-in-navy) since I have them in black and tan and they're fine if I break them in)

Any suggestions? I'm totes open to "bridal sneakers" if they've got some platform to them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dbs6sfr] (score 3, diepte 2) Why was it removed?!?
[dbsa6iz] (score 3, diepte 3) Looks like it might be caught in the spam filter - message the mods and they should be able to fish it out for you.
[dbs7o0h] (score 2, diepte 4) Is it in your browser history?
[dbs6mpy] (score 2, diepte 0) These three are so cute! http://www.modcloth.com/shop/shoes-heels/book-signing-soiree-heel-in-pink?ufm_source=pinterest&ufm_medium=share&ufm_campaign=pdp_share

http://dollydynamite.com/products/1808193-lace-oxfords-apricot

https://www.google.com/amp/s/www.pinterest.com/amp/pin/59109813837879704/
[dbstlh0] (score 2, diepte 0) Have you come across any of Rachel Simpson's line? I wore her Mimosa heel for my wedding and they were hands down the most comfortable heels I've ever worn. Her whole range is vintage inspired and most are in the colour family you're looking for too. Good luck with your search!
[dbsuk9y] (score 2, diepte 0) I've heard that dance shoes are comfortable while still being pretty. They look rather customizable. I wasn't able to hit up a dance store before I found shoes that worked.  Funny thing is that the Zest shoes were my goal but no one was making/selling them at the time. 

I love my rockports. Many of them have addidas insoles/soles in them so they're super comfy. They have different styles and sizes. They've been a brand that I can reliably find wides in cute styles. I've only bought from amazon because I can't find a place that sells the women's locally. 

Cole Haan has Nike insoles in many of their shoes since they're owned by Nike.
[dbs5kgv] (score 1, diepte 0) http://www.elegantsteps.co.uk/gardenia-by-rachel-simpson-ivory-leather-vintage-designer-wedding-or-occasion-shoes
https://s-media-cache-ak0.pinimg.com/736x/33/1b/1e/331b1e04628367a23e9d039d3b7dd38d.jpg
Several cute options here: https://www.pinterest.com/explore/low-heel-dress-shoes/
[dbs5mwo] (score 1, diepte 1 OP) Oh my god I LOVE these! And I love the button!!
[dbs79dh] (score 1, diepte 3 OP) I don't know!! I should've saved the link :(
[dbs6lib] (score 1, diepte 0) I'm not huge on heels myself, so I can't speak to the comfort, but for the look you want I'd suggest finding a store that carries Seychelles shoes. I'm on mobile so linking is a pain, but they've got a lot of the vintage feel you mention and have lots of styles with a supportive stacked heel!
[dbsp5wz] (score 1, diepte 0) Have you looked at the Toms wedges? I can't speak to them personally (I have narrow feet, do they're too wide on me), but I've heard a ton of people say that they're really comfortable.
[dbt33b3] (score 1, diepte 1 OP) I'm thinking dance shoes. They're built for being on your feet all day, and they're customizable and pretty.

=== THREAD 1csrn6a ===
SUBREDDIT: r/AgingParents
DATUM: 2024-05-15  SCORE: 13  REACTIES: 12
TITEL: Mom’s spending
POST (source_id=post):
My parents are early 60s, so I’m thinking of the future. Neither of my parents is in great health, so it’s a constant update of doctor visits and med changes. Nothing really life threatening, but definitely a lot of little things. 

My dad still works for a major corporation making low six figures. He’s worked there for decades. They have good health insurance. But my dad has a tooth infection, and they have had to max out credit and pawn some stuff, just to pay for the dentist. It’s criminal considering they have dental insurance, but he’s already maxed out benefits for the year. 

I guess this has me thinking about the future. They have no savings, and have borrowed against retirement a few times. I’m not sure how much they have left. My mom’s health makes it impossible to hold a job outside of the home. At this point, they don’t believe my dad will ever be able to retire. But he may eventually have no choice.

Anyway, my mom has a spending problem. She doesn’t buy huge things, but lots of little things. Instead of buying my daughter one outfit, she will buy ten. Tons of shoes that she can’t wear because they hurt her feet. Random things for me that say “daughter” on them. Knick knacks, magnets, tshirts I’ll never wear. I appreciate that she wants to “spoil” us, but when they don’t have any savings, it’s unnecessary and excessive. And at the root of why they have no money saved. Their home is paid off, but it is not a big asset. 

Now with their getting older and having health issues, it is becoming clear that I may end up having to care for one or both of them. And if they have nothing to support them, I am going to be left in charge financially. And I am not prepared for that. My husband and I are making moves for future security, but we don’t have it yet. And I’m really worried what will happen to them if I can’t take care of them. 

I don’t know how to talk to my mom without sending her into a depression spiral (she is extremely sensitive to anything she perceives as criticism and will basically think I’m saying I hate her and want nothing to do with her ever again)

I know she wanted to be the grandparent that spoils her grandkids, but I really don’t think she’s thinking of the future.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l47gppe] (score 5, diepte 0) Ooooh boy. 
I’ve dealt with similar issues.  She might NEED to get upset and pouty (if that’s her initial reaction to hearing logic,so be it). 

Where is your father in this situation? He needs to be part of the equation,too.

If your mother has spending issues,they have likely been going on for decades and are a coping mechanism that she needs to explore with a therapist.

I’m 59,so I have zero patience for the “talk to her gently” approach. She’s not ancient and has time to rectify this. 

As a parent she needs to hear,”You are potentially taking $$ out of mine and my husband’s future retirement and therefore harming us” The absolute BEST thing any parent can do for their kids is not end up financially dependent on them.
[l47dh3q] (score 4, diepte 0) It’s really difficult for children, no matter their age, to tell their parents how to spend their money, especially if they’re still working.   It comes across as controlling, even though your intentions are in the right place.   Also, it’s not your duty to bail them out or take care of them if they didn’t save for retirement or health related issues.  Unless you are asking for gifts for your daughter, you’ll just have to receive them graciously. I can’t control my parents (80s) even though I’d like to.
[l47dnzi] (score 3, diepte 0) I understand that she is sensitive, but I think it’s a conversation that you just need to have. State your worries and leave the ball in her court. You can’t control her reaction or feelings, but I think it might save you a lot of headache long term. Broach it as gently as possible, but don’t dance around the issue either.
[l4864zg] (score 3, diepte 1 OP) My dad doesn’t ever allow the conversation to happen, so I don’t know how he feels. She has been in therapy for decades, so I don’t know if spending ever came up. She has a sister who has had legal issues with spending, and she talks about her like they are completely different. They grew up with nothing, so I’m sure it stems from childhood.

I do hear her say often that tomorrow isn’t guaranteed and you can’t take it with you, so part of me believes she thinks she won’t live long enough to need money. But her parents died young. But her compulsory spending goes beyond carpe diem.
[l48otqy] (score 3, diepte 2) Then I think that you and your husband need to do what it takes to protect yourselves.  Do not sacrifice your retirement savings to subsidize your mother’s shopping addiction.

Your parents are far from ancient, and at their age and how you describe their employment situation, they should have decent savings.  It’s not automatically your problem that they don’t.
[l484j2o] (score 3, diepte 1 OP) I should have thought of that! I just asked her and she said that they called earlier and said it would be covered after all, so I’m assuming this is a case of my mom being an unreliable narrator, which happens quite often. I just hope she gets the jewelry she pawned back.
[l485esv] (score 3, diepte 0) Thinking about the future is always so depressing.

I'm sorry your parents are in poor health. 

Your dad's earnings almost certainly have gotten him to what's called the "second bend point" in social security, so that will be helpful.  And if he were to pass, his social security benefit would become your mother's.

Those little things your mom is purchasing I am certain look like *nothing* compared to what care costs in the U.S. (I'm assuming U.S.).  It's like saying, if only she hadn't chewed so much bubble gum...  Where I live, nursing home care costs 20K/*month*. Assisted Living starts around 5K, but as soon as any real assistance is needed, you're looking at one add-on after another. Someone on reddit recently posted about AL costing 5K/month and then 15k/month for all of the necessary extra help.

Anyway, 240K/year. For the vast majority of people it's just not possible to "save up" for that, and what kind of life would that even be?  

Long term care insurance is not the solution people once thought it would be: [https://kffhealthnews.org/news/article/dying-broke-why-long-term-care-insurance-falls-short/](https://kffhealthnews.org/news/article/dying-broke-why-long-term-care-insurance-falls-short/)

If your worst fears are realized, then this is probably just heading towards Medicaid. Probably the situation will be mom taking care of dad or dad taking care of mom for a long stretch of the future you've begun to worry about.

I do think it might be a good idea to help mom return some of those gifts (the shoes especially!) and get her money back. If nothing else, the hassle might disincentivize future purchases.  It's hard, I know. My FIL always buys me expensive garments for my birthday--some quite lovely, and some that would have looked amazing on my late MIL but that I could never pull off myself. I finally started just returning stuff so that his money would be refunded. I explained that what I liked even more than clothing was dark chocolate, and being FIL he sent me a box of the best dark chocolate I've ever had.😋 

Back to eldercare...  In this country (and likely in many others) it is a complete disaster. It might be helpful to think of it in the same way you would earthquakes, or hurricanes. It's just so much bigger than any of us.

Once the boomers hit the system in full force, who even knows what will happen. 

Let's just brace, see what happens, and go from there.
[l488kqc] (score 3, diepte 1 OP) Thank you. I feel better knowing about the social security. I was just thinking they were going to have to survive on whatever retirement and some kind of tiny benefit (I was picturing like $500 a month). But I looked it up, and it looks like they’d actually have a survivable income. 

I know they wouldn’t have a huge savings. I just hate knowing that they have been empty nesters without a mortgage for 20 years, and they still have nothing for emergencies. 

I made the mistake of mentioning Temu to my mom a couple years ago, so I don’t know how returnable most of what she buys really is. I just know she buys a couple hundred dollars every couple of weeks just of random things she sees on the site. And has a tendency to fall for scams. 😬 

It is depressing realizing that your parents are getting older.
[l49b6u6] (score 2, diepte 0) “Hey mom and dad, hubs and I are thinking about the future so we’re going to meet with a financial planner. Have you guys ever thought of that? Do you have any tips for me?” 

This works for getting your affairs in order too, which a lot of people do when their kids are young. 

Reframe it so you’re asking them for their advice/opinion.
[l4872i3] (score 1, diepte 2) That’s all really hard on you. 

Your dad might not be allowing the conversation to happen,because he doesn’t want to face it himself/is sticking his head in the sand or feels disloyal.

You’re undoubtedly right about her childhood issues. People also used to have different attitudes about preparing for old age and we are very influenced by our family of origin,so if her parents didn’t prepare or died young,she has no model. 

People are also afraid to plan because they’re afraid they’ll be told they don’t have enough and it’s too late…so they just keep spending to get that dopamine hit 

It’s the immediate reward-vs- long term gain 😕
[l480lgw] (score 1, diepte 0) On the dental issue I am surprised their dentist didn't claim on the medical side. In the case of infections/abcesses etc, it may considered a medical issue.
[l4brsy2] (score 1, diepte 0) I have the same situation right now with my mom , who is also early 60 . Although they have a decent amount of assets and her work disability pension is quite good , she spends like it grows on trees and has no limit . It got to the point where my dad had to take away her debit card and only leave a credit card with a small limit and every now and then we give her a bit of cash . She also suffers from psychosis, bipolar and depression . Anything we say to her she cries the blues and thinks we are out against her . What makes it worse is that my dad just had a stroke and is going through rehab. It’s a struggle , but we try to deal with it the best we can .

=== THREAD q9cys7 ===
SUBREDDIT: r/army
DATUM: 2021-10-16  SCORE: 355  REACTIES: 95
TITEL: Your feet deserve good socks.
POST (source_id=post):
You spend $160 on good boots, but you still buy the basic training green socks. You buy $95 running shoes along with $0.50/pair athletic socks.

Your feet will perform some of the toughest labor of any body part for nearly your entire life. Treasure them and treat them well.

Spend some money. Figure out which socks will keep your feet dry and help prevent blisters. Maybe you need the $26/pair socks or the $3/pair socks.

Today, get in your sock drawer and throw away all the worn-out socks which aren't doing your feet any favors. Or cut them up into shop rags.

Do the right thing for your feet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hgv6o5n] (score 269, diepte 0) Darn Tough socks all day. I spent a significant amount of time at ranger school (real rangers recycle) and I didn’t have any issues with my feet the entire time because of Darn Tough socks
[hgv9fra] (score 99, diepte 1) I’ll second Darn Toughs!  A fellow squad leader told me about them in 07, and I haven’t worn another brand on my feet since!

FT Drum actually issues them now at CIF, due to the high Op-Tempo, and probably because of MG Mennes.
[hgv7pcw] (score 50, diepte 0) See also: quality underwear and quality tshirts.
[hgvdaws] (score 43, diepte 2) IMO yes. Fox River makes my feet sweat way too much. And with Darn Tough if you’re in the field you can take them off for 15 minutes and they’re already dry by the time you go to put them back on. So clutch
[hgvbwzx] (score 40, diepte 0) Darn toughs for boots. Feetures for PT/gym.
[hgvt1vh] (score 35, diepte 0) Fort Drum issued me like $200 worth of Darn Tough socks 😏. Looking for better athletic socks tho.
[hgvckmt] (score 33, diepte 1) Specifically [these Charcoal Hunter Darn Tough socks on amazon](https://www.amazon.com/Darn-Tough-Vermont-Cushion-X-Large/dp/B08BF489HP/?th=1)

Not an affiliate link, just something I made the decision a few years ago to buy a pair a paycheck until I had a set for every day. 

The return policy on these are awesome.
[hgvghdd] (score 31, diepte 2) Wow, just checked my CIF issued socks that were issued to me a little under two years ago. I can confirm they’re Darn Toughs. Thanks Ft Drum
[hgvdffg] (score 29, diepte 2) Dang that almost makes being at Drum worth it!… almost
[hgv81pj] (score 27, diepte 0) Can they still not have logos on them? Ive been wearing Nike Dri-Fit socks for years. I have a few pairs that are 5-6 years old, still stretchy and in great shape. 

I have gross sweaty feet and they are the only socks that dont turn my feet into soup.

The black crew length do have a swoosh but you could dye them maybe, (or just sharpie it) they are totally worth it.
[hgvm0an] (score 27, diepte 1) DA PAM 670-1 doesn't explicitly say that you CAN'T have logos in the ACUs, only IPFUs. As long as nobody sees them it doesn't matter; I ain't trading my black Nike socks for nothin.
[hgvqfx5] (score 26, diepte 0) Bro, it's not like we WANT to spend $160 on the boots...
[hgvabev] (score 25, diepte 1) I gained too much weight suddenly to be dropping on quality underwear.
[hgvwd6k] (score 22, diepte 1) There's no regulation that says boot socks can't have logos. Boot socks aren't visible.
[hgwofnz] (score 20, diepte 2) > probably because of MG Mennes

He seems to have really done a 180 since he was the 4/82 commander.
[hgwv0jm] (score 20, diepte 3) I can’t speak about him prior to Drum. But he definitely was a man of the people at Drum.

I was OIC for the overall security mission for Mountain Fest one year and he snuck up behind me, and instead of giving the typical GO to junior officer spiel he asked me how my guys were doing. Told me to make sure every single one of them got recognized for their work during Mountain Fest. Told his aide to ensure my guys got extra water and BBQ from one of the tents. He then proceeded to burn Drum and Watertown down the rest of the night.

I’ve read and heard about the horror stories that others have had with him, but he seemed to always care about the goof troops during my time at Drum.
[hgvdvk1] (score 20, diepte 1) Balega is also solid.
[hgvsk42] (score 19, diepte 1) Look at ol’ sockless Joe over here with his smelly-ass feet and boots
[hgvs8i1] (score 19, diepte 0) Good gear makes all the difference in the world. Darn toughs and smartwools got me through ranger school with zero blisters, and exofficio underwear with no chafing. ExpertVoice has 20-40% off smartwool at times through the year and darn tough has a mil discount. 
Also on expertvoice are the merrel mqc boots. $80 bucks and they are my favorite boots for rucking and garrison. 
The under armor tactical tech shirts are a game changer if you’re in hot humid areas. 

Everyone wears the same uniform but you can accessorize with quality shit that makes a difference.
[hgvbw8s] (score 15, diepte 1) None visible
[hgvjzt2] (score 12, diepte 1) I wear them every day. They aren’t cheap, but a lifetime warranty abs the quality is unbeatable
[hgvvrug] (score 12, diepte 0) I spent about $150 on 6 or 7 pairs of Darn Toughs for SFAS and they were invaluable. Totally worth it. Swallow your pride and buy some good socks.
[hgvbvc3] (score 11, diepte 1) Are they better than fox river
[hgw0b9g] (score 11, diepte 2) Yup, Darn Tough for boots and Balegas for PT shoes.
[hgvu42u] (score 10, diepte 2) Ex Officio
[hgx0cjg] (score 10, diepte 3) Around $20 a pair. 

Black socks are authorized in all uniforms.

I know that sounds like a lot, but understand they are 100% wool, have a 100% guarantee for anything but a lost item, and are recommended by everyone who’s ever owned a pair. 

I have had my 5 pairs of “daily drivers” for over 7 years. Replaced 1 pair for free that got damaged. 

They are “forever” socks.
[hgvn599] (score 9, diepte 3) Agree. I wear darn tough year round
[hgwcu6s] (score 9, diepte 2) Soffe 

While you are at it, order some silky panties from them too.  Most comfortable running shorts ever, and awesome for the water too.
[hgvwi6w] (score 9, diepte 1) That's gross man.
[hgvz4zf] (score 9, diepte 1) Must be nice to have feet that match the generic lasts.  By definition, many people don't have those feet.  But, you know, congrats.
[hgx72fu] (score 8, diepte 2) I have a few costco/Kirkland merino wools that are alright.  

When it's my money though, ya darn tough all the way.  GovX has good deals on them but honestly if you order direct from DT the mil discount is fantastic. 

Save some money and have happy feet, boys
[hgvfix2] (score 8, diepte 3) Damn I wasted money on fox river
[hgw0spa] (score 8, diepte 2) I almost forgot about the lifetime warranty because I’ve never had to use it on any of the socks I have
[hgxttfq] (score 8, diepte 1) I was issued some Darn Tough socks before I deployed from Bragg in 2010. Around 2014, they were getting thin spots in the heels. I emailed their customer service and asked if their warranty would cover them. I quickly got an email back that just said “send them in.” They replaced my 4-year-old socks free of charge and earned a loyal customer.
[hgw6d7a] (score 8, diepte 1) Under armor all day
[hgwpqrz] (score 7, diepte 1) They should just give us a damn boot allowance. The boots are contracted by size, so you get different fits and they are heavy!
[hgvrfll] (score 6, diepte 1) Any recommendations on the underwear?
[hgwkybh] (score 6, diepte 0) What is the best pair to buy? I dont want to spend a fortune on socks.
[hgwn9bm] (score 5, diepte 4) Darn tough is ~$25 a pair so not cheap but worth it. Fox river aren’t awful though
[hgvritg] (score 5, diepte 2) Seconding the Balega endorsement
[hgvxdw6] (score 5, diepte 3) Third. If I'd known about Balega socks when I was in, that's all I'd have ever worn.
[hgz7gwz] (score 5, diepte 3) Their Enduro Physical Training socks are specifically made to be uniform compliant. If you want to scope out the quality or thickness before you buy, I'd suggest finding a local running store in your area as they are very likely to carry Balega socks. They probably won't have those specific socks, but will have others from their Enduro line so you can get a feel for what you're getting with them.
[hgxjobz] (score 5, diepte 1) Were you in the army from 1990-2000 perchance?
[hgwmets] (score 5, diepte 0) This. I’ve always thought the sock was just as important than the boot and never skimmed on socks and didn’t regret. Darn Tough, Merrill, REI
[hgv5etu] (score 4, diepte 0) Best socks in regulation with 670-1
[hgwdsjr] (score 4, diepte 1) Which darn tough ones for warm weather use? I.e I am stationed at benning
[hgwzzv7] (score 4, diepte 1) Darn tuffs are great. I also like fox river socks for slightly cheaper. The one thing is if you lose one darn tuff to the underwear gnomes, they won’t sell you an individual sock. One sock pair out of every one of my week rotations is green/brown. Sarmajor hasn’t caught me yet, and he can kiss my ass when he does. 2nd eyelet blousing gang.
[hgwpdo9] (score 4, diepte 4) Ice breaker merino underwear. Use a pro deal like expertvoice or hit a sale. Same.price after sale as Duluth trading/ex offocio
Or you can get some smart wool undies through pro deals / expertvoice or sales
[hgxlutk] (score 3, diepte 4) Not a waste. They are still damn good socks. I love mine.
[hgxtc8b] (score 3, diepte 2) I bought a pair of fox rivers each month for a year and those twelve pairs have lasted me for the last 9-10 years. Out of those, there are two pairs that have never made it into my wear cycle and one that just last week started showing signs of a hole by my big toe. 

It seems like this sub prefers darn tuff, and one day I might make the switch, but based on the investment I made a decade ago, I haven't had the need.
[hgxg61b] (score 3, diepte 2) These ones are awesome because they’re hot weather specific and they don’t go up super high and keep your legs cooler overall

https://darntough.com/collections/tactical-socks/products/unisex-merino-wool-t4018-tactical-micro-crew-lightweight-tactical-socks
[hgvt8ym] (score 3, diepte 1) Any rec on a good tshirt, especially for hot and humid days?
[hgxblwg] (score 3, diepte 2) Never seen so many types of socks. Any recs for specific balegas?
[hgvteyw] (score 3, diepte 0) I found if I spend a good chunk of time getting the perfect fitting “basic training” style boot they’re just as comfortable and sturdy as my Nike’s, Rocky’s, and Garmont’s for the most part. Also I can buy three pairs at a time for the price of Gucci boots.
[hgwz9ld] (score 3, diepte 3) ?? I'm just saying you're one of the few who can get away with it lol there's no hostility just that basic anatomy says you got lucky so, like i said, congrats
[hgwu2q4] (score 3, diepte 1) Darn Tough 4021 black
[hgxis8f] (score 3, diepte 0) I only wear darn tough with my boots.  No ragrets.
[hgxo7y2] (score 3, diepte 0) Got a pair of fox river for free a few months ago and I just replaced all my old green socks with fox river brand blacks. So god dam comfy.
[hgybrcx] (score 3, diepte 0) Bit of a personal 'protip' - if you have some really good socks that are out of regs, bring them in regs by cutting the 'neck' of a basic issue sock off and putting them in the spot that is visible over the boots. If you have leadership being anal about socks (had this happen a few times) they'll have you show your socks and voila, you have basic issue green socks showing, but inside your boots are actually your favorite pair of My Little Pony socks that your daughter gave you.
[hgyvcrj] (score 2, diepte 3) The costco/kirkland brand are rebranded Wigwams, AFAIK. They're good for the value, but haven't held up quite as well over the years as my Smartwool pairs.
[hgxb8og] (score 2, diepte 2) Recommend cushioned or full?
[hgzex50] (score 2, diepte 3) I bought the cushioned type.
[hgzpdu0] (score 2, diepte 2) A lot depends on personal preference but here’s my take. I think the lightweight with cushion crew length socks are the most versatile. I don’t like super long socks when I wear boot socks so these ones are perfect for me because they go just above the boot. They have cushion so they’re comfy and are supportive for rucking/being on your feet all day but aren’t too thick where they make my feet sweat

https://darntough.com/collections/tactical-socks/products/unisex-merino-wool-t3001-tactical-micro-crew-lightweight-tactical-socks?variant=37874248679610
[hgzpjf9] (score 2, diepte 3) Awesone, thanks
[hgvut76] (score 2, diepte 3) Ah rats. I’m hoping for something non-synthetic
[hgxzpcc] (score 2, diepte 3) I wasn't happy with the overall quality of Ex Officio and recently switched to [32 Degrees](https://www.32degrees.com/products/mens-4-pack-cool-boxer-brief?collection=mens-underwear&variant=32018482528345). They're much more affordable and super comfortable.
[hgwtm7s] (score 2, diepte 2) I really like the Pappi Brazilian trunks. Holds my junk in place. Comfortable. Breathes. Reasonably priced.
[hgy9xeq] (score 2, diepte 2) Calvin Klein Egyptian modal briefs for me. Never had anything better.
[hgvu4ox] (score 2, diepte 2) Duke Dri Fit is my go to.
[hgwdzlv] (score 2, diepte 3) Appreciate the underwear rec especially, thanks!
[hgvb8b0] (score 2, diepte 0) Nike boot socks
[hh21gco] (score 2, diepte 1) Feetures, Balega and Darn Tough, believe it or not. I have some nice ankle socks from them, but maybe buy a size up.
[hgwig5r] (score 2, diepte 2) Sorry for expressing my own anecdote that literally wasn’t aimed at anybody. Who hurt you homie?
[hgx3qho] (score 2, diepte 4) Oh ok! Thought your comment was hostile, it’s hard to tell on Reddit lol. Much love! Yeah my BCT boots were horrible and I actually have permanent damage in my big toes on how bad they were.
[hgwdpbh] (score 2, diepte 0) Nike Compression socks and moleskin if you’re concerned about blisters.
[hgwz429] (score 2, diepte 2) How much are they usually and are they authorized for AIT students?
[hgxb6xj] (score 2, diepte 0) Without a doubt the best socks I've ever had.  

https://www.farmtofeet.com/collections/tactical/products/9793_fayetteville_lightweight_technical_crew
[hgzeupg] (score 1, diepte 4) I worked with him in AFG this past year whenever he was DCOS-OPS under GEN Miller. Definitely a personable guy. Makes it a point to do "Troop Touches" every chance he can. He also did a lot on social media while he was there and still the CG of 10 MTN.
[hgz9cz5] (score 1, diepte 1) Which ones would you recommend since there seems to be a lot of them
[hgx03ql] (score 1, diepte 5) I wanted to try the boxer briefs but they were like $50
(14 reacties met lagere score weggelaten)

=== THREAD kl7tcq ===
SUBREDDIT: r/army
DATUM: 2020-12-27  SCORE: 313  REACTIES: 81
TITEL: Treat yourself, your feet are worth it.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gh7norb] (score 142, diepte 0) Brooks Ghost. Goodbye ankle/shin/knee pain.

Went from a 14:30 to 12:40 2MR in 4 months with them. Best damn investment in fitness equipment ever. I still remember how fucking awesome it felt to come in first at the EFMB out of 200 Soldiers - with my NCOs cheering, CO awestruck and 1SG telling me to get off my knees as I tried to stop my dryheaving in ecstatic joy. Didn't get the badge that year, but got an AAM for a perfect 300 APFT score.
[gh7bb6g] (score 98, diepte 0) Weird flex. 

Unless those shoes are going to shave off 6 inches on my gut and get me to do 1 leg tuck I’m not interested
[gh7bu54] (score 68, diepte 1 OP) They'll give you proper support so you arent running a painful 19 minute 2 mile in your 30s.
[gh86zdu] (score 33, diepte 1) Do they work for flat feet? I have been using Brooks Adrenaline but I’m due for a new pair soon
[gh7cblj] (score 28, diepte 0) Glycerin and Hoka One One fan myself
[gh7c0td] (score 25, diepte 2) Real talk, I do need them good inserts. My shoes wear like a dodge stratus tires with a bad alignment.
[gh7bwvf] (score 25, diepte 0) Zoomx vaporfly 4%/next%, best running shoes out there
[gh7e7a6] (score 24, diepte 1) **Price: $250**
[gh7bnlk] (score 23, diepte 0) I didn't buy good enough shoes my first 5 years and boy do I regret it. Ended up with some joint issues, do not underestimate a good pair of running shoes.
[gh87v1o] (score 19, diepte 2) I believe they're in Brooks "Motion Control" category of shoes targetting flat feet (don't quote me on that though!). 

I have a low arch and seek cushioning more than anything. The DNA sole really does make a difference in my honest opinion. The ghost is slightly heavier than their stability or comfort shoes for high arch runners - but for sake of distance and the repeated stress of training on road/pavement: they have effectively stopped my musculoskeletal pain. If I get a new pair its going to be the Ghost 12/13 with no arguement.
[gh7iv4j] (score 18, diepte 1) Yeah I'm a hoka convert.  Wearing the Rincon now.
[gh96dcv] (score 18, diepte 2) Go to an actual no-shit running store, the staff there should be nerdy enough on that stuff to be able to match you up to what works best for you specifically. 

Are you gonna drop a bit more in cash? Yeah. Is it worth it if you're someone who runs super often? *Fuck* yes. 

Source: 100% anecdotal but I do triathlons and marathons for fun so 🤷‍♀️
[gh9e1km] (score 16, diepte 0) My grandpa told me that you spend 16 hours on your feet and 8 hours in bed; spend money on shoes and mattresses. He also said that pussy passed up is pussy not got. My grandpa was a weird dude.
[gh7h3ta] (score 12, diepte 4) Yes they wear quickly but if you take care of them they will last longer. I have about 400 miles on my 4% and they still feel great.
[gh7f793] (score 12, diepte 1) Get some zoom fly 3s 100 dollars cheaper and meant for more daily type running vaporflys are a race day shoe. 

I could definitely feel an improvement using Zoom Flys
[gh8zcml] (score 11, diepte 1) Oh you sweet summer child
[gh7rprr] (score 9, diepte 1) I only own 7 pairs of Rincon, 1 pair of Carbon X and 1 pair of EVO Speedgoats...

I love HOKA!
[gh7ln4s] (score 9, diepte 0) Ordered a solid black pair of Brooks for AIT just yesterday! I managed to take 4 minutes off my 1 mile in BCT with those cheap shoes. Ready to feel good while doing it now haha.
[gh7mkft] (score 8, diepte 0) For all those wondering you don’t have to drop $250 on shoes. Go on the brooks website and get a nice pair for around $100 will do you well.

Oh yeah, also  insouls (I think that’s how you spell it) will do your wonders and they’re only around $15
[gh941t8] (score 8, diepte 3) The adrenaline’s are the stability shoe. They have the guide rails or whatever they are called in them. Ghosts are neutral.

I just got my second pair of adrenaline’s. My gts20’s had 550 miles on them.
[gh7g0wd] (score 7, diepte 2) Definitely not cheap but if you’re a runner, it’s worth it
[gh7gj94] (score 7, diepte 2) The zoom pegasus turbo 2 are pretty damn good for training too. The fly 3s have the carbon plate but not the zoomx foam. That zoomx foam is a game changer.

But the 4%/next% literally feel like i’m running on a cloud
[gh8urc7] (score 7, diepte 2) The Adrenaline and Ghost are the same chassis, Ghost has more stability
[gh96o2m] (score 7, diepte 2) What /u/SAPERPXX said. I went to a no-shit running shoe store one afternoon on leave and had an old-timer marathon runner working there assist with finding a shoe that worked best for me, that's how I found the Ghost.
[gh7d3zd] (score 6, diepte 1) actual facts
[gh8pk7e] (score 6, diepte 1) Honest question: how do you find out those shoes were so good for you?  I bought  a pair of brooks right before I ETS'd based on the recommendation from a salesman at Fit2Run because I never had shoes I liked. They were okay at best. I've tried Nike free runs, vibrant, brooks, ASICS.  My feet always go numb in them, some hurt my feet. I don't get what im doing wrong when shoe shopping, they always feel fine in the store then when I run I hate them.
[gh7o137] (score 6, diepte 0) Brooks <3
[gh7pgnx] (score 6, diepte 0) Not only buy good shoes (and not just every two years ya cheap f***), but go to a proper running shop and get them to evaluate your running form. So many soldiers out there stomping their knees and ankles into oblivion thinking they’re running correctly.
[gh964do] (score 5, diepte 5) >Experts recommend you replace your running shoes every 500 to 750 kilometers. That's roughly every 300 to 500 miles, which equates to approximately four to six months for someone who runs 20 miles per week.

General rule for Army peeps is to replace every PT test.
[gh9nyx6] (score 5, diepte 4) Also arguably the gains aren’t worth the additional money. Get a pair of these or hokas and still benefit
[gh7lk0e] (score 5, diepte 1) Hands down the best running shoes out there.  I thought they were too hyped, but my run time improved a lot with them.  They feel like you are being pushed forward.  I save them for challenging AGRs and the run portion of the acft only.  They will last a long time then.
[gh9o11u] (score 4, diepte 2) Didn’t love the Rincon (thought they were good though) really enjoying the Clifton 7.
[gh8awk4] (score 4, diepte 1) Insoles*

I have a set in each pair of my boots and running shoes. Caring care of feet/ankles/knees is not something I skimp on.
[gh8n09m] (score 4, diepte 1 OP) Brooks adrenaline GTS (Pictured), I bought them specifically because I'm flat footed
[gh8msv9] (score 4, diepte 1 OP) Dont just go to footlocker and get what looks flashy. At the very least figure out what type of foot you have (flat, high arches, etc) then get a shoe that supports that.
[gha4mi7] (score 4, diepte 1 OP) Agreed on the feet 150% not so much the pussy
[gh8ct2h] (score 3, diepte 2) Lol thanks, I was really struggling to spell insoles
[gh97ipi] (score 3, diepte 3) What differentiates a no shit running store from a shitty running store? Cause I don't think I know the difference. I  thought fit2run was legit when I first went in, think they pulled a fast one of me and just got me to spend money
[ghayz0x] (score 3, diepte 2) Unless you got freak cardio genetics, you really get diminishing returns on improving your run time the more you train it. Well, for thiccboi roya14 at age 20 to quickly overcome knee/ankle pain and continually improve running time training 2-3 times a week across 4 months: that's decent. I am not your college division runner 2LT straight out of ROTC. I was a couch-potato, DnD playing nerd. Shit man, if I can do it so can you. All I had was a desire and determination to succeed. Ghost was just a tool in my kit.
[ghb49pr] (score 3, diepte 4) Oh. Yes - my training frequency didn't change as much as I could run full-tilt again because pain wasn't holding my muscles from going 100%. I've kept my cardio at maintenance doing 2 runs a week. When I want to improve, I'll throw in some hill sprints as a third training day per week. Hill sprints gave me quite noticeable cardio gains compared to anything other training method.
[gh99nqm] (score 3, diepte 1) That’s some damn good Improvement
[gh874hf] (score 3, diepte 0) Can anyone recommend a shoe for us  flat feet folks?
[gha2cw2] (score 2, diepte 1) These are the definition of treating yourself
[gh7s4xl] (score 2, diepte 1) Got some Gaviota’s and look to get some arahi’s for my flat feet. They have been great 👍🏽
[gh8uv10] (score 2, diepte 1) I’ve been wearing Altras for a minute now
[gh8f8yk] (score 2, diepte 1) What type of insoles for running shoes though?
[gh8xp6s] (score 2, diepte 1) Did you start training for your run more once you got the new shoes? If the shoes were a miracle cure it sounds like they wouldn’t take 4 months to improve your time.
[ghaz7q1] (score 2, diepte 3) I understand that. I was just wondering if simply training more was a big contributing factor.
[gh9i6nt] (score 2, diepte 2) Hill sprints and running to the puke zone weekly. Paid off, lol.
[gharg89] (score 2, diepte 1) Are these super light weight? I've been running on Nike free run for 12 years or so. I'm starting to get a little older and more sore from running so it might be time to switch it up
[gh8n4qi] (score 2, diepte 1 OP) Whatever cult Brooks is running, I'm a fucking acolyte. My feet will never be without them.
[gh7tws3] (score 2, diepte 0) Mizuno Waves have always done well for me.
[ghbia23] (score 2, diepte 1) Yep, I have worn the Mizuno Waveinspire for the last 8 years, won't wear anything else.  Run about 1,000 miles a year and have run everything from 10ks to halfs to full marathons in them, also did a biathlon.
[gh8my1f] (score 2, diepte 1 OP) They're great for overpronators with flat feet, yes they have a good cushion in them. They've got a built in "guide rail" so to speak which gives that arch and posterial tendon support
[gh8n2wh] (score 2, diepte 2) Alrighty, thank you guy!
[gh8mnqg] (score 2, diepte 1 OP) I'm also trying to do this. 

My advice is go to a real proper running store and talk to the associates. They most likely have a machine that will analyze your feet and tell you exactly what you need. Brooks Adrenaline is my shoe because I overpronate and they're built specifically for people with flat feet who do so. 

Also, CRITICAL: Do NOT do too much, too fast, too soon, or you're gonna blow your shit out and get overuse injuries.
[gh9321t] (score 2, diepte 2) I'll echo this both the shoe advice and training. 

Shoes are individual in a lot of ways. You may get similar shoe from multiple companies and find only one works well from one company. I went through a shoe crisis years ago when Mizuno stopped making the Wave Alchemy. I went through 15-20 pairs of shoes before I stumbled into Altra which I have been wearing since Lone Peak 2 as well as some of their road shoes.

Training, again, pretty individual. The easiest is following one of the many marathon plans out there but adjust the plan down to make it easier if you've never ran a marathon distance before or for-go a marathon altogether and train to complete a half first. Reason being is you most likely won't have the endurance or physical capacity to outright train and complete a marathon without a lot of aches, pains and maybe an injury.
[gh8yroe] (score 2, diepte 0) My meniscus is ripped to shreds, will these help?
[gh9ma0t] (score 1, diepte 3) Runner here. 

Not worth it as the wear quick.
[ghbc2ck] (score 1, diepte 3) Yeah the Clifton is just a bona fide winner in my experience.
[ghbc87k] (score 1, diepte 4) Ya true. I did the rincon on a lark but quickly went back to the Clifton. I think I’ve owned 15 pairs.
[gh8hvn8] (score 1, diepte 2) Well depends. I know some dudes who get the thickest and softest ones for running, but some who get the thinnest one. It’s honestly personal preference, but somewhere in the middle of those two is ideal. You can always go to a running store and ask an employee and they will point you to a good pair of shoes and insoles in your budget
[ghbhd78] (score 1, diepte 2) Look into Altras.
[ghatlce] (score 1, diepte 2) Unfortunately they are not lightweight (speaking anecdotally). The added cushioning adds a bit of noticeable weight compared to my sprinting shoes. But it's nothing terrible. I think it's comfort outweighs that drawback x10.
[gh80733] (score 1, diepte 0) PSA, I’d use those bottom brooks only for road/trail running. I was running some sprint drag carry type stuff and blew the sides out of both shoes on a cut back after only like a month of owning them. 

Felt fast as fucc but was bummed about the shoes.
[gh87maq] (score 1, diepte 0) Are these their more cushioned shoes? I've been wearing Brooks Ravennas for a couple years and have been disappointed with their last two iterations of that model. I may switch to these or the Glycerins.
[gh8p1w8] (score 1, diepte 2) Thanks. I'll look further into these at my next purchase.
[gh8k3ds] (score 1, diepte 0) Quick question, I do orienteering and have been using FILA branded running/hiking shoes. As one who is one their feet I’m really concerned that I may not be taking proper care of them. Any possible recommendations for a good pair of running shoes?
[gh98ocv] (score 1, diepte 1) A good running store will watch you run and make recommendations based off that. I'm not talking about a big box store, but a local specialty shop is what you want.
[gh8l56j] (score 1, diepte 0) Trying to get into running marathons. Any tips on shoes?
[gh8y2ws] (score 1, diepte 0) I've never heard of the Brooks brand until I went to basic. Now I only buy running shoes from them 5 years later. Great quality stuff for usually $100 only.
[gh9atf5] (score 1, diepte 0) About the only thing I spend money on
[gha0lxs] (score 1, diepte 0) Is my pair from basic not good anymore?
[gha4elr] (score 1, diepte 1 OP) Lol get the fuck out of that garbage bro
[gha5joq] (score 1, diepte 0) This guy muricas!
[ghaa7id] (score 1, diepte 0) I’ve heard good things about Brooks but more of an Altra man myself. Good shoes are good for your feet!
[ghajmoi] (score 1, diepte 0) I have a pair of ASICS Nimbus Lite 2's inbound hot from Road Runner Sports.  

Same level of padding as a Hoka, less expensive and 80% recycled upper with cellulose foam midsole made from sugar cane byproduct.  

Lots of technology, lots of material saving, and better on the knees, joints, and my bad back lol.
[ghbbt10] (score 1, diepte 0) Chuck Taylor All-Star, low tops, all black, no insole. You deserve it.
[ghjhafl] (score 1, diepte 0) Not a Brooks fan, but taking care of your feet was the single best piece of advice I was given when I was active. Buy good boots and running shoes.
[gh9b7l2] (score -3, diepte 2) I actually ran a lot before the army and didn’t get fat until I joined the army. Shoes don’t help flat feet as much as the insoles. You need to find out if you’re a neutral or support runner then get soles to help the flat feet.
(1 reacties met lagere score weggelaten)

