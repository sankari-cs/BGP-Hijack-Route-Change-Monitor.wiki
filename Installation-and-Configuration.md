<html>
<body>
<!--StartFragment--><h1><span>Installation and Configuration – BGP Hijack &amp; Route-Change Monitor</span></h1><h2><span>1. Introduction</span></h2><p><span>This page explains how to install, configure, and run the BGP Hijack &amp; Route-Change Monitor.</span></p><p><span>The project is developed using Python 3.11+ and uses RIPE RIS Live to receive BGP routing updates.</span></p><p><span>The application supports two monitoring modes:</span></p><ul><li><p><strong><span>Offline Replay Mode:</span></strong><span> Processes synthetic or previously recorded BGP routing events without requiring a live connection.</span></p></li><li><p><strong><span>Live Monitoring Mode:</span></strong><span> Connects to RIPE RIS Live through WebSockets and processes incoming routing updates.</span></p></li></ul><h2><span>2. System Requirements</span></h2>
Requirement | Specification
-- | --
Operating System | Windows, Linux, or Kali Linux
Python | 3.11 or later
Package Manager | pip
IDE | Visual Studio Code or another Python IDE
Internet Connection | Required for live monitoring
Git | Recommended for repository management
Browser | Required for dashboard access

<h2><span>17. Summary</span></h2><p><span>The installation process prepares the Python environment, installs the live-monitoring dependency, and configures the monitored prefixes and detection thresholds.</span></p><p><span>After configuration, the application can run in offline replay mode or connect to RIPE RIS Live for live BGP routing monitoring.</span></p><!--EndFragment-->
</body>
</html>