# AI-Powered LinkedIn Post Generator

An intelligent multi-agent system that generates professional LinkedIn posts based on user-provided topics and languages, using conditional routing to direct requests to specialized writer agents.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Agent Workflow](#agent-workflow)
- [Routing Logic](#routing-logic)
- [Examples](#examples)
- [Requirements](#requirements)

---

## 🎯 Overview

This project implements a sophisticated AI agent system that:
1. Accepts a topic and target language from the user
2. Intelligently classifies the topic as **Tech** or **General**
3. Routes the request to the appropriate specialized writer agent
4. Generates a professional, engaging LinkedIn post in the specified language

The system uses **LangGraph** for multi-agent orchestration and **Google Gemini 2.5 Flash** (FREE tier) for both classification and content generation.

---

## ✨ Features

- **🔀 Intelligent Topic Classification**: LLM-based router automatically categorizes topics
- **✍️ Specialized Writer Agents**: 
  - **Tech Writer**: Expert in technology, AI, software development, etc.
  - **General Writer**: Expert in leadership, productivity, business, etc.
- **🌐 Multi-language Support**: Generate posts in English, Spanish, Bengali, and more
- **📝 Professional Output**: 2-4 engaging paragraphs with call-to-action
- **⚡ Conditional Routing**: Efficient handover based on topic classification
- **🔒 Secure API Management**: Environment variable-based configuration

---

## 🏗️ Architecture

### System Flow Diagram

```
┌─────────────────────────────────────────────────────┐
│              User Input                             │
│         (Topic + Language)                          │
└──────────────────┬──────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────┐
│           Router Agent                              │
│    (LLM-based Topic Classifier)                     │
│                                                      │
│    Analyzes: "Is this tech-related?"                │
└──────────────────┬──────────────────────────────────┘
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
┌──────────────────┐ ┌──────────────────┐
│  Tech Writer     │ │  General Writer  │
│  Agent           │ │  Agent           │
│                  │ │                  │
│  - AI/ML         │ │  - Leadership    │
│  - Software      │ │  - Productivity  │
│  - Cloud         │ │  - Business      │
│  - DevOps        │ │  - Career        │
└────────┬─────────┘ └────────┬─────────┘
         │                    │
         └──────────┬─────────┘
                    ▼
         ┌─────────────────────┐
         │  LinkedIn Post      │
         │  (2-4 paragraphs)   │
         │  + Call-to-Action   │
         └─────────────────────┘
```

### Component Architecture

```
Assignment.ipynb
    ├── State Schema (AgentState)
    │   ├── topic: str
    │   ├── language: str
    │   ├── classification: str
    │   └── post: str
    │
    ├── Agents
    │   ├── router_node()        → Classifies topic
    │   ├── tech_writer_node()   → Writes tech posts
    │   └── general_writer_node() → Writes general posts
    │
    ├── Routing Logic
    │   └── route_to_writer()    → Conditional edge function
    │
    └── LangGraph Workflow
        └── StateGraph with conditional edges
```

---

## 💻 Installation

### Prerequisites
- Python 3.8+
- Google Gemini API key (FREE - no credit card required)
- Jupyter Notebook or JupyterLab

### Step 1: Clone or Download
```bash
cd "AI-Powered LinkedIn Post Generator"
```

### Step 2: Install Dependencies
```bash
pip install langgraph langchain-google-genai
```

### Step 3: Get Your FREE API Key
1. Go to https://ai.google.dev/
2. Click "Get API Key"
3. You'll receive **1,500 free requests per day** with no credit card required

### Step 4: Configure API Key
You'll be prompted to enter your Google Gemini API key when running the notebook, or you can set it as an environment variable:

```bash
export GOOGLE_API_KEY="your-api-key-here"
```

---

## 🚀 Usage

1. Open `Assignment.ipynb` in Jupyter
2. Run all cells sequentially
3. Enter your Google Gemini API key when prompted
4. Execute the demo cells to see examples

### Generate a LinkedIn Post

```python
# Generate a LinkedIn post
post = generate_linkedin_post(
    topic="AI in Healthcare",
    language="English"
)
print(post)
```

### Custom Examples

```python
# Tech topic in Spanish
post = generate_linkedin_post(
    topic="Machine Learning for Beginners",
    language="Spanish"
)

# General topic in Bengali
post = generate_linkedin_post(
    topic="Work-Life Balance",
    language="Bengali"
)
```

---

## 🔄 Agent Workflow

### Detailed Step-by-Step Process

#### 1. **Input Reception**
   - User provides:
     - `topic`: Subject of the LinkedIn post (e.g., "AI in Healthcare")
     - `language`: Target language (e.g., "English", "Bengali")
   - Initial state is created with empty `classification` and `post` fields

#### 2. **Router Agent Execution**
   - **Function**: `router_node(state)`
   - **Purpose**: Classify the topic as "tech" or "general"
   - **Process**:
     ```
     1. Receives topic from state
     2. Constructs classification prompt
     3. Sends to GPT-4 for analysis
     4. Receives classification: "tech" or "general"
     5. Updates state with classification
     ```
   - **Prompt Strategy**: Uses detailed examples and keywords to identify tech topics

#### 3. **Conditional Routing**
   - **Function**: `route_to_writer(state)`
   - **Purpose**: Determine which writer agent to invoke
   - **Logic**:
     ```python
     if classification == "tech":
         return "tech_writer"
     else:
         return "general_writer"
     ```

#### 4. **Writer Agent Execution**
   - **Tech Writer Agent** (for tech topics):
     - Focuses on technical insights, trends, innovations
     - Uses tech-specific terminology appropriately
     - Emphasizes industry impact and future implications
   
   - **General Writer Agent** (for general topics):
     - Focuses on actionable advice and relatable examples
     - Uses warm, professional tone
     - Emphasizes practical applications

   Both agents:
   - Generate 2-4 concise paragraphs
   - Include engaging opening and thoughtful closing
   - End with a call-to-action or discussion question
   - Write entirely in the specified language

#### 5. **Output Generation**
   - Final state contains the complete LinkedIn post
   - Post is returned to the user
   - Ready for copying to LinkedIn

---

## 🧠 Routing Logic

### Classification Criteria

The Router Agent uses GPT-4 to analyze topics based on these criteria:

#### **Tech Topics** Include:
- Artificial Intelligence & Machine Learning
- Software Development & Programming
- Cloud Computing & Infrastructure
- Cybersecurity & Data Privacy
- Blockchain & Cryptocurrency
- Internet of Things (IoT)
- DevOps & CI/CD
- Data Science & Analytics
- Hardware & Electronics
- Networking & Telecommunications
- Databases & Big Data
- Automation & Robotics

#### **General Topics** Include:
- Leadership & Management
- Career Development
- Productivity & Time Management
- Work Culture & Remote Work
- Business Strategy
- Marketing & Sales
- Human Resources
- Personal Development
- Entrepreneurship
- Finance & Economics
- Customer Service
- Project Management

### Router Decision Process

```
Input Topic → Router Agent
                   ↓
    [GPT-4 Classification Analysis]
                   ↓
         Does topic involve technology?
                   ↓
         ┌─────────┴─────────┐
         YES                 NO
         ↓                   ↓
    classification       classification
    = "tech"            = "general"
         ↓                   ↓
    Tech Writer         General Writer
    Agent               Agent
```

### Edge Cases
- **Ambiguous Topics**: Default to "general" classification
- **Mixed Topics**: Classify based on primary focus
- **Validation**: Ensures classification is always "tech" or "general"

---

## 📚 Examples

### Example 1: Tech Topic in English

**Input:**
```python
topic = "AI in Healthcare"
language = "English"
```

**Classification:** Tech ✅

**Sample Output:**
> Artificial Intelligence is revolutionizing healthcare in ways we couldn't imagine just a decade ago. From diagnostic algorithms that can detect diseases earlier than human doctors to personalized treatment plans powered by machine learning, AI is saving lives and reducing costs across the industry.
>
> The integration of AI in medical imaging, drug discovery, and patient monitoring is creating unprecedented opportunities. However, it also raises important questions about data privacy, algorithmic bias, and the future role of healthcare professionals.
>
> What's your perspective on AI in healthcare? Are we moving too fast, or not fast enough? 💭

### Example 2: General Topic in Bengali

**Input:**
```python
topic = "Leadership and Team Productivity"
language = "Bengali"
```

**Classification:** General ✅

**Sample Output:**
> নেতৃত্ব শুধুমাত্র দলকে নির্দেশ দেওয়া নয়, বরং তাদের অনুপ্রাণিত করা এবং সঠিক পরিবেশ তৈরি করা। একজন ভালো নেতা তার টিমের প্রতিটি সদস্যের শক্তি চিনতে পারেন এবং সেই অনুযায়ী তাদের কাজ বণ্টন করেন।
>
> উৎপাদনশীলতা বৃদ্ধির জন্য শুধু কঠোর পরিশ্রম নয়, স্মার্ট কাজ করাও গুরুত্বপূর্ণ। দলের সদস্যদের মধ্যে বিশ্বাস, স্বচ্ছতা এবং খোলামেলা যোগাযোগ থাকলে যেকোনো লক্ষ্য অর্জন সম্ভব।
>
> আপনার অভিজ্ঞতায় একজন সফল নেতার কোন গুণটি সবচেয়ে গুরুত্বপূর্ণ? 🤔

### Example 3: General Topic in Spanish

**Input:**
```python
topic = "Remote Work Productivity"
language = "Spanish"
```

**Classification:** General ✅

**Sample Output:**
> El trabajo remoto ha transformado nuestra forma de trabajar, pero mantener la productividad requiere disciplina y estrategia. Establecer rutinas claras, crear un espacio de trabajo dedicado y mantener límites entre la vida personal y profesional son fundamentales para el éxito.
>
> La comunicación efectiva con el equipo se vuelve aún más crucial en entornos remotos. Las herramientas son importantes, pero la cultura de confianza y responsabilidad es lo que realmente marca la diferencia.
>
> ¿Cuál ha sido tu mayor desafío trabajando de forma remota y cómo lo superaste? 💼

---

## 📦 Requirements

### Python Packages
```
langgraph>=0.0.1
langchain-openai>=0.0.1
python-dotenv>=1.0.0
```

### External Services
- **OpenAI API**: GPT-4 access required
  - Sign up at: https://platform.openai.com/
  - Pricing: Pay-as-you-go
  - Recommended model: `gpt-4` or `gpt-4-turbo`

### System Requirements
- Python 3.8 or higher
- Internet connection for API calls
- Jupyter Notebook or JupyterLab

---

## 🎓 Assignment Deliverables

### ✅ Completed Requirements

1. **Input Handling**: ✅ Accepts topic and language
2. **Conditional Routing Agent**: ✅ LLM-based classifier
3. **Two Writer Agents**: ✅ Tech Writer + General Writer
4. **Professional Output**: ✅ 2-4 paragraphs with CTA
5. **Multi-language Support**: ✅ English, Spanish, Bengali, etc.
6. **Conditional Handover**: ✅ Implemented with LangGraph
7. **Demo Examples**: ✅ Tech (English) + General (Bengali)
8. **Documentation**: ✅ This README with workflow and routing logic

---

## 🔧 Technical Implementation Details

### LangGraph State Management
- Uses `TypedDict` for type-safe state passing
- State flows through all nodes maintaining consistency
- Immutable state updates prevent side effects

### Prompt Engineering
- Specialized prompts for each agent role
- Clear instructions for classification and generation
- Language-specific instructions for multi-lingual support

### Error Handling
- Default classification fallback for ambiguous topics
- API error handling with informative messages
- Input validation for required fields

---

## 🚀 Future Enhancements

Potential improvements for future versions:
- Add more specialized writers (Technical Writing, Creative, Sales, etc.)
- Implement post length customization
- Add sentiment analysis for tone adjustment
- Include LinkedIn hashtag suggestions
- Support for image generation integration
- Analytics dashboard for post performance tracking

---

## 📝 License

This project is created as an educational assignment.

---

## 👤 Author

**Assignment**: AI-Powered LinkedIn Post Generator  
**Framework**: LangGraph + OpenAI GPT-4  
**Date**: January 2026

---

## 🤝 Contributing

This is an assignment project. For questions or suggestions, please reach out to the author.

---

## 📞 Support

For issues with:
- **LangGraph**: Check [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- **OpenAI API**: Check [OpenAI Documentation](https://platform.openai.com/docs)
- **Python/Jupyter**: Check respective official documentation

---

**Happy LinkedIn Posting! 🚀**
