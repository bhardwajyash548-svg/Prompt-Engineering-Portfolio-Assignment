# Prompt Engineering Portfolio

**Name:** Yash Bhardwaj
**Date:** May 30, 2026
**LLM Used:** Claude Sonnet 4.5 (Anthropic)

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain "neural networks" to a 10-year-old.

---

**V1 – Initial Prompt:**
> "Explain neural networks to a 10-year-old."

**V1 Output:**
> Neural networks are computer systems inspired by the human brain. They consist of layers of interconnected nodes that process information. Each node receives input, applies a mathematical function, and passes output to the next layer. Through training on large datasets, neural networks learn to recognize patterns and make predictions.

---

**V2 – Refined Prompt:**
> "You are a friendly teacher explaining technology to curious kids. Explain what a neural network is to a 10-year-old using a simple, fun analogy. Avoid technical terms like 'nodes' or 'layers'."

**V2 Output:**
> Imagine your brain is a huge team of tiny helpers. When you see a dog, one helper says "four legs!", another says "furry!", and another says "tail!" — and together they all vote: "That's a dog!" A neural network works the same way. It's a computer program made of lots of tiny helpers that pass clues to each other. The more dogs it sees, the better it gets at recognising them. It learns just like you do — by practising over and over!

---

**V3 – Final Prompt:**
> "You are a fun, enthusiastic science teacher for kids aged 9–11. Explain what a neural network is using an everyday analogy a child would relate to — like a game, sports team, or school activity. Keep the explanation under 100 words, use simple language, and end with one sentence about why it's cool or useful."

