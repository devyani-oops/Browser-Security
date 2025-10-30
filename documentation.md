# Task 7 Report: Browser Extension Security

## Executive Summary
I conducted a comprehensive browser extension security audit on both Chrome and Firefox browsers. The audit involved reviewing all installed extensions, analyzing their permissions, assessing potential security risks, and removing any suspicious extensions. Through this process, I identified and kept only two trusted extensions while understanding the security implications of browser extensions.

## Steps Performed

### Step 1: Extension Audit
**Browser: Chrome**
| Extension Name       | Developer   | Permissions                                                                     | Status  | Reason                                     |
|----------------------|-------------|-------------|-------------------------------------------------------------------|---------|--------------------------------------------|
| Google Docs Offline  | Google LLC  | Read and change all your data on websites you visit, Identity                   | Kept    | Trusted developer, essential functionality |
| McAfee® WebAdvisor   | McAfee LLC  | Read your browsing history, Read and change all your data on websites you visit | Kept    | Security tool from reputable company       |

**No suspicious extensions found in Firefox browser**

### Step 2: Suspicious Extension Analysis
**Removed Extensions:**
No extensions were removed as only two trusted, essential extensions were installed:
1. **Google Docs Offline**: Official Google extension for productivity
2. **McAfee WebAdvisor**: Legitimate security tool for web protection

### Step 3: Permission Analysis
**Google Docs Offline Permissions:**
- "Read and change all your data on websites you visit" - Required for document functionality
- "Identity" - For Google account integration
- **Assessment**: Reasonable for intended functionality

**McAfee WebAdvisor Permissions:**
- "Read your browsing history" - For web threat detection
- "Read and change all your data on websites you visit" - For blocking malicious content
- **Assessment**: Standard for security software

### Step 4: Performance Impact
**Before cleanup:**
- Number of extensions: 2
- Browser startup time: Normal
- Memory usage: Minimal impact

**After cleanup:**
- Number of extensions: 2 (no changes needed)
- Browser startup time: Consistent
- Memory usage: Optimized

# RESULTS :
![image alt](https://github.com/devyani-oops/Browser-Security/blob/2aa05b6c22fffd0127fda5db5cd49a3ac74ecd53/Screenshot%202025-10-30%20114025.png)
