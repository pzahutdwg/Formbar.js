**Several changes were made in the Formbar V3 update that may cause your Formbar auxiliary apps to no longer function properly. Here is a guide to help you fix them:**

## Important Notes
1. The formbar API is now accessed through `https://formbarapi.yorktechapps.com`. Previous Formbar versions accessed the API through the base URL. Most projects will now most likely need to use the frontend URL and the API URL.

2. If you have not refreshed your API key yet on the new Formbar, you will need to do so. Your API key from V2 will not carry over. This can be done from your profile page by revealing your sensitive information, then clicking "Regenerate API Key". **Be sure to save this somewhere because you can not access it unless you refresh it again.**

3. API endpoints are no longer accessed from `/api`, you will have to include `/v1` (`https://formbarapi.yorktechapps.com/api/v1`). For more information on specific endpoints, go to `https://formbarapi.yorktechapps.com/docs`.

4. The backend `/oauth/authorize` is only for apps. Normal OAuth is done through the frontend URL `https://formbar.yorktechapps.com/oauth?redirectURL=url`.

# Updating Your App

### Step 1:
Include the API URL and frontend URL in your `.env`

### Step 2:
Change all of your API requests to use the backend URL.