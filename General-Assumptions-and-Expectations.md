The intention for this page is to list general assumptions so everyone is on the same page.

- All dates and times will be in UTC
- At no time will the system be required to take two pictures simultaneously (At least a 2 second window between pictures)
- All c methods that call malloc will either free the memory or include a warning in their description saying, "WARN! Caller Responsible mem returned"
- If code is written that is responsible for memory, the code to free the memory shall be written immediately. If unable to write the code to free the memory immediately then a todo comment should be written till the code to free the memory is written. Once the memory is freed unless the point is going to go out of scope please set to NULL. [Explanation of what can go wrong if not set to NULL](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=87152148)
- In the word string in the c section of the code shall mean a character array that is null terminated
