# RigTech — Serverless Store

A PC components and peripherals demo storefront developed for CIT 126 (Cloud Computing Fundamentals) at the College of Southern Nevada.

## Architecture

The classroom project uses Amazon S3 for static website hosting, Amazon API Gateway for HTTP requests, AWS Lambda for backend processing, and Amazon DynamoDB for product and order data.

## Frontend

The original HTML, CSS and JavaScript storefront includes:

- Product catalog with prices and stock quantities.
- Shopping cart with quantity controls and total calculation.
- Demo checkout and order submission.
- Recent orders view.

The frontend calls `GET /products`, `POST /orders` and `GET /orders`.

## Source and setup

[`index.html`](index.html) contains the original storefront source with the classroom API endpoint replaced by a placeholder. A compatible deployed API is required to load inventory and submit orders. Replace the `API` constant with your own endpoint for an authorized test environment.

## Scope

This is a classroom demonstration, not a production store. No real payments are processed. The original Lambda implementation and deployment test evidence are not included in this repository. Live functionality has not been reverified for this publication.
