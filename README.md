# Simple Object Detection with Transformers.js

A lightweight web application that performs real-time object detection using Transformers.js - bringing machine learning directly to your browser without requiring any server-side processing.

## Features

- **Client-side object detection** - No server required, everything runs in your browser
- **Powered by Transformers.js** - Uses pre-trained COCO-SSD model for accurate object detection
- **Real-time processing** - Detect objects in images instantly
- **Zero setup ML** - No need to install Python, TensorFlow, or any ML frameworks

## Getting Started

Install the dependencies and run the project:
```bash
npm install
npm start
```

## How it Works

This project uses Transformers.js to run a pre-trained object detection model directly in the browser. The application can:

1. Load images from your device
2. Process them using a COCO-SSD model
3. Draw bounding boxes around detected objects
4. Display confidence scores and object labels

## Technologies Used

- **Transformers.js** - Machine learning in the browser
- **Vite** - Fast development server and build tool
- **HTML5 Canvas** - For drawing bounding boxes and visualizations

## Supported Objects

The model can detect 80+ different object classes including people, vehicles, animals, furniture, and everyday items from the COCO dataset.