# 46 Circuits Auto Spa — Google Ads questionnaire

Temporary, mobile-friendly form the shop owner can open from a WhatsApp link and fill in.

This is a planning form only. It is not affiliated with Google. It does not collect passwords or payment details.

## Live URL

https://littlesteps-dot.github.io/46circuits-ads-form/

Source repo: https://github.com/littlesteps-dot/46circuits-ads-form

This can later be moved to a digibillmate domain (DNS/hosting was not available when the form was created).

## How answers are received

The owner taps **Send answers on WhatsApp**. That tries to open a WhatsApp chat with 917010029710, answers pre-filled.

On Android it first tries the native `whatsapp://send?phone=...&text=...` app link, then falls back to `https://api.whatsapp.com/send?phone=...&text=...` if the app does not open.

If that chat link still fails, they can tap **Send without number (choose chat)**, which opens WhatsApp without a phone number so they can pick the contact. They can also tap **Copy answers** and paste the text.

The destination number is set in one constant, `WA_NUMBER`, in `index.html`. If that constant is left empty, the numbered buttons also omit the phone.

## Limits

- GitHub Pages stays up as long as this public repository exists.
- The pre-filled WhatsApp text is kept short (ASCII, compact labels). Encoded text is trimmed to stay under 900 characters. The full answers are copied first if trimming is needed.
- Logo and photos are not uploaded here; they should be sent on WhatsApp.

## Source

Local HTML source is kept in `/workspace/46circuits-form/`.
