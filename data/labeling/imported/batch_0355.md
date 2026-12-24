# Label-batch batch_0355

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
Schrijf het resultaat naar `batch_0355.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 3w4uzy, 49zcqa, qng7e2, 1w0xhyf).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3w4uzy ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2015-12-09  SCORE: 25  REACTIES: 35
TITEL: 3rd day and my foot is shot. I messed up =(
POST (source_id=post):
I spent a full day in Epcot with a pesky little pebble stuck between my soles ( I didn't know at the time thought my shoe  just went bad). This in turn developed into a giant blister at the ball of my foot.

Before beginning second day, I tore my shoe soles out and found the little bugger. But with the blister I began leaning more on my heel and power thru the pain. At the end of day 2 (7am-10pm) my heel was shot from taking all the excess weight. I was in so much pain but still walking.

Day 3, spent all day limping in animal kingdom since 7am and now I am back at my hotel room no longer able to limp any further. So frustrated that I decided to power thru the pain which I think ended up causing more harm to my feet. 

Tldr: make sure shoe is comfy before you leave. Don't make you condition worse which will end up ruining the rest of your trip. 

Also, is it possible for me to get a wheelchair or some sort even if I don't have a handicap pass? 
I really don't wanna stop now =( I plan on crawling to MK tonight to see wishes at least. 

Edit: thanks for all the advice and suggestions. I powered thru the night but gonna take tmr off to rest. Walking 13 miles everyday for 3 days in a row, must be some MK magic. Will definitely consider a wheel chair on our last day. Thanks again everyone.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxtdusu] (score 17, diepte 0) Maybe too late, but moleskin? It saved us this past trip. My boyfriend also learned he needed to bring two pairs of shoes to switch between because of the way he normally gets blisters. 
I on the other hand was fine with one pair.
[cxtgx6u] (score 10, diepte 0) I did something similar - after a few days in the parks I got injured and had to rent a wheelchair. You 100% don't need any proof or anything. They ask no questions, and you don't need to give them ANY explanation about what happened. Just say you need to rent a wheelchair, it's like $12 a day and you get a little pass so if you park hop, you can rent the chair there, too, for free. 

I absolutely recommend it! It will save your trip. It saved mine. No shame in it. If you need it, you should use it.
[cxtmz9m] (score 8, diepte 2) Why do you assume laziness? My mother has severe neuropathy and can barely walk without spring pain I her feet and legs. I wholly agree that using them to skip lines or get better seats is horrible. But if you think a person deserves to suffer in pain their entire trip then you enjoy yourself doing so. I would rather enjoy my vacation than suffer the pain And barely get to enjoy the parks. Some people take advantage. Some don't.
[cxthea0] (score 7, diepte 1) You beat me to this. It was a requirement to have this when I used to go backpacking.

You basically cut it in a donut shape that sits around the blister and keeps pressure from being able to be placed on the blister.
[cxtelaa] (score 6, diepte 0) Next time go to to one of the first aid locations in the parks. They have everything you need. I sprained my ankle a couple of years ago at the parks and they gave a wrap and some Advil. This year I had horrible motion sickness and they gave me some Dramamine and water.

EDIT: I needed a space
[cxu0wd6] (score 6, diepte 4) 80-90?? Goodness, no. Have you tried driving one of those scooters around the park? It's incredibly inconvenient. Everyone cuts you off, and you can't move anywhere quickly- no weaving through the crowds to get somewhere faster. I am willing to bet that at least 80-90% of the people using scooters have no other options.
[cxtthth] (score 5, diepte 2) It's actually a tightly woven cotton that has been somewhat frayed on one side so it's really soft. It creates a layer of protection for your skin and the slickness of the soft side reduces friction. 
You can buy it in sheets that you then cut to size or you can buy smaller pieces. One side is like a bandage adhesive so it sticks to you or what you put it on. 

You can put it directly on your skin to prevent blisters. So I always say of you're walking and you start to get a "hot spot" where you feel rubbing or pain where a blister might show you put it on. 

You can also apply the moleskin directly to your shoe. Got that one spot that rubs? Try placing a piece on the inside of said shoe. The softness of the moleskin reduces friction and can sometimes take care of those annoyances.

Another way to use it is of you already have a blister or a sore. I get blisters on my toes so I took two small stops and made a donut shape around the sore areas, then I took a larger piece and put it over the entire area. The small pieces helped distribute the the pressure away from the sore spots and kept them from getting worse.

Really handy stuff, just make sure you carry small nail scissors or a knife to cut it.
[cxtppnp] (score 5, diepte 2) Yeah...to the point that they should make a ride called "Scootin'" to let us see Disney from the perspective of flying around on a scooter.
[cxte8d4] (score 4, diepte 1) Moleskin was going to be my suggestion too.  I've seen it sold at a few of the resort stores.

Ask at guest relations at the front of each park and see if they have a wheel chair available.  I had a friend who injured their leg on one of my previous trips and they were able to get a wheel chair.
[cxtpi81] (score 4, diepte 1) Stupid question incoming but what is moleskin, and what is/are the benefits? 

EDIT* Thanks everyone for responding, I appreciate it very much. I was able to get some Dr. Scholls moleskin pads from the gift shop at Coronado, and they didn't have scissors so the gift shop attendant said we could use theirs for as long as we needed them! Amazing! I love this place! :D
[cxtguzf] (score 4, diepte 0) K&m scooter rentals. 25 bucks a day. They'll deliver to your hotel. And pick up. Full day plus on one charge. Great people. We rent from them all the time and it's the best price
[cxth1iy] (score 4, diepte 0) buy some crocs on site. they're not fashion must-haves but no-one's looking at your shoes.
[cxtqxko] (score 4, diepte 1) Crocs get a lot of hate but I buy the flats (ie not the ones that look like clogs) and wear them almost exclusively for work. They look nice and are SO comfy. No one even knows they are crocs unless the get wet and squeak
[cxtkkut] (score 4, diepte 0) Hi! I'm a lurker on this sub (haven't been to Disney since I was 6 but I'm dreaming). Anyway, used to walk in the Susan G. Komen breast cancer 3-day walks each year. 20 miles a day. Buy a tub of any kind of ointment (Aquafor and Vaseline work great) and lube up your feet really good all the way to the ankle and put socks on over it. It sounds gross but I've NEVER had a blister. It reduces friction between your feet and your socks. Bring an extra pair of socks in your bag with you and reapply if you can halfway through your day! It's a nice refresher. 

Another tip for healthy comfortable feet: Tennis shoes actually need about 24 hours for the cushioning in the soles to reset back up. If it's possible bring two pairs of shoes and alternate each day to give them time to recover :)

Happy walking everyone!

Edit: Make sure to get the ointment between those toes too!
[cxtjs4t] (score 3, diepte 0) You could just rent a scooter. :D

I'm here right now and I've never seen so many people on scooters before
[cxtprfv] (score 3, diepte 1) I've never heard the 24 hour for the cushioning to reset thing before! Very interesting.
[cxtv366] (score 2, diepte 3) Do you know if you can get this in the parks? We are at Coronado Springs and I've already gotten two sizable blisters, and I'm kind of freaking out. Thanks so much for your detailed reply, I appreciate it so much!
[cxtywdr] (score 2, diepte 4) They should have some of the Dr. scholl's brand in your resort store as well as throughout the parks. 

ETA: the running store at DTD will have it or something better though. Moleskin is just fine, but I prefer burn pads especially if the blister has opened.
[cxu6byj] (score 2, diepte 4) The first aid stations at the parks should have a whole drawer full of moleskin pads and bandaids for guests.
[cxugr34] (score 2, diepte 4) Can confirm they have it at the gift shop in Coronado Springs. Was a life saver in September for me.
[cxuq22z] (score 2, diepte 4 OP) They have it at the gift shop in el centro by the beverage fridge! I check before I left Coronado today! Good luck!
[cxti79d] (score 2, diepte 0) Last visit I decided to get new shoes for the trip. Seems like it would make sense to have new shoes for vacation. Big mistake. Worst blister at Epcot I've ever had. I'm not the type to go see first aid but I did. Just wear comfy worn in shoes.
[cxw4odd] (score 2, diepte 2) Then they're not new.
[cxtyxg5] (score 2, diepte 2) It might be a trick known to distance runners/walkers-- my running coach emphasizes this and since I've started bringing 2-3 pairs of running shoes to wear at the parks I haven't had an issue
[cxuf54r] (score 2, diepte 3) I also took a running mentality to the parks. Brought two pairs of shoes, to switch each day. And in our day pack we each packed an extra pair of socks. I forgot the body glide but definitely will next time. Just after lunch we swapped our already sweaty socks for fresh new ones - definitely helps to prevent blisters. I also only brought running socks (dry wicking) with me.
[cxtxm5v] (score 2, diepte 0) We had this issue--my shoes were not adequate for Disney World. There's a shoe store in downtown Disney that saved us on our trip! I forget the name, but it's near the bowling alley. Highly recommend just getting some nice new shoes. It's cheaper than a wheelchair, if you're there for more than a couple days :)
[cxuslj3] (score 1, diepte 4) I'd check at the concierge or the gift shop there first, maybe make a call to save your feet a bit. 

Do you have access to a car? There are several drugstores and a target just a few minutes offsite. 

I hate to admit it, but we went to the store everyday for something.
[cxuk697] (score 1, diepte 1) Thumbs up for moleskin!  In Oct, I had two huge blisters and could barely walk by the third day.  In November, I used moleskin on my my feet and ankles and never once had any issues.
[cxunucj] (score 1, diepte 1) Always travel with the skin of the mole!
[cxtdz6a] (score 1, diepte 0) So sorry, that's such a bummer!  You should be able to rent a wheelchair without any proof - just see all the posts here about people complaining about people that rent scooters in the parks, etc.  I'm sure it can't hurt to be honest and say you hurt your foot and can't put any weight on it, but they probably can't legally ask you for proof of a disability anyway.

I hope you're able to find a way to get through the rest of your trip!
[cxthr26] (score 1, diepte 0) Last week: combination of moleskin, bandaids, bacitracin ointment, and i broke down and bought crocs. I hate crocs with a damn passion - but i had a toe sized blister on both pinky toes, and a quarter sized blister at the top of the ball of my foot. Putting on ointment, then bandaid, then cover bandaid with big patch of moleskin, then wear shorty socks (so top of croc doesn't rub ankle area, and the sock acts as rubbing part to the foot-croc) and then the crocs.  Wash and Retreat every night. 
I walked slower, but still managed 7-8 miles a day after becoming the blister queen.  Good luck!
Still hate crocs, but those babies are going on every trip to WDW from now on. 
Edits: some spell check helps
[cxw7hxp] (score 1, diepte 1) I wore running shoes the entire time we were there in August, and I NEVER wear running shoes.  Not my cup of tea.  Man oh man were my feet thankful, though.  I say when at Disney personal style can go right out the window!
[cxtp6yf] (score 1, diepte 1) New shoes are fine, if you break them in well before you go.
[cxtngcs] (score -5, diepte 3) If there is a valid medical reason, then absolutely use the scooters, but I would guess that at least 80-90% of scooter users rent them out of sheer laziness. Feet hurting because of something that can be solved with moleskin or a little care is not ever a valid reason.
[cxtm4u7] (score -5, diepte 1) That's why it's not a solution, there's far too many scooters to begin with.
[cxtm2uo] (score -10, diepte 1) No, never, you can barely move in those parks without running into a scooter as it is, I'd rather walk my feet into stubs than stoop to that level of laziness.

=== THREAD 49zcqa ===
SUBREDDIT: r/xxfitness
DATUM: 2016-03-11  SCORE: 91  REACTIES: 35
TITEL: Did anyone else apparently have fat feet?
POST (source_id=post):
Just counting calories and getting more active in the last few years, I've lost 40 lbs and nearly 15% body fat, and apparently 1 1/2 **shoe** sizes.

Initially I only lost about 30 lbs via diet and still had a pretty high bf%, but one odd thing I noticed was I went from wearing a size 8 1/2 in shoes to a size 7 1/2.

But I was on the larger end of a 7 1/2. If a brand didn't have half sizes, I always had too get the 8 because the 7 was too small.

Then I started working out and losing more body fat as well as another 10 lbs. Last week I went shoe shopping for the first time in nearly a year and all the 7 1/2s I tried on were too big, and I had to buy several pairs of 7's. Yesterday I even noticed that some of the sandals I wore last Spring are slipping off my heels now.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0w2zf0] (score 37, diepte 0) It's so bizarre where the body stores fat!
It wasn't in my feet that I saw a difference, but my wrists.
I had to get all of my watches resized and on my FitBit I went down 3 notch spaces!!
[d0w4f8b] (score 21, diepte 0) Yep! Size 10 down to a size 8. It's sad because I always bought really nice shoes.

Semi-related: Ring size went from a 10 to an easy 7 which is really nice too.
[d0wc41o] (score 15, diepte 1) This actually worries me because all of my shoes are nice. I need to go hug them before I leave for the gym.
[d0w346n] (score 12, diepte 1 OP) I always had tiny wrists but I definitely had more upper arm fat than you'd expect. It's actually the easiest change to spot in my before pictures. My upper arms in my old photos look like they're about twice the size, but I've only lost about 1" in circumference. It's just that before it was mostly fat and would spread out when my arms were down, and now its mostly muscle and stays firm.
[d0w2yv8] (score 11, diepte 0) This happened to me when I lost weight. I went from an 10/11 to a 9.5 when I lost 50 lbs.
[d0w4rw4] (score 11, diepte 0) Happened to me as well. I've lost about 35lbs and my feet are down a size. I will also say my feet are the only part of me that were nicer looking when I was overweight. Now they're all weird and vein-y.
[d0wi81l] (score 11, diepte 0) It's likely your feet have gotten stronger from your increased activity, giving your foot a higher arch and thus shrinking your shoe size.  I've read stories of people doing barefoot sprints to train their arches, and seeing their shoe sizes shrink by 1-3 sizes. You'd be surprised how engaged your feet are during most exercises, especially in weight training :)
[d0w5zr1] (score 10, diepte 0) I bought pretty (and expensive) crocheted Tom's in size 11 for vacation in February. Buy the time my home state was warm, I had lost 40lbs and they were flopping off my feet. I now wear 9/9.5.

Yay for losing weight, but boo for wasting $80 on shoes I wore for a week.
[d0wterf] (score 7, diepte 0) It's not just that your feet may have had fat deposited on them; it's that they're less spread out now that you are lighter.
[d0wgebe] (score 6, diepte 1) My SO lost 60lbs and pointed out his wrist bone (the part that sticks out) to me a few months ago - he had never seen it before.
[d0wj01c] (score 6, diepte 1) I'm actually glad to hear this.  I was a 7.5 before having my son and now I'm at an 8.5 and at my pre pregnancy weight.  I was about to throw out my smaller shoes but now that I'm working on losing 30-40 lbs maybe I'll wait and store them instead.
[d0wa7sn] (score 5, diepte 0) I haven't lost enough weight to notice anything like that yet, but when I was buying our wedding rings the jeweller told me if i lost more than 10 lbs it could affect my ring size... and my ring size is already miniscule.
[d0wgt8h] (score 5, diepte 0) You make me feel better. It never happened to my feet, but my hands. AND I HAVE ALWAYS HAD SKINNY WRISTS/HANDS, BUT NOW THEY'RE EVEN SMALLER.  
  
The fat being stored around my mid section? Totally all still there. But my tiny fingers can no longer fill the size 5 rings I have. I need to resize to a 4 1/2....but I'm scared my fingers might shrink even more when I manage to lose the fat on my middle.
[d0x6yfw] (score 5, diepte 2) I wouldn't sweat it. People's arches have room to improve when they start out flatter or more flexible. The following would be circumstances where people's arches improve or heighten:

* Losing a lot of weight so less stress is on your arch, meaning it can hold itself up better 

* Doing barefoot-style training where your arch gets stronger, and can hold itself up better

If you already have a high, rigid arch, your foot is already supporting itself well. I doubt additional working out will make it higher.
[d0whl5e] (score 4, diepte 1) My feet are the ONLY thing that gets vascular when I work out. It's so frustrating.
[d0waxgz] (score 4, diepte 0) Happened to me as well! I went from wearing an 8 in my Nikes to a 7. Made for quite a hassle when I had ordered online and had to exchange them twice since I didn't realize what size my feet actually were.
[d0wbm2h] (score 4, diepte 0) Yep, happened to me too. My size 4's (U.K/Ireland) are now bigger on me than they were a year and a half ago and my 3.5's which I thought might be too small at first (same brand and model) fit me perfectly now! 
You can see the bones running down my feet now if I lift my toes up. It's great for freaking my mother out!
[d0x3cq3] (score 3, diepte 2) That bump is the end of your ulna.
[d0wqg5d] (score 3, diepte 1) I noticed the wrist thing too! I just cleaned off my Polar watch and when I went to put it back on I put 2 notches smaller without paying attention. I then checked it and noticed that it wasn't on its usual one, but 2 below it! Was a little tight so I moved it back one, but still strange that I lost enough fat in my wrist to have to tighten the band at all. 

Also need a ring size 8 now when I've needed a size 9 my whole life. Fat loss is weird.
[d0wvaz6] (score 3, diepte 2) They're such small parts of the body, I didn't think that it could even "hold" fat! Haha.
[d0whnq6] (score 3, diepte 0) Oh god, I hope nothing comes off my feet, I'm already a 5.5W! I lose any mass down there and I'll be buying kid's shoes!
[d0wtnmc] (score 3, diepte 1) Interesting! i wear a size 11 (US), and have super flat feet. I'm curious to see if losing weight will mean my feet go down a size - that would be amazing!
[d0wmq1z] (score 3, diepte 0) My feet stayed the same (and have been constant since age 10, in fact!). But my ring size, omg. I went from size 5.75 to somewhere in the 4.5-5 range. And I was only 5lb overweight originally! Bizarre.
[d0w6jci] (score 2, diepte 0) Yep. I was always a 7.5-8 but now I'm almost always 7.5. I've enjoyed wearing smaller gloves now too. I had a pair that was too tight last winter and now they're perfect.
[d0wfcv6] (score 2, diepte 0) I've gone from a 9.5 to an 8 in shoes.  Also I've gone from a 9.5 to a 7 in ring sizes.  I'm 45 and I'm now able to wear a ring that was too small back in junior high.
[d0wj491] (score 2, diepte 0) Oh man, I just realized that this is what happened to me! Haha! I always wore a 9 but in the last year or so have been fitting into anywhere from 7.5-8.5. I also lost 35 lbs so this is all making sense! Hah!
[d0wp76b] (score 2, diepte 0) Yup!  I have a couple of pairs that only fit me now when I put bulky orthopedic inserts in.  It's a totally weird side effect of losing weight that I never heard about or thought of, but apparently it's pretty common.
[d0wv7nf] (score 2, diepte 0) Nope, I have huge bony feet. Whenever I lose a significant amount of weight, my feet stay exactly the same size.
[d0wwp8h] (score 2, diepte 0) Could not believe it!  I've only lost 10 pounds so far, but the new shoes I bought in my regular size online arrived today and they were waay to loose!  It was really frustrating because I needed them for an event tomorrow, guess I'll have to go shoe shopping!  Whatever, it's better than having fat feet!
[d0wxg1z] (score 2, diepte 0) I wish. Lost like 90 lbs and my shoe size never changed. I'm a 9.5 wide-ish, so I was really looking forward to it.
[d0x6h8a] (score 2, diepte 0) That's so funny, because I've had my feet shrink in WIDTH as I've exercised and am starting to now notice that all of my closed-toe shoes (it's been cold, idk about sandals yet) are flopping on my feet even when laced tight. So glad it's not just me! Was in an 11, probably down to a 10.5 or 10 if I had to guess!

My wrists and fingers are losing fat too, which is just not a thing I would have thought about. My size L fitbit barely fit when I first got it, and now I only have 3 notches left to tighten. Good thing fitbit will let you exchange sizes :D
[d0xsfvr] (score 2, diepte 0) Yep.  I have a pair of heels I got when I was 40lbs heavier.  They're way too big now.  Which is a little sad because they're my only pair of nice looking shoes.
[d0wyleb] (score 1, diepte 1) oh nooo, working out gives you higher arches? Mine are painfully high already such that most ski boots don't fit me at all and I love skiing. Don't tell me this is going to get worse!
[d0ww2xe] (score 1, diepte 0) I always was a 7 1/2 foot, but went up to an 8 in my tennies, because I was working in a store where everytime I hosed the floors for safety reasons, my feet would get soaking wet.

It might be just simple water-retaining and inflammation.

Its been a while since I worked there and the swelling in my feet has dramatically decreased.

I have the same problem with my feet. When I weight less than I do now, my fitness weight, I wear like a size 7 even, but on the larger end of 7, so I had to wear 7 1/2, but but was on the smaller end of 7 1/2.

Now I have to wear an 8 most of the time because I have gained significant weight.
[d0xhkm2] (score 1, diepte 0) At my highest weight, I worked a 10.5 size shoe. At my lowest I wore an 8! I still have a few pairs of flats from my lowest weight period and I can't even get my feet in them. It's pretty crazy where your body distributes fat.

=== THREAD qng7e2 ===
SUBREDDIT: r/rheumatoid
DATUM: 2021-11-05  SCORE: 23  REACTIES: 35
TITEL: Seronegative RA dx 11/2020. 3-4 months with pain in top of feet that radiates to shins, that feels like shin splints. Red area on top of left foot that when touched feels like a zap to my toes. Rheumatologist is dismissive. Thoughts??
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hjg99a1] (score 6, diepte 0) Find a new Rheumatologist! 


Imagine going to a shitty steak house and asking for a Medium and they dismiss you and bring you Raw steak and tell you nahhh we know better.
[hjg7sd7] (score 5, diepte 0) Wish I had a solve, but following because I literally have almost the same thing on my left foot right now. I have a great rheum and even she can't figure it out. It is reaponding well to a prednisone taper right now, so we'll see where we land in 2 weeks or so. But it's the WEIRDEST thing. X-rays look good, but it's clearly swollen and painful to touch. I couldn't put on a shoe for a week, and had to buy sneaker flats just to wear somrthing as it gets colder.

Anyhow, if your rheum is dismissive, can you get a second opinion? I had to shop around over the course of a few years to find a great one. I know not everyone has that option though. Alternately, have you tried your GP? I sometimes hit mine as a second opinion on things when needed, as he takes a different approach than my rheum.
[hjgb4nj] (score 4, diepte 1 OP) Thank you for the reply.
I started a prednisone taper on Wednesday 20mg for 5 days, then 15mg etc until 0. I also have lower back pain, neck and shoulder pain, and literally every joint in my body cracks when I move. That’s also new. I had extensive labs drawn on Tuesday and Wednesday and the only things out of the ordinary are vitamin D is only 20, borderline deficient in magnesium and my C4 complement is low. Im so frustrated. Heat doesn’t help(we have a hot tub) cold doesn’t help. I stretch, I stay resting/or I’m active. Nothing makes a difference
[hjh15rh] (score 4, diepte 2) Aww it’s utter shite., my hubby had to stop work 2 years ago as I was completely useless.. I was angry n frustrated and a complete nightmare to be around. Got to see my rheumatologist and they gave me a shot of kenalog in my bum (hurt like hell) but the day after i got out of bed like an Olympian. A steroid prescription for 4 weeks n then the baricitinib was delivered to my house, not looked back. Miracle cure for me. Hubby was mad that it took so Iong to sort me out. I was just grateful they did as I’d got to the end of my tether. Good luck hun x
[hjgcvgm] (score 3, diepte 3 OP) Thank you…when I was in office on Wednesday, I was having a massive flare-my knuckles were are beat red, swollen fingers, my feet were beat red as well, swollen toes….but labs still normal. 
I did methotrexate last spring for a few months, but stopped. I hated it and my team of Dr’s was convinced that I was a “long haul COVID patient” and that once I was fully vaccinated, my “ra” would go away. Prior to Covid infection in March of 2020, I was the picture of health, marathon runner, etc. now I can barely walk. I had symptom relief post vaccination, but I truly think it was a placebo effect. I wanted the vaccines to cure me-so I felt better. I’ve got the script for methotrexate again, but haven’t filled it yet. Celebrex does nothing for me. I’ll mention the others to her
[hjijaim] (score 3, diepte 2) Try adding some epsom salts to your bath. It'll help with the magnesium deficiency. 

Also, find another rheumatologist. You don't want one that's dismissive.
[hjh0fs2] (score 3, diepte 1 OP) I will look into that, I’ve never heard of it. Thank you. My husband just bought a hot tub-mainly for me and my “RA” and it seems to exaggerate my pain and swelling, not relieve it. I’m so lost.
[hjgbv2h] (score 2, diepte 2) I really feel you. I'm on methotrexate 20mg/week, ehich has definitely helped with the overall aches and pains. I am also on 75mg of Lyrica at night, which has helped with nerve/muscular pain and sleeping (with a diagnosis of secondary fibro). I also take Mobic as-needed (at times like this, I take it daily). These things have all helped a lot, for sure. My bloodwork often comes back with crazy CRP so it's easy to tell there's inflammation going on - but at those times, nothing really hits it besides sleep. I also take CBD which has helped facilitate longer, more restful sleep.

No idea if any of that can help you, but I am always happy to share in case it sparks an idea that you can bring to your rheum.
[hjgdw3u] (score 2, diepte 4) RA can absolutely be "activated" by a severe illness or trauma - there are studies about this with other illnesses, though I'm sure they're still in the weeds about Covid. Such a crazy thing, sorry you had to deal with that and it's still ongoing.

Methotrexate SUCKS at first. It really does. But after a few weeks, it gets a ton better - now I barely realize I'm even on it most weeks. I also take it with 30mg of dextromethorphan (over-the-counter cough med). They're not sure why, but it helps combat methotrexate toxicity in the nervous system, and I find it significantly reduced side effects for me. I get mine on Amazon (brand name is Cabinet). It was a lifesaver, as I was an mrx quitter twice beforehand.

Good luck! There will be a solution, don't lost hope. It's an annoying process but perseverance and self-advocacy, even when it feels impossible, are key to staying on your feet and getting back to feeling good again. You've got this!
[hjgekit] (score 2, diepte 5 OP) Thank you so much….I guess I need to come to grips with this and stop fighting it. I heard about the musinex dm hack, and I tried it on my last go around with methotrexate, I just didn’t give it time to work. I’m not used to being “sick” even though I haven’t been healthy since getting Covid 20 months ago.
[hjhc9fv] (score 2, diepte 7 OP) I’ve no idea what MECFS is….I’ll look into this as I live a little north of Massachusetts and have the means. Thank you
[hjhh9tc] (score 2, diepte 8) MECFS is Myalgic Encephalomyelitis/Chronic Fatigue Syndrome. Check out r/cfs as well. There's a lot of info there. It is a misunderstood and underresearched diagnosis. You may have heard it's not real, but it is, and major medical institutions also agree it's real now (finally). Sorry you're dealing with these symptoms, regardless of what the cause is.
[hjhczbt] (score 2, diepte 6) This sub actually! If you Google it there's quite a few studies I've come across. There's a story buried in one of them about one of the pioneer doctors who used it with child cancer patients on high doses of mtx for chemo. He would basically give it to them kids while they were lethargic and ill in bed, and they'd pop right up and come back to "life" - he treated it like a magic trick almost. I can't find the story again but if I do I'll come back and link it!
[hjhn72e] (score 2, diepte 4) I got RA after being sick with the flu.  It hit hard and fast and took me months to even see a rheumatologist and more months to find a good one and get diagnosed.  One rheumatologist told me that I might have had reactive arthritis that could have been treated and reversed if it had been caught in time.   I don’t know if that’s helpful but your story sounds somewhat similar.  I’m also seronegative which made getting diagnosed harder as well.
[hjgbel9] (score 2, diepte 1 OP) Hahaha, I know, I know! I’m scared to shop around because it took so long and so much money in deductibles to even get a dx of seronegative/palendromic rheumatism. Ugh. Idk what to do. I actually want to chop my own legs off-mid shin down
[hjghzf8] (score 2, diepte 0) Just throwing this out there (and I know we all get tired of well-meaning suggestions) but I had something similar prior to diagnosis and voltaren gel every four hours gave a bit of relief. This was back when It needed a prescription and I’d cried in my PCP office because all of my shoes hurt terribly. It didn’t cure it of course but took it down a notch. 

And I hear you about not wanting to change docs. They now have us conditioned to feel if a rheum is better than 50% okay we need to stick with them because we hear so many horror stories of people with worse rheumatologists. I think people with a seronegative diagnosis are even more hesitant to switch. Understandably so. 

It also sucks that we can have other injuries and other types or arthritis. Seems like the RA is more than our fair share. I have no idea what’s causing this for you but it looks painful and I hope you find some relief.
[hjjy8e9] (score 2, diepte 0) You should look at the symptoms for Chronic Regional Pain Syndrome. You described 3 of the symptoms.
[hjk17x7] (score 2, diepte 1 OP) I googled searched this syndrome….there’s 14 signs, I’ve got nearly all of them. I’m kind of irritated that my rheumatologist has never mentioned this.
[hjk2n9f] (score 2, diepte 2) Well, you should immediately look for a different doctor. Start with seeing a neurologist. The longer you wait to deal with this, the fewer chances you have of going into remission.
[hjk3ad7] (score 2, diepte 0) I had seronegative RA in my hands and feet in 2017. The hands were the worst - I couldn't close my hands, they were stuck. Really funny trying to put on shoes or squeeze toothpaste...My treatment plan was a moderate round of Prednisone for 2 weeks, and then plaquenil for 2 years. In the first year of my diagnosis, I had occasional nasty flare-ups and would do shorter rounds of Prednisone. Today I am in remission and only have the very slightest of pain (like level 1 or 2) at random times maybe once every couple months, and I am totally off meds.

My understanding of this disease is the following:
It's like a ball rolling down a hill - you want to prevent it from rolling down as far as possible bc the more you blast it with medication in the beginning, the more you nip it in the bud at the start of symptoms, the better the long-term prognosis. If the ball rolls too far down the hill at the beginning, the chances of long-term pain are worse.

Seronegative RA generally has a better prognosis than seropositive RA. It's also generally not well understood, and might be something else causing inflammation, such as reaction to antibiotics. That is a mystery for the medical community to work on, but sadly it's intensely complicated and far behind other diseases on their priority list.

Also, take care your body and don't binge drink or wreck your body with bad food, etc. (Probably obvious to you). 

Do whatever you can to manage mental stress.

These are the tools I used to help me. Again, if you are like me, the beginning is the time to take more intense medicine like Prednisone, get started on plaquenil, and start working on taking the most excellent care of yourself physically and mentally, and realize you may feel better down the road.
[hjggaqf] (score 1, diepte 6) It is SO hard to get used to this stuff - but you can, and will. I was really active before my symptoms began, and I definitely fell into a bad pattern that led to weight gain and sadness. 

I managed to fight back to a better mental and physical place, and it's made all the difference. With help in no small part from Wellbutrin and a therapist, lol. Whatever it takes. We only live once, we have to battle this crud and get back to enjoyment!
[hjhbhs7] (score 1, diepte 6) OP, you may have Long COVID, but your doctors are wrong that vaccination will cure Long COVID or RA. I'd recommend trying to connect with a doctor who is an expert in MECFS, if you have the means. There is one in NYC who does telemedicine and she has helped a lot of Long COVID patients. Dr. Susan Levine. Her email is [susanmlevinemd@gmail.com](mailto:susanmlevinemd@gmail.com) and her phone number is 212-472-4816. It's $450 for the initial appt and $150 for follow ups. Last I heard she is scheduling in January at this time, which is not a long wait for an MECFS specialist.
[hjhhau9] (score 1, diepte 9) Here's a sneak peek of /r/cfs using the [top posts](https://np.reddit.com/r/cfs/top/?sort=top&t=year) of the year!

\#1: [That’s it, that’s the tweet](https://i.redd.it/l1qqxxx4p3b61.jpg) | [36 comments](https://np.reddit.com/r/cfs/comments/kwgbt2/thats_it_thats_the_tweet/)  
\#2: [I don’t remember anything](https://i.imgur.com/KZgxLc2.jpg) | [19 comments](https://np.reddit.com/r/cfs/comments/mb32dg/i_dont_remember_anything/)  
\#3: [If other physical diseases were treated like CFS](https://i.redd.it/8ylyqm4nyeo71.jpg) | [41 comments](https://np.reddit.com/r/cfs/comments/pr3k2a/if_other_physical_diseases_were_treated_like_cfs/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| [^^Contact ^^me](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| [^^Info](https://np.reddit.com/r/sneakpeekbot/) ^^| [^^Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/o8wk1r/blacklist_ix/)
[hjhave3] (score 1, diepte 5) How did you find out about the Methotrexate Dextromethorphan thing? That is fascinating. I had to quit Methotrexate and now I'm wondering if there is a chance I could tolerate it in the future if I took Dextromethorphan
[hjirwlu] (score 1, diepte 7) Thanks so much!
[hjgldy9] (score 1, diepte 1 OP) Thank you for taking the time to reply! I’ve covered my entire body in Voltron Gel(I kid) to no avail. It helps my hand joint pain but doesn’t touch the foot pain!
[hjgnant] (score 1, diepte 2) I was afraid of that but thought it might be worth mentioning. Hope you find some relief and a doc to take it seriously.
[hjgo61z] (score 1, diepte 3 OP) Thank you
[hjmbtaq] (score 1, diepte 2) Be careful with that!  I just started that for the first time and the instructions say two joints only. It is possible to overdose even if something is a cream
[hjglg5k] (score 1, diepte 1 OP) *voltaren*
[hjgzoh4] (score 1, diepte 0) I’m a RA sufferer since 27, 52 now and I’ve tried all drugs available and relapsed every single sodding time. Finally got prescribed Baricitinib and bingo within days. All swelling gone. All pain (from head to toe) gone. Worth an ask. Good luck
PS yeah I’ve had that too, not nice. It did eventually go away on its own. Not much help. Sorry
[hji9p1w] (score 1, diepte 0) My friend with Psoriatic Arthritis had a similar issue. Her doctor diagnosed her with gout.
[hjk2qqo] (score 1, diepte 2) If you'd like to talk further, please feel free to send me a dm .
[i25h61l] (score 1, diepte 0) Any update on this OP? I'm working on getting diagnosis right now and one of the most frustrating parts has been the sharp shin splint like pain that I get beyond just the aches and pains on my ankles and knees. It's so frustrating because logically it feels like it shouldn't be related at all to some sort rheumatological issue but it's hard for me to believe it isn't.
[iinc1qi] (score 1, diepte 1) I haven't been diagnosed with AI yet, but so many symptoms tick the boxes, for over a year. I have recently started getting shin splint like pain too. Hard to know if it's 'in the bone' or in the muscles around it. I have have shin bone pain over the last year that lasted weeks and then went away. This is a bit more 'splinty' though. Sorry to hear you're experiencing it. I guess it could be something else? But I agree it feels all wrapped up in it.
[hjkkr3a] (score -1, diepte 0) I don't believe in seronegative RA so I can't help you

=== THREAD 1w0xhyf ===
SUBREDDIT: r/gout
DATUM: 2026-08-28  SCORE: 30  REACTIES: 35
TITEL: Does anyone experience the gout jumping from place to place on the foot?
POST (source_id=post):
I've been having pain move around the foot literally by day.

One morning it was metatarsals ... the next it was the blade of my foot ... the next it was my second toe ... today it's my Achilles tendon just above my heel.

Dammit.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p6gkg4y] (score 12, diepte 0) Yes, that's how I figured out I had gout, not a sprain.
[p6gm0yy] (score 7, diepte 0) Over the past six years, I have had gout attack both achilles tendons, all ten toes, heels and balls of both feet, both knees, and, during one particularly bad flare, the knuckles of both hands.  It always struck unpredictably and where and how hard varied wildly.  During five years on allopurinol, flares have slowly gotten less severe, and have now (hopefully!) stopped for good.  Last one was a couple of months ago.
[p6gscof] (score 7, diepte 0) Gout is mobile arthritis
[p6gl1np] (score 4, diepte 0) yep that plagued me for years!
[p6gnp7w] (score 3, diepte 0) You on allo? If not, start.

As for moving around, I never really had it shift day by day or anything, but if I had an attack in my right foot, the next attack would be in my left, followed by right again. Attacks never struck twice in a row in the same location.
[p6gp931] (score 3, diepte 0) Took away a month or so of my life, April 2025… it was awful, I even had a pain in my damn elbow. Big toe, ankle, bottom of foot…

Been on Allopurinol 300mg, haven’t had any problems since may 2025.
[p6gran2] (score 3, diepte 0) From ancle to big to overnight
[p6glwhf] (score 2, diepte 0) Mine impacts all of my joints.  I never realized my generalized "arthritis aches" was actually gout creeping up on me over the years, until one morning I woke up with a flaming knife in my foot.  Mine impacted my hands, lower back, right knee, and my feet, right foot being worst.
[p6gpy4h] (score 2, diepte 0) Not yet, only from left toe to right toe. Nice to have something to look forward to!🤣
[p6h701k] (score 2, diepte 0) I'm not a doctor and don't have much of a clue about biology, but I've had gout for 40 odd years, so I've read a bit. My interpretation of a gout flare is a *change* in uric acid levels, not high, not low, it's change.

When your uric acid blood level is high for a while, your body can't process it so ends up storing it as crystals, typically in joints around your body. Consider it like a seesaw, the UA level in the blood is high, so  it slides down in to the joints and can't climb back up the seesaw to get out. I used to be a daily heavy drinker, my seesaw was always tipped one way and I never had a flare (not healthy, it's not a cure, don't try it).

Then your blood UA levels drop, the seesaw tips the other way and those crystals want to slide down, out of the joints, back in to your blood. Technically I think that's like the saturation point typing if you ever made crystals in science class? The worst I've ever had was post surgery, lots of fluids added to the blood diluting the UA... Man that was a bad attack 

However, there's a membrane between the joints and blood, consider it like a bit of your skin, and the crystals need to pass through to gain freedom. Like sweating rock salt... Ouch.

Assuming my analogy is relatively correct biologically, now consider that blood leaving you heart takes about 20 seconds to do a lap of your body and hit your heart again (eat your heart out Lewis Hamilton!). 

In that time frame, the blood in your left foot is little different to your right foot, or knee, or finger, wherever hurts. But the store of crystals, the ones that want to escape? That's probably roughly the same. The membrane between joint and blood may vary... Hence why multiple places are likely to get attacks around the same time.

I'd love a Dr, or maybe my GCSE biology teacher to analyse that, but it feels about right based on my non medical experience.
[p6i6cv3] (score 2, diepte 0) I misread your subject line. 

I thought you were jumping on one foot as a mode of transportation instead of walking:
Wundering if that might cause the flare ups. 

I'm having a good laugh.
[p6jew7p] (score 2, diepte 0) yes and have edema on top of foot near toes too. not sure if related to gout yet.  only 6 months of allo so far.  trying to get ct dect scan.     had mri and ultrasound.  found cyst plantar fascitis and necrosis big toe area...feet swell tge more i walk on them too
[p6kc2q0] (score 2, diepte 0) This week. Pain in all toes, not just the big one. And underneath. Making me think it’s not gout at all.
[p6kn7fl] (score 2, diepte 0) Yes mate, I had an attack about 8 weeks ago.   
Started on the left ankle, went into the top of my foot, then up to my left knee and stuck around for almost 8 weeks in my knee. 

My knee was so bad, writing around in agony in the middle of the night. 

Worst pain of my life. I’m 44
[p6m9c52] (score 2, diepte 0) Sounds about right. uric acid likes extremity joints, kidneys, heart and even eyes. Get your butt to a good Dr preferably a rheumatologist if possible.
[p6p4nv2] (score 2, diepte 0) I have had toes, ankle, Achilles, top of foot, knees, elbow, hands, and shoulder
[p6puiyb] (score 2, diepte 0) I've had it switch from one ankle to the other.  I had thought it was an orthopedic issue, and was seeing a foot surgeon about it, but when I told him it switched ankles, he decided it was a systemic issue and referred me to a rheumatologist.  That's how I found out I had gout.
[p7sj832] (score 2, diepte 0) I was told by my doctor yesterday that gout is essentially everywhere in your body. Gout pain is just that specific area that decided to explode.
[p6gtil9] (score 1, diepte 1) Exactly. The moving pain. I was finally like no way this is plantar fasciitis.
[p6gtu4b] (score 1, diepte 0) Yes, I thought it was my osteoarthritis but it is definitely a flare. Normally starts from the arthritis area on top of my mid foot and when swelling goes down moves to the outside of foot. Usually feels like a badly sprained ankle and achilles pain. Also sometimes get pain like plantar fascitis. Has been better since starting Allo and taking colchicine along with lifestyle changes.
[p6gxjav] (score 1, diepte 0) It can also jump to the opposite foot, though leaving lingering soreness on the first.

Any time it was on a metatarsal, I'd find that it would migrate along the bone throughout the flare.

Being on preventative meds is far preferable to those old days.
[p6h0f6n] (score 1, diepte 0) Yep. Big toe, instep then knee of all places.
[p6h2ql7] (score 1, diepte 0) Mine has moved twice in the last hour! I'm only 6 weeks into allo so I'm going through the tingles. Had a massive flare up last week but my doc gave me 5 days of prednisolone. The flare moved from my achilles right through my foot and peaked right on the ankle bone. I swallowed the first dose of steroids sitting in my car outside the pharmacy 😂
[p6h3fgc] (score 1, diepte 0) When it was really bad and I was starting allo, I’d use a crutch on my left side because my left ankle was flaring up and a couple of days later I was using a crutch on my right side because my right ankle was flaring up. And I could feel the flare move gradually in the foot. Really weird to experience.
[p6h3iro] (score 1, diepte 0) Personally for me when i experience reoccuring gout attacks simultaneously, it tells me that im eating and drinking too much unhealthy things.

Switch diet to low purine, no salt or sugar, cut alcohol and i notice a much speedier recovery. 

All it takes is that one high purine food product to reset the cycle.
[p6h76sl] (score 1, diepte 0) On my case, my left hand: thumb, ring finger and the pinky. At the same time!
[p6hweny] (score 1, diepte 0) What about knee to foot? Or alternate feet?
[p6ic8kd] (score 1, diepte 0) I had 4 attacks of left big toe joint then an attack of the right big toe joint. I do have vague arthritic type feelings and swelling and stiffness randomly in knees knuckles and wrist but not flares like the toes.
[p6inf01] (score 1, diepte 0) Gout can effect any joint in the body but tends to be more prominent in the cooler joints, aka, ends if the extremities. It can be in hips, spine, shoulders, etc but very rarely. 

My usuals are knees and elbows. For some strange reason, sushi only causes it in the feet if I have to much lol.
[p6ipfbr] (score 1, diepte 0) yes. has gone from ball of foot to toe to ankle/foot hinge to achilles area to knee to elbow to top/side of foot
[p6iynsv] (score 1, diepte 0) Had in the right bunion joint, then the right ankle and now the knee.
[p6j5vlf] (score 1, diepte 0) Yup!
[p6jtbc2] (score 1, diepte 0) Yep
[p6jtw8a] (score 1, diepte 0) Yes
[p6k9eso] (score 1, diepte 0) This is my current battle right now. August has been nothing but pain, meds, and crutches
[pbu1gih] (score 1, diepte 1) hope you are back to normal, this is my sept almost at day 14 and outta woods
[p78fp9d] (score 1, diepte 0) Mine has stayed in the same foot so I cannot speak to the day by day thing. The bit worth knowing though is that it does not only pick joints. It settles around tendons too and the Achilles is a common one, which is how people end up being treated for tendonitis or plantar fasciitis for years before anyone says the word gout.
[p9qu6gr] (score 1, diepte 0) Sometimes thats your foot adjusting to how you adjusted to the initial pain. Essentially, you've been walking funky and wearing out all your tendons around your foot as you avoid trying to irritate the actual gouty joint. Slam water, take a day or two off your feet if you can and the pain should centralize to the actual affected joint.
[p6gpfrn] (score 0, diepte 0) Gout always starts with some strenuous activity. That’s the trigger not the root cause. Start allo medicine

