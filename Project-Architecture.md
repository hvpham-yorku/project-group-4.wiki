**Overview: **

This repository contains the source code for the Personal Financial Planner application developed using Swift and SwiftUI. The system allows students to manage accounts and transactions using a layered architecture separating UI, logic, and data.

**Groups in the Source Code: **

- model: Contains core data classes such as Student, Budget, Account, and Transaction
- repository: Handles data access and storage logic (includes StudentRepository and StudentRepositoryStub)
- service: Contains the FinancialService class, which implements business logic and coordinates between the UI and repository
- ui: Contains SwiftUI user interface component (ContentView)

**Major Source Code Files:**

Student.swift - Defines the Student data model
Budget.swift - Defines the Budget data model
Account.swift - Defines the Account data model
Transaction.swift - Defines the Transaction data model
StudentRepository.swift - Defines the interface for accessing student data
StudentRepositoryStub.swift - Provides a stub (in-memory) implementation of the repository
FinancialService.swift - Implements business logic for budgets, accounts, and transactions
ContentView.swift - Main SwiftUI user interface

**Architecture**

The system follows a layered architecture:

UI Layer (ui) – ContentView handles user input and displays data
Service Layer (service) – FinancialService implements the business logic and coordinates between the UI and repository
Repository Layer (repository) – StudentRepository and StudentRepositoryStub handle data access
Model Layer (model) – Contains the core data classes (Student, Budget, Account, Transaction)

**Component Dependencies**

ContentView depends on FinancialService
FinancialService depends on StudentRepository/StudentRepositoryStub
StudentRepository/Stub depends on Model Classes (Student, Budget, Account, Transaction)