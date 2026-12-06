# Label-batch batch_0223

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
Schrijf het resultaat naar `batch_0223.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: oibu8p, gpbhze, 1234k2k).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD oibu8p ===
SUBREDDIT: r/medicine
DATUM: 2021-07-11  SCORE: 196  REACTIES: 198
TITEL: What shoes do you wear?
POST (source_id=post):
I wear Allbirds but I feel like I need something better to handle the full work day. I am a fellow and up on my feet most of the time. What do you guys wear and would recommend?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h4uwj8b] (score 186, diepte 0) I am a middle aged man. I wear New Balance.
[h4um3z3] (score 171, diepte 0) Ultra boosts
[h4vqxsv] (score 152, diepte 1) Just remember to flip the strap to the back to change them from “sport” to “four wheel drive” mode when shit goes down on the unit. Let’s everyone know you’re about to take care of business.
[h4ufun9] (score 119, diepte 0) Hokas look stupid but are very comfortable and supportive.
[h4uiatp] (score 88, diepte 0) Aasics. You don’t need the newest model, just what specifications fit you best.
[h4ujqec] (score 83, diepte 0) I wear my starting-to-get-worn-out exercise/gym shoes. Gives me an excuse to "treat" myself to new workout shoes every so often as well.
[h4v5g46] (score 77, diepte 2) Solid, well made ones! He also drives a reliable car and makes sound investment decisions.
[h4ur42q] (score 67, diepte 0) I'm a hospitalist and I wear Allen Edmonds or Cole Haan
[h4v1hco] (score 56, diepte 1) Personally I love my big clown shoes with 5 inches of white foam support
[h4ux8sa] (score 51, diepte 0) Brooks that I got fitted for at a local running store! Shoes are one thing I never skimp on, especially because I’m in my mid-20s and already have back issues.
[h4v96sm] (score 49, diepte 1) I do a lot of running around between the adult hospital, the Children’s hospital, and various labs. I, too, wear New Balance (although I’m a woman in my 30s).
[h4uh8sv] (score 34, diepte 0) Hoka Bondi. Very comfortable.
[h4v2ogo] (score 29, diepte 1) Ha i actually lol'd
[h4vx07x] (score 27, diepte 1) As an ER nurse I wear crocs too. You forgot, they'll also get you through a code brown.
[h4uuyjp] (score 25, diepte 0) Okay hear me out but I just got some Crocs Lite Riders. They aren’t typical crocs, they look like tennis shoes and wow they’re the most comfortable shoes I’ve ever had. Rounds for 6 hours and no foot pain at all and they’re only $60

https://www.crocs.com/p/mens-literide-pacer/204967.html?cgid=sneakers&cid=060#start=4
[h4vc664] (score 24, diepte 1) New balance in the OR
[h4vccff] (score 24, diepte 0) Birkenstocks!
[h4upgfw] (score 23, diepte 0) Yeezys they’re insanely comfortable
[h4vjari] (score 21, diepte 1) Hoka One Ones + compression socks make 12’s much easier.
[h4v50sq] (score 21, diepte 1) So much better than allbirds tbh
[h4upmur] (score 20, diepte 1) Hokas are great i think they look like many other athletic shoes
[h4umk6y] (score 20, diepte 1) Can’t go wrong with ultraboosts. Been wearing them for years! Love them!
[h4un2q0] (score 20, diepte 0) Superfeet insoles are the way.
[h4vd8v6] (score 20, diepte 1) Ha I need some of those with the flames!!!
[h4vfhh5] (score 19, diepte 0) Cowboy boots (Ariat)
[h4vc9nb] (score 18, diepte 2) The version with the widest base
[h4vws63] (score 16, diepte 2) Got mine for $70 on FinishLine, I'm guessing because they were a disgusting green color. Perfect for the bedside all shift! I won't wear any other shoes. Most comfortable I own.
[h4uf644] (score 15, diepte 0) I tried Danskos and they were the worst shoes I've ever worn. Tennis shoes were okay, I wore Brooks. Now I just wear Vans. Super comfortable, easy to walk in all day. Since they're cloth, I put shoe covers over them any time I suspect bodily fluids or bedbugs.
[h4v2htn] (score 15, diepte 1) I found they didn't give enough arch support. I had to put inserts in. Only bought 1 pair. Went back to brooks after they wore out.
[h4vh8mt] (score 15, diepte 1) My man.
[h4vdj5g] (score 15, diepte 0) Calzuro clogs 90% of the time, rubber, impervious and easy to clean. I find them very comfortable especially for ICU and OR when I am on my feet but not running around. Some people hate them but I wear them every day and love them.

For pure running around the hospital chaos, On Cloud comes in a waterproof version which is excellent. May get some blood on them but they wash off easily and are also basically impervious. Well made and over engineered for a hospital setting which is perfect.

Allbirds are comfortable for lounging and casual wear but are not particularly sturdy and are not designed for rigorous activity, at least the originals. I don't know about the newer running shoes they came out with.
[h4uvp6w] (score 14, diepte 0) Crocs for lyfe
[h4w2d6w] (score 14, diepte 1) New balance are the most comfortable shoes for work imo. Busy Ed tech avg 18k steps at work.
[h4va3ye] (score 14, diepte 0) Allen Edmonds because I need to look good while I do good.
[h4vklb5] (score 14, diepte 0) I know Danskos get a lot of hate, but I love mine.
[h4vivhv] (score 13, diepte 1) Me too.  Great arch support!
[h4vziuz] (score 13, diepte 3) I’ve found the wackiest colorways online for cheap. When you’re on the floors or even clinic, who cares. 

My current pair are a lime green. They make me go faster, or so I tell myself
[h4v5wc2] (score 13, diepte 1) Brooks are awesome and I will let them have a lien on my house if that is the only way I can afford a pair 😉.  

All jokes aside, I think my Brooks are the most comfortable shoe ever.
[h4up4al] (score 12, diepte 0) keen targhee and skechers d'lites. Big toe box, arch support. I unfortunately have the arches that ballerinas work for their entire lives. Add in hypermobile ankles and I need shoes with a large surface area just not to roll my ankles randomly.
[h4vimca] (score 11, diepte 1) Second the Cole Haan.
[h4v9fvg] (score 11, diepte 0) I wear On Running shoes, wide toe box, lots of arch support.  No back pain, and they last a long ass time.  

Cloudstratus is the model I use for my wide ass foot.
[h4v4sgj] (score 10, diepte 1) I second the Danskos suck sentiment. I have nothing constructive to add.
[h4vro8o] (score 10, diepte 1) The newer models aren't as clunky.
But apparently the chunky sneaker look is trendy again, at least according to my younger coworkers.
[h4ugxh2] (score 10, diepte 0) Altras
[h4v0uaz] (score 10, diepte 1) Just bought these based on previous recommendations on Reddit and yep they are awesome and also in sale now where I live so maybe also where you live…
[h4veqob] (score 10, diepte 2) Just got a new pair off of Adidas.com on their 4th of July sale!  On sale for $126 + an addition 30% off. Can’t beat the price. Gotta look for those sales!
[h4v1dxp] (score 10, diepte 0) Brooks or Hokas
[h4v7riq] (score 10, diepte 0) Vessi. They are completely water proof, washable, and comfortable👍
[h4v6lo7] (score 9, diepte 1) I personally like them for walking but they hurt my feet if I'm doing a lot of standing, ymmv
[h4unaze] (score 9, diepte 0) Solid, well made walking boots. 

Years of pre-hospital work before moving inside out of the cold has left a hangover for having damn good, comfy and sturdy footwear! 

I wouldn't wear anything else in an emergency department, and more and more colleagues are starting to do the same.
[h4veuxq] (score 9, diepte 0) DANSKO GANG 4 EVA
[h4vt1uu] (score 9, diepte 0) How? How am I the first person to post these??? 30% of the docs at my hospital wear these because they are literally clouds. Please OP and everyone else, try these. Please.

https://www.merrell.com/US/en/jungle-moc/17703M.html?dwvar_17703M_color=J002283#cgid=men-footwear-view-all&start=1

Just not the lame new blue color they’re advertising. Get the brown. You can wear them in clinic and hospital alike.
[h4vspq1] (score 8, diepte 1) Same!
[h4xu4ve] (score 8, diepte 2) Of course I am.
[h4vl1e1] (score 8, diepte 1) Brooks Ghost series have saved me from trying to get through 12s with severe plantar fasciitis.  Game changers.
[h4uhgpd] (score 7, diepte 0) Keen brand shoes for the large toe box and arch support inserts from 10 Seconds brand.  Works pretty well!
[h4vg87f] (score 7, diepte 1) I second Brooks!
[h4v077d] (score 7, diepte 0) Altras. The Torin plush is crazy comfortable. I have the timp and superior as well and cycle between them.
[h4vuj10] (score 7, diepte 0) Nike AF1s
[h4wanxy] (score 6, diepte 1) This one right here, sneaker head but also doctor so I'm constantly trying the new ones that drop and nothing comes close to ultra boost in comfort and utility (non slip, waterproof, etc) Nike react is a close second but I feel like it's less durable?
[h4v2om4] (score 6, diepte 1) Which ones do you have. ?
[h4v1fwy] (score 6, diepte 1) Guaranteed to make a kid run faster and jump higher
[h4vutng] (score 6, diepte 1) I got the Swiftwaters - they don't look like Crocs, wash easy, and breathe very well so I can wear them with my compression socks with zero swamp foot. Shockingly comfortable, as verified by 24h shifts on my feet.
[h4wl9di] (score 6, diepte 1) I heard Crocs were not good for long standing or walking because of no arch support, can somebody verify this? I heard it in my musculoskeletal lecture during M1. I own a pair myself but I never had to wear it for long time or worked in them
[h57j47d] (score 6, diepte 1) I've always wanted the flame ones but thought they'd be inappropriate in a burn unit
[h4vro8v] (score 6, diepte 1) I also wear On Running.  My old running shoes become my new hospital shoes.
[h4vn9a0] (score 6, diepte 1) I got a pair of Boston’s that I like the look of.
[h4viobl] (score 6, diepte 0) Ariat workbook. Best shoe I’ve ever worn. Feet never hurt. Great support
[h4vbesf] (score 5, diepte 3) Oh how I wish this was true!
[h4vbdtb] (score 5, diepte 2) Some berghaus ones for now, to be honest any good quality boots will do the trick
[h50d3m3] (score 5, diepte 1) I am in my 20s and also wear New Balance.
[h4v2r8g] (score 5, diepte 0) What type of feet do you have? There are great recommendations here. I wear Altras because of forefoot splay and I need a bigger toe box. Make sure you go somewhere that will size you, and by them in the afternoon or evening after you’ve been on them all day.
[h4v7afm] (score 5, diepte 0) Honestly I've found during my medicine residency that any kind of sneaker / dress shoes has been fine as long as it's not a 24 hour call. 
For those I've had good luck with ultraboosts and  brooks ghosts

I enjoyed the feel of the cloud shoes but found that long hours standing does not do the shins too many favours and ever since I lost their easy laces they've kind of lost their charm 

Different issue with blundstones which I once wore because they were comfy and would have the benefit of water and slip resistance.  Turns out my feet need to breath a little when at the hospital and they were sweaty as hell after the call
[h4vcn4y] (score 5, diepte 0) Birkenstock Londons. Very comfy once the cork gets broken in, and it's relatively splashproof against most bodily fluids. A pair lasts me about 4-5 years on average, with a resole that can last a year or two.
[h4vwm7j] (score 5, diepte 1) Omg--Louboutin pumps?  I hurt just thinking about those 5" heels!
[h4vawko] (score 4, diepte 1) Standard danskos were pretty bad for me too. I have a set of dansko wils that are wider, and way more comfortable.

Can't do running shoes anymore because I don't like getting my socks bloody in the OR.
[h4ulc0y] (score 4, diepte 0) Aasics Onitsuka Tigers, Saucony Jazz, New Balance 574, and Vans slip-ons.
[h4x5hp9] (score 4, diepte 2) Wow, really? I just got Allbirds a few weeks ago and they’re the most comfortable shoes I’ve ever owned. Not sure if I’m disappointed or excited that there are more comfortable shoes out there.
[h4ve4xr] (score 4, diepte 0) Allen Edmonds, working in clinic.
[h4vq1o4] (score 4, diepte 0) Etnies
(118 reacties met lagere score weggelaten)

=== THREAD gpbhze ===
SUBREDDIT: r/medicine
DATUM: 2020-05-23  SCORE: 544  REACTIES: 189
TITEL: /r/AskReddit claims you lose Iron through the base of your feet... WTF?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[frl5pxl] (score 818, diepte 0) >Furthermore, iron is fucking magic, and makes everything better. It is literally responsible for how efficiently your muscles, organs, and brain get oxygen. And not only that, but you can safely have literally quadruple the average iron blood content, with nothing but positives.

hemochromatosis says otherwise.
[frkwaak] (score 438, diepte 0) Bullshit on the internet? Say it ain't so
[frlawj4] (score 273, diepte 1) Who needs a working liver? What did it ever do for me anyway?
[frl16fg] (score 225, diepte 1) Foot strike hemolysis is real. Foot strike iron deficient anemia is not:

[https://pubmed.ncbi.nlm.nih.gov/22682343/](https://pubmed.ncbi.nlm.nih.gov/22682343/)
[frkx4jz] (score 217, diepte 0) The explanation there is all over the place, but intravascular hemolysis in runners with resulting iron deficiency is actually a thing. One hypothesis is that it's mechanical trauma from foot striking pavement.
[frl2iti] (score 177, diepte 0) I have a hard time believing this, especially since the guy who made the original post doesn't know the difference between platelets and RBCs.
[frlcm1k] (score 169, diepte 1) >When I was running distance in college, I literally took 3 sets of 3 (9 total) iron pills a day


This guy took all the compliance from my iron deficiency patients in residency, and they need it back.
[frlbfq0] (score 141, diepte 1) The constipation also says otherwise
[frl9vsx] (score 115, diepte 1) It's illegal to guess or lie on the internet
[frlfcxm] (score 112, diepte 0) I feel like this must be the kind of thing you learn in naturopathic school
[frlk2lh] (score 92, diepte 2) I love my liver, helps keep the Vodka coming.
[frlg0en] (score 92, diepte 0) Well duh. Iron is metal and metal is heavy and heavy things are pulled down by gravity and your feet at at the bottom so how else would it fall out of your body? Unless you walked past a magnet... but don’t get me started on that one!
[frl0x1b] (score 73, diepte 2) Intravascular hemolysis -> hemoglobin/iron leaks into the circulation --> gets pissed out
[frlqcoj] (score 72, diepte 1) >Take Vitamin C and avoid Calcium

To ensure maximum overload!

I reported it as misinformation because it is dangerous pseudo-medical advice.
[frlbwnc] (score 65, diepte 3) You should write UWorld explanations.
[frllj3j] (score 59, diepte 2) I'm just imagining how foul this guys shits must smell. Normal iron supplementation can make it bad enough, but this much, whew.
[frlyfty] (score 56, diepte 4) >Ironic

*hehe*
[frlb1df] (score 55, diepte 1) Oh come on, you know thalassemics are only chelated because of the autism!
[frlx5rg] (score 50, diepte 2) Platelets aren't red. This is a platelet transfusion. https://www.physiciansweekly.com/wp-content/uploads/2019/11/platelet-transfusion-plasma-blood-donor.jpg
[frmpb59] (score 50, diepte 5) I'm not sure cocaine counts as "a new med"... ;)
[frlai73] (score 45, diepte 2) I didn't know that, but now I've seen it on the internet, so...
[frlkwx7] (score 44, diepte 1) *Vibrio vulnficus has entered the chat*
[frlg951] (score 42, diepte 1) >Sometimes seen in distance athletes who sometimes run up to 140 miles/week.

Phew! Safe.
[frlltcz] (score 41, diepte 2) Can you imagine the constipation from taking 9 iron pills a day?
[frl5o6u] (score 36, diepte 0) Isnt this just referring March Haemolysis?
I was under the impression this was a rare of anaemia, and not generally something that happens to everyone to some extent.
[frlfy89] (score 33, diepte 0) Sounds like they mean "footstrike anemia"; basically a form of hemolytic anemia caused by excessive impact aerobic activity such as distance running. Sometimes seen in distance athletes who sometimes run up to 140 miles/week.
[frlzmjx] (score 32, diepte 2) Hemolysis during ultramarathons is real, but is it "foot strike" hemolysis? Seems arguable.
[frlt5at] (score 32, diepte 3) Who needs a properly functioning heart either?
[frlsq7q] (score 30, diepte 1) You know, it's always hard for me to know what to think of this.

While I'm always happy to hear/see that laypeople actually have some fascination for sciences and medicine and always want to encourage them to educate themselves on things that interest them and the scientific method as a whole; it's really hard when people are overly happy and ready to share their low to medium level knowledge while not knowing how to do so without presenting them badly.

There's a lack of critical thinking and an overacceptance of semi well-presented facts all over society and I frankly consider it dangerous, especially when it comes to medical topics.

I don't really know how to respond to these things besides saying that you shouldn't take advice from non-curated online sources, but I feel like that's already going to turn people off of reading up on stuff, which I'd like to avoid.
[frlxs4s] (score 30, diepte 3) TIL - I guess this is what I get for working in community pharmacy
[frlro6y] (score 29, diepte 0) I just straight up shove iron rods up my ass so I can get 5 min miles.
[frl0boi] (score 27, diepte 2) It’s someone who doesn’t know that anemia doesn’t necessarily mean that you lose iron
[frl9tt4] (score 27, diepte 1) I was taught that this is called boot march anemia. Soldiers who would march for hours would have petechiae on their soles from mechanical hemolysis.
Is this the same thing?
[frlwwi3] (score 27, diepte 3) Ironic cause all the docs I know keep pushing me to take iron supplements. Apparently being a woman means you’re automatically deficient in iron at all times.
[frlxced] (score 27, diepte 2) > I reported it as misinformation because it is dangerous pseudo-medical advice.

Hey, you did it! It was removed.
[frldfxg] (score 26, diepte 1) Yeah this sounds like some sort of rumor passed down from someone sharing a real diagnosis where the information gets distorted along the way. One theory I wanted to share could also be iron deficiency secondary to hookworm but March is more probable.
[frle8g9] (score 25, diepte 2) Yeah it’s known as exertional or March hemoglobinuria
[frlt4tj] (score 25, diepte 1) Exactly. Iron is heavier than Calcium, so it naturally goes to your feet. Only when a patient has Mercury poisoning are the feet not primarily made of iron.
[frlr7wx] (score 23, diepte 3) As a lawyer, trust me I can confirm.
[frlsxhr] (score 23, diepte 2) I couldn't help but notice how many people asked him what brand of supplement they should take. Ugh.
[frlxld0] (score 23, diepte 4) Yeah but I wouoldn't ask some rando on /r/askreddit. Especially not one who's displayed a remarkable lack of understanding of how the human body works.
[frlf4t8] (score 22, diepte 3) Honestly just sounds like a layperson with high school biology knowledge who got excited about knowing some fact about the body and now keeps parroting the half-correct half-wrong information everywhere
[frle5a6] (score 22, diepte 0) Hookworms? They get in through bare feet, right? So... indirectly up the foot to the gut, to GI blood loss, to Fe deficiency anemia!
[frls6e0] (score 21, diepte 1) "They're both red and really itty bitty, basically the same right?"
[frm96lr] (score 21, diepte 3) “I take 4x as much iron as I should!”

*Iron GI supplementation data would like to have a word with you*
[frlv87v] (score 21, diepte 3) Had strep throat three years ago. "Swallowing knives" was how I remember thinking of the sensation, and was the point that my stubborn ass agreed to go to urgent care. The intake clinician remarked on how I would tilt my head back before speaking; "hurts to talk" was my reply. The poc test came back pos. right quick, they sent me off w a script for penicillin, and the next morning I got reminded how amazing antibiotics can be, and why people get upset that not all treatments aren't next-day-instantly-feel-so-much-better-amazeballs.
[frlh9xz] (score 21, diepte 2) Right?? I run up to zero miles/week.
[frmcq60] (score 20, diepte 2) That’s some awful nice fascia you have there, would be a shame if I were to necrotize it.
[frlxbwo] (score 19, diepte 5) Unless your mom told you this on the internet its probably not true.
[frkz6nj] (score 19, diepte 1) Hemolytic anemia but why it cause loss of iron?
[frlg8up] (score 19, diepte 1) I think the guy is just really damn confused about march hemolytic anaemia and is pulling the information out of his ass.
[frmcw8l] (score 19, diepte 4) Well you were right about the itty bitty part so don’t beat yourself up :)
[frltzqy] (score 19, diepte 2) Top 10 things biochemists don't want you to know.
[frlqzlp] (score 18, diepte 3) Now add in some opioids for the resulting abdominal and rectal pain...
[frm4ci3] (score 18, diepte 1) > MD here.

Flair up! We're mostly MDs here.
[frm2aq2] (score 17, diepte 4) Well mine tried to commit cardiac ischemia last year when I took a new med, so me apparently.
[frmb503] (score 17, diepte 2) I take mercury because Mercury had wings on his feet, so I channel him through this self-medication, and it makes me run faster.
[frlq14o] (score 16, diepte 1) That’s why I eat my cereal with iron shavings, I’m pseudo doctor recommended it to me...
[frltbxj] (score 16, diepte 1) How about for people in the Southern Hemisphere? I bet you didn't think about that, smarty pants.
[frmbvmq] (score 16, diepte 0) The deleted comment...

“You lose iron through the base of your feet. Your red blood cells use iron to bond to oxygen, which it carries throughout your body. When you increase your foot falls through sports, running, volleyball, walking more, etc, you literally crush blood platelets in the base of your feet and lose minute amounts of iron. So when you start a new physical activity, like finally joining that pickup soccer league, you can spike into anemia extremely quickly. A lot of the fatigue, lethargy, and aches you feel in the first month will be from lowering your iron count. To counteract this, take pressed iron pills (not the capsules, they give huge stomachs aches) with meals. Take them WITH vitamin C, like fruit, and WITHOUT calcium, like milk. So if you eat cereal with milk in the morning, take iron in the evening with dinner, and don't eat anything with calcium. The same cellular process that absorbs iron, also absorbs calcium, and calcium takes precedent.
Furthermore, iron is fucking magic, and makes everything better. It is literally responsible for how efficiently your muscles, organs, and brain get oxygen. And not only that, but you can safely have literally quadruple the average iron blood content, with nothing but positives.
When I was running distance in college, I literally took 3 sets of 3 (9 total) iron pills a day. The average male count is 30 - 35 ppm, and Oregon doesn't even allow its athletes to race until they hit at least 75. I had a teammate (who ran a sub 4 minute mile as a freshman) who had 125+ ppm.
More oxygen in the blood is beneficial in basically every way imaginable. Faster recovery, faster thinking, higher brain functions, better sleep, etc etc. If you go on a strict iron supplement course, you will literally start to feel euphoric within a week or two as a consequence of your brain getting more oxygen, making you feel giddy and just downright happier.
To this day it's unbelievable to me how prioritised iron is in the athlete world, yet how seemingly unknown it is to everyone else. Besides daily vitamins, iron and electrolyte pills are the only 2 must-haves that will just make living feel better. One is for oxygen, the other is for hydration.
Fair warning, it will give you either constipation or diarrhea, especially when you first start, so go slow before ramping up. Also, the capsules with powdered iron in them give brutal stomach aches. The slow release pressed pills are absolutely the ticket”
[frm4zin] (score 15, diepte 2) Edit: just leaving this up to say that I think this commenter was correct and I was wrong once I thought and researched more about what they said. Very glad to have learned something!
[frlj976] (score 14, diepte 5) ummmmm i think you got a bootleg copy of uworld
[frltb19] (score 14, diepte 1) So *that's* how ATP works!
[frlmwgh] (score 13, diepte 1) The best bullshit pseudo-health advice has a sprinkling of actual science behind it
[frm95m0] (score 13, diepte 3) I will tread lightly here as I am not an MD but I would say a majority of college and professional runners have had problems with iron levels at some point in their career (both male and female). So much so that everyone on my team had regular blood tests throughout the season and were usually encouraged to supplement iron while training. Obviously my experiences are anecdotal but this is pretty much standard across the board for competitive distance runners, not just an isolated thing with one team.

Edit: Just saw your edit. I think weight definitely could be an issue. The most prevalent explanations I have seen put fourth are gastrointestinal blood loss and foot strike hemolysis. I also attended a lecture from a prominent pulmonary physiologist who suggested that elite athletes experience blood loss via exercise-induced pulmonary hemorrhaging such as seen in horses (though he didn't take it as far as saying that it would cause low iron). Honestly I have no idea what causes it, but it definitely is fairly prevalent in this very small subset of the population.
[frlu0zy] (score 13, diepte 2) That explains my constant headache!
[frm8rex] (score 13, diepte 0) You all laugh at this, but I was a varsity distance runner in college, and we literally had a nutritionist tell us a similar thing about hemolysis caused by foot strike.  I remember wondering, ok where does the iron go even if there is hemolysis, but never asked more after that at the time. Additionally, we had a decent amount of male runners who were supposedly anemic with no real cause.  Basically, this is not a completely unheard of thought in the exercise science world from what I understand.
[frlt0i2] (score 12, diepte 4) But you're a weird stranger, and my mom told me not to trust strangers!
[frlkvqd] (score 12, diepte 0) Well technically you could walk around barefoot and catch a roundworm through the base of your feet.  Which will burrow into your body, make its way to your lungs, cause you to cough it up and swallow it, make its way down your GI tract, latch onto the wall of your intestines, and cause an iron deficiency anemia.  So in that way, yes, you can lose iron through pathology involving the base of your feet.
[frlzh4q] (score 11, diepte 1) For this transgression he must pay the iron price.
[frn7nz1] (score 11, diepte 1) But it's a scientifically proven fact that oxidation of exposed surfaces is the leading cause of rusting.

Human body contains _iron_ in blood (haemoglobin) which is supplied to all the layers of skin.

Hence, corns & callusses = rusting of dermis ∝ iron loss

On top of that, almost everyone uses a pumice stone. It increases the rate of removal of dermis, thereby exposing more surface to oxidation, which further accelerates the rusting of dermis... ^/s
[frls1ma] (score 11, diepte 1) So I’ve run 5 years of D1 track and cross country and I would say about 70% of guys I’ve run with had problems with iron and anemia myself included. March haemolysis is one of the proposed reasons but the exact mechanisms aren’t really known. It’s extremely prevalent in distance runners though.
[frm2xkl] (score 11, diepte 3) What’s really fun (and I remember doing in a chemistry class a billion years ago), is separating the iron from the cereal and then attracting it with a magnet.  I remember looking at the sharp little bits and going “I mean I didn’t think they were lying but there’s actually iron in here”.
[frm2jrs] (score 11, diepte 5) Asking randos online for medical advice and then following it is about as helpful as if I just wrote all my supplemental needs on little pieces of paper, threw them in the air, and then took whatever was on the paper that fell closest to me.
[frler25] (score 11, diepte 1) Hello, hookworms, get in my feet!
[frmc0bk] (score 10, diepte 8) But I can't run because the iron makes my feet heavy
[frl14xr] (score 10, diepte 0) A lot of pseudo scientific bullshit is based on solid scientific evidence. They either don't understand it or wilfully twist the facts. Toxicology and especially drug adverse effects are ripe pickings for these people. Iron is panacea to this guy, for others its vit C, some back vit E. Copper is another favorite. Special drinking vessels are available for 'copperifying' the water. The list goes on.
[frmd5p7] (score 10, diepte 1) This right here is the key to understand pseudoscience.


People who believe in that stuff truly believe they are being logical by extrapolating existing studies/scientific evidence into other scenarios. If A = B and B = C, logically A = C, but in real life practice and in medicine especially, A=/=C because some unforeseen part of the equation that we have not discovered.
[fropphi] (score 10, diepte 6) If it’s on formulary, it’s a med. Anyone could confuse route of administration, frequency, and dose. By a few orders of magnitude. And it’s easy to get mixed up between “on formulary” and prescribed to me.

Bedsides, how else are you supposed to treat all the nosebleeds caused by insufflation?
[frmo3tv] (score 10, diepte 4) >  I remember looking at the sharp little bits and going “I mean I didn’t think they were lying but there’s actually iron in here”.

The classic "theoretical scientific knowledge of *thing* meeting practical experience with *thing*" confusion. I remember it well. I too had a brief, "Wait, like, *iron* iron? I mean that makes logical sense but I guess I thought there was some kind of 'food' iron or something? Am I an idiot?"

Then it happened again but way worse during physics labs. E&M man. Stuff's *weird.*
(113 reacties met lagere score weggelaten)

=== THREAD 1234k2k ===
SUBREDDIT: r/Nurses
DATUM: 2023-03-27  SCORE: 28  REACTIES: 102
TITEL: Shoes for nursing
POST (source_id=post):
Hi guys!

So I’m actually a waitress that works two jobs. I’ve gotten not so good recommendations so far and I’m desperate to learn what shoes you guys wear throughout your long days. I’ve tried so many insoles so I’m looking for actual shoes or even a good shoe and insole combo. Thank you guys in advance! I appreciate it a lot!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jdt7m5c] (score 33, diepte 0) I just got my feet analyzed at a running shoe store and found out I have high arches. They set me up with some insoles and Hoka Bondi 8’s. Most expensive shoes I ever owned (with the insoles) but so worth it! I’ve only worn them one shift so far but my feet already feel better!
[jdt8cmb] (score 13, diepte 0) Dont forget the support hose!
[jdt8tnm] (score 13, diepte 1) Compression stockings, yes, every day!
[jdtnvxf] (score 11, diepte 1) I bought some Hoka Ones because of back pain and they have been amazing for me! It was odd getting used to the arches, and they were expensive.  But after my first 12 hour shift, my feet didn't hurt from those arches, so I'm glad i didn't just give up! They have been very good to me over the past few months, so I second your suggestion!!
[jdtfx6p] (score 11, diepte 0) Wait a minute.   Are you a waitress who’s also a nurse?  If you’re looking for shoes for the restaurant, keep in mind that most (if not all) of these recommendations will not meet non slip standards for working in restaurants.
[jdtu1ry] (score 8, diepte 1 OP) As terrible as it sounds a lot of the restaurants I’ve worked in don’t actually care about non slip. At this point I’m even willing to buy the non slip shoe covers as long as the shoes are comfy!
[jdu0d65] (score 7, diepte 3) More important than the shoes IMO. Mediven is a great brand!
[jdtas4b] (score 7, diepte 0) On clouds! I’ve tried just about every shoe are work and I SWEAR by these! I’ve gotten who knows what types of liquid on these and every time they wipe down like a charm. I also never ever have foot/leg pain which I’m picky about since I had full right ankle reconstructive surgery too. Trust me 10000/10 recommend (plus they’re cute lol)
[jdt74lz] (score 6, diepte 0) Hoka Bondi 8 or Hoka Cliftons. Take their shoe quiz! That’s how I found my shoes.
[jdu8hi8] (score 6, diepte 1) Another Hoka fan here! I was recommended them by a podiatrist. I have flat feet, tight calves (recently discovered I'm likely autistic, which explains childhood toe walking) and am hypermobile in some directions, and hypomobile in others (I can't cross my legs, but am fine sitting in the "w" position).

Like previous poster I'm replying to, I recommend OP gets their gait and feet analysed.

I budget for a new pair every year. I had bondi's for a few years, and this year have tried Gaviota 4's.

Also, I highly recommend getting compression stockings. Not common for UK Nurses to use them, but I understand they're far more popular amongst USA Nurses. I think it'll only be a matter of time for UK Nurses, especially with how there are so many with fun patterns now!
[jdu8ijp] (score 5, diepte 2) I budget for a new pair every year
[jdt5xa3] (score 4, diepte 0) I really like hoka bondis. I’ve tried the clove and they’re very uncomfortable
[jdtq6f2] (score 4, diepte 0) Hoka Bondi has a faux leather version that makes them fluid resistant, I usually wear a 7.5-8 but got a 9, the wiggle room is amazing!
[jdtzqms] (score 4, diepte 0) If you’re looking for good comfy shoes that aren’t going to break the bank, I highly recommend crocs. They may not be the most fashionable shoe on the market but damn are they comfy. I’m also a disabled veteran with back and feet issues (government issue combat boots are horrible) and they save my back and my feet. Get some good thick comfy socks too. Take care of your feet and they’ll take care of you. 

Signed-
An RT in a Level 1 trauma center
[jdt5wrk] (score 3, diepte 0) I'm partial to Saucony
[jduy49l] (score 3, diepte 1) Hoka Bondi 8 for sure. But don't buy from Amazon as they're 233 on Amazon and 165 on hoka's website. Either order from site or find a store who sells them.
[jdv06rm] (score 3, diepte 1) I had mine looked at once, the lady asked me where my arches were. You could see my heels, ball of my foot, and toes. My arches though? Nowhere to be seen. Lol
[jdtdkqv] (score 3, diepte 0) Hoka Bondi. The best imo.
[jdtdt8b] (score 3, diepte 0) I really like Asics, but the best thing I ever got were UpStep insoles. They send you a mold and you step on it and send them back. They are custom made and A-MAZING!
[jdtj197] (score 3, diepte 0) ASICS purist here
[jdtk78a] (score 3, diepte 0) Hokas changed my life lol
[jdtku1d] (score 3, diepte 0) I'm always going to recommend getting your feet analyzed at a running store and see what they say, because your gait and step and arch are probably going to be different from mine and affect how the shoes fit you.
[jdtopro] (score 3, diepte 0) I’m a man and wear Birkenstocks. You wouldn’t believe how many steps I get out of them and they’re super comfy.
[jdt72z9] (score 2, diepte 0) You'll just have to try different ones out! I tried Hokas and liked them, but I'm super heavy on my feet so I feel like I wore those bad boys out pretty fast. Some people love crocs, hiking boots, etc. Just try different things.

I've been wearing EMS boots and love them. I like the combat boot style, and I know they are built to withstand all the nasty stuff the ER has to offer. I don't feel bad about stepping in everything and I dig the ankle support. But those aren't for everyone.
[jdv8zs0] (score 2, diepte 2) I’m obsessive about my compression stockings.  I switched from bedside to a desk job but I still wear them, because my feet swell when I just sit.  Going on a long car ride or flight?  I wear them.
[jdvohfr] (score 2, diepte 3) Samesies!
[jdtgugk] (score 2, diepte 0) clove!
[jdtkdww] (score 2, diepte 1) Love my cloves! In terms of comfort of the sole, I’d say they’re comparable to any other decent sneaker out there. But the waterproof top is worth gold to me. I can’t tell you how many gross things have spilled - where I’ve been able to wipe it off with bleach, while my coworkers have stressed about it getting into the mesh of their sneakers.
[jdtksdb] (score 2, diepte 1) Loved how clean-able they are but really not very comfortable. Do you use inserts in yours?
[jdujtl2] (score 2, diepte 1) Same!
[jdtl83f] (score 2, diepte 0) I love both Hoka Cliftons and Brooks Adrenaline, both have great support and are comfortable for long shifts! Also compression socks always!!
[jdvzw8u] (score 2, diepte 3) I second this I’ve had two pairs of bricks for over five years now and have never had this issue. Them wearing out in four years makes me question the authenticity of your shoes
[jdtsc0u] (score 2, diepte 0) I’m a PT not a nurse but I recommend superfeet orthotics in a comfortable sneaker. Just make sure first you are actually changing the shoes out as recommended which I think is every 6 months to a year depending how much you walk.
[jdufth0] (score 2, diepte 0) I get really bad plantar fasciitis and shin splints, even with Brooks and Hokas... I use pro compression socks and Vionics and haven't had issues since.
[jduvp6m] (score 2, diepte 0) I went to a running store and got my feet analyzed. I get Brooks Ghost and insoles for high arches. Always wear compression socks. I also get new shoes about every 4-6 months when they start wearing out.
[jdt6u6y] (score 1, diepte 0) I wear a waterproof Colombia trail running shoe. Really stable
[jduc30d] (score 1, diepte 1) I grabbed some Hoka Bondi 7 for my 12 hour clinicals, definitely better than the garbage Adidas I was wearing. I also have a pair of brooks that I wear to the gym, would also recommend the brand.
[jdup0q0] (score 1, diepte 3) Definitely upping my shoe budget for the next pair, completely worth it!
[jduroi1] (score 1, diepte 1) I went to a running shoes store as well and ended up with Hoka Clifton 8s. I used to have plantar fasciitis, which resolved after 3 weeks. My legs are never tired, my ankles don't roll. 

I now have 3 pair, my daughter, who is an active climber, had 2 pairs, including one for hiking. Yes, they can be pricey- they are cheaper on the Hoka site compared to going to a store, but they are worth every penny.
[jdvblsj] (score 1, diepte 1) Also a Hoka fan. Rincon or Ones.
[jdwpcdb] (score 1, diepte 1) I definitely need to do this. My Achilles is killing me. It feels like it’s on the verge of snapping.
[jdzu1q7] (score 1, diepte 1) What insoles is it
[jdt7opo] (score 1, diepte 0) Oofos
[jdtu3cg] (score 1, diepte 2 OP) I haven’t heard this yet! Thank you!
[jdxbg1w] (score 1, diepte 1) Amazon has a great selection!
[jtcqpot] (score 1, diepte 1) But….which on clouds… also had three foot surgeries so I really need to know lol looking at the cloud monsters right now
[jtcs296] (score 1, diepte 2) I got the on cloudnova’s and a whole year later of wearing them every single shift they still feel brand new 🤩 I had total right ankle reconstruction surgery too and not a single problem with them
[jtcv8be] (score 1, diepte 3) Sweet thank you
[jdtbumi] (score 1, diepte 0) Hoka Bondi 8 or Adidas Ultraboost
[jdtcnaa] (score 1, diepte 0) Hokas or Altras! I second the recommendation to get fitted at the running store. Also you have to wear compression socks. That’s what made all the difference in feet pain for me!
[jdtez88] (score 1, diepte 0) Please check out Keen Utility Footwear. I just bought a pair and I love them.  They have lots of styles and colors.
[je3ehr7] (score 1, diepte 1) Long term retail employee. 

I had plantar fasciitis and the podiatrist suggested New Balance because of some metal or something? I bought a pair and even a week later I was still in agony. I went to a mom and pop shoe store and shared my plight, and the owner came over and said ‘You need a pair of Keens’. Keens are expensive. But! She found me a pair in my size on the clearance rack. They were ugly as sin! (for a 20something year old). Still, expensive - and after a full day of wearing them my feet stopped hurting. 

I’ve been a loyal AF Keen owner, with at least ten pairs in the last eight years. All I wear to work are Keen Targhee. 10-18 hour days and the **ONLY** time my feet start to hurt is when I need a new pair of insoles or a new pair of shoes.
[jdtfebx] (score 1, diepte 0) I can wear my hoka Cliftons for 12 hours and my feet don’t hurt at the end of the day. I was waitress for a long time too, so I know what it’s like for my feet to ache!
[jdu2sa4] (score 1, diepte 1) Absolutely adore my cloves! Best nursing shoe I’ve tried thus far!
[jdtgwml] (score 1, diepte 0) I went and got my feet looked at by the walking company at the mall 8 years ago and I still buy the insoles they recommended. Feet life savers !!! 

The brand I really love and have three pairs of are called sanita. 

I also have the nurse mates slip sneaker with the walking company insoles. 

I got happy feet when paired with my compression socks 

 https://www.sanita.com
[jdtk6hm] (score 1, diepte 0) Dr schoels work insoles
[jdto62a] (score 1, diepte 0) I don't know about waitress shoes, but I have custom insoles from Fit My Foot (formerly WIIV). I absolutely love them. I have them in my work sneakers and my regular sneakers. 

And then I also wear compression socks from Procompression. 

And my work sneakers have a wide toebox.

I've found that this combination is ideal comfortable for 12-16 hour shifts. I may be tired after, but my feet don't fail me.
[jdtod73] (score 1, diepte 0) I love the Hoka Clifton’s, but their new models don’t fit my feet like my old pairs did. I switched to Altra Lone Peak 6 a few weeks ago, and just ordered a couple more pairs to cycle through. Love the wide toe boxes. 

I second what a lot of people here have said and recommend getting fitted at a running store- that’s what I did originally and then just looked for the same or similar shoes on sale elsewhere.
[jdtzac5] (score 1, diepte 1) I loved the way my feet felt wearing my birks, but both shoes completely split across the balls of my feet within four months and I’m not willing to buy brand new $100 shoes that frequently, so I compromise on croc bistros. Super comfy and nonslip
[jdu21va] (score 1, diepte 2) I’ve worn my birks for several years now and they’re still wearing great.
[jdtosya] (score 1, diepte 0) i love timberlands. i find them very comfortsble. if you want something lighter, nothing beats nike airs.
[jdtpera] (score 1, diepte 0) Everyone I know loves Hokas but they didn't work for me. Look at Dansko clogs - you'll never want to go back.
[jdtrfr8] (score 1, diepte 0) Balas have compression socks built into it and memory foam soles with higher arches. I like em for clinicals.
[jdtrn4l] (score 1, diepte 0) Balas have compression socks built into it and memory foam soles with higher arches. I like em for clinicals.
[jdtroj9] (score 1, diepte 0) Adidas Ultraboosts!! I used to stand on concrete all day and once I purchased those, with my high arches, no more foot pain or aches anywhere!
[jdtzmb2] (score 1, diepte 0) On running cloud shoes for high arches and narrow feet
[je35sdj] (score 1, diepte 1) This! I've tried so many brands of shoes but crocs absolutely win for when you have to be on your feet all day.
[jdu1g0s] (score 1, diepte 0) I swear by Ofoos.
[jdu2h1f] (score 1, diepte 0) Altra &amp; Hokas!
[jdu2x2d] (score 1, diepte 0) cloves are nice but hokas are unmatched!!
[jdu5jzz] (score 1, diepte 0) Alegria x10000%. 

You will never be comfortable in another shoe again though. Beware. Hahaha
[jdu5zo0] (score 1, diepte 0) Vessi!
[jduheyn] (score 1, diepte 0) [https://www.spenco.com/rx-orthotic-arch-3-4-length-insole-women-s-7-8-5-men-s-6-7-5.html](https://www.spenco.com/rx-orthotic-arch-3-4-length-insole-women-s-7-8-5-men-s-6-7-5.html)

I've worn these in my Nikes for about 12-13 years. They were recommended by my ortho surgeon and covered by my insurance.
[jduijur] (score 1, diepte 0) I love my hokas! I’ve tried 2 different styles and both were great. I personally did not like cloves. They were too flat and the material is not breathable so my feet sweated all night
[jdujety] (score 1, diepte 0) No amount of recommended nursing shoes helped me until I started wearing Birkenstocks. Took time to break my feet in but now I never have any foot pain.
[jdukru5] (score 1, diepte 0) Team Hokas!
[jdulwme] (score 1, diepte 0) Barefoot/minimalist all the way!
[jduqx2v] (score 1, diepte 0) Love my Hokas 😍 also, as others have said, compression socks are a must!
[jduu5r1] (score 1, diepte 0) Go to a running store and get your feet analyzed to find the shoe best suited and that feels the best for you. Also, go for the insoles. I ended up with Asics that are great for my high arches and saved myself about $100 by ordering the 2021 pair that came out 2 years ago online instead of the new 2023 pair of the same model.
[jduw6qs] (score 1, diepte 0) I love my nurse mate shoes, specifically any of them with the align feature. They are non slip and fluid resistant and have great support. 

Many of their shoes are on sale right now!
(25 reacties met lagere score weggelaten)

