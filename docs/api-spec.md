# API Spec

## POST /webhook/analyze-job

### Request Body

```json
{
  "job_description": "We are looking for a Data Analyst with Python, SQL, Power BI and 2+ years of experience."
}
```
Example：
```bash
curl -X POST http://localhost:5678/webhook/analyze-job \
-H "Content-Type: application/json" \
-d '{
  "job_description":"We are looking for a Data Analyst..."
}'
```

### Success Response
```json
{
    "error": false,
    "job_title": "Data Analyst",
    "required_skills": [
        "Python",
        "SQL",
        "Power BI"
    ],
    "preferred_skills": [
        "AWS"
    ],
    "years_experience": 2,
    "summary": "...",
    "keywords": [
        "Python",
        "SQL"
    ],
    "difficulty": "Medium"
}
```

### Error Response
```json
{
    "error": true,
    "message": "Missing job_description"
}
```
