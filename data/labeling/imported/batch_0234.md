# Label-batch batch_0234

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
Schrijf het resultaat naar `batch_0234.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1ff1eh0, 1oyfppm, 1ra2ult, tirczi, yupplw).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ff1eh0 ===
SUBREDDIT: r/Chefit
DATUM: 2024-09-12  SCORE: 6  REACTIES: 47
TITEL: new to the culinary world--best shoes ?
POST (source_id=post):
hi! I'm currently in culinary school and am looking for the best shoes people recommend for working in a kitchen. I love hokas but am open to anything. I deal with feet problems already (I know, I know), so the more cushion the better.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lmr9m8l] (score 14, diepte 0) 30 years in kitchens, Birkenstock only
[lmrafrp] (score 6, diepte 0) I'm Gonna Get roasted for saying crocs... but... crocs. The crocs specifically for work are wider than most shoes, will hold an insole, and I dare you to slip and fall in them, it's impossible. I've fallen in my Birkenstocks a couple times, and yes they are the most comfortable, but only after a week of the most agonizing foot pain you'll ever go through. I also like that I can put my crocs in the washing machine or dishwasher.
[lmrfyjb] (score 5, diepte 2) Unless you are like me and need some ankle support. Clogs messed me up bad. 43 and I have arthritis in my heel.
[lmrbeu7] (score 5, diepte 0) If your feet work with them, the leather Birkenstock clogs are goated. If your feet work with them, danskos are goated. If your legs work with them, redwings are goated. I've used all of the above, and all the shoes for crews, I've used the vans, and I've tried all variations of non-kitchen shoes. I wear Snibs now, and I like them very much. They fit my insoles and they haven't deteriorated, though I'm sure they will some day.

You're gonna have to try some out, it's an important piece of your equipment.
[lmrhfl9] (score 3, diepte 1) 100% agree the young guns in my kitchen make fun of my “holeless crocks” all the time, I swear by them.  Comfortable and long lasting, and my feet and legs don’t hurt at the end of a 14+ hour day
[lmsidh4] (score 3, diepte 4) Boston clogs
[lmr97jm] (score 2, diepte 0) I recently switched to MISE, would not recommend.
[lmr9kyi] (score 2, diepte 0) They can get kind of hot and clunky, but I swear by redwings. The investment is worth it, durable as hell and comfortable for both walking long distances and short steps/pivots on the line. If you need good arch support and have a few hundred to spend, look no further.


Birkenstock kitchen clogs are the classic, and more affordable, but they're kind of an acquired taste. You don't break them in, they break your feet in. Very comfortable for standing and short steps, not so great for walking to/from work.


A lot of people I work with wear blundstones and seem to like them, but I can't personally vouch for them.
[lmv4g9q] (score 2, diepte 3) Crocks
[lmrfexp] (score 2, diepte 1) Your back is going to hate you if it doesn’t already.
[lmrk2v3] (score 2, diepte 2) My knees have volunteered as tribute. (I wear Birkenstocks now)
[lmsi6al] (score 2, diepte 3) What type of Birkenstocks?
[lmsjvld] (score 2, diepte 5) Thanks.
[mpeddku] (score 2, diepte 1) Hoka Bondi is a game changer, I've ran for years and when i saw Hoka made a non slip i ran to it immediately. i am about to purchase my third pair and never looking back.
[lmrr4vn] (score 1, diepte 1) No , I was leaning this way?? Any reason specific?
[lmrs2f3] (score 1, diepte 2) I’ve had them for 4 months now. I do work 13-14 hours a day, mostly on my feet. Stitching coming undone, parts of the material on the front top of the shoe started chipping off. And there is a strange crease that has formed on the right shoe, which is rubbing on my toes. I had to stop wearing them due to this as my toes had red abrasions on them that hurt to the touch. 

I’m going back to shoes for crews clogs. I’ve worn those style the last 10 years and they haven’t failed me. I only ordered the Mise shoes because I felt like switching it up.
[lmrvnuv] (score 1, diepte 3) Thanks for the response! I was curious because of course on their site it’s all 5 stars ⭐️ lol
[ln2i8jc] (score 1, diepte 4) Actually just to give you an update, I reached out to them on social media and they are sending me a new pair. The person mentioned the construction on the new ones are different so we’ll see
[nd28kmg] (score 1, diepte 5) I’m discovering your comments here today and am curious how they’re holding up now? 

Did you stop wearing them? Did you start alternating? Did you give up on them altogether and try to get a refund? If you went for the last option, were they understanding and gave you your refund?
[nd2binw] (score 1, diepte 6) The second pair they sent me had the same issues. 
I didn’t bother asking for a refund. Sucks because I really liked the shoes, but they are not built to last, like at all
[nd6l8eq] (score 1, diepte 7) Thank you much for responding! You just saved me time and money haha

I like the look but am constantly wondering how any shoes hold up over time like perhaps the first 6-8 months so yeah I’ll be avoiding Mise for the next few years until there’s word about them changing production or whatever.

That being said, i still need to be buying a much-needed pair of work shoes for my partner. I was wondering what pair or pairs you went with after?
[nd7o7eg] (score 1, diepte 8) I went back to what I’ve worn the last decade practically, shoes for crews clogs, lol
[lmxja3n] (score 1, diepte 2) I also have mise, and I found their relaxed fit holds up a lot better than the standard. 

I will say I had a similar issue to the person who gave the below review, and they replaced my shoes after just sending a photo. I took it as the risk of purchasing from a company that is so new. 

My second pair held up a lot better than my first. I think part of the stitching problem for me was using my foot to close the ovens on the line.

They definitely have some quality issues, but based on how much they improved my leg and back pain, I still would purchase again.
[lmy2zs7] (score 1, diepte 3) Thanks good to know , I have tears on my L5 disc that somedays makes me want to just scream !!! I’m always looking for a little edge to feel better
[ln5b7d0] (score 1, diepte 4) Ouch! I can only imagine that pain.
[ln68c8m] (score 1, diepte 5) Wouldn’t wish it on my worst enemy…
[lmrvbiz] (score 1, diepte 1) I returned mine, they were just too tight even at larger sizes
[lmrfcij] (score 1, diepte 1) This. Only birks.
[lmrrxof] (score 1, diepte 2) What the fuck are they wearing?
[lmwp5dt] (score 1, diepte 1) Seconded. Birkenstock tokyos best shoe I’ve had. Wear-in period blows but after that they’re perfect.
[lmra33h] (score 1, diepte 0) Just add some insoles to any shoe you pick and wear compression socks. My wife put me on them since she’s a nurse and it definitely helps
[lmrsgc7] (score 1, diepte 2) These are the ones that I used when I had crocs.
[lms3il8] (score 1, diepte 1) Wore no insole crocs for a decade, foot damage now. :((((
[lmraoab] (score 1, diepte 0) The Birkenstock Boston EVA clogs are a more affordable option if you’re on a budget. They’re incredibly comfortable, easy to clean, and you don’t need to break them in
[lmrbbbd] (score 1, diepte 0) The Birkenstock Boston EVA clogs are a more affordable option if you’re on a budget. They’re incredibly comfortable, easy to clean, and you don’t need to break them in. They look just as good as the leather version.
[lmrc8rc] (score 1, diepte 0) The michelin ones from chaud devant for me. Theyre expensive and honestly dont last that long, but best shoes ive ever had.
[lmrerxm] (score 1, diepte 0) No shoes. I worked in a two Michelin star restaurant where the head chef would walk around barefoot. When I went in to ask for a job he was sitting with his feet up on the dining room table. Truly terrifying guy
[lmrf4d8] (score 1, diepte 0) I love the Skechers work, the more expensive the better.
[lmrgodj] (score 1, diepte 0) Hoka Bondi SR
[lmrl0vc] (score 1, diepte 1) I didn't know these existed. I've got hoka runners and I'm sure these are amazing. I don't know if I can dish out $175 on work shoes though.
[lms03t2] (score 1, diepte 2) Not as cushiony as the dedicated running shoe version. They're somewhere in between a light hiking boot and a trail running sneaker. Other than being supportive and comfortable, the oil resistant soles are outstanding.

Even though I start my day with the Hokas, I end them with my Birkenstocks.


I start off with the Hokas and end my day with Birkenstocks.
[mphnt7b] (score 1, diepte 2) Wonderful! 

Had to replace the insoles with Spenco's Ground Control. Medium arches. Now that's a gamechanger. They're a Goldilocks. Not too plush, not too hard and just the right amount of arch support.
[lmrgse4] (score 1, diepte 0) I swear by gardening shoes. Basically non skid plastic slip ons. Cheap as fuck, like £7 tops, super comfy and wide enough for the inevitable been on my feet for 14 hours spread. They even come in a winter version with a snap on fluffy interior cushion.
[lmri6sk] (score 1, diepte 0) I will also say Crocs bistro. They are inexpensive, lightweight, durable and easy to clean. People could argue forever over this but it's going to be whatever works best for you. I would start with Crocs bistro because they are inexpensive and reliable.
[lmrkeey] (score 1, diepte 0) Dansko Karl's for life.
[lmrm6x0] (score 1, diepte 0) Birk Tokio
[lmrrb8t] (score 1, diepte 0) I were lems court grips . I do all zero drop , wide toe, barefoot style shoes . They have just a small cork bed with minimal insole .
[lmrsrq5] (score 1, diepte 0) I highly recommend merino socks
They help wick away the sweat and keep your feet happy (and not smelly)
[lmrwb2n] (score 1, diepte 0) I've been birkenstock for maybe 15 years but just switched to sketchers for work and love them. I've replaced the insoles once already but the actual shoes are holding up fine. 

The leather birkis got damaged and started peeling too fast from everyday work and the rubber ones slowly became uncomfortable as time passed on for me.
[lms9u2f] (score 1, diepte 0) I am a merrell work jungle moc guy.  Like any other use you need to try them on. Most recs in here last a long time but it doesnt mean they feel good on your feet
[lmsaa8x] (score 1, diepte 0) Sika footwear was the best for me in my years in the kitchen
[lmscavi] (score 1, diepte 0) Crocs all the way. I've used all kinds of shoes in 35+ years in kitchens. They are life savers.
[lmsdsov] (score 1, diepte 0) Rocked the birks for years until i rolled my ankle really bad now my suggestion is the most comfortable boots in your price range. My feet have been very happy in dr. Martens
[lmsf1fd] (score 1, diepte 0) dansko professional clog for sure
[lmvafrg] (score 1, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

https://www.reddit.com/r/Chefit/s/DB0kHdKUdU

https://www.reddit.com/r/Chefit/s/bXzm89wFCA

https://www.reddit.com/r/Chefit/s/8x7OZ49wg0

https://www.reddit.com/r/Chefit/s/N7PgSDyX8M

https://www.reddit.com/r/Chefit/s/QrbqQe0Vug

https://www.reddit.com/r/Chefit/s/QyalflDH1v

https://www.reddit.com/r/Chefit/s/9vl8XcakBB

https://www.reddit.com/r/Chefit/s/DQVeE7ICon

https://www.reddit.com/r/Chefit/s/duaAnJE5Fx

https://www.reddit.com/r/Chefit/s/pqAR9Sv6T5

https://www.reddit.com/r/Chefit/s/TyWnn2VeZa

https://www.reddit.com/r/Chefit/s/YcxAkXmfKm

https://www.reddit.com/r/Chefit/s/zIdyJoIPwO

https://www.reddit.com/r/Chefit/s/2tnpLCsYfJ

https://www.reddit.com/r/Chefit/s/gcrw9mMXVO

https://www.reddit.com/r/Chefit/s/0WHXaBpxdK

https://www.reddit.com/r/Chefit/s/GRDIppJjox

https://www.reddit.com/r/Chefit/s/8S2ACejsBH

https://www.reddit.com/r/Chefit/s/tWtr1IryC0

https://www.reddit.com/r/Chefit/s/AGOuNbWgxo

https://www.reddit.com/r/Chefit/s/60IvZexMks
[lmvclve] (score 1, diepte 0) You guys have got to try the Keen Utility Nonslips. I’ve tried most brands out there and these are by far the best for my feet. I will never go back
[lmx2n8w] (score 1, diepte 0) I have....large feet.
I have been wearing shoes for crews since the 90s.
Not all models are winners, but I do like the soft toed boots.
It's hard for me to find shoes over 15us men.
Shoes for crews usually gives me choices.
I have basically tried every model they offer in my size that isn't steel, or composite toe, as these tend to run way to narrow at the toe cap.
I always add aftermarket insoles, but for the basic footwear, they aren't bad.
I have had boots last me 1.5 to 2years before they aren't waterproof anymore. 
I haven't found a more reliable product "that works for me".
Every time I try something else, I'm usually ordering a new shoes for crews pair within a week.
[lmrsbew] (score 0, diepte 1) I've got the Crocs with the built-in foam insole


https://www.crocs.ca/bistro-pro-literide-work-clog/205669,en_CA,pd.html



Are you using the normal Bistro version?

=== THREAD 1oyfppm ===
SUBREDDIT: r/Chefit
DATUM: 2025-11-16  SCORE: 19  REACTIES: 47
TITEL: Multiple shoes for multiple kitchens?
POST (source_id=post):
What shoes is everyone wearing?? (That you actually like!) A year ago I got Super Birkis for my birthday and they’ve bit the dust already. They basically broke in half and I knew it was only a matter of time before I needed to get new shoes. The thing is, I am working in 2 different kitchens with about 3 different roles. In K1 (kitchen one) some days I’m on the line and I am walking back and forth around 30-40 feet consistently throughout the day and I’m squatting to pick stuff up or look under/inside the lowboys (that’s what killed my Birkis).  Other days I’m on prep and I only have to walk a lot AFTER my break, I am able to go home since I live right next to work and change shoes after my lunch break. 
In K2 (kitchen 2) I’m more so glued to a 4x8 foot area. So minimal walking, way more standing than K1. 
What would y’all recommend? I work K1 4 days a week with 3 days in a row, and I work K2 the other 3 days of the week. I ideally want 3 pairs of shoes to just rotate in general but I won’t complain about getting 2 pairs at minimum. I heard crocs were comfy but they’re not as reliable, and I honestly am considering getting Super Birkis again just for K2 but if there’s better, then I’d rather get better.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[np44unc] (score 7, diepte 0) I work through an agency so I get sent up to at least 3 locations per week. 

Early on when I started I was so broke I only owned a pair of Shoesforcrews Freelance 2 or something. It was 70 quid. 

I averaged around 20,000 steps a day. 5-6 days a week. I'm in year two now and still using the same pair. Soles are worn down but soles are replaceable.
[np4is4h] (score 5, diepte 0) Birkenstock Tokio supergrip, are good for just about everything. I’ve had mine for over a year and they’re still brand new. I may never wear another shoe in the kitchen.
[np4mxwh] (score 4, diepte 0) This question gets asked a ton so search this sub. 

Also, I wear Red Wings boots. Not cheap at about $300. But inside the Red Wing store they take a 3d image of your foot and also a 2d scan of the pressure points in your stride. Then use that to guide you towards the best boot and insole for you. My feet have never felt better after a long day and I’ve been in the industry over 20 years.
[np5kajx] (score 4, diepte 0) 28 years in the industry. Plantar Fasciitis in both feet.  I found a company called KURU. Their kitchen shoe The Kivi saved me. Hands down the most comfortable shoes I have ever worn. I basically only wear this brand now. Inside of work and out. The Kivi kitchen shoe is $169.  Spend the money for nice shoes and take care of your feet or I promise you will regret it.
[np4dqbq] (score 3, diepte 0) My work is much more K1 generally, and I wear Hoka Bondi Sr for that life. When I know I’m doing more of a K2 day, I wear a super birki. For me, I find it no good for the crazy moving about day you describe, but WAY better for the standing in one location day.
[np4eiuk] (score 3, diepte 0) Hoka Bondi SR are the most comfy and durable ones I’ve found so far. 

Definitely pricy and look stupid, but the sole is mega thick which is nice for standing, and they are  ergonomically designed for walking. 

All leather and solid construction, and the non slip tread has held up incredibly well, like pretty much barely worn off, and I wear them inside and outside the kitchen full time. Also the material itself is super slip resistant to oil etc. 

They’ve lasted just over year, the sole is starting to split from the top, but still holding together lol.
[np562p4] (score 3, diepte 1) I want to invest in a pair but multiple people have said they are cooked 4 months in after regular use
[np5bug2] (score 3, diepte 0) Took me 2 weeks to break them in. My feet were miserable those 2 weeks . But dude I’m rocking croc bistros and love them .
[np5td7g] (score 3, diepte 1) Croc bistros 4 years, lightning design is faded but I finally realized I can put Dr. Scholes in them so they stop tearing up the heels of my socks.
[np5zhw9] (score 3, diepte 0) Dansko Clogs
[np5yah2] (score 2, diepte 1 OP) I’ll check them out! I did see the freestyle set. I think maybe that’s what you’re talking about? I walk just as much at K1 so I may get those as my mix In pair just so I don’t wear them out so fast!
[np5ylpk] (score 2, diepte 1 OP) Oh I hate the look, but I LOVE my Hokas so much, I was literally telling my coworker that I would pay to get Hokas as kitchen shoes and I’m sure they’re phenomenal but man are they an eyesore 😭
I want super Birkis for K2 or the Tokio!
[np6cxsa] (score 2, diepte 2) Oh indeed they are hideous to look at! 😬
[np5dhq7] (score 2, diepte 2) I'm almost at 2 years in mine. Work km in a place where I never stop moving averaging 10hr shifts. I only wear them at work. They are not cute but they are the most comfortable kitchen shoes ive ever owned.
[np74why] (score 2, diepte 4) When I tried them on I initially went with the new balance ones (also comfy) that were like $80 cheaper, but didnt even wear them once before I returned then for the hokas. Totally worth the price for me.
[np5fsrv] (score 2, diepte 2) Made by a running shoe company, makes sense. The amount that most cooks walks in a Day is prob equal to about 500 miles in 4 months the usual life of a running shoes.
[np4owgg] (score 2, diepte 1) It does. 
It saddens me every time someone says their birki’s snapped in half. They were my favourite for so long until the quality went to shit. 
I’m gonna look into redwing for my next purchase.
[np5pruu] (score 2, diepte 1) And this friends, is why we search before we ask. Is there a shoes flair in the sub? Maybe there oughta be.
[np5zggx] (score 2, diepte 1 OP) My coworker wears croc bistros! I want them for K1 slow days, I wear croc slides to and from work now and I cannot wait to walk to and from my car solely so I can have them on lmao
[np5hez4] (score 2, diepte 0) Merrel Jungle Moc Pro is super legit. Can wear them to work out between kitchen shifts.
[np5hulo] (score 2, diepte 0) Shoes for crews new balance sneakers (2pairs) and 1 set of clogs (sfc) all with nice insoles. I change through the day.
[np5y1lr] (score 2, diepte 1 OP) I’ll definitely look into them! I’ve never heard of KURU but they look similar to the pair I used to have when I first started cooking!
[np7qipt] (score 2, diepte 0) I switched to boots and never looked back. Currently loving my Thorogoods
[nprlh23] (score 1, diepte 2) The hokas are the worst things for your feet you could ever wear lol
[np714o3] (score 1, diepte 3) I tried them on at a shoe store locally, I liked the way they felt on feet perhaps I’ll reconsider. Currently in birki/sketchers work shoe I burn the sketchers every 6 months and get commercial discount so only cost like 55 a pair
[np6g2mx] (score 1, diepte 2) I had no damage after a year of use. Held up better than the last couple brands I tried. I will say for the price point I expected even better, but definitely still solid. 

I also hate slip ins, so if you don’t mind danskos or berkis those might be a better option for the price. But best most durable lace up I’ve found so far.
[np5yz8g] (score 1, diepte 1 OP) I feel like these and crocs are best fit for K1, hokas are super comfortable and I used to wear some just to walk to and from work and then swap to Birkis when I got there, the Birkis were outlived by the hokas, so I’m definitely considering it, but they could have a better look to them, I most definitely will not be complaining the moment I put that shoe on though!
[np6gtyj] (score 1, diepte 2) Just make sure you get the Bondi SR, it’s the only slip resistant model hoka has!
[nprm9z8] (score 1, diepte 2) Ok tell that to my feet that don’t hurt since wearing them?
[npeklid] (score 1, diepte 2) the birkenstock pros are better than super birki
[np7qwxf] (score 1, diepte 1) How are your soles holding up? I love mine but the soles wore down in record timing. Ive had them for 1 1/2 years and the soles started wearing down really fast, I got maybe 6 months of non slip out of them
[npa48m2] (score 1, diepte 2) I got about 2 years before I got a crack in the non-slip part.
[npbpw01] (score 1, diepte 2) The soles are still solid as a rock and I’m not a small guy. Actually kinda impressed.
[np5zc0b] (score 1, diepte 1 OP) There’s a Red Wing store not far from me, I had no idea they did all of that! I was only considering them for repairing the cork in my Birkis lol but it’s beyond repair so I may just go in for a consultation! I shred my socks so often that I started investing in wool socks so maybe they can help me out!
[np7yx5p] (score 1, diepte 2) Red Wing Boys are a game changer for me. I’m going on 43 and have been in the industry since I was 15. I’ve worn all the brands, all the styles. These boots are simply designed to be worn and stood in all day. I went with safety toes as well. Couldn’t be happier.
[np5257z] (score 1, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

https://www.reddit.com/r/Chefit/s/DB0kHdKUdU

https://www.reddit.com/r/Chefit/s/bXzm89wFCA

https://www.reddit.com/r/Chefit/s/8x7OZ49wg0

https://www.reddit.com/r/Chefit/s/N7PgSDyX8M

https://www.reddit.com/r/Chefit/s/QrbqQe0Vug

https://www.reddit.com/r/Chefit/s/QyalflDH1v

https://www.reddit.com/r/Chefit/s/9vl8XcakBB

https://www.reddit.com/r/Chefit/s/DQVeE7ICon

https://www.reddit.com/r/Chefit/s/duaAnJE5Fx

https://www.reddit.com/r/Chefit/s/pqAR9Sv6T5

https://www.reddit.com/r/Chefit/s/TyWnn2VeZa

https://www.reddit.com/r/Chefit/s/YcxAkXmfKm

https://www.reddit.com/r/Chefit/s/zIdyJoIPwO

https://www.reddit.com/r/Chefit/s/2tnpLCsYfJ

https://www.reddit.com/r/Chefit/s/gcrw9mMXVO

https://www.reddit.com/r/Chefit/s/0WHXaBpxdK

https://www.reddit.com/r/Chefit/s/GRDIppJjox

https://www.reddit.com/r/Chefit/s/8S2ACejsBH

https://www.reddit.com/r/Chefit/s/tWtr1IryC0

https://www.reddit.com/r/Chefit/s/AGOuNbWgxo

https://www.reddit.com/r/Chefit/s/60IvZexMks

https://www.reddit.com/r/Chefit/s/Nf0KbY7TGQ

https://www.reddit.com/r/Chefit/s/vB3nplsFhs

https://www.reddit.com/r/Chefit/s/SJ6wLgd9Tt

https://www.reddit.com/r/Chefit/s/L23cxI1rzk

https://www.reddit.com/r/Chefit/s/3B1Rx1hEQV

https://www.reddit.com/r/Chefit/s/DqT0AbcjwN

https://www.reddit.com/r/Chefit/s/nVw6RAmIfe

https://www.reddit.com/r/Chefit/s/nkcipYwlqj

https://www.reddit.com/r/Chefit/s/wRnjJb8tLK

https://www.reddit.com/r/Chefit/s/UJKU4wFJUF

https://www.reddit.com/r/Chefit/s/8pIvthyv5z

https://www.reddit.com/r/Chefit/s/pQEE305fps

https://www.reddit.com/r/Chefit/s/yFCzIZk5xs

https://www.reddit.com/r/Chefit/s/6fRX2ijIQE

https://www.reddit.com/r/Chefit/s/JZ3wuYznUn
[np6wcag] (score 1, diepte 2) Yeah man to be fair I work at a fancy rehab where I’m solo cheffin. And at a small bistro doing brunch on the weekends , so I’m not doing a whole lot of messy frying or a lot of spinning on a pivot in a rush. So can’t give too many opinions on how they’d feel in chaotic kitchens .
[np5zkm3] (score 1, diepte 1 OP) I love Merrel as a brand, the boots have done amazing over the years, I never considered them for kitchens! Have you tried Solomon’s ??
[npd3w2q] (score 1, diepte 2) I wear Solomon for shoes for hiking. The Merrel Moc Pro is full nonslip and pretty damned bulletproof. Great for kitchen if that is your occupation (chef or doctor).
[np5ztgs] (score 1, diepte 1 OP) I was hoping new balance or asics had shoes for kitchen people, I’m glad to know new balance does! They’re great walking shoes for me when I’m not wearing my Hokas so I’ll definitely check them out!
[nprlf00] (score 1, diepte 1) People need to work on their feet lmao
[np68191] (score 1, diepte 0) I alternate between New Balance Arishii, which are available on shoes for crews, and crocs.
[np6abr5] (score 1, diepte 0) Merrill jungle moc nonslip sole
[np6d39v] (score 1, diepte 0) I thought this was a running sub post for a sec. In running its very common to rotate through shoes to keep both your shoes and legs fresher for longer, so i wouldn't see why that same concept couldnt apply
[np6dh32] (score 1, diepte 0) You also should try the “Slavic” style squat, so flat footed, will also help
[np6kldw] (score 1, diepte 0) Try the Birkenstock super grips. Had them for 3 years now and they're still in great condition considering I do a lot of running around and squatting. They're made of cork and leather so I highly doubt they will break or snap in half
[np6mxou] (score 1, diepte 0) Croc Bistros saved my back. I adore those shoes
[np75ru8] (score 1, diepte 0) I’ve been wearing armadillo clogs for about a year now. Super comfortable. Find them on Amazon for about $50 USD. 

Don’t order from the brand website as I believe they come from china and will take a month or so to arrive.
[np7etv5] (score 1, diepte 0) After 14 years in kitchens I fell in love with abeba medical shoes. They do incredibly comfy, 1 year lasting shoes that are non slip and a little cloud on your foot. Around 50-80$ a pop
[np8kcvr] (score 1, diepte 0) I work about 65-70 hours a week and the Birkenstock super grip are super comfortable but did not handle the hours. Straps broke, both heel and front strap
[npq78jr] (score 1, diepte 0) For standing a Canadian brand sika clog with birch wood soles 
Recovery standing and moving stand+
Both have lasted over 3 yrs of 50hr plus weeks
[nprlc20] (score 1, diepte 0) Xero prio all day sr is the only shoe out there that won't fuck your feet while you work all day
[nprljdm] (score 0, diepte 1) Thicker sole are horrible for your feet. Extra cushions = the opposite of what you need
[np5z2fj] (score -1, diepte 1 OP) I wanted those originally but I was gifted super Birkis instead, maybe it’s time to make the swap!

=== THREAD 1ra2ult ===
SUBREDDIT: r/retailhell
DATUM: 2026-02-20  SCORE: 21  REACTIES: 47
TITEL: what are good shoes for standing behind a register all day. my feet are killing me!!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o6guwb0] (score 17, diepte 0) I have skechers and insoles and try to stand right but here's what no one will tell you: this job is inherently inhumane. It was designed for maximum miserability. You WILL hurt standing for 8+ hours a day, even if you're standing on fuckin clouds. Walk around. When I work in our "kitchen" I hurt a bit less cuz I'm always on the move, when you're standing you're able to focus on it more
[o6gsqt1] (score 16, diepte 0) hoka’s
[o6gwcxr] (score 16, diepte 0) Get 2-3 pairs of decent shoes and swap them out each day.
[o6gq3d1] (score 11, diepte 0) Sketchersss
[o6hjvko] (score 10, diepte 0) Hoka
[o6h81u2] (score 6, diepte 1) Seriously, that helps. Even if they're the same model, your feet will thank you for letting the shoes rest between use.
[o6ha7bq] (score 6, diepte 1) You can also just swap out insole sets. I have to do this with my steel toes since having more than one set would be over $600 lol
[o6gzadf] (score 6, diepte 0) Hokas. Worth every penny
[o6gxgpn] (score 5, diepte 2) I like the Brooks Ghost. I think those still come in black.
[o6gv410] (score 5, diepte 0) Ones that work fir you. Everyone can suggest the brands that work fir them but you need what works for you. Go to a running store and get help with shoes. Try on all the brands. Good luck.
[o6grfbh] (score 3, diepte 0) Brooks.
[o6gv2gs] (score 3, diepte 1) I have just purchased Brooks Glycerin but they aren’t in black.

Sketchers are the worst they have no real cushioning.

Try shoes for crews or anything with an air pillow to absorb the shock.
[o6gtbu4] (score 3, diepte 0) I have the Brooks Adrenaline GTS 25 and I love them.  They are comfortable both behind the register and stocking a clothing department, my week is split between the 2.  Somehow they are supportive, stabilizing, and a bit squishy in the heel.  They feel firm where needed and soft where needed.  I will say they are expensive, way more than I normally would have paid for sneakers.  They have been worth the investment so far.
[o6gtgeb] (score 3, diepte 0) Sketchers but you can also get foam insoles for your shoes if that is cheaper. Just be careful if you get gel insoles though they will just "melt" into your shoe.
[o6h72h8] (score 3, diepte 0) Hoka tennies are fantastic!
[o6hizf2] (score 3, diepte 0) I swear by Merrell’s.
[o6hlvtl] (score 3, diepte 0) A good pair of athletic shoes or work shoes are what you need. The thing is, everyone's feet are different so there's no one perfect brand, you have to figure out what works best for you. I went to an athletic shoe store and they did a test where I walked on a pressure sensitive mat that tracked how I walked, and they suggested shoes based on that data. For me personally it was NewBalance, and it fixed a lot of issues I had with my feet, and I'm able to stand and walk for 8 hours without an issue.
[o6hr3t6] (score 3, diepte 0) Brooks Glycerins or Hoka Clifton
[o6ilm96] (score 3, diepte 0) Go on eBay and see if you can buy SAS shoes at a decent price. They are hand stitched leather and are good for bad knees.
[o6nu6os] (score 3, diepte 1) Contributions that are disrespectful or degrading towards retail workers are not welcome in this community. We have a very low tolerance for this rule being broken. Very easy to get perma-banned violating this.
[o6hd2al] (score 2, diepte 1) +1 on sketchers, or a decent pair of walking boots
[o6hwdcj] (score 2, diepte 2) Solid advice as well! Everyone had to do what works best for them.
[o6h71ya] (score 2, diepte 0) Honestly, start by seeing a Podiatrist. They’ll look at your feet and see how you stand. They’ll offer shoe options that you can look into. The options will probably be on the expensive side, but it’ll be worth every penny. They’ll probably throw things at you like, motion control shoes or neutral etc…Take that knowledge and go to a good shoe store, like Road Runner sports or Fleet Feet or A runners mind. I wish you the best of luck!
[o6h8sch] (score 2, diepte 0) Dansko! Nurses wear them!
[o6hlscj] (score 2, diepte 0) Keen, Birkenstocks, Duckfeet.
[o6hm6kb] (score 2, diepte 0) San Antonio Shoes. Or SAS. You see all the older croud wearing them. That's the only shoe brand I will spend money on when it comes to casual shoes. They're so soft, they feel like you have pillows wrapped around your feet. Seriously!
[o6hoiuw] (score 2, diepte 0) Also, compression socks. Sounds weird but I started using them and my feet hurt so much less.
[o6i4gql] (score 2, diepte 1) It's like a low-key flexible foot brace.

Also stretching helps
[o6h7jy1] (score 1, diepte 3) Brooks have other shoes that come in all black, sometimes. Seems like color options change every couple of years on their shoes. One year I was able to get the Beast in all black. But a couple years later, it wasn’t available. Same with the Addiction.
[o6idz4u] (score 1, diepte 2) Hi hi.  I sell women’s shoes.  I am very very pro-Brooks. Both Brooks and Hokas are * *great* for what you described. (If are heavier (150+), hoka suggested. ).  Sketchers are an okay “simple” shoe. They are affordable and good, yet offer limited benefits. Also, I hear good things about On Cloud, but have no experience wearing them. I work retail and am on my feet all shift. I do understand.
[o6gupdd] (score 1, diepte 0) I wear catapillar boots with inserts , also dockers with inserts. Long as you have a decent fitting insert your shoes should be manageable
[o6kfxpe] (score 1, diepte 1) Add gel insoles.
[o6h1q8u] (score 1, diepte 0) On clouds
[o6h8woj] (score 1, diepte 0) The "good" shoes are the ones that work with your own unique feet and biomechanics.  That might be something completely different from anyone you work with-- I know so many people who swear by sketchers but they're cripplingly painful for me.  

Btw don't forget the socks!! Well-fitting socks with some thickness on the sole and no seams in irritating places really help!
[o6hc0cf] (score 1, diepte 0) I use Thorogood work boots, the GenFlex2. They cost around $150 but I've had my pair for two years and I'm only just thinking about replacing them because of some scratches I've got in the big toe knuckle area.
[o6hijoz] (score 1, diepte 0) New Balance 860. Most comfy shoe I’ve ever owned.
[o6hq1ox] (score 1, diepte 0) Work boots with two gel insoles and an arch support insole. That's what I do on job sites. There is a lot of standing around.
[o6hsu8h] (score 1, diepte 0) The best advice I got concerning work shoes was to get at least two (and preferably three if you can afford it) pairs of work shoes.  The reason given was that the soles inside the shoes need time to decompress, so rotate the pairs of shoes you wear.  If you keep wearing the same pair continuously, you'll flatten the soles into pancakes.
[o6i0wls] (score 1, diepte 0) I got two pairs of Hokas and switch between them. My feet feel so much better at the end of my shifts now.
[o6ixhy5] (score 1, diepte 0) I get Sketchers service worker shoes and a pair of plantar fasciitis insoles. Need to go for the prescription insoles now I think.
[o6j1dqi] (score 1, diepte 0) Mephistos.  Expensive but worth it.

Sofft office style pumps.

Dansko Mary James.
[o6jjn3s] (score 1, diepte 0) I wear Pumas. Make sure you take your 15's and put your feet up if you can. Planter's Faciitis really sucks!
[o6jun0t] (score 1, diepte 0) When I'm on my feet all day, I like my safety shoes. Steel toe and shank oxfords with good support. Also really helps me when I bang my big feet on things or people walk/trip over them. I also love being able to just step on anything. A little heavy, but great to walk in and safety shoes have great grip even on uneven ground.
[o6kknml] (score 1, diepte 0) I like Dansko Eco clogs
[o6lcqrz] (score 1, diepte 0) My chiropractor (who adjusts my feet too, hallelujah) recommended Asics to me. I was wearing Sketchers Slip-Ins & they were terrible for me. She showed me how flimsy they were by being able to fold them in half. Basically, if you cannot fold the shoe in half & it has a good thick sole, they’re better for your feet.
[o6rrdu0] (score 1, diepte 0) Ecco.
[o6u8i1p] (score 1, diepte 0) Work crocs. Yes they're not pretty, but they absolutely saved my feet when I had to not only stand on my feet on hard store floors all day but then walk miles home every night.
[oc98h3s] (score 1, diepte 0) Sneakers. Get them in black and pretend you are in dress shoes!
[o6h897r] (score 0, diepte 1) I’ll also add on, if at all possible try and avoid getting orthotics (the podiatrist might recommend them). Some insurances won’t cover them and they aren’t cheap. Try to get a good shoe that’ll work for you.
[o6j7sov] (score 0, diepte 0) A pair of 'Get over it'...you choose to take the job. El oh elle, had to get that one off my chest, sorry.

=== THREAD tirczi ===
SUBREDDIT: r/Target
DATUM: 2022-03-20  SCORE: 130  REACTIES: 47
TITEL: Can I just brag about my pick productivity for a minute? (My feet hurt)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i1fogku] (score 46, diepte 0) nah 125 is crazy how the hell u do that
[i1folnn] (score 35, diepte 1 OP) Vroom vroom motherfuckers
[i1fpkzw] (score 29, diepte 1) Pure luck. Also pickup orders tend to have multiple duplicates plus less clothing items
[i1fwoou] (score 17, diepte 1) Start by not following the assigned path for your OPU. Ours always takes you back to the same areas of the store later on. If you optimize your path in each order you can double your pull speed.
[i1gb7f9] (score 15, diepte 2 OP) This! Looking ahead and choosing your own path saves so much time
[i1fzdut] (score 10, diepte 2) Fast as fuck boiiiii
[i1fw887] (score 10, diepte 1 OP) I feel like ship is harder to get good rates because you have more clothing and it’s all like… 0 on the floor 1 on hand delivered three months ago, no RFID
[i1gagmy] (score 8, diepte 0) Is this with the new stowing in place? Ours starts Tuesday and wondering what the expected productivity will be now.
[i1h0bap] (score 7, diepte 3) Working in a store that is adequately staffing all departments also makes product be where it says it is too, otherwise you get inf% like [these garbo numbers](http://imgur.com/a/BJ1eh6T)
[i1gaw8a] (score 7, diepte 1 OP) Yeah this is with the new my day put to hold.
[i1h0onu] (score 6, diepte 4 OP) I mean I’m regularly digging through palettes and playing needle in the repackstack, our grocery and style teams are suuuper understaffed
[i1g4096] (score 6, diepte 0) Also pick prod as seen a huge increase because they no longer time you as you stow orders.
[i1h1mwz] (score 5, diepte 5) Im amazed your inf is so low. Stuff at my store goes into a black hole until the next holiday rolls around, we "found" a pallet of christmas stuff that went un-noticed in a container out back, around valentines day.
[i1gwiki] (score 5, diepte 1 OP) I could never do this good on ship, all the clothing
[i1gw21m] (score 5, diepte 2) Holy shit really? What were your guys' average numbers before?
[i1gwctf] (score 5, diepte 3 OP) My average has been 100-112 but our goal is 80 and our pacesetter is usually at 92
[i1gqsjv] (score 5, diepte 1 OP) Our inventory sucks, I just have a photographic memory so I’m really foot at knowing I saw that one thing on the bottom shelf next to that other thing in the fitting room.
[i1ha6h6] (score 4, diepte 5) Yea, my store is one of those nightmare ones, on nights when freight comes in but no one is sceduled in freight, they unload as many pallets from the truck as possible into any of the 7 shipping containers outside the back of my store. Only ETLs have keys to the padlocks, and at any given moment there is only one or maybe two ETLs working, so its pretty much a waiting game for the chance to find something in them. Its at the point where the SD decided we wont open the containers unless its over $100 for the single dpci needed. Ironically the u boats contain product going back a week right now. Ill have to take pictures, but we just have u boats that live on the floor, and the intersection of seasonal and market has been lined with pallets of style and stationary for the last month or so.
[i1h1vjg] (score 3, diepte 6 OP) I work really hard to find stuff, most of my INFs are vendor items like bread, ransom one on hand clothing, or seasonal candy since we only ever have 3000 or exactly two eaches of that stuff.
[i1gwery] (score 3, diepte 1 OP) Thanks! I’m pretty proud of it
[i1g4wo0] (score 3, diepte 0) I thought this was ship for a second. About shit my pants. Our store is so bad rn
[i1ipdo0] (score 3, diepte 2) I am sorry, my title just changed from seasonal to regular.... I average between 60-75. What do you mean by putting my day to hold?
[i1gb4kp] (score 3, diepte 1 OP) I’m a 6am person, and I do my best!
[i1gp6ga] (score 3, diepte 0) Ended the day with 113 today but was called in for SFS so my numbers are based off my first and only batch lol
[i1gqeoo] (score 3, diepte 0) Only one of our overnight girls does numbers like this lol. 2% inf is insane tho, your inventory must be amazing
[i1gqytc] (score 3, diepte 0) I don’t even know how you do that. Mainly cuz I take a bit long at bagging everything up
[i1gr3w2] (score 3, diepte 1 OP) Bagging no longer counts against your pick rate, buuut I had a solid 100-112 uph before the new pack system launched anyway.
[i1gri5v] (score 3, diepte 2) Oh we still haven’t gotten the new system.
Do you run while doing it? Honestly that’s godlike numbers, wish I could clone you and have you at my store. Good job!!!!
[i1h8935] (score 2, diepte 4) INFs, when properly searched for, shouldn't impact your numbers that much. It's a matter of knowing where to look using all your data. If the item came in 3 days ago, you're not gonna check that day's u boats, you know?
[i1fyvye] (score 2, diepte 0) That’s awesome nice job m8
[i1iru18] (score 2, diepte 3 OP) Instead of bagging items and putting them to hold locations in the epick app, they’re changing it so that like ship from store, you can pick a cart and leave it for someone else to prep and put to hold. The new put to hold function is in the my day app instead of epick like it used to be.
[i1isa6b] (score 2, diepte 4) Owww ok I get it. Thank you!
[i1iscrk] (score 2, diepte 5 OP) You’re welcome! I’m happy to answer questions and make it easier for others :)
[i1gb0h2] (score 2, diepte 0) we have an 5am person who regularly pulls these numbers, i always feel for them. good job bud!!
[i1grnuo] (score 2, diepte 3 OP) I don’t run but I definitely power walk! My phone says I average 3-3.6mph walk speed when I’m at work.
[i1h7z3j] (score 2, diepte 0) Damn. I’m a 4am person but apparently you slow as shit compared to this.
[i1hs6fj] (score 2, diepte 0) My highest has only been like a 75%🧍🏻‍♂️
[i1ije0d] (score 2, diepte 0) how do you do this?? i have a photographic memory like you said you did in the comments, but i can only get up to like 75. luckily my INF's are really low compared to others. but i cannot comprehend how you do it. the other day my TL was doing 210 and my head exploded.
[i1irbvq] (score 2, diepte 0) That's pretty great. I had a shift once where I scanned into a batch of 72 and when I was done I had a pick of 171. 

High pick rates are so satisfying. Good job.
[i1irzct] (score 2, diepte 1 OP) Thank you. I was really proud of this, not because I’m making target money or whatever, but because I view this job like a giant paid game of scavenger hunt. It keeps me engaged and entertained, and I push myself to improve just for the satisfaction of it. The paid workout is pretty great too.
[i1ja2l8] (score 2, diepte 0) I know you want to be proud, but setting high numbers in Target’s eyes only means they can raise the goal. You are screwing yourself in the long run. Slow down. You aren’t young forever. Eventually they will set a standard you cant meet and then it is hello corrective action.
[i1le1tp] (score 2, diepte 0) God damn, I feel good about picking 400-450 daily and you're out here with over 500, that's wild
[i1ja7di] (score 1, diepte 6) Sounds like Salem NH 😂
[i1yx3qs] (score 1, diepte 2) i feel like this is so obvious yet i’m blowing the minds of people who have been there longer than me when i tell them i jump around my order of items every batch
[i1iror3] (score 1, diepte 1 OP) Go fast, skim through the pick list when you start a batch and mentally plan a more logical route with less zig zag, and have a resting bitch face and mask so people don’t ask you questions even if you acknowledge them. Plus I view it as getting paid to workout so I’m okay pushing myself and getting a little sweaty.
[i1lf8c1] (score 1, diepte 1 OP) My personal daily goal is 500 units, if I hit that I feel like I’ve had a good workout
[i1ht584] (score -1, diepte 0) Wonder if you're getting paid more to outshine your coworkers.

=== THREAD yupplw ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-11-14  SCORE: 20  REACTIES: 47
TITEL: First week down as a picker and my feet and legs are dying. 4 days off now, how do I get stronger?
POST (source_id=post):
Work 12 hour nights, and now I’m off for 4 days, my energy levels and mental health are great but my legs and feet feel dead to the world. What should I do on my days off, life as usual or should I start walking/exercising? I need to build strength and endurance but I also feel like I need to rest. Halp!

Edit: grammar.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iwan1rb] (score 13, diepte 0) Just takes time, also if and when you switch paths expect different parts of your body to hurt for a week.
[iwapbel] (score 7, diepte 0) The best advice is buy an expensive foot massager and ice wraps for your feet like suzi feet, and use those after every shift. Take pre workout and post workout or atleast creatine and collagen peptides to help you that and meal prepping go a long way  I went from crawling on the mez to hitting rate every day and commenting on reddit in my free time
[iwar4eu] (score 6, diepte 0) Get compression socks if you haven't already. I wear those and then a regular sock over them. Get shoes that are wide enough to accommodate your feet as they swell throughout the shift. I just buy wide as the de facto size. Other than that, learn to stretch. 


I always warm up my ankles by simply going up and down as far as they will go about ten times. Then I roll them clockwise and anticlockwise. Focus on doing small tight circles instead of large clunky ones, like pretend you're ankle is a cue ball. Another stretch I love is place 1 foot halfway on the edge of a step and bring your weight down. You will  feel an extremely satisfying stretch up your entire calf.
[iwamv2n] (score 5, diepte 0) Tylenol, Biofreeze, and rest. 

In the mornings, take time to stretch your muscles, feet, and legs.
[iwas8vi] (score 3, diepte 4) Yeah we re all in the same shit soup so everyone's on the same page about shoes, unless you here safety is cracking down and increasing audits don't worry about it. Same as the earbud policy. Worry about it next year when they start cracking down after peak. Buy all black so they don't attract attention anyway and you are good also if you walk alot get a neenca knee brace they have side stabilizers so u don't twist your knee and you'll have less knee aches on ur time off, especially if your in mez. If you get blisters buy quality toe socks, and dr scholls odor x foot powder.Also wear moisture wicking everything, down to wearing underarmor underwear it'll make you not as miserable as everyone else just wear sweats to work and take them off when u get there since it's cold now. And go learn about the pak percentile system and check ur numbers every Thursday or Friday and give amazon the bare minimum.

Thank me later after you've got all your gear I wish everyone at my fc would take my advice
[iwashyf] (score 3, diepte 3 OP) I’m going to look into it, I have my first cup of coffee right before I leave for the night and just used one 5 hour energy on the first night since it was all in the classroom; zzzzz. Other than that nothing but water and definitely no caffeine after 1 am as getting sleep once home is imperative to me.
[iwbdgc2] (score 3, diepte 2) My FC gives us five weeks before they really start to worry about rate. I'm not sure if your center is similar but if you need to slow down during your first few weeks I've been told they won't raise a huge fuss. I'm in the exact same boat as you, just finished my first week and my legs are absolutely torched, but I think your body will surprise you. 

Supplement protein if you're really sore it will make a significant difference in your recovery time.
[iwb1x4x] (score 3, diepte 0) Wrap you toes that get sore in gauze and tape it
[iwb6v34] (score 2, diepte 1) As others have said it takes about 2 weeks for your feet and legs to get used to being on your feet for 12 hours+. However the above poster is probably most correct compared to everyone else here. You need to rest when your not working to allow your legs and feet to heal in between your shifts. Take tons of  ibuprofen to reduce swelling and get 8 hrs of sleep and you'll eventually have no feet problems again.
[iwaqcpw] (score 2, diepte 2) Renpho foot massager  was a whole new sensation hurts so good  I also take biflex osteoporosis vitamins to reduce the joint pain and if your sites nit hard on safety shoes buy brooks glycerin gts 20 all black. And you'll be so much better you might cry

Are u at a traditional or AR facility?
[iwarjwb] (score 2, diepte 3 OP) I think it’s a traditional, I just started and never heard them call it anything but just a FC. Got two suzzipads already ordered and going to look into the other items you mentioned. I’m actually liking the job, just not the physical feelings. 

What happens if they catch you without the toe covers on? My trainer said to bring the regulation shoes and then some regular (better) shoes and just check out the toe covers, I wonder if that was a sort of “hint hint, wink wink”
[iwatbll] (score 2, diepte 5 OP) This is all great advice, already got the Brooks ordered now too. And the Renpho is not as expensive as I thought so going to order that as well once I look at all the types. I already saw a couple new hires in my group wearing hats with earbuds and quietly talking.....even in the classroom at our graduation!!!!  I need to stop being a goody two shoes and get my podcast listening on. Think I’ll try a bandanna wrap around my head. 

Dude thanks for the suggestions. I’m going to get all the things ordered and ready before Thursday and enter peak hopefully feeling better! Thanks!
[iwaubmb] (score 2, diepte 6) Dont forget you'll be on a journey for what insoles work for you I really can't give advice on that everyone's different i ended up getting $300 custom orthotics. If you start having muscle cramps take a saltstick capsule for marathon runners itll fix u up and get a really good iron flask or other thermus to cool down faster. Your most welcome, it's smartest use your 1st few checks for work upgrades to survive and then take advantage of amazon the best u can. One last word of advice don't let them train you in anything, it's all a scam and in a traditional facility where u pick while walking picking is the smoothest role. The key words are UNSAFE AND UNCOMFORTABLE if anyone tries to make you do something u don't want to do and warn them u will escalate to hr. That's about all advice I can give you. Your lucky I had so much extra time people have been buying bulk ps5 so I hit rate 2 hrs early lmao
[iway16f] (score 2, diepte 7 OP) You have been so helpful, again thanks!
[iwasnkk] (score 2, diepte 4) I can do caffeine like no other but creatine makes me feel like I am having an heart attack...and been told to stay away from pre-workout...friends who use it act like they just did a few bumps of coke
[iwb5k29] (score 2, diepte 6) Same I got adhd and have lived my whole life feeling "foggy" running at minimum capacity until I found vitamins that work for me. Mainly zinc I figure I have zinc deficiency, taking a magnesium zinc and calcium supplement with vitamin bs everyday almost feels like I've taken My adhd meds
[iwb58bg] (score 2, diepte 5) That's wierd not for me it just makes me thirsty so stay hydrated, other than that most people perform better and maintain muscle better with it like I get less fatigued and hot with it

Edit: don't overdo it. Don't  take a scoop like a body builder just buy the like 2gram capsules or pills
[iwbdxj9] (score 2, diepte 5) Yes but nice and tasty coke. I love my pre work and have contemplated bringing it to work to help w my adjustments. I just finished week 2 and rip its and bangs just aren't doing it for me. Alani and Peachy Inc pre work? 
I can only IMAGINE.
[iwdh3an] (score 2, diepte 3) Bro what the hell are you talking about😂 Creatine doesn’t have major side effects, and the amped feeling from pre workout is just from caffeine. Legal crack? Stop spreading bs like this lol. Creatine and caffeine aren’t going to ruin your health - quite the opposite actually.
[iwavlvd] (score 2, diepte 0) Soak in the batt with Epson said. I only work 5/ 8s at Amazon I'm barely making it. Idk how petite do 10 or 12. Congratulations
[iwaxthl] (score 2, diepte 1 OP) I’m literally hanging on by pride at this point. Lol.
[iwax2ze] (score 2, diepte 0) It takes two weeks to get used to it when you first start

I also recommend z liners insoles they adjust to your feet and form to your feet shape they’re actually pretty cool $30 but worth it they have good customer service they just sent me another pair for free just to keep me a loyal customer
[iwaxzi4] (score 2, diepte 2) I still feel soreness to this day but not as much I stretch at home before coming to work so that helps I really hate the stretches that are “Amazon” certified cause to me those don’t work lol
[iwaz64n] (score 2, diepte 0) Get a foot bath and a ball or something to roll under your foot and start stretching that will help with your legs, and time you will eventually get stronger the foot pains and all will suck for the first couple of weeks then things will start to get better
[iwbclvt] (score 2, diepte 0) It’ll get easier, just keep at it. My legs only hurt now if I do 60k steps or more
[iwbfcsz] (score 2, diepte 0) Double socking will change your life!! Trust me!
[iwbfogq] (score 2, diepte 0) If you're up for exercising, building leg muscle definitely helps.  I use a combination of [Z-Liner Insoles](https://www.z-liner.com/) and [these $2 ones from Walmart.](https://www.walmart.com/ip/428231658)
[iwbhw7p] (score 2, diepte 0) Eventually your body will get used to it. It’s gonna take a couple weeks or even months. What I’m doing is popping 800mg in the start of my shift and 800 more at the end. Taking hot showers and stretching as much as you can in those showers helps. I carry bio freeze and I have some at my apartment as well. Apply the bio freeze to your calves or knee (or whatever is hurting you) and it will help the pain for an hour or too and it smells minty. For now on your days off, rest. Try not to be too active. It’s important that you let your body heal and rest on your days off especially at the start. You work 2 more hours than I do a shift and thinking about that makes me hurt. Compression as well! There’s sleeves you can get for your legs that will help everything stay together. Good luck my friend! It’s tough but you’ll make it!
[iwbyom9] (score 2, diepte 1 OP) Luckily got me, I have no joint pain, just muscle and deep tissue soreness and massive fatigue. I’m trying to do little to no meds, but I may have to due to the inflammation.
[iwbl8db] (score 2, diepte 0) Best recommendation my first week at Amazon was to get Ibuprofen every day after leaving work. It does really help.
[iwbor8v] (score 2, diepte 0) On your days off do some walking or mild exercise it makes it easier, regardless it does get easier the more you do it
[iwc1zn7] (score 2, diepte 0) Hydrate, rest, but don’t be a total couch potato.
[iwdgsn9] (score 2, diepte 0) Pretend it’s a workout. Stretch/warm up before. Stretch after. Eat good food before/after/during. I drink a big protein and fruit smoothie after my shift. Stay fit outside of work. Your legs and feet will also not feel so bad the more you do it.
[iweud6w] (score 2, diepte 0) Youll get used to it. I was in the same boat when I started but just rest and try not to overwork yourself and in about a month or 2 you should be good and wont be hurting as much. Make sure you stretch alot too.
[iwament] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[iwaq0cs] (score 1, diepte 1 OP) Omg, I just looked up the suzzipad ice wraps, I need these in my life now, my feet are craving coolness on them. Can you recommend a leg massager? And thanks for the nutrient recommendation, I was wondering about pre and post workout. Definitely start on that. 
I got some Amazon shopping to do tonight!
[iwc8rvi] (score 1, diepte 6) Please Please hit rate and that's it. Don't push yourself to do more.
[iwathsz] (score 1, diepte 5 OP) Haha, now you got me curious, my whole life I feel I’m running at about 75%...behind the eightball. Lol
[iwas7dl] (score 1, diepte 1 OP) I definitely need to stretch more, great suggestions thanks. And yes I do wear compression socks to the knee and tight leggings (imma’ gurl) lol.
[iwats23] (score 1, diepte 0) Drink your milk
[iwaxr1v] (score 1, diepte 1 OP) I’ve read that it takes a couple few weeks, but for as bad as I’m feeling I thought there is no way that this fatigue and soreness is going to go away in a couple few weeks, I just know I need to get stronger and I feel that’s going to take months.
[iwbzgbm] (score 1, diepte 3 OP) I too think I need to slow down, I feel great at the start and try to act like a pro and then hit the wall mid shift. I’m sorta keto, lol, I know there is no such thing but my lunches/snacks consist of Turkey, hard boiled eggs, almond butter on whole wheat, a premier protein drink and almonds, oh and a banana for the potassium. I’m for sure getting my protein in.
[iwbychp] (score 1, diepte 1 OP) I think I’m going to do this, along with stretching. I think part of my problem is that, beyond house hold cleaning I’ve been pretty sedentary since the start of covid. I knew I’d be sore, just not this much.
[iwc41au] (score 1, diepte 0) Make sure your shoes are comfortable as fuh and over time you will get used to the standing. Be careful not to twist your back or lift heavy items throwing your back out. Lift putting the pressure on your legs
[iwardwc] (score 0, diepte 2) Creatine can have major side effects for some...and pre work out is basically legal crack...so be careful.
[iwau4xb] (score 0, diepte 1 OP) Haha, dude if you only knew how much milk I drink, finished off about a half gallon today, feel guilty af because of baby calves and all but damn, I crave it.

