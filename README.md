# 🚧 Site Upgrading (Maintenance) Page

A temporary maintenance page used while deploying updates to my personal portfolio site.

This page is placed in `public_html` while the full site (files, folders, assets, and backend logic) is being uploaded. Once deployment is complete, the temporary files are removed and replaced with the production `index.html`.

---

## 📌 Purpose

When uploading a live site via FTP, there is a short window where:

- Files may be partially uploaded  
- Stylesheets or scripts may be missing  
- PHP routes may not yet be active  
- The site could appear broken  

Instead of exposing visitors to an incomplete build, this temporary page ensures a clean and professional experience during deployment.

---

## 🎥 Features

- Full-screen looping video background  
- Centered overlay message  
- Responsive layout  
- Minimal dependencies  
- Lightweight and fast loading  

---

## 💬 Displayed Message

> I am currently updating my site.  
> We’ll be back soon.

---

## 🛠 Tech Stack

- HTML5  
- CSS3  
- Optional JavaScript (for enhanced video handling if needed)

---

## 🚀 Deployment Workflow

1. Upload maintenance page files to `public_html`
2. Confirm the maintenance page loads correctly
3. Upload full production site (images, CSS, JS, PHP, etc.)
4. Verify all paths and functionality
5. Delete temporary maintenance files
6. Upload final `index.html`
7. Confirm live site is functioning properly

---

## 🧹 Removal

After the full site deployment is complete:

- Delete the maintenance page files  
- Replace with the production `index.html`  

---

## 🎯 Why This Matters

Using a maintenance page during deployment prevents:

- Broken layouts from partial uploads  
- 404 errors  
- Confusing user experiences  
- Poor first impressions  

Clean deployment reflects professionalism.