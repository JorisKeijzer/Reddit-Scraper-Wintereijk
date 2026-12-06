# Label-batch batch_0230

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
Schrijf het resultaat naar `batch_0230.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: 14v43jh, 1e3wprk).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 14v43jh ===
SUBREDDIT: r/physicaltherapy
DATUM: 2023-07-09  SCORE: 30  REACTIES: 48
TITEL: The orthotics debate
POST (source_id=post):
Wondering if I can start a friendly debate about orthotics. I’ve run into PTs on both sides of this argument. Some seem to think orthotics are always bad and minimalist shoes are the way to go while others I hear telling patients they need supportive shoes and flip flops are always a no-no etc.  my personal opinion is everything in moderation like the rest of life. If you have structural foot issues I would recommend orthotics unless you are willing to put in the work daily to become a “foot athlete” and see what your results are. I like minimalism for shoes if you don’t have foot structural issues and don’t even mind flip flops (if they fit right! Not the ones that are loose and you have to hold them on with toe muscles). I’ve always had a war in my brain about orthotics and have decided basically it needs to be an individualized decision depending on each patient’s situation and there’s no simple answer just like with anything in life. The one thing that does give me pause with minimalist footwear is I don’t believe humans are designed to walk on concrete and pavement which is what most of us do so I’m all for running and walking and hiking on forgiving surfaces with minimal footwear but for people who work all day on concrete or other hard surfaces I wouldn’t recommend shoes without a bit of cushion just another way modern life isn’t great for us. Anyone have other thoughts?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jrbdhiw] (score 28, diepte 0) The barefoot running/low drop craze caused a lot of injuries. Now it’s swung the other way. The best way is probably in the middle. 

There’s literature out there showing that custom orthotics aren’t needed unless you have structural deficiencies. 

There’s a lot of “runners” out there that overload and don’t train the right way. Getting these people to follow a periodization style of training would fix most of their issues. However they’re very resistant.
[jrax1v4] (score 18, diepte 0) I totally am of the same opinion as you.
[jrbn5x0] (score 16, diepte 0) It depends
[jrb9rz5] (score 12, diepte 0) Sounds like you have it figured out already.
[jrbircx] (score 9, diepte 1) It feels like everyone is releasing these shoes that sit about two stories high. It caused one of my patients posterior tib issues.
[jrbwdl1] (score 6, diepte 1 OP) Thanks for the validation. I haven’t seen anyone volunteer why they have an extreme opinion one way or the other here so far.
[jrbatgf] (score 6, diepte 0) Recently went to a running Rehab course the echoed something similar. Orthotics are a great way to protect, but you also want to build strength. 

My opinion, walk what you can do before pain in small bouts, orthotic the rest of the time. Gradually increase time without but never push through pain. This is just like baseline plan and needs to be adjusted per patient and condition but it really works
[jrbvlc5] (score 5, diepte 2 OP) Yeah a little cushion is helpful when walking on hard surfaces but proprioception really can’t happen with those Hokas and the like. I know a podiatrist who recommended Hokas to runners and I always thought about it but never had the nerve to start an argument with him about it.
[jrbhw16] (score 5, diepte 0) It depends. That’s the thing with healthcare.

With my patients, I want to work on joint mobility, motor control etc and ultimately change what’s causing them pain and improve their gait and function. So… I usually tell patients to wait on orthotics. Most our training in the clinic will be barefoot. There are lots of joints and muscles in our feet and it’s how we transfer force into the world around us. So it’s very important to learn how to do that efficiently. If we get them to a point where they can move better, and utilize their feet better with whatever they have pain with (golf, walking, running, sports etc) and they still need orthotics after that. Say for when they are driving or at the office, go for it.

But it comes down to each individual patient and scenario

Edit:
One of my pet peeves in PT is when a patient comes to me from a podiatrist who just gave them 800$+ custom orthotics. All the hard work we do in the clinic will basically be moot because they with just put those right back on as they leave. Orthotics will act as a brace and limit mobility. Therefore all the great movement and motor learning we can do will go to shit. 

Hence why I ask them to wait to see the podiatrist after a good long enough period of treatment to see if they even still need them. Like I said, my goal is to get them moving better so they feel better. So let’s give it a fair shot.
[jrc7n02] (score 4, diepte 2) Don’t care. 

I can’t tell you how many runners I had that switched to Neutons and had instant issues. 

Most non elite runners need drop for many biomechanical reasons.

Others on this thread have zeroed in on what some of those are. The devil is in the details with literature. Oftentimes researchers draw population conclusions from elite athletes and this is just as wrong as using data from 85 year olds to make treatment decisions for 25 year old athletes.
[jrbw8ks] (score 3, diepte 1 OP) Haha yeah I guess I’m just seeing if there’s anything I’m missing or if people with those more extreme positions are to explain themselves because I’m sure there’s a reason some of my coworkers say “always supportive shoes always and never never never any flip flops”. Of course playing football in flip flops can cause an injury lol
[jrc2p5p] (score 3, diepte 6) They had this weird soft rocker bottom sole and we’re sold as a way to burn more calories with walking.
[jrcufyr] (score 3, diepte 7 OP) Oh I remember that now! They were rocker bottoms yep
[jrbhyiy] (score 3, diepte 0) Personally I say it depends. Orthotics are fine if you're on your feet all day long, but not for running or exercising in most cases. For me another PT recommended mild orthotics so my arch could have feedback with something to be able to take on load as I have high arches. 

I've run in Kinvaras for 11 years since I was a cross country and track athlete in college. The same PT said to ditch custom orthotics as they're rigid so don't allow the shoes to bend where they need to.

I'm more towards the natural point of view, less is more. Ironically one of my teammates wore strictly Vibram 5 Finger shoes. For general purpose no orthotics, but in certain circumstances sure but they need to have enough flexibility, unlike most which are completely rigid.
[jrbunvi] (score 3, diepte 1 OP) A nice concise way of saying what I said lol 😝
[jrcsnjj] (score 3, diepte 0) Honestly I just focus on whether they have a functional foot. Does it pronate supinate appropriately. Are they using their toes?
[jrczvua] (score 3, diepte 0) Pretty much same thinking. 

I think one of the biggest issues people run into when recommending orthotics is trying to correct too much at one time. 

Yeah ideally the patient with a pes planus foot would have an arch that sits where the max arch support orthotics hold it. Will doing that be really uncomfortable to the patient? Probably. Correct minimally-moderately short term and if the patient tolerates them well, then see if it makes sense long term to correct more. 

Same thing for shoes. Don’t let your patients from a typical running shoe to a minimalist or vise versa without a build up period. It’s asking for issues if they do the same load they are used to with drastically different footwear.
[jrevk67] (score 3, diepte 0) There are still PTs advocating for barefoot running? There was good research show, that no matter how progressive you increase mileage, minimalist shoes carry significantly increased risk for stress fractures.
[jrbao7l] (score 2, diepte 0) I haven’t looked since a graduated a few years ago, but if I remember correctly at the time the research indicated that customs were no better than off-the-shelf in terms of subjective pain and function.

My thought is like everything “it depends.” If someone comes in and tells me they’ve used them before with good results, cool by all means go for it again. If someone wants to go down the orthotics road having never tried them before, I’ll usually try a trialing of arch taping and if they feel that has been beneficial I’ll tell them ok cool let’s maybe try something off the shelf for 4-6 weeks while we are also working on X Y and Z and see what we can get. Again, if there’s been a research update the last three years saying otherwise, this is me pleading ignorance. But I’ve never done the “orthotics and nothing else” route, and unless someone comes in already having an order for customs, I’ve maybe one time encouraged someone to pursue a pair of customs over just something off the shelf.
[jrbw0tg] (score 2, diepte 1 OP) Totally agree with OTC versus customs. I graduated 11 yrs ago and the info was the same then
[jrbvw33] (score 2, diepte 1 OP) Yes I think it’s a good short term pain reliever for some patients with the goal of getting out of them and into stronger feet eventually
[jrc1evw] (score 2, diepte 4) They don’t sell the ones I’m referring too anymore. Sketchers was sued over them. 

https://www.ftc.gov/news-events/news/press-releases/2012/05/skechers-will-pay-40-million-settle-ftc-charges-it-deceived-consumers-ads-toning-shoes
[jrbvcn0] (score 2, diepte 1 OP) Good point. I think maybe the low drop only would cause injuries because everyone’s already got tight gastrocs from formerly wearing athletic shoes with a high drop since they were children but this isn’t easy to just fix quickly.  And I definitely agree with runners pathologically overtraining in a lot of cases. It seems like an addiction I’ve had patients that haven’t run in so long when they get pain free they immediately start running three miles every day and I’m like slow down geez! Every other day and progressively loading don’t go straight to three miles. My saying in my head is “runners gonna run” . Can be very frustrating though for us and other people trying to get them to see they can perform better by sometimes running less
[jrcc216] (score 2, diepte 3) I wish Brooks still sold a lower drop shoe. They did away with the pure flow a few years back and that was my favorite. Their flagship models are just too much for me. Have a pair of ghosts which gave me achilles issues. I didn't realize the drop on them was 12 mm
[jrbuqwk] (score 2, diepte 1 OP) Good point on flexibility!
[jrcwpc9] (score 2, diepte 0) My favourite PT answer: it depends!  

With new walkers (infants/toddlers) I'm hesitant to put them in braces too quickly.  Especially the low-tone "mashed potato foot" kids.  They have to develop their intrinsics somehow!  If the instability is enough that it is preventing them from progressing in standing/walking skills, I'll recommend orthotics part-time (unless they're so darned unstable that they are risking injury or can't stand/walk at all).  If I can get away with something like a SureStep SMO that gives stability while allowing for as much natural foot movement and proprioception as possible, that's the direction I like to go.

With older kids/teens/adults and with high-tone presentations, I'm all about the braces.  They do wonders for breaking up tone patterns, pushing folks out of crouch, increasing stability, decreasing fatigue, and decreasing joint damage.  With some kids, in particular, it helps get them from being sedentary to being willing to be more active because it's not so much darn effort just to stand/walk!
[jtnxrap] (score 2, diepte 0) It’s good to consider the evolutionary developments of the human foot and the impacts of modern life when examining gait, foot health, and footwear. 

The human foot is a complex structure containing 26 bones, 33 joints, and over 100 muscles, tendons, and ligaments, designed to support weight, absorb shock, and provide mobility. Evolution has fine-tuned this architecture for endurance locomotion, an advantage our Homo sapiens ancestors capitalized upon in persistence hunting and extensive migratory activities.

However, modern sedentary lifestyles and footwear habits have influenced foot function and health. Chronic shoe use from an early age can limit the normal development of foot musculature and alter the natural biomechanics of gait. Traditional footwear often features elevated heels and toe spring, promoting a heel-strike pattern, which increases ground reaction forces transferred through the lower limbs, potentially contributing to joint degeneration over time.

Further, the narrow toe box of many contemporary shoe designs can lead to conditions like hallux valgus (bunions) and contribute to an imbalance in intrinsic and extrinsic foot musculature. Reduced proprioceptive input due to thick-soled footwear can also impact balance and stability, particularly in older populations.

For individuals with flat feet (pes planus), footwear that offers proper arch support can help distribute pressure evenly across the foot and mitigate discomfort or pathological issues. However, this does not imply a "one-size-fits-all" approach. Footwear should be selected based on individual foot structure, gait pattern, activity levels, and specific needs.

While certain aspects of foot structure may have changed over time, largely due to environmental and lifestyle adaptations, the inherent biomechanical principles remain consistent. Optimal foot health requires a multifactorial approach, involving regular physical activity, barefoot exposure where appropriate, targeted exercises to enhance foot strength and flexibility, and appropriate footwear choices for specific activities.

As always, it's imperative for individuals with chronic foot pain, structural abnormalities, or previous injuries to seek personalized advice from a qualified healthcare professional for individualized treatments.
[jrar0cu] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[jrcxc91] (score 1, diepte 2) I'm pretty anti-flip-flops, but that's from years and years of kids coming in wearing cheap plastic flip-flops and their parents wondering why their feet always hurt and they fall down all the time...  >\_>  2nd least favourite: Crocs.
[jrbjmo1] (score 1, diepte 2) They probably needed more stability and went into a cushion shoe. Or the extra cushion exacerbated their heel strike tendencies. 

Unfortunately most people think more cushion is better. Look at the sketchers lawsuit about those ultra soft shoes for “weight loss” those were money makers for PTs because of injuries
[jrbvqz6] (score 1, diepte 3 OP) Ahhh lots of older patients like sketchers which with fat pad decreasing I can understand but I always mention to them they are a little too squishy and your feet can’t really “feel what to do with the floor” which affects the rest of your body.
[jrc1ss3] (score 1, diepte 5 OP) Oh I see!
[jrcvyf5] (score 1, diepte 4) I really like the memory foam Skechers as a paeds. PT with hEDS and ridiculously high arches + narrow heels (from childhood toe walking...ASD not diagnosed until my 30's...go figure).  I get the ones with super-flexible soles that let me do a lot of floor to/from stand transitions and squatting and kneeling during the day, too.  I don't find any deficits in proprioception beyond what I have at baseline.  Better than a lot of other shoes.  Not as good as barefoot, but not risking all of the toe dislocations of bare feet for me!
[jrc2zo3] (score 1, diepte 1) Can you elaborate on what "the middle" is? What models and types of shoes would represent this? I've got both barefoot shoes (vivos) and traditional running shoes from nike and running in the vivos is still a hit or miss for me honestly. 

Im thinking of getting a pair of a more neutral drop minimal cushion shoe but I'm not a hardcore runner at all and don't know where to look rly
[jrc3yw0] (score 1, diepte 2) I’m a big fan of the brooks line with “GTS”. I’ve worn the current gen of adrenaline for several years.

I’m not really a footwear expert. Frankly the major companies change their shoes too often to stay on top of it.
[jrc52mu] (score 1, diepte 3) agreed, but thanks for the rec regardless!
[jrccse5] (score 1, diepte 4) Saucony used to be mostly 6mm of drop but now I believe they’ve gone to 8-10mm almost across the board. The current gen of guide is nice with 8mm of drop but on the higher end of stability and I’ve found that they settle faster than the brooks.
[jrf1hkv] (score 1, diepte 4) I was about to comment on this. Im not a PT yet (still just undergrad) but I ran in the brooks pure flow for xc and track. It had a 4mm drop, and was relatively flexible while still having torsional rigidity. As a middle distance runner it had enough cusion to do the longer milage stuff, but low drop/ flat enough to speed up and not hit my heel when I needed to. Still use that shoe now for walking around since its so comfortable
[jrc6z4w] (score 1, diepte 1) >The barefoot running/low drop craze caused a lot of injuries. Now it’s swung the other way.

Somewhere near Cambridge, MA Irene Davis just spat out her coffee.
[jrcbd7o] (score 1, diepte 2) Flexibility and mobility are arguably the most important aspects to maintaining a high quality of life. Just ask any elderly patient who's hunched over a walker dragging their feet and then compare them to Arnold or Sylvester Stallone who are in their mid-late 70s.
(10 reacties met lagere score weggelaten)

=== THREAD 1e3wprk ===
SUBREDDIT: r/BarefootRunning
DATUM: 2024-07-15  SCORE: 30  REACTIES: 47
TITEL: Foot pain after 2 months of running in Altra Olympus Via 2.
POST (source_id=post):
So I've been barefoot running for a few years now, then last year I opted to swith to "regular" shoes to be able to run further and more places. 

I fell in love with the Altra Lone peaks for trail running, plenty of toe box space, felt like a second skin, I really enjoy that shoe and could run forever in them. 


Lately I grabbed a pair of Altra Olympus Via 2 for road running, as I was destroying the soles of my Lone Peaks on the road. 

I went for a higher stack height shoe thinking "well this should be great for road" 

At first, the shoe felt about the same as the Lone peak, and then running with it gave me a feeling of float that I never experienced before. Probably due to the front rocker. 

But then, every run, after about 2-3km, I get this intense pain on the outside of my right foot and I eventually need to stop... 

Are my feet simply not loving the max cushioning + rocker? 

I've ordered a pair of Escalante 4 to test a more minimalist shoe again and see it that solves my problems. 

Sucks because I really enjoyed the look/feel of the Olympus... 

Thoughts?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ldat496] (score 48, diepte 0) All that extra cushion does a few things.


1. Yes it prevents blows from impacting your feet as hard but If youre running in a natural form that shoulsnt be an issue, thats why we have muscles and tendons.


2. If there is arch support in that shoe, is causes your arch muscles to not function to support your foot, which makes your foot muscles weaker over time.


3. All that cushion makes your foot muscles work HARDER to try and support your foot.  This is because of the increased time requires for the muscles to stabilize before your foot is ready to push or lift off again. If your cadence is fast and your foot muscles aren't ready that might be causing pain. Like running in soft sand or snow, your feet get tired faster likely leading to more injury potential.


The escalante 4 aren't going to fix the problem, but you might be able to get a few more miles before you get foot pain.  this is the reason I stopped running in Altras.  6 miles in and my feet hurt immensely. Those shoes are exhausting.
[ldau6wi] (score 16, diepte 1 OP) I feel like I knew this already... thanks for the reminders... those makes total sens. 

I went on a proper barefoot run the other that and althought I was much slower, I didn't experience any pain. 

I used to run in Vivos for a while and when I switched to the Lone Peaks, I did feel that I could keep going for much longer. But maybe I should look into less and less cushion once again.
[ldbe0pv] (score 9, diepte 1 OP) Most people in other subs have no barefoot running experience or background so they usually just end up advising me to try a different maximalist shoe.
[ldatpfa] (score 8, diepte 0) Just tossing it out there but I've recently trashed two max cushioned styled shoes because of the pain I had in my arches and ankles after a few months. I'm now back to using a more stabilized shoe and the pain is just about gone.
[ldd72yx] (score 7, diepte 2) I don't think that's true. The cushion reduces force, because when running the force on your feet is greater than your weight.

As an extreme example, imagine if you jump from 30ft onto a concrete surface, vs from 30ft into a foam pit, the maximum force applied to your body greatly varies. And it's definitely greater than 1g, where you're just standing on a surface. One likely to injure, the other one not.

Cushion on the shoes is like a foam pit for your feet.

  
Disclaimer: I run in minimalist shoes, lots of cushion isn't necessary.
[ldbbof0] (score 6, diepte 0) Cushion always eventually leaves me in pain. I can run in escalantes and lone peaks for my longer runs, but I “train” and run casually in vivos. I tried to love modern running shoes for ages, I just kept getting hurt again and again, lower stack altras are the best middle ground for me but I’d still avoid wearing them all the time, only when my feet are really beat up or I know I’m running 20k+
[ldbfpwo] (score 5, diepte 1) Same. It’s a fad that will die out. I wasted a shit ton of money going down the r/runningshoegeeks rabbit hole.
[ldatwqu] (score 5, diepte 0) Why not go for sandals or idd the escalante 4?

The Via Olympus is the most cushioned shoe by Altra probably
[ldbf9x9] (score 5, diepte 0) Soft high stack shoes like that have always fucked me up on any run longer than 3 miles. It seems like they exasperate any imbalances in your gait because there’s so much foam to compress unevenly, and with less responsive foams, you just end up fighting the shoe. It’s a stark difference to something like a Torin that at least has a hint of ground feel and snappiness.
[ldav0in] (score 3, diepte 1 OP) I'm keen to see how the Escalante 4 feels! 

I ran proper barefoor for years, but eventually ran into a few problems (route choices, weather dependant, speed) 

Then I ran in Vivos for about a year, which solved the first two issues but speed/fatigue was still suffering. 

Then running in the Lone Peaks has been great for me personally. The EGO cushion eventually becomes super dull which honnestly makes me feel like I'm running on a hard surface and my feet seems to love that. 

I've never really considered sandals... the weather here in Canada would only allow me to run in those for a few months out of the year...
[ldbwutk] (score 3, diepte 2) Hey northern brethren. I’m from Maine and I run in sandals 9-10 months out if the year. Toe socks and a waterproof tabi do the trick for the cold
[lday1u0] (score 3, diepte 0) I had the same experience earlier this year. About 2 years in to barefoot style sandals and I figured a cushioned shoe might be good to mix in now that I’m marathon training and increasing mileage relatively quickly. 

I bought 2 pairs of altras (timp 4 for trail and provision 7 for road) and every time I wore them my feet were miserable 10 minutes into the run. At first I thought it might just be adjusting to the cushion, so I kept trying them every week or so, usually for short recovery runs. I got trapped in a cycle of pain -> wear altras for cushioning -> more pain and rest day(s) to recover. I only put about 40 miles on them combined but they crippled me with shin splits for 6 weeks until I recognized they were the problem. No issues since switching back to my earthrunners full time, even with increasing volume and adding speed sessions
[ldaxh4e] (score 2, diepte 2) I have escalante 4s and escalante racers, the 4s were really uncomfortable and stiff in my opinion, the racers were much more comfortable.  I use the 4s for mowing the lawn now, and the racers for when I want to do really hard sprinting.

But long distance was making my feet sore, so I actually switched to some old worn out merrel vapor gloves for a bit and when my feet felt better I eventually just switched to unshod.
[ldbsvzu] (score 2, diepte 1) On point 1 - it absolutely does not lower the impact force on your feet. It *can't* do that. Your full weight is still hitting the ground every step.

The idea behind the cushioning is that it will spread out the force over a longer period of time. But your foot touches the ground for such a little duration that that effect can only be negligible.

The better way to attenuate force in that way is with your whole leg from your toes/forefoot all the way up to the muscles in your butt.
[ldea11z] (score 2, diepte 1) what did you switch
[ldda6ec] (score 2, diepte 3) Which ones do you like?
[ldbzfwc] (score 2, diepte 3 OP) Good to know that!! Well done.
[ldaw5v8] (score 2, diepte 1 OP) Hey! I appreciate your comment, but I will say that I did properly explain that I did use to run totally barefoot for years (5 years) before trying on minimalist shoes. My form is still great, I still enjoy running barefoot once in a while, but I am looking for something with protection + a little cushion to keep me going longer and faster.
[ldbg4j4] (score 2, diepte 2) I’ve been running in Escalantes for a year and they have been magical for me.
[ldbgls1] (score 2, diepte 2) Hopefully they work out better for you than they did for me! I finally just gave up on traditional shoes completely since it was like a never ending cycle of injuries and made running so frustrating.
[ldb6p7x] (score 2, diepte 0) Kinda odd to be asking about maximalist shoes in the barefoot running sub, regardless of your history running barefoot. Not saying it's unwelcome, but maybe you'll get better answers in r/trailrunning or similar?
[ldc1r21] (score 2, diepte 0) This is all based on my personal experience but it's kind of how I've understood the process. 

Also I can only run sporadically so it might not be the same for you. I'm in school full time and it's tough to juggle life with running in the mix for portions of the year right now. 

My feet "change" and my entire gait changes when I can run a lot. I get more balanced and even Left to Right. But also, with enough running, the way I walk is different. 

The other thing I've noticed is the way I walk in conventional/cushioned shoes is different. If I'm not conditioned to run then I get some mild knee pain after extended to wear + ankle pain. If I AM conditioned to run the knee and ankle pain starts very quickly but not as fast. 

So to summarize; I think you kind of run in a cartain way and that way depends on the shoes. And if you change the shoes then the way you run hurts becuase your body is expecting one thing and getting something else.
[ldc3qxo] (score 2, diepte 0) Torin’s maybe might be a better choice for extra cushioned road shoes from Altra. They have a good amount of cushion but I wouldn’t say it’s excessive. You can take the insole out for slightly less cushion too. I haven’t tried Olympus, but they look very beefy to me. Cushioning looks excessive compared to barefoot trainers or Lone Peaks
[ldc6msb] (score 2, diepte 1) Yeah I wear barefoot shoes/sandals all day and runs longer than 5 miles or so I'll wear escalante 4 or the torin, both of which I really like. It is pretty cushioned though, but definitely not as much as the Olympus. I much prefer Altra over Topo (a crowd fav seemingly) because topo has mild support and significant toe spring which I find the altras do not, even though they are a touch narrower. The toe spring kills my plantar fascia
[ldd01vu] (score 2, diepte 2) Same as me really, I rotate between Torin’s and Escalante Racers for running, and in everyday life I’m either barefoot or wearing Vivo barefoots.
Never tried Topo, went straight for Altra and haven’t regretted it
[ldcarqc] (score 2, diepte 0) I’ve tried a lot of the altra road shoes and my favorite by far is the escalante racer. It has a wider toe box than the standard escalante (regular uses normal foot shape and the racer uses original foot shape), a lower stack height, and is very light. It certainly isn’t a “barefoot” shoe but it offers many of the features of one but with a moderate amount of cushion. For me it is the best of both worlds. I go barefoot or wear minimal shoes except while exercising, in which these give me a little more cushion.
[ldcx15f] (score 2, diepte 0) The green/white one?! 😂 Wtf? That's insane!
[lddct0w] (score 2, diepte 0) What a hideous shoe (bottom shoe).
[lddf9id] (score 2, diepte 0) Not sure how anyone would forefoot or even midfoot strike in those shoes.
[ldf33tr] (score 2, diepte 0) I feel the same about my Torins, got them to make road running easier but it isn't. Still love my LPs.
[ldf78au] (score 2, diepte 0) Try out the escalate racers! I've been wearing them for years!
[ldfp8ld] (score 2, diepte 0) That particular shoe is almost as far from barefoot as possible.
[ldikrl0] (score 2, diepte 1 OP) Lone Peak 7s! Freaking love them. My all time favourite shoe. 

I just received the Escalante 4 I ordered. They seem promising. They feel very similar to the Lone peaks.
[ldjyfg2] (score 2, diepte 2) Gosh, they do have a bit of wear on them right? Cause they look SO thin compared to the bottom shoe. Would be funny to take the Pic with some vapor gloves or similar too
[ldjzoyg] (score 2, diepte 3 OP) They do! Had them for almost a year now. A few runs a week with them.
[ldjek9c] (score 2, diepte 0) The rocker on the olympus is HUGE,  I got a pair on sale and had to return them.  With a rocker like that you are just rolling, almost tripping over your feet.  You are most likely landing very hard in them and don't realize it because of all the padding.
[lddr74f] (score 1, diepte 3) Cushions in the shoes *are not* like a foam pit for your feet.

A given mass falling from a given height has the same amount of energy regardless of what the mass impacts. An object moving with a given force needs and equal and opposite force to stop that force. That's conservation of energy. Foam literally cannot reduce the amount of force that is applied in an impact. That would be a violation of physics.

The difference between and object hitting concrete and a foam pit is how that energy is handled.

The difference between hitting foam and hitting concrete is that foam 'breaks' way more easily. Or rather, it squishes and concrete doesn't. Even if it's easy, squishing foam takes energy. So when an object falls onto foam, some of that energy the object has is absorbed by the foam being squished.

Which is what cushioned shoes are sold as. 'The principle' of it. But a foam pit and a pair of shoes are different things.

Foam pits are often several feet deep and are resting on top of trampolines below them. It takes *feet* of foam to safely stop a fall.


Okay so what I was originally talking about is... take a high speed video of a big object hitting concrete and the same object falling into a foam pit. Measure the time from when it first makes contact to when that object's downward motion stops. The duration measured for the object falling into the foam pit will be significantly longer. *That* is what I'm talking about. A foam pit saves you from a fall because it attenuates the applied force over a longer period of time/distance.

Applying that back to shoes: There is not enough foam in any shoes to mimic the effect seen in a foam pit on a scale that is useful. Think about that same test, between a pair of sandals and a pair of maximalist shoes. I'm sure there is some different in attenuation, but it's not going to be a big difference. There just isn't enough foam to arrest much force. And I would go further and say that you *don't want* running shoes like that. Imagine having to keep your foot on the ground longer each stride. It would be like running in sand, but all the time.

But another thing you get at in your post is about variance in force. You are right in that the total force *can change*, but those changes don't come from your shoes. They come from your running form. Your legs, feet, and butt are much better at attenuating the force of your stride than any pair of shoes ever can be. Even better, they are very good at storing energy to be released again, letting your run more efficiently.

I would also point out ahead of time that the impact force, and the perception of impact force are different things. Cushioned shoes may feel like they're absorbing forces, but they are tricking you. They make it comfy to endure higher impact forces.
[ldgmkic] (score 1, diepte 4) >A given mass falling from a given height has the same amount of energy regardless of what the mass impacts. An object moving with a given force needs and equal and opposite force to stop that force. That's conservation of energy.

Yes, all correct.

>Foam literally cannot reduce the amount of force that is applied in an impact.

But it can reduce the *maximum* force that is applied to whatever is above the foam. Which is very important for the person who just jumped 30 feet. Yes, because it attenuates the applied force over a longer period of time/distance, but the point is that it prevents injury to the person.

I agree that foam isn't the proper solution for running, just arguing that foam CAN prevent an injury in principle.
[ldh79te] (score 1, diepte 5) agree with you 100%.

Ive been trying to use low or no drop shoes for a while now. Used a high drop shoe the other day for a run and it felt like crap.

Felt like I was forced to heel strike, whereas with altras I run normally.
[ldhamnv] (score 1, diepte 6) Yeah, the full foam+rocker shoes look horrifying to me. My go-to for trail running is Altra Superior 5s. I've been tempted to try full barefoot, but I'm worried I'll break a toe in the rare occasion that I trip on a rock.
[ldecw4l] (score 1, diepte 2) Not sure what you're asking specifically, but I switched from escalate racers over to merrel vapor gloves.  Then I tried out xero genesis sandals and got a nasty blister where it was rubbing on the inside of my arch and ended up running home barefoot.

I realized maybe just going unshod was best and I worked toward that goal.
[ldbqd85] (score 1, diepte 2) Same here and I can't afford it. Lesson learned. Sticking with the ugly lol stabilized shoes and minimal cushions
[ldazvur] (score 1, diepte 1 OP) That's some very good insight. 

I'll say goodbyes to the Olympus then... 

I'm hoping the Escalante will feel like the Lone Peak. At 24mm stack they aren't suuper high. I'll try a run on two in them and see how they go... 

But yeah, this all reminds me of why I went barefoot years ago... 

It's also mindboggling to go to run clubs and see nearly everyone in regular shoes. Had me thinking that I should just transition back to regular shoes but... perhaps minimalist/barefoot is the way.
[ldd62lj] (score 1, diepte 2) Escalante 3s are my gotos for long runs, they strike a good balance between force absorption and ground feel / stability.

I still run in vivos religiously for my speed work / threshold though, somehow pushing at a higher pace in cushioned shoes completely fucks up my feet blood flow to the point of them getting numb :/
[ldeal3l] (score 1, diepte 1) any closed shoes you’ve used?
[ldeabd7] (score 1, diepte 1) why for longer distances?
[ldemtwj] (score 1, diepte 2) My feet aren’t strong enough yet
[ldfleu4] (score 1, diepte 1 OP) Yeah I'm glad I asked around, this seems to be more common than not. The answers I got from my regular shoe wearing running friends was "just keep running in them, all shoes hurt for a few weeks"... doesn't sound like a good time to me, it's already been 2 months of trying them out.
[ldibyji] (score 1, diepte 0) What are the top ones, older Lone Peaks? If so I want to track those down. I would look into the Altra Superiors. They look similar to your top shoe and they seem to be the best balance of zero drop with minimal cushion. I’ve had three pairs of the superiors as I was pronating from the cushioning in the newer Lone Peaks.
[ldqdljr] (score 1, diepte 0) those makes total sens.
[lzu5jlg] (score 1, diepte 0) I own a few pairs of the original Altra Via Olympus, they definitely fucked the the Via Olympus 2. The midsole is alot more narrower compared to the original and the heel feels more thin and less cushion support. My right outer foot get's pain as you described. It's a shame that when a shoe works they decide to release something new and fuck it up.
[mr5b8ob] (score 1, diepte 1) What's a good alternative to the original Via Olympus? I almost bought the Escalante 3 and chickened out.
[mrkazhj] (score 1, diepte 2) Next week I'm trying on the FWD Via, apparently it's the original foot shape with a 4mm drop, which should accomodate the mid foot a bit due to a dip. I will see how it is and report back. I was about to purchase a pair of New Balance 880 V15 in 4E but pausing that for now.
(1 reacties met lagere score weggelaten)

