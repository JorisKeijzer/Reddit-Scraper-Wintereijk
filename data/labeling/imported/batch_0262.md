# Label-batch batch_0262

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
Schrijf het resultaat naar `batch_0262.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: u19lwn, 1us7i2t, 1b2mij6).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD u19lwn ===
SUBREDDIT: r/army
DATUM: 2022-04-11  SCORE: 110  REACTIES: 78
TITEL: Coming from the saying "Take care of your feet and they will take care of you", what does that even consist of?
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i4avbzm] (score 189, diepte 0) >Going through a pretty rough infected ingrown toenail, along with 9 other fucked up looking toenails. How does one take care of their feet?  


**Suggestion:** Learn to trim your toenails properly and actually wash your feet, you nasty meatbag.
[i4avp6m] (score 129, diepte 2) Biting your toenails? Ewwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwwwwwwewwwwwwwewwewwwwwwwewwwewwewwewwwwwww
[i4awixl] (score 105, diepte 4) **Commentary:** This unit knows meatbags who bite their fingernails, as a compulsion disorder, but toe nails is something else entirely. If you still were doing it, you might want to consider talking to someone about it, as that isn't really normal.
[i4az9sf] (score 85, diepte 0) Post some pics of your feet and I’ll let you know
[i4avqkz] (score 73, diepte 2) **Query:** You're saying you're biting your toenails?
[i4bkx1a] (score 71, diepte 5) You know it’s bad when HK-47 starts talking like a normal human.
[i4b4b3e] (score 63, diepte 1) Calm down, Quentin.
[i4ayo2g] (score 51, diepte 2) I don't even know how the fuck you can reach your foot to your mouth to bite them off. I also don't know how the fuck you ever thought that was sanitary or normal.

OP I've never seen such flexibility. The command is so impressed that CSM wants you to give him a demonstration in his basement by COB.
[i4b58g5] (score 48, diepte 4) damn… thats nasty as fuck, troop.
[i4aw9cm] (score 46, diepte 0) Ingrown toenails are actually genetic or caused by too tight shoes/boots. A good foot doctor can cut the nail back to the root and use acid to make it so the nail is never ingrown again. Had it done 13 years ago and I’ve not had an ingrown toenail since
[i4bk0by] (score 43, diepte 4) This is just the right amount of Army grade autism to be too funny to not upvote
[i4bfco4] (score 32, diepte 0) 1. Get good socks. wool (Merino is my preferred but wool is the key). Period. Not synthetics, most definitely not cotton. Never cotton. Ever. Wool is anti-microbial and stays warm when wet.   It’s also moisture wicking like a synthetic but your feet won’t smell like a corpse afterwards

2. Buy good boots. Not Nikes. That fit. Get some Super Feet insoles for each pair. 

3. When you have a significant pause (like when you do your chow plan), change your socks to dry ones and powder your feet. 

4. When you get hot spots, put moleskin on them. 

5. In the field, baby-wipe scrub your feet daily, and powder them.

6. Clip your toenails.
[i4b4cy3] (score 26, diepte 4) …..Dude.
[i4bbvlm] (score 20, diepte 1) I mean the doctor can use acid all he wants I don't think it's gonna change your foot...
[i4az7mu] (score 18, diepte 0) Have properly sized boots if you don't already. Also try different boots till you find ones that work well for you. Give them an initial feel in the store, then if it feels good walking around, jumping, running, stepping on sharp corners, etc. try them out. This may take a few tries to get good ones, but it's worth it. Don't just rely on what other people say is good because everyone's foot shape is different. For example the Rocky S2V boots are supposed to be one of the best pairs of boots that everyone loves, but the arch feels really weird for me, so I haven't touched them.

Good socks. I've basically settled on darn tough socks. I've tried going back to some of my old pairs of socks and I hated the old ones enough that I've thrown most of them away now.

After rucking or a day in the field visually and digitally inspect your feet for sores, numbness, hot spots, anything out of the ordinary. You won't always feel something is wrong because parts of your foot can loose feeling.

Always have a dry pair of socks to switch to at least once a day. If it's dry I rotate between two pairs of socks, one on my feet, the other gets washed in water and dried on my ruck immediately after coming off my feet. If it's wet then I might have four or five pairs of socks since it takes longer to get things dry. Sometimes the situation and weather won't really allow you to stay dry though. I've definitely had it happen where all the skin on my feet essentially detaches and my feet are actually slipping around on my own skin. Goodluck, I hope you're not forced into this situation.

Foot powder sprinkled in to keep things dry. Anti-fungal stuff if you have problems or want to try to prevent those problems from coming up.

Extra insoles in your boots if you need them.

Remove corns or excessively thick or irregular calluses from your foot. For example I have one that grows on the ball of one of my feet that becomes painful if it gets too large. I don't recommend how I remove them, but I use a dremel to shave it down about once a year.

As others have said, keep your nails trimmed properly.
[i4bxc2e] (score 16, diepte 4) So, uh, did you suck your own dick?
[i4avwjn] (score 15, diepte 0) Go to a podiatrist and ask them.

I am prone to ingrown toenails. I had a podiatrist take care of them once. Since then I do it myself. It is relatively easy.
[i4b3zwk] (score 14, diepte 3) Certificate of Appreciation should be printed by S-1 and signed by EOD.
[i4bqvmc] (score 14, diepte 2) Areas that starting getting tender and warm from rubbing and pressure. Basically precursors to blisters
[i4c56uz] (score 12, diepte 2) Boy if you were my soldier and I caught you biting your toe nails I would march you straight to behavior health… shits kinda fucked my dude
[i4bsyno] (score 11, diepte 4) `I'm too young to be this broken`
[i4bhy9c] (score 10, diepte 1) I had the same procedure done when I was in elementary school bcuz I had bad ingrown toenails every week. Haven't had an ingrown ever since.
[i4bqhs1] (score 9, diepte 2) No, he's got a point. Send dem feet pics tho
[i4bjqel] (score 8, diepte 3) That’s not super flexible in my opinion. I’m 39 and can touch my foot to my head. If this soldier is still young i bet it isn’t even difficult to do.
[i4bi64y] (score 7, diepte 2) May change how it looks to the doctor though
[i4bco8q] (score 7, diepte 0) I had a civilian hiking experience in sub-alpine terrain that Army foot care helped me get through.   Switching out socks, foot powder, and proper fit of boots.   That helped me get back down the mountain with my feet intact.
[i4d5s3d] (score 7, diepte 1) Also, nothing gay about pedicures.
[i4be0ol] (score 6, diepte 2) Biting your toenails!??! And your feet are fucked up from it? Lmao
[i4c9uvc] (score 6, diepte 4) Charlies all around the army will remember that comment next time you try to call for fire
[i4byk0f] (score 6, diepte 2) It destroys the nail matrix, keeps that part of the toenail from ever growing back.  Basically taking the sides of the toenail and permanently obliterating them, so the toenail doesn't cover quite as much of the toe anymore.
[i4bm32a] (score 6, diepte 0) Don't ruck 50 miles.
[i4c8td7] (score 5, diepte 4) Started as training for the leg-tuck?
[i4bi4nz] (score 5, diepte 3) He should get a CIB for this
[i4c2bmm] (score 5, diepte 4) 99% sure it's sarcasm, but some people you never know. But he means using an acid, not a drug, something with a ph level less than 7 to burn and kill the root of the toenail so it doesn't grow back.
[i4cnuty] (score 5, diepte 1) Nothing a Gerber and mad dog 20/20 can't solve
[i4c8f6c] (score 4, diepte 3) Maybe if you had the ability to man up and eat your toenails, you would have been a Bravo.
[i4b63j8] (score 4, diepte 0) You need at least 1 pedicure dude. If you haven’t been taking care of your feet, you need someone to actually get your nails good at least once, because I’d bet you aren’t trimming them well enough based on your other posts. You don’t just have to trim them, you have to trim them correctly. Go get someone to show you was “right” looks like and copy that from now on.
[i4c8bjv] (score 3, diepte 3) Please keep them far as fuck away from me.
[i4bpf1d] (score 3, diepte 1) It also has to do with improperly trimming your nails. If you trim them too short and with an unnatural shape you’re setting yourself up for a lot of pain. Inadequate foot wear mostly leads to things like hammer toe and fallen arches.
[i4cnocc] (score 3, diepte 2) I get this joke
[i4b8eui] (score 3, diepte 0) Get boots that fit?
[i4bbapy] (score 3, diepte 0) Make sure your boots are the right size and broken in. Make sure there's enough room in the toe box to wiggle your toes and they don't rub against the end of the boot. The rest should be snug enough to march without slipping, especially the heel.

