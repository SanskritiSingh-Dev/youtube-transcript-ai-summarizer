# 🎥 YouTube Transcript AI Summarizer (Learner Project)

## 📌 About This Project

This is a learner project built while exploring how AI agents work in real-world scenarios using no-code tools.
The goal was to understand how input, processing, and output flow together to create a working AI system.

---

## 🚀 What This Project Does

This project takes a YouTube video and its transcript as input and generates a clear and structured summary using an AI model.

Instead of relying only on the video title (which leads to inaccurate results), this workflow uses the actual transcript, making the output more meaningful and closer to real content understanding.

---

## 🧩 Main Modules & Their Functionality

### 1. YouTube Input (Tools Module)

Stores the YouTube video link provided by the user.
Acts as the starting point of the workflow.

---

### 2. Transcript Input (Tools Module)

Stores the transcript of the video manually.
This is the most important part because the AI depends on this data to generate accurate summaries.

---

### 3. AI Summarizer (HTTP Module)

Sends the transcript to an AI model using an API request.
Processes the content and returns a structured summary as output.

---

## 🛠️ Tools & Technologies Used

* Make.com (for building the workflow)
* HTTP Module (for API communication)
* OpenRouter (for accessing AI models)
* Prompt Engineering (for better AI responses)

---

## ⚠️ Challenges Faced & How I Solved Them

**1. API Limitations**
Initially tried using OpenAI directly but faced credit limitations.
👉 Switched to OpenRouter to use free models.

**2. Model Availability Issues**
Some models were not accessible or failed during execution.
👉 Tested multiple models and used fallback options.

**3. JSON & Data Handling Issues**
Faced errors while structuring requests and extracting responses.
👉 Used Make’s data structure approach instead of raw JSON.

**4. Transcript Extraction Problems**
Tried automating transcript fetching, but APIs failed or were blocked.
👉 Used manual transcript input as a reliable workaround.

---

## 🔗 Project Link

https://us2.make.com/public/shared-scenario/jI1SXaZGyyt/integration-tools-http

---

## 🔮 Future Improvements

As I continue learning, I plan to improve this project by:

* Automating transcript extraction fully
* Adding webhook support for user input
* Creating a simple UI for better usability
* Improving summary quality with better prompts
* Turning this into a fully automated AI agent

---

## 💡 Final Note

This project helped me understand that building AI agents is not just about using tools, but about thinking through problems, handling errors, and improving step by step.
