# Label-batch batch_0336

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
Schrijf het resultaat naar `batch_0336.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1r44u8v, 1qtexmy, 942j36).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1r44u8v ===
SUBREDDIT: r/weddingplanning
DATUM: 2026-02-13  SCORE: 37  REACTIES: 37
TITEL: I’m so overwhelmed and need shoe suggestions, please!
POST (source_id=post):
Hi there and TYIA because I’m panicking trying to find shoes! Never in my life did I think I would have a wedding, let alone a wedding dress, so I’m out of my element. I have needed serious handholding throughout this process because I truly thought that I would just get courthouse married in my regular clothes and call it a day lol. 

My family member (I’ll refer to her has my alterna-mom) surprised me by buying my wedding dress. The dress we chose is absolutely not my style, but after trying on a dozen others, this one that the manager picked out was the only one that made me feel… different. I felt like royalty wearing it, I completely fell in love, and they even helped me find a veil! I was like cool, now we can call it a day and I’m all done planning, right? \*Wrong.\*

Now I have to pick out \*shoes\* too?! I’ve been looking online for so, so many hours, have gone to at least 6 stores, and I’m this👌 close to just going barefoot. I would really, REALLY appreciate some help, tips, and opinions because I’m frustrated over something that I want to be fun!

Details: my dress is ivory and champagne, and we would like to also have the color green in our wedding, though no specific shade has been chosen. Our weddings (having 2) are both going to be outside, so I’ll need something closer to a block heel I think. My narrow feet tend to slide out of open-toed shoes, so that has been the biggest struggle! Thank you so much for reading this far, and if you have any opinions/suggestions, please give them ❤️😭

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o5a4suv] (score 42, diepte 0) Comfy sneakers. Aint no one looking at your feet!
[o5a678z] (score 15, diepte 1 OP) That’s honestly what I’m thinking the more I struggle! 😅 my alterna-mom told me, “no one will see your feet, so use it as en excuse to get a crazy fun pair of shoes you’ll want to wear after your wedding too!”
[o5ajwdp] (score 14, diepte 0) Unpopular opinion: it doesn't actually matter what your shoes look like in a floor length gown. Just choose shoes that feel good on your feet, you won't regret it.
[o59rqqz] (score 9, diepte 0) I would go for a laced closed toe shoe, Bella Belle has a lot of cute options https://www.bellabelleshoes.com/collections/lace-wedding-shoes
[o5afy05] (score 6, diepte 0) I tried on SO MANY SHOES! And don’t like any of them. My dress was a vintage dress and it just didn’t blend well with any of the new shoes, also everything I could find was just so high, or uncomfortable and not feasible for grass. 

Last minute like 2 weeks out I ordered a pair of victorian looking boots off Amazon and they fit perfectly (narrow feet too), were super comfy and had such a stable heel!! My husband and I did a lot of phones that included rock hopping and happing over a small stream, and I felt so secure in them! 

I can’t recall the brand but something like this : 
[Victorian Amazon Boots](https://www.amazon.com/Ellie-Shoes-Womens-253-elizabeth-Bootie/dp/B01IRX3RII/ref=mp_s_a_1_29?adgrpid=189309452791&dib=eyJ2IjoiMSJ9.iux3FkEZyHZ8RmK3GqgCSPB-Xv5T5mV96zkXr9a0DeZH_D7WRF84AEun0PNHJKW4uC-UGmsA8R3LNunslneCG_No3LTeV2iH4HGeoZq-vxnR52NbzAViqprnHsWOu7kFBRzOUnl_v1lgr0TrSxiB3J8t4IDdqawFz_7Y-q4VK4u6uPKR3RyniklDNfL8_rAvWequ8Zlq4VZQHZHdgGEqoBEhFXF2VrLt50Kd_EVWFYJE2ph91nqMLxGyLlMOfyfR2pTF5o5J9cVHPeVji3KVlw6E_Oah27_l-DXaw1GOqIw.MXIa5huv4tzK6BTE2LUZOLjRMDoj5G-75kTwbQtYXEg&dib_tag=se&hvadid=779724451341&hvdev=m&hvexpln=0&hvlocphy=9004694&hvnetw=g&hvocijid=14587631839552624631--&hvqmt=b&hvrand=14587631839552624631&hvtargid=kwd-2225232254123&hydadcr=6097_13508818_2080463&keywords=womens+vintage+victorian+boots&mcid=3521f82524b236c7bbd27997d0660100&qid=1771043656&sr=8-29&xpid=4Pp5wygSTPOZ-)
[o5atneo] (score 5, diepte 0) Just here for an alternate take - I ordered custom converse instead of heels (getting married in the redwoods so I cannot wear heels lol) but perhaps if you are uncomfortable in heels you can wear flats or similar? Congratulations! Your dress is gorgeous!
[o59xgig] (score 4, diepte 2) I was you a month ago. I ended up paying $300 after realizing that there was no way my feet would be able to wear heels for 12-14 hours on a $50 shoe lol. It definitely stings but I think it's worthy. I got mine from Rainbow Club and I have been breaking them in, they're reeeally comfy but a 4 inch heel!
[o5a740u] (score 4, diepte 2) This is the way! And they do make cute bridal sneakers! Be comfy and cute, it’s nothing I swear!
[o59vfbh] (score 3, diepte 1 OP) Thank you so much for the site link, there are sooo many cute options!! As someone who is totally new to all of this: is $250-400 a price I should expect to spend on shoes? It pains me to even think about it, but I appreciate being hit with the reality lol
[o5az2cr] (score 3, diepte 1 OP) I’m liking your opinion! My blood pressure keeps rising the more I think about wearing heels all day in the forest, and thinking about spending so much money on shoes I’ll never wear again 😭
[o5anv9l] (score 3, diepte 0) It looks like the dress is very long for you and you'll need alterations to make it shorter. Even still, you can make it so that it touches the ground. In that case, no one will see your shoes. I got heels for my wedding. And by the time I was done with photos I was basically dancing back and forth through the whole ceremony because my feet hurt SO bad. I immediately changed into sandals for the rest of the pictures and reception. My heels showed up in literally 0 pictures. My sandals showed up in 1 singular pictures. So if you're not a heel person, just get a nice comfy pair of white/gold/silver sandals or flats!!
[o5au6tq] (score 3, diepte 0) To be honest, look at Macys they have a few unique wedding-ish heels! I found my super comfy wedding heels last minute for like $50 buckaroos!! Tip: for comfort go with a chunky heel! I did and I lasted ALLL day in them until we drove home :)
[o5eeb4m] (score 3, diepte 0 OP) https://preview.redd.it/r4av0vpqsijg1.jpeg?width=1170&format=pjpg&auto=webp&s=b3c85a94af06f8bc9146e2a1b63b1517a2126133

Update: I got these for $50 in ivory to give them a try. They’re a perfectly cheap price, especially since I’m not in love with them. I’m hoping if they peek out from under my dress, they’ll just look like simple heels. I want to be comfortable and keep my ankles steady as I’m walking around the grass and forest lol. If they don’t feel right, I’ll have plenty of time to return them before my dress fitting and alterations :)

I couldn’t justify spending over $200 on a pair of shoes unless they absolutely blew me away, but I have yet to find a pair that has. Some are beautiful, but had a stiletto or kitten heel that would sink in the grass, some shoes I loved only came in stark white, some soles looked way too thin to support my foot comfortably, etc… I’m still keeping my eye out for shoes, but in the meantime, I’ll be able to rest easy knowing I won’t be barefoot lol.
[o59ypzt] (score 2, diepte 4) Don't worry, I am happy to help a newbie like I was. I tried to post multiple times on Reddit to get shoe suggestions and as you can see it doesn't seem to be a popular type of post lol nobody answered me. I ended up stressing for six hours a day for three weeks researching all the brands I could possibly find. In the end I didn't go with Bella Belle because I wanted a very specific shoe but it was my first choice! And yes be wary of synthetic (plastic) materials especially on the sole because you will spend half the money maybe and then have to change into flats which if that's not your plan then it's better to go with some quality reputable brands. As a general rule real leather, padding and seams make a difference on how the shoe feels.
[o5ao3c7] (score 2, diepte 2) No! Don't give in to the craziness. Buy a $30 pair fr
[o5e708w] (score 2, diepte 2) My aunt took a pair of white slip on sneakers and bedazzled/decorated them
[o5eeviy] (score 2, diepte 1 OP) https://preview.redd.it/tv5vr84avijg1.jpeg?width=1170&format=pjpg&auto=webp&s=becd4b3c547c677b5b8c075e1ac2a81d8925cf9f

I posted another comment with a more detailed update, but this is what I went with! Thank you so much for the idea (:
[o5erve1] (score 2, diepte 2) Oh yay! I’m so glad to hear your going to try them!! I hope they work out for you!
[o5g2zpr] (score 2, diepte 2) I found a link to the [The ones I had](https://www.amazon.com/Fabulicious-Womens-VIC30-Ivory-Satin/dp/B00JEY3TKG?ref_=pd_aw_ci_mcx_mh_pe_v1_hw2_im_hxwPPE_sspa_mw_mis_cau_p_0_3&pd_rd_i=B00JEY3TKG&pd_rd_w=ecae3&content-id=amzn1.sym.e759db31-1070-418a-af8d-aa0a14732ef9&pf_rd_p=e759db31-1070-418a-af8d-aa0a14732ef9&pf_rd_r=RRBV0FRNYRC10JJ2DPBP&pd_rd_wg=ab0s9&pd_rd_r=84fd8257-9988-41ad-aff9-f54709b2de8d) incase you decide to try another pair! I just changed the laces to ribbon

https://preview.redd.it/rblkpcnnokjg1.jpeg?width=1170&format=pjpg&auto=webp&s=824390af78650d5e3306f5e6548fd2007b5acefd
[o5cu022] (score 2, diepte 2) I started having issues with plantar fascitis leading up to our wedding and so my primary concern was comfort. I was looking at naturalizers and lifestrides and every other brand I used to associate with old ladies. Naturalizers might be a good brand to look at if you have narrow feet, that was the one I had a lot of people recommend and they had some very pretty shoes that clearly had good arch support. I have wide feet and they were too narrow for me.
[o5aoz3d] (score 2, diepte 1 OP) Yeah this dress was many sizes too big, so the proper size is on its way and I have an alteration appointment scheduled (: and I’m really thinking about my choices because it really doesn’t seem like my feet will be showing at all. I love heels, but only when they can be seen lol. And thank you, I love my dress so much!!🥰
[o5gbjh9] (score 2, diepte 1 OP) We will be having our wedding in a temperate rainforest so I also cannot be wearing any crazy footwear with high heels lol. Getting married in the redwoods sounds absolutely stunning!!
And thank you, the dress isn’t my normal style at all but I love it so much (:
[o5gh06s] (score 2, diepte 2) How amazing!! Your dress is going to be perfect among the trees. Mine is similar! I got extra cushion inserts for my shoes to help with the walking. Made the bottom of my shoes blue to be my “something blue”. I hope you’re able to find the right shoes for you!
[o5c3ot3] (score 2, diepte 0) I just went with a brand I knew was comfortable and bought a chunky heel in a light coral shade that went with my flowers. Still wear the shoes and they were maybe $60 on sale
[o5cpe4c] (score 2, diepte 0) I've always thought these were pretty-

https://fuchsiashoes.com/products/amira-rosegold
[o5d82tn] (score 2, diepte 0) Whatever you choose, be comfortable. It’s a very long day and you don’t want to be cursing your shoes. It just needs to be good quality which doesn’t necessarily mean spending many hundreds.
[o5dw5lc] (score 2, diepte 0) Sorry if my question is out of topic… but which brand/ boutique is this please ? I love the dress
[o5h1zcr] (score 2, diepte 2) Thanks a lot ❤️
[o59y2td] (score 1, diepte 3 OP) You are awesome, thank you so much for answering my questions and being kind! ❤️ You bring up a great point: I’m going to be standing in them all day, so they need to be comfortable!
[o5c98o0] (score 1, diepte 2) Honestly a pair of flat white cons would be perfect - even those ones that are a collab with Comme de Garçons (I think?) that have a love heart on them would be so cute!

I was just googling to find you a pic and found these instead, gorgeous! https://www.bstn.com/eu_de/p/converse-chuck-70-valentine-s-day-a10637c-0323820?utm_source=google&utm_medium=cpc&utm_campaign=%5BDE%5D%20(PMAX)%20(smec)%20de_Push&utm_id=20887195414&gad_source=1&gad_campaignid=20876975670&gbraid=0AAAAACOSED1ryMgYxH1y1ELsMGd0uzrsy&gclid=Cj0KCQiA18DMBhDeARIsABtYwT0XtgswLJKSANQ2v9vYM-9agon_61OD6VlL3cKcO8B-22Y3ZEArFF4aAoGQEALw_wcB
[o5gb6k0] (score 1, diepte 3 OP) Ahhh the ribbon idea is amazing!! Thank you so much for giving me such great ideas (:
[o5c4efw] (score 1, diepte 0) I bought a square toe chunky heel from dream Paris and when I wear them around the house to break them in they’re actually very comfortable. I also tried a pointed toe but they are significantly more uncomfortable to wear but honestly if you don’t really care about the shoes and don’t want them for any detail shots, wear whatever you know is comfortable no one sees your shoes.
[o5d8pj5] (score 1, diepte 1 OP) The embroidered and floral look is to die for 😍
[o5eobhz] (score 1, diepte 2) And flats for comfort!!
[o5fqf9q] (score 1, diepte 1 OP) I got it on clearance at David’s Bridal!! ❤️ when mine arrives, I’ll be able to tell you more about the brand :)
[o5e44f1] (score 1, diepte 0) I’m wearing sneakers under mine, they have a lace pattern and jewels on that match my dress. I got them off amazon for like £10 lol. My thinking is that I want to be rushing around talking to guests and dancing etc. I dont want my feet to hurt
[o5efciw] (score 1, diepte 0) i got some 2 inch open toed heels from naturalized and i love them. super comfy and easy to walk in!

=== THREAD 1qtexmy ===
SUBREDDIT: r/Supplements
DATUM: 2026-02-01  SCORE: 9  REACTIES: 37
TITEL: What supplements should I take if my feet are cold all the time?
POST (source_id=post):
My feet are always really cold no matter what the weather is, even right now while I'm wearing socks they still feel kind of cold. What supplement would you guys recommend? Someone told me that having cold feet is a sign of low iron but I'm not sure how accurate that is. Thank you

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o33h9w8] (score 13, diepte 0) Are you moving enough? Or sitting most of the day? Might need to be more active to get heart pumping & things flowing correctly.   
 That said, you might see if Co-Q10 Ubiquinol (not ubiquinone) might be helpful for you. Take it with Alpha Lipoic Acid to better make use of it.
[o32z8kk] (score 10, diepte 0) Do you have (pre)diabetes?  You might search the net to see if that is a symptom of poor circulation due to diabetes.

Do you also have colder hands than most people?   If so I'll have more for you.
[o346e0c] (score 9, diepte 0) You need to determine the cause before you start throwing supplements blindly at yourself. No supplements yet. You're right that iron deficiency can cause cold extremities. Hypothyroidism can also cause cold extremities and overall coldness in general. 

First you need blood tests to determine if you're iron deficient and/or anemic. Depending on how iron deficient you are, or if you're anemic, you might qualify for iron infusions, which are the fastest and most efficient treatment. To test for iron deficieny, you must test an iron panel and ferritin. To test for anemia, you must test a CBC (complete blood count) to check your hemoglobin for anemia.

Do not expect that your GP or PCP is knowledgeable about what levels of ferritin are iron deficiency, what levels of hemoglobin are anemia, and the correct treatment for either. GPs and PCPs are generalists. They are not knowledgeable about hemological disorders. Head on over to u/anemia or u/anemic to read about how frequently GPs and PCPs tell patients who are iron deficient or anemic that they are "fine", that they do not need treatment, or they are temporarily treated. Iron deficiency is not a disorder that can be cured. It can, however, be treated.

Never take iron supplements unless you've been diagnosed with iron deficiency because some people have the gene for iron overload, which is called hemochromatosis. The new guidelines state that iron deficiency is ferritin 50 and below. The old guidelines state that iron deficiency is ferritin 30 and below. ***Healthy ferritin is consistently maintained over 100*****, according to hematologists.** Iron deficiency symptoms are experienced at all levels of ferritin below 100, and for some people, still experienced if ferritin is 100-120, or so.

Again, do not take iron supplements unless you have a baseline as to what your iron panel, ferritin, and CBC results are. Iron overload can make you very sick and can cause organ damage.
[o33obiy] (score 8, diepte 0) B12
I just recovered from these symptoms last month.
Take B12 for at least 2 months.
I took a tablet which had following composition: Methylcobalamin + Alpha Lipoic Acid + Vitamin B6 (Pyridoxine) + Folic Acid
[o337of7] (score 5, diepte 0) I am experiencing it rn
[o33yr5b] (score 4, diepte 0) I would see a doctor for some basic labs, as this can be a sign of anemia or a thyroid issue.
[o346kpr] (score 4, diepte 1) Or, iron deficiency without anemia.
[o33yrlc] (score 4, diepte 0) Iron
[o34zqwi] (score 4, diepte 1) OP said they are wearing them already.
[o337pm6] (score 3, diepte 0) Feels like anemia
[o348zaq] (score 3, diepte 1) >Healthy ferritin is consistently maintained over 100**, according to hematologists

Reference?
[o346ivr] (score 3, diepte 0) Have you had your iron checked? I thought me being cold all the time no matter the weather was a weird quirk... turns out I was anemic my entire adult life.
[o34h9j0] (score 3, diepte 0) if you don't have dietary restrictions, increase protein intake at least it's been helpful for me
[o354dfh] (score 3, diepte 0) Socks
[o359lgk] (score 3, diepte 0) Ginger
[o377e1n] (score 3, diepte 0) I have this same issue and blood tests show nothing. I'm on my feet 10 hours a day and lift weights on my off days. I take iron even though my levels are fine. I just wear 2 pairs of wool socks and use heating pad at times.  I've never been able to find a solution
[o33xwx9] (score 2, diepte 0) L-citrulline helps with circulation
[o369ylh] (score 2, diepte 1) That's an interesting suggestion, thx.  It supports production of nitric oxide.
[o36yeim] (score 2, diepte 2) Since I’ve been taking it, I was able to get off blood pressure meds
[o34zz6d] (score 2, diepte 2) Ha, guess I should have read properly lol
[o35wo9k] (score 2, diepte 1) *thicker socks
[o32b97a] (score 1, diepte 0) Rules of r/supplements 

1.
Do Not Suggest Prescription Drugs
Posts & Comments
Reported as: Do Not Suggest Prescription Drugs
Prescription drugs are not Supplements; do not recommend prescription medication. 
Sensible/Suggest talking to DR. can be allowable etc
                  

2.
Dangerous Grey Area Substance
Posts & Comments
Reported as: Dangerous Grey Area Substance
Potentially dangerous grey area substances can not be recommended.


3.
Be Polite
Posts & Comments
Reported as: Rude/Personal Attacks
You shouldn't ever be personally attacking another user in this subreddit.


4.
No Advertisements
Posts & Comments
Reported as: Advertisement. No selling / buying / trading posts
No advertisements. No selling/trading posts between users.”


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Supplements) if you have any questions or concerns.*
[o34ybo6] (score 1, diepte 1) Yes. Thanks to OP for posting, and TIA for any insight or help that can be posted.
[o37eb2q] (score 1, diepte 2) For 20 years I had strangely cold hands.  When my girl finally twisted my arm to consider alt med and went to her chiropractor he told me I had symptoms of low thyroid but my basic thyroid hormone panel results were normal.  He said some people with symptoms but normal test still like the effects of natural support for thyroid.  

I started taking Thyroid Helper from Wellness resources--tyrosine, selenium, etc.  both of which are needed to either make or convert thyroid hormone.   

I took my first dose around dinner time.  As usual my butt was glued to the sofa and could not get anything accomplished even though my To Do list was as long as my arm.   However 30 minutes after taking the cap my butt became unglued from the sofa.  I did not have the motivation that I had 20 yrs earlier while still a healthy guy but I could get something done.  I was no longer a "lazy bum. "   

That actually was an important moment for me.  I realized that there might be hope for me and that health gains may come without the actions of my (mostly clueless) mainstream doctors.  

Some days later I was walking out of church with my girl in the Winter and put on my gloves as usual.  Then I realized I no longer needed the gloves.  My hands were strangely warm.  

Around the same time I'd come downstairs in the Winter and before the heat came up to normal  (a two zone system) I'd rub my hands to warm them out of habit, but I realized I did not need to do so.  My hands were adequately warm. 

Some years later I learned I had a lead and cadmium toxicity problem.  Heavy metals affect mitochondria's energy production, thyroid and much more.   Selenium is a powerful antioxidant that binds to and neutralizes most or all heavy metals. 

Tyrosine in the supplement was feeding production of catecholamine neurotransmitters including adrenaline.  

I tell the story not primarily to suggest you have the same problem(s) but rather to encourage you to continue to look for leads.  I chipped away at my long list of symptoms over a 10+ year period--after I learned to not limit myself to mainstream medicine!  Today my integrative doctor says I have above average health for my age--that after having average or better health as a youth then below average health for 15+ years as a young adult.
[o339t6p] (score 1, diepte 0) If you're anemic or lack B vitamins it might be that.
[o33aalt] (score 1, diepte 0) I’d recommend a doctor.
[o33otkb] (score 1, diepte 1) After two months, do a ferritin, thyroid and b12 blood tests.
[o35bn8l] (score 1, diepte 2) Why 2 months?
[o35c7d7] (score 1, diepte 3) Because B12 deficiency isn't fixed overnight. 
Blood levels recover fast, but tissue stores and nerve function take 6–8 weeks minimum. 
Standard treatment is 2–3 months to avoid relapse. 
I followed this.
[o39ovi5] (score 1, diepte 1) My hospital blood test shows no abnormal iron levels, yet I have a family history of hypothyroidism, could this still be linked to iron supplements?
[o351bpk] (score 1, diepte 0) Not a supplement. 

But find a compression sock that has FIR material.
[o35dqx6] (score 1, diepte 0) Bloodwork doesn’t hold all the answers. My blood work all comes back in good ranges for everything except that I have familial high cholesterol. Cold hands and feet are my thing. If you get bloodwork and have results that don’t show you that it’s a fairly simple fix with some supplementation, you may want to consider Chinese medicine and acupuncture. Their diagnostic system works differently.
[o35guii] (score 1, diepte 0) Check your thyroid
[o35z6gn] (score 1, diepte 0) This is a sign of medical issues-  many different ones have this as a tip off.

Please go get a physical and labs. Supplements aren’t going to fix this if it’s a medical problem.
[o3656v0] (score 1, diepte 0) You might have thyroid problems.

Look up Hashimotos symptoms.
[o3dw0h2] (score 1, diepte 0) Sounds like hypothyroidism
[ocihm0j] (score 1, diepte 0) Personally mine was from malabsorption from eating gluten. I ate plenty of calories, but my vitamins and minerals were always low. Went gluten free and its normal. My feet are now always warm which feels weird.
[o3498ok] (score -6, diepte 0) Socks, I hear they are quite good.

=== THREAD 942j36 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2018-08-02  SCORE: 79  REACTIES: 36
TITEL: Little Lady, Wide Feet - Scarosso Women's Dress Shoes Review
POST (source_id=post):
I am a 5.5-6 in US women (too small for any men's shoes) and also have wide feet AND high arches. (Side note for men who may not be aware of this  it is very very rare for women's shoes to be available in anything but one "regular" width).

I've been looking for good quality women's dress shoes for a long time. Particularly wanted basic oxfords and monkstraps or similar, not loafers/smoking slippers/pointy flats; not anything with a rustic finish, nor serious broguing PLUS wingtips PLUS exotic colors (looking at you Barker) or just plain weird ([stop trying to make white platform soles a thing Grenson](https://www.grenson.com/us/womens-shoes-collection/all-womens-shoes.html)); not Clarks/Cole haan/Danksos/Frye; and under $350 (sorry Churches, C&J, Trickers).

Wanted something simple, sleek and work appropriate. Masculine but yet somehow also feminine on my little feet. And all this, for wide 5.5-6 US women's feet has proven to be an almost impossible search.

Anyways, I've tried Carmina (Perla, Oscaria, Madison lasts are their wider ones for women, everything else is narrow), Meermin (all of their women's dress shoes appear to be one, super narrow last), Barker (tried the Lucy and Charlotte monkstraps, also super narrow), as well as a bunch of trendy non-GYW online women's brands Everlane, Nisolo, M. Gemi (marketing, marketing, marketing) and Madewell (not an online store, but still the quality is ALL marketing).

Finally looked at Scarosso. **Their shoes are not GYW**, but frankly there's not many affordable options for women with my feet. I am very happy with the quality, price, look and comfort of their British lasts. Have been wearing their Sophie in Burgundy (under $200 on sale) for awhile now and it took no time to break in and was comfortable on the first day. They accommodated my wide feet very well, and is miles, miles, miles better than any shoes I currently own. The leather is slightly shinier than I expected, not quite patent, but shiny. It's also a little stiffer than Meermin or Carmina, but due to the good fit, I have had no problems. I walk to and from work, so they have been getting a good hour of walking on concrete 2-3 times a week.

[here's a photo of me wearing them right now!](https://imgur.com/a/6ZY0GCa)

Their other shoes in a wide last are the Fiorenza Neras (black brogues).

They're not as sharp and beautiful as the Carminas that I've bought (which were close to working but were ultimately too narrow/too tight on the top) nor of the same quality as my husband's Allen Edmonds. But as far as women's shoes go (haha the quality for us is so shitty, I can't even...), it's a whole new ball game. They are much better quality than Nisolo/Everlane/Madewell, and even M. Gemi (which okay and similar in price). My feet, which have been beaten up pretty bad by both heels and flats could not be happier with me.

Also, shipping and returns are free. Which is a huge deal for me, after 2 Meermins and 3 Carminas, I could have almost bought a pair of shoes on what I spent on shipping/returns for $35 a pop.

My only complaint is that I cannot find any shoes in a nice medium brown - that yellow-undertoned brown shade that's often termed "saddle" or  "walnut" in men's dress shoes. Since women's suits are also mostly navy, charcoal, grey, and black, I'd really like to see more of that color of shoe.

\_\_\_\_\_

Edit: Someone asked me for photos of the Carminas and Meermins. I only have one set of photos unfortunately, from my last Carmina return. Absolutely beautiful, style and quality exceptional. To this day I wonder if I should have just had them stretched a little bit instead of returning them... sigh.

[Carmina Chukkas in Oscaria Last](https://imgur.com/a/05CzUBN)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e3hryam] (score 33, diepte 0) Those look really good.

Seconding your comment on how shitty women's shoe quality is.  I thank shoe jesus everyday that my feet are long enough for mens' shoes.
[e3ht3g6] (score 16, diepte 1 OP) >Seconding your comment on how shitty women's shoe quality is

Thanks! I was spending $100-250 per pair all the time only to have them die within a year and a half (tops!), while my husband's AE (on sale $249) which he got right out of college have been good to him for like over a decade now with care and resoling.
[e3hwtps] (score 15, diepte 0) This post reminds me of a fashion writer I read from time to time who talks about how the most radical thing one could do in womenswear is actually design some quality items (http://charlieporter.net/stories/17445)
[e3iq6os] (score 10, diepte 1) Not a thing wrong with that.

Do you also shit on Chelseas and Jodhpurs for looking like women’s shoes?
[e3i3rf1] (score 8, diepte 0) Have you thought about trying one of the Indonesian custom shoe makers like Winson?
[e3hxwd1] (score 7, diepte 0) That's a tough sizing spot to be in, I'm impressed with your tenacity. We have about the same size feet and I have luck sometimes finding shoes from the English makers you mentioned on ebay.

Also, nice shoes! Look forward to seeing more pics of them in the future!
[e3i00mk] (score 7, diepte 0) They look lovely! The lack of high-quality women's shoes makes me so sad. I'm cobbling together a collection but 5.5-6W is probably harder to find than my size 11 between B and D width feet. Also I LOVE heels. 

I have a pair of Carmina heels on the way and I'm so nervous they are going to be too narrow. 🤞
[e3i9f3d] (score 5, diepte 0) As tenacious as you are I bet you could sniff out something from the Asian market.  The people there being on average smaller than westerners then I predict that you might be able to find something there as well.
[e3jaxh8] (score 5, diepte 1 OP) * Could I ask your Brannock length/width and the size you took in these?
   * I don't know to be honest.
* Is this Scarosso last significantly wider than Meermin or Carmina's offerings, and is the quality comparable? Not sure if blake welted shoes can be resoled, and it looks like not all of Scarosso's women's shoes are stitched.
   * It is a little wider than Carmina's widest lasts (Perla and Oscaria). The problem is that Perla and Oscaria are more common  for boots and penny loafers (there's some beautiful Chukkas and Jodhpurs in Oscaria on sale right now). For oxfords and monkstraps, the most common lasts are Hills or Madison. Madison is the widest among those (but IMO, it's like a standard "M" width for women), Hills is the narrowest. Of course, you can do custom, but it's about $550 to do so.
   * Yes, it is SIGNIFICANTLY wider than Meermin. As far as I know Meermin only has one last for women and their shoes are best for narrow + low arches/flat feet. I mean, this last is literally the narrowest I've tried. I emailed them about it after 2 pairs that I couldn't even put on (although that was due to the low top part vs. my high arches).
   * Quality wise - Carmina is the best I've ever seen or felt for my price range. It's the same I would say as my husband's AE. Leather is beautiful, supple, workmanship is perfect. Meermin is a step lower (I noticed the stitching on the soles of one was slightly crooked looking), but still very very very very good. The quality of these are lower than both. I can't give you an accurate assessment if you're used to men's shoes, but from a woman's perspective (I've only really experienced women's shoes except the brands mentioned) in my original post. I would say of a 10 point scale for under $350:
      * Most women's shoes: 0
      * Clarks/Cole haan/Danksos/Everlane/Nisolo: 2
      * Stuart Wietzman, M.Gemi, Frye: 4
      * Scarosso: 6-7
      * Meermin: 8-9
      * Carmina: 10
* Any other brands you're considering? Especially with reasonable shipping/returns to the US.
   * [There's a pair of Churchs at size 5.5 on Yoox right now](https://www.yoox.com/us/11396595GB/item#dept=women&sts=sr_women80&cod10=11396595GB&sizeId=4&sizeName=5.5) for 350. Shipping and returns are free. It's navy though, and I still want to buy black and med-brown before I go to navy.
   * I also see a lot of [Pantanetti](http://www.pantanetticalzature.it/) on Yoox
   * [The Office of Angela Scott](https://theofficeofangelascott.com/pages/collections) is US based (although most of her shoes are kind of out there) so I have not tried it yet. Might do so when a normal looking shoe goes on sale.
* Redwing
   * I live in Minnesota so Redwing is native for me, but I don't have much opportunity to wear that type of boot. At work, the dress code is purely conservative business formal - black mid-high stilettos for women/oxfords and sometimes monkstraps for men. As for outdoors, well, fall here lasts all of 2 weeks, so my boots are North Face/Columbia or I'm driving to work.
[e3ikbi9] (score 4, diepte 0) Glad you found a pair that works for you! I’m also lucky enough to be a woman who fits into men’s sizes fairly easily, 7.5D, and am having a blast slowly replacing my all my crappy women’s shoes with men’s. 

I will say I had an EXCELLENT time working with Emil at Winson, and highly recommend going the Indo route if you’re willing to wait a few months. I’m not sure if he has a minimum size, but he was incredibly helpful in sizing my feet via tracing and measurements, which has served me well in all my shoe buying since.
[e3hzfmu] (score 3, diepte 2) I have standard width feet, but find that Tricker's runs pretty wide and they're pretty common in the second-hand market.
[e3ibmsp] (score 3, diepte 0) Thank you for this well-written post.  I can appreciate your struggle although my girlfriend is on the other end of the spectrum with very flat and narrow feet.  

It looks like you exhausted most of the well-made brands in your price range but if you're still looking for options then might I suggest Cheaney and Caulaincourt.

 I also second the person who buys used on eBay to put the higher-end brands in to your price range.  Good luck!
[lmxvptw] (score 2, diepte 1) How did they work for you? I also have women’s size 11 wide feet and am desperate for high quality, comfortable dress shoes…
[lmzhzqp] (score 2, diepte 2) They were too narrow 🙃


This was pre-covid when I wore more heel. I wear thrifted Allen Edmonds in 9c now.
[e3iecr8] (score 2, diepte 1 OP) She should really try Meermin! I think that would be perfect for narrow and low arches. The Hills last in Carmina is also very narrow and they have some beautiful plain oxfords on sale for womens in that last right now
[e3iep13] (score 2, diepte 2) Thanks.  After trying C&J's entire line, I think we hit the sweet spot with Carmina.  They fit her perfectly.   That Meermin price point is pretty tempting though. :)
[e3icquj] (score 2, diepte 0) \> haha the quality for us is so shitty, I can't even...)

Haha that's why if you're a beginner shoemaker it's best to start out on women's. I'm pretty sure the shoes I handmade after only about 40 hours training are better than most shoes I can buy at the store. I go to the cobbler and I've never seen another woman there and none of the women I'm friends with have brought shoes in for resoles.
[e3jbreg] (score 2, diepte 1 OP) >I'm sorry, but these totally look like men's shoes.

Yes, that's true. My husband said the same (in fact, he unflatteringly called them my "lesbian shoes" - ok w/e).

I'm kind of in a weird situation where I work in a very conservative place, where the appropriate level of formality for women is mid-heel black plain stilettos and men are in their AE Park or Fifth Aves in black, chili, or walnut. I got a stress fracture from heels. I suppose I could get away with plain black pointy toed women's "ballet" flats, but those type of flats lack any kind of arch support and are too small to add any kind of insert.

Anyways, of the other options that I know of: traditional loafers/penny loafers (which, I might as well be a retiree); pointy toed loafers like the M.Gemi Stellato; or smoking slippers. All of them lack the level of formality that I'm looking for.

So here I am. One company I have considered is Hogl for lowish heels or flats. I may be able to get away with something like these:

[maybe can work](https://www.farfetch.com/shopping/women/hogl-chain-embellished-loafers-item-12889433.aspx?storeid=10136&rtype=certona_portal_plp_generic_anon_a&rpos=2)

[low block heel](https://www.farfetch.com/shopping/women/hogl-bow-embellished-pumps-item-12838644.aspx?storeid=10136&rtype=certona_portal_plp_generic_anon_a&rpos=4)

[flats that look like it may have a little padding?](https://www.farfetch.com/shopping/women/hogl-bow-detail-flats-item-12838506.aspx?storeid=10136&rtype=certona_portal_plp_generic_anon_a&rpos=5)

I don't know how good the company is though. Looks similar to Cole Haan or Clarks which I'm not enamored with.
[e3ipkbb] (score 2, diepte 0) Thanks for the review. I'm a guy but I wear a 4.5-5.0D (6-6.5 women's, probably need an E width, also high arch/instep), so I know the struggle of finding quality shoes, let alone affordable ones. I've browsed Meermin and Carmina's women's offerings but was always hesitant because of the narrow lasts and return fee. These are too shiny for me for day to day wear, but they have more matte models in the sale section so good to keep an eye on this brand.  I have a bunch of questions since it seems like you have a lot of experience hunting these down:

* Could I ask your Brannock length/width and the size you took in these?
* Is this Scarosso last significantly wider than Meermin or Carmina's offerings, and is the quality comparable? Not sure if blake welted shoes can be resoled, and it looks like not all of Scarosso's women's shoes are stitched.
* Any other brands you're considering? Especially with reasonable shipping/returns to the US.

If you're looking for boots you might look for Red Wing Iron Rangers factory 2nds and clearance. They don't make anything below size 7D in men's anymore, but there's still some old stock in the smaller sizes. I just grabbed a pair in 4D from Sierra Trading Post the other day. I think they'll be too small with my high instep, but worth a shot. You can also find them on eBay, but I'm not sure if those sellers are all reputable.
[e3hy6ix] (score 1, diepte 1 OP) That's good to know - do they work well for you width-wise?. I wanted to try them, but ... well, especially Crockett and Jones is just too expensive for me.
[e3j9iwe] (score 1, diepte 1 OP) No, this is the first time that I've heard of this option! I'll have to check it out
[e3jlfud] (score 1, diepte 2) I have a paor of his folded captoe 103 service boots and they are excellent. You can choose the last, leather, eyelet count, construction (norwegian, flatwelt, veldtschoen), sole, fiddleback waist or no, etc..

His prices run from $180 for the most basic stuff to ~$600 if you order cusom leathers from european tanneries and want a lot of very high end detail.

If you have any questions about his work, feel free to DM me.
[e3k588z] (score 1, diepte 3 OP) Yes, I would love to know more. Is this his website? It seems to be empty?

[http://winsonshoemaker.com/product-lineup/](http://winsonshoemaker.com/product-lineup/)
[e3latuc] (score 1, diepte 4) Winson doesn't have much of an online presence. Last stuff posted was on their instagram at the end of last year: https://www.instagram.com/winsonshoemaker/

Contact is winson.indonesia@yahoo.com
They will send you instructions for tracing your foot and then an excel sheet to fill in order details before sending a quote.
[e3lcznq] (score 1, diepte 5 OP) Wow thank you. Those shoes are absolutely beautiful
[e3ml22y] (score 1, diepte 6) I've currently got an order with them, I'll post pics when I get them.
One thing to take into consideration is that a lot of Indonesia basically shuts down for the month of Ramadan, so expect a delay of about a month if you order around then.
[e3m0t47] (score 1, diepte 4) He may be working on a new website, but I would recommend you get in contact with him via instagram or email.

His email address is: winson.indonesia@yahoo.com

And you can find him on Instagram @winsonshoemaker.

A lot of examples of his work can be found @semir_idn, which is a shoe polishing company and Sapphir's official Indonesia vendor.

He has four lasts, just FYI. They are:

* Edlyn: Most generous, like a dressy boot last
* Marlyn: A slimmer and longer version of the Edlyn
* Kirin: A sharp almond toe last
* Quilin: A soft square toe last.

You trace your foot on paper and make five measurments per foot, and he will size you accordingly.
[e3j9kj2] (score 1, diepte 1 OP) I wouldn't know where to start with the Asian markets. I've noticed some posters suggest Winson, I'll have to check them out but yeah... I didn't know that was an option until today!
[e3ie2s4] (score 1, diepte 0) Don't really have anything to say about these shoes, but it's great to see more women's shoe reviews!
[e3ifkl9] (score 1, diepte 0) Those look quite nice!

I am also a woman sized in ~5.5 US on the hunt for quality non-heeled dress shoes. Would you mind if I PM you with questions about your experience?
[e3j9m5t] (score 1, diepte 1 OP) No, not at all!
[e3ihmuc] (score 1, diepte 0) u/sweetb11
[e3ljiyd] (score 1, diepte 2) I'm eyeing the grey double monk heels at The Office of Angela Scott but I'm not sure of the quality, especially at the price point ($450). They sell them at Nordstrom so I might swing by and see if I can take a look.
[e3lmpom] (score 1, diepte 3 OP) Please let me know how they are! They are definitely not in stock at any of my local Nordstroms so you should call ahead
[e3ln1x9] (score 1, diepte 4) Oh, good to know!
[e3mgqzd] (score 1, diepte 0) Oh the pain of wide feet! I got loafers from scarosso too, I agree with you they are wider than meermin womens lasts. Or maybe they are normal, its just that meermin is super narrow? I went to nyc to try them on but no way will they fit me unless I go 1 size up, but then have to wear insoles coz they are too big. I am still breaking my scarossos in, I am sure it will happen soon, but they are comfortable and looked well made. 
I have thise grensons too, they actually work well for me with cropped pants, i get compliments all the time about those shoes. They are also definitely wider than the meermins, about as wide as scarosso. 

Nisolo worked for me, needed breaking in. Leather isnt as nice, but Ive had my smoking shoes for about 3 years now, I only had the heel rubber recently replaced, so really cant complain. I wore it almost daily during non winter months, dont really take care of it and still looks nice— the creases are in different places though, almost like they used 2 different leathers that they dyed the same color.

I was thinking of ordering from the mens line of meermin, maybe they will fit better? I just dont know how to convert UK sizes to womens size though. But I feel that my shoes will last forever though that I should stop buying shoes.
[e3vhtf0] (score 1, diepte 0) I think the white platform soles are pretty rad
[e3ik49n] (score -7, diepte 0) I'm sorry, but these totally look like men's shoes.

