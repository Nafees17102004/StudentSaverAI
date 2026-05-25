📋 Phase 1: The Foundation & Git (Immediate Setup)
☐ 1. Create your Project Tracker (README.md)
What to do: In the root/main folder of your project, create a file called README.md.

Description: Copy and paste this exact roadmap into that file. As you finish a step, change the empty bracket [ ] to a checked bracket [x]. This ensures that even if you open a new chat with an AI days from now, you can just paste your README.md file and the AI will know exactly where you left off.

☐ 2. Connect to GitHub Safely
What to do: In your terminal, run git init. Create a file named .gitignore inside your backend folder. Inside that file, type two lines: node_modules and .env.

Description: The .gitignore file is your shield. It tells Git never to upload your heavy package files or your secret API keys to the internet. Once this is done, link this project to a repository on your GitHub account.

⚙️ Phase 2: Building the Backend Brain (Node.js & Express)
☐ 3. Set Up Your Server Environment (.env and server.js)
What to do: Inside the backend folder, create your basic configuration files.

Description: Create a .env file to store your port numbers, database login links, and your Gemini API key securely. Then, create server.js to initialize Express, activate cors (so your frontend can talk to it safely), and make the server run on a local port (like http://localhost:5000).

☐ 4. Connect to MongoDB Data Storage (config/db.js)
What to do: Create a folder named config and a file named db.js inside it.

Description: Write a script using Mongoose that hooks your Node.js app directly to your MongoDB database software on your laptop. When you run your server, your terminal should print a message saying: "MongoDB Connected Successfully!"

☐ 5. Define Your Expense Schema (models/Expense.js)
What to do: Create a models folder and a file named Expense.js.

Description: Tell MongoDB exactly how an expense item looks. Your schema should have strict fields: a title (string), an amount (number), a category (string like Food, Travel, Books), and a timestamp (date/time when it was added).

☐ 6. Code the Logic Controls (controllers/expenseController.js)
What to do: Create a controllers folder and a file named expenseController.js.

Description: Write the JavaScript code for your core features:

An addExpense function that takes input data and saves it to MongoDB.

A getExpenses function that fetches all saved entries from MongoDB so they can be shown on screen.

☐ 7. Create the Network Routes (routes/expenseRoutes.js)
What to do: Create a routes folder and a file named expenseRoutes.js.

Description: Map out the API endpoints (URLs) for your backend. For example, when the frontend sends data to POST /api/expenses, it triggers your adding function. When it requests GET /api/expenses, it triggers your fetching function.

🤖 Phase 3: Unleashing the Gemini AI Integration
☐ 8. Get Your Free Google Gemini API Key
What to do: Open your browser, visit Google AI Studio, and generate a free API key. Paste it into your backend .env file.

Description: This key acts as your passport to talk directly to Google's massive AI servers completely for free.

☐ 9. Build the AI Analysis Feature (controllers/aiController.js & Routes)
What to do: Install the official Google AI package (npm install @google/genai) inside your backend folder. Create an AI controller file.

Description: Write a special backend function that pulls all your expenses out of your MongoDB database, packages them into a clean text format, and sends them to Gemini with a clear instruction: "Look at these student expenses and provide exactly three brief, practical budgeting tips in plain English." Create a route (GET /api/ai/insights) to run this code.

🌐 Phase 4: Building the Face (Frontend & JavaScript Connection)
☐ 10. Design the Layout (frontend/index.html)
What to do: Create your user interface inside your empty frontend folder.

Description: Build a clean dashboard structure containing a box to view your current budget balance, a neat form with text input fields to type new expenses, and a dedicated sidebar panel reserved specifically for displaying the AI's advice.

☐ 11. Style the Interface (frontend/style.css)
What to do: Use CSS grid layout rules and professional color palettes.

Description: Style the dashboard cleanly using modern dark blue, dark grey, and crisp white shades. This completely avoids any "cartoonish" or amateur feeling and makes it look like a highly mature web application.

☐ 12. Write the Frontend Control Brain (frontend/app.js)
What to do: Write frontend JavaScript code to manage form events.

Description: Use the built-in browser fetch() function to bridge the frontend and backend together:

When the user clicks "Submit", send the form text directly to your backend API route.

When the webpage loads up fresh, fetch all history items from your database and print them cleanly onto the UI.

Add a button that calls your backend AI route, waits for Google to reply, and prints Gemini's budget analysis right into the dashboard sidebar.

🚀 Phase 5: Final Check & Portfolio Presentation
☐ 13. System Test Run
What to do: Run both backend and frontend servers together.

Description: Type in an item (e.g., "Food - 120 INR"). Refresh your web page to guarantee the item stays visible on your screen (proving your database connection works). Hit the AI button to ensure you get active smart feedback from Gemini.

☐ 14. Polish Your Profile For University Professors
What to do: Clean up your final project documentation file.

Description: Rewrite your main README.md file to showcase your engineering approach. Explain that you used an agile split-project methodology, show screenshots of your work, and list the technologies used (MERN architecture with Google Gemini AI API).