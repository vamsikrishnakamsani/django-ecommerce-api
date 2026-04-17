# Django E-commerce API

## Features
- JWT Authentication
- User Registration & Login
- Product APIs
- User-based Orders
- Protected Endpoints

## Tech Stack
- Django
- Django REST Framework
- SimpleJWT

## How to Run
1. Clone repo
2. Install dependencies:
pip install -r requirements.txt

3. Run server:
python manage.py runserver

## API Endpoints
- POST /api/register/
- POST /api/token/
- GET /api/products/
- POST /api/orders/

## Authentication
Use Bearer Token:
Authorization: Bearer <your_token>