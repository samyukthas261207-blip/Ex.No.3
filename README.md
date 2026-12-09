## Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

**DEVELOPED BY:** SAMYUKTHA.S  
**REGISTER NUMBER:** 212225040363  
**DATE:** 09-12-2026

## 1. AIM

To write and understand advanced prompt engineering techniques by designing prompts for an AI-powered customer-support chatbot. The chatbot assists customers with product troubleshooting, order tracking, and general inquiries while maintaining an efficient, conversational, and user-friendly tone.

## 2. EXPERIMENT SCENARIO / TOPIC

**Design and Development of an AI-Powered Customer Support Chatbot Using Advanced Prompt Engineering Techniques.**

The chatbot assists customers with product information, technical troubleshooting, order tracking, refund requests, and warranty-related queries using four techniques:

1. Straightforward Prompting
2. Tabular Format Prompting
3. Missing Word Prompting
4. Preceding Question Prompting

---

## 3. EXPLANATION OF PROMPT TYPES

### 3.1 Straightforward Prompting

**Definition:**

Straightforward Prompting is a technique in which we give a direct and clear instruction to an AI model to perform a specific task. It does not require complex instructions or additional examples.

**Example Prompt:**

```text
You are a customer support chatbot. Help customers with product troubleshooting, order tracking, and general inquiries. Give clear, simple, and friendly responses to every customer question.
```

**Expected Output:**

Hello! Welcome to Customer Support. How can I help you today? I can assist you with product issues, order tracking, returns, and general inquiries.

### 3.2 Tabular Format Prompting

**Definition:**

Tabular Format Prompting is a technique in which we instruct the AI model to present information in a table with rows and columns. It helps organize information clearly and makes comparisons easier.

**Example Prompt:**

```text
You are a customer support chatbot. Display common customer issues and their solutions in a table with three columns: Issue, Possible Reason, and Solution. Include product troubleshooting, order tracking, and payment-related issues.
```

**Expected Output:**

| Issue | Possible Reason | Solution |
|---|---|---|
| Product not turning on | Low battery | Charge the device |
| Order delayed | Delivery delay | Check tracking status |
| Payment failed | Bank issue | Retry payment |

### 3.3 Missing Word Prompting

**Definition:**

Missing Word Prompting is a technique in which a sentence or statement contains a blank space that the AI model must fill with the most suitable word or phrase based on the given context.

**Example Prompt:**

```text
You are a customer support chatbot. Complete the following sentences by filling in the missing words with suitable answers.

1. To track an order, customers need their ______ number.
2. If a product is not working, customers should first check the ______.
3. For a refund, customers should contact ______ support.
```

**Expected Output:**

1. Order
2. Power supply
3. Customer

### 3.4 Preceding Question Prompting

**Definition:**

Preceding Question Prompting is a technique in which the AI is given a question before the main instruction or task. It helps the AI understand the context and generate more relevant and accurate responses.

**Example Prompt:**

```text
What are the common problems faced by customers while purchasing products online?

Based on the question above, act as a customer support chatbot and provide solutions for problems such as delayed delivery, damaged products, payment failures, and order tracking. Give friendly and helpful responses.
```

**Expected Output:**

Common customer problems and solutions:

1. Delayed Delivery – Check the tracking details and contact the delivery service.
2. Damaged Product – Request a replacement or refund.
3. Payment Failure – Verify payment details and try again.
4. Order Tracking – Use the order ID to check the delivery status.

---

# 4. IMPLEMENTATION AND OUTPUT

## PROMPT TYPE 1: STRAIGHTFORWARD PROMPTING

**Prompt:**

```text
Create a customer support chatbot that helps users understand product features, solve common technical problems, and answer questions about product warranties. Use simple and friendly language.
```

**Result:**

Hello! 👋 Welcome to Customer Support!

I'm your friendly AI Customer Support Assistant. I'm here to help you with product information, technical problems, and warranty-related questions.

How can I help you today?

### 1. Product Features

I can help you understand:

- Product specifications and features.
- How to use a product.
- Product comparisons and recommendations.

### 2. Technical Support

I can help you solve common problems:

- Product not turning on.
- Battery or charging issues.
- Internet or connectivity problems.
- Software errors.

### 3. Warranty Information

I can help you with:

- Warranty period details.
- Warranty coverage.
- Repair and replacement procedures.
- Warranty claim information.

### Example Conversation

**Customer:** My laptop is not turning on. What should I do?

**Chatbot:** Don't worry! I'm happy to help. 😊 Please try these steps:

1. Check whether the charger is properly connected.
2. Make sure the power socket is working.
3. Charge your laptop for at least 15–20 minutes.
4. Press and hold the power button for a few seconds.

If the problem continues, please contact our technical support team.

