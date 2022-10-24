### Contents
- [Reference](https://github.com/gfcrbg/RuleZ/wiki#reference)  
- [Workflow](https://github.com/gfcrbg/RuleZ/wiki#workflow)  
- [GitHub](https://github.com/gfcrbg/RuleZ/wiki#github)  
- [Test Environments](https://github.com/gfcrbg/RuleZ/wiki#test-environments)  
- [Comments](https://github.com/gfcrbg/RuleZ/wiki#comments)  
- [Writing Format](https://github.com/gfcrbg/RuleZ/wiki#writing-format)  
- [Training](https://github.com/gfcrbg/RuleZ/wiki#training)    
 
***

### Reference

[Sassie Knowledge Base](https://help.sassieshop.com/support/home)

[RuleZ Documentation](https://sassierulez.wordpress.com/)

[RuleZ Cause and Effect](https://www.sassieshop.com/site/z/rulez/index.php)

[Scorecard IDs and Names](https://docs.google.com/spreadsheets/d/140ifGhWZU9y4PekAu6ZI0isBODv-wRanT1fvwsYOFMw/edit#gid=0)

***

### Workflow
1. User requests RuleZ via IT ticket submission in Salesforce.  Verify, with the user, the correct scorecard by survey ID.  Not survey title.
2. Select appropriate environment to test RuleZ.
3. If tests are successful, request the user to review your work for approval.
4. If approved, commit code to the live environment.  Copy finalized code and paste in GitHub.  Create new folder if necessary. 

***

### GitHub
This wiki is the hub for all things RuleZ.  

The RuleZ [repo](https://github.com/gfcrbg/RuleZ) contains the scripts on every scorecard.  
Copy the finalized code from Sassie and paste in the RuleZ repo.  Commit to respected file.

***

### Test Environments
Sassie [UAT](https://uat.realitybasedreports.com/index.norm.php)  
UAT is the preferred test environment.  Any tests conducted here will absolutely not affect the data in Sassie Main.  For an updated UAT environment, submit a support tracker and request a UAT sync.  A sync can take anywhere from 30 to 120 minutes.

Sassie [Production](https://www.sassieshop.com/2mysteryshopinc/admin/LoginAdmin.norm.php?mode=submit&relogin=)  
The benefit of testing in Sassie Main is not having to wait for Sassie to sync UAT.  Copy a scorecard to the client ‘Test Environment’ and conduct tests there.

***

### Comments
RuleZ comments, (double forward slash to comment) `// this is a comment`, are necessary to explain each block of RuleZ code.  Keep it simple and succinct.  Word the comment for easy explanation.  The purpose is to simply copy and paste the comment to personnel that require a basic understanding of what the code is doing.

***

### Writing Format
```
//*******************************	
// CID: {client ID #}	
// SID: {survey ID #}	
// Last Updated: {date}	
//*******************************	




//*******************************
// {NAME OF SECTION} - Begin
//*******************************

// {comments go here -->} If QID 1631 is answered Option 2, then disappear and clear answer to QID 1641.
ifQ(1631)
.answered(2)
.disappear(Q(1641))
.clearAnswer(Q(1641));

//-------------------------------
// Sub-section - Begin
//-------------------------------

// {comments go here -->}
ifQ(3322)
.answered(3)
.disappear(Q(1321))
.clearAnswer(Q(1321));

//-------------------------------
// Sub-section - End
//-------------------------------

//*******************************
// {NAME OF SECTION} - End
//*******************************
```
***  

### Clock Time  
To trigger RuleZ based on a 24-hour clock, you must utilize seconds in the script.  
For instance 1pm is written as `46800`.

**Basic Conversion**  

| Seconds  | Length of Time |
| ------------- | ------------- |
| 60  | 1 minute  |
| 1800  | 30 minutes  |
| 3600  | 1 hour  |  
  
  

**Quick Reference**  

| Hour  | Seconds |
| ------------- | ------------- |
| 12:00 AM  | 0  |
| 1:00 AM  | 3600  |
| 2:00 AM  | 7200  |
| 3:00 AM  | 10800  |
| 4:00 AM  | 14400  |
| 5:00 AM  | 18000  |
| 6:00 AM  | 21600  |
| 7:00 AM  | 25200  |
| 8:00 AM  | 28800  |
| 9:00 AM  | 32400  |
| 10:00 AM  | 36000  |
| 11:00 AM  | 39600  |
| 12:00 PM  | 43200  |
| 1:00 PM  | 46800  |
| 2:00 PM  | 50400  |
| 3:00 PM  | 54000  |
| 4:00 PM  | 57600  |
| 5:00 PM  | 61200  |
| 6:00 PM  | 64800  |
| 7:00 PM  | 68400  |
| 8:00 PM  | 72000  |
| 9:00 PM  | 75600  |
| 10:00 PM  | 79200  |
| 11:00 PM  | 82800  |





***

### Training
  
1. **Sandbox** - Utilize _Test Environment: RuleZ Training (Sandbox)_ SID: 4409
2. **Exercises** - Utilize _Test Environment: RuleZ Training (Exercises)_ SID: 4417
3. **Minor RuleZ requests** - Trainer's discretion. 
4. **Major RuleZ requests** - Trainer's discretion. 


