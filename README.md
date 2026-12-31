Reaction Timer Game
A simple reaction-time game built with Vue 3 and Vite. Start a round, wait for the green block to appear, then click it as quickly as possible. Your reaction time is displayed in milliseconds with a simple performance message.

Features
* Start a new reaction-time round.
* The green block appears after a random delay of approximately 2–7 seconds.
* Click the block to record your reaction time.
* View your result in milliseconds.
* Receive a result message based on your reaction time.
* Play again and try to improve your score.
* Responsive layout for smaller screens.
  
Built With
* Vue 3 — UI and component-based application logic.
* Vite — development server and production build tool.
* JavaScript, HTML, and CSS.
  
Getting Started
Requirements
* Node.js ^22.18.0 or >=24.12.0
* npm

1. Clone or download the project
If you downloaded the project as a ZIP file, extract it and open the reaction-timer folder in your terminal.

2. Install dependencies
npm install

3. Start the development server
npm run dev
Open the local URL printed in your terminal (usually http://localhost:5173).

Available Scripts
Command	Description
npm run dev	Starts the Vite development server.
npm run build	Builds the app for production in the dist folder.
npm run preview	Previews the production build locally.

How to Play
1. Click Start Game.
2. Wait for the green block to appear. The waiting time is randomized, so do not click early.
3. As soon as the block appears, click it.
4. Your reaction time appears in milliseconds.
5. Click Play Again to start another round.

Reaction-Time Messages
The result component currently uses these thresholds:
Reaction time	Message
Less than 250 ms	“You are too fast. Are you cheating...?”
250–499 ms	“You are normal. Try faster...”
500 ms or more	“You are an old man. Slow hands haha...”
These messages are playful labels for the game, not a scientific assessment.

Project Structure
reaction-timer/
├── public/
├── src/
│   ├── components/
│   │   ├── Block.vue       # Delayed green block and reaction-time measurement
│   │   └── Result.vue      # Displays the score and result message
│   ├── App.vue             # Main game state and component coordination
│   └── main.js             # Creates and mounts the Vue application
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js

How It Works
* App.vue manages the game state (isPlaying, delay, score, and end). It starts a round, chooses a random delay, and receives the final score from the block component.
* Block.vue receives the delay through a prop. After the delay, it displays the green block, records the start time with performance.now(), and calculates the elapsed time when the block is clicked. It sends the score to the parent using the endGame custom event.
* Result.vue receives the score through a prop and displays the reaction time and a message selected with conditional rendering.
* main.js creates the Vue app and mounts the root component to the #app element.

Vue Concepts Practiced
This project is a beginner-friendly exercise in:
* Single-file components (.vue files)
* Component registration and reuse
* data() for component state
* Methods and event handling (@click)
* Props for passing data from parent to child
* Custom events ($emit) for child-to-parent communication
* Conditional rendering (v-if, v-else-if, v-else)
* Attribute binding (:delay, :score, :disabled)
* Lifecycle hooks (mounted)
* JavaScript timers (setTimeout)
* Measuring elapsed time with performance.now()

Future Improvements
Possible next steps include:
* Add a countdown or “wait” message during the random delay.
* Detect and handle clicks that happen before the block appears.
* Add a best-score tracker using localStorage.
* Add multiple rounds and calculate an average reaction time.
* Add a restart or reset control.
* Improve keyboard accessibility.
  
Live Demo link - https://reaction-timer-virid.vercel.app
