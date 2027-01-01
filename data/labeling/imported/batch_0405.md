# Label-batch batch_0405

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
Schrijf het resultaat naar `batch_0405.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: la17zq, 9qp769, 44b49r, img3e8, 1k3ei4k).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD la17zq ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-02-01  SCORE: 7  REACTIES: 30
TITEL: Barefoot hiking shoes
POST (source_id=post):
Ive been diving into the world of barefoot shoes due to some issues with other shoes, so I’m switching all my shoes over to minimalist/barefoot (and of course going barefoot when I can!) I’m looking for a pair of shoes that can handle daily hikes/walks in the woods.  Not backpacking, but steep, hilly, muddy, some rocky and not always on a trail. I was thinking of Vivo barefoot tracker, but it is sold out. Anyone tried Zaqq hiqe shoes?  Lems boulder boot has too many negative reviews about the soles being slippery so I’m apprehensive about them, but they *look* great.  

Ideally: 
some decent traction,
vegan (but this seems hard so will get leather for right shoes),
can be worn spring/fall/summer (removable insoles are nice),
waterproof (or ability to add waterproofness)

Do these exist?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gllg8t4] (score 8, diepte 0) Any minimalist trail running shoe would work
[glm5q4f] (score 6, diepte 0) Go for Vivobarefoot. They are on the expensive side, but you get what you pay for. I have been purchasing their products for 3-4 yr now and none of them have broken down yet.

Just give it some time for them to restock their shoes. They just had a new year sale (which they've done every year so that's nice). They're always low stock in the winter because of the sale, and they are experiencing an exponential growth in popularity. They are trying to keep up with demand without  loosing their sustainable product business model. (All their shoes are made of recycled materials, algae, and I believe their leather products are sustainable as well)

Just keep your eye on their website and new styles will usually pop-up around march. Also they have a revivo barefoot store that is used vivobarefoot shoes that have been professionally refurbished and they are reduced in price because of this.

&#x200B;

Shoes I own:

\-2 pairs of primus swim/run: They are great for summer/spring hiking, ESPECIALLY when the conditions are wet. Fun to use in the water, and they drain/dry easily

\-Tracker FG: They are great for hiking in the winter/fall. I don't have an issue with slipping, sliding when there are leaves or snow. They work great in mud; I wait fir mud to dry and it LITERALLY slides off.

\-Stealth III: They are comfortable, they are an everyday/active shoe type.

&#x200B;

Gripes with Vivobarfoot:

\-If you're hiking for extended periods of times (more than a couple of days) you may want a more padded shoe, especially on rockier hikes

\-Revivo is still kind of pricy even though they are used

\-Their supply no longer matches their demand so that can be frustrating (but like I said earlier, its sustainable so its not gonna be easy to mass produce them)

\-Personally, I like their hiking/active/outdoor shoes so its frustrating when they put more effort in everyday shoes (That a personal opinion though)
[gllj6rn] (score 5, diepte 0) Would you consider sandals?
[gllbi3x] (score 4, diepte 0) Feelgrounds have a patrol boot that may be worth you looking at. Can’t vouch for the brand as I’ve never had them myself but heard good things. 

I personally use the vivo magna trails for hiking. They aren’t waterproof but resistant and are actually pretty good at keeping it out compared to boots I’ve had that claimed to be completely waterproof.
[glm0zwb] (score 4, diepte 1) Yes
Got the vivo primus trail SG, use them constantly for hiking, playing soccer, and occasionally trail running
[gllc91j] (score 3, diepte 1 OP) Thank you!  I’ve looked at the patrol boots and they look really great, but are sold out of my size.  Maybe they’ll be restocked soon.  I’ll look at the Magna trails.
[glmp5z1] (score 3, diepte 1) We will have a Feelgrounds review coming up! I had only heard of the company very recently, so I am very excited to check out a new bramd!
[glniimv] (score 3, diepte 1 OP) Thank you so much for this in depth info!  I’m glad they are keeping it sustainable even though demand is growing.
[glm9r56] (score 3, diepte 0) The Sole Runner Transition Vario may hit all your points. I can't confirm if the sole does what you want it to do. Vegan, has winter inserts both sole and for the upper that can be removed, and can be waterproofed.
[glmbcej] (score 3, diepte 0) I've been wearing the Merrell Trail Glove 4 for hiking and trail running.  It's thicker than a lot of "barefoot" shoes (~10.5mm stack height) but they've been great going on two 60mi backpacking trips and a 27k trail race. 

Edit; definitely not water proof.
[glmehap] (score 3, diepte 0) Everybody has their preference, but I've been really impressed by my Freet Mudee boots. They are a UK based company. It is vegan material. I added nikwax before the wet season. I've worn them in mountain snow and the only water that got in was through the top, which I remedied with gaiters. The traction isn't great, but the trade off for greater ground feel & grip due to thinner soles offsets that in my opinion. 

Best of luck in your decision making.
[gln9jak] (score 3, diepte 0) [Anya’s Reviews’ thoughts.](https://anyasreviews.com/best-barefoot-hiking-boots-zero-drop-flexible/)
[gllpdqn] (score 2, diepte 1 OP) I sometimes wear sandals hiking, but for now I am really looking for foot coverage/protection, plus ability to wear into cooler weather (but not deep winter).
[glm2ot1] (score 2, diepte 0) joe nimble wandertoes or wandertoes 2.0 depending on how thick sole you want. I have the regular version at it is very a nice boot for everyday use and hiking(have not hiked yet personally).
[glm44mc] (score 2, diepte 0) I use [Xero Terraflex](https://xeroshoes.com/shop/terraflex/terraflex-men/) when I go hiking (which isn’t super often), and I’ve really enjoyed them. Nice and light, and good traction with the sole.
[glo6z54] (score 2, diepte 2) For hiking, drying easily and quickly is way more important than being waterproof. Shit happens and there is no way of waterproofing shoes from the top... Once wet though, waterproof shoes will take forever to dry. If at all, depending on what climate you find yourself in. Quick drying shoes and take care of the rest at sock level.
[glmc6en] (score 2, diepte 0) Maybe the [Softstar PRIMAL RunAmoc](https://www.softstarshoes.com/primal-runamoc.html)?
[glmvx8z] (score 2, diepte 0) Heard a lot of good things about these from a friend who used to rock an older version of these - Feelmax Kuuva https://store.feelmax.com/kuuva-5-brown
[glmwyaf] (score 2, diepte 0) I hunt in my Merrell vapor gloves when it’s not too cold, even in extremely rocky terrain. I think it’s a misnomer that you need a specific pair of shoes for every different activity.

Even David Crockett, the legendary hunter, would go out into the wilderness with just thin leather moccasins on his feet.
[glnqm4f] (score 2, diepte 0) I've got the Vivo Magna Trails, I've hiked in them and gone travelling in them too through Asia. Haven't had any issues with them for any of it!
[glpsxa9] (score 2, diepte 0) I have the Vivos and they are great in many ways - wide, soft, great ground feel, warm - but they have lousy traction on ice and snow. They work really well on rocks and grass and dirt etc etc but they are next to useless in snow.
[glt7l5b] (score 2, diepte 0) Xero shoes. Mesa trail or any other of there hiking shoes are great.
[glx5ztu] (score 2, diepte 0) Vivobarefoot fan here. I’ve recently bought the tracker fgs and I am really happy with them. They are super comfy & warm for the wet & cold days in the UK. Vivo have a water resistant version of the primus trail fg too. They’re sold out bit you may get a pair on revivo.
[glph05u] (score 1, diepte 2) Magna trails I can recommend. If you’re after vegan version just be careful as I believe they do one version of the shoe using merino wool as well. I have the completely vegan version and they are very good.
[gllksh3] (score 1, diepte 1) This.
[glnjfps] (score 1, diepte 2) Yeah of course, I hope you find what you are looking for! Trail-running is a great activity to get into!
[gml2ysc] (score 1, diepte 1) I've been looking at the Tracker FG but there just doesn't seem to be enough grip for really slippery muddy conditions. I live at the foot of some steep British hills and the slide is real. Are yours really holding up OK on steep muddy hills? 

I would love them to reintroduce some SG boots but it doesn't seem to be happening. 


I've been using Xero Alpines due to the fact they appeared to have deeper lug depth than the vivos.
[itsekzy] (score 1, diepte 2) Hey! What shoes did you pick in the end? Could you share your experience. I’m also looking for good barefoot hiking shoes as well as walking and running
[ittyd71] (score 1, diepte 3) Hi! I have very slippery conditions, so during the wetter seasons I wear Vivo Tracker Forest ESC which are great. The soles are a little thick to allow for such deep traction, but still very flexible. They're leather and waterproof as long as you take care of the leather.

In summer I wore panta sandals, would also like to try Earth Runners. I'm still looking for a good inbetween shoe, I've ordered some vivo primus trail shoes but they haven't arrived yet.

For road running and firmer ground waking in cool conditions I've been using Skinners. They're great for cooler weather but in summer will make your feet too sweaty. The ground feel is amazing but they aren't the widest at the toe.
[itu3xw8] (score 1, diepte 4) Thank you!! Do you feel like it’s strengthened your feet?

I’ve recently started hiking and i think my flat feet are causing me ankle pain post hike. I’ve been told walking posts really help with this but I generally want to strengthen my arch and joints in general. So, wondering if you’ve felt any different
[itu865o] (score 1, diepte 5) I never really had an issue with my arches in the first place but do think it's helped me with my whole alignment. What you're describing could be anything from core or hip mobility issues all the way down. I would recommend a mobility program to start with, to supplement barefoot hiking. Try something like Tom Morrison's "strength and mobility method" although there are tonnes to choose from.
[glnq40y] (score 1, diepte 1) >Edit; definitely not water proof.

Most definitely not! Annoys me to no end when I wear them as casual shoes, step into a super-shallow puddle, and my feet get wet :P
[glniq2v] (score 1, diepte 1 OP) I like that those have a Vibram sole!
[glnikir] (score 1, diepte 1 OP) I keep hearing about freet mudee...I’ll check them out!
[i0ydzul] (score 1, diepte 1) \*Davie Crockett
[j24tncx] (score 1, diepte 2) *Davey Crockett
[j2amyb9] (score 1, diepte 3) You passed the test. Well done.
[l9ikh5v] (score 1, diepte 0) Hykes Trailblazers are my favorite barefoot hiking boots. Waterproof and slip resistant. :)
[lfmrven] (score 1, diepte 1) This account claims to be a customer, but has also admitted to working for Hykes. Do not assume their reviews are genuine please.

[https://imgur.com/a/7Bwvt18](https://imgur.com/a/7Bwvt18)

This user is in breach of the Reddit Content Policy, rule 5, for "impersonating an individual or an entity in a misleading or deceptive manner."

=== THREAD 9qp769 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2018-10-23  SCORE: 36  REACTIES: 30
TITEL: Niagara Falls Half Marathon - first barefoot half
POST (source_id=post):
\### Race information  
\* \*\*What?\*\* Niagara Falls Half Marathon  
\* \*\*When?\*\* October 14, 2018  
\* \*\*How far?\*\* 21.1 km  
\* \*\*Website?\*\* \[race website goes here\]  


\### Goals  
| Goal | Description | Completed? |  
|------|-------------|------------|  
| A |Run strong over whole course | \*Yes\* |  
| B |< 1:40 | \*Yes\* |  


\### Training  
Followed the 16 week half marathon program from the Runner's World Run Less Run Faster book, which I've been using almost exclusively for training since I started about five years ago. It's gotten me some good results (18:24 5k, 38:09 10k, 1:25:36 half, 3:03:56 full; all back in my shod days), so I stuck with it again this season. Program consists of one day at the track, one tempo run, and one long run (I ignore their aggressive prescribed pace here and just go easy).    


\### Race strategy  
Even though I did a 15k (1:10 finish time) tune up race about a month previous, I wasn't really sure where my fitness was at. I decided to line up with and go out at a 1:45 target time, and just see how I feel. If I felt great at that pacing, which I was hoping I would, I would pick it up and hopefully shoot for sub 1:40 (even though that pacing would be quicker than my 15k race).   


\### Pre-race  
As I usually do, had a lot of throwaway gear on to keep warm. Arm warmers made from socks, old hoodie to abandon, then some hat, gloves, and thermal socks from the dollar store. Unfortunately, the light rain and wet roads didn't help in my attempt to keep my feet dry and warm before start. Long lines at bathroom and being in a group of friends didn't allow me to do a warm up like I usually do.

Countdown begins, so I remove my wet thermal socks as the people around me realize I'm crazy.  


\### Race

Gun goes off, and as most people do, they get excited and go out way quicker than their corral bunching implies they should. I tell myself to run my own race, and let anyone that wants to pass me pass me, without trying to keep up and burn unnecessary energy too early.

My first 3k splits are consistent and perfect for 1:45 finish, and I'm already starting to catch a lot of people that passed me at the start. I'm already finding the course to be a bit lonely at this pacing, but then I turn around and notice that there's a group of people using me to pace them. After 3k, I start speeding up, partly because I feel good, partly because I don't want to be pacing others. 

I spend a good majority of race just slowly catching up to the runners in front of me, running with them for a short period of time, then dropping them because I want to go faster. I passed a LOT of runners, especially in the back half of the course.

I take my water and electrolytes diligently, but the cloudy weather and cool temps (and puddles I get to splash through) eventually have me realize that before/during race, I've drank too much fluids, and need to use a rest room (they're usually at every aid station every \~2.5k). I go through a couple of aid stations that don't have a rest room, and at \~16km, I pull off course to pee on a tree. I'm annoyed because I've just passed a good amount of runners, and waste almost a minute on this task, then have to re-pass these runners again.

5k left, and I want to hurt. The course feels really lonely, as there's only \~1300 half runners, and at this pacing (I've almost caught up to 1:40 pace bunny now), there's just not too many people at this speed. I push the pace to 4:30/km or lower, and I welcome the pain and keep pushing for the finish.

With about 1k to go, I start pushing the pace even more (21st km was 4:03 according to strava). I think I started my finishing kick to early, but I'm in it now, so I just commit and push.

Coming in to the finishing chute, I see another runner just ahead, so I drop the pace even more (last bit of race was at 3:05/km according to strava) so I can pass another runner, since that was theme of my race apparently. I never did catch the 1:40 pacer, but I see the time on the arch and it reads 1:39:xx, so I think I'm pretty safe. I finish and feel strong and elated.

Girlfriend's mom was near the finish and managed to snap a pic (she was also holding my post race shoes).  


\### Post-race  
There's a massage tent, so as I'm walking around answering people's questions about the lack of shoes, I stop in and get my feet massaged. Eventually link up with girlfriend's mother, and we wait and watch for my girlfriend and her sister to finish.   


\### What's next?  
Took a week off running, but have been back it (in sandals now) just doing easy recovery runs.    


\### Barefoot  
Last year, after three years of running, I ran almost entirely in sandals (Xero diy 4mm), with some of my long runs done barefoot. After finishing a half marathon in them at end of season and recovering, I decided that this year I would focus on true barefoot running. 

I ran on the treadmill in sandals throughout winter bc Canadian weather, then my first month of transitioning to barefoot outdoors was interesting. Had a few blood blisters and blisters that I had to be careful with, but after about 4-6 weeks, I kind of hit my groove. Did only easy running with strides in the first couple of months, before starting my 16 week program and doing my workouts.

Had a lot of people during the race comment on my barefootedness. 1300 half runners, and 3800 runners across all distances, and I didn't meet anyone else barefoot. Did get props from one guy in vibrams though. 

The 15k race I did the month previous, smaller event, maybe 4-500 runners, found one other barefooter who did the 5k.   


\### Pictures  
\* \[Finishing sprint 50m from finish (3:04/km pace according to Strava)\](r/https://imgur.com/C6zhhwE)

&#x200B;

\### Strava link

[https://www.strava.com/activities/1904846397](https://www.strava.com/activities/1904846397) 

  
First time doing a race report, hope formatting and content are okay. Sorry if it is too wordy.

TLDR is ran barefoot, had fun, felt strong, passed a lot of people.

&#x200B;

\*This report was generated using \[race reportr\](r/http://racereportr.azurewebsites.net), a tool built by \[/u/BBQLays\](r/https://www.reddit.com/u/bbqlays) for making great looking and informative race reports.\*

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e8audlb] (score 8, diepte 0) Good job!! 

So do you have to wear shoes before the race, so you can go to the bathroom and stuff, and then have somebody hold them while you are running?
[e8av42u] (score 6, diepte 1 OP) I did at my tune up race since it was smaller, but with larger crowds and logistics, I just had my throwaway thermal socks which were pretty thick for pre-race bathroom protection and just comfort and warmth in general. Bathrooms were also quite clean considering it was early.
[e8bezue] (score 6, diepte 1 OP) Being alongside more runners helps greatly in the mental aspect of a race, in my opinion. I did the Scotiabank Toronto Waterfront Marathon in 2014, which has about 5000 runners doing the full, and 10000 doing the half (we shared the first 20k of our course with them). When you're out there pushing yourself, and you look to your side and see other runners pushing and surging and running strong, it helps you stay in it. I've also done local events where the half might have 1-200 people, and I'll find myself alone for 5-8k at a time after the groups break up. Feels silly paying money to run a course alone, and it's harder to stay on pace when I'm doing it solo.

&#x200B;

For transitioning, I think trevize did a good job summarizing his experience. To expand on it, I found my cadence jumped up to 200+ when I went unshod, where as it was around 180-190 in sandals. It makes sense though, as the body will naturally want to take smaller steps with less impact versus long strides with high impact. I found at the track or on smoother paths, I could "open up" my stride a bit (200 bpm) when I was running fast and strong, but on rougher roads, it wasn't unusual to find my cadence at 220 bpm (a bit high if you want to talk about running efficiently). I was glad the race course was on the smoother side so I didn't feel like I was overdoing it with cadence.
[e8as9e1] (score 5, diepte 0) > I remove my wet thermal socks as the people around me realize I'm crazy.

Thanks, me too!
[e8artx5] (score 4, diepte 0) nice. thx for sharing. hope it was enjoyable
[e8arvou] (score 3, diepte 0) Nice time! Especially given the elevation gain. You look like you're having fun too.
[e8bkj2l] (score 3, diepte 3) Yeah I saw that. My biggest influence is is Abebe Bikila. If he can be fast I know I can.
[e8cq0f9] (score 3, diepte 3) I came here from /r/running, and want to say that while I wouldn’t do what you guys do, I give you mad props for doing it. I haven’t come across any unshod runners yet, but occasionally I see someone in Vibrams and my reaction is “woah, that person is on a whole other level”.
[e8bhtsa] (score 3, diepte 3 OP) Oh yeah, completely agree with you. I'll take 20-40 steps over 180 instead of 20-40 steps below any day. And I agree that the inefficiencies from 220 bpm when it comes to speed is overshadowed by the body protecting itself with the smaller steps. Again, I'm not actively trying to take short strides or anything, it is just what my body does naturally to protect itself when I go unshod.

I'm not sure in what direction my running is going to go in the future, but hopefully I am back here next year and/or beyond that with more barefoot race recaps. I feel like I've lost some speed I used to have in the past, but I'm not entirely sure if that's caused by or just coincidental to going minimal/unshod.
[e8bi345] (score 2, diepte 1) I love that. Especially when you not only  complete it but this crazy person also beat them in the race. It screws with there worldview and hopefully makes them more skeptical of "common knowledge" and more open minded. My plan is to run a half next spring unshod and hopefully do it faster than a 1:45.
[e8bmiuj] (score 2, diepte 4 OP) THIS.

&#x200B;

I find that by just standing at the start line with all the other runners, or people seeing me out training, it forces them to re-think what they think they know about running. So many people are overly concerned about getting the right shoes and gear necessary, then I am out there plodding along barefoot.

&#x200B;

Plus, at the start line, in people's heads they probably dismiss me as being slow because I don't have shoes on, but when you finish 84th out of 1279 people, there must be something I'm doing okay to finish in 1:39.
[e8csmwm] (score 2, diepte 4) Welcome!

While it's flattering that people think we're "a whole other level" just for getting rid of cushioning and support and sometimes eschewing shoes altogether it's quite the opposite. I had terrible form and was constantly injured and barefoot saved me from that.

There's a misconception that goes "you can only run barefoot if you have perfect form." It's the other way around: for us the only way we improved our form was to run barefoot. There's no such thing as perfect form but if you want to really learn how to avoid injury and run with optimal efficiency it's hard to do worse than barefoot training.
[e8b3p5w] (score 2, diepte 0) Congrats! Sounds like a great race. What differences do you find in running races with more runners? Mine have all been about the size of this one or smaller.

I'm hoping to do next year what you did this year (been running in sandals most of this year and now want to try to build up my unshod mileage). Any tips for the transition? Also thanks for the tip on that book, sounds like you've gotten some great results from it! After quite a few years running I still feel very far from even finishing a marathon.
[e8b7r6e] (score 2, diepte 1) Not OP, of course, but for myself a marathon felt impossible *until* I took off my shoes. I didn't so much "build up" my feet to run a full marathon unshod as much as I finally allowed my bare feet to teach me efficient running. Until I did that a 1/2 marathon felt like the absolute furthest I could run.

What I eventually had to do was completely give in to how my sensitive feet were cuing me to move. I've said on here before if you feel like some idiot tenderfoot ouch-ouch-ouching along because you're trying to keep your bare feet from hurting you're doing something right. Running in a way that's easy and gentle on that skin *is* efficient running.
[e8booga] (score 2, diepte 2) Thanks, I appreciate it!
[e8bhl2z] (score 2, diepte 3 OP) Course was done on the main roads, so it was paved, and in quite nice condition.

On rougher roads (or gravel), I have to run slower and my cadence gets a bit higher to compensate the rougher texture (imagine someone taking incredibly small steps traversing over lego pieces), but between the smoothness of the roads, and them being wet from the rain, it was a completely pleasurable experience.
[e8bhyo8] (score 2, diepte 1 OP) I have not gone back to shoes yet, but even my 4mm xero diy sandals almost feel "bulky" at this point. I do have a pair of xero prios that I will use outdoors as the temperatures continue to drop in coming weeks/months here, but I find that there's a world of difference between unshod and sandals, and sandals and the prios.
[e8c780o] (score 2, diepte 0) Good job finishing this race. I also run barefoot, but on a grass surface. Roads in India come with their fair share of loose sharp edged metal aggregate, so I'm sticking to the "ground" for now. But barefoot is so much bliss tho ! Makes the soul killing aspect of going round n round quite bearable, enjoyable too.
[e8ccmkn] (score 2, diepte 0) Wow - strong finish there!
[e8apm1m] (score 1, diepte 0) I'm a bot, *bleep*, *bloop*. Someone has linked to this thread from another place on reddit:

- [/r/running] [Niagara Falls Half Marathon - first barefoot half • r\/BarefootRunning](https://www.reddit.com/r/running/comments/9qpakr/niagara_falls_half_marathon_first_barefoot_half/)

&nbsp;*^(If you follow any of the above links, please respect the rules of reddit and don't vote in the other threads.) ^\([Info](/r/TotesMessenger) ^/ ^[Contact](/message/compose?to=/r/TotesMessenger))*
[e8bre9y] (score 1, diepte 1 OP) Looking in to it, and it seems the elevation readings are weird. The official course website says 78m elevation, but a lot of runners on strava have their elevations showing the same profile and number as mine. Weird.   
In any case, course was pretty flat.
[e8bik2q] (score 1, diepte 2) If you check out this crosspost over at /r/running you can see several people replying with their worldview being challenged. The discussion here is mostly "Hey, great work!" but over there the attitude is very different and even confrontational.
[e8bgsu6] (score 1, diepte 2) I find the same thing with my cadence in huaraches vs unshod. My cadence is a bit slower than yours, though, so I'm in the mid 170s in huaraches and the low 180s unshod. I'm also 6' (1.8M) with a bit longer legs.

I'm sure there are efficiency issues if you're stepping with too high a cadence but I'm willing to bet they're not as big as you'd think. Also, it's a far better error to have too high a cadence than too low. That means you're experiencing even *less* impact and jarring motion than if you were erring on the side of a too-slow cadence. I know from my own experience about 15-10spm slower than what I'm at now means a huge efficiency hit as well as more back and hip problems.

I'm curious, though: let us know how that cadence works out over time! Sounds like you're new to unshod running but already have good speed with your shod experience. I do wonder if your cadence will balance out over the next year or stay high like it is and how that correlates to your unshod times.
[e8bieqz] (score 1, diepte 4) I'd guess your loss of speed is largely due to adjusting. I always use the Fosbury Flop analogy. If you've gotten really good at scissor kicking the high jump and you switch over to the Fosbury Flop you'll likely not be jumping as high as you used to for a while. Then, of course, once you get used to the flop you could be jumping a good foot higher than before.
[e8esym2] (score 1, diepte 2) Damn at a 200+ cadence I would be flying. Are you taking really short choppy strides(my wife called it super Mario feet)? I'm finding myself taking a longer, more typical runner stride lately. I haven't checked cadence in awhile, but pretty sure I'm still under 180bpm.

Edit: checked a metronome, I'm probably right around 180 when I'm doing 6:30min/mi.

Edit2: timed using a metronome for pace, ran 7:15@180bpm
[e8bdopo] (score 1, diepte 0) Could you describe the parcours a bit more? Trails vs. roads,
gravel vs. tarmac, forest vs. fields, that sort of detail. I’m
running in 4 mm Xeros too so I’m rather focused on the ground ;)

> First time doing a race report, hope formatting and content are okay

Your headings and links don’t seem to render properly, no idea
what went wrong there: https://i.imgur.com/QMPSCtN.png – too
much escaping in the template perhaps?
[e8bfa9e] (score 1, diepte 1 OP) >Could you describe the parcours a bit more?

Sorry, what do you mean by parcours?

&#x200B;

Oh man, I'm sad my formatting got buggered up. My photo link is showing as working (unlike in your screenshot) at least, but yes, my headings and table got butchered somehow. Hopefully can do better next time (although no races on my calendar for a while).
[e8bgsmg] (score 1, diepte 2) > Sorry, what do you mean by parcours?

Sorry for the sloppy wording. I mean the route in general:
the surface you were running on, the countryside etc. Never
been to the Niagara falls myself so I can only imagine there’s
a river, some rocks and a steep incline if you follow the river
in upstream direction.
[e8bgy6g] (score 1, diepte 0) So have you tried to run with shoes recently? If so, how did it feel "wrong" compared to barefoot?
[e8bjg29] (score 1, diepte 2) I now find it challenging to run on paved surfaces with my huaraches. I believe it's because there's not enough biofeedback compared to unshod as well as the sandals having a lot more traction than bare feet.

To compensate for this I try to run in my huaraches only on gravel or dirt. The looser, lower-traction surface makes for a lot more comfortable experience than the high-traction pavement. And if I'm in my 6mm Xeros on really rough gravel you definitely get similar biofeedback to unshod. If I want to go run 15+ miles on gravel and not worry about it, though, that's when I put on the 13mm Luna Origens. Like buttah!

=== THREAD 44b49r ===
SUBREDDIT: r/BuyItForLife
DATUM: 2016-02-05  SCORE: 33  REACTIES: 30
TITEL: [Request] Footwear for 60 hour weeks
POST (source_id=post):
I recently got a new job at a factory. I work five 12 hour days and I spend all of it on my feet walking around pushing carts on concrete floors. By the end of the day I can hardly lift my feet. I currently wear either a pair of Salomon trail runners or Merrell chukkas. Any recommendations for shoes or boots more suited to my new job?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[czoxmpr] (score 8, diepte 0) I know a lot of people who spend long hours on their feet in kitchens.  Most, if not all of them that I know wear Danskos (girlfriend wears Pro XP Mules).  They're pretty ugly, but I've been told they're the by far the best for long shifts on your feet, plus they're non-slip.

I know they make [less ugly models](http://www.amazon.com/gp/product/B0035LCEA0?) as well, but I don't know if they have the same support.  Reviews sound promising, though.  Might be worth checking into.
[czow1p6] (score 5, diepte 0) Boots with those big white wedge soles are designed specifically for factory floors. I haven't tried them, just reiterating what I've read. http://www.midwestboots.com/Merchant2/merchant.mvc?Screen=PROD&amp;Product_Code=TH804-4200&amp;gclid=CjwKEAiArdG1BRCLvs_q-IObwxMSJACXbLtzmiwdikAyRj5rcW327ZXd6ZQEdwkU1ZtyIhkMTVNPDBoC_Dvw_wcB
[czoxka5] (score 3, diepte 1 OP) I did not know that. I'll definitely keep that in mind.
[czoxt8p] (score 3, diepte 1) I manage a restaurant with concrete floors and my Danskos have been fantastic, I'm at a year with them and there's only a little wear on the toes and the edge of the sole. I love them, my knees and back never hurt and I'm on my feet 55-65 hours a week, it's not factory work, but they are fantastic for what I need.

Also if you need wide sizes, Zappos does carry them
[czpli9i] (score 3, diepte 1) I have gotten good deals buying Danskos used either on eBay or at my local thrift store.

$20 instead of $100.
[czoxvih] (score 2, diepte 2) Yeah no problem. Do some research on that though as I have only heard it from other Reddit users. Also what is probably really important is how your foot is. You may want to swap out the insole to your "arch type" using SuperFeet or a similar insole.
[czoxnn0] (score 2, diepte 1) **Dansko Men's Walker Oxford,Black,44 EU (10.5-11 M US)** 

||||
--:|:--|:--
Current|$134.95|Amazon (3rd Party New)
High|$134.95|Amazon (3rd Party New)
Low|$129.95|Amazon (3rd Party New)
|Average|$134.95|30 Day

[Price History Chart](http://i.imgur.com/BNm3dP1.png) | [FAQ](http://www.reddit.com/r/PriceZombie/wiki/index)
[czphw6s] (score 2, diepte 2) I have to say that I disagree. Maybe the heritage series doesn't hold up, but the actual workboots do. I frequently wear my [6" Red Wings](http://www.redwingshoes.com/red-wing-shoe/3507-red-wing-shoes/3507-red-wing-mens-6-inch-boot-black) from 530 until I get home, between 430 and 10. That does include travel, side work 3-4 times per week for usually 4 hours, meeting up with friends after work. I've had this pair for 3 years.
[czqkyfh] (score 2, diepte 6) That clears things up. I still disagree with redwing boot being uncomfortable, but to each his/her own.
[czp3jlk] (score 2, diepte 0) If I'm allowed to post a link from another subreddit, this should help:

How to properly choose your shoes:

[http://www.reddit.com/r/LifeProTips/comments/2z5l3j/lpt_servers_chefs_teachers_retail_people_etal_how/](http://www.reddit.com/r/LifeProTips/comments/2z5l3j/lpt_servers_chefs_teachers_retail_people_etal_how/)
[czovubd] (score 1, diepte 0) Pharmacist here. I work 70+ hour weeks regularly. I recently switched from running shoes to walking shoes for additional support, and it makes a huge difference. I've got [these](http://www.amazon.com/New-Balance-MW928V2-Walking-Brown/dp/B00Z7LA17E/ref=sr_1_19?s=apparel&ie=UTF8&qid=1454686337&sr=1-19&nodeID=7141123011&keywords=new+balance+walking+shoes). I definitely recommend getting fitted for shoes (and maybe insoles) at a quality shoe store too. I got mine at a New Balance outlet store. Good luck!
[czqa9zx] (score 1, diepte 3) Do you take care of your boots?
[czqanvi] (score 1, diepte 4) I do leatherwork, so I suppose I know a thing or two about maintaining leather.

I am tough on my boots though.  I work construction, so I get in and out of a lot of trucks and heavy equipment.  Tend to hit my toes on stuff or scrape them against sharpish metal things.  Eventually it wears through.  Also use them when I blacksmith and weld, so they get hot metal dropped on them on occasion.  Doesn't help.
[czqii60] (score 1, diepte 5) Oh. Well that might be why. You probably need other boots that are designed more for construction. I just walk with my shoes and poor ones only last a year or so. Compared to 20+
[czpi014] (score 1, diepte 1) In terms of durability, how do these compare to Wal-Mart Tredsafe's or Dr. Scholls (~$30)?  These shoes last about 4 to 5 months before turning into absolute crap but I'm reluctant to spend anywhere near $100 and meet the same fate.   I work around fryers a lot and of course oil spills come with the territory.
[czq7rpp] (score 1, diepte 2) My girlfriend wears hers 40-50 hours a week in a kitchen environment, usually last 12-18 months.

Not BIFL, sure... but I think BIFL shoes/boots are a silly concept, Goodyear welt or not.
[czpox32] (score 1, diepte 1) Just wanted to add another +1 for Danskos. My wife is a nurse who works 12hr shifts and swears by them.
[czp2tmi] (score 1, diepte 0) http://www.amazon.com/Red-Wing-Heritage-Moc-Boot/dp/B0018DW7QS

Its got a good sole and its appropriate for factory work. Much better than oxfords. 

Edit. I would like to say i know more about quality shoes than most of BIFL. And you could always just ask /r/goodyearwelt.
[czpezk2] (score 1, diepte 1) As much as I love Red Wings, they don't hold up to a 12 hour work day. My feet are always sore and my knees always hurt.
[czpjn0j] (score 1, diepte 3) I guess hold up was the wrong words. My boots are in great shape, I mean they don't provide enough support for 12 hours of work.
[czq877q] (score 1, diepte 3) I work construction, my (USA) Redwings wear out elsewhere before the second resole.  I don't think there's such a thing as BIFL footwear.

I would also not recommend them for someone looking for comfort.  There are some things that are more important than BIFL... one of which is health and well being.  Foot problems are going to cost you more than $100/year on a new pair of Danskos.
[czqfkc1] (score 1, diepte 4) Im only seeing clogs for danskos. Link to work boots?
[czqkqft] (score 1, diepte 5) I think I made it confusing.  I usually wear Redwing steel toes at work.  Not exactly the most comfortable for long periods, tbough.

I don't think Dansko makes work boots, just work shoes (their most popular of which are the clogs).  Most of the chefs and nurses I know swear by them and treat them as consumables.  I have a pair I wear when I don't need steel toes and it's like night and day.  Depending on the type of work OP does, they could be suitable.  Not sure if OP specified any requirements... if he needs steel toes or other boots, they're probably out.  If he just needs something non slip and comfortable, IMO they're worth not being BIFL.
[czp43jx] (score 1, diepte 0) Whatever you get, get more than one pair and rotate. Each pair will last FAR longer than they would if you were wearing them every day. Also, stick some cedar shoe trees in the suckers. 

Rotating also gives your feet a chance to not get injured from the exact same pressures in the exact same spots every day.
[czpgz40] (score 1, diepte 0) Superfeet insoles. I work at a hospital and I'm on my feet all day and my feet feel awesome at the end of the day. I've had one pair for over 10 years and I just put them in my current pair of shoes. I mostly put them in tennis shoes but they make them for all kinds of shoes.
[czqfpsa] (score 1, diepte 0) Whatever you buy, make sure you get a composite toe if you require a steel toed shoe.  The weight makes a huge difference after that 8 hour mark.
[czr5a57] (score 1, diepte 0) Redwings! Best boots for long days on your feet on a harsh floor hands down.
[czq80e3] (score 0, diepte 2) I think BIFL shoes and boots are a silly concept in many cases.  My work boots (Redwing) are Goodyear welted, but the rest of the boot falls apart before the second resole.  I've squeezed another few months out of more expensive boots, but they're not economical.  Then again, work gives me a $170/year budget towards shoes, so that does change how I approach it.

Some things are more important than not spending $100 on shoes every 12-18 months (typical life people I know get out of Danskos).  I would not make cuts to my well being to save some money, personally.  They're the most comfortable shoes (that I know of) for standing on your feet for long periods of time.
[czqkg3j] (score 0, diepte 6) Yeah, 6" steel toes.  They've lasted me anywhere from 3 months to 2 years depending on the brand before something goes that isn't the sole.  My "casual" boots do have several years and a couple of resoles on them already.
[czp36i6] (score -1, diepte 1) I don't know if these are good year welted or anything. Man made sole is promising but i would not buy it if it wasn't stitched on. Wouldn't be BIFL. Also reviews are saying the durability is spotty. And I would not say oxfords are good for factory work.

=== THREAD img3e8 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2020-09-04  SCORE: 20  REACTIES: 30
TITEL: [Request] Insoles for working retail
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g3zgd4s] (score 27, diepte 0) I know you are asking for insoles, but have you considered different shoes? When I worked retail and warehousing (when steel toes were not required) I wore new balance 990. They are very comfortable to walk on all day since they are designed to aid those with trouble from diabetes. They can be pricey, but can be found for \~$100 online often.
[g3zokip] (score 17, diepte 0) Superfeet brand. Hard to say specifically which flavor, as they've got like half a dozen or more varieties. They've got a flowchart to help guide you. I'm partial to the Greens, primarily because they have an extra-wide width line.
[g3znxn0] (score 10, diepte 1) They work at a retail store lol you don’t get medical insurance there
[g3ztyaf] (score 9, diepte 1) I have pretty bad feet problems and have been using ASICS shoes for over 10 years. I also use custom orthotics from the doctor which helps a bunch, but I have a flat foot diagnosis.

But I don't think any shoe is BIFL. The shoes I get retail at $160, but since I just buy the same shoe every time, I just buy them when they are on sale regardless of I need them and can try them for about $80. Couple times I got them for $60.
[g3zl51u] (score 7, diepte 0) Have you considered going to see a podiatrist?  See what your insurance will cover because they'll fit you for custom insoles and depending on your coverage you may not pay too much out of pocket.
[g3zlags] (score 6, diepte 0) Get the ones at the store that say they’re for “hard work”. They’re dense and better for long periods on hard flooring. High quality insoles are way important for working regardless of how good your shoes are IMHO.
[g40240h] (score 4, diepte 2) Ah, USA...
[g3zs1ao] (score 3, diepte 0) I work at a Costco and walk an average of 10 to 15 miles a day. I recommend getting some ultraboost 19 or 20s or some composite toe redback boots if you need the protection. These work great for me with little to no fatigue by the end of my day
[g3zssu9] (score 2, diepte 2) I worked retail and medical insurance was an available option.  Expensive, but available.  They also may have a spouse or parents whose insurance policy they are on or have their own private policy. Who am I to make these assumptions?  I personally have foot problems that require custom insoles, and they are asking about insoles so I shared what I thought was a valid option to consider. Yeesh.
[g4004or] (score 2, diepte 1) The green ones are the most generically foot shaped so they should work for most people. But if you can try standing on the different ones to see what feels good for you would be best.

Also most of the time people need to go up one size than what the box says will fit your shoe size and you can just trim any of the excess off the front. 

The heel cup fits the foot better and most people in my experience say the bigger one feels better on their foot.
[g41t9e9] (score 2, diepte 1) My chiropractor recommends the Superfeet brand.
[g407nsj] (score 2, diepte 0) Jalas insoles have worked really well for me, they are thin but add just a little but of cushioning that makes a big difference when wearing boots with hard rubber and leather soles.

https://www.varusteleka.com/en/product/jalas-fx2-insoles/18326
[g40i3hx] (score 1, diepte 3) I worked as a waiter in college and I got an MRA Heath account that pays for my medical bills.
[g42czzj] (score 1, diepte 2) They are solid shoes! They are one of my favorite long distance running pairs, super comfy. Honestly, the only bad side is the price but they have sales every so often.
[g3zsdxs] (score 1, diepte 0) Aetrex L405 insoles. I really recommend metatarsal support if you have high arches. Yeah it’s weird, a lumpy thing on the insole in the middle, yeah it takes 5 minutes to adjust to, but it feels SO COMFORTABLE, natural, and stable. They’re expensive, but last years. Way better than others I’ve tried, including $500 custom ones.
[g4028d5] (score 1, diepte 0) https://www.hokaoneone.com/mens-road/
Get the right pair of shoes.
[g404hlq] (score 1, diepte 0) When I worked retail as a warehouse receiver I was on my feet eight to nine hours a day on concrete floors. The best thing I found was a pair of [Timberland Pro Titan](https://www.timberland.com/shop/womens-pro-work-boots-shoes/womens-timberland-pro-titan-and-6in-soft-toe-work-boots-55398210) boots and custom insoles. The boots were slip resistant, had great ankle support and the insoles literally saved my feet and back.
[g40blh8] (score 1, diepte 1) I'm definitely going to second the Jalas insoles, I have them in two pairs of boots at the moment. I'm a Park ranger so there's lots of walking and hiking over paved and unpaved trails and roads and a surprising amount of standing around, through it all my insoles have cushioned and protected my feet the whole time.
[g40kgao] (score 1, diepte 2) I've been using the same pair for years now and they are still like new. Probably not as good as new but they work great still.
[g408b1j] (score 1, diepte 0) 1. Get \*good\* shoes instead
2. and compression socks!
[g40jgqx] (score 1, diepte 0) All the nurses I know wear Skechers shoes, preferred type is the “Goga mat” ones as they are the squishiest and cushion your knees from impact.
[g40nle0] (score 1, diepte 0) You're on the right track thinking of getting proper support for your feet.  I suggest doing a search for "Orthotic Store near townwhereyoulive".  They may be able to help you narrow down what you specifically need.  


A bit expensive for houseshoes, but my podiatrist turned me on to [Oofos](https://www.oofos.com/?gclsrc=aw.ds&&gclid=EAIaIQobChMIzcaLnojQ6wIVARtlCh11aQ6TEAAYASAAEgIGWPD_BwE&gclsrc=aw.ds) sandals to wear in the house instead of walking around barefoot.  (I have to baby my toe joints for medical reasons.) "Recovery" shoes are awesome after you've been on your feet for a long day.

One other thing he told me was no matter what shoe/insole combination is right for you (e.g. Brooks Ghost with Cadence insoles for me), you should have two pair and alternate.  It's better for your feet and makes your shoes last longer.

Honestly, if you have foot pain and medical coverage, going to a podiatrist is a very, very good idea.  Your musculoskeletal health is built from the ground up: Foot problems can cause knee, hip and back issues.
[g40yjho] (score 1, diepte 0) Clark's Wallabies got me through retail.

Not bifl (not resole-able), but my knees didn't give a damn about that.

Also you *will* pull your groin if you try to walk on wet concrete.
[g412bzy] (score 1, diepte 0) I worked retail for years and I've always done something on my feet.  NEVER skimp on quality footwear for work.  It's never worth the money you save.  As for what shoe/boot is best?  Dunno - you're gonna have to try many until you find what works best for you.  Then, after you've found the one that works - buy all of them that you can afford.  Manufacturers phase models out, go out of business, start using cheaper materials, etc... and then you can't find them any more.  It's a tough blow financially, but so worth it over the long haul.
[g416fzh] (score 1, diepte 0) Spenco 3/4-Length Orthotic Arch Supports 
They are rigid plastic inserts and will help support flat feet. They’ve made a huge difference for me and I no longer have foot pain.
[g4hurgq] (score 1, diepte 0) Goodfeet. And Vibram soled shoes. paul Green.
[g5k5epr] (score 1, diepte 0) Nurses & Doctors often wear Chacko & Birkenstock shoes. (Not sandals)  Birkenstock makes much more than sandals these days.
--- Ask other medical professionals for their recommendations.
[g43j36w] (score 0, diepte 3) Most retail insurance plans don’t cover stuff like podiatrists or orthotics.
[g414iqq] (score 0, diepte 3) >Ah, USA... ***U-S-A... U-S-A!***

s/ftfy
[g3zw8ry] (score -1, diepte 0) The real buy it for life here is to train your feet. It is normaal to have sore feet after a few hours of standing and walking if not used to it. But you will get used to it. Stretch your arcs, massage them if really sore,  buy zero drop shoes and you should be able to learn to stand more than 12h. 
The other option is to buy fancy insoles, that will lose their softness, meanwhile your feet will lose strength. You will buy new ones, "better" ones that, that have more support and weaken your feet even more and an spiral towards weak feet, knee/hip/back problems might start.

=== THREAD 1k3ei4k ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-04-20  SCORE: 10  REACTIES: 30
TITEL: Best shoes for walking/standing all day?
POST (source_id=post):
Now I'm currently searching for the **best shoes for walking/standing all day** that offer great comfort, support, and durability. I want something with good cushioning, arch support, and breathability to keep my feet comfortable throughout the day.

I've come across several options during my research, but I’d love to hear about your personal experiences and recommendations. Some options I’ve been considering include:

* Hoka One One Bondi 8
* Brooks Ghost 15
* ASICS Gel-Nimbus 25
* New Balance 990v6
* Skechers Arch Fit
* Nike ZoomX Invincible Run 3
* On Cloud 5

If you have any personal favorites or additional insights on these shoes or others that might be better for comfort, arch support, or all-day wear, please share!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mo1l1hu] (score 9, diepte 0) I've had all of those shoes, just not the latest versions, except for the new balance 990 v6. That shoe, as unattractive as it may be to the others(most of them), the 990's are without question the most comfortable shoe I've ever owned. It just does it right and right very very well. Hoka is just foam as the invincibles. The brooks are great but for a short time. Like 6 months and you'll be ready for another pair. I'm gonna be the guy that says ignore every other shoe and get the 990's. They are that good. New balance also has the 1080's that are pretty ridiculous in their own right. If your not used to that much foam the first thing that comes to mind is overkill. But man, I'm 42, I worn lots and lots of shoes, and I never gravitated towards new balance, perhaps because i thought they were old guy shoes, and even if that's true, the old guys knew what they had what they needed and what they got with new balance. Now I'm in a boot and leather shoe stage. Expensive boots with overkill on the leather, solid leather foot bed and insoles, no cushioning, and my feet are stronger than ever before and it makes me appreciate shoes. Though I always prefer my boots. As for the leather shoes, Goral and Crown Northampton hand make shoes that can be rebuilt. Insane craftsmanship, beautiful, and very comfy but totally different than what your after. I really hope you go for the 990's you won't regret it.
[mo1jvo9] (score 6, diepte 0) When I was working as a barista, I would always use ultra boosts and never had a problem. That was a long time ago though so not sure if they’re still as good
[mo1kege] (score 4, diepte 0) Ex runner 27 F. Your best investment is going to be paying $250 - $350 for custom orthotics.
[mo1ptv1] (score 4, diepte 0) If anyone has a sandal or no sock needed version of the answer- I'm interested.
I work outside all day and it's fucking hot. I've been wearing Keen sandals and they're pretty good but would love to try anything if someone has a suggestion!
[mo1ke8r] (score 3, diepte 0) I have a pair of hoka goatspeed 5’s and a pair of on clouds and the hokas are by far the more comfortable shoe, they are also the ugliest shoes I own.
[mo1lwo4] (score 3, diepte 0) Redwing
[mo1lwxt] (score 3, diepte 0) I’ve worn the Brooks and Sketchers arch fit. Brooks wear out fast. I never have a pair last me a year; with the most recent only lasting ~6 months. I’ve always found them comfy until they wear out though.

The arch fit, I wore on a trip to Japan where I averaged 20,000-30,000 steps a day. I caved and bought a pair of Onitsuka Tigers because my feet hurt so bad. The entire soles of my feet felt bruised.
[mo1xj4e] (score 2, diepte 1) They are. Crazy comfy and they now start at $180.
[mo1ldnb] (score 2, diepte 0) Mephisto
[mo331z2] (score 2, diepte 0) Good list. Recently bought Altra Torin 8 and blown away. Natural toe box. Zero drop. So comfy. Held up in India for breathability
[mo3mnvc] (score 2, diepte 1) Came here to say Altra. I’m on my feet all day for 9 hours on concrete, was on a shoe journey for years trying to figure out something that wouldn’t give me some kind of problem. The Escalante 4 is my go-to especially because now it comes in an all black color way so it looks a little more professional. I’ve gotten so many people hooked on that brand.
[mo1kbeh] (score 1, diepte 0) My podiatrist told me to get Hoka Bondi, but the Hoka Clifton is more comfortable for me.
[mo1nhqa] (score 1, diepte 1) Same. I hated the Bondi so I returned and got the Clifton. All the Ons I tried on years ago were too narrow for me. The New Balance FreshFoam 1080s felt good (not what you listed but figured I'd throw it out there.
[mo1r3v9] (score 1, diepte 1) The New Balance 1080 V14s have more stability than the 1080 V13s, which a lot of people like. Version 13s are a little softer, with more cushion, but have a little less lateral stability. Anyway, they are both  a favorite with nurses. I use them for the treadmill and everything else.  The latest model of the New Balance 860s are also a good choice. They are also a favorite with nurses.  As you probably know, nurses work on very hard floors and are on their feet all day.
[mo1ll47] (score 1, diepte 0) Seems to me if you are on your feet all day and at the end of the day they aren’t spent, that is a problem. They should be spent! And your feet are stronger! 

I wear Xero HFS2 and they are wonderful.
[mo1miu4] (score 1, diepte 0) I am a Hoka Bondi 8 person for working at a grocery store. They last about 6 months as my primary work shoe.
[mo1otyt] (score 1, diepte 0) While it differ between people I’ve never had a shoe as comfy as hoka
[mo1uo4u] (score 1, diepte 1) Chacos are the best, most comfortable I’ve ever worn. Was on a trip to NYC and was wearing a pair of Rockports which gave me blisters, so broke down, went to the REI and got a second pair of Chacos. The original version without the toe loop is the one I like best.
[mojget2] (score 1, diepte 2) Thank you for your reply! I will invest in a pair
[mo1q066] (score 1, diepte 0) Also : legitimately putting your feet up above your heart for 10 minutes each night is a huge help. Also people say to buy 2 pairs and switch off everyday so that the shoes have time to "bounce back" - never done this myself but people swear by it
[mo1rimz] (score 1, diepte 0) Consider that it might not be so much about the shoes, as about the insoles.  I get Superfeet merino wool, and love them!  They are not squishy, but they cradle my feet just right.  Eventually the wool will all wear off, and you'll need a new pair.  But they generally last longer than the shoes themselves.  And I easily move them between pairs of shoes.  So I'd say they truly fit the BIFL philosophy.

The wool is warm in winter, and breathable in summer.  Naturally odor-resistant, too.

I would say that the wool ones are more for a flat-soled shoe, but there are other Superfeet models that work well for a running shoe.
[mo1sszh] (score 1, diepte 0) Altras. I don’t think they come with arch support but you can put inserts in them. They’re nice and wide too so your toes can really spread without being cramped.
[mo1tky7] (score 1, diepte 0) Real walkers know new balance 990 is the way
[mo1tp08] (score 1, diepte 0) I had Dansko brand sneakers when I was working in the service industry. They held up well and were very comfy
[mo1vxnb] (score 1, diepte 0) I've tried majority of these shoes. My job requires me to walk around the hospital or stand still in surgery. 
I would stay away from Nike invincible they are comfy but the material doesn't last long. The foam was getting ripped apart from use 
Im wearing Brooks right now and they are okay they get really hot on your feet and not as comfy as the competition. The Asics are very nice on feet specially standing still but the upper material did not last long. I've tried Hoka and they are just okay at the store nothing special. My favorite and will probably get a second pair are the new balance fuel cell. Very lightweight lasted a long time. Or maybe try the 1080s.
[mo1xd3h] (score 1, diepte 0) Dansko clogs. Ask any doctor, teacher or nurse.
[mo38ivk] (score 1, diepte 1) I think a lot of why medical people like dansko is you can wash blood right off them.
[mo2hm9o] (score 1, diepte 0) I used to be all on in Hoka (probably owned 4-5 different pairs) until I tried the Brooks Glycerin Stealth Fit.
[mo2it0c] (score 1, diepte 0) Maybe check out some other nb such as running models (eg 1080) or some of the other 99x range (eg 991v2, 992, 993). Also maybe Nike vomero 5s are the only Nike shoes I personally like. I'm yet to find any asics that I haven't loved too, so most asics models will be nice, if not the most durable
[mp6r2ql] (score 1, diepte 0) Crocs
[mpm74a3] (score 1, diepte 0) Hello /u/HANDUBAM! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mpm74ao] (score 1, diepte 0) Hello /u/HANDUBAM! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mo1ji18] (score 0, diepte 0) Hello /u/HANDUBAM! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mo1ji2g] (score 0, diepte 0) Hello /u/HANDUBAM! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*

