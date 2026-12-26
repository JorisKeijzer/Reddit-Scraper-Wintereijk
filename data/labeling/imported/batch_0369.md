# Label-batch batch_0369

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
Schrijf het resultaat naar `batch_0369.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: exhywb, phh5z3, 1r791qa).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD exhywb ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-02-02  SCORE: 8  REACTIES: 33
TITEL: Orthotics + 12mm drop shoes -> 0mm drop... Where do I start?
POST (source_id=post):
Hi all, this is my first time posting here and was wondering if anyone might be able to give some insight on progressing from orthotics + New Balance 880s (current runners) and getting into barefoot or a 0 drop shoe?  Has anyone done this?

Like many I've read the Born to Run book and it left a pretty good impression on me.  After getting an achilles injury I was prescribed a new pair of custom orthotics since I was told that my old ones weren't fitting properly (they were pretty old!).  I only wear these when I'm running and I'm itching to get out of them since they feel too "blocky".  

I started walking around my house with bare feet and it's getting really comfortable to the point where I can hardly wait to kick off my shoes and socks when I get home.  

How do I start progressing?  Do I go and buy a 0 drop running shoe?  If so, any recommendations?

Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fg8c3ws] (score 14, diepte 0) I would walk outside barefoot as much as you can.
[fg8b405] (score 5, diepte 0) I hope your takeaway from BtR was that it's more about form than anything else. Start slow with [really good form](https://youtu.be/zSIDRHUWlVo).  Atrophy from custom orthotics takes a while to recover from, so be patient (speaking from experience).

Edit: Also, look for zero-drop shoes you feel comfortable starting in. A lot of people like Altras because they're nervous to go low cushion. Though, there's some benefits to low cushion (with feedback and form management), so I prefer something like the Merrell Vapor Glove.
[fg8bwm2] (score 4, diepte 0) Eric Orton has some good form videos. His book, "Cool Impossible," has some good pointers and mental heuristics to help with form.

As mentioned already, transitioning will take a while. You can try shoes that have an 8mm drop for 6 months (life of one pair) before transitioning to 4mm or less. You need to build soft tissue strength and improve your run economy (cadence, level of effort, reduced heart rate).

Everybody is different, but I found replacing my daily non-run footwear with shoes that were 0mm, wide toe, low stack height, etc... helped build foot and soft tissue strength.
[fgbv973] (score 3, diepte 0) idk why no one is suggesting altras. they're zero drop, wide toe box, but with padding and stack height.

start with altras on pavement. get yourself a merrell vapor glove to run with on grass/off road. vapor gloves don't have that wide toe box but they're cheap. i feel like doing altras, the padding prevents the feel required to obtain great form. but the padding is good to use on pavement to avoid pain and injuries.

then when you got the form down and can really put some miles down, buy some more chosen shoes.

yes, starting out daily walking with barefoot shoes is a good idea. also wearing them at the gym. just stop wearing heel drop shoes with narrow toes unless you really need them to run hard or something
[fg8bqic] (score 2, diepte 1 OP) Excellent point!  I just started reading “The Cool Impossible” by the coach from BtR which really reminded me about form.  I’m hoping to start some of the strength training exercises mentioned in the book as well since I know I have weak ankles and feet.
[fg8g84n] (score 2, diepte 2) Anything with cushion will tend to hide issues with form and technique so if you go that route be mindful of that.
[fgcuqgy] (score 2, diepte 2) Beware that Eric Orton tells you to run on the balls of your feet which is a recipe for Achilles problems. I love that book though. 

For some more form ideas try bit.ly/poprunninglessons. Or Older yet faster. Basically you want your whole foot to land flat (midfoot) in order to allow unloading of Achilles but also enable you to utilize the glutes. You still want to benefit from Achilles / calf complex stretch and elastic energy return, but you want to do it in a way that is sustainable. Hip extension and glute activation are key, walking around barefoot will help you learn this. Here's another great video from Mark that is helpful https://youtu.be/dN54a-WpppM

Hit me up with questions any time I've read almost every book on this and practiced it a lot myself, barefoot and not, as well as taught many others.
[fgdqxz6] (score 2, diepte 3 OP) Yeah, I actually just got to the part about running form in the book where Eric mentions running on the balls of your feet which made me a little hesitant especially as I'm all too familiar with achilles problems.  I'm currently a midfoot striker but I definitely know my form still could use some work.  I really appreciate the resources you've provided, and thanks for being open to taking some questions... I might have some for you as I get started :)
[fg8ecug] (score 2, diepte 2) Orthotics are an external fix for an internal problem. So once able reduce your dependence on them. But really
 it depends. Just take cues from your body, if running without them hurts then put them back in.
[fg8elmm] (score 2, diepte 2) I think this slower reduction in drop while using the orthotics sounds like a good plan, but also start walking completely barefoot a couple days a week too. The barefoot walking will really wake your feet up and start firing those muscles that are atrophied.  It’s important to consider what other shoes you spend time in outside of the running shoes and start minimizing those as well.
[fg9p1lm] (score 2, diepte 0) I did just what you're doing in 2010. When my orthotics wore out, I went barefoot on my treadmill. I started slow (1/2 mile at a time) and I ran up on my fore foot (my heels did not touch). My calves and achilles hurt a lot the next day, but I kept going and kept the distance low. As I worked up to a mile, I ordered some Vibrams (Sprints). I would wear those to prevent blisters (no socks). I'd alternate between barefoot and the Vibrams. I worked up to 8 miles on the treadmill barefoot with no blistering by 2012. Then I started running outside. I run every day now and have an 8 year running streak.
[fga21a7] (score 2, diepte 0) You should start by wearing 0mm shoes during the day, and keep running in the kicks your feet are used to. You don't necessarily need "barefoot" or "minimalist" marketed shoes. There are plenty of regular shoes out there that are zero drop, like many Camper or Tod's models. Heck, even Chucks are 0mm.
Regarding running, I wouldn't exclusively run in minimal shoes or even barefoot. Your mileage, paces and race results will suffer greatly. McDougall got a lot of people interested in running, I give him that, but let's not forget that he's not an athlete, he is actually a pretty crappy runner. You won't see sub 2:30 marathoners train, let alone race barefoot or in minimal shoes. The required weekly mileage for good PRs is too high to be done barefoot. Good mechanics work in any shoe, which is where any runner's journey has to start. Running barefoot or in minimal shoes merely shifts load and stresses structures in different ways. It won't lead to better mechanics or form by itself. Doing drills, and strengthening is required for any kind of shoes. And as a result you will be able to run in any shoe, with the added benefit that you can actually train hard and race fast.
Lee Saxby once wrote that as long as you spend 80% of your time barefoot/natural footwear you can wear anything for the remaining 20%. Which makes sense. Running an hour barefoot a day and not pay attention to your lifestyle for the rest of the day won't make a difference. I'd rather walk and live "minimal" but wear proper running shoes for training.
[fgcozcg] (score 2, diepte 0) I've had foot pain my entire life.  When I worked in culinary, it was absolute hell standing on my feet for 12+ hours.  I did the whole podiatrist thing, got diagnosed with a flexible flat foot, had custom insoles made, and was told to wear running shoes with a high drop since I lock my knees when I stand.  Did it for many years and the pain never really got any better.  Decided to give barefoot shoes a try on a whim because I've always prefer being barefoot as it is when I'm home.  It made a big difference and my feet feel less fatigued when I'm out now.  

For transitioning to zero drop running, I'd recommend transitioning with lower drop shoes before going all in.  It's going to be painful at first and if you overdue it, you can develop shin splints.  It's a lot easier to transition than to jump right in.  I originally ran in shoes with a 12mm drop, went to an 8mm New Balance 1080, to a 5mm Hoka, and now run in Altras.  Prior to that I tried going from 12mm to a 4mm shoe and my legs felt like they were on fire for days.  Gradually progressing to zero drop made the transition a whole lot easier and more enjoyable.
[fg8dfb0] (score 1, diepte 1 OP) Picked up that book the other day and am enjoying so far.  I’m hoping to start some of the strengthening exercises mentioned in the book as well.  As for shoes, when I gradually reduce the drop should I slowly start running without the orthotics as well?  Such as doing a few minutes of the run without orthotics and then increasing that over time?

Thanks for your advice!
[fg8gv55] (score 1, diepte 3 OP) Thank you for the advice.  I like the idea of gradually reducing the drop while still wearing orthotics.  It seems like doing both at the same time could increase the risk of getting hurt and I'm willing to take as long as it needs to get out of these things lol.
[fg8gn2o] (score 1, diepte 0) I would think after using orthotics, your arch movement is either rigid and not moving, or the arch can maybe move up and down but not really under your control.  

So I'd say spend some time slowly re-introducing movement into your midfoot/arch, and gain the ability to control that range of motion.  One place to start could be just going into maximum ankle dorsiflexion and massaging the top of your foot down gently a few minutes each day - then following that up with the short-foot or arch domes style exercise.

As that part of your foot can start to help out, move incrementally into less and less supportive shoes, and probably shoes with less of a heel drop as well.  (being able to rotate your midfoot down allows additional ankle dorsiflexion, so you'll be comfortable even with less drop)  You may find that your orthotics work in Altras, and an small amount of time tapering up in those can help work you into wider toeboxes and less drop - while not yet asking too much of your arch. 

Then also, and actually maybe first because it can change the quickest, evaluate and improve your internal and external hip rotation - and connect that movement to the midfoot.  The connecting piece is a tibia that moves well through its rotation as expected.  Strong hips with a good range of motion are prerequisite for strong feet, the power in your arches originates in the hip.

I've been collecting lots of stuff over here that's helped me out - maybe something helpful for you too:
https://www.reddit.com/r/FootFunction/

Consider not just jumping into minimal shoes until your toes, big toe, arch, ankle, hips etc are functioning at least a bit more as expected.  If you just change shoes now, without all those parts working first, you'll likely just strengthen whatever parts in the area are working, and not necessarily get those other joint functions operating at all.  And that can leave you with a less than optimal gait over the longer term.

In general I would say to stay away from minimal running until you have sufficient control of your arch movement, otherwise you'll likely use too much of the lever action of the ankle/achilles/calf instead.  That would likely feel good for awhile, but with enough time and intensity, because its not the target mechanics, it often ends up being a problem.
[fg8narl] (score 1, diepte 1) This is why my PT thinks I have these lower leg, foot, ankle and some nerve entrapment issues. I run and walk mostly just utilizing my lower legs and am constantly dorsi flexed. Really working on my hip strength, range of motion, and CARS to help.
[fgd8ep7] (score 1, diepte 2) I had some of that style stuff for awhile, a big help for me was improving the side to side motion of the ankle.  Turns out that is considered the fundamental movement of the ankle - and without that working sufficiently the forward/back motions can never be properly expressed.  I'd never really worked to improve that, but was worth it do so for awhile.
[fgd9x2u] (score 1, diepte 3) Yeah. Mobility is poor due to early osteoarthritis. However, I just stay active and am letting my body move. At least my PT is on board with me ditching my orthotics. I've been in solely minimalist footwear for a couple months now. Still work to do, but at least I'm letting my body function normally.
[fgavnz5] (score 1, diepte 1 OP) thank you for all of this, just when I thought I had scoured the internet for everything... here it is sitting in one nice subreddit.  Looks like a lot of great reads and information in there that I look forward to.
[fgaya6b] (score 1, diepte 1 OP) You bring up some pretty good points and I was actually curious myself if it makes sense to spend the majority of my time barefoot/natural while still wearing a more cushioned shoe for running.  I have a pair of Chucks that I've been wearing for the most part during the day (if I'm not at home) but I'm looking for something with a bit of a wider toe box.
[fgblzbz] (score 1, diepte 2) imho one of the best zero drop daily shoes is the vivobarefoot primus lux or the primus knit lux.  they're well constructed, light, thin soled, and leather.

i have them in red, and while they do stand out a bit, they look good.  black, brown, or white, people wouldn't really notice them much at all.

if you're on a tighter budget, xero is a decent option that gets a lot of love.  they're thicker soles, probably a bit more durable overall than the primus, but that's the tradeoff in weight.

if you're in colder weather, there are boot options both in vivo and xero.  i would skip a lugged shoe if you're primarily in the city, so the current vivo offerings are the gobi ii and the gobi mocc.  you can get some clearance shit sometimes on amazon (through the vivo store or otherwise), ebay, poshmark, or outlandusa.
[fgbns06] (score 1, diepte 3 OP) Awesome, thanks for providing me with some good options, I haven’t heard of the Primus Lux but really like the look of em.  I’ll look around and order a pair as I l’m starting to go a bit crazy having my toes mushed together with what I’m currently wearing.
[fgbp7m5] (score 1, diepte 4) note that the sizing on the vivobarefoot page is the size of the footbed, and you pretty much want to measure your foot from heel to longest toe, and leave yourself about 1cm of space.

the good thing about ordering direct from vivo (in my experience, even on their amazon clearance) is you get free returns.  but you might still save money if you find something at 50% off and have to pay for returns if you get the wrong size.
[fga28o2] (score 1, diepte 0) Start slowly.
[fgaje98] (score 1, diepte 0) I would go get some Altras for running.  if you get them from a running store, and don't like them, you could return them. They are a good gap bridger, as they are zero drop and wide toe box, but with cushioning.
[fgajo6s] (score 1, diepte 0) Everyone here is going to speak about form, gradual change. You have a pretty significant change on your hands so I’m going to speak about cost. Gradually reducing your drop overtime is important but also costly when buying several pairs of shoes.
My advice… BUY Zero Drop for all your shoes immediately BUT get a larger size than you need and use a insert heel lifts that you can gradually reduce. This way your shoes will be ready for you (and the right size) by the time you reach your goal.
[fgbgxzm] (score 1, diepte 0) Calf, Achilles,  and plantar stretching before and after you exercise will save you alot of pain.
[fgbowa1] (score 1, diepte 0) I used to think that you should ease into a lower and lower drop, but after reading Older Yet Faster I now believe just switching to straight barefoot (and super thin/zero drop shoes) and starting very slowly from square one is the safest and best method.
[fgdrbpu] (score 1, diepte 1 OP) Sounds like I'm about in the same boat that you were in prior to going barefoot.  I'm already feeling a difference in making the effort to go barefoot/natural outside of running which is an encouraging feeling.  When you were transitioning from the 12mm drop -> 8mm -> 5mm were you wearing your custom insoles through this process?  Thanks for your comment, much appreciated.
[fgezlra] (score 1, diepte 2) I never really particularly liked my custom insoles my podiatrist made me.  My feet always hurt in them and my arch would always scream at some point in the day.  I pretty much abandoned them and just used the insoles that came with the shoes.  Every running shoe I've used, I've just used the built in insole, especially as some of the cushioning of some running shoes is built into the insole.  Any time I ever swapped the insoles, I just never really felt like the shoe felt as good to run in anymore.  

Wearing barefoot shoes for casual shoes outside of running is certainly beneficial too.  While it won't work your legs and feet like zero drop running will, it will still strengthen your feet.  I've certainly developed a stronger arch from barefoot footwear that has made standing a whole lot less painful.  I also notice in barefoot footwear, I have a tendency to bend my knees more when standing.  I started wearing barefoot shoes casually while I was still running in Hoka's.
[fggnuqx] (score 1, diepte 0) In my opinion you would have to do excessive amounts of barefoot walking to do damage. If you listen to the skin on the bottom of your feet while bare footing you won’t overdo it.   Reducing drop while using orthotics will help you get closer to transitioning but I think you can safely walk and really get a head start on building foot muscles, flexibility, and pad resiliency at the same time. 

Check out the book “Barefoot Running” by Michael Sandler. It available for free from most libraries.
[fg9f167] (score 0, diepte 0) When my then-GF was prescribed orthotics, I got her to use them with Nike Frees. You could probably use that for a gradual transition, especially if you're going to be on your feet all day. Then use minimalist shoes for progressively longer walks when you know you can keep them within a certain time limit.

=== THREAD phh5z3 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-09-04  SCORE: 52  REACTIES: 33
TITEL: I'm done with Plantar Fasciitis groups
POST (source_id=post):
I had plantar fasciitis for many years and I am in a bunch of support groups for it.

I went to many foot doctors and physical therapists as I had it for 1/4 of my life! 

After reading Born to Run, it all came together. My pain had eased since wearing sandals during lockdown that happened to be zero drop. It all made sense. My shoes were the cause (and I know that's not the same for everyone). I knew I couldn't solve it overnight, but I had a plan. I'm still working on it, but it's...working. 

Anyway, back to my gripe. The plantar fasciitis groups don't want to hear a suggestion that isn't a cushioned device. The Facebook groups say this can't work and it's annoying because I wish I hadn't wasted all those years in pain. Sure, it won't work for everyone but it \*could\* work for someone. I'd say a good percent.  

Now, when I log onto those groups, it's just a sea of misery. The crying for an answer, but not actually wanting to hear one. It makes me sad because I was one of them and I want to help yet I do however remember one person who said barefoot helped years ago. 

However, without research, I didn't know about the transition period or how shoes deformed my feet and how to slowly fix that. I too thought it impossible as my doctor said I had feet that were unable to be barefoot, ever. Not even to walk to the toilet in the middle of the night. I remember that barefoot voice in the forum being bullied off and here I am, going through the same. 

 I'm done. I hope that  if someone else's PF is being caused from heel striking and modern shoes, that they find this. Try making your feet strong but know it's going to take a long time. You've tried everything else, but go slow. Your feet are pathetic right now. They're not even the shape a foot is supposed to be. Just do a few minutes at a time. Work on your walking gait. Build up to it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hbih57n] (score 20, diepte 0) I get it. My mom is the same way. I totally inherited my plantar fasciitis from her. She's had it in her left foot as long as I can remember, and I developed it in my left foot high school. Thought it was gonna be a life long issue just like hers. Then I learned that plantar fasciitis is commonly caused by calf tightness. I tried to figure out the best way to keep my calves stretched out, and flat shoes seemed like the best option. I wore cheap flip flops as much as possible, but got so frustrated in colder months when my foot pain would show back up the second I put on sneakers or boots. Couldn't go on a hike without serious pain. 

Then I learned about zero drop shoes, and transitioned to zero drop year round. Haven't had foot pain in years. My mom on the other hand, buys shoes 2.5 sizes too big in order to fit all of her extra supports and cushions in them. She wraps her foot every day. Still can't walk very far without pain. And there's absolutely no reasoning with her.
[hbkb08s] (score 15, diepte 0) My last attempt at orthotics, I had a podiatrist give me leather ones despite me insisting I wanted them for running. “You shouldn’t be running with the amount of pronation/weak arches/blahblahblah”. I had to push hard to have them rebuilt with running shoe insoles. Keep in mind that I had literally just finished a marathon and running was the only reason I was in his office. 

Then he said that if I’m going to try running, I need motion controls shoes as well. Saucony CementBlocks or something. Absolutely miserable shoes, with zero flex and heavy as fuck. 

I ditched it all and started running barefoot. I actually went back for one more visit because I had prepaid for it with the orthotics and his physio examined me. After a year of barefooting, my arches were strong as granite and my pronating was completely gone. Along with my shin splints, knee pain, and hip pain. 

When the doctor came in, he spent about ten seconds with me and the physio. 

“It looks like you’ve improved.”  “Barefoot running did it”. “That’s dangerous, be careful” and he left. Fuck that guy.
[hbirsww] (score 8, diepte 1) Yay for scientific method!!!
[hbjora0] (score 7, diepte 0) > my doctor said I had feet that were unable to be barefoot, ever. Not even to walk to the toilet in the middle of the night.

Wut. Is he a *chiropractor?* Are you sure he's a *medical* doctor?
[hbj5glf] (score 6, diepte 2) My plantar fasciitis was always paired with arch pain. I did a lot of stretches in attempt to strengthen my arches, and I personally think that constantly supporting the arches isn't ideal. That said, I despised arch support even as a kid. And I don't know whether it's actually scientific that support leads to weaker arches.
[hbjwr11] (score 5, diepte 2) I just started getting stride rite for my little one. They aren’t barefoot shoes but do have a natural foot shape. Between Amazon and target, they’re often less than $20.
[hbj51ak] (score 5, diepte 0) I think when it comes to stuff like that it's much easier to deny whatever is being presented then rethink how you have conceived of yourself for whatever extended period of time. 

I've been having soreness in the pad of my foot due to improperly landing too much on the forefoot. And rocks. And lack of any shoe at this point. It kind of sucks but new shoes will fix it in a few weeks. And altering running form a little to fix it. 

Don't lose any sleep over people who don't want to help themselves.
[hbjqeqr] (score 5, diepte 0) If you genuinely want to help those people you need to form a new group with different underlying values. Groups' power is in its group power. Try to find people who got rid of their pain with minimalist shoes or barefoot activities and want to help others. It probably has a slow start but your ideas wouldn't get buried under group pressure.
[hbjo7zu] (score 4, diepte 3) > supporting the arches isn't ideal

If you support a bridge arch it collapses. The same goes for foot arches. For different reasons perhaps, but still true.
[hbjpiw3] (score 4, diepte 4) Well, if my children benefit from it, then it's worth the money imo.
[hbjpgi6] (score 3, diepte 3) If you are ready to pay 60€$£ most of the barefoot brands have kids size.
[hbkb0i6] (score 3, diepte 2) I've been happy with wildling shoes although I've only gotten the adult ones. They have lots of options for kids sizes.
[hbjvw82] (score 3, diepte 1) Since I started wearing my Xero’s I’ve noticed other people’s boxy, cushioned footwear a lot more. 

It makes me cringe when I see how little their foot moves when they walk.
[hbirp6s] (score 3, diepte 0) Hey!!!! My situation is very similar. More cushion in a shoe irritates my PF. Front of heel. Less cushion is more comfortable. The most drop in a foamy I can use is 4mm in a saucony kinvara. Other than that shoe, the moderate cushion Altras like lone peak work for me. That and Xeros. I also have a friend who switched to a hoka and developed PF in that shoe. Switched to her previous model ASICS and symptoms started to abate. Lots to think about.
[hbjxzqd] (score 3, diepte 0) I had PF for a while after running 6 miles a day for several weeks in "distance insoles". They had a heel pad and a significant arch support. After getting very flat insoles from the podiatrist, I put two and two together that having an arch support slamming into your arch as you run is a bad idea. Your arch isn't supposed to be bearing weight. The heel and ball of your foot hold the weight. I switched to barefoot and have been running 5 miles a day for 9.6 years now. I don't have any problems.
[hbk1qtc] (score 3, diepte 0) I went from some very cheap plimsoles to a pair of £120 new balance shoes and instantly got plantar fasciitis. Switched to unshod running and barefoot shoes and never had it again. 

As far as converting people to barefoot running / minimalist shoes I don’t even bother. Keep it as your secret weapon
[hbjadpg] (score 2, diepte 1) What shoe brands do you get your 5 year old? Nike has the widest toe box I can find.
[hbjmeau] (score 2, diepte 2) I need this answer, too.
[hbka7ya] (score 2, diepte 3) My kid wore the tsukihoshi brand for the first few years of his life. Beautiful designs, super flexible and zero drop. A little pricey, but they’ve gone through a few rounds of hand-me-downs by now and held up great.
[hbkru4m] (score 2, diepte 0) I had plantar fasciitis.  It wasn’t terrible, though at one time I got some arch support insoles.

I haven’t had it since switching to Xeros last year.  Like, I haven’t even thought about it.  Forgot it was something I used to deal with.
[hbj0cr6] (score 1, diepte 1) Do you have similar thoughts about arch support? I am suffering through plantar fasciitis as well and I'm trying to figure out what makes my pain the worst. I definitely feel the best when I am better food at home
[hblk1k8] (score 1, diepte 2) Mine flared when I went back and forth, from arch to none.

I spent two weeks on a ladder and that stretched my arches. I'd wear Keens (arch) and they'd tighten and then Chuck Taylors (no real arch) or barefoot and my arch would stretch--pain!  I started running again about that time; Asics with cushion and arch.  I was hobbled (plus, knees and back) as I'm a heavy runner.

Soon, I realized that swapping back and forth was aggravating it. This is when I, too, read BORN TO RUN and Dick's was selling Nike Free Crosstrainers in the bargain rack and I tried them.  I knew I had to make a choice--all arches or all barefoot.  One run in the Nike Frees made me a minimalist.  That, and my back pain--I took a chance and won.
[hbmim43] (score 1, diepte 2) My personal experience on this was that going from nothing and somewhat flat feet/pronating and a host  of other issues that came along with it to using supportive insoles to then going barefoot was the trick. I feel that you have to consider where you are and where you want to go. Starting with the insoles helped push my foot to where it should be and got muscles and other things used to it. THEN going minimal footwear and so on furthered build upon that.

So I think they can be like anything a tool in helping along, but becoming reliant on them is often I feel where people go wrong rather than continuing on with building strength and so on.

I still use insoles in my snowboarding boots because I've found otherwise the tight fit of them really tries to collapse the arch too much so it helps in having my foot be where it expects to be.
[hblkevv] (score 1, diepte 3) I did, too.  The lack of arch and wide toebox was a big seller.  I had read that stiff soles was good (I can't remember the logic--15 years ago!) so it all around worked.  Plus, cheap and sturdy (and cute).

When they hit elementary school, we moved to indoor soccer shoes.  Tighter toe box, but Sambas and Pumas were fine.  They last, too.
[hbn2d90] (score 1, diepte 2) Anya Jensen reviews children's shoes. You might find something useful on her website:

* https://anyasreviews.com/barefoot-dress-shoes-for-kids/

cc: u/AndreLoiseau
[hbj08ts] (score 1, diepte 1) Do you feel like arch support is just as bad for your feet pain as the cushions were? I am going through some similar problems and I am trying to isolate whether it's the cushion or the arch support or both those are making my pain worse I just don't know yet. The only thing I know is that I feel much less pain at home when I am barefoot.

I got my Lone Peak recently. I love it but the arch support is higher than I would like.
[hbj1tlc] (score 1, diepte 2) I don’t notice any arch support in Lone Peak. The sole is engineered to be flat. I am anti anything telling my foot where it needs to go. Looking at my LP5’s there isn’t any arch support. But in general, I don’t like arch support in running shoes. Your feet were designed to absorb that impact. Your arch doesn’t need support if you redevelop that suspension system.
[hbj2wu5] (score 1, diepte 3) Well really? When I run my hand through the sole I can definitely feel that arch bulging out, I also feel it when I'm wearing the shoes as well. Maybe your arches are really high?

How long did your planter fasciitis pain last? I'm three months in and I don't seem to be getting too much better unless I am home being lazy.
[hbjanu3] (score 1, diepte 4) I don’t notice any arch at all when they are on my feet but I’ve also been working on strengthening my feet for years on and off. Don’t know if that helps. I had originally switched to a cushion shoe about a year ago. When I noticed the pain I switched back to my old standbys of kinvara and lone peak and the pain has greatly diminished and we are about three months out. I probably need some down time from running to really speed up the healing but meh.
[hbk85e9] (score 1, diepte 4) I also have Lone Peaks (gift from my “unconverted” sister) and I’ve also noticed some arch support. I tend to wear running sandals and I’m barefoot all the time at home, so maybe I’m more sensitive to the feeling of arch support?
[nwmk8xg] (score 1, diepte 4) Same. Home being lazy. 3 mos.
[nwmjcei] (score 1, diepte 1) I got PF wearing Hokas too!
[nwnu4u7] (score 1, diepte 2) I’m always in floppy shoes these days. Look up Xero shoes. I like redback boots too. I spend a lot of time around horses so the boots are a necessity. Certainly the massive cushioned shoes are not a panacea. My hips and knees ached with Hokas too.  No thanks.
[hbj8xjg] (score 1, diepte 0) My plantar fasciitis improved by not wearing flip flops everywhere. I'm not saying it's fixed, but at least I'm happy when I stand up in the morning. I am a lot more barefoot around the house and outside.
[hbjd2ps] (score 1, diepte 0) [https://www.instagram.com/p/CTNk6wvhLlh/?utm\_source=ig\_web\_copy\_link](https://www.instagram.com/p/CTNk6wvhLlh/?utm_source=ig_web_copy_link)
[hbldkj1] (score 1, diepte 1 OP) Yes. Two different doctors told me this and they said the house shoes had to have heels. 

Because I was walking wrong AND always with heels, I couldn't be barefoot even if I wanted. When I tried, my foot cramped up and stayed messed up all day so it confirmed what they told me. I even had to carry around extra pair of clean house shoes for visiting people who had a no-shoe's-in-the-house policy. I had no strength in my ankles to even do a proper walk. I couldn't even stand on my tippy toes.
[lm18gx0] (score 1, diepte 1) literally barefoot?
[lm1df16] (score 1, diepte 2) Not literally barefoot anymore (although I’ve run about 3000 miles barefoot). I wear Vibrams now. I have about 24,500 miles so far and I’m at 12.5 years. Still going strong!
[jnpwv0g] (score 1, diepte 0) It's your choice if you stayed on the forums or not.Most people leave when they're healed. But I was lucky there were a few left that shared the good news of minimalist shoes,strengthening/mobilising  legs and feet.

It's definitely different because of the repeated "never go barefoot" comments from the brainwashed.

I chose to stay to help get the message out there so that someone like myself gets the chance to hear it.A sort of being grateful and giving back.Choosing to share when I think a person will recieve it.I believe it definitely saved me years of pain and drama.

Science has caught up.A recent study came out saying just wearing minimalist shoes for 6 months strengthens feet by 60%
[k4satun] (score 1, diepte 0) Same story here. I’ve been struggling with PF type symptoms for 5 months. Then I realized my feet hated arch support. Improvement came when I switched 2 weeks ago: no more calves raises and stretches but foot core (balance, short foot exercices etc) and switching to vibram (beware, I’m a natural front stride so that’s easier for me and yet I transition super slowly).
[lqh5he3] (score 1, diepte 0) As someone who has been in barefoot, zero drop shoes for 3 years I just wanted to add my comment here for anyone who is researching plantar fasciitis. I just developed it in my right heel and I am already in these shoes. While it may be a fix for those who are wearing non zero-drop shoes, as OP mentioned be VERY CAREFUL AND SLOW (slow as in over 8-12 months) transitioning to barefoot shoes as it will require a lot of strengthening and adjusting. But barefoot isn't always the answer. Idk what my underlying problem is that cause me to develop, but I'm guessing muscle tightness. I'm terrified after doing research on PF how many people just deal with it as a lifelong problem. At 33, never having had it before, I'm doing everything I can to figure out how to fix it and am willing to try anything to make sure it's not a continuous injury. People are crazy just accepting it.
[mccaf17] (score 1, diepte 0) We are researchers working on footwear to help with Plantar Fasciitis, we’d love to hear your experience, please take part in our survey on your footwear and Physical activity. (There is 3x£20 prize draw gift vouchers at the end too) https://forms.gle/zL736GS9pe6G1iKz6
[odxr2tj] (score 1, diepte 0) I started having foot pain that mimicked plantar fascitis a year ago. I went to three podiatrists that all said thats what I had and tried to sell me treatment that ranged from $6000 - $10,000 for custom orthotics and foot therapy.

I thought to myself no way, this is silly. My father made a joke saying you work 24/7 you are low in Vitamin D. I went to my primary doctor, I was actually severely deficient and was prescribed 50k IU for 3 months. Basically 1 pill a week for 3 months. I've completed the regiment, retested, back in the green. I have zero, I mean ZERO pain now. I wanted to share my story as we all work indoors mostly nowadays aside from a select few, and in researching, a majority of America is Vitamin D deficient. It was D2 by the way, not D3, that I took. Goodluck all

=== THREAD 1r791qa ===
SUBREDDIT: r/BarefootRunning
DATUM: 2026-02-17  SCORE: 14  REACTIES: 33
TITEL: Plantar Fasciitis
POST (source_id=post):
I’ve had plantar fasciitis for about a year and nothing seems to help. I’ve been to a podiatrist and he gave me cortisone shot, recommended inserts, night splints and nothing seems to help. Does anyone have any advice?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o5wn49p] (score 10, diepte 1) Anecdotally, this specifically overloaded my feet. Made things better and then much worse. 

It needs to be a mixed approach of calming the injury down and then building strength and tolerance.
[o5vwu3m] (score 10, diepte 0) Something up the chain might be weak/tight/out of alignment. Think ankles/hips/glutes/quads/etc. I dealt with PF most of last year and didn’t see any progress until i finally started doing weight training again. Something somewhere is out of wack that is causing you to put more load on the fascia. A cortisone shot and inserts are just temporary relief that won’t address the root issue
[o5vrnku] (score 8, diepte 0) Just go barefoot
[o5x72mz] (score 5, diepte 0) I started by wearing my orthotic inserts in barefoot shoes. Then I did foot exercises and stretches I found by searching “plantar fasciitis” on r/footfunction. Then I started taking my orthotics out for short periods, then longer and longer until now my feet are strong enough to support themselves, and I have no more plantar fasciitis. I think it took about a year to heal.
[o5vq32o] (score 3, diepte 0) Sounds like you have a pretty bad doctor, find a new one that is barefoot friendly. No doctor is better than a bad doctor. 

[https://thesock.com/](https://thesock.com/)
[o5wq8yj] (score 3, diepte 3) Compensation mechanism
[o5wlxfd] (score 3, diepte 0) Airrosti therapy followed by a switch to barefoot shoes is what got me through PF.   Airrosti addressed the core issues and going barefoot strengthened my feet.
[o5xb9hx] (score 2, diepte 2) Did you make the transition where you built up your tolerance to barefoot shoes over 6 months and do toe yoga along with it? 

Or just started wearing them 100% of the time?
[o5whx96] (score 2, diepte 0) Rest & time off feet to let your feet heal. Ice baths for the feet make them feel better. Olukai leather flip flops with some foot shaped support can be relaxing. Think about your running stride, eg picking your rear foot early to avoid forefoot push-off and loaded foot flexion can reduce stress on the bottom and back of your foot. Keep up your cardio with something like cycling, as long as it doesn’t irritate your PF. The various stretching and strengthening exercises may just increase irritation and inflammation, so be careful with those. They never helped me. Good luck! It *will* go away.
[o62vyl6] (score 2, diepte 1) This is what I did, same results, but for me it was closer to 9 months. When switching to barefoot with no orthotics, i would walk down the street for 2 minutes, then walk home. Did that for a week and then stretched it to 5 minutes out, 5 minutes back. Then 8 minutes out, 8 minutes back, etc until I was able to walk over a half hour. At that point, the PF was gone. I also did foot stretches and strengthening, calf stretches and strengthening, and ice packs along the way.
[o5xagua] (score 2, diepte 0) Based off what I’ve read there’s two ingredients:

Step 1) Stop doing the things that are making it worse so your injury can heal enough to where you can start strengthening your foot. This is impossible for some people because you might have to stop walking altogether. Going barefoot usually makes this worse. I stopped going barefoot and running and wore oofos all the time at home along with some other things and was able to make the pain almost completely go away.

Step 2) once you can train your feet without it being way worse the next day, very gradually strengthen your feet. If it hurts a lot more the next day you did too much. Calf raises, towel scrunches, rathleff protocol etc. Possible walking or running barefoot could help here? I’m stuck here. I run 3 miles in shoes or walk around barefoot for 10 minutes and pain is a little worse the next day, but that’s probably good?

Hard to say when you’re ready for step 2, but if walking barefoot is very painful or makes it hurt a lot more the next day, you’re not ready to go barefoot. 

I won’t be surprised if I never recover from this injury and just learn to live with it. I’m 13 months in, although I ran like 800 miles last year, including a full marathon, all in shoes. I tried shoes with a slightly lower toe drop which made the PF much worse.

Would love to be able to walk barefoot or run barefoot someday. We’ll see what happens. Running in shoes doesn’t make it much worse as long as I run slow
[o5xp1zn] (score 2, diepte 0) I used you tube to look up various stretches of the toes and massaging. Cured mine well.
[o5xveq0] (score 2, diepte 0) I strengthened my feet and calves, and transitioned to zero drop shoes.

No more PF, tight hips or lower back pain.

This is after a useless chiropractor told me to buy his expensive orthotics!  

From now on, I do my own research!

Good luck!
[o5xxom8] (score 2, diepte 0) My PF started about a year ago now, first on the left, then on the right side and it's pretty much gone now, occasionally i get a little aching when stepping on something with a sharp edge, or had a walking intensive day.
Which is crazy when i look back at it, cause i couldn't walk barefoot for the first weeks.

From what i learned your rehab depends on why you got the PF.
In my case i walked too much, too early in barefoot shoes, so my plantar fascia couldn't hold up with the stress i put on.
What i did was strengthen the muscles in my foot thru exercises like short foot, toe curls, calf raises, lifting the toes while standing on your heel to work your shins, single leg deadlifts are also great for balance and working the whole posterior chain.
Also walking on the out and inside of the foot can help strengthen, but be careful with this.
You can find a lot of instructions and variants for these exercises in google or YouTube.
As others have mentioned, injections, the ball rolling and stretching brings short term relief but does nothing for you in the long run.
Shockwave therapy seems to have helped a lot of people from what i have read.

As i said it depends on why you have PF and in what condition your foot is. People with a flat foot can take some relief from wearing inserts, but that should only be a temporary solution.
You can wear shoes with a higher drop to take the stress out of your tendons and gradually work towards zero drop, if you want to.
I personally wore zero drop shoes the whole time but with a good amount of cushion and started slow with Barefoot shoes. At first only in the gym, then on short walks and now pretty much all the time. 

Sadly I can only refer to my case and my rehab, since I'm not a PT or something and don't have any expertise. I listened to a lot of podcasts and watched some YT videos. This approach helped me pretty good, hope this might help you.
Sorry for bad English, not a native.
[o5zsijg] (score 2, diepte 0) I had PF for a few months, what fixed it was taking a break from running and doing heel stretches off the end of a step every day (put your toes on the step, drop your heels for about 30-45 sec).


I got one of those boots you wear at night but couldn't stand sleeping with it on.


I used to never stretch before running, now I stretch every time. PF sucks.
[o5xaky2] (score 1, diepte 1) Strassburg socks worked for me!
[o5wq1lp] (score 1, diepte 2) Can only inward rotate if not landing properly, no?
[o5x23om] (score 1, diepte 0) There’s a post in this community I think that could really help from some time last year:

https://www.reddit.com/r/BarefootRunning/s/k52NPP2D05

Please let me know if there’s a better way to share links like this!!
[o5x6fma] (score 1, diepte 0) Try the exercises in the book pain free by Pete Egoscue.
[o5xtyvg] (score 1, diepte 0) my physio cured mine with three shock wave treatments
[o5xu1cx] (score 1, diepte 1) warning - it hurts like hell
[o70d3uj] (score 1, diepte 2) True, it does hurt, but the last one I had was probably 10 years ago and haven’t needed one since. So time and success made me forget that! It’s like getting hit with a tiny hammer and then it stays a bit sore for up to a couple of weeks, but it beats hobbly around for months or years (IMO)!
[o6c1lgv] (score 1, diepte 1) I can also recommend shockwave for PF. You still have to all the PT things, but shockwave will jumpstart your recovery. I don’t think it’s recommended in the early stages, but if you’ve been suffering for awhile, it might be worth a try. I have never found insurance (US) to cover it, sadly.
[o5yc82k] (score 1, diepte 0) Before my PF, I ran in vivobarefoot shoes for at the least 5yrs or so. I got PF at the end of last year. I took Jan and Feb 2025 off while stretching. It didn’t go away so I started running again, stretching and stretching with no real progress. After 6 months or so I bought the Theragun Prime and after a month my PF was gone. I think the Theragun was able to massage deep into my foot muscles and relieve of my PF. It’s expensive but I think it’s really worth it, especially after a year or so, it might be worth giving it a try. Buy it on Amazon, you can always return it with in 30days, by that point you might start to see some relief and convince yourself it’s worth the expense.
[o5yu0a6] (score 1, diepte 0) I used KT tape and transitioned into vibram five fingers. If your work won't allow those look at Lems or vivo barefoot, etc.
[o5z6ge6] (score 1, diepte 0) Give yourself some good foot massages.  

Use KT tape to see if it improves the pain.

Stretch your feet, but don’t pull your toes up, curl them down, basically stretching just the top of your foot and taking all the tension out of your arch.

Use foam inserts in your shoes.  You can take those out when the pain is gone and then work on strengthening your feet walking barefoot or going minimalist shoes.

Take as long a break from running as you need till the pain is gone 100%.
[o5zfk70] (score 1, diepte 0) This helped me fix mine after a decade of suffering: [https://www.youtube.com/watch?v=NE0GqcRb9f8](https://www.youtube.com/watch?v=NE0GqcRb9f8)
[o5zg7vu] (score 1, diepte 0) I'm wrestling with it, too.  I started this new stretch last week and it has helped enormously.  Stand barefoot, balancing on the balls of your feet.  Raise your heels.  But shift so that it is the outer or lateral part of the ball of your foot that's taking the weight as you raise your heel.  
I am doing this in addition to foot massage, calf stretches, and every other kind of foot and ankle strengthener that I can think of. 
I have also taken a break from running.
Also, I took half a dozen pieces of cloth that I use for rags. I tied knots in them and put them in a pile on the hardwood floor. I walk over them a few times a day in bare feet to give a deep massage to my feet and move the bones around.  It feels good!

Good luck!
[o5zgjcn] (score 1, diepte 0) I had PF for about 4 months. Went to podiatrist and got an ultrasound to confirm, I got a nite splint, Trilock ankle brace. Pretty comfortable. I wore that at nite and used Kinsey tape during the day. Look up how to tape for it... That's what fixed me up.... Good luck!
[o5zhbwh] (score 1, diepte 0) Oh, that podiatrist wanted to sell me custom inserts for 400 bucks.... Nah.... KT and calf raises off a step and the nite splint... Good luck with it!
[o5ziz4g] (score 1, diepte 0) I’m checking out Bp157
[o601qqw] (score 1, diepte 0) Plantar Fasciitis has become a catch-all term for heel pain, when really it refers specifically to inflammation. Inflammation is often triggered by an injury, often caused by overuse, which is why just treating inflammation is never enough long term. Doctors often treat the symptoms, and encourage rest, assuming pain and inflammation will leave over time. Which is only true if it is just inflammation.

If pain is in the heel (like it was for me), it is possibly achilles tendinopathy / tendinosis. Which means micro-tears or stress injuries in the tendon could be the problem. Rest and ice and massages and splints and new shoes and insoles will not suffice. The long term solution to this is progressive loading. For the heel/achilles the regimen is a gradual progression of eccentric heel drops depending on your pain level. If you have a step to use, you can do them. But you have to stick with it.

I recommend Steven Low's approach in Overcoming Tendonitis (spoiler: it isn't tendonitis). Many Physical Therapists will recommend similar approaches. Yours could be different, but it's worth the read. 

[https://stevenlow.org/overcoming-tendonitis/](https://stevenlow.org/overcoming-tendonitis/)
[o62zyi7] (score 1, diepte 0) Look into a course of Shock Wave therapy  (ESWT)- it's a very effective initial treatment for Plantar Fasciitis, If you still have pain after that you should look into Platelet Rich Plasma (PRP) for your Plantar Fasciitis.  PRP is very effective - it harness your own body to repair the Plantar Fascia. Try to find a place that is experienced in both of those and that does highly concentrated PRP (ie at least 10x concentration.)   
  
Good luck.
[o65ml9x] (score 1, diepte 0) If you get it while using barefoot shoes, I’d work on foot strength first and then things to address form like hip flexor mobility, etc.  I started a program doing kettlebell swings (the Dan John 10K swing challenge) and that was the biggest thing that helped me.
[o5xm91p] (score 0, diepte 0) Going barefoot isn’t going to help you recover once you’re injured! That BS is from people who haven’t suffered from chronic PF -itis/osis. PF is really tough to heal and takes a long time (like over a year for me). I took 53 days off running and did regular shockwave therapy. Wore super soft shoes (NB Rebels) any time I was on my feet (right out of bed). When I started running again I took it easy and wore Rebels. Strength training and stretching required. Quit wearing my Blundstones. Now I can run in Lone Peaks again and my feet love them, but more than a couple of longer/harder runs and my feet get sore again. So I reserve them for my really long trail efforts when I need my feet feeling happiest. I wear Topo Vistas or Rebels for most running now. I go barefoot at home and at the beach, and doing plyometrics. I have pretty ideal running mechanics and the PBs to show for it but still got PF. Injuries aren’t all preventable with barefoot running I’m afraid!

