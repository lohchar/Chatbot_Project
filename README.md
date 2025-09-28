# Simple Customer Support Chatbot
##  Overview
The project involves creating a simple, rule-based customer support chatbot. The chatbot's primary function is to **classify** user questions into predefined categories based on keywords and provide an appropriate, **pre-written response**. It also includes a bonus feature for detecting angry or frustrated language to facilitate **human escalation**.
## Features
  * **Keyword-Based Classification:** Questions are sorted into categories based on the number of matching keywords.
  * **Three Core Categories:** Billing, Technical Support, and General Inquiry.
  * **Predefined Responses:** Quick, friendly, and relevant answers for each category.
  * **"Unknown" Handling:** A default response for unclassifiable questions.
  * **Tone Detection (Bonus):** Simple recognition of words like "frustrated" or "angry" to suggest connecting with a human agent
### Classification Flow
1.  **Input:** The user types a question.
2.  **Tone Check:** The message is first scanned for keywords from **NEGATIVE_KEYWORDS**. If any are found, the output immediately suggests **Human Escalation**.
3.  **Keyword Scoring:** If no negative tone is detected, the message is checked against the keyword lists for **Billing**, **Technical Support**, and **General Inquiry**. A score is calculated for each category based on the number of matching words.
4.  **Assignment:** The question is assigned to the category with the **highest score**.
5.  **Response:** The chatbot returns the predefined response associated with the assigned category.
6.  **Fallback:** If all categories have a score of zero, it defaults to the **Unknown** response.


