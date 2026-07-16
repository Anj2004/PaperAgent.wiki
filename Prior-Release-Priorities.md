### 16/06
<img width="577" height="266" alt="image" src="https://github.com/user-attachments/assets/01df82fc-d44b-42b7-868b-c9dd861260eb" /><br>
Had a null reference exception hitting. Forgot to keep new(). Since no initialisation took place, value defaulted to null. Resolved. 

New Bugs Identified: 
* dual entry of all households - resolve by restricting view of filtered households conditionally with isVisible
* bring in the look and feel of a drop down