# Welcome to the SSW.CodeAuditor KB!

**Why are some working websites reported as broken in CodeAuditor?**
- After verifying, we discovered that certain websites such as Microsoft and Twitter employ measures against web scraping. These measures may include login authentication or the generation of multiple CORS network errors, as shown in the below screenshot. As a result, although the websites continue to function normally, CodeAuditor labels them as errors in its reports.
- To address this issue, we propose to exclude these sites from our analysis altogether. 

![image](https://user-images.githubusercontent.com/67776356/233236949-bc524178-04e9-4d09-a536-268218788fe4.png)

**Figure: Microsoft website returning CORS network errors**