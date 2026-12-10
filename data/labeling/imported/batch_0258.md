# Label-batch batch_0258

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
Schrijf het resultaat naar `batch_0258.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: q23jqo, 1aj5eod, wtxndl, 1lnkr60, 1w1jpwt).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD q23jqo ===
SUBREDDIT: r/Residency
DATUM: 2021-10-05  SCORE: 25  REACTIES: 44
TITEL: Has anyone here tried both All Birds and Adidas Ultraboost shoes? If so, which pair of shoes are more comfortable for wearing at the hospital all day in your opinion?
POST (source_id=post):
I’ve been told by others on this sub that these are basically the most comfortable shoes to wear while at work in a hospital.

I know that the adidas shoes are like twice as expensive as the All Birds, but let’s ignore cost entirely.

I am exclusively interested in comfort. 

Which is these shoes is more comfortable to wear for like 12+ hours? I’m tired of having achy feet when I get home!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hfirnex] (score 26, diepte 0) Ultraboosts hands down. I bought allbirds first and then decided to try the boosts. Huge difference for me atleast—didn’t come home with foot or leg pain!
[hfindns] (score 19, diepte 0) I wear the all bird runners, get a new pair every 6-8 months when the cushions get worn down. Feet never hurt, I round 2-3 hours a day and am usually on feet good amount of day
[hfj6aw7] (score 17, diepte 1) They sell the cushions separately, in case you weren’t aware. Could help you cut down on shoe waste, and also less expensive!
[hfisjf2] (score 10, diepte 0) Crocs
[hfiowww] (score 9, diepte 0) Had both. 

I think both are good shoes and Adidas typically has HCW discounts and sales more than the allbirds btw.

Honestly both are pretty neck and neck in terms of comfort. I think standing wise, ultraboosts seems to be a tad bit better for more "physically" exhausting rotations like surgery rotations or running around (i.e emergencies). Whereas allbirds were more comfortable for sitting down or stationary rotations, since it felt softer and secure on the soles. 

Only negatives are that the allbirds wool runners are hotter and less breathable, so as someone from California these weren't super fun to wear outside the hospital since my feet would get sweaty. However if you're in a cooler climate than wool runners are great. If I had to pick an allbirds shoe it would be the tree runners since I'm in Cali and those ones are more breathable. In the hospital, neither really matter.

Allbirds are also washable but I haven't done the washer test yet so no comment. 

They're both good shoes, would buy both again!

I use ultraboosts for working out, which is a plus. Allbirds wool runners may be too hot to work out in. But boi do those wool runners look good in most outfits haha
[hfj4lve] (score 9, diepte 0) Both those shoes are probably going to leave your feet somewhat sore at the end of the day. I own a pair of ultra boosts which were only made comfortable with the use of an orthotic (I love Powersteps or Superfeet) after the initial sheen of a few weeks wore off. If your arch is pretty neutral maybe some better luck?

New Balance, ASICS, Brooks, Saucony, On Running, and Hoka (my personal favorite) are a few brands which come to mind bc they have different shoes per foot type (high arched, neutral, or pancake).

As a flat footed person, I’ve found comfort in “stability” shoes. IMO Nike’s are garbage with the exception of maybe vapormax or Zoom Pegasus (they have a stability line but it’s shit compared to the other brands). If you’re going to spend UB money, then these are definitely within your price range. Often I recommend my pts to find the shoes that fit them and if they don’t wanna fork over that much, you sometimes can find the same lines at the outlets.

Also compression socks go a long way!

Source: Podiatry resident. I love my NB 860s and ASICS Gel Kayanos for long OR and call days. Waiting on my Hokas to finally arrive.
[hfj3irm] (score 7, diepte 1) Yes! You can engage the back strap for sport mode. You can wipe them with the purple top cancer wipes. They don't smell. You'll join an exclusive club of people who DGAF about other people's opinions.
[hfitv4g] (score 7, diepte 0) Own Allbirds but not Ultraboosts, but I'll put a vote in for On Cloud shoes. Best shoes I've ever owned, and I own a pair of their waterproof shoes for the hospital specifically.
[hfj9wae] (score 6, diepte 2) I was not aware thank you!
[hfj4lyu] (score 5, diepte 1) Agree. Ultra boost far superior.
[hfjcg8v] (score 5, diepte 0) I have all birds, and cannot understand why anyone would ever wear them for prolonged standing or walking. They have no support. Way more for fashion than function IMO. Yet so many people wear them in the hospital and wonder why their feet, legs or back hurt after a long day 

Recommend Hoka’s, Dansko’s, Birkenstock’s
[hfkd1eq] (score 4, diepte 1) I’m someone with very flat feet who uses customer orthotics. I’ve been looking for a pair of new sneakers - do you have any recommendations for brands to check out? Sorry I know this is OT, but I’ve been on the hunt for months, lol.
[hfj45ts] (score 3, diepte 2) I have animal print Crocs and I get compliments daily...

..from other people also wearing Crocs :P
[hfj4vcw] (score 3, diepte 0) I got Hoka shoes and they have like 2 inches of memory foam in them and are great. It’s like walking on a cloud. Clifton 5’s is what I ended up getting
[hfirrli] (score 2, diepte 1) I have the wool runners and have washed them multiple times. Not a doc but a teacher so on my feet for ~8 hours/day still. They wash and air dry just fine!
[hfj40sz] (score 2, diepte 0) Crocs.
[hfje0sq] (score 2, diepte 1) This. Had some that i had bought near end of M4, for intern year. Once I started hitting wards, my feet were destroying me after rounds. Noticed all my friends in anesthesia were getting On Clouds, finally broke down and bought a pair. Best decision I made that entire year.
[hfjkw5w] (score 1, diepte 1) Ultra boosts aren't covered by the 30% discount we get unfortunately. I've tried a few times.
[hfj6agp] (score 1, diepte 1) Same here.
[hfj5bq4] (score 1, diepte 3) That's because we're the coolest people in the hospital and we recognize each other. It takes confidence to rock the crocs!
[hfkvh7r] (score 1, diepte 4) Your username is fucking eggzellent
[hfohuia] (score 1, diepte 1) On-Cloud shoes are comfortable because they are SUPER lightweight; however, I can tell you that they are not comfortable by the end of the day if you’re doing a ton of walking around. 

For being on my feet all day, I prefer shoes with a little more arch support and softer cushion.
[hfohw1t] (score 1, diepte 1) On-Cloud shoes are comfortable because they are SUPER lightweight; however, I can tell you that they are not comfortable by the end of the day if you’re doing a ton of walking around. 

For being on my feet all day, I prefer shoes with a little more arch support and softer cushion.
[hfohx4t] (score 1, diepte 1) On-Cloud shoes are comfortable because they are SUPER lightweight; however, I can tell you that they are not comfortable by the end of the day if you’re doing a ton of walking around. 

For being on my feet all day, I prefer shoes with a little more arch support and softer cushion.
[hfiwczh] (score 1, diepte 0) Best shoes for hospital: Nike React Infinity Run Flyknit. Most comfortable shoe’s I’ve ever worn.
[hfj00qc] (score 1, diepte 1) I was between these and ultra boosts but man the Nike are expensive.
[hfiyham] (score 1, diepte 0) Allbirds. And those are cheaper so I don’t mind them getting dirty.
[hfizuq8] (score 1, diepte 0) Between these exact two and I tried both. Ultra boosts all the way. Got the all birds first with hcw discount.

I’m in anesthesia and do a good amount of standing in cases, wish it was more sitting though.

The padding and cushion in my all birds lasted about two months. There was no bounce after that. Ultra boosts going strong and still super comfortable at 5 months and going strong.

Both were the same price I got a terrible color ultra boosts cause it was cheap and I didn’t care. I would do ultra boosts and never look back.
[hfuzxpn] (score 1, diepte 1) Hoka squad checking in. I got tendonitis at my last job from wearing crappy shoes on hard hospital floors. No issues now that i rock the moon shoes.
[hfjbumv] (score 1, diepte 0) Sign up for an adidas account, youl end up getting a sale email soon. They have them pretty often

And yes ultraboost
[i5or2ws] (score 1, diepte 1) Perhaps they’re getting the dashers as opposed to the runners, which have much more support
[hfjjszv] (score 1, diepte 0) I wear ultra boosts over anything else because I have a chance of finding them in my shoe size. I do well on them for 12 hours
[hfjl2z3] (score 1, diepte 0) i alternate back and forth between brooks and hokas. I have allbirds too but they are nothing comparatively. i think they alternating helps too.
[hfjlfbz] (score 1, diepte 0) I currently wear Mizunos that are decent but I’m eyeing Hokas, they look like they’re made of clouds
[hfk13tq] (score 1, diepte 0) I alternate Boosts and Crocs. Crocs on the days I know I'll be operating. Boosts on non op days
[hfl2ys2] (score 1, diepte 0) Hoka shoes 1000%. 
Had ultra boosts but they wore out after a few months.
[hflkl0k] (score 1, diepte 0) Just a lurker. Ultraboost go on sale at random times on websites like finishline or hibbett. They can go as low as 80-120$.
[hfls4wo] (score 1, diepte 0) I own Allbirds and ultraboost and while they are comfy... Nothing has come close to my Hoka Bondis, the cushioning is unmatched in my opinion. Feels like I'm walking on a cloud.
[hfm2t37] (score 1, diepte 0) Calzuro!
[hfmnojg] (score 1, diepte 0) I tried all birds and liked them. But then I got a pair of Hoka Clifton 7s and I’ll never go back. They’re great for running and hiking and comfort that lasts for 14+ hour shifts.
[hfmoqv3] (score 1, diepte 0) I used to have pain every day till I got Atoms. They're ridiculously comfortable. I haven't tried either of the ones you mentioned, to be fair.
[hfn1kei] (score 1, diepte 0) Nike React Presto series are pricey but some of the most comfortable shoes I’ve worn in my entire life.
[hfno4kg] (score 1, diepte 0) consult podiatry, if anyone has good shoes they do
[hgmdqv3] (score 1, diepte 0) Hoka bondi 7s are more comfortable than allbirds, ultraboosts, and yeezy's in my opinion. I can't go back.

=== THREAD 1aj5eod ===
SUBREDDIT: r/pharmacy
DATUM: 2024-02-05  SCORE: 16  REACTIES: 44
TITEL: Help save my tired feet
POST (source_id=post):
Hi there fellow pharmacists!
My feet are slowly but surely killing me.
I’ve got orthotics, I wear Brooke’s adrenaline shoes and yet I’m still nursing aching feet at the end of my shifts.
I was thinking about giving basketball/court shoes a go due to their increased support.
Thoughts? Recommendations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[koyx50y] (score 29, diepte 0) You got compression socks too? I wear them with Dansko. I also got a cheap foot massage from Amazon to use at night while watching tv.
[koz1ohy] (score 19, diepte 0) Anti-fatigue mats to stand on? Gasp…chairs to sit on?
[koz66ka] (score 15, diepte 0) I’ve tried EVERYTHING. Fittings, inserts, danskos. I’ve been to fleet feet bc I’m a runner and I love brooks glycerins for running, they are just ok for an 8 hour shift. The only thing that has consistently worked for me are crocs. I get the flats to pass dress code, but if I were a man I would just wear the regular crocs. I don’t care if they don’t look professional. My long term health is more important.
[koz3mfd] (score 12, diepte 1 OP) You’d think these would be reasonable things to provide as an employer
[koyxv20] (score 10, diepte 0) Definitely give them a try! And try hokas, dansko, allbirds, oofos, and orthofeet. Build up a good rotation! I’ve been doing this a long time (30 years) and there is no single answer. I don’t wear the same shoes 2 days in a row.
[kozixio] (score 7, diepte 1) I have found that the [cheapo compression socks](https://amzn.to/3w4NMyU) are good but don't last very long. Still cheaper to throw them out after 10 uses than it is to buy the expensive ones that last longer.
[koyzfls] (score 7, diepte 1) I bought hokas and sadly they don't work for me. :(
[koz6ust] (score 7, diepte 1) I recently bought a pair of work crocs but they are digging in to the top of my foot. I’m seriously considering cutting them.
[kp0abi8] (score 6, diepte 1) When I worked at RA as a floaterI brought a stool with me to work
[kozj3gd] (score 6, diepte 0) I want a fucking stool!
[kozczhw] (score 5, diepte 0) I wear calf compression socks from Bomba’s and rotate between Hokas, Altras, and Brooks. Compression socks make a big difference!
[kozkl69] (score 5, diepte 0) I'm pretty overweight for my height, 5' 9. 240lbs. At Walgreens my health took a down turn, i ate fast food during lunch, was inactive at home and my feet took a beating for 5 years. Yeah the 8 hour shifts werent helping but i wasnt doing anything to change my lifestyle.

In my case, i joined a gym to lift weights, and did some cardio with jogging. Over time my feet built up the support for the abuse that we take day to day.

 Sometimes after a long shift and my feet are in pain, i fight through the pain with a slow jog on the treadmill and after a half mile, the pain goes away completely.

Everyone's case is unique and YMMV (I'm with Safeway now if that means anything) but for me, the fact that i no longer build up parmesan cheese grain calusses must mean im doing something right.
[koyzxnd] (score 3, diepte 1 OP) That’s a good point about not wearing my shoes two days in a row and having a rotation! Current pharmacy I work at has concrete floors which makes things worse
[koz5mu7] (score 3, diepte 0) I had plantar fascitis and sciatic nerve over the past 3 years that I couldn't resolve. I got some Birkenstocks and after about a month or two it has gone away. I don't work retail or stand all day anymore, so it may be different otherwise but I am very happy with the pain relief. 

Compression socks are helpful. I also use an electronic foot/calf massager when needed.
[kp0afm3] (score 3, diepte 1) Yes!     I used crocs when I worked the IV room.   It was the best thing by to every happen to my feet.   Better than any pair of shoes I’ve ever used on a hard concrete floor
[kp23erk] (score 3, diepte 1 OP) Lots of votes for crocs!! Do they give you support through the arch? Or because of the cushioning it doesn’t matter so much?
[kozeoe1] (score 3, diepte 0) I rotate between Brooks ghost and adrenaline. The socks helped and stretching pre and post shift helped. Good luck:)
[kozq1vo] (score 3, diepte 0) Every shoe I’ve tried hurts. Plantar fasciitis & wide feet. Nikes are too slim, adidas gave me leg cramps, aching bottom of my feet from flats or vans or converse. HOkAs are 1. Ugly as fuck and 2. Made my feet SMELL. And 3. They’re so expensive for just being… ok. What I do now is wear crocs every other day. And rotate whatever sneakers I have. Right now they’re Stan smiths or something but majority of the days I make sure I’m in crocs.
[kozugi3] (score 2, diepte 1) I think your last statement is the kicker. 

Disclaimer: I’m basing this on an ortho friends opinions as I’m extremely green, and have been in pharma a short while but started in retail/warehouse
[kp8kojd] (score 2, diepte 2) Think your podiatrist can give a letter stating that you need these to prevent workplace injury?
[kpg4w66] (score 2, diepte 2) Hefty_trainer6233 what stool was portable enough to take to a different store every day?
[koz3eck] (score 2, diepte 0) My Nobull shoes have been amazing the past year
[kp3dmhz] (score 2, diepte 2) I don’t think they give you arch support but I think they are just cushy and comfy! Maybe I just have basic feet lol. 

They’re so affordable it doesn’t hurt to try. And if they don’t work they’re great for just going out and slipping on a pair of shoes. And they’re cool now (but they’ve always been cool in my heart lol)
[koz8qum] (score 2, diepte 0) I wear Brooks Ghost, take the insoles out and add Spenco aerobic insoles, compression socks are the best combo for me at 63yo!
[kozsw5t] (score 2, diepte 1) Same, Bombas compression socks save my feet and legs!
[kozfn01] (score 2, diepte 0) I wear cloves sneakers with their ankle socks and compression sleeves for my calves (compression socks don't fit my small feet)
[kp0ahu8] (score 2, diepte 1) Why don’t you bring one to work ?
[kozk6ta] (score 2, diepte 0) Just pop a meloxicam when you get to work , takes a few days but works wonders
[kp231wf] (score 2, diepte 1) Way to go hitting the gym how many hours with Safeway? Just started gym again with ASICS gel kayano 
Working 9.5 hour shifts
[kp47k8t] (score 2, diepte 2 OP) Do you wear the Gel Kayano to work? I have a pair for running that I love
[kp23515] (score 2, diepte 1 OP) Do you find crocs give enough support?
[kozy1qo] (score 2, diepte 0) on cloudnova shoes!
[kozztmc] (score 2, diepte 0) Tech here but I went to a dedicated shoe store and had my feet measured for pressure points etc and they had me try several different shoes with custom insoles and it was a game changer.
[kp0aitc] (score 2, diepte 0) Crocs.   One thousand percent
[kp0bitg] (score 2, diepte 0) Compression athletic socks from Amazon and some Asics or Adidas.
[kp1cvuq] (score 2, diepte 0) Might have to go with wider width, they saved me.
[kp1gqrh] (score 2, diepte 0) New balance fresh foam if want athletic look
Doc martins for semi professional look. They're the only "dress" shoe that is comfortable for standing all day. Good luck out there💊
[kp33yzr] (score 2, diepte 0) Kuru.
[kp45v8x] (score 2, diepte 0 OP) Any one have any thoughts on the ASICS range? I love my Gel Keyanos for running
[kp4o451] (score 1, diepte 2) Rotating does help!
[kpku7z1] (score 1, diepte 3) This 🙌🏻🙌🏻💯💯💯

Even your GP can write a letter for accommodations for your feet.
[kpkua6b] (score 1, diepte 3) Maybe a lil folding one
[koz38zj] (score 1, diepte 0) Believe it or not, Dr Matrens. Rockports are good too. Bought a pair of Oofos, wasted money. They are made to wear without socks. I found some very thin Under Armour ankle socks that sorta worked, but still felt like I was getting a blister. I had some Sketchers that weren’t bad. Rotating shoes does work.
[kozbhj4] (score 1, diepte 0) I used Danskos…had a pair of their clogs and a pair of their lace ups. I changed from one to the other halfway through the shift. Switching shoes seemed to help. Also wore compression socks is.

I also used to do foot soaks in Epsom salts after work and rubbed voltaren onto the bottom of my feet.
[kp7qamd] (score 1, diepte 3) Yeah they are great for standing all day 
Have 2 pairs that I wear with compression socks 
I also use for gym also
[kp4b014] (score 1, diepte 0) I’ve been happy with my ASICS gel nimbus
[kp4j6ie] (score 1, diepte 0) Brooks were one of my worst investments. I got some oncloud cloudrunners about a year ago. I wear them every day with little to no pain.
[kp99jv7] (score 1, diepte 0) I wore the Rockports with the vibram soles.  I went to a shoe repair shop and the guy looked at my shoes and asked me to show him how I stood at work.  He told me that I was crushing my soles and he added a wedge to the outsides of my shoes.  Just a suggestion based on what worked for me.
[kp9me02] (score 1, diepte 0) I have worn new balance 990s for the last 15 years. They're expensive but your feet are worth it. They have great support. I wear vim and vigr support socks to my knees. The compression/elastic lasts forever.
[kpabzmc] (score 1, diepte 0) I rotate New balance fresh foam & on clouds
[kparqx5] (score 1, diepte 0) So, my podiatrist oddly enough used to be a pharmacist at the same hospital I work as a tech at. He recommended I try oncloud surfers, as well as consider physical therapy to treat my chronic foot pain and plantar fasciitis (I also had just recovered from Achilles tendonitis). I had to put them on a credit card, but I got the onclouds and within a week my feet were no longer in constant agony after a shift. After a few sessions of physical therapy, and KT tape between sessions, my feet were feeling the best they had in years. 
I have since worn out that first pair of onclouds, and replaced them, but there's a world of difference in how my feet feel now after a shift vs how they felt 8 months ago. 
Don't just change your shoes. Try the physical therapy, and keep up with the stretches after
[kpoq9gd] (score 1, diepte 0) get a chair ? i bought my own from amazon and brought it to work. What are they going to say?
[kozjlce] (score -2, diepte 1) [These](https://amzn.to/3SsRJop) are obviously a better choice because they are more professional.

=== THREAD wtxndl ===
SUBREDDIT: r/pharmacy
DATUM: 2022-08-21  SCORE: 37  REACTIES: 44
TITEL: What closed back shoe feels closest to a croc?
POST (source_id=post):
Also posted in r/pharmacytechnician! I'm desperate for answers! 

Crocs are the only shoes I wear at work that don't hurt my feet, especially my ingrown toenails. (I've had the surgery. It didn't work.) But now I'm not allowed to wear crocs. I've been browsing dansko clogs, but they're an expensive investment for something that might hurt just as much as sneakers. Any suggestions for comfortable /anti fatigue shoes? I'm so upset by the idea of having to go back to my sneakers that I'm considering trying for a Dr's note as ridiculous as it feels.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[il6qlo0] (score 25, diepte 2) Crocs makes clogs without holes! It's part of their 'professional' line.
[there are others, but this is their basic one](https://www.crocs.com/p/crocs-on-the-clock-work-slip-on/205073.html?cgid=work-shoes&cid=001#start=6)
[il6ntaw] (score 22, diepte 0) Crocs actually make sneakers as well as clogs. Never worn them, but might be worth looking into
[il6u9ly] (score 18, diepte 1 OP) Hi
[il6op1v] (score 11, diepte 1 OP) I wonder if once I got a pair of heeled crocs they'll start bitching because they have holes lol

And thanks for the suggestion
[il6sj9o] (score 10, diepte 3 OP) That looks like the closest I can get to what I'm wearing now, thanks. I'll have to check with my sm about if the entire brand is banned. That would be stupid, but I'm not taking any chances. I already bought a black pair of crocs because our dm said the issue was them being colorful. A week after buying that new pair I was told starting with our uniform change no crocs at all are acceptable. Yay Walgreens.
[il6lxjx] (score 7, diepte 0) Look at Birkenstocks. They make shoes, not just sandals.
[il77xii] (score 6, diepte 2) I wore crocs tennis shoes for 2 years! Was surprised how awesome they were. Got them at an academy and only complaint I'd had was how sweaty my feet got. Just had to put baby powder in socks
[il6qd29] (score 6, diepte 0) I wear Skechers. The go walk ones. They are so much comfier than crocs imo. They also don’t look like trainers so much.
[il6um8x] (score 6, diepte 2) https://www.heydudeshoesusa.com/
[il70qea] (score 5, diepte 0) Sanitas! The original Dansko was run by two brothers who had a falling out. Sanitas as the company founded by one of the brothers. Same quality, lower price.
[il6m0ua] (score 4, diepte 1 OP) Thank you. My other coworker swears by her birkenstocks and is going to have to make a change too. I'll pass your advice on to her
[il6tr85] (score 4, diepte 0) Heydudes
[il7af6w] (score 3, diepte 4) The crocs sneakers have a lot smaller holes, similar to those in regular sneakers. They actually really don’t look like crocs. It’s worth checking those out.
[il7obnp] (score 3, diepte 2) I work at a hospital, get the clogs yo
[il7tti0] (score 3, diepte 3 OP) Croc clogs? Someone else posted a link of a croc pair with no holes and a back. I wonder if they're as roomy as the backless ones. Definitely cheaper than danskos, which is the other way I'm leaning

Edit: oh shit I just googled them. Hell yes thank you both!
[il6rpr3] (score 3, diepte 0) Look at Alegria professional shoe, lighter and more cushion than danskos.
[il6s52d] (score 3, diepte 1 OP) Are they roomy? I like that my crocs basically don't touch my feet
[il7g0at] (score 2, diepte 1) Came here to say this. I only wear Birks. Saved my life
[il91iau] (score 2, diepte 3) Try merino wool socks. My preferred brand is Darn Tough. Should take care of that issue and lifetime guarantee makes it worth the price.
[il6oavq] (score 2, diepte 0) I too have Cinderella feet. Even with the Same model & same size, I can feel a difference. Dont get me started on pants.
[il6pn8p] (score 2, diepte 0) There are some holeless crocs clogs just in case you’re interested
[il6q96q] (score 2, diepte 0) Look at Olukai’s.  They have a very generous toe box and are massively comfortable.
[il77v0q] (score 2, diepte 2) The only problem with that is that you end up with large blisters on the side of your largest toe, that hardens into a callous, and takes years to go away.  Unless you wear a sock (maybe)? Still worth the comfort.

I second Algeria, Dansko, and other supportive clogs.  Try checking the Goodwill near you, and Facebook marketplace. Someone, somewhere, is selling that shoe.
[il72kv6] (score 2, diepte 1) This .Never tried them but my techs wear them and they say it is the best
[il6wmcv] (score 2, diepte 0) Keens are very wide in the toe box. Maybe they would work?
[il70vju] (score 2, diepte 0) Merrell makes a croc like shoe  - would this be enough of a back? These are hands down the most comfortable shoes I own, way better than crocs.   


[https://www.merrell.com/US/en/hydro-moc/36350W.html](https://www.merrell.com/US/en/hydro-moc/36350W.html)
[il75avm] (score 2, diepte 0) You need to do something about the toes, though. it's just going to get worse
[il7w7ph] (score 2, diepte 1 OP) I know. A few years ago they did that thing where they cut the toe open, trim the nail and burn it, but they grew back quickly. Idk if the problem is over wide toenails or excessive cuticle growth.
[il7wdn4] (score 2, diepte 2) Go back they didn't do it well enough
[il91zm6] (score 1, diepte 4) Will do! Thank you
[il6rgvk] (score 1, diepte 0) Allbirds are comfortable
[il7mekv] (score 1, diepte 2) They’re definitely not as roomy as crocs. I like the idea of looking at thrift stores to check them out. A few of the well stocked scrub stores near me have them to try on also. I wear socks with mine (sweaty feet)
[il6w6mj] (score 1, diepte 0) Dawgs feel like crocs without holes. Called the ultra lite tracker.
[il6xsd8] (score 1, diepte 0) One of my coresidents wore Croc ballet flats that were solid and alarmingly cute
[il7320m] (score 1, diepte 0) Oofos. Bottom is foam like crocs all the way through. Top is stretchy material for toe wiggle room.
[il7dng6] (score 1, diepte 0) Allbirds or On Clouds are my go-to’s. Adidas Pureboost are good too.
[il7i21s] (score 1, diepte 0) You could try Altra. Otherwise just get a doctor note.
[il7xbak] (score 1, diepte 0) Since the ingrowns are the culprit, make sure any shoe you choose has a   
wide toe box and are also made in wider sizes.  I'm assuming the issue   
is your 1st toe.  Look into Keens for additional protection.  Their   
regular shoe has additional rubber covering the toes.  Their work shoes   
have the same covering and added protection inside the shoes.  They have  
 carbon-fiber, aluminum, and steel.  Good luck.
[il8vuum] (score 1, diepte 1 OP) Thank you
[il82jj1] (score 1, diepte 0) Adidas ultraboosts are the most comfortable shoe on the planet. I can’t even wear crocs anymore. They are uncomfortable in comparison.
[il8ptcw] (score 1, diepte 0) Dansko Wynn if you are a dude.
[il8sc5g] (score 1, diepte 0) Dansko shoes are comfortable but I would highly recommend trying them on in-store if possible. The reason why I say this is because they tend to be somewhat wide. I can’t wear the typical clogs because my feet slip out. I can and do wear their leather Mary Janes. If you can find a style and size that work for you, there are people selling them for much less on Poshmark and Mercari. Sometimes they are new, often they are used. Either way you save money. However, you need to be sure of what works for you because they are non-returnable unless there is an actual issue with them.

Other shoes brands that might be worth checking out: Birkenstock makes shoes other than sandals (often pricey though), Finn Comfort (often pricey), Mephisto (often pricey), Beautifeel (womens’ shoes only, pricey retail but there are a lot of deals on Poshmark and Mercari). All of these brands are dressier but comfortable and well made. If you have a store that specializes in shoes with orthopedic support, they will carry most of these brands including Dansko.

ETA: may want to consider insoles. Superfeet makes good ones and they are available in sporting goods stores and on Amazon. You would need to wear a larger size show though especially with your issue with ingrown toenails.
[il9l23f] (score 1, diepte 0) Anywear Zone Men’s and Women’s Clog Nurse Shoes, Slip Resistant for Healthcare, Gardening and Food Service https://a.co/31adsGs
[ilbt94e] (score 1, diepte 0) Birkenstock makes the BEND sneaker.  Nice huge toe box in front.

Ditto, Altra running shoes which do look like trainers though but have nice big wide toe-box which they are famous for. .

I would advise against Dansko unless you have really strong ankles.  Plus they are rock hard.  Meaning your feet don't get much flexibiility in them, which many podiatrists will tell you is bad, since muscles can atrophy like that.   Some people love them, I find that making quick turns in them, I almost broke my ankles a few times.

I have never used Crocs because they are overall too wide for me everywhere, and I don't like wide shoes in my heels or arch area.  I only like that feature in the front / forefoot,   The overall wideness does not give me the support i need.  


I also love Merrells, they have very good arch support.

=== THREAD 1lnkr60 ===
SUBREDDIT: r/cna
DATUM: 2025-06-29  SCORE: 25  REACTIES: 44
TITEL: Shoes
POST (source_id=post):
So! I just started working at nursing home and so I bought some shoes from Walmart to just get me by until I get paid. Boyyyyy when I tell you my ankles and knees hurt so bad I might just have to charge a pair on my credit card. What shoes do yall wear?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n0g8wby] (score 30, diepte 0) My usual bit of advice on shoes: DON'T SKIMP ON SHOES!!!!!! 

Cheap or ill-fitting shoes will affect your legs, your knees, your hips, and your back. 

The best thing to do is go try on several different brands and see what fits you and feels good. If you go somewhere like Dick's, tell the salesperson that you're on your feet all day on hard floors and see what they recommend. You need good support and a soft insole. 
Personally, I like Asics and Nike.
[n0gl7w0] (score 12, diepte 0) Hi there!!!
Ok you NEED to invest in great shoes but you do NOT have to pay an arm and a leg for them 

Go to the Sequel by Annex website
Google it

They sell INCREDIBLE athletic shoes that people tried on and didn't like and returned or went for one run or walk in and returned.  I've ordered soooo many pairs and they are seriously BRAND NEW 

I'm a runner and walker and I swear by: 
Brooks Glycerin 
Asics Gel Nimbus 
Asics Novablast

These are usually $150/pair
On the Sequel website I find them for between $50-70 every single time.  You can't be picky about color though

Your feet support your entire body. You MUST have incredible shoes 😀
[n0fyszp] (score 8, diepte 0) hoka bondi 9 + im gonna buy dr scholls insoles 🫡 they cost a pretty penny but i can actually get up and walk by the end of my shift without pulling myself up with an object around me.
[n0g545t] (score 8, diepte 0) Sketchers did me right, but you’ll need to replace them every six months
[n0g6mhv] (score 6, diepte 0) Hoka with compression socks
[n0hhr65] (score 5, diepte 0) My go to are HOKAS Slip Resistant Shoes pricey but worth it
[n0gtghs] (score 4, diepte 0) I recommend going to Big 5 for comfortable shoes. Try them on. Plus better to go after 4p.m.. Most people feet swell in the afternoon.
[n0gz4ph] (score 4, diepte 0) Hoka.
[n0l1puf] (score 3, diepte 1) I am so disappointed in the durability of Sketchers. You're right, they have been great shoes, but they just don't last long enough.
[n0gi5z6] (score 3, diepte 0) Algeria 
There on Amazon
[n0gk3qa] (score 3, diepte 0) i don’t recommend hokas. try onclouds (i like the cloudnova) or try new balances or cloves.
[n0gtytu] (score 3, diepte 1 OP) Today was my day off and my ankles are still sore and swollen 🙃
[n0hbv51] (score 3, diepte 0) Air Max with compression socks.
[n0hlo7e] (score 3, diepte 0) I was a big fan of Crocs, even though the facility wasn't. As there was no outright ban on them, I continued to wear them. Lightweight? YES. Easy to clean in case of a Code Brown? YES. Airy? YES.
[n0ho8tw] (score 3, diepte 0) New Balance was always my go to
[n0hzfl4] (score 3, diepte 0) You're gonna have to shell out for some better shoes. I wear Hoka SR Bondis.
[n0g8qgh] (score 2, diepte 1) Yes hokas and oncloud, plus you can use klarna to break up the payments, expensive but worth it!
[n0sfvfy] (score 2, diepte 1) I swear my Cloves. I had a pair of Hokas and they messed my foot up so bad that I have been in PT for 6 months, if it doesn't improve in a couple months, I will have to have surgery. The podiatrist said he has seen it alot with Hokas
[n0gws3f] (score 2, diepte 0) The last week of CNA training was in a hospital. I was definitely making note of the shoes the CNAs, RNs and MDs were wearing. Most were wear Hokas with OCs (On Cloud) in a close second and sketchers in a distant third. These aren't cheap but definitely worth the price. Do not compromise affordability for comfortability.
[n0h2uur] (score 2, diepte 0) I feel like a freak of nature because I’ve tried most of the recommended brands and still prefer shoes I purchased at Walmart paired with compression socks. 😆    

For the last decade, I’ve been wearing Vivo barefoot shoes when I’m not working, and that may have something to do with it. The super cushy supportive stuff ends up causing problems in my feet, knees and hips.

Whatever you do, you can’t go wrong with compression socks. Just make sure you try shoes on before you buy.
[n0hwbak] (score 2, diepte 0) New balance are pretty comfy to me
[n0i50nc] (score 2, diepte 1) Or the 990x6! Love them
[n0iliv1] (score 2, diepte 0) As someone with hypermobility who recently had a bad bout of tendinitis.. my physical therapist said, "A good insole can make a crappy shoe a decent shoe." So if you have a pair that fits good and that you like, but doesn't give the support you need, get some good insoles. You can't cheap out, though. My insoles run about $55 a pair and they need replaced every 6 months or so.
[n0j8oke] (score 2, diepte 0) Skechers . My feet never hurt.
[n0oj26f] (score 2, diepte 0) def the Hoka Bondi 9!!! so comfy. esp with compression socks
[n0olkyq] (score 2, diepte 1 OP) I got the hoka bondi 8 today. I went to 6 different stores and non of them had the bondi 9 in my size (size 5 in womens) so I'm hoping I will the difference tomorrow.
[n0opxm1] (score 2, diepte 2) omg yay i hope they help! i'd try it with compression socks for the best results. i was using new balances, and when i switched to hoka's, the difference was amazing! they made a huge difference for me
[n0oueyk] (score 2, diepte 3 OP) Yeah im really hoping it makes a big difference in my day. Moving people and transferring people with all my joints hurting is not fun at all and slows me down A LOT!
[n0g2csn] (score 1, diepte 0) I like oncloud if you're willing to shell out more. Not all of their shoes are equally supportive so you should try to buy them in person/try them on if you can. The crummy part is they don't stay comfortable past a few months, however.
[n0leri9] (score 1, diepte 2) Yep, I really like Hoka for durability
[n0sf051] (score 1, diepte 3) I tried Hokas. They messed my foot up so bad, I am in physical Therapy, with the possibility of having surgery in the next couple of months.
[n0sn8d9] (score 1, diepte 4) Wow! That’s awful, I’m currently doing PT for foot neuropathy and it sucks.
[n0sesvo] (score 1, diepte 2) It is recommended you replace your shoes every 6 months anyway. The support starts to break down after that on any brand.
[n0zz3bd] (score 1, diepte 2) i tried my moms hokas on for one day they were horrible. like the shape didn’t fit a human foot, it curved upwards on the sides of the foot and my ankle kept slipping out. my cloves and onclouds hold my foot in place and give me stability
[n0loz5s] (score 1, diepte 1) Brooks shoes are my go-to as well, I like both the Ghost line and the comfort gel walkers. Worth every cent.
[n0lpduu] (score 1, diepte 2) I recommend not only good shoes but good socks. If swollen ankles are an issue, consider compression socks. I also swear by Darn Tough hiking socks - they're expensive but they will last forever if you hang dry (don't put them in the dryer!!). They're even guaranteed by the manufacturer for life, the company will replace them if damaged so well worth the money.
[n0h992c] (score 1, diepte 0) I have a pair of Larnmern or however it's spelled.. They're waterproof and it took a day or two but got broken in well. Every so often my feet hurt after a shift but I'm mostly happy with them! I got them on Amazon
[n0hnvvt] (score 1, diepte 0) Vionics or Ryka
[n0hy6ao] (score 1, diepte 0) Brooks!!
[n0i2a1v] (score 1, diepte 0) New Balance 860s.
[n0ik4ij] (score 1, diepte 0) On cloud and oofos are my go tos. They aren’t cheap but they’re definitely worth it.
[n0j5gw7] (score 1, diepte 0) I’m super flat footed so good shoes hurt my feet and Walmart is best. BUT - Clark’s are amazing, high quality shoes - they’re the only nice brand I buy. They are so amazingly comfortable. Their sizing is weird sometimes but it’s absolutely worth returning and trying again if you need too because they are just: ahhh.

That being said, you should be wearing compression socks everyday to work. That’s the most important thing you can do for your energy and back comfort.
[n0jctex] (score 1, diepte 0) Honestly, flat, wide toed shoes are best. These shoes that got out toes curved up away from the floor are not good for us. It ruins your body, even if they're cushy.
[n0jgfo9] (score 1, diepte 0) My Hokas are just finally going out on me after 2 years of loyal service. Also, please invest in compression socks. They’re a game changer
[n0jvyrl] (score 1, diepte 0) Crocs are where it’s at. I have flat feet and “regular” shoes give me so much pain, I would wear a different pair of shoes each shift and add insoles but in the end only crocs allowed me to feel whole.
[n0jya9b] (score 1, diepte 0) I used to wear Hokas until they started giving me a bunion. Now I only wear shoes with a wide toe box. Currently wearing [Altras](https://www.altrarunning.com/en-us/road/mens-escalante-4/AL0A85NE.html?dwvar_AL0A85NE_color=001)
[n0kdxgr] (score 1, diepte 0) I have Armadilos. NOTE; they are intentionally spelled incorrectly. You cannot get the odd brands, they are not the same. You have to order from the site. I find them ugly and they have minimal color options, but they are the best $75 I’ve ever spent. They’re a good option if you don’t have the couple of hundred for Hokas.
[n0kmnh1] (score 1, diepte 0) When I was on the floor, I loved my Brooks and Asics running shoes
[n0med9a] (score 1, diepte 0) ASICS
[n0pwyxl] (score 1, diepte 0) If your feet are flat as hell, like no arch whatsoever, the Brooks Ghost II with cheap inserts from Walmart is the way to go. Especially if you have big feet.
[n0secjf] (score 1, diepte 0) I love Cloves. They are comfortable for my back (I've had 3 back surgeries). And they are completely waterproof so that my feet don't get wet when giving showers. Bonus points you can clean them with a CAVI wipe after your shift. CON. They are incredibly ugly.
[n1rk583] (score 1, diepte 0) I wear crocs

=== THREAD 1w1jpwt ===
SUBREDDIT: r/Chefit
DATUM: 2026-08-29  SCORE: 22  REACTIES: 44
TITEL: Most comfortable long lasting kitchen shoes with support for long shifts
POST (source_id=post):
Hey guys I’m looking for comfy kitchen shoes that will last! My feet ache at the end of the day of each shift, I’ve tried sneakers and I also tried the crocs bistro. They were comfortable for awhile but my feet still hurt. I’ve seen a lot of people talk about the Birkenstock clogs but they’re super expensive but wanted to see if they were worth it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p6la91w] (score 23, diepte 0) The real pro move is two pairs-  switch halfway through your shift-
[p6ler9i] (score 10, diepte 0) Blundstones Chelsea boots, basically cured my foot pain with good boots and fresh insoles every 4-6 months
[p6l92pq] (score 8, diepte 0) I’ve really been enjoying my broken in birkenstocks. i bought them 8 years ago so before they sold to VC and so i hear that the quality was once better.
[p6mhaug] (score 5, diepte 1) Got this advice from an old timer a few years ago - absolutely a game changer especially if the shoes are different styles (won’t  make much sense to change from one pair of crocs to another)
[p6le2ve] (score 5, diepte 0) This. And add compression socks to your daily routine!!
[p6l8fy5] (score 4, diepte 0) Whatever you’re choosing, Dr. scholls is a good friend
[p6lat40] (score 4, diepte 0) I swear by crocs. The only time my feet hurt is when it’s time for a new pair.
[p6ngn4f] (score 3, diepte 1) Yeah in my experience shoes were either good for your feet or your back, never both. I would switch between clogs for my back and crocs for my feet.
[p6laovy] (score 3, diepte 0) The trick is getting 3-4 pairs of shoes and rotating them daily.  Replace each pair every year or so, or sooner if they wear out.  I usually buy the less expensive shoes for crews that are like regular sneakers and dress shoes.  I have about 6 pair in rotation currently. It definitely helps.
[p6lpyhn] (score 3, diepte 0) Kuru are a new brand specifically for people who stand in place for a long time.  They have a new type of insole that hugs your heel, and OMG they're the most comfortable shoes I've ever bought/wore, including sneakers. 

I have also found a new brand of insoles called stepprs that are very similar to the shoes I was talking about.  They've transformed my old crocs into shoes almost as comfortable as the Kuru shoes, if you don't want to spend $160 for the shoes.

I have plantar fasciitis, and now I can easily get through 10 plus hour shifts.
[p6l8fy4] (score 2, diepte 0) Shoes for kitchen work are the one thing you should not cheap out. I learned that after limping home for months. The clogs hurt my feet at first too but after 2 weeks they molded and now I can do double shifts without thinking about my feet
[p6lbr38] (score 2, diepte 0) I've been using Sievi Auto XL S2 with orthopaedic inlays. Crazy expensive, but my feet thanks me.
[p6li497] (score 2, diepte 0) After going through multiple trainers, crocs etc and always ending up with sore feet I kinda gave up on trying to find the perfect kitchen shoe.

Then I randomly bought some memory foam insoles for some steel toe caps I was wearing for something else and they have been an absolute game changer for me. They were pretty cheap but they have made such a difference. I ended up getting several pairs and put them in all my shoes.

Sounds kinda obvious but I think the insoles are the most important part tbh.

Link to the insoles that I use
(https://ebay.io/m/WFpkMD)
[p6lri99] (score 2, diepte 0) Croc Bistro
[p6ltoa8] (score 2, diepte 0) Merrell has 2 models at different price points. A Crocs style on that can usually be found for 50-60 and a leather slip on that's usually around 120. Both have been great for me, but I prefer the slip on to the open back.

I suggest getting 2 pairs and alternating which ones you wear. If starting from scratch one of the pairs can be a cheap pair from walmart or shoes for crews. Then you buy yourself 1 pair a year and rotate out the older pair. Having 2 pairs will mean you have different hot spots on your feet and they'll never get as bad as they would with the same ones every day. It also lets your soles fully decompress before getting worn again.

You can also do a 3 pair rotation with the oldest pair being kept in your trunk/locker for emergencies.
[p6makb2] (score 2, diepte 1) When you’re on your feet for 12+ hours a day, your shoes shouldn’t last more than a couple of years- they’re going to compress and wear out.
[p6mjya8] (score 2, diepte 0) I rock the redwings with new insoles every few months. Never going back
[p6o306n] (score 2, diepte 0) This was my last year. About 15 years ago I was in a skate shop with my son and saw the insoles that they used for skating and high impact landings. Gel ect.  Out of desperation I bought a pair and chucked them in my tach boots with high ankle draw. I was on cloud 9. NOTHING came close to this combo. I switched to boots ages ago on advice from another mate at work.  Yes its expensive but so is surgery and downtime. The boots where $250 and the insoles where $100. These things made big hours a manageable thing. Everyone I worked with that experienced this drama changed to them out of desperation..
[p6utr8u] (score 2, diepte 0) Don’t skimp on shoes. Dansko, Merrell, Burki are my recommendations and choice depends on your foot and which ones they feel good in.

I can’t wear Burkis, non-clog Dansko is my favorite personally.
[p6lb2ti] (score 1, diepte 0) SAS are great.
[p6lbxiv] (score 1, diepte 0) I’m a Birkenstock guy! But your shoes are just as, if not more, important than knives or tools. Invest wisely. I would also go to a legit shoe store if you have one nearby so they can see your foot shape and recommend a proper shoe fit. I used to wear Dansko’s and they were comfy but completely wrong for my foot and were hurting them long term. Birkenstocks are best for me because I’m flat footed and they help me sit back into my heels more.
[p6lnu1i] (score 1, diepte 1) My feet have been killing me in my Blundstones so I replaced the insoles. When I pulled out the old ones the midsoles fell apart and I realized the outsoles were shot, too (I’ve almost worn holes all the way through them). Good thing I have a backup pair that got reallocated from fancy shoes to work shoes.
[p6w1a3k] (score 1, diepte 1) Yes. Blundstones are the bomb for support. 
I put orthotic insoles in mine and it's amazing.
[p9llqzi] (score 1, diepte 1) Hello, I just wanted to ask if Blundstones Chelsea boots are comfortable to use even when walking for hours? I usually commute and walk back home after standing for hours at work. I'm new in this industry and I'm still searching on what shoes I can purchase. I've been seeing Birks, Crocs etc. but I wanted something that I can use outside work, so I don't have to change shoes, and also good for rain.
[p9lopmr] (score 1, diepte 2) Great for rain and everyday use.  I wear them all the time
[p9m9l6r] (score 1, diepte 3) That's good to hear. Thank you so much!
[p6lntt5] (score 1, diepte 0) All the good brands got bought up by private equity and suck now
[p6lox1w] (score 1, diepte 0) I buy shoes for crews dress shoes. And put realy good insoles in them. The senator. Water proff a bit heavy but been doing it for the last 10 years. Tried a bunch of stuff best combo I have found.
[p6ltn48] (score 1, diepte 0) I've dealt with plantar fasciitis in both feet, spent mountains of money trying shoe after shoe after shoe. I've found for my feet the most supportive, comfortable shoe to work in is the Kuru Kivi 2. They're not cheap, but they are healthy for your feet. As mentioned elsewhere, insoles can make a HUGE difference, but don't get several less expensive insoles for multiple shoes, get one quality pair and use them in all your shoes. Tread Labs make very high quality insoles, you can replace the cushioning part only in them, while the more expensive part, the carbon fiber support base, has a lifetime guarantee. If going the insole route, make sure the shoes you intend to put them in have a removable foot bed that accepts insoles.

The Kuru's have quality insoles included in the price, fwiw. Before settling on Kuru's, I was ordering shoes off ebay trying to save $ until I found what worked for me. You can get really good shoes in great condition by purchasing very lightly worn, sometimes 2 or 3 times, by filtering the search criteria to "pre-owned in excellent condition", and can find basically new for 50- 75% off new price. Kuru's are frequently on ebay.

Spend the extra money, you're feet will feel better and even more importantly good work shoes can help alleviate or prevent lower back pain. I had a boss several years ago that told me never wear a pair of shoes you can't run from the cops in, and all clogs came off my shoe menu then and there. You need ankle support to help evade law enforcement.
[p74cmts] (score 1, diepte 1) I also deal with PF in both feet. I got a pair of sika fusion clogs with custom orthotics made by kintec (a big company here in canada). 

This setup is the only way i get thru my work weeks!!
[p74fumk] (score 1, diepte 2) My podiatrist got me to order kintes's custom orthotics! They're amazing, certainly not cheap, but man do they feel good and work. Worth the price for sure.
[p6maa0j] (score 1, diepte 0) Worx by Red Wing, get an insole that matches your support needs.   
If you have a Red Wing store near you, get your feet scanned for support type. I thought it was a gimmick, but, once I got the insoles for high arches in my shoes, my knees and back have not hurt since.  
Regardless of the shoe you get, don’t be afraid to put $100+USD(or your local currency equivalent) into your shoes. It will save your knees and back.
[p6mh89v] (score 1, diepte 0) Birkie professional clogs. Worn them for years. They are $90 not the cheapest but not that expensive either.
[p6mql3u] (score 1, diepte 0) I use sketchers memory foam trainers . Last pretty well and not expensive . Wear mine everyday , they do wear out eventually obviously . But then £40 a year ain’t bad .
[p6mrm6b] (score 1, diepte 0) I love my Keenes! Also wear compression socks.
[p6n9090] (score 1, diepte 0) Brooks and Hoka both make a kitchen duty shoe. Durable, comfortable, atandard boring black with non skid soles  

Ive got both and switch every day or so. As others have said, it keeps your feet more comfortable
[p6no9a1] (score 1, diepte 0) Keen shoes. But expensive but i only have to buy a pair every 2 years or more.
[p6oweux] (score 1, diepte 0) Got some properly sized work boots from a reputable builder. Size 12/5ee.  
Having a a proper toe box for my gd flipper feet and high arch ore whatever the part back from big toe is gives me all day comfort and stability. But them suckers are heavy. Good news they should last 3-10 years. And can be resoled.
[p6pdswi] (score 1, diepte 0) Birkenstocks. Always birkenstocks
[p6pszgi] (score 1, diepte 0) I loved my bistro literides. Hated birks. 
Been wearing a pair of croc x Hedley & bennet for almost 2 years and they've been great but will go back to literide for next pair
[p6ptnp5] (score 1, diepte 0) Get construction or warehouse shoes
[p6qvpmq] (score 1, diepte 0) Wore Dansko Wynn for years until I found my god tier:

Hoka Bondi wide  
Aetrex In-Style half insole for my short club feet with extreme arch. They carry multiple fits and most shoe sizes. Was lucky to try them on in store and they’re molded to my foot. 

I thought they’d break down after a year considering they are built like tennis shoes but I’m now 2+ years in and they still feel amazing and have barely broken down on the exterior. 

Zero fatigue or pain. I wear them every day. If you have to switch shoes often they probably aren’t that great. I own burks and blunds, both are highly overrated for the kitchen. IMO burks are too low on the back heel area and I can’t move as fast as I want in them. Blunds are too stiff in the upper and the soles have an airy feel (as in I can feel the square chambers under foot) like Dr. M’s that I can’t stand.
[p6t9ag4] (score 1, diepte 0) the ones i currently have are great. they are skechers clogs of some kind. I'm not sure exactly because they are unidentifiable they are so old. I have super glued parts of them together because they are so good I don't wanna risk changing them.
[p6u0xon] (score 1, diepte 0) I have Star wars Crocs with dr schols insoles. He them for two years and still non slip
[p6ulznc] (score 1, diepte 0) I didn't want to buy in to the hype at first, but I got a pair of Snibbs, and they've been a game changer for me. I swap between them and a pair of slip resist Sketchers mid shift, to change pressure points, and I've never felt so good after a 13 hour day.
[p6vdixb] (score 1, diepte 0) Hoka
[p6vvszb] (score 1, diepte 0) Used to have terrible foot ankle and knee pains after long days/weeks. Switched to boots and never looked back. The ankle support is something I never knew I needed! I used to wear blundstones but switched to redbacks recently since blundstones quality has gone to shit.
[p6wjvip] (score 1, diepte 0) for me it was more about proper insoles than it was the shoe itself. i liked sketchers with dr scholls inserts
[p6wxphn] (score 1, diepte 0) Kuru are amazing !! Still need to get more pairs and switch them out
[p72kgkn] (score 1, diepte 0) Birks work great for a lot of people, mine started hurting my feet after 3 years. I’m trying out Snibbs right now, and they def got mixed reviews, but for me they’ve been good. I got the Rovr ones and they feel like a running shoe, plus they’re machine washable. But yeah, dr scholls for whatever extra support you need makes a huge difference. I need extra heel support for my Achilles tendinitis, so as long as I got those, it makes a big difference no matter what shoes I wear. I’ve even worn Docs on the line and love them, but only when it’s cold out. I can’t imagine wearing boots like that when it’s 100°+ out 😅
[p76b2a5] (score 1, diepte 0) I've been buying from SRMax for years.  Lots of styles, they are all slip and oil resistant, and have good arch support.
[p7pud8r] (score 1, diepte 0) I’ve fount non slip boots are my go to, no specific brand but I can tell the difference everytime!
[p6lzl0y] (score 0, diepte 0) Snibbs. Swear by them.
[p6run8i] (score 0, diepte 0) Many runners rotate multiple pairs of shoes, and there's some science to back this up as an injury avoidance strategy. I wear compression socks and use PowerFeet inserts, which probably make a bigger difference than the shoes I put them into. 

I have a chunky pair of Keens that are my favorites (I bring less food home in the treads, too). I have a pair of Skechers that look like Doc Martens that are 1b. 

I have two pairs of Snibs with more of a sneaker profile. I like them, but I wouldn't have paid full price for them; I got them on a black friday BOGO a few years ago. 

I've bought decent non-slips from Kmart and Walmart, but they last as long as you expect based on price.
[p6ly0o9] (score -1, diepte 0) I wouldn't say birkenstocks are more comfortable than average.  And my first pair lasted less than 2 years.

I would get durable shoes then buy insoles that are made for standing on them all day.

