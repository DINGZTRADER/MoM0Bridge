# MomoBridge
A payment App for online services using mobile money
# MoMo Bridge 💳🌍

MoMo Bridge is a lightweight web app that allows users in Uganda (and beyond) to pay for **global subscriptions** (like Netflix, YouTube Premium, ChatGPT Plus, etc.) using **Mobile Money** (MTN MoMo & AirtelPay).  

The goal: make international digital services accessible to Africans who don’t always have bank cards.

---

## 🚀 Features
- ✅ Pay for subscriptions via **MTN MoMo** or **AirtelPay**  
- ✅ Auto-generate unique **Reference IDs** for tracking  
- ✅ Google Sheets integration for real-time logging  
- ✅ **Admin Panel** to mark payments as “Paid”  
- ✅ **Dashboard** with KPIs (Pending, Paid, Total Revenue)  
- ✅ Mobile-first design, easy to use on any device  



---

## 🛠️ How It Works
1. User selects service (Netflix, YouTube, ChatGPT, etc.).  
2. Chooses provider (**MTN MoMo** or **AirtelPay**).  
3. Enters name + phone → unique **Ref ID** is generated.  
4. Data is sent to **Google Sheets** via Google Apps Script.  
5. Admin uses **Admin Panel** to confirm payment.  
6. Dashboard updates live with status and totals.  

---

## 📊 Tech Stack
- **Frontend:** HTML, CSS, JavaScript  
- **Backend/DB:** Google Apps Script + Google Sheets  
- **Hosting:** [Netlify](https://www.netlify.com/)  

---

## 🔒 Admin Access
The admin page is password-protected.  
To change the password:  
- Update the **SHA-256 hash** in `admin.html` (under `ops_hash`).  
- Example hash generator:  
  ```js
  (async pwd => {
    const enc = new TextEncoder().encode(pwd);
    const buf = await crypto.subtle.digest('SHA-256', enc);
    const hex = [...new Uint8Array(buf)].map(b=>b.toString(16).padStart(2,'0')).join('');
    console.log("Your input hash:", hex);
  })('YourNewPassword');

---

## 📂 Project Structure
/index.html → Customer-facing payment form
/dashboard.html → Live dashboard with KPIs
/admin.html → Admin tool to mark payments
/style.css → Inline styles (can be externalized)

🌍 Deployment

Push project to GitHub (optional).

Deploy to Netlify (drag-and-drop or GitHub integration).

Update site name in Netlify → e.g. https://momobridge.netlify.app.

Share the link with users!

✨ Future Improvements

✅ Add logos/icons for better brand feel

✅ Add SMS/email confirmations

✅ Integrate with MTN/Airtel APIs for real-time verification

✅ Multi-currency support

📌 Credits

Built with ❤️ in Kampala, UG

MTN MoMo + AirtelPay (for payments)

Google Apps Script + Netlify
README.md → Project info (this file)
