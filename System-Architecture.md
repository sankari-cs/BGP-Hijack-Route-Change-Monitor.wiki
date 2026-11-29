<html>
<body>
<!--StartFragment--><h1><span>System Architecture – BGP Hijack &amp; Route-Change Monitor</span></h1><h2><span>1. Introduction</span></h2><p><span>The BGP Hijack &amp; Route-Change Monitor follows a modular architecture in which individual Python components handle configuration, routing data collection, normalization, detection, validation, incident management, and dashboard presentation.</span></p><p><span>The system is designed to process BGP routing updates continuously and convert them into structured security findings.</span></p><p><span>The main components are:</span></p><ol start="1"><li><p><span>Configuration Manager</span></p></li><li><p><span>RIPE RIS Live Data Collector</span></p></li><li><p><span>Routing Data Processor</span></p></li><li><p><span>Detection Engine</span></p></li><li><p><span>RPKI Validation Module</span></p></li><li><p><span>Incident and Alert Manager</span></p></li><li><p><span>Web Dashboard</span></p></li><li><p><span>Logging and Statistics Module</span></p></li></ol><h2><span>2. High-Level System Architecture</span></h2><pre><code><span>                  INTERNET ROUTING DATA
                           |
                           v
                    RIPE RIS Live
                           |
                           v
                  WebSocket Connection
                           |
                           v
                  bgpmon/ris.py
                           |
                           v
                 Incoming BGP Updates
                           |
                           v
                  bgpmon/engine.py
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
        Rate Limiting   AS Path       Duplicate
                        Normalization  Filtering
             |             |             |
             +-------------+-------------+
                           |
                           v
                    Detection Engine
                           |
              +------------+------------+
              |            |            |
              v            v            v
          Origin       Transit      Instability
         Detector      Detector      Detector
              |            |            |
              +------------+------------+
                           |
                           v
                    RPKI Validation
                           |
                           v
                  Incident Management
                           |
                           v
                  Peer Consensus Check
                           |
                           v
                   Severity Scoring
                           |
                           v
                    Alert Generation
                           |
              +------------+------------+
              |                         |
              v                         v
         Web Dashboard              JSONL Logs
              |
              v
        Live Statistics</span></code></pre><h2><span>3. Main Project Components</span></h2><h3><span>A. Configuration Manager</span></h3><p><strong><span>File:</span></strong><span> </span><code><span>bgpmon/config.py</span></code></p><p><span>The Configuration Manager loads and validates application settings from </span><code><span>config.toml</span></code><span>.</span></p><p><span>Its responsibilities include:</span></p><ul><li><p><span>Reading monitored IP prefixes.</span></p></li><li><p><span>Loading expected origin AS numbers.</span></p></li><li><p><span>Loading known upstream AS numbers.</span></p></li><li><p><span>Configuring RIPE RIS Live connection settings.</span></p></li><li><p><span>Setting detection thresholds.</span></p></li><li><p><span>Configuring rate limits.</span></p></li><li><p><span>Setting dashboard host and port.</span></p></li><li><p><span>Loading RPKI and alert logging paths.</span></p></li></ul><p><span>The configuration module converts the TOML configuration into validated Python configuration objects.</span></p><h3><span>B. RIPE RIS Live Data Collector</span></h3><p><strong><span>File:</span></strong><span> </span><code><span>bgpmon/ris.py</span></code></p><p><span>This module connects the application to the RIPE RIS Live streaming service.</span></p><p><span>It uses WebSockets to receive BGP routing updates from RIPE route collectors.</span></p><p><span>Main responsibilities:</span></p><ul><li><p><span>Establishing WebSocket connections.</span></p></li><li><p><span>Subscribing to monitored prefixes.</span></p></li><li><p><span>Receiving routing update messages.</span></p></li><li><p><span>Processing incoming JSON messages.</span></p></li><li><p><span>Forwarding valid routing updates to the detection engine.</span></p></li><li><p><span>Handling connection errors.</span></p></li><li><p><span>Reconnecting automatically using exponential backoff and jitter.</span></p></li></ul><p><span>The system supports prefix-based subscriptions and an optional global feed.</span></p><h3><span>C. Routing Data Processor</span></h3><p><strong><span>Files:</span></strong></p><ul><li><p><code><span>bgpmon/engine.py</span></code></p></li><li><p><code><span>bgpmon/normalize.py</span></code></p></li><li><p><code><span>bgpmon/ratelimit.py</span></code></p></li></ul><p><span>The Routing Data Processor prepares incoming routing information before it reaches the detection modules.</span></p><p><span>It performs three important operations.</span></p><p><strong><span>1. Peer Rate Limiting</span></strong></p><p><span>Limits excessive updates from individual collector peers using a sliding-window rate limiter.</span></p><p><strong><span>2. AS Path Normalization</span></strong></p><p><span>Processes AS paths by:</span></p><ul><li><p><span>Collapsing repeated adjacent AS numbers.</span></p></li><li><p><span>Detecting AS path loops.</span></p></li><li><p><span>Identifying AS_SET paths.</span></p></li><li><p><span>Extracting origin and upstream AS information when possible.</span></p></li></ul><p><strong><span>3. Duplicate Filtering</span></strong></p><p><span>Maintains the last normalized route for each collector peer and prefix.</span></p><p><span>Repeated identical route states are filtered to reduce unnecessary processing.</span></p><h3><span>D. Detection Engine</span></h3><p><strong><span>Files:</span></strong></p><ul><li><p><code><span>bgpmon/engine.py</span></code></p></li><li><p><code><span>bgpmon/detectors.py</span></code></p></li></ul><p><span>The Detection Engine is the central analysis component of the application.</span></p><p><span>It coordinates three detector classes.</span></p><p><strong><span>Origin Detector</span></strong></p><ul><li><p><span>Origin prefix hijacking.</span></p></li><li><p><span>Sub-prefix hijacking.</span></p></li><li><p><span>Learned origin AS changes.</span></p></li></ul><p><strong><span>Transit Detector</span></strong></p><ul><li><p><span>Unexpected upstream AS announcements.</span></p></li></ul><p><strong><span>Instability Detector</span></strong></p><ul><li><p><span>Repeated route announcements and withdrawals.</span></p></li><li><p><span>Route flapping identification.</span></p></li></ul><p><span>The engine processes detector findings and forwards them to incident management.</span></p><h3><span>E. RPKI Validation Module</span></h3><p><strong><span>File:</span></strong><span> </span><code><span>bgpmon/rpki.py</span></code></p><p><span>The RPKI module validates BGP route origins using locally available Route Origin Authorization (ROA) records.</span></p><p><span>It compares:</span></p><ul><li><p><span>Announced IP prefix.</span></p></li><li><p><span>Origin AS number.</span></p></li><li><p><span>Authorized maximum prefix length.</span></p></li></ul><p><span>Validation results:</span></p>
