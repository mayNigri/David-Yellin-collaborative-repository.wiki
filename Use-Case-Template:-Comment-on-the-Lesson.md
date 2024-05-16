**Use Case Name:** Comment on a Lesson  
**Description:** Allows a user to post a comment on a lesson uploaded by another user.
**Actor:** teacher, DB

**Preconditions:**
- The user must be logged in.
- The lesson on which to comment must exist in the database.

**Main Flow:**
1. The user navigates to a lesson they wish to comment on.
2. The system queries the database to retrieve and display the lesson along with existing comments.
3. The user enters their comment in the provided text area.
4. The user submits the comment.
5. The system validates the comment (e.g., checks for inappropriate content).
6. The system saves the comment to the database associated with the lesson.
7. The system updates the display to include the new comment under the lesson.
8. The system triggers a notification to inform the owner of the lesson about the new comment.


**Alternative Flows:**
- **A5a. If the comment contains inappropriate content:** The system displays an error message, and the comment is not posted.
- **-A3a. If the text area is left empty and submit is pressed:** The system prompts the user to enter text before submitting.


**Exception Flows:**
- **E6a. If the database update fails:** The system displays an error message indicating that the comment cannot be saved at this time.

**Postconditions:**
- The comment is saved in the database and displayed under the lesson.
- The user(who uploaded) receives notifications about comments on their uploaded lessons.
