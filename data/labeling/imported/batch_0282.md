# Label-batch batch_0282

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
Schrijf het resultaat naar `batch_0282.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 5vi67d, 3oud6z, xnnogo, 1hsy6z0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 5vi67d ===
SUBREDDIT: r/xxfitness
DATUM: 2017-02-22  SCORE: 28  REACTIES: 42
TITEL: What's up with this toe pain?
POST (source_id=post):
I have a sore big toe joint; the one closest to the foot. I can't remember injuring it but this is the second time it's suddenly become sore seemingly out of nowhere. I run and lift weights (dumbbell and kettlebell work mostly) but again, I can't remember injuring it.

Anyone else experience this kind of pain on occasion? Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[de2aian] (score 14, diepte 0) you might be experiencing arthritis in your big toe joint - this happened to me and it was very painful off and on.
[de2fdns] (score 13, diepte 0) It could be gout.  [https://www.niams.nih.gov/Health_Info/Gout/gout_ff.asp](https://www.niams.nih.gov/Health_Info/Gout/gout_ff.asp)
[de2bn4n] (score 11, diepte 0) Look up bunions. I know it's not the scientific name, but I'm an English major too.
[de2aebd] (score 7, diepte 1 OP) The part right before the toe, I guess. The joint that connects the TOE PART to the FOOT PART. (I was an English major.)
[de2atm9] (score 6, diepte 0) Is this common?? I have it too, for years now, and it drives me mad.
[de2bwqz] (score 6, diepte 0) Could it be the extensor tendons?  My feet hurt right at the base of my big toe on top of my foot if I've been doing a lot on my toes.  Also bothers me if my shoes are laced too tight.  Usually a few days in a different pair of shoes/barefoot and taking it easy calms it again.
[de2mr20] (score 5, diepte 2) Is it red/swollen/warm to the touch? All cases of gout I have seen are pretty obvious as they are red, swollen, warm to the touch. It is also a genetic thing.

Is it large or is there a lump?- could be a cyst or bunion

Or it could just be inflamed from wear of the shoes, are your shoes tight or are you wearing constricting shoes?
[de28xmw] (score 4, diepte 0) Is it in the toe itself or the metatarsal (the part right before the toe)? Because I have that problem and idk what the heck it is. :/
[de2cqlv] (score 4, diepte 0) Okay this. I am not suggesting that my case is your case but if you take 3 days off and the problem persists you should really go to the doctor to check it out!

I had pain in the same area of my big toe and kept running on it anyways for 3 months. I thought it was a tendon or muscle issue so I kept trying to stretch and roll my foot out and I actually started to make my foot swell. This was weird and yet I still waited a whole month later to go to the doctor.

Turns out I have a stress fracture in my fibular sesamoid (it's basically in three pieces right now) and I am actually missing my tibial sesamoid in both feet! I was in a walking boot/ on crutches for 2 weeks and then my fracture actually got worse and now I'm in a leg cast with a toe plate and on crutches. Boy am I miserable too. The cast comes off next week so I can get X-rays done to see if it's healing. If the fracture doesn't heal then it will be declared an nonunion fracture and I will have to have the bone removed. This will cause lifelong problems with having an active lifestyle as I basically would lose all function of my big toe.

So this is the dramatic side of ignoring foot pain, not seeing a medical professional because I just thought it was something small that I could handle on my own. Definitely if the problem persists think about going to the doctor. Even my doctor thought it was just metatarsalgia over a fracture until he got the X-rays and saw for himself. 

Edit: Just to clarify what my symptoms were: pain on the underside of my foot/ ball of my foot at the MTP joint, increased pain when trying to go on tip toes, increased pain when trying to balance (yoga) on foot, developed a habit of walking/ running in a supinated fashion to avoid pain, increased pain when  lifting the big toe back, and other than that when I was off my feet or just simply walking no pain at all (which is why I belittled the problem)
[de2oxm9] (score 4, diepte 0) Turf Toe... aka, Halgus Rigidus . Happens to jumping, running athletes. Football players are the classic subgroup. Rest, anti inflammatory meds and inserts help most. A standing X-ray helps if it's not resolving.
[de2aty6] (score 3, diepte 2) YEAH! Mine too! It's been bothering me for a few months now, but I'm fine as long as I don't stand on my toes too much or do any jumping specific movements (like jump squats) And sometimes when I walk for prolonged periods of time. I need to go to the foot doctor one of these days. =/ I was thinking maybe it's "turf toe", google explains it better than I could.
[de2elj2] (score 3, diepte 2) Under the ball of your foot? It could be the FHL tendon, not a bone. Maybe tendonitis.
[de2fhzd] (score 3, diepte 1) I have this pain on occasion too OP. I just looked up causes yesterday and bunions seems to be the likely culprit. Mine seem to be not toooo bad yet, but I blame having bad shoes when I started out running 3 or 4 years ago. I have since then switched to much better shoes all around, and I find I only aggravate it on really long or intense runs now. 

I have decided to start taking better care of my feet and doing some stretching routines and self massage everyday. Apparently you can't reverse what you already have, but you can stop it from getting worse.
[de2c2dl] (score 3, diepte 0) As some one else mentioned, it could be a bunion. I have small (preliminary) ones on both feet and I injured one foot through a sort of hyperflexion movement, and have had pain on and off ever since (about 2 years). Consider visiting a podiatrist, I had orthotics made with a reverse mortons extension on the foot where I have pain, and I've found that it really helps, I also am a candidate for corrective surgery if I wanted to go that route. This might not be you at all, but you sound similar to me so I thought I'd chime in! The podiatrist would likely have good advice if your able to see one!
[de2eyl6] (score 2, diepte 3) Not OP, but for me in more like.. inside? When I press on it nothing feels broken. When I jump and walk too much it starts hurting again. It swelled up one day after a jump-heavy workout so I've stopped those.
[de2lmmg] (score 2, diepte 1 OP) I thought about bunions. I wear very comfortable, casual shoes all the time so I didn't think it was likely but I'm gonna read more about it. So annoying 😖
[de322wx] (score 2, diepte 1) I gave myself extensor tendinitis this year from wearing too big of flat dress shoes. I had to pull my toes up to keep them from sliding off and after awhile, I got a knot in my extensor tibialis muscle that caused the tendons to retract and get incredibly sore. I honestly thought I had a metatarsal fracture.

I had to get the knots out (multiple massages) and change the type of shoes I wear. I also have to watch myself so I don't sit with my feet up on my toes during the day - a bad habit caused by short legs and tall chairs.
[de2bxpe] (score 2, diepte 0) I feel like any kind of single-leg work where one foot is elevated (like step-ups or split squats) have the tendency to do this to my feet. Like another poster mentioned, I do have bunions, and I've had them since my childhood. I would probably try and keep a journal of what you're doing and see if there are any particular movements/exercises that exacerbate the pain.
[de2lqo2] (score 2, diepte 1 OP) Whoa. I'm sorry you have to deal with this, but thanks for letting me know. I am very much in the JUST IGNORE IT camp about things like this so it's good to hear about what can happen sometimes.
[de2d1r3] (score 2, diepte 0) Rheumatoid arthritis?
[de2dyo0] (score 2, diepte 0) I used to get that when I was running.  ( I run in barefoot shoes and it happened when I was running on alleys with potholes if I landed on rocks with my forefoot) . It would usually abate if I spent some time flexing and pointing my toes for a few days and taking a break from running
[de2e4ip] (score 2, diepte 0) It might also be a stress fracture.
[de2jkgc] (score 2, diepte 1) very common if you eat high protein diet.
[de2lj56] (score 2, diepte 1 OP) GOUT! I am a vegetarian but I'm gonna read more about gout!
[de2g61k] (score 2, diepte 0) Check out Sesamoiditis! It's an inflammation of the tissues around the sesamoid bone under your big toe. Pain localizes right under your big toe. I have the same issue and find that rest and not doing any high impact to it gets rid of it. Mine comes back in random bouts but most often it's after high impact.

http://sesamoiditis.org/
[de2mxfr] (score 1, diepte 4) You need to be careful about foot injuries, and should definitely see a dr. You don't want to continue working out on a stress fracture, and like someone else posted there is a tiny bone in the ball of the foot called the sesamoid bone. If that bone fractures it's a pain in the ass to heal. 

I had tendinopathy, which lasted for years. The only way to diagnose that is with an MRI. 

It could also be Morton's Neuroma. There are so many things that can go wrong with the foot.
[de36bg7] (score 1, diepte 5) You're absolutely right. I'm switching insurance companies in two weeks  and going on vacation in one week, so I've been putting it off :/ I'm making all kinds of excuses because I hate going to the doctors and I can't afford a billion tests! But obviously my health is the most important thing so I have no choice. Thanks for the kick in the butt, I needed it!

EDIT: Just looked up the sesamoid bone... it's spot on to where my pain is. Then I went to http://sesamoiditis.net/ and I pretty much fit it to a T. Gaaaah!
[de36v6v] (score 1, diepte 6) Don't stress out, I was absolutely *convinced* I had sesamoiditis and that I would need a walking boot, but it turned out to be the FHL tendon. I went to PT for 3 months and it's healed, it only acts up occasionally when my mileage peaks at 60mpw. I spent far too long in pain though before I caved and had an MRI.
[de2ncro] (score 1, diepte 2) That sounds like a metatarsal issue to me.  I had the same happen after I got stuck under a failed squat ( I set the pins too low). Basically I had swelling and a blister there, so I rested my foot, stretched a ton, including my heel and my IT band, and used gel cushions for all the time except my workouts.  

I'm still careful to stretch, but the swelling has gone away completely, and I'm comfortable walking around barefoot again.  Check that out, but still, might be worth a trip to the doctor.
[de304cf] (score 1, diepte 2) Bunions are more likely in people who have flat feet or have a history of wearing high heeled shoes.

Source: had a bunionectomy last year, learned a thing or two about bunions.
[de30qd1] (score 1, diepte 2) If it's a bunion, you should see a marked difference in big toe alignment between your good foot/toe and bad foot/toe. In particular, the base joint of your big toe may appear to bulge outwards (laterally) and perhaps feel a bit sore just behind the joint when you press on it. It can feel particularly unhappy if you kneel down (rolling up on the toes of your foot as you would do naturally).

If the big toe alignment isn't too bad (assuming this is still a bunion in the very early stages), you can get any number of cushions to help with the comfort / encourage good alignment. One brand I found on Amazon was a nice silicone pad which sorta wraps around the base phalange of the big toe, loosely covers the bump area, and provides a contoured wedge which fits between the big toe and the second toe. I found these fairly comfy, for whatever that's worth.

Here's hoping it's not a bunion. If it is officially diagnosed as a bunion, feel free to msg me if you're curious about what it's like to have the bunionectomy procedure.
[kwohgyj] (score 1, diepte 3) omg noooo I think I have a bunion
[de2cbw6] (score 1, diepte 0) gout?
[de2vg90] (score 1, diepte 2) I also came here to say Gout.
[de2feff] (score 1, diepte 0) Sorry you are having toe pain. I have had an issue with my right side big toe for almost a year. Came out of nowhere at first and then gradually got worse with continued exercise. 



I took almost 3 months off of working out. Then, after a month of PT, X-rays and an MRI, a steroid injection, months of taping... the doctors were stumped as to why I was still experiencing pain. Nothing helps but rest. 



I've now learned to accept it and take it easy on that toe by not doing lunges (the worst!!) and being careful and deliberate in plank-type exercises.
[de2h0n6] (score 1, diepte 0) Could be a bunion, could be gout, could be arthritis. If it continues go see a Dr to get it checked out.
[de2mf8z] (score 1, diepte 0) When I was vegetarian for a few years, I had bad left big toe pain also. Finally couldn't take it anymore and went to two different specialists (foot dr. and a rheumatologist) and both explained to me that it indeed was gout and is usually aggravated by a high sugar diet, not a high protein diet. Since most of my meals were high in carbs/sugar I had to change it up. Eating fish and chicken at first with plenty of veggies and less fruit. Now I eat Keto all the time. My last attack was in 2012, when I started to change my diet up. No more gout, I'm so thrilled. Could be worth it to you to try for a month and see if it's the higher Sugar/carbs foods causeing it. Good luck!
[de2mgb6] (score 1, diepte 0) Don't discount shoe size. How much do you run? Is it road or trail? As someone who is training for an ultramarathon I wear 1/2 larger than my regular shoe size to accommodate for foot swelling during runs.
[de2peot] (score 1, diepte 0) This usually happens to be when I'm breaking in new shoes, especially if that shoe puts pressure on the top of my foot. Any new shoes lately?
[de2rz67] (score 1, diepte 0) I developed this working in the ED and being on my feet all day in trainers that were slightly too tight. The problem resolved when I bought better fitting shoes.
[de2vfvs] (score 1, diepte 0) I experienced this and it turns out I was rotating my knees during some exercises, causing a strain. Try a form check and see if you're aligned correctly.
[de37n81] (score 1, diepte 0) I had a pretty gnarly bit of metatarsalgia a few weeks back that sounds similar. I had gone on a pretty intense backpacking weekend with a 40lb pack, hiking with all that extra weight on my feet is likely what did me in.


In your case, perhaps running is the aggravator? If you haven't replaced your shoes recently, that might be worth doing. It could be you hit that area of your foot consistently on your stride and have worn down the cushioning so your joints are taking more of a beating. Also, walking around in heels (especially on super hard surfaces like concrete) can be a risk factor for metatarsalgia and might not be on your radar as a cause since it's separate from your workouts.
[de3snm1] (score 1, diepte 0) Do you do planks?
[kjns33g] (score 1, diepte 1) I'm experiencing the same pain after recently beginning an aggressive plank routine.
[kq59626] (score 1, diepte 0) Curious to hear how you are doing now? Did you figure out what was wrong? Did the symptoms eventually resolve?

=== THREAD 3oud6z ===
SUBREDDIT: r/Fitness
DATUM: 2015-10-15  SCORE: 7  REACTIES: 42
TITEL: I can't seem to squat. When I get low, I go onto the balls of my feet. If I try to keep my feet flat, I fall backwards. I think it's due to poor ankle mobility? What can I do to fix this?`
POST (source_id=post):
Hey fittit! 