Thank you for contacting Customer Support! I'm always ready to help you. 😊

---

## PROMPT TYPE 2: TABULAR FORMAT PROMPTING

**Prompt:**

```text
Create a table showing five common online shopping customer complaints, their causes, and the steps to resolve them. Use the columns Complaint, Cause, and Resolution.
```

**Result:**

### Common Online Shopping Customer Complaints and Their Solutions

| S.No. | Complaint | Cause | Resolution |
|---|---|---|---|
| 1 | Delayed Delivery | Shipping delays or transportation issues. | Check the order tracking status and contact customer support. |
| 2 | Damaged Product | Improper packaging or handling during delivery. | Contact customer support and request a replacement or refund. |
| 3 | Payment Failure | Network issues or incorrect payment details. | Verify payment details and retry the transaction. |
| 4 | Wrong Product Delivered | Packing or order processing mistakes. | Raise a complaint and request the correct product. |
| 5 | Order Cancellation Issues | Technical errors or processing delays. | Contact customer support to confirm cancellation and refund status. |

**Result:** The common online shopping customer complaints, their causes, and suitable resolutions were identified and presented in tabular format using Tabular Format Prompting.

---

## PROMPT TYPE 3: MISSING WORD PROMPTING

**Example Prompt:**

```text
You are a customer support chatbot. Complete the following sentences by filling in the missing words with suitable answers.

1. To track an order, customers need their ______ number.
2. If a product is not working, customers should first check the ______.
3. For a refund, customers should contact ______ support.
```

**Result:**

### Missing Word Prompting – Expected Output

1. To track an order, customers need their **Order ID** number.
2. If a product is not working, customers should first check the **Power Supply**.
3. For a refund, customers should contact **Customer** support.

**Result:** The missing words were successfully identified and filled using the Missing Word Prompting technique.

### Additional Prompt

```text
Fill in the missing words in the following customer service sentences:

1. Customers can cancel an order before it is ______.
2. A damaged product can be replaced through the ______ process.
3. Customers can contact support through email or ______.

Provide the correct answers with a short explanation.
```

**Result:**

1. Customers can cancel an order before it is **shipped**.

   Explanation: An order can usually be cancelled before it is dispatched for delivery.

2. A damaged product can be replaced through the **return and replacement** process.

   Explanation: Customers can return the damaged product and request a replacement.

3. Customers can contact support through email or **phone**.

   Explanation: Customers can communicate with the support team through email or phone calls.

**Result:** The missing words were successfully identified and completed with suitable explanations using the Missing Word Prompting technique.

---

## PROMPT TYPE 4: PRECEDING QUESTION PROMPTING

**Prompt:**

```text
Why do customers experience difficulties while using electronic products?

Based on the answer, act as a customer support chatbot and suggest simple troubleshooting steps for battery issues, connectivity problems, and software errors.
```

**Result:**

### Preceding Question Prompting – Expected Output

**Question: Why do customers experience difficulties while using electronic products?**

Customers experience difficulties while using electronic products due to improper usage, low battery, connectivity issues, outdated software, hardware failures, and technical errors.

### Customer Support Chatbot Response

Hello! Welcome to Customer Support. 😊 I'm here to help you solve your electronic product problems.

### 1. Battery Issues

**Problem:** The device is not charging or the battery drains quickly.

**Troubleshooting Steps:**

1. Check whether the charger is properly connected.
2. Try using a different charging cable.
3. Check the charging port for dust.
4. Restart the device.
5. If the problem continues, contact technical support.

### 2. Connectivity Problems

**Problem:** The device is unable to connect to Wi-Fi or Bluetooth.

**Troubleshooting Steps:**

1. Check whether Wi-Fi or Bluetooth is enabled.
2. Restart the device.
3. Turn the internet connection off and on again.
4. Forget the Wi-Fi network and reconnect.
5. Contact technical support if the issue continues.

### 3. Software Errors

**Problem:** The application crashes or the device becomes slow.

**Troubleshooting Steps:**

1. Restart the device.
2. Check for available software updates.
3. Clear the application cache if applicable.
4. Close unnecessary background applications.
5. Contact technical support if the error continues.

### Closing Message

Thank you for contacting Customer Support! I hope these troubleshooting steps helped you. If you still experience problems, our technical support team is ready to assist you.

**Result:** The common difficulties faced by customers while using electronic products were identified, and suitable troubleshooting solutions were generated using the Preceding Question Prompting technique.

---

# 5. COMPARATIVE ANALYSIS OF DIFFERENT AI TOOLS

The four prompt engineering techniques are compared using three AI tools: ChatGPT, Gemini, and Claude.

