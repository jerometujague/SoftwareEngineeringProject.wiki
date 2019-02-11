Here is a general layout of the application.

## Backend:

### Controllers
**AppointmentController**

```
// Return the list of appointments to /api/appointments
getAppointments();

// This will also deal with scheduling appointments when a POST request is made to /api/appointments/add
scheduleAppointment(Appointment appointment);
```

**BranchController**

```
// Return the list of branches to /api/branches
getBranches();
```

**AppointmentSlotController**

```
// Logic to calculate appointment slots mapped to /api/appointmentSlots/{branchId}
getAppointmentSlots();
```

**ManagerController**

```
// Return the list of branches to /api/managers
getManagers();
```

**UnavailableController**

```
// Return the list of unavailable times to /api/unavailables
getUnavailable();

// Add a new unavailable time to the database when POST request made to /api/unavailables/add
addUnavaiable(Unavailable unavailable);
```

### Data Access Objects
**AppointmentDAO**

**ServiceDAO**

**BranchDAO**

**ManagerDAO**

**CustomerDAO**

**SkillDAO**

### Models
**Appointment**

**AppointmentSlot**

**Service**

**Branch**

**Manager**

**Customer**

**Skill**
