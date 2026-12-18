
# Deep Waste: Scan, identify, learn, manage, and earn rewards.

D.Waste is an open-source AI-powered app that enables users to identify the type of waste they are trying to dispose of and provides guidance on how to do so correctly. The app offers a rewards program to incentivize proper waste management, and users can earn points for correctly identifying and disposing of waste.

The app also provides educational resources on waste management and tracks the user's progress over time.

![D.Waste App](./app_banner.png)

## Background

Waste identification is a crucial step in the waste management process that enables facilities to properly handle, recycle, and reduce their waste, while also ensuring compliance with regulations and tracking their progress over time. The integration of machine learning models with mobile devices can enhance the precision, ease, and effectiveness of waste management endeavors, as well as furnish valuable information for monitoring and decreasing waste.

In this app, I have prepared a substantial collection of waste images and trained a machine learning model. The trained model is then installed on a mobile device, enabling real-time waste identification. By simply capturing an image of the waste with their mobile device, users can receive an instant classification of the waste into categories such as paper, plastic, glass, metal, and more, via the machine learning model.

With this approach, one can have many advantages such as:

- **Convenience**: By using mobile devices, waste identification can be performed anywhere, at any time, making it more accessible and convenient for users.
- **Increased Accuracy**: Machine learning models are trained on large datasets, which can result in improved accuracy compared to manual waste classification.
- **Real-time Feedback**: By using a mobile device, users receive instant feedback on the type of waste they are dealing with, allowing them to make informed decisions on how to properly manage the waste.
- **Data Collection**: The data collected through mobile waste identification can be used to track waste generation and management efforts over time, helping to identify areas for improvement and set new waste reduction goals.

## Features

Here are some of its features:

📸 Snap or upload a picture of waste <br>
📱 Install the app on your phone for easy access <br>
♻️ Learn how to recycle effectively using AI <br>
🥤 Keep track of how many waste items you've recycled <br>
🏆 Get rewarded for each managed waste <br>
🌍 Help make our Earth cleaner <br>

## How is it used?

After training the AI model, I export it to TensorFlow Lite for mobile device compatibility. Using the app, users take or upload a picture of their waste, which the model then analyzes and provides suggestions for waste management. When users successfully manage their waste, they receive rewards. To enhance the accuracy of the system, users can submit incorrect predictions and specify the type of waste.

## Data sources

I have created my own waste dataset on Kaggle to support the app.

This dataset consists of waste images grouped into 10 classes (**metal**, **glass**, **biological**, **paper**, **battery**, **trash**, **cardboard**, **shoes**, **clothes**, and **plastic**). It was collected from various internet sources and through the app, labeled, and manually verified. Data preprocessing activities, including data cleaning, resizing, normalization, and file format handling, were performed.

![Waste Dataset](./dataset.png)


## What next?

Future improvements include expanding waste categories, improving classification accuracy, providing context-specific disposal recommendations, tracking recycling performance, and introducing multilingual support to reduce language barriers and reach a wider global audience.

## Demo

[![Deep Waste](https://img.youtube.com/vi/OrLmpBDdWLk/0.jpg)](https://www.youtube.com/watch?v=OrLmpBDdWLk "Deep Waste")

## Getting Started

1. **Install Flutter:** Follow the instructions at [flutter.io/setup](https://flutter.io/setup/).
2. **Clone this repository.**
3. **Navigate to the `deep-waste-app` directory.**
4. **Run the application:** Execute the command `flutter run`.

## Structure

The main classes are under the `lib` directory.

```text
assets
└── models                  # Waste classification model

lib
├── ...
├── components              # Reusable components
├── constants               # Constants used in the project
├── models                  # Data structures
├── screens                 # Different app views
├── controller              # Handles communication between views and models
├── test                    # Test files
├── routes.dart             # Maps URLs for navigation
└── ...
```