| Prompt Type | Tool | Prompt | Output | Main Observation |
|---|---|---|---|---|
| Straightforward Prompting | ChatGPT | Create a customer support chatbot that helps users understand product features, solve common technical problems, and answer questions about product warranties. Use simple and friendly language. | Generates a friendly chatbot introduction and explains its support services. | Clear, simple, and conversational response. |
| Straightforward Prompting | Gemini | Same prompt used in ChatGPT. | Generates a customer support chatbot with product information and troubleshooting assistance. | Provides informative and well-organized responses. |
| Straightforward Prompting | Claude | Same prompt used in ChatGPT. | Generates a polite chatbot introduction with detailed customer assistance. | Provides natural and user-friendly responses. |
| Tabular Format Prompting | ChatGPT | Create a table showing five common online shopping customer complaints, their causes, and steps to resolve them. | Generates a table containing five complaints, causes, and solutions. | Presents information in an organized format. |
| Tabular Format Prompting | Gemini | Same prompt used in ChatGPT. | Generates a structured table with customer complaints and their solutions. | Organizes information clearly in rows and columns. |
| Tabular Format Prompting | Claude | Same prompt used in ChatGPT. | Generates a detailed table with complaints, reasons, and resolutions. | Provides clear explanations in tabular format. |
| Missing Word Prompting | ChatGPT | Fill in the missing words in customer service sentences related to order cancellation, product replacement, and customer support. | Fills in the missing words with suitable answers and explanations. | Identifies suitable words based on context. |
| Missing Word Prompting | Gemini | Same prompt used in ChatGPT. | Completes the sentences with appropriate missing words. | Understands sentence context and provides relevant answers. |
| Missing Word Prompting | Claude | Same prompt used in ChatGPT. | Fills in the blanks and provides short explanations. | Provides meaningful and context-based answers. |
| Preceding Question Prompting | ChatGPT | Why do customers experience difficulties while using electronic products? Suggest troubleshooting steps for battery, connectivity, and software issues. | Explains common problems and provides troubleshooting steps. | Provides context-based and helpful responses. |
| Preceding Question Prompting | Gemini | Same prompt used in ChatGPT. | Explains possible causes and suggests troubleshooting methods. | Provides relevant solutions based on the preceding question. |
| Preceding Question Prompting | Claude | Same prompt used in ChatGPT. | Identifies common technical problems and provides step-by-step solutions. | Provides detailed and easy-to-understand explanations. |

**Note:** Gemini and Claude entries are illustrative sample observations. Actual outputs should be verified by executing the same prompts in those tools.

---

# 6. WEIGHTED EVALUATION CRITERIA

The AI tools are evaluated based on five criteria.

| Criterion | Weight | Evaluation Question |
|---|---:|---|
| Accuracy | 30% | Does the response provide correct and safe information? |
| Completeness | 20% | Does it cover all the requested steps and required information? |
| Clarity | 20% | Can a customer understand and follow the response easily? |
| Conversational Tone | 15% | Is it polite, natural, and user-friendly? |
| Usefulness | 15% | Does it solve the issue or provide an appropriate next action? |
| **Total** | **100%** | **Overall evaluation of the AI response.** |

---

# 7. FINAL COMPARISON SCORE

The following table shows illustrative evaluation scores for the three AI tools.

| AI Tool | Accuracy (30) | Completeness (20) | Clarity (20) | Tone (15) | Usefulness (15) | Total (100) |
|---|---:|---:|---:|---:|---:|---:|
| ChatGPT | 28 | 19 | 19 | 15 | 14 | **95** |
| Gemini | 27 | 18 | 18 | 14 | 14 | **91** |
| Claude | 28 | 19 | 19 | 15 | 14 | **95** |

**Note:** These are sample demonstration scores, not measured benchmark results.

---

# 8. OVERALL OBSERVATION

| S.No. | AI Tool | Main Observation |
|---|---|---|
| 1 | ChatGPT | Provides clear, structured, and user-friendly responses with practical solutions. |
| 2 | Gemini | Provides informative responses with good organization and relevant explanations. |
| 3 | Claude | Provides detailed, natural, and well-explained responses with a polite tone. |

---

# 9. FINAL CONCLUSION

Based on the sample evaluation, ChatGPT and Claude achieved the highest scores, while Gemini also provided good performance. All three AI tools are useful for implementing advanced prompt engineering techniques in customer support applications.

The experiment helped understand how different prompting techniques influence AI-generated responses. Straightforward Prompting provides direct answers, Tabular Format Prompting organizes information, Missing Word Prompting completes sentences based on context, and Preceding Question Prompting generates context-based responses.

**RESULT:** Thus, the four advanced prompt engineering techniques were successfully studied and implemented for designing an AI-powered customer support chatbot.



### Conclusion 


Result: The various types of Prompts are executed successfully with generated the report.




# Result: Thus the Prompts were exected succcessfully.

