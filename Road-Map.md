### Road Map

Ideas for next version / Improvements / Bug Fixes

1. Adding a Links Sections - I always come across web pages that I want to reference, maybe not go through at the moment, but remember for later or to reference later. (E.g. Microsoft's new Zero Trust assessment - https://learn.microsoft.com/en-us/security/zero-trust/assessment/get-started) I dont need to run it right now but want to be able to remember that link and article

2. Other formats to store (JSON, ARM and/or possibly Bicep

3. Change storage format. Currently everything is kept in flat files. Although the interface is fast, Pode.Web table builder starts to slow down when the file count (entries per type) reaches 2000. Possibly move to SQL, but would require a large re-write of the code

4. A team version that uses Entra ID OAuth for logins. This would also require a site certificate and SSL enabled.