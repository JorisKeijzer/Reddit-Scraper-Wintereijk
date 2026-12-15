# Label-batch batch_0293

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
Schrijf het resultaat naar `batch_0293.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1ajo0e7, 3u8vdv, 1ptayto).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ajo0e7 ===
SUBREDDIT: r/hiking
DATUM: 2024-02-05  SCORE: 16  REACTIES: 41
TITEL: Any of you guys have plantar fasciitis/heel spurs? What do you do to prepare for a hiking trip/on a hiking trip to avoid a flair-up?
POST (source_id=post):
I was recently diagnosed(ish) with plantar fasciitis (though doc said that it might also be a heel spur). Never had foot pain in my life, then got out of bed the morning after walking all day at a ren faire and felt like I'd suddenly developed some sort of stepping-on-knives disease. Couldn't stand to put any pressure on my foot at all that day, and three months later the discomfort has yet to fully go away.

&#x200B;

I've got a 5-day long camping trip coming up where I'd *like* to do a fair bit of hiking, but I'm kind of nervous about how my foot will hold up. Anyone got any advice on this subject?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kp2e0e0] (score 17, diepte 0) Foot and calf strengthening exercises for long term relief, and massage and stretching for short term relief.
[kp32xor] (score 9, diepte 2) Ask your doctor or physiotherapist but I suspect the answer would be no, because jumping will place extra stress on the fascia without being much of a stimulus on the muscles.

What worked for me was calf raises starting from a negative/stretched position, single leg balance exercises, foot and toe flexion and extension exercises, and low impact barefoot activities such as walking on soft surfaces, while always staying within the low/no pain threshhold. The idea is to lengthen and strengthen the muscles without causing additional inflammation to the fascia as this causes a feedback loop.
[kp2cd41] (score 8, diepte 0) I've worked with a physiotherapist in the past. They gave me exercises and I found this really helped me in the long-term.
[kp2f9nh] (score 6, diepte 1) 10/10 would recommend physical therapy (if you’re in the US) or physiotherapist (if you’re in AUS or the UK, same thing, different names). They can help you with shoe selection, insoles, stretches and exercises.
[kp3yfvs] (score 6, diepte 0) If you have a tennis or lacrosse ball, try rolling said heel on and around the injured part.  Stretching out the achilles heel against a wall or on a step also has helped.  Good luck, PF sucks.
[kp2agus] (score 5, diepte 0) Dr Scholl's plantar fasciitis orthotics work for me, both while it was healing and now for prevention while working out. Need to be changed regularly though
[kp2c85q] (score 4, diepte 0) I had plantar fasciitis for about a year. I just walked on it. It hurt a lot in the mornings, but I could walk most days without limping much. It usually got better during the day if I was walking a bunch. The doctor said I wasn't doing any harm by walking on it which gave me peace of mind, so I just tried to ignore the pain. I tried things like stretching, heat, ice, and insoles, but nothing seemed to make a difference. Eventually, it just healed on its own.
[kp4l4ge] (score 3, diepte 1) My Doc suggested stretches that fixed it. Stand with the ball of feet on a step and your arch and heel hanging off (hold onto railing). Stretch by lowering your heels and bending your knees. That fixed it after about a week. I still do the stretches.
[kp2lspy] (score 2, diepte 1 OP) Thanks! I just bought some of those on Amazon specifically for the trip- good to know that they work well enough to be recommended!
[kp549zz] (score 2, diepte 2) I’m 18 months in on my left foot and still dealing with pain. So the 1 year max thing is not realistic for everyone
[kp2mi6z] (score 2, diepte 2 OP) Thanks, physiotherapy wasn't something I'd even thought about. I'll see about finding one in the area.
[kp2n85s] (score 2, diepte 3) A quality PT will help you. Planter fasciitis generally take a long time to heal. I’m disabled and my great PT changed my life to a degree I didn’t even dream of.
[kp2nwzm] (score 2, diepte 4 OP) What is going to a PT like? I work full-time and I don't know if I'd be able to take off for something more often than maybe once a month.
[kp2ppoj] (score 2, diepte 5) You describe your issue in as much detail as you can, including what (if anything) makes it better or worse, things you can or can’t do due to the issue. 

Then your PT will do an assessment, checking things like gait, range of motion, etc to help create a treatment plan. You will do exercises with your PT and they will most likely prescribe a home exercise program (to be done at home and/or the gym), with repeat visits as needed (weekly, every other week, etc) until you’re stable enough to be discharged. Follow your HEP! This is what helps keep you out of PT in the future, unless a new issue arises.

Most places that provide PT services have a schedule that focuses on providing hours for people who are working full time and should have Saturday appointments available. Evening appointments maybe, I’m not sure what UK/AUS PT culture is like.
[kp39eka] (score 2, diepte 5) Mine had appointments early in the morning and I went before work. I did half an hour a week in the office for 8 weeks.  Also did the exercises daily on my own. After I finished PT, I still do the exercises a couple times a week or the pain comes back.
[kp2mkl9] (score 2, diepte 0) Sleeping boot, minimalist/barefoot shoes, and 1 tsp/day black seed oil cured my plantar fascitis.
[kp2zm41] (score 2, diepte 0) Plantar fasciitis and Achilles tendinitis caused by flat ass feet. 

Get custom insoles if you can afford it, they'll give you support and they make "high impact" ones that won't squish/break under weight or pressure (rucking/running in my case). 

Ibuprofen for the inflammation even if you aren't actively in pain during the trip. Roll out your feet with a cold water bottle or ball every night and morning. There's stretches online, do those a lot. 

And most importantly, listen to your doctor.
[kp4x2b8] (score 2, diepte 0) Get the full diagnosis. If it is plantar fasciitis, I had it for a year, stretching, rolling with a tennis ball, PT, etc.
I bought a lacrosse ball and started rolling in the bottom of my foot, heel to toe with that working out the pain, and it made it go away in weeks 
A golf ball works as well, but it slides away and is harder to work with. Just need a good hard surface to roll into the bottom of your foot.
[kp2tpq2] (score 1, diepte 2) Test them out before you take them on a trip :)
[kp60614] (score 1, diepte 2) Powerstep Orthotics are what my doctor advised. They're color coded for how high the arch is. I think blue is the very high arch and red is lower? I got mine on Amazon. They're very durable, not the soft kind that wear out fast.

You can also buy some inexpensive foot exercisers, like wooden rollers and textured balls that you roll around with the sole of your foot. 

You might also try massaging some Voltaren/Diclofenac gel into the bottom of your foot. It's an anti-inflammatory and the cool gel feels good, absorbs quickly You can get an Rx for Diclofenac gel or buy it as Voltaren otc. (It's prescribed for Osteoarthritis, so your heel spur might qualify.) Good luck!
[kp2qcjr] (score 1, diepte 1) Yeah it usually takes max 1 year to heal off, maybe a bit longer, but if it doesn't impair you, who cares.
[kp5eevd] (score 1, diepte 3) That's why I said usually
[lo9huu6] (score 1, diepte 3) Hell I’m 4 years deep and still haven’t found a permanent solution. Not overweight or anything
[lo9lwty] (score 1, diepte 4) I’m going for ankle repair surgery and a fascia release on my left foot in 3 weeks. Hopefully it gets me back to hiking
[mfl7h74] (score 1, diepte 5) Any update?
[mfmmfns] (score 1, diepte 6) Mostly healed from both surgeries. I’ve had some issues with scar tissue building up at the incision site for the plantar facsciotomy that I have to break up every few days, and some tightness in the arch (closer to my toes than heel) for my first few steps in the morning, but I have gone on some hikes and I’m back to weight lifting. Overall an improvement on how things were before!
[mfmngte] (score 1, diepte 7) Nice! This pain in my foot started about a month ago. I have this week off and the weather is going to be nice here in Germany, so we want to do some hiking. This is a strange, constant pain on the underside of my foot, that I can ignore and just keep on walking, I'm just trying to figure out if I should go to the Dr about it, or wait for it to go away on it's own.
Ibuprofen helps the pain go away, and I've got some insoles on the way.
[mfmsxyl] (score 1, diepte 8) I wouldn’t recommend waiting for it to go away. I didn’t know what my heel pain was when it started and tried to push through it and it just ended up making it extremely painful to the point where I couldn’t walk at all. It set me back weeks to months. 

You have a good healthcare system in Germany, definitely go use it
[kp6knro] (score 1, diepte 3) It worked miracles for me as well, just to pile on.
[kp2ywjc] (score 1, diepte 1) Does rope jumping help to prevent this condition?
[kp76maq] (score 1, diepte 2) Eventually this could be part of a strengthening program. Maybe 9 to 12 months down the road as guided by a trainer or therapist. Plyometric like movements like jump rope are usually a later stage training tool for injuries.
[kp2je2e] (score 1, diepte 0) Rest, epsom salt bath, and super feet insoles helped me
[lb9s5ze] (score 1, diepte 1) Like drinking it? or rubbing it on the foot?
[lbaad7i] (score 1, diepte 2) Drinking. May not have done anything, but the combo above worked great for me.
[lnz8mmp] (score 1, diepte 3) why minimalist shoes? wouldn’t more cushioned shoes be better for protecting the foot
[m3bzpa6] (score 1, diepte 1) Ich habe es leider seit dem ich barfußschuhe trage - möchte sie aber eigentlich weiter tragen weil ich dachte es kann eigentlich nicht der Grund sein… Haben sie Ahnung, ob die Umstellung doch ein Auslöser sein kann?
[m3cayhu] (score 1, diepte 2) Yes, absolutely. I pushed through. Wore the boot. The boot was really the key, in my opinion.
[mfl7dr9] (score 1, diepte 3) Yes absolutely what? Like what are you saying yes to? The question (while strangely in German) was if you think their switch to barefoot shoes caused their plantar fascitis.
[kp2mrv1] (score 1, diepte 0) Experimenting on footwear beforehand is what I'd suggest. For me, the worst ones have been extremely flexible ones, including barefoot footwear. I've managed to do my life's biggest hikes with rigid boots with ankle support, despite them being out of fashion. Had I tried to force myself through those trips in anything like trail runners, I would probably have bailed out due to intense pain.

I agree with the answers regarding preventative measures.
[kp2n3gx] (score 1, diepte 1 OP) I've got Rockports for my everyday work shoes, but I haven't figured out what I should buy for hiking yet. I'll be at Inks Lake which is pretty level terrain and well defined trails. Figured I should ease back into the hobby to see how my foot holds up.
[kp2zx93] (score 1, diepte 2) Yeah, you should probably keep hiking, it usually doesn't damage you if you stretch before and after hiking, good luck!
[kp2n06n] (score 1, diepte 0) Orthotics and k-tape help a lot. Along with massage and stretching after hiking.
[kp32a3i] (score 1, diepte 0) Heel cups and regular remedial massage/dry needling fixed mine after over a year of pain.
[kp3c509] (score 1, diepte 0) I got diagnosed with that. It turns out I had gout.

The difference is that gout was triggered by activity but the pain did not seem to be directly related to the intensity of the activity.

Gout can impact lots of joints/tendon connection places including heels, toes, fingers, knees, ankles, etc.

Keep an eye out for that and good luck.
[kp4x6aq] (score 1, diepte 1) Lacrosse ball. 10 times as effective as a tennis ball.
[ngyx6m2] (score 1, diepte 2) Und dann voll drauf auf die schmerzende Stelle? Was ist der Gedanke dahinter, was das bringen soll?
[kp42qzq] (score 1, diepte 0) I take a small cork ball when I wildcamp/hike to roll under my feet - helps stretch
[kp48pdh] (score 1, diepte 0) Stretching always helps, but custom made inserts from a podiatrist significantly helped my situation.
[kp4exfn] (score 1, diepte 0) 3 things helped me fix it in 2 weeks (from PT and then new balance pamphlet of all things).  Before you get out of bed massage your arch with hands or tennis ball, immediately slip on sandals w arch support with zero waking on hard floors in the morning when your arch is tight.  Get arch supports for your shoes.  Went from hobbled to 2 hour runs again in 2 weeks.
[n29xxn0] (score 1, diepte 1) What kind of arch support did you use? Can you provide a bit more detail please? I’ve been suffering for 3 months now…
[kp5t9ed] (score 1, diepte 0) I struggle with that wns knee problems.
I got proper inlays for my hiking boots and it was night an day.
Did 120k with 15kg bag in 5 days no problems.
[kp68trh] (score 1, diepte 0) My understanding from my podiatrist is that there's a few routes into plantar fasciitis, and the ideal treatment can vary based on said route. 

Some people, the muscles in their calves are tight enough to pull through the Achilles and irritate the fasica; for them, stretching is good, and a PT can really help with figuring out what needs stretching. 

Some people, like me, the collagen between their foot bones gives up the ghost and the entire arch collapses, lengthening the foot and thus irritating the fascia. Can't really stretch my way out "everything is too loose" so I require insoles to prop up them bones.  And bigger boots. 

All this to say: get in with a good podiatrist and get a treatment plan.
[kp6cto4] (score 1, diepte 0) I've had BOTH, and, 1st of all, a GOOD Dr can properly DIAGNOSE your condition, n not leave u hangin with'a "maybe"!

2nd, of all, tha #1 impediment, to recovery, is REFUSIN to STOP doin sh\*t that aggravates your condition, and FOCUS on REHAB/RECOVERY.

I had to learnit tha hard way, n kept resettin tha clock, by thinkin I could sneak'a run/hike in, cuzit "kinda" felt ali'l better...

&#x200B;

Do your stretching/rehab B4 yur feet ever hit tha floor, intha mornin!  Then, doit abit more!

And a mid-day/evenin sesh, for good measure...
[kp6mgv9] (score 1, diepte 0) Ugh. Rest is the only thing that helps when I get it.  I went hiking in NZ with PF and it really put a damper on the trip. I was never not thinking about how bad my foot hurt.  I rotated between Hokas and Oboz - each felt better after wearing the other for a day - and wore orthotics, but I was still nearly crawling in the morning to avoid walking on my foot. After I got home, I did no hiking for over a month and it healed. But you are so right about it feeling like stepping on knives.
[kp7b0uz] (score 1, diepte 0) I have plantar faciitis -- the triggers for me are sitting too much with my foot relaxed stretched out (like on the couch instead of flat on the floor)...and I know this is probably gonna catch grief but cutting out sugar helped me tremendously too. Like the sugar thing was night and day difference. That's all pre-hike advice, I guess. I second the comments on stretching/Massage/Epsom salt bath.
[lz6ngkq] (score 1, diepte 0) It’s so lazy to say it might be a spur. Take an x-ray! It takes 2 seconds. Madness.

=== THREAD 3u8vdv ===
SUBREDDIT: r/Fitness
DATUM: 2015-11-25  SCORE: 124  REACTIES: 41
TITEL: So my feet got crushed the other day...
POST (source_id=post):
I very recently had both my feet broken for me, (co-worker so kindly dropped around 1000lbs of railroad track on them), so I'm off my feet for about six weeks. I've been looking into isometric exercises I can do in a chair, just to prevent major atrophy, until I'm back on my feet (heh). Anyone have any suggestions or advice on staying in decent shape? I also have to keep my cardio up for when I ship out for the Navy.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxcytbr] (score 202, diepte 0) I've had foot surgery twice now (once on each foot) to fix a genetic condition. The only advice I will give you is do NOT jeopardize your recovery to minimize atrophy. Atrophy can be fixed with a physical therapy and exercise regimen after you're walking again, but with so many intricate and important bones in your foot, the only thing you should be concerned with is making sure they heal properly. Improper healing will haunt you the rest of your life, atrophy will only last a few weeks.

edit: typo
[cxdcc6h] (score 46, diepte 0) Do whatever your coworker does to be able to lift 1000lbs of railroad track high enough to drop on your feet.
[cxd7hdx] (score 24, diepte 1) I agree. OP should talk to a physical therapist about what if anything he can do while healing.
[cxdyk7n] (score 10, diepte 1 OP) suck at operating forklifts?
[cxdd9go] (score 9, diepte 1) This guy has it right, just heal. My foot got crushed by a car that fell off its jack, I was told to not even think about putting any weight on it until it was healed and the doc gave me the all clear. Nine weeks later of not using anything below my right knee and having my foot in a boot pretty much 24/7, there was severe muscle and bone atrophy as well as pretty much no range of motion in my ankle. Started going to physical therapy three times a week and within two weeks I was walking again unassisted and after another month of pt I was basically back to normal. This was almost four years ago and I've had zero complications since, rest up, let your body heal, and listen to your doctors, good luck. 

EDIT: Some clarification.
[cxcxay4] (score 8, diepte 0) Just curious, will the Navy still take you with having just had both your feet crushed?  How bad is the injury?  I no nothing along the lines of what it takes to get denies, but I've heard of people with flat unbroken feet not get in due to their flatfootedness
[cxdf4y9] (score 8, diepte 3) As someone who has been in too many accidents and injured too many times, I don't do anything unless PT tells me to. And then I only do that. First time through I thought if 10 are good 20 are better. I was wrong. Learned the hard way to listen to the professionals when dealing with an injury.
[cxdcli4] (score 6, diepte 2) Make sure you maintain all your records, of everything, and keep your own copies of everything. Including conversations on the phone, and whom you talked to, and what about. If you get any issues down the line, you want your ass covered.
[cxcxyis] (score 5, diepte 1 OP) Couple of broken bones/toes in both feet. I'm in the DEP program right now while I'm interviewing to become a SWO-nuke officer, for me everything's been delayed until I get a clean bill of health from the doctor
[cxd1wv6] (score 5, diepte 0) Stay off those feet, or the Navy will likely ship you back.
[cxd9g4r] (score 3, diepte 2) I hope they still take you. Spec War is probably out, nuke though == $$$ when you get out. And good luck with the many waivers you will need through out your military career.
[cxdco09] (score 3, diepte 2) During the acute stage of any injury (of course the specifics of the injury affect the advice given, so this is very general) - generally you want to maintain range of motion of nearby joints, while using the POLICE (Protection, Optimal Loading, Ice, Compression, Elevation) principle at the site of injury.
[cxdi6nz] (score 3, diepte 2) I second this, I had my pinky shattered and they immobilized the whole fucking hand for about 6 weeks.  Physical therapy was a bitch but given that they basically cut open half the finger and played a shitty combo of Operation and Jigsaw Puzzle I think my results were acceptable.
[cxd6222] (score 3, diepte 0) Just stay off your feet at this stage. Wait until you've been given the okay by a professional to start your normal routine again. As /u/oneeyednewt said, it can all be sorted with physical therapy after you are able to walk again.
[cxddwpb] (score 3, diepte 0) I have a megnetrainer with a missing LCD display but it works really well.  If someone could pay shipping I would send it to you.
I cant imagine how it would feel to have my mobility taken from me.  Sorry about your feet.
[cxdfcz6] (score 3, diepte 0) pullups. lots.
[cxdh08q] (score 3, diepte 0) Work on your bat swinging form for your co workers knees
[cxdnw58] (score 2, diepte 3) SWO is Surface Warfare, not specwar.
[cxddvkm] (score 2, diepte 1) This explanation was perfect. I immediately thought of multiple people in my life in similar situations. 

Gonna be impossible to forget because you said it so well.

Listen to this guy OP.
[cxdy8sw] (score 2, diepte 2) I have (had) accessory navicular bones in my feet. If you don't want to Google it, the bone in the middle inside of my foot had an extra part. At that location, the bones rubbed together and lots of tensions were attached. This caused lots of inflammation and pain since puberty for me, especially after walking/being on my feet a lot. It also caused excessive tearing and wear of the tendons in my foot. My surgeon said the tendons in my foot looked like someone's thrice my age.
[cxdyifn] (score 2, diepte 4) Yea it's better. I'm 7 months out of surgery number 2 and I'm walking just fine without any pain.
[cxcugt6] (score 1, diepte 0) tough situation man, sorry to hear that. must have been painful too. i think the isometics is a pretty good idea. also im not sure how you were bandaged up, but would leg extensions and leg curls be possible? also since its both feet, im assuming you are getting around in a wheelchair at the moment. if so may for cardio you can do some tabata type sprints in the wheelchair. or some uphill sprints in it. should be killer on the arms. hope that helps a little. Good luck in the navy by the way. i was a corpsman myself.
[cxcupnd] (score 1, diepte 1 OP) Unfortunately no new wheels, just crutches and boots, but thanks anyway
[cxcwbh9] (score 1, diepte 0) You can get your HR up pretty high with one of these and your work your arms heavily if you crank up the resistance. 

http://www.gymstore.com/v/vspfiles/photos/SciFit-Pro2-UBE-2T.jpg
[cxhzkj2] (score 1, diepte 1) Wouldn't flat feet help you swim?
[cxdi25m] (score 1, diepte 1) Just wondering what genetic condition?
[cxdyffd] (score 1, diepte 3) Ahh i hope its all better. I was wondering if it was something else, thanks for sharing though!
[cxe0van] (score 1, diepte 1) I'm an orthopedic surgeon, and your advice is spot on. However, atrophy isn't that simple to fix: in OP's scenario, it would take more than a few weeks of PT and exercise. But yes, focus on healing your fractures properly, and if needed, recovering from any fusion/plate surgeries.
[cxj7ayh] (score 1, diepte 1) Couldn't OP work upper body, while staying in the chair? Also keep up with cardio by using the hand bike?
[cxj8xu7] (score 1, diepte 2) I don't see why not, but my advice wasn't about working out per se, it was about prioritizing recovery over minimizing atrophy. Working out upper body likely wouldn't help atrophy very much.
[cxk6dr6] (score 1, diepte 3) If OP went on total shut down, upper body would have atrophy. Totally agree do not worry about lower body atrophy, recovery comes first, but if he wants to do something upper is the way to go.
[cxkbwvh] (score 1, diepte 4) Speaking from experience, he will be using his upper body so much (sitting himself up, transferring from chair to bed/couch, etc.) that his upper body likely won't atrophy much. I had no issues with upper body after my surgeries, except the occasional fatigue from using it so much all day to do *everything.*
[cxdcfpt] (score 1, diepte 0) Pilates, it was used to rehabilitate soldiers after WWI.
[cxdczny] (score 1, diepte 0) Is there any possibility for cross training in this situation? I understand running is pretty much out the window, but is it likely OP could use a spin bike or possibly swimming to keep in shape?

I'm not familiar kinesiology in the slightest but I do remember cross training as a viable option for runners wanting to maintain cardio strength.
[cxditw1] (score 1, diepte 0) If your gym has one of those hand bike machines that can scratch your cardio itch.
[cxdth6h] (score 1, diepte 1) Ya totally! I have a megetraner http://www.exercise-equipment-review.com/images/magnetrainer-pedal-exerciser-21607952.jpg and just sent a pm to jollybear saying I can ship one over if we all got together and provided shipping cost.
[cxdobml] (score 1, diepte 0) I was in a boot for six weeks. I still did what upper body exercises I could. You don't realize how much you use your feet until you can't use them anymore. Even my bench press fell way off. After 6 weeks of not squatting, despite continuing a lifters diet, I had dropped ten pounds. Good luck to you on your recovery sir.
[cxdovit] (score 1, diepte 0) You're not gonna lose all your muscle in 6 weeks. That the time to properly heal & rest dude.

I was out for 7 months following knee surgery, it didn't turn me into a bag of bones of fat.
[cxdpu45] (score 1, diepte 0) Skip leg day. 

Machines and upper body all day.
[cxe1ou4] (score 1, diepte 0) I guess you're finally part of the 1000lb's club
[cxdbdyg] (score 0, diepte 0) My Dad backed a moving van up crushing both legs (right above the ankle) between stairs and a moving van ramp. I got those water proof cast covers and swam A LOT. Did a ton of those leg machines. You will  hopefully heal faster than the 6 weeks and can start doing more. Just go to the gym and play around is the best.

=== THREAD 1ptayto ===
SUBREDDIT: r/weddingplanning
DATUM: 2025-12-22  SCORE: 16  REACTIES: 41
TITEL: Cold feet before wedding
POST (source_id=post):
I (27F) getting married to my (33M) fiancé in 5 months. And I’m getting cold feet. 

He doesn’t really seem enthusiastic about the wedding, he’s looking forward to just us being married. Which sucks, because I’ve always wanted a wedding and I can’t even share my excitement because he’s just like ‘meh’. Even his own family are not that enthusiastic about it. 

I’m footing most of the cost, he’s just paying for the ceremony. And I’m getting cold feet because I’ve tried to involve him in the process, but it’s like I’m forcing him to care. Which as a result, is giving me cold feet. 

Like it’s just one day of my life that I’m asking him to actively care about. Is that too much to ask? 

Anyone else experienced this?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nvfq46a] (score 73, diepte 0) have you tried talking to him about it ? my fiance couldn’t care less about our actual wedding either, it’s just not the person she is. but she absolutely lets me be excited and ramble to her about planning.

she knows it’s important to me, so she listens. maybe you can express how it’s making you feel ignored and hurt and go from there. if he continues to make you feel this way after expressing this, then that might prove to cause issues later down the line.
[nvfpca4] (score 57, diepte 0) I don’t think this is worth getting cold feet over. He wants to marry you he just isn’t excited for a wedding. Sounds like he’d rather just get married at the courthouse or elope. Is there something else you’re concerned about?
[nvfpke3] (score 28, diepte 1) I agree with this, and as someone who has been married a few years now, his priorities are right! It’s the marriage, not the wedding, that are most important.
[nvfqjhu] (score 27, diepte 0) Does his lack of enthusiasm show up in other areas of your lives together? If it’s just the wedding, I don’t think it indicates you’re marrying the wrong person or that he’s not excited to marry you. Every wedding I’ve stood up in, the ladies were the ones in the driver’s seat on all areas of planning. His and your financial contributions won’t matter once you are married because all money will be both of yours.
[nvgj0hc] (score 25, diepte 1) This is such good advice - my partner was the same way until I straight up told him how deflated his "whatever you want" responses were making me feel

  
Turns out he thought he was being supportive by not having opinions but it just made me feel like I was planning a solo party lmao
[nvfq3mu] (score 18, diepte 1) I would agree but the disparity in contributions makes me think this man doesn’t value OP
[nvg4jkt] (score 15, diepte 0) So as someone that had absolutely no interest in planning a wedding but was looking forward to being married, please please please let me suggest that you talk to your fiancé! 

Have you talked to him about the wedding that he wanted? Did you talk about any kind of expectations before planning? 

I know that these questions can be kind of obvious and he might just kind of brush it off but have a serious chat about what he wants, it might be something much different than you anticipated and that might explain a lot. I think there’s a preconceived notion that everyone automatically gets excited about planing a wedding and at the end of the day, there’s just some of that don’t want the big traditional thing or just don’t want to plan all of it. For whatever reason and that’s ok! But you also need to have those conversations about why and get on the same page. Otherwise, it looks like one party just doesn’t want to get married and they just don’t care. 

Good luck!
[nvfzq64] (score 14, diepte 2) I wouldn’t go that far though because we don’t know what he contributes to in their day to day life. If this is the one thing he isn’t heavily contributing to I wouldn’t consider it a red flag.
[nvfr82i] (score 12, diepte 0) I know this is the obvious but talk to him about it. If you have a conversation and he acts crazy or makes no effort afterward.. Trust your gut!
[nvg9bjn] (score 12, diepte 0) It is far more important that he is excited about  spending the rest of his life to you than it is that he is excited about the first day. The advantage of his lack of excitement is that you get to choose most of the details on the wedding day.
[nvg8ghk] (score 10, diepte 4) This doesn’t make any sense at all. There isn’t enough evidence here to point to what you’re assuming. OP basically stated that her man is looking forward to being married but not the wedding so what I said really isn’t an assumption. However assuming he doesn’t value her because he doesn’t want to contribute to a wedding is a big leap.
[nvgj8i6] (score 9, diepte 2) omg, same !! she was “whatever you wanting” “it’s your day” because she thought she was helping, and when i told her she wasn’t she’ll help make decisions (even if she couldn’t care less) because she knows i want to feel like it’s reciprocal.
[nvggv65] (score 6, diepte 1) I was the same, but being the bride I was expected to be super enthusiastic about throwing a party I had no interest in even attending. 

OP, talk to your fiancé and see if you can reach a compromise on some of the details that will have him be a bit more enthusiastic about this party. After all a wedding is only one day but a marriage is for life, and if he’s more interested in the marriage than the wedding I don’t see a reason to despair of your relationship.
[nvglel4] (score 6, diepte 0) “it’s just one day of my life that i’m asking him to actively care about”

wrong. this is a huge day in both of your lives. this is something I consistently reminded my husband when he would say things like “it’s your day, do whatever you want”
it seems like he does care about the marriage, not the wedding. that is a disconnect here for sure.

he is excited for your marriage more than the wedding and that’s actually a really good thing, because that’s what you have left after this short event is over. 

you’ve always wanted a wedding, but have you always wanted a marriage?
although I was very excited for my wedding, I can’t tell you how many times I thought “I just can’t wait to be married”. my husband was the same. we cared more about what came after. 

there’s some shit most guys just simply won’t care about: color palettes, hair, flowers. that’s the stuff you need to share excitement about with your girlfriends generally.

if him being more enthusiastic about your marriage than the wedding, is giving you cold feet, I don’t know what to say other than maybe you’re realizing you want a wedding but not the marriage part
[nvfqd34] (score 5, diepte 0) I understand why you are excited for the wedding. It sounds like he does want to marry you, he just isn’t much of a party person or doesn’t like attention, or doesn’t enjoy planning. Have you expressed your frustration with his lack of involvement? Ideally he’d recognize that this is important to you, but sometimes you just have to communicate your needs.
[nvfsm0f] (score 4, diepte 0) My husband was similar to your fiance, he was very excited to be married but he wasn't very enthusiastic about wedding planning itself. That didn't give me cold feet though. I still wanted to marry the guy. Men in general are just not as fussed about wedding planning as women are. However, if it's truly botheribg you this much...talk to him and explain to him how you're feeling. Communication is important in a relationship.
[nvgxl5h] (score 4, diepte 2) Bride here as well. The traditional wedding thing was something that was important to him so we had to have very honest conversations about the planning process and expectations. He is an amazing wonderful man but was just genuinely shocked that not all women were programmed to want a big fancy wedding and be excited about planning it. We compromised on a lot, we planned it together, but we had to have a lot of communication in the beginning and I’ll admit, I probably acted a lot like OPs fiancé-I know mine got really fed up with my indifference a few times before saying anything. 

With that said, this is so great. The wedding really just is one day of the rest of your lives. Communication is gonna get you where you want to go!
[nviiuig] (score 3, diepte 6 OP) Hey, so for clarity I’m footing the cost for our wedding reception. I’m African, so we have 2 weddings. He is paying for the first one, and the second one it is mainly a 70/30 split. (Brides family 30%, Grooms family 30%). 

He comes from a very small family, like up to 30 people max. My family is very big, so it only makes sense for us to accommodate more costs. Also, I do earn more than him. 

My problem isn’t the costs because I can make ends meet, it’s the fact he’s not as enthusiastic. He’s excited about us being married and starting our lives together, he’s excited to build a family. But the wedding itself, he’s just not that eager. Neither is his family, they’ve never really been wedding people I guess.
[nvg8x6q] (score 3, diepte 0) Wedding planning is super daunting even for those that are excited about doing it. I had similar thoughts and when I talked to my partner about it, I realized he was actually so overwhelmed by all the tasks and decisions involved in planning the wedding, he was mentally paralyzed by the process. Of course, you have to talk to him to figure out if he truly doesn't care about YOU or he just doesn't care about the wedding. Remember, the wedding is a formality. Your marriage is the real thing.
[nvijffh] (score 3, diepte 1 OP) Very true! I’m grateful that he’s excited about marriage. But it would be nice to hear his opinions on things, and I guess it doesn’t help that his family isn’t too eager either. But I suppose it puts me in the steering wheel.
[nvfsaag] (score 2, diepte 0) Not cold feet for getting married but occasional cold feet for the wedding part due to similar reasons. It’s really hard to be excited and have your partner be totally disinterested. For me, I had the added complication that he was paying for the wedding so the little costs here and there ramped up his anxiety. My husband also came from a family that didn’t model marriage or weddings so it was all foreign in a way to him. 

If you haven’t already, this is a topic to talk about when you both have the time to really sit and discuss what you want or need from that day and from each other. Even if he doesn’t become more excited, it’s important to make sure you are heard so it doesn’t breed resentment. For me, the wedding was also an expression of love which made it hurt when he didn’t care. For him, it didn’t have all those meanings and was separate from his feelings towards me. My husband didn’t know that was what it meant to me until I told him and vice versa

What worked for me what focusing on sharing my excitement with those who were excited about the wedding.  I’m not going to lie, it sucked at times, I wanted it to be my then fiancé instead but that feeling faded over time. We had had a conversation (like mentioned above) and he told me that he genuinely didn’t have an opinion on a lot of things and it got overwhelming. So I cut back on that and involved him in broader questions, that helped ease his stress level and allowed him to give input where he did have an opinion. If I was really excited about something, I would talk about a bit because I found it important that even if he couldn’t join in the excitement, he could see what was exciting me and making me happy. Kinda a lot of “share the highlights”

The unexpected thing was that as we got closer to the wedding and things started to come together, he *did* start to get excited. I think he said something along the lines of that it was just a theoretical thing that ate up money before and now it was real and tangible lol 

Tl;Dr: it sucks to be in this position, focus your energy on who can be excited with you and try to avoid dwelling on the fact that you wish it was him. Be honest and authentic. Remember that his lack of excitement about the wedding does not mean he lacks excitement about the marriage and being with you.
[nvivcip] (score 2, diepte 1 OP) Thank you so much for this. Incredibly helpful.
[nvgays5] (score 2, diepte 1) Yeah. Like my fiancé is excited to get married, and he’s looking forward to the party aspect, but he couldn’t have cared less is our colors were red or purple, or what song our first dance was to. Or when I showed him two different photographers he thought they were taken by the same person, he didn’t see the artistic difference that I did. 

The only aspect he had strong opinions on was the food, the rest he totally differed to what I wanted.
[nvgp06j] (score 2, diepte 0) Can’t know what’s going on until you sit him down and talk to him about it. But he could just not be a wedding person or have anxiety about being the center of attention or the money. But he should take an active role in the planning since you have both decided to have a wedding (I’m assuming), you shouldn’t have to do it all by yourself.
[nvhmfzi] (score 2, diepte 0) My fiancé does not care one bit about our wedding. He wanted a court house wedding but agreed to do an actual wedding with friends and family because he knew I wanted to. Personally I don’t really care because I know he didn’t really want to do it but did it for me. So my mom and I have done all the planning and it’s still been a lot of fun. If it’s bothering you this badly have a conversation
[nvg74ih] (score 1, diepte 3) I think we can only go by the details mentioned in the post. You made the assumption he doesn’t care about a wedding because he’d prefer to elope. I think it’s fair to make other assumptions about him as well.
[oh5qwhe] (score 1, diepte 3) Maybe try something like this but in your words:

“Hey, can we talk about the wedding planning for a bit? I know the actual wedding stuff isn’t really that important to you, and I really appreciate that you’re trying to be supportive by letting me choose everything.
But when I keep hearing ‘whatever you want,’ I end up feeling a little alone in it—like I’m planning a solo party.
It would mean a lot to me to hear your thoughts, even small ones, because I want this to feel like something we’re doing together.”
[nvijkbh] (score 1, diepte 1 OP) I’ve mentioned it in passing but I think I need to actually sit down and discuss this because it’s bothering me more than I originally thought. He’s excited to marry me, which is great and I’m thankful for that. But a wedding is really 2 families coming together to celebrate a union, I would like a bit of input from his side too. Or at least a bit of enthusiasm and not just ‘whatever you want babe’.
[nvkq4c1] (score 1, diepte 2) Hang in there, I’m sending as much good vibes your way as I can. You’re definitely not alone in your experience ❤️
[nvijcnr] (score 1, diepte 1 OP) Thank you, this is helpful. In terms of the wedding, he knew what I wanted but I think he didn’t grasp the planning process of it all. He’s so excited about us being married, he always talks about our future. But the wedding itself… yeah not so much. 

I want to figure out how to discuss it with him without sounding like I’m ranting. I know it’s just one day to some people, but for me it’s a day I just want to feel beautiful surrounded by my loved ones in a beautiful atmosphere and have a good time. 

It doesn’t help that nobody in his family has really been into weddings, like his sister had a small court wedding for example. So for him, it probably just looks like I’m being extra.
[nvggqj5] (score 1, diepte 2) Same with my fiance… he’s only giving opinion on food and music lol
Also, he’s taking care of the church ceremony once he’s more religious than I am.
[nvg8x09] (score 1, diepte 0) Wanting him to care about the wedding stuff you care about isn’t too much. Talk to him plainly about what you need from him, not about centerpieces, more like support and enthusiasm.
[nvh09un] (score 1, diepte 0) Have you told him explicitly that it's not whether he cares about the wedding details, it's whether he cares about what's important to you? Does he act this way when you talk about the books you read, or your hobbies, etc.? (Do you act this way with his hobbies, etc.?) Wedding planning may not be equally important to both of you, but if *you* matter to him, then he can put in the effort to care about something that's important to you, whatever that is—including wedding planning. So is he showing you he doesn't value the things that matter to you, and that's what's giving you cold feet? 

Especially when you add on to it that it's your joint wedding, so unless literally no one from his friends or family will be attending, he really does need to show up and care about the planning too, just like he would if he were hosting people in your home in the future. And that *does* matter long-term—is he showing you how your entire social life will fall on your shoulders in the future, and *that's* what's giving you cold feet? 

It's great that he still wants to be married to you, and he doesn't have to care *as much* as you do about the wedding. But he needs to step up and show you that he's going to be your partner in things like this, even when you're not both equally invested in the details, just like I bet he would expect you to show up for things that matter to him. If you feel like he's not doing that, considering whether that kind of relationship will work for you is perfectly reasonable. 

And if you are questioning things and need help untangling why and getting to the root of things, please consider counseling (joint and individual).
[nvh7qcy] (score 1, diepte 0) Try not to let it get to you too much. Unfortunately I think it’s pretty common for a lot of men to not be super excited for the wedding itself. There are a lot who do get excited, but not all. My husband was never very excited about it. He’d have his moments where he’d happily chat with me about plans and updates on the wedding… but more often than not he wasn’t. One time he actually asked me to stop talking about the wedding every single day 🫠. We had a discussion after that where I told him my feelings about it how he didn’t seem excited or want to help me out with planning at all, and I at least needed to talk it out with him if nothing else. He expressed how he was happy to listen, but he needed some days where we had no wedding talk. He simply didn’t want to talk about it every single day for months. We came to an agreement and it got better. And I promise, on the day of he enjoyed himself! He had a ton of fun, chatted and danced with me and our guests! 

So try not to let it bother you too much. 

I definitely think it’s worth expressing your feelings to him though. Let him know that his lack of excitement or interest is hurting your feelings. How you wish he’d show  any sort of interest, or at least act like he cares when you try and talk to him about it. Then listen to his concerns too. Is it possible you are like me and trying to talk to him constantly about it?
[nvi1l4a] (score 1, diepte 0) Same. I paid and he was crapping himself and his family were too about leaving their small town for the event.
I thought he didn’t want the wedding but it was just anxiety about being the centre of attention as such an introvert so we had a really small intimate do.
We set the rule ‘if you’re picking you’re paying’ for every aspect of the wedding including bridesmaids etc so I did make a lot of decisions. He was so surprised at how much he enjoyed the final lead up, suit shopping (we left this v last minute) and the day and said it was the best day of his life every half hour and his family calmed down and loved it whilst there and want to go do more themselves now!
(8 reacties met lagere score weggelaten)

