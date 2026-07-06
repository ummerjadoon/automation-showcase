# 📚 API Documentation

## Base URL

```
http://localhost:3000
```

## Endpoints

### Health Check

**GET** `/health`

Response:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

### Lead Webhook

**POST** `/webhook/lead`

Request Body:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "company": "Acme Corp",
  "message": "Interested in your services"
}
```

Response:
```json
{
  "success": true,
  "data": {
    "leadId": 1,
    "clickupTaskId": "abc123",
    "status": "processed"
  }
}
```