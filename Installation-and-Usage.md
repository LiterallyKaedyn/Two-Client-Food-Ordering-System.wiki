
# Food Order System Setup Guide (Visual)

Welcome! This guide walks you through installing, deploying, and using your food order system with full visuals and tips.

---

## Tools You Need
- [Vercel](https://vercel.com) (Free plan works)
- This repository (Fork it)
- [JSONBin](https://jsonbin.io) account (Free)
- Basic knowledge of editing `.env` or `config.js` files

---

## Step 1: Create a JSONBin

1. Make an account on [JSONBin](https://jsonbin.io).  
   ![Sign up on JSONBin](images/jsonbin_signup.png)

2. Head to the [Bins page](https://jsonbin.io/app/bins).  
   ![JSONBin Bins page](images/jsonbin_bins.png)

3. Create a new bin and paste the following JSON:

```json
{
  "orders": [],
  "kitchenOpen": true
}
````

4. Save the bin. Take note of the **BIN ID** in the URL:
   Example: `https://jsonbin.io/b/1234567890abcdef` → `1234567890abcdef`
   ![Copy BIN ID](images/jsonbin_binid.png)

**Tip:** `orders` stores incoming orders, `kitchenOpen` controls whether orders can be placed.

---

## Step 2: Get Your JSONBin API Key

1. Go to your [[JSONBin dashboard](https://jsonbin.io/dashboard)](https://jsonbin.io/dashboard).
   ![JSONBin Dashboard](images/jsonbin_dashboard.png)

2. Click **Profile → API Keys**.
   ![API Keys](images/jsonbin_apikey.png)

3. Generate a **Secret Key**. Keep this private — it allows your app to read/write your bins.
   ![Copy Secret Key](images/jsonbin_secretkey.png)

---

## Step 3: Link Your Bin to Your Project

1. Fork the repository with the food order system.
   ![Fork Repository](images/github_fork.png)

2. Open your project and locate the configuration file (`.env` or `config.js`).

3. Add your JSONBin credentials:

```env
JSONBIN_KEY=your_secret_key_here
BIN_ID=your_bin_id_here
```

* Replace `your_secret_key_here` with your JSONBin API key.
* Replace `your_bin_id_here` with the ID of the bin you created.

**Tip:** Keep `.env` files secret — don’t commit them to GitHub.

---

## Step 4: Install Dependencies

1. Make sure Node.js is installed.
2. Open a terminal in your project folder and run:

```bash
npm install
```

This installs all required packages.

**Tip:** If you see errors, check your Node.js version and ensure it matches the project requirements.

---

## Step 5: Deploy on [Vercel](https://vercel.com/)

1. Go to [Vercel](https://vercel.com) and log in.
   ![Vercel Dashboard](images/vercel_dashboard.png)

2. Click **New Project → Import Git Repository** and select your fork.
   ![Import Project](images/vercel_import.png)

3. Add environment variables (`JSONBIN_KEY` and `BIN_ID`) in **Settings → Environment Variables**.
   ![Environment Variables](images/vercel_env.png)

4. Deploy the project. Vercel provides a live URL.
   ![Deployment Complete](images/vercel_deploy.png)

---

## Step 6: Test Your App

1. Open your deployed URL in a browser.
   ![Open App](images/open_app.png)

2. Check if `kitchenOpen` is `true` in JSONBin — this allows orders.

3. Place a test order via the app.

4. Confirm your `orders` array in JSONBin updates.
   ![Orders Updated](images/orders_updated.png)

**Tip:** Toggle `"kitchenOpen"` to `false` to close the kitchen automatically.

---

## Step 7: Troubleshooting

* **Orders not updating:** Check `JSONBIN_KEY` and `BIN_ID`.
* **Deployment issues:** Ensure Node and dependencies are correct.
* **CORS errors:** Make sure front-end points to correct JSONBin endpoint.
* **Kitchen toggle not working:** Verify `"kitchenOpen"` value in JSONBin.

---

## Optional Enhancements

* Add notifications for new orders using email or Discord webhooks.
* Add authentication for kitchen staff to mark orders as completed.
* Use Vercel serverless functions to handle orders if extending functionality.

---

✅ **You're Ready!** Your food order system is now fully functional and visually configured.
