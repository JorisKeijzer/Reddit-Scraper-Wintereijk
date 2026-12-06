# Label-batch batch_0222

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
Schrijf het resultaat naar `batch_0222.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: fmoffm, by68o0, fmob46).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD fmoffm ===
SUBREDDIT: r/medicine
DATUM: 2020-03-21  SCORE: 257  REACTIES: 63
TITEL: Recycling of ‘single use’ PPE through time-delay or disinfection methods
POST (source_id=post):
**Suggestion:** 

Many hospitals will face PPE shortages in the coming weeks. Shortages of N95 filtering facemask respirators (FFRs) will be most impactful, but also standard masks, gowns and plastic face shields. Stockpiling of used PPE should be commenced NOW so that they will be available for re-use after disinfection. While using a mask that another has already used may be unappealing, it is probably preferable to no mask. 

&#x200B;

We could set up lidded buckets/ bins for USED, UN-SOILED N95 FFRs, standard masks, gowns and face shields in some areas in the department, then seal and label bags with the date. PPE could even be directly inspected for soiling, with discarding of soiled items, and placement of individual items in separate labelled ziplock bags.

&#x200B;

In the event of a complete PPE shortage, once these bags have been sealed for approx. 1 week, they could likely be considered "COIVD-19" free. The longer they are stored, the greater the confidence of no COVID-19 infectious risk and if we (hopefully) never need them they can be dumped. 

&#x200B;

In addition, various disinfection techniques have been tested for these PPE. There will soon be guidelines on practical, effective disinfection solutions which we can apply to the stockpile of PPE for recycling.

&#x200B;

**Summary of available literature****:**

An analysis of the use of hygiene measures and personal protective equipment (PPE) during the early phase of spread of COVID-19 in January 2020 in Wuhan province of China compared healthcare worker infection rates in wards using different infection control precautions [(1)](https://paperpile.com/c/w8uMgO/NCcE). Three wards using ‘higher precautions’ of N95 masks and ‘frequent’ hand washing were retrospectively compared to three wards with ‘lower precautions’ of no masks and ‘occasional’ hand washing. 

&#x200B;

Despite a higher exposure odds ratio of 8.33 in the ‘higher precautions group’, this group had no infections in 278 workers compared to 10 infections in 217 in the ‘lower precautions’ group. Caution should be taken attributing the lower rates of infection solely to N95 masks, as the ‘lower precautions’ had an undefined lower rate of hand washing and presumably greater degree of face-touching in the absence of masks as a physical barrier or mental reminder. However, this will still contribute to demand for facemasks, particularly N95.

&#x200B;

Historically, influenza spread was believed to occur through droplets or contact with infected secretions[(2)](https://paperpile.com/c/w8uMgO/F8IG). Quantitative air sampling of healthcare facilities suggest that small airborne particles could contribute to influenza exposure[(3)](https://paperpile.com/c/w8uMgO/peDV). Surgical masks provide barrier protection from droplets, but do not prevent aerosolized spread of infection. 

&#x200B;

The CDC advised N95 masks when caring for novel influenza associated with severe disease[(4)](https://paperpile.com/c/w8uMgO/Ap93). However, it must be noted in meta-analyses and randomised trials N95 masks have not been shown to reduce influenza-like-illness compared to surgical masks in a healthcare setting [(5,6)](https://paperpile.com/c/w8uMgO/9V6j+Uh37). Ad hoc attempts at PPE, such as cloth face masks are likely to provide no benefit to prevent viral respiratory illness compared to no-mask[(7)](https://paperpile.com/c/w8uMgO/c8qV).

&#x200B;

A 2013 survey of the Infectious Diseases Society of America (IDSA) Emerging Infections Network (EIN) found that, among doctors involved planning for influenza protection, 9% believed influenza is ‘frequently’ transmitted by small-particle aerosols and 34% believed this occurred ‘occasionally’, with 52% considering aerosol transmission to occur rarely or never.

&#x200B;

When asked about PPE preferences during a severe pandemic scenario (associated with ≥1% mortality), 67% preferred N95 respirators for providing routine care for influenza patients[(8)](https://paperpile.com/c/w8uMgO/UzaK). For a “hypothetical setting where N95-level protection was recommended but there was a shortage of N95 respirators; the scenario included a circulating influenza strain with high mortality and no available vaccine”. In this scenario, the most-to-least endorsed strategies were: Extended use of N95 masks, reuse of N95 masks, use of Powered Air-purifying Respirators, use of surgical masks and use of elastomeric respirators. 

&#x200B;

A multi-site survey published in March 2020 of attitudes of hospital workers to options for FFRs in a high mortality influenza pandemic explored acceptance towards reuse of FFRs after UV light decontamination. It found that reuse of FFR after decontamination was preferable to reuse of FFR without decontamination which was preferable to no FFR. All sites had high (80%+) agreement that UV decontamination would mitigate FFR shortages in a severe pandemic [(9)](https://paperpile.com/c/w8uMgO/ZJym).

&#x200B;

The Centre for Disease control has specific recommendations for optimising facemask supply in a crisis such as the COVID-19 pandemic [(10)](https://paperpile.com/c/w8uMgO/AI9j). Need for mask usage should be reduced by rapid isolation of suspected infected patients. Consideration can be given to using stockpiled N95 masks beyond their shelf-life, although they may not function optimally. The use of surgical and N95 masks should be prioritised by activity type, with healthcare providers remaining 6 feet from symptomatic patients not requiring masks, and those going within 3 feet providing care wearing surgical masks if the patient is masked and wearing N95 masks if the patient is not masked. In addition, mask usage could be prioritized for those most at risk of complication of infection.

&#x200B;

Where supplies of N95 masks are depleted, the CDC provides recommendations on extended and limited reuse of N95 masks[(11)](https://paperpile.com/c/w8uMgO/w4gv). 

* **Extended** use refers to wearing a mask for multiple encounters with infected patients without removing the mask and would be recommended when caring for multiple patients with the same respiratory infection and patients are grouped in the same waiting area/ ward.
* **Reuse** refers to using the same mask for multiple encounters but removing ‘doffing’ it after each encounter and reapplying ‘donning’ it for the next encounter. This is commonly done for pathogens where contact transmission is not a concern.

&#x200B;

Extended use is favoured as it involves less touching of the mask and therefore less contact transmission risk. Length of use is generally dictated by contamination or the mask or practical issues, such as need to eat, rather than a maximum number of hours. A cleanable face shield worn over the N95 will reduce contamination and extend use time.

&#x200B;

Reuse is limited by recommendations to discard the mask after contact with a patient infected with a disease requiring contact precautions (such as COVID-19). Allowing for this, a face shield worn over the mask should extend it’s usability period. Between uses, it is suggested to hang used respirators in a designated storage area or keep them in a clean, breathable container such as a paper bag between uses. The CDC suggests masks should not be shared and only used by one individual. A study of the effect of multiple donnings on the facial fit of N95 masks has suggested that after 5 consecutive donnings the facial fit of the mask can be reduced[(12)](https://paperpile.com/c/w8uMgO/xjSW).

&#x200B;

Fisher et al estimated the influenza contamination level for the entire external surface of an FFR resulting from aerosols in a healthcare setting[(13)](https://paperpile.com/c/w8uMgO/O3sY). It ranged from 10-100,000 viruses, depending on different scenarios using airborne influenza concentrations published in the literature.

&#x200B;

An assessment of the stability of COVID-19 on different surfaces found COVID-19 is undetectable by 96 hours on cardboard, copper, plastic and stainless steel [(14)](https://paperpile.com/c/w8uMgO/Q7pv). A previous study on the survival of a surrogate coronavirus for SARS on PPE found that the virus was detectable for up to 24 hours after inoculation on N95 masks [(15)](https://paperpile.com/c/w8uMgO/VQlR).

&#x200B;

A recent pandemic simulation estimated that 7.3 billion N95 masks could be needed in the United States alone[(16)](https://paperpile.com/c/w8uMgO/y45K). The Institute of Medicine (IOM) projected in 2006 that a 6-week influenza pandemic would require 90 million N95 Filtering Facepiece Respirators (FFRs) [(17)](https://paperpile.com/c/w8uMgO/fVdK). The IOM considered the feasibility of reusing N95 masks, stating that any method decontaminating a disposable N95 must remove the pathogen, be harmless to the user, and not compromise the integrity of the various parts of the respirator. It determined at the time that no effective decontamination strategy existed. Since then, multiple methods of decontamination have been tested.

&#x200B;

**Decontamination methods**

1. Alcohols cannot be used as they remove the electrostatic charge from the filtration media, degrading the ability to filter particles.

Other methods which have demonstrated utility include:

&#x200B;

**Ultraviolet Germicidal Irradiation (UVGI)** has been described in several studies[(18–21)](https://paperpile.com/c/w8uMgO/QsMj+EeqM+7CeT+md1K). In laboratory conditions, masks contaminated with influenza and soiled with mucin and sebum were exposed to 1 J/cmsq resulting in significant reductions in viable influenza virus in 12 of 15 masks models, equivalent to fully disinfecting masks with the highest level of influenza contamination in a healthcare setting predicted by Fisher et al[(13,20,22)](https://paperpile.com/c/w8uMgO/7CeT+O3sY+pq6X).

&#x200B;

This method is already in use for the COVID-19 pandemic in the university of Nebraska Medical centre[(23)](https://paperpile.com/c/w8uMgO/qEkh). Healthcare workers write their names on the masks before they use them, then place in paper bags when they are removed. The bags are brought to a UV light room for treatment at ‘three times the concentration of UV light needed to kill coronaviruses’ for 3-5 minutes. Masks are returned to bags with healthcare workers names on them.

&#x200B;

Main benefits: Fast (1-20 minutes total), No chemical residue risk

Main Limitations: requires specialised UV equipment most hospitals don’t have.

&#x200B;

**Microwave Steam Bags (MSB)** are commercially available products marketed for disinfection of breastfeeding supplies, and use a standard home microwave. Use of MSB on N95 masks resulted in saturation of three mask models with hydrophilic layers, however three other mask models had a log 3 (99.9%) reduction in bacteriophage MS2[(24)](https://paperpile.com/c/w8uMgO/TFwy).  After 3 treatment cycles no significant change in filtration was identified.

&#x200B;

A similar study using microwave steam without a bag resulted in a log 4 (99.99%) reduction in H1N1 virus on 93% of samples and the authors recommended a standardised reservoir, such as these MSBs, would increase uniformity of steam coverage[(25)](https://paperpile.com/c/w8uMgO/N2Qt). Similar results were reported by Lore et al and Bergman et al with no deleterious effect of microwave generated steam on the filtration performance of N95 FFRs [(19,26)](https://paperpile.com/c/w8uMgO/htkD+EeqM). Both Bergman et al. and Viscusi et al. found fit of the FFR models used in their investigations to be unaffected by the use of microwave generated steam[(26,27)](https://paperpile.com/c/w8uMgO/DM7f+htkD).

&#x200B;

Main Benefits: Easily accessible inexpensive materials, No caustic chemicals

Main Limitations: Needs 1 hour plus drying time

&#x200B;

**Other options include:**

* Bleach (Viscusi 2009)
* Autoclave (Lore 2015) (Viscusi 2011) -  autoclaving is highly destructive process for some FFR models
* Ethelene oxide gas (Viscusi 2009)
* Vaporised hydrogen dioxide (Viscusi 2011)

&#x200B;

Cleaning is considered a necessary step prior to disinfection to ensure that soiling materials do not interfere with the decontamination process. Commercially available wipes have been shown to be effective for clearing mucin and S. Aureus from N95 masks, with hypochlorite containing wipes resulting in significant disinfection with minimal reduction in filtration ability of masks[(28)](https://paperpile.com/c/w8uMgO/lyRk).

&#x200B;

Standard protocols have been described for bleach bath disinfection of reusable respirators[(29)](https://paperpile.com/c/w8uMgO/CBC5). These could possibly be adapted as low tech, relatively low effort to disinfect batches of ‘single-use’ PPE

&#x200B;

Even without an established feasible and reliable method to actively disinfect PPE, ‘passive temporal disinfection’ could be considered. Stability testing of COVID-19 on various surfaces identified that no viable virus remained on plastic and stainless steel after 72 hours with shorter times to no viable virus on copper and plastic[(14)](https://paperpile.com/c/w8uMgO/Q7pv). A previous study on the survival of a surrogate coronavirus for SARS on PPE found that the virus was detectable for up to 24 hours after inoculation on N95 masks. Although a definitive safe time threshold where no viable virus remains has yet to be established, there will be a time when masks can be re-used without significant risk of COVID-19.

&#x200B;

**Conclusion**

Shortages of N95 FFRs and other PPE are likely in the very near future. Several methods have been successfully tested for decontamination of FFRs without degrading filtration ability or fit of these masks.

Feasibility and safety of decontamination methods has not been definitively established. Optimal methods are likely to vary with numerous factors including local preferences and resource availability. 

The time to start stockpiling used PPE is NOW while plans for how best to decontaminate and reuse these vital resources are finalised.

&#x200B;

References

1.  [Wang X, Pan Z, Cheng Z. Association between 2019-nCoV transmission and N95 respirator use. J Hosp Infect \[Internet\]. 2020 Mar 3; Available from: ](http://paperpile.com/b/w8uMgO/NCcE)[http://dx.doi.org/10.1016/j.jhin.2020.02.021](http://dx.doi.org/10.1016/j.jhin.2020.02.021)

2.  [Glen Mayhall C. Hospital Epidemiology and Infection Control. Lippincott Williams & Wilkins; 2012. 1600 p.](http://paperpile.com/b/w8uMgO/F8IG)

3.  [Bischoff WE, Swett K, Leng I, Peters TR. Exposure to influenza virus aerosols during routine patient care. J Infect Dis. 2013 Apr;207(7):1037–46.](http://paperpile.com/b/w8uMgO/peDV)

4.  [Website \[Internet\]. \[cited 2020 Mar 19\]. Available from: ](http://paperpile.com/b/w8uMgO/Ap93)[http://www.cdc.gov/flu/avianflu/h7n9-infection-control.htm](http://www.cdc.gov/flu/avianflu/h7n9-infection-control.htm)

5.  [Smith JD, MacDougall CC, Johnstone J, Copes RA, Schwartz B, Garber GE. Effectiveness of N95 respirators versus surgical masks in protecting health care workers from acute respiratory infection: a systematic review and meta-analysis. CMAJ. 2016 May 17;188(8):567–74.](http://paperpile.com/b/w8uMgO/9V6j)

6.  [Long Y, Hu T, Liu L, Chen R, Guo Q, Yang L, et al. Effectiveness of N95 respirators versus surgical masks against influenza: A systematic review and meta-analysis. J Evid Based Med \[Internet\]. 2020 Mar 13; Available from: ](http://paperpile.com/b/w8uMgO/Uh37)[http://dx.doi.org/10.1111/jebm.12381](http://dx.doi.org/10.1111/jebm.12381)

7.  [MacIntyre CR, Seale H, Dung TC, Hien NT, Nga PT, Chughtai AA, et al. A cluster randomised trial of cloth masks compared with medical masks in healthcare workers \[Internet\]. Vol. 5, BMJ Open. 2015. p. e006577–e006577. Available from: ](http://paperpile.com/b/w8uMgO/c8qV)[http://dx.doi.org/10.1136/bmjopen-2014-006577](http://dx.doi.org/10.1136/bmjopen-2014-006577)

8.  [Pillai SK, Beekmann SE, Babcock HM, Pavia AT, Koonin LM, Polgreen PM. Clinician Beliefs and Attitudes Regarding Use of Respiratory Protective Devices and Surgical Masks for Influenza. Health Secur. 2015 Jul;13(4):274–80.](http://paperpile.com/b/w8uMgO/UzaK)

9.  [Nemeth C, Laufersweiler D, Polander E, Orvis C, Harnish D, Morgan SE, et al. Preparing for an Influenza Pandemic: Hospital Acceptance Study of Filtering Facepiece Respirator Decontamination Using Ultraviolet Germicidal Irradiation. J Patient Saf \[Internet\]. 2020 Mar 12; Available from: ](http://paperpile.com/b/w8uMgO/ZJym)[http://dx.doi.org/10.1097/PTS.0000000000000600](http://dx.doi.org/10.1097/PTS.0000000000000600)

10.  [CDC. Coronavirus Disease 2019 (COVID-19) \[Internet\]. Centers for Disease Control and Prevention. 2020 \[cited 2020 Mar 20\]. Available from: ](http://paperpile.com/b/w8uMgO/AI9j)[https://www.cdc.gov/coronavirus/2019-ncov/hcp/respirators-strategy/crisis-alternate-strategies.html](https://www.cdc.gov/coronavirus/2019-ncov/hcp/respirators-strategy/crisis-alternate-strategies.html)

11.  [CDC - Recommended Guidance for Extended Use and Limited Reuse of N95 Filtering Facepiece Respirators in Healthcare Settings - NIOSH Workplace Safety and Health Topic \[Internet\]. 2020 \[cited 2020 Mar 20\]. Available from: ](http://paperpile.com/b/w8uMgO/w4gv)[https://www.cdc.gov/niosh/topics/hcwcontrols/recommendedguidanceextuse.html](https://www.cdc.gov/niosh/topics/hcwcontrols/recommendedguidanceextuse.html)

12.  [Bergman MS, Viscusi DJ, Zhuang Z, Palmiero AJ, Powell JB, Shaffer RE. Impact of multiple consecutive donnings on filtering facepiece respirator fit. Am J Infect Control. 2012 May;40(4):375–80.](http://paperpile.com/b/w8uMgO/xjSW)

13.  [Fisher EM, Noti JD, Lindsley WG, Blachere FM, Shaffer RE. Validation and application of models to predict facemask influenza contamination in healthcare settings. Risk Anal. 2014 Aug;34(8):1423–34.](http://paperpile.com/b/w8uMgO/O3sY)

14.  [van Doremalen N, Bushmaker T, Morris DH, Holbrook MG, Gamble A, Williamson BN, et al. Aerosol and Surface Stability of SARS-CoV-2 as Compared with SARS-CoV-1. N Engl J Med \[Internet\]. 2020 Mar 17; Available from: ](http://paperpile.com/b/w8uMgO/Q7pv)[http://dx.doi.org/10.1056/NEJMc2004973](http://dx.doi.org/10.1056/NEJMc2004973)

15.  [Casanova L, Rutala WA, Weber DJ, Sobsey MD. Coronavirus survival on healthcare personal protective equipment. Infect Control Hosp Epidemiol. 2010 May;31(5):560–1.](http://paperpile.com/b/w8uMgO/VQlR)

16.  [Carias C, Rainisch G, Shankar M, Adhikari BB, Swerdlow DL, Bower WA, et al. Potential demand for respirators and surgical masks during a hypothetical influenza pandemic in the United States. Clin Infect Dis. 2015 May 1;60 Suppl 1:S42–51.](http://paperpile.com/b/w8uMgO/y45K)

17.  [Institute of Medicine, Board on Health Sciences Policy, Committee on the Development of Reusable Facemasks for Use During an Influenza Pandemic. Reusability of Facemasks During an Influenza Pandemic: Facing the Flu. National Academies Press; 2006. 106 p.](http://paperpile.com/b/w8uMgO/fVdK)

18.  [Lindsley WG, Martin SB Jr, Thewlis RE, Sarkisian K, Nwoko JO, Mead KR, et al. Effects of Ultraviolet Germicidal Irradiation (UVGI) on N95 Respirator Filtration Performance and Structural Integrity. J Occup Environ Hyg. 2015;12(8):509–17.](http://paperpile.com/b/w8uMgO/QsMj)

19.  [Lore MB, Heimbuch BK, Brown TL, Wander JD, Hinrichs SH. Effectiveness of three decontamination treatments against influenza virus applied to filtering facepiece respirators. Ann Occup Hyg. 2012 Jan;56(1):92–101.](http://paperpile.com/b/w8uMgO/EeqM)

20.  [Mills D, Harnish DA, Lawrence C, Sandoval-Powers M, Heimbuch BK. Ultraviolet germicidal irradiation of influenza-contaminated N95 filtering facepiece respirators. Am J Infect Control. 2018 Jul;46(7):e49–55.](http://paperpile.com/b/w8uMgO/7CeT)

21.  [Viscusi DJ, Bergman MS, Eimer BC, Shaffer RE. Evaluation of five decontamination methods for filtering facepiece respirators. Ann Occup Hyg. 2009 Nov;53(8):815–27.](http://paperpile.com/b/w8uMgO/md1K)

22.  [Fisher EM, Shaffer RE. A method to determine the available UV-C dose for the decontamination of filtering facepiece respirators. J Appl Microbiol. 2011 Jan;110(1):287–95.](http://paperpile.com/b/w8uMgO/pq6X)

23.  [Kolata G. As Coronavirus Looms, a Hospital Begins Sterilizing Masks for Reuse \[Internet\]. 2020 \[cited 2020 Mar 21\]. Available from: ](http://paperpile.com/b/w8uMgO/qEkh)[https://www.nytimes.com/2020/03/20/health/coronavirus-masks-reuse.html](https://www.nytimes.com/2020/03/20/health/coronavirus-masks-reuse.html)

24.  [Fisher EM, Williams JL, Shaffer RE. Evaluation of Microwave Steam Bags for the Decontamination of Filtering Facepiece Respirators \[Internet\]. Vol. 6, PLoS ONE. 2011. p. e18585. Available from: ](http://paperpile.com/b/w8uMgO/TFwy)[http://dx.doi.org/10.1371/journal.pone.0018585](http://dx.doi.org/10.1371/journal.pone.0018585)

25.  [Heimbuch BK, Wallace WH, Kinney K, Lumley AE, Wu C-Y, Woo M-H, et al. A pandemic influenza preparedness study: use of energetic methods to decontaminate filtering facepiece respirators contaminated with H1N1 aerosols and droplets. Am J Infect Control. 2011 Feb;39(1):e1–9.](http://paperpile.com/b/w8uMgO/N2Qt)

26.  [Bergman MS, Viscusi DJ, Heimbuch BK, Wander JD, Sambol AR, Shaffer RE. Evaluation of Multiple (3-Cycle) Decontamination Processing for Filtering Facepiece Respirators \[Internet\]. Vol. 5, Journal of Engineered Fibers and Fabrics. 2010. p. 155892501000500. Available from: ](http://paperpile.com/b/w8uMgO/htkD)[http://dx.doi.org/10.1177/155892501000500405](http://dx.doi.org/10.1177/155892501000500405)

27.  [Viscusi DJ, Bergman MS, Novak DA, Faulkner KA, Palmiero A, Powell J, et al. Impact of three biological decontamination methods on filtering facepiece respirator fit, odor, comfort, and donning ease. J Occup Environ Hyg. 2011 Jul;8(7):426–36.](http://paperpile.com/b/w8uMgO/DM7f)

28.  [Heimbuch BK, Kinney K, Lumley AE, Harnish DA, Bergman M, Wander JD. Cleaning of filtering facepiece respirators contaminated with mucin and Staphylococcus aureus. Am J Infect Control. 2014 Mar;42(3):265–70.](http://paperpile.com/b/w8uMgO/lyRk)

29.  [Bessesen MT, Adams JC, Radonovich L, Anderson J. Disinfection of reusable elastomeric respirators by health care workers: a feasibility study and development of standard operating procedures. Am J Infect Control. 2015 Jun;43(6):629–34.](http://paperpile.com/b/w8uMgO/CBC5)

30.  [Salter WB, Kinney K, Wallace WH, Lumley AE, Heimbuch BK, Wander JD. Analysis of residual chemicals on filtering facepiece respirators after decontamination. J Occup Environ Hyg. 2010 Aug;7(8):437–45.](http://paperpile.com/b/w8uMgO/2kWr)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
(62 reacties met lagere score weggelaten)

=== THREAD by68o0 ===
SUBREDDIT: r/gout
DATUM: 2019-06-08  SCORE: 10  REACTIES: 14
TITEL: 16 year old struggling with gout, need help
POST (source_id=post):
Alright, here's the quick story so far:

After struggling with a herniated disk, I began feeling pain in my 2nd foot finger (the one nearest to the toe). At first I wrote it off as some kind of a side effect of maybe some painkillers I've been taking or something. A blood test or two later I found out it was gout. The first week or two I felt an immense burning in that finger, but after some time it went away. At this time this was the only gout site in my body, and there were no other signs of gout. After some time I began noticing symptoms in my other limbs. At the moment it's situated in my lower parts of the body (left knee, left heel, right heel, left finger and my hip bones). 
I've had a hip magnet resonance and it apparently shows some symptoms of inflammation, which could or could not be related to gout. At the moment the pain is the most severe in my left heel and knee. So severe in fact that I can't walk most of the time. 
I'm currently taking Indometacine and Nizon (a corticosteroid(is that how you spell it?)). It helps a little bit, but I still sometimes get sudden attacks. Also stretching my leg helps the heel pain.
The most baffling thing of this all is that my UA is  on the border between normal and not normal, but is still in the relatively normal, but just a bit higher than normal ranges. 
I have no idea what to do, I've been through a lot of doctors and medication, but it just doesn't seem to go away. I lost all my energy, I no longer feel young, even though I'm just 16, going to school is hell because of the pain, and I just have no hope left. I have came here to ask you guys/girls do you have any remedies that you do, except the usual diet, stay hydrated etc.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[eqe9mbn] (score 5, diepte 0) Allopurinol, Colchicine, Water.
[eqefrai] (score 5, diepte 0) You need to see a rheumatologist who is experienced with gout and up to date on the latest treatment recommendations.  A blood test is a snapshot in time but UA levels can fluctuate.  Also I believe different people process UA differently with some people tolerating higher levels and others needing lower levels to be symptom free.  

A good rheumatologist can confirm it's really gout and get you on some kind of management plan so that you aren't battling flare ups all the time.  It's not just an inconvenience.  The pain affects your overall physical activity as well as causes anxiety and depression.  You will avoid making plans because you don't know when you're going to have another flare up.  Months can turn into years and before you know it you'll have given up a lot of things.

Obviously a proper diet and healthy weight is beneficial but it is likely not enough.  FWIW my doctor told me my diet had "zero effect" on my gout. 

Good luck.
[eqdq64q] (score 4, diepte 1) Pretty sure the general advice is not to ice it. Ice helps crystals form, heat breaks them up. 

Definitely agree with upping your water. Soaking your feet in an epsom salt bath is good, too. Ibuprofen to relieve swelling. 

You could also try losing weight, if you have a few extra pounds.
[eqdv52q] (score 3, diepte 3) Yah. Ice numbs it so it doesn't feel like there is an issue, but could make it worse. I, too, started with ice, but it int advice I'd give to someone.
[eqdtg4s] (score 2, diepte 2) when I first got it, I used ice to remove the pain (ice numbs it). Now I know to use heat. A hot water bottle, electric blanket, etc. Keep it elevated.
[eqehzjy] (score 2, diepte 0) sorry to hear about what you are going through. 


a little bit of back story to help get my suggestions across and maybe inspire a little hope.


 i'm in my mid 30s and had my first flare up about 6 years ago.. suffered through about 6 MAJOR crippling flare ups since then, but never went on anything other than indomethacin as far as prescription drugs. that said, even with those crippling flare ups i personally do not want to be on any kind of long-term prescription drug. 


for the most part i abuse my diet and drink excessively, did back then and still do occasionally, even tho i am conscience to the consequences. that said, i'm a firm believer in lowering uric acid levels naturally. i was taking 1200mg of apple cider vinegar pills and 4800mg tart cherry pills daily for the longest time, along with ibuprofen all day long.. i still had that tingle feeling in my foot every day (i get it in the center of my foot and it spreads out to about 1/2 or more of my foot and swells up huge) but never had a full on attack for several months.


this was too much medicine for me, but in order to work (on my feet all day long usually) i had to take it. 


fast-foward to a few months ago i RAN OUT of apple cider pills for almost a week and was in between paychecks... an attack built up. it came on fast and severe, i could hardly walk at the end of the day. i scraped up some money and hobbled thru the store and purchased a bottle of apple cider pills, took some and came home and drank some straight up apple cider vinegar (gross, but desperate :P), and doubled up on my tart cherry pills, and took a few more apple cider pills before bed.


the next morning i woke up and the pain was GONE. straight up GONE. this completely sold me on the natural supplements. i now take 2 pills daily (sometimes if i start to feel a tingle i'll take another 2 at night). 1 apple cider vinegar pill at 1950mg and 1 tart cherry pill at 2400mg. 

here are links to the ones i use and i don't even have to take ibuprofen in insane amounts anymore!

tart cherry -- https://www.amazon.com/dp/B07G7HZ5VF/ref=cm_sw_r_tw_dp_U_x_p87-CbFBJM97G


apple cider vinegar -- https://www.amazon.com/dp/B07N1FPMH4/ref=cm_sw_r_tw_dp_U_x_t87-CbYR4TZXK


i would highly recommend ordering these and trying, it might take a few days to take effect, i know the apple cider breaks up the uric acid buildup and have heard that some people experience a slight INCREASE in pain during the breaking up process, but afterwards the relief it provides is worth it.


i really hope this works for you and others as well as it has for me and i hope you find the relief you deserve soon! i thought i was too young to have this issue but without a doubt i know you are and it pains me knowing someone so young is going through this but i want to assure you there is hope for relief.


full disclosure: i am also taking 50MG of full spectrum CBD oil daily, i'm not recommending this to you since you are 16 and also not even sure about the effects on gout, but i felt it proper to mention since it could technically be playing a role in my relief. 


best of luck to you and i hope you find what works for you soon.
[eqei1f9] (score 2, diepte 2) Hey /u/CommonMisspellingBot, just a quick heads up:  
Your spelling hints are really shitty because they're all essentially "remember the fucking spelling of the fucking word".

And your fucking delete function doesn't work. You're useless.

Have a nice day!

[^Save ^your ^breath, ^I'm ^a ^bot.](https://www.reddit.com/user/BooCMB/comments/9vnzpd/faq/)
[eqf6cwn] (score 2, diepte 1) Besides the pain during the breakup process, have you noticed any other side effects while taking these two pills? I can relate to your age and daily discomfort (not full on flares). I’ve also learned my body reacts well to cherry juice (with a few gassy moments) for my gout. Like most here, willing to try anything new.
[eqfsesw] (score 2, diepte 2) one thing i will point out is that i started with a lower dosage of ACV pills (2x 600mg) for several months before i found this larger quantity dosage. that said, i've never experienced any sort of side effect either way, just wanted to mention it since i've heard apple cider vinegar in general can be harsh on people's stomach. i think the pill form eliminates this issue but worth being aware of!


i will say however that your wallet will be much happier with the pills vs buying the very expensive and very tart actual liquid juice!
[eqexmf8] (score 2, diepte 0) There is a lot of information already in this thread of the regular recommendations so I will add ideas that may not be as main stream. First [potassium citrate](https://www.google.com/search?client=firefox-b-1-d&ei=7Nj7XISQA4-2tQWY96qQAw&q=potassum+citrate+gout&oq=potassum+citrate+gout&gs_l=psy-ab.3..35i304i39j0i13j0i8i13i30.3941.5794..6085...0.0..0.108.468.4j1......0....1..gws-wiz.......0i71j0i22i30._S9bBKPPQik) should be higher in the list of thing you can try. 

Next gut bacteria need to improve so that they can create short chain fatty acids [Butyrate](https://en.wikipedia.org/wiki/Butyrate). Fiber, we don't have much good fiber in our diets, that leads to loss of the [symbiotic relationship](https://mbio.asm.org/content/8/5/e00770-17.short) with beneficial gut bacteria. Basically AKK bacteria need to have food and they love fiber. 

The two subjects can consume many hours of reading and all the other advice can too but we all hope you find relief so let us know what works for you.

[edit; wording]
[eqib2ot] (score 1, diepte 2) Wow. Yeah the ice takes the pain away for sure, never knew it was bad for it in the long run. This is good to know. Thank you. And sorry OP for the misinformation regarding icing.
[eqei0id] (score 1, diepte 1) Hey, mrfyote, just a quick heads-up:  
**foward** is actually spelled **forward**. You can remember it by **begins with for-**.  
Have a nice day!

^^^^The ^^^^parent ^^^^commenter ^^^^can ^^^^reply ^^^^with ^^^^'delete' ^^^^to ^^^^delete ^^^^this ^^^^comment.
[eqexn3l] (score 1, diepte 1) **Butyrate**

Butyrate or butanoate is the traditional name for the conjugate base of butyric acid (also known as butanoic acid). The formula of the butyrate ion is C4H7O−2.

***

^[ [^PM](https://www.reddit.com/message/compose?to=kittens_from_space) ^| [^Exclude ^me](https://reddit.com/message/compose?to=WikiTextBot&message=Excludeme&subject=Excludeme) ^| [^Exclude ^from ^subreddit](https://np.reddit.com/r/gout/about/banned) ^| [^FAQ ^/ ^Information](https://np.reddit.com/r/WikiTextBot/wiki/index) ^| [^Source](https://github.com/kittenswolf/WikiTextBot)   ^]
^Downvote ^to ^remove ^| ^v0.28
[eqdebd1] (score 0, diepte 0) Try drinking tart cherry juice or get tart cherry capsules. Also, soaking your feet in warm Epsom salt water seems to help me out a bit. Diet is obviously huge. Maybe record what you eat, so when you have attacks you can check your record and try to pinpoint what your triggers are. Try and consume a gallon of water a day— it may seem excessive and tough to do but it’s only a little over 7 bottles of water. Just try and do one ever hour and twenty mins or so. I hope you can find some solutions. I thought I was young having it at 25. Be easy brother/sister.

Edit: AND ICE! When you get that tingly feeling, the early signs of a flare up, get that limb elevated and ice it for 25 mins. You would be surprised the level of relief it can provide.

=== THREAD fmob46 ===
SUBREDDIT: r/medicine
DATUM: 2020-03-21  SCORE: 9  REACTIES: 0
TITEL: Recycling of ‘single use’ PPE through time-delay or disinfection methods
POST (source_id=post):
**Thoughts on the below discussion would be appreciated. If this makes sense, please communicate to those in charge of local hospital policy.**

&#x200B;

**Suggestion:** 

Many hospitals will face PPE shortages in the coming weeks. Shortages of N95 filtering facemask respirators (FFRs) will be most impactful, but also standard masks, gowns and plastic face shields. Stockpiling of used PPE should be commenced NOW so that they will be available for re-use after disinfection. While using a mask that another has already used may be unappealing, it is probably preferable to no mask. 

&#x200B;

We could set up lidded buckets/ bins for USED, UN-SOILED N95 FFRs, standard masks, gowns and face shields in some areas in the department, then seal and label bags with the date. PPE could even be directly inspected for soiling, with discarding of soiled items, and placement of individual items in separate labelled ziplock bags.

&#x200B;

In the event of a complete PPE shortage, once these bags have been sealed for approx. 1 week, they could likely be considered "COIVD-19" free. The longer they are stored, the greater the confidence of no COVID-19 infectious risk and if we (hopefully) never need them they can be dumped. 

&#x200B;

In addition, various disinfection techniques have been tested for these PPE. There will soon be guidelines on practical, effective disinfection solutions which we can apply to the stockpile of PPE for recycling.

&#x200B;

**Summary of available literature****:**

&#x200B;

An analysis of the use of hygiene measures and personal protective equipment (PPE) during the early phase of spread of COVID-19 in January 2020 in Wuhan province of China compared healthcare worker infection rates in wards using different infection control precautions [(1)](https://paperpile.com/c/w8uMgO/NCcE). Three wards using ‘higher precautions’ of N95 masks and ‘frequent’ hand washing were retrospectively compared to three wards with ‘lower precautions’ of no masks and ‘occasional’ hand washing. 

&#x200B;

Despite a higher exposure odds ratio of 8.33 in the ‘higher precautions group’, this group had no infections in 278 workers compared to 10 infections in 217 in the ‘lower precautions’ group. Caution should be taken attributing the lower rates of infection solely to N95 masks, as the ‘lower precautions’ had an undefined lower rate of hand washing and presumably greater degree of face-touching in the absence of masks as a physical barrier or mental reminder. However, this will still contribute to demand for facemasks, particularly N95.

&#x200B;

Historically, influenza spread was believed to occur through droplets or contact with infected secretions[(2)](https://paperpile.com/c/w8uMgO/F8IG). Quantitative air sampling of healthcare facilities suggest that small airborne particles could contribute to influenza exposure[(3)](https://paperpile.com/c/w8uMgO/peDV). Surgical masks provide barrier protection from droplets, but do not prevent aerosolized spread of infection. 

&#x200B;

The CDC advised N95 masks when caring for novel influenza associated with severe disease[(4)](https://paperpile.com/c/w8uMgO/Ap93). However, it must be noted in meta-analyses and randomised trials N95 masks have not been shown to reduce influenza-like-illness compared to surgical masks in a healthcare setting [(5,6)](https://paperpile.com/c/w8uMgO/9V6j+Uh37). Ad hoc attempts at PPE, such as cloth face masks are likely to provide no benefit to prevent viral respiratory illness compared to no-mask[(7)](https://paperpile.com/c/w8uMgO/c8qV).

&#x200B;

A 2013 survey of the Infectious Diseases Society of America (IDSA) Emerging Infections Network (EIN) found that, among doctors involved planning for influenza protection, 9% believed influenza is ‘frequently’ transmitted by small-particle aerosols and 34% believed this occurred ‘occasionally’, with 52% considering aerosol transmission to occur rarely or never.

&#x200B;

When asked about PPE preferences during a severe pandemic scenario (associated with ≥1% mortality), 67% preferred N95 respirators for providing routine care for influenza patients[(8)](https://paperpile.com/c/w8uMgO/UzaK). For a “hypothetical setting where N95-level protection was recommended but there was a shortage of N95 respirators; the scenario included a circulating influenza strain with high mortality and no available vaccine”. In this scenario, the most-to-least endorsed strategies were: Extended use of N95 masks, reuse of N95 masks, use of Powered Air-purifying Respirators, use of surgical masks and use of elastomeric respirators. 

&#x200B;

A multi-site survey published in March 2020 of attitudes of hospital workers to options for FFRs in a high mortality influenza pandemic explored acceptance towards reuse of FFRs after UV light decontamination. It found that reuse of FFR after decontamination was preferable to reuse of FFR without decontamination which was preferable to no FFR. All sites had high (80%+) agreement that UV decontamination would mitigate FFR shortages in a severe pandemic [(9)](https://paperpile.com/c/w8uMgO/ZJym).

&#x200B;

The Centre for Disease control has specific recommendations for optimising facemask supply in a crisis such as the COVID-19 pandemic [(10)](https://paperpile.com/c/w8uMgO/AI9j). Need for mask usage should be reduced by rapid isolation of suspected infected patients. Consideration can be given to using stockpiled N95 masks beyond their shelf-life, although they may not function optimally. The use of surgical and N95 masks should be prioritised by activity type, with healthcare providers remaining 6 feet from symptomatic patients not requiring masks, and those going within 3 feet providing care wearing surgical masks if the patient is masked and wearing N95 masks if the patient is not masked. In addition, mask usage could be prioritized for those most at risk of complication of infection.

&#x200B;

Where supplies of N95 masks are depleted, the CDC provides recommendations on extended and limited reuse of N95 masks[(11)](https://paperpile.com/c/w8uMgO/w4gv). 

* **Extended** use refers to wearing a mask for multiple encounters with infected patients without removing the mask and would be recommended when caring for multiple patients with the same respiratory infection and patients are grouped in the same waiting area/ ward.
* **Reuse** refers to using the same mask for multiple encounters but removing ‘doffing’ it after each encounter and reapplying ‘donning’ it for the next encounter. This is commonly done for pathogens where contact transmission is not a concern.

&#x200B;

Extended use is favoured as it involves less touching of the mask and therefore less contact transmission risk. Length of use is generally dictated by contamination or the mask or practical issues, such as need to eat, rather than a maximum number of hours. A cleanable face shield worn over the N95 will reduce contamination and extend use time.

&#x200B;

Reuse is limited by recommendations to discard the mask after contact with a patient infected with a disease requiring contact precautions (such as COVID-19). Allowing for this, a face shield worn over the mask should extend it’s usability period. Between uses, it is suggested to hang used respirators in a designated storage area or keep them in a clean, breathable container such as a paper bag between uses. The CDC suggests masks should not be shared and only used by one individual. A study of the effect of multiple donnings on the facial fit of N95 masks has suggested that after 5 consecutive donnings the facial fit of the mask can be reduced[(12)](https://paperpile.com/c/w8uMgO/xjSW).

&#x200B;

Fisher et al estimated the influenza contamination level for the entire external surface of an FFR resulting from aerosols in a healthcare setting[(13)](https://paperpile.com/c/w8uMgO/O3sY). It ranged from 10-100,000 viruses, depending on different scenarios using airborne influenza concentrations published in the literature.

&#x200B;

An assessment of the stability of COVID-19 on different surfaces found COVID-19 is undetectable by 96 hours on cardboard, copper, plastic and stainless steel [(14)](https://paperpile.com/c/w8uMgO/Q7pv). A previous study on the survival of a surrogate coronavirus for SARS on PPE found that the virus was detectable for up to 24 hours after inoculation on N95 masks [(15)](https://paperpile.com/c/w8uMgO/VQlR).

&#x200B;

A recent pandemic simulation estimated that 7.3 billion N95 masks could be needed in the United States alone[(16)](https://paperpile.com/c/w8uMgO/y45K). The Institute of Medicine (IOM) projected in 2006 that a 6-week influenza pandemic would require 90 million N95 Filtering Facepiece Respirators (FFRs) [(17)](https://paperpile.com/c/w8uMgO/fVdK). The IOM considered the feasibility of reusing N95 masks, stating that any method decontaminating a disposable N95 must remove the pathogen, be harmless to the user, and not compromise the integrity of the various parts of the respirator. It determined at the time that no effective decontamination strategy existed. Since then, multiple methods of decontamination have been tested.

&#x200B;

**Decontamination methods**

1. Alcohols cannot be used as they remove the electrostatic charge from the filtration media, degrading the ability to filter particles.

&#x200B;

Other methods which have demonstrated utility include:

&#x200B;

**Ultraviolet Germicidal Irradiation (UVGI)** has been described in several studies[(18–21)](https://paperpile.com/c/w8uMgO/QsMj+EeqM+7CeT+md1K). In laboratory conditions, masks contaminated with influenza and soiled with mucin and sebum were exposed to 1 J/cmsq resulting in significant reductions in viable influenza virus in 12 of 15 masks models, equivalent to fully disinfecting masks with the highest level of influenza contamination in a healthcare setting predicted by Fisher et al[(13,20,22)](https://paperpile.com/c/w8uMgO/7CeT+O3sY+pq6X).

&#x200B;

This method is already in use for the COVID-19 pandemic in the university of Nebraska Medical centre[(23)](https://paperpile.com/c/w8uMgO/qEkh). Healthcare workers write their names on the masks before they use them, then place in paper bags when they are removed. The bags are brought to a UV light room for treatment at ‘three times the concentration of UV light needed to kill coronaviruses’ for 3-5 minutes. Masks are returned to bags with healthcare workers names on them.

Main benefits: Fast (1-20 minutes total), No chemical residue risk

Main Limitations: requires specialised UV equipment most hospitals don’t have.

&#x200B;

**Microwave Steam Bags (MSB)** are commercially available products marketed for disinfection of breastfeeding supplies, and use a standard home microwave. Use of MSB on N95 masks resulted in saturation of three mask models with hydrophilic layers, however three other mask models had a log 3 (99.9%) reduction in bacteriophage MS2[(24)](https://paperpile.com/c/w8uMgO/TFwy).  After 3 treatment cycles no significant change in filtration was identified.

&#x200B;

A similar study using microwave steam without a bag resulted in a log 4 (99.99%) reduction in H1N1 virus on 93% of samples and the authors recommended a standardised reservoir, such as these MSBs, would increase uniformity of steam coverage[(25)](https://paperpile.com/c/w8uMgO/N2Qt). Similar results were reported by Lore et al and Bergman et al with no deleterious effect of microwave generated steam on the filtration performance of N95 FFRs [(19,26)](https://paperpile.com/c/w8uMgO/htkD+EeqM). Both Bergman et al. and Viscusi et al. found fit of the FFR models used in their investigations to be unaffected by the use of microwave generated steam[(26,27)](https://paperpile.com/c/w8uMgO/DM7f+htkD).

Main Benefits: Easily accessible inexpensive materials, No caustic chemicals

Main Limitations: Needs 1 hour plus drying time

&#x200B;

**Other options include:**

* Bleach (Viscusi 2009)
* Autoclave (Lore 2015) (Viscusi 2011) -  autoclaving is highly destructive process for some FFR models
* Ethelene oxide gas (Viscusi 2009)
* Vaporised hydrogen dioxide (Viscusi 2011)

Cleaning is considered a necessary step prior to disinfection to ensure that soiling materials do not interfere with the decontamination process. Commercially available wipes have been shown to be effective for clearing mucin and S. Aureus from N95 masks, with hypochlorite containing wipes resulting in significant disinfection with minimal reduction in filtration ability of masks[(28)](https://paperpile.com/c/w8uMgO/lyRk).

&#x200B;

Standard protocols have been described for bleach bath disinfection of reusable respirators[(29)](https://paperpile.com/c/w8uMgO/CBC5). These could possibly be adapted as low tech, relatively low effort to disinfect batches of ‘single-use’ PPE.

Even without an established feasible and reliable method to actively disinfect PPE, ‘passive temporal disinfection’ could be considered. Stability testing of COVID-19 on various surfaces identified that no viable virus remained on plastic and stainless steel after 72 hours with shorter times to no viable virus on copper and plastic[(14)](https://paperpile.com/c/w8uMgO/Q7pv). A previous study on the survival of a surrogate coronavirus for SARS on PPE found that the virus was detectable for up to 24 hours after inoculation on N95 masks. Although a definitive safe time threshold where no viable virus remains has yet to be established, there will be a time when masks can be re-used without significant risk of COVID-19.

&#x200B;

**Conclusion**

Shortages of N95 FFRs and other PPE are likely in the very near future. Several methods have been successfully tested for decontamination of FFRs without degrading filtration ability or fit of these masks.

Feasibility and safety of decontamination methods has not been definitively established. Optimal methods are likely to vary with numerous factors including local preferences and resource availability. 

The time to start stockpiling used PPE is NOW while plans for how best to decontaminate and reuse these vital resources are finalised.

&#x200B;

References:

1.  [Wang X, Pan Z, Cheng Z. Association between 2019-nCoV transmission and N95 respirator use. J Hosp Infect \[Internet\]. 2020 Mar 3; Available from: ](http://paperpile.com/b/w8uMgO/NCcE)[http://dx.doi.org/10.1016/j.jhin.2020.02.021](http://dx.doi.org/10.1016/j.jhin.2020.02.021)

2.  [Glen Mayhall C. Hospital Epidemiology and Infection Control. Lippincott Williams & Wilkins; 2012. 1600 p.](http://paperpile.com/b/w8uMgO/F8IG)

3.  [Bischoff WE, Swett K, Leng I, Peters TR. Exposure to influenza virus aerosols during routine patient care. J Infect Dis. 2013 Apr;207(7):1037–46.](http://paperpile.com/b/w8uMgO/peDV)

4.  [Website \[Internet\]. \[cited 2020 Mar 19\]. Available from: ](http://paperpile.com/b/w8uMgO/Ap93)[http://www.cdc.gov/flu/avianflu/h7n9-infection-control.htm](http://www.cdc.gov/flu/avianflu/h7n9-infection-control.htm)

5.  [Smith JD, MacDougall CC, Johnstone J, Copes RA, Schwartz B, Garber GE. Effectiveness of N95 respirators versus surgical masks in protecting health care workers from acute respiratory infection: a systematic review and meta-analysis. CMAJ. 2016 May 17;188(8):567–74.](http://paperpile.com/b/w8uMgO/9V6j)

6.  [Long Y, Hu T, Liu L, Chen R, Guo Q, Yang L, et al. Effectiveness of N95 respirators versus surgical masks against influenza: A systematic review and meta-analysis. J Evid Based Med \[Internet\]. 2020 Mar 13; Available from: ](http://paperpile.com/b/w8uMgO/Uh37)[http://dx.doi.org/10.1111/jebm.12381](http://dx.doi.org/10.1111/jebm.12381)

7.  [MacIntyre CR, Seale H, Dung TC, Hien NT, Nga PT, Chughtai AA, et al. A cluster randomised trial of cloth masks compared with medical masks in healthcare workers \[Internet\]. Vol. 5, BMJ Open. 2015. p. e006577–e006577. Available from: ](http://paperpile.com/b/w8uMgO/c8qV)[http://dx.doi.org/10.1136/bmjopen-2014-006577](http://dx.doi.org/10.1136/bmjopen-2014-006577)

8.  [Pillai SK, Beekmann SE, Babcock HM, Pavia AT, Koonin LM, Polgreen PM. Clinician Beliefs and Attitudes Regarding Use of Respiratory Protective Devices and Surgical Masks for Influenza. Health Secur. 2015 Jul;13(4):274–80.](http://paperpile.com/b/w8uMgO/UzaK)

9.  [Nemeth C, Laufersweiler D, Polander E, Orvis C, Harnish D, Morgan SE, et al. Preparing for an Influenza Pandemic: Hospital Acceptance Study of Filtering Facepiece Respirator Decontamination Using Ultraviolet Germicidal Irradiation. J Patient Saf \[Internet\]. 2020 Mar 12; Available from: ](http://paperpile.com/b/w8uMgO/ZJym)[http://dx.doi.org/10.1097/PTS.0000000000000600](http://dx.doi.org/10.1097/PTS.0000000000000600)

10.  [CDC. Coronavirus Disease 2019 (COVID-19) \[Internet\]. Centers for Disease Control and Prevention. 2020 \[cited 2020 Mar 20\]. Available from: ](http://paperpile.com/b/w8uMgO/AI9j)[https://www.cdc.gov/coronavirus/2019-ncov/hcp/respirators-strategy/crisis-alternate-strategies.html](https://www.cdc.gov/coronavirus/2019-ncov/hcp/respirators-strategy/crisis-alternate-strategies.html)

11.  [CDC - Recommended Guidance for Extended Use and Limited Reuse of N95 Filtering Facepiece Respirators in Healthcare Settings - NIOSH Workplace Safety and Health Topic \[Internet\]. 2020 \[cited 2020 Mar 20\]. Available from: ](http://paperpile.com/b/w8uMgO/w4gv)[https://www.cdc.gov/niosh/topics/hcwcontrols/recommendedguidanceextuse.html](https://www.cdc.gov/niosh/topics/hcwcontrols/recommendedguidanceextuse.html)

12.  [Bergman MS, Viscusi DJ, Zhuang Z, Palmiero AJ, Powell JB, Shaffer RE. Impact of multiple consecutive donnings on filtering facepiece respirator fit. Am J Infect Control. 2012 May;40(4):375–80.](http://paperpile.com/b/w8uMgO/xjSW)

13.  [Fisher EM, Noti JD, Lindsley WG, Blachere FM, Shaffer RE. Validation and application of models to predict facemask influenza contamination in healthcare settings. Risk Anal. 2014 Aug;34(8):1423–34.](http://paperpile.com/b/w8uMgO/O3sY)

14.  [van Doremalen N, Bushmaker T, Morris DH, Holbrook MG, Gamble A, Williamson BN, et al. Aerosol and Surface Stability of SARS-CoV-2 as Compared with SARS-CoV-1. N Engl J Med \[Internet\]. 2020 Mar 17; Available from: ](http://paperpile.com/b/w8uMgO/Q7pv)[http://dx.doi.org/10.1056/NEJMc2004973](http://dx.doi.org/10.1056/NEJMc2004973)

15.  [Casanova L, Rutala WA, Weber DJ, Sobsey MD. Coronavirus survival on healthcare personal protective equipment. Infect Control Hosp Epidemiol. 2010 May;31(5):560–1.](http://paperpile.com/b/w8uMgO/VQlR)

16.  [Carias C, Rainisch G, Shankar M, Adhikari BB, Swerdlow DL, Bower WA, et al. Potential demand for respirators and surgical masks during a hypothetical influenza pandemic in the United States. Clin Infect Dis. 2015 May 1;60 Suppl 1:S42–51.](http://paperpile.com/b/w8uMgO/y45K)

17.  [Institute of Medicine, Board on Health Sciences Policy, Committee on the Development of Reusable Facemasks for Use During an Influenza Pandemic. Reusability of Facemasks During an Influenza Pandemic: Facing the Flu. National Academies Press; 2006. 106 p.](http://paperpile.com/b/w8uMgO/fVdK)

18.  [Lindsley WG, Martin SB Jr, Thewlis RE, Sarkisian K, Nwoko JO, Mead KR, et al. Effects of Ultraviolet Germicidal Irradiation (UVGI) on N95 Respirator Filtration Performance and Structural Integrity. J Occup Environ Hyg. 2015;12(8):509–17.](http://paperpile.com/b/w8uMgO/QsMj)

19.  [Lore MB, Heimbuch BK, Brown TL, Wander JD, Hinrichs SH. Effectiveness of three decontamination treatments against influenza virus applied to filtering facepiece respirators. Ann Occup Hyg. 2012 Jan;56(1):92–101.](http://paperpile.com/b/w8uMgO/EeqM)

20.  [Mills D, Harnish DA, Lawrence C, Sandoval-Powers M, Heimbuch BK. Ultraviolet germicidal irradiation of influenza-contaminated N95 filtering facepiece respirators. Am J Infect Control. 2018 Jul;46(7):e49–55.](http://paperpile.com/b/w8uMgO/7CeT)

21.  [Viscusi DJ, Bergman MS, Eimer BC, Shaffer RE. Evaluation of five decontamination methods for filtering facepiece respirators. Ann Occup Hyg. 2009 Nov;53(8):815–27.](http://paperpile.com/b/w8uMgO/md1K)

22.  [Fisher EM, Shaffer RE. A method to determine the available UV-C dose for the decontamination of filtering facepiece respirators. J Appl Microbiol. 2011 Jan;110(1):287–95.](http://paperpile.com/b/w8uMgO/pq6X)

23.  [Kolata G. As Coronavirus Looms, a Hospital Begins Sterilizing Masks for Reuse \[Internet\]. 2020 \[cited 2020 Mar 21\]. Available from: ](http://paperpile.com/b/w8uMgO/qEkh)[https://www.nytimes.com/2020/03/20/health/coronavirus-masks-reuse.html](https://www.nytimes.com/2020/03/20/health/coronavirus-masks-reuse.html)

24.  [Fisher EM, Williams JL, Shaffer RE. Evaluation of Microwave Steam Bags for the Decontamination of Filtering Facepiece Respirators \[Internet\]. Vol. 6, PLoS ONE. 2011. p. e18585. Available from: ](http://paperpile.com/b/w8uMgO/TFwy)[http://dx.doi.org/10.1371/journal.pone.0018585](http://dx.doi.org/10.1371/journal.pone.0018585)

25.  [Heimbuch BK, Wallace WH, Kinney K, Lumley AE, Wu C-Y, Woo M-H, et al. A pandemic influenza preparedness study: use of energetic methods to decontaminate filtering facepiece respirators contaminated with H1N1 aerosols and droplets. Am J Infect Control. 2011 Feb;39(1):e1–9.](http://paperpile.com/b/w8uMgO/N2Qt)

26.  [Bergman MS, Viscusi DJ, Heimbuch BK, Wander JD, Sambol AR, Shaffer RE. Evaluation of Multiple (3-Cycle) Decontamination Processing for Filtering Facepiece Respirators \[Internet\]. Vol. 5, Journal of Engineered Fibers and Fabrics. 2010. p. 155892501000500. Available from: ](http://paperpile.com/b/w8uMgO/htkD)[http://dx.doi.org/10.1177/155892501000500405](http://dx.doi.org/10.1177/155892501000500405)

27.  [Viscusi DJ, Bergman MS, Novak DA, Faulkner KA, Palmiero A, Powell J, et al. Impact of three biological decontamination methods on filtering facepiece respirator fit, odor, comfort, and donning ease. J Occup Environ Hyg. 2011 Jul;8(7):426–36.](http://paperpile.com/b/w8uMgO/DM7f)

28.  [Heimbuch BK, Kinney K, Lumley AE, Harnish DA, Bergman M, Wander JD. Cleaning of filtering facepiece respirators contaminated with mucin and Staphylococcus aureus. Am J Infect Control. 2014 Mar;42(3):265–70.](http://paperpile.com/b/w8uMgO/lyRk)

29.  [Bessesen MT, Adams JC, Radonovich L, Anderson J. Disinfection of reusable elastomeric respirators by health care workers: a feasibility study and development of standard operating procedures. Am J Infect Control. 2015 Jun;43(6):629–34.](http://paperpile.com/b/w8uMgO/CBC5)

30.  [Salter WB, Kinney K, Wallace WH, Lumley AE, Heimbuch BK, Wander JD. Analysis of residual chemicals on filtering facepiece respirators after decontamination. J Occup Environ Hyg. 2010 Aug;7(8):437–45.](http://paperpile.com/b/w8uMgO/2kWr)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

