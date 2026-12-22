# Structured JSON Output

## Objective
To generate structured and machine-readable JSON output using AI.

## Prompt

Act as a data extraction assistant.

Extract the following information:

Name: Rahul
Age: 22
Skills: Java, Python, React

Return valid JSON only.

Use this format:

{
  "name": "",
  "age": 0,
  "skills": []
}

## Expected Output

{
  "name": "Rahul",
  "age": 22,
  "skills": ["Java", "Python", "React"]
}

## Observation

Structured prompting helps AI generate organized
outputs that can be easily processed by applications.
