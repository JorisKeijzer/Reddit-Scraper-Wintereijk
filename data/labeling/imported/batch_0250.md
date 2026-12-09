# Label-batch batch_0250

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
Schrijf het resultaat naar `batch_0250.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1rylbqq, p5my24, gvv6cv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1rylbqq ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-03-20  SCORE: 24  REACTIES: 46
TITEL: The best shoes for standing all day?
POST (source_id=post):
I work long shifts and get really bad foot pain! I even get painful bumps on the side of my feet that make it unbearable to stand after a few hours only. I'm looking for shoes that I won't have to replace in 6 months. I move a lot! :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[obfcrfo] (score 27, diepte 0) I’m a lab tech and I walk/stand constantly at work. If you’re using your shoes as much as you say you are, replacing them every 6 months would actually be a good thing. Wearing shoes that are worn out / not supportive even if they look like they’re in good shape is terrible, ergonomically. I’m not sure the timeline matches with what your realistic work life is. 

I wear On Cloud (sometimes with an insole). They’re lightweight and cushiony but also supportive.
[obfwvfv] (score 23, diepte 0) Prioritize shoes with a wide toe box to reduce pressure on those painful bumps.
[obfdaup] (score 13, diepte 0) Check out Dansko shoes.
[obgvoxf] (score 11, diepte 1) I’ve read that having 2 pairs and cycling between them so they have the chance to dry out completely before being warn again is good too but I always forget which ones I’ve worn the day before. I’ve had good luck getting fitted at running stores, they know what they’re doing!
[obfah1q] (score 7, diepte 0) dude those bumps sound like bunions or something similar, might want to get that checked before dropping cash on expensive shoes. that said, i've been on my feet mixing tracks for hours and swear by my redwings - they're pricey upfront but mine are going on 3 years strong
[obg2h83] (score 7, diepte 0) Definitely Hokas, the high stack height makes them super comfy
[obhsu8x] (score 6, diepte 1) Waitress, I take approximately 15,000 steps a day. 

My feet/legs/back have hurt after a shift since I was 14 years old. A couple of years ago Dansko released a model that actually fit my foot. 

I have ZERO pain after a shift. I’m 44 now. It’s amazing.
[obh4qfj] (score 5, diepte 0) If you have a running store near you, they often have assessments they do to match you to a shoe based on your gait and needs. I did one that had a cool 3D foot scan after. Ended up getting Hokas with custom orthotic insoles
[obforj3] (score 4, diepte 0) Get some custom orthotics. Then find some shoes they fit.
[obftq6f] (score 3, diepte 1) Dr here, this is the way
[obhl340] (score 3, diepte 2) I currently wear cloud 5 but they’re discontinued ☹️ they have a cloud 6 but they don’t feel as comfortable for my feet. So I will be ok the hunt for a new model soon.
[obffbt9] (score 3, diepte 0) Brooks Ghost Max. Obv get yourself fitted properly.
[obg9z69] (score 3, diepte 0) I’d recommend at least two pairs of different, good quality shoes and/or boots. My feet get “bored” of wearing the same shoe day to day so I swap between shoes all the time, this has the added benefits of spreading out the wear and giving the shoes a chance to dry between wears. 

A lot of people are recommending big foamy running shoes which I personally can’t stand (no pun intended) to stand in. They’re also basically disposable, runners will swap them out after a few hundred miles, the foam just goes flat and it’s on to the next £150+ pair. 

If you are standing relatively still all day you want to stand on a stable, supportive platform. Not soft bouncy foam meant for forward motion. 

I personally swap between adidas sambas with super feet insoles and a pair of redback boots most often. If I need to stand on a ladder for long periods I have redwing work boots (I can’t remember the model right now) having a bit of a heel and most importantly a shank makes standing on a ladder much easier on the foot, it’s like carrying a wider rung with you.

It’s also worth checking your shoe size again, I’ve seen a lot of people wearing way too small of shoes. Any good shoe store will size you up and bring out a bunch of different shoes to try on.  

And don’t sleep on insoles, I thought my Adidas were cooked until I put those superfeets in there and they’re  my most comfortable shoe now.
[obfaotd] (score 2, diepte 1 OP) they're not bunions i dont think! they aren't very noticeable, the kinda feel like under the skin masses idk
[obiy6mc] (score 2, diepte 2) I did this with some Red Wing dress shoes...a black pair and a brown pair.  Made it much easier to cycle...and the Red Wings seriously lasted over ten years.

Can't speak to their quality at the moment, however.  I ran an IT Help Desk, so there was a lot walking involved...
[obfd35v] (score 2, diepte 0) Hokas
[obgmtxk] (score 2, diepte 1) They also make wide shoes, which would be helpful if those painful bumps on the sides of OP's feet are bunions.
[obhrcz0] (score 2, diepte 1) Shoes that come with wide or extra wide options are really good
[obgggp1] (score 2, diepte 0) Brooks Ghost sneakers are a great pick. They have lots of cushioning, good support, and hold up well even with heavy use.
[obgle2t] (score 2, diepte 0) New balance 1080's or new balance 990v6, also, asics gel-nyc. Those are the best
[obhddz9] (score 2, diepte 1) I second this. I love my Danskos but I’ve heard other people say they hurt their feet. Going to a place that has people trained to match your foot to the best fitting shoe will help you find that shoe that’s best for you.
[p5jpg5k] (score 2, diepte 1) Yeah I have these as slippers, these things are underrated!
[obm23ou] (score 2, diepte 0) SAS shoes - they’re ugly but they work
[pbp28vj] (score 2, diepte 0) For long shifts, I’d start with getting your feet measured for both length and width, and finding shoes that don’t press against those painful spots. Since the bumps make standing unbearable, getting them checked by a podiatrist would be worthwhile before spending more on footwear. Ask about durability and whether the soles can be replaced when comparing shoes. If the podiatrist recommends custom orthotics, Stride Soles is one company to compare. I’m not affiliated with them. The priority is finding out what’s causing the pain so you’re choosing shoes and inserts for the right reason.
[obfa2b9] (score 1, diepte 0) Hello /u/benniezun! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[obgxk79] (score 1, diepte 2) Might be something called mortons neuroma.
[ogeiwnj] (score 1, diepte 2) I hope you can get things checked out soon. I had a similar **painful** issue. X-rays revealed bone spurs on top of my foot and acquired fallen arches.  A steroid shot, overpriced, ugly ASICS, and expensive  insoles and I now walk/ stand pain free for about three months between shots. ( Btw: I am on my feet for about 9 hours daily.)
[obgu4ag] (score 1, diepte 1) Any particular model?
[ormg12c] (score 1, diepte 2) That’s why I put a blue piece of yarn tied to the laces on one pair of sneakers so I can keep track of it.
[p68op8r] (score 1, diepte 1) I wear on clouds for my OR clinical specialist job with inserts and they are the worst thing ever,
[obffnln] (score 1, diepte 0) kappa!
[obfp3oe] (score 1, diepte 0) ASICS, Hoka’s are too soft. It’s like walking through sand. ASICS hands down.
[obkh06s] (score 1, diepte 2) It's just a shame that big brands don't really make many options like this.

New Balance are the only brand I have found that do this, but the selection was unfortunately extremely limited and I didn't like the look.
[ocswm5r] (score 1, diepte 3 OP) i actually ended up getting a smaller size in the men's shoes! that way it gave me, a woman, a wider show while still being my size! i went for running shoes :)
[obg98e9] (score 1, diepte 0) Look at shoes for FedEx, UPS, USPS, Delivery drivers. They often come as super sturdy and cushioned shoes. Standing for looong periods with not movement is ultimately bad so be sure to move your legs around regardless.
[oorfwuv] (score 1, diepte 1) Usps shoes have to be leather and that limits alot of comfortable options for the general population!
[obgcc2e] (score 1, diepte 0) i'm loving comfy sneakers here, cobblestones demand good soles
[odfxn71] (score 1, diepte 1) Hoping the upcoming ghosts max 4s have better color options. Brooks be so ugly but so comfortable
[obh2p2k] (score 1, diepte 0) I’m a big fan of the Nike Vomero 18.
[obh3afw] (score 1, diepte 0) I have osteoporosis and have broken bones in both feet just walking. The best shoes I've found that are both comfy and protective are on cloud cloudmonster and another model, but on clouds are the best!!!
[obh9la0] (score 1, diepte 0) Birkenstocks if possible. I promise you will not regret it
[obh9qvz] (score 1, diepte 0) I would wear good leather shoes with a heel for a few hours in the morning then swap them for ON or HOKA in the afternoon or even OOFOS depending on context. I wouldn't start with cushioned sneakers
[obhbdrd] (score 1, diepte 0) New Balance 990
[obhfl7h] (score 1, diepte 0) Dansko or Sanita clogs. They last way longer than running shoes without wearing out, because the sole isn't a soft cushion meant for high impact. It is a stiff sole meant specifically for standing and small amounts of walking, which in turn resists wear and breakdown more. 

Also, stretch at the end of each shift! Calfs, hamstrings, glutes, hips, feet, and back.
[obhkqxm] (score 1, diepte 0) I regularly work 16hr days/evenings, about 25-30k steps per 16/hr.

Start with a good compression sock.
I have a few favourite shoes - Asics gel kayano and Nike Vomeros. Some people like Hokas, they're okay but they weren't THE shoe for me.

I usually alternate pairs. I have a boot dryer from Costco I throw them on. I also use a doctor Scholl's foot powder in my shoes to keep them dry and fresh.
[obhxun3] (score 1, diepte 0) Adidas "cloudfoam" in the cheapest format you can find. Buy ten pair and swap em like furnace filters. Also look into standing mats if you stay in a workspace -- your employer will likely add this if you ask for it. 

[https://www.adidas.com/us/cloudfoam](https://www.adidas.com/us/cloudfoam)
[obhy5fs] (score 1, diepte 0) Orthotics inserts. They cost big bit the are worth it. Extended benefits often reimbursed the cost.
[obj90r9] (score 1, diepte 0) Hoka
[obk8iew] (score 1, diepte 0) I technically work a desk job…but it’s on a military base in gigantic hangar and we do shop work and all sorts of stuff. I’m on my feet walking constantly usually 10-15k steps during my world day. 

I switched to quality boots. Currently Jim green. Big wide toe box. Break in super soft and mold to your feet. Nothing in my entire life has felt this good. 

That being said I don’t need a safety toe but I do need durability, and that comes with weight. It’s a trade off. 

I cannot recommend Jim Green enough in the buy it for life foot wear segment. No foot wear ACTUALLY is buy it for life, but holy cow, they build their shoes to be serviceable. A new sole is like 20 bucks and another 30 at a cobbler.
[obkvewf] (score 1, diepte 0) I bought some Altra trail running shoes years ago that have been my workout and camping shoes. They are far and away my favorite shoes.
[oc141at] (score 1, diepte 0) When I was a bartender I had this issue. Final solution was outdoors shoes. Whether hiking boots or backpacking shoes, both are meant for long term use & comfort in an environment where you cannot have foot issues.

I still use them daily, with my last pair lasting me ten years. I only replaced them because the tread had completely worn off. They were still waterproof (side bonus). Worst case scenario is to add a gel-sole insert occasionally.
[ocmthtb] (score 1, diepte 0) I used to work security so I know how it feels to be on your feet for so long. Unfortunately for me, I didn't find my Atoms shoes until after I switched careers, but they're the most comfortable shoe I ever owned. Outside of that, wouldn't be crazy to use a running shoe to stand in, those are built with some thick bottoms that'll give you that support you're looking for!
[ocxyfvb] (score 1, diepte 0) Adidas, with better cusion sole, to help stand for a longer time.  For running Nike is the best.
[od9g8pm] (score 1, diepte 0) Although crocs are very lightweight and comfortable to stand all day but my institute does allowed to wore that's why I use Brooks. It is very comfortable for me to stand all day.
[oeyrbh4] (score 1, diepte 0) I have been using brooks for couple of month because my work place does not allow to wear crocs. These are very comfortable for standing all day.
[ohe59l0] (score 1, diepte 0) had the same issue with bunions omg. deflorance cloudea helped me get through full shifts finally
[oipa7ts] (score 1, diepte 0) tbh the main thing you’ll want when standing all day is support, so look into shoes ([like these](http://youtube.com/post/UgkxdmjmUPzSsMeHv7TQzh017vKko5gntXIM?si=jyMquD1VMXFc7zd_)) that are specifically for all day wear and have a decent thick midsole that absorbs shock. Also make sure the fit is comfy but not tight, and for longer wear, go for breathable materials like mesh.
[oklh17l] (score 1, diepte 0) Crocs are more comfortable than shoes for standing all day but unfortunately my institute does not allow me to wear them That's why, I used brooks, they are very comfortable for standing all day. Honestly I also run with them.
[papvf54] (score 1, diepte 1) Same here
[pceucoi] (score 1, diepte 1) Crocs feel like give up shoes, and I outright refuse to even put them on my feet.
[othkr5x] (score 1, diepte 0) I am working in a production company so often need to stand all day for work, that's why feet get pain everyday. Once a friend tol me to use hoka, these are very comfortable to wear all day avoiding pain in feet.
[otrcwb1] (score 1, diepte 0) Most shoes / boots only last six months or so if you work and stand in them all day. If you're on concrete try full length boots with firm, supportive inserts and vibram, soft rubber, or gum soles. 

The inserts can be replaced. The soft soles won't last as long and will require buying new boots. But they are easier on your feet. 

Walmart used to sell several different boots with soft(er) soles for around $60.00 Although it's been a while since I've needed full boots and I didn't see the ones that I used to buy when I looked recently.

If you get boots with stitched soles you can get the soles replaced. Expensive boots like Red Wings come that way but they don't last any longer than regular boots. They can just be re-soled because they are stitched.

&nbsp;

Make sure that you're wearing boots or shoes that fit properly. And that they breathe properly.

&nbsp;

You can also try buying boots that are slightly too large and wearing extra thick socks. I buy extra thick work socks from Amazon. If your feet are size ten or larger make sure you get socks that go from size 10-13 not size 7-12. The smaller ones are just size sevens that will be stretched beyond their capacity as soon as you put them on.

&nbsp;

Consider changing your socks midway through your day. I used to carry an extra pair of socks and change them after eight to ten hours or when my feet started to get sore. That would give me a few more hours before my feet hurt to the point where I had to stop.

You could do the same thing with your shoes / boots. Swapping out for a fresh pair midway through your day. The inserts in the fresh pair would not be crushed down. And the used pair would have time to recover before being used again.

&nbsp;

See someone about the bumps that pop up. They may be a sign of something that requires attention or that can be treated.
[ovud0ri] (score 1, diepte 0) Hoka is the best especially the bondi 9
[owve06t] (score 1, diepte 0) I have been using hoka for more than 1 years, these are very comfortable and durable. Moreover crocs are also very comfortable to work and stand all day.
[oxr6ej7] (score 1, diepte 0) Amberjack. Been super comfortable for me. 1 year now. The material is great, they last a long time.
[oxssmdq] (score 1, diepte 0) Shoes for bad back
[p8toyus] (score 1, diepte 0) a lot of the advice in here about getting fitted and rotating between two pairs legit, wish more people did that instead of just wearing one pair into the ground. one thing I'd add: those bumps on the side of your feet could easily just be your shoes being too narrow in the toe box, not necessarily a bunion or anything medical. a lot of standing-all-day pain actually comes down to width, not just cushioning, people obsess over foam softness and forget that a shoe that's slightly too narrow will create pressure points no matter how nice the sole is.
if your job lets you get away with a slightly more casual shoe (not everyone needs a full-on work boot or running shoe), something with a wider, low profile fit can honestly be a relief for your feet after a shift in stiffer shoes. I [prefer these](https://dgwqk2vd43ry.cloudfront.net/?q=reddit.QueryHub1344/the_best_shoes_for_s),, in rotation for the days I'm mostly standing still rather than power walking, since the flatter sole gives a stable base instead of that bouncy foam feeling some people mentioned hating.
either way, definitely get measured again if it's been a while, and don't ignore that recurring bump if it's painful, worth a quick look from a podiatrist just to rule out anything structural before you sink money into shoes.
[pd7dyiy] (score 1, diepte 0) Hokas were amazing for about 6 weeks.  Then I noticed, because of the way I walk and stand, the outside edge of the sole had completely collapsed forcing my feet to constantly fight to stay on the soles or they slide over the edge and roll my ankles.   For the price, 6 seeks wasnt worth it.  Now im back in my previous pair.   What ever shoe I get this time will have room for the Red Wing moldable inserts though.   Bake them for a minute and stand on them so they form to your feet.      Literally saved my back.
[objmcrl] (score 0, diepte 1) Sanita is similar.  I prefer Sanita.
[obg6whz] (score 0, diepte 0) Hey, have you tried Hoka One One shoes? They're super comfy and great for long shifts. Your feet will thank you! 😊
[obhgsuj] (score 0, diepte 0) INSOLES/ORTHOTICS!! (yes, I'm yelling). Shoes alone are not enough for proper foot health/support. 
Ideally, a custom made orthotic will be the best solution but they are a) expensive and b) reliant on finding a good podiatrist. A very reliable solution are off the shelf Superfeet insoles, I've been using this for years in all my heavy use daily footwear and sports shoes.
With a pair of insoles to stabilize the foot, you can actually extend the life if the footwear by reducing the internal wear from when your foot moves around.

The footwear - avoid lightweight/foamy running shoes (especially On Cloud, jfc). These are designed for short interval activities, and lightweight does not equal BIFL.
Look instead at hiking shoes or maybe trail running shoes. Hiking shoes are designed for longer period activities and have higher density foam and more durable fabrics, both of which will last longer. Trail running are in-between hiking and running in terms of support/durability but there are often more options available (and more sales/bargains to be had).

Brands: Scarpa, La Sportiva, Keen, Meindl, Hanwag, Lowa, Salomon
[obfpgic] (score -2, diepte 0) i'm a separated dad, my feet kill after standing

=== THREAD p5my24 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-08-16  SCORE: 10  REACTIES: 45
TITEL: Plantar Fasciitis - I think I'm screwed. Need some words of wisdom.
POST (source_id=post):
tl;dr at bottom

Hi,

I got into minimalist shoe and barefoot lifestyle this year. I started wearing Lems all day every day. I loved it and I had no pain whatsoever on my feet. It was amazing.

Back in June I took a few long barefoot walks and developed plantar fasciitis. Big mistake... Started with heel pain but now mostly on arches and mid sole. Took a lot of breaks and did a lot of stretches but the pain all came back when I went back to work recently.

I talked to my podiatrist and he diagnosed me quickly with a mild case of plantar fasciitis. He's very assertive about his anti-minimalist shoes and the importance of having strong cushion and support. When he saw my Lems he almost passed out. He mentioned custom orthotics about 10 times as well.

For now I'm just assigned to do frozen water bottle rolling on feet and calf stretches. I also started wearing my "normal" shoes again with like 2 inches of support and cushion. I hate it so much but it at least helps with pain relief. The doc is very certain that his method of treatment works for most people so I'm gonna shut up for now and follow his directions.

I'm just really sad about all this because I'm advised not to wear minimalist (at least for a few months) by a podiatrist. I don't know where to go from here.

I will appreciate any discussion about this topic. Thank you.

tl;dr: started wearing Lems this year all day every day and loved it; took a few barefoot walks in June and got plantar fasciitis; podiatry suggests I stop minimalist (at least temporarily); I'm now depressed.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h977t2w] (score 11, diepte 0) Have a read of Katy Bowman’s book on foot pain or the resources on her website, Nutritious Movement (also loads of podcast episodes available). Also have a look at the Correct Toes website, this makes interesting reading - you’ll have to draw your own conclusions https://www.correcttoes.com/foot-help/foot-conditions-and-problems/plantar-fasciosis/#contentArea

(Most) Podiatrists have one way of looking at things. I had pain for years, alleviated by orthotics, until I decided I was going to address the root cause. For me I really had to look at how I was walking - overstriding and kind of falling into my feet using gravity rather than using my glutes to move my legs. And then later how I was running. You’ll need to figure out your thing, but don’t be disheartened, you’re just near the start of your journey and there will be some bumps in the road! It takes a bit of time to retrain yourself to use your body differently and it’s trial and error.
[h98k32j] (score 5, diepte 0) Don’t get sad because you can’t wear minimalist shoes. Get well and stay positive. Everyone’s biomechanics is different. Think of it this way: you spend years in regular shoes. You switch to minimalist shoes for 1 year and start to have pain. Why? You haven’t developed those muscles, ligaments and tendons that are necessary to support you in minimalist shoes. It takes years to make the transition. My foot is fine when wearing regular shoes but the moment I start to wear minimalist shoes, I have plantar fasciitis pain. This simply means my biomechanics is altered such that my foot is weak and cannot sustained all the repetitive forces. My advice is: find your goal. If you want to find the root cause and readjust you faulty biomechanics, spend the time (years). If you want to enjoy pain free now and not stress about barefoot, wear normal shoes. 

One other thing I found is that walking unshod actually resolve my plantar fasciitis. That thin piece of rubber in minimalist shoe seems to cause me load my foot differently. So bottom line is try some unshod walking to find your gait.
[h984nqb] (score 4, diepte 0) I would strongly recommend going to see a physical therapist to evaluate and treat you. Your feet, your hips, how you walk and how you stand should all be evaluated. You deserve better than having someone push on your plantar fascia insertion point and calling that an evaluation. You also deserve better than being told that you need to pay for and wear custom orthotics and thick soled shoes for eternity. To me, it sounds like you may have done a little too much too soon with the minimalist and barefoot walking, but that doesn’t mean you can never return to it. A PT is who you need to see to get back to what you want to do!
[h988iat] (score 4, diepte 0) Did anything else change for you? I developed plantar fasciitis (that I'm still dealing with) at the start of COVID lockdowns, and I traced it to three specific changes:

1. No more cross-training (no need to bike commute, and the climbing gym closed)
2. Going around the house barefoot on hard floors all day (used to wear Vivos to work where there was thin carpet)
3. Less walking each day (on days that I didn't bike to work, I walked 40-ish minutes to/from the bus stop)

Sure enough, this summer when I started biking more and the gym opened, my symptoms improved. In the last month I've stopped going to the gym again, and symptoms are back, even though I'm running less. 

For acute relief, I find pushing a golf ball into my heel with my hand is more effective than the frozen water bottle-- I can focus on the problem areas better, and get better pressure on the sides. I can also sit and do this at my desk during zoom calls.
[h976jtb] (score 2, diepte 0) The only thing that matters is whether you are undergoing a protocol that is best suited for healing and return of full function. If that's what you currently do, then simply accept the protocol.  

So, is stretching the best? Alternatives to consider are some form of active recovery: 

https://www.reddit.com/r/PlantarFasciitis/comments/p4zq71/cortisone_shot_as_a_way_of_confirming_pf/h92qed9/

https://www.sportsinjurybulletin.com/tendinopathy-new-thinking-on-an-old-problem/
[h97b29k] (score 2, diepte 1 OP) He only pushed on my fascia to confirm pain area and did nothing else to evaluate my feet.

During my barefoot walks I remember accentuating my forefoot strike more than usual; I think I was experimenting with that walking style for some reason. I never really tried it in Lems. I don't know if that's related to PF or not.

I'm planning on doing what he told me for 6 weeks and then I might see someone else then...
[h97jahe] (score 2, diepte 2) I think next time try a different one, or go armed with questions like "how do I strengthen my feet so they can support themselves?"
[h97wpt4] (score 2, diepte 0) I had it. Running barefoot or in Softstar Mocs for years - 20-40 MPW. One day my heel hurt and it didn't go away. After a few weeks I went to the Dr. and he said, "It'll likely clear up on its own after about a year." 

I switched briefly to some Hokas and dialed back the mileage a bit. If it hurt badly, I took the day off. Started doing some targeted yoga stretches for 30-40 minutes after every run. I felt like that helped a lot. 

Several months in it kind of faded away slowly. I still run in flat/thinly padded shoes, but I rarely run in the same shoes 2 days in a row. I'm not sure what one thing I did that made it fade away, but it did. It was inconvenient and annoying and slowed me down a little, but I was far from screwed - hopefully your experience is similar or better. Trail running on varied terrain seemed to help too. 

Hope you get it worked out.
[h981g6s] (score 2, diepte 1) Damn I'm the same lol.

What kind of things were you prescribed to do? How are you doing now?
[h9j8fi5] (score 2, diepte 3 OP) I admire your positivity. I started normal shoes this week after wearing Lems for a year and it feels so terrible. My feet can't breathe and I hate being forced to walk in a certain way due to 2 inches of shoe sole.

So were you diagnosed by a doctor and given tips or are you just doing your own research and stuff? I'm also getting the night splint and hoping it helps. My doc just tried to get me to buy custom orthotics  so I"m gonna try a different podiatrist. This doctor didn't seem concerned at all and it kind of unsettled me.
[h99ug8j] (score 2, diepte 0) I had mild plantar fasciitis when I started barefoot running. What worked for me was using a therapy ball (you can use a tennis ball as well) and rolling it like a hard massage under your feet twice a day. Excessive calve stretching is good too, increasing mobility in your calves will help absorb more impact rather than placing all of it on your feet. Ice your feet twice a day, and also work on ankle mobility. I use tiger balm as well, but I think that’s a placebo. 

I wish you a quick recovery.
[h9anp82] (score 2, diepte 0) Injuries suck.. take heart! Listen to your body! Don't force it to do anything...gentle encouragement... barefoot running is "exploration"
[h9b5qhu] (score 2, diepte 1 OP) Yeah I'm back to 'normal' shoes for now... I'm just so discouraged because I hate these shoes.
[h979548] (score 1, diepte 1 OP) Does tendinopathy apply here? Isn't PF a ligament?
[h97bb85] (score 1, diepte 2) It's a ligament yes. There are differences in the matrix, and tendons have more parallel structure. But they are not that much different. And practically you see similar exercise protocols are used for Achilles as PF.
[h97f49y] (score 1, diepte 3 OP) The big issue I have is that there is a clear divide between the podiatrists and us here on the Internet. And I don't know who's right.

My doc told me to avoid calf raises but then your link is an exact opposite of his advice. Let's say I follow the active recovery, and then if on my follow-up appointment I feel like crap, do I confess to him that I didn't follow his advice?

I will try to see a few therapists and get their opinions as well.
[h97mn1c] (score 1, diepte 4) Hard to say what he is thinking. Perhaps he considers that a mild and recently developed case is better handled with stretches. It may be the success rate there is good. If on the other hand he doesn't believe in active recovery, on that I would think he is wrong.

Did he give you a timeline for expected recovery? If it's acceptable, then maybe it's worth doing. Or study it more. Maybe there are better studies, comparing stretching and exercise. 

Of course you should tell him what you've done. I don't think that's so unusual.

Ultimately it's your foot and your decision.
[h97oyg5] (score 1, diepte 5 OP) He said he follows his guideline strictly and that it works for most people. I guess I trust him.

I'm seeing him again in 6 weeks after my stretching and bottle rolling, and he said next step if I don't improve is a custom orthotics, and then cortisone. I plan to try a different doctor if I don't get better in 6-8 weeks.
[h97t6yn] (score 1, diepte 6) Right, guidelines probably take 10-20 years to incorporate newer research. But anyway, you got two conservative treatments that probably both work. And you know what caused the problem. So prospect should be good to get back to normal.
[mq7wqj5] (score 1, diepte 1) Super late reply but since this is a top post when searching plantar fascia, I thought I would emphasize the part about being mindful how you walk. You can’t just throw barefoot shoes on having worn normal shoes all your life without consciously modifying how you walk. I wish more physical therapists knew how to help rehabilitate feet for barefoot shoes, but because it’s not a service you can easily get, you need to do and learn a lot yourself most of the time.
[h978t4p] (score 1, diepte 0) I would be interested to know if your podiatrist thinks there is anything specifically abnormal or wrong with your feet specifically, as plenty of other people barefoot happily all their lives without the need for custom orthotics, arch support etc. Perhaps you have an issue that separates you from them, but if not it sounds like he is just set in his ways. 

Honestly your podiatrist works for you. You are paying this person. You have told him your goals (pain free in minimalist shoes / unshod), and asked him to tell you how to get there. If he's unable to do that, try someone else. There are plenty of professionals out there with a much better minimalist philosophy.

You might need firmer/thicker shoes for a few weeks to rest your feet, but then you need someone who can give you the techniques and advice needed to get back to healthy, functional, load bearing feet.

As for the cause of your PF, it sounds like you did something differently in those long barefoot walks than you've been doing in your lems, as your lems caused you no issues. Perhaps you just needed to ease into it more slowly, or perhaps it was a form issue. I usually find that walking unshod or in very thin sandals gives me the feedback I need to identify any form problems (for example a bruise on part of my sole I'm landing too heavily on).
[h98175w] (score 1, diepte 1) Hoka is one of those insanely thick soled shoes right?

How bad was your pain during those months? Only mild or sometimes even severe?

Did you do any stretching/exercise/massage routine or did it just go away with time?
[h97z8t5] (score 1, diepte 0) Did you have any pain or other issues when you switched to barefoot? Barefoot can be incredibly helpful for some folks, especially people with bad running form / strike patterns or a history of stress fractures. But for others, it may not help them and can actually lead to injury.

Try to listen to your body and let it guide you vs the “gospel” of what is right. Slow slow slow when getting back out.

Check out the Matters of the Foot episode on the Science of Ultras podcast. They review what the latest research has to say on this subject
[h9a8jh2] (score 1, diepte 1 OP) At first, tight calves. Then it went away. And that's about time when I tried barefoot walk and injured.
[h97zaml] (score 1, diepte 0) I’m in the same position. My physio said they saw a huge increase in plantar fasciitis when everybody went through the barefoot running trend a few years ago.
[h981r4u] (score 1, diepte 2) Weirdly, I only started to get the PF symptoms after I started running less. I took a couple of weeks off abs that’s when it got worse. Physio told me to do calf raises with a towel under front of foot, and massages with a ball. She said no need to stop running, just do the strengthening exercises. It’s still sore after a few weeks, but I think it’s getting better
[h986ubl] (score 1, diepte 3) That's so crazy. When I got diagnosed, the doctor told me to avoid any strengthening and stick with bottle rolling and calf stretches.
[h9885sa] (score 1, diepte 4) Those calf raises are the same as what I’m doing to strengthen my feet though
[h9884s7] (score 1, diepte 0) Yeah , Hoka is the really thick soled trail runner. There were days in the first month I'd have called it severe.  I probably only ran a few times that first month and I may just taken 3-4 weeks off early on.  Then I started back with 1 mile every other day and finally worked back up to two,  then three. It was slow for sure.  The yoga stretches called "warrior 1", "warrior 2", and "downward dog" seemed to really help me (ymmv). I was determined to fix it in less than the year the doctor gave me,  and while I was running again way before the year was up, it probably took 10 months for me to be really pain free and running 6 miles quickly (for me anyway) again.  The rolling on the frozen water bottle did nothing for me. I bought some goofy toe-spreader things too. Maybe it helped.  Nothing conclusive.  Bought a foam roller and rolled my calves every night before bed. That made my legs feel better,  but I have no idea how it impacted the PF. I tried too many things all at once to be able to say,  "Oh yeah,  that's what fixed it for me. "
[h9evjcn] (score 1, diepte 1 OP) So what do you do now? Do you wear mostly normal shoes or minimal? Different shoes for running vs working?
[h9h8e38] (score 1, diepte 2) I wear mostly normal shoes for work. I walk after dinner unshod for limited distance, e.g. one mile. For running, I wear neutral trainer with traditional 8 to 10 mm offset. I tried to run or even just jump rope unshod, my foot will respond with minor pain next day. So for now, I’m not gonna force my weak foot to high impact loads like running. I found wearing splints at night helps stretching the plantar fascia and my condition improves. But the moment I load my foot unshod, the pain comes back. After trying for 4 months, I decided to dial back training with minimalist shoes. I still lift weights unshod and rowing on a erg with Vibram toe shoes. 
I guess since you were fine wearing Lems for a year, may be let your foot heal with a regular pair of shoe (unless you can be unshod most of the time). Plantar fasciitis can linger on for a long time. I get frustrated as well wanting to ditch regular shoes but gets these set backs when going minimalist.
[h9lzlh2] (score 1, diepte 4) My PCP took a bunch of X ray and concluded there is no stress fracture. Got a referral to a orthopedic surgeon who told me that I have Morton’s toe (second metatarsal is longer than the first) and the only cure is to surgically shorten the second toe. And there will be complications from the operation. Conservative treatment is similar to what you have seen: orthotics, splints, PT, etc. The funny thing is my right foot is the same but never developed plantar fasciitis. So I suspect there is imbalance and asymmetry leading to compensation in my problematic left foot. 

After spending hundreds on PT and I still cannot carry out light exercises for months. I reached a point where I bought a used text book on kinesiology and started educate myself. I learned a ton about biomechanics and start to pay attention to walking and running gaits. Since then I have been incorporating glute strengthening daily and leg strengthening weekly. Foot problem is complex and the only way is to be patient and listen to your foot. I know people have many opinions on forums but everyone is different. We just need to work with what we have and find a solution. Right now I am pain free despite wear a extra wide neutral trainer with 10mm offset. I limit the amount of time wearing minimalist shoes and stop the activity the moment I felt pain.
[kduptnr] (score 1, diepte 5) Hey, any update on what shoes you wear and for what purpose? Your symptoms sound eerily similar to mine - I'm totally fine walking and working out totally barefoot, but the second I put on barefoot shoes I start to get foot pain. It can happen from 5 minutes of walking around. I tried running even in Hokas to have a lower drop shoe, but everything besides a shoe with arch support seems to hurt.

I also have a longer second toe to first toe.
[mq7y4hf] (score 1, diepte 1) Late reply but this happens to me. My right “good” foot sometimes has plantar fascia pain, but my left is more adapted to barefoot shoes. It just takes time and a good amount of mindfulness of how you walk. It’s been worth it though because the issue with my left foot before was so much worse.
[h990do6] (score 1, diepte 0) You can continue running even if you have plantar fasciitis.  But you must buy running shoes that are specially made for plantar fasciitis.   
You may look here: [https://www.reddit.com/r/PlantarFasciitis/comments/p5wi5c/dont\_let\_plantar\_fasciitis\_to\_stop\_your\_running/](https://www.reddit.com/r/PlantarFasciitis/comments/p5wi5c/dont_let_plantar_fasciitis_to_stop_your_running/) where you will find running shoes for plantar fasciitis
[h99qfke] (score 1, diepte 0) Are you sure you have PF and not policeman's heel? (they are often confused and used interchangeably). If you go walking long distances and heel strike, you'll bruise your heel pad. It hurts like hell. It also takes a long time to heel.
(12 reacties met lagere score weggelaten)

=== THREAD gvv6cv ===
SUBREDDIT: r/Frugal
DATUM: 2020-06-03  SCORE: 22  REACTIES: 45
TITEL: [Beauty Tip] I experience a lot of dry skin under my feet and products are quite expensive. Does anyone have a tip for a frugal home remedy?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fsr2htq] (score 31, diepte 0) Well, first go to your doctor just to make sure it isn't a form of foot fungus.  You may need fungal cream.

If it's just dry feet, this is what I used to do when I had cracked feet as a teen.  Vaseline at night.  Put socks on.  Sleep.  Shower in the morning and then apply lotion.  I stopped wearing sandals (because it just caused more dryness/cracking) and only wore shoes with socks.
[fsr3ewk] (score 14, diepte 2) Yup. Socks over the Vaseline. 

It does feel weird, to be honest. And it takes time to get used to it.  Your socks may be gunky afterwards, so you may want to do a quick handwash before throwing in the laundry.
[fsr5wi7] (score 14, diepte 0) Coconut oil and a pair of fuzzy socks before bed. And always some kind of lotion after showering. When your skin is damp it’s most receptive to being moisturized and is also most prone to becoming dry from transepidermal water loss.
[fsrstcb] (score 13, diepte 0) Hi, former pharmacist here with some inside medical info. The trick with helping dry skin is to seal it from the air so it can hydrate from the inside out. So fatty substances like vaseline are a great idea! I would not recommend oil, as that will give only a thin layer and you really want a nice cover that will sit on your feet for a while. Also, you don't want to cover your skin for too long, as it is also important for it to be able to breathe. So slathering your feet in vaseline, vaseline/paraffin mix, lanolin or even butter for the night and washing it off in the morning is a good idea. Use a gentle soap though. And if it doesn't get better after a week or two please visit someone whose medical knowledge is more up to date than mine. You could also consider paying a visit to a pedicurist and treat yourself!
[fsrh4ie] (score 8, diepte 0) Get a large green nylon scrubber pad and leave it in the shower.

After you've showered and your foot calluses are soft, massage them gently with the green scrubber. Do this a little every time you shower, and your dry skin will stay soft. Go easy at first, you can take off too much.

When you're done, sprinkle a little comet on the shower floor and skate around on the green pad. Do this a little every time you shower, and you won't get scale and mold on the tile.

Rinse the comet out of the scrubber and it will dry out clean and disinfected.

You did say 'frugal'.  Comet is dirt cheap and green nylon pads last forever. :)
[fsr4bvy] (score 7, diepte 2) You could also use any kind of oil. Simply use the one you have for cooking. Or buy a cheaper one if you cook with higher quality oil. 

Personally I think Vaseline feels terrible on the skin and is really hard to wash off (so you would need lots of soap and time which can also get expensive)
[fsrg54i] (score 6, diepte 0) Get a pumice stone to remove dead skin. My daughter and I use weekly after soaking our feet.
[fsr2ouu] (score 5, diepte 1 OP) Thanks! I will try that. I've always had dry feet. That's an excellent tip. Do you put socks over the Vaseline at night?
[fsr8iuo] (score 5, diepte 3 OP) Thanks!
[fsrn9bt] (score 5, diepte 2) I'm a big fan of green scrubber pads.
[fsri1dv] (score 5, diepte 0) Foot file. Personally, I give it works best when my skin is dry, then I file down the dry areas (do it over the tub so you don't get dry foot skin everywhere), slather some thick lotion of choice on your feet, and rinse off the file so it's clean for next time.
[fssurju] (score 4, diepte 4) I do this, too, but I wanted to add that -- if you're like me and can't stand having socks on at night -- it works equally well to put it on prior to putting on your socks for the day.
[fss2lnm] (score 4, diepte 1) Lanolin is a life saver! Got it for breast feeding, now I use it on eczema for me and the kid! It's a little greasy though, so I only use it when it gets bad. Curious on what you think of baby oil? I've used it on my feet in the shower and it works really well (also for cradle cap, it was the only thing that worked).
[fss2cqc] (score 4, diepte 0) It's not a home remedy, but Bag Balm is amazing and only like $10 for a large tin.  Main ingredients are lanolin and petroleum jelly. Totally magical for dry hands n feet.
[fsryomk] (score 3, diepte 3) Even Crisco shortening  would do it.
[fsrbj5p] (score 3, diepte 2) Yes coconut oil
[fssapuc] (score 3, diepte 2) Coconut oil is good. Lotion is bad lotion has alcohol in it and that is bad for your skin and dries it out. There is good alcohol and bad alcohol in products
[fsrmq2h] (score 3, diepte 2) I usually do after showering. Not soaking wet but damp. My feet are baby smooth😬
[fsrlvlv] (score 3, diepte 0) Honestly, the very best thing I've found to treat my seriously dry and crackef skin (elbows/feet) is Cera Ve moisturizing cream. A big 19oz jar is around $15 and you can use it as a body cream, face cream and to target problem areas as needed. It works for everything and it's all I use - no buying separate face creams and wasting money.
[fsrvmpj] (score 3, diepte 0) Retired doctor here with history of dry skin myself.  Any lotion with 10% urea in it will control dry, cracked skin, if used regularly.  It won't cure it, but will stop the cracking and dissolve the thicken keratin. Start off using it twice a day.  Once it clears, continue to use it once a day to keep the thickened skin from returning.  Even a lot of doctors don't know this!  I had to learn it by accident!  I double down on the comment about foot fungus....
[fsryscw] (score 3, diepte 0) Ok not frugal, but still on the subject of feet. Once I was gifted Baby Feet, basically you wear a plastic sock with with some kind of chemical peel solution and then a week later, your skin peels off like a fucking shedding snake. It was surreal and gross, but effective. 10/10 would shed again.
[fss925y] (score 3, diepte 2) No, and I didn’t notice anything for like a week and then my skin came off. I know it sounds gross, but really it was the best. If you really want to gross yourself out, google images of baby feet peeling
[fss8lds] (score 3, diepte 0) Before going to bed. Wash your feet. Dry them. Apply Vick's VapoRub on your feet. Rub into the cuticle and all along the nail, including under the nail. Put on clean socks. Repeat nightly until you see results. It helped my feet, it could help your feet too. Now I only apply it once every other week. I hope this helps. :)
[fsr8l9l] (score 2, diepte 1 OP) Thanks!!!
[fsroy8v] (score 2, diepte 0) Make a scrub out of olive oil and salt. Apply, rinse and there you go, soft, happy feet.
[fsrqubi] (score 2, diepte 0) Apply lotion after a shower. It holds in the moisture. Try a cold soak  or a hit soak with a cold rinse and again lotion.

Alternatively drink more water and get vitamin b and c
[fswvsd8] (score 2, diepte 2) Another vote for lanolin. My go to is A&D ointment. Note that I've found that in some stores, the normal adult drug store type section sells a tube at a decent price. If you go to the baby section, its a tube half the size for double the cost (for the same thing).
[fswxbi3] (score 2, diepte 3) Ooooh, good tip!
[fsz2wt9] (score 2, diepte 2) To be fair, I don't think much of any product marketed to a specific goal. So instead of buying baby oil, you could use plant-based cooking oil, olive oil, or some rare seed being hand pressed by five virgins during a solar eclipse for all I care. But hey, if it works, that's great! I have a sensitive skin myself so I'm always very happy if I find something that doesn't hurt and I don't care if other people think it's silly.
I have to note though, I have specific knowledge so for me it's easier to navigate the absolute ridiculus maze of marketing manure out there. So anything marketed "baby" is very likely to be safe to use for babies and likely also beneficial for people with sensitive skin.
For eczema lanolin is indeed a great idea. I'm sorry to say that anything likely to work on that will be (very) greasy, that's namely the reason why it works. The benefit of lanolin versus vaseline (to name something) is that lanolin contains a little bit of water so it's a bit easier to wash off. Baby oil I wouldn't recommend on eczema, you'll want something that says on the affected skin for a while to keep it covered so it can hydrate. What you could try when the eczema is almost manageable, is using a very simple moisturiser (no perfume, no colorants etc), taking a bit on your hand and mix it with a bit of lanolin or other fatty substance you have in the house. This mix can be a happy medium to avoid a sticky feeling. You can vary the amount of added fat so find a mix that works. This is also a good trick to use on your cheeks in the winter months (if you have a cold winter where you live).
Good luck!
[fsrtca4] (score 2, diepte 0) Coconut oil mixed with honey.
[fssv5ic] (score 2, diepte 0) Have you tried Bag Balm? That might do the trick and it is not expensive.
[fsr8kqv] (score 1, diepte 1 OP) Thank you!!
[fsrljnj] (score 1, diepte 1 OP) Would you recommend that after showering?
[fsrlhj7] (score 1, diepte 1 OP) Wow! Thank you so much for the tip! I'll look into that tonight.
[fsrxf7k] (score 1, diepte 1 OP) I really appreciate it!
[fsz32kf] (score 1, diepte 3) Thank you! :)
[fsrxcga] (score 1, diepte 1 OP) With honey? Won't it be sticky?
[fssb70f] (score 1, diepte 2) I use it like a foot mascara, half an hour, foots up, watch some tv, then remove with water.
[fsrx9i8] (score 1, diepte 1 OP) I really appreciate your input. Thank you! I'll absolutely look into it!
[fsswysw] (score 1, diepte 2) I just purchased Eucarin Roughness Relief Lotion with Urea in it and I absolutely love it! Has gotten rid of the eczema on my arms and made my skin look better than a ton of other lotions I’ve tried.
[fss896g] (score 1, diepte 1 OP) That sounds horrible! Was it painful? Did your feet burn?
[fsunzi3] (score 1, diepte 1) My family still uses bag balm. My Gramma swore by the stuff for everything.
[fstmq63] (score 1, diepte 0) Vaseline!
[fsyif3s] (score 1, diepte 0) Get a $3 foot scrubber or pumice rock from a local beauty supply store. Soak your feet in warm water and scrub. It helps remove the dead skin. After you’re done, do the Vaseline treatment on your feet while you sleep.
[fta7qog] (score 1, diepte 0) Mr. Pumice, a pumice stone. Use a callous and dead skin remover. I add olive oil to regular lotion. It is a lifesaver, as my husband has very dry feet.

