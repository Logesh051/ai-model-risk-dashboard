# AI Model Risk & Reliability Dashboard

A responsive enterprise-style dashboard built using HTML5, CSS3, and JavaScript to monitor the health, risk, and reliability of deployed AI models.

## Project Overview

Organizations increasingly depend on AI models in production, but model performance can change over time because of data drift, increased latency, prediction failures, or unexpected behavior.

This project provides a centralized monitoring interface where teams can quickly understand the current condition of multiple AI models and identify models that need attention.

The dashboard converts model-monitoring data into a simple visual control center with health indicators, alerts, metrics, filters, and detailed model information.

## Key Features

- AI model health overview
- Accuracy and performance monitoring
- Prediction latency tracking
- Model drift indicators
- Risk-level classification
- Active incident and alert panel
- Search and filter functionality
- Model-specific detail views
- Dynamic KPI cards and charts
- Responsive interface
- Browser LocalStorage for persisted dashboard data
- Automatic warning states based on reliability thresholds

## Example Model States

- **Healthy** — model is performing within expected limits
- **Warning** — accuracy, latency, or drift requires attention
- **Critical** — reliability threshold has been exceeded

JavaScript evaluates model metrics and dynamically updates the displayed health state.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Chart.js
- Browser LocalStorage

## Core Frontend Skills Applied

- DOM manipulation
- Event handling
- Dynamic rendering
- Form and input validation
- Array filtering and sorting
- LocalStorage
- Responsive CSS layouts
- Interactive charts
- Conditional UI states

## Project Structure

```
ai-model-risk-dashboard/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── data.js
├── assets/
└── README.md
```

## Use Case

A team managing models such as fraud detection, customer churn prediction, and support classification can use the dashboard to quickly identify which models are healthy and which require investigation.

## Learning Outcome

This project helped me apply HTML, CSS, and JavaScript to an enterprise monitoring use case. I worked with dynamic UI updates, data-driven components, filtering, visual indicators, browser storage, responsive design, and client-side application logic.

## Author

**Logesh N A**  
B.Tech Artificial Intelligence and Machine Learning
