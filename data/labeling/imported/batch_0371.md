# Label-batch batch_0371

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
Schrijf het resultaat naar `batch_0371.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: kegr2r, 17perxf, 4dpiib, 1qr8giz, c5l7th, 1ejcz4s).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD kegr2r ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-12-16  SCORE: 27  REACTIES: 33
TITEL: Lems Boulder Boot has arch support?!
POST (source_id=post):
I was happy to see my new Lems Boulder Boots arrived, never tried the brand but heard good things. Oh man am I disappointed to see the arch is raised! And I can’t see anyone talking about it on the internet which I find really strange. Given that it’s marketed as a natural shoe for natural foot use, it boggles my mind as to why this “feature” is included. As I stand in it I feel my weight pouring through my arches, exactly where nature didn’t intend it to go :(

Does anyone else share this frustration? They did the same thing with later generations of the merrel trail glove which was previously my favourite barefoot running shoe. Now not so barefoot.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gg2ya69] (score 22, diepte 0) I've got two pairs within the last 6 months, leather and canvas. No arch support. Take out the insole, and the sole of the shoe is dead flat. There's maybe a teeny of sculpting to the insole, I can see how maybe the slight shaping of the insole under the arch could be seen kind-of as arch support; everyone's foot is different, maaaaybe I've got a higher arch than you, but it just seems like it's a very minor shaping to the insole to reduce dead space. Happy to take pictures to confirm.
[gg2iuxy] (score 14, diepte 0) I made a pretty lengthy rant about Lems a while back. They are, with the exception of the primals, not very barefoot or minimalist friendly shoes. Every single model I had hurt my feet (except primals), and I owned about 7 different pairs for years.

Edit to add: and now that I think of it, the Boulder boots hurt the most. Had two pairs, one in brown leather and one in black leather.
[gg2ko6u] (score 10, diepte 0) Mine don’t have any support. They are also a few years old though.
[gg2l61f] (score 9, diepte 0) Is it just the insert or is it in the sole as well?
[gg3vkxr] (score 9, diepte 0) I can't believe how many negative things I'm seeing here about the Boulder boots. 

There's definitely no arch support. I've had a single pair of leather boulder boots for the last three years. I wear them during the cold months here in the South. So, usually 3-4 months a year I wear them pretty much daily. They've held up extremely nice and clean up super well too.

But again, it's a "minimalist" pair of boots. There's no arch or high stacks /ankle support. Mine literally roll up pretty small and have taken then shape of my foot. 

Anyway, I love wearing mine. They're comfortable, they're durable and as minimal as you'll likely get for a pair of "boots".
[gg31nl5] (score 8, diepte 0) Yeah, as others have suggested, it is most likely just the insole that feels like arch support. Take it out.
[gg37bvg] (score 7, diepte 0) Please update us when you've removed the insole
[gg2qbnr] (score 6, diepte 0) I have 5 pairs in rotation. No arch support but several years old. My favorite shoe.
[gg2nxmd] (score 3, diepte 1) Boulder boots, specifically the leather ones, were one of
My favorite pairs of shoes of all time. The primals hurt my feet BAD
[gg31um8] (score 3, diepte 2) Honestly, the primals are at their best when they are a bit worn down. The initial squishiness disappears fairly quickly. They are relatively minimal once the sole wears away a bit.
[gg3p7dt] (score 3, diepte 0) I recently got a pair of the leather waterproof Boulder boots and I was a bit disappointed with the footbed as well. I didn’t notice arch support when they were on my feet. Feeling it with my hand, it’s definitely raised a bit, but not enough to feel on my arch. In general though, the footbed just isn’t flat. It’s kind of lumpy and slightly raised around the edges. I thought they might break in to be flat but after a month they’re still the same. I like them besides that....
[gg3pol0] (score 3, diepte 0) Still mad they discontinued the Mariners.
[gg2qhft] (score 2, diepte 1) I loved my Primal 2- but I’d probably add that they aren’t exactly minimal- i guess I’d call them “Natural shaped”.. they had the best fit of any shoe I’ve worn in the Toe Box and I found the uppers supremely comfortable- and of course zero arch... but the soles were just too thick and sponge’y for me.. in the same vain (but not nearly as bad) as my Altra Lone Peak- a shoe that I just can’t wear at all do to the squishy sole
[ggc28wn] (score 2, diepte 2) Are you sure? Here's a dissection of them. They're very thin with no real arch support whatsoever.

[https://youtu.be/Kw8VsjY5ZZM?t=551](https://youtu.be/Kw8VsjY5ZZM?t=551)
[gg5le36] (score 2, diepte 1 OP) There’s definitely a curve in the structure of the shoe on mine 100%. Even without the in-sole. Enough that it means my weight is going through my arch rather than ball and heel when I wear them.
[gg3o0n1] (score 2, diepte 0) I just got a pair of vegan Boulder boots. No arch support. Ditch them insoles bruh.
[gg4hzgs] (score 2, diepte 1) I'd suspect the opposite. I have huge arch muscles and high arches (acccording to footprint test) and yet pretty much all minimalist shoes feel to me like they have big arch supports because they are narrower at the arch than at the heel, so the side of the shoe presses into the foot where it spills over the sole. My midfoot, as a result of the large arch muscles, is about twice the width of my heel, but all shoes get narrower in the middle.
[gg5n0n5] (score 2, diepte 0 OP) I suspect if others don’t experience this issue it’s either because they changed the shoe or that their arches are higher than mine so they don’t notice.
[gg7qgme] (score 2, diepte 0) I just checked mine and I can feel it too, OP.

It is mild but it is there. I don't think I noticed it until I just checked. Because there's so much about it that's not *minimalist*. Mine are a few months old. They're still pretty stiff relative to "old boots". I have not yet attempted to soften or condition them. 

I cruise these threads for the wide toe lifestyle opposed to being truly barefoot. I spent a number of years in very comfortable trail runners (Innov8 & Altra) with wide toes and now my toes do not fit conventional shoes.
[gg2kgyk] (score 1, diepte 1) Yeah, I love the primals, but I am not super impressed with their other shoes. The primals are my absolute go to shoe for just about everything.  I do not like the models build on the boot sole.
[gg63fnl] (score 1, diepte 3) I don’t disagree that they improve from packing out, and they do get firmer. but in my adaption to minimalist shoes and unshod running, I actually grew to dislike them more and more.. to the point of them going from my favorite daily casual shoes to something I finally threw away because they bothered me so much.. 
certainly we all have different tastes and needs from shoes... just my experience
[hnrp7kw] (score 1, diepte 1) I know this is a very old post but I was just looking up the Boulder boot after ordering over their black friday sale. I have had the 9to5 shoes this last year and a half and they've been the best casual/semi formal shoe I've worn. They still have a ton of life in them, the toe box is wide enough to allow my toes to really splay, and they look good. I haven't recived my boulder boot yet, but I'm confidentlly looking forward to them. I am adding my comment here in case anyone is disuaded from trying a pair. For me, they are a fantastic shoe and I recommend them to everyone.
[i51kvaf] (score 1, diepte 2) :V I'm on the cusp of ordering some boulder boots and would love to know what you think of them now!
[i6108vd] (score 1, diepte 4) No worries! Yeah the more I heard about the traction being sub par the more convinced I am they won't be reliable enough for my trip. Hope I'll be able to get a pair one day! Maybe with that new grippy sole. :)
[gg5li8x] (score 1, diepte 1 OP) The actual sole of the shoe, the middle is raised enough that my arch is supporting most of my weight.
[ggcl386] (score 1, diepte 3 OP) Interesting clip thanks for posting. Funny how our experience must dictate what we see, as when I look at that I see a definite dip where the heel is that slopes up toward the middle so if anything that confirms it for me. “Arch support” might be too strong a term but it’s enough of a raise for me to feel it. Might just be the shape of my foot but I don’t have the issue in vivos.
[ggdkjne] (score 1, diepte 4) There's maybe a millimeter or two there relative to the ball of the foot? Maybe? But I understand. The sole contour on a few shoes has thrown me off as well.
[ggeh44a] (score 1, diepte 5 OP) Yeah I dunno, enough for me to feel is all I know
[gg5ljr0] (score 1, diepte 1 OP) Nope not the insole, it’s the shoe itself.
[gg346mk] (score 1, diepte 0) Last year's model has no arch support. I wish I could say the same about this year's trail gloves.  Do the right thing, merrell!
[gg5lqrr] (score 1, diepte 1 OP) It’s not the insole. I took it out, same issue.
[kacxfpo] (score 1, diepte 2) I know this thread is 2 years old but I’ve been trying to figure out why my Lems Boulder Boots are aggravating my arches so bad and I’m convinced they’re slightly raised. I didn’t notice it when I was transitioning to barefoot shoes but now wearing them for just a few hours causes pain through my feet!
[gg5lp9r] (score 1, diepte 1 OP) Just because you can roll them up doesn’t mean the arch is not raised. 100% it is raised on my boots. Not by a lot, but enough that it means my weight is going through the arch.
[jz9egu6] (score 1, diepte 1) Same here. I'm not a hard-core foot person ( destroyed my feet long ago from backpacking the Rockies) but when I decided to go low or flat and wide-toe box I started with the Boulders and, to me, are flat. I wore them for the second time to my niece's wedding and was on my feet most of that time. about 11hrs total). No foot, heel, knee, back, and most of all hip pain. I was in heaven. It was dramatic. Look great in black leather! Best shoe I've ever worn.
[gg4bwbw] (score 1, diepte 0) I think you're feeling the arch support, if there even is any, because your arch muscles are underdeveloped. I definitely don't feel anything when I step in my 2 pairs of BBs, but my arch has gotten higher as I've spent more time doing foot stretches and strengthening exercises.
[gg5m022] (score 1, diepte 1 OP) I’ve been wearing almost exclusively barefoot shoes for 6 years so my foot is probably as developed as much as it’s going to be. I don’t have this issue in any of my vivos. 100% the arch in this shoe is raised. Perhaps I have naturally low arches, but as I said it’s not an issue in any of my shoes that are actually flat.
[gg5nts3] (score 1, diepte 2) Too bad, then. Vivo offers boots, which might be better for you. I think my arch isn't supported in BBs, but I have medium-high arches and a somewhat thin, long foot. Not all shoes will fit all people. Hope you can return them!
[gg5nyi3] (score 1, diepte 3 OP) Alas they were eBay but I’ll see if I can pass them on and she’ll out for some vivos tracker.
[ggcl6bx] (score 1, diepte 1 OP) Yes it seems like for many people I guess their foot shape means they don’t feel it, my feet are perhaps too flat or something so they’re just not going to be for me.
[oe8t0op] (score 1, diepte 0) This post is sold old- but i still want to validate it. I just got my first lems to try (primal zen) and was so bummed about the arch contouring. Even without the insoles, the arch contour presses firmly against my arch and is so uncomfortable.
[ohdc1yo] (score 1, diepte 1) Which color of the zens did you get?
[ohfavq4] (score 1, diepte 2) I tried the Asphalt w8 & w7.5

=== THREAD 17perxf ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-11-06  SCORE: 7  REACTIES: 33
TITEL: Looking for insoles for my condition
POST (source_id=post):
My job requires standing on concrete for hours at a time. There are black rubber mats that I try to stand on, but that hardly helps. I had great luck with Dr Shulls in the past, but I was wondering if that's really the best brand?

My feet have been aching lately. Mainly the soles of my feet, I'm guessing low blood circulation because they are suffocated.

I don't expect soles that literally last for life, but something that'll last a year or more.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k84vvn0] (score 26, diepte 0) Go get yourself some professional orthotics from a foot doctor, serious gamechanger and absolutely BIFL. I've had mine resoled once already and they can keep doing it over the years.
[k84th2w] (score 15, diepte 0) Superfeet have been awesome.

They are not super soft, squishy insoles. They are hard inserts that act as an extra arch. I used to have be on my feet for 6-8 hours per day and those were my lifesaver.
[k85rwcf] (score 5, diepte 1) I wear out a pair of orthotics a year...  

Where do you get BIFL orthotics?
[k850yp1] (score 4, diepte 1) Was going to post this. 6’, 220 lbs, and put a pair of the green ones in every pair of shoes I buy. 
On my feet 8-10 hours a day.
[k85s9w5] (score 3, diepte 1) I use superfeet too and have for years.  They have a hard cup for the heel that make you land your foot properly so your shoes wear evenly and it is good for you back.  I use the Berry.  My typical day is about 11 hours on a concrete floor.  Been using them for about 20 years now I would say.
[k8547cq] (score 3, diepte 0) I have prescription orthotics.  If it's in your budget, this is the way to go.  Can't beat a custom fit!

Many running shoe stores will do a gait analysis and be able to fit you with an orthotic that is right for your specific feet even though it's not for running.  It's usually free of charge.  

Superfeet are a good, affordable brand to check out too.
[k851afx] (score 2, diepte 2) I had to do the “easyfit insoles” for some of my dress shoes where I couldn’t remove the original soles.
[k8585tm] (score 2, diepte 1) I've done so much hard work wearing Superfeet insoles. I like the Blacks because I have flat feet. They are also low profile if the shoe doesnt have a lot of space for an insole and the other colours are a bad fit.
[k85lg1a] (score 2, diepte 1) This. Maybe combined with Magnum or other military boots that help your ankle hold you up too.
[k86276u] (score 2, diepte 1) Interesting. I've worn powerstep inserts for years, which basically looks the same for the arches but without the cushoning for the heel. They've been game changers for my flat feet, but wouldn't be comfortable for all day foot work. I'll have to check out superfeet.
[k85gwqn] (score 2, diepte 3) I got just orthotic sole inserts and they work great and last hundreds of miles of running
[k85xfuf] (score 2, diepte 2) From my foot doctor. They replace the fabric (soles) when worn down but the base of it has lasted 4+ years, re-soled them a few months ago.
[k84whiy] (score 2, diepte 0) while expensive, nicks boots seem to be very high quality and have amazing arch support

r/NicksHandmadeBoots
[kwobj8y] (score 2, diepte 2) Doc Miller
[k84t1oo] (score 1, diepte 0) Maybe ask the folks in the boots sub?
[k86hxvt] (score 1, diepte 2) Yeah blacks were my insole of choice for work dress shoes especially.  Also flat footed.
[lm7g02v] (score 1, diepte 3) Orange for me.
[k856ubd] (score 1, diepte 1) I don't really think they are BIFL. The plastic on them degrades over time and doesn't provide as much support. Plus your foot does change and you may need new ones made periodically. I get new ones every 5 years or so.
[k85cvca] (score 1, diepte 2) Well 5 years is pretty good, way better than what you can buy commercially. I've had my 2 pairs over 4 years and just got them re-soled a few months ago so they're good as new.
[k85yvip] (score 1, diepte 3) Your's have lasted a lot longer than the ones I got from my Podiatrist.
[lpup9bi] (score 1, diepte 3) How much did they charge to get them re-soled?
[k84y8hz] (score 1, diepte 0) Check out Aetrex insoles - they have a variety of options, and are excellent quality. Superfeet are good, too (I think Aetrex actually makes them).
[k855eil] (score 1, diepte 0) Anti fatigue mats are way more effective than insoles.

Regardless, I would say it depends on your natural arch. High arch? Flat foot? Someone mentioned superfeet, they have different options for different arch heights.  I tried a couple before I found the one that felt best for me. Note that they DO require a fair bit of room in your shoe/boot to fit and not feel cramped.
[k8574ly] (score 1, diepte 0) Footprint insoles are really good and last a really long time. They are designed for professional skaters and are impressive.
[k859rk3] (score 1, diepte 0) None. A year is pushing it for most materials. Even the midsole of your boots/shoes won't last that long. Much less if EVA and not PVC. 

But try Spenco insoles. 

Or a gel.
[k85s66v] (score 1, diepte 0) Your lifelines, in order of worth a damn:

1. See a podiatrist.  Get an evaluation.  They, aside from a physical solution, can/will recommend orthopedic insoles.
2. There are feet/shoe stores that do custom insoles.  These may or may not be as good as Dr. prescribed insoles but they are a good half step.  Puns are fun!
3. www.superfeet.com and other online insole places are a thing.
4. All other options are akin to stuffing your shoes daily with twinkies.
[k85wmnv] (score 1, diepte 0) I'm on my feet all day walking about 8 miles per day, carrying boxes about half that time. About 6 years ago I got custom orthotic inserts from a foot Dr, zero drop shoes, and take a few seconds every so often to stretch my legs and toes and do leg lifts for few steps to keep the blood moving. Feet haven't hurt since, after years of constant pain.

I'm lucky that my insurance now pays for two inserts per year, but even if they weren't covered I'd buy a new pair when needed they help so much
[k85y0i6] (score 1, diepte 0) While insoles offer a short term solution, depending on the job it might be better to get new shoes. There's a reason why many construction workers love their moc toe boots, comfortable and supportive. Many higher end ($250+), have leather insoles, cork fill, and a softer outsole. Leather and cork will match the shape of your foot as you wear them.

Red Wing used to offer a "custom" insole that had to be baked in the oven and stepped in to match your foot shape.
[k863ajr] (score 1, diepte 0) Check out the book whole body barefoot by Katy bowman. With strengthening and wearing a product called correct toes, I was able to heal my feet to not need orthotics. 
For long stretches on concrete, compression socks can help
[k86bp4m] (score 1, diepte 0) Sore Dawgs insoles have been great for me. Not BIFL of course. But excellent quality.
[k86buae] (score 1, diepte 0) superfeet!
[k86supa] (score 1, diepte 0) More than insoles, what has helped me is wearing calf compression sleeves/socks. I prefer the sleeves because I don’t want them over my actual socks. It’s a DRASTIC difference in how
I feel when standing long periods
[kwnwntl] (score 1, diepte 1) I know this is an older post but which calf compression sleeves do you wear?
[kwoiwu0] (score 1, diepte 3) Thank you
[k87s3t2] (score 1, diepte 0) Check out sheepfeet if you have the coin.  They send a kit to take a mold of your feet and build the insert from that.

Otherwise I really like the sole brand moldable.  I use red but blue is thicker.
[k89k84b] (score 1, diepte 0) What sort of shoes are you wearing, and what OUTsoles do they have? Are they the correct size/width for your feet?
[k89w5ge] (score 1, diepte 0) I have a different perspective to offer.  


I personally disagree with the idea that we need shoes that support and conform to our feet and would highly recommend strengthening your feet. It will take time, but working your way to wearing barefoot/minimalist shoes will make them stronger and more resistant/tolerant of fatigue. I work in a warehouse and while I don't wear them every single day, I do walk around all day, a lot of standing, and my feet never get tired. I've even gone hiking for several hours along the Appalachian Trail in barefoot shoes and didn't have any issues other than the occasional sharp rock. I personally wear Wilding shoes, and if I'm not wearing something minimalist its a pair that at least has zero heel drop.  


By the way, aching in the heel and sole of your foot is a common indicator of plantar fasciitis and that can take months to fully recover from. Hopefully that is not your case.
[k8c2c3d] (score 1, diepte 0) This is one of the occasions I wouldn't recommend BIFL.

You can get hard rigid custom moulded orthotics, which will last a life time, but at a significant cost. They also won't give the comfort factor you are looking for as they are rigid. You'll also have to move them between shoes as you only get one. 

Having read a bunch of research papers on the topic, I swear by a brand called Formthotics. They are made of a different material from other orthotics which mold to your feet to give support and comfort which is unmatched. I now have them in a few shoes.

I find they outlast a couple of pairs of shoes for how I use them.
[k8dqi7e] (score 1, diepte 0) There are definitely better brands than dr. scholls! I've tried every brand of insoles on the market . Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and nearly immediately my foot pain went away (& back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[kfd4drz] (score 1, diepte 1) Don’t listen to this guy, he’s literally the founder of Fulton. Look at his account before he hides his recent posts. He’s commenting on tons of posts, pretending to be a satisfied customer—trying to trick people into buying his products. Shady stuff, I wouldn’t trust him or anything he’s selling. Clearly deceptive.
[kvitcmf] (score 1, diepte 2) Probably a bot.
[lpuok7q] (score 1, diepte 0) From what you are explaining, it appears that you are likely suffering from Plantar Fasciitis, which is the inflammation of the tissue that runs across the bottom of your foot and can cause this sharp pain. However, you might also be suffering from Flat Feet, Mortons Neuroma, or even early onset peripheral neuropathy. 

If you go with Dr. Scholls or one of those over the counter options, you are not going to see any relief. Over the counter insoles are what's known as 'accommodative'. As in they will accommodate the foot in its current position, like a cushion. This can maybe temporarily help with relief, but not the root cause of the issue. 

For a serious solution, you need 'corrective orthotics'. These orthotics actually correct the underlying issue by offloading pressure from problem areas and fixing abnormalities in the gait. 

Your best bet is to go seek a professional, either in person or online. They will be able to learn more about your condition and make a determination. I would be sure to check with your provider to understand how long the orthotics will last. Most have top layers that will start to come apart within 2 years. If the orthotic is made from some place like Langer, they will charge you to re-do the top layer. However, another place like Stride includes free top layer replacement. Most orthotics will last a life time if well made, it's the cushion and glue that starts to be the issue.
[lpuqtdh] (score 1, diepte 1 OP) To be honest Dr Scholls and the rubber matts together seemed to have helped. I have forgotten about this post and haven’t had that sole pain issue as long as I remember.
[lpvyb0r] (score 1, diepte 2) Oh, it really helped

=== THREAD 4dpiib ===
SUBREDDIT: r/Frugal
DATUM: 2016-04-07  SCORE: 40  REACTIES: 33
TITEL: Really durable walking shoes / boots?
POST (source_id=post):
I've really stepped up my walking game in the last six months - primarily to lose weight, but I've been saving up the money I would have spent on bus fare (not to mention food), and it should pay for a shiny little reward when I hit my goal.

Walking 20km (~12 miles) a day is hell on my shoes, though; the ones I bought soon after starting are already pretty beaten up, and I don't want to throw good money after bad.

I usually wear something between walkers and trainers, but despite being comfortable, I'm just not getting good value out of them.

Any recommendations for something designed for ongoing heavy wear? (I have big feet too, which excludes so many options...)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d1tdm9s] (score 14, diepte 0) The reason that the rich were so rich, Vimes reasoned, was because they managed to spend less money.

Take boots, for example. He earned thirty-eight dollars a month plus allowances. A really good pair of leather boots cost fifty dollars. But an affordable pair of boots, which were sort of OK for a season or two and then leaked like hell when the cardboard gave out, cost about ten dollars. Those were the kind of boots Vimes always bought, and wore until the soles were so thin that he could tell where he was in Ankh-Morpork on a foggy night by the feel of the cobbles.

But the thing was that good boots lasted for years and years. A man who could afford fifty dollars had a pair of boots that'd still be keeping his feet dry in ten years' time, while the poor man who could only afford cheap boots would have spent a hundred dollars on boots in the same time and would still have wet feet.

This was the Captain Samuel Vimes 'Boots' theory of socioeconomic unfairness.
[d1thx07] (score 5, diepte 1) But really, I like Red Wing work boots. I've got a pair I've had nearly ten years, and another that's about six years old. Their hikers, I don't know much about, but I do have a pair I bought last year; still look brand new, but they don't get nearly as much wear time as my work boots.
[d1t6kfy] (score 3, diepte 1 OP) I was thinking of how the uppers tend to fall apart so damn quickly, and how you can't feasibly resole the things.

Actual honest-to-god boots, maybe?
[d1tn52t] (score 3, diepte 0) Crash on launch every time, Android Ver 4.4.2

edit: reboot did not resolve the issue
[d1tnf5z] (score 3, diepte 1 OP) Wrong thread? :D
[d1t8kkn] (score 2, diepte 2) get decent leather boots, and get them repaired when they need it, rather than buying new ones.
[d1tg6w7] (score 2, diepte 1) Frugal =! Cheap
[d1t9ddp] (score 2, diepte 0) You're just walking, not going on a run? I'd check out /r/goodyearwelt. They'll be expensive to buy but you'll have them pretty much forever.
[d1tadqe] (score 2, diepte 0) Quechua shoes have always done me well. They're a very well respected French brand which owns a significant portion of the European market. They make a lot of outdoor stuff and I've never seen a bad review for their quality.

Could run you up to around £50 ($70), though there are cheaper models available but may not be waterproof etc, but will last and last.
[d1tds16] (score 2, diepte 1) I love New Balance. I bought a pair a few months ago to replace the junky ones I got from WalMart. They're still in great shape. I wear them all day, as I'm a house cleaner, so up to 10 hours a day. They've done really well in the snow, keeping my feet dry and warm (aside from when I stepped in the puddle :( ). Highly recommended!
[d1tgabv] (score 2, diepte 1) Zero boots or shoes last 10/years when you are walking 12/miles a day.  The good boots last 2 or 3/times longer. 


I like my Columbia hiking shoes, I play disc golf and I am very hard on them.  Sneakers were burning out after 3 months, but my Columbia's are 6 months old and still no hole in the sole.  

I find them on sale, and can use kohls cash.   40-50$ range.
[d1u0q5g] (score 2, diepte 1) Was actually just talking about this situation with a coworker. I saved up and spent money on some Allen Edmunds finally - and with care they should last me 20 years - rather than Clarks or whatever barely lasting a year...
[d1tni2d] (score 2, diepte 2) Hah!  I blame morning.  Thanks for letting me know *smacks head*
[d1td0qg] (score 1, diepte 1) They are stocked in Decathlon btw.
[d1tb7r5] (score 1, diepte 0) I have some Berghaus Explorer ridge. They're more for hiking but are easily the best things I've had on my feet and more comfy that most of my trainers.
[d1tbp1p] (score 1, diepte 0) Most of my work shoes are old school trainers by New Balance. They have certain models that go up to size 18EEE for $60 on amazon.  My partner is in Health care, working 12 hour plus shifts and only wears New Balance Trainers for work. I am a big guy with back issues. They take a pretty decent beating.
[d1thr2n] (score 1, diepte 2) Don't you know that you can find anything on the streets of Ankh-Morpork
[d1tlwqd] (score 1, diepte 0) I have a pair of Justin Work boots, snagged them at a Zappos outlet for $60 I have had them going on 4 years and they still look great.  I wear them to work(office Job) as with long pants you can't tell they aren't a dress shoe and unless I am wearing shorts everywhere else as well.  Any good quality leather boot will last if you take care of them (condition/polish/repair when needed). After 4 years of daily wear though I would definitely recommend them if you are giving boots a thought.
[d1tnf3f] (score 1, diepte 0) I've been happy for years with the New Balance Country Walkers. They cost $100+, but fit well and last a long time. 

ALSO, you could get some resoling material and put that on the shoe before you start using them. I have not done this, yet, but that's what I plan to do.

I do walk about 3 hours a day.
[d1tszhw] (score 1, diepte 0) Dang, when most people say they're "walking," they mean maybe 2-3 miles a day, but you're really cranking it out!

Are you on pavement mostly or on softer surfaces?  If you're on soft surfaces, you might try one of the more substantial models of trail running shoes.  So far I've gone through numerous pairs of Montrails, Patagonia, Columbia, North Face, Salomon, etc.  The most durable model for me so far has been the Montrail Mountain Masochist, which I used for trail running/hiking all over Utah, Arizona, and Colorado one summer. 

The only thing is that if you're mostly on pavement, the aggressive tread of trail running shoes tends to wear out quickly.
[d1tt67b] (score 1, diepte 0) They make these up to a 15.  I am a hardcore fan for their durability.  I generally walk about 4.5 miles/day and have had pairs last me 5 years.  They are super comfortable right out of the box, too. Their only downside is that I seem to get no traction on smooth and wet surfaces (so like a wet tile floor or a wet metal road plate)

http://www.merrell.com/US/en/jungle-moc-waterproof/16959M.html?dwvar_16959M_color=J52931#cgid=men-featured-best-sellers-footwear&start=1
[d1tu1ih] (score 1, diepte 0) KEEN is a US Brand to consider.  The 2-3 pairs I've had in the past 15 years wore well (hiking and daily use) until the soles were treadless.  

In general I tend to favor VIBRAM soles on shoes.  Typically shoe repair places are able to replace them to get more overall life from  a shoe.
[d1u8aid] (score 1, diepte 1) My Keen's are my favorite hiking shoes. I forget which model they were but they were quite wide so my toes could spread out (ahhh). Very durable yet low friction material so I didn't get any blisters at all.
[d1u4ksx] (score 1, diepte 0) I have a pair of asics gel kayano or w/e. They where around $100ish. I have had Nikes, Adidas, etc and this ones are the best. I use them for work everyday they are absolutely the most comfortable shoes I have ever owned. When I walk it feels like they give me an extra boost so I don't feel as tired. (I walk around all day)

I use to have to use gel insoles with my Nikes but not with this shoes.

I also use them for running since that's what they are originally meant for. They are black so even if they get dirty it doesn't really show. 1 year later and they still look great so they can take a beating.
[d1y76ze] (score 1, diepte 0) Thrift stores! Go find some boots/shoes and give them a try. $8.
Also: "Buy cheap tools. The tools that break, replace them with quality tools" applies here.
[d1t9w8z] (score 0, diepte 0) Dr martens. All the Mormon boys I know get them to go on their missions. Those suckers last through 2 ish years of walking on those boys.

=== THREAD 1qr8giz ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-01-30  SCORE: 3  REACTIES: 33
TITEL: wide toe area, i need a 4E INSIDE 4.25" wide steel toe :(
POST (source_id=post):
my feet are literally disfigured from shoes. Lame, size 11, 4-6E. 

 i am wearing a 12W boot at work and the steel toe inner area is like 4". with calipers, my foot when i open the toes straight is 4.25" wide. i am in PAIN, numb foot when at work (machinist). at this point im wearing sneakers, osha be darned, nobody has what i need and my feet are literally screwed up now from it. work also requires full leather and that really cramps me. 

  
nobodys Wides are wide enough. even the king toe redwings are terrible narrow for me. 

  
i have seen ortho shoes that say 4-6e but why dont they tell you the ACTUAL WIDTH?!  whoever made this was really lacking with a number.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o2mfg1a] (score 5, diepte 1) Pretty sure they meant 12 wide, not 12 womens.
[o2mh7no] (score 2, diepte 2) Yup, that’s what I’m thinking too - just wanted to make sure lol

I’ve had guys make that mistake before at my shop thinking the W means wide for boot sizing… just covering bases that’s all
[o2mmmwf] (score 2, diepte 0) Jk boots they have 5e widths
[o2mpa6p] (score 2, diepte 0) Hav you tried keen?
[o2re2wi] (score 2, diepte 3) My Keen wides are comfy. I also had luck with Carolina but my feet aren't super wide.
[o2muu4l] (score 2, diepte 0) Coworker uses this company. https://www.wideshoes.com/MENS-BY-CATEGORY-C211.aspx?gad_source=1&gad_campaignid=3047287&gclid=Cj0KCQiAyvHLBhDlARIsAHxl6xolWJRBtuM_qzDqqhy9Thm7Fo_25BMlFiGRuCy4PKyng6lgs3sEUCwaAhq5EALw_wcB
[o2socn4] (score 2, diepte 1 OP) they were narrow for me 😂 draw a rectangle, thats what my show box needs to be like. like look at flippers, how they get wider towards the end. thats me 😂
[o2mj8ah] (score 1, diepte 3 OP) when would W ever mean womens in a mens boot lol. i couldnt even try on a womans show 😂
[o2ml6sk] (score 1, diepte 4) As a mentor & block release professor within my trade... I'm sorry but I deal with a lot of pedantic stuff like that that can and has buggered people up. Being specific helps. CAT mens CSA boots on [Amazon.ca](http://Amazon.ca) all list in womens sizes. If you're not careful or paying attention you'll end up with a 10.5 when you ordered a 12W, etc. 

When I teach trade practices class and get level 1 noobies to start boot shopping, I see this shit happen all the time man. That's all. Nothing against you or your intelligence. It's part of keeping it simple and approaching any problem. Don't jump into the wiring harness for a burnt bulb - check the bulb first kinda thing. 

  
Now, if we could move beyond this roadblack of stupid semantics. What width are your current "12W" boots? I'm assuming 12E, single wide. In the second half of my initial message, have you tried any actual 2E, 3E, or 4E boots? This is where being specific helps both you and the rest of us trying to pitch in their 2 cents.
[o2mlzcc] (score 1, diepte 5 OP) i wear 4e wide marked shoes and boots and they are still too narrrow. my foot at the widest point , first knuckle of big toeto the pinky toe, is 4.25" WIDE. 


extremely, insanely, medical condition, hereditary wide feet.
[o2mnhhq] (score 1, diepte 6) Here’s the thing

I’m wide footed too, as I said. From knuckle of big toe to pinky toe, I’m 4-3/8”. If I measure from bunion to pinky I’m 4-3/4” to 4-7/8”

I fit a 2E or 3E boot just fine like this with my ridiculously wide feet. On a brannock scale my width is 3E, despite the physical width measurement being longer than your own 4-1/4”

What are your current work boots you’re using?

https://preview.redd.it/hjcwmd4mkigg1.jpeg?width=3024&format=pjpg&auto=webp&s=6117c841c058a09b67eeb8a0033f90a5ed44c00f
[o2r6nzm] (score 1, diepte 1) JK widths are not comparable numerically to other manufacturers widths. A 5E from JK would most likely be too narrow who is claiming a Brannock width in the 4E to 6E range
[o2rxb22] (score 1, diepte 2) Yeah I'm a 5E brannock at 4.75 inch width and the 5e width of Jk fits great with a little room to spare... the lengths of JK boots is where things get a little sketchy and you gotta do your homework to get it nailed down they aren't more narrow then brannock they are in fact slightly wider
[o2rxefo] (score 1, diepte 2) Let me say though that the smaller widths have seemed to be off though
[o2mmxfr] (score 1, diepte 0) I was 12 E2 in red wing always tight in toes but 10.5 5E in JK is perfect as is 11FFF in Nicks boots
[o2n4b6u] (score 1, diepte 1 OP) in the stores the normal keen shoes are very narrow! merrills and sketchers and wal mart/brahma is about all i can do anymore
[o2oc4ji] (score 1, diepte 2) Keen has wide sizes.  Have you tried those?  I have wide feet and just bought the Keen Cincinnati in wide.
[o2t3ipl] (score 1, diepte 1) Personally, I’ve tried keen Cincinnati, Liberty, and Gibson.  And my toes constantly rub the safety toes.  They’re just not wide enough for a true wide footer
[o2mqx67] (score 1, diepte 0) They will be pricey and you’ll have to wait but contact franks boots they do fff width and will do some customization to hopefully help you out. I will say it’s definitely pricey
[o2n4ne5] (score 1, diepte 1 OP) ooh thats a good place! thank you
[o2n4w57] (score 1, diepte 2) My first choice would be a pnw. But they aren’t for everyone. I was impressed with their selection
[o2nsyds] (score 1, diepte 0) Go to a redwing store and have them measure you.  They will scan your foot and the computer will make recommendations 

They have king toe H sizing in some of their boots.
[o2snwx0] (score 1, diepte 1 OP) i did that a decade ago and they said they dont have the width i need. their king toe was a joke, way narrow!
[o2tcavz] (score 1, diepte 2) Damn son!
[o2p5y4r] (score 1, diepte 0) I have had the same issue. Bought thoroughgoods with an insane price tag and plan to try and use their warranty to get them to take them back. 

I’m also wearing Carhartt boots now, I’ve been daily wearing them for about two months and they’ve finally started giving a bit in the toe box for me. I think my toe is also just kind of adjusted to the pain but the boots are sturdy and worked in enough now that they’re fucking awesome. Keep wearing the Carhartts, grab a boot dryer from Amazon (mine was $40) dry them every night so they don’t stink (as much) and keep the sweat down. 

Also idk about sizing because I too haven’t found safety toe keens  in store but they have a large selection and have extremely wide boots, I have a utility pair that’s soft toe and they’re wider than hell. I plan one day to get the Cincinnati safety toe extra wide 8” boots
[o2so4ze] (score 1, diepte 1 OP) dude i have hyperhidrosis as well if i could change one thing in my life it would be to have NARROW feet....its painful every step
[o2sbnko] (score 1, diepte 0) Maybe pop into a red wing store and check out red wing king toe’s.

https://www.redwingshoes.com/mens/work/safety-toe/king-toe-02240.html
[o2spj8a] (score 1, diepte 2) I understand your issue, that’s why I suggested them.  I know a few dudes who say their foot would be better wearing the shoebox than the boot itself, but had success with the king toes (in the h width of course)

Bummer these don’t work for you
[o2spnf4] (score 1, diepte 3) Sorry, I just noticed your part of your post saying that these were too narrow, my bad
[o2scdz1] (score 1, diepte 0) Carolina series 28 in 4E were the widest toe box I ever wore
[o2t3b9w] (score 1, diepte 0) Hoss boots. Specifically the oblique toe range.  My feet are 11” long, 4.75” wide at the ball.  I wear the 11.5 4E Hoss Stomp and it fits. (They also come in 6E).  Or check out xlfeet.com
[o2t4bft] (score 1, diepte 1) They’re aluminum toe and not *fully* leather, but mostly.  


On my list to try:
Orthofeet graphite. 
Carets determination. 

Also thorogood genesis range has a nice wide toe box and nano carbon toe
[o2tal5j] (score 1, diepte 1 OP) wow that wide load cap omg that makes me hopeful!
[o2zxuwg] (score 1, diepte 0) Redwing Tradesmen boot line, king toe, and truguard are all seriously wide
[o33odhr] (score 1, diepte 1 OP) king tow was maybe 2e at best. def not a big toe box
[o49wsid] (score 1, diepte 0) My foot is 4.5inches wide and I've been eyeing Jim Green boots. A buddy said they are the best boots he has ever bought. Known for wide toe boxes.
[o2mb3me] (score 0, diepte 0) Wait

You’re a guy, size 11 4-6E, but are wearing a womens size 12 boot and complaining about thickness? Not to be pedantic, just trying to get the information straight.

If your boot is actually a 12W you’re wearing a men’s 10.5D right now… 

I’m a brannock 9.5 3E left, 11.0 3E right. My right foot at its widest measures 4-3/8”. Flat footed, Morts toe/olympic foot where my middle toe is the longest toe. I wear a 12 or 13 in most sneakers so my toes don’t get crunched from how narrow they are

But a RW 2412 in 2E, size 10.5 fits me perfectly. Anything Canada West 3E in size 10 fits me perfectly. For Iron Rangers, Blacksmiths etc - 2E size 10.5 is perfect too.

If I were you I’d try on a Keen Cincinnati or Liberty in 11.0 or 11.5. Those are the only work boots I’ve ever worn where I still had width space in the toe box on my right foot… If you have access to Canada West or can get, check out their 34317 and 34313, they’re the only work boot I can use anymore as a diesel tech without getting shin splints and toe cramps.

=== THREAD c5l7th ===
SUBREDDIT: r/nursing
DATUM: 2019-06-26  SCORE: 11  REACTIES: 33
TITEL: NEW GRAD - These are what my poor feet look like after a 12 hour shift. I’m wearing puma sneakers and they aren’t cutting it. I’m looking for recommendations for some decent nursing shoes. Thanks
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[es2jga8] (score 18, diepte 0) I've tried a couple different clogs, but honestly Brooks running shoes are the best I've found. My feet dont hurt at the end of the day. Also wear compression socks every shift! You probably will have to try a few different kinds of shoe to find the one that works for you.
[es2ljx0] (score 11, diepte 0) Hokas and compression socks! I also rotate between my hokas and asics if I’m working more than a couple days in a row to change pressure points
[es30ng5] (score 6, diepte 1) Brooks Glycerin, laced loosely, with compression socks. Winning combo! Only every once and a while do my feet hurt after a shift, which is soooo nice since I then slip on Nikes and walk 1+ mi home.
[es2pwnp] (score 5, diepte 0) Merrell trail shoes ftw.
[es2ht57] (score 4, diepte 0) The two I see most often that people swear by are the dansko clog shoes and hoka’s. I didn’t like the clogs and was indifferent about the others.
[es2iuh5] (score 4, diepte 0) I love love love my Birkenstock clogs! Hard soles are the best, my feet rarely hurt. A bit of an investment but so worth it!
[es2q66n] (score 4, diepte 1) This, and everyone else who says Brooks. I go through shoes every 3 months usually. With Brooks I can get at least 6 months. Yes they are expensive $100+ but they are comfy. Recently I’ve heard my job will start enforcing “slip resistant” shoes and crocs make a pretty good one. The sizing is weird but I’m getting used to them.
[es2o2t2] (score 4, diepte 0) This is going to be the oddball opinion here, and I always get looks in the floor but I usually wear 6 inch hiking boots when I work. I have it fitted with a custom orthotic I got from my podiatrist. They give my great ankle support, keep my feet dry and some boots are rated as blood borne pathogen resistant. I can run in them just fine too. They are pricey but I’ve had the same pair for about 4 years now and that’s after going through so many shoes to find the right ones. The brand is Merrel boots and the boot is called the Moab 2. 

Also big time use compression socks.
[es2hi91] (score 3, diepte 0) To be honest you need to spend half a day looking at shoes. I'm not talking 2 hours I mean a good 4 hours at maybe academy. I used etinies a skate boarding shoes super soft as the soals were completely foam. But you felt everything you stepped on rocks edges etc but the covering was soft and allowed for plenty of stretch
[es2kisp] (score 3, diepte 1) Yup I agree with this,  Brooks running shoes work great for me with compression socks. Just make sure you're looking at the models.  I've had a couple pairs of Ghosts that the natural feet swelling being on your feet for 12+ hours just compressed too much and didn't offer enough room.  Also if you look on their website they'll give different width options (my feet run very narrow).
[es2skin] (score 3, diepte 1) Honestly wearing compression socks and changing shoes halfway thru the shift is what saves me when I work overtime. I'm nothing fit either (overweight..... but working on it lol).
[es2m0of] (score 3, diepte 0) I'm a bit fan of trail runners with custom orthotics in them.  Also good socks are key.  I'm a fan of darn tough socks.  Expensive but worth it.
[es2oe7k] (score 3, diepte 1 OP) I’m all about the compression socks lol I will look I got this! I’ve definitely never seen a nurse in hiking boots. Thank you.
[es32chp] (score 3, diepte 1) I thought I was the only one!! I bought a pair of Keens (low tops) one winter because of the traction and everyone is constantly wiping out in our parking lot cause it’s so slippery in the winter. I have been wearing the KEENS for probably 6 years now and my feet NEVER hurt!!! Also they last FOREVER! After 2 years the inside still feels like brand new but I get a new pair cause the outside looks a little beat up. Prior to the Keens I used new balance running shoes and could only get 3-6 months out of them. The Keens are more expensive (about $130) but they last for years!
[es3kwie] (score 3, diepte 1) I am a guy who wears boots any chance I can get cause I love the support but was hesitant to boot it up in scrubs cause I never saw anyone else do it. Just need to find a pair that breathes more than my other boots maybe.
[es2rd9k] (score 3, diepte 0) I wear converses with compression socks. The socks make all the difference- my feet are a swollen mess otherwise no matter what I wear. They swell in running shoes, hiking boots, clogs. I wore clogs in nursing school and could hardly drive home after clinical. So pretty much whatever is comfortable plus good compression socks. I wear Sockwells!
[es3qftf] (score 3, diepte 0) Hoka are great shoes. A lot of nurses at my hospital are wearing them
[es2h35x] (score 2, diepte 0) I personally like my Asics orthofit shoes (as a PCT) and I have a pair of sneakers from champion that has memory foam. If my feet start hurting I will switch my sneakers and because of how different they are they relieve any pressure points from the previous sneaker. They both are also very roomy and dont cause friction against my feet. 

Grays Anatomy have decent shoes, however I have very long and wide feet. They rub the sides of my feet raw when I have a very busy day. But many people love them!
[es2oszq] (score 2, diepte 2) It’s definitely not for everyone! But maybe try a pair on when your shoe shopping and who knows? I’m not out there trying to convert but I definitely understand the plight of having painful feet after a 12+ hour shift. Good luck!
[es2prcp] (score 2, diepte 0) I go up half a size in shoes and wear a second pair of socks
[es2v2o8] (score 2, diepte 0) Nike free rn. On my 3rd pair, light and comfy. Also, search the subreddit for "shoes" and you shall find
[es2wr4m] (score 2, diepte 0) News flash there aren’t any!
[es3biyz] (score 2, diepte 0) Go see the foot doctor and get some custom orthotics/shoe recommendations and compression socks.
[es3j5bm] (score 2, diepte 0) A little bit of what everyone said here.  You have to find what works best for you.  I've done ascics, sketchers, merrells, and have settled on kswiss for me.  I currently only have one pair, but really liked having multiple shoes at home to change what I wear each day.  I felt like it gave the most comfort to my feet switching each day.

I have stuck with kswiss for probably two years now, I am on my second pair and they are still going strong.  I am a hefty guy too weighing over 300lbs.
[es508bn] (score 2, diepte 0) Nike Vapormax. 

I always say this on shoe posts: when I wear them, I completely forget I’m on concrete and tiling. With my compression socks, I never get sore feet. Like, ever.

I have the flyknit, but there are more solid top options, too.
[es53hwv] (score 2, diepte 0) I really like my Hoka one ones
[es5hueq] (score 1, diepte 2) Merrel has good boots that are breathable. I’ve tried Danner’s tactical boots in the past and they are very breathable but you have to be careful which type you get. Some can be sent in for repairs and some can’t. The ones that can’t usually are done in about 6 months. I had a set of Irish Setters from Red Wing but again, the boot wears out in 6 months. I used to do a pull on boot from Red Wing too for the longest time and they were super comfy and supportive but not breathable at all. The Merrel boot I use is a good compromise of breathability, reliability, and flexibility. I’m getting ready to go boot shopping again because my pair are starting to give up the ghost but they’ve lasted the longest of any breathable boot I’ve had. I was talking to a cop a few weeks back and swears by Danner’s Acadia boots. I was going to check those out next.
[es4e0qy] (score 1, diepte 0) I feel like working out at the gym is far more effective than shoes or compression socks. Skeletal-muscle pump action blah blah blah. Do some stairmasters, squats, and dead lifts.
[es54qpu] (score 1, diepte 0) “Puma sneakers”
[es5s4p2] (score 1, diepte 0) I use Alegria not to costly (70 bucks) and mine have lasted a long time. They sell the soles by them selves for replacements too
[es6d4x7] (score 1, diepte 0) Pro compression socks and a supportive pair of Brooks sneakers!
[ese82z4] (score 1, diepte 0) Vans leather ... with sport running socks- they Obsorbe all the moisture and keep ur feet super comfy x, remember to use feet cooling spray before and after shift x
[esebn7w] (score 1, diepte 0) Everyone at work thinks I’m crazy but I wear minimalist “barefoot” shoes by xero shoes. 

It’s obviously something you have to get used to if you’re normally wearing shoes with a lot of cushion but wearing minimalist shoes and letting my feet build their own muscles has helped with both my back and foot pain.

=== THREAD 1ejcz4s ===
SUBREDDIT: r/nursing
DATUM: 2024-08-03  SCORE: 0  REACTIES: 33
TITEL: My feet are dying, send help!
POST (source_id=post):
Hi everyone! Obligatory not a nurse but working in healthcare and figured you guys would be the best people to get recommendations from.

I am working as a transporter walked around 8 miles per shift, and my feet feel like they are dying. I currently wear the Hoka Bondi 8s and they are great, but I feel like there is too much support in my arch and not enough support in my heels.

What shoes do you guys recommend? I am not too worried about the shoes being waterproof or anything, but supportive in the heel without too much in the arch. TIA!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lgcnocm] (score 11, diepte 0) Go to a store that does running shoe fitting. They can do some analysis and recommend shoes that will fit your feet, stride, etc. best
[lgcvezb] (score 5, diepte 0) I’m probably in the minority but I wear Birkenstocks every shift and my feet never hurt.
[lgd96i8] (score 3, diepte 1) Haven’t been here yet, but I’ve heard amazing things about fleet feet! They can analyze your feet/walk and it’s for free!
[lgcrhva] (score 3, diepte 0) Get some custom fit orthotics.
[lgctm0w] (score 3, diepte 0) I’ve been wearing Nike Pegasus for years now. Pegasus 41 just released. $140. You can find earlier versions online for cheaper. Best shoe I’ve ever worn.
[lgcw4oq] (score 3, diepte 0) Brooks plus compression socks
[lgcxhk0] (score 3, diepte 0) I wear Oboz hiking boots, Keen Austin hiking shoes before that. 

Also, compression socks will make a difference in your life. Get some.
[lgdbn7y] (score 3, diepte 0) I have to wear Power Step insoles with Hoka Bondi 8s-they're just not supportive enough for me though I like the cushioning. I was a long time Brooks Ariel wearer which is a motion control/support shoe too. I wear Birkenstocks at home, but have to wear a thin cushioning insole if the shoe is the traditional cork sole and not the soft footbed.
[lgdm9nl] (score 3, diepte 0) RN for 45 yrs.  Halfway thru shift, change shoes - different brands.   Changes the pressure points and got me thru busy nights on Cancer Unit.
[lgdvysd] (score 3, diepte 0) Hokas.  Never going back.
[lgcs958] (score 2, diepte 0) Compression socks will change your life, first of all. Get some. For me, I recognize that I have wide feet so I avoid the cute running and walking shoes that everyone wears. My favorite, most comfortable nursing shoes are my crocs, believe it or not
[lgd9vtp] (score 2, diepte 1) Me too!  The only sneakers I wear!
[lgczo2g] (score 2, diepte 1 OP) I wear these outside of work and never considered wearing them to work!
[lgd42pt] (score 2, diepte 2) They have a line for healthcare that are easy to clean and have good grip!
[lgd02a3] (score 2, diepte 1 OP) Will any brand of compression sock do? Or is there a superior brand? I’ve been looking into these too but haven’t pulled the trigger because I don’t want to waste money on some that don’t work well.
[lgd37wt] (score 2, diepte 0) Hoka bondi 8’s are wonderful for prolonged time on your feet
[lgdmxyy] (score 2, diepte 0) I wear KURU's.  Absolutely love them.
[lgh5xh2] (score 2, diepte 0) I was talking to my family about my feet hurting. As a kind gesture they got me some clove brand nursing shoes. I had a negative first impression when I seen all the branding and how they are marketed. But I will say they are some of the nicest shoes I have ever worn and my feet no longer hurt after work.
[lgdr9at] (score 1, diepte 2 OP) I have heard of them! Will have to do some research to find a store/what the process is like.
[lhchz2m] (score 1, diepte 2) I just went to Fleet Feet today and got the free analysis. It was such a good experience. I learned I’ve been wearing the wrong size shoe all these years! Def recommend going to Fleet Feet. They were so helpful and knowledgeable!
[lgd9bia] (score 1, diepte 1) Second the crocs! Absolute game-changer.
[lgd1b4t] (score 1, diepte 2) Generally yes. I get mine from Amazon, they’re reasonably priced. Several brands are out there selling just a few manufacturers stock.
[lgdw7bo] (score 1, diepte 2) I only wear wool varieties because I don’t prefer my feet to smell. Also, some of the cheap ones on Amazon are slick and slippery so your feet slide around in your shoes. I like Smartwool.
[lgdqn4r] (score 1, diepte 1 OP) I love the cushion on the bondi 8s, but they’re not supporting my feet the way I thought they would/want them to.
[lgdwjg6] (score 1, diepte 2) I like the gaviota for that reason. Stability and cushioning. They have many styles. Just because one doesn’t work doesn’t mean none of them will.
[lgd9f21] (score 1, diepte 0) I wear ✨DANSKO✨clogs! 

They are the best purchase I have ever made in my whole life. I know they’re pricey- but they are so worth it. 

Also not a nurse, but a CNA. I do patient transport, and walk all day every day. I’m in a rather large hospital as well- so I’m walking a lot. 

I also wear sockwell compression socks, between the two- I have significantly less foot/leg pain.
[lgdr0jq] (score 1, diepte 1 OP) I never even considered doing this…definitely will look into a second pair!
[lge1x0v] (score 1, diepte 1 OP) What style of hokas do you wear? And thank you for the sock brand!
[lge84o5] (score 1, diepte 2) Gaviota. Because they have the most stability and the most cushion.  They have a shoe finder quiz on their website.
[lgetofi] (score 1, diepte 0) It truly make zero difference what works for others.  Go to a place where they do foot mapping.  Each persons foot is so unique.
[lgfdwnh] (score 1, diepte 0) I use NB Fresh Foam X 1080s. Now I typically wear thongs (flip flops), barefoot shoes and no shoes at all (depending on the context of course). So going to a running shoe is different for me (I did buy them to run). Anywho, after an initial adjustment period (read: a few weeks of shin splints, v painful), these are great. Never have sore feet or legs or anything.
[lgfx1ap] (score 1, diepte 0) I’m an ER nurse and clock in about 23 k steps per shift. I wear doc martins 😂 everyone says I’m crazy, but I love the insole and the ankle support is awesome. I have 13 pairs I just rotate through. I use some nice thick socks and damn I don’t feel them. anyone who thinks “they’re too heavy” is just lazy. I’m a heavy stomper not light on my feet kinda guy and take quick corners so I don’t know it’s what works for me. I’ve tried Nike, crocs, adidas you name it
[lghaevj] (score 1, diepte 1 OP) I have looked into clove, just weary of buying a pair without trying them on first!
[lgidzrb] (score 1, diepte 0) I went to a "real" shoe store and had my feet measured. The shoes I was wearing were too wide and not supportive. When I got a better-fitted pair, the foot pain went away.

Also, compression socks :)
[ljkol9m] (score 1, diepte 0) New Balance 840s are a neutral shoe which supports my custom orthotics . 12 hr shifts

