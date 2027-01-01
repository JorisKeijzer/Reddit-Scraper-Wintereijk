# Label-batch batch_0404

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
Schrijf het resultaat naar `batch_0404.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 3zbj25, frip9m, cw6fhd, 16g88r3).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3zbj25 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2016-01-03  SCORE: 36  REACTIES: 30
TITEL: Review: Trickers Superdenim Black Cordovan Captoe Boot
POST (source_id=post):
EDIT these are indeed calf.. Not cordovan. Thanks guys. 


First off, here's a quick album of the shoe on me after a week of wear.
http://imgur.com/a/cslO8

And the product link:
http://www.superdenim.com/brands/trickers/tricker-s-x-superdenim-cordovan-boot-black.html

Delivery and condition was perfect, except Import Duties were $67.  A bit of a shock, to be honest.  I really wish there were more US dealers.

Not a single issue to be found out of the box.  I prefer the more rugged look of the leather laces, thus the switch.  I've gotta say, given the mixed things I've heard about Trickers cost/quality ratio in the last couple of years, I'm impressed.  I can't imagine having a higher quality pair of boots in hand than these.  Really impeccable stuff.  Thick leather.  Great eyelets.  Amazing sole work.  Good clicking.  I'm a fan of the Dainite sole, although on hard flooring, grip isn't much better than leather.  I think I just really love the look of Dainite on black boot.  With that said, these aren't the most versatile fashion boots.  They're primarily going to be worn with jeans.  I have a grey tweed suit that they pair very well with.  Other than that, I wouldn't try dressing these up.  They're country boots of course.  I have 2 other pairs, so I don't need these to work with every outfit.

Sizing: I wear a US 7 to 7.5 in 1K mile boot.  I'm an 8E in Allen Edmonds Park Ave.  I wear a 9.5 in Nike Frees.  I ordered these in a 7UK and the fit is pretty much dead on.    Keep in mind, I wear REALLY thick socks with these.  They are somewhat narrow in the toes on my right foot, but I fully expect the leather to stretch slightly here.  If not, I plan on switching to somewhat thinner socks once they break in.  

A word to the wise.  These are by far the most uncomfortable and stiff boots I've ever worn out of the box.  It took maybe a week for my 1K's to break in.  These will likely take a month.  The first wear, I could only stand an hour before my upper ankle and bottom heel started to burn.  The leather on these is just so insanely thick and stiff out of the box.  I was worried after the first wear, but after a week of off and on wear, I'm able to wear them for 4-5 hours at a time without much pain.  I predict in 2-3 weeks I'll be able to get through a full day in them.

Verdict: Highly recommended.  This particular boot is very similar to something Viberg would do, I feel.  For the right price, it's comparable to Viberg at a slightly lower price.  Although, US peeps should do their homework on the fees.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyktglx] (score 7, diepte 0) These are fantastic, that said I don't understand the Viberg comparison. Do you mean in terms of quality or aesthetic? 

Maybe it's me, but I will always view the contrasting welt as a Trickers thing even when other makers do it.
[cyksdti] (score 6, diepte 0) Hah, $67 in import fees. Canadians can only dream of that. Here they would probably be hit with close to $300 in fees depending on how they're shipped. You're lucky.
[cyksktg] (score 6, diepte 1) 33 percent plus 10 dollar handling fee for Ontario residents. 

It's insane.
[cyktfgg] (score 5, diepte 0) I'm confused, your album title says calf but the website says cordovan?
[cyktnfv] (score 3, diepte 0) Are you sure these are cordovan and not calf? Because they definitely look like calf. You can see grain structure on the shaft in all the photos, and microcreasing across the vamp. They also just don't look like shell. Is this an instance of them using Cordovan to mean something other than shell? 

That said, they do look great.
[cyktjau] (score 2, diepte 2) That's Canada Post. If it's UPS or FedEx, the brokerage fee is another 30%.
[cykzkrr] (score 1, diepte 3) Huh? Ive only ever been charged the 30% by Fedex. Ive never heard of 60% total before.
[cyl3dn9] (score 1, diepte 4) I've been hit with it before. They charged me the same for brokerage as what they had to front for import fees.
[cyl43rv] (score 1, diepte 5) That's insane. What was that on?
[cylgj9p] (score 1, diepte 6) It was on a made in USA leather bag about 4 years ago. I couldn't believe it.
[cykyi76] (score 1, diepte 1 OP) My mistake
[cyllu3v] (score 1, diepte 1) Even when other people do it I think Trickers contrasting welt always looks best. Not sure why.
[cykxslc] (score 1, diepte 1) I agree that it doesn't particularly look like shell. I looked for a couple other Tricker's x Superdenim cordovan boots like this [one in navy,](https://www.reddit.com/r/goodyearwelt/comments/3xcz7m/review_trickers_x_superdenim_cordovan_boot_dark/) [mahogany](https://www.reddit.com/r/goodyearwelt/comments/3tzz5q/trickers_x_superdenim_burgundy_shell_cordovan_boot/), and [these black derbies](https://www.reddit.com/r/goodyearwelt/comments/2d9eaj/trickers_x_superdenim_black_shell_cordovan_blucher/?ref=search_posts). The matte vs glossy finish is across the board but none of them look quite like these. It's priced £150 more than their other boots and the others look more like cordovan, so it *should* be cordovan.  But it might not be, which would strange.
[cyky0q6] (score 1, diepte 1 OP) Yep. I'm mistaken. Calf indeed.
[cyl9dgt] (score 1, diepte 2) Hey man, regardless of the leather mislabeling, these look like great boots! The leather laces are also a good choice. Are they still superdenim and the product page is no longer listed or is it from somewhere else?
[cyl9poe] (score 1, diepte 1) Shell is a bit shinier as well.
[cykxujv] (score 1, diepte 0) Is it just me or does the creasing on the shaft in pic 2 look more indicative of calf creasing instead of shell?
[cyky12l] (score 1, diepte 1 OP) You're correct. They're calf. Sorry.
[cykybht] (score 1, diepte 2) But the toes look cordovan...man
[cyl23cc] (score 1, diepte 3) > But the toes look cordovan

Eh, not really. In pics 1, 3, and 4 you can see creasing across the vamp where they pronate.
[cyl69y2] (score 1, diepte 3 OP) 100 percent calf
[cylmr35] (score 1, diepte 2) Why are they called Cordovan on the website?  This is the first time I've seen something called cordovan that wasn't shell but also wasn't anything resembling a #8 color.
[cyln81b] (score 1, diepte 3 OP) I linked the wrong item. They're calf.
[cyls6w4] (score 1, diepte 4) Oh ok
[cyl1vtj] (score 1, diepte 0) If these are from Superdenim they should be Cordovan. 

I just bought Calf ones from [Coggles](http://www.coggles.com/mens-footwear-boots/tricker-s-men-s-toe-cap-dainite-leather-lace-up-boots-black/11061818.html) for £385. I know [End](http://www.endclothing.com/gb/brands/trickers/end-x-tricker-s-toe-cap-boot-m7770-bcl.html) also had some calf ones for £390. 
[Pediwear](http://www.pediwear.co.uk/trickers/products/8193.php) had cordovan ones at £479

If you paid Superdenim prices I would urge you to contact them as the prices are reflective of cordovan markup. Am I missing something here?
[cyl2co4] (score 1, diepte 1 OP) I provided the wrong link
[cyl3j36] (score 1, diepte 2) Ah ok gotcha. Anyway, awesome pickup. I'm waiting on my similar pair from coggles. Why did you choose black?
[cyl3t0m] (score 1, diepte 0) These look great, wear them in good health! 

I'm always a bit torn with the versatility of black boots. Some days I think they'll go with everything, others I struggle to think when I'd wear them.
[cykxy9s] (score 0, diepte 0) I think you might have been overcharged on customs. Ankle boots carry a tariff of 5%. When my Islays came, assholes DHL asked for 10% initially. If you haven't yet paid (whatever the shipping company) then ask them to reexamine the charge.
[cyl69gl] (score 0, diepte 3 OP) I don't have any black dress shoes.

=== THREAD frip9m ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-03-30  SCORE: 17  REACTIES: 30
TITEL: Helping my mom who experiences intense foot pain transition to minimalist shoes
POST (source_id=post):
My mom, 55, has been super active her whole life but starting about 5 years ago began to develop pain in her feet, legs, back and neck. The pain first started to occur when she was playing tennis, an acitivity with jerky and high velocity foot movements, then also dealt with pain while running. The pain became so bad 4 years ago she stopped exercising and saw quite a few doctors.

The doctors all diagnosed her problem as flat feet (she has absolutely no arch) and suggested her to get orthotic shoe inserts, wear shoes at all times, be barefoot as little as possible, and buy very supportive and firm shoes which don't allow the foot to move on its own. Since then she has had reduced pain overall in her body through daily activities, but she still cannot exercise at all without hurting throughout right away. To me, this seems like a bandaid on the wound which isn't addressing the real underlying cause.

I bought her vivobarefoot stealth IIIs with their sale for an early Mother's day gift and had her open it early (I couldn't stand to hold out giving her a potentially life-changing present). She walked around w them on for a bit and doesnt mind how they feel. She will start to go on some walks with them in the next week or two.
 
--

I have some questions:

Could it be a better idea for her to transition to barefoot shoes with a brand like Altra which provides greater stack-height / cushioning than Vivobarefoot?

Could it be a bad idea to invite her on some barefoot runs with me in the near future? She has laughed at my barefoot running before and is insistent that she can never run again.

Does anyone have experience or advice related to helping someone with foot / leg / back pain transition into minimalist shoes to relieve said pain?

-- 

Thanks so much~

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[flw0drz] (score 8, diepte 0) I’m a nurse and wear Altra at work, but when I walk for exercise I still overpronate. The altra are great for the hard floors and long hours, I don’t have back pain and less hip pain. I prefer my Merrell Vapor Gloves when I exercise. Those just happen to be the thinnest soles that I currently have, I think I’d like to try other minimalist shoes. Who am I kidding!? I want ALL of the minimalist shoes!

 If I am going to be on my feet over 5 hours I wear Altra, or Keen if I am on rocky/wet trails.

https://youtu.be/XfAJa0yNliM
 

This video helped me a lot
[flw0kvh] (score 5, diepte 0) This is just a copy paste of a comment I added on before.


I honestly had the worst ankles, waking up and walking with huge supination and no arches. I sprained my ankles at least 8 times each playing basketball as a teen and now I’ve paid the price. It’s been hurting for YEARS and I ran into barefoot and went deep in. I started wearing them to the daily and wore it behind the bar I worked at. No lie, the first 4 months was tough, as in every step I took, I can feel the ground and how hard it actually was for my feet. Couldn’t even run the first 4 months and when I started to run, it could barely be long due to the pain. I almost gave up . But I kept going and I’m about a year in and my supination pain has reduced drastically. I had to warm up my ankles everyday just to walk normal but now I ca wake up and start running right away if I tried. It is def a long grueling process but it worked for me and I am grateful for it! This is just my testimony !
[flw0y94] (score 4, diepte 0) I have a lot of experience, my main suggestion is that its worth evaluating and improving the way the different pieces work before really getting into minimal footwear.  That's because minimal shoes will strengthen that stuff that is working, but if the big toe isn't working, and the arch isn't working and so on - then you'll be further building strength in whatever compensations she's been doing to date, not making new function thats currently absent.

There's nothing inherent in minimal shoes that will re-introduce big toe function if it doesn't exist, or arch function etc. The fastest, safest and most reliable way is to assess which pieces are not working, and improve them before asking so much more of those parts of your body all of a sudden - even in small doses.  Its really easy to put your foot over its limit when it has low capacity.

I've been collecting a lot of stuff that's helped me over at /r/FootFunction - maybe some info there you can help?

Depending on her particular limitations, its hard to say which shoes might be best.  In general I'd say the less/thinner the better, but if she's on her feet a lot that will likely be too much - and Altras may be suitable to manage that while introducing more toe splay and zero drop, if those are both new aspects of footwear that she'll need to adapt into over time.  The zero drop in particular, acquiring comfort there for awhile I think should be a priority before trying for less support.

As for a first thought on an exercise, if the feet are flat but have some motion in there, something like this short foot routine might be good:
https://www.youtube.com/watch?v=9puHjMvnjdM

The idea would be to do that for a couple minutes a day - working up to as much time as comfortable.  If the foot is stiff, I'd suggest gently rolling it daily on a tennis ball or lacrosse ball to start to get a little bit of movement in there - and then move into that short-foot routine, or something similar called arch domes.

As for running, I would advise against it in the short run.  Its certainly possible to get that going later, but would suggest that a certain minimum of improvement in arch and foot function, along with hip rotation, be satisfied before doing so safely.  I'd also say that sufficient hip rotation is the key to all this, that is the 1st prerequisite for the feet to do what they should - and when the hips are taking their fair share, that's often a way to take back forces that have been overloading the spine instead.

Here's a way to check hip internal rotation, if there's not much of that range and control, it would likely be a good top priority to consider making improvments:
https://www.youtube.com/watch?v=x3UpWLOZCNY
[flw3czt] (score 3, diepte 1 OP) I think I'll get some Altras for her instead. 

My mom *power * walks everyday for exercise and I'm guessing she overpronates as well. Has that exercise alone helped you walk with better form or do you do others as well?
[flxhsz6] (score 3, diepte 4) I'll make a note on this and say if you have really bad pronation issues and wear very cushioned shoes, you can get accustomed to not noticing how you step, etc. but with minimalist shoes (I have Vibram four-toe etc.), you very easily can notice pronation and attempt to correct it.
[flw9b2y] (score 3, diepte 2) Hip capsule CARs = controlled articular rotations are a good way to start getting some control through whatever existing movement is there today, there are many variations in here, but you'd just pick 1 at a time:
https://www.youtube.com/watch?v=xOeV_3wvyOE

And another variation, I'd usually suggest starting by moving 1 leg at a time:
https://www.youtube.com/watch?v=vZBm1dWXmc8

The idea with CARs would be to pick one of those each day, and explore gently for a few minutes, more duration is not better when starting out.  Over time you can ramp up the intensity as comfort and strength allows.  The goal with all these suggestions would be to complete the movement in pain free ranges of motion, although some discomfort and cramping is usually ok.

To make improvements in controllable range of motion, here's a common setup to start improving that:
https://www.youtube.com/watch?v=kBX5a6ElnWI

As long as comfortable, thats the kind of thing you would start gently 2-3x per week, and follow it with the CARS.  Doing the CARs in the background in small doses will adapt your hip, allowing you to put more force into the improvement, in a way that betters hip capacity incrementally.

If she already has a bit of internal hip rotation, or after that setup becomes less challenging - there are other progressive setups that would become more suitable, and I can make suggestions there if you're interested.  A lot of the stuff I've learned about feet and gait stem from training and experience I've had with FRC = functional range conditioning.  They teach CARs and related concepts in a class called Kinstretch - and every setup has a way to regress or progress it for each individual.

As an example, after a bit of hip rotation comes into play, you can look into adding a full hip CAR - here's what that might look like even if you were older, or had very limited mobility:
https://www.instagram.com/p/B3ZgQIrpcRQ/

Here's a few things for someone just starting out with general mobility, I'd strongly suggest starting neck/spine/hip movements together, its a couple minutes on each per day, so its not a huge time commitment.  The value comes with the small doses on a regular basis. 
https://www.youtube.com/watch?v=J1qhikYQqGM


I've been collecting some examples of these concepts in /r/Kinstretch - that may give you some idea of what the approach is like.  Normally if you were actively pursuing this type of improvement I'd suggest trying to locate a local class, or a coach who could work with you in person.  For most people right now, thats not an option.  But there are some structured online courses that can sequence you through, no matter your starting point, and that may be something to consider - especially if they incorporate individual evaluations, even with a webcam that can be useful to more quickly identify someones weakest links specifically.
[flxa8ph] (score 2, diepte 3 OP) You say "when I started wearing them instead of minimalist shoes my issues came back." Do you mean when you started wearing Altras your issues came back? Or would Altras be helpful for her as a first stepping stone to reduce her pain?

She is always keeping herself busy all day long and walking around so I imagine she couldn't start with an ultra minimalist sole like Vivobarefoot without serious pain. It will take some adjustment.
[flxmhr0] (score 2, diepte 5) Yes! What u/yagirlhunter said!
[flygfmb] (score 2, diepte 6) 💁🏽‍♀️ so my father-in-law was told by a local shoe place to get Hokas for his pronation and plantar fasciitis 🙄 he did it and wonders why he's still in pain after I sent him multiple articles on zero drop and how it works to help it. Some people just don't want help lol
[flylb4t] (score 2, diepte 7) I was going to try Hokas because they were the shoe du jour with the nurses and doctors at that time. I am super glad that the salesperson redirected me to Altra. Even Altra doesn’t give me quite enough sensitivity when I am exercising.
[fm0qxdv] (score 2, diepte 8) Yessss good thing!! You could go on Altra's site and filter the shoes by thickness? I do this and it's helpful! Another option you may like is Xero Shoes? They have minimalist sandals, sneakers, etc. or Lems?
[fly9n4w] (score 2, diepte 7 OP) Okay got you got you. Thank you for all the info, i might come back to you later if any more questions arise.
[flw0lwz] (score 2, diepte 0) Hey there! So I have a very bad knee and because of it, a bad right hip and now have partial scoliosis and intense lower back pain. Since switching to zero drop shoes (only wear them), I have little to no pain. I wear the Altra Timp and LOVE the cushion. Still zero drop while not too minimal. The lack of support/cushion can cause her more foot pain? I'm flat footed and put a lot of weight on when I walk because of it, and the cushion has helped immensely with this. She definitely needs to transition. A few hours a day max until she can wear them for a longer period of time. Look up some articles/sites on zero drop with flat footedness. Inserts are definitely not helpful and like you said, are a bandaid for a larger problem. If you look at images of the body when normal shoes are on it versus with none (zero drop), it's crazy the difference you see. Show her this info online! 🤗 

P.S. if it's too late to do the vivobarefoot return, you can get insoles that are flat lol just add cushioning. REI sells some. I actually bought Vivobarefoot boots when I started wearing zero drop and man... They hurt. So the cushion helps! Spent more than $150 on them and couldn't sell them, so did the next best thing 😬 

Hope this helps! Let me know if you have any other questions!
[flw3msl] (score 2, diepte 1 OP) I think I'll do the Vivo return and get some altras right now.

Do you have any articles or pictures that you know of that were particularly convincing or eye opening to you? I'd love to share them w her.
[flxapch] (score 2, diepte 0) Have you considered something like [CorrectToes](https://www.correcttoes.com/) ?
[flz72y1] (score 2, diepte 0) Two products that really helped me: Yoga Toes and Correct Toes. Correct Toes can be worn while walking and strengthen the foot muscles and are a healthy alternative to stiff orthotics that immobilize the foot. Yoga Toes are worn while sitting down or doing exercises with for short periods of time. Check out the Natural Footgear website, which explains the science behind barefoot. They have videos of exercises to strengthen feet and recommend shoes of different brands that are healthy for transitioning to barefoot shoes. I first tried Topo Athletic sneakers to transition to barefoot shoes, the mm height of heel raise is very low, but made transitioning easier. Now I wear Xero shoes or Luna Sandals only.  When physical therapy offices are open again, after COVID, I suggest she goes to see a physical therapist about the pain. They can evaluate her gait, symptoms and figure out why she is in pain. I do not have flat feet, but had terrible foot pain and calf pain and I have been to podiatrists who suggest things like you mention. Physical therapists are all about how to get people stronger and moving without pain. They studied how the body moves and how pain in one area can be caused by weakness in a different part of the body. I went to physical therapy for my foot and leg pain and it made all the difference.
[flx1551] (score 1, diepte 2) I have to focus on rolling my weight on to the outside of my foot to balance the weight/movement. I wear minimalist shoes to do my little mom version of power walking. Just previous to current global circumstances I also walked on sand barefoot and could check my footprints. I wear more cushioned shoes the rest of the time, we have ceramic floors at home and, of course, hard floors at the hospital (bizarrely I am out of work due to a lifting injury).

Due to my 13-15 hour shifts I, like most hospital healthcare workers, have always been hyper aware of footwear.  While I was still wearing more traditional shoes I started walking my dog while wearing minimalist shoes. I went to try on Hoka‘s and the sales person talked me into trying Altra, I have so many pairs now, but when I started wearing them instead of minimalist shoes my flatfoot/pronation issues came back more than ever. My goal is minimalist shoes all the time and, hopefully, a far less physical job.

Oh! And I was warned zero drop would be extremely painful if I did my full walk, but I had been walking around in minimalist shoes on my days off, so I didn’t have a break in time. YMMV, or YMMMV

This is getting long, sorry, but I didn’t really answer your question fully about what I do. I focus on my footstrike. I do the calf lift in the video. Those two are 80% of my issues. I do yoga and tai chi, I do those barefoot. My hip issues give me instant biofeedback, I’ll feel the sharp pain, focus on my foot, walk around a bit, and the pain disappears.
[flxj8bj] (score 1, diepte 4) Altra was/is wonderful and, yes, got me very excited about exercise again.  I initially thought that Altra was the 100% solution for me, I bought many pairs after I had been walking 4 days a week in minimalist shoes for about 6 months. My pronation and hip pain came back after wearing Altra only for one year.

For me, only minimalist shoes truly address the problem. I still love my Altra, with individual toe socks for optimal foot splay, for all day long comfort. The Altra address my leg, back, and neck pain. I thought that I would not need to go back to minimalist shoes and just use Altra, but I found that I need both to keep myself moving how I want to move. The hip pain got super intense from flat footed ness with the Altra, and then I had new low back pain, too! Eventually, I want to be able to ice skate and ski/snowboard again. The pain had gotten too bad for those. 

I think that a big hurdle for you is what I think of as patient education? You can tell a person all day long a solution, but it is useless if it isn’t aligned with their goals for themselves. Since I have to “sell” ideas to people that don’t want to hear them, I rely on teach back methods. Gather info and ask her to tell you what it says. That initial period will be painful.
[fly2l77] (score 1, diepte 5 OP) I'm sorry, I don't quite understand: you say the "Altra address your leg, back, and neck pain", and then a bit later you say your "Hip pain got super intense with altra" plus they caused "new low back pain."

Do you mean that Altra's are good for all day comfort and casual walking because of their cushion, but when exercising, they don't help with showing you your incorrect form, gait, or pronation? In that case, I'm guessing it'd be ideal to have two pairs of shoes: an altra-type for all day walking, and a true minimalist-type for exercising.

I'm guessing the more important aspect than minimal shoes is the exercises you're doing and the changes you make in your movement / lifestyle. Quick fixes like "buying a new type of shoe" to make your pain go away rarely work on their own.
[fly6qsi] (score 1, diepte 6) You have the gist of it.  Plus I seriously think that you have more genuine knowledge about barefoot running than I do, it just seems that anecdotally I may have similar issues to your mom. 

Working and daily I walk, stand, walk, stand, crouch,  sit, walk, stand, on and on... the zero drop and natural toe of the Altra keep me aligned. In a typical shift I get 11,000 to 19,000 steps over 14 hours. 

 Getting my exercise I try to get 10,000 steps (and stretch, and strength) in one or two hours.  Altra was too soft, and  from inattention, laziness, and fatigue my feet rolled badly, with all the ensuing injuries.
[flylroq] (score 1, diepte 8) You bet! Good luck, and you inspired me to workout and walk/jog today!
[flxhlgi] (score 1, diepte 2) She can most likely go to a local running club/shoe store and they have treadmills to test for a running issue (pronating, etc.) That's what I did when I bought my Altras!
[flw3iln] (score 1, diepte 1 OP) It's great to hear your testimony. I'm concerned because my mom has the orthodic shoes which reduce her pain temporarily and if she starts to deal with pain in the zero drop shoes she will want to switch back immediately. What are some things I can do to encourage her to keep holding out for better results?
[flw4ye4] (score 1, diepte 2) Honestly, i couldn’t find any way to get better. I tried everything. Acupuncture actually did help but was only temporary. It was just my will to fix my ankles is what drove me to stick thru the pain. I read more stories of other ppl and that gave me motivation. It was weird, it was pain from running or long walks but one day I was just doing it normally and running and it dawned on me. I wake up and I can walk with no supination . Remind her that the pain is from building muscles in your foot that you haven’t activated in a long time.
[flxbrhh] (score 1, diepte 2) Yeah! Let me dig and send them! I was going to last night but was literally about to fall asleep lol
(5 reacties met lagere score weggelaten)

=== THREAD cw6fhd ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-08-27  SCORE: 41  REACTIES: 30
TITEL: What shoes are best to start transitioning? None. No shoes at all.
POST (source_id=post):
I'm seeing a lot of questions on here lately about the "transition" process going from padded, structured shoes to minimalist and barefoot. For those of you who've already posted that question you may have noticed a lot of answers saying "take the shoes off." Here's why so many of us say that:

**How to transition with minimalist shoes**

* Take it slow
* Increase your distance by a small % each week
* Read up on running form and watch videos on it really devoting time and attention to them
* Focus consciously on form with every run
* Go slower than you think you should
* If you push yourself too much you could end up with calf pain, top of the foot pain, achilles tendon pain and all kinds of pain
* How do you know you're pushing yourself too hard? Usually because you got one of the types of painful injuries above
* Rest up for weeks or even a month or more if you get any of those injuries (however long it takes) before trying again and repeat this whole list from scratch

**How to transition with no shoes at all**

* Run barefoot *on concrete* as far and as fast as you want
* If your form is off the skin underfoot will really hurt and force you to stop
* Next time run more gently on your feet so they don't hurt

Notice how much *simpler* the unshod method is. I'm terrible at knowing what "listen to your body" means for everything except unshod running because it can't be more obvious: your feet will sting if you're doing something wrong. It's crystal clear communication saying you're done running for the day.

The damage you could sustain going unshod will be quite literally skin-deep. Blisters heal remarkably fast underfoot (that's evolution for you). Your skin will force you to stop way before you're allowed to continue bad habits that over the long-term can cause worse damage further up the body.

You don't have to worry about going slow or keeping your miles low: the skin underfoot will instantly and perfectly limit you. Do you want to run more miles and faster? Learn how to be more gentle to that skin underfoot so it'll allow you to do that.

You don't need "tough feet" to do this. In fact, I always appreciate the opportunity in the spring to get a form refresher after a winter in shoes softening my feet. That extreme sensitivity will teach you more about fast, safe, efficient running form than any text description (this one included) or video. Your feet will get tougher over a long period of time. I'm talking a year or more. If you pound your feet hoping to "toughen them up" in a shorter timeframe you'll gain nothing but beat-up feet.

If you're able to run many miles *on concrete* totally barefoot without skin discomfort you will have learned how to run your best. It's that simple. There will be no doubt that you're running with optimal efficiency and safety. In any kind of shoes no matter how thin or flexible it's always guesswork. If I've been doing a lot of training both in footwear and unshod and feel like I might be developing an injury I switch to 100% unshod. It's now my "safe" mode because my skin will alert me immediately of damaging/inefficient movements like a canary in a coal mine.

This is also why I post a weekly Friday thread encouraging people who haven't gone unshod yet to try it. My main regret is I also "transitioned" using that first method in minimalist shoes. I wasn't getting injured *as badly* as I was in padded shoes but I was still getting injured and my running wasn't improving at all. Once I took off the shoes and learned how to be gentle with the ground focused on finesse not force the long miles unlocked. That's what I want for everybody else: to find those running cheat codes that allow you to go do long miles so effortlessly you'll wonder why you ever tried so hard in the past.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ey8tinv] (score 9, diepte 2) This Thursday is my big day—gunna start running again after 6 years out AND doing it totally barefoot!  So this post and your comment is really giving me the boost I needed.  Thank you.
[ey8pzq7] (score 8, diepte 1 OP) > Even with my merrell vapor gloves or vff kso evo, there's be rocks that manage to send discomfort through that sole..so i know it would hurt if my foot were to land on it while unshod.

I hear you. I recognize that fear and how it was spurred on by the pain I used to feel landing on a rock in thin Vapor Gloves. My conclusion was "if it hurts that much in shoes I bet it'd cause serious damage unshod!"

Turns out that's simply not true. When I first started unshod and I'd land on a rock I didn't see it didn't hurt any worse than it did in VGs. I stopped whenever that happened to inspect my foot. I was sure I'd find a horrible, bloody mess.

Nope. Nothing. Maybe some slight evidence of surface abrasion but that's it. Then the pain went away within 10 seconds. That's one hell of a feedback system we've evolved: instant discomfort, skin that's tougher than you'd think and the pain goes away quickly. A constant reminder to watch where you're stepping and step light so next time you step on a rock you didn't see it'll hurt less.

Eventually what I learned is even after 42 years in shoes that skin under my feet is remarkably puncture-resistent. Now at 46 after having run a couple unshod urban marathons and lots and lots of unshod miles my skin is *still* not good at handling abrasions. If I over-stride or push off too forcefully then after just a few miles my skin will hurt. Scraping it on the ground is not what we evolved to do. Unshod teaches you to stop scraping your feet and when you do that you're also running most efficiently rather than scrubbing all your momentum in front of you or behind you.
[ey8v9az] (score 8, diepte 5 OP) I'll tell you what I live in fear of: bad old habits creeping back into my form. Shin splints. Twisted ankles. Legs feeling like lead after 5 slow miles. Unshod has freed me from all that.

If you step in dog shit your foot will have dog shit on it. You can wash it off. That's the extent of it. If you don't want to deal with that (and I'm not trying to be flip in saying this) then watch where you're stepping. First time someone told me that bit of advice I was offended, thinking they were making fun of me. But it's solid, great adivce: watch your step.

When you're running no matter what's on or not on your feet you should watch your step. Be mindful and aware all the time. I don't listen to music and no longer try to "zone out" while running. It's an active, alert, mindful process and it's awesome that way.
[ey8sgqu] (score 8, diepte 1) > Even with my merrell vapor gloves or vff kso evo, there's be rocks that manage to send discomfort through that sole..so i know it would hurt if my foot were to land on it while unshod.

Stepping on something sharp is never gonna not hurt.

That said, within a very few unshod sessions (two? three?), your nerves will acclimate to the sensation and you will not be as bothered by them.  Your feet will also firmed up a little to make the process markedly less painful.

Add in a little unshod conditioning and your VFFs will feel bulletproof :)
[ey906e4] (score 6, diepte 9 OP) > you are telling me that going barefoot will actually make this happen naturally!?

Exactly! You got it. If you're pushing yourself too hard your feet will hurt. Solution: stop pushing yourself too hard.

I'm a firm believer that most people's problem is the exact opposite of "lazy." We're all trying too damn hard too much of the time. We're a workaholic species. But if you're doing it wrong then doing it harder just means doing it wrong with greater effort.
[ey8wjqh] (score 6, diepte 1 OP) Grass is a bad idea:

* If there are sharp objects in there you can't see them to avoid them
* It's a lumpy surface and if your feet and ankles are weak from a lifetime of shoes you could twist an ankle
* It feels deceptively "soft" so you aren't encouraged to run with safe, efficient form just more over-striding and inefficient pushing/pawing back

Forget the whole idiotic notion that hard surfaces have anything to do with injury. In all the decades of research done trying to find that link they've found nothing. Instead, the inescapable conclusion is human legs and feet are amazing at handling verical load. Our ancestors didn't try to coax that deer to only run across well-manicured lawns or sandy beaches. We chased that deer in bare feet across all the surfaces including rocks and worse.

I love running on concrete. It's smooth, level and you can see any debris easily. Running unshod on concrete to me now feels "soft" because I can run so much better on it without artifically high traction and snug-fitting shoes throwing off my biofeedback.

You want to manage friction not impact. Sure, too much impact will cause injury but if you manage friction you'll automatically not incur excess impact. And if you manage friction you'll be optimizing your running efficiency. You'll run longer, easier and faster. On top of all that you'll achieve that lowest of low bars for running: less injury. Just avoiding injury shouldn't be the end goal it's just the most basic expectation. Unshod will make you a better runner. Full stop.
[ey9vx6h] (score 6, diepte 1 OP) That's why I mentioned running on concrete twice because you can see dangerous debris and avoid it. Grass is dangerous especially if you're inexperienced.
[ey8ofju] (score 5, diepte 0) Do a normal work out ... then walk home barefoot.. keep making the distance longer and eventually you’ll start to trot....

Don’t go fast.. nothing faster than 10 minute mile to start
[ey8urgt] (score 5, diepte 4) I don’t think I’ll regret it one bit.  Although, not gunna lie, I’m afraid of getting a parasite if I step in dog shit.
[ey8x4bd] (score 5, diepte 6) I really appreciate your comments.  For real, thank you.

I’ve never been a runner.  In fact, I hate running.  But I ran for a few months some 6 years ago, and to my surprise experienced that runners high I always heard about.  That brief time in my life when I was running made me healthier than I have ever been.  So getting back into it totally barefoot I think is going to be one of the best decisions I will ever make for my life, and I’m not saturn that lightly.

Your honesty and commitment to posting and commenting is so valuable to me, keep up the good work, as I’m sure there are plenty of “me’s” lurking around here that need to read what you have to say also.

Thursday here I come!
[ey8zoi2] (score 5, diepte 8) >	You’re just out for a slow, easy, light run taking in the outdoors. It’s “me” time. If your runs are easy they stop being torture. You enjoy them more. You then look forward to running because you honestly enjoy it. You no longer need motivation to get out and start running. You instead need discipline to stop running.

I am so about this and it’s exactly what I’m hoping will become of my unshod morning runs starting this Thursday.  I even told my SO, “I hate running but I need to do this so I’m just going to get it in my mind that I will do a simple jog every weekday no crazy marathon training”.  And here you are telling me that going barefoot will actually make this happen naturally!?  God this is exactly what I am hoping for: experiencing that serene body and surrounding connectivity while being outside all peaceful and beneficial... and not some laborous torture.

Thank you so so much, I can’t tell you how much this means to me.
[ey8p6ql] (score 4, diepte 0) But...but i'm scared. 

Honestly, I have almost always been barefoot inside my house. I've started doing more random barefoot walking outside when my kids are out. Neighbours hate me because then, *their* kids try to go barefoot as well. And i'm not winning that argument against them, sadly. The running though i haven't grown the balls to go at it. Even with my merrell vapor gloves or vff kso evo, there's be rocks that manage to send discomfort through that sole..so i know it would hurt if my foot were to land on it while unshod.

I guess i'll have to whether find a way to make my feet stronger to take the pain/offset it... Or find areas that are less prone to have that kind of debris (like cemented areas)
[ey8tlb5] (score 4, diepte 3 OP) Great! You won't regret it.
[ey8y7bi] (score 4, diepte 7 OP) I love running and have a pretty obsessive personality which results in me posting a lot here. :)

I gotta tell ya, too: I was in denial about my hatred of running for a while. I was pushing myself too hard, running with bad form and getting increasingly frustrated. I thought "I love running" but I just figured I was the type of guy who should love running. I was competitive in HS cross country and track. I raced mountain bikes. In good shape. Of *course* I love to run!

I was lying to myself. If you make something too hard it's going to suck and you'll hate it. In addition to taking the shoes off (and in great thanks to it) I started running a lot slower during training. It completely changes things. You're not going out there to "workout" or push yourself thinking pain is weakness leaving the ... blah blah blah BS.

You're just out for a slow, easy, light run taking in the outdoors. It's "me" time. If your runs are easy they stop being torture. You enjoy them more. You then look forward to running because you honestly enjoy it. You no longer need motivation to get out and start running. You instead need *discipline* to stop running.
[ey8t6a3] (score 4, diepte 2 OP) > Stepping on something sharp is never gonna not hurt.

Yup! The big difference for me between now and when I first started is psychological. It still hurts just as bad. I just don't freak out about it anymore and trust my feet.
[ey9h1mt] (score 3, diepte 0) Thanks for the helpful info! Just wrapping up “Born to Run” and I’m excited to try this out. I’ve been working on my form for years after reading Chi Running but I think I’m ready for some barefoot time
[ey9vb47] (score 3, diepte 0) Sliced my foot on glass hidden in some grass. Not interested in repeating that, huaraches and VFFs for me.
[eyaemvi] (score 3, diepte 2) Downvotes, really? This sub would be great if it wasn't so elitist.
[eyby1my] (score 3, diepte 3 OP) I didn't downvote you.
[fgfhab8] (score 2, diepte 10) Oh my goodness.  This is incredible that of all days you’ve messaged me today.  I was running back in the summer and early fall, and then I somehow got sick with MONO!  I had to stop running for 2.5 months, it was so bad, and then still didn’t have the energy until about the new year.  But I didn’t have any shoes to run in, so I told myself I’d start running the first business day of February regardless if I had shoes or not.  To give me time to get some shoes I could run in the cold with.  Well I ordered a pair of Vivobarefoot Primus shoes at the suggestion of this sub, and they were so thick I could barely walk around the house with them.  Returned.  And the money still hasn’t hit my account yet, so I’ve been stuck with no shoes.  So today came, first business day of February, and I was determined to run regardless.  So I ran with slippers on!  Today was my first day running again after all those months!

Thank you so deeply for messaging me.  This is incredible.  I feel great having even just one run under my belt.  

I don’t think I can care less about winter running shoes anymore. I spent so much time trying to find a pair that feels as minimal as it gets, but I just can’t.  So home made “muck shoes” from Etsy it is.

How are you??
[fgivu6r] (score 2, diepte 16) That’s interesting you don’t mind thick soles.  It makes sense you see it from an all or nothing standpoint.  If you don’t need the shoes while running then it doesn’t matter how thick the shoes are, but when you do need shoes then they better shield from the more rougher terrain, thus the need for a stable sole.

For me, the less ground I feel the more it makes my feet ache after just a short while (during running *and* non-running).  And my day to day life doesn’t really allow for much barefoot activities, so I’m constantly searching for the thinnest most durable kind (to feel as barefoot as I could *all the time*).  

That’s really good you found shoes that work for you.  I’ll have to keep the shoe stability viewpoint in mind more—rather than “total barefoot feel”—as my search for better shoes once again picks up.
[fgjetw7] (score 2, diepte 18) Thank you for all that insight wow.  

I run on pavement (neighborhood has smooth maintained sidewalks), so based on what you’re saying then I need to go as barefoot as possible.  It’s going to be extra cold this week, so I’ll just continue with my (no traction whatsoever) slipper shoes when it gets too cold.  I might also try running in the Vivobarefoot Gobi II shoes if it gets muddy from the potential precipitation coming at us in a few days.

Wow this is all such good stuff.  Do you have a YouTube channel or something?  It seems like you teach this professionally.
[fgjf08b] (score 2, diepte 19 OP) Heh. Thanks for the kind words. I'm just unusually obsessed with this stuff. No YouTube channel. :)
[ey8vxhr] (score 2, diepte 0) Just starting to get into the idea of barefoot running. I was thinking of doing a short session in the grass, barefoot. Why do you suggest concrete? Simply because I’d have better visibility?
[ey916hu] (score 2, diepte 0) I started by walking. And I was taking shortcuts through grass, when my feet hurt-
[ey9387k] (score 2, diepte 0) The thing about fearing stepping on things unshod I think is just lack of experience. It's easy to fear it until you try it. 
When I run or walk I don't scuff my shoes on the ground. Ever since I was a kid, Ive always treated the bottom of my shoes like my feet and try not to drag my feet.  I've also always walked on my forefoot as well and just step and roll my foot through the motion. It's very similar to how I walk and run unshod. If people are doing different things with shoes on (stepping on rocks or different motions, etc)  than when they are unshod it's going to confuse them. I think the whole idea of the shoes protecting them allows them to do different things than unshod. The goal being walking/ running in shoes the same way you do when you are unshod, right? That's what I would think the goal is.
Sorry, just trying to explain it in a different way maybe?
[fgfg0wo] (score 1, diepte 9 OP) Was reminded of this exchange recently. How's it been going? :)
[fgficqw] (score 1, diepte 11 OP) Haha! That sounds awesome. I keep kicking around this idea of making huarache sandals literally out of what I can find in my home recycling bin the day before 5ks or 10ks and wearing a shirt with the words "Shoes are garbage." :)

Sorry to hear you got sick! Glad you're better and looking at getting back on that horse. And isn't it weird how shoes start feeling all wrong once you get used to letting your feet be free? I start to empathize with those videos of dogs walking all awkward after getting those cold weather booties on their feet.

Good luck with getting back into it. Remember to always err on the side of easy. You never go wrong going easy. If you feel like it's hard you're doing something wrong. Easy, light and fun.
(15 reacties met lagere score weggelaten)

=== THREAD 16g88r3 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-09-11  SCORE: 6  REACTIES: 30
TITEL: Looking for shoes with thick insoles
POST (source_id=post):
Hello, I'm new here :) 
I work in a warehouse loading trailers and walk on hard concrete during my shift. I currently wear xero shoes with 2 insoles for extra thickness, and after work my feet are sore. 

I looking for a pair with thick insoles, that still have the wide toe box and zero drop. If anyone has any recommendations I'd love to hear them, thank you <3

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k06b9zf] (score 13, diepte 0) Altra
[k07qqk1] (score 12, diepte 3) this sub is fine. their question is welcome.
[k06ar91] (score 4, diepte 0) Altras or Lems.
[k06t9lk] (score 3, diepte 0) Any Altra shoe will do.
[k07r0o3] (score 2, diepte 2) https://jimgreenfootwear.com/store/african-ranger-barefoot-boot-houston-brown/

these could be interesting options.
[k091ccm] (score 2, diepte 1) Altra are running shoes though. Not really good for work wear.
[k06il9q] (score 2, diepte 0) I’d recommend a pair or lems. They’re all zero drop shoes I believe but they have many with thick insoles.
[k065z78] (score 1, diepte 1 OP) Oh my bad, what's a better sub for my question?
[k06owrs] (score 1, diepte 1) I did it for 2 year.
[k0697mu] (score 1, diepte 0) Buy some NorthSole inserts. They pretty thick and you can trim them to size
[k06czgv] (score 1, diepte 1 OP) Haven't heard of them before, thank you :)
[k069rpa] (score 1, diepte 0) Do you need any kind of safety features (non-slip, safety toe, etc.)? If not, something like the Lems Boulder (or others from the Lems range) may work for you. They have a blown rubber sole which is more cushioned than Xeros and are also a fair bit thicker (10mm-15mm, usually). Add the insole and it should feel much better.
[k06ciq1] (score 1, diepte 1 OP) Don't need any safety features thankfully, and I'll check out lems. Thank you :)
[k0ceyq4] (score 1, diepte 1) The only answer.
[k06fq1v] (score 1, diepte 0) Whitin has some cheap shoes with very wide toe boxes that they just released which have fairly thick EVA midsoles. I'd give those a look.
[k06rug5] (score 1, diepte 0) I love my Lugz shoes. Zero drop 25mm thick sole, flexible and very firm.
[k08sccw] (score 1, diepte 0) Lems primal zen , thicker sole than most 

Xero daylite hiker

Also can you buy thicker insoles somewhere? They might mess up the fit though
[k091l0p] (score 1, diepte 0) I think a lot of us are looking for this. The fact is the transition to mm-thin soles is just too much for a lot of people. Lems and Altra are commonly cited - but I find Lems limited in range of styles and Altra much more running orientated. There's a gap in the market for sure. Groundies has some great styles, but I find their soles painfully thin for more than casual use.
[k09isql] (score 1, diepte 0) I use lems
[k0a2zem] (score 1, diepte 0) I've been wearing be lenka rangers for a few weeks now, their soles are thicker than my trackers and more rigid than my lems. I bet if you sized up one size from their size chart (i did mine dead on, and it fits like a glove) you could add a stiff insole to make it to your liking. Don't trust their width chart, it measures the insole, and the insole is narrow compared to the shoe. For example, my size says the width is 9.4cm, but it fits like it's 9.8-10cm.
[k0c3r5p] (score 1, diepte 0) Altra is where it's at. If you use their shoe finder, you can find styles based on cushioning. If you're on concrete all day, you might want more of it. I like the Paradigm, which feels nice and balanced and cushiony, but not too voluminous. Thin soles will push the shock right back into your body (it's different wearing barefoot shoes on gravel, dirt, etc.). One caveat: I've found that they tend to give after 6 about months, so be aware of your wear time and swap accordingly. If you shop at Black Friday, they have good sales, so you can stock up and get a few pairs to keep in rotation.
[k0cxkrq] (score 1, diepte 1) Please don’t follow this advice. Feet are made for all terrains.
[k0cy5t5] (score 1, diepte 2) Sure. But concrete and other non-organic surfaces   (tile, laminate, etc.) do not absorb shock from our footsteps the way that natural surfaces do. It has nothing to do with what feet are or aren’t made for.
[k0cypnt] (score 1, diepte 3) Don’t agree. Take off your shoes. Sit on chair and slam your foot as hard as you can on concrete. I guarantee your heel won’t hit and your 4th metatarsal will.  And it won’t hurt. You can do it all day. They absorb concrete, rock, twigs, glass extremely well. We just haven’t used them correctly for X years so they atrophied.
[k0cxbn6] (score 1, diepte 0) Please don’t recommend altra’s. They’re terrible.  They are NOT barefoot!!!  Better than hokas but still bad. 

Read below from their site. If you think “lock your big toe in a straight position, with a locked arch” is good, go for it.  Why not lock your elbow with the forefinger straight???  

Here’s how your foot actually works. Big toe is extended to land, but your fourth metatarsal lands first to determine if it’s safe. Then you grasp the ground with your big toe and roll over it in the grasped position. So tell me again how “locked big toe is good???

I guarantee you’ll run heel first. Put up with the pain and years will reward you. It hurts because you’ve never used it. 

Otherwise strap 2x4’s to your feet. 



FootShape™ toe box is just like it sounds: a toe box that is shaped like a foot. Since day one, we’ve focused on making functional, FootShapeTM footwear that allows your toes to spread out naturally and lets your big toe remain in a straight position. This encourages improved stability, power and most importantly, added comfort. Whether you’re on the trail, on the road or anywhere in between, FootShapeTM lets your feet be feet.

We make two shoe models that specifically address arch support, the Paradigm and the Provision.  Putting your foot in its natural position with the heel level and the big toe extended locks the bones of the arch into place and allows your arch to strengthen and support itself.
[k0xov2g] (score 1, diepte 0) SOLE makes some thiccccc insoles, both from cork and EVA, that are zero drop. I'd recommend finding the shoes that give you the structure you need and select one of their insoles that matches their volume, i.e. if they're low volume, get the thin insoles. The cork ones will absorb shock, even with the thinnest ones, but if you find a boot with the structure you need and a roomy enough profile, you could fit the thiccccc insoles in them.
[ly2dinn] (score 1, diepte 0) Hoka
[lz1c1cn] (score 1, diepte 1) Hoka's have too much drop. That puts the body in a un-natural position. I would say to go for KEEN shoes, and then put some Stride Soles in there for extra support.
[k064txe] (score 0, diepte 0) Wrong sub, friend.

As a side, all I know to recommend for that problem is foot-/glute-strengthening exercises.
[k067wtx] (score -4, diepte 2) Can't say I know. But generally, this sub advocates thin soles.

