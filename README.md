# AlphaTekx Deployment Verification Test App

This is a simple Express.js application used to verify the AlphaTekx GitHub → Render deployment pipeline.

## Quick Start

```bash
npm install
npm start
```

The app will be available at `http://localhost:3000`

## Endpoints

- `GET /` - Status endpoint
- `GET /health` - Health check

## Deployment

This app is deployed using AlphaTekx with the following flow:
1. Code uploaded to AlphaTekx
2. Pushed to GitHub
3. Deployed to Render

When deployed on Render, the app responds with:
```json
{
  "status": "success",
  "message": "AlphaTekx Deployment Verification - App is Running"
}
```
