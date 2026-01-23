
# Animate 3D REST API

This repository contains documentation for the Animate 3D REST API, which allows users to convert videos into 3D animations using DeepMotion's services. It provides a programmatic way to upload, process, and download FBX/BVH animations, bypassing the need for the DeepMotion Web Portal. The API supports various features like custom character models, physics simulation, face and hand tracking, and detailed control over video processing and rendering parameters.

## File Structure
- `README.md`: This file, detailing the API revisions, authentication methods, and a comprehensive reference for all available API endpoints.
- `Animate 3D REST API.pdf`: A PDF version of the API documentation, likely containing the same information as the README.

## Running Tests or Other Commands
The repository primarily consists of API documentation. There are no explicit instructions for running tests or other commands within this repository itself, as it describes a RESTful service rather than containing executable code for the service. Users would typically interact with the API endpoints using client-side code (e.g., cURL, Python requests, JavaScript fetch) based on the documentation provided.

## Helpful Information for a New Developer
A new developer should familiarize themselves with REST API concepts, HTTP authentication (Basic Auth), and how to handle session cookies. Understanding the flow of operations—from obtaining an access token, uploading a video, starting the processing, polling for status, to finally downloading the animated output—is crucial. Pay close attention to the various parameters available for video processing (`/process` API), as these offer extensive control over the animation generation. The documentation also provides important CORS considerations for browser-based applications.
