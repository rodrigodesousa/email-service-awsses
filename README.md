# Email Microservice

This project is an API built using **Java, Java Spring, AWS Simple Email Service.**

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Database](#database)

## Installation

1. Clone the repository

2. Install dependencies with Maven

3. Update `application.properties` puting your AWS Credentials

```yaml
aws.region=us-east-1
aws.accessKeyId=1111111
aws.secretKey=111111
```
## Usage

1. Start the application with Maven
2. The API will be accessible at http://localhost:8080

## API Endpoints
The API provides the following endpoints:

**GET EMAIL**
```markdown
POST /api/email - Send a e-mail from your sender to the destination
```

**BODY**
```json
{
  "to": "rodrigudesousa@gmail.com",
  "subject": "teste",
  "body": "email teste"
}
```
