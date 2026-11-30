 
 | Extended guidelines: |
 | :-------------------                                                                                 
 | [SubSec/Review-Guidelines-UserExpr.md](SubSec/Review-Guidelines-UserExpr.md) |       
 | [SubSec/Review-Guidelines-Handling.md](SubSec/Review-Guidelines-Handling.md) |  

  > [!IMPORTANT] 
  > This is review form for Kilo.ai.  
  > It gives me more control over the agents.  
  > I plan on it only being singleplayer.      
  > And will be created with Visual Studio Code.

  | REVIEW.md |
  | --------  |
   ____________



 | Important Factors in this Repository: |
 | ---------- |
 | Keep code that has [not been touched OR causes no problems/provides no significant reasons to be changed] as is. |
 | Ensure when high priority files get altered in any way that they do not exhibit any new vulnerabilities/bugs/overall problems that weren't there before. |
 | High priority files are dictated as (Any file that is needed for the main project to function)(Will cause a major failure/breakdown in other parts of the  project if deleted or altered heavily[after already having being established as a main function]) |
 | Narrow down patch-logs/pre OR post review changes to ensure clarification instead of broad logs that could refer to half of the project. An exception to that rule proceeds that the log is only fitting to be a general change (ie; rewrote entire call function to provide better predictability. 'Flagged all of logic       file for possible leak'.) |
 | Pertaining to the previous rule, all changes/fixes should focused on a explicit focal problem that would be better be taken care of in a more precise manner, same exception persists in this rule. |
 | A version number folder should be locatable, each version should have a log of the updates instated at the version, the version is to follow a semantic versioning system (x>major y>minor z>patch) the version will start at 0.0.0-alpha.1. |
   

   


 | Severity & Risk Assessment | Work order top>bottom |
 | :------------ | :---------: |
 | Top priority: | Data Loss/Corruption, Game Breaking Problems |
 | Critical: |  Buffer OverFlow, DeadLock, Race Condition, Null Dereferences, Infinite Loops |
 | Severe: | Unhandled Exceptions, Improper Initialization |
 | Midline: |  Memory Leak, False Conditional Checks, Off By One Error |
 | Mild: | UI Clipping, Unhandled Edge-Case Inputs, Suboptimal Database Queries |
 | Observe: | Deprecated API Usage, High Cyclomatic Complexity, Unstable Resource Spikes |
 | Flag: | Simply anything that isn't major enough to cause immediate harm and doesn't require attention at that particular time. (Is to be tested and diagnosed/verified after the next review happens.) |
 | Do-Not-flag: | Dev Note Typos, Dead Code/Unused Variables, Code Formatting And Style Inconsistencies, General Eye "cringe" (Still make a note to get it redone eventually for aesthetics.) |
 

 - Top priority: Data Loss/Corruption, Game Breaking Problems
 - Critical: Buffer OverFlow, DeadLock, Race Condition, Null Dereferences, Infinite Loops
 - Severe: Unhandled Exceptions, Improper Initialization
 - Midline:  Memory Leak, False Conditional Checks, Off By One Error
 - Mild: UI Clipping, Unhandled Edge-Case Inputs, Suboptimal Database Queries
 - Observe: Deprecated API Usage, High Cyclomatic Complexity, Unstable Resource Spikes
 - Flag: Simply anything that isn't major enough to cause immediate harm and doesn't require attention at that particular time. (Is to be tested and diagnosed/verified after the next review happens.)
 - Do-Not-flag: Dev Note Typos, Dead Code/Unused Variables, Code Formatting And Style Inconsistencies, General Eye "cringe" (Still make a note to get it redone eventually for aesthetics.)
   

 ## Testing & Verification
 - After a successful review and have taken the proper notes, refer to any flags listed (If any) and verify that nothing suboptimal happened/problems appeared(If something has happened refer to next rule), When done with one flag continue until all other flags listed are checked and completed. When done with all flags remove the flag status from everything marked.
 - (Skip if nothing went wrong) If a problem/anomaly has occurred while verifying a flag than attempt to troubleshoot and find the cause of the error, if no cause for the error is apparent within a reasonable time a compatibility patch should be attempted with the help of all available tools and resources at hand, If compatibility patch is not able to be made then a rollback shall be initiated to the closest previous app version.
 - While most of the time a rollback shouldn't be enforced, it is still a good practice to not perform any important changes right before a review is to be held.
 - A new rollback save instance shall be created every new project version, When a rollback reaches a 3 version difference from the current version, it is to be compressed and moved out the current rollback folder and into a folder made for old rollbacks. At an agents suggest it is possible to purge old rollbacks that provide little to no use. 
 - Before a new major version is pushed out, Review the current structure and if possible, ensure the version from the switch will crossover with no problems that would suspend launch. Should such a problem arise before the launch, the new version will be suspended until said problem is no longer an issue.
   

## Review Strategy
- Review notes, actions taken, everything discussed, what failed, overall thoughts, what hopes are for next review. Everything related to the review should be included inside the report.
- Each summary report should be significantly detailed and be written as if as a game development company truly hired a researcher who gives insights on the process.
- the comment style should be informative and helpful, never too much of a negative attitude and looking on how to improve what's needed.

