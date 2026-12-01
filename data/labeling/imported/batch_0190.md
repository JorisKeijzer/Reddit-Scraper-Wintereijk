# Label-batch batch_0190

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
Schrijf het resultaat naar `batch_0190.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: i31mh0, ceuikz, vtf405, 1bajno9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD i31mh0 ===
SUBREDDIT: r/weddingplanning
DATUM: 2020-08-03  SCORE: 29  REACTIES: 16
TITEL: [Full Recap] Twin Cities Backyard Wedding with Zoom Ceremony and Social Distancing 7.11.20
POST (source_id=post):
We found these full recaps super helpful while trying to plan our original wedding, and then wished there were more detailed recaps of super-small weddings (especially during the pandemic). It's hard to figure out what to do from scratch! Feel free to ask any questions! 

&#x200B;

https://preview.redd.it/9rmg0kklqte51.jpg?width=6000&format=pjpg&auto=webp&s=018bead9feb1c8521b03cb5c2408333775e7a500

**First off, some photos are** **here** [**https://imgur.com/a/Kl8Dv9p**](https://imgur.com/a/Kl8Dv9p)! The photographer was [Bradley Hanson](https://www.bradleyhanson.com/) (in Minneapolis, he’s great and would highly recommend). Bride’s father is also a photographer, so photos are marked if they are by him.

**Original Wedding Plan**

Our original plan was to get married at the [Food Building](https://www.foodbuilding.com/) in NE Minneapolis with 150ish people from around the US in June. The food building was super helpful, reasonably priced rental for the space, delicious locally made food with all the customization options. We cancelled with a general plan to do a small ceremony of sorts and a large party when it was safe to do so. 

**Cancelling**

Everyone was so supportive! We kept the same photographer for whenever we do a big party. The only lost deposit was hair, but they were flexible and let me do just one updo (instead of usual minimum) and transferred it to a new hairstylist that was available for our small event.

To let everyone know, we texted our whole guest list, since we didn’t have everyone's emails. We used the same excel spreadsheet we used for sending save the dates, split up the work, and tracked who we told as we texted. To begin, we straight-up cancelled without rescheduling so we would have time to think and decide what we wanted to do and when. Many people texted back condolences and thanked us for thinking of the safety of our guests.

**What to do now?!?**

After cancelling, we considered many different options, including: 

* waiting until 2021 (decided that was too long of an engagement, if we were ready to be married now we should - also didn’t want to have to cancel and replan another wedding given our general pessimism with Covid)
* waiting until groom’s immediate family could travel from the east coast (realized quickly they were likely not going to travel anywhere until a vaccine, and they were supportive and encouraged us to just do it!)
* eloping somewhere fun (too much uncertainty with Covid restrictions)
* hosting in an Airbnb (didn’t want to deal with $$ or WiFi unpredictability)
* having a 30 person micro-wedding (seemed irresponsible)
* hosting in a restaurant (not open)

**Actual event**

We ended up choosing to use Bride’s parent’s backyard on 7/11/2020, since it was free and they were willing! We included a Zoom stream of the ceremony for all guests. We are planning to do a big “not a wedding” when it is safe to do so - we still want to get everyone together to celebrate and are guessing that once we can, people will be excited to have a party. See below for full breakdown of in-person event. 

**Breakdown**

We didn’t keep great track of $$ with all the changes, but we’re estimating it was about $2,000-2,500 with most of that going to food/booze and our photographer. 

*Venue:* 

* Family backyard \~ free

*Music:* Used an Apple Music playlist for before ceremony/first dance, brides sister played cello before ceremony

*Food:* We prioritized food that was locally made/purchased and easy for Bride’s parents to make/finish following the ceremony. We plated everything to avoid sharing utensils \~$300ish

* Charcuterie boards for happy hour ([Alemar cheese](http://alemarcheese.com/), Hook’s 5 year cheddar, [Red Table Meats](https://www.redtablemeatco.com/) salami, random prosciutto)
* Pesto pasta (homemade pesto, pasta from [Kieran’s Kitchen](https://kieranskitchen.com/))
* Bread (from [Cafe Alma](https://www.almampls.com/cafe/) and homemade)
* Strawberry spinach salad
* Salmon (from [Surrender Salmon](https://www.surrendersalmon.com/)) cooked on Traeger
* Chocolat cake dessert (from [Patisserie 46](http://patisserie46.com/))

*Alcohol:* We got a bunch of fun local beers, natural wines at [Henry & Son’s](https://www.shophenryandson.com/), sparkling water, and lemonade. We served a batch Aperol Spritz during happy hour. \~IDK we bought a bunch of stuff expecting to keep the rest since we were running low following stay-at-home orders....

*Flowers*: We kept our local flower people and decreased our order size. [Ladyfern flowers](https://www.ladyfernflowers.com/) were fabulous to work with and provided beautiful flowers - hairpiece, bouquet, boutonnière, and one “bulk blooms” - Bride’s sister and mother made flower centerpieces. \~$300ish

*Outfits*: 

* Bride: last minute rental from Rent the Runway (following purchasing and returning about 5 blue dresses and then deciding to wear white after all), Sorel heels already purchased from Poshmark for original event, chose jewelry from already owned \~$100ish
* Groom: already owned navy suit and shirt, got new dress shoes and bow tie \~ $70ish

*Hair:* would have lost $250 deposit so did hair! No trial due to Covid. \~$250 +$40tip, Makeup DIY

*Photographer:* Kept same local photographer, Bradley Hanson \~$850 with tip for 2.5 hours

*Decor*: DIY-ed it all, Bride’s father does lots of woodworking so used materials they already had. Table linens sent by groom’s family. Made copper pipe arch that was a pain in the ass to put together but looked cool. Borrowed sister’s wedding signs from last year, got sanitizer bottles off of amazon, sanitizer from Menards.... got giant balloons from [Corner Balloon Shoppe](https://www.cornerballoonshoppe.com) as gift from groom’s family - they were a hit! 

*Officiant*: friend of bride/groom that was already on invite list

*Guests*:

* 14 (including us) in real life
   * Bride’s family (6 total)
   * Mutual friends couples (6 total)
* Zoom: 54 groups, including groom’s immediate family and all extended family 

*Registry*: We kept our registry from our original wedding on Zola - many people gave gifts and many people didn't. We didn't want a registry in the first place, so it worked out great for us :) We told people who asked us if they should give a gift to just "do whatever they want, it's a weird time!" and then let people choose for themselves.

*Ceremony*: We wrote our own ceremony and vows, with help from the internet. Then, we re-wrote our ceremony the day before since the first one didn't feel like us. Our officiant added her own stories and did a fabulous job with the ceremony.

*Order of events:* We started a little early since it gets buggy at night! We tried to break up the eating and give time for us to FaceTime Groom’s family following ceremony. 

2:30: couples photos

3:00: guests arrive + HH, took some group photos - zoom call had music playing and a slideshow of photos

4:00: ceremony and first dance streamed via Zoom

4:30-5:30: mostly chatting, parents made food, played with dogs, FaceTimed groom’s family

5:30: eating! 

7:00: cake! 

Rest of evening was some games of bags, chatting, and everyone left around 9! 

**Zoom hosting**

This is where Weddit was super helpful, especially [this post. ](https://www.reddit.com/r/weddingplanning/comments/gseqez/wedding_recap_online_zoom_wedding_turned_out/?utm_source=share&utm_medium=ios_app&utm_name=iossmf)We basically followed exactly what they did to stream our ceremony with a few changes.

* We ran a photos slideshow and a playlist before the ceremony started.
* We used a phone streaming video on a tripod, and snowball mic connected to a Mac w/external speakers for running sound.
* We had Groom's mother do a reading virtually, which was super cool! We listened on the external speakers in person and had our co-host unmute her/spotlight/switch things around during the ceremony.
* We let everyone unmute themselves after the kiss, for lots of cheers and congratulations. 
* A groomsman co-hosted for us! We didn’t do the co-hosting right (there's a setting in zoom you have to turn on), so whenever our internet got spotty it kicked us off the call and re-muted us upon entry. We didn’t know what was happening so the Groom had to run some tech support in the middle of the ceremony. Luckily it was pretty quick. We set up the computer in a slightly different spot than we had practiced in, which contributed to the internet issues. To avoid this - disconnect and reconnect wi-fi before meeting.
* We wished we had someone take screenshots of the chat box so we could see it afterwards! We took a minute before the ceremony to peak at who was there, but it was all a blur and we were anxious we may have missed sending some people the link. Friends/family said that it was fun to chat with people before/during the ceremony.
* We also wished we had a better way to say hi to everyone on the Zoom call - either use a bigger screen to see everyone, take more time to say hello to who was there, have a video of the call w/videos playing, etc.

**What worked well**

* Doing our first dance right after the pronouncement so those on Zoom could join us! 
* Having a photo slideshow on Zoom before the ceremony! 
* Having Groom's mother do a reading virtually.
* Setting up the environment for social distancing made it easy for everyone to distance outdoors naturally (with the exception of a few photos) 
* Getting giant balloons as a gift from Groom’s family and they made it feel more special and like a real party! 
* Hiring a photographer for 2.5 hours, since we had others taking photos too throughout the night
* Writing our own ceremony and running it through Zoom, despite the technical difficulties :) 

Overall, we had a great time at our small ceremony and afterwards got positive reviews from everyone at the in-person event and everyone on Zoom. People were happy to have something to celebrate, and commented on how fun it was to still go to a wedding this summer! After the event, it was so fun to see all our friends/family posting on social media watching the wedding up at their cabin, in their yard, and in their living rooms with pjs and wine.

**TL;DR**

We got married in a backyard during a global pandemic and zoomed it for everyone to join! We wish all our family could have been there, but we still had fun and will celebrate our “not a wedding” when it is safe to do so! 

*edited to fix link*

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g096p8y] (score 2, diepte 0) Thank you so much for posting this recap! It has been really hard to find info on the best way to hold a pandemic mini-wedding so this is super helpful. Did you have people wear masks at all? We’re thinking of requiring them at all times except during dinner but I feel like my family is not going to be very cooperative about it.
[g09cj6l] (score 2, diepte 1 OP) Thanks! Great question! We did not require masks, but everyone brought them with and we took a photo with them on for posterity. Most people wore masks when they went into the house to use the bathroom (we are lucky, there is a bathroom in the laundry room that can be closed off from the rest of the house with an entrance through the garage). 

Everyone we invited we had been hanging out with regularly, outdoors at 6ft without masks so we all felt comfortable going without masks during the event. We purposefully invited only close, local friends and family so we knew everyone's general social circle/activities and daily risk level.  We also did not have any high-risk people at the event (they joined via Zoom!). We definitely had the conversation about covid precautions with everyone before the event too, to make sure people were on the same page with maintaining distance and we had signs as reminders. Since it was a private yard outdoors and we had ample space for people to distance appropriately, we did not feel it was necessary to mask too. We set up chairs/tables in distanced groups of two (everyone was a couple) and most people stayed seated for the bulk of the event, which was helpful with maintaining appropriate distance. We moved chairs from the ceremony set-up into a large circle to chat at dinnertime. During the ceremony, we practiced with our officiant beforehand to maintain some distance but make sure we were all comfortable taking the risk of being slightly too close for those 30 minutes. 

While there were some moments of closer-than 6ft interacting, people were respectful of space and it worked great! I think that setting the environment to make it easy to distance (less people = easier to distance) and holding clear expectations is key. Ultimately you should do whatever will make you feel the most comfortable - it's your day!
[g09dut0] (score 1, diepte 0) So beautiful I pray for a blessed union for your and your spouse
[g09mbk0] (score 1, diepte 0) Thank you for posting this! It's very similar to some of what we are doing this weekend for my daughter's Friday night toasts/dinner and Saturday remote location wedding. If you have the time to elaborate, I have some questions :)

For the setup with the Mac, I'm confused about why there was both a mic and external speaker connected? Were you using the mic during the ceremony and then later you switched to using the speakers to play music for the first dance? And was the music via speakers just for those present to hear, or could the Zoom people also hear that somehow?

I'd also really like to know how you did the slideshow and music through Zoom prior to the ceremony starting. We are doing a Zoom session for the Friday night toasts, and were planning on just putting up an engagement photo while people wait, but it would be nice to also have some background music.
[g09rmg8] (score 1, diepte 1 OP) I can definitely try to answer! I hope this makes sense - feel free to ask more questions if you need to!

1) We had the mic for better quality audio of the streaming portion of the ceremony (if you check out the other reddit post I linked, they have a great explanation of how-to set it up). We used the external speakers to amplify the reading the Groom's mother did, and have our co-host play music for before ceremony + first dance! We also used the speakers later to play music off the computer for those in person (post Zoom call).

2) Before/during the ceremony our co-host played music through his computer (again, we could hear the music in person too because we had external speakers on our end) for those on the Zoom call. This is also how we did the first dance. There's a Zoom setting for "play computer audio" - this is how you can play music off your computer and everyone on the call can hear the music in the same way they would hear a person talking on the call. He just played the music with a streaming service. Having a co-host was super helpful to run the Zoom call! 

3) The co-host muted the mic while playing music and then muted himself and un-muted the mic for the ceremony.
[g09tarv] (score 1, diepte 2) Thank you! That was very helpful!
[g0af4u1] (score 1, diepte 2) Also, sorry I didn't click that link before asking for more details. I missed that!
[g0agatd] (score 1, diepte 3 OP) No problem!! I’m glad you got it all figured out!
[g09o38q] (score 1, diepte 0) I'm also in the Twin Cities, doing a backyard something-or-other (no ceremony, just signing the paperwork around family and close friends). Can you post details on those side tables? Cost/construction, or maybe if I can rent them in September?
[g09s8nc] (score 1, diepte 1 OP) I love the "backyard something or other"! 

My dad made the side tables using random planks of cedar he has been hoarding in his garage for years, then attached hairpin legs ordered from somewhere in Wisconsin. He sanded and used a polyurethane oil (I think) to coat the top. I don't have an exact price on them, since the most expensive part (the wood) was just lying around... Send me a DM about renting and I'm sure we can figure something out!
[g09zxbe] (score 1, diepte 0) The schedule is helpful! We are doing a back yard Twin Cities wedding in a few weeks and the mosquitoes mean business at dusk!
[g0c5ctn] (score 1, diepte 1 OP) I'm glad! We waffled a lot on the schedule for everything, but this ended up working well!
[g0aj5hv] (score 1, diepte 0) Thank you for posting! Its great to have an idea. 

Question, you posted what worked well. Are there things that worked...not so well?
[g0c8864] (score 1, diepte 1 OP) Hahaha, great question! We definitely would have worked on some better tech with the Zoom call (aka figure out actual co-hosting so we weren't getting booted off during the call and re-muted etc). We put the balloons out too early so some of them popped :/ We also would have mentally planned to do photos/group photos - we asked to do couples photos but didn't even consider doing any groups so it was a sort of awkward thing and we missed the beginning of the hanging out with guests before the ceremony. 

Honestly, overall we were super happy with all of it and the things that didn't work as well weren't a big deal. While we still would have rather had the regular wedding with dancing/reception and all the events leading up to it, we were pleasantly surprised by how much it felt like a "real wedding" and had a great time! We are also so happy that we just did it and don't have to feel the looming weight of planning with so many unknowns.
[g32vz5i] (score 1, diepte 0) Thank you! We just postponed our planned 11/13 wedding yesterday (huge relief), and are now going to have my parents (my dad is officiating), brothers, and a local couple over for a backyard mini-ceremony. The schedule especially is helpful!

Did you have reliable WiFi to start with or did you end up having to make adjustments to the router location/boost it somehow? We've historically had issues with WiFi in the yard too far from the house, so I don't know if I want to commit to a Zoom, but everyone I've told so far has asked about it.
[g35k8kw] (score 1, diepte 1 OP) Congrats! My parents have always had decent WiFi, but slow speeds so they used it as an excuse to get faster internet! We did find a “good” spot in the yard and set-up around there. The Zoom was well worth the work to figure it out - it gave everyone something to look forward too and it was fun to talk about viewing set-ups and get congratulations from friends/family in the weeks after the wedding.

=== THREAD ceuikz ===
SUBREDDIT: r/rheumatoid
DATUM: 2019-07-18  SCORE: 3  REACTIES: 16
TITEL: Grounding blanket for inflammation?
POST (source_id=post):
Hey everyone, my parents keep telling me about the wonders of their grounding blanket and insist I get one. Has anyone used one before? I feel like it’s just some David Avocado copper bracelet BS. If anyone had had success please let me know. Thanks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eu5096h] (score 13, diepte 0) Yeah, I don't see a grounding blanket doing jack shit, but I don't know if it's worth the argument. I have this family member who swears by they're $20k magic water machine, says it'll cure me and it cured my grandparents (you know, *before* the cancer killed them). I just drink the damn water when I visit, tell them how delicious it is, then ask about their cows. I don't have the energy to argue with crazy, if they want to believe in magic that's not my business.
[eu5d6mq] (score 8, diepte 2) I think "grounding blanket" is a term unfamiliar to a lot of people. You're talking about a blanket with a conductive pathway to the ground, "grounding" in the electrical sense, right? I cannot imagine any reason that would help with RA. I think you're right to compare it to the copper bracelet stuff.
[eu52dz9] (score 6, diepte 0) A weighted blanket? I mean they're nice and help with anxiety and sleep, but that's the extent of it.
[eu5j6yw] (score 3, diepte 2) Ions? Yeah, I vote hipster nonsense on that.
[eu5dsxz] (score 3, diepte 0) Snake oil.
[eu59xpz] (score 2, diepte 1 OP) Haha yeah I just kind of shrug it off and say “oh yeah”
[eu52z35] (score 1, diepte 0) Anything adding weight to my legs would be horrible for myself. I cant even do tucked in sheets.
[eu5a14t] (score 1, diepte 1 OP) I don’t think grounding blankets are super heavy, they’re different from a weighted blanket.
[eu5oh7g] (score 1, diepte 2) Oh Im mistaken. I guess I dont know what they are.
[eu57h9o] (score 1, diepte 0) A weighted blanket? I have this hunch too. I have fibro as well as RA and heavy blankets are soothing. I've been wanting to get one for a while now but have been waiting to have the money for it. I don't know if it will have any measurable scientific effect, but I sleep better under heavier blankets, so that's enough for me. When my knees get inflamed a compression brace feels good, so I would think the blanket would be the same. 

If/when I get one I will post my impressions. If you or anyone else gets or has one, please share your thoughts.
[eu57zqu] (score 1, diepte 1) i have one. it does feel really nice but id never use it when my inflammation is bad. even lightly touching my joints then causes me a lot of pain. using it didn't really effect anything health wise, mental or physical. i just like really heavy blankets.
[omdupvf] (score 1, diepte 2) I think often it under you, not on top
[eu5es8y] (score 1, diepte 0) I’m guessing you are referring to the grounding items that run a tiny cord out of a window into the ground? If so, my dad had the mat and the bottom sheet. I have RA, and neither helped me, but I will say I absolutely loved them. I would use the mat when I would visit, and I swear that mat would warm up my feet and make them feel really good! It doesn’t hurt to try!
[eu59zrk] (score 0, diepte 1 OP) No a grounding blanket is what I’m talking about.
[eu5a67q] (score 0, diepte 1 OP) I’m asking about a grounding blanket, which is different than a weighted blanket. It plugs into the wall and has ion or something. 

I do also find a heavy duvet soothing, but not necessarily for RA.
[eu5a8iu] (score -1, diepte 2 OP) A grounding blanket is different.
[eu5affc] (score -2, diepte 3) im literally talking about a weighted blanket i purchased that weighs 15lbs but go off i guess

=== THREAD vtf405 ===
SUBREDDIT: r/arbeitsleben
DATUM: 2022-07-07  SCORE: 18  REACTIES: 65
TITEL: Füße schonen im Handwerk?
POST (source_id=post):
ich habe auf der arbeit das problem dass meine füße sehr wehtun. 
mir wurde heute gesagt dass die vorgesetzten es nicht gerne sehen wenn man seine füße schohnt und deswegen wollt ich mal fragen ob ihr tipps oder methoden habt wie eure füße weniger oder gar nicht wehtun.
mich persönlich beeinträchtigen die schmerzen sehr bei der arbeit und der konzentration.
möchte mich auch nicht schlecht fühlen müssen weil ich meinen körper nicht zerstören möchte.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[if6tgrv] (score 65, diepte 0) > ich habe auf der arbeit das problem dass meine füße sehr wehtun.

Ab zum Arzt und anschauen lassen. Eher früher als später, da gibt es ein paar unschöne Sachen die gerne mal chronisch werden.
[if6tji6] (score 21, diepte 0) Vernuenftige Schuhe sind das A und O.

Wie muss man das verstehen, der Chef sieht es nicht gerne, wenn man sich um seine eigene Gesundheit kuemmert??
[if6yqw9] (score 21, diepte 2) Keine Deichmann Schuhe. Ein ordentliches Schuhgeschaeft, evt eins welches bisschen spezialisiert ist auf solche Schuhe.

Scheiss auf deinen Chef. Es ist DEINE Gesundheit
[if6u55x] (score 14, diepte 2) Einlagen können helfen, auch allgemein um die "schweren" Füße etwas zu entlasten.

Schadet auf jeden Fall nicht :)
[if6ybn0] (score 14, diepte 0) >mir wurde heute gesagt dass die vorgesetzten es nicht gerne sehen wenn man seine füße schohnt

bitte was?! was für scheiß vorgesetzte sind das denn bitte? bleibt dann wohl nur eine Lösung: Ofter krankscjreiben lassen um die Füße zu schonen. Wenn das die Vorgesetzten wollen bittesehr.
[if6xp4g] (score 13, diepte 1) Naja, Alteingesessene sehen es nicht mal gerne, wenn man seine Arbeit kurz im Sitzen erledigt. Im Einzelhandel durfte ich nicht sitzen, weil das dem Kunden gegenüber "faul" wirkt. Ich habe es trotzdem mal gemacht und die ersten alten Säcke an Kunden, die das gesehen haben, schauten verstört.
[if6tq0t] (score 11, diepte 1 OP) gibt es kriterien auf die man achten sollte?
was definiert vernüntige schuhe?

ja, im handwerk ist es bei vielen (älteren) leuten sehr verpöhnt wenn man kurz die last von den füßen nimmt. dabei ist es auch egal ob ich währenddessen trotzdem arbeite.
[if7diyk] (score 9, diepte 2) Hatte ich auch 

Lieber 2h in einer unpraktischen Position arbeiten welche nach der Arbeit zu 3 Tagen Rückenschmerzen führt als einfach mal zugeben daß man sitzend deutlich gesünder und effektiver arbeiten kann
[if76ny5] (score 8, diepte 0) Hatte auch Fußschmerzen im Einzelhandel.
Jeden Tag im Schnitt 12 KM zurückgelegt, schwer gehoben und auf dem Boden oder in der Hocker gearbeitet.

Plattfuss links. Habe dann tolle Einlagen bekommen, die haben aber nur eine leichte Besserung gebracht. 

Was ich noch weiß ist, das man auf keinen Fall 20€ Schuhe von Deichmann nehmen sollte.

Die Schmerzen bin ich aber nie wirklich los geworden.

Durch die Schonungshalterung über Jahre gab es noch eine Fehlstellung der Wirbelsäule gratis dazu, natürlich einhergehend mit Rückenschmerzen und einer angeschlagenen Lendenwirbelsäule.

Die Lösung war eine, die du vielleicht nicht gerne hörst:

Ich habe den Job gewechselt. Arbeite jetzt in der IT.

Mein Rücken ist irreparabel beschädigt. Das merke ich aber nur, wenn ich über mehrerer Tage körperlich schwer arbeite.

Ich habe schon Angst vor dem Alter. 

Mehr kann ich nicht anbieten :(
[if7lvvv] (score 6, diepte 4) Geh mal von ca 60-90€ aus, für Sicherheitsschuhe nach DIN-Norm, je nachdem was für ein Handwerk du ausübst gibts da verschiedene Klassen. 
Hatte das Problem in meiner Lehre auch, den ganzen Tag stehen, 9-12h, war beim Orthopäden, der mir Netterweise geholfen hat, die dürfen aber (offiziell) keine Einlagen für Sicherheitsschuhe machen...
Edit: mir grade noch eingefallen, schau mal bei Uvex, sind zwar -relativ- hochpreisig aber damit waren eigentlich alle Kollegen immer sehr zufrieden :)
[if7tepq] (score 6, diepte 2) Dann nochmal gut überlegen ob du da wirklich arbeiten willst
[if7xez2] (score 6, diepte 0) Direkt mal den Arbeitgeber wechseln imo. Allerdings wirst du im Handwerk häufig auf diese Einstellung treffen.
[if7uea9] (score 5, diepte 2) Informiere dich welche Anforderungen die Schuhe erfüllen müssen, ist von Gewerk zu Gewerk verschieden, schildere deinem Chef das Problem und kläre mit ihm was er bereit ist für Schicherheitsschuhe zu zahlen ( er kann die Kosten teilweise absetzen) und dann zählt das Gewicht und dein individuelles Empfinden. Teurer ist nicht gleich besser. Anprobieren und nicht online bestellen ist die Devise. Sollten die Schuhe über dem Limit deines Chefs liegen zahl den Differenzbetrag und gut ist, es sind deine Füße.
[if6vf57] (score 5, diepte 0) >mir wurde heute gesagt dass die vorgesetzten es nicht gerne sehen wenn man seine füße schohnt 

Sorry, aber diese Aussage glaube ich so losgelöst schlichtweg nicht.

Die Vorgesetzten sehen es vermutlich nicht gerne, wenn man keine Sicherheitsschuhe trägt. Aber von welcher "verbotenen Schonung" redest Du da? Barfuß laufen?
[if7k6ac] (score 5, diepte 1 OP) würd ich auch sagen aber so einfach ist es leider nicht, ich bin noch in probezeit
[if6vqn5] (score 4, diepte 2) Du wirst wahrscheinlich Sicherheitsdchuhe tragen müssen...
Du musst definitiv passendes Schuhwerk finden. Ich kann z.B. nicht aus dem Katalog bestellen, ich muss sie vor Ort anprobieren. Geld sollte dabei "keine" Rolle spielen.
In den 20€ Latschen kann ich auch keinen Tag überstehen.
[if82tqh] (score 4, diepte 4) Rechtlich nicht, hält viele Betriebe nicht davon ab so zu tun als ob
[if731ta] (score 4, diepte 0) Joar kenn ich zwar nicht Handwerk aber müssen trotzdem Arbeitsschuhe tragen, manche Unternehmen kaufen halt solche 40€ Dinger und die müssen reichen Einlegesohlen ja kann man probieren, aber bringen nicht wirklich viel Meiner Meinung nach.

Ich bin halt ein Fan von Atlas Schuhe, die sind halt extrem bequeme aber auch manchmal seht teuer (gut ich muss die nicht selber zahlen) ansonsten geh einfach mal in einen Shop über Arbeitsklamotten die sollten paar Schuhe da haben, die teuren Schuhe von Atlas haben so eine Mittelfußstütze ist anfangs sehr seltsam, aber nach paar Stunden unglaublich bequeme. 

Aber frag woher nach wie es bei deinen AG geregelt ist, manchmal kann man sich auch die Wunschschuhe bestellen lassen, oder der AG zahlt ein Teil dazu.
[if7l0iz] (score 4, diepte 1 OP) ehrlich gesagt spiel ich während der arbeit SEHR viel mit dem gedanken in die IT branche zu wechseln.
aber weder weiß ich ob ich dazu tauge, noch wie ich es angehen soll oder ich weiter darauf setzen soll dass ich mal im konstruktionsbüro lande. 
ist eben auch ein schwerer schritt
[if8anj7] (score 4, diepte 0) Junge, ich hasse den Kapitalismus für solche "Wünsche von Vorgesetzten" ... nicht, dass ich eine bessere Lösung hätte, aber sowas ist doch grausam.
[if6tl65] (score 3, diepte 1 OP) ich hab tatsächlich schon probleme mit senkfüßen bekommen, da ich die falschen schuhe getragen hab. 
aber diesmal sind es einfach sehr schwere füße wie man so schön sagt. 
danke für den ratschlag.
[if81sc9] (score 3, diepte 4) https://elten-store.de/elten-sicherheitshalbschuh-sensation-xxt-low-esd-s2/

108 kosten die (s2), sind aber locker die bequemsten die ich je hatte. Gibt die auch als Stiefel und in s3. Bin extrem zufrieden darin.
[if7nm6n] (score 3, diepte 3) Müsst ihr die Schuhe selber bezahlen?
[if8qbwt] (score 3, diepte 4) Vom Arbeitgeber bekommt man ja meist nur die normalen günstigen Schuhe. Wenn man das was spezielles braucht muss man meist selbst zahlen.
[if8q4f5] (score 3, diepte 2) Geh in ein Fachgeschäft und lass dir richtige Sicherheitsschuhe für dich zeigen. Gibt richtig gute die wie normale Schuhe sitzen. Die musst du aber meist selber zahlen bzw bekommst höchstens einen Zuschuss von deinem Arbeitgeber.
[if7hkh5] (score 3, diepte 0) Schmerzen? ab zum Arzt und krankschreiben lassen. bis die Schmerzen weggehen

bei Bedarf wiederholen. Wenn dein Chef fragt, ob deine andauernde Krankheit was mit der Arbeit zu tun hast, sagst du es ihm.

dann wird er merken, dass kurz Füße schonen weniger Geld kostet als ständig kranke Mitarbeiter
[if7yq7a] (score 3, diepte 0) Ich habe auch Senk Spreiz Füße. Einlagen sind ganz ok. Ich habe mir mal welche beim Orthopäden machen lassen.  Was du allerdings auch mal machen kannst, ist deine Fußmuskulatur zu stärken. Da gibt es sicherlich YouTube Clips.  
Was ich persönlich mache, ist dass ich kurze Waldstrecken (ca. 5km) 2-3 pro Woche mit Barfußschuhen jogge. Man läuft in den Dingern ganz anders und beansprucht ganz andere Muskeln in den Füßen. Ich kann mir vorstellen, dass du so auch deine Schmerzen in den Arbeitsschuhen in den Griff kriegst.  
Nichtsdestotrotz solltest du nach orthopädisch für dich sinnvollen, aber dennoch bequemen und sicheren Schuhen schauen.  
Schau dir doch mal die anderen Leute an wenn sie zum Dienst erscheinen in normalen Schuhen und sprich die an, die am ehesten dein Problem haben. Die können dir sicher Arbeitsschuhe empfehlen.
[if8i5uu] (score 3, diepte 0) Bei mir auf Arbeit verkaufen wir Elten Sicherheitsschuhe. Kann ich wärmstens empfehlen.
Trage diese selber seit 2 Jahren und habe keinerlei Probleme mehr. Sogar wandern machen die Dinger mit :D
[if6uaxo] (score 2, diepte 3 OP) alles klärchen, danke :)
[if7k17r] (score 2, diepte 3 OP) weißt du mit was für einem preis ich ungefähr rechnen muss?
[if7o23a] (score 2, diepte 4) Die letzten haben 80€ gekostet.

S3 Halbschuh von Puma. Haben jetzt 1 Jahr gehalten. Zum Herbst hin brauche ich neue und würde schauen, das ich die gleichen bekomme
[if8ck0i] (score 2, diepte 6) Sag ich ja, das muss jeder für sich raus finden ...
[ifbo61q] (score 2, diepte 2) Ich war mal eine Zeit bei der Bundeswehr, wo die körperliche Belastung für einen Büro-Körper wie mich sehr hoch war. Gab auch schnell fußprobleme, dann Knieprobleme und am Ende noch hüftprobleme.  
Ich habe jetzt Einlagen und die sind Gold wert. 
Kann wieder beschwerdefrei Sport treiben.
[ifbr572] (score 2, diepte 3 OP) saugeil. herkömmliche einlagen oder medizinisch?
[ifbrz9z] (score 2, diepte 4) Medizinische. Wurden im Sanitätshaus bei mir gemacht. Mit nem Rezept vom Arzt oder Orthopäden zahlt das die Krankenkasse. Die spendiert 2 paar pro Jahr. Habe bei meinem 20€ drauf gezahlt weil ich welche haben wollte die für Sport besser geeignet sind.
[ifbu9tj] (score 2, diepte 5 OP) ich hab auch mal welche vom sanitätshaus gehabt aber die haben dafür so lange gebraucht dass mein fuß schon wieder eine andere form hatte xD
[ifbwphm] (score 2, diepte 6) Schade. Bei mir hat’s eine Woche gedauert.
[if7q5f2] (score 2, diepte 3) Bei deichmann gibt es auch definitiv keine Sicherheitsschuhe, die dem benötigten Standard entsprechen. Die billigen Modelle werden vom AG gestellt, aber alles darüber muss man sich selbst bei Arbeitsschuhhändlern raussuchen
[if6xcy2] (score 2, diepte 2) Informier dich aber vorher und gehe zu dem richtigen. Ich hab die Erfahrung gemacht das man vom planlosen Ortho. zum genauso planlosen Sanitätshaus geschickt wird.

Der eine sagt brauchst Einlagen, der andere sagt mach ich dir. Aber wenn du sagst die müssen in die Arbeitsschuhe und nicht in Privatschuhe rein schauen sie dich wie ne Kuh an.
[if8hjzu] (score 2, diepte 1 OP) ist was das angeht tatsächlich der beste betrieb den ich bisher gefunden hab, dort zu gehen ist leider erst mal keine option für mich.
da sind denk ich fast alle arbeitgeber so
[if8gtmb] (score 2, diepte 1 OP) endlich jemand der es direkt raushaut.
[if8g8su] (score 2, diepte 0) Wenn es um Sicherheitsschuhe geht kann ich die Marke Baak empfehlen. Sehr weich und bequem. Die sind auch gut FALLS man Einlagen braucht. Also wenn ein Arzt diese verschreibt.
[ifb0p9g] (score 2, diepte 0) Hochwertige Schuhe kaufen. 
Uvex macht da echt gute. Kosten halt … ich Kauf die selber und setze sie auf die Steuer.
[ifbjfnw] (score 2, diepte 0) - Geh zum Orthopäden und lass deine Füße anschauen. Ggf. Brauchst du Einlagen. 
- Die richtigen Schuhe sind grundsätzlich sehr wichtig. Lass dich da ausgiebig beraten und ggf. Schuhe zum testen zu schicken. Da du den ganzen tag auf den beinen bist solltest du da wirklich nicht zu bescheiden sein. 

Gute Schuhe gibt es z.b. von (bereits mehrfach genannt) elten, Atlas oder Steiz. Die schuhe von Elten sehen meistens ganz "modisch" aus, atlas und Steiz sind da oft eher team "praktisch", qualitativ tun sich da aber alle an sich nicht viel. 

Da du deine Füße zum Arbeiten brauchst, ist es auch im Interesse deines AG, da mehr Aufwand zu betreiben. Und für die Kosten muss er (mWn) aufkommen, so lange es sich dabei um PSA handelt. Scheuern und Drücken sollte es da echt nicht geben, auch nicht wenn du die Schuhe schon länger trägst. Regelmäßiges wechseln der Schuhe ist auch wichtig!

Gute Besserung Dir!
[if8blde] (score 1, diepte 3) Ja. Schau mal nach Gelsohlen, die sind zwar relativ dick, aber sie verteilen den Druck perfekt.
[if81l85] (score 1, diepte 5) Funny, hab meine Pumas nach nach einer Woche zurück gegeben, waren die schlimmsten Schuhe die ich je hatte. Hab mir wieder die, die ich davor hatte bestellen lassen.

Die sind mega! Hab einen sehr breiten Fuß und bin Recht groß und schwer, meine Füße sind glücklich darin lol

https://elten-store.de/elten-sicherheitshalbschuh-sensation-xxt-low-esd-s2/
[if832s8] (score 1, diepte 5) Hab Engelbert S1, die halten sich ganz gut auch trotz hoher Mengen an ätzende Chemikalien
[ifoxmrb] (score 1, diepte 5) wir nannten die immer Nazi Botten \^\^  
"Waldemar du bestellst mir aber jezz nich die Nazi Botten gell?" XD
[if81lqu] (score 1, diepte 2) Ach, du bist auch Arzt? Na dann weißt du ja auch was man dagegen machen kann!
[if6u0fd] (score 1, diepte 0) \- Gesundheitlich checken ob du evtl Einlagen oder ähnliches benötigst.

\- Bessere Schuhe als das billig Modell das man idR vom Arbeitgeber erhält. Nur Achtung sie müssen trotzdem die Regeln der Genossenschaft erfüllen. Beim Thema Einlagen (oder sonstiger Veränderung am Schuh) aber vorsichtig sein ob der Schuh dann immer noch von der Genossenschaft akzeptiert wird.
[if6u81c] (score 1, diepte 1 OP) also am besten mal zum Orthopäden gehen?

alles klärchen, ich schau mal was sich da abklären lässt, vielen dank
[if7kik1] (score 1, diepte 3 OP) ja die kuhblicke kenn ich bereits xD
[if7kdhc] (score 1, diepte 3 OP) und du hast auch recht
[if7kcd8] (score 1, diepte 2 OP) du hast recht
[if947lp] (score 1, diepte 2) Im Einzelhandel sitzen..wie soll das denn gehen..außer an der Kasse. Oder meinst du eher so, wenn der Kunde was will, kann er ja zu mir kommen..gute Arbeitseinstellung.
[if9bwtx] (score 1, diepte 3) Ich musste im Verkaufsraum Ware einbuchen, heißt, ich war hinter dem PC, aber für Kunden ansprechbar. Bin also nicht ständig durch die Gegend gelaufen um jeden einzelnen Kunden anzusprechen. Ich musste vor dem PC stehen und durfte nicht sitzen, selbst wenn es nur 10 Minuten wären
[ifbmf3f] (score 1, diepte 5) Sag mal, willst du unbedingt für einen Ausbeuterbetrieb simpen? "Wie willst du davor sitzen?" - Naja, ich habe doch geschrieben, dass ich es schon mal gemacht habe und das funktionierte. Habe einen hohen Hocker genommen, der mal für die Kasse angeschafft, aber nicht benutzt werden durfte. Ja, den ganzen Tag sitzen ist ungesund, genauso wie den ganzen Tag auf den Füßen zu stehen. Mir ging es nur darum, mal die Füße auszuruhen und nicht den ganzen Tag zu stehen. Und "aus der Sicht des Kunden" zu betrachten, ist absoluter Blödsinn. Wenn sich ein Kunde von solch einem Anblick gestört fühlt, dann liegt das Problem in dessen Empathielosigkeit oder komplett gestörten Weltbild. Es sollte doch mal erlaubt sein, seine Füße auszuruhen?
[if7ihdv] (score 1, diepte 1) Atlas-Schuhe sind doch 40€ Dinger, wenn der AG sie kauft. In Katalog von meinem Ausbildungsbetrieb haben die StandardSchuhe von Atlas jedenfalls weniger als einen Fuffi gekostet.
[if7m4ns] (score 1, diepte 2) Klar haben die auch günstige Schuhe. Kommt aber sehr auf den AG drauf an, meiner kauft diese für ~ 140€ die sind bei uns halt Standart. Jeder AG sieht sowas anderes.
[if7s7z7] (score 1, diepte 3) Wenn man den ganzen Tag darin verbringt, lohnt es sich langfristig für den AG ja auch, ein paar Scheine für bessere Schuhe dazuzulegen. Ich hab die günstigen Treter bekommen, aber ich trage die auch nur alle paar Monate für eine Woche  und zwischendurch zum heimwerken.
[if75a7o] (score 1, diepte 0) Ich hab beidseitig Fersensporn und Einlagen bewirken da Wunder
[if7qqyo] (score 1, diepte 0) Ggf über Einlagen nachgedacht die auch in Arbeitssicherheitsschuhen verwendet werden dürfen? Da kann man sicher einen Orthopäden mit Tätigkeitsbereich Arbeitsschutz fragen. 


Ich persönlich habe von Haix ein paar Stiefel, mit denen komme ich persönlich Recht gut zurecht [hiervon der Vorgänger ](https://www.haix.de/haix-protector-pro-2.0).
[if89vnl] (score 1, diepte 0) Mir haben Einlagen sehr geholfen. Diese Einlagen können über ein Rezept über die Rentenkasse bzw. wenn du erst weniger als fünf Jahre berufstätig bist über die Agentur für Arbeit erstattet werden.
[ifc31do] (score 1, diepte 1 OP) vielen dank für diese sehr ausführliche antwort!
[if9k40k] (score -1, diepte 4) Ich vermute, der PC steht im Verkaufsraum auf einem Möbel das sicher nicht zum davor sitzen gemacht ist ( Höhe)…wie willst du davor sitzen? 
Du musst das einfach mal aus der Sicht eines Kunden betrachten.. Der Beruf des Einzelhändlers ist ein gehender/ stehender Beruf..was übrigens deutlich gesünder ist als ein Bürojob bei dem du den ganzen Tag sitzt. Achte auf vernünftige Schuhe..zum Glück sind Sneaker gerade total angesagt.

=== THREAD 1bajno9 ===
SUBREDDIT: r/nursing
DATUM: 2024-03-09  SCORE: 75  REACTIES: 54
TITEL: Drawing blood from diabetic feet
POST (source_id=post):
A nurse I was working with yesterday was drawing labs off of a diabetic’s foot. I told him to stop, but he said it wasn’t a big deal. I have always heard not to do this, and was wondering what everyone else’s opinion was.

Also, is it because of greater risk for infection? Risk of not feeling pain due to neuropathy? Some kind of risk due to the potential for vessels to be damaged from diabetes? Or something else?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ku2tyk9] (score 256, diepte 0) prone to infection and often have vascular issues.  If they're under control, it's probably ok, but not ideal...

A hematoma there can cause skin necrosis in those patients.  That can lead to an amputation in some situations.
[ku2vhc4] (score 156, diepte 0) Does your facility allow nurses to make that call? Our ED doesn't. The doctor (attending) has to clear it for anyone not just diabetic folks 




Seems like a huge risk to the patient but there isn't much context. If the nurse is just calmly drawing blood work I'm sure there's time to call phlebotomy, IV team, another nurse that can do ultrasound guided placement, or provider to place a line before sticking a diabetic foot. Yikes.
[ku3417w] (score 68, diepte 1) I had an IVDU patient with absolutely no arm veins but had pristine feet with huge veins so we used those to get a line. The doc told her if she ever wants us to save her life in an emergency don't start injecting in her feet cause that's all she has left 🫠
[ku3370s] (score 47, diepte 0) Never pulled blood off a foot in 14 yrs.  You do need an order.
[ku2wiwc] (score 45, diepte 0) I was always told you need MD order to blood draw or IV access diabetic foot
[ku364wz] (score 36, diepte 0) Only with a physician’s order everywhere I’ve worked, minus pediatrics.
[ku3lkfc] (score 30, diepte 1) Billing code 69420 - Diabetes Visit - "Fucked fucked" severity 




Has a nice ring to it.
[ku4pqe5] (score 24, diepte 2) It does not.  I worked in psych before medical and not a single one of the patients we cared for over the 9 years I was there ever had blood drawn from a foot.  That’s emergency mode only, and I can’t speak for your hospital, but mine requires an order for any blood draw site other than the arms.
[ku2wo61] (score 23, diepte 1 OP) She had a few episodes of emesis so they were drawing labs, but nothing emergent. 

We work in psych if that provides any more context as to why this occurred, ha.
[ku3j6pn] (score 16, diepte 0) You can get blood from the saphenous vein or those interdigital veins sometimes 

If their diabetes isn't fucked fucked,  normal A1C, no pvd then its probably OK and won't fuck them too bad.
[ku4viul] (score 14, diepte 1) I’m IV team and we don’t even touch a foot without an explicit order. Between ultrasound, boobs, and shoulders there’s hardly ever a necessity to stick a foot anyways
[ku4ci5g] (score 14, diepte 0) Got not one, but two! pretty 20s in a diabetic's foot once.

A family thought grandpa was getting great sleep in the backseat during a long drive. When they couldn't wake him, they exited the highway by our hospital.  They dragged him through the door like Weekend at Bernies. Glucose was something outrageous like 19. That diabetic foot prohibition was waived immediately.  

Routine lab draw? Oh, hell no!
[ku3f628] (score 11, diepte 0) I’ve literally only had 1 patient with a foot IV in my 10+ years in nursing. Everywhere I’ve worked, diabetic pt or not, we’ve needed an MD order and the IV had to be taken out within 24 hours
[ku33jrq] (score 9, diepte 1) We're definitely not allowed to do that where I work. I've seen it done as a last resort but not just allowed to at all
[ku3a39m] (score 8, diepte 1) Same MD clears it.
[ku4ydit] (score 8, diepte 1) I worked with a lot of multi traumas in a level 1 facility. We did foot IVs all the time in people with broken or degloved upper extremities.
[ku3h34e] (score 8, diepte 0) I wouldnt ever touch feet even off a non diabetic without consulting a doctor first
[ku3fq83] (score 7, diepte 1) The Attending would be on the floor 24/7 if that was the case in peds. The foot is frequently is used in babies/toddlers. Obviously not the case in the OP or your case but in peds we use feet all the time.
[ku4d5cb] (score 7, diepte 1) I drew off feet once when I needed blood cultures on a patient with two broken arms casted from the fingers to the pits.
[ku3jb6s] (score 7, diepte 0) IVs, sure, but most people that come to my unit are needing access urgently, but blood draws from a foot need an MD order here
[ku70iu7] (score 6, diepte 2) Especially just for labs..

No physician is going to okay drawing blood on the foot of a diabetic. I guarantee they would rather do an arterial draw than go to the foot lol wtf.
[ku48lmc] (score 6, diepte 1) That varies, at my facility we don't need an order but we're expected to weigh the risk/benefit. It would require a fairly unique set of circumstances to convince me drawing blood from a diabetic person's foot was a good idea, if I had decided it was worth the risk of the poke I would definitely just start an IV to maximize potential benefit from the needle stick.
[ku4k3ox] (score 6, diepte 1) In peds we always be goin for them juicy saphs
[ku3n6tc] (score 6, diepte 1) Not always.  Diabetes alone doesn't equate to trash vasculature and periphery, it's poorly controlled diabetes that does. If they were admitted for non diabetic reasons with palpable pulses,  good cap refill, pulses found on doppler, etc you can probably do it without fucking them up. It's not first choice but it us viable
[ku3jgkg] (score 6, diepte 0) Last resort only- only if central access failed and pt comfort care only
[ku3gfgw] (score 5, diepte 1) Same with mine, for all patients.
[ku3r2nu] (score 5, diepte 0) I've gotten a 20 gauge in a foot twice, but those were during rapid responses, the patients' hospitalists were at the bedside, and they were both IVDAs who had ripped out midlines. They both ended up in ICU. We need an order for any access in feet, and you bet your boots I charted those verbal orders to CYA.
[ku4krw0] (score 4, diepte 1) Thank you for the chuckle.
[ku53uck] (score 4, diepte 0) New nightmare unlocked. My feet are super ticklish, and I am the type of diabetic to throw a huge mepilex on my foot for even the simplest pulled-a-callus-on-my-heel-too-far cuts. 

Lemme go add “don’t you dare touch my insulin pump or use my feet for any access unless I am dying” across my chest.
[ku4605u] (score 3, diepte 0) I’ve never needed an order. I’ve been able to avoid ever poking the foot of a diabetic pt, but have done it a handful of times when we needed access bad. Should he have done it? Definitely not. But if he’s in the middle of drawing blood already, him drawing one or two more tubes isn’t doing to make the situation worse than it already is. I wouldn’t have told him to stop at that point. Might as well get the labs while you can, since I’m assuming they were not an easy stick.
[ku3l6a9] (score 2, diepte 0) The only foot draw I’ve ever done was off a lady nearing 100 who was so contracted at the wrists and elbows that I could not physically look for a vein. And even still the MD had to come check it out.
[ku3strp] (score 2, diepte 0) We always needed an order to stick anything in anyone's feet.
[ku4y4fq] (score 2, diepte 0) Not ideal, but if that’s the only place you can find a vein then you take what you can get.
[ku53v7b] (score 2, diepte 0) Drawing blood from feet required a Dr order in my last workplace. Diabetic or not.
[ku54m6k] (score 2, diepte 0) When I worked on the floor, floor nurses were only allowed to start IVs on arms. Anything else had to be done by a doctor or vascular access RN.
[ku5qlaj] (score 2, diepte 0) Never ideal but if there’s no other options….
[ku5qm7i] (score 2, diepte 0) It’s a big deal
[ku5yism] (score 2, diepte 0) Depending on what labs you need, I’d rather get an IO than an IV in the foot
[ku675hb] (score 2, diepte 0) Pretty regular occurrence in a trauma center er. Lots of nursing home residents transferred in so we can preside over the demise, vasculopaths, sickle cell crises, teeny tinies. Of course, with residents underfoot continuously there’s no problem in getting a sign off if the receiving unit demands it, and if we choose not to do it, some resident gets to do jugular, subclavian or femoral access. There’s always a solution, just an issue of who’s going to be inconvenienced or blessed, by the opportunity.
[ku6e0ew] (score 2, diepte 0) In my hospital you need a doctors order to use feet for blood draw for this reason.
[ku78o5y] (score 2, diepte 0) The older i get the more I see that no one wants to be corrected and that management doesn’t want to bothered with problems even if their fixes are easy. I just tend to my own patients whose feet will not be poked by anyone unless the need is dire.
[ku7jagj] (score 2, diepte 1 OP) So true. I know it would be easier if I only cared about my own patients.
[ku7ovhu] (score 2, diepte 2) You’re an asset to our profession. ❤️
[ku68mbe] (score 1, diepte 1) I got blood from a big toe once after 3 phlebotomists tried several times. He was on a heparin drip so it was necessary but iirc he wasn't diabetic just very very sick. They finally got a central line ordered after that but foot sticks are painful as hell and idk why it took so long, he needed labs q6.
[ku7q0lp] (score 1, diepte 3) I’m not sure what comment thread you’re reading but this one’s about drawing blood
[ku7x0bn] (score 1, diepte 4) Angiocath or butterfly, breast is not OK to use for blood draws or infusion therapy.
[ku80zgb] (score 1, diepte 5) Any data/standards to back that up? The reason we don’t stick feet is reduced blood flow and potential neuropathy leading to increased risk of infection. So by removing those risk factors what makes a foot better in your mind?
[ku81rp5] (score 1, diepte 7) lol I have, that’s why I’m requesting you tell where this info is located if it exists
[ku3i9hn] (score 1, diepte 0) You need to go back and slap that butterfly right out of his moronic hands.  Infection risks and poor wound healing aside, why would you draw from a diabetic’s foot??  Their vasculature is going to be trash.

I have questions for that nurse.
[ku4luiy] (score 1, diepte 1 OP) The funny part is he didn’t even get her successfully in the foot. One of the doctors came and got her right away in the AC.
[ku6t3tj] (score 1, diepte 0) Nurses can’t even trim toenails where I work. I rarely see pivc in feet, never blood draws.
[ku7m301] (score 1, diepte 0) The vasculature in diabetics’ feet is hit or miss. A lot of the time it’s so damaged that there’s limited blood flow to the lower extremities. This can cause prolonged healing times and increased risk of infection.
[ku81i8d] (score -2, diepte 6) I suggest you read INS standards and recommendations.
[ku6qio9] (score -5, diepte 2) I'm not sure what IV team you're on, but a breast should never be used for PIV access.  You'd be better off using a foot.

