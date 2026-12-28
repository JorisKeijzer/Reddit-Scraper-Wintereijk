# Label-batch batch_0379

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
Schrijf het resultaat naar `batch_0379.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: bfhg2r, 77g3x8, 93fc9u, 1gvbw7q).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD bfhg2r ===
SUBREDDIT: r/Hypermobility
DATUM: 2019-04-20  SCORE: 4  REACTIES: 33
TITEL: Shoe Recommendations?
POST (source_id=post):
My girlfriend has been diagnosed with hypermobility in her feet (and knees) and is having a really tough time finding shoes and boots that will give her the comfort she needs.

She works in a semi retails sort of environment and would prefer some options that are somewhat business oriented / smart looking (without looking like grandma shoes), but is equally interested in sandals, running shoes, and boots.

We've tried all manner of footwear but whatever seems to be most comfortable in store is terrible long term.

Hoping someone can recommend some brands and models we can look at.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eldzrql] (score 6, diepte 0) I was a pub manager for nearly 8 years, and seriously recommend knee high boots with no heel. I found that when my ankles would try to give out, the boots would help stabilise them, and stop them subluxing altogether. I still wear boots all year round now, for the same reason, because I find ankle supports really uncomfortable- they rub the backs of my ankles, and hurt the soles of my feet. For my knees, I wear adjustable knee supports, that have stabilising rods in them, they give more support that pull on ones, and also help keep my kneecaps in place xx
[elfg5lz] (score 3, diepte 1) Also Adidas with their cloudfoam are my blessing.
[eldqscg] (score 2, diepte 1) 3 miles is 4.83 km
[eled5b2] (score 2, diepte 1 OP) Thanks!
[elgnw06] (score 2, diepte 3 OP) Hah! I bet. We're in Canada but I was born in the UK and spent enough time there to miss all your colloquialisms

I totally get buying multiple sets, I did that with my sandals
[elgo1u2] (score 2, diepte 4) We definitely have the best colloquialisms in the world lol 😁 xx
[elel9g4] (score 2, diepte 0) I would recommend talking with a physical therapist about exercises to strengthen the foot. Shoes will only do so much. Is she flat-footed? High arch? What shoes tend to hurt her more than others? 

&#x200B;

Personally, I've found that a good pair of hiking shoes with no arch support works best for me. I have somewhat high arches. I used to be a waitress and everyone I knew wore Danskos, which have insane arch supports. I was coming home in crippling knee pain every day. I do not recommend them, and my chiropractor made me get rid of every bit of arch in all of my shoes. I never went back. I love my Blundstones, as they are sturdy and do not have any arch support but have good rubber soles that absorb impact pretty well. I'm sure you can find some that look more "businessy." I also love my hiking shoes from Salewa, you can find them on [Backcountry.com](https://Backcountry.com). More expensive, but well made and snazzy-looking.
[elgs1p5] (score 2, diepte 2) They break in really well, you just have to wear them a lot.
[ell3e43] (score 2, diepte 0) I love brooks sneakers! They are high end and compliment orthotics. It’s always best to hit up clinics that sell footwear and make orthotics because they can help pick out the most suitable shoe for you. They often have sales that make it affordable. The other thing to keep in mind is to replace footwear that’s heavily used a couple of times a year. It may kill your wallet a bit, but it’s worth being able to walk in the morning! Good luck!
[en4hf7y] (score 2, diepte 1 OP) Great! Yes, I personally have a few pairs of insoles (both custom and off the shelf) that work.. When my gf went to my podiatrist, she learned that she didn't need insoles.. Perhaps we just need to visit a different podiatrist!
[en4n3yw] (score 2, diepte 0) Yes you could try somewhere else! I highly recommend doc martens for support too!
[erxyn7p] (score 2, diepte 0) I’ve found [these](https://www.dsw.com/en/us/product/soul-naturalizer-alexis-loafer/438080)  to be very comfortable and supportive in keeping the bones of my foot stable. However, they don’t cover the ankle so they don’t stabilize that area. I live in a very warm area so boots aren’t an option for most of the year, but as another commenter said they do help stabilize the ankle!
[em95gxn] (score 1, diepte 2) I spent £150 on a pair and they were cracked actoss the entire with of the sole within 6 months and became unbearable. While they lasted they were great
[em9kgyr] (score 1, diepte 3) oh well, i have several pairs and no complaints 🤷 maybe you just had a bad luck...maybe contact adidas to see if they offer something?
[eleyj7o] (score 1, diepte 2) Sorry I can't be more specific with brands, but A- I'm in the UK, so we probably have different brands to you, and they might not be available in the US, and B- I don't tend to get branded stuff as I can't afford it lol. I just shelled out £66 for 2 knee supports from Boots chemist this week, because my old supports are knackered, and the most I've ever spent on a pair of boots is £25, I never check what brand it is, I've just found that as long as there's no heel (think pirate or biker boots type thing) then I could comfortably wear them for even my longest shifts, great ankle support, no foot pain, and sometimes I'd do 3-4 16 hour days on the bounce.

Unfortunately it's just trial and error, what works for one person might be no good for others. I know my cheap boots probably wouldn't work for a lot of people, but a few people I know (including my mum) swear by a shop called Deichmann, who's boots start at about £90. I got a pair, wore them 3 times, and was in agony, feet felt like they were on fire. So really it might mean that you're missus has to try a few different types/brands to find something that works for her. When she does find something though, if you can afford it, get 2 or 3 pairs, so that when each pair wears out, she's got a new pair to wear, because sod's law says that when she finds something that works, they'll stop selling it xx
[emmc2zd] (score 1, diepte 1) I second the knee-high boots. Mine have a small bit of a heel so they’re not comfy for all day but they help immensely with my crazy ankles.
[ele4xuk] (score 1, diepte 0) Dansko shoes, particularly the clogs are just about all I wear.
[eled73h] (score 1, diepte 1 OP) Nice, we haven't tried those yet. She has some Haflinger slippers but I don't think they are the ones with cork
[eleb879] (score 1, diepte 0) I have two pairs of naot shoes and they are some of my most comfortable and supportive—walking, standing or sitting. I have the models kirei and matai.
[elecyt4] (score 1, diepte 1 OP) Hrm, we've tried a few Naot, I think they aren't wide enough for her, the hypermobility tends to force her feet to spill over the edges between the straps on the sandals and the Naot shoes she's tried haven't been great either. I'll point her towards those models!
[elexus3] (score 1, diepte 1 OP) Good stuff. The pedorthists at the clinic we went to gave us some exercises but also recommended Blundstones. I thought my gf had a flat arch, when she tried on the Blundstones she was confused as to why they were recommended, as she said that they weren't comfortable.. Wonder if that's just immediately vs trying for some time.
[elh6vp6] (score 1, diepte 3 OP) They weren't good for me - they gave me my plantar fascitis, and I switched to Finns and Haflingers, but I don't have the same conditions as she does. Good to know they work well for HM
[elfhc1h] (score 1, diepte 0) I don't know where you're based, but here in the UK there is an amazing brand called Hotter Shoes (not sure if they deliver internationally) but I originally got them as nurses I work with loved them, they are great support and now I've added in insoles for my flat feet they are perfect! All my everyday wear is this brand and since I've started using them + the insole my foot pain has gone away. The rest of my pain is still there but I no longer worry about my feet.
[elgnt5q] (score 1, diepte 1 OP) Great, we added them to the list. Cheers!
[elfshcq] (score 1, diepte 0) I recommend a brand called Piedro boots - they're available free on the NHS through orthotics dept, if you're in the UK (have to jump through a few hoops though) or you can buy them privately as well... looking at £150-200 for boots + insoles privately. 

I have joint hypermobility and they stop my ankles from rolling and greatly reduce leg pain. They are proper stiffened orthopaedic boots, but don't look bad at all - my pair are a nice purple colour, even! People compliment them often and I no longer feel self conscious of my feet/legs.
[elgns8h] (score 1, diepte 1 OP) Thanks, we're in Canada, but they do have international availability! We'll take a look thanks for taking the time
[elfsmdn] (score 1, diepte 0) For me personally dc high top trainers are the most comfortable (I used to have a club foot and I have hyper mobility and fibro) the high tops provide that extra comfort and support for my weak ankles and because they are skate shoes they are light. Which is important when you're struggling to pull yourself along :)
[elgnwuu] (score 1, diepte 1 OP) Maybe she can take up skateboarding too!
[ell5cc5] (score 1, diepte 1 OP) Great! Thanks!
[elupzhg] (score 1, diepte 0) Doc martens and kickers are the best for me
[en48kpj] (score 1, diepte 0) I get a lot of pain in my feet as well and I have recently just been referred to a podiatrist who looked at how I walked and had created some suitable insoles for me in order to reduce the pain. They are super cushioned and I’ve been wearing a couple of days and they are taking some pressure off my feet already. I currently have them inside soft leather doc marten boots too which are real comfortable, hope this helps :)
[en4ur4d] (score 1, diepte 1 OP) Cool! I'll put my two cents in and suggest Finn Comforts.
[ep36ecs] (score 1, diepte 0) My wife was recommended Hoka running shoes by her Hypermobility specialist. They have very little flexibility in the sole, which helps to support the foot, but they are still lightweight. They also have a wide base, which helps stabilize the ankle. 

As for style, you may have to get used to them, but they are apparently somewhat "in" right now. My wife had tried so many shoes with no success. Her feet were hurting so badly. These shoes have made such a huge difference that style has taken a back seat.

Everyone's feet are different, but these are the first shoes that gave her any relief.

Best of luck.
[ep5367h] (score 1, diepte 1 OP) Thanks for the recommendation!
[ery15et] (score 1, diepte 1 OP) Thanks for your suggestions!

=== THREAD 77g3x8 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2017-10-19  SCORE: 5  REACTIES: 32
TITEL: I think my sweaty feet are prematurely ruining the footbeds of my boots. Please advise
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dolj8xc] (score 21, diepte 0) Don’t wear the same boots every day. Alternate days so that the boots can air out. Should solve your problem.
[dolm6ww] (score 14, diepte 0) As mentioned, wool socks such as Smartwool or Darn tough should help. They are anti microbial, which I believe the issue with this usually stems from the bacteria not necessarily the sweat itself.

Check 6pm for good deals on smart wool, or if you have an REI close by the usually have some on clearance. DT as well.

Rotate wears and use shoe trees. For good shoes / boots, at least get the hook or knob trees that have a wider heel. Stay away from the ones that are skinny with a little loop at the top (the cheapest ones that wood lore sells for reference), as they can mess up the shape. I use normal shoe trees. They do make boot versions as well. Idk if it really makes a difference?

Don't store in a shoe box/ container. Same thing as above, can keep moisture.

Talk to them/ massage them. Your boots have feelings too, sometimes they need to know you care.
[dolk1kp] (score 9, diepte 1) Use shoe trees, they’ll help with airing out the boots.
[dolktnu] (score 7, diepte 0) -Wool socks  
-Don't wear your shoes every day  
-Let them dry when you're not wearing them buy using shoe trees and keeping them somewhere that gets adequate ventilation.
[dolnvr0] (score 6, diepte 1) Last piece of advice lmao!!
[dolp22z] (score 3, diepte 0) Can you give us details on what your boot use and care regimen is?

How often do you wear them?  Do you use shoe trees?  What do you condition them with and how often?
[doljv4s] (score 2, diepte 0) In addition to rotating: cedar shoe trees while resting, wear merino wool socks (thin liners to thicker hikers, depending on the weather). If your feet are visibly sweaty, some powder might not be a bad idea.
[dolnuij] (score 2, diepte 1) Did not know merino made thin stuff. Gonna switch over. Feet don’t sweat a shit ton but anything will help. Rotation is key for all footwear to allow them to dry.
[dolvc3a] (score 2, diepte 2) DT and smart wool both make ultra light and light IIRC
[dom3tqb] (score 2, diepte 2) I use [these](https://www.rei.com/product/856655/rei-co-op-merino-wool-liner-socks) in warmer weather. It's not their intended purpose, but they wick better than cotton (I can't wear synthetics due to the fact that they make my feet sweat/stink...more).
[dom3vw6] (score 2, diepte 3) Awesome thanks for the link.
[domas70] (score 2, diepte 2) Sorry if I'm reading this wrong, but merino is a type of wool, not a manufacturer. Just like you can get regular wool socks in different thicknesses, so you can with merino wool.
[dolr1yu] (score 2, diepte 1 OP) Thanks!
[dom6oj1] (score 2, diepte 1) These are as nice as Smartwool and much cheaper:
https://www.amazon.com/People-Socks-Unisex-Merino-Antimicrobial/dp/B009CCRK8C?th=1&psc=1
[dolpad7] (score 2, diepte 0) I have similar issues and do all the things recommend in this thread.  I use thick wool socks, I use shoe trees and I always alternate between several pairs of boots.  Yet I've managed to destroy the insole of my second oldest pair of boots and a couple more are showing concerning wear...that said all of these pairs are at least 3 years old, the destroyed pair is maybe 5-6 years old.

Care measures seem to help, but I too wonder it there is something more I can do.
[dolyjuo] (score 2, diepte 0) Everyone else covered the key points, but just wanted emphasis this is ***exactly*** why you should rotate and use shoe trees.  

Anything that compromises the gemming/innersole messes with mess with the structural integrity. Will be extremely difficult to repair.   Been seeing quite a few of posts spreading misinformation and usually they're are thinking rotating and shoe trees only help the uppers.
[dom4vvg] (score 2, diepte 1 OP) Awesome! What’s it called?
[doma1co] (score 2, diepte 0) man, fuck wool socks. a podiatrist once told me i have he sweatiest feet he’d ever seen and told me to get the cheapest antiperspirant i could and put it on my soles. sounds crazy, works wonders, and my shoes smelled like old spice (which is a mixed bag to be sure)

lots of good advice in here about rotating shoes, but seriously. foot antiperspirant. just try it. 

oh and send your boots in for reconditioning, they’ll fix the footbed
[dolr27k] (score 1, diepte 1 OP) Always
[dombevr] (score 1, diepte 2) Upvote for People socks. I own about 20 pairs.  Best socks I've ever owned.
[domdfkz] (score 1, diepte 2) Not refuting, I like Smartwool for a number of reasons though - one of which being they are available many places online and in store (I still prefer in-store mainly). Another is they have been around for a while and are well known and respected. The last is places like REI put them on deep clearance. I picked up Saturnspheres for like $6? They had PhD for like... $8?

Darn Tough is my favorite all the way around, not much of a contest. Worth every penny, even if the initial price of their socks catch you off guard. I wouldn't choose anything else I have ever tried over them.

Darn Tough >>> most comp, though Smartwool and People's may be similar, I still personally prefer Smartwool as I get them for around the same price as peoples, they have awesome patterns, and brand recognition.

Great suggestion though, if OP is looking for another alternative! They do seem like a good deal and pull in pretty great reviews. Though many new reviews are commenting they have changed the socks recently (end of 16?), and it doesn't seem to be going over as well.
[dolr1l2] (score 1, diepte 1 OP) I wear them every day or every other day. Condition with Obenaufers leather conditioner or light applications of coconut oil every couple months.
[domelgx] (score 1, diepte 2) I'd read this timely post about [shoe care](https://www.reddit.com/r/goodyearwelt/comments/77am8t/updated_introductory_leather_care_guide/?st=J8ZCE92C&sh=ef81a865) 

Give them 24 hours to rest after a day's wear to dry them out. Use shoe trees to help that process.  That should have the major effect. 

While it's unlikely a factor, I would also stop using coconut oil and replace that with Bick-4. I'd also consider conditioning the leather insole with Bick-4 occasionally. I can't comment on Onernaufers since I've never used it. 

Good luck!
[domcw4t] (score 1, diepte 1) Alternate between more than 3 pairs imo. I have excessive foot sweating and I have about 7-8 pairs of regular-wear shoes. Give each pair 5 days-a week to dry.
[domdjyx] (score 1, diepte 1) May seem like a small/ insignificant detail, but *technically* you are suppose to let your shoes/ boots air dry for about an hour or two prior to putting your shoe trees in...

Have you tried that, or do you put the tree directly into the shoe upon removal?
[dolq5ka] (score 1, diepte 0) I use Pedag cotton insoles in my summer footwear, but I could see a person using them in boots with no ill effect. You can wash them when necessary and toss them when the time arrives. I think I paid around $20 for a 3 pack thru amazon
[dolrmdc] (score 1, diepte 0) Advice is the same thing here to not wear them every day, use shoe trees, wear wool socks, and store in a ventilated area. 

Don't use heat to dry them after wearing.

Just for reference, I've worn my Iron Rangers every Monday -> Friday since August 14th in an office, workshop, and site setting (split 80%, 10%, 10% atm) and I'm observing in the last month additional dark brown discolouration spots right under my instep for both boots, as well as my right boot under my pinky and ring toe ball of foot the leather insole seems to be porous as if it has dried out. I wear cotton costco socks that just soak up sweat and hold onto it. 

I knew this was going to happen but wanted to see for myself just how fast damage occurs and when. A year of this and I'm sure I'd see some big damage. 

I'd be interested in whatever pictures you can take of them.
[dom10si] (score 1, diepte 0) I use an anti-perspirant made for feet. It's also anti bacterial. I used to have terribly sweaty feet at the end of the day. Now they are barely moist. Also, my shoes don't smell like rot.
Also rotate my shoes and boots, like others have said, with trees.
[dom7sx5] (score 1, diepte 2) It's called Neat Feat roll on, here in Australia.
[domdoep] (score 1, diepte 1) Why don't you like wool socks, curious? 

My darn tough socks are the best socks I own, and they make light versions that are definitely not hot and do not make excessive sweat.
[domsvwm] (score 1, diepte 2) oh I like them a lot! they’re just not the best solution here
[dolk4f7] (score 0, diepte 0) Are you wearing socks?

=== THREAD 93fc9u ===
SUBREDDIT: r/BarefootRunning
DATUM: 2018-07-31  SCORE: 2  REACTIES: 32
TITEL: Tightness under the foot while running
POST (source_id=post):
Hi, all! 

I've started running again over the summer after a 3 year break. I've pretty much always been a barefoot/minimalist runner and I've used/am currently using Xero huaraches. 

I've been slowly increasing my endurance and I'm up to 4 miles. Lately though I've been feeling a tightness under my right foot about a mile or two into my runs. It feels as if the tendon under my foot is shrinking and my toes want to curl down into my feet. I have to stop running and stretch out my right leg and foot before I can keep running and even then I still feel a twinge of tightness.

To warm up I typically take 10 mins or so to do ballistic stretching as well as calf raises, toe spreads, and rolling a small tennis ball under my feet.  My cadence is around 170 while running. No pain after cooldown/stretch following the runs.

Has anyone else felt like this? Any advice is greatly appreciated!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e3d5o9f] (score 4, diepte 3) You learned something and then propose it as a cure-all to every newbie no matter what the nature of their issues.  Nothing works like that.  

You are also drastically overplaying the inconclusiveness of the prior evidence towards vertical loading because it suits your opinion.  Science does not work like that.  

I keep ending up sounding mean to you.  I really don't mean to . . . I do think you should open your mind a bit and that you should be more cautious in the advice you give.  

Another problem is that the study specifically studied *braking* forces.  You have chosen to reword it (repeatedly) as "horizontal forces" and you demonize friction.  This rewording suits your previous posts about lifting the legs as soon as they touch the ground.

The problem is that we absolutely can not run without friction.  Friction is what allows us to push our leg back to propel ourselves forward.  As you have already acknowledged that the "lift" mantra is nothing more than a useful movement cue, and that it does not accurately describe the physics of running, so now I hope you'll acknowledge that horizontal forces are absolutely necessary to running (as long as they are in the right direction i.e. not braking forces but propulsive forces).

When you reword things and speak so authoritatively and reference studies, people will listen to you.  I beseech you once more to please be more conscientious about your effect on this forum.
[e3cyfes] (score 3, diepte 1) > horizontal braking forces are more to blame than anything else for injury or runs feeling "harsh" or jarring

This is not true.  Trevize, I like you and I respect your commitment to contribution here on this forum but please be more conscientious in the information you peddle here.  You are throwing out lots of known causes of lots of known types of injuries as well as a preponderance of evidence on the side of impact forces being harmful.  And it is all based on one single lone study.  It is extremely premature . . .

That study you have based your beliefs on has some serious flaws.  For one it didn't include very many people - the sample size is extremely small.  It also only included women if I remember correctly.  Also, all the participants did the same training regimen which means the results are not necessarily telling about the braking forces - perhaps they have more to do with something about the training regimen.  

The study has not been done on life-long runners.  The study only included heel strikers.  

I will give you that the study is interesting but the study specifically only found correlation between braking force and injury for heel strikers in cushioned running shoes.  

Aside from the other problems I have mentioned it is unlikely that the results would be the same for barefoot or minimalist runners who don't have the same gait in the first place (different gait means different things to cause injury).
[e3d6mtx] (score 3, diepte 5) Many things can seem like an advancement in form and a success for new barefooters.  

For example, the thing you recommend leads to prancing, as you and I have discussed.  Prancing slowly is definitely going to feel better than hurting all the time.  But you have admitted to giving up on running fast, and you have falsely promoted the idea that the feet will never significantly toughen up and the only thing to do is to lift the feet as soon as they touch the ground.  

There are lots of people who believe that prancing is good barefoot form - not just here.  Go look at videos people take of themselves on youtube.  There is a lot of delicate looking prancing and not much real running.  You are contributing to the propagation of that misunderstanding here on this forum.  Just because a lot of relatively inexperienced runners give you positive feedback does not make prancing good running form.  It's a similar process to confirmation bias.
[e3d7ei2] (score 3, diepte 7) That reasoning relies on the 2 unstated premises.  The first is that it is both true and self-evident that more advanced advice cannot be given on this forum.  The second is that leading new runners into a dead-end running form is actually an improvement.  That is why I said it could *seem* like an advancement.  It's actually going to hold them back.  

I know that's a tall statement.  Here's my reasoning.  If you prance about to avoid any pain, you never extend your legs backwards.  Extending the legs backwards requires application of force which can cause pain.  That pain is the teacher in this case.  It shows us what we are doing wrong.  

If we adopt a running stride prematurely around avoiding as much discomfort as possible, we will never get the physical feedback we need to learn to run more confidently.  

EDIT: keep in mind that the advice you give is quick to read, and easily digestible.  It caters to what people want to hear.  Are the upvotes really worth it though if there's a chance you're misleading a bunch of people?

Additionally, upvotes do not constitute a legitimate dismissal of the very real problems with the study you have based everything on.  Those issues are real issues.  There is nothing wrong with the work those scientists did - no study is 100% complete and self contained.  More work needs to be done.  Until then you simply should not rely on that study so heavily. 

**at the very least you should include some "maybes" in what you say**.
[e3dbnmd] (score 3, diepte 10) > Obviously by quick to read and easily digestible, I meant that they are not adequate treatments of the subject matter.

Nope, they're adequate.

Friction ... braking ... to-may-to ... to-mah-to. You're spending way too much time reading far too close into what I'm writing. If cues like "prancing" or "lift your feet higher to go faster" don't resonate with you that's cool. Everybody's different.
[e3ct1r8] (score 2, diepte 0) As I've gotten more experienced at unshod I find it very difficult to run on paved surfaces with any kind of footwear. I believe the big factor there is traction because horizontal braking forces are more to blame than anything else for injury or runs feeling "harsh" or jarring. When you're barefoot you've got far better ground feel so your feet relax more and you run better in general.

A very close second to that experience is huaraches on loose, uneven surfaces like gravel or dirt. That will take away the complicating factor of excess traction and you'll get good biofeedback from that encouraging better form and your feet will relax more. Sounds counter-intuitive that running on a rough, rocky gravel road would make your feet relax more than smooth pavement but in sandals I've found that very true.
[e3ddbt0] (score 2, diepte 12) > Then why would you go secretly edit your old comments?

hahaha. What? I may be strong with the Force but I'm not that strong.

And you're wrong: I care equally about upvotes and helping people.
[e3de9pu] (score 2, diepte 14) > Are you really denying you edited your old comments?

Every post edited longer than 3 minutes after the original posting will indicate so. Are you saying I hacked Reddit somehow to edit my posts "secretly"? Sounds like a tale full of intrigue.

edit: this comment sure shows it was edited.
[e3dokie] (score 2, diepte 22) People know what I mean.
[e3dy267] (score 2, diepte 24) Actually I'm right.
[e3dymik] (score 2, diepte 26) >You are a great contribution to this subreddit!

Agreed
[e3db2jb] (score 2, diepte 1 OP) Thanks for the input! :)
[e3db534] (score 2, diepte 1 OP) Good to know! I didn't realize that my warmup wasn't good for me. I'll have to look around on here for a foot warmup as well. Thanks for the input :)
[e3dbm8e] (score 2, diepte 2) Keep in mind that experimentation is the best thing.  Lots of people will give lots of advice.  Many will believe they are giving you the right advice and speak with a lot of authority but always research things for yourself. 

For example, don't just take my work for it that ballistic stretches are bad.  Go read about it and see why.  Determine if what I have said is reasonable - do this for all the advice you receive.
[e3cz6js] (score 1, diepte 2) It's not just the one study finding the link between horizontal braking force and injury it's the several decades of other studies coming up inconclusive on a link between vertical load and injury. And reducing horizontal braking force is also pretty key to running efficiently so there are multiple reasons to do everything you can to reduce friction between your feet and the ground. That new study simply confirms my and others' experience in what "fixed" us as runners, reduced our injury rates and made us faster.
[e3d67h3] (score 1, diepte 4) I consistently recommend the same things because I consistently get positive feedback from those who take my advice confirming my recommendations work. Sometimes a lot of issues really can be boiled down to just a handful of simple things.

If my advice wasn't working this is the internet and people would let me know immediately. Nobody's shy about their opinions here. So far you're the exception doubting what I'm saying. I'm just playing the numbers game. Don't really care if you're saying it mean or nice you're one vote vs many, many others.
[e3d6rr4] (score 1, diepte 6) > Many things can seem like an advancement in form and a success for new barefooters.

Yup. That's all I expect on here. You want more advanced advice from that hire a coach.
[e3d9b6r] (score 1, diepte 8) > at the very least you should include some "maybes" in what you say.

I say "I believe" and "in my experience" all the time to qualify what I'm saying. Not sure why you think that means me saying things definitively.

> keep in mind that the advice you give is quick to read, and easily digestible.

Agreed. That's why it works.
[e3desij] (score 1, diepte 16) > comments don't show that they were ever edited - only posts

https://www.reddit.com/r/BarefootRunning/comments/93fc9u/tightness_under_the_foot_while_running/e3de9pu/
[e3dg2u4] (score 1, diepte 17) Well, it looks like while I was going through your comments to quote you being absolutist, I mistook one comment for another and thought you had started editing.  I apologize for the accusation.  I don't use the redesign and wasn't aware that editing can be seen now - a useful tool.  

So, again, I'm sorry for the accusation of surreptitiousness.  Everything else I have said stands though.  I mistook one comment for another so easily because you have dozens of them that are nearly identical.  In them you not only misquote and misrepresent the study you base everything off of, but you even add completely new things to it that the study never even measured.  

For example, you constantly talk about lateral forces in addition to the braking forces.  In other words: I didn't pull this idea that you misrepresent the study out of nowhere. Here are examples:

> **That study confirmed** what I've learned since going unshod: excess **lateral friction** with the ground is the real enemy 

Word search that article for the word lateral.  Doesn't even appear once.  Here you don't even make mention of braking forces . . . 

> It's the horizontal braking force and **excess lateral friction** that's been correlated to injury (**see my link** above).

and 

> Reduce horizontal braking force/**lateral** friction to avoid injury
[e3dg68d] (score 1, diepte 18) Lateral friction ... horizontal braking force. Pretty much the same thing. I don't like using the same words and phrases so close together. Smacks of lazy writing.

You say "misrepresent" I say "liberal interpretation" of the study's findings. To-may-to, to-mah-to.
[e3dgkii] (score 1, diepte 19) lat·er·al

ˈladərəl,ˈlatrəl/

adjective

1. of, at, toward, or from the side or sides.

Definitely *not* pretty much the same thing as a braking force.  The study measured braking forces on a treadmill.  Those are not side to side.  And this is a perfect example of a person's honest fallibility *and why you need to be more careful*.  

> "liberal interpretation" of the study's findings

The thing is, this in opposition to good science.  Good science is *conservative* about the findings of a single lone study.  This is not politics, in this case liberal=bad and conservative=good
[e3dm5u8] (score 1, diepte 20) I meant a different direction of lateral and a different meaning of liberal.
[e3do7k3] (score 1, diepte 21) There is no different definition of lateral.  Liberal in this context means "broad".  Conservative means "narrow for the sake of caution".  When you talk to others, words mean things.  You can't make up your own definitions.

For example, when talking about the body, lateral means to the side just as medial means towards the center.  That is what people will assume you mean.  And in context, since you paired it with but intentionally made it distinct from horizontal, side is clearly what you meant.  But now you've got called out on grossly misrepresenting a study that isn't very good in the first place so you're gonna pretend otherwise.
[e3dpa5j] (score 1, diepte 23) Oof, man.  You've already admitted to making a liberal interpretation of an extremely limited study - a huge mistake in terms of applying science.  Even if no one has made that mistake of believing you meant to the side, you've drastically overstepped your knowledge.
[e3dyikk] (score 1, diepte 25) Is that all you got? Really?  You haven't even attempted to counter a single point I've made about your message or your methods.

All you have is "people know what I mean" and "I get the upvotes".

You are a great contribution to this subreddit!
[e3dbqac] (score 1, diepte 2) Let me know how it goes! Trail/gravel running in huaraches is fun if nothing else.
[e3cyz3c] (score 1, diepte 0) It's really hard to diagnose anything like that over the internet.  I found that huaraches made me want to grip harder to keep them on my feet.  It was probably a tying issue (others may have figured it out where I didn't) but that gave me some foot discomfort.

The big thing I read here though is the ballistic stretching.  Ballistic stretching is almost universally acknowledged as damaging.  In fact even the rest of the warm up regime you mention seems better as a cool-down regime.  

Warming up cool muscles is best done via light exercise - not massage and stretching.  Stretching cold muscles is correlated with injury.  Light exercise to get the blood flowing through the target muscles, followed by some active mobility exercises (not traditional stretches) is probably the best thing you can do to warm up.

Massage is best done after the exercise.  This both keeps them from tightening up (common when following strenuous activity by the normal sedentary demands of modern life) and helps them recuperate. 

As with everything, I cannot be sure but I hope I have at least given you some things to try and think on.
[e3db51t] (score 0, diepte 9) You are ignoring my points by purposefully misinterpreting what I am saying.  Obviously by quick to read and easily digestible, I meant that they are not adequate treatments of the subject matter.  

And no, your advice is not clarified "by your experience".  You speak with authority, linking to studies and in absolutes.  For example:

> It's the horizontal braking force and excess lateral friction that's been correlated to injury (see my link above).

and

> only focus on lifting your feet off the ground the instant they touch the ground. Ignore everything else.

and

> vertical impact isn't a problem for running. 

and

> All the massive research done in the last few decades trying to find a link between surface hardness and injury has come up inconclusive.

and

> he human body is exceptional at taking vertical load so cushioning doesn't do anything for you. Reduce horizontal braking force/lateral friction to avoid injury as well as run more efficiently.

and

> horizontal braking forces are more to blame than anything else for injury

here I see that although you are arguing with me, at least you have gone and changed the word friction to braking.  Look man, if I'm so clearly right about you rewording the scientific literature to suit your narrative that you have to go and edit all your old comments, then why are you even arguing with me?

> To go faster lift your feet higher.

This one doesn't even make sense.  

And in this one you claimed to me that you never said the science was conclusive:

> I disagree I ever said the science was conclusive

*yet earlier you said just that*:

> That study confirmed
[e3depcw] (score 0, diepte 15) comments don't show that they were ever edited - only posts
[e3dcqwx] (score -1, diepte 11) > Nope, they're adequate.

Are they really adequate if the rely on significantly rewording of a single research paper while ignoring the massive number of papers run counter to the theory?  Again, that's not how science works.  

> If cues . . . don't resonate with you that's cool


The fact that they don't resonate is *not* the criticism I am making and you darn well know that.

> Friction ... braking ... to-may-to ... to-mah-to

Then why would you go secretly edit your old comments?  In the midst of this conversation you surreptitiously went and edited your old comments to make it look like you weren't misrepresenting the single research study you keep linking to. Hopefully whether or not you admit it to me, I hope that cowardly action comes with a little bit of self awareness . . . 

At this point I'm convinced you participate here because it makes you feel important to give authoritative advice and that you care more about upvotes than you do about actually helping people.      



Now I know what you're really about.  Carry on then.
[e3ddy9q] (score -1, diepte 13) Are you really denying you edited your old comments?  wtf kind of circus is this?

I critiqued you for misquoting the wording of the study you keep linking to (to suit your narrative).  I commented that you keep saying "friction" is bad.  You've even specifically mentioned that all friction is bad.  You say "horizontal friction" is bad.  I called you out because the study measures *braking forces* only.  Now you've edited your comments to say "horizontal braking" (as if there was another kind).  



At my age I shouldn't be this naive, but I really though you were well-intentioned on this forum.  I honestly believed you were just a little misguided and enthusiastic.  All people in the spotlight seek the spotlight - not wisdom.  Those who seek wisdom tend to lack the time or desire to seek the spotlight.  I will try not to forget that again.

=== THREAD 1gvbw7q ===
SUBREDDIT: r/BarefootRunning
DATUM: 2024-11-19  SCORE: 12  REACTIES: 32
TITEL: I gave myself plantar fasciitis
POST (source_id=post):
I've been wearing barefoot shoes for about 3 years now. I thought my feet were indestructible. I was running twice a day. I gave myself plantar fascitis. Does anyone have any useful tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ly0thth] (score 18, diepte 0) Get a lacrosse ball and roll your feet a couple few times a day. Stretch and strengthen your calf muscles and hip flexors. Really just work to make your hips are strong and mobile in every direction. My PT said that low intensity stretches held for longer periods are best for therapy. So like 30% intensity on the stretch held for like 5-10 minutes a couple times a day. Don’t let it get out of control. Get PT if it’s not improving. My plantar fasciitis turned into chronic Achilles tendinitis and has destroyed my life.
[ly1q43x] (score 8, diepte 0) People don’t understand the amount of stretching that is necessary to comfortably maintain this kind of lifestyle - waaay more that most think
[ly0xy2i] (score 5, diepte 0) What I did: Leg stretches, whole body stretches, leg and whole body muscle growth, wear wide toe shoes that have a cushioned sole not arches… concrete is not natural it’s okay to have cushioning on that in the shoe base.. and also toe spacers helped.. hm, heat/ ice and massaging the muscle as well
[ly2zjwt] (score 4, diepte 5) No Wonder you get niggles
[ly283if] (score 3, diepte 1) Thats terrible to hear, I’ve also had tendinitis for close to 14 years now, I’ve found calf strengthening exercises that only focus on maximum weight at maximum tension so full contraction of the calf seem to help. I avoid anything that takes the heel below the ball of the foot as this aggravates the Achilles. Apparently we’re supposed to be able to lift 1.6 x our body weight on one calf? I’m working towards that… This is a brilliant YouTube vid: [https://youtu.be/htF_GapzU_c?si=E-K3TZ7Y1AtbKHlw](https://youtu.be/htF_GapzU_c?si=E-K3TZ7Y1AtbKHlw)
[ly12s4u] (score 3, diepte 0) I love my barefoot shoes, but when I do a lot of kilometres I start to get niggles. I rotate with various shoes with different stack heights and heel drop and that seems to move the niggle somewhere else. Lol! Rinse and repeat but means I seem to keep on top of any serious injury without requiring recovery.
[ly21jsc] (score 3, diepte 2) I don’t run anymore. I walk, ruck and hike instead. 10km minimum 7 days a week.
[ly2ap5n] (score 2, diepte 2) Aw thank you! I’ll check this video out. I recently heard somewhere else about avoiding dropping the heel past 90 on strength reps, so it’s promising to hear it from another source.
[ly2bh0o] (score 2, diepte 3) Good luck - hopefully we’ll hear you report back with a break through and progress. I do think the calf is primed for extreme loads, we just have to get the right input to it for it to take on its responsibilities with gusto!
[ly52p3o] (score 2, diepte 3) Exactly what I do now. Other than a job that requires jogging every once in awhile. Rucking on sand and pavement have been plenty for my feet.
[ly4cdsb] (score 2, diepte 2) I can see what you mean. He’s certainly a clown 🤡 but he has grown on me; you have to be a little crazy to start a company, so I take him with a grain of salt and end up enjoying his antics. 

I mainly like hearing out what his guests have to say. And I will say whenever his guests say something out of line he challenges it to get to the root of it scientifically, and if they hold strong on their stances despite a good explanation, he’s openly like “ehhhhh idk about that but whatever” which I appreciate.
[ly4coej] (score 2, diepte 3) I want to like him. But after the shark tank appearance and some of his ads I’m just begging him to shut up a few seconds into hearing him talk. 

I could see him having some interesting contacts to make for an interesting podcast however
[ly1xt49] (score 2, diepte 0) Saving this because I'm in the same boat. I was referred to the podiatrist and he didn't really give me any useful information. Sold me some expensive shoe inserts and was very negative about barefoot shoes. Told me to roll a frozen water bottle with my foot several times a day and to sleep with these plantar fascitis sock things on that hold my foot more at a right angle. None of it has helped and in fact I feel like it's made it worse. I went back to my barefoot shoes and started to massage my calves more. I feel like my issue has moved from my feet to my ankles/ calves. At my follow-up appointment the podiatrist suggested I buy some Hokas. I tried several styles and they are all so restrictive in the toe box. Even wide just isn't wide enough. I finally found a pair of Brooks Adrenaline that are roomy enough in the toe box and enable me to get back into my exercise routine. I want to go back to my barefoot shoes, but I think I need to try some "recovery" shoes for awhile and see if it helps at all. I've been dealing with this since the beginning of this year. I hope someone has some useful information because I've been barefoot since 2020 and I really miss it.
[ly1zz0t] (score 2, diepte 0) Look up goata on YouTube seriously it changed my life and foot and knee pain went away
[lyuee6x] (score 2, diepte 1) interesting I need to try this. does the sock pull your feet up such that you can feel your shin muscle flexing? Or can I replicate the sock by simply resting my foot flat on the bed? Which is a dumb question because why was the sock invented but maybe to force it in place
[ly2cb5o] (score 1, diepte 4) I think you’re right about that. I just recently started to really be able to access the whole muscle and get that good good contraction after some depression time off, so I’ll get to work on that video next.
[lygv588] (score 1, diepte 5) Awesome I hit the gym today to work on my single leg lifts, and I only managed 70kg🤦🏻‍♂️ Lots of work ahead!!
[lyotf6f] (score 1, diepte 1) I’ve never heard of holding a stretch longer than 90 seconds being beneficial. My PT instructed 30-45 second holds and told me squatting low, and doing side lunges would fix 90% of my hip mobility problems. Not saying yours is wrong and mine is right. I’m just confused about what to actually do.
[ly11qmn] (score 1, diepte 0) I had plantar fasciitis for well over a year. I would recommend seeing a podiatrist or orthopedic who can diagnose you with ultrasound. The reason being, I had partial tears in both plantar fascia that required more than just PT to heal due to the severity (if the argument against things such as orthotics is that they put you in a cast, it‘s worth considering that if your case is severe enough, you might need something that acts as a cast, at least at first). I needed orthotics at literally all times for awhile to essentially keep the plantar from stretching/flexing while the tears healed, as they only got worse at first when trying to simply walk with minimal shoes but with a reduced reduce load. I tried to avoid them at all cost but eventually relented… and they actually did heal when I finally wore them. I think it’s because walking kept re-opening the tears. It was a long time before I was able to go back to barefoot shoes. The other thing to know is that if it’s truly plantar fasciitis, it will probably not heal fast. PT definitely can help to learn strengthening exercises to build the fascia back up, and also to help your foot become strong enough that the fascia isn’t taking on more than it can handle (strengthening the instrinsic foot muscles so they also do their part).
[ly1zynz] (score 1, diepte 1) How many km per week are you running when you start getting niggles?
[ly23t51] (score 1, diepte 3) No rest days?
[ly2pwz4] (score 1, diepte 4) No rest days.
[ly5zo6n] (score 1, diepte 4) That’s awesome.
[ly19v16] (score 1, diepte 0) First thing, are the shoes properly fitted? I had it really bad from a pair of Vibrams that were a bit too tight (I got my normal size, not realizing that pair was not stretchy, and all my others were...), and switching to ones that are a bit stretchy or a size up reduced a lot of the pain. 

What I find helps the most, is just rubbing the area with a tennis ball. I usually start sitting and just roll the ball using my foot, and then gradually put more weight on it to massage the area. Using some heat first can help loosen it up too. 

The other thing I've started doing that helps, is focusing more on stretching before I run or walk for any amount of time.
[ly1hzd5] (score 1, diepte 0) Xero CEO Steve Sashen always says for plantar fasciitis pain do deep calf massages regularly and it should help after some time. He has a great YouTube channel called “The Movement Movement” where he talks through all these sorts of things.

I also agree with the other commenter about massaging the sole of your foot with a massage ball (I like to roll it around on the floor with my foot while I work at my standing desk). 

Shortening my stride, landing midfoot under my body, and stretching a lot helps me with this issue too.
[ly4a3nw] (score 1, diepte 1) Yeah I’m inclined to disregard anything that dude says. Half because of how verbose and in love with self he seems to be - the other half because he’s selling us sub-whitin quality shoes for 160$
[ly52d9g] (score 1, diepte 1) I am *constantly doing rollouts, scraping and mobility work & I don’t even workout. All I do is walk, WALK. 


I’ll do a quick run here or there, but yeah it’s a commitment for sure.
[nb8wm5c] (score 1, diepte 1) Any progress?
[nhnsqj9] (score 1, diepte 2) Sorry I took forever to reply. To answer your question, I'd say maybe a tiny bit of progress. I ended up going back to my barefoot shoes for the most part. I was wearing my Brooks shoes when I knew I was going to be doing a lot of walking or on my feet for a long time. For the most part I've gone back to wearing barefoot shoes. My feet still hurt daily. First thing in the morning and then if I've been sitting for awhile, my feet hurt when I first get up and start walking. I started exercising again/walking despite the pain and I feel like strengthening up my legs has helped a little. Also I try to wake up and do a lot of stretching before my feet even touch the floor. Anything that stretches my calves, ankles and hips/glutes. I think my muscles are just to tensed up in general. What about you? Have you found anything helpful?
[ly24wkr] (score 1, diepte 0) Same. Tried a lot, but it was toe exercises that helped most. i had it for a year and ran through it.
[ly27g5c] (score 1, diepte 0) This isn’t a barefoot guy but I did his stretches and it cleared up a small bout I had in a couple of days. Go easy though because it can aggravate the Achilles tendon, as with all stretching - take it tension not pain… [https://youtu.be/NE0GqcRb9f8?si=Y20adLaS8NRGfQZe](https://youtu.be/NE0GqcRb9f8?si=Y20adLaS8NRGfQZe)
[ly28bgb] (score 1, diepte 0) This: 

https://www.reddit.com/r/PlantarFasciitis/comments/zi96rx/knowledge_is_power/
[ly49mvd] (score 1, diepte 0) Agreed on stretching and rolling but I found outtinf a rolled up sock under the painful area so the foot stretches a little everyday did the trick.
[ly53cgp] (score 1, diepte 0) I think they deleted their post, but here’s what I did / do to get rid of and keep plantar fasciitis away.

https://www.reddit.com/r/BarefootRunning/s/VLIGUPNMw0
[ly5n27m] (score 1, diepte 0) Stretch your calf muscles. 

Against the wall calf stretch with leg straight, hold for 2 minutes, bend leg, hold for two minutes, do on both legs.

Doing this daily got rid of my pf and doing it once every couple of days has kept it gone. Key is it can't be a quick 30 seconds. You need a full two minutes for each muscle.
[ly63snz] (score 1, diepte 0) Have an easy 3 weeks. 1 week total rest, 1 massively reduced walks and runs with some basic ball massage and gentle exercises. 1 week more focus on the exercises and introduce an running week at about 50 percent volume (of normal) and reduce the pace/intensity of runs.
Week 4 return to normal (or just abit less than) and see how you feel.
[ly80z4p] (score 1, diepte 0) Only thing that helped me was to roll my calves.  I also got xero shoes but the sweet spot ended up being xero shoes with northose flat insoles.. haveing a little cushion in a flat, wide toebox shoe, no toespring, etc is actually pretty nice
[ly866py] (score 1, diepte 0) I suffered badly for two years with it and it only got better the past two months. How? Even though I did all the things they say, water bottle, stretching, etc, I started getting PRP injections in my feet this past year. Cost me thousands, but I am better. PF sucks. I even have a bone spur and also had calcaneous injury. I upped my treatment two weeks ago to Vsel injections. I was miserable.
[ly8yk70] (score 1, diepte 0) Stretching almost continuously. As soon as I’d get out of bed in the morning and whenever I thought of it through the day. A lot of people tell me they don’t work but gel inserts from Walmart seemed to help me too.
[lyd7w59] (score 1, diepte 0) The Strassburg sock (right-angle spint) overnight made a big difference for me. Apparently morning pain is because repair happens in the slack "shortened" position (if you tend to sleep with toes angled down/away from knees), and then the repair is undone with new micro-tear strains as soon as fascia stretches on ground contact in morning. The brace/splint makes tissue repair happen in more neutral position. This, plus everything I could do to stretch and improve blood flow and strengthen intrinsic foot muscles. Good luck!
[lyuw0cl] (score 1, diepte 2) I would n't say that the sock/brace makes you feel your shin muscle flexing (because the muscle is not doing anything), but the position is similar to what you'd have if you were pulling your foot up with the shin muscle. Resting your achilles flat is not going to get you as much of the strong right angle as you need.
[lywpca1] (score 1, diepte 3) Ah that makes sense thanks
[lyhtqzs] (score 1, diepte 0) Look up The Foot Collective on YouTube Tube. Lots of good exercises.
[lyosfyu] (score 1, diepte 0) Sounds like a nervous system issue. The tendon guard reflex is most probably related. No amount of stretching will help long term, I would look up holistic biomechanics (Fajardo method) and take some classes online.
[m0v2rw9] (score 0, diepte 1) Could you elaborate?