I have just started going to the gym and it has been doing loads for my confidence and such. However, I cannot seem to figure out the squat, though I desperately want to. 

As the title says, I can't seem to get the squat form down. I'm 6', 185 or so lbs, decently healthy in that I have some muscle mass, good nutrition, and can run 5-6 miles no problem whatsoever. 

However, I can't seem to figure out squat form. Barefoot or with shoes, when I squat down I naturally move to the balls of my feet, which I realize is not good for squats. However, when I try to flatten my feet, I feel the need to fall backwards or widen my stance significantly. 

I find it incredibly difficult to push my butt out and still keep my back straight; when I push my butt back, I feel the need to lean forward significantly.

**Has anyone any tips for exercises, stretches, or more that I can do to get squat-ready? Thank you for your time :)**

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cw0ivkl] (score 6, diepte 0) If you have poor ankle mobility try putting two small plates (like 2.5 or 5lbs) on the floor and put your heels on each so it raises the back of your feet up a bit (to replicate wearing squat shoes).  This opens up the angle your ankles will go when squatting and makes it so they are closer to how they would be when you are standing.  It's explained more in [this](https://www.youtube.com/watch?v=0yde15WOVH0) video. Or you could just buy some squat shoes.
[cw0m0sr] (score 3, diepte 1) Also, you can't do this forever, so if you are going to do this, do some stretches to help with ankle mobility.
[cw0lkec] (score 3, diepte 0) Fix this in a few easy steps...