If you can afford it, buy better boots than what you were issued. You can find good, lightweight assault boots for less than $300 bucks and the biggest names give out military discounts. I always liked Beville. I heard Nike's were comfortable but flimsy.
The "cool guys" would by different boots for different occasions and enviroments. I was in garrison, so it didn't really matter. But a good rule of thumb is two pair in case one fails, and to carry them if you ever go to the field for an extended period of time.

 Look into different ways of lacing them. Really makes a big difference. I was a big fan of one set of laces over your foot and another on your calves so you can adjust the tightness independently.

Wear good socks, change them frequently . Especially if they get wet from sweat or water.

ALWAYS KEEP YOUR FEET DRY. If you can rest long enough to take your boots off to air your feet do it. Helps cut down on fungal infections. Especially if you don't have access to hygiene facilities.

Other than that just basic hygeiene and trimming your nails regularly.
[i4dui4c] (score 3, diepte 4) For the love of God, don't soak them in gas to 'toughen them up'
[i4d7lms] (score 3, diepte 2) And absolutely amazing walking on clouds right now.
[i4bghs4] (score 3, diepte 0) Echoing other messages here: change your socks regularly and powder your feet. I would buy two kinds of powder: gold bond foot powder, and also Lotrimin antifungal foot powder. Don't mix the foot powders together, but use the gold bond for a couple days, then for the next couple of days use lotrimin.
[i4bwd53] (score 3, diepte 0) There are two standing orders in their platoon. One, take good care of your feet; the Mekong will eat a grunt's feet right off his legs.

Two, try not to do anything stupid, like gettin' yourself killed.
[i4byx21] (score 2, diepte 3) Huh. I've never heard of taking acid to change someone else's nail bed but if it worked for you then congrats you've discovered voodoo
[i4bk764] (score 2, diepte 1) If you pick your nails you can pick them a bit too short where the nail grows into the skin.  If it isn't bad you can use an exacto knife under the nail to clear out dead skin. It sounds severe but doesn't hurt and works.
[i4buc2t] (score 2, diepte 1) It's called a wedge resection if OP sees this and wants to know what to ask for specifically! OP it's done with a local anesthetic and is a simple procedure. You'll have to not bite your toenails after though.
[i4bdw68] (score 2, diepte 0) learn how to clip your toenails and keep your feet dry, that’s basically it.
[i4cj734] (score 2, diepte 3) This

They feel hot/stinging when you’re walking. If you stop and put moleskin on them, they won’t turn to blisters
[i4e5wo7] (score 2, diepte 2) Those exfoliating mesh cloths they sell at the Asian Supermarket are absolutely magical after the field
[i4bn1me] (score 2, diepte 0) Bro no: not just learn to cut your nails. 

I dealt with an ingrown nail that I had the nail bed burned with acid twice at Campbell. It grew back both times. 

Getting that needle in your toe is the worst shit I’ve ever felt. And I smashed my balls on a metal bar in Iraq that required surgery. 

I spent 15 years cutting it out on my own thinking it helped it. What I didn’t know was that down under the scar tissue was always infected even though I didn’t have pain. 

The BEST advice I can give you is this: go to a civilian podiatrist. Make an appt. and just go. Make sure they accept tri-care. Lol. 

I finally don’t have an ingrown toe nail. The doctor used the wart remover to freeze/numb the skin and then she cut the nail out. She had to take tissue all the way down to the bone and then I was on 2 separate antibiotics for a month. I was lucky I didn’t lose my toe. One time. She cut it out, 30 days later she burned it. I had my follow up appts and I can tell you that I would suggest that lady to anyone since that nail isn’t growing back. 

