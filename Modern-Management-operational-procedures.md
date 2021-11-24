Daily
- Check alerts in Microsoft Defender for Cloud Apps
- Check Incidents and alerts in Microsoft 365 Security Center
-- Follow up eacht incident and alert
- Check Backup (if applicable)
- Check if there are any open Consent requests in Azure AD
- Monitoring the availability of mission-critical applications
- Check failed Conditional Access policies
-- Check flagged sign-in sessions
- Check for any non-compliant devices and remediate
- Review Submissions (User reported messages through Report message add-in)
- Check service health for any known issues affecting the tenant

Weekly
- Check Message Center (new functionality)
- Check OS versions (latest version)
- Check Compliance devices (Compliance = YES)
- Check performance devices via Endpoint Analytics
- Check successful application installation
- Create Weekly reports
- Validate Device Inventory
-- Remove old devices from Microsoft Endpoint Manager
-- Remove old devices from Azure Active Directory
- Export device configuration to documentation file
- Check OneDrive sync Health
- Review Endpoint analytics
-- Startup performance
-- Application reliability
-- 

Monthly
- Check update of Security baselines, if yes.. then implement release moderately by means of. deployment rings
- Updating applications based on new versions (Software Distribution through MEM) - Use Vulnerability Management Dashboard to determine installed applications on endpoints
- Check What's new Intune/Azure AD - and translate to environment
- Check M365 roadmap and translate to environment
- Windows Updates via Deployment Rings
-- Validate Safeguards
-- Validate Windows Update Reporting 
- Monthly report (NNTB)
- Go through the list of unwanted software and take actions to remove it
- Validate the Secure Score and implement recommendations
- Validate tenant settings against baseline
- Check Apps Health in the Microsoft 365 Apps admin center
- Validate DKIM/DMARC/SPF records in monitoring solution (like Valimail etc..)
- Check Exchange Mailflow report

Quarter
- Check if there are new apps that need to be included in APP/ACP?
- Check to what extent EXO configuration still complies with "Standard" best practice from Microsoft
- Check and govern inactive Guest users
- Cleanup any unused Teams/SharePoint environments
- Review Admins within the environment

Half year
- Review applications in MCAS

Year
- Increase version numbers in Device Restrictions and App Protection Policies to latest version -1
- Overall review of the environment