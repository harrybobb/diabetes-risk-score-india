import streamlit as st

st.set_page_config(page_title="Indian Diabetes Risk Predictor", layout="wide")

# ==========================================
# BLOCK 1: HEADER
# ==========================================
st.title("Type 2 Diabetes Mellitus Risk Predictor")
st.markdown("**Multi-Score Indian Screening Tool** — Integrates validated **IDRS**, **FINDRISC**, and **ADA** risk models")
st.caption("⚠️ Screening tool only, not a medical diagnosis. High risk requires confirmatory HbA1c / Fasting Plasma Glucose (FPG) testing.")
st.divider()

# ==========================================
# BLOCK 3: VALIDATED SCORING LOGIC (Hidden)
# ==========================================
def get_indian_bmi_category(bmi):
    # Asian Indian Consensus (Misra et al., 2009; used in Doddamani et al., 2021)
    if bmi < 18.5:
        return "Underweight"
    elif bmi < 23.0:
        return "Normal"
    elif bmi < 25.0:
        return "Overweight"
    else:
        return "Obese"

def calculate_idrs(age, sex, waist_cm, family, activity):
    """Indian Diabetes Risk Score (Mohan et al., CURES 2005). Max 100. High risk >= 60."""
    score = 0
    reasons = []

    if age >= 50:
        score += 30
        reasons.append(("Age ≥ 50 yrs", "+30 IDRS", "Non-modifiable"))
    elif age >= 35:
        score += 20
        reasons.append(("Age 35–49 yrs", "+20 IDRS", "Non-modifiable"))

    if sex == "Male":
        if waist_cm >= 100:
            score += 20
            reasons.append((f"Waist {waist_cm:.1f} cm (≥100 cm Male)", "+20 IDRS", "Modifiable"))
        elif waist_cm >= 90:
            score += 10
            reasons.append((f"Waist {waist_cm:.1f} cm (90–99 cm Male)", "+10 IDRS", "Modifiable"))
    else:
        if waist_cm >= 90:
            score += 20
            reasons.append((f"Waist {waist_cm:.1f} cm (≥90 cm Female)", "+20 IDRS", "Modifiable"))
        elif waist_cm >= 80:
            score += 10
            reasons.append((f"Waist {waist_cm:.1f} cm (80–89 cm Female)", "+10 IDRS", "Modifiable"))

    fam_map = {"None": 0, "One parent": 10, "Both parents": 20}
    fp = fam_map[family]
    if fp > 0:
        score += fp
        reasons.append((f"Family history: {family}", f"+{fp} IDRS", "Non-modifiable"))

    act_map = {
        "Vigorous work / exercise": 0,
        "Moderate exercise": 10,
        "Mild exercise": 20,
        "Sedentary / No exercise": 30,
    }
    ap = act_map[activity]
    if ap > 0:
        score += ap
        reasons.append((f"Activity: {activity}", f"+{ap} IDRS", "Modifiable"))

    tier = "High" if score >= 60 else ("Moderate" if score >= 30 else "Low")
    return score, tier, reasons

def calculate_findrisc(age, sex, bmi, waist_cm, activity, veg_daily, bp_meds, past_sugar, family):
    """Finnish Diabetes Risk Score (Lindström & Tuomilehto, 2003). Max 26. High risk >= 15."""
    score = 0
    if age > 64:
        score += 4
    elif age >= 55:
        score += 3
    elif age >= 45:
        score += 2

    if bmi > 30:
        score += 3
    elif bmi >= 25:
        score += 1

    if sex == "Male":
        if waist_cm > 102:
            score += 4
        elif waist_cm >= 94:
            score += 3
    else:
        if waist_cm > 88:
            score += 4
        elif waist_cm >= 80:
            score += 3

    if activity == "Sedentary / No exercise":
        score += 2
    if veg_daily == "Not every day":
        score += 1
    if bp_meds == "Yes":
        score += 2
    if past_sugar == "Yes":
        score += 5
    if family in ("One parent", "Both parents"):
        score += 5  # First-degree relative

    # Published 10-year T2DM risk percentages from FINDRISC
    if score > 20:
        return score, "Very High", "50% (1 in 2)", 50
    elif score >= 15:
        return score, "High", "33% (1 in 3)", 33
    elif score >= 12:
        return score, "Moderate", "17% (1 in 6)", 17
    elif score >= 7:
        return score, "Slightly Elevated", "4% (1 in 25)", 4
    else:
        return score, "Low", "1% (1 in 100)", 1

def calculate_ada(age, sex, gdm, family, bp_meds, activity, bmi):
    """American Diabetes Association Risk Test (Bang et al., 2009). Max 11. High risk >= 5."""
    score = 0
    if age >= 60:
        score += 3
    elif age >= 50:
        score += 2
    elif age >= 40:
        score += 1

    if sex == "Male":
        score += 1
    if sex == "Female" and gdm == "Yes":
        score += 1
    if family in ("One parent", "Both parents"):
        score += 1
    if bp_meds == "Yes":
        score += 1
    if activity == "Sedentary / No exercise":
        score += 1

    if bmi >= 40:
        score += 3
    elif bmi >= 30:
        score += 2
    elif bmi >= 25:
        score += 1

    tier = "High" if score >= 5 else "Low"
    return score, tier

