# Label-batch batch_0393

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
Schrijf het resultaat naar `batch_0393.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 7blety, 413c8s, 1j0xc2e, 1xrwvkh).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 7blety ===
SUBREDDIT: r/BarefootRunning
DATUM: 2017-11-08  SCORE: 12  REACTIES: 31
TITEL: Basketball Shoes
POST (source_id=post):
I'm looking for a pair of minimalist shoes good for basketball. There was an older thread but I wanted to revive the topic.

Has anyone played basketball or high intensity sports with a lot of natural movement in minimalist zero drop footwear? And I don't mean casual pick up and play but at a decent level with hard cuts and high intensity. Any recommendations? I'm looking for something with great grip on the court in particular which I feel a lot of running shoes would lack.

For the record, minimalist shoes are the first shoes I've ever owned that didn't give me pain in my feet. I own a pair of kobes and I get a lot of pain in my feet when I play (due to what I believe to be heel, toe box and cushioning) this is a recurring theme with every basketball shoe I've ever owned.

I've looked at the vivobarefoot motus. The issue is none of the reviews I've seen online come from people who actually play basketball or some kind of sport. They're all runners who say "I believe this shoe would be better suited for X"

Anyway, please let me know what you guys play in that has a wide toe box, zero heel drop

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dpj509t] (score 5, diepte 0) I wear NB minimus for every sport, they work fine. The only downside is having your foot stomped on will hurt more.
[dpj66ix] (score 3, diepte 1) I was wearing the minimus mc60 for tennis before the motus. Definitely preferred the way they looked, and would probably still be wearing them today if they hadn't been discontinued, but I wore a hole through the sole around the ball of my right foot in about 6 months. Motus do seem to stand up a little better, fwiw.
[dpjbn7o] (score 3, diepte 0) I also play tennis (on a fairly good level), on clay in summer and various indoor surfaces in the winter. For clay I use VBF Primus, indoors the Leguano Aktiv (https://www.leguano.eu/produkte/aktiv.html) - not sure whether they deliver outside Germany/Europe. The VBF are wider, but since the Leguano are very soft, they are also pretty comfy.
[dpjibbr] (score 3, diepte 0) Great question!  I've been wondering the same thing.  
I've recently started doing research and have learned how the foot needs to feel the ground, the toes need space, etc.  I bought a pair of Vivobarefoot motus because their site said they would be good for basketball and other sports.  
I played basketball in them this past Saturday and the shoes held up fine but I don't think my feet were strong enough and ready to play ball in these shoes.

I was more conscious of running on my forefoot while going up and down the court. 
I had no problems cutting and jumping, although I'm not able to cut and jump at age 39 the way I used to.
My heel did get stepped on from behind and the shoe came off briefly.
After playing I noticed that my feet and were sore in different ways. My achilles were sore b/c I believe I played competitively before my feet were ready.  My knees were sore but not as bad as when I wear regular basketball shoes.  

In short, I would recommend the Vivobarefoot Motus but I advise making sure your feet are strong enough before playing.
[dpj3v53] (score 2, diepte 0) I play hard court tennis in the motus. I hate the velcro straps, but after four months or so of use a couple of times a week, the shoes have held up reasonably well. Any more specific questions you have?
[dpj8uuh] (score 2, diepte 0) I have been wearing merell vapor gloves since february and like them alot. I do lots of parkour and tumbling so I know they have been holding up well for a high intensity sport. Great grip
[dpjlkgh] (score 2, diepte 1 OP) I was looking into these as well and it seems like it's boiling down to either these or the motus from vbf.

Price point Merrell wins but I'm wondering about durability as well as grip. How is the grip for the merrells?
[dpledzv] (score 2, diepte 5 OP) Yea if they're about the same width as your average minimalist shoe should be good :) gonna buy a pair of these along with a pair of vivobarefoots :) thanks for the recommendation!
[dpjgtjf] (score 2, diepte 0) i want to say chuck taylors, however...... no wide toe box

and heavy for what they are.

while i dont think the're a basketball shoe.. tadeevo has some reviews saying they're a grippy shoe (then again, no clue since i never see them mentioned)

ani brand hightops look ok, but might lack in toe box width
[dpleewz] (score 2, diepte 3 OP) Thanks a lot! Im gonna order a pair on black Friday. I hope it goes on sale lol :)
[dpjkunh] (score 1, diepte 1 OP) Are the velcro straps uncomfortable or is it more of an aesthetic thing? How are they grip wise? How does lateral movement compare in barefoot shoes to regular shoes?
[dpjn7tl] (score 1, diepte 2) Just an aesthetic thing. You can feel the straps if you try, but that's never really bugged me.  

Grip wise, I've been happy, but I think grip is probably less of an issue on tennis courts than on a wooden basketball court. Unfortunately, I haven't had the chance to try them on that kind of surface, so I can't weigh in on that. Will say that the soles feel a little more plastic-y than the ones on my New Balance or Merrell shoes. Grip is probably worse as a result, but I don't know whether the difference is enough to cause issues. If no one else can help you here, Vivo are pretty responsive on Twitter, so it might be worthwhile to try reaching out to them there.  

As for lateral movement, I actually feel more stable in barefoot shoes. Since the soles aren't flat, landing off balance isn't really an issue, and there's no edge of the sole to roll over when/if you do land off balance. In general, my knees seem to be happier, too, but I do occasionally have issues with heel slap and accompanying knee pain on points where I have to unexpectedly go into a full sprint.
[dpkklhi] (score 1, diepte 3 OP) Thanks a lot for your feedback. I am worried about occasional heel slaps. Especially when it's hard to be aware of it on rebounds for example. Tbh I'm heavily leaning towards the motus at this point
[dpwbl2o] (score 1, diepte 2) How often did you play a week during those 6 months?
[dpy4sfw] (score 1, diepte 3) I'd guess about 3x / week on average
[dpzvjub] (score 1, diepte 4) Oh wow that's pretty good.
[dqbw66y] (score 1, diepte 1) Yeah I use my pair of NB Minimus trail V1 shoes and how their outsole wraps around at the edges, combined with a strap over the forefoot and heel counter makes them great for abrupt stops and turns.
[dpjlspu] (score 1, diepte 2) Theyre my go-to for jumps that are sketchy and i need a good grip. Other nikes and tennis shoes are ok but merrells are great for grip on all types of surfaces ive been on so far. Havent played basketball in them but i imagine they would do very well
[dpjlv1t] (score 1, diepte 3) Very durable so far almost no sign of wear and ive been using them steadily for a few months.  Theyre not my everyday shoe but they are holding up well either way
[dpkeh4k] (score 1, diepte 2) I wouldn't recommend the vapor gloves for anything but running. I wore mine for indoor sports for a month or so and they already developed holes in the uppers. They grip well, but are not build for the constant breaking and accelerating and sideways movements. Chinese Feiyues (look out for the ones with the green triangle underneath the soles) is what I've been wearing two years now for indoor sports (including basketball). They hold up pretty good. (Had to mend parts of the upper rubber back to the shoes recently with shoe goo for the glue was not holding up any more). But you can buy them for around 20 $ (off amazon for example) and you can go trough 3 or more pairs before you have spend the money you would on a pair of merrels. The Feiyues have a thicker sole than the vapor gloves, and they are zero drop and very flexible and as wide as the vapor gloves. I recommend to try them first before spending (unnecessary) money on more expansive shoes.
[dpkkonn] (score 1, diepte 3 OP) Good idea. I've looked into the feiyues but I was unsure about width. I might try them. While Barefoot is nice, a thicker sole also provides some more cushioning. All I'm really looking for is zero drop and wide toe, cushioning is a plus tbh because I know I'm gonna have heel slaps when balling
[dpkkwrx] (score 1, diepte 3 OP) Just to confirm, the feiyues are wider than converses?
[dpklt0h] (score 1, diepte 4) I have never owned any converse shoes, so I can't compare them. But they are rather wide and should work for you if you don't have extremely wide feet.
[dpkc07r] (score 1, diepte 1) I just noticed that Leguano does have a US distribution (https://leguanoshoes.com/). Wanted to mention as you seem to be worried most about grip - they actually have the best grip of all minimalist shoes I know (VBF, Merrell, Joe Nimble, Solerunner) as their sole is a very flexible rubber (most shoes only bend up, these are more like ballet shoes in their flexibility). They only get slippery on snow and ice.  
They are expensive, though... ;-)
[dpkkinv] (score 1, diepte 2 OP) Thank you for sharing! These are on my list too. Haha money is a factor but given what I spent on orthotics in the past that never helped, I can afford this Loool. I just hope they last
[dpjl1pv] (score 1, diepte 1 OP) Hey thanks for your response! Do you feel like there were issues when landing from your jumps? Perhaps the instinct to land heel first?

Also, how do they do in terms of grip? I'm a guard and rely a lot on grip to get around and make quick speed changes. Do they do well or will I experience a lot of slipping? 

Personally, I don't want to wear barefoot shoes because I'm scared of form and injury, but I have never been able to wear regular shoes without pain haha

Your response is making me convinced that the motus is the way to go :)
[dpksbge] (score 1, diepte 2) No problem.  On most jumps I didn't feel any issues but I definitely noticed that there was less cushion for landing.  I didn't feel uncomfortable playing but I was not used to my feet being that low to the ground and that type of shoe.  

I don't think you have to worry at all with grip.  I seem to have plenty of grip and I think that using this type shoe might even improve your grip, cutting, stopping, starting abilities.

Again my suggestion is that you give them a try but strengthen your feet first, practice with these shoes perhaps by yourself or playing one-on-one until you feel confident and comfortable in these shoes. 

Keep me posted!
[dsu5c33] (score 1, diepte 4 OP) Quick update for those of you interested: 
I got the Motus and have logged in about 3 hours of basketball with them. Here is my review:
Grip:
-The grip is good, not great. If you compare the grip with other basketball shoes (such as the Kobe 11s), they're lacking. If you compare other barefoot shoes, they're pretty good. As a guard, if I were to put my Kobes at a 10, I'd put these at a 6 for grip.

In terms of how it feels, you will play worse. It amazed me how much I relied on my cushioned shoes for cuts, and being explosive overall. Things were a lot slower for me, and I definitely did not play as reckless as I used to play. You feel every landing, you feel it all on your feet. I think since it was my first time, I was also more careful and that may have been a factor. However, overall, I did feel slower and less explosive. 

A lot of my moves are a lot harder barefoot. Abrupt stops, stutter steps, hard crossovers.. I heel slapped when I did these moves at first, and it hurt like a bitch. It took me some time to correct my form so that I wouldn't have pain... but that's the thing :) Going barefoot helped me see bad form that hadn't been fixed in years. 

I'd say the biggest challenge is defense. Being a lot slower with the shoes, and also lateral movement being slower makes things difficult. It's hard to keep up with explosive guards now. I had a couple of heel slaps when playing defense, and it made it tough. 

The thing about being barefoot is... your feet get stronger, and you don't need to rely on the shoe. I've played a lot of basketball in my life (I used to play from 10am - 10pm (bring my lunch to the court) when I was younger, and never in my life have my feet been as sore as they were after playing in minimalist shoes. They were exhausted, and it felt good knowing that I worked them. I'm pretty sure that as I play more and more, things will only get better.

Overall, I'd highly recommend these shoes, and I'm happy with my purchase. It definitely takes a lot of adjusting when you play in these shoes. Especially for a guard (I play a bit like D.Rose before all the injuries), there are a lot of adjustments to be made. However, I could already tell that at the end of my session, I was playing a lot faster than I was at the start of my session. Your feet only get stronger (one basketball session worked me way more than a barefoot running session). Very happy with my purchase. Check them out :) If anyone else has any other suggestions, keep listing them!
[joct9qx] (score 1, diepte 5) How has your barefoot basketball been since this post? I'm looking at the market for barefoot bball shoes and just feel indecisive. I noticed you said you were slower on defense, which was counterintuitive. I'd have thought the shoes would be lighter and you'd be able to accelerate more quickly. What's the reason you were slower that I'm missing? Have your barefoot feet conditioned and adapted well to playing in minimalist basketball shoes? Have you regained any skill lost from the transition as you've gotten used to thing? Jump any higher? Really curious of your thoughts. I'm not a guard, but I'm tough on my body and my feet are always so sore after b-ball wearing industry standard clunky shoes (high tops for "stability" from all the ankle rolls in highschool playing on the driveway). I'm 6'2", 210lb, and run hard on outlets and am banging for rebounds, jumping and boxing out. It's my one day of cardio every week and it's wonderful. I would just like to not be so sore afterwards, but maybe that's inevitable with my age (30s). I wear vivos over 70% of the time outside of basketball. I have boots and dress shoes and some other sneakers I'll wear if I'm going out or doing something that one of my vivos can't dress up to. All that's to say, my feet are pretty well-conditioned to the barefoot life and I'm trying to convert yet another shoe function over to minimalist shoes. Would appreciate any insight you can offer.
[kype1yd] (score 1, diepte 5) +1 to an update on the motus for Basketball
[dpk9hof] (score 1, diepte 0) I use five fingers KSO for Badminton, and found them really good, secure and grippy.  May be a bad choice if you don't want to attract attention.
[dpkgvzq] (score 1, diepte 0) I'm an actual owner of the VB Motus and I'd give it a thumbs up for basketball. It has superb midfoot lockdown because of the strap which is why it likely gets so much spotlight for potential CrossFit usage. By that same notion however, this midfoot lockdown should translate well into the cuts and required agility that one would require in a sport like basketball.

Cheers,
- Sizart
[dpkkpch] (score 1, diepte 1 OP) Thanks a lot for this feedback :) I'm just gonna wait till black Friday but I think I'm gonna buy em
[dqdn4mi] (score 1, diepte 0 OP) Hey guys, wanted to update with my experience - I got the feiyues and I'm waiting for the motus to come in the mail.

Playing bball in the feiyues was a cool experience. I have flat feet, and I could feel my arch on fire after playing. So it was really good for strengthening my feet. Overall, it wasn't hard to adapt to playing in these shoes ans they held up well. You should be able to adjust quickly. I feel better playing in these than I do in any bball shoes (I've played in a lot). Court feel is really good which is nice.

Unfortunately, they weren't grippy enough for bball. I was sliding, and slow on my crossovers and drives because I was slipping. Granted, the floor was a little dusty but I can tell it's not the greatest. As a guard who relies on speed and direction changes, this was a flaw. 

I'm happy with these for 15$. They're a great shoe for anyone curious to see if barefoot shoes are a Goood choice for your sport. I just ordered the motus and they should be coming soon will update.

This is the first time in years I've played bball with little pain. Bball shoes kill my feet, and I'm hurting a lot whenever I play. Because there wasnt much pain, I played well. I almost gave up on basketball because of all the pain so barefoot shoes saved the day :) I ordered the motus. Hopefully they're more grippy. I'll let you guys know!
[j5vdmmd] (score 1, diepte 0) Hi there, I have been playing morning pick-up basketball with Xero's HFS (red) for the past 3 weeks (Link below) and have been running a bit and working for the past 1.5 yearish.

My teammates have repeatedly gave kudos for my hustling skills and lock-down defense on defense (kind of). 

&#x200B;

I have ran with these on my 1\~2 mile (intermittent) runs as well. I don't have problem with landing on my feet. My achilles don't feel sore at all. 

I noticed that my the heal part and the ball part of the soles are tearing apart slightly. In that case, I may start adding the 2mm cushion pad that comes with the shoes.

I would make sure your calf is strong enough before playing at your full intensity in basketball. Today, I played about an hour long 10 pts game (non-consecutively) today. I slightly pulled my calf on my kicking foot. I missed out in the middle of the last game, as I did not want to pull it more.

(Possible contributing factors)

I hydrated myself in the morning.

I skipped breakfast and no coffee.

&#x200B;

My plan:

I stretched my calf and quad right after playing the ball. I also put my calves in cold water, and probably cool it again few times before my next pick-up game. I may wear tennis shoes in my next pick-up basketball, until I heal my calf. My teammates told me to wear a basketball shoes to cushion the impact.

I hope barefeet shoes are working well for you.

[https://xeroshoes.com/shop/shoes/hfs-men/](https://xeroshoes.com/shop/shoes/hfs-men/)

=== THREAD 413c8s ===
SUBREDDIT: r/BuyItForLife
DATUM: 2016-01-15  SCORE: 56  REACTIES: 31
TITEL: Recommendations greatly appreciated footwear for
POST (source_id=post):
Walking outside in like city setting. Needs to be good for people who have sweaty feet so highly breathable allowing I guess soles of feet to breathe if that's possible? AFAIK synthetic seems to make your feet sweat more and retains odor...

**mostly been finding like boat shoes which I'd rather not wear ** since every one I've tried within minutes I can feel my feet sweating. Whereas in some timberland boots takes maybe almost half an hour of walking before I notice my feet getting sweaty wearing merino wool socks. 

Using foot powder to reduce feet sweating is possible and I do that from time to time. 

**open toed slippers/flip flops best**? or is there some other alternative to boat shoes as slippers for walking outside, when you do not want to wear boots or sneakers.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cyz88vx] (score 60, diepte 0) /r/titlegore
[cyzgnlh] (score 16, diepte 1) It actually works better backwards: "For footwear, greatly appreciated, recommendations."
[cyzagd6] (score 14, diepte 0) My go-to is always Birkenstocks. I can walk for days in their sandals, and my feet never hurt.
[cyz9wwe] (score 8, diepte 0) Teva sells a sandle for in the neighborhood of $60 dollars that is really comfortable and durable. My dad has had his for about 25 years. They've seen salt water fishing, pools, hikes, you name it. My SO has had a pair for 5 or 6 years now. I own a pair as well. They fit well and are easily adjustable for different purposes and are especially cost with a good pair of socks.
[cyzk2wn] (score 7, diepte 1) It was pretty much self-post clickbait, and it completely worked on me. "You'll never guess what this redditor wants quality footwear for!"
[cyzhuoq] (score 6, diepte 1) Chaco > Teva. No velcro, can replace the straps/soles, and much more comfortable IMO
[cyzjw3t] (score 4, diepte 2) Love my Chacos! Awesome company and awesome products.
[cyza3i2] (score 3, diepte 0) I think you may want to get you some of [these](http://www.sperry.com/en/signature-invisible-sock-liner-3-pack/044213978329.html?cid=SEM-G_Shopping_Signature%20Invisible%20Sock%20Liner%203-Pack&kpid=12190M-044213978329&gclid=CjwKEAiAzuK0BRCW4tiLpJT-8TISJADV8cw9B00sfkyXYl9Lpd4DYh86K2w4gzfnbIOmzUB0ZyGCfxoClAjw_wcB) to help with sweaty feet in boat shoes. If you're looking for some well built sandles or slippers take a look at [reefs](http://www.reef.com/shop/mens-sandals). Had mine for a long time, would do as much kayaking and camping in mine. They even have bottle openers.
[cyzku33] (score 3, diepte 0) This a Yoda post?
[cyz8dfg] (score 2, diepte 0) My hush puppies dress shoes have lasted no less than 5 years. I've stuck to the brand for more than 10 years now. Some of the reasons I've changed is because the rubber sole wore down so much it was slippery. Another because it got caught in some metal wire and gave it scratches. Stepped on a nail and punctured through.
[cyzcvkn] (score 2, diepte 1) +1 to Teva! I've owned a pair for 10years, to the point where my feet is imprinted on the top. And 10 years of walking, and i'd still dare to run with it on wet ground. 

Had to change a new pair (yeap, Teva again) when i passed a store selling 'em on discount. Costed me $20sgd, roughly $15 usd. 

Edit: flip flops.
[cz01wla] (score 2, diepte 2) I think Chacos are the most uncomfortable thing on the planet. Everyone's foot is different. Teva's are cheaper and softer and I think more comfortable for daily wear. For a trail shoe, Chaco has the advantage. They're specifically river shoes.  I don't walk around in rivers. I like to buy things for the correct application and Teva fits my application.
[cz5icen] (score 2, diepte 1) I love my tevas! We camp along the river a lot, they are just the best. I've had mine for 10 years now. There is just no comparison if you need them for water. My kids can always pass theirs down to other kids the family too.  Recently, my plantar fasciitis has made it to where I can't wear them as much as I'd like. I need to see if they have support version available.
[cz5nmte] (score 2, diepte 2) I'm a big supporter of Vibram 5 Fingers and I had some plantar issues over the summer. I used KT Tape and wore my Vibrams and that helped with my day-to-day pains.
[cyzu5c2] (score 2, diepte 1) Whether OP likes the look or not, this is the answer.  You can walk for days in them and your feet never sweat. The last forever and can be repaired if needed.
[cyziuyi] (score 1, diepte 2) I was wearing these even before I became a father. [Still on my first pair that were purchased 14 years ago.](http://www.teva.com/shop-a.html?source=ggl_ppc&pkw=teva&pmt=e&gclid=CjwKEAiAzuK0BRCW4tiLpJT-8TISJADV8cw9WjlvW7gvZbZAEuNJxsw0bv4_aB88rMmt0c_ETVjC8RoCynrw_wcB) 

I used to wear these 100-150 days of the year. They have been on long hikes, in and out of water and chewed on by a puppy. I love them.
[cyzak7y] (score 1, diepte 1) As a person who wears flip flops nearly all year I love my reef phantoms.  Low cost,  comfortable,  durable.  Some people will talk about how amazing rainbows flip flops are, but for the price of 1 pair of rainbows you can get 3 phantoms and not have to worry about keeping the leather from degrading
[cz5hzsf] (score 1, diepte 1) I had a pair and got massive blisters, I was so sad.  Maybe I didn't have the straps tight enough because the blisters were on the balls of my feet.
[cyzeg7f] (score 1, diepte 0) The sweaty-footed redneck in me would recommend Romeos. 

Georgia Boots makes a good quality slip-on. 

I've been wearing a pair of Doc Marten's "Orson" ( http://www.drmartens.com/us/Men%252527s-Shoes/orson/p/12674222?adpos=1o3&creative=66464922529&device=m&matchtype=&network=g&gclid=CJKi2LusrMoCFVFffgod9r8DGw ) shoes for the last few months. They're comfortable, breathable, and look great with jeans and khakis alike.
[cyzfh8i] (score 1, diepte 0) first and foremost get a good pair of socks that wick moisture, spend. as i do not know of any brands except of my pair of wigwam socks I can not recommend sorry. 
next is shoes, get a pair of running shoes from Nike, their warranty is excellent for replacement parts, or Merrell, I have a pair of jungle ventilators and they breath like no other shoe I've had. for boots I like uggs, I have a pair of rohnan and they breath very well for boots and mixed with the socks I don't sweat at all.
[cyzgek9] (score 1, diepte 0) [Rainbows leather sandals](http://www.amazon.com/Rainbow-Sandals-Double-Leather-Sandal/dp/B000JCVHEW).

If you are in Southern California LA/SD area, the factory is in San Clemente and a pair double layer sandals that retails around $55 is $40ish. I've been wearing rainbows double layer wide strap year-round, other than the coldest of winter days when there are more than a couple inches of snow. It is very comfortable after the initial break-in, conforms to the shape of your foot with arch support and plenty of cushion.
[cyzmido] (score 1, diepte 1) You should try chacos. They are endorsed by the American society of podiatrists so you know they ACTUALLY have arch support as opposed to some self molded foam support. 

I wore rainbows for years and I wish I had switched to chacos sooner. 

Do your feet and back a favor.
[cyzkdut] (score 1, diepte 0) You could try a pair of espadrilles, I don't have a brand to suggest. They are lightweight shoes made from the jute plant, and popular in the Mediterranean.
[cyzlkd5] (score 1, diepte 0) Socks can be a big help.  Some good options are bamboo and wool. This lets you wear more types of shoes.

Look for bamboo socks (often called 'rayon from bamboo') - they inhibit bacterial growth, and wick pretty well. They cost a little more, but not that much. I use these standalone, or as inners. These are WAY better than cotton socks.

Merino wool socks are also fantastic, you can wear them alone; or, use these as outers during the cold months. They cost a bit more; but they should last a long time, and they are quite warm relative to their thickness.

You can also use plain old ragg wool socks as outers, if you use decent inners. They are thicker but very durable, and tend to stay dry. Using these two layers, my feet stay warm and dry just about all the time.

As for shoes... with quality socks, you have more flexibility. If you feel like it, you can wear well-ventilated shoes most of the year (depending upon where you live, of course) and your feet rarely get cold or wet.

For instance, I wear close-toed Keen sandals just about all the time (unless it's raining hard, or I'm going somewhere especially dirty). Even with enclosed boots, good socks usually keep my feet dry and comfy all day.

Wear whatever feels comfortable for walking. If you use decent socks, then you can wear most any shoe or sandal you prefer, and stay dry - no powder needed.  IMHO more people should discover the joys of bamboo socks.

*Yes, downvoters, I wear socks with sandals.  No, this does not bother me; comfort and utility come first. Bare feet in sandals means it's likely your feet will smell.  Personally, I find sandals far more comfortable with good socks.*
[cyzotwt] (score 1, diepte 0) CHACOS!!! One of the best purchases I've ever made.  I bought a used pair off eBay, since they can easily be washed, and they are going on 3 years of (spring, summer, & fall) everyday use.
[cz11jbg] (score 1, diepte 0) Try Camper. I've bought a pair eight years ago and they still look barely used. In fact, I have actively used them for two years in any type of weather. They required little treatment because the leather is just that good and the soles are sturdy and stitched with thick lining. The ones I have are their classic model like this one but with white soles, http://m.camper.com/en_us/men/shoes/pelotas/camper-pelotas-16002-203

I was looking for a pair of casual leather shoes for the summer and stumbled into a camper store in Hong Kong. The brand is from Spain, so i guess their shoes should handle hot weather well. I do not have much problems with sweaty feet so I cant help you there. I do know they have designs with ventilating soles but it could be in the collection of a few years ago.
[cz18ad4] (score 1, diepte 0) You might want to get some [cedar shoe trees](http://www.amazon.com/gp/product/B0181UILCO), you insert them after using shoes and keep them in there for a day or so, they absorb the moisture and make your shoes last longer (especially leather shoes since moisture warps leather)
[cz1aeqi] (score 1, diepte 0) Keen Portsmouth shoes.
[cz1bvg4] (score 1, diepte 0) Echo.
[cyzempu] (score 0, diepte 0) boats with [gekks](http://www.mygekks.com/collections/men)
[cyzipi0] (score 0, diepte 0) I've found [these](http://www.llbean.com/llb/shop/40500?productId=668236&attrValue_0=Navy/Medium%20Grey&pla1=0&mr:trackingCode=91D61996-B0F0-E211-A497-90E2BA285E75&mr:referralID=NA&mr:device=c&mr:adType=pla_with_promotiononline&mr:ad=54196007600&mr:keyword=&mr:match=&mr:tid=pla-135738753680&mr:ploc=9023533&mr:iloc=&mr:store=&mr:filter=135738753680&mkwid=NUNUXOFX_dc&pcrid=54196007600&qs=3091386_google&product=0DVW704115&cvosrc=cse.google.0DVW704115&cvo_crid=54196007600&lsft=mkwid:NUNUXOFX_dc,pcrid:54196007600,qs:3091386_google,product:0DVW704115,cvosrc:cse.google.0DVW704115,cvo_crid:54196007600) to be quite good and durable.  A little on the pricey side but well worth it, as the pair that I have is 6 years old and still like new (but I don't wear them on a daily basis)

=== THREAD 1j0xc2e ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-03-01  SCORE: 78  REACTIES: 31
TITEL: Are There Any Truly BIFL Insoles?
POST (source_id=post):
I've been looking for durable, long-lasting insoles that don’t wear out after just a few months. A lot of stock insoles in basketball shoes seem to flatten out quickly, and even some aftermarket options lose their cushioning fast.

Have any of you found insoles that actually stand the test of time? What brands or materials have worked best for you? And do higher-priced insoles actually last longer, or is it just marketing?

Would love to hear your experiences and recommendations!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mff0lg8] (score 36, diepte 0) I went to a podiatrist to have insoles made. Not because my feet hurt but because I had back issues. I’ve had them for 5yrs and not only does my back not hurt as often but my feet don’t ache after being on them for 12 hrs. And I have noticed no loss of support in those 5yrs. The expensive ones made to support your actual feet are well worth the cost.
[mff0u57] (score 17, diepte 1) Wait, so you asked what the best was when you already had a branded you wanted to shill?   Hmmmmm
[mfezuo2] (score 15, diepte 0) I've had a couple pair of Superfeet insoles for 18 years and I haven't noticed degradation.  Somone could come along and chide me for saying this.
[mffg4lt] (score 15, diepte 0) You know dude. I’ve been running Super Feet insoles in my boots for several years and they are still in great shape. Not BIFL but surly BIF.A.Long.Ass.Time.
[mff1nvp] (score 14, diepte 1) Podiatrist made me 2 pairs. One is part carbon fiber. I’ve only had them for a couple years, but I don’t foresee them ever losing structure. Insurance covered it due to a foot sprain.
[mfezydj] (score 12, diepte 0) Yes.  

https://en.wikipedia.org/wiki/Clog.   


Not really, soles and insoles are a wear item. If you are heavier than normal, or have unusually shaped feet, or do a lot of things on your feet, you will wear them out quicker.  Same as tyres for your car.    

Keep trying different ones until you find some that work for you.   

The other standard advice is to buy two pairs of shoes and alternate wearing them, that gives them time to recover and dry out on the off days, and they'll last better.
[mff8vbp] (score 6, diepte 0) I like thick leather insoles from Rose Anvil. Those should be BIFL at least for the life of whatever shoe or boot you out them in.
[mfgdxeg] (score 5, diepte 2) CF inserts here: no way structure goes out, but that padding 100% will (mine already are).  

How often do bottoms of feet change?  Is getting them redone (3D camera was so much better than plaster) every few years worth it?
[mfkfa9r] (score 3, diepte 1) About the same here, though to be fair I wear those boots pretty infrequently.
[mffed53] (score 3, diepte 1) This is the answer. Maybe not bifl, but about as close as you can get
[mffh7zy] (score 3, diepte 0) Superfeet. But also getting custom ones made.
[mfknmou] (score 3, diepte 0) I have some Superfeet Blue insoles that have lasted for 15ish years. When their shoes wear out, the old Superfeet insoles just move into a new shoe. Like a hermit crab.
[mfggpgu] (score 2, diepte 1) Interesting that in some ways, I've had the opposite experience. But there is a caveat here. For prescription insoles, there are two components to the insole, the bottom part lasts a very long time, the cushion parts needs regular replacing. The very top layer of the cushion was pulling away in less than 6 months. Within less than a year, I need to get the cushion "refreshed" which cost about the same as the OTC insoles I would buy that lasted far longer (years) before needing replacement. So I spend more money, hands down, on my prescription insoles. However, the theory is that once they are dialed in (they had to make some adjustments to it, so we'll see how that goes), they will work better than the OTC ones.
[mff0xzq] (score 2, diepte 0) I’m still early into my journey with them (couple years), but look at Tread Labs. Maybe someone on here has more experience than I do with them. Yes you’ll have to replace the top soles over time but in theory the insole itself should last forever.
[mffrci5] (score 2, diepte 0) No. Things that are consumable are not BIFL. Items that use consumables can be, but in this case the shoe is also a consumable. 

You should focus on comfort relative to what you can afford and then try to purchase the insole you like in bulk at a discount.
[mffv99q] (score 2, diepte 0) Check out Abeo sport insoles from the walking store. 

They are a no-frills lightweight insole that hold up very well. 

They're not a lifetime product (things for feet usually aren't) but I usually get about 2 years out of them.  

Also, the bottoms of the insoles do not have a plastic base so they don't tear up your shoes.
[mfhhcqs] (score 2, diepte 0) I've had two pairs from an orthotist who makes them for olympic skiers and other pro athletes. They were expensive ($550 if I recall), but they cured my plantar fasciitis twice (once when I was a teenager, then again in my thirties when I re-aggravated it) after nothing else worked. 

He took a plaster cast of my feet, then built the insoles from cork and leather (like birkenstocks). I wear them to the gym, sports, all day, all the time, and they don't wear out. My dad has had his from the same guy for decades, as well. Cork and leather. Changed my life.
[mfeyojo] (score 1, diepte 0) Hello /u/RoughOwll! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mfn4pu8] (score 1, diepte 1) I have been one pair of Superfeet insoles, bought just last year. I know that I need to get my shoes replaced because the support in the SHOES is worn down so much that the insole is now OVERsupporting the parts that needed additional support originally!
[mff7n22] (score 1, diepte 0) I have sole Jalas insoles from some boots I was given and I still use them now. I think they are about 10 years old or so, they where always thin but that's the point as they just take the edge off a little in solid midsole boots.
[mffy378] (score 1, diepte 0) It has only been a few months, but I got a pair of the keen work-boot insoles. One of the higher ranked ones on all of the insoles review websites, and it still looks brand new. In about the same amount of time the one that came in the murals was basically destroyed.

To be fair, So many of the stock insoles are paper thin garbage, so it's not a big stretch to replace it with something that might not last for life, but will last you as long as you keep the shoe, especially if we're talking sneakers or basketball shoes. It would probably last the life of several or more pairs of those.
[mfgdfjz] (score 1, diepte 0) I like Aetrex and Samurai insoles. Not sure if any insoles can last for life but they've lasted me years.
[mfgim7r] (score 1, diepte 0) No,  insoles are literally the part that even in a BIFL shoe you can bring to a cobbler, need replacing.  This is especially why even good running shoes need replaced every 6 months on average.
[mfgkhfe] (score 1, diepte 0) Superfeet custom insoles.
[mfhslia] (score 1, diepte 0) I mostly buy a separate pair of insoles per shoe. It helps them last way longer not getting daily abuse
[mfj2aqf] (score 1, diepte 0) [https://nicksboots.com/leather-insoles-thick/](https://nicksboots.com/leather-insoles-thick/)

Not designed to be comfortable, but as BIFL as you're gonna get.
[mfm8zxy] (score 1, diepte 1) You can buy Good Feet inserts on Princess Crusies for $199. It's a great deal if you are already a cruiser.
[mfmgwr6] (score 1, diepte 0) I have been using super feet in most of my shoes for the last 15 years. The fabric liner wears away a little but the rest of the insole is fine. I think if you were worried about the liner holes, using contact cement and a really thin pigskin/chamois leather would go on top really nicely.
[mfnlycm] (score 1, diepte 0) Insoles by definition are consumables.
[mfpjryr] (score 1, diepte 0) Powerstep or Walkhero insoles are great for people with arch problems. Inexpensive and long lasting....but they are hard plastic, not any give
[mfsn4ur] (score 1, diepte 0) Dr recommended Powerstep to me. Eventually will wear out but inexpensive with great support, won’t go “flat”.
[mpckuhe] (score 1, diepte 0) First, always try OTC insoles first before go for expensive custom insoles. Nevertheless, I totally hear you how it feel when purchasing an insoles of $200-450! Not so surprisingly, thx to technology nowadays, there are some much more AFFORDABLE online custom insoles solution: sooley, sprinsole, around $70?, which allows you to scan feet via phones. AND it is refundable within 30 days. I have tried several of them and I would say the quality is as good as those from my doctors' since I guess the way manufacturing custom insoles are similar after all.
[mfk65ib] (score 0, diepte 0) The Good Feet Store will run you $450 so maybe consult a podiatrist.
[mfezvhf] (score -22, diepte 0 OP) The Link [Here](https://youtu.be/neiE7SBfLJk?feature=shared)

=== THREAD 1xrwvkh ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-11-09  SCORE: 0  REACTIES: 31
TITEL: Per mile, running shoes cost FIVE TIMES as much as car tires. Why?
POST (source_id=post):
My husband hikes about 20 miles a week and was appalled to discover that his running shoes become uncomfortable after only 300–400 miles, although they still look almost new.

Appalled by the apparent wastefulness of it (he's a retired economist), he started investigating why, and wrote about it on his blog (link below - don't worry, it has no ads).  He discovered that running shoes can cost almost five times as much per mile as automobile tires.

He looked into EVA foam deterioration, alternatives that might last longer, and whether replacing the insoles could extend the shoes' useful life.

I'm curious whether others have found longer-lasting alternatives, particularly for serious hiking.

[https://savemaple.org/2026/11/09/post-2362-running-shoes-or-car-tires-which-costs-more-per-mile/](https://savemaple.org/2026/11/09/post-2362-running-shoes-or-car-tires-which-costs-more-per-mile/)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sdv8htuc9vp] (score 12, diepte 0) Cars have a whole suspension system to soften impacts so tires can be made more hard-wearing.

Shoes do all that work themselves. You can make them out of similar rubber ([Exhibit A)](https://www.reddit.com/r/BuyItForLife/s/yLCneo8zTw) and they’ll last but you’ll pay the price with your feet.
[19sdv4f47abcx] (score 9, diepte 0) Who would want to walk around on straight rubber? Do you have any idea how uncomfortable that would be
[19sdv6k965k3o] (score 8, diepte 0) Thank you, that's a great excuse for me to not start running and stay sedentary
[19sdv9or1j283] (score 7, diepte 0) why is he hiking in running shoes? most running shoes have very light eva foam rated for 250-500 miles (same mileage for trail shoes, just when used on trails), and are not made for being off pavement/concrete/treadmills. if he is going 4x a week, that mileage can add upp fast, and that is just due to the materials used. want something lighter and more breathable, you lose durability. this is a conversation i have every day with customers at work. sounds like he needs hiking shoes, not trail or running shoes, but you have to decide what trade offs you are okay with. durability, weight, cushion, support, etc. i do agree though that prices are getting outrageous, but that's with everything. shoes have gone up maybe 30% in the last six years.
[19sdvt8272jnn] (score 7, diepte 0) \>wastefulness 

Is it really wasteful though? The shoes are serving their intended purpose, and your husband gets a myriad of benefits, including health benefits and recreation. Additionally, all the companies involved in production get economic benefits such as job opportunities. The shoes are also not overbuilt either as the manufacturers take great care to only include the amount of raw material that’s necessary to do the job.

I think this categorizing of basic human needs (shoes) as wastefulness is kind of a defeatist type of thinking that doesn’t recognize the totality of benefits that we get from everyday human ingenuity.
[19sdven3s13b4] (score 5, diepte 1) Same equivalent as "Can you believe motor oil is cheaper than avocado oil?"
[19sdv6sx0883n] (score 4, diepte 0) Because car tires are for cars and shoes are for human backs and human feet made of flesh and bone 😭 I’m sure you can find shoes that have the same dollar per mileage as tires and they’ll make your feet and back break down faster than your car.
[19sdviy4u5vyc] (score 4, diepte 1) Trail shoes solve the first question though; since they have actual tread, they're easier to tell when they are wearing down (but alas, he is still not running, but hiking, which means the absorption (and heel protection) are all wrong.

[https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe](https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe)
[19sdvd5zo08hs] (score 4, diepte 1) yeah barefoot shoes with that minimal of cushion is not for everyone, most people do need at least a little especially when it's high impact.
[19sdvfd909ptu] (score 3, diepte 0) Stop hiking in running shoes. Serious hiking boots have significantly tougher construction, harder sole rubber, and can last much longer.
[19sdvxc7ca4ua] (score 3, diepte 0) Feet are mushier than wheels.
[19sdv6e4mdb0i] (score 2, diepte 0) No answer but piling on top of this. My Merrell Moab's really don't last as long as I would like them to. 

Even if the soles were better, the foam still has completely broken down.
[19sdv6fv5ksn4] (score 2, diepte 0) Why does something with more components, less sales volume, and more complex construction cost more?

Wonders never cease.
[19sdvozsqvzeo] (score 2, diepte 2) yeah for the mileage and the cost, i'd go with hiking shoes versus trail. trail you get more comfort and cushion generally, while the trade off is durability and they are not much cheaper than hiking boots now like they used to be. the guy honestly just needs to get fitted at an outdoor store (local places are great, there's rei's in nearly every state now) and discuss comfort and durability and best ideas for his specific use, and try things on. the reason there are so many models and brands is that everyone finds different things comfortable so it's hard for me to rationalize people just recommending a specific shoe.
[19sdvnywhmq6d] (score 2, diepte 1) This, barefoot shoes are designed without the EVA (the rapidly deteriorating plastic foam your husband studied), and the running and walking motions you must adapt for these shoes also moves the suspension from your shoe to your form (hopefully your muscles)

  
[https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe](https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe)
[19sdveci3an7p] (score 2, diepte 0) You want to walk around for hundreds of miles in rubber designed to carry 2000lbs+ vehicles? Imagine how uncomfortable that would be, and the damage it would do to your feet and back.
[19sdvekwf97ut] (score 2, diepte 0) Well yeah, if you find some arbitrary measure you could compare all kinds of things in weird ways. 

You should compare them per step next. I bet the shoes win. 

Tires are made to carry tons of weight for thousands of miles. Shoes are made to fit on your feet. You're comparing apples to airplanes here.
[19sdvndok6n7o] (score 2, diepte 0) Shoes are designed to wear out (vs your body). I have non-running shoes and they really hurt because there’s pretty much no protection
[19sdvx2jvwlc4] (score 2, diepte 0) Running shoes are for running, and they are designed to absorb shocks. They naturally wear out over time. Hiking boots are made for Hiking, and they are designed to protect your feet and give traction on rough terrain. They will last much longer than running shoes.
[19sdwtjpfzmdd] (score 2, diepte 0) ask the people who hike the Appalachian trail,  per reports even the best merrell hiking boots built for that purpose only last 1000? miles   it takes several sets to thru hike the AT , 

even good top quality  best of breed work boots  (thorogood USA  made heritage models) that i use on construction sites make it about 3 years with continuous cleaning and care,   

and running shoes? they are built for speed not durability, they are built light and to weigh less,  a running shoe is meant to run in in short  bursts, not do hiking,,  

he needs something sturdier a boot is his best bet, and go to an orthopedic dr and  get some custom insoles made,   at first the factory insoles in my good boots lasted about maybe 3months,   these days  i get custom insoles made, now the factory insoles stay  only until the new  customs insoles are ready and they are much more durable and comfortable.
[19sduznjo3x8i] (score 1, diepte 0) Hello /u/Talibus_insidiis! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[19sduznqvtd6s] (score 1, diepte 0) Welcome! The r/BuyItForLife community is also on [Discord](https://discord.com/invite/YfvHupegpe)!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[19sduznbsog05] (score 1, diepte 0) Hello /u/Talibus_insidiis! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[19sdxe5iufi11] (score 1, diepte 2) Can you swap your knees out as easily as a control arm or strut?

Your joints are exactly what proper shoes protect.
[19sdv9q97ts79] (score 1, diepte 0) Running is SUCH a cheap hobby and it helps with physical and mental health.  Would you rather he collect Corvettes as a hobby?
[19sdva0aie2o0] (score 1, diepte 0) Might I recommend a barefoot shoe from Xero shoes. They can be a bit of an acquired taste, but they are durable as hell
[19sdvewen622p] (score 1, diepte 0) Barefoot, there is at least one nut that has climbed the peaks peaks in the USA with no shoes
[19sdvvjsfjksh] (score 1, diepte 1) [https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe](https://bearfoot.store/blogs/education/elevated-heel-dress-shoes-running-raised-shoe-manufacturers-toe)
[19se6vtz1ylmp] (score 1, diepte 1) i work at an outdoor store where many who hike the at end up getting new gear/resupplying on food. most common shoes are hoka speedgoat and altra lone peak, similar options if you need more cushion, merrell moabs keen targhee or altra lone peak mids for boots. because the at is just incredibly rough on shoes, i had a friend who did the trail in 2023 (maybe 24) go through four pairs of shoes  mainly altra timps and topo ultraventure. insoles are a good option to make things last longer but once the midsole is worn and/or the non-replaceable outsole is done, the shoe is done.
[19sdw0xi0kkxx] (score 0, diepte 1) When you walk you don't bend your knees?
[19se534aa6e4i] (score 0, diepte 3) Your knees bending is you using your muscles as springs. 

And I have 2 new hops. So they're already replaced. 

What you're saying doesn't make sense. People walked barefoot.

