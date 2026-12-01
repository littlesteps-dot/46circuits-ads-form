# 46 Circuits Auto Spa — Google Ads questionnaire

Temporary, mobile-friendly form the shop owner can open from a WhatsApp link and fill in.

This is a planning form only. It is not affiliated with Google. It does not collect passwords or payment details.

## Live URL

https://littlesteps-dot.github.io/46circuits-ads-form/

Source repo: https://github.com/littlesteps-dot/46circuits-ads-form

This can later be moved to a digibillmate domain (DNS/hosting was not available when the form was created).

## How answers are received

The owner taps **Send answers on WhatsApp**. That opens a WhatsApp chat with 917010029710, answers pre-filled, ready to send.

They can also tap **Copy answers** and paste the same text into WhatsApp, SMS, or email.

The destination number is set in one constant, `WA_NUMBER`, in `index.html`. If that constant is left empty, the page opens WhatsApp’s share sheet (`wa.me/?text=`) instead.

## Limits

- GitHub Pages stays up as long as this public repository exists.
- The pre-filled WhatsApp text is kept compact (short question labels). If answers are extremely long, the link text is trimmed so the URL stays under about 1800 characters, and the full answers are copied first.
- Logo and photos are not uploaded here; they should be sent on WhatsApp.

## Source

Local HTML source is kept in `/workspace/46circuits-form/`.
