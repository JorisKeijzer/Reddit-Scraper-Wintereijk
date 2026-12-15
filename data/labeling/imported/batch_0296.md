# Label-batch batch_0296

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
Schrijf het resultaat naar `batch_0296.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1ep46vo, 10qljbg, 1jy6h2n, j4s1gy, 1uuz4i1).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ep46vo ===
SUBREDDIT: r/WorkBoots
DATUM: 2024-08-10  SCORE: 4  REACTIES: 40
TITEL: Am I screwed with buying moc toes? 
POST (source_id=post):
I really want a pair of moc toes however the design of them seems to not get along with my foot.   I’ve tried 2 pairs of thorogoods now and on each pair I get bad pain right at the spot circled , only on my left foot for whatever reason. It seems to be that where the laces are when tightened puts too much pressure on the area.  

I’m wondering if maybe red wings have a different design ? Or If I need to get a wider size ?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lhhzfyd] (score 7, diepte 0) This isn't a problem with moc toes. How long have you worn them for? Are they broken in?
[lhhzn5o] (score 4, diepte 1 OP) The first pair I wore for a few weeks, the 2nd pair I bought already used off eBay.
[lhiakri] (score 4, diepte 1 OP) Or maybe even skip that section all together ?
[lhi1drw] (score 3, diepte 2) How does the tongue look? I had a pair which broke in with a fold at that point-- took some effort to correct.
[lhi299m] (score 3, diepte 0) Looser lacing
[lhkkafc] (score 3, diepte 0) https://preview.redd.it/7muwkek0l0id1.jpeg?width=1204&format=pjpg&auto=webp&s=66571e0771a03fc5db87b9ff9e75844b78200119

No bullshit, I got these a few weeks ago and had pain in the same spot as you, and only on my left foot as well. I just conditioned them real good with bick, and only wore them for half days until the insides stretched enough that the pain stopped. It sucked for a while but now they're dummy comfortable.
[lhi3tw3] (score 2, diepte 6) Tongue guard, or false tongue.
[lhi0v70] (score 2, diepte 0) I had the same issue with pain on the tops of my feet, have you been making sure the tongue doesn't bunch up? Mine got wet while working and it seemed to conform a little better afterwards
[lhi1epj] (score 2, diepte 1 OP) Honestly didn’t think to even look at the tongue.   It makes that much of an issue?
[lhj5j65] (score 2, diepte 2) Thats what i did for a similar issue, although mine was higher up. Idk the name of it but if you go straight through the holes where you circled instead of crossing like normal, it relieves the pressure a bunch.

Definitely worth a try before buying new boots because its literally free lol.
[lhkcrbd] (score 2, diepte 3 OP) Looks like it’s called “single verticals”
[lhihbo7] (score 2, diepte 1 OP) Mine seems to be the opposite , I can’t tighten them one bit or the circled area digs into my foot.
[lhjfirt] (score 2, diepte 0) Usually right there at the gussetting I have to break in some pain on boots
[lhjisdc] (score 2, diepte 0) Center the tongue on the top of your foot and make sure the leather isn’t balled up to one side.
[lhld6se] (score 2, diepte 0) No, that’s a Thorogood issue, I returned 3 pairs, all deemed defective. There’s a ball of stitching in there that destroys your foot. On the third replacement pair, I finally got refunded and bought some Redwing 875s. Also, Carolina Ferric CA7516/7015 are basically identical boots without the stitching/pain issue. I had someone who worked at Midwest boots tell me this a known Thorogood issue, something about how they use a certain stitch method.
[lhqabca] (score 2, diepte 0) Try out Danner Bull Run's, they're by far the most comfortable "out of the box" for me and I have a crazy tall instep so I run into similar issues as you're explaining here pretty regularly.
[lhzvhnq] (score 2, diepte 0) I have the same issue. My left foot is killing me! I've always bought wellington style thorogoods, and these are my first moc toe boots. I wore them a little over a week and then gave up. Made for a very long, tough day. I need to let my foot heal, and then I'll give it another try
[lhi208h] (score 1, diepte 4) The tongue on those boots tends to bunch up at exactly that place, in my experience. Brand new or otherwise. Try holding the tongue down flat at that point as you lace it up, with minimal wrinkles. You may also want to try a kiltie
[lhi3ijw] (score 1, diepte 5 OP) What the heck is a kiltie?
[lhi3xm3] (score 1, diepte 7 OP) I’ll look into them thank you!
[lhi18sf] (score 1, diepte 2) How would that be related to the moc toe stitch? It ends well before that point. The entire point of the moc toe is to widen the toe box for a given height by making it boxier. Thorogood just uses a narrow last. Besides, the width wouldn't be causing issues at the top of the foot along the eyelets.
[lhi4wxy] (score 1, diepte 3 OP) It seems to be it’s an issue with how the laces lay on my foot? I have red wings king toes and I don’t have the issue with those at all I can tighten them as much as I want.
[lhkidxx] (score 1, diepte 4) try running the laces down through the eyelets rather than up through them.  This can change the way they feel dramatically on some boots.  It also helps prevent the laces from loosening.
[lhi1bpa] (score 1, diepte 2 OP) Yeah not sure how it’s not a problem if I’ve literally had the problem … lol.  My king toes I have no issues.
[lhiaoyg] (score 1, diepte 1 OP) What makes them bad? I’m certainly not stuck to only them, I’m just wondering if it’s a them problem or a problem with the whole design of moc toes just not agreeing with my feet.
[lhie8je] (score 1, diepte 3 OP) Appreciate your input ! I think I may take a trip to my local red wings store and see if I have any luck with their mocs fitting better.  My feet are pretty picky when it comes to sneakers so makes sense they’re the same with boots.  I have a pair of red wings king toes I’ve had for the last 4 years and they’ve been amazing , super comfortable
[lhipz0y] (score 1, diepte 4) I would try 877's. heavy duty leather. I am sure you know that with all heavy leather it takes time to break in. You might also look at Danner's. not a huge fan of danners either but they do last.
[lhiep2o] (score 1, diepte 3) If you like them and they fit well with the biting being the only issue, you can try a ton of things to fix the problem. Hot water spot treatment rub the area with your thumb and cause some heat. alcohol and water works too. Make sure the tongue is fit right. There are as many ways to fix as there are to oppinions
[lhk3p7r] (score 1, diepte 1) So what's your #1 boot? I have a pair of Red Wings I've rocked for 2 years & was looking at Thorogoods for a 2nd pair to rotate
[lhlrs3p] (score 1, diepte 2) Right now it's a close tie between my Nick's and White's with me Redwings a close second. If you like your Thorogoods, get a second pair. No harm there if the work for you.
[lhigsau] (score 1, diepte 0) I had similar pain from thorogoods, but it was because they were too loose- my foot was moving around in em a little and lifting the boot was causing top of the foot pain and shin splints
[lhj1djh] (score 1, diepte 0) Most likely not anything to do with a moc toe stitch, especially considering Thorogood isn’t a real moc, it’s just an aesthetic stitch. 

You’d benefit from an instep stretcher and making sure that your tongue is folded correctly through the length of it. Also, look into different methods of lacing your boot, there and many different theories on different ways to lace.
[lhjdc6z] (score 1, diepte 0) The leather is thin on the tongue. You most likely have a high instep causing pressure points. The leather on the tongue of the thorogoods is incredibly thinner than the body of the boot. It’s why it wrinkles there so much during break in. Usually softens up alright like most boots when it settles. If you want to stick with them get a kiltie to add some extra protection. It’s also just a good idea since it can help preserve the tongue of boot. 

If you like the moc, and don’t need a safety toe, get the whites Perry. Thicker leather and tougher leather, mild break in. You’ll get uncomfortable bunching in the tongue for two weeks no matter what and digging of the eyelets. If you are used to sneakers it will feel super weird for a while till they give. Hell, I broke in my 10 in. 7.5-8oz leather fire boots and had instep pain. I don’t feel anything now, leather just has to give, or you get used to wearing leather boots with metal eyelets. If you go the redwing route I have heard incredible reviews of the supersole 2.0.
[lhlqvpf] (score 1, diepte 0) Thorogoods always felt weird on my foot.
[lhm7c50] (score 1, diepte 0) Get White's Perry. They cost a little more,but are roomy, and better made! You will be very satisfied.
[lhrbstq] (score 1, diepte 0) Have your tried like Ossining the laces . Maybe a wide size?
[lhtsaq1] (score 1, diepte 0) Strange. I have quite high arches but haven’t had this issue with mine. Is the tongue folded up weird?
[lhzwwn8] (score 1, diepte 1 OP) I think I’m gonna try gap lacing and see if that helps.  Gonna go to the store in the next day or two and try some on with that method
[li3iwae] (score 1, diepte 0) I had the same problem with Thoroughgood, try Carolinas moc toe, that worked for me
[lhi2c36] (score 0, diepte 2) For me it did, but its as simple as flattening it out and possibly adjusting it as you work the laces up. Thorogoods have been the most comfortable shoe of any kind I've worn before but the wear in process will have its aches and pains
[lhi7gb8] (score 0, diepte 0) Stop buying Thorogoods. They are the Kmart of work boots with even Carolinas being better. If your having a ton of trouble go to a boot store and have them help you fit. If you like Thorrogood, you cab do two things. 1) don't do up that set of laces where it's biting. 2) you can treat the area with a hot wash cloth/rag with water at the temp you can hardly stand it and let it dry. keep doing it until the boot or your foot give in.
[lhi1qw0] (score -1, diepte 3 OP) Honestly it’s the same issue right from the store also so I’m not sure if it’s the tongue. I just stopped at my local store and tried them on to see if things had changed, nope as soon as I lace them up reasonably tight I get pain there.
[lhi0q2q] (score -1, diepte 1) Huh? This is a known problem with Moc Toes, especially Thorogood’s. They’re extremely narrow, even in wide sizes.
[lhidpnk] (score -1, diepte 2) I am a bit of a boot snob with some custom made. I am also a boot whore and I have a bunch. I do also buy a lot of decent boots that didn't cost a ton. Now with all that being said, I have some moc toes that cost me 60 bucks and they fit the same on both sides and are as comfortable as my White's or Redwings. I tried hard to like Thorogoods going back to the dealer several times to get a good fit. They never fit right and the dealer said it was my feet being different size. Neve that that before. My Thorogoods didn't wear well either, I was out of them by the 9 month mark. Seems let go and leather ripped in places it shouldn't have. 

Honestly I know guys who like them but they always seem to be buying a new pair at least once a year. I buy Redwings and get about 3 to 4 years out of them. I also always get a great fit out of Redwings.

=== THREAD 10qljbg ===
SUBREDDIT: r/pharmacy
DATUM: 2023-02-01  SCORE: 10  REACTIES: 40
TITEL: Work shoes
POST (source_id=post):
I'm just wondering what shoes do you guys wear at work? I need some suggestions since I feet and legs start to hurt so bad after work. Tried compression socks but they don't really help.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j6qsga3] (score 13, diepte 0) Started off with random sneakers than moved to ultraboosts, then moved to hoka one one bondi based on an acquaintance's recommendation. I have stayed with the hoka since and noticed for myself that most of my feet pain are not as bad as they used to be.

Now if I can get rid of some of my weight to alleviate the knee pain I would be golden
[j6qsn3n] (score 11, diepte 0) I’ve been good with Adidas Ultraboosts
[j6svti6] (score 11, diepte 1) In defense of OP, things change in the shoe world all the time... Sometimes it's helpful to ask an old question again and possibly get a new answer.
[j6up9u7] (score 10, diepte 1) Have you heard of ozempic? /S
[j6qu9te] (score 10, diepte 0) Hoka…hands down most comfortable shoe I’ve ever worn. Very expensive, but you get what you pay for sometimes…
[j6qr9hd] (score 9, diepte 0) Brooks!
[j6qvhjz] (score 9, diepte 0) Dansco clogs.
[j6rph0c] (score 7, diepte 1) I thought these were now the Official Sneakers for Retail Pharmacy 😂
[j6uujq3] (score 6, diepte 2) Well sh** is that the new miracle drug to fix everything wrong with my life? /s
[j6qsg0p] (score 5, diepte 0) Skechers 🙏
[j6qtrkx] (score 4, diepte 0) Ultraboost 22s!
[j6uw55j] (score 3, diepte 3) Everything but your depression
[j6rsiyh] (score 3, diepte 0) Jordans
[j6sdhhr] (score 3, diepte 0) Hoka Bondi 8s!
[j6udvsi] (score 2, diepte 1) This is the way
[j6rianu] (score 2, diepte 0) Vionic
[j6v0uyi] (score 2, diepte 1) I’m always rocking 1s to work
[j6tbf45] (score 2, diepte 0) I wouldn’t survive without my On Clouds!
[j6ti84k] (score 2, diepte 0) I use Hoka’s with some insoles. Definitely the only ones that don’t cause my back to hurt.
[j6up8ob] (score 2, diepte 0) Brooks Ghosts are my go to now. I have two pairs for work that I alternate.
[j6v8522] (score 2, diepte 0) Custom orthotics
[j6vdbar] (score 2, diepte 0) I wear the crocs professional line. I have some surgery induced nerve damage in my foot, and these are the only shoes that never aggravate it. Plus I’ve been able to stand/run around the hospital all day with little to no pain
[j6yo93z] (score 2, diepte 0) Pair of louboutin red bottom
[j75m5s5] (score 2, diepte 0) I have a brachial plexus injury and it can get so bad I lose part of the ability to walk. lets just say I really should not be working in a pharmacy.

I've tried many shoes the past few years and the klogs mission clogs have been a god send and My body has stopped screaming at work. Plus I regained feeling in the finger tips of my right hand since getting them. It's nice.

I also don't have to use 2-4 salon pas patches every day and my nsaid intake has dropped to almost nothing.

The low heel drop is way better for drive and the other counters. Annnd the insoles are replaceable which means the shoes last longer and I can switch the insoles out when they get too worn.

Obviously they're stupid comfortable too. Oh and they come in an actual wide,  I'd suggest a size down for women's. I generally wear a 39(8.5)w and the 38 fits well. 

Someone mentioned knee pain, my right knee doesn't bother me anymore but my left one does due to an injury from a few months ago. But my left is better in these even after a mile at a brisk pace.
[j6tn83j] (score 1, diepte 1) The only shoes that have done anything for my lower back and hip pain! It was excruciating standing at a hood for hours a day. They last too. I’ve had the same pair for almost 3 years now. I got a black leather pair and have just been using a shoe shine kit on the scuffs.
[j6rc1rp] (score 1, diepte 0) On Cloud ... best kicks ever
[j6svj24] (score 1, diepte 0) Hoka! I keep a pair of hoka sneakers and a pair of platform crocs. I normally trade them off at lunch. Having a switch off makes my feet really happy.
[j6t9lbo] (score 1, diepte 0) Cloves!!! Made for healthcare. I swear by them.
[j6twwy6] (score 1, diepte 0) The Altra Torin Luxe are remarkably comfortable. They have lots of space for when your feet swell.
[j6u0wmq] (score 1, diepte 0) A rotation of Kizik, Adidas Ultraboost, Adidas NMD,
[j6uplg7] (score 1, diepte 0) Hoka bondis 90% of the time. Sometimes Fitflop sneakers.
[j6vg7x0] (score 1, diepte 0) Munro America.  Custom orthotic will fit inside these. Many widths. Winter boots sealed against water. All bottoms latex, absorbs shock.  I have high arches. These allow my feet to rarely hurt. Flat footed peeps don’t stand well for long.
[j6vihx4] (score 1, diepte 0) I use a combo of acis and compression socks
[j6vx9kv] (score 1, diepte 0) Hoka Bondi
[j6wnox9] (score 1, diepte 0) I wear sketchers... but the 100% best answer is to loose weight. I've found that his helped me the most. I'm 5"10 and weighed 210 lbs, then lost 25 lbs over 3-4 months.... my knees feel better, my legs stopped hurting, and I don't wear compression socks anymore. I also learned that walking around back and forth in the pharmacy is better than standing in one spot.
[j6zh2zi] (score 1, diepte 0) Hokas are amazing, but find them in a store where you can try them on. 

The bondi get thrown around a lot, but they didn't feel great for me. I wear the cliftons and may never be able to settle for a lesser shoe again.
[j747k6g] (score 1, diepte 0) New balance FuelCell collection
[j6s0vsj] (score -2, diepte 0) Search function. This has been asked a hundred times minimum.

=== THREAD 1jy6h2n ===
SUBREDDIT: r/physicaltherapy
DATUM: 2025-04-13  SCORE: 0  REACTIES: 40
TITEL: Plantar fasciitis info
POST (source_id=post):
Tell me everything you know about plantar fasciitis ready go 🎤

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mmvy4sq] (score 13, diepte 0) Excuse me ☝️ If you are not a licensed PT, PTA, stufent counterpart or other healthcare professional Please Do Not Post Here!!
[mmvyrnd] (score 9, diepte 2) Did you stalk my profile and follow me to another sub?! Bro what the flip
[mmvznzz] (score 7, diepte 2) Your request said “tell me everything you know about plantar fasciitis.”

You didn’t specifically ask for treatment ideas. 

Treatment is going to be based on eval findings. So u have questions:

Is this acute inflammatory plantar fasciitis or a chronic condition? Do they have pes planus or pes cavus? What’s great toe extension ROM? What’s ankle ROM? Subtalar mobility? Is the pain in mid-portion of plantar fascia or at insertion on heel? What shoes do they wear? What’s their job and lifestyle/hobbies? 

So many things factor into how I will approach this dx
[mmw814p] (score 5, diepte 6) Then I would proceed with the objective portion or my evaluation, which would include foot/ankle posture, gait assessment, ROM of the great toe and ankle, strength of the foot/ankle, etc. 

So my advice would be you need to go see a Physical Therapist for an evaluation.
[mmvy13x] (score 4, diepte 0) Plantar fasciitis as a diagnosis is just like sciatica. A placeholder term used to describe pain in a region, for this case it’s in the bottom of one’s foot. There are many causes of plantar foot pain. 

That being said, as another redditor mentioned. We are treating it incorrectly
[mmvwdv2] (score 3, diepte 0) We've been treating it wrong
[mmwg8fh] (score 3, diepte 2) The thought process that we have to calm down inflammation. If the big toe is touching (adducted) the second toe, it cuts off the blood supply to the plantar fascia. So the tissue becomes necrotic, not inflammed. 

Of course with anything, it depends on exactly what's going on. I find toe spacers to be incredibly beneficial. Restores blood flow to the fascia. Getting the patient in shoes with a wider toe box will help too.
[mmw9iz2] (score 3, diepte 1) I’m pro discussion of treatment/assessment/prognosis: I’d suggest CPGs, research articles, CEU overviews vs general disorder discussions.
[mmvwu9u] (score 2, diepte 1 OP) Keep going
[mmw0nbe] (score 2, diepte 2) It's not an inflammatory condition. It's necrosis. 

I wrote a blog about it:
https://dynamicnaples.com/blog/2024/4/8/an-update-on-plantar-fasciitis
[mmwfpqw] (score 2, diepte 7) I agree with this, OP. We all know you're fishing for ideas on how to fix this "hypothetical" situation, however you really need to see a PT and have a formal evaluation and treatment plan for your specific type of plantar foot pain.
[mmvyw81] (score 2, diepte 0) windlass test is the only test that can rule in PF im pretty sure
[mmvvp2i] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[mmvxj70] (score 1, diepte 1 OP) Not soliciting you dunces
[mmwbipu] (score 1, diepte 3) Hm! Sorta cool. Nice!
[mmwe5fb] (score 1, diepte 4) Thanks
[mmvyaay] (score 1, diepte 1 OP) Some days the intentional Achilles, the next medial anterior section of calcaneus .., what’s the big idea?

Boot? 
Crutch?
Towel?
Alphabets?
[mmwlkkl] (score 1, diepte 3) Thanks! Toe spacers are dope
[mmwmddf] (score 1, diepte 4) Agreed. I like the brand correct toes. They're a bit more expensive but nice and firm.
[mmw2yko] (score 1, diepte 4) That’s a start for a subjective in this hypothetical situation. I would then proceed to ask more questions about the behavior of the pain.
[mmw3m8s] (score 1, diepte 5 OP) Dull ouchies when walking. Can’t really move w any shin angle besides straight up and down. Wasn’t that bad for 2 weeks then got worse
[mmvzsm9] (score 1, diepte 2) but what do we do anyway, treat the deficits and strengthen no?
[mmw266m] (score 1, diepte 4) fibular, talocrural, navicular, cuneiform, first ray, great toe mobility and their associated soft tissue, motor control, strength. assuming it truly is PF..
[mmw8q4p] (score 1, diepte 0) Figuring out why that area of the foot is getting overloaded and pissed in the first place is a good place to start.

Years of compensatory strategies, midfoot instability, previous injuries to ankle, knee, hip, etc. The history and movement patterns typically tell a bigger story than zeroing in on one specific area.
[mmwddra] (score 1, diepte 1 OP) Tore that calf muscle before. Hamstring biopsy as well. Thoughts?
[mmwcr8q] (score 1, diepte 0) Want to know everything that is supported by evidence? Here ya go! 


https://www.jospt.org/doi/epdf/10.2519/jospt.2023.0303
[mn5h3kj] (score 1, diepte 2) Exhausting
[mmwdbs6] (score 1, diepte 0) There are a lot of treatment approaches. One thing we know is that anatomically, there are fibers from the Achilles (Calcaneal) tendon that are connected to fibers from the Plantar Fascia as they run across the posteior and plantar surfaces of the Calcaneus, so it makes sense that if the gastroc-soleus complex and by extension, the Achilles tendon, are "tight" and in a shortened position, that stretching out those fibers allow better mobility of the Calcaneus and therefore less tightness across the plantar fascia, decreased tearing of the plantar fascia with initial weightbearing, reduced inflammation, and improved healing.
[mmwdmzq] (score 1, diepte 1 OP) 🤝
[mmx3ods] (score 1, diepte 0) No soliciting or providing physiotherapeutic/medical advice.

If you believe your post is permitted, please check the sidebar or see the below for clarification and message mod mail explaining your situation.

No soliciting or providing physiotherapeutic/medical advice. - No requesting or providing diagnoses, differential diagnoses or pathologies.

No requesting or providing specific interventions or treatment strategies. 

PTs, PTAs, SPTs & SPTAs are allowed to ask for the above in consults provided they have provided enough objective & subjective assessment information in addition to being believed they are indeed qualified or student therapists by the mods.

If you're suspected of not being so - posts will be locked and you will be asked to verify.
[mmvylk3] (score 0, diepte 1) There are a variety of treatments from stretching, ice, splints/boots, to shockwave therapy, drugs, and injections… which treatment methods are wrong to you?
[mmw03vz] (score -1, diepte 3 OP) You’re one of the good ones. I hope you live long enough to see the revolutionary technology of Google Tastes ™
[mmw0ow4] (score -1, diepte 3 OP) So I think the main issue in this hypothetical situation is Nike flex minimal drop shoes. The hypothetical wearer was playing basketball against fifth graders in them and all the sudden got a little hobbly. Pain rarely hypothetical revealed in the foot, mostly in the intentional Achilles. Now it’s hypothetically dull in the foot, not so bad in the Achilles. Mobility is hypothetically pretty fine. Threw a heel cup into some big cushioned new balance fuel cells, best I could hypothetically do. Trying to hypothetically rest a week or two
[mmvzn7u] (score -1, diepte 1 OP) Good info
[mmwd6m5] (score -5, diepte 1 OP) Wanna give me a concise lil summary n I’ll dive in at another time?
[mmw0skp] (score -6, diepte 3 OP) Yeah in a non medical advice way what comes to mind on those topics?
[mmvz7p2] (score -6, diepte 0 OP) I need all my real PT heads to arrow up here we’re taking over this community French Revolution style no more career advice no more thoughts on the profession. We’re diving into plantar fasciitis (not seeking medical advice) cause it’s what the people want. Viva!
[mmvymp5] (score -9, diepte 1 OP) Mmmmm talk treatment it’s not medical advice everybody be chill
[mmvzi0s] (score -10, diepte 3 OP) Yeah I didn’t like your tone on r/magictricksexposed I won’t rest until every side walk is we’d sacked and ever plantar fascia’s attached brain is educated on its function(no medical advice tho)
[mmvyhso] (score -12, diepte 1 OP) Boy if you don’t go post an unboxing video of a weed wacker

=== THREAD j4s1gy ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2020-10-04  SCORE: 48  REACTIES: 40
TITEL: I know it's not the most impressive here, but I worked 12 hours today. I got a "break" for an hour to go home, but my parents had me do chores that I couldn't do sitting down. My feet hurt
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g7lunax] (score 16, diepte 0) Get you some good shoes
[g7ncuhq] (score 16, diepte 2) Yeah don't spend $130 for shoes that aren't nonslip for the workplace.
[g7m6td2] (score 12, diepte 0) Panera Bread? Holy cow man, I hope where you work is better than where I worked at 16. They had me pulling this shit while I was balancing online school. I’d sleep under the baker’a table on my 30 minute breaks (this was the only LEGAL thing they did when I was working there) because back then, we only had nightly bakers. I worked my ass off a whole year. Picked up every shift. Worked 40-50 hour weeks. They only gave me a five cent raise the whole time. FUCK Panera Bread and their microwaved Mac and cheese.

But also, proud of you friend. Keep working your butt off, but please make sure you’re getting paid fairly.
[g7mypz4] (score 10, diepte 0) 12 hours is a long shift for someone who still gets chores. Keep up the good and start saving money early
[g7lvld5] (score 8, diepte 2) Those inserts that you step on the pad and it tells you what number you are,  werk pretty decently in a pinch, 50 bucks but I used em for a year and they helped a lot until I found. The shies that work for me. . .everyone has different feet and the way they stand and walk. . So it might take a while to find something that works well for you. . Took me 20 years to find that my feet like the Birkenstock Profi's
[g7luvqw] (score 7, diepte 1 OP) I was told to invest in some crocs. My mom wanted to get me some $130 tennis shoes, but I cant wear them becuase they have the incorrect tread
[g7mhw7u] (score 5, diepte 0) Invest in good shoes, don't be polite when trying them on either, rack all of thrm bitches on until you find the one that fits your foot and fuck off if unsatisfied.

Get you a tennis ball to massage your feet after a shift. It's like a dildo but better
[g7p9l4p] (score 5, diepte 1 OP) Dildo?
[g7oaiko] (score 5, diepte 1 OP) It was technically split by 90 minutes. I kept working because I was in the weeds and left with 60 minutes. Looking back I should have just taken a nap in my car
[g7obki3] (score 4, diepte 1 OP) Most I've ever worked in a week was 35 hours, the whole 7 days that week. And that raise thing concerns me. Last quarter review in july they weren't giving out raises because "covid was hurting our sales" (that was from national office, our restaraunt specifically was doing great) so next review I have I'm going to try and argue for one. But I started on dish and I'm working my way up and using quizlet to familiarize myself with everything that gets made.
[g7oavn3] (score 4, diepte 1 OP) I expected the house to be empty so I could take a nap but it wasnt
[g7m6ygw] (score 3, diepte 0) I got my start at panera, after a year they started letting me work 50-60 hrs a week. Made the pay worth it haha. Hope your management is decent! I picked up some brahma kitchen shoes a while ago and there the comfiest shoes I've ever gotten. There at Walmart too
[g7m9h11] (score 3, diepte 0) Shouldnt even have went home LoL
[g7owcao] (score 3, diepte 0) Your parents are Trash
[g7ptjy7] (score 3, diepte 4) That's just going to degrade your mental health to the point of exhaustion. You need to stand up to her, she'll only get worse.
[g7tqbci] (score 3, diepte 0) Panera was the only job I've ever been fired from. I got in at 5 a.m. to open. At 6 on the dot an older gentleman came in and was clearly already having a bad day. So he orders a toasted bagel with cream cheese. So I toast the bagel and grab the cream cheese and give it to him on a plate with a knife. He gives me a shitty look, shoves the plate back to me and says "I want YOU to put the cream cheese on my bagel!". So I politely responded "yeah, I'm not your fucking wife" and walked away. Corporate drove up that day to fire me haha
[g7nso71] (score 2, diepte 2) Google dansko slip resistant shoes, thank me later.
[g7p53rf] (score 2, diepte 2) That's how it usually goes,  my gm told me not to look at wrong in higher end restaurants because  she said I could barely keep up there. I think she just wanted to keep an orange hat on at $9:50 tbh. What are your plans mate?
[g7p5e42] (score 2, diepte 4) The shift leaders used to wear orange hats at my store
[g7o3zu2] (score 2, diepte 0) just put my 2 weeks in at Panera!
[g7o9y7q] (score 2, diepte 1 OP) What finally convinced you to leave?
[g7otvco] (score 2, diepte 2) didn’t give me a raise after they promised they would and there is a lot of drama there
[g7p9tby] (score 2, diepte 3 OP) I feel you, havent gotten a raise in 4 months. If you just turned in your notice, national office gave the excuse to not give any raises out last pay period because "covid is hurting our sales" which is a load of horse shit
[g7pfm7i] (score 2, diepte 2) No, I'm sorry, a kitchen is hard fucking work, if you're working your ass off for 12 hours and your parents expect you to do chores on your break, that's shitty. You tell them to shove it up their ass (politely) and relax so you can return to work refreshed and alert. 
As a former head chef if I knew one of my staff was being forced to work during their break by their shitty family I'd be calling them up and having a few works that would get incredibly louder and vulgar until they got the message.
[g7qm4nn] (score 2, diepte 0) You may have some luck at shoes for crews finding a pair of non slips that are comfortable to you. Be aware though a lot of their items have a less than stellar reputation for build quality. Like they'll fall apart withing a few months if not a few heavy weeks. I had good luck with Mozo in the past.
[g7rouqy] (score 2, diepte 0) I did my first KP shift ever on Saturday and it was 12 hours! The fucking crocs hurt my back as well so I spent the last few hours in agony!
[g7tqfm7] (score 2, diepte 1 OP) If you gotta go go with a bang
[g7nxcwl] (score 1, diepte 2) Danceskos
[g7tqvxr] (score 1, diepte 2) You really don't need to spend that much on work shoes, crocs are a solid choice
[g7oaspr] (score 1, diepte 1 OP) Most I've worked is 60 hours in 2 weeks. But back then I only worked afternoons and nights. Management has 4 managers. 2 are great and 2 are are shit. Ironically the 2 shit managers are the higher up ones..
[g7p575d] (score 1, diepte 3 OP) Wym orange hat
[g7p6mlh] (score 1, diepte 5 OP) Ours just wear a nicer nametag
[g7rm2du] (score 1, diepte 6) Maybe they changed it since, I  haven't been inside a panera since 2016
[g7qoqdi] (score 1, diepte 2) It massages out pain in other ways. Also helps with prep on busy nights... 😊

Why's sous ordered so many cucumbers... Wtf's she doin with them?
[g7p9fhq] (score 1, diepte 1 OP) They're parents. Like with everything, theres a certain amount of shit you'll have to tolerate
[g7pgadn] (score 1, diepte 3 OP) Cool. I understand where you're coming from, but I swear shes a psychopath. I've found the best way to deal with it is to shut up and take it
[g7q3k89] (score 1, diepte 5 OP) There will be a right time to do that, for now I'll just keep my mouth shut
[g7p0yk4] (score 1, diepte 0) what the fuck is a break?
[g7rs3yq] (score 1, diepte 0) Keep grindin kid
[g7qv6j2] (score 0, diepte 0) My feet hurt? Better get an office job bud. No sympathy here

=== THREAD 1uuz4i1 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-07-13  SCORE: 187  REACTIES: 40
TITEL: Warning about Shoe For Crews. If you don't know, the quality has gone to crap after bankruptcy.
POST (source_id=post):
To Whom It May Concern,  

TL;DR at the top - Shoe For Crews declared bankruptcy in 2024. As of 2025 they were under entirely new management. Their shoes are garbage that fall apart immediately now. Like, shoes that used to last me 18mos are falling apart in 6mos now. The change is so drastic while prices continue to rise that after 13yrs of being a loyal customer who constantly recommended these shoes to colleagues, I refuse to ever give them money again. 

Longer version - Since 2013 I have only ever worn the Senator model from Shoes for Crews. Was one of the only non-slip shoes I could find that actually just looked like a normal dress shoe and I could polish & wear even outside of work. I'd say ever pair last me on average 1.5yrs. A couple pairs broke, like the sole or leather cracking at that point, but usually it was just that I wore them so much the tread was worn down and they weren't non-slip at all anymore.  

Yes, sometimes i received pairs with obvious blemishes & needed to send back for replacements, but I'm talking about working 5 days a week in Manhattan, walking 10min each way to the subway and being a waiter in a 300-800 cover/night place. Probably 75,000+ steps each week and getting 18mos.  

In spring 2025 I bought a new pair before starting a new job. By September the soles had split & the leather was starting to tear at the broken edges (just behind the ball of the foot). I had moved and now drove a manual transmission car, so I thought it was my fault. In October I ordered a new pair & diligently took care of them - I have a separate pair of slip-on driving shoes I use for my commute so I literally only wear my work shoes while working. And I had my hours drastically cut. Like half as many weekly steps in these shoes at most.  

Still, by the end of April the new shoes had split soles in the same place. I was annoyed but am not in a position to replace ~$80 shoes on a whim so I wore them a couple more weeks until the broken soles were causing a lot of foot pain. I contacted Shoes For Crews explaining. They wanted 5 pictures. I sent them all. Over a week after first reaching out they sent me that they'd looked at everything and my shoes were purchased 7mos ago and the warranty is only 6mos so best they could do was a 30% discount code that would only work for a 5-day window of time. Starting a week after I received that email.  

So I could get a 5% better discount than what i could find by just googling coupon codes, but would have to wait another week to place the order, and apparently the shoes both catastrophically failing after 6.5mos means nothing against their 6mo warranty.  

Nothing I can find has been publicly disclosed about them changing factories or materials suppliers or anything like that. But the bankruptcy buyout & total change of management gives me no doubt that kind of thing is exactly what happened as the new owners try to recoup their costs. I had bought a pair in early 2023 that were in OK shape in early 2025 but I simply wanted fresh new shoes for the best impression at the new job & that was the first pair I had that ever just fell apart. The timing lines up perfectly with the 2024 bankruptcy filing & 2025 management change.  

Buyer beware. I wouldn't trust anything sold by Shoes For Crews unless they cut prices massively since their crap lasts maybe 1/3 as long now. 
I have put certainly over 1,000,000 steps on Shoes for Crews shoes, but never again.  

I warned them. If they couldn't help me after 2 defective pairs of shoes in a row they wouldn't just lose a 13yr loyal customer but I'd spread the word of my discontent.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ox7j2wo] (score 89, diepte 0) Around 25 years ago the restaurant I worked at decided to require SFC. While most of my coworkers opted for the cheapest ones, I said fuck it and got the Légionnaire boots, for like $130. Everybody made fun of me for spending that much. They lasted 5 years. Bought another pair, another 5 years. Bought another, lasted 7 months. The decline was rapid.
[ox78wwi] (score 43, diepte 0) Shoes for Crews was shit the last time I used them over a decade ago. I'm not surprised they're even worse shit now. You get what you pay for and, frankly, $80 is cheap as fuck for work shoes.
[ox7kq29] (score 21, diepte 1 OP) Yeah sounds pretty similar to my experience, sadly. Only my Senators were like $60 that first time I got them
[ox8qxql] (score 16, diepte 1) My place requires them, they even come around every now and then to check if we are wearing SFC.  They give us a $20 credit towards them once a year 🙄. Apparently reason is SFC will pay ( up to?) 10k if someone slips and gets hurt.

I buy like $80 ones and they last me also about 7 months. It sucks.
[ox79r42] (score 15, diepte 0) I've just found my new favorite,  keen san jose chelsea work boot, with the oil resistant sole. More of a mechanic shoe but they don't slip, look cool and are good for standing.
[ox78hzr] (score 13, diepte 0) I used to rock the Senator years ago when I got to wear business casual. Good looking shoe!   
I gave up on SFC years ago for the same reason. They would fall apart faster than my Walmart brand safe T step or whatever they are called.    
I just rock those with nice insoles
[ox7itmj] (score 10, diepte 0) I paid $6 for a pair of knockoff croc bistro clogs off Temu and theyre the best pair of kitchen non-slips ive ever worn. I dont understand anything at this point.
[ox79q1i] (score 7, diepte 1 OP) Yes they were never the best. I mean every other time i odered a new pair they arrived looking damaged & needed to request a replacement. However, once I had good looking ones, the fact they lasted about 1.5yr of full-time work and 5 minutes of Googling got me a 20-25% off coupon code every time I needed a new pair, they were quite cost effective. When I first started wearing them I was paying like $55-65 every 18mos and that worked out find for me when other brands with actually dressy looking shoes were charging like $120+ per pair (from what I could find several years ago)
[ox7fxxp] (score 6, diepte 1) Keen is awesome. Comfortable, arch support, good insoles.
[ox7bgig] (score 6, diepte 0) I've heard it's the same for Mozo now also. Anyone know anything more substantial? I've also experience a decline in quality from SFC
[ox7f32e] (score 5, diepte 1) Wasn't Mozo bought by shoes for crews? I know they're on the crew's website. Would make sense.
[ox796jk] (score 4, diepte 1 OP) Thanks for your comment. Just want to get more posts revealing this info out there for anyone in the future researching new work shoes. Those Senators were so reliable for so long, it took me two defective pairs and a bunch of research to realize they were permanently fucked now.
[ox7aoyp] (score 4, diepte 1 OP) Oooh those don't particularly work for my job but they seem great!
[ox7jcvp] (score 4, diepte 2) Yep. A quick google search says SFC bought Mozo in 2016. I have their old Finn model from 2018 that actually still hold up pretty well. But I absolutely do not doubt that the quality dropped, especially since the bankruptcy.
[ox92w5n] (score 4, diepte 1) Hoka and Keen. Personally I liked the Hoka's better.
[ox7bd0q] (score 3, diepte 2) Keen makes kitchen shoes as well. I just like a good bulky boot. The wide toe make my feet hurt less at the end of the dy.
[ox7i1e9] (score 3, diepte 3 OP) Yeah I like a lot of what I've seen from Keen but I'm front of house & despise square toe shoes, so they don't really have a nice looking non-slip Oxford style shoe that I've seen. But some of the boots look great
[ox7ecka] (score 3, diepte 0) You can always go to srmax or search 'slip resistant shoes ' on Amazon.  Walmart does the treadsafe brand.
[ox7esff] (score 3, diepte 1 OP) I'm seriously considering the Arlington model from SR Max, although it looks like Nunn Bush has 2 models I might like as well
[ox8e2aq] (score 3, diepte 2) I just found a clarks dress shoe with slip resistant tread.  

[Clarks Steadwell](https://www.clarks.com/en-us/steadwell-cap/26184676-p?gad_source=1&gad_campaignid=22653566346&gclid=CjwKCAjwmdLSBhANEiwAkREMNwQV_AtQKId6t6PkobEGFI8QjHNqZGRC0sd8iS97a8Zb0W1fJTf46xoCHEAQAvD_BwE)
[oxasp3o] (score 3, diepte 1) Enshittification has gotten so out of control that TEMU has "higher quality than the rest" stuff in some categories 😭
[oxbw36v] (score 3, diepte 2) They pay the money to whom? Because if it weren't you on the receiving end, I'd say you'd get screwed.
[ox89b5n] (score 3, diepte 0) I have been cooking for 27 years and they have always been shit. I recently got a pair of Keen kitchen shoes and they are hands down the best I have ever had and I have tried a lot of different shoes. Plus they have like a 18 month warranty.
[oxcbi17] (score 2, diepte 3) Oh it's the company that gets it.
[ox8q1ry] (score 2, diepte 1) Oh my Brother Testify!
[ox8d4cd] (score 2, diepte 0) Any good alternatives? I'm rocking my (apparently) last good quality pair that I've had for a few years and has it's fair share of holes.
[oxadkjk] (score 2, diepte 2) Depending on the dress code and foot needs I would add Saucony and maybe ASICS. I rotate between Saucony Ride, Hoka Bondi, and ASICS Gel Kayuno. I also have a pair of 5.11 boots that I wear when I have to, but those are cushioned for knees and hips with less wear and tear than mine have (yes even with inserts).
[oxrdo9t] (score 2, diepte 1 OP) Yeah I'm guessing there's not as much enshittification they can do to clog-like models since I believe they are just some injection molded foam that is already dirt cheap.
[oxa6aap] (score 2, diepte 0) Not only have they not been lasting as long but the fit was definitely off on my last pair. Been buying the exact same ones for 6+ years. The left shoe feels like it’s a half size smaller than the right one. Definitely the last pair I’m buying.
[oxa9pbf] (score 2, diepte 0) Another one bites the dust thanks to private equity and capitalism.
[oxrdg7p] (score 2, diepte 1 OP) You know it.
[oxc75gd] (score 2, diepte 0) I still have 2 pairs from over a decade ago. (granted ive been out of the buiz for 8 years, i still rotate them in) Such a sad thing to hear. ty for sharing, OP.
[oxi8aev] (score 2, diepte 0) Hey are you me? Long time senator wearer hete, ~15yrs. My current pair are nearing the end of their life and will sadly be my last.
[oxarfln] (score 1, diepte 1) That's what I was thinking... the last pair I bought from them was in 2018, and they fell apart almost immediately compared with the ones I had gotten in 2016 which lasted me a couple years.

I got out of kitchen work during the covid times, but I'm going to be starting back in a kitchen sometime next month again. I'm planning on just going to Scheels fornmy shoes probably... definitely already wasn't planning on giving shoes for crews any of my money.
[oxrct6v] (score 1, diepte 3 OP) Whoa that looks nice, and the sale is telling me it's \~$74 which is $20 cheaper than the SR Max Arlingtons I'm looking at. Thank you, I would not have thought to check Macy's. If Clarks are generally reliable shoes I'd be very happy to buy these.
[oxsel7y] (score 1, diepte 4) I bought some nunn Bush shoes from Macy's.  They will constantly have sales and you can get stuff from like $40 to $60.  The Nunn Bush are not as comfortable as I need them to be. I'm a manager and I walk around 8 miles per shift, they just don't do it. I'm hoping that Clark's will.
[oxseqku] (score 1, diepte 5 OP) Hold up on the Clarks!!
[oxsmtm7] (score 1, diepte 5 OP) Sorry I've been doing research this afternoon - Clarks has "slip-resistant" shoes but from what I can tell that's basically just in comparison to their regular shoes. They don't claim to adhere to any particular standard and while I've been unable to find many reviews, or any I'd consider definitive, I've found a couple on Amazon for Clarks shoes marketed as slip-resistant from people claiming to work in hospitality saying they aren't slip resistant at all.  

There's tons of positive reviews, but they only talk about them in the context of dress shoes, so I suspect they have experience with genuinely non-slip shoes and these Clarks would not actually be suitable for restaurant work.  

I'm 99% sure when I get home I'm going to order the SR Max Arlington. 

They seem to be made of real genuine leather. The soles seem to be real rubber. They are rated to the most modern non-slip standard. There is polyurethane which after humidity exposure can crumble, but the PU is only in the removable insert which means if that part fails it could be replaced cheaply.  

I'm sad it's $95 not $75 like the sale Clarks but it seems definitely the better option. When I get back home I'm just gonna spend some time searching for coupon codes. They're for sale from SR Max and the parent company Saf-Gard so gotta check both
[oxarf9b] (score 1, diepte 1) If you can just get the new balance non slips off the SFC site. Maybe that’s gone now but they’ve been the best ones I’ve gotten.
[oxrd8e4] (score 1, diepte 1 OP) Currently I'm looking at the Arlington model from SR Max and the Steadwell from Clarks. There's a slightly cheaper SR Max that looks the same but I think it's lower quality leather or insert or something. I forget, but the extra money for the Arlington seemed probably worth it. But if Clarks are reliable I'll probably get them, Macy's has them on sale a bit cheaper than the SR Max right now
[ox8rmh7] (score 1, diepte 0) $20 Walmart workwear slip on clogs, about two years per pair. the only shoes for crews pair I ever had lasted like 8 months
[ox9q1b1] (score 1, diepte 0) The one's I got last year are fine.  Granted they are a one piece clog-like model.
[oxupuic] (score 1, diepte 2) > injection molded foam

My guess as well.  But I do remember buying SFC years ago, an Oxford-type kitchen shoe, and those fuckers barely made it 6 months of every day use.
[ox9sl4k] (score 1, diepte 0) Yea, I am currently searching for another brand. I don't know what the name of mine were, but they look like high top vans but non slip. Lasted me 2 years at a time and now I don't really want to spend money on them if they are shit.
[oxre437] (score 1, diepte 1 OP) I'm looking specifically for formal for FoH. FWIW I've found models from SR Max and Clarks that look just like a classic Oxford shoe. Wasn't looking at what else they have. People rave about Keens but they don't have any Oxford like shoes really, though their boots look excellent.   
Today I'll follow up on ASICS, Hoka, and Saucony based on another comment.
[oxrejgh] (score 1, diepte 2) My chef used to swear by Keens, but he says the quality has gone to shit, just like everything else 🙄 more expensive with lower quality.
[oxae3sa] (score 1, diepte 1) I bought my first and last pair in January 2025, had hip pain within a week. Ever since then that pain resurfaces once in awhile to remind me that if you’re over 30 and working more than one shift a week *you need to spend real money on your feet*.
[oxbnj36] (score 1, diepte 0) Always been shit imo. Birkenstock profi birki will last years and don't get all the food stuck in the soles
[oxrednh] (score 1, diepte 1 OP) Those Birkenstocks would be a solid choice for many, but I am FoH at a place where my shoes need to look like a regular shoe you'd wear with a nice suit.
[oy3la90] (score 1, diepte 2) Fair
[oxbnz6e] (score 1, diepte 0) Hoka Slip resistant Bondi is my new go to shoe. They are pricey but they hold up. I work at a carwash and it will tear shoes up quickly. These are oil, slip, and chemical resistant, and work.

I'm walking through hydrochloric acid and lye based cleaners, among other things like oil and grease. I am on rough concrete and blacktop all day. Loading cars is a constant back and forth on rough concrete with chemicals. 

My feet stay dry and never hurt.
[oxbvf9t] (score 1, diepte 0) Unfortunately so true. These were the best when it came to non slipping. But even though they're still kinda cheap, I stopped buying them.
[oxetm8c] (score 1, diepte 0) I got my kiddo a job as my dishie a few years back. They wore a pair of my crocs for a few weeks while they saved up for something more their style. I suggested sfc and they found something they liked for like $120 or so.  Some sleek looking ankle boots that would keep their feet dry and their ass off the floor. About 6 months in one of the soles peeled away from the toe mid shift(our boss gave them the ol duct tape treatment but I was worried about them slipping because they are a shorty and have to get up on those toes throughout the day). I felt so bad about recommending something so shitty that I gave them back what they paid and bought new shoes. Two years later their $40 Walmart pair are still holding it down. 

Though if any shorty squad folks can recommend something for a dishie that doesn't crack around the toes, I'd really appreciate it. Not Doc Martins though. They said that's illegal and if they are buying Docs they sure as shit aren't doing it just to wear them to work.
[oxreor7] (score 1, diepte 1 OP) fwiw so far I have found the Steadwell from Clarks and the Arlington from SR Max are the same Oxford style, and I'll likely get one of those after checking a few other brands mentioned in these comments