# ==========================================
# BLOCK 2 (LEFT) & BLOCKS 4–5 (RIGHT)
# ==========================================
col1, col2 = st.columns([1.05, 1.15], gap="large")

with col1:
    st.subheader("Section 1: Basic Details")
    c1, c2 = st.columns(2)
    with c1:
        sex = st.radio("Sex", ["Male", "Female"], horizontal=True)
    with c2:
        age = st.number_input("Age (years)", min_value=18, max_value=100, value=42)

    c3, c4 = st.columns(2)
    with c3:
        height_cm = st.number_input("Height (cm)", min_value=120.0, max_value=220.0, value=170.0, step=0.5)
    with c4:
        weight_kg = st.number_input("Weight (kg)", min_value=30.0, max_value=180.0, value=74.0, step=0.5)

    bmi = weight_kg / ((height_cm / 100.0) ** 2)
    bmi_cat = get_indian_bmi_category(bmi)
    st.caption(f"Auto-calculated BMI: **{bmi:.1f} kg/m²** ({bmi_cat} — Indian cutoffs: Overweight ≥ 23, Obese ≥ 25)")

    st.subheader("Section 2: Body Measurement")
    st.caption("📏 Measure waist at **navel level**, standing upright, after a **normal breath out**.")
    waist_unit = st.radio("Waist unit", ["Centimeters (cm)", "Inches (in)"], horizontal=True)
    if waist_unit == "Inches (in)":
        waist_in = st.number_input("Waist circumference (inches)", min_value=20.0, max_value=65.0, value=36.0, step=0.5)
        waist_cm = waist_in * 2.54
        st.caption(f"Converted: **{waist_in:.1f} in = {waist_cm:.1f} cm**")
    else:
        waist_cm = st.number_input("Waist circumference (cm)", min_value=50.0, max_value=165.0, value=91.5, step=0.5)
        st.caption(f"Equivalent: **{waist_cm / 2.54:.1f} inches**")

    st.subheader("Section 3: Family & Medical History")
    family = st.selectbox("Family history of diabetes", ["None", "One parent", "Both parents"])
    past_sugar = st.selectbox("Past high blood sugar (any test / checkup)?", ["No", "Yes", "Never tested"])
    bp_meds = st.radio("Take BP medicine regularly?", ["No", "Yes"], horizontal=True)

    gdm = "No"
    if sex == "Female":
        gdm = st.radio("Gestational diabetes during pregnancy?", ["No", "Yes"], horizontal=True)

    st.subheader("Section 4: Lifestyle")
    activity = st.selectbox(
        "Physical activity",
        ["Vigorous work / exercise", "Moderate exercise", "Mild exercise", "Sedentary / No exercise"],
    )
    veg_daily = st.radio("Vegetables / fruits daily?", ["Every day", "Not every day"], horizontal=True)

    smoking = st.radio("Do you smoke (cigarettes / cigars / bidis)?", ["No", "Yes"], horizontal=True)
    smokes_per_week = 0
    if smoking == "Yes":
        smokes_per_week = st.number_input("How many per week?", min_value=1, max_value=300, value=14)

    drinking = st.radio("Do you drink alcohol?", ["No", "Yes"], horizontal=True)
    drink_freq, drink_litres = "None", 0.0
    if drinking == "Yes":
        d1, d2 = st.columns(2)
        with d1:
            drink_freq = st.selectbox("Drinking frequency", ["Occasionally", "1–2 days/week", "3–5 days/week", "Daily"])
        with d2:
            drink_litres = st.number_input("Approx. litres / week", min_value=0.1, max_value=25.0, value=1.0, step=0.1)

    calculate = st.button("Calculate Diabetes Risk", type="primary", use_container_width=True)

