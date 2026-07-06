# 📋 Setup Guide

## Prerequisites

- Node.js v14 or higher
- npm or yarn
- PostgreSQL database or Supabase account
- ClickUp account with API access
- Gmail account (or other email service)

## Step 1: Clone Repository

```bash
git clone https://github.com/ummerjadoon/automation-showcase.git
cd automation-showcase
```

## Step 2: Install Dependencies

```bash
npm install
```

## Step 3: Get API Credentials

### ClickUp API Key
1. Go to ClickUp Settings → Settings → API
2. Generate a new API key
3. Copy the token

### Supabase Setup
1. Create account at supabase.com
2. Create a new project
3. Copy Project URL, Anon Key, Service Role Key

### Email Service (Gmail)
1. Go to myaccount.google.com
2. Security → App passwords
3. Generate app password for Mail

## Step 4: Configure Environment

```bash
cp .env.example .env
```

Edit .env with your credentials

## Step 5: Start Server

```bash
node server.js
```

Server should run on http://localhost:3000