Go see a professional. It’s your body and don’t let anyone tell you a shortcut around getting it taken care of properly.
[i4bp08c] (score 2, diepte 0) Go to a foot doctor or go get a pedicure. Get your foot fixed up. Then Invest in socks and good boots that work for you. Everyone hates Nikes but They work amazing for me. Look into really good insoles. I recommend footprints, they are a skate board brand insole but they are excellent for your feet.
[i4dxfgb] (score 1, diepte 4) If he was that flexible, cav would’ve 100% taken him.
[i4e8azi] (score 1, diepte 2) Did you grow up from the slums?
[i4c35d6] (score 1, diepte 5) Twas sarcasm
[i4coe8t] (score 1, diepte 2) Owwwwwwww
[i4bggnd] (score 1, diepte 0) Fixing Your Feet by John Vonhoff is a great resource worth considering.
[i4bgs17] (score 1, diepte 0) Get some RSDL on them bad boys
[i4bm61a] (score 1, diepte 0) [I got you fam](https://www.amazon.com/Fixing-Your-Feet-Prevention-Treatment/dp/1643590634/ref=tmm\_pap\_swatch\_0?\_encoding=UTF8&qid=&sr=)
[i4bnkz6] (score 1, diepte 0) Wash your feet, let them dry properly, change your socks, cut your nails properly, maybe use foot powder in your shoes if your feet are prone to sweating. I’m not trying to patronize you, but these are the basics of foot care
[i4boyq8] (score 1, diepte 0) You constantly have to use your feet. If you don’t take care of them (keep them clean, keep your nails trimmed PROPERLY, wear supportive footwear, take care to protect/treat blisters) your feet will be in a lot of pain and you will have difficulty going where you need to go. 

Excessive wear and tear makes simple things like walking difficult. All the ibuprofen and Tylenol will not help you. Clean ‘em and wear properly fitted footwear and you can avoid the worst of this. Also look up how to trim your toenails correctly. Ingrown toenails = big pain
[i4bv7la] (score 1, diepte 0 OP) Go get a pedicure once a month. Serious as fuck, let them Vietnamese girls take care of your feet, they know what they’re doing. Learn from them for when you can’t get to them.
[i4bvy1m] (score 1, diepte 0) When you go ruck marching, bring a few pairs of good socks, make sure the boots you’re using are broken in but not broken. Also, moleskin is your friend, bring those with you in case blisters develop mid-ruck. Clip your gross ass toe nails.

You will be on your feet ALOT on deployment. My longest March in Afghanistan was close to 18 miles. It was not fun, but it would be even less fun if my feet were ate the hell up.
[i4c0uhe] (score 1, diepte 0) your feet are your very own "personnel carriers".  you need your feet for basic transportation.
[i4c1z4c] (score 1, diepte 0) Some of the best things you can do are:

1) When cutting your toenails, get a flat nail clipper and cut them flat, nut curved. This significantly reduced the amount of toenail shenanigans.

2) Buy and use those callous remover stones. Keep your feet's skin nice and hydrated so you don't have cracking and reduce the worst of blisters.

3) Buy some tennis balls and massage your feet by stepping and having them roll under your feet (safely of course. I can't believe I have to say it, but hold on to something steady, and roll one ball under your feet, not both at the same time).

4) spend as much time as you can outside of shoes. The barefoot running trend may have been a fad, but it was based on good science. Walking and spending time on bare feet (or similar, i.e. socks) let's your feet "breath" and recover in a way it can't by being in a show, no matter how comfortable.
[i4c5tzs] (score 1, diepte 0) I had doc remove my toenail that always went ingrown. After that, I didn't have any issues.
[i4cd5i0] (score 1, diepte 0) Also something that I haven't seen been mentioned, Is that if you avidly wear sandals, flip-flops, or slides, they can also cause ingrown toe nails, I take care of my feet the best I can, and I never had ingrown toenails, and then magically I bought a pair of slides and had 3 ingrown in 3 months. So if your wearing open toe shoes after work or whatever stop for a while and see if that helps
[i4cspt7] (score 1, diepte 0) Moleskin for the balls of your feet and the heels before a march, pumice stone to help get rid of excess dead skin cells while showering, getting a pedicure help tremendously and free your tootsies when in your room. If you gotta walk around the barracks, wear socks. Rotate your boots and for the ones you aren’t wearing, unlace them and add baking soda to absorb moisture. They also have these balls that go in your shoes that do the same thing and it’s no mess.
[i4dsorc] (score 1, diepte 0) If you have a desk job and you can get away with it, loosen your boots or even remove them for short periods of time. That is, if your foot stench doesn't get you kicked out of your office. 

As others have said, change socks at least once daily. Get boots with a wide toe box. Make sure it is still wide enough standing and walking.

Clip your toenails straight across, don't round the corners and don't cut too short.

If all else fails, most of us 68W's love getting to do toenail excisions so don't be afraid to get ahead of an ingrown nail and get it done as soon as you feel a hotspot.
[i4echnl] (score 1, diepte 0) invest in high quality boots and socks. if your job does not require a whole lot of labor or training outside, pickup boots with softer soles. they are not cheap, but your feet and knees will thank you. if you can swing it, by 2 pairs and rotate them. high quality wool socks will make even the issue boots more comfortable. again, these are not cheap. however, some of the companies offer lifetime warranties on their products. Darn tough and minus 33 to name some.

4 ish years ago, my wife bought me an electric boot dryer for my birthday. Best. Gift  Ever! these are great at drying out sweat and for having something warm to step into. regardless if its hot or cold out, that is the absolute best feeling ever for your feet.
[i4ew5ce] (score 1, diepte 0) Don't be afraid to invest in quality footwear.  That goes for boots, pt shoes and civilian shoes.  Know when you're pt shoes are worn and replace them.  It's really good yu have more than one pair.  Good socks help. Regular pedicures help tremendously.
[i4ey46u] (score 1, diepte 0) *checks modmail*
 
That's a long ass report... 
  
...  
  
OP, you should go to behavioral health. That ain't right.
[i4et5j2] (score 0, diepte 1) Don’t listen to this guy. Use cotton. Fuck moleskin. It’s hard being hard.
[i4b7mc5] (score -1, diepte 0) How is this even an adult question for office life?
[i4avxnf] (score -59, diepte 3) Used to. But now it's mostly my finger nails. I clip my toenails, well at least try to.
[i4avgic] (score -75, diepte 1) I've been biting my nails for as long as I can remember :( I am getting g better at not doing that though.

=== THREAD 1us7i2t ===
SUBREDDIT: r/FedEx
DATUM: 2026-07-09  SCORE: 0  REACTIES: 75
TITEL: FedEx Delivery Has Become a Joke — Package Dumped 200+ Feet From My Door
POST (source_id=post):
I came home today to find my Chewy package dumped over 200 feet from my front door. Not delivered to the porch. Not placed near the house. Not even remotely close to where it was supposed to go. Just dumped like whoever had the package simply couldn’t be bothered to finish the job.

And this is not the first time. This has happened several times now, so at this point it is not an accident — it is a pattern. FedEx clearly has a serious problem with lazy, careless delivery work and zero accountability.

Customers pay for these products. Chewy pays FedEx to deliver them properly. These are not free items, and “somewhere on the property” is not the same thing as delivery to the doorstep.

If a driver cannot handle the basic responsibility of bringing a box to the actual delivery location, then they are in the wrong job. Period. Nobody is asking for anything complicated here. Pick up the box, bring it to the door, and do the job you are being paid to do.

FedEx Ground should be embarrassed that this is the level of service being provided under their name. This is lazy, unprofessional, and completely unacceptable.

Enough is enough. FedEx needs to stop making customers deal with the results of employees who either do not care or are not being held to any standard.

Has anyone else had FedEx deliveries become this bad?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[owlnc7b] (score 8, diepte 1) I mean, personally, thats a back in, walk out the backdoor and deliver driveway for me.
[owlr1rv] (score 8, diepte 0) Plot twist OP has a sign that's conveniently being covered that states "don't drive truck up driveway, walk package to door" and now op is complaining and saying how much of a joke FedEx is. 

