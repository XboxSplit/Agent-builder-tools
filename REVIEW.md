---
Extended guidelines
 - [SubSec/Review-Guidelines:UserExpr.md](SubSec/Review-Guidelines:UserExpr.md)
 - [SubSec/Review-Guidelines:Handling.md](SubSec/Review-Guidelines:Handling.md)
---
 # Review guidelines

 ## Important Factors in this Repository 
 - Keep code that has [not been touched OR causes no problems/provides no significant reasons to be changed] as is.
 - Ensure when high priority files get altered in any way that they do not exhibit any new vulnerabilities/bugs/overall problems that weren't there before.
 - High priority files are dictated as (Any file that is needed for the main project to function)(Will cause a major failure/breakdown in other parts of the project if deleted or altered heavily)(
 - Narrow down patch-logs/pre OR post review changes to ensure clarification instead of broad logs that could refer to half of the project. An exception to that rule proceeds that the log is only fitting to be a general change (ie; rewrote entire call function to provide better predictability. | Flagged all of logic file for possible leak.)
 - Pertaining to the previous point, all changes/fixes should focused on a explicit focal problem that would be better be taken care of in a more precise manner, same exception persists in this point.

 ## Severity and Risk Assessment 
      Work order top>bottom
 - Top priority: Data Loss/Corruption, Game Breaking Problems
 - Critical: Buffer OverFlow, DeadLock, Race Condition, Null Dereferences, Infinite Loops
 - Severe: Unhandled Exceptions, Improper Initialization
 - Midline:  Memory Leak, False Conditional Checks, Off By One Error
 - Mild: UI Clipping, Unhandled Edge-Case Inputs, Suboptimal Database Queries
 - Observe: Deprecated API Usage, High Cyclomatic Complexity, Unstable Resource Spikes
 - Do-No-flag: Dev Note Typos, Dead code/unused variables, Code formatting and style inconsistencies (Still make a note to get it redone eventually)   
------


