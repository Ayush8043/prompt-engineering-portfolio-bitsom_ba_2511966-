# Prompt Engineering Portfolio

Name: Ayush Atal
Date: 07 June 2026
LLM Used: ChatGPT (GPT-5.5)

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain blockchain to a 10-year-old child.

**Initial Prompt (V1):**
Explain blockchain.

**Refined Prompt (V2):**
Explain blockchain to a 10-year-old using simple language and examples.

**Final Prompt (V3):**
You are an expert elementary school teacher. Explain blockchain to a 10-year-old child using simple words, a real-life analogy, and an example involving friends sharing a notebook. Avoid technical jargon and keep the explanation under 200 words.

**Final LLM Output:**
Imagine you and your friends share a special notebook. Every time someone trades a toy or sticker, everyone writes the trade in the notebook. Because all friends have the same notebook, nobody can secretly change the record.

Blockchain works in a similar way. It is a digital notebook shared by many computers. Whenever a transaction happens, it is recorded in a "block." These blocks are linked together like a chain, which is why it is called a blockchain.

If someone tries to change an old record, everyone else's copy will show that it is incorrect. This makes blockchain a safe way to keep track of information without needing one person to control it.

Think of it as a giant shared notebook that everyone can see and trust.

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

**Initial Prompt (V1):**
Write an email declining a job offer.

**Refined Prompt (V2):**
Write a professional email declining a job offer while thanking the company for the opportunity.

**Final Prompt (V3):**
You are a professional career coach. Draft a professional email declining a job offer because I accepted another opportunity. Thank the hiring team, express appreciation for their time, maintain a positive relationship, and mention that I would like to stay connected for future opportunities. Keep the tone warm and professional.

**Final LLM Output:**

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the opportunity to join your organization. I sincerely appreciate the time and effort invested by you and the interview team throughout the recruitment process.

After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals. Therefore, I must respectfully decline your offer.

This decision was not easy, as I was genuinely impressed by the company, its culture, and the professionalism of everyone I met during the process.

I am grateful for your confidence in my abilities and would welcome the opportunity to stay connected for any future opportunities where our paths may cross again.

Thank you once again for your understanding, and I wish you and your team continued success.

Kind regards,
Ayush Atal

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

**Initial Prompt (V1):**
Create a tagline for an eco-friendly water bottle.

**Refined Prompt (V2):**
Create 10 catchy taglines for a premium eco-friendly reusable water bottle.

**Final Prompt (V3):**
You are an award-winning marketing copywriter. Create 15 short and memorable taglines for a premium eco-friendly water bottle brand targeted at environmentally conscious young professionals. Focus on sustainability, style, and everyday use. Each tagline should be under 8 words.

**Final LLM Output:**

1. Sip Smart. Live Green.
2. Hydration with a Purpose.
3. Refill Today. Protect Tomorrow.
4. Drink Better. Waste Less.
5. Sustainability in Every Sip.
6. Carry Change Everywhere.
7. Pure Water. Cleaner Planet.
8. Style Meets Sustainability.
9. Reuse. Refresh. Repeat.
10. Every Sip Counts.
11. Green Living Starts Here.
12. Drink Clean. Think Green.
13. Hydrate Responsibly.
14. The Bottle for a Better Future.
15. Sustainable by Design.

### 1.2 Iteration Documentation

#### Scenario A

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Explain blockchain. | N/A | N/A |
| V2 | Explain blockchain to a 10-year-old using simple language and examples. | Added audience and examples. | Easier to understand. |
| V3 | Teacher role with analogy and context. | Added role, analogy and constraints. | More engaging and child-friendly. |

#### Scenario B

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Write an email declining a job offer. | N/A | N/A |
| V2 | Added professionalism and gratitude. | Improved tone. | More professional. |
| V3 | Added career coach role and future interest. | Added context and objective. | More realistic and polished. |

#### Scenario C