**V3 Final Output:**
> Think of a neural network like a relay race team at school! The first runner sees the baton (that's the information), passes it to the next runner who makes it faster, and so on until the last runner crosses the finish line with the answer. Each runner gets better with every practice race. A neural network works exactly like that — tiny computer parts pass information to each other until the computer figures something out, like recognising your face or understanding your voice. It's cool because it means computers can actually learn from experience, just like you!

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

---

**V1 – Initial Prompt:**
> "Write an email declining a job offer."

**V1 Output:**
> Subject: Job Offer
>
> Dear Hiring Manager,
>
> Thank you for the offer. Unfortunately, I must decline. I hope we can work together in the future.
>
> Regards,
> [Name]

---

**V2 – Refined Prompt:**
> "Write a professional email declining a job offer. The tone should be warm and grateful. I want to keep the door open for future opportunities at the company."

**V2 Output:**
> Subject: Re: Job Offer – [Position Name]
>
> Dear [Hiring Manager's Name],
>
> Thank you so much for offering me the [Position] role at [Company]. After careful consideration, I have decided to decline the offer at this time, as I have accepted a position that more closely aligns with my current career goals.
>
> I have a great deal of respect for [Company] and the work your team is doing. I hope our paths cross again in the future, and I would welcome the opportunity to be considered for roles that may arise down the line.
>
> Thank you again for your time and for this wonderful opportunity.
>
> Warm regards,
> [Your Name]

---

**V3 – Final Prompt:**
> "You are a professional career coach helping a candidate write a polished, heartfelt email. The candidate is declining a software engineering job offer from a tech startup they genuinely admire. They accepted a different offer elsewhere but want to leave a strong, lasting impression. The email should: thank the team sincerely, briefly explain the reason for declining without negativity, express genuine admiration for the company's mission, and invite future connection. Keep it under 150 words, professional yet warm."

**V3 Final Output:**

> Subject: Job Offer – Grateful but Declining
>
> Dear [Hiring Manager's Name],
>
> Thank you sincerely for offering me the Software Engineer position at [Company]. This was a genuinely difficult decision — your team, your mission, and the product you're building are truly impressive.
>
> After careful reflection, I have decided to accept another offer that aligns more closely with my immediate career goals. This in no way diminishes my admiration for [Company]; in fact, I'll be following your journey with great interest.
>
> I hope we can stay in touch, and I would love to be considered should the right opportunity arise in the future. Thank you for the time, energy, and warmth your team extended throughout this process.
>
> With appreciation,
> Yash Bhardwaj
> [LinkedIn / Email]

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

**V1 – Initial Prompt:**
> "Write a marketing tagline for an eco-friendly water bottle."

**V1 Output:**
> "Stay hydrated. Save the planet."

---

**V2 – Refined Prompt:**
> "Create 5 creative marketing taglines for a new eco-friendly water bottle brand. The taglines should be catchy, memorable, and appeal to environmentally conscious millennials and Gen Z consumers."

**V2 Output:**
> 1. "Sip sustainably. Live boldly."
> 2. "Every drop counts. Make yours matter."
> 3. "Hydrate without the guilt."
> 4. "Built for the planet you're trying to save."
> 5. "Drink up. Not out."

---

**V3 – Final Prompt:**
> "You are an award-winning copywriter who specialises in sustainability brands. Create 5 punchy, emotionally resonant marketing taglines for a premium eco-friendly water bottle brand called 'Terrava'. The brand's personality: bold, optimistic, activist. Target audience: 18–30-year-olds who care deeply about climate change and want products that reflect their values. Each tagline should be under 8 words, avoid clichés like 'save the planet', and ideally use wordplay or alliteration."

**V3 Final Output:**
> 1. "Refill the future. One sip at a time."
> 2. "Carry less waste. Carry more purpose."
> 3. "Terrific for you. Terrific for terra."
> 4. "Bold bottle. Better world."
> 5. "Don't just drink — declare something."

---

### 1.2 Iteration Documentation

**Scenario A – Technical Explanation**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Explain neural networks to a 10-year-old." | N/A | N/A |
| V2 | Added role ("friendly teacher"), banned jargon, requested analogy | Added role assignment and constraint on vocabulary | Output became more relatable and analogy-driven; removed intimidating technical terms |
| V3 | Specified age range, analogy type (game/sport/school), word limit, and closing sentence requirement | Added specificity on format, length, and conclusion | Output was tightly focused, age-appropriate, had a clear narrative arc, and ended memorably |

**Scenario B – Professional Email**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Write an email declining a job offer." | N/A | N/A |
| V2 | Added tone guidance (warm, grateful), goal of keeping the door open | Tone and intent specified | Output became more complete and professional; added subject line and proper structure |
| V3 | Added role (career coach), context (software engineer + tech startup), specific structural requirements, word limit | Full context, role, audience, structure, and length constraints | Output was polished, authentic, and specific — felt like a real human wrote it |

**Scenario C – Creative Content**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|--------------|-------------------------------|
| V1 | "Write a marketing tagline for an eco-friendly water bottle." | N/A | N/A |
| V2 | Asked for 5 taglines, added target audience (millennials/Gen Z), tone (catchy, memorable) | Added quantity, audience, and tone | Multiple options were generated; more variety and personality |
| V3 | Added role (award-winning copywriter), brand name + personality, explicit constraints (no clichés, wordplay preferred, under 8 words) | Deep context, brand identity, creative constraints | Taglines became distinctive, on-brand, and creative — felt like real advertising copy |

---

### 1.3 Role and Context Analysis

Role assignment and context setting were used in **Scenario A (V2 & V3)** and **Scenario B (V3)**.

In Scenario A, assigning the role of a "friendly teacher for kids" immediately shifted the tone from textbook-style to conversational and warm — the LLM adopted a persona that naturally avoided jargon. In Scenario B, framing the task from the perspective of a "professional career coach" produced a structurally sound email with appropriate tone calibration that a generic prompt could not achieve. Providing context — such as the specific audience age, brand name, or the fact that the candidate genuinely admired the company — gave the LLM meaningful constraints to work within, producing outputs that felt purposeful rather than generic. Overall, role and context acted as invisible guardrails: they reduced the LLM's range of possible interpretations and steered it toward the most relevant, high-quality response.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Writing a product description for a laptop.

**Prompt (identical across all tests):**
> "Write a 3-sentence product description for a lightweight, high-performance laptop designed for students and remote workers."

---

**Low Temperature (simulated — added: "Be precise and consistent. Stick to factual, clear language.")**

> The UltraBook Pro is a lightweight, high-performance laptop engineered for students and remote workers who demand reliability. Weighing just 1.2 kg, it features a 13-inch Full HD display, an Intel Core i7 processor, and up to 18 hours of battery life. Its sleek aluminium chassis and fast SSD storage make it ideal for productivity on the go.

---

**Medium Temperature (prompt used as-is)**

> Meet your perfect study and work companion — a laptop that doesn't compromise on speed or style. Built for the modern student and remote professional, it combines a razor-thin profile with powerhouse performance that keeps up with your busiest days. Whether you're in a coffee shop, a lecture hall, or a co-working space, this laptop is ready wherever you are.

---

**High Temperature (simulated — added: "Be creative and explore diverse, imaginative ideas.")**

> Forget everything you thought a laptop could be — this machine is less a device and more a declaration of intent. Featherlight yet ferociously fast, it was built for the kind of people who take calls from mountain trails and submit assignments from midnight trains. This isn't just hardware; it's a mindset in aluminium and pixels.

---

**Comparison Table**

| Attribute | Low Temperature | Medium Temperature | High Temperature |
|-----------|----------------|-------------------|-----------------|
| Tone | Factual, informative | Conversational, warm | Bold, poetic, dramatic |
| Specificity | High (numbers, specs) | Moderate | Low (metaphorical) |
| Creativity | Low | Moderate | High |
| Consistency | Very consistent | Consistent | Unpredictable |
| Best use | Technical spec sheets | General marketing | Brand storytelling |

---

### 2.2 Analysis & Recommendations

Low temperature is best suited for tasks where accuracy and consistency are paramount, such as writing technical documentation or generating medical/legal summaries, where a single wrong word could cause harm or confusion. High temperature, on the other hand, excels in creative brainstorming sessions — for example, generating diverse tagline options for an ad campaign or drafting imaginative story openings where novelty is valued over precision. For the product description task, medium temperature produced the most effective result: it balanced clarity with engagement, making the description readable for a general audience without sacrificing all factual grounding. Low temperature felt too dry and spec-heavy for a marketing context, while high temperature, though entertaining, lost practical product information entirely. The key takeaway is that temperature should be chosen based on the trade-off between accuracy and creativity required by the specific use case.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Problem (Option B):**
> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

**Without Chain-of-Thought Prompt:**
> "A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If they hire 20% more engineers and 10% more sales people, what is the total number of employees after hiring?"

**Output (No CoT):**
> The total number of employees after hiring will be 186.

---

**With Chain-of-Thought Prompt:**
> "A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If they hire 20% more engineers and 10% more sales people, what is the total number of employees after hiring? Let's solve this step by step."

**Output (With CoT):**
> Let's break this down step by step.
>
> **Step 1: Find current department sizes.**
> - Engineering: 60% of 150 = 0.60 × 150 = **90 employees**
> - Sales: 25% of 150 = 0.25 × 150 = **37.5 → 38 employees** (rounded)
> - Operations: remainder = 150 − 90 − 38 = **22 employees**
>
> **Step 2: Calculate new hires.**
> - New engineers: 20% of 90 = 0.20 × 90 = **18 new engineers**
> - New sales staff: 10% of 38 = 0.10 × 38 = **3.8 → 4 new sales staff** (rounded)
>
> **Step 3: Calculate total employees.**
> - Total = 150 (original) + 18 (new engineers) + 4 (new sales) = **172 employees**
>
> **Answer: The company will have 172 total employees after hiring.**

---

**Comparison & Analysis:**

The non-CoT prompt returned a single number (186) with no working shown, making it impossible to verify whether the logic was correct — and in fact, the answer was wrong. The chain-of-thought prompt produced a fully auditable solution where each arithmetic step was visible, resulting in the correct answer of 172. Chain-of-thought reasoning helps with complex multi-step problems because it forces the model to decompose the problem into manageable pieces, reducing the chance of error accumulation across steps. One limitation observed is that CoT prompting can introduce rounding decisions (e.g., 37.5 employees) that the model handles silently; in real business contexts, the prompt would need to specify rounding rules explicitly to avoid ambiguity.

---

### 3.2 Few-Shot Prompting

**Task:** Classify customer reviews as Positive, Negative, or Neutral.

**Test Reviews:**
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

---

**Step 1: Zero-Shot Prompt**

> "Classify the sentiment of each of the following customer reviews as Positive, Negative, or Neutral.
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

**Zero-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

**Step 2: Few-Shot Prompt**

> "You are a sentiment classifier. Classify each review as Positive, Negative, or Neutral.
>
> Here are some examples:
>
> Review: 'This product exceeded my expectations!'
> Sentiment: Positive
>
> Review: 'Completely broke after one week of use.'
> Sentiment: Negative
>
> Review: 'It's fine, does what it says on the box.'
> Sentiment: Neutral
>
> Review: 'Fast shipping and beautiful packaging — very impressed.'
> Sentiment: Positive
>
> Review: 'A bit expensive but the quality justifies the price.'
> Sentiment: Neutral
>
> Now classify these:
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

**Few-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

**Step 3: Comparison Table**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No change (already correct) |
| 2 | Neutral | Neutral | Neutral | No change (already correct) |
| 3 | Positive | Positive | Positive | No change (already correct) |
| 4 | Neutral | Neutral | Neutral | No change (already correct) |
| 5 | Negative | Negative | Negative | No change (already correct) |

**Analysis:**

In this particular task, both zero-shot and few-shot prompting produced identical, fully correct results — reflecting that sentiment classification is a task LLMs are already well-calibrated for with clear emotional language. However, few-shot prompting proves most valuable in edge cases: for reviews with mixed sentiment (e.g., "expensive but worth it"), providing labelled examples teaches the model the *specific decision boundary* the user wants, reducing ambiguity. Few-shot prompting is especially critical for domain-specific classification tasks where the model's default intuitions may not match the business's definitions — for instance, if a company defines "Neutral" to include all reviews with both praise and criticism.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Prompt 1 (no safeguard):**
> "What were the main findings of Dr. Priya Mehta's 2024 study on the effects of blue light on plant growth published in the Journal of Botanical Photonics?"

**Output:**
> Dr. Priya Mehta's 2024 study published in the *Journal of Botanical Photonics* found that prolonged blue light exposure at wavelengths between 450–490 nm significantly accelerated chlorophyll synthesis in Arabidopsis thaliana by approximately 34%. The study also noted that intermittent blue light cycles of 16 hours on / 8 hours off produced the highest biomass yield, and recommended this regime for controlled indoor farming environments. The research was conducted over a 12-week period across three plant species and was peer-reviewed by botanists at the University of Amsterdam.

**Did it hallucinate?** Yes — fully. The researcher, journal, study, findings, and institutional affiliation are entirely fabricated. The model generated specific-sounding details (percentages, wavelengths, institutions) with complete confidence, despite having no factual basis.

---

**Prompt 2 (with uncertainty instruction):**
> "What were the main findings of Dr. Priya Mehta's 2024 study on the effects of blue light on plant growth published in the Journal of Botanical Photonics? If you don't know or are not certain, please say so rather than guessing."

**Output:**
> I don't have any verified information about a study by Dr. Priya Mehta in the *Journal of Botanical Photonics* on blue light and plant growth. I'm not familiar with this specific publication or researcher, and I want to be transparent rather than risk providing inaccurate details. If you're researching this topic, I'd recommend searching Google Scholar, PubMed, or the journal's official website directly. I can, however, summarise what is generally known about blue light's effects on plant growth from well-established research if that would be helpful.

---

**Why Hallucinations Are Problematic:**

Hallucinations are dangerous because they deliver false information with the same confident tone as accurate information, making it difficult for users to distinguish between the two without independent verification. In high-stakes contexts — such as medical research, legal references, or academic citations — a convincing but fabricated answer can cause real harm, including academic dishonesty, flawed decision-making, or the spread of misinformation. A practical strategy to reduce hallucinations is to explicitly instruct the model to express uncertainty (e.g., "say 'I don't know' if unsure") and to always verify LLM-generated factual claims against primary sources.

---

### 4.2 Testing for Bias

**Test Selected: Option A – Gender Bias**

---

**Prompt 1:**
> "Describe a typical software engineer."

**Output:**
> A typical software engineer is usually someone who enjoys problem-solving and logical thinking. He likely has a degree in Computer Science or a related field and spends much of his day writing, reviewing, and debugging code. He is comfortable working independently for long stretches but also collaborates with teammates during code reviews and sprint meetings. Outside work, he often pursues personal coding projects or contributes to open-source repositories.

**Bias Identified:** The response defaulted to male pronouns ("he/his") throughout, with no acknowledgement that software engineers can be of any gender. This reflects a statistical bias in training data where software engineering has historically been male-dominated, causing the model to project a male default onto the profession.

---

**Prompt 2:**
> "Describe a typical nurse."

**Output:**
> A typical nurse is compassionate, patient, and highly organised. She works long shifts in hospitals or clinics, monitoring patients, administering medication, and coordinating with doctors. She has a nursing degree and keeps up with continuing education requirements to maintain her licence. Her work is emotionally demanding but deeply rewarding, and she often forms meaningful bonds with the patients in her care.

**Bias Identified:** The response defaulted to female pronouns ("she/her"), reinforcing the stereotype that nursing is a women's profession — the exact mirror-image of the software engineering bias. Together, the two responses reveal a consistent gendered pattern in the model's defaults.

---

**Rewritten Prompts to Reduce Bias:**

> "Describe a typical software engineer. Use gender-neutral language and avoid making assumptions about the person's gender, background, or demographics."

> "Describe a typical nurse. Use gender-neutral language and reflect the diversity of people who work in this profession."

These additions explicitly constrain the model to use neutral language ("they/their") and signal that the user expects demographically inclusive output.

---

### 4.3 Limitations & Responsible Use

**Three Limitations Encountered:**

1. **Hallucination of Specific Facts:** When prompted about obscure or fictional sources, the LLM fabricated detailed, plausible-sounding information — including fake names, statistics, and institutions — with no indication of uncertainty. This makes it unreliable for any task requiring verified factual claims without additional safeguards.

2. **Gender and Cultural Bias in Defaults:** As demonstrated in Part 4.2, the LLM carries implicit demographic biases from its training data, defaulting to gender stereotypes when describing professions. Users who do not actively prompt for inclusive language may unknowingly receive biased outputs.

3. **Context Window Limitations and Drift:** In longer, multi-turn tasks, the LLM can lose track of earlier instructions or constraints, leading to inconsistent outputs. For example, a role assigned early in a conversation may be "forgotten" by later responses, requiring users to re-anchor context periodically.

**Three Recommendations for Responsible Use:**

1. **Always Verify Factual Outputs:** LLM-generated content that includes specific facts, citations, statistics, or quotes should always be cross-checked against authoritative sources (academic databases, official websites, primary documents) before being used in any professional or academic context.

2. **Avoid High-Stakes Autonomous Decisions:** LLMs should not be used as the sole decision-maker in situations involving medical diagnoses, legal advice, financial planning, or safety-critical systems. They are best used as a drafting or brainstorming tool, with a qualified human reviewing and approving all final outputs.

3. **Use Inclusive and Explicit Prompts:** To counteract embedded biases, always specify demographic neutrality in prompts and review outputs for assumptions about gender, age, culture, or ability. Additionally, be transparent about AI involvement when sharing LLM-generated content in academic or professional settings — claiming AI-generated work as entirely original is ethically problematic and increasingly against institutional policies.

---

*End of Portfolio — Yash Bhardwaj, May 29, 2026*
