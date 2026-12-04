# Label-batch batch_0220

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
Schrijf het resultaat naar `batch_0220.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 16kz0br, 1mnbetr, 3ih2e2, 3nc4yq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 16kz0br ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2023-09-17  SCORE: 12  REACTIES: 49
TITEL: Marathon after plantar fasciitis
POST (source_id=post):
Hi all, 

Have a marathon in about a month, but I’ve been off running for about a week and a half with what my physio says is plantar fasciitis. It’s feeling better but I still have a little pain when I walk (though not in the PF region anymore, just where the tib longus curves around the bottom of my fibula), and I still don’t feel super stable but that could be just mental. 

I was planning to run a sub 4, now who knows if I can even run… my physio reckons I can but I don’t know. I’m missing a chunk of training, including my last week of full volume before tapering, and possibly also the taper itself.

I’m trying not to be upset and focusing on recovering as much as I can. Does anyone have encouraging or uplifting experience? I’d love to have hope that I can still show up to the start line on race day.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k0z9d1q] (score 19, diepte 0) You should never completely stop unless you can barely walk, keep the training going but step it down on either pace or distance. PF and similar injuries respond well to treatment alongside activity.

If have stopped running completely then see if you can defer the marathon… or just use it as a training run and see if there’s another one you can do in a couple of months. 

I have chronic PF on my left foot and just manage it with massage gun and stretches. If it’s painful I tape it up to give my ankle/arch the support and it settles down over the course of the run.
[k0z83fo] (score 13, diepte 0) You’ve stopped running entirely? Are you doing any exercises to strengthen your plantar and help prevent the pain long term at all? I’ve run through plantar pain for years without any problems besides pain.
[k0zalzt] (score 7, diepte 2) I would look up some videos on KT tape application for PF or post tib(similar injury) support on YouTube. You can buy cheap physio tape instead of KT tape.

If done properly, it should help support your ankle so the tendons are doing less work. 
 My PF pain settles after 5k so I often tear it off once I’ve warmed up a bit.
[k10hjpv] (score 6, diepte 2) higher drop helps blunt the pressure on your calf muscle and achilles tendon and lessen the range of motion needed in your foot. Your PF is possibly a symptom of an already poor range of motion in foot due to a tight calf. I would start doing calf stretches as much as toes stretches.
[k0zq1dq] (score 6, diepte 0) I just did a 20 mile run with (what I would call) moderate-to-severe PF in my right foot, mostly bc I have a marathon in 4 weeks and I’m training for it. A lot of the time it hurts a lot more walking. When running, in my warm-up it hurts, but then by the time I’m at mile 3, 4, 5 it cools down. I used KT tape my last two runs of 10 and 20 miles. It seemed to work well for the 10 miler but not so much today. As I believe with KT tape, it’s sort of a “just try it and see what happens.” What I’ve done with success for my left foot was to just take a steady course of Advil per the packagers recommendation and icing the bottom for 30 mins at least once a day. I think it sort of just went away after I did this. However, make sure that that medication is ok for you to use obviously, as this isn’t medical advice. Just saying what worked for me and what I’m doing.
[k0zo5hs] (score 4, diepte 0) I’ve had it for a couple of months now, and have been going to a physio. Also did a marathon two weeks ago, which was fine in terms of pain but it was more sensitive than usual the day after.

My physio said rest doesn’t really help with PF, so  as long as it’s not too painful, running is fine. Taping can help. Calf raises and dips too (standing on a step with one foot) as well as rolling the affected foot on a massage ball or frozen bottle of water. Mine is still there but mostly manageable
[k12d39m] (score 4, diepte 0) I struggled with PF before Chicago last year, \~5 weeks out. Working with a physio is the best thing that you can do and they will give you sound medical advice about whether you can do the race or not (do not take that advice from strangers on Reddit!!). 

In the last 5 weeks, ran about 50% of the mileage and subbed the rest with cross training on the bike.  Did the exercises my physio gave me. Got custom insoles from a running store. I was okay for the race, but took some time off running and did dedicated physio and strength training for two months after. I haven't seen PF since outside of a minor ache during my peak week. Better to address it sooner than let it get worse.
[k1034jw] (score 3, diepte 2) I’ve been there. Tore my PF. What helped was really strengthening my feet. Took over 18 months to be able to run with my PF pain free. Just be careful.
[k0z9yox] (score 3, diepte 1 OP) Thanks for the information! This helps a great deal. I stopped because I could barely walk, so yeah it got quite bad after a 32km training run. 

If it was any other marathon I’d defer but I’ve raised €1.6k for cancer and lots of family will be there. Using as a training run is a good idea though, just keep my expectations low. 

What taping do you use to support your PF?
[k102rao] (score 3, diepte 0) Have you tried heel inserts? I sometimes get this when training hard and they usually save me.
[k10elk7] (score 3, diepte 0) As long as you are cross-training and you had a good base of training behind you before the injury, you are fine. I had hamstring tendinopathy and didn't run for like 2 weeks before the Chicago Marathon in 2021 and I PRed by 8 minutes. That being said, you should be replacing your runs with cross-training: aqua jogging, elliptical, cycling, whatever works best for you- as long as you keep up the cardio, you should be OK.
[k13oux4] (score 2, diepte 3) How did you approach strengthening your feet - could you guys share some exercises? Struggling PF and other pains in the area..
[k140pf2] (score 2, diepte 4) I bought a fasciitis fighter and use it every day. I think you can find it on Amazon.
[k1re5fk] (score 2, diepte 4) [Here's](https://www.reddit.com/r/FootFunction/comments/1319ecu/general_info_resources_for_understanding/) some foot specific exercises/resources. Stretching has also [been shown](https://pubmed.ncbi.nlm.nih.gov/28985685/) to help.
[k15vfik] (score 2, diepte 3 OP) Tore it?! Jesus! Sounds horrible.
[k15yarp] (score 2, diepte 5 OP) Right! Ugh 🙁 bet that was a long 18 months of recovery!
[k163hsj] (score 2, diepte 7 OP) Oh yeah, I can imagine! I’m already thinking that and it’s been so little time for me. I said a week and a half in my original post but I realised it’s only been 8 days… I can’t even think of how frustrating it would be after 18 months!
[k13p1cn] (score 2, diepte 1) Super useful!
[k0zwuct] (score 2, diepte 1 OP) This helps a huge deal! Thanks so much for sharing… this gives me hope. Good luck in 4 weeks!
[k101n9w] (score 2, diepte 2) Good luck to you as well. Here’s the YouTube vid I used. https://m.youtube.com/watch?si=4Ul5kKj5ZB5GIeYd&v=8jk4Yz4P0AU&feature=youtu.be
[k1040z1] (score 2, diepte 1) I've in a very similar position with a marathon in 3 weeks. I'm at the point where I'm just trying to keep it from progressing. I'll add that I bought one of those splint socks for sleeping and it does seem to help, at least with the first few hobbled steps in the morning.  I'm also taping, rolling on a spikey ball and icing/ibuprofen (but definitely not as consistent as I should be).

I've been almost exclusively wearing sneakers, but I'm starting to wonder if there's any benefit to being barefoot when I can.  What's your experience?
[k10bzy3] (score 2, diepte 0) I had been struggling with PF for months this year and finally went to a podiatrist. He gave me a night splint that I only have to wear 2x a day, 30 min at a time. It has done wonders and I'm mad I waited that long to see him. He also prescribed some steroids and meloxicam which also helped. Plus supportive shoes at all times. Still have some mild pain after longer, faster runs but no where near what it was before the boot and the meds.
[k10j4a9] (score 2, diepte 0) Anecdotal / not a doctor. I used a topical NSAID (Voltaren - OTC now) and reduced mileage but kept running. Also used massage gun daily. What felt like the biggest difference maker was using a golf ball or tennis ball to massage the foot while sitting at my desk - multiple times a day.
[k10llcc] (score 2, diepte 0) Stretch your hamstrings and low back. 

Sitting toe reaches, standing toe reach, downward dog, etc. 

Stretch iliospoas too and abs. Look into deep pressure point / fascia release for ip.
[k10n9y8] (score 2, diepte 1 OP) Thanks for the tips!
[k13oqmu] (score 2, diepte 0) As someone who recently develop a PF AND also during the recovery process started experiencing pains n the lower fibula area, I find this quite useful. Do you find any particular shoes or orthotics helpful?
[k1aenoe] (score 2, diepte 1) The role of the peroneus longus (not tib longus) is to evert the foot and when you have an injury to the foot of any kind there is a natural propensity to hold the foot at 90 degrees to the leg with the foot in a flat position (everted). This is called pain splinting and so the pain there is overuse tendonitis. This is self limiting, ice it don’t massage it. every so often for my patients the overuse pain splinting tendonitis is worse than the initial injury as far as the pain is concerned
[k0za6zv] (score 1, diepte 1 OP) Yes, I stopped entirely. I couldn’t even walk so I figured running was a bad idea. I don’t mind running through pain but this was hardcore, like catch your breath kind of pain. 

Yeah I’m consistently doing 3 different exercises my physio gave me, hopefully they’ll help!
[k15y48j] (score 1, diepte 4) Yeah, I continued to race on it and after my final race I could barely walk. Keep in mind that I was running a 5 mile race at 5 mile race pace.
[k15yinu] (score 1, diepte 6) The envy of seeing other people enjoying themselves out for a jog. I remember thinking I’d do anything to be able to just go for a slow leisurely jog.
[k0zlo08] (score 1, diepte 0) Specially running store manager here 👋🏼 

Go get yourself shoes with a high drop! 8mm absolute lowest,. But 10-12mm preferred. This won’t solve it but it should help from making it worse while you’re training. (Aka NOT Hokas or Altras) 

Insoles also may help. We don’t push them at our shops but with plantar sometimes they can make a huge difference.
[k0zy4iw] (score 1, diepte 1 OP) Thanks for the advice! Do we know why it is that a higher drop helps? Does it decrease the load on the PF?
[k10s47k] (score 1, diepte 3 OP) Unfortunately in my case, according to my physio, is too much motion in my left foot and ankle. It’s almost hypermobile while my other one is just normal. Yay for wonky asymmetrical bodies 😑
[k0zxt90] (score 1, diepte 1 OP) Good to know, thanks for sharing! Yeah mine was too painful even to walk on and the onset was very sudden. I rested it simply because it was just too painful to run with any kind of form. Now it’s calming down I’ll start again. Hopefully i can salvage something of this training block!
[k104hks] (score 1, diepte 3 OP) Thank you! 😃
[k104grx] (score 1, diepte 2) Well, I have high arches so walking barefoot for me makes it soo much worse. I bought some Oofos recovery sandals to wear around the house when I’m home. They’re squeaky, but I think they help. My wife had “the sock” and swore by it but I can’t find it anywhere.
[k10npl5] (score 1, diepte 1 OP) Thank you for the encouragement! I’ve kind of been training for a marathon since February… I had a marathon in May that went great, then went into another training block a month later for this marathon so I think my base is quite solid.
[k1328pm] (score 1, diepte 1 OP) Yeah, my physio has been helpful. He’s super positive about the race and not worried about my PF which helps. And definitely not taking reddit advice, but it’s nice to hear success stories so I don’t lose hope. 

Thanks for sharing your strategy! Lower volume and substituting for cross is great! I have the same strategy for after the race as you, really just cutting back to focus on rehab and strength and conditioning.
[k133tsx] (score 1, diepte 0) Try rolling your feet on a golf ball. That helped my PF a lot
[k13sz93] (score 1, diepte 1 OP) Orthotics and insoles no, for me anyway! I just bought a few pairs of running shoes and ill see how they go! They’re plated though so mightn’t be what you’re after?
[k13vmj2] (score 1, diepte 2) Do you mean with a carbon plate? Is that helpful to the PF?
[k144o9o] (score 1, diepte 3 OP) Carbon, some have nylon. But yeah that’s the idea. I’m not sure whether it’s helpful or not, tbh.
[k13t0b0] (score 1, diepte 1 OP) Taping with KT tape really helps me! And ibuprofen.
[k149br5] (score 1, diepte 0) I've been struggling with plantar fasciitis for over a year. Last year, I stopped marathon training based on the advice of a sports medicine doctor, but even with an extended break from running and some strengthening exercises, it remained an issue when walking around etc. 

Decided to get back into running this season and am running 40 miles weekly (training for a half marathon) with little change in pain. 

It is just something you need to manage. If you push it too hard one day and are quite sore, take a day off. Better to skip a day than make the flare ups much worse. Make sure to continue to weave in strength work (calf raises, intrinsic foot exercises, etc.) at least a few times per week. 

This seems to be working for me. 

After your marathon, I would also suggest decreasing mileage significantly and really investing more time in the strength work, without completely stopping your running. 

I am about 4 - 5 months into this approach and hoping to PB my half marathon time this season!
[k15vxf4] (score 1, diepte 1 OP) Thanks for sharing that experience! I will definitely be taking it easy and focusing on general strength and conditioning afterwards. Still running but working on single leg stuff, balance, stabilisers etc.
[k1ae335] (score 1, diepte 0) The role of the peroneus longus (not tib longus) is to evert the foot and when you have an injury to the foot of any kind there is a natural propensity to hold the foot at 90 degrees to the leg with the foot in a flat position (everted). This is called pain splinting and so the pain there is overuse tendonitis. This is self limiting, ice it don’t massage it. every so often for my patients the overuse pain splinting tendonitis is worse than the initial injury as far as the pain is concerned
[k1anf86] (score 1, diepte 1 OP) Thanks for the advice! Ice the bottom of the tendon where it curves around my ankle bone?
[k1o81da] (score 1, diepte 2) Yes
[k1oga9o] (score 1, diepte 3 OP) Thanks!
[k1tlzyo] (score 1, diepte 0) I have had very good results resolving plantar fasciitis using the exercise protocols described in this article:

https://www.running-physio.com/pf-new-research/

Basically they are heel raises off a step, but with a rolled towel under your toes to engage the windlass effect. All described in the article.

=== THREAD 1mnbetr ===
SUBREDDIT: r/walking
DATUM: 2025-08-11  SCORE: 13  REACTIES: 49
TITEL: Plantar fasciitis - hurts to walk longer than 8k steps a day. What do I do?
POST (source_id=post):
Hi, I am an amateur walker. Started 6 months ago and now addicted to it. But I have plantar fasciitis and cannot do more than 8k steps a day before my ankle hurts, heel hurts.. Any suggestions for how to reduce the pain once I stop walking or any other tips. I am doing some stretches before and after.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n83mtjx] (score 24, diepte 0) Visiting a podiatrist would be the best option
[n83odvv] (score 13, diepte 0) Counter intuitive, use a tennis ball or a massage gun during 10 minutes hurting a lot and then ice, repeat. It is counter intuitive to hurt you to recover opposite to other injuries because you have to break the fivers. Took me some time to understand, also recovering is like in steps not lineal and it takes time like in months.
[n83lxok] (score 12, diepte 0) Freezing a water bottle and using it as a roller can help.
[n83q76m] (score 9, diepte 0) Switch to cycling or elliptical trainer during recovery.
[n83lb49] (score 7, diepte 0) Personally, I bought special shoes for it, with extra wide soles and also special foam for plantar fasciitis. You can look it up online with what suits you, or even better, talk to a podiatrist (who also recommend special shoes for plantar fasciitis).
[n84flf5] (score 5, diepte 0) Walk every other day to rest your feet. I did this and it went away after a month.
[n83nb3g] (score 4, diepte 0) Same issue here. Worked through it by getting new shoes every 3 months (brooks Ghosts were my choice). Hoka makes a good recovery slide that I wear when not walking. Freezing a water bottle and rolling my foot over it at least twice a day for at least two minutes. It’s also my understanding that crepe soled shoes are supposed to help considerably.
[n85ottg] (score 4, diepte 1) Why is this the only comment mentioning anything about strengthening everything? This is the only final solution. Sure insoles and different shoes help, but actually working on your legs is what will make it all better.
[n83wcg3] (score 3, diepte 0) As others have stated see a podiatrist. Also, get shoes with good arch support even for walking around the house. Like, don't go barefoot.
[n83wcm7] (score 3, diepte 0) Insoles for your shoes, calf stretches before and after walks.
[n85avjj] (score 3, diepte 0) Calf raises
[n83pyro] (score 2, diepte 0) You need to be sure you have really good shoes and get orthotics. Our foot Dr recommends super feet green. And new balance 2000. (With new balance the higher the number the better) Also do calf stretches and ice.
[n842lty] (score 2, diepte 1) When I went to the running shoe store for shoes and was fitted, they increased my shoe size by 1.5 sizes! I’d been wearing running/walking shoes that were too small. No wonder my feet hurt.
[n8466jj] (score 2, diepte 1) Yes walking barefoot terrible for planter fasciitis
[n83zmzy] (score 2, diepte 0) I have been battling mine for almost a year now, it flared up after using a bad pair of shoes. Pain wise I highly highly recommend the hoka recovery 3 slides and wear them at all times you’re not in other shoes. Never be barefoot like, keep them next to your bed and put them on to go pee in the middle of the night even lol. It helps so much with the stabbing pain. Other than that custom orthotics probably the way to go. 
I’m in the middle of working on my hips, hamstrings and calves as my podiatrist years ago told me to work from the hips down to help strengthen my legs and get the pressure off my plantar fasciitis but I can’t confirm if that’s helping yet. Goodluck and Godspeed lol
[n83zowq] (score 2, diepte 0) I have to have my feet scarped with metal to break up the scar tissue regularly (IASTM)   Look up the Grayson technique.  Hurts. Bruises badly.  Works well
[n846thi] (score 2, diepte 0) Podiatrist to break up inflammation or give cortisone shot . Then insoles , better shoes, no barefoot walking in house , Oofos slides are great in house , stand on tip toes in shower leaning forward to stretch the injury . Good luck only way I got rid of mine for good was a podiatrist and not walking barefoot
[n848ttm] (score 2, diepte 0) Visit a Podiatrist. My Pod wrote this guide which helped me alot. Daily tracker/rehab program plus lots of education on proper footwear and other modalities as needed. Start with massaging the bottom of your feet with a tennis ball or golf ball. [https://footmedca.etsy.com](https://footmedca.etsy.com)
[n84jkc6] (score 2, diepte 0) Does it hurt in the arch of your foot when you first get out of bed in the morning? That's pretty much the tell tale sign of plantar fasciitis. Go see a podiatrist. You may need new shoes. If you've been using old or unsupportive shoes to walk, that can cause plantar fasciitis. You need shoes with good arch support. Do not walk around barefoot until you recover. Always wear at least special sandals that will support your arches. (Check out Archies, oofos or oka sandals.) Stretches can help, check out some videos online. I've had it before, it sucks, but you can recover.
[n84mof0] (score 2, diepte 0) Arch support insoles. I have them in all my shoes/boots and got supportive flip flops for holidays. They were a game changer for me. I get the cheap £5 ones from Amazon and they're the same as the expensive £50 ones I started with.
For days when I go barefoot for too long a good massage gun over my soles helps the pain and recovery massively. Normally I don't need to use it though.
[n84olze] (score 2, diepte 0) Brooks glycerin + valsole insoles + work up to amounts + rest time to heal, i had same issue i posted about months ago and this fixed it for me
[n8b18vf] (score 2, diepte 0) Hey I also suffered from plantsr fasciitis issue and I could still walk 15k but thats possible if you can roll on to a tennis ball or a steel water bottle everyday in the morning and whenever u can to keep those feet working really works for me I can walk normally now after 2 months
[n83ne50] (score 1, diepte 0) See a podiatrist, I went to one a few years ago and got really good advice and recommended specific shoe insoles that worked really well.
[n83osfp] (score 1, diepte 0) I visited a podiatrist and she made special orthopedic insoles for me
[n88bb14] (score 1, diepte 1) This 100%
[n83s2ov] (score 1, diepte 0) I went to a local shop that specializes in running and walking shoes. World of difference. I was wearing shoes that were too small with no arch support. 

Avg 12k per day.
[n87wjf8] (score 1, diepte 2) Same here! I thought I was a 6.5 nope I’m a 8 🙃
[n83uuxt] (score 1, diepte 0) Rolling the heels (stepping on) Frozen lemons or tennis balls really helped me!
[n83zjd8] (score 1, diepte 0) Water. Salt. 

Bone broth/collagen.
[n84ll8i] (score 1, diepte 1) Are you doing heel drops?
[n87l5vq] (score 1, diepte 2) Yes! Just regular ones on a step at the moment opposed to like weighted machine at my gym.
[n84bnu7] (score 1, diepte 1) I was going to comment something similar, but usually, people downvote this recommendation. I used to have my partner dig in hard and break up the adhesions. He would feel for the little crackly bits and massage really hard to break them up. It hurt really bad, but I no longer have plantar fasciitis.
[od64d66] (score 1, diepte 1) You can try shockwave too!
[n843rhg] (score 1, diepte 0) You need better shoes maybe
[n84e3jr] (score 1, diepte 0) Try NB 1080v14 I walk over 5 miles 5 days a week and never had any pain or discomfort. If you have more of an arch or just in general try NB 860v14. These are my walking partner shoes and she loves them.
[n84hty1] (score 1, diepte 0) Brooks shoes saved me!
[n84i4kv] (score 1, diepte 0) Change your shoes. Try some supportive insoles.
[n84lscb] (score 1, diepte 0) See a podiatrist and get better shoes and rest your feet and google heel drops for plantar fasciitis – this is the best rehab exercise.
[n84mq4u] (score 1, diepte 0) just walk 7,999
[n84o7az] (score 1, diepte 0) I saw a podiatrist who had me wear a weird foot/ankle stretcher (could also use the edge of a stair step to stretch) and I got nice inserts that helped so much!
[od64v9o] (score 1, diepte 1) I started with insoles and brooks glycerin and still got it.  I went from 3000 steps to 10k though and my feet absolutely could not handle it after about a week. Slowly got to the point after two weeks that I had to stop walking completely.  Headed to the podiatrist tomorrow 😑
[n84tglt] (score 1, diepte 0) I have a really bad case of plantar fasciitis. Inserts didn’t help. I walk on average 13 to 20 thousand steps a day. It was affecting my every day life. I splurged on myself last month and grabbed a pair of asics pure gel nimbus-27. It has been so much better walking. Foot still hurts, especially in morning or late at night when I’m relaxing but they made a huge difference for my walks!
[n853mst] (score 1, diepte 0) Wearing shoes inside the house made a huge difference for me!  They don’t have to be special, but not completely flat (think loafer with a 1/4-1/2” “heel”). 

The tennis ball massage then icing it (your foot not the ball) is also helpful.
[n85vqkl] (score 1, diepte 1) Vionic slippers in the house made a huge difference for me!
[n87u07v] (score 1, diepte 0) See a podiatrist….and then consider seeing a second one. My first podiatrist turned out to give me some really bad guidance that made things much worse. So, it’s worth at least researching the advice you get, if not getting a second opinion.
[n87waya] (score 1, diepte 0) Some people like the frozen water bottle, others like using a golf ball. Try both if the first doesn’t help. 

My chiropractor cured my PF
[n88aqr8] (score 1, diepte 0) What ever you do, dont push through the pain if it gets too bad. Not until you see a specialist at least. Don't want to make anything worse if there is a problem.
[n88hhr7] (score 1, diepte 0) I got a calf roller and went to high arch support super padded shoes. Learned how to properly stretch the foot/achilles/calf and plantar fasciitis is gone! The foot rollers didn’t do much for me, nor did any of the braces that keep your foot stretched when you sleep or recline. The calf rollers didn’t was a miracle. Tight muscles and lack of stretching coupled with zero drop shoes with little to no arch support really hurt my feet! Find your fix and keep those miles going. Good luck!
[n88t6vt] (score 1, diepte 0) As others have said, a podiatrist and at-home remedies can help tremendously.  I’ll also add seeing a physical therapist. I had fasciitis years ago that wasn’t going away, so I saw a PT who gave me a tailored foot stretching and strengthening program and it worked 100%
[n892lvg] (score 1, diepte 0) Using a night splint is the only solution I've found.  PF was always the worst in the morning when I woke up, but once I kept my foot stretched at night instead of relaxed, the pain went away.  I tried everything else folks listed below and nothing else solved it.
[n8b1hlu] (score 1, diepte 0) And also wear one inch soft foam shoes or slippers even when u are at home crocs works fine for me at home. Everyday sandals - clarks seems a good investment.
[n8oveto] (score 1, diepte 0) I had that problem...now wear shoes with fairly rigid bottom, wide toe box and arch support...Podiatrist said always wear arch support in all shoes or only buy shoes with support built in.  I never go barefoot and it has gone away...now have fat pad atrophy so now a different pain :(
[n8ownql] (score 1, diepte 0) Toe and foot yoga
[n8pny4n] (score 1, diepte 0) I would suggest daily foot specific strengthening as well. That was a game changer for me. Also take a good look at your footwear and make sure they match to your foot type. If all else fails maybe incorporate orthotics or insoles. I use this plantar fasciitis guide and tracker which really helped me to walk more: [https://footmedca.etsy.com](https://footmedca.etsy.com)
[n8r15fv] (score 1, diepte 0) I purchased a foot massager machine and used it for 3 hours a day for 5 days and it was completely cured.
[obxpqwe] (score 1, diepte 0) Maybe cut back on your steps for now and don't push through the pain too much. Try doing some stretches before and after and wear plantar fasciitis socks for support. After walking, roll your arch with a foam roller, once it feels more manageable, you can slowly build your steps back up.

=== THREAD 3ih2e2 ===
SUBREDDIT: r/Fitness
DATUM: 2015-08-26  SCORE: 141  REACTIES: 49
TITEL: When doing pushups, should my feet touch or have a few inches in between?
POST (source_id=post):
I always incorporate pushups into the end of my workout on upper-body days.  Since I've started, I've always put my feet together.  I make sure to use proper form: keeping a straight back, etc, but I just got to wondering about my feet.  Does it matter which way I put them?  Should there be space in between, or can they touch- or could the be done both ways?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cugb1nt] (score 94, diepte 0) It really doesn't matter.

Check out [this](https://www.youtube.com/watch?v=4dF1DOWzf20) of Antranik for the best pushup video out there.
[cugh79s] (score 30, diepte 2) If you search around he has described why in multiple threads, especially the mega-thread he posted on /r/fitness about it. It isn't in the video but I imagine that's to save time. He is a well respected mod over at /r/bodyweightfitness they might have some more info for you also.
[cugs2yz] (score 23, diepte 4) Because many people just want to know what they should be doing, and not necessarily understand the intricacies as to why.  This video is tailored to them.
[cugcgal] (score 20, diepte 0) The closer together they are, the more stability you have to provide yourself so the harder they are.  However feet together or slightly separated are not a lot of difference.  Crossing your legs lessens the base of support while wide apart widens the base of support as well as reducing the lever arm.  Remember GI Jane's one armed push-ups?
[cugh4eo] (score 15, diepte 1) My problem with this guys videos is he says "don't do this, do this". What he doesn't say is **why** you shouldn't do it one way, or what the advantage is to doing it the way he suggests. 

EDIT: Thanks for the responses!
[cugbb96] (score 15, diepte 0) Either is fine. Just make sure you keep your hands at shoulder level (unless your're doing diff kind of pushups), you look at the floor about 6 inches in front of you, your chin is up, and you go all the way down and back up. 

Good form is integral to pushups and I hate watching people doing them wrong.
[cugiuc0] (score 13, diepte 0) The army's definition of a proper push up:


"... assume the front-leaning rest position by placing your hands where they are comfortable for you. Your feet may be together or up to 12 inches apart. When viewed from the side, your body should form generally a straight line from your shoulders to your ankles.

"... begin the push-up by bending your elbows and lowering your entire body until your upper arms are parallel to the ground. Then, return to the starting position by raising your entire body until your arms extend fully. Your body must remain in a generally straight line and move as a unit for the entire repetition. 

"If you fail to keep your body generally straight, to lower your entire body until the upper arms extend parallel to the ground, or to extend your arms completely, then that repetition will not count.
[cugsx5d] (score 10, diepte 1) No.  Your hands can be pretty much anywhere.   Spread farther out, together like a diamond, under the shoulder, parallel with the head, near the stomach, etc.  All emphasize a slightly different muscle groups harder than each other.

You can be level, you be inclined (easier) or declined (harder).  You can have the feet spread or feet together.

Pretty much the ONLY thing you need to be sure of with pushups is to keep your back straight.
[cugslvs] (score 9, diepte 6) The video is for people who google "how to do a pushup".  If you want to know why you shouldn't do a pushup a certain way, then there are other sources for that information.
[cugip6w] (score 7, diepte 0) The AFPT standard allows for the feet to be up to 12 inches apart.
[cugr6ku] (score 5, diepte 3) How does it save time if I have to search in multiple threads for the answers?
[cugudw4] (score 5, diepte 6) The video is already 6 minutes long. How could that possibly be cut down into two sentences?. You might want it to be more content-heavy, but that's just, like, your opinion, man. It's more than enough for any beginner and that's who its target audience is.
[cuhkrtw] (score 4, diepte 3) Thank you.
[cugkeyc] (score 4, diepte 1) That's really a great video. With the help of the video I found out why I always sticked my elbows out (I had to turn my palms more outside)
[cuh1e24] (score 4, diepte 2) IIRC /u/antranik is also a mod over at /r/yoga. 

Coincidence? I think not!
[cugvzwd] (score 3, diepte 2) http://antranik.org/push-ups/

He explains a lot of it on his blog.
[cuguc0l] (score 2, diepte 2) In the video description there is a link with some of that information
[cugorok] (score 2, diepte 2) Yeah that was the biggest thing I noticed too. And the crazy shoulder activation from leaning forwards.
[cuh0lbj] (score 2, diepte 1) Effectively Chaturanga Dandasana https://en.wikipedia.org/wiki/Chaturanga_Dandasana Every tip in that video is one I've heard many times in yoga :) Good video, no dispute.
[cuhe9a0] (score 2, diepte 2) see: "(unless your're doing diff kind of pushups)"
[cugkgtf] (score 2, diepte 0) In the army you an have your feet up to 1 foot apart.
[cugnh1i] (score 2, diepte 0) Is it good when doing pushups my shoulderblades touch (or almost touch) when i am down?
[cuhmdhl] (score 1, diepte 4) I started my fitness journey on the recommended routine over there and you were a ton of help. Knowing how to retract and protract my scapula helps with my bench a ton also. Extremely useful information!
[cuhn3n1] (score 1, diepte 5) Awesome!
[cuh91kx] (score 1, diepte 2) Really, as long as your arms are in line with your body (for the most part), your glutes are flexed and your upper arms are parallel with the floor when at your lowest position, you'll be doing a proper push-up.

Flexing your glutes is probably the most important part though (outside military physical fitness tests), because it helps keep everything in line and supported in your lower back.
[cuhpnxt] (score 1, diepte 3) It's funny how many ways there are to screw up something as simple as pushups. I did them for years (was not too bad doing them), but I did them wrong for years.
[cul3iy8] (score 1, diepte 3) :) ah ha. that explains it. I really liked antranik's videos.
[cuhkr9m] (score 1, diepte 2) what about the after? https://www.reddit.com/r/bodyweightfitness/comments/3hhmk3/people_of_rbodyweightfitness_what_do_you_look_like/cu7k7jf
[cuhs860] (score 1, diepte 1) Why chin up?  Isn't it generally good form in all lifts to keep the neutral spine position?
[cui06z9] (score 1, diepte 2) Well, I dont mean for you to raise your chin until the back of your head touches your traps. Just enough so that you're able to keep your eyes on the floor 6 inches ahead.
[cugh8p2] (score 1, diepte 0) Slightly apart, just for balance.
[cuh1oqp] (score 1, diepte 1) Similarly for the Air Force PFA.
[cuh49to] (score 1, diepte 1) Until your unit decides they know better than big Army and that's not allowed
[cugor5b] (score 1, diepte 0) I developed a habit of crossing my ankles during pushups from when I had a broken foot. In the end it doesn't matter.
[cugp9i1] (score 1, diepte 0) I don't think it matters, try both ways and stick with the one you prefer, or switch it up whenever you want.
[cugsge8] (score 1, diepte 0) In the army, it was always less than 12 inches apart, but easier to have it more than 6 inches apart.
[cugzak3] (score 1, diepte 0) do whats most comfortable then after you can do a 100 at a time change it up for a better challenge. in military school I got in trouble so much I got good at it. 
I used ammo boxes so that my chest would go below my hands.
also put my feet up on the bunk bed.
the funnest trick was to drop straight down and catch myself without bending my knees from a standing position.
[cuh04mj] (score 1, diepte 0) United States Army says up to 12 inches apart is acceptable.  I think it's cool to change their positions to keep it interesting.
[cuh8c0b] (score 1, diepte 0) Feet further apart involves more core stability. Not a huge amount but something to keep in mind to mix things up.
[cuhqkkn] (score 1, diepte 0) When I do pushups I do one foot on top of the other foot. I never really considered there being a difference
[cuhk8ws] (score 0, diepte 3) coinkydinks, ahoy!
[cuh6sx8] (score 0, diepte 1) I remember this from JROTC in high school.
[cugorsr] (score 0, diepte 0) You can do wide stance or the way you currently do them. I find putting one foot on the other (placing the non supporting foot on your heel) and alternative every set really activates your core because you are forced to balance. The closer your feet are to each other the more muscles used for balance are activated.
[cuhghg0] (score -1, diepte 1) the guy looks like a before photo.
[cuhmevt] (score -1, diepte 3) Looks alright dude. Probably a few pounds less would reveal a lot of definition.
[cugocc9] (score -2, diepte 0) What matters is that you're pushing weight with those arms.  Your feet can be as far apart as you want them to be, and it won't make much difference in terms of how hard your arms are pushing to lift your upper body off of the ground.  Far apart will increase stability which will in turn work whichever muscles keep you stable a bit less, but I suspect the effect would be negligible.
[cughktz] (score -4, diepte 0) Everybody is different. Why don't you do an experiment to see which works best for you? Print up a grid of 10 separate 10 X 10 boxes. Each box represents 100 pushups, for a total of 1000. Fill in a square for every pushup, alternating each box between close feet and wide feet. When you have everything filled in, and have completed 1000 pushups, let us know which style worked best for you :)
[cugv825] (score -5, diepte 0) Your hands should be approximately shoulder width apart.
[cugdkol] (score -18, diepte 0) #fitness

=== THREAD 3nc4yq ===
SUBREDDIT: r/Fitness
DATUM: 2015-10-03  SCORE: 64  REACTIES: 49
TITEL: Working long days on my feet and my legs are getting sore, achy and way over tired. How can I combat this?
POST (source_id=post):
For the last 10 years, I've been on my feet about 10-14 hours a day.  My feet have always hurt, but as of late, my legs have been very sore and achy.  During the day it is getting unbearable.  I've tried stretching and massaging and both give only temporary relief.

I was thinking either strengthening my legs (body weight resistance training) or running (to increase endurance) would solve my sore leg dilemma.  Problem is, my feet hurt so I'd rather not run.  Which option would solve my problem?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cvmoek0] (score 20, diepte 0) Buy the best orthopedic shoes you can afford and start doing squats and yoga stretches for you back, hips and legs, especially hips.

FWIW I was having a lot of pain in my feet for a long time. I finally got rid of ALL my shoes and bought high quality footwear. Within a few months my issues went away. It's been a couple of years now with good shoes and no foot pain issues 

I hope you feel better.
[cvmqydb] (score 19, diepte 0) From someone that works in the operating room and has to stand all day, I would get some compression hose or socks. They improve circulation and can really help with that fatigued, sore, achy leg feeling.
[cvmopuv] (score 9, diepte 2) Try shoes with welted leather soles. I had the same kind of pain and found the memory foam products only made it worse. I'm a guy. I bought redwing heritage series boots, allen edmonds and alden shoes and a real good pair of running shoes (not Nike, they're crap imo) 

The shoes will feel stiff initially but once they break in they form to your foot and give it the support it needs. The shoes are expensive but they last way longer than the less expensive shoes I used to wear and it's an investment in your health.

Also, your probably already doing this but roll a frozen water bottle under your foot for 20 mins  after work each day. It will help too.
[cvmojsz] (score 6, diepte 1 OP) A good call on the shoes.  I'm still looking for a good pair!! I have gotten new, expensive shoes, orthotics, memory foam, and every kind of insoles I could find.  Still nothing has helped substantially.  The pain has been shifting to my inner arches.  Maybe I'll check out some arch support products..
[cvmuym0] (score 5, diepte 4) You could get something with *no* support whatsoever- I'm of the view that many people complaining of foot pain walkiing/ running just have weak feet and arches, strengthening them by running/ walking with no artificial support lets the foot work as intended.

My reccomendation would Merrel trail-gloves.
[cvmukkl] (score 5, diepte 0) Losing weight may help if you are overweight. Ignore this if you are not.
[cvn4o17] (score 4, diepte 3) Can confirm Redwings are the shit. They hurt the first two weeks but now they are great, maybe put orthotics in then.

I also work with grease/degreaser which eats shoes for breakfast but that's guys are hanging tough.

OP go to a work shoe store and get fitted. It's beyond worth it
[cvmrtvs] (score 4, diepte 1) Agreed.  I think your pain may be contributed by blood pooling in your legs - the stagnation can cause histamine release and pain.  Be sure to kick your feet up on breaks to help drain your legs.  Are they discolored or mottled at the end of a shift?
[cvn1k3b] (score 3, diepte 3) Yes on Red Wing boots. Bonus, if you're in the area they have an outlet with great deals on older models.
[cvmp3me] (score 3, diepte 2) If you can get away with boots for your day to day I'd highly suggest investing in a pair of Magnum boots. They design them with uniformed services in mind and make them to British and EU standards for health and safety. I swear to God I've never worn such a comfy boot, it makes trainers feel uncomfortable. I'd suggest the Stealth 8's for their lightweight - I personally wear the CT SZ water proof version but used to own the cheaper meshes version before that. 
            
It took my feet adjusting to my gym trainers as those bad boys have great support and ergonomic fit with memory foam insole and a nice cushioned sole that even has a shaping for driving easier. I actually for while used to workout in my old pair as they were so comfy I didn't want to wear trainers.
[cvmqxr8] (score 3, diepte 0) No matter how strong you are, standing all day is gonna hurt. Proper shoes will help here - the key isn't getting something super soft or cushy or whatever, you want something that supports your foot properly with a solid platform.

This is a complete sidenote, but have you looked into getting one of those anti fatigue mats at your job?

Bodyweight or light weight squats and such may help, make sure you really work on mobility and form here. Running may also help, you could try cycling too if you don't want the impact.
[cvmrevj] (score 3, diepte 0) I decided to search in /r/nursing since I figured they'd know a thing or two about spending time on their feet..

>Compression stockings & running shoes... Prior to using them, my knees, ankles and feet would swell and be painful. Afterwards... Heaven. 

https://www.reddit.com/r/nursing/comments/3g09at/what_shoes_do_you_guys_recommend/

Graduated compression socks are better iirc.

More ideas for footwear:

https://www.reddit.com/r/nursing/search?q=shoes&restrict_sr=on

You might benefit from foam rollers. Just get into this position and sit there: http://www.globalbodyweighttraining.com/wp-content/uploads/2011/03/Foam-Roll-Hamstring.jpg

Maybe even a stick: http://www.sideofsneakers.com/foam-roller-vs-the-stick/
[cvmxh5j] (score 3, diepte 0) My feet used to hurt constantly. I suffered from plantar fasciitis so bad that it took 10 minutes just to get up and moving in the morning. My knees and hips also hurt. I bought more and more expensive shoes, as each doctor I saw told me I needed more arch support. I finally spent $800 on a pair of custom shoes, but nothing helped. In fact the more arch support I added, the worse my feet and knees hurt.

The I tried the Vibram Five Fingers shoes and within days my feet started to feel better. I have been wearing them for about 5 years now. My feet never hurt. I work in a wood shop and stand on concrete for 12 hours a day with no pain in my feet, knees, hips or back.

I wear them for everything, lifting, running, tennis, work, everything. I love them. 

Recently my chiropractor scanned my feet with is foot scanner. He re-scanned them 3 times over the course of 2 months because he could not believe how tall my arch was for a 46 yo male. I credit the Five Fingers. My feet are strong and flexible.
[cvn1la4] (score 2, diepte 4) Go to a running store, they can measure your feet and help find a better shoe for you.
[cvmtffb] (score 2, diepte 4) I also own the Shield 8.0 and they're fantastic but the Shield 8s are my daily wear. They are ridiculously comfy. No one I know who has brought a pair has went back to other brands.
[cvn2kmb] (score 2, diepte 2) So, I also had horrible foot pain all my life. Recently, however, I accidentally stumbled on some of the most comfortable shoes I've ever worn. I can wear them for 8+ hours standing up and my feet don't hurt at all.

It's the Frye Lewis Venetian loafers. They aren't cheap, but they are really well made, extremely comfortable, and look very good.

As for running shoes, any time I need new running shoes I go take a look at the latest reviews on Runner's World's website. They do shoe reviews based on foot and arch shape, running stride, and the purpose of the shoe. I've always been really happy with shoes they suggest for my foot type. Like, right now I have a pair of Saucony Ride 7's that I use for weight lifting then my run right afterwards. Sure they aren't technically the best shoe for weight training since they have more cushioning than you'd want in a shoe for doing squats, but the ability to walk straight out the door from my gym and crank out a couple miles is really nice. I just don't have the discipline to go home and change shoes **then** go back out for a run.
[cvmorkm] (score 2, diepte 0) Go to a Sports Medicine Clinic for an evaluation....

I've just returned to weight training (Periodization...Hypertrophy stage) and am doing the basics...Squat, Bench Press, Bent Forward Row, and Biceps Curl....

The bicycle is my main transportation and tonight I was pleasantly shocked at the strength and ability my legs were showing on the hilly parts of my route....

This after just three weeks of the weights....
[cvmzw9c] (score 2, diepte 2) If you're a male you sound a bit underweight. You may benefit from putting on some muscle mass in your lower body.
[cvmuq5g] (score 2, diepte 0) Proper shoes/boots. Some of my boots are super comfortable for working long days, walking and standing and my feet feel great. But on long days where I do a lot of standing for 10+ hours, they hurt like hell. I believe that there are certain design features that make shoes/boots much better for long hours of standing, that might detract from their walking comfort/weight/cost, but are worth it if you're in pain.
[cvs3uk8] (score 2, diepte 2) It's not exactly made of foam but you can roll your feet with these https://www.tptherapy.com/category/Products_kits. I've been using them for about two years and couldn't possibly go back. Highly recommended.
[cvn0e9i] (score 2, diepte 0) If you're a guy, get your testosterone checked. I was getting to the point where even a few hrs on my feet would result in my legs being exhausted and sore for a day or two. After 6 months on TRT I can be on my feet all day and feel ok (still a little tired, but not too bad). The next day I feel fine, no soreness.
[cvn9zmi] (score 2, diepte 0) Compression socks.
[cvmu56u] (score 1, diepte 3) What are 'really good running shoes' in your opinion? Because i think saying 'nike is crap' is kind of a bs thing to say. For some people nike shoes suck, and adidas will fit them better. Some need the shoe cut of asics, some of puma and so on. 

Nike might not fit you, but they're the best running shoes I've ever had.
[cvn49xi] (score 1, diepte 5) yeah merrels are great.
[cvmt6l5] (score 1, diepte 3) I think you've convinced me to buy a pair. I've been looking to buy a new pair of combat boots but these look really comfy.
[cvmrrxb] (score 1, diepte 2) You should go to and orthopedic clinic and get them to specialize some shoes there. They usually have orthopedic engineers that will make shoes and pick the right materials. Don't trust advice from someone who hasn't actually looked at you feet.
[cvmtqkb] (score 1, diepte 2) Check out Superfeet insoles, they've got awesome arch support and fit most people well. I have to stand and walk all day and I have to have them in my shoes to be comfortable at the end of the day.
[cvmqqx0] (score 1, diepte 0) How much do you weight?
[cvmqubz] (score 1, diepte 1 OP) About 130 lbs and stand 5 foot 11
[cvnhm5w] (score 1, diepte 2) Well, at least problems stemming from being overweight can be safely ruled out.

You are slightly on the underweight side of things (by .4 points) which probably implies low overall muscle mass and maybe some degree of undereating that could negatively impact recovery.
[cvmtm3e] (score 1, diepte 1) Agreed! I can't believe the difference these have made!
[cvng63t] (score 1, diepte 1) Agreed! They're not just for people with varicose veins and venous insufficiency. They were a total game changer for me at work!
[cvmrkp0] (score 1, diepte 0) Surgical stockings to improve blood circulation. They are also sold in the more workout clothes looking compression socks.
[cvms1ep] (score 1, diepte 0) People are mentioning it but you absolutely need better socks. 
I use Smart wool compression socks but whatever works for you

Easily the cheapest option to try first
[cvms64l] (score 1, diepte 0) In addition to everything mentioned already (clinical evaluation, shoes, compression socks, foam rolling etc...) pick one of [these](http://www.amazon.com/gp/product/B000KK2RJC?psc=1&redirect=true&ref_=oh_aui_detailpage_o08_s00) up. Rolling your arches will probably provide some relief. The long standing and arch pain may lead to [plantar fasciitis](https://en.wikipedia.org/wiki/Plantar_fasciitis).
[cvmt5oq] (score 1, diepte 0) Try a pair of hoka shoes. I used them for running but the guy said a lot of nurses have been buying them because they're so comfortable. Also if you have high arches like I do you may need special inserts (usually if it feels like arch of your foot is burning when you get up).
[cvmtsli] (score 1, diepte 0) I used to have the same issue. I work in an OR where I can literally stand for 12-16 hour cases and not sit down at all. My heels used to get sore as well as my calves and knees. I felt like I had just ran all day. I am not a big guy either. Good shoes are a must. But, the best thing I ever did was get a good pair of compression socks. I ordered some off amazon and wear them when I work. I also wash them in the machine and they are fine. I found some black men's ones that look just like dress socks and you could never tell any different. They are simply THE BEST thing I have done for my legs in my profession. I tried one pair and bought a bunch more the first day I ever wore them. 
Edit: A vascular surgeon I work with would write prescriptions for people that wanted them, and insurance would cover some cost of you want to go that route. For me it was just cheaper to buy some online.
[cvmunbf] (score 1, diepte 0) I do 3 different things for my legs. Im in the Army so I work about the same amount of hours. Plus running 10 miles a week on asphalt at 250lbs kinda sucks

1. I use and Inversion table and hang upside down if its a bad day. 

2. Foam roller. Obvious one here worth its cheap price many times over

3. "Natural calm" Magnesium. You can get it off Amazon. I put a tablespoon in a cold waterbottle before bed. 

That and stretching a bit hope this helps
[cvmv18q] (score 1, diepte 1) Srsly, this.

Also, good socks, like Lorpen, can make an amazing difference.
[cvmvav7] (score 1, diepte 0) you can do a lot with jiggling your muscles. you can do it standing by shaking your heels up and down, try to get your butt and lower back wobbling like jello. manually, you can sit on the edge of a chair and use your hands to shake your calf and thighs. experiment with speed and direction, get it to resonate, go big.

gets me through every day...
[cvmvmac] (score 1, diepte 0) You might want to try wearing compression stockings especially if it's your legs that are sore and achy
[cvmw7k7] (score 1, diepte 0) As a watch keeping officer in the merchant navy, I can relate. Foam rollers, good shoes and compression socks work well for me. Stretch when ever you can too. Some light mobility drills, the kind that martial artists do, also help. And it goes without saying, if you are carrying any excessive body fat, lose it. Extra baggage is murder on your joints long term.
[cvn2uas] (score 1, diepte 1) Didn't know you can foam roll your feet. I'm having minor pain in my outter right foot ankle, I wonder how to get rid of that.
[cvzneqx] (score 1, diepte 3) Thank you. Will look one of those for ankles at Amazon.
[cvmya9d] (score 1, diepte 0) Do "yoga for runners" videos before and after work, i.e. pre run and post run. And put one foot up alternating when you stand.
[cvmzgl8] (score 1, diepte 0) Are you mostly standing or are you walking around?
[cvn1lzm] (score 1, diepte 0) I'm 6 foot skinny and on my feet all day, bad circulation the textbook definition.

It has helped to do funny walks where I over exaggerate every little movement, almost like a stretched out lunge with some shaking motions
[cvn1oep] (score 1, diepte 1) Like the dancers at circus d solei ( mobile idk ) they stretch with every little movement to avoid injury
[cvn4b2s] (score 1, diepte 0) Restauranteur here. 14 hours stood up per day gives me sore feet, calves and lower back.

I was reading an Andy McNab book about his time as a security close protection guy and he'd spend long hours stood still. He bought a pair of Church's shoes and his aching feet problem went away after a couple of days.

So I tried cheaper options like police Magnum boots, DMs, soft Austrian boots, and in the end I hoofed out $600 on a pair of churches. 
That solved the problem. I've worn them every working day for 5 years now and they look great and no pains anywhere! As a bonus I don't get hot feet either, so the athletes foot has also gone.
[cvn4oaq] (score 1, diepte 0) at the end of your day lay on your back and tuck your butt and back of your legs up a wall and sit there for 10 minutes. do it on your bed and just feel gravity do most of the work for you. also good foot support is usually a solid plan as well.
[cvndll5] (score 1, diepte 0) I have still been trying to combat this myself as I do about 8 or more hours each day everyday. Definitely get new shoes. Make sure they have some soft inlays contoured to the type of foot you have (high arch, flat etc). If at all possible, when you are able to stand still and not be on the move, try to stay off of hard floors or put down a gel mat to stand on. At the end of the day, get those shoes off ASAP and rub in some pain reliever cream/gel/liquid. Can't remember the name of the stuff my coworker got me, but its the tits.

