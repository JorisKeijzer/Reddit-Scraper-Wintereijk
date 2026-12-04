# Label-batch batch_0215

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
Schrijf het resultaat naar `batch_0215.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: j0eght, 1lh2kg7, 1oculau).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD j0eght ===
SUBREDDIT: r/goodyearwelt
DATUM: 2020-09-26  SCORE: 94  REACTIES: 118
TITEL: Arch support construction in White's Vs. Nick's
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g6qenuq] (score 22, diepte 0) Imgur comments are a cancer. Also this is really cool shit
[g6ulvyv] (score 21, diepte 0) Thanks for the post. As someone who's not in the business, it just seems strange to me where "shortcuts" are made... Like, White's makes a pretty damn good boot, using some of the best materials available, but then uses a square piece of chrome tan for their 'famous' arch support. How much more does the piece y'all use cost? $1? Seems like a weird way to save build costs, and I'd like to understand it better.
[g6qt9la] (score 16, diepte 1) That's where the arch support makes quite a difference actually. A big heel with no arch will feel like you are standing on an incline. With the arch you feel leveled out, and your weight is evenly distributed throughout your whole foot.
[g6v5tqe] (score 14, diepte 1) The devil is in the details.

You can also see in the photo of the Whites shank that it looks smooth and there was no glue holding the shank in place, which I think is where the terrible squeak was coming from.

I have seen these small, internal shortcuts in many brands. Even $800+ handmade Lucchese western boots.

It's one of the reasons I feel so strongly about Nick's, I have seen every step of the boot making process here, and there are no shortcuts. We put work in everything we do.
[g6rc2vi] (score 13, diepte 0) I need to save up for a pair of custom nicks already. Been paying 250 for "american" loggers that I need 75$ orthotics for. Ortho's last like 6-8 months. I'm dumb, I know.
[g6sreet] (score 11, diepte 0) I’ve worn Smoke Jumpers as a wild land firefighter, a very comfortable pair of Semi Dress for daily, and most recently added the 350 cruiser and I gotta say I love my White’s.   However...I’m 6’7 340lbs and wouldn’t mind a beefier arch like the Nick’s.  

Do y’all offer a black waxed flesh option or unstructured toe on something similar to the Cruiser 350?

This has been a super informative post.  Thanks.
[g6qhf7q] (score 10, diepte 0) Awesome comparison! Curious you are doing the resoles?!
[g6qi6nw] (score 10, diepte 1) I tore them down, might do the resole myself because I want something that isn't normally offered.
[g6qr7sz] (score 10, diepte 0) I would say Whites boots is more suitable for casual daily wear rather than Nicks. Currently wearing Whites and prefer Whites cuz i like the rolled welt 😋
[g6swbgw] (score 10, diepte 1) I saw it! Neither the MP, nor the Americana have these arch pieces however. They are both made with less of an arch support than the 55 lasts.
[g6qj3xo] (score 9, diepte 1) The arch piece could just be more form fitting in the Nick's. Or the White's arch just work's better for your foot 🤷‍♂️ everyone's feet are different, even your left vs. your right.
[g6qihln] (score 8, diepte 1) They are both leather, but different kinds if leather. The White's arch piece is chrome tan leather, which is the same as the upper leather on both brands. The Nick's is a oak tanned leather which is stiffer.
[g6sy98u] (score 8, diepte 3) The high arch is the same as the 55 medium arch in arch and heel height. The 67 classic high arch just has a taller toe box.   I personally feel most everyone benefits from an arch support. You could order using our try on process to ensure sizing, and be able to try the last before we make your boots. Order's can be changed to a different last if you decide the higher arch is too much when trying the boot on.
[g6w3p08] (score 8, diepte 1) wesco uses a steel shank by default, can use a leather shank on request
[g6w6dqc] (score 7, diepte 1) Imgur comments are hilarious, anytime I make an album to sell something half the comments are inane.
[g6qsvmg] (score 7, diepte 0) This is really interesting!

For those of us who have never purchased footwear with serious arch support (most arch support I have is with my MP) - what does it feel like? Sorry if that’s a dumb question - with the big ass heels, part of me worries that it feels like standing on your tip toes.

Edit: also, would you recommend any Nicks for hiking specifically? Been eyeing the Urban Logger...
[g6t2o7x] (score 7, diepte 3) Id compare arch supports to getting a back massage. It wont feel great, and maybe even hurt a little at first, but once things loosen up it starts to feel really nice.
[g6rzind] (score 7, diepte 1) It really is exactly like he said in the post — like standing on a broomstick.  I just got my first pair of boots w proper arch support, Nicks Robert.  I was kinda shocked with how the arch support felt on the try on pair.  It felt like standing on a rolling pin!  What surprised me was having that feeling run completely across the width of my foot. I was expecting to feel more of a contour on the inside of my foot all along the arch.  After walking around in the try on pair for the prescribed 20 minutes my feet adjusted & the support felt more like I expected.  Same feeling more & more now with my Roberts as they break in.  Hope that helps.
[g6qv9wc] (score 7, diepte 1) The first pictures are of a fairly new arch. There is virtually no wear on those semi dress boots I pulled the arch out of. I said 10 hrs, but that is probably more than I have ever put into them since the squeak was embarrassingly loud.
[g6sz7oo] (score 7, diepte 5) You could also give some cheap $30 orthotic insoles a try to see how you like having an arch support, before committing to $500+ arch supported boots.
[g6vv0cg] (score 7, diepte 2) I don't know how it all plays out long term, but  I noticed my lasting nails get corroded almost immediately when I use them to last the toe puff (wet). I don't imagine it's going to make of break anything, but if I'm going to spend $400-500 on a pair of boots, I'd feel more comfortable if they spent an extra few bucks to go with brass nails.
[g6vl9n8] (score 7, diepte 0) I have to say, this is pretty impressive and compelling.  I consider myself a White's guy all the way, but this is enough for me to try Nick's for my next pair.

What is Nick's stocking for a lighter/tan smooth leather these days?   Still have the english bridle tan?

Thanks for sharing.
[g6yc1rd] (score 6, diepte 2) They’re the best lol. The scene from the original Men in Black where he opens up the locker and there’s a whole world of tiny aliens in there reminds me a lot of Imgur users
[g6r0mbp] (score 6, diepte 1) That was what I thought, but the last photos of the old arches are from my smokejumpers, and I checked with coworkers who have torn down White's for rebuilds and they said it is the same in their work boots.
[g6sqa66] (score 6, diepte 0) Carl Murawski cut White's and Nick's in half in his last video where you can see this arch piece on video. I believe it was from MP and Americana.
[g6ur6vr] (score 6, diepte 4) First explanation I’ve seen between the medium vs high arch boots!  Thanks again for for all the insight man/keep up the good work.   I hope it’s getting noticed by those higher up the chain.
[g6wa0yy] (score 6, diepte 4) Insults or not, I don't know enough about White's & Nick's economy of scale - or the actual price savings at that scale - to make it worth discussing. Do you know that it's really $2.00 that they're saving? Lars of Ostmo has commented multiple times that brass nails are substantially more expensive.

But for the sake of killing more time on the internet, my guess goes back to my initial comment - that for the typical customer who wears their boots hard (like firefighters or loggers), the extreme wear on the uppers means that they'll get fully rebuilt (new vamp, new insoles, new outsoles) before oxidization of the insole causes a problem.

All of which is beside the point of me commenting in the first place. I didn't come here trying to convince anyone else they need brass nails in their boots. I came here to ask OP, an employee of Nick's boots, whether *I* could get them.
[gg6buxb] (score 6, diepte 1) You are correct I do work for Nick's. I have worked at Nick's for 10 months.

 I worked at one of the top 10 dealers in the nation for White's for 5 years prior to this job however, and have the plaques sent to us from White's to prove it. I was lead sales/fitting as well as an apprentice cobbler for those 5 years. I have far more experience working with White's than I do with Nick's.

I can see how this would appear to be an infomercial, and biased due to my current job. The boots were not picked at random there are two sets of White's arch supports pictured here, both of which are my boots I dissasembled myself. From a 4811 last Smokejumper and a 55 last Semi-dress to show that it is not just from one of their models or lasts. The arches in these boots look identical in material and size to all  of the White's I have torn down in my 5 years of boot repair.

I posted this because it is one of the most frequent questions I get, and one of the biggest things that long time wearers of White's and Nick's want to know about.

I am not really sure how you don't agree with this comparison when I am literally just comparing the materials used in the boots. 

>I like Carl's videos but the comparison should have been between 'similarly' built boots

How do you mean?
[g6qi2ao] (score 5, diepte 0) I could really feel the high arch in my whites boot, but i cant feel it at all in my new nicks boot.
[g6rvjuu] (score 5, diepte 1) on a whites boot, its like standing on a roll of quarters if the boot is new, but it gets flattened down to suit your foot over time. I'd say the back half of your foot gets cradled and the front half is hanging out chillin'
[g6rd4eg] (score 5, diepte 0) This has pushed me over the edge. I will be saving up to pull the trigger on a pair in the near future. The fit sheet makes me nervous, I will be reaching out to the community for insight and help when the time comes.
[g6t36yd] (score 5, diepte 1) Nice! Im actually the lead fitter for Nick's, I'd be happy to answer any questions as well. You can do the try on process if you want to be really sure of a size. We also do free size exchanges on some stock boots styles, and will be adding more to that list soon.
[g6v3xxj] (score 5, diepte 3) Yup! Packer is made on essentially the same 55 last, with a more pointed toe.
[g6un7rz] (score 5, diepte 0) Will Nick's use brass instead of steel nails for the nail down portion of the construction for an upcharge? I could see how, for most of the target audience (i.e. people using them as true work boots), by the time the steel nails rot out the insole the uppers will be trashed too, but for my case where I have fairly sweaty feet and don't put a lot of stress on the uppers, I could see it playing out differently.
[g6y81ax] (score 5, diepte 5) Yeah looking at amazon iron clinching nails are $17 for 4 oz while brass are $20 for 2 oz. They’re way more expensive.
[ga4pvr5] (score 5, diepte 1) Dont feel stupid! The White's MP is a beautiful boot! Just a different construction. I still love my White's.
[g6qi31y] (score 4, diepte 0) This is really cool. Thanks for the comparison. I find it interesting that the Nick's arch piece made from leather seem to hold up better over the years than the non-leather arch piece.
[g6w6gps] (score 4, diepte 1) Super worth it once you find your size.
[g6svz4w] (score 4, diepte 1) We don't have a black waxed flesh, we've got brown waxed flesh, or black roughout. The Ranger is our closest version to the cruiser, and can be ordered in a 6" with the MTO option.
[g6vyghu] (score 4, diepte 2) You sound more ignorant than provocative. That said, I'm not the expert, and I've never seen a boot *fail* due to corrosion, but I have seen rebuild videos/pictures where there were large holes with black edges in the insole where the nails had been. No way those nails were providing 'structure' any longer; the leather around them had disintegrated

Aside from that, there are multiple independent makers, here and on SF who will corroborate (from actual first-hand experience) this downside of steel nails in the insole in the long run.

As for the strength of steel vs. brass, I don't think the nails need to be any stronger than brass, which is pretty strong, for the insole nails. Heel block may be a different story, and indeed Viberg uses steel for that.
[g6vcd5e] (score 4, diepte 0) Thanks for doing this dude. What I gather - Nicks arch partly stars firmer because of the tonnage but also the heel height. Once the arch collapses on Nicks, it still has the high heel to keep you in line. This is all theory, of course.
[g74mhkq] (score 4, diepte 3) So it may have somewhat of an arch support...maybe I have to tear apart my Wescos and do another post 🤣. From what I could tell there is little to no arch support in the boot. Sounds like the shank is slightly arched, but there is no independent arch piece like White's or Nick's.
[gg6x0lk] (score 4, diepte 3) I get where you are coming from, and this is something I was really worried about starting my job at Nick's. This is by no means my work account. If you look at my post history on this sub I have done these kinds of educational posts many times in the past, and was active on the sub long before working at Nick's. In fact I got my job at Nick's  because of a post on this sub. The only time I have used this account in a professional capacity is when the mods were unable to finish the GMTO posting so I offered to do it, or when people have been directed to me with questions from other users of the sub.

As far as I can tell from my participation on this sub there are no White's employees active on this sub to confirm or deny anything, but I can say with the utmost certainty I am not being misleading in anyway. All of their boots with an arch supported construction have this leather piece that I am showing in the post. The only last that they claim has more of an arch than the 4811 I am displaying would be their Packer lasts, which in reality just has taller heels. 

The Bounty Hunter from Baker's isn't a normal offering from White's and it is actually just a 350 Cruiser (work boot) built on a 55 Semi-dress last. That would be a great comparison to our Urban Logger on the 55 last, but is an entirely different style, and construction than our Americanas

I would say the Nick's Americanas and the White's MPs are very comparable until you start to look at the internal construction. Both of them are a moderate arch, block heel, toe capped, six inch casual boot. Just because one has a cork filler and the other is an all oak tanned leather construction doesnt mean they shouldnt be compared.
[g6w7wtd] (score 3, diepte 3) If i were actually using these for labor I'd probably pickup 2 and rotate em.
[g6w91oe] (score 3, diepte 5) For sure. Just be rdy for this arch break in. Their estimate of 80-100hours is definitely real. The uppers felt fine ootb for me, but with my flat feet, the high arch was a bit brutal to start. They are just starting to ease up at around 15 hours. Im hoping they'll be awesome by 80. If they make my other shoes obsolete in arch comfort once break in is done ill probably get another pair.
[g6v7q9e] (score 3, diepte 5) You can just make a note on the fitsheet, we will talk it over with you before finalizing anything.
[g6us0ta] (score 3, diepte 2) Does whites sizes translate directly to nicks? I’m a 10.5 F in whites and they fit amazing. But I have the squeak on 2 pairs of boots so thinking I’d give Nicks a try for the next pair. Thanks
[g6v4op8] (score 3, diepte 3) You will probably be about the same size in Nick's as well. You could always give the try on process a shot though. It varies a bit. Im the same size in both brands, sometimes people wear a smaller size in our boots than in White's though.
[g6swfhx] (score 3, diepte 2) Thank you!  I’m sure the Black rough out would be pretty badass.  

I’ve got cinn waxed flesh, chrome brown, and of course the old standby black on the smoke jumpers.  

Is the black used for woodland boots an option on the Ranger?

Thanks for the response.
[g6v2dp0] (score 3, diepte 1) The 55 last, so the Robert, Charley, Urban Logger, and Manito.
[g6vhvlt] (score 3, diepte 1) I know Viberg pushes this quite aggressively - but I'm yet to see a boot (either my own or on interwebs) where the nail/screw rusted & compromised boot structure. So I think rust is a red herring.

Also pure brass is softer than galvanized iron. 

So why use brass nails? I would submit that brass nails are non-functional marketing BS and make no difference to function or longevity of the boot.

I realize the tone here is provocative. But I'd love to hear from insiders on why brass nails are so much better. And if they are - why Whites/Nicks are trying to save $2 on a $600 boot by using iron nails instead.
[g724buc] (score 3, diepte 0) I Love stuff like this.

Been meaning to rewrite the old custom Whites/ Nick's buying guide but it's probably going to be on hold for another month.

So is the new Whites Arch that black piece of scrap looking leather? I don't get it.
[g74n9gm] (score 3, diepte 1) Yeah, I was quite shocked when I saw the arch piece myself. It makes some sense though, when the insole is laid over it, it would cause more of an arch shape against your foot instead of feeling like you're standing on that square piece. Compared to my older White's it seems like that has been the build construction for the White's arches for at least 5 years. It was one of the big complaints I got from die hard White's fans at my old job, that the arches seemed to flatten out a lot quicker than their old boots.
[ga0sfa9] (score 3, diepte 0) Well I feel super stupid now. Just spend nearly 600 bucks on a pair of Whites MP's...welp.
[g6qpxy8] (score 2, diepte 0) Thanks for doing this. I have alot of Jr off cuts from the past few months. Might use some of those to make a shank and arch piece for some Aldens. I'm a bit paranoid if I make something like what your showing, that it wouldn't be comfortable so I'd need to rip it all apart again. We'll have to wait and see!
[g6quzsc] (score 2, diepte 0) Curious what the white’s arch support looks like new...

Edit: or an old Nick’s - to compare apples to apples
[g6qvox0] (score 2, diepte 3) And the Nick's arch compared with the old White's arch is also about 5 years old, pulled from a pair being rebuilt.
[g6qxze1] (score 2, diepte 0) Could the difference be because of the type of boot? Maybe whites uses bigger arch on their smokejumpers than their semi dress?
[g6umv5w] (score 2, diepte 1) Jeez, reading comprehension. It's **not** the shank that's the focus of this post. White's uses a skived piece of veg tan leather for the shank, same as Nick's. OP is talking about the arch insert, which just adds some extra volume under the arch.
[g6v2lqz] (score 2, diepte 3) Yeah, and it's all part of the boot system.
[g6w7lfy] (score 2, diepte 2) That's what I hear. When my current boots wear out I'm gonna get some custom fit Nick's.
[g6w8di6] (score 2, diepte 4) I'd be using them for labor. Maybe I'll just get a pair and rotate them in with my current boots.
[g6w9hzv] (score 2, diepte 6) Thats the opposite of my issue lol. I have extremely high arches so the ball of my foot and heel are on fire after the first 4 hours of a shift. 80-100 hours does sound brutal nonetheless. Hope your pair wears in perfectly
[g6w9n8z] (score 2, diepte 7) Ah you will probably have a much easier time than me
[g6w9str] (score 2, diepte 8) Probably, just hope the arch will stay the shape I need it to be after break-in
(54 reacties met lagere score weggelaten)

=== THREAD 1lh2kg7 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-06-21  SCORE: 23  REACTIES: 100
TITEL: Lean more into barefoot life or submit to defeat and get orthotics? I need some inspiration, please give me advice
POST (source_id=post):
Hey folks,

I'm battling some foot pain and I'd like some help since every medical professional I try to get help from tells me to get custom orthotics. I'm looking for alternative points of view because it felt like the doctors were simply trying to push orthotics on me to make more $$$. Here are a few things about me. Excuse the long description, but I feel like it's necessary.

* I'm a 36 year old, athletic male
* I've spent lots of time barefoot in my life. 15 years of sand volleyball with a really high vertical (40+ inches), used to run in vibram toe shoes 10-15 years ago when they came out. Currently wear minimalist shoes and sandals day-to-day
* I have really high arches. Lots of people have told me that this is a problem every time I have any issue with my feet, but I've never been convinced. How can it be a problem when I'm jumping over 40 inches, running under 60s 400m and under 20m 5Ks. Clearly my feet work. I don't over-pronate as far as I can tell (I'm not sure if I do when I'm really fatigued). The reason I've been unconvinced is that it's usually some really out of shape doctor trying to convince me that my arches are the problem and trying to sell me foot cushion i one shape or another.
* I had an ankle surgery 10 years ago where they shaved off a bunch of cartilage and bone from a serious injury. Since the original injury, the right ankle does not move the same. The surgery helped a bit, but not all the way. Doctors told me to tone down running and jumping and that it would hurt. Still have lack of flexibility and hammer toes on the right foot. 
* Since the injury I've managed to regain my vertical and get back into running. I ran a 48min 10K and 1:50 half marathon about 6 years ago. Pretty mediocre for a runner, but awesome for someone with little cartilage left :)
* Since covid and my kids being born and major back injury, I stopped playing volleyball and almost entirely stopped running for a few years.
* I'm now trying to get back into running and I'm constantly being set back by pain in the ball of the foot that by my research is metatarsalgia. Usually the pain happens day 2 after running, which leads me to believe it's due to muscle soreness in my arch. I run with Altra Lone Peaks because my feet can't yet handle smaller soles.

So please give me some inspiration, exercises, personal stories that may help me continue on my journey to try and get healthy. Also happy to take opinions on why getting shoes with more cushion or support are right for me.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mz0slhc] (score 81, diepte 0) Fuck orthotics. I have crazy high arches. I don't even know what foot pain feels like, unless you mean the pain caused by wearing supportive footwear, because that's the whole reason I went to minimal shoes. No support = no pain.
[mz0uous] (score 33, diepte 0) I'm from the Philippines, land of the sandals.  Most of my life, I've been barefoot or wore sandals until coming to Canada.  I then started having foot problems and orthotics didn't ever quite work.  What ended up helping was getting Feiyu shoes for martial arts and it was so comfortable I ended up wearing it regularly.  That was how I ended up finding out the barefoot movement in depth.  

Some weight training was necessary before making the full switch (ie: calf raises) because I was having some serious pain under the arch of one foot.  I can't remember the last time I've had that pain since fully switching but it's been years.  I think it just takes time but in my case, orthotics wasn't the answer.
[mz0ylep] (score 23, diepte 0) High arches here, just like you. 35yo with kids also. I used orthotics most of my adult life and the pains only ever got worse month after month till I could barely take a 10 minute shower without my orthotics without excruciating pain. Felt like every bone in my foot was broken every morning stepping out of bed. I hope yours never gets that bad.

3 years ago I learned about barefoot benefits and began that journey of strengthening my feet. I now run an hour a day and get over 20k steps per day, all barefoot. Grass, pavement, doesn't matter. I have 5 pairs of vibrams FF. They're the closest, but barefoot is still best for me. Zero pain in years.

Maybe start back where I had to, with toe spacers, arch exercises (towel and weight, etc) and massages? I wouldn't run through that pain, doing that has only ever set me back. Calf rolls and massages, spent all my TV doing that stuff. Good luck! Hope it's nothing permanent.
[mz0xrh5] (score 19, diepte 1 OP) This is the philosophy I've had for a while. Thanks for the input.  
I can't quite come to terms with not being good at all things athletic. I'm a bit too stubborn and maybe not injured enough to stop running and jumping and commit to doing something else.
[mz21i7b] (score 14, diepte 3) its all related

Having a bad back can totally causy you to walk different
[mz11v1u] (score 12, diepte 1 OP) Holy cow, that sounds serious. This is also the inspiration I'm looking for. My pain was only this bad for a day after my last 5 mile run. For me, it's only the one foot with the ankle surgery. This surgery is the only thing making me hesitate that I can achieve what you have, but it's worth a shot.

I also have vibram ff, I think one of the most minimal ones.   
As far as exercises go, I can certainly look up a bunch of stuff on my own, but I'd love to hear from you specifically what helped if you don't mind sending over some youtube videos that you may have handy.

Thanks for sharing your journey. I'm not sure I'll get to running an hour a day, but being able to run any amount daily without pain will be worth it.
[mz12azm] (score 9, diepte 2) I'm also 36 and age comes for us all...
[mz1brh2] (score 9, diepte 2) I would think the surgery has affected the load distribution of that ankle, resulting in different muscles getting over worked. Without knowing exactly which are being over/under utilized I couldn't recommend for sure what would help, but movement will get the señorial fluid and blood flowing, so it's better to do whatever doesn't hurt. I've had running-preventing injuries last 1 day, 1 week, 3 weeks, and up to 4 months (Achilles from jump rope).

@15:30 is the towel exercise. Put a weight on the far side and focus on scrunching it with your arch
[https://youtu.be/S5xKokqeOb4?si=59_qlqVzvdOgUbme](https://youtu.be/S5xKokqeOb4?si=59_qlqVzvdOgUbme)

I can't seem to find the videos I used. But there should be enough to keep you busy if you slowly look while you figure out what helps. Try to learn to control the splay of your toes, that helps build a stronger brain-muscle connection to those muscles I think. Took me a week to learn it with each foot. If your foot cramps, you're getting close. New connections are being made as you learn it. Good luck!
[mz0vkwg] (score 7, diepte 0) Any chance you've tried barefoot sandals yet? From the top down view, your feet look very wide. Same here. Even the wide Altra Lone Peaks are still too narrow and restrictive for my own feet. Not discounting anything else you've mentioned, just that the only time I experience genuine foot pain is when my feet are being compressed width-wise.
[mz0xi9h] (score 6, diepte 1 OP) Yes, absolutely. I wear the xero shoes z-trail sandals most of the time. Can't quite run in them for more than a mile or so, but I try to walk in them as much as possible
[mz20fpq] (score 6, diepte 3 OP) Thank you! You're likely correct about the affects of surgery. No issues on the other foot at all.  
I'll give these a shot and likely make myself a program of stretching/massages daily.  
Once again, appreciate the inspiration.
[mz1elyo] (score 5, diepte 1) If you have high arches, the problems will appear in your knees and hip, not in your feet.
[mz13z43] (score 5, diepte 0) I have high arches too and have had various foot issues over the years. I've worked with a PT that is also into natural foot function and put me onto the thought process that both extremes in terms of supination (high/stiff arch) and pronation (collapsed arch) are not a good thing. The goal is a flexible midfoot that pronates during the loading stage of gait but doesn't completely collapse. If the arch is too high and stiff, the loading of the arch can be difficult and inhibit proper gait mechanics.

I can't say I've had the issues you've described, but when I saw your arch it reminded me of my own haha. So I thought I'd mention midfoot flexibility if you haven't looked into that before.

For a reference check out this video right at 1:06 (https://youtu.be/zSIDRHUWlVo?t=66). Note how flat the arch is on the medial side right when the heel begins to lift up. High arches that are unable to pronate can't do this. I recommend the rest of the video too for running tips.
[mz0xtez] (score 4, diepte 1 OP) Thank you, good to hear another opinion!
[mz1717s] (score 4, diepte 0) Arches, by design, are strongest without support.
[mz22llj] (score 3, diepte 2) You could also still run and jump, just not at the intensity or length you did before. Example: the amount of football players who destroy their knees and can't play football but somehow transition to pro wrestling which is still running and tackling, just different.
[mz0yp3w] (score 3, diepte 1) 10000%
[mz202yf] (score 3, diepte 2 OP) Thanks for the comment. Bulletproof knees and strong hips for now. Just a messed up lower back, but that's not related.
[mz6m9cw] (score 3, diepte 1) Yeah anything with minimal arch support causes me pain… I wonder if the support actually helps anyone.
[mz0x1gb] (score 3, diepte 0) That is a crrrazy high arch!
[mz13rrg] (score 3, diepte 0) Hey, I've got those arches too! 
Take all this with a grain of salt because every person is different, but I would never go back to regular shoes for exercise, because minimalist shoes saved me from shin splints and, even though my ankles are still my weak point, I don't roll them nearly as often as I did back in the Before Times ™️. That said, I acquired a high-side sprain during a sparring session for my martial art a couple of years ago that took well over a year to heal and that is still markedly stiffer than the other ankle; I'm still rehabbing it. 

Something that I find that has been helping me a lot is full-range totally barefoot calf raises. Like, old school, stand-on-a-concrete-step with the balls of your feet calf raises. Really slow. Slowly allow your weight to settle down and stretch your Achilles and arches, slowly bring yourself back to as close to tiptoe as you can get. Repeat, but don't overdo it. I've been tired from, like, 3 reps before lol. 

I'm no orthopedist, so it's not medical advice, just a thought from a fellow high-arch-shitty-ankle-haver. Good luck!
[mz25trr] (score 2, diepte 3) testosterone replacement therapy. Fuck age.
[mz22de7] (score 2, diepte 4) Absolutely,  and taking the support away and making my legs work took so much load off of my back and put it where it belongs.

Adding support would probably just mess dudes back up more.
[mz2266c] (score 2, diepte 2) I thankfully have none of that thanks to barefoot shoes. When I put my timberland boots on for one winter, my knee would dislocate, but taking away the platforms/support and going barefoot fixed everything for me.
[mz0xsm9] (score 2, diepte 2) I still think sandals with a toe post that won't compress your feet are worth a shot, but good to hear you do have experience with them. All the best
[mz13ohf] (score 2, diepte 0) Damnnnn those are some arches. I developed flat feet from crappy shoes
[mz6z6kv] (score 2, diepte 1 OP) Appreciate sharing your experience. I've been meaning to get out and move in the sand since that's how my feel kept healthy until recent years. Stride in soft grass is one of the best feelings ever. I'll add that to the list, thanks! I definitely need a daily stretch/massage routine too.

As far as shoes, I feel like I'm doing close to what you have. I have these sandals and they seem to be alright: https://xeroshoes.com/shop/sandals/ztrail-men/. I have Altra lone peaks for running on asphalt/rocky trails.
[mz6wtg5] (score 2, diepte 1 OP) Thanks! It's hard for me to tell what my arch does when moving. Gotta find a way to have someone watch/film me. Appreciate the input, and I agree that my right arch is definitely more stiff than the left.
[mz1bzhe] (score 2, diepte 0) Insoles/arch supports/orthotics have only made my feet worse and caused more pain. Since you’re experiencing pain, take this time to ease off running temporarily and figure out a plan to slowly start barefoot or minimalist running while rehabbing your foot as much as possible. Let pain be your guide with respect to how and how much you run and find another activity that doesn’t cause pain to fill in the cardio/exercise gap while you’re ramping up. Could be strength or power workouts or the like. You can do it!
[mz1dw1y] (score 2, diepte 0) I am not in your situation. You're describing medical changes to your anatomy... I feel like this is the realm of a PT.
[mz779h9] (score 2, diepte 2) The bare foot start also lets you find your ‘safe’ form. You may already know this, but there are more nerve endings in the soles of your feet than your hands. They are there to teach us the way to run properly imo. With shoes or even sandals it’s impossible or harder to listen to your feet. 

My number one problem was over striding, and I found the quickest feedback from a toe post sandal. It feels like a bridle in a sense. Whenever I took too long of steps it would did in between the toes. So my form improved quickly and I am now very comfortable running in hiking in them. 

For myself I found toe post sandal to give me the best feel for what I needed, hopefully this will give you an idea if you want to try it. ( I also have those same sandals and they pinch my toes in, I almost never wear them.) 

Those sandals you linked do have a secure heel, Idk if there is more proper terminology but it can be bad for your feet if you lift your toes between steps like a flip flop causes. 

I love xero fwiw. These diy sandals are my favorite to run in except for very rocky conditions. 

https://xeroshoes.com/shop/sandals/diy-feeltrue/?utm_source=&utm_medium=&utm_campaign=&utm_term=&utm_content=_756717147276&gad_source=1&gad_campaignid=22590581641&gclid=Cj0KCQjw097CBhDIARIsAJ3-nxd4H47PLcH2HnrhhpSgBlsQfyFJ3Djx7nlDXLh-V3gnEhidFPeX0vMaAgT1EALw_wcB

One last tidbit, shoes help us all not feel that pain, but padding below your feet only masks it. The force that your body absorbs increases with more padding it does not reduce the impact on the body.
[mz76mlj] (score 2, diepte 1 OP) Arches so high, they might as well be roman arches.
[mz796pg] (score 2, diepte 1 OP) Thank you! Good to hear another success story.
[mz79wpi] (score 2, diepte 1 OP) Thanks! I've been following the Squat University dude since he started :) Had not heard of the other, but I'll check it out.
[mz7d3fc] (score 2, diepte 1 OP) Thanks for this! Sounds like you and I have had a similar level of sports success!

I've been debating if it's worth getting some otc orthotics, just until this inflammation reducec (ideally a few weeks), and your story is a case where it certainly make sense. While money for the orthotics is not a major issue for me, I work a desk job and can afford to take time off my feet to rest and rehab. The desk job may be the reason they're weak in the first place. 

I'll give this a few more days and if it's not progressing quickly, I may consider orthotics for a few weeks. I'm considering if I may have stress fractures down there, with the symptoms I'm having.
[mz80swc] (score 1, diepte 4) You need a strong back
[mz86coh] (score 1, diepte 3) I had lower back issues, discovered it was anterior pelvic tilt. Its been two weeks since I started correcting it, and I have to completely change the kind of footwear I use because my step and the width of my feet have already changed so much. My entire right side of upper body was also twisting toward my left hip to compensate for the tilt. If you have lower back pain, it will affect your entire body, especially your feet.
[mz2gx7m] (score 1, diepte 2) I have these, they're great for running https://www.vivobarefoot.com/uk/primus-trail-knit-fg-mens-aw22
[mz0wemc] (score 1, diepte 0) Nice arches you have there. Throw those shoes in the trash. You can't utilize your arches with those. 

Check out r/barefootshoestalk for suitable footwear. Keep in mind that transitioning to minimalist footwear takes time. Depending on how long you've been using conventional footwear with stack and drop. The whole skeleton is involved.
[mz6y5fs] (score 1, diepte 1 OP) I'll cross post this there to get the conversation going, but I'm really curious why you think these shoes are that bad. Compared to most of the foam clouds I see at stores, they seem much better.
[mz6wv39] (score 1, diepte 1 OP) Thank you, a roman arch if you will.
[mz12mn0] (score 1, diepte 0) No to orthotics, yes to barefoot (or barefoot shoes). 

From, 

An over pronating, semi-high-arched, 8-year-plantar fasciitis sufferer (before I returned my feet to nature).
[mz6y7cq] (score 1, diepte 1 OP) Thanks!
[mz6xffu] (score 1, diepte 1 OP) Thank you, I'll give this a shot for a few weeks and see the effects.
[mz13xoj] (score 1, diepte 0) Can tell you what I did: Walk barefoot where you can, get Bedrock Sandals for the summer and for hikes. Try some forefoot running barefoot on gras, and get Altra Escalante Racer for running on asphalt. When your feet hurt, massage them. Calassing gets out of hand, file it down on the sides of the heels. Do stretches and take it slow. A small forefoot run every day is way better then going long immediately and risking injury.
[mz806ik] (score 1, diepte 2) Great to hear you’re figuring it out! Some things are universally great, like walking through gras :)
[mz1ag8c] (score 1, diepte 0) I’d go all the way. Learn how to barefoot run. Start slow and easy. Hit a track or some nice cement. Give it a quarter mile or maybe as much as a 1k and build from there. It’s ok to run daily. Your tendons and ligaments are likely pretty strong already. You should transition faster than most.
[mz6zitk] (score 1, diepte 1 OP) Thank you. I gotta get rid of this inflammation I have at the moment first, but this is what I'll try to do, likely on grass and sand to start.
[mz6zrhl] (score 1, diepte 1 OP) This is perhaps the most concise full answer here. Thank you, drafting a detailed plan with these guidelines.
[mz1htmz] (score 1, diepte 0) I would rather take path of trained professional, rather than advice from lunatics on reddit
[mz6xxdb] (score 1, diepte 1 OP) I understand the opinion, but I continue to be skeptical of medical professionals. Few of them are really good at their jobs. Had I listened to doctors, I would have my lower back surgically fused in my early 20s and I'd be way worse off physically. Hard to find a good "trained professional" and that's why I'm here :)
[mz77u2i] (score 1, diepte 2) Well, doctors carry wisdom from years of research and treatment, redditors on the other hand, in most cases only anegdotal evidence.
[mz1uubl] (score 1, diepte 0) I ran with metatarsalgia it now seems to have resolved after few years of barefoot shoe running while using the pads that go underfoot to prevent it.
[mz700wt] (score 1, diepte 1 OP) My arch is so high, I can't get those pads to stay in place :)  
Did you continue running while your foot was inflamed? Or did you let it calm down before trying to run again? My pain is so severe, I'm limping around just walking around the house, so it's hard to imagine running with this and it not getting worse.
(58 reacties met lagere score weggelaten)

=== THREAD 1oculau ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-10-22  SCORE: 56  REACTIES: 71
TITEL: Best shoes for heavyset man on concrete.
POST (source_id=post):
Hey Reddit, I need help finding shoes. I'm 6'4", 400+ lbs, with high arches. I work on concrete floors in a data center and need shoes that are ESD and EH certified, non-slip, shock-absorbing, and easy to put on. I have diabetes and neuropathy, so they must prevent blisters and foot pain. Also looking for ankle-height, shock-absorbing socks that are comfortable for long shifts.  I'm asking here because I want to prevent injury. Any recommendations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nkpa3la] (score 55, diepte 0) Hoka Bondi or Brooks Beast for cushioning. For ESD/EH certified look at New Balance 627v2 or Skechers Work line.

Darn Tough or Fox River socks with cushioning. Grab Superfeet insoles too.
[nkpkyyo] (score 35, diepte 2) Weight loss is in the kitchen, exercise just keeps the machine oiled and moving. Best of luck to you. Recently lost hundred pounds. Just stick to it. It's daily battle for life
[nkpiykg] (score 25, diepte 0) Work on your diet and hire nutritionist, no matter what shoes you are wearing they will only be temporary solutions
[nkpbymo] (score 14, diepte 0) High arches and BIFL screams Whites boots to me. Bonus if you have another pair of similar so you don’t wear the same shoe two days in a row to let the leather dry out- should last you until you can no longer tie your own shoes. 

http://whitesboots.com/
[nkpfg5l] (score 14, diepte 0) Your height, weight and arches bear no role in the thought or discussion process as you don't buy shoes based on those metrics.

If you need certified shoes, that's a key.

Visit your local Red Wing Shoe store.  Step one is to say "I have no idea of my shoe size" and get an in store personal fitting.  I'll bet you $20 fake internet buck your shoe size in your brain is not your actual shoe size.  When you learn you are say a 13C, ask to be shown Goodyear welt construction shoes that are ESD and EH certified and buy what you like that fits your budget.

Your blisters are ameliorated by buying the proper size.

Pain and shock absorbing come from custom insoles, either from a podiatrist or you local foot store, not from the shoe or socks.
[nkpf1q2] (score 11, diepte 1) +1 for darn tough wool socks changed my life
[nkpks64] (score 11, diepte 1 OP) That's the plan. Hopefully all the walking will do most of the work, but I need good shoes to walk in.
[nkpx64v] (score 10, diepte 4) Agree with the sentiment that 350 calories can be eaten extremely fast, but exercise changes the way your body burns fat and uses energy. Ideally, weight loss in the kitchen should be combined with strength and fitness training and they will work together.
[nkrjccn] (score 9, diepte 1) For anyone nearby, Darn Tough has their giant sock sale on the 22nd and 23rd of November!
[nkpozuh] (score 7, diepte 2) GP-1 are changing lives for obese people, maybe look into
[nkqhb4c] (score 6, diepte 2) I’ve been wearing 40–60% wool socks daily for a couple years now and I can’t say I’ve noticed any dryness/cracking compared to my previous decades of cotton blend athletic socks.
[nkpszsd] (score 6, diepte 3 OP) You can lift your own ego and leave the conversation. Should be heavy enough.
[nkpuszv] (score 5, diepte 3 OP) +1 to GLP-1, but I have to wait for a doctor's appointment and insurance.
[nkprw0i] (score 5, diepte 1 OP) Good to know my shoes don’t come with a health coach. Appreciate the concern though.
[nkphwmf] (score 4, diepte 1) Get custom if you can afford it. Any Pacific Northwest bookmaker (Whites, Drews, Nicks, Wesco, etc…) will be able to accommodate your exact size and width. You’ll be able to resole and refurbish as needed too.

They’ll probably get you set up with an extra leather insole for support along with wedge outsoles.

Off the shelf will always be a gamble and keep you buying often. It’s best to take care of yourself as best you can. Life’s too short for shoes that aren’t comfortable.
[nkpdfdx] (score 4, diepte 0) I feel like you should just show up at redwing and say all that. They have SO MANY specialty work boot options.

I used to wear Chippewas. I switched to redwing my last pair. Think I’ll even buy their $50 insoles next pair
[nkpezjf] (score 4, diepte 0) KEEN makes ESD and EH certified shoes. They're usually pretty soft. I use third-party insoles from SOLE for more arch and heel support, but there's also Superfeet, Currex, etc. Don't get the squishy flat ones from Spenco and such. 

For socks I like Darn Tough, but no sock will really provide much shock absorption, though maybe their heaviest winter sock might. I just got some, and they're not super thick, but they're DENSE.
[nkpy8b0] (score 4, diepte 3) Exercise builds muscle, which keeps burning calories when you're doing nothing

Cardio also improves your overall health more than losing weight alone
[nkpu1j2] (score 4, diepte 2) The glp shots genuinely was an off switch for the constant craving for food would definitely recommend if you can afford them
[nkpxtu2] (score 3, diepte 4 OP) From what I understand it can help with insulin resistance and promote healthy metabolism. So in my case it would help. But you're right that dieting matters, it's not just what you need to take away but what you can add. Complex carbs, having fat with protection for better absorption, and treating yourself to the sweet stuff occasionally so you don't lose your mind counting calories and eating kale.
[nkpzdz4] (score 3, diepte 0) 6’2”, 230, diabetic here. I wear Nicks boots. You could have them built with a 55 or 67 last (I have both and selected these for my high arches). You can have these configured in multiple directions and they support their customers and product. These will last you a lifetime with some occasional conditioning and get them resoled/rebuilt as necessary. 

Boots aren’t going to prevent blisters, but there are things you can do to prevent them. Slow break in, start a couple of hours a day. Moleskin when you start to feel hotspots on your feet (depends on if you have neuropathy or not), you’ll want to take regular breaks to check for these hot spots/pre blisters and slap on some moleskin. Good socks and sock liners, these will help reduce the risk of blisters during break in. Once broken in you shouldn’t deal with blisters unless you gain or lose a significant amount of weight- I speak from experience here, lost weight and had to keep moleskin handy as well as adjust the thickness of my socks.

For socks- Bombas, Darn Tough, even Costco Merino wool are all great options. I wear the thinnest socks I could find as liners, they are made by Smartwool (I wear the three I previously mentions because of warranty and price (Costco)).
[nl4b92t] (score 2, diepte 2) Yeah, I agree. I'm a similar size to OP. I also wear 4E shoes. I have a drawer full of Darn Tough socks that I love, but they are TIGHT.

Darn Tough is absolutely NOT the play for a diabetic with neuropathy. They're going to cut off the already poor blood circulation and cause even more problems.
[nkpa8cb] (score 2, diepte 0) Timberland pro boondocks. You specifically want the kind where the sole is sewn on rather than just glued
[nkpafz9] (score 2, diepte 0 OP) I do need a 12.5 extra wide though 😮‍💨
[nkpgc3f] (score 2, diepte 2 OP) Y'all are awesome. I was talking with the other techs and they walk like 5 miles a day and had no opinions.
[nkpb8qy] (score 2, diepte 0) Looks into both Kizik’s and Skechers Slip-Ins which are all shoes that can be put on by just stepping into them.  No need to reach down at all.
[nkpcaai] (score 2, diepte 1 OP) Very stylish
[nkpf9xc] (score 2, diepte 2) Came here to recommend Whites as my top pick for BIFL, but also, as someone with similar feet, I’ve gone to Keens for my daily drivers. I also upgrade the insoles for high arches. 

Not exactly BIFL, but theyre no slouches, easier to put on than my Whites, they have the slip / width requirements, and more affordable.
[nkpftku] (score 2, diepte 2) I'm a bit smaller, but still big. Whites are my favorites for general support. They're not gonna be soft, and every day will be leg day for a while, but they're easier on my back and feet than anything else, just get sized right and be patient with the break in.
[nkq91nz] (score 2, diepte 5) Aim for a 90-10 diet get 90% your food from single ingredient items, vegetables, meat ect and other 10% can have multiple ingredients.

Choose your rewards and make it worth the hard work
[nkpj08h] (score 2, diepte 0) Whatever you buy, make sure you can resole it. Do not buy shoes or boots or hybrids that can't be resole.


You should go and get your feet looked at to see how you walk and we're your heal and toes hit the ground. Then you can get insoles for that.
[nkpuhjf] (score 2, diepte 1 OP) I get the intent. Just so you know, I’m already clocking 5–8 miles a day at work. The water part’s handled too.
[nkpsrea] (score 2, diepte 0) Don’t sleep on aftermarket insoles — Powerstep Pinnacle or Superfeet Green add real arch support and shock absorption for heavy guys. Removes a ton of concrete fatigue.
[nkpv7c6] (score 2, diepte 0) It's a nice question. Standing on concreate are really sucks for feet. I prefer some comfortable shoes, you can try Hoka or New Balance. It have good support can help a lot.
[nkpvg52] (score 2, diepte 1 OP) Thank you. I've heard good things about the comfort of those brands.
[nkpxc6q] (score 2, diepte 1 OP) Hell yeah dude, underrated advice right here. Better than "just lose weight and drink water". I'll try that! Thank you and good luck with your inspections!
[nl1v9qq] (score 1, diepte 2 OP) They're not wrong, I did Hanes cotton and polyester mix socks and those things get soaked at the end of a shift.
[nkuw4ot] (score 1, diepte 1) Wool socks are a great idea, but Darn Tough runs small. I am not as big a person as OP, and Darn Tough always run way too small for me. They're so tight they leave marks on my legs. I really like my smartwools, but there are a bunch of different brands out there, honestly Darn Tough is the one I would avoid here. They're just too little. I don't know what they're thinking up there, we don't all have little stick legs.
[nkpfkyj] (score 1, diepte 1) Extra wide is not a thing.  You have a Brannock shoe size which as previously stated, the salesperson at Red Wing can avail you to.
[nkpi6d2] (score 1, diepte 1) Barefoots an option? They are usually wider than normal models. Don't know if they come with the correct certifications you're looking for.
[nkpbzh0] (score 1, diepte 1 OP) Those look comfy! I wonder if they're ESD or EH rated.
[nkphgqd] (score 1, diepte 1) I’m similar sized with similar issues. I got a pair of Kizik which work on my feet, *but* the footbed is too narrow to give me the stability I want.
[nkpb981] (score 1, diepte 0) Brooks Beasts come in wide widths. Not sure about certifications though.
[nkpcd0u] (score 1, diepte 1 OP) Yeah they aren't certified.
[nl09gd3] (score 1, diepte 1 OP) I included my height and weight because it helps others in similar situations and makes it more relevant. Weight also directly affects impact absorption and traction, so it’s an important factor when choosing the right footwear.
[nl0axyu] (score 1, diepte 2) If its an important factor, please post the ASTM, ISO or other footwear standards for weight so I can learn and spread new information.  I am eager to learn, so please post the URL.
[nl0ejpb] (score 1, diepte 3 OP) I appreciate your evenness to help, however, I don't think this is a time to be meticulous.
[nl0f2hr] (score 1, diepte 4) Its not about meticulous.  You stated weight is a metric of footwear purchase.  You make the claim, you get to post evidence of claim....that's the burden of proof.  Otherwise, me saying eating one apple, one pear and one orange in that order will cure breast cancer and that is a truthful and valid claim that will get repeated by the ignorant until the end of time.

If you have evidence, post it so we can all learn.

If you don't, be man enough to state that and we can all go about our day.
[nl1u1tt] (score 1, diepte 5 OP) I appreciate your intent to help, but I don’t have the energy to keep debating this. If the level of detail you expect is required just to earn that help, then it starts to feel like gatekeeping. I’m not interested in proving myself to get assistance. Thanks for engaging, but I’m stepping back from this one.
[nl291ww] (score 1, diepte 6) That's a lot of words to say you have no evidence, but I'll take that.
[nkphs1b] (score 1, diepte 0) Look into Nick’s boots in Spokane wa. Custom made to your needs. Basically will last forever. Check out their site. Call them with questions. They are expensive, hand made for you. Usually around a several month lead time. They have a YouTube channel as well. They are pros.
[nkpwggn] (score 1, diepte 1 OP) I love small businesses, I'll give them a ring.
[nkpv9re] (score 1, diepte 3) To add, a 1 hour gym session for me is roughly 350 calories. My daily caloric budget for maintaining 72kg is 2200 calories. Exercise does jack shit for weight loss.
[nkpwdu2] (score 1, diepte 1 OP) Socks I can understand changing, but shoes? Eh...
[nkq0hgh] (score 1, diepte 2) Yes shoes!  a little different cushion from the different shoes is a relief for your feet.  I have been doing it for years.  it's great.  a little refresher or pickmeup for the last 4hrs of your shift.
[nkpkmc3] (score 1, diepte 0) I’m a tall, big guy with wide feet as well and wear Irish Setter Wingshooters to my job at a car dealer everyday. I’m standing most of the day and walking around on a paved lot. They’ve held up awesome for the last year, they are very comfortable and give excellent ankle support. They can also be re-soled so you can keep them for years.
[nkpyb5q] (score 1, diepte 1 OP) Those I will buy for more formal wear. [ADDS TO WISHLIST]
[nkpmaqp] (score 1, diepte 0) Watch out for too much thermal insulation unless you need it, or your feet will be super sweaty.
[nkpx3mk] (score 1, diepte 1 OP) Based. Especially with all the walking. I'm trying to avoid leather boots and thermal-ish socks.
[nkpsg63] (score 1, diepte 0) SAS shoes are the best https://sasnola.com/products/time-out-black
[nkpvj4t] (score 1, diepte 0) Similar size to you. 6’7 350. I wear the Keen Detroit XT ESD shoes.
[nkpwjnd] (score 1, diepte 0) Identical to you. I picked up the Hoka Bondi’s about 6 months ago and they’ve been a treat and have held up really well. They’re like a stable cloud for my feet, I love them.
[nkpwsir] (score 1, diepte 1 OP) Beeeet. I like what I've heard about Hoka, I'm debating on getting an ESD/EH certified show or just going with a brand like Hoka and wearing a ESD band.
[nkpwr79] (score 1, diepte 0) Arches will be better if you stretch in the morning and later on. Stand facing a wall, back out 1-3 feet and keep feet flat. Increase the distance from the wall to stretch the Achilles tendon. Should help a lot, did me. 

Learned this from a work vid. I was walking 10-15,000 steps a day inspecting houses, up & down drives and hills. Tired of replacing shoes , now last 2-3 X as long.

Good luck!
[nkpxy9c] (score 1, diepte 0) Hokas
[nkq2247] (score 1, diepte 0) Orthotics.  I am your height but not as heavy.  They changed my life.  Shoes are not built for a lot of bigger guys.  Place to start
[nkq8y4b] (score 1, diepte 0) So it's not really buy for life but pick up some Die Hard Malibu Moc toe boots. The souls are 2 in thick you can walk on concrete and rebar all day and not feeling anything. They're the most comfortable boots I've ever worn they only cost about $120 and they last 3 years wearing them five days a week 52 weeks a year. They don't sell them in stores you can only buy them on Amazon just make sure you buy the ones that are sold directly by Die Hard. Some people make knock-offs and they're horribly horribly stiff
[nkqccjj] (score 1, diepte 0) danners
[nkqh2ht] (score 1, diepte 0) Skechers are my go to
[nkrfg15] (score 1, diepte 0) I wear Ariat Boa Workhogs with the 8" shaft. They fit and walk on concrete like a cowboy boot without being loose in the shin. Ive had 2 pairs as a carpenter and the first pair still is fine I just replaced it because I was slicing up the leather with glass (so abuse on my end)  I still wear the old pair when im doing really dirty stuff
[nkson60] (score 1, diepte 0) Hey bro, I’m in a 12 4e and I pick up deals on eBay all the time. Also facool socks on amazon are amazing. They’re wool and actually stretch.
[nksu42z] (score 1, diepte 0) If you don't mind a 6" boot I wear these [Steel Blue ](https://steelblue.com/us/product/argyle-zip/) boots on concrete and steel for 12 hours a day at work. Tie them how you like once then use the zipper to get them in and off. Wonderful boot honestly. I'm on my 4th pair but I work on a printing press and ruin mine with ink and really sharp blades in a year.
[nkw7xlg] (score 1, diepte 0) Merino wool, mixed merino wool, or even plain wool if its not too itchy for you are great sock options. Get them thick. Merino wool keeps you cool and warm and also dry. Its an amazing material that I use when backpacking. It just works and reduces sweat. To reduce blisters, you need to adjust your shoes to avoid sliding inside the shoe. Typically, this is solved by having the right size shoes and tying the loops in a way that provides good tension especially at your ankles. These two interventions should reduce moisture as well as rubbing which are major contributors to blisters and foot pain. If they dont fully work, consider using foot powder for sweat and mole skins for problem areas where blisters or pain occur the most often.

Buy your socks before your boots. You then bring the socks to the store so you can feel what the boots feel like with the socks you'll wear. Otherwise, you may end up with a loose boot or a tight boot depending on the thickness of the socks worn during testing them out.
[nl1byt3] (score 1, diepte 0) You need to go to a podiatrist and get custom fitted insoles. Lots of insurance pays. If not it’s worth your money
[nl1qjuv] (score 1, diepte 1 OP) 💯 I absolutely agree and will. I'm trying to get my benefits expedited at work so I can do those things.
[nkpwl6x] (score 0, diepte 1 OP) Love that this is made not just in the USA, but in Texas. I'm Texan born and bred, we don't fuck around on quality.
[nkpjyro] (score -1, diepte 0) change your shoes at lunch.  gamechanger!  your feet will thank me.
[nkq8qjw] (score -1, diepte 0) Cut 100+lbs is my recommendation.  Then buy the Nike Winflo 11’s in wide.  Most comfortable shoes I’ve probably ever owned.
[nkpoa5h] (score -3, diepte 0) Try diet and exercise.  Drink lots of water.
[nkpvfqa] (score -6, diepte 1) I'd be concerned with wool socks as they tend to soak up all the natural skin oils that can lead to cracking. I would be concerned those cracks might get infected. With diabetes a foot infection can quickly turn into an amputation if not caught soon enough. If OP is not religious about checking their feet daily then a synthetic wicking fabric would be a better choice.

I love my Superfeet insoles. The green ones are great for high arches.
(2 reacties met lagere score weggelaten)

