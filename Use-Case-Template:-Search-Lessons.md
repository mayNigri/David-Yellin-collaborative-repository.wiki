**Use Case Template:** Search Lessons

**Use Case Name:** Search Lessons  
Description: Allows users to search for lessons using keywords.
Actor: teacher, DB

**Preconditions:**
- The user has access to the search functionality on the platform.

**Main Flow:**
1. The user enters one or more keywords in the search bar.
2. The user submits the search query.
3. The system processes the query and retrieves matching lessons from the database.
4. The system displays the results to the user.

**Alternative Flows:**
- **A3a. No results found:** The system displays a message indicating no lessons match the search criteria.

**Exception Flows:**
- **E3a. If the database search fails (e.g., server error):** The system displays an error message and asks the user to try again later.

**Postconditions:**
- The system displays lessons matching the search criteria.
