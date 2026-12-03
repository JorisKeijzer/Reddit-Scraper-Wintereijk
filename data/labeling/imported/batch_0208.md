# Label-batch batch_0208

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
Schrijf het resultaat naar `batch_0208.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 6x06pt, 2rihw0, 1d8y9la, sg9f5o).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 6x06pt ===
SUBREDDIT: r/xxfitness
DATUM: 2017-08-30  SCORE: 55  REACTIES: 51
TITEL: Lifting heavy with collapsed arches aka flat feet?
POST (source_id=post):
I was just wondering if any of you ladies has dealt with collapsed arched or flat feet. I am pretty new to lifting and I was making great gains until I reached body weight squat and had problems increasing because my knee was starting to feel odd. I was able to see a physical therapist and she told me I have collapsed arches (flat feet) and so when I squat I carry all the weight on my quads only instead of also using hamstrings and glutes. This puts a lot of pressure on the knee cap and that is why it feels "odd". I am working on isolated exercises for both hamstrings and glutes and I am paying attention to my feet more. However, I haven't been able to go back to squatting and I am worried my gains will be limited going forward.  
Anyone experienced something similar? Recommendations for shoes or inserts?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dmc4wqi] (score 36, diepte 0) Flat feet and quad-dominance was a problem in my past...

I think I fixed it by switching my focus to posterior chain exercises.

Deadlifts

Front squats

Hip thrusters

Glute-Hamstring Developer (GHD machine)


Also take the weight wayyyy down on your lifts until you feel your hamstrings doing most of the work.

My SO and I are both flat footed and we haven't had any knee problems related to squatting.
[dmc8a84] (score 10, diepte 0) Get custom orthodontics. They helped me tremendous.
[dmca67r] (score 10, diepte 0) I have verrrry flat feet and I'm also a quad-dominant squatter. I've been working steadily to correct form to activate my hamstrings/glutes more significantly by widening my stance, shoring up my depth (going from ATG to just breaking parallel), and really focusing on forcing my knees out throughout the whole movement (in such a way that they still track over my toes). None of these adjustments have been inhibited by my flat feet, though I do squat almost primarily in lifters.

My quad-dominance also lead to a lot of knee pain when I first started lifting (from my quads putting pressure on my kneecaps). Religiously foam rolling my quads and wearing some light knee sleeves helped immensely.
[dmcyixv] (score 7, diepte 1) Orthotics?
[dmc2xpo] (score 6, diepte 0) So I'm not a doctor but what you're saying she told you doesn't make a lot of sense to me. You can't squat with just your quads. Even if you didn't even have feet, that just isn't physically possible.

I have flat feet and shit knees, I assume they are related but maybe not. When I squat I do have to pay attention to keeping weight on the outside of my feet to keep my ankles/knees from collapsing inward, but it's not a big deal.

If you post your bodyweight squats here in r/xxfitness, maybe people can analyze whether you have a form issue going on? Which may or may not be related to your flat feet.
[dmcbhbr] (score 6, diepte 1) Seconding this! I have super flat feet and I really focus on posterior chain to help with quad dominance (and for aesthetics!)
[dmc34wm] (score 5, diepte 1 OP) My wording might have been confusing, I didn't mean I don't use any other muscles at all, obviously the movement requires that all muscles are involved. What I meant is that the quads take over and dona disproportionate amount of the work, while all other muscles fall behind. It can be seen in my legs as well, my quads look great while the rest of my legs looks okay.
[dmcdtwk] (score 5, diepte 0) omg thank you!! I had no idea this was even a thing for flat feets and I've had knee pains from squatting (particularly when I first started) and always felt it was very heavy on my quads.

I started SC recently and I suppose all the glute and hamstring exercises must be strengthening those muscles so it would make sense that I feel more glute activations in my squats now!
[dmcg9gl] (score 5, diepte 0) I have one flat foot, and see several physiotherapists for my training. None of them have ever said anything to me about it. I just wear converse when I lift, and I don't think I've ever even thought about it affecting my squat. If it is, it's news to me.
[dmc51hz] (score 4, diepte 4) Have you considered trying Olympic lifting shoes, the heel might assist you in getting better depth and better utilizing your hamstrings and glutes.
[dmcyy5s] (score 4, diepte 3) Haha, I figured. It would be cool if my retainers helped my lifts though!
[dmcbmn5] (score 4, diepte 0) I have the same issue. This is what I use to help mitigate the problems of my flat arches: https://www.amazon.com/Elgin-Archxerciser-Foot-Exerciser-Original/dp/B000FOPCWM
[dmcpy31] (score 4, diepte 0) I have this problem as well. When I set up, I pay particular attention to making an arch in my foot. Believe it or not this is a muscle you can cultivate, and you can google exercises for that. Definitely recommend seeing a trainer to help you with this, misalignment in the ankle, knee, hip chain while working out or running can lead to a lot of issues later on. Good luck!
[dmc3w92] (score 3, diepte 2) Well, this could be a squat form issue but it would be hard to say if it's related to your flat feet without seeing it. Flat feet can cause your knees to track further inward than they should be, but I don't see how anything about that can inherently make a squat quad-dominant. That's more of adductor/abductor/glute medius thing if I understand it all correctly.

Are you doing bodyweight squats or barbell squats where the weight is your bodyweight? If barbell, are you doing high bar, low bar, or something else?
[dmc4i9z] (score 3, diepte 3 OP) I think it's probably two separate problems that make each other worse? I squat with the barbell with my body weight, I do back squat with high bar. I think I can work on strengthening my other muscles no problem, but I'm worried about my feet and form going forward. Is this something I will always struggle with? Any inserts that can particularly help the problem? I also think a form check would help, however at this point I'm staying away from squatting until my knee feels better. I will post a video when I can get back to squatting again
[dmcew14] (score 3, diepte 0) Congenitally flat feet here, and, as others are saying, I was using more of the front muscles than rear. When I pay attention and use my glutes, I don't get the knee pain.
[dmd1yjv] (score 3, diepte 1 OP) Yes, I guess I just need to be more focused on all my muscles. I really thought I was paying close attention to my form, but it is hard to get that glute activation sometimes, gotta work harder on them!
[dmdh7s8] (score 3, diepte 2) Maybe your physical therapist can give you some exercises? If not, this is one that looks easier than it is, and is actually part of my warmup. https://www.youtube.com/watch?v=-GAAq7R0tnk

I'm having trouble finding a video that is similar to my setup for squat and deadlift. I plant the ball of my foot on the ground and twist it back and forth a few time almost like I am killing a bug, this helps me activate my arch muscle. Then I put my heel down on the ground and further try to activate my arch by rotating my foot externally while it is on the ground and while I am really pushing into the ground. I have seen other lifters do this as well. 
Remember that when you squat or deadlift, you want your ankle and knee both pointing in the same outward direction for strength, stability and to keep you safe. I hope this makes sense and maybe your physical therapist can help?
[dmc28iq] (score 2, diepte 0) I have the same issue but no suggestions currently. Interested to see what others say.
[dmcf8me] (score 2, diepte 4) Ah ok, they bother my knees a bit too, but my knees were worn out a long time before I started squatting.

High bar is more quad-dominant than low bar, which is why I asked about that...
[dmcsehs] (score 2, diepte 1) I'll third this. 

I'm a physical therapist and also a recovering quad dominant squatter.
[dmd47ue] (score 2, diepte 2) I'm sure you will!
[dmcyk7c] (score 2, diepte 2) Yes sorry, autocorrect sucks on my phone.
[dmd88rk] (score 2, diepte 2) There is no question that performing foot exercises has helped me tremendously. Before this tool, I used to do the same motion/exercise sans resistance by using a towel and scrunching it up with my toes. I have better posture, balance, control over my squats, and more even muscle development. I cannot contribute all those benefits to working my arches alone (awareness of form is a factor too) but it does help for sure. I also wear brooks pure connect sneakers (recently discontinued) as I've found them to have great support for my arches and be incredibly comfy for most exercises too.
[dmd24ae] (score 2, diepte 2) You're right, it's hard.

I think that was my problem when I was training 20 years ago and I hit a wall that I never got through. I just wasn't using enough of my glutes.
[dmd2go5] (score 2, diepte 3 OP) I never realized how much mental work goes into this type of workout, not just motivation but truly connecting and feeling the muscles at work. I feel like with cardio you can zoom out and just keep going, but this requires more focus. Im really liking it, even with the small problems I have encountered
[dmd34y4] (score 2, diepte 4) Yes, and I'm frustrated because I've had knee pain for years and docs would just look at my x-rays and mumble about knee replacements, but there *was* something that could have been done. I actually had to ask for prehab for knee replacement surgery, and now I'm not convinced I need the knee replacement (yet, at least).
[dmcjeuu] (score 2, diepte 0) I was able to lift my arches using Five Fingers (correctly) and that ended up eliminating a lot of my trouble. Word of caution though, if you don't use those shoes correctly, you CAN fracture your feet (speaking from experience...woops!)
[dmd2gx2] (score 2, diepte 2) If you use them correctly, I personally can't find a negative to them. 
Minimalist shoes aren't meant to be used in a heel-toe sort of gait. Minimalist shoes are meant to be used in a midfoot strike and not a heel strike. Some people have a natural midfoot strike gait, but I'd say most slam into the ground with their heels. Personally, I have cerebral palsy and midfoot strike on one side due to heel cord tightness so for me it allows me to use the muscles in my affected leg/foot while traditional shoes are too stiff and the muscles end up atrophying. 
I think when I started getting interested in minimalist shoes, I spent lots of time reading on BirthdayShoes.com 
I spread out a roll of wrapping paper and walked with inked feet in kind of a before, after 6 weeks, 6 months, 1 year and could see a clear difference in my arch. I typically have one fallen arch and one super high arch thanks to my CP. They're more equal when I wear them regularly. I like being able to stretch my feet a lot. 
If you don't like the five fingers look, there are other shoe options like New Balance minimus and merrell pace glove (I started with the pace glove original but I don't love the newer options).
[dmd23za] (score 2, diepte 1 OP) Thank you! So I think a physical therapist is probably better, I actually did have a trainer helping me with the squats, he watched my form multiple times and said it looked good. He never noticed anything. The therapist saw me start to squat and she pointed to my feet immediately. She hasn't given me tons of foot work as of right now, most of it has been focused on my glutes and hamstrings. For googling exercises, it would just be for improving the arches correct?
[dmdz65m] (score 2, diepte 4) I also have flat feet (and tight hamstrings and calves). I saw a physical therapist and he gave me some exercises to do every day. Obviously, they're personalised for me, but you can try them out and see if any work for you: http://imgur.com/iRFqQqY
[dmcqjef] (score 2, diepte 0) this is literally MY LIFE!
I have always had shin/ankle problems bc of flat feet and when I started squatting my knee started to feel bad as well - PT took x-rays and my knee caps are tilted now...whoops!
anyways, after going to physical therapy and taking time off and trying everything, the only help was wearing flat shoes.  I wear high top converse because I like the taller ankles for extra support.  I also do not do any exercise that puts too much strain on the knee (quad extensions and hamstring curl machines) and make sure to warm up heavily with squats!
[dmcymji] (score 2, diepte 0) I have flat, wide feet. I've seen other folks recommend squatting in Converse or even barefoot, but I know if I were to do that my feet would pronate (fall in toward the midline) pretty badly because my arches would have no support. I have orthotics/arch support doodads in my gym shoes because I need arch support pretty much everywhere.
[dmdagi9] (score 2, diepte 0) Oh man i relate to this. Soccer completely fucked up my feet and ankle flexibility so squats are a real challenge for me and i wad only two days ago finally able to almost squat my body weight for 5 reps and its been like...a year! I never considered doing other exercises but i knew improving hamstring strength and engagement was necessary anyways since i need to have it balanced for soccer so like...me knees dont explode or something haaha but yeah jokes aside i agree with what others have said and just wanted so say i can relate and feel your "knee oddness"
[dmdfvs3] (score 2, diepte 0) I got some shoe inserts from an actual foot doctor, those are the best. Expensive, but my feet feel a million times better. 
My feet are so flat that walking without inserts causes my tendons to feel like they are being ripped apart. 

In the meantime, these from amazon work for when I don't have my orthotics. 
https://www.amazon.com/gp/product/B0040KOTFI/ref=oh_aui_detailpage_o01_s00?ie=UTF8&th=1
[dmd2c26] (score 1, diepte 1 OP) I could try switching to front squats. I have added a ton of glute and hamstring work to my routing so hopefully I can start seeing some results :)
[dmdxyhj] (score 1, diepte 1) I can't do front squats. I've tried, it just doesn't work for me. Can I get away with just doing goblet squats as a substitute?
[dme86fw] (score 1, diepte 2) Goblets and overheads if you don't have enough shoulder mobility to do front squats. You can also try crossed-arms to hold the bar.
[dmd1tbq] (score 1, diepte 1 OP) Thanks for the help! yes the foam roll is my best friend these days. :)
[dmd1wx0] (score 1, diepte 1 OP) Interesting! Have you found that this helped you recover your arches? as in you are able to hold them up without support again?
[dmd1vd9] (score 1, diepte 1 OP) Yes! I started SL and didn't add any other exercises right away. I am now doing tons of glute and hamstring work to balance my legs. I need to try squatting again and see if I feel more glute activation!
[dmd20ir] (score 1, diepte 1 OP) Someone did mention those, however I remember a while back people talking about how they are actually bad for you? I don't remember the details, just that there was controversy around them, do you mind elaborating a little on what is the correct use for them?
[dmdpm9y] (score 1, diepte 3 OP) Thank you!! I will try these!
[dmd254j] (score 1, diepte 1 OP) are you knee caps tilted for good? is this something you are working on fixing? how does that work? just curious!
[dmd287w] (score 1, diepte 1 OP) This is exactly what happens to me. It just collapses all the way down. I have tried barefoot, but holding my arch is a real struggle!!! I am doing a combination, during the day when I can't always be focused on me feet I have decided to use inserts, but at the gym I am trying barefoot to see if I can train my feet better... hoping this works!
[dmd1rac] (score 1, diepte 0) I too have flat feet and wonky knees. Before I got my custom orthotics I used Superfeet, they're fairly cheap and they helped a ton.

https://www.amazon.com/gp/aw/s/ref=is_s_ss_i_1_5?k=superfeet&sprefix=super
[dmd29il] (score 1, diepte 1 OP) Cool! I might give these a try as well!
[dmd2om7] (score 1, diepte 0) Yeah I have flat feet and have had knee issues, had weak glute med... also weak ankles etc etc

+1 doing posterior chain stuff (quads will get worked anyway). Also doing single legged bodyweight squats, focusing a *lot* on form (are your hips balanced as you go down, weight going more through the heel, toes strong, knee aligned, etc). And bodyweight calf raises, focusing on balance. And foot exercises that your physio probably showed you. (Like lifting just your big toe without engaging other toes, or creating a tripod shape with your foot etc)

For my knees  to be aligned during a squat, I *have* to flare my feet, but that is just down to my particular biomechanics.
[dmd2yhe] (score 1, diepte 1 OP) Thanks for the help! I will definitely try to add some of the exercises you mentioned!
[dmd364t] (score 1, diepte 2) No problem :) 

For shoes, I do have to wear something supportive. But I've been wearing orthotics for a long time and am probably a lot older than you are... You might still be able to recuperate your arch (if your physio thinks so). Good luck!
[dmdynur] (score 1, diepte 0) If you have bad shoulder mobility then do overhead squats or goblet squats as a substitute.

Overhead barbell squats need to be ligghhhttt though start with just a stick and work up to a real bar.

=== THREAD 2rihw0 ===
SUBREDDIT: r/Fitness
DATUM: 2015-01-06  SCORE: 65  REACTIES: 51
TITEL: Squat - screw your feet to the floor?
POST (source_id=post):
This is a commonly used cue for squatting, can anyone explain it a bit better? My feet bear no resemblance to screws, they don't screw or even rotate at all so how can I screw them?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cng7hwc] (score 99, diepte 0) IRC, Jesus Christ used to "Nail his feet to the floor" which helped him develop those killer abs. So I think this cue is good advices for your squat problem. Also don't forget to turn your water into whey for extra gainz.
[cng8lei] (score 42, diepte 1) Reps for Jesus
[cng55w9] (score 36, diepte 0) It means to force your knees outward while keeping your legs tight.

When you squat, the impulse is going to be to let your knees come together. When you keep the base platform of your legs wider, you will have more strength.

So, imagine that your feet are the tips of screwdrivers, and you're standing on pair of giant screws. You want to have torque in your legs as though you are trying to turn those screws.
[cng7e8h] (score 23, diepte 2) Righty-tighty, lefty-tighty...?
[cngcqi8] (score 22, diepte 2) I don't believe there's anything wrong with your knees going out in a V, as long as they are tracking over your feet and you are getting low enough.

If anything it's more dangerous to try and make things exactly parallel from what I've read.
[cng76ts] (score 14, diepte 1) So the left side screw should have left-handed threads? :)
[cngdiuq] (score 13, diepte 2) Couple weeks ago, I saw a mildly buff guy wearing a reps for jesus tank at the grocery store.
[cng97uw] (score 12, diepte 3) Explosive gas fitting for your left foot, all other fittings for your right foot.
[cng5bhi] (score 8, diepte 0) The cue is there to help people keep the weight on the outside of the foot instead of the instep.  If the weight is on the instep, it will encourage valgus collapse (knees coming in as you drive the weight up).  Weight on the outside and knees out also mean more glute and hamstring involvement, which is good.

This cue doesn't work for me, but the underlying "cue" of feeling the weight on the outside of my foot does.  Do what works for you.
[cngj59l] (score 6, diepte 3) The V actually helps me get depth. I'm pretty sure they aren't supposed to be parallel.
[cngkvog] (score 4, diepte 1) I picture my legs as if I'm a frog when I'm squatting down. Also I gotta suck in my belly when I go down below my knees and blow air out when I stand up and ribbit lol.
[cngf5qt] (score 4, diepte 3) http://shop.mikeandgian.com/reps-for-jesus.html
[cnggkyw] (score 4, diepte 1) "God damn that's a muscular Jesus! Come on Jesus, pump the god damn weight!"
[cng7pu7] (score 4, diepte 0) It means try to rotate your feet outward, though friction will stop you. Rotating them outward will also cause the hips to rotate correctly so you get the knees pushed outward.
[cnggo6f] (score 4, diepte 0) Covered in full at:

http://www.mobilitywod.com/2013/11/community-mwod-video-the-knees-in-squat/

For me, knees out kind of works but I think "feet on dinner plates" works better because you should be externally rotating your hips to create torque and keeping a proper arch in your foot, but not JUST forcing your knees out.
[cng53v5] (score 3, diepte 0) It's good practice to activate your glutes, I'm on my phone right now so can't find the link (im probably just a dumbass) but kelly Starrett has a good YouTube of this.

Edit* also very commonly done when deadlifting 
Edit edit* you could practice this by standing in your socks or on pieces of paper in a normal stance and externally rotating your feet.
[cng8m38] (score 3, diepte 1) I find the cue "push the floor away" to be more effective for my lifters during the deadlift than screwing their feet into the floor. It does work, just not for everyone
[cngaotf] (score 3, diepte 2) I don't know what any of those words mean, or what you're trying to say. Abduct your leg? What is that?
[cngpcxr] (score 3, diepte 4) Gods Gym in Oakland
http://s3-media3.fl.yelpcdn.com/bphoto/RSuV7HmS6HaPSyxoYW2LFA/l.jpg
[cngpcem] (score 3, diepte 3) check out Gods Gym in Oakland
http://s3-media2.fl.yelpcdn.com/bphoto/VbtPqFwIy1nkeavWT16Wcg/l.jpg
[cng569f] (score 2, diepte 0) It's about creating torque through your heels in order to more effectively recruit the posterior chain and drive your knees out.

Drive your heels towards the ground, then think about screwing your feet outwards to create tension.
[cng8oke] (score 2, diepte 1) Strengthen your glute medius. Do lateral tube walking, standing hip abduction (squeeze your cheek of the balance leg as hard as you can and abduct your other leg without hiking your hips or shifting your shoulders) and stuff of that ilk. The glute medius' primary job is leg stabilization. My hips were weak as shit and I had a valgus collapse often until I got them stronger 

EDIT: I am also 6'3
[cngsffe] (score 2, diepte 3) I work with a lot of physical therapists and that's been a recurring theme from all of them. Knees cave in? Need stronger hips
[cng6q5a] (score 2, diepte 0) I personally don't like this cue and found it unnecessary. I certainly am managing to activate my glutes without it. Cues in general seem to be highly subjective.
[cngf6hr] (score 2, diepte 2) You want the feet flat and knees aligned with your feet the whole time. I only ever struggled with that coming back up, specifically right at the initial push, so for me personally that's the only time I think about the cue.
[cngnhy5] (score 2, diepte 1) Wheymen
[cng8ivl] (score 2, diepte 0) To be clear, the point is to keep your knees from pointing inward. Your knees should always point in the same direction as your toes. DO NOT rotate your knees or anything while you squat. That is a fast track ticket to snap city.
[cng7lon] (score 1, diepte 3) Funny enough, I was taking a bot cutter apart Andean into this exact issue...
[cngek7d] (score 1, diepte 2) Yes :)
[cngbh0g] (score 1, diepte 1) Its also a bit more complicated at first because you won't really get the strength your talking about by separating your knees because your form will still be off a bit and it also feels uncomfortable and incorrect.  It just takes a week or two to get over it, then its clearly the superior way.
[cnglwl9] (score 1, diepte 1) Super important to keep your big toe and heel fully on the ground, as you "screw" your feet in. I used to push my knees out but raise my big toe off the ground, which it turns out is a great way to disengage your quad during and do a crappy job of squatting. Overtime, that little movement created a big imbalance in my VMO quad which I'm still doing physical therapy to fix.

This article talks a lot about screwing your feet in and has some videos:
http://bretcontreras.com/creating-torque-by-screwing-the-feet-into-the-ground/
[cnh3dzr] (score 1, diepte 2) Thanks for the link. Literally *none* of the other explanations make sense to be, so I'll check this article. I also have huge vmo/outer quad imbalances right now.  :(
[cngmfgs] (score 1, diepte 1) I've always just been told to "force down through your feet and imagine you're splitting the world in half with your legs".
Works for me, and it's a fun motivator.
[cngw7rf] (score 1, diepte 1) This is probably a good reason to, but I think what OP is asking is about the feet specifically. As it so happens, and the doctor or whatever you want to call him told me to start screwing (basically twisting feet outwards and locking) my feet into the ground as a way to activate glutes and gain more power. It has been a very good pointer for me
[cnh60yf] (score 1, diepte 2) I think it's different ways of thinking about the same thing. The whole chain needs to work together.

You have to screw with your knees all the way through your feet.
[cngxx7v] (score 1, diepte 1) So like a catcher in baseball going into their crouch? Huh. Wish someone had explained it like that before. 10 years of catching turned that motion into muscle memory for me.
[cng9six] (score 1, diepte 1) My feet naturally point outwards (I 'duck walk'). Should I still do this?
[cngrkk1] (score 1, diepte 2) If you need to. My feet barely point outward when walking, but I squat with them angled outwards, and I use the crew cue to keep my knees tracking over my feet.
[cng5q7l] (score 1, diepte 0) I've heard about this for deadlifts but never thought of using it for my high-bar.

Defo gonna give this a go tonight.
[cng6ls7] (score 1, diepte 0) Ive been trying to use this cue but Im not sure if its failing on me.  Im 6'3 and have been trying to work on preventing the valgus collapse for a few weeks now as I noticed some pain starting to develop in my left hip abductor and realized I was letting my knees collapse.  I dropped working sets weight down 30 lbs to try and get a handle on it.  Im at the point where on my max 5RM I collapse about a half inch on either side.  Is some collapse acceptable or should I keep working on it?
[cngeein] (score 1, diepte 3) lateral tube walking: wrap a small band around your knees, and push them apart 10x each side.

valgus collapse: knees falling inwards

abduct your leg: move your leg away from your body
[cngrpu4] (score 1, diepte 2) Thanks! I'll add these to my routine.
[cng78tm] (score 1, diepte 0) Another cue I've heard meant to address the same "issue" is split the floor open with your feet.
[cng7akd] (score 1, diepte 0) The cue that worked for me better than the twisting/screwing visualization was imagining you have a newspaper laying on the ground and you are trying to rip it apart by pushing your feet out. The goal is to keep your feet flat on the ground and your knees from collapsing.

Foam rolling my IT band also went a long ways towards helping with this.
[cngearc] (score 1, diepte 1) Is that when you're going down or coming back up?
[cngns5s] (score 1, diepte 3) I just know some soft asshole will get offended by my shirt if I got one.. but boy do I want one.
[cng8co5] (score 1, diepte 0) The way it was explained to me is to imagine all four corners of each foot attached to the floor.   It helps you push through your heels instead of coming up on your toes.
[cng8ywk] (score 1, diepte 1 OP) I think I may been doing this, trying to externally rotate my leg in an effort to "screw into the ground" - this is what you mean yeah? You couldn't really rotate the knee on it's own, the whole leg would have to be rotated with it.
[cngbbav] (score 1, diepte 2) Your feet should stay planted in the same position throughout the lift. That will keep you from actually rotating anything. But you can still point your knee inward and outward with you foot planted on the ground. While squating, your knees and toes should face the same direction and you should stabilize your knees throughout the lift so they stay that way.
[cngg1h5] (score 1, diepte 0) It means feet flat to the floor, especially your heels. Hamstring and lower back flexibility will greatly help you achieve this.
[cng9i48] (score -14, diepte 1) It also helps keep feet parallel instead of bending out to a V like mine do. I have to remember this cue every time I squat.

=== THREAD 1d8y9la ===
SUBREDDIT: r/rheumatoid
DATUM: 2024-06-05  SCORE: 34  REACTIES: 51
TITEL: Stunned by rheumatologist suggesting... Insoles?
POST (source_id=post):
I made a post the other day about being nervous for my first rheumatology appointment after months of pain and ruling out some other stuff with my gp.

Well, after a brief exam, he decided that my "moderate, not severe, flat feet" are causing my knee pain. He told me to buy insoles from the pharmacy. And then said he expected the rest of my major joint pain and stiffness would go away once my knees felt better. 
He said I could try physio if the insoles don't help.

Then he handed me a packet about fibromyalgia and told me I need to relax and not stress so much (I had not mentioned any stress at all) and try to work on my sleep (which I told him is disturbed regularly by the amount of pain im in).

Then I asked when I should follow up and he said I wouldn't need to. He said I could try physio if the insoles don't help.

I was so stunned by the insoles thing, and him telling me the rest of my pain was from being grumpy from not sleeping, I didn't know what to say. I obviously failed to advocate for myself and I'm just unsure what to do now.

This can't be real.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l79ilfm] (score 50, diepte 0) Find a new rheumatologist. That sounds horrible. Don't let them gaslight you. Keep pushing to get the answers you need. Was it a male doctor? Male doctors tend to be less compassionate and more dismissive. If I can help it I only go with female doctors.
[l79vfqv] (score 22, diepte 0) I am going to say this, i am not excusing the behavior of your Dr, but it is well known that supports in places can resolve some issues.

I have supports, insoles, cheap from Amazon and now my knees / hips don’t ache.  I also have toe spacers, these keep my big toe pointing forward rather than twisting in and causing bunions.

Both of these mean I can run again.

I would rather these physical solutions than taking drugs, but alas I have both.

Whilst you might not have got the care you need, you can try these (for a month or so) and see if they have an impact and follow up with another doctor.
[l79laug] (score 18, diepte 0) My idiot GP sent me to get custom orthotic insoles because of foot pain.  It was the elderly orthotic fitter guy who spent time watching me walk around, who poked and prodded at my feet, and told me he'd do it for $300 but in his opinion it wouldn't help much because there was something else going on,  and I should just try drugstore insoles first in case they don't help at all.   Fuck your doctor for making fun of you being in pain!  I really hope you can find another doctor because the treatment can slow down long-term damage.
[l79j4s6] (score 13, diepte 1 OP) Thank you for the support. I had fears that it wouldn't go well, they wouldn't be able to help, but I had no clue that he would be so dismissive and literally not even want me to come back to reassess.
[l79jodc] (score 11, diepte 2) This is unfortunately very common. I see soooo many people complaining of dismissive rheumatologists. Mine has been amazing -- so there are good ones out there. She never gaslit me even though there wasn't a lot of evidence to support the diagnosis. We're now pretty sure it's AS and Spondyloarthritis, but my official diagnosis is still just inflammatory arthritis to make insurance approval easier.
[l79k8ru] (score 11, diepte 3 OP) I think I'll need to take my spouse next time, to advocate for me. I completely failed to do that for myself today. I even had notes!

And I don't even know if he diagnosed me with fibromyalgia today, he just gave me the packet. Idk.
[l79oazb] (score 7, diepte 0) You are going to need a new referral to a different    rheumatologist. Unfortunately at least in my area rheumatologists are hard to come by. Your primary care provider may need to draw new labs to send along with the referral. You are correct that you should probably bring someone with you to your next appointment and bring a list of questions you want answered. Good Luck.
[l79m64v] (score 6, diepte 1 OP) Hey thanks for the validation. 

He was like "just go to the pharmacy and pick out some insoles that day "arch support"... Like, that really really doesn't seem like it's going to help. I'll try it in the meantime because it can't hurt, but I'll be seeking a second opinion. Hopefully the wait isn't as long for that.
[l79w53t] (score 6, diepte 0) Did your blood work show markers of RA?
[l7ad75x] (score 5, diepte 1 OP) I appreciate that supports can help, for sure. I've tried knee braces already, from my gp. I'm definitely going to upgrade my insoles in the meantime. I'm willing to try whatever! It was just wild to me that he thought my aching hands and elbows would just not hurt anymore, if my knee pain resolved.
[l7a0kyj] (score 5, diepte 0) What happened during the brief exam?  how is your blood work? have you had any imaging? 

As others have said, some mechanical issues can cause all over pain so it won't hurt to see if that helps while you are waiting to get a new referral.  Diagnosing any auto-immune things can take time (and in some cases years) and once you have a diagnosis, finding the right treatment plan typically takes a while too, so they are long haul diseases to diagnosis and treat, which is its own unique frustration. I checked your other post and you mentioned a physio suggested that maybe that is what is going on, but they are not the right person to diagnose an AI condition. It might be worth checking in with your GP too to see if you can get any imaging studies done, especially on your back if that hadn't happened prior to getting to physio.

  
Good luck and hang in there.
[l7ahcdj] (score 5, diepte 1) I also lost it when the first rheumatologist dismissed me this way and went to a dark place. Just remember there are answers—it’s not normal to hurt that much—and you will get the help you need, even if it’s not this day. Fibromyalgia is a real condition too, but also very typically presents with other auto-immune disorders. Also think about seeing an endocrinologist too, they can rule out other auto-immunes like hashimotos, addisons, cushings etc.
[l7b7esv] (score 5, diepte 0) I think it’s valid of him to suggest insoles to see if they help you but to not follow up after? wtf?
[l7bkm7q] (score 4, diepte 2) Echoing the comment above. I have super flat feet and have worn custom or regular insoles almost all my life. They have, in some situations, reduced pain from mechanical issues resulting from that. That being said, I still have RA, EDS and possibly a spondyloarthritis type deal, so insoles can only do so much. I can't tell you the number of rude, dismissive doctors who've told me to get therapy, take ibuprofen, get lost until I finally found someone who would actually order imaging or comprehensive bloodwork. It's exhausting and crazy-making to get hit with that kind of lazy gaslighting over and over. So yep, try whatever you can to get whatever relief you can, but definitely keep at it until you're heard and seen.
[l7a6acv] (score 4, diepte 0) My ra started in my knees and moved to my feet not long after, even just a little extra cushioning in my walk made a world of difference... at the start
[l7dhuv3] (score 4, diepte 0) Don't knock PT or orthotics!      
I was skeptical about the utility of physical therapy for my osteoarthritis knee pain. I left my first PT appointment dazzled by the flat out wizardry of the physical therapist. She identified the source of my knee pain (tight quads and hip flexors pulling my kneecaps to the side when I went up steps) and used kinesio tape to illustrate how stretching would eliminate the knee pain. She was 100% right.         
Similarly, seeing a podiatrist and getting custom insoles for my running shoes eliminated my foot pain.       

I'm not saying your pain isn't legitimate. I'm saying not all pain is caused by a systemic process, and there may be more tools and activities to alleviate pain than you'd think.
[l79lvaj] (score 3, diepte 4) Good idea. Strength in numbers. You got this! Hang in there. 💜
[l7dayko] (score 3, diepte 5) “You probably have fibro too. Put a sponge in your shoe and read this pamphlet. No meds, no need to come back!” You hobble out to the car and realize you only shook your head in agreement. It happens to all of us at one time or another. I’m sorry. Now make a new appointment with a different rheumatologist.
[l7cow55] (score 3, diepte 2) I saw an awful rheum for one of my first appointments who hand-waved away all my symptoms and diagnosed me with fibromyalgia without even explaining what it was. I don’t even count my visit with her in my adventures of being diagnosed because it was so useless.
[l7dao8b] (score 3, diepte 2) Just going to leave this here for your consideration. https://www.forbes.com/sites/roberthart/2024/04/22/patients-fare-better-with-women-doctors-study-finds/?sh=578745e31847
[l79muz5] (score 3, diepte 2) the super-cushion insoles and oversize soft shoes helped me as a stopgap, but the pain wasn't being caused by my weight/shoes/stride!
[l79ou5v] (score 3, diepte 1 OP) Thank you. I'm playing to call my primary care tomorrow and ask to get in and speak about this urgently. And for my labs to be re-run and speak about the referral. I know there are other rheumatologists nearby, but the wait this time was for months, so it's a blow that this appointment went so badly.
[l79tcth] (score 3, diepte 0) Sadly, some people are just idiots.
I had one of those at first, too.
He was convinced that I was a drug seeker and had no physical signs of inflammation, even though i was unable to close my right hand, bend my knees or lift my left arm and had an RF of almost 400

My next rheumatologist had some  very choicest words for him
[l7dwt1e] (score 3, diepte 2) I think the thing is that if our posture is off, it can have far flung consequences because the rest of your body is adjusting to limit mobility issues and discomfort at the problem spot. The problem is that adjusting begins to cause wear, tear, and strain issues everywhere else.





You see this all of the time when athletes come back from injuries too soon. It's not that they reinjure the old problem. They injure something else because they were putting extra work on that body part to avoid working the healing part.






Like the person you responded to, I'm not making excuses for the doc you saw. He sounds like a dick that just wanted you out. I'm just explaining how a problem in on spot can cause issues in a seemingly unrelated spot.
[l7bno3y] (score 3, diepte 2) Some moderate exercise may be beneficial, its still not medicine
[l7agnxk] (score 3, diepte 0) I was similarly “dismissed” by my first and 2nd rheum doc. Ask for extensive  auto-immune testing, joint X-rays and Mri’s with contrast (so they can clearly see soft tissues!). It also helps if you can bring lab work and notes from other doctor visits showing the length of time this has been going on. You can always ask your primary to do CRP, sed rate, cbc with full WBC Panel, they can probably even do some initial auto immune testing,these three specifically though will show inflammation markers and at least get them to move their butts a bit. Keep in mind testing for auto immune disorders is kind of like finding a needle in a haystack (I’ve had repeat testing probably every 2 months for 1.5 years just to get mine confirmed), unless your in an active flare-up, you will probably test negative (or you could be a sero-negative for autoimmune but with all the joint symptoms). It is a daunting task, but be firm when you ask, and if they won’t help you look into this MOVE ON. It’s a hard, crappy process, but I hope for the best and you find answers.
[l7c9uyk] (score 3, diepte 2 OP) Thank you for the empathy.
[l7b9aia] (score 3, diepte 0) Anecdote: My rheumatologist also suggested supportive insoles. I used spenco for years. Recently I started getting more foot pain and worked with a podiatrist and got metatarsal insoles. They really do help. 

With all that said, my RA presents mainly in my hands. Historically, My knee , ankle, and foot X-rays don't show signs of disease.  wearing the insoles daily really has made a difference in my lower body pain. It's possible your rheumatologist is working off the theory that trying a simple solution first might make a big difference. 

If after wearing good insoles you're still having pain, see a podiatrist and your primary doctor again to rule out other issues. You can also see another rheumatologist for a second opinion.
[l7aylrt] (score 2, diepte 4) basically every medical practice (at least in the US) has some kind of patient portal where you can see visit summaries and health records, i really recommend looking into it and keeping track of all your records i’ve found it really helpful especially with all the different doctors i’ve seen and you’ll be able to see all the diagnoses and comments he made
[l7d92em] (score 2, diepte 1) My worst rheumatologists were females. It depends on the person, not their sex. There is a youtube video that talks about sorry doctors called There Are No Phones In Heaven that touches on that.
[l79odru] (score 2, diepte 3 OP) I also wear really supportive shoes already! Im not walking around in flip flops or converse!
[l79sdf5] (score 2, diepte 0) That’s absolutely nightmarish — I can unfortunately relate and it’s just the worst. I’m just so sorry. 

I’ve read through your comments here and other posts (gosh I’m sorry it’s been such a rough time, you’re a trooper) and I think getting back with your GP and in with another rheumy is a great strategy. I’m in the US so I know it’s a very different system, but if you’re able to get in with an orthopedist as well I don’t think that’s a bad idea — they would at least have more experience in definitively ruling out other causes.

I personally was sent to a ortho before a referral to rheumatology, and while it was just a short appointment of him basically being like “yeah, seems like something inflammatory but not my monkey not my circus” it helped rule out a ton + basically gave me ammo to take to a rheumatologist. He also gave me some things to try in the meantime which helped somewhat, and it’s been a helpful doc to have an in with now that I’m diagnosed with RA.
[l7abgc7] (score 2, diepte 1 OP) I actually saw an orthopedist first, he basically said the same. Mild patella tendinitis that is definitely not the cause of my current pain, he said. 

I appreciate the empathy, it's been rough.
[l7la6u7] (score 2, diepte 3 OP) No. He suggested I buy insoles from Boots and told me he didn't need to follow up. I've scheduled a second opinion.
[l7laiqv] (score 2, diepte 4) Yes, look elsewhere.
[l7acdci] (score 2, diepte 1 OP) The physio suggested AI, and my new gp agreed and has been treating me since, referring me as needed to try to find the issue. I've seen an orthopedist who also thinks it's more of an inflammatory thing. had X-rays on my knees (the looked normal?) but not my hands or back. 

My labs from the beginning of the year were fine, but things have gotten so dramatically worse that I feel like a new panel is warranted, maybe.
[l7cpel8] (score 2, diepte 2) Oh good lord. 

Maybe think of this as a practice run for when you see a real rheumatologist. One who knows what bloodwork and imaging and stuff to order. Good luck!!
[l7dblfz] (score 2, diepte 0) Absolutely doesn’t surprise me. I had been treated for years with biologic meds for my RA.  My doctor left and recommended a new doctor.  New doctor only wanted to give me pain meds. I switched to another doctor who kept me on the biologics.  There is zero consistency between doctors on RA treatment.  Wave this one bye-bye and shop around until you get one who is listening to your thoughts on your body.
[l7dkz57] (score 2, diepte 2) I hear you. I don't have RA but I have lupus; my finger, toe, elbow and some (but not all!) of the knee pain is from that.
[l7e99u8] (score 2, diepte 0) Yes! Yes yes yes! Makes a huge difference in daily joint pain, especially if you work on your feet long hours. Your joints need to be supported and it starts there. 

Every rheum I’ve had has asked me to take off shoes and socks at each appointment and check for collapsed arches. I get that it may seem odd, but insoles has helped me SOOO much.
[l7efe3x] (score 2, diepte 0) Keep looking until you find a doctor who will listen.  I never felt dismissed, but it took awhile for me to finally get diagnosed with seronegative  RA.  My GP had no issues referring me, he even admitted he was out of his element figuring out what I had.  It did take a couple of docs before I found a good fit.
[l7c8yiy] (score 1, diepte 5 OP) Unfortunately this doctor is in the UK, but I'll see about getting his notes.
[l7f49p5] (score 1, diepte 4) Yes!! My rheum is amazing and I still bring my partner with me to appointments sometimes just to make sure I'm not forgetting anything and to be a second ear (or 3rd and 4th I guess lol).
[l7fvpit] (score 1, diepte 2) Why do you think they treat people like that? Do you think they don’t believe the amount of pain that comes with/ this??
[l7bhstq] (score 1, diepte 2) Understood and good luck on your journey
[l7fvuh3] (score 1, diepte 2) Does he give you meds?
[l7ab0ch] (score 1, diepte 1 OP) I don't have a current workup. I was sure he would want one, the last was run at the beginning of the year and didn't include all the tests, just the basic ones my gp knew to check. It was negative though.
[l7gqjyt] (score 1, diepte 2) Is it possible you have osteoarthritis and not RA?
[l7l9t1j] (score 1, diepte 3 OP) It's possible, though the orthopedist didn't think so.
[l7adelm] (score 1, diepte 1 OP) He suggested Tai Chi 🤦
[l7fry9g] (score 1, diepte 2) I second this 100 percent!  My first rheumatologist diagnosed with RA in Florida so when I moved to NC we only 1 within 90 miles so I saw her. She dismissed me based on bloodwork alone, but she said I had Fibromyalgia instead 🤦🏼‍♀️. So, I got a second opinion, they ran all kinds of tests and I walked away with RA, fibro, hashimotos, sjogrens and rosacea (thought lupus forever).
[l7fwfvi] (score 1, diepte 1) True! I’ve had super high elevations and I’ve had mild elevations. I’ve never had zero but, like you said if you’re not in a flare I can see that being possible
[l7laubw] (score 1, diepte 1 OP) I'm sure it can make a big difference, and I'll be trying some. It was more than he decided insoles were ALL I need for my widespread joint pain and didn't want to follow up.
[l7lnpwb] (score 1, diepte 2) Be sure to get the ones with a hard bottom. Some squish in on top is fine but the all-gel ones are garbage.
[l7fvyao] (score 1, diepte 0) >the rest of my pain was from being grumpy from not sleeping

Are those the exact words he used? Because sleep disturbances DO cause fibromyalgia musculoskeletal pain (this has been studied extensively, there are even studies where they've induced fibromyalgia symptoms in healthy individuals through sleep deprivation) but it's not because of "grumpiness."
[l7l9yu6] (score 1, diepte 1 OP) Those are the exact words he used. Even when I told him I slept well until the pain started disturbing my sleep.
[l7mr5p3] (score 1, diepte 0) I have foot and knee pain, including mortons neuroma and wearing only orthotic shoes or orthotic insoles in other shoes has stopped almost all my pain. It takes time and consistency, but it may not be wrong. 

I recommend Vionic shoes and power step insoles are usually a decent price.
(2 reacties met lagere score weggelaten)

=== THREAD sg9f5o ===
SUBREDDIT: r/diabetes
DATUM: 2022-01-30  SCORE: 108  REACTIES: 51
TITEL: As if spending 90 minutes shoveling two feet of snow wasn’t bad enough, it makes me spike???
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[huuptkg] (score 53, diepte 0) You always hear how exercise is so good for diabetics and then you workout and it shoots up. The only exercise that lowers my BS is walking at a leisurely pace
[huuqd2q] (score 28, diepte 1) Weightlifting increases sugar level, cardio drops it, but isn't instant, you need to wait. I had my hypos after a day of hard cardio
[huuxkcp] (score 21, diepte 0) Intense exercise triggers hormones that make your liver release glucagon so that your BG rise. This is so that your muscles have the sugar they need to perform the exercise. It's something that happens to non diabetics too as a way to regulate your BG. You'll probably find that after the high peak that your BG will crash so be prepared for that. Moderate exercise such as jogging usually makes your BG drop providing it's not intense enough for your body to release the hormones. Hope that helps you understand why it can happen the way that you've experienced.
[huuudsm] (score 15, diepte 1) I find blinking my eyes keeps my blood sugar relatively stable. 🙄
[huv2jgo] (score 11, diepte 1 OP) It did crash and I really wish I’d waited to post. I took a hot bath after shoveling which made me spike again and my graph looks like a cat head now. 

Whatever the science behind it, it seems like being punished twice!
[huvpyr6] (score 9, diepte 3) Because the liver makes glucose because the muscle needs fuel this is good because the storage of glucose will be empty after working out it will let you eat more carbs in the day
[huv36dx] (score 7, diepte 2 OP) Is snow shoveling kind of like both at once? I have one of those big scoop things so I push a lot at a time with lots of inclines.
[huuuxy3] (score 6, diepte 0) I was so happy that I stayed in the 120-140 range for 16+ hours and was going to wait to hit 24 hours to post on the sub. Well I went to the gym an hour ago and it shot up to 220 (fasting) soo so much for that lol
[huv2wd1] (score 6, diepte 0) Ahh, when your liver decides what you really need is a good shot of glucose.
[huuw3qj] (score 5, diepte 1) This. Getting a dog and walk with him every day fucked my BS curve (had to edit it cause wordings xD):D
[huv2oly] (score 5, diepte 1 OP) Out of ranges caused by exercise shouldn’t count, right?! At least now we can have some pizza.
[huur24s] (score 4, diepte 0) That’s some bullshit right there
[huvmsw9] (score 3, diepte 2) I'm type 2, but I don't understand why weightlifting increases it.
[huw6mid] (score 3, diepte 6) It does both *and* it’s an insulin sensitizer. It’s pretty much a wonder drug for those that can tolerate it.
[huuzl75] (score 3, diepte 2) Had to read that sentence twice because I definitely got the wrong idea... Time for coffee 😂
[huv2w89] (score 3, diepte 1 OP) The only good thing is that when I spike like this from exercise, I can usually indulge a bit more than normal afterwards. I’m looking forward to two slices of bread for lunch.
[huwgv7k] (score 3, diepte 2) Ugh. This sucks. Never in my life would I have thought "Oh, a non-open faced sandwich??? What a good little boy i've been!"  And yet, here I am.
[huvs1zt] (score 3, diepte 2) Aaah the Cat Head Club! I had a really really tall skinny cat head yesterday... it was not a good day. I ended up down at 1.4 (25 ish in US units) in the early hours of the morning. Still, I did get a cat head out of it!
[huvwqyl] (score 2, diepte 5) Is that how Metformin works? I thought it reduced absorption of sugar from food in the intestines.
[huw6e46] (score 2, diepte 3) Livers are silly that way
[huv37so] (score 2, diepte 3 OP) I did the same thing!
[huuucte] (score 2, diepte 0) I’m right there with you.
[huv38ih] (score 2, diepte 2) Just had a big bowl of oats and berries, waiting to see if I hit low since I’m always insulin sensitive post workout 🤦‍♀️
[huw71qo] (score 2, diepte 2) It can feel punishing, just remember to eat carbs following intense exercise and knowing the high is coming is half of the battle. Also don't worry over getting to 180, it's not worrying and not damaging providing it doesn't stay above that for extended periods. 


I'm not too knowledgeable about type 2 diabetes as I'm type 3c but the general complications from having high sugars are the same and the hormones/what trigger BG moving are the same.
[huvkvk6] (score 2, diepte 0) Workouts are tricky, and not always predictable. For me, the main factors are insulin on board, injection site, hydration level, caffeine intake, sleep, and stress level all have an effect on BG. There isn't a great way to measure all the 40+ variables that impact BG, but I almost always get lower BGs from workouts.
Maybe you had some adrenaline pumping, or gluconeogensis (liver making sugar) to prevent a low?
I basically always have to carry insulin and sugar like a cliff gel to make smaller adjustments on the fly.
[huwi8et] (score 2, diepte 0) Anaerobic exercise can make one spike, versus aerobic exercise which tends to make one drop.
[huwrx4n] (score 2, diepte 0) This happened to me too. 2 hours of shovelling, hadn’t eaten anything yet and I spiked hard
[huwwha9] (score 2, diepte 0) Sprinkle some cinnamon under your tongue during your workout, that one trick big pharma doesn't want you to know!
[huvqd5q] (score 1, diepte 4) I see. Although Metformin reduces the amount the Liver makes. I wonder what it's like on Keto though, since there's no sugar in the blood. Maybe carb cycling is better, I don't know.
[huw71it] (score 1, diepte 6) Victoza works that way
[huvvuof] (score 1, diepte 2) 30km bike ride will shoot my bg to 15 when it was 5.5 when I started. Can't have insulin beforehand as it must drop at first as I'm warming up and then increase. Any insulin causes a hypo. 

Can't win with exercise.
[huv6j2x] (score 1, diepte 1) Not sure if body type makes a difference. I'm currently in the early phases (3rd week) of a routine that's calls for light cardio and consistent weight training. I'm overweight, but I've trained off and on for years and have been in shape before. 

Aerobic makes my blood sugar drop, weight lifting makes it go up slightly. 

🤷‍♂️
[huximck] (score 1, diepte 1) Adrenaline is a killer with physical activity🥲
[huwhezq] (score 1, diepte 2) Glucose is what I meant is secreted from the liver, the release being triggered by the glucagon.
[huv4ls5] (score 1, diepte 0) Dude this exact thing happened to me last week.  I shoveled my giant ass driveway and basically nothing happened. Well, I guess that's not the exact same. Similar!
[huvaj38] (score 1, diepte 0) Exercise always lowers my bg, intense or not, cardio or weights. 🤷
[huvb824] (score 1, diepte 0) I was told by my doctor that intensive workouts where you are pushing heaps of energy out at once brings it up but I’m not too sure
[huvjhwq] (score 1, diepte 0) Cortisol
[huvkka7] (score 1, diepte 0) 122 before clearing snow

188 after clearing snow    And that was just pushing the snow blower around.    I think I'm done with winter all around.
[huvninu] (score 1, diepte 1 OP) Geez, I thought snow blowers were supposed to make it easier!
[huvpi3q] (score 1, diepte 2) Oh, they do.  But I'm fatter than I should, not young, out of shape.   You still have to muscle it around sometimes though.
[huvmnn3] (score 1, diepte 1 OP) I think you are right about the adrenaline and liver dumping sugar raising things. 

About three hours after I was done, my CGM said I was at 64 and a finger prick said 51. I am T2, no insulin, and didn’t know it was possible to go that low.
[huvm35a] (score 1, diepte 0 OP) I’m jealous. Intense exercise spikes me but then I enjoy it being lower for the next day and a half. Regular exercise seems to do nothing.
[huwy6uk] (score 1, diepte 0) For me it drops quickly but then just goes right back up where it was once I stop exercising.
[hux40ns] (score 1, diepte 0) Endorphins and cortisol cause your liver to release glucose.
[huxgcd3] (score 1, diepte 0) Spike? Lmaoo it didnt even touch 200…

But honestly blood sugar is so unpredictable as a diabetic. Sometimes mine goes up, sometimes it goes down, and thats not even considering my post gym sauna seshes which have their own effect
[huxpwgm] (score 1, diepte 0) I know! It’s so annoying. I went to a trampoline park with my children. After I left, it went up 45 points.
[huy2vxi] (score 1, diepte 0) It’s the little stuff that makes it spike
[huyzbeh] (score 1, diepte 0) It's the fight or flight response. After 22 to 28 minutes of substance stress the body produces cortisol the stress hormone to help give give you the extra resources you need to run /escape or hunt for food.

Cortisol causes blood sugar to spike because it tells the liver to let go of the extra glucose it stores.
[huw1s32] (score 0, diepte 2) BS was 5.3 after pilates type workout was 6, worked out fasted. I don't know if using your own weight (planks, leg raises, etc) is considered weight training though
[huwbllf] (score 0, diepte 1) Glucagon secreted from what cells? Pancreatic alpha cells. You are somewhat correct. Here's the answer:

[https://usafmd.medium.com/does-the-prediabetic-cyclist-need-to-worry-continued-part-2-97e96f202c10](https://usafmd.medium.com/does-the-prediabetic-cyclist-need-to-worry-continued-part-2-97e96f202c10)