They really are easy!

1.  CALF flexibility.  Start stretching your calves first thing in the morning and again before bed.  It's an easy stretch.  Just find a quick fasciitis stretch routine and do that.  Takes about two minutes.  It will improve flexibility of the ankles, obviously, while simultaneously feeling amazing!

2.  Turd World Squats.  Get into that poop posture for about 5 minutes in the morning, and again at night.  You'll feel it in the hips more than anything else, then the calves.  You'll definitely need to do it in 30-40 second "sets" to get it done at first.  This will help with hip and ankle mobility, while simultaneously being great for your posture and core stability.  

3.  Goblet squats.  Do them light.  25 lbs or something like that.  Really focus on sitting back, not down.  The 25 lb weight out front will help counter balance you so you won't feel like you're going to fall backwards.  Focus on squeezing the core and posterior chain and exploding out of the hole.  It'll help you feel more confident and find the correct stance width and groove.

Shouldn't take more than a couple of weeks for this to really start helping you.
[cw0jvhu] (score 2, diepte 0) I have only been lifting for a year, so you can take what I say with a grain of salt, but I am the same height and weight as you and had the same issue. I have long legs relative to my torso, so I am not designed for squatting. I spent months working to improve my mobility to little avail. What I found, as of a couple of weeks ago, is that if I widen my stance, I can squat low and keep the weight on my heals. http://www.bodybuilding.com/fun/secret-of-the-perfect-squat-widen-your-stance.html

Give it a go, it might work for you too!
[cw0o9i4] (score 2, diepte 1) Don't over do the wide stance though. The wider the stance, the more hip flexibility you need, and the harder it is to hit depth. Also, the wider you go, the easier it is for the knees to collapse inwards.
[cw0n679] (score 2, diepte 2) A 2x4 is significantly larger than a 1.25kg plate - I'm not saying use it religiously, just until the mobility is there to do so without.
[cw0kj3r] (score 2, diepte 0) You probably have long femurs so your center of gravity is too far back. You can front squat to move your center of mass further forward. Or use a Smith machine so you have a bar behind you to keep you from falling backwards.
[cw0i8h5] (score 1, diepte 0) Show us your form.
[cw0mxa2] (score 1, diepte 2) I don't think anyone is suggesting placing a 2x4 or a pair of bumper plates under the heels.  A thin 2.5kg or 5kg weight will give the same amount of lift as a proper weightlifting shoe.
[cw0od48] (score 1, diepte 3) Right, but what if the lifter is already wearing a running shoe that has a higher heel lift than a weightlifting shoe, and then he is making that heel distance larger by using a plate.
[cw0ts9d] (score 1, diepte 4) Running shoes have soles that compress and are unsuitable for squatting, so he should take them off and use just the plate?
[cw0v2x3] (score 1, diepte 5) Ideally get some weightlifting shoes, & don't use any plates

https://www.youtube.com/watch?v=lytCL3rm3Xg
[cw0vaoy] (score 1, diepte 6) Well yeah that's ideal, I just meant if someone could afford the shoes and had bad ankle mobility.
[cw0wruf] (score 1, diepte 4) They would be better off wearing a thin-soled lifting shoe or something similar.  Wedged heel boots designed for lifting are great but they're also quite expensive so I'd guess they're not widely used.
[cw1bhxf] (score 1, diepte 2) which is why I said use two small 2.5lbs or less sized plates because they barely lift your heel up an inch, best solution when combined with stretching to fix the mobility issues
[cw0n7uk] (score 1, diepte 2) I wouldn't say it's a bad thing to use them in the beginning, provided that you're stretching out so that you can eventually squat without - but not to become reliant on them.
[cw0o6u0] (score 1, diepte 3) Tell them what?  That they should be putting additional lifts under their shoes?

We're not talking about shoes, we're talking about using plates as a crutch instead of correcting the mobility issue.
[cw0ohoh] (score 1, diepte 4) You'd only use the plates to get a feel of what having an elevated heel is like in the squat, or if you're tight for money and don't want to splurge on shoes or shoe attachments (that have that same heel elevation).

Using the plates that way give the exact same function as the shoes would, and not everyone that uses them has mobility issues. It's near impossible for the vast majority of people to reach full depth with a high bar squat anyway, without compensating with huge amounts of buttwink or a poor barpath
[cw0nrlh] (score 1, diepte 2) I would humbly disagree, this is exactly what i did in the beginning (granted with very little weight) to work on form. Between this and practicing with no bar it worked a treat, before long I was able to squat no problem and could start increasing the weight.