As I said this is a plot twist doesn't mean it's real.
[owmf8k9] (score 6, diepte 0) I'm going to copy and paste my response to another comment, but I decided to paste it to the original post...So this is going to be a little bit of a rant but I need to get it off my chest....

As a contracted driver, in a VERY rural route, I was running 80ish stops during peak, might not sound like a lot to some people, but 80 on my route is a good bit, in and out and over mountains, around lakes, etc. When I say rural, I mean tight mountain roads in WV.

 With that being said, ever since we took on Walmart, Sam's, Wayfair Furniture, and now fuckin Amazon (Why are we delivering their shit? They have delivery drivers!) my work load has doubled/tripled. I'm now running 120+ stops daily, my route doesn't run on Saturday, So I cover another route, but when I come in Monday it's backed up and it's a shit show all week every week. 

 I come in at 7am and don't get back to the terminal until around 8-9pm. I have no life, I don't remember the last time I ate dinner with my girl, or spent much time with my kids in a few months. This shit is burning us out, and draining my happiness. My contractor alone has had 5 people quit over the last 3 weeks due to our volume. They refuse to up our pay, even though we're out longer, and doing double the work. So mentally, I'm so fuckin done with it. I used to love my job, how active I am, how much weight I've lost, I love the people on my route and they love me. This shit is going to burn out contractors and drivers very soon I feel. Just my general opinion. 

Your opinion of lazy drivers is because of my exact situation. From day ONE that I started as a FedEx driver, I've NEVER been able to work at a normal "safe" pace. If I don't run, and jog, I'll be out til fuckin midnight. You people order your shit and feel so entitled, and I get it, there are plenty of lazy drivers who shouldn't be here, but it is what it is. We are fuckin exhausted, overworked, and severely underpaid for the shit we do, the shit we put up with from entitled people bitching and complaining about their damaged boxes when 99.9% of the time, it was damaged before it got loaded on my truck. I can't help that, and I still have to deliver it. It's up to you to check and maybe order a replacement. People don't understand how many hands/machines/belts/trucks/trains/planes their packages go through. But at the end of the day, it's almost always the shippers fault. 

I deliver boxes all day that I can feel zero padding, zero account for negative space, and throw a 100lb product in a cheap ass box, with paper tape and expect it to go across the country just fine. Next time you get a package look at it, think about how much better YOU would package it. It's not always our fault, but WE are the face of it, and your punching bag. So next time just take a step back and put yourselves in our shoes for a minute. Maybe have just a TINY bit of sympathy/empathy for us, and understand we can't control what we can't control. 

In no way am I condoning this drivers placement, or his actions. I'm not condoning, agreeing, or disagreeing with anything. I'm literally just trying to give you a glimpse of some of our sides. I bust my ass every day, I go above and beyond, help elderly people bring their packages in, help elderly people bring groceries in when I see them getting them out of their car. Not all of us are pieces of shit, but because of the Internet everyone thinks that we are. Sorry for the rant, I just wanted to voice some things because people have this weird need to take photos of deliveries and post them to say how much of an asshole someone is. But never thinks about anything or anyone but themselves. Maybe he had an emergency and wanted to get it to your property instead of taking it back, maybe he got hurt and couldn't bring it closer today. This shit of taking pictures to shame delivery drivers is so entitled and out of touch. Maybe.... just maybe.... someone can actually take a step back one time and just appreciate it made it to you, maybe not perfect, but you got it. That's what matters. Hope you have a better day. ✌️
[owlo3qp] (score 5, diepte 2) Facts. Easy as hell
[owlv356] (score 5, diepte 1) Fed ex took his neighbors house. 

It's just a black void now, those bastards
[owm6fiw] (score 5, diepte 1) This
[owmopo3] (score 5, diepte 1) I run a very rural route in the Colorado mountains and I completely agree with you 100%. It's more than doubled since peak and I can't imagine drivers staying when peak comes if something doesn't change. 

60 work weeks in July... I'm so exhausted.
[owlo5ba] (score 4, diepte 1) We can't stand you. JK..lol
[owlos3d] (score 4, diepte 0) Your driveway is 200 ft long? Also, what is being obscured in the photo?
[owlzw1t] (score 4, diepte 2) Package was delivered to your property. End of story.
[owm6bof] (score 4, diepte 4) https://reddit.com/link/owm6bof/video/7rtoo4w46bch1/player

  
I suppose each boss is different is what it comes down to. 🤷‍♂️ still though, you can’t just sit a package out at the very end of the driveway where it’s vulnerable to weather and/or not secure. I mean I’m not saying drivers can’t at all but usually only done under certain circumstances. The house doesn’t appear to be fenced in and it just looks like the package was thrown onto the side of the end of the driveway. I see OP likely has dogs due to the Chewy box, but can only assume that with no fence that there was likely no safety concerns at the time of delivery to the FedEx driver to the point that they had to do this.

I get delivery drivers have time limits and need to be fast and effective, but this just looks a bit lazy and pretty unacceptable. As said before this wasn’t a very secure or weather-protected spot. What if OP was also gone on holiday for a week and it was supposed to rain the next couple days after delivery? I mean that’s something delivery drivers would have to keep in mind. “Oh they might not be home. This package needs to be secure and safe from rain so I’ll put it right here behind this chair on their porch and get to the next delivery.” I completely understand it’s a stressful job and there’s so many deliveries each day and drivers are at it for hours and hours and hours, and have to keep a lot to keep in mind already, and gets mentally challenging, but surely they could have at least put the package in a lot more of a secure spot. I mean just take a good look at the photo OP provided.
[owm58f9] (score 4, diepte 1) I don’t mean this is a shot at you, it’s just the reality of it. They were telling you what you want to hear to get you off the line. Raj, the new big hog, is less concerned with customer service and more concerned with artificially inflating the profit margins by cutting Express drivers, signing as many contracts as he can without considering infrastructure, and dumping the workload on contractors that someone outside of FedEx is responsible for. He wants the stock value to temporarily go up so he can sell off his unsustainable business and run.
[owm81c6] (score 4, diepte 0) 200 feet from the door tells me all I need to know. I’m with the delivery guy, people like you need a box at the end of your driveway.
[owmcoo6] (score 4, diepte 1) So this is going to be a little bit of a rant but I need to get it off my chest....

