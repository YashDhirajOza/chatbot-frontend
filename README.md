# Animated landing page for an image chatbot

The front door for a chatbot that describes images. The background is a ring that breathes: its "chaos" value goes slowly from 2 to 5 and back.

**[See it move](https://yashdhirajoza.github.io/chatbot-frontend/)**

```js
vantaEffect.options.chaos += chaosDirection;
if (chaos >= 5 || chaos <= 2) chaosDirection *= -1;
```

This repo has the page only. The "Let's Chat" button is not connected to a model.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
