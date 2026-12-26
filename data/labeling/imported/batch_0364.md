# Label-batch batch_0364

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
Schrijf het resultaat naar `batch_0364.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 14yh63s, s5cff6, 45tm0s, 1jddfmm, j4npjy, 16z7d97).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 14yh63s ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2023-07-13  SCORE: 12  REACTIES: 34
TITEL: What do you suggest for Foot Arch Pain in the parks?
POST (source_id=post):
Last time I was at Disney I had really bad case of Foot Arch Pain. I had to use a wheel chair for half of my trip. At home, I notice the pain is still there. My trip was in May. It's not like before where I couldn't walk. But my bottom arch feels sore. I'm also a dancer and taking a break right now to heal.

I'm a planning a trip for September. Is there something on Amazon I could buy to support my arch on my feet? Or anything else? Any suggestions? Just in case if there's pain in my Foot  of my Arch. Back in Disney I was zombie walking before going to first aide. It hurt so badly.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jrslb7f] (score 35, diepte 0) Hey OP, please spring to go see a podiatrist.  Find one that specializes in dancers or elite athletes.  My anecdotal reason for saying this follows.  I'm a dancer too, since age 3 and I'm almost 60 now.  My feet are absolutely terrible!! It is manageable,  though.  After suffering for a long time, treating it as plantar faciitis, on the recommendation from my primary care, I finally took myself to a podiatrist because I could hardly walk and had resorted to using a cane very often.  I did have a bit of PF, but the real issue that was causing everything were my Achilles.  One was almost completely torn and the other was badly stretched.  Too many years on the toes and super common in dancers.  They said we'd try PT first, with ice baths, custom foot wraps and all other kinds of things but thought I'd need surgery.   Luckily, I didn't need surgery but it took almost a year to get to the point where I wasn't in agonizing pain.  I'll never be 100% but as long as I take care of myself and recognize when things start to flare up, I am living a mostly normal life.   No more ballet - I'm a tapper now.  😀  After years of training and working out for hours every day, it's weird to not do that anymore (I'm 5 years recovered) but I've reconciled it a bit so I can have a happy rest of my life.
[jrsnb0j] (score 21, diepte 0) You’re still having pain from May?! You need to go to a podiatrist! In general, the other suggestions folks have posted such as supportive inserts and getting properly fitted for shoes somewhere like Fleet Feet are good advice, but if you’ve had pain for two months you absolutely need to seek proper medical help. Especially if you are a dancer, you wouldn’t want to ignore a problem to the point where you may not be able to dance again.
[jrsoj19] (score 7, diepte 0) I am an avid runner and Disney park enthusiast. I run marathons and ultra-marathons, so my feet are SUPER important to me! In fact my secret dream is to open a running store in Orlando, with a special focus on theme park shoes! The number of bad shoe choices in the park kills me!

I definitely recommend a podiatrist as well, also, find a dedicated running shoe store (a GOOD one, not a Dick's or general shoe store) if you want to DM me your general area and I can help recommend one. They can look at your feet and determine the amount of arch support you need.too little or too much arch support can be a killer. A lot of big box places just recommend whatever shoe with a big slab of foam they have and call it a day. 

Sight unseen (or if you can't get a good store or podiatrist) would recommend you try a pair of Brooks Ghosts or Nike Infinity React 3's. Both are regularly available. And offer varied levels of arch support with the ghost offering less and the Nikes more (although I wouldn't consider it a support shoe).
[jrshy86] (score 6, diepte 0) Have you tried buying new shoes more often?  I had that problem, went to the podiatrist.  She recommended that I buy new shoes more frequently.  Now I buy new shoes every 2 months.  Shoes lose their support very quickly, especially if you're active and on your feet a lot.  I tried so many other products, had steroid injections, etc.  None of that worked as well as just buying new shoes every couple months.  I haven't had any pain at all in my feet in 4 years.
[jrspqjy] (score 3, diepte 1) Careful with this though. KT tape is great to get you through being hurt but NOT being injured. It functions by essentially lifting skin away from inflamed tissue increasing blood flow and reducing pain and swelling, however it does nothing to address root causes or intervene to reduce injury, it simply makes it bearable to keep pushing through hurting.
[jrtz1hq] (score 3, diepte 1) I chuckled at bad shoe choices comment for the parks!!  How can people wear flip flops??   
My feet hurt for them when I see that.

Just Yesterday — Saw a fashion forward man, wincing in pain with each step because he was wearing gladiator sandals that were digging into his skin.
[jrsti9r] (score 3, diepte 0) I buy brooks shoes and add sofsole high arch insoles to them. I do not buy shoes I can’t change the insoles in. 

I also wear silicone toe sleeves to stop my crooked toes from blistering. 

You probably need a podiatrist to get control of the pain you have now. 

But what shoes were you wearing last trip? If you did the whole thing in flipflops, that didn’t do you any favors. 

Up your shoe game and see the doctor. Take care of those feet!  Best of luck!
[jrteha3] (score 3, diepte 0) You might have plantar fasciitis. Absolutely nothing cured my arch and heel pain until z coils
[jrsdymh] (score 2, diepte 0) I have high arches and issues with flat flats and shoes like that. I purchase dr scholls foot inserts for my shoes. I choose the womens insert with arch support. It really helps the longevity of my feet in regular life and when I need to walk alot. Try one of those, just make sure you see arch support on the package
[jrseluh] (score 2, diepte 0) Kt tape your arches. If you can, go to a running store and get fitted for proper shoes for your gait/foot.
[jrsieci] (score 2, diepte 1) >Last time I was at Disney I had really bad case of Foot Arch Pain. I had to use a wheel chair for half of my trip. At home, I notice the pain is still there. My trip was in May. It's not like before where I couldn't walk. But my bottom arch feels sore. I'm also a dancer and taking a break right now to heal.I'm a planning a trip for September. Is there something on Amazon I could buy to support my arch on my feet? Or anything else? Any suggestions? Just in case if there's pain in my Foot  of my Arch. Back in Disney I was zombie walking before going to first aide. It hurt so badly.

This, see if you have a fleet feet in your area.
[jrsx4i9] (score 2, diepte 3) Absolutely, KT Tape is awesome to help you power through, but I often see people using KT tape regularly to help "reduce injuries" or mask underlying issues. Just wanted to make sure everyone is aware of what they are doing!
[jrsz6d7] (score 2, diepte 4) I used to definitely be guilty of taping up and powering through lol I remember taping a partially torn intercostal muscle and getting back to my sport with some bio freeze under it because I didn’t want to forfeit 😂 I wish you had been around to tell me this a few years ago, it would have saved me months of pain, so I hope people listen now! It wasn’t until I went to an ortho doc for another injury that he was like no. Stop.
[jrsy2qb] (score 2, diepte 1) Check out Altra's or Topos! They have a natural foot shape with wide toe boxes. The extra toe space could be a life saver!
[jrsypdq] (score 2, diepte 2) Hubs has a pair of altras now that he’s trying out for the wide toe box. He has 4E hobbit feet. I don’t have a wide foot, so that spread/extra room isn’t necessary for me. I wear the toe sleeves bc my toes curl under each other and there is no spreading them out. I’ve been in the brooks ghost for almost 7 years and freaking love them.
[jrsza6q] (score 2, diepte 3) Awesome! Ghosts are rock solid, particularly for casual/walking shoes. If you have the room in the ghosts for toe spreaders that's great.
[jrt04gy] (score 2, diepte 4) Yeah. If it weren’t for the one silly toe on each foot, it wouldn’t be required. But the second to smallest curls into/under the middle and causes blisters to layer. (Found 3 deep once stacked on top of each other) but since I’ve added the toe sleeves to that silly toe, no blisters. Freaking godsend. 

I’m not a runner so a more purposeful shoe isn’t required. I change my insoles out about every 6mo. And the shoes get down-cycled and out every 2 years.
[jruai8w] (score 2, diepte 1) Oofos and Hokas did the trick for me!
[jrsw7zy] (score 2, diepte 0) Go to a podiatrist. Ask for medical inserts.

Go to Fleet Feet. Get measured. Buy some Brooks or Hokas.
[jrt1rx9] (score 2, diepte 1) Hokas can be great but I do think they are often over worn in the parks. Hoka, at it's core is a specialty running shoe brand (it was bought by UGG and has varied a bit from that, but not much). Running shoe manufacturers really weigh three main things, cushioning, structure and weight. If you increase cushioning and structure you also increase weight. For many runners weight is the primary driver for shoes. 

Hoka are so popular because they offer great cushion with minimal weight, that does come with some tradeoffs though, primarily in the areas of structure and durability. Many Hoka models have little to no rubber on the sole. That can lead to sub optimal traction on wet surfaces (watch those 4 o'clock rain storms!) And very minimalist uppers that offer little support and structure for the top of your foot. 

Also, hoka still uses primarily EVA foam in its shoes. This is not necessarily a problem, but it is pretty dated technology and many better foams that are lighter, bouncier and more supportive are out there. 

Again Hoka isn't necessarily a bad choice at all! But they have made some significant trade offs to save weight. Those trade offs make a ton of sense when you are running and weight savings is super important, but less so when walking and standing.

Generally when looking at Hoka I would suggest folks focus on the Clifton and Bondi models. The Rincon is good too but is the lighter and less durable cousin to the Clifton. 

One perk to Hoka using older tech though is that they don't really update much from year to year so you can buy the last year model at a steal and get pretty much the same shoe!
[jrtsdjg] (score 2, diepte 0) I think you have plantar fasciitis
[jrtz232] (score 2, diepte 0) Go to a podiatrist. Could be plantar fasciitis (or something else). If it is PF, they can fit you for custom inserts and give you other advice like icing and rolling / massage. Go asap so you are in top shape for your trip!
[jrt3g4g] (score 1, diepte 5) I think all athletes have done similar. I tweaked (fortunately didn't tear it) My hamstring 3 mi into a 50k last year. Made it through with NSAIDs and stubbornness 🤣
[jrsovem] (score 1, diepte 0) It was all about the shoes for me. I have high arches and once I switched all of my shoes (sneakers, flats, boots, flip flops, slippers for the house nearly 100% of the time I’m home, etc.) to Vionics, the pain has been significantly reduced (pops up only very occasionally). I’d shop around and buy shoes to break in starting in a few weeks.
[jrton7f] (score 1, diepte 0) I had surgery last year for severe plantar fasciitis after experiencing terrible ongoing pain for almost a year. You need to see an orthopedist that specializes in podiatry. Mine sent me for an ultrasound that showed the tendons had thickened to four times what they should have been.  So he had me in a boot for 6 weeks to rest it, then physical therapy, surgery, boot again, more physical therapy. Now I can walk without pain. 


See a doctor. Now.
[jrts9pe] (score 1, diepte 0) I brought my massage gun and worked on my feet every night at Disney. It helped a lot. 

I also have good shoes and my podiatrist recommended arch supports.
[jrtzbgf] (score 1, diepte 0) You should go to an orthopedist. I had similar pain during a disney trip and ended up needing a scooter to get through it. It turned out to be my back- I was damaging my spine compensating for another issue. I only felt it in my left foot. The way you are saying 'foot arch' makes me think it's unilateral. I'm not a medical provider, so of course take my advice with a grain of salt. Physical therapy was a huge help.
[jru1vv0] (score 1, diepte 0) I suggest seeing a doctor
[jru31hl] (score 1, diepte 0) Podiatry, cortisone injections, custom orthotics, and New Balance 1080s
[jru7v5n] (score 1, diepte 0) Orthotics
[jrub2hr] (score 1, diepte 0) There's a lot of good advice here for moving forward, but right now find a plastic bottle of water and freeze it, then roll it under your foot/arch with some pressure. Do this a few times until you can't stand the cold. Then, find a wall or door that you can get close to and incline your foot up with your toes touching the door/wall. Lock your leg and lean forward to pull on your Achille's tendon to get it stretched out.
[jructwe] (score 1, diepte 0) Skechers arch fit and vionic shoes completely resolved this for me
[jrupqlz] (score 1, diepte 0) Check your credit card balance. You will forget about your foot quickly.
[js5136d] (score 1, diepte 0) You really should see a podiatrist and get some custom insoles.  I used to get really bad plantar fasciitis and those stopped it.
[jrswoad] (score 0, diepte 2) This is true but works in a pinch

=== THREAD s5cff6 ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-01-16  SCORE: 31  REACTIES: 34
TITEL: Oh my God, shoes
POST (source_id=post):
I have very sensitive feet. Last year I had surgery to correct some awful plantar fasciitis and tarsal tunnel syndrome and still deal with neuropathy. As such my day to day shoes are usually tennis shoes, Danskos if I'm dressy, and at the *very* least I wear some insoles.

From what I remember of my dress, my feet won't be regularly visible but I of course don't want my New Balances on the day of. 😀 what recommendations for comfortable, sturdy, but still pretty shoes/brands should I look into?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hswgoqy] (score 18, diepte 0) I have flat feet and can’t wear heels for too long without them killing my feet. So I bought some kate spade white shoes for my wedding reception. They are super comfortable and my feet didn’t hurt by the end of the night m
[hswju0k] (score 14, diepte 0) Clarks have great shoes! Comfy, will last a while, cute. I’m probably going to wear Clarks after we do photos on my day
[hswx7ki] (score 10, diepte 0) I had sever plantar fasciitis and have a very high arch. I tried so many things and then discovered Vionic ortho shoes. 

After wearing them for about a year the plantar fasciitis is gone. I can now wear other brands but use their inserts in any shoe I am wearing for a while. 

They are reasonably cute and super comfortable.
[hsxdmr4] (score 9, diepte 2) Well (1) she didn't say anything about budget and (2) you''d get them much cheaper in sales or outlet stores...

I went to a Jimmy Choo outlet store yesterday, which is what made me think of these. It was approximately 40%-50% cheaper for last year's stock + an additional 20% off if you bought 2 pairs
[hswqj2l] (score 6, diepte 1) I’m also wearing the Kate spade sneakers! No one will see my shoes so I plan on being comfortable
[hsxclsq] (score 5, diepte 1) They’re very pretty and not that it matters if a guests sees them, but if I did I wouldn’t think they look out of place or inappropriate.
[hsxdijf] (score 5, diepte 1) $800 shoes???
[hswmcqa] (score 4, diepte 0) I got a pair of custom Converse for my wedding! They had our date embroidered and were a huge hit!
[hswqutt] (score 3, diepte 0) Could you wear something like these?

https://row.jimmychoo.com/en/women/shoes/hya-45/gold-liquid-metal-leather-slingbacks-with-pearl-studs-HYA45ZRCOO0022.html?cgid=women-shoes

Https://row.jimmychoo.com/en/women/shoes/hya-45/barley-woven-raffia-slingbacks-with-pearl-studs-HYA45ZRD121697.html?cgid=women-shoes#productsearch=true&prefn1=heelHeight&prefv1=Low%20Heel%20(35-60mm)&cgid=women-shoes&start=1
[hswx1wn] (score 3, diepte 0) I am wearing a pair of white glittery Toms! I also have a pair of navy lace Tom’s I am considering wearing instead as my “something blue”
[hsxz0rr] (score 3, diepte 1) +1 for Vionics…both the shoes and the insoles!
[hsx2fkw] (score 3, diepte 0) I recently had ACL surgery and had to switch up my Day-of shoe choice from my previously picked out low heels. I wanted a tiny bit of height but a tennis shoe like feel. I found these sperry [shoes](https://www.sperry.com/en/crest-twin-gore-platform-snake-leather-slip-on-sneaker/51346W.html?dwvar_51346W_color=STS86855#cgid=women-shoes-casual&start=1) on sale and I’m pleased with the fit and excited to wear them soon! 

Good luck in your hunt for comfy & cute wedding footwear!!
[hsws49j] (score 2, diepte 0) Birdies maybe?
[hsx0nsr] (score 2, diepte 0) The barking dogs blog has lots of recommendations for comfortable shoes, with specifics for various foot issues.
[hsx5nri] (score 2, diepte 0) I don’t have a shoe recommended BUT I have seen lots of positive reviews for spray lidocaine specifically for feet in less than comfy shoes. I have some on order so no personal review just yet, but it may make more shoes options for you.
[hsx9fe0] (score 2, diepte 0) Have you checked out Dansko's sandals? I wore a pair to a friend's wedding and they were exceptionally comfortable. I also have chronic plantar fasciitis and knee pain. I'm planning to wear the same sandals to my own wedding because I don't want to be in pain the next day.
[hsxz578] (score 2, diepte 1) Cute! Great idea!!!
[hsxvzef] (score 2, diepte 0) I have wide feet, chronic pain, and unstable ankle joints and I only ever wear Birkenstocks and doc martens…so…I got shiny metallic pink docs to wear and I could not be more excited about them!
[hsymo7k] (score 1, diepte 2) Another vote for vionic! I have boots, trainers, and sandals from them and plantar fasciitis rarely bothers me since I started wearing them regularly.
[hsx2art] (score 1, diepte 0) I just ordered these and plan to wear them with an added insole to accommodate my very narrow flat feet. 

[Pearl Toms - $36](https://www.dillards.com/p/toms-womens-alpargata-3.0-pearlized-metallic-slip-ons/511096246)
[hsxabbt] (score 1, diepte 0) Passion footwear has a reversible heal. You can wear it as a heal for part of the event and then switch it to a flat later on. 2 shoes in one. I got the block heal at 3 inches. It’s sturdy and supportive. I have weak ankles that sublux when I put weight on them due to a connective tissue disorder and these keep my ankles in place. I love them.
[hsxe1jz] (score 1, diepte 0) I've got plantar fasciitis too and the stress is real. I'm having 2 shoes, I'm wearing some booties for the ceremony that I can fit good insoles into. The for the reception I'm wearing Rockport heals (they are the only heals I can wear). I'll likely switch back to the booties at some point in the evening. I'm also making sure to put on LOTS of CBD balm on my feet morning of. Good luck with the shoe hunt!
[hsxj1ia] (score 1, diepte 0) [I’m wearing these birkenstocks! ](https://www.birkenstock.com/us/arizona-nubuck-leather/arizona-smu-nubuckleather-0-eva-w_2009.html)
[hsxjhtt] (score 1, diepte 0) I’ll be wearing tennis type shoes of some sort. I can’t do heels at all, and I’m super clumsy, throw in a dress, and I need something supportive and sturdy lol!
[hsxla6u] (score 1, diepte 0) I'm wearing Solovairs! Comfy and I'll be able to wear them beyond just our wedding day!
[hsxpq7y] (score 1, diepte 0) I’m probably going to wear Birkenstocks for my wedding! They’re super comfortable and come in a lot of colors.
[hsxqvpx] (score 1, diepte 0) I’m planning on wearing very pretty shoes that really aren’t comfortable for pictures and ceremony. Going to have some cute sparkly white and comfortable flip flops waiting for me for the reception so I don’t die.
[hsxvxum] (score 1, diepte 0) If you’re familiar with Tieks, they are comfy (yet somewhat pricey) flats that come in a lot of wedding-appropriate colors.  My two favorites are champagne and rosé (not to be confused with the rose gold glam, which is a very coppery color).  The reason I didn’t wear them for my wedding is that all of the soles are turquoise, but that could also be your something blue if you want!  Not sure if Tieks are comfortable with plantar fasciitis, but I really like them as dressed-up comfort shoes.  There are liners that are truly no-show (Sheec ultra low) that keep your feet from getting sweaty, so they could be great for a wedding reception.
[hsxx3vx] (score 1, diepte 0) Born is a great comfy brand and I got some super cute flats by them recently!
[hsy7il1] (score 1, diepte 0) I have chronic pain and don't own heels anymore. I'm wearing gold sparkly Doc Martens with silk laces!
[hsy7xxe] (score 1, diepte 0) Toms, Keds, or Clark’s! All cute, all have wedding options and can have insoles put in too.
[hsyybmw] (score 1, diepte 0) Naturalizer!
[hszdbwn] (score 1, diepte 0) I ordered these [lace sneakers from David’s Bridal ](https://www.davidsbridal.com/Product_crochet-lace-sneakers-carrson_sneakers?utm_source=pj&utm_medium=affiliates&utm_campaign=21181&utm_term=3835366453&utm_content=8-11209&clickId=3835366453) and am hoping they fit!
[ht0tkqb] (score 1, diepte 0) I can't wear high heels and I'm also very picky about wearing comfy shoes. I bought silver flat pumps from FitFLop and they're amazing! They are shiny and glam, but so comfortable I could run and dance in them. Would recommend as they do a lot of different style shoes with supportive soles.

=== THREAD 45tm0s ===
SUBREDDIT: r/diabetes
DATUM: 2016-02-14  SCORE: 15  REACTIES: 34
TITEL: Protecting your feet indoors
POST (source_id=post):
My fiance is type 1 and is conscious about his feet but whilst walking around indoors refuses to wear slippers because he finds that they make his feet sweat, but he keeps on stubbing his toes and i'm worried he will get problems with his feet if it continues because he's already been told he needs to be careful.
 
Any ideas? What do you do to protect your feet whilst at home?

Thanks :-)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0078qq] (score 8, diepte 0) I had the double whammy of diabetes and heart failure, so not only were my feet swollen but any sore took twice as long to heal on my foot. I know this is super unpopular but I wear crocks. They shield my toes from stubbing into things (or being stepped on by my dog) but didn't cause me to sweat at all, plus they are easy to slip off and on :)
[d002qj1] (score 7, diepte 0) Moccasins are great, but I prefer myself a pair of fluffy socks, gender boundaries be damned, they're super comfy!
[d0065as] (score 6, diepte 1 OP) Ew
[d0044dd] (score 4, diepte 0) I have only had sores or infections on my feet associated with shoes (I have a hard time finding ones that fit, and they almost always rub blisters on my feet when I first get a pair, no matter how much I spend or how hard I try to get a pair that doesn't rub in some spot).  I mostly walk around barefoot or with socks on.  If I'm cooking or out in the hallway of my apartment building, I'll put on my "house flats" which are usually the kind of flats that barely have a sole or are pretty worn out and I wouldn't wear outside of the house anymore.
[d0063mi] (score 3, diepte 1 OP) I love fluffy socks but they don't do much for protection lol
[d00455f] (score 3, diepte 0) I had the same problem, flip-flops/sandals work for me. 

[These](http://www.amazon.com/crocs-Mens-Yukon-Flip-Espresso/dp/B003YUOVKI/ref=sr_1_5?ie=UTF8&qid=1455496103&sr=8-5&keywords=crocs+flip+flops) are the ones I have right now. Don't get a cheap-o dollar store pair, I spend around $30-$40 per pair and most of them last me around a year or more.
[d0061nq] (score 3, diepte 1 OP) Brilliant, thanks
[d005426] (score 3, diepte 0) I wear flipflops around my house about 50% of the time, socks about 20%, barefoot probably around 30%
[d006nbo] (score 3, diepte 1 OP) Like those really airy trainers you can get in sports shops?
[d01aunf] (score 3, diepte 1 OP) Ooh.
Thanks
[d002ldt] (score 2, diepte 1 OP) I'll have a look into those and see what he says.
Thank you
[d00667h] (score 2, diepte 1 OP) Yeah he has trouble finding comfy shoes please.
Thanks
[d0062ha] (score 2, diepte 1 OP) Thanks. He's pretty much always in socks unless going outside.
[d006gfo] (score 2, diepte 0) T2 here. 
I have a pair of running shoes that I have almost completely loose. 
The ends of the laces are tied in knots so that they don't fall out. 
I also have orthopedic soles in them. 
They are light and breathe really well and completely protect my feet from normal minor bumps and so on. 
Easy slipping on and off but stay in well. 
Excellent grip on any surface. 
Pretty much perfect.
[d006npp] (score 2, diepte 2) Exactly
[d006vgl] (score 2, diepte 3 OP) OK great, thanks
[d01arpl] (score 2, diepte 1 OP) Oh right ok. Something to look out for, thanks!
Will look into those.
[d01anru] (score 2, diepte 1 OP) Sorry to hear that.
Thank you, they're a good idea.
[d01f5hn] (score 2, diepte 2) No worries, a little open heart surgery fixed it right up :) Still wear the crocs though!
[d01arx5] (score 2, diepte 1 OP) Thanks
[d01ast6] (score 2, diepte 1 OP) Yeah, a few people have suggested those. I'll suggest it to him. Thanks
[d00gjoz] (score 2, diepte 0) I confess I don't follow any of the foot care guidelines recommended by the ADA except using lotion and trimming my toenails. I go barefoot all the time and it can get pretty cold here in Alaska. If I start to experience foot problems then it will probably be a different story.
[d01aqh4] (score 2, diepte 1 OP) He's the same but it's probably a good idea to change that before getting any problems :-)
[d01auyi] (score 2, diepte 1 OP) Awesome, thank you
[d01awla] (score 2, diepte 1 OP) They're pretty, thanks for the link :-)
[d002hu8] (score 1, diepte 0) My endocrinologist insists that I wear shoes whenever I'm upright. I prefer bare feet, so I compromise by wearing flats while I'm walking around and I slip them off when I'm sitting down. That way, they're right by me and really easy to slip into when I get up. I know men don't wear flats, but maybe your fiancé could try loafers or moccasins? They're easy to remove and less sweaty than slippers.
[d006vtj] (score 1, diepte 0) I hate having to wear shoes, especially indoors. I resigned to doing as asked and found that after starting to wear shoes, the skin on my feet thickened up considerably. This has caused some ingrown toenails and whatnot. I have resorted to Sketchers slip-ons. They are easy on, easy off and have memory foam soles. They also breath well.
[d00a4l4] (score 1, diepte 0) I always go barefoot, but soft leather moccasins would work best I think.
[d00ax18] (score 1, diepte 0) I wear moccasins. My diabetes educator was pretty adamant that I should always have something with a sole on, even inside. 

What about shearling slippers/moccasins/shoes? They are supposed to regulate temperature well.
[d00rzhf] (score 1, diepte 0) I use some thick and fluffy socks and slippers. I hate the arrangement, as I used to go barefoot, but the fear of an infection -after a chat with a helpful taxi driver with a horrific case of a MRSA infection on his Achilles heel- got the best of me.
[d011rse] (score 1, diepte 0) In my house, we call them house cruisers. I'll never wear these outside, but they're extremely comfortable and my feet never sweat in these.   

http://www.amazon.com/Unisex-Blitzen-Polar-Fleece-Womens/dp/B001U889EK/ref=sr_1_2?s=apparel&ie=UTF8&qid=1455568768&sr=1-2&nodeID=7147441011&keywords=mens+black+crocs+with+fur
[d012u6x] (score 1, diepte 0) I just wear fluffy socks, but I also like these house slippers(I'm Asian): http://www.goodorient.com/Shoes_&_Slippers_C293
My mom has a bunch of them for guests in her home so that her floors stay clean.
[d0044r9] (score -3, diepte 0) Put them into your mouth

=== THREAD 1jddfmm ===
SUBREDDIT: r/diabetes_t2
DATUM: 2025-03-17  SCORE: 10  REACTIES: 34
TITEL: Lost a lot leg leg/feet coordination last night.
POST (source_id=post):
I’ve been on Mounjaro for the last 5 months and have lost 45 pounds.   I had been feeling well the last few days and was actually able to get out to a few parks and walked a mile or two on a photo walk on each.  Sugars have been good, much better than before Mounjaro.  

Yesterday was great, in the afternoon I went to band practice (I’m rhythm guitar player and a singer) and felt great.   I typically sit on a tall padded stool.   In 70, and standing can be a bit much sometimes.  

 So after maybe an hour and a half, *I stood up and fell down*, crashing into a shelf of chemical auto and lawn products.   Oh, yeah, we were in a garage.  I had very little strength and loss of feeling.  It was like having a leg go to sleep but both, and without the accompanying pain, etc.   I thought maybe it was just that, sitting on that stool.  It never was that comfortable. 

I fell over a couple more times after that , catching myself before crashing.    When we were done, I was doing a weird wide walk, with my feet clomping,  a diabetic shuffle.  Dragging feet etc.   This had never happened to me before.  

Driving home was difficult, I could hardly tell where the pedals were.  I went to bed, and about 4 am I awoke with the worst leg cramp I think I’ve ever had.  My left foot was contorted, bent way in.   I finally was able to stand on it and stretch it out.     I t still aches.   I also noticed that I cannot lift the front of my foot, you know, lift the front the ankle.   I’ve had leg cramps before and lifting my foot was how I relaxed or stretched the leg muscles.   

It is a little better today.   I got out my cane to better balance things, and I’m still clomping about.  

I had never had anything like this happen before, at least to this extent.    I’m guessing it might be a combo of pinching a nerve on the stool with my newly skinny butt, and maybe some overdoing it on the wailing that last few days.  I don’t know.  

I’m hoping I can tough this out.   I lost some muscle mass on Mounjaro, and with the warmer weather was exited to get moving and get a bit stronger again.  Right now my feet feel like I’m wearing ankle weights.  The suddenness of it all is what gets me.  

This sucks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mi9ih69] (score 22, diepte 0) Or a stroke.    Don’t mess around with this go now.
[mi9qk9w] (score 22, diepte 0) Go to the emergency room. You need to rule out stroke.
[mia0ucm] (score 15, diepte 0) Please do not drive again until you know for sure what’s going on
[mi9hxbp] (score 13, diepte 0) Could be side effects, could be pinched nerve as you guessed, could be neuropathy from the disease itself. Regardless, DOCTOR. NOW. Sooner is better, don't play around with nerve stuff, it is no joke.
[mi9gulv] (score 8, diepte 0) Go to a doctor
[mi9miym] (score 8, diepte 1) This! Please go now!
[mi9pzt9] (score 8, diepte 2 OP) Doctor has been notified.   Awaiting response.
[miann6z] (score 7, diepte 0) I'd go see a doctor for that.

I know someone with similar symptoms who ended up with bilateral drop foot very suddenly. Check with a doctor right away.
[mi9r0df] (score 6, diepte 1 OP) What is TIND.    Google sends me to Tinder.  Lol.
[mi9r7uw] (score 6, diepte 2) Treatment Induced Neuropathy from Diabetes
[mib8axz] (score 6, diepte 1 OP) I’m in my hospitals advanced urgent care unit right now.
[mi9qkdf] (score 5, diepte 0) So it may be TIND!

I had this happen to me and I stopped Ozempic. I’m waiting for it to filter out of my system in 2 weeks to see if there’s a change
[miatx2w] (score 5, diepte 1 OP) I googled that.   That describes it to a T.   

I texted my doctor this am.  She has not responded.    I’ve seen that it’s been read by the office, but no call from her.   

I’m about to change doctors.  My old one was wonderful.  This lady seems to treat me like cattle.   Every one of my specialists are wonderful. Primary care? Not so much.  

Thanks for the lead.    I a bit I’m going to call the health nurse at my insurance company.
[mibt7jd] (score 5, diepte 3 OP) Ok.   I’m heading home.   My gf drove me.   I did not have a stroke.   They think I pinched a vagus nerve with my newly boney butt. That plus my fairly minor neuropathy, combined to make a mess.  

I have gotten better even since this morning.   They said as long as it’s getting better, to take it easy, don’t drive.   Don’t sit on hard stuff.  

If issues continue, return.  

I want to thank everyone for the advice and support.   You are all wonderful.
[micmflo] (score 5, diepte 1 OP) I already did.   But thank you.    They said I pinched a vagus nerve.   If it does not resolve in the near future, I am to return.
[mi9rbl2] (score 3, diepte 3 OP) Thank you.   I’ll google that …
[mi9snyd] (score 3, diepte 4) Good luck man!
[mib6f8g] (score 3, diepte 0) Keep us updated!
[mibwlas] (score 3, diepte 4) So glad you’re doing better, and that it’s nothing dire! This might sound weird, but you have been on my mind all day. Sending lots of good wishes your way.
[mibo9z5] (score 3, diepte 0) Make sure it’s not a spinal abscess. I became paralyzed out of nowhere. They did an MRI and I  was in surgery to relieve the pressure within 12 hours.
[mibu8oo] (score 3, diepte 0) This sounds like a stroke. Something similar happened to me, and it was a stroke.
[mibzaeq] (score 3, diepte 1 OP) I went to the advanced urgent care at my hospital.   The checked me and said I do not have a stroke.  My BP was only 97/53.  They said I pinched a vagus nerve and it will gradually get better.   It’s already a little bit better.  

I was worried about the stroke possibly myself.
[mibzqh8] (score 3, diepte 2) Ok. Need to get your bony butt to the gym and build that 🍑.
[michsnm] (score 3, diepte 0) Go to ER immediately. Mom had a similar situation. appeared over night. they ruled out stroke and found her neck vertebrae were compressing her spinal cord. she had to have emergency surgery.
[mibxzaw] (score 2, diepte 1) This should be the top comment
[mibmg80] (score 2, diepte 2) I hope you come out ok, with something temporary from your meds. Thinking of you! Somehow it seems we all are.
[mibyujl] (score 2, diepte 5 OP) Thank you.
[mic2a2b] (score 2, diepte 3 OP) Yep.  I WAS just last week, going to city parks, walking around them and photographing.   Kind of a fun slow way toy begin to shape up a little. I'd get a mile and half in.  I was feeling better than I had all winter until this event.
[midg226] (score 2, diepte 2) You should go and a physiotherapist.   (Not sure if that’s what they are called in your country).   Someone who can check out your muscle strength and flexibility and recommend exercises to do. That might be strength exercises, or stretching, or a bit of both.    Or walking.   Not just a trainer at the gym, but someone with a deep medical knowledge of physical recovery.    The combination of weight loss, neuropathy and age, might mean you are walking differently and not using your muscles correctly.
[micocpg] (score 2, diepte 2) yay glad you’re good!
[mijc23z] (score 2, diepte 1 OP) Yes.  I’d lost weight on Mounjaro.   My now, bony butt sat on my usual stool at band practice for a couple hours and pinched a vagus nerve.  That caused some paralysis and numbness to my feet and lower legs.  

I’m sure the diabetes was also involved in making this a little worse than it had to be.
[mim2rsf] (score 2, diepte 2) I do hope it gets better really soon with no long term damage
[mi9il2v] (score 1, diepte 1 OP) Ok, I was planning to text her.
[midk0o4] (score 1, diepte 3 OP) Good point.  In the USA they are called physical therapists.     I saw one several years ago and actually was able to avoid shoulder surgery.    Thank you.
[mij9hb7] (score 1, diepte 0) This might not be diabetes related at all. Please update! Sending you the best
[mim5lu0] (score 1, diepte 3 OP) Thank you.  It’s just a speck better today, not a lot but some.  At least I can tip my foot up a few millimeters, the other day was nothing.    I’m getting stir crazy as I cannot drive right now.   My GF is taking me where I need to go, but I like photography and want to get out and shoot.  Asking for a trip to the doctors or to the grocery is one thing, but going on a fun hunt is another.

=== THREAD j4npjy ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2020-10-03  SCORE: 71  REACTIES: 34
TITEL: A good pair of shoes literally changed my life.
POST (source_id=post):
EDS started to really kick my ass as I got into my upper teens, I started using a cane at 18, and by my 19th birthday I had started using a manual wheelchair. I spent 3 years using the wheelchair as my primary method of getting around outside the house. 

Nowadays I walk again. I still have a wheelchair, but I seldom need it, we keep it around for emergencies. I use a rollator walker for long trips in public where I can't sit down on the ground, such as trips to the grocery store. Anywhere I'd be allowed to sit down on the ground if needed, like on my daily neighborhood walks, I can use just my cane. 

How was I able to start going on daily neighborhood walks? A pair of sneakers. A pair of sneakers that fit me properly and give me the support I need.

I found them at the charity I bring a lot of donations to. They were free for the taking. Just someone's old Sketchers they wore maybe once and found out didn't work for them. I'd been contemplating for a while if perhaps the shoes I wore were impacting the severity of my foot pain. My feet always hurt like a bitch if I walk too much or stand around too long, standing is what really kills them actually. So I tried them on, and they fit like a glove.

Once I realized the amount of difference wearing sneakers as my primary shoes made, I decluttered all of my other shoes. I own those 2 pairs of sneakers, 1 pair of winter boots, 1 pair of flip flops (which are only for like taking out the garbage), and 1 pair of indoor slippers. That's it, that's all the footwear I own. 

My feet have always been a serious problem area, but I had forgotten how much a difference shoes can make because I spent 3 years in a wheelchair, I was able to wear whatever shoes I wanted and it made little difference! 

I had loved the look of flat slip-ons like vans, but they are killer for my feet, so unfortunately I will never own another pair of the shoes I find the most aesthetically pleasing. 

Sometimes I feel that I look silly, I wear dresses a lot and that probably looks tacky with my tennis shoes. But I don't care anymore, my feet being able to handle the stress I put on them is worth any weird looks some pretentious jerks might give me. Besides, I'm already stared at because I'm 24 and need mobility aids.

It's not about the brand. I don't really recommend going out and buying Sketchers in particular, there's better shoes that will last longer in the same price range. It's just about finding comfortable shoes that fit properly, and give the proper support. You can find that anywhere, you just gotta know what to look for. I generally thrift and I know when I need new shoes again that's going to be the first place I look. I was incredibly lucky to find the shoes I have for free... it's hard enough to find comfortable shoes that fit that you like the appearance of well enough, let alone ones that are just sitting there waiting for you to take them at no charge!

These shoes are so helpful, sometimes when I'm doing the dishes I will go grab my sneakers and put them on. Standing for that long causes horrible pain, but those shoes instantly provide relief. I hate wearing shoes in the house but you gotta do what you gotta do! At least the floor by the sink is tile lol. 

I also feel that these shoes cause walking to have less impact on my joints, my hips and knees don't hurt nearly as much as they used to either. That's probably mostly from my daily exercise, but I feel that shoes that guide my feet to have a more proper gait must have some effect on that.

Able bodied people have already been touting the health benefits of good shoes for quite a while now, but I think it's even more important for people like us with fragile joints and cruddy connective tissue. 

I wanted to share this experience because if I overlooked this, maybe someone else is too, and I'd love to do anything I can to help fellow people with EDS. Obviously good shoes aren't going to cure us, I definitely still have my bad days, but if you're used to wearing uncomfortable shoes I think you'd be surprised how much good ones can help!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g7kr1oe] (score 30, diepte 0) Don’t skimp on shoes, glasses or bras (if applicable). You wear them every day. Getting quality may cost you but it pays out 1000 fold.
[g7lago1] (score 17, diepte 1) I’d add mattress. Usually if you aren’t wearing anything from your list, you’re sleeping. I mean really, good mattress is basically a body shoe. Haha
[g7lfqdg] (score 9, diepte 0) Custom insoles have made such a difference for me!
[g7l3nkj] (score 6, diepte 0) Shoes are worth it. I have to wear minimalist zero drop shoes or I’m in too much agony to walk. I also have to make sure my ankles and calves are not too tight because it fucks up my heels, plantar fasciitis, and makes the bones in my feet and ankles subluxate.
[g7l9mx0] (score 6, diepte 0) I find doc martens ( or knock offs) to be the best for me since they have a lot of ankle support, and I can have my ankle brace aswell
[g7kr63k] (score 4, diepte 1 OP) Amen to that!!!
[g7l1oag] (score 4, diepte 0) The day I bought Vionics shoes changed my life. I will never look back. I too own only a handful of shoes, but they are perfect for me.
[g7kjppf] (score 3, diepte 0) I too recently got a pair of Skechers and they have reduced foot pain and help to align my hips. Mine are little slip ons, not quite my style but they aren’t too bad.
[g7knwgz] (score 3, diepte 1 OP) Oh man, I wanna get some slip on ones! I love not having to ever tie my shoes, but so far I've been able to mostly just slip on my tied sneakers and only have to redo them every few weeks ahaha.
[g7lyl2m] (score 3, diepte 1) Was just going to post here that Vionics changed my life!!! Add in some compression socks for around the house and oh man...my feet have never been happier
[g7lkf0m] (score 3, diepte 1) Agreed. I physically cannot walk on hard surfaces for more than five minutes without orthotics. My arches are just too collapsed and painful and have been for the decade I’ve worn orthotics, starting as a teen. Luckily that means that I can wear any shoe they fit in but some soles are way more forgiving than others.

(My very hard flat Chelsea boots have been hell and I’m binning them, but my two inch heeled boots are great and my Doc Martens are foot heaven. Meanwhile most trainers mean absolutely nothing to me because I guess I don’t notice the benefits while I constantly walk on moulded plastic. Not uncomfortable, but not notable.)
[g7lk110] (score 3, diepte 0) I started buying Mary Jane-style Danskos for my “dress shoes”. They do wonders. No more arch pain or tired body at the end of a long day
[g7kna03] (score 2, diepte 0) This is great advice! (i just checked out skechers online store and noticed a few in the style of vans btw)
[g7knxiw] (score 2, diepte 1 OP) Thank you!
[g7m1aum] (score 2, diepte 2) I have the best mattress I’ve ever had rn. It was $100 from Walmart.
[g7m1936] (score 2, diepte 1 OP) I'm so glad you found some that work for you, cause yeah that sounds VERY ouchy!!!
[g7mug8x] (score 2, diepte 1) Dude hard agree! Before zero drop shoes I could barely walk around the house. They’ve given me my daily life back and my severely flat feet are barely flat at all. I love them. I wore hiking boots for thirty yards before my knees wouldn’t work anymore and that was it. I’ll only ever wear zero drop I absolutely swear by them.
[g7m0npt] (score 2, diepte 1 OP) I really wanna get some, sounds amazing <3
[g7ljf17] (score 2, diepte 0) Vionic orthaheel sandals are also amazing, and cute. I have yet to find a closed toed shoe better than a sneaker, though!
[g7m1f6l] (score 2, diepte 1 OP) So cute!!! Thanks for the rec :D
[g7m8n6f] (score 2, diepte 2) No prob! I suffered with trying to find the “right” heel, but finally I decided that I would work around it and style my pants and skirts via my shoes. What works with my danskos, what works with my boots (similar expense and orthopedic function). It works!!
[g7lv7l6] (score 2, diepte 0) If your ankles are okay I suggest checking out Merrell shoes for slides. I live in those slides and they've done very well for me.
[g7lza4h] (score 2, diepte 1 OP) Oh those look way more comfortable!!! And they're pretty cute too, thanks for the rec!
[g7lzfps] (score 2, diepte 2) Oddly enough my grandma turned me on to them. I'm all about slides because I don't have to bend and tie and such. Good luck!
[g7lwvok] (score 2, diepte 0) Alegria is a great brand for shoes too. They put them at like 60 bucks for sales, free shipping. They sell just inserts too.
[g7m0phj] (score 2, diepte 0) Same-ish. I could still walk but it was getting more and more painful after shorter and shorter durations. I am definitely limited because of it. I recently got a pair of Timberland hiking boots and its like a whole new me. 

I can't say what will work for everyone, but keep searching friends! I did notice a difference right away in the store. So I would suggest trying on different types of shoes you wouldn't normally wear.
[g7m17kz] (score 2, diepte 0) Switching to shoes with shanks in them was the ticket for me.
[g7m18s6] (score 2, diepte 0) For me, I ended up getting custom orthotics, and finding shoes that fit.

But these days I work from home, I spend the majority of my time in just compression socks.

And that's actually not bad on my feet, which is surprising.

But wearing shoes _without_ the orthotics?  Pain, a lot of pain, fairly quickly.
[g7pg94y] (score 2, diepte 0) Agreed. Good shoes and custom orthotic insoles have made a world of difference for my feet and my life. Glad you’ve had such improvement!
[g7og7ah] (score 1, diepte 2) I’ll agree
[g7p6yef] (score 1, diepte 2) We have been getting a large volume of spam from throwaway accounts and so posts from brand new accounts will no longer be allowed.

Your post has been removed because your account is too new. Please wait a full 24 hours and then try again. Thanks!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[g7lzei6] (score 1, diepte 1 OP) Wow those are cute, thank you for the rec!!
[g7lz5kq] (score 1, diepte 1 OP) Sounds amazing!!!

=== THREAD 16z7d97 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-10-03  SCORE: 18  REACTIES: 34
TITEL: What professional/business shoes do you wear?
POST (source_id=post):
Like if you have to wear a suit or professional dress, what shoes would you wear that won't hurt your feet?

I can't wear heels and flats look horrible on me. I'm thinking I would just wear white sneakers. It would look a little weird but idk.

Maybe oxfords?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k3dbipo] (score 20, diepte 0) Doc martens! I personally wear the Mary janes but there are many dressier ones. I use a comfy insole from a tennis shoe but mainly because I am between sizes. I have found them as comfortable as stability shoes due to the stiff sole. I have lots of hip and foot instability and have done full days of walking in these shoes. They take some time to break in and aren’t for everyone but I’ve had positive experiences.
[k3ddhth] (score 8, diepte 1) Only thing I would say is Doc Marten’s have very heavy soles that hurt my ankles if that is an issue for you. Definitely try them on or wear them around the house before committing to them, especially because of the price!
[k3d598h] (score 6, diepte 0) I wear the most solid colored stability sneakers I can find. Currently Brooks are my fave.
[k3djyy1] (score 6, diepte 0) For a professional look, if you're going to wear sneakers, black shoes, not white, every time.

Do you have custom orthotics? They make a world of difference.

I'm really into ankle boots and high top sneakers for the added ankle support these days (with my orthotics). Fluevog usually has some cute options; pricy, but you can sometimes get them for a good deal. Just beware their unusual sizing.

Keen also has some more professional looking shoes with a comfy footed.
[k3d8oz4] (score 5, diepte 0) I have a couple favorites for when I know I will be on my feet a lot and need to dress up a bit- I have some black Nurse Mates Pillow tops and some vionic dress shoes.
[k3ddz7y] (score 5, diepte 0) I have some black leather Skechers which are tidy enough for work but comfy enough with partial inner soles for added arch support
[k3d80bu] (score 3, diepte 0) I wear oxfords
[k3da02a] (score 3, diepte 0) Rothy’s but I sub out their inserts for more supportive ones
[k3dfvvz] (score 3, diepte 0) Following because I’m still trying to figure this one out. I wish Teva would make dressy sandals.
[k3d0w4c] (score 2, diepte 0) I've been wearing black leather Nike trainers at work for years.
[k3dw63t] (score 2, diepte 1) I finally sprung for their canvas sneakers and my god I only wish I'd done it sooner. I'll need insoles for any day trips but they're a huge step up from any other fashion sneaker I've tried.
[k3dhz6y] (score 2, diepte 0) Unless otherwise forbidden by a strict dress code (which I have yet to encounter), I almost exclusively wear vans sneakers. I have a nicer “work” pair that I only wear to work and keep clean and new looking. I figure if I’m lucky enough to find one style that I can wear comfortably for hours, I’m going to find a way to make it work in most/all settings.
[k3du6x1] (score 2, diepte 0) Loafers. Mary Janes. Oxfords. Moccasins. 

I would say that all of these, especially loafers, come in a variety of styles,  are fairly comfortable, and look professional.

Look for shoes that use the words orthotic, arch support heel pain.  Brands to try include vionic, orthofeet, comfortiva, naot, dansko etc. - I evenhave a pair of anne klein iflex that i love. Online stores to look at for inspo include:


https://www.thewalkingcompany.com

https://www.footsmart.com
[k3g32eb] (score 2, diepte 0) Chunky wide low heels, max 2". Just enough to elevate a look without the pain of 3-4" heels.
[k3cvlu0] (score 1, diepte 0) The OP flaired their post as "Questions". Please keep any and all comments to **personal experiences only**. If any factual information or advice is provided, please cite a **reputable website or study** linked within your post. No one in this sub is a *verified* medical professional, and as such, we do not allow medical advice to be given or asked for.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[k3d98wt] (score 1, diepte 0) I like Birdies. They’re flats, but they have a variety of designs and good support.
[k3f057k] (score 1, diepte 1) I also wear Doc Martens pointed toe ankle boots because I need ankle support. I also wear a Danish brand of sneakers called ARKK that have some very stylish options and are the most comfortable sneakers I've ever worn. In fact 9 times out of 10 someone compliments my shoes or wants to know where I got them.
[k3f0gus] (score 1, diepte 2) https://www.arkkcopenhagen.com/products/raven-mesh-hl-s-e15-vibram-all-dark-army-women-raven
[k3dr4cg] (score 1, diepte 0) I think slip-on sneakers look smart. I love my Allbirds tree huggers, those are sockless and are machine washable, and I find them comfortable without adding arch support. I also bought some from Naturalizer that look nice but do need extra support and socks.
[k3dv8hj] (score 1, diepte 0) I wear boots. Rocket Dog has some that are light and roomy but still look nice.
[k3dyt55] (score 1, diepte 0) Drew Shoes are pricey, but they have cute styles AND can fit custom orthotics inside.
[k3e3jwd] (score 1, diepte 0) I wear combat style boots. It's easy to add an orthotic if I need to, and having the stability on the ankles is super helpful cause I tend to roll easily without support.
[k3e47o1] (score 1, diepte 0) I always were just Merrell hiking shoes with orthotics. Try to find some with a little bit of color. And I think it works. Good support for your feet is a very important start of everything.
[k3e4cxi] (score 1, diepte 0) Shoes for crews
[k3ehrf5] (score 1, diepte 0) Danskos. I have to be careful, because my ankles will roll if I’m not. But so comfortable and supportive otherwise.
[k3eievj] (score 1, diepte 0) I practically live in ankle boots and high top sneakers. I have a nice pair of black Timberlands I've worn in professional settings, but I also have a pair of doc martens. For my office job with a smart casual dress code I have vans but also a couple of other pairs of Timberland boots in different colours. I wear custom orthotics so I need shoes with enough room to accommodate them. I only really spend a lot on my shoes because I prefer to get well made brands that I know will accommodate my needs and be comfortable. Especially as I walk a lot due to not owning a car.
[k3ejdvl] (score 1, diepte 0) If it’s gotta be heels? Dancer heels.
[k3ejhj4] (score 1, diepte 0) Alegria shoes—a lot of nurses wear them
[k3ema2z] (score 1, diepte 0) I wear high shafted oxfords
So basically boots that look like dress shoes
This works if your trousers are just long enough :)
[k3eygfg] (score 1, diepte 0) Riding boots. Buy a bit big and add needed inserts for cushioning. Help keep your ankles from rolling. And a kick-ass confidence booster.
[k3fg0fa] (score 1, diepte 0) Clarks are decently cheap (for business shoes) and comfortable
[k3fgdn4] (score 1, diepte 0) I'm a shoe girlie and I can sit a lot so that gives me some flexibility. But I love sperry top siders. I can't wear their loafers because my arch is too high but all of their lace up styles are adorable and very professional. I also have a few pairs of Hot Chocolate mary janes but I 100% need insoles for those.  I have recently discovered Betsey Johnson's rhinestoned sneakers, very comfy and super fun.  The penny loafers are taking a lot of breaking in though so I would not recommend if you're on your feet much. Keds also have a lot of cute options
[k3g9lql] (score 1, diepte 0) I’m a big fan of the more polished looking Birkenstocks but these wouldn’t work in a super formal environment. I’ve also had good luck with sperrys but I live somewhere coastal where they’re considered appropriate for any occasion.
[k3h86oy] (score 1, diepte 0) https://www.bionaturashoes.com/
[k3ivhoe] (score 1, diepte 0) Kuru shoes or oofos!

