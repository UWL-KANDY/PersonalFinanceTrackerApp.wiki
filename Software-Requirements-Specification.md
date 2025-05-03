# Software Requirements Specification (SRS) for FinanceFlow

## 1. Introduction

### 1.1 Purpose

| **Section** | **Details** |
|-------------|-------------|
| Purpose     | FinanceFlow is a comprehensive personal finance management application designed to help users track income, expenses, budgets, and financial goals. |

### 1.2 Scope

| **Section** | **Details** |
|-------------|-------------|
| Scope       | - User authentication with password recovery  <br> - Financial dashboard with visualizations <br> - Transaction management system <br> - Budget creation and tracking <br> - Personalized recommendations <br> - User profile management |

---

## 2. Overall Description

### 2.1 Technical Stack

| **Layer**  | **Technologies**                                                                 |
|------------|-----------------------------------------------------------------------------------|
| Frontend   | - React 18 with TypeScript <br> - Tailwind CSS + Shadcn/UI <br> - Chart.js       |
| Backend    | - Supabase (PostgreSQL database, Auth, Storage) <br> - Row-Level Security (RLS)  |

---

## 3. System Features

### 3.1 Functional Requirements

#### Authentication

| **Feature**       | **Details**                                                                                  |
|-------------------|----------------------------------------------------------------------------------------------|
| Authentication    | - User registration with email/password <br> - Secure login/logout <br> - Password recovery |

#### Dashboard

| **Feature** | **Details**                                                                                             |
|-------------|---------------------------------------------------------------------------------------------------------|
| Dashboard   | - Financial summary cards (balance, income, expenses) <br> - Interactive income vs. expenses chart <br> - Recent transactions list |

#### Transactions

| **Feature**    | **Details**                                                                                   |
|----------------|-----------------------------------------------------------------------------------------------|
| Transactions   | - Add/edit/delete transactions <br> - Categorization system <br> - Search and filtering      |

#### Budgets

| **Feature** | **Details**                                                                                           |
|-------------|-------------------------------------------------------------------------------------------------------|
| Budgets     | - Create and manage budgets by category <br> - Budget progress tracking <br> - Alerts for budget limits |

### 3.2 Non-Functional Requirements

#### Security

| **Aspect** | **Details**                                                                          |
|------------|----------------------------------------------------------------------------------------|
| Security   | - All data protected with RLS <br> - JWT authentication <br> - Password encryption    |

#### Performance

| **Aspect**   | **Details**                                               |
|--------------|-----------------------------------------------------------|
| Performance  | - Page load under 2 seconds <br> - Optimized DB queries    |

---

## 4. Documentation

### Technical Documentation

| **Doc Type** | **Contents**                                                 |
|--------------|--------------------------------------------------------------|
| Technical    | - API specifications <br> - Database schema diagrams <br> - Architecture overview |

### User Documentation

| **Doc Type** | **Contents**                                                 |
|--------------|--------------------------------------------------------------|
| User         | - Getting started guide <br> - Feature tutorials <br> - FAQ section |
