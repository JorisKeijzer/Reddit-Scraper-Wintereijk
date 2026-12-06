# Label-batch batch_0225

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
Schrijf het resultaat naar `batch_0225.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1y2tuew, crrbb2, y9ato9, j4o4q0, 10rjrnx).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1y2tuew ===
SUBREDDIT: r/Nurses
DATUM: 2026-11-22  SCORE: 34  REACTIES: 54
TITEL: Hospital nurses, how often do you replace your work shoes?
POST (source_id=post):
I've been using a pair of Bondi SR HOKAs for about 2 years. The cushion and support were great when brand new but now my feet are \*aching\* after work; I've already gone through a few supplemental layers of Dr. Scholl's and it doesn't help much. 2 years seems like a long enough time to need new shoes but I wanted others' opinions first (I thought my HOKAs would last longer before being really worn down but I guess not). 

Anyone else here have similar HOKA shoes? How often do you replace your work shoes?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19t12afzabn9c] (score 90, diepte 0) 2 years is a long time for shoes you wear more than 36 hours a week.
[19t16nlj0fqm8] (score 57, diepte 0) Every 6 months.  They get a lot of miles.
[19t169oedj0xu] (score 25, diepte 0) Your feet are telling you what you need to know.
[19t13vxtdmao3] (score 17, diepte 0) Whe  I worked full time i had 2 pairs of shoes to trade off every other day so they didnt wear too fast but still bought one new pair every 6-12 months. Im now PRN float pool and still have 2 pairs of shoes but seem to out less miles on them here. Im due for some new ones. Honestly shoes are a huge part of being mobile and capable at work. Shoes for work are something im always wiling to splurge on a little bw cause I spend soo much time in them.
[19t13jx8xdoxx] (score 14, diepte 0) Heres a great article on how often runners should change their shoes. https://www.runnersworld.com/uk/gear/shoes/a63040792/when-to-replace-running-shoes/  

We’re not running all day and they are not on concrete for twelve hours. 

I always buy two pairs and alternate them and purchasing a new pair at least every six months. Ive learned though that at about 4 months I can really feel a difference between the new and the alternating pair. So if my budget allows I will buy one every 4 months. 

I walk 6 miles a shift on average or about 430 miles every 6 months. Im a big dude at 100kg, 6’2” which also plays into how long my shoes last. Shoe thickness doesnt increase with shoe size for some reason. 

You didnt mention discomfort but If you’re still in your twenties and fit you shouldnt have back, hip, knee, or foot pain at the end of the average shift or stiffness the next day. If you do-somethings not right. Maybe its your shoes, maybe its a lack of stretching at the end of a shift, maybe the lack of compression socks, or maybe your feet need a different kind of shoe. 

I spent a fortune trying different shoes but once I found my match it was worth every penny.
[19t14703j15dx] (score 14, diepte 0) 6-9 months, not more than a year. Once they retire from work tho I move them to house/housework/camping shoes, so always have a decent pair of Brooks, Hokas or other decent brand to be waking around in.

When I first became a nurse 6 years ago I wore whatever shoe Costco had in stock. Not to knock Costco shoes, but they didnt provide me with the back support I needed, and my wife said it was probably time to upgrade now that I would be walking a lot more at work
[19t16iz11u6bo] (score 10, diepte 1 OP) I think this is the answer I was looking for, thank you
[19t166be2uxs0] (score 8, diepte 0) I wear mine until I start feeling my back or feet ache. Then I know it’s time.
[19t13juckdev8] (score 7, diepte 0) Depends on how much you work.

Just like a runner replaces their shoes after x amount of miles, you should be replacing yours when they are no longer supportive.
[19t1432ae1wg2] (score 7, diepte 0) I have 4 different pairs I cycle through. I try not to wear the same pair in a work week. 

If the outer peels/flakes/ or other signs of break down especially with support, i retire them.
[19t1i8ehfr0xs] (score 6, diepte 0) I have four pairs that I rotate through, replacing 1 of those every 6ish months or so. Just like bras you should not be wearing the same pair of shoes 2 days in a row. They need time to rest and re inflate. They will wear slightly different as well, even if you got the same exact pair. I have a pair of Alegria’s, Hoka and then 2 different pairs of Flux shoes I rotate though right now
[19t2poozn1h8k] (score 6, diepte 0) Girl. Danskos. Buy now. Not the 2.0 ones, get the professional ones. They will last and last and last. And all leather so you can just wipe with the purple hospital wipes. And get you the high waisted wide leg scrub pants to wear with them, girrrrrl be at work looking so fly and feeling good.
[19t12tyhdjnuq] (score 5, diepte 0) 6 months.
[19t14mym41oxv] (score 5, diepte 1) Came to say this. As both an ER nurse and a marathon runner, I replace shoes frequently.
[19t159cisy4qr] (score 5, diepte 0) 2 pair ever 6-8 months. I wear com socks and pair of regular socks to start the shift, when i get halfway through i take off the reg socks and change shoes to pair 2.  Helps a ton with foot and leg soreness
[19t18w4427ji9] (score 5, diepte 1) Same here, back, hips feet ache- time to replace them.
[19t1b4voy2g74] (score 4, diepte 1) Me three and my back, hips and knees make sure I remember
[19t1hu372b91g] (score 3, diepte 0) They lose their bounce about 6 months in or less.  I tend to stretch it to a year but I feel the difference enough to replace it at 6 months
[19t1idsci20ea] (score 3, diepte 0) Dansko’s, once every 5 years (or PRN)
[19t1ieyvv21s4] (score 3, diepte 0) I don’t. I still have my first pair of Danskos from 11 years ago. Because I own so many pairs of work shoes (Dansko-15 pairs and Clove-13 pairs) that I rotate them every shift I work, so I don’t have any that are worn out to the point of needing to be thrown away. I think these shoes will still be good up until I retire many years from now.
[19t14wmdin24i] (score 2, diepte 0) I have multiple pairs that I cycle through
[19t182ubnsvb6] (score 2, diepte 1) Yeap same for me.
[19t1eblmnnmgw] (score 2, diepte 1) This
[19t14rrv79gub] (score 1, diepte 0) I usually replace every 2ish years
[19t183ar09i83] (score 1, diepte 0) 6 months
[19t18bu2bap37] (score 1, diepte 0) Damn lol I change mine every 6 months or so
[19t18xaejkkn5] (score 1, diepte 0) I used to wear Kuru footwear at work. Loved those shoes. Would have multiple pair and switch them out. Probably 9 months each pair if I didn’t rotate them.
[19t2u44tyh6dd] (score 1, diepte 1) Did you buy those in a store or online? Its the first time Id heard of them. I went to their website and it looks promising. I have weirdly shaped feet. Im an 11.5 wide and need a wide toe box and low ankles. Any advice on which style?
[19t1975cdernk] (score 1, diepte 0) I wear on clouds(the plain model) I wear those mugs until they fall apart.
[19t19l1g1bl39] (score 1, diepte 0) Every 2-3 years
[19t19l96pqrup] (score 1, diepte 0) Every 6 months.
[19t1d5iro7yww] (score 1, diepte 0) When they start to fall apart...every year or so...
[19t1fws2b4whw] (score 1, diepte 0) You are supposed to replace your shoes at least every year, but six months is more appropriate for the amount of time you’re on them as a nurse if you don’t rotate pairs.
[19t1nb14vampu] (score 1, diepte 0) try Kuru
[19t1rsim2z2bk] (score 1, diepte 0) 6 months. I have a new pair and an old pair. I wear the new pair 2 times a week, and the old pair for the remaining day. After 6 mo the new pair is the old pair and I replace them.
[19t1ussg87lhg] (score 1, diepte 0) 6 months with athletic shoes. Clogs lasted until they fell apart \~2 years.
[19t29kyunylj7] (score 1, diepte 0) I wear the same shoes you do. I replace them pretty much every year on the dot. I end up thinking “hmm, these don’t feel so great anymore”, I look up when I replaced them last, and it’s almost exactly a year. 

FWIW, my blue collar husband replaces his work boots every year just about like clockwork. So did my blue collar dad. They even got an annual boot “allowance”. A year seems like a pretty average lifespan for shoes that see a lot of heavy use.
[19t2n3qecdev5] (score 1, diepte 0) I average about 15,000 steps per shift, and work full time. I replace my Hokas every 2 years or so— I’m on my third pair. They’re genuinely the most comfortable/supportive shoes I’ve tried, and two years is a decent lifespan for shoes that are clocking 1,200+ miles per year lol
[19t2oqujf3gck] (score 1, diepte 0) About once or twice a year

Even hoka wear out
[19t3253c1x9qc] (score 1, diepte 0) I'm an ER gremlin and wore the same pair of Nike Free Runs for the past 5 years. Lucky to not have any issues though. I just replaced them with Asics Cumulus.
[19t3np0q9185g] (score 1, diepte 0) I wear zero drop shoes (barefoot shoes without the stupid toes), work only part time, and probably replace yearly.  Like others have said, the old ones become yard work, kayaking, mudlarking shoes!
[19t3tv36hmfeq] (score 1, diepte 0) I usually buy new insoles like dr. Scholl's every few months. As long as the shoes aren't worn out where they have no grip bottom or dont have holes/ clear stains on them, replacing insoles every few months saves me money and keeps my feet from hurting. A set of shoes could last me 1-2 years depending on how much i work. I usually do about 3-5mi of walking on days I work so anywhere from 15-25mi/wk.
[19t3vn39vcz9e] (score 1, diepte 0) I used to wear converse. My last pair I wore 10 years and was walking down the hall one day and the whole sole fell out. I wear Birkenstocks now and have this pair almost 2 years.
[19t4yu4cyq5j4] (score 1, diepte 0) When I worked in the hospital I bought every 4-5 months. 2 years?! My feet would have been killing.
[19t57nwrvtcoy] (score 1, diepte 0) Ever 4-6 months. Whenever my feet start to consistently hurt after a 12 hour shift. They shouldn’t if you have the right shoes. For reference, I’m no spring chicken (40) and oscillate between hoka bondis and kuru’s. It’s a $200 expense 3x a year but worth it
[19t5j8e1zgqdh] (score 1, diepte 0) Yearly
[19t5syrqxuohx] (score 1, diepte 0) I learned this from another nurse and its kinda how to get more out of your usage of your shoes. Getting 2 or 3 pairs and switching them out weekly keeps them for years since the supports can actually bounce back before they have time to wear too much. Cause normally I feel like shoes can last 6 months to a year. And my 2 pairs that I have, have lasted me the last 2 years and I’m not aching at the end of my shifts still so I think I have another year or more in both. Yes it’s expensive to invest 2 shoes at once but a few places do buy one get the other 50% off and it ends up being cheaper ish that way.
[19t6143auz341] (score 1, diepte 0) Med surg nurse here.. and every two years 🫣.. I wear brooks
[19t74gd4je7i9] (score 1, diepte 0) Ok I got custom orthotics and put them in brooks Ariel’s and they aren’t pretty but maaaaaan oh man also custom fitted compression socks

However yeah q6mo or yearly
[19t7x9togb5hc] (score 1, diepte 0) I walk 5mi approximately a shift at work and change out my shoes every six months. My feet love me. I’m bougie like that!
[19t8z4qpm2r9e] (score 1, diepte 0) When I see holes in them (Murse)
[19t9adqm5ei6c] (score 1, diepte 0) I go through hokas in 4 months.   
My Dansko boots are at 2 years and going strong.
[19tdh18qsu3cw] (score 1, diepte 0) My husband loves his new balance sneakers. They actually have one that’s for working and has a steel toe and my husband, who has frostbite pain from the military, loves them and finds them most comfortable. He’s had for a couple of years and they hold up great and the original comfort is still there he says
[19t3gcekmnrep] (score 0, diepte 1) Agreed 💯

=== THREAD crrbb2 ===
SUBREDDIT: r/medicine
DATUM: 2019-08-17  SCORE: 9  REACTIES: 54
TITEL: Shoes for long days?
POST (source_id=post):
Hey everyone. I'm currently a MS4 looking at going into general surgery. I decided to invest in some Danskos, which are great for when I'm just standing in the OR, but when were running all over the hospital they're no good. They weight a half ton and don't breathe what so ever so my feet burn up. A lot of people recommend Hokas and this other brand called Altras. Was wondering if anyone had tips or insight on these (especially the Altras) or any other good shoes before I invest some more coin on them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ex9e7up] (score 20, diepte 0) Adidas ultraboost EQTs
[ex9w4vp] (score 14, diepte 1) Go full hog and get the ultraboost laceless - it's like a small cloud gently hugging your feet.
[ex8r245] (score 10, diepte 0) Here in Switzerland you see a lot of personnel wearing „On Cloud“ shoes from „On running“. Haven‘t tried them yet but going to buy myself a pair too. Half a hospitals personnel can‘t be wrong, haha.

However I‘m not sure if they‘re available in other countries since it‘s (I believe) a swiss brand

Edit: link to the webpage (I’m not affiliated)

https://www.on-running.com/
[ex92g4z] (score 9, diepte 0) Mod to make Danskos better for covering large distances - you may be able to keep them! 
https://i.imgur.com/OKhtRR5.png
[ex8xcpi] (score 7, diepte 0) Head on over to r/nursing and search this topic. There are literally hundreds of posts about the best shoes for being on your feet all day

I do love altras personally, I think they’re great if you like “barefoot” type shoes. If you like a thicker sole and more support, they don’t really provide that.
[ex9xzhj] (score 7, diepte 1) Would it be okay for me as a medical student to wear ultraboosts during rotations? They are extremely comfortable shoes but they look casual.
[ex9zbg6] (score 7, diepte 2) depends on what rotation you're on. If you're in scrubs UB's are ok if you're in clinic and have to go business casual/white coat i think allbirds are ok, I would also highly recommend cole haan lunargrands.
[ex95xsd] (score 6, diepte 0) merrells brah. they're the best move. a kickass attending on my surgery rotation in med school wore the same merrells as me and we bro'd down about them. i can kick shit in them, go to shows, day hikes, and wear them in the hospital. perfect shoe.
[ex8zra0] (score 5, diepte 0) Merrell World Vue Mocs are very comfortable and light. Also waterproof.
[exbkvcx] (score 5, diepte 1) Our hospital dress code says "comfortable & appropriate footwear, closed toed shoes only in clinical areas", dress code is the same for all staff. Yet our program interprets this as "Only dress shoes are allowed".

To be fair I never stopped wearing sneakers, nor will I ever...until/unless I can find a dress shoe that doesn't suck, I'm not gonna hurt all day every day b/c of stupid rules.
[excwacl] (score 5, diepte 0) More importantly, buy some nice compression socks. Shoes basically make a difference for me as long as there is some support. Compression socks keep my feet from aching if I do 3 12hr shifts in a row - RN
[ex8ylc2] (score 4, diepte 1 OP) This was my concern. I think trash would be something I'd like, but people say they're hard to adjust to.
[ex8yocw] (score 3, diepte 1 OP) These were actually at a running store I just checked out!
[ex9wwps] (score 3, diepte 2) I have several variations of ultraboosts in my weekly line up but I haven't found anything as comfortable for standing for hours during a long surgical case as my UB EQT 93-17's. For every other rotation or situation i love the UB Climas
[exb33pr] (score 3, diepte 0) Forget danskos. Go with waterproof, rubber soled cowboy boots. You won't have to wear shoe covers ever.
[ex9qwoz] (score 2, diepte 2) Try going to a running store that offers a gait analysis with a treadmill, pressure sensors, and video. There might be some odd little things to keep in mind like ankle stabilization, tightness on the exterior part to keep your foot from rolling, etc. Or even better, do a quick consult with a PT or ortho.
[ex9wim3] (score 2, diepte 5 OP) Definitely worth considering. I've always had shite ankles and did some PT for it. I imagine my best bet is some orthotic, but since I run and am always on my feet it's a good idea.
[ex9xkor] (score 2, diepte 8) Oh that sucks :( the REI pair I have is definitely very sweat-promoting, although those are amazing overall because they come with a little strip of extra cushion on the back to prevent blisters. 


Again, I’m not qualified to formally speak on any of this, but I’d think that if socks are enough to make your feet hurt more then maybe you do need to further address the ankle issue in a more formal way.
[ex9xodu] (score 2, diepte 9 OP) Very true. I'll start looking for someone who can analyze a stride.
[ex8sd6a] (score 2, diepte 0) I know you want to switch from danksos, but if you ever find yourself considering them again the XP 2.0's are lightweight and much more comfortable and breathable than the standard ones imo.
[ex96ltx] (score 2, diepte 2) Altras do have different levels of sole thickness/support so you might be able to find some that work for you, but none of them are as heavy as normal sorts of shoes
[ex93cki] (score 2, diepte 0) allbirds
[ex993ye] (score 2, diepte 0) When I was a scrub nurse I had a pair of Chaco clog like shoes that had the right balance between support, comfort, and protection.
[exc81f7] (score 2, diepte 1) This! Own three pairs now.
[excbiwl] (score 2, diepte 1) Got 2 of them so comfy. Also a huge fan of the primeknit nmd with ultraboost
[exa6wfp] (score 2, diepte 0) [Duluth trading wild boar mocs](https://www.duluthtrading.com/mens-wild-boar-leather-mocs-49521.html)! Look good, feel good!

Edit: link
[exadue1] (score 2, diepte 0) Calzuros!
Also an MS4 going into gen surg and these have been a god send. Similar to danskos in that they are clogs but they are much lighter. It’s easy to run around the hospital in them. 

P.S. All the surgery residents wear them at my institution
[exbh2rf] (score 2, diepte 2) Very good arch support
[exatyyg] (score 2, diepte 0) I wear ultraboosts but apparently some hospital dresscodes prohibit sneakers.
[exbxxuh] (score 2, diepte 0) I’ve got some slip on Merrill Jungle Mocs with a good insole. Love them.
[exc7mh4] (score 2, diepte 0) My dansko's from med school fell apart during my last year of residency. Switched to Birkenstock Tokyo supergrip and have loved them so far. They're not soft & squishy like ultraboosts or other sneakers, but comfortable enough for both standing during long cases & walking all over the hospital for consults.
[excz19h] (score 2, diepte 0) one of my colleagues swears by mephisto. I personally like johnston and murphy.
[exfdfdg] (score 2, diepte 0) I use Birkenstock - Arizona for my day-to-day stuff and hospital issued shoes for messy operations.
[exj2lxn] (score 2, diepte 0) Hokas are the only shoe I’ve found so far that offer both the cushion for comfort and support my feet crave during long days. It’s relatively easy to find one or the other, but I’m eventually in pain without both.
[ex9vtio] (score 1, diepte 3 OP) That's true. Would be good to know if I have any gait issues.
[ex9wamg] (score 1, diepte 4) There could be some that aren’t clinically significant or worthy of a diagnosis, but problematic enough to be more sore than the average person. Aside from good insoles and shoes, there could be some easy exercises for flexibility, ROM, or strengthening that you could do at home. A PT could even give you some general suggestions for preventative exercise and it really just takes the one initial appointment for them to say “foam roll this, do some lunges, do the airplane foot exercises 3x a day for 30 sec at a time”.
[ex9wyeb] (score 1, diepte 6) Oh another thing (not EBP and might be placebo) is compression socks that have targeted compression areas. I swear those give me as much arch support as an actual shoe designed for that. It’s basically a regular sock everywhere except the bottom of the foot in the arch, which is a mini section of underarmor-type material. They’re usually under $10 a pair so worth trying IMO even if it really is just placebo. I’ve bought them by accident at Costco, then  on purpose at REI.
[ex9x52e] (score 1, diepte 7 OP) I actually got a pair and noticed they make my feet hurt worse when I wear them with Danskos. Don't know why, But they made my feet super sweat and achey.
[ex9yyju] (score 1, diepte 10) Good luck!! In the meantime, maybe invest in a nice foot massager to use at home. The rolly ones that kind of look like an abacus are very very cheap and provide some nice short-term relief.
[exda0o3] (score 1, diepte 1) Those seem pretty popular in the hospital affiliated with my school as well! In the US
[ex8yi0y] (score 1, diepte 1 OP) I think these are what I have.
[ex971l6] (score 1, diepte 3 OP) Gotcha. Im looking at these because outside of the hospital I wear flatter shoes like Nike frees and vans. Figured it made sense to just have a thicker soled version.
[ex9h3vc] (score 1, diepte 4) You can also buy insoles like SuperFeet. That gives you much more flexibility when shoe-shopping.
[ex9pa48] (score 1, diepte 5 OP) Can't say I've heard of these before these fitnin Dansko or other shoes.
[ex9qdee] (score 1, diepte 6) That’s just the first brand I thought of but there’s many out there. Usually the brands all have multiple insole types in terms of thickness, density, etc. and you can cut them to fit any shoe. There’s also some REALLY fancy ones that are almost orthotics level. 


I’ve also had success from looking at forums for trade show staff or admin assistants. They tend to have more suggestions for fashionable shoes. 


I don’t work in a hospital so YMMV with my advice. I do outpatient in-home therapy, so some clients have me on my feet a lot but lately I’ve been taking cases that involve more sitting :p
[ex9qndm] (score 1, diepte 6) I personally do BEST in knee high leather boots with a very small heel. I think maybe because they stabilize my ankle too. I’ve done a spontaneous 4hr climb up a steep-ish mountain in them (very long story) and they performed as well as my fancy hiking shoes! For regular life, I wear 100% leather flats because those conform to your exact foot shape, and I also wear insoles if the shoe doesn’t have a good one built in.
[ex9ev84] (score 1, diepte 1 OP) What merrels do you recommend
[exat2ev] (score 1, diepte 2) I've worn Merrills for years in the hospital.  [These](https://www.amazon.com/Merrell-Mens-Waterproof-Hiking-Beluga/dp/B01HFA6TX4/ref=sr_1_4?crid=6ZMZDU7UH4MB&keywords=merrill+moab+2+mens+waterproof&qid=1566115180&s=gateway&sprefix=merrill%2Caps%2C214&sr=8-4) are the ones I have now.
[exbg4b5] (score 1, diepte 1 OP) I've seen some people with these. I tried some of the workers Crocs and they didn't seem to have the support I was hoping for. Are these more supportive?
[exaq8ip] (score 1, diepte 0) Brooks running shoes are what I used, if dresscode allows for them.  They are an actual training sneaker, so lots of foam padding and super light.  I just get whatever is on sale from last season off of Amazon or Nordstrom Rack or whatever discount retailer, as I am not an elite athlete that needs the latest and greatest in shoe technology.
[exas6rd] (score 1, diepte 0) RM Williams. I love my Comfort Craftsman because it loves my feet.
[excbblq] (score 1, diepte 0) I agree that either ultra boosts or on clouds are the best
[excbk7k] (score 1, diepte 0) I put insoles in my Allbirds and have never been more comfortable in the OR. The cost of breathability is that they will soak through (which will ruin your day if it happens in the morning). It helps that they're machine washable, though.
[exe0imi] (score 1, diepte 1) This this this.

=== THREAD y9ato9 ===
SUBREDDIT: r/medicine
DATUM: 2022-10-20  SCORE: 65  REACTIES: 53
TITEL: What’s your most breathable shoe that can withstand a needle or scalpel being dropped on it?
POST (source_id=post):
I’m tired of having hot, sweaty feet..

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[it4lrqq] (score 56, diepte 0) https://www.birkenstock.com/us/birki-polyurethane/birkiair-core-polyurethane-0-puantistatic-u_6642.html#sz=120

I have had mine for 25 years! Soap and water when gross. Swap in a new cork footbed every so often.
[it4ldbf] (score 19, diepte 0) Calzuros with the vent holes
[it569gw] (score 16, diepte 0) I just wear cowboy boots; Ariat has good workwear cowboy boots with non-slip, perfect in nasty OR.  Surprisingly comfy and no sweaty feet cuz the boot mouth actually lets air in and out.  Now, about scalpel though... it will still go thru.
[it565x0] (score 15, diepte 1) Yep this is it. I didn't have the Air model initially, so didn't have holes. The Air model with the holes is a game changer, this is my recommendation to everyone now
[it4q9kn] (score 14, diepte 1) If you ain't Birkin you ain't working
[it55rw9] (score 12, diepte 0) No one mentions Dansko clogs? Or their analogs? My go to for 28 years.
[it4j19a] (score 11, diepte 0) https://www.vans.com/en-us/categories/color-trends-c5055/slip-on-pvn000eyeblk?recipe=21b871f25b1f556008e755b619bb53b4 tough canvas on the top, no laces to get filthy or bloody, slip on for easy off at home to keep your fingies clean.
[it56f5z] (score 10, diepte 1) You don't know what an 11 blade can do to your shoe...
[it5lo6b] (score 9, diepte 1) 25years?!? 1 pair?? My second pair is almost destroyed I’m a 4th year resident. Only wear them at work.
[it74b8w] (score 9, diepte 1) Birki squad, clog up

So freaking comfortable, so ugly
[it4pdmr] (score 9, diepte 0) Merrell Alpine Sneaker.  And they come in fun colors if that's your jam.
[it52y32] (score 9, diepte 1) Jeez how often are you dropping sharp knives onto shoes and not moving your foot away. In my short thirty years I think I've done that zero times
[it5rvp6] (score 9, diepte 1) If you're going the Crocs route, the Bistro is the one to get, and the Bistro Pro is even softer than their regular ones. Nonskid sole designed for kitchens (which are also workplaces with slippery-when-wet-and-they're-often-wet floors, icky things you want to wash off your shoes, and sharp objects).
[it4kuvc] (score 7, diepte 0) Nobull mesh runners have worked for me. Wear them to the OR and run to ED and back. Would recommend shoe cover in OR because they do not do well with bodily fluids. Haven’t done the scalpel test yet tho
[it7a25p] (score 7, diepte 2) 🤷‍♂️ same, OR only. I mean I’m just standing there, or wearing out the same path from OR to pre-op to dictation to recovery. I’m not sure how they would ever die 😀
[it5ric4] (score 7, diepte 2) I have almost bought a pair of Tecovas several times just to have on call...

for no reason other than that they sell a boot called the "goat roper". Which is a roper boot made of goat leather. There could be no other.
[it7jilx] (score 7, diepte 1) Aka the least breathable and sweatiest shoes known to mankind….
[it559vz] (score 6, diepte 1) I used to wear Vans for use as a chef. If y'all need a more non-slip version look for Vans Made for the Makers that range in classic slip on to high top skater, and range from canvas to leather/suede.
[it9dcag] (score 6, diepte 2) I feel like Birks aren’t made as well as they used to
[it7jdg2] (score 6, diepte 1) They are not particularly breathy but I love mine!
[it69sar] (score 5, diepte 2) Birkin bags too pls ❤️
[it833gi] (score 5, diepte 0) Have you considered steel toe shoes? They make some really nice ones that look just like regular tennis shoes
[it4lykx] (score 4, diepte 2) I mean. Get black ones and wash them occasionally.
[it7gumu] (score 4, diepte 1) I’ve had my Birkenstock Profi clog for 11 years now and the top of one started to crack so I temped it with some suture.  For ~100 these shoes a very long time
[it53vbu] (score 4, diepte 0) My all time favourite OR shoes are Merrell Encore shoes.
[it54huv] (score 4, diepte 0) Shitty work crocs. Ugly but comfortable and safe
[it6b88u] (score 4, diepte 0) How many times you drop a scalpel to the floor? Like this is my last concern
[it8wvom] (score 4, diepte 1) Not traditionally worn in ORs due to anesthesia gases and spark potential, but I'm not sure what the modern safety regs are (fewer explosive gasses, better shoes).
[it4jcca] (score 3, diepte 1 OP) How easy is it to clean blood off those? I think those could be a good pick!

And your feet stay cool in them?
[it4jfi8] (score 3, diepte 2) tooth brush and soap easy peasy
[it4tevn] (score 3, diepte 1) >https://www.vans.com/en-us/categories/color-trends-c5055/slip-on-pvn000eyeblk?recipe=21b871f25b1f556008e755b619bb53b4

I have these in the leather version! I get a new pair every 8-10 months because I wear them out, but I was going to suggest Vans!
[it6x6uh] (score 3, diepte 1) Those are expensive crocks
[it5iuau] (score 3, diepte 1) Tecovas are also a solid entry level boot.
[it5ur3x] (score 3, diepte 3) I’ll follow up with my two other favorites. Blundstones for everyday clean and waterproof boots, easily able to wear to meetings or in the OR. Lucchese if you want to get a high end boot that will last a long time feels like you’re walking on air.
[it5ywtr] (score 3, diepte 0) Wool socks?
[it84x7p] (score 3, diepte 2) Better than you think. Remember that these are worn by factory workers for 12+ hours a day. I had some when i worked at a die cast plant just outta high school. They were more comfortable than my regular shoes.
[it8w3vg] (score 3, diepte 0) Team Merrel Jungle Mocs checking in. “Water proof, scalpel resistant” (TM)
[it4n1jy] (score 2, diepte 1 OP) Thanks those are nice!
[it6xhop] (score 2, diepte 1) 100% this- I have nice looking black Ariats I can wear to clinic + OR, and a less nice but very tough pair of Justins that I happily wear into trauma and liver cases with zero issue.
[it8sy8c] (score 2, diepte 1) Also isn't the handle way heavier than the blade? If it fell that far wouldn't it end up handle-first?
[it74289] (score 2, diepte 0) Hole-less crocs
[itci2ti] (score 2, diepte 1) Carhartt makes a composite toe shoe that I wear all the time.
[itcrzgl] (score 2, diepte 0) I’m a huge fan of Doc Martens. Durable, comfy, cleans easily, and breathable. Highly recommend their Doc Socks for breaking them in- they’re painful the first few days without them but comfy from day one with them.
[it5xzfe] (score 1, diepte 1) Love mine
[it6zhx3] (score 1, diepte 1) Second calzuro
[itg14n3] (score 1, diepte 2) I'm not sure they will withstand a sharp object, but I've cleaned my Crocs with alcohol and chlorine. It shortens their lifespan but you can certainly do it. I love them.
[itam5c4] (score 1, diepte 1) This is the way.
[itg6o93] (score 1, diepte 2) Still more comfortable than most shoes. And easy to clean blood and other bodily fluids off of. 👍🏻
[it83hgf] (score 1, diepte 1 OP) That seems excessive and probably doesn’t breathe well.. but I’ve never thought about it.
[itsrcag] (score 1, diepte 2) The metal is totally encapsulated if the shoes are in good repair. Assuming that, if anything happens that breaks the encapsulation, the entire hospital is probably having an extraordinarily bad day.
[it4nt8w] (score 0, diepte 1) This is the way.
[it5h6wk] (score -1, diepte 0) Search for shoes made with Kevlar. Naglev is one brand that makes hiking shoes ( on the more expensive side). But there are cheaper options. 

The other trick is to change socks throughout the day. And using something that wicks well ( some wool mixture is best).
[it5182b] (score -9, diepte 0) Um any closed toe shoe can withstand a scalpel being dropped on it? Have you ever cut your skin by dropping a sharp knife on a shoe? It just bounces off lol

=== THREAD j4o4q0 ===
SUBREDDIT: r/Residency
DATUM: 2020-10-03  SCORE: 376  REACTIES: 52
TITEL: NP saw patient in urgent care for foot pain (little kid that jumped out of bed and twisted his ankle). She told the parent “I’ll send you to the emergency because I don’t know how to read x-rays”
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g7kl8my] (score 195, diepte 0) Report
[g7klpc5] (score 131, diepte 0) Aren't they supposed to have radiologists read the films?

Also, I'd be curious if the kid met the Ottowa Ankle Rules.
[g7ksbpy] (score 121, diepte 0) Honestly the issue here is hospital admin being super cheap and not having a doc. At least the NP wasn't overstepping her level of training and pretending to read an Xray. Wish there was a governing body to report the hospital for inadequate staffing of urgent care. Who are you reporting it to?
[g7kx4ct] (score 116, diepte 1) This post has been reported to AANP website.
[g7knqjx] (score 100, diepte 1) Yes, we have radiologists reading all the images. I have no clue why tf she did that. 

And yes, he met criteria for X-ray.
[g7kvt2c] (score 91, diepte 0) At least the NP identified their own limits.  No way they should be practicing independently though.
[g7kunp9] (score 66, diepte 1) I made an internal report for patient safety. 
Those go to the compliance department and HR. 

She could’ve done the X-ray and waited for the official read. They’re usually back very quick, within 30 minutes.

I’m not expecting her to interpret the image herself. I didn’t. I saw there was no obvious fracture, but I waited for official report before telling the parent.
[g7ksia4] (score 57, diepte 0) Tbf at least she knows her limitations so the kid can go and get the care that they need. Would be nice to send the kid for an xray on the way into emergency though.
[g7luqgv] (score 42, diepte 2) Parental concern —> xrays
[g7ktthn] (score 42, diepte 0) Pros: kid will be seen by the proper peeps that will help him/her 

Cons: kid got charged for a visit/copay that my 12 year old nephew could have done
[g7lff1f] (score 34, diepte 1) Urgent care is probably the most appropriate setting though. The parent is trying to do the right thing by going to urgent care and now is going to get stuck with an ED bill on top of what ended up being a completely useless urgent care visit due to improper staffing.
[g7kqwvu] (score 31, diepte 1) She knew the kid needed and X-ray, but apparently just doing the x-ray, checking for obvious abnormalities and then waiting for the official read was way too much for her brain.
[g7npzzd] (score 30, diepte 1) NP: we weren’t even in Ottawa, idiot
[g7lqbhl] (score 29, diepte 2) Good bot.
[g7kus5v] (score 27, diepte 2) Not necessarily true. Newer studies show that it can be applied to children as well.
[g7limxy] (score 23, diepte 1) I don't think I've ever referred to the ottawa ankle rules. Point tenderness and pain with weight bearing gets xrays. Inability to weight bear gets xrays
[g7ktqc1] (score 21, diepte 1) They only technically apply to >18yo if I remember correctly
[g7lqdxq] (score 20, diepte 3) Are you sure about that? Because I am 99.99995% sure that txhrow1 is not a bot.

---

^(I am a neural network being trained to detect spammers | Summon me with !isbot <username> |) ^(/r/spambotdetector |) [^(Optout)](https://www.reddit.com/message/compose?to=whynotcollegeboard&subject=!optout&message=!optout) ^(|) [^(Original Github)](https://github.com/SM-Wistful/BotDetection-Algorithm)
[g7kpm95] (score 16, diepte 0) NP didn't know Ottowa Ankle Rules?  SMH...
[g7nnwgp] (score 15, diepte 3) therapeutic xray
[g7lmekr] (score 14, diepte 0) At least this NP realized where her knowledge gap was and appropriately escalated the situation. Worse case would be if others see this and then try to read the XR themselves to avoid getting called out...
[g7lqie5] (score 13, diepte 1) My last patient on an emerg block didn't meet the rules but had a fracture anyways. Frustrating but interesting to see when attendings break the screening rules and why.
[g7kyk58] (score 12, diepte 0) So I guess they weren’t in California.
[g7leyo8] (score 8, diepte 0) At least she didn’t try to ‘practice to the full potential of her license’ or whatever nonsense that is.
[g7lv3k2] (score 8, diepte 0) Wait, so to clarify, this NP sent a kid to the ED because she doesn't know how to read a radiology report?
[g7nv8uc] (score 7, diepte 2) On a pooled meta-analysis of 3130 kids aged 2-16 it remained 98.5% sensitive.

PERC is only 96% sensitive in low risk patients.
[g7ors9j] (score 7, diepte 4) Bro you just listed a simplified version of the Ottawa rules
[g7l6eci] (score 6, diepte 1) Thats most of the point of urgent care centers.
[g7ls75a] (score 5, diepte 4) !isbot /u/dampfeces
[g7ozdk5] (score 5, diepte 2) Medical board. Do not report to the NP board—let the state medical boards be flooded with NP complaints. Eventually it may have an impact.
[g7o7gnq] (score 4, diepte 3) Interesting, thanks for that.
[g7p0vfy] (score 4, diepte 5) My point is that the Ottawa rules are completely pointless and irrelevant to whether or not xrays were ordered correctly or not.
[g7o707x] (score 4, diepte 1) I used Ottawa as a med student... Now I just order the xray while they're in the waiting room.
[g7pexm2] (score 4, diepte 1) ER rules > Ottawa rules.
[g7ntxhq] (score 3, diepte 1) To who?
[g7myt8x] (score 3, diepte 2) I thought inability to bear weight in the ER was an indication per the ottawa rules?
[g7objd1] (score 3, diepte 3) Maybe, but thats just common sense. Im just saying that at no point during med school or residency did anyone pull up the ottawa rules to decide whether or not to order xrays
[g7mrjx8] (score 3, diepte 0) At least she knew she didn't know how to read x-rays?
[g7pxxxa] (score 3, diepte 1) I see your point, but at the same time if she really knew her limitations she wouldn’t have taken a job running an urgent care in the middle of NYC.
[g7mdkdq] (score 2, diepte 2) This is still what they’re teaching at my med school.
[g7mdva8] (score 2, diepte 0) NP read my ankle wrong and billed it as a fracture and an ortho referral. Ankle sprain. Imagine how much unnecessary cost that could be for the layperson by unnecessarily paying the ortho co-pay and not disputing the fracture. She also said repeatedly “I always over treat instead of under”. Otherwise nice person, would be friends with.
[g7mfyqp] (score 2, diepte 0) To be fair, my confidence level in reading a pediatric ankle film is absolutely nil.
[g7n9j7f] (score 2, diepte 0) Even if Ottawa rules doesn't apply, clincal judgement should be used to determine if xray is necessary.
[g7o359n] (score 2, diepte 0) How is she running an urgent care by herself if she can’t even handle something relatively simple such as an ankle trauma.
[g7o7bcc] (score 1, diepte 3) Nice, thanks!
[g83uuiq] (score 1, diepte 2) Yeah, I didn’t meet the ankle rules either, but my attending said he had a feeling and sent me for films anyway. Had a pretty nice fx.
[g7o1fj4] (score 1, diepte 1) Nobody was expecting her to interpret herself. All she had to do was wait for the official report from the radiologist. The entire process usually doesn’t take more than 45 minutes.
[g7m85ud] (score 1, diepte 0) Ottawa guidelines bro
[g7podac] (score 1, diepte 0) as a podiatrist i am wondering is there none of them (or ortho, or radiology) nearby who can read them?
[g7psxdi] (score 1, diepte 1) Yes. All our images are read by radiologists. All of them. And they’re very efficient too, I rarely have to call to follow up on a report.
[g7qwsih] (score 0, diepte 1) I’m not even going to argue with you. 

An entire essay to justify incompetence. 

Have a good night.
[g7rwzh3] (score 0, diepte 2) Ah well. Too bad. This could have been a learning/growing opportunity as medicine is very humbling. I’m sure you’ve never made a mistake - and will likely never make one in the future. Certainly you will never be misheard by a patient or family or do the wrong thing because you are new to a system. I’m positive you’re perfect! Good luck to you. Can’t teach someone what they already know...

=== THREAD 10rjrnx ===
SUBREDDIT: r/cna
DATUM: 2023-02-02  SCORE: 21  REACTIES: 48
TITEL: Sore feet.
POST (source_id=post):
i was wondering if anyone has any suggestions for sore feet? im a cna at a half rehab half ltc facility and i work 12 hours shifts 2 on 2 off with rotating 3 day weekends. im on my feet constantly racking up around 10k+ steps a day. after work and the first day after i work my feet are so sore i can hardly walk. say i work monday and tuesday, wednesday i spend most of the day in bed because it hurts to get up and walk around. does anyone have any suggestions? i’ve tried different kinds of socks, and i wear new balance shoes if that helps at all.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j6w2z8f] (score 24, diepte 0) I wear ASICS and they are a game changer for myself, my recommendation is to invest in quality shoes, you’ll thank yourself later - I’ve heard good things about HOKAS and other running shoes too, I average 13,000+ steps every shift, hope that helps! ASICS has a discount for healthcare workers in their website too
[j6wpwoy] (score 21, diepte 0) Hokas for the support, keep your compression socks too. Try eBay since they can be expensive but always care for your feet
[j6x4n36] (score 16, diepte 0) Im an MA at a podiatrist, but used to be a PCT at a hospital. We recommend Hokas, Brooks and our Drs all wear Asics. I personally wear Adidas. The only inserts we recommend are Powersteps. And definitely wear compression socks. My favorite are the KT brand cooling ones. Hope that helps :) !
[j6x2bvk] (score 9, diepte 0) Brooks! Expensive but worth it.
[j6wm32r] (score 7, diepte 0) Another vote for ASICS here! They’ve almost completely stopped my foot pain from standing.
[j6w30i5] (score 6, diepte 1 OP) thank you! i’ll look into them
[j6wmieg] (score 6, diepte 0) I wear timbaland pros. They are steel toed so I don’t break toes. Have. A anti fatigue mat as the insole. I’ve had my pair three years and they keep me mobile for 16 hour shifts I average 24 k steps at
[j6xdo9y] (score 6, diepte 0) Another vote for Hoka athletic shoes— they’re the best, and I tried several.  They’re worth every penny.
[j6xnc47] (score 6, diepte 0 OP) thank you all for the suggestions :) i bought a pair of ASICS and a pair of brooks that should be here later in the week and i’m going to pick up some sole inserts later this week !
[j6w1j44] (score 5, diepte 0 OP) id also like to add that i wear compression socks as well and they don’t seem to help
[j701br2] (score 4, diepte 1) What's the compression level? Might need tighter ones
[j6yyifa] (score 3, diepte 0) If you are single, find you somebody that has foot fetish. My husband rubs my ankles and feet every day. 

If that is not possible.. what helped me was getting warm water in a large bowl soaking both feet with Dr Epsom salt muscle relief for 30 minutes. 

At work prioritize You and take breaks and sit down don't let yourself walk for hours on end(I know it is hard but u gotta advocate for yourself)

As far as socks I would check your Dr first but perhaps invest In compression stockings, they go for 10-15 bucks on Amazon.

Shoes ...I haven't figured that out myself! I hear crocs are comfy though.
[j6w536a] (score 2, diepte 0) Shoe insoles help
[j6wfdf3] (score 2, diepte 0) Sketchers slip ons
[j6wqe7y] (score 2, diepte 0) Investing in a really good pair of shoes can make a huge difference! I wear sauconys, I buy one pair every year or so, it helps so much
[j711uev] (score 2, diepte 2) Are you just grumpy because you don’t wear compression socks and you’re in pain constantly?
[j6xikvb] (score 2, diepte 0) The best thing the to do is invest in 2-3 nice pairs of running shoes and rotate between them. Get soul inserts if you need them. Also, try out compression socks!
[j6yguga] (score 2, diepte 0) I swapped to Vessi shoes and they've changed my life honestly. 

But good shoes are very expensive, compression socks are insanely helpful too, I would recommend investing in some pairs. Your feet, legs and lower back will thank you
[j6yqtc1] (score 2, diepte 0) See if you have a fleet feet or other running shoe store in your area and get fitted for the right shoes for your feet shape and gait. I have hokas but my altras I got from a fleet feet work much better
[j6yzgbm] (score 2, diepte 1 OP) i am the average weight for someone my height/age
[j6z8cnm] (score 2, diepte 0) I like my new balance but im stingy lol. Heard good things about brooks, hokas, and asics. Compression socks and elevating your feet when you can will also help. I work 12s and after everyone is in bed i sit in the recliner with my feet up, because by that point in the night I need it lol.
[j74xtv1] (score 1, diepte 2) I picked up some Skechers for medical workers, and my feet did a lot better with those. They're still tired at the end of a shift since I usually get in about 12k-15k steps per shift, but they don't ache and burn and feel like someone's been beating them with a baseball bat. Bonus, I think they were only about $65 on Amazon, so they're a lot more affordable than Hokas or some of the other $200+ shoes we always see recommended.
[j6wrsgo] (score 1, diepte 0) I wear Hokas. They are amazing for my feet.
[j6xn375] (score 1, diepte 1 OP) will look into them ! thank you
[j6xqc1t] (score 1, diepte 2) You're welcome!
[j70mf19] (score 1, diepte 1) What style of asics  did you buy??
[j6xpjbn] (score 1, diepte 0) compression socks with clogs!
[j6xpkt5] (score 1, diepte 0) Not a CNA so I don’t spend as much time on my feet as you do, but my feet do ache because they’re flat, and compression sleeves are wonderful!
[j6ykyyo] (score 1, diepte 0) Have you tried plantar fasciitis ankle socks? Best thing ever
[j6yq9cw] (score 1, diepte 0) I wear Hoka Bondis and compression socks. Can’t tell you how much less pain I’m in at the end of the day with this combination
[j6yyoc8] (score 1, diepte 1) This.
[j6yubib] (score 1, diepte 0) New Balance fresh foam more v4
[j6z089w] (score 1, diepte 1 OP) i have a pair of crocs and used to wear them when i was in clinicals. maybe i’ll break them out again and give them a try. thanks !
[j6zcwjs] (score 1, diepte 0) Look into Birkenstocks. I have both the tennis shoes & the healthcare clogs (clogs are 100% sanitizable via chem or hot water or whatever your poison of choice) both with replaceable insoles. Both are SUPERB and I can be running 10k steps a day and not feel it, if coupled with compression socks.  Without the compression socks is a bit more painful but still manageable...

** I am 275, I had to figure something out because my weight was killing my knees and feet
[j6zp9hu] (score 1, diepte 0) I had to begin doing stretches everyday and over time my feet have hurt less and less. Also, compression socks and I wear Altras. I love them! Highly recommended for those with plantar fasciitis.
[j701vfu] (score 1, diepte 0) I swear on sketchers wide. I'm 260 pounds and they've been God send to me. Spent over 300 in different brands and they're the only ones that felt great on my feet
[j71529c] (score 1, diepte 0) Clove shoes and Dr scholls shoe inserts
[j72h6q3] (score 1, diepte 0) Compression socks and Clove shoes. Best combo I’ve found in 13 years. My legs and feet never hurt anymore, just my back from other injuries lol.
[j74yco6] (score 1, diepte 0) Here to recommend Brooks! Make sure you’re getting the right width too, I found out I needed to get extra extra wide and my shoes fit way better
[j7fqzgs] (score 1, diepte 0) Aw man I was gonna suggest new balance. They’ve worked for me.
[j7nvecr] (score 1, diepte 0) I used epsom salts - lavender especially - when I worked 12s at the hospital. Soak for 15 minutes after work. Maybe multiple times if needed. Definitely helps!
[j72h2s3] (score 0, diepte 3) I don’t get leg pain. I’m a healthy individual. Why would I need compression
[j6yznf4] (score 0, diepte 0) Crocs. I wasn’t a fan before bc of how they look but the material has more give than any sneaker. It’s not rubber and it’s not foam. It’s a proprietary closed cell resin material… alright now I just sound like a wikipedia article but seriously so comfortable. Best work shoe I’ve had and I’ve tried Nikes, Adidas, and even Brooks
[j6yzdo3] (score -5, diepte 0) Weight loss
[j6yycgg] (score -17, diepte 1) Why do so many healthcare workers recommend compression socks specifically nurses? It’s becoming a disease at this point and  it’s so misguided. If you’re a healthy individual, you shouldn’t need compression socks even if you’re standing several hours a day. And why weaken your body and make your legs reliant on compression when you didn’t even need it

