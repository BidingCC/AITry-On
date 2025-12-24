<p align="center">
  <br />
  <br />
  <img src="./images/1.png" width="90%" />
</p>

<h1 align="center">👗 AI Try-On App</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-BuildingAI-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Nuxt-3-00DC82.svg?logo=nuxt.js&logoColor=white" alt="Nuxt 3">
  <img src="https://img.shields.io/badge/NestJS-E0234E.svg?logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/AI-Smart%20Try--On-FF6B35.svg" alt="AI Try-On">
</p>

<p align="center">
  <a href="https://www.buildingai.cc/plugin" target="_blank"><strong>👉 Experience App Store Now</strong></a>
</p>

<p align="center">
  <strong>🚀 An AI-powered smart try-on and scene change plugin that makes clothing display and scene replacement simple and efficient!</strong>
</p>

<p align="center">
  <em>Simply upload clothing images or portrait photos to quickly generate professional-grade try-on effects and scene replacement images</em>
</p>

<p align="center">
  <img src="./images/4.png" width="19%" />
  <img src="./images/2.png" width="19%" />
  <img src="./images/3.png" width="19%" />
  <img src="./images/5.png" width="19%" />
</p>

---

## 📖 Table of Contents
- [Interface Preview](#-interface-preview)
- [Product Introduction](#-product-introduction)
  - [What is AI Try-On & Scene Change Plugin?](#what-is-ai-try-on--scene-change-plugin)
  - [Core Value](#core-value)
  - [Use Cases](#use-cases)
- [Features](#-features)
- [Technical Architecture](#-technical-architecture)
  - [Tech Stack](#tech-stack)
  - [Directory Structure](#directory-structure)
  - [Core Workflow](#core-workflow)
- [User Manual](#-user-manual)
  - [AI Try-On Guide](#ai-try-on-guide)
  - [AI Scene Change Guide](#ai-scene-change-guide)
  - [Admin Panel Configuration](#admin-panel-configuration)
- [Credit System](#-credit-system)
- [FAQ](#-faq)

---

## 🖼️ Interface Preview

### AI Try-On Main Interface

Upload clothing images, select models, and generate try-on effects with one click.

<p align="center">
  <img src="./images/2.png" width="90%" />
</p>

### AI Scene Change Main Interface

Upload portrait photos, select backgrounds, and quickly generate scene change effects.

<p align="center">
  <img src="./images/5.png" width="90%" />
</p>

### Model Library

Rich system model resources supporting various styles and poses.

<p align="center">
  <img src="./images/3.png" width="90%" />
</p>

### Background Library

Curated background materials covering various scene styles to meet different needs.

<p align="center">
  <img src="./images/6.png" width="90%" />
</p>

---

## 🎯 Product Introduction

### What is AI Try-On & Scene Change Plugin?

**BuildingAI Trylo** is an AI try-on and scene change plugin integrated into the BuildingAI platform. It leverages advanced AI image generation technology, allowing users to quickly generate high-quality try-on effects and scene replacement images without professional photography equipment and models, simply by uploading clothing images or portrait photos.

### Core Value

| Value Point | Description |
|-------------|-------------|
| 👗 **Smart Try-On** | Upload clothing images, AI automatically matches models to generate realistic wearing effects |
| 🌄 **One-Click Scene Change** | Preserve the main subject while intelligently replacing backgrounds to create diverse scenes |
| 🤖 **AI Model Generation** | Generate virtual models through text descriptions without real person photography |
| ⚡ **Efficient Generation** | Complete image generation in seconds, dramatically improving work efficiency |
| 💰 **Cost Control** | Credit-based billing, pay-as-you-use with transparent pricing |

### Use Cases

- 🛒 **E-commerce Clothing Display** - Quickly generate product try-on effects to boost conversion rates
- 👔 **Fashion Design Preview** - Quick preview of design drafts on models to accelerate design iteration
- 📸 **Commercial Photography Alternative** - Reduce shooting costs and improve output efficiency
- 🎨 **Creative Content Production** - Create diverse visual content for social media and advertising
- 🏢 **Corporate Image Display** - Unify employee photo backgrounds for professional image
- 🌟 **Personal Image Enhancement** - ID photo background replacement and personal photo scene changes

---

## ✨ Features

### Core Functions

| Function | Description | Icon |
|----------|-------------|------|
| **AI Try-On** | Upload clothing images, select models, AI automatically generates wearing effects | 👗➡️🧑 |
| **AI Scene Change** | Upload portrait photos, select or generate backgrounds, intelligently replace scenes | 🧑➡️🌄 |
| **AI Model Generation** | Generate virtual models through text descriptions (Prompts) | 📝➡️🧑 |
| **Clothing Type Recognition** | Automatically recognize tops, bottoms, one-piece garments, etc. | 🔍 |
| **Multi-Mode Generation** | Support quality-first and speed-first generation modes | ⚡/🎨 |
| **HD Output** | Support HD and Ultra HD resolution outputs | 📺 |

### Auxiliary Functions

| Function | Description |
|----------|-------------|
| 🧑‍🤝‍🧑 **Model Library** | Rich system model resources with various styles and poses available |
| 🖼️ **Background Library** | Curated background materials covering various scene styles |
| 📜 **History Records** | Automatically save all generation records with view, download, delete support |
| 🔄 **Task Management** | Real-time view of generation task status with batch operation support |
| 📝 **Text-to-Background** | Generate custom backgrounds through text descriptions |
| 🌐 **Multi-language Support** | Support for Chinese, English, and other multi-language interfaces |

---

## 🛠 Technical Architecture

### Tech Stack

- **Frontend Framework**: Nuxt 3 + Vue 3 + TypeScript
- **UI Components**: BuildingAI UI Component Library
- **Styling Solution**: Tailwind CSS
- **State Management**: Pinia (wrapped via `@buildingai/stores`)
- **Backend Framework**: NestJS
- **Database**: PostgreSQL + TypeORM
- **Utility Libraries**: `@buildingai/utils`, `@buildingai/hooks`
- **Storage Service**: Local File Storage / Object Storage

### Core Workflow

#### AI Try-On Flow Chart

Users upload clothing images, select models (existing or generated), set parameters, and generate try-on effects.

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as Frontend
    participant Backend as Backend
    participant AI as AI Engine
    participant Storage as Storage
    
    User->>Frontend: 1.Upload clothing image
    Frontend->>Frontend: 2.Select clothing type
    User->>Frontend: 3.Select/Generate model
    User->>Frontend: 4.Set generation parameters
    Frontend->>Backend: 5.Submit try-on request
    Backend->>Backend: 6.Verify credit balance
    Backend->>AI: 7.Submit try-on task
    AI-->>Backend: 8.Return task ID
    Backend->>AI: 9.Poll task status
    AI-->>Backend: 10.Return generation result
    Backend->>Storage: 11.Save generated image
    Backend->>Backend: 12.Deduct credits/Save record
    Backend-->>Frontend: 13.Return result
    Frontend-->>User: 14.Display try-on effect
```

#### AI Scene Change Flow Chart

Users upload original images containing people, select backgrounds (recommended or generated), and generate images with new backgrounds.

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as Frontend
    participant Backend as Backend
    participant AI as AI Engine
    participant Storage as Storage
    
    User->>Frontend: 1.Upload portrait photo
    User->>Frontend: 2.Select/Generate background
    User->>Frontend: 3.Set generation parameters
    Frontend->>Backend: 4.Submit scene change request
    Backend->>Backend: 5.Verify credit balance
    Backend->>AI: 6.Submit scene change task
    AI-->>Backend: 7.Return generation result
    Backend->>Storage: 8.Save generated image
    Backend->>Backend: 9.Deduct credits/Save record
    Backend-->>Frontend: 10.Return result
    Frontend-->>User: 11.Display scene change effect
```

## 📱 User Manual

### AI Try-On Guide

#### Step 1: Enter Try-On Page

Click the "AI Try-On" tab on the homepage to enter the try-on function page.

#### Step 2: Upload Clothing Image

Click the upload area or drag clothing images to the upload area.

**💡 Image Requirements:**

```
✅ Recommended images:
- Clear front view of clothing
- White or solid color background
- Complete display of clothing details

❌ Not recommended images:
- Blurry or low-resolution images
- Complex background interference
- Severely obscured clothing
```

#### Step 3: Select Clothing Type

The system supports automatic recognition or manual selection:

| Type | Description |
|------|-------------|
| **Auto Recognition** | AI automatically determines clothing type |
| **Tops** | T-shirts, shirts, jackets, etc. |
| **Bottoms** | Pants, skirts, etc. |
| **One-piece** | Dresses, jumpsuits, etc. |

#### Step 4: Select Model

**Method 1: System Models**
- Click "Model Library" to browse system models
- Support filtering by style, gender, pose
- Click to select your preferred model

**Method 2: AI Generated Models**
- Click "AI Generate" to enter text-to-model
- Input model description (e.g., Asian female, long hair, smiling, standing pose)
- Click generate and wait for AI to create the model

#### Step 5: Set Generation Parameters

| Parameter | Options | Description |
|-----------|---------|-------------|
| **Generation Mode** | Quality First / Speed First | Quality first for better effects, speed first for faster results |
| **Output Resolution** | HD / Ultra HD | Ultra HD consumes more credits |

#### Step 6: Generate Try-On Effect

Click the "Generate" button and wait for AI processing to complete, then view the try-on effect image.

### AI Scene Change Guide

#### Step 1: Enter Scene Change Page

Click the "Scene Change" tab on the homepage to enter the scene change function page.

#### Step 2: Upload Portrait Photo

Upload original photos containing people.

**💡 Image Requirements:**

```
✅ Recommended images:
- Clear and complete person
- Clear distinction between person and background
- Even lighting

❌ Not recommended images:
- Blurry or obscured person
- Person blending with background
- Complex multi-person scenes
```

#### Step 3: Select Background

**Method 1: Recommended Backgrounds**
- Click "Background Library" to browse recommended backgrounds
- Support filtering by scene type
- Click to select appropriate background

**Method 2: Text-to-Background**
- Input background description (e.g., modern office, floor-to-ceiling windows, city view)
- AI will generate background based on description

#### Step 4: Set Generation Parameters

| Parameter | Options | Description |
|-----------|---------|-------------|
| **Output Mode** | HD / Ultra HD | Ultra HD for better effects, consumes more credits |

#### Step 5: Generate Scene Change Effect

Click the "Generate" button and wait for AI processing to complete, then view the scene change effect image.

### Admin Panel Configuration

Administrators can configure the following in the backend:

#### 1. Model Management

Path: `Console → Model Management`

| Operation | Description |
|-----------|-------------|
| **Add Model** | Upload new system model images |
| **Edit Model** | Modify model name, category, sorting, etc. |
| **Display Control** | Control whether models are displayed in frontend |
| **Delete Model** | Remove unnecessary models |

#### 2. Background Management

Path: `Console → Background Management`

| Operation | Description |
|-----------|-------------|
| **Add Background** | Upload new system background images |
| **Edit Background** | Modify background name, category, sorting, etc. |
| **Display Control** | Control whether backgrounds are displayed in frontend |
| **Delete Background** | Remove unnecessary backgrounds |

#### 3. Credit Consumption Configuration

Path: `Console → Billing Configuration`

| Function | Default Credits | Description |
|----------|----------------|-------------|
| AI Try-On (Quality Mode) | 300 | High-quality try-on generation |
| AI Try-On (Speed Mode) | 150 | Fast try-on generation |
| AI Scene Change (HD) | 200 | HD scene change generation |
| AI Scene Change (Ultra HD) | 400 | Ultra HD scene change generation |
| AI Model Generation | 100 | Text-to-model |

---

## 💰 Credit System

### Billing Rules

The system uses credit-based billing, with different functions and modes consuming different credits:

#### AI Try-On

| Mode | Resolution | Default Credits | Description |
|------|------------|----------------|-------------|
| Quality First | HD | 300 | Best effects |
| Quality First | Ultra HD | 500 | Ultra HD output |
| Speed First | HD | 150 | Fast generation |
| Speed First | Ultra HD | 250 | Fast HD |

#### AI Scene Change

| Mode | Default Credits | Description |
|------|----------------|-------------|
| HD Mode | 200 | Standard scene change |
| Ultra HD Mode | 400 | High-quality scene change |

#### AI Model Generation

| Function | Default Credits | Description |
|----------|----------------|-------------|
| Text-to-Model | 100 | Generate models based on descriptions |

---

## ❓ FAQ

### Q1: What to do if try-on effects are not ideal?

**Optimization Suggestions:**
- ✅ Use clear front-view clothing images
- ✅ Choose clothing images with white or solid color backgrounds
- ✅ Select models that match the clothing style
- ✅ Use "Quality First" mode for generation
- ✅ Generate multiple times and select the best result

### Q2: Edge artifacts after scene change?

**Optimization Suggestions:**
- 📸 Use original images with clear contrast between person and background
- 🎨 Choose backgrounds with similar lighting to the original image
- 📺 Use "Ultra HD Mode" for better effects
- 🔄 Try different backgrounds and choose the best blending effect

### Q3: AI-generated models don't meet expectations?

**Prompt Tips:**
```
✅ Good prompt examples:
"Asian female, around 25 years old, long straight hair, natural makeup,
 smiling expression, standing pose, facing camera"

❌ Poor prompt examples:
"Female model"
```

**Suggested Prompt Elements:**
- 🧑 **Character Features**: Gender, age, skin tone, etc.
- 💇 **Hairstyle**: Long hair, short hair, curly hair, etc.
- 😊 **Expression**: Smiling, serious, natural, etc.
- 🧍 **Pose**: Standing, sitting, side view, etc.
- 👗 **Style**: Fashion, business, casual, etc.

### Q4: What image formats are supported?

Supports the following common image formats:
- **JPG/JPEG** - Recommended
- **PNG** - Supports transparent backgrounds
- **WebP** - Next-generation format

**Image Size Limit:** Recommended not to exceed 10MB

### Q5: Can generated images be used commercially?

Please refer to the BuildingAI platform's terms of service to ensure use within compliance. It's recommended to confirm relevant copyright and usage rights before commercial use.

---

## 📄 License

This project is released under the BuildingAI License.

---

## 🤝 Contact Us

- **App Store Official Website**: [https://www.buildingai.cc/plugin](https://www.buildingai.cc/plugin)
- **Author**: Buildingai

---

<p align="center">
  <strong>👗 Let AI empower your clothing displays!</strong>
</p>
