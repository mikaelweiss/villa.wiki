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