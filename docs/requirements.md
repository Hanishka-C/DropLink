# DropLink — Software Requirements Specification

## 1. Project Overview

DropLink is a secure, developer-focused platform that allows users to share code snippets, text, files, and structured data through unique, configurable links.

## 2. Problem Statement

Users currently depend on multiple applications for sharing code, text, and files. DropLink aims to provide these capabilities in one platform with temporary links, access restrictions, real-time collaboration, and peer-to-peer file transfer.

## 3. Objectives

- Enable code and text sharing.
- Support file uploads and downloads.
- Generate unique sharing links.
- Provide configurable expiration.
- Support password-protected sharing.
- Implement one-time access.
- Enable real-time collaborative code editing.
- Support peer-to-peer file transfer.
- Provide secure and reliable access to shared content.

## 4. Functional Requirements

### FR-01: Code Sharing
Users can create and share code snippets with syntax highlighting.

### FR-02: Text Sharing
Users can create and share plain-text content.

### FR-03: File Sharing
Users can upload and download supported files.

### FR-04: Link Generation
Every share must have a unique, unguessable identifier.

### FR-05: Expiration
Users can configure how long their shared content remains accessible.

### FR-06: Password Protection
Users can restrict access to shared content using a password.

### FR-07: One-Time Access
Users can configure a share to become unavailable after successful access.

### FR-08: QR Code
Users can generate QR codes for sharing links.

### FR-09: Real-Time Collaboration
Multiple users can collaboratively edit code in a shared session.

### FR-10: Peer-to-Peer Transfer
Users can transfer files directly between browsers using WebRTC.

### FR-11: Automatic Cleanup
Expired content and associated stored files must be cleaned up.

## 5. Non-Functional Requirements

- Security: Protect shared content and access credentials.
- Performance: Keep normal sharing operations responsive.
- Reliability: Handle network failures and invalid requests safely.
- Scalability: Design APIs and storage to support growth.
- Usability: Provide a responsive, intuitive interface.
- Maintainability: Use modular code and clear documentation.
- Testability: Implement automated tests for important features.

## 6. Initial Technology Stack

- Frontend: React, Vite, Tailwind CSS
- Backend: Node.js, Express
- Database: MongoDB
- File Storage: Supabase Storage
- Real-Time Communication: Socket.IO
- Peer-to-Peer: WebRTC
- Version Control: Git and GitHub