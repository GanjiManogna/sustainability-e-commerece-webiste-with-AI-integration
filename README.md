![EcoRevive project screenshot dated July 8, 2025shot](https://github.com/user-attachments/assets/d8e8d573-b3e4-49df-b094-20fef4cdc4d9)

# Sustainability E-Commerce Website with AI Integration

A student project exploring a sustainable-shopping storefront and an AI-assisted product redesign concept.

---

## Project Overview

The repository contains a React storefront, a separate Express/Mongoose API scaffold, and Python image-redesign experiments. These folders are not currently documented as one verified, end-to-end runnable deployment.

## Features

- React storefront pages for product browsing, categories, accounts, and product details.
- Express route and Mongoose model code for user and product API operations.
- Separate Python image-redesign code using Stable Diffusion with ControlNet and Canny edges.
- A Django project scaffold is also present under `my-app/frontend/backend`; its integration and run configuration are not established by the tracked frontend code.

## Technologies Used

- **Frontend:** React 19, React Router, React Bootstrap, Axios, Create React App (`react-scripts`).
- **API scaffold:** Node.js, Express, Mongoose, MongoDB, `dotenv`, JWT, and `bcryptjs`.
- **Image-redesign experiments:** Python, Flask/CORS and Diffusers/ControlNet in `backend-python/app.py`; Gradio and Diffusers/ControlNet in `backend-python/redesign_app.py`; PyTorch, OpenCV, Pillow, NumPy, and Hugging Face Hub.
- **Other scaffold:** Django files exist under the frontend folder; no checked-in Python dependency manifest was found for that scaffold.

The source does not support describing FastAPI as part of this project. The Python experiments are separate from the React UI: the React Redesign route opens a hosted Gradio URL, while the Flask endpoint is a separate local implementation.

## Project Structure

```text
my-app/
├── frontend/             # React application and a separate Django scaffold
│   ├── package.json      # React / Create React App dependencies
│   └── backend/          # Django project files
├── backend/              # Express/Mongoose API code and package.json
├── backend-node/         # Additional Node.js source; no independent run manifest verified
└── backend-python/       # Flask and Gradio image-redesign experiments
```

## How to Run (For Reviewers/Faculty)

### 1. Clone the repository

```sh
git clone https://github.com/GanjiManogna/sustainability-e-commerece-webiste-with-AI-integration.git
cd sustainability-e-commerece-webiste-with-AI-integration
```

### 2. Run the React frontend

```sh
cd my-app/frontend
npm install
npm start
```

Create React App prints its local development URL. This starts the frontend only. Account/API operations call a local API URL, and the repository's configured Express `start` script currently targets `src/index.js`, which contains React component code rather than an Express server entry point. A working full-stack startup sequence therefore cannot be verified from the checked-in configuration.

### 3. Image-redesign experiment

The Python files are separate experiments. `backend-python/app.py` is a Flask endpoint that loads Diffusers/ControlNet models and expects an `HF_API_TOKEN`; `backend-python/redesign_app.py` is a Gradio app that expects `HF_TOKEN` and a CUDA device. No `requirements.txt` is tracked in this folder, so a reproducible install command cannot be provided without guessing dependencies or versions. Do not place tokens in source files or commit them.

## AI-Powered Resell/Redesign Feature

The Python code applies Canny edge detection and passes the resulting control image to a Stable Diffusion/ControlNet image-to-image pipeline. The Flask implementation exposes a `/redesign` endpoint; the separate Gradio script exposes its own interface. The repository does not establish that these local services are integrated with the React form, and this README does not claim that the hosted demo is currently available.

## Notes

- The repository is for academic demonstration; no model-quality or performance metric is claimed here.
- Backend configuration and local service integration need verification before describing the repository as a complete full-stack launch.
- Keep database and Hugging Face credentials in private environment configuration, never in source control.

## Acknowledgements

- [Hugging Face](https://huggingface.co/)
- [MongoDB](https://www.mongodb.com/)
- [React](https://react.dev/)
- [Node.js](https://nodejs.org/)
- [Django](https://www.djangoproject.com/)

---

![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/bdddef53-b122-472b-ab96-40d2bf3787d1)
![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/fe7541bc-996f-454b-bdea-9b8fbea20eba)
![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/0948b768-69c9-4a92-9202-032ea57bf539)
![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/7b0d9ef8-d6a4-49a2-9356-c6968b48a2cc)
![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/7ff54308-7f8c-4ea4-9857-dd456a1905cf)
![EcoRevive project screenshot dated July 8, 2025](https://github.com/user-attachments/assets/67f5be9e-0ba7-4750-b71d-136c3d48fb11)

**Submitted by:** Ganji Manogna
**Mini Project for Academic Evaluation**
