# Label-batch batch_0354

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
Schrijf het resultaat naar `batch_0354.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 3cshc0, 15smz4r, 6fbisq, z0yw4u, 1u464qd).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3cshc0 ===
SUBREDDIT: r/ProtectAndServe
DATUM: 2015-07-10  SCORE: 28  REACTIES: 35
TITEL: Foot Chases....
POST (source_id=post):
They never get old. 

Story time:

This morning about 0300 I got sent to a B&E in progress with suspects still in the guy barn which is on the south side of the road.  As I am approaching, dispatch advises complainant now sees suspects leaving the barn and running southbound.  I approach from the west and park a quarter mile short of the venue and approach on foot.  As I am approaching, I see a van on the north side of the road down from the venue at the end of a few hundred foot driveway in which it clearly does not belong.  I advise central and continue on.  By this point another unit is on foot and finds foot prints heading south and then back north across the street.  So I am thinking they're doubling back to head back to the vehicle.  Now, where they cross and to their car is pure woods, field of head high weeds, etc.  The residence in which they parked is hundreds of feet back from the road so I go back there to check their barns and as I am approaching, go figure, I hear foot steps in the trees....(That Christmas morning feeling in your stomach when you know shits about to get real)...I then hunker down on the west side of this shed and just listen to the footsteps....Its pitch black....no one is around...the foot steps are getting louder and louder...I can't use my radio by this point because it's dead silent and when it keys up, they're going to hear me....So the steps get close...and stop. They are directly on the opposite side of the shed that I am hiding against.  I hear another step so I turn the corner, draw down and light them up with my light and there he is...One tall male with the deer stare directly at me.  I announce myself order him out all that and he turns and books it into the woods. I take chase through woods, through the field, through  more woods, over a dirt road, more woods and lose him....But in the mean time I hear another guy running to my right and then he gets ordered down by another unit so I go assist him and we get him hooked up. K9 arrives so I go on the track with him we end up getting two more and ones still at large. 

The rush from incidents like this never get old.  

Stay on your toes and be safe! 

Lets hear your stories....

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[csyjb4v] (score 33, diepte 0) Totally thought you were going to say that when you turned on your light it was an actual deer.
[csyk6ao] (score 26, diepte 0) I tackled one behind a shed into some scrap wood and metal once.  He got a cut on his eyelid but i was uninjured.  I did however have a nail in my sleeve and got pinned to a piece of wood.  I had to wait for the next guy to pick us up.  I essentially spooned the guy for a minute while we waited.  I wonder if he still thinks about me.  

Edit: period
[csyjcj4] (score 17, diepte 0) I don't chase, I don't get paid enough for it and all they have to do is hop over the property line and its over anyway. The one time I *sort of* chased I was standing behind a building talking to my partner and a a guy came running up. He kept yelling "they're trying to get me." I have my partner stay with the guy to try to calm him down and I turn around and go to the side of the building he had come from. I round the corner and there are about ten youths maybe 10 yards away jogging up; a couple stop as they see me. Some had hammers and bats and one had a machete, and some were unarmed, they all had their face covered. I yell for the others to stop, they keep walking slowly towards me pointing the bats or their fists and yelling shit in Spanish. I pulled my gun out and was in the process of bringing it level when they start scattering like rats. So I bring it down to the low ready and after the last one had taken off I reholstered and trotted after them so I could tell 911 which way they went.
[csyn9bl] (score 15, diepte 1) I read "standing there was a deer, and I announced myself and ordered him to get down."
[csyvuwr] (score 10, diepte 2) Suspect then fled on foot (all 4 of them) into the woods.  I pursued but was eluded.  Verbal commands were ignored and I was unable to get close enough to employ any less-lethals.
[csylnq4] (score 8, diepte 1) I want to make a snarky comment but I'm drawing a blank. Holy shit dude.
[csyo56h] (score 8, diepte 1) Why would he? You didn't even buy him a drink.
[csyrw7x] (score 8, diepte 2) No but I did carry him like a princess over a fence while he was cuffed. He came down with the felony fever and all of a sudden was not well enough to walk.  I was the perfect gentleman.
[csyupo0] (score 7, diepte 1 OP) Twist, while chasing him through the field part it was head high weeds and a deer ran passed me and scared the shit out of me.
[csyrfmy] (score 7, diepte 1) And this is why security guards don't get paid enough.
[csysjwy] (score 7, diepte 3) Yeah man I hate Jailitus. It's a real disease that has an incredible infection rate. I've just been lucky to have no gotten it yet based on my exposure rate.
[csyxn69] (score 5, diepte 4) I believe it is transmitted via handcuffs and miranda rights.  

The best is when the squad administers smelling salts while they are "unconscious".
[csz3f2c] (score 4, diepte 2) Gang on gang shit. As soon as the mob ran off he didn't know anything, didn't want the police, and was totally fine..
[csyr95v] (score 3, diepte 1) What'd the victim say? Why were they after him?
[csyusth] (score 3, diepte 1 OP) I would still be thinking about you....
[csyxdic] (score 3, diepte 0) Was walking up the street checking all the vehicles and found I observed a crackhead break the back window of the smart for two 2dr. I ran up to him and the guy took off in a bike. I pursued the suspect for half a mile then just gave up. (I had all my duty gear on running after him) I tried calling for dispatch over the phone (no radios were issued) Dispatch Supervisor ignored me as usual. He was riding his bike like his life depended on it. Police showed up 15 minutes later as usual. Took a quick report.
[csyyxo7] (score 3, diepte 0) I'd be curious to see the average 40 time for officers.
[csz6ulp] (score 3, diepte 1) Pretty damned fast. 

Still slower than the K9, though.
[cszaywf] (score 2, diepte 2) Yep me too , so I re read it because I was so confused to why he was ordering the deer to lay down.
[ct1q8mo] (score 2, diepte 3) AM I BEING DEERTAINED?!
[csyuryk] (score 2, diepte 1 OP) Sketchy! lol
[csysmrx] (score 2, diepte 3) Well, in that case, I take it back. Although you really should be more selective in your choice of dates young man.
[csyvyh9] (score 2, diepte 3) Generalfaceman, [I'll bet you're the kind of guy who...](https://www.youtube.com/watch?v=8wRHcfF1Sqs)

I'll be watching *you* from now on, you hear me?!
[csyx7hw] (score 2, diepte 2) ( ͡° ͜ʖ ͡°)
[cszc3cy] (score 2, diepte 3) Sure. Said high school athlete isn't wearing 30  lbs of gear, either. 

That being said, we'll just wear you down. You may be able to outrun me, but you can't outrun Motorola. 

I'll also never understand people who want the reputation of a runner. That's a handle that follows you for forever, and makes it much more likely to get a dog the next time we deal with you.
[cszct4u] (score 2, diepte 4) I can't imagine an adrenaline rush quite like running from the cops though. Would definitely love to do it myself except for the fact that it's not worth it.
[cszj03j] (score 2, diepte 5) It's a good way to get your arm chewed off by a dog. 

Which we find hilarious. 

And you might get the street name kibble.
[cszf8n9] (score 1, diepte 2) Imagine how the deer felt!
[ct02j1m] (score 1, diepte 3) Probably blood lust. Deer are horrid beasts.
[csz7byd] (score 1, diepte 2) Is that kind of stuff timed? I feel like the average highschool/college athlete is going to be significantly faster than a cop
[csza1db] (score 1, diepte 4) Good point. Would you ever size up a guy for a second or two and be like "oh yeah i got this guy" or "this dude is too fast"
[cszj2dp] (score 1, diepte 6) Never factored in a dog. How common are K9s?
[csz7fso] (score 0, diepte 3 OP) If a cops going to chase you he's typically fast and in shape otherwise they just don't chase. So with 30 lbs of gear on I typically catch the perp  they usually get tired fast and I'll keep trotting along.
[ct25f7h] (score 0, diepte 0) Once i ran from a cop, and he tripped and i laughed my ass off as i was running.

=== THREAD 15smz4r ===
SUBREDDIT: r/army
DATUM: 2023-08-16  SCORE: 17  REACTIES: 35
TITEL: Anybody ever deal with Plantar Fasciitis?
POST (source_id=post):
Any tips or tricks besides stretched, night splints, and ice? Been almost 6 weeks with minimal load bearing with zero resolve. I have a podiatry  appointment coming up. Medical is suggesting a temporary profile which I'm not particularly fond of. The issue is I'm facing demob soon, and I'm afraid of potential WTU placement. Anybody have any advice towards treatment and if you think this condition could warrant being held. Hope this doesn't come across as stupid lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jwez92i] (score 22, diepte 0) Take care of yourself first. I understand your pain in not wanting a profile but if you are a leader, leading by example in taking care of your body is a big one too. Similar to BH, if joes see SGT isn’t afraid to seek help they won’t be either.
[jwf2d4y] (score 13, diepte 0) Good shoes, appropriate arch support, stretching, weight loss, hydration, you can also freeze a bottle of water and roll it out with that. If they arent resolved after 6 weeks of light use id look at your shoes/boots as a culprit.
[jwf15ic] (score 8, diepte 0) The one thing that helps me the most is putting a racquet ball under my heel and roll I ng it at the most pressure I can stand for about 10 seconds then just rolling it gently. My wife Rubs my ankle where I broke it pretty often and she'll massage the tendon if I ask.
[jwffeue] (score 7, diepte 1 OP) Been doing that. Got night splints, frozen water bottle, heat, compression socks, all of it.

I think injections and custom insoles might be the answer.
[jwf02cm] (score 6, diepte 1 OP) Thank you for your input, and yes squad leader.
[jwf3s1g] (score 6, diepte 2) No problem, I’ve suffered from plantar fasciitis for years now. Got it checked and unfortunately still deal with it although more bearable. Look into strassburg socks while you’re at it though.
[jwff0bh] (score 6, diepte 1) She does it for you too?!?
[jwfjjjv] (score 4, diepte 2) Yeah man. My wife is fucking awesome. 17 years in.
[jwf3ehm] (score 4, diepte 0) IANAD, but two things that mitigated it for me:

rolling around a lacrosse ball under my foot

running shoes with a negative drop (newton makes them; basically your foot is inclined back because the outsole has lugs at the front instead of back)

at a certain point, however, it's just going to get so bad that you're stopping every quarter mile to stretch that part of your foot, though. gotta get to your PCM and get a PT referral.
[jwfhy32] (score 3, diepte 1) Same idea, but more zest. 

Get a therabody massage ball. About the size of a baseball and it’ll vibrate.
[jwfa71b] (score 3, diepte 0) Podiatry may be able to offer electric shockwave therapy which requires anesthesia like a surgery. Very short time. I have it in one foot in the arch due to having high arches. For months I compensated and was walking on the outside of my foot. The shockwave procedure provided almost complete relief for about a month then it came back, but not as bad as initially. Definitely something to consider if its not improving.
[jwflw4y] (score 3, diepte 0) I’ve been battling PF for a while now. Tried PT for months with little to no help. When I was at Hood(2016) they tried PRP on my right foot and it helped for a while. Since then I get custom made orthotics every 6-12 months. Generally I have them replaced once my feet start to hurt constantly. Roll your arches on a golf ball or frozen water bottle. Stretch as much as possible. Swap your boots out if possible. Good luck, I’ve been unable to find permanent relief going on 7 years.
[jwgl9qr] (score 2, diepte 1) I LOVE my newtons! I wish they were a more popular/commercially available shoe.
[jwf40l0] (score 2, diepte 0) They got me these socks that really did the trick.. they look goofy as hell but it ended up working! (Along with hours and hours of regular stretching)
[jwf9bus] (score 2, diepte 0) Unless the podiatry doc finds something more serious, I wouldn't worry about WTU because of plantar fascitis. That is normally treated with a temp profile and physical therapy. Like you said, stretching is HUGE and that doesn't just mean your plantar stretches. It means full stretching, as tight leg muscles can pull/engage the plantar. 

The doc should set you up with inserts/shoes if you pronate, supinate or are super flat footed and need arch support. Don't sleep on good shoes. Sometimes running shoes will run you 150 or so.   


Sometimes I pick up marbles off the floor with just my toes and drop them in a cup. It helps flex out, stretch and work the plantar. Roll them out after that. Do negative drops on a step where you slowly drop yourself down from a calf raise. Take care of yourself. It will take a lot of work. PF sucks ass.  


Resources:  
[https://www.amazon.com/Fixing-Your-Feet-Prevention-Treatments/dp/0899978304](https://www.amazon.com/Fixing-Your-Feet-Prevention-Treatments/dp/0899978304)  


Ankle inversion Helped me: [https://www.choosept.com/health-tips/six-exercises-plantar-fasciitis-heel-pain](https://www.choosept.com/health-tips/six-exercises-plantar-fasciitis-heel-pain)
[jwfg181] (score 2, diepte 0) Lacross ball, the exercise bike has helped get me some cardio and stretch. Night splint (ace) was clutch.
[jwfiy32] (score 1, diepte 2) Gonna get one. My heel hurts so damn bad sometimes.
[jx22abe] (score 1, diepte 1) Agreed!  Lacrosse ball works well too!
[jwgh2l3] (score 1, diepte 2) You don't need custom insoles. Superfeet make great insoles for all types of feet. I'm flat footed and used to get PF when I first started running. Superfeet works wonderfully to help mitigate the collapse of the foot. Give them a try
[jwjx3pq] (score 1, diepte 2) Custom insoles are huge.  I had terrible PF for a year or two some years after getting out.  Went and got custom insoles for my shoes that supported my arches and it was like night and day.  A couple of years of wearing them and it went away completely.  See a podiatrist soon and support them feets.
[jwf6efg] (score 1, diepte 0) Rolling, heat prior to activity, etc.

Don't discount the benefit of nighttime splints so it doesn't heal in a contract state. You don't need your ankles in an uncomfortable amount of dorsiflexion; don't let it mess with your sleep. Gently stretch before taking your first steps after long periods of inactivity (sleep, sitting, long drives, etc.)
[jwf9s50] (score 1, diepte 0) I thought I had it, but after having x-rays done, the podiatrist found that my heal was cracked, and the tendon had partially separated.  I got it taken care of, but I pushed it way too hard during recovery, and now I have some lingering issues as a result. Like limping.

Take care of yourself.
[jwglkb7] (score 1, diepte 1) I'm about to have Shockwave done for both my feet and Achilles! Even if the relief is only 50% in the long term, it's better than where I'm at now.
[jwfeix8] (score 1, diepte 0) I use good insoles with arch support. The Infantry left me flat footed. I also had steroid injections in my feet, and it was like magic. For flare-ups, I use ice, motrin, and change my socks.
[jwfin1r] (score 1, diepte 0) Rest. Get orthotics as well.
[jwfn2gp] (score 1, diepte 0) Dealt with it in both feet during high school track. It sucks…

Twice a day roll the inflamed areas on a golf ball and a lacrosse ball. Both balls work great, golf for acute lacrosse for the whole arch.

Took me about 2 years to kick it. Resulted in my left foot’s arch collapsing. 

It does go away/get better it just takes a lot of time.
[jwfskuu] (score 1, diepte 0) Ask for night splints. I use them and they help a good deal.
[jwfwgjs] (score 1, diepte 0) Yep, for years. Also, flat feet/fallen arches.

I can't say for sure that the flat feet caused the plantar fasciitis. But when podiatry referred me to get custom orthotic inserts for my shoes due to my flat feet, I stopped having the heel pain associated with plantar fasciitis. 

So, go see podiatry.
[jwg12pf] (score 1, diepte 0) Had a partial tear in my right foot 3 years ago, and still deal with the effects. I'm to the point where I cam run and walk on my feet fine, but wearing the wrong kind of shoes/boots will mess them up by the end of the day. Make sure to use your feet, work the muscles in them to help support the fascia. I also lost 20lbs after the tear which helped tremendously (a lot of mine was induced by rucking with flat feet, no stretching, and being a little chunky from powerlifting lol).
[jwgdre6] (score 1, diepte 0) I had PF for about two years and none of the regular cures worked for me. 


Ultimately one session of dry needling therapy on my shin, calf, and foot made it 90% better and I was running the next day. After that I focused on ankle/foot strength drills and stretching regularly.


I haven’t had any recurrences since then.
[jwgk8h4] (score 1, diepte 0) Shockwave therapy is probably the first “major” move, then injections. plantar fasciotomy surgery is hit or miss, or you could even have tarsal tunnel syndrome. I’ve tried most things and everyone is different but get yourself a temp profile and test out your options with podiatry!
[jwgs591] (score 1, diepte 0) Podiatry, not here, is your best bet. 

You can also get a second opinion from an orthopedic surgeon that has a subspecialty in foot/ankle, though these are rarer than podiatrists. 

Almost all cases of plantar fasciitis are transient and will resolve with conservative measures, rest, ice, stretching, and PT. If there is something structural going on i.e. a structural arch problem, then your doctor will work out a treatment plan that ranges from simply rest/ice, to insoles, all the way to surgical procedures.

If your plantar fasciitis is persisting there may be a structural abnormality of your foot, whether that be inherently from your foot, or your shoe, or too much weight/obesity pushing down on the structures of the foot/ankle. Again, consult with your doctor about this. Most of the time, insoles that provide ample arch support are the answer. 

Insoles should be covered under tricare.
[jwguw4n] (score 1, diepte 0) I found wearing compression “socks” once I got boots off until the next morning, made the most improvement. These are the toeless & heelless arch-supports. They look like off-the-shelf (e.g. Ace-Brand) ankle braces, but they’re made to compress and support your arch. 

The other thing way to get up early enough to stretch out before doing anything.
[jwh0nhh] (score 1, diepte 0) Freeze a bottle of water and roll it under the affected arch.  You'll thank me.
[jwi6y7n] (score 1, diepte 0) Get inserts, multiple pairs, while at the clinic.  Use them in your boots.  Stretch daily.  Get good running shoes!  Try to roll a tennis ball around on your bare foot while you watch TV.   And use the night sock. It all helps.
[jwidjtx] (score 1, diepte 0) Physical therapy helps alot
[jwiltrj] (score 1, diepte 0) Get it documented. Got me 50% disability
[jwimwbx] (score 1, diepte 0) The first step is definitely seeing the podiatrist. Hopefully they get you some custom insoles that will help alleviate some of the pain. Ever since I got out mine has improved, but still lingers.

=== THREAD 6fbisq ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2017-06-05  SCORE: 10  REACTIES: 35
TITEL: How big of a difference do shoes make?
POST (source_id=post):
Hi everyone, i'm a "casual" (for now, building base) ~55 MPW runner (anywhere from 7 to 8:45 pace, depending how i'm feeling), Male, 17 y/o, and I've been running in the same pair of shoes [(Newton Fate IIs)](http://www.newtonrunning.com/mens-fate-ii) since the beginning of last cross country season (about august 2016). I'd estimate that I've put at LEAST 1000 miles (up to maybe 1500) in these shoes. They've done a great job and lasted a long time, but most people say you should only put 500 miles in a shoe at most. I don't *really* have any leg pains, except for the occasional bad day where they'll be sore, my feet don't hurt either.

I understand the answer will probably be, "oh gosh, yes, of course you should get new shoes!", but I'm 17, don't have a source of income, and I feel pretty bad about asking my parents for $100+ pairs of shoes. **Basically, I'm asking if it's dire to get new shoes**. Thanks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dih0wy5] (score 17, diepte 0) If you get HOKAs then you'll be much better at running. Check out ShoeKicker.com if budget is an issue. Also wear Feetures socks. I am not a robot.
[dih1fa1] (score 16, diepte 1) And also a headband yes?
[dihc85q] (score 13, diepte 1) I hear they're good for keeping glass out of your feet. Mods, please ban this corporate shill.
[dih3keu] (score 12, diepte 1) This guy is an obvious hack. Hail corporate mirite guys?
[dihehlo] (score 12, diepte 1) The third law of robotics states that a robot has to tell you if it's a robot, just like cops. I think we're in the clear here.
[diheru1] (score 12, diepte 1) I think the downvote brigade is missing that this is clearly a joke. Nobody is good at running with moon boots on their feet. *NOBODY*.
[dih9jak] (score 11, diepte 0) I would say if your shoes are performing well and your legs feel good, it is perfectly fine to get more mileage out of them.
[dihcg7f] (score 9, diepte 1) > As a parent, if either of my kids came to me and asked for a new set of running shoes - especially knowing they've put the miles on the previous set - I'd buy them a new pair. There's a lot worse things they could ask for for that kind of money...

I agree with this.

/u/Parkerkillian I think you are totally justified in asking your parents for a new pair of shoes. You're obviously dedicated to the sport and you've gotten a ton of miles out of your shoes. Shoes are expensive, but the way you run, your parents should know you'll get your money's worth out of them.

If your shoes are working with you, stick with them, but I think it's a good idea to have a backup pair to rotate in so that you can retire these shoes when they do wear out (someday!). That way you'll have a new pair ready go and won't have to wait on shoes to be shipped or have a break-in period. 

If nothing else, birthdays and Christmas are a great time for high schoolers to ask for running shoes and gear, too. That way the parents (who most likely budget for say, Christmas) know what to buy too.
[dihgb17] (score 8, diepte 2) That's not the third law at all! This corporate robot is definitely bamboozling us:

"3. A robot must protect its own existence as long as such protection does not conflict with the First or Second Laws."

[Sauce](https://en.wikipedia.org/wiki/Three_Laws_of_Robotics).
[digzald] (score 7, diepte 0) Really depends on the shoe and what your body is comfortable feeling as the shoe slowly changes.  Some shoes go faster than others - I've found that soft EVA shoes can break down relatively fast compared to firmer EVA shoes.  Shoes that are TPU based don't break down as fast as EVA from a cushion perspective, but supportive material could (outsole/upper).     

Newtons have the potential to go a long way, especially if your gait places the wear directly over the POP platform.  I believe u/elguiri has 1000mi on his Newton Distances, with very little wear at all on the shoe.     

Chances are you're probably fine in them for the moment, but a new set wouldn't be the worst thing in the world either.   As a parent, if either of my kids came to me and asked for a new set of running shoes - especially knowing they've put the miles on the previous set - I'd buy them a new pair.  There's a lot worse things they could ask for for that kind of money...
[digy8rz] (score 6, diepte 0) I usually look for signs of physical wear (toe box stretched out, holes in fabric, loss of rebound in sole cushion, excessive tread wear).  Once I start seeing signs like that, I start paying extra attention to how my feet, ankles, and knees feel. Usually when my shoes are nearing retirement I'll start to notice more post workout soreness.

That being said, I typically get 750-1000 miles out of a pair of shoes and I'm on the heavier side for a distance runner. As long as you are feeling and performing well, you can probably stretch your shoes out longer than 500 miles.  My gut feeling is 1500 is really pushing your luck though.
[dihhrdm] (score 6, diepte 4) 01101110 01101111
[diib4kk] (score 6, diepte 3) /u/kmm2208 is Kyle Merber, who is sponsored by Hoka.
[dih1h3g] (score 5, diepte 1) https://m.imgur.com/gallery/3npkLdX
[diheufl] (score 5, diepte 2) But can we trust them? Who will robot the robots?
[dihhx96] (score 5, diepte 5) Ah *HA!* 

Wait . . .
[dii8o14] (score 5, diepte 3) Sage Canaday (think I misspelled that) wears them too. My dad just bought a pair because after 30 years in the army and being on airborne status his knees are shot but the hokas help a ton. He's back up to some decent mileage with no pain now. So they gotta work for something.
[dihnlil] (score 5, diepte 1) This. 

Besides, the advice varies wildly. In the Netherlands and other parts of Europe running stores will say you can get 1200 to 1500 kilometres or 700 to 900 miles out of running shoes normally. I know some runners who've pushed 2000km or 1250mi on their shoes.

It's all about how you feel. If the shoes feels good there's no problem. I do think you should expect to replace them on a relatively short period though, although how long that that may be only you can know.
[dihfj0g] (score 4, diepte 3) Skynet.
[dihhdzp] (score 3, diepte 1) >  As a parent, if either of my kids came to me and asked for a new set of running shoes - especially knowing they've put the miles on the previous set - I'd buy them a new pair.  There's a lot worse things they could ask for for that kind of money... 

And there are equally good things that cost a lot more money! Consider what it would cost them if you were in hockey or equestrian, and see if you can get $100 for some shoes. Running is about as cheap as a sport can be. Maybe a watch? Or a few pairs of shorts? Even competition spikes are pretty cheap...

Running does seem to have some hidden costs in the grocery budget, but a lot of active teens have hollow legs and incinerators for stomachs...
[dijoc8f] (score 3, diepte 2) He deserves many DownHokas.
[dihfio0] (score 3, diepte 2) Asimov approves.
[dihhch2] (score 3, diepte 3) Are you from /r/totallynotrobots?
[dihfgyw] (score 3, diepte 1) Lol, good stuff, Kyle
[dih0dzg] (score 2, diepte 1) Yup! I routinely go 1,000+ miles in my Distances without any issues. You can definitely feel a difference in a new pair all around, a lot in the upper too. But, if you can just run in that one pair, then run away. I just ran my last 100 mile in a pair of 4.5 year old trail shoes. Go for what works for you!
[dihhhwe] (score 2, diepte 2) >  hockey or equestrian

Daughter's doing horse camp this summer.   I'm just cringing at the thought of "Dad I really like this!"
[dilth7b] (score 2, diepte 3) Just pay them the extra fee to get her on the mean horses the whole time
[dil8twz] (score 2, diepte 3) [That's the joke](https://www.reddit.com/r/AdvancedRunning/comments/6fbisq/how_big_of_a_difference_do_shoes_make/diib4kk/)
[dihfufl] (score 2, diepte 0) NB has a program to allow folks to test shoes for free. Might be worth a shot: https://product.testing.newbalance.com/
[digz68f] (score 1, diepte 1 OP) Thanks. I think I'm gonna do about a month more of base building and then get some new ones, because I'm feeling fine and I don't take rest days.
[dilystq] (score 1, diepte 4) Underhanded and devious.  I like it.  Noted, and thanks.
[dil8n16] (score 1, diepte 2) I ran on Cliftons for a while, and it was basically the same as my other running shoes, but 3/4 of an inch higher off the ground
[dihxbk1] (score 1, diepte 0) If you're not having a problem right now, it's probably not dire.  With the exception of a few kinds of shoes with parts that wear out quickly (looking at you Nike lunarlon) I generally run my shoes well over 500 miles.

That said, 1500+ miles is quite a lot and your shoes are living on borrowed time.  If you start shopping now you can find a bargain rather than having to just buy any old thing for full price when your shoes finally shit out.  See if you can try out some shoes for which a newer model has been released.  You can get those in a store for more like $80, or maybe even as low as $60 online.
[dii5udq] (score 1, diepte 0) I've used some pairs of shoes for more than 1000 miles. Some others lasted much less than that. If I feel that a certain pair of shoes failed much too early, then I don't buy that brand any more. But I am rotating 4-6 pairs of shoes, and thus they last longer.

Are you still feeling comfortable running in those shoes? Do the shoes still have a good grip, or are you slipping once in a while? Do they look worn out, especially, do they look worn out in some rather unsymmetrical way?

I also suggest that you look for a job. Either something that's just a few hours per week, or something during the summer school break. It is both liberating and gives you a different perspective.
[dioeksm] (score 1, diepte 0) If you are not getting injured, then you don't need new shoes. 

Unrelated life advice: work flexible jobs, such as babysitting, lawn mowing, tutoring.

=== THREAD z0yw4u ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2022-11-21  SCORE: 152  REACTIES: 35
TITEL: Philadelphia Marathon Race Report: Barefoot BQ
POST (source_id=post):
[x-posted to r/barefootrunning]

\### Race Information

\* \*\*Name:\*\* Philadelphia Marathon

\* \*\*Date:\*\* November 20, 2022

\* \*\*Distance:\*\* 26.2 miles

\* \*\*Location:\*\* Philadelphia, PA

\* \*\*Website:\*\* [https://www.philadelphiamarathon.com/](https://www.philadelphiamarathon.com/)

* **Time:** 2:57:xx

&#x200B;

\### Goals

| Goal | Description | Completed? |

|------|-------------|------------|

| A | Sub 3 | \*Yes\* |

| B | Sub 3:05 (CQ) | \*Yes\* |

| C | Complete 26.2 in bare feet | \*Yes\* |

&#x200B;

\### Splits

| Mile | Time |

|------|------|

| 1 | 6:37

| 2 | 6:46

| 3 | 6:48

| 4 | 6:52

| 5 | 6:59

| 6 | 6:24

| 7 | 6:35

| 8 | 6:42

| 9 | 6:45

| 10 | 6:35

| 11 | 6:46

| 12 | 6:39

| 13 | 6:50

| 14 | 6:52

| 15 | 6:39

| 16 | 6:46

| 17 | 6:48

| 18 | 6:49

| 19 | 6:52

| 20 | 6:43

| 21 | 6:34

| 22 | 6:27

| 23 | 6:24

| 24 | 6:27

| 25 | 6:18

| 26 | 6:25

&#x200B;

Background

Not much of one. M23. I played football (offensive/defensive lineman) and baseball (catcher) in high school, but never did anything remotely cardio-intensive. In college, I focused on drinking beer, playing IM softball, and occasionally lifting in 1-2 month spurts. At my heaviest junior year, I was 5’11,” 227.  All that’s to say: I didn’t have an aerobic base and was quite out of shape when I started running last October, after graduating college in June.

I started jogging while traveling in Latin America as a way to get exercise/see the sights. I found that I really enjoyed it, and it felt so much easier when I returned to the states and ran exclusively at sea level. Important caveat: I was traveling for three months, so I wanted to pack light. I only brought one pair of shoes (chukkas), and barefoot sandals, because they packed up the lightest. 

So I started my running career in barefoot sandals (huaraches). I’ve never run more than a couple miles in shoes. There were quite a few growing pains at first. Injured both achilles, had bad calf pain, etc. Gradually, I got used to it/adjusted my form. Now I’m a big barefoot proponent. But that’s a story for another day. I’ll get on with it.

I ran a half on new year’s day 2022, finishing in 1:41:xx. That motivated me to try to train for the LA Marathon on March 20th. I picked Higdon’s beginner plan. I injured my knee from scaling miles too quickly in the hills of Guatemala, and that shut me down for my two peak weeks. Anyways, LA was tough. I finished (wearing huaraches) in 3:58:xx and bonked at 18. 

&#x200B;

Training

Post-LA, I did a 12-week Daniels 10K speed plan. After that, I focused on building up a base in the summer, and hit a few 40 mile weeks before jumping into Pfitz 18/55 in mid-July.  Pfitz was certainly tough, but it was fun running a lot of different paces/efforts. I hit every single run in the plan, and lengthened some to hit 60 miles in my two peak weeks. Focused on nailing down a quality fueling strategy, which paid off on race day (Honey Stinger fruit smoothie flavor ftw). I should note that at some point during the summer, shortly before I started Pftiz, I started experimenting with running completely unshod (without sandals). It took some adjustment, but I eventually ran most of the miles on the back half of the 18/55 plan completely barefoot, including all of the tune-up races (37:15 10k, 1:24:09 HM) and long runs.

&#x200B;

Pre-race

Woke up at 5, had half a piece of bread, left hotel at 5:30. Got to the Art Museum at 6, and that was barely early enough. Waited in line for 30 mins outside the security checkpoint, then for 10 outside the porta-potty, then for 10 outside the bag check before bailing on the bag check and creating my own, AKA stashing my bag behind a forklift that I hoped would not move before I finished. Booked it over to my corral and made it there just in time for the national anthem, found the 3-hour pacers and shed my sweats.

&#x200B;

Race

Yes, it was cold. No, I could not really feel my feet. But the first 12 miles were a blast and felt super easy. Crowds were fantastic, and the Rocky theme song always gets me going. I tucked in with three-hour pace group pack for the first 14 miles. The hill at 9.5 was the worst one, but I focused on controlling my breathing/not pushing too hard, and it didn’t feel too bad. The mile markers were small and easy to miss, so I screwed up a couple manual laps — thankfully, the pacers were right in front of me. Pavement got a little coarse for the soles miles 12-15, but legs felt great. At 14, still feeling like I was on a normal long run, I broke away from the pace group a little and advanced to a pack slightly ahead for the start of Kelly Drive. The 5ish miles out to Manayunk were tough. Vicious headwind. I tried to stay in packs as much as I could, but things got a little sparse at times.

The Manayunk crowds were awesome. Once we hit the turnaround, it was time to empty the tank. Wind was mostly at my back for the last six, and I brought down the pace to around 6:30. Began to cramp at 23, had to grit it out for the last 5k (which had fantastic crowd support) but I still think I had a little something left (last mile was my fastest mile, sprinted last 200m). Overall, super pleased with how things unfolded, and that I was able to negative split.

&#x200B;

Post-race

Despite running 26.2 miles barefoot in RealFeel 20 degrees, my feet didn’t hurt too much — for all of five minutes, until they started thawing. And then I was in PAIN, but hey, it’s only skin deep! Forklift didn’t move, thank goodness. Met up with the folks, got a reuben and a stiff IPA. Time to go lie down for four days.

&#x200B;

Made with a new \[race report generator\]([http://sfdavis.com/racereports/](http://sfdavis.com/racereports/)) created by /u/herumph.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ix82vjn] (score 83, diepte 0) Definitely saw you out there (assuming there weren't many barefoot in the 3 hr pack)!  Way to go, even if I was thinking "this guys crazy" every time I saw you! Congrats!
[ix860zv] (score 38, diepte 0) Wow, definitely one of the crazier race reports I’ve read in awhile! Congrats!
[ix8mbfv] (score 34, diepte 0) Icing your feet during the race, A+ strat!
[ixa5ev7] (score 28, diepte 0) what the fuck
[ix8lz3x] (score 23, diepte 0) I saw you man. You are a beast and insane person congratulations!
[ix8gbo4] (score 15, diepte 0) You passed me at about mile 22 or 23.  Really impressive run, especially barefoot. Congrats!
[ixawys4] (score 15, diepte 2) As insane as this barefoot thing is, I think it's actually distracting from a more mundane but equally important revelation: going from an untrained aerobic state to a BQ in less than a year on 18/55 mileage (if I'm reading your post correctly) is nuts and suggests you have some serious latent talent. See what you can do with another year or two at consistently high(er) mileage, and please report back...
[ix9raen] (score 14, diepte 0) Going from a 1:41 hm to a BQ in under a year and probably averaging under 50mpw? Very impressive. But not as impressive as running a full marathon barefoot in those temps... Did you at least have socks or something waiting for the start? Congratulations
[ix8qwaq] (score 13, diepte 0) Lol I’m pretty sure you were in front of me the first few miles at the convention center. I was scared because I couldn’t feel my feet but when I saw you, I went “huh I guess I might be okay”.
[ixa2ffl] (score 11, diepte 1 OP) Thank you!! Didn’t see many (okay, any) others, no… just being the change I want to see in the world!
[ix8bhix] (score 11, diepte 0) Wow, that’s crazy man! Congratulations, amazing performance! 
I’ve just signed up for the Krakow Marathon in Poland, and and this was the first time that I noticed that running barefoot is not allowed in the race. 
Maybe there’s a backstory behind that, but I was quite surprised.
[ix88nk1] (score 10, diepte 1) Same! Impressive job!
[ixa1w6a] (score 10, diepte 1 OP) Appreciate it!! Averaged a little over 50 during the training block, but around 30-35 for the year. Haha yes, I wore three pairs of socks up until right before the gun
[ix912au] (score 9, diepte 0) Awesome run.

Curious what you’re weight is right now vs your 227 starting.
[ixa24n1] (score 9, diepte 1 OP) Thank you! I’m around 180 at the moment
[ixaz1mg] (score 8, diepte 1) no free feet pics
[ix8wfdd] (score 6, diepte 0) Great race! I was running right around you for most of the way until you picked up the pace at the turn around in Manayunk and pulled away.
[ix8bw7h] (score 5, diepte 0) Super impressive running! And even completely unshod. I do some of my runs on barefoot sytle shoes, but would not go for actually barefoot.

Great stuff, especially seeing your progression. I'll look up some of the plans you've linked.
[ix8panb] (score 5, diepte 0) Love it, congrats!
[ix9992c] (score 5, diepte 0) That’s fucking nuts, dude. I can’t begin to comprehend. Congrats!
[ixb2lru] (score 5, diepte 3) Was thinking the exact same. I know he's young but that only gets you so far. Serious talent for sure
[ixa7hpv] (score 5, diepte 0) Post a picture of your feet after!!
[ixafk96] (score 5, diepte 0) First off, congrats. Second, do you tape your feet or how does this work? I literally cannot imagine running barefoot where I live (LA). There is routinely broken glass, throw up, piss and literal human shit on the sidewalks and bike paths in my area. I wouldn't even trust running barefoot in the grass at my local park tbh, but that's more to do with my area. I understand the "natural" allure to barefoot running, but asphalt and concrete are not natural surfaces...
[ix8yqpq] (score 3, diepte 0) Nicely done. That's an impressive level of functionality.
[ix98zs6] (score 3, diepte 0) Cool! I admire your commitment.

I was wondering if you actually enjoy the feeling of running barefoot (especially on pavement and in cold weather) more than running in thin sandals or minimal shoes? Or do you take off the sandals as more of just a challenge?
[ixa226e] (score 3, diepte 1 OP) I really do enjoy it - feels kind of freeing. There’s definitely an adjustment period, and some mornings the first mile or so is rough, but once you get into a groove it feels somewhat… pure, maybe just because there’s nothing constricting the feet
[ixbl46u] (score 3, diepte 0) Great report

Have you considered posting to /r/runnigshoegeeks? Yours are not a model I've seen there before but apparently there are huge amounts of colourways and customisation options.
[ixd0kqc] (score 2, diepte 1 OP) I don't tape my feet, no. There is some semi-elite/former elite out there (his name escapes me) who runs 5k-10k races on the track and tapes the balls of his feet. The key is having a very quick cadence and short steps — that preserves the balls of the feet and also protects against things like glass getting stuck in the soles. 

I hardly ever run in the grass because I never know what's hiding in there... it's important to be aware of the ground in front of you when running down city streets, but that type of awareness is almost meditative after a while, feels like you're in a zone.

And as far as asphalt/concrete, I think it's actually easier because your leg doesn't have to absorb all the "squish" that it does on softer surfaces like grass/dirt. I'm not the best at explaining this, though — if you're really interested, go poke around r/barefootrunning, there are some good breakdowns over there.
[ixalln6] (score 2, diepte 0) What a feat. My wife saw you and her mind was blown. Nicely done.
[ixczm9o] (score 1, diepte 3 OP) Will do! Planning on building as much of a base as I can through the winter and then incorporating more speed work/let things loose at some shorter races as it gets warmer. I'll keep ya posted.
[ixd0n87] (score 1, diepte 1 OP) Trust me, you don't wanna see
[ixavqyp] (score 1, diepte 0) I didn’t see you but heard so many people ask “did you see the barefoot guy?!?!” Congrats. Hell of a race - shoes or not.
[ixb5a8i] (score 1, diepte 0) Definitely, I saw you. I was wrapped up and still struggling. Captain Salute!
[ixbgumk] (score 1, diepte 0) THIS IS NUTS! you're nuts! my feet hurt walking to the bathroom every morning and i rely on all thr cushioning modern technology has to offer.
[ixshptx] (score 1, diepte 0) You flew by me  on mile 23 -- was worried about the glass I had seen on the course earlier!

=== THREAD 1u464qd ===
SUBREDDIT: r/hiking
DATUM: 2026-06-12  SCORE: 0  REACTIES: 35
TITEL: BEST hiking shoes for wide feet? Specific recommendation needed
POST (source_id=post):
Hi,

as a bit of context I'm a women who started wearing barefoot and now I need to upgrade my shoe collection because most of them don't fit me anymore. I do different types of hiking, via ferrata, backpacking and so on.

I'm looking for a perfect shoe which would match this criteria:  
\+ suitable for wide toes but not that wide heel  
\+ as light as possible (but doesn't need to be super lightweight)  
\+ stable, very good ankle support  
\+ good for rocks, easy climbing  
\+ comfortable so that I could manage multi day hiking tours  
\+ preferably on vibram sole (as it seems to be the best)

I bought *La sportiva spire gtx wmn* after reading some reviews and they seemed to match all of my criteria. I took them on a hiking trip and very sadly they are definitely too narrow and caused me pain in the big toe/front of my feet but the stability and grip was perfect.

I also often have a knee pain when descending, never had problems with ankles so far that's why I'm choosing lower shoes, what is your opinion on that? From what I observe the trend is moving from bulky, heavy hiking shoes towards low even trail runners.

I decided to buy used *Scarpa Mojito trail* (here I'm a bit afraid if they will give me enough support) and *Scarpa Mescalito* (here I think they might be perfect for ferratas but for multi day hike I'm not sure if they will be comfortable enough) to just try them on during the hike and see. I feel like often in the shop you can't really tell if the shoes will fit you unless you take them for a real hike.

Other models I take into consideration:  
\- *Dachstein Sarstein GTX lady* \- seemed to fit me suprisngly good in the shop, not too narrow, but it's the high model  
\- *Altra* \- very comfy shoes, I own Lone Peak 9 they seem great if you hike on grass but I really dont see them last on rocks and also not sure about their stability

**Based on what I described do you have any recommendations of specific models I could try on? Is there any shoe that could match all my criteria?**

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oraodp6] (score 18, diepte 0) Altra Lone peak 9+ and training your calf muscles and ankle stabilizers.
[orawhw9] (score 7, diepte 2) 9+ has Vibram MegaGrip soles, which is what you asked for. Why would it be destroyed by rocks too quickly?
[orapnw7] (score 5, diepte 0) Topo makes a very nice hiking boot.
[orb7klc] (score 4, diepte 0) I’ve put lots of miles hiking and trail running in my regular lone peak 7s. Over gravel, roots, hard pack trails, mud, water crossings and they’re still going strong. They are pretty minimal cushioning wise but the toe box is great. You definitely feel the trail in them but I’ve never had any stability issues in them. I think being able to feel the trail actually helps with stability or it has for me. 

You’re likely going to have to sacrifice something if you’re wanting lightweight and durability. Those two things rarely go together.
[orb9ns7] (score 3, diepte 4) I don't wear boots unless I need crampons. Unless you do weird stuff like going off-trail in a scree field, you don't need overbuilt shoes. The soles or cushioning will often wear out sooner than the uppers. Hiking shoes are a consumable item.
[orave38] (score 3, diepte 0) I recommend Topo Ultraventure 4- wide size available in the black/lime and stone/grey colorways, nice cushion for rocks, slight drop. I have not tried their Terraventure 5 (wide in slate/blue colorway), Traverse (wide in sage/tan). Their trail boot doesn’t seem to come in wide sizes. 

In the past I bought boots for ankle support but recently read articles about it not being necessary/not helpful and have switched to trail running/hiking shoes. I also have Altra Lone Peaks and find they do not have enough cushion for rocky/rooty trails for me. I don’t mind the zero drop but do prefer the Topo overall. Also, the Topo fit feels more snug in the midfoot and heel than Altra.
[oransmm] (score 2, diepte 0) I assume it translates to women's styles, but I wear Lowa Renegade wide and they are great! I think Lowa ks generally considered a wider brand.

If you can't return the La Sportiva, you could try to stretch the toe box with a shoe stretcher.
[oreq6pw] (score 2, diepte 2) I hiked and ran some very rocky trails in southern Spain in Altra Lone Peaks. Had no issues. The problem is that they don’t last, and rocky terrain will destroy them even more quickly. But they feel great.
[oraq5cy] (score 2, diepte 0) Brooks Cascadia wide fit (E)
[orb0fto] (score 2, diepte 1) I second the ultraventure. They're great
[oraxdwj] (score 2, diepte 1 OP) Tried some in the shop but at least those pairs were waay to heavy 😞
[oraznxy] (score 2, diepte 0) Keen makes wide affordable shoes.
[orb15p4] (score 2, diepte 0) Keen are great! I am also a lady with wider toes but not wide rest of my foot. 

I really like the Targhee Apex hiking boots (like a higher trail runner) but take a look at their whole line to see where the trade off on weight vs sturdiness falls best for you.
[pb43y2p] (score 2, diepte 1) The feeling of the trail through the shoe is why I'm giving up on them. I'm getting older and my feet can't handle the pain when I accidentally step on a sharp rock. I do a lot of running and thought I could just kind suck it up. But age makes it hurt now ☹️. I twisted my ankle fairly severely a couple times on a recent trip because of the feeling.
[oram7ye] (score 1, diepte 0) Lowas Renegade wide or Oboz Bridgers
[orau87g] (score 1, diepte 2) I have a similar foot shape (wide toe, narrow heel) and love my Lowas. They are, without question, the most comfortable footwear I own. They make a bunch of different boots, so you should be able to find something which works for the terrain you’re looking at.
[orauyme] (score 1, diepte 3 OP) Thanks! Can I ask which specific model of Lowas do you have? Did you choose wide version or "normal"?
[orawoug] (score 1, diepte 4) Renegades. Don’t remember if I chose the wide version: it’s been a few years.
[orb1xg6] (score 1, diepte 5) My Lowas were great for my wide feet, but when I tried to replace them a few months ago, the new version didn’t work for me at all. I now have Keens — if there was a wide option that’s what I got. You might consider trekking poles for the knee issues on the downhill — they were a game-changer for me. Of course I’m 70, so maybe your knees still have some miles on them.
[pb43g1n] (score 1, diepte 1) Ive used the regular non + shoes. Im giving up on them. My issue is that i really feel everything through the shoe, which often is great. But when I step on an uneven rock or a rock with a crack it almost feels like a sharp pressure point straight through the shoe. Ive twisted my ankle so many times on rocky terrain because my leg collapses because of the pain. Do the + versions address this better?
[oratn0p] (score 1, diepte 0) Vivobarefoot tracker Forest Esc.
[orbdbxl] (score 1, diepte 1 OP) how is the sizing with Topo? I have Altra Lone Peak in size 37.5, should I go with the same one for Topo?
[orc9nsz] (score 1, diepte 2) Yes, I think so! I wear the same size in both.   
I always size up a half or full size in hiking footwear vs street wear so my toes aren’t smashed on the downhills, a half size bigger was not enough in either brand for me so went up a full size in both. Altra feels like it runs maybe a tiny bit larger overall, more volume, compared to Topo.
[orax2ss] (score 1, diepte 0) Meindl  
Meindl  
Meindl!
[orb12k6] (score 1, diepte 2) That’s unfortunate. The comfort fit have nice, wide toe boxes
[oraxwyb] (score 1, diepte 0) I'm a lady with wide feet, too. I recently bought men's Oboz Sawtooth about a month ago, and they've been perfect. Slightly narrower in the heel, but wide through the toe. They have vibram soles, and they're lightweight. They also come on a waterproof option, I believe. They've been treating me great on the trails so far.
[pcs2bue] (score 1, diepte 1) Came here to say same.  I bought these oboz boots two months ago and they have changed my life.  I have wide toes and a regular heel and plantar fasciitis and these are a godsend .  After years of suffering with multiple brands, I walked 12 miles a day 6 days in a row on these with no problems.
[oraz2v3] (score 1, diepte 0) I have very fussy feet and found that La Sportiva Nucleo High II GTX wide work beautifully for me. Even when I don’t need a boot, I tend to wear them because I know my feet will be comfortable on the trail.

For hiking shoes with Vibram soles I picked the Topo Terraventure 4, and they seem to fit well. The only issue is that sometimes when I wear them the top of my right foot will start to absolutely KILL me after a while, and I’m not sure why. I think the shoe must be putting pressure on a nerve or something. It’s really too bad — they are otherwise awesome. I’ve tried lacing them differently and wearing thinner socks, but it still happens sometimes. I might try 1/2 size up.
[pb56w3p] (score 1, diepte 2) My last hike in my lone peaks was Mount Washington. I retired them after that hike because I’m broke the rock plate plus I kept slipping in them. I don’t know I’ll be picking up another pair. Both on the shoes I use now have nice cushion to them
[pb7bayr] (score 1, diepte 3) Which do you use now? I need to also find a new pair. I'm retiring mine now
[oregwwu] (score 1, diepte 0) I’ve long been happy with Merrel Moab, not waterproof version. I’m a 12-wide, been very happy with them for over 10 years
[orf3u56] (score 1, diepte 0) Tested a solid 40+ and found a pair of AKU’s that were comfortable.
[orfj16k] (score 1, diepte 0) Topo athletic makes several pairs of hiking shoes with a narrow heel, wide forefoot, and Vibram sole.
[orgr6yx] (score 1, diepte 0) Merrell Moab 3 mid wide gtx. They are a bit on the heavy side but fit my wide feet the best. I did go a full size up !
[orgrrqd] (score 1, diepte 0) I have really wide feet and hike 20 miles days on roots and rocks mostly. 

1. Altra makes a wide but was not wide enough for me. Their quality sucks anyways. The vibram version is ok but Topo is just much better. 

2. Topo Athletic Ultraventure comes in a wide and is a great hiking shoe. The Terraventure is very  popular also. These use to fit me but my foot got wider. 

3. I now wear New Balance Hierro V9 in a double/extra wide. I believe they are the widest of all the trail runners/hiking shoes they make. Im happy with them and they have Vibram soles. They are much better than the V8 model.
[oyiauom] (score 1, diepte 1) I have been hiking in these on the AT. They look awful right now and I’m ready for a new pair. Everything is perfect with these but when they get wet they get  swampy. I put in Superfeet so that helps a bit. I’m thinking BROOKS Cascadias next idk
[orh1wsb] (score 1, diepte 0) Try the Altra timp boots. Ankle support, vibram soles, wide toe box, and thicker outsole compared to the lone peaks.
[orap8ad] (score 0, diepte 1 OP) Seems like I can't add the picture here but due to material and goretex I don't think they can be strechted out sadly.  
It's the second recommendation for Lowa Renegade wide, I will check them out thx
[orawusi] (score -3, diepte 1 OP) Maybe I try to elaborate as I'm suprised this is getting positive reactions, will you manage any scrambling in Altra? If you hit a rock with your feet you feel everything, your toes are not protected. Maybe we just have in mind different type of hiking.
[orb0wdt] (score -4, diepte 3 OP) ah not the sole! but the front area like on top of the toes, it's not hard/well protected like in climbing shoes, I can't imagine going into higher mountains with them
[orapfk6] (score -10, diepte 1 OP) Not really good for rocks in my opinion, they will be destroyed too quickly

