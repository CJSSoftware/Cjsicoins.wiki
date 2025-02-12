##Configuration
.env File Setup:
Create a '.env' file in the backend directory and add the following environment variables:
```
PORT=3000
SESSION_SECRET=your-secret-key
DATABASE_URL=mongodb://localhost:27017/cjsicoins
PAYPAL_CLIENT_ID=your-paypal-client-id
PAYPAL_CLIENT_SECRET=your-paypal-client-secret
DISCORD_CLIENT_ID=your-discord-client-id
DISCORD_CLIENT_SECRET=your-discord-client-secret
```
For the frontend, create a .env file and add:
```
REACT_APP_API_URL=https://your-backend-url
```