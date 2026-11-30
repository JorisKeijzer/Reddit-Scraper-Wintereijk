# Label-batch batch_0184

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
Schrijf het resultaat naar `batch_0184.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: wauovd, 1e1csl9, q9pmin, 150kk1z).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD wauovd ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-07-29  SCORE: 520  REACTIES: 56
TITEL: Getting nothing but sore feet and no females after training for water spider
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ii363u2] (score 102, diepte 0) Rule 1 be attractive, rule 2 don't be unattractive. Are you in violation sir?
[ii394bt] (score 55, diepte 1 OP) No I look homeless and have the personality of a broom
[ii3936e] (score 52, diepte 1 OP) Yes. Am I gonna get fired
[ii3hths] (score 41, diepte 2) Final Written Warning.  You're on the fence, bastard!
[ii3ja9u] (score 41, diepte 0) No bitches?
[ii39ufd] (score 38, diepte 0) Not the orange vest 😭 top 5 meme I’ve seen today 🥹
[ii37oau] (score 35, diepte 0) Are you maintaining a fresh lining with a stylish haircut? Are your teeth extra white? Having white teeth will stand out when you smile or talk, greatly enhancing your success rate. Is your breath minty? Do you groom your beard or facial hair(presuming you have one?), having a rat’s nest isn’t attractive. What is the quality of your cologne? It’s bad if you apply too much. How good are you at conversations? Always have 4 saved up topics before starting the conversation so you don’t get caught twiddling your thumbs if you run out of things to discuss. There is more, but eh, work on the basics and you’ll be getting females in no time.
[ii58o12] (score 26, diepte 0) For starters don’t call women females 😭
[ii3p2as] (score 24, diepte 4) If your actually doing your job as a waterspider then that was your first mistake. 
Like damn squidward follow the technique.
[ii5c1r0] (score 24, diepte 1 OP) I’ll start addressing them as m’lady
[ii3cfqb] (score 22, diepte 0) Give it time you'll eventually transform into a natural waterspider
[ii366bd] (score 21, diepte 0) At least you guys get vests
[ii3ho0g] (score 21, diepte 2) There's still hope. Every FC has a few awkward learning ambassadors with low self esteem dying for someone to pay attention to them. No shame in low hanging fruit.
[ii5mhp4] (score 20, diepte 1) *\*Maidenless\**
[ii4v7pu] (score 20, diepte 2) As a woman who’s worked nights, can confirm
[ii4dgk6] (score 15, diepte 1) Not the women that you would want
[ii587tg] (score 14, diepte 0) That meme would be better with an Amazon logo on the wall.
[ii3knu3] (score 13, diepte 0) Does night time even have women?
[ii45qg3] (score 12, diepte 0) Honestly depends on location.  Sort center waterspiders don't come with a benefit. FC waterspiders have access to the good work to give to their target.
[ii3sdsq] (score 11, diepte 5) ![gif](giphy|QUXYcgCwvCm4cKcrI3)
[ii47pri] (score 11, diepte 6) ![gif](giphy|xkZ9ZAfdaKces)
[ii56nu7] (score 11, diepte 1) Or you dweebs can stop being thirsty and leave the poor women alone. You guys made my time at my old FC absolute hell.
[ii3npgd] (score 9, diepte 3) Straight to final? Brutal
[ii4ffu8] (score 9, diepte 1) Yes there is, we can lift a dock plate using our minds.
[ii5mtd1] (score 9, diepte 0) Ewwwwww...the misogyny
[ii5mnnm] (score 8, diepte 1) Yeah anyone that calls chicks "females" is an instant turn off for me.
[ii627ky] (score 8, diepte 1 OP) For like 5 minutes
[ii65pra] (score 8, diepte 0) ![gif](giphy|l1ug3xGEN1oZBT7qw|downsized)
[ii4t6d1] (score 7, diepte 2) I look homeless and am basically a grumpy 70 yr old in a 23 yr old body, yet I have a gf. Just talk to them like normal people (because they are), crack jokes, and ask questions; people like to laugh, and they really like to talk about themselves.
[ii3x2kz] (score 6, diepte 6) Yeah you see, just like that.
[ii38k7n] (score 6, diepte 1) 🤓 where do i sign up for advance classes Lmao gn
[ii593pd] (score 6, diepte 1) Came here to say this
[ii5cd1a] (score 5, diepte 0) No maidens, seethe, cope
[ii5jq90] (score 5, diepte 0) You had to train for Waterspider? At my FC it's just part of standard rotation and taught by default day 2
[ii624f1] (score 5, diepte 0) Y’all do water spider training ?!
[ii66q9t] (score 4, diepte 3) Ye it’s a meme ppl are taking seriously 💀 it ain’t that deep
[ii79ga3] (score 4, diepte 0) Act like you dont notice the girl you want and talk to people around her
[ii6bkdc] (score 3, diepte 2) To the docks with you! 👉
[ii4izfz] (score 3, diepte 2) 😂😂
[ii5jp0v] (score 3, diepte 1) I was thinking this!
[ii6136m] (score 3, diepte 2) I don’t think the intention of any conversation where anyone used the term females is meant to be any attempt to turn you on lol
[ii7u55h] (score 2, diepte 3) Promoted to waste management
[ii4wyyp] (score 2, diepte 0) To funny
[il25ogs] (score 2, diepte 1) What?!
Is it now offensive to call a female a female?
Where I work, there are those that are going through transition. What do you call them?
[ii5bqni] (score 2, diepte 1 OP) You may be on to something there
[ii73ya9] (score 2, diepte 4) It doesnt have ish to do with meme though
[ii73rmd] (score 2, diepte 2) No, the word “females” did!
[ii7590w] (score 2, diepte 0) Keep feeding them smalls...
[ii32hpg] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[il2o8e8] (score 1, diepte 2) Well, it isn’t offensive to call women females, it’s just in a certain context it is. It just sounds degrading especially nowadays when you have these Andrew tate fans running around thinking women are just sex toys so they call women “females” in a degrading way lol
[ii6iefc] (score 1, diepte 1) Did the meme trigger you?
[ii75dov] (score 1, diepte 1) I bet you're single a lot and divorced 3 times
[ii6vhng] (score 1, diepte 0) That’s my PA from decant
[iidtxvf] (score 1, diepte 0) LOL is this pawn shop
[iifpnfi] (score 1, diepte 0) Indeed : (
[ilbfoue] (score 1, diepte 0) iDunno bout you the warehouse I'm at got full of bad bitches
[ii77cis] (score 0, diepte 2) Are you triggered dickson?!?👀
[ii59ico] (score -6, diepte 0) 1st stop calling “Women” females
2nd mind your business, “women” may start a side convo
3rd dont look like a bum everyday
4th do you actually work?
5th do you actually work your shift every week?
6th do you even have conversation?
7th do you have game
8th and lastly, if you in every “womans” face “women” wont even bother.

=== THREAD 1e1csl9 ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-07-12  SCORE: 13  REACTIES: 56
TITEL: Drop the insoles you swear by
POST (source_id=post):
I need to replace my insoles, I don't know if it's that they're all just gonna suck or what, but I'm about 4 brands in and can't find a decent pair. The best so far have been some memory foams, so Bonus points for super squishy ones? I don't even know anymore.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lctbwtz] (score 13, diepte 3) Not free “if you are a new hire.” One free pair per year for everyone. Renews with your yearly Zappos credit.
[lct7z10] (score 10, diepte 0) if u have flat feet there is no hope for you but to double insole the zappos insoles that are 65 bucks are pretty good in my opinion
[lct98m3] (score 6, diepte 0) https://preview.redd.it/sr57paqk92cd1.jpeg?width=1440&format=pjpg&auto=webp&s=6ca0242b328becd81105bffd8b11e8a023587f01
[lctbdjw] (score 6, diepte 2) I ordered the T100 insoles, and they are shit. They are worse than the insoles that came with my safety shoes. Don't get them!
[lctfxp0] (score 6, diepte 3) To each their own. They work great for me.
[lctio91] (score 5, diepte 0) I just ordered the protalus insoles, so we'll see how they are. I've been using Dr. Scholls plantar faciitus ones, and they sucked until they were broken in. Now I have difficulty wearing anything else, because of the support the insoles give. I wore my flip flops to Dollywood recently, and I think it was miraculous that my feet weren't hurting that badly lol
[lcu0llw] (score 5, diepte 0) The superfeet green are amazing.  They are super thin but are shaped correctly to relieve pain.
[lct9hj4] (score 4, diepte 2) i believe they are called Protalus T100 insoles for 65 dollars and yes its free if u are a new hire
[lct91d4] (score 3, diepte 1) Are these the same as the ones they pushed for free? I like the support and everything they just squeak like CRAZY
[lcta2be] (score 3, diepte 3) Yeah those are what I got too, I like em, my shoes just don't. Could also be because I wear wides and I don't believe they had wide insoles
[lctaz99] (score 3, diepte 5) I swapped mine out too, never tried the stacking method but I got like tall feet and for about 20 years of my life I wore the wrong sized shoes. They say it makes a big difference to break the insoles in so after a week or 2 they should be more comfortable. I'm still holding onto my original insoles though because there wasn't anything wrong with them.
[lct9bwc] (score 3, diepte 1) Best insoles I've ever worn.
[lct9pcf] (score 3, diepte 1 OP) Okay, it can't hurt to try another brand from the approved list if I have the credit there too
[lcvfr18] (score 3, diepte 3) I thought they were hard and lumpy.  I wore them around the house for a couple of days, then a month at work.  I prefer flat memory foam.
[lctes6i] (score 3, diepte 0) I just bought the VALSOLE Heavy Duty ones on Amazon, I have high arches and 2 bunions. These are pretty great!
[lcu5lj7] (score 3, diepte 0) Timberland pro anti fatigue insoles (the original version) Been using em 4 years, they’re def worth a try. Only con is that they flatten out after 4-5 months
[lcud2dd] (score 3, diepte 0) Thorogood 125 insoles
Their hard to find but worth it
[lcv3wlj] (score 3, diepte 0) https://preview.redd.it/vx1x71h5f4cd1.jpeg?width=750&format=pjpg&auto=webp&s=1805d2cb89b3ade74e4c7cd6eb1f5caa8a6d73af

I wear this one
[lct9fvf] (score 2, diepte 1 OP) I spent my credit on some reeboks already, I got distracted by the holographic design 🤦🏼‍♀️ 
I'll check out the insoles though
[lct9jff] (score 2, diepte 2) i have a herniated disc and these insoles are worth the price
[lcta9a4] (score 2, diepte 3) Right up your alley then, as long as you haven't already tried em. Other person said they have these [Protalus T100](https://www.zappos.com/p/mens-protalus-t100-elite-insole/product/9857417) and I believe they're the same ones I've got. The plastic helps with support I feel.
[lctc41d] (score 2, diepte 2) Yeah the squeaking is annoying, brings attention to you when you're walking by people 🤣🤣 but I can vouch and say they've been pretty good so far.
[lcwvf1a] (score 2, diepte 4) Hard as rocks for me too
[lctbed4] (score 2, diepte 0) Protalus T100
[lctt4z1] (score 2, diepte 0) I went to Walmart and got the orthodox that helped.
[lcu4xec] (score 2, diepte 0) Do you know your arch type for starters?
[lcu5vmt] (score 2, diepte 0) I recommend the protalus ones you get for free
[lculdz3] (score 2, diepte 0) I tried the Protalus ones and couldn’t use it for a week. I’ve always liked superfeet green and powerstep pinnacle maxx. I have flat feet and need arch support. I don’t have feet pain when using the powerstep now.
[lcun96d] (score 2, diepte 0) I have flat feet. I went to the podiatrist for what I thought was plantar fasciitis, but is in fact tendinitis. She said superfeets insoles for flat feet were better for me than the portalus ones, she said they are more supportive. I have used both in my shoes and the superfeet ones do feel better. They are $50 through her, more elsewhere, but when I ordered my shoes and insoles, they are now an option. Also, you want shoes with firm bottoms that don’t bend easily.
[lcuq5k8] (score 2, diepte 0) If you don’t like the protus ones that we have the credit for these two were really nice and affordable. I 2 pairs of shoes and the two different insoles and alternated the shoes to work in and it was quite comfortable

https://preview.redd.it/tvu0xz4t14cd1.jpeg?width=992&format=pjpg&auto=webp&s=e372e4287b1c473ff6da77141c654f579552f3b9
[lcurn6i] (score 2, diepte 0) I have orthotics because I have flat feet. They helped with back pain amongst other things.

I also put some gel insoles in the shoes. It made a world of difference.
[lcut1qe] (score 2, diepte 0) Not free ones but power step pinnacle plus has a super high arch and is the only thing that helps me. I spent my own money on the Protalus before free Zappos was a thing and they did nothing for me, unfortunately. I used those until I could get custom ones from the dr.
[lcut5ic] (score 2, diepte 0) I wear the new balance shoes, and I go to the new balance store and get the insoles there. 65$ same amount as the ones that they are promoting, they are awful. Took them out two hours into my shift.
[lcv0014] (score 2, diepte 0) https://preview.redd.it/rddbct5gb4cd1.png?width=720&format=pjpg&auto=webp&s=5c1705a1b6747babe31b94d533aeaaca0d31b123

These have been great in multiple different shoes over the course of the past year and change. I'm on my 2nd pair of them so far. 6-8 months and you'll want to get a new pair. The protalus insoles were not the vibe for my feet. I tried them, didn't even make it through a whole shift with them. They wrecked my dogs in less than 10hrs lol.

For reference I'm on the outbound dock, and I'll typically do nearly 30k steps a shift.
[ld09lw5] (score 2, diepte 1 OP) Yeah my eyes lit up when I saw those on Amazon 😭
[lcv6q5b] (score 2, diepte 0) Powerstep comfortlast has been the best I’ve used, protalus t100 isn’t bad either we get them free at my fc once a year so I’ve been using them
[lcvi7jo] (score 2, diepte 0) I just got the $65 Protalus insoles. Paid for by Amazon. Pretty impressive for an insole, I will say, and my feet don't ache nearly as much.
[lcvnaz4] (score 2, diepte 0) Dude I just ended up buying a couple pairs of Brunt boots (Marin I believe). They’re comfortable as hell and actually look really good too! I’ve had them for a year now and no issues. I really bad feet issues so normally I have to wear or use expensive orthopedic insoles
[lcvrprz] (score 2, diepte 0) https://preview.redd.it/rqb7ubd825cd1.jpeg?width=750&format=pjpg&auto=webp&s=adb8e1b096825fcdb49d1c32bd8a8bcf15335c4c
[lcvsxc4] (score 2, diepte 0) Keen K20 cushion are the best for me and only $22 with the zappos discount. Waaay better than the free ones
[lcvzerz] (score 2, diepte 0) https://preview.redd.it/ibirdfut95cd1.jpeg?width=1812&format=pjpg&auto=webp&s=e16726cde2d4a6311214093836710e7c7fbb82b4

I've tried a hell of a lot of different ones. Only ones that have worked for me. I have no foot issues with these.
[lcw0nu9] (score 2, diepte 0) Superfeet i think I got the orange and airplus work good but they won't save you from all foot issues. Get some leukotape and cover those hot spots before they get blistered. Kinesiology tape i have heard works good too.
[lct2via] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[lwu2hrt] (score 1, diepte 2) Memory foam just allows your foot to stay in the same bad position it was already in. avoid memory foam if you can. Something stiffer is better for the hours we pull.
[lctidy1] (score 1, diepte 3) I've been working at Amazon for 8 months now. My AM told me that we get 1 site credit and 1 insole credit a year, or every 6 months. Can't remember which. But he said that he didn't use his last insole credit, so this time, he got 2 pair. He recommends the protalus
[lonb9wo] (score 1, diepte 4) Most ams sit on their ass while typing or writing shit, I wouldn't trust an AM with my life.
[loo3ihm] (score 1, diepte 5) This one was ok. Wouldn't trust him with my life, but for a sore credit yeah. He also left like 3 weeks after this
[lopdm1s] (score 1, diepte 6) Fair enough
[lctkdvs] (score 1, diepte 3) This are God send for my high arch homies like myself. There also free every year through renewal.
[lct9upw] (score 1, diepte 3) I was just curious if there were better ones than what they pushed. Sorry to hear about your disc, fortunately I've only got a little bit of compression, nothing to write home about yet
[lct9rxq] (score 1, diepte 2 OP) Wait that sounds like a selling point to me
[lctamo2] (score 1, diepte 4 OP) I'm pretty sure the protalius were the ones I got initially with my credit, and they felt rough for me, but now I'm seeing in reviews people layered them on the original insole instead of swapping. I normally take the original insoles out so I'm thinking I'll try again. Just have to dig under the seats in my car to find them 🥲
[lct9mb9] (score 1, diepte 1 OP) I have unreasonably high arches, and weirdly enough the insoles with high arch support throw me off, I start stumbling like I'm drunk 😭
Idk I know there were a few brands to choose from for the insoles credit, the one I chose was rock hard and not in a good way lol. The compression socks were heavenly though
[lcv47rq] (score 1, diepte 1) I got custom made ones from an orthopedic place
[lqyouis] (score 1, diepte 1) Those insoles are nothing better than Dr. Scholl's. I would recommend Stride, it's $100 but actually made from a podiatrist who will meet with you directly.
[lcuyqaw] (score 1, diepte 1 OP) Man I saw those on Amazon last night, thick as fuck Boi 🥲🥹
[lklwkaa] (score 1, diepte 2) Just got a pair this week. Love them
 They look thicker than in photos
[llxs1y8] (score 1, diepte 1) I believe I have the same things and definitely taking a trip to the podiatrist to confirm what my flat feet are doing. I’m in so much pain even after 3 hours. Do you recommend a good shoe with firm bottoms? I know most of my shoes are trash and the steel toes are killing me too.
[lcuz9nw] (score 1, diepte 1 OP) Yeah I saved some Dr. Scholls last night, since the last pair that gave me most benefit was that brand. I just worry that the gel and memory foam bs is making it more difficult for me to transition to a better long term insole. I work rt 12s so I'm pounding through the memory foam
[lcyh8r7] (score 1, diepte 2) I don’t think there are really any insoles made to take the constant beating of working these shifts, nor would it be very business savvy for any company to make an insole that lasts forever. Kinda antithetical to capitalism.
[llxsf8x] (score 1, diepte 2) Omg these in my cart and I work outbound dock too with flat feet and I’m struggling to make it the 12hrs 3x a week. About to order these now
[lxn9wl2] (score 1, diepte 3) Did these work out well for you if you got them?
[lxwwpv0] (score 1, diepte 3) They still holding up
[lcv2o4m] (score 1, diepte 0) Curex
[lcvrmem] (score 1, diepte 0) easyfeet.
[ld10twe] (score 1, diepte 1 OP) Yeah wellness gave me a wad of k tape I've been using, that was a nice haul
[ldnqm4f] (score 1, diepte 0) Oh yessss. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable. personally i think the gel/squishy ones are trash.
[lwu2a8u] (score 1, diepte 1) Molding to your feet is so bad though. If you already have a foot issue, it just lets your foot stay in the bad same position. And the cork compresses and will fail under the weight pretty quickly.
[les9140] (score 1, diepte 0) Well, if it is free from zappos-amazon program, the $65 one is no brainer first. And at the same level of price, if you have flat foot or plantar fasciitis, I would try some affordable custom insoles, like SprinSole, they have amazon and own web store. Tried once, pretty decent
[ljqm9gc] (score 1, diepte 0) You might have gotten some indoles already but go to a running store and they san your feet. I just got some and i am going to see how long they last or if they work.
[lqwyo6x] (score 1, diepte 0) Akusoli
[luc2q3l] (score 1, diepte 0) Akusoli <3
[ly84vie] (score 1, diepte 0 OP) I love that this thread is still alive and kicking...the never ending peril of foot pain. Have I read every comment? Yes. Have I instead miserable through forgetting to order new insoles? Also yes. I'm just going to call it the right of passage.
[lct6yd8] (score -1, diepte 0) Skecher shoes have memory insoles and work shoes which you can purchase them for work.

=== THREAD q9pmin ===
SUBREDDIT: r/Construction
DATUM: 2021-10-17  SCORE: 57  REACTIES: 56
TITEL: I've been seeing lots of posts on workboots but what about insoles
POST (source_id=post):
I've been seeing so many posts about boots and most of the best options are quite expensive what are a good pair of Insoles to make our cheap boots a little nicer?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hgy1jlj] (score 16, diepte 0) I wear Thorogoods with Superfeet insoles. People make great boots, people make great insoles. Highly recommend the insoles upgrade
[hgxx8x8] (score 15, diepte 0) I strongly believe treating your feet right  ! I wear Redwings. I will never work in a pair of timberline boots been there done that big mistake.
[hgy884o] (score 14, diepte 0) I have high arches and tried a lot of supports before getting ones from the good feet store. They’re are really pricey, like over $200 but I’ve had for 7 years and they totally resolved my foot pain so I think they’re worth it.
[hgxp3pg] (score 11, diepte 0) Don't buy the cheap boots. Get a nice pair of Redwings, so you're not only getting the proper front/back size but also customizing width to match your feet. Then get the redwing insoles that shape to your arch. Spend $350 now on a pair of boots that'll last at least a few years to save money later that you'll lose from foot problems caused by cheap boots. You start missing work years down the road because you didn't take care of your feet it'll cost you a whole lot more than what a nice pair of boots will run you.
[hgy3sv4] (score 9, diepte 0) Suuuuper feet
[hgy2ku8] (score 8, diepte 1) +1 for Superfeet
[hgy5i2x] (score 8, diepte 0) The insoles in my Timberland boondocks are so good I started buying them separately for my other shoes
[hgy10e1] (score 7, diepte 2) Ive worn redwings (Irish setters) for 5 years now. They only last me about a year but theyre much more comfortable than my damn nikes. Ive hit 10k steps in a day with those things. At the end of the day my feet are not tired- which is damn amazing- Though I do add a second insole over the stock ones. 

Ive gone through georgia boot timberland sears boots payless boots (actually lasted 3 months for 40 bucks) and most popular other popular brands. 

If redwings dont work for you try a different model or another boot maker. Find what work for your foot. Dont waste time hating on brands and find what works. Thats why we have options.
[hgz60zv] (score 6, diepte 3) Thorogood Boots . They have been making work boots Since 1862.
[hgzlzoy] (score 6, diepte 4) I second Thorogood. I used to wear Redwing for years. The last time I went to buy some, I asked where the usa made work boots are. The store clerk explained only their traditional boot (which is very much not a work boot) is made in the usa anymore. So, why are they still asking $250? At any rate, I switched over to Thorogood and never looked back. They are, by far, the most comfortable out of the box boot I've ever worn, requiring precisely zero break in period and they're made in the USA. Some are even Union made, which is nice. Plus, they last just as long (if not longer) than any Redwing I've worn.
[hgxrkvu] (score 5, diepte 1 OP) Yea I guess it's about time to invest in a good pair my company was providing boots before so I never looked into getting a nice pair
[hgy3efr] (score 5, diepte 2) Invest in good boots. You’ll never go back.
[hgy1cap] (score 5, diepte 2) I'm a woeking contractor and walk all day at home depot amd the next day doing a full demo amd the following week doing roofing. Redwings work for me but you have to find the model that works for your foot. 

It'll take years but you must try different models and brands as well. If youre young a few years will fly by with different boots.

But the day you find the best fitting boot you'll be set for life man. Theres nothing more joyful than not worrying about your feet.
[hgyey0p] (score 5, diepte 1 OP) I have the same problem I have orthotics in my benefits so maybe it will be covered
[hgz84mo] (score 4, diepte 2) If you use something 8+ hours a day, always spend the extra money to buy a high quality product (tools, boots, mattress...).  Good boots are worth their weight in gold, it's not just your feet, a lot of back pain can come from being on your feet all day in cheap boots.
[hgxy72h] (score 4, diepte 1 OP) Seems like Redwings are the way any suggestions? Im pretty tough on boots
[hgy2dmr] (score 4, diepte 0) I wear Redwing boots and have used the Redwing insoles I purchased from them.  I really liked them.  I have been using SuperFeet insoles the last couple years and love them!  I think you are good either way.
[hgz5puu] (score 3, diepte 2) Well there’s a wide variety of boot styles that they have just described what type of work terrain that you’re gonna be on . Then let them size you up correctly. If you’re in the union they’ll give you an discount. Oh just so you know that Redwings has their own insoles that are very : well let’s just say I haven’t had any issues with!! I been buying their boots since 1996 and if for any reason you not satisfied take em back. Oh there’s another Brand of boot that’s just as good as Redwing, that would be Throuogood boots USA.   They make a damn good work boots for construction workers. Check them out as well.
[hh0tndw] (score 3, diepte 5) When you do find an good pair of work boots that comes with great pair of insoles those 10 hrs. And 12 hours work days won’t be so hard on your feet 🦶🏽. Yes it might sting some meaning the cost but it will be worth it in the long run.
[hgz6kwc] (score 3, diepte 2) It depends on your trade. Irish Setters look nice abs feel great. They are an “inexpensive” way to get into the Red Wings brand. I supply my entire team with those.
[hgz91ee] (score 3, diepte 2) Most "big name" work boot companies (redwing, timberland, keen, danner, ect...) make a good boot. Personally I prefer Keen and Danner to Redwing, but each guy is going to have a preference based on their experience.


 The big things to looks for i a work boot are minimal stitching (stitches are a failure point, the less stitches/more continuous the leather the longer the boot will last), waterproof and vibram soles.
[hh0ssc9] (score 3, diepte 3) I totally agree with you opinion on your statement. I’ve never tried boots by Danner  and never heard of knees boots 🥾. But you’re definitely on point about how the boot should be stitch.💯👍🏾
[hgy2yvt] (score 3, diepte 0) I don't know if they're popular in other places, but here they're are Dr. Scholls machines that map your feet. Then they have several different numbered inserts and make a recommendation based on your feet. I think the inserts are around $70 but totally worth it
[hgy37m1] (score 3, diepte 0) Ten years as a white hard hat (so not terribly hard on my Georgia steel toes that I got as an intern) but I started wearing thick woolen socks recently and they are an absolute game changer
[hgz7izt] (score 3, diepte 1) These boots are indestructible
[hgzxsh4] (score 3, diepte 0) Orthotics with darn tough socks.  Any Marino wool will do, but darn tough are the best I have found.  As a bonus if you lose one of them they'll just give you a whole new pair.
[hgy68eb] (score 2, diepte 2) https://c.tenor.com/CkASCfIfaWIAAAAd/the-dude-yeah-well-you-know-thats-just-like-your-opinion-man.gif
[hgxrttz] (score 2, diepte 0) I like pedag (German) with a real thick pair of Dr Scolls gel or similar. below
[hgxv5nq] (score 2, diepte 0) i love the Justin moccasins
[hgz790w] (score 2, diepte 1) I'll never buy a pair of redwings again.

They completely fell apart in 9 months.

The only thing that lasted was the American flag for the shoe lace
[hgy4ft9] (score 2, diepte 0) Descent pair of thick socks and I’m happy with the soles the boots originally come with
[hgyad9p] (score 2, diepte 0) Silicone heel wedges. Like stepping down on a cloud. Nuff said
[hgymfqu] (score 2, diepte 0) Where is the Danner love? Get yourself a pair of well-fitted Danner Wellington’s and your life will never be the same. Laces are for peasants lol. All respect due to peasants of course…
[hgz816b] (score 2, diepte 0) I retired from contracting and went to work at a lumberyard. Now I do a lot more walking (but much less exhausting work) and developed plantar fasciitis which shows up as heel pain.

I've always used inserts in my work boots but I guess heel wedges work better for this problem.

I'll throw in that if anyone has athletes foot it helps to switch off between two pairs of boots to let them dry out better.

Wearing two pairs of socks helps with blisters too but you should wear the number and types of socks when trying on new boots so you can be sure they fit well.
[hgzaha0] (score 2, diepte 0) Did Pipefitting, welding and plumbing.  Then came home and did farm and ranch.  Now retired.  I tried Whites, Red Wing, all of them for many years.  15 years ago I needed a pair real bad as I forgot them at home and was in Nevada for a hunt.  Bought CAT boots and they lasted 12 years, wore them daily for 15 to 18 hours and man those are the best I ever had.  similar to https://www.catfootwear.com/US/en/excavator-xl-8-inch-waterproof-thinsulate-composite-toe-work-boot/32606M.html?dwvar_32606M_color=P90996#cgid=mens-work-safety-toe&start=1

Paired with Dr. Scholl's, for me, the most comfy, protective,and longest lasting boot.  Great in the winter or hot summer.  Need to find that style again and haven't found them.

I'll add there were never any hot spots from being new to old.  Over the use of the boot, I never had callouses again.
[iwoknem] (score 2, diepte 1) I worked with a guy years ago that had a pair of cat boots exactly like you are talking about, he said he had been wearing them for 10 years at that point and they were still holding up. Sadly the newer boots are not anything like these older versions.
[hh01hwm] (score 2, diepte 1 OP) I've got the benefits for it so might as well get them
[hgzx64b] (score 2, diepte 0) Spenco red running/walking insoles, I’m a big guy and have worked on concrete floors walking miles a day.  They are pricey, but I’ve had a pair for three boots.
[hh0ge2f] (score 2, diepte 0) You can get custom ones at the chiropractor and have insurance cover it usually.  $$$$$$$
[hh0qj2f] (score 2, diepte 0) I like these.

https://www.amazon.com/Timberland-PRO-Fatigue-Technology-Replacement/dp/B009R9EJO8?&linkCode=sl1&tag=workboot-20&linkId=10844c908110d7b89fb277aafaf283ca&language=en\_US&ref\_=as\_li\_ss\_tl
[hh0tzwo] (score 2, diepte 0) YES!!! I think insoles are even more important than the shoes them selves.  Proper arch support makes a huge difference. Keeps your feet and legs aligned and absorbs shock. Big fan of this brand called [Fulton](https://walkfulton.com) \- that has insoles made from cork, so they mold to your arch - totally got rid of all of my back pain. Also way cheaper than custom orthotics, or than new boots. Seriously game changers. Oh they also accept FSA/HSA
[hh0u1tj] (score 2, diepte 0) My father in law sells and repairs shoes, but also makes custom orthotics, so I have an unfair advantage. Normally, they cost almost as much as the boots, but I'm pretty sure he warranties them for 5 years, and they made a whole world of difference. Feel free to send a DM if you're near Philly.
[hgyxsg1] (score 1, diepte 2) you're not wrong. i've had mine for 1/2 a year now and not at all impressed.

judging by the posts i've seen in the past, people here regularly buy boots for $50 so it's no wonder they think red wings are an amazing upgrade.
[ivqnu6o] (score 1, diepte 5) I wear their traditional heritage boots for work. They're literally designed exactly the same as the thorogood American heritage that ARE designed for work. Except better quality. It's ridiculous. Never understand why people say you can't use redwing heritage for work.
[ivqz1pd] (score 1, diepte 6) If I'm not mistaken, the Redwing Heritage line (at least, the ones not for work) have flat leather soles.
[hgz7ber] (score 1, diepte 2) I was not impressed with the durability for the price. I won't buy them again
[ivqslu7] (score 1, diepte 3) Are you saying Im lying?
[hgz1ciq] (score 1, diepte 1) I like the Thorogood insoles. I tried super feet but did not like them at all.
[hgyf03o] (score 1, diepte 1 OP) I'll have to try them I keep hearing good things
[hgyi2gn] (score 1, diepte 0) I have foot problems so I got measured out and got custom plastic inserts from my podiatrist. However another doctor of mine told me that the data and studies suggest that the generic $90 plastic inserts that you can also get from the podiatrist will give you the same benefits, and that essentially all that companies like goodfeet do is sell you these at a huge markup. 

If you don’t have foot problems, it seems like there’s plenty of gooother suggestions
[hgyoidk] (score 1, diepte 0) Dewalt inner soles from screwfix have worked amazingly for me!
[hgyzd1k] (score 1, diepte 0) i havent needed insoles since i left Timberland. Keen is a really good brand. strong ang comfortable..
[hgz7avp] (score 1, diepte 0) I use these:

Sole Active Medium Volume Footbed Insoles with Met Pad for Men and Women https://www.amazon.ca/dp/B07MGKC9FB/ref=cm_sw_r_apan_glt_i_C258FTZSD162S76SMAAZ?_encoding=UTF8&psc=1

Podiatrist recommended them and after a couple weeks of wearing them my foot pain was a lot more manageable.
[hgz9f8u] (score 1, diepte 0) I bought the in soles in my boots from redwing. 
I think they only have memory foam and another kind.
I got the other kind. $75
[hgzab5z] (score 1, diepte 0) I use the SOLE thick with metatarsal pads.
[hgzbqo7] (score 1, diepte 0) I got orthopedic work boots once. Best $500 spent.  Felt like walking on air. Only mistake was that it was heavy,but felt light walking on it because of custom insoles weirdly.
[hgzd8ov] (score 1, diepte 0) dr.sholes up in dis bitch. i’m jellin!
[hgzfiam] (score 1, diepte 0) Like others have said, Superfeet are nice. But they didn't do it for me. 

On the other hand, I cannot speak highly enough about Keen's K20 insoles, especially when paired with (Keen) boots that fit properly.
[hgzfron] (score 1, diepte 0) I use the Dr. Scholes machine at Walmart, in the shoe section, to pick out my insoles.  I've had great luck with them.  

I've bought the $600 insoles from the Good Feet Store, and I can't tell a difference between those and the $50 pair from Walmart.
[ivqo17f] (score 0, diepte 2) Sure..
[hgxwsu8] (score -10, diepte 1) Sorry to burst your bubble but Redwings are shit

=== THREAD 150kk1z ===
SUBREDDIT: r/Barber
DATUM: 2023-07-15  SCORE: 10  REACTIES: 56
TITEL: Barber shoe suggestions
POST (source_id=post):
My male barber’s birthday is coming up and I am wanting to get him a comfortable pair of shoes to barber in. He always talks about how his feet hurt in his current shoes because of the cushioning/etc. Can anyone give a suggestion for a good pair of standing shoes to barber in?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[js4b21g] (score 9, diepte 0) New balance 2002r, 990 v3-6
[js3spi1] (score 8, diepte 0) Crocs
[js3th29] (score 7, diepte 0) Hoka
[js4h6e8] (score 6, diepte 0) Ultraboost. Could never do any job that involves standing again without them.
[js44fi9] (score 4, diepte 2) Where do you put your jibbitz?
[js3ujss] (score 4, diepte 0) I would find out if he needs flat footed shoes or shoes with an arch support. I’m flat footed so Vans are the most comfortable when I’m just standing on my feet all day.
[js3tlgn] (score 3, diepte 3) With Red Wing Shoes insoles. Like walking on clouds made of angel feathers.
[js59vyw] (score 3, diepte 1) Came here to say that some arch support insoles might be all he needs.
[js3woiz] (score 3, diepte 0) huraches comfortable asf to me . I mostly use them for hard labor tho, so that’s even better.
[js46pu2] (score 3, diepte 0) Been wearing zero drop wide toe box shoes. (Lems Boulder boot)Standing all day, feet wanna spread out. If you don’t want the zero drop; get something t wide toe boxed
[js50nh4] (score 3, diepte 0) Sketchers are surprisingly comfortable.
[js9v2ry] (score 3, diepte 2) I have these with the extra large toe box. Definitely yes, it looks like I walked through snow after I scissor cut an older gentleman.
[js5e0hd] (score 3, diepte 0) That's an exceptionally kind gesture. 

We can tell you what works for us (Danner Bull Run Moc Toe for me) but that might not be for him and shoe companies sizes aren't always the same. Consider tipping him whatever amount you were planning on spending and tell him what it's for.
[js3q0am] (score 2, diepte 0) Rockport.
[js447zd] (score 2, diepte 1) Croc Bistros specifically. They don't have holes so they don't fill up with hair.
[js5atyc] (score 2, diepte 1) I was gonna say exactly this lol I wear vans daily to work rare occasions I'll wear converse but that's like 3xs a year lol #flatfootproblems
[js4cw1s] (score 2, diepte 1) Happy birthday, I got you an anti-fatigue mat
[js4wtcb] (score 2, diepte 2) Like a pair of comfy work shoes is a flashier birthday present?
[jsco8ag] (score 2, diepte 3) That’s some real bday love from your boss!
[js4n56g] (score 2, diepte 0) Ultra boost, crocs. Not shoes , but maybe a good mat too for his station. They help just as much as a good pair of shoes
[jsadyvo] (score 2, diepte 2) I pretty much exclusively wear 1460 boots. I have a few pairs that I go between.
[js5jtl3] (score 2, diepte 1) Yep. Sketcher walking shoes change lives
[js9sbuf] (score 2, diepte 1) I currently wear Brooks Ghosts all the time. I was curious about wearing them for barbering. The mesh style fabric, does it catch hair splinters easily? I start school next month and I’m wondering if I should get something different.
[js5k07n] (score 2, diepte 1) Great idea, I’d follow this advice OP
[js6dbkc] (score 2, diepte 3 OP) Yes, I’ve been seeing him for about 11 years so he and I are very connected. I feel like if I tipped him money for the shoes he’d be tempted to not use it on the shoes. I may just ask him what kind of shoe support works best for him.
[js3qhji] (score 1, diepte 1 OP) Any particular shoe from them you recommend?
[js3rxt7] (score 1, diepte 2) Braylon Apron toe Oxford’s or similar.
[js46i5n] (score 1, diepte 3) 💀💀💀
[kgtet9f] (score 1, diepte 2) How badly do your feet sweat without any holes? I'm tempted at getting crocs cuz I heard nothing but positive things except 

- the ones with holes get filled with hair (my Ultraboost 21 knitted tops are basically velcro smh)

- feet don't breathe enough in the no-holes crocs
[kgthl1k] (score 1, diepte 3) They're not bad. The comfort and convenience outweighs the somewhat sweatier socks at the end of the day. For an extra few bucks they sell the Bistro Vent with mesh vents in the sides.
[js4ke3o] (score 1, diepte 1) This is the one 👌 i bought one pair for work, and now it's all i wear 😭
[js406uw] (score 1, diepte 0) What I really want to know from this thread is what do you all wear that doesn’t get hair embedded so badly? My adidas are so comfortable but absolutely trashed with hair to the point I have to leave them at work cause they look gross. I’ve tried vacuuming and lint rolling them.
[js4lspf] (score 1, diepte 1) Have you tried crocs? They're dishwasher safe.
[js44c2j] (score 1, diepte 0) I double up on anti-fatigue mats and don't have to care about my shoe choice anymore.
[js9ujcx] (score 1, diepte 2) Show up with $200 1” thick rhino mat and they wouldn’t say no.
[js7xxya] (score 1, diepte 1) Altra also makes incredibly comfortable zero drop sneakers with a wide toe box.
[js8zxk4] (score 1, diepte 1) Yes! I think people don’t realize especially standing on your feet you need room for toes to spread
[js4coak] (score 1, diepte 0) Vans UltraRange. Very comfortable with some style.
[js4mwx0] (score 1, diepte 1) Agreed
[js4ttnd] (score 1, diepte 0) I wear Doc Martens every day. Easy to stand in, super comfortable and completely hair resistant.
[js9sf8p] (score 1, diepte 1) Which style do you wear? I’ve got a pair of boots but I was looking at maybe getting some oxfords.
[js8nfd4] (score 1, diepte 1) I bought a pair of sketchers, couple days in, on my feet all day.  Not really enjoying them unfortunately.
[js52psp] (score 1, diepte 0) Saloman
[js5dldx] (score 1, diepte 0) Sketchers, Hokas or Brooks. 

I have Yeezys and dunks but I don’t wear them to work.
[js5kgnn] (score 1, diepte 2) I'd be absolutely floored if a regular was this thoughtful.
[js5ehke] (score 1, diepte 0) I like Sketchers

Memed on as they are, they are built for comfort
[js5gg0f] (score 1, diepte 0) The worssst shoes I’ve cut in for my  back and feet are converse, yeezy boost 700 and dunks are okay but toward the end of the day I start getting a dull ache 
The best are foam runners crocs and adidas ozweegos I’m 6,2 I find been elevated slightly takes some of the strain off my back but if I’m to elevated or perfectly flat it can get unbearably painful..
[js5h716] (score 1, diepte 0) On Running Cloud
[js5wfos] (score 1, diepte 0) Blundstones
[js5z932] (score 1, diepte 0) Walking Co has some nice insoles called Abeo
[js6klrs] (score 1, diepte 0) look at food service footwear.  also Oofas recovery footwear is awesome.
[js6kzev] (score 1, diepte 0) I, m a barber and I suffered a lot from Plantar Facitis when I wore flat sole shoes. Better to wear a shoe with a slight raised heel as it stretches your achillies heels
[js9cr9a] (score 1, diepte 0) I’m getting a pair of Sas shoes as soon as I get free time. Function/form
[jsdtsn6] (score 1, diepte 0) OOFOS mocs. They wear out fast but they are what I rely on after 3 decades
[js3te0p] (score 0, diepte 0) If no price limit, yeezy 700s. V1
[js4zxl7] (score 0, diepte 3) Maybe not flashier, but more personal… you have to assess size, style, etc.  both show concern for well being, but you definitely have to  have known a person for a bit to try to buy them a pair of shoes.
[js5bo2i] (score 0, diepte 0) Reeboks

