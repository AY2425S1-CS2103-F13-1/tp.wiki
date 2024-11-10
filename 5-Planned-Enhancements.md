To address known limitations and improve user experience in SpleetWaise, the following planned enhancements have been outlined. These enhancements focus on refining existing features, improving error handling, and expanding functionality. Each item targets specific user feedback and usage scenarios to make the app more efficient and user-friendly.

1.  **Increase usability of search-related features**
    Search related commands such as `find` and `filterTxn` could be more intuitive by allowing partial matches and relaxing constraints on keywords. For instance, we aim to improve `find` so users can find contacts based on partial matches not just `names`, but also `phone numbers`, and `email` `addresses`, etc. Similarly, the `filterTxn` command currently supports exacts matches for filter by `amount`, `person`, `date`, `status`, and `category`; only `description` support partial matching. We plan to explore partial matching for other parameters such as the `day`, `month`, `year` in `date`, making it easier for users to find transactions with similar or related keywords.

2. **Enhance specificity in error messages**
   Currently, error messages may lack specificity, such as in the case of duplicate transactions - stating "Transaction already exists in the transaction book" without further details. We plan to enhance error messages to provide clear reasons for the error, helping users correct errors faster. For example, specify "Transaction already exists in the transaction book: duplicate fields with description, date and amount."

3. **Enhance input validation**
   Some inputs, like phone numbers are currently restricted to the format of Singapore's phone number, which can frustrate users if they have internation friends and want to save phone numbers of different format, such as having country code. We plan to adjust validation to allow broader input ranges where possible and potentially utilise warnings instead of outright rejection to improve user flexibility.

4. **Implement duplicate detection improvements**  
   Duplicate detection in address book and transaction book can be ambiguous, as near match cases like "John Doe" and "john doe" might not be flagged correctly. We aim to refine duplicate detection to include near-match cases and provide warnings to avoid potential duplicate entries.

5. **Improve storage path location in status bar**
   Currently, status bar only show file path of address book. Although the file path of transaction book is in the same location, such path can be changed and the user may find it difficult to locate the file path of transaction book. We plan to add the file path of transaction book in the status bar for better clarity.

These enhancements aim to improve usability, error handling, and functionality, enhancing the overall SpleetWaise experience for users.
