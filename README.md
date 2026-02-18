# WorkOS SSO Demo Application

A Node.js application demonstrating SSO integration using WorkOS's Test Provider.

## Setup Instructions

### 1. Clone the Repository
```bash
git clone 
cd node-sso-example
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:
```bash
WORKOS_API_KEY=your_api_key_here
WORKOS_CLIENT_ID=your_client_id_here
```

**To find these values follow these steps:**
1. Log into [WorkOS Dashboard](https://dashboard.workos.com)
2. Go to **API Keys** in the sidebar
3. Copy your API Key and Client ID

### 4. Configure Redirect URI in WorkOS Dashboard

1. In WorkOS Dashboard, go to **Redirects** (under Configuration)
2. Add: `http://localhost:8000/callback`
3. Click "Add"


The app uses `org_test_idp`, which is WorkOS's pre-configured test organization. No changes are needed!

## Running the Application

Start the server:
```bash
npm start
```
Navigate to: `http://localhost:8000`


## Testing SSO Flow

1. Click "Enterprise SAML"
2. You'll be redirected to WorkOS Test Provider
3. Enter any `@example.com` email 
4. Enter any first and last name
5. Click "Continue"
6. You'll see your profile information displayed:
   - First name
   - Last name
   - Organization name (Test Organization)
   - Organization ID

### Screen Recording

https://www.loom.com/share/eb843670586d445d83d39e3093e3ebd5