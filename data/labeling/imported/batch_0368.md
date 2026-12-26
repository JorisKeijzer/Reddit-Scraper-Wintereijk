# Label-batch batch_0368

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
Schrijf het resultaat naar `batch_0368.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 67alp6, 9l5voe, 1f8ih51).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 67alp6 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2017-04-24  SCORE: 11  REACTIES: 33
TITEL: Why not just forefoot striking with shoes?
POST (source_id=post):
According to the [link](http://barefootrunning.fas.harvard.edu/4BiomechanicsofFootStrike.html) in the sidebar the impact of forefoot striking with or without a shoe is *basically* the same, so why not just use shoes?

It's just a 0.23 times increase in bodyweight impact while forefoot striking barefoot compared to shod forefoot striking.

I get that you might be more cautious while not using shoes because you get a feel for the ground and how you plant your foot on it but if you use the same technique it shouldn't matter, right?

I should add that this post was created because of my [other post](https://www.reddit.com/r/BarefootRunning/comments/679xpk/is_dull_pain_in_the_tibialis_posterior_tendonarea/) that made me think running with proper form trumps whatever you have or don't have on your feet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dgoy0bv] (score 18, diepte 0) Most running shoes have a thick heel, so it is harder to extend your foot far enough to forefoot strike. It's only in the last 8-10 years that minimal running shoes have become easy to find.
I've spent most of my running time barefoot, but I have a pair of minimal shoes for running on rural roads (plenty of glass out there).

The biggest issue for me, when running in thicker shoes it's rolling my ankle to the side. The cushioning "hides" rocks/lumps that might knock me of balance. Roads are usually smooth, but I always do trail running barefoot.
[dgoyh24] (score 12, diepte 1) > The biggest issue for me, when running in thicker shoes it's rolling my ankle to the side.

Holy crap: I completely didn't realize I've now *stopped* doing this! Even trail running minimalist or barefoot I haven't rolled an ankle yet. That shit used to happen all the time for me, even once when I was running in place indoors!
[dgp3drw] (score 9, diepte 1) The cushioning also adds leverage so when you roll your ankle you're more likely to get seriously hurt.
[dgp4vo4] (score 9, diepte 0) I'm curious where that ".23 times increase in bodyweight impact" comes from. But even if that is all it is, if you weigh 100lbs then you're landing with an extra 23 lbs (that's a LOT for a person as small as 100lbs; if you weigh 200 it's an extra *46lbs* . . . in other words the impact is not "basically" the same as barefoot.

Here's the way I think about it though.  In your skin you have several different kinds of nerve endings.  Some feel heat, some feel damage (pain), some feel touch, and some feel pressure.  When you're totally barefoot, those touch receptors activate first when you plant your foot and your body begins at that moment to react to the ground.  They are extremely sensitive and can feel a single hair brushing against your skin where the pressure sensors wouldn't activate.  When you wear shoes, the touch sensors don't activate at all; the first sensors to activate are the pressure sensors but those are severely dulled by the sole of the shoe so they are activating quite late.  What this means is that it is MUCH farther into the stride that you begin reacting to the surface you're on when you're wearing shoes.

In other words it's not just about a bunch of extra pounds of impact force.  You body literally cannot react to the ground naturally.  Think about feeling the ground as gathering information.  You have a whole section of your brain (motor cortex) that calculates, using all this information, to produce movement.  You are robbing it of vital information needed calculate movement (since the front line of sensors don't activate and the second line is dulled) AND you are giving it far less time to do the calculations (since you are farther into the stride before any information is gathered at all).  Your body therefore cannot react in as supple a way and the mechanics of running are thrown off.

Since you are farther into a stride when you start to react when shod, you have less time (in terms of ankle flexion) to soften the landing.  This means force of landing is "absorbed" much more quickly, which is to say not nearly as well.  Landing barefoot allows you to absorb the impact over a longer time.  This is WAY less stressful on tendons and bones.  The arch of the foot translates the force up into the heel, ankle, knee, etc.  Those tiny bones, ligaments, and tendons in the arch need as much time as possible to absorb and transfer that force.  This is where a lot of minimally shod forefoot landing causes stress fractures.  It's also a huge cause of achilles tendonitis.

So even from a purely impact related perspective (ignoring all the proprioceptive error that will occur when you rob your motor cortex of vital data needed for processing), it's not nearly just about an extra 23% body weight in the landing; that is an oversimplification.  The truth is that it's way more stressful on the elasticity of the tendons and the structural resilience of the bones of the foot.

Think about it this way: if you weigh 160lbs, you can carry an extra 36.8lbs and still land softly using all of your ankle's flexion.  Even with that extra weight the joints have time to absorb the weight slowly.  That is not the exact same thing as landing more harshly and abruptly.

with respect to the last part of your post:

> running with proper form trumps whatever you have or don't have on your feet.

I guess I agree in theory.  But I think it is really hard to maintain proper running form when shod, even in minimal shoes.  I think it is a huge myth that running form can be as good shod as it is barefoot.  Maybe on asphalt a person can get close because it is a simple surface.  But on trail, shod is no where near as responsive as barefoot.  Humans have such complicated feet for a reason.  They are not soft because we are weak; they are soft because they can feel and respond in sophisticated ways and that makes us much more capable creatures.
[dgoy0h9] (score 4, diepte 0) I fun barefoot just because I can and it's fun. In the winter and on harsh surfaces I'm running with minimalist shoes. I used to get injured all the time running in thick-heeled shoes and that went away with minimalist. Going barefoot is just so I can embarrass my in-laws.
[dgozbvt] (score 4, diepte 2) Shin splints early in the season (I ran cross-country and track in high school) and then later in the season I was prone to pulling that hamstring tendon behind my knee on the outside. I used to just keep running through the pain of shin splints and they got better but once I pulled that tendon I was limping while walking and out of competition for a month (usually meant for the remainder of the season).

I'm 44 now but got back into running in my mid-30s because it's a lot more time-efficient exercise than biking (I'm a father of 2 now). Even if I tried to get back into running shape with thick-heeled shoes going slow and low miles (2-3 a day the first week) I kept getting shin splints and worse than in HS. A couple times I was able to work through it and get into OK shape but I started feeling that familiar dull pain in the hamstring tendon and nervously backed off.

I heard about minimalist running and its benefits for people like me who just assumed "I get injured when I run". I started out forefoot striking with shorter strides in my standard Asics Gel shoes with the thick heels and hard plastic lateral support bit under the arch. I then progressed to a pair of "minimalist" Asics that still had a 4mm drop in the forefoot but no hard plastic junk. Then Saucony Virratas that still had padding but a 0mm drop. Finally I got a pair of Merrell Trail Glove 2s and never looked back.

When I do run in shoes now I run in a pair of Merrell Vapor Gloves that sorta remind me of aqua socks. They're truly just a means for putting 4mm of tread under your foot. I've also run in Xero Z-Trek sandals and now totally barefoot (if I have a smooth stretch of asphalt available).

If it's been a particularly long winter and I haven't run for months I can go out and do 4 miles a day right off the bat and never worry about injury now. My calves will feel a bit sore at first as they get used to it but it's nothing like how my legs used to feel absolutely torn up from the inside in the bad old days after only nervously hazarding 2-3 miles.

Ease your way into it and you won't regret it.
[dgp1561] (score 3, diepte 6) I've been on the internet since '93. I've seen plenty worse "not nice." You got nothin'! :)
[dgoylzi] (score 2, diepte 1 OP) What kind of injuries?
[dgp0vgf] (score 2, diepte 3 OP) Sorry, I posted a wrong answer :P My bad!
[dgp123r] (score 2, diepte 5 OP) Sorry, posted my previous answer without thinking and it was not nice :( I did a brainfart...

I really want to go barefoot but have started to feel some dull pain in my tibialis posterior tendon area and it scares me.
[dgp5jwa] (score 2, diepte 1 OP) Interesting! Understand that I really want to go barefoot but using my Joe Nimbles I have begun to feel some pain in my tibialis posterior tendon area. I will run completely barefoot after a week or so of resting and try to really ease into it. 

The .23 times bodyweight impact difference i get from a link in the sidebar, also linked in my starting post to a Harvard website I think it was with videos and values of different strikes. The barefoot forefoot strike has a peak of 2.71 times bodyweight impact and the shod forefoot strike has 2.48 times.
[dgp7lln] (score 2, diepte 3 OP) According to the videos i didnt mix the numbers and they are the peak force of the first strike in each video. Other than that the graphs show an extremely similar curve. Anyways, thats just two videos! Might get another result from more testing.

I'm just saying that you might not need to have a quicker amd harder landing just cause you are wearing shoes.
[dgoxfw8] (score 1, diepte 0) Preference thing and easier to master and maintain a proper form with minimal foot wear
[dgp0ybv] (score 1, diepte 4) I actually did have a bit more to say, though :)

Try to spend 100% of your life either barefoot or wearing minimalist shoes. I got a pair of Lems to wear at the office and spend as much time around the house barefoot as possible.
[dgoykul] (score 1, diepte 1 OP) I've done that but I will ofcourse try more times. Just, the transition is quite frustrating and it feels bad in my tibialis posterior area now after a couple of runs.
[dgoz81g] (score 1, diepte 2) yeah I don't really do it....I have terrible feet.  But I'm surprised you can tell that there's a huge difference?
[dgozaoi] (score 1, diepte 3 OP) What? I dont really understand?
[dgozdl1] (score 1, diepte 4) well there's just a huge difference between forefoot striking with shoes and running barefoot.  personally i don't understand forefoot striking either...I did it for a while but because of pain I try to land evenly.
[dgoznuf] (score 1, diepte 5 OP) What difference?
[dgp0dew] (score 1, diepte 6) hmm.... the best way to describe the way I move when barefoot would be to try to run without making any sound.  whereas when wearing shoes my focus is less on the impact itself and more on controlling my heart rate and my form
[dgp1an0] (score 1, diepte 7 OP) Yeah, I noticed that too but then I thought that you could do that with shoes and reduce the impact even more.
[dgp1drm] (score 1, diepte 8) I just dont think its the same
[dgp1gil] (score 1, diepte 9 OP) But the Harvard study linked in the sidebar might suggest so. Or?
[dgp1wbz] (score 1, diepte 10) I mean, for me .23 times bodyweight is like almost 60 lbs.  I dont assume that its insignificant, especially when its repetitive for miles.  But It could be completely different body parts absorbing the force.
[dgp2ef7] (score 1, diepte 11 OP) Might be, but that specific test favours the shoes with a forefoot strike. (If my math is correct)
[dgp8cfh] (score 1, diepte 12) right but impact to where?  the bottom of the foot?  the knee?  hip?  back?
[dgp0dv9] (score 1, diepte 0) It's just preference for me. I hate the feeling of a ton of cushion when I'm walking and/or running. But like you pointed out, running with a good form and foot strike are the most important part of staying injury free. So if you don't want to switch to barefoot running, don't. It's up to you my man
[dgp6tmx] (score 1, diepte 2) Ah, cool :) Yea those figures just come from measuring the force under the foot.  They don't really tell us what is going on in the body during this which is why I explained so much.  Although I think you accidentally mixed them up (2.71 should be shod and 2.48 should be barefoot).

Another thing to remember is that in physics there is both magnitude of force and duration of force.  I imagine those figures of 2.71 and 2.48 are either some kind of average or they are a measured peak in landing force.  In other words those figures don't tell us much about the total stress on the body or how abruptly that stress is applied.  In physics, duration of force is called Impulse.

If you have two forces, each acting upon an identical object at a variable magnitude over a time interval (just like how a landing starts soft, reaches a peak, and tapers off) then the change in momentum is equal to the product of the average force and duration.

So a runner wearing shoes has a harder but quicker landing.  This means more stress on the bones, ligaments, tendons, and muscles.  To go just as fast as a barefoot runner the shod runner must expend more muscular effort.  This is because a small force applied for a long time produces the same change in momentum.

With regard to your Tibialis Posterior.  This is an ankle stabilizer *and* an accessory foot flexor.  It attaches closer to the heel than the other ankle stabilizers and accessory flexors.  Because of the structure of the leg, this means it has less mechanical advantage and is more stressed out by hard landings.  Landing quicker and hard in shoes will stress this muscle out.
[dgp9dpo] (score 1, diepte 4) Hmm well now that I've read the whole page more carefully, I'll say that it is meant to compare heel striking to forefoot striking, not necessarily shoes to barefoot.  They weren't trying to account for confounding variables between shod forefoot landing and barefoot forefoot landing.  It seems you are taking those numbers from the page but I'm not sure we're meant to.  Near the end the page even says:

> We have found that even on hard surfaces (a steel force plate) runners who forefoot strike have impact forces that are 7 times lower than shod runners who heel strike. Rates of loading are equal to or **less than** rates of loading for shod runners. 

That is important.  Even though they are not testing specifically for the difference between shod and barefoot forefoot landing impact, the researchers believe that barefoot will have less force of impact.

The reason for it looking higher here between their videos is probably a result of a confounding factor that they just didn't make the effort to eliminate because it's not what they were testing (they were focusing on the difference between heel strike and forefoot strike).

For example, what if the barefoot runner on the treadmill was simply running a bit faster than the shod-forefoot runner.  That would account for the extra force measured.

Especially given the logic of the explanation I detailed in my first comment I would expect, all other things being equal, that a barefoot runner would actually have a softer landing.

Look at the three videos of forefoot landing carefully (barefoot, race flats [which don't look that flat to me], and standard running shoes).  The runner looks to be the same person in all three and yet he plants his foot farther forward both times when wearing shoes.  This is going to affect the values.  

I don't always like to give my personal anecdotal evidence for things (because I don't like to rest my arguments on that) but since I have supplied so much else on which to base what I'm saying, I'll go ahead.

I tried wearing various minimal footwear at first and my calves just never stopped getting sore.  REALLY sore.  It would be many days until I could run again.  When I ran barefoot it went away entirely.  I'm sure, now that my form and understanding is much better, that I could run much more softly in minimal shoes than I used to.  But I still think barefoot will always be softer.
[dgpa7mv] (score 1, diepte 0) When I first got barefoot shoes my wife called them my ministry of silly walks shoes. The heel striking was so hard, so unconscious and habitual it took a few weeks to develop and maintain a healthy and comfortable walk. Running came quicker but I really cannot emphasise enough what a difference footwear makes.
[dgpdri5] (score 1, diepte 0) Your foot muscles will get way stronger if you don't have a shoe around them.
[dgpsuug] (score 1, diepte 0) Shoes hurt my arches. Even if they don't have arch "support" (aka arch torture device) when I buy them, by the time I've worn down the squishy padding on the toe and heel, the middle part is sticking up and thumping me in the arch with every step.

Also, shoes are universally tight on the toes and loose and slipping at the back.

I run in socks with rubber soles or sandals I made to fit my own feet. Technically those are footwear, but they don't pose the same problems as running shoes.
[dgoydev] (score 0, diepte 0) run for like 20 seconds barefoot and you will see

=== THREAD 9l5voe ===
SUBREDDIT: r/BarefootRunning
DATUM: 2018-10-03  SCORE: 12  REACTIES: 33
TITEL: Maybe minimalist shoes aren't for me
POST (source_id=post):
This is probably the wrong subreddit to ask, but is it possible minimalist shoes just aren't for me?

I've been in Xero shoes for probably 3 years and while I love them for everyday life, I just never seem to successfully get into running with them. I've used Prios and Skinner socks to start running in and always after 2-3 months I just have nagging issues. One is recurring plantar fasciitis in my right foot that is always lingering, and my most recent injury that stopped me running was pain on the outside of my calves on both sides. 

I've tried stretching, rolling, weight lifting, all with the same result over the years...I get injured and stop running. I also have been doing C25K the last two times, so I seriously doubt I'm doing too much too soon. And again, I've been either barefoot or in minimalist shoes 24 hours for about 3 years so I would have thought my feet had some good strength. 

I'm debating just pulling the trigger on some Altras, or maybe even Hokas. I haven't gone to the shoe store yet, but starting up C25K again and I'm feeling the PF and just feel like maybe shoes are the only thing I've been too stubborn to change. Has anyone else had this experience?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e74dhly] (score 10, diepte 0) Coming off a long term injury, I had lots of limited range of motion to work through before I could be minimal comfortably.  Some related to the injury atrophy, and some just from not walking that way my whole life.

Do you have full range of mobility in the big toe? In the other toes?  Ankle dorsiflexion? Tibia rotation?  Midfoot rotation?  Hip internal/external rotation?  Glute strength? Good arch strength in the feet?  Are you using your heels or always walking around on ball of foot?  When running, are you landing on forefoot, but letting the heel touch down gently?  Can you squat all the way down while keeping your knees pointed out, and your heels on the ground?

My wild guess would be tibia rotation issues, hence the pain on the outside of the calf.  Sounds similar to what I felt for awhile.

For some of those listed above, you may not know, or assume you are good but not be etc.  It can be helpful to consult a trainer who can evaluate properly.

Any one of those things could cause compensation someplace else, causing a problem - and I have worked through every one of those and more.

One of the last pieces I'm working on is that my tibia rotation in one leg is TOO much, and stressing the foot unusually.  So now am working on limiting that mobility back to its normal range.....

Oh and to answer your question, I think minimal is definitely for everyone.  The challenge is only getting into successfully it at a later age, where your body and gait have adapted to something else. 

Having done so over the past few years, I feel that the duration it can take varies widely, and can depend on the starting point of your feet, dedication to the change process and proper form, having proper mobility and strength in the feet, legs, hips, core etc

Without all that, you may only be blending what you were with where you want to be.

There were some studies posted here awhile back that talked about native barefoot walkers, and how they didn't really have any of the "normal" foot problems like PF that we hear about.  So if you continue, there is that always out there as a great future goal.

But many people feel fine in regular western shoes too, it may be time to evaluate what drove your goals to change originally?  I don't really suggest people change to minimal unless they are having some sort of problem.

If you're not sure, I recommend Altras over Hokas - I've worn both and believe that Altras can help with toe splay and zero drop - but Hokas don't, and while they are comfortable they aren't actually strengthening your feet, imho. 

If you have any pics of your feet or legs, am happy to give more input.

&#x200B;

&#x200B;
[e74am2k] (score 7, diepte 0) I’m in a very similar boat to you. Similar issues keep cropping up. 

Focus on technique, rolling stretching etc etc.  Still get issues. 

I don’t think “normal” shoes help me either but I am interested in the Altras. 

The only thing I can think is that I either have an anatomical issue that is never going to change or that I have chronically weak something or right something. 

I know my calves are chronically tight even with lots of stretching and rolling and my glutes are under firing.  A physio told me glutes were a major issue for a lot of runners but it shows up in other areas such as knees etc.
[e75is2l] (score 5, diepte 0) This is why a lot of us recommend doing at least *some* totally unshod running. I'm a big believer that the reason shoes cause injury has far more to do with artificially high traction than anything else. That traction and the protection the footwear offers from ground friction can encourage you to over-extend your joints either by over-striding or by pushing off with too much force.

I was getting injured in padded shoes then went minimalist and only got injured in different ways and my performance didn't change. That all changed when I took the shoes off and let myself learn the crucial, invaluable lessons that unshod can teach. In particular you learn how to minimize ground friction. That doesn't just make you more efficient but [recent research points to horizontal impact forces as being closely linked to injury](https://www.theglobeandmail.com/life/health-and-fitness/article-how-running-gait-increases-injury-risk/).

Changing shoes won't help anything for you if you're not fixing your form and the absolute best way to do that is getting rid of shoes alltogether. Expose your sensitive feet to the ground and really listen to what they have to teach you about how to move with finesse rather than force. Then you can run in just about any footwear you want as long as they fit and are comfortable because you won't be fooled into relying on them for peformance or injury prevention.
[e74t33o] (score 4, diepte 1) Lol. Ya also spina round 3 times and balance your chakra kahn
[e74atvq] (score 3, diepte 1 OP) Yeah, I am just hoping that with something like the Altras I fix something somewhere along the line that I didn't know needs fixing. I have read quite a bit about certain brands that people had issues then found the right shoe for them and didn't have issues again. Who knows, guess we just have to keep trying!
[e74kv9s] (score 3, diepte 1 OP) Thanks for the very thorough answer! While I've tried to evaluate most of those things, I think that you're right and I need to see a trainer. I'm just always wary of finding one that is actually good since it's always a good amount of money and time down the drain if they aren't good. 

The tibial rotation thing is actually really interesting, I haven't heard of that before. The pain was at the head of my fibula on the side of of knee/upper part of my calf. It also would have the occasional sharp pain if I twisted it a certain way, so alignment in that area sounds like it could definitely be a cause. Is there any test you found particularly useful for diagnosing it?

As for my goals and why I changed, it was purely to become less injury prone. I frequently had issues running in high school, though those days I logged a ton more miles. Minimalist made sense to me because I was one of those clunky runners that landed on their heels. However, spending years on a "transition" while doing lots of various workouts/stretches to try and make sure everything was the right strength, and I still can't get back to consistently running a good amount of miles. My goal isn't even to be able to go fast anymore, just to be able to regularly log between 3-5 miles (maybe 3-5 times a week).

I was leaning towards the Altras as well for the zero drop aspect. I'm only in my first week of C25k again, so I am just going to continue focusing on form, do my rolling, and see if those knee pains come back. Took about 3 months for it to happen last time, but I was also about 20 lbs heavier so maybe that was it.
[e759ueq] (score 3, diepte 2) I recently read [Ready to Run](https://www.amazon.com/Ready-Run-Unlocking-Potential-Naturally/dp/1628600098), in which Kelly Starrett talks about minimalist shoes and that you need to address any issues that you may have in order to be able to run "barefoot". He goes through a few common issues regarding mobility and other things. It could work for you, and books sure are cheaper than seeing a professional... :-)
[e74t73k] (score 2, diepte 1) Everyone is different, but Altra Escalante has been an easy transition for me personally. Trained long runs in them, will wear for marathon this weekend.

Coming from stability Kayanos....
[e74v9jm] (score 2, diepte 2) Thanks. I’ve been mostly minimalist for years now. But like OP I still have niggling issues. But then I had them before transitioning too. Just different ones!
[e75now1] (score 2, diepte 3 OP) Damn, I KNEW those multivitamins weren't doing me any good
[e75z0qr] (score 2, diepte 1 OP) Did the jump rope tear it or that's what strengthened it after?! Sounds painful! I actually do have a jump rope so maybe I'll add in a few minutes every other day. Did you do any particular routine?
[e761an6] (score 2, diepte 2) What you might want to try instead is seeking out looser surfaces or at least more *variable* surfaces. Exposing your bare feet strongly encourages you to run in a way that doesn't scuff the skin against the ground. As a result you reduce your horizontal braking force and that makes for safer running.

High traction shoes on a smooth, high traction surface are the complete oppoiste of this where you're almost completely blind to that friction. So, sticking to loose, variable surfaces like dirt trails is the second best thing to barefoot in my opinion, especially if you're using thin minimalist shoes with good ground feel. Thin soles that let you feel harsh rocks are great for really encouraging quick, light feet and discouraging over-striding and pushing off too harshly.

Again: changing shoes won't do much for you. You have to change how you move and if you can't do unshod find ways to null out that artificially high traction of rubber on road.
[e76a2cb] (score 2, diepte 5 OP) I'll try some trail running for the next week. It's my favorite kind of running anyway, and go from there. I ordered a pair from my local shoe store but they won't be in for a week anyway, and by then I could just ask for a refund so still have my options open.
[e7bl3m8] (score 2, diepte 0) Had the same problem OP. Even was running in Xero Piros and/or Merrel Vapour Gloves. 

How much barefoot running do you do? Not walking.

Start over barefoot. Walking barefoot only helps so much. Running barefoot on a track can correct form much faster than walking. I had a similar problem of plantar fasciitis and tight achilles in my left foot only, which went away by cutting down my mileage, and doing most of my runs completely barefoot. 

Running on a track doesn't get feet that dirty compared to the street if that's your concern also.
[e7gt53e] (score 2, diepte 1 OP) This is super super helpful, thank you! I had a similar realization on a recent run that perhaps I was just over stressing my left calf which was causing the ache. You're right, it was more sore than the rest of my body which was a clue. As a result I went ahead and did some trail running and focused on keeping my calf relaxed, and it definitely helped! I was less achey that night. What you said really resonates with me though - good intentions and overthinking haha I do the very same thing.

You're right about the shoes too. I went into the shoe store, got the requisite looks of disgust and disapproval from the people working in the shop after I told them I'd been running/walking in minimal shoes for a few years new (red flag number one). Then I walked around in some of their "minimalist" shoes like the Cloud On and the Saucony Kinvara 9. I felt like a horse with clogs on, just very clumsy and uncomfortable (red flag number 2). You were dead on about that! The last strike was that they have a 3D scan system to help determine your foot strenghths/weaknesses and I came out dead normal. I guess a few years of minimal shoes will do that for you! I ordered a pair of Saucony's half heartedly, and then canceled them a few days later. So that's that on new gear!

Sounds like you have a similar partner to mine :D Ironically I discussed this with her last night and we came to the same conclusion - a great washing routine. I basically said this is what I have to do, tell me what I have to do to make you feel more comfortable with it. And a really solid washing routine is the answer. Like you said, it's dealing with irrationality so any way to mitigate that fear is the only way to help. Maybe I'll suggest the track thing too if it's proving to be too much for her. 

I've decided to rest up for a few weeks or so while I do the Myrtl routine 2-3 times a week and planks/push ups on the off days to build core strength and hip strength. With any luck that will help at least stabilize some of my middle section which should help with form, and then I'll be restarting C25K the right way...barefoot :)
[e7gtd4i] (score 2, diepte 1 OP) Also, I stand on my feet sometimes...but not enough for sure. I have a standup desk but don't use it nearly enough. Your advice encouraged me to continue using it some more and getting some more walking under my feet!
[e75yvmg] (score 1, diepte 3 OP) Very true :p Just downloaded it from the library, thanks!
[e76le16] (score 1, diepte 2) Tibia rotation is a tough one, other than checking some youtube vids I don't have much of a suggestion. Really a trainer with the right knowledge is the best place to start, and although I've gone through so much of this, that is one piece I can't really elaborate on very well.

What part of the world are you in, any cities nearby?  I would definitely suggest trying to find someone who is mobility and anatomy oriented, not just a strength trainer.   imho, I would avoid physical therapists (in this scenario).  

The right person can be hard to find, but is definitely worth it.   Heres the type of stuff I've worked on:
https://www.instagram.com/theupgradeguys/

I don't recall a tibia video...but maybe there is one in there?  If not, their style and the type of movements may give you some indication of what to look for when trying to find someone - I recommend trying to find someone who is big into CARs - they help you develop full mobility with control. 

And remember, it could be lack of mobility or hyper-mobility that causes problems, so just because your range is good doesn't mean you're done, maybe you're range is too much if you don't have control throughout.

As for injuries, I can say that before my injury and minimal transition, I had terrible ankles.  While I was regularly surfing and hiking/backpacking, I would have a sprained ankle feeling several times a year.  Now a couple years into minimal, I am slipping off curbs and rocks and haven't had a sprained ankle in years.  At least for me, that part has rung true - albeit with a lot of work to get here.

Good luck, let me know if any more questions, happy to help if I can!

Edit: Couple changes to clarify language, and better link.
[e74ghuj] (score 1, diepte 0) Modern shoes have only been around for a few hundred years. I’ve never seen any reference to any injury before the modern shoe...
So unless your the first homosapien biped who has issues with barefoot.. I’m afraid it’s you.

Probably form.... maybe weight or diet or even something internal, like a virus that’s working on your nervous system could create inflammation on both sides... also symmetrical pain could be arthritis.... again which starts with inflammation...

Try to eat a bunch of garlic... and swim for the osmotic pressure to get your blood flowing.... report back any changes you feel as signs/symptoms of systemic infection non localized
[e74qqma] (score 1, diepte 0) Do you get the same pain running in regular running shoes?
[e74sg57] (score 1, diepte 1 OP) Don't have any anymore so I'm not really sure
[e753ffw] (score 1, diepte 0) Do you heel strike when you walk/run
[e75yyem] (score 1, diepte 1 OP) Yes when I walk slightly, not when I run.
[e7549xc] (score 1, diepte 0) How much time do you spend unshod? There are studies saying that going straight from regular shoes to minimal can still result in injuries- the minimal shoes still offer enough protection that while your form may be better, it might still be some way off ideal. 

Working in an increasing amount of completely unshod running might help you- start with only a couple of hundred metres, and gradually increase.
[e75yy0o] (score 1, diepte 1 OP) I spend my whole day barefoot, or when out and about in Xero shoes. My runs have been mostly in Xero shoes or Skinner socks. I haven't gone barefoot much as my wife really really really hates the idea haha
[e76h4ct] (score 1, diepte 2) I'm not saying lie to her, but if you take your shoes off and carry them for half a km in the middle of your run, what's it going to impact her?
[e75btvk] (score 1, diepte 0) I had recurring PF until I started doing jump rope. Tore it so bad it took a week to heal. Pain still hasn't come back and that was 3 months ago. Now I just get stupid shin splints.
[e78wzxj] (score 1, diepte 2) I was trying to stretch it more, and the jump rope stretched it a lot on the first go haha!  no particular routine, just tried to do light jumps as quickly as I would step for running, around 160 bpm, for 200 jumps on each foot separately.  Part of the reason it tore so quickly is because I'm like 240 lbs, so its a good bit of force on a single foot.
[e75zijp] (score 1, diepte 1 OP) Yeah, I tend to agree with you (wouldn't be in minimalist shoes for 3 years if I didn't) but unfortunately my wife is a bit of a germaphobe which makes totally unshod a bit of a non starter. Not saying I CAN'T do it, but it's definitely not worth the hassle if I can avoid it. We compromised on Skinners last year which were nice for awhile. 

I'm going to end up getting some shoes as a potentially help, and while I may end up coming right back to what you said at least at that point I can say to my wife that I've tried what I could and next step is just going barefoot!
[e763ovj] (score 1, diepte 3 OP) Hmm, I can do that. I started running again just right from my house, so it's all flat straight concrete. I do have some trail runner Xero shoes that I can use out on some more variable paths, so I'll try that tomorrow. Thanks for the idea! 

I agree that changing shoes in and of itself won't do something for me, but in the same way that barefoot or minimal shoes change your gait, I guess my hope is having some cushioning on my feet will help my gait change in a small way that helps me. Shot in the dark, I know. I got it from a store that told me to try them for up to 60 days and if they aren't helpful, return them. So I figured what the heck
(3 reacties met lagere score weggelaten)

=== THREAD 1f8ih51 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2024-09-04  SCORE: 12  REACTIES: 33
TITEL: For the people struggling to find the right insoles for your barefoot work shoes...
POST (source_id=post):
I have finally found a solution. After trying to wear layered cut-to-fit felt pads, yoga mats, etc. Your golden solution is "fatigue mats", cut to fit of coarse. Now you can stand on that concrete and feel like you are walking on natures Earth. Your welcome

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[llepz80] (score 30, diepte 0) Doesn't that defeat the purpose of a barefoot shoe?
[lletk98] (score 21, diepte 2 OP) well said. i wear feelgrounds 3mm shoe for work. I am more interested in just having true zero drop that is wide enough for my foot. Problem is, my work place is solid concrete, which doesn't feel fun wearing 3mm of sole after a 40hr week. Walking on concrete is not natural, so i compensate with insoles to get back to that nature plush, while still retaining zero-drop and wide mid-foot/toe-box.
[ller2wu] (score 17, diepte 1) That was my initial reaction, too, but then I remembered that “barefoot shoe” is an oxymoron. People here use that term to describe everything from Altras down to super minimalist brands and models. I think OP is just trying to maximize their experience in relatively minimal shoes in a very specific context, while hoping to help someone else in the process. An insole feeling more like walking on earth is an interesting concept for sure. I never think about insoles, personally.
[llfenat] (score 8, diepte 3) Would love a link to the fatigue mats you're using, I'm also in barefoots on concrete and can really feel it by the end of shift.
[llfepgz] (score 7, diepte 2) Interestingly concrete also resembles the cliffs, large rock landscapes our barefoot ancestors walked on, hard flat surfaces make sense to be barefoot on.

Your have to use the muscles in your feet to take care of the impact. 

When you add insoles you are depriving your brain of important sensory input from the nerves in your foot.
[lleu9yk] (score 5, diepte 1 OP) not if you are walking on concrete, because concrete is not a natural surface to walk on.
[llfbfy2] (score 4, diepte 1) It's almost like you can't understand the word concrete.
[llfeqrb] (score 4, diepte 2) I apologize for being an asshole. Usually I'm not. But sometimes I am.
[lljwxc4] (score 3, diepte 4 OP) [Deluxe SoftStep Anti Fatigue Mats AntiFatigueMats.com (americanfloormats.com)](https://www.americanfloormats.com/deluxe-softstep-antifatigue-mats/)

i got the 3/8in, 2' X 3' mat and double layered it in my shoe for a 3/4 inch cush. Works better than anything i have found thus far. It is so refreshing
[lljxj04] (score 3, diepte 4 OP) i read they arent as wide as they used to be, the toe boxes aren't square enough for my feet, and i dont like thick soles. I want to be as close to the ground as possible within reason.
[llfb16t] (score 3, diepte 0) Which kind of fatigue mat do you use?
[lljyj6u] (score 3, diepte 1 OP) [Deluxe SoftStep Anti Fatigue Mats AntiFatigueMats.com (americanfloormats.com)](https://www.americanfloormats.com/deluxe-softstep-antifatigue-mats/)

i double layer the 3/8in, 2' X 3' mat to make a 3/4in insole
[llfqlkj] (score 2, diepte 3) Why not just go for altras in that case
[llpa9y4] (score 2, diepte 5) The only Altra wide enough in the toe area is the Lone Peak 8 trail running shoe. 25mm stack height and zero drop. All other Altra shoes are too narrow for me. For reference the only VBF shoe I can wear comfortably are the knit primus trail, others are too narrow and the lone peaks are wider in the toe area than the VBF.
[lljydt3] (score 2, diepte 1 OP) [Deluxe SoftStep Anti Fatigue Mats AntiFatigueMats.com (americanfloormats.com)](https://www.americanfloormats.com/deluxe-softstep-antifatigue-mats/)

i double layered the 3/8in, 2' X 3' mat to make a 3/4in insole.
[llfen9t] (score 2, diepte 0) I’m curious which fatigue mats specifically you’re using. I looked on Amazon and most of the selection seem like the super thick kind, like almost an inch thick.
[lljzkex] (score 2, diepte 2) Wow, 3/4in insole is hugely thick. I was thinking like 2-3mm.
[llfnkcj] (score 2, diepte 0) Glad you found something that works for you! Sadly, the arches of my flat feet do not like standing (barefoot) on a fatigue mat for long. Too much pressure on them. But padded hiking socks have been pretty comfy so far.
[llhg00r] (score 2, diepte 0) If you haven’t tried proprioceptive insoles I would strongly recommend them. 

I found them to help my legs and feet dramatically when doing a lot of walking inside on “boring” floors. 

https://www.naboso.com/collections/proprioceptive-insoles?gad_source=1&gclid=Cj0KCQjwiuC2BhDSARIsALOVfBLqZP1JZWkCP-eNUgEqxwasyenwGbcqshdZrw1A-pDecSV2kcjNbpEaAi_4EALw_wcB

This company is what I used
[llfw1uh] (score 1, diepte 3) I'm definitely not gonna argue about wanting some damping in that scenario, but wouldn't concrete be similar to mountains (as in rocks).
[llhini5] (score 1, diepte 4) Yes. It would. It doesn't matter if it's not "natural". The only not natural thing is that it's flat, not that's it's hard... You just need strong feet to support a hard surface.
[lljy60h] (score 1, diepte 4 OP) i dont think concrete slabs are similar to mountains. Yes, you can find rock slabs in nature, but how often do you have to walk over them?
[llkuo42] (score 1, diepte 5) Probably depends a lot on where you live, not that unusual to me tbh.
[llgtxzq] (score 1, diepte 3) No, concrete is not nice to walk on. It’s very hard underfoot. Especially. Ad though if you have to stand around on it  for many hours at work. 

You’re correct of course that there are many different types with different uses. It can be polished for use in finished home floors. 

It can be ultra rough product full of big stones to make a grippy road surface, used in mountainous regions.
[llgy2aj] (score 1, diepte 4) What makes things comfortable for me is smoothness rather than softness. I find smooth hard surfaces very comfortable but I'm not standing on them for hours usually. Running on hard surfaces like tarmac is especially good for your technique since it gets you to land very gently and use your muscles to cushion yourself.
[llk061p] (score 1, diepte 3 OP) 3mm is the thickness of my shoe sole but i need 3/4in because they do compress a little after a full shift. Not sure if you've worked on your feet on solid concrete with 3mm soles but, for me, it just isnt fun.
[llh6aeh] (score 1, diepte 0) Aren’t they too thick??
[lljyrdd] (score 1, diepte 1 OP) not for me. 1/4in and 3/8in mats exist
[llicbt5] (score 1, diepte 0) my shoes is one layer of leather. i feel every dust bunny. we are not the same.
[lljywuj] (score 1, diepte 1 OP) Do you happen to work on solid concrete? I would love that, but not for my work
[llrsy0k] (score 1, diepte 2) true that. i forgot that when i have to walk on gravel my leather layer isn’t enough. my feet are fine for about 4 hours then the gravel gets to me and makes me tired. i do usually spend my 8 hour work day standing on solid concrete.
[llmuk05] (score 1, diepte 0) I too love all of my barefoot shoes but their soles usually are not the highest quality.
[llzschx] (score 1, diepte 0) For people in (colder) European countries: Omaking

https://omaking.ee/en/product-category/insoles/

Felt, leather, (merino)wool, foil, cork, coco
[llhfs90] (score 0, diepte 2) There are plenty of natural surfaces that are as hard as concrete. But if you feel like you need insoles, then just stick to that, especially if it's mostly just for standing and walking over many hours a day at work.

But you'll probably build more strength and stamina if you take those insoles out, from time to time at least.
[llfzekd] (score 0, diepte 2) Yeah concrete seems to mean different things where you are. In the UK concrete is a very smooth surface which is very nice to walk or run on barefoot.  We have many chip seal roads though which is extremely rough and you'll need some kind of protection if you're on it a lot.
[lleygns] (score -8, diepte 0) Another option is to remove the insoles if you want to "feel like you are walking on natures Earth" (sic). You're welcome.

