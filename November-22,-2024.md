# STANDUP Updates

# November 22, 2024

First Daily Scrum in the team

# What did you complete yesterday? 

1. Open AI Assistant Integration ✅ 
   - Apply chat threading to refer previous chat as context for the new message ✅ 
   - Configure Open AI Assistant instructions to refer previous chat as context for the new inquiry passed to CA ✅
   - Wrap the response from CA to Open AI to include it is thread ✅
2. Deploy Pascal AI to UAT ✅ 
3. Categories Review Meeting ✅ 

# Anything blocking your progress?

None

# What will you do today?

1. Clean Up API and Deploy to Prod
   - Fixed Date issue when inquiring about today's report but open ai uses last year's date ✅ 
   - Ensured that Company ID will be used as filter by instruction OPen AI to always generate prompt with company filter ✅ 
   - Fixed issues about returning data such as Date or Decimal, it causes error when returning it ✅ 
   - Investigate and Addressed issues when Cortex Analyst is overloaded, must return the user with a proper message ✅ 
   - Filtered response to exclude returning company id in the suggested queries ✅ 
   - Remove Message this is how we interpret the query ✅ 
2. Deployed Latest Changes in Pascal in Prod ✅ 
3. Store Messages into User's account using Snowflake Database
   - Create Table in SF
   - Implement a module SF Call to Save thread id there
   - Implement a module to retrieve the thread id when the user logs in
   - Implement a module in Front End to Display the previous message
4. Rating Module of Answers 

# What will you do next?

1. Store Messages into User's account using Snowflake Database
   - Create Table in SF
   - Implement a module SF Call to Save thread id there
   - Implement a module to retrieve the thread id when the user logs in
   - Implement a module in Front End to Display the previous message
2. Rating Module of Answers 




