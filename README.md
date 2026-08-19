<h1 align="center">Alen Roy - Portfolio</h1>

<p align="center">
  <strong>A modern, responsive, and customizable portfolio for Alen Roy</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.0.1-black?style=for-the-badge&logo=next.js" alt="Next.js 16.0.1">
  <img src="https://img.shields.io/badge/React-19.2.0-blue?style=for-the-badge&logo=react" alt="React 19.2.0">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.x-38B2AC?style=for-the-badge&logo=tailwind-css" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License">
</p>

---

## Overview

A professional portfolio website built with **Next.js 16**, **React 19**, and **Tailwind CSS 4**. Features a modern App Router architecture, server components, and data-driven configuration for easy customization.

## Features

- ✅ Cutting-edge tech stack (Next.js 16, React 19, Tailwind CSS 4)
- ✅ Fully responsive design
- ✅ SEO optimized with the Next.js Metadata API
- ✅ Data-driven configuration
- ✅ Contact form
- ✅ Dark theme with Lottie animations
- ✅ Docker support

## Sections

| Section           | Description                                         |
| ----------------- | --------------------------------------------------- |
| Hero              | Eye-catching introduction with animated elements    |
| About             | Personal information and professional summary       |
| Experience        | Work history and professional accomplishments       |
| Skills            | Technical skills with animated marquee display      |
| Projects          | Showcase of best work with descriptions and links   |
| Education         | Academic background and certifications              |
| Contact           | Get in touch form and contact details               |

## Installation

### Prerequisites

- **Node.js** v18.17.0+ (Node.js 20+ recommended)

### Setup

```bash
# 1. Install dependencies
npm install

# 2. Create environment variables file
cp .env.example .env

# 3. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Your deployed app URL
NEXT_PUBLIC_APP_URL=https://your-domain.com

# Telegram Bot Configuration (optional, for contact form notifications)
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here

# Gmail Configuration (optional, for contact form emails)
GMAIL_PASSKEY=your_gmail_app_password
EMAIL_ADDRESS=your_email@gmail.com
```

> **Note**: Contact form features require either Telegram or Gmail configuration (or both).

## Customize Your Portfolio Data

All portfolio content is managed through data files in the `utils/data/` folder:

- `personal-data.js` – Name, bio, designation, contact info, social links, resume link
- `experience.js` – Work experience and job history
- `projects-data.js` – Portfolio projects
- `skills.js` – Technical skills
- `educations.js` – Academic background
- `contactsData.js` – Contact form configuration

Place your profile picture in the `public/` directory as `profile.png` (or update the `profile` field in `personal-data.js`).

## Deployment

### Vercel (Recommended)

1. Push this repository to GitHub
2. Import it at [Vercel](https://vercel.com/new)
3. Add environment variables in **Settings** → **Environment Variables**
4. Deploy

### Docker

```bash
docker build -t alenroy-portfolio:prod -f Dockerfile.prod .
docker run -d -p 80:3000 --name portfolio alenroy-portfolio:prod
```