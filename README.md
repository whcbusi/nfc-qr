# NFC/QR Equipment Management System

A web-based equipment management system for small groups that supports both QR codes and NFC tags for:
- User login and authentication
- Equipment borrowing
- Equipment return
- Inventory tracking

## Features

- **Dual Authentication**: Support for both QR code scanning and NFC tag reading
- **User Management**: Register and manage group members
- **Equipment Inventory**: Track all equipment with unique identifiers
- **Borrow/Return System**: Simple workflow for borrowing and returning equipment
- **History Tracking**: Complete audit trail of all equipment movements
- **Real-time Status**: View current equipment status and who has what

## Tech Stack

- **Frontend**: React/TypeScript
- **Backend**: Node.js/Express
- **Database**: PostgreSQL
- **QR/NFC**: Web APIs (Camera API for QR, Web NFC API for NFC tags)

## Getting Started

### Prerequisites
- Node.js (v16+)
- PostgreSQL
- Modern web browser with camera access

### Installation

1. Clone the repository
2. Install dependencies: `npm install`
3. Configure environment variables
4. Run database migrations
5. Start the development server

## Project Structure

```
nfc-qr/
├── backend/          # Express server
├── frontend/         # React app
├── database/         # Database schemas and migrations
├── docs/            # Documentation
└── README.md
```

## License

MIT
