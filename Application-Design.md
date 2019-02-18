Here is a general layout of the application.

## Backend:

The Controllers will have the @RestRepository annotation, and will have the @RequestMapping("api/") url mapping for the API access. The Controllers will have all of the application logic that will be called whenever the front end makes a request. They will make calls to the Data Access Objects (DAO), which access the database. The DAOs use the Mappers to map the data to the Models. 

Javascript HTTP GET request --> Controller --> Data Access Object --> Mapper --> Model

***

### Controllers
**AppointmentController**

```
// Return the list of appointments to /api/appointments
getAppointments();

// This will also deal with scheduling appointments when a POST request is made to /api/appointments/add
// Needs to match user to an employee and send emails
scheduleAppointment(Appointment appointment);
```

**BranchController**

```
// Return the list of branches to /api/branches
getBranches();

// Return the list of branches that offer a specific service to /api/branches/{serviceId}
getBranches(int serviceId);
```

**AppointmentSlotController**

```
// Logic to calculate appointment slots mapped to /api/appointment-slots/{branchId}/{serviceId}
getAppointmentSlots(int branchId, int serviceId);
```

**ManagerController**

```
// Return the list of managers to /api/managers
getManagers();
```

**UnavailableController**

```
// Return the list of unavailable times to /api/unavailables
getUnavailable();

// Add a new unavailable time to the database when POST request made to /api/unavailables/add
addUnavailable(Unavailable unavailable);
```

**ServiceController**

```
// Return the list of offered services to /api/services
getServices();
```

**CustomerController**

```
// Add a customer to the database
addCustomer(Customer customer);
```

***

### Data Access Objects
**AppointmentDAO**

**ServiceDAO**

**BranchDAO**

**ManagerDAO**

**CustomerDAO**

**SkillDAO**

**CalendarDAO**

**UnavailableDAO**

**BranchHoursDAO**
***

### Models
**Appointment**

**Unavailable**

**AppointmentSlot**

**Service**

**Branch**

**Manager**

**Customer**

**Skill**

**Calendar**

**BranchHours**

## Frontend:

The user will schedule an appointment in this order:
1. Choose service
2. Choose branch (Service must be offered)
3. Choose appointment time (Manager must be available to offer that service)
4. Enter personal details