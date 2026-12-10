
<h1 align="center">🎢 Sketch2Park — GenAI</h1>

<h3 align="center">
AI-Powered Theme Park Concept Design & Rendering Platform
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenCV-27338e?style=for-the-badge&logo=opencv"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite"/>
</p>

---

## 📌 Project Overview

Sketch2Park is a full-stack Generative AI platform designed to transform hand-drawn theme park attraction sketches into realistic concept renders.

The application combines computer vision, diffusion models, image preprocessing and stakeholder collaboration to streamline the attraction design and approval process.

Designers can upload sketches of roller coasters, Ferris wheels, water rides and themed attractions, customize generation parameters and submit generated concepts for review.

The platform uses ControlNet and Stable Diffusion to preserve spatial information from the original sketch during image generation.

---

## 🎯 Project Objectives

- Automate theme park concept visualization.
- Transform hand-drawn sketches into realistic renders.
- Preserve spatial structure using AI conditioning.
- Reduce manual concept design effort.
- Enable collaborative design review.
- Maintain design revisions and approval history.
- Evaluate sketch-guided AI generation.

---

## 🚀 Key Features

| Feature | Description |
|---|---|
| Sketch Upload | Upload hand-drawn sketches and smartphone photographs |
| Image Preprocessing | Image resizing, orientation correction and validation |
| Canny Edge Detection | Extract structural information from sketches |
| AI Concept Generation | Generate concept renders using diffusion models |
| Prompt Builder | Customize themes, materials, lighting and surroundings |
| Image Comparison | Interactive original sketch and generated render comparison |
| Multiple Variations | Generate alternative attraction concepts |
| Project Dashboard | Organize projects and generated concepts |
| Revision Management | Maintain design versions and revision history |
| Review Workflow | Submit concepts for stakeholder review |
| Role-Based Access | Designer, Reviewer and Administrator roles |
| Concept Sheets | Printable design presentation documents |
| AI Evaluation | Compare text-only and sketch-guided generation |

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| User Interface | Tailwind CSS, Lucide Icons |
| Backend | Python, FastAPI, Uvicorn |
| Database | SQLite |
| ORM | SQLAlchemy 2.0 |
| Data Validation | Pydantic v2 |
| Artificial Intelligence | Stable Diffusion, ControlNet |
| Deep Learning | PyTorch |
| AI Framework | Hugging Face Diffusers |
| Computer Vision | OpenCV |
| Image Processing | Pillow, NumPy |
| Authentication | JWT, Password Hashing |
| Testing | Pytest, TypeScript Compiler |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Designer or Reviewer] --> B[React Frontend]
    B --> C[FastAPI REST Backend]
    C --> D[Authentication and Authorization]
    C --> E[Project Management]
    C --> F[Sketch Processing]
    F --> G[OpenCV Canny Edge Detection]
    G --> H[ControlNet Conditioning]
    H --> I[Stable Diffusion Pipeline]
    I --> J[Generated Concept Render]
    J --> K[Image Storage]
    E --> L[(SQLite Database)]
    D --> L
    K --> M[Review and Approval]
    M --> L
    M --> N[Concept Sheet]
    N --> B
```

---

## 🤖 AI Models and Frameworks

### Stable Diffusion 1.5

Model identifier:

`runwayml/stable-diffusion-v1-5`

Stable Diffusion generates realistic concept images using text prompts and diffusion-based image synthesis.

### ControlNet Canny

Model identifier:

`lllyasviel/sd-controlnet-canny`

ControlNet uses structural conditioning extracted from the input sketch to guide the generated image.

### OpenCV

OpenCV performs image preprocessing and Canny edge detection to extract important spatial boundaries.

### PyTorch and Hugging Face Diffusers

These frameworks support model loading, inference and diffusion pipeline execution.

---

## 🔄 AI Generation Workflow

```mermaid
flowchart LR
    A[Upload Sketch] --> B[Validate Image]
    B --> C[Preprocess Image]
    C --> D[Canny Edge Map]
    D --> E[ControlNet]
    P[User Prompt] --> F[Stable Diffusion]
    E --> F
    F --> G[Concept Render]
    G --> H[Review]
    H --> I[Approval or Revision]
```

### Processing Steps

1. Upload a hand-drawn attraction sketch.
2. Validate the uploaded image.
3. Correct image orientation and dimensions.
4. Extract structural edges using OpenCV.
5. Configure generation prompts and styling.
6. Apply ControlNet conditioning.
7. Generate concept renders using Stable Diffusion.
8. Compare the generated image with the original sketch.
9. Submit the concept for stakeholder review.
10. Approve the concept or request revisions.

---

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| Designer | Create projects, upload sketches, generate renders and submit revisions |
| Reviewer | Inspect concepts, provide feedback and approve or request changes |
| Administrator | Manage application resources and project access |

---

## 📁 Repository Structure

```text
Sketch2Park-GenAI/
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── services/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── auth.py
│   ├── tests/
│   ├── uploads/
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   └── types/
│   ├── package.json
│   └── vite.config.ts
├── docs/
├── documentation/
├── .gitignore
├── main.py
├── start.bat
├── start.ps1
└── README.md
```

---

## 💻 Installation and Setup

### Prerequisites

- Python 3.10 or higher
- Node.js 20 or higher, compatible with project dependencies
- Git
- Compatible GPU recommended for diffusion inference

### 1. Clone Repository

```bash
git clone https://github.com/gowthamdoppalapudi-creator/Sketch2Park-GenAI.git
cd Sketch2Park-GenAI
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Backend Dependencies

