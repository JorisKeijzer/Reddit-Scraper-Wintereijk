# Label-batch batch_0292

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
Schrijf het resultaat naar `batch_0292.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 15fgoan, 17kt5hi, 1dbejbp).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 15fgoan ===
SUBREDDIT: r/gout
DATUM: 2023-08-01  SCORE: 12  REACTIES: 63
TITEL: What does Gout feel like in the feet?
POST (source_id=post):
39 M, healthy with no issues. 

Recently underwent a health test and urate reading came back high at 	  
524 umol/L (micro mile per litre).   Was adviced by GP to just drink lot of fluids and avoid high purine foods.    

For the first time a realized that the big toe pain I have been feeling in both toes was due to urate readings.  They surface  randomly but there's never any swelling.   I recently started experiencing pain (not excruciating) in the entire sole of the foot that it makes walking a bit...cumbersone and there is pain...a bit more than dull but not excruciating.

My GP just asked me to take advil if the pain gets worse but I wanted to hear from the community here what does it even feel like. Should I just ask for an X-ray?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jucx9cq] (score 10, diepte 0) Feels like minor plantar fasciitis to me, not sure if an x-ray will show anything.  I prefer naproxen sodium or Indomethacin over ibuprofen.
[jud0pbu] (score 8, diepte 0) Mine felt like I broke my toe.  It radiated from the joint where the toe attaches to the foot but all in all it felt like it was broken.
[jud2o3n] (score 7, diepte 0) Mine is never in the toes. Either around the arch, the outside, or the front of the ankle.
[jud32e7] (score 6, diepte 0) I'm currently on the mend from my first gout attack. My foot felt like someone had bound it with an elastic bandage wrap as tight as they could and had left it there for days. It felt like my foot was going to explode. I also experienced shooting, burning, stabbing, and throbbing pains. It felt like fire was shooting out the end of my big toe. I've flipped my kneecaps out of place countless times, I even pulled a muscle in my back and passed out face first onto a table, and I've had three babies with no epidurals, and the pain of this gout attack was worse than any of those.
[jucy9e1] (score 3, diepte 0) I am 39 as well,
Gout affects me from the middle right side of my left foot all the way up to my big toe. At the same time, I do however deal with the heel issues you are speaking of.
[jud7pox] (score 3, diepte 1 OP) Yeah, convincing the GP to refer me to a specialist is a whole different ball game in this country (Canada).  Not able to just go to a specialist on my own.   Will be quicker to fly elsewhere and see someone
[jud88gf] (score 3, diepte 2) It’s a metabolic condition that you will have for life. It’s a result of your body not being able to expel enough purine to prevent uric acid crystals from forming in your joints.
[juf4953] (score 2, diepte 1) Yep very much this. I definitely have gout, and would get pain in the middle of my feet often. I always thought that it was the signs of a flare and would take colchicine. 

When I told my Rheum about it last time I was in for a check up, she told me there’s no joint where I was pointing and that it’s most likely untreated plantar fasciitis because I also have very flat feet. 

She referred me to the in house specialist and I got fitted for orthotics. Haven’t had that pain since.
[jucz9ut] (score 2, diepte 1 OP) >al wi

Thanks for sharing.  Do you feel this getting better or is it something that we just have to manage for the rest of our lives (diet/medication)?
[jucz0he] (score 2, diepte 0) It's like after big heavy object landed on your toes, and keep feeling like this until treated.
[jud1irg] (score 2, diepte 1 OP) Sorry to hear.  Hope it is better now.  Mine more feels like a sprain that cusses difficulty in walking.   Surfaces randomly at avrious times in the month...may last for a few hours .


But the pain in the sole of the foot has been there for a full 3 days now , happened for the first time in my life
[lftz218] (score 2, diepte 1) My first ever gout flair cause me to believe I broke my toe while sleeping and went for an X-RAY
[jud7gkm] (score 2, diepte 0) Your gout pain sounds like mine. Not excruciating, but comes and goes without swelling. I recommend seeing a rheumatologist. They usually take a more aggressive approach than just treating the symptoms. Early treatment of gout (UA lowering medication) can prevent you from experiencing the excruciating pain AND can prevent permanent joint damage.
[jud81tl] (score 2, diepte 2) Oh, I’m sorry to hear that. Maybe ask and see what happens. The worst he can say is no. But maybe he’ll say yes.
[jud7vg7] (score 2, diepte 1 OP) Does it ever disappear permanently or is it one of those life long conditions that needs to be managed ?
[judaesd] (score 2, diepte 2) For some it is a life long condition, for others it is not.  I definitely agree with seeing a rheumatologist (hopefully you can).
[juddiro] (score 2, diepte 0) I’ve never had the typical centrally located toe pain. I usually feel it in the top arch of my feet or the inside of my ankle, but that’s when it’s mild and I can sort of walk if I carefully place my foot down. When it’s bad, my entire foot swells up and it feels like razor blades have been shattered into a million little slivers on the inside of my entire foot. So much pain to the touch that even a strong breeze can make me flinch.
[or68utg] (score 2, diepte 1) I’m currently facing my first gout attack and this made me laugh out loud. Def needed right now because this goblin was clearly raised in the depths of hell.
[ox9629r] (score 2, diepte 2) I think I just woke up to my first one and that fcker must of snuck in
[ox9nhjb] (score 2, diepte 3) I’m telling you it’s brutal. Highly recommend seeing your doc and getting anti inflammatory drugs. They gave me the first set in my butt and then medicine for the rest of the week. Within a few hours the pain went from excruciating to bearable and by the next day I could finally walk with only minor pain.
[oxcyvej] (score 2, diepte 4) They said it isn’t gout but more than likely a Morton Neuroma or a Tear of some sort.
[oxd0ni6] (score 2, diepte 5) Oh well hopefully that’s better than gout because trust me it’s a b\*tch.
[judvyz5] (score 2, diepte 0) I could have sworn that I had broken a bone in my foot. When I went to urgent care I told them that I had somehow broken a bone in my foot. I was convinced. X-rays came back and there was nothing broken. The Dr suggested that I might have gout and ordered a uric acid blood test. They told me that they would call me if it came back from the lab as abnormal. They next day I got a call telling me that UA levels in my blood were elevated, consistent with gout and they told me to follow up with my primary.
[juegqtx] (score 2, diepte 0) **Tricky one - mine has felt like a mixture of things**

\- The toe joints are arguably the worst, feels like burning/throbbing constantly / even at rest. That, for me, is the peak of the \*shit\*. Imagine stubbing your toe or dropping something on it, that initial owchies, but ten fold. 

\- Ankle pain is almost as bad, if not worse, as sometimes I can walk okayish with the toe pain but when it's ankle - NOPE. Each step is a hobble and a wince.

\- Other places I've had it are top of foot (doctors attributed this to *tendonitis* before the gout diagnosis - but it feels like bruised/aches when moving and walking

\- Can be like  plantar fasciitis pain for me (which it likely is, separate / in addition to gout). This is what doctors felt it was for *years*. It could well have been - rather than gout.

Urate readings being high should really spur the GP to at least get you on some other meds - OTC meds didn't do much for me, they *numb* the pain slightly, but not completely. I'd try pushing back and getting on something like colchicine in-case of flare-ups - at the very least!

**Other than that:** 

\- Hydration station! Not excessive, imo, but at least 8+ glasses. Teas help too!

\- Ice packs

\- Light stretches/daily stretches to keep circulation going. Socks help too!
[juev8lv] (score 2, diepte 1 OP) Thanks you for sharing and for those helpful tips!
[juh0p3h] (score 2, diepte 0) I thought it was tendonitis for years, and that's what my local clinic told me too. It feels like pain running from a tendon in your ankle to your first 2 toes when it's just a minor flare-up. Finally, last year I had a full-blown attack in the middle of my sleep and went to a podiatrist and was diagnosed with gout in my ankle. My foot was so swollen that I couldn't even get my toes under the bands of my flip flops. Absolutely excruciating pain across my entire foot that radiates from the ankle. I had to crawl to the bathroom to throw up from the pain. The weight of my blanket felt like an anvil was crushing my foot. It really makes you consider how much you enjoy life because I wanted to die that night. Amputating your foot with a hacksaw would seriously be less painful. I was given Vicodin and Prednisone for immediate relief, then allopurinol as a preventative. The Vicodin doesn't do a damn thing to help the pain, but it helped me sleep the first couple days. The Prednisone makes it bearable to lay in bed all day as long as I don't move that foot at all. I borrowed a scooter from my friend to get around the house because I couldn't walk. It lasted a total of 6 days, with that first night being completely agonizing and demoralizing, the next 2 days being nearly unbearable, and the last 4 days being just pretty painful. I haven't had an attack like that since, and I thank my lucky stars every day for it
[juh5q1x] (score 2, diepte 0) Feels like your foot has crushed up glass in amongst all the tendons and bones, friend of mine went to hospital one morning because he thought he'd broken his foot in his sleep...it was gout. Just finished a week with it in my knee, absolutely savage pain.
[juhbq1f] (score 2, diepte 0) First toe left foot. Feels like someone is welding on the joint. Worst pain I’ve felt as an adult, and I’ve had a few surgeries.
[jufpux1] (score 1, diepte 2 OP) >orthotics

Hmm...very interesting.   Will definitely be speaking to the doc about this one.   THe middle of the feet isn't disappearing and am approaching 72+ hours at this point.
[juhvwdu] (score 1, diepte 3) Yep I’d definitely explore that. 

I have wide feet, so I’ve always either squeezed my feet into regular shoes or wore stuff like crocs that are more malleable/comfortable, but offer 0 in terms of structural support. 

I’ve now gotten wider, well fitting shoes with orthotics in them and have absolutely 0 discomfort there. It has been a game changer. Just got back from a vacay where I was doing 15-20K steps a day and didn’t any any issues at all. 

I found that my plantar pain would sometimes trigger attacks too, so I’d be overusing colchicine to prevent it. I’m much better off now.
[jufdvbz] (score 1, diepte 2) If you get your uric acid levels low enough 5.5mg dl for long enough 1-2 years, you can clear out all crystals. Often you will need allopurinol
[juczmcc] (score 1, diepte 1 OP) Wow...crazy.  Sorry to hear.  Definitely don't feel that.  If I had to classify the pain on a scale of 1-10, I would rate it somewhere b/w 4 to 6
[lyg5i57] (score 1, diepte 2) Sounds more like plantar facitius
[lfuddhj] (score 1, diepte 2) Mine started like I had stubbed it badly and grew from there.  Started Friday morning then by Saturday morning I had to go to the urgent care for x-rays, etc.  They fixed me right up and I thought maybe it was a one time thing.  Yeah, I wish.  Allopurinol has saved my life though.  I feel like a real person now.
[loxlpsn] (score 1, diepte 3) did it stay in your toe? what dose allo are you on and do you take it just for a little while?
[loxosf6] (score 1, diepte 4) 300 mg until I die.  I will not take that chance again. 

It mostly starts in my toes but my ankle started showing signs at times so I finally got on allo for good.  The colchicine was effective with full on attacks but dealing with minor pain all the time was way too much.  I did not realize how bad it was until it was gone and then I messed up by taking Pepto and caused an attack.
[juddg7q] (score 1, diepte 1) The outside of the foot for sure, it's weird because no joint is there. I get extreme pain in my big toe. A few years ago. I chalked it up to being turf toe. I tend to bend my toes when using my computer but nope its gout.
[ksf4uvm] (score 1, diepte 2) Last week I experienced it for the first time and it is absolutely stupid.  Mine was arch or started and the worst there but regardless everything on both feet it seemed. 
Anyways I'm not sure you'll get this but since the flare up I've been researching reading up on the gout and a couple different specialists said try to not get injured cause gout will find it.  
How many days afterwards does the funk last?  Mine come on one ago today.  2 1/2 to 3 days of foggy memories other than pain.
[kr7d6jn] (score 1, diepte 1) This is exactly how mine is. I thought the drs where misdiagnosing me cuz it was never in my toe but Reading this definitely makes me feel better or maybe worse lol
[kr7ve04] (score 1, diepte 2) I actually had a doctor tell me it wasn’t gout because it wasn’t in my toe and I was in my early 20s. He didn’t do any bloodwork or anything.
[jv03ho3] (score 1, diepte 1) Sounds very close to my attacks. They're awful.
[judaz6n] (score 1, diepte 0) I have experience in ankle, foot, toe, and just recently... wrist/hand flares.  In all locations I describe the pain as: the area is being inflated with an air pump and it's just about to blow, AND every bone is broken.
[juevfa9] (score 1, diepte 1 OP) > me from the middle right side of my left foot all the way up to my big toe. At the same time, I do ho

Not sure why folks would downvote.  Thanks for sharing.  Definitely hasn't gotten bad as yours but am going to be very careful with my diet and lifestyle from now knowing how bad it can get.
[judfb6r] (score 1, diepte 0) At first a flare feels like my joint needs to pop back in place. When it really flares up, it feels like glass shards are packed into the joint. In my toes, the skin gets extremely sensitive and the weight of a sheet is excruciating. I have also experienced plantar fasciitis, which feels like exactly what is happening to the foot. The tendon that runs from the heel to the toes along the bottom of the foot shrinks and pulls on the heel. Most of the pain rests in the heel. Try rolling a frozen water bottle on the floor with your foot for about 10 minutes a night. Stretch your calf muscles with focus on the Achilles and get hard arch supports for your shoes.
[judhj9e] (score 1, diepte 0) My big toe just feels/looks very swollen and any shift in movement is very painful. It feels like its being being squeezed mid flare up.
[judlcod] (score 1, diepte 0) I have fractured my ankle twice, and gout pain is way worse. I went to doc with what I thought were stress fractures or dislocated toe in the foot because I had been upping my excercise the days leading to the first attack. 

As I went with the bad foot for a couple of days, the rest of the foot suffered and became very painful from walking wrongly on the foot. 

BUT, after starting Allo and getting back into the groove, the excercise can be done 4-5 times a week.
[judt73f] (score 1, diepte 0) I get it in my big toe joints. It feels like a goblin has found a large iron nail, magically heated it up red hot ( so it never cools )  then proceeded to pound it between the joints. Then he walks off and leaves it there for 2 weeks...laughing the whole time.
[p5y11hu] (score 1, diepte 6) Are you a female with gout? I’m only 29, but something has happened 3 times where my left toe at the 1st interphalangeal joint started hurting like hell out of nowhere. The first time I thought I’d cut it open in my sleep or that I had cellulitis in it (it was red and tight), then the next time it was only brief- then this time it started hurting randomly at 2 AM and I was like “what the fuck it’s back”- I hobbled some today while walking at school but it wasn’t horrible- but tonight it feels like a Charley horse and it throbs and feels numb. But it’s not the typical “if a bedsheet touches it I’m screaming”- does that sound like gout?
[p5zav3e] (score 1, diepte 7) Certainly could be. I am a woman. I am on a GLP1 and I have an overactive bladder so I have issues staying hydrated. Gout in women before is sometimes caused by this especially in their 20s or 30s, at least it was in my case. Also are you having a lot of beer, shellfish or red meat? What created my flare up was 6 beers I had over the two nights before. I think it created too much uric acid build up and it deposited the crystals in my big toe.
[p60vnph] (score 1, diepte 8) I don’t drink, but I eat like shit and I’m really bad about staying hydrated lol I was about in tears last night. It hurt so bad. To the point where a blanket touching did hurt . It got worse after I wrote this
[p61ioxl] (score 1, diepte 9) Yup. Sounds like gout. I would 100% avoid red meat and shellfish if you’re eating any of that. You want to avoid foods and drinks high in purines and drink tons of water and maybe a Gatorade or something high in electrolytes. It will dissipate if you don’t eat more purines. But it lasts for a few days and it’s usually a day or two of absolutely excruciating big toe pain and redness.
[judvjpm] (score 1, diepte 0) I have some issues with the big toe but mostly it’s the top of the foot. I seem to have more pain on the release of pressure of walking versus the stepping down pressure. Completely different from plantar fasciitis for me which mostly heel and arch pain.
[judyebc] (score 1, diepte 0) Mine was the same as yours with achy feet and toes with pain that moved around.  I didn't think it was gout until the big toe nailed me with pain for about a week.  Nothing else compares to that pain.  Dr told me to hydrate ect and would give me a prescription for prendezone just call him.   My uric acid level was normal according to the Dr.  7.2. so he said he wouldn't prescribe me anything more for now.  I get the achy feet and I can tell it's going to do it again so I drink a lot of water.  A lot.  That always seems to make it go away.  As far as I can tell the only real trigger is beer.  I changed my diet significantly and started taking a lot of anti inflammation type supplements.  I'm not sure anything really makes a difference except for beer and hydration for me.    It's been six months now since my one and only real flare.  Holding out for now.
[jue0pqn] (score 1, diepte 1 OP) Nice to hear that you are managing it well
[judzw7k] (score 1, diepte 0) Feels like every bone in your foot is broken.
[jue0jgi] (score 1, diepte 1 OP) Ouch
[jue4de3] (score 1, diepte 0) I’m not sure this is helpful, but I’m 49 now and in 2023 have experienced two “traditional” gout flare ups that affect my big toe knuckles. Feels like somebody is slicing my toe off. I’m now on allopurinol.

In fall 2021 and possibly earlier, I experienced what you’re describing, a “sprain” kind of thing with one foot that was painful along the sole. 

This year I mentioned both to my primary care physician. It seemed like he thought the former was plantar fasciitis, or at least he called it that.

I think medical wisdom is that they are distinct but can be comorbid.

Hope this helps.
[juedjtw] (score 1, diepte 0) My first gout was mild too, if you feel pain like there is needles and/or fire from inside your joints, then it is probably gout

I hope for you that is is not the start of this sinister disease :(
[juei1ne] (score 1, diepte 0) Had it in my hand 11/10 pain, please kill me I can't even move. Had it a second time in big toe 7/10 hurts a lot, but not too bad. Felt like my toe was severely bruised or slightly broken. Both times the sensation can be described as broken glass inside me.
(17 reacties met lagere score weggelaten)

=== THREAD 17kt5hi ===
SUBREDDIT: r/gout
DATUM: 2023-10-31  SCORE: 3  REACTIES: 51
TITEL: 6.36 uric acid yet the heel of my feet is aching
POST (source_id=post):
Is there any way I can stop my feet from throbbing in pain? Any home remedies? Is there a chance that this pain will stop? Can my uric acid be reduced to normal? I already consulted a doctor about this yet she did not have me any medicine since it's not that high. Any home remedies or advice?

Thank you

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k79yd9h] (score 5, diepte 0) Prednisone worked for me. I gave up on home remedies when it got this bad.
[k7axiqv] (score 5, diepte 2) Then you need to ignore all the advice given here until you are diagnosed.
[k7af0c4] (score 4, diepte 0) I would take naproxen and consult your Dr about getting allopurinol. My level was at 6.5 pretty constant and got terrible flairs. I saw my podiatrist and he said we to get it under six. I was given colchicine twice a day for one month when I was starting allopurinol. I currently am taking 300mg allopurinol and will get my levels checked after my sixth week.
[k7ax1or] (score 4, diepte 0) Uric acid is lower during a flare. You need to get retested a couple weeks after your flare is gone. If you have gout. 

Did your doctor diagnose you with gout?
[k7au6wa] (score 3, diepte 1) +1 for the heated foot bath. They're about $50-60 on Amazon but worth it. Really helps with the aches for me with some Epsom salt. You could of course just use a bucket and hot water but the water gets cold quickly. Being able to keep it hot for 20-30 min makes a big difference.
[k7bjt5y] (score 3, diepte 4) Rheumatologist but that will take a while. Take alieve aka naproxen and drink a lot of water or get steroids. Your general doctor can take a blood test, but that doesn't mean much. Your uric acid can be normal and have Gout or you can have high uric acid and not have Gout.
[k79v7pf] (score 2, diepte 0) I know the feeling, I'm currently nearing the end of a flare up on my knee. I usually ice every hour, keep it elevated throughout the day even during the nights, drink loads of water and ginger tumeric tea before bed. This works for me, a friend of mine does Epsom salt soaks and that works for him so give either option a go and see what works.

If you can get your hands on some Prednisone then go for it!

Hope you feel better.
[k7akc5a] (score 2, diepte 1) I would avoid ice when having a flare up. From my experience, when I have used iced in the past, my attacks have lasted substantially longer than when I use heat. Reason is that heat promotes better flow of blood and helps get rid of the junk in there faster whereas ice does the opposite. Sure ice does provide momentary relief while the ice is on but ends up prolonging the gout flare up. The other tips you suggest are great though 👍
[k7bk0t1] (score 2, diepte 2) People downvoted you but i've also found Ice never helps me.
[k7btinm] (score 2, diepte 3) Me neither.. :)
[k7af58f] (score 2, diepte 1) Prednisone gave me terrible insomnia but that's only my experience.
[k7aebmm] (score 2, diepte 0) OTC naproxen like Aleve might help.  Advil also help but my doc also say that's not strong enough. Consult with your pharmacist on how much to take. key thing I learn is not just pain killer but it has to be anti-inflammatory to stop the gout attack.
[k7atd6j] (score 2, diepte 0) You should look at finding a rheumatologist. It seems like many general doctors just don't understand gout. I can only assume as much is the case here if they chose to give you nothing and prefer you suffer instead. Just my experience, I've had "random" foot pains where I'd wake up unable to walk on a foot since I was about 20, maybe once per year, but never once was gout even considered by docs until I was 30 and got the classic big toe flare.
[k7avaoi] (score 2, diepte 0) I’d be careful about asking for natural remedies. They’ll eat you alive
[k7bn2ue] (score 2, diepte 3) 100% agree.   


OP need to get help to sort out what is causing the pain in the heel.  As it might have nothing to do with gout and could be plantar fasciitis.   


Even if OP is correct that it was cause by uric acid (which bacially is gout) without the properly treatment you are just having your own immune system eating up your join and bone in the process.
[k7bmxse] (score 2, diepte 5) But without a diagnosis of gout, it's hard to impossible to get a rheumatologist because most require a referral. At least in the USA, but I have no idea where the OP is
[k7bppz0] (score 2, diepte 0) >Any home remedies? 

No. I don't have any home remedies.

>Can my uric acid be reduced to normal?

Yes, Allo is a medication that is typically used to lower Uric Acid for those who have been diagnosed with Gout.

>or advice?

It is not clear what type of doctor you have seen. Whether he/she may be a General Practitioner.

If you have not seen a Rheumatologist, I would suggest seeing one. You may or may not need a referral to see one based on your health insurance.

This is a forum for Gout. And it is not clear whether you have an accurate diagnosis for Gout. This YouTube video is from a Podiatrist who talks about several ailments that cause foot pain:

[https://www.youtube.com/watch?v=Qf9YNDpRR8s&ab\_channel=Dr.AndrewSchneider](https://www.youtube.com/watch?v=Qf9YNDpRR8s&ab_channel=Dr.AndrewSchneider)
[k7bs7o1] (score 2, diepte 0) Find a new doctor who will give you a prednisone shot in the affected foot. It will be like a miracle and you'll walk normally out of the doctors office. Insist on the shot and insist on having it in your foot and not your butt. The prednisone pills work too, but it'll take a day to kick in. Then see about getting on allopurinol if you are diagnosed with gout.
[k7bt4po] (score 2, diepte 1 OP) Thank you!
[k7btgg9] (score 2, diepte 0) Sometimes, the uric acid goes down when you have a gout attack.  You likely need some indomethacin while you go through your flare.
[k7fwrwo] (score 2, diepte 2) You can treat the inflammation now and reduce movement in the future (causes inflammation) but only cureable if surgery which few podiatrists want to do given the technical issues of the surgery and high likelyhood of issues... 

Look on amazon for Skyfoot adjustable orthodics. 

Podiatrist said all it does is raise the heel when walking so it drops less. Less drop means less rubbing and possible tearing of scar tissue on inside. If i over stretch before a workout or dont stretch after one i can feel issues. Ive had the pain n inflammation pretty darn bad but kept at bay last few months. Also use ice to reduce inflame NOT ever heat... Good luck on your journey and hope this helped!
[k80nnkf] (score 2, diepte 1 OP) Tbh I haven't have any diagnosis yet. I was just trying to check as to what insights I can get here. Thank you
[k80pzpp] (score 2, diepte 3 OP) Thank you for letting me know!
[k7bohn3] (score 1, diepte 3) Yea exactly. It helps for the moment but all my attacks too way longer to recover from.
[k7a0g4x] (score 1, diepte 1 OP) Do I need prescription for this?
[k7a0nvq] (score 1, diepte 2) Yes.
[k7a19se] (score 1, diepte 3 OP) Thank you
[k7a2esc] (score 1, diepte 0) I found that a TENS machine helped a bit but it still took several weeks for me to get over my heel pain last year.
[k7b0692] (score 1, diepte 1 OP) Thank you!
[k7b3rt9] (score 1, diepte 1) Ya I’ve always been told that 4.5 is the low end of having High UA
[k7af3bg] (score 1, diepte 0 OP) Thank you!
[k7ax7sw] (score 1, diepte 1 OP) No, I was not diagnosed with gout.
[k7bfnik] (score 1, diepte 2) Don't self diagnose. People will tell me they have got I hear them and tell them go to the for doctor you don't have Gout your pain is 1/10 of what it would be.

Them: What?

Me: Are you contemplating cutting your toe off so the pain goes away?

Them: Really?

Me: Really, go to the foot doctor.
[k7bgzv5] (score 1, diepte 3 OP) I'm not diagnosing myself. I will look for the right doctor once my shift is done
[k7bvwxx] (score 1, diepte 0) It can be due to muscle cramp or tendon problem
[k7coh8n] (score 1, diepte 0) The heel? Can you describe the pain some more? Might it be plantar fasciitis?
[k7dw3vd] (score 1, diepte 1 OP) It like a throbbing pain sometimes and it feels like someone's hammering my heel while walking
[k7dycda] (score 1, diepte 2) Does it feel like you are walking on a marble in the very center of your heel?
[k7e3qzq] (score 1, diepte 3 OP) It's not just the center of my heel, sometimes it's the side of my heel as well and now it's currently spreading to my whole feet. It doesn't feel like marble, just like someone's Hammering my heel everytime I walk.
[k7e4s2m] (score 1, diepte 4) Do you have access to a podiatrist? Not sure this is gout, but I’m also not a docto
[k7e54kw] (score 1, diepte 5 OP) As of the moment I don't have. But I will try checking ones I already have a free time since  Health care is inaccessible here in my country
[k7ctvio] (score 1, diepte 0) Are you sure it is not Plantar Fascitus on top of gout?  I've had both and PF can take a long time to heal correctly.
[k7dog16] (score 1, diepte 1 OP) How long was the healing time? Do I need to see a feet doctor?
[k7eyycu] (score 1, diepte 2) I would absolutely see a podiatrist... to make sure you know what is goin on.  I have had both, and the gout for me is never in the heel... Plantar Fasciitis is exclusively in the heel.  It took therapy and the right shoes and took 6 months for me.
[k7ez6id] (score 1, diepte 3 OP) Now it's currently spreading in my feet. But most of the time it's just my heel.
[k7fuy0s] (score 1, diepte 0) Could be bonespurs... i have 6.6 u/a level. Thought "heel gout" (not a thing) or ankle gout (rare) but podiatrist said its bonespurs! 

Simple xrays can tell you. I took rx strength aleve and got these $12 per pair shoe insert sets that lift my heel 1/16 of an inch (or put two in) in all my shoes and bam. Pain reduced to occassional, weather or activity related.
[k7fvu2y] (score 1, diepte 1 OP) Hi is this curable? What kind of pair shoe insert did you bought? Does it has a specific date
[k7fx1cc] (score 1, diepte 3 OP) THANK YOUUUU!
[k8md95p] (score 1, diepte 1) She's 22. As a doctor, likely not at this point.
[k7tajno] (score 1, diepte 0) How do you know it's really gout?  The heel seems an odd place to get it.  Usually, it's the toes.
[k80o0bl] (score 1, diepte 2) Good luck, I would go to a podiatrist.  He or she will tell you what's wrong.  I understand it's distressing to you and it hurts.  I really don't think you've got gout.

=== THREAD 1dbejbp ===
SUBREDDIT: r/gout
DATUM: 2024-06-08  SCORE: 20  REACTIES: 43
TITEL: WTF. I have it in both knees and both tops of my feet and both ankles right now. 
POST (source_id=post):
I’m basically bed ridden. I’ve had many flairs since my mid twenties, but nothing like this. It’s pretty overwhelming. Any advice would be greatly appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l7qzq2m] (score 17, diepte 0) Prednisone asap

Use a tele health call if you can’t get to the dr.
[l7qjzto] (score 10, diepte 2) Why did Allo not work for you?

Allo can take a year to come into full effect. Took about 3-4 months for me. During the initial period you get a few attacks as the tophi is removed from your joints, once that's over you keep taking it you stop getting most/all attacks at all. I haven't had any since that initial period. I do gym everyday now and feel way better.

So please, tell me why Allo didn't work for you?
[l7qm4sa] (score 10, diepte 4) Your dosage may have been too small to adequately start dissolving your uric acid crystals. I would see a new doctor and monitor your uric acid levels religiously the first year on Allo.
[l7ql9r8] (score 9, diepte 4) Indo isn't preventative.

Did you get blood tests to check your Uric Acid levels during the course? The dosage has to be adjusted based on your SUA
[l7qmx1d] (score 6, diepte 4) Your dosage may have been too small to adequately start dissolving your uric acid crystals. I would see a new doctor and monitor your uric acid levels religiously the first year on Allo.
[l7qz8xy] (score 5, diepte 4) You’re not supposed to stop taking the allopurinol. You’re supposed to do that and take the indomethacin during a flare up, but stay on allo to lower your uric acid such that the crystals dissolve over time.
[l7qjbd7] (score 4, diepte 0) Hey I've had that before. It was an absolute nightmare.

Are you on Allopurinol or something similar?
[l7qtbto] (score 4, diepte 2) Allo takes a while to work but it is a real solution for most people. Side-effects are usually manageable. See with your doctor if you could give it another go. Best wishes.
[l7qoyn1] (score 4, diepte 0) Can you somehow make it to the doctor for Prednisone? It will start the healing process and help you out. The knees are large joints so it’s gonna take a while for those to clear up even on Prednisone. 

If you can’t make it to the doctor, ice up the areas, rest and good luck. Gonna take a long time to get it out of the knees without the proper medication.
[l7r99mr] (score 4, diepte 0) Are you on allo? If not why not!?!?
[l7qkdac] (score 3, diepte 3 OP) I’m not real sure why I didn’t work. I took it religiously for years. I would still have attacks anyway. I told the doctor and then I was put on indomethacin.
[l7qsdr0] (score 3, diepte 4) Careful with the indomethacin. When I first started having flareups, I was allergic to both allo and probenecid, so indo became a food group. I took it for a long time until Uloric (febuxostat) became a thing. At one point, the indo gave me a bleeding ulcer and I had to get a two-unit transfusion.

Have you asked your doctor if probenecid or febuxostat are right for you?
[l7rpine] (score 3, diepte 6) Did you test your uric acid levels while on Allo, how did you conclude allo dint work? 

Even if you get flares while taking allo, it means that allo is still working, you should take colchicine along with allo to help with flares at least for 6 months to a year.

If allo doesn't work, try feboxostat 40 as suggested along with colchicine. Flares will come when uric acid reduces in the body. 

If you are in the US and the cost of the drugs is a concern, here's the link from another post to consider,
https://costplusdrugs.com/medications/categories/gout/
[l7qkqmr] (score 3, diepte 3) I agree. Allo takes a while to work but it is a real solution for most people. Side-affects are usually manageable. See with your doctor if you could give it another go. Best wishes.
[l7qmi4l] (score 3, diepte 5) You replied to the wrong person.
[l7qmxyl] (score 3, diepte 6) Oops, thanks.
[l7r1qwk] (score 3, diepte 1) Ice did the opposite for my knees. It seized up my gout and made my knee rock solid making me unable to move. Just don’t over do it!
[l7r6td2] (score 3, diepte 1 OP) I don’t eat red meat. I don’t drink beer. I’ll have a cocktail occasionally. I hike or walk my dogs regularly. I could always be healthier but I don’t think I’m leading a particularly unhealthy lifestyle
[l7r7phz] (score 3, diepte 0) Last time this happened to me I was out of work for almost 2 months.
[l7rtdxz] (score 3, diepte 0) You are having a medical crisis. Treat it as such—i.e., with a doctor. “Allopurinol didn’t work for me” is fatalistic, unrealistic, irresponsible, and kinda dumb (I say this with all the love in the world). Gout is a medical issue with a near-unrivaled medical success rate. Allopurinol is only one of a bunch of effectively curative medical interventions for gout. Please please please don’t condemn yourself to a life of suffering when the disease that you have is sooooooo eminently treatable with proper care! 

All the best!
[l7qvthv] (score 2, diepte 5 OP) I have not asked my doctor about those, but I will on Monday.
[l7qxkrb] (score 2, diepte 3) Are you currently still on allo? Is there a possibility to get on allo then stop using it after a year or two when uric acid levels are in the “normal” range and you no longer get attacks?
[l7r1vbo] (score 2, diepte 4) Yes I'm on Allo. 

The issue is genetic, getting off of Allo will eventually lead the problems that put you on it in the first place.
[l7tcm51] (score 2, diepte 1) Second this. I was just recently hospitalized for the same thing in almost the exact same locations.
[l7txp2o] (score 2, diepte 3) 5 mg is generally too small an amount to be effective for me but I can definitely see it being dangerous for the baby.  
Prednisone usually works pretty fast but if I'm in a full flare I'm taking a lot more, like 40 or 50 mg.
[l7rrzi4] (score 2, diepte 1) Problem solved! So awesome that gout is just this easy. (Fuck you, blueice03. Fuck you right in the ear.)
[l7s2a46] (score 2, diepte 0) 300 mg daily of Allopurinol for the rest of your life. I thought I was immune, after 5 years of taking allo, I thought I was immune, active, eating healthy and got lazy. Here I am on my vacation in Mexico with a big toe flair up, vaca essentially ruined. Good news is you can get Allo over the counter for $5 for 20 300mg tabs!
[l7s2ags] (score 2, diepte 0) 300 mg daily of Allopurinol for the rest of your life. I thought I was immune, after 5 years of taking allo, I thought I was immune, active, eating healthy and got lazy. Here I am on my vacation in Mexico with a big toe flair up, vaca essentially ruined. Good news is you can get Allo over the counter for $5 for 20 300mg tabs!
[l7tfwnj] (score 2, diepte 1) Or even cheaper…love mi farmacias. Prednisone too.
[l7sjg16] (score 2, diepte 0) Google pseudogout. Have you ever had any fluid from a gout flare-up tested?
[l7ukk5q] (score 2, diepte 0) You have to lower uric acid. It is going to take time but get back on allupurinol and stay on it and keep up with testing to see that it is coming down. I’m 55 I started getting gout in 20’s . I’ve had all sorts of attacks and knee was the absolute worst swelled up like a basketball after hiking up a very sharp incline. Also came from a family into alcohol consumption and culinary pursuits. Anyways , one threw away allupurinol script and suffered the rest of his life. Constant gout attacks and meds to try and get some sort of relief. I’ve found if I take colchine it seems to weaken my whole immune system and I get more gout attacks and all sorts of sick. Indomethacin was weird I had some relief and I had some weird side effects. Prednisone gets me out of an attack always! Then I taper back on to allupurinol and in the past stopped taking it and worked on health and natural methods. Finally I stayed on allupurinol  and always take electrolytes. I take a comprehensive pre pro post biotic to help break down purines. Staying hydrated is huge , put  off first meal to I termitten fast as long as you can to work on your insulin resistance and lose some weight and help your body recover. Gout is a metabolic disorder with usually many issues. 80% of uric acid is produced regardless of diet. I’m stubborn, I still drink red wine and will give that up if I have to but don’t want to yet. Check urine color. 1st of the day and after you take electrolytes check again. If your dark yellow or orangish you are dehydrated and need to get it clearer and lighter or you will have an attack. As you stay on allupurinol and levels come down you can start dissolving build ups you cannot see(some you can under skin) sauna soaks seem to help. Next I will try red light therapy read a lot of good things about it. Get well. Many have been there and it gets better. Sometimes without the right doctor it does not get better. Dr bergs electrolyte capsules and Dr gundrys bio complete 3 are my preventatives 300 mg allupurinol  daily. Prednisone for an acute attack and 800 mg ibuprofen after eating something and do not lay down right away after taking. Every 6-8 hours if I need for pain relief. I won’t take colchine(once took too much in a day wasn’t keeping track lucky it wasn’t fatal and a few times had the suits so bad it was like the worst food poisoning one could experience )
[o6vtlaj] (score 2, diepte 0) Did you get it figured out? How long did it take? Dealing with a knee flare now.
[o6z040i] (score 2, diepte 1 OP) I did eventually. That event was like no other. I switched from allopurinol which didn’t have the results others have seen. I’ll have to look when I get home, I can’t remember the name of what I take now.
[l7qjiex] (score 1, diepte 1 OP) Allo did not really work for me. I use Indomethacin when I feel an attack, but this one is no match
[l7txxgg] (score 1, diepte 4) You prob weren't taking enough.  Or you need to try Uloric or some of the other options.  You need to see a rheumatologist who knows what they're talking about.  Should be able to get them about fully under control.
[l7qkol2] (score 1, diepte 0) I agree. Allo takes a while to work but it is a real solution for most people. Side-affects are usually manageable. See with your doctor if you could give it another go. Best wishes.
[l7r2asd] (score 1, diepte 1) Be weary of icing. I would suggest alternating between ice and warm every 30 minutes or so. I found that helped alleviate the swelling.
[l7qrv7f] (score 1, diepte 0) hows your diet and overall health though?
[l7ttkyx] (score 1, diepte 2) How long did it take prednisone to work for you? I have a flare in both feet on the top of the foot / ankle and since I’m pregnant I can only go on 5mg of it . It has definitely Reduced the pain and I can finally sleep at night but I still can’t really walk on it . Went to a podiatrist and it was a waste he gave me foot inserts to help with the pain but even walking to the bathroom is a challenge
[l8dbnw9] (score 1, diepte 1) I only had two flares so far and about 2 years apart. Second time I had a whole bottle of wine and likely the cause. Heavy hangover and puke and dehydration. I was thinking, if I don’t drink like so I should be safe.

Do you reckon allo is the way? I’m already on cholesterol meds so reluctant go on another pill.
[l8df00u] (score 1, diepte 2) go talk to a rhe.
[l7rprdw] (score 1, diepte 0) Get onto allo after the flair
Gout is cumulative and joints will get worse and worse
[l7rxez5] (score 1, diepte 0) Until you lower your uric acid levels, nothing is going to fix the problems long term.  See a doctor, get on a proper treatment program that addresses your uric acid, not just taking Indomethacin to address the pain.
[l7ryrw0] (score 1, diepte 0) I'm so sorry . Its horrible.  I've been there.
[l7s2bao] (score 1, diepte 0) 300 mg daily of Allopurinol for the rest of your life. I thought I was immune, after 5 years of taking allo, I thought I was immune, active, eating healthy and got lazy. Here I am on my vacation in Mexico with a big toe flair up, vaca essentially ruined. Good news is you can get Allo over the counter for $5 for 20 300mg tabs!
[l7t9v8e] (score 1, diepte 0) You poor individual. I hope it goes away soon.
[l7ttbcy] (score 1, diepte 0) I’m currently going through this and it’s been 3 weeks and only one foot is still swollen / hard to walk on . 

I’d see if you can get on prednisone that really helped me sleep at night due to the pain . Also maybe a steroid shot .
[l7v0eyi] (score 1, diepte 0) I thought I had gout in the top of my left foot; I went to to my rheumatologist; he ran blood tests and x-rays; not gout.  The pain in my foot was caused by the peroneal nerve being damaged.  This same nerve runs down the leg to the foot.  With the gout in your knees it could possibly be putting pressure on this nerve causing pain in your feet.  Also when the pain is greater in my left foot then my right foot will mirror the pain.
[l7wupcf] (score 1, diepte 0) Urgent care for a shot in the butt of steroids then a script for prednisone. That’s what I’ve done for those really bad ones
[l80qh52] (score 1, diepte 0) Dude, I've had the same issues. Found out I have pseudogout due to taking vitamin D with no magnesium or K2... definitely recommend getting checked for pseudogout cause it's usually caused by mineral deficiency or hormones and can move around like a mofo.
[l877ztj] (score 1, diepte 0) I use colchicine for flare up (not a long term med like allopurinol) and go on a vegetarian/Mediterranean diet. 

Had a pretty bad flare up a couple days ago! Stress and beer are the main contributing factors for me. I'm in my mid 30s and very active so seems my genes for managing uric acid is sub par!

Hang in there!!!
[o6z0pei] (score 1, diepte 2) How long did it take for you to get over it? Did you take any meds for it? Going on 3 months with one now.
[o8co2v6] (score 1, diepte 3 OP) I would definitely go try a shot from the doctor
[o6zjtou] (score 1, diepte 2 OP) Fubuxostat
[l7rivtz] (score -1, diepte 0) Try ordering natures craft Uric Acid Formula on amazon. It helped me with the pain and inflammation right away. Help flush the uric acid with drinking tons of water! 2 capsules every 4 hrs for 24-48 hrs. Then drink advised amount after that once you feel better for maintainance. It really helps with the diet while you flush/regulate your uric acid during an attack.
[l7qlmlm] (score -2, diepte 0) That’s awful. Sounds like the worst flare I ever had. One knee and ankle flare for a month, I was using a cane. Then the other knee and foot kicked in. I was bed ridden for another month. Had to crawl to the bathroom.  

It sounds weird and I don’t remember why I tried it but I ate raw garlic and that turned things around quickly. Now I think it has something to do with my gut biome being out of whack from years of antibiotics and NSAIDS. I ate four cloves of raw garlic for two days and was out of bed on the third day. I backed off to two a day then one a day over two weeks. By the the flare was completely gone.

The garlic thing is completely anecdotal. I had a lot of health issues hence the antibiotics and pain killers.  I would definitely recommend cutting out sugar as much as possible and super hydrating. When the full body pain was that bad the only thing that gave me relief was taking as hot of a bath as I could stand.  It numbed the pain.

