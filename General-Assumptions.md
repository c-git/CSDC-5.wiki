The intention for this page is to list general assumptions so everyone is on the same page.

1. All dates and times will be in UTC
- At no time will the system be required to take two pictures simultaneously (At least a 2 second window between pictures)
- All c methods that call malloc will either free the memory or include a warning in their description saying, "WARN! Caller Responsible for returned memory"
- In the 
