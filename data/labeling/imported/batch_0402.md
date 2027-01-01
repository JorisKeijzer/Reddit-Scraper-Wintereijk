# Label-batch batch_0402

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
Schrijf het resultaat naar `batch_0402.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1x3m6a2, 1wtjy0i, cus83k, 2tgqjl, 5fg2xd, 1k2l0xc, 1bdx2qc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1x3m6a2 ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-10-11  SCORE: 15  REACTIES: 31
TITEL: Not a question on work boots, but insoles. I work 60 hours a week on concrete and the arches of my feet hurt all the time. I have thorogood wedge sole boots and high arch support red wing insoles. Is there any other insoles I should use? Something with shock absorbsion I'd assume.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pfco2lp] (score 9, diepte 0) Try Superfeet.  Are the Red Wing insoles super flexible, with lots of slots cut into the section under your arch?
[pfcds9h] (score 5, diepte 0) Go see a foot doctor
[pged3mm] (score 3, diepte 0) Just a thought... Concrete is one of the worst things for our feet and backs. 

And doing 60 hours is a lot... Not right now, but hopefully soon, could you transition to a good job that went destroy your health in a matter of years?
[pfctgwb] (score 2, diepte 0) I like the go see a foot doctor recommendations. 

Past that, I've been really happy with Superfeet insoles for years.
[pfd4riy] (score 2, diepte 0) Superfeet make workboot innersoles with extra cushion, in thick and not so thick.  I use them in a boot that has enough room, they are pretty cushion-y with medium arch support.  

If your issue is insufficient arch support rather than not enough cushion, then I think you should get an orthortic made, since you are already using high arch innersoles.  

Before doing that, though, you might want to try an innersole with *less* arch support.  It is possible that you have flat feet and shouldn’t have high arch innersoles.
[pffb14e] (score 2, diepte 0) I put the Dr Scholls Plantar Fasciitis insoles in my African Rangers. 

*chefs kiss*
[pffvy2h] (score 2, diepte 0) Those are sometimes considered to be some of the most uncomfortable brands in my circle. We all use timberland pro series. Lots of room and very soft soles. I do own a pair of redwings but they are my yard boots that I don't spend 48 hours a week in.
[pfi5bw9] (score 2, diepte 0) This may be a mechanical issue more than boots. Your gait may have many failure points, your arch and knees too. I suggest visiting a foot doctor and have them assess the potential root causes before. I’ve seen it all in the trades, dudes be walking on the side of their boot, the back edge worn off and walking like walton goggins in every western. Check your mechanics first imo
[pgnwtj1] (score 2, diepte 0) Orthodics, there is your solution end of story.
[pffx3k1] (score 1, diepte 1) Definitely Superfeet
[pgd4qip] (score 1, diepte 1) Red wing insoles are made by superfeet
[pfdjl8s] (score 1, diepte 0) I never put insoles in my thorogoods did you try with the ones that come with
[pfdpsbv] (score 1, diepte 0) Go to a podiatrist it is life changing
[pffdfh9] (score 1, diepte 0) My feet hurt when I wore wedge shoes. They seem to slap the floor , try something with a heel
[pffsie9] (score 1, diepte 0) Timberland Anti-Fatigue Technology Footbed. These really worked for my foot. I usually end putting these in all my work/hiking boots.
[pffz4mh] (score 1, diepte 0) Customs
[pfg37zd] (score 1, diepte 0) You might need to see an orthopedic doc or a podiatrist and perhaps get some custom insoles made…but I really like superfeet
[pfga9hv] (score 1, diepte 0) Power Step
[pfgwjyc] (score 1, diepte 0) Fp insoles game changers. They work great for impacts in action sports. I also cant wear shoes without them
[pgnz00b] (score 1, diepte 1) What does a foot doctor do to fix the root of the issue
[pgd7nwe] (score 1, diepte 0) Foot and calve training in the gym. Try to get a special sand filled insole made just for you. 

On your break find a wall suitable for kicking your feet on while you lie on your back. Elevating your feet and legs like this drains all the lactic acid from your legs, all the joint and muscle pain just fades away.
[pgl4euu] (score 1, diepte 0) Do you actually have a high arch? If not that could be the cause of the pain. After having similar pain I went to a running store and had my feet scanned and I have a regular arch. I was recommended walking support inserts and they actually work really well. Of course by the end of a 10-12 hour shift they can be a little uncomfortable but nothing like it was before where I was dancing around because they hurt so badly.
[pgu4dbi] (score 1, diepte 0) 60 hours on concrete will destroy anyone's feet, that's brutal. One thing that gets missed in the insole chat — sock thickness changes how an insole fits and feels. I went from thin cotton socks to thick cushioned merinos and my aftermarket insoles suddenly felt two sizes too small. If you're trying new insoles, test them with the socks you'll actually wear. And on those long weeks, moisture is the silent killer — sweaty feet in boots all day = soft skin = blisters on top of the arch pain. Change socks mid-shift if you can, makes a bigger difference than you'd think. But honestly, if the arch pain's constant, a podiatrist beats any off-the-shelf insole.
[ph58e9v] (score 1, diepte 0) Chiropractor visit before you back goes out. And stretch before work too that helps.
[ph97krw] (score 1, diepte 0) If you have any medical coverage I’d see a foot doctor. Podiatrist is the term. I got orthotics made 16 years ago as doc said “ you have flat feet and low arch support” so you need help. As you age you’ll need surgery. Thanks genetics. 😔 they have helped me and I work on concrete or steel decks. Worth the money spent. Will help other related ailments due to your feet being out of whack for your body.
[pha725x] (score 1, diepte 1) This is the only answer.
[phc6utp] (score 1, diepte 0) Change them every few months and rotate between 2-3 pairs of different style boots throughout the week tbh
[phgfhu7] (score 1, diepte 0) I swear by SOLE insoles. I buy another pair whenever I buy new boots.   I’ve tried super feet and these are so much better.
[phhec62] (score 1, diepte 0) Podiatrist-  I worked on barges and went through the same deal- changed boots almost every 5-6 months- ended up at the good feet store- orthotics did the trick
[pfcduc8] (score 0, diepte 0) 10 second insoles
3020
[pfchyhs] (score 0, diepte 0) A brand called sole. The blue ones specifically are fantastic and will give you the support you need
[pfd5z2m] (score 0, diepte 0) I got high arched feet that use to hurt bad. Started buying the dr scholls heavy man insoles. They're like 18$ and I put a brand new pair in every 2 months.

=== THREAD 1wtjy0i ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-09-29  SCORE: 3  REACTIES: 31
TITEL: How do I get out of pick? My feet can't handle it
POST (source_id=post):
How do I get out of Pick? My feet are getting destroyed 😭

I started at Amazon last week and I’m currently in Pick. I honestly don’t think I can keep standing in one spot for 10 hours every shift. I’m usually fine for the first 7-8 hours, but by the last hour or two my feet are absolutely killing me and I can barely move.

It’s even worse when I’m dealing with the heavy stuff on the bottom shelves. I’m constantly squatting/kneeling/bending down to grab those items, and I already have a previous knee and shoulder injury that’s starting to get aggravated.

What’s weird is that my feet hurt WAY less when I’m able to actually walk around and move instead of standing in the same spot all night. I’ve already got decent shoes and ordered insoles through Zappos, although I screwed up and forgot to order half a size up. 😂

The monotonous part of Pick is getting to me too. I’ve done really well with jobs where I’m moving around throughout the shift, but standing in basically the same spot for 10 hours is rough.

I already put in for transfers, but they were denied, which I’m assuming is probably because I’m still so new.

For people who have been at Amazon longer, what’s the realistic way to get moved out of Pick? Is it basically just waiting until I have enough tenure to transfer, talking to my manager/HR, trying to get trained in another path, or is there something else I should be doing?

I’d really like to get somewhere where I can move around more during the shift.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pcvndy3] (score 11, diepte 0) Compression socks and shifting one leg alternatively on a step to elevate pressure
[pcv0eed] (score 7, diepte 0) Ask to tote run if you wanna move around more, but that’ll make your feet hurt too, probably more than picking, the best thing is get the recommended insoles from Zappos and just wait til you get accustomed to the standing. Most jobs I’ve seen at Amazon in my 3 years hear are all kinda the same where you stand  at your station so moving out of pick won’t change much.
[pcw96r9] (score 5, diepte 0) It's not weird for your feet not to hurt when you walk-- the moving helps circulation so they hurt less. You should do cardio like running and walking to better help when you stand. Additionally doing calves raises helps your feet circulation as your calves are the ones that help pump blood back up. It's considered your "2nd heart".
[pcuyl6x] (score 3, diepte 0) Get some insoles I work at an sc and when I have to work ar or pick I feel the same thing
[pcwldo3] (score 3, diepte 2) My feet used to hurt when working until I changed my socks. Nothing but Darn Tough socks now and my feet are tired at the end of the day, but not sore.
[pcvk2m3] (score 3, diepte 0) Come to a traditional FC where you walk 26 miles per shift picking 😂 id kill to stand in once place all night.
[pcvky2t] (score 3, diepte 1 OP) I used to be a mail carrier lol, I'd much rather walk 15-20 miles a shift than stand in one place all night. I get extremely bored even if I'm able to listen to music & shit.
[pcuzih1] (score 2, diepte 0) Medical accommodation, maybe see a podiatrist
[pd5bc81] (score 2, diepte 3) Shoes are the most annoying thing because every brand is different even with the same size , even the different lines in the same brand are different. I've been through 4 different types of shoes, some the same brand, and for no noticeable reason only one pair is actually comfortable to work in all day.
[pcvzdzl] (score 2, diepte 0) It gets easier after about 3 weeks, the first 1-2 weeks sucks until your body gets used to it.
[pcwdhhj] (score 2, diepte 0) You don't instantly know how to ride a bike. You literally just started. Your body is getting used to it.
[pcut90y] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[pd2lqzd] (score 1, diepte 1) ![gif](giphy|9Cql6PjTWIDtIFjkV6)
[pd70638] (score 1, diepte 1) Don’t be telling people to get a medical accommodation one week in. That’s the problem with amazon now, too many on an accommodations and we have to do the work the won’t do. Ridiculous. Get another job.
[pd7huxf] (score 1, diepte 2) Why not?? If it’s an option and you are evaluated to need something then they as an extremely wealthy company can provide it, I don’t know what you mean by “doing the work they won’t do.” Maybe you should get one and stop having pride.
[pcv33rz] (score 1, diepte 1 OP) I got the t100 insoles, they helped but it's rough. Probably need to size up my shoes
[pcv7yk7] (score 1, diepte 2) A lot of peeps recommend upsizing shoes, but like , I feel like that extra inch would make me clumsier in indirect roles. What I very much would recommend is picking up your shoes in a wide. Give you extra room on the pivots, AND more importantly give you some play so the toe cap isn't clipping your big&pinky toes. 

And if I could make a shoe rec, the rebook flexweaves w/the float ride or float right soles. Theyre super soft, with a pair of scholls running insoles I make it through the 17-20 miles a night indirecting no probs. Had to pick something else this year as zappos hasn't had 13ws in all year without that particular sole, I feel every mile on the concrete. 

You will also condition to this, 2nd week is the hardest, that last day of the second week is a newbie Flexible time killer for sure. It's gonna be rough for the whole first month then start getting better.

Welcome to the madhouse, good luck 🤙
[pcv8wfr] (score 1, diepte 2) Part of why people's feet hurt when standing for 10 hours is because blood begins to pool in their feet. 

Going to the gym and lifting weights will help by increasing your heart's ability to keep your circulation going.
[pcwhj3o] (score 1, diepte 2) Those free insoles Amazon gives are terrible. Invest in something better. It doesn't cost much and your feet will be much better.
[pcvnf5v] (score 1, diepte 2) I agree with you 100% 

I used to do 20 miles a shift 6 days at my other job and it's better than standing all day with your whole weight on your legs...
[pd5budd] (score 1, diepte 2) If you gotta stand just keep your feet moving. The pain is mostly a blood flow thing, it's why walking around feels better. Make a habit of wriggling your toes and shifting your feet around. It makes a difference.
[pcwkdar] (score 1, diepte 0) Try Ship Dock instead. It's not as bad as you may think. 

You also can do simple tasks like moving around the carts (similar to tote running).
[pcwkzht] (score 1, diepte 0) You have those 5 weeks of learning curve for a reason. Push out your totes and then take a 5-10 minute stretch break. 
The protalus insoles are fine and last 4-6 months. After that I usually buy red wing until the next free pair drops. Dickies has a phenomenal smart wool sock. All in motion are decent, but their QC is all over the place.
Don't just stand there. Put on some music and groove a little bit. Makes the job a little more tolerable. 
Tote Run 4 periods a week for some variety along with VNA. If you demonstrate 85% reliability, productivity, and quality most leadership will let you do whatever as long as they aren't terrible or cliquey.
[pcyhvhk] (score 1, diepte 0) Its those god awful mats,  
Terrible for your joints.
[pcz06dr] (score 1, diepte 0) It gets better after about a month. There isn’t a job where you get to sit unless you get accommodation
[pczz075] (score 1, diepte 0) Get better shoes. Sneakers won't cut it
[pd0klg5] (score 1, diepte 0) I’m a girl, and currently in pick. It’s my first time working on Amazon, so I don’t know much. But what would be the best option for me to transfer?
[pd2kn3v] (score 1, diepte 1) see if it’s for uu first. personally, i relate HEAVY to this post. i’ve just been liking every comment 😂
[pd70d08] (score 1, diepte 1) Feet hurting is a work related injury? Seriously?
[pd2mahs] (score 1, diepte 0) dude, i’ve done 9-10 shifts ZERO problem all because i can move around. but a simple 6 hour shift at amazon feels like hell. around hour 3 i start feeling sleepy, my knees heavy, the bottom of my feet hurt EVEN with the EE wide shoes and these soles i got. idk how people do it
[pd6zved] (score 1, diepte 0) Amazon isn’t for everyone. Been here 13 years and they come and go. Find another job, it only gets harder for peak.
[pd8joxy] (score 1, diepte 0) What’s this standing in 1 spot you speak of? At my FC we have the grocery carts and walk 20k plus steps a night over 3 floors.
[pe728r9] (score 1, diepte 1 OP) We're a robotics FC
[pcv8qsq] (score 0, diepte 3 OP) I got the rebook sublite cushion, they're pretty comfy but I do notice when my feet start hurting I do notice the pinching on my toes like you mentioned. I still have my work boots from when I was doing concrete & such so I might give those a try tonight there a little heavy and bulky but they have a lot more room and I'm able to wear some thicker socks for a little more cushion as well.
[pcvbvhp] (score 0, diepte 4) I've tried two other pairs of Reeboks and they are not made equally. One pair of 13 wides I didn't catch wasn't wide enough until I found my pinky toe nail in my sock after shift. No gore so im assuming the trauma killed it before it let go. Also forgot highly recommend the high top version, not only for the ankle support, but that higher back has saved me from loosing chucks of skin from a wonky pallet jack more times than I can count.
[pd26mu9] (score 0, diepte 0) I would just recommend- record it with safety. If it becomes worse, you need it logged that it's a work related injury. Also, talk to your manager. If they need be, they can potentially refer you to dls but document everything and take care of yourself. 
Are you wearing trainers, or work shoes? Some sites have different requirements so I'm just checking
[pd711cq] (score 0, diepte 2) If work aggravates it, and potentially could be avoided- I would say so. But also, most people don't log injuries as work related and then when they get worse, amazon says they're not liable. Just asked ai and it said this- should you say your feet are hurting as a work related injury in the early stages
        Yes, you should report early foot pain or discomfort to your employer immediately, as waiting makes it harder to prove the condition is work-related. But also, I think I saw similar advice on here before
[pcuutq3] (score -4, diepte 0) ![gif](giphy|xUPGcx4qh3aEPkMc1O)

=== THREAD cus83k ===
SUBREDDIT: r/army
DATUM: 2019-08-24  SCORE: 0  REACTIES: 31
TITEL: Is it easier to do sit-ups on a PT test when you’re battle is holding your feet or when your ankles are being held?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[exy44un] (score 67, diepte 0) I prefer the gender neutral term warrior companion
[exya81k] (score 65, diepte 0) Ankles. And ew to the utilization of "battle".
[exy9x7x] (score 47, diepte 0) Are those the only 2 options? In the cavalry we hold something else, and the goal is to finish before 2 minutes. I always get the highest score.
[exybvyl] (score 31, diepte 0) What the fuck is a battle?
[exygrzd] (score 30, diepte 1) Skirmish slut
[exya31b] (score 30, diepte 0) Staaaaahhhppp with the “battle” idiocy you fucking boot.
[exyerqd] (score 23, diepte 0) doesnt matter as long as my battle is thicc
[exz662p] (score 20, diepte 1) In the cav, you hold your own ankles
[exyjaot] (score 16, diepte 2) Combat companion

Firefight friend
[exyt7pa] (score 16, diepte 0) >you're battle

who the fuck let the RSP boot post on here?
[exz5wsd] (score 15, diepte 1) And to the "you are battle".
[exz0cze] (score 15, diepte 0) "ANOTHER PERSON WILL HOLD YOUR ANKLES WITH THE HANDS ONLY. NO OTHER METHOD OF BRACING OR HOLDING THE FEET IS AUTHORIZED. THE HEEL IS THE ONLY PART OF YOUR FOOT THAT MUST STAY IN CONTACT WITH THE GROUND."

Edit: view [FM 7-22](https://www.google.com/url?sa=t&source=web&rct=j&url=https://armypubs.army.mil/epubs/DR_pubs/DR_a/pdf/web/ARN7938_FM%25207-22%2520INC%2520C1%2520Final.pdf&ved=2ahUKEwjy7YPd5JvkAhXss1kKHQRfAtwQFjAAegQIAxAB&usg=AOvVaw2rTQyUZ6IVW2EaSLvkX-JQ). Go to appendix A page A-8.
[exympcm] (score 14, diepte 3) Contact Compadre
[ey0vdtt] (score 13, diepte 1) A sustained fight between large organized armed forces.
[exzv22r] (score 10, diepte 2) Handgun hermano
[exy1xbp] (score 7, diepte 0) Personal preference really. I prefer ankles, some prefer feet
[exy6ifi] (score 7, diepte 0) As I understand it, not only are ankles the better hold, they are also the only authorized position.
[exyzkb0] (score 6, diepte 4) Wingperson
[ey02zhj] (score 6, diepte 2) is that why the army made the bend and reach?
[exyy5wa] (score 3, diepte 0) Holding down the ankles is the only authorized position to brace someone down during the sit-up event. Also its better, holding down the feet will make you exert more energy from your thighs and hamstrings to make you tired on the run.
[exyavt6] (score 2, diepte 0) Ankles, and the person doing sit-ups keeps heels only on the ground and keep toes up at about a 45 degree angle. Most people who do it this way will get a few more reps out and find it a bit easier.
[exycn0s] (score 2, diepte 0) My experience: ankles.
[exz835w] (score 2, diepte 0) "Battle booty"

ftfy
[ey059bq] (score 2, diepte 1) > take a pause for breath

smh
[ey0gfwp] (score 2, diepte 2) I mean 60% of dudes I hold feet for pause at some point.
[ey0u9f8] (score 2, diepte 0) Ankles all the way
[exy3rbo] (score 1, diepte 0) Ankles for me.
[exz8l9x] (score 1, diepte 0) battle lol stop
[exzjbnt] (score 1, diepte 0) Have them switch between holding the two whenever you take a pause for breath. Forces you to use your hip flexors, or core, alternatively to whatever you normally do.
[ey047ke] (score 1, diepte 0) It should be the ankles.

=== THREAD 2tgqjl ===
SUBREDDIT: r/running
DATUM: 2015-01-24  SCORE: 2  REACTIES: 31
TITEL: Does anyone else's feet constantly look like this?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cnyw9zz] (score 8, diepte 0) Nope! Shoes too tight maybe?
[cnyxb5d] (score 6, diepte 0) Go synthetic or wool! I don't wear cotton at all anymore! Go to your local running store and show them and they will solve all your problems!
[cnywza1] (score 3, diepte 2) I would really consider getting a new pair of shoes. That looks painful.
[cnywj3d] (score 2, diepte 2) maybe look up how to tie running shoes and find one that is loose on the toes ?
[cnz57gw] (score 2, diepte 3 OP) Pretty sure I want that link to stay blue
[cnywcdo] (score 2, diepte 0) Try looser shoes?
[cnywfje] (score 2, diepte 0) I only run road races from 5k to marathon - my feet never looked like that. If you run mud runs or anything with wet feet that may lead to this.
I'd suggest getting a nice pair of shoes that you get fitted for at a specialty running store. It's worth the $$.
[cnywjap] (score 2, diepte 0) If your shoe size is right, try padded Merino wool socks. My blisters went away once I switched over from cotton. I got blisters (when hiking) because hot feet in damp cotton socks rubbing against slightly loose boots = bad blisters. My running shoes are more snug and ventilated but I still go with wool socks now anytime I expect to sweat a lot.
[cnywm03] (score 2, diepte 1 OP) Really! I'm in the military so I've used wool socks for my boots but I'd never heard of it for running. Do they make wool socks specifically for running, or does it matter?
[cnywl5q] (score 2, diepte 0) Have you been using the same shoes since you started running? I've been running for a long time and I've never had that happen.
[cnywxk0] (score 2, diepte 1 OP) I've been in these shoes for a little over two years now. The blood blisters started...man. I think it's been at least six or seven months.
[cnyw4g3] (score 1, diepte 0 OP) Sorry for the nasty picture, but seriously ever since I started running my foot has always looked like that. Its been months since I haven't had a blood blister. Is there something I can do to not get them all the time?

edit: for more info, I wear Brooks Glycerin and I tend to run 3-5 miles at a time. Nothing major.
[cnywbkn] (score 1, diepte 1 OP) If they are, I don't notice it. My shoes fit comfortably on my feet; it's only on the left foot, though. My right foot has never had a blood blister.
[cnyx9p3] (score 1, diepte 2) People often have feet of two different sizes. Also, I often end up behind runners who have wildly asymmetrical strides.
[cnz7lxi] (score 1, diepte 4) yup
[cnywrye] (score 1, diepte 2) oh yes they do! i suggest heading to nashbar.com for cheap stuff on sale

I do fine in cotton though so I'm not sure what the deal is.  I think this is a shoe fit problem.  Start with some moleskin to see if it clears up then go with vaseline.  Have a shoe fit person at a decent store have a look at your shoes or an old pair you don't mind cutting up to expose the wear in that spot.
[cnywtbd] (score 1, diepte 2) Don't know, I just decided to run in the socks I bought for hiking. I'm sure there are runnning specific ones (google seems to confirm). It just feels great to me with the padding.
[cnyx1m3] (score 1, diepte 3 OP) It actually isn't, weirdly enough. I don't feel it at all when I'm running. But I figured, y'know, it's probably not something I want to keep having for an extended period of time. I want to wear flip-flops in public come summer time.
[cnzm94s] (score 1, diepte 2) You've been running in the same shoes for *two years*? Holy shit! Even at only 15 miles a week that's 1500 miles on the shoes. You shouldn't even go a third of that in one pair. No wonder your foot looks like that. I'm surprised you aren't having problems with your joints too. 

New shoes are a must. Get rid of the cotton socks, too. Wear Feetures or another synthetic, wicking, running-specific sock. Find your local specialty running store and talk to the staff.
[cnywxsa] (score 1, diepte 0) This just started happening to me about 2 weeks ago! 

Started on my left arch and once the blood blister happened and kind of hardened up, it felt better. Now my right arch is getting one - ouch. 

I've been wearing the same shoes for about 5 months, so no change there. Pretty much the same socks too - Asics seamless running socks. No idea what is causing it to happen all of a sudden, but I feel ya.
[cnyx03m] (score 1, diepte 1 OP) It's maddening. It doesn't hurt, actually, unless I'm walking around in boots a lot, but I can't even look at my feet anymore. I wear socks all the time just so I don't have to look at them.
[cnyx26z] (score 1, diepte 2) Totally with you. I have upped my mileage over the past few weeks, but I don't think my stride has changed at all to cause any new rubbing or anything. Weird!
[cnyxax7] (score 1, diepte 0) Used to, until I 1) found the right shoes, 2) found the right socks, and 3) fixed my gait problems.
[cnyzwba] (score 1, diepte 0) I got this after i got a pair of the adidas boost shoes. I switched to a different type of shoe and it went away.  

I think they were a bit to narrow and the harder plastic part that the laces go through didnt have much give to it. The shoes felt fine at first but once ild ild get to about mile 5 i would feel it starting.
[cnz0qng] (score 1, diepte 0) Hell, mine look like that after a day of work D: They eventually form calluses and quit bruising as much. The tops of my feet, along the veins tend to fuck up easily.
[cnz0v1v] (score 1, diepte 1 OP) My foot has literally looked like this for months. As soon as the blood blister(s) heal, another one pops right back up as soon as I go for a run.
[cnz1b8g] (score 1, diepte 0) This book is really helpful:  [Fixing Your Feet](http://www.amazon.com/Fixing-Your-Feet-Prevention-Treatments-ebook/dp/B004K6MDZU)
[cnz1r9u] (score 1, diepte 0) My bet is it's the socks.

How high is your weekly mileage?
[cnz1ref] (score 1, diepte 0) I've been running for four months, over 50 k a month. I have never had so much as a blister.
[cnz2vn9] (score 1, diepte 0) Something is not right with your shoes and socks. Egad, that looks painful. Get some decent running socks. Take those shoes along with you to the running store so that the people there can help you avoid this in your next pair.
[cnz4go6] (score 1, diepte 0) Constantly? No. 

Although I did get a [5-layered blister](http://imgur.com/yskEpCJ) recently when I ran 20+ miles on 2 consecutive days atop leg day.

I'd guess you're running in the wrong shoes.

=== THREAD 5fg2xd ===
SUBREDDIT: r/running
DATUM: 2016-11-29  SCORE: 10  REACTIES: 31
TITEL: Painful new shoes - What is happening?
POST (source_id=post):
I am fairly new to running (started last year and have completed two half marathons), and decided it was time to get a new pair of shoes. I went to a very popular and highly regarded running shoe store in San Francisco to get fitted for a new pair. The sales person did some of the usual stuff in checking out my feet and seemed very knowledgeable. He knew I was getting numbness in my toes during long runs before I even told him. 


He put me in a shoe that seemed okay at the time but also added metatarsal pads and additional arch support he said I needed (I overpronate and am flat footed so I didn't think anything of the additional support). In testing out the shoe in the store, I told him it felt narrow and that my current pair of shoes has a lot of room for me to move in the toe box. He said that was bad and I should have a shoe that hugs my foot. He said I needed a narrow width though I've never bought a narrow shoe in my life. Okay. He's the expert.


I took them out for the first time today and had to stop after the first mile. My feet were in so much pain. I loosened up the laces which seemed to help but still didn't feel great. When I got home and took off my sock, I could see redness on the inner and outer parts of my foot below my toes. But again maybe it's because the laces were too tight and I need to break them in... I'm unsure now.


What's your experience with running shoe fit? Should your shoe hug your foot (but of course be of good length) or do you leave some room width-wise in your shoes?


Has anyone tried metatarsal pads and had this experience (maybe my feet are just getting used to it)?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dajyvc8] (score 25, diepte 0) First of all, take the shoes back and get a refund.

Second, never get a pair of shoes you are not comfortable in.

Thirdly, it is my personal experience that my feet swell when I run so I get a 1/2 size longer and wider. 

If all else fails, see a podiatrist and get their opinion.

Good luck and happy running!
[dak0tdo] (score 18, diepte 2) No you're not screwed on the refund. I got a refund on a shoe I ran 50 miles on. They are wrongly fitted and you didn't even go more than a mile as you said. Go back to the store and tell them the story. If they give you a problem get the manager. This is crap and it sounds like the guy thought he knew more than he did. Listen to your gut when trying on shoes. Even with one year experience you know your body.
[dajz2my] (score 14, diepte 0) Return them along with everything else he sold you. Unless an orthopedist or physio tells you that you need things like special insoles or metatarsal pads, a shoe store salesperson is just upselling you on stuff.

Feet swell while running. If it felt narrow in the store, he should have immediately suggested a different pair of shoes. A properly fitted shoe does not need to be broken in. If you have redness/blisters/etc, it's not the right shoe for you.
[dakjke5] (score 12, diepte 2) Reputable running stores will take back shoes that don't work for you.  That's part of why you pay the premium to shop at a quality local running store.
[dajzp3h] (score 5, diepte 1 OP) Thank you! I think since I've ran in them, I'm screwed on the refund but at least now I know!
[daklxsg] (score 5, diepte 2) Yes, if this is indeed a reputable running store, you're not screwed on the refund.  

My local store says they take back "lightly used" shoes within 14 days; your store will likely have some policy along those lines.
[dakbvvo] (score 5, diepte 0) Also, try them out on a treadmill if they have one in their shop.

And, if you have the time, do some running (with some other shoes, or barefoot on grass) before heading down to the shop. Having tired feet makes it easier to detect any discomfort from new shoes (at least for me).
[dakmdv2] (score 5, diepte 0) I've found having room in the toe box is a good thing for me. I suggest you drop all these gimmicks and just find a couple pairs that are comfortable to run in. FWIW you will probably save a lot of money going to a big box shoe store like Academy. My two favorite pairs were only 50 bucks each! Plus they always have sales. 

Definitely don't overtighten the laces. Feet tend to swell during a run. don't forget the bodyglide of course. Toes, ankles, etc.
[dakr3z4] (score 4, diepte 1) Friendly post with good intentions and I don't mean to piss on your parade but what OP is describing could be a lot of different things. I wouldn't jump to conclusion that it is a support problem. The numbness in his toes is possible that his old shoes were just too small. 

Without knowing what his foot is like or what the current shoe is you can't make any assumptions of what might work for him.
[dakqsnn] (score 3, diepte 0) In my opinion any sort of insert or insole that isn't from a podiatrist is shit. If someone is trying to sell you a shoe on the condition that you use some sort of insert. That shoe isn't a good fit for you. 

If you started running last year and were still on the same pair its almost a guarantee you have worn those out and possibly even twice over. 

Without knowing what shoe the person put you in or what your foot / gate cycle looks like there really isn't any other advice people in this thread.

Yeah return them ASAP.
[dalzr4o] (score 3, diepte 2) Yeah, but these have a wide toe box and are more the shape of a human foot. The way they came up with the shape of the shoes was actually tracing tons of feet and took the average.
[dakooh2] (score 2, diepte 0) Hello flat-footed friend! We tend to need wider shoes and here's why:

Flat feet (low-no arches) are more flexible (sounds good right?) and well that means we tend to supinate (which is actually called under-pronation). That's a fancy term for running on the outer front part of foot (near the pinky toe). Pronation is running on the inside of the foot and is done by those with high arches. Being more flexible in the front outer part of the foot often means you can fit into a shoe that has a narrower fit, but really you do need that huge toe box so your foot can spread out enough, while still getting supported there. Keep in mind you want less flexibility along that part of your foot. Where he was right is that you need a narrow supportive heel.

Being a flat-foot/underpronater/supinator basically means you need a more stabilized shoe you need a shoe that doesn't flex.

What shoe you need:
 - No bending at the arch!
 - Stiff, snug heel
 - minimal twisting of the sole

As a Nike fan, I'd recommend the Nike Lunarglide 7. The have a fairly wide front with a skinny supportive heel. I'd stay away from to many other Nike shoes though as they tend to run a bit narrower, just look at the Lunarglide for the type of support.

EDIT: Keep in mind, the shoe should feel good in the store. If a shoe doesn't fit, it doesn't fit.
[dakreyn] (score 2, diepte 2) You're absolutely right, but OP said he/she has flat feet, so pretty much all of what I said holds true (if he/she has flat feet). I've had the same exact problem with shoes (as I'm flat-footed too). And flat-feet do tend to supinate.

Just giving OP a rundown of why something might hurt should help him/her to understand a possible cause. I believe OP was experiencing numbness in the old shoes, and is now experiencing pain in the new ones. If OP has flat feet, and needs to find a shoe, he/she can now do it without the help of an assistant if he/she knows what to look for.
[dakx6ok] (score 2, diepte 0) When your foot hits the ground, your toes will want to spread apart (think about how your toes would react to the ground if you were barefoot), so you need extra room in the toe box. If the shoe hugs your foot when you're standing still or walking, it's definitely too tight.

I hate to judge, but I think the person who sold you those shoes isn't the best running expert. Telling you that you need snug shoes and selling you pads and arch supports was really bad. Take the shoes and the inserts back and ask for a full refund. And then ask for a pair of shoes exactly like or as close as possible to the ones you ran in up until now.
[damiq9l] (score 2, diepte 4) It may be a marketing thing, but I met the owner (Golden) and he explained to me how the shoes came about and were developed. The human foot thing is not a gimmick.
[damk2c3] (score 2, diepte 6) That may be true, but Golden from Altra put it best when he said that his shoes are ugly. The reason other shoe manufacturers don't make foot-shaped running shoes is they are afraid that no matter how much money they put into marketing, they will never be big sellers. One of Altra's "gimmicks" is, they don't care that their shoes are ugly, they are built to fit the foot. Period. The truth is probably somewhere in between.
[damn5uh] (score 2, diepte 8) They use to be. They've made big strides (pun intended) to improve the look.
[damo0q0] (score 2, diepte 8) Like this ugly ones. http://runblogger.com/images/2014/03/Altra-The-One2-Top.jpg
[dam7kel] (score 2, diepte 1) Altra rules. Everybody should try them. Yes, everybody.
[dam5uqn] (score 2, diepte 0) Your shoes, regardless of how they physically fit, should be comfortable.  If you're thinking about your shoe when you're running because it's too tight, or too loose, small, large, whatever, your probably need a different shoe.
[dan3m6e] (score 2, diepte 0) Fit can be preferential, so whatever is comfortable. Some people like a snug fit, but it shouldn't be constricting. You can be snug through the heel and midfoot, but you always want room for your toes to spread out. Some people also like a roomier fit, but your foot shouldn't be sloppy in the shoe and slide around. But if your shoe feels too snug trying it on, it's only going to feel worse when you run
[datbixj] (score 2, diepte 0) Always get 1 size wider, as your feet will swell when running. Nothing worse than narrow shoes... you will run like the wind
[dajzrl3] (score 1, diepte 1 OP) Thank you! I wasn't actually charged for the metatarsal pads or arch support, just the shoes. (Thank goodness.)

Oh, what an expensive learning experience...
[dam5wkp] (score 1, diepte 2) Might be too late now, but if that shop doesn't at least give you 100% back in store credit on used shoes, I wouldn't buy stuff from them.
[dalo1jp] (score 1, diepte 1) >They are designed to fit the human foot.

Thats kind of the point of all shoes though.
[damgurp] (score 1, diepte 3) While I like Altras (although they are one of my alternates, not my main shoes) the 'shape of the human foot' thing is just marketing.
[damixdk] (score 1, diepte 5) It still is a gimmick and marketing, even if they measured every foot in the world. If it was some kind of super-science, the other makers would have adopted it. One of the reasons running shoes have always been 'tight' is that the less ground contact you have the less wasted energy you are expending on every step.
[damkqay] (score 1, diepte 7) 'Ugly'? Are they really that different looking top down? 

http://cdn.andrewskurka.com/wp-content/uploads/lone-peak-top-view.jpg

https://pmcfootwearnews.files.wordpress.com/2016/03/saucony-boston-kinvara-topdown-3.jpg?w=1170

I mean, you can see a difference, but its not something you'd see from a distance.
[dampytd] (score 1, diepte 9) Those look like they are super wide width though.
[dald6o9] (score 0, diepte 0) Check out Altras. They are designed to fit the human foot.

=== THREAD 1k2l0xc ===
SUBREDDIT: r/walking
DATUM: 2025-04-19  SCORE: 6  REACTIES: 31
TITEL: Should new shoes have a break in period?
POST (source_id=post):
I have a really hard time finding shoes. Warning for long post ahead, my question is at the bottom if you want to skip the whole backstory. 

I purchased Brooks Ghost 12s (I think), a few years ago, and they were great. I beat the shit out of them, within 1-2 years they were falling apart and had no tread. I replaced them with Brooks Glycerin GTS 20s, which I found really comfortable for the most part, the arch support is awesome since I tend to collapse otherwise. The big toe of my right foot would occasionally touch the end of the shoe, and I decided it was time to size up. 

I got a pair of Brooks Glycerin GTS 21s in a size up (an 8, all my shoes are 7.5s). And they were just not the same? I don’t know what exactly changed, but I returned them.

Other than Brooks, I had a pair of ASICS that I wore until they fell apart. ASICS I tried after that were way too stiff, I couldn’t take it. I’ve tried Hokas, and I found them too narrow for my feet. 

I tried several pairs from On Running, which I know are more of a “lifestyle” shoe than anything. One pair was advertised as a walking shoe, and they were comfortable to wear standing and pacing around my home, but when I actually walked in them  my outer two toes were going numb. I returned them. 

I started looking into shoes with a wider toe box to maybe alleviate the issue with my toes going numb. I tried on a pair of Topos, at a local sporting goods store, and they felt AMAZING. I decided to purchase them. I went walking in them at a rec center, and I wasn’t nearly as jazzed as I was trying them on. I still had slight numbness developing in my outer two toes, it subsided in my right foot but lingered in my left. 

It just seems like everything I try on is great when I’m trying it on, standing and stepping about, but in action nothing feels right. Do I just need to find something that’s “good enough” and break them in? Or do I just need to try every shoe in existence until I find the “one”?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mnuzrc5] (score 3, diepte 0) Depends. Lots of shoes I buy now have zero break in period.
[mnv5fes] (score 3, diepte 2) Quality and fit? 

I remember shoes back in the day used to need breaking in, but fabrics and technology has improved so much, 9/10 most shoes shouldn’t need much of a break in period at all. 

If a shoe hurts to wear, I’m not wearing it. I’m not going to suffer through miles of pain in the hopes of it feeling good later. F that shit.
[mnuzs7q] (score 2, diepte 0) Just get wider shoes and go on a 10k steps walk, and the break-in period should be concluded with that.
[mnv67dq] (score 2, diepte 2) I got the Cloudtilt! I have a few other pairs of On - one pair is worn down and my other pair is only good for cross training - not walking. I’m sorry these didn’t work for you. I needed much more cushion and these provided that for me.
[mnvlmj5] (score 2, diepte 4) When trying insoles you do take out the ones that come with the shoes. The independent shop by me carries 5 brands and larger one has 11 brands of just running shoes (not including recovery shoes and sandals). It is common for them to carry just a fee brands because each brand will have several different models with different levels of cushioning, heel drops, motion control, and such. Cost of inventory.
[mnvmr2f] (score 2, diepte 6) I get this. I had a pair of shoes that I loved but they wore out. Bought the same shoe in the next model and hate them. I should have returned them. A lot of running stores allow you to return after a couple runs. I tried on 5 or 6 different pairs of shoes but wasn’t in love with any of them. So the store bought in a pair for me and they worked. Hope you find something good for yourself!
[mnv4s9h] (score 1, diepte 1 OP) What would you say it depends on exactly?
[mnv6a8f] (score 1, diepte 3 OP) I’m not necessarily experiencing pain in any of them. For the most part everything seems to fit like it should, feels good and comfortable when I’m trying on and taking a few steps. When I walk in them, usually a couple miles, they just aren’t all that comfortable, feel weird, or at worst I have numbness in my outer two toes. 

I think I’m buying more mid-tier shoes, definitely not anything high end.
[mnv4boy] (score 1, diepte 1 OP) I don’t often have time for 10k steps at once, usually just 30 minutes at a time.

I’ve never needed wide shoes ever, I do have pretty average width feet. I guess I could try a wide width and see if that helps at all.
[mnv0alg] (score 1, diepte 0) ToPo’s Phantom 3 model have saved me. If the shoes are the perfect fit for your needs I’ve never experienced a break in period, good to go from day one
[mnv4ppv] (score 1, diepte 1 OP) So would you suggest I continue trying other brands and models until I find the “one”? I’ve been trying for over a month now, and nothing has felt right outside of trying them on.
[mnzwzn5] (score 1, diepte 2) If not already doing, please get properly fitted at a brick and mortar store. It was life changing for me.
[mo01wld] (score 1, diepte 3 OP) Unfortunately, that’s not an option for me due to severe anxiety. We have a single specialty store that may offer fittings, not sure as their website doesn’t specify. 

There are only 3 brands they carry that I haven’t yet tried. I am considering ordering a few pair from those brands to try next before giving up.
[mnv1u9m] (score 1, diepte 0) I just walked there miles in my brand new ON shoes that arrived tonight. Amazing. No breaking in needed.
[mnv47j9] (score 1, diepte 1) what style? i’m thinking of getting the cloudmonter ones
[mnv4ert] (score 1, diepte 2 OP) I’m waiting to get the Cloudmonsters, as I just wanted to try everything. I’ll try to report back if they’re any good for me.
[mnv6cko] (score 1, diepte 2) I got the Cloudtilt. ( I’m a woman - not sure if that matters)
[mnyeden] (score 1, diepte 2 OP) I had ordered Cloudmonsters and Cloudmonster 2s. The Cloudmonster 2s arrived today, and I found them to feel really big no matter how tight I laced them. Like they’re made for someone with bigger or swollen feet. Not uncomfortable, just overly spacious, I don’t know. 

I’m not sure if the original Cloudmonsters would be any better, they’ll be here Monday.
[mnv4juz] (score 1, diepte 1 OP) Which ones? I tried the Cloudtilt, which are allegedly for walking, and they were such a let down. I walked for 30 minutes in them twice (once inside, once outside).
[mnv6my9] (score 1, diepte 3 OP) That’s fair. I think it was the complete lack of arch support that made them such a flop for me personally, and my toes going numb. Plus they made this little “poof” sound with every step, it was driving me nuts lol.
[mnzo2l9] (score 1, diepte 4) Awe I’m so sorry. I bought these because my ties were going numb in the other pair but NOT these. Have had these on all day today too and they’re still great.
[mnv9a1u] (score 1, diepte 0) The secret is to go to a running store. Let them fit you into shoes and watch you walk on their treadmill. The two places by me let me return shoes after use if they aren’t right or cause me shin splints. It’s worth the extra cost of having to pay more for my shoes. I could find them $30 cheaper online but their knowledge is worth every penny.
[mnvb877] (score 1, diepte 1 OP) Is that the only option? I don’t know if there is a place locally that offers such services, or if I could handle that level of interaction.
[mnves69] (score 1, diepte 2) Depends on where you live. I’m in Phoenix, Arizona, US. I can drive to about 5 running shoe stores. For shoes that don’t give me blisters and shin splints, I’ll talk to anyone. Social anxiety is tough, but you can do it!
[mnvhhvy] (score 1, diepte 3 OP) I am located in the Midwest. Seems there is one running store in my area with two locations, but I couldn’t find anything on their website about fittings or similar services they offer. 

I looked through what they have available, and there are only 2-3 brands they carry that I haven’t tried yet. Maybe it’s worth it to just try those brands to see if they work better than what I’ve already tried.
[mnvonbp] (score 1, diepte 4) It’s also possible you could be wearing the wrong size. They should be able to help.
[mnvpbay] (score 1, diepte 5 OP) That’s what prompted me to look for new shoes in the first place. I was noticing that my toe would hit the end of my shoe on occasion, so I thought I maybe needed to size up. I’ve been trying everything in both a 7.5 (my usual size) and an 8, feeling more comfortable in the 8s mostly, but then having issues with comfort when walking in them.
[mnvgun7] (score 1, diepte 0) Go to a running shoe store and get fitted. Try on a bunch. Pick the pair that feels great because they should not need to be broken in. Shoes last 300-500 miles. My podiatrist has me get two different pairs and alternate so they are dry and they foam rebounds.
[mnvi8ih] (score 1, diepte 1 OP) We only have one running store locally, from what I can find, and it doesn’t seem like they offer fittings. What exactly does a fitting entail? 

I looked at what they have in stock, and there are a couple brands I haven’t tried. I might just look into those, order a few pair each, and see if any of them are better than what I’ve already tried? I don’t know.

Most of what I try on feel good or even great, but when I walk anything more than just around my apartment in them they’re not as good or as great.
[mnvj2b3] (score 1, diepte 2) At Fleet Feet, they measure and scan your feet and arches. Measure length and width. Also look to see how you move, pronate, neutral and such. I usually have to try on 5-6 pairs that feel right. They have a treadmill to walk/run. I make sure nothing is tight. That the shoe isn’t too big or too small. Shop for shoes late in the day when your feet are the largest. You might benefit from insoles in your shoes. I use Superfeet and they help me a lot.
[mnvkgjm] (score 1, diepte 3 OP) I only try on later in the day, as I work until 5PM. That’s when I would do any walking. I’ve also been trying everything in two sizes, so I can feel each out and determine what size feels most correct. 

When you use insoles, do you take out the ones that are already in the shoes? 

I am thinking I’ll order a few from the brands they carry that I haven’t tried yet. Is it normal for a running store to carry fewer than 10 brands? That just doesn’t seem like much considering the overwhelming number of options there seems to be.
[mnvm0kc] (score 1, diepte 5 OP) I appreciate you taking the time to respond. It’s been very challenging feeling like a have no shoes to walk in now that it’s finally warm enough to do so. I’ve tried so, many at this point, and it feels like I’m running out of options.
[o9r5x8o] (score 1, diepte 0) did they end up breaking in?
[o9r9hfu] (score 1, diepte 1 OP) Not really. I ended up selling them after wearing them only a few times. 

I had a better experience with ASICS Kayano 32s (I believe) and Saucony Hurricane 24s, but after a few months of not wearing them and not walking much at all I’m having issues.

=== THREAD 1bdx2qc ===
SUBREDDIT: r/hiking
DATUM: 2024-03-13  SCORE: 1  REACTIES: 31
TITEL: Can you strengthen your foot muscles to prevent tendonitis? I can walk for about 30 miles before pain in my feet, but would like to walk longer than that
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kupmm6s] (score 46, diepte 0) 30 miles is a fuck ton of hiking. Your feet are gonna hurt after that.
[kupkxap] (score 19, diepte 2) Honestly, you're overdoing it then. I do a lot of hiking and I can count the number of 30 mile days I've done on my hands. You really gotta build up to that kind of distance.
[kupfbnj] (score 18, diepte 0) Tendonitis is caused by overuse of the tendon.  Once you have tendonitis, it has to heal.  Tendons don't have much blood flow in them so healing is slower...so you have to make sure to take time off.  To put it in perspective, a muscle strain might be mostly healed in a week or two.  A tendon can take a year.  The older you are the worse it is.

Once it is healed you can strengthen your plantar fascia by lower body lifting.  Calf raises work well.  However, if you have not healed from tendonitis you will likely just make it worse.
[kupqe4m] (score 10, diepte 0) For the record.  A 30 mile day is a tremendous hiking distance
[kupkfy0] (score 9, diepte 2) Thru-hikers on the AT average like 20 or so miles per day. 30 miles in a day is already a lot.
[kuph0et] (score 8, diepte 0) Is that 30 miles in a day/single push or what?
[kupmenu] (score 5, diepte 3) I agree with this. I do 70 a week with a 20 every sunday and have only done a few 30s in my life and each time it was way to much.
[kupiqrj] (score 5, diepte 0) Hiking is surprisingly much different than walking.  Muscles used differently and more stabilization issues.  

Is that 30mi without rests?
[kuphz39] (score 3, diepte 1) Also, scarring from tendonitis may not ever heal completely.
[kuqioel] (score 2, diepte 1) That's a full hiking trip for me, spanning several days.
[kupn6c6] (score 2, diepte 0) Have you thought about pace? I usually start out way too fast, but have learned(forced myself to) go slower.
[kuqox12] (score 2, diepte 0) Without needing any more context. I would bet anything that 1) You're new to hiking and 2) You won't be hiking in 6 months.
[kupht96] (score 1, diepte 1 OP) Thanks, I’m trying to figure out whether it was caused by lack of strength or bad shoes, but I’ll definitely do those exercises
[kuq22hh] (score 1, diepte 1) I had achilles tendonitis for 2 years. Randomly popped up one day, stuck around for while and then randomly disappeared one summer despite me doing nothing different than I normally did.
[kupmfzg] (score 1, diepte 3 OP) Oh, that’s good to know, I thought people just walked continuously
[kupxk65] (score 1, diepte 4) I mean, we do, but 30 miles is bananas. Hell, anything over 20 is something I'll do some warm up hikes prior to typically and the rare 30+ miler is really only in situations where it's the only viable option (nowhere to camp, weather limitations, etc).
[kuqkmgg] (score 1, diepte 1) I’m going to assume it’s a total. No way op is doing 30 mile *days*
[kupxknd] (score 1, diepte 0) It sounds to me like you are really new to this. Stop hiking now. Heal up. Then join a group and learn the basics before you destroy your feet for life.
[kuqb29y] (score 1, diepte 1) Can you give us some examples of basics that newbies wouldn’t normally know? Besides not hiking 30 miles in the first go round. 

I’m new to this too, and I didn’t realize there was anything special to know that would keep me from hurting my feet permanently. 

So, what kind of things are you thinking that us newbies should know?
[kuqecrc] (score 1, diepte 2) So I trained for a 5000-mile bike trip. To train, I ride 5 days a week for 6 months, including two weeks long bike camping trips. The short rides got my body ready, showed me what little things I needed. Each trip I'd write down notes and compile a notebook of important points.  The equipment I ended up using and my behavior ended up being more specialized then most people I'd meet because their "must have" items and behavior was based upon the most common lessons that we all learn. So for hiking I'd recommend looking up the basic top ten items. Then start walking around your city. Set different short loop walks.  Pay attention to every aspect of what works.  For instance dress pants are amazing in all weather and cost $6 at a second hand store. Rain pants are actually better if you cut them into calf length shorts as air flow keeps your underwear from turning into a swamp. Hot spots on your feet can be protected with medical tape before problem develops.  An umbrella might be way better than a rain jacket and has more uses. The secret is going out for a few hours a few times a week. Build up to 4 hour walks.  Notice you have a pace that's consistent so you now know how far you have gone. The more you learn before you go hiking the less help you will need when you actually go. Only you can pick your gear. Only you knows where you are. Never follow anyone.  You can be the last in a line of hikers but you have to be sure you know the map of the area and keep track of your location on the map yourself.  The most important tool is your mind. Trust it. If you think "I think it's smart to go back to the car" then do it. Start small and just keep learning. Never assume you have it figured out.
[kuqslaz] (score 1, diepte 1 OP) Yep, already said I was new in another comment. also feel free to think that, I don’t care, was just wondering about tendonitis
[kuqt4nf] (score 1, diepte 2) You're hiking 30 miles a hike? I don't believe that, but if you are, what do you think is the problem? Lmao
[kuqtdgm] (score 1, diepte 3 OP) Yes, I could show you the route I took but that would tell you exactly where I live. It’s not that much more than marathon distance so I assumed it was not ridiculous
[kuqthaf] (score 1, diepte 4 OP) Also this was just a one time off thing, not something I do regularly
[kur3g0g] (score 1, diepte 5) Dude. You've answered your own question.  If you hike 30 miles, you're going to be sore. What kind of post is this?

Nevermind, I guess.  It just seemed sort of absurd.
[kur3zrs] (score 1, diepte 6 OP) Not really, didn’t know 30 miles was too much and I thought you could train to walk longer. I’m done with this post
[kur0450] (score 1, diepte 0) You should try walking more. To strengthen the tendons. 

Fucking idiot.
[kur0yox] (score 1, diepte 1 OP) jesus christ
[kur1j0r] (score 1, diepte 2) Seriously. What advice are you looking for here? You're walking 30 miles and have a bit of foot pain. Do you honestly think everyone would be pain free after that?
[kur1onc] (score 1, diepte 3 OP) Yeah, I kinda thought people who hike a lot might be pain free
[kuphus7] (score -17, diepte 1 OP) Yeah just in a day

