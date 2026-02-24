# 🤖 Mahlo's AI Demos - Claude API Integration

Zero data retention. POPIA compliant. Enterprise privacy by design.

## Live Demos

- **AI Chatbot**: Ask anything about business strategy, AI, technology
- **Document Summarizer**: Paste contracts, reports, proposals → Get instant summaries

Both use Claude API with zero data retention. No tracking. No storage.

## Quick Start

### 1. Get Claude API Key
1. Go to https://console.anthropic.com/
2. Create API key
3. Copy the key

### 2. Add to Netlify
1. Go to your Netlify site
2. Site Settings → Build & Deploy → Environment
3. Click **Edit Variables**
4. Add: `ANTHROPIC_API_KEY` = your key
5. Save & redeploy

### 3. Test
Visit your site and click the demo links

## Files

```
├── index.html              Landing page with demo links
├── chatbot_demo.html      AI chatbot (Claude API)
├── summarizer_demo.html   Document summarizer (Claude API)
├── .env.example           Template (use for reference)
├── .gitignore            Prevents .env from committing
├── netlify.toml          Netlify config
└── GITHUB_SETUP.md       Full setup instructions
```

## Features

✅ **Zero Data Retention** - Messages deleted immediately  
✅ **POPIA Compliant** - No personal data stored  
✅ **GDPR Aligned** - Enterprise privacy standards  
✅ **Mobile Responsive** - Works on all devices  
✅ **Client-Side Processing** - Users control data  
✅ **No Tracking** - No analytics, no profiling  

## Security

- API key stored in Netlify environment variables (never in GitHub)
- No sensitive data in code
- `.gitignore` prevents accidental commits
- Auto-deploy on push

## Deploy

```bash
git push origin main
# Netlify auto-deploys in ~30 seconds
```

## Troubleshooting

**"API Key not configured"?**
- Check Netlify environment variable is set
- Redeploy site (Deploys → Retry)
- Wait 30 seconds and refresh

**Site not updating?**
- Check GitHub shows your commit
- Check Netlify Deploys tab for new build
- Refresh browser (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)

## API Used

- **Claude API** (Anthropic)
- Model: `claude-opus-4-20250805`
- Max tokens: 1024
- System prompts optimized for business use

## Privacy & Ethics

These demos follow strict privacy principles:

1. **Your data stays yours** - Messages processed and deleted immediately
2. **No tracking** - No analytics, cookies, or profiling
3. **Transparent** - Privacy notice visible in UI
4. **Compliant** - POPIA Act 4 of 2013 aligned
5. **Ethical** - No dark patterns, no data sales

## Support

Check `GITHUB_SETUP.md` for detailed instructions.

---

Built by Mahlo Kgotleng | AI Consultant | South Africa  
🔒 POPIA Compliant | GDPR Aligned | Zero Data Retention