As a contracted driver, in a VERY rural route, I was running 80ish stops during peak, might not sound like a lot to some people, but 80 on my route is a good bit, in and out and over mountains, around lakes, etc. When I say rural, I mean tight mountain roads in WV.

 With that being said, ever since we took on Walmart, Sam's, Wayfair Furniture, and now fuckin Amazon (Why are we delivering their shit? They have delivery drivers!) my work load has doubled/tripled. I'm now running 120+ stops daily, my route doesn't run on Saturday, So I cover another route, but when I come in Monday it's backed up and it's a shit show all week every week. 

 I come in at 7am and don't get back to the terminal until around 8-9pm. I have no life, I don't remember the last time I ate dinner with my girl, or spent much time with my kids in a few months. This shit is burning us out, and draining my happiness. My contractor alone has had 5 people quit over the last 3 weeks due to our volume. They refuse to up our pay, even though we're out longer, and doing double the work. So mentally, I'm so fuckin done with it. I used to love my job, how active I am, how much weight I've lost, I love the people on my route and they love me. This shit is going to burn out contractors and drivers very soon I feel. Just my general opinion. 

Your opinion of lazy drivers is because of my exact situation. From day ONE that I started as a FedEx driver, I've NEVER been able to work at a normal "safe" pace. If I don't run, and jog, I'll be out til fuckin midnight. You people order your shit and feel so entitled, and I get it, there are plenty of lazy drivers who shouldn't be here, but it is what it is. We are fuckin exhausted, overworked, and severely underpaid for the shit we do, the shit we put up with from entitled people bitching and complaining about their damaged boxes when 99.9% of the time, it was damaged before it got loaded on my truck. I can't help that, and I still have to deliver it. It's up to you to check and maybe order a replacement. People don't understand how many hands/machines/belts/trucks/trains/planes their packages go through. But at the end of the day, it's almost always the shippers fault. 

I deliver boxes all day that I can feel zero padding, zero account for negative space, and throw a 100lb product in a cheap ass box, with paper tape and expect it to go across the country just fine. Next time you get a package look at it, think about how much better YOU would package it. It's not always our fault, but WE are the face of it, and your punching bag. So next time just take a step back and put yourselves in our shoes for a minute. Maybe have just a TINY bit of sympathy/empathy for us, and understand we can't control what we can't control.
[owm9k57] (score 4, diepte 0) Get off your ass and screw Chewy. Guess what: nobody cares.
[owmjwov] (score 4, diepte 0) THEY NEED to unionize. The merging of express n ground pissed off all drivers in my area. I asked as service in 2026 fell off, turns out many drivers quit and are overloaded. Yup sounds bout right UPS union tries to destroy them every chance, fedex makes sure they are "contractors" (who cant work 4 anyone else....??wtf??) So they can fuck em. I feel bad 4 drivers we just want out paid shipping service sadly corporate ruins it FOR EVERYONE
[owmo15u] (score 4, diepte 0) What’s with the big dong on the photo tho
[owlp112] (score 3, diepte 3) Unless that car or whatever is cut off in the picture is a static not moving pile of junk in the way constantly, I don’t see what the issue with this driveway is seriously.
[owlplo5] (score 3, diepte 5) I’m just saying, some of these contractors run through 1000 drivers a year, newer guys might not have the confidence to squeeze past a car, and some dudes get their panties in a twist if it’s constantly just there. I wouldn’t pay it any mind myself, I can just see where someone else would cry about it.
[owlq96m] (score 3, diepte 6) For sure, but in that case walk the thing..So that's just poor training and poor moral compass. I deliver everything. Unless I can't because of signature, or misrouted but if it's on my truck, it's going out. My goal is to come back empty everyday. The laziness because of needing bodies is FedEx's fault, and contractors fault for not paying a good wage. My daily pay breaks down absolutely horrible by the hour because I come in at 7, don't get back til around 8. My route is an hour and a half drive from the terminal. I'm about done because they don't want to compensate us that are there every day busting our ass when our work load has tripled since Walmart, Wayfair Furniture, and Amazon now. I'm doing triple the stops I was. It sucks ass
[owlnp5q] (score 3, diepte 1 OP) 300ft long 30 ft wide, dead end street, no traffic, UPS and Amazon have zero problems
[owlv9o9] (score 3, diepte 2) I'm just amazed it was less than 150 pounds
[owm9i10] (score 3, diepte 2) His greed will be the demise of the co
[owmv7bu] (score 3, diepte 3) Man, i just started 2 weeks ago, a couple of days before the merge. Today i ran a 100+ stop route with 5, 12 pm express time commits, shit was rough, i didn’t end up coming home until 7 pm because of it. i dont condone the leaving packages in driveway unless you have big mean looking dogs surrounding you especially when their owners tell you they won’t hurt you, but if you order a 150 pound chewy box you are kinda asking for it a little bit at the same time. I feel you! This post is exactly my thoughts too. I have bills to pay so I’m stuck here now unfortunately.
[owln35t] (score 2, diepte 0) I can't stand FedEx
[owln3s7] (score 2, diepte 0) Does your driveway have a turnaround large enough for a vehicle thats 8ft wide and 17-20ft long?
[owlr3gg] (score 2, diepte 7) No I agree with you, I’m just saying, people are going to be people, some people are assholes, and I can see the excuses and things his particular drivers gonna whine about.
[owlyahr] (score 2, diepte 4) Depends on the vehical the driver used, and how steep that driveway is hard to tell where the road meets, might get the tail end to bite. Still he/she should know to come in at an angle. Regardless it's one box should have delivered it closer.
[owlzayj] (score 2, diepte 5) Oh definitely, but a lot of dudes do this shit when they have a foot out of the door, or a contractor who’s too understaffed to reprimand them. Gotta love the 2.0 merger.
[owlzqkw] (score 2, diepte 6) Yea that crossed my mind as well, guys tend to give zero effort their last day.
[owm02bt] (score 2, diepte 7) Theres also other factors. OPs post and comments bleed with attitude, if he’s spoken to his drivers at all, they probably fucking hate him. Not saying it’s right, but it’s how people are.
[owm7t5j] (score 2, diepte 2) Amazon drivers sprinter vans, fedex ground drives 700,900,1100 and 1200s. Even the 700 is wider than UPS truck but if your driver has a 900 or large they wont be able to make that turn around.
[owlxt8y] (score 2, diepte 0) That package exchanged multiple locations and travelled miles and miles to your property.  You didn’t have to go to the store to buy whatever is in that box.  Just walk the 200 feet and go get it.
[owm0fpp] (score 2, diepte 3) No, that’s not how it works. My Boss would be pissed if he saw us do this. It’s the front door, or where the customer requests it if it’s a reasonable request, end of story.
[owm20qg] (score 2, diepte 2) I mean, for me, it’s a job, I don’t really give a shit how any other driver does their job. Your opinion of FedEx and your driver/area really doesn’t effect me or my paycheck and if Fedex goes down, I can drive trucks for anyone else.
[owm19xt] (score 2, diepte 1) The problem is the ground guys work for different companies with different standards and ethics. Some of these guys work for contractors who just don’t give a shit, and they think thats how it goes. I personally don’t get why people take the workload out on the customers, but if they have their bosses letting them do this shit and make a paycheck why would they stop?
[owm4vom] (score 2, diepte 0) What's blacked out?
[owm8jmy] (score 2, diepte 0) Maybe if there was a union and a living wage paid to most Ground drivers they would give AF.

