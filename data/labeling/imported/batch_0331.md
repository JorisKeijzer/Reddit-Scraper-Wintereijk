# Label-batch batch_0331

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
Schrijf het resultaat naar `batch_0331.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1cbunk6, xclnyp, qxvp6o, 1w7ru5v, 1eyi3ol, 1h8433s, 1ia3ppp).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cbunk6 ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-04-24  SCORE: 59  REACTIES: 37
TITEL: On average i walk 15 miles (32,000 steps) a shift doing water spider. My feet are canceled
POST (source_id=post):
10 hour Front half nights. And yes my feet hurt. Any remedies for recovery?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l10ydfw] (score 33, diepte 0) Do you at least get pussy?
[l11s607] (score 24, diepte 0) It upsets me when people say how easy it is to work jobs like this. Unless you’re an overly active person, possibly training for a marathon, no one else on this planet goes to the gym and works out for 10 hours a day and only sits down to rest for less than a hour. Our breaks are so insignificant when it comes to actually resting due to travel time anyways.
[l11u0c0] (score 18, diepte 1) The work is easy but the physical part is NOT.. You right even someone fit going to the gym it's still hard cuz no one works out 10 hrs a day!!
[l10w0we] (score 14, diepte 0) Two pairs of insoles you switch out half way through the shift and when you get home use hemp daily intensive cream and massage it into your feet(getting the soles really good)
It changed my life
[l11rok5] (score 14, diepte 0) I'm a mailman with a walking route. I also walk 80 miles a week. Your body eventually acclimates to it. Mine did at least.
[l124efb] (score 9, diepte 1) Imagine walking 30k steps a day, while not getting pussy from the women at Amazon on the daily.

Would absolutely be me.
[l11ym1l] (score 9, diepte 1) My man got some running back legs on him
[l10vu9y] (score 8, diepte 0) As a CPT chaser I fucking feel this. 

On the flip side we don’t have weight issues
[l11yvey] (score 8, diepte 2) I don’t mind the walking honestly its standing in one spot that kills me. Whenever i do pack its a nightmare
[l116kzs] (score 7, diepte 1) Asking the important questions lol
[l116u64] (score 6, diepte 2) Got to😅
[l1177bg] (score 5, diepte 3) Fair enough lmao
[l151jaq] (score 4, diepte 1) coming from ups doing 50 hrs of loading/unloading for a month n a half being at amazon for 2 weeks is completely destroying my feet lmao
[l11fde6] (score 3, diepte 1) It’s the built in pedometer app on Iphone
[l13z2ft] (score 3, diepte 1) Who doesn’t I get HR , PA , Leadership and operations , LA pussy need any tips lmk
[l112xol] (score 3, diepte 0) Remove your shoes every break and lunch. Slow down yourself if you're being too fast. When you get home, soak your feet with warm water and epsom salt.
[l11ts15] (score 3, diepte 1) I give you all props!! That's hard ass work & gott work in any weather!! You all deserve alot more money for sure!!
[l12fz8k] (score 3, diepte 0) I average about the same when I waterspider. it’s the only role where I can stay busy and the time will fly by fast, and no I don’t get pussy cause I got a wife at home. I do get a lot of stares, maybe because I always bring them work every 5 minutes 😂
[l16oj37] (score 2, diepte 2) Superfeet green were recommended by my podiatrist. I highly recommend them.
[l10y7su] (score 2, diepte 0) How did you track this? An app?
[l147zkp] (score 2, diepte 2) Had me in the first half
[l12zmvy] (score 2, diepte 1) How does this works :o?
[l15wkg9] (score 2, diepte 1) There is a major difference between walking on grass and sidewalks in normal shoes vs. walking on flat, hard concrete in safety toes. Not saying your job is less hard, just saying it’s more natural walking for the body to adjust to, whereas Amazon more just deteriorates you. Regardless, thank you for your services.
[l127x2g] (score 2, diepte 0) Damn you should have no excuses of being fat lol you better at least look good/ in shape💪🏿💪🏿
[l12nmif] (score 2, diepte 0) Same number as me as an AFM
[l12omx5] (score 2, diepte 0) weight loss gang baby I dropped 25 lbs and put on muscle again after going to dock
[l13082v] (score 2, diepte 0) Yeah that's what I typically get when water spidering. After getting used to that though, then when they put me on tugger or decant and I get more like 10-15k my feet absolutely kill me. I guess I get used to walking instead of standing.
[l13zzas] (score 2, diepte 0) Welcome to Amazon 😂 Little tip...go load a truck when your feet need a break (if your facility has fluid load or unload), the floors are mostly wooden in there. That's what I do. I was walking 12 ish miles per day doing overflow and pre-sort until one day it felt like a match was in my shoe...I ruptured my plantar fascitis ( the arch of my foot) ... I'm still in the trucks 6 months later still healing...take care of your feet...those concrete floors are no joke ☠️
[l14dmk7] (score 2, diepte 0) 28,484 steps today palletizing at trans-ship, but says only a bit over 10 miles. Damn, I'm really just realizing how much extra work I'm putting in because I'm so short!
[l14ndlr] (score 2, diepte 0) Haha ditto. Your feet do get used to it and you will be fit. It is why I like waterspidering for stow.
[l1g17lo] (score 2, diepte 0) Blue cold packs. When I get home after waterspidering i take 2 from the freezer, put ‘em on the floor then put my feet on them for 1/2 an hour or more. Do this daily, your feet will thank you.
[l10v95h] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l131s4t] (score 1, diepte 1) Aight bet
[l16i9rm] (score 1, diepte 1) What insoles do you suggest? I’ve been looking around and have been let down by Dr. Scholls.
[l184uyb] (score 1, diepte 2) It really depends on the person, what I would do is go to a store locally that sells insoles and try out and see which feels best. A brand I've personally tried and liked was super feet. I got the all purpose support high arch insoles.
[l1a5egk] (score 1, diepte 2) ![gif](giphy|CxZwfzM5LqqpcdghbT)
[l1503t0] (score 1, diepte 2) i need
[l19ihlv] (score 1, diepte 3) Just go up to them and start crying and beg for pussy and if doesn’t work threaten them it’s works try it I’m going to do this tomorrow so wish me luck
[l19u0at] (score 1, diepte 4) ok gonna go threaten my pxt associate for pussy
[l1atog5] (score 1, diepte 5) Gotchu don’t tell anyone our little secret 🤫
[l18gqz2] (score 1, diepte 0) You knew what you were signing up for...
[l1m029i] (score 1, diepte 0) You say you walk 15 miles on average but your graphic shows every day below 15 miles. By my math you average about 10 miles a day

=== THREAD xclnyp ===
SUBREDDIT: r/FASCAmazon
DATUM: 2022-09-12  SCORE: 28  REACTIES: 37
TITEL: Is anyone else’s feet hurting them after work so badly that they need to sit down?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[io74lj0] (score 20, diepte 0) I think the real question is , is there any one person who’s feet don’t hurt so badly after work at this place that they don’t. Zappos ‘safety’ shoes + 10 hours on concrete floors + 30k steps + atleast 20 floors of stairs from bathroom breaks and lunch breaks = pain. The good news is you get to do it all again tomorrow and the next day and the next day…
[io6mlul] (score 10, diepte 0) Insoles.

I also have two pairs of safety shoes I alternate every other day. It works wonders.
[io5trhr] (score 9, diepte 0) Yup. I used to have a pair of car crocs to switch into right after my shift
[io79pi9] (score 8, diepte 0) I actually don't have issues anymore now that I got a different size and wider shoe. My shoes are really comfortable.
[io7w43o] (score 7, diepte 1) The gym after work??!!!! You’re amazons strongest soldier 🫡
[io5zqja] (score 6, diepte 0) Yeah my shoes are comfortable  i got some timberland pro but my weight is not helping I feel it in my ankles and knees  , I’m working on getting some weight off hopefully things will get better for me
[io6irqj] (score 5, diepte 1) ^this and during break and lunch I’ll take my shoes off in the car.
[io6tb4a] (score 5, diepte 0) I go to the gym after work, maybe you just have a tolerance issue and it will get better, or look at some better shoes that got insoles
[io78l3d] (score 5, diepte 0) Mine are hurting terrible and I think it all started with these required safety shoes because before we had to wear them I was wearing a Skechers work shoes that were not steel toe and had no problems and now the lateral side which is the side where your pinky toe is but in the middle of your foot on the outer edge hurts real bad and I have tried so many different insoles and a gel pad and I've tried taping and now today I got another pair of pronation supination insoles to try but someone suggested compression socks which I could try I did try diabetes socks which don't have much elastic but nothing's helping the first 6 hours are tolerable because I take Ibuprofen before work but then the next 6 hours it starts getting worse and worse it will be okay if I take more Ibuprofen but I just don't want to take that so much.  If I didn't get the soonest to my feet I'd have no problem with my 12-hour shift because I did it before these shoes maybe because there's so much heavier.
[io71fj6] (score 3, diepte 1) That's an excellent idea!
[io71o32] (score 3, diepte 1) insoles make the difference.
[io713az] (score 3, diepte 0) For me it’s my back. I’ve always had a bad posture, so I’ve been working on it. Hurts so bad
[io7p8be] (score 3, diepte 1) Get a back brace. It's like a lifting belt. It gives you support, helps you keep good posture and lets you work longer with less muscle strain. They have helped me immensely, and after you get more rest from using it you can take it off during your shift and feel freer than your new usual. Put it back on to recover and rest for tomorrow. I've got one my brother gave me(he's had 2 back surgeries) it's was more expensive($40-50+)but it is high quality medical grade. It works wonders for me. If you don't wanna spend that kind of $, order a well reviewed one off Amazon that is cheaper.
[io8eyqd] (score 3, diepte 0) My feet hurts after six hours of sorting at the delivery station. I wish they would rotate jobs. I feel like standing in one spot is horrible. They need to make people sort it and then switch to pick a buffer. When you sort you make very little movements, it makes my feet hurt more than running around at the pick buffer.
[io8zuaj] (score 3, diepte 0) Order a size larger shoe than what you normally wear, and invest in orthopedic insoles (like Dr scholl’s) that are meant for people being on their feet all day
[io6y58w] (score 2, diepte 2) Same, I'll leave my shoes outside the car in the sun to dry out while I have the AC blasting on my feet.
[iobwj1h] (score 2, diepte 1) I switch to slides as soon as I get to my car…
[io6gf7l] (score 2, diepte 0) I assume most every Amazon employee sits on the way home.
[io7la6n] (score 2, diepte 1) In my day I walked up a 7 mile mountain road
[io6gyh1] (score 2, diepte 0) Yes when I used to work in the warehouse once I got home I literally wouldn’t get up unless absolutely necessary even when I wasn’t standing my feet still hurt
[io75e1y] (score 2, diepte 2) and wide shoes.
[io723hy] (score 2, diepte 1) yup I remember my first days my feet where awful.

They dont hurt anymore after 10 months
[io7km5g] (score 2, diepte 0) Order a size up.  Your feet swell the longer your on them. Or get a wide with.. I learned this. My feet don't hurt nearly as bad as they did.
[io7v3n1] (score 2, diepte 0) No
[io8g0vr] (score 2, diepte 1) That’s because you barely work Mr.RTS
[ioaf489] (score 2, diepte 2) You got a point there Mr. Weedguy
[io988ca] (score 2, diepte 0) Yes!! Even after 2 yrs on the OP. I put medistik on my feet before work and during break. It has aspirin in it. Makes it tolerable to finish my shift.
[io5spya] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[io8wfgb] (score 1, diepte 1) Mine don't. If your feet hurt your shoes are fucked.
[io8wbs3] (score 1, diepte 1) https://www.reddit.com/r/FASCAmazon/comments/xclnyp/is_anyone_elses_feet_hurting_them_after_work_so/io7km5g?utm_medium=android_app&utm_source=share&context=3
[ioq4fec] (score 1, diepte 1) Depends on how bad of a quality the shoe is though. I followed the advice but feet still hurt despite the extra width.
[io87ki8] (score 1, diepte 0) They hurt but not that bad.
[iobw587] (score 1, diepte 1) You can get insoles with your shoe allowance
[ioafyve] (score 1, diepte 0) Yeah I have plantar fasciitis. It had healed a long time ago but came back with a vengeance in both feet after working here.

Might be worth going to the dr to make sure you don’t have that, as it can get bad and possibly rupture that fascia in your arches so you won't be able to walk at all.
[ioi8e2p] (score 1, diepte 0) As someone 7 months in you get used to it. Idk. They key for me is to just constantly stay moving, so I never stand too long on one foot.
[iptgm7f] (score 1, diepte 0) I’ve noticed this, but I just replace my shoes regularly . Get shoes that aren’t cute but comfy. Also, I get doing the stretches at stations and such is weird but I really recommend doing an occasional foot stretch every co

=== THREAD qxvp6o ===
SUBREDDIT: r/FASCAmazon
DATUM: 2021-11-20  SCORE: 36  REACTIES: 37
TITEL: New Employee , Zappos shoes is a JOKE.
POST (source_id=post):
I recently just started working at a FC that does customer returns. I work day shift 6am-430pm, and by the time 12pm hit I start seeing stars. My feet nearly gave out today, not to mention, I’m wearing the free work shoes they provide for you but let me tell you, they are useless! I don’t know what to do. They’re making it mandatory for people to wear them but I can’t bare the thought having to stand on rocks for 10 hours tomorrow and Sunday. I couldn’t stop thanking God the second I clocked out today.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hld4iau] (score 16, diepte 0) You literally get to choose which shoes you buy, and you're allowed refunds. Just get a different pair.
[hldaqsk] (score 13, diepte 0) If you return them and get another pair, you *need* to filter by wide toe box otherwise they're too tight. 

If you're a woman, I recommend these: 

https://www.zappos.com/p/reebok-work-flexagon-3-0-work-comp-toe-eh-blue-pink/product/9491460/color/11319 

I wear 7.5 in Nikes and got a 7 wide for these
[hldhcb8] (score 13, diepte 0) I'm a water spider so I can log a lot of distance on a shift. My feet really hurt at first too. Here is what I did: I made an appointment at a podiatrist. He scanned my feet and made a custom orthotic insert. These are basically indestructible and can last for years. They are also expensive unless you have insurance, so if you have Amazon insurance coverage you probably will only play the deductible. Do not get steel toe shoes. Instead get the composite. I believe that this will pass any requirements that you have to fulfill.
[hlesrk8] (score 13, diepte 0) I’ve worked in factories for many years and the only insole that really helps me is the Dr. Scholl’s Gel Work inserts. I also wear compression socks, not so much in the summer though lol. Hurting feet is no joke, try it out! ❤️
[hle1y88] (score 11, diepte 0) My fiance had the same problem, my step dad recommended using Copper fit sport insoles and they worked wonders for him, they are like 12 bucks on Amazon
[hlc9uxo] (score 9, diepte 0) You literally have 100s of top of the line shoes to choose from on Zappos?? I’m an HRA at my site and I’d love to help make sure you’re set up properly.
[hlcccb2] (score 6, diepte 2) I’d probably recommend some cheaper Reebok shoes and then buy good insoles. You probably don’t even need the insoles, but it’d be for good measure. Those are the most popular brand I’ve seen in my FC.
[hld4k3k] (score 6, diepte 1) They let you send in for a different pair if they don't fit or are uncomfortable
[hld52h6] (score 6, diepte 0) You can try a different pair of shoes. Also, I don't know how much experience you have with standard "work boots" but after many years of having to wear them I can tell you that most of them need to be worn in some before they're comfortable. I recommend wearing them for shorter periods at home or going out and about (like a few hours at a time) and build up to wearing them longer periods. Breaks them in and gives you time to adjust to them. My current Timberlands took about a week and half.
[hld104q] (score 5, diepte 0) The steel toes will dig into your toes after a long shift. My fault for not getting the proper size. And they also seem overpriced.
[hldglpq] (score 4, diepte 0) Working in Indy or Kentucky I assume?
[hlfrubs] (score 3, diepte 3) I recommend the Timberlands over the Reeboks.
[hlch8bi] (score 3, diepte 0) I got the Reebok sublite (one of the most popular shoes). I gave up on them pretty quickly. After being off for a while, just wearing normal shoes, I was struggling to walk, I decided to give them another try, and after a little breaking in, I genuinely find them comfortable, to the point where I would consider using them outside work.
[hlco6ai] (score 3, diepte 0) Yeah I feel you. I got a lot of shit from PAs during my first month cause of me not wearing "the right shoes". Like I'm sorry that I prefer to keep my feet from hurting rather than representing a trashy shoe line y'all are promoting 😂
[hlcxg70] (score 3, diepte 0) I agree that the shoes are not only UGLY but super uncomfortable. I've only seen a couple of people actually wear them at my FC.

If they make them mandatory I will definitely be leaving. It's hard enough working long hours, but long hours in those shoes is out of the question!
[hle892y] (score 3, diepte 2) I know EXACTLY what I’m talking about! Do you have “my” feet? 

I have wide feet, toes primarily, pretty much like a duck. 🦆 #Quack 

I need a wide toe box with soft sides for extra give. 

I also broke a bone on top of my right foot. It’s no longer flat like it’s supposed to be. 

The ONLY things I’ve EVER worn comfortably are SLIPPERS!
[hld1u99] (score 3, diepte 0) I was only aware that TOM team had to wear them but now their making everyone wear them that's stupid.
[hlenr6x] (score 3, diepte 2) There are 3 of the core returns facilities located there. Plus they are pushing Zappos shoes very hard at these locations.
[hleo6gj] (score 3, diepte 4) I do it everyday. Eventually you get used to it.
[hldqe6j] (score 3, diepte 1) Custom orthotics rule. I’m still using ones in got in 2009.
[hlh1a1c] (score 3, diepte 0) Get some good insoles
[hlfsry2] (score 2, diepte 4) Those are the other ones I see a lot of.
[hlfu7es] (score 2, diepte 3) Nope!
[hld0312] (score 2, diepte 0) You can always buy spend any amount of those credits on insoles. I bought 4 pairs and paid ~$2
[hlenad3] (score 2, diepte 1) Wait why did you guess Kentucky or Indiana?
[hldwh30] (score 2, diepte 0) I still got mine from Zappos their seven months old but they get me where I need to be.
[hlcb5k1] (score 1, diepte 1 OP) Thanks, which ones r thee best ones to have?
[hlh0z6p] (score 1, diepte 4) I've only tried the reeboks, breaking them in was really rough (but I need custom insoles at some point) but overall they are comfy, they are light despite having the hard toe, and my feet don't kill me at the end of shift.
[hlh1was] (score 1, diepte 5) They hurt my toes in 12 wide, 12, and 13. 

https://www.superfeet.com/en-us/insole-fit-finder
[hlfqo0w] (score 1, diepte 2) Did you reply to the right person?
[hldz3mi] (score 1, diepte 2) Or about 4 if your feet are wide. 3 are lying about their width, and just write 4E to mean "wider than our other ones in the same model". The New Balance ones are ok, but certainly not great.
[hleo2f8] (score 1, diepte 3) I really hope they don’t try and push them at our facility I doubt they will tho couldn’t imagine walking 35k steps in those 6 pound shoes.
[hlhpl6q] (score 1, diepte 5 OP) I am in New Jersey
[hlmtc7f] (score 1, diepte 6) Guessing EWR7 maybe maybe then
[hlhw31f] (score 1, diepte 3) My XL FC does returns and it's not in those states.
[hlcb2qy] (score 0, diepte 1 OP) Thank you! I am definitely going to order me compression socks. Do u know the names of the best shoes to get?

=== THREAD 1w7ru5v ===
SUBREDDIT: r/Construction
DATUM: 2026-09-05  SCORE: 0  REACTIES: 37
TITEL: My feet are always in pain. It's so unfair.
POST (source_id=post):
I just want to be a carpenter, build the buildings, and contribute something of value to this world. But my feet, particularly my heels hurt sooooo much. My warehouse job is killing my feet, and I stopped wearing steel toed shoes, but that still might not help. I saw a doctor and I'm gonna get an xray.

This is SO UNFAIR. I just simply want to work, and my feet hurt so much that I physically can't. I ask my co workers if they have the same pain, and no one knows what I'm talking about. No one.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p7x7awx] (score 14, diepte 0) Not walking on concrete helps a lot.
[p7xa2va] (score 11, diepte 0) High quality boots, don't get the Walmart special. Generally speaking the least I'd pay for boots is $200. Yeah, that's not cheap, but you can't work if you don't take care of your feet.
[p7xawst] (score 7, diepte 0) Sounds like plantar fasciitis?
[p7x9z6g] (score 6, diepte 0) Sounds to me like planter fasciitis. I got that. Walking can be excruciating. I got insoles for my boots and they help a lot. There are stretches you can do everyday to help as well. On bad days I take Ibuprofen to help with the pain. Your doctor can confirm if this it.

I haven't had any pain for a long time now, but I always wear the heel inserts everyday at work just in case
[p7xe0ma] (score 6, diepte 0) Have you tried opiates? Take away all pain and you have a fantastic day on top of it
[p7y75je] (score 6, diepte 0) How overweight are you?
[p7x7vf6] (score 5, diepte 0) Warehouse aint construction. I was on thr same pipeline. Nothing you can do about wearing steel toes on a forklift all day other than get used to it. Its the standing that kills you brother. You'll get it worked out, maybe some insoles.
[p7xs4qo] (score 5, diepte 0) OP do u think losing weight could help? I have no idea who you are, just thinking if that could be a solution for you
[p7y8u8l] (score 4, diepte 0) Foot pain can be gout. Try eating foods that do not promote gout for a while and see if your feet improve.
[p7xmldn] (score 3, diepte 2) Try Superfeet Green insoles! They help a ton
[p7xyddp] (score 3, diepte 2) Price doesn't equate quality
[p7xhnn9] (score 3, diepte 0) did standing upright make your feet hurt before you started working?
[p7y5tyj] (score 3, diepte 0) I suspect you have plantar fasciitis. There are stretches that very temporarily help. Boots for night time. The only thing that took care of mine was insoles. I wear red wing with their insoles. I routinely walk 15,000 steps on concrete with zero pain. Others have suggested this so I doubt this comment will help.
[p7yhnrr] (score 3, diepte 1) Lmao my first thought too
[p7x7wab] (score 2, diepte 1 OP) Its a warehouse job.
[p96ohnr] (score 2, diepte 2) Have you considered Redwings with orthotics?
[p7xs2tg] (score 2, diepte 1) These were some of the most comfortable shoes for me even tho I’m not flat footed idk how
[p7z9bvv] (score 2, diepte 2) i developed knee issues from years of boots on the construction site.  Doc said the only option was knee surgery or constant physical therapy.   I switched to Altra's zero drops (Lone Peak), and my knees healed themselves.  My feet don't hurt.  I stopped walking weird.  Boots are archaic.
[p7xk5l9] (score 2, diepte 1 OP) Mines are oved 200. And i use timberland insoles
[p8fd200] (score 2, diepte 1) Yea. Get some insoles. I had the same issue.
[p7xf0jw] (score 2, diepte 1) Dude, what the fuck?
[p7xhbfq] (score 2, diepte 0) Buy better boots and get some orthotics, not insoles, but actual prescription orthotics made specifically for your feet. Nobody wants to hear the apprentice bitch about their feet so you should probably get that dealt with.
[p7xu1eo] (score 2, diepte 0) Acupuncture. Life is unfair. Comes off a bit whiney
[p7yb1i4] (score 2, diepte 0) Are you really skinny? Skinny people have no fat pads on their heals and that tends to cause heel pain.
[p7yil5w] (score 2, diepte 0) Hahahaha unfair, really? If you want a life free from pain do not become a carpenter and if you want to complain about life being unfair a life in the trades is gonna be a hard go.
[p8e5x2k] (score 2, diepte 0) Totally feel you on this. I had a similar issue and ended up getting some custom orthotics. It made a huge difference—definitely worth checking out if you haven't already. Good luck with the x-ray, hope you find some relief soon!
[p8ec38g] (score 2, diepte 0) I'm no doctor, but this sounds like chronic plantar fasciitis and plantar fascia tendiniti.  I only know this because I saw Dominick Cruz (UFC Champion) talking about how it plagued him for training.
[p8gc0nc] (score 2, diepte 1 OP) Funny thing is, I did mma for years and never had any pain LOL
[p8mqp0w] (score 2, diepte 0) Someone told me once, Never be cheap with anything that separates you from the ground; shoes, bed, tires. 

Idk if this applies to you but it’s worth hearing anyways
[p7x7d2e] (score 1, diepte 0) get a pair of Altra zero drop wide toe box shoes.   Boots are for slaves
[p8loj1w] (score 1, diepte 1) Try Birkenstocks - they helped enough to the point that I don’t need insoles for regular footwear anymore.   I wear them around the house as slippers.
[p8knjpj] (score 1, diepte 2) Hi OP! I'm sorry to hear about the foot pain. I'm the founder of a brand of cork-based insoles, Fulton, that helps customers manage foot pain -- especially those on their feet all day. Stock insoles that come with boots often don't have the proper support necessary, which is why swapping them out for a brand like Fulton can help you feel a world of difference. Feel free to PM me if you're interested and I'll hook you up.
[p8tr803] (score 1, diepte 2) Properly fit insoles matter more than brand. If your seeing a doctor and it's something along the lines of fasciitis ask for reqs of a specific type.
[p7xcnr8] (score 1, diepte 0) Have you tried out insoles to pad your soles?
[p7xcu2y] (score 1, diepte 0) I've bounced between both jobs alot, carpentry has been much harder on my feet
[p7z8nxw] (score 1, diepte 1) ibuprofen takes away the pain,  opiates just feel better than pain
[p7xk302] (score 1, diepte 1 OP) I dont think so.
[p7xnfob] (score 1, diepte 0) Tourist, not construction.  If you’re not in a position where steel toes are required, try Hokas.  Thousands of nurses can’t be wrong.   The first difference I noticed was in the heels.  They’re not great to look at though.
[p7xxrzc] (score 1, diepte 0) Sorry to hear about your pain. This is not fun. I used to work in construction where you are on your feet for most of the day and not always on level surfaces. I was a younger man then so could abuse my feet and get away with it. However, i have aches and pains now. If I was doing it again, I would buy decent comfy boots. These won't be cheap and probably not much change out of 200 quid. I would also buy gel insoles for them these make a massive difference - again, the good ones are not cheap and you probably need today replace them every 6-8 months but your feet will thank you.one optional thing would be to buy double skin walking socks. You can buy these fairly cheap from Decathlon. Whilst they feel thicker they actually let your feet breathe. And that means less swelling, less friction, and less pain. Good luck.
[p7y436w] (score 1, diepte 0) Good orthotics make all the difference in the world.  250.00 on new quality boots, then 350.00 on custom inserts.  Break them all in at the same time. This is what I do.  I'm a factory electrician on a slab 10 hours a day. My feet don't hurt at work.  After I get home and take my work boots off is another story.
[p7y7x2c] (score 1, diepte 0) My grandpa was born with his feet on backwards. Had to have them surgically turned the right way, but has always had to wear braces since then. His feet are almost square shaped so finding boots that fit right was impossible. Silently dealt with the pain all his life. He was a king crab fisherman in the 70s and after that was a timber faller for the next 30 years. Toughest SOB I’ve ever known.
[p803k6d] (score 1, diepte 1 OP) Anyone who says this has never dealt with the foot pain I'm dealing with.
[p8105fk] (score 1, diepte 2) Ok I don’t know what you are going through I do know the pain that goes along with my trade and working with broken bones in your feet and broken ankles, ribs, torn ligaments, heat stroke etc. So life in the trades is pain. I don’t know what you are going through but I know what I go through every day. Either way invest in good boots and insoles and see a doctor.
[p7yq8ju] (score 1, diepte 0) Man that sucks. Hopefully the x-ray helps narrow down what's going on.
[p82jo2v] (score 1, diepte 0) Damn they should make a work shoe with that stuff. Just a lil steel toe. But I feel like part of what makes it so comfy is just how flexible it is, I can plant my toes n all
[p8gc356] (score 1, diepte 1 OP) Custom orthodics is on my radar for sure.
[p8eexg2] (score 1, diepte 0) For me the first thing was figuring out what the problem actually was. Plantar fasciitis felt like a knife stabbing near my heal. I got super feet inserts for my boots and used a roller ball (mixed results) and it took a few months to have it feel ok (not good) working and better over the weekend. It’s a long term fix, the better inserts help a lot and dumping boots for shoes everywhere you can accelerates the healing. Also shoe profile makes a big difference.
[p8eg4l7] (score 1, diepte 0) I had pain in my feet when I was wearing my work boots as well. Tried heaps of things to relieve the pain. Nothing really worked till I tried the replacement inner soles for mortal ugg boots. The sheep’s skin inner soles work awesome
[p8gbwi7] (score 1, diepte 1 OP) Ooooh... looks cool. I will try, thank you. Gonna keep working fast food and retail for now until I find a good sole lol
[p8lnnrj] (score 1, diepte 0) I had this same thing, to the point that my legs were numb/pain all the way up to my knees.   Went to a podiatrist and I have MILD plantar fasciitis.   Recommended $800 custom insoles.   Instead I wore the elastic braces to give extra arch support, bought off the shelf arch support, and did some basic exercises.    

Now the only thing I do is wear Birkenstock as my around-the-house slippers since they have high arches.   No insoles, no braces, and pain free.   During winter I may start getting the warning signs because I haven’t worn the Birks since it’s cold so I start wearing them again, but with socks to my kid’s dismay
[p8wzdaj] (score 1, diepte 1 OP) I sleep on a mattess with no frame.
[p962fs6] (score 1, diepte 0) You need to go to a podiatrist. Get some proper insoles.
[p7xhphw] (score -1, diepte 2) What? Morphine is literally on the world health organisation’s essential medications

=== THREAD 1eyi3ol ===
SUBREDDIT: r/electricians
DATUM: 2024-08-22  SCORE: 0  REACTIES: 37
TITEL: Ive got wide feet any boot recommendations? Preferably american made and comfortable for all day wearing
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ljde1df] (score 5, diepte 0) Timberland pros
[ljdf0jm] (score 5, diepte 0) I like Thorogoods in a double E. Better on concrete floors than anything else I've tried.
[ljdlfca] (score 5, diepte 0) I've never had a problem with my redwings.
[ljddm94] (score 3, diepte 0) Georgia. Zero break in and they’re very comfortable. I wear their 8 inch moc toe and my feet are super happy.
[ljdirfz] (score 3, diepte 0) Love my Keen boots
[ljdpas2] (score 3, diepte 0) Red wing
[ljdgjdj] (score 2, diepte 1) Second the thorogoods
[ljdhe3i] (score 2, diepte 2) I’ll join this party
[ljdhvni] (score 2, diepte 0) Timberland pro
[ljdtr9r] (score 2, diepte 0) American made costs money and is one of my requirements. They’ve also lasted longer than foreign made. 

A lot of people like Redwing but I’ve been wearing Matterhorn boots. You’ve got to read the descriptions carefully I ensure the put your buying is actually American made. 

There’s a site out there that sells only American made, as well. 

It can take a little searching but it’s out there.
[ljdvlcs] (score 2, diepte 0) Not American made but… Keen makes a good wide footbed option. Reasonable price too. They might not outlast some redwings, but you can surely get 2 years of comfort out of them if you are not slogging in the mud and beating the shit out of them constantly. They are very lightweight as well. By far the most comfortable boot I’ve had in 12+ years. I will say, I’m only doing mostly service work and not construction. So waterproof etc. doesn’t really apply. I have some muck boots for those shitty times. 

If you need something more waterproof and rugged, redwings are probably the only good option.
[ljdytw4] (score 2, diepte 0) red wings. 

go to a red wing store, tell them what you do for work and that you have wide feet. they'll take care of you, and you'll get some boots that last 5+ years if you take care of them
[lje100u] (score 2, diepte 0) If you got wide feet go with Carolina I got a size 15 4E foot they are the only boot manufactures that I’ve seen that get to that size. They are the most comfortable boot I’ve put on most likely due to them fitting properly.
[lje46s5] (score 2, diepte 1 OP) I noticed them, i think in gonna give them a try and they seem reasonably priced,and yea i have a 4E foot sadly
[lje475r] (score 2, diepte 0) How wide are you looking for?

I have 6E wide feet.  Have squeezed by feet in to many different boots over the years.  The only true safety toe with 6E I have found is the [Dunham 8000 boots](https://www.rockport.com/collections/dunham-boots/products/dunham-mens-8000works-safety-plain-toe-boot-waterproof-wheat-nubuck-ml04476-kbr66).
[ljd9l97] (score 1, diepte 0) **ATTENTION! READ THIS NOW!**

**1. IF YOU ARE NOT A PROFESSIONAL ELECTRICIAN OR LOOKING TO BECOME ONE(for career questions only):**

**- DELETE** THIS POST OR YOU WILL BE **BANNED**. YOU CAN POST ON /r/AskElectricians FREELY

**2. IF YOU COMMENT ON A POST THAT IS POSTED BY SOMEONE WHO IS NOT A PROFESSIONAL ELECTRICIAN:**

-YOU WILL BE **BANNED**. JUST **REPORT** THE POST.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/electricians) if you have any questions or concerns.*
[ljdh90l] (score 1, diepte 1 OP) Im atcually using those now and im not happy with em they hurt the back of my ankle
[ljdhzsi] (score 1, diepte 2) They will break in, my last pair was good for 3 years. Lost all the tread but the boot stayed together
[ljdn0wc] (score 1, diepte 3 OP) Ive had em for a year and a half now and while the sides have broken in the heel support still digs into my skin
[ljdhwxo] (score 1, diepte 1) Dude best boots I’ve ever had
[ljdh37y] (score 1, diepte 0) I have the widest godamn feet. It's the worst. They feel like shit in everything. The past 2 years I've been wearing redwing iron Rangers (W) with a sole in them. They've helped the most. 

In the past I've tried 
- Timberland 
- Ariat
- Carhartt
- Brunt
[ljdncf6] (score 1, diepte 1 OP) Tractor supply used to have a nice comfortable set of boots that looked similar to the timbs but they no longer sell that boot, ill have to see if i can try on a pair of the iron rangers
[ljdi7d9] (score 1, diepte 0) They've already been mentioned by either Georgia or Thorogoods, which are great.
[ljdidtp] (score 1, diepte 0) I have had really good luck with Danner boots.
[ljdk60a] (score 1, diepte 1) I second that. On my third pair in 6 years. They hold up well and are comfortable the first time you wear them until they are worn out. They also come in wide widths.
[ljdjuhx] (score 1, diepte 0) keens work well for me
[lje1xax] (score 1, diepte 1) King toes specifically
[ljea62f] (score 1, diepte 2) That's what I'm rocking
[ljeahc6] (score 1, diepte 1) Do you have a link for the American made site?
[ljdv7nd] (score 1, diepte 0) I've been very pleased with my Red Wing boots with the King Toe.
[lje4kbz] (score 1, diepte 1 OP) Yknow i forgot about the red wing king toes
[lje4vg4] (score 1, diepte 1 OP) Ohh thanks man! Im only a 4E but this should work
[lje6kia] (score 1, diepte 0) Keens. Been wearing them a long time. They have a few that are made in  washington or Oregon but the rest are made overseas.
[ljedh6a] (score 1, diepte 0) Thorogoods all the way. Get some good insoles with solid arch support like Super Feet or, even better, get some custom made orthotics from a good podiatrist.
[ljee2cb] (score 1, diepte 0) I have Dr Martens, i like keen and i have a pair of thorogoods at home
[ljeg6w5] (score 1, diepte 0) Danners
[ljeg83t] (score 1, diepte 0) Brunt Marin. Best I’ve ever worn. On my second pair about to buy my 3rd

=== THREAD 1h8433s ===
SUBREDDIT: r/Teachers
DATUM: 2024-12-06  SCORE: 2  REACTIES: 37
TITEL: What HS teachers think of students who get on their feet again?
POST (source_id=post):
What do High school teachers think of students who have failed, and were heading down a low path but right after that failure started working even harder?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m0pz615] (score 20, diepte 0) they think they're losers! (kidding) I mean come on, I think most teachers are the type of people that get super motivated seeing stuff like that. Probably even more-so than seeing students who just always do well. That's kind of the fairytale with the job-- that you will positively change the trajectory of a kids academic performance.
[m0pzchs] (score 9, diepte 0) It's an admirable quality both in and out of school, of course we like it a lot.  Especially if it is a sustained effort.
[m0q1mhm] (score 5, diepte 0) I had some kids as freshman two years ago that I couldn't have thought lower about. They did absolutely nothing in class (except for being disruptive), they were rude and mean to everyone, they were vulgar (the N-word was every other word out of their mouth (and no they aren't black)).

This year I've got one of those kids again and he has completely turned things around. He isn't an A student, that was never in the cards. But he is getting his work done and passing his classes. He grew up and I'm not going to judge him for the way he acted in the past. 

I tend to have a close relationship with my academically successful students because we have a lot more in common. But, I have a different sort of respect for students who struggle in school but decide to make the effort anyway. It shows grit, which is laudable.
[m0q2gcm] (score 5, diepte 0) This is literally our job.  We don’t think of anything.  It’s business as usual.
[m0q0yhx] (score 3, diepte 0) Failure is not about the person, but a lesson to learn from. It is a part of life and you are given a choice to do better, remain the same, or sink lower. It is always up to the person.
[m0q4dwg] (score 3, diepte 0) I respect my students who pull themselves back up after failures or difficulties. I want students to learn resilience and become lifelong learners. I would rather that over any other lesson I could teach. 

Getting back on your feet after failures shows resilience and respect for learning.
[m0rdnqo] (score 2, diepte 1) Those are the students I love the most, personally.  I'm here for the kids who aren't quite screwed together tight but are honestly trying to move forward and check the boxes of "decent attempt at good life".
[m0q28sr] (score 2, diepte 0) Every student deserves a fresh start and we as teachers need to stop forming our opinions of students based on a previous teacher's experience. 

Failure is needed for growth. When schools remove the option of failing, they remove the options for kids to turn themselves around and grow in a safe environment, forcing them to learn those lessons in a much harsher and life altering way.
[m0q67s6] (score 2, diepte 0) Teachers aren't a monolith, but I'd posit that any reasonable teacher would support a student who is putting in real effort to improve. 

Of course, there is always the possibility of "too little too late", so even a reasonable teacher may have just reached a breaking point with any given student.
[m0qrrop] (score 2, diepte 0) I don’t think anything but I can tell you I feel absolute pride when students can do this
[m0qww9n] (score 2, diepte 0) We’re thrilled to see a kid turn things around.
[m0rozke] (score 2, diepte 0) That was me. I was a joke in HS. Would sleep through first block and cared only about smoking pot. Failed out of college for round one. Could not even go online to drop a class. 

Round two. A lesson was learned. Sat front row and turned 4 Fs into 4 As. Graduated at 27. Had to grow up and I wouldn’t change it if I could. But wish I would have realized a lot of things sooner. Actions speak louder than words seems cliche but is true.
[m0u31bm] (score 2, diepte 1) One of the things I walked away believing from my time working in higher education is that not everyone is ready for college at 18 and we should normalize that being an ok thing.  And it’s NOT a reflection on the student.  

(We also need to normalize it being ok to want to do something other than college, but that’s an argument for another time).

My husband went through the same thing you did.  Congrats on pulling through— it’s not easy!
[m0pzv4m] (score 1, diepte 0) Great.
[m0uo2k5] (score 1, diepte 1) I’ve had students that thought I “hated them”. They were genuinely surprised when they came back the next year with a much better attitude and had a whole new experience with me. I had to tell a couple of them that there’s a big difference between hating a behavior and hating a person
[m0q2rgd] (score 1, diepte 0) I always tell kids, I am willing to accept any work you're willing to do. A lot of time teachers have go 80-90% of the way to help some kids just get through a semester. So any kid who is willing to put forth some effort on their own, I am more than willing to help. Doesn't matter at all that you didn't want to before. 

Any teacher holding grudges against students is in the wrong profession.
[m0q5e46] (score 1, diepte 0) We’re glad they figured it out, but for the sake of their classmates when we had them- we wish they figured out their shit sooner.
[m0qc33w] (score 1, diepte 0) Love them!!  They give me faith in humanity
[m0qduqc] (score 1, diepte 0) Uh… we think good thing.

We happy for you…

Obviously…
[m0qh7fu] (score 1, diepte 0) It's never too late.

We want y'all to succeed.

But you need to earn that trust and confidence back by remaining consistent going forward.
[m0qic23] (score 1, diepte 0) Hell yeah! That’s the best part of the job; witnessing students unlearning who they thought they were supposed to be and becoming the person they’re meant to be. I’m always there to acknowledge the progress, offer continued support, and basically just cheer them on.
[m0qq4fn] (score 1, diepte 0) I love it! I’ve been teaching/coaching for 11+ years so I have seen examples of “failures” figuring it out, golden students hitting rock bottom, and lots of in between. 

The best part is having a conversation with them after they figured it out and hearing how they have matured. Bonus points if they bring up, “I can’t believe how stupid I was before!” And actually being right. 

On the flip side, one of the shitty things about these conversations is, if they say, “I can’t believe how stupid I was before!” And they are still doing the same stupid things.
[m0qqw23] (score 1, diepte 0) I couldn’t be more proud of the turn around
[m0r3dk9] (score 1, diepte 0) I'll go wayyy out of my way to help those kids.
[m0r3nr7] (score 1, diepte 0) Luke 15:11-32 sums it up nicely.
[m0r53eo] (score 1, diepte 0) Love it! I am ALWAYS cheering for “my” kids!
[m0r6xqh] (score 1, diepte 0) I always love to hear it.
[m0rauwx] (score 1, diepte 0) Good! Sometimes kids realize the adults were right and own up to it. We all like a good comeback story
[m0rbj7i] (score 1, diepte 0) Super excited and hold on to their memory forever. Those are the kids we remember fondly.
[m0rbje4] (score 1, diepte 0) I think any teacher that has a soul would be stoked they recovered.
[m0rcpf8] (score 1, diepte 0) When I'm in a good mood: Fantastic, love a happy ending.

When I'm in a bad mood: Why the fuck did you wait until now to start paying attention?!
[m0rholh] (score 1, diepte 0) Its only good if there is meteoric success, followed by fame, and then a nice tribute to me in their autobiography
[m0rq3sy] (score 1, diepte 0) I think it is nice. It is frustrating at times that sum of those kids start doing just enough to pass instead of trying for more, but that is a big improvement over failing.
[m0t0ss5] (score 1, diepte 0) We love this!
[m0u2h0a] (score 1, diepte 0) Brag on you for years.  Seriously.

=== THREAD 1ia3ppp ===
SUBREDDIT: r/Barber
DATUM: 2025-01-26  SCORE: 8  REACTIES: 37
TITEL: Need new work shoes
POST (source_id=post):
What’s comfortable right now (besides hokas they make me look like a squid) I can feel my feet deteriorating and I’m only 23 and have been barbering for 2 years, need something with good support.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m97fpzo] (score 6, diepte 0) On clouds
[m97cj0m] (score 4, diepte 0) Hoka’s
[m97g6bs] (score 3, diepte 0) I hear you man my whole shop decided they were going to buy these sketcher/goodyear collab and out of 8 I was the only one that didn’t because my sneakhead past just couldn’t allow it lol I wear new balance 9060’s and they do the job
[m97m400] (score 3, diepte 0) For me I like Jordan 1 low og’s. The soft spongy high arch shoes hurt more in the long run. I like vans and converse too
[m97aamj] (score 2, diepte 0) Doc Martens with Dr. Scholls insoles.
[m97ech9] (score 2, diepte 0) i just bought a pair of 
[Cloves](https://goclove.com)
someone recommended them on here and i like them so far! my feet have felt better and hair doesn’t get stuck to them too much either which was my main concern. 
i wanted to get hokas but the fabric looks like they’ll be hairy quick 😂
[m97jm1t] (score 2, diepte 1) Wore them everyday for 2 and half years only had to retire them because my new puppy chewed off the laces. Bought the exact same pair.
[m98juce] (score 2, diepte 0) I watched an advert for a pair of Aasics designed for people on their feet all day and even had Barbers in the advert. The Gel Quantum 360s they’re expensive, but I suppose taking loads of time off with back pain is too much
[m9bl3kr] (score 2, diepte 0) On clouds
[m97a8y7] (score 1, diepte 1) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m9992qi] (score 1, diepte 3) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m999436] (score 1, diepte 5) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m9994yo] (score 1, diepte 7) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m99960r] (score 1, diepte 9) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m9996yy] (score 1, diepte 11) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m9997o7] (score 1, diepte 11) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[m97exif] (score 1, diepte 0) I bought some On Cloudnova 2’s and haven’t been able to wear any other shoes since lol. I tried the hoka’s also and liked them but they were a bit bulky for my preference
[m97gm3h] (score 1, diepte 0) New Balance More in black. The cushioning is unreal.
[m97jndv] (score 1, diepte 0) 49 and all I wear are Vans, Converse, Jordans, or Airmaxes. The vans and converses are the Pro/Skate/70s. That and a good anti-fatigue mat and I’m good to go.
[m97jqqv] (score 1, diepte 0) honestly best ive ever had was combo of hey dude platforms and walk-hero plantar fasciitis insoles you can grab on amazon for $15. wore them out for about 2 years, 36-41 hours a week.
[m97mfb7] (score 1, diepte 0) The best advice I can give is to figure out what kind of arches you have and buy good insoles that match your feet. That way, you can buy whatever shoes you want. Take out the shitty factory insoles, replace them, and you'll have the correct support. Plus, the insoles last a long time. So you can just move them to a new pair shoes whenever you want. I've been doing it that way for years and has been a total game changer. I would also recommend doing some leg stretches in the morning.
[m97ovuv] (score 1, diepte 0) Danners, Nike airmax with the all around bubbles aren’t my favorite style but they’re super comfortable. 

Thinking of trying out the on could high tops I love their running shoes and have worn them a time or two at work and they were nice but not really something I’d wear at work.
[m97pzqt] (score 1, diepte 0) My feet are fucked, I tried hokas and only lasted about a week or two before feeling like a doofus (comfy, but god awful looking). Always been a vans authentics guy but have tried the ultra range v3 and I absolutely love them. Just about as comfy as the hokas but they look so much better. That’s just my opinion and that’s what works for me, everyone is different but I will say you should at least try those vans to see how you like them
[m983yaw] (score 1, diepte 0) Check out Stand + antigrav 120$. I’m 6’4” 255 and they have given me ton of foot relief.
[m98anip] (score 1, diepte 0) Custom made insoles and a good pair of Redwings Iron Rangers
[m98e69y] (score 1, diepte 0) Sanuk
[m99t06q] (score 1, diepte 0) Go to a higher end shoe store that is known to sell shoes for comfort, where they actually measure your foot and check your arches. If you want to go the extra mile, go to a podiatrist and get fitted for a custom shoe or arch.
[m9eujd3] (score 1, diepte 0) Find a foot solutions store near you. Make an appointment for their free foot analysis. I collapsed my arches 15 years ago behind the chair. Since finding this store and wearing the proper footwear and support, based on my needs determined by the scan.  I have zero pain now. Trust me on this. Finding foot solutions changed my life.
[m9gdzbw] (score 1, diepte 0) Nike huarache
[m9k4poc] (score 1, diepte 0) SAS shoes Gore
[m981594] (score -3, diepte 0) Dunks

