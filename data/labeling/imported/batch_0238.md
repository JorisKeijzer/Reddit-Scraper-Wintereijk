# Label-batch batch_0238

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
Schrijf het resultaat naar `batch_0238.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 81foah).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 81foah ===
SUBREDDIT: r/goodyearwelt
DATUM: 2018-03-02  SCORE: 110  REACTIES: 46
TITEL: [Review] Bedo's Leatherworks saved my shoes
POST (source_id=post):
#Overview

Two of my pairs needed a resole. Steve at Bedo's is a wizard and legitimately saved a pair of my shoes. Here are pics of the process:

* Alden Color 8 LWB with Antique Edge - [Video (NSFL)](https://www.instagram.com/p/BevNT-WFyGg/?taken-by=bedos_leatherworks), [Album](https://imgur.com/a/PrANG)
* Rider Scotch Grain Shell LWB - [Album](https://imgur.com/a/VsbEQ)

These are probably two of my favorite pairs, and I had some paralysis by analysis when looking at cobblers. I read Yelp reviews of dozens of NYC cobblers including B Nelson.

I looked at reviews here/elsewhere by /u/deusis, /u/tichoblanco and others and felt it was best to send them to [Bedo's Leatherworks in Falls Church, VA](https://www.instagram.com/bedos_leatherworks/).  

Steve (the main guy at Bedo's) was incredibly easy to work with. We went from Emailing to FB chat and responses were quick. I asked a bunch of questions before sending them off until I was comfortable with where we were going to go with these pairs.

**Disclaimer:** I highly recommend against beating your shoes to shit, though it apparently is a fun adventure for cobblers to put them back together.

#Pricing and Timeline

**Resole with conversion to Dainite + Refinish: $180**

Other work I had done that came up was pretty much done at cost. 

Timeline: About 10 days per pair + shipping time*

Ended up being about 4 weeks since he had other work to get done before mine 

#Details

I treated these shoes like garbage if I'm being honest. I wore them into the ground then had to deal with a move so I just let these get beyond a point of return before shipping them off.

I considered JR Leather soles + toe taps before Dainite but I felt like the rubber would be better for NYC concrete. Steve was able to do them without adding extra padding or messing with the volume of the shoe (Allen Edmonds is not able to do this for conversions).

The Alden tear came up during Steve's investigation. I thought they were goners but he was pretty confident he could still make the pair. This led to him essentially rebuilding my shoes. 

The Riders were more straightforward despite them having a giant hole in them. He went the extra mile by evening color on the shoes without overly darkening them, then swapping out my gross as fuck insoles for new ones. Plus the brick red soles are a great touch.

#Conclusion

Don't treat your shoes like shit like mine. 

I'll always be sending my stuff to Bedo's. You really should too.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dv2vwvz] (score 18, diepte 0) Steve has been in this trade in NoVA here for over 40 years. Real class act. Superior work, which commands a higher price. I have him working on resoling and refinishing my RW Beckmans. Can't wait to get it back. He's quite busy as he's got more than just footwear to do... He does leather in general, bags, and even some alterations of clothing.
[dv2ua98] (score 13, diepte 0) Thanks for posting!  Did the shoes fit differently after the work, because I'm assuming that he had to use a 'generic' last when he's doing the work..
[dv2uk7e] (score 12, diepte 1 OP) Great question: neither fits differently after the work. It was something I emphasized and asked multiple times throughout the process, because I know myself and others have had issues with conversions from AE. Then with the tear on the Aldens I was worried that he would have to pull in the shoe to accommodate. 

I actually didn't ask him how his process works with respect to lasting. I know he does a lot of work for Rider and is Ron's go-to guy so he might have had something for the Riders I gave him.
[dv2uz9v] (score 6, diepte 2) Good to know!  I plan to send him an EE width shoes, wanted to make sure that I get back an EE width shoes.  I'll reach out to him and see what he says.

Thanks again, bud!
[dv2varu] (score 5, diepte 4) Shitty Alden, Wacky EG, what else should I refer, haha
[dv2wheg] (score 5, diepte 2) > so it might as well be Jersey...

I dont know if we should take offense to that ^you ^traitor!
[dv350qd] (score 5, diepte 3) Check out [Felix Jouanneau.](https://www.instagram.com/felixjouanneau/) He's kind of like England's Brian the boot maker, but on a motorcycle.
[dv2yt94] (score 5, diepte 0) Wow, I may have found my future cobbler. Do you know if he does anything stitchdown related? And what's conversion?
[dv3nz5t] (score 5, diepte 0) Thank you for your report.  We need more of these posts showcasing the work of good cobblers so that more discerning people can get work done on their valuable shoes/boots. With an emphasis on *quality* work rather than being cheap or fast.  Alot of shoe repair joints are either hacks or businesses you should't trust beyond topy'ing, if that.
[dv2v6t1] (score 4, diepte 0) This is absolutely wonderful. I'll be keeping them in mind when I need something in the future!
[dv34o0c] (score 4, diepte 0) Holy crap! Even better he's local-ish to me! I took my Indys to Sam Torrey in Arlington for some minor work that he did well enough, but I might have to move my future business here.
[dv2v3md] (score 3, diepte 3 OP) Just tell him the guy with the shitty Alden's sent you. He'll know who you're talking about lol.
[dv2vi9y] (score 3, diepte 0) Do you know if he did the stitching for the stormwelt on the Riders? Pretty curious about that since I have two pairs with a storm welt similar that I'd like fixed as well.
[dv2vzjb] (score 3, diepte 0) Aren't you located in NY? Is there a reason why you didn't choose B Nelson? Just curious since I would think it would be much more convenient to be able to drop off/pick up locally. Not taking anything away from Bedos as he did a fantastic job with both pairs.
[dv2wa6x] (score 3, diepte 1 OP) B Nelson has had some serious issues with drop ins with respect to timelines, pricing changes and CS work so I wasn't very comfortable taking them there. 

At first I planned on taking these to Bedo's and then another pair I had to B Nelson, but after the work Steve did I just figured I'd send him everything and not mess around.

I'm sure B Nelson does great work and Yelp reviews are outliers a lot of time time, but I figured for these pairs I'd pick quality and peace of mind over convenience. 

Plus B Nelson is all the way across town so it might as well be Jersey...
[dv2wadk] (score 3, diepte 0) I do wonder how that rip is fixed. Was it came off from the welt stitching or was it actually ripped off from the welt. 

 Absolutely wonderful job. I follow him on Instagram.
[dv2y840] (score 3, diepte 1 OP) Alright so the way I understood it was that it was a tear in the shell that then ripped it off from the welt. Steve used a piece of nylon (you can see the tear and the nylon in the album image 8-9), stitched the shell to the nylon to reinforce and fix the tear then re-stitched the welt. It was described as "glue patch between upper and lining then sew the patch into welt".

I hope that answers your questions? I've been copying+pasting these and sending them to him over FB chat so let me know if that didn't.
[dv33qje] (score 3, diepte 2) Yeah that answers it.

 Really good job. Wish there was a cobbler like him in he UK not that I’ll ever wear my shells to that level. Haha
[dv2wwgv] (score 3, diepte 0) Amazing work on that pair of LWB's!
[dv35zd8] (score 3, diepte 1) Conversion is changing from the stock type of sole to a different. In this case, they came with leather soles and he had them changed to Dainite. Allen Edmonds will do this, but as noted can't promise no change to volume (which seems weird to me).
[dv36a6k] (score 3, diepte 3) No idea. AE charges an additional $20 on top of their standard service for it, regardless of what you switch to, but any cobbler should be able to put whatever on your shoes as long as they stock it (or can get it).
[dv36eg9] (score 3, diepte 3 OP) Alden won't do conversions in their recrafting - so you'll get leather back. Lots of cobblers don't work with Dainite often if at all, though it has become more popular recently.

AE adds in a heel pad when they convert to dainite which will 100% change volume.
[dv39xcs] (score 3, diepte 4) Do you know what the reasoning behind adding the heel pad is?
[dv3eyke] (score 3, diepte 5 OP) I believe they add nails for a dainite conversion and add the heel pad to cover it up. I 100% know they add a heel pad (they did for both of the pairs I recrafted). See here:

https://www.reddit.com/r/goodyearwelt/comments/33i14k/discussion_allen_edmonds_dainite_soles/cql2ltl/
[dv3et2v] (score 3, diepte 0) Steve is a legend on the Allen Edmonds Enthusiasts FB group. His work is top notch every single time and his restoration projects are a pure work of art. Mind you, I have never interacted with him personally, just judging by the quality posts he brings.
[dv2xu65] (score 2, diepte 1 OP) I just basically copied and pasted your question to Steve. His answer:

>No the storm welt is the same . This design is basically glued on and then Blake stitched
[dv37gwo] (score 2, diepte 4) Holy shit. How was I not aware of this. Will totally check out.
[dv47wra] (score 2, diepte 5) I am going to DM him soon to come and visit his workshop.
[dv3bo6y] (score 2, diepte 2) That's so awesome. The upper like that I'd assume beyond repair.
[dv4bdjz] (score 2, diepte 4) Dang, this is unfortunate to hear. I have a lot of pairs of AEs and moved from San Diego to Milwaukee a couple years ago. Haven't had to get any recrafted yet, but I was thinking of converting to Dainite when I do due to all the weather here.
[dv4eu7j] (score 2, diepte 5 OP) I would just do it with Bedos. He doesn’t add a heel pad so you should be good. Or you can contact AE about resoling with v tread
[dv32uft] (score 2, diepte 0) That's absolutely amazing. You seriously beat those shoes up! I'm pretty amazed at how well he was able to restore the uppers. Do you think you could ask him for some tips on what he did to bring the uppers back to life?
[dv382ev] (score 2, diepte 0) Cool! Great work on the LWBs.

Sort of a shoe repair related question. How much to convert the 4 speedhooks  on my shell Aldens to holes? They keep getting caught in my pants. I'd take them to my local cobbler, but they're shell. Don't want them to be messed up.
[dv3dnsf] (score 2, diepte 0) Very impressive and good call with the Dainite soles, NY concrete is damn tough for my shoes.
[dv3doxx] (score 2, diepte 0) Give that man a beer! What a great job.
[dv3fhqt] (score 2, diepte 0) Impressive work. Literally breathed life into those old boots, kudos.
[dv3h4fu] (score 2, diepte 0) Skilled.
Craftsman.
[dv3wmzw] (score 2, diepte 0) Who is bedo and what's his contact info?
[dv3x48p] (score 2, diepte 2) Thanks hungryboy.
[dv3yxdm] (score 2, diepte 0) I’ve taken all of my shoes to him for French tips, heel replacements, stretching, and any deep scratch/scuff repairs. My latest project for him was a restoration project. I took an old but favorite pair of black ankle zip boots that are over 10 years old and had him replace the heel since the uppers were still in great shape. It was a glued sole (bought way before I knew anything about gyw) and he ended up making a brand new sole for me using house leather and Blake stitched it. In addition, he made the outsole and heel fun by adding a bold red accent. He’s also helped me restore an old leather couch cushion too.  Taking 2 new pairs of J.fitz shoes to him tomorrow to add topys.
[dv48fws] (score 1, diepte 4) That's such a perfect description
[dv367e2] (score 1, diepte 2) Is this an uncommon request?
[dv3tbrx] (score 1, diepte 0) Huge fan of Bedo's! I took my grandfather's Vietnam era leather bomber jacket to get repaired/refinished, and it looks brand new.
[dv3wvwn] (score 1, diepte 1) Look up bedos_leatherworks on instagram. The guys work is unbelievable.
[dv3wndu] (score 1, diepte 0) I want to learn more about the construction process
[dv3wy40] (score 1, diepte 0) I’ve been following this guy for months and still can’t believe the quality. I’m excited to send a few pair into him soon. Thanks for posting.
[hqkk153] (score 1, diepte 0) ~180 per boot here, timeline on two pairs is 10 weeks and counting. I agree with him being a master and responsive though; I haven't gotten the boots back yet but that's expected because mine were rough and a pain to repair. I am lucky to have found him honestly, he'll be getting my business for life most likely.