Until then, that's the service you're gonna get... And you're still gonna keep ordering chumpo.
[owmevwo] (score 2, diepte 0) Only excuse for this is an aggressive dog. Although it was probably because that box was heavy as fuck as chewy tends to be..I wouldn’t do this but I definitely imagine throttling the customer as I set their 100lb box of dog food or cat shit litter right next to their door. 🙂
[owmp1m5] (score 2, diepte 2) Yeah I'm exhausted as shit. I don't think I'm going to make it another peak. Not at this rate. Especially if they're not wanting to give us a raise, or anything. I'm not going to keep letting this job consume my life when I don't get financially compensated for it. I feel you though brother. I'm exhausted too 🤜🤛
[owmvs74] (score 2, diepte 4) Yeah I'm stuck until I find something else. I can't just quit. I got bills to pay too. I don't know how some people can just up and quit a job. We had two people this week bring back full trucks 🤦
[owllwfy] (score 1, diepte 0) Welcome to the community! Please ensure that you are following the subreddit's posting rules. If you have any questions, feel free to contact the moderators.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FedEx) if you have any questions or concerns.*
[owlp7wp] (score 1, diepte 4) Even if the car is there, looks like plenty of room for me to swing in, drop off, and outtie 5000. This is just pure laziness. I see it here everyday lol
[owlr68m] (score 1, diepte 8) oh absolutely. totally agree
[owlqt2d] (score 1, diepte 7) So you have a shit vehicle with flat tires sitting at the end of your driveway and you’re crying that people don’t want to do their job the hard way for your convenience, like, I’d just carry it up your driveway personally, but this is prime cram your spokes in the tire of your bike and complain you went over the handlebars talk.
[owlxfxl] (score 1, diepte 7) Whoa whoa whoa, no FedEx driver better be using a Dolly for 1 chewy box he'll no
[owm89o6] (score 1, diepte 7) Nope you dont actually that driver to actually walk up that chewy box. If he trips on your property you’re gonna hit with a lawsuit that can ruin your life and it wont even be as much as you think. Had a driver do this with express. Home owners insurance paid him out enough to buy a house but he twisted his ankle.
(28 reacties met lagere score weggelaten)

=== THREAD 1b2mij6 ===
SUBREDDIT: r/flightattendants
DATUM: 2024-02-29  SCORE: 29  REACTIES: 75
TITEL: Why do FAs hate in-cabin wheelchair stowage so much? Am I a monster?
POST (source_id=post):
I understand that flight attendants seem to almost universally REALLY hate it when we ask to use the onboard wheelchair compartment. I've actually started bringing Starbucks gift cards for crew to apologize for using it because it really seems to annoy everyone a LOT.

I know y'all usually keep your own stuff in there if nobody asks for that compartment, but there's SO much pushback and attitude and sensitivity around it that there's no way this is just a reaction to having to move your bag 3 feet over to a bin, is it? Am I creating more of a problem for you than I understand? This isn't a veiled bitch, I honestly want to understand why this is such a hated ask, since I imagine my own plane's crew when I'm flying isn't allowed to be forthcoming about whatever problem I'm causing for them. 

We really do need it, but is there anything I can do to make our need of it less annoying for you?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ksmlmfw] (score 131, diepte 0) We are creatures of habit. The flight attendant in the front typically stores their  bags there. We carry our lives in said bags. They can be very heavy for that reason. We also have a host of bad experiences with having our bags accessed or even taken off the plane when stowed in the overhead bins. That being said, I'm not justifying attitude or pushback. First priority should always be accommodating a wheelchair. It's quite rare that chairs aren't gate checked (very few fit in the bin you are referencing). So I think the pushback you have experienced is part surprise/part annoyance their routine is disrupted. Please don't take it personally. Our work group is tired and arguably underpaid and some are just short on patience and empathy and simply don't handle these situations as well as they should. I'm sorry you have been made to feel like a nuisance. You are doing nothing wrong in expecting the wheelchair stowage be available for your son's wheelchair.
[ksmmrff] (score 57, diepte 0) In my experience, this usually is due to miscommunication between the gate agent and FAs, not because we “hate” pax with wheelchairs needing to be stored onboard. We are told from day one our closet space is forfeit to wheelchair pax. But I’ve had agents say the chair needs to be stowed onboard when it’s actually too big for the particular aircraft’s accommodating closet, and then we end up spending another 20 minutes of boarding on back-and-forth before it’s agreed to be checked. 

Agents and FAs are routinely pitted against one another and I wouldn’t take any of that conflict personally.

