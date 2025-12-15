# Keycloak OAuth2 Implementation

This repository demonstrates a **practical OAuth 2.0 authorization flow** using **Keycloak** as the **Authorization Server**.  
The implementation focuses on **authorization (permissions & access tokens)** rather than authentication.

---

## 📌 What is OAuth 2.0?

**OAuth 2.0** is an **industry standard authorization protocol** that allows applications to access user resources **without exposing user credentials**.

👉 OAuth 2.0 is about **authorization**, not authentication.

- **Authorization** → What an application is allowed to do
- **Authentication** → Who the user is

---

## 🧠 Key Concept (Important)

> OAuth 2.0 does NOT authenticate users.  
> It **authorizes applications** to access protected resources **on behalf of users**.

---

## Example Scenario (Let's consider Image Gallery Application)

Consider an **Image Gallery Application** that wants to access **Google Drive photos**.

The application wants permission to:
- Upload photos
- View photos
- Create albums
- Edit photos
- Print photos

The app **does not need the user’s password**.  
Instead, it requests **permission** via OAuth 2.0.

---

## 🔁 OAuth 2.0 Authorization Flow (Step-by-Step)

### 1️⃣ Client Requests Permission
The client application requests permission to access user resources.

### 2️⃣ Redirect to Login Page
If the user is not logged in, the application is **redirected to the login page** of the Authorization Server.

✔ Example:
- Google Login
- Keycloak Login

> This is **authentication**, handled by the Authorization Server.


### 3️⃣ User Grants Permissions (Scopes)
The user sees a **consent screen** where they can allow or deny permissions.

Examples:
- Read photos
- Upload photos
- Manage files

✔ Permissions can be **restricted** to specific actions.


### 4️⃣ Authorization Server Generates Token
Once the user approves:

The **Authorization Server (Keycloak)**:
- Generates an **Access Token**
- Associates permissions (scopes) with the token

The Authorization Server **does NOT return meaningful user data directly**.

Instead, it generates **random strings called tokens**.

These tokens have **no meaning by themselves**.

**Why There Are TWO Tokens?**

OAuth 2.0 uses **two different tokens** because **authorization and identity are separate concerns**.


### 5️⃣ Client Accesses Resource Server
The client uses the **Access Token** to access protected resources.

✔ The resource server validates the token  
✔ Access is granted only to allowed operations


##  OAuth 2.0 Roles.

### 👤 Resource Owner
- The user
- Owns the data (photos, files)

### 🧑‍💻 Client
- The application (Image Gallery App)
- Requests permission on behalf of the user

### 🔐 Authorization Server (Keycloak)
- Authenticates the user
- Displays consent screen
- Issues access tokens

Examples:
- Keycloak
- AWS Cognito
- Azure AD
- Google Identity Platform
- Okta


### 🗄️ Resource Server
- Hosts protected resources
- Validates access tokens

Example:
- Google Drive API

## 🔑 Why Keycloak?

**Keycloak** acts as the **Authorization Server** in this project.

It provides:
- OAuth 2.0 support
- Token generation & validation
- Role-based and scope-based access control
- Centralized identity & authorization management

---

## 🚫 OAuth2 ≠ Authentication

| Feature | Authentication | Authorization |
|------|---------------|--------------|
Purpose | Identify user | Control access |
Example | Login | Permission grant |
OAuth2 | ❌ | ✅ |



## 🚀 Getting Started with Keycloak (Local Setup)


## 📥 Download & Run Keycloak (Development Mode)

### Step 1: Download Keycloak
- Download the official Keycloak distribution from:
  👉 https://www.keycloak.org/downloads
- Choose the **ZIP** version for Windows.

### Step 2: Unzip Keycloak
- Extract the ZIP file to a local directory

### Step 3: Navigate to the `bin` directory

run the command

```
.\kc.bat start-dev --http-port=8180
```

Once started successfully, open your browser and visit
```
http://localhost:8180
```

