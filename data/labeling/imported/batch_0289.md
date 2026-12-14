# Label-batch batch_0289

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
Schrijf het resultaat naar `batch_0289.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 14leixz, 1k7u6u3, 5g3vj8, pzf0es, 18s04uz, 1g36f9y).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 14leixz ===
SUBREDDIT: r/physicaltherapy
DATUM: 2023-06-28  SCORE: 36  REACTIES: 41
TITEL: One of my PTs prescribes a heel lift insert to >90% of her evals with LE issues.
POST (source_id=post):
She pretty consistently eyeballs someone’s gait and immediately chalks up whatever hip/knee/ankle pain they’re having to a LE length discrepancy. Not sure if this is a habit more experienced clinicians here have seen from older PTs, but to me it seems like it might be a bit of leftover hoodoo in the same vein as people thinking they can diagnose a length discrepancy without an x ray. Is there any evidence behind heel lifts helping this often?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jpvnog8] (score 54, diepte 0) I doubt there’s high level of evidence for this to provide a meaningful treatment effect that often.

Studies show that approximately a 2.5-3 cm LLD is necessary before increased risk of MSK pain. Less than .1% of the population have an LLD this large. 

Not sure on the efficacy data for inserts. I imagine some get better with inserts despite not having a larger LLD, but this can be owed to things besides true interventional effect.

Edit: changed to less than .1% with the large LLD, I looked up the specifics.
[jpw9vms] (score 22, diepte 0) Sounds like someone did a course and now believes everything is related to that.

It’s like the PTs that  believe all back pain requires isolated TA work.
[jpvtf0y] (score 17, diepte 0) Does this PT actually measure? If not, shame on her! Could make matters worse!
[jpvvodb] (score 16, diepte 1 OP) Given that measuring in any way without an X-ray has been shown to not work, would it make it better if she pulled out a tape measure?
[jpw1rvc] (score 15, diepte 0) Lol, greater than 90% get inserts?? It’s bullshit.
[jpw3w4l] (score 13, diepte 2) The Weber-Barstow maneuver is actually relevant and useful from the context that only large LLDs matter. I do order leg length studies before ordering heel lifts though, helps with developing the proper height in the lift from my understanding.
[jpwlelw] (score 12, diepte 0) People like when providers find something that “EvErY OTheR DoCtOR MiSsed!!!” She probably kills it with patient buy in
[jpw3jv6] (score 11, diepte 2) More likely natural history and the contextual effects of soliciting advice and reassurance from a trusted professional, to be more specific and academic about it.
[jpwjczv] (score 9, diepte 0) I think 80% of therapists at my clinic eye ball “SI dysfunction” from watching a patient walk 10 feet and back and do “adjustments” to every low back pain or hip pain patient they see
[jpwmi9i] (score 9, diepte 0) I rarely do heel lifts, unless it's large and obvious. Getting xrays is not convienent for me. Trialing a heel lift is easy (barring foot problems especially with poor skin). If there is no clear improvement then i may not send them home with it.

That being said I recently had an interesting eval with a patient who had 5 strokes in the last year. No residual neurological deficits, but lost his driver's license due to syncopal events. He had to walk like 3 miles to get to the store and became limited by hip pain. Strength, flexibility and rom looked good and he was already using a 4 wheel walker. Gait was off though. I measured leg length in supine (off by 1.5 cm) added a heel lift to the shorter side. Per observation of gait the quality was much better, and per pt report he was having much less pain. I was inclined to not treat him initially due to no impairments but we will see how he is doing at next visit.
[jpwdbdu] (score 8, diepte 0) You speak of hoodoo, but you’ve mentioned nothing about voodoo. Please advise!
[jpwlj2s] (score 8, diepte 1) “Were you in a car accident?!”
[jpvsuwg] (score 7, diepte 1 OP) > but this can be owed to things besides true interventional effect.

The skeptic in me wants to just chalk it up to placebo affect.
[jpwym96] (score 7, diepte 0) That’s funny, because I prescribe heel lifts for 0% of my patients.
[jpxpsur] (score 6, diepte 1) Yeah, I want to say like 1% of the population SHOULD BE prescribed an insert, based on my anecdotal experience.
[jpwgquk] (score 6, diepte 1 OP) No we work for the government, we have many prosthetic items to give out at our discretion.
[jpwg66x] (score 6, diepte 0) #idiot
[jpw8ph7] (score 5, diepte 0) She selling them lol?
[jpxbc6f] (score 4, diepte 2) E3 rehab has a good article on it with citations. Having trouble finding the recent article that I recall uses 2.5 cm as the cutoff. 

I’ve seen as small as 2 cm and as high as 3 cm for the cutoff. Half the population having a .5 cm difference or greater is commonly cited.
[jpwx2h0] (score 4, diepte 0) I worked with a PT who did the exact same thing, except it was SI malalignment and they required SI METs
[jpxw0zb] (score 3, diepte 0) Podiatrist on my area does this.

I feel like some people feel the need to "do something" for their patients even if it is hoodoo.
[jq01xc8] (score 3, diepte 0) The dx of leg length discrepancy without full length LE X-ray is made, accurately, all the time. I’m not saying it’s something I dx often, but it is done. Case in point. Just had a pt s/p THA with a nearly 2 inch leg length discrepancy. The presence and amount difference was made independently by myself, orthopedic surgeon, and a podiatrist. No one needed a X-ray. 
Just curious, how long have you had a PT license?
[jpx7wnu] (score 2, diepte 1) Not that I dont believe you (I am in agreement) but do you have the article or doi? I want to show it to a colleague
[jpz6byb] (score 2, diepte 4) I would look at research rather than second hand info on if they work or not. Second hand underselling aomething's effectiveness is similar to overselling the effectiveness of other treatments
[jpxku0c] (score 2, diepte 1) One of my PTs does this, and he’s pretty decorated (well known Professor for a DPT program near me). It was my understanding that SI METS are generally useless. Like a lot of PTs, this guy took some
big course on SI malalignment and is convinced that 90% of low back pain is tied to this.
[jq0jr0j] (score 2, diepte 2) Not arguing that I think they’re useful, I don’t, I think they’re horseshit. But I use them on a lot of patients at their eval for 3 reasons. 1 it helps the patient feel weakness in certain muscle groups I may want to target in a way outside of a MMT. 2 it gives me an idea of their ability to follow simple instructions and how good their body awareness is. And 3 for whatever reason, likely placebo, when I tell people “this will either instantly take away your pain or it will do absolutely nothing” it never ceases to amaze me how many people instantly feel relief. Again I don’t think I’m “correcting” jack shit but it makes a lot of people feel better and at the end of the day isn’t that my job? I’m too lazy to look up research on why it works or if it does but in my experience I have helped a lot of people very quickly with it so I will continue to do it. Plus it takes less than 60 seconds so really no time wasted
[jpxlcmv] (score 2, diepte 0) Sounds like one of my coworkers who is big into postural restoration. I left for one week and she changed literally everyone to breathing into a balloon bullshit for literally anybody regardless of the body part
[jpxzbi7] (score 2, diepte 0) sounds dumb
[jpvlaqt] (score 1, diepte 0) Thank you for your submission; please read the following reminder.  

This subreddit is for discussion among practicing physical therapists, not for soliciting medical advice.  We are not your physical therapist, and we do not take on that liability here.  Although we can answer questions regarding general issues a person may be facing in their established PT sessions, we cannot legally provide treatment advice.  If you need a physical therapist, you must see one in person or via telehealth for an assessment and to establish a plan of care.  

 Posts with descriptions of personal physical issues and/or requests for diagnoses, exercise prescriptions, and other medical advice will be removed, and you will be banned at the mods’ discretion either for requesting such advice or for offering such advice as a clinician.    

Please see the following links for additional resources on benefits of physical therapy and locating a therapist near you

[The benefits of a full evaluation by a physical therapist.](https://www.choosept.com/benefits/default.aspx)    
[How to find the right physical therapist in your area.](https://www.choosept.com/resources/choose.aspx)     
[Already been diagnosed and want to learn more? Common conditions.](https://www.choosept.com/SymptomsConditions.aspx)  
[The APTA's consumer information website.](https://www.choosept.com/Default.aspx)  

Also, please direct all school-related inquiries to r/PTschool, as these are off-topic for this sub and will be removed.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/physicaltherapy) if you have any questions or concerns.*
[jpxpjfz] (score 1, diepte 1) Hey man would you be able to share the articles or the search criteria you used for the research? I’m in the same boat of what you’re saying and would like to be able to have the evidence to back up what I can tell patients and coworkers
[jpxpmf5] (score 1, diepte 2) Just read your bottom comment, never mind!
[jpzv1bl] (score 1, diepte 4) And they were correct. You can’t measure that accurately in the clinic without X-ray. The PT in question is guessing at best or lazy and unimaginative/uninformed
[jpzgyd9] (score 1, diepte 3) Where do you work,  you can order x rays
[jpww4wm] (score 1, diepte 0) I don’t even use heel lifts when I probably should be let alone on 90% of my patients
[jq05n6b] (score 1, diepte 0) Leg length discrepency is my pet peave. As mentioned by others, the amount of discrepency would have to be quite significant for it to have any MSK implications. Yet every fucking patient with back pain I see comes in and says that their chiro told them that they have a 0.004mm leg length discrepency that "everyone else missed", therefore all of their problems are hopeless.

It's garbage. I've never measured LLD in my entire career.
[jq08xjo] (score 1, diepte 0) Here is a great blog that answers your question.

https://e3rehab.com/blog/leg-length-discrepancy/

Leg length differences are very common and have been shown to have a poor relationship with pain. 

If the leg length is greater than 20 mm that could be a threshold for when a discrepancy might become clinically meaningful.

A 2018 systematic review, Campbell et al 2018, concluded that “there is low-quality evidence that shoe lifts reduce pain and improve function in those with a leg length discrepancy.” 

Personally, I sometimes recommend them for Plantar fasciopathy and Achilles Tendonopathy.
[jq09zji] (score 1, diepte 0) lol on my first clinical rotation the head PT told me i needed a heel lift on one side. he based this recommendation on shoulder abduction strength testing...
[jq2oyho] (score 1, diepte 0) I was misdiagnosed with a 1.25in LLD by a PT (based on palpation alone!!) at age 14 and wore a shoe lift until about 19 when I started getting awful back pain. Went to an orthopedist who measured my LLD on radiograph, it was 1/8th an inch. I ended up with scoliosis (25deg lumbar, 14 thoracic) that I never had prior to the lift plus chronic LBP :/ 

At least I became a PT when I grew up because now I’m able to manage it myself & implore others to do better. It’s literally archaic and borderline malpractice to diagnose an LLD with palpitation and measuring tape in a world where radiographs exist.
[jq2v1wa] (score 1, diepte 0) I only give a heel lift if they’ve been put in a boot. And it’s for the uninjured LE to level out things a little bit.
[jq2wzai] (score 1, diepte 0) I'll screen for LLD with Allis and Galeazzi Signs and do an ASIS to medial malleolus measurement if those come up positive to get an idea of amount of difference, then refer to ortho. to assess appropriateness for shoe lifts if it is big enough and makes sense to be causing issues they have.  But I work in paeds and we have a tendency to get some pretty impressive LLD's!
[jpwhfjq] (score -1, diepte 3 OP) Maybe I’ve been discounting the effectiveness of some of the clinical techniques for measuring too much, I’d heard them crapped on by quite a few of my PTs and by some of the instagram PTs as well.

=== THREAD 1k7u6u3 ===
SUBREDDIT: r/cna
DATUM: 2025-04-25  SCORE: 18  REACTIES: 41
TITEL: best shoes?
POST (source_id=post):
i just landed a job at a hospital and i’ll be working 12s, what is a good pair of shoes for this? the ones i have currently make my feet hurt.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mp1074h] (score 20, diepte 0) Okay so I steered away from the hype for a long time, I couldn’t see spending so much money on a pair of shoes. For my birthday this year I asked my husband to buy me a pair of Hokas. They are a game changer! Well worth the money!
[mp11n0r] (score 11, diepte 0) I like Hokas and OnClouds!
[mp12v42] (score 8, diepte 0) asics! i've used brooks, hokas and asics and i love my asics!! plus they are cheaper!
[mp1tb5j] (score 7, diepte 1) I too was resistant due to the price but they made a huge difference. I also got them as a gift since my boyfriend knew I was too stingy to buy them. They're worth it for sure. Also look into some compression socks. The two together are awesome!
[mp122bo] (score 5, diepte 0) I love my Hokas but the shoe is going to depend on your foot anatomy, gait/stride, etc., 

If you have a place that does gait analysis, go have one done. If not, go try a bunch on and choose what feels best.
[mp1546i] (score 4, diepte 0) Hoka FR
[mp158ao] (score 4, diepte 0) I like Ultra boost 21s, for my feet I can’t find anything comfier
[mp1t0jh] (score 4, diepte 0) I wear hoka, I love them.  Wear compression socks as well, they do make a difference.
[mp1qc7c] (score 3, diepte 0) vans! 

jokes. don't follow my example
[mp21qda] (score 3, diepte 0) I switch back and forth between my OnClouds and my crocs. I mostly wear crocs as they are the most comfortable for me personally and as o get ready to enter my 3rd trimester in a few weeks nothing really fits and I’m not tryna drop a ton of $
[mp263zh] (score 3, diepte 0) I cycle through a pair of sketchers street unos and a pair of Nike revolutions. The sketchers are nice because they are pleather so if I drop something on them then they wipe off and keeps the water out when I’m showering. The Nikes are nice because they are super breathable. Only downside is that when I’m showering they get really wet. They were both also on sale at famous footwear. Two pairs of shoes if you can afford it is a lot better than one so you can take turns wearing them and they have time to air out.
[mp1b38l] (score 2, diepte 0) Ultraboost
[mp1f3do] (score 2, diepte 0) Brooks Glycerin
[mp1o7b7] (score 2, diepte 0) Oncloud cloud go!
[mp284mw] (score 2, diepte 1) I’m right behind you in my chuck taylors… at least I have inserts in?
[mp1r89n] (score 2, diepte 0) Asics kayano 31
[mp1ysl6] (score 2, diepte 0) Brooks ghost max! Amazon has them with a try before you buy!
[mp1yvb9] (score 2, diepte 0) Well I personally wear a pair of Nike air forces mid rise, with a good insole. Some people think I’m crazy for wearing them but I find them really comfortable and the fact that they are leather I’m much less likely to get nasty fluids seeping through. I wear them to work and only work. I wipe them with bleach wipes all the time. 

My advice is get something comfortable, fluid resistant, and is not incredibly expensive. Most importantly remember they are your work shoes and they shouldn’t be worn inside your house!
[mp22hda] (score 2, diepte 1 OP) congrats on the baby!! i’m not allowed to wear crocs tho
[mp22m3r] (score 2, diepte 2) Then OnClouds for sure would be my recommendation! When I was able to wear them, it literally felt like I had nothing on !
[mp37pcv] (score 2, diepte 1) Definitely smart to wait until after baby to get new shoes, i bought new ones when I was 12 weeks along and by the third trimester they were too small, now 4 months postpartum and my feet are still a whole size bigger than before
[mp220pm] (score 2, diepte 0) My new balances are amazing.
[mp2287g] (score 2, diepte 0) crocs
[mp23vfk] (score 2, diepte 0) Crocs, they make ones with no holes on the toe box and now they make actual shoes! There's also the medical specialist clogs
[mp26kwy] (score 2, diepte 0) i have hokas and brookes
[mp2je92] (score 2, diepte 0) Crocs. Might be an unpopular opinion but it will always be crocs for me.
[mp2t5cl] (score 2, diepte 0) Hoka
[mp2toey] (score 2, diepte 0) Hokas
[mp42w36] (score 2, diepte 0) I have screwed up feet from years of dance. So I wear Hoka with an insert for extra arch support. And then I wear compression socks. 

What’s nice about Hoka’s is there’s a bunch of different styles for fit a bunch of different feet. They also have lots of fun colors. I work 12s at a hospital and a pair usually lasts me a year. 

I do occasionally wear crocs if I’m sitting, but they don’t have the support I need and my feet always hurt at the end of the shift.
[mp4lxb0] (score 2, diepte 0) Tote clogs! They are machine washable. And we're comfy during my shifts.
[mp6isut] (score 2, diepte 0) I wear compression socks with a pair of Saucony shoes. I would go somewhere that has all of the recommendations and try them all and walk around the store a bit to see what they feel like. Hoka was my second choice after Saucony
[mpbd4bj] (score 2, diepte 0) I have to wear inserts as my feet are very flat. I love walk fit platinum inserts. If I don't wear them, my feet are killing me. So whatever shoes I wear, as long as I use the walk fits, I'm good. You can get them online.
[mpd363o] (score 2, diepte 0) Shoes that can be wiped off or are fluid resistant, alternating two pairs of shoes helps a lot too
[mp3nrhg] (score 1, diepte 1) Bought the Clifton 10’s before starting my hospital job and for the first time in my career I don’t have foot pain at the end of a long day!
[mp3o98h] (score 1, diepte 2) you're better than me 😭
[mp22fag] (score 1, diepte 1 OP) not allowed to wear them
[mp2x32u] (score 1, diepte 0) Hoka clifton
[mp2xzpq] (score 1, diepte 0) I wear clogs, basically crocs with no hole because I like to be able to remove my shoes when I sit. 

Also, compression socks were a game changer.
[mpd5cng] (score 1, diepte 1 OP) i wore crocs at my old job but the hospital said no crocs, i found some skechers that were comfy
[mp3akcc] (score 1, diepte 0) New Balance! I do a ton of walking and I will get holes in my shoes within months and I have had these shoes for over a year I think and their still holding up good.
[mp3ar13] (score 1, diepte 0) Custom insoles from a podiatrist. I pay $500 every 4-5 years and put them in any sneaker of my choice. Mostly Nike. And full length compression hose. My feet and legs don’t hurt at work.
[mp3fan7] (score 1, diepte 0) Be ready to drop some money but ITS WORTH IT trust me!! Hokas are def worth the hype and then get some really good insoles (mine were like $150 custom insoles) plus the white waterproof hokas and Ik it’s big money but your feet are SOOO important especially in this field and your feet will thank you 🙏
[mp3rtz3] (score 1, diepte 0) Brooks and Altras.
[mp40cbo] (score 1, diepte 0) i absolutely love my new balances!
[mpduc0w] (score 1, diepte 0) I wear Nike Zegama 2’s. They are my favorite. I have 2 pairs. 

I have tried Cloves. I like them, but they’re not for everyday constantly walking. Great non-slip -and water resistant. Good for 6-8 hours, not 12. 

I have a pair of Nike Pegasus Goretex. Love them. Waterproof.
[mq49kwd] (score 1, diepte 0) Seems like no one wears Dansko clogs anymore, but I do!

=== THREAD 5g3vj8 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2016-12-02  SCORE: 84  REACTIES: 41
TITEL: LPT: Take Care of Your Feet. When Working a 12 Hour Day, a Midday Sock Change Can Make All the Difference.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dapltgj] (score 46, diepte 0) Hey Chef cover my station, it's my 6 o clock sock change
[dapi71k] (score 19, diepte 2) Multiple pairs of shoes, rotated between days may reduce overall wear on the shoes (2 pairs rotated daily last longer than 2 pairs worn sequentially), and if they are different models, you don't constantly stress the same parts of the foot. The trick is different pairs of shoes, not just two of the same pair.
[dapmpor] (score 17, diepte 1 OP) I wouldn't even be mad at it.
[dapcajp] (score 14, diepte 0) As does putting on foot powder, both on your feet and in your shoes.
[dapfsek] (score 12, diepte 0) Also a change of underwear while you're at it.
[dapftip] (score 10, diepte 2) If your feet hurt get new shoes.
[daqcqq1] (score 10, diepte 1) Hey chef can you cover my station it's my 6 pm underoo changearoo
[dapj9b6] (score 10, diepte 0) Shoes for crews with their awesome insoles, and always 2 pairs of socks. I'm 54, been in the biz since 1978, and have never had foot problems ever. This works.
[daq5lzy] (score 10, diepte 2) Poor thing works 50-70 hours a week! I take care of him. He doesn't ask, I just started doing it when I moved in. 

I also cook, clean, take care of his disabled mother that lives with us, do the laundry, lawn care and provide my shoulder and ear when he gets home from each shift.
[dapv9y0] (score 7, diepte 2) but he would.
[dapuedw] (score 5, diepte 0) Care for your calves too! Calf stretches cured my plantar fasciitis. My calf roller keeps things smooth. Shoutout to cushioned compression ski socks too.
[daq5uui] (score 5, diepte 3) You're a keeper.
[daq9bbr] (score 5, diepte 3) Sounds like you work more than he does.
[dapfq58] (score 4, diepte 1) Any recommendations to brands or types? If it can reduce fatigue, you've got me interested.
[daqavie] (score 4, diepte 1) Heck, just wash your clothes midday.
[dapytag] (score 4, diepte 1) > Shoes for crews 

Thanks a LOT man.  Work in a butcher shop and normal shoes aren't working for me.  Will need to give them a try! 

Oh uh, any particular model great for you?  I prefer laced due to the job.
[dappnhk] (score 4, diepte 0) Turn your socks inside out and cut away any bunches of thread to decrease the chance of blisters.
[daqcq7i] (score 3, diepte 3) Ok I think it's great for your body but I can't wrap my mind around it making the shoes last longer.  Aren't they going to break down at the same rate?  Note: I do this myself (black and brown pairs. I am manager now) so I hope it's true but I can't see how it extends the life of either pair.
[dar683v] (score 3, diepte 3) The real LPT is always in the comments
[daqmanu] (score 3, diepte 4) A) well what else are girlfriends for?

B) tell that to my ex who used all my savings on bar tabs and then called me a useless sack of shit for not bringing home a paycheck. Or my boyfriends friend that got to hear how high pitched I can scream during D&D night last week when he said "You're unemployed and a drunk!" and I screeched back "I FUCKING CONTRIBUTE JONH"
[dapgrzk] (score 2, diepte 2) Birkenstock shoes are pretty good man, that with a normal chance of socks is good enough to keep u going well
[dapi1gl] (score 2, diepte 3) Just bought my first pair of birkis about 3 days ago. Damn these things are a pain to break in compared to dansko
[daprvku] (score 2, diepte 4) It's like breaking in a cinderblock. Once they're broken in though... heaven.
[dapzvnq] (score 2, diepte 3) this is a great tip
[daq6s7d] (score 2, diepte 3) Not only will doing this save your feet, but also your hips. Reversed my hip bursitis rotating shoes.
[daqm19m] (score 2, diepte 4) It gives the shoes time to dry out, so that the acidic and wet and bacterial environment isn't constantly present. Works better for more permeable shoes, but rubber/plastic will still degrade when persistently warm and wet.
[db0u9aj] (score 2, diepte 3) Shoes for Crews, baby
[dar5txl] (score 2, diepte 2) Heck, just throw all your clothes away midday, then work the rest of the night naked.
[dapzwf7] (score 2, diepte 2) Shoes for Crews are pretty legit!  Check out their website, they have like 100 styles from what I remember.
[daq2p3j] (score 2, diepte 0) You didn't hear it from me but my boyfriend has "someone" put multiple pairs of socks in the trunk of his car because he can park 20 feet from where they take their smoke breaks and he changes them every time he is out smoking. 

... And he likes foot massages with a flowery smelling lotion after long shifts.
[daq7djy] (score 1, diepte 4) Do you use the cork inserts? They lasted me maybe 8 months before I just bought some super nice gel inserts.
[daq7r6m] (score 1, diepte 5) First pair with the cork inserts I've heard good things so I figured I'd try them. Had the dansko wil before and I loved them just a tad expensive (129.99) at my local shoe store
[db0ucnc] (score 1, diepte 4) AND BACK!
[dapz9rg] (score 1, diepte 2) I used gold bond I think, blue bottle red top. I pull the in soles out at night and sprinkle some in there. Once the insoles are in I'll put some more in every few days. Really helps with the stinky shoe problem.
[daq71v2] (score 1, diepte 3) More like 10 from what I remember but great!
[daq0buw] (score 1, diepte 2) I have 3 pairs right now... Senator, Aristocrat, and my all time favorites Metro II. All 3 are lace-ups. The first 2 are dressier, the Metros are just great all-around work shoes/boots. I've been buying Metros since the 90s when they first came out. Can't recommend enough. They last me roughly 4-5 years each, but I do rotate among the 3 pairs... so roughly 1.5 years of wearing per pair.
[daq0nwy] (score 1, diepte 3) Just ordered Endurance with coupon code: TKS270

20% off I believe.

Thanks for the advice!

Edit: finally found the advice and the shoes are SO GREAT.  Wore them today.  Thanks SOOO much.  My feet are now fabulous!

Thank you.  Thank you.  Thank you.  Thank you.
[db0htwc] (score 1, diepte 4) It took me digging into my responses for 2 hours to find you.  Again, thanks!  Edit: I'm going to buy another pair tonight - definitely Metro IIs.

Edit, I got the Evolution - GREAT shoes!  Thanks again!
[db0ihkq] (score 1, diepte 1) TYSM!  I'm amazed just one day in!
[dauxv7l] (score 1, diepte 0) I worked with a guy on the line his first week that wore telemark ski boots because they were the only shoes he owned. Priorities right?
[daq5h3x] (score -1, diepte 1) He can't fucking stock his own trunk with clean socks?!?

=== THREAD pzf0es ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2021-10-01  SCORE: 13  REACTIES: 41
TITEL: Best chef shoes? Me knees and feet are agony after my first shift. Does anyone also have tricks of the trade that make their legs feel better the next day?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hf0drio] (score 25, diepte 0) Compression socks! Soak your feet in an epsom salt bath! Roll your feet & legs on tennis balls or spiky massage balls! Kinesiology tape! ARNICA  OINTMENT!
[hf19xy4] (score 15, diepte 0) Since no one has said it yet, smoke some grass when you get home
[hf0e4oi] (score 13, diepte 0) I’m a huge fan of Birkenstocks. Not the rubber clog but the ones with the hard cork footbed and leather uppers. Linz, Boston, Tokyo depending on how much you want on the heel. They will be uncomfortable at first but your foot gets used to them. You can replace the non slip sole and treat the leather so they can last for years.

Your feet will always feel it after a shift like ours but with these I don’t have pain in my feet or other joints. On my third pair in 10 years
[hf0gm7s] (score 8, diepte 0) Stretching is huge, as well as drinking lots of water and eating bananas for potassium.
[hf14hmu] (score 6, diepte 1) And I’m over here loving the Profi Birkis rubber clogs. Hose them off and they’re good as new, even when someone drops something greasy on shoes.
[hf0d9lk] (score 5, diepte 0) You should have mats to stand on for the line. Other than that get some shoe inserts.
[hf10hng] (score 3, diepte 1) I dm’d you. Which birks do you use I’m ready to switch
[hf14tm5] (score 3, diepte 2) Oh I’m not hating on them. I have a pair of them as my backups in the office. And if cost is an issue with the leather ones I suggest the rubber ones then. I’d put them at #2 best shoe I’ve tried
[hf0hspp] (score 3, diepte 0) It's your first shift, it's gonna take a bit of time to adjust and break in your new shoes. Also, I suggest something high top to give your ankles some support which will lessen the strain on your knees and back, but not boots unless you buy insirts for them.
[hf0dhv2] (score 2, diepte 1 OP) Just took the inserts out of my trainers gonna put them in my work shoes tomorrow
[hf49a5w] (score 2, diepte 1 OP) Thank you so much gonna try some of these
[hf0e2w8] (score 2, diepte 0) Dan ski clogs with inserts - it’s been working for me for over twenty years.
[hf1103w] (score 2, diepte 2) Linz all day. I like the full heel.
[hf0f48o] (score 2, diepte 0) I'm a big fan of the Fila work force helped with my back. Also stretching for 10-15 minutes before shift starts helps a lot as well.
[hf23imw] (score 2, diepte 0) The pair of 100$ non slip boots I got off Shoes for Crews with a pair of insoles. Went from a pair of shoes every three months (walmart crap) to two pairs of boots in 10 years. Comfy and durable as *fuck*.
[hf2n6wn] (score 2, diepte 1) i have been using walmart crap, will take this comment to heart
[hf26usk] (score 2, diepte 0) I've been using the non slip doc Martin's for a few years now, and I think they're amazing. Does not seem to be a popular choice since I usually see croc's or berkenstock slip ons used by a lot of cooks but I like having a full shoe and they're tough as hell
[hf27b6d] (score 2, diepte 0) Lacrosse or tennis ball at the end of the shift and roll your feet one at a time full body weight on it. I wear wolverine legend durashock boots not the most popular kitchen shoes but the non slip is good enough and I’ve had them over a year now
[hf3brro] (score 2, diepte 0) as others have said, stretching out before & after work goes such a long way when you're on your feet all day. also stretching on the job helps me a lot too - try not to let yourself go stiff!! as for after work, heat heat heat! hot bath with epsom salts, and drink loads of good fluids. 

best of luck soldier!
[hf3ucg1] (score 2, diepte 0) arch support arch support arch support
[hf27lxv] (score 1, diepte 2) Makes sure the inserts don’t have a high heel.
[hf1zd7z] (score 1, diepte 2) This! After almost two years is still like going around with slippers on sunday morning. Don't need to try anything else, found my shoes.     
Just have to tolerate the light discomfort the first couple of days for the cork.
[hf0mqvi] (score 1, diepte 0) Sika and/or orthotics.
[hf2fqj3] (score 1, diepte 2) Get the boots! I promise you'll love them.
[hf43u8y] (score 1, diepte 1) I had a pair of these until my pantry cook drop her knife on my foot and put a hole in the shoe a month after i got em. My foot was alright but i dont like getting water on my foot so they had to go.
Super fucking comfy though
[hf52iga] (score 1, diepte 2) Yea the fact that they're waterproof is really nice, I've had way too many hot sauces/oil/water splash on my shoes to ever feel safe wearing crocs 

Glad your foots alright, but that's an expensive accident
[hf5kjcy] (score 1, diepte 3) Ever since switching to these birks i cant do normal shors anymore. The laces get so gross it wigs me out
[hf2gwcp] (score 1, diepte 0) There is a knock off Thera gun off amazon. Compression socks. If you can't get better shoes, get better inserts.
[hf3vomy] (score 1, diepte 0) As far as brands go you'll have to decide which one you enjoy as far as form and functionality. I will say though that slip on shoes have worked well for me. Feet feel much better without laces exerting force to the top of the feet.
[hf4h938] (score 1, diepte 0) Troentorp Bastad Swedish comfort clogs, it will take a week for your feet to adjust to walking on wood, but then you’ll never go back. The wood also has the added benefit of wicking away moisture, so your foot stay dry. I wanted to off myself when the factory burned down and I couldn’t find my size for a year, but they came back. Mankind’s feet did not evolve in soft squishy shoes. Some people also say alternating between clogs and flats help with leg and knee pain.
[hf9cf0m] (score 1, diepte 0) Dr Scholl's brand kitchen shoes
[hfcr6uj] (score 1, diepte 0) Skechers work shoes are the comfiest I've ever had. Sorted out my shin splints and tendonitis after a few weeks of switching.
[hi0wrr2] (score 1, diepte 0) Walk every day. A mile or more. Lift your knees.
[idhglyl] (score 1, diepte 0) Merrell Mocs are my new current favorite. Almost perfect out of the box, they are super comfortable and have held strong in my kitchen (also a ranch so lots of outside work) for more than 6 months so far.

[https://www.zappos.com/p/asin/B083GS69ZF](https://www.zappos.com/p/asin/B083GS69ZF)
[hf0gx0t] (score 0, diepte 0) Birks or sika footwear
[hf1kqe4] (score 0, diepte 0) I use the Birkenstock Boston. Had them over a year and they’re the best shoes ever. I’ll never go back to anything else. Best part is I won’t have to because everything on them is replaceable around the cork sole. Beyond that though, they are incredibly durable in the kitchen.
[hf2b8op] (score 0, diepte 1) I've been wearing nothing but shoes for crews for 2 years. By far they have lasted me so long. I need to order a new pair soon!
[hf290p3] (score 0, diepte 0) Birkenstocks. Everyone raves about them and while I was skeptical, they honestly are well worth the hype. 

My feet no longer hurt after 14h days
[hf2fric] (score 0, diepte 0) I'm the outlier here, but redwing logger/lineman boots. The tread is pretty slip resistant and they handle years of abuse with no wear. I'm about two years into mine and aside from the tops getting scuffed up they're as solid as the day I got them. Just way more comfortable. Aside from the high price tag they're a fucking bitch to break in, the pain is ridiculous for about a month depending on how much walking you do in your job.
[hf3xkij] (score 0, diepte 0) I wear crocs and I'm loving it so far
[hf4403r] (score 0, diepte 0) Profi Birki by birkenstok. 
Its a rubber easy to clean clog that has the cork birk insole. Good arch support and i been workin 50+ hours on em lately and my feet dont hurt

=== THREAD 18s04uz ===
SUBREDDIT: r/Serverlife
DATUM: 2023-12-27  SCORE: 8  REACTIES: 41
TITEL: What is going on with my feet?
POST (source_id=post):
I’ve been working as a server since October and have been having some foot pain but it got especially bad this past week since I worked 5 long days (including Christmas Eve). I’ve noticed even before this job that I tend to cramp easily in the area that I marked in red but it’s never hurt this bad. It’s a problem with both of my feet. Sometimes even when I haven’t done physical activity I can curl my toes down and this area will cramp. When I walk and put my toes down (as seen in diagram) that area stretches and hurts from the ball beneath my big toe straight down through the arch of my foot. It makes it really difficult to get through work. I have no idea what the problem is and how to fix it. Also added tag just in case no one wants to see feet. 

Any tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kf4f65t] (score 18, diepte 0) Possible Plantar Fasciitis 

It can be painful.  Generally, the solution is to treat the symptoms.

Some good things to do are OTC anti-inflammatory medicine, stretching, icing, and upgrade footwear 

For Icing I suggest mixing water and rubbing alcohol 50/50 in a ziplock ( i double bag it) freeze it and ice your feet 20 min max at a time.
The ice bags are reusable 

Some folks swear by getting a large rubber ball and “rolling” their foot on it.

There are now kiosks at most walmarts that will do a foot type analysis and recommend a specific insert for your shoes.   Not experience here but have heard success stories 

Based on my personal experiences these are the things my doctor recommended to me.  Doing them does provide relief for the most part

As far as it going away?  I literally just woke up one day after about a year and when I took my first step of the day it didnt feel like I was walking on knives.   It just went away as abruptly as it started
[kf4i0jf] (score 6, diepte 0) You should def go to a doctor but I'm also on the Plantar's Fasciitis train. Like others have said rest, anti-inflammatories (ibuprofen, naproxen, etc) are good. When it happened to me I also did the rolling thing (on a metal water bottle) but also had my Dr tell me to lay down, elevate my foot and then like, draw the Alphabet with my foot which seemed to help a lot.
[kf4snbo] (score 5, diepte 1) Also my best guess. Added insoles to support my flat feet and that helped.
[kf51vsh] (score 3, diepte 1) Adding onto this, some shoe brands also make high arch shoes that help with it. Oofos are a great shoe for outside of work, and Skechers has an "Arch Fit" line that helped me a lot.
[kf4z8at] (score 3, diepte 0) You need better shoes. I worked as a cocktail waitress at a casino for a long time. I worked Thursday-Sunday. From Monday-Wednesday my feet hurt so bad in that exact spot. Every step felt like the insides were splitting open. When then would finally feel better it be time for work again, rinse and repeat. I finally just bought a pair of all black sneakers (I wore danco shoes before that) completely fixed the pain and the problem. Try that first.
[kf8hitl] (score 3, diepte 1) wow i've never heard of this brand, and the price shocks me! You endorse it that much huh? so curious rn
[kfa0u1a] (score 3, diepte 2) I truly do. I used to buy 3 sketchers a year. And blow them out, and hurt for the first 2 weeks and last 2 months. 
These are an investment. Supposed to last 2 years if taken care of. Ive had them for 7 months and if they were to blow out today, i would express ship another pair tomorrow.  Ive been sure to tell all my hospital and service industry friends about them.  Goodluck
[kf4edrg] (score 2, diepte 0) A foot did that to me and know I have a big toe that leans to the right very badly making the rest of my toes go that way also . It’s gonna cost 8000 dollars to make all my toes straight and get rid of all hammer toes .the cramping is your toe getting ready for life to move in another direction unless you go to doctor know or buy a device u wear at night to keep your big to from moving inwards .the device I wear at night on my good foot is keeping my other big toe from moving inwards to my other toes it’s a very painful experience I’m 42 lots of beers at night and lots of weed as well. I’ve dealt with it for 20 years cause insurance cost me to much . Been on my feet for 23 years in a machine shop .
[kf5mjhe] (score 2, diepte 1) One of my bartenders put me on to “super feet”, they’re the best ones I’ve tried by far. Truly an immediate difference in how my feet felt each day
[kf4ks8e] (score 2, diepte 0) my foot felt like this for years. i finally went to a doctor and i had an extra bone on my inside ankle (? idfk) anyways they did surgery and took it out and now my foot hurts so much worse literally all the time than it did before and sometimes i dream about just cutting it off and getting a prosthetic foot. hope this helps (do not. have surgery on it. there are other ways x)
[kf4pa4o] (score 2, diepte 1) I know someone who had their foot amputated, after suffering a couple decades of pain due to a traffic accident, and they wished they'd done it sooner. Obviously some huge tradeoffs, but it's something to consider.
[kf7l6bf] (score 2, diepte 2) that sounds so relieving 😭 obviously not something i would wish for and i hope that person is doing well but to know they wish they'd done it sooner is something that makes me feel happy for them
[kf5a33w] (score 2, diepte 1) It’s called heel spurs as a common way of saying the condition 

Like high blood pressure is the non medical way to say hypertension.

I was told surgery usually wasn’t recommended.
I’m sorry that it got worse for you.

I had custom made shoe inserts, orthotics (shoe inserts) 
You can look in the pharmacy section by the doctor Scholl products for some heel cups or inserts  .
[kf7lnr7] (score 2, diepte 2) yeah the doctor wanted to have custom inserts made for me. i considered it but he also said surgery would help and the orthotics would just be a temporary and easier fix. also said it would fix my back problems (didn't). i opted for the surgery thinking it would be permanently better. it kinda ruined my life lmfao i have a limp still 3 years later. i should've gone and got second and third opinions but whatevs. is what it is 🤪🤪
[kf7t63h] (score 2, diepte 3) I’m so sorry 😞
[kf52ul7] (score 2, diepte 0) Get kybun shoes. Invest in your self
[kf581rf] (score 2, diepte 0) Probably plantar fasciitis, especially if it feels like somebody driving a red hot nail through your foot at random.  I’ve tried the foot rolling and stuff but I find that stretching the front part of my leg makes it go away almost instantly.  I think it is primarily a runners stretch but you want to lift your foot up to your butt and grab your toes and flex up and stretch all those muscles.
[kf59x5f] (score 2, diepte 0) Planters faciatis.  I have been dealing with it for about 2 yrs.  Extremely painful.  Have gone to 2 podiatrist’s, 3 months of PT and now acupuncture.    Please spend the money and get really good supportive shoes, and look up stretches for planters faciatis online .  I didn’t realize I guess that the bottom of the foot is affected by the calf and all the way up the leg.  Stretches are the key for me  I had a job for 22 yrs on my feet and did not always have supportive shoes.  Such a mistake 😬. Finally getting some relief and can walk instead of hobble
[kf5cd2m] (score 2, diepte 0) Does it hurt the most first thing in the morning and when you have been sitting awhile?

Mine hurt most after either sleeping or sitting, but would start getting painful after a few hours on my feet.
[kf5o6f2] (score 2, diepte 0) Soak in epsom salt as hot as you can take, and also look into getting your feet fitted for proper insoles.
[kf5t34u] (score 2, diepte 0) do you have flat feet? you need shoes that force a curve on your foot.
[kf5ty3k] (score 2, diepte 0) Get a high compression deep tissue foot massager. I got one from homedics. It helps with cramping and plantar fasciitis. Been a server for 20 years. The foot pain can be unbearable! I feel for you. Look for shiatsu compression foot massager. It does wonders for me. Bed bath and beyond have them
[kf67d4c] (score 2, diepte 0) Ask a podiatrist. Or go to a reputable shoes store. 

You have high arches. I would suggest not wearing flat shoes like converse or vans without arched insoles.
[kf53780] (score 1, diepte 1) This was my thought too, insoles will definitely help a ton but also grab a lacrosse ball and roll your foot over it. This is a good video that shows you how to do it [Miofascial Massage](https://youtu.be/Wsj6HnQHAY0?si=CdXJiQch4YeBl1Cb)
[kf6kmv2] (score 1, diepte 1) That icing rolling works wonders.  Saved my feet. I hope you the best
[kf4j7k1] (score 1, diepte 0) Look into myofascial massage. The fascia can get bunched up right there causing pain. After getting an expert to work it out, get them to show you some massage you can do yourself to keep it in check.
[kf4rf3m] (score 1, diepte 0) I swear by the generic/more affordable version of Voltaren Gel. It’s been a savior for my foot pain. I stepped barefoot on a protruding point and have a small tear in the tendon sheath in the bottom of my foot.
[kf515r9] (score 1, diepte 0) you and  everyone else  should  wear compression socks .they are great for standing on your feet and will keep the  blood  flowing.
[kf52q9y] (score 1, diepte 0) Lots of plantar fasciitis posts, could be.


Gout is a culprit too. Could be uric acid accumulated in the floating bones of the foot arch. 

Only a doctor can diagnose..... Or if you have a way to test your blood. You want uric acid levels below 4.5mg p/ml 

Sorry ur in pain.
[kf7kxty] (score 1, diepte 1 OP) I’m a little worried that it may be gout related since my brother has it. His feet got super inflamed though when he had an attack and I haven’t gotten that, but who knows. I’ll definitely get it checked out with a doctor. Thank you!
[kfbqt6d] (score 1, diepte 2) It's a painful experience for sure. Your brother has probably told you... The inflammation caused by gout is painful enough but the uric acid crystals serrating the tissue in your joints, that's the mother fucker.


Life style changes are the main fix..... Whatever is putting your body into an acidic state is promoting the production and accumulation of uric acid..... 

Some people can drink and not have gout flares, but if they eat the wrong thing... Boom.

Every body is different.....


The good news.... Colchicine... And allopurinol. Are medicines that can help regulate the uric levels..... Allopurinol taken every day to prevent.

Colchicine, to help during a flare..... This shit will take the pain from "dear God kill me" to ' I can walk on my own, blessed be. "


Maintain a healthy body ph.

Sorry you're hurting fam.

Be well!


Also black cherry juice is helpful for gut health.


It allllll comes back to gut health.
[kf53w2o] (score 1, diepte 0) Get some better shoes or insoles to help. If you have an SO, ask them to massage your feet every other night. Or you can do it yourself
[kf56phh] (score 1, diepte 0) Fot massage
[kf5m5xl] (score 1, diepte 0) See a doctor, but if you find that it’s nothing serious, order a lacrosse ball off the internet. 

When you get home from your shift, sit down watch tv and roll that muscle out by stepping that part of your foot onto the lacrosse ball and rolling back-and-forth in the direction the muscle is going.

Doing this and just staying hydrated, should help with cramping and loosening up the foot muscles.

You were on your feet all day and you need to take steps to make sure you’re taking care of your body while you do this kind of work.
[kf5umch] (score 1, diepte 0) Have your feet always been on the flatter side or is this a new thing
[kf62pdb] (score 1, diepte 0) sounds like the other comments saying plantar fasciitis have nailed it on the head. i’ve been a server for 10 years and never had an issue until i got pregnant and now i can barely walk when i wake up in the morning because of the foot pain. get some good supportive shoes and some nice solid inserts for your arches 😊 it’ll change the game
[kf638qy] (score 1, diepte 0) Adding to say plantar fasciitis. Get to your local sports or outdoor store buy some super feet inserts
[kf6w5cr] (score 1, diepte 0) Get shoes that fit you. You could be crunching your toes to hold your shoes on or various other things.
[kf7fyj7] (score 1, diepte 0) I’ve had this problem on and off this past year. What I always do is find a hard object that’s got a round edge and is smooth enough I can rub my foot on it and basically give myself a massage in that area. Usually works pretty well
[kf7fz97] (score 1, diepte 0) get a tennis ball and roll it along the lines of the aponeurosis and the mobilizen the calcaneus
[kfa1oby] (score 1, diepte 0) Get some insoles from a professional. Probably you're walking a little off balance or putting to much pressure on the side.

Doing some yoga can also help strenghten your feet if the pain goes away.

=== THREAD 1g36f9y ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2024-10-14  SCORE: 11  REACTIES: 41
TITEL: Help!  My feet hurt sooo bad 
POST (source_id=post):
I limped all night tonight. What shoes or insoles are really fantastic?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lrtqu46] (score 13, diepte 0) Hoka Bondi. They will save your feet. Expensive but worth every penny. I won't wear anything that isn't Hoka after finding them a couple years ago.
[lrtpyjv] (score 8, diepte 0) I haven’t found any insoles that I like but sketchers have been a life saver for my feet
[lrtyy33] (score 6, diepte 0) Old fart advice here. First of all, as everybody else has said, invest in decent shoes. You'll never get me out of my Skechers again, one eighty dollar pair will last you much longer and be cheaper in the long run than multiple pairs of Walmart discount crap. Second, buy a foot bath and some Epsom salts and soak your feet every night for at least fifteen minutes. Not only will it help with the aches and pains it'll soften your calluses. Start now when you're young and maybe you'll avoid some of the long-term effects of folks who've spent their lives on their feet.
[lrtwtnv] (score 4, diepte 1) I was hesitant at first, but the Hokas are worth the price!
[lrtyw24] (score 3, diepte 1) 1000% agree, they’re so hideous but they’re absolute game changers.
[lrtqw29] (score 3, diepte 0) Superfeet insoles
[lrukkjb] (score 3, diepte 1) I'm not overweight and have been struggling with feet issues for the past 3-4 years. Morton's neuroma and tiny corns. A lot of my slender coworkers also have sore feet.
[lrtyt0h] (score 3, diepte 0) I loved my black work Skechers when I worked at the restaurants. I even wore them more than I wore the Crocs non-slip. Lemme see if I can find the exact ones I have. BRB with links!
[lrtzhri] (score 3, diepte 1) I’m back with LINKS!
[Here is the link to the same shoes that I have, but they have a LOT of Slip Resistant shoes, so make sure to check all of them out.](https://www.skechers.com/work-arch-fit-sr/108019_BLK.html)

[These are the work Crocs I have, but once again make sure you look at all of their work shoes.](https://www.crocs.com/p/crocs-on-the-clock-work-slip-on/205073.html?cid=001&adid=Shopping_Google_NonPromo_unisex_NULL_205073&CAWELAID=330004870001125122&CAGPSPN=pla&CAAGID=&CATCI=&adid=PerformanceMax_Google_us_Promo_x_x_x&gad_source=1&gbraid=0AAAAAD-5W7pGwJokKQ_QPvOIwbLoYokDv&gclid=CjwKCAjw3624BhBAEiwAkxgTOhRwnQSddgEOllxX64xup0P8abvdO7KnVS0XwYmilVgPD34bsi1arBoCwK0QAvD_BwE)
[lryqhky] (score 3, diepte 0) New Balance Fresh Foam X Kaiha Road !!!!


I had heel spurs, plantar fasciitis and seriously (kinda) considered having a peg foot because it was SO BAD.
I would get up after sitting for just a bit and could barely put pressure on my foot and had to limp my way around for a little while.

 I switched to these shoes and realized after a little while that I had no issues anymore!!!
[lrv2a66] (score 2, diepte 1 OP) The sketchers are crap for my feet. The shoes are fine but the insole is killing my feet
[lrw7ty4] (score 2, diepte 2) Super feet insoles have saved me, I have a pretty serious condition in my left foot that causes me a lot of pain and I work on my feet all day. These insoles are expensive but worth every penny
[lrvqpgx] (score 2, diepte 1) Night and day.
[lrv1asi] (score 2, diepte 1 OP) Not at all
[lrv19e1] (score 2, diepte 2 OP) I am not allowed to wear crocs, but the don’t have those sketchers in my size. Crap!!
[lrw82xs] (score 2, diepte 3) They have all kinds of different slip resistant shoes in the work category! Those are just the ones that I owned. But I definitely love a whole bunch of them. Try them! I even got a pair of work steel toe Skechers for my current job.
[lrven7b] (score 2, diepte 2) The Skechers looked like the ones I used, but I swear for the price (like $75?) they wore out too fast for my liking, like every 6 months or so my toes would start to poke out, and by 8 months I'd have to glue them back together.
[lrwguum] (score 2, diepte 2) They last me roughly a year.
[lruosm4] (score 2, diepte 0) Its your shoes. The wrong ones will cause you a thing called plantar fasciitis. Look it up. Take it from me, it feels like knives being shoved into the bottoms of your feet every time you take a step. Bought a cheap pair of Walmart kitchen shoes when I was young. Within 4 months I had this condition so bad I could barely walk. Took years of buying shoes specifically for it to get back to decent condition. I've bought crocs and sketchers exclusively ever since, and even then only specific ones. Make sure you get good shoes and replace them regularly. Not having the right support in your shoes will cause you problems from your feet all the way up your back. Take care of it now!
[lry44lo] (score 2, diepte 2) Are these your first work shoes?
[ls05qlc] (score 2, diepte 4) Maybe sketchers just not for your foot type. Some people just can't wear certain shoe brands. Possibly an arch issue?
[lrv4i7u] (score 2, diepte 0) I like Aetrex insoles that you can pick for your foot type and last a long time. Sketchers for the shoe have lasted the longest.
[lrwg0ds] (score 2, diepte 2) I think last time I got the insoles it was 8 or 9 days at most. But, still worth the wait.

Background: have had multiple ankle surgeries due to a high ankle sprain and foot/arch reconstruction as a complication.
[lrvg8md] (score 2, diepte 0) https://a.co/d/erteqYI

Best shoes I’ve purchased in my 23 years of serving.
[lrvgihw] (score 2, diepte 1 OP) Well crap, they don’t come in wide. I have tried buying the next size up but they never work because of my stupid ass bunion
[lrzbi8g] (score 2, diepte 2) Shoes For Crews have their own website. I’ve been buying them for years now. The cheap ones aren’t great. I buy the New Balance ones, and I buy the men’s because they make them wider. Also, I’m weird, I buy a slightly bigger size and put an insole on top of the insole that comes with the shoe. 

https://www.shoesforcrews.com/catalog/men-view-all
[lrwztri] (score 2, diepte 0) Skechers plus they have so many options
[lrz7cr2] (score 2, diepte 1 OP) Thx. I will check them out
[ls0m93u] (score 2, diepte 0) I’ve had shin splints and plantar fasciitis and I bought Adidas Boosts and they changed my life. I put in Profoot heel inserts in and it feels like I’m walking on a cloud. Downside is they aren’t non slip and they are expensive shoes. I try to buy them on Stock X because they were a little cheaper and the all blacks were hard to find.
[lsbg6ir] (score 2, diepte 0) Foot care routine was everything for me. Your feet will swell up to a size larger during a long shift. 

In addition the shoes, consider post shift treatment. I bought one of those $20 foot tubs that you fill with cold water. Add epsom salts and soak for 20 minutes post shift.
[lrv1le7] (score 1, diepte 1 OP) I will try these. Thx
[lumfr0b] (score 1, diepte 2) Maybe the floor is the problem.
[lumrpw0] (score 1, diepte 3) Every restaurant I've ever worked at has concrete floors.
[lrz9kk0] (score 1, diepte 3) Every time I see this subject comes me up, I see people saying Skechers aren’t as good as they used to be.
[lrv14uv] (score 1, diepte 1 OP) I’m old, but new again to the industry. I have a pair of sketchers but the insole is crap. I have tried 3 different replacements but no luck so far
[lrvece9] (score 1, diepte 1) How long do the Skechers last you? I was buying a new pair every 6-9 months, and my feet hurt if I didn't replace the insole...
[lrv0z85] (score 1, diepte 1 OP) I’m trying, I have a pair of sketchers. The insole is horrible, I have tried 3 different ones to no relief
[lrz7dp4] (score 1, diepte 3 OP) Yes
[lruqjp2] (score 1, diepte 0) Hoka Bondi as someone else mentioned. Pair them up with insoles from PCSole. Changed my life.
[lrvdj0r] (score 1, diepte 1 OP) I have sketchers and just bought a aetrex insole. Here’s hoping!  How long do they take for shipping typically. Website says 10 days
[lrwokr5] (score 1, diepte 0) For a more formal shoe, you can't beat Clarks
[lrx9ykc] (score 1, diepte 1 OP) I’m trying my sketchers insoles again tonight
[lrx5n5q] (score 1, diepte 0) Birkenstocks makes insoles. Buy them. You will love them. I pair mine with Doc Martens and my feet NEVER hurt anymore.
[ls82zem] (score 1, diepte 0) skechers!!!!!
[lst7qbo] (score 1, diepte 0) Crocs. They’re cheap like 50$
[lrtwtsa] (score -6, diepte 0) Arr you overweight? I've been doing this for 10 years and the only time my feet hurt was when I was 40 lbs overweight. Lost half it and feet don't hurt anymore