The only thing that pisses me off is when we have like five guitars onboard and they all want closet space, which is why I try to avoid Nashville.
[ksmnege] (score 39, diepte 1 OP) Thank you for this response - I really appreciate the insight and understanding. It never occurred to me that someone might bother your stuff. :(
[ksmont7] (score 39, diepte 2) The 3 or 4 times my bag was taken, it was an innocent mistake, and I got it back immediately. That isn't always the case. We have FAA required items to fly as well as personal possessions (wallets, money, ID, etc) and it can really throw a wrench in a work trip if anything that goes missing. On my airlines 737-800, there is no other stowage up front. I know of one FA that had a backpack stolen with his passport. And he was on an international trip. It was a BIG ordeal. But again, it IS called a wheelchair compartment. So please don't ever hesitate to ask to use it!
[ksmpjdk] (score 31, diepte 2) BUY A HARDSIDE CASE IF THAT’S YOUR LIVELIHOOD
[ksmqllb] (score 29, diepte 4) That's a sweet and kind sentiment. But honestly, probably not. My bags have a big tag that says "CREW" on one side and my name on the other. At least 2 of the times my roller disappeared, it was a husband that thought he was grabbing his wife's bag. Airline travel makes some people less observant to silly details like luggage tags! I think the Starbucks gift cards are quite generous and anyone that gives you pushback probably just hasn't had their daily cup.
[ksmnoa8] (score 29, diepte 1) Upvote for BNA guitars 😆
[ksmq8wv] (score 24, diepte 0) You really shouldn’t have to experience this and I’m sorry you have. For the most part I enjoy my crew but there really are some miserable people in this field as there are in others. It’s literally no bother for me to move my bags to first class for a wheelchair, it’s rare that even happens in the first place. Anyone who gives you a hard time about that is incredibly ignorant, selfish, and lazy. Before this job I cared for people with disabilities so maybe that’s where my patience and understanding comes from. But even if I didn’t…it’s just not the end of the world. 


Honestly you’re much nicer than me cause I damn sure wouldn’t be buying gift cards for people who would make me feel bad for carrying on my child’s wheelchair.
[ksmwpta] (score 18, diepte 1 OP) This could be it! It looks way bigger than it folds down to, so maybe they're anticipating a chair that isn't going to fit and a big argument. Today the FA was like "I don't think that's gonna fit..." and I replied "I could fold this thing down to fit in your wallet, hang on." He was so happy when it actually did fit easily, lol.
[ksmwj9w] (score 16, diepte 1) I second all of this, especially that you shouldn’t be getting any pushback. Maybe a micro-expression of minor annoyance followed by an immediate smile and “Of course I’d be happy to stow the wheelchair!” is much more in line with what you should be experiencing. It’s not just company policy, but an actual CFR (code of federal regulations), that requires we stow the wheelchair if it fits in the closet. While the Starbucks cards are appreciated, you absolutely should not have to do that.
[ksmpi68] (score 13, diepte 5 OP) Both things can be true. The airline can tell you to keep your bags there, and the law can be that a wheelchair takes priority over your bag for the closet if a passenger needs it. It's rare enough for someone to ask for it that I don't see those things being a huge conflict. The other alternative is an airline can opt for a seat strapping policy instead, but most have the closet because they'd have to pay for a row of bumps.
[ksmzg8x] (score 13, diepte 0) I usually fly lead and put my bags in the wheelchair compartment. But I’ve never once been annoyed if somebody needs it. That’s what it’s there for. I’m really sorry that you have experienced so much pushback. That’s completely unacceptable.

As someone else said, part of the reason I do keep my bag in the wheelchair compartment is because I have had people Take my bags down saying that they thought it was theirs. One time someone actually did get off the plane with it.

The majority of this time I genuinely do believe it was an honest mistake. But it’s hugely stressful to have to suddenly stop the declining process and Figure out a way to get my bag back.

But that’s on the airline for not providing a secure bin for us.

But that’s really the only thing that I could think of as to why people might be getting anxious about it. But at the end of the day the wheelchair compartment is for wheelchairs. I would never dream ofgetting pissy with someone for using it for its intended purpose.
[ksmijyy] (score 12, diepte 2) Oh okay.   
At my airline we do not have “wheelchair closets” never heard of that before. But there is a closet with an on board wheelchair inside, where we also store our bags and passengers coats. That closet is the designated storage space for FA’s bags & states that on our staffing sheets.
[ksmpqr8] (score 12, diepte 3 OP) Do you think if I brought cute little luggage tags for the crew to keep as a "thanks for moving your bag gift" that would prevent that from happening?
[ksn7w3c] (score 11, diepte 2) I wonder if you could speak with the gate agent and confirm the need to utilize that space, And ask if the gate agent could notify the FAs of this prior to boarding?
[ksns9qs] (score 11, diepte 0) The last two times that I’ve had a passenger ask to stow their wheelchair in the aircraft closet, it didn’t fit, and I proceeded to get yelled at for 10 minutes by the passenger, (“It fit last time!” “If my chair is broken, it’s going to be your fault!”) and then yelled at some more by the gate agents for the subsequent delay. 

I absolutely would never give anyone attitude about stowing their wheelchair onboard, but if we seem a little apprehensive, that could be a reason why. As the “face” of the airline we get yelled at by passengers on the daily, and sometimes it’s hard to not show that on our face. 

All of that to say, there is absolutely no excuse for anyone to be disrespectful to you or your son. I hope you both have a wonderful trip!
[ksmn5lq] (score 10, diepte 1 OP) If you look at that closet, you'll see an accessibility symbol on the front of it. ♿ That closet exists because of a law that requires any carrier in the US with over 100 seats to have a priority space to hold a wheelchair, and priority must be given to a chair over any other items. It's permissible to use the closet for other things if nobody with a wheelchair needs it, but it is very literally and legally the wheelchair stowage compartment. It sounds like airlines need to communicate this more effectively. 

https://www.ecfr.gov/current/title-14/chapter-II/subchapter-D/part-382/subpart-E/section-382.67
[ksmrfmc] (score 10, diepte 5 OP) Ooooof. 🤦‍♀️ I'll stick to the Starbucks, then. Thank you!!
[ksn8yzm] (score 10, diepte 3 OP) I always do that, on top of calling ahead in advance and having them notate it on my account.
[ksp455s] (score 10, diepte 2) We all need a raise. But this IS a people facing, service oriented career. If you don't feel like it's your duty to accommodate people's basic needs without a tip, then maybe it isn't the right career for you.
[ksnaw75] (score 10, diepte 0) That closet should in general also be used to accommodate any oddly sized item.  I personally don’t care if I have to share it and will make it work, but certain planes are very restricted on overhead space, so I’m also using that to try and keep actual bin space available to passengers.  

True story, leaving Las Vegas on a 737 (my least favorite AC) and where the FO actually stows his bag in the forward closet, we almost 20 tweens leaving a freaking hoo-la-hoop competition.  The hoops are delicate and could not be checked.  Only the girls sitting at windows could stow their hoops at their seats against the wall. So I had to shimmy 20+ hoops (several girls had 2 hoops 😑), the FO’s suitcase, my tote, and the #3’s tote in the closet.  It was a mess!  Specifically because it was at the end of boarding due to miscommunication, but we did it.  

What I’m trying to say is it’s often these really important details that get sort of thrown at us mid-boarding to end of boarding, when we cannot really focus on them, space has already become an issue, and we have to somehow accommodate a random (to us) request.  It’s not annoyance at you as a person, but at the situation and lack of a heads up so we can create the space needed for both your things and ours.
[ksmp8lj] (score 9, diepte 2) The Airbuses we fly have 150 seats and there is no closet what-so-ever.
[ksncuj7] (score 9, diepte 4) Oh man. I apologize on their behalf. I agree with above commenter, but also, if I was lead or in front I wouldn’t even budge, and be the one apologizing to you. I don’t understand where kindness is anymore
[ksp9qq7] (score 9, diepte 2) What?! It’s a DOT requirement and if you don’t assist people in wheelchairs and they complain to the DOT, you’ll have to answer to them.

Also, maybe rethink is being an FA is the right job for you.
[ksmrbgz] (score 9, diepte 1 OP) Thank you so much for this really kind outlook about it. I'm always so relieved when the crew is laid back and super nice about it. The first time we agreed to gate check the chair (even though I was super nervous about it), it got completely broken and the airline fought me hard on wanting to pay for it. Now I'm REALLY terrified to agree to it ever again. 😩
[ksmknl8] (score 8, diepte 0) I have never heard of a wheelchair closet. Basically there is just very limited closet  space and there are often many items that need to go in the limited space. personally, I have never had anyone ask me to stow a foldable wheelchair.

Also note, there are FAA requirements as to where we stow our bags. There is also a weight restriction for the closet on the aircraft that I fly.
[ksqfdl8] (score 8, diepte 4) Tell the gate agent when you get to the gate. The gate agent can tell the crew ahead of time and avoid the awkward annoyance you experience. This should all happen before boarding.
[ksmt307] (score 8, diepte 2) You’re very welcome 

And I don’t blame you. Something that valuable should not be checked. Baggage handlers are anything *but* gentle with people’s property. Even I don’t check a bag when I’m traveling personally. You’re taking a huge risk and even if the company reimburse you, I can’t imagine how stressful not having the chair would make the rest of the trip. 

I wish you many more kind flight attendants and safe travels ! :)
[ksmhob1] (score 7, diepte 1 OP) Not the plane's aisle chair, no. I'm talking about storing my son's wheelchair in the wheelchair closet. It's sometimes the same closet though - both fit in there together pretty easily when it's folded up.
[ksp8qrn] (score 7, diepte 2) It’s the same with a lot of those folding strollers; they look deceptively huge when they come onboard, but fold up small enough to fit in an overhead bin.
[ksorryp] (score 7, diepte 3) What’s with this tipping comment over and over? If you are looking for a tip-based job, I suggest NOT being a flight attendant. It’s not that kind of job.
[ksoeru3] (score 7, diepte 2) For putting a wheelchair that’s supposed to go there as part of your job you should be tipped??  Really??  Is that over and above your responsibility??  

