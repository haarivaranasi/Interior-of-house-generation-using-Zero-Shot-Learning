🏠 Interior Design Studio

Interior Design Studio is a React-based web application that leverages a CLIP-powered AI processor to generate unique room designs, analyze existing layouts, and deliver personalized style suggestions.

✨ Key Features

🎨 AI-Generated Designs with CLIP – Harnesses a CLIP-based model to understand text prompts and produce realistic, style-consistent room designs.

🛋 Room Layout Analysis – Upload an image of your space (JPG, PNG, WebP, or AVIF up to 5MB) and receive AI-powered furniture arrangement recommendations.

⚙️ Adjustable Design Parameters – Fine-tune style adherence, detail level, and output quantity to match your preferences.

📐 Prebuilt Design Presets – Jump-start inspiration with ready-to-use styles like Modern Living Room, Cozy Bedroom, Rustic Kitchen, and more.

💡 Intelligent Suggestions – Discover curated ideas for room types, design styles, colors, and materials.

⬇️ Easy Downloads – Save generated designs to your device instantly.

🛠 Tech Stack

Frontend: React, Axios, Tailwind CSS, React Spinners

AI Processing: CLIP-based model for prompt-to-image generation and analysis

State Management: React Hooks (useState, useEffect)

Backend API: Accepts text prompts and image uploads for AI processing

File Handling: Supports JPG, PNG, WebP, AVIF (max 5MB)

🚀 Getting Started
1️⃣ Clone the Repository
git clone https://github.com/yourusername/interior-design-studio.git
cd interior-design-studio

2️⃣ Install Dependencies
npm install

3️⃣ Configure the API Endpoint

Create a .env file in the project root:

REACT_APP_API_URL=https://your-api-endpoint.com

4️⃣ Start the Development Server
npm start


Your app will be available at http://localhost:3000.

📸 How to Use

Upload a Room Image (optional) for layout analysis.

Enter a Prompt or choose from prebuilt design presets.

Adjust Settings for quality, detail, and number of outputs.

Generate Designs and review AI-enhanced concepts.

Download the designs you love.

🧪 Running Tests
npm test

📄 License

This project is licensed under the MIT License – see the LICENSE file for details.
