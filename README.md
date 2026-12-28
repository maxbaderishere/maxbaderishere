# Hi, I'm Max 👋

I'm a Python backend developer and programming teacher in Florianópolis, Brazil. I build APIs with FastAPI and PostgreSQL, and I'm the founder of [Atlantic School](https://atlantic-school.com.br/), a coding school inside Minecraft.

**Open to a full-time backend role and to freelance projects:** [maksim.bader@gmail.com](mailto:maksim.bader@gmail.com)

## How I ended up building a school in Minecraft

For the past year I've been teaching kids to code at an online programming school. The idea there is great: no mods to install, you just join a Minecraft server, write code in the browser, and it changes the world around you.

I was learning FastAPI at the time, and I kept wondering: what if a server plugin took its commands from an API? I tried it, it worked, and the experiment grew into a platform of my own, with a website, an API and Minecraft server plugins.

## The decision I'm most proud of

In [atlantic_school](https://github.com/maxbaderishere/atlantic_school), student code runs in the student's own browser. Only the calls that touch the Minecraft world go to the server, so loops, math and logic never wait for the network.

```mermaid
flowchart TD
    blocks[Block editor] -->|generates Python| worker
    ide[Python IDE] --> worker[Python in the browser]
    worker -->|world commands only| api[FastAPI]
    api --> plugin[Plugin: a queue per student]
    plugin --> world[Minecraft world]
```

[See the full architecture on Miro](https://miro.com/app/board/uXjVE_FKP3M=/)

A few things I like about how it turned out:

- **One pipeline, two editors.** The Scratch-like block editor generates Python, so it reuses everything already built for the Python IDE.
- **Several "Start" blocks at once.** At first, only the first one ran. Now each becomes a Python generator, and a scheduler lets them take turns.
- **One student can't overload the server.** Every student has a limited command queue, and the plugin works through the queues in turn.

The project also gave me hands-on practice with JWT authentication, user roles, and the Mercado Pago and PayPal APIs.

## Other projects

- **[bookstore_api](https://github.com/maxbaderishere/bookstore_api)**: a bookstore backend with a cart, orders and a Redis cache. Row locks keep parallel orders from selling more books than are in stock.
- **[LagoaAssistant](https://github.com/maxbaderishere/LagoaAssistant)** *(in development)*: a self-hosted AI chat API for several users, with cloud and local models, conversation memory and token budgets.
- **[Url-Shortener](https://github.com/maxbaderishere/Url-Shortener)**: a small service that counts visits in a background worker and has 100% test coverage.

## How I work with AI

I build with Claude Code and Codex, and I'm open about it. I design the architecture and make the decisions, and agents help me write the code. That's how one person can take on a project with a backend, a frontend and Java plugins.

## Stack

**Every day:** Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, pytest, Docker, Git<br>
**Learning now:** Django REST Framework<br>
**Languages:** Russian (native), English (fluent), Portuguese (fluent)

## Get in touch

[Email](mailto:maksim.bader@gmail.com) · [LinkedIn](https://www.linkedin.com/in/maksim-bader-baer) · [Telegram](https://t.me/helloisthatracky)
