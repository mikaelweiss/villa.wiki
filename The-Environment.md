## What is the environment?
Environment variables are key-value pairs that store configuration data outside your code. They're like settings that your website can read at runtime.

**How they work:**
- Set on your server/hosting platform (like `DATABASE_URL=xyz123`)
- Your code reads them using functions like `process.env.DATABASE_URL` (Node.js) or `os.getenv()` (Python)
- Different values for different environments (development, staging, production)

**Why use them:**
- Keep secrets (API keys, passwords) out of your code
- Easy configuration changes without code updates
- Different settings per environment (dev vs production databases)

**Example:**
```javascript
// Instead of hardcoding:
const apiKey = "abc123";

// Use an environment variable:
const apiKey = process.env.API_KEY;
```

This way your sensitive data stays secure and your app adapts to different environments automatically.

## Getting the environment set up

If you see this, then you still need to set up the environment:

<img width="833" height="735" alt="image" src="https://github.com/user-attachments/assets/2971bb1a-69d2-43cf-8487-9ea68b9cc376" />

You set up the environment following these steps:
1. Create a .env file.
2. Make sure that your ~/.gitignore file has .env in it.
3. Duplicate the .env.example file with the keys.
4. Go to the firebase console and go to the settings for the Villa app. That's where the keys are.

Note that in VSCode, the .env file has a custom icon. Note also that the .env file is grayed out. That means that it's not tracked by Git. Also note that the .env.example file is tracked by Git, so don't put the keys there.