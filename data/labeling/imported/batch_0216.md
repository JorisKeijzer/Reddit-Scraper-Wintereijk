# Label-batch batch_0216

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
Schrijf het resultaat naar `batch_0216.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1wr20fw, s1bo9b, 1lmnloe).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1wr20fw ===
SUBREDDIT: r/BarefootRunning
DATUM: 2026-09-26  SCORE: 6  REACTIES: 67
TITEL: Crippling seed corns on balls of feet after years of wearing minimal footwear
POST (source_id=post):
I've been wearing minimalist shoes, almost exclusively Vivo Barefoot, for 15 years. I've developed a pattern of seed corns on the balls of my feet that need to be cut out by a podiatrist. They are getting worse over time and the length of time between podiatrist visits is decreasing (used to be 12-16 months, recently six months). This is not a cosmetic issue, it becomes acutely painful, even standing.  
  
Has anyone else had this experience or can offer any advice? The pattern of corn formation varies between feet and I'm realising I need to work on my gait. But it's a race against time as the corns are starting to form again.   
  
Currently I'm using felt insoles inside my existing shoes to provide more cushioning and decrease volume so my feet don't move around so much inside my shoe. I'm considering switching to an Altra shoe (more cushioning) but the Lone Peak pair I was able to try on felt too wide and too much volume (I'm apparently a C fitting and definitely low volume).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pc98fkr] (score 77, diepte 0) Get a second opinion. Those look like plantar warts (as opposed to corns).
[pc91ret] (score 41, diepte 0) Isn't this caused by two things - friction or pressure?

So reduce either one or both. Better socks, better insoles or more cushioning.

Since you're used to zero drop and the issue is in the forefoot, I'd stick with zero drop but get more cushioning. Lone Peaks are some of the widest Altra models and the upper is not stretchy, so they may not work for narrower feet. Maybe try Escalante or Torin.
[pc9atqi] (score 30, diepte 0) Unless your shoes have pointed nail on the bottom this is not what corns should look like.

I would recommend getting a second analysis from someone else.
[pc9bkil] (score 24, diepte 1 OP) Y'all freaked me out with plantar warts. Have looked up the difference and can confirm: I definitely have seed corns, not plantar warts. Sorry the photos are not great.
[pc9b5k8] (score 19, diepte 0) It looks like you have more or less fully neglected moisturising your feet. If your skin is excessively dry, it is going to have issues with grip. Not so much of an issue walking literally barefoot, but when you introduce barefoot shoes that is different. I already recommended aloe/vit e baby powder for your shoes, but I just want to add it would probably benefit you to get loose fitting cotton socks and put on heaps of Shea butter every night with the socks. Moisturising rest of your body will help a ton too. The skin is a network. Diet changes like olive oil collagen omega 3 will help too. Good luck comrade
[pc9astl] (score 16, diepte 1) 100%, it's plantar warts, u/riaterpank these can be a pain in the ass to be rid of, but that is exactly what you are dealing with. If you don't get rid of the brown "core" or "root" it will not go away, I know from personal experience. For me, it was a combo of salicylic acid and cutting away with a razor blade. Eventually tho, for really stubborn ones I had to grab the root with tweezer and yank it out, it was extremely painful.
[pcaanru] (score 13, diepte 1) A podiatrist is treating him... They should know the difference.
[pc992ha] (score 11, diepte 0) Esas son verrugas plantares por VPH, no tienen nada que ver con el calzado.
[pc9617u] (score 10, diepte 0) Those really look like plantar warts
[pc9433b] (score 9, diepte 2) lol, and I’m really sorry about your issue. Might be time to try a different podiatrist because “evolution built our feet wrong” is not a learned answer.
[pc94zxa] (score 9, diepte 0) I don’t know why they would be developing but I know barefoot shoots can contribute more to dry heels.

Have you tried using a nano glass foot file every day? I was getting pretty bad cracked heels and decided to just commit to taking care of it as part of my shower routine and after a month the pain is completely gone
[pc9ajqt] (score 9, diepte 1) Not if you know what corns look and feel like and the differences in pain presentation.
[pc94a7g] (score 8, diepte 1 OP) thanks, this is helpful, especially the Altra info!
[pc93gqp] (score 8, diepte 0) Would you consider adding a spoiler?
[pc95amk] (score 7, diepte 2) Yeah, maybe you should question your podiatrist because of that belief.
[pc9od9b] (score 7, diepte 1) I recommend hemp oil instead of olive oil. It has the exact ratio of omega 3 to omega 6 that the skin actually wants.
[pc91c7i] (score 6, diepte 0) Humans have been rolling barefoot for most of our brief existence, and no: I’ve never heard of this. Has your podiatrist opined on the cause?
[pc965fu] (score 6, diepte 0) I get a similar issue :/

I occasionally treat my foot calluses with a round of pumice stone and amlactin, or go into a podiatrist office for an acid treatment and manual removal of little callus chunks.
[pc9ykye] (score 5, diepte 2) I would suggest adding a foot cream or ointment to help with the exfoliation. Kerasal intensive foot repair is very effective - it's an ointment with urea for exfoliating. They also sell foot lotions with urea that could work too. I have a different foot callus problems (dry heels, random peeling on my big toe) and this helps a lot. I bet it would help you too. Just follow the instructions on the kerasal ointment.
[pc9tzfu] (score 5, diepte 0) Most likely your shoe is too narrow. Yes, barefoot shoes advertise themselves as barefoot but in reality most brands are too narrow to allow the feet and toe to reach active range, which causes friction and thus corns. I'd either buy a shoe with an extra wide toe box where you can spread your toe splay to maximum length within them, buy your shoe a half size larger, or wear barefoot sandals as it has no toe box so it won't limit the active range of your toes.

I got toe corns due to Merrel Trail Gloves, they are narrow as hell.
[pc944tw] (score 4, diepte 1 OP) yep, wear socks. My shoes are not too small. I have what I believe is the correct amount of space between my toe and the end of the shoe. But lately I have been wondering if shoe *fit* (rather than sizing) is the issue. I have only just understood what 'volume' means in a shoe, I thought my experience was just normal in minimal shoes. Interesting question about twisting on the ball of the foot, thanks. I don't think so but will keep paying attention.
[pc95afx] (score 4, diepte 0) What socks do you wear and is there any visible wear pattern on the soles of your shoes or the insoles of them? 

If I wear my wildling tanukis constantly on rough ground for a period of time, I start to get uncomfortable calluses in a similar spot but it's because that spot is basically bare, similarly if I get soreness on my heel and it gets more calluses it's usually a sign my shoes are wearing thin at the heel.

And do you moisturize and do any strengthening exercises?
[pcbolbq] (score 4, diepte 2) In those cases, they're actually barefoot rather than wearing barefoot shoes so they get different issues but usually not dryness. The reason they don't is because dry / dead skin sloughs off quickly, so instead of calluses from rubbing, you get firmer thicker skin. And many muds can be quite moisturising, like clay facemasks are a thing for a reason. 

Also it's common for those societies to be aware of the plants around them, of which many can be used as a moisturizer, as can oils from plants or fats from animals.
[pc9dhu2] (score 3, diepte 3 OP) I'm in a small town and there's little choice of any kind of medical professional. She's good at cutting them out. I'm hoping I can fix the problem so I don't have to keep seeing her for scalpel sessions. As for her shoe advice, it's a parallel universe situation.
[pca2gzq] (score 3, diepte 4) I don't know your podiatrist, but if they want to learn, I'm sure they are willing to at least hear what you have to say. 

Since barefoot shoes are still not common, perhaps your podiatrist would like to learn about it and find out how it can be used for helping patients.
[pc96tvz] (score 3, diepte 0) Can you exfoliate your feet more frequently? Maybe get a little pumice stone?
[pca6gom] (score 3, diepte 2) They can actually go away naturally via your immune system, but it takes a lot longer - sometimes years. I've never seen so many at a time, though.
[pcapz9j] (score 3, diepte 0) Jeez I’m sorry you have this painful condition. I hope it resolves so you can get back to the good stuff
[pc8xpdt] (score 2, diepte 0) Are the corns developing from lack of cushioning?
[pc915t1] (score 2, diepte 0) Do you wear socks? Are you wearing the correct shoe size? Do you twist off the balls of your feet when you walk?
[pc9dwe2] (score 2, diepte 1 OP) This is helpful, thank you - I'll go dig out some old shoes but yes I believe my wear pattern corresponds exactly with the corns. Seems like I've been keeping shoes too long (because uppers are still ok) and this reinforces the need for more cushioning. Cheers
[pc974t6] (score 2, diepte 0) In alignment with the natural world, I am weary on dense surfaces like concrete. Grass, mud, dirt and sand much less so. I would wear other shoes for more concrete.   
Wool blend all season socks have been life changing for me. Also vitamin e aloe baby powder is so helpful for an efficent, dry environment.
[pc99jh3] (score 2, diepte 2) Nature nurture—depends on when you start, how much you weigh, how much time you spend on other surfaces, how your shoes/socks/sweat go, diet, skincare, genetics, relation to the equator, intensity of lifestyle, other activities. Idk if you saw this guys pics, but clearly not a great surface in this scenario.
[pcnyw58] (score 2, diepte 1) I don't know why you are getting hate for this, I either run barefoot... like feet on pavement or wear altra wide trail running shoes (tons of cushion). Cheap barefoot shoes aren't even that wide. I need proper clown shoes
[pchhwyp] (score 2, diepte 0) Molluscum contagiosum
[pc93bvt] (score 1, diepte 1 OP) This is my current hypothesis. (And what my podiatrist believes - she told me to go buy puffy cushioned running shoes...)
[pc953sz] (score 1, diepte 2) Saifootwear.co.jp shoes have thick soles with some cushioning and a good foot shape for the toes to spread.
[pc9ddgf] (score 1, diepte 2) Wyde shoes are a good options as well. Good cushion and very wide.
[pd8v9zt] (score 1, diepte 2) Beware of Altra: not all of them are 0 drop and all of them won't last a year of moderate use.
[pet6hm8] (score 1, diepte 3 OP) thanks for this - I dug into customer reviews and a heard a lot of people say the same thing. I have some Escalantes en route but am also ordering some Xero HFS II to try. Hoping they will work, they have a 5000 mile warranty on the sole! I guess the upper wears out first.
[pc9d1iz] (score 1, diepte 1 OP) Sorry. I've been unable to work out how to do that or how to delete the photos. Not very expert on Reddit.
[pcab62l] (score 1, diepte 1) I've had to sandpaper Dremel my heel (careful with over doing it and heat); realistically I don't recommend, but I'm desperate, especially with painful cracked heel. 

That and before bed lotion my heel, add moisture barrier like bag balm, then throw on socks overnight to trap in the moisture (and not get bag balm over other things).
[pcf33c5] (score 1, diepte 6) I was trying to provide some levity with a joke about back pain, you are clearly very quick. Good job using an anecdote paired with the word ‘physiologically’, brilliant work Watson. My other parent comment has 13 upvotes; but please keep trying to explain how you know more about this topic than me, mate.
[pcfezjq] (score 1, diepte 9) It’s like you see me.
[pcffuua] (score 1, diepte 10) It’s like you don’t have a job
[pcflqib] (score 1, diepte 12) You can just say “I am too dumb to execute a thought experiment about nature nurture” my brother in Christ. I made the original comment, and another, that we’re both received well. Could not be further from the truth, enjoy projecting.
[pcg8rdu] (score 1, diepte 14) https://youtu.be/dQw4w9WgXcQ?is=y4OT1Y4XEIR8eRG6
[pcfidyd] (score 1, diepte 8) \*running on concrete. This whole post is about a dude who wares vivo barefoot shoes on concrete. Not a dude who runs barefoot on concrete. Thank you for yet another brilliant display of your attention to detail.
[pcfixt8] (score 1, diepte 9) Go read my first comment, then read what subreddit you’re in.
[pcfksfw] (score 1, diepte 10) Holy circular logic. Yes dude I get it. You are so cool for running barefoot. I have ran barefoot on concrete daily for over a decade. I am also really good at moisturising, live in a humid place, and have naturally crazy thick skin.  
“I would wear other shoes for more concrete” is referring to this guy specifically, who I am trying to help and who has signs of different circumstances than me. I am implying for him to be careful about the ratio of concrete to other surfaces. As I cover all my bases, the same advice is not needed for myself. But again, this is not my post.
[pc9kv2p] (score 1, diepte 0) I wonder what would happen if going barefoot
[pc9slfx] (score 1, diepte 1 OP) Going barefoot inside on timber floors is doing great -- lots of feedback about my gait!
[pc9wjjk] (score 1, diepte 2) Problem is
It would take 6 months to find out from any change. 

I suspect a chemical. 
Plastic off shitty socks. Varnish off the floor. 

Then when running the skin breaks and whereas barefoot might let that pollutant disperse, perhaps it’s held there. 

Just a theory
[pc9o991] (score 1, diepte 0) Better fitting shoes. Unfortunately, “shoespiracy” is a *great* video.

Miles better than the product & I hate that barefoot shoes dont have more of a standard.

Altras are wider than vivos and that shouldn’t be so, but it is. I wear Realfoot shoes, my vivos never let my big toe splay
[pcabkdy] (score 1, diepte 0) I dunno, maybe try barefooting?
[pcinwt9] (score 1, diepte 1 OP) not so
[pcmag9m] (score 1, diepte 0) would be beat if the front page wasn't full of diseased feet all the time
[pcrwf7w] (score 1, diepte 0) Just have the one corn myself. Been in minimalist shoes for 5+ years. This sounds like a nightmare. Sorry for all your troubles.
[pc93hhd] (score 0, diepte 1 OP) yes, podiatrist thinks we all need highly cushioned running shoes.
[pca09kc] (score 0, diepte 1) That doesn’t means those humans weren’t rolling without seed corns or plantar warts… I don’t really understand your argument
[pc9ebxc] (score 0, diepte 1 OP) I will look up this nano glass thing - thank you. Pumice has been pretty useless.
[pc97o41] (score 0, diepte 1) Concrete is actually a great surface, even fully barefoot
[pc99wwx] (score 0, diepte 3) Not even sure what I’m looking at in the pic. But we are made to run and physiologically the same running on concrete isn’t any rougher on you than any other surface if you’re running properly
[pcewobt] (score 0, diepte 5) The pure embodiment of Dunning Kruger. Great work, mate.
[pcf463h] (score 0, diepte 7) “Look at the upvotes”. Fire your writers
[pcfbkzi] (score 0, diepte 8) Watching you drift further toward insecurity has been amusing, thank you for the ad hominem. Hey siri, what is giving it a rest?
[pcfk0wt] (score 0, diepte 11) It’s like you have to have the last word
[pcg0gjs] (score 0, diepte 13) Right on.
[pcffgoo] (score 0, diepte 7) I missed the question of how i know more about running in concrete than you. I don’t know that I know more but I’m fairly certain I have more experience running barefoot on concrete.
[pcfl4ld] (score 0, diepte 11) Take a deep breath. It is your thread. You’ve written all the words
[pc9aae5] (score -2, diepte 4) We are made to quadrupedal brother, that’s why tall people have back problems.   
I’m not gonna walk you through nature nurture any slower than I just did. Good luck in school 🙏🏼🫡
[pcb0ton] (score -2, diepte 1) I wonder if poor societies that walk barefoot moisterize their feet.
[pc9uzot] (score -4, diepte 0) This is why I stopped the “barefoot” minimalist shoes.   
They put so much pressure on my feet.   
Nice, cushioned shoes feel so much better.

=== THREAD s1bo9b ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-01-11  SCORE: 21  REACTIES: 49
TITEL: Looking for info about barefoot vs orthotics
POST (source_id=post):
I was under the impression that there is a consensus (more or less) about barefoot(or minimalist footwear) being better than custom orthotics for an average human.
And that custom orthotics are practically a scam.

But i went to google an article or something about it, so I could link it to someone and well, there is nothing about it! xD 

No one's really talking about how orthotics weaken your muscles or how they are a "cast for your foot"... 

Am I wrong then and barefoot is just a minority thing that seem to work for me and for some, but it shouldn't be recommended to others?
Or the scam goes too deep? 
Also any articles about barefoot i saw were about running and not walking.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hs75vfw] (score 24, diepte 0) A lot of "science" is really just marketing, on both sides. Try it out, see what works for you. Personally I dig the toe space and no heel raise / ankle support, but long walks on asphalt can be rough.
[hs76d1h] (score 16, diepte 0) It's not really a 'scam' per say they do have there uses, just should be used far less. If people want to continue wearing dumb shoes, this can alleviate pain and such basically by mimicing good foot posture/control. And for sum with genuine fractures and such they can provide a means to return and progression.

They are much the same as those cringey people wearing knee braces whilst hammering there knees running with poor posture.

In the end, most people don't care to put in the work and resolve a problem.  And the vast majority of healthcare professions are illequiped to fix mechanical problems.

Source: nurse.  


Also the chance of you hitting the perfect orthotic purchased off a self is basically zero. No 2 feet are the same.  So my advise is either go expensive custom or not at all.
[hs7sa19] (score 11, diepte 0) Orthotics definitely have their place, for example people with birth defects to their feet or maybe had some sort of severe injury, there is chance they won't be able to walk with out some assistance.

Personally bare foot just makes sense to me. We know roughly when shoes were invented a quick google suggests 40 000 years ago. We know we have been walking up right for 3+ million years, if we were that bad at walking/running without shoes I doubt the human race would have progressed to where it is now.

Also it feels nice, that's why people recommend it to others
[hs8owxr] (score 9, diepte 3) No. This is not how science works. Science is about testing out hypotheses, one after another. Even if one science paper proves bogus, this will be disproven by the next scientist. What does happen, though, is that the scientific community is just not particularly interested jn a certain topic at a certain time.
[hs8f5ea] (score 9, diepte 1) Yeah, stuff like bracing for club foot (a birth defect) definitely works and is the recommended treatment. It isn't forever though, caregivers treat their kids as babies and by the time they're school age they have basically normal feet.

People in this sub also are often in favor of devices that restore some natural function of the foot, like toe spacers.

The shoes from 40k years ago though were just leather socks to protect from the cold. Most shoes historically were either simple minimalist shoes made of leather/fur, rope, or some kind of straw/grass, or they were stiff wooden shoes for rain that were functionally more like modern Crocs. (European clogs or Japanese geta being examples of wooden shoes). Heeled shoes I think are around 600 years old? And were mostly an adaptation for horseback riding to work better in stirrups. The things that make shoes "maximalist"--drop, stack height, narrow toe, arch support, ankle support--crept slowly into shoes and didn't all appear in the same place at once. The modern supportive and bouncy running shoe is a 20th century invention--as recently as the 1950s everyone was running in simple canvas sneakers that were more like Converses, Vans, PF Flyers, et al. So while it may seem like the shoes "everybody" wears have been around forever, it's actually a lot of recent developments and it's still in flux.

The basic concept of shoes that protect from the cold, however, is as essential to human life in colder climates as clothing in general. Humans might be okay barefoot and naked or nearly naked in tropical environments, but we aren't built for the cold like a lot of other animals are.
[hs8j76f] (score 7, diepte 0) A lot of modern medicine exists to offer a kind of palliative care for people in decline who can't or won't take more meaningful steps for their health. An easy example of that is that it's well known that lifestyle changes can put type 2 diabetes into remission. This is something that would save people's lives, and also spare people a great deal of suffering and loss of quality of life from amputations, blindness, and other complications of type 2 diabetes. Yet most patients are unwilling to make these changes. And what is a doctor going to do? Kidnap the patient and force them to improve their lives at gunpoint? So they ameliorate their suffering as much as they can as their condition gets worse. 

The medical ethics of this are thorny. At what point are we enabling patients to decline past points of no return? At what point are we normalizing health outcomes that are far from inevitable. Yet, it is not the doctor's job to dictate to the patient what they should do with their own body--the doctor is there to assist and empower the patient, but they are not god emperor of the patient's body, just because a doctor believes I should do X doesn't mean I have to if I disagree. It's still my body, and ultimately, my health outcome. Personally, I feel I care more about my health outcome than any of my doctors ever did--I'm the one who has to experience my own health in my body, my doctors go home at the end of the day to their own bodies and I'm just one more patient to them. But for many patients this is reversed, and the doctor seems to care more about the patient's health than the patients themselves do. I've wondered to what extent the doctor's nagging may actually be disempowering and further distance people from emotional investment in their own health. I don't know how our healthcare got so fucked up, or how to fix it.

Within medicine this default patient reluctance has pushed doctors to focus on interventions they can control and that the patients will accept, rather than what may genuinely be best for the patient's help. There's a sort of availability bias here, because patients who are already proactive about their health and having good health outcomes as a result of those behaviors don't need to ask their doctors for help with that, they are simply already doing it, and patients who don't want to consider those behaviors don't go to the doctor to be told to eat better and move more--they know that already, they already chose not to do it, got any good pills for me, Doc? So while exercise and prevention might be better for heart disease than any drug, doctors focus on what they can prescribe for the patients who already have heart disease and don't want to exercise or change their diets, because those are the patients they have, who are asking them for help. Doctors kind of want to be the heroes who can save us from ourselves, and that's often what we're asking them to do. I think we may be setting them up to fail....and as a result, the focus of modern medicine itself often sets the patient up to fail, too.

I think doctors are frustrated with this as well, and like seeing patients who don't follow this and are instead dedicated to supporting their own health with a healthy lifestyle. But obviously, the people who see the doctor the most are the people who don't feel well and have health complaints, and for obvious reasons, people who *don't* prioritize their health in their lifestyle are well represented there.

(I've had a similar thought that psychology tends to warp around the personality types and psychological ailments most prone to seeking and accepting help, so often stuff that causes emotional distress like depression or anxiety, and personality types that favor seeking assistance with problems and approval from authority. Paranoia is an *extremely common* mental illness, but since paranoid people avoid therapists and psychologists like the plague, and avoid being honest with them when they are forced into association with them, the mental healthcare industry has an extremely poor understanding of mental health problems that feature paranoia, and severely underestimates the number of people out there who have paranoid disorders. And ironically, the more they've targeted the people within easy reach and adjusted themselves to meet those needs, the more they've scared away paranoid people.)

These biases within every area of medicine aren't really being addressed, even when professionals are kind of aware of them. They already have their work cut out for them treating the people coming to them for care as best they can, overhauling the entire system to question how they do that and serve more people just isn't on their radar.

Orthotics are kind of in a similar position, IMO. They might help some people, some of the time. They might mask problems as they get worse, but there's a high demand for that, because people *want* to keep doing the thing that created their problem, and they don't want to suffer in the meantime. It might not be so much that it directly worsens a problem, but that in masking pain, it enables people to keep doing the thing that caused the problem in the first place, instead of having to rethink what they're doing from the ground up. People don't want to experience discomfort, to do PT, to think about their walking form or their posture, to walk more, to learn something new. They want a band-aid that lets them go back to business as usual with a minimum of discomfort. And I kind of think orthotics cater to that, yeah. Most of the time.

There might be times, as mentioned, when they help someone heal from an injury, or compensate for a deformity or other mechanical limitation. As I often say, it's healthier to walk upright without a cane if you're physically capable of that, but if you aren't, walking with a cane is better than not being able to walk at all. We often say something is a "crutch" disparagingly, to mean it's useless or enabling weakness, but if you really broke your leg, crutches might be exactly what you need to get around now and get strong again later. But it would be harmful to push crutches on people who have no problems walking at all and really don't need them. It would also be harmful to assume crutches are always permanent, and someone who broke their leg will never walk normally again, when they're perfectly capable of doing so. One should always ask if recovery is possible, and how what you're doing supports recovery if it is. And be skeptical if told it isn't possible--sometimes it really isn't, but sometimes it's that the majority of people just wouldn't want to bother with it so doctors stopped trying, and even stopped thinking about it.
[hs9fknh] (score 6, diepte 2) The thing to remember as well is that in a lot of healthcare settings they are just trying to get you well enough to move on to the next patient. In a lot of cases this means just fixing symptoms and not the underlying causes. A lot of healthcare systems are very overworked and struggling, so they don't really have the time and resources necessary to help fix the root causes of a lot of people's problems, so they just band aid fix it.
[hs76fn0] (score 5, diepte 1 OP) I see. It's really strange that there is no proper science about it...
I agree about asphalt! Takes some getting used to. And the extra space is nice indeed
[hs795te] (score 5, diepte 2) Not so strange - this is how most science works. Someone with an agenda pays scientists to produce results in line with the narrative they want, then publish the findings that support their position and conveniently forget about anything that doesn't. This is by no means exclusive to the shoe industry.

Call it cynical, but whenever someone wants you to see things a certain way - especially if they want to sell you something - ask yourself, *cui bono?*
[hs7rdi4] (score 4, diepte 0) It's totally individual as not everyone is in the same situation. Some people benefit from use of orthotics because they have a serious condition and orthotics promote a healing environment or correct some gait issue. 

I think it's important to discern between just a person who's feet are uncomfortable with a serious malady. Also the length of the use. Some people will have a temporary plantar fasciitis which requires no intervention, just RICE and time, but will use an orthotic for the rest of their lives once it heals because they attribute the orthotic use to the recovery. Others might actually need it temporarily for healing. Others might require one for a long time as they get reinjured once they discontinue use. 

Overall, orthotics are way overused by those that just want comfortable feet immediately. Maximalism in footwear leads many down the default path of needing something more to help their problem. There are not enough studies nor people indicating barefoot to be a suitable alternative and many just cringe at the thought of being barefoot due to maximalist shoes being the norm.
[hs80540] (score 4, diepte 0) The barefoot stuff is relatively new.

It's also kind of at cottage industry levels. It's small companies. One of the largest is Xero and I don't think I've seen anyone else wearing Xeros in person except for my doctor and one other doctor in his office. 

It's not so much that it should or shouldn't be recommended to others. I do think that barefoot shoes in conjunction with a posture routine can work wonders on people. 

There's just also no/minimal science. Then again the science around running shoes is going to be paid for by Nike or other large brands so it's not particularly objective.
[hs90fqt] (score 4, diepte 0) > You are not born broken.

-Barefoot Ted

There's this perplexing thing to me how feet are assumed to be the exception to the rule that if you exercise a part of the body it gets stronger and healthier. Yes, there are some people who actually do have valid medical reasons or defects that require something like orthotics but we're talking 1-3% of the population. The way people talk these days you'd swear 80-90% of the population needs arch support. It's absurd.
[hsb1iih] (score 3, diepte 4) Scientists have to make a living, so they can only perform studies that somebody is willing to pay for. Therefore, money does drive the direction of research.

It would be really nice if every Ph.D was given a good salary and generous budget for research expenses and told to follow their curiosity, but that is not the current state of science.

Edit: my “therefore” sentence should have been, Therefore, people with money have a great deal of influence on the direction science drives.

And their goal is usually to make more money.
[hsb00fa] (score 3, diepte 2) Another important thing to note is that most people aren’t willing to give up their favourite shoes in favour of more minimal footwear. Lots of people simply can’t give up fashion for function. Therefore, they’ll probably end up being in less pain with orthotics + improper footwear instead of more functional, minimal footwear.
[hs80hfh] (score 3, diepte 0) There is a bit of a paradigm shift going on. A physical therapist I used to go to said that in the past they gave patients orthotics matched to the shape of the foot, but then realized the patients weren't getting any better with regards to foot and knee pain. Now she advocates barefoot walking, especially on sand which forces you to exercise foot muscles to stabilize.

There was a podcast a while back with Dr. Irene Davis about how adding cushioning to running shoes resulted in more injuries: [https://peterattiamd.com/irenedavis/](https://peterattiamd.com/irenedavis/). Cushioned shoes were unfortunately designed by people who assumed more cushioning = less impact on the joints, unaware that the muscles of the arch and calf are designed to absorb the impact of running.
[hs8duw9] (score 3, diepte 0) Custom orthotics have their place.  If you have a chronic injury, are recuperating from an acute injury, an anatomical defect, or have had a surgical intervention, or have some kind of nerve or musculoskeletal damage.    Also if you are elderly and have stuff like heel spurs, bursitis, hip or knee replacements, back surgery, etc.

Barefoot, zero drop, orthotics or anything else is  not a one size fits all situation.   I think getting an evaluation is important if you are in those categories.   We are all individuals and some people have already damaged their feet.  Some just need strengthening (and can also do exercizes in addition to some barefoot running, etc.)

"Shoes" in and of themselves can be a problem.  I remember my dentist telling me, when I asked about the myriad of bite, jaw, and teeth problems people have, what was the cause?  And he said:   "Dentisty".        You just never end up with what you started out with, once you have to start fixing things.   LOL    The key is to not develop stuff that needs fixing.

Perhaps shoes are the same villain as dentistry, if you were to ask "what is wrong with most of our feet?"  "shoes"!
[hs9fa93] (score 2, diepte 1) > In the end, most people don't care to put in the work and resolve a problem. And the vast majority of healthcare professions are illequiped to fix mechanical problems.

This, a million times this.

When I used to work in a running shop, I had a Physiotherapist come in for a 'gait analysis' (Calling it a gait analysis is very generous, we just looked at if they over pronated, I hated doing them). I noticed that she was running with a lot of tension in her shoulders. Her response? She had an injury but couldn't be bothered doing the necessary rehab to fix it. She is literally helping people rehab for a living but can't be bothered to do the rehab on HERSELF.

That was a very eye-opening moment for me. If a physio isn't willing to put the effort in to fix biomechanical issues they are having, then the general population definitely aren't going to.
[hs76w0l] (score 2, diepte 0) Have a read of Katy  Bowman - either books or articles on her website, or her podcast.

[https://www.nutritiousmovement.com/blog/](https://www.nutritiousmovement.com/blog/)

She's a biomechanist
[hsbcsf6] (score 2, diepte 3) I agree in principle. Are most shoes over-engineered? Yes. Do, like many things in our band-aid culture, people reach for easy, short-term solutions, or fall for gimmicky, salesy solutions? Of course.

All I'm saying is that there's still a % of people who benefit from orthotics, and even some types of mainstream running shoes, even if it's a minority of total consumers.

Only Sith deal in absolutes, my friend :)
[hsboh4p] (score 2, diepte 4) That’s such a cool phrase.

Yeah it’s fucked, as in the band-aid culture. For example I’m out here with chronic sinusitis, and there’s nothing out there that tackles this root cause, there’s only band-aids, meds that you take today, and if you don’t take tomorrow it’s back to where you were. Fucking hate that.
 
“Obi-Wan said and Anakin saying, “If you're not with me, then you're my enemy.” Now, that is an absolute; it's a statement that slices all the complexities out of relationships and principles, leaving nothing but a binary choice.”
(33 reacties met lagere score weggelaten)

=== THREAD 1lmnloe ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-06-28  SCORE: 20  REACTIES: 49
TITEL: what are some good shoes/insoles for flat feet?
POST (source_id=post):
I (18f) recently started working 8 hour shifts at a restaurant in my local theme park. my upper back has hurt constantly hurt since Oct 2023, but it hurts even MORE to the point of slowing me down. along with that, my flatass feet throb after every shift.

some redditors told me my foot and back pain are from having bad shoes. I was told to get insoles or better shoes, so I came here. I can afford to spend $150-200. i also have to get no-slip shoes, due to my restaurant environment.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n08urkh] (score 11, diepte 0) Leather with a steel arch.

Female - my wife, who is an optician with arch supports, due to wearing sneakers for over 10 years, is Dromedaris.  She gets 5 years out of a $200 pair, and they are resolable.

www.dromedaris.us 

Male - 43 years hoping from factory cement floor to carpeted office.  Recorded as walking between 2-4 miles daily.  My goto is San Antonio Shoe Company.  I wear their Ambassador and Aden Oxford lines ($250).   My original pair of Ambassador's lasted 13 years and were just resoled by the factory for $150.

www.sasshoes.com
[n08u5n9] (score 7, diepte 0) Superfeet are the best!  I like the Green ones.
[pa5yhqp] (score 7, diepte 0) Shoes first: look for a firm heel counter, a stable (not super soft) midsole, and a removable insole so you can swap in something better. Stability models from Brooks, Asics, and New Balance are common picks. For the insole, Stride makes custom ones from a smartphone scan and gait analysis, made by a podiatry lab, $249. Pairing a stable shoe with an insole matched to your arch tends to work better than trying to fix everything with the shoe alone.
[n08rk8k] (score 6, diepte 0) Check out the brand Sole. I just got two pairs and they’re magic. Eco friendly made from recycled materials and sturdy! These will last forever
[n09fpck] (score 5, diepte 0) Shoes with a lot of cushion bother my knees and back.  Now I like to wear zero-drop shoes with the insoles removed.  Seems backwards, but works for me.
[n092jhw] (score 4, diepte 0) Flat feet over here. For decades I wore insoles but they have me shin splints. Nowadays shoes are made to support flat feet instead of trying to correct them. Hokas have been life-changing for me.
[n097xjj] (score 3, diepte 1) Superfeet are my go-to as well. Seem to last quite a while and I’ve liked both the blue and the green ones (can’t remember the difference).
[n098q0i] (score 3, diepte 0) Best Shoes for Walking + Arch Support Tips

Been practicing podiatry for years and figured I’d drop some real-world advice here, especially for those struggling with foot pain after walking or standing all day.

Best shoe hands down?
Ugly as sin but worth every penny: New Balance 928M

Solid arch support

Extra depth so you can throw in OTC orthotics

Comes in non-slip versions for work environments

Wide sizes available

Not winning any fashion awards, but your feet will thank you


Orthotics I recommend:

Redi-Orthotics navy blue rigid > PowerStep (also rigid, but Redi holds up better long-term IMO)

Don’t buy flimsy gel insoles from the drugstore – those are just cushioning, not support


Break-in schedule (YES, break them in):

Day 1: 1 hour

Day 2: 2 hours

Day 4: 4 hours

Day 6: 6 hours

Day 8+: Full day wear
Do NOT go 0–10 hours on day one or you’ll hate them and blame the shoes


Around the house?

Birkenstock Arizona is your indoor MVP. Great support, your feet stay aligned, and you’re not walking barefoot on hardwood all day.


Bonus tip:

If your feet are barking or you need a little extra support: try the FS6 OrthoSleeve foot sleeve. Great for plantar fasciitis flare-ups or long days.


Stay supported, friends. You only get two feet—treat them right. 🦶🦶
[n09kxhj] (score 3, diepte 1) I was going to say the exact same thing.

Altra / lems are my go to for everything.
[n08rr7o] (score 2, diepte 0) I dont have a rec for insoles but look into getting thick natural fiber socks as well. Truly helped me. Happy to dm some of my favs if you like. Good luck! 💕
[n08rvdg] (score 2, diepte 0) I see a lot of restaurant workers wearing Dansko or similar.  Not what they used to be but very good.
[n09fz01] (score 2, diepte 2) IIRC, Green is for us chonkers. 6’, 220 lbs here.
[n0bxa0p] (score 2, diepte 3) I had a pair of xeros for the gym but they fell apart in a few months so I replaced them with avancus power lifting shoes.
[n0ahpgp] (score 2, diepte 1) Same here!! Truly life changing
[n0ahx3d] (score 2, diepte 2) @OP Vivobarefoot is one I like, most of their styles are under $200
[n09ys9k] (score 2, diepte 0) Middle aged flat footer and bartender here.

Just get good shoes. It's worth the investment. And while I'm here telling you to piss away your money, get 2 pairs. I treat my work shoes like I treat my running shoes. I never wear the same pair 2 days in a row. If it makes sense for recreational hobbies it makes sense for my job. The best I've found are On Clouds. They even helped with my plantar faciitis.
[n0bs7lp] (score 2, diepte 2) It gives the shoes time to bounce back so it doesn't feel like walking on concrete every day. If you have been a runner or know one, they all have at least 3 pairs of running shoes in different stages of wear. I have 7.
[obk5irb] (score 2, diepte 0) Let's start with the shoes... The most important elements are a wide toe box, having zero heel lift, and a cushioned base (not so cushioned though like Hoka). For my patients I recommend Altra shoes as they have all the above elements. I would start there and see if it helps. 

If it doesn't help, add on some orthotics/insoles. For my patients looking for a cheaper option, I recommend powerstep as it has a rigid orthotic shell to provide the arch support you need. If you want something with a bit more customization, look at Stride Soles. (I'm biased as the chief medical officer) but they are made from molds or your feet and based on analyzing your gait pattern so the outcomes can really be remarkable for those who haven't found success with OTC options.
[n08r2gs] (score 1, diepte 0) Hello /u/Embrrssedthrwaway! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[n08r2hp] (score 1, diepte 0) Hello /u/Embrrssedthrwaway! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[p32b8y1] (score 1, diepte 1) Damn.  They are just as pricey as superfeet and power step
[n0ibm2l] (score 1, diepte 1) Second Superfeet green / carbon.
[n08u9ee] (score 1, diepte 0) Dansko or Birkenstock Professional.  With your feet, Birkenstock might be better as the cork footbed will conform to your foot in time.
[n08urkd] (score 1, diepte 0) New Balance with medium support.  If you need more support pick up a pair of Birkenstock “blue” inserts and slip them under the insole.
[n08zn0b] (score 1, diepte 0) Hoka
[n0927ii] (score 1, diepte 0) I love my xsensible stretchwalkers for my long, narrow, flat feet.   

For insoles: anything with high arch support.
[o9vq16o] (score 1, diepte 1) Is there a specific line of hokas you would rec?
[o9wlc1v] (score 1, diepte 2) I get the Clifton. But they have a pretty neat tool on their website to help you find the right one. And they have the specs on the website, so once you find one line that fits you, you can find other models (I find the heel drop stat to be a good indicator for me.)
[oo0iz9b] (score 1, diepte 2) I also have super flat feet and get shin splints if I don't have the correct support for my arches. I recently went shopping for new sneakers and decided to try a pair of Hokas to see if they lived up to the hype. I decided against and to go with my usual: Brooks Adrenaline. They were more supportive to my foot than all the Hokas I tried on.
[oz6xldo] (score 1, diepte 3) Old comment but I also have flat feet and the Brooks adrenaline are fantastic.
[n095i9q] (score 1, diepte 0) Do Hokas make non slip shoes? I’d look and see.
[n0brdj5] (score 1, diepte 1) What about the custome made insoles? I was planning on booking a podiatrist appointment for it
[n0fl48a] (score 1, diepte 2) I would try everything else first. Custom orthotics usually not covered and can be upwards of $400-600. Call ur ins company to make sure they're covered first before booking any appt.
[n0gw87s] (score 1, diepte 3) I will book a podiatrist appointment, I went to physiotherapy and they didn’t recommend them. I also got an ankle sprain in January that still haven’t fully healed
[n09fmqt] (score 1, diepte 0) Look into Birkenstock insoles if you don’t want to get the shoes themselves that way they can be more versatile in various shoes. I’ve had a pair of those insoles for about 12 years and am just now getting rid of them but they served me so well that whole time with no pain or discomfort.
[n09fqvj] (score 1, diepte 1) Also recommend looking into the croc bistro style for an affordable option thars very comfy
[n0bux8g] (score 1, diepte 2) I'm a Lems/Xero guy, but I'm intrigued by Altra.  They look better, but I recall hearing that they weren't all that durable.  I guess Xero isn't all that durable, or attractive for that matter.  But damn are they comfortable.  My experience with Lems is that they are way tougher than they look, which I like.
[n0bvhoa] (score 1, diepte 3) I've never tried Vivo, but I've been interested in those.  I wear Lems and Xero.  I'm actually waiting for some 4th of July sales to pick up a new pair of each.  Cheers.
[n0bwtjg] (score 1, diepte 3) Vivo quality is not great.

I knew quite a few people that used to wear them and they all recommended that I purchase something else.

This is in a power lifting gym so not heavy use.

The stitching fell apart / the soles came unglued / the material split where they flexed at the toes.
[n09hjd0] (score 1, diepte 0) I’ve got flat feet too—Dansko XP 2.0 clogs plus Superfeet insoles saved me. No-slip, comfy, and my back stopped hating me.
[n09rvbs] (score 1, diepte 0) Keens!
[n0brjfq] (score 1, diepte 1) Why not the same pair two days in a row?
[n0bspmy] (score 1, diepte 3) Cool. I tried to run but couldn’t, I have flat feet and all shoes hurts. I like the on runnings as well and just recently bought new balances, will start alternating shoes.
[n0btyb3] (score 1, diepte 4) Have you tried Mizuno? They were the first pair of running shoes I ever bought that were fitted for my feet. I have 5. The arch is still present but nothing like say Brooks. Who are known for the harder arch. I found Saucony to be pretty decent to my non existent arch as well.
[n0cztqg] (score 1, diepte 5) Never seen or heard of mizuno but was just browsing saucony the other day
[n0dn7c2] (score 1, diepte 6) Check it out but go to a store that has a treadmill or some other kind of device to see how to step. They can recommend a shoe based on how your feet hit the ground.
[n0agty3] (score 1, diepte 0) Duck feet here. I can’t do SuperFeet—that little bit of arch ends up hurting in no time. I’ve done insoles from both a podiatrist and a chiropractor (the latter is MUCH cheaper and same quality) as well as online outfits such as upstep.

But I found some insoles on Amazon a few years ago—Samurai and Samurai Sumos. I LOVE these insoles. Cheap enough that I have enough pairs to put into multiple shoes (so I don’t need to swap them all the time) and I think other than a couple my puppy chewed up, they are all still in service 5-7 years later. They’ve done wonders for me. I put the sumos in my work boots and the normal ones in my sneakers and so forth.
[n0b1cw8] (score 1, diepte 0) Orthotics and some hokas
[n0bqb3m] (score 1, diepte 0) Go to your local “fleet feet” store and have your feet mapped so the best recommendation can be made.
[n0brg6w] (score 1, diepte 0) Brooks and Dansko are very good.
[n0cu2v6] (score 1, diepte 0) Superfeet at REI
[n0cxohu] (score 1, diepte 0) Hoka Gaviota and Brooks GTS are some of the best for flat feet. Very comfortable.
[n0ghncl] (score 1, diepte 0) Superfeet for insoles. Shop at Orthofeet for shoes.
[n0gkdna] (score 1, diepte 0) My go to has become FP Game Changer insoles. Throw them in the oven to soften them up, then walk around in them and they mold to your feet. Not too cushy, just enough support.
[n0hvp8i] (score 1, diepte 0) I have flat feet and worked in restaurants for years. I always wore Danskos and Brooks, both were great and helped me with the long shifts. I also worked in a screen printing shop with hard concrete floors and Danskos were great there as well. It made a world of difference working when I started buying good shoes, it is definitely worth it! I'm no longer in the restaurant world and sit at a desk now, but I still wear Brooks for walking and they help out a lot.
[n1urnua] (score 1, diepte 0) I had the same issue working in retail standing all day on flat feet was brutal. I ended up trying insoles from fpinsoles.com and noticed a big difference in heel and back pain. They mold to your foot and absorb up to 90% of shock, which is more than any other insole I’ve come across. You can see how they compare in the lab tests at insolewars.com. Might be worth checking out, especially for long shifts.
[o7jxtre] (score 1, diepte 0) Honestly, your back pain is probably your flat feet complaining. Flat Shoes designed for long shifts make a huge difference. I personally like sneakers or work-specific flats that have roomy soles and shock-absorbing midsoles. Adding an insole for flat feet can help spread your weight more evenly. Avoid shoes that force your arch too much, it just makes the pain worse after a long shift.
[o7onhax] (score 1, diepte 0) I’ve been in your shoes, literally. When you’re on your feet eight hours at a restaurant, Flat Shoes with good cushioning are essential. I found that brands like Dansko or Alegria make Flat Shoes with wider toe boxes and removable insoles. You can swap in high-quality orthotics for flat feet without sacrificing the no-slip requirement. It’s a game changer for both your feet and your back.
[o7prydq] (score 1, diepte 0) I feel your pain. Flat Feet are brutal on long shifts. For Flat Shoes,you want something that’s both supportive n roomy. I’ve had luck with Dansko n Skechers slip-resistant lines,n then I put in an orthotic specifically for flat arches. It’s like walking on clouds instead of punishment. Make sure the shoes have removable insoles so you can customize them.
[o7tkhj8] (score 1, diepte 0) I had a similar experience when I worked retail and was on my feet 10 hours a day. Flat Shoes with a solid base helped, especially those with slip-resistant outsoles. Some restaurants allow sneakers that meet the dress code, which is perfect for swapping in your own insoles. Trust me, your upper back will start thanking you after a week of proper footwear.
[o7whlqe] (score 1, diepte 0) I get why this is overwhelming. You’re young but standing on flat feet for hours can really ruin your back. Flat Shoes with wider soles and soft but supportive insoles help immensely. No-slip doesn’t mean boring—there are plenty of stylish options designed for restaurants. Once you get the right pair, you’ll notice less foot throb and your upper back won’t feel like it’s carrying your whole body weight.
[opbq7b8] (score 1, diepte 1) Second Stride Soles FWIW
[oruar3l] (score 1, diepte 1) Actually I think this is the best advice - Stride Soles with some Altra shoes
[owqe1c3] (score 1, diepte 1) For me too! Went with Stride!
[p67kklp] (score 1, diepte 1) Thank you ill try
[ojjkx0k] (score 1, diepte 0) You can check out [these](https://www.reddit.com/user/kyoster/comments/1reatl8/best_insoles_2026/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button) insoles on amazon as they're pretty solid, they're all different and differently priced, when i was looking for some insoles this one post was pretty useful.
[ojw9lu8] (score 1, diepte 0) You can check out insoles on amazon as they're pretty solid
[okoryq9] (score 1, diepte 0) You can check out amazon
[okv6soi] (score 1, diepte 0) Well, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: sprinsole, fitmyfoot, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.
[opci0ix] (score 1, diepte 0) StrideSoles is what did the trick for me.
[or233cz] (score 1, diepte 1) i work food service too. feet were toast by hour 6. switched to stride and the scan is what got me to try them, drugstore insoles always felt like they were built for someone elses foot.
[otzwii3] (score 1, diepte 1) same!
[oqn9mx3] (score 1, diepte 0) When I was searching for insoles, a post like this was actually pretty helpful and gave me a good starting point.
[os8h7xn] (score 1, diepte 0) I used to think sore feet were just part of being on my feet all day. Turns out decent support makes a much bigger difference than I expected.
[oxdlrju] (score 1, diepte 0) As someone who has been struggling with flat feet, I’ve tried numerous solutions, but **Stride Soles** have truly made a difference. These insoles are specifically designed for comfort and support, and they’ve exceeded my expectations.

First and foremost, the arch support is fantastic. The high arch design provides the stability my feet desperately need, alleviating the pressure that often triggers my plantar fasciitis pain. I’ve noticed a significant reduction in discomfort during my daily activities, whether I’m walking, standing, or exercising.
[n0bjrhs] (score -1, diepte 0) You do not buy shoes for flat feet, that's not a thing.  If you want insoles, see a podiatrist or go to a foot store that makes them.

