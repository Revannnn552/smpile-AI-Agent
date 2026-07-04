İngilis dilində, GitHub layihənin əsas səhifəsində (`README.md` faylında) paylaşıla biləcək şəkildə peşəkar bir təlimat hazırladım. Bu mətni birbaşa kopyalayıb layihənə əlavə edə bilərsən:

---

## 🚀 Getting Started & Setup

This project requires an **OpenRouter API Key** to function properly. Since configuration files containing sensitive keys are not tracked by Git for security reasons, you will need to set up your own environment file locally.

### Prerequisites

Follow these simple steps to get the project running on your local machine:

### 1. Clone the Repository

First, clone the project to your local environment:

```bash
git clone https://github.com/Revannnn552/smpile-AI-Agent.git
cd smpile-AI-Agent

```

### 2. Configure Environment Variables

1. Look for the `.env.example` file in the root directory of the project.
2. Duplicate or rename this file to **`.env`** (make sure the filename starts with a dot).
3. Open the newly created `.env` file in your preferred text editor or IDE (e.g., PyCharm) and replace the placeholder with your actual API key:

```text
OPENROUTER_API_KEY=your_actual_openrouter_api_key_here

```

### 3. Run the Application

Once the `.env` file is properly configured with your credentials, install your required dependencies and run the application as usual. The project will automatically detect and load your environment variables securely.

---

### 💡 Pro Tip (For Developers)

Never commit your `.env` file to version control. The project's `.gitignore` is already configured to block it, ensuring that your private credentials remain secure on your local machine.
