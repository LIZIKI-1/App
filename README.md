Real-Time Chat App
Django + Channels + WebSockets + Redis

Python 3.8+ Django 4.2+ Redis Asynchronous

Overview

This is a production-ready, real-time chat application architecture built with the Django
Web Framework. Unlike standard HTTP applications, this project utilizes WebSockets via
Django Channels to facilitate bi-directional communication between the server and clients
without page refreshes.

Key Features
Real-time Messaging: Instant delivery of messages using WebSockets.
Persistent Storage: All chat history is saved to a PostgreSQL/SQLite database.
Scalable Architecture: Uses Redis as a backing store (Channel Layer) to sync
messages across multiple server instances.
Room-based Chat: Support for multiple isolated chat rooms via URL slugs.
User Auth Integration: Leveraging Django's built-in authentication for secure chatting.

Prerequisites

Python: 3.8 or higher
Redis: Required for the Channel Layer (handles message broadcasting).
Daphne: The ASGI server for production deployment.
•
•
•

•
•

•
•
•

Installation & Setup
1. Environment Setup

2. Run Redis
The app requires a Redis server running. The easiest way is via Docker:

3. Database Migrations

4. Running the Development Server
Start the ASGI server (Daphne) which handles both HTTP and WebSockets:

Project Structure
models.py : Defines ChatRoom and Message schemas.
consumers.py : The asynchronous WebSocket logic (connect, disconnect, receive).
routing.py : Maps WebSocket URLs to Consumers (like urls.py for WebSockets).
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate # On Windows: venv\Scripts ctivate
# Install dependencies
pip install django channels channels-redis daphne

docker run -p 6379:6379 -d redis

python manage.py makemigrations
python manage.py migrate

python manage.py runserver

•
•
•

settings.py : Configuration for ASGI_APPLICATION and CHANNEL_LAYERS.

Configuration (settings.py)
Ensure your settings include the channel layer configuration:

Usage
Log in to the Django admin panel and create a ChatRoom object.
Navigate to the chat room URL in your browser.
Open the same URL in a different browser/incognito window to test real-time
interaction.