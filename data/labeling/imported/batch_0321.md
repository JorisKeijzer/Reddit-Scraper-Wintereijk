# Label-batch batch_0321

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
Schrijf het resultaat naar `batch_0321.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 6spknn, 1gtufwe, ftf09o, tilll3, 11i8i6g, 15q8tqz).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 6spknn ===
SUBREDDIT: r/rheumatoid
DATUM: 2017-08-09  SCORE: 1  REACTIES: 11
TITEL: Trying to help my mother-in-law
POST (source_id=post):
Hello,

I don't really know how to begin, so I'll try to go straight to the point. My mother-in-law worked all her life, and now that she's finally retiring, RA has never been so agressive. 

I'm not very close to her, but we have a good relationship. It makes me very sad to see her suffering and my husband feels powerless. She makes all her medical decisions herself but we're trying to help and investigate options, since she's not really an Internet kind of gal' :)

She is 62 years old (diagnosed like 30 years ago, unfortunately RA runs in the family). She had light symptoms the first decade, then it became more present in her daily life (opening a can, a bottle, getting out of the car, picking up something on the floor were complicated actions to do). 

For the last five years, things are only getting worse and worse. It has come to the point where she now struggles to walk. She has deformities, mostly on her hands and feet.

On top of that, she has a delicate medical history. Ten years ago, she had breast cancer, treated with radiation therapy and surgery (mastectomy). On this side, she's safe now and being checked every year. 

Ultimately, they discovered she has a low count of platelets. Docs gave no explanation nor medication. 

She has a low dose of prednisone to help with the RA, but she's in pain every day. My mother-in-law is seeing a rheumatologist every six months, but she has no serious treatment. I bet due to her complicated medical background.

Two questions:

1) Doctors told her lately they will discuss the possibility to give her Enbrel. I didn't say anything yet, but it bothers me a bit because there are some concerns with cancers and infections in general associated with this medicine on the Pfizer notes. So giving her cancer history and her platelets disorders, how could she be a good candidate ?

2) She's very open to alternative medicine as a complement (tried acupuncture and magnetism with no success - her family does not approve but it can't hurt, so...). Do you know if any supplement, tea, plant or anything could help ? I know there's no miracle otherwise you guys would not be there. But has something helped you a tiny bit with the pain ?

Thank you for taking the time to read this. I apologize if I made some mistakes, I did my best but english is not my mother tongue.

**TL;DR: Worried stepdaughter looking for natural supplements that could ease a bit her mother-in-law's symptoms. She's 62 years old, has agressive RA and is currently waiting for a real treatment aside from prednisone, which is not helping much.**

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dlelgko] (score 9, diepte 0) 1) The cancer risk is pretty much basically zero, but the FDA slapped a black box warning on it to play the CYA game which is why you hear about it. Unless she's had lymphoma before there's no concern that would outweigh the benefit. 

2) There is no alternative treatment that will change the course of the disease. Those might help her day to day pain or symptoms, but will not treat the underlying disease. I don't use anything other than a TENS device and I know that tumeric in your diet is an anti-inflammatory. 

Further, prednisone is not treatment for RA. It's symptom management only. It is not affecting the underlying disease. She needs a biologic to hit it fast and hard, IMO.
[dlen68b] (score 6, diepte 2) A lot of patents expired in 2012, which is how we have biosimilar humira and remicade and enbrel, which means they have been around for at least 20, possible up to 30-40 years prior (life of one patent + 1-2 extensions that they get for additional indications of the medication). I did a quick search, the molecule of Humira has been around since 1993. Remicade first in 1999. 

Long enough to know it helps, enough that we know it doesn't kill people, not long enough to definitively say anything about pregnancy other than retrospective studies which indicate moderate safety. 

We haven't seen life expectancy increase for RA patients since the 90s, but we have seen improvement in quality of life. So it's not shortening anything, which is good. 

It's safe in the elderly, here: https://www.healio.com/rheumatology/rheumatoid-arthritis/news/online/%7B73bad17e-015b-4b46-80fa-52779c97409d%7D/no-difference-in-safety-of-biologic-agents-for-ra-seen-between-oldest-patient-groups 

So I'd say it's about as safe as we could expect. There is active and on going post market analysis run by the pharma companies and by the FDA, which has pulled drugs from the market before. We call this colloquially a phase 4 clinicals. some notable heart meds and things like thalidomide if you want to research. 

So I'm pretty confident they benefit that they provide in terms of disease suppression out weighs the risks, presuming the side effects are tolerable for any individual.
[dlenc14] (score 5, diepte 2) > I know the course of the disease can't be changed

Except that it can. You can't stop the disease, but you can alter it's progression and to some degree, prevent joint damage. With medications called DMARDs or biologics (common ones are plaquenil, methotrexate, humira, enbrel, remicade).
[dleo442] (score 5, diepte 4) Any of those are preferable to prednisone, especially in the elderly. (except methotrexate probably). Biologics have been shown safe and effective in the 65 and 75 year old populations. I linked an article in another post here.
[dlemwog] (score 5, diepte 0) As /u/zebra-stampede says, anything you find will not stop the disease course. Things like prednisone will limit inflammation (at a cost), but won't stop the diseases progress. That's why biologicals and DMARDs are needed. 

As an aside, if the mother-in-law has had untreated RA for 30 years and has deformities, prednisone won't help (it would help swelling). 

You could ask for some meds to manage symptoms while you decide on a course of action. But to be honest, she needs to be on a biological and/or DMARD now.
[dlenp8z] (score 3, diepte 3 OP) Understood. Even considering her age ? 

Thanks for the medication names, I'm writing that down to see if they're available in my country. I know Enbrel is and she'll know shortly if she can take it.
[dlemos0] (score 2, diepte 1) (A bit off topic - sorry): Something I have thought about from time to time... biologicals are quite new (I think Actemra has been around for ~6 years); do we really have any idea on the long term risks? There isn't much that would stop me from taking Actemra, given the low risks, but I do wonder about how much testing on long term effects are actually done)
[dleniu0] (score 2, diepte 1 OP) Thanks a lot, it really helps.

She had one treatment in the past, not super effective and I never knew what it was exactly, she had to stop it when cancer showed. It was not a biological, that's for sure. 

As for your previous comment, I understand your concern, I thought about it too. She's the one with the final word but in her situation, I personally would take the risk to see her live the next ten years happy, enjoying retirement, being able to travel and do what she likes, with fewer pain (I know the illness won't vanish), even if it has to have consequences at the end of her life. Without treatment, she's being miserable, and with the retirement coming soon I fear she'll get depressed.
[dlemxpc] (score 1, diepte 1 OP) Thank you very much. 

I know the course of the disease can't be changed, just wanted to know if anything could help her a tiny bit with pain management. It is so frustrating to be powerless. I'll take a look into the TENS device, didn't even know it existed, and turmeric can be easily tested too, thank you for the suggestion !

Yep, I agree with you on the prednisone situation. Maybe the key would be to go see another doctor to try and get a proper treatment.
[dleo4zt] (score 1, diepte 4) > https://www.healio.com/rheumatology/rheumatoid-arthritis/news/online/%7B73bad17e-015b-4b46-80fa-52779c97409d%7D/no-difference-in-safety-of-biologic-agents-for-ra-seen-between-oldest-patient-groups
[dleobk9] (score 1, diepte 4) Most people have few if any side effects from enbrel, before it stopped working it was great for me.

=== THREAD 1gtufwe ===
SUBREDDIT: r/rheumatoid
DATUM: 2024-11-18  SCORE: 5  REACTIES: 11
TITEL: Wrist Guard Recommendations?
POST (source_id=post):
Hey everyone! Wondering if anyone was a good hack for keeping your wrists neutral and safe while sleeping? 

I've been using these copper compression gloves for general finger/hand/wrist pain. They're good for daytime when I have to work on the computer or do stuff around the house aren't helpful at night because I can still flex my wrists in them so I still end up with TRex hands at some point during the night. 

Anyone have a good brand/product they can recommend? I've seen the wrist guards that weight lifters use but those seem very heavy duty and not sure if I could sleep in them. Also, don't these things cut off your circulation? Are they even safe to wear at night? Any personal anecdotes or tips the community would be willing to share would be helpful. Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lxp3kik] (score 3, diepte 0) [ComfyBrace](https://a.co/d/1uRg2UQ) is the best one I’ve ever had because it’s softer than the ones with a plastic or metal rod and it’s reversible for use with either hand. The ones in the pic on your post, OP, won’t hold your wrists in any kind of position.
[lxr1snn] (score 2, diepte 2) They’re definitely not seamless, but they’re very adjustable for a comfortable fit. There are beads inside that make it much more comfortable against your hand and wrist.
[lxu04hz] (score 2, diepte 2) I've never tried working out with them. I do use them occasionally for typing or driving. I should probably replace mine. I've had them forever and they aren't as sturdy anymore
[lxrk8i1] (score 2, diepte 0) I got the ones in the picture and they are very comfortable
[lxtmik2] (score 2, diepte 0) I’m currently wearing the same ones in the picture above! No complaints so far! They run a little small though.
[lxux83s] (score 2, diepte 0) United Ortho thumb immobilizer wrist brace. Had to sleep with one on both hands at night if I wanted to have any use of my hands the next day before they switched me to a biologic.


https://www.amazon.com/United-Ortho-70313-PatientFORM-Splint-Right/dp/B07K6MMTH5?ref_=ast_sto_dp&th=1&psc=1
[lxv1juk] (score 2, diepte 1 OP) Nice! I like that they have an extra small size and that it has 3 straps so you can really customize how tight it is in different places. TY!
[lxpcwgt] (score 1, diepte 1 OP) Thanks! I see this one has a splint and is wrappable, cool. How do these feel when you're sleeping in them? Are they completely seamless?
[lxtu89k] (score 1, diepte 3 OP) Oooh beads! That sounds nice.
[lxpo1dq] (score 1, diepte 0) I use these to sleep in. They're sized for women though, I don't know your gender. But they keep me from curling my wrists while I sleep. And they're really comfy
https://a.co/d/96NliWR
[lxtuky5] (score 1, diepte 1 OP) I'm a woman and I have very small hands so this is a great recommendation, thank you! You ever work out in these or just use for sleep?

=== THREAD ftf09o ===
SUBREDDIT: r/askscience
DATUM: 2020-04-02  SCORE: 1  REACTIES: 0
TITEL: Could shoe insoles made with copper prevent stinky socks?
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

=== THREAD tilll3 ===
SUBREDDIT: r/Supplements
DATUM: 2022-03-20  SCORE: 30  REACTIES: 91
TITEL: I am having cold feet and hands recently
POST (source_id=post):
Even when it’s not cold here, I feel tired, cold, distracted . I don’t sweet as i used to be. 
this is my daily intake
*Vitamin c, b6, b12, b9, iron - (M) *omega 3 (1000mg Epa, 500 mg DHA) - (M) *Magnesium Glycinat 100mg (M) *Methiylphenidat 10mg (M) *L-Thianine 100mg (M) *L-Tyrosine 500mg (M) *choline 250mg with Alpha-gpc 100mg (M) *Methylphenidate 10mg (A) *Magnesium 100mg (A) *Methylphenidat 10mg (E) *Magnesium Glycinat 100mg (E) GABA (N) 750mg *L-tryptophan 500mg (N).
Which deficiency could I possibly have ?
NOTE : I have had this issue even before taking Ritalin, it just got worse recently

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i1esoe9] (score 10, diepte 0) I had low ferritin when my hands and feet were cold.
[i1f27cd] (score 10, diepte 0) Cold hands and feet and not sweating are hallmark signs of sub optimal thyroid function. Get a thyroid panel done and/or you can work on things that should naturally help like optimize sleep, lower stress, COMSUME ENOUGH CALORIES TO MEET YOUR NEEDS, consume optimal fats, proteins, and carbs that work for you. DO NOT OVER EXERCISE.
[i1fo4yh] (score 10, diepte 0) >**I don’t sweet as i used to**

This is a big sign of possible hypothyroidism. When thyroid hormones FT4 and FT3 are too low even within the normal reference range, metabolic rate is decreased, and the ability to sweat also decreases.

&#x200B;

>**cold feet and hands**

This can also be a sign of hypothyroidism. Low thyroid hormones cause decreased metabolic rate and decreased body temperature. Cold hands and feet can also be a symptom of Reynaud's Syndrome, which can be connected to autoimmune disease, such as autoimmune hypothyroidism, as well as others.

**These 5 tests tested together\* will rule out any type of thyroid disease: FT4, FT3, TSH, TPO/ab and TG/ab.**

\**Blood draw for thyroid labs must be first thing in the morning when TSH is at it's highest level during waking hours.* Ideally, blood is drawn as soon as the lab opens, so at 7:30-8:00 am. Blood late morning or afternoon runs the risk of a missed diagnosis because TSH is at it's lowest level of the day in the afternoon.

&#x200B;

Also run Iron Deficiency Panel, Vitamin D, B12.
[i1gcmhm] (score 10, diepte 0) You are taking a lot of stuff, but no multivitamins, so you  are missing some of the basics. First of all, stop taking all the supplements for at least a week, and then get your blood tested for TSH, iron, ferritin, vitamin D levels etc. Vitamin b's can interfere with TSH levels (thyroid) so it's very important to not take them before testing. I suspect hypo or low levels of iron, (despite taking iron) given your symptoms. Take care.
[i1er07w] (score 8, diepte 0) Cold hands and feet can be a result of iron deficiency anemia. People with anemia have poor blood circulation throughout their bodies because they don't have enough red blood cells to provide oxygen to their tissue.. In such cases, iron pills could help a lot. However, a doctor's visit may be warranted for a more accurate diagnosis.
[i1f9pob] (score 8, diepte 0) Look at your B6 label. Is the B6 form -xine? As in pyridoxine?

The pyridoxine form of B6 causes nerve damage over long-term use with as little as 2mg a day.

*    https://www.sciencedirect.com/science/article/abs/pii/S0887233317301959

*    https://academic.oup.com/advances/article/12/5/1911/6257780

The Pyridoxine version of B6 actually cancels out the active form and gives the symptoms of B6 deficiency.

Many cheap multivitamins and supplements use Pyridoxine. You'll notice the more expensive vitamins purposely avoid it.

> *In the last decades, various cases of vitamin B6 induced poly-
neuropathy have been reported (Schaumburg et al., 1983; Morra et al., 1993; Dalton and Dalton, 1987). People chronically taking vitamin B6 supplements reported complaints such as pain in the extremities and muscle weakness. These complaints were reversible as they faded away after stopping the supplementation. Most often, these complaints were seen when taking mega doses (> 50 mg/day) of vitamin B6 for a longer period of time.* 

> ***However, recently, Lareb reported cases in which lower
doses (2 mg/day) of vitamin B6 gave the same complaints (Lareb,
2015)***
[i1g7zhe] (score 8, diepte 4) Yes prescription stimulants are good for concatenating
[i1f3yvr] (score 7, diepte 1) Why so bitter tho…?
[i1f4ieh] (score 7, diepte 0) I'm betting good money on methylphenidate causing it
[i1fuv59] (score 7, diepte 1) I second this. Eat some fresh fruit, nuts, and seeds.
[i1g7pjt] (score 6, diepte 0) Raynaud's syndrome, diabetes, poor circulation (blood vessels), iron deficiency are all common causes. 

Could just be that it’s winter and you aren’t moving enough.
[i1enbbq] (score 5, diepte 0) Cold hands and feet are linked to a number of conditions, some not even related to nutrition. You can't really narrow it down or guess from so little information. So it's best to talk to a healthcare practitioner. Sure, it could be something as simple as a vitamin or mineral deficiency, or it could be a complex syndrome. 

It's not a bad idea to get some bloodwork done.
[i1gkwjz] (score 5, diepte 1 OP) Thanks for the advice, I will try TSH test!
[i1epm6w] (score 4, diepte 0) When did you start taking methylphenidate? Stimulants are vasoconstrictors so that might be the reason for your cold limbs
[i1f0p9s] (score 4, diepte 1 OP) Why not? 
I hve tried all of these
[i1f2l4a] (score 4, diepte 0) Sounds like you need iodine.
[i1frkl7] (score 4, diepte 2) I'm not suggesting you're wrong or that this is a likely cause, but are you sure you've not had it? It's hard to be truly sure when asymptomatic infections are a thing.
[i1f8apg] (score 4, diepte 0) Poor circulation
[i1focme] (score 4, diepte 2) note that fortified foods like cereals, breads, breakfast bars, etc. also add pyridoxine because apparently it's dirt cheap and there's no regulation to stop them, be sure to check the labels
[i1ezs4e] (score 3, diepte 0) It’s a common side-effect of methylphenidate and other stimulants. They restrict blood flow to the extremities.
[i1f2pzx] (score 3, diepte 3) I don't understand your need to respond like a giant asshole who thinks they have OPs needs all figured out. Cold hands and feet can definitely be related to sub-optimal nutrition which corelates with vitamins and minerals. You obviously need to go work on yourself too.
[i1fmss9] (score 3, diepte 3) Testing TSH by itself is not an ideal test for thyroid function. TSH, (thyroid stimulating hormone), is a pituitary hormone. Measuring only TSH tells you pituitary function, and not how the thyroid is responds to TSH. TSH is a messenger hormone sent out by the pituitary gland requesting the release of more or less thyroid hormone. In a healthy person the negative feedback loop between TSH and thyroid hormone functions is assumed to function correctly. However, low TSH can still be accompanied by low thyroid hormones. This can be caused by autoimmune hypothryoidism called Hashimoto's, as well as pituitary or hypothalamus problems.

**The 5 tests needed to rule out all types of thyroid disease are: FT4, FT3, TSH, TPO/ab and TG/ab.** These 5 tests will tell you if your thyroid is completely normal and healthy, as well as if you are hypothyroid, hyperthyroid, or have Hashimoto's. Grave's Disease (autoimmune hyperthyroidism) would also be indicated by these tests, plus additional tests specific to Grave's Disease are necessary.
[i1f7x52] (score 3, diepte 1 OP) Nope, I have never had.
[i1fp0q2] (score 3, diepte 0) Cold feet and hands is a sign of Iron deficiency. Iron deficiency could lead to stroke ( happened to someone close to me).  Never take this symptoms lightly.
[i1g8u70] (score 3, diepte 1) I get cold hands when its slightly chilly inside my house while im on my computer, esp in the morning, am I gonna die too?
[i1h0fx7] (score 3, diepte 0) Sounds like hypothyroidism symptoms. Get a blood test done and check your TSH, T3, T4 & free T3.
[i1ex8dc] (score 2, diepte 0) Completely agree with previous posters that you should consult with your Dr... that said and with the obligatory IMNAD disclaimer, here are some suggestions to talk to your Dr with since you are asking in supplements reddit :)

1. Lack of blood flow - could be caused by many things. Look into horse chestnut seed extract, grape seed extract and hawthorn berry.
2. If the problem is nerve related - alpha lipoic acid can help but its a long road with anything nerve related.

I had a lack of blood flow from being overweight but after losing 100lbs I still had cold feet so about 7 months ago i started heavy weight training and noticed and calf raises and squats did the most good along with the supplements i listed in #1. Mine is mostly gone at this point.

Best of luck to you!
[i1f03k7] (score 2, diepte 0) its almost certainly from methylphenidate which is a vasoconstrictor :D google raynauds syndrome. its listed as side effect of your medication. it is actually a response of your body to (physiological) stress (which is similar to anxiety in a way) and methylphenidate releases stress hormones, which increase your attetion and focus. your body may not be used to that amount of stress. if you havent been taking it for a long time, maybe you will get used to it and it trains your body to cope with that stress, that would be a therapeutic goal, since adhders often have lower stress tolerance, because part of the pathology is the nervous system being understimulated, so not having enough stress, all the time. but im not sure if that works, if you compare it to natural stressors like an hour of exercise where you can slow down if its too much and methylphenidate which is taken in multiple doses throughout the day so your constantly under stress, it doesnt seem good. 

there is plently of things you can try, but nothing is guaranteed to work. your best bet is to increase nitric oxide which improves blood vessel function and dilates them, consume foods that are nitric oxide boosters, like leafy greens or garlic and exercise and eat antioxidant rich stuff. cocoa is also a vasodilator but its also a stimulant so combining it with mph increases strain on heart, be aware of that. l-citrulline malate is an amino acid (so pretty natural) and i think its the most effective vasodilator among the natural safer ones.

and if you want to hear my opinion i think you would probably be better of without your medication (i have adhd too and taken it in the past), for several reasons i can tell you about if you want. like except if you would lose your job without it or something, like when you really need it. otherwise there are natural ways that are healthier, more sustainable, have no side effects and work better. you say youre tired and distracted, that for me is an indication that your medication doesnt work as it should anyways, i felt the same. should not be like that
[i1f1rwu] (score 2, diepte 0) Get some lab work done. Check TSH, Free T3, Free T4 for thyroid. Ferritin, TIBC, % saturation, serum iron for iron labs. Have you noticed your hair is falling out more than normal, nails brittle, appetite changed at all? Gaining any weight without changing anything? Thyroid is typically a main culprit for temperature dysregulation issues, but the iron could play a role too. That's a starting point, at the least, but there are always other things that could be the cause.
[i1f24ho] (score 2, diepte 0) It’s the Ritalin.
[i1f6caz] (score 2, diepte 1 OP) >thyroid panel

is this different from  blood test ? coz I have done blood test 5 months ago, I did not have iodine deficiency
[i1f7qng] (score 2, diepte 0) Have you had COVID? The peripheral circulation definitely seems worse post-COVID.
[i1fhjqr] (score 2, diepte 0) I have this problem too, and made a post about it recently.  I tried kelp for iodine, it seemed to give me anxiety so I stopped..causation might not equal correlation here.  Alcohol and coffee exacerbate my problem.
[i1hp1bi] (score 2, diepte 1) Kelp has way more iodine than you need, so you may have been overdosing. Too much iodine is a thing, too.
Additionally seaweeds absorb heavy metals so you really need to know your source. 

I've got hypothyroidism, I'm on thyroid replacement hormone, but I still supplement the RDA of 150mcgs of iodine daily for the other tissues in my body that need it. I use Life-Flo iodine, it's 3 drops a day, bc it's inexpensive and easy to get on Amazon, but any other one will do. Best to you!
[i1fu26z] (score 2, diepte 0) **Stop supplementing everything for 2-4 months** and see how it goes, if the signs get worse or better. **And eating healthy during that time**, with no supplements at all.

One you can take though is: L-Citrulline 4-6g per day in the morning, for better blood flow.
[i1ju17y] (score 2, diepte 5) They might help with concatenating, but they don’t help with spieling.
[i1fy3uj] (score 2, diepte 0) Why are you taking GABA?
[i1g0a7i] (score 2, diepte 1 OP) Because it helps calming down and reduce the ADHD symptoms.
[i1fy6wd] (score 2, diepte 0) Do you drink enough water? Hydration helps blood flow
[i1fzwvo] (score 2, diepte 1 OP) I drink when I am thirsty, i tried to force myself to drink water when I am not, it made no difference.
[i1h17p2] (score 2, diepte 0) I stopped sweating and stopped getting salts on my forehead during heavy exercise a few months before being diagnosed with iron deficiency anemia.  Limb tingling went away after B12.  The chills didn't go away until supplementing iodine, even though my ferritin went back in range and TSH was "normal" according to the doc.
[i1hkyya] (score 2, diepte 0) Get your thyroid checked. I have Hashimoto’s Thyroiditis, and I have the same symptoms.
[inugrk0] (score 2, diepte 1) I had EBV last year and am still suffering from all of the symptoms described above. Recognised them immediately :(
[i1i3u8x] (score 2, diepte 0) Try ordering and taking some L-citrulline malate. It will help your blood flow and provide more warm blood to your fee and hands. Trust me. 

Kyolic Aged Garlic and Horse chestnut + GrapeSeed extract are also very good. I would prescribe you all 3 supplements.. Worse case scenario it won't help with your cold hands and feet but it will help your circulatory system and immune system. Win Win.. But I think it will help you.
[i1elzrc] (score 1, diepte 0) Which ? Any do bloodwork.
If you want a better answer single out the supplement you take, eat well and sleep well.
[i1f72j3] (score 1, diepte 1 OP) this is the list of my daily intake:   
\*Vitamin c, b6, b12, b9, iron - (M) \*omega 3 (1000mg Epa, 500 mg DHA) - (M) \*Magnesium Glycinat 100mg (M) \*Methiylphenidat 10mg (M) \*L-Thianine 100mg (M) \*L-Tyrosine 500mg (M) \*choline 250mg with Alpha-gpc 100mg (M) \*Methylphenidate 10mg (A) \*Magnesium 100mg (A) \*Methylphenidat 10mg (E) \*Magnesium Glycinat 100mg (E) GABA (N) 750mg \*L-tryptophan 500mg (N) .
[i1em0jt] (score 1, diepte 0) methylphenidate vasoconstricts your peripheral vasculature. meaning less blood flow==>colder hands and feet. wear thick socks, long shirts
[i1ev0op] (score 1, diepte 1) I agree with this- see your doctor and get some labs done.  You should ask to have your thyroid levels checked if your doctor doesn't suggest it.  Feeling cold is a common sign of hypothyroidism (because the thyroid regulates temperature.)
[i1enfoe] (score 1, diepte 0) Check your thyroid. Get a full panel: TSH  free and total T3/T4 and thyroid antibodies. A lot of things can affect thyroid function. Low iron, selenium, B vitamins  etc. Cold hand and feet and not sweating are signs of hypothyroidism.
[i1ewuf6] (score 1, diepte 0) None of us could possibly know what your issue is. You would need to see a Dr and also have blood work done. There's really hundreds of possibilities of what could be causing your issue.
[i1ey1ny] (score 1, diepte 0) B12 or iron possibly for deficiencies. But it could be *anything*;  low thyroid, not eating enough, etc.
[i1f6nus] (score 1, diepte 5 OP) and you should stop being mad and complaining like a litttle baby!
[i1gpcml] (score 1, diepte 1 OP) I noticed there is some sort of exfoliated skin around the nails..
If I have any type of TSH problem, does supplementing iodine help ?
[m8g6eo5] (score 1, diepte 2) Hi did you ever figure this out
[i1faggx] (score 1, diepte 2) Ideally you would want to test TSH which is the standard thyroid function blood marker. On top of that for extra information, you also would want to check free T3, Free T4, and reverse T3. See here for more info: https://www.lifeextension.com/lab-testing/itemlc100018/comprehensive-thyroid-panel-blood-test
[i1fukhj] (score 1, diepte 4) Good points. That's why I linked the Life Extension thyroid panel which includes all of those tests.
[i1flq2i] (score 1, diepte 2) You did measured iodine? Urine iodine test? What blood tests did you have?
[i1flchn] (score 1, diepte 1) What on earth. Thank you for sharing, I had no idea. 

The only energy drink I use (Called Focus Aid) uses pyridoxine b6 at 1.7mg. That's really disappointing.
[i1g99bz] (score 1, diepte 1) I had these symptoms happen after taking P5P for awhile. All of a sudden, I felt like my legs were going to give out from under me, and suddenly I could barely walk. I crawled up to bed and was horrified. I linked it to the P5P. Luckily my symptoms disappeared shortly after discontinuing the supplement
[i1ha0ac] (score 1, diepte 2) That's odd because P5P is the form actually in your body and in real foods. I want to point out the possibility that since supplements are completely unregulated with no penalty for getting the labels wrong, there's a chance instead of P5P in your vitamin they were using pyridoxine. All it takes is one supplier change from China and a previous reliable product is suddenly very different.

Brand name or USP certified might reduce that chance but it can still happen. Every time some independent lab goes to the store and samples various things it's shocking the discrepancies they find, even on simple single substance supplements. Wrong dosage in pills, pills wildly vary from pill to pill in the same bottle. Wrong product in bottle. No active substance in the product, etc.
[i1inew5] (score 1, diepte 3) This is very interesting, I knew quality was questionable…But I was very surprised of my reaction because it was a supplement and brand recommended by a professional who had a doctorate in nutrition. And they were very up-to-date with reputable brands. Since there is no real governing entity for supplements, I can see how this could happen. Thanks for your insight!
[i1goabu] (score 1, diepte 1 OP) Yes it is pyridoxine
Is b6 pyridoxin same as p5p?
I heard p5p can help a lot with ADHD.
[i1hb6y9] (score 1, diepte 2) There are at least six forms of B6, three available OTC  

P5P should be okay at normal doses (always avoid mega doses like 1000%+ of RDA because too much of any vitamin can teach the body to turn off other conversion processes)

https://lpi.oregonstate.edu/mic/vitamins/vitamin-B6
[i1fi37r] (score 1, diepte 1 OP) Iodine does not make me tired, but it let me drink more water, it did not really make a difference .
You still don’t know the reason behind it ? Are you taking any supplements?
[i1fxa25] (score 1, diepte 2) Thats a joke, right? Stop taking your supplements which make you sick, eat healthy.
[i1fzrbb] (score 1, diepte 3 OP) ritalin helps with concatenating
[i1ge45k] (score 1, diepte 2) If it was me, I wouldn't risk it because of some cold hands. Brain fog is far more destructive to the several thousands of dollars you'd be jeopardizing. Drop everything after the exams, or you can start dropping one-by-one, ones you don't think would mess with your mental wellbeing. But of course, the quickest way to find answers is to get scheduled for a blood test ASAP and adjust accordingly
(13 reacties met lagere score weggelaten)

=== THREAD 11i8i6g ===
SUBREDDIT: r/Supplements
DATUM: 2023-03-04  SCORE: 7  REACTIES: 49
TITEL: PLEASE READ; cold as ice hands and feet (not Reynaud) and memory problems
POST (source_id=post):
I struggle with these on a daily basis, along with moderate constipation and delayed ejaculation (don't know if it's relevant) . I would also mention brain fog but since starting to drink garlic water (can't tolerate the smell of raw cloves) it has gotten less severe but my memory is as faulty as ever. Combining these symptoms together, what do you think is best for them? I wonder if investing in some garlic would  yield any benefits given how good I feel on just garlic water.

EDIT : Here are my test results :

TSH 1,106 //1,169 a year ago. 

FT3 4,52. 

FT4 10,65. 

Ferritin 68. Hemoglobin also normal. 

B12 580. 

Vitamin D 32.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jawwn58] (score 11, diepte 0) Go to the doctor and ask for a full thyroid panel: TSH, free T4, free T3, and both thyroid antibodies- TGAB/thyroglobulin and TPO/thyroid peroxidase.
[jax1ltk] (score 6, diepte 1) Yup, was gonna suggest thyroid panel as well. Wouldn't hurt to check ferritin as well since iron deficiency can often have very similar symptoms as thyroid problems.
[jax7dun] (score 5, diepte 2) What are your numbers for these?
[jax2jf1] (score 3, diepte 0) Thyroid.  Get the full panel done. Pay special attention to Free T3
[jaxqh7p] (score 3, diepte 0) In addition to thyroid, have your levels of B vitamins checked. I had cold/numb hands and feet and it turns out my B12 and B6 levels were waaayyy low. I didn’t have any cognitive deficits but B deficiency can cause them. Luckily it’s an easy fix. I take whopping doses of both to maintain my levels within the normal range and it’s fine.
[jaxuwit] (score 3, diepte 2) Good.
[jaydd1d] (score 3, diepte 0) I read reviews on iherb under Now brand potassium-iodine combo supplement that had numerous mentions of it addressing these issues. I had cold hands and I just started taking kelp and the potassium iodine combo, lately they haven't been very cold or under circulated. Ive had problems with hand circulation for years. I will see if this keeps up.
[jaywaff] (score 3, diepte 0) I've had a doc tell me the cold feet could be your thyroid.  
I had the same issues and instead of giving me synthroid for slightly elevated tsh, he gave me dessicated thyroid, which helped.
[jazn0n5] (score 3, diepte 0) Unfortunately, there’s a heap of nutritional deficiencies that can cause cold extremities.

Copper is an interesting one to look at, especially as folks are going nuts on zinc supplements these days. Beef liver supplements are a great source, bioavailable and comes with b vitamins etc. Whole vitamin c is also another good source (tyronsinase). 

If it is copper you may also find issues with nerves in general like weakness and also immune function.
[jazpa6y] (score 3, diepte 0) Try iodine, worked wonders for me. I do a drop or two in my coffee every morning.
[jax2cu0] (score 2, diepte 2 OP) Ferritin as well as iron all good.
[jax2a7g] (score 2, diepte 1 OP) Yeah I did check TSH, T4 and T3 as per my GPs instructions, but he never mentioned the others though.
[jay0mcw] (score 2, diepte 1) What are some causes/reasons for high thyroid? Why does it happen and what is it exactly? What are the symptoms? Is it bad?
[jaxk37k] (score 2, diepte 0) Based on what you've described, there are a few possibilities for what could be going on. The cold hands and feet could be a circulation issue, and the memory and brain fog could be related to a nutritional deficiency or even stress. The constipation could also be a symptom of a nutritional issue or a digestive problem. Drinking garlic water might be helping your brain fog because garlic has some antioxidant and anti-inflammatory properties that can be good for your brain, but it's hard to say if it's directly related to your other symptoms. see a doctor to get a proper diagnosis and figure out the best course of treatment.
[jaxu81p] (score 2, diepte 1 OP) No, I don't have a heart disease
[jaya9mm] (score 2, diepte 2) PAD is literally the peripheral arteries away from the heart. You don’t need to have heart disease to have messed up blood vessels in other places in your body. Not claiming you have PAD, but I’m explaining that there is a distinction
[jay53lv] (score 2, diepte 0) Many people lack Iron and iodine- which I take daily for similar problems- however - hormone panel at ultra labs for 12.95 for a bunch of test or life extensions- 

You can explain problems to primary care first and ask them to run all the test people are referring too- then if they become stubborn I get on the back of my insurance card, call the number ask for an emailed list of doctors, and find a new one that will accommodate what you want, not always what they want! 

I also take Diosmin &amp; Hesperidin from swanson- it helps your blood circulation- 

There’s a supplement for every problem about- but doctors will want you to be on drugs- tread carefully
[jay5xmt] (score 2, diepte 0) Too many refined carbs
[jaym07r] (score 2, diepte 0) Definitely start taking sea kelp , lower your stress levels and ya thyroid stuff but I wouldn’t suggest full sending to medications yet
[jazmz5q] (score 2, diepte 0) Have you considered long Covid? This is a symptom that is quite prevalent due to long Covid. Should it be what I think, it would be SIBO due to immune system lessening in the small intestine contributing to small intestine bacterial overgrowth, which contributes to constipation and also contributes to vitamin deficiencies. The reynauds like symptoms are indicative of a vitamin deficiency. Check out long Covid gut dysbiosis and SIBO and do your due diligence. You’re on an online forum so expect heresay advice like this. I am dealing with this currently. Do your own due diligence and look into it yourself.
[jazpzcj] (score 2, diepte 1) I read the book called "Iodine why you need it - why you can't live without it" by David Brownstein.

I'm taking 30mg daily, OP for sure is severely deficient in iodine according to the symptoms described.
[jb1kami] (score 2, diepte 4) Sheesh, sleep quality?
[jtjwoya] (score 2, diepte 0) If you do a lot of cardio exercise, then i would cut back on that as your heart might be too weak to pump the blood back up and back to your fingertips. I am basing this on my own experience and sadly doctors were unable to diagnose it to where i eventually had a DVT and was put on blood thinners.
[jawus1m] (score 1, diepte 0) I think garlic does improve circulation
[jax2gka] (score 1, diepte 1 OP) Yeah I read countless reports about it. I guess it won't hurt to trial it.
[jaz5ild] (score 1, diepte 3) How about vitamin D? It also affects thyroid function.
[jb1iud8] (score 1, diepte 4 OP) Mine sits at 32 last time I checked.
[jb4k22w] (score 1, diepte 3 OP) Sorry for the delayed response. 

TSH 1,106 //1,169 a year ago. 

FT3 4,52. 

FT4 10,65.
[jaz5g4z] (score 1, diepte 2) Go to r/thyroidhealth and do some reading. There's too much to type here, honestly.
[jb4k36b] (score 1, diepte 1 OP) Sorry for the delayed response. 

TSH 1,106 //1,169 a year ago. 

FT3 4,52. 

FT4 10,65.
[jb4k0zz] (score 1, diepte 1 OP) Sorry for the delayed response. 

TSH 1,106 //1,169 a year ago. 

FT3 4,52. 

FT4 10,65.
[jay0kxc] (score 1, diepte 1) I also co-sign on this as well.
[jaxt9dl] (score 1, diepte 0) Do you have heart disease? Look into [Peripheral Artery Disease](https://www.mayoclinic.org/diseases-conditions/peripheral-artery-disease/symptoms-causes/syc-20350557) as well. I have these symptoms sometimes, but I have heart disease. My doctors couldn’t tell me what was causing it, it comes and goes sporadically. Good luck.
[jay3e3m] (score 1, diepte 0) Have your hormones checked out for sure! &amp; not just by an Endocrinologist or PCP. A doctor whose entire education is hormones. You can find this from hormone doctors who replace hormones. This doesn’t mean you need to replace your hormones but this type of doctor will know what is, or isn’t normal on blood tests versus PCP &amp; Endocrinology are hardly ever trained and consider low normal numbers to be completely fine yet functioning on low normal isn’t optimal. This is for the memory issues. For cold hands/feet How is your circulation? Any high a1C or high fasting glucose that could be causing an issue with circulation? Do you blood pool in your feet &amp; have a hard time getting blood flow back up throughout your system? BVO user has already commented which thyroid bloods to pull so this is great.
[n5bng1u] (score 1, diepte 1) Actually that's not really true. You only see iron because hardly any doctor tests copper + ceruloplasmin, which controls the iron absorption and metabolism.
[jay71xg] (score 1, diepte 0) Anecdotal, no scientific evidence here (I never checked), but I heard one doctor once mentioning that he treated this problem successfully using Alpha Lipoic Acid
[jaz8jtf] (score 1, diepte 0) CoQ10 / Ubiquinol surprised me with it's ability to normalize my hand temperature. Seriously try it
[jazc4l6] (score 1, diepte 0) I've been told that the cold hands and feet could be the result of a low BP. I've had this before.
[jb06m6e] (score 1, diepte 0) Did you know optimal ferritin should be above 50? Do you have you blood panels to check them?
[jb1hwy7] (score 1, diepte 1 OP) Yes. It's at 68,3.
[jb0a24e] (score 1, diepte 0) I had cold hands and memory problems and I found out I had serious iron deficiency.
[jb1hvef] (score 1, diepte 1 OP) Both iron and ferritin are normal.
[jb0em1q] (score 1, diepte 0) I cant say this will help with memory issues but I have found success with my cold hands and feet taking a fasting mineral mix and adding it to warm tea. Go to r/snakediet for recipe. Also basics like fitness and proper sleep go along way for memory function.
[jb0zpfk] (score 1, diepte 0) Anemia maybe, iron or b12 deficiency
[jb1hscg] (score 1, diepte 1 OP) none actually, I'm losing my mind
[jb1i3v5] (score 1, diepte 2) Hyperthyroidism?
Or hypo
[jb1jje7] (score 1, diepte 3 OP) TSH, T3 and T4 were normal as per the lab's range values. One user commented I had to check other elements, I will do that.
[jb1lnzn] (score 1, diepte 5 OP) I ruled out sleep apnea.
[jb1mmzp] (score 1, diepte 6) An autoimmune since you already have one and it's probable you can develop a second one
[jb1qbmh] (score 1, diepte 7 OP) &gt;An autoimmune since you already have one

What do you mean?
[jb1jx75] (score 1, diepte 0) If you haven’t already, you could try Turmeric (w/ black pepper extract). Great anti-inflammatory along with many other benefits, and a great supplement to take IMO. I find it helps me with my circulation personally. But you should get your sed rate/ESR checked to see if there’s any inflammation at all. 

These symptoms can be caused by sooooo many things. Do you drink alcohol? If so, how much? Too much alcohol intake can easily cause these symptoms. Do you drink enough water daily? Dehydration can also do this to your body. Do you drink a lot of soda/sugary teas/drinks? Can also cause these problems. How’s your diet? Is it well balanced or could you be lacking some key vitamins? 

If you don’t think it has anything to do with the above, then I would start taking turmeric w/ black pepper extract, vitamin B complex, and a magnesium glycinate complex. Vitamin B complex could help with any nerve issues related to cold hands and feet as well as brain fog. Magnesium glycinate complex will help reduce any tension in your body possibly causing these symptoms and help ensure a good nights sleep, and help with constipation. I had tension migraines that would cause my hands and feet to go cold and have poor circulation, as well as give me brain fog. Magnesium glycinate helped with this.

Could be iron deficiency, but I would get iron levels checked before messing around with popping iron supplements just to be safe. 

If you don’t think anything above is applicable,maybe go get your kidneys checked or get checked for diabetes. Kidney problems can cause poor circulation or cold extremities as well as brain fog, and your pee doesn’t always have to be brown to show it. Prediabetes can cause all of these problems as well. 

Overall I would also say go to the doctor and get an overall workup and all your levels checked. Seeing a naturopathic/homeopathic doctor would also probably be helpful. They specialize in these things and can help you feel better in the most wholistic way possible. I hope you feel better soon and good luck!
[mqe8o46] (score 1, diepte 1) What’s DVT? You good now anything serious happen?
[mqp3vgb] (score 1, diepte 2) Deep Vein Thrombosis or blood clot. mine was caused by an enlarged heart.

I am as good as i can be.

=== THREAD 15q8tqz ===
SUBREDDIT: r/Supplements
DATUM: 2023-08-13  SCORE: 75  REACTIES: 46
TITEL: My aunt had swelling feet from her blood pressure meds, and she drank Coconut Water and the next morning her feet were no longer swollen
POST (source_id=post):
My aunt had swelling legs for a while and feet, the doctor never bothred giving her any type of advice how to reduce this, they just said its a side afffect of the medicine and they were even going to prescribe her some medicine to reduce swelling but she said no, because every medicine they gave her has some sides so she rather not.

One day we went to the Casino and brought my aunt and cousins we went to the buffet and this elderly woman saw her feet and said drink coconut water, she said she had the same issue and it went away.

A few weeks passed by and I went to the market I took my mom and aunt there and I saw they had VitaCoco organic coconut water on sale it was like 1.25 a bottle with coupon and I said why not cause I remembered what the old lady said about the swelling and bought some for my aunt.

I gave her 10 bottles, she called my mom the next morning and said her feet are no longer swollen, and she said all she did was drink the coconut water through out the day before.

So far she no longer has swelling feet and its been two and half weeks she drinks Coconut water like 3 to 4 times a week only. I wonder if it really did the job its all we ever introduced to her she doesnt take supplements only her meds and eats the same diet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jw2ihk3] (score 33, diepte 0) Coconut Water contains a lot of potassium ..so maybe its a potassium issue? I know with heart issues just plain old sitting to long can cause edema. And a night of sleep (with the legs elevated) will usually reduce any swelling.
[jw31lir] (score 31, diepte 0) Yep, likely potassium!  Avacodos used to keep my momma from swelling too.  She finally passed, rest her soul. 💕
[jw1uj9b] (score 22, diepte 0) Potassium is the most likely answer 

coconut water has real nice high levels of potassium. Love that stuff
[jw23pzb] (score 22, diepte 0) She probably was deficient in potassium!
[jw2gkz8] (score 19, diepte 0) A common type of blood pressure medication are diuretics. These often deplete specific electrolytes (e.g. LASIX depletes potassium) and can lead to electrolyte imbalance. When not properly dosed/administered and offset, this cause lead to the opposite effect with swelling in the extremities (hands/arms, feet/legs). It can be as simple as correcting the electrolyte imbalance, but such effects often mean kidney disfunction is a factor. Your aunt should consult her prescribing physician.
[jw575bh] (score 15, diepte 0) Coconut water has potassium and when potassium levels go up in blood, it displaces sodium.
The blood pressure medication which cause swelling are generally the calcium channel blockers.

If the coconut water helped your aunt it’s quite possible the high blood pressure is due to high sodium from a salty diet. The potassium displaces sodium and acts like a diuretic like ace inhibitors.
[jw2b3ta] (score 13, diepte 0) Ok now you see. You need to tell anyone who will listen to seek out alternative methods to western medicines bullshit pharmaceuticals. Sometimes they can be helpful but as you mentioned “because every medicine they gave her comes with some sides so she rather not”. Berberine is another one that people with blood sugar issues take. So many good natural options that need to be explored. Seek out an alternative medicine professional. Western medicine will just throw pharmaceuticals at it to manage the damn symptoms and not get to the root of the cause. There’s no money in healing people. Just a simple fact of our country.
[jw2d0mn] (score 10, diepte 0) Blood pressure medication usually requires you to drink a lot of water. 

One thing to try is beet powder. It eliminated the need for bp meds for one of my old customers and he’s 7’2”
[jw2w6ig] (score 9, diepte 0) Good post.
[jw23jyt] (score 7, diepte 0) she didnt gave swelling from her blood pressure meds. she had swelling from being dehydrated. when you dont drink enough water, your kidneys hold on to fluid in the body. coconut water has electrolytes in it that treated the side effects of dehydration. it’s great hydrator! tell your aunt to drink more water, it will keep her swelling down. (and cut down on her daily sodium intake)
[jw3xz6y] (score 7, diepte 0) Coconut water has diuretic effect, that help the swelling, that why lot of blood pressure medication may make you pee a lot, but remember, if you have ckd or blood glucose problems, avoid it
[jw1pyha] (score 6, diepte 0) Well, let's wait until she runs out of the 10 bottles.
[jw1t6pg] (score 6, diepte 0) What does her diet look like? 
I’d guess she had some potassium deficiency, BP meds generally raise your potassium so the extra dietary potassium from the coconut water is probably helping normalize it. Have to be careful though with BP meds and potassium, very easy to over do it and that can kill you.
[jw2bv26] (score 6, diepte 1 OP) She drinks water but had swelling feet
[jw4qk7p] (score 6, diepte 0) potassium and sodium compete in several processes in the body and kidneys

so basically it was diuretic

the RDA for potassium is surprisingly high, like 3 grams a day, most people do not get enough but they definitely take in high amounts of sodium as most foods are processed with it
[jw2dfj8] (score 5, diepte 2) Its safe, one every day is perfeclty fine, sounds like she needs it. Don't tell her not to drink something she needs.
[jw2lhfc] (score 5, diepte 2) Dehydrated due to electrolyte deficiency*
[jw2cx6r] (score 4, diepte 2) Change my mind: water is truly hydrating in this day and age due to shit water quality and shit overall nutrition and deficiencies. You need electrolytes or at least salt and honey in water at least once a day.
[jw2by1j] (score 4, diepte 1 OP) From the ingredients list that is one the main ont he bottle as well as Magnesium, its low sodium too.
[jw2c9ab] (score 3, diepte 1 OP) She only drinks the coconut water like 3 to 4 times a week tops, its expensive. She told us she drinks like half a bottle before bed and mostly drinks water the other half she puts in the fridge. Its amazing how her feet are no longer swollen.

She follows a clean diet now, she doenst eat sugars, or caffeinated drinks like sodas or coffee. I know for breakfast she eats oat meal with fruits and a side of yogurt, lunch she has eggs usually, and then salmon or some fish for dinner. I dont really follower her diet but she its pretty healthy
[jw3kdxr] (score 3, diepte 3 OP) The crazy thing is she talks to her doctor but they never help her with nutrition advice to be honest its very weird. at her last trip the doctor told her just to wear loose socks not tight, he was thinking it was the socks causing her feet to swell.

They tested her kidneys and they are okay, She doesn't eat a lot of salt because that was the diet they said dont eat too much salt or phosphorus. All I know is when she drank the Coconut water the swelling went away.
[jw3hjm0] (score 3, diepte 1) Diuretic BP meds almost always lower your potassium, not raise it.
[jw2d8cz] (score 3, diepte 1 OP) Its amazing, I think it is the potassium. I hope its safe though, ill just tell her to drink it like twice a week to be safe cause I heard high potassium is not good for the kidneys when you have high blood pressure
[jw3k112] (score 3, diepte 3 OP) Well she only drinks water nothing else she stays hydrated and sips water through out the day no sodas, no coffee, just plain old water, she never had swelling feet until the doctor gave her meds, she takes blood pressure meds, I also think some cholesterol ones, I never bothered looking but she takes like 5 different pills and some twice a day.

She thought i twas her socks and the doctor told her to get looser socks, its just weird how they dont really help her.  The coconut water helped though so I think its an electrolyte issue.
[jw2q9xo] (score 2, diepte 2) Yeah she should talk to her prescribing physician. That’s a decent diet, but light and probably lacking in potassium and magnesium. I’d be curious how much salt she uses. So she probably has an electrolyte imbalance and maybe getting to much sodium. Either way my money is on the potassium helping her, but like I said you have to be extremely careful with potassium and BP meds.
[jw6dd0a] (score 2, diepte 4) Physicians get very minimal training in nutrition, I think the average is about 11 hours through the entirety of school. So they often don’t focus a lot on it outside very basic stuff. In comparison a nutritionist gets 30 plus hours of nutrition course work and 1000 hours supervised clinical work. So it’s not that weird. She should see if she can get a referral to a nutritionist.
[jw4zwrz] (score 2, diepte 4) i dont disagree. if the coconut water helps, def have her drink that! 

if you have questions about her medication interacting, you can always consult with either a nurse manager with her insurance company or her pharmacist. some pharmacists (esp the managing pharmacist) are very knowledgable about drug interactions and side effects and can help more then doctors. i discovered this when i had a scary reaction to MY blood pressure medicine, but the ER said i had a viral infection. so i took it again and almost died. i just talked to my pharmacist last week about a certain medicine and felt more comfortable after talking to him versus talking with the prescriber.
[jw3659p] (score 2, diepte 1) Couldn't agree more
[jw3joym] (score 2, diepte 1 OP) What does beet powder do? I used to drink fresh made beat juice with apple an carrot, it tasted great but also gave me energy and felt refreshed. Do you have to drink this daily or a few times a week to see benefits.
[jw48luz] (score 2, diepte 1) Dont know about diuretic effect, but coconut water is extremely good at hydrating so it is absolutely net positive in terms of hydration, even if it would have a small diuretic effect. Many spices, vegetables, berries, drinks have a diuretic effect but it isnt significant enough to be harmful or noticable
[jw4uyjj] (score 2, diepte 2) Actually it depend in the coconut, not sure about yours but the coconut in my country is kinda sweet, even the carbs may look ok, but we have sugar and something like caramel make from coconut so I wil think twice before drink it if I have bg issues
[jwcbnpt] (score 2, diepte 4) When I was on keto diet, the doctor told me to avoid coconut water, the flesh is ok but not the water, it's good if you can drink that but avoid canned or bottled coconut water, some of them may have sugar added.
[jw49ciy] (score 1, diepte 3) This is 100% true
[jw49hob] (score 1, diepte 3) Water isnt enough.. you need potassium, sodium chloride, magnesium and calcium too. Just drinking tap water in excess is an easy way to actually become dehydrated. Coconut water, fruit and berries are a better bet at hydrating than relying on tap water
[jw499i4] (score 1, diepte 2) It's a source of Nitric Oxide which is a vasodilator. It opens up your blood vessels. It's in a lot of supplements aimed at body builders and such to get more blood into the muscles.

I'd drunk it daily
[ke5wivg] (score 1, diepte 2) High in potassium
[jw48t2p] (score 1, diepte 1) Blood pressure medication is a fucking joke in any case. Something causes the high blood pressure. There is always inflammation. So we could just fix up the diet and treat any possible underlying infection that might cause inflammation, but we rather take a medicine that has side effects and long term risks, all while it does absolutely nothing more than mask the symptom for a while
[jwcyydt] (score 1, diepte 2) Good to know that inflammation leads to high blood pressure
[jw5ny5q] (score 1, diepte 2) >Low potassium from diuretics can cause swelling, period.

Swelling in the extremities or fluid retention are not normal symptoms of [hypokalemia](https://my.clevelandclinic.org/health/diseases/17740-low-potassium-levels-in-your-blood-hypokalemia), so no, swelling from diuretic-induced low potassium is NOT normal, period. 

Swelling associated with diuretic-induced hypokalemia can often suggest sodium control issues. Diuretics like furosemide cause water to shed because they inhibit the uptake of sodium. If that sodium is not flushed by the kidneys, it will stay in the system and induce swelling. That could mean there was an excessive amount of sodium present, but could also suggest the kidneys were unable to filter and dispose of it properly. Hence, the aunt should consult her prescribing physician.
[jw4ui2u] (score 1, diepte 2) Coconut water is a powerful diuretic, I like in a tropical country, but luckily it also had another things to help balance the body. I live in a country where fresh coconut is super cheap and easy to buy, years ago someone advice my mom drink 2 coconuts a day ( if pour to a cup, it was about 300ml/1 coconut ) but she only had 1, and it made her pee like hell, she stopped after 2 days, change to drink more normal water and that issues also go away.
[jw5c3on] (score 1, diepte 2) > absolutely net positive in terms of hydration

That is somewhat context-dependent.

Because most people are potassium-deficent, coconut water improves their hydration status pretty dramatically.

However, if you somehow already have enough potassium, then you will have to excrete all the extra.

So if all you drink is coconut water for days on end, it will eventually start fucking up your electrolyte levels and not hydrating you anymore.
[jw5z322] (score 1, diepte 3) Yes, too much salt without potassium, or too much potassium without salt, is not good. Salt in food and potassium rich foods, and adequate calcium and magnesium intake are of utmost importance
[jw4pit5] (score 1, diepte 1) > blood glucose problems

Curious, why? Does it have a lot of sugar?
[jw5fsyq] (score 1, diepte 3) Thanks for your response, as a diabetic I've drunk coconut water a couple of times (it's so delicious haha) but haven't noticed a huge bg spike. Maybe got lucky or our coconuts in India aren't that sweet.
[jwev7g8] (score 1, diepte 5) Thanks!
[jw3hxmb] (score 0, diepte 1) Low potassium from diuretics can cause swelling, period. It doesn't often mean kidney problems are present.

Other than that, good information.
[jw2nunv] (score -2, diepte 2) “drinking water” doesnt mean she is drinking *enough water*. blood pressure medicine doesnt make you retain water. if anything, it’s a diuretic.

