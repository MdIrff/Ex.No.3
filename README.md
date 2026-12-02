# Ex.No.3 - Scenario-Based Report Development Utilizing Diverse Prompting Techniques

**REGISTER NUMBER:** 212225040262

**NAME:** Muhammad Irfan M 

---

### Aim:
To design, implement, and evaluate different prompt engineering techniques—**Straightforward Prompting**, **Tabular Format Prompting**, **Preceding Question Prompting**, and **Missing Word Prompting**—for an AI-powered customer support chatbot handling troubleshooting, order tracking, and general inquiries.

---

### Scenario / Use Case:
**AI-Powered Customer Support & Service Chatbot**  
The chatbot assists users with device troubleshooting, order shipment tracking, warranty claim verification, and standardized replacement requests.

---

### Procedure & Implementations:

#### 1. Straightforward Prompts
* **Definition:** Direct and unambiguous queries or instructions provided to the model without intermediate reasoning steps or specialized formatting.
* **Prompt:**
  > "You are an AI customer support assistant. A customer states: 'My wireless earbuds are not connecting to my phone.' Provide a concise 3-step troubleshooting guide in a polite and helpful tone."
* **Output:**
  > Hello! Let's get your earbuds connected:
  > 1. **Forget Device:** Open your phone's Bluetooth settings, find the earbuds name, and select "Forget Device".
  > 2. **Reset Earbuds:** Place both earbuds in the charging case, keep the lid open, and hold the case button for 10 seconds until the LED flashes red and white.
  > 3. **Re-pair:** Turn Bluetooth off and on again on your phone, then select the earbuds from the available devices list to reconnect.
* **Evaluation:** Direct, clear, and easy to execute. Ideal for simple customer FAQs.

---

#### 2. Tabular Format Prompting
* **Definition:** Instructing the model to present structured or comparative multi-variable data in a clean Markdown table format.
* **Prompt:**
  > "You are an order tracking bot. The customer provides Order ID #98421 containing three items. Display the tracking status, courier partner, current location, and estimated delivery date for each item in a Markdown table."
* **Output:**
  > | Item Name | Courier Partner | Current Location | Status | Estimated Delivery |
  > | :--- | :--- | :--- | :--- | :--- |
  > | Wireless Earbuds | BlueDart | Chennai Hub | In Transit | Oct 24, 2026 |
  > | Silicone Protective Case | Delhivery | Local Facility | Out for Delivery | Today by 7 PM |
  > | USB-C Fast Charging Cable | Ekart | Bangalore Sorting Center | Shipped | Oct 25, 2026 |
* **Evaluation:** High scannability and structural clarity. Perfect for multi-product orders and comparative status reports.

---

#### 3. Preceding Question Prompting
* **Definition:** Setting up the prompt with diagnostic or prerequisite evaluation questions before producing the final recommendation to improve logical accuracy.
* **Prompt:**
  > "Evaluate the following questions first:  
  > 1. Is the customer product within the 1-year warranty period? (Purchased 8 months ago).  
  > 2. Is physical or liquid damage reported? (Reported issue: Left earbud speaker stopped working under normal usage).  
  > Based on the answers, generate the final customer support decision regarding replacement eligibility."
* **Output:**
  > **Diagnostic Evaluation:**  
  > * Warranty Status: Valid (8 months is within the 12-month policy).  
  > * Physical Damage: None (hardware failure under standard usage).  
  >  
  > **Support Decision:**  
  > "Dear Customer, based on our warranty verification, your issue qualifies for a free replacement under our standard 1-year limited warranty. Please provide your current shipping address to initiate the replacement dispatch."
* **Evaluation:** Prevents hallucinations and ensures policy compliance by forcing intermediate reasoning steps.

---

#### 4. Missing Word Prompting (Cloze Prompting)
* **Definition:** Utilizing fill-in-the-blank templates (`[____]`) to enforce strict formatting, standardized wording, and deterministic outputs.
* **Prompt:**
  > "Complete the missing words in the following customer return confirmation template:  
  > 'Dear customer, your request for return of Order #[___] placed on [___] has been [___]. Please return the item in its [___] packaging within [___] business days.'"
* **Output:**
  > "Dear customer, your request for return of Order #**98421** placed on **August 28, 2026** has been **approved**. Please return the item in its **original** packaging within **7** business days."
* **Evaluation:** Highly deterministic and ideal for templated, regulatory, or automated notifications.

---

### Comparison and Evaluation Matrix:

| Prompt Technique | Output Predictability | Reasoning Depth | Formatting Overhead | Primary Use Case in Support Chatbots |
| :--- | :--- | :--- | :--- | :--- |
| **Straightforward** | Moderate | Low | Low | Quick troubleshooting, general FAQs |
| **Tabular Format** | High | Low | Low | Order tracking, multi-item summaries |
| **Preceding Question**| High | High | Medium | Warranty validation, escalation routing |
| **Missing Word** | Very High | Low | Very Low | Automated email generation, status alerts |

---

### Conclusion:
The various prompt engineering techniques—Straightforward, Tabular Format, Preceding Question, and Missing Word Prompting—were designed, implemented, and evaluated successfully for customer support scenarios.

### Result:
Thus, the prompt engineering techniques were executed successfully with comparative analysis and report generation.
