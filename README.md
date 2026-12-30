Enterprise Java Web Application Build & Deployment Automation (Apache Ant)


Project Overview

This project automates the build, packaging, and deployment lifecycle of a dynamic Java web application using Apache Ant, Jenkins, and Apache Tomcat on AWS EC2. It eliminates manual compilation and file transfer errors through scripted build.xml targets and automated Jenkins triggers.

Architecture Workflow

Developer ➔ GitHub (SCM Polling) ➔ Jenkins CI Server (AWS EC2) ➔ Apache Ant (build.xml) ➔ Apache Tomcat Server (AWS EC2)

Tech Stack

• Cloud Infrastructure: AWS EC2 (Linux), Security Groups, SSH Key Authentication
• Version Control: Git, GitHub
• CI/CD Automation: Jenkins
• Build Tool: Apache Ant (build.xml)
• Application Server: Apache Tomcat

Key Implementation Steps

1. Build Configuration: Defined custom targets in build.xml to clean previous workspaces, compile Java source files, and bundle web assets into a .war archive.
2. Automated Triggers: Configured Jenkins SCM Polling to monitor the GitHub repository for new commits and initiate automated builds.
3. Deployment Automation: Automated artifact deployment from the Jenkins workspace onto an AWS EC2-hosted Apache Tomcat server.
4. Pipeline Hygiene: Added automated workspace cleanup and build status notifications to maintain server disk space and speed up troubleshooting.
