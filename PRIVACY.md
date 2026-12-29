# Privacy Policy — Funde Ki Duniya

**Last updated:** December 30, 2026

## 1. Overview
**Funde Ki Duniya** is a personal, single-user automation application operated exclusively by the owner of the **Funde Ki Duniya** YouTube channel (`fundekidunia@gmail.com`). It runs via GitHub Actions to generate and upload original Hindi/Hinglish educational YouTube Shorts (explainers on paradoxes, psychology, science, and technology).

This application is **not** offered to the general public and does **not** accept sign-ins or collect data from external users.

## 2. Google User Data Accessed
Using the OAuth 2.0 scope `https://www.googleapis.com/auth/youtube.upload`, the application requests permission solely to:
- Upload newly rendered video files (`short.mp4`) and custom thumbnails (`thumb.jpg`) to the channel owner's YouTube channel via the YouTube Data API v3.

It does **not** access Gmail, Google Drive, Contacts, Calendar, YouTube Analytics, private account details, or any data belonging to third-party users.

## 3. Data Storage and Security
- OAuth client credentials and refresh tokens are stored exclusively as encrypted repository secrets inside GitHub Actions (`YT_CLIENT_ID_FUNDE`, `YT_CLIENT_SECRET_FUNDE`, and `YT_REFRESH_TOKEN_FUNDE`).
- Temporary video, audio, caption, and image files generated during workflow execution exist only within the ephemeral GitHub Actions runner environment.
- No personal data is stored in any external database, sold, leased, or shared with third parties.

## 4. Third-Party Services
To generate original video content before uploading (without sharing any Google user data), the workflow calls:
- **YouTube Data API v3** — governed by the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy).
- **Google Gemini API** — for script generation.
- **Cloudflare Workers AI** — for generating original comic-style illustrations.
- **Microsoft Edge TTS** — for voiceover synthesis.

## 5. Limited Use Disclosure
Funde Ki Duniya's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 6. Data Retention and Revocation
The channel owner can revoke API access at any time from [Google Account Permissions](https://myaccount.google.com/permissions) and remove stored secrets from the GitHub repository settings.

## 7. Contact
For questions about this Privacy Policy, contact: **fundekidunia@gmail.com**
