Room Designer

I built this as a personal project because I wanted to polish my technical skills and make something that I think is usegul. It's a 3D room planner where you can drag furniture around by hand, describe a room and have Gemini lay it out for you, upload a photo and have it pick out the furniture, or just talk through what you want and have it transcribed.

It's two separate pieces. The client folder is the React and Three.js app that runs in your browser. The server folder is a small Express server that keeps the API keys and makes the calls to Gemini, Google Cloud Vision, and ElevenLabs. The browser never talks to those services directly, which is how the keys stay out of the frontend.

To run it you'll need an API key for each service. Gemini keys come from aistudio.google.com/app/apikey and there's a free tier. For Google Cloud Vision you have to enable the Vision API in the Cloud console and then make a key under Credentials. ElevenLabs keys are in your account settings at elevenlabs.io/app/settings/api-keys.

Here are the instructions to use it: Start with the server. Copy the example env file, paste your three keys into it, and start it up:

cd server
cp .env.example .env
npm install
npm run dev

It runs on http://localhost:3001. Then in a second terminal, start the client:

cd client
npm install
npm run dev

That opens on http://localhost:5173.

Thanks for reading!
