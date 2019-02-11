Here is a general layout of the application.

## Backend:

### Controllers
**AppointmentController**

Return the list of appointments to /api/appointments

**BranchController**

Return the list of branches to /api/branches

**AppointmentSlotController**

Logic to calculate appointment slots mapped to /api/appointmentSlots/{branchId}

**Manager**

### Data Access Objects
**AppointmentDAO**

**ServiceDAO**

**BranchDAO**

**ManagerDAO**

**CustomerDAO**

### Models
**Appointment**

**AppointmentSlot**

**Service**

**Branch**

**Manager**

**Customer**
