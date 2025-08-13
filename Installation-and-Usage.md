Ah! Got it — the correct order is to first **create and import the Vercel project**, then **add the environment variables**. Here’s the corrected markdown reflecting that sequence:

---

# Food Order System Setup Guide (Visual)

Welcome! This guide walks you through installing, deploying, and using your food order system with full visuals and tips.

---

## Tools You Need

* [[Vercel](https://vercel.com/)](https://vercel.com) (Free plan works)
* This repository (Fork it)
* [[JSONBin](https://jsonbin.io/)](https://jsonbin.io) account (Free)
* Basic knowledge of editing environment variables in Vercel

---

## Step 1: Create a [JSONBin](https://jsonbin.io/)

1. Make an account on [JSONBin](https://jsonbin.io).
   ![Sign up on JSONBin](https://github.com/user-attachments/assets/cc198110-0288-48a8-a297-e7942a35bd6b)

2. Head to the [[Bins page](https://jsonbin.io/app/bins)](https://jsonbin.io/app/bins).
   ![JSONBin Bins page](https://github.com/user-attachments/assets/cb096787-ea00-4252-bf42-2476f04f3ce1)

3. Create a new bin and paste the following JSON:

```json
{
  "orders": [],
  "completedOrders": [],
  "kitchenOpen": true,
  "nextOrderId": 1
}
```

4. Save the bin. Take note of the **BIN ID**:
   Example: `689c3620d0ea881f40581b52`
   ![Copy BIN ID](https://github.com/user-attachments/assets/5b5be1ef-6be5-499a-8aaa-ce0c0cf50704)

**Tip:**

* `orders` stores incoming orders
* `completedOrders` stores finished orders
* `kitchenOpen` controls whether the kitchen is accepting orders
* `nextOrderId` is used for sequential order IDs

---

## Step 2: Get Your JSONBin API Key

1. Go to your [[JSONBin dashboard](https://jsonbin.io/dashboard)](https://jsonbin.io/dashboard).
   ![JSONBin Dashboard](https://github.com/user-attachments/assets/3d8d7394-3e7d-4d56-b8fa-6ce0e4c9aa65)

2. Click **Profile → API Keys**.

3. Copy your **X-Master-Key**. Keep this private — it allows your app to read/write your bins.
   ![Copy Secret Key](https://github.com/user-attachments/assets/1af3b300-3b93-4ecb-952f-3b72ad398b77)

---

## Step 3: Deploy on [[Vercel](https://vercel.com/)](https://vercel.com/)

1. Go to [[Vercel](https://vercel.com/)](https://vercel.com) and log in.
   ![Vercel Dashboard](https://github.com/user-attachments/assets/b7c9d172-9e9c-4763-b8d4-1921ace318af)

2. Click **New Project → Import Git Repository** and select your fork.
   ![Import Project](https://github.com/user-attachments/assets/98b40910-827d-4a1b-90cc-67161b53fe23)

3. After the project is created, go to **Settings → Environment Variables**. Add the following:

```
JSONBIN_KEY=your_secret_key_here
BIN_ID=your_bin_id_here
```

* Replace `your_secret_key_here` with your JSONBin **X-Master-Key**
* Replace `your_bin_id_here` with the ID of the bin you created

**Important:** The project does **not** use a local `.env` or `config.js`. All credentials come directly from Vercel environment variables.

4. Deploy the project. Vercel provides a live URL.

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

## Step 5: Test Your App

1. Open your deployed URL in a browser.
   ![Open App](<img width="1919" height="927" alt="image" src="https://github.com/user-attachments/assets/b94cc7aa-8c1e-45bf-a7be-a01fd3899dd3" />)

2. Check if `kitchenOpen` is `true` in JSONBin — this allows orders to be placed.

3. Place a test order via the app.

4. Confirm your `orders` array in JSONBin updates.

**Tip:** Toggle `"kitchenOpen"` to `false` to close the kitchen automatically. The app will hide the order menu when the kitchen is closed.

---

## Step 6: Features

* **Kitchen Status**: Orders menu shows only when `"kitchenOpen"` is `true`.
* **Order Creation**: Automatically assigns sequential IDs.
* **Completed Orders**: Orders marked as `completed` move to `completedOrders` with timestamp.
* **Retrieve Orders**: Front-end can fetch current orders or completed orders.
* **Delete Orders**: Remove specific orders or clear all orders.

---

## Step 7: Troubleshooting

* **Orders not updating:** Check `JSONBIN_KEY` and `BIN_ID` in Vercel environment variables.
* **Deployment issues:** Ensure Node.js and dependencies are correct.
* **CORS errors:** Make sure front-end calls the `/api/orders` endpoint of your deployed Vercel URL.
* **Kitchen toggle not working:** Verify `"kitchenOpen"` in your JSONBin bin.

**Common Errors:**

* `"Failed to check kitchen status: Error: Not found"` → BIN ID or API key is incorrect, or JSONBin has no data.
* `"Failed to check for new orders: Error: Not found"` → Orders array missing in JSONBin, or wrong BIN ID/API key.

---

## Step 8: Optional Enhancements

* Add notifications for new orders using email or Discord webhooks.
* Add authentication for kitchen staff to mark orders as completed.
* Use Vercel serverless functions to handle orders if extending functionality.

---

✅ **You're Ready!** Your food order system is now fully functional and visually configured.
