Loantrova – Loan Finder for Tamil Nadu
Bilingual Loan Discovery & Document Checklist Prototype

Website: https://loantrova.netlify.app
1. Problem Statement & Root Cause Analysis
People in Tamil Nadu need a simple way to find the loans they qualify for quickly and without signing up. Many borrowers miss out on eligible loans because scheme details are fragmented across multiple portals and require account registration.
Analysis Step	Finding
Why 1	Borrowers often do not know which loan schemes exist or whether they qualify.
Why 2	Scheme rules, limits, and checklists are spread across many separate websites.
Why 3	Each portal has distinct eligibility rules and frequently requires sign-up, causing drop-off. In a study of 500 farmers in Kanchipuram, 25% had not heard of government loan schemes [3].
Why 4	Existing tools are typically built for banks [1][2] or general welfare schemes [4] rather than individual loan seekers.
Why 5	No single, private tool brings Central, State, and bank loans together in both Tamil and English.
Root Cause	Lack of a borrower-friendly, no-sign-up place to compare all relevant loans side by side.
2. Objective
- Help users identify Central, Tamil Nadu, and bank loans they may qualify for in a few guided steps.
- Present required documents, official application links, and repayment estimates clearly for each loan.
- Provide a single, private English and Tamil interface without requiring account creation.
3. Proposed Solution & System Architecture
The prototype follows a four-stage client-side workflow designed to run on both desktop and mobile browsers without storing user details.

1. User Input

Users enter age, gender, community, occupation, annual family income, desired loan types, and credit-score band (CIBIL). Preset sample profiles (Farmer, Street vendor, BC student) allow quick exploration.

2. Eligibility Matcher

Evaluates the self-entered profile against encoded scheme rules covering occupation, community, age, income ceilings, and lender minimum credit scores.

3. Loan Engine

Organizes matching loans into three clear categories—Central, Tamil Nadu (State), and Bank—with category filter tabs and expandable benefit summaries.

4. Guided Output

Displays scheme benefits, verification dates, document checklists (with copy/share and print-ready checklist export), official website links, and a built-in EMI calculator.

Privacy & Guidance Note: The tool runs locally in the user's browser with no sign-up and no backend storage of inputs. Opening external links, sharing a checklist, or printing leaves the browser environment. Final loan approval, rates, and subsidy caps are decided solely by the bank or department.
4. Prototype & Testing Plan
Current Status: A working responsive web prototype is available at https://loantrova.netlify.app. It provides self-guided eligibility matching and document preparation rather than loan approval.

Planned Testing: Future evaluation will assess result clarity, ease of use, and loan relevance with students and farmers, followed by work on live data updates and expansion to additional states.

Testing is proposed and has not yet been conducted; no test results are claimed.
5. Expected Outcome & Conclusion
Loantrova reduces friction in loan discovery by turning scattered searches into one simple, private workflow in English and Tamil. Borrowers can quickly see potentially relevant loans, understand which documents to prepare before visiting a bank, and review official portal links in one place.
6. References
1. Akshatha DK et al. (2025). Loan Eligibility Assessment Using Machine Learning. IJFMR, 7(6).

2. Anand, M., Velu, A., and Whig, P. (2022). Prediction of Loan Behaviour with Machine Learning Models for Secure Banking. JCSE, 3(1).

3. Vikraman, A., and Vinuchakravarthi, V. (2026). Agricultural Credit Utilization and Repayment Patterns among Farmers in Kanchipuram District. Shanlax IJE, 14(2).

4. Sathana, S., and Vinitha, J. (2026). Tamil Nadu Government Scheme Recommendation System. EPRA IJMR, 12(3).

5. Loantrova Prototype: https://loantrova.netlify.app
