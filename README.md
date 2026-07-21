# Dream Sketch — Nano Banana Backend

This tiny server is the only place your Google Gemini API key lives.
Dream Sketch (index.html) sends prompts here; this server calls Google's
Gemini "Nano Banana" image model and sends the finished image back.
The key never reaches the browser.

## 1. Get a Gemini API key (with billing enabled)

1. Go to https://aistudio.google.com/apikey and sign in with a Google account.
2. Click **Create API key**, choose/create a Google Cloud project.
3. **Enable billing** on that project — the free tier does NOT support
   image generation. Nano Banana costs roughly $0.13–$0.24 per image.
4. Copy the API key somewhere safe. You will paste it into an environment
   variable in step 3 below — never into the frontend code.

## 2. Run it locally (optional, to test)

```bash
cd backend
npm install
GEMINI_API_KEY=your_key_here npm start
```

Visit `http://localhost:3000/health` — it should show `keyConfigured: true`.

## 3. Deploy it somewhere public (pick one)

### Render.com (free tier available, easiest)
1. Push the `backend` folder to a GitHub repo.
2. On render.com → New → Web Service → connect the repo.
3. Build command: `npm install` — Start command: `npm start`.
4. Under **Environment**, add `GEMINI_API_KEY` = your key.
5. Deploy. You'll get a URL like `https://dream-sketch-api.onrender.com`.

### Railway.app
1. New Project → Deploy from GitHub repo (the `backend` folder).
2. Add variable `GEMINI_API_KEY` in the Variables tab.
3. Railway gives you a public URL automatically.

### Fly.io / a VPS
Any host that runs Node 18+ works — just set the `GEMINI_API_KEY`
environment variable and run `npm start`.

## 4. Connect the frontend

Open `index.html`, find this line near the top of the `<script>` section:

```js
const NANO_BANANA_BACKEND_URL = ''; // e.g. 'https://your-app.onrender.com'
```

Paste your deployed URL in between the quotes (no trailing slash), e.g.:

```js
const NANO_BANANA_BACKEND_URL = 'https://dream-sketch-api.onrender.com';
```

Save, re-upload `index.html` to your site. Image generation (both the
"สร้างภาพด้วย AI" button and the chatbot) will now use Nano Banana.

**If `NANO_BANANA_BACKEND_URL` is left blank, or the backend is ever
unreachable, the app automatically falls back to the free Pollinations
model** so it never breaks for users — check your browser console for a
"Nano Banana unavailable, falling back to Pollinations" message if that
happens unexpectedly.

## Notes
- Style-preview thumbnails on the Home screen still use the free
  Pollinations model on purpose (they load automatically just from
  browsing the app, and would otherwise rack up Nano Banana costs
  every time someone opens the app). Only the final "Generate" action
  and chatbot image requests use Nano Banana.
- CORS is open (`app.use(cors())`) so any site can call this backend.
  If you want to restrict it to only your domain, change that line to
  `app.use(cors({ origin: 'https://yourdomain.com' }))`.


## Recommended .env setup

Create a .env file containing:

```env
GEMINI_API_KEY=your_key_here
PORT=3000
```

The server now loads environment variables automatically using dotenv.
