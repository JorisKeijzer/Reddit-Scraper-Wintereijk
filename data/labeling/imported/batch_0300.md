# Label-batch batch_0300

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
Schrijf het resultaat naar `batch_0300.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: s4brlz, zv50ce, 18wzsp3, 12ytbsb).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD s4brlz ===
SUBREDDIT: r/diabetes_t2
DATUM: 2022-01-15  SCORE: 20  REACTIES: 47
TITEL: Nerve pain in feet: what have you done that actually helps? All the suggestions when I google are thing I already do so I am looking for more ideas because this is getting unbearable.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hsq6m1x] (score 13, diepte 0) I have been taking Alpha Lipoic Acid for 3 weeks. Last couple of days have been a little better. To early to tell really.
[hsq73nh] (score 10, diepte 0) The only thing that seemed to help me at all was house slippers. I used to wear them to bed which was when the pain was the worst. It didn't solve the problem but it helped to some degree.
[hsqbcgg] (score 8, diepte 2) Also get some lotion and make sure you're lotioning your feet every single day. 

As someone whose already had a toe chopped off (that's how I got diagnosed, isn't that lovely) and has been dealing with an ulcer the last two months I can assure you that foot issues are no fun.
[hsqcbj6] (score 6, diepte 0) I go through bad periods my feet are in so much pain and/or extremely sensitive. Like I react if my husband accidentally brushes my foot by accident or something. For instant relief I've found walking around helps a little. Soaking my feet in warm water is the best so far, sitting on the edge of the tub and just reading or scrolling for a little bit. Socks definitely help, I used to be anti sock now I wear them all the time. I found a product at a walgreens that is a muscle cramp and spasm foam. I rub into my feet and it helps for a little bit.
[hsqb9ts] (score 5, diepte 1) This has helped me too. 60+ days of using and there is a noticeable difference.
[hsqh05m] (score 4, diepte 0) Ok - I take about 1000 mg of alpha lipotic acid (super good stuff). I also take fish oils and low dose turmeric (very helpful). 
Ultimately I take about 400-500 mg gabapentin. It helps especially at night. 
Walking is good, biofreeze helps but so does lotion. 
Aleve is helpful. 
I felt like my fee were tires that would explode if I didn’t get off them. That is how I got the gabapentin. I have metformin and now glipizide bc my numbers aren’t great. You may want to check your numbers and get in touch with your dr.
[hsqlbdq] (score 3, diepte 1 OP) Looking into this currently! Thank you.
[hsq9key] (score 3, diepte 1 OP) I have a pair of dedicated house shoes that do seem to help some, but this also reminded me I should check on new shoes to wear to work and out of the house.
[hsqcnkz] (score 3, diepte 1 OP) Yea, the walking around and soaking my feet are all things I already do (currently soaking feet now!), and I have always been pro-sock. Used to help to wear socks to bed but now it actually feels worse to do that. Will check out the foam, currently ordering more glucose test strips from walgreens right now as well.
[hsqkq8y] (score 2, diepte 1 OP) I was actually at my dr. a few days ago due to how bad my feet have been. Got bloodwork and a1c came back as 6.3, so not ideal but not bad either. You are the second person to recommend alpha lipotic acid so I will def look into that.

Edit: I should also add the dr is leaning toward a pinched nerve in my spine for the sudden intensification of nerve pain in my feet over the last few weeks. However, I did have some before that but it was much more manageable.
[hsqom5v] (score 2, diepte 0) Gabapentin. It keeps it pretty much at bay. I take it before bed and can't skip it or it starts up pretty bad. I also make sure to keep my blood sugar at a good number because it gets worse when it's high. I know right away that my sugar is high without even checking because I can feel it in my feet.
[hsri19c] (score 2, diepte 1) To add to this.    Use a straw to reduce exposure to teeth
[hsr0fd9] (score 2, diepte 0) I looked, and all the replies here are about remedies that people have tried. May I ask what your blood sugar level is? Is it high?
[hsrhcaj] (score 2, diepte 0) Single best thing for me was taking Alpha  Lipoic Acid
[hssayd2] (score 2, diepte 0) Vitamin B12. Helps repair the nerve. My endo gave me a shot of it.
[hstrrnf] (score 2, diepte 0) Going ketogenic diet and wearing some nice thick diabetic socks has done the trick for me. But mostly it's the diet.
[hstztkh] (score 2, diepte 0) Alpha lipoc acid
[hsr01i8] (score 1, diepte 1) I Believe you are talking about Theraworx
[hsqjgy3] (score 1, diepte 1) Wait, what does gabapentin do? I take it for anxiety
[hsqlaaw] (score 1, diepte 2 OP) I looked it up because I was curious when he posted that and apparently it is typically used to prevent seizures, treat postherpetic neuralgia, and restless leg syndrome. I suppose the last two might be the reason it could work for neuropathy?
[hsqszjo] (score 1, diepte 3) Ok my friend's cat takes it for anxiety and I take it for anxiety. Does it actually work for anxiety. Fuck I have to Google it now
[hstacq6] (score 1, diepte 4) It’s a mild sedative for sure but it also works for nerve pain.
[hsr2q0b] (score 1, diepte 2) If it was spine then it would go down your leg right? Have you seen a podiatrist yet?
[hst2818] (score 1, diepte 3 OP) Not yet. He is supposed to be putting in referrals to get me seen for some tests.
[hstpvo1] (score 1, diepte 4) Try a podiatrist after that is normally a neurologist but those guys are full of crap in my experience.
[hsr2r1y] (score 1, diepte 2) Maybe pinched nerve in your foot?
[hsqo6tz] (score 1, diepte 0) Gabapentin definitely helps with nerve pain in feet for sleeping. My feet used to keep me awake all night... I don't know why it works and I understand this is an off-label use, but it's worked for me better than anything for getting through the night. I was supposed to try alpha lipoic acid, but didn't take it long enough or consistently enough to notice a difference. My feet are a constant struggle.. but they don't keep me from falling asleep any more. They feel horrible when I wake up, but at least no I get some sleep..
[hsqocds] (score 1, diepte 1 OP) Someone else mentioned gabapentin and I could see why it would help. If some other stuff doesnt help I will probably ask about that at dr next time.
[hsqoucv] (score 1, diepte 1 OP) Gabapentin seems to be THE answer.
[hssjd53] (score 1, diepte 2) Maybe, but I heard it can cause some serious side affects to some people so it's something to consider before deciding to take it long term. 

Honestly, for awhile I felt like developing neuropathy was the worst thing to happen to me medically. It was terrible. I felt it every second of every day. But, when you get your blood sugar under control, it lessens significantly. If your blood sugar is high it will start to hurt a lot more. So, maybe talk to your doctor about gabapentin for sure, but it's not a miracle drug. You also need to make sure your blood sugar isn't high.
[hst77uh] (score 1, diepte 3) The side effects are something to be aware of. My husband took gabapentin for nerve pain and it was like we were being slowly boiled with regards to mental health. We didn't notice it at first but after 3 months our relationship was seriously on the rocks because of how it affected his judgement and social interactions.  Got off it and things were better within a couple weeks. Apparently the same thing happened to his uncle on gabapentin. It made his temper into a hair trigger.
[hstcuzt] (score 1, diepte 4) Yeah not sure how true it is but one of the side effects may include suicidal ideation as well so it's kind of ironic since it's supposed to help with anxiety.
[hsqsp5b] (score 1, diepte 0) Apple Cider Vinegar has been effective for me, plus Vitamin B.   
If you're going to try it, 2-3 tablespoons of ACV, in a litre of water, with a 1/4 lemon squeezed in.  
I've found Braggs to be the best, other brands are less potent, and try and get the one with the 'mother'. Just shake it up before use, to dissipate the mother, and add to water.  
Adjust accordingly to taste

Don't drink it undiluted (not sure if you could) as it will strip the enamel off your teeth. ACV is also believed to be beneficial for other diabetes complications too.

Been taking this for the last couple of years, and nerve pain is a distant memory.   
Hope it helps.
[hssaab7] (score 1, diepte 2) Good tip !
[hst2k3b] (score 1, diepte 1 OP) Is it ideal? No. Is it out of control? Also No. Fasting blood sugar had been about 110 +/- a few and my a1c was checked at dr several days ago and was 6.3.
[hsrqlli] (score 1, diepte 0) My mother had neuropathy and the pain in her feet constantly bothered her. She said even the sheets over her feet at night was painful. After trying many different things with no relief, she tried acupuncture.  It took away the pain, but the numbness was always there. The pain never came back.
[hss2iod] (score 1, diepte 0) I'm also taking Alpha Lipoic Acid about 600mg a day.  It helps keep it at bay, but occasionally I get enough pain in one foot that it will keep me awake at night.  I have found using a deep heat rub on my foot and wearing a sock over it at night helps, but the pain is intense and quite unbearable.
[hv0wbn5] (score 1, diepte 1) hi there- did this help with symptoms? were you actually deficient? My numbers looks normal but my doc still has me take oral b12 and folate.
[hv16e5p] (score 1, diepte 2) I didn’t have any symptoms. Dr gave me the B12 shot as precaution. Now I take oral B12 supplements and don’t have any symptoms.
[hv17n3j] (score 1, diepte 3) I see, thank you
[hst2isd] (score 1, diepte 0) I try not to wear socks if possible. If I have to, I bought good sketchers with memory foam tennis shoes and inserts, the thing that works best for me is keeping my sugar low. Good luck to you.
[hsti35o] (score 1, diepte 1 OP) I also have dishydrotic eczema on my feet so I basically have to wear socks.
[hstrdyn] (score 1, diepte 0) I use a foot massaging machine every night before sleeping. It helps with circulation and getting my feet warm before sleeping. Got mine through my chiropractor but have seen similar ones in pricey catalogues. It's worth the extra money for a well-built one.
[hsybx2l] (score 1, diepte 0) I take Gabapentin in the evening... it seems to help with using lotions and socks.
[hszgru8] (score 1, diepte 0) I’ve suffered from it too in my left foot, it felt numbed and yet extremely painful. After two years of desperation I ran into mega dosing thiamine (TTFD).
You should give it try, hope it helps you! 
Stick to it for a few months.
[hv4zmsu] (score 1, diepte 0) Gabapentin. I underwent 3 major surgeries in my leg 2 months ago and still deal with intense nerve pain 24/7. Before getting on gabapentin I wanted to blow my head off dealing with the pain..2 weeks later it’s much better and manageable. I also found a healthy diet to work well. I still have no feeling or movement in my foot due to compartment syndrome so staying positive and finding ways to do so is helpful for me.
[lh8n9bj] (score 1, diepte 0) Thank you all for comments! My friend is suffering badly after a horrible hip replacement surgery. She has lost so much hope in returning to normal. It’s been almost a year and the surgeon blows her off pretty much whenever she inquires about what went wrong. I’ve warned her about high sugar intake as well.
[mjyp68y] (score 1, diepte 0) did alpha lipoic acid give anyone else heart palps?

=== THREAD zv50ce ===
SUBREDDIT: r/diabetes_t2
DATUM: 2022-12-25  SCORE: 5  REACTIES: 45
TITEL: Random pricking in hands and feet
POST (source_id=post):
Does anyone experience a random “prick” feeling in their hands and feet. It almost feels like quick  a needle prick. It goes away after a second or so. 

It’s not an ongoing feeling, it’ll happen one time in my finger for example and then it may happen in my toes or the bottom of my foot. 

Gonna consult my doc about this, but does anyone else experience this?

Edit: my diet hasn’t been the best these last few weeks, I’m gonna be honest. Prob 25% good and 75% bad, been going thru a lot lately. I’ve gotten a PT though
To help me stay on track. I’m on top of my meds and my BG appears to be fine. It was 92 this morning.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j1n4aoo] (score 16, diepte 0) It could be Diabetic Neuropathy. Read up on it and talk to your physician about it.
[j1n9t1l] (score 9, diepte 0) Neuropathy, I have it in my left foot at the toes, its not fun, and can get worse if not managed.  See your doctor asap
[j1o2tfy] (score 8, diepte 2) I’m sorry, busy day with Christmas! An EMG is a nerve conduction study. It’s how I got diagnosed with neuropathy. It basically is a test that shows the health of your muscles and nerve cells and how well they send signals back and forth to one another.
[j1n9uf4] (score 5, diepte 0) I get this all the time and I have neuropathy. You should talk to your dr about getting an EMG.
[j1pjlha] (score 5, diepte 2) Is it a single "prick" sensation, or a "prickly" sensation with multiple "pricks"? The latter prickly sensation is what my neuropathy often feels like. There might be other causes, too, but it's common to have this as a symptom of peripheral neuropathy with diabetes.

Since you're catching it early, there's a good chance your body could heal it. Your body needs B vitamins - make sure you're getting enough B12, B6, and B1 especially in your diet, also magnesium. It might take a while to heal - nerve healing can be slow, especially with diabetes. (See [https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8231824/](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8231824/) for a study of nutritional elements that can help peripheral neuropathy - if that's what this is.)

Controlling blood glucose is important to stop the progression of complications (including neuropathy) that often accompany diabetes, but it's also important to control blood pressure and harmful blood cholesterol. High blood pressure can continue to damage the blood vessels that feed the nerves, and build-up of deposits from "bad" cholesterol can block the blood vessels and stop blood flow.
[j1qvloy] (score 4, diepte 1) Agreed.  I was getting this fairly often and my doctor sent me to neuropathy to get it looked at.  

Long story short, the bad news is there isn't a lot they can do for it.  The good news is that I discovered that it was related to extended high blood sugars and when I got my sugars under better control it helped massively.

Overall a good wakeup call to manage diabetes better.
[j1oajke] (score 4, diepte 4) Nothing happened afterwards, I met with my doctor & we discussed my options. He said since my neuropathy is very early stages the symptoms may disappear but neuropathy is typically a progressive thing so it may come back & at that point is when we will introduce medication IF it comes back. For now all he has me doing is taking a vitamin B complex & magnesium daily & they’ve helped a lot. My symptoms are more or less gone, I still get pin pricks and occasional burning but they’re nothing like they were.
[j1pn86f] (score 4, diepte 8) If you only have slight neuropathic symptoms it’s not so bad, and the good thing is you’ve recognised it early so you can do more about your control and stop it becoming worse. You could have ignored the pain and let it become much worse than doing anything. Your mindset goes a long way too-stay positive, it’s not a rush to the hospital thing, just look at what else you can improve
[j1ndqi5] (score 4, diepte 0) Sounds like diabetic neuropathy. Diabetics are still at risk for diabetic complications even if your blood sugars are controlled. I almost fell off my chair first time I saw that. I thought, control your glucose and everything will be ok. But nope
[j1ne8w3] (score 3, diepte 3 OP) I take 1000mg of metformin daily. Is neuropathy a sign of the diabetes getting worse?
[j1o94r2] (score 3, diepte 6) Don’t panic, it’s all about continually trying to improve your control
[j1qobbw] (score 3, diepte 8) There is hope. Manage your glucose through diet or medications or both and then you can and shall prevail!
[j1qbqtu] (score 3, diepte 0) I’ve been reading up on diabetic neuropathy.   Nerve cells accumulate more and more Sorbitol until they suddenly burst.  That is the “prick”. The accumulating damage can eventually cripple you.

There is a class of experimental drugs that can prevent the accumulation of Sorbitol and stop that damage:

[Aldose reductase inhibitors](https://en.wikipedia.org/wiki/Aldose_reductase_inhibitor)

So far, there have been lots of clinical trials, but none have been approved by the FDA.

In the mean time, the are several plant foods that do the same job.  I have been experimenting with them and find that they do seem to stop the neuropathy.

From that Wikipedia link above:

> Natural sources reported to inhibit aldose reductase include indian gooseberry, spinach, cumin seeds, fennel seeds, basil leaves, lemon, black pepper, orange, curry leaves, cannabis, cinnamon and lichen. Luteolin, a type of flavonoid found mostly in leaves, and their synthetic derivatives are potential inhibitors of aldose reductase.

Big plates of microwaved spinach and Ceylon Cinnamon are what I have tried so far.

There has been no organized scientific study of these that I can find. (drug companies dominate medical research and they don’t study plants that can’t be patented ;(

It would be great if a group of neuropathy victims would organize and compare notes.

BTW, it is not just Diabetics who get this, it turns out that the a newly discovered neuropathy mechanism called “Sorbitol Dehydrogenase Deficiency” (SORDD) is much more common than first thought.

My Dad is Type2, so far, I am just pre-diabetic, but we both have this neuropathy :(

And yes, we have both seen a neurologist and had EMGs and genetic testing — but they have no treatment for this (yet).  It doesn’t hurt to get a tested and and tracked, so that you can get the treatment, if it becomes available ;)
[j1qv6a1] (score 3, diepte 0) Oh, I first misunderstood your question. I have neuropathy in my left foot toes due to it. It feels like paper under the toes and it is the sensation of crunching of paper. I did experience numbing and tingling in both feet after the first three years, but it did subside. Good thing to go to your doctor to mention all that you experience. You do not have to be diabetic to have neuropathy. I have a heart condition, Mitral Valve Calcification, and could be the main cause of my neuropathy, since it is only on the left foot toes.

Good luck when you get to the doctor. And in the meantime, work on your diet. Watch the carbs and sugar. And my BG was 87, the lowest it has been in years.
[j1n5j1z] (score 2, diepte 1 OP) Hmm okay. I thought it may be this too but wasn’t sure since I was experiencing a prick feeling and not a tingling or burning feeling
[j2opd6h] (score 2, diepte 1) That's indeed what it is most likely.  Watch your spikes.
[j1r1s40] (score 2, diepte 2) Yes I have. Thanks
[j1nbiar] (score 2, diepte 1 OP) What’s an EMG?
[j1nxtq3] (score 2, diepte 3) Edit: pricking
[j1o6bez] (score 2, diepte 3 OP) Is this normally a sign of diabetes getting worse?
[j1nbl2u] (score 2, diepte 1 OP) And why is neuropathy? Is it a sign that things are getting worse? Will it stop if I reverse diabetes?
[j1nfs4z] (score 2, diepte 4) Type two is a progressive disease. I find Mounjaro helps with my early neuropathy, but metformin doesn’t. Right now I’m recently out of Mounjaro and I can tell the difference already.
[j1stqhp] (score 2, diepte 8) >My body is literally not working properly.

You're a human being! Stuff isn't going to work perfectly all of the time, it just comes with the territory when you have a body. The reason *all* of us are here (this subreddit) is because our bodies, or the bodies of someone in our lives, aren't working properly. Keep hope - some of us are in much worse shape than you are (at least from what you've shared so far), and we've dealt with it successfully so far. You can, too, as long as you persist!
[j1qd2y9] (score 2, diepte 3 OP) Thanks for commenting! It’s a single prick, it only happens a few times a day. I don’t even get the tingling sensation in my hands and feet anymore. If I do it’s very rare.

I’ll definitely try to get those vitamins in my diet. 

My blood sugar seems to be controlled, and I’ll work on lowering my blood pressure and cholesterol. 

Seems like I catches this early on, right?
[j1st1mu] (score 2, diepte 4) It does seem like you caught it early on, but don't treat unqualified advice from anonymous people on the Internet who haven't even examined you and who have no access to your medical history as if it's medical advice. :-) Talk to a doctor. It could have a different cause entirely, your doctor has more education and experience than most of us, as well as practical diagnostic experience.  If it's a minor annoyance, there's *probably* no need to go to the emergency department, a regular medical appointment should do. (At least that's what I would do.)

At the same time, you keep talking about feeling no hope. It might be more important and urgent to get some qualified care for your mental well-being in addition to the doctors for your physical well-being. There are emotional and behavioral tools that a therapist can give you that can make diabetes much easier to cope with, if that's something you'd be open to.
[j1p9kt6] (score 2, diepte 3) Any info on this?  Difference between meds and no meds?
[j1qpc94] (score 2, diepte 1) Thanks for putting in the effort to uncover that. Looks like there will be some new items added to my diet :)

I've also read that they are studying IR light therapy:

[https://pubmed.ncbi.nlm.nih.gov/20358337/](https://pubmed.ncbi.nlm.nih.gov/20358337/)
[j1qzz4e] (score 2, diepte 0) I had diabetic neuropathy in my feet about 5 years ago. I transitioned to a strict keto / ketovore diet and the neuropathy went away after about 6 months of normal blood sugars. So it is possible to reverse it.
[j1qvch1] (score 1, diepte 1) Have you seen a cardio with that left foot toes neuropathy, for it can be a sign of Mitral Valve problems also.
[j1nxq44] (score 1, diepte 2) Maybe they meant CGM, a continous glucose monitor, something your doctor has to prescribe.  It's a way of measuring your blood sugar without picking your fingers.
[j1o67re] (score 1, diepte 3 OP) No worries! Ah okay, when you were diagnosed with it what happened afterwards? Were you given medication? Is this able to be reversed once you reverse diabetes? I may just go to the hospital tmrw
[j1of4ks] (score 1, diepte 5 OP) Hmm okay. So are the pricks a sign diabetes is getting worse or is it just a part of having diabetes?
[j1oervl] (score 1, diepte 7 OP) I just feel like there’s no hope for me. My body is literally not working properly. And based on what you said, it means my diabetes is getting worse. I just can’t deal with this
[j1nv01j] (score 1, diepte 1) What is an emg?
[j1nq661] (score 1, diepte 1) This is not what my doctor says?
[j1nus62] (score 1, diepte 2) It lowers the risk but doesn’t remove it.
[j1pcrzt] (score 1, diepte 4) Absolutely better outcomes if you take your meds. You can drastically cut/slash risks lowering your glucose to non diabetic numbers, exercising, and losing weight. But the vulnerability remains, for heart issues etc to an extent.
[j1pcw6v] (score 1, diepte 5) My doctor said these things werent raised now that I'm in remission. I'm asking how you know.  I mean lifestyle managed without requiring meds vs someone who needs meds to manage t2 diabetes
[j1nw7f4] (score 1, diepte 1) Well controlled diabetes =/= not having diabetes. There is still excess sugar in your circulatory system, which causes problems
[j1ndyy4] (score 0, diepte 2) I think Mounjaro might have the best hope to treat neuropathy based on what I’ve read, but you need to talk to your doctor. Can I ask what meds you’re on?
[j1nw1s9] (score 0, diepte 4) Yes
[j1o60jg] (score 0, diepte 5 OP) Damn I had no idea, I mean it’s not *too bad*, just an occasional prick here and there. But I just feel stuck, idk what to do. I’m gonna go to the hospital tmrw
[j1qnzni] (score 0, diepte 3) Just an FYI too many B vitamins (Vitamin B6 (pyridoxine)) can also make it worse or cause it.

OP if you have neuropathy please do all you can to stop it from progressing. It's one of the most unpleasant feelings you can get from T2D and at this point there's no reversing it, only managing it with yet more drugs.
[j1rcj1m] (score 0, diepte 6) Just Google it!!
[j1rcjyk] (score 0, diepte 6) Just Google it!!

=== THREAD 18wzsp3 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2024-01-02  SCORE: 1  REACTIES: 45
TITEL: Comfortable but supportive shoes
POST (source_id=post):
I work at home and don’t leave my house much so I’ve spent most of the last few years not wearing shoes. 
These days though, it seems as though my feet need the support of shoes or they hurt from any small amount of walking around I do, but of course, I also find shoes uncomfortable. I have incredibly high arches so shoes with shoelaces tend to hurt the top of my foot. 
Any suggestions of something that would provide support but still feel lounge-level comfortable?
TIA

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kg1omsd] (score 12, diepte 0) I miss being barefoot ☹️ the crocs cloud line has been great to me though, super comfy
[kg1z64m] (score 9, diepte 0) I know a lot of people hate em, but crocs are waiting for you when you're ready. I have 4 pairs. I recommend the fuzzy sandals for wearing at home.
[kg15vmy] (score 6, diepte 0) I came to this same depressing realization too. That I do in fact feel less pain/less fatigue in my legs when I wear shoes inside the house. I grew up in a shoeless type of home (I guess it kept the carpets cleaner for longer??) I do enjoy wearing like those fluffy type of house slippers during the winter. I figured out if you get yourself a good pair of those orthopedic shoe inserts, the stiffer kinds, wrap it in a sock, the sock will provide enough traction to keep the inserts in those fluffy house slippers and that setup makes a huge difference without having to strap myself into bulky sneakers. Dunno maybe that might help you??
[kg2uuhf] (score 5, diepte 1) Seconding crocs. I basically live in these shoes
[kg26klb] (score 5, diepte 0) I was going to say sketchers, or oofos if you are looking for cushy…I like Vionic as they have lots of support and that is what I personally need. My ankles cause me lots of pain if not supported -And the chunky slip on loafer is stylish enough to wear most anywhere. crocs have a harder shell so would create support and you can still get the fluffy inside. Not quite as stylish imo 🙃
[kg315dy] (score 5, diepte 0) Merrell's. I can't say enough about them & their comfort & support. I've been wearing them for 20+ years.
[kg42jve] (score 5, diepte 0) I love my Birkenstocks! I know they tend to be a bit pricey but they last so long. They are my go to shoe all year. I just add fun thick socks in the winter time.
[kg1up7p] (score 4, diepte 0) I had horrible and debilitating plantar fasciitis until I started to wear shoes with like a 2-inch blocky heel. Now wearing anything else is like torture
[kg1encf] (score 3, diepte 1 OP) Thanks for the idea!! It is depressing lol
[kg42ehe] (score 3, diepte 1) Crocs are honestly the best thing that's ever happened to me.
[kg2vy4h] (score 3, diepte 0) I also have incredibly high arches, and I love the Oofos sandals and Danskos. Dansko now has EVA shoes that are like crocs, but have the support I need and they don’t break down.
[kg2z22h] (score 3, diepte 0) I have some Vionic flip flops that I swear by. I can walk strong in them all day and my feet don’t hurt.
[kg5lsfj] (score 3, diepte 1) Agreed, these are my back up when I'm not wearing my Altras!
[kg5o0mc] (score 3, diepte 2) Ooh...I'll have to check out Altras. The other brand I wear is Uggs. They're not pretty, but they're so, so comfy.
[kg3lv4b] (score 3, diepte 0) Suede Birkenstocks with the Soft insole.
[kg42m2x] (score 3, diepte 0) i have running shoes and it feels like walking on clouds
[kg4e1q6] (score 3, diepte 0) Brooks running shoes, great arch support. I leave my laces loose. When its warm, birkenstocks are what I live in.  I like the support of the slide on ones.
[kgripm7] (score 2, diepte 2) Personally I’ve had success across the super soft range. Love their low heels too!
[kg1guiy] (score 2, diepte 0) You can get socks and heel/ankle supports often marketed for planar fasciitis, which I find help when I am going shoeless. Have a look for arch support socks and compression socks and give them a try.
[kg1txgy] (score 2, diepte 0) I used to buy the sketchers slip ons but they cost too much so I found Easy Spirit slip ons work just as well for me but are half the price. I have horrid peripheral neuropathy on top of fibro and these I wear all day like slippers. I did get a half size larger than normal too.
[kg4p54z] (score 2, diepte 1) I love sketchers. Like pillows.
[kg2fmih] (score 2, diepte 0) Recovery slides were the answer for me. Adidas are the most comfy and affordable, but I also have a pair of Oofos, and clogs from Hoka.
[kg2k1oa] (score 2, diepte 0) I’ve had good luck with Skechers D’Lites. They’re very lightweight and supportive. My daughter swears by her Hokas, but I’m too cheap to spend that kind of money on sneakers 😂
[kg2sfp7] (score 2, diepte 0) Hiking boots and running shoes are my friends.
[kg30ech] (score 2, diepte 0) Hey Dudes are really comfortable and slide on and off easily.
[kg6vtdd] (score 2, diepte 3) Yes! I have trouble with cold so I would die without my fuzzy boots in winter 😍
[kg32079] (score 2, diepte 0) Birkenstock or similar, keen, haflinger
[kg33lsi] (score 2, diepte 0) Well there is a brand called Happenstance, they have sandals and shoes. I haven't been able to wear anything else for the last six months. They're affordable and very durable.
[kg3bbu3] (score 2, diepte 0) i LOVE my cloud slides, way better than anything else I've tried. low price point. i have tile floors so i really need the shock absorption. ymmv but the brand name ones are better than the knock off Amazon pair i got.
[kg3d6fx] (score 2, diepte 0) Crocs kadees. Only the kadees They make them in a lot of different colors and they are so comfortable. I always have like eight of them around and wear them in shifts. I'd like to clean them before I wear them again. I even keep the Crocs butter and I butter them up before I go out. I'm serious about this! I love these dang crocs! They look like a little slipper. They're very cute. Sometimes you can find them on a 24 one sale or buy two get one half off something like that.
[kg5lp6q] (score 2, diepte 1) I wear birks in the house instead of slippers, but for outside I am so happy with Altras I'm having a hard time even with my summer sandals 😬
[kg4fd6y] (score 2, diepte 0) Tevas or teva like sandals. They are so supportive. I'm finally understanding the socks with sandals thing. Comfort is king
[kg4lwik] (score 2, diepte 0) If you want a sneaker, then go for any of them that have the thick elastic bands across the top instead of laces. They'll hold your feet in while not putting too much pressure on your foot. I have really high arches too. I got some shoes like this from [Puma](https://images.puma.com/image/upload/f_auto,q_auto,b_rgb:fafafa,w_600,h_600/global/365901/06/sv01/fnd/PNA/fmt/png/Dare-Women%E2%80%99s-Slip-On-Sneakers) and [Vans](https://i.pinimg.com/1200x/64/72/7c/64727c8cd39a6981ceab9ace83bae3a2.jpg). I wear the Vans 90% of the time when I go outside (I have several pairs).
[kg4ye62] (score 2, diepte 0) Vionic slippers, Amazon has them, game changer.
[kg534k1] (score 2, diepte 0) I have super high arches and the only shoes that are comfortable are Danskos
[kg5lf0n] (score 2, diepte 0) Husband and I both have wonky feet and I am now a customer for life at Altra. I wear a slim fit cross over style, hubs has original fit trail shoes. Even my mom and grandma ended trying them and getting hooked. I think bad feet run in my family 🤷‍♀️ Also, my PT likes the zero drop and spread for my feet. YMMV
[kg6c3x4] (score 2, diepte 0) I used to wear these cute house slipper moccasins.  Then I got old in my body yelled at more than normal. I now wear a pair of Adidas slide all around the house all year long. It really looks crazy but that's what works for me
[kg6t8b0] (score 2, diepte 0) Vionic brand has supported me through my journey before fibro and their shoes are even better post fibro. I have high arches and wide feet so my needs are *specific*.

I personally wear the Tide sandals (flip flops) because the strap comes back far enough to support my foot. So much so that even my PTs reluctantly allow me to wear them. 

They're pricey, especially the shoes and boots, but I cannot beat the arch support and comfort. I love them. 

(PS, they have inserts for regular shoes. My friend is looking into inserts + skater shoes because of foot arthritis)
[kg8hmek] (score 2, diepte 0) I wear [Mephisto sandals](https://www.softmoc.com/ca/i/mephisto-lds-helda-plus-cork-footbed-slide--brown/heldaplusbrownh06?gad_source=1) indoors. They offer excellent arch support, and feel like I’m wearing orthotics. For outdoors, I wear mules (leather on top, wood sole, slide-on shoes)… they look exactly like [these](https://www.etsy.com/ca/listing/788395990/), but I buy mine locally… they also have excellent arch support so don’t require orthotics… and they have a one inch heel.
[kgd0it6] (score 2, diepte 0) I love my hokas. Very comfortable
[kg366ea] (score 1, diepte 1) I just put the insert into the slipper & then wear socks on my feet along with the slipper. Maybe it depends on the type of slipper what works best.
[kg6d98f] (score 1, diepte 2) Oh! That’s so clever too! Why didn’t I ever think to try that, makes more sense. Thanks for the tip!
[kg18i0p] (score 1, diepte 0) Diana Ferrari super soft. The whole range is stylish, comfortable, and supportive.
[kg1fc15] (score 1, diepte 1 OP) I’m looking now! Anything that is “Supersoft” or specifically the sneakers? I saw slides too but wasn’t sure if you were referring to those as being supportive too.
[kg1qx22] (score 1, diepte 1) I have no arches basically. Are they good for people like me also?
[kg1klm5] (score 1, diepte 0) Have you tried getting a free foot scan at fleet feet? We did that and they matched me with Aciscs. I feel like I am floating with these shoes lol. It helped my leg pain so much.
[kg2hwnw] (score 1, diepte 1 OP) I have not as I hadn’t heard of this. There is a location near me so it’s on my To Do list now - thank you!
[kg2370h] (score 1, diepte 0) Skate shoes. I wear vans. Yes they have laces but I leave them loose enough that you can basically just step in.  Very comfortable, durable, and you'll look hip, lol
[kg5mb8u] (score 1, diepte 2) lol my birks are all terrain. In the house, out of the house, land, sea and air
[kg5nuhj] (score 1, diepte 3) Mine were too until I discovered Altras 😁
[kg7avkv] (score 1, diepte 0 OP) I am so thankful to everyone for the suggestions! I’ll take more, of course, but I’m already grateful to have so many people that relate and excited there are so many options to try. I’m tracking all of them and will try them until I find the perfect fit.

=== THREAD 12ytbsb ===
SUBREDDIT: r/diabetes_t2
DATUM: 2023-04-25  SCORE: 10  REACTIES: 43
TITEL: Why do my feet burn so badly when I get i bed?
POST (source_id=post):
I used to use a fan and had it blowing on my feet and now I literally wrap an ice pack in a towel and rest my feet on in at night. There is no burning during the day only when I get in bed. Any ideas?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jhoyx5h] (score 20, diepte 0) Peripheral neuropathy. Talk to your doctor to confirm but this matches well.
[jhp4jst] (score 13, diepte 1) I was a vascular tech for a while and it kind of sounds like rest pain. This is seen with poor circulation caused by peripheral artery disease (PAD) which could be a complication of diabetes. I would ask your doctor to send you for some vascular testing if they feel it's appropriate.
[jhoytoh] (score 7, diepte 0) Sounds like it could be diabetic neuropathy to me. Are your sugars controlled? You may not get much blood flow to your feet when you are standing. Then when you lay down, the blood flows more easily, and ends up burning. Kind of like when you warm your hands after they have been extremely cold. Definitely talk to your doctor.
[jhp17vs] (score 7, diepte 0) 100% diabetic neuropathy. Medical intervention… time for some more blood tests and monitoring.
[jhpe5ta] (score 5, diepte 1 OP) Jesus! That’s scary. Being a diabetic is so HORRIBLE. I thought I was doing so well.
[jhp70zy] (score 5, diepte 3) It could honestly be either. Definitely warrants a trip to the doctor!
[jhoyxsq] (score 5, diepte 0) You should not trust me and you SHOULD see your doctor. But this sounds like nerve damage.  


https://www.mountsinai.org/health-library/selfcare-instructions/nerve-damage-from-diabetes-self-care#:\~:text=Tingling%20or%20burning%20in%20the,dry%20feet%20from%20nerve%20damage.
[jhp6q7e] (score 4, diepte 2) I trust you more than myself because you are a vascular tech. Saying this so OP does not take my off the hip diagnosis as serious as u/Penelopenny1's words!
[jhpqoag] (score 4, diepte 2) FWIW I experienced that. Dropped my A1C and it went away.
[jhp1bwr] (score 4, diepte 0) My feet feel strangely numb during the day and itch and burn at night. Its driving me nuts. I used to be hot at night and need to get the bedroom very cool before I could sleep - and now I freeze at night and sleep under 3 duvet's. 

The medication I am on has a very common side effect of causing a vita B12 deficiency. I am taking vitamin B12 supplements which help a lot.
[jhpc03c] (score 4, diepte 0) As stated, very likely neuropathy. Before asking for a script, try taking Alpha Lipoic Acid.
[jhp2qlz] (score 3, diepte 0) Neuropathy. Gabapentin or Cymbalta. Good luck!
[jhpdt2d] (score 3, diepte 2) Notify your PCP ASAP. Good luck!
[jhpkt5p] (score 3, diepte 1) Yes! Alpha Lipoic Acid helped me a lot
[jhpwec6] (score 2, diepte 2) I have these symptoms, which sent me to get the ultrasound test of my vascular system through my legs and the differential blood pressure test of my limbs (whatever it’s called). But oddly nothing came back indicating a problem. I’m still trying to get to the bottom of this to prevent further progression. 

Can I pick your brain a bit on this? Maybe through pm if it’s more appropriate?
[jhqg4xv] (score 2, diepte 4) I messaged you, I think..  let me know you got it.

Thanks a lot.
[jhpdwyz] (score 2, diepte 1 OP) Long sigh………….
Thank you
[jhpxiys] (score 2, diepte 3 OP) I hope for the same outcome.
[lgogdmj] (score 2, diepte 8) any updates? Was it diabetes?
[jhpyytw] (score 2, diepte 4) Hopefully you DON’T have diabetic neuropathy. It’s not fun!
[jhqg2k2] (score 2, diepte 6) Oh my.
I'm sorry my fellow foot pain friend. You should ask you Dr about it so that you receive a proper diagnosis.
[jhpih4u] (score 2, diepte 2) I was prescribed duloxotene (generic Cymbalta)... game changer for me... we're all different but this has helped so much.  It took about a week to see relief.  I also have Gabapentin which has helped, don't hardly need any now since on the Cymbalta.
[jhr9n9l] (score 2, diepte 1) Cymbalta is a big nope 👎🏼 gave me hella memory problems
[jhrvr7d] (score 2, diepte 2) I was following this thread because I've been meaning to make an appointment for the same thing. I JUST stopped Cymbalta (prescribed for anxiety) because of memory problems. I'm wondering now if it was keeping the foot pain away, and now I'm noticing it more.
[jhpdix1] (score 2, diepte 1 OP) Wow! I will have to look into this.
[kbdzrc4] (score 2, diepte 3 OP) I spoke to my doctor about it and she said it was probably neuropathy. I had been given a prescription of Gabapentin before when I complained of sciatica and I take that periodically. I have noticed that if I do not eat a lot of carbs that I do not feel the burn or itchiness.
[jhpbjbn] (score 2, diepte 0) Mine used to do that as well.  Once I got my sugars under control it went away.
[jhpdg46] (score 2, diepte 1 OP) My eating is not bad. I have cut out cakes, cookies, candy, ice cream, chips. Potatoes, I may breakdown once a month and have french fries and  rice in California Rolls. I try not to consume soda and when I do I have diet. I use Crystal Lite in my water. I use Silk Almond creamer for my coffee. I eat a lot of almonds during the day. I eat a handful of grapes and I gave up tangerines last week. My meals consist of greens, baked salmon or baked chicken wings…It is hard to give ip cornbread and sometimes cheese and crackers or cheese and peanut butter or peanut butter with a fuji apple. What MUST I give up to make the burning go away. I have not been good at getting my 10k steps in per day but I am headed out now.
[jhpeoja] (score 2, diepte 2) Honestly I don't know what else you can cut out. It sounds like you aren't eating bad.   I just know that now that my sugars are in normal ranges, it doesn't happen much at all.    So maybe if your sugars aren't in normal ranges, getting more walking in will help (like you said you were trying).  I drink a lot more water than I used to as well and walk a lot.   Sorry your post doesn't say if your sugars are under control so not sure if that is the issue.   Or if something else is causing it.
[jhpy04c] (score 2, diepte 3 OP) I do not check daily but my numbers no longer go above 125 (when I do check). This morning, I believe it was 112. I will check after I finish my water with Crystal Light.
[jhqgfd9] (score 2, diepte 4) I guess I would probably talk to your doctor if you can then.  See if there is something that can be done. It's hard to sleep when your feet are burning 😞
[jhpc5bx] (score 2, diepte 1 OP) I bought Alpha Lipoic but I do not take it every day. I will start.
[jhpvq94] (score 2, diepte 0) I take Gabapentin 3 x a day and my last Dr suggested Magnesium at night and it helped tremendously. I have double neuropathy. Diabetic and from my CMT disorder
[jhq6dlw] (score 2, diepte 0) I work for a podiatrist. We get these calls all the time. It's almost always either PAD or diabetic neuropathy. Sometimes they go hand in hand. Occasionally we'll get a patient with nerve damage in their back and we have to send them to neurology. We've even discovered blockages in arteries. That's super rare. Because the symptoms can be so similar it is extremely important to go in and see your doctor.
[jhqciqi] (score 2, diepte 2) You're welcome. Hopefully it's something super easy to treat, but don't wait. Just call tomorrow and get an appt scheduled.
[lo91ibg] (score 2, diepte 0) I’ve been dealing with this for many years. It’s so uncomfortable to sleep! I ran across an article saying it could be caused by a thiamine (B1) deficiency. I bought a B1 supplement, take it mid-day and my burning feet subsided immediately.
[lsct853] (score 2, diepte 0) I have this . Currently trying to use clove oil . Mine burns if I don’t wear socks walking , and burns even with socks when trying to sleep with fan and it burns . I have to wear detox feet pads to block. I one of my feet the skin was sore
[lx2an65] (score 2, diepte 0) Having same problem. Started wearing monitor and noticed my bs drops to 3 at night for a bit the recovers to 5.6. Will monitor some more. Been taking Thorn B Complex and am finding this is helping. My Uncle had his foot then leg amputated - I hope this doesn’t happen to me too. Seeing Endo today.
[m4bwcrm] (score 2, diepte 0) Im 14 and my feet burn a little less when im walking but more so when i lay down please help
[jhq0s1e] (score 1, diepte 3) I'll answer what I can.
[ke7e8dv] (score 1, diepte 4) Hi, may I ask what was the outcome?
[ke7ljem] (score 1, diepte 5 OP) I have a doctor’s appointment in Jan. I am pretty sure it is neuropathy from the research I have done and the info. I have gathered here. I have noticed that when I do not eat a lot of sugar or carbs I do not experience the burning or itching and if I do it is very minimal compared to when I over indulge.
[ke7te75] (score 1, diepte 6) I‘ve got the same. Did you try Vitamin B12? Wish you all the best!
[ke9cr4g] (score 1, diepte 7 OP) I take B12 at night. Thank you! I wish you all the best as well.
[lgohm0h] (score 1, diepte 9 OP) Yep. That’s what the doc says. She told me to stop all of the supplements because they may interfere with medication.
[p3tv0u0] (score 1, diepte 2) I do not have diabetes. I, do not have neuropathy, but my feet do not give a shit.  They are on fire.
[pczznve] (score 1, diepte 3) Did you check with your doctor? I don't have diabetes either but I'm yet to visit a doctor. It is getting more and more uncomfortable to sleep.
[jhpdse9] (score 1, diepte 1 OP) I use anti-itch cream is the itch is unbearable. I also have B12 pills that I do not take regularly but I will now.
[jhpdl7f] (score 1, diepte 1 OP) Thank you!
[jhpy1fi] (score 1, diepte 3 OP) Thank you!
[jhqc3o8] (score 1, diepte 5 OP) I am guessing I do. I have been dealing with this for some years but never diagnosed as diabetic neuropathy. I wanted to see if others had the same burning and it sounds like I am having what others who have been diagnosed has.
[jhpxogf] (score 1, diepte 3 OP) Thank you. I will ask my doctor about Duloxotene.
[jhpgc4d] (score 1, diepte 1) Lyrica is helping keep the pain manageable for me.
[o797yf3] (score 1, diepte 1) Pregabalin is likely a possibility too, I've taken it for another nerve pain condition.
[jhp6dm8] (score 1, diepte 0) I have this - it’s diabetic neuropathy. 900-1200mg of Gabapentin at bedtime has helped immensely.
[kbdaih1] (score 1, diepte 2) Any updates? Curious to know what it was. I have diabetic neuropathy and the burning can be so extreme
[p6b1o55] (score 1, diepte 4) Hello can I ask you for an update on this? I’ve been dealing with this lately and I am so scared.
[p6b3sdm] (score 1, diepte 5 OP) Don’t be scared. If I eat unhealthy, I will suffer the consequences. I don’t have the itchiness much at all anymore but I may get burning from time to time. It does not sound as if you are in a bad state. That is good. If your problem is in the early stage of neuropathy, you can make sure it does not get worse. A friend said hers is so bad she has to use a cane and she falls a lot. I wish you the very best but stay on top of it.
[p6b52vw] (score 1, diepte 6) Thank you, I feel more reassured. I had my diabetic check up yesterday and I told the nurse and she put it in my notes for the doctor. Had my blood taken so I’ll have a follow up with the doctor soon. She also checked my feet for feeling and I felt everything so I guess that’s a good sign. It just really burns and hurts at night but my eating has been terrible. I need to sort myself out and focus on my diet. This has been a wake up call for sure.
[p6cf5th] (score 1, diepte 7 OP) My feet were burning so bad at one point that I used ice or a fan. Discipline is something I struggle with so I cave to food when temptation hits. Best wishes ❤️
[jhpxfoq] (score 1, diepte 1 OP) I started taking Magnesium a few weeks ago to help me sleep. So I have in my possession: Magnesium, Metformin, Alpha Lipoic Acid, Chromium Picolinate, and B12
[jhqbmkw] (score 1, diepte 1 OP) Thank you.
[loapm7u] (score 1, diepte 1 OP) I realize it is neuropathy.  I have my good days and bad days. I will buy the B1 for sure.
[lowzcos] (score 1, diepte 1) Hey, I have the same and B1 also helps me! Can I ask what form of b1 you take for your burning feet and what dosage? How quickly does it help you? My experience is with benfotiamine and it helps within 3 days usually.
[lpw1j6t] (score 1, diepte 2) I purchased Thiamine Mononitrate from Amazon https://a.co/d/bUBSxAl
I noticed less burning after 2 days. It was really remarkable!
[lsel7l2] (score 1, diepte 1 OP) I have neuropathy 😔
[lx2ri3m] (score 1, diepte 1 OP) Oh no! I pray that does not happen to either of us.
[m4bytl5] (score 1, diepte 1 OP) I have not been clinically diagnosed, but I am pretty sure it is neuropathy. Your parents should discuss with your pediatrician.

