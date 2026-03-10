# Google Authentication Setup

This project is configured for frontend Google Sign-In.

## 1. Create Google OAuth Client

1. Open Google Cloud Console.
2. Select your project (or create one).
3. Go to `APIs & Services` -> `OAuth consent screen`.
4. Configure app information and save.
5. Go to `APIs & Services` -> `Credentials`.
6. Click `Create Credentials` -> `OAuth client ID`.
7. Choose `Web application`.
8. Add your local origin in `Authorized JavaScript origins`.

Example origins:
- `http://localhost:5500`
- `http://127.0.0.1:5500`

## 2. Add Client ID to Frontend

Open `index.html` and replace the placeholder in meta tag:

```html
<meta name="google-client-id" content="YOUR_REAL_CLIENT_ID.apps.googleusercontent.com">
```

## 3. Frontend Flow in This Project

Current Google flow in `index.html`:

1. Google button renders.
2. User chooses account.
3. Credential is decoded.
4. Session is saved in `localStorage`.
5. User is redirected to `main.html`.

## 4. Quick Test Checklist

1. Start frontend on localhost.
2. Open `index.html` from localhost origin.
3. Click `Sign in with Google`.
4. Complete Google account selection.
5. Confirm redirect to `main.html`.
6. Confirm user name/email/photo are visible.
7. Click logout.
8. Confirm session is cleared and page returns to `index.html`.
9. Try login again to verify flow repeats without errors.

## 5. Common Errors

- `401 invalid_client`: wrong client ID or deleted OAuth client.
- `origin_mismatch`: localhost origin missing in Authorized JavaScript origins.
- No redirect after sign-in: credential decode failed or invalid client ID.
- Google button not visible: invalid client ID in `index.html` meta tag.