I’m genuinely curious about the mindset here.
[ksmscgu] (score 6, diepte 5 OP) They're probably going with the seat strap option then. There has to be a closet OR they have to be willing to sacrifice two seats to strapped chairs if requested.
[ksr354y] (score 6, diepte 3) I wish the airlines would give FAs/crew a locked overhead or closet designated for their bags then. Seems only right.
[ksmtb80] (score 6, diepte 3 OP) Thank you so much!! :) you too!
[ksmnb5k] (score 5, diepte 3 OP) Please see my comment above. That actually IS the wheelchair space - that's the legal intended usage for the space.
[ksrg7sy] (score 5, diepte 5 OP) I always call ahead and also arrive to the gate early to tell the gate agent.
[ksmrsnp] (score 5, diepte 1) I think you and I are soul siblings! I did respite care for special needs children before becoming a flight attendant. Some people we work with just have charmed lives and are easily "inconvenienced."
[ksp2mw4] (score 5, diepte 4) Fully disagree. 

I don’t mind giving them a measly dollar for lifting my bags, something I don’t do for passengers ever. 

Idk what van drivers have to do with this but any discontent about pay should be fully directed to your company, the government, and the RLA. Not passengers or other people who make our job possible just by doing theirs. By blaming pax you are feeding into corporate greed.

I don’t want tips, I want to paid from sign in. 


Also: no one is forcing you to give them a dollar.
[kst9j1k] (score 4, diepte 5) Please shut the fuck up.
[ksms2uo] (score 4, diepte 4) The airbuses on United planes don’t have closets.
[ksnkfll] (score 4, diepte 0) I am so sorry you are getting attitude from FAs about using the DOT designated wheelchair storage for your wheelchair. Personally, I have absolutely no problem with it! You are entitled to that space and in my opinion it’s better to use that compartment than have the wheelchair go underneath and possibly be damaged. And I typically go out of my way to accommodate special assistance pax because flying is stressful and challenging as is.
[ksmhbbu] (score 3, diepte 0) Are you talking about the on board wheelchair in the closet?
[ksr79av] (score 3, diepte 4) They do, but their mostly in the back. If they did it for the front it would be nice.
[ksmu2pj] (score 3, diepte 2) Awww I love that, “soul siblings” :) 

I worked in a psychiatric hospital, mainly on the children’s floor, but we had patients with mental, physical, and cognitive disabilities. And yes this job attracts spoiled adults lol
[ksn0o92] (score 3, diepte 1 OP) Yeah, they should really give you a locker or something! That's so odd.
[ksn85nd] (score 3, diepte 0) I’m sorry that you are getting pushback from those crew.  I think you have identified the reason already by saying the size.  As someone who has spent some time in a wheelchair, I can appreciate your position.  Unfortunately, humans are creatures of habit and it can be upsetting to break that habit to some.
[ksq4ss7] (score 3, diepte 2 OP) My husband actually did snap at the FA yesterday. 😭 It was actually the second time in my entire life I've ever heard him lose his cool. 

He's usually so calm and collected but the conversation had gotten really circular between "you need to have registered this in advance, I need documentation" and me saying "but I did, please check the computer, it's in there, I promise, it's in there" and finally he snapped, "SHE KEEPS TELLING YOU SHE DID, STOP REPEATING THAT AND CHECK!" 

It was not helpful at all and escalated everything because the FA got mad and matched his energy. I apologized profusely and removed my husband from the exchange and we figured it out peacefully pretty quickly when the gate agent pulled my confirmation code and confirmed that it had been registered.
[kspeo7q] (score 3, diepte 0) When I put my bag in the overhead bin, it could be next to a bed-bug luggage from someone coming back from Paris. I don't want my bag near those bags.
[ksx5sor] (score 3, diepte 1 OP) I hear you - but please try to reframe this mentality. The big consequence of a broken wheelchair isn't a DOT complaint. The big consequence of a broken wheelchair is someone who needs it losing their mobility until it's fixed.
[ksrpzxh] (score 2, diepte 6) Huh, this is interesting! I work at a regional, but our airplanes literally don't have a closet designated for DOT wheelchair storage. I'm super curious about the blocking off of passenger seats, so I'm gonna check this out with some of our trainers. When I initially read this, I thought we were discussing the onboard wheelchair too. TIL....🙂 sorry you have so many difficulties. The agent should let you preboard so you have some privacy while the FA's help you get situated!
[ksmof9s] (score 2, diepte 2) That explains it, I fly on a 76 seat aircraft.
[kso4jnf] (score 2, diepte 6) This is interesting. 
Is it only US airlines? 

My airline does not have a closet space to accommodate any type of wheelchair (unless it folds down to carry on baggage size) and we have no policy about strapping it into seats, nor way to do this. — I’m not a US airline tho 🤔
[ksmtstj] (score 2, diepte 5) I'm admittedly not familiar with United's A/C. But legally they still must accommodate a folding chair by strapping it to the seat.
[ksracjy] (score 2, diepte 5) Well that's good at least. I don't want your stuff stolen or have FAs distracted having to keep an eye on their valuables.
(41 reacties met lagere score weggelaten)

