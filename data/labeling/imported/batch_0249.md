# Label-batch batch_0249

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
Schrijf het resultaat naar `batch_0249.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1dkszgj, 177nn21, 1nz7tio).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1dkszgj ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2024-06-21  SCORE: 60  REACTIES: 46
TITEL: Foot pain: what’s normal? 
POST (source_id=post):
I always hear people talk about how “my feet hurt, I’ve been at work all day” and such. 

I say this. But I mean my feet BURN. They ACHE. I am NAUSEATED. I’m almost in tears after an hour. Like I’m wearing heels filled with nails and rocks. 

How bad do normal people’s feet hurt? How do you communicate that your feet don’t just ‘hurt’ like everyone else. That no, I’m not sitting down just because “my feet hurt,” I’m sitting because my feet HURT

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l9k9jws] (score 26, diepte 0) I remember when I was young and my feet would just ache from standing all day, and it’s a very different sensation from the raging pain of plantar fasciitis. But it’s hard to describe the difference or make people understand.

Do you have any idea why your feet hurt, beyond fibro? Mine got so bad I finally went to a podiatrist. Turns out I had plantar fasciitis, plus arthritis and a heel spur in one foot. I changed my footwear, including recovery slides while indoors, and got a two month course of a prescription anti inflammatory. What a difference! Sometimes the pain is actually treatable. I hope that’s the case for you this time.
[l9k97r1] (score 14, diepte 0) I have neuropathy related to my fibro. I take gabapentin and I function like 50% better at least, it significantly helps.
[l9kg8rd] (score 13, diepte 0) I tell people it feels like I am perpetually walking on legos. Or that there are legos embedded in my feet.
[l9kfylk] (score 7, diepte 0) I also get a kind of burning pain in my feet that is different from my neuropathy, but often combines with it. This only started after I got COVID, which seems to have really irritated my lymph system. It happens every time I'm ill now or if I'm having a flare up. I describe the neuropathy as tv static combined with a feeling of uncomfortable sewing or tightness at times, whereas the pain in my feet is like having hot needles drawn through them.

In terms of what is normal, due to the nature of the condition, there really isn't a normal unfortunately. (A shitty answer I know) But you're definitely not alone in experiencing this type of pain. I don't think I have the high level that you get, but I understand what you're going through. There's several ways that might help you get relief, and others might have more insight- and if you've got a good doc, they might have some insight- but here's somethings I do that might help you as well 

When they start hurting, I try to rest them as much as possible. I sleep with a pillow elevating them and sometimes ice them or apply a hot compress. Standard anti-inflammatory meds like Motrin seem to take the edge off most of the time.  Sometimes I will try to roll out any muscle cramping with a tennis ball which garners mixed results. 

My big recent game changer is that we're getting new furniture in the library I work at so some of us took the old stuff to use in our offices. I nabbed a footstool today that sits right about the level of my work chair and extends the surface I can sit on like a recliner or lounge sofa. My feet were acting up and sitting down with my feet up at that level was magical✨ The pressure relief for my knees and feet was 🤌so good. 100% recommend footstool/elevation.

I've recently started a sort of modified anti-inflammatory diet, but Lord knows if that will help. Also have been considering getting one of those foot bath bubbler things. My Mom's a doctor and I remember her having one when she was still in general practice and on her feet all day (she also has fibro), and that did seem to help.
[l9klav4] (score 3, diepte 0) At 15 years old, my feet were basically as flat as a 60 year old’s, to the point where the doctor said if he hadn’t saw me and only the chart, he would have thought that.

For me, it’s a different kind of hurt. It becomes really painful if I’m walking for a long period, or if it decides to go flat for 💩 and giggles and hurts to the point where I’m hobbling and need a cane to get around because I can’t put pressure on it.

Also puts a ton of stress on my calves, can get really bad Charlie horses if it gets bad enough.
[l9llxo4] (score 3, diepte 0) Wow, I get this! Every time I mention to one of my many medical people, they give me blank stares. They're decent folk but I get the impression they have no idea what I'm talking about. The pain can be excruciating. I liken it to walking barefoot on large gravel or sharp rocks.  Sometimes I can hardly walk at all because of it. 

I've gotten some relief from it by soaking my feet in a small tub with a quarter cup of Epsom salts, but it's usually only temporary.  I also have these massage sticks that I use where I basically beat on the soles of my feet. That also can help but again, it's usually only temporary.
[l9mapdz] (score 3, diepte 0) I was a server at one point in my life. For me, it was more like a throb at the end of the day. My feet had their own pulse and it was loud. There was also a noticeable fatigue not unlike a workout muscle fatigue. 


Now, I get random stabbing pains that are more like someone grabbed a pencil and jammed it in. I also still experience the foot fatigue from time to time, but the feeling is completely different from my nerves being pissy.
[l9o70me] (score 2, diepte 1 OP) So far no idea. My physiatrist said it could be my hamstrings (??) physical therapist said nerve tension. It seems like people just add it to the problem list and shelf it for another time.
[l9oqwgw] (score 2, diepte 2) Go to a podiatrist. They can give you exercises, sell you orthotics, and make suggestions about appropriate footwear.
[l9khbwj] (score 2, diepte 0) I have bad feet pain and I have fallen arches. I have to wear good shoes with thick soles and good arch support. Even my flip flops have arches. I can't wear any kind of heels or pumps. No flat sandals or flip flops. My feet will hurt bad if I stand or walk for too long
[l9kp77x] (score 2, diepte 0) I get somewhat the same thing, when laying down, the soles and/or the top of my feet will hurt like something is stabbing at a nerve and stretching, massaging, warm water soaks don't help at all. I don't think my pain gets as severe as yours seems too but I can relate to it. As far as I know, it's all fibro related because, other than anemia, I've not been diagnosed with any other pain causing conditions.
[l9lehq3] (score 2, diepte 0) I've had no treatment for over 2 years only a MRI scan on my foot. Somehow I got a injury, subcondral liaison of the talus bone and it's now affecting my other foot. Been hobbling around with aches and pains all over my body and it's like I'm disabled now.
[l9o7kpv] (score 2, diepte 1 OP) Out of curiosity, can you straighten your legs and raise them up more than about 45°? It’s a fan favorite for testing my hypermobility. Absolutely EXCRUCIATING. Burning, achey, and stretchy sensation localized around my feet/calves but can’t tell where. 
I have a tendency to confuse doctors with it.
[l9o7y4v] (score 2, diepte 1 OP) I think I need to visit a podiatrist! Does plantar fasciitis get worse over time? I remember when I was like 17 (4 years ago) and my feet would be fine until around the 3 hour mark. Now I’m lucky if I get 30 minutes.
[l9m1fo8] (score 2, diepte 0) I have neuropathy in my feet as well. These symptoms sound similar to me. Maybe a referral to get your feet looked at would help. www.orthofeet.com has good shoes for nerve damage.
[l9o8mqi] (score 2, diepte 1 OP) Sounds disgusting? But I’m intrigued
[l9now6q] (score 1, diepte 1) Your mom should be an expert on this. Would love to hear what she thinks.
[la3zxct] (score 1, diepte 1) Yes! Walking on legos is an apt description for me. Thing is, it’s bilateral for me and gets better with movement, so I thought it was Rheumatoid Arthritis, but my new rheum believes it’s still fibro. My last Covid infection made it a lot worse.
[la4wzy5] (score 1, diepte 2) Mine as well; if I can manage to keep walking it will eventually go away or if I simply just stay off my feet and wait a bit it will stop hurting. It'll happen whenever but will always happen every morning. I'm trying out wearing compression foot sleeves at night to see if they help any.
[l9kvtq6] (score 1, diepte 0) Heel pain and tops of feet
[l9l2bwz] (score 1, diepte 0) For me that is the normal. For the average person, their feet don't hurt. If they really do hurt, it's akin to stubbing your toe and it's soreish in that one spot for a few hours. It's something that passes without them doing anything.
[l9landg] (score 1, diepte 0) See a foot doctor. You could have just plain plantar fasciitis. If treatment for that doesn't help, it might just be fibro. Even my foot doctor says "it could just be the fibro" which really sucks, don't get me wrong. 

I've had the absolutely nauseating foot pain. They never really burned, it was just a constant like I had been standing barefoot on textured concrete all day and I was in severe pain. I was working somewhere with a concrete floor. And then I stopped working there. And my pain hasn't come back that severe. But I learned I have equinus in both feet/legs so eventually I will have the pain again.
[l9lcpfc] (score 1, diepte 0) The pain for me is like as if I've run 20 kilometres on hard pavement in bad shoes, but I've only walked around normally that day, less than 5000 steps in good shoes like Asics. The impact of the ground makes it worse.  

What makes it really chafe is that walking is my favourite thing to do and I can't do that anymore. I used to walk 10000 steps a day.

Would love to know what works for the pain!
[lchi3k8] (score 1, diepte 1) I have this lesion on my talus too. Are you going to get treatment for it?
[lchorl4] (score 1, diepte 2) Waiting to see orthopaedic specialist in early October. It's affecting different parts of my body because it's injured and putting strain on my arms and knees .
[l9lfprw] (score 1, diepte 0) When walking any distance it can feel like shards of glass are being jabbed into the top of feet. Awful pain. Turns out I have bone spurs on top of my feet and fibro just makes it worse. I found some shoes that are mostly mesh on the top and the surrounding area with good support on the bottom and they helped tremendously!
[l9pdjm9] (score 1, diepte 2) Interesting. That'll give them something to talk about! I've been fortunate to maintain some level of flexibility and can get my leg fairly vertical. I have to be careful doing it though because I have lower back disc issues and I'll hear it start to popping and not it a good way.  I do get the burning sensation and what not you describe but that's usually as a result of not stretching enough due to prolonged downtime when one or another of my pain conditions is acting up.
[l9lmc60] (score 1, diepte 0) I'm mostly lying down all day and feet still ache (diagnosed moderate mecfs and fibro), I walk ~350m if I go outside for an appointment (2-3x month I walk 1000m with my carer) and my feet still ache/sore like I've been on them all day (not burning yet but will escalate if I don't watch myself and pace better). Also happens when I just sleep bad and eat something that doesn't agree with me. Is this fibro too?
[l9lmn1i] (score 1, diepte 0) I have pretty severe Plantar Fasciitis, Neuropathy, and Small Fiber Neuropathy. My feet hurt like hell most of the time. From horrible, searing, icepick-stabbing-through-my-heel pain, to burning, numbness, tingling, and intense stinging sensations. I live in Arizona and have been stung by actual scorpions several times in my life. The electric stinging pains feel the exact same. I can't tell you how many times I've yanked my shoes off, and started tearing my clothes off, thinking I had scorpions stinging me! Lol. The horrible heel pain and numbness is really awful though.

What kind of shoes do you wear? Have you ever considered getting custom inserts to see if that helps the pain? You might be able to get insurance to cover prescription orthopedic inserts. Just a thought. Something to look into that could give you some relief.
[l9lnzq7] (score 1, diepte 0) The bottoms of my feet burn relentlessly constantly, they’re cold or either hot, but it’s worse if I’m stood on them without moving like in a que then it feels like all the bones are broken,
 It’s my worst symptom..
[l9lofzu] (score 1, diepte 0) Plantar fasciitis is BRUTAL agonizing pain. It feels like every step, thousand sharp long thick needles are being rammed into the bottom of my heels. Then when can finally ice and elevate feet, it's THROBBING stabbing pain and no position is comfortable for long. It wakes me up and keeps me up when flared. I limp and tiptoe around, and all activities are then even MORE reduced while flared.

People don't tend to be able to understand if they don't have the experience. One nurse said hers is far worse than labor!

Also have a bunion protruding on one foot that is painful as heck and makes it hard to find shoes that fit well enough to not cause more pain. 

I think I understand your experience. I'm so sorry you have feet pain, it is truly maddening and excruciating!!!
[l9or3xl] (score 1, diepte 2) Yes it does.
[ld4vnai] (score 1, diepte 2) I have experienced a lot of fluctuations with it. Steroid injections really helped with one foot, have tried various PT and tools like the rollers you can use while sitting at desk etc. Quality shoes a must now - no longer a shoe hound!
[l9lrogj] (score 1, diepte 0) I get fibro cramps in my toes and surrounding area...I literally won't be able to move my toes or foot...I have to massage it out..feels like a charlie horse...but worse... because it will move from my toes to the center of my foot(on the bottom)..
[l9ls7mg] (score 1, diepte 0) My feet are the main issue with my fibromyalgia. I used to stand at my job which I had to leave because I developed a chronic foot pain problem which was increased by fibro. I now have pain and stiffness, tingling and no feeling at times in my feet chronically. It really sucks. You may have foot issues that Fibro makes worse :(
[l9m8xo3] (score 1, diepte 0) i work 9 hour days and it feels like ive stood on a hot plate the entire time. as well as my shins. my shins feel like theyre on fire, and my bones feel like theyre being stabbed with a hot knife. have you tried wearing compression socks? thats the only thing that’s helped me, as well as investing in a good pair of shoes.
[l9mfmoh] (score 1, diepte 0) Have you seen a podiatrist?  There are foot issues associated with Fibromyalgia.
[l9mj2mu] (score 1, diepte 0) When my fibro first started to manifest it started with foot pain that took me from walking many many miles a day recreationally to not leaving the apartment for days.

I do not know if any of this advice will help you alleviate the pain but what’s helped me is self-massage and acupressure points. Just look up foot pain acupressure. It might not help you but it’s worth a shot.

In terms of articulation I find it useful to call fibro pain “body migraines” so as silly as a “foot migraine” sounds it gets the point across.

I’d also explain that fibromyalgia not only causes pain but intensifies your perception of it. I usually say it makes a 2 feel like a 5 or 6. The scale is dumb but it’s a tool to make people understand the gravity so it doesn’t need to be accurate to your truth. What matters is you get the point across.

As wretched as it is to say and hear, you’re going to have a lot of people who don’t understand.

A few months ago I had to sit down in grand central station. There are no benches or chairs in the main concourse so I sat by a wall out of the way. I had been walking all day and felt like I was about to pass out.

A employee told me I wasn’t allowed and would not relent in the pressure. I explained politely and clearly that I am disabled and have fibromyalgia. Eventually I had to stand and move on I lost my composure and didn’t yell but said loud enough that it echoed clear throughout the concourse “God forbid a disabled person sit in this god forsaken city, put some fucking benches in!” And stormed off. He looked suitably ashamed.

I’m laughing about it now and I only tell you this to offer some solidarity and hopefully catharsis. I know we can’t always express our frustration and justified anger but my wish is that you know sometimes we can and even should. 

We can’t fly off the rails but sometimes the clear concise bitter truth with a dash of profanity is louder than any meltdown.

I wish you freedom from your limitations my friend
[l9mwbxx] (score 1, diepte 0) I don’t know, mine are in constant pain. In fact my pain started in my feet. I’ve been to a multiple podiatrists and they always just tell me to buy $200 shoes and orthotics. Wearing supportive shoes/orthotics helps but they’re still in a lot of pain, I’ve just kind of accepted it
[l9mzyuh] (score 1, diepte 0) Hey, I would say that's pretty common for neuropathy sufferers. I was told it GOUT despite avoiding all dairy products and shellfish for most of my life! But yes, it's like walking on hot coals with razor wire in between.. Foot soaking helps me, but only sometimes. Fibro is so fickle; I understand what you are going through :(
[l9nl3f5] (score 1, diepte 0) Sounds like something else is going on. You should see a podiatrist and if they can’t find anything, get tested for neuropathy. Neurologists usually do an EMG/NCS and if that’s normal, a punch biopsy to test for small fiber neuropathy. The sensations you describe are unfortunately common. I take lyrica, oxcarbazepine and nortriptyline to manage mine.
[l9o8exa] (score 1, diepte 1 OP) Physiatrist did bring up a punch biopsy. I’ll talk to my mom about her experience- she needs one and has taken lyrica too. We both need to be thrown down the garbage chute
[l9nmyt3] (score 1, diepte 0) My feet only hurt with bad cheap shoes that have zero support. 

(I don’t have fibro)
[l9nog77] (score 1, diepte 0) I have neuropathy in my feet. It hurts all the time regardless of if I’ve been standing. I take pregaba for nerve pain, I’ve had this pain since I was pregnant 30+ years ago. I was a waitress for a very long time and the pain of being on my feet is nothing compared to the the nerve pain I have now.
[l9nwzh2] (score 1, diepte 0) I can best describe my normal foot pain as having something wedged between the bones across the ball of my right foot. I also get cramps in my toes.
[l9o120c] (score 1, diepte 0) Mine feel like the bones are actually broken, causing me to hobble.  I also think, via seeing othes with similar, that the cramping and such that goes with fibro is literally warping my feet.  My toes are almost perpendicular to the front of my feet.  One doc says they're disconnected from the joint completely, and the only surgery they can do will leave me with "floppy toes".  For cramps, though, I use a mix of vinegar, honey, garlic, and ginger.  A swig of that when a cramp hits, it'll ease rather quickly.  If you put some in your water bottle and drink throughout the day, it can create a long-term relief.
[l9oli6p] (score 1, diepte 2) Once you get used to it, it's kinda like a sweet vinaigrette.
[l9omy68] (score 1, diepte 0) I stopped wearing heels when we got sent home when Covid first started and I’ll never go back to wearing them. I wear cushioned slides indoors and never ever go barefoot or my feet will absolutely kill me. When I go out, I wear Nike slides or good sneakers (Hoka, etc). Shoes with a very slight wedge work the best - it’s what the podiatrist recommended.
[l9p3nny] (score 1, diepte 0) My feet do not hurt.
(1 reacties met lagere score weggelaten)

=== THREAD 177nn21 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2023-10-14  SCORE: 87  REACTIES: 46
TITEL: Anyone have pale/purplish feet?
POST (source_id=post):
Does anyone have feet that get pale/purplish when cold and red when standing along with excessive heel pain? I've had this for many, many years and wondered if it's a symptom or unrelated. I know about Reynauds and PAD (i do not have this), just seeing if I'm alone.

I don't have a diagnosis, but 2 docs have agreed it seems highly likely.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k4u17gs] (score 48, diepte 0) POTS causes this (blood pooling) for my daughters' and I. We also feel and see it in our hands. My youngest (10) has her feet turn deeper red when she showers as she likes it hot, has to have a stool to sit on in there as well.
[k4u8bwg] (score 37, diepte 0) Was told I have reynauds and that it is a comorbidity
[k4ub9lo] (score 31, diepte 0) I Do. I have POTS and RAYNAUDS
[k4u1ype] (score 21, diepte 1 OP) Omg, I just looked up the symptoms of POTS and I have every single one except the dizziness upon standing. I almost cried. Thank you for your comment.
[k4usbli] (score 12, diepte 3) Yeah I didn't get dizzy either. I did start swaying though lol. The poor nurse was getting ready to catch me and I was like "oh no don't worry this is normal. I'm just a sway-ey person" (It wasn't normal)
[k4uf0wg] (score 10, diepte 2) My cardiologist diagnosed me with POTS (which I already suspected I had) based on the 10 minute standing test. I don’t get dizzy.
[k4u8oi7] (score 8, diepte 0) Yeah... I always assumed it was raynauds... although I have POTS type symptoms too.
[k4w285r] (score 7, diepte 4) I’m Patrick Sway-ey too
[k4ur106] (score 7, diepte 0) Yes. My feet and legs get purple-ish when standing for a while. I also have Reynaud on hands and feet, but usually not at the same time as the purple legs.

My purple legs are “weird” as, according to my dermatologist, the pattern isn’t always the same or consistent and seems to have features of different things, usually mixed together. I often get a livedo reticularis pattern, particularly on my thighs (and arms), but my knees and below seem to fit more with BASCULE syndrome. They’ve had me do blood tests to rule out various, serious things (AI and clotting disorders) before making a final diagnosis. I should have a definitive answer in a month or two.

I don’t have POTS.
[k4u2pv8] (score 6, diepte 2) My girls don't get dizzy... yet. And I don't get dizzy almost at all but I do get a vice like feeling in the head or my vision darkening around the edges instead. Check out the r/pots sub
[k4u1jgc] (score 5, diepte 1 OP) Wow! Me too! I had no idea this was a symptom of POTS. Do you get pain in your feet as well?
[k4u29qg] (score 5, diepte 2) Yes, a lot, but I don't if it's the pots, fibromyalgia, something else or a combo. I also have buzzing up to my knees and in my hands now and that would be neuropathy which could be a part of it as well 🙄 .
[k4u9uj9] (score 5, diepte 0) we don’t get the heel pain, but we do get this yeah. it’s absolutely dysautonomia/POTS stuff
[k50k0p9] (score 4, diepte 1) I know this is a basic question, but can this blood pooling look like swelling without much colour change? 

I am notorious for my hands and feet swelling a LOT, from either standing or walking/ hiking etc. But they don't normally look like there's a lot of blood (i.e. the colour changes don't majorly happen, or if they do, it'll look more blotchy). 

I don't have dizziness on standing (or it's SUPER rare), which was how my internist decided I don't have POTS.
[k4u8fcg] (score 4, diepte 2) Not like they did any tests I just described it to them. Pots also a comorbidity tho
[k4w5s31] (score 3, diepte 3) I dont get dizziness but i do get very subtle tingling and fuzzier vision. If i take a *deep* slow breath it rights itself.
[k4uv15n] (score 3, diepte 4) Also swayed and felt like I’d fall down.
[k514wk5] (score 3, diepte 2) Not basic at all!! I swell from dehydration. I came across a comment about it and was gobsmacked! I have had swollen ankles all day and hands every morning and had been trying to find out for so long why with only shrugs for answers 🙄. I have way more electrolytes every day now and it has made a huge difference.
[k4udebv] (score 3, diepte 0) The heel pain sounds like Plantar Fasciitis. Not necessarily an EDS thing but usually an issue with tight calf muscles and flat feet. 

Can try rolling your foot over a tennis ball or frozen bottle of pop, calf stretches and decent orthotics in your shoes.
[k4wfn25] (score 3, diepte 1) Yes this is me too! Sometimes it resembles a livedo pattern but on my knees it’s like purple patches. On my inside forearms too. It’s looks like bruising sometimes and I get looks and even have been asked if I’ve been grabbed.
[k4vi8b0] (score 3, diepte 0) i have this, my knees get purplish red too. i also have mottled skin. i know i have raynauds but not sure if the mottled skin is a symptom of it. my extremities tend to always be cold.
[k4wb9k5] (score 3, diepte 0) Mine get purplish and/or very red (like walking barefoot in snow type red).  For me, it’s blood pooling from POTS.
[k4xm7qw] (score 3, diepte 0) I do! I have POTS, MCAS, EDS, GASTROPARESIS and Reynauds. ❤️
[k4xsmqe] (score 3, diepte 0) no but they get abnormally cold at some times
[k4y28cn] (score 2, diepte 2) I’ve got POTS and I have the same or very similar colour changes in my feet.

When my POTS symptoms were at their worst my feet would go deathly pale and often a pale dusky purple colour, then when the circulation first returns I’d get pink blotches/areas that looked almost fluorescent. Standing up would send my feet and lower legs a dark red. In the shower they wouldn’t quite go purple but it was more of a wine kind of hue.

It’s settled down a lot as my POTS improves, and flares up a bit when my other symptoms do
[k51948g] (score 2, diepte 3) That's great! I'm glad you worked it out. 

Thanks so much :)

I'm great at drinking water; I think my electrolytes are pretty good, but due to other medications I need to watch my blood pressure (the other meds raise it). I appreciate you sharing.
[k56u48b] (score 2, diepte 2) omg i am SO glad I found your comment. This is exactly where I'm at and it's worse with sun exposure. I was thinking it might be blood pooling but i don't get much color changes and i dont have POTS either (or at least i don't think so) so im glad at least im not the only one
[k4u8ds3] (score 2, diepte 1) Mines the same as yours though
[k4wwcup] (score 2, diepte 1) Same.
[k4ua6p3] (score 2, diepte 0) Pale and purplish when cold sounds like Raynauds
[k4uj125] (score 2, diepte 0 OP) Thank you everyone!
[k4wgte7] (score 2, diepte 2) Yup. Big blue patches on knees here too!
[k4vhfj4] (score 2, diepte 0) And With hints of blue lol
[k4xb3jx] (score 2, diepte 0) Compression socks that are knee high, or more, really helped me with heel pain for long days or even just for cooking dinner. The blood pooling from POTS can get really bad all of a sudden and the pain sucks :(
[k50u3yv] (score 2, diepte 0) It could be a simple bone spur that is causing the heal pain but my child with EDS gets purple and red feet like you do
[k50yzi5] (score 2, diepte 0) Yes!!! I have this
[k516t92] (score 2, diepte 0) I don't usually experience pain but my feet and legs turn purple every day. I'm not diagnosed with EDS and I haven't seen a rheumatologist yet though I have an appointment in a couple weeks. I've gone through testing bc I have most symptoms of POTS and they ruled everything else out so while I don't have a formal diagnosis, I think it's safe to say that I do have POTS. Interestingly enough, I posted in the POTS (or dysautonomia) subreddit about my hands turning purple and that's how I ended up here lol
[k517dot] (score 2, diepte 0) Yes, I have raynaud's
[k52bw4z] (score 2, diepte 0) For me it’s a POTS thing. Especially In the shower.
[k4ty4s3] (score 1, diepte 0) The OP flaired their post as "Questions". Please keep any and all comments to **personal experiences only**. If any factual information or advice is provided, please cite a **reputable website or study** linked within your post. No one in this sub is a *verified* medical professional, and as such, we do not allow medical advice to be given or asked for.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[k571p7v] (score 1, diepte 3) I hadn't thought about sun exposure! Huh. 

Solidarity high five XD
[k4utn2s] (score 1, diepte 1) Thank you for contributing to r/EhlersDanlos! Unfortunately, your comment or post was removed as it breaks the following rule:

**• Rule #1 - We Aren't Doctors**
(Giving Medical Advice)

This rule covers offering advice/information that should be left to medical professionals or is instructive. Personal experiences or more general/over-the-counter (OTC) advice is usually fine. The distinction is not always clear, and moderators will use their discretion. 

Sometimes, removals are based on the wording of a comment ("You should do X" vs. "I had a good experience with X"), rather than the information given. Messaging us and revising the wording may mean the comment can be reinstated.

[The rule can be read in depth here.](https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_1._we_aren.27t_doctors.)

Please contact us 
[via modmail](https://www.reddit.com/message/compose?to=%2Fr%2Fehlersdanlos) if you have any questions regarding the reason your post or comment was removed or would like to work with us on *how* you can re-word your post or comment to be able to reinstate it.

Thank you!
[k4utk9t] (score 1, diepte 1) Thank you for contributing to r/EhlersDanlos! Unfortunately, your comment or post was removed as it breaks the following rule:

**• Rule #1 - We Aren't Doctors**
(Giving Medical Advice)

This rule covers offering advice/information that should be left to medical professionals or is instructive. Personal experiences or more general/over-the-counter (OTC) advice is usually fine. The distinction is not always clear, and moderators will use their discretion. 

Sometimes, removals are based on the wording of a comment ("You should do X" vs. "I had a good experience with X"), rather than the information given. Messaging us and revising the wording may mean the comment can be reinstated.

[The rule can be read in depth here.](https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_1._we_aren.27t_doctors.)

Please contact us 
[via modmail](https://www.reddit.com/message/compose?to=%2Fr%2Fehlersdanlos) if you have any questions regarding the reason your post or comment was removed or would like to work with us on *how* you can re-word your post or comment to be able to reinstate it.

Thank you!
[k4wspah] (score 1, diepte 0) Yep yep yep. All three EDS household members! Two also have hyperhidrosis, but maybe there is no connection there. Just found it interesting. There have been 5 known EDS folks in my family, and 4 have/had excessive sweating. The other family member hardly sweats and is prone to overheating.
[k54x0ik] (score 1, diepte 0) My Raynauds got better with taking magnesium. Do some research on dosages.
[k55jfot] (score 1, diepte 0) I get the exact same thing and also have something similar happen to my hands. My palms often turn a patchy red or purple color. I have Raynaud's and dysautonomia. The cardiologist didn't do a tilt table test, so Idk if I could have pots. He just said my heart rate was high so I must have some kind of dysautonomia.
[k57eea1] (score 1, diepte 0) If your feet feel hot when they are red look into erythromelalgia. I have this and suspected POTs

=== THREAD 1nz7tio ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-10-06  SCORE: 49  REACTIES: 46
TITEL: 5 Biggest Lies About Orthotics Everyone Still Believes
POST (source_id=post):
This foot doctor references (at 6:00) a 2020 study that orthotics doesn’t hurt muscle size 

but according to my knowledge the study actually reports 9 to 17 percent DECREASE in all three muscle groups mentioned.

https://pubmed.ncbi.nlm.nih.gov/32521283/#:~:text=Findings%3A%20%20After%2012,magnitude%20for%20the%20intrinsic%20muscles

Am I missing something?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ni0w9jc] (score 53, diepte 0) Everyone I know with orthotics are still always complaining about all their foot problems
[ni0qpf1] (score 22, diepte 0) The fact feet is the only place we readily just slap support on as a first fix should raise alarm bells. To me it’s not that it doesn’t have a place but it should be when there is no other option. As just biologically if you support anything to long it will over time at least somewhat come to depend on that support.
[ni27gbb] (score 19, diepte 1) I think I was in my early teens when I first started noticing the pain caused by having flat feet. I discovered the concept of barefoot and minimallist footwear in my late 20s.

In the time in between, I went through multiple combinations of orthotics. Full length, 3/4, 1/2, high support, low support, soft, hard. Different types for different applications. Starting with over the counter, and then repeating the entire process with customs. You can imagine, giving every iteration a fair shake for 3-6 months, the years start to stack up.

Every iteration was a trade off in answering the question; What type of chronic pain do you want to live with?

Minimalist footwear has given me infinitely better results. Certainly good enough that I don't even notice any discomfort any more.
[ni1avdf] (score 13, diepte 0) NO

templates NO

I'm not going to watch the video or read the study.

15 years with fasciitis and about 12 with orthopedic insoles. The rest of my life with classic shoes, mainly sports shoes, all of quality.
2 years with barefoot shoes and barefoot, I will have recovered 40% of what I lost, certainly much less. I feel like my feet and legs are just beginning to be what they should have always been. I hope a lifetime of atrophying my feet and calves is reversible.

templates NO
[ni1hyzt] (score 9, diepte 0) I’ll tell my orthotic story!
I wanted to run every day on my treadmill. I was going to do 6 miles. I had ASICs and I decided to get “long distance” insoles. They had some kind of reinforced heel and an arch support. I ran in them and they gave me PF in my left foot. 

I went to the podiatrist and she made a mold and prescribed orthotics. They were completely flat. I reduced my running and waited for things to heel. After some time, I wore the orthotics out and was too cheap to buy new ones, so I decided to try running barefoot on the treadmill. I started at 1/4 mile and worked up from there.

It took about 2 years. I’ve run every day for 14 years now. I think my store bought arch support orthotics were impacting my arch on every step. I think that irritated the tendon. I run on my forefoot now.
[ni455yy] (score 8, diepte 3) Well you do have to be careful how you present it, since appealing to nature is a fallacy.
[ni2q8bu] (score 8, diepte 2) Comparing a chiropractor to a dentist is…..
[ni0dofq] (score 7, diepte 1 OP) Decrease in 12 weeks compared to control group is significant
[ni0b8t1] (score 6, diepte 0) Hah most people have terrible intrinsic muscle ability.

So in my view, ya if it’s close to zero it will be the same after orthotics too lol

12 weeks is also a very limited amount of time.
[ni1d7y0] (score 6, diepte 0) Interesting! I recently went to a chiropractor and he recommended orthotics (maybe he tryna get money out of me) even when I told him I do wear barefoot shoes. He said because I have severe over pronation it is still recommended to have orthotics. He did say wear orthotics in barefoot shoes tho. Which i thought it was counter productive
[ni38sy7] (score 5, diepte 2) So many people are so resistant too. They just won't accept nature.
[ni1dm3p] (score 4, diepte 1 OP) This
[ni1o05g] (score 4, diepte 0) I hopped on barefoot and stayed true for many many years, have had nearly all the brands minus the dreaded toe shoe because I don’t hate style or myself. Even wore them working as a mechanic. They are not an end all be all though. I hurt my feet many many times. And after just shy of a decade I found I was waking up with plantars again. Switched back to regular shoes(vans wide) and splays and have been much better
[ni3q7m0] (score 3, diepte 1) My personal opinion (as a complete amateur) is that orthotics should be used as temporary support during a healing or rehabilitation process, rather then as the permanent solution. Like how braces, casts, crutches and slings are used. 

In some cases of a permanent disability, orthotics might be a permanent solution. Just like some wheelchair users need to have the back support molded after their body. 

To me that make sense, some bodies are disabled and need permanent support solution. 

When it’s a injury it should be get the same care as of someone who hurt their boddy and had to wear a cast. A slow process of regain back functionality including regaining back from the atrophy caused by by using the support.
[ni3qvuc] (score 3, diepte 2) Yep I agree like mentioned generally support should be used for acute and short term. There’s always exceptions where there is never a fix like disability or extreme injury etc where I may need to be permanent. But for some reason orthotics get pushed as a permanent solution for the every day person.
[ni1dl8l] (score 3, diepte 1 OP) Thanks for the anecdotal evidence.
Glad to hear you’re getting stronger.
[ni1dhja] (score 3, diepte 1 OP) Yeah. He is clueless.

Now I’m questioning my dentist.
Who can we trust anymore?
[ni1rblo] (score 3, diepte 1 OP) Agree they are not the end all be all because of.. well, real life.  
Social stigma, social settings, and safety are all legit reasons to stay away from barefoot in specific situations.

However, consistent training in bare feet, minimal heel to toe drop, and maximal toe box should put you on the right path.

Are you positive plantars came back due to the barefoot life or delayed it because of it? Honestly curious.
[ni2fswb] (score 3, diepte 3 OP) Well taco bell is part of life.
I hate stretching but need to get back to it.
[ni2hhf6] (score 3, diepte 4) Why do you hate stretching? (I hate Taco Bell)
[ni47glv] (score 3, diepte 3) Hahaha I eat clean and stretch daily, I am fine. I think what has ruined my feet from barefoot is being on concrete 50+ hours a week as a mechanic
[ni1uzyq] (score 3, diepte 0) The muscles decreased but didn't have an effect on intrinsic muscle activation, also their ability to "stop" when moving, (sudden stopping poses a risk of falling if you have poor control/balance) meaning their performance stayed the same; which itself opens more questions that it may be more than intrinsic foot muscle strength and size having a major part in balance and control.
[ni2ceew] (score 3, diepte 0) My Dr put me on some Dr scholl’s for my feet and knee pain. Still consistently had knee and foot pain for the longest time while I was a kid. Then I became an adult, found barefoot shoes, been wearing them for 3 years now, and my feet and knee pain are gone and I feel like I can walk forever. Anecdotal maybe? But the orthotic inserts are a temporary fix just like chiropractics
[ni67l8o] (score 3, diepte 0) I'll never forget my MIL made a comment to my husband, "she's going to have foot problems if she keeps wearing those shoes." (Exclusively Vff)
This was a women who just had like 2 foot surgeries.


Like wut lol
[ni6yfil] (score 3, diepte 0) Orthotics are a bandage for the real problem, which is often weak and underutilized foot muscles. We are all wearing those high drop, cushioned shoes these days.  

No wonder our feet, arches, hips and knees hurt.  The shoes do all the work that our feet were meant to do.

Orthotics for me made everything 200% worse.  Putting these in cushioned shoes is the worst thing you can do.  You have devices trying to correct a problem.  Bad idea.

I ditched the custom orthotics.  Strengthened my foot muscles, arches, ankle and Achilles.

Replaced the high drop, cushioned shoes with low drop minimally cushioned shoes.

200% better.  No more foot, hip, lower back and knee discomfort !  Yeah!
[ni21xzy] (score 2, diepte 2) Although his thoughts are roughly expressed, he is stressing and interesting idea.
[ni2hmua] (score 2, diepte 2) It’s not like I made them up?

https://www.physio-pedia.com/Intrinsic_Foot_Muscles
[ni2wmrb] (score 2, diepte 4) I disagree wholeheartedly with the idea that muscles can only be stronger or weaker.

Such as, if someone tries to use one of those muscles and they literally can’t feel it or concentrically contract it, or it cramps outside their control super easy, or it can’t really express the eccentric, or the rom is only half of what it should be - we would think they have the same ability as someone else who can express those things fully?

There are a variety of different qualities of capability with muscles and joints, and in many cases they can be tested for specifically. 

Just going for stronger misses the bulk of the value of how connective tissue is meant to work.  because you can have strength without ANY of those other qualities, and I’d suggest that this would be a much less healthy and capable way of managing load, and mitigating injury.

You’d literally be getting strength from some partial and specific subset of your anatomy, while ignoring some tissues and abilities altogether.

You see it everyday in this sub, people have been barefoot for years, consider themselves to have strong feet, and still have symptoms that didn’t come from single event injury,   We are really thinking they are “not strong enough” rather than maybe they can’t express enough of the things that muscles and tendons and joints are supposed to do?  

When you assess it specifically, in my experience, you see in pretty much every case that strength is not really the primary thing missing.
[ni87nml] (score 2, diepte 2) Which sneakers do you wear?
[ni7d0xk] (score 2, diepte 1) Exactly. They made me wear em for soccer as a kid, it made everything awful. Switched to zero drop foot shaped shoes can run ultras without a single foot pain. It’s just a scam that doctors love.
[ni2ht5w] (score 2, diepte 2) I run 5 miles a day. I rolled my ankle several months ago and had to run barefoot on my treadmill for 3 days (3, 3.5 and 4 miles those days), but was back to 5 miles outside the next year. I've been outside and running at least 5 miles a day otherwise since about 2015. My average distance is a little over 5 miles. I wear Vibrams all the time now. it gets cold where I live and it's dark when I go out, so it's easier. Usually it's my Vibram EL-X.
[ni22csg] (score 2, diepte 0) Wow, the study was 12 whole weeks in orthotics?….  Like for the entire summer?  Is that included or after the necessary break-in period?
[ni312nr] (score 1, diepte 6) I agree with all that, and it’s not taught in clinical contexts, or recognized as such in physical therapy and training etc, but that’s the whole point.  Thats accurate to the traditional way of thinking, but inaccurate to the real world in my experience - which may be a bit more unique and comprehensive than expected.

Which is why after my lisfranc injury, all my many doctors and physios couldn’t help me recover much at all despite hundreds of years of academic training and professional practice.  They simply were not aware of what is possible and what to do, so they regurgitated the same pov you are offering.

Eventually I connected with a coach who helped teach me to restore these specific and observable intrinsic abilities, despite  the whole world saying I wouldn’t be able to.

That’s why I changed careers and now I assess and coach foot function to help others do so as well.  And after thousands of assessments, it’s clear the framework for what has been missing in this realm is reproducible.

What you are suggesting is indeed how ChatGPT and the internet and the clinical world sees it, because they are simply out of date, and literally not trained at all in the concepts.  

Do we really think all muscles can express varieties things but in the foot we can ignore all the small details and be left with a maximum sophistication of weaker or stronger?  To me that’s a very limiting view, and the exact reason why myself and so many others have difficult solving chronic or unusual foot conditions, because the level of thinking is based on overly simplistic notions from the past.

If you want to believe we have determined all there is to know about foot function, then you do you.

But if you think there’s something interesting potentially here, I would encourage a more open mind about what may be true that’s not yet available via ai or proven in some clinical trial.  That may be a lot of things.

On side note if you want to see and feel anything about this topic!in your own feet, I’d be happy to connect on a short zoom call to elaborate.
[ni2967n] (score 1, diepte 1) Muscles start to atrophy after 3 days. 🙁
[nid3voq] (score 1, diepte 3) It is human nature to denaturalize everything. Don't you think?

People are crazy
[ni8fotp] (score 1, diepte 3) Funnily enough, I don't do much running. If i'm doing exercise at home, I tend to be barefoot. If I'm exercising out of home, I've got some Five Fingers.

I used to be a fan of Vivobarefoot. But it's been a few years since I found their durability seemed to drop off. (Admittedly, I do something like 12,000 steps a day. My walk to work is 30 minutes through the city.)     

I switched to generic shoes on Amazon. ***Much*** cheaper, and I find the durability about the same. I search first for 'barefoot' or 'minimalist'. And check for preferentially 0 drop and the wide toe box.

[Saguaro](https://www.saguaro.com) is a brand that now seems to pop up consistently. But, you also seem to be able to buy the same styles devoid of branding on AliExpress.
[ni1e4ic] (score 1, diepte 2) It is little obvious evidence in this society. I still can't believe it, despite living it firsthand.
[peqznst] (score 1, diepte 3) Sufficient and adequate - and same with the optometrist. When the capital incentives are distorted, they are not your best friends.
[niqr03s] (score 1, diepte 1) Another day where I have to say this: Chiropractors are quacks, they practice and preach pseudoscience, and are not recognized as medical professionals.
[o4ipa9n] (score 1, diepte 2) My son was a heamophiliac  ( no clotting when bleeding) the chiro said he could cure it. Yes, they are quacks. Never went back to one of them since.
[ni1iaea] (score 1, diepte 1 OP) Amazing. How much do you run daily?
Mostly barefoot shoes or unshod?
[ni27zwi] (score 1, diepte 2) I suspect lack of stretching was the cause. And perhaps the Taco Bell.
[ni47508] (score 1, diepte 2) Yes for me specifically, I can still wear barefoot shoes and prefer them for hiking. But after a day or 2 I’m jacked up(not from normal barefoot muscle soreness) stretching has always been part of my or al routine and didn’t change. Also to your social stigma. I was a loud and proud barefooter even barefoot dress shoes!
[ni7ed44] (score 1, diepte 0) In a study finding that 9 to 17% people experienced something would mean that 83-91% didn’t experience that… so suggests it generally doesn’t happen.
[ni7eiaf] (score 1, diepte 1 OP) Read again
[o3f06qf] (score 1, diepte 0) Lurker but my only issue with that study is the incredibly tiny sample size of 18. this needs to be scaled up and replicated with hundreds, if not thousands of runners to get a better picture (source: I work in clinical research)
[ni2tfjj] (score 0, diepte 3) There are muscles in the foot (obviously), these muscles can weaken over time if not used(obvious). This does not mean that there is a thing  called "intrinsic muscle abilty", just muscles that are stronger if used and also weaker muscles  if not used as they are supported by unnecessary orthotics.
[ni2xioy] (score 0, diepte 5) My friend, you are talking out of your ass just admit it. From chatgpt 


"Good question — and you're right to be skeptical.

The phrase “intrinsic muscle ability” isn’t a standard or recognized biological or anatomical term. It sounds vaguely technical, but it’s not something you’ll find in reputable anatomy or physiology texts.

Here’s the breakdown:

“Intrinsic muscles” is a legitimate term — it refers to muscles that are contained entirely within a specific body part.

For the foot, the intrinsic foot muscles are those that both originate and insert within the foot (as opposed to extrinsic muscles, which originate in the leg and insert in the foot).
These intrinsic muscles are key for maintaining the arch, stabilizing the toes, and fine motor control of the foot.

“Intrinsic muscle ability”, however, is not a defined phrase in anatomy, physiology, biomechanics, or sports science.

At best, someone might use it informally to mean the strength, coordination, or endurance of the intrinsic muscles, but that would be sloppy or imprecise terminology.

✅ Correct ways to phrase it would be:

“Intrinsic foot muscle strength”
“Intrinsic muscle activation”
“Intrinsic muscle function”

So in short:

“Intrinsic muscle ability” is not legit — it’s marketing-speak or casual shorthand, not proper scientific language.

Would you like me to show how the intrinsic muscles of the foot are actually classified and what roles they play (with a diagram reference)"
[ni3fji6] (score 0, diepte 7) Your a quack spouting made up technical terms no one recognises, I won't entertain it any longer have a good day
[ni7em9l] (score 0, diepte 1) There’s a strong sampling bias here: you’re taking a group of people who have a relatively advanced problem and saying they don’t generally get better.
[ni13fde] (score -1, diepte 1) Intrinsic muscle ability? Please just stop talking out of your ass

