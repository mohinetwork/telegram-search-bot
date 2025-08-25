# Telegram Search Bot

A Telegram bot for mobile number search with integrated payment system.

## Features

- Mobile number search
- Wallet system
- Payment integration
- Admin panel
- Premium users

## Deployment

This bot is configured for Railway deployment.

### Environment Variables Required:

- `BOT_TOKEN`: Telegram bot token
- `PAYMENT_API_KEY`: Payment gateway API key
- `CREATE_ORDER_URL`: Payment create order endpoint
- `STATUS_CHECK_URL`: Payment status check endpoint
- `SEARCH_API_URL`: Search API endpoint
- `ADMIN_IDS`: Comma-separated admin user IDs
- `SEARCH_COST`: Cost per search

## Usage

1. Start the bot with /start
2. Add funds to wallet
3. Send mobile number to search
4. View results

## Admin Commands

- /admin - Access admin panel
- Add/remove premium users
- Broadcast messages
- View statistics
