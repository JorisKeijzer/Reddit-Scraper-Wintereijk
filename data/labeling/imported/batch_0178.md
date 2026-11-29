# Label-batch batch_0178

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
Schrijf het resultaat naar `batch_0178.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1idesyt, ha4uep, pjkdfm).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1idesyt ===
SUBREDDIT: r/hiking
DATUM: 2025-01-30  SCORE: 8  REACTIES: 57
TITEL: Foot pain
POST (source_id=post):
Greetings! I (31M) have a long history with walking in the woods, whether its with a backpack, a bike, or a kayak. In the past 9 years or so, most of that has been done in bedrock sandals or more recently their all-terrain slippies (i refuse to call them clogs). Typically if I’m not wearing bedrocks, I’m wearing vans and have a pair of their MTE’s for hikers if its really cold out (and even then I bring the sandals or slippies with me cause my feet get hot easily).
Anyways, I injured the outside of my left foot a few years ago riding bikes and it seemed to heal properly. Well a couple days ago, I had what I believe was a flare up of tendonitis, to the point of painful limping while on a walk with the dogs. I’ve been icing and elevating, but I’m nervous this will not be the last time it happens… I ordered a pair of altra lone peaks today in hopes of these having more support than the vans MTE’s I have. 
How do you guys combat this type of thing? Is it plantar fasciitis? Are the Altras a good route to take? I don’t want to be done with zero drop and minimal footwear at such a young age. Thanks for any info!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m9ylsog] (score 62, diepte 0) The only way to get a real answer to this problem is to see a Podiatrist. Everyone’s feet are unique and what fixes my issue most likely won’t fix yours.
[m9zbfls] (score 9, diepte 0) Lone peaks are great but if you want max comfort try the Olympus. I swear by them now and I use them for work as well as hiking. I can be on my feet all day now with no pain.
[m9z1629] (score 8, diepte 0) When hiking in the mountains,  you need a pair of boots one size larger than your normal shoe size. When walking downhill, your feet slide forward and take a lot of pressure from the front of the boot. One size larger, prevents this...
[ma18auk] (score 4, diepte 1) Yes OP should do this, and you’re right that everyone’s feet are unique.

But for what’s its worth, podiatrists were unable to fix my plantar fasciitis. I tried a lot of things they had me do but the only thing that eventually worked was trying a lot of shoes until I found a pair that didn’t cause pain.
[ma0d56p] (score 4, diepte 2) Why are you not wearing something with more support for these types of climbing hikes?  I honestly do not understand people hiking in sandals and vans, especially on this type of rocky terrain.  Not trying to come at you, but yeah no wonder you have foot pain.
[m9zceug] (score 4, diepte 0) So first of all, welcome to aging 😂 I’m closing in on 50 and nowadays there is always some part of me that is aching, just have to live with it. That said, I rarely have any problems with my feet, and I still use minimal footwear even for rough terrain. Sometimes I even go completely barefoot for hikes that last 3-4 days. 

I do like Altra Lone Peaks for when I feel like my feet need a bit of a break. They are cushioned enough to give some rest to my feet but not so stiff that they prevent my feet from moving naturally, which I believe is really important. 

If you like minimal footwear I do believe that taking care of your feet is extremely important. Especially if your daily life involves urban settings with flat hard surfaces in shoes that maybe aren’t optimal for foot health. Strengthening exercises and stretching is your friend. Develop a regular foot routine that also incorporates calf strength. 

Your injury is of course an unknown factor for anyone giving you general advice, so that’s something you maybe need to see a specialist about.
[m9yn04j] (score 3, diepte 0) Your left foot looks very much like you have a bunion, that base joint of your big toe is really pushing out.  See a podiatrist.  If thats what it is, its not going to get better on its own.  I had the minimally invasive corrective surgery over a year ago and I wish i hadn't waited.

Good luck!
[m9zxcw0] (score 3, diepte 4) >changed out her shoes to a wider model that does not irritate it constantly and she's not bothered by it now, so our experience would say otherwise

It doesn't go away, you just wear wider shoes 🤣.  I did that for a while before it shifted enough that I couldn't get by with wider shoes anymore.  Hopefully hers progresses very slowly, and "bad bunion" is relative. Mine was more shifted than OP's pic by the time i had to do something more than get new shoes.  

Look up "minimally invasive bunionectomy" and learn about the surgery.  I was done in less than an hour, recovery was pretty quick, but it wasn't covered by insurance.  Cost was $7500 2 years ago. 

Even if your gf isn't now bothered by it it's likely going to be a problem with age.  I got the surgery at age 50.
[ma02bzm] (score 3, diepte 1 OP) Right on! These will probably be the most supportive shoes I’ve worn in a long time
[m9zy5t5] (score 3, diepte 0) Get checked by a doctor ASAP! Once you have a diagnosis, ask for a referral to a physical therapist to help rehab your foot. I have found physical therapists to be very very helpful.

Also, consider buying shoes/boots with a wide toe box. Altra are fine and Topo Athletic are even better, plus offer zero-drop options that are better for some feet.
[ma0auvq] (score 3, diepte 0) Yikes long way down
[ma1xnkg] (score 2, diepte 6) >You must be stoked that that pain is in your rearview mirror.

Oh absofreakinglutely!!
[ma02ver] (score 2, diepte 1 OP) Oh man, and the first picture is from 2017. I cant imagine how much worse it is now. I never really noticed that to be completely honest.
[ma04l91] (score 2, diepte 2) I never noticed before I went through it but now that's the first thing I see.  In any case, see a podiatrist to talk about your foot issues in addition to wider toe box shoes.  Good luck and I've talked about the surgery I had in some comments here but if you have questions please feel free to ask!
[m9yy45y] (score 2, diepte 0) Those sandals have very little padding/cushioning. I wear them nearly everyday and have to take breaks when my feet act up. I know you say you don't wear them often, but mine specifically make the problem worse.

Might be worth a try.
[ma0r43h] (score 2, diepte 4) Hiking rocky terrain in open toed sandals seems nuts regardless.  And sure you can build up those muscles to an extent, but when I switched to decent hiking boots 90% of my foot, knee, and back pain/discomfort disappeared.  If it doesn’t bother you carry on though.
[ma2mi6p] (score 2, diepte 4) Wearing sandals, obviously
[ma06d3b] (score 2, diepte 1) Can confirm. Last Oct I backpacked to the bottom of the Grand Canyon...ended up losing two toenails as a result.
[m9zakix] (score 2, diepte 0) 7/10 toenails
[m9zh2fc] (score 2, diepte 0) Zero drop (barefoot) shoes take time for your feet to adjust. I wear them almost exclusively now. It took a couple months to adjust. Previously I only wore them occasionally and my feet would ache like a mofo.
[ma02iu5] (score 2, diepte 1 OP) yeah they do. I wore the 5fingers shoes for a while before i swapped to bedrocks.
[ma0o78v] (score 2, diepte 1) Same here. I had all kinds of knee and ankle issues related to an ankle instability/supination on one foot before I changed over to zero drop about a year ago. It was seriously holding me back on my desire to go out for longer walks. It was affecting me at work where I am on my feet a lot. There was a definite adjustment as my feet had to get stronger but it really helped with a lot of my mobility issues. I don't trip nearly as often now as I was in regular hiking boots and the ankle, knee and hip in are drastically reduced and close to gone now. I did recently find some insoles on Amazon to add some cushion to my Saguaros since the soles on them are much to thin for those who are transitioning to this style or for working on a hard flat surface, especiall for larger bodies like me who naturally put a lot more pressure on their feet.
[ma03xnh] (score 2, diepte 1 OP) Will do!! Thank you! I’ll look up the topo’s too
[ma0mly8] (score 2, diepte 0) I hike in zero drop shoes myself which I found more stable and more comfortable on hikes. I used to wear sandals but I did find that they were not as stable on my foot, especially when wet so I went with the close toes type and have winter and summer versions. This past fall I did wind up with a heel bruise from a very rocky trail which led to a case of plantar fasciitis, The pain was oretty bad, especially when fist getting out of bed in the morning. I added an insole to my zero drop work shoes to cushion the sore foot which helpied some. But the real help came when I bought some socks for plantar fasciitis. I wear them to bed. Also put a small pillow under the covers at the foot of the bed. You want to make sure your foot does not rest with your foot pointing down. Your ankle should remain flexed in your rest so the tendons do not tighten up in this relaxed pose. Also using a foot massager to break up those knots. The socks were a game changer for me and within a week of wearing them I have seen a massive reduction in my pain.
[ma14451] (score 2, diepte 0) I am surprised of the comments not knowing about hiking in sandals, which are awesome. Seeing a specialist about this is the most important thing you can do for yourself long term. If they recommend physical therapy, DO IT. Don’t skip the homework they give you either. They may suggest an insole which is completely rigid from heel to the ball of your foot. Think of that as sort of a splint or cast like if you sprain/break a bone. It can help with recovery. Couple that with the physical therapy that you should be doing and it can help a lot. 

People can be evangelist when it comes to zero drop shoes or minimal shoes. Sure they’re great for some people, but they’re not for everyone and they can cause a lot of damage to your feet. If your doctor suggests getting a shoe with an elevated heel like 5mm or o 12mm, there’s a reason for it. Just don’t be stubborn and try something new to see if it helps. 

My buddy is very active and has been forever. He turned 50 a couple years ago and suddenly started to get foot issues. Dudes been wearing vans for probably as long as you’ve been alive. Old hardcore kid and skateboarding type of guy to paint a picture. 

He’s been doing a lot better lately. He wanted to get better so he could stay active, so he saw a doctor and is taking the necessary steps to recover without it becoming a regular issue. His shoes may not be the coolest looking anymore but he’s feeling good.
[ma16g2v] (score 2, diepte 1 OP) I was too honestly. Plenty of people do it and the bedrocks seem to be my bread and butter. Hoping that doesnt change, but as long as I can get outside, I shouldn’t complain. As far as physical therapy goes, I’ll definitely do my homework this time. Seperated my shouler around the time I injured my foot and skimped on the last parts of PT and started riding too soon. My hand and arm will randomly get tingly and sore out of nowhere. I don’t need anything like that with my feet… your friend sounds like a badass. I’ve got an appointment coming up, so I’ll address it then. Thank you for your input!
[ma184u4] (score 2, diepte 2) Yeah the home stretches post PT can be so important! We are on our feet a lot a lot, it’s nothing to scoff at. I love my bedrocks but I know when it’s time to switch up to a more protective and rigid sole shoe. They’re narrow and a bit old tech but I’ve been really liking my Salomon xt-6. I have some Hoka bondi and new balance trail runners with a big squishy sole but after some years of trial and error, I’ve learned that my feet prefer a less squishy sole and I feel WAY more stable in my Salomon’s.
[ma18ctl] (score 2, diepte 0) If it is plantar fasciitis, I tried many things and the thing that finally fixed it was PRP injections.
[ma1bmmh] (score 2, diepte 0) There are physical therapy exercises that strengthen the foot muscles. Shoes aren’t going to make much difference if your feet are weak. Part of middle age is realizing you have to put in effort to stay strong not just go with the flow problem free like in your youth.
[ma1duz7] (score 2, diepte 1 OP) I wouldn’t consider my feet to be weak, just starting to feel worn out. I’ve backpacked barefooted before with no pain, and by no means do i pack ultralight. You are right about having to put in more effort as you age though. I’m stretching alot more than I was 5 years ago.
[ma1sz0a] (score 2, diepte 0) Go see a Podiatrist. Reddit will not help everyone’s feet are different
[ma2ukpv] (score 2, diepte 0) have you thought about insoles? I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[ma1ijll] (score 1, diepte 2) If you overused your foot with multiple bouts of PF, it’s likely you developed bone spurs and the only solution is surgery. My PF issues were in my gait and having a weak right hip. My PT solved the issue for me.
[ma1rxrh] (score 1, diepte 3) In my case, I got xrays and didn’t have bone spurs
[m9zdmp2] (score 1, diepte 1) Yeah - that looks like a bunion. Try to wear ultra wide shoes that don’t irritate it and it will hopefully recede and be less painful over time (as bunion surgery is a royal PITA).
[m9zh3zq] (score 1, diepte 2) Bunions don't recede. Yes you can buy time with wide toe box shoes but, especially when the joint has kicked out a lot, they only continue to get worse until it's painful to wear anything and walk.  Bunions are genetic and exacerbated by the shoes you wear, weight etc. 

Getting it corrected before it's extreme would be the smart thing.  I waited way too long on mine. Even so, the minimally invasive surgery didn't have a very long recovery time.  

But first thing OP needs to do is get seen by a doctor who can do an xray and properly diagnose.  I'm happy to answer any questions on the surgery i had, it's fairly new and not as horrible as the old technique, no pins etc. I was back at work a few days after.
[m9ztm8d] (score 1, diepte 3) Well my girlfriend had a bad bunion a few years back and changed out her shoes to a wider model that does not irritate it constantly and she's not bothered by it now, so our experience would say otherwise. Regardless, what is the name / description of this new bunion procedure as the one she was told about a few years back had a brutal 6 month recovery time.
[ma1x75o] (score 1, diepte 5) Well done. Thanks for the info and glad you navigated through the surgery and recovery without months of downtime. You must be stoked that that pain is in your rearview mirror.
[ma01k14] (score 1, diepte 4) > the one she was told about a few years back had a brutal 6 month recovery time.

Oh yeah.  I was told AT LEAST 4 MONTHS OUT OF WORK.  I'm a trucker and get in and out a few times per day, it's a climb up and down.  Can't afford that time unemployed. 

Surgery was under an hour with local anesthesic.

I was back in the truck in a couple of days (because I'm hard headed, nobody forced me!!), my company gave me an easy 2 run loop with only 2 stops dropping of and picking up to minimize getting in and out for the first 2 weeks. I also boarded my dogs for the first 2 weeks to cut down on stuff had to deal with.  Pain management was aleve and Tylenol as I can't do much more as a trucker.  Walking boot for the first... month or 6 weeks? I think.  2 follow up appointments over the next couple of months, in and out.  MUCH MUCH FASTER than that 4-6 months, and mine was very severe by the time i got it done.  I was not only wearing wider shoes, but also the fattest toe spacers I could get. Should have done it years before.
[ma0exdr] (score 1, diepte 3 OP) Thats fair. Thanks for your advice!
[ma03sej] (score 1, diepte 1 OP) Oh I wear them alot. If I’m not its because I’m riding bmx, which is what the vans are for. i’ve backpacked, climbed a couple peaks, and explored plenty with them. I’ve never had this pain before though even after long days/weekends solely wearing them. I figured by now I would have built up the muscles in my feet by now.
[ma13l8p] (score 1, diepte 5 OP) I get that alot, and have had my fair share of sketchy moments in boulder fields. We’ll see how the altras work out for me. I don’t like how hot and sweaty my feet get when i’m wearing shoes. And it may sound hippy dippy, but I feel more connected and mentally better when i’m wearing minimal sandals
[ma03tcn] (score 1, diepte 1 OP) You should see them now
[ma028b5] (score 1, diepte 1 OP) Ah man. I’ve bodied myself plenty of times by now that I feel like I know what you’re talking about by something always hurting 😂 but this pain is a new one, and I will have to start stretching more often and start adding new ones to strengthen my feet. Thanks for your input!
[ma0epoa] (score 1, diepte 1 OP) Oh yeah that was a long day haha
[ma0og4v] (score 1, diepte 1 OP) I have noticed many times before that as soon as my feet get a little wet in the sandals, they’re all over the place which can be a little sketchy. Sorry to hear about your heel! I’ll have to check out the socks even if i’m not dealing with plantar fasciitis. This is very helpful thank you!
[ma0s7nn] (score 1, diepte 0) No answer for your question, but did you do the entirety of Middle Teton in sandals?
[ma0t7cb] (score 1, diepte 1 OP) Yep! 2017, 2018, (over two days) and 2021
[ma16nzq] (score 1, diepte 0) Sandals, mocasines & a pair of high top vans 😂😂😭😭😭
[ma1cqxt] (score 1, diepte 1 OP) Hell yeah lol
[ma1nhud] (score 1, diepte 0) Both my peroneal tendons are torn which results in really severe pain on the outer edges of my feet if I'm not careful. My feet love Sportiva bushido, absolutely hate altras. Last time I wore altras I ended up at urgent care because I thought I had broken my foot somehow.
[ma35wmk] (score 1, diepte 1 OP) I’ll have to check those out, thanks!
[mdbwgi9] (score 1, diepte 1) Removed for breaking Rule #3   
      
Any type of self-promotion is not allowed. Whether it's a blog, website, YouTube channel, fundraiser, or merchandise.
[ma02o8d] (score 0, diepte 1 OP) I normally wear sandals when i’m out hiking, but I’ll remember that when i try the lone peaks
[ma2ht0t] (score 0, diepte 2) Well....there's your problem.
[ma2mbcw] (score 0, diepte 3 OP) Whats my problem?
[ma35s57] (score 0, diepte 5 OP) Oh of course why didn’t i think of that.
[ma0end6] (score -4, diepte 3 OP) I don’t hike in vans, I wear those if I’m riding bmx. With the sandals however, I just worked myself into them to where they’re comfortable. It’s a matter of building the muscle up in your feet

=== THREAD ha4uep ===
SUBREDDIT: r/solotravel
DATUM: 2020-06-16  SCORE: 473  REACTIES: 57
TITEL: Driving SOLO in a snow storm at 18000+ feet above mean sea level
POST (source_id=post):
Hello guys  So I run tours in Leh Ladakh in North India and travel that side a lot. This particular episode took place in April 2019 when I had gone to meet a few new property owners. I was driving my friend's Mahindra Bolero pick-up (a 4x2, not a 4x4) through a mountain pass called Khardung la when it started snowing.

[Initially the snow level was less...](https://preview.redd.it/xmcxvv0y5a551.jpg?width=1000&format=pjpg&auto=webp&s=752e4722d061ecf1cd2c8d15456a5da40233bba2)

Initially, the snow levels were less but later on, the entire road got filled by snow. 

[No one around - snow kept increasing!](https://preview.redd.it/6z2rf8k06a551.jpg?width=1000&format=pjpg&auto=webp&s=bd20cd7a4216cb4a89366a6a090cff1a9402a013)

I was trying to keep a constant pace but slow moving Army trucks made things difficult for me as I did not have 4x4. 

[Army trucks had 4x4 plus snow chains and were moving very slowly](https://preview.redd.it/tdaaiyj36a551.jpg?width=1000&format=pjpg&auto=webp&s=1f15bce4a00a762c3626e96ef5edc19d6dc12ffb)

Finally, I reached the top of the pass which had turned into a traffic jam! This is 18000+ feet above sea level. 

[At the top!](https://preview.redd.it/8iv2pq266a551.jpg?width=1000&format=pjpg&auto=webp&s=08c94631b428ee86f717a1e15ad54d5f428732dc)

I decided to move ahead as it is not advised to be at such an altitude for so long. 

[With the trust worthy Bolero pick-up](https://preview.redd.it/niw293m76a551.jpg?width=1000&format=pjpg&auto=webp&s=bc5ad1bc09e0d8c7d1bc19d7334b9ca0d976b936)

Driving ahead, I was once again the only one on the road. 

https://preview.redd.it/xutd0aj96a551.jpg?width=1000&format=pjpg&auto=webp&s=8d63264cb8e530eb10c1f6ca249dbc0b1c2ebc19

Kept my patience, used the torque of the pick-up and made my way down to lower elevation levels. What a solo drive this was :)  #solotravel

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fv0pc1v] (score 65, diepte 0) Those are beautiful pics! Amazing work on the road and at those heights!!!
[fv0s6o7] (score 27, diepte 1) Theres a road in Northwest Wyoming (USA) that reaches 11k feet (Beartooth scenic highway). It is absolutely stunning. Not quite 18k+ but still pretty amazing that such roads can be built.
[fv1wpt4] (score 19, diepte 0) Umm, wasn’t there some kind of military confrontation between India and China that JUST happened today? I hope you’re staying safe if you’re still there
[fv0yveu] (score 16, diepte 0) Dope pictures. You’re a brave guy, this Cali/Hawai’i girl cringes at the thought of even just being inside during a snow storm. What an experience!
[fv1l26v] (score 11, diepte 1) It's the Himalayas, roads that high are common.
[fv0tom7] (score 11, diepte 0) Awesome pictures! You can feel the atmosphere of them
[fv0z1yk] (score 11, diepte 0) I did the day trip from Leh where you get driven up to Khardung La then mountain bike back down to Leh, it was really stunning.
[fv1nyky] (score 7, diepte 2) Khardung La claims to be the highest but I think it’s disputed with somewhere in the Andes.
[fv17uf3] (score 6, diepte 3) You absolutely should! It's my favorite place I've seen in and around Yellowstone (Besides the Tetons to the south) so far and I've lived here for nearly 5 months.
[fv37ptu] (score 6, diepte 2 OP) True - here in India, workers keep such roads open even in winters as these are the border areas with China. Cant afford to block the movement of Army trucks and troops
[fv37trz] (score 6, diepte 3 OP) Khardung la basically is the highest now in terms of it being open to civilians easily - with a proper road network.. There are other passes in same area which are over 19,000 feet high but not open to everyone.
[fv0pkh6] (score 5, diepte 0) Looks absolutely gorgeous! I’ve heard about Leh Ladakh and it’s definitely a goal of mine to motorbike through 😍
[fv0zo28] (score 5, diepte 0) Keylong Highway is nuts! Drove it a couple of times. Never in a snowstorm though. Ballz of steel, my friend!
[fv16ka1] (score 5, diepte 0) What an adventure!
[fv37v8z] (score 5, diepte 1 OP) Yeah - pure coincidence. Stuff has happened yesterday. Hope peace prevails
[fv17kea] (score 4, diepte 2) Well I know where I'm driving when I head out that way!
[fv37xar] (score 4, diepte 1 OP) he he he - thanks for viewing and leaving a comment. I was just lucky not to be stuck there. Else, in that bare basic pick-up with less supplies, would have been a nightmare for me
[fv0q5e8] (score 3, diepte 0) wow thats awesome!!! Are you hiring..?? LOL
[fv37zyj] (score 3, diepte 1 OP) plus the lack of oxygen!
[fv1qr9y] (score 3, diepte 1) I rode a motorbike to the top (a Royal Enfield, of course) and on the way back down, switched off the engine and just coasted.
[fv1d08t] (score 3, diepte 0) What are those trucks? Leyland Stallions?
[fv38af8] (score 3, diepte 1 OP) I stopped for max 15 mins - had a cup of tea, spoke to my guests (who were being transported in another MUV), and then drove down to the other side. Lack of oxygen hits you hard. But a few years back, I was there with two of my Brit friends for a photo-shoot. We went to Khardung la 3 times back to back and on the 3rd day, we were there for 2 hours - our bodies got used to the height by then
[fv37r1p] (score 2, diepte 1 OP) Thanks for reading and viewing
[fv383c4] (score 2, diepte 1 OP) Give me a shout out when you plan it - will be more than happy to welcome you here
[fv0vbla] (score 2, diepte 0) Really great pictures!
[fv0xj56] (score 2, diepte 0) Awesome pics.
[fv37y52] (score 2, diepte 1 OP) Once in a lifetime memory, eh?
[fv381b1] (score 2, diepte 1 OP) Keylong highway is the Manali - Leh route. This is beyond Leh, the road that leads to Nubra valley and sand dunes
[fv3828a] (score 2, diepte 1 OP) Yep, and very capable too
[fv1fq89] (score 2, diepte 0) Care to drop your tour company name? I have been looking at travelling to Leh
[fv385xw] (score 2, diepte 1 OP) I run it by the name of "letsescape" - plus via my Airbnb properties. You can look us up on FB via "letsescape - ladakh dreams"
[fv1ved1] (score 2, diepte 0) Beautiful pics and thanks for sharing .
[fv386k9] (score 2, diepte 1 OP) Thanks for viewing :)
[fv1yry9] (score 2, diepte 0) Wow awesome photos and story! I’ll add that to my mental bookmarks of things to do in the future. How long were you at 18k feet? How did you feel? I was at 17.5k feet for 30 mins (hiking in Nepal) before feeling super lightheaded.
[fv1ywad] (score 2, diepte 0) Also do you have an Instagram? I’m interested in following your adventures
[fv38evy] (score 2, diepte 1 OP) yes - you can search me by my name "bunnypunia" - thanks a lot :)
[fv1zi4a] (score 2, diepte 0) i need to get over my fear of heights so i can do stuff like this!
[fv21yae] (score 2, diepte 0) Amazing mate, hope you packed your skiis
[fv38gzh] (score 2, diepte 1 OP) Been going there since 2009 - experience came handy. Phew
[fv249df] (score 2, diepte 0) What kind of tours do you run? I'm a guide in Colorado but jonesing to visit the region ASAP.
[fv38mvn] (score 2, diepte 1 OP) More of personlized - i run these via my Airbnb properties / FB page and word of mouth. Have trusted network of local drivers, guest houses and local homestays. I did about 100 tours in 2019 - i do a full time job in Delhi and hence take out time for such tours - either go myself or send guests to my drivers in Ladakh who take over then.   
Most of the guests fly into Leh city and then my drivers take them around Ladakh for a week or so in the MPVs / MUVs. If the guests want an even special tour, I take them around in my own SUV from Delhi to Leh and back
[fv38osl] (score 2, diepte 1 OP) Pls plan to a trip to this place post the Corona lockdown - will be more than happy to welcome you here
[fv3a3lq] (score 2, diepte 2) So normal 2 wheel drive? FWD/RWD?
[fv37p5q] (score 1, diepte 2) also check Big Horn Scenic byway, 58 miles of bliss!
[fv37ngl] (score 1, diepte 1 OP) Thanks :)
[fv38nc7] (score 1, diepte 1 OP) he he he :)
[fv38no7] (score 1, diepte 1 OP) Thanks :)
[fv37zax] (score 1, diepte 2 OP) ha ha ha - enjoying the silence and wind-in-hair experience, eh?
[fv3vehc] (score 1, diepte 2) Very much so, the pass itself was an extraordinary place, like a frontier post, full of army trucks, craggy snow covered peaks with more snow falling even in July, buses full of Tibetans heading for the Kalachakra in Leh. Thankfully there were a couple of tea shops to shelter in while they unpacked the bikes. At the start of the descent it was very bumpy, potholey and cold with some traffic but before long the road improves, it warms up and the traffic melts away leaving just you and the incredible Himalayan vistas, yaks, birds of prey, completely silent except the wind rushing by. I took my pipe and hash along and I am very glad I did because there is no hurry and loads of great places to rest along the way. After a few hours I met a queue of traffic caused by a land slip but as I was on the mtb I was able to just roll off the road and cross the meadow instead which seemed to add to the dreamlike quality of the day.

Even though it was all downhill I was surprisingly worked out from it which felt great because I get a bit sedentary when I travel. Monstrously lazy, in fact.

The day rounded off perfectly of course because Leh is so beautiful and has amazing restaurants, with cocktails. I met my friend for dinner and we watched the sunset and then strolled back through all the little paths to our guesthouses.

It really was a strong contender for best day of my life. I don’t know if you are supposed to try to repeat the best day ever but I fully intend to one day.
[fv38fxr] (score 1, diepte 1 OP) ha ha ha - plan a trip to India post this Corona mess and i will be more than happy to show you around
[fv3cqab] (score 1, diepte 2) Sounds like a great time! I love the work I do, and you seem to have a passion for showing people adventures if you're doing it on the side. Looks like some incredible trips, keep it up man!
[fv3nvri] (score 1, diepte 2) Oh wow. What's your FB or IG page for this? I've been planning to visit Ladakh for a while, so would love to follow you, and keep your contact, just in case!
[fv2twtt] (score 1, diepte 0) Glad that you were safe! I think that the highest pass that I have ridden is a little over 12,000 feet.
[fxgozx0] (score 1, diepte 2) I would like to, what would be cool is to fly to India, pick up a Royal Enfield Interceptor and ride it back to Europe, then ship it home.
[fv2y89n] (score 1, diepte 0) What’s a 4x2?
[fv38qfv] (score 1, diepte 1 OP) Where power goes to 2 wheels of the vehicle and not four. Most SUVs are 4x4 which means power goes to all four wheels - very helpful for traction in snow
[fvah86q] (score 1, diepte 0) In the US you would be fined (rightly) if you drive without chains or snow tires or a 4*4.

The Himalayan Highways in India are slow moving, treacherous and have high fatality rates because the law enforcement is non-existent and these roads are a free for all. It is a shame that these public safety rules won’t get enforced in India because it is a very selfish and corrupt culture.  I would strongly advice against travel to India and I am a Indian myself.

=== THREAD pjkdfm ===
SUBREDDIT: r/diabetes
DATUM: 2021-09-07  SCORE: 18  REACTIES: 57
TITEL: Has anyone found a relief for burning feet due to diabetes
POST (source_id=post):
Hello all,

My mom in her 70s and she suffer from burning feet due to diabetes and neuropathy.

I have tried everything I bought many different lotions for feet, tried with fish oil tablets to at least ease the inflammation, vitamin B12, Curcumin. Now I am spending most of the day helping her putting ice on the feet

Please help, any suggestions or any method that can at least reduce the burning sensation. I would really appreciate it

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hbx6ggu] (score 29, diepte 0) She should talk to her doctor. And the only thing that has ever helped me is strict control of my blood sugars.
[hbxdtio] (score 12, diepte 0) gabapentin
[hbx6vtb] (score 9, diepte 0) BG control. She should speak with her PCP. Gabapentin & Lyrica work extremely well, along with excellent BG control. Otherwise, it's a losing battle against neuropathy.
[hbx6v1e] (score 8, diepte 0) She needs to talk to her doctor as there are medications they can prescribe to help.
[hbxhd9i] (score 7, diepte 4) Is she seeing an endocrinologist? If so, shop around if she has access to others in the area. My endo looks through my dexcom graphs with a fine tooth comb, so there are definitely ones out there that care.

But just for some general advice on improving blood sugars, pay attention to carbs. For example, fruits have plenty of sugars. An average banana has 27grams of carbs. Thats roughly half/ slightly more than half a slice of pizzas worth of carbs. But take a look at plums - a single plum has average only 8grams.

Same thing with bread- try to get whole wheat where each slice has less than 15g. 

Its really just all about the carbs (and mild exercise/ walking if she is able).
[hbxja6y] (score 7, diepte 2) Every diabetic person will have their own requirements for control due to factors of insulin sensitivity and other factors. If she is on medication (metformin?), she should be out walking and or doing strength exercises with perhaps dumbbells. Really, a diabetic specialist can help to determine her needs. Exercise is literally medication for type 2 diabetes. She should always have something carby like a box of apple juice, in case her sugars drop too much. 

Diet is also important. Almost everything has sugar (carbs) in it. Her diet should be whole foods: brown rice instead of white, whole grain bread instead of white, whole wheat pasta instead of white, temperate climate fruit instead of tropical (tropical hits your sugars really hard compared to apples, plums, pears, peaches and berries) , lots of vegetables. A dietitian can help with a good diet plan.

Also, test, test, test. Test and write down results 2.5 hrs after eating, before and after exercise, and so on. This will give a clearer picture of how she can get tighter control.
[hbxsctr] (score 6, diepte 0) From reading some of your replies here, it sounds like she's just taking her meds but not controlling her blood sugar, if I had to guess. First of all, bread is very very bad for diabetics. Will raise your blood sugar tremendously. Fruit is okay in small quantities depending on the type of fruit. Peaches, plums, apples, are good. Grapes are bad -- very high sugar.

Anyway, you're right that the doctor probably didn't help you because most general practitioners will just treat type 2 diabetes as something to be treated with a medication and just move on, sort of like high blood pressure. But diabetes is much more complicated, and needs much more management.

It sounds like her blood sugars are out of control and she probably needs to go on insulin. But at the very least she needs to see an endocrinologist, which is a specialist in diabetes. She already has severe neuropathy in her feet, and if you don't get it under control she may end up losing her feet. So this is very serious!

First thing I would do is get a referral to an endocrinologist and have her see in endocrinologist right away!

Second, I would get her a blood sugar meter if she doesn't already have one and have her start checking her blood sugar before meals to see what's going on with it. You can get an inexpensive one at Walmart that works pretty well. You don't need a prescription for it.

I hope the best for your mother, but just know that this is a very serious thing and should be dealt with right away. Apart from the neuropathy, having uncontrolled blood sugar can affect her negatively in many other areas as well. Good luck!
[hbx71xd] (score 5, diepte 2) There is sugar in fruits and bread. Is she type 1 or 2? Is she on insulin? Does she check her sugars often? Definitely worth talking to the dr on ways to get better control.
[hbxbguz] (score 5, diepte 0) Not sure if it legal where you live but my Dad is 69 now and recently started with low dosage thc gummies. He doesn't get stoned but he sleeps through the night and says his feet feel better after one.

Edit: he's also type 2 on meds.
[hbxngis] (score 5, diepte 0) Cannibas balm works wonders for me. The tingling burning sensation wakes me up in the middle of the night. Also tight bg control is huge in how often the pain attacks happen. I live in oregon where weed is leagel to grow so I make my own. My doctor percribed Lyrica I think it is called but out of my price range even with insurance. The side effects did not sound to plesent either. I have never used a CBD domantnt store bought balm before but it might be just as effective.
[hbx6oam] (score 3, diepte 1 OP) Many thanks for replay, all doctors been telling us it is due to diabetes. May I ask you what strict control of blood sugar you have been doing. She never eats sugar however she eats fruit and little bread. Are these bad. Any tips could help. 
Has the burning ease on you?
[hbxsoxd] (score 3, diepte 2) I can leagiley grow my own weed in oregon and I watched a YouTube video on how to make the canabis balm. What I ment by bg control is trying my best to keep it in the 70-150 mg-dl range. It helpes a bunch.
[hby3ng6] (score 3, diepte 2) Well, being overweight is the least of her concerns. Tell her that with uncontrolled diabetes, she could lose her feet; she could go blind; her cognitive functions will decline; and she's at a much higher risk of heart disease -- not to mention possible kidney failure. What's she's experiencing is much, much more serious than a little weight gain.

It's true that there is some link between insulin and weight gain. But you have to take a lot of it for that to happen. It's really not anything she needs to worry about.

Your mother is a like a woman in a house that's on fire, but she doesn't want the firemen to spray water in the house because it might get her dress wet! Seriously!

You need to get this through her head that what she's dealing with is very, very serious, and she's going to suffer a lot more than burning feet if she doesn't get it under control! But, just for the sake of getting relief from the burning feet, that should be enough of a reason!

The bottom line is: get her to see an endocrinologist. Say, "Let's just go talk to one and see what they say." Then maybe they can discuss her options. Could be she can stay on medications and not take insulin; but she'll definitely have to watch her diet.

You could also get a referral to a diabetic nutritionalist, which would be a great thing to do. They would be able to help her see which foods to eat. There are many low-carb options. Any meats, non-starchy vegetables, some fruits, etc., would be OK. But bread is one of the worst things for managing blood sugar. Tons of carbs. 

So please, try to get her to see an endocrinologist and perhaps a nutritionalist as well. Please try to convey to her the seriousness of what she's dealing with.
[hbyf8ge] (score 3, diepte 0) My doctor prescribed neurontin.
[hc00hr5] (score 3, diepte 0) [Alpha-lipoic acid](https://examine.com/supplements/alpha-lipoic-acid/).  It's cheap, safe, effective and available OTC.  My doctor recommended it over prescription meds.
[hc00vvj] (score 3, diepte 0) Might not work with someone older and set in her ways but a ketogenic diet would (protein, fat, less than 50 grams of carbs) put her T2 into remission.  Worked for me.
[hbxcfn8] (score 2, diepte 2) This is what I get him. I think he takes half of one and he weighs about 300 pounds.

https://imgur.com/gallery/zXv6SIl
[hbxektt] (score 2, diepte 0) I take gabapentin for my neuropathy.
[hbxezsd] (score 2, diepte 0) My aunt has burning feet and she uses Revitive. It costs about 4000$ usd but it works
[hc1yltj] (score 2, diepte 2) I believe she bought it online from Amazon or a pharmacy, likely Amazon
[hbxony1] (score 2, diepte 1 OP) Thank you for replaying, may I ask you where did you get cannibas balm from? I see different cream on Amazon, and what do you mean by "tight bg control" bg?
[hby5rlu] (score 2, diepte 4) Well, like I said, she may be able to control it with medication. But it would still require her watching her diet. I'm sure an endo would be able to find the right approach for her.

And, yeah, the burning on the feet is a terrible thing. So tell her that if she gets her blood sugar under control, that she'll find some relief from it. She'll also feel better over all, and have more energy.
[hcjblag] (score 2, diepte 8) The vitamin B1 that was recommended is benfotiamine. That's a fat soluble form of vitamin B1, and it works better than regular vitamin B1. So that's what you should get -- benfotiamine. It only costs a few dollars a month.

Also, please know that controlling her diet is not going to be enough. She needs different medication to keep her blood sugar under control. That's why I recommended that she see an endocrinologist.
[hbzlm1d] (score 2, diepte 0) As others have said, the only thing that will help in the long run is speaking to an endocrinologist (a diabetes doctor) to help figure out a plan to get her blood sugar under better control.

She'll feel soooo much better, once she has the right medication and regiment!

As for a temporary solution, i like to just rinse my feet off in the shower, not ice cold water, just tap cold. Then after a rinse i oil up my feet with coconut oil, or dry skin relief lotion. If I'm in bed i point the fan at my feet.

But these are only temporary solutions. She needs a diabetic specialist, and if you can see a diabetic nutritionist they can help with the diet part.

Good luck!
[hbzsnrd] (score 2, diepte 0) Have your mom start walking and start testing her blood sugar.  I control type 2 with modified keto and walking.  

Maybe go to https://www.freestyle.abbott/us-en/myfreestyle.html?utm_source=Bing&utm_medium=SEM&utm_campaign=Brand&utm_content=Freestyle&&msclkid=5411a3f0107c1dfef24cc2c7e52b7815&gclid=5411a3f0107c1dfef24cc2c7e52b7815&gclsrc=3p.ds

And get a free cgm that will let her track her sugar better
[hc01vzp] (score 2, diepte 0) I have to second anyone suggestions gabapentin and CBD/THC. These can be really good for treating pain and inflammation.
[hd14j1j] (score 2, diepte 0) I had a perineal nerve sever when I first got diabetes. It took away the tingle/foot asleep feeling. While I healed the nerve. I think the combo of that and filling gaps with nutrient suppliments I needed prevented any burning. I also brought my a1c down from off the charts to 6.5-7.
[hd1f66s] (score 2, diepte 1 OP) Thank you very much for sharing your experience. Sugar blood must be controlled that is for sure!
[hbx7hio] (score 1, diepte 3 OP) I believe but not sure she has Type 2. No she doesn't take insulin she takes medicine. Doctors never helped us
[hbxjjez] (score 1, diepte 3 OP) Thank you very much.
[hbx7cr9] (score 1, diepte 1 OP) She does use Lyrica before bed but she always wake up :-( I am really worried
[hbxbhjr] (score 1, diepte 1) Nice!
[hbxc2tv] (score 1, diepte 1 OP) Gummies like the vitamins? There are so many which ones?
[hbxcm5e] (score 1, diepte 3 OP) I have never seen one of these before, thank you for suggesting. I will try to see if I can find them and know more
[hc164k3] (score 1, diepte 1 OP) At this point, I am willing to buy anything that would relief's mom pain. Interesting, where did your aunt bought her Revitive and thanks sharing your suggestions
[hc23kpf] (score 1, diepte 3 OP) Thank you :-)
[hbyx6p9] (score 1, diepte 2) Re tight BG control - I try to keep my BG between 90 and 120. I log my food and use a libre flash glucose monitor to track my BG.  I eat 30 - 40 net carbs per day. Anything that causes a spike that puts me above 130, gets a second look. Your mom needs to know what food she can tolerate. Some type 2 diabetics can eat brown rice, not me. I can have a small serving of beans, and some type 2 cannot. I can have three ounces of raspberries or blackberries per day. Everybody processes foods a little differently. You and your mom need to figure out what works for her. Log the food, log the BG.  It's picky, detailed and requires consistency, but really worth it.

I like the flash monitor because it gives almost real-time feedback on my blood sugar trends. I put it on once every two weeks. As I've gotten better control I use them less often. An endo may be able to get them prescribed to your mom on Medicare. If not, I am paying only $75 for two, at Rite Aid. But you have to ask if there's something they can do to reduce the price before they can do it. You may be able to get a free sample from Abbott also.

Other people here can explain you how to use finger sticks.
[hby23yg] (score 1, diepte 1 OP) Thank you very much! You are absolutely right her blood sugar is always out of control ... however she does eat bread and fruit ... I am afraid her options are too little for food and now I feel terrible because she had some grapes this afternoon. If she cant eat bread and just small amount of fruit, what other options she could have? She refused the insulin shots, she said it would make her overweight, idk if this is true
[hby558z] (score 1, diepte 3 OP) Thank you very much, I am trying to convince her for insulin shots, she is still refusing, but I will try my best to convince her. I really want her to get relief from burning sensation on her feet. It bothers her the most

Again thank you, every single suggestion or tip helps a lot.
[hc3vbyg] (score 1, diepte 4) BTW, I came across this video which talks about Alpha-Lipoic Acid helping to reduce symptoms of neuropathy. Thought you might find it helpful. Note, though, that it says that it may take 3-6 months of taking the supplement every day as well as keeping your blood sugar under control in order to see results. So, once again, the main thing is that your mom gets her blood sugar under control, which an endo would definitely help with. But the ALA might help as well. Anyway, here's the video:

https://www.youtube.com/watch?v=7xAG5m0A\_74
[hcj76hc] (score 1, diepte 4) Found another video. Says benfotiamine (a form of vitamin b1) will eliminate neuropathy. 600 mg a day is recommended.

https://www.youtube.com/watch?v=XmYrJ0s7QQU
[hcj7d88] (score 1, diepte 5 OP) You are amazing! Thank you very much for caring 💕
[hcj7gzp] (score 1, diepte 6) Hope she recovers! But remember: even if the pain goes away, she definitely still needs to get her blood sugar under control. Best wishes!
[hcj8ync] (score 1, diepte 7 OP) I am fully aware now because of her sugar blood is out of control she is suffering from burning sensation on her feet, sadly this been going for years! So I am trying all my best to find the right diet that would suit her and minimize her pain.

It does really hurt me to see her asking for ice packs all the time and barely get any sleep.

I am looking into B1 products and trying to see if any would fit her.
[hcjc2kh] (score 1, diepte 9 OP) Thank you very very much! I will definitely buy Bdnfotiamine from Amazon and try to convince her to get insulin shots! She is stubborn she thinks insulin shots will make her gain more weight.  Hopefully I will change her mind and definitely for sure I am forcing her to change the diet, I will cook and prepare it myself
[hbyfhxn] (score 1, diepte 1 OP) Has it help with feet burning sensation?
[hbyfp1y] (score 1, diepte 1 OP) Mom used it for a while then she start taking Lyrica still she wakes up every night :(
[hbyi5yc] (score 1, diepte 0) Epson salt foot soaks help me. I occasionally take neuronton (gabapentin).
[hbyikkh] (score 1, diepte 1 OP) Thank you! Will definitely try epson salt foot soaks
[hc10h3p] (score 1, diepte 1 OP) Thank you very much for tips! She does see specialist however as you said I strongly believe her blood sugar is out of control and must be monitored!
[hc10mwo] (score 1, diepte 1 OP) Thank you very much! I  sure must keep tracking her high blood sugar!
[hc15nh7] (score 1, diepte 2) The free style 14 day can share data with family members she just has to scan it once every 8 hours . She can qlso scan it to spot check her numbers.
[hc107o7] (score 1, diepte 1 OP) Thank you very much! I will look into Alpha-lipoic acid details and see if it fit with her health condition.
[hc10u7d] (score 1, diepte 1 OP) Thank you very much! I am certainly looking into putting her in a diet with very low carbs !
[hc15ege] (score 1, diepte 1 OP) Thank you! She used gabapentin before I am not sure about CBD THC
[hc0zz3o] (score 1, diepte 0) The thing I have found most helpful for my diabetic feet issues has been getting my diet under control and exercising. Which I get is not super helpful information, if somebody suggested it to me I’d be mad, but genuinely trying to fix the underlying issues causing my T2 diabetes has been the biggest help for me.
[hc10q8o] (score 1, diepte 0 OP) I am so grateful for all the tips and comments you all have been giving me. I got really emotional last night but I am so happy today that there are amazing people like you sharing your story and experience.

