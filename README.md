# Doc4<FN

Physio at home, with your webcam watching your form. Built by a team of four at YRHacks 2023, where it won Best Use of AI. [Devpost](https://devpost.com/software/doc4-fn)

Describe an injury to GPT and it suggests rehab exercises with sets and reps, or open the doctor chat. The tracker pages follow your joints with PoseNet, and the shoulder page graphs your range of motion.

## Run it

```bash
npm install
npm start
```

Then open http://localhost:3000. The AI chat needs an OpenAI key in `public/chatai.js`. That file is sent to the browser, so only add a key locally and don't commit it.

Built with Express, Socket.IO, ml5.js and the OpenAI API.
