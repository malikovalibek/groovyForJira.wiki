Force the security level of an issue to private when the reporter's domain is adaptavist.com using a ScriptRunner Simple Script Validator.

https://library.adaptavist.com/entity/confirm-the-security-level-is-correct-for-a-user-to-be-able-to-transition

import com.atlassian.jira.component.ComponentAccessor
import com.atlassian.jira.issue.security.IssueSecurityLevelManager

def reporterDomain = issue.reporter.emailAddress.split("@").last()

// if the reporter domain is adaptavist.com then the issue should be private
if (reporterDomain == "adaptavist.com") {
def securityLevelManager = ComponentAccessor.getComponent(IssueSecurityLevelManager)
def securityLevelId = issue.securityLevelId

return securityLevelId ? securityLevelManager.getIssueSecurityName(securityLevelId) == "Private" : false
}

true