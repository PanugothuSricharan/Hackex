# Online Coding Platform

## Overview

Welcome to the **Online Coding Platform**—a comprehensive ecosystem designed to accelerate your journey toward full-stack mastery. This system provides a robust environment where developers can write, compile, and refine their code. Whether you are experimenting in the **Playground**, sharpening your logic in the **Arena**, or competing against peers in the **Battleground**, this platform offers the tools you need to succeed.

## Core Modules

### 1\. Code Playground

A dedicated sandbox for open experimentation.

  - **Integrated Editor**: Write code in supported compiled languages.
  - **Custom Execution**: Run programs against user-defined inputs.
  - **Instant Feedback**: View compilation errors and execution outputs in real-time.

### 2\. Practice Arena

The central hub for algorithmic skill-building.

  - **Problem Library**: Access and solve a wide range of coding challenges.
  - **Content Contribution**: Users can upload custom problems complete with descriptions, constraints, and test cases.

### 3\. Battleground

A competitive zone for high-stakes coding.

  - **Live Contests**: Participate in scheduled coding competitions.
  - **Dynamic Leaderboards**: Track standings and rankings in real-time.
  - **Host Tournaments**: Functionality for any user to create and manage their own contests.

## System Architecture Highlights

### 1\. Scalability & Efficiency

  - **Resource Management**: Optimized to handle CPU and memory usage efficiently.
  - **High Concurrency**: Architected to support a growing user base without performance degradation.

### 2\. Security & Isolation

  - **Custom Sandbox Compiler**: To ensure safety and reliability, we developed a proprietary compiler that executes code in a secure, isolated environment.

### 3\. User-Centric Design

  - **Intuitive UI**: Built for accessibility, ensuring a smooth experience for beginners and pros alike.
  - **Personalization**: Customizable settings for editor themes, shortcuts, and code formatting.

## Additional Features

  - **Smart Editor**: Features syntax highlighting and auto-completion for a streamlined coding experience.
  - **Comprehensive Profiles**: Track your growth with detailed statistics, including streaks, accuracy, achievements, and badges.
  - **Multi-Language Support**: Compile and run code in various programming languages.
  - **File I/O Support**: Upload input files for testing and download resulting output files.
  - **Global Rankings**: Compare your performance against top developers worldwide.
  - **Dark Mode**: A sleek, eye-friendly dark theme for extended coding sessions.

## Why Use This Platform?

We bridge the gap between functionality and user experience. By combining high-performance execution with strict security protocols, we have created an environment that is both safe and responsive. Every feature is crafted to make the path from novice to expert developer engaging, challenging, and rewarding.

## Getting Started

Follow these steps to set up the project locally.

### Installation Guide

1.  **Clone the Repository**

    ```bash
    git clone https://github.com/yourusername/online-coding-platform.git
    cd online-coding-platform
    ```

2.  **Install Dependencies**
    Navigate to the client, server, and compiler directories to install necessary packages.

    ```bash
    cd hackex-client
    npm install
    cd ../hackex-server
    npm install
    cd ../hackex-compiler
    npm install
    ```

3.  **Launch Backend Services**
    Start the main server and the compiler service (run these in separate terminals):

    ```bash
    # In hackex-server directory
    npm start

    # In hackex-compiler directory
    npm start
    ```

4.  **Launch the Frontend**
    Open a new terminal, navigate to the client folder, and start the application:

    ```bash
    cd hackex-client
    npm run dev
    ```

5.  **Access the Application**

      * **Frontend**: Open `http://localhost:5173` in your browser.
      * **Main Server**: Running at `http://localhost:3000`.
      * **Compiler Service**: Running at `http://localhost:8000`.
