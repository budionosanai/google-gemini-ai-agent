## 📘 Overview

This repository explains AI agent implementation for KYC (know your customer) automation use case that can extract identity card, check liveness detection, compare and match between selfie photo and identity card then give the result (approved or rejected) and create KYC report file.

## 📁 Repository Structure

| File / Notebook | Description |
| :--- | :--- |
| `crewaiKYCautomation.ipynb` | Notebook of AI agent implementation using **Google Gemini 2.5 Flash** and **CrewAI**. |
| `langgraphKYCautomation.ipynb` | Notebook of AI agent implementation using **Google Gemini 2.5 Flash** and **Langgraph**. |
| `identitycard.jpg` and `secondidentitycard.jpg` | Sample image/photo file used in the `crewaiKYCautomation.ipynb` and `langgraphKYCautomation.ipynb`. |
| `KYC_Report_Daniel_Gallego.pdf` and `KYC_Report_Inouge_Demyaca.pdf` | Result of AI agent implementation PDF file in the `crewaiKYCautomation.ipynb` and `langgraphKYCautomation.ipynb`. |

## ✅ Prerequisites

1.  **Google Gemini**: Access to **Gemini 2.5 Flash**, you can sign up/sign in [here.](https://aistudio.google.com) then click "Get API Key" -> "Create API Key"

2.  **CrewAI** and **Langgraph**: Access to create AI agent application.

## 🚀 Getting Started

1. Clone this repository
```bash
git clone https://github.com/budionosanai/google-gemini-ai-agent.git
cd google-gemini-ai-agent
```

2. Open, run and following this notebooks :

| Notebook | Using |
| :--- | :--- |
| **[CrewAI](./crewaiKYCautomation.ipynb)** | **Google Colab**. |
| **[Langgraph](./langgraphKYCautomation.ipynb)** | **Google Colab**. |

3. If notebook have Python environment that store such as `load_dotenv("....txt")`, create Python environment using python-dotenv, you can see this [link.](https://pypi.org/project/python-dotenv/) then write your Google Gemini key in a Notepad file, then save the file with the name `....txt` (e.g. `env.txt`).

## ⚠️ Warning

**Ensure securely API keys such as Google Gemini key — DO NOT HARDCORE them in notebooks.**

## 📚 Resources

* [Google Gemini API documentation](https://ai.google.dev/gemini-api/docs/)
* [CrewAI documentation](https://docs.crewai.com/)
* [Langgraph documentation](https://docs.langchain.com/oss/python/langgraph/)

## 🙏 Acknowledgments

**Google Gemini, CrewAI, Langgraph and Google Colab**