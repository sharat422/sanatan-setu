# Sanatan Setu (सनातन सेतु)

A bridge to Dharma and to each other: a web app for learning about Hindu Dharma and connecting with Hindu people across India.

## Features

- **Learn**: Dharma, Karma, Moksha, the four yogas, scriptures, sampradayas and the six darshanas
- **Devi-Devta**: 15 deities with their symbols, vahanas, festivals and mantras
- **Festivals**: calendar for India (Dec 2026 – Dec 2027) with a countdown to the next festival
- **Tirthas**: Char Dham, 12 Jyotirlingas, Shakti Peethas and major temples, filterable by state
- **Mantra & Japa**: mantras in Devanagari with meaning, plus a 108-bead japa counter
- **Community**: member profiles, a satsang board and events with RSVP
- **Ask a Question**: an AI guide to Hindu stories, rituals and philosophy

## Running it

It is a single self-contained `index.html`. The learning pages, calendar, temples and japa counter work in any browser.

The community and "Ask a Question" features use the Claude artifact runtime (`claude.use("db")`, `claude.use("sample")`, `claude.use("user")`). They work when the page is opened as a Claude artifact. In a plain browser they show a sign-in notice. To host it on your own server you would need to replace those calls with a backend of your own (for example Firebase or Supabase) and an AI API.

Festival dates follow the lunar-solar panchang and can differ by a day between regions. Confirm them with your local panchang or mandir.
