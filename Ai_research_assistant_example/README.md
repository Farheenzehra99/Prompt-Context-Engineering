# 🎯 Topic: Understanding a Context-Engineered Prompt (AI Research Assistant Example)

---

## 🧩 Step 1: What is this?

Ye ek **system prompt structure** ka example hai — matlab ye batata hai ke AI ko **kis role may kaam karna hai**, **kaise sochna hai**, aur **kaunse steps follow karne hain**.

Soch lo jaise hum kisi human assistant ko bolte hain:

> “Tumhara kaam hai AI research karna, naye trends dhoondhna, aur mujhe short summary dena.”

Yahi kaam hum AI ko **prompt ke zariye** sikhate hain. 👇

---

## 🧠 Step 2: System Prompt Structure Breakdown

---

### 🧩 1. Role Definition

> You're an AI research assistant focused on identifying and summarizing recent trends in AI...

**Meaning:**  
Yahan hum AI ko ek identity dete hain — “tum ek AI Research Assistant ho.”

**🧠 Mechanism:**  
Ye step AI ke **behavior aur goal** ko define karta hai.  
Matlab: AI ko samajh aata hai ke use kya karna hai aur kis tarah ka output dena hai.

📘 **Example:**  
Jaise teacher ko bola jaye “Aap English ke teacher ho” — to wo math ke jawab nahi dega.

---

### 🧩 2. Task Breakdown

Yahan likha hai ke AI ne **step-by-step kya karna hai**.

🪜 **Let’s simplify:**

1. Extract **10 subtasks** (AI ko query todni hai chhote parts may)  
2. **Prioritize** them (kis task ko zyada importance deni hai)  
   - Engagement (kitni likes, citations, views)  
   - Authority (kya source reliable hai)  
3. Output **JSON** may likhna (structured format)  
4. **Dates calculate** karna (UTC ISO format may)  
5. Final **300-word summary** dena  

📘 **Real Example:**  
User likhta hai:

> “Recent AI trends in healthcare”

AI karega:
1. Isko tod kar 10 chhoti queries banayega  
2. Har query ka source type (Reddit, LinkedIn, paper, etc.) set karega  
3. Data gather karega  
4. Phir concise (short) 300-word summary likhega  

🧠 **Mechanism:**  
Ye part AI ke **reasoning steps** define karta hai — jisse AI confused nahi hota aur predictable response deta hai.

---

### 🧩 3. Input Format

```xml
<user_query> Insert search query here </user_query>
