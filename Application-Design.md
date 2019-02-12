Here is a general layout of the application.

## Backend:

The Controllers will have the @RestRepository annotation, and will have the @RequestMapping("api/") url mapping for the API access. The Controllers will have all of the application logic that will be called whenever the front end makes a request. They will make calls to the Data Access Objects (DAO), which access the database. The DAOs use the Mappers to map the data to the Models. 

Javascript HTTP request --> Controller class --> Data Access Object --> 

### Controllers
**AppointmentController**

```
// Return the list of appointments to /api/appointments
getAppointments();

// This will also deal with scheduling appointments when a POST request is made to /api/appointments/add
scheduleAppointment(Appointment appointment);
    // Needs to match user to an employee and send emails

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

**Unavailable**

**AppointmentSlot**

**Service**

**Branch**

**Manager**

**Customer**

**Skill**