But then that was only my experience I can't advise something to OP that worked for a 5ft 110 pound female. :L
[cw1bg4x] (score 1, diepte 2) /u/Hawk5tar is right, check out [this](https://www.youtube.com/watch?v=zvGr7wXQfwE) video for tips on stretching to fix your mobility issues
[cw0q6ud] (score 1, diepte 1 OP) Ok, lets say for hypothetical and actual reasons that I'm a student and can't afford shoes...?
[cw1beq9] (score 1, diepte 2) then try using the two plates under your heels to replicate wearing squat shoes
[cw0kdtc] (score 1, diepte 0) The best two methods of attack are to either raise your heels through the use of shoes/plates or to widen your stance.
[cw0kju8] (score 1, diepte 0) I am blessed with super stretchy ankles. I can drop down into a third world squat, with feet set at a range from just wider than shoulder width all the way to feet together, and stay there like it's nothing. I can even rock forward several degrees with my heels still in contact with the ground. While I don't know what exactly to attribute it to, I have an idea, and think it may help.

One thing I have always done is stretch my calves while in a push up position.[ Like so](https://www.fitnessblender.com/siteassets/video/o_light_toning_and_stretching_routine_for_flexibility.jpg).

Any lower body stretching routine since middle school (jesus 16 years ago) I have done this.

Get in an ~~push up position, (or close to it, your ass may be higher up in the air depending on how flexible you are)~~, almost downward dog position, hands on the ground and ass at an angle that's comfortable. Cross one ankle over the other, and allow gravity to bring your derriere down towards a plank position, keeping your heel on the ground, until you feel a stretch in the calf, and hold until whenever.

On top of that I also did marching band for 8 years, which places a huge emphasis on ankles and toe height, so that may have contributed as well. Also in high school, I spent a lot of time with the [Tibialis Anterior machine](https://www.youtube.com/watch?v=aGnpzvhw3Sw), which may be a factor too. Again, I don't know for sure.

In the interim, I would do some active stretching.  Get yourself to a treadmill. Jack it up to the highest incline and the slowest speed. While walking, keep your heel in contact with the belt as long as possible, then take a step.

Several minutes, a couple times a week. Do it over the course of a month and [retest your ankle rom](https://www.youtube.com/watch?v=Ys5rRzlTHso).
[cw0l1tw] (score 1, diepte 0) I had the same problem. Tried to put plates under my heels, but that was only a temporary solution. What worked for me was widening my stance a little, learning to 3'rd world squat with wide posture, and gradually my flexibility increased.
[cw0leta] (score 1, diepte 0) This happens to me.  I've widened my stance, angled my feet out the way and let my knees follow the direction of my toes, trying to keep my balance mid foot.  If my knees don't feel right or I feel like I'm going to fall backwards I stick my bum out.  I also practice squatting with my feet and knees hip width apart with no weights - I  use a wall to keep the stretch.  I can go further down with my feet on the floor than I used to.  I've never used blocks and I don't think I would to be honest.  It doesn't seem sound to me to compensate a lack of ability.
[cw0q8d9] (score 1, diepte 1 OP) Thank you, I will try all of these for a week or two and report back
[cw0yz1r] (score 1, diepte 1) For number 2 should you be holding on to something or trying to do it with your own balance?
[cw0zawr] (score 1, diepte 2) You really should not need to balance on something when doing Third World Squats.  If you need to, you probably have very significant imbalances.  

That said, if you can't stay balanced, then just put a hand on something.
[cw0onnx] (score 1, diepte 0) Foam roll and stretch calves in both straight leg and bend positions.
[cw0p5ng] (score 1, diepte 0) Biggest tip is to find out where you have mobility problems.  

The obvious places here would be the ankles, calves and hips, ankles and calves being the most likely culprit.  Basically, you can't bend enough at the ankle to get your weight balanced.  Probably couldn't hurt to do exercises to stretch those out and expand the range of motion on that chain.

You could also buy a pair of weightlifting shoes.  They give you an ankle lift and stability, so you probably wouldn't fall backwards.
[cw0qb6c] (score 1, diepte 1 OP) I have very odd hip bones and when I squat my hip bones literally jab into my thighs, its odd like I can't move anymore. And I'm not really fat, actually kind of a skinny guy...
[cw0qfdv] (score 1, diepte 2) I don't even understand how that's possible.  But, there's probably some hip stretches you need to do.
[cw0upi2] (score 1, diepte 0) I've found donkey calf raises helped my ankle mobility immensely.
[cw0yhny] (score 1, diepte 0) Try a flatter shoe as some have mentioned, try stretching your ankle (helped me after tearing mine), also try stretching your hips specifically if it gets tight as you lower yourself into your squat, your ass should be pushed out like your going to sit down in a chair that is far behind you (though your chest should remain puffed out and up). Should get easier the more you practice pushing your butt out, you can then just focus on going down and up as other form will become reflex.
[cw0is2n] (score 0, diepte 0) Practice in a chair or on a box. While strentching(calves, hamstrings, and your thorasic spine) will probably help, this is usually caused by lack of technique and weak glutes. Sitting onto a box at parallel or slightly below will help strength these muscles and teach you to squat back.
[cw0npnh] (score 0, diepte 3) It's easier to just take a week to fix the problem.
[cw0nppd] (score 0, diepte 2) Tell that to every single olympic weightlifter and a good 1/2 of the powerlifting world.

Like every other sport-specific shoe, heeled weightlifting shoes are worn for a specific purpose and suit certain squatting styles.
[cw0k0na] (score 0, diepte 0) I suffered from the same issue - Always falling back. When squatting, I do as others have suggested and pop 1.25kg weights (2.5lbs) under my heels so that my ankles are able to stretch forward and allow me to go deep. I eventually invested in some squat shoes which helped significantly. 

Have you tried widening your stance at all? I've personally found that my body composition leads to a wider (than shoulder width) squat stance which prevents me falling back even without weight beneath the feed/squat shoes.
[cw0lnee] (score 0, diepte 0) LOL at some of these comments, people are not giving you advice they are just searching for your problem on the internet....not sure how no one has given you the correct answer yet with all this broscience abundant. But all you have to do is turn your feet outward (heels inward) a bit and problem solved.

source: NASM CPT
[cw0n9da] (score 0, diepte 1) I'm curious about this answer, can you provide some additional clarification? I've been told the correct form for squats is to keep my feet pointed forward, spread about shoulder width apart or slightly further.
[cw0kdo6] (score -2, diepte 1) >The practice of placing a block or a 2x4 under the heels is common. Most gyms keep one lying around somewhere. **People use the block to make the full squat position easier to reach, and understanding why this works is necessary for understanding why you should not do it.** 

>A block under the heels tilts the shins forward by lifting the ankles and allowing the knees to move forward without stretching the ankle joints. This shin angle closes the knee angle and causes the hamstrings’ attachment point on the back of the tibia to move closer to their origin on the pelvis, loosening the muscle a little and thus decreasing the amount of stretch necessary to get to full depth. Weightlifting shoes with a heel height of between ½ and ¾ inches provide a little lift that helps tilt the shins enough to involve the quads a little more, but a heel height of 1½ to 2 inches is as bad as a 2x4. **If you are having “flexibility” problems severe enough that you need a block under your heels in order to squat deep, your problem is most likely your stance and your knee position, as discussed earlier.**

Rippetoe, Mark (2013-11-07). Starting Strength (Kindle Locations 1523-1531). The Aasgaard Company. Kindle Edition.
[cw0kds0] (score -5, diepte 1) >The practice of placing a block or a 2x4 under the heels is common. Most gyms keep one lying around somewhere. **People use the block to make the full squat position easier to reach, and understanding why this works is necessary for understanding why you should not do it.** 

>A block under the heels tilts the shins forward by lifting the ankles and allowing the knees to move forward without stretching the ankle joints. This shin angle closes the knee angle and causes the hamstrings’ attachment point on the back of the tibia to move closer to their origin on the pelvis, loosening the muscle a little and thus decreasing the amount of stretch necessary to get to full depth. Weightlifting shoes with a heel height of between ½ and ¾ inches provide a little lift that helps tilt the shins enough to involve the quads a little more, but a heel height of 1½ to 2 inches is as bad as a 2x4. **If you are having “flexibility” problems severe enough that you need a block under your heels in order to squat deep, your problem is most likely your stance and your knee position, as discussed earlier.**

Rippetoe, Mark (2013-11-07). Starting Strength (Kindle Locations 1523-1531). The Aasgaard Company. Kindle Edition.
[cw0iofs] (score -7, diepte 1) Show us your tits...I mean form
A video of you performing said squat with light weight would explain alot

=== THREAD xnnogo ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-09-25  SCORE: 10  REACTIES: 42
TITEL: Help please- Dress with sneakers? (Plantar fasciitis)
POST (source_id=post):
Hi has anyone worn sneakers with their dress? And bought a dress they wear to both  ceremony and really dance in, from the department store rack? 

We finally just booked our venue for <4 months out.  I have plantar fasciitis and can’t wear heels or flats/sandals without support anymore. We’re trying to keep everything simple and minimal as possible.

With the short timeline, I was thinking getting a dress from the department store rack somewhere? (Nordstrom’s, Macy’s?, etc). I love dancing and want to actually move/dance in my dress and shoes.

Any suggestions for dress stores and especially comfortable shoes  that don’t look super cheap/awful in pictures?  

Ps. I feel I’m in the minority here where I don’t care for all things wedding, wedding planning, etc. We originally planned to do a courthouse wedding and backyard reception but after running numbers we needed the space to host our families and small friends. All we care about is that our families/friends  have a lot of food/alcohol and can dance :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ipu9d41] (score 17, diepte 0) I know plenty of brands have bridal sneakers. Betsey Johnson and KEDS both make some that are cute!
[ipucp2d] (score 6, diepte 1) My wife wore Betsy Johnson sneakers that she bought pretty cheap (less than $100 for sure, maybe less than $50) at David's Bridal and loved them. She was comfortable all day and didn't have to change her shoes at all.
[ipug2mb] (score 6, diepte 3) We only got a few formal photos back so far, but you cannot see her shoes unless she lifts her dress to show them off. They were bedazzled bridal shoes and VERY “her”
[ipur2c5] (score 6, diepte 0) I’m wearing white converse with my dress in 20 days! I’m already tall and my dress is the perfect length without heels. And I hate flats lol so sneakers it is and they’ll be way more comfortable for dancing.
[ipucycy] (score 5, diepte 0) I wore white sneakers under my dress and it was great! Super comfortable and no one could really see them anyway. I got mine from Grace Loves Lace (because I was given a gift certificate and nothing else in their store was affordable for me lol) they’re just plain white leather and I wear them a lot now, after my wedding. 

Lots of people get wedding dresses off the rack or online from places like LuLus. Many “bridesmaid” dresses also come in white and ivory and they are a great option that’s low key and more affordable.
[ipustc0] (score 4, diepte 1) I wore those [Kate Spade Keds](https://www.keds.com/en/keds-x-kate-spade-new-york-champion-glitter/14126W.html?dwvar_14126W_color=WF52882#cgid=women-ourcollections-kedsxkatespadenewyork&start=1) to my first wedding. They're lovely and actually pretty comfortable!
[ipud4hk] (score 3, diepte 2 OP) Thank you! How did the pictures come out? I’m thinking floor length dresses they won’t be able to see if I’m posed for formal pictures ?
[ipw9wfp] (score 3, diepte 2) I’m wearing these to my wedding on Saturday - and have worn different colours to other peoples weddings and had loads of compliments on them. I hecking love my Keds!
Ps living for your profile name!
[ipuk0v0] (score 3, diepte 0) I wore these Nikes in White Platinum! So comfortable and more supportive than the bridal focused sneakers. https://www.kohls.com/product/prd-5012025/product.jsp

I wore a dress from an off-the-rack bridal boutique and you can only see my shoes in pictures where I wanted to show off my shoes. They were perfect!
[ipuk9kf] (score 3, diepte 0) I’m wearing [these embroidered keds](https://riflepaperco.com/citrus-garden-party-embroidered-mesh-triple-kick-sneaker) for my reception but if you like keds there are many other options available (several Kate Spade ones are cute too!) 

Also I would recommend looking at BHLDN for dresses. They sometimes have super low sales and if really struggling you could get a dress on a Black Friday sale but idk if I would wait that long.
[ipump44] (score 3, diepte 0) I wore Keds - they were a collab collection with Rifle paper co and are embroidered with flowers - SO CUTE! I danced in them all night and also hiked around at the top of a mountain (drove to the top but still had to walk in a bit) in them and my wedding dress. (Edit - I got them off poshmark - second hand, including still white, might be a good dress option too)

Also timeline on dress wise - still look at BHLDN! They have a range of casual to cool to traditional wedding dresses, all off the rack.
[ipv988d] (score 3, diepte 1) Same! I’m wearing all white high top Chucks. I rarely wear heels, want to be comfortable, and my fiancé is 2 inches taller than me.
[ipvm6jz] (score 3, diepte 0) If you're like me you probably have custom insoles? Honestly I plan to get a pair of white Brooke's running sneakers for under my dress and dancing. I might buy something nicer looking for photos but I just can't spend a night dancing in anything else. I'll be crying by the end of the night. If you really want stylish just make sure your insoles fit in whatever you choose. There are some orthopedic flats companies out there if you Google dive for them.
[ipwb5we] (score 2, diepte 3) Correct. Your shoes will never be visible unless you make a concerted effort to make them so.
[ipwpt2g] (score 2, diepte 4) I’m wearing white for the wedding and have a pair of cream ones that I wear to other events. I sort of wish I’d bought silver for the wedding but it’s five sleeps away so 🤷‍♀️. I’m definitely going to get the black ones eventually. Love the ribbon laces.
[iq6gbiy] (score 2, diepte 3) They are flat, but back when I just had issues with plantar fasciitis (before I developed other problems), I was able to just order a size up and put some good inserts in! With that, they were comfortable to wear all day for my wedding.
[iq6v5qk] (score 2, diepte 5) I hope you find something that works well for you and makes you feel good on your special day! ❤
[iq6fyzh] (score 2, diepte 1 OP) Thank you!! Nice! But for some reason, my feet don’t like the Nikes specifically at Kohls. I’ve tried a few times and feel they are made differently and had to return them. But Nikes are great idea! I’ll check maybe the wide option on their site :)
[iq6gp6p] (score 2, diepte 2) Flat like converses. If going for long hours I tend to vionic insoles. 

Good luck! It’s a sister brand to Anthropologie and I’ve had good success with both :)
[ipuqhcg] (score 2, diepte 0) I'm wearing silver glitter crocs! Wear what makes you comfortable!
[ipv1yg1] (score 2, diepte 0) Check out Monsoon for off the rack bridal gowns! I think if your dress is floor length it doesn’t matter what shoes you wear since no one will see them :)
[ipv21f0] (score 2, diepte 0) Absolutely. I planned my wedding in three months, without sparing anything. 
I got a designer dress custom sewn, and I plan on wearing sneakers embroidered with lace and with a big satin bow instead of laces
[ipv880l] (score 2, diepte 0) I bought a custom pair of Converse high tops. Will wear for ceremony and reception.
[ipvevuc] (score 2, diepte 0) I wore the white sparkly Kate spade Keds! I had a ballgown and you couldn’t see them at all unless I showed people and when I did show, people loved them! I was super comfy all day and night. Highly recommend!
[iq6frf5] (score 2, diepte 2) Oh girl I highly suggest calling your insurance company and asking if they will cover the cost of insoles. I did and I had to pay for them upfront and then was reimbursed. Best $550 every spent to get back two months later.  They sent me an email of all the different codes the doctors office could use to get them 100% covered when billing them. Between that and hitting the foam roller while I watch TV for a little while every night it's seriously night and day for me.
[ipvslg2] (score 2, diepte 0) Can you wear dress shoes like dansko? They have been my dress shoe savior since my plantar fasciitis started. The dansko rowan are the cutest.
[ipvst6j] (score 2, diepte 1) I also do Naturalizer for a cute shoe.

I have to wear dress shoes for work, so I've tried lots of different ones. I personally cannot wear flat tennis shoes like Keds or converse anymore because of it.
[iq6fhi8] (score 2, diepte 2 OP) Yes I used to wear heels, flats, sandals, converse ALL the time when I was younger. I honestly think that’s what contributed to not being able to anymore. 

I haven’t tried dansko but will check it out. 
I forgot about naturalizer!! I have a few pairs of “dress” shoes that were pretty comfortable. I am kinda leaning towards straight comfort running shoes now if everyone is saying they can’t be seen unless I show them on purpose haha
[ipw9dd4] (score 2, diepte 0) I'm currently planning on wearing baby blue vans day of! (My fiancé is wearing burgundy ones)

I bought a satin ballgown that I don't intend on changing out of and figured I might as well be comfy day of!
[ipx1p6c] (score 2, diepte 0) I wore keds and danced  in my ceremony dress.  but it was a bridal dress, not department store, so I can't help you on that front.
[ipuczta] (score 1, diepte 1 OP) Thank you!! I’ll look into those brands. Did the pictures look weird for any brides you’ve seen them in?
[ipwjjv1] (score 1, diepte 3) Haha thanks!    
Are you going with the black color? They're soooo pretty. I'm going with a pair of Doc Martens that a friend of mine painted for my next wedding.
[iq0qd00] (score 1, diepte 5) The color I had for my wedding isn't listed, it was a dark bluish gray and it was so pretty 😍  I love the ribbon laces, too. I'm gonna change the laces on my Docs for my wedding to ribbons. 

I wish these shoes were more comfortable for me nowadays. I developed some problems with my feet and the Keds just don't work for me for day to day wear anymore :(
[iq6fobz] (score 1, diepte 2 OP) Cute!! Is there any arch support or are they flat like converse ?
[iq6ura9] (score 1, diepte 4 OP) Thanks!!
[ipuez1x] (score 1, diepte 1 OP) Thank you!! I was worried about the formal pictures. I’ll take a look at that brand. 

I was literally on Lulu’s now was just wondering about the quality and if it’d look super cheap in photos lol I was also thinking about bridesmaids dresses! They photo well and def aren’t as heavy as a typical wedding dress. Wasn’t sure if they come in white but will look.
[iq6g8lp] (score 1, diepte 1 OP) Fun!! Do the keds have any arch support or are they flat like a converse/chucks ?  

Ooh thanks for the dress site suggestion; haven’t heard of it and the dresses look nice!
[iq6uq3o] (score 1, diepte 3 OP) Thank you!
[iq6f1br] (score 1, diepte 1 OP) Thank you! I’ll check them out
[iq6glrx] (score 1, diepte 1 OP) This makes me feel better that someone else did it in that time frame! I’m starting to panic if we have enough time for everything. We did purchase an all inclusive with help of a wedding coordinator. But there’s still so much to do on our own and decisions to make.  

Did you have to go to a boutique dress shop for that? A part of me is worried I’d get laughed at if I go and ask for a dress ready in time for Jan 2023
[iq6f03k] (score 1, diepte 1 OP) I have insoles but not custom; have been wondering if I should try to figure out how to do that. I wear Brooke’s daily!  but their cushion gave out so have the insoles in those.  

I didn’t even think of ordering those in white. I’ve read that Hoka has good Orthopaedics shoes too. As long as no one sees I’m ok with this! Thanks :)
[iq6gu26] (score 1, diepte 3 OP) Thank you! I will call!! I appreciate feedback from someone that also suffers from this stupid foot pain lol

=== THREAD 1hsy6z0 ===
SUBREDDIT: r/weddingplanning
DATUM: 2025-01-03  SCORE: 7  REACTIES: 42
TITEL: Flat bridal shoes
POST (source_id=post):
Hello everyone I’m hoping for some advice on shoes for me (the bride). 

I just can’t walk in heels, I’ve tried and I am always very wobbly and find my feet hurt too much. It’s just not something I want for my wedding day. 

I’m also wearing a floor length dress and you really can’t see the shoes anyway so whilst I’d like something nice they don’t have to be the most amazing either, but comfortable enough since I’ll be wearing them all day. 

I have been toying with the idea of white converse as my shoes, but I’m not really sold either. 

What other options are there? For any brides out there who have found some nice flat bridal shoes would you send me some photos for inspiration? Any advice of shoes to avoid?

I’m in the UK so if you’ve got some good brand suggestions that can be bought in the UK please let me know !

For a bit more context - Will be getting married in October 2025, wedding is entirely indoors except will do some photos outside on the grounds of the hotel. 

Thank you in advance !

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m59ikqx] (score 6, diepte 0) Naturalizer flats are comfortable and supportive. Also check out Kailee P and Kate Whitford.
[m595qyp] (score 3, diepte 0) Look at catwalk flats/Mary Jane flats/ballerina flats! You’ve definitely got options.
[m598f78] (score 3, diepte 0) Rothy’s!
[m59c58n] (score 3, diepte 0) There's lots of pretty flat shoes you can get. Bridal sneakers are an option too. I'm not familiar with UK shops but most anything you see on line you should be able to get shipped to you. Or maybe try shopping in store as that's  obviously better for trying before you buy.

