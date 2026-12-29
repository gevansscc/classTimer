# Set up phone sign-up

Allow about 15 minutes, on a computer. Firebase sometimes renames its menus, so a label may differ slightly.

## 1. Create the project

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Create a new project and name it `review-queue`. You can turn Google Analytics off.
3. Stay on the free **Spark** plan. Don't add a payment card.

## 2. Create the database

1. In the left menu, open **Databases & Storage > Firestore** and choose **Create database**.
2. If you're asked for an edition, choose **Standard**. Leave the database ID as `(default)`.
3. Choose the location **northamerica-northeast2 (Toronto)**. You can't change it later.
4. Choose **Production mode**, then **Create**.

## 3. Add the access rules

1. In Firestore, open the **Rules** tab.
2. Replace everything there with the contents of `firestore.rules`.
3. Change `YOUR-EMAIL@gmail.com` to the Google account you'll sign in with, in lowercase. Do this in the console only, not in this repository.
4. Choose **Publish**.

## 4. Turn on your sign-in

1. Open **Security > Authentication**. Choose **Get started** if you see it.
2. In **Sign-in method**, turn on **Google** and save.
3. In **Settings > Authorized domains**, add `gevansscc.github.io`.

## 5. Connect the page

1. On the project overview, choose **Add app**, then the **Web** icon (`</>`).
2. Give it any nickname. Leave Firebase Hosting off. Choose **Register app**.
3. Copy the `firebaseConfig` values into `config.js`, in place of `null`. Keep the word `export` at the start of the line.

## 6. Check it before class

1. Open the timer page and choose **Sign in**. The QR code should appear.
2. Scan it with your phone, not signed in, and add a name. It should appear on the timer page.
3. Choose **Clear everyone** twice, then try the old QR link again. It should be refused.

## What is public, and what protects the list

The values in `config.js` are not secret. Every visitor's browser downloads them. These protect the list:

- **Access rules:** students can only add a short name. Only your account can read, change or delete names.
- **Class code:** the QR code holds a code that changes when you clear the list, and stops working 4 hours after the timer page was last open.
- **Free plan:** with no payment card, misuse can't create a bill.

Optional: in the Google Cloud console, under **APIs & Services > Credentials**, limit the browser key to the websites `https://gevansscc.github.io/*` and `https://YOUR-PROJECT.firebaseapp.com/*`. Sign-in needs the second one.

**Never add to this repository:** a service account key (a `.json` file containing `private_key`), a password, or student names. If a private key is ever pushed, revoke it in Google Cloud. Deleting the file is not enough, because it stays in the history.
