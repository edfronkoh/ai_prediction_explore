# mangoSTEEMS AI Prediction Explorer — Self-hosted model

The supplied Apple/Banana model is included in model/. No Google model hosting is required. Actual predictions are generated in the browser. TensorFlow.js and Teachable Machine image libraries still load from jsDelivr, so internet access is required.

Upload index.html, logo.png and the entire model/ folder to the root of your existing GitHub repository. Vercel: Other framework, no build command, root output. Test the HTTPS deployment with camera permission or image upload. For local testing use a local HTTP server. No LMS integration; observations are session-based.

Students should test apples and bananas first, then unfamiliar objects. Keep a separate backup of the original training project for retraining.

Validation: model metadata and weight manifest paths checked; live inference and webcam testing remain outstanding.
