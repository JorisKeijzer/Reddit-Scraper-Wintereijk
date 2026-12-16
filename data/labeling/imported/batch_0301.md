# Label-batch batch_0301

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
Schrijf het resultaat naar `batch_0301.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: b7lpni, ist6zy, r3ci8d, 1fkim8c, 5221h3, p38u52).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD b7lpni ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2019-03-31  SCORE: 11  REACTIES: 41
TITEL: Most comfortable shoes for someone with fibromyalgia
POST (source_id=post):
Hi,

I'm looking for super comfy, bouncy, soft but firm sneakers. I have fibromyalgia, rheumatoid arthritis and I'm hypermobile. My ankles and knees hurt really fast and I can't stand still long without pain or getting nauseous. I think I need better shoes for walking because now my ankles and knees hurt a lot, hopefully with better shoes it takes longer. I'm also only 21 and when you Google for comfy sneakers when you're in chronic pain you only get shoes that are intented for older people. Not shoes that I would like to wear. Hopefully someone here can help me.

Thanks in advance!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ejspf3h] (score 14, diepte 0) Try Skechers. Super lightweight & memory foam to walk on. I have Fibro & OA & I love them.
[ejsr8zq] (score 9, diepte 0) Asics.  I have severe foot issues and on my feet all day at work. These are the only ones I've found that I can wear for two-three months. They have the best arch support and a cushy heel.  Also they have a removable insole if you need to add orthotics or want to change the insole to make them last a bit longer. Yes they cost a little more, but usually one can find them on sale closer to $50 usd. After years of struggling,  these are the only shoes I'll buy!! I wish you the best finding a comfortable shoe that works for you.  I've found out that it's worth it in the long run to pay more for shoes. There is a specialty shoe store about an hour from me that I've heard a lot of good things about from people with foot issues and plan to try them next.
[ejstyex] (score 6, diepte 1) Asics are great shoes!
[ejsnaqq] (score 5, diepte 0) Try on a pair of Merrell shoes. I've bought and used several hiking versions. I have fibro and spinal arthritis. They carry also casual shoes but those I have not used yet.
[ejst222] (score 4, diepte 0) Also, if you have problems with plantar fasciitis, getting some sport supports you can wear underneath your shoes can help a lot! I might also recommend finding some soft insoles and heel padding’s that you can get at boots and other drug stores that can help make your shoes more comfy!
[ejsptw9] (score 3, diepte 1) I have a pair for the gym.  They're awesome.  The design is absolutely hideous on the pair I have but they felt so good when I put then on that I had to get them.
[ejsucb1] (score 3, diepte 1) I wear these at work- very comfortable and last longer than other memory foam sneakers I've had
[ejspww9] (score 3, diepte 0) I am a Bob's fan.  Also Clark's makes some comfy shoes, it takes some searching to find a cute pair.  I love my cloudstepper boots from Clark.  For sandals I go with Sanuk.  Their sandals are made from the same stuff as yoga mats.
[ejsuokt] (score 3, diepte 0) It kind of depends on your foot type. I have high arches and am in love wit Hoka One One Bondi's. They are one of the cushiest shoes on the market. They were recommended to me by my ortho after having foot pain the last year. If you have lower arches they have a few other models on their website. Try this fit finder and select the highest level of cushion. [https://www.roadrunnersports.com/rrs/product/shoe-dog.jsp](https://www.roadrunnersports.com/rrs/product/shoe-dog.jsp)
[ejsxrv5] (score 3, diepte 0) I found that hiking shoes, real ones, are excellent. They are literally made to be walked in all day. Try Keen or Merrel. They aren't cheap, but they helped me a lot.
[ejt5jvg] (score 3, diepte 0) I really love wearing Sanuks and Nikes, but what really makes a difference for so many leg and foot and ankle issues for me are compression socks and stockings. I highly recommend doing some research on Amazon as they vary by size and style and budget. I think they could help you immensely.
[ejt5n54] (score 3, diepte 0) I like any shoes by Born, Vionic, and the Adidas cloudfoam. I also have fibromyalgia, RA, and some hypermobility. So I really hope some of these work for you as well! I had to get rid of the rest of my shoes due to foot pain (even the ones that “should” be comfortable).
[ejt4dg0] (score 2, diepte 1) just bought my first merrell sandal. they are great!
[ejt191c] (score 2, diepte 1) Skechers Flex Appeal 2.0 have been fantastic for me too. But I must mention that there are serious quality consistency issues with them so I am careful now to try them at home for an hour before wearing them outside in case I need to return a pair. 

I also wear a specific insole in any shoe, this helped me to stop having hip pain. [This insole](https://www.amazon.com/dp/B002Y4947U/ref=cm_sw_r_cp_apa_i_Z9mOCbHRDPY2M) really changed my life, not exaggerating. I am able to walk around so much more comfortably. It's rigid and lasts me for over 1.5 years. It's very obvious when it wears out, I am in a lot of pain again. I plop it right on top of the memory foam insert of the skechers, some other shoes I take the insole out, depending on the amount of room inside the shoe. I also have high arches, so I stick down [this heel liner](https://www.cvs.com/shop/cvs-health-heel-liners-for-all-shoes-prodid-102294?skuid=102294) in the arch area of the shoe (not what it was designed for, but it works) and then put the blue Birkenstock insole on top. Kind of a complex system, but hey I'm walking a lot more.
[ejsszcr] (score 2, diepte 0) I have some sketchers I got on sale at costco and they’re the comfiest thing! Easy to slip on and off, comfy, has a soft sole, stretchy so even if your feet swell they don’t get tight! Really good shoes! Full priced they can be pricy, but I say more than worth it!
[ejstauk] (score 2, diepte 0) Oh and if your having troubles with your ankles, you might benefit from shoes with ankle supports, so boot like structures and stuff! The downside is they’re more difficult to get on and off, but they can help support your legs a bit and ease ankle and calf pain. If you get bad calf pain, it might be worth getting some boots with firm ankle supports to see if that resolves the problem :)
[ejsuy8r] (score 2, diepte 0) Brooks
[ejsvsxd] (score 2, diepte 0) I’ve found that if my shoes are too squishy it causes more pain as there’s no support. I also get pain if there’s no give at all (Danskos), so for me the best bet is a mid-level support like Brooks. I’d recommend going in to a running store and having a fitting, if you can. This way you find a shoe that is comfortable, supportive, and pain-free.
[ejt30mc] (score 2, diepte 0) I went to a running store after my DPT wrote me an Rx for shoes (didn’t have to pay tax). I tried Brooks, Asics, and New Balance. Ultimately I ended up with the NB due to over pronation. But I love the looks of all of them. I’m like you - I’m not quite ready to sport the Velcro shoes yet!
[ejt477w] (score 2, diepte 0) all great suggestions, ive worn almost all of these. my tip is, buy new shoes frequently. its unfortunately expensive but those of us with FM just dont have the luxury of wearing down shoes like most people can. if you can afford it, get a fitting from a specialty store. more cost up front but then you can buy tailored to you. best of luck to everyone!!
[ejtk1r8] (score 2, diepte 0) I have had the most comfort with Skechers, a couple dif memory foam versions. Go to their website so you can see ALL the designs...if you hunt, you can find cute ones. Right now I have a pair of Dr. Scholls with memory foam that are almost as good and I get compliments on them all the time. Essentially, I've found that memory foam is the most important feature (for me at least).

For shoes other than sneakers or sandals, I get a size slightly larger and put in some good insoles...this is the best solution I've found to not having to compromise on young, trendy styles. I suppose you could also do this with sneakers if needed.
[ejtrekh] (score 2, diepte 0) New Balance.
[ejsplto] (score 1, diepte 0) I find Vans really comfy and they do so many cute designs! I have Toy Story ones!
[ejv5ykf] (score 1, diepte 2 OP) Thanks! I Will try asics
[ejv6110] (score 1, diepte 1 OP) Thanks! What are sport support?
[ejv6e0t] (score 1, diepte 2) So basically, they’re meant for sport injuries, but they’re pretty good for people with Hyper mobility, Fibro and other stuff too! They’re usually designed for joints, so the knee, elbow or ankle. Due to their compression, I find them helpful with some pain flares myself, but they are also good for the added support. You can wear ankle/foot supports under your shoes and socks for instance, and you might find it helps with pain and stability, and makes your shoes just a bit more comfy :) I got mine from Boots for around £12-14, but feel free to shop around for something cheaper just to try it out and see if it’s helpful :)
[ejsx7gq] (score 1, diepte 0) I tend to use boots or hi top converses. They provide a bit of ankle support, if i use an ankle wrap they cover it, and they look pretty cute.
[ejt1sxz] (score 1, diepte 0) Oahu shoes and sneakers are qorth their weight in gold for pain relief.
[ejt32ux] (score 1, diepte 0) I have Fibromyalgia, Psoriatic Arthritis and Plantar Faciitis and heel spurs. I wear Ryka sneakers with custom orthotics. The orthotics alleviate pain in my feet and help give them support. 

Ryka sneakers are made for women (this is from their website: "A complete footwear solution customized to fit the shape of a woman’s foot perfectly--with a narrower heel, roomier forefoot, increased instep volume and a more secure footbed"). 

They are comfortable as soon as you put them on and since they are lightweight, they don't wear you out by just moving in them. I can wear them for hours and they have never given me blisters. They are the same price as a pair of skechers. I am on my fifth pair and couldn't be happier.
[ejv63kr] (score 1, diepte 1 OP) Thanks, I was looking into compression braces for my knees and ankles earlier but haven't bought anything yet
[ejv65em] (score 1, diepte 1 OP) Thanks! I heard great things about adidas, the ultraboost ones. I Will try them
[ejt5nvh] (score 1, diepte 0) I have some nike running shoes which are great, not that it needs to be nike or anything.
[ejtjy8y] (score 1, diepte 0) I've tried on so many shoes in the quest for the right pair. (If you're in the US, Zappos is your friend.) Currently I wear Brooks walking sneakers and put Orthaheel insoles in them and they're okay but still not perfect (or pretty, though they're not terrible either). I find shoes with very good arch support suit me best in preventing joint and back pain, but you may need something different.
[ejurch3] (score 1, diepte 1) Yes. Skechers. I’ve recently started wearing them and I think they’re great!  The name of the model I like the best is Summits - Light Dreaming. You can find it on their website. They’re stretchy and were just a little tight at first, but they loosened up really quickly. I definitely would recommend them to someone with chronic pain or even if someone just had foot problems.
[ejv6842] (score 1, diepte 1 OP) I used to have memory foam insoles, the weer very nice but got flat very fast, maybe I can find sneakers with memory foam insoles (I really don't like skechers etc) or New maybe thicker memory foam insoles. Thanks!
[ejto8zr] (score 1, diepte 0) Try silicon insoles. They may help
[ejv1r2r] (score 1, diepte 1 OP) Thank you, I Will! For the shoes that I already have. Are there special ones or do I have to look for just a silicon insole.
[el8vp85] (score 1, diepte 2) I just found out there are socks with silicon gel on the inside to cushion the soles better than insoles. Check them out.
[ek9jmbm] (score 1, diepte 0) Danskos. Stiff but really supportive
[ekq1izs] (score 1, diepte 0) Keen, Vionic, Naot, Asics. I love my Birkenstocks too.
[ejsn7i4] (score -1, diepte 0) Think best shoes are when u tried them on and be comfortable in them. Not sure googling can give comfy shoes.

=== THREAD ist6zy ===
SUBREDDIT: r/electricians
DATUM: 2020-09-14  SCORE: 22  REACTIES: 40
TITEL: When the old PM ordered the wrong wire type and you've pulled in 50k feet already on the job.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g5a34rp] (score 28, diepte 0) POOR PLANNING PAYS FOR PENSIONS
[g5a6zwk] (score 15, diepte 0) Nine fucking miles of the wrong wire....

What was it supposed to be RHW?
[g5aft3c] (score 15, diepte 1) That's the kind of fuck up that would put a lot of companies under...
[g5aa1vk] (score 12, diepte 1 OP) XHHW. And its THHN...
[g5a6dz8] (score 8, diepte 0) Get the fuck out of here!!??!? Lol why? picture or video of y’all getting it out?
[g5aaelk] (score 8, diepte 1 OP) Actually yes the guy was fired over a year ago and the wire has been sitting at the shop ready to go. It's also my foreman and PMs fault for not verifying, but they assumed what was ordered was right since the size was right.
[g5acdsz] (score 6, diepte 3 OP) My company makes us turn in all scrap wire unfortunately. Other companies I've worked for the PM will let the guys split it on smaller jobs as long as they get a good cut of it. In this situation though... I'd get back every penny I could as a contractor.
[g5bn2ei] (score 5, diepte 3 OP) Ehem.... the engineer....🤫
[g5a9tc3] (score 4, diepte 1 OP) I might be able to get a better pic tomorrow but I won't be taking a video of the pulls I'd get my ass chewed. There are 6 3x3 boxes on the exterior of the building that we will be pulling through with a sheave and line truck. Basically the same way we had to pull it in but it'll be cut at the boxes.
[g5bgvfv] (score 4, diepte 2) Who caught it? I didn't think electrical contractors knew what XHHW was 😁
[g5a88vf] (score 4, diepte 0) “Old PM?” Are you saying they don’t work there anymore/s
[g5afbof] (score 4, diepte 0) Wow. That's a paddlin.
[g5ab89z] (score 3, diepte 2) Hopefully their will be some souvenirs to take home, but in this kind of situation probably not
[g5a75ik] (score 3, diepte 0) Oofa doofa. What did you get, and what was the spec?
[g5aa69s] (score 3, diepte 1 OP) Got THHN spec is XHHW.
[g5aqihz] (score 3, diepte 0) I was curious why they would specify one vs the other and I found this little explanation    

https://www.multicominc.com/training/technical-resources/thhn-vs-xhhw-difference/
[g5at5de] (score 3, diepte 1) And I learned that RHW and XHHW are not the same thing.  I thought those were dual listings for the same type of cable.

I'll have to look at what we pull for our low voltage distribution.  THHN is forbidden because the insulation is too easily damaged.  I'm betting it's actually XHHW-2.
[g5b19l6] (score 3, diepte 3) Alright, turns out we use RHW with XLPE insulation.

Best as I can tell it literally is the same shit as XHHW, except 30% thicker insulation, which may explain why we don't see the same damage y'all have.

I know we gotta be careful not to half hitch pulls because the insulation slides on the copper in a way that doesn't happen with THHN.
[g5bac35] (score 3, diepte 0) Goddamn shithawks. Cheers, bud!
[g5bf5ta] (score 3, diepte 1) They’re comin for us randers!
[g5a2eiy] (score 2, diepte 0) 🤦‍♀️
[g5fsg7o] (score 2, diepte 4) Is he dead? I didn't know engineers had the cajones to actually call out a screw up that major.
I always thought if I called something out like this that I'd get strung up with some #12 to a stick of 1" rigid while the electrical contractor smeared mud all over my clean boots right in front of my face. 😳
[g5atv4f] (score 2, diepte 2) Yikes. I haven't seen XHHW that big before.
[g5au6cn] (score 2, diepte 3 OP) Me either but I've only been in 3 years. Biggest on this job is 500 but there's a lot of it.
[g5axm9d] (score 2, diepte 2 OP) Maybe it's just the cable supplier because the XHHW-2 we have pulled in is softer than the THHN we are pulling out right now. You look at it the wrong way and it damages the insulation.
[g5b1lrn] (score 2, diepte 4 OP) If only man. This stuff is super soft. At this point I'd rather have them pull in DLO with a shit ton of lube lol. And we're constantly lubing the cables already.
[g5bxxob] (score 2, diepte 5) That stuff is nasty to pull. Gotta have a layer of soap completely surrounding each conductor and it still sucks
[g5bzkvx] (score 2, diepte 2) Bo-bandy
[g5cr6l3] (score 2, diepte 0) \*cries in bankruptcy\*
[g5cmgit] (score 1, diepte 6) My understanding as well. Modern RHW and XHHW are both XLPE insulation.  but RHW is much thicker(and I believe rates for direct burry).  I’ve noticed the thicker RHW is a lot more durable then XHHW that will skin on any sort of edge.
[g5fg7ue] (score 1, diepte 4) XHHW is chemical and ozone resistant
[g5baabj] (score 1, diepte 0) I usually only see xhhw in hospital OR rooms. If I remember correctly the NEC requires brown and orange xhhw conductors for the circuits off the ungrounded/ isolated xfmr.
[g5bbbjr] (score 1, diepte 1 OP) Correct. The last job I was on that was what we pulled for branch circuits connected to the isolated transformers for each OR room. But to my understanding wastewater treatment facilities require this as a wiring method as well. No code reference this is just what I've heard and it's true to these job specs.
[g5fgdx2] (score 1, diepte 2) XHHW is chemical and ozone resistant, they probably use ozone as a disinfectant/odor neutralizer
[g5bjx8w] (score 1, diepte 0) What size is it?
[g5bmtk9] (score 1, diepte 1 OP) 500 kcmil
[g5bxxxd] (score 1, diepte 0) Damn ive fucked shit up before but never this bad.How do you not catch that before ordering what sounds like a million dollars in material? if i owned the company i would def have some kind of system in place to double or triple check any large material order.
[g5bzp5w] (score 1, diepte 0) GENTLEMEN! There is a solution here none of are seeing....*shoots self in the head*
[g5c0gox] (score 1, diepte 0) This is horrific.
[g5dvke6] (score 1, diepte 0) "old" PM. Yeh, he knew.

=== THREAD r3ci8d ===
SUBREDDIT: r/electricians
DATUM: 2021-11-27  SCORE: 218  REACTIES: 40
TITEL: Went to the Biltmore estate in NC last weekend for a short honeymoon. If you haven't heard of it you need to look it up. Completed in 1895, 175,000 sq. feet! Saw this beauty and had to get a shot of it. These push button switches were all over the house.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hm9s6w3] (score 26, diepte 0) You get a look at that original pool table? My mom loves that place it's real nice when I get to take her
[hm9upap] (score 21, diepte 0) It's extremely cool to see. Just wish it didn't cost 75 dollars just to get in the door
[hm9w03b] (score 15, diepte 1 OP) Oh my God yes! The fixture hanging over it was like 12 feet tall!
[hma1n2s] (score 15, diepte 0) You can still buy push button switches and as someone who grew up with them they're not all they're cracked up to be. Instead of a switch being something you can casually flick you need to stand right next to it and really give it the business with your finger.

Possible the plates are super heavy but more like they are just thin brass sheets that were formed into that shape. The switches weren't designed to have a 1/4" thick plate on top, they were designed for a thin sheet like any switch cover.
[hm9vtdu] (score 14, diepte 1 OP) Damn you got a deal! We had to pay a buck twenty each!
[hm9pcvf] (score 13, diepte 0) Cool. I wonder what maintenance in [a place like that](https://www.biltmore.com/) would be like haha. Also, congrats!
[hm9z5mz] (score 11, diepte 2) $120 for just a tour?!?!? That's almost as much as a day pass to Disneyland.
[hmab3in] (score 11, diepte 0) Here's a good article about the place and a writeup on its electrical system

[https://magazine.ieee-pes.org/january-february-2012/ashevilles-biltmore-estate/](https://magazine.ieee-pes.org/january-february-2012/ashevilles-biltmore-estate/)
[hma71ja] (score 10, diepte 6) They used to put castles on steep hills to make them hard to get into.  Now they just charge steep prices.
[hm9wjwi] (score 9, diepte 1 OP) Thanks! Honestly I was wondering the same thing. The audio tour did say that eventually it got too expensive to run and maintain which is why they opened it to the public.
[hma1wnm] (score 9, diepte 2) Well, the Commodore died of appendicitis. His widow and daughter couldn’t keep it up. It wasn’t that it got more expensive just the income quit incoming. 
That place is really neat. I think all the electrical was after completion too
[hma2017] (score 9, diepte 3) And it’s not a tour. It’s in the door, walk around as you please
[hma4if5] (score 8, diepte 4) I can see it perfectly fine from the outside for that price. When I go to Ireland, I pay $75 and get unlimited access to nearly everything for 2 weeks. Historic houses, castles, etc. $120 for just access to a house seems way way too expensive.
[hm9smxd] (score 7, diepte 0) Those switch plates would survive the apocalypse, goddamn things must weight 10 pounds.
[hma7wqp] (score 7, diepte 1) My grandmother's house in NY from the early 1900s had these switches as well.  I recall how freaking noisy they were.  CHACK CHACK.  Trying to be quiet at night or in the morning meant not touching them.
[hm9xejx] (score 6, diepte 2) Holy shit lol they're making up for lost covid time I guess
[hma4sql] (score 6, diepte 5) House is misleading. This is a castle. You can spend all day there. It’s a little steep but I think it’s worth it
[hma1sls] (score 6, diepte 0) They had a maintenance door under the stairs open when I was there, and a small electrical panel in there was open. I couldn't get close enough to get a good pic. I was thinking about posting one but all I got was a blurry zoomed picture.

If they gave guided backstage PEM tours, I'd be all over that.

btw how bad did you want to fix those screws?
[hmac3dg] (score 3, diepte 7) To be fair this is on about 8000 acres so it's a little bit difficult to get to look
[hma05af] (score 3, diepte 0) I've actually worked on a lighting system like this. It was just in an old house though. Super cool.
[hmadm7z] (score 3, diepte 1 OP) I did a troubleshoot at a beautiful restored house from the 1860s the other day and it had Reproduction switches like these. They were really cool and some of them were dimmers. The top button was on/off and the bottom button twisted to dim. Didn't know they still made them!
[hmanh0p] (score 3, diepte 1) *Give it the business with your finger* teeeheee
[hmaack0] (score 3, diepte 0) I got to take the behind the scenes tour. Took us down to where the original generator is located. The entire floor was coated in a layer of rubber.
[hmak9ex] (score 3, diepte 0) My house is (obviously) no where near as nice as the Biltmore, but we have those switches in most of the rooms. We also had (when I moved in) gas pipes feeding the ceiling fixtures in the kitchen and dining room.

The first time I had electrical work done, the first estimator who came in looked at those switches and asked "What is that?"...He was from a company that advertises working on older houses. And he lost his company the job.
[hmbt5wd] (score 2, diepte 7) You folks specialize in castles. Drives the price down!
[hmag7c1] (score 2, diepte 2) Theyre fairly common, available at places like restoration hardware and rejuvenation. Here's the mfgr

​ [https://www.classicaccents.net/](https://www.classicaccents.net/)
[hma43t0] (score 2, diepte 1 OP) Not gonna lie, my eye twitched a little bit...
[hma5b5x] (score 2, diepte 0) One of the coolest  places I been to. We loved it. Worth the money
[hma907z] (score 2, diepte 0) There is another Vanderbilt property in Rhode Island called the Breakers. It is an absolute stunning piece of American history & architecture!
[hmae3g2] (score 2, diepte 1 OP) That sounds awesome, wish I had the extra $ to go for that tour. I love seeing how they built that stuff back in the day. I just got to see some old knob and tube and an old ceramic disconnect at the antler village barn.
[hmacxja] (score 2, diepte 1 OP) I've actually been looking for some resources about the construction and electrical system. Thanks!
[hmbll3r] (score 2, diepte 0) If you go to the gift shop you can see the shitty modern electrical work
[hmca42p] (score 1, diepte 3) Lost COVID time, my ass. We bought our yearly passes juuuuuust before COVID flared up…..long story short, we got to visit ONCE during the next 12 months, and for our one visit, their security was almost as big of a P.I.A. as airport TSA. Believe me, their COVID time- was their prepaid vacation.
[hmahpj5] (score 1, diepte 6) $120 dollars for a castle?! Jeeez. That’s insanely expensive. I’m from the UK and I’m used to things like that either being free or only maybe £20 max.
[hme00ie] (score 1, diepte 2) Shit, I'd offer them $100, a screwdriver, and a handful of cover plate screws - then ask for my $100 back to show their maintenance people how to install cover plate screws.
[hmaffwj] (score 1, diepte 2) That's sweet. I didn't know either.
[hmduecj] (score 1, diepte 2) My last apartment had these, seemed original. Ancient, locally manufactured fuse box in the basement. Other weird perks like a doorbell button to unlock the front door and an intercom system that used nothing but pipes with little horn things on the ends.
[hmaqyjd] (score 1, diepte 2) I don't remember what it cost cause it was ages ago but yeah it was very cool. Sort of a basement, servant areas and systems tour.
[hmbc5kl] (score 1, diepte 0) There’s an amazing Biltmore hotel in Phoenix, not sure if it’s the same.
[hmbky0e] (score 1, diepte 0) If you go to the gift shop you can see the shitty modern electrical work

=== THREAD 1fkim8c ===
SUBREDDIT: r/electricians
DATUM: 2024-09-19  SCORE: 0  REACTIES: 40
TITEL: Shoes anything but thorogood
POST (source_id=post):
I think I’m over with red wings after owning 3 pairs within last 3 years

Really uncomfortable and my feet hurt 

I need really good comfy insoles and comfort is what I’m looking for
Idc if they only last 1 year 


Any suggestions? Budget 150-250 range

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lnvsaix] (score 5, diepte 0) You’re gonna have to spend a day boot shopping to find something that fits your foot well. Wolveriens probably have the shortest break-in, but shorter “life span” before they need to see a cobbler, that I’ve come across The Ariats I bought fit really well and I can stand in them all day. I’d stay away from docs, timberland, etc. 

There’s also a YouTube channel called rose anvil where he dissects different boots from different brands and talks about the materials/construction methods being used.
[lnvsz4v] (score 5, diepte 0) I just gave up wolverine and carhartt and am now wearing Keens. Theyve been lighter and way more comfortable for me, almost feel like sneakers. The Carhartts lasted about a year and were okay comfort-wise, used them several years. The wolverines barely lasted four months before I wore through the leather on the toes and had composite showing.
[lnvu7mx] (score 5, diepte 0) Rocking Danners for over a year now and can’t complain one bit
[lnxkq03] (score 4, diepte 1) I love my Keen’s. All I will buy now. The ‘utility’ line lasts a long time and are comfy. No problems on my feet for 12
[lnwczyb] (score 4, diepte 0) American made keens work for me.
[lnvxqdi] (score 3, diepte 0) Counterpoint to all of this, try adding some foot, ankle, and calf mobility and strengthening exercises to your gym routine. Everyone’s feet are different and thats why boot recommendations regarding comfort are meaningless. Durability is one thing but how it supports YOUR foot and really how your foot supports you is way more important.
[lnvufef] (score 2, diepte 1) My Wolverine durashocks have been the best boots I’ve owned so far.
[lnvtv94] (score 2, diepte 0) Another option, depending on what gave out, visit a local cobbler and get their opinion on repairs/upgrades.
[lnvtwjj] (score 2, diepte 0) Bluntstones all day. I’m now on my 6th pair, it’s all I’ve had for the last 10 years
[lnwm3vl] (score 2, diepte 1) Irish Setter *is* Red Wing
[lnvqlxs] (score 1, diepte 0) **ATTENTION! READ THIS NOW!**

**1. IF YOU ARE NOT A PROFESSIONAL ELECTRICIAN OR LOOKING TO BECOME ONE(for career questions only):**

**- DELETE** THIS POST OR YOU WILL BE **BANNED**. YOU CAN POST ON /r/AskElectricians FREELY

**2. IF YOU COMMENT ON A POST THAT IS POSTED BY SOMEONE WHO IS NOT A PROFESSIONAL ELECTRICIAN:**

-YOU WILL BE **BANNED**. JUST **REPORT** THE POST.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/electricians) if you have any questions or concerns.*
[lnvrko9] (score 1, diepte 0) Try some carhartt boots. Not sure how well they will work for you but I’ve had two pairs and each lasted me at least 18 months
[lnvs1g7] (score 1, diepte 0) I've been happy with Wolverine, last over a year and at the bottom of your budget
[lnvz3rp] (score 1, diepte 2) Except when the sole is a sure fire break at the end of the toe cap. Every single pair I had it broke in the same spot. 

Went to slip on thorohgoods and haven’t looked back since.
[lnx2o5u] (score 1, diepte 1) Doc made an industrial that I love but can't find
[lnvt1x0] (score 1, diepte 0) Bought my first pair of Carolina’s, going great had em for half a year now
[lnvtax3] (score 1, diepte 0) I wear Carolina boots.

 [my every day ](https://www.carolinashoe.com/en/28-series-8-inch-composite-toe-waterproof-work-boot-16197.html)

[for climbing poles, trees and towers](https://www.carolinashoe.com/en/linesman-10-inch-soft-toe-waterproof-work-boot-16208.html)

I love these boots. Been stuck on them for years.
[lnvu383] (score 1, diepte 0) https://www.timberland.ca/en-ca/p/timberland-pro/mens-pro-footwear-10171/mens-timberland-pro-boa-boondock-6-composite-toe-work-boot-TB0A66KYEM4

Had these Timberland Pro Boa's for a few years and they're really comfortable and aren't falling apart. Def worth the money
[lnvzcsb] (score 1, diepte 1) Same. Really pleased with my viciouses and how well they’ve held up to abuse
[lnx6u10] (score 1, diepte 1) I rock a Danner hiking boot and love the versatility. I also rock another pair for hunting and love those too.
[lnvv8hw] (score 1, diepte 0) I bought my first pair of redwings. The king toe. Been wearing them on and off for two years or 3. So much room. In my experience every pair of boots needs good insoles.
[lnvwiy0] (score 1, diepte 1) I also wear the king toe.  They last me about 2 years of daily use.  The insoles they come with are actually comfortable for me but need replacement after about a year
[lnvz2xc] (score 1, diepte 0) Irish setters. Way better than red wings and thorogoods and they are actually water proof.
[lnwmhne] (score 1, diepte 2) Lmao no way really
[lnx0g43] (score 1, diepte 3) Yep, separate line, same company. Not to say that you’re wrong, I’m sure they fit your foot better as you say
[lnvz3w7] (score 1, diepte 0) JK's. worth the investment
[lnw0is9] (score 1, diepte 0) I hate Redwings. Heavy and uncomfortable. Carhartt and Wolverine aren't much better, IMO. I swore by Thorogood, but my last 2 pair fell apart too quickly for such an expensive boot.

Now I buy Ariat. They are under $100, are broke in right out of the box, fit my wide foot, and last about a year. For reference, I average 16,000 steps a day. Mostly indoors on concrete.
[lnw19ew] (score 1, diepte 0) Any particular reason you haven’t swapped in a different insole? I’m currently using the Birkenstock blue footbed. The first three days were awful but they were fine once they broke in.
[lnw6ta0] (score 1, diepte 0) Keen moc toes 6 inch are unbelievably comfy
[lnw75ov] (score 1, diepte 0) Danner quarry’s come on now they last baby buy the insoles for em the blue ones on the sight the normally have a summer and end of slyest sale if you can wait 25% off
[lnweiqw] (score 1, diepte 0) What Redwings were you buying?

I've had a couple pairs for years and years. I've gotten them patched up and resoled. I changed to Wings because I was trashing 2-3 pairs of boots a year before. Great boots of you ask me. Curious where yours went wrong.
[lnwf4uf] (score 1, diepte 0) I've owned Red Wings for the past 10+ years and have never had an issue. Wear thick wool socks and get gel insoles if your feet are hurting.

I have wide flat feet and I need a wide toe box. Red Wings are the only brand I can get that are comfortable and last. Definitely get your foot measured and try on different styles. My boots are ugly but they're comfortable. Looks don't matter. Protection and comfort does. Don't look at what's stylish. Get what works for your feet. That advice goes for any brand.
[lnwkmz6] (score 1, diepte 0) Carolina USA Amp moc toes are the best for my feet 
 I returned Thorogoods they suffocated  my feet.
[lnwp01q] (score 1, diepte 0) I've had good luck with Ariat.
[lnwzozr] (score 1, diepte 0) Keen ftw
[lny3zlh] (score 1, diepte 0) Doc Martens Chelsea pull-on boot. Easy on, easy off, super comfortable sole. Love em'. They're holding up well too, I've had them around two years. You can usually find them for around $100
[lnyvq2v] (score 1, diepte 0) I’ve had great luck with my caterpillar boots. Idk if they make good boots because I thought they only made power equipment, but they’re pretty comfy, have lasted a whole year wearing them every day, and they only cost like $90 on sale at academy. I’d love it if someone told me that these were shitty boots and recommended a good legit boot👍🏻
[lnyzk8g] (score 1, diepte 0) Keen San jose 6in. Lasts a year, comfy af with k-20 insoles
[lnzbj8d] (score 1, diepte 0) Why not thorogoods
[lo0t6hl] (score 1, diepte 0) I'm not in construction but I hike.  Different shoes are constructed in different ways to address different problems.  For example, some shoes have a piece of metal in their sole from front to back.  This helps with stepping on small rocks while hiking up a mountain.  It would be like stepping on floor joists.  The force gets distributed.

Keen.  They are known as a hiking shoe brand but they also sell steel toe, waterproof, summer breathable, and in between.  I wear them for hiking and general use.  They are the most durable shoe brand I have ever encountered.  I can walk miles without caring.  I kick start dirtbikes with them.  I do everything with them.  I'm on my 3rd pair in 9 yrs.

=== THREAD 5221h3 ===
SUBREDDIT: r/Teachers
DATUM: 2016-09-10  SCORE: 15  REACTIES: 40
TITEL: Teachers of Reddit: My Feet Are Killing Me!
POST (source_id=post):
I will be accepting a full time teaching position soon. I recently graduated from a credential program and as a new educator I have many concerns and questions: behavior management, clearing my credential, accurate grading... Just to name a few. My biggest concern as of this week is how to deal with the pain in my feet from standing all day! We educators don't sit down, and I'm not complaining, but I would really like to know what kind of shoes you wear that support your feet and body throughout the entire day. Any advice and recommendation would help. What kind of shoes give you the most support? How do you take care of your feet after a long work day?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d7gq2ry] (score 7, diepte 0) Depends on a lot of things, but I personally teach in sneakers most of the time. My district doesn't seem to mind appearance quite as much, and honestly, it works out great, atmosphere-wise. 

As for slightly nicer shoes, a friend recommended Danskos to me and I have fallen in love with the pair I have. They are just as comfy as my running shoes.
[d7gtla2] (score 7, diepte 0) Danskos/Sanitas (different companies, essentially the same shoes) are my go-to for teaching.
[d7gudiu] (score 6, diepte 0) Clarks flat shoes.
[d7gslwy] (score 4, diepte 0) I usually wear Converses, Kickers, sandals or very short heels. This week was my first week back to school, and I wore my very short heels the three first days but got sore feet so I switched to Converses for Thursday and Friday. 
I teach in France where there isn't a real dress code for teachers, and I'm in middle school so I don't really care about creating a real difference between me and the kids (I look very young, so when I taught in high school I had to dress more formally so people didn't take me for a student). So Converses it is, then Kickers when the weather gets colder. Heels when I feel like it.
[d7gq8jt] (score 2, diepte 1 OP) Thank you! I appreciate that you named the type/brand of shoe that works for you. I will look into Danskos.
[d7gvdrr] (score 2, diepte 1) Agreed. I started with Danskos because more commonly known, then saw Sanitas look the same, are a little less expensive and made in Switzerland instead of China. I nervously bought a pair of Sanitas at 6pm.com (good prices) and now prefer them.
[d7gv26g] (score 2, diepte 0) I switch between a pair of Danskos and some Sketchers walking shoes with memory foam. I'm wanting to get another pair of Danskos though because they are super comfy. 

My feet were still sore after school for the first week. Once my body got used to standing, I don't feel sore at all at the end of the day. I worked retail in college and remember having the same issue. The shoes did make a huge difference this time around. 

I keep meaning to treat myself to a pedicure but can never seem to find the time (first year teacher with 2 small kids, a husband, and still trying to stay connected with friends from my previous career).
[d7gve61] (score 2, diepte 1) 6pm.com has good prices for Sanitas and Danskos.
[d7gvh34] (score 2, diepte 0) When I first started teaching in Boston, I had a 10-minute walk to the subway (the T), 50 minutes on the T, then 10-minute walk up a huge, steep hill. Repeat on the way home. Stand up all day. Repeat commute. My feet were dying with Clarks or whatever I was wearing. I went to REI. They sold me berry color Super Feet insoles to wear with sneakers for my commute and a pair of Danskos to wear at work. I left my Danskos at work and changed into sneakers with those insoles for the commute. Problem 100% went away. 

At the start of every year, it takes a few days for my body to get used to standing all day and there is some soreness. But nothing like that first job.

I've moved on from Danskos to Sanitas because they're less expensive and made in Switzerland instead of China. For skirts and dresses I have a few pairs of Angelina Crocs which are comfortable and don't look like crocs. https://www.amazon.com/crocs-15336-Womens-Angeline-Flat/dp/B00E9C040G
[d7hnhc6] (score 2, diepte 0) 1 - Your feet will eventually adapt, which is the good news. I sometimes still have days where my feet truly hurt, but most days they don't because my feet have adapted to the standing/walking.

2 - Also not a shoe suggestion, but if you can invest in one of those kitchen-mats with the foamy stuff for the area where you stand the most OR a bar chair of some sort and a podium, this will also save your life (I'm secondary though, so this might not be as helpful a suggestion if you are elementary...).
[d7gy55k] (score 1, diepte 2) Sanitas actually made the original Danskos, so they really are the same thing at slightly better prices.
[d7gtzqw] (score 1, diepte 0) I can't wart Danskos bc my fear are too narrow, but Alegrias are perfect. They're popular with nurses and teachers. The sole has a lifetime warranty too. The shoe salesman where I bought them said it was important to buy a shoe that strapped your foot down, like Mary Janes, to ensure you stepped right, unlike in a clog.
[d7i01np] (score 1, diepte 1) Even with the narrow width version of the Danskos?
[d7i1oop] (score 1, diepte 2) Yep, the brand just doesn't fit my feet right.
[d7gumuz] (score 1, diepte 0) Anything with a memory foam insole.
[d7gzcog] (score 1, diepte 0) I use Dr. Scholl's inserts from the drug store.

My principal prefers us to be in heels/nice shoes. Inserts have definitely helped. I also wear TOMS on field trips. I've been told that Cole Haan makes the most comfortable shoes, as well.
[d7gzs3r] (score 1, diepte 0) I have severe arthritis damage in both feet, so I have to wear very specific kinds of shoes,  which are difficult to find in my size.  So far, I've found Skechers slip-on sneakers to be really good, and I recently bought some Brooks Beast 16 sneakers.  I haven't worn or owned dress shoes in 14 years or so.  

Because of my arthritis, I actually am sitting down most of the time, and my administrators haven't had an issue with it.  If your feet are hurting, grab a stool and sit down for a few minutes at a time.  Walking around all day is simply not feasible.
[d7h0asd] (score 1, diepte 0) I wear Vionic and they are amazing! They have very cute shoes and they are well worth the price. I have severe feet issues and these are incredibly comfortable all day.  http://www.vionicshoes.com/?gclid=CODlu4WNhc8CFQaoaQodYXINdA
[d7h0t3f] (score 1, diepte 0) Not a teacher, but I have 3 pairs of Bamboo flats from ModCloth, and they're super comfy (especially with my crazy arches). :) The ones I have are these ones -- http://www.modcloth.com/shop/shoes-flats/above-and-beau-monde-flat-in-beige
[d7h159o] (score 1, diepte 0) I love Clarks. 

I have Rheumatoid Arthritis and they do a pretty good job of keeping foot pain at bay as much as possible.
[d7h2khg] (score 1, diepte 0) Memory Foam all the way! I wear Sketchers brand dress shoes for more formal days and Ardenes (Canadian) for every day. Both have memory foam and it has made a huge difference.

Another piece of advice is to actually sit down for a few minutes every once in a while. If the students are doing quiet work it is okay to sit down and work on something at your desk. You do not need to be standing all the time.
[d7h6z5u] (score 1, diepte 1) As a first year teacher I get judged by administration for doing this but others do it all the time.
[d7h5jx8] (score 1, diepte 0) I went to a podiatrist and he recommended running shoes. Asics 3000+

I tried Danskos and they were not for me. Very expensive gamble and unfortunately I wasted $150
[d7h5y8b] (score 1, diepte 0) Sketchers. Walked all over Europe in them and they survive a day of teaching.
[d7h714r] (score 1, diepte 0) Teach Algebra.  I spend 30 minutes lecturing and 50 minutes sitting and watching students do problems on the board.
[d7h84xr] (score 1, diepte 0) I wear ballet flats or boots. I'm on my feet all day, so I don't buy cheap shoes.
[d7h8qk8] (score 1, diepte 0) My feet never hurt, not sure if I'm just lucky or because of my shoe choices and/or flat feet. I mostly wear black ballet flats, specifically frye carsons. I have a couple pairs of Frye boots as well, and some birkenstock gizehs for hot, casual days. All are fairly expensive but like I said, no foot pain. :)
[d7hpcbq] (score 1, diepte 1) I also love being barefooted in my classroom! Some days I wear my Vibrams (they're the ones that look almost like ballet flats) so I can be as close to shoeless as possible.
[d7hhtjm] (score 1, diepte 0) I did the Clark thing for a while and though they were comfortable after three years my feet were killing me... Moved to crocs - they have a few pairs of dress boots/shoes that look pretty decent. Won't wear anything else now.
[d7hhy06] (score 1, diepte 0) Birkenstocks. I wear the sandals all summer fall and spring and boots in the winter. I have wide feet and need arch support and they are the only thing that isn't too narrow but still supports my foot.
[d7hkvdj] (score 1, diepte 0) I view my shoes as an investment because I'm on my feet all day. I wear Clarks and Alegria usually,  but for a while I wore 3 inch heels every day. Pregnancy and weight gain made me ditch the heels though. I do keep a pair of plain black flip flops under my desk and wear them for a while if I start to hurt.
[d7hl4xo] (score 1, diepte 0) Clarks are the only shoes I will buy for work. I've noticed that they make some with thinner soles and I avoid those. The shoes I wear aren't the most fashionable but my feet don't hurt even after a 12 hour day on my feet!
[d7hmqvm] (score 1, diepte 0) Clarks is one of my go-to brands. Their heels are still not all-day comfy for me, but their more practical sandals are OK to stand up in all day. Born also makes comfortable shoes.
[d7hoba0] (score 1, diepte 0) I have a pair of ecco Yucatan sandals and a pair of crocs with arch support. I keep a pair of something else under my desk to change into halfway through the day.  

Soak your feet in Epsom salts and warm water at the end of the day.
[d7hq8ud] (score 1, diepte 0) New balance has some less athletically looking shoes. Also crocs has some non-obviously crocs shoes. I love you crocs soles!
[d7ioi8i] (score 1, diepte 0) Depending your budget, you can for Clarks or sketchers. [This model looks smart and is extremely comfy](https://www.skechers.com/en-gb/style/48656/flexibles-staple/blk) 

I heard ecco makes comfy heels too. I also love United nude, they make absolutely amazing shoes but they are very pricey (I try to get them on sales).
[d7kd2d3] (score 1, diepte 0) I bought some Walter White Wallabees. They are sort of weird looking, but super comfortable. They feel like walking on sponges. Acceptable for both men and women.
[d7hcpv1] (score 0, diepte 0) I have clean carpeted floors and I sometimes walk barefoot. My kids think I'm a little silly, but I always wear a little perfume so no smell complaints. It also really helps to maintain a healthy diet and weight. Your veins have to work harder if you're overweight.
[d7hlxkc] (score -1, diepte 0) So...put on some shoes.

=== THREAD p38u52 ===
SUBREDDIT: r/Teachers
DATUM: 2021-08-12  SCORE: 21  REACTIES: 40
TITEL: Help with shoes?? My feet hurt from standing for 9+ hrs/day
POST (source_id=post):
Hi I’m new here! I just got a job as a middle school science teacher. I’ve been working as a teacher since March (changed jobs for this school year), and I swore by Vans for the longest as I could wear them all day without trouble, and they even looked decent with professional outfits. But then I got pregnant, and now my feet hurt all the time. I try to sit sometimes when teaching but there’s always something I need to get up and do eventually. Do any of you have suggestions for shoes brands/inserts/etc that still look professional but won’t kill my feet? Thanks so much!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h8pc5d2] (score 13, diepte 0) The $50- Dr. Sholes inserts (with the machine that tests your arch and where you carry your weight on your feet) were so worth it when I was pregnant and on my feet all day long.

I knew what I needed when it was "just me," but dang did baby throw off my arches and weight distribution...
[h8pc956] (score 12, diepte 0) I discovered Allbirds last year and omg! These are seriously worth the extra $. I've been teaching for over 10 years and have gone through at least as many pairs of shoes. Those are seriously a step up. I don't about durability, I've only have them for a year of distance teaching  and a few months of in-class, but they really made a difference in my case. Look them up!

Www.allbirds.com
[h8pc0uo] (score 11, diepte 0) If you have a spot that you stand in more often, try to get one of those anti-fatigue mats. That can be a big help.
[h8pdppc] (score 9, diepte 0) I like Clark's quite a bit. :)
[h8pll6y] (score 5, diepte 1) Ugh but they are soooo ugly!
[h8ppjxr] (score 4, diepte 1) They had a teacher and nurse discount last year, so make sure you check for any coupon codes if you decide to order!
[h8pfi8r] (score 4, diepte 0) Skecher’s Go Walk - I have the ones that look like ballet flats.  Not as stylish as Tieks but I think they are way more comfortable.  They actually aren’t very stylish at ALL lol, but they are passable when paired with dresses and leggings.

Edited to add that these have memory foam and thus feel like tennis shoes.  I wish I had them when I was preggo!

https://www.shoes.com/womens-skechers-gowalk-lite-skimmer/15761484.html?gclid=EAIaIQobChMI0tKS5M6s8gIVImpvBB0g5wQGEAQYAiABEgJKKvD_BwE
[h8pjy6v] (score 3, diepte 1) I got a pair of these too when my feet were killing me. No more pain with these.
[h8plnhe] (score 3, diepte 1) I get a new pair of Clark’s every year for back to school. Slowly building a nice selection of them.
[h8ps2s0] (score 3, diepte 1) Same. They have been great for keeping my plantar fasciitis in check.
[h8pfo0m] (score 3, diepte 0) After Microsoft was [convicted of antitrust](https://en.wikipedia.org/wiki/United_States_v._Microsoft_Corp), I read an article about [the prosecutor](https://en.wikipedia.org/wiki/David_Boies) that described him using "Black Nike" shoes instead of typical expensive lawyer shoes. I've been following that strategy (using New Balance as I'm 4E) ever since.

\+1 to improve this, get [Superfeet](https://www.walmart.com/ip/Superfeet-Men-s-Green-Insoles-Medium-to-High-Arch/130407078) insoles. Could not afford orthotics, and Superfeet removed the need for them. Superfeet arches are closer to the heel and feel weird at first. But they eliminated my foot pain, and they last.

Shoe guru at REI recommended them. I was so happy I went back to tell him "You saved my life!"

\+1 Re-measure your feet. Learned this with a son whose soccer shoes hurt. Proper shoe sales person heard about the pain, said "Let's measure his feet!" Which were 1.5 sizes larger than the recently purchased cleats. Then my feet hurt and I had the idea "Maybe I should use the good advice of the proper shoe sales person!" and found that my feet were 2 sizes larger than the last time I measured in college.
[h8pvbf1] (score 3, diepte 0) I am an art teacher and my floors are damp or slick with clay dust at least 1/3 the time. And I am clumsy. And I get crabby when my feet hurt. So I wear .... hiking boots! 

I have narrow feet with a higher arch so I love Merrell and Chaco shoes. They can make some cute boots that hardly look like hiking shoes, but they have good souls with traction, and padding made for long hikes (or in our case, teaching). It can get expensive, but I sometimes buy used shoes at REI where they are professionally cleaned. 

I can sport the hipster look of leggings, dresses, kimonos, scarves, and my hiking boots 🥾🥾
[h8qij05] (score 2, diepte 1) Yes! Skecher’s all the way!
[h8pl56c] (score 2, diepte 0) I like Rothys because they last forever and don’t rub on my feet but recently I added gel heel inserts and some footless cotton compression socks hoping my calves wouldn’t get so tired so I’d have energy left for myself at the end of the day. Standing and walking on laminate covered concrete floors all day is no joke. I probably should wear walking or running shoes but they just look so stupid I can’t bring myself to do it. And the “dress” shoes that are built like walking shoes are so ugly. Like a brown leather shoe shouldn’t have a Nike sole. So gross.
[h8pyxbr] (score 2, diepte 0) Converse!  They’re narrower than Vans and have a decent little insert already.  I’m also a fan of Adidas Classics.  They’re a bit casual and popular with the kids, but they’re comfy.  And if you live where it’s cold, splurge on Ugg boots or knockoffs.
[h8q47x5] (score 2, diepte 0) I'm with u/Happy-birdie-918. Those inserts are amazing. I wear black - I dunno, Nikes, maybe? Whatever - with those things in there, and it's amazing.
[h8q8n98] (score 2, diepte 0) Keens is my go to brand.  Solid, comfortable shoes that last.
[h8qac9c] (score 2, diepte 0) Clark's, Birkenstock, and Vionic!
[h8qh3cn] (score 2, diepte 0) Be sure to sit down. Sitting down is fine.
[h8qttd3] (score 1, diepte 1) I used to wear those with [Bistro crocs](https://www.crocs.com/p/bistro-clog/10075.html?cgid=restaurant-shoes&cid=001#start=5) when I worked in restaurants. They were game changers. 

I kept wearing them for a couple years while teaching, but eventually lost them. I plan on getting a new set soon.
[h8pdvtl] (score 1, diepte 0) They are expensive, but Tieks are amazing.
[h8q91e9] (score 1, diepte 1) Yes! Memory foam Skechers for the win! I've got RA (which likes to affect my feet) and currently pregnant and I love my new Skechers. I've been using Skechers for the last few years and they are always good for me.
[h8pocyk] (score 1, diepte 0) Try Fitflop! Their sandals and Allegra ballet flats are perfect for teaching in.
[h8pq0l0] (score 1, diepte 0) All these are great recommendations! 

I personally like to teach in toms or my pumas, if it’s a Friday. My flashy Air Force ones are for special days when I really need the pick me up of shoes that bring me joy. 

Pregnancy does weird stuff to all sorts of parts of your body. Make sure you’re being kind to yourself and getting those feet up!!
[h8pq2ys] (score 1, diepte 0) Shoes made for servers/bartenders work well, especially with inserts. I also like basketball shoes and Clark's. 

I also make an effort to force myself to sit.
[h8ptkfk] (score 1, diepte 0) I do eccos they look good and feel good.
[h8pudql] (score 1, diepte 0) Aerosoles, hush puppies, boc, born, clarks, kork-ease, sofft
[h8q3o4x] (score 1, diepte 1) Shoes for crews have non-slip soles
[h8pxczb] (score 1, diepte 0) Kuru! www.kurufootwear.com makes shoes that help with planters fasciitis. Super comfortable, my feet haven't hurt in 5 years since finding them!
[h8pyyqa] (score 1, diepte 0) Shoes for Crews. The target is food and nursing but they have some nicer ones too. Make sure to get the shoesforcrews shoes because they do sell other brands too. I have Mary Jane's that I really like from there. I can't find them now but here is a link to a shoe.

https://www.shoesforcrews.com/sfc3/index.cfm?changeWebsite=US_en&route=c_store.viewDetailsOfProduct&partnumber=56150
[h8q493y] (score 1, diepte 0) I swear by Rockport and Clark's. Merrill is good, too.
[h8qlk27] (score 1, diepte 1) I second this. I love the slightly wider fit.
[h8q96q4] (score 1, diepte 0) Personally I'm a fan of work boots. Tennis shoes and other athletic shoes may be soft, but I've always found that they lack the support I need. Just like my back hurts when I sleep on a mattress that isn't firm enough, my feet always hurt after a few hours of wearing that kind of overly soft shoe. A pair of good leather work boots (Red Wing Iron Ranger, for example) with thick socks is a lot more comfortable if you're gonna be spending long hours on your feet.
[h8qanyq] (score 1, diepte 0) Cushy floor mat. Like one I have by my sink for when I’m doing dishes.

I also have a tall chair, and I sit in it. Don’t really sit, but can easily hop onto, get off of. Just take the pressure off for a couple mins
[h8ql3iy] (score 1, diepte 0) Nursing shoes and/or Clarkes.
[h8qq7ll] (score 1, diepte 0) Have you tried compression socks plus wearing with shoes that have soles like Birkenstock? That might help regulate your blood flow.
[h8qrw95] (score 1, diepte 0) Birkenstock’s for sandals and Chacos and Tevas for sandals and cute boots that will last for years!
[h8r5iqq] (score 1, diepte 0) I love Rothy’s!!! I have three pairs and have had them for like three years now!
[h8rfjon] (score 1, diepte 0) As a PE teacher I highly recommend Hoka’s. Had an issue with a bone spur in my foot and it hurt to walk. Once I bought hokas the pain went away and I had no problem being on my feet all day. They are a running shoe brand but they are extremely comfortable.
[h8s8uii] (score 1, diepte 0) Twisted x are awesome
[h8prffd] (score 0, diepte 0) Vans or Converse!