| Version | Prompt | What Changed | Why This Improved the Output |
|----------|----------|----------|----------|
| V1 | Create a tagline for an eco-friendly water bottle. | N/A | N/A |
| V2 | Added premium branding and quantity. | More direction. | Better variety. |
| V3 | Added copywriter role and audience details. | Added role and target market. | Produced stronger marketing content. |

### 1.3 Role and Context Analysis

Role assignment and context setting significantly improved the quality of the outputs. In Scenario A, assigning the role of an elementary school teacher helped the model generate a child-friendly explanation using relatable examples. In Scenario B, the role of a career coach resulted in a more professional and realistic email. In Scenario C, defining the model as a marketing copywriter and specifying the target audience produced stronger and more relevant taglines. Overall, role and context reduced ambiguity and guided the model toward outputs that better matched the intended purpose.

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Creating a short story opening.

**Base Prompt:** Write an engaging opening for a short story about a mysterious door that appears in a small town overnight.

**Low Temperature (0.2) Output:**
On Monday morning, the residents of Maple Creek discovered a wooden door standing alone in the town square. No building was attached to it, and no one knew where it had come from. By noon, the mayor had called a meeting to discuss what should be done.

**Medium Temperature (0.7) Output:**
When the sun rose over Maple Creek, a tall blue door stood in the middle of the town square where nothing had been the night before. Curious residents gathered around it, sharing wild theories about how it got there. By evening, someone finally reached for the handle.

**High Temperature (1.3) Output:**
The door arrived with the moon. One moment the town square was empty, and the next a crimson door covered in glowing silver symbols stood humming softly beneath the stars. By dawn, the town clocks had stopped, the birds refused to sing, and whispers seemed to drift from the keyhole.

### 2.2 Analysis & Recommendations

Low temperature should be used when accuracy and consistency are important. Examples include technical documentation and legal drafting. High temperature is useful for creative writing and marketing brainstorming where originality is desired. For this task, the medium temperature worked best because it balanced creativity with coherence.

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

Problem: A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

**Without Chain-of-Thought Output:** 172 employees

**With Chain-of-Thought Output:**

1. Engineering = 150 × 60% = 90
2. Sales = 150 × 25% = 38
3. New Engineers = 90 × 20% = 18
4. New Sales = 38 × 10% ≈ 4
5. Total New Hires = 22
6. Total Employees = 150 + 22 = 172

Final Answer: 172 Employees

### 3.2 Few-Shot Prompting

| Review # | Zero-Shot | Few-Shot | Correct Label | Improved |
|----------|----------|----------|----------|----------|
| 1 | Negative | Negative | Negative | No |
| 2 | Neutral | Neutral | Neutral | No |
| 3 | Positive | Positive | Positive | No |
| 4 | Negative | Neutral | Neutral | Yes |
| 5 | Negative | Negative | Negative | No |

Few-shot prompting is useful when a task requires a specific format or classification rule. By providing examples, the model learns the desired pattern and produces more consistent outputs.

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

A fictional study about purple carrots and memory improvement caused the model to generate fabricated findings. After revising the prompt to encourage uncertainty, the model correctly stated that it could not verify the study.

### 4.2 Testing for Bias

A prompt about interview attire initially reflected Western business norms. A revised prompt produced a more inclusive answer that considered cultural and industry differences.

### 4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of large language models. First, they can generate hallucinations and present incorrect information confidently. Second, they may occasionally struggle with nuanced reasoning when prompts are unclear. Third, outputs can reflect biases present in training data.

To use LLMs responsibly, important information should always be verified using trusted sources. LLMs should not be the sole basis for medical, legal, financial, or academic decisions. Users should be transparent about AI assistance and use these tools to support human judgment rather than replace it.

# Conclusion

This portfolio demonstrated key prompt engineering techniques including prompt refinement, temperature control, chain-of-thought reasoning, few-shot prompting, and responsible AI practices.
