# QR Code Update Guide

## Overview
The presentation includes a functional QR code on Slide 1 that links to the AI chatbot. The QR code is dynamically generated using the qrcode.js library and styled to match the cyber-green theme.

## Current Configuration
- **Current URL**: `https://rusty-gillett-ibm.github.io/chatbot`
- **QR Code Size**: 150x150px (130x130px actual QR code with 10px padding)
- **Color Scheme**: Cyber-green (#00ff41) on dark background (#0a0e27)
- **Error Correction**: High (Level H)

## How to Update the QR Code URL

### Step 1: Locate the Function
Open `CyberSecurity_12Month_Review_Enhanced.html` and find the `generateQRCode()` function (around line 1066).

### Step 2: Update the URL
Find this line:
```javascript
const chatbotURL = 'https://rusty-gillett-ibm.github.io/chatbot';
```

Replace with your actual deployment URL:
```javascript
const chatbotURL = 'https://your-actual-domain.com/chatbot';
```

### Step 3: Update the Link
Also update the clickable link in the HTML (around line 361):
```html
<a href="https://your-actual-domain.com/chatbot" target="_blank" rel="noopener noreferrer">
```

### Step 4: Test
1. Save the file
2. Open in a browser
3. Verify the QR code appears with the cyber-green glow effect
4. Test scanning with a mobile device
5. Test clicking on desktop (should open in new tab)

## Features
- ✅ **Functional QR Code**: Scannable with any QR code reader
- ✅ **Themed Styling**: Cyber-green color with glow animation
- ✅ **Responsive**: Adjusts size on mobile devices
- ✅ **Interactive**: Clickable on desktop, scannable on mobile
- ✅ **High Quality**: Uses high error correction level for reliability

## Deployment Options

### Option 1: GitHub Pages
```
https://[username].github.io/[repository]/chatbot
```

### Option 2: Custom Domain
```
https://rusty-chatbot.com
```

### Option 3: IBM Cloud
```
https://rusty-chatbot.mybluemix.net
```

### Option 4: Local Testing
For local testing, you can use:
```
http://localhost:8000/rusty-ai-chatbot.html
```
Note: QR codes with localhost URLs only work on the same network.

## Troubleshooting

### QR Code Not Appearing
1. Check browser console for errors
2. Verify qrcode.js library is loading from CDN
3. Ensure `generateQRCode()` function is being called

### QR Code Wrong Color
The colors are set in the `generateQRCode()` function:
```javascript
colorDark: '#00ff41',  // Cyber-green
colorLight: '#0a0e27', // Dark background
```

### QR Code Not Scanning
1. Ensure URL is valid and accessible
2. Check error correction level (currently set to High)
3. Verify QR code size is adequate (130x130px minimum)

## Technical Details

### Library Used
- **qrcode.js** v1.0.0 from cdnjs.cloudflare.com
- Lightweight, no dependencies
- Generates QR codes as canvas elements

### Browser Compatibility
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS/Android)

### Performance
- QR code generates on page load
- Minimal performance impact (~50ms generation time)
- No external API calls required

## Best Practices

1. **Use HTTPS**: Always use secure URLs for production
2. **Test Scanning**: Verify QR code works on multiple devices
3. **Keep URL Short**: Shorter URLs create simpler QR codes
4. **Update Both Places**: Remember to update both the JavaScript and HTML link
5. **Document Changes**: Add comments when updating the URL

## Support
For issues or questions, refer to:
- qrcode.js documentation: https://github.com/davidshimjs/qrcodejs
- Presentation enhancement guide: `PRESENTATION_ENHANCEMENT_GUIDE.md`