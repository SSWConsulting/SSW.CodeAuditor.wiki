# Welcome to the SSW.CodeAuditor KB!

## Why are some working websites reported as broken in CodeAuditor?
- After verifying, we discovered that certain websites such as Microsoft and Twitter employ measures against web scraping. These measures may include login authentication or the generation of multiple CORS network errors, as shown in the below screenshot. As a result, although the websites continue to function normally, CodeAuditor labels them as errors in its reports.
- To address this issue, we still include these sites in the analysis report but list them under the Non-scrapable sites section.

  ![image](https://user-images.githubusercontent.com/67776356/233236949-bc524178-04e9-4d09-a536-268218788fe4.png)

  **Figure: Microsoft website returning CORS network errors**

### Known websites that has anti web scraping measures
- In CodeAuditor, a designated section is allocated to record instances of unsuccessful scraping attempts. 
- The following is a list of websites that are recognized to have implemented anti-web scraping measures:
1. https://learn.microsoft.com/en-us/
2. https://support.google.com/
3. https://twitter.com/
3. https://marketplace.visualstudio.com/
4. https://www.nuget.org/