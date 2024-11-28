# Hospital Patient Management System Wiki

## 1. Introduction  
**Overview**:  
The Hospital Patient Management System is designed to streamline hospital operations by managing patient records, appointments, billing, waiting lists, and generating reports. The system leverages advanced data structures, such as Binary Search Trees (BST), Queues, and Priority Queues, to ensure efficient handling of data and operations.

---

## 2. Core Features  
### 2.1 Patient Management 🏥  
- **Attributes**: `patientID`, `name`, `age`, `contactInfo`, `medicalHistory`, `visitRecords`.  
- **Key Functions**:  
  - Add, update, and retrieve patient information.  
  - Manage medical visits.  
  - Search for patients efficiently using a BST.  

### 2.2 Appointment Management 📅  
- **Attributes**: `appointmentID`, `patientID`, `doctorID`, `date`, `time`, `status`, `priority`.  
- **Key Functions**:  
  - Schedule, cancel, reschedule appointments.  
  - Prioritize urgent appointments using Queues or Priority Queues.  

### 2.3 Waiting List Management ⏳  
- **Attributes**: Queue for storing waiting patients.  
- **Key Functions**:  
  - Add patients to the waiting list.  
  - Automatically prioritize urgent cases.  

### 2.4 Billing System 💸  
- **Attributes**: `patientID`, `billingAmount`, `paymentHistory`, `outstandingBalance`.  
- **Key Functions**:  
  - Generate and manage patient bills.  
  - Track payments and outstanding balances.  

### 2.5 Report Generation 📊  
- **Attributes**: Patient visit summaries, appointment statistics, revenue reports.  
- **Key Functions**:  
  - Generate reports using **Merge Sort** or **Quick Sort** for data organization.  
  - Export reports for hospital management.  

---

## 3. Technologies Used  
- **Programming Language**: Java ☕  
- **Data Structures**:  
  - Binary Search Trees (BST) for patient management.  
  - Queues for appointment scheduling and waiting list management.  
  - Priority Queues for prioritizing urgent cases.  
- **Sorting Algorithms**: Merge Sort, Quick Sort  
- **Optional GUI**: JavaFX or Swing  

---

## 4. System Design  
### 4.1 Class Diagram  
A visual representation of the system’s structure, including relationships between the **Patient**, **Appointment**, **Billing**, and **Report** classes.

### 4.2 Architecture Overview  
- **Modules**:  
  - **Patient Management**: Handles patient data, including personal details and medical history.  
  - **Appointment Management**: Manages appointment scheduling, cancellations, and rescheduling.  
  - **Billing System**: Manages the financial side of the hospital, including generating and tracking bills.  
  - **Report Generation**: Summarizes hospital statistics for management.  
- **Integration**: All modules are integrated into a unified system to manage hospital operations smoothly.

---

## 5. Classes and Methods  
### 5.1 Patient Class  
**Attributes**:  
- `patientID`, `name`, `age`, `contactInfo`, `medicalHistory`, `visitRecords`  

**Key Methods**:  
- `updateContactInfo(patientID, newContactInfo)`  
- `addMedicalVisit(patientID, visitDetails)`  
- `searchPatient(patientID)`  

**Description**:  
The `Patient` class manages patient data, including personal details, medical history, and visits. It uses a Binary Search Tree (BST) for efficient searching and updating of patient information.

---

### 5.2 Appointment Class  
**Attributes**:  
- `appointmentID`, `patientID`, `doctorID`, `date`, `time`, `status`, `priority`  

**Key Methods**:  
- `scheduleAppointment(patientID, date, time, doctorID)`  
- `cancelAppointment(appointmentID)`  
- `rescheduleAppointment(appointmentID, newDate, newTime)`  
- `getAppointmentDetails(appointmentID)`  
- `prioritizeUrgentAppointments(appointmentID, priorityLevel)`  

**Description**:  
The `Appointment` class is responsible for managing hospital appointments, including scheduling, cancellation, and rescheduling. It supports prioritizing urgent appointments through a Priority Queue.

---

### 5.3 Billing Class  
**Attributes**:  
- `patientID`, `billingAmount`, `paymentHistory`, `outstandingBalance`  

**Key Methods**:  
- `generateBill(patientID, servicesRendered)`  
- `recordPayment(patientID, amount)`  
- `checkOutstandingBalance(patientID)`  

**Description**:  
The `Billing` class manages all billing operations, including generating bills for patients, recording payments, and tracking outstanding balances.

---

### 5.4 Report Generation Class  
**Attributes**:  
- `visitSummary`, `appointmentStats`, `revenueReports`  

**Key Methods**:  
- `generateVisitSummary(patientID)`  
- `generateAppointmentStats()`  
- `generateRevenueReport()`  
- `exportReport(reportData, format)`  

**Description**:  
The `Report Generation` class is used to generate reports for the hospital’s operations, including visit summaries, appointment statistics, and revenue reports. It uses sorting algorithms for organizing data.

---

## 6. System Integration  
The system integrates all modules—patient management, appointment scheduling, billing, waiting list management, and report generation—into a cohesive solution. Data flows seamlessly between modules to ensure efficient hospital operations.

---

## 7. Testing and Quality Assurance  
### 7.1 Unit Testing  
Each class and method is thoroughly tested using unit tests to ensure functionality, including edge cases for invalid input or overlapping appointments.

### 7.2 Integration Testing  
Testing the interaction between modules, ensuring that patient information flows correctly to the appointment system and billing system.

### 7.3 User Acceptance Testing (UAT)  
Testing the system with real users to ensure that the system meets the hospital's needs and performs as expected.

---

## 8. Documentation and Code Review  
Clear and concise documentation has been maintained for each class and method, ensuring that future developers can easily understand and extend the system. Regular code reviews ensure that the code meets quality standards and follows best practices.

---

## 9. Future Enhancements  
- **Mobile App Integration**: Create a mobile app for patients to book appointments and view medical history.  
- **AI Integration**: Implement AI to predict patient visits and appointment needs based on historical data.  
- **Data Analytics**: Implement more advanced analytics on patient visits and billing data for hospital management insights.

---

## 10. Conclusion  
The **Hospital Patient Management System** is an efficient, scalable solution designed to streamline hospital operations. By using advanced data structures and algorithms, the system ensures fast and reliable management of patient data, appointments, billing, and reports.
