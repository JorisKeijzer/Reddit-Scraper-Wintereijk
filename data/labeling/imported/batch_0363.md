# Label-batch batch_0363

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
Schrijf het resultaat naar `batch_0363.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 416sla, 3a0dxf, 5s73bv, kw52nv, 1khvbhf).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 416sla ===
SUBREDDIT: r/army
DATUM: 2016-01-16  SCORE: 15  REACTIES: 34
TITEL: Crowdsource: best ways to prevent blisters and/or improve health of feet in relation to road marching?
POST (source_id=post):
Haven't road marched in a while and now that I've gotten back into it I have quickly realized my feet are not up to the task. What have you found to be the best ways to treat and prevent blisters from road marching?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cz047jz] (score 16, diepte 0) I've met Rangers that swear by pantyhose under regular boot socks.
[cz0397e] (score 12, diepte 0) Not marching at all ....easy
[cz04gew] (score 9, diepte 0) Darn tough socks
[cz03igy] (score 7, diepte 0) Compression socks as an inner layer, regular Army socks as an outer layer.
[cz061kx] (score 7, diepte 1) As an alternative to compression socks a thin pair of dress socks will do the trick as well.
[cz041k2] (score 3, diepte 1) Too easy.
[cz03bca] (score 3, diepte 0) Tight boots that minimalize rubbing, thick'ish comfy socks, a nice pair of shoe inserts (I always liked dr scholls), and a waterproof bandages for the heels (i usually like doing this because laces can loosen up sometimes without noticing and your heels can start to rub... its a good proactive measure)
[cz0efql] (score 3, diepte 1) Same thing pretty much, but wearing a pair of your dress socks under the regular socks works wonders. You know, if you don't want to go buy pantyhose...
[cz0nkdc] (score 3, diepte 2) Until you need to buy more pairs, and they replace them, for free.
[cz07yft] (score 3, diepte 0) I've found that putting duck tape on your hot spots, mainly heels and big toes, works perfectly and stays on throughout the entire road march. Also, make sure to tighten your boots.
[cz0cxhe] (score 3, diepte 0) http://www.reddit.com/r/army/comments/1x2e5c/ruck_marching_compendium/
[cz0p6nw] (score 3, diepte 0) Blisters come from friction between your foot and the boot.  Most people have a degree of landing on their heel and rolling off the balls of their feet as they step, particularly when they are trying to walk quickly.  As you lift off to take a step, the stiff sole of the boot will not rise with your foot leading to blisters on your heels.  Tighter fitting boots help.

But, what if we made footwear that flexed with your foot so that there was no friction?  Sneakers rarely cause similar issues because there is a higher degree of flex in the sole.

My solution to not getting blisters is to wear a boot that acts like a sneaker.  I started in the 1st Gen Nike SFB, and moved to the 2nd Gen ones as a result of the AR 670-1 crackdown on unauthorized boots.  I have never gotten any blisters with either of these.  Due to their flexibility, they don't require a break-in period.

Typically I'll wear heavier SmartWool socks for the added cushioning they provide.  I replace my insoles with Superfeet Green insoles for a little more arch support.  The lightness of the boots has an added benefit of reducing leg fatigue over long distances.  Carrying extra weight on your feet, or even lower leg is more detrimental than the same weight higher on your body.

There are other boots on the market that are similar, but that's my recommendation.
[cz0efeu] (score 2, diepte 2) 1 MILLLEE
[cz06aym] (score 2, diepte 2) I've used that trick before too. It's a good one and does a good job keeping your feet dryish.

I like compression socks more because I need to keep blood from pooling in my feet more than I need dry feet, but that's just a personal preference.
[cz0hu78] (score 2, diepte 1) Absolutely the best socks available. I swear by them
[cz0oha7] (score 2, diepte 3) I was more so speaking of just the initial investment which is a lot for one pair of socks.
[cz0qgg0] (score 2, diepte 4) Gotta look at the lifetime cost of some items. $20 is a lot for socks, but after you wear out a $5 pair a few times, you're spending more.
[cz0qy3d] (score 2, diepte 5) Oh I agree. I have 4 pairs of them!
[cz1spr2] (score 2, diepte 1) This is one of the strangest methods I've ever heard but I like it.
[cz0jix0] (score 2, diepte 0) This is admittedly off topic of feet care, and more about junk care. 

For the guys; I've never done well with compression shorts, and boxers ain't doing shit during a ruck. I started wearing running shorts (with built in underwear) as my underwear, and no more chaffing. Consider it
[cz1v6l4] (score 1, diepte 1) This shit works. I did an 18 miler with knee high panty hose. Best decision ever. No blisters
[cz0jiw0] (score 1, diepte 1) I also like to call these go bankrupt socks.
[cz099xf] (score 1, diepte 0) Make sure your boots have been broken in properly. I also like wearing the ACE brand knee support whilst road marching.
[cz0biki] (score 1, diepte 0) Good boots that fit and decent socks.

I'm a fan of the Rocky S2Vs and Fox River socks.
[cz0c1t5] (score 1, diepte 0) Good boots and socks that will keep your feet dry. 
Adding layers, be it pantyhose or compression socks, will create heat by rubbing a mover each other. Those boots need to be properly broken in.
[cz0c3e8] (score 1, diepte 0) Good boots and socks. Change your socks as often as possible.
[cz0cy5k] (score 1, diepte 0) 90 percent of the time, liners like [these](http://www.rei.com/product/627663/rei-silk-one-liner-socks?cm_mmc=cse_PLA_BNG-_-6276630024&CAWELAID=120217890001037224&msid=GXMa4j2B_dc|pcrid|10813457032|&mkwid=GXMa4j2B_dc|pcrid|10813457032) work everytime.
[cz0ezqu] (score 1, diepte 0) So I am almost guaranteed to get blisters on a road march so I go by an old trick my douch canoe PLT SGT taught me. Basically put Vaseline on both your bare feet then socks with more Vaseline on top of the socks. I could not stand that guy but this trick worked wonders and makes ruck marches feel like foot massages. The gel makes a water barrier that keeps your foot sweat from letting your feet rub the inside of your boot.
[cz0jk2i] (score 1, diepte 0) Always powder your feet with baby powder. Cut you nails in a straight line. Have perfectly fitted boots, They have to be a little tight with some breathing room. I always use dr. Scholls insoles and those under armour socks. Don't pretape your feet. If you get a hot spot then it's best to cover it then with a sports tape. (Don't use duct tape it doesn't breath). If you get a blister at the end of the day Lance, drain, clean, and expose to air and always try to keep your feet as dry as possible. If you get sore and start walking funny just go on a little run 1-5 min and you will feel much better. I've completed the Nijmegen four day marches without a single blister, but the best way to prevent blisters and get better at rucking  is by rucking alot.
[cz0nl5y] (score 1, diepte 0) I swear by the Oakley boot sock and boots (although they are not consistent with type) they have padding on the heel and a couple other spots but the rest it almost like a mesh for the rest. Last year I went on a 40 mile walk/March and no rash, blister or discomfort.
[cz0ymje] (score 1, diepte 0) People say certain socks or boots help, but the biggest thing for me is breaking in whatever boots I want to use. My Basic issue boots were the best I've ever used for ruck marches, because I wore them for 2 years straight. Practice is important
[cz19xgp] (score 1, diepte 0) It sucks, but I am starting to think that a lot of this has to do with genetics. I have never had a blister from road marching, even when wearing shitty boots. I know other guys who have 400 different voodoo tricks they do before each march because their feet seemingly blister if you so much as look at them the wrong way.
[cz1ny65] (score 1, diepte 0) I guess im the only one? ... I know where my feet always blister from years of hiking/rucking in the boy scouts. So i always tape those areas up with duct tape(by wrapping the tape around the foot). So for me the back of the heel was the worst area, I would loosely but firmly wrap my ankle up like you would with a ace bandage. And a few other similar applications throughout my foot. For my toes id cut the tape into little sections and wrap it around each one... I wont lie, your foot will get hot, it can be a tad uncomfortable, but if you buy good duct tape, its not gonna move, and even with those aforementioned draw backs id take those over horrible blisters any day.

Now, obviously that wasn't always a thing, when it comes down to it, broken in boots, socks that fit and some super glue is all you really need. Medical grade super glue though, its gonna burn either way, but at least you know medical grade is FDA approved chemicals lol but yeah, as soon as you put some on the blister spread evenly, and it stops burning(i.e its dry), you wont even know you had a blister lol 

Just my crazy ideas, make of them what you will. They've worked for me though.
[cz47pwx] (score 1, diepte 0) Honestly you might just want to do it the hard way and ruck without socks for a bit, fuck your feet up and let them callous.

=== THREAD 3a0dxf ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2015-06-16  SCORE: 31  REACTIES: 34
TITEL: Shoe Science: Hoka One One
POST (source_id=post):
Hi everyone,
we have sort of failed to fully get into the shoe science like we wanted to, but I am bored and wanted to make this post to hopefully answer a lot of questions about the most curious shoe in running.

**A little background:** Hoka One One (pronounced 1 1, formerly pronounced oh-nay oh nay) was designed originally by a couple of French ultra-trail runners who wanted better performance on the hill parts of long trail runs. It has been around since 2010, and in 2013 it was purchased outright by Decker Sports.

**The Technology:** Hoka is obviously known primarily for their maximal cushion soles. They use EVA and RMAT (I don't actually know what that stands for?) to build the most durable and soft combination in the shoe game. I have a friend who runs 100 mile weeks and is a big dude (as far as distance is considered, 6'3", 210 ish,) and got upwards of 800 miles out of one of his models of Hoka. Hoka uses a meta-rocker in nearly all models in order to control your gait from heel to toe, no matter where you strike on your foot. I have found this to be true to an extent in my gait analysis of many customers. They also focus on a wide (and therefore stable) base as well as an active foot frame (think of guide rails, so your foot doesn't fall off to either side easily.)

**My personal experience:** I will be honest, I haven't tested Hoka as much as I would like. I have put at least 30+ miles in 4 models: The Clifton, Challenger ATR, Huaka, and Conquest. (In my store, we also have the Bondi and the Stinson ATR) Most of this has been recent, as I was dealing with an injury that hurt to run on, except for when I was in my hokas.

Favorite: Challenger ATR

- Offset: 5mm

- Heel: 29mm
- Forefoot: 24mm
- WEIGHT:
8.6 oz.. 

This shoe is actually really versatile. I take it on road and off. It is a very similar shoe to the Clifton, but with the added durability and traction of a trail shoe. Super lightweight, controls my gait enough for me to feel comfortable, and separates me from the road and rocks enough to feel no pain in my foot. I will be running this shoe much more frequently in my current rotation. This shoe would be ideal for any distance, but ultras specifically would enjoy the cushion and lightweight combination. I actually really love the tongue on it, but that seems to be the biggest complaint from most people. It isn't cushioned at all there and has caused some problems for customers.

Least favorite: Huaka

- Offset: 2mm
- Heel: 27mm
- Forefoot: 25mm
- WEIGHT:
9.3oz.

The Huaka is supposed to be the first "speed" shoe of the Hoka Series. With the minimal offset, light weight, and firmer cushioning, it is semi-resemblant of a shoe you may consider running a tempo in. I didn't mind the firmness of the shoe, but I didn't feel like it aligned with the rest of the company's shoes (except for maybe the Conquest.) The offset almost felt negative to me, even though they claim it at 2mm. It felt terrible on my achilles and calves. The rocker technology isn't very prevalent in this shoe, I assume because it's more focused on speed than endurance. I had a hard time recommending this shoe to anyone.

**Final Verdict:** I am not going to be a Hoka-exclusive runner, but I do plan on keeping the challenger in my rotation and am open to new models from them.

**Which model should you try?** 

If you are looking for lightweight and soft cushion: 
- clifton
- challenger atr (trail)
- odyssey

If you are looking for a more stable, more durable shoe:
- Conquest
- Stinson ATR (Trail)
- Mafate Speed (Trail)
- Constant (Hoka's first semi-posted stability shoe)

If you are looking for a hoka best on road for the road:
- Valor
- Bondi

Alright, that's all I have for this bad boy, feel free to ask any questions and I hopefully have insight, and hopefully some of you who have tested models can chime in with thoughts also (looking at you, /u/kmm2208 )

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cs89aak] (score 10, diepte 0) Actually, when Deckers acquired Hoka they changed the pronunciation from "Own-ay Own-ay" to simply "One One." 

**RMAT** - Blended densities of EVA foam to allow for less weight with more cushioned feeling. It does feel quite "pillowy" as many customers trying it on for the first time describe.

**Personal Experience** - I probably have 50 miles of running in the pair of Cliftons I own and at least 500 miles of walking. I wear this in store (especially 10 hour Saturday shifts) and for walking across campus to get to and from class. While I'm more of a fan of more firm shoes that allow me to feel the ground a bit more, I'm fine running in the Cliftons on the treadmill or for a warm up or cool down. There is a new update to the Clifton and I prefer this update much more. The padded tongue and more substantial upper is a huge improvement. 

**Thoughts** - It is completely normal to be skeptical when something new and radical comes out in the running world. Initially, I wasn't sure that the HOKA brand would last, but boy oh boy was I wrong. They've been in very high demand in the stores I work at, as well as improving outreach in the elite scene (/u/dtrunsthis and /u/kmm2208 ). I would say if you've been giving the brand any thoughts as to whether or not you should try it; see if you like it for yourself.
[cs877qy] (score 7, diepte 0) Hey, I have never tried a Hoka shoe, as I live in the ass crack of Europe, in Turkey. I want to try them out as I feel that most of the fatigue I get is rooted in the impact my legs have to withstand running on the road. I think I will be buying a maximal pair next month when I'm in Norway. 

However, there is one thing I'm curious about. I won't try to explain it scientifically, but what I'm concerned about with these shoes is that whenever you exogenously (via shoes, mainly) make it easier for your body to withstand the stress that running puts on your legs, don't you also limit the negative feedback your body gets from the activity, and therefore the positive adaptations that are triggered in your body? I realize we already do this by training in shoes that are relatively more cushioned than those we race in, but I feel, from the way maximal Hokas are talked about, that we may be moving into diminishing returns territory.

If running on Hoka Cliftons is like running on clouds, wouldn't that limit the adaptations that would be triggered in my muscles (mainly those in my feet, especially toes), since they don't have to work as hard?

Or is this only for certain types of workout (i.e. long runs, where the main goal doesn't have to do with strengthening muscle tissue, if that even is true?)

Do you guys see any drawbacks to this, or am I way off the mark here?
[cs91qvs] (score 5, diepte 2) fyi, coupon code fb15d knocks 15% off.
[cs8iyns] (score 4, diepte 0) All. 

I sincerely. 100%. Deeply apologize for my lack of dedication to the enhancement of your knowledge of shoes. I have let you down and I apologize. Please forgive me. 

My experience with Hoka:

I bought them to figure out what the hype was. I always told myself I would never cave. I bought the Clifton to use on recovery runs only. I took them out last week for a quick 6 mile easy run. I was astounded. They are absolutely incredible. The upper fits tremendously while providing me with enough room to wiggle my toes. Just picking up the shoe I was convinced they weighed less than my kinvaras. With each step I noticed that the shoe just did what I wanted it to. It was super responsive and zero clunky. I took it to the track a few hours later and did some strides and was amazed that the shoe actually got BETTER with speed. It was more responsive and had more pep in its step. It was unbelievable. My only hesitation with it occurred when I was slowing down from the strides. I busted up my toes and got some subungual hematomas. But meh. Right of passage. Then. I wanted to take the Clifton out on the trail to see how it performs. It actually was even better on crushed limestone and single track. I was a bit worried because it was so much higher than the kins but I didn't experience anything negative. 

I did a tempo run a few days later in my kinvaras and was worried about the transition back. It was seamless and felt complementary. 

In short, I think this shoe is amazing. I'd recommend it to anyone. It is definitely in my top 3 best shoes ever worn.
[cs8cslc] (score 3, diepte 0) Wow Nice!
[cs8klpz] (score 3, diepte 1) go to runningwarehouse.com they have a few models of hokas on sale for $60 and if you use the code runblog10 it knocks off an additional 10% ( I do not work work for them - just buy everything there)
[cs8prk2] (score 3, diepte 1) My local running store is having an event where a Hoka rep is bringing shoes and you can do a run in a pair of Hokas. They did something similar a couple of weeks ago with Saucony.  You might want to reach out to Hoka and see if there are any similar events scheduled near you in the future.
[cs8nwdl] (score 3, diepte 0) I have put about 200 miles on my Hoka Cliftons and I really still don't know how I feel about them.  I have never changed my mind about a pair of shoes so many times before.

I loved them at first, the cushion felt great and the pain where I thought I might have been developing a stress fracture (the reason I decided to try Hoka shoes) totally disappeared.

I started to have problems with them.  It felt like I was always running uphill, it was too squishy up front and it felt like my toes were just always too high.  This developed into posterior shin splints (first time with shin splints in ten years) and caused me to miss a couple key runs in my training schedule.  I quit running with them for a while and when I reintroduced them I was fine.  They are great for my PF, which I really don't feel at all when wearing them.

As I have continued wearing them I have noticed that the foam on the bottom is wearing away.  It looks like about 1/4" of it has just rubbed off.  I don't know if this is just because I am an under pronator and they didn't really expect it to get wear there, but there's really no reason not to have rubber there.  They also feel pretty flat now.  There's no cushion, no bounce, they are pretty much worn out.  I ordered a clearance pair of Vomero 9s for recovery runs from now on.  I really don't know if I would buy another pair of Hokas after this experience.  Maybe if I could get a deep discount, like 50% off I would buy another pair, but they wear out way too fast to cost as much as they do.

Also, Leo Manzano always pronounces it Hoka "1 1".  I read the same thing about the pronunciation, but I'm not sure if it's consistent.

edit: pic of the foam

http://i.imgur.com/asMWBY6.jpg
[cs8fuj0] (score 2, diepte 1 OP) I think that's one of the biggest questions with this. I think immediately that isn't going to be a big deal. I can tell you from my personal experience, I still get feedback from different areas of my legs. I think it is going to be perfectly fine as a training shoe, and I would just personally have a separate (more traditional?) shoe to do speed work and races in. I don't buy into the shoes ruining any form or anything, and in fact I feel like it has helped me shorten my stride a little bit and run more efficiently in my other shoes. We also see a growing number of elites in Hokas and it clearly isn't slowing them down right now.

A classic school of thought is shoe rotation (different brands or models) will activate different muscles or areas of your legs, which is one reason to always have at least 2 shoes to run in if you have the means.
[cs8fm2l] (score 2, diepte 1 OP) I actually didn't know they officially changed it to One One. That's sad, considering the original phrase means " time to fly" in some foreign language, and is a callback to the original thought of wanting a shoe for downhill running specifically. 

I almost never say more than "Hoka". Also get "hookah" as a pronunciation quite a bit from customers.


The clifton is my second favorite shoe from them, my only problem is it may be too soft for running. I can really feel my hamstrings working 3 times harder than in a normal shoe.
[cs8ggid] (score 2, diepte 2) Yep, it's a fun bit of trivia to tell customers while there is idle time during a fitting. I believe it is from the language of the Maori people who live in New Zealand. 

If you're able to, try the update. They felt a bit more firm to me.
[cs8gumy] (score 2, diepte 3 OP) Our store hasn't gotten them yet. They released the shoe early but they re still sending us Clifton 1 for some reason. They have some real issues with supply and demand as they are expanding so rapidly. I see they also padded the tongue, which is going to make people happy...
[cs92bbo] (score 2, diepte 4) Our owners are 100% opposed to bringing in the shoe. It's actually pretty annoying. They are convinced that the shoe forces people into extreme supination and causes injury at the same rate as the shape ups.
[cs8gijb] (score 2, diepte 2) [Here's a video review](https://www.youtube.com/watch?v=Q6PBBjrpq4k) from GingerRunner.com.  I think they might have discontinued the shoe (?) - I got mine from runningwarehouse.com for $50.
[cs8fhk4] (score 2, diepte 0) Main thing stopping me from trying Hokas is the price. I don't have the cash to drop $120+ on a pair of shoes I may hate. I'd also feel ridiculous running in them. I don't do ultras or run huge mileage so I feel like they aren't necessary.
[cs8i7k2] (score 2, diepte 2) I'll keep an eye out, thanks. I'm curious to see Hoka spikes/flats. I wonder if they'll have more cushioning than your average spike.
[cs8grvm] (score 2, diepte 0) What what what? I LOVE my Huakas. In fact, I just messaged a dude from Hoka yesterday and he's sending me another pair!

I alternate them with my Nike Frees and it's a match made in heaven! All slow, easy, long stuff in Huakas, all fast efforts regardless of distance in Frees.
[cs8v8li] (score 2, diepte 2) Haha, it's okay. My store doesn't carry them,  they special order them for me. But this next pair is free cause I met an awesome guy high up at Hoka!
[cs8uizx] (score 2, diepte 1 OP) You're too efficient for your own good!

You should contact them and let them know, and maybe try to squeeze a replacement pair out of them. I think the Challenger atr has a more durable sole, although it has trail lugs. But I have a more standard gait and have not put near 200 miles on it.
[cs8q5b1] (score 2, diepte 0) Just did my first run in a pair of Challenger ATR today. I've been doing trail runs in Nike Free. The Nike weren't cutting it and I was going to get a pair of Nike trail shoes that are similar to the Free but decided to give Hoka a try.  

I've only done 4 miles in these shoes so I don't feel like I have enough knowledge to write a review but I was barely a mile into my run when my feet started becoming very uncomfortable. My feet were burning up, sweating. I haven't experienced that in a long time and today was a cooler day (temperature wise) than it's been recently. It has me a little concerned.
[cs9mnvt] (score 2, diepte 1 OP) You would definitely be cushioned enough in the Challenger. The benefit to the stinson is extra durability and maybe slightly more support. If you like the feel of the challenger better I say go with it, it won't die after one trail race.
[cs9vo37] (score 1, diepte 1) I agree with i_spit_hot_fire, you would normally use Hokas for easy and long runs. The primary goal of such runs is improving the energy systems in the body, not building muscle. If Hokas allow you more "time on feet" and faster recovery, that could be a net positive.
[cs8f7gj] (score 1, diepte 1) I run in higher cushioned shoes and was open to Hoka the last time I was looking. I tried one model on in store and passed. I don't remember which one it was as it was months ago but I can share what I didn't like about it. 

When I put it on and stood up I immediately didn't like it. It was the meta rocker described by OP. I felt like my foot and ankle were forced into a specific motion mechanic with each step, one that I wasn't used to. I felt like my foot was locked into position with minimal flex in the shoe as I rocked forward onto my toes. Instead of the motion and flex being distributed between my toes, foot, and ankle, my toes and foot were locked in place and all the motion in the footfall and push off was being forced into my ankle. It was an awkward feeling for me. Maybe that's something you get used to or is less of an issues for others.
[cs8g3gw] (score 1, diepte 2 OP) It's definitely something that takes some getting used to. The first two times I ran in a Hoka I dismissed them for good, but I gave them a third chance and now I'm in (to an extent.) They definitely still do not work for every body.

I have had many customers stand up and immediately be confused by the rocker (falling backwards sensation) but once they get a short run in they are more receptive. There is definitely little to no flex in the shoe, even the softest models.

Thanks for your experience!
[cs8fbuv] (score 1, diepte 0) I have 10 miles in a pair of Rapa Nui 2 Tarmac, and am not sure how I feel about them yet.  I can confirm that they definitely change your gait compared to a shoe with mild support (I do most of my road miles in NB 870v3).  I have some mild soreness in random places, which was a little surprising but makes sense considering the information in this post.

I bought them to see if the cushioning would help in a 24 hour race I'll be doing later in the year that takes place mostly on crushed cinders.  The jury's still out on that until I can take them out for 20+ miles, but I am not counting on doing that for another month or two.
[cs8g7bd] (score 1, diepte 1 OP) Awesome! Get back to us on that, I have no experience with that model personally, and it isn't on Hokas website!
[cs8ggs0] (score 1, diepte 1 OP) That is definitely tough, they don't have any "lower end" models like many competitors. I am curious to see if they ever jump into that realm, and if they can keep it high performance at that price point. The Clifton 2 is coming out just now, so maybe keep an eye out for discounted Clifton 1 if you are actually interested.
[cs8n5vw] (score 1, diepte 3) From what I've heard, no.  Hoka maintains that they are a performance brand, not just a max cushion brand. I think Sage Canaday raced LA in the Huakas but somehow shaved them down, I imagine their race shoe would be similar, same cushion, maybe less of it.
[cs939ln] (score 1, diepte 3) You sir, are the man
[cs8um2f] (score 1, diepte 1 OP) Ha, sorry. They just didn't work for me, but I'm glad to see they have a place. They didn't work too well in our store. I just really disliked the feel of the transition in that one and the cushioning was too hard for me to be that separated from the ground.
[cs8llz4] (score 1, diepte 1 OP) Awesome insight! No worries on being busy. 

People are always worried about the ankle stability on uneven trail with hoka, but you actually sit so deep in the shoe that it isn't generally a problem. Glad you found that out! A killer shoe to have in rotation.
[cs9d6st] (score 1, diepte 0) I have a very specific question: 
I want to try out hoka, and I want to do it with a trail shoe for longer training runs and more specifically for a 50k trail race (NDURE trail 50k, Denmark). 
I considered the Challenger ATR, but at Au Vieux Campeur in Paris they recommended the Stinson ATR for those kind of distances. Where they correct? I believe the Challenger ATR is much lighter which I would like, but will it be cushioned enough for 50k and similar distances? 

thanks for the good reads.
(2 reacties met lagere score weggelaten)

=== THREAD 5s73bv ===
SUBREDDIT: r/hiking
DATUM: 2017-02-05  SCORE: 230  REACTIES: 34
TITEL: Summitted Table Rock in Pickens, SC yesterday! 3k feet elevation change in 3 miles :)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ddcw4u0] (score 12, diepte 0) Nice to see someone hiking in my state! Way to go!
[ddczd54] (score 10, diepte 0) Just an observation, but the picture looks like you have a huge boner
[ddd3t3h] (score 8, diepte 1) When engaged in strenuous activity certain parts of the body can become engorged. It is not sexual it is just a hiking boner. You can try and ignore but you should never act like you aren't impressed!
[ddcwj39] (score 5, diepte 1 OP) We drove 8 hours from Charleston to hike for 4... WORTH IT!
[ddczn7y] (score 5, diepte 4) 🤔 Consider hiking Black Balsam, Max Patch, or Roan Mountain. All three of these are excellent examples of North Carolina Balds. High mountains with low grass atop which makes great views. It can be very cold up top so check the weather and pay close attention to access issues. 

Note: I've not done Roan Mountain, but I'll be there next week!
[ddcy2ag] (score 5, diepte 1) Same. I'm going to bike today in DuPont
[ddcy7oa] (score 4, diepte 0) Best hike in SC by far!
[ddcwzvl] (score 3, diepte 2) I'm in cola, so I understand the driving struggle, we just wind up driving to NC. 

Either way congratulations!!
[ddd3tpj] (score 3, diepte 1) Definitely stuffing with tube socks. These people set too high of expectations for the rest of us.
[ddd7nkk] (score 3, diepte 1) I thought I was going to be making the same comment. Thank you for pointing this out. It should be the top comment because, well, boner.
[ddd0ril] (score 3, diepte 0) Love Table Rock. The SC Upstate is a goldmine for good hikes
[ddcyawv] (score 2, diepte 3 OP) What's your favorite in North Carolina? I wanted to go to Linville Gorge but it's so far for a day trip. Wonderful camping, though!!
[ddd6sym] (score 2, diepte 5) Roan is one of my all time favorite hikes. Enjoy it!
[ddecqgz] (score 2, diepte 3 OP) Well it's 3 and a half hours before stops to get there and same back... also we have an old ass jeep Cherokee that doesn't go over 60 :)
[ddcya38] (score 2, diepte 2 OP) Have fun! Beautiful weather today!
[ddecnap] (score 2, diepte 1 OP) Hiking boners are the coolest 😆
[ddd027p] (score 2, diepte 0) My home state!  I did that hike when I was a kid!

The coolest part was that we camped in the Park and could see the Milky Way at night.
[ddd92kj] (score 2, diepte 0) That's crazy I drove from Charleston yesterday and summited it as well!

Did you summit in the afternoon? I don't remember seeing you coming up or down?
[dde5imn] (score 2, diepte 0) Hey! Awesome hike.  I live in Clemson and my girlfriend and I have been doing a lot of hikes in this area.  PM if you have any questions on the area!  I can point you to some pretty cool places.  You should go to Table Rock state park and do Pinnacle Mountain next time.  The hike is longer, more elevation change (rather than the straight up staircase that Table Rock is), better views, and a higher, more rewarding summit.    You should try and do a weekend out in Western NC, you'd be surprised at how cheaply you can camp for a night or two, even if you're renting a tent.  Have fun!
[ddd19t8] (score 1, diepte 4) I did Roan last April as well as Mitchell. Mitchell was a fantastic day-long hike but Roan offered such a unique experience due to the grassy balds up there. It was an awesome hike, but will definitely agree that it can get cold and very windy up there. I highly recommend Roan!
[dde9lmx] (score 1, diepte 4) Make sure to stop a Farmstead Cheese while you're up there. The curds are amazing. So is the ice cream in the summer.
[dddcoha] (score 1, diepte 2) Why would that drive take 8 hours?
[ddcy9u8] (score 1, diepte 1 OP) The only other one we've really done is the Palmetto Trail and it's beautiful but it's all flat... it was nice to have some elevation change even though I was cussing like a sailor about halfway up 😝
[ddd6urk] (score 1, diepte 2) That's the only problem with the charleston area.  I had to give up the hills from the upstate.   The ocean is worth it though.
[ddcyj1t] (score 1, diepte 0) Getting ready to go there on the foothills trail this march, excited!
[ddcyl7f] (score 1, diepte 1 OP) I haven't done that one yet! Just make sure you bring lots of water... it was about 40° yesterday and I drink my entire Camelback and a nalgene :)
[ddd9611] (score 1, diepte 1) The foothills was the best 76 miles of my life. Be prepared mentally for the "Big Nothing" It's different to not see any sign of people or civilization for so long.
[ddddm60] (score 1, diepte 2) Do you mind if I pick your brain with a few questions?
[dddjra6] (score 1, diepte 3) Not at all.
[ddd5ybz] (score 1, diepte 0) What was the weather like??
[ddd8a15] (score 1, diepte 0) I don't think your elevation gain is accurate. It's more like 2200 ft. That being said, numbers and grades are not why we hike so who cares.
[ddd8dju] (score 1, diepte 0) Great trail!! I'm glad you had such a gorgeous day!
[dddpbqr] (score 1, diepte 1 OP) We left ranger station at 1pm, summited at 3 :)
[dddfiqm] (score 1, diepte 0) Climbing is better than Hiking and sounds like you went climbing. Summits are the best

=== THREAD kw52nv ===
SUBREDDIT: r/solotravel
DATUM: 2021-01-13  SCORE: 40  REACTIES: 34
TITEL: Help! Cold feet
POST (source_id=post):
Hey everyone. Newbie here. Thanks in advance.

So, I've got this whole trip planned out starting tomorrow. Basically, just driving around utah/colorado and hitting national parks for a week. I've got stops and everything planned out, and I'm definitely planning on avoiding any large cities or indoor activities because of covid. Without getting into too much detail, it feels pretty foolproof.

Buuuuuuuuut I'm nervous as shit. Honestly, it's the night before, and I'm not even sure that I want to do it. It's my first time really traveling solo (but I am bringing my dog) and it really just seems like a lot of work. I'm dreading the drive, and I feel like I won't have any human interaction the whole time because of covid.

I don't have another chunk of time off like this for a while, and I really want to do something with it. How can I swallow my anxiety and make it work? How can I make it enjoyable?

Edit: Wow thanks everyone! I'm so glad that I stumbled across this sub. I've realized that bringing my dog was really the part that I dreaded most. While we do hike and ski together, he is still too young for 13hr car rides. He'll be staying with my sister, and I should hopefully have more freedom to do some exploring on my own.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gj2e4wg] (score 44, diepte 0) As a dog lover I get you want to bring them. But they will severely limit your ability to do anything, and probably make the whole experience more stressful. None of the national parks allow dogs in Utah and many of the state parks also don’t allow them. 


That being said. Go for it, especially if you are within driving distance. You can always turn around. I took a road trip this year where I left on a Thursday morning and was back by 1pm on Saturday because I just got tired of driving.
[gj2a1rn] (score 19, diepte 0) Do it. Check out what you want. Ignore what you want. It’s all about you. Take your time. Enjoy being in the moment. If you wanna just lay in the hotel half the afternoon, do it.  You got this. I’m jealous!
[gj29uud] (score 12, diepte 0) Just get started. You can turn around if you hate it.
[gj2r9mk] (score 12, diepte 1) Dogs are also prohibited on the hiking trails in RMNP (not sure about the park itself)
[gj2urnw] (score 11, diepte 1) Dogs are allowed in the campgrounds. It’s hiking trails that are the issue, but I’ve seen so many people ignore the no dog rules. When I did Angel’s Landing, a woman hiked with her dog all the way to the top.
[gj2g3uz] (score 11, diepte 0) Two summers ago (so pre covid) I did a big Colorado road trip with my dog for 15 days. I climbed three 14ers, I camped in a ton of backwoods remote back country off road sites, and I found multiple private hot springs. It was amazing and so rewarding. It was also really hard at times and I had one night where the campsite I planned on staying in had four super drunk men with guns in it and I had to frantically search for a new safe site. 
But holy damn was the trip worth it. It’s still one of the best vacations I have ever been on and one of my most satisfying/proud moments. 
Do it, it’s worth it, it will feel so good. Yeah, there may be a moment or two that’s hard but you’ll figure it out and be fine. 
Message me if you want my google map of everywhere I went or some hot springs recommendations. I also can’t suggest highway 70 enough. So beautiful
[gj28yji] (score 8, diepte 0) Your future self will be so glad you did it 😃
[gj29w8f] (score 5, diepte 0) Do it. Cuz if you dont you’re gonna regret it. Spend time with yourself! Maybe you’ll learn a thing or two. Also my thing with the drive is, if you gotta make adjustments, if you gotta stop somewhere cuz yur tired, do it! its your trip who cares! Try to go in with no expectations
[gj2ktps] (score 5, diepte 0) Do it! I wanna hear got it goes. Updates!
[gj2lhc5] (score 5, diepte 0) My favorite travel memory is when I camped in my Honda Element for a month in Utah. Like, all time favorite! I was there for work and didn’t get to do everything I would have liked but I wouldn’t trade the experience for the world! Seriously, just do it. It will be nothing like you expect but it will be all you ever need!
[gj33u67] (score 4, diepte 0) The biggest thing to remember is you're doing this for you and not for anyone else. Not for your instagram, not for videos or photos, not for what people expect you to do. I'd you're not enjoying something, move on. If you are, stay longer than planned. If it's rainy and you wanna sleep in instead...do it. If you hear of an amazing recommendation from someone and wanna check it out but it means skipping something others expect you to see ...do what sounds cooler, not what's expected. 

Even if you just drive and hang out watching the sunset over mountains, you'll be doing something totally unique and new to you... And that's awesome!

Best of luck! And remember you're not really alone because you have is if you need any advice along the way!
[gj2xg5e] (score 3, diepte 1 OP) Staying in my car too! Trying to not get covid lol
[gj31jco] (score 3, diepte 2) Do you mean sleeping in your car?

If so, make sure you have a back-up plan if necessary. I'm in the Colorado mountains and we've been -10 to -15 degrees at night the past few weeks.
[gj385dh] (score 3, diepte 0) I tend to get .... apprehension, I guess I would say,  before every trip.  It's not severe,  and it's not crippling,  but it's that like weird anxiety stomach you get similarly right before a big exam or when you haven't slept much but need to wake up early.  It might be partly excitement,  but mostly I think it's worries about what might go wrong that I've shoved into my subconscious.  I usually try to mentally take note about what gives me this anxiety the most so that I can try to mitigate it for the next trip (ie. I tend to pack last minute  but really hate forgetting things, so I made a personal universal packing list that I try to remember to update each trip. This way,  there's no thinking,  just retrieving and checking things off.) Also,  I usually try to focus on the things and activities I'm most looking forward to,  and that usually helps shift that anxious energy into a more positive direction.
[gj387vj] (score 3, diepte 0) I just spent nearly three months on the road camping in my car being extra COVID safe and doing state parks all over. Same thing- I knew I’d never have the free time again and looking at my alternative (sitting at home watching tv and staring at my phone?) made me feel sick to my stomach. 

You’ll have ups and downs, and it gets pretty boring after dark, but if you have some books and a heating blanket you will be so happy. 

I would never take it back and I’m about to head out again in the opposite direction because it gave my days so much purpose and life. Just waking up and making coffee and getting excited about what I’d get to see that day and truly legitimately taking your time.. there’s nothing like it. I stayed longer in places than I thought I would just to see more, but it didn’t matter, I was the only person I had to answer to or for and it was a beautiful time of growth in confidence for myself, even as someone who travels solo and camps solo often.
[gj3d0e8] (score 3, diepte 0) My only advice is to not feel bad or be discouraged if you do not love every minute of it. My first solo trip, I was so anxious that I found it hard to relax and just be in the moment. That feeling eventually goes away, and you will find your travel style and figure out what works and what doesn’t. Have fun!
[gj4yrvl] (score 2, diepte 1) When you say ' None of the national parks allow dogs in Utah and many of the state parks also don’t allow them', does that mean you can't even have them in your vehicle?  Will you be denied entry because a dog is in the car?
[gj59rq8] (score 2, diepte 2) On the trails. Which in my mind is the most crucial part. Not sure about if they let you in with one in the car.
[gj2xa9f] (score 2, diepte 1 OP) Wow! I don't think I'll hit the springs, but I'll be sure to check out 70
[gj4z3m6] (score 2, diepte 2) I am a big camper/backpacker so I didn’t stay in any hotels or eat out at restaurants and spent all of my time in remote areas. So I packed all of my food in a cooler so I had no food expenses. There is also an abundance of public land out there so I camped for free every night. So really my only costs were the initial grocery bill and the gas. 
So in all, I think I spent $500? I also drove to Colorado from the Midwest so that added a lot to the cost. 
I also had my dog with me so I didn’t go into the national parks.
[gj6bv9j] (score 2, diepte 3) Wow that’s not too bad.  It might be a little more expensive for me though if I do go into the national parks but I think it can still fit my budget.  Thanks for the response!
[gj2kp7d] (score 2, diepte 0) Just do it!  You will love it!  And you can call your friends/family on the drive for company.  The sights will be so naturally beautiful.  You wont regret it!!!
[gj2xdkj] (score 2, diepte 1 OP) Sure! Love the username btw
[gj2xuae] (score 2, diepte 2) Have you done anything to make sure your car is insulated? I was in Utah right around the beginning of November and it got to like 20 degrees at night. Also, look up free campsite to stay at. There’s tons in both states so you can cut your costs down that way too.
[gj32nel] (score 2, diepte 0) Just send it, I promise you won’t regret it.
[gj354ct] (score 2, diepte 0) Go!  Leave your dog at home for the reasons stated above.  You will have an amazing time and wonder afterwards why you haven’t done more solo trips.  I have been wrong on the Internet before, but not this time.
[gj4jr8v] (score 2, diepte 1) I’m in the same position as op. Do you have an idea of how much money you’ve had to spend during the trip you just had? I want to do this so badly but I’m scared of losing all my money
[gj4fu0k] (score 2, diepte 0) I am in just about the exact same situation.  I also want to road trip and visit some national parks but I’m scared it will cost too much money and I’m scared of covid.  I’m also scared of getting lonely. Do you have an idea of how much money you’ll have to spend?
[gj6k06r] (score 2, diepte 1 OP) $500, but just got stimulus
[gj4yj9j] (score 2, diepte 0) It's a road trip.  It's not like you're trapped on an island in the South Pacific.  Just goo....and if it doesn't feel great just head for home.  I wish I could go with you.  I'm in Windsor Ontario Canada-among the mildest winters in Canada but .... WINTER! YUK
[gj2x68b] (score 1, diepte 1 OP) Thanks man! Staying in my expedition though lol
[gj4j4jq] (score 1, diepte 1) Do you recall how much money you had to spend through the whole trip? I’m in the same position as op and want to save as much money as I can
[gj6s0zq] (score 1, diepte 2) That’s less than I thought it would be so that’s good I guess.  Thanks
[gj82yej] (score 1, diepte 0) I’m in the same boat right now. Trying to talk myself out of my first solo adventure to Colorado... it’s the drive that I’m most nervous about. 

But we’ve got this, right? 

Good luck.

=== THREAD 1khvbhf ===
SUBREDDIT: r/solotravel
DATUM: 2025-05-08  SCORE: 28  REACTIES: 34
TITEL: Cold Feet
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mra2tax] (score 87, diepte 0) My bf just got back from 1.5 months to Japan. I was alone in a similar situation as your gf. Thought it would be really hard but it wasn't. Videocalls on the daily, some time to myself.. it was pretty nice actually.
[mra7642] (score 70, diepte 0) This is all in your head and it sounds like you are using your girlfriend to deflect from your own fears of traveling. Your girlfriend lived before without you. She'll be perfectly fine while you're away.
[mra2th1] (score 19, diepte 0) You mention both feeling really guilty about leaving her alone in the apartment but also feeling some doubts/insecurities about the longterm of the relationship. You can be in a healthy and strong relationship and still have some doubts/insecurities sometimes, but I'm curious if part of the fear of going through with the trip is fear that you'll end up pulling away from her or something like that? Or more fear that on her end it'll be hurtful to be away from you for so long? 

IDK, big-picture questions aside, you could always think about a compromise or new plan that's less extreme in terms of time apart but still allows you to go have some travel experience. Why not travel for, like, a month instead? Depending on your budget situation you might be able to travel out-of-pocket for a month without needing to commit to a job abroad, which could give you more liberty in terms of scheduling even if it's less time. To me, a month away from a partner feels pretty different from three months. Just something to consider.
[mrajpju] (score 15, diepte 0) Zooming out, in the grand of life, 3 months is not a long time. 🕊️ And if you two are for life, this may be your last experience living on your own, for you and her. Why not look at it as an experience to treasure? 

Agree with the other posters and would encourage you to listen to what your fear is trying to tell you about your existing feelings in this relationship or your worries for your trip. I think it’s natural to get a little cold feet before a big trip like this, especially one that you take hoping it changes you or your life.
[mra8gzk] (score 14, diepte 0) I mean she might really like being alone and she also may have the same lack of attraction to you too. Maybe this is a good trip for both of you to see how you both feel apart and then reunited later on. Id go on yhe trip and both of you can date other people too.
[mravb23] (score 11, diepte 0) Being alone *shouldnt* be scary. If she’s so emotionally dependent on your physical presence to come home to, then that’s a problem. Especially since there’s an end date to it - there’s a light at the end of the tunnel. 

The “doubts about the relationship” and “losing physical attraction to her” kinda sounds like you’re falling out of love w her. You also said “a lot of people could see [you] marrying her and settling down in the next 5 years” but you didn’t say YOU could…

Solo travel is GREAT for times like these. Where you’re at a crossroads in your life and you need clarity on how you’re feeling and direction in life. Take the trip and I can promise you you’ll find your answer.
[mrb4392] (score 10, diepte 0) 3 months really is not a lot of time. I think you’re afraid of going on this trip because it might expose more cracks in your relationship. But I think what happens will come to pass regardless of whether you leave or not. If it’s strong enough, you’ll probably stay together. If not, you might end up breaking up even if you were to stay.
[mrbua22] (score 9, diepte 2) I believe he said he was going for three months. Which is twice as much as 1.5 months.
[mraeams] (score 8, diepte 0) It's normal to feel cold feet and trepidation before a major trip + life change. Your gf will be fine being alone, that would be her life if she were single, it's perfectly normal. Probably good for her as well. Enjoy the trip!
[mra172d] (score 6, diepte 0) I’ve wanted to do that trip since I was 15. I finally applied for the visa, got approved and my last chance is this year. Leaving a great job, just bought my own flat I will now be selling.. but it’s worth it. Granted I’m single. If I wasn’t I probably wouldn’t. But you might regret it if you don’t. Go and see. I plan on staying the whole year but if it fails, I can always return. I’ll be homeless but you won’t. You can always come back earlier if you want. Do it. Experience this or it’ll eat you alive. Keep in touch with her daily and you’ll be fine.
[mrbe5mm] (score 6, diepte 0) I don't live with my partner but we've been long distance now for 7 months and it's been doable.
We're going another 3 months before I go home and I'm just so excited for us to reunite.

If you think you'll be with this person forever, a temporary amount of time away will only spice things up a bit.

But don't cheat 👎🏽
[mrcda27] (score 5, diepte 4) Since when can you (legally) work on a tourist visa
[mrbhly1] (score 5, diepte 0) The one constant in the world is change.  Even if you stay you won’t be able to avoid change.  So stay true to yourself.  Do this thing and don’t have regrets that would be more likely to tear apart the relationship than the travel.
[mrbrdi2] (score 4, diepte 1) 1.5 months is about 7xs shorter than a year
[mrbbr0t] (score 3, diepte 0) I quit my job to travel years ago. I wasn’t in a relationship but had similar cold feet about ruining my career, not getting another job, etc. I almost cancelled the trip. Fast forward years later, my only regret is not going sooner and for longer. You’re at the perfect age for this.. you’ll learn SO much about yourself (and your relationship), gain new perspectives & ideas, and will have the time of your life. Don’t let it slip away based on fears of the unknown. If all else fails, you can always book a flight home. Go have a blast and live your dream!!
[mrbg95h] (score 3, diepte 0) Maybe you’re just young and you need to sew your oats.

Maybe that’s normal. 

Maybe go do what you’re most afraid to do because that’s what a real adventure does. And isn’t like the greatest adventure?

Or maybe you cancel everything and stay. You build a beautiful life and support her for years to come emotionally and lovingly. 

The choice is going to be yours .
[mrcsjkv] (score 2, diepte 6) I have to say it is a bit confusing lol
[mrcrqcc] (score 2, diepte 0) Why do you assume she will be sad and lonely? Sure, she may miss you, but she should have friends and hobbies.
[mrbxadc] (score 1, diepte 3) Why in the world would u get a WHV for a 3 month trip 🤣🤣🤣.

You can do that on a tourist visa.
[mrdc8j1] (score 1, diepte 7) Yeah, relationship stuff aside, I am wondering why OP would quit (rather than take leave) from a stable job to go travelling with a working visa for only 3 months. 

I hope he has a lot of money saved up and some low expectations. 

Sydney during the winter isn't quite the Australia you might be imagining. It can be cold, rainy and miserable.

It's one of the most expensive cities in the world.  We're are currently experiencing a cost of living crisis. It will likely shock you how expensive things are. 

Work and accommodation are hard to find, especially short term. 

Good luck OP.
[mre7zpl] (score 1, diepte 2) OP said 3 months, not a year.
[mrfal5j] (score 1, diepte 3) I see that. Getting a WHV for a 3 month trip makes no sense though
[mrayyra] (score 1, diepte 0) Definitely go! I’m Australian and there’s so many amazing things in our country, three months will only touch the surface. 

It’s normal to feel a bit apprehensive towards a solo trip, especially only a few weeks out. Realistically three months is only 25% of the year, time passes pretty quickly (I’d say more so for her who will be in the same routine for 12 weeks vs new experiences for you). Also maybe the time alone will actually give you some time to think about your relationship and clear up/solidify doubts? 

Your gf also sounds super supportive so take advantage of it. There video calls and texting so realistically staying in contact won’t be too hard.
[mrbi1pu] (score 1, diepte 0) Three months? Three months is one season; seasons come and seasons go. You can both enjoy this time apart with a different mindset.
[mrbyqns] (score 1, diepte 0) Solo travel is the best thing for a relationship! It creates a different dynamic when you're away and you get so excited talking about your days again like when you first dated. 

Plus it builds excitement and a rush of endorphins when you do reunite. 

And relationship aside, this is something YOU want for YOU and do you reallllly wanna be 80 one day and think back to damn, I wish I would have done that while I had the chance.

Everything can be figured out, but when you have a chance to go out and experience the world, and live, you gotta take it. You have to rely on some trust that everything, including your relationship, will work out for the best for everyone involved. 

I say this as a full time traveler who lives out of a suitcase and regularly solo travels as does my partner. I also say this as someone who used to have a lot of the same anxiety as you. Go, learn!
[mrc1863] (score 1, diepte 0) Go. 
It will change your life in ways you cannot possibly imagine all for the better . It will challenge you in ways you can’t even conceive up right now you will come back a different person. You’ll be more confident, more self assured you’ll be intimately familiar with your own strength. You will be able to be a better partner for her and for you.

Your relationship can survive. It will survive if it’s meant to. The trip will benefit you personally, professionally, spiritually… 

It’s like the line from Dune:
“Something sleeps within us. A person needs new experiences. They jar something deep inside, allowing them to grow. Without change, something sleeps inside us, and seldom awakens. The sleeper must awaken”

This is your time. This is your moment.
It’s time for you to grab that sleeper, and shake the shit out of of him…
[mrc6vc7] (score 1, diepte 0) When my mum was a kid, her dad had to work in New Zealand for 6 months while the rest of the family lived in Australia. They basically had no contact for 6 months other than letters and telegrams. This was in the 70s. They made it work even though it was hard and my Nanny really didn't want to be in Australia. After that 6 months my Nanny and Bampy spent the rest of her life together very happy and in love. (They did already have the tie of kids and marriage but that's not the point here.)

With all the wealth of communication technology we have now, you and your girlfriend can see and talk to each other every day. If you don't go, there will always be this slight resentment that you didn't follow your dreams because of her. If you hate being apart, you can always leave. If your relationship can't survive three short months apart with that ease of communication, maybe it's not meant to be anyway?
[mrcdf8n] (score 1, diepte 0) Just do it, then when you are there give it a week and it will start feeling real and great. 

You got this.

-Currently solo traveling in Japan
[mrcymse] (score 1, diepte 0) Bro, don't put your life on hold for a woman. If your relationship is legit then it can survive for a couple months. 

The fact you are afraid means you really need to go. You shouldn't feel so dependent on another person, nor so afraid to lose someone. Go on your trip and find some independence. You'll be a better man for it with whatever woman you end up with.
[mrd6egk] (score 1, diepte 0) did u bring up the sexual attraction thing bc u want to hook up with people in Australia? sounds like you are struggling with the thought of not being able to hook up with people once you are there because you have a gf at home
[mrd9tvy] (score 1, diepte 0) Huh? Why would she be alone and sad??
[mrbr4d9] (score 0, diepte 0) Just to add to your anxiety, if you cancel it she might think less of you, maybe even consider you a coward or someone that can't stick up to his commitments.
[mrbudo8] (score 0, diepte 0) No real advice for OP, but I wonder would could’ve prompted such a trip? For example, I always thought people enjoyed traveling with their best friend because what would you do alone? @OP, maybe think back to why you always wanted to do this? Also would bringing them not be an option?
[mrclyb6] (score -1, diepte 5) Who tf is working while only traveling for 3 months.

That makes no sense. Complete was of time
[mrab5ql] (score -13, diepte 0) Marry your woman dude

