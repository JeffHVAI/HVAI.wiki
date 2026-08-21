Live Mode Keyword → Pillbox Reference Table
The Live mode listener waits silently until a specific keyword or phrase is heard. Each keyword maps to exactly one pillbox — no accidental triggers, no fan-out.
IMPORTANT
Each keyword must be spoken naturally in conversation. The system does a substring match — partial phrases work (e.g. saying "CBC" is enough to trigger the CBC pillbox).
________________________________________
Patient Demographics
Pillbox Label	Trigger Keywords / Phrases
Patient Profile — Margaret Davis	hello mrs davis · hi mrs davis · good morning mrs davis · mrs davis
Update Patient Address	new address · moved to · i live at · my address is · living at
Update Phone Number	new phone number · call me at · my number is · phone changed · reach me at
Update Insurance	new insurance · switched insurance · covered by · policy number
________________________________________
Lab Orders
Pillbox Label	Trigger Keywords / Phrases
[LAB] CBC — Complete Blood Count	CBC · complete blood count
[LAB] CMP — Comprehensive Metabolic Panel	CMP · comprehensive metabolic · metabolic panel
[LAB] Acute Abdominal Lab Panel	lab panel · lipase · lactate · cbc cmp · order labs · blood work · run labs
[LAB] HbA1c	a1c · hba1c · hemoglobin a1c
[LAB] Lipid Panel	lipid panel · cholesterol · ldl · hdl · triglycerides
[LAB] TSH — Thyroid Function	tsh · thyroid · thyroid function
[LAB] Troponin / Cardiac Markers	troponin · bnp · ck-mb · cardiac markers
[LAB] Urinalysis & Culture	urinalysis · urine culture · ua and culture
[LAB] Coagulation Panel (INR/PT/PTT)	inr · prothrombin · coagulation panel
________________________________________
Imaging Orders
Pillbox Label	Trigger Keywords / Phrases
[RAD] CT Abdomen/Pelvis W/ IV Contrast	ct abdomen · ct abdomen and pelvis · ct with iv contrast · queue a ct · order a ct
[RAD] CT Chest — PE Protocol	ct chest · chest ct · pe protocol
[RAD] MRI — Select Region	mri · magnetic resonance
[RAD] Ultrasound — Abdominal	ultrasound · us abdomen · ruq ultrasound · pelvic ultrasound
[RAD] Chest X-Ray (PA/Lateral)	chest x-ray · cxr · portable cxr
[CARD] Transthoracic Echocardiogram	echo · echocardiogram · tte · cardiac echo
________________________________________
Medication & Prescriptions
Pillbox Label	Trigger Keywords / Phrases
[MED] Morphine 4 mg IV STAT	morphine · iv morphine · 4mg morphine
[MED] 1L Normal Saline IV Bolus	normal saline · saline bolus · 1l normal saline · iv fluids · iv hydration
[RX] Augmentin 875/125 mg PO BID × 7 days	augmentin · discharge prescription · discharge antibiotic
[MED] Metoprolol — Beta Blocker	metoprolol · lopressor · beta blocker · start beta blocker
[MED] Lisinopril — ACE Inhibitor	lisinopril · ace inhibitor · start lisinopril
[RX] Prescription Renewal	refill · renew · renewal · needs more · keep on
[MED] Discontinue Medication	discontinue · take her off · no longer needs · d/c the · hold the
________________________________________
Allergies
Pillbox Label	Trigger Keywords / Phrases
[ALLERGY] Add Allergy to Record	allergic to · allergy to · reaction to · hives from · rash from · anaphylaxis
[ALLERGY] Resolve / Remove Allergy	not allergic · no longer allergic · allergy resolved · tolerate it now
________________________________________
Vital Signs
Pillbox Label	Trigger Keywords / Phrases
[VITALS] Blood Pressure	blood pressure is · bp is · pressure of · systolic
[VITALS] Heart Rate	heart rate is · pulse is · bpm is
[VITALS] Temperature	temperature is · temp is · febrile · afebrile · fever of
[VITALS] O₂ Saturation	oxygen saturation · spo2 · o2 sat · saturation is
________________________________________
Diagnosis / Problem List
Pillbox Label	Trigger Keywords / Phrases
[DX] Diverticulitis of Sigmoid Colon (K57.32)	diverticulitis · sigmoid diverticulitis · acute diverticulitis
[DX] Hypertension (I10)	hypertension · high blood pressure · htn
[DX] Type 2 Diabetes Mellitus (E11)	diabetes · type 2 diabetes · dm2 · t2dm
[DX] Update Problem List	diagnosed with · new diagnosis · assessment is · confirmed diagnosis
________________________________________
CDS Alert Override
Pillbox Label	Trigger Keywords / Phrases
[WARN] Contrast Alert Override	override renal alert · override contrast warning · override alert · saline bolus complete
________________________________________
Note Sign-Off
Pillbox Label	Trigger Keywords / Phrases
[NOTE] ED Attestation & Provider Sign-Off	attest note · sign note · sign and lock · lock note · provider sign-off · cosign
[NOTE] Update ED Course / Addendum	update ed course · addendum · pain controlled · reassessment at
________________________________________
Referrals
Pillbox Label	Trigger Keywords / Phrases
[REF] Surgical Consult	refer to surgery · surgical consult · general surgery
[REF] Gastroenterology Referral	gastroenterology · gi referral · refer to gi · colonoscopy referral
[REF] Cardiology Referral	cardiology · cardiologist · refer to cardiology
[REF] PCP Follow-Up — 48 Hours	follow up with pcp · primary care follow-up · follow up in 48
________________________________________
Procedures & Discharge
Pillbox Label	Trigger Keywords / Phrases
[PROC] Schedule Colonoscopy	colonoscopy · colonoscopy in 6 weeks
[PROC] IV Access — Peripheral Line	iv line · iv access · start an iv · place an iv · peripheral iv
[DISP] Finalize Discharge — Home (Routine)	finalize discharge · discharge home · send her home · discharge patient · ready to go home
________________________________________
Live Demo Test Script
Use this script to test the Live voice trigger system. Say each phrase naturally into the microphone:
Test 1 — Patient Identity:
"Good morning Mrs. Davis, it's good to see you today."
→ Expected: Patient Profile pillbox appears
Test 2 — Lab Order:
"Let's go ahead and order a CBC and a CMP."
→ Expected: CBC lab pillbox first, then CMP lab pillbox
Test 3 — Imaging:
"I'd like to queue a CT abdomen and pelvis with IV contrast."
→ Expected: CT Abdomen/Pelvis pillbox appears
Test 4 — Medication:
"Let's start her on a normal saline bolus and four milligrams of morphine."
→ Expected: Normal Saline pillbox, then Morphine pillbox
Test 5 — Diagnosis:
"My assessment is diverticulitis of the sigmoid colon."
→ Expected: Diverticulitis (K57.32) pillbox appears
Test 6 — Prescription:
"We'll send her home with Augmentin."
→ Expected: Augmentin Rx pillbox appears
Test 7 — Discharge:
"Go ahead and finalize discharge, she's ready to go home."
→ Expected: Discharge Disposition pillbox appears
Test 8 — Vital Signs:
"Blood pressure is 118 over 76."
→ Expected: Blood Pressure vitals pillbox appears
Test 9 — Referral:
"Let's get her a gastroenterology referral for follow-up."
→ Expected: GI Referral pillbox appears
Test 10 — Note Sign-Off:
"Alright, let's go ahead and attest the note."
→ Expected: ED Attestation pillbox appears
TIP
Silence is correct behavior. If a phrase doesn't contain a trigger keyword, no pillbox appears. This is by design — the system only responds to clinically meaningful keywords, not to all speech.
