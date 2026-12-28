# Label-batch batch_0380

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
Schrijf het resultaat naar `batch_0380.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1qd46yb, 187ioxy, 2rdc65, 18jsnv2, jm39vr).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1qd46yb ===
SUBREDDIT: r/BarefootRunning
DATUM: 2026-01-15  SCORE: 6  REACTIES: 32
TITEL: Plantar Fasciitis
POST (source_id=post):
About a year ago I started transitioning into barefoot running. I went slowly from cushioned shoes to Altras, but I’ve never been able to make it to actual barefoot shoes because I developed plantar fasciitis.

At first, I’d only get arch pain occasionally, usually after wearing regular shoes. Then it started happening whenever I ran more than \~1 km. Eventually it got bad enough that I had to stop running altogether. Now I’m at a point where I even get the pain when walking longer distances, which is really frustrating so I just thug it out.

I really want to get back to running and still love the idea of barefoot / natural movement, but I feel stuck and a bit discouraged. Has anyone been through something similar? Any advice on recovery, rehab, or how to approach this safely would be hugely appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nzn3hnv] (score 14, diepte 0) Plantar Fasciaitis is very specifically the inflammation of the plantar fascia which goes down the ankle and hooks onto the front part of the heel. It very often comes from a problem in the calves, the fascia being short and tight, more than the foot itself. Rehab suggestions are typically massage and fascia rolling the calf, stretching the calf,  stretching and strengthening the feet, and encouraging ankle mobility. Staying off of it is a temporary solution, and often contributes to the calf muscles and fascia getting shorter. Source : I'm a massage therapist and have helped people (including myself)  to rehab from plantar fasciaitis.
[nzn3e7i] (score 5, diepte 0) The best way to learn how to be barefoot is to be barefoot in my opinion. I read a book that actually recommends to start barefoot and when you feel ready start running barefoot. Once you have being barefoot and barefoot running worked out then consider a transition to some sort of shoe if you want.
[nzn361h] (score 4, diepte 0) I struggled with plantar fasciitis when I first transitioned to barefoot/minimalist running back in 2011 and then it flared up again when training for my first 50k in 2016 or so.  I found that wearing a strassberg sock at night (along with rest) helped immensely.  They are pretty cheap. Start out with very low or almost no tension and then add more after a few days.
[nzn6scy] (score 4, diepte 2) My general rule of thumb is to stop running and then once the pain is gone for a few days, then do a two mile easy run as a trial run then take another full day off to make sure the pain doesn’t come back.  

I forget how long I wore the sock.  Maybe a week or two, it’s been a while!    Good luck!
[nzowmjb] (score 4, diepte 0) I had PF for a while last year (interestingly it seems to be triggered by the opposite of what you describe: I get it when I wear 'normal' shoes even though they're all I wore until 2022). What helped me most was a lot of massaging of the sole of my foot. With my hand (gently poking, using my hands to move the joints around) and also with a massage gun. I also listened to an interview with a guy from an organization called The Foot Collective and found their online resources really useful - they have a YouTube channel. 

Now when I wear regular shoes for a while (usually when I'm traveling and they are the first ones to hand) I take care to do a bit of massage and also do what I've heard in yoga called a 'toe squat' (kneeling on the ground with the toes tucked under to stretch out the sole of the foot - you can do it with your torso vertical but if it's too intense you can lean forward with your hands on the ground).
[nzos0qs] (score 3, diepte 1) After several years, rolling the  calves was the only thing that saved me... and wearing xero shoes helped
[nzqbsdr] (score 2, diepte 1) Myths myths massage change nothing structural
[nzno3po] (score 2, diepte 0) Have you found r/footfunction?

My pf was helped tremendously by strengthening exercises like “short foot.”
[nzo4s6n] (score 2, diepte 0) I’ve been seriously barefoot for over 6 months now.

I used to be able to jog miles with shoes. Now I can barely run 2-3 laps before I can tell my feet/achilles/calves are fatigued.

My form and bounciness feels better than ever, but it is a long process to rebuild up those parts for heavy movement. The 2-3 laps feel like much more satisfying and whole compared to the miles I would run before.

Mainly been walking for 6 months and that has been a challenge enough. I especially would feel it in kneecaps on days when my pinky toes became more active.

Basically, I think full immersion is best, and months of walking is appropriate to recoordinate before quicker movements. You get chronic injuries fast if you push too fast with quick movements. A slight amount of pain through the feet and knees is normal for first few months, but if it doesn’t go away within 500 steps should probably rest for a day or 2 and walk less.
[nzpn52e] (score 2, diepte 1) I have been running barefoot since 2011 and love it. I am definitely a fair weather barefooter though, summer and winter are almost exclusively in minimalist shoes rather than barefoot (as New England is too hot and cold for me feet in those seasons) but walking in minimalist shoes and barefoot for any distance over a few miles is too taxing. I just never adopted the right technique for it. It feels weird too land on anything other than a heel while walking.

As for plantar fasciitis, I tried everything when I was suffering from it. I ended up not running for 6-8 months to rest it, stretched, massage (also a LMT), rolling the foot on frozen water bottles/oranges/golf balls, etc., Strasberg sock, not walking barefoot. I tried every remedy I could find short of surgery. In the end, the thing that got rid of my PF was strengthening the intrinsic muscles of the feet by returning to barefoot running.
[nzo7l4p] (score 2, diepte 0) Between this page and the Planter fac page, I learned a couple of exercises that fixed my PF! They include literally smashing my calf as well as rolling a chuck it ball in my calf muscle ! I can link the videos I found to these exercises if you want. The calf smash exercise helps almost immediately
[nzoex2c] (score 2, diepte 1 OP) Ooo yes pls thanks
[nzot1bl] (score 2, diepte 2) https://www.reddit.com/r/PlantarFasciitis/s/iabgAzJzD6

Here is where I linked the 2 videos w the awesome exercises.  Theres a 3rd video on how to tape your heels too-- tape them to push the fat pad down towards your heel to add more cushion.  Im here if u ever want to chat. Im sorry you're dealing with this.
[nzorejb] (score 2, diepte 1) Can you link these? Dealing with this too. Thanks!
[nzy40vo] (score 2, diepte 3) Thank you! Giving these a shot.
[nzpa087] (score 2, diepte 0) For many of us, the game‑changer was progressive loading: start with seated calf raises and towel curls, move to standing calf raises and short single‑leg balances, and only then add short, very easy runs on flat ground.
[nzqcnw6] (score 2, diepte 0) You exceed your tissue tolerance.  It's dead tissue deload then load to torlernce. Barefoot for rehab 5 minutes a day and monitor pain levels to proceed . Barefoot flat surfaces
[nzqd41a] (score 2, diepte 0) Elestic deformation
[nzn65jo] (score 1, diepte 1 OP) Thanks that’s helpful, how long do you usually wear it for (like a week? A month?) and is there a good way you found to ease into barefoot running again after flare ups?
[nzn426m] (score 1, diepte 1 OP) Yes I am barefoot all the time lol
[nzq788b] (score 1, diepte 2) I used to be barefoot basically 100% of the time until I got PF from running a year ago. I ignored it, kept going barefoot around me house all the time, kept running, but in regular shoes, since the zero toe drop shoes likely caused it. I stopped running three months ago, after a marathon but still haven’t been able to make the PF go away. Take this seriously. My philosophy for healing it is you need to remove whatever is making it worse temporarily - which might include walking barefoot, and then slowly strengthen it with the rathleff protocol. This might take months. It might be permanent.
[nzrrv8z] (score 1, diepte 2) I'm not going to argue with you. Look in an anatomy textbook.
[nzs05sa] (score 1, diepte 4) I made no such claim
[nzosn10] (score 1, diepte 2) https://www.reddit.com/r/PlantarFasciitis/s/iabgAzJzD6


I linked the two videos here! Good luck, I am here if you want to chat about it!
[nzpcwkf] (score 1, diepte 0) You need to expose the skin on the bottom of your feet to different surfaces, like trails that are uneven and a bit rocky. Asphalt can be really good as well, especially if the road turns rough. The soles on your feet thicken, the foot pads. When they thicken you have more protection to tiny rocks. The nerves help with blood flow and also awareness ( proprioception) with the brain telling you it's too much for now. I went through this transitioning phase and also got PF. I did stretching and foot roller massage. 
I think the pure skin barefoot helps. I run barefoot but in winter the city throws rock salt and just tiny rocks everywhere and if you land wrong, ouch! I don't where cushioned shoes anymore. Some people are really good at barefoot walking and running. I guess we are all built a bit differently. I also never used orthotics which were prescribed. I also have a skinny flexible arch.
[nzpngvu] (score 1, diepte 0) I struggled with pf for 8 months. Night boot, stretches, and exercises eased it, but never cured it. I went full send on barefoot shoes and focus on ankle strengthening exercises. It was gone within a week. I had some aches and pains with the transition for a few weeks, but now it's smooth sailing. Its been 6 months and i just finished running a half marathon in my vivo primus lite knits pain free. 

The foot specialist I saw early on did tell me that most pf pain can and will last close to a year
[nzq24l7] (score 1, diepte 0) Go barefoot, there’s no such thing as transition without raising likelihood of injury.
[nzq6ikl] (score 1, diepte 0) My PF dissapeared when i just went for it and went fully sandals/barefoot. Combined with kettlebell training (this was the biggest key for me i think).

Never had any trouble anymore
[nzs9siu] (score 1, diepte 0) I suffered with it too. Fixed it by rolling a tennis ball under my arch firmly every morning and after runs 👍🏻
🎾
[nztpr96] (score 1, diepte 0) What are you running on?

Be mindful humans were not designed to run barefoot on hard surfaces.

Check further down the chain, often can originate from lower leg muscles and tendons being tight kr knotted.

Even when moving from 10mm to 5mm drop shoes most people will also suffer similar problems.
[o0y38ib] (score 1, diepte 0) PF just takes time, man. I gave it to myself real bad back around 2014, partly because I was dumb and didn't stop and get treatment when it *started* to hurt, and instead kept pushing through.

It took a good 5 years to get where I could really do regular mileage without a flare-up again.

You have to be patient, and it has to have time to heal. Even with PT, you usually have to take *at least* as much time off from running as it took for it to get this bad.
[nzqbvl1] (score 0, diepte 1) Nothing to do with calves
[nzrya91] (score -1, diepte 3) Lol the calves are interconnected. Tightness is a sensation from the nervous system. Massage change nothing structural do not provide collegen synthesis.
[nzryuxj] (score -2, diepte 3) Calves muscles do not change length it impossible

=== THREAD 187ioxy ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-11-30  SCORE: 8  REACTIES: 32
TITEL: Do you ever feel like minimalist shoes are the worst of both worlds?
POST (source_id=post):
For background, I am barefoot or wear Luna sandals unless I'm forced to wear shoes by social obligation or extreme cold. I believe fully in the biomechanical benefits of barefoot running. 

However, I simply can't seem to find minimalist shoes that truly make me feel as though I'm barefoot. I have tried so many shoes, my favorites being Softstar and Wildling. They're the right size, but I have weird feet. A narrow heel, but extremely wide toes. I have a normal-ish big toe, but my pinky is almost always cramped by shoes. I have had a very hard time finding a barefoot shoe that seems like it wants to be on my foot. We all know that arch support is bullshit, but it does have the advantage of molding around the foot in order to secure a snugger fit. 

**Sometimes, I feel like ultra minimalist shoes make things worse:**

1. **The shoe slips around on my foot, distracting me from focusing on proper form and impact attenuation.** 
2. **Even though it's a thin sole, it still substantially limits my sensation of touch with the ground. This leads to me inevitably hitting the ground harder and more clumsily.** 

I consistently feel more beat up in Wildlings than I do just running barefoot. This doesn't make a ton of sense.  Am I missing the skill of running well in shoes, or are my feet too weird for most barefoot shoe companies?

Conventional shoes may be terrible biomechanically, but at least they fit the foot snuggly and provide good traction (I am talking about good quality hiking shoes in the proper width, not the latest Nikes or dress shoes.)  In a counterintuitive sense, I almost feel better able to focus on the biomechanics in my knees and hips if I'm wearing a hiking boot because I am not paying attention to my shoe's tenuous connection to my foot. This isn't ideal, but it's probably a reality if you want to hike or run in technical or icy terrain. 

If minimalist shoes *fully* achieved the goal of simulating barefootedness, that would be great. But I am not 100% this isn't backfiring by robbing us of sensory feedback without providing sufficient control and protection over the ground. Remember the feeling of trying to run in socks across a tile floor as a kid? Socks are the most minimal footwear out there, but we all know this doesn't work. I wonder if a slightly similar effect happens with barefoot shoes. 

I am not trying to attack anyone's footwear choices! I'm a huge believer in minimalist footwear, but I am having a few doubts lately. Really curious to hear anyone's thoughts!

At this point, my strategy is to focus on spending as much time actually barefoot as possible and to treat shoes as a secondary concern. If you consistently work on good barefoot running form *while barefoot,* can you simply apply this technique to conventional footwear? The belief is that conventional footwear teaches bad technique. This is almost certainly true. But how would a person with incorruptibly flawless barefoot technique be influenced by conventional footwear? My guess is, if they kept focusing on technique rather than letting the shoe become a crutch, they would probably be OK. This is probably what's happening with professional runners. 

tl;dr: Do minimalist shoes give insufficient feedback to ensure proper barefoot form while only providing minimal protection against cold and sharp things? Would it be better to train often and carefully while barefoot and then apply that form to conventional footwear?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kbew66a] (score 22, diepte 0) Wouldn't call it worst of both worlds. It's more of a compromise. You compromise some ground feel with barefoot shoes as compared to just going barefoot, but you gain the extra protection.

Being used to normal shoes, when I first got my vivobarefoot shoes it felt like I could feel so much more of the ground then I was ever used to.

As for finding a shoe that really just fits, I'd say try the Vibram Fivefinger KSO EVO. They really can fit like a glove and still let you splay and move your toes.
[kbeh51g] (score 9, diepte 0) The reason why i like Altra so much, its the best of both worlds for me. 

But yeah same boat as you, being barefeet just feels the best
[kbemkcv] (score 8, diepte 0) The minimalist sandals work best for me. After not wearing shoes for seven years my feet don't fit very well into normal shoes lol.
[kbemcis] (score 6, diepte 0) Look up “Realfoot” shoes. Narrow heel and wide toe box.
[kbftyha] (score 6, diepte 0) It sounds like your feet are non-standard a bit. We can’t blame the shoes for that. I love my VFFs for really sticking to my feet, and the toe registers mean they can’t roll. I hope you find something that fits your unique shape.
[kbf1ir7] (score 5, diepte 1) Second the claims about Altra. Tight around the heel, wider toe box, and some cushioning. Has helped my form while running. Not sure it would help with ground feel. But like I think you are saying OP, having good ground feel may be a precursor good form but not a necessity.
[kbeqj6u] (score 5, diepte 0) Have you tried Vibram five fingers?
[kbfmlrh] (score 5, diepte 2) Have you tried different models of the Vibram FF’s? I find the different models vary greatly in comfort and mobility, and protection. For example, the el-x has a very thin and flexible sole, whereas the Vibram V-trek has a stiff and inflexible one
[kbf74bc] (score 5, diepte 0) I’m in the exact same predicament as you are. Narrow heel and wide toes/forefoot. Same issue with the pinky toe always crammed in most barefoot brands. I’m also struggling with the clumsy feel barefoot shoes provide. I feel that I’m unable to achieve proper biomechanics during exercise because of the way these shoes fit. I’m in agreement that something needs to be done about the connection to the foot/body. I want something that’s like a second skin. I wish vibrant five fingers made more toe shapes because it’s far too squared off to work for me, my pinky toe barely reaches its slot. 

Still, they arent suitable for corporate and social environments. And I’m searching for something that will serve this purpose as well as athletics. If you’re able to find a solution, please share! I will do the same if I come across something.
[kbf88sd] (score 5, diepte 0) I use Xero HFS and Vibram Five Fingers and they're great. Never had any issues with either. I'm nearly wearing one of these all the time, I don't wear other shoes.
[kbetj0w] (score 4, diepte 0) I’m loving Freets atm. I have rubbing shoes and dress shoes- all fit great and are not crazy expensive.
[kbfzo0o] (score 3, diepte 1) Yeah Altra are a great middle ground between conventional running shoes and a lot of the good sides of barefoot shoes. Wide toe box and zero drop. So it doesn't end up having negative effects on the function of your feet like normal running shoes.
[kbg0tm5] (score 3, diepte 4) That model seems to have a relatively stiff and inflexible sole, I recommend trying the EL-X or KSO EVO models, they both have the same sole which is (imo) the best, it has the best groundfeel and is very comfortable and mobile. The kso evo is like the el x with laces, if you have a very high arch
[kbf61cw] (score 3, diepte 0) My shoes don't slip around, I guess I'm lucky. I do agree that it still is a big sensation reduction vs barefoot, but it's the best we can do when shoes are required.
[kbfw3c6] (score 3, diepte 0) Vivobarefoot is working on a 3d-printing shoe program, to custom fit feet
[kbg6761] (score 2, diepte 1) I still find flaws in Altra (my opinion obviously)

It can give you too much space, and your foot moves around while hiking or walking. 

Too much cushion (or better said, too soft cushion?). I often prefer more stiffer cushionings than softers.
[kbfhmxb] (score 2, diepte 1) Trail runner here.

I used to  think VFF's were the shit but they constantly get soaking wet so you are kind of forced to wash them or the canvas gets all dry and wrinkly and unresponsive, on top of that if you use it as a daily driver after about 3-4 months I personally   developped intense pains near my pinky toe area that could be felt with every step forcing me to stop running for two weeks. And I also hit a huge ass rock with one of my toes which caused me to lose a fingernail eventually and was extremely painful. And after about 6 months there were huge holes near the big toe area as well so it's not like they are more durable than any other shoe.

 Since then I switched to merell trail glove 5s and I used  the for 6 months without issue until the outsole wore out. Now I bought a fresh pair of Trail Glove 7s and I enjoy them so far, they are  a bit more cushioned then what I'm used to but I have no complaints so far even the toe box is accomodating (of course it does not have as much room as a xero mesa or terraflex and deifinitely not as much as a VFF shoe. 

But VFF are a big nono imo, I think using them too much lead to all kinds of health/inflammation issues in your feet.
[kbg041p] (score 2, diepte 3) to be fair I only ever tried the V-trail 2
[kbesnvc] (score 2, diepte 0) I like having a textured insole to get a bit more feeling when wearing shoes.
[kbg2nva] (score 2, diepte 1 OP) I feel you! I have the same issue with VFF. My pinky toe doesn’t get anywhere near its slot. I’ll lyk if I find a solution!
[kbfkcgj] (score 2, diepte 0) Hot tunas if anyone is reading aren't specifically 'barefoot' shoes they were made for the beach and is basically a rubber sock

And I wear them walking everywhere... I have tried running in them for like 3 weeks straight and I FELT EVERYTHING!!! And I've been adjusting my gait conciously I've come off them and gone back on them and I think your knees and just how you run begins to adjust

I'm running on paved inclines most of the time which also added to the difficulty...

I was just super concious of the knees impact I was feeling.... But I never had any pain or trouble with knee though

You feel the impact or the vibrations in the knee different to when you're pounding tarmac without thinking in trainers... So I'm not sure pain is the right word for describing being super aware of the knees while you run barefoot?

And I've just noticed by being super aware and careful of how I run I'm slower in barefoot footwear.... For example if I wanted to sprint in barefoots I would need a long hard think
[kbg2tsa] (score 2, diepte 1 OP) That would be gold.
[kbfwx3d] (score 2, diepte 0) I see what you mean - my Xero Z Trails force me to splay my toes upward more intensely upon stepping so the bottom of the shoe, which is a centimeter or so lower than my toes, doesn't catch on irregularities of the ground. When I walk barefoot, I don't compensate.

However, there is no "worst of both worlds" for me because the 95% of improvement in mobility, responsiveness, foot strength, proper running form, etc. that I receive highly outweigh that I slightly compensate for shoe function.
[kbgumob] (score 2, diepte 0) I don't wear minimalist shoes to "simulate barefootedness". 

I wear them as a shoe. One that doesn't bother me with extra stupid padding, squished toes, and a good-for-nothing heel. 

That said, I wish the market would take regular shoes and just simply make them flat and wide. Like literally, my asics of old, remove all the layers between the rubber sole and my foot, add toebox space. That would be a great shoe! Same with boots, gimme a set of flat wide redwings. Idk why they aren't doing that. Probably cuz they're trying to "simulate barefoot", rather than just accept that they're a SHOE and do a good job doing that. 

Anyways, maybe give conventional a shot and let us know how it goes...I hate adding and heels so I probs wouldn't go back, but I have been wondering the same thing about applying bf tech to conventional shoes.
[kbjisc3] (score 2, diepte 0) Have you considered changing your feet?
[l0zpf4l] (score 1, diepte 1) I started wearing xero shoes (for daily non-running use and at the gym) in early 2021, and recently wanted to get back into running this past year in standard running shoes. Turns out I now require a 2E. I tried on some old running shoes I had put aside for mowing the lawn and yardwork and they're all a bit too narrow now. I'd like to do the total barefoot thing, but there's just too much broken glass around outside in a big city.
[kbsxroa] (score 1, diepte 5) Other than V-Trail 2.0, the other models are not going to help him on trail. Will be dangerous without the lugs. Even V-Trail 2.0 is not as aggressive as other trail shoe lugs.
[kbgbbxu] (score 1, diepte 1) Where would one find a textured insole
[kbh20n9] (score 1, diepte 2) not sure if there is anything other than naboso
[kbgbblx] (score 1, diepte 2) Have you tried Skinner's yet? Might mold better to your feet as the design is morel sock-like and malleable than anything else.
[kbn2qlf] (score 1, diepte 1) How are your xeros holding up? I’ve had my Prios for two and half years. Probably put a few thousand miles on them, but I’ve had to glue them back together around 30 times. Sure, the soles don’t get holes or anything, but they tear away from the rest of the shoe and I’m always gorilla gluing the damn things back together.
[kbnui9d] (score 1, diepte 2) Mine are about a year and half old and no problems at all. No tears or anything
[kbfadax] (score 1, diepte 0) I’m either wildings or barefoot these days I have a few other pairs (xero, belenka, groundies, earthrunners) for occasional other activities
[kbhjqzb] (score 1, diepte 1) Like old school NBA Chuck Taylors
[kbjk1m1] (score 1, diepte 0) I call them minimalist shoes. Idk, but to actually feel like you're actually barefoot seems like you're being too picky.
[kblksbx] (score 1, diepte 0) I have the same issues. Elastic laces help a lot. I can only wear my HFS with elastic laces. (mr Lacy Flexies)  
I got some Forza Runners and they do seem to be a more snug version of the HFS so maybe look into those (they're also massively discounted right now at like 56 euros in Europe). Other than that Vapor Glove 3 is pretty good at being slim but with a wide toebox. I probably have like 20 pairs of barefoot shoes and I find myself wearing sandals all the time because basically none of them fit properly even though I've been forced to become a sizing expert.
[l9ef59c] (score 1, diepte 0) I have the Hykes Pinnacle and love them, best shoes I have owned and I will never go back to restricted regular shoes.

=== THREAD 2rdc65 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2015-01-05  SCORE: 31  REACTIES: 32
TITEL: Request: Black Slip Resistant Shoes
POST (source_id=post):
You guys may have my solution, here's my problem:

I'm trying to find a quality, comfortable shoe. Needs to be black and slip resistant. I've blown through so many shoes and would like to find one that lasts. Also I am a server so it needs to be somewhat presentable, and I could potentially be on my feet for 8 to 12 hours 4 to 5 days a week.

Thanks for your help. :)

edit: Sorry I just realized I didn't include the bracketed [BIFL Request] in my title. I am a big time lurker/casual comment or two.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cnevrqy] (score 6, diepte 0) I wouldn't call them BIFL but shoesforcrews.com has serious footwear for service industry.
[cnexkko] (score 5, diepte 5 OP) Hey- if something is good quality, I expect to pay quality cash.
[cnew3wc] (score 2, diepte 1 OP) I just looked those up. I like the look of them, how have they held up?
[cnex48w] (score 2, diepte 3 OP) I've got a red wing store near by.  I will definitely have them size me up and try it out.
[cney7nw] (score 2, diepte 0) * Mozo's lasted me 3-4 months
* Crocks lasted a week, only because they were terrible for my knees
* I sent back pairs of Dansko and Klogs because their wide shoes were too narrow (I don't have any input on their quality, but I hear Dansko is a great brand)
* Shoes for Crews were the best slip resistant shoes I've owned, but they only lasted about 6 months each pair

I decided to go with Red Wings (5266), but those were disappointing as well. Not because they didn't last (I've had them for a year), but because they still fit tight. My friend told me after I bought them that Red Wings don't break in, and it seems he was right. Also, they aren't very slip resistant, despite what the salesman told me (the guy was definitely just trying to make a sale, not find the right shoe for my needs). With Shoes for Crews, I could confidently run through the kitchen, whereas I feel like I'd go sliding if I tried to do that with my current pair. I live in a city where customer service is terrible, so I blame my Red Wing experience on that.

But as you can probably tell, my feet are large so finding shoes is a bit more difficult for me. Long story short: Red Wings - Durable, yet not slip resistant; Shoes for Crews - Great slip resistance, but be prepared to by 2 pairs a year.
[cneycws] (score 2, diepte 1 OP) You seem to be in the same boat as me. I've got a little bit of a wider foot as well. I do agree that the slip resistance of the shoes for crews is amazing, and I trust it. I just wish they would last longer. Honestly, I would pay 200 for a pair of shoes for crews that lasted a very long time. But sfc is in it for the short game. 

I would be truly dissatisfied with having poor slip resistance, my confidence on the line is worth more than the duration of my shoe life I suppose. It seems that I may have to do a lot more research.

Edit: Also thanks for your input :)
[cneykfe] (score 2, diepte 2) Red Wing still has a 30 day return policy, you could always just try a pair out. I didn't have the time to order a new pair of shoes at the time and coming in to work with sneakers wasn't an option so I just stuck with them. At the time, I was also looking into Wolverine boots and Timberland's hospitality shoes. Maybe look into those too.
[cneyqgb] (score 2, diepte 3 OP) A quick look at some of the timberland's shoes has shown similar sole patterns like the sfc shoes. I suspect they will provide great slip resistance. Thanks for pointing me in that direction as well. You've been a great help.
[cneytc3] (score 2, diepte 4) No problem. Hopefully you find a great pair of shoes!
[cnf0gf6] (score 2, diepte 0) Danskos are ugly, but worth every penny. 4 years going strong
[cnf16br] (score 2, diepte 0) Late to the party, but my line of work requires OSHA reinforced toes, oil and slip resistant.  I don't do anything crazy but my workplace is, by OSHA rules, an "open warehouse".  Pallet jacks, forklifts, all that.

I have a set of Iron Age boots that I've had for a year.  And while it's not always in my job description they've been subjected to snow, water (1" sometimes), high temps, low temps, kicking random shit with my toes etc.  I'm on my feet 8 hours a day, 5 days a week and during our last health eval they clocked us as averaging 6+ miles a day in walking.  My feet feel great at the end of the day.  The boots pass rather easily as higher end boots when I go out after work (white collar friends, bars with dress codes).

I think they were $110, workplace footed the bill but not too bad.  But with any boot, lace them up tight and your feet will thank you.  Only down bit is with the boots on I'm 6'6" and some of the ceilings in my building are a bit close for comfort.
[cnfd6wk] (score 2, diepte 0) I got [these](http://www.amazon.com/Thorogood-814-4200-Moc-Toe-Boot/dp/B001QJ4I5C/ref=sr_1_1?ie=UTF8&qid=1420486683&sr=8-1&keywords=thorogood+boots+moc+toe) boots for EMT training and they've been great. I also have them in a different color and have held up well for over a year. The black wedge sole isn't as soft as the white wedge sole which is amazing, but it's fine.
[cngzg7a] (score 2, diepte 0) [Red wing shoes](http://www.redwingshoes.com/footwear/filter-Oxford) 

I personally wear the [oxford 133](http://www.redwingshoes.com/red-wing-shoe/133-red-wing-shoes/133-red-wing-mens-oxford-black)

I am a bakery manager that works 10-13 hour days, all on my feet. i put them through hell too. sugar. flour, oil. cake icings and fillings. you name it, its been on my shoes. and my feet dont hurt at the end of the day. 

I do switch out my insoles around every 6 months with the red wing heat treated mold ones. highly recommend, and if you stop in the red wing store they will give you free shoe shines and new shoe laces for life. you cant beat that.


_________________________
my shoe history:

*  crappy bagain walmart shoes lasted me around 3 months
*  shoes for crews (around 50 dollar ones) lasted me around 3-6 months
* dansko which was $130 i remember and didnt last much lonnger than 6 months
* redwing oxford 133.. im almost at 2 years and 2 insole changes.
[cneumnh] (score 1, diepte 0) I went and bought a pair of red wing shoes. I'm not a server anymore but I deliver to restaurants and bars so I needed something oil and slip resistant. Out of all the different shoes and boots I tried these work the best. Super comfortable and very grippy on wet tile/oil stained stairs. They are the Worx brand by Red Wing Shoes. Style# 5511.
[cnewkus] (score 1, diepte 2) Great so far but I have only had them for two months. I looked at Red Wing because of their reputation for making great shoes. Everything seems good so far. The best part has actually been how comfortable they are. I would have loved this shoes back when I was a server.
[cnex9s5] (score 1, diepte 4) Nice. Well just to warn you they are a more expensive company. I paid 100 dollars for mine. But I have been very happy with the quality so far.
[cnexr9q] (score 1, diepte 2) When I was in the grocery business I was on my feet 8 hours a day and went through lots of different shoes before I bought Red Wings.  They were expensive but they lasted a long time, didn't hurt my feet (on the contrary - very comfortable), and they looked nice.  When they did begin to wear out, 
I had them resoled at the
Red Wing store and they were almost as good as new.  The store would also shine them for free back then if you left the shoes with them for a few days - excellent customer service!

My experience was that Red Wings will cost you a little more, but they will permanently solve your work shoe issues.
[cney1ow] (score 1, diepte 3 OP) Right on! I'm glad to hear more positive reviews of them. Is resoling expensive?  I'd be happy with truly having a pair of bifl shoes.
[mx4z5f2] (score 1, diepte 1) How are those 5511's holding up?  I'm in the market for some new shoes
[mx5313s] (score 1, diepte 2) I had to buy a new pair about 4 years in but I was happy with them.
[mx8au5b] (score 1, diepte 3) Oh jeeze, I thought that was 10m old, not 10y!  Thanks for the reply
[mx8cvgn] (score 1, diepte 4) Lol no worries. I got the opportunity to reminisce about a previous life. It was nice.
[n0zjn9t] (score 1, diepte 5) I just happened to go back to serving after 6 odd years in the corporate world.  It's fun, but it's definitely not a forever job.
[cnevaow] (score 1, diepte 0) You're probably not gonna find BIFL shoes but for good value and long lasting Dansko are probably the most common. Both foh and boh use them. For more info check out /r/talesfromyourserver and other restaurant subs. Just as a heads up shoes for crews aren't too common but that's what I have because I like shoes to be pretty tight on my foot and because the store I went to didn't have danskos in stock when I bought them.
[cnew2rv] (score 1, diepte 1 OP) Do they offer mens? I'm not familiar with that brand.

Edit: found them online. I will look into these.
[cnew1ez] (score 1, diepte 1 OP) The last few pairs I've gotten have been through them. The first pair were awesome but the second wore out within a month.
[cnewq9h] (score 1, diepte 2) [They have a 60 day no-ask exchange/return policy.](https://www.shoesforcrews.com/sfc3/index.cfm?changeWebsite=US_en&route=c_customerservice.viewFreeExchanges)
[cnex57c] (score 1, diepte 3 OP) Oh believe me I will be using it this time around. As of now I'm gonna size up at red wing. Maybe I will get a different pair from shoesforcrews as a side burner.
[cnf5bng] (score 1, diepte 2) Cooking for a decade, hands down most of the wear on the shoesforcrews comes from not cleaning them - which probably goes for all shoes. The pairs I cleaned and took care of lasted me ~2 years each, 40+/wk in a kitchen, which of course isn't BIFL, but then again, really busting ass in a kitchen as a from-scratch cook (more dirty work) isn't "normal wear" by any standards, even for gear made for it.

Regardless of which shoes you do get, buy some *gel* insoles. You'd be amazed how much more comfortable you'll be after walking several miles each day. :)
[cnf03x7] (score 1, diepte 0) [These](http://www.newbalance.com/pd/slip-resistant-526/MID526.html)
[cnf60ak] (score 1, diepte 1) Are new balance non slip shoes bifl?
 I too looking for one
[cnf7ryo] (score 1, diepte 2) I've had a pair similar for awhile now and they're very comfortable and durable.
[cnfb7ru] (score 1, diepte 1 OP) Interesting,  thank you!
[cnfb8iv] (score 1, diepte 1 OP) That's a decent amount of time. Thank you!
[cnfdu25] (score 1, diepte 1) #####&#009;

######&#009;

######&#009;

####&#009;

**Thorogood 814-4200 American Heritage 6" Moc Toe Boot, Tobacco, 10 D US** 

    Current $149.20 
       High $164.98 
        Low $124.72 

[Price History Chart](http://i.imgur.com/VxoaadY.png) | [FAQ](http://www.reddit.com/r/PriceZombie/wiki/index)
[cno9bgt] (score 1, diepte 0) Every pair of Birkenstocks I have had lasted 2 years and had to be replaced because of tread.
[cno96lc] (score 0, diepte 1) Shoes for crews sucks. Birkenstock for work shoes. Great.

=== THREAD 18jsnv2 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-12-16  SCORE: 91  REACTIES: 32
TITEL: I've worn these UGG slippers for 7 years and they the best ones I've ever had
POST (source_id=post):
Living in a country with cold winters, having great warm slippers is essential. I wanted to share my experience with slippers that have been a game changer for me. 

I bought them in 2016 and they barely have any wear from the outside. I want to note that they do come with the fur insole glued to the bottom and it does inevitably wear out quite soon (I really don't encourage for anyone to buy slippers where it's not possible to remove and replace the insoles, like Birkenstock Shearling shoes, they wear out fast and you can't do anything about it) but when you remove it, you can pretty much wear them for the whole life. I've had experience with other slippers, usually wool ones and even more expensive ones wear out within a year or two. 


Shoe information:
The name of the model is Tate, similar models are Dakota and Ansley. They cost 110 dollars but I got these from an online second hand store, I encourage you to look for cheaper options as well. The size runs a bit small.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kdmphnc] (score 14, diepte 0) So I'm actually looking for something like this for my wife. She just wants an open back, slip on. Anybody have a good place to start? Lol
[kdpx05z] (score 12, diepte 0) Like many items on this sub, any UGGs you find now won't last nearly as long. My wife had a pair she loved and lasted a  while before going bald. We tried three more pairs before we gave up.
[kdnv49v] (score 8, diepte 0) I have an older pair of these where the liner is removable.  I found a Canadian company that makes shearling insoles and change them out every couple of years.  The exterior looks perfect after a decade.
[kdr2ndm] (score 8, diepte 1) There are two different kinds of UGG's. the ones made in america are much lower quality than the Australian ones.
[kdn25jc] (score 6, diepte 1 OP) It's quite interesting how "basic" is being used as an insult in general. I remember watching a pretty good video about it (by [Shanspeare](https://www.youtube.com/watch?v=a7HYO_yta-c)) a while ago actually. People don't want to seem boring but also if you're too different from others, you can be seen as weird. If it doesn't harm anyone, I don't see anything bad with enjoying things that many people like, and I believe there are good reasons why UGGs are so popular 👍
[kdncauc] (score 4, diepte 1) I do enjoy my Ugg scuff slippers, the sheepskin is very cozy. Could also look at Haflinger or Glerups if boiled wool is more her style!
[kdqv717] (score 4, diepte 1) Yup exactly! I won’t buy another pair from them.
[kdmbzee] (score 3, diepte 0) They look great. In the past I found slippers with rubber/plastic soles make my feet sweat. How are your Uggs for that? I have nice leather ones, but the soles wear out.
[kdmf8sp] (score 3, diepte 1 OP) I don't have issues with sweat with these but I also wear them only when it's cold (from around November to March). Good wool/fur insoles really make a difference and help your feet breathe, maybe it could be that?
[kdnj7v5] (score 3, diepte 0) Agreed. I've got the Ascots and same deal. Great slippers.
[kdnxoff] (score 3, diepte 1 OP) I wish they made them with longevity in mind. I'm sure many people threw them out after the insole has worn out thinking they're done since it's not obviously replaceable, even if the shoe was in great condition. 

I was a bit hesitant about how people would react to this post, maybe it's not made for life if the manufacturer didn't intend for the insoles to be replaced easily since I had to forcefully rip them out myself but I thought that people resole the shoes all the time and it's more expensive and labor intensive.

For sure UGG knows that shearling wears out from the pressure and friction quite fast so it's not like they couldn't foresee this. And I don't think there's any slipper lined with shearling that could last for years and years without replacing the insole.
[kdr7gsr] (score 3, diepte 2) You can buy replaceable, slip in Ugg brand insoles at Nordstrom and their website for $20. Do know They are thicker than the insoles that come in Ugg products and don’t always make broken in guys as comfortable until you wear down the insole some.
[kdprdlj] (score 3, diepte 0) Wow, I have had these same ones for also 7 years! Mine are holding up pretty well too.
[kdqqo9u] (score 3, diepte 0) I have ansley, had them for like 7 or 8 years.  I've tried all of the most expensive ones, they are the best.  I wear them outside sometimes.  They also sell replaceable insoles and I've replaced mind about every other year.  

BIFL for sure.

No other slippers of mine have lasted more than 2 years.
[kdmziit] (score 2, diepte 0) Ugh gets a bad rep sometimes bc it's a "basic white girl brand" but they actually use really good materials responsibly sourced. Idk much about their build quality but you don't usually use premium materials to build a turd
[kdot59c] (score 2, diepte 0) LL Bean makes a great pair as well. You could check those out.
[kdph8z3] (score 2, diepte 1) No. The insole is glued down. OP is saying it’s not obvious that the insole can be replaced because of this, but if you pull them hard enough they will come out of the shoe and you can put a new one in.
[kq4o8gg] (score 2, diepte 3 OP) Well just make a [collage](https://i.imgur.com/KZM1EyW.jpg) and compare the two 😄
[m04n1mn] (score 1, diepte 2) unless you have strange habits 😂😂
[m04mknc] (score 1, diepte 1) just bought a slide-on sheepskin pair from Minnetonka at Marshalls for $24!!
[kdmpvm6] (score 1, diepte 0) https://www.tiktok.com/t/ZT8umuG8G/
[kdmtp0x] (score 1, diepte 0) I'm tired of buying primark slippers every 4 months.  I was looking for something more durable. Do you think if I buy them now, the quality will be the same like 7 years ago?
[kdn0mb7] (score 1, diepte 1 OP) I'm not aware of UGG having worse quality now than before and I see they still have good reviews. It probably depends on the model you get, but look into the ones that have this rubber sole, it doesn't compress with wear like their classic foam outsoles. You can also look for them in eBay, people sometimes sell models that aren't sold before so you may find these exact ones if you're interested in them. Dakota, Ansley, Ascot, Olsen are other models they currently sell (the keyword is "moccasins" for this type of shoe) 😉

Btw, mine were made in China so it's not like it's made in Australia and is a premium model.
[noaercp] (score 1, diepte 2) Found out it’s because Ugg makes a lower quality version  that now is under a differing name.. due to not being sheepskin or real wool.   I’ve had my Ascot slippers for almost 8yrs and only recently having to change out the insoles.   The most worn part is the inner lining that touches the heel/hamstring.   I will take the more expensive ones and the light cleaning all day over having to replace slippers ever 6months lol
[kdmwmvr] (score 1, diepte 0) How do you wash these?
[kdn3npd] (score 1, diepte 1 OP) I wash the outsole with a soapy brush from time to time when it gets dirty. Fur insoles can also be washed separately. And you can also take the insoles out to shake the dirt out of the inside. They don't really need much maintenance. 

Of course, when you first get them and they have the insoles glued on, it's not so simple. I remember vacuuming them to get back some of the fluff and get the dust out. But after some time (maybe after a year or two, I don't really remember), the insoles start stinking, that's when you have to rip them out and use a replacement insole. I wouldn't wash them in the washing machine since suede doesn't like water (these are waterproof but still).
[m04m6z4] (score 1, diepte 2) was gonna ask this!! I've always washed my UGGs/sheepskin shoes in the tub, but I'm curious how others wash them. of course it matters whether you wear them outside tho//how dirty they get
[kdr14os] (score 1, diepte 1) Wait, do they no longer have replaceable insoles!?
[kdr6ng4] (score 1, diepte 2) I think the newer ones are glued and then you have to pry them off when you replace.  The old insoles weren’t glued down.  They fully expected you to replace them every year or so. 

Ugg still sells replacement insoles.
[kdp67gp] (score 1, diepte 0) Original everything? That’s crazy!
[noadp82] (score 1, diepte 2) Koolaburra is the lower quality version. They are labeled koolaburra by Ugg and are the vegan option.  Look just as good but not same quality or last nearly as long.    But to be expected when the foot wear is $45 vs $110-$145
[kdqblw4] (score 1, diepte 0) Are these washable?
[kdqd7o6] (score 1, diepte 1 OP) A answered this question a bit earlier, you'll find it in the comments.

Basically, I wouldn't recommend getting the suede wet but you can wash the outsole and the insole individually
[kdr76ap] (score 1, diepte 0) That’s funny. I’m wearing mine right now that are a year and a half old. They are totally beaten up and I’ve been thinking I need a new pair. I only wear them inside. I guess we all wear things differently. I’m glad they have held up for you and have no doubt they will for others. I’ll def buy another pair as they are very comfortable. 

*I bought mine at Nordstrom Rack for $55. I have multiple racks near me and still see them in their frequently. In case anyone is looking for a cheaper way to purchase! They usually have other uggs too.
[kdr7p1u] (score 1, diepte 0) Nice! I bout my wife a pair of these in green like 8 years ago and our dog half chewed them.. well she wore them up till last year before I got here a new pair and she almost refused to upgrade lol. She loves them.
[kq377bp] (score 1, diepte 0) A little late for this post, but I came to Reddit looking for the difference between the Ansley and Dakota slippers, does anyone know? I’ve had my Ansley slippers for several years and they need replacing badly, which is totally my fault- I’ve worn them outside too many times and the final straw was last week- after I walked outside in the rain I threw them in the dryer, intending for just a few minutes, got distracted and forgot. I love my Uggs ♥️ next time I swear not to wear them in the backyard!
[kq3zkt6] (score 1, diepte 1 OP) By difference, what do you mean? Structurally, they are really similar, same sole, same materials, just Dakota has decorative leather laces and the front is sewn differently
[kq4mdz3] (score 1, diepte 2) Thanks, that's actually all I wanted to know- if there is a difference (because they look exactly the same to me), what is it?
[krvw4zc] (score 1, diepte 3) I just received my Dakota slippers, I want to follow up and comment again in case anyone else is looking for this info- the Dakota seems a bit shorter on the sides and definitely at the heel. The Ansleys felt a bit more well fitted because they were taller on the heel and hugged my foot a bit more. So bummer, I think the Dakotas look nicer, but the ansleys are a bit more comfortable to me.
[nussxqf] (score 1, diepte 1) Hello! I am looking for some slippers, I live with my disabled mom and spend a lot of time doing cleaning around the house and I like to wear slippers when doing household chores vs shoes. I'm looking for some slippers that won't have "slick" soles. I'm pregnant and pretty paranoid about falling down the stairs in my current slippers, so I need some slippers with soles that will really stick me to the ground pretty good if you know what I mean lol. Would the ugg Ansley slippers be a good choice in that case?
[nut1kad] (score 1, diepte 2) Hi- It depends on what your flooring material is. I'm not sure what the soles are made of, but they're really smooth (I wouldn't describe it as slick though). If you have carpeted stairs I'd advise against these slippers. I have hardwood and tile, and I've never felt like I was going to slip. - Maybe just Google "comfortable slippers with rubber soles" 😁
[nut5oe2] (score 1, diepte 3) I do have carpeted stairs! Thanks for the info! 💝 I will look for something else!
[l20o4hn] (score 1, diepte 0) They look super comfy
[lg4lh6q] (score 1, diepte 0) I’m digging it. They look perfect for around the house. Might grab a pair in a couple weeks.
[m495u9m] (score 1, diepte 0) Thank you for noting that it runs small
[m4oatc5] (score 1, diepte 0) I’ve had a similar pair since 2013! They don’t look worn at all. I’m replacing the insoles soon, but that’s it!
[oraazfy] (score 1, diepte 0) have owned multiple paid of the the Ugg Ascot and Halfingers. The Uggs lasted forever. The Halfingers, while nice, tear apart in about 2-3 years. THe Halfingers have a bit more contoured footbed with slight arch support where the Uggs are less so -but- you can put an arch pad under the ugg footbed if you really want to. Personally I'm goign fro Uggs from now on just due to their durability.
[kdq1yc2] (score -1, diepte 1) Even better the Birkenstocks with fur liner as they are resolable. Yet as seen here unless you have strange habits it takes a long time before a resole is needed for indoor slippers.
[kdq1a1i] (score -2, diepte 0) You got the fake uggs. The Austrian brand uses real sheepskin and is UGG since 1974.

=== THREAD jm39vr ===
SUBREDDIT: r/BuyItForLife
DATUM: 2020-11-01  SCORE: 37  REACTIES: 32
TITEL: Looking for Shoes for everyday wear.
POST (source_id=post):
Something with arch support would be great. I've thought about merrell.  I own some Redwing boots, but I'm not sure about their everyday shoes.  Any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gaswtnf] (score 13, diepte 0) I like my Blundstones a lot, you can put in an insert if needed.
[gat80hr] (score 11, diepte 0) The most common answer I see on here about everyday shoes is “If youre gonna wear them every day, there is not such thing as a bifl shoe”
Regardless, I can recommend the longest lasting everyday shoe I’ve experienced. 
I bought my Asics Gel-Lyte V’s the summer of 2017 and have worn them 95% of the days since then. I’m a college student and walked about 2-3 miles everyday 4 days a week just for classes (not including everything else in life that you also wear shoes for). On top of that, I’ve built a deck in the mud with them. I’ve pressured washed with them (they got hit with the a spray that could chip away at concrete multiple times). I have not treated these shoes kindly, but they still hold up to this day. They are very comfortable for my feet and easily slip on. I haven’t untied them in years. They are reaching the end of their life nowadays, but for the $70 I spent on them, the comfort and ease of putting them on, and the **literal** everyday use I’ve put them through, they were well worth the buy. 

TL;DR
There is no such thing as a “bifl everyday shoe”, but my Asics Gel-Lyte V’s saved me from having to worry about buying a shoe for 2-3 years while still getting comfort and everyday use out of them.
[gat7u4a] (score 8, diepte 0) Depends on what you mean by "shoes".

A lot of different kinds of "shoes" are not going to be suitable for everyday wear and BIFL.

In my experience, if you want BIFL footwear, you need to be looking at boots because most shoes (e.g lace-up sneakers) are manufactured in a way such that they are not truly repairable. A good pair quality of boots, on the other hand, can be re-welted and re-soled, pretty much endlessly, that's where you start to enter true BIFL territory.

What's your budget? Is there a certain style of footwear that you are looking for? Climate related needs (i.e snow, ice, rain, mud)?
[gat4u5z] (score 6, diepte 0) What is your "everyday"? Choring, construction, office, deliveries?

Something that can be resoled sounds like a good plan and Redwing is an excellent choice. My dad gave me a pair of Irish Setters he has for 20 years and I had them for another ten. Ariat makes some solid cowboy boots too if that's your jam (it is mine).  

I have a pair of Rossi boots (like Blundstones) that I like, however I am not entirely confident in their durability. Stay away from Danner, their soles are garbage despite being Vibram. Plus their lasts are weird.
[gateki0] (score 6, diepte 2) Not native english speaker. So I'd actually say a skomaker
[gasvy44] (score 5, diepte 0) Keens. 

I wear them everyday at work and I have no foot problems. 

I actually have 5 pair so I can rotate cause my feet sweat bad.
[gatoig3] (score 3, diepte 1) Dansko Shoes. They have arch supports and are quality made. I love them!
[gasy8ee] (score 3, diepte 0) I’ve had good luck with campers, the ones with the bubble soles. I use an insole for support and they last for 2-3 years in pretty heavy rotation. They don’t work with shorts though.
[gasyp5c] (score 3, diepte 0) Saloman shoes. The most comfy shoes ever
[gat7unl] (score 3, diepte 0) I recently just went to a cobbler to get some tailor made shoes. The better the fit, the less wear and tear
[gat87p4] (score 3, diepte 0) Keen seems pretty durable, and I think they have arch support.
[gat8ytj] (score 3, diepte 0) I've had great luck with Adidas sambas. I'm a contractor and I work outside and our work destroys shoes in like 3 months and the sambas last me closer to 18 months or two years
[gatao7i] (score 3, diepte 0) My old pair of Redbacks, Australian made boots lasted me 10 years of near daily use. Not sure if their quality is still the same. 

I also have a pair of Ecco boots that are holding up quite well so far after 2 years of not-daily use. Not sure how they’d last if I wore them every day.
[gasw30g] (score 2, diepte 0) I wear their shoes everyday and average 1.5 miles per day according to my smart watch.

Redwing shoes are great. Although fit a bit narrow, might have to get a size big but so far their people have been great help.
[gatdvdf] (score 2, diepte 1) Resoleable shoes are a thing.
[gatdsx3] (score 2, diepte 1) FYI, you went to a cordwainer, not a cobbler.
[gat9mpl] (score 2, diepte 1) I have found ascics as well last a long time
[gaxyzmk] (score 2, diepte 1) Same but with Nike janoskis, have been wearing them almost everyday since 2017 and they’re still in great condition both aesthetically and functionally wise
[gatalj3] (score 2, diepte 0) Waterproof timberlands. I bought a used pair from value village for 20 dollars 4 years ago and I wear them every day every season (I am a gardener/landscaper in the summers) and an avid hiker. I like them because they are light weight, waterproof, and they go with everything.
[gawmog3] (score 2, diepte 1 OP) To.beelands are boots.  Looking for shoes.
[gatbj1m] (score 2, diepte 0) Dansko clogs have seen me through many years of side gigs in retail and waiting tables.  The most recent pair took 7 full years to bite the dust.
[gb0tghb] (score 2, diepte 0) Red wing is great for everyday. Or crockett and jones if you want something more classic
[gat29ve] (score 1, diepte 0) Loake - mine have lasted for half of forever.  And you can get the re-soled for an extra life.
[gat6etw] (score 1, diepte 0) I don't think shoes will ever be buy it for life because the sole will eventually wear out. With that said, the shoes that I have been re-buying are: sneakers - Adidas Ultraboost and dress-down - Cole Haan Lunargrand Wingtip
[gatcl3f] (score 1, diepte 1) I second keens. They've been my go-to for several years now.
[gata3o1] (score 1, diepte 0) New Balance models built in USA are sturdy and comfy. Recently got some 990s and am loving them.
[gataxaf] (score 1, diepte 1) I've bad mine for 6 years, they are amazing
[gawmjst] (score 1, diepte 1 OP) I asked about shoes. I have boots.
[gaybrgx] (score 1, diepte 0) Doc Martin simple oxfords.
[gaz3wew] (score 1, diepte 0) I’ve been very happy with my Twisted X driving Mocs. Have 3 years on them, and I expect quite a few more. I don’t daily my shoes though due to back issues so I rotate between tennis shoes etc.
[gb4935r] (score 1, diepte 0) Check out a Danish brand called ECCO (they should have a retailer in your country). I used to work at one and they are very comfortable shoes. 
Basically the idea behind eccos is they use good leather and build shoes with good arch support. They use a polyurethane sole (compared to rubber) as it lasts longer. 

Our best seller, which would be a good daily sneaker would be the ECCO Soft 7's. 

Hope this helps.
[gb88jl7] (score 1, diepte 1 OP) I have some Ecco golf shoes. They are super comfortable, and have lasted several years, but they are not worn every day.  I'll take a look at their other shoes.  Thanks!
[gatibe7] (score 0, diepte 0) Can’t believe it hasn’t been recommended. Check out the good year welt subreddit. Having a nice leather boot THAT YOU TAKE CARE OF. Will last 8+ year. If they get damaged at all you can always take them in to get re-soled

