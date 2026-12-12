# CommiLink
### A Freelance Commission Application with Secure In-App Payment Holding

CommiLink is a Flutter-based mobile application that connects freelancers with clients through an organized and secure commission platform. It allows freelancers to showcase their services, manage commission requests, and receive payments, while clients can browse services, hire freelancers, and track their orders.

Its main feature is an **in-app wallet with a payment holding system**, where payments are temporarily held by the platform until the client confirms that the commissioned work has been received.

---

## Features

### For Clients and Freelancers

- **User Registration and Login** – Create an account and access the application as a freelancer, client, or both.
- **Freelancer Profiles and Portfolios** – Showcase skills, experience, sample works, ratings, and reviews.
- **Service Listings** – Allow freelancers to publish their services and clients to browse available listings.
- **Commission Requests** – Enable clients to send commission requests and freelancers to accept or decline them.
- **In-App Wallet** – Manage wallet balances, commission payments, and earnings.
- **MockPay Integration** – Simulate wallet top-ups through an e-wallet-like payment process.
- **Secure Payment Holding** – Hold client payments until the completed work is confirmed as received.
- **Commission Status Tracking** – Monitor the progress of commissions from order placement to completion.
- **Dispute Resolution** – Keep payments on hold while commission-related disputes are being reviewed.
- **Ratings and Reviews** – Allow both parties to provide feedback after a completed commission.

### For Administrators

- **Dispute Management** – Review reported commission disputes, resolve issues, and settle held payments.

---

## How It Works

1. **Register or Sign In** – Users create an account or log in.
2. **Set Up a Freelancer Profile** – Freelancers add their information, portfolio, and service listings.
3. **Browse Services** – Clients explore available services and choose a freelancer.
4. **Send a Commission Request** – Clients submit their commission requests.
5. **Accept or Decline** – Freelancers review incoming requests.
6. **Hold the Payment** – Once an order is placed, the payment is deducted from the client's wallet and temporarily held by the platform.
7. **Complete the Commission** – Freelancers work on and deliver the requested output.
8. **Confirm and Release** – Clients confirm receipt of the work, allowing the payment to be released to the freelancer.
9. **Rate and Review** – Both parties can leave feedback after completion.

If a dispute occurs, the payment remains on hold until the administrator reviews and resolves the issue.

---

## Wallet and Payment System

CommiLink features an in-app wallet that allows users to manage their funds and commission transactions.

The application uses **MockPay**, a simulated payment gateway that demonstrates the wallet top-up process.

The top-up process works as follows:

1. The user opens their wallet.
2. The user enters the desired top-up amount.
3. The application redirects the user to MockPay.
4. MockPay simulates a successful payment transaction.
5. The wallet balance is updated, and the transaction is recorded.

> **Note:** MockPay is for demonstration purposes only. It does not connect to real banks or payment providers, and no actual money is processed.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Primary programming language |
| Supabase | Backend services, authentication, database, and storage |
| MockPay | Simulated payment gateway |
| Android Studio | Development and emulator testing |
| Visual Studio Code | Code editing and development |
| GitHub | Version control and team collaboration |
| Figma | User interface design and prototyping |

---

## Target Users

CommiLink is designed for:

- **Freelancers** – Individuals who want to showcase their skills, find clients, and receive payments for their services.
- **Clients** – Individuals, businesses, and organizations looking for creative, technical, or professional services.
- **Online Creator Communities** – Communities that need a more organized way to arrange freelance commissions.
- **Administrators** – Authorized users responsible for reviewing and resolving commission disputes.

---

## Scope and Limitations

CommiLink provides an organized platform for managing freelance commissions, including user authentication, freelancer profiles, service listings, commission requests, wallet management, payment holding, order tracking, dispute resolution, and ratings.

However, the application has the following limitations:

- Payment transactions are simulated through MockPay.
- The application does not process actual financial transactions.
- The platform does not guarantee the quality of commissioned work.
- The acceptance of commission requests depends on the freelancer.
- Payments involved in disputes remain on hold until the issue is resolved by the platform.

---

## Project Information

**Project Name:** CommiLink  
**Project Type:** Mobile Application  
**Course:** IT 331 – Application Development and Emerging Technologies  
**Program:** Bachelor of Science in Computer Science  
**Institution:** Batangas State University – The National Engineering University, Alangilan Campus

### Developers

- Irish M. Banaag
- Jan Lawrence L. Bituin
- Eden Zhaira Resaba

**Course Facilitator:** Mr. Maurice Oliver Dela Cruz

---

## Disclaimer

CommiLink is an academic final project developed for educational and demonstration purposes. Its payment holding and wallet top-up functionalities are designed to simulate real-world freelance payment processes and are not intended for actual financial transactions.

---

*CommiLink – Connecting freelancers and clients through a more organized and secure commission experience.*
