# Temporary Email Generator with Mail.tm API

This is a Python Flask application that generates temporary email addresses and allows receiving emails via the Mail.tm API.

## Features

- Generate temporary email addresses with custom domains
- Receive emails sent to temporary addresses using Mail.tm API
- Web-based UI to manage emails
- Copy email addresses to clipboard
- Auto-refresh inbox to check for new messages

## Setup Instructions

You can either manually set up the application or use the initialization script:

### Manual Setup

1. Install the required packages:
   ```
   pip install -r requirements.txt
   ```

### Automatic Setup

Run the initialization script:
   ```
   python init.py
   ```

### Running the Application

1. Run the application:
   ```
   python app.py
   ```

2. Open your browser and go to `http://localhost:5000`

## How to Use

1. Generate a temporary email address by selecting a domain and clicking "Generate Email"
2. Copy the email address and use it for registration or testing
3. Check the inbox for messages sent to your temporary email address
4. The inbox will auto-refresh every 30 seconds when open

## Customization

You can customize the domains available for temporary emails by modifying the `domains` list in `app.py`.

## Dependencies

- Flask
- Requests# instantly-email-service1
