# Label-batch batch_0228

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
Schrijf het resultaat naar `batch_0228.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1fobt4p, rzpi7h, 3l19xh).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1fobt4p ===
SUBREDDIT: r/hiking
DATUM: 2024-09-24  SCORE: 3  REACTIES: 48
TITEL: Please help me end my foot journey
POST (source_id=post):
Dear Hiking sub, I'm at the point where I just don't know what to do and really need help.

I'm trying to find some hiking footwear that works for me (admitting that I'm the problem), and at this point....

I'm an Army vet so let's go with boots, right? Sure. But I stated to have foot pain after using them (standard issue, Khyber, Danner reckoning, Altama heat, and just now Belleville C320), so I tried commercial stuff.

Salomon quest 4 was great (300+ mi on a pair) but my feet don't really breathe in them. So I went with ~~Dad Shoes~~ Merrell Moab which were also great, but my heel rubs through the fabric at the back like it's eating it. And now there is the problem of toe space.

I tried Vivobarefoot's boots (literally who else has a 100 day trial period?!?) and they made me realize how much better it feels to let my toes have some space rather than being scrunched up like a ballerina. But then Barefoot style shoes are for "feeling every pebble in the path" as though that were a good thing. There are other barefoot style boots with a bit thicker of a Sole, but then the tread looks like it would wear flat after the first 100mi.

So how do find a pair of boots with good hiking tread, that are also not a sauna for my feet, and that have a legit wide toe box, and either enough of a sole to cushion my feet or enough space in them for my Sole™ insoles (the use of which are almost a deal breaker)?

Any and all suggestions will be greatly appreciated as I want to do the Art Loeb Trail (40mi) in North Carolina very soon.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[loooqlo] (score 11, diepte 0) Sounds like you should try trail runners. It depends on your foot shape but common brands are Altra, Hoka, Topo Athletic, and Salomon. The last one will fit like a more traditional shoe. The others have wider toe boxes and zero drop which may or may not work for you. I'd head into REI and try all of them on.
[loowmat] (score 7, diepte 2) Also a vet who used to ruck in boots all day, now I use Altra lonepeaks, which are a light weight trail runner with a wide toe box and are quite grippy.  I use them on rugged trails like Mt Washington in the NH White Mountains and they do a fine job.  They are lighter than boots and that makes each step that much easier. They dry out very fast so you don't have to worry about avoiding water or rain as well.  I'll never use anything but trail runners for 3 season hiking again.
[loox9zo] (score 3, diepte 1) Second Altra and HOKA.
[looqz3h] (score 2, diepte 1 OP) I appreciate it but I think it would be *too* Barefoot.

I just sent back a pair of vivobarefoot Magna ESC's, which were legit owsum! Sewn in wool sock for heat wicking, flexible, ample toe room ***100 day no questions asked teial***
[looruxd] (score 2, diepte 2) Yea I read your concern about that. I’ve had vivo’s too and same problem, but not with these. Same with Belenka Barefoot and Lems. These ones are next level protective, grippy, and the sole tread is very tough. 
Too bad I don’t think they do a trial like that though, other brands should take note, good boots are such an investment! Good luck in your search!
[loozep3] (score 2, diepte 3 OP) So being in the military is like being in an abusive relationship: it gets to feel normal after a while (dark humor is my therapy).

So I guess I would say I have been mentally conditioned to go "military boot is best boot". And legit it *can* be of you get some good ones. But I recognize they aren't the best for literally everything, and there may be footwear that does a particular job better.

But if I could find the perfect military boot tho.... (Homer Simpson drool)
[lop5yzl] (score 2, diepte 4) Yeah I get the sentiment.  I've been out for a decade and a half but some things still stick with me, but definitely not the boots! :)  In all seriousness just about everything is better with trail runners than hiking boots.  The Art Loeb trail is relatively smooth (i.e. roots and rocks aren't to bad) and hiking boots will be overkill.

I was also Big Red One actually, back when they 2nd BDE was still in Germany.  Also had a short stint with 3rd brigade 1ID as well.
[low1f1l] (score 2, diepte 3 OP) I'm very likely going to get something from Meindl at the beginning of the year because their stuff looks quality and their customer service is owsum!
[loow98n] (score 2, diepte 1) Merrell trail runners come with a wide toe box and metal sole plate. Stay away from the barefoot style since they don’t include the sole plate.
[lopbbiy] (score 2, diepte 2 OP) Merrell for me is like that ex-girlfriend who still takes your Friday night calls.

If I can't make anything else work, there is always Merrell.
#DadGang
[looqgkc] (score 2, diepte 0) I trail run in **Altra Olympus 5**s, though the Lone Peak is their most popular model. Wide toe box, ample cushion, and I've put over 300km on mine with no visible signs of wear aside from damage sustained during my runs.

Since I put Altras on my feet for the first time, I know I won't run in anything else. I have **Altra Olympus 5**s for the trails, and **Altra Escalante 3**s for the road. I'm on my third pair of road shoes (I do a lot more road running than trail running). Each pair lasts about 450km before I can start to feel that they're dead inside.

That, as I've come to understand, is the price of a comfortable, lightweight, breathable shoe. They simply can't *also* be super durable.
[loout6y] (score 2, diepte 2) Well, I'm also from North Carolina, now living in South Korea. And let me tell you, Korea's heat and humidity are *worse* than NC's. I've been running in 95F with 80-90% humidity for the past 2 months, and when I get home from a run, my socks are the only things that aren't soaking wet.

My Olympus shoes have grip like a gecko, which I love. The hardest part of transitioning to them was that the grip was so strong that sometimes I'd almost trip up because I anticipated a little skid but didn't get it.

The laces are weirdly short, but allow for a heel lock knot and they don't come undone. Huge heel loop to help you put them on, so I can manage it even with winter gloves on.

They feel stable, grippy, lightweight, and my feet have survived the hottest, humidest weather I've ever run in. I wore them on a 30km, 3000m journey through some of Korea's roughest ridges and my feet and ankles were the only parts of me that weren't dead afterward.

I've got nothing but praise for these shoes. I will say that one of the lug strips on the sole came a bit loose, but I glued it down with a little shoe glue and haven't had a problem out of it since.
[loovvc0] (score 2, diepte 3 OP) I don't know who you are....
But I will find you, and thank you. 

It's so hard to get a feel on shoes when everyone just keeps saying the same hype points. I like the idea of super tacky grip, and your having similar "my feet are a literal swamp" experience helps.

Tha k you for this recommendation, and I'm gonna take a hard look at these.
[loox7kw] (score 2, diepte 2) Ya that employee doesn’t know what they’re talking about. 

That is *not* the purpose of generous return policies. The purpose is to convince hesitant buyers to purchase a product they’re not confident they will like. REI (and other similar sellers) *fully expect* that a certain percentage of consumers will return the product in an unusable/non-resellable condition. But if the policy increases sales by, say, 50% (making that up) and only 5% of people return the product, REI makes *more* money than they would have with a standard return policy.

This is to say, don’t feel bad about using the shoe and insist that REI accept the return. REI wants you to buy the boot. They know you’re unlikely to buy the shoe absent the return policy. But they think the probability you/the consumer actually returns it is low and they’re willing to take that chance.

The only time they’re likely to refuse would be if you go out, love the boots, out 1000 miles on them, and then try to return. No, they’re not going to accept a return of a product used for its full expected life-span. Lol

So will they give you a hard time? Maybe. But insist that they accept the return and they will
[loouq5n] (score 2, diepte 0) You want the topo trailventure 2

https://www.topoathletic.com/M-Trailventure-2-WP?quantity=1&color=200
[lopb7u6] (score 2, diepte 2) All volunteer, unfortunately...based on some of the sh*t that we do there should be hazard pay. 

I know the Danner are not going to be the one shoe fits all solution...but there has to be one out there!!
[lopdtoz] (score 2, diepte 4) You should look into it there in NC. It is a fantastic organization and a wonderful mission.  Most people involved are truly amazing and everyone is there to learn, to help others, and to educate. T

You will learn skills that will stay with you for your entire life and your approach to pretty much everything will change. 

Don't be intimidated!! 95% of it is positive attitude and willingness to help in any way possible.  You may not be on a hasty team right away, but there are so many parts to a mission: incident command, trail head, drone team, or a set of eyes on a search, a pair of hands on a carry out...
[loonmq5] (score 1, diepte 0) I wear Hoka’s almost exclusively due to foot pain.
[looogy9] (score 1, diepte 0) I use these minimalist hikers from [Bahe](https://bahe.co/?sca_ref=6536617.yJ6Nhbg7NmUp)

They are new so I can’t speak for wear just yet but the toe space is incredible. The workmanship is impressive, I anticipate having them for years. My favorite aspect is that they are also grounded so you’re getting an anti inflammatory boost while you’re at it too.

This is an affiliate link and includes a 10% discount, hope it helps!
[looqkyi] (score 1, diepte 1 OP) Yeha I tried Rei, and am considering just continuing in Dad Gang with moab 3's. But I would rather have that be a last resort.

I don't mind going to a sneaker rather than a boot, but would prefer *not to*. Maybe I need to look into Topos again.
[loos70g] (score 1, diepte 2) Any particular reason you aren't interested in sneakers?
[lopabk2] (score 1, diepte 5 OP) ***BRO!*** If you're gonna be one....Be a Big Red 1! I was 3rd Bde in Hood, and then Knox.

Altras is on my list to check out.
[lot201r] (score 1, diepte 2) Maybe an old fashioned hiking boot like a Vasque? I like the trail runners like Hokas, the gtx ones. Good socks are a must. Gel bandages for the first hikes of the season. Measure your feet again at the end of the day to make sure your feet sizes haven't changed.
[loos428] (score 1, diepte 1 OP) Ok this is a helpful comment.

I tried altras on, for like 1 minute, but then decided on Vivobarefoot's. I have done over 400mi of road marching (rucking) in the past two years. And North Carolina summers have a brutal combo of heat and humidity. So me with my sweaty feet is an issue.

I'm gonna keep rucking, but am transitioning more to hiking (and aiming at some big distance things (possibly Devils path next Sept). Can you comment more on how the trail shoes specifically have been for you?
[loorqdq] (score 1, diepte 0) Get an REI membership. 1 year return policy. Even without it, im pretty certain they have a 90-day policy for non-members
[loositp] (score 1, diepte 1 OP) 1 year return.....psyche!

Specificallt asked about this (am member) and they said ultimately it's up to the counter person to decide. But the return policy on shoes is **intended to be** for trying them on in your house, but being unable to return them due to a busy schedule.

I specifically said, "if I get these I'm gonna go on a road ruck to test them" and was told they probably wouldn't take them back in that case.

So.....goid luck?
[loq3jst] (score 1, diepte 3) This, also, they resell returns at a discount so they don't just eat the loss completely.
[loovyyj] (score 1, diepte 1 OP) Short and to the point.
Looking into them now!
[lop0lzk] (score 1, diepte 1 OP) Had to come back to ask if you have experience with these.

I have a pair of ~~Merrell Moab~~ Dad Shoes with over 200 mi on them. So then I think, "well I will get moab speed 2, just as good right?"

Rubbed a part of the sole flat within 100mi. (shame on you Merrell and vibram)

So does that thin looking vibram sole hold up?
[lopsvoo] (score 1, diepte 2) Topo shoes are the de facto thru hiking shoe. I had ultraventures on the PCT this year and they were extremely comfortable, the padding wore out after about 500 miles but the shoe construction was still solid at that point. The sole is thinner then this one (it’s from the “trail” line up not the “hiking”and did really well). I have to use those ones because they are the only hiking shoe they make in an extra wide. My everyday shoe is also a topo and I just love the fit. If I had narrower feet I would have had this or similar. I wouldn’t worry about the width, my feet are freakishly wide.
[lopzm2s] (score 1, diepte 3 OP) Yeah one positive of topo is I can actually go to a local store and try them on.

So I'm thinkin about it.
[lop5umn] (score 1, diepte 0) Good luck...I'd love to hear where you land. For what it is worth:

I ruck w/50lb pack, 5 miles a day. My Altra Lone Peak do not cut it. They are wonderful shoes, fantastic toe box room, amazing grip...but are not designed for weight. I have tried multiple versions of trail runners and none satisfy the bill. Even with a smaller pack on long trail hikes they don't work...for me.

I do believe in trail runners and will keep my lone peaks for everyday use or for hiking with just water but as soon as I get a pack over 20 pounds, they lose their benefit and i feel every single pebble on the trail.  Again, this is how they are for me. And I have been trying to make them work for a few years!

I have been trying to find a mid boot that will solve this, and that is long-lasting....and under $300. 

My all-time favorite boot, so far, has been the Irish Setter VaprTrek. Lightweight, nimble, excellent support. Unfortunately,  it is not durable. I have gone through 3 pair in 5 years. Admittedly, high mileage and rough use on them (rucking,  search and rescue, hunting, backpacking, hiking) but their tread does not hold up. They are a fantastic boot and I would recommend these as long as you go into it knowing they will have a 2 year lifespan. They drive me buts because they are so comfortable,  my feet don't over heat (granted I'm not in NC, but am at elevation in CO)...But I have a hard time justifying replacing them every other season.

I just ordered the Danner Pronghorn. I like their fit but do not like the extra tall ankle. They do have an excellent return policy though. Indont think these will be a solution for all my needs, but will most likely serve as a solid hunt boot and for specific SAR searches.


I have a pair of Lowa Baldo which are fantastic, but very stiff and  they may be too warm for you... unfortunately, these no longer fit me.

I have had my eye on the Crispi Altitude as well. 

In general, my life is not about speed, so these bigger boots work for me although they may not be a solution for you. But, they do help with the foot pain and handle the weight of a pack very, very well.
[lop9wi9] (score 1, diepte 1 OP) Rucking (yup) ...search and rescue (are you guys hiring?)

Encouraged to see someone with similar struggles. Going to  take another look at Danner, since last time I hadn't yet realized I needed more toe room. Will also look at your other two recommends.
[lopc6pt] (score 1, diepte 3 OP) I mean....Im probably not in sufficient shape and may not have the requisite skills. But dag, I would volunteer.
[lophop9] (score 1, diepte 5 OP) Question #1: can you hike over 10mi without scarfing down a dozen donuts?

😬

Yeah I'm gonna get more fit first. But definitely gonna consider it.
[lop7his] (score 1, diepte 0) The Salomon fit good for you, so try some of their trail shoes that are not goretex. Salomon fit good for my foot shape too, and I find hoka are also a good fit, they have some boots, try theirs if you have to have a boot.
[lopdybb] (score 1, diepte 0) If you want a traditional boot of quality with a wide toebox, Meindl, specifically their Comfort Fit lasts. They're still Gore-Tex, though. They won't breathe as well as a normal shoe. 

If you really value breathability, take a look at non-waterproof options, like the Altra Lone Peak and Topo Athletics.
[loqw45l] (score 1, diepte 1) Meindl Comfort Last still have a pretty tapered toe box which scrunches your toes.
[loprwed] (score 1, diepte 0) Go get a pair of surplus vietnam jungle boots. theyre not made new anymore that i know of but they are the most lightweight, sturdy, and comfortable boots ive ever used.
[lopz8m8] (score 1, diepte 1 OP) I literally use McRae's as my black polished dress boot.

That heel tho 💀
However, aong with Dad Shoes, I'm considering the desert tan version of the McRae as a solid last option.
[lorr2x3] (score 1, diepte 2) look up Belleville tactical research hot jungle boots. i wear these every day thats not winter. super comfortable and sturdy. only like 90 bucks last i checked. the ankle up is really just fabric so theres no ankle support which goes a long way in keeping em really lightweight
[loqdafx] (score 1, diepte 0) I like Altra Timp Hiker. They are new to me so I don't know how long they will last. I do about six miles a day walking and have had them for about three weeks now so somewhere around 100miles on them and I'm not seeing any issues.
[loqhal5] (score 1, diepte 0) Try Alico, made in Italy. I went back to a heavier old style leather boot. They are just better ant everything. Do you have a wide foot? I do.  They make extra wide also.
[loqmnyq] (score 1, diepte 0) Go somewhere and be fitted. Find a boot that fits your foot. Ignore the size number. You want a good pair of well fitting boots with good wool socks.
[loqwej5] (score 1, diepte 0) You could try Jim Green or Courteney boots. Reasonably wide toe box, durable leather construction.
[loqxfea] (score 1, diepte 1 OP) Believe me, I looked hard at Bearfoot and Jim Green. One og the primarily hesitations is "how can that tread last at all? It's already so flat ant not-luggy."
[loqz0xw] (score 1, diepte 2) Depends on the specify sole. JG Razorback and Courteneys come with a more substantial soles. I have Courteney Safaris with the tyre tread and it's built on a massive slab of super luggy rubber. Heavy as hell obviously.
[loqwubj] (score 1, diepte 0) Ignore all the trail runner recommendations, if your are at all concerned about durability. These things fall apart after a season of moderate use or less.
[looxcmm] (score 0, diepte 3 OP) You can understand then how I'm like "non-above the ankle shoes? Brotha ewww". I love the support and feeling of 6-8" boots. But maybe that's from being institutionalized into the madhouse. (dang I still miss it sometimes) 

Maybe it's time to hang all that up. Definitely giving these a look. If you don't mind sharing, where were you at? I did my time in 1st ID (army).

=== THREAD rzpi7h ===
SUBREDDIT: r/CampingandHiking
DATUM: 2022-01-09  SCORE: 3  REACTIES: 48
TITEL: how do you keep your feet warm in winter?
POST (source_id=post):
No matter what I do I can't seem to find a solution for cold feet (or hands, but one problem at a time).

I'm currently wearing fleece lined boots with wool insoles. I've tried wearing wool socks - both merino and sheep's wool, thermal socks, and two layers of loose fitting socks (one wool, one not).

My feet always, always freeze.

One part of the problem is that my feet always seem to sweat, and I'm going to buy some powder for that, but does anyone have any other suggestions?

Update: Was out today for a few hours in 12 degree F weather. Had one merino sock plus a bread bag on, while standing on a foam pad. Didn't help much - was freezing after just twenty minutes. Mostly the toes at first, but it spread down my feet.

Tried sitting on my backpack to take my feet off the ground but it didn't help. 

The bag helped a little bit but it didn't last.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hrwra03] (score 10, diepte 0) your body is over reacting and over compensating to the cold temperature by promoting vasoconstriction towards your hands, feet, ears and nose to conserve heat energy in your body so that your vital organs like heart, kidneys, liver, lungs stays warm.

increase your core body temperature, and your feet will get warmer automatically. after a while....
[hrwsuy7] (score 8, diepte 4) if it is bothersome and no warmer clothing helps, you should please see a doctor.
[hrwl3b0] (score 6, diepte 0) Loose insulated boots (I've seen up to 1200 grams of thinsulate) around heavy wool socks.   You may need to look at hunting boots for more options.  Artic shield also makes a pair of boot covers that adds a TON to the insulation value of any pair of boots. 

Sat in the treestand yesterday for 12 hours like that.  Feet didn't get cold once.
[hrwnlvs] (score 6, diepte 0) My feet get cold no matter what the ambient temperature, even in GoreTex shoes with wool socks and liners. The doctor says it's a condition with a name I forget, but that there's basically nothing that can be done except to keep moving. I have found that the cold is worse if my shoes are too tight or if I get even mildly dehydrated, so there's that.
[hrwvjq0] (score 5, diepte 0) Have you tried vapor barrier socks? You could even try to make your own vapor barrier using bread bags. Wear a pair of thin nylon dress socks, then the bread bag, then your wool socks. This will allow your feet to sweat without soaking your insulation because the moisture can’t escape the vapor barrier.
[hrwk8qr] (score 3, diepte 0) Have you ever tried the foot and hand warmer packets that most ski shops sell?
[hrwt5hs] (score 3, diepte 4) I’m no expert; I just have friends who have Raynaud’s, which is why I’m aware of it. There is, I see, a subreddit for it though. You can probably get better advice there.
[hrxh5g2] (score 3, diepte 0) Others have astutely mentioned the possibilities of vapor barriers, including hands and feet.   They can be a cheap, light, helpful option for chronic cold on extended exposures.     Here is a good link explaining the science and practice . . .

https://andrewskurka.com/vapor-barrier-liners-theory-application/
[hrwkaoo] (score 2, diepte 1 OP) Yup, no good.
[hrwkj93] (score 2, diepte 1 OP) I spent about four years working outdoors in upstate NY, and last winter cycled back and forth to work every day. There was a drawer full of foot and hand warmers. In my experience half the time they never get hot, and when they do it'll unevenly heat my foot creating discomfort around the thing but not preventing me from freezing
[hrwsbca] (score 2, diepte 0) Could you have [Raynauld’s Disease](https://www.mayoclinic.org/diseases-conditions/raynauds-disease/symptoms-causes/syc-20363571)?
[hrx3hvd] (score 2, diepte 1) I have Raynaulds, it’s a real thing. Impossible to regulate feet and hand temps a
In any weather.
[hrx8ebs] (score 2, diepte 1) My wife has Raynaud's and we love to hike and ski, so it's a problem. Super warmers heating pouches inside of gloves seem to help but they are not totally reliable. I just bought her a set of rechargeable heated gloves but we haven't had a chance to really try them out yet. Not sure what to do about feet. Her Alpina Nordic ski boots are insulated but she says her toes still get cold.
[hrxfbvu] (score 2, diepte 1) I was just wondering the same thing. I have Raynaulds and it suuuuuuucks for doing anything outdoors in winter.
[hrx5yk8] (score 2, diepte 1) Yep, vapor barriers are the ticket. Damp sweaty wool socks suck heat from your feet. Try a thin pair of socks directly against the foot, covered with a bread bag, then a thicker sock. This is the method I've used to finally have warm feet while deer hunting.
[hrx0fqa] (score 2, diepte 0) I wonder if the problem is that the rest of your body is a little cold so it's shunting heat to your core and away from your extremities.
[hrzb724] (score 2, diepte 0) Lemme put ya'll on something, usb rechargeable heated socks. They are a thing. They're a tad expensive but they're like a heated blanket for your feet. Pair that with some insulated boots and you'll be toasted.
[nmfscft] (score 1, diepte 1) They don’t work. Feet can get to hot and sweat.
[hrwkd7r] (score 1, diepte 0) They retain heat for a long time (4+ hrs?) and easy to bring along several sets.  Not the most ecologically sensitive solution, but effective and no power supply needed.
[hrwlzlu] (score 1, diepte 2) Bummer!
[hrwkrgd] (score 1, diepte 0) Do your feet get cold while moving, or when stationary? also, do the fleece get wet from sweating? are the boots a bit too tight? You might need boots without lining, or at least without fleece. My experience with fleece is that it is great to keep warm, when stationary, but if you get it wet it gets real cold. Remember to change to dry socks immediatly when stationary, and maybe use bivy shoes that you pull over your regular shoes.
 
I spend a bit of time outside in the winter skiing, and I usually never freeze on my toes/feet. I use a merino wool liner sock, then a thicker wool sock over that. I use both to negate any chafing that could occur, and also the thin merino wool liner can drive moisture away out to the wool sock, keeping the layer touching my skin  drier, which in turn keeps me warm. Both my walking boots, and skiing boots are insulated with goretex i think.
[hrwl7bv] (score 1, diepte 1 OP) I started out with a regular, unlined boot and it wasn't warm at all. I tried different sock techniques with it - moisture wicking, quick dry socks first. Then sheep's wool... actually I tried sheep's wool on one foot and the normal sock on the other for comparison and the wool foot was much much colder (maybe because the sock was too big?). 

Then I tried the regular sock under the wool one on one foot and regular on the other foot and again the one with the wool sock was much colder.

After that I bought my current boots. First day out with the normal socks I was cold, but not *too uncomfortable* but I was moving around a lot. Yesterday and today I was standing still for hours on end while trying to hitchhike and no combination of socks has worked.
[hrwmdof] (score 1, diepte 1 OP) I just put the sheep's wool sock over the merino sock, now there's no extra room in the boot so I imagine my foot will still freeze :(

My other foot I'm only wearing the sheep's wool, we'll see how it goes.
[hrwqxeu] (score 1, diepte 2) You might need bigger boots, so that you can have two layers on your feet, and then you might need some bivy/pullover boots for your walking boots. More layers of air is better for warmth. In the army I used liner sock, wool sock, leather boot, and then the boots you pull over the leather boots all the way down to negative 30-35 celsius (around negative 29-31 Farenheit i guess?) without much discomfort, but when sitting on post in those temperatures you will feel a bit cold, but not freezing anyways I guess
[hrwrggv] (score 1, diepte 3 OP) Don't your feet sweat if it's warmer than -35 though? A major problem is that I have really small feet, so finding footwear that fits is very hard. When I was recently trying on shoes I found that there was no consistent sizing - I'd put on a 39 and it was too small, then I'd try 40 and it was much too big. In other stores a 38 was perfect. So the boots I have right now are hard to get on, but once they're on they fit well.

I'm going to check out an outdoor store for boot covers, and hopefully I'll find some.

Of course it's the same sizing issue with socks - does it matter if the socks are too big? I'm betting it let's in more cold air if there's too big a gap
[hrx43dl] (score 1, diepte 4) my boots are very breathable, but in the summer months I get a bit sweaty feet. I usually take my boots off when stopping for breaks and I change socks if necessary. The best way to be comfortable, is to regulate and adjust your gear every time you can. As for socks, if they are to big, they can clump up a bit in the boots, though not cold, it might cause chafing. they should be tight enough to hold their position, but not so thight that there isn't any room for air.
[hrx65oi] (score 1, diepte 5 OP) A guy at a shop told me to buy a foam pad to stand on, so I'm going to try that out
[nrvhvva] (score 1, diepte 1) What boots are they?
[oe8i7u6] (score 1, diepte 2) I swear by Sorels. I've been out in -35C for hours and feet were toasty. And I get COLD feet!  
[https://www.sorel.com/p/glacier-xt-womens-winter-boot-2164341.html?dwvar\_2164341\_color=010](https://www.sorel.com/p/glacier-xt-womens-winter-boot-2164341.html?dwvar_2164341_color=010)
[k7yg9nm] (score 1, diepte 1) Raynaud's syndrome?
[k7yr1lp] (score 1, diepte 2) Yes, it's Reynaud's syndrome. Thanks!
[hrwp9c6] (score 1, diepte 0) heated blanket maybe?
[hrwsmxz] (score 1, diepte 2) that could only mean restricted blood flow.
are your pants and shoes all loose and comfortable?

are you taking any medications?
[hrwsr86] (score 1, diepte 3 OP) No medication, nothing is restrictive at all
[hrwso1d] (score 1, diepte 2) I ask since there are specific remedies available for that that may address the symptoms more effectively than general camping tricks.
[hrwswy2] (score 1, diepte 3 OP) Can you recommend some? One time recently the underside of my feet turned white after a few days of being out in the cold. After taking a long, hit shower they turned a little bit red but there was never any tingling or swelling
[m536j12] (score 1, diepte 2) this is old but would per say a grocery bag work?
[m5i2v04] (score 1, diepte 3) I also just found this thread and wondering the same
[m5sdl3k] (score 1, diepte 4) lol i just ended up using some bread bags but i feel that it would work similarly
[hrx5ovg] (score 1, diepte 1 OP) Single socks, no matter the material, aren't working. Someone just suggested standing on a foam pad for insulation, so I'm trying that
[hrx1p4h] (score 1, diepte 0) Make sure your not wearing super compression base layers, that your socks aren't too tight, and that your layers aren't restricting your blood flow. Your limb ratio could be off. I'm 6'1" with an odd torso and long legs. I have trouble keeping my feet warm also. It might be something you really can't fix completely. Depending on your age, talk to your cardiologist about it if other methods aren't helping.
[hrx8k2q] (score 1, diepte 0) Many many thick wool socks. This is the way.



Search for military surplus from your country, every country has some and it’s always high quality in areas with cold. I’m Canadian, so our surplus has lots of high quality wool goods from the 70s-90s. Cheap and effective, some other wool socks of comparable quality are like 100-200$ ski socks


5 layers of wool socks, get boots that are a few sizes bigger.

All else fails, move somewhere warmer
[hrxln26] (score 1, diepte 0) I use Dove deodorant (the white solid kind) on my feet. No more sweaty feet and the smell great too, thus preventing nasty boot stank.
[hrxonrp] (score 1, diepte 0) 45 nrth boots
[hrybtx5] (score 1, diepte 1 OP) It's tricky. One cotton sock is better than one wool sock (for some reason 🤷) but I still freeze. That's actually what I was wearing when I started this thread. My feet seem to *always* sweat, particularly the right one. Can't be helped. 

So as an experiment I just put one sheep's wool sock in my right foot, and a Merino wool sock and a sheep's wool on my left. The left boot was a bit tighter, but after spending some time outside it was also mucb warmer. Presumably since the inner sock collects all the sweat 

Of course I was only outside for an hour or so and it was all spent walking. The true test will be standing in one spot for several hours tomorrow. A man at an outdoor shop told me to buy a foam seat cover to stand on though, said it's what he does when he's out for long periods. So I'm gonna try that.
[hryew5g] (score 1, diepte 0) You might have circulation problems. Beyond great, stretch your feet, get blood flowing to them. Check if you're boots are too tight, that would restrict blood flow
[nrvi16p] (score 1, diepte 1) Which pair do you recommend
[nybc5ut] (score 1, diepte 2) Have you found a pair ?
[nybrghm] (score 1, diepte 3) No
[oe8if5h] (score 1, diepte 4) Look for hunting socks [https://topconsumerspick.com/guide/best-5-heated-socks-for-hunting-of-2025-ultimate-cold-weather-foot-protection-od2/?gad\_source=1&gad\_campaignid=23387787722&gbraid=0AAAABAUBYWtNz\_fWIwA8IxVTm65cyd8qP&gclid=Cj0KCQjw7cLOBhDmARIsAGsuA0nyOgluO48ERwSHzhjOI59lxDOcoty8AMS29o5MAfM013OtUKaakxQaApfREALw\_wcB](https://topconsumerspick.com/guide/best-5-heated-socks-for-hunting-of-2025-ultimate-cold-weather-foot-protection-od2/?gad_source=1&gad_campaignid=23387787722&gbraid=0AAAABAUBYWtNz_fWIwA8IxVTm65cyd8qP&gclid=Cj0KCQjw7cLOBhDmARIsAGsuA0nyOgluO48ERwSHzhjOI59lxDOcoty8AMS29o5MAfM013OtUKaakxQaApfREALw_wcB)
[nyebe7r] (score 1, diepte 1) \>They work hardly few hurs. Doest sole long night problem. Useless
[nyed775] (score 1, diepte 2) Try the brand Snow Deer, some of their socks last 8-10 hours. Can be found on Amazon.
[hs0ea1q] (score 1, diepte 0) I added aerogel insoles to my boots, and my feet stayed much warmer. Most recently used MCR Toasty Feet.

Also did other things mentioned here: keep insulation loose on feet so blood keeps flowing, keep core warm, use layers to keep feet dry ish.
[hs0trhb] (score 1, diepte 0) 1. Wear merino socks, even if they seemed problematic once. Cotton never warms. 
2. Ensure your socks and footwear are not too tight.
3.  Consider down booties for camp shoes.
4. If you're stationery, your feet will be much colder than they would be with continued exertion.
[hs1d32r] (score 1, diepte 0) Wear two pairs. Inner and outer sock. The only issue is sweat, but that’s a sacrifice you’ll have to make for warmth. Maybe a compression sock as the inner. Just an idea.
[hs1grng] (score 1, diepte 1 OP) Don't compression socks restrict blood flow?
[hs3k9rr] (score 1, diepte 2) It depends on the sock
[hsuf8x4] (score 1, diepte 0) Make sure you're not overly tight in the boot, when your feet are too tight they get too cold. It keeps the blood from flowing properly
[hwdwyqb] (score 1, diepte 0) The thickness of your socks matter too, i bought my wife some smartwool mountaineering socks that are super thick, they almost seem like a towel on the inside, for camping in the cold. She didn't have any problems and her feet get cold like you're saying.

Here are pictures of the socks, there were also these bison socks that were thick as well but i didn't try those

https://imgur.com/a/LaxLpBi
[kaazeww] (score 1, diepte 0) Old post, I know, but I got here from Google. Have you tried taking a daily iron supplement? I know it sounds silly, but taking supplemental iron has a very real effect on body temperature. 

I live in an environment that's very hot and humid for most of the year, and so I'm accustomed to being hot. I struggle during the month or two where it actually gets down below 50°F, so that's when I start taking iron, which after only a few days has me running very hot all the way to my fingertips and toes. Worth a try for you, I think.
[lx681l7] (score 1, diepte 0) OP i'm in this exact situation. Please tell me you found a solution
[lx6dftx] (score 1, diepte 1 OP) I did,  but damned if I remember what it was 🤷

Might've been something like bag > sock > bag > shoe

Or

Bag > sock > bag > loose sock > shoe?

Or

Sock > bag > sock > bag > shoe maybe
[lx6do9w] (score 1, diepte 2) Bag? Like plastic bag? I have raynauds so I am trying to find a solution that works for everyday use.
Thanks for your response
[m79gs03] (score 1, diepte 2) What kind of bag ?? We need to know 😭
[m79gvmi] (score 1, diepte 3 OP) Bread.
[m79h28v] (score 1, diepte 4) Do you still use that trick (which sounds incredibly bothersome) or have you accepted your fate and decided to live forever with cold feet during winter ?
[m79hdx7] (score 1, diepte 5 OP) I'm no longer hitchhiking through Finland 🤷
[nmftcr7] (score 1, diepte 0) During a very deep snow. I put on thick socks , my boots, then a pair of my husbands work boots. It worked. No cold feet. Or put thick bedroom slippers in a large pair of work boots
[npuw9sa] (score 1, diepte 0) Und was hat geholfen?
[nx0atf8] (score 1, diepte 0) hey OP i hope u are doing well, did u happen to find a working solution cuz im in quiet the same position and usually its bearable, but since i am planning on hiking in some rough condition -had to turn back bfr in a prvs hike out of fear of losing my toes, cuz it went from cold to numb to painful-  i was hoping u might have found a solution or tricks that i could use to keep them warm and from sweating cuz thats when the cold sneaks in.

i so far tried wool insoles and some cheap car sunshield as a DIY, wool socks, patch warmers and no solution was also planning on using plastic bags but ppl recommended against it.

so if u have ever figured it out since the post id be grateful for ur help
[o2ci1gx] (score 1, diepte 0) Snowmobiling suit
[hrwrnzy] (score 0, diepte 1 OP) My core is as warm as it gets. I've got Merino wool base layer, fleece lined pants, a fleece jacket, fur lined jacket, and fleece lined down jacket with heat reflectors.

I've also got a balaclava and fleece lined beanie. 

Only my extremities get cold
[hrwsgkt] (score 0, diepte 1 OP) Maybe 🤷
[hryaewb] (score 0, diepte 0) An old man taught me that thick clothing, boots ,etc. are no good if it's too tight, e.g, wearing 2 pairs of wool socks jammed tight into your boots has no insulation value ( which is what I was doing). I switched to 1 pair of normal cotton socks (prevents sweating, allows heat to fill the open areas of the same boot. I've never had cold feet since.

=== THREAD 3l19xh ===
SUBREDDIT: r/Fitness
DATUM: 2015-09-15  SCORE: 20  REACTIES: 48
TITEL: Have always heard you must have your feet at shoulder's width when squatting, but have been told by an athletic trainer that with my body type (femur shape) I should squat wide. Thoughts?
POST (source_id=post):
I'm just looking for general opinions from experienced lifters. I trust this trainer completely as he used to train NFL athletes, but would just love some thoughts or conversation on the topic. I've never seen anywhere about different body types needing to squat differently, until now.

This is the article he referred me to when he did the 'test' on me to show how different my range of movement is from another gym patron. http://www.theptdc.com/2015/02/why-people-must-have-different-squat-stance/

I've always had trouble squatting and figured it was purely my hip mobility (which is still a bit of a problem) but no amount of stretching was helping. With a wider stance I can easily get to at least parallel while keeping decent form (I think).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cv297pq] (score 69, diepte 0) There is no universal foot position when squatting.   

A proper squat is the following four things, and ONLY these four things:

* a stable, vertical barpath
* hips, knees, feet tracking along the same plane
* a braced, neutral spinal position
* Hips break parallel

All other facets of a squat are variables to help you reach those three aforementioned requirements.  It can be broken down a little further but this is the meat and potatoes of it.
[cv29lif] (score 15, diepte 0) The whole feet should be shoulder width wide is one of those myths that refuses to die along with your knees shouldn't go past your toes. There is no 'right' way. It varies on your build. Your trainer seems like one of the few PT's who understands this. Listen to him!
[cv2fzld] (score 7, diepte 1) Aha my left foot and knee never track together because of a club foot, I just squat quite wide and keep my left foot pointing out slightly
[cv29mpi] (score 5, diepte 1) This is it right here. Nicely put. Place your feet wherever you're comfortable so long as you get the key points down.
[cv29tnp] (score 5, diepte 1) Spot on, squat however you like (foot position, torso angle, head angle etc..), as long as you meet these requirements. Required muscle activation is also a big one, narrower feet placement tends to be more quad dominant, wider more ham/glute.
[cv2v91a] (score 5, diepte 7) cmon' bro.  You can trust us.
[cv2i5au] (score 5, diepte 1) > hips, knees, feet tracking along the same plane

(serious question) is it possible to have your knees and feet tracking on the same plane but not your hips?
[cv2icbm] (score 5, diepte 2) I'm not entirely certain I understand.  The hips don't really track in that way, but they're a zero point.  The femur starts there and your entire leg should track over the same plane.
[cv2l55f] (score 5, diepte 0) https://www.youtube.com/watch?v=Av3LO2GwpAk

Take a gander at these videos and adjust your stance appropriately. 

Hip and dorsal (ankle) mobility are important factors, but your overall body proportions are probably more important. 

It may not be possible for you to squat below parallel with a narrow stance and maintain an upright posture. This is fine, just take a wider stance and maybe put 5 lb plates under your heels if needed.
[cv2hfnk] (score 4, diepte 2) I cannot in good conscience tell you what's wrong without seeing a video from front and side of your squat.

You may want to be more mindful of how wide you're keeping your knees and how tight you're keeping your UPPER back.  Another general cue that helps you keep a more vertical barpath is break at the hips BACK, knees OUT (not forward)
[cv2ii5c] (score 4, diepte 3) that answers my question, thanks! :)
[cv2adhg] (score 4, diepte 0) I have long femurs.  I squat with a wider stance and my toes rotated out probably around 45 degrees to help with knee tracking.  
  
Has made a massive difference in reachable depth for me.  Good luck.
[cv2h4aq] (score 3, diepte 1) I tend to struggle with having the barpath vertical. On the heaviest lift(around 85-90kg for me), I struggle like hell to keep the bar on the same path, I tend to almost lean over with my back. Any tips?
[cv2lyh9] (score 3, diepte 3) I'm really pretty wide with my knees... I'm probably gonna post a formcheck on an alt.
[cv2jt48] (score 3, diepte 2) It could easily be poor form, however it could be that it's just too much weight for you.

You either can't push up with your quads or stabilize your core enough, so you end up pushing the weight forward which allows you to raise your legs, then you partially do a good morning to raise the bar back up in position.

If you can stay vertical at lower weight, then that's most likely the case. On a side note, progressing this way won't help much, as you're turning it into a back workout.
[cv2ib0m] (score 3, diepte 2) All movements.... Please read that..  ALL MOVEMENTS as related to the human body can be broken down into a few universal truths if you understand them.  All the other things we hear about them is nonsense parroted by people that don't understand the movements themselves.
[cv29ret] (score 3, diepte 1 OP) He's definitely an experienced one! Only wish I could afford to keep going to his classes!
[cv2jclc] (score 2, diepte 2) Recently I've been using the Rippetoe cue "Pull your ass out of the hole" which seems to keep my balance in the right place and I think it has improved my bar path. This is all subjective as I don't have before/after video to prove it.

The idea is there is a cable attached to the base of your spine pulling upward.
[cv2m117] (score 2, diepte 3) That might help. When I'm at depth, I tend to want to move the bar foremost, and not my legs/butt.
[cv2m4oh] (score 2, diepte 3) I'm thinking of deloading, because on other weights my form is better. Perhaps deload to 70 and start adding 2.5kg per session again? Following SS
[cv2n3vr] (score 2, diepte 4) Sounds like a good place to start. Just make sure you can stay upright and follow a vertical path at 70kg.
[cv2kswc] (score 2, diepte 2) I've found that pulling my shoulderblades together (as if I'm setting up for a deadlift or bench press) has really helped with keep my core tight, rather than just thinking "oh, core = abs", and has kept my squat from turning into a good morning (right about at the same weight as you)
[cv2lwi7] (score 2, diepte 3) I will try that tomorrow. Thanks!
[cv2mjcm] (score 2, diepte 2) Maybe start front squatting? It can help you keep from falling forward, and might translate to better regular squats.
[cv2vp0s] (score 2, diepte 2) Sounds like you're doing a good squat-morning, I had the same issue, I had to just keep in mind to keep my abs braced the entire time and that helped tons for me but I'd post a form check just to make sure.
[cv2hyj0] (score 2, diepte 1) Does this translate to deadlifts too? I find that I'm only stable with deadlifts if my feet are wide to balance these points.
[cv2l4qu] (score 2, diepte 1) > hips, knees, feet tracking along the same plane

Widening my stance and keeping with this principle has helped me avoid knee pain. When I used a narrower stance it was easier for my knees to track out of the plane of my hips and feet.
[cv2ahd8] (score 2, diepte 1 OP) That sounds just like my stance. Good to know it works!!
[cv2f115] (score 2, diepte 1) I use the same position, initially I tried doing it in the position a lot of people on here were saying it -must- be done, however I couldn't keep my heels on the ground doing it that way. I've seen a massive improvement since I've adapted to my build.
[cv2gn61] (score 2, diepte 0) Whatever is comfortable. There are plenty of "correct" forms and a lot of it just depents on your body type and current level of mobility. Without weightlifting shoes my feet are a few inches outside of my shoulders. With shoes I can squat with my heels touching.
[cv2l1as] (score 2, diepte 1) >Most people don't have the ankle-flexibility to squat with feet shoulder-width apart.

This has less to do with dorsal flexion and more to do with body proportions:

https://www.youtube.com/watch?v=Av3LO2GwpAk
[cv2ppi6] (score 2, diepte 0) I've always liked [This](https://youtu.be/qySRWjqctok  ) video because it shows that different styles of squating can ultimately produce the same result. There's no one way to do it right, just like there's no one way to do it wrong.
[cv2sbr8] (score 1, diepte 3) What? On that notion, why should any of it? : Because people aren't all built the same.
[cv31s0o] (score 1, diepte 4) While not all people are built the same, we are built similarly enough that there are basic rules we can follow during movements.

For example, nobody's scapulae are closer to their pelvis than their humeri. Therefore we can have the rule that the bar rests on top or underneath the spine of the the scapula during a back squat.

What I'm asking is how can anybody's neck be in a better position at hyper extension than at neutral?
[cv2s8p7] (score 1, diepte 5) The whole point of an alt is to remain anonymous, so I don't think I'm gonna link it.
[cv2s9kp] (score 1, diepte 3) I've never done front squats before... I'll try it out!
[cv2stha] (score 1, diepte 2) could be lots of things. post a form check.
[cv2wag4] (score 1, diepte 3) Googled it, and that seems to be my problem. Well, kinda. On my way down, I feel I keep a pretty good form. Bar moves straight down. It's when I try to get up that the problems come. I perhaps need to keep my elbows down more?
[cv31kp9] (score 1, diepte 2) You have either weak quads, weak core, don't know how to breath properly/brace yourself, or just don't have proper form
[cv3mfjo] (score 1, diepte 3) How do I breath properly? Breath in when you stand, breath out as I'm going up?
[cvd754y] (score 1, diepte 4) yup; pretty much breathe in before the rep, tense the core, go down, and as you pass about halfway up breathe out forcefully. These should be fairly big and unnatural breaths.
[cv30d0i] (score 1, diepte 1) Brilliant reply sir
[cv2nojf] (score 1, diepte 1 OP) That's a great little series! Really drove home the fact that the narrower stance mentality is a myth. I do use lifting shoes, which help a ton too.
[cv2nsdu] (score 1, diepte 0) Find what's comfortable and go with it. As long as it doesn't hurt and you can go deep enough then you're fine
[cv2p128] (score 1, diepte 0) I thought so too, but when I started squatting wide and with flaired feet my squats suddenly became easier, I hit depth, had not problems with mobility, and buttwink went away. You should definitely do it if your hips are built for it, it makes an amazing amount of difference.
[cv2qg94] (score 1, diepte 0) Go with the trainer. I use a wider stance also due to how I'm built and how comfortable I am. Will help you get your deep squats, more comfortable and better stability.
[cv32pba] (score 1, diepte 0) Yeah, it's kinda hard to find your own squatting form, I have a long torso relative to my legs so what works for me won't work for you and viceverse. The whole knees behind toes thing is also a myth.
[cv2ny1v] (score 0, diepte 2) Why should head angle be an acceptable variable?
[cv2dx8b] (score 0, diepte 2) Just film on your phone and post here for form checks.  You shouldn't need a trainer once you get the basics down.
[cv2jeoo] (score -1, diepte 0) Most people don't have the ankle-flexibility to squat with feet shoulder-width apart. That's why your trainer is correcting your form to a wider stance.


But narrow stance squatting is supposed to be easier on your groin/hip muscles, and is commonly prescribed to people with hip-mobility issues. That's probably why you've heard that it's the "best" way to squat.


While working out with the trainer, I would recommend just sticking to what he says, but if you ever want to see what the fuss is about. Try squatting with small weight plates (5lbs should do the trick) underneath your heels. You should find it much easier to get appropriate depth squatting even standing at shoulder-width.

