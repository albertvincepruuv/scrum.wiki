# STANDUP Updates

# November 22, 2024

First Daily Scrum in the team

# What did you complete yesterday? 

1. Clean Up API and Deploy to Prod
   - Fixed Date issue when inquiring about today's report but open ai uses last year's date ✅ 
   - Ensured that Company ID will be used as filter by instruction OPen AI to always generate prompt with company filter ✅ 
   - Fixed issues about returning data such as Date or Decimal, it causes error when returning it ✅ 
   - Investigate and Addressed issues when Cortex Analyst is overloaded, must return the user with a proper message ✅ 
   - Filtered response to exclude returning company id in the suggested queries ✅ 
   - Remove Message this is how we interpret the query ✅ 
2. Deployed Latest Changes in Pascal in Prod ✅ 
3. Store Messages into User's account using Snowflake Database ✅ 
   - Create Table in SF ✅ 
   - Implement a module SF Call to Save thread id there ✅ 
   - Implement a module to retrieve the thread id when the user logs in ✅ 
   - Implement a module in Front End to Display the previous message ✅ 

# Anything blocking your progress?

None

# What will you do today?

1. Pascal Fix Issues
   - Fix Issue in Safari where it logouts in m.pruuv.com, qa-m.pruuv.com ✅ 
   - Replace Activity Ads CRM > Sales funnel Activity, activity_ads_crm.yaml > sales_funnel_activity.yaml, Deploy QA, UAT, Prod ✅ 
   - Check and Verify Instructions across QA, UAT and Prod ✅ 
   - Capture 500/502/503 errors in Production ✅ 
   - Fix AI inconsistent responses
   - Fix Displaying of Answers when the data is loaded from the thread
   - Fix Thread Locking issue in production
   - Fix Font Assets Not Found (last item to done)
2. Cursor AI Demo Session ✅ 

# What will you do next?

1. Pascal
   - Fix Displaying of Answers when the data is loaded from the thread
   - Fix Thread Locking issue in production
   - Fix Scrolling issue when opening it on mobile
   - Test PWA in Mobile Devices
   - Fix Font Assets Not Found (last item to be worked on)
   - Rating Module for the Answers
   - User Interface Fixes/Development 





