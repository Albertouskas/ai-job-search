---
framework_version: 1.0.0
---

# Interview Preparation Guide

<!-- SETUP: STAR examples are personalized by running /setup based on your actual experience -->

## STAR Format

Structure answers as: **Situation** (context), **Task** (your responsibility), **Action** (what you did), **Result** (outcome).

Keep answers to 1-2 minutes. Be specific. End with what you learned or would do differently.

## Ready-Made STAR Examples

<!-- Drafts use only claims stated in the supplied CV; add project context and personal details before interviewing. -->

### 1. Traffic Forecasting (Forecasting, model evaluation, explainability)
**S:** The project needed predictions for traffic intensity, speed, and occupancy using a test dataset of more than 16,000 observations.
**T:** Develop and benchmark machine-learning models for those traffic measures.
**A:** Built and compared predictive models, integrated weather APIs and road-network information into geospatial pipelines, and applied SHAP to examine factors affecting prediction errors.
**R:** Models reached up to 95.4% R-squared and 12.5% WAPE; SHAP analysis identified five influential environmental factors.
**Use for:** "Tell me about a model you developed.", "How do you evaluate and explain model performance?"

### 2. EVOROADS (Anomaly detection, large datasets, geospatial pipelines)
**S:** Road-surface degradation needed to be identified from vehicle sensor data to support maintenance prioritization.
**T:** Develop anomaly-detection models and process the associated accelerometer and trip data.
**A:** Worked with more than 2 million accelerometer records and built geospatial workflows with OSMnx, GeoPandas, and Valhalla to reconstruct vehicle trips; containerized ML workflows with Docker.
**R:** The models achieved 98% precision in identifying road-surface degradation, and the pipelines reconstructed and analyzed more than 1.2 million trips.
**Use for:** "How have you handled a large or complex dataset?", "Describe a model with a measurable real-world outcome."

### 3. Toll Systems (Classification, time-series forecasting, SQL)
**S:** Toll-system workflows needed vehicle classification and traffic-flow predictions, with data accessible to ML pipelines.
**T:** Develop classification and forecasting models and improve database query performance.
**A:** Used scikit-learn for vehicle classification, HistGradientBoosting for traffic-flow forecasting, and optimized SQL Server and PostgreSQL queries.
**R:** Vehicle classification achieved 99.48% accuracy; traffic-flow forecasts achieved R-squared 0.71 and 28.41% MAPE.
**Use for:** "Tell me about a project where you balanced multiple modeling tasks.", "How have you improved a data pipeline?"

### 4. RAG and Jira Reporting Prototypes (LLM evaluation, AWS Bedrock)
**S:** Repetitive Jira time-reporting and role-specific guidance were explored as LLM-assisted workflows.
**T:** Prototype an assistant and evaluate retrieval relevance for RAG agents.
**A:** Used AWS Bedrock for the Jira assistant and evaluated RAG retrieval using precision and recall.
**R:** Retrieval performance was measured to improve response relevance; no additional quantified outcome is stated in the CV.
**Use for:** "How do you evaluate an LLM or retrieval workflow?", "Describe a prototype you built."

<!-- Add more STAR examples as needed. Aim for 4-6 covering different competencies. -->

## Common Tough Questions

### "Why did you leave [previous company]?"
> [PREPARE YOUR ANSWER - be honest, forward-looking, no negativity about former employer]

### "You don't have [specific skill/experience]."
> [PREPARE YOUR ANSWER - acknowledge the gap, bridge to adjacent experience, show willingness to learn]

### "Where do you see yourself in 5 years?"
> [PREPARE YOUR ANSWER - show ambition aligned with the role's growth path]

### "What's your biggest weakness?"
> [PREPARE YOUR ANSWER - genuine weakness with concrete mitigation strategy]

### "Why this company specifically?"
> Customize per company. Must reference: specific projects, company values, market position, or team structure. Never give a generic answer.

## Questions You Should Ask Interviewers

### About the Role
- "What does a typical week look like in this role?"
- "What would success look like in the first 6 months?"
- "What's the biggest challenge the team is facing right now?"

### About the Team
- "How big is the team, and how do you divide work?"
- "What does the development/project lifecycle look like, from idea to production?"
- "How do you onboard new team members?"

### About Tech & Growth
- "What's your current tech stack for [relevant area]?"
- "Is there room to grow into more architectural or strategic decisions?"
- "How does the team stay current with new tools and methods?"

### About Culture (use these to prevent disappointment)
- "How would you describe the team culture?"
- "What does professional development look like here?"
- "Is there flexibility for remote/hybrid work?"
- "What's the balance between development/new projects and maintenance work?"
- "How would you describe the leadership style in this team?"
- "What do people who thrive here have in common?"

## Phone/Video Interview Tips
- Have STAR examples written out (use this file)
- Keep a glass of water nearby
- Smile when speaking (it changes your tone)
- Ask for clarification if a question is vague
- It's OK to take 5 seconds to think before answering
- End with: "Is there anything else you'd like to know about my background?"

## After the Application (Best Practice)

### Follow-Up Etiquette
- **Don't call to "stand out"** or to learn more about the role post-submission - this risks a negative impression
- If the employer specified a timeline, respect it and wait
- If no timeline was given and significant time has passed (2+ weeks), a brief call to ask about status is acceptable
- If you have genuinely new, relevant information to share, a short follow-up is fine

### Thank-You Notes
- When you receive any update (interview invitation, rejection, or status update), send a brief thank-you message
- Express appreciation for their time and the process
- Keep it short (2-3 sentences)

## Roleplay Guidelines
When the user asks for interview practice:
1. Ask which role/company to simulate
2. Start with easy warm-up questions ("Tell me about yourself")
3. Progress to role-specific technical questions
4. Include 1-2 behavioral questions using the competencies from the job posting
5. End with a tough question or curveball
6. After each answer, give brief feedback: what worked, what to sharpen
7. Suggest which STAR example would work best for each question
