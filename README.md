# 🚀 BFHL REST API — Production Ready Submission

A robust, production-ready REST API implementation fulfilling BFHL evaluation requirements.

This project exposes two publicly accessible APIs:

- ✅ `POST /bfhl`
- ✅ `GET /health`

The APIs strictly follow response structure, input validation, and secure error handling.

---

## 📌 Objective

Develop and deploy REST APIs supporting multiple logical operations with:

- Strict response format
- Correct HTTP status codes
- Robust validation
- Graceful error handling
- Security guardrails
- Public API accessibility

Hidden test cases verify:

- Boundary handling
- Error consistency
- Security edge cases
- Response structure

---

## 🔧 Tech Stack

- Java + Spring Boot
- Maven
- REST APIs
- External AI Integration (Gemini/OpenAI)
- Hosted Deployment
- Public GitHub Repository

---

## 📡 API Endpoints

### 1️⃣ POST `/bfhl`

Accepts **one functional key per request**.

---

### Functional Mapping

| Key | Input | Output |
|-----|------|--------|
| fibonacci | Integer | Fibonacci series |
| prime | Integer array | Prime numbers |
| lcm | Integer array | LCM value |
| hcf | Integer array | HCF value |
| AI | Question string | Single-word AI response |

---

## 📥 Request Examples

### Fibonacci
```json
{
  "fibonacci": 7
}
