
Technologies Used

Node.js
express 
axios 
dotenv

#  M-Pesa STK Push API (Node.js + Express)

A simple and well-documented Node.js implementation for integrating **Safaricom M-Pesa STK Push** functionality using the **Daraja API** (Sandbox or Production).

This project exposes secure REST API endpoints to:
- Generate OAuth access tokens  
- Initiate STK Push payment requests  
- Handle asynchronous callback responses  

---

# Example Sandbox Flow

Start your Node server

Expose it via ngrok http 3000//or any tunneling technology available to you.

Copy the public URL and update CALLBACK_URL in .env

Send a POST request to /api/mpesa/stk-push

Approve the STK popup on your phone


##  Features
- Secure OAuth Token Generation using `axios` and base64 encoding  
- STK Push initiation with automatic timestamp and password generation  
- Callback endpoint for processing M-Pesa payment results  
- Built with **Express.js**, **dotenv**, and **axios** for clean modularity  
- Well-formatted and validated phone number handling  

---


---

## Prerequisites
Before you begin, ensure you have the following:
- Node.js (v14+)
- npm or yarn
- Safaricom [Daraja Sandbox account](https://developer.safaricom.co.ke/)

---

##  Installation


# Clone this repository
git clone 
cd 

# Install dependencies
npm install

# Create an environment file


## Environment Variables

Create a .env file in the root directory and fill in the following credentials:
PORT=3000
CONSUMER_KEY=your_consumer_key
CONSUMER_SECRET=your_consumer_secret
BUSINESS_SHORT_CODE=174379
PASS_KEY=your_passkey
CALLBACK_URL=https://your-public-url.com/api/mpesa/callback //e.g from ngrok




Tip: Use ngrok or a similar tunneling tool to expose your local server for testing the callback URL.

###     Core Functions
Function	            Description
getTimestamp()	        Generates a timestamp in YYYYMMDDHHmmss format.
getPassword(timestamp)	Combines BusinessShortCode, PassKey, and timestamp, then Base64 encodes it.
getAccessToken()	    Fetches OAuth token using Consumer Key and Consumer Secret.
/stk-push route      	Initiates the payment process using the generated token and credentials.
/callback route	       Handles asynchronous responses from M-Pesa API.