# AI Chatbot Setup Instructions

## 🤖 How to Enable Real AI (GPT-4) in the Chatbot

The chatbot is now configured to work with OpenAI's GPT-4o-mini API. Follow these steps to activate it:

### Step 1: Get an OpenAI API Key

1. Go to [OpenAI Platform](https://platform.openai.com/api-keys)
2. Sign up or log in to your account
3. Click "Create new secret key"
4. Copy the API key (it starts with `sk-`)
5. **Important**: Save it somewhere safe - you won't be able to see it again!

### Step 2: Add Your API Key to the Chatbot

1. Open `rusty-ai-chatbot.html` in a text editor
2. Find this line (around line 615):
   ```javascript
   const OPENAI_API_KEY = 'YOUR_OPENAI_API_KEY_HERE';
   ```
3. Replace `YOUR_OPENAI_API_KEY_HERE` with your actual API key:
   ```javascript
   const OPENAI_API_KEY = 'sk-your-actual-key-here';
   ```

### Step 3: Enable Real AI Mode

1. Find this line (around line 617):
   ```javascript
   const USE_REAL_AI = false;
   ```
2. Change it to:
   ```javascript
   const USE_REAL_AI = true;
   ```

### Step 4: Test the Chatbot

1. Open `rusty-ai-chatbot.html` in your web browser
2. Try asking questions like:
   - "Tell me about Rusty's governance work"
   - "How does Rusty support Japan initiatives?"
   - "What are Rusty's core strengths?"

## 💰 Cost Information

- **Model**: GPT-4o-mini (cost-effective)
- **Approximate cost**: $0.15 per 1M input tokens, $0.60 per 1M output tokens
- **Typical conversation**: A few cents per session
- **Budget tip**: Set usage limits in your OpenAI account dashboard

## 🔄 Fallback Mode

If you don't add an API key or set `USE_REAL_AI = false`, the chatbot will use **mock responses** based on Rusty's profile data. This works offline and is free, but responses are pre-programmed and less flexible.

## 🔒 Security Notes

- **Never commit your API key to Git/GitHub**
- Add `rusty-ai-chatbot.html` to `.gitignore` if sharing code
- Consider using environment variables for production deployments
- Monitor your OpenAI usage dashboard regularly

## 🎯 What the AI Knows

The AI has been trained with accurate information about Rusty:
- Personal details (name, location, education, languages)
- Role at IBM UK Consulting - Cybersecurity
- Core strengths (governance, cross-cultural communication, etc.)
- Key work areas (Japan initiatives, events, stakeholder management)
- Collaborators (Mark Pearce, Stu Orton, John Mundell, Georgie Cohen)
- Communication style and personal brand

## 🐛 Troubleshooting

**"API error: 401"**
- Your API key is invalid or expired
- Check you copied the full key correctly

**"API error: 429"**
- You've exceeded your rate limit
- Wait a few minutes or upgrade your OpenAI plan

**Chatbot not responding**
- Check browser console (F12) for errors
- Verify `USE_REAL_AI` is set correctly
- Ensure you have internet connection

**Getting mock responses instead of AI**
- Verify `USE_REAL_AI = true`
- Check API key is not still `YOUR_OPENAI_API_KEY_HERE`

## 📞 Support

For OpenAI API issues: https://help.openai.com/
For chatbot code issues: Check the browser console for error messages

---

**Ready to go!** Once configured, your chatbot will provide intelligent, context-aware responses about Rusty's work at IBM. 🚀