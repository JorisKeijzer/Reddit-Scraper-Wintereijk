# Label-batch batch_0339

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
Schrijf het resultaat naar `batch_0339.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1jol40c, e05r7e, 1rbsloo, 1bbf8of, i43fm0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1jol40c ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-04-01  SCORE: 0  REACTIES: 36
TITEL: Searching for a Great Pair of Flip Flops - Reefs?
POST (source_id=post):
Hey, everyone! Been seeing some great reviews about Reef Flip Flops. Never owned a pair but had a buddy in college who wore them every single day there wasn't snow on the ground. He would get a pair like every 3 years. Unbelievable...

I'm tired of wearing socks and looking for something that won't make my feet sweat, so if there's a specific model you recommend, I'm all ears. I think some decent cushion and arch support would be nice cuz I walk around a lot. Reefs in particular caught my attention because the straps look like they'll actually keep the darn things on your feet (you know those flip flops that you have to clench your toes just to keep them on??)!

Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mksoin6] (score 18, diepte 0) Rainbows
[mksmpdj] (score 11, diepte 0) Olukai flips are some of the best out there. Great arch support, can get them wet and they wear like iron!! So worth the money!
[mksoejm] (score 6, diepte 0) Live in Hawaii where we take these things seriously.  Personally, been on an Island Slipper kick.  They are made in Oahu and are seriously comfortable.
Bit over $100, but there are tons of promos and discounts.  Be careful about signing up for emails as they are way too aggressive and had to unsubscribe.

Olukai has their partisans, but don’t dig how much the empathize the Hawaii thang while being made in China.
Rainbows are pretty damn durable as well.
[mkso9ww] (score 5, diepte 0) Olukai
[mksp5dh] (score 3, diepte 1) I second olukai wholeheartedly! I bought a backup pair in case my 7 year old pair breaks, but haven’t really needed the backup.
[mksn0vm] (score 3, diepte 0) Scott’s is another great brand to look into!
[mksoscw] (score 3, diepte 0) Made in USA rainbow
[mkt0p0s] (score 3, diepte 1 OP) Wearing a pair right now (the "Universal Trail") and they make my feet sweat a little more than I'd like. Pretty comfortable, though...
[mksrcgh] (score 2, diepte 2) +1 on the Olukais. My rainbows bit the dust a few years ago as did my Chacos. The Olukais have been chugging along since and are very comfortable.
[mkssjis] (score 2, diepte 1) Agreed. I’ve found that Rainbows last waaaaaay longer than Reefs. Tevas would be an upgrade too IMO.
[mksxlui] (score 2, diepte 1 OP) Man - I've got a pair of Tevas (The "Universal Trail" Model) and my feet sweat the SECOND I put them on, unfortunately...
[mkswsn3] (score 2, diepte 0) Bedrock sandals. Have a long warranty and have a sole replacement program for if/when you wear out the current ones. They also have 3D footbed options for arch support, and I believe have come out with different cushion levels since I bought a pair 6 years ago.
[mkt8rnx] (score 2, diepte 0) Rainbow Sandals were founded in my hometown!  Best leather sandals (flip flops) anywhere!  Great arch support and tons of styles/models.  Highly recommend!
[mkvmyxf] (score 2, diepte 0) I buy Reefs exclusively. The only reason I get rid of a pair is that the rubber hardens and becomes slick and dangerous. I only buy the thick soled ones, as the thin ones weren't as comfortable. I get about 4 years out of a pair, and I wore them daily when I lived in Florida. I had a flip flop tan like a bikini model. They are tanks and never give up. My sister replaced 4 decent pairs for my 1 pair. And they feel like you're walking on clouds. I'm not usually brand loyal, but I am with Reef, as long as they don't fuck up their original "recipe"
[mkvzuul] (score 2, diepte 0) Okabashi. Made In Georgia and if you send in your old pair for recycling when they wear out you'll get a 15% discount on a new pair. 

I have had mine for years with no signs of giving up.
[ne0lpq9] (score 2, diepte 0) I love Reef's. I've tried a lot of different sandals and they are the comfiest for my feet. 


I've tried olukai before based on Reddit recommendations and they were really uncomfortable and hurt my feet. I'd recommend trying some on before buying.
[nqv4sl5] (score 2, diepte 0) The Reef Swellsole Cruisier is amazingly comfortable and looks sharp.
[nqv4vfx] (score 2, diepte 0) Birkenstock Medina in black leather is also stunning and incredibly comfortable, but some guys think they look a little effeminate.
[mkuwhr3] (score 1, diepte 1) I just posted about Scott's. I love these flops! They have been through some stuff with me and have lasted so well. They look nice too!
[mkt51az] (score 1, diepte 1) Second this. Knew a guy who wore through them. As in, there was a hole in the sole where his heel and big toe were touching the ground. I’m pretty sure he was skateboarding in them. My current pair is probably 10 years old at this point, as my shoe of choice (though I don’t walk much). 

They do take breaking in though. You basically have to mold them to your feet by brute force.
[mksr4rw] (score 1, diepte 0) You want sandals that stay on your feet without clenching your toes? Don't get a flip flop style.  Tevas or Chacos. Both brands were started by whitewater river guides that were tired of losing their sandals.
[mksxmj2] (score 1, diepte 1) Or bedrocks. Very flat profile, and they’re super durable
[mksyrpw] (score 1, diepte 0) I don't find flip flops good for feet and they have an inherent weak spot in the construction where you will often see them break first.    I went over to wearing slides instead and have no intention of going back to flip flops.   I buy Spenco slides and they work for my feet. The strap material may eventually start to look bad long before it actually fails but I've found the soles very hard wearing.
[mkszyiz] (score 1, diepte 1 OP) Appreciate this! i will look into them!

What about flip flops makes you say they are not good for the feet? i have a couple ideas, myself, but definitely curious to hear your thoughts.
[mkt51tf] (score 1, diepte 2) Mush is my all-time favorite flip flop.
[mkt1nwm] (score 1, diepte 0) Shamas are the way
[mkt4ga0] (score 1, diepte 0) Reefs are great but not BIFL.  They are more like a 3 year product. I used to always have them for the lightweight arch support options.  So hard to find arch support in a flip flop otherwise.  The only reason I stopped wearing them is the local shop I got them from closed down.
[mkt5d7c] (score 1, diepte 1 OP) Did you ever notice any problems, like, sore knees or whatever from extended use?
[mkuczsf] (score 1, diepte 2) No, I've never been prone to knee issues. Eventually the soles would wear down and the arch support and comfort would go.
[mkuu7nr] (score 1, diepte 3 OP) Cool. Thank you.
[mne7bhh] (score 1, diepte 3) I just wonder if reef has any models with a better outsole
[p46q2ny] (score 1, diepte 1) I had a basic reef pair of what i think they call the layback and they lasted me... 25 years. Yes, you read it correctly. 25 years. I wear them around 6 months per year, pretty much every day. Beach, streets, everywhere.
[mktyehx] (score 1, diepte 0) I like the Australian brand Archie's for both comfort and style. They're designed by a physiotherapist. You can buy them online in USA and Canada
[mktyqg5] (score 1, diepte 1 OP) Looking at them now - They kind of look like they would have problems staying on the feet to me?
[mkv856a] (score 1, diepte 2) Not at all. They're different from flat soled flip flops where you need to subconsciously grip your toes took keep them on. They fit my feet very well and I can walk in them all day, but it may depend on your foot shape and arch.
[mkuqt2x] (score 1, diepte 0) Southern Polished doesn’t get talked about enough. About the same price point as rainbows, made in Tennessee by cobblers.
[mkuw3sq] (score 1, diepte 0) Flip flops are my shoe-type of choice. Reefs are decent. I have owned a pair of Scott Hawaii flip flops since 2020. They were about $35 and are still my go-to shoe when I am forced to wear them. Haven't looked to see how much they cost now. Olukai are pretty good too. Rainbow also last well.
[mkvrdot] (score 1, diepte 1 OP) You got a specific model you recommend for guys??
[mkvrrvv] (score 1, diepte 2) The one with the bottle opener on the bottom. Any of those are perfect for long term use, and style!
[mkvv4f8] (score 1, diepte 3 OP) heck yeah. that's what another guy was telling me - I think it is the "fanning"
[ml5ht6s] (score 1, diepte 0) Chacos for great support while still being flexible. They last for years.
[ml5sptw] (score 1, diepte 1 OP) SoCal is GOD'S LAND. WIsh i was there right now!!! :-(
[mlem6h8] (score 1, diepte 0) Had my Reefs for almost 20 years now... god that sucks to think about. I don't know what build quality is like now, but they have been a solid brand in my eyes. 

If I was looking now I would maybe look at Chaco or Birkenstock as well.
[mleozhe] (score 1, diepte 1 OP) Which model reefs is it?
[mleqxz0] (score 1, diepte 2) Honestly no idea, picked them up at a surf side shop in California when I was chasing a girl cross country. It's the only thing that has lasted from that era. I believe they are just the classic Ojai. They didn't have all these models. 

I don't have them at the house, they are at my parents place (which is where we spend our summers).
[mleti82] (score 1, diepte 3 OP) I'll check out the classic ojai!

Thank you!
[mzgc9lo] (score 1, diepte 0) I just searched this exact question and I see you’re asking about reefs. 
For anyone wondering about REEFS later on, R̳E̳E̳F̳S̳ S̳U̳U̳U̳U̳U̳C̳K̳!!!! Sadly it’s so true. I’m an avid flip flop wearer. Everyday of the year I wear my flip flops. My dumb ass has still been trying to believe in Reefs and I’ve bought 5️⃣F-I-V-E pairs in less than two years!! And I’m spending a minimum of $45 each pair. Just like all of us older millennials say, they just aren’t made like they used to be. Same with converse and nike. (I purposely did lowercase btw;)
Another btw, I’m also on this old thread, because my Local’s (iykyk) aren’t for the states. They are meant to be worn locally by locals. My 5th pair of reefs just broke on our BOAT of all places two weekends ago. Literally, for no reason, with yet again, noooo sign of wear down, they just fucken broke. Fuck reefs.

Suggestions? 🤪
[ne3hdli] (score 1, diepte 1 OP) Thanks for chiming in with your experience! 

So, I ended up buying a pair of higher end Reefs, and while I thought they were pretty nice, I just kind of concluded that I'm not really a flip flop guy - favoring the more "shoe-like" sandals like Teva. I did NOT like Chacos for my feet at all. 

Right now I'm wearing my Teva universal trail model and they are SUPERB. The only thing I don't like about them is that the footbed is made out of recycled plastic which really makes your feet sweat. I hate it. I just ordered a pair of the Teva "Tera Fi" and I'm hoping those will be less sweaty, but if not, I'll stick with the universal trails. They're absolutely excellent except for the footbed material. Gotta take what you can get sometimes! 

Again, thanks for chiming in
[nl5d5k1] (score 1, diepte 0) I was fed up with flip-flops that slip off all the time, so I got a pair from [http://flipflops.cc/](http://flipflops.cc/)  and they’re super comfortable and stay on perfectly.
[nrwje7b] (score 1, diepte 0) So strange how people say their Olukai last a long time. I go through a pair a year, the little strap between the toes just rots away. I keep them out of the sun, and out of the water and I'm pretty light on my feet. I'm going with another brand, unless the Obana's are just crappy?
[nryqv1c] (score 1, diepte 1 OP) Are the olukais flip flops?? I've abandoned flip flops entirely.
[oenwed6] (score 1, diepte 0) One thing I can say for certain: Teva sandals are the absolute worst. I have been a loyal Teva customer for well over 25 years, generally buying a new pair every year of their high end ($80+)outdoor sandals/thongs. Never, ever again. The last 4 or 5 pairs I have owned have come unglued rather quickly. The toe piece is only pushed through the top of the foot bed and then 2 thin pieces of fabric are sandwiches between the footbed and outsole with glue. These sandals are rated for "water use" yet the toe piece comes unglued and pulled out rendering them useless. Their warranty is limited and I have gotten one pair replaced but told to pound sand in the others. Comfortable sandals for the few months they remain wearable, but absolute shit manufacturing in the last 5 years or so.  I have had several pairs of Reef sandals, no major issues like the tevas but they just don't feel as good as the tevas from a decade ago.
[ohwwhva] (score 1, diepte 0) I just got the Reef Swellsole Cruiser. I'm also looking at the Cushion Norte and the Offshore. I don't like thin flip flops. I need something for the beach and all day wear comfort.
[mkt0jn9] (score 0, diepte 0) Teva.

=== THREAD e05r7e ===
SUBREDDIT: r/Frugal
DATUM: 2019-11-22  SCORE: 16  REACTIES: 36
TITEL: Shoes for working in a grocery store
POST (source_id=post):
I work in a grocery store, and am on my feet walking around the entire time. I've been there almost a year, and have almost gone through my 2nd pair of vans, both pairs were already old and quite worn when I started using them. I'm looking for suggestions for durable, comfortable, budget-minded shoes for work. They don't need to be particularly slip or water resistant, it is rare for me to be on slick surfaces or spill anything on them.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f8c4c9x] (score 15, diepte 0) Rockport and Clark's both make really good quality walking shoes.
[f8c4p2o] (score 14, diepte 0) I wear Sketchers for comfort. I usually go through a couple pairs a year but they make standing much more bearable.
[f8chgsv] (score 14, diepte 0) I work as a nursing assistant and it is not uncommon to walk 5 or 6 miles in an 8 hour shift. I have found that switching between pairs of shoes works best. I have two that I rotate between and it really works.
[f8ccgk2] (score 9, diepte 0) Tip from my waitressing days:  buy shoes that are a bit on the large size to give your feet room to swell.
[f8cief6] (score 7, diepte 2) I just find it helps the first pair of shoes dry out completely before wearing them the next day- particularly if I work a 12 hour shift.
[f8c4wiv] (score 6, diepte 1) Sketchers workwear. I’m a nurse.
[f8c8392] (score 4, diepte 0) I can't even stand 30 minutes without getting horrible blisters. However after putting Dr Scholls in soles I havent had one since. I actually bought 7 different types on amazon to try them all the returned the rest.
[f8d4cuw] (score 4, diepte 2) It seems to keep the insoles from get crushed down as fast too, when they have time to spring back. Also, shoes only have so many miles on them before they are trashed. Dividing these miles between multiple pairs helps a lot.
[f8c4ypz] (score 3, diepte 0) I have a pair of Adidas Ultima Fusion and I love them, no shoe laces and all stretchy and comfy! I got them discounted for 40 eur. Theyre the comfiest shoes I've ever used, I can walk on them for hours and my feet dont even hurt. I think I will never wear anything else on my feet again. The only thing is that theyre not cushiony inside, but I got a pair of memory foam insoles (theyre just 2eur at any store) and theyre awesome, they make the shoe feel like a cloud inside. They get kind of flat with use, but you can replace them as you go and they will always make your shoes feel like brand new!
[f8chx0b] (score 3, diepte 1 OP) Why does rotating shoes help? Would rotating 2 pairs not last the same amount of time as wearing one pair out, then getting another pair and wearing that out?
[f8cvcsr] (score 3, diepte 2) Rotating shoes helps them dry out. Residual moisture from your feet can degrade the materials faster. So the idea is that rotating between two pairs of shoes might make each of them last 3 times as long. (Not sure if anyone's actually done research on this, but it's a common piece of advice, especially for leather shoes.)
[f8cxiw8] (score 3, diepte 0) Check out shoesforcrews.com - they're got some great, comfy stuff that is light and they also carry, um, non no-slip.
[f8cymeg] (score 3, diepte 1) This. Almost every fast food place uses this company. I even worked at a car wash that used this company. Should be perfect for working in a grocery store.
[f8c5lg2] (score 2, diepte 0) Literide shoes by Crocs. Same Crocs comfort and durability in a  sneaker look. I've had my Pacer for about 2 years. Still looks like new.
[f8khcsx] (score 2, diepte 2) If you buy two pairs of shoes and alternate them, they last longer than if you wear pair 1 daily til it's totaled and then wear pair 2 daily. "Drying out" does seem to be the reason - I think most shoe materials (definitely leather at least) are sturdier when they're able to dry fully.
[f8ckdlm] (score 2, diepte 0) Skechers Nampa Series. Size correctly.
[f8ctoao] (score 2, diepte 0) I use Alegria. Mine have already lasted me a year and still work really good. They're still in really good condition too, save for a little scuffing. A pair of Alegria shoes will set you back about $90 but they're worth it!
[f8c4ysn] (score 1, diepte 0) Get a cheap pair and buy a good pair of insoles with arch support. When I used to walk 40 minutes to work my feet used to kill until I got a good pair of insoles. But for shop work just a hard wearing pair of shoes just look in the workwear section.
[f8cqnuy] (score 1, diepte 0) The most important thing is going to be to buy nice insoles. Like the $20 sole brand. Worth every penny. Investing in your feet means investing in your back. I've had good luck with asics and new balance shoes. Specifically the ones for walking or trails. If you also look specifically for shoes that a real entirely black, those are usually designed for wait staff and meant to be used all day on hard flooring. Don't wear vans. Your back will not appreciate the abuse. Also alternating between two pairs is a great technique
[f8d4p75] (score 1, diepte 1) See this is interesting... I was often happy with a pair of DC's, which are completely flat inside. I don't have flat feet. Arched shoes are rarely arched in the right place for me, leading to long break'ins that suck. My arches are strong enough now that I don't really need it, unless I'm carrying heavy loads.
[f8d6vr8] (score 1, diepte 2) I worked a job that wore out my shoes every 3-6 months. I've tried a ton of different ones and the inserts were the most important thing I learned about. today I'll never wear a pair of shoes without them (aside from like dress shoes)
[f8dmk9p] (score 1, diepte 3) I have yet to find a pair of inserts that work for me. They are always too arched, too squishy (unstable/fatiguing) or too narrow. I too have a job where I trash my shoes super fast, and I'm actually considering going back to DC's. I've purchased several pairs of keens (for "support" like everyone says I need) only to wear them out in 3-6mo. Insoles destroyed, footbed under them dented. Any inserts at that point are useless. A $120 shoe shouldn't need a $50 insert to last. Ugh.
[f8mh0lh] (score 1, diepte 2) I have nearly flat feet too and I like Brooks shoes because they don't have much of a built-in arch. It's mostly in the insole, which I take out and discard.
[f8ctr9x] (score 1, diepte 0) Epsom salts. My feet used to hurt so bad. Good shoes + epsom salts. Take care of those little guys. You can get shoes that are designed for you specifically. You can even get those shoe inserts that are specifically designed for your feet. If you're going to invest in anything that would be what I'd suggest.
[f8cv19w] (score 1, diepte 0) When I worked in grocery, I always wore running shoes. Usually New Balance, Nike or Adidas. You can find good deals at Nordstrom Rack.
[f8d0ml1] (score 1, diepte 0) Shoes for Crews
[f8d1pw8] (score 1, diepte 0) Honestly anything is going to be better than skate shoes. especially worn out ones! Those are like the bottom of the barrel for comfort and support. You have a lot of specific suggestions here already but any athletic shoe is going to be way better than what you have now. Skechers and Dr Scholls tend towards unfashionable (borderline ugly) but they really are comfortable for long work days.
[f8dbxme] (score 1, diepte 0) Walking shoes with separate insoles to add more padding... Makes it 2x more comfortable than without
[f8e54jz] (score 1, diepte 0) A well fitting shoe is the first step, this is the cause of most people's foot pain.  Get your foot remeasured, factor in the width and shape (arch) of your foot.  Running shoes are great.  Dr. Marteens are good for those who want "the look".  I also agree having 2 pairs to rotate every other day is huge.  Buying two pairs at once may not seem frugal, but they last longer when properly rotated, which is frugal.

Aside from good shoes, good posture is a big factor too.  YouTube Yoga helps.  And lastly, elevating your feet above your heart for 15 minutes when you get home is good for balancing out your blood flow.
[f8ed24i] (score 1, diepte 0) Look for old SafeTStep shoes on Ebay and other thrift and used sites. This was the nurse shoe that used to be carried by Payless. I find brands like Rockport and Clarks to be more on the expensive side.
[f8hz48f] (score 1, diepte 1) Thredup consistently has a decent selection of Clarks, Dansko, and Allegria shoes that are almost brand-new, at good prices.
[f8l0nyx] (score 1, diepte 2) Yeah you're right, I see one for 7.69.
[f8eqnwc] (score 1, diepte 0) I was in misery at my job until I bought z-coils. Yes, they are not immediately budget minded, but instead of buying a new shoe every six month, you buy a new heel. The front gets retreaded once a year. Upfront sticker shock, long term savings. Also, my feet never bitched at me again.
[f8mgmro] (score 1, diepte 0) The Brooks Addiction walking shoes are pricey -- around $120 -- but well worth the money IMO. I had a pair that held up to 5 years of near-daily use. They give your feet good support too!
[f8caluo] (score 0, diepte 0) I’m not sure about durability, but when I cashiered at a grocery store, I wore Toms for 8 hour shifts and they were very comfortable.  So  much better than my chucks, which had about as much support as Vans.

=== THREAD 1rbsloo ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-02-22  SCORE: 13  REACTIES: 36
TITEL: Foot pain only with work boots.
POST (source_id=post):
Hey everyone, I’m hoping to get some advice. I’m a welder and a millwright, and lately, my feet have been really hurting, but only when I wear my work boots. I have a pair of Timberland PROs and a pair of Red Wings. My heel, especially on my right foot, really hurts my left foot is a bit better. Some days, I’m just standing in one spot for 10 hours, while other days, I’m moving around all day. But the pain is getting so bad that it’s almost unbearable. I’ve tried different insoles like Dr. Scholl’s but no luck so far. I’m choosing to wear just my Timberland PROs now because they feel a bit better they’re like half a size bigger, and I think that extra room helps. But even just sitting with the boots on, my feet ache like the blood flow just feels cut off. I untie them during lunch, and that relieves it a bit, but they’re not even tied that tight. Has anyone else had this kind of issue or any suggestions for what might help?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o6tezex] (score 9, diepte 0) I agree with everyone's comment, but i also suggest next time the redwing truck visits or if near a redwing store stop in and ask for the insoles you heat in the oven then put in your boots that mold to your feet from redwing,  they are the best insoles I have ever bought, and anymore the only thing I buy from redwing, I guess a few other brands do have them but redwing brand have done me well over the years
[o6u04f5] (score 3, diepte 0) CSA boots in general are getting less and less comfortable as CSA changes the puncture protection requirements, it’s basically a hardened Fiberglass sheet under foot these days in every brand of boot. Consider insoles sure, but do the free stuff first, foot stretches, foot physio, it’s legit stuff and can make a world of a difference - lots of resources on YouTube and tik tok.
[o6v7qug] (score 3, diepte 1) I’ve worked on ladders for years, so I know foot pain.  You’re absolutely correct about the stretching.  Several times per day, I stretch out my Achilles tendon, try to keep my toes pointed to my knees in my downtime, and never underestimate rolling a frozen water bottle heel to ball 20 minutes each foot per day!
[o6t8k67] (score 2, diepte 0) You might want to go get your feet looked at. Considering that both of those boots are considered to be comfortable you might need some kind of special insoles. Other than that it could just be being on your feet for 10 hours. I know when im standing in one place for too long it doesn't matter what im wearing, my feet will eventually hurt.
[o6tgrv5] (score 2, diepte 2) It does suck when you do the molding lol, its hot !  But once they mold to your feet they are awesome,  they say you can do it more than once when they wear but they last around a year it seems like and I have just bought new ones
[o6vgelt] (score 2, diepte 0) You've gotten a lot of good recommendations about different insoles to try including ones that mold to your feet, but ultimately what you might need to do is go to an podiatrist and get your foot mapped and get custom orthotic insoles.
[o6t9toz] (score 1, diepte 0) Are you required to wear laced boots? You can try square toe (cowboy boots) for a little less pressure. Ariat is the only brand I wear for their durability and comfort
[o6ta3hy] (score 1, diepte 0) I suggest going to a reputable pedorthist, getting to the bottom of your issue, and getting some custom orthotics. Or keep trying other boots. 

I have those exact two pairs of boot except my Supersoles are soft toe. I honestly don’t like either boot for my foot shape but I have no problem on the heels. Everyone’s different.
[o6ub1tg] (score 1, diepte 1) Took me a minute to realize you were talking about a podiatric orthopedist. Wouldn’t a regular podiatrist be best for this, since OP has this chronically, and not as the result of some severe immediate trauma to the foot?
[o6v1tsn] (score 1, diepte 2) I don’t know. Here in Canada a pedorthist means someone who is not a doctor who can create orthotics and other things based on what they find out about your feet and gait.
[o6wna2s] (score 1, diepte 3) Oooh okay. In the US he would probably need to see a podiatrist (foot and ankle doctor).
[o6tfsq6] (score 1, diepte 1 OP) Sounds good I will try this thank you 🙏🏻
[o6u4i52] (score 1, diepte 2) You can also order from a brand called Gamechangers. Havent tried them yet, but two of my coworkers swear by them and we walk up and down a hill outside all day
[o6uuc2j] (score 1, diepte 2) I have very flat feet and dealt with awful pain working in the fields for years and this guy is right. You can buy 50$ boots from walmart or 400$ redwings and your feet are going to hurt. You get the boots for safety/durability and work. You get insoles for comfort and support. None of them have good interior padding or support. I am rocking georgia boot AMP insoles in a pair of wolverine boots now and its so comfortable i bought another set of each for my just going around footwear.
[o6zjnm1] (score 1, diepte 2) I just bought franks boots patriot for 440 including tax + shipping

its easily the best boot for the money on the market. its essentially a MTO boot but you are "stuck" with the pre-set models
[o6tfpo0] (score 1, diepte 0) Do you have high arches? I experienced similar until I got *real* arch support that wasn’t just cushion. All my boots since then have been just fine
[o6th3qn] (score 1, diepte 0) There are some insoles from a brand called 'sole' the blue ones specifically. Those were game changers for my foot pain. I'm sure you have to have safety toe so I can't recommend what I'm currently working in, but for safety toe, the best boots for you are going to be nicks builder pros or something with their hybrid wedge. They aren't cheap though. The only other boot I might recommend are Danner quarry. But I'd start with the sole insoles. They really helped.
[o6thkrp] (score 1, diepte 0) Timber pros are amazing. Also buy them off amazon.  Way cheaper
[o6tiid2] (score 1, diepte 0) 1. Get a 6” boot. 2. I’ve had this problem for years, I’ve come to the conclusion that I have soft ass feet. My hands might be hard working but my feet grew up in cushy tennis-shoes lol.
[o6tizup] (score 1, diepte 0) What kind of socks are you wearing? How tight do you tie them? Are you really sinching them down on top of your foot? 

As others have stated getting some professional advice might benefit. 

Some more supporting insoles could help. I’ve used Sole for years and I quite like them. I also recommend wool socks even doubling it up with a thinner one first and then the wool on top. Trying to not sinch down the boot above your foot, can cut off circulation and make things very uncomfortable even if it’s in your heel where you’re feeling the pain. 

I’ve gone away from classic work boot style boots to a safety toe hiking boot. Made all the difference. Still incorporates the steel or double steel shank and the composite or steel toe, but with the comfort of a hiker. I’m in my boots all day almost everyday and I find them more comfy than most of my shoes at this point. That being said they are expensive but I never think twice about spending that money. 

Exercising your feet is huge. Tennis ball rolling, stretching your toes, even toe spacers all help to promote better use of your foot as an appendage and not something you just stand on.
[o6u1dpd] (score 1, diepte 1 OP) This helps a lot thank you man. I really appreciate it!
[o6tpbkk] (score 1, diepte 0) I would agree with what a lot of other people say. I wear Red Wing 2412s all the time, I have worn 2416s some times in the past but they’re just a bit harder to find, but I don’t find them uncomfortable at all. I do have custom insoles in them so that might make a difference. But for how heavy duty of a boot they are they don’t feel like it to me at least.
[o6u0jbm] (score 1, diepte 0) I’m not flat footed and had pain due to standing 12 hours a day on concrete. I tried the insoles at Walmart and used their machine for the best insole and none of them worked. So I stopped into redwing store and bought the 4433 and stood on their machine for insoles and due to standing long hours and the arch of my foot the insole they said I needed had a ball in it at the arch. To relieve the pressure of standing so long on the concrete It wasn’t none of the gel ones and It was night and day difference.
[o6u6inu] (score 1, diepte 0) Get yourself some of these arch supports 

https://walkhero.com/collections/orthotic-insoles?utm_source=google&utm_medium=cpc&utm_campaign=17707127900&gad_source=1&gad_campaignid=17707127900&gbraid=0AAAAABb5kdoAj_ErL4WHsnmwTiPo8dqUx&gclid=Cj0KCQiA7-rMBhCFARIsAKnLKtBGcfXGFNHiHYDvBpaWNPvRYDQ8mNz_DGyLWSbmupSxt4aLU_nNE4MaAidXEALw_wcB

As far as boots, my plantar fasciitis hasn’t bothered me since I started wearing these Carolinas. 

https://www.carolinashoe.com/en/internal-hi-met-guard-steel-toe-heavy-duty-work-boot-16054.html?dwvar_16054_color=Dark%20Brown

My feet used to hurt so bad. Good luck man
[o6u6ya0] (score 1, diepte 0) try something with less of a heel to it like a keene utility boot.  
They fit a lot more like a hiking boot or a sneaker than a workboot.  I swear by them.  Or one of the low top work shoes too
[o6u8ty5] (score 1, diepte 0) For less than $100 more, you can get into a Frank’s Patriot.  High arch and built so your body weight is balanced over the arch.  Pictured is my X-Ray wearing a Frank’s high arch boot.  Note these boots have 2 straps at the top.

https://preview.redd.it/l632ievm14lg1.jpeg?width=1320&format=pjpg&auto=webp&s=2a771da2af5d5a77448fd12588da70b6db364deb
[o6u91r1] (score 1, diepte 0) Those timberland pro boondocks are $30-$100 less on Amazon.
[o6uu92h] (score 1, diepte 0) You're in the wrong market, you need to see a doctor.
[o6vh94f] (score 1, diepte 1) Hey bro saw your comment in video games sub, unable to reply there, maybe my browser Glitching, commenting here. I wanted to ask that do you have any unneeded game keys from humble which you don't need? I recently built a pc and was wondering if I can use your spares if you have no use for them. I completely understand if that won't be possible but I thought I'll ask. Thanks!
[o6voffn] (score 1, diepte 0) Try wedge soles.
[o6vogo1] (score 1, diepte 0) Wedge sole, moc toe.
[o6wckwe] (score 1, diepte 0) Maybe you need a flatter sole
[o6wu9ol] (score 1, diepte 0) Try red wing crepe soles, they are great, I used to work as a meter reader and I’d forget my reading boots and only have my Irish Setter Moc Toes to wear, I could easily walk well over 10 miles in them without my feet hurting, I have the gray/silver insoles, they’re tied for the most comfortable boots I’ve ever worn with Carolina AMP USA 6” boots, your insoles and boot soles matter more than most anything else and it looks like having a higher heel than the rest of the sole might be an issue for you like it was for me
[o6x2mti] (score 1, diepte 0) Have you tried wedge soles? They're mint for standing on concrete all day.

Also, it's not just about the boot, its the dogshit insoles they come with. Every time I buy new boots I throw away the insoles that come with them and go get orthotic insoles. The ones I get aren't cushioned or anything, they're rigid and supportive. Dr. Scholls insoles are also complete crap. You don't need cushion, you need support.

I used to get pain going up the back of my legs and in my lower back, swapping to these insoles makes a world of difference.

[https://spenco.ca/products/total-support-original-insole](https://spenco.ca/products/total-support-original-insole)

Those are the exact ones I get, and I've been getting them for over 6 years. 

Didn't read the entire thing before I started typing and I'm not erasing it now... but

If your feet hurt while youre wearing the boots, they're probably too tight. Either width, length, or how tight you lace them. Especially because you said the comfy ones are half size bigger. 

You could also have plantar fasciitis.

Make sure your boots fit properly, you should have room around the sides of the foot as well as in front of the toes and get some proper insoles, not dogshit from a drug store. Dr. Scholls is for cunts who sit in an office.
[o6y8a1w] (score 1, diepte 0) Those Redwing 2414/2412’s do the same to my feet. In D width (normal) the heel to midfoot section is way too skinny and constrictive. Even moving up to 2E, it’s better but still off. It’s something about the last they used to mold the boot.

As a diesel mechanic who’s upright and typically stationary for 8-11hrs per shift; check out Footprint Insoles. I used to use them for skate boarding back in the day, kept them when I picked up the tools. 

I’m the only guy at my shop without some form of foot, back or knee pain. I can still jump down 10-15ft heights off of trucks. My foreman thinks I’m crazy 🤷‍♂️ exercise or working out helps for sure, but these insoles are doing a lot of work for me.
[o6z697x] (score 1, diepte 0) I personally have been a tried and true thorogood guy. Since 2014 and up until the last year or two my feet really started to hurt. I went to redwing, stepped on their pad thing and got my foot sized. I got the Irish setters but there’s an updated version, those with the insoles they offered after doing the pressure pad helped me 100% most comfortable boot and insole I’ve had in my entire life. No break in period, no hurt toes or heels; just comfortable. I got them back in November and they still feel like I’m wearing my vans with the comfort cloud insoles. Maybe a setup like mine would help you.
[o71kqkz] (score 1, diepte 0) So weird you say that. I've been a Timberland guy for a few years now the shoes/hikers were lasting long. Last two years though same thing that is happening to you. My heel is just inflamed from it rubbing or something. Got to find myself a new brand.

Did it cause a bump?
[o7lfyqx] (score 1, diepte 0) I do the 6” boondocks and replace them every 3 - 5 years.
[p0jxtkw] (score 1, diepte 0) If loosening the boots gives you relief, I’d be looking closely at the fit before buying more insoles. An insole takes up extra room, so it can actually make a tight boot worse.

Also give your calves a decent stretch and massage after work. Tight calves reduce your ankle movement and make the heel take more load, especially when you’re standing on concrete all day.

A tight calf will increase the pressure on your heel decrease ankle mobility

=== THREAD 1bbf8of ===
SUBREDDIT: r/WorkBoots
DATUM: 2024-03-10  SCORE: 15  REACTIES: 36
TITEL: Insole question
POST (source_id=post):
Which out of these four would be best? I’ve never used insoles before. Thanks in advance :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ku9hq6m] (score 13, diepte 0) All of dr scholls are trash. I’d try better ones on Amazon. 
I did like the ultra ones though. I couldn’t find them anywhere so I decided to try to the anti fatigue timberland pro ones
[ku9i83r] (score 10, diepte 0) My experience is that none of those are any good.  They might feel better to try on in the store but your back and legs will be just as worked by the end of your shift.

Go to a shoe store and get some Superfeet or a competitor.  They'll cost about $60, come in different arch heights, and have a fairly stiff plastic element under the arch and heel.
[ku9w0xd] (score 7, diepte 1) i put timberland pro insoles in every pair of boots i get no matter what boots they are. simply unmatched in my experience
[ku8vrib] (score 6, diepte 0) What Boot? What are you using them for? Do they fit well or what’s your issue? Are they too big, do you have high arches? Do you have flat feet? Are you after cushion or stability and support? Are you big, little, fat skinny. 

Without a synopsis Just pick one. They’re cheap.
[ku8xdrd] (score 3, diepte 1 OP) Some Ariat carbon toe boots. I work in a bottle cop factory and I’m standing on concrete floors all day long
[ku8zxri] (score 3, diepte 0) You could also ask if they’ll provide you with an anti fatigue mat to stand on
[ku8xs7r] (score 2, diepte 2) I might try that gel for just standing and looking for comfort
[ku9fh3d] (score 2, diepte 0) In my opinion, I would buy one today. Then test it out for a day or two, maybe a week. If it doesn’t work then buy a different pair/ brand. And repeat the process until you find one you like and works for you. 

Best thing is they are cheap and really do help. 

If I were you I’d do the one on the far right called energizing comfort, first. 

Hope this helps.
[kudcdwp] (score 2, diepte 2) If you actually read my comment I did say that I thought the ultra ones were the better ones and the dr scholls are trash. And just recommended they look at other ones I personally think are better. Which based on the other comments, people think so as well. 
Thanks for the comment though!
[ku9p89q] (score 2, diepte 2) Yeah for 2 weeks it'll be like a cloud then it's flat as hell.
[ku9m3r2] (score 2, diepte 0) IMO avoid all of those, specifically any that utilize gel for comfort. Seems like a marketing tactic to me (“gel means comfort, right?”). Gel just compresses and has you sliding around. If any of this are foam, you can go with that one and be alright.

I would suggest checking out PowerStep. They are available on Amazon. While they are a bit more expensive than Dr. Scholl’s, I’ve also had them longer than I’ve had DS insoles. Usually get about 6-9 months of heavy, daily wear before I need to pick up a new set.

Check out PowerStep Maxx. I’ve loved mine and they were Podiatrist recommended.
[ku9mcfk] (score 2, diepte 0) Oh god I wish the insole industry wasn’t so hit or miss. Sometimes it’s the boot but man even $65 super feet insoles  mess my feet up on comfy boots.
[ku9tc1w] (score 2, diepte 0) Ive used a couple of the dr scholls and found the heavy duty work was most comfortable for me, im 5'10 220lbs. 

That said though, as someone else said there are better options. Timberland anti fatigue sole is really good, but my favorite were the Georgia boot AMP insoles - similar but kinda different. I would strongly suggest one of these over the dr scholls if have the couple extra bucksas a note, i dont wear timberlands or georgia boots, but those insoles are comefy
[kuaxrk9] (score 2, diepte 0) My best advice isn’t on brand, but pending what you do for work opt for an insole that can support your weight +50/100 pounds more than you do. That way when you’re carrying around whatever at work the insoles don’t take near as much of a beating and still provide adequate support while carrying out duty’s at work!
[kuayk51] (score 2, diepte 1 OP) I never thought about us carrying something heavy would damage the insoles in our boots 🤔Probably common since but that’s pretty interesting. Thank you for the advice, brother. 🙏
[kucc3fa] (score 2, diepte 0) Dr. Scholls always seemed to let me down after a few days… I’m going on a month now in my Timberland Pros I got off of Amazon!
[kudeq9m] (score 1, diepte 2) I'd get Timberland Premium boots w/ anti fatigue insoles.  Premium is for the footbed.

You can get anti fatigue insoles from Timberland....it's super fat though.

Or you should get the foam wedge outsoles....those are for concrete....."Irish setter wingshoooter" has steel toes.

SHOULDA GOT BOOTS KNOWN FOR COMFORTABILITY....

I like Doc Martens insoles, in doc martens...or I use that "Dr. Scholl's Work Gel" in some Docs.
[ku8zm50] (score 1, diepte 0) I’ve had good luck with the ultra work. Feet are unique to everyone. It ultimately depends on what you’re struggling with. I have heel discomfort and like a little arch support.
[kuiu3hy] (score 1, diepte 1) I’m a jam if no mat is immediately available I put down two flattened cardboard boxes to stand on.
[kumn5y9] (score 1, diepte 2) Resourceful
[ku9ah80] (score 1, diepte 0) I use the ultra works, they’re good for me
[ku9br2a] (score 1, diepte 0) I ended up with FP insoles (insta ads dropping bowling balls on insoles) and tried them out. They’re the only insoles I’ve ever bought and actually kept. Made out of similar materials used in my motorcycle armor.
[ku9fp8h] (score 1, diepte 1) bought a pair of FP insoles and I like em a lot. Use em in my hiking boot but would love another pair to put in my work boots.
[ku9w6a9] (score 1, diepte 2) Used them all last week. Definitely agree
[kubbk1m] (score 1, diepte 2) Rocky also makes awesome insoles, I put them in all my boots as well haha just some thick tapered rubber
[kuc1lct] (score 1, diepte 1) They didn’t ask that though. They asked about those 4 specifically.
[ku9io5d] (score 1, diepte 1) ^^^
[ku9ijev] (score 1, diepte 0) ^^^
[ku9ktb2] (score 1, diepte 0) Best dr scholls insoles are the plantar fascitis (don't know if I spelled that right). Rest are junk.
[ku9n05i] (score 1, diepte 1) Unless you are over 220 pounds, then this last like 2 weeks. A great 2 weeks though
[ku9nx7m] (score 1, diepte 0) Power step in soles if available or the Spenco brand is good.  Best to try them first with the boots just in case they're tight by the toe box.
[ku9p2on] (score 1, diepte 0) I go to Red Wing and buy the insoles they recommend after stepping on their machine and answering their questions. 

Their insoles cost about 40 to 50 bucks.

Also there is a trick for insoles.  

Take the insoles that come with the boots out and keep them.

Put the new insoles in the boots and wear like normal.

When your feet hurt after a few weeks or months. Put the insoles that came with the boots ON TOP of the insoles you bought.  

Doubling up the insoles.
[kuxb0s6] (score 1, diepte 1) I always double my insoles after a while. Yea i thought it helps too. My feet always hurt. I bought the orthofeet facilititus granite black. They are worse than my old boots! My thorogoods. Been wearing them another year. I gotta swap again though. My feet always hurt and my back hurts when im not on my feet. Either stool or stand. Both are horrible for you. Ive been getting up every like 20 minutes just because everything just hurts after a while.
Be nice if i had an office job but no. I get a stool or stand or wonder around. One of the worst parts of my job and really kills me.
I lost 20 lbs from 8 months ago though and i know that helped, and after excersized, now i have something else to blame....
Ahhh.... but it still hurts...
And 3 weeks ago i had to go on vacation to cancún. Man i was so pissed. I didnt have time to work out at all then.
I just want to work and workout.
I have sitting on stools. Its an insult. And my manager swapped out the stool top for one that was worse and 5 times flatter than the 4. Year old top that was on it!!!!!!!!
Im so pissed.
And he took a mower seat and mounted it to his stool he doesn't care what stool top we got.

Just gotta keep moving my feet.
Standing or sitting hurts too much and i already know it.
I hate my job and and thats one of the top 3 reasons every dam day.

I need to just keep buying boots just sink thousands of dollars in.
Who cares.
Its just money.
1 might help. But those orthofeet shoes sucked so bad....
[kuac9qo] (score 1, diepte 0) Superfeet is the way to go
[kualgsf] (score 1, diepte 0) Super feet or powerstep. My work offers free insoles through protalus, they are on par with super feet and powerstep.
[kub3rh2] (score 1, diepte 2) Anything to help an another out, I learned it from my grandpa!
[kuc1kc3] (score 1, diepte 0) The question is which is the best OUT OF THESE 4. 

People! This person didn’t ask anything else!!! 


I’ve used all 3 dr sholls and IMO for my feet, weight, and boots, the heavy duty one was 👍🏽 💯
[kuxb9cq] (score 1, diepte 1) True but if theres better options out there, your point is invälid you invàlīd.
[lmgieee] (score 1, diepte 1) Hey im thinking about the Timberland Pros  
Is it worth it? I need it for my military boots.
[nz6mg5f] (score 1, diepte 1) The Generic Dr Scholl's aren't that great because they are usually made to do everything to an ok level.  The ones that are suggested by their measurement stations are actually pretty good (granted you can find one of the stations).  Without the stations you really need to know what you are looking for to get the one that will do the best for you.
[kuciuuu] (score 1, diepte 0) Superfeet on Amazon
[kucnwyx] (score 1, diepte 0) Of those I have used the Heavy Duty and they were OK. It really depends on what your foot issue is. People trash Dr Scholl's but for my feet, remember here I am saying for my feet, they are better than many of the hyped insoles, particularly Superfeet.
[kudu5g3] (score 1, diepte 0) Just chiming in here, I have had the Heavy Duty insoles in my Keen hiking shoes that I wear a lot for about 4 years, They work great, I am 6'1" and 260lb.

I just got a new pair a Thorogood boots, and am using the Work insoles in them and work well so far, none of the stores I have looked at carried the Ultra Work ones.

I did try the Timberland Pro Anti-Fatigue insoles, but had to not use them because they were too thick for the Thorogoods.
[kued55m] (score 1, diepte 0) Agree with other that dr. scholls are trash.  I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact.
[kuxbmuj] (score 1, diepte 1) That probably means they compress into hard rock and don't bounce back, but cork is a cool material.
I wanna buy some now.
[kv1sret] (score 1, diepte 2) yea it's awesome!! kind of like birkenstocks.
[kuis96z] (score 1, diepte 0) The ultra work have worked pretty well for me in the past
[kuot9q0] (score 1, diepte 0) Honestly I wouldn’t recommend any of them I would recommend ordering a pair of keen insoles they have some to match your arches too I’ve found that the k20 are best for my flat feet
[kuqwyic] (score 1, diepte 0) Get real insoles. Those are just cushion with no support, and they'll offer no lasting benefits. Get Superfeet, Cadence, Currex, Tread Labs, Powerstep, or SOLE Performance.
[kuwnw4h] (score 1, diepte 0) I had back issues for a long time..standing on the back of a paver and laboring on a paving crew for 25+ years. I got a custom pair of orthotics and put them in my boots and my back pain was gone. Don’t waste your time or money with these…just do it right.
[kux8nws] (score 1, diepte 0) The hard ass yellow hard ones are shit. Idk wtf they were thinking when they made em. Wtf.
[lei0d8i] (score 1, diepte 0) It's already been said, but none of these. I've just gotten done wearing seven different pairs of super feet. They are definitely a far superior quality product compared to Dr Scholl's. As mentioned by somebody else, these cost about 50 to $60 on Amazon, but the money is well worth it.
[ltzb5te] (score 1, diepte 0) Carbon fiber insoles can protect our arches and resist fatigue. Whether it is sports or walking, it can play a good effect.
[me950ni] (score 1, diepte 0) Well, Usually, superfeet OTC insoles might just work for most people. which is around 50? An expensive insoles really make a difference in your life
[muet04r] (score 1, diepte 0) Dr scholl is good at this price level. But I prefer something with stiff arch support like superfeet or powerstep, which cost $60, but working much better for me
[n9bhw1y] (score 1, diepte 0) Go on Amazon a look up the MOVE insoles , look for all day comfort. IMO they’re better than the timberland fcx insole because they’re more plush on your feet. I wore the timberland ones for at least 2 years before I found out about these Move insoles
[nz6p20g] (score 1, diepte 0) People keep acting like the brand matters.  It doesn't.  What matters is if the inserts are designed to work best for what your feet/shoes combo are lacking.  If know what you are needing the Dr. Scholls will do as good as anything else.

That said, as others have stated, the ones pictured are really just for cushion, not for giving the support someone might need.  To know what kind of support a person would need, then some measurements would need to be taken.  Kind of like what is done at the Dr. Scholls stations at various stores.  It also doesn't hurt to do measurements multiple times and to repeat them every few years as your needs could change.

=== THREAD i43fm0 ===
SUBREDDIT: r/nursing
DATUM: 2020-08-05  SCORE: 1960  REACTIES: 36
TITEL: After months in Camp Covid, feeling like I'm wearing trash bags on my feet, I decided it was time to up my shoe-cover game.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g0fu4v2] (score 138, diepte 0) Very impressive.
[g0fyhyw] (score 120, diepte 1 OP) To the best of my knowledge, you've been told correctly. I've never seen any studies that support them as effective from the standpoint of reducing pathogen transmission. 

From the standpoint of "keeping your kicks so fresh and so clean clean" tho, they are a very valuable!

HAPPY CAKE DAY!! 🎂
[g0g943k] (score 88, diepte 0) Covid All-Stars
[g0fupms] (score 84, diepte 1 OP) Fun seeing what a little bit of tape and a sharpie can do!
[g0fvqfp] (score 78, diepte 0) You still get shoe covers?

We have been told that there is no evidenced-based indication for shoe covers necessity, per IP & C. 

But that is cute.
[g0fzhzp] (score 42, diepte 0) I just have shoes specific for work and leave it at work
[g0gyzyy] (score 32, diepte 3 OP) 7th day in a row with a very stable VV ECMO. There a LOT of thumb twiddling haha.
[g0guwsp] (score 31, diepte 1 OP) Lol!! You comment just [inspired me to make this](http://imgur.com/a/Pn1dsZn) for the next pair 😆
[g0g3ouh] (score 29, diepte 2) Thanks! Certainly surprises you every year when cake day comes! It's like another birthday, but different!  :)

The thing I like most about the footies is they make creeping into patient rooms in the middle of the night so much easier and q***ter.
[g0gwmfu] (score 20, diepte 2) And some time on your hands lol
[g0g4hc1] (score 15, diepte 0) Do a kick flip
[g0hskni] (score 14, diepte 3) > q***ter.

Thanks from all the nurses working today for not using the forbidden word.
[g0hbzzb] (score 13, diepte 2) That's impressive. Throw that on Etsy and you'll make a couple bucks. I'd rock them around the unit🤘😎
[g0gehvf] (score 12, diepte 4) You have disinfectant trays?
[g0fucuq] (score 11, diepte 0) Those are awesome!
[g0h75ed] (score 10, diepte 4) Just sitting and spinning I see lol. We’ve turned into a renal ICU and I’ve sat on 2 different CRRTs just to withdraw care.
[g0gcvq6] (score 10, diepte 3) Happy Cake Day! (Insert Emogi Here). I feel like the plastic ones provided to us by our facility only make it harder to sneak since they crinkle with each step. Also I've nearly slipped with them on a handful of times. Since we have trays with disinfectant to step on before and after leaving the unit and building, I don't see the point to the booties.. expecially since by the end of the shift they have holes in them from wearing em for hours on end.
[g0ge7lx] (score 10, diepte 0) that's pretty cool, you should post this over on r/sneakers
[g0gmb3p] (score 9, diepte 1) We are flat out not allowed to wear them at all, even if we buy our own... but I can't remember why now...
[g0grbxg] (score 9, diepte 2) Slip/trip hazard is what I've heard. I understand that if it's not hospital approved or trash bags but I don't see the harm if you use proper ppe and doff when leaving the unit
[g0fuq3x] (score 8, diepte 1 OP) Thanks 😊
[g0hrwf4] (score 8, diepte 5) They have maintenance take the winter floor mats and fill them with disinfectant. We walk though them, and onto drying mats with towels on top of them to clean our shoes. As the liquid gets low or towels soaked, they get filled/swapped. This is when we walk into the building and when we leave a quarentine area.

https://smile.amazon.com/dp/B0084XWGB6/ref=cm_sw_r_cp_apa_i_fTYkFbHTBK4M7
[g0fzl9u] (score 7, diepte 0) This is fucking dope
[g0h9yip] (score 7, diepte 0) I was gonna say, I want those! Then I looked closer.
[g0huemq] (score 6, diepte 4) I have found I have avoided using it in everyday life!

Even though it's not evidence based practice, the habit is soothing and does not do harm.  :)
[g0hfqtd] (score 5, diepte 3) Lmao yes
[g0hd2z3] (score 5, diepte 1 OP) Story of my life 😂
[g0gmn5l] (score 4, diepte 1) Same....here in Aus we were never asked/allocated shoe covers.
[g0hwajy] (score 4, diepte 1) My hospital sent out a memo to my floor (which is covid) that said this as well. It smells like the same bullshit reasoning that they used when they wouldn’t give us N95’s for three months straight.
[g0hbohy] (score 4, diepte 0) Cute! Love it.
[g0hs7xg] (score 3, diepte 6) Thanks for explaining!
[g0hfusl] (score 3, diepte 1) My dept had them before thankfully, but the nice ones are now trash bags
[g0hsiw6] (score 3, diepte 2) At huddle the other day, they announced that our new shoe covers were going to be essentially plastic bags until the standard blue mesh ones are back in stock (and strongly encouraged everyone who doesn't already a have hospital specific pair to get one).
[g0hs071] (score 2, diepte 0) Amazing
[g0mmgxf] (score 2, diepte 0) You ducking genius I love you
[g0mvwzn] (score 2, diepte 1 OP) You wanna know something? I freakin love you too!

