Scope
This document describes how and when we fix security bugs. It does not describe the complete security process. This you can find here: [Information Security Policy](https://github.com/craft-coders/mailto.wiki-Send-Emails-to-Confluence/wiki/Information-Security-Policy). 

Security bug fix Service Level Objectives (SLO)
We have defined the following timeframes for fixing security issues in our products:

Accelerated Resolution Timeframes

These timeframes apply to all cloud-based Atlassian products, and any other software or system that is managed by Atlassian, or is running on Atlassian infrastructure.

Critical severity bugs (CVSS v2 score >= 8, CVSS v3 score >= 9) to be fixed in product within 2 weeks of being reported
High severity bugs (CVSS v2 score >= 6, CVSS v3 score >= 7) to be fixed in product within 4 weeks of being reported
Medium severity bugs (CVSS v2 score >= 3, CVSS v3 score >= 4) to be fixed in product within 6 weeks of being reported
Low severity bugs (CVSS v2 score < 3, CVSS v3 score < 4) to be fixed in product within 25 weeks of being reported
Extended Resolution Timeframes

These timeframes apply to all self-managed Atlassian products, and Jira Align (both the cloud and self-managed versions). A self-managed product is installed by customers on customer-managed systems, and includes Atlassian's server, data center, desktop, and mobile applications.

Critical, High, and Medium severity bugs (CVSS v2 score >= 3, CVSS v3 score >= 4) to be fixed in product within 90 days of being reported
Low severity bugs (CVSS v2 score < 3, CVSS v3 score < 4) to be fixed in product within 180 days of being reported
Critical Vulnerabilities

When a Critical security vulnerability is discovered by Atlassian or reported by a third party, Atlassian will do all of the following:

Issue a new, fixed release for the current version of the affected product as soon as possible.
Issue a new maintenance release for a previous version as follows: 
 

PRODUCT
BACK PORT POLICY
EXAMPLE
Jira Software Server and Data Center

Jira Core Server and Data Center

Jira Service Desk Server and Data Center

Issue new bug fix releases for:

Any versions designated an 'Long Term Support release' that have not reached end of life.
All feature versions released within 6 months of the date the fix is released.
For example, if a critical security bug fix is developed on 1 January 2020, the following new bug fix releases would need to be produced:

Jira 8.6.x because 8.6.0 was released on 17 December 2019
Jira 8.5.x because 8.5.0 was released on 21 October 2019
Jira 8.4.x because 8.4.0 was released on 9 September 2019
Jira 8.3.x because 8.3.0 was released on 22 July 2019
Jira 7.13.x because 7.13 is a Long Term Support release, and 7.13.0 was released on 28 November 2018
Confluence Server and Data Center

Issue new bug fix releases for:

Any versions designated a 'Long Term Support release' that have not reached end of life.
All feature versions released within 6 months of the date the fix is released.
For example, if a critical security bug fix is developed on 1 January 2020, the following new bug fix releases would need to be produced:

Confluence 7.2.x because 7.2.0 was released on 12 December 2019
Confluence 7.1.x because 7.1.0 was released on 4 November 2019
Confluence 7.0.x because 7.0.0 was released on 10 September 2019
Confluence 6.13.x because 6.13 is a Long Term Support release, and 6.13.0 was released on 4 December 2018
Bitbucket Server and Data Center

Issue new bug fix releases for:

Any versions designated a 'Long Term Support release' that have not reached end of life.
All feature versions released within 6 months of the date the fix is released.
For example, if a critical security bug fix is developed on 1 January 2020, the following new bug fix releases would need to be produced:

Bitbucket 6.9.x because 6.9.0 was released on 10 December 2019
Bitbucket 6.8.x because 6.8.0 was released on 6 November 2019
Bitbucket 6.7.x because 6.7.0 was released on 1 October 2019
Bitbucket 6.6.x because 6.6.0 was released on 27 August 2019
Bitbucket 6.5.x because 6.5.0 was released on 24 July 2019
Bitbucket 6.3.0 was released on 14 May 2019, more than 6 months before the date of the fix. If it was designated a Long Term Support release, a bug fix release would also be produced.

All other products (Bamboo, Crucible, Fisheye, etc)

We will only issue new bug fix releases for the current and previous feature release version.

For example, if a critical security bug fix is developed on 1 January 2020 for Bamboo, the following new bug fix releases would need to be produced:

Bamboo 6.10.x because it was released on 17 September 2019 and is the current release
Bamboo 6.9.x because 6.9.0 is the previous release
It is important to stay on the latest bug fix release for the version of the product you are using (this is best practice). For example if you are on Jira Software 7.5.0, you should upgrade to Jira Software 7.5.3 proactively. If a new security bug fix is released, e.g. Jira Software 7.5.4, the delta between the two versions is minimal (i.e. only the security fix), making it easier to apply. 

The critical vulnerabilities resolution process does not apply to our Atlassian Cloud products as these services are always fixed by Atlassian without any additional action from customers.

Non-critical vulnerabilities
When a security issue of a High, Medium or Low severity is discovered, Atlassian will include a fix in the next scheduled release. The fix may also be backported to Long Term Support releases, if feasible. 

You should upgrade your installations when a bug fix release becomes available to ensure that the latest security fixes have been applied.

Other information
Severity level of vulnerabilities is calculated based on Severity Levels for Security Issues.

We will continuously evaluate our policies based on customer feedback and will provide any updates or changes on this page. 