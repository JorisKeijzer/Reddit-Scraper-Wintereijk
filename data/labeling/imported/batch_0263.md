# Label-batch batch_0263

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
Schrijf het resultaat naar `batch_0263.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: n4rgfc, 2samop, 18j52f3, 53jlh0).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD n4rgfc ===
SUBREDDIT: r/army
DATUM: 2021-05-04  SCORE: 1246  REACTIES: 70
TITEL: Suddenly, Chinooks don't seem like large helicopters anymore- Fort Wainwright's B/1-52 GSAB "Sugar Bears" operating at Denali National Park's high camp - roughly 14K feet.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gwxprnm] (score 161, diepte 2) Always measure from the base for maximum length
[gwx3otg] (score 124, diepte 0 OP) Full album on from [1st Battalion, 52nd Aviation Regiment's Facebook page here.](https://www.facebook.com/media/set/?vanity=flyingdragonsaviation&set=a.987777994603473)

> Sugarbears (Bravo 1-52AVN) supports the National Park service in transporting cargo to the Denali base camp for the begining of the Denali Climbing season. This unique oppurtunity allows the Sugarbears to conduct high altitude training in mountain terrian.

Denali is the highest mountain peak in North America, with a summit elevation of 20,310 feet.
[gwxhcag] (score 94, diepte 1) It's also the tallest mountain on Earth when measured from base to peak.
[gwx7bco] (score 76, diepte 0) i miss alaska.  i miss wainwright.  i miss denali.  

btw, what's this for?  they had a denali expedition when i was stationed there.  is this another one of those?
[gwx96up] (score 66, diepte 0) Some PL: “We need an OP up there. Pack your woobie and a couple MREs.”
[gwxkjgx] (score 53, diepte 0) Need a pic of OP's mom for size comparison. She would probably block the beautiful view of the mountain though.
[gwxo9nj] (score 31, diepte 1) Me too, on all three counts. I don’t miss the Army, though.
[gwy6pcb] (score 24, diepte 0) For some perspective on how big Denali is: I used to live in Fairbanks, which is a couple hours drive away from Denali. I could see Denali on the day that I left (sometimes it isn't visible due to clouds and whatnot). I said bye-bye to Denali, got on a plane, and flew for roughly 350 miles.

I could still see Denali.
[gwxdbdl] (score 21, diepte 0) I stared at this picture for far too long waiting for the rotors to spin up and watch them take off, before I realized it wasn't a video.
[gwyrtlh] (score 20, diepte 3) If you cut away the forest at the base that helps it look bigger too.  Cleaner, anyway.
[gwxswqm] (score 18, diepte 1) This was actually in support of the National Park Service!
[gwxt3iu] (score 17, diepte 1) This was in support of a National Park Service mission.

[Link](https://www.dvidshub.net/news/394834/sugar-bears-help-park-service-prep-denali-climb-season)
[gwxz98j] (score 15, diepte 3) ELI5?
[gwypzav] (score 11, diepte 1) I hated everything about wainwright. 

Bad gyms

Poor leaders

Suicides 

Thousands to fly home 

-20 PT 

7 months of darkness

70-90 inches of snow 

But hey, it was beautiful right?
[gwynecc] (score 10, diepte 4) It’s like having a friend who’s 5 ft tall while your 6 ft tall. And this friend seems taller than you because you’re standing at the base of a set of stairs while they’re at the top . While you’re the tallest, he’s the highest because of the stairs.
[gwyn54q] (score 10, diepte 3) Well, if we want a true measurement it would be [(length x diameter) + (Weight / Girth)] / Angle of Tip 2.
[gwy9lkx] (score 10, diepte 2) I’ve heard that Mauna Loa has this honor, because the peak rises from the ocean floor.
[gwxt3pg] (score 10, diepte 1) I miss everything about wainwright except for how cold this picture looks, or going to the DTA in general.
[gwytelm] (score 9, diepte 5) Also known as "prominence"
[gwz3417] (score 9, diepte 5) Oh, so Everest is only the tallest if kids are measuring it, then.
[gwycirt] (score 7, diepte 3) Mauna Kea is the tallest, but yeah it's in Hawaii, not Denali
[gwzzr85] (score 7, diepte 2) Women
[gwxgt97] (score 7, diepte 1 OP) There are videos out there: [Chinook Helicopters Deliver Supplies to Denali Base Camp](https://www.youtube.com/watch?v=AY1Kk2eNWSo)
[gwydwj6] (score 7, diepte 1) Obviously depends on how much fuel, but when we did assaults in Afghanistan, I think the highest target we hit was at like 12.5k. Pretty much 8 -10 rangers/seals depending on how close our farp was to the target. Only aircraft that could do it. When we brought blackhawks over in 02, they might be able to carry 2 or 3 people above 8k for our assault missions. So we put the sniper in them and let them not worry about getting their wheels dirty.
[gwyh4pl] (score 7, diepte 0) If you’re interested in crazy Army aviation stories, especially some high altitude craziness, I highly recommend Ed Darack’s book “The Final Mission of Extortion 17”. Obviously it covers the shoot down, but also goes over the careers of the pilots of Extortion 16 and 17 and the wild shit they got up to. The pilot at the controls of 17 was a Colorado NG pilot and formerly an instructor at the Guard’s High Altitude Training Center.
[gwz3tb5] (score 7, diepte 1) >The pilot at the controls of 17 was a Colorado NG pilot and formerly an instructor at the Guard’s High Altitude Training Center.

I was an SMP cadet in Dave Carter's (the PC, who you were referring to) unit back in 2003-2004.  I didn't know him well, but remember him as a great guy.  Was in Afghanistan at the same time Extortion 17 went down, flying Chinooks in another part of the country.  A terrible day.

The commentary I heard from uninformed individuals was how "operators like that shouldn't have been flying with *Guard* crews" always bothered me.  They didn't understand the experience level he and the crew members had.  Furthermore, the conspiracy theorists (like Alex Jones) drove me wild, asking where the "black boxes were" when D models didn't have them.

Now, I recognize that ideally they should have had SOF assets supporting them, no doubt about that (won't discuss that issue here).  But unfortunately, the incident IMO came down to just being in the wrong place at the wrong time.  Missions like that were going on constantly, and it felt like what happened was just a matter of time.  From my perspective, I was surprised how it didn't happen more often, and myself and most of my colleagues were just truly fortunate it didn't happen to us.
[gwzebgm] (score 6, diepte 2) Actually Mauna Kea is the tallest from base to peak at ~33,500ft

Also: Everest is the tallest measuring from sea level (~29,000ft)

Chimborazo is the tallest measuring from the center of the earth (~20,500ft)
[gwxqtlq] (score 6, diepte 0) Hey! The Sugarbears were attached to us for a while for my 11-12 RC-South deployment. Bunch of good dudes and dudettes
[gwytkvf] (score 5, diepte 2) I remember the patching ceremony at Wainwright for 16th CAB. #pepperidgefarms
[gwxthqg] (score 5, diepte 1) Here's a gallery: https://www.dvidshub.net/image/6617261/sugar-bears-help-park-service-prep-denali-climb-season

Here's some B-Roll:  https://www.dvidshub.net/video/792352/denali-21-b-roll
[gwydkuf] (score 5, diepte 0) Well this is just fucking cool.
[gwydy3j] (score 5, diepte 0) It's all fun and games until the Chinooks blades throw snow in your face and it feels like several chards of glass have pierced your face.
[gx0n984] (score 4, diepte 3) Ok, I’ll ask his wife what his tastes are.
[gwxy3c5] (score 4, diepte 0) What’s the ACL for a chinook at 14k, like 6 people?
[gwyjbbd] (score 4, diepte 0) Wait a second.  This isn’t a war mural at all!
[gwx8z5t] (score 3, diepte 1) Right there with ya.
[gwy7030] (score 3, diepte 1) I miss Alaska too. I was at Richardson. If it weren't so expensive to live there, I would have stayed after being chaptered out of the Army.
[gwy872j] (score 3, diepte 1) I have a relative being stationed at wainwright. Is there anything I can mail that would be difficult to get on base?
[gwytnyv] (score 3, diepte 2) No but yes 👍🏽
[gwyyla0] (score 3, diepte 1) You are required to operate with oxygen at this altitude, yes.
[gwxyoko] (score 3, diepte 1) Yeah, just the thought of operating a helicopter at 14,000 feet gives me the collywobbles.
[gwy981c] (score 3, diepte 0) I redeployed with my bct alongside the sugar bears one time. We thought then calling themselves that was the funniest thing in the world
[gwyerrh] (score 3, diepte 0) Was attached to these guys in ‘17 on deployment. Glorious mustaches if I do say so myself. Must be all the altitude training.
[gx024lh] (score 3, diepte 2) The way it’s covered in the book is that the JSOC TF loved working with 2-135. I can’t imagine what would have been different had it been 160th, unless there is some tech on the MH-47s I’m not aware of…which is 100% possible. Last transmission to the bird from the Rangers was “LZ is ice.” Just bad luck on top of bad luck.
[gwyoioc] (score 3, diepte 1) HE'S STEALING EVERYTHING WE WORKED FOR.

Kidding, of course.  He can be my honorary UPAR.
[gwz3qw8] (score 3, diepte 1) Dammit Kinny, you cain't see a wall drew on by Gawd hisself?
[gx177st] (score 2, diepte 6) Besides the fact that Denali isn’t the tallest mountain no matter how you measure it, this isn’t prominence.
[gwz48fi] (score 2, diepte 6) Fixed my comment.
[gwz77c3] (score 2, diepte 7) Roy?
[gwz8wg2] (score 2, diepte 2) Same. I hated the army.
[gx0ubbu] (score 2, diepte 1) When I was on wainwright this is exactly what it was like
[gwxxa9h] (score 2, diepte 0) /r/megalophobia would love this. And by love this, I mean they would hate this.
[gwy93hz] (score 2, diepte 1) The Chinooks can do rescues from the summit, from what the avi guys told me when I was at Wainwright. 

I don’t know how light they have to get to achieve that, or if they were just bullshitting me
[gwy0dnx] (score 2, diepte 0) Hit the fucking mountain
[gwywwba] (score 2, diepte 1 OP) Sometimes we come across other cool photos worth sharing when going through unit photos.. most dvids and Facebook albums are just CoC and award ceremony photos though...
[gwyjve3] (score 2, diepte 0) “Go to the field, it’ll be fun”
[gwz9se4] (score 2, diepte 0) Good old Sugar Bears, supported my unit 2-25 AHB on a JRTC rotation a few years back. Those boy brought the best heaters around, all of our briefs ended up being held in the Sugar Bears TOC (disclaimer, we came from Hawaii and the Polk Fall/Winter time caught us off guard)
[gwznecs] (score 2, diepte 0) Hey I live there
[gx1ax1d] (score 1, diepte 7) What are you talking about.  This is exactly what prominence is.
[gx1db2z] (score 1, diepte 8) Prominence isn’t the measure of a mountain to its base which is what the person you responded to described. Prominence is the elevation difference between a mountain and the highest low point you have to cross to get to the same elevation.
[gx1e0xu] (score 1, diepte 9) >In topography, prominence measures the height of a mountain or hill's summit relative to the lowest contour line encircling it but containing no higher summit within it.

It's pretty much what OP said.
[gx1kie7] (score 1, diepte 10) I sort of understand the point being made, but it’s a mixture of vertical relief (which is different than prominence), prominence, height, and isolation. Saying they are describing prominence is like describing 2+2 as calculus because it’s kinda sorta similar.

I get the point... but it’s just wrong.
[gwzk72w] (score 1, diepte 1) Wow, how did I not know we had a mountain “only”9000’ shorter than Everest.
[gwz8vwj] (score 1, diepte 1) Same. I love Alaska.
[gwxuqub] (score 1, diepte 0) What kind of power margins are they operating with? Do they have oxygen?
[gwxwn13] (score 1, diepte 0) Also watch them land next to a CH-53 their size is laughable
[gwy6031] (score 1, diepte 0) I wish I had the opportunity to climb Denali
[gwy7daq] (score 1, diepte 0) Clearly drones
[gwyexx6] (score 1, diepte 0) I loved Alaska and I wish I could have got out more to see the beauty. I would go back if it wasn't so expensive.
[gx7exqe] (score 1, diepte 0) They better be on supplemental oxygen. But no other helicopter can make that altitude

=== THREAD 2samop ===
SUBREDDIT: r/army
DATUM: 2015-01-13  SCORE: 107  REACTIES: 65
TITEL: His "feet were cold"
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cnnrd58] (score 55, diepte 0) who let the dots out without an adult?
[cnns3ky] (score 35, diepte 1) Hey man, I earned that patch in Atropia "pulling security" while the MSIIIs talked with local elders about the location of SAPA forces.
[cnnq5o4] (score 20, diepte 1) If people wanna be upset about the wearing of school patches on the right sleeve, be mad at the officers that made that policy, not cadots
[cnnonnn] (score 19, diepte 1) Not much smarter.... They're caidiots
[cnnuile] (score 18, diepte 2) no...look at the left sleeve patch, it's the SROTC one, not the JROTC one.
[cnnodig] (score 17, diepte 0) Inb4:

Innovation: E

Smarter than your average private. 

I'm perplexed at the fact that there is a heater there...
[cno20ws] (score 16, diepte 1) To which I have to ask: *Why the fuck not?*

Its fucking cold out. Why not dress for it?
[cnnu65p] (score 15, diepte 2) Its not the fault of the cadets they have to wear the patch. Many actually consider the requirement stupid and somewhat disrespectful to others that have deployed. Its in orders of cadet command, so blame them.
[cnnpz2o] (score 12, diepte 0) Does this mean the School/Combat patch debate has been settled?  
  
Last i remember it was "Combat patch only, go fuck yourself!"
[cnnvvgs] (score 12, diepte 1) Maybe? I'd recommend seeing if she can buy her own cigarettes or into an R movie just to be safe.
[cnnyjy0] (score 11, diepte 3) ROTC at VMI doesn't do that shit... but ROTC at VMI is stupid for other reasons, so it evens out.
[cnnwkr9] (score 10, diepte 2) OPSEC MOTHERFUCKER

There's SAPA everywhere!!!
[cno0ni1] (score 10, diepte 1) Its about the only thing Cadet Command has done right. Cadets don't actually follow AR 670-1 because they are not regular army they actually follow CCR 670-1 which mirrors the AR almost exactly but with a few differences that effect wear out dates of equipment, school specific insignia and cadet ranks and most importantly allowing the fleece cap to be worn in place of the PC.
[cnnooch] (score 9, diepte 2) mother of fuck....that's my roomate!
[cnnrqw8] (score 9, diepte 0) Shoulda wore a pair of white socks under his green socks.
[cnns5aa] (score 7, diepte 1) The patch on the right is used at the school and during any jftxs the cadets may go to. When a cadet goes to a real unit for training such as CTLT or CULP they (usually) remove the school patch. Idk why people get their panties in a bunch over it. They're doing what they're told. Most of you should know how that works  ....
[cnnrjtg] (score 7, diepte 1) It's actually a high schooler
[cnnun73] (score 6, diepte 3) Miscommunication, I thought you meant the person in civvies was the adult. They're college kids at UNG.
[cnobo4j] (score 6, diepte 3) Currently at Drum. Pt cap required when outdoors.
[cno0i1c] (score 4, diepte 1) Sound Judgement: N
[cnnyv1h] (score 4, diepte 3) Their school cadre has told them to do it, I've talked to their COs...and Im unaware of any Army reg on it.
[cno6az7] (score 4, diepte 1) What? We've been able to since ACUs came out...
[cnny8i3] (score 3, diepte 2) If they're at drill pull them aside and fix them. It's the polite thing to do. They probably don't know better.
[cnodziy] (score 3, diepte 4) It's not like they drill with their cadre
[cno0tn6] (score 3, diepte 4) Yep. Our BN says to do it, but my captain (were in a sister school) said dont bother because its retarded. I still expect the cadidiot shit at smo though, and im fine with that.
[cnod3e8] (score 3, diepte 2) This doesn't get enough attention. On this note fuck tradoc/rotc
[cnodtwt] (score 3, diepte 3) From where I'm coming from, if I was wearing civilians, would I wear a t-shirt and long sleeve over it with a ball cap?

Or would I wear my jacket and a hat?

Jacket and a hat? Ought to be wearing the fleece cap.
[cnnozwa] (score 2, diepte 3) I know who you are. I know everything.
-Chief
[cnnp2aa] (score 2, diepte 4 OP) Oh goddamnit Chief.
[cnnouhl] (score 2, diepte 0) UNG?
[cnnpiuz] (score 2, diepte 2) KUTF anyone?
[cnnyef5] (score 2, diepte 3) I know man, I know many who despise it. I'm still a cadidiot myself and although my BN doesn't make us wear the school patch on the right side, everyone I know that does have to do it; hates it.
[cnnyjf4] (score 2, diepte 0) When the fuck did we get to wear beanies instead of a field cap while outside?
[cno8uch] (score 2, diepte 4) As a 1LT how do you know the definition of "back in the day"?
[cnoahbw] (score 2, diepte 2) Really? When I was stationed in New York, not one single unit at any time during the winter months **ever** wear a beanie. But hey thats just New York, we are all weird up there anyhow.
[cnoqjjb] (score 2, diepte 3) now that I'm thinking back, it was only in Afghanistan that we could, and we also wore flip flops to the chow hall in pt shorts and tan t-shirts. ahh, COP life.  At Fort Drum it was only in the PT uniform. you're right.
[cno719k] (score 2, diepte 0) Wait...if I would've stayed in, there would be propane heaters? Fuck.
[cnokfvp] (score 2, diepte 0) Future leaders of America.
[cnol1p5] (score 2, diepte 1) The future looks bright...heat lamps everywhere you go outside in the winter, PT indoors, hot cocoa...

They're in for a rude awakening.
[cnnp5o2] (score 1, diepte 5) *surprise e-tool*
[cnnp0b0] (score 1, diepte 1 OP) Yup.  This was during NLC last November.
[cnnrg01] (score 1, diepte 2) Toledo does it too.  So stupid.
[cnod1fd] (score 1, diepte 3) I don't understand these downvotes. reupvote a comment of agreement.

"Fucking fix em."  Thank god my college didn't do this shit.
[cnnts77] (score 1, diepte 2) > They're doing what they're told. Most of you should know how that works  ....

Nope, not overly familiar with this odd concept. So you're saying, someone tells them what to do....., and then they actually do what they were told to do....? 

hmmmmmm....... I need to consider this weird 'be in charge' philosophy. Expecting your subordinates to read your mind has worked so well for me for a number of years, not too sure I want to adjust now.
[cnoa6rj] (score 1, diepte 1 OP) Yup. 

Those reflective gloves she's wearing were mine. She stole them. 

I want them back...
[cnp6ltd] (score 1, diepte 5) Wait....wtf? I'm not a 1LT
[cnoaexw] (score 1, diepte 4) Yeah... someone dun goofed with the flairs. I had something else.
[cnobau7] (score 1, diepte 3) That's insane. As far as I'm concerned it's an optional part of the uniform for the winter to wear at your discretion (besides formations). It's just another cold weather uniform item. How the fuck did you work outside?
[cnoqlyq] (score 1, diepte 4) Just like anyone else the years before that never had a beanie. When I had the old greens there was a [field cap that had this side cover over the sides](http://www.mcguirearmynavy.com/images/W/Ranger-Cap-Woodland-Camo-Hat-BDU-Cold%20Weather-Combat-Patrol%20Cap-Ear%20Flaps-Army-Navy-Air%20Force-Marines-Armed%20Forces.jpg) which was a life send when working patrols or whatever.
[cnoq58t] (score 1, diepte 1) we could when I was in 07-11, but that was Fort Drum.
[cnoqhbk] (score 1, diepte 2) Was in from 04 - 12, station in Auburn, NY (National Guard Armory), Fort Drum, deployed to Iraq from Ft. Dix, NJ (during August to October), Baghdad Iraq, stationed on Camp Blanding for 3 years), was deployed to Qatar and Turkey.

Not a single time during my entire time in, my interactions with the countless companies, battalions, and brigades, did I **ever** see someone with a beanie on during the cold months.
[cnoqqo2] (score 1, diepte 4) I remember the PT uniform change. That was awesome doing PT in 2 foot snow - but at least my head was warm!
[cno6l8z] (score 1, diepte 0) not sure if private like or what I expect out of  future Lt's.......hmmm
[cnof1e6] (score 1, diepte 0) Oh nice. Real nice UNG.....

Tommy P will shit a new barracks if he sees this
[cnp1wth] (score 1, diepte 1) "My name is Tommy Palmer. I wear two hats, hooah!"
[cnp26xt] (score 1, diepte 2) No hazing, Hooah?
[cnp544t] (score 1, diepte 3) "Be careful with the pool cue! Might set off the fire alarm,  hooah!"
[cnnp0na] (score 0, diepte 2 OP) And it also wasn't even that cold.
[cnnpore] (score 0, diepte 3) Jesus christ....
[cnnqbcn] (score 0, diepte 1) Not even remotely...it seems to depend based on the school and unit; I still see half the kids in Virginia wearing "school" patches on the right.
[cnolvim] (score 0, diepte 4) upvote for ROTC at VMI is stupid for other reasons! :)
[cno6s1s] (score -1, diepte 3) Then, you would have to deal with our Captain, who's totally psyched to be taken from the real Army into CadetLand and absolutely won't jump down your throat for no reason (assuming you're O2 or below).
[cno2v59] (score -1, diepte 2) Ah because it's not part of the field uniform. You young cats and your fancy new beanies. I remember back in the day...  *queue flashback sequence*
[cno7djf] (score -2, diepte 3) Back in the day?........As a 1LT, there is no such thing as "back in the day" unless you were ambitious enough to make E7 before submitting your green to gold packet.
[cnnsg3y] (score -3, diepte 0) God damn it, Cadets.

=== THREAD 18j52f3 ===
SUBREDDIT: r/Firefighting
DATUM: 2023-12-15  SCORE: 58  REACTIES: 64
TITEL: Doctor says I (21m) have achilles tendinitis in both feet. I’m a wildland firefighter, just how fucked am I?
POST (source_id=post):
I’m a wildland firefighter and pretty much all season I had pain in my heels, I just finally had it checked out and he said it was Achilles tendinitis, he didn’t tell me much and I didn’t ask him about whether or not I could continue firefighting. Has anyone here dealt with this issue before and how did you go about it? I am very worried I’ll have to switch careers and find a desk job or something if I wanna be able to walk when I’m 35.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kdho1x5] (score 143, diepte 0) > I didn’t ask him about whether or not I could continue firefighting 

You should have asked this.  Get back in touch with them and ask.
[kdhp6l4] (score 40, diepte 0) People are just gonna tell you to go back and ask the doctor, if you don’t like their opinion, ask a second doctor.
[kdhufxj] (score 30, diepte 0) Short answer: Take care of yourself and you'll be fine. 

I had Achilles issues to the point I couldn't walk a few years back, I took a few months of rest to PT it and was back to normal pretty quick. Now it flares up every now and then in the cold but it's much better overall.

I'll save you the PT trip and just tell you what they told me for $50: Do eccentric calf raises every night before bed.
[kdhyvzj] (score 14, diepte 1 OP) Definitely
[kdhpyrk] (score 13, diepte 0) Had a guy twice my age who was former military and a very well seasoned firefighter. He had heel issues since his military days (25-30 yrs ago) where if he walked around or stood for so long it would start hurting and it would make his condition worse. My advice is take every precaution you can to recover and heal. If you don’t, you’ll regret it.
[kdhzzub] (score 8, diepte 2) See what treatments or rehab they offer for it. Maybe cortisone shots before wild land season. I get one in my knee before it starts
[kdiuw37] (score 7, diepte 4) It happens! That’s why we do research and follow up. Not following up is what hurts us
[kdhtz2o] (score 7, diepte 0) I had heel and foot pain for months. It was especially bad in my fire boots!
I went to a physical therapist. He helped me strengthen my feet and ankles. He also used dry needling on my calves, they were super tight!
He got me out of pain back on my feet.
[kdij392] (score 7, diepte 2) Don’t take some randoms dudes advice. Get the program tailored for yourself. 

I’ve had it too - pay the $150 bucks it costs to get evaluated and get on the exercises you need to do. I DMed you the name of my physical therapist, they do online evaluations.
[kdhpjy2] (score 6, diepte 0) I had severe tendinitis in my feet and got dropped from a department hiring academy because of it. Took about a year to heal well enough to do the job again. Still flares up from time to time. Do stretches and calf exercises to pull the tendons, your career isn’t over. But commit to rehabbing for a while and learn to listen to your body when it starts to hurt.
[kdhz0ke] (score 6, diepte 1 OP) Thank you. I’ll get on that
[kdi8668] (score 5, diepte 3 OP) I’ll make another appointment. I should of went into the first one more prepared to ask questions.
[kdielv0] (score 5, diepte 2) I’ve had lots of foot pain that led to joint pain and back pain . Buy better boots for one . Not all boots are the best for everyone I got onto thurogood boots n they transformed my work experience
[kdhus88] (score 4, diepte 0) I’ll second others and say you should get your Doc’s opinion and you should raise your concerns with them. Then I would most likely suggest you have your Dr. prescribe you to see a physical therapist and begin seeing someone who does a lot of work with athletes regularly. 

I don’t know how your condition is, but likely some or most of this pain could be addressed if you’re willing to spend hard hours doing preventive care. It won’t be easy but with the right routine done regularly you could almost certainly overcome this.
[kdinram] (score 3, diepte 0) Try knees over toes guy
[kdk1033] (score 3, diepte 0) You're not fucked at all.  

Physical therapy will make a big difference.  This is where you'll strengthen the muscles that will oppose the muscles that are pulling on your tendon(s), learn healthier ways to move, and possibly orthotics if there are some mechanical issues that can't be fixed through strength and endurance training.

You need to find the right PT.  One that will help you achieve your goals. Many PTs seem to be mostly focused on helping that office worker recover from the slip and fall.  You need one that is specifically experienced with 1) the type of injury you are experiencing, 2) treating people in the same line of work (firefighters, cops, etc.) and 3) treats you like a professional athlete (which you are (kinda)) who needs to not just be 100%, but 100% AND strong enough and moving smart enough not to get injured/re-injured.

Take it seriously and your body will endure all the hard fire seasons and still work well when you're in your 60's.  Treat it like a part of your job every day and a key to your safety and you'll be fine.
[kdkmbug] (score 3, diepte 0) I’m on a shot crew. I dealt with this during the off-season one year. I’d recommend switching the boots you’re using. For me, it was the Scarpas. I use loggers now with no issues.
[kdlj85a] (score 2, diepte 3) This! Injuries and conditions should be addressed aggressively while they're early. Don't settle for anyone's opinion that you just wont be able to do XYZ any more. Ways exist to deal with worse conditions than tendonitis, you just have to find them.
[kdhwvfi] (score 2, diepte 0) I was reading that way too fast and was wondering why you needed a doctor to confirm you had achilles tendons…..

![gif](giphy|t64oxIpnQwF8ilGfZQ)
[kdi7ooy] (score 2, diepte 1 OP) Luckily i was just laid off for the winter this last week so I’ve got around 3 months minimum to treat this. My doctor sent me home with heel lifts and told me to do the runners pose stretch but that was basically it. I’m feeling a little frustrated that he didn’t tell me more because I’ve got loads more info from Reddit than an actually doctor. I should of just asked more questions.
[kdi5vau] (score 2, diepte 0) I’m not a doctor. I’ll echo what everyone else says, and recommend having a talk with your doctor. I think you might find that physical therapy might come up. Tendinitis is painful irritation and swelling of the tendon (in this case, your Achilles tendon), and needs rest to heal. That’s it, there’s not really a shortcut to that part. Afterward, things like orthotic inserts for your boots might help prevent it, coupled with some habit changes like stretching and specific exercises. But the biggest thing for now is letting your body heal.
[kdj00n2] (score 2, diepte 2) Improperly sized orthotics can make it worse but when they are properly used, it’s one of many valuable tools that helps heal and prevent further injury. It’s important to have a professional diagnose and fit them. Not like, REI shoe sales professional, but podiatrist or doctor professional. Here’s an article (if I’m allowed to post it) if you’re curious where I’m coming from or might be interested in that type of thing. 

https://link.springer.com/article/10.2165/00007256-198502050-00003
[kditgx2] (score 2, diepte 2) If it was caused by your work  or agrivated by work you can still file a claim.
[kdimcq9] (score 2, diepte 0) [Airrosti](https://www.airrosti.com/) Physical Therapy.

I had plantar faciitis in both feet many years ago, and they fixed me fast.  They have clinics all over the US, and most insurance plans count it as physical therapy.
[kdiyowj] (score 2, diepte 0) Ditch the logger heels, buy yourself a pair of xeros, use the search bar on r/footfunction, and start working on your ankle strength and mobility. You're only as fucked as you let yourself be. Don't count yourself out until you've had a minimum of 4 weeks of a *dedicated* rehab and strengthening program. If you won't put in the leg work (ha) to stay healthy, yeah, you're eventually going to be fucked no matter what the doc tells you. Working 6 months on at 110% and 6 off at near zero requires a lot of attention to injury care, and ideally, prevention.

But for what it's worth, tendonitis is an almost meaningless diagnosis. The diagnostic criteria doesn't go much deeper than "does this hurt" and if yes, "try taking some time off". Your tendons can develop and strengthen just like muscles, it just takes a different type of training.
[kdjc0jj] (score 2, diepte 0) There's a lot of advice already posted here. Some of it is very questionable. Clearly some of these people have never spent days on lumping over rough terrain firefighting if they think the answer is going barefoot,  that's just not realistic for the line of work. 

I had terrible tendinitis in my knees when I was military. Simple fact tendinitis isn't doing actual any permanent damage, it just hurts like fuc. (Carrying half your body weight on your back does so damage though).  

First thing you need to let it do is calm down. It's inflammation that'll only get better with rest. Anti-inflamatories will help but won't solve it. Don't lose your fitness though, just substitute something easier on the body, riding a bike might work for you, swimming will definitely be good for it if you have a pool you can access. 

Next find boots that work you, this can be quite a process but once you find the right ones for you it'll make a massive difference for next season. 

Do you work a 14-2 roster when you're working? If you find it starting to flare up again next season as soon as you can look at something to help manage it through the season, acupuncture can be really good. Massage might help as well. Hopefully you'll be able to manage it through the season
[kdjlysn] (score 2, diepte 0) If you work for the feds, always get a second opinion on diagnosis and retain every single medical record.
[kdkhli9] (score 2, diepte 0) See a physical therapist as soon as possible. It took me over a year to get over mine that I had in both. I decided after a day of drinking and floating on a boat that I’d try out my cousin’s new weighted jump rope. No stretching and barefoot probably wasn’t the best idea. I’m also 2x your age so you might recover faster, but it’s a long slow process. No running, or jumping. Lots of stretches. But definitely get to a PT as soon as you can so you can start getting better.
[kdkudh4] (score 2, diepte 0) As someone that has suffered tendinitis in the past try a chiropractic your feet.  It took me three full sessions and pain, but damn I've never felt better and zero pain since then
[kdlql25] (score 2, diepte 0) Okay. Your not fucked. That can go away it’s not permenant. Rice, anti inflammatory, rehab, time, phsyical therapy, go see a doctor, maybe get prolotherapy
[kdomjeo] (score 2, diepte 0) r/wildfire if you want to reach more wildland people. Hope you get better before season starts dude
[kdpl79f] (score 2, diepte 0) What’s up my guy. Try going barefoot as much as possible when not on the job. Including barefoot shoes. Your feet will be sore a bit at first but then strengthen up and bring the rest of your legs with it. I’ve had problems with this as well as a few friends in the past and it’s worked for all of us
[kdhpa9q] (score 1, diepte 0) Depends, how bad is the pain? Is it manageable? Will the condition get worse?

If it hurts carrying just your body weight, how will it feel carrying someone else’s? You’re fine as long as you can do the work without endangering your team.
[kdhzd1w] (score 1, diepte 1 OP) I did just get new boots and it seemed to help slightly
[kdwtfvq] (score 1, diepte 3) Downvoted by big shoe. If people only understood how their feet work.
[kzrssfk] (score 1, diepte 4 OP) Hiking up steep incline with 50lbs on your back with no heel is a terrible idea. Day to day barefoot boots are great but not for wildland firefighting. That’s half the reason I was injured
[l1374s8] (score 1, diepte 5) I disagree buddy. Ive hiked in heavy packs and I have done wildland firefighting. My suggestion wasn't to work in barefoot style boots though. You have to wear NFPA boots. It was to rebuild your feet in the off season..
[kdhxkyu] (score 1, diepte 0) I got it in my shoulder and even had x-rays because I thought it was a rotator cuff. Doc ended up writing me a prescription for physical therapy but honestly it took 5 years of not doing any heavy lifting for it to heal up fully. really sucked. Good luck man
[kdhzfsm] (score 1, diepte 1 OP) Thank you
[kdi4t2c] (score 1, diepte 0) This is almost certainly not a disqualifying issue from the job, it really sucks though since it’s really hard to rest your feet and allow the tendon to heal up.

You need to start physiotherapy yesterday.

You will want to get an ultrasound done to determine the severity of your injuries. It sounds like it’s probably standard overuse/inflammation + irritation, but it’s helpful to know there aren’t any minor tears.

With the ultrasound results, your physiotherapist can make an appropriate rehabilitation plan comprised of rest, pain control, stretching, strengthening, and therapies like ultrasound, acupuncture, or electroshock.

They can also give you a rough timeline of how long it should take to heal under ideal circumstances.

I was able to work through my Achilles injury (grade 1 tear) by using a prescription hi-dose anti-inflammatory cream, physio, getting a PRP injection, and using heel lifts.

The heel lifts reduce the amount of stretch and stress on the Achilles, I’m not sure if these are a viable option for your situation.

Keep in mind, working through an injury like yours can easily make it worse.

I highly recommend the Ultrasound and Sports Doctor + Physiotherapist combo, if possible, to get yourself a comprehensive individualized plan.

If you can’t afford physio or don’t have benefits etc., I still recommend (if possible) getting the ultrasound and paying for at least 1 physio appointment to get at least a basic rehabilitation plan.
[kdie8zr] (score 1, diepte 1) Inserts just hide the problem and make it worse. It weakens the supporting muscles in your feet and ankle. He’s be better off transition to zero drop boots and strengthening his bare feet more
[kdil51n] (score 1, diepte 2) Nope. Zero drop is not the solution for the majority of people. It requires a huge adjustment period if it even works for the person, and can exacerbate the issue even if done correctly. 

I was a huge zero drop proponent for a long time (13+ years - I used to run races in the old school elastic lace Luna Sandals to give you an idea how long I’ve been at this) but over time have come to see the differences between modern habits and modern terrain versus that of our ancestors who went shoeless (zero drop). For one, in the past humans didn’t walk on hard, completely even (concrete) terrain all day. You’re asking for a repetitive stress injury from that to begin with. Most need a bit of padding and some heel lift to accommodate for these and other things.
[kdi66x1] (score 1, diepte 0) Talk to your HR or OSHA guy/girl and get on workers comp until your Achilles are healed up then go back to work
[kdi7wj7] (score 1, diepte 1 OP) I’m laid off for the season, once I am rehired I’ll have a talk with my supervisors about it.
[kdia2s1] (score 1, diepte 0) The fix for this for longevity would be rest and PT. There is likely an underlying muscular imbalance that’s contributing to this. Stay away from “supportive” fixes like orthotics because even if that allows for temporary relief, it does not solve the actual issue.
[kdidafl] (score 1, diepte 0) You’ll be alright keep working
[kdidmi9] (score 1, diepte 0) Your health is much more important than this job. Trust me
[kdieact] (score 1, diepte 0) Try to get a dispatch job and then give yourself time to recover. Fire isn't worth destroying your life. Working in dispatch, you can still stay involved, get good hours, and not be working a physically demanding job.
[kdilh62] (score 1, diepte 0) I’ve had this…. Rest and a boot (or boots)  is the only thing that will fix this.
[kdinhmh] (score 1, diepte 0) Probably run less.
[kdinihk] (score 1, diepte 0) Current military, late 30's. I have been struggling with that shit for years. It has its bad days that's for sure but it also shouldn't keep you out of the field. Good luck and lots of anti-inflammatory medication.
[kdinpx8] (score 1, diepte 0) Ok so hear me out with some eastern juju whimsical nonsense for a second and I’m happy to go deeper into it. 

But inflammation is both additive and subtractive. If you have rando unexplained inflammation, try going on a diet that eliminates major inflammatory foods. Both paleo and whole30 are great east ones to follow with whole30 having a wider range of foods. 

Inflammation is an immune response 80% of your immune system is in your gut. So if you decrease the inflammation in your gut you’ll decrease your systemic inflammation. Food and chemicals are major players for gut inflammation. 

Remember that inflammation is subtractive, so reducing systemic inflammation (via your gut) will reduce inflammation in your achilles, and might bring it low enough to manage and get stronger without ticking your achilles off. 


And for anyone who works 911…you know those uncontrolled arthritis calls? Go look in their pantry/kitchen if you can. Maybe the even the fridge. You’ll probably see a shit ton of inflammatory foods. You never get uncontrolled arthritis calls from the pts who rawdog kale on the daily. 

It’s something interesting to pay attention to.

But really, give it a solid try for 30 days.
[kdiqf64] (score 1, diepte 0) For starters, most people wear trash footwear.  If you’re able to, I suggest getting better footwear all around and avoid walking barefoot and in flip flops/slides (they’ll stress your achilles).   I’ve been a runner for a couple decades (former collegiate middle-distance), worked in specialty run shops on both coasts, had all kinds of overuse and stress injuries, and currently have a job in my city’s FD- so I appreciate the concerns you have.  But really, you’ll be fine.   Most recently, during a block of high mileage I developed Achilles tendinitis. Did a couple weeks of PT and have incorporated the exercises into my daily routine.  You’ll be fine.   

Consider the shoes you wear, the heel-toe drop especially can impact your achilles, get to physical therapy so they can show you the exercises you should be doing, and enjoy the time you now have to relax a bit and dial it back to focus on building a better foundation.  Again, you’ll be fine 👍
[kditeg2] (score 1, diepte 0) I’m not wild land but structural. Couple years ago I my plantar fasciitis was flaring(heel pain) so I decided to go to a podiatrist. Found out I had haglunds deformity from wearing improper fitting boots but also Achilles tendinitis. Switched from special made orthotics to these ones on Amazon and did therapy once a week for 6-8 weeks and the pain went away.
[kdjaxk7] (score 1, diepte 0) Here's a list of things I did (I had a slight rupture in my right A.T.)
- Time off
- changing the soles of my shoes
- stretching
- calf and tibialis exercices

It takes time, but you can make the pain lesser and go away. For starters, I'd suggest a compression sock for the ankle / achilles area.

Good luck
[kdmxm7v] (score 1, diepte 1 OP) Yeah I’m definitely a little over loaded with information right now and maybe even more confused I’m definitely making another doctors appointment but I at least feel more hopeful seeing there’s obviously a lot of stuff I can do. Doc made it sound like my only option was heel lifts and the runners pose stretch.
(15 reacties met lagere score weggelaten)

=== THREAD 53jlh0 ===
SUBREDDIT: r/army
DATUM: 2016-09-19  SCORE: 118  REACTIES: 54
TITEL: Who needs gore tex when you've got this much heat on your feet?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d7ts426] (score 83, diepte 0) Every BSB will be swarmed with these next payday.
[d7tyw69] (score 70, diepte 0) Gotta wear them Jordan's just in case 1SG wanna fuck around and get dunked on.
[d7u5036] (score 33, diepte 1) Ball so hard muthafucka wanna Art. 15 me
[d7to19t] (score 30, diepte 0) Gonna see if I can get away with them
[d7to857] (score 24, diepte 1) I'm going to guess with the MJ logo on the boot tongue, that makes a 'No'.
[d7txa1b] (score 24, diepte 1) I wear my gore-text to the DFACT.
[d7to2rn] (score 19, diepte 0) Are they reg-compliant?
[d7tq5dc] (score 18, diepte 2) I think subtle logos on boots are fine. Even the issued Belleville's have their name branded on the side
[d7txesk] (score 15, diepte 2) > DFACT.

#triggered
[d7tq8wa] (score 14, diepte 3) I would say that's different because

-- They're issued, and sanctioned by the Army

-- The 'logo' of Belleville isn't unnecessarily 'flashy' or 'trendy'.

If the Oakley O was a No-Go...That's probably gonna be too.
[d7u75t6] (score 13, diepte 1) If you can get a nice blouse to cover the logo I bet you could get away with this for a hot minute
[d7tqpko] (score 13, diepte 5) I don't mean this to sound snarky or 'look here son' --

Are you old enough to remember when these first came out, and they had the sneaker look and giant O along the right side of them?  They were banned, and *then* Oakley came out with compliant ones.

E:  When I reference the Oakley O in the beginning...I was referring to when it was on the side of the boot.
[d7u6o3p] (score 11, diepte 0) The old Nike SFBs are super popular in the street wear scene. Go look at one of the street wear subreddits and they will go nuts over that boot.
[d7tqjlq] (score 10, diepte 4) What kind of uniformity-fascist wouldn't let you [wear Oakley boots?](http://uspatriottactical.com/oakley-si-light-assault-ar670-1-compliant-boot-coyote-11188-86w/)
[d7trei6] (score 8, diepte 0) You like saying gore text don't you?
[d7u419e] (score 8, diepte 1) remember the air Jordan riots back in 2012? 

Hood rats who can barely afford rent stampeding each other over a pair of god damn over priced shoes in god damn footlockers across the country....then mugging each other in the God damn parking lot afterwards. 

Stop the bus I want off this planet
[d7vbxb5] (score 8, diepte 1) This is so wrong, but so right.
[d7tv3v5] (score 7, diepte 1) >  670-1 only out lines height and materials

And color.

And that everything you purchase for your uniform must be manufactured in accordance with the UQCP or the heraldic quality control system.

And that everything you purchase including optional  uniforms  and  other  uniform  clothing  items  sold  in  the  MCS,  in  exchanges,  or  by  commercial  sources will  contain  a  label,  stamp,  or  certificate  issued  by  the  textile  technology  team  at  the  Natick  Soldier  Center.

Not to mention that grey areas are subject to your local command finding those items to be 'professional' in nature.
[d7u7xoh] (score 7, diepte 1) Ironically, they're famous for street wear because Shia LaBeouf wore them once with jeans.
[d7umrzv] (score 6, diepte 3) Madman! Not below the third eyelet!
[d7tzxqq] (score 6, diepte 5) Yes, but it is [extremely subtle](http://store.nike.com/us/en_us/pd/special-field-mens-boot/pid-10006024/pgid-10968350), and it's compliant because they took the appropriate steps with the military, not *solely* because of its appearance.
[d7tojpq] (score 5, diepte 2) I didn't look up close.
[d7tphue] (score 5, diepte 2) I mean, it looks easy to remove if you really wanted to.

But nobody is going to shell out the cash for the Jordan branding just to cut the brand off of them.
[d7tzsja] (score 5, diepte 4) Nikes has the swoosh.
[d7trkob] (score 5, diepte 0) These look eerily similar to the old style Nike SFB except some slight modifications and a Jordan logo.

Also, people that pay as much as they do for Jordan's are retarded.
[d7tppfn] (score 4, diepte 3) It concerns me that we can't see the right side or heel.  From other pictures, it looks slick all around.  I haven't seen anything that shows the underneath tread; there could be a logo imprint there as well.
[d7u7pfn] (score 4, diepte 0) would rather file another DTS voucher than wear that bullshit on my feet.
[d7umk4n] (score 3, diepte 2) I got that mad low ankle blouse going on
[d7tp0ew] (score 3, diepte 3) It's hard to see at first glance.
[d7x22a4] (score 3, diepte 5) If Delta wants to wear Oakleys, that's their business, but i don't want to see them on you again, hooah?
[d7tsfoz] (score 3, diepte 4) Meh, I think the placement is going to be fine if that is the only issue you see. Also, I don't think I ever caught any flak for the Oakleys. Don't remember where the "O" was when I wore them though...
[d7tsvo9] (score 3, diepte 5) > Also, I don't think I ever caught any flak for the Oakleys.

I'm talking about circa 2008, if that helps.
[d7um91n] (score 3, diepte 5) I had to put a piece of electrical tape over the O in order to wear my Oakley sunglasses.
[d7u9q3z] (score 3, diepte 3) My danner's have a very subtle "Danner" printed on the sides. Nobody has given me shit yet.
[d7txpnj] (score 3, diepte 1) I heard the lip at the front isn't able to exceed the trim, making these unauthorized. I heard this from a barracks lawyer, so take that with a grain of salt.
[d7uvw49] (score 3, diepte 1) Saw a guy out in shorts wearing them the other night. Not in a .mil town.
[d7ufhhn] (score 3, diepte 0) Finally a sensible boot for those for which ball is life.
[d7ulpiz] (score 2, diepte 4) The Oakley O is a no-go? Sucks to be my ENTIRE BATTALION that thinks Oakleys are the only authorized sunglasses since the logo related language is pretty much exactly the same.
[d7uoh72] (score 2, diepte 4) > 'flashy' or 'trendy'.

Is a logo from 1988 still flashy?
[d7uecwv] (score 2, diepte 2) That's still totally a thing here.
[d7tsij4] (score 2, diepte 0) You heard it here first, we are going back to tan boots because that is the future.
[d7ucabw] (score 2, diepte 0) I'd wear Jordans, but I'm not a Mason...
[d7uoinr] (score 2, diepte 1) Got til 2019 bro.
[d7wdfvk] (score 2, diepte 1) For those "Of" which,*
[d7x2d7f] (score 2, diepte 1) So how's anger management going?
[d7u1v96] (score 1, diepte 6) Not really, I don't remember what year I bought my first pair of Oakley boots lol.
[d7u0co8] (score 1, diepte 2) Danner has a visible logo on the outside heel (embossed) and they're reg-compliant.
[d7vexh8] (score 1, diepte 1) Anyone else remember "Gore Tex" by Sir Mixalot?
[d7ufaai] (score 1, diepte 0) Yeah but are they gonna make in coyote? Dat OCP...
[d7wflpd] (score 1, diepte 2) Good ole auto correct,  thanks!
[d7uh0uv] (score 1, diepte 0) They're a little late to the game with us all transitioning to the brown OCP boots.
[d7xaic1] (score 1, diepte 2) Some days are better than others, I try to let the hate flow through me.
[d7ves6j] (score -1, diepte 0) The term "colorway" makes me want to smack the shit out of someone.
[d7tu0om] (score -4, diepte 0) Boots to be compliant are really only about how tall the boots are compared to regulation. 

In Germany we could wear the German Army Winter Gore-Tex lined boots in uniform and during inspections. 670-1 only out lines height and materials. Looks compliant even with the logo in the tongue.

