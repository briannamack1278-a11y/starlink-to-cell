Starlink to Cell — Maxit Liberia

Open index.html in a modern browser to preview the responsive website.

Checkout flow:
1. Choose a subscription plan.
2. Enter a phone number and PIN.
3. Paste the complete authorization URL or SMS message into the verification text area.
4. Review and confirm the order.

The front-end currently checks that the pasted message contains a URL or a six-digit code. It does not send SMS messages or verify an authorization token with a provider. For production, send the SMS from a secure server and validate the token server-side before allowing checkout to continue. Do not collect or transmit real mobile-money PINs.
