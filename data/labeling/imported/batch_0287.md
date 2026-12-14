# Label-batch batch_0287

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
Schrijf het resultaat naar `batch_0287.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1ryb9co, 367avn, 1q8baxl, 5qrqiy).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ryb9co ===
SUBREDDIT: r/weddingplanning
DATUM: 2026-03-19  SCORE: 22  REACTIES: 57
TITEL: Did anyone actually use their "backup" shoes?
POST (source_id=post):
I’m about to pull the trigger on some gorgeous (but very tall) heels for the ceremony, and I’m 100% planning on switching to sneakers for the reception.

But honestly, did you guys actually end up changing? Or were you having too much fun to even care that your feet were dying?

I’m worried I’ll buy the backup pair and then just forget they even exist in the trunk of the car.

Would love to hear if it was worth it, or if I should just find more comfortable main shoes!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[obdedxq] (score 45, diepte 0) I’ve seen friends change into the back up shoes. Probably ultimately worth it to save the foot pain and be able to move and dance but they generally ended up tripping on their dresses and generally struggling with the extra length. I personally think it makes the most sense to wear a pair of shoes that’s comfortable for the whole day or at a minimum, change into shoes the same height as your main shoes.
[obdd5kr] (score 36, diepte 0) As someone who didn't have back-up shoes, I absolutely wish I had planned for them -- and would have used them if I had a pair. 

My feet were in so much pain from my shoes after the ceremony and first dances that I ended up taking them off and dancing barefoot for the last part of the reception. Totally t@cky, but I just couldn't bear it. And I had gnarly blisters for at least a month afterward.
[obdysz2] (score 17, diepte 1) This is why I went with platform sneakers for my backup shoes! I lost probably an inch of height but not enough to be tripping over my dress or anything.
[obd7ye4] (score 11, diepte 0) I just wore sneakers for the entire thing 😬
[obdg298] (score 11, diepte 0) I'd get more comfortable shoes to begin with, even if you do plan to change shoes later. Unless you have a shorter reception dress, when you get your dress hemmed for those very high heels and then change, it will be too long for your sneakers. Even platform sneakers are not going to be anywhere near as tall as 4" heels or greater. The last thing you want is for your dress to drag on the ground when you dance. It's a tripping hazard.
[obd7ifx] (score 10, diepte 0) I think it depends on how you manage with heels at other social gatherings. If you can't manage with high heels after a while, then Id suggest keeping your comfortable shoes handy. It would suck for your reception to be dampened because your feet hurt.
[obdicyj] (score 9, diepte 0) I switched into sneakers after the first dances, and I'm SO glad I did! My heels were comfortable for the morning, picture session, and ceremony, but I knew I wanted to dance a lot and I don't love heels for that. I got some bedazzled sneakers that I changed into after I danced with my dad, and I was able to tear it up on the dance floor with them all night.
[obdaq5c] (score 6, diepte 0) Never seen this. But do what works for you.  Are the heels comfortable or just for looks? You need to have the dress altered for flats so you don't trip if you plan to change. Don't leave shoes in the car..bring them inside with all other stuff.
[obe4cv7] (score 5, diepte 1) Same. My fancy wedding shoes were killing me after like 2 hours and I wished I had backup shoes. I ended up changing into the sandals I wore to the bridal suite, which wasn't the end of the world, but it would have been nice to have comfy white shoes.
[obdazpv] (score 4, diepte 0) i also have backup sneakers. my shoes are massive platforms (i like to be tall lol) but i think if i even tried to dance in them, i would break an ankle. so i'm DEFINITELY going to switch out as soon as the ceremony is over and play it safe! remember to bring socks if you decide to go with the backups!!
[obdulcm] (score 4, diepte 0) 100% changed into my backup shoes during the reception for dancing!!!! I used Birdie mules (white velvet with a jeweled strap) and they were perfect.
[obdwf2r] (score 3, diepte 1) That's what happened to me. I brought backup shoes but immediately started tripping over my hem, and decided I could tough out the heels for another hour lol.
[obe2kbd] (score 3, diepte 0) For this very reason I decided to just go with a lower block heel to wear all day because I knew I was going to be way too busy to change out of them. I can’t tolerate heels taller than 3 inches. Also with dress alterations, there couldn’t be a huge difference in height between my ceremony/reception shoes anyways so that also ultimately made me just choose one shoe and stick with it
[obe4tup] (score 3, diepte 0) I switched into backup flats for my after party! and thank god
[obdhbp4] (score 2, diepte 0) It's not a bad idea to have a backup if you're wearing heels. I spent most of my reception barefoot, which to be fair is my natural state. Just make sure they have the right lift to match your dress hemming or you'll be stepping on it all night.
[obdrhcu] (score 2, diepte 0) I had kitten heels for first look, ceremony, pics, and dances. Then I immediately put my Birkenstock sandals on for the rest of the day.
[obdu3t4] (score 2, diepte 0) Yes! I loved my wedding shoes, but they absolutely killed my feet by the time photos were done. I actually had a second pair of heels that I changed into fit the dinner/beginning of the reception, then put on comfy shoes for the rest of the night.
[obduswi] (score 2, diepte 0) You mean the slippers my parents brought for me that said "I do" on them because of an inside joke? Yes. I wore them and made sure the photographer took photos. Lol.


But seriously, I did notice my feet hurt but that's because gravel got into the straps. I was grateful for other shoes.
[obdwjwu] (score 2, diepte 0) Haven’t had my wedding yet but I have back up shoes. I’ve brought back up shoes as a guest lol, so I know they’ll be used.
[obdz9au] (score 2, diepte 0) Oh I changed my shoes. 100% recommend bringing an extra pair
[obdzd88] (score 2, diepte 0) Oh I switched immediately after the first dance. I got these white vans with pearls all
Over them. Also changed into a mini white dress. It was super cute with the vans and I was able to dance the night away.
[obdzv57] (score 2, diepte 0) I changed into my backup shoes and backup dress soon after we got to the reception. Like you I was worried I wouldn't wear them, but I was so uncomfortable that I couldn't eat until I changed. So so glad I did.
[obe48hj] (score 2, diepte 0) At one point I took my heels off and ran around barefoot. But I never had a desire to go find different shoes
[obe6k67] (score 2, diepte 0) For my first wedding I wore heels for the ceremony and changed into Isotoner ballet slippers during the reception. Because my dress was hemmed to the height of my (2”) heels, I ended up slipping all around the dance floor. (Alcohol was likely a contributing factor, too, to be fair!)

I refuse to wear even slightly uncomfortable shoes anymore, regardless of how good they look, so for my 2nd wedding, I just wore comfy (and cute) ballet flats all day. It was a much better choice. If your dress is long, literally no one will notice anyway unless you lift up your skirt to show them off.
[obf1vc4] (score 2, diepte 0) I’m a wedding planner and 75% of the weddings I have the brides are dying to get out of their ‘fancy’ shoes. I almost always end up running and grabbing the comfy shoes earlier than planned. Half of them don’t even make it through their first dance in the fancy shoes before they give up. Comfort is more important - most people won’t even see your feet and you want to be comfortable enough to walk around and dance with everyone all night! 

If you can manage to find a different pair of ceremony shoes you can love that aren’t as high I would go that route - if your dress is hemmed for a crazy high heel you’ll be tripping on it once they come off and you’ll definitely want them off. It’s a long day!!
[obe9ph4] (score 1, diepte 1) I bought a pair of very supportive but still pretty kitten heel ankle boots last minute when I sprained my foot a week before the wedding!
[obdsrfy] (score 1, diepte 0) I was barefoot from pictures until I had to walk to the car…woops
[obdyfj8] (score 1, diepte 0) I did! I got some blinged out betsey johnson sneakers! Platform so I didn't lose too much height. I'm usually totally fine with heels but after standing in the grass in one spot for my ceremony and then photos, my feet were KILLING me. 

I packed a little bag with my phone, some cute socks, the shoes, and a make up touch up kit that I left in the room. My MOH ran and got it and we actually got some cute photos of my husband changing my shoes for me lol. Not the photos I would post or frame but it is a fun memory lol! 

It honestly made my reception that much more enjoyable being comfy on the dance floor with everyone I love. Also you can't see the sneakers in any of my photos since my dress covered them!
[obdz2i4] (score 1, diepte 0) Yup, changed shoes. But my back-up shoes had a platform heel so there would not be a too drastic change in height for the dress
[obe136w] (score 1, diepte 0) For the after party!
[obe2ur4] (score 1, diepte 0) I wore slippers the ENTIRE time other than walking down the actual aisle lol
[obe4h22] (score 1, diepte 0) I just wore sneakers the entire time! They honestly ended up not being that comfortable but they hurt a lot less than heels would have.
[obe50f4] (score 1, diepte 0) My backup shoes are my actual main event shoes. I actually bought them literally first. Before my dress. Before even one decoration. You better believe I’m changing into them even during most of my photos. They are hand embroidered converse with wildflowers and vegetables (we garden) on the sides. Lol my ceremony shoes were like $30.
[obe6rfj] (score 1, diepte 0) I used mine!I I’m pretty good in heels and my feet weren’t dying but the kitten heels let me really relax. So happy I had them! (I also changed into a shorter dress)
[obe6upt] (score 1, diepte 0) Yeh I kept switching then took all of them off at the end hahah
[obe8bbu] (score 1, diepte 0) I’ve literally never in my life chosen the pain of dancing in heels given the option. My backup shoes are just my normal shoes
[obe8g43] (score 1, diepte 0) Lol! Ok so I got a pair of shoes I loved and decorated them especially for wedding day, (I had to take them off to get into the boat to get to our venue- a bigger boat) I didn’t even wear them! 
Then coming home for our local reception, I completely forgot them at home (it was now snowing) and I had to wear my back ups (my flip flops). I was devastated I never actually wore my wedding shoes for the wedding. I’ve worn them everywhere else though to make up for it!
[obe9spa] (score 1, diepte 0) Didn’t even have backup shoes BUT. I’m a heels girl and wear them daily.
[obecz1d] (score 1, diepte 0) I plan on switching out of my dress shoes to one of my favorite pairs of sneakers that match my suit really nicely.  I'm more excited to wear those than my dress shoes.  My fiancée plans on doing the same, or just going barefoot.
[obeh7qf] (score 1, diepte 0) I didn't have planned back up shoes only my casual sandals I wore to get my hair done and go to the venue.

My heel broke before the ceremony and I had to change into the casual sandals...
[obekcyc] (score 1, diepte 0) I usually don’t comment if there are so many comments there already but OH MY GOD get back up shoes!!
I literally couldn’t feel my toes for the next two months. It took almost two and a half months for me to regain feeling in the toes of my right foot!

I had a back up dress and switched into that which was very necessary too because I had just entered my sixth month of pregnancy and hadn’t had my dress altered. That teeny tiny bump after a day full of eating really wasn’t so tiny anymore.
[obemf36] (score 1, diepte 0) I got a block heels and a customized havaianas haha.
I’m pretty sure my feet will get tired .
[obemj4z] (score 1, diepte 0) I changed into my backup shoes waaaay sooner than I even thought I would. And I wear heels almost daily! But that day, I just wanted to hop around and talk to everyone. I was not going to let my BEAUTIFUL heels slow me down.
[oben9c0] (score 1, diepte 0) I had cute heels and switched into my sneakers literally as soon as the ceremony and pictures were done lol. I’m so glad that I did too.
[obeta9r] (score 1, diepte 0) I changed into my slides and wish I didn’t lol. I have  a set of pictures I love and they just ruin the vibe of them (we’re sitting on a couch drinking espresso martinis and my legs are on my husbands lap so you can see the slides, my pretty heels would have made them amazing).
[obeu95e] (score 1, diepte 0) Yup! I changed into mine reeeeeal quick lol
[obevehu] (score 1, diepte 0) Yes. I wound up not wearing my heels at all, not for the ceremony or for reception. Spur of the moment decision. I have chronic health issues, and I think I just decided to screw the heels since no one would see them anyway and wanted to make sure I was going to get through the whole thing. My backups were rhinestone sneakers. Feet were comfy all day.

I already owned my heels so wasn’t money wasted not to use them. I think my sneakers were like 50 from Macys.
[obexx1d] (score 1, diepte 0) Yes immediately after our first dance. Then I made the photographer take pics of my sneaks haha (had not warned her)
[obf9fck] (score 1, diepte 0) I changed for the dance floor! So glad I did
[obfpj3o] (score 1, diepte 0) I changed into comfy platform sandals after the ceremony and am very glad I did!! would not have been able to dance as hard without them
[obg79nf] (score 1, diepte 0) Comfortable main shoes were key — I got a fairly low block heel and platform across the front and back — platform is KEY. I was able to comfortably wear them all night THEN i changed into comfy white dr.scholl’s platforms sandals for our after party, it was perfect
[obge4p9] (score 1, diepte 0) I ended up not wearing shoes just little socks most the day/night
[obgedq9] (score 1, diepte 0) Yes I did. I spent more on the second pair than the first. I got married in an old cotton mill that had cobbled tiled floors so my heels weren’t ideal for uneven floors, I wore them for the ceremony and for the food (spent £40 on them) but then changed to Zadig & Voltaire white cowboy boots for the evening which were perfect, and I can still wear them so they were worth splurging on
[obgrb3s] (score 1, diepte 0) I changed after dinner and after most of the portraits were done because my dress was heavy and my feet were starting to hurt haha. Had much more fun after that 😎
[obgvb5g] (score 1, diepte 0) I actually ended up switching out of my heels immediately after the ceremony when I had planned to wear them for our first dance lol. I didn’t even have that high of a heel on them but I was so over my feet feeling pinched and switched to my sparkly keds.
[obhpbbp] (score 1, diepte 0) I didn't wear backup shoes, but I **did** bring backup trousers. I’d put on a few pounds right before the wedding, and since we had a bouncy castle for entertainment, I knew I wanted to enjoy it as much as possible. My backups were a slightly different color than my suit, but they matched the waistcoat enough. Once the jacket came off, nobody could even tell I’d swapped to 'secondary trousers' with added stretch.

This doesn't relate to shoes directly, but for what it's worth, in my mind it'd be daft to not prepare a comfy backup for once the serious photos are done and it's time to let loose.
[objc28m] (score 1, diepte 0) I forgot to bring socks for mine, but would have changed into them otherwise!
[oblsb87] (score 1, diepte 0) I used my back up shoes.  My MOH carried a pair of ballet slippers in her handbag
[obn1zr8] (score 1, diepte 0) Yeah I wore a pair of glitter gel slides after the ceremony 😂 so comfortable! You literally could not see my shoes at all, so it did not matter.

=== THREAD 367avn ===
SUBREDDIT: r/xxfitness
DATUM: 2015-05-16  SCORE: 12  REACTIES: 53
TITEL: For the women who run and lift weights, what is your shoe situation?
POST (source_id=post):
For a little background, I tend to separate my running days and my weight lifting days but I generally do a short warm up run on days when I lift. ATM, I'm mostly working with dumbbells right but I've noticed that even on of my non-weighted strength exercises the arch support in my runners feels off (in particular on single leg RDLs).  

For those of you that also run and lift, do you have shoes that work for both or do you have to switch? I like the shoes I have for running (Asics because I have high arches) but do you have recommendations for what to wear for lifting?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[crbd91e] (score 18, diepte 0) I lift in my converse & change into running sneakers for my sprints
[crbd7gh] (score 7, diepte 0) I follow a similar routine of running and lifting, though no running warm-up for me on lifting days. Love my Asics for running as well, but I lift in Converse. 

I haven't noticed any problems for my feet switching it up like that but it'll be a different experience for different people. Not sure how helpful that is for you but it's what works for me, at the moment.
[crbyhx5] (score 5, diepte 3) Would Vans work?
[crbh56k] (score 5, diepte 0) You *should not* use running shoes or cross trainers for lifting.  You should use the flattest, thinnest-soled shoe possible for lifting.
[crbia3w] (score 5, diepte 0) I lift barefoot (I go to a very small gym where we all know each other and lift together and have thick mats on the floor) and have a pair of brooks for running. I want a pair of cross trainers but honestly I haven't been able to find any that feel as stable as my bare feet!
[crbe8ac] (score 4, diepte 2) No. Tom's and chucks are two different shoes. Chucks create a flat base to help stabilise the foot during lifting. Tom's are a hard soled slipper. They do not gave the same base to help stabilise your foot and could likely result in injury. There is a reason the suggestion was chucks not tom's.
[crbdhgf] (score 4, diepte 0) I lift in vibrams and run in zero drop shoes with some cushioning. Sometimes my plantar fascia cramps in both my running and my lifting shoes.
[crbfex2] (score 4, diepte 1) Came in here to say, "Vibram's" so I'll just piggyback on your comment. 


I run in and lift in (and LIVE in, honestly) my Vibrams. I'm not sure I can even wear normal shoes anymore. They are so comfortable. 


Definitely OP, if you run in them - start slow! People get injured by not easing into it and running as they normally would in their old shoes.
[crbekag] (score 3, diepte 3 OP) Fair enough, thank you for the explanation :)
[crbg5xa] (score 3, diepte 3) To be fair, I wasn't much of a runner *before* I got the Vibrams so I didn't have much to relearn.**

Personally, I just started slow and stretched my calves religiously. I did fewer miles and mixed walk/jog for a week or so. Then I just gradually went longer. Also, lots of foot powder in the shoes before I go anywhere helps me a LOT.

I found [this](http://beginningbarefoot.com/2012/01/31/5-tips-for-surviving-your-first-run-in-vibrams/) article that may help, if you try it. 

**Still not much of a runner. I'm more of a 2x a week 5k jogger.
[crbdn98] (score 3, diepte 0) For weightlifting, the most important part of a shoe is that it gives you a wide base to push on so that you won't be lifting on a *shoe-string*, if you get what I'm saying. Unless you're pulling 300 pounds and up on a deadlift or a squat, don't bother with the density of the sole.
[crcg6ub] (score 3, diepte 2) Three reasons:

* Stability:  Soft-soled shoes allow more extraneous motion in the foot than thin-soled shoes.  It's like standing on a bosu; less so, but fundamentally the same.  There will be more rolling (side-to-side) instability, especially.
* Torque:  Soft-soled shoes are inevitably thick-soled shoes.  Depending on your specific measurements and the measurements of the shoe, this can increase the distance between the ground and the pivot point of your ankle by quite a bit, usually about 30%, but possibly almost 50% in some cases.  This means that any twisting forces that get put on your ankle by contact with the ground are increased by that much.  Shoe manufacturers know this, and often build a "flare" into the sole to counteract it ([as you can see in the heel of this shoe](http://ecx.images-amazon.com/images/I/41OeDPoonoL.jpg)), but on anything but flat, smooth surfaces, the flare will just make the problem worse.
* Inhibition:  So, as a result of the two above factors, there is going to be more motion in your foot (which increases the chance of an injury) when you are lifting.  The OTHER problem is one of muscle inhibition.  There are two types of organs in our body that sense muscle movement.  One is the muscle spindle, and the other is the Golgi Tendon Organ.  They are what allow us to know what our limbs are doing without being able to see them (proprioception).  This part of the post could run REALLY long, but the short answer is that if these organs sense too much extraneous "wobble" in your limbs (due to wearing squishy-soled shoes), they will inhibit muscle function and you won't be able to lift as much or make gains as quickly.
[crc4z7a] (score 3, diepte 1) fellow barefoot lifter checking in :)  and also just recently got a pair of brooks after always having asics for running before.
[crbr2b3] (score 3, diepte 0) I run on Adidas ultraboost and lift on Nike's freeknits because they feel like I'm just wearing socks. The Adidas feel like marshmallows on my feet, but I'm now eager to try lifting in my converse after having read everyone's positive experience with them.
[crbdah0] (score 2, diepte 1 OP) I have other friends who lift in their all stars. I have some Tom's already which would probably be similarly flat, so maybe that would work?
[crbymhl] (score 2, diepte 1) Same.
[crbfvb5] (score 2, diepte 2) I wear Vibrams always, except for when I'm running. I used to run in them, started running while wearing them, but started hurting myself and my trainer convinced me to switch to different shoes for running.

How did you transition to running in them?
[crbe4fw] (score 2, diepte 0) I used to wear just Inov-8 F-lites for everything. I really fell in love with Inov-8 and now have a pair of F-lites for general HIIT/crossfit wods, a pair of Road-Xs for running and a pair of FastLifts for the actual heavy lifting.

It seems excessive to have a pair of shoes for everything, but I've really gotten to enjoy it. Each pair lasts longer when I use them for one specific purpose. F-lites are pretty close to minimal shoes, which you might not like for running, but I love them for HIIT.
[crbf9z9] (score 2, diepte 0) Shoes are one thing I don't skimp on. I run in Asics Gel Nimbus and lift in Adidas Powerlift 2.0.
[crbfmcm] (score 2, diepte 0) Converse are good for all lifting. Its a hard, flat sole. Hell, you can use meds, vans, whatever. As long there is a hard, flat sole with no cushioning.

Reebok crossfit lite TRs are my current lifting shoe, they are like converse on steroids, the grip is excellent.

I also have Reebok Crossfit Plus 2.0s, which are a lifting shoe with a solid heel. These types are good for squats and Olympic lifting - no deadlifts or anything else in these tbh. I don't use them for squats anymore as they really don't suit my style of squatting, but for most people they work.
[crbgcqp] (score 2, diepte 0) I warm up on the treadmill in vibram five-fingers, change into my WL shoes for squatting, then put my vibrams back on to finish my lifting.

If I'm doing a longer run I'll wear regular running shoes.

It's one of those situations where you have to chose between having one shoe that does everything mediocre or carrying around specialized shoes for your different activities. I don't mind changing shoes, so I go with the latter.

You definitely want a solid and flat sole when you are lifting, so a good pair of minimalist running shoes / xtrainers, or chucks/converse. If your gym will let you, just taking off your shoes and lifting in your socks is probably the best.
[crbvoqh] (score 2, diepte 1) I always hear this, but can you explain in simplest terms possible, why? I lift and run in the same shoes--am I doing a genuine disservice?
[crcg7gt] (score 2, diepte 2) Running shoes have a soft, compressible foam layer to help absorb impact. For lifting you want a strong, stable base to allow your heels and midfoot to drive into the floor. The raised heel can make you rise up onto your toes when you shouldn't be, and overall will definitely make you feel a lot more unstable as the OP mentions in her post. You could cause some muscular imbalances or even injury if you were to try to lift very heavy in running shoes.

I wear minimalist running shoes for lifting and short runs such as the 400m warmup/cool downs my old CF box would have us do.
[crccz68] (score 2, diepte 2) I have very wide, flat feet. They are excellent for lifting... Not so much for running. I find brooks and saucony are the best brands for my feet.
 Honestly I can't even walk a few steps in Nike's they are so uncomfortable! Which makes me so sad because I love the colors.
[crbxwkq] (score 2, diepte 0) I try to lift in my sambas and run in my nikes. But if I accidentally wear my nikes on lift days, I just take them off when I do bigger lifts.
[crcg9jl] (score 1, diepte 2) I wear knock off Tom's for deadlifting and they work great. But that's the only thing I wear them for.
[crbgmjy] (score 1, diepte 4) I'm not much of a runner either. After a few weeks of not running at all the past two weeks I've run/jogged once each week, pushing the distance out to 4.5 miles each time from 5K. I wear socks with vibrates, always.

I have run short distances in my Vibrams, by short I mean usually 200m-600m at a time. I have done 1 mile+ but usually feel it in my knees/hips afterwards.

My worse running injury was my shoulder-not really sure how that happened.
[crbgxtw] (score 1, diepte 5) I notice my shoulders get very tight when I run. Perhaps we are both tensing unconsciously while running. 

I make sure to run leading with my toes and not striking with my heel. That's all I really do now to not injure myself with the Vibrams. 
It works for me but I could totally see how they might not work for everyone!
[crbh90y] (score 1, diepte 6) When my shoulder starts to feel tight I shake my arm out. It's always been just my right shoulder. After my 5K last October I felt (intermittent) numbness and tingling down my right arm as well as pain in my shoulder. No fun. 

I also have a muscle knot in my right tricep near my elbow, not sure if the shoulder pain and muscle knot are related.

Since I started running in Vibrams I am pretty good at forefoot landing-even when running in sneakers, and try to land with my foot under me.
[crc1lo1] (score 1, diepte 5) I'm the same. Have attempted running in vibrams to no avail; transitioned to minimalist trainers (mizuno wave evo cursoris) and still end up with knee issues after about a month. 

I know it stems from a tight IT band and I roll it out religiously but it doesn't seem to make a difference. I was told I need cushioned trainers because of my over pronation :(
[crbgbuz] (score 1, diepte 1) Yup! I also lift in my vibrams and run on the treadmill with them. If I'm running outside on a trail, I'm wearing Salomon SC3s and lifting is a non-issue out there, haha.
[crbdyic] (score 1, diepte 1 OP) For a wide base do you mean something that's pretty flat/no arch support?
[crbe5b8] (score 1, diepte 2) Not necessarily. It doesn't matter that much if you have arch support **if** you also have support for the heels and just before the toes, basically having support for 75% or more of the foot. Trick is to be able to push with the heel when lifting, if you can do that it's all good.
[crbdv1d] (score 1, diepte 0) I just bought a pair of New Balance Minimus on sale and am sort of in love with them.

There are a lot of other companies also making crosstrainers marketed at people who lift and run. The caveat is that you'd have to adjust to the minimalism. But it is really nice to have one shoe for everything.
[crbe13u] (score 1, diepte 1 OP) Interesting, I think I have pretty high arches for minimal shoes, but my warm up runs are usually just a mile. Maybe I could wear something like this on lifting days and go back to my Asics on running days? There's a running store near me that let's you try the shoes out on the treadmill so maybe I'll check them out and see how they feel. Thanks!
[crbegmn] (score 1, diepte 2) Why not get fitted properly while you're there?
[crbejdr] (score 1, diepte 3 OP) I have in the past and the asics we're what worked best for me for running. I like the idea of having a shoe for my lifting days that can work for a quick run but that also might honestly not be in the cards for me.Edit: Clarifying that I've only had help when it comes to running shoes... I've been running longer than I've been lifting and have always just stuck with the same brand.
[crbesxd] (score 1, diepte 4) Sorry, I thought the point of you op was that your current running shoes don't work for lifting. My bad.
[crbf5dd] (score 1, diepte 5 OP) It was, I was looking for recommendations for something I could lift in but do a quick jog in first. I still like my current running shoes for longer runs although from this thread it sounds like my needs for running and lifting shoes maybe different enough that I should just buy some all stars and deal with changing my shoes.
[crbhapf] (score 1, diepte 5 OP) Sorry I feel like I was having a total brain fart, probably not unrelated to the vast quantities of wine from last night. I will definitely see if the running store has a minimal shoe recommendation that I could try. I'm not sure that they will work for running short distances for me but I can check it out and if not I think I can always get some chuck's and switch shoes.
[crbs31d] (score 1, diepte 6) You were probably just debating what to do. Hope you find a solution!
[crbfv99] (score 1, diepte 1) Same-ish I used to use the Flites for everything, now I also have Road-X and TrailRoc for running (I don't have any lifting shoes yet as I don't do that much dedicated lifting, more of just the crossfit style workouts).

I actually prefer the Flites for most running, but did a couple of events where having some trail shoes seemed like a good idea.
[crbfsxo] (score 1, diepte 0) I use runners for just running and court shoes for lifting and short gym cardio - my court shoes are primarily for squash so no outdoors for them, but they offer great traction and lateral support since they were made for squash/volleyball. They have a decent arch. Check out superfeet insoles, if you just need more arch?
[crbg8gr] (score 1, diepte 0) I have several gym shoes. I just like shoes. I have a pair of meh Nike Lunarglides for TRX and cardio-classes, Brooks Ghost 7s for running and bright green Chucks for lifting.
[crbgq9u] (score 1, diepte 0) I lift and run. I also try to separate both as I have found that shoe selection definitely affects my lifts. However, I just switch between Leg Day lifting and everything else. For leg training what works best for me is a flat soled shoe. I use some old fashioned Chucks. I feel it helps me push more from my heel and it has made my form 10X better. For everything else, I use whatever but always running shoes if running. Hope this helps!
[crcgmlt] (score 1, diepte 3) whoa; good to know. I really never knew these things, and now I do. Awesome.
[crce6fm] (score 1, diepte 3) I have very flat feet, but very narrow so kind of the opposite issue in that regard. I had a pair of nikes I used for running in high school and loved them. When they wore out and I needed a new pair I got some and they were TERRIBLE! I don't know if what I needed for running changed or if Nike did something to change their shoes but they hurt me so bad. I agree, they are the best looking so it's a bummer :(
[crblog4] (score 1, diepte 0) i wear the same pair of shoes for both.  Been on asics for the past couple of years, switching them out every six months no matter what
[crbo5cs] (score 1, diepte 0) Definitely NOT Altras. That rocker toe is no bueno when lifting.
[crbsv0c] (score 1, diepte 0) I switch. Have some asics, and switch into my vans for lifting but I'm only guessing that vans are a decent choice.
[crbt622] (score 1, diepte 0) I switch. Sometimes I bring 4 pairs of shoes to the gym. It's nutty.
[crbv9uv] (score 1, diepte 0) Nike freerun for cardio and everything but lifting.
No shoes for lifting.
[crbvrf6] (score 1, diepte 0) Since I mostly workout at home, I have converse for lifting, or go shoeless, and Brooks for running/other cardio. On lifting days, I usually warm up on the elliptical for a few minutes, also with no shoes lol
[crcb2t3] (score 1, diepte 0) Nikes for lifting because they are cute (lol) and Asics for running! I used to run and lift in nikes. I recently made the switch to Asics for running when I decided to get serious and train for a half marathon, and WOWEE they make such a great difference! Nikes will always have a special place in my heart, but no more long distance running in them for me!
[crcrlzu] (score 1, diepte 0) I run in NB minimus zeros, so I just lift in them too.
[crcvz99] (score 1, diepte 0) I have Reebox CrossFit Lite TRs for lifting. Chucks are great, too, I just have wide-ish feet so the TRs are more comfy for me. If I have to run after, I change shoes. I run in Altras.
[k7dyb54] (score 1, diepte 0) Women’s converse

=== THREAD 1q8baxl ===
SUBREDDIT: r/weddingplanning
DATUM: 2026-01-09  SCORE: 10  REACTIES: 45
TITEL: Recommendations for wedding shoes please?!
POST (source_id=post):
Hi! I am getting married in August this year and I am stuck on shoes. 

I don’t want heels, I want something stable. 

I don’t mind a slight heel, but my fiancé is about the same height as me so I don’t want to appear much taller. 

I have wide feet so I find all the dainty shoes make my feet look horrendous. 

My dress is so long that I suppose it doesn’t really matter as much how they look (until I’m busting moves on the dance floor)

My soon to be MIL has threatened me not to wear anything doc marten (I love my many docs)

I was wondering if anyone has any suggestions please? I’m in the UK for any product recommendations. Thanks in advance!🩷

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nyn6el5] (score 42, diepte 0) Your MIL threatened you to not wear your doc martens?

Dude. Wear the docs.
[nyn6q77] (score 18, diepte 0) As a longtime wedding coordinator, I would encourage you to put more emphasis on comfort than looks, especially if your dress is full length. My daughter wore gold metallic flats, and I changed into the same for her reception.  We both still wear those shoes 12 years later. Almost all the standard comfort brands come in wide widths and offer metallic flats. Good luck!
[nyndcpl] (score 10, diepte 0) Maybe get white docs!:) It’s your wedding and your MIL shouldn’t threaten you over your shoe choice.
[nym1rpe] (score 9, diepte 0) Have you considered some nice leather oxfords or brogues? They're super comfy for dancing, come in wider fits, and look classy without being too dainty. Plus your MIL can't complain since they're proper wedding appropriate lol

  
Clarks or John Lewis usually have some gorgeous options that won't break the bank either
[nyn8rka] (score 9, diepte 1) same hahaha i would totally just wear the docs. you'll be comfy and you can even get a new pair that's like white or something matching the dress. especially bc OP said the dress is long enough to cover the shoes anyway
[nynygd0] (score 9, diepte 1) They can even look bridal:

https://www.pinterest.com/ideas/bride-doc-martens/954046504825/
[nym59ml] (score 5, diepte 0) I wore Rothys and they were great. Stretchy and comfy for my wide feet. They make some fancy looking styles in a wide range of colors and metallics (especially older seasons on eBay or wherever). Still wear mine all the time
[nynzp8p] (score 5, diepte 0) I'm going to wear Betsey Johnson sneakers for our reception!

[https://betseyjohnson.com/collections/wedding-shoes/products/sb-sidny-ivory?variant=39763305857089](https://betseyjohnson.com/collections/wedding-shoes/products/sb-sidny-ivory?variant=39763305857089)
[nym3bxy] (score 4, diepte 0) Love Naturalizer + Clarks for comfy shoes. Can vouch for the Naturalizer Kelly flats (I have them in black and wear them to work all the time). These are my wedding shoes: [Stuart Weitzman Louise 50 Mary Jane (Women) | Nordstromrack](https://www.nordstromrack.com/s/stuart-weitzman-louise-50-mary-jane-women/8127444?color=SILVER&size=8.5&utm_source=google&utm_medium=cpc&utm_term=&utm_content=113208967419&utm_channel=LOW_ND_SHOPPING_LIA&sid=545650&adpos=&creative=478838760121&device=c&matchtype=&network=g&acctid=21700000001756534&dskeywordid=311285706455&lid=92700058580977712&ds_s_kwgid=58700006488018328&ds_s_inventory_feed_id=97700000012930068&dsproductgroupid=311285706455&product_id=A4291394&merchid=100921846&prodctry=US&prodlang=en&channel=local&storeid=673&locationid=9007525&targetid=aud-2416575805619:pla-311285706455&campaignid=11554148614&adgroupid=113208967419&gclsrc=aw.ds&gad_source=1&gad_campaignid=11554148614&gclid=CjwKCAiA64LLBhBhEiwA-Pxgu7YX3rJbA4rR17bZP1ZTeoPeL9Ie2wEVbejk6Qd70feMF-rTgqwBRRoCKUkQAvD_BwE)
[nynfrzj] (score 4, diepte 1) Came here to say naturalizer! So cute, comfy and lots of surprisingly chic styles. Wearing their heels for my wedding.
[nynraz8] (score 3, diepte 1) Seconding Rothys, that's what I wore! I had these which were really cute and comfy: https://rothys.com/products/womens-petal-point-flats-white

Caveat that their sizing is weird and can be different even between different colors of the same shoes, so it's worth trying on if you can. I normally wear a 10 but generally wear 10.5 or 11 in Rothys, and I find it's easier to stick a heel grip in back rather than wear the "proper" size. They don't seem to break in the same as other shoes either.
[nymd3zi] (score 3, diepte 0) Im wearing ballet flats with ribbons to tie around my ankles. Cute and comfort
[nynziyh] (score 3, diepte 2) Amazing 😍
[nyo49pn] (score 3, diepte 1) I also did gold flats! Mine were from bared footwear, so basically orthopedic since I deal with foot pain, but they were really pretty and my feet did well with them! 

Also, hello Aggie mom, I also went to A&M haha :)
[nyodxr0] (score 3, diepte 2) Howdy!  Aren't Aggie weddings the best?  You need those flats for all the dancing.  One of my favorite photos from my daughter's wedding was of my 83-year-old Aggie aunt (one of the first women to be allowed to graduate) right next to my daughter swaying and singing the War Hymn at the top of her lungs.  My niece was 12 at that wedding and decided right then that's where she was going.  At 24, she just completed her second degree, a masters in Civil Engineering.  So proud of all the Ags in our family!
[nyo51z9] (score 3, diepte 1) I just ordered gold metallic flats from Xero. I don't know if they're in the UK, though. But I am prioritizing comfort, and I love the minimalist, flexible design of the Xero shoes. I was so excited to see that they just released a line of dressier flats.
[nynm7ed] (score 3, diepte 0) I wore shoes I thought were really cool. NO ONE saw them because it was hidden under the dress. Thankful mine were comfortable heels anyway, but honestly you can wear Uggs and it'll be fine. Prioritize comfort so you can enjoy everything else.
[nyo5dot] (score 2, diepte 1) I love Clarks! They are one of my go-to shoe brands. They're stuff is super high quality so it will last and you can re-wear it.
[nym60tq] (score 2, diepte 0) have you seen the bridal/wedding Toms? Just google that- they have little slip on sneaker things but they're dolled up for a bride. I've had several friends wear these and they were so cute! Obviously they can be used after too.
[nynni1o] (score 2, diepte 0) I got cute gold flats from vionic, I also have wide feet and size 12 which is very hard to find
[nynsssv] (score 2, diepte 1) I also got flats from vionic! I'm going to be frustrated waiting to be able to wear them for work until after the wedding because they're going to work with a lot of outfits.
[nyo90b9] (score 1, diepte 1) Naturalizers are my go-to comfy shoes!! I even call them my "sensible shoes" and wont wear anything else to long events. I'll likely go this route for my wedding
[nyo0n1o] (score 1, diepte 2) Omg beautiful!
[nymbc0r] (score 1, diepte 0) I’m in the uk and I got my wedding shoes from Moda In Pelle. They’re a light blue leather sandal with a one inch heel. I have wide size 7 feet and these are so comfy and make my feet look a bit smaller 😂 they were £45 in the sale (from £80) so not bad.
[nyn8urg] (score 1, diepte 0) Naturalizer’s Elaine slingback!
[nypopcc] (score 1, diepte 1) Right, but everyone sees the shoes when you walk.
[nyng2rs] (score 1, diepte 0) do something like these appeal to you?

[https://www.macys.com/shop/product/style-co-womens-vidaaa-block-heel-embellished-sandals-macys-exclusive?ID=23624555&pla\_country=US&CAGPSPN=pla&trackingid=&m\_sc=sem&m\_sb=Google&m\_tp=LIA&m\_ac=Google\_Womens\_Shoes\_PLA&m\_ag=&m\_cn=GGL\_Women%27s\_Shoes\_PMax\_LIA&m\_pi=go\_cmp-20825589314\_adg-\_ad-\_\_dev-c\_ext-\_prd-194138165462USA&gad\_source=1&gad\_campaignid=20819239146&gbraid=0AAAAABdhj58NIxWiXCOGAPaevn3lW5MPe&gclid=CjwKCAiA64LLBhBhEiwA-Pxgu1HNq4tAL5M4HWl03IZW97Fkiz7Pf0naHtoIWSz0hXrUnEX5sp\_FmhoCuB0QAvD\_BwE](https://www.macys.com/shop/product/style-co-womens-vidaaa-block-heel-embellished-sandals-macys-exclusive?ID=23624555&pla_country=US&CAGPSPN=pla&trackingid=&m_sc=sem&m_sb=Google&m_tp=LIA&m_ac=Google_Womens_Shoes_PLA&m_ag=&m_cn=GGL_Women%27s_Shoes_PMax_LIA&m_pi=go_cmp-20825589314_adg-_ad-__dev-c_ext-_prd-194138165462USA&gad_source=1&gad_campaignid=20819239146&gbraid=0AAAAABdhj58NIxWiXCOGAPaevn3lW5MPe&gclid=CjwKCAiA64LLBhBhEiwA-Pxgu1HNq4tAL5M4HWl03IZW97Fkiz7Pf0naHtoIWSz0hXrUnEX5sp_FmhoCuB0QAvD_BwE)
[nynrsbr] (score 1, diepte 0) MOB. My daughter had custom Chuck Taylor Converse sneakers with her formal full length wedding dress. They can come with a slight heel or not. They were white lace and had "Just" and "Married" in the two bottoms of the shoes. She replaced the laces with a satin ribbon that matched her color theme. [https://www.converse.com/shop/p/custom-chuck-taylor-all-star--wedding-by-you-unisex-high-top-shoe/A02245CSP24.html](https://www.converse.com/shop/p/custom-chuck-taylor-all-star--wedding-by-you-unisex-high-top-shoe/A02245CSP24.html)
[nyns51p] (score 1, diepte 0) Lifestride has some really comfortable shoes that don’t look as matronly anymore! Try Margaux, Clarks, Rothy’s. Good luck!
[nynymai] (score 1, diepte 0) I’m going with ballet flats. I bought a pair on sale from repetto but balerette had some really cute styles and some teeny tiny heels like ballet flats but with a tiny heels
[nyphdyo] (score 1, diepte 1) I got Betsey Johnson heels for the ceremony and pics and then gonna change into some other sneakers for the reception lol. I've been obsessed with her since high school so I had to use this as an excuse to buy some new shoes!
[nyqnwy0] (score 1, diepte 1) These are what I wore at our reception, but in the silver Rhinestone color!
[nyo7gn3] (score 1, diepte 0) Yes! Check out Oasissociety.com they have great bridal shoes in all different styles, super comfortable and affordable too
[nyoaoqd] (score 1, diepte 0) I found some blue heels for my something blue. Lol. Then changed into flats after the first dance. Wear whatever is comfortable for you. If you want docs, wear docs. Tell your MIL you are wearing something else then "change your mind" at the last minute if you are worried about her reaction. But honestly just tell her its your wedding and you will wear what you want. A lot of brides wear converse.
[nyoihrq] (score 1, diepte 0) I’m in uk with wide feet. I got a lovely pair of low chunky heels from rainbow club. They’re about £100 so not cheap but so comfy and they’ll dye them for you too! https://www.rainbowclub.co.uk
[nyorqx6] (score 1, diepte 0) I mean, I had a pair of kitten heel, blue Naturalizer pumps I wore for first look, pics, and ceremony…then promptly put on my Birkenstock sandals. I should have saved myself the $45 and just worn the sandals. 

Wear the docs.
[nyp8nan] (score 1, diepte 0) Keds had super cute sparkly "tall" sneakers with pointed toes when I got married in 2024! I think they were called the Celebration line. I got them specifically to change into for the reception.
[nypdm37] (score 1, diepte 0) Literally i would wear the Docs just to spite MIL. Its your wedding. Not hers. Put you foot down in those Docs! 👏
[nyphvxq] (score 1, diepte 0) I’m doing sparkly white Skechers! 

https://www.skechers.com/skechers-slip-ins-martha-stewart-bedford---cherished-dream/159247_WSL.html?dwvar_159247_color=WSL
[nyprvi3] (score 1, diepte 0) I wore Birkenstocks and have 0 regrets. They had a white pearl color that was perfect for my wedding
[nypw8g7] (score 1, diepte 0) I have wide feet as well as one flat and one arched foot!

I wore these for my December wedding and had them on almost the entire time! Order a pair, they’re cheap but awesome shoes that I’ve had for a year or so now

https://preview.redd.it/1itx3k5oqfcg1.jpeg?width=1284&format=pjpg&auto=webp&s=54d40b75770c7259bf184d3922b93d63f52d94ec
[nysvmdj] (score 1, diepte 0) Okay so I also have wide feet and don’t enjoy wearing heels BUT I got ballroom dance shoes that I custom ordered with a very low heel. They were only like $50 and they are incredibly comfortable to wear.
[oduzhln] (score 1, diepte 0) Honestly, I’d go for bridal sneakers or embellished flats—super comfy and no height stress at all. Block heels could work too if you want a tiny lift without feeling unstable. Also, with a long dress no one really sees your shoes much, so comfort > everything. You’ll thank yourself later when you’re on the dance floor.
[oiky2vl] (score 1, diepte 0) https://preview.redd.it/m10ao3secrxg1.jpeg?width=1218&format=pjpg&auto=webp&s=d8e362ea39cf8815847eea702151429430a95b58

American Duchess! They are so comfortable. I found I needed a completely closed shoe if I wanted to dance all night. This is a 3 inch heel, but they have shorter options.
[nynm9r1] (score 0, diepte 0) My cousin wore her something blue here. Do you do that in the UK?
[nynwmbl] (score 0, diepte 0) I wore flat white lace sneakers. If your dress is long nobody really sees your shoes anyway!
[nyo9c0i] (score 0, diepte 0) Wear. The. Docs. 

I wore white ones with blue laces. 

Your MIL doesn’t get to dictate your comfort. That’s such a silly way to start the marriage - do you, boo!
[nypdk2y] (score 0, diepte 0) I wore white converse that had a cute bow on the back. Nobody knew and I wouldn’t change it for the word!

=== THREAD 5qrqiy ===
SUBREDDIT: r/Fitness
DATUM: 2017-01-29  SCORE: 15  REACTIES: 44
TITEL: Affordable lifting shoes - Australia
POST (source_id=post):
Hi all, based on some feedback from my form check vids I would like to get some proper shoes for lifting. Anyone have any recommendations for Australian brands/ suppliers? Looking to spend about $50-$100 if possible (or do I need to increase my budget to get a quality pair?) Thanks!

EDIT: Also, do the shoes you use have removable insoles/ bottoms; if possible I would like to lift in my orthotics (I have bad pronation of both feet)?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dd1klzt] (score 7, diepte 0) I bought Inov8 Fastlift shoes on eBay for about $130 (free delivery in AU)
[dd1kwgi] (score 5, diepte 2) The insoles are removable and the shoes are surprisingly comfortable.
[dd1magl] (score 5, diepte 2) Literally the only thing good about chucks for lifting is that they are flat. They're still compressible and don't prevent your foot from rolling in/outwards.
[dd1us9k] (score 4, diepte 0) Adidas Powerlifts 3


http://www.adidas.com.au/powerlift.3-shoes/AQ3330.html


If you sign up to the newletter.. You can get 15% off $150
[dd1qqkv] (score 3, diepte 3) I have the 6s because I walked into rebel on my way to the gym just as the preworkout hit.  First time I'd tried the stuff, bye bye inpulse control, spent $170 on shoes before my brain caught up, then walked into the gym and set a squat PR.  It was an awesome but confusing day.

The Nano 6 is a super hard sole, heaps of support but isn't raised at the heal like an Olympic shoe.  So glad I impulsively bought them.

If you want a proper lifting shoe I doubt you'll find one in an Australian store, they seem to be an online only thing in the colonies.  I asked the guys at fitbiz who can order them in, and for what it's worth they say Adidas and Reebok pretty well carry their sizing over to their lifting shoes, so just order your athletics shoe size.
[dd1m5cg] (score 3, diepte 1 OP) What in particular about the chucks is good? So all the fancy shmancy lifting shoes are just marketing?
[dd1kpqj] (score 2, diepte 1 OP) How are they? Can the bottom/ insoles come out? I would like to wear my orthotics with them if possible
[dd1kzet] (score 2, diepte 3 OP) Thanks mate
[dd1svvd] (score 2, diepte 2) Doesn't using custom orthotics completely defeat the purpose of lifting shoes?
[dd1kph4] (score 2, diepte 0) Rebel sport has old versions of Reebok nano for cheap, of this suits.

I use them for lifting only and paid $70
[dd1nwhv] (score 2, diepte 2) I've got the Nano 5s. The 6s are supposed to be more comfortable, have a better tongue design, but the soles are firmer on the 5s. I like the stiff soles on my 5s, helps with deadlifts and squats, where I need to have a firmer and flatter grip on the floor
[dd1l1t6] (score 2, diepte 1 OP) This is what I was doing too, but then I had a few comments telling me to ditch the squishy soled shoes and get something proper. I thought it might help as I always have problems with my ankles etc. due to my pronated feet
[dd1lhaw] (score 2, diepte 0) I have no idea. Probably colour?
[dd1lpa9] (score 2, diepte 0) Pair of chucks or chuck knockoffs is all you really need for lifting.
[dd1p8tn] (score 2, diepte 4) Nothing about Chucks is specifically designed for any of the lifting disciplines - you can literally squish the sole with your fingers. Any other K-Mart plimsoll would potentially be better because of the thinner material.
[dd1quxs] (score 2, diepte 5) They certainly aren't for lifting... however, the soles cannot be compressed. It's literally a piece of material placed over the rubber.
[dd1rz5t] (score 2, diepte 6) Thinner means you're closer to the ground, which means you lose less force pushing through the shoe into the ground.
[dd2f5yn] (score 2, diepte 2) Weightlifting shoes are for *weightlifting*, which is the clean and jerk or the snatch.

[In this podcast, Chad Wesley Smith and Max Aita answer my question as to whether all raw high bar squatters should wear heels just for squatting (the answer is NO).](https://player.fm/series/the-jugglife/hair-dysmorphia-and-qa)
[dd2osst] (score 2, diepte 4) No worries, just find a solid pair of flat shoes with a hard sole that offer some ankle support, or even lift barefoot if you can, either is fine. There's some [SABO deadlift shoes](http://www.maxbarbell.com/collections/powerlifting-shoes/products/sabo-deadlift-lifting-shoes/?rfsn=14977.8992) that fit the bill fairly well for a flat shoe, didn't look for an Aussie site though.

The other option would maybe be to buy a pair of weightlifting shoes and take them to a cobbler to get the heel taken out, which Mike Tuchscherer has done I think.
[dd1t9ib] (score 2, diepte 0) Myself and most of my buddies have splurged on the Adipowers, buying them online from Wiggle, they generally are the cheapest and ship to AU. You can get them on sale and with the first buyer discount for around $220. They just never seem to be more discounted than that, but they are a bloody awesome shoe, I know this sub seems to think that too. Not exactly affordable for all, but they are definately worth the investment. Wouldn't dream of going back to Chucks. Plus they look fly af - good luck dude
[dd1y19v] (score 2, diepte 2) Look at Adidas Powerperfect 2's. Quality shoe, and quite affordable. Not sure how it carries over to Australia, but I got them for £75 in the UK.
[dd1vlb3] (score 2, diepte 1 OP) Wow that's actually a pretty good saving; are these ok for deadlifting too?
[dd1w2qj] (score 2, diepte 2) Whoops. Should of added that these are weightlifting shoes with a slight raised heel . I wouldn't use these for deadlift because of the raised heel but they help heaps with mobility  if you high bar squat. I also use them for the bench and OHP
[dd1w7li] (score 2, diepte 3 OP) Thanks mate!
[dd29xdg] (score 2, diepte 2) I use these for deadlifts, the slightly raised heel does not turn your deadlift into a deficit deadlift. Remember Olympic weightlifters snatch serious weight in these shoes and they do it with a much wider grip.
[dd1xfvt] (score 2, diepte 0) Hey Hairy, i just bought a pair of cheap indoor soccer shoes to lift in. Hard flat plastic sole, really stable and allows me to push with heel and midfoot instead of forefoot/quads.

I got a different colour but this is the dort of thing...

http://au.puma.com/mens/shoes/evospeed-17-5-it.html
[dd1topo] (score 1, diepte 3 OP) No idea? I thought the main point of the lifting shoes was the solid base and/or heel? Do you reckon using orthotics would pretty much cancel this out?
[dd1ksxq] (score 1, diepte 1 OP) What's the difference between the old and new versions? Are the new ones somehow better? Or is it just marketing/ visual design kind of thing?
[dd1r7e2] (score 1, diepte 4) I was initially planning on getting the 6s, but they were around $180 at the time. The 5s I got were $80, so I didn't have to think twice about my budget. My personal trainer says you can't go wrong with Nano 5/6, Nike Metcon, or Innov8. For the raised soles, the Adidas Powerlift look good
[dd1l75c] (score 1, diepte 2) i tried more expensive shoes and they didnt help me much for anything but running since they had better traction, but all the shoes i have tried didnt make me lift bigger or doing anything cool like that, i guess its up to you though, if you can afford it go for it.
[dd1rdoz] (score 1, diepte 5 OP) >Any other K-Mart plimsoll would potentially be better because of the thinner material. 

Why is thinner better?
[dd1nqyr] (score 1, diepte 2) Chucks have an okay grip, are flat, are mostly imcompressible, and can provide *some* ankle support provided you get the high top ones. 

Lifting shoes will have a better grip, and a raised heel at the end, and a lot better ankle support. But even if you do get a pair of lifting shoes, I'd recommend getting chucks anyway, just because a raised heel on a deadlift pushes you slightly out of position.
[dd1qt8z] (score 1, diepte 3 OP) Hmm, getting proper shoes might be better for me than as my ankles roll in very easily
[dd2n7ri] (score 1, diepte 3 OP) Thanks for the link mate, much appreciated
[dd2p2e1] (score 1, diepte 5 OP) Nah barefoot is no good for me because of my pronated feet, I would collapse in terribly doing squats/ deads (I already do a little bit). Thanks again mate
[dd1qt3t] (score 1, diepte 1) Am I the only one who finds their heels role off the sole on the inside in a pair of chucks?  I find if I screw my feet in for the squat, my shoes stretch out at the side if the heel.
[dd1tp4j] (score 1, diepte 1 OP) Thanks mate, might save up for em
[dd1w5f3] (score 1, diepte 4) My bad... I'm on mobile and half awake...
[dd1xu0s] (score 1, diepte 1 OP) They look affordable and the kind of thing I need, thanks mate!
[dd1xw1q] (score 1, diepte 0) VS Athletics have some cheap weightlifting shoes - I have the bottom of the line model, they do the job fine for squatting and powercleans.

http://www.vsathletics.com/store/Weight-Training-Footwear/
[dd3i1qx] (score 1, diepte 0) http://podpost.us/issue/march/article/orthotic-friendly-weight-lifting-shoes
[dd1myxa] (score -1, diepte 3) Not older chucks. I've pulled 515 in my chucks, and they haven't seemed to compress at all. Matt disbrow [Squats in chucks](https://www.youtube.com/watch?v=VglR_VNOh3U). If it's good enough for 745, it's good enough for you.
[dd1w2rd] (score -2, diepte 3) It's either should **HAVE** or should**'VE**, but never should **OF**. 

 See [Grammar Errors](http://www.grammarerrors.com/grammar/could-of-would-of-should-of/) for more information.
[dd1kvr2] (score -4, diepte 0) i just go to walmart and get a pair of 10$ shoes that i can still move my feet in *good mobility* my shoes last a year before they start to go bad, any shoes will do as long as you can move your feet ankles ect

