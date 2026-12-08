# FixPath – Smart Guided Troubleshooting Engine

**An intelligent, AI-powered troubleshooting system for Samsung Galaxy devices.**

Developed as part of the **Samsung PRISM Generative AI Hackathon – 3rd Edition (2026–27)**.

**Theme:** ID-02  
**Team:** Team Noir  
**Institution:** SRM Institute of Science and Technology, Kattankulathur

---

## About the Project

FixPath is a Smart Guided Troubleshooting Engine designed to simplify the process of diagnosing and resolving common Samsung Galaxy device issues.

Instead of making users navigate complicated support documentation, FixPath aims to understand device-related complaints and guide users through relevant troubleshooting steps.

The system focuses on understanding user queries, retrieving relevant troubleshooting solutions, and providing guided actions through deeplinks.

## Key Features

- **Query Understanding:** Interprets user complaints and identifies the underlying issue.
- **Automated Troubleshooting:** Generates relevant, structured troubleshooting plans.
- **Deeplink Integration:** Connects troubleshooting steps with relevant device settings and actions.
- **Safe Action Sequencing:** Organizes troubleshooting actions into a guided and user-friendly sequence.
- **Knowledge Retrieval:** Uses BM25 and dense retrieval techniques to identify relevant troubleshooting information.
- **Pre-warmed Cache:** Maintains cached troubleshooting plans for faster retrieval.

## Tech Stack

- **JavaScript / Node.js** – Server-side implementation
- **Python** – Supporting project scripts
- **BM25 Retrieval** – Keyword-based information retrieval
- **Dense Retrieval** – Semantic-style retrieval using hashed character n-grams

## Project Architecture

The system includes:

1. Query processing and understanding
2. Troubleshooting knowledge retrieval
3. Guided solution generation
4. Deeplink mapping
5. Safe action sequencing

## Getting Started

### Prerequisites

- Node.js 18 or above
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/divyanshishishodia/FixPath-Smart-Troubleshooting.git
```

Navigate to the project directory:

```bash
cd FixPath-Smart-Troubleshooting
```

Install dependencies:

```bash
npm install
```

### Run the Application

```bash
npm start
```

The server runs locally at:

`http://127.0.0.1:8080`

### Available Endpoints

| Endpoint | Description |
|---|---|
| `/` | Troubleshooting console |
| `/health` | Server health check |
| `/v1/troubleshoot` | Troubleshooting API |

### Available Scripts

| Command | Purpose |
|---|---|
| `npm start` | Start the server |
| `npm test` | Run tests |
| `npm run build:cache` | Build troubleshooting cache |
| `npm run batch` | Run batch processing |
| `npm run validate` | Validate results |
| `npm run bench` | Run benchmarks |
| `npm run metrics` | Generate metrics |


### Contributors

- Bhumika Rajput
- Divyanshi Shishodia
- Hardik Upadhyay

---

## Acknowledgements

We would like to thank Samsung PRISM and SRM Institute of Science and Technology for the opportunity to work on this project.

---

*FixPath – Making device troubleshooting simpler, smarter, and more accessible.*