```bash
python -m pip install -r backend/requirements.txt
```

Review `backend/.env.example` and configure the required environment variables locally.

Never commit private API keys or production credentials.

### 4. Start Backend Server

```bash
python -m uvicorn app.main:app --app-dir backend --reload --port 8000
```

Backend API:

http://localhost:8000

Interactive API documentation:

http://localhost:8000/docs

### 5. Start Frontend

Open a new terminal from the repository root.

```bash
cd frontend
npm install
npm run dev
```

Frontend application:

http://localhost:5173

---

## ⚙️ Application Execution Modes

### AI Generation Mode

Uses the Stable Diffusion and ControlNet pipeline on compatible hardware.

This mode performs neural diffusion inference to generate sketch-guided concept images.

### Demonstration Mode

Provides a lightweight fallback for systems without sufficient GPU resources.

The fallback uses sketch contours for concept synthesis and includes pre-configured sample projects.

Fallback outputs are distinct from full neural diffusion generation.

Demo accounts should only be enabled in isolated local demonstration environments.

---

## 🧪 Testing and Verification

### Backend Testing

Windows PowerShell:

```powershell
$env:PYTHONPATH="backend"
python -m pytest backend/tests/test_suite.py -v
```

### Frontend Production Build

```bash
cd frontend
npm run build
```

### Testing Coverage

- Authentication and role permissions
- Project access control
- Image upload validation
- Image preprocessing
- Generation status transitions
- Multiple render variations
- Revision history isolation
- Review and approval workflows
- Evaluation summary metrics

---

## 📊 AI Evaluation

The application supports comparative experiments between:

- Text-only image generation
- Sketch-guided image generation

Evaluation focuses on:

- Structural consistency
- Visual quality
- Prompt alignment
- Concept relevance
- Stakeholder feedback

The evaluation module supports comparative ratings and aggregate results.

---

## 📚 Project Documentation

- [System Architecture](documentation/ARCHITECTURE.md)
- [Entity Relationship Diagram](documentation/ER_DIAGRAM.md)
- [Demonstration Guide](documentation/VIVA_DEMO_GUIDE.md)

---

## 🔐 Security Considerations

- Role-based access control
- JWT-based authentication
- Image upload validation
- Project-level access permissions
- Protected image streaming
- Environment-based configuration

Before production deployment, replace default credentials, disable demo authentication, review password hashing and rotate any previously exposed secrets.

---

## ⚠️ Limitations

- Full diffusion inference requires suitable computing resources.
- Generation time depends on hardware and model configuration.
- Generated images may not perfectly preserve sketch geometry.
- Concept renders are not engineering-certified attraction designs.
- SQLite is intended primarily for local development and demonstration.
- AI-generated concepts require professional review before real-world implementation.

---

## 🌐 Future Development Roadmap

### Artificial Intelligence

- [ ] Advanced diffusion models
- [ ] Image-to-3D model generation
- [ ] Interactive Three.js visualization
- [ ] GLB, OBJ and STL export
- [ ] Improved generation quality evaluation

### Big Data and Data Engineering

- [ ] Apache Spark for large-scale generation analytics
- [ ] PySpark-based image metadata processing
- [ ] Automated ETL pipelines
- [ ] Apache Kafka for generation event streaming
- [ ] Distributed image processing
- [ ] Large-scale project analytics dashboards

### Cloud and DevOps

- [ ] PostgreSQL database migration
- [ ] Docker containerization
- [ ] Cloud GPU inference
- [ ] Cloud object storage
- [ ] CI/CD using GitHub Actions
- [ ] Production deployment

These roadmap items represent planned enhancements rather than verified existing features.

---

## 🎓 Academic Project

**Institution:** SRM University-AP

**Domain:** Generative AI, Computer Vision and Full-Stack Development

This project was developed to demonstrate the practical integration of AI-assisted design, software engineering and collaborative digital workflows.

---

## 👨‍💻 Developer

**D. Venkata Gowtham**

Computer Science Student | Big Data Specialization

Areas of Interest:

- Big Data Analytics
- Data Engineering
- Artificial Intelligence
- Machine Learning
- Generative AI
- Full-Stack Development

<p>
  <a href="https://github.com/gowthamdoppalapudi-creator">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github"/>
  </a>
  <a href="https://www.linkedin.com/in/d-venkata-gowtham-84a3a1335/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin"/>
  </a>
</p>

---

<p align="center">
  <b>Sketch2Park — Transforming Imagination into Visual Reality</b>
</p>
