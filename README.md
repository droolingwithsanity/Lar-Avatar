# Lar-Avatar
This is an AI assistant run locally using Ollama. 
🪞 The Magic Mirror: User Experience Guide
Welcome to your Personal Assistant. This isn't just a mirror—it’s a window into an AI ecosystem powered by FastAPI, Ollama (Llama 3), and 3D Visualization.

🎭 1. Understanding "Personas"
The most unique feature of this mirror is its ability to change its Soul and Body instantly.

The Body (3D Avatar): The character looking back at you is a live-rendered GLB model. It isn't a video; it is a digital being that reacts in real-time.

The Soul (System Prompt): Behind the scenes, we use Llama 3 (a state-of-the-art Large Language Model). When you switch personas, we change the "instructions" the AI follows.

Example: Switching to the "Professor" persona tells the backend to be formal and educational. Switching to "Jarvis" makes it witty and concise.

🗣️ 2. Conversing with the Mirror
The mirror uses a "Listen-Think-Speak" loop that happens in milliseconds:

Listening: When you speak, the mirror uses SpeechRecognition. It captures your audio and streams it to the FastAPI backend.

Thinking: Your words are converted to text and sent to Ollama. Ollama processes your request locally on your hardware—meaning your conversations stay private and never leave your home network.

Speaking: The AI’s text response is turned back into a voice. While the audio plays, the Websocket sends a signal to the 3D Avatar to start its "Talking" animation, syncing the lips to the sound.

🛠️ 3. The Admin Suite (Behind the Glass)
For the "Architects" of the mirror, the Vite-powered Admin Suite allows you to customize the experience without touching a single line of code:

Avatar Upload: Drag and drop a new .glb file to change the assistant's appearance.

Persona Creator: Define how the AI should act. You can set the "Temperament," "Expertise," and "Greeting" for new personas.

Live Monitoring: Watch the "Brain" work. The Admin Suite shows you the real-time logs of what the AI is thinking before it speaks.

🚀 4. Pro-Tips for Users
Wake Words: The mirror is always alert. Start your sentence clearly to ensure the microphone picks up the full context.

Persona Swapping: You can say, "Switch to the Fitness Coach" or "Act like a Chef," and the mirror will update both its 3D appearance and its knowledge base instantly.

Privacy First: Because this project uses Docker to host everything locally, no audio or text is sent to the cloud. What happens in front of the mirror, stays in front of the mirror.
