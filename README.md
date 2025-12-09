
#  Dog Lens AI 🐾

Welcome to Dog Lens AI! This is a beautiful, modern web application that uses the power of Google's Gemini AI to identify dog breeds from a photo. Simply upload an image or use your camera, and the AI will identify the breed, provide detailed information, and even open a chat for you to ask more questions!

This project was built with a focus on excellent UI/UX, performance, and ease of use, mimicking the fluid experience of apps like Google Lens.

## ✨ Features

-   **📸 Image & Camera Input**: Upload a photo file or use your device's camera in real-time.
-   **🧠 AI-Powered Breed Identification**: Utilizes the `gemini-2.5-flash` model to quickly and accurately identify the dog's breed from the image.
-   **📚 Detailed Breed Information**: Fetches a comprehensive profile for the identified breed, including origin, lifespan, size, temperament, health concerns, and dietary needs.
-   **💬 Conversational AI Chat**: Ask follow-up questions about the breed in a natural, streaming chat interface.
-   **💅 Stunning & Responsive UI**: A sleek, modern interface built with TailwindCSS that looks great on all devices.
-   **🚀 Zero-Build Setup**: Runs directly in the browser using ES Modules and an import map, with no complex build steps required.

## 🛠️ Tech Stack

-   **React 18**: For building the user interface.
-   **TypeScript**: For robust, type-safe code.
-   **@google/genai**: The official Google Gemini API client for web.
-   **TailwindCSS**: For styling the application.
-   **ES Modules (ESM)**: For a modern, browser-native module system.

## 📋 Prerequisites

Before you begin, ensure you have the following:

1.  **Git**: To clone the repository and manage versions.
2.  **Node.js & npm**: To run a local development server. We'll use the `serve` package.
3.  **Google Gemini API Key**: You need an API key to use the Gemini API. You can get one from [Google AI Studio](https://aistudio.google.com/app/apikey).

## 💻 Local Development

To run this application on your local machine, follow these steps.

1.  **Clone the repository (or download the files):**
    If you have the files, place them in a new folder.

2.  **Install a simple web server:**
    This project is designed to run without a build tool like Vite or Create React App. We just need a simple static server. The `serve` package is perfect for this.
    ```bash
    npm install -g serve
    ```

3.  **Set up your API Key:**
    The application is configured to read your Gemini API key from an environment variable named `API_KEY`. Since we are running a simple static server, we can't set this variable directly.

    **For local development only**, the easiest way to provide the key is to temporarily modify the `hooks/useGemini.ts` file.

    -   Open `hooks/useGemini.ts`.
    -   Find this line: `const API_KEY = process.env.API_KEY;`
    -   **Temporarily** replace it with your actual key:
        ```typescript
        // IMPORTANT: For local testing only. Do not commit this to GitHub.
        const API_KEY = "YOUR_GEMINI_API_KEY_HERE"; 
        ```
    -   **Remember to revert this change before committing your code to GitHub!**

4.  **Run the application:**
    From your project's root directory, run:
    ```bash
    serve
    ```
    This will start a local server. Open your browser and navigate to the URL it provides (usually `http://localhost:3000`).

## ☁️ Deployment to the Web

The best way to deploy this application is to use a modern hosting provider like **Vercel** or **Netlify**. These platforms integrate directly with GitHub and make it incredibly easy to manage environment variables (like your API key) securely.

### Step 1: Push Your Code to GitHub

First, get your project onto GitHub.

1.  Make sure you have reverted the change to `hooks/useGemini.ts` so your API key is not hard-coded. It should be:
    ```typescript
    const API_KEY = process.env.API_KEY;
    ```

2.  Initialize a Git repository and push your code:
    ```bash
    git init -b main
    git add .
    git commit -m "Initial commit of Dog Lens AI"
    git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
    git push -u origin main
    ```
    (Replace `YOUR_USERNAME` and `YOUR_REPOSITORY_NAME` with your details).

### Step 2: Deploy with Vercel (Recommended)

Vercel is a fantastic platform for deploying modern web apps. It's free for personal projects.

1.  **Sign Up**: Go to [vercel.com](https://vercel.com) and sign up with your GitHub account.

2.  **Import Project**: From your Vercel dashboard, click **"Add New..." -> "Project"**.

3.  **Select Repository**: Find the GitHub repository you just pushed and click **"Import"**.

4.  **Configure Project**: Vercel is smart, but since we don't have a standard framework, we'll give it a hint.
    -   It should correctly identify this as a project without a framework. No build command is needed.
    -   Expand the **"Environment Variables"** section.
    -   Add a new variable:
        -   **Name**: `API_KEY`
        -   **Value**: Paste your secret Google Gemini API key here.
    -   Click the **"Add"** button.

5.  **Deploy**: Click the **"Deploy"** button.

That's it! Vercel will build and deploy your site. In a few moments, you'll have a live, public URL for your Dog Lens AI application, with the API key securely managed by the Vercel platform.
