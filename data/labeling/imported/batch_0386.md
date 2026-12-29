# Label-batch batch_0386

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
Schrijf het resultaat naar `batch_0386.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: bx498v, 7k5fje, 156ex4s, 9ws8kv, 2r0eo5).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD bx498v ===
SUBREDDIT: r/securityguards
DATUM: 2019-06-05  SCORE: 30  REACTIES: 32
TITEL: My feet are destroyed and I need advice
POST (source_id=post):
So at my job I regularly walk 20km a shift, for 12 hours and my feet are covered in so many blisters and places where my skin is worn raw and all that fun stuff.

I'm pretty sure it's my boots, but like I'm not in a place financially to dish out on new boots yet, these are only a month old, so if you have any budget solution that helped you out, I'd love to hear them!

Thanks

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eq39s6c] (score 29, diepte 0) Sock:

Windriver tacticool (tactical) socks (blue/grey tip). They might be discontinued tho. Best damned sock in the world, makes a bigger difference than my shoes. Plus they are soft inside. Feels like wearing a Cadillac.

Shoe:

Wolverine boots (the ones with the whatchamacallit grey shock absorbing squares on the sole). They are construction boots. They look decent, they are heavy, they are the best for standing on concrete all day, they are pricy but still cheaper than tacticool crap, they give you something to talk about with construction workers. Spray them with snow repellent after shining them and you are set. 

Exercise:

Hiking helps your feet get tough. Take a heavy pack (which you need anyway, unless you think that even a short hike without some basic gear can't turn deadly).

Random stuff:

Dollar-store, minty, feet powder. That stuff is heaven-sent (feels like 5 gum on your feet and dries them out like a mummy).
[eq3c7az] (score 9, diepte 1 OP) Awesome  thorough response! Are those boots steel toed? I'm very forbidden from having steel toes
[eq4vnoi] (score 9, diepte 0) Easy. Switch to miles instead of kilometers, you'll only have to walk 12 of those as opposed to 20 of the other.

But seriously, you may need to get new boots even if your current ones aren't that old. Look into 5.11. They make really good boots with memory foam inserts. I can walk in these baby's all day. And they're waterproof.
[eq3lojg] (score 7, diepte 0) Go to the local drug store and buy moleskin. It's like a patch ment to put on blisters, corns, caluses to pad them from the friction your boots are creating. I use it when I do long shifts on my feet and it's a game changer. It's like $5 to $10 a pack
[eq3v0l8] (score 7, diepte 1) You can get a decent sized roll of Moleskin on Amazon for about $6 that you can just cut to whatever size you need. Def recommend.
[eq441g7] (score 5, diepte 2) If you can afford them, Danner
[eq3ettp] (score 5, diepte 0) Powerstep insoles with Darn Tough socks and your feet will thank you.
[eq5haal] (score 4, diepte 0) Here are some tricks I learned during my time in the Infantry that might help with that.

&#x200B;

1. Get some of those dr. scholls inserts the kind where you step on to the machine at wal mart or some other store and it gives you the kind of insole you need.  Your feet will thank you.
2. A good pair of socks can make all of the difference.  Bring an extra pair to work with you and at the halfway point in your shift change them out.  use foot powder before you put the first pair on in the sock and/or in the boots.  Use more foot powder when you change the socks.  Try to keep them as dry as possible.
3. Look up a material called mole skin.  Its a nifty little adhesive you can put on parts of your foot that will create a small barrier between your skin and the boot itself.  It is normally used to put around blisters so that the boot isnt touching the blister but I used to apply some to my heel and other trouble spots that I found were catching blisters before a long march and it helped a lot.
[eq6ed35] (score 3, diepte 3) Second this. Like sticking your feetsies up the butthole of a cloud, and the cloud softly caressing them all day.
[eq7f9rt] (score 3, diepte 4) Mine lasted for six years of constant wear. I only need to resolve them.
[eq3rkla] (score 3, diepte 0) Get something like Body Glide or another anti chafing cream. I find they help with foot blisters.
[eq3rxcf] (score 3, diepte 0) Timberland Pro insoles are probably the beat thing I've done for my feet, ever. Timberland Pro also makes some fantastic work boots and just started making Tac boots as well. I order the insoles on Amazon. They run about $25. As far as socks go, Kirkland Tall Athletic socks from Costco. Great cushion fit snug but don't strangle your feet.
[eq4fbla] (score 3, diepte 1) The insoles are amazing.  Their boots are absolute garbage stop spreading lies.

The tac boots have also been around for years.
[eq5h9r3] (score 3, diepte 0) Everyone’s recommending boots but the best footwear for Security work is a pair of Nike Air Monarchs. Comfiest shoe in the world. Tough and professional looking, you can get them in all black. N-Strike makes a decent knockoff too but I find they wear out a bit faster.
[eq37m8h] (score 2, diepte 0) well obviously boots are a no brainer with good insoles.

&#x200B;

But I think compression socks are a good alternative for the moment
[eq3egg2] (score 2, diepte 2) Unfortunately yes. I hope they have regular ones with their propietary sole shock absorber thing. They are kind of pricey (150) but it pays off to be comfortable and alert rather than focused on feet pain. Also, they last forever so there's that, and you can always used them for turnaround work at chemical plants and refineries.
[eq417aa] (score 2, diepte 2) Magnum boots my dude. I'm in Security, lots of standing and walking. 12 hours shifts and 20,000 steps a day. Magnums are the boots you want. About £80 a pair, but they're used by UK police so have been thoroughly tested. 100% recommend.

I specifically have the Magnum Viper Pro 8.0. That's about £67 right now, there are cheaper ones at about £45ish, but I can't recommend them as never tried.
[eq5i3w0] (score 2, diepte 3) I was not only up and walking around, but I was doing higher intensity activities than going upstairs (working construction in an oil refinery, all concrete and metal floors): plenty of heavy tools, torque on your knees,  hammering, etc. The weight you can get used to. I never had one single blister, -on account of having boots that fit, and the boots have withstood corrosives, abrasives, sparks, and a bunch of other stuff. Other refinery workers had a crappy time because they bought crappy and/or inadequate boots, and thought that blisters or shin splits were part of the job (they are not). Danners are made for soft ground, great boot for forestry work, but horrible for hard floors. Being used by military means jacks---, you need to get what works for you and your situation, not what worked for the Delta force in the 80's lol. Wolverine boots accomodated my feet allright and a lot of oil-refinery "been everywhere but hell" types swear by them. I tried them, and I now swear by them too.

As for the waterproof, have you tried sprayable snow repellent?
[eq4tw2l] (score 2, diepte 2) I've heard Reebok tactical boots are actually very good. My buddy loves them and he's a security guard.
[eq4z9mr] (score 2, diepte 1) Also watch the feet for fungus if you sweat a lot. Take precautions if you can and dry the feet as much as you can...and perhaps a run to the pharmacy for anti-fungal cream.

&#x200B;

Also...diabetic socks.
[eq5ibeb] (score 2, diepte 2) Exactly, fungal infections can get expensive. Then you gotta take prescribed pills ($$$) and either throw away or find a way to kill the fungy in all your shoes and socks, and wash your carpet.
[eq474r1] (score 2, diepte 0) I was in security, now corrections. I have used these socks Every work day for the past 2 years. Five stars. I use Danner, Timberland and low cost Under Armor boots. With good socks and good inserts I can make even the low cost boots comfy. 

thorlos

Unisex MCB Combat Thick Padded Sock
[eq4dxfu] (score 2, diepte 0) Get some really good insole. I use FORM premium insoles and I'll never go back to not using them.
[eq4ieoe] (score 2, diepte 0) Others have made good suggestions.

One I'll add is - Go to a podiatrist and get fitted for orthotic inserts. it will be a life changer. if you can't afford that, the next best solution is get a set of off-the-shelf inserts from your local department or shoe store. Almost as good.

The inner soles in your boots are a one-size-doesn't-quite-fit-all general insole. If you're on your feet all day you WILL need something with a bit more support. How much support you need will come from your doctor but some is better than none.

Personally I have flat-feet and the daily patrol was getting incredibly painful. Every step felt like I was walking with a nail in my heel. The resulting limp was screwing with my back. Got checked - got a modified off-the-shelf set and about 2 months later the pain just vanished for good.
[eq4xbrd] (score 2, diepte 1 OP) That made me laugh, thanks
[eq52nn6] (score 2, diepte 0) I was in your situation, albeit I was walking about 8 to 12 km a day max...so you have it worse. Time and sufficient breaks are the only things that will give any real help. You need to blister up and have sore feet in order to build the muscle and grow the calusc( if thats how it's spelt ). You also need your rest, if you overwork youll never heal properly and it will be a much longer journey.

Socks and 2 pairs of the same boots were the next biggest thing to help. I was from a country where you can't really get most of the world's leading boots in store, I needed them quickly so went to an army supply store and got some kangaroo skin boots that were crazy comfortable and had great ankle support. (Army boots are generally tailored to security-like needs such as prolonged walking) 

Thick af breathable socks are amazing so get a ton of them. Don't forget 2 pairs of the same boot and alternate them every day or 2, this not only keeps the stink down but reduces moisture and helps the boots last 3x as long. You'll save money in the long run and feel better at the same time.

My last suggestion is find a new role elsewhere, my experience has shown me these roles can really fuck up your body in the long run...I've never seen a foot guard at the age of 60 that isn't slump backed and has fucked up knees.

I'm sure if you remember the correct posture and have proper breaks to heal you will be okay, but be careful
[eq5ab87] (score 2, diepte 0) I have boots with a zipper, when i get tired I unzip them half way.
[eq5ylbi] (score 2, diepte 0) I don't walk quite so much, maybe 16km, but no problems whatsoever.

Part of it might be the size; people's feet tend to expand when in use, so the common advice given to hikers and other long walkers is to buy a half size up from your "at rest" shoe size. If you can find a shoe stretcher, it might help; bad for the boots, but maybe kinder on your feet after a little work.

To be honest, the most comfortable boots tend to look like clown shoes; you want a toe box that doesn't taper. The style the U.S. army used to use was called a "Munson last" boot, but really anything that keeps that clown-shoe look will be easy on your feet.
[eq9fy0f] (score 2, diepte 0) Look at REI for hiking shocks, or an outdoor hunting type store. Good hiking shocks are a great investment. Your feet will get tougher, it just hurts like hell.
[eq4bwt6] (score 1, diepte 2) Steel toes *always* kill my feet, can't wear them at all as my foot is too wide. I've gone through a lot of steel-toe boots (always uncomfortable) and sneakers (always disintegrate within 3 months) until I found what I'm currently wearing. Windriver Sirmilik Nestfit Hiking Boots, they are light, they breathe, and they are comfortable. The only downside for me is they aren't waterproof. 


A lot of people will suggest heavy construction boots, but if you're on your feet and walking for 12 hour shifts you're just going to be putting unnecessary strain on your legs and knees.


For your first few months, blisters are going to be almost unavoidable until your feet harden up a bit. But good footwear will be a huge improvement.
[erp6z91] (score 1, diepte 0) I went to Wal-Mart and got some Dr. Scholls insoles (the kind where you stand on the machine, and it tells you which ones you need), and they have been a lifesaver.

&#x200B;

Also, if you currently have blisters, moleskin helps prevent them from rubbing against your boot.
[eq3l1kr] (score -1, diepte 0) Look for a good feet store. Heard commercials about the feet store its basically experts on feet that will get you the best help about your feet.

=== THREAD 7k5fje ===
SUBREDDIT: r/army
DATUM: 2017-12-16  SCORE: 11  REACTIES: 32
TITEL: Cold weather and keeping feet and hands warm
POST (source_id=post):
Hey y'all, quick question. Are there any strategies or things I'm missing to keep your hands and feet warm? I have merino wool socks, also some winter fox river socks, an actual shit ton of handwarmers that I go through faster than Reese's cups, and those issued big winter gloves and glove liners. From searching around here that's pretty much what has been the answer. It's still not really working for me though, so, do y'all have any strategies in(or out of) the field  that you use to keep your hands and feet warm?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[drbpypw] (score 22, diepte 0) Have you tried the Zippo refillable hand warmer? Might be a cheaper investment than buying new disposable ones every time.

Loose layers. Remember C.O.L.D.  Keep it CLEAN. Avoid OVERHEATING. Wear it LOOSE and in LAYERS. Keep it DRY.

Keep hydrated with warm fluids but avoid caffeine and alcohol. Keep full with warm and high caloric foods like pasta, potatoes, or a hearty soup.

Take breaks in extreme cold. There’s charts online you can follow for a good guideline. I’m sure the Army has one somewhere. A good rule of thumb is 15 minutes inside a warm place for every hour outside working in the cold. If this is impractical for you for whatever reason you need to know how to recognize a cold weather injury and how to help the person affected.
[drbrd7l] (score 18, diepte 0) I put my hands in my pockets.
[drbrtlp] (score 15, diepte 1) Air source heat/start switch- ENG

Heater Switch- ON
[drbqkxz] (score 8, diepte 2) freebleeding is where it's at
[drbpxjj] (score 7, diepte 0) try either taking the tampon out or putting one in
[drbs5xd] (score 6, diepte 2) Preach
[drbq0s0] (score 5, diepte 1 OP) I prefer pads over tampons, can't quite figure out how it works
[drbqecr] (score 5, diepte 2) That acronym was literally posted on every single bay when I was in BCT. It’s all around.

I’m not familiar with the chart the Army has, but OSHA has one and so does the National Weather Service.

NWS: http://www.nws.noaa.gov/om/cold/cold-images/windchill-high_res-w-bw.png

OSHA cold weather guide: https://www.osha.gov/SLTC/emergencypreparedness/guides/cold.html

Army stuff/related stuff: https://phc.amedd.army.mil/topics/discond/cip/Pages/ColdCasualtiesInjuries.aspx

http://www.physicallytrained.com/tc-3-22-20-appendix-d-environmental-considerations/

Edit: there is a chart for soldiers on the last link about 3/4 down the page. Someone here has to know some reg on cold weather. All I know is I, as a medic, try to get the guys inside for a couple of minutes if we’re working outside for long periods of time. Everyone works better with all their fingers and toes.
[drc01xt] (score 5, diepte 1) Also remember to move, even when stationary. Just some walking or crouches keeps blood flowing.

The rule of thumb 15minutes-1hour is kinda dumb because when I was in the army there was nowhere to bel 15minutes in the warm. Just keep some light moving on. And for the love of god _DO NOT OVERDRESS_. Even if it is -35°C outside. If you are going to do some heavy maneuvers (attack in the snow) you WILL get heat exhaustion if you've overdressed.

Edit: As our trainer told us: Sweat kills. You sweat in the winter = closer to dehydration and heat exhaustion.
[drc4vsn] (score 5, diepte 1 OP) r u special forces
[drc0gs7] (score 5, diepte 0) I actually just don’t go outside when it is cold. It has worked so far.
[drc4v9f] (score 4, diepte 2 OP) now that’s giving good advice
[drbq572] (score 3, diepte 1 OP) No I haven't heard of refillable hand warmers before, thanks for recommending it I'll definitely look at getting one.    
Never heard that acronym before, thanks for that.    
    
What is this chart you talk about?
[drcd3qb] (score 3, diepte 3) Definitely experience. For example my layers for when there is -10°C or less is:

Socks(merino) and underwear(boxer briefs)

Merino wool longjohns and a technical shirt.

M05 army uniform

M05 snow suit

Edit: We do have cold weather pants and jacket (really thick and warm) but I only used them when I was gonna be stationary a lot(eating or guarding a road).
[drbqgtv] (score 3, diepte 1 OP) Ok well where's the difference between buckling up and becoming a cold cat and causing permanent preventable damage to your body?
[drcrahb] (score 3, diepte 0) Moving is your best bet. Remember this though if your core (chest and abdomen) start to freeze you will be extremely cold in your extremities as this is a way your body conserves energy towards maintaining your life. Remove warm clothes when marching/moving over a long distance and put on warm clothes again when you can be stationary for a while. Also, it's much better to be moving in clothes that have become wet then changing clothes every time you get wet. You will end up stationary in wet clothes, and that shit kills. If you have 3 pairs of socks and 2 of them are wet, you only put on dry socks when you know you won't be sweating much. Same for every other warm garment.

 Hand warmers are stupid and  doesn't make you actually think about how you maintain yourself in winter weather. In 6 years of army service in sub -30c weather half the year I have never needed a handwarmer.
Also layers are very good. It's the air caught in-between your garments that make sure you stay warm so preferably winter gear should be a size larger than normal.  When you get to sleep, preferably in a sleeping bag you wrap your wet socks and gloves around your body on your skin. They won't be completely dry most of the time but it helps. 
Also, make sure your boots doesn't have rubber soles on the inside, change them out with filter/wool soles. Rubber transports cold directly to your feet, that's why you use different soles inside your shoes as well. I use these ones https://goo.gl/images/4ebAzi
I am a Norwegian, we have great winter training.
[drc3sb5] (score 2, diepte 2 OP) do you find the balance of layers through experience or are the clothing charts by the Army pretty accurate?
[dre2x1h] (score 2, diepte 2) Ur special 2 me
[drc3rtu] (score 2, diepte 0) I swapped out the glove liners they give us for some silk liners. They actually help a lot.
[drbpmyp] (score 1, diepte 0) I'm a bot, *bleep*, *bloop*. Someone has linked to this thread from another place on reddit:

- [/r/military] [Cold weather and keeping feet and hands warm](https://www.reddit.com/r/Military/comments/7k5fmf/cold_weather_and_keeping_feet_and_hands_warm/)

&nbsp;*^(If you follow any of the above links, please respect the rules of reddit and don't vote in the other threads.) ^\([Info](/r/TotesMessenger) ^/ ^[Contact](/message/compose?to=/r/TotesMessenger))*
[drbqmlt] (score 1, diepte 3 OP) Thanks for searching up the links I appreciate it! I haven't been to BCT, went to camp instead. It wasn't on anything at Knox from what I saw.    
    
Edit: I see the chart you're talking about. There is also a high speed wind chill chart too. Really, thanks again for the advice and pointing me to the right documents.
[drcj8m0] (score 1, diepte 1) There are also hand warmers than can be reused.
[drbvkhj] (score 1, diepte 0) If you're somewhere that's super cold and what you have isn't working, maybe consider some of the extreme weather gloves made by the better outdoor companies like Outdoor Research or something similar. Sign up for their pro deals access with your mil email and you'll get 40-60% off (we're talking about $100 plus gloves).
[drc3nv1] (score 1, diepte 1 OP) Thanks! I didn’t know about these companies or the discounts, I’ll definitely check it out.
[drc3mkh] (score 1, diepte 1 OP) I think you’re onto something!
[drc3ty9] (score 1, diepte 1 OP) What silk liners did you get? Is there a difference between makes/models?
[drc4faq] (score 1, diepte 2) I've only tried one type so I can't say if there was a difference between them. I got some terramar thermasilk ones. They seen to work very well with some winter gloves.
[drc9ac7] (score 1, diepte 0) Keep your core warm, and your hands and feet will stay warm with normal gloves and socks. Because physiology
[drcc8oe] (score 1, diepte 0) Football hand warmer
[drccsd4] (score 1, diepte 0) Issued cold weather boots plus the booties.  You gotta have the booties.
[drdc70o] (score 1, diepte 0) I'm from Fort Drum. Grew up in central Cali and never experienced weather colder then like 35 degrees. I do fine at Drum. Wear your silks/waffles, hands in pockets, always keep your beanie in close proximity (people will jack that shit) and just get used to the cold. Some days it sucks but for me, it was really just learning to adjust to the weather. 


And depending on the unit and what they authorize, buy one of these:
https://m.ebay.com/itm/ARMY-ISSUED-COYOTE-BROWN-MULTICAM-ELITE-ISSUE-FIRE-RESISTANT-LIGHTWEIGHT-HOOD/222749596991?epid=881269449&hash=item33dce91d3f:g:TpMAAOSwywRaLFUi

You'll thank me later.
[drdwvvw] (score 1, diepte 0) I don't like cutting wood with gloves on I end up taking them off and on a whole lot. If it's really cold I put them in my crotch to keep them toasty because nothing is worse than putting cold hands in cold gloves. If your fingers hurt and it's cold enough for injury warm your hands up against your body. I also always bring an extra pair of gloves and leave them inside a vehicle in case my gloves get wet.

=== THREAD 156ex4s ===
SUBREDDIT: r/solotravel
DATUM: 2023-07-22  SCORE: 6  REACTIES: 32
TITEL: Recommended type of shoes for long city walks?
POST (source_id=post):
Hello
I made the mistake once to use my adidas running sneakers in Berlin for 5 days, after 1 hour of walking it gave me heels and back pain.
Since then I used a pair of hiking shoes from The North Face aka vectic exploris, they were much better as they have ortholite and arch support, but they gave me some blisters on day 3 because a tad too narrow on the toebox.
Now I am considering again a new pair of shoes for my next 6 days city travel where I will walk somewhere between 4 to 6 hours per day.
Should I bring again hiking shoes but this time wider?
Or trail running shoes?
Or go toward something completely different like Asics or NB?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jt0alxb] (score 8, diepte 0) Have you tried Hoka or Altra shoes?  Specifically Altra as they have a wider toe box.  Both make walking and hiking versions.
[jt0drgx] (score 8, diepte 0) You should consider going to a running shoe store. Most of them do a lot of business with walkers. Their staff can evaluate your individual biomechanics and recommend the right shoea
[jt0b2an] (score 7, diepte 0) Are you walking on your daily basis? Were your adidas sneakers brand new when you were in pain after an hour?

I mean I hope someone will give you some advice and I don't want to be rude, I'm just curious since it's unusual. Walking for a few hours is just normal for me so I don't really care what shoes I have. One hour of walking can be tricky in sandals or flip-flops, you should be fine wearing any sneakers
[jt0boqo] (score 3, diepte 0) I walk on average anywhere between 7-9 miles a day for work. Crocs are amazing
[jt51ke9] (score 3, diepte 0) For many years I had tried hiking shoes, runners, trainers, and so forth that you'd think would be good. They always would lead to some sort of issue, or just general fatigue, after about 10km.

Last year I tried out some Skechers slip-ons, which you'd expect to be worse, but they're like walking on clouds. I was averaging around 25-30km per day in European cities and even light hiking like it was nothing. Plus they're super light and compact, so great to pack away.
[jt0hg7y] (score 2, diepte 1 OP) I found the hard way that I need arch support in my long walking shoes, these adidas were running shoes but pretty basic and flat.
[jt0i82b] (score 2, diepte 2) I was thinking something more simple like the Outrise
[jt0eohp] (score 2, diepte 0) I would try a sturdy sneaker not a running shoe . I spent a month in Korea and two weeks in wearing Adidas running shoes. my legs and feet were wrecked. I went and bought a leather bottomed sneaker and was able to walk around in no problem.
[jt0snwl] (score 2, diepte 0) Gonna 2nd the HOKA rec, As an elementary school teacher, they are the only thing I can stand on concrete floors all day with and not be in pain afterwards. Also great for hiking.
[jt0t5l6] (score 2, diepte 0) I'm almost half way through a 2 month trip. Started in Iceland, currently in Prague and ending in Thailand. Been walking about 10 miles per day. One bagging also.

I'm using a pair of Chacos and a pair of Innov8 trail running shoes. No problem with either so far. The Innov8s are super light, water proof and pack pretty flat. (Though I tend to pack the Chacos.)
[jt2l51k] (score 2, diepte 0) I recently got a pair of Salawas for an upcoming hiking and walking trip. Comfortable so far. Also remember good socks. Merino wool hiking socks keep feet dry and add an extra bit of cushioning in the right places. Many are marketed as blister-free like Darn Tough and Danish Endurance. Have fun on your trip!
[jt35xbj] (score 2, diepte 1) I am a Teva lover too - I even have the platform kind which are super cute. But I personally find them a bit uncomfortable to walk around in… IMO Birkenstocks are more comfortable for walking in an urban environment:)
[jt0ezsr] (score 1, diepte 1 OP) I found the hard way that I need arch support in my long walking shoes, these adidas were running shoes but pretty basic and flat.
[jt4y39g] (score 1, diepte 2) You might benefit from orthotics. It virtually eliminated sore feet for me when I was walking a lot on holiday.
[jt0ddfb] (score 1, diepte 0) For sure light hiking shoes are good for long city walks.
And to me some running shoes too...

I like Scarpa and Salomon
[jt0hk59] (score 1, diepte 1 OP) What do you think about the Salomon Speedcross 6?
[jt0n01c] (score 1, diepte 3 OP) It loojs like the only Salomon shop in my country doesn't have them.
This is their website, you can find under the Salomon brand a section for running, trail running, hiking
This link is direct to the running ones https://sportsexperts-lb.com/item-t/s-m-running/
[jt430yg] (score 1, diepte 4) They dont look so running extreme but I would always choose a mixed hiking
[jt0vyik] (score 1, diepte 0) Sounds like it wouldn’t work but I have this pair of low top converse with this special sole in them. Came like that. I can walk around for hours in them 

It’s their jack purcell line

Adidas shoes are comfy like Gazelles and their cushioned foam ones. (I have Yeezys but any of their chunky sneakers will work ) 

Reeboks are great 

I also use Nike running shoes. Specifically the Nike React Shield shoes. Decent looking shoes but also water proof.
[jt2ezve] (score 1, diepte 0) I use merrell low top waterproof hiking shoes for everything, with fitted orthotics.
[jt306fy] (score 1, diepte 0) TEVAS!!!!!!!!!!!!! Comfiest sandal I’ve ever owned, doubles as water shoes if you want to wear them in water (maybe grab 2 pairs even), and super cute!
[jt348l4] (score 1, diepte 0) I bought sketches for both Greece and Ireland (along with other shoes). They were light and perfect.
[jt35sp3] (score 1, diepte 0) I always had blisters after walking in cities, now I wear Skechers with memory foam and I finally got rid of that problem.
[jt44ns1] (score 1, diepte 0) ON / Hoka / Salomon / Asics
[jt44veh] (score 1, diepte 1 OP) Asics are way overpriced here, the Kayano 28 are at 300$
What are the models under Salomon that ypu would consider?
[jt4urgh] (score 1, diepte 2) Really that’s expensive, there £120 here in the uk. Have a look at ON cloudvista / cloud 5 / cloud x3. Not sure how they’re priced in the US but there my favourite shoes now for walking / running. As for Salomon I’d recommend either ACS + or XT-6
[jt4vwp7] (score 1, diepte 3 OP) I was surprised to see that they have ON in my favorite shop, they only have the CloudGo though size 46, I usually wear 45 but the salesman told me that with ON I have to add a full size.
Are the CloudGo good enough?
[jt5g5y6] (score 1, diepte 0 OP) UPDATE!!
 I have found a pair of ON CloudGo on my usual store, is it a good choice?
What about Skechers?
[jt82ptq] (score 1, diepte 0) Adidas Sambas have been my go-to
[l47awkk] (score 1, diepte 0) Hey there! It sounds like you're gearing up for some serious urban exploring. Kudos to that! Blisters and back pain are no fun, though. Foot comfort can definitely make or break a trip, can't it? From your experience, I think wider shoes may indeed be part of the solution as it eases the pressure on the balls and toes resulting in fewer blisters. And if arch support is crucial for you then consider taking a look at [LE MOUTON's Comfortable Walking Shoes](https://link.getsosocial.co.uk/walking-shoes). They've been my go-to pair for all my city travels - solid support, ample toe room and really built for long day wear even on concrete streets.
[lcw8y1e] (score 1, diepte 0) Have you ever thought about using barefoot shoes for walking? I got the Hykes Pinnacle. It makes a big difference once you get used to them.
[lfgxodt] (score 1, diepte 1) Don't listen to this person, they post exclusively about Monsia or Hykes and nothing else because they are working on behalf of Monsia/Hykes. Moreover, they are a rip-off of other products (such as Monsia being a complete knock-off of Jolie), word-for-word, picture-for picture. Look at their comment history to see how all comments are about "being a customer" for Hykes or Monsia.

Do not trust anything this account says, or anything on their website.

Proof: [https://imgur.com/a/tNKaNMe](https://imgur.com/a/tNKaNMe)

All the below users are part of the same scam, and you can check all their comments will either be about Monsia or Hykes products - they're all paid-for bot accounts pushing crap-quality Chinese knock-offs:

[u/Ok\_Lengthiness179](https://www.reddit.com/user/Ok_Lengthiness179/)

[u/krisco1234](https://www.reddit.com/user/krisco1234/)

[u/AlbatrossHot1435](https://www.reddit.com/user/AlbatrossHot1435/)

[u/Ok\_Tea\_437](https://www.reddit.com/user/Ok_Tea_437/)

u/[Remarkable\_Total\_504](https://www.reddit.com/user/Remarkable_Total_504/)

[u/Chemical-Evidence518](https://www.reddit.com/user/Chemical-Evidence518/)
[lddg58d] (score 1, diepte 0) Hykes Escapes

=== THREAD 9ws8kv ===
SUBREDDIT: r/Disneyland
DATUM: 2018-11-13  SCORE: 4  REACTIES: 32
TITEL: Socks and shoes for Disneyland
POST (source_id=post):
So I will be heading off to Disneyland for 5 days in a few weeks and have been dreading the sore feet at the end of each day. I feel like this is definitely a no brainer but can a good pair of socks really make much of a difference on how sore your feet are after 15+ miles of walking and standing? What do you recommend?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e9mw51o] (score 10, diepte 0) Socks have never been my worry... But I always prefer to wear athletic socks

I really have become a fan of the Adidas ankle socks that are sold at Costco. 

Some people swear by special moisture wicking socks or wool socks. 

But in SoCal we don't really have a problem with moisture and humidity- so unless you sweat profusely, I'd take that with a grain of salt. 

As for shoes... You'll hear every possible suggestion here... From flip flops or crocs, to allbirds, and ultraboosts.  Some like flat shoes like Vans, while others need heel, ankle and arch support.   My wife can wear Docs all day, but I'd be crippled if I wore them for more than a mile.   Some people are fine in $20 shoes from payless or walmart. Other people need shoes that start at $100 or more. There's no right answer for everyone. 

Simply put... Wear something you are comfortable walking and standing in for an extended period of time. 

And then bring something else that you're also comfortable walking and standing in, because for most people it seems to help if you change between two pairs, plus if one gets soaked on splash mountain or grizzly river, you'll want backups.
[e9mvfzx] (score 4, diepte 0) Well your feet are gonna hurt no matter what tbh but I really liked my Stridelines since they're thick and offer a bit of support!

In fact, pretty much any socks on the thicker side are better imo
[e9mvi0j] (score 2, diepte 0) Wrightsocks double layer socks made all the difference for me in training for a multi-day walk event. The right shoes are the most important thing for me to avoid sore feet (and a sore back and hips) but those socks were a game changer. No blisters, and feet that were far less swampy.
[e9mx6uz] (score 2, diepte 2) If you have a Fleet Feet or Roadrunner near you, it's worth it to go in and get fit for shoes (I prefer Roadrunner; their fitting seems to be a little more comprehensive, though they'll also try to talk you into their custom inserts, which are--to me--not as good as Superfeet.)  Fleet Feet put me in Brooks Ghost shoes, which were ok; Roadrunner put me in New Balance 1080, which are perfect for my feet, knees, and back.
[e9mxmt1] (score 2, diepte 3 OP) Does it matter if I only really walk or workout. I almost never run. Also, is there a fee for the foot sizing?
[e9mw6bg] (score 2, diepte 0) I would go for thinner, moisture wicking (wool or Coolmax) socks.  I like Darn Tough's Vertex line, myself.  They won't help with soreness, but they will keep your feet cool and dry.

For shoes, I find support and rigidity is more important than cushioning.  You'll be walking and standing, not running.
[e9mwe35] (score 2, diepte 1) See, I'm exactly the opposite. I need the cushioning sole and thicker socks, and don't have a problem with sweat or moisture.
[e9mwocn] (score 2, diepte 2 OP) I think I'm in the same boat. I don't really have an issue with blisters or sweaty feet. I'm thinking about getting a few pairs of thicker (maybe wool?) socks.
[e9mxkfe] (score 2, diepte 0) Last time I wore adidas ultra boost and my feet were never sore, even after 15k steps / day. I just felt tired all over but not specifically my feet.
[e9mxzlb] (score 2, diepte 0) Wrightsocks changed my life. They keep my feet dry--even after those long days at Disney! For shoes, my go to's are my Nike Roshe 2's. But good god, socks are such a game changer!
[e9my7e8] (score 2, diepte 0) I’m a big Nike guy so take this with a grain of salt, but I usually wear Nike Elite socks and then either Nike Epic Flyknits or Adidas Ultra Boosts. The extra cushion from the socks help a lot and I notice a difference compared to if I wear other socks/shoes
[e9mzvaz] (score 2, diepte 0) Sketchers memory foam!! Tie up or slip on they are the most comfortable i have ever found
[e9n80jl] (score 2, diepte 0) Do not use cotton socks.  Cotton will absorb your sweat, the fibers will swell, and your feet will be soggy and blister prone.  Light weight socks made of merino wool have fibers that don't swell when they get wet allowing moisture to be moved away from your foot.  And no they don't feel itchy and hot like cheap wool sweaters
[e9nece6] (score 2, diepte 0) Perhaps unsolicited advice, but I always bring a pair of sandals for the water rides.  I'll switch into them before my first go around on Splash/GRR and then will stay in sandals the rest of the day.  My biggest concern is getting blisters, but I find the distance between rides during the day isn't enough for my feet to get agitated and develop a blister (as opposed to the mile and a half walk i usually make from my hotel to the park entrance).  I also find that this allows me to easily slip my feet in and out for little breathers while waiting in line, which (for me) helps from getting sore feet.  Of course 5 days in sandals would likely be brutal but I would at least recommend sandals for the wet rides and then taking other suggestions on the socks/shoes for everything else.  The worst thing is having to walk around in soaked socks.
[e9ng87j] (score 2, diepte 0) I got Superfeet inserts for my casual shoes and they’ve made a huge difference when I’m walking around all day!
[e9pyz6q] (score 2, diepte 0) Costco althetic white crew socks and their kirkland brand white athletic sneakers
[e9mvyaw] (score 1, diepte 1 OP) Good call!
[e9mvzyq] (score 1, diepte 1 OP) Ya I'm also looking into new shoes. Been having knee and lower back pain after a bit of walking.
[e9nkjw4] (score 1, diepte 4) The shoe fitting is free...but I think it's worth it. I don't run, I distance walk. I also have arthritis in my spine, hips, and knees, and the right shoes do a lot to minimize the pain from that.  


If this is the only time you'll be walking these kinds of distances it might not be worth the expense of new shoes, in which case I'd just get a few pair of new socks and take breaks a lot. What matters is you're comfy enough to really enjoy the parks.  


But you did remind me, I'm going in January and it's an excuse to get new shoes and break them in beforehand.
[e9o36k7] (score 1, diepte 5 OP) Disney is definitely the most walking I do, so depending on the cost of the shoes it may or may not be worth the cost for just a few days worth of heavy walking
[e9mwmen] (score 1, diepte 1) I like that these don't have seams on the inner liner. But they are thicker than some socks, so if you're shoes are already a little tight they might not be the best choice.
[e9mwv3y] (score 1, diepte 2) Some of the Wrightsocks are thicker but [the ones I get](https://www.amazon.com/gp/product/B00MMIBN72) are pretty thin.
[e9p316g] (score 1, diepte 1) Same. I wear Nike elite socks with a pair of Vapormax(super comfortable)
[e9n03bj] (score 1, diepte 0) Shoes, I got nothing as I just wore some Danskin memory foam insole sneakers I had bought a few months ago. I just got home from my trip the other day and the first day I wore my shitty normal socks and ended up with one blister. The second day I went to Target to get a few things and ended up grabbing a set of socks made for diabetics from the foot care/medical section of the store. Those socks and lotion on my feet changed my life for the rest of my trip. I didn't get any more blisters, soaked my feet every night in Epsom salts, etc. I noticed some pressure points that I kept watch on, but the combo of the diabetic socks and the lotion was a savior for the first time ever since going to the parks. Now my feet still ache a tiny bit even though I'm home and not walking as much, but the lack of blisters and other issues has been wonderful.
[e9nbwh1] (score 1, diepte 0) My kids wear socks and Crocs. I might follow their lead next time.
[e9o386g] (score 1, diepte 1 OP) I never have had issues with blisters. I have gotten my feet soaked, but have just used that as an excuse to head back to the room for a break
[e9ni2fx] (score 1, diepte 0) For me, I have to change my shoes at least one time during the day. Sometimes I’ll bring an extra pair in my bag; most of the time, though, I go back to my hotel room and change them. Fresh shoes make a huge difference for me.
[e9np2ma] (score 1, diepte 0) Nothing to do with footwear but foot care - when you get back to the hotel at the end of the day soak your feet in the tub in cold water an dice for awhile to reduce swelling, and try to prop your feet up in bed, again for the swelling.
[e9npu7u] (score 1, diepte 0) I'm a firm believer of the Skecher Go Walks with a Dr Scholls insole added. Costco has Go Walks sometimes for half price.
[e9nxro2] (score 1, diepte 0) You're really just asking yourself, you know your body better than we do. I've worn zumie boots with wool socks  to Disney all day and was fine, recently went and wore nike tanjins with wool socks as well. But I'm an MP that's use too standing walking/running/hiking and so on. So I'm just use to it all.

If you have problems that only you know about, get foot pads for the specific spot on your foot,ankle,knee braces, inserts and I would recommend wool socks they sell light weight ones. I like farm too feet that's what I wore.

People who are against wool either got heavy wool, or was too busy complaining that there feet were still sweating in it.... your feet are going to sweat regardless even if you went in sandals,because its sunny and you are moving all day.

Wool works best because it helps regulate heat and wicks away sweat, but if we just adopted what a lot of asian cultures do and just rest with shoes,again SHOES off, and give your feet a breather wed be better off when it came to feet issues.

I'm not saying kick your feet up on the bench, but if you're sitting just take them off and relax. If you're worried about an odor, prep for that.


Edit:just to clarify the whole shoes off thing, it's common in Asian culture to just take your shoes off for a bit. I noticed it alot more in Korea while I was there and tried it myself. Helped so much.
[e9o0rbh] (score 1, diepte 0) Just walk a ton for being prepared, im a cm so i go just about every day, my first few days i got blisters and such, but now going towards my second week my feet and legs are getting used to it. My biggest tip is to just get used to walking a ton
[e9qgbz2] (score 1, diepte 0) I wore vans one day and my feet got torn up! Ended up in first aid because of multiple blisters.
Now I only wear my adidas ultra boosts. They're AMAZING. I spend entire days at the park in them and my feet are fine.

=== THREAD 2r0eo5 ===
SUBREDDIT: r/BabyBumps
DATUM: 2015-01-01  SCORE: 22  REACTIES: 32
TITEL: Any March Bumpers planning on doing a natural birth?
POST (source_id=post):
If so, how are you preparing yourself for labor? Any specific exercises, foods, general tips you mind sharing?

I've yet to start eating dates/drink red raspberry leaf tea, is it about the time to start? How many dates/cups of tea are you drinking each day?

What books are you reading?

What are your birth plans for the big day? Are you planning on a tub/shower or any alternate ways of alleviating the pain?

I have procrastinated to the MAX, like I do most things (everything) on figuring out what I want to do/prepping myself but I have an ominous feeling that this is NOT THE TIME to procrastinate, I will end up with my foot up my ass.

What I am doing: and it's been feeling great because of my short torso, an exercise tape called "Belly Baby: A Prenatal Bellydance Workout" http://www.amazon.com/Belly-Baby-Prenatal-Bellydance-Workout/dp/B001F0Y9KG/ref=sr_1_2?ie=UTF8&qid=1420126099&sr=8-2&keywords=belly+baby+prenatal+bellydance

I've been drinking "Traditional Medicinals Pregnancy Tea" which is pretty damn soothing http://www.amazon.com/Traditional-Medicinals-Pregnancy-Tea-bag/dp/B00014ECZE

In short: I ain't doin much. Am I too late, have I fucked up? HELP

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cnbaexi] (score 7, diepte 0) Hi! I'm not expecting but I am a birth Doula and in school for nursing! 
I HIGHLY reccomend that every woman read Ina Mays Guide to Childbirth. It is full of amazing birth stories and also everything you need to know about the birthing process.

The best way to achieve a natural birth is to labor at home for as long as possible. Most hospitals will hook you up to monitors as soon as you get there, so a lot of the time you will be stuck in bed, which isn't ideal for progression. 
Stay home, do something that you love, if you love to read, try reading. If you love to bake, bake something! Sleep and relax as much as possible. You'll need your energy for the real event :) (Pinterest has some awesome recipes for labor to keep your electrolytes and energy up!) 
  Warm showers can help, or baths--but sometimes getting in the tub too soon can slow down the labor process. 

Your contractions will hurt, don't be fooled, But each contraction is bringing your baby closer to birth. Visualize your body opening up, blossoming, with each surge. 

Good luck! Its a beautiful time, no matter how terrifying it may seem, you can do it! If you have any questions feel free to PM me, I'm full of information :)
[cnb8thl] (score 4, diepte 0 OP) I literally just teared up thinking about the beginning of when I posted on here compared to now. I was posting things like, "My morning sickness is out of control!" and "I can't tell if it's the beginning of a baby bump or just backed up poop!" I remember when I was scrolling through this forum and not bothering to read the birth stories because "that's soooooo far away" but now I read every single one I come across and cry. And now I've got 9 weeks to go, and my baby is flip flopping around all the time and my bump is so large it obviously can't be poop! What a beautiful and magnificent feat we have all gone through, ladies. We're almost there! I'm scared but I'm so excited.
[cnbbn9i] (score 4, diepte 2) Library?
[cnb7xb4] (score 3, diepte 0) I'm a March bumper- hoping for a med-free birth! I'm posting more to follow this post, I don't have much to offer in terms of advice or plans....I think I'm in the same boat as you. I waiver between thinking "oh, it's still months away" to "omg, babies coming soon!" I start prenatal classes with my hubby this weekend and meet with my Doula every 3-4 to talk about birth plan stuff. I've also got a stack of 4-5 birthing books by my bed that I flip through from time to time. But otherwise, I haven't done much! I plan to start taking prenatal yoga classes in January- ones that specifically focusing on breathing techniques through pain. I really dislike dates (probably one of my top disliked foods!) but I plan to start eating them (well, I will try to eat them!) after 36 weeks. Hoping other ladies have some good tips/strategies!
[cnb8lpw] (score 3, diepte 1 OP) I'm meeting my doula for the first time on tuesday, I am so excited! Better late than never, right? (Or perhaps just proper timing). What are some questions I should ask her? I'm making a list but I figure I should also get a second view of someone else who has a doula and what I can expect to learn from one.

EDIT: If you can't find it in you to stomach dates I hear these are pretty tasty: http://www.larabar.com/products/larabar the main ingredient in these are dates, and the other ingredients are pretty wholesome too. I haven't tried them myself, though.
[cnb95hk] (score 3, diepte 1) I don't know where you are in the world, but I've been buying California dates from Costco ($9.99 for a 2lb container in my Canadian city), and they are really good (and huge!). They are grouped with all the other fresh produce.
[cnbq1qy] (score 3, diepte 0) Due early March, hoping (like most) for a natural birth, and doing absolutely nothing. Zilch. No plans to do anything.

Why? Well, with my first kid I developed early preeclampsia/HELLP and was put on bedrest at 32 weeks, then had an emergency c-section. 

I figure what will happen, will happen. I trust my doctor and nurses and husband. I strongly doubt that dates, tea, and reading will get me somewhere that I wasn't going to get anyway. And I am too damn busy with my 4-year-old and job to mess around trying to optimize anything. Plus, I'll just be happy to get to 34 weeks this time, so ANYTHING past that is a win in my book, natural or otherwise.
[cnb8gfr] (score 2, diepte 1) Hi March bumper buddy!! Do you mind me asking how you found your doula (if you are in the US) and how much she charges/does insurance cover her services?
[cnb91ht] (score 2, diepte 2) I'm not in the US so I don't have helpful info for you- sorry! My city has a doula registry, so you can search bios and email potential doulas. I interviewed 3 and then picked the one that we connected the best with. My doula is FREE, but only because she is not fully certified. She's done her training and has attended a few births, but I think she needs to have so many births under her belt before she gets fully certified. Where I live, insurance does not cover doula services- but it would be awesome if your insurance covered it. If not, I would suggest you look around online for Doula training schools and see if you can find someone like I did- someone that is trained but not fully certified, you might be able to find a free one like I did. She's wonderful and professional and I'm totally comfortable with the fact that she's not fully certified yet- she isn't providing any medical care, more just emotional support...so for me it came down to: get one that's free and enjoy the benefit of the extra support, or no doula. I figured a free, no-cost doula was better than no doula at all! Good luck!
[cnb9zne] (score 2, diepte 2) Doulamatch.net can help you find a Doula near your area!
Source: I'm a Doula :)
[cnb8xv1] (score 2, diepte 2) Awesome that you're meeting your doula next week- hope you two hit it off! Most of my initial questions were around her training, what pain-management techniques she uses and how she plans to help keep my partner engaged and present during the labour. She comes to every one of our meetings with a topic in mind and she comes for questions for me. So, last time was all about pregnancy nutrition. She also asks me lots of questions about my likes/dislikes/preferences, I think in an effort to get to know me better so she can help support me on the big day. Hope it goes well on Tuesday!
[cnb86dg] (score 2, diepte 0) I don't think you fudged up. I have read that starting around 32 weeks is optimal. So you should be good. 

* I plan on 4-6 dates daily, and at least 2 cups of tea each day. I want to start this either this week or next (if I can freakin find dates anywhere!). 

* As for med, I have a feeling I would like an epi. But thinking about going med free makes me feel like I would be superwoman. So I think my "plan" is to take it as it comes and be flexible. I would like to labor at home in the tub for a bit before giving in and heading to the hospital. But that's just me. 

* I'm not reading any books, I couldn't find any I liked. My husband on the other hand like the Operating Baby Manual (or something like that) and talks to me about things he has read often.

* I feel so behind :/ lol
[cnb9igk] (score 2, diepte 2) US, Costco..I will have to try there (I live an hour from one but it's by my work so I'll have to stop by on my way home one night). Thanks!
[cnb9p5e] (score 2, diepte 1) Aaaand I'm tearing up. lol
[cnba0jw] (score 2, diepte 1 OP) If you're drinking the same prego tea I am, the same company makes the RRL tea; I see it literally right next to it in the store. (They use the good stuff, no worries.) But if you're planning to drink it religiously up to your birth I'd order in bulk anyway, so much cheaper. 

I'm glad you've got yourself a great place to give birth! That seems to be so rare to find these days.
[cnbbrbx] (score 2, diepte 3 OP) Damn didn't even think of that, haha thanks!
[cnbif9j] (score 2, diepte 0) An early March bumper here, and fellow procrastinator. I'm hoping for as natural as possible in a normal hospital environment. 

We haven't chosen our doula yet, but do hope to find one. Also, I've started reading Ina May's book, if for no other reason than to get psyched up for the big day. 

We already took the birthing class that the hospital offered, but it honestly wasn't that helpful. We also tried practicing pain management together once by holding ice cubes for the length of contractions and breathing through it. I'm thinking about youtubing some of the different methods out there as well. 

Other than that, my only other plan is to try to labor at home for as long as possible before going in, because from many of the stories i hear that seems like a good method to prevent some of the interventions. We live about 45 min from our hospital though, so it does make me a little nervous for an intense car ride in!

March will be here before we all know it!!
[cnb8nwy] (score 1, diepte 1 OP) Do you have a Walmart near you? They have them there. Most grocery stores do that I've noticed; it would typically be in the produce section where the nuts and other dried fruits are (figs, raisins, natural trail mixes normally made by the actual grocers, etc.) And the nuts that aren't the prepackaged brand name nuts, ya feel?
[cnb9hu7] (score 1, diepte 2) haha I feel ya! I will check walmart. We have a Food Lion near by but I havent come across any there. Thanks!
[cnc6l14] (score 1, diepte 3) Do you have a Sprouts nearby? Though likely to be expensive, I'd bet that Whole Foods and Vitamin Cottage certainly sell them.
[cnc7mg4] (score 1, diepte 4) none in NC but thank you though! I plan on stopping by Walmart today to see if they have any :)
[cnb8943] (score 1, diepte 0) I'm due at the end of March (28 wks today)...BUT I have to sadly admit I've procrastinated too! The idea of a natural birth is appealing to me; however, I'm pretty squeamish with medical procedures and have no clue how I will handle the whole birth process. 

I'm putting my head in the sand ostrich-style and have not studied birthing techniques because I am terrified of the whole thing! To this day I've managed to avoid watching any birth videos or epidural demonstrations. 

I did buy an exercise ball and have bounced/stretched on it a few times while doing computer work. I'm reading The Happiest Baby on the Block because it seems like a lot of people here recommend it! I drink half my body weight in ounces of water consistently and stay on top of my daily vitamins. Exercise? Well...does assembling Ikea furniture/wrangling copious amounts of laundry count?? 

I love keeping lists and do have a "Baby Prep" list, but it has things like buy/assemble crib, take hospital tour, sew Boppy cover, install car seat, pack hospital bag, etc. You've inspired me to hit up the Internet/Pinterest for some articles on birthing preparation! Our hospital does have tubs so I would love to use them if possible. I'll know more about that after our tour next week. 

Last thing - thanks for posting! I've noticed there seem to be fewer posts from our month group so I'm excited when they show up. I hope other March ladies reply!
[cnc6p02] (score 1, diepte 1) I'm due a week after you (so technically I'm an April) but I'm so relieved to read what you said, because it is exactly me. Glad to know there's others terrified of watching the videos and such! Makes me feel better. :)  My water intake is high, vitamins are good, and my exercise consists of my house stairs when I also do our laundry!
[cnb8wn4] (score 1, diepte 0) My husband and I are studying the Bradley method via book and workbook. I also just purchased a hypo birthing book from amazon and will be reading it.
[cnb9tny] (score 1, diepte 0) My birth classes don't start until February, pushing it kinda close but whatever. From what I've heard, a lot of what they say goes right out the window and you're just in the moment anyway. I'm planning on trusting my body, breathing, and moving around as much as I can. Hoping for med-free and vaginal, but not going to make any promises! 

I also have the GD so not going to do the dates like I'd planned. I have the pregnancy tea, but just one box and I don't know if there's enough raspberry leaf in there to make a huge difference anyhow. Not sure where to find the straight, real good stuff. Probably going to look on amazon. All the raspberry tea at my grocery store is just flavoring, which I'm pretty sure comes from a beaver's butthole (no seriously).

Having a regular old hospital birth, no tub or anything. I know a number of women who've recently had babies there and they all have great things to say about the nurses and the drs not pushing interventions, so I'm just going to do a lot of breathing and believing in myself and seeing how far that gets me.
[cnbb1cd] (score 1, diepte 1 OP) I was just flipping through that book yesterday at Barnes n Noble.. I really want to buy it but 19 dollars for a damn paperback book come on!!! I'm gonna look around thrift stores and see if I can't find it there first before splurging, but I will if I have to. I liked what I read.

That's a great idea about pinterest- thank you :) And will do! I probably will send you a PM actually! I'm full of questions. Thank you so much.
[cnbbzo0] (score 1, diepte 4) Worth a shot any ways. Depends on how well stocked yours is :)
[cnbxvt5] (score 1, diepte 4) I got mine used on Amazon.com for just a few bucks!
[cnbll2n] (score 1, diepte 2) No problem! A friend of mine checked hers out at the library because she didn't want to pay the price. 
Feel free to message me! You're very welcome!
[cnbol6r] (score 1, diepte 1) Due date buddy! Hooray. That is all ha
[cnbivne] (score 1, diepte 0) I'm due March 3rd and am planning on it. The good part is that I'm birthing at a birth center that doesn't offer epidurals, so they're very prepared to support a natural labor. All of the birthing suites have large tubs too, in case I want to labor in the water. I'm not planning on having a doula. I had to go to L&D several weeks ago for what turned out to be very, very severe round ligament pain and was struck by how nice it was to have just my husband with me in the room. My mom will also be there and had her last two kids without any pain medication. At my practice, there's a specific appointment where you create your birth plan with a midwife, so that's coming up soon. 

I've done a little research about stages of labor, but I think I'm going to read Ina May's Guide to Childbirth in the next few weeks. I read voraciously, but I'm trying to be a little more practical towards the end here. I'm about halfway through The Happiest Baby on the Block and also read All Joy and No Fun: The Paradox of Modern Parenthood (which is fascinating, but not especially helpful). I'm also hoping to read The Philosophical Baby. 

I'm going to start perineal massage at 34 weeks and dates at 36. I hadn't planned on doing red raspberry leaf tea, but I think I'll ask my midwife about it next week. 

Have not been doing so well on the exercise front. I'm trying to walk a few times a week, but I'm on my feet at work so much that I'm often quite tired by the time I get home.
[cnbvxdg] (score 1, diepte 0) I'm an early march bumper & want to try no meds, but we'll see. I wound up with an epidural with my son & it was the right decision. I think this time like last I'll just play the whole decision by ear, but not feel bad if I wind up with an epi again. 

I've interviewed 2 doulas now and I think I've settled on one, so I just need to confirm her. I'm hoping having a doula will help with the med free, but I also have a lot of anxiety around this birth & I'm mainly hoping she will be able to help with that. 

I do feel like this is coming really soon now that it's 2015!  Haven't started on the nursery persay, but am trying to move my older son to his new room this week & then will have a chance to redecorate his old room for the new baby.  I'm hoping that hauling out all his old baby clothes & sorting through them will make this all feel more real. We can't even decide on a name yet!!

