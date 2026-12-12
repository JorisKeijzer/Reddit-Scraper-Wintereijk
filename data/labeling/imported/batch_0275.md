# Label-batch batch_0275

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
Schrijf het resultaat naar `batch_0275.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1hol3e3, 1qy323k, i0jjb9, 1sksac4, 1aqduxo).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1hol3e3 ===
SUBREDDIT: r/walking
DATUM: 2024-12-29  SCORE: 24  REACTIES: 45
TITEL: New shoes hurting feet
POST (source_id=post):
Bought these HOKA Clifton 9 shoes today hoping to improve my walking comfort. After about a mile my feet were hurting pretty badly in the arch and towards my heel. 

Could this be from new shoes not being broken in or did I make a mistake getting these?

I got 3D scanned for sizing and brand recommendation and these seemed to be perfect. Wondering if anyone else has had this issue? 

For context I’m going from a really flat Brooks shoe with no support to these.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m4aebbt] (score 36, diepte 0) Not an expert, but I would think that going from an unsupportive shoe to a highly supportive/orthopedic running shoe would require a bit of a transition period. Unless any other comments come in from people more knowledgeable, I’d say you should likely start off by wearing these only in short bursts, maybe twenty minutes at a time, just around the house at first. Gradually increase wear time and intensity of use per wear. 

I have the same shoes but I came into them after years of wearing Birkenstocks and orthopedic sneakers, so to me they’re a dream. Good luck!
[m4af0et] (score 21, diepte 0) If they hurt that bad, return them. I would take your worn out walking shoes in and have them look at them. Some of these machines tell you what your dirt looks like but your worn shoes will tell an experienced running store sales person how your arch does while walking. 
If you walk 5 days a week, change your shoes every 6 months. 
Lastly, Hokas are great shoes but each brand has different styles for different foot types. What brand my husband wears or style, may not be the best for me.  
I hope this helps.
[m4agfa4] (score 11, diepte 0) I like Brooks a lot and a few months ago I bought my first pair of Hokas. When I took them out I hated them. It was a painful walk. I put them away a just wore them for times I knew I wouldn’t walk far. I decided to take them out on a good walk again and they were great. I think it’s a big jump from Brooks to Hokas, they just walk so differently. I like the Hokas now. I’d encourage you to not give up after one outing, give your feet some time to get used to them.
[m4am4j8] (score 7, diepte 0) Every pair of Hokas I’ve had hurt my feet so bad. ON shoes are just as bad. My most comfortable are Saucony. They are light and so comfy.
[m4ambg6] (score 4, diepte 0) I have that shoe and they hurt my feet, too.
[m4amu73] (score 4, diepte 0) Same for me, ended up returning them and going back to Brooks. My husband loves his Hokas, but I guess it’s not for everyone.
[m4apai6] (score 4, diepte 0) I loved my HOKA Clifton 9 that I bought a second pair for indoors. It feels like I’m walking on a cloud. I’m sorry you had a rough experience with them. Hopefully you will find the right shoes for you.
[m4aja9k] (score 3, diepte 0) If you don't mind the clown look some wide toe box might help. I've been using them for the last 6 months and they are wonderful. I once put 10 towns behind on them.

https://preview.redd.it/d85hqbu57p9e1.jpeg?width=1440&format=pjpg&auto=webp&s=4d956f48ab6450928c61922ef12798a038789333
[m4atrbq] (score 3, diepte 2) Brooks ghost max are the most comfortable shoes I’ve ever had (I have slightly wide feet)
[m4az24g] (score 3, diepte 0) Those shoes hurt my feet too. I ended up giving them away
[m4b27ph] (score 3, diepte 0) Hokas always hurt my feet. My favorite shoes are New Balance fresh foam.
[m4b327d] (score 3, diepte 0) Same thing happened to me. Bought them and returned them after 4 walks. Swapped for NB 1080 and I’m much happier now
[m4bjd9q] (score 3, diepte 0) I got New Balance women’s wide 1080x v13 and the minute I put my feet in them, it was like walking on a cloud. There was no break in proof. The unisex are a bit less wide but similar feeling. They’re only for neutral runners. Too soft for over-pronators.
[m4bqgvg] (score 3, diepte 0) Honestly I’ve bought many brands of running shoes and Hoka is BY FAR the absolute worst running shoe in my experience.  I bought one pair because I constantly saw these advertisements and thought maybe I’ll try something other than Brooks or Nike.  I bought the Hoka 7’s and it was just such a horrible shoe.  You can tell it was just some cheaply mass produced piece of shit that they tricked people into buying.. it was horrible in pretty much every way.  Don’t buy Hoka.
[m4copt2] (score 2, diepte 1) Thank you for sharing. I also wear brooks and tried Hokas in store but didn’t buy because they felt strange and uncomfortable on my feet.
[m4an65z] (score 2, diepte 1) i am a woman but i got some mens extra wide asics gel-contend 9 shoes yesterday and they’re incredible compared to my old ones. wide-toed shoes really make a difference.
[m4anp8c] (score 2, diepte 0) Aren’t hokas known for not working well for wide feet?
[m4ao0v6] (score 2, diepte 0) I also have these and they have been causing a lot of knee problems for me and I’m still searching for something else to you. Sorry you’re also having problems with them :(
[m4auzoj] (score 2, diepte 0) Purely anecdotal, but I purchased a pair of Hokas after heavy recommendations from a few friends who were active walkers. The first couple of weeks, I thought I'd made a huge mistake and was considering returning them. My feet ached, particularly my arches. Then they started feeling great, and now I can't imagine any other shoe. For reference, I aim for 10k steps a day. 

But if you're consistently feeling pain, these might not be for you, and others have made great recommendations.
[m4avrqk] (score 2, diepte 0) Same size, same issues with hoka. I find new balance  880s. To work well. Good luck
[m4awgvc] (score 2, diepte 0) I have a wide toe area and had regular Hokas but couldn’t wear socks with them. I got them in wide and I love them. They help with my knee pain. I am just starting my walking journey but love the Hokas in wide.
[m4azs6z] (score 2, diepte 0) It might be new shoes. I bought the Clifton 9s a month ago and had a little bit of pain but after walking in them for a month they’re good now. Running feels good in them too.
[m4b0lfo] (score 2, diepte 0) Return to the shoe store and talk to them. Maybe the arch is too high. They are good shoes but might not be a match for you.
[m4b2zr2] (score 2, diepte 0) Can’t speak about Hoka’s in particular, but I think you just need to break them in. I recently replaced my very old pair of brooks with a new pair of almost the same model and they have been hurting my arches a bit, but I think in a few weeks of building up mileage with them they will feel as good as the old ones did
[m4b9ulf] (score 2, diepte 0) that’s exactly my size and my preferred style, please send them my way if they don’t work for you lol
[m4bfuxv] (score 2, diepte 0) I had to break mine in they’re so nice feeling now
[m4bhqm8] (score 2, diepte 0) Back when I worked in footwear, I would always tell my customers that they would need an adjustment period with new shoes and styles. I usually say a couple of hours a day for a few weeks.
[m4bii7w] (score 2, diepte 0) When I first bought new trail/hiking boots they hurt for about 2 weeks. I was about to go return them but miraculously the pain went away on week 3 and now I use  them regularly. I’m assuming maybe that’s what going on here with your shoes.
[m4cdphb] (score 2, diepte 0) Same thing happened to me.  I bought them in Wide and my feet were killing me.  Returned them and got a pair of New Balances in 11 wide.  Zero pain
[m4cniee] (score 2, diepte 0) Yep, I had the same issue! I did the foot and gait analysis at a shoe store, was recommended these shoes, which ended up becoming the most painful shoes I’ve ever worn! No exaggeration!
[m4co430] (score 2, diepte 0) A podiatrist suggested hokas for me b/c of Achilles tendonitis. Goes "may make it better, may make it worse." I went to fleet feet, their machine said Brooks Ghost. I bought the Hokas, Dr's orders. Made it worse.  Brooks Ghost worked out fine after I finally gave up on the Hokas. Now it's Brooks and Mizuno, I need a 12mm heel drop.
[m4cv64f] (score 2, diepte 0) I tried HOKAs (either gaviota or arahi, I don't remember) and they were extremely painful, even with the wider options. I had to return them. I usually wear Asics gel kayano, which pretty much work for me right out of the box.
[m4cysk2] (score 2, diepte 0) Same thing happened to me with the Clifton’s, except the Brooks I have are super supportive (12mm heel drop) to the Clifton’s which are 5mm, and anytime id try running or long walks I’d have tons of pain, I didn’t understand anything about heel drop and shoe structure like that I just assumed cushy shoe = comfort. It’s an adjustment period for sure.
[m4cyxvo] (score 2, diepte 0) I felt the insides of these and they were sooo firm, I couldn’t do it. I was looking for my DH who likes really squishy comfy shoes, his favorites are actually Skechers Go Walk Max Effort. I walk in crocs Literides myself.
[m4dnxf1] (score 2, diepte 0) I switched to xero shoes (barefoot type shoe with a foot-shaped toe box and zero drop sole). Our feet are engineered to spread out, not be squished into stiff shoes. I also got toe spreaders and have started foot and ankle exercises. Might be worth a shot going in the opposite direction.
[m4fchts] (score 2, diepte 0) Standard I am not a medical professional disclaimer:

When I first got custom orthotics, the physical therapist told me to wear them only for a few hours each day and increase slowly over ~2 weeks to get used to them before using them all the time. I suspect you are having a similar break in period. 

Having said that, it also could just be that these particular shoes aren’t the best for you.
[m4fzrb6] (score 2, diepte 0) I had to stop wearing my Hokas and go back to UA they were killing my knees
[m4ae3j9] (score 1, diepte 0) Following
[m4b56bj] (score 1, diepte 1) This is the way.
[p45euc2] (score 1, diepte 1) Hoka staff denied my return/exchange because i already wear it outside. I thought they will accept it as long as it is before 30 days 😭
[m6gbu00] (score 1, diepte 1) Are you sure about this? have you tried Brooks Cascadia?
[m6o702b] (score 1, diepte 2) No. I like the Adrenaline line because they are stability shoes. I was just talking about my personal experience. If you think Cascadias are pretty much like Hokas I’ll take your word for it
[m7bpmbj] (score 1, diepte 3) I mean are you sure about Hokas being a big jump from Brooks? I personally think the Cascadia 16's blow every Hoka line out of the waters for long distance walking, check some videos on them if you have time, happy new year
[m4av8tx] (score 1, diepte 1) I wish I was able to keep mine. They killed my feet. 😭
[m4co77y] (score 1, diepte 1) Any particular style?
[m4cwr6a] (score 1, diepte 2) The Saucony Convergence are my favorite.
[m4ao682] (score 1, diepte 1) Which brooks do you like?
[m4aomvz] (score 1, diepte 2) I love the Catamount models. Tried different models (Ghost, Cascadia) and didn’t love it as much so I got another Catamount. Don’t be afraid to buy some, try it out and return it, they’re great about that, no issues at all.
[m4l33rt] (score 1, diepte 3) I’ll check those out, thanks!
[m4l37a9] (score 1, diepte 3) I’ll have to check those out
[m4bwk92] (score 1, diepte 1) My guy loves his too! Mine hurt my heels.
[m4bb183] (score 1, diepte 1 OP) 😆
[m4l3ktc] (score 1, diepte 0) Running shoes are made for running. Also, 90% of people who buy "wide" don't need wide

=== THREAD 1qy323k ===
SUBREDDIT: r/walking
DATUM: 2026-02-07  SCORE: 5  REACTIES: 44
TITEL: Best shoes with wide toe box
POST (source_id=post):
I have walked every single day for over a year, and suddenly, my favorite shoes have started to hurt my toe. I bought a new pair, same style, thinking that was the issue, but nope. Even worse.

I need wide toe box, I have wide feet. I also would like a heel that is thicker than a typical shoe.

Can my fellow wide feet people help a girl out? I am completely distraught.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o40uayw] (score 11, diepte 0) Altra
[o40z9nz] (score 5, diepte 0) Try Altra or Topo Athletic, both have wide toe boxes and more substantial heels than typical minimalist shoes. What kind of shoes were you wearing before?
[o421ogq] (score 4, diepte 0) I bought men’s shoes because I liked the colors more. They seem wider than the women’s did
[o42zuon] (score 2, diepte 1 OP) I have small feet, just wide.
[o4a2v30] (score 2, diepte 1 OP) Never heard of them, thank you!
[o45lmkr] (score 2, diepte 1) I wear these, but men's sizing at my job every day.
[o417i3j] (score 1, diepte 1) Definitely agree. Just got my first pair this week and I am in love. It’s really helping my foot pain.
[o42ntdf] (score 1, diepte 1) Love my Altras, but I was getting shin pain. A PT suggested adding an insole to offset the zero drop. Now they are perfect. :-)
[o4513ug] (score 1, diepte 2 OP) I remembered now that I tried altras and hated them. The 0 drop made everything hurt in my body and I can’t wear insoles because I need a lift on one shoe. I’ll have to pass. Bummer.
[o4jqg4u] (score 1, diepte 3) Altra makes non-zero drop shoes. I have the Fwd Via 2 and it has a 4mm drop. While not the most supportive out there, I love them on days where my feet ache. They have nice cushioning that work for my feet. Good luck!
[o40w6b1] (score 1, diepte 0) kuru footwear I really like, just a bit pricey. Super comfy and imho, worth the price. Another option I've found for wide feet is under armor, they actually has some decent wide sneakers for walking
[o4a2p7y] (score 1, diepte 1 OP) Thank you, I didn't even know they made shoes.
[o40wz6a] (score 1, diepte 0) Hoka gaviota for sneakers
[o42zxfy] (score 1, diepte 1 OP) I love hokas but they don't fit my insoles.
[o42zsks] (score 1, diepte 1 OP) Skechers Max Cushioning Elite. They have huge soles and were super comfortable.
[o412u1r] (score 1, diepte 0) Altra or topo for the wide forefoot. You can start with Altra FWD VIA if you want a lot of cushion.
[o42zyxo] (score 1, diepte 1 OP) Thank you.
[o41vanz] (score 1, diepte 0) Altra!
[o43kse3] (score 1, diepte 2) I have the same issue. I order a men’s 6 wide online
[o450vva] (score 1, diepte 3 OP) What size do you wear normally? I’m a 7W in women’s so I’m not sure how to equate it to men’s .
[o4781qd] (score 1, diepte 4) You go at least two sizes down in men’s.
[o4a2ncw] (score 1, diepte 5 OP) Thank you!
[o4aqu9d] (score 1, diepte 4) I wear a women’s 7.5 in dress shoes/ heals/ flats but am women’s 8 in sneakers to accommodate the width of my feet.
[o42hkwp] (score 1, diepte 0) Altra and Topo would be the place to start. Go to a local running store, not a big box retailer. They can spend the time to get you properly fitted.
[o4300v9] (score 1, diepte 1 OP) I live in a small town, I would need to order them online. lol
[o43c72d] (score 1, diepte 2) Ok. Not sure about the topo athletic site, but the altra online site has no hassle return policy. 

Order a half size large larger than your normal shoe size to start with.
[o43cly2] (score 1, diepte 3 OP) Why do you say 1/2 size larger? Do they run small? Or is it because of my toe? lol
[o43lz55] (score 1, diepte 4) It is an Altra thing. They recommend starting a half size larger.
[o451dyg] (score 1, diepte 5 OP) Got it. I remembered that I have actually tried altras before and hated them. They have a 0 drop and it made everything hurt. I can’t wear insoles so they don’t work for me. What a bummer.
[o457q3w] (score 1, diepte 6) There are models with 4mm drop, if you’re not a fan of 0 drop. 

But I get it, everyone’s feet are different.
[o45t88l] (score 1, diepte 7 OP) Oh that’s awesome. I’ll look into it. I found a pair last night that look really nice so I’ll check the drop. Thanks so much!
[o42iyst] (score 1, diepte 0) Orthofeet. They have a wide toe box and come with different insoles and arch support to customize the fit. I have sneakers and casual boots and I wear them all day without issues. I have even noticed improvement with my knees, hips and back. They run around $100 a pair but worth every penny.
[o4304sl] (score 1, diepte 1 OP) Do you need to buy the insoles and arch support? I have to wear a lift in one shoe and try to not use special insoles and arch support.
[o4555k2] (score 1, diepte 2) It comes with a 1/16 and 1/8 width extra insole and an arch booster support. The included insole comes out so you can adjust the other insoles. My hubby used to have an insert and these would work great with that. I love both pairs I got and just ordered 2 more shoes for me and 1 for my hubby. Well worth the price and reviews from others are great. They seem to hold up well over time as well.
[o45tfna] (score 1, diepte 3 OP) Oh got it, so you don’t have to use it, they just have extra stuff to make it more comfortable.
[o461icg] (score 1, diepte 4) Yes use green for heel slippage or to make them less loose, use blue if you need thicker or both together. The arch booster helps with extra arch support. All go under the original insole and you put that back on top once you add the stuff. It gives you a way to truly customize the fit and if you wear them out, you can buy a new set. Some shoes have additional features like a strap that goes around the ankle and is secured with Velcro. All shoes are hands free so you can just slip them on, including the ones that seem to have laces. Men's and women's shoes from loafers to sneakers to boots and sandals and slippers. They feel amazing and seem to really keep my feet comfortable. They even have work boots with composite toes. 

I was very nervous ordering online but they have a 60 day trial period. Mine fit like gloves with the green extra insole and arch booster. Wore them all day (12 hours) right out of the box with no issues, no break in necessary. For the record, I am simply a customer, I am not involved with the company in any way, shape or form.
[o46b0bx] (score 1, diepte 5 OP) I can't use the insoles at all, I need a lift on one side, would that make the shoe unwearable?
[o46m23x] (score 1, diepte 6) The insoles are removable so it may work just fine for you. If not they have a 60 day return policy stating you can wear them for 60 days and still return them. You might be able to contact their customer service for more info.
[o46mnlz] (score 1, diepte 7 OP) Good idea, thank you.
[o42ulwp] (score 1, diepte 0) my vote - New Balance. Check out J0e's NB Outlet for better prices.
[o43vbij] (score 1, diepte 1) Sorry but this is a bad idea. Much much better suggestion in other comments.
[o43q0qe] (score 1, diepte 0) GoRuck makes some pretty solid wide toe box walking shoes.
[o4awzb6] (score 1, diepte 2) They're a rucking equipment company, so the shoes are super durable and great for walking, especially under load. They've been great for me.
[o442fdq] (score 1, diepte 0) Hoka Clifton 10s work great for my fat toe box.
[o4a2wjn] (score 1, diepte 1 OP) I can't wear hokas. They're super comfy.
[o4abrr0] (score 1, diepte 2) You can't wear them because they're comfy?
[o4ac2mr] (score 1, diepte 3 OP) I have to wear a lift and the lift doesn't fit with the hokas. They're comfy shoes.
[o4alg8u] (score 1, diepte 4) Gotcha.
[oin6nqy] (score 1, diepte 5) I just found this conversation. So I don’t know if anyone will respond. I’ve bought Hokas for YEARS & suddenly the cushion on the ( Clifton 10) went firm after 3 months and I didn’t even wear them all the time. I alternated . So I contacted them because SUPPOSEDLY they have a warranty. Nope they didn’t care they considered is normal wear & tear I couldn’t believe it. I’m @ 125 lbs wore them maybe 3x a week so now that the quality is going down hill. I’m looking for something else. Wide toebox . I just wanted to make people aware. I’m still shocked they were so unwilling to help.
[o452n58] (score 1, diepte 0) New Balance 1080's.  They come in X-Wide.
[o45tkl8] (score 1, diepte 1 OP) I do have a pair of new balances and their regular wide seems good for me but the sole isn’t thick enough. The asphalt bugs my toe for some reason so I need a little extra cushion. I’ll try those out. Thanks!
[o46nohu] (score 1, diepte 2) Yes.
[o4a2xov] (score 1, diepte 3 OP) Thank you!
[o4566e1] (score 1, diepte 0) Brooks Adrenaline are best for my foot. Pumas are so cute but so narrow they kill!
[o4a2znv] (score 1, diepte 1 OP) Thank you, I forgot about brooks.
[o45lebh] (score 1, diepte 0) I wear men's, their regular is our wide.
[o4a31fg] (score 1, diepte 1 OP) Thank you. Do you just get regular or a wide in mens?
[o4bw8wm] (score 1, diepte 2) I've done both based on the brand and how they fit.
[omrrali] (score 1, diepte 1) Sure, this is a great idea if your whole foot is wide, but if you’re just looking for a wide toe box, maybe not the answer
[o4o466j] (score 1, diepte 0) 361° wide box plenty of support. Lots of cushion  if you're looking for that
[o4oavxv] (score 1, diepte 1 OP) Is that the brand?
[o4p3de9] (score 1, diepte 2) Yes.
[o4p3rk7] (score 1, diepte 2) I wore Brooks' Dyads for years but it's discontinued
[o4opvr0] (score 1, diepte 0) I loooooove my Flux!  They’re the most comfortable shoes I’ve owned by far.  They hold up super well too.  I’ll never not have a pair.
[o4os0j7] (score 1, diepte 1 OP) Is that the brand? Do you have a model that you like?
[o4ow9c7] (score 1, diepte 2) I have the [Adapt runner](https://fluxfootwear.com/products/adapt-runner?variant=44292830167273).  I think that is their original shoe, I don’t remember them having so many options when I got mine a couple years ago.  I will say that I had to size up quite a bit, I normally wear a 9.5, and I think I ended up having to size up a whole size.  I recommend them to literally everyone because they’ve been so amazing.  I also have a couple of pairs of Altras, but they don’t remotely compare to the level of comfort that I get from my Flux.
[o41aj5c] (score 0, diepte 0) I have heard good things about Allbirds.

=== THREAD i0jjb9 ===
SUBREDDIT: r/de
DATUM: 2020-07-30  SCORE: 17  REACTIES: 43
TITEL: Barfußschuhe
POST (source_id=post):
Moin r/de,

ich überlege seit längerem, ob ich auf Barfußschuhe umsteigen soll. Einerseits weil ich insgesamt gerne Barfuß rumlaufe, andererseits weil ich gehört habe, dass barfuß gehen gut für die Haltung sein soll, speziell weil ich auch einen Senkfuß habe und idR orthopädische Einlagen trage - mir ist natürlich klar, dass einfach nur ein paar Barfuß-Schuhe alleine das nicht besser machen werden.

Habe die Tage endlich mal [welche gefunden die dezent aussehen](https://www.amazon.de/gp/product/B083LWNQKS/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1) (wenn der link nicht klappt, amazon: "WHITIN Unisex Canvas Minimalistische Barfussschuhe") und habe gedacht, für 30€ kann man da mal ein Experiment wagen.

Einerseits fühlt sich das alles noch nicht so richtig Barfußig an, andererseits habe ich das gefühl, ich stehe da genauso haltungsgeschädigt drin, wie in normalen Schuhen und irgendwie habe ich insgesamt mehr erwartet.

Liegt das an den Schuhen und mit ein paar € mehr gibt es ein besseres/natürlicheres laufgefühl? Muss ich dem mehr Zeit geben? Gibt es im Münsterland eine Anlaufstelle um sich mal vernünftig beraten zu lassen? Hat jemand vlt. Erfahrung, grade auch mit der Senkfuß-Thematik?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fzps7go] (score 22, diepte 0) Ich bin selbst kein Barfuß-Schuh-Träger aber meine Freundin und mehrere Bekannte schwören auf die Schuhe von [Wildling](https://www.wildling.shoes/), kosten eher im Bereich um die 80 - 100€ aber sind was Laufgefühl und Qualität angeht wohl Top.

Da die Schuhe eher klein ausfallen, eine Nummer größer als gewohnt bestellen.

Generell dauert es wohl ein paar Tage bis Wochen bis man sich an die neue Art zu gehen und zu stehen gewöhnt hat.
[fzpzvek] (score 13, diepte 2) "Früher heissen die Autos, später hiessen die dann Laster, waren ein bisschen höher, mit Stern drauf und 10mal so teuer. Jetzt heissen die Kleinwagen, sonderbare Form bisweilen.."

Du kannst nicht einfach ein paar Namen nennen für verschiedene Dinge und dann alles in einen Topf werfen. 

Turnschuhe und Chucks und Barfussschuhe sind unterschiedliche Dinge, und nicht nur Bezeichnungen für ein und dasselbe.
[fzq32kq] (score 10, diepte 2) Besonders kann man damit auch über extrem heiße Oberflächen wie Asphalt laufen oder über sonst unangenehme Dinge wie Waldböden mit vielen Stöcken und Brennnesseln. Waldspaziergänge mit Barfußschuhen sind schon gediegen.
[fzps4y3] (score 9, diepte 0) Es dauert etwas, bis man wieder lernt gescheit zu laufen. Soll heißen, nicht auf den Fersen, sondern über die Fußballen Abrollen.
[fzps5hu] (score 8, diepte 0) Ich bin letztens nach 1-2 Jahren Vivobarefoot und andere-Marke-die-ich-jetzt-vergessen-habe auf Straßensocken umgestiegen: https://www.amazon.de/s?k=skinners&__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_1. Ich will nie wieder einen wie auch immer gearteten Schuh an der Flosse haben :)  

Mit entsprechenden Vorschädigungen solltest du dich aber ganz langsam rantasten, sonst machst du dir die Füße noch richtig kaputt. Die Gewöhnung braucht schon ziemlich lange (Monate). Also wechsle nicht von "ganzen Tag in Boots" zu "ganzen Tag in Minimalschuhe".
[fzq27tv] (score 8, diepte 1) Ja sie sind dünner und vorallem flexibler. Der Fuß kann sich da fast so bewegen wie eben beim Barfußlaufen. Man spürt dementsprechend vieles durch, auf Schotter laufen z.B. ist nicht sehr angenehm. Trotzdem ist der Fuß geschützt, man schneidet sich nicht wenn man über Scherben läuft und so
[fzps1qe] (score 7, diepte 0) Mit Schuhen alleine ist die Sache nicht getan. Du musst auch deine Zehenmuskulatur trainieren. Dabei kann dir der Schuh nur helfen. Schau dir mal auf Youtube strong und flex an. Da gibt es einiges zu dem Thema. Viel Erfolg
[fzpuwwe] (score 6, diepte 1 OP) Ja das ist im Grunde was mich so wundert: barfuß mache ich das automatisch und ich hatte erwartet, dass das mit Barfußschuhen auch so bleibt. Aber da fühle ich mich sofort wie ein Huhn wenn ich versuche über den Ballen zu laufen.
[fzpxzno] (score 6, diepte 2) Nix verstanden?
[fzpxp58] (score 6, diepte 0) Ob es preislich einen Unterschied macht weiß ich nicht, aber ich habe mir Leguano Schuhe gekauft und bin bisher sehr zufrieden. Da ich zuhause ausschließlich barfuß rumlaufe (ja auch im Winter ohne Socken) war es keine große Umstellung und ich hatte auch keine Schmerzen oder Haltungsprobleme.
[fzpvhdu] (score 5, diepte 2) Versuch' mal auch über die Außenseite des Fußes zu laufen, ich weiß was du mit Huhn meinst und für mich ist das etwas angenehmer, bzw. nicht so Hühnerhaft. EDIT:  Also sowohl Außenseite, als auch Fußballen, ich kann leider schlecht erklären.
[fzpw36o] (score 4, diepte 3 OP) Ich denke ich weiß was du meinst, quasi mit der Außenseite hinten aufsetzen, und dann über den rest der Außenseite bis über die Ballen abrollen.
[fzq1wnw] (score 4, diepte 1) Habe selbst Schuhe von Wildling. Kann ich nur empfehlen.
[fzq0et1] (score 4, diepte 0) Kann mir jemand erklären was genau daran Barfuß ist wenn man ja doch wieder etwas über sein Fuß stülpt? Ist da die Sohle einfach nur dünner?
[fzq0gnb] (score 3, diepte 0) > Einerseits fühlt sich das alles noch nicht so richtig Barfußig an, andererseits habe ich das gefühl, ich stehe da genauso haltungsgeschädigt drin, wie in normalen Schuhen und irgendwie habe ich insgesamt mehr erwartet.

Wie lange läufst du jetzt? Wie viel/wie lange und welche etappen?

Ich laufe jetzt seit 3,4 ahren quasi ununterbrochen barfuss (barfuss, barfussschuhe, zehenschuhe).

Es dauert nen ziemliches weilchen bis du dich umgestellt hast. Gestern bin ich zb. 20k schritte gelaufen, hab zusätzlich noch nen kg mehr als sonst auf den rippen und war körperlich (fusslich) am ende. Was ich sagen will: das dauert alles. Vorsicht vor eventuellen überlastungserscheinungen. Am anfang geht das nur auf die wadenmuskulatur, wenn deine kräfter nachlassen staucht man gerne auch mal die hüfte.

Schuhe sind wie so oft sehr individuell. Vivabarefoot sind defintiv mein favorit was zehenschuhe angehen. Mein derzeitiges paar trage ich jetzt das 3. jahr.  Senmotics hat nen kumpel und findet sie sehr gut. Solerunner stiefel hatte ich, geiler schuh, aber haben nicht übermässig lange gehalten. Jetzt gerade habe ich  vivabarefoot halbschuhe (auch wintertauglich). Aktuell aber nur [zehenschuhe](https://i.imgur.com/w2dKP6A.jpg) am fuss.

30 euro kann ein ordentlicher schuh kaum kosten. Zehenschuhe gibts öfters mal im angebot. Für ordentliche barfusschuhe musst du mindestens 100 euro einplanen.
[fzq8fho] (score 3, diepte 0) [https://www.vivobarefoot.de/](https://www.vivobarefoot.de/) 

Habe die. Super zufrieden, auch beim Joggen. 

Dieses Modell:  [https://www.vivobarefoot.de/men/casual/vivobarefoot-geo-court-eco-men-oxid.html](https://www.vivobarefoot.de/men/casual/vivobarefoot-geo-court-eco-men-oxid.html)
[fzq5wa4] (score 2, diepte 2) Preislich leider Welten, aber ich hoffe dass Made in Germany zu besseren Bedingungen für die Arbeiter geführt hat und bilde mir ein, auch qualitativ einen Unterschied zu meinen sonstigen Schuhen feststellen zu können.
[fzreuts] (score 2, diepte 0) Ich habe welche von leguano, [relativ schlicht](https://www.leguano.eu/aktiv-lavaschwarz-schwarze-sohle.html). Sind etwas teurer, aber wirklich super bequem. Hatte ehrlich gesagt auch keine Schwierigkeiten, die gleich länger zu tragen. Einziger Nachteil (andere Marken kenne ich nicht, weiß also nicht ob das da auch so wäre): wenn man die ohne Socken trägt dann schwitzen die Füße relativ stark. Aber dafür kann man sie in die Waschmaschine schmeißen.
[fzrruxj] (score 2, diepte 1) Großer Vorteil, ja. 30°C im Wäschenetz, und sie sind wieder frisch. Das finde ich vor allem für Kinderschuhe extrem praktisch.
[fzrfoe0] (score 2, diepte 0) > Hat jemand vlt. Erfahrung, grade auch mit der Senkfuß-Thematik?

Ich habe auch einen Senkfuß. Hatte öfter Schmerzen im Fuß, sodass ich manchmal mehrere Tage kaum laufen konnte. Natürlich bei (mehreren) Orthopäden gewesen, aber wirklich was gemacht haben die nicht, außer Einlagen verschrieben. Die haben mir aber irgendwie nie so wirklich geholfen und es manchmal gefühlt eher schlimmer gemacht.

Trage jetzt seit über einem Jahr Barfußschuhe von Leguano und habe seitdem keine Schmerzen im Fuß. Liegt das nur an den Schuhen? Keine Ahnung, ich nehme es aber an. Daher kann ich das nur empfehlen, obwohl ich die Schuhe schon übertrieben teuer finde (130€)
[fzs4dyl] (score 2, diepte 0) Für unter 80€ wirst du kaum Qualität finden, und die ist bei Barfußschuhen unerlässlich.
Hab mich jetzt grade ausführlich mit auseinander gesetzt, weil ich auch Probleme mitm Rücken habe.

Ich habe dann viel gelesen und auch Schuhe von Leguano ausprobiert. Die gefielen mir optisch nicht, aber die Haptik war super. 

Bin dann über diesen Blog (mit Werbung) gestolpert https://www.barfuss-schuhe.net/die-marken/groundies-test-erfahrungen/17381/

Schlussendlich hab ich mir die Groundies Orlando bestellt. Bin damit sehr zufrieden! Optisch und haptisch. Und für mich kein Kompromiss! Hat ha auch knapp 130€ gekostet. 

Viel Erfolg beim Lesen und ausprobieren!
[fzu96bw] (score 2, diepte 0) Ich konnte kaum noch laufen vor Fersenschmerz. Seit 3 Jahren nix anderes als Barfussschuhe getragen. Nie wieder andere! Ein Traum. Winter, Eis, Outdoor... geht alles!
Meine Lieblingsmarke: Leguano
[fzprth9] (score 1, diepte 0) Ich bin noch nicht bereit für soziale Isolation
[fzqeeit] (score 1, diepte 4) Ja genau!
[fzpv2h3] (score 1, diepte 1 OP) Also so Socken, das ist mir dann doch einen Tacken zu viel :D Laufe insgesamt wenig über den Tag und wollte mal sehen, dass ich die einfach während der Arbeit trage, weil ich da immer nur ein paar Meter gehe.
[fzs41tk] (score 1, diepte 1) Die Sockenschuhe sind super! Ich nehm die gern auf längeren Spaziergängen / Wanderungen mit und zieh die mir zur Abwechslung auf Waldböden an. Tut den Füßen so unglaublich gut!
[fzptre8] (score 1, diepte 1) Noice danke
[fzpv5yg] (score 1, diepte 1 OP) Das klingt gut, danke für den Tipp!
[fzq4wsp] (score 1, diepte 1) Die sehen auch optisch sehr ähnlich aus :)
[fzqbehe] (score 1, diepte 3) Also würde mir wenn dann auch die von Leguano kaufen. Kenne auch ein paar Leute, die die toll finden. Das andere sieht aus wie ein Imitat. Wär mir gerade bei einem Produkt mit 100% Hautkontakt suspekt.
[fzrr4yt] (score 1, diepte 1) Leguanos kosten das Drei- bis Fünffache. Für mich sind sie das Geld aber wert, es sind die erstsen Schuhe seit Ewigkeiten, in denen ich keine Blasen bekomme.

Die Damenmodelle sind aber eher schmal im Schnitt.

Ich muss immer wieder zwischen Barfuß- und "normalen" Schuhen wechseln, sonst spüre ich mein Fußgewölbe. Könnte aber daran liegen, dass ich fast nur auf Asphalt und Beton laufe, wenig auf weicheren Böden.
[fzrrbf2] (score 1, diepte 1) Die Sohlen sind wenige Millimeter dick, aus biegsamem Gummi und ohne erhöhten Absatz. Das macht für die Körperhaltung und die Fußbewegung einen ordentlichen Unterschied.
[fzq18me] (score 1, diepte 1 OP) Wie gesagt, ich habe sie erst seit jetzt ein paar Stunden. Ich merke dass es besser wird, aber insgesamt ist das noch nicht das Gefühl, was ich erwartet habe. Ich behalte die jetzt erstmal und probiere ein bisschen wie lange ich die tragen und ggf nochmal ein paar Euro investieren und mir mal was vernünfitges holen. Vivabarefoot ist mir jetzt hier, aber auch vorher schonmal empfohlen worden.
[fzq1yti] (score 1, diepte 2) Es hat über 2 jahre gedauert bis meine rückenschmerzen (haltungsbedingt) weg waren. Dabei bin ich im sommer schon relativ regelmässig barfuss gelaufen.

Wenn du normal gehst (also nicht laufen/joggen) würde ich anfangs täglich nicht länger als ne stunde ansetzen, muss nicht am stück sein. Dann ohne gepäck und konzentrier dich ruhig bisschen aufs laufen. Das kannst du erstmal einen monat machen und dann nochmal rücksprache mit dir selbst halten, wie dir das eigentlich gefällt.

Du bewegst dabei deine füsse komplett anders und nicht nur die fussmuskulatur muss sich erstmal bilden, da werden (andere) muskeln im ganzen körper beansprucht. Gib dir viel zeit!
[fzq209l] (score 1, diepte 0) Trage die hier, grenzwertig hässlich, aber das Laufgefühl ist top. Aufsetzen Außenkante Ballen, also hiner dem kleinen Zeh. Amazon kann man ja 30t zurückschicken.  
[https://www.amazon.de/Vibram-FiveFingers-Herren-Fitnessschuhe-Schwarz/dp/B072KKDZ6N/ref=sr\_1\_29?crid=21A8QMQVY8QGQ&dchild=1&keywords=vibram+five+finger+herren&qid=1596112802&sprefix=Vibram%2Caps%2C158&sr=8-29](https://www.amazon.de/Vibram-FiveFingers-Herren-Fitnessschuhe-Schwarz/dp/B072KKDZ6N/ref=sr_1_29?crid=21A8QMQVY8QGQ&dchild=1&keywords=vibram+five+finger+herren&qid=1596112802&sprefix=Vibram%2Caps%2C158&sr=8-29)
[fzu4o0y] (score 1, diepte 1 OP) Also, so Zehenschuhe, da bin ich raus. Sie sollen schon ok aussehen :D
[fzs25zq] (score 1, diepte 1) Ref in Amazon links steht nicht für Referral. Der Link enthält nichts derartiges.
[fzs90hf] (score 1, diepte 0) Ich dachte zuerst, du hättest das Wort für "Sandalen" vergessen.
[fzq4uog] (score 0, diepte 0) Hätte Bedenken, dass die 30€ amazon Barfußschuhe giftige Weichmacher enthalten.

Aber hab jetzt nicht recherchiert, ob die teuren unbedenklich sind...
[fzqksor] (score 0, diepte 1 OP) Gibt's Probleme?
[fzq9pcu] (score -1, diepte 0) Netter referral Link....
[fzpww1p] (score -10, diepte 1) Früher hießen die Turnschuhe. Waren die billigsten wo gibt. Später dann hiessen die Turnschuhe chucks. Waren knöchelhoch, mit Stern drauf und 10mal so teuer. Jetzt heissen sie barfussschuhe.  sonderbare sohlenform bisweilen. 
Bin mal gespannt wenn sie einen neuen Namen für Badelatschen finden. Und so Berg Touren damit promoten. Mit river plansching included...
[fzput8p] (score -14, diepte 0) Barfussschuhe nur in Kombination mit veganen Hosen und Kürbis-Latte-Chai Fancy.

=== THREAD 1sksac4 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-04-13  SCORE: 15  REACTIES: 43
TITEL: Please help with shoes!
POST (source_id=post):
My whole life I've been a skechers wearer but I've now started to feel a lot of pain in my feet. I had womens slip ins and had too much pain in the ball of my foot. I switched to a newer pair of men's slip ins that say they are good for walking etc. Now I'm having a lot of pain in the heels and middle of my feet. I'm flat footed. I have WIDE feet. I walk consistently 8 hours a day for work. I dont make a whole lot to be buying new shoes every 3 months or so. Please help!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[og1j3q4] (score 21, diepte 0) Have you looked into insoles, rather than new shoes entirely?  Superfeet is what I would recommend.  Expensive (for insoles) but worth it, and cheaper than new shoes.  They have them for wide/narrow, high/low arch, etc.
[og1fax8] (score 11, diepte 0) Hokka. Sorrel. Keen. Merrell. All expensive but worth it.
[og1s7uw] (score 5, diepte 0) Go to a running store that can scan your feet. In nyc we have fleet feet. I found out I have a medium arch that needs support. Got one pair of pricey asics with a super feet insole and then put cheap Amazon insoles in all my other shoes. Game changer.
[og1ewgf] (score 4, diepte 0) Hoka and Altra are usually with a try
[og1ffti] (score 3, diepte 0) ASICS and keen has a wide toe box, very comfortable
[og1rdp2] (score 3, diepte 1) This is where my brain went as well. Also gel heel cups. They're a game changer.
[og1q8tg] (score 3, diepte 0) I had to give up Skechers when they moved to memory foam. 
It’s simply too soft of a sole and makes your feet splay unnaturally.

It took a while to adjust, but I’ve been wearing “bare foot” zero drop shoes ever since. I essentially were moccasin style shoes or Bedrock sandals.
[og1qvkk] (score 3, diepte 0) Insoles are the way to go! I have plantar fasciitis which leads to all sorts of compensatory pain. When I had massive ball of the foot pain I got some arch supports that are elastic with a little pad underneath the arch and that really helped!
[og1vpd0] (score 3, diepte 0) Ecco shoes are great. Look at Superfeet insoles will change your casual shoe (slip on Nike SB and New Balance skate slip ons for me) Sketchers are soft comfortable but lack true support in my experience. I like Merrell shoes as well.
[og1dyvz] (score 2, diepte 0) Hello /u/NonbinaryFattie! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[og1fak4] (score 2, diepte 0) Xero
[og2kvce] (score 2, diepte 1) Like once a year I will find a deal on Merrell Jungle Mocs and I will stock up, even if I don't need a new pair.
[og1kuoc] (score 2, diepte 0) I wear hiking shoes with orthotics. My insurance covers a good portion of the orthotics, so I am lucky. Sure feet green are really good too. I work on my feet all day too
[og5oi73] (score 2, diepte 2) Probably something similar to these. [**https://medi-dyne.com/collections/arch-compression**](https://medi-dyne.com/collections/arch-compression)
[og1vhlc] (score 2, diepte 0) Insoles, but ones that make a big difference in foot comfort will cost about $80-90 and they are def not bifl, you'll need to replace once a year or so. 
It's kinda like asking for bifl tires for your car, it's just not possible, they wear down & need replacement.
[og224a1] (score 2, diepte 0) Go barefoot. I love the Merrells. Takes about 4-6 weeks to get used to them but after that your feet get stronger.
[og24qzl] (score 2, diepte 0) Many running stores have a special mat you walk on that shows different features of your gait (like where you put a bulk of your weight while walking). They can also advise you of which shoes would meet your specific needs. Everyone at work wears HOKA and I went in to Fleet Feet expecting to buy a pair, only to walk out with a pair of New Balance shoes because of the feedback from the walking mat.
[og265au] (score 2, diepte 0) I highly recommend checking out Hoka (specifically the Bondi or Arahi in wide) or New Balance 990s. They’re pricey upfront, but they actually last. Also, try adding an over-the-counter insole like Superfeet Green, they’re a game changer for flat feet.
[og2bwb9] (score 2, diepte 0) Hoka Bondi they come in wide and extra wide. I will warn the wider you go the less color options you get. And maybe consider a custom insoles. My insurance basically covers them, if I hit my deductible it about $8-9 a pair plus shipping. I didn’t think it would make a big difference, but I decided why not try them if I didn’t like them it wasn’t a big loss financially. I couldn’t believe how much it made a difference. Although I don’t know if I’d consider them BIFL they are definitely worth the price. A lot of people in the medical field tend to buy hokas or brooks.
[og2gp2a] (score 2, diepte 0) You need to be fitted professionally for shoes. Running stores do it for free. Basically it helps you find what brands will work for your feet. Nike are the only ones that work for me, other brands work for other people depending on arch, width, toe box, cushion, etc.
[og2h1tu] (score 2, diepte 0) Like you I also have flat feet. I finally went to a "Fleet Feet" store to get some new shoes. They did their examination and recommended Mizuno to me. I'm on my second pair. 

Honestly going to a shoe store that can match your walking style/foot shape with the correct shoe is the best advice that I can give you.
[og2ik78] (score 2, diepte 0) It sounds like you need to find a good shoe store that will fit your feet correctly.

I was able to contact my HMO and get recommendations for shoe stores with expert staff who could match shoe ergonomics to my foot.

It made a huge difference. It turns out what’s comfortable for someone else is completely incompatible with my foot. There are entire brands where literally they do not produce a shoe that fits my foot. For example, Birkenstock. Everybody recommends them and they are agonizing for me to wear.
[og1rz7i] (score 1, diepte 1) Altra def has wide toe box and they’re wonderfully soft
[og5n5rj] (score 1, diepte 1) I don't mean to pick on you specifically, but this seems like a crazy BIFL take. The fresh foam style insoles and midsoles are really short lived. I love running in Hola, Altra, and Topo, but they are anything but long lasting shoes. Every pair I've owned the comfort of the shoe is long gone before the outside looks worn at all. 

Compared to brands like Vasque, Oboz, La Sportiva, A solo, and even Merrell, Hoka/Altra and other fresh foam padded shoes are just super short lived.
[og7cbnc] (score 1, diepte 2) I would agree with all of that except that I've never been able to find shoes from those brands because of my moderately wide feet, OP has made it clear their feet are W I D E. Maybe they've improved their offerings in the last few years?

I've also not had a ton of luck with those shoes indoors on concrete, not sure where they're working otherwise I'd have added Topo to my list of wide foot friendly shoes.
[og2fjpk] (score 1, diepte 1) Haunt the sales.  I got $120 Keens for half price and my feet love them.
[og5bkjh] (score 1, diepte 1) Altras are generally good but I have to buy the men’s for my wide foot. I know they’re less well made in the last few years but they still are good at reducing foot pain, maybe less for BIFL.
[og63suz] (score 1, diepte 1) Add Josef Seibel
[og6vbhq] (score 1, diepte 1) merrell moab 3s are on sale right now for about half price in Calgary. probably on sale in stores near OP also.
[og1fntq] (score 1, diepte 0) New Balance 990v3 or v6 are the gold standard. Made in the US to boot.
[og2gu0w] (score 1, diepte 1) This may or may not work - for me it caused me massive problems, I just needed the right kind of shoe.
[og2w0rz] (score 1, diepte 1) Do you happen to have the name, or a link to them? I’m a plantar fasciitis sufferer, and this sounds intriguing!
[og1s90f] (score 1, diepte 0) Sketchers are garbage. Hoka, model Bondi 8 and/or 9 saved my feet.  I added an insole. No more pain  if you can find them I prefer the older 8 model
[og1uyx2] (score 1, diepte 0) The firmer the sole the better. 

I’ve gotten to the point where I have to wear lace up shoes. I recommend a pair of Light hikers.  You whole body will thank you. 

Especially as we age, our feet need more support.
[og25ad5] (score 1, diepte 0) Highly recommend making the change to barefoot. I suffered feet pain for years. My feet have never been so happy and strong.
[og28ccp] (score 1, diepte 0) HOKA is really comfortable, you can try it.
[og2jxdk] (score 1, diepte 0) Sounds like plantar fasciitis. You need to see a podiatrist and get some professional orthotics, not just pharmacy insoles.
[og2qzqt] (score 1, diepte 0) I wear Orthofeet… They sell X-Wide.
[og34r00] (score 1, diepte 0) New Balance.
[og3vk08] (score 1, diepte 0) My daughter has foot issues.  I always ask her what she wants for her birthday. I know the answer already but I aways get a smile reaction from her. She always wants shoes and wants me to go with her.  This year she wanted to try SAS because they are made in America and promote orthopedic qualities.  Two pair and $600 later we walked out with a smile on her face.  She has had them for two months and still loves them.  I am skeptical but it's not my feet.
[og405f8] (score 1, diepte 0) [Kuru ](https://www.kurufootwear.com/pages/p-shoes-wide?g_acctid=339-858-5723&g_adgroupid=146516195456&g_adid=648232794438&g_adtype=search&g_campaign=Paid+-+Search+-+Brand_KURU+Efficient+%28US%29_G_AQ&g_campaignid=19684801116&g_keyword=kuru%20wide%20shoes&g_keywordid=kwd-316052780318&g_network=g&gad_source=1&gad_campaignid=19684801116&gclid=Cj0KCQjwy_fOBhC6ARIsAHKFB7_TNM51KMgss4Rkw0gmePvmVDjsw1mGsAe5HlgFAsPJsPjm2YJpz9saAkffEALw_wcB)is what my doctor recommended for my wide flat feet. I ruck for an hour a day and was getting a lot of foot pain (also in the ball of my feet) after using exclusively "barefoot" shoe brands (mostly Xero shoes) for a year after reading that it was healthier.  I have been fine and without pain since switching to Kuru, I find them very comfortable and I have been wearing the same pair of dressier shoes to work (on my feet all day) every day for the past eight months, and have three pairs of their sneakers I alternate for exercise, none of them are showing signs of wear yet.
[og44tbw] (score 1, diepte 0) If you're flat footed and on your feet all day, skechers usually don't give enough support. I'd try something like new balance in wide, brooks, addiction walker or hoka bondi, those are a lot better for heel and midfoot pain. They're also built to last longer and I've seen some pairs at shopwss when looking around before
[og98xc9] (score 1, diepte 0) Start with supportive insoles before buying new shoes. They ease pressure on your feet and will make your daily 8-hour walks way more comfortable.
[oha9e0a] (score 1, diepte 0) not sure if u or anyone suffers with ms or foot drag etc cadense has good comfy and supportive shoes

=== THREAD 1aqduxo ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-02-14  SCORE: 13  REACTIES: 43
TITEL: Does the foot pain ever get easier?
POST (source_id=post):
I started a line cook job a few days ago. I was only there for 6 hours and my feet were killing me! It took all night of resting to finally feel normal again. 

I was a line cook a few years ago before I had to leave the industry and I don't remember my feet hurting too much. So, my question is just like the title says. Do the aches and pains ever get easier to deal with? I have work tomorrow morning and I hate to say....I'm not looking forward to it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kqcbm8o] (score 47, diepte 0) Quality shoes and/or insoles. I also found that if I worked places with rubber mats, stay on the mats as much as possible. That part really helped me
[kqcc7kp] (score 18, diepte 0) Spending some money on good shoes is cheaper than back/knee/foot surgery in the future
[kqcfmy3] (score 17, diepte 0) Compression socks! I personally do sleeves for my knees but the compression helps with the swelling and circulation had horrible pain in my knees from standign for 10 hours a day until i started wearing them for my shifts night and day
[kqckiay] (score 10, diepte 2) I'm 6'3 and hovering around 270-280lbs most of the time. Those things were a welcome break from the concrete
[kqcfzf4] (score 9, diepte 1) This is solid advice, but there are some people who find those mats do more to fatigue their feet than anything else. My source is myself and the few times I've seen other people mention the same problem on this sub lol
[kqcdrcf] (score 9, diepte 0) Good shoes are important but, yes, from my experience, your feet are extra sore the first few days you’re using them more, then, gradually, they become less and less sore as time goes on. It’s like when you lift weights after a dormant period, and you’re extra sore then, too.
[kqdq3p1] (score 6, diepte 2) those bondi SRs have made my back problems disappear, cannot recommend those more
[kqcm7qt] (score 6, diepte 0) Buy a $30 massaging foot bath and some epsom salt, when I was a kitchen manager that changed my life!
[kqccia0] (score 5, diepte 1 OP) I just ordered some hoka bondi SR's with the wide toe box. Hoping this helps out tremendously cause they were pricey
[kqcc85p] (score 5, diepte 0) I'm a huge fan of Birkenstocks. Comfy, look good and fit my feet well. However, they're not for everyone. They took a while to break in, but ever since I've had no foot pain.

Also consider Snibbs if you want something tennisey- they're expensive and wear out faster, but worth it imo.
[kqduyju] (score 4, diepte 2) 100% this, just takes a few days. I remember going back to the line after COVID thinking my body was broken, but nah, I just turned into a slob and it took me a second to knock the dust off and get back to it. I rock Crocs with insoles tho, so finding good shoes is important, but this is just first week feet hurts
[kqcelb8] (score 3, diepte 1 OP) What a relief, thanks
[kqdzq1g] (score 3, diepte 1) I second this! When I was in my early 20s I lived in a big apartment with all restaurant people and they used to make fun of me for soaking my feet in epsom salt after a double. Then lo and behold all my epsom salt started disappearing. Pretty soon it ended up that we all had our own little buckets and we would sot around the living room after work, drinking and playing video games with all of our feet soaking. I even started dating a server and got him doing it too. It feela amazing
[kqcncle] (score 3, diepte 0) Most kitchen floors are pitched towards the various floor drains. So you're always standing on an angle. Some places are flat floored, but that's another issue. Finding shoes that are comfortable to you, is most important. I've personally found TimberlandPro and Columbia Facet Outdry boots/shoes to work best for me. Especially with some higher quality insoles. I currently have multiple sets of each brand, all having lasted years with proper care. Best traction I've ever had between them. It's like investing in a mattress. Things you use the most, should be what are replaced the least within reason.
[kqcbdv1] (score 2, diepte 0) Depends on the person really. Quality shoes and insoles will go miles and are always worth the investment. Clogs and the like make my achilles ache horribly so I wear ankle high Ariat boots with insoles and since i broke them in, foot/ankle pain has been at a minimum. But different things work for different people
[kqd8zc2] (score 2, diepte 1) Nah.
[kqefuuy] (score 2, diepte 2) I wear hokas maybe not the exact same you got, but i have no feet pain and i work 10-11 hour shifts. They hurt the first few days with any new shoe, but afterwards you should be fine.
[kqccqav] (score 2, diepte 1 OP) Thank you! If the HOKA'S I just ordered don't work out I'll just use the paycheck to try out all these recommendations until something works.
[kqd9xjy] (score 2, diepte 1) Birkenstocks and look good are two things that don't quite go together haha
[kqcjw9g] (score 2, diepte 1 OP) Thank you!
[kqcm54z] (score 2, diepte 0) Just had a real bad ingrown toenail, I had crappy shoes. Good shoes will definitely help.
[kqcr82l] (score 2, diepte 0) compression socks
[kqd0f76] (score 2, diepte 0) if the shoes dont help I recommend crocs , if they dont help you may have a foot issue. I have neuropathy in both feet , I though tit was my shoes .. it wasnt
[kqd41ex] (score 2, diepte 0) Orthopedic insoles are expensive but the best investment I've made for my feet.

Also, lose weight to what you weighted in your early twenties. Your joints and tendons don't adapt well over time if you're carrying an extra 40 lbs on your feet 24/7.
[kqdbrjc] (score 2, diepte 0) Dansko clogs
[kqdl4d1] (score 2, diepte 0) Kitchens destroy shoes quickly with all of the chemicals, moisture and grease. That being said invest in yourself. Proper shoes with wide toe boxes, and flexible soles. Those nonslip work shoes tend to be very heavy and not flexible.
I use these and they are much lighter than my old chef clogs.

https://www.tradeinn.com/traininn/en/xero-shoes-prio-all-day-sr-trainers/139094181/p
[kqdz4qf] (score 2, diepte 0) I soak my feet in water with epsom salts at the end of a particularly brutal shift. Make sure you have good shoes too! If you cant shell out the money for really nice non-slip shoes get some Dr Scholls inserts for them. Make sure you keep your toenails trimmed too. It sounds like a no brainer but if you slack on it and let them get even just a little too long it will hurt like hell. I personally get my chef shoes a half size too big because my feet swell like hell on a long shift. Solidarity, I dont have a car and theres no piblic transport were I live so I walk almost a mile to work and work an 8 hour shift. The walk home is pretty brutal so I always prop my feet up when I get home to alleviate some of the swelling
[kqejs58] (score 2, diepte 0) I can answer this!!

I suffer from flat feet, as well as overpronation, so my feet hurt extremely easily and quickly. When I first started, my feet hurt so bad by the time I got off my shift that I could barely walk. After working for almost a month, my feet got slightly more used to it, but I was still in crippling pain and had to take several breaks throughout my shift.

There was a post here about using not one, but two shoe inserts on shift, so I bought myself some arch support insoles and put them on top of the insoles that already came with my shoes. The fit was a bit weird at first, but holy hell, I can stand for 7 hours without sitting down now. I still have some pain, but it's NOT NEARLY as bad as it used to be. I HIGHLY recommend getting yourself some arch support and putting it ON TOP OF a second insole (which can be the one that came with the shoe or another one you bought).

I hear compression socks also really help if you also want to give those a try!
[kqf94ne] (score 2, diepte 0) I wear bare foot shoes, also no mats. Your legs and feet will be healthiest when you build up muscle support. You can go the other route and do extra support but that’s a bandaid solution.
[kqft8nv] (score 2, diepte 0) look into lower body physio routines that help strength and improve flexibility. All parts of the body are connected! Example: weak muscles on your legs may put extra strain on your foot area

I suggest kneeovertoes and moveu on IG as starting points
[kqfv134] (score 2, diepte 0) Timberland Mudsills.  Break them in before you wear them to work or you may never walk again.
[kqgu9ny] (score 2, diepte 0) Get a med card and get dr Solomons restore lotion. Rub the feet down every night works like a chaarm
[kqgwy7b] (score 2, diepte 0) My insoles cost $80, worth every penny
[kqkcw3o] (score 2, diepte 0) I got danskos like 10 years ago and have never had foot pain again. Any time I try another shoe I get pain. I do however roll my ankle sometimes . But not too bad.  I just get like a half size bigger so they slide off the heel a bit.
[kqcbpv3] (score 1, diepte 0) Get a bottle of rubbing alcohol and a bag of cotton balls. Sit on the edge of the tub with your feet inside the tub. This is to catch any drips. Get a couple of cotton balls soaking wet with the alcohol. Rub this all  over the bottom of your feet. The cotton balls need to be wet and not just damp. Your feet will feel so much better. You're welcome.
[kqi1qz2] (score 1, diepte 2) lmao I believe they look good in the realm of kitchen shoes. however I'm also queer so that may be an influence lol
[kqckkx9] (score 1, diepte 1) Definitely this.
[kqcsnos] (score 1, diepte 0) Do you have to go up and down stairs a lot? I worked in a place where the walk-in was downstairs and I was always shuffling up and down bringing product up to prep to the line. I found that kinda made the pain a lot worse
[kqcucwu] (score 1, diepte 0) Good shoes + insoles help, but even with those when I started, I remember having tons of foot pain the first week, which then decreased significantly.

But I was 20 at the time and that probably had an effect.
[kqd2o2p] (score 1, diepte 0) Seconding the shoes/insoles/mats parts, but also merino wool socks and epsom salts. I’ve added insoles and new shoes and the wool socks all recently, and holy FUCK has it made a difference!

Epsom salt soaks, though, so good for muscle pain/fatigue.
[kqdljmj] (score 1, diepte 0) Stretch.
[kqeul08] (score 1, diepte 0) When I first started our, ibaas doing 10ish hour shifts and my feet were killing me about half way through each shift, after a month or so it is nit noticeable at all
[kqewqa5] (score 1, diepte 0) In addition to good shoes and the other things folks are recommending, it was really important for me to move around as much as possible when doing stagnant/tedious prep tasks ahead of service. A lot easier to be constantly moving in the middle of service, obviously, but I had to be mindful to move ahead of service as much as possible.
[kqtm0uu] (score 1, diepte 0) Oofas (think crocs, non slip) are the best thing that’s ever happened to my feet.  $79 on Amazon
[kzlwr4e] (score 1, diepte 0) Big toe and arch and ankle. Strengthening exercises. For each.