Personally I would avoid ballerina flats unless you know you're very comfortable in that kind of shoe. They have no support and such thin soles that your feet can get sore in them after long periods. Also if you'll be outside and on hard ground or cement, they have no cushioning. 

Something else to consider is to get pretty, dressy flats for the ceremony and pictures. Then have a pair of white Converse or similar, whatever is really comfy for you, to switch to for the reception.
[m5alp4d] (score 3, diepte 1 OP) These are lovely!! I’m with you on wanting that ankle support especially during dancing. I’ll see if I can find similar but this is a great starting point and can see if they would ship to the UK.
[m598t6t] (score 2, diepte 0) I had 1” blue heels for pics and the ceremony. And then I wore my Birkenstock sandals for the rest of the day. Legit, like from 3pm-2am 😂
[m5ajxsn] (score 2, diepte 1 OP) Oh very cool I love the little gold details! Did you find they looked good with the dress then? My mum has been pressuring me that seeing the converse pole out of the dress “wont look good” but I’m thinking 1) you won’t see them often and 2) actually they would look quite cool under a dress ?
[m5akuxo] (score 2, diepte 2 OP) This is great thank you so much for finding me a uk link too that’s so thoughtful of you!! Love the example you sent too I wasn’t sure what bridal sneakers would end up looking like but these are great
[m5a1jog] (score 2, diepte 0) Had a UK winter wedding (outdoor ceremony and photos, indoor breakfast and ceilidh) also with a floor length dress. I can’t do heels either! But I hate flats so I wore Clark’s ankle boots 😂 super comfy for all components of the wedding honestly and we’re great when they peaked out in some photos
[m5aiel0] (score 2, diepte 0) I wore closed toed flat sandals for my wedding-- wanted flat shoes that weren't sneakers that also covered my heel and wrapped around my ankle so they wouldn't slip off during our first dance. The ones I wore are from Bali Elf, the Mangrove Leather Flats[Mangrove Leather Flats](https://www.balielf.com/products/mangrove-leather-flats-vintage-camel?srsltid=AfmBOoq5iy6NX3x79rspsD61xCgLVVzSb-wKlDsVErgqvCl7xrEl4mpo&variant=42605563412730) in white. They ship globally, but not sure if the UK is included. They do have an Etsy shop that should ship to the UK, but not all products and colors are on there.
[o6g6n8e] (score 1, diepte 1) I treated myself to white birkenstocks so I can do exactly this. Ill be wearing bedazzled flats for the ceremony
[o6hv1pt] (score 1, diepte 2) I didn’t even buy new ones 😂
[m5ajbd5] (score 1, diepte 1 OP) That’s a very good point about the ballerina shoes, I like the look but have often ended up with sore feet after a long day so I think I’ll have to avoid those. Or like you say, change into sneakers after the ceremony if I wore them then. I’m not super familiar with bridal sneakers I’ll have to see if I can find some !
[m5b8nlw] (score 1, diepte 2) I used ballerina flats from the brand Vivaia and they have support and are super comfy! I got gold sparkly ones.
[m59d35t] (score 1, diepte 0) Maybe comfortable sneakers.  You could probably DYI some of the ideas.

[https://www.keds.com/product/keds-champion-glitter-celebration-lace-up/8200000000567469?activeColor=100&cm_mmc=paid_OG_FY23_GOOG_SHOP_SHOP_PMAX___20652135808%7C%7C&utm_source=google&utm_medium=cpc&gad_source=1&gbraid=0AAAAAC-VkINlPGwDzmBpvDiiBli-Mns0X&gclid=EAIaIQobChMIwceE8s3aigMV1Et_AB3QYDIlEAQYBCABEgLKgPD_BwE](https://www.keds.com/product/keds-champion-glitter-celebration-lace-up/8200000000567469?activeColor=100&cm_mmc=paid_OG_FY23_GOOG_SHOP_SHOP_PMAX___20652135808%7C%7C&utm_source=google&utm_medium=cpc&gad_source=1&gbraid=0AAAAAC-VkINlPGwDzmBpvDiiBli-Mns0X&gclid=EAIaIQobChMIwceE8s3aigMV1Et_AB3QYDIlEAQYBCABEgLKgPD_BwE)

https://www.etsy.com/listing/1651027444/custom-wedding-sneakers-platform-white?external=1&ref=pla_similar_listing_top-1&pro=1&sts=1&plkey=d1c2fe9252b745034d346a167bebe4926044c0c1%3A1651027444

https://www.etsy.com/listing/1286564452/personalized-pearls-crystal-wedding?gpla=1&gao=1&&utm_source=google&utm_medium=cpc&utm_campaign=shopping_us_ps-a-weddings&utm_custom1=_k_EAIaIQobChMIwceE8s3aigMV1Et_AB3QYDIlEAQYDCABEgJTM_D_BwE_k_&utm_content=go_21791666538_169566863718_716586689175_pla-298195655715_m__1286564452_12800991&utm_custom2=21791666538&gad_source=1&gbraid=0AAAAADtcfRLfd0XYrw_qsmjV69QAvGnDJ&gclid=EAIaIQobChMIwceE8s3aigMV1Et_AB3QYDIlEAQYDCABEgJTM_D_BwE
[m5ajip0] (score 1, diepte 1 OP) Super cute thank you! I like the embroidered kind of shoes those look nice
[m59ethw] (score 1, diepte 0) i got [these converse](https://www.converse.com/shop/p/chuck-taylor-all-star-luck-charms-womens-high-top-shoe/A13408MP.html?dwvar_A13408MP_color=vintage%20white%2Fegret%2Fgold&styleNo=A13408C&cgid=) and i loved them! i also am not a heels girlie so i was looking for a flat shoe that was white so the little bit that could be seen under my dress wouldn’t stand out. and i love the design on these, i can wear them for more occasions now than just my wedding day. (:
[m5b2hoj] (score 1, diepte 2) you could barely see them unless i lifted my dress (like to cross a puddle when we were walking outside) because the end of my dress stopped just barely above the floor! i definitely recommend it and i don’t think it will impact photos at all. and even if you can see them in some photos, who cares? it’s your wedding day and you should be able to wear anything you want on it! (:
[m59r9ne] (score 1, diepte 0) Have a look at some of these:
https://www.hitched.co.uk/wedding-planning/bridalwear-articles/comfortable-wedding-shoes/
[m59rjt5] (score 1, diepte 0) Idk about brand availability but I got a pair of slingbacks from the brand Naturalizer. They're flat but still look fancy and they're incredibly comfortable.
[m5ak7mh] (score 1, diepte 1 OP) They have a uk website ! Going to check them out now thank you
[m59tk7i] (score 1, diepte 0) Hi! I am wearing heels however I did order custom converse for afterwards and they’re really fun! They have bridal options that spruce them up a bit. I had a good time designing them and they got to me quick! I only spent $90 because I ordered them during a Black Friday sale but they might do a sale for MLK day if you wanna try and get them for a sale! Otherwise I’d look for flats I’m personally a fan of the Nordstrom shoe department they have a great selection!
[m59vk2a] (score 1, diepte 0) I just bought Betsy Johnson sneakers from DSW ([sneakers](https://www.dsw.com/product/betsey-johnson-lenon-platform-sneaker---womens/562742?activeColor=goldmetallic). Shinier than they look in photos but super cute.
[m59wonz] (score 1, diepte 1) [wedding sneakers/trainers](https://www.laceandfavour.com/wedding-trainers/)
[m5b3esb] (score 1, diepte 3) Cheers! 
You are very welcome! Good Luck in your search. There is a lot out there.
[m59yx98] (score 1, diepte 0) Try Bella Belle. The brand is expensive but they’re great bridal shoes and so pretty
[m5al2ea] (score 1, diepte 1 OP) Ohhh so cool, I do love a boot to be fair haha. Did you get them in white or a classic black ?
[m5c0ug2] (score 1, diepte 2) They’re brown actually (I had them for years before the wedding) 🤣
[m5a6ua6] (score 1, diepte 0) I wore Rothy’s! They were pretty comfortable, had a sort of ballet feel without the normal ballet flat look and the pale pink went really well with my vibe. Definitely try on in store though, they run small.
[m5a7umz] (score 1, diepte 0) Betsey Johnson - online store! Her designs are unique and fun and beautiful :) and if you’re looking for a little pop of color then she’s the girl for you. There are heels, flats, and also low heels (1-2 inches) 

https://betseyjohnson.com/collections/wedding-shoes
[m5adayu] (score 1, diepte 0) I did custom Converse for my first wedding and I'm probably going to grab a pair of Vans in my wedding color for my second. I can't do heels either, I look like a drink linebacker walking in them, lol.
[m5ald7c] (score 1, diepte 1 OP) Oh interesting what’s making you lean towards vans this time instead? And just like a plain vans in one block colour? Haha I feel you on the drunk linebacker I literally just fall over in heels all the time.
[m5ao9t6] (score 1, diepte 2) On the change in shoes, partly because I don't want to do things the same as the last time and mostly because Vans are primarily what I wear these days. We're getting married in December so I'm doing Christmas red as my main color. My initial thoughts were a standard pair of Old Skools in red with their signature white stripe and soles. Or I might custom color a pair. Orrrr a pair of the slip ons might be fun, too, lol. Thank goodness I've got time to decide!
[m5adxxq] (score 1, diepte 0) We’re getting married on the beach and I have some platform flat sandals that are super comfy!
[m5algfn] (score 1, diepte 1 OP) I’ve been considering platforms! I’m short ish but I’ve never tried platforms before so don’t know if they’re hard to walk in?
[m5arrdf] (score 1, diepte 2) Mine are maybe like an inch, slightly higher? I don’t think they’re hard to walk in at all! Feels pretty much like a normal flat to me. The base of mine are really light which helps, I’m sure some are clunky and weird to walk in. But it made me feel better that it gave a little height without being worried I’ll fall lol. I also saw a lot of people doing like wedge flip flops. I considered it but since I’ll be in the sand I don’t want the flip flops kicking up too much sand.
[m5aliat] (score 1, diepte 0) I’ve seen some really cute bridal keds! Also Jack Rogers has some cute bridal sandals too in my opinion. I’m wearing like a one or two inch block heeled sandal!
[m5alvgi] (score 1, diepte 0) I sprung for a pair of Stuart weitzman 25mm sandals and they were great! Comfortable and super cute, but I still felt "bridal".
[m5anuhu] (score 1, diepte 0) Are you an avid flats wearer?

I ask because I'm the opposite and an avid heel wearer, and **no flats on this planet so far** are easy on my ankles. I've sized up, I've tried supposed comfy brands like Rothys, I've done it all. Blistered ankles every single time.

So just wanted to throw that out there in case you aren't a flats wearer either. If not and you think the back of your ankle might be at risk, consider other options like sandals, very low block heels that don't rub the ankles, something that contorts to your natural foot shape, etc.
[m5bab5m] (score 1, diepte 1 OP) I used to wear ballerina flats when I was a teen/early 20s but honestly haven’t worn them much in the last decade. I wear sandals more than anything, or some more structured “work” shoes if I’m wearing dresses for example. I’m a big fan of boots and trainers (sneakers for my American friends). Your theory about foot type rings true to me to be fair I’ve often thought there must be some people who just have feet that can handle heels better than others.
[m5av8ui] (score 1, diepte 0) My daughter chose converse for her and her bridal party. Everyone loved them.  She had hers blinged out and even told the bridesmaids they could do the same if they wanted.  They got light peach color to go with their short dresses. Hers were white with the peach bling.
They looked cute in the pictures and everyone was comfortable.  
Find something you feel good in. You can dress up the shoes if you like or find someone who will.   People make too much of the shoes and most times, they end up taking them off right after the ceremony.
[m5bfik2] (score 1, diepte 0) There are a ton of flats (especially right now with ballerina and Mary Jane flats having such a big comeback). I wore a pair of Mischka badgley flats for the ceremony and eventually switched to embroidered converse later in the reception and for the afterparty.
[m5bnleo] (score 1, diepte 0) I’ve had some converses customised for mine!
[m5db02s] (score 1, diepte 0) I wore cowboy boots. Slight heel but stability through the ankle which I needed. 
Dress was floor length anyway so no one could tell

