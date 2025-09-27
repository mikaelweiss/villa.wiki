## Getting the environment set up

You set up the environment following these steps:
1. Duplicate the .env.example file
2. Rename it to .env
3. Check your ~/.gitignore file and make sure there's a line that says .env so that you know it's not tracked by git so you don't accidentally add it.
4. Go to the firebase console and go to the settings for the Villa app. That's where the keys are.

Also, here are the formats that work when you add it to the .env file:

- `KEY=value` (basic format)
- `KEY="value with spaces"` (quoted for spaces/special chars)  
- `KEY='single quotes work too'`
- `KEY=` (empty value)
- `# This is a comment`

Note that in VSCode, the .env file has a custom icon. Note also that the .env file is grayed out. That means that it's not tracked by Git. Also note that the .env.example file is tracked by Git, so don't put the keys there.

This is an image of what the website looks like when the environment variables aren't set up:

<img width="833" height="735" alt="image" src="https://github.com/user-attachments/assets/2971bb1a-69d2-43cf-8487-9ea68b9cc376" />