Status | Description
-- | --
Valid | The announcement matches an authorized ROA.
Invalid | The announcement violates an available ROA.
NotFound | No matching ROA is available.

<p><span>Run all tests:</span></p><pre><code><span>python -m unittest -v</span></code></pre><h2><span>8. Architecture Design Principles</span></h2><p><span>The project follows several important software design principles:</span></p><ul><li><p><strong><span>Modularity:</span></strong><span> Each component has a specific responsibility.</span></p></li><li><p><strong><span>Separation of Concerns:</span></strong><span> Data collection, analysis, validation, and presentation are handled separately.</span></p></li><li><p><strong><span>Scalability:</span></strong><span> Bounded data structures and rate limiting help control resource usage.</span></p></li><li><p><strong><span>Fault Tolerance:</span></strong><span> The live collector reconnects after connection failures.</span></p></li><li><p><strong><span>Observability:</span></strong><span> Processing statistics and structured alerts provide operational visibility.</span></p></li><li><p><strong><span>Testability:</span></strong><span> Individual modules can be tested independently.</span></p></li></ul><h2><span>9. Summary</span></h2><p><span>The BGP Hijack &amp; Route-Change Monitor uses a modular Python architecture to collect, process, analyze, and visualize BGP routing information.</span></p><p><span>RIPE RIS Live supplies routing updates, the processing pipeline prepares the data, detection modules identify suspicious routing behavior, RPKI provides origin validation, and the incident manager generates security alerts.</span></p><p><span>The web dashboard presents the results through a real-time monitoring interface.</span></p><p><span>This architecture provides a foundation for developing and extending a BGP routing security monitoring platform.</span></p><!--EndFragment-->
</body>
</html>