with col2:
    st.subheader("Result & Multi-Score Consensus")
    if calculate:
        idrs_score, idrs_tier, reasons = calculate_idrs(age, sex, waist_cm, family, activity)
        fin_score, fin_tier, fin_pct_label, fin_pct_num = calculate_findrisc(
            age, sex, bmi, waist_cm, activity, veg_daily, bp_meds, past_sugar, family
        )
        ada_score, ada_tier = calculate_ada(age, sex, gdm, family, bp_meds, activity, bmi)

        # Extra clinical flags (Doddamani et al. 2021 + Lifestyle)
        extra_flags = []
        if past_sugar == "Yes":
            extra_flags.append("History of high blood sugar (+5 FINDRISC — strong clinical predictor)")
        if bp_meds == "Yes":
            extra_flags.append("Regular BP medication (Hypertension — recommended IDRS enhancer, Doddamani 2021)")
        if sex == "Female" and gdm == "Yes":
            extra_flags.append("History of Gestational Diabetes (recommended IDRS enhancer, Doddamani 2021)")
        if bmi >= 23.0:
            extra_flags.append(f"Indian BMI {bmi:.1f} kg/m² ({bmi_cat}; Asian Indian cutoff ≥ 23)")
        if smoking == "Yes":
            extra_flags.append(f"Smoking ({smokes_per_week}/week — modifiable insulin-resistance amplifier)")
        if drinking == "Yes":
            extra_flags.append(f"Alcohol ({drink_freq}, {drink_litres:.1f} L/week — modifiable metabolic risk)")

        # Consensus Risk Classification
        high_votes = sum([idrs_score >= 60, fin_score >= 15, ada_score >= 5])
        if high_votes >= 2 or fin_score >= 15 or past_sugar == "Yes":
            overall_tier, color = "HIGH RISK", "red"
            test_rec = "Order **HbA1c + Fasting Plasma Glucose (FPG)** (or OGTT) and refer to a physician."
            life_rec = "Structured weight/waist reduction, low-glycemic Indian diet, 150+ min/week exercise, and smoking/alcohol cessation."
        elif high_votes == 1 or idrs_score >= 30 or fin_score >= 7:
            overall_tier, color = "MODERATE RISK", "orange"
            test_rec = "Schedule a **Fasting Plasma Glucose (FPG)** or **HbA1c** screening test."
            life_rec = "30–45 min brisk walking daily, daily vegetables/fruits, reduce refined carbs."
        else:
            overall_tier, color = "LOW RISK", "green"
            test_rec = "No urgent lab test required; re-screen in **1–3 years**."
            life_rec = "Maintain current physical activity, healthy waist circumference, and balanced diet."

        # BLOCK 4: RESULT
        st.markdown(f"## :{color}[{overall_tier}]")
        st.write(f"**Published 10-Year Diabetes Risk (FINDRISC):** **{fin_pct_label}**")
        st.progress(min(max(fin_pct_num * 2, 5), 100))

        m1, m2, m3 = st.columns(3)
        with m1:
            st.metric("IDRS (Indian)", f"{idrs_score} / 100", idrs_tier)
        with m2:
            st.metric("FINDRISC", f"{fin_score} / 26", fin_tier)
        with m3:
            st.metric("ADA Score", f"{ada_score} / 11", ada_tier)

        st.markdown("**Why this score? (IDRS Core Factors)**")
        if reasons:
            for label, pts, ftype in reasons:
                st.markdown(f"- {label}: **{pts}** *({ftype})*")
        else:
            st.markdown("- All 4 core IDRS factors are in the lowest-risk bracket.")

        if extra_flags:
            st.markdown("**Additional Clinical & Lifestyle Risk Enhancers:**")
            for flag in extra_flags:
                st.markdown(f"- {flag}")

        # BLOCK 5: NEXT STEP
        st.divider()
        st.subheader("Recommended Next Step")
        if overall_tier == "HIGH RISK":
            st.error(f"**Clinical Test:** {test_rec}\n\n**Lifestyle:** {life_rec}")
        elif overall_tier == "MODERATE RISK":
            st.warning(f"**Clinical Test:** {test_rec}\n\n**Lifestyle:** {life_rec}")
        else:
            st.success(f"**Clinical Test:** {test_rec}\n\n**Lifestyle:** {life_rec}")
    else:
        st.info("Fill in Sections 1–4 on the left and click **Calculate Diabetes Risk** to generate your IDRS, FINDRISC, and ADA assessment.")

st.divider()
with st.expander("Indian Research Evidence & Viva Notes"):
    st.markdown("""
    * **IDRS (Mohan et al., CURES, *JAPI* 2005):** Validated in Chennai; at cutoff ≥ 60, Sensitivity **72.5%**, Specificity **60.1%**.
    * **Pawar et al. (2017, Maharashtra, n = 763, *J Family Med Prim Care*):** Compared IDRS vs. FINDRISC. IDRS (> 60) had higher sensitivity (**78.95%**, specificity 56.14%, OR 4.79, CUI 0.54), whereas FINDRISC (> 15) had higher specificity (**89.66%**, sensitivity 55.26%, OR 10.70, CUI **0.86 — excellent**).
    * **Doddamani et al. (2021, Mysuru, South India, n = 160, *J Lab Physicians*):** Compared ADA, IDRS, and FINDRISC (prevalence 11.9%). Only **ADA (≥ 5)** showed a statistically significant difference between low- and high-risk subjects (*p* = 0.05, OR 2.70). Authors recommended adding **GDM** and **hypertension** to IDRS to improve sensitivity.
    * **Why Framingham (Wilson et al., 2007) is not scored here:** Derived in a middle-aged US white cohort; its high-performing Simple Clinical Model (AROC 0.85) requires lab tests (HDL, triglycerides, impaired fasting glucose), making it unsuitable for a non-invasive community screening form.
    """)
