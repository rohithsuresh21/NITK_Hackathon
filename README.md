<div align="center">

<img width="100%" alt="Social Saver AI" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:ea580c&height=220&section=header&text=Social%20Saver%20AI&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Send%20a%20link%20on%20WhatsApp%2C%20find%20it%20later&descSize=17&descAlignY=58"/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-1C69FF?style=for-the-badge&logo=googlegemini&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white) ![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)

### [🎬 Watch the demo](https://youtu.be/krQpA2Bh9T8)

</div>

---

## ✨ What it does

Links saved in chats and "saved" folders are easy to lose. Send one to a WhatsApp bot with a few words about it, and it lands on a web dashboard you can search and filter. Built for a hackathon at NITK.

| | Feature | Detail |
|:-:|---|---|
| 💬 | **WhatsApp input** | No new app to install |
| 🧠 | **Gemini 2.5 Flash** | Writes up the link from the words you send |
| 🏷️ | **Source tags** | Instagram, Twitter or blog |
| ⚡ | **Live dashboard** | New saves appear through Firebase |

## 🧭 How it works

```mermaid
flowchart LR
  W[WhatsApp] --> T[Twilio webhook] --> F[Flask] --> G[Gemini 2.5 Flash]
  F --> D[(Firebase Realtime Database)] --> B[Web dashboard]
```

## ⚡ Run it

```bash
git clone https://github.com/rohithsuresh21/NITK_Hackathon.git
cd NITK_Hackathon
pip install -r requirements.txt
```

1. Put your Firebase `serviceAccountKey.json` in the project folder.
2. Replace the placeholder Gemini key in `app.py`, and the placeholder Firebase settings in `index.html`.
3. Run `python app.py`, expose port 5000 over https, and set `<your address>/whatsapp` as the webhook in the Twilio WhatsApp sandbox.
4. Open `index.html` in a browser.

Do not commit real keys.

## 🔍 Good to know

- This is a hackathon prototype for local use. It does not verify webhook senders and has no sign-in, so do not expose it publicly as it stands.
- Gemini does not open the link; it works from the URL and your words.

---

<div align="center">

Built by **[Rohith M S](https://github.com/rohithsuresh21)** · IIT Indore

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:ea580c,100:0f172a&height=100&section=footer"/>

</div>
