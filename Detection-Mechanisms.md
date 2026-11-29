<html>
<body>
<!--StartFragment--><h1><span>Detection Mechanisms – BGP Hijack &amp; Route-Change Monitor</span></h1><h2><span>1. Overview</span></h2><p><span>The BGP Hijack &amp; Route-Change Monitor uses a Python-based detection engine to analyze routing updates received from RIPE RIS Live.</span></p><p><span>The detection engine processes routing information, compares announced prefixes and Autonomous System (AS) paths against configured or learned network baselines, and identifies suspicious routing behavior.</span></p><p><span>The system implements three main detector classes:</span></p><ol start="1"><li><p><span>Origin Detector</span></p></li><li><p><span>Transit Detector</span></p></li><li><p><span>Instability Detector</span></p></li></ol><p><span>Together, these detectors generate five types of security findings.</span></p><h2><span>2. BGP Monitoring and Detection Pipeline</span></h2><p><span>Every incoming routing update passes through several processing stages before an alert is generated.</span></p><pre><code><span>       RIPE RIS Live
             |
             v
       BGP UPDATE
             |
             v
     Peer Rate Limiting
             |
             v
      AS Path Normalization
             |
             v
      Duplicate Filtering
             |
             v
      Route Change Analysis
             |
             v
       Detection Engine
             |
      +------+------+
      |      |      |
      v      v      v
   Origin  Transit  Instability
  Detector Detector Detector
      |      |      |
      +------+------+
             |
             v
      Incident Management
             |
             v
       Peer Consensus
             |
             v
      Severity Calculation
             |
             v
       Alert Generation
             |
       +-----+-----+
       |           |
       v           v
    Dashboard   JSONL Logs</span></code></pre><h2><span>3. Origin Detector</span></h2><p><strong><span>Source file:</span></strong><span> </span><code><span>bgpmon/detectors.py</span></code></p><p><span>The Origin Detector identifies unexpected Autonomous System announcements for monitored IP prefixes.</span></p><p><span>It supports three detection types.</span></p><h3><span>A. Origin Hijack</span></h3><p><strong><span>Detection logic:</span></strong></p><ol start="1"><li><p><span>The system receives a BGP announcement.</span></p></li><li><p><span>It checks whether the announced prefix matches an entry in the configured watchlist.</span></p></li><li><p><span>It extracts the origin AS from the normalized AS path.</span></p></li><li><p><span>It compares the observed origin against the expected origin AS numbers.</span></p></li><li><p><span>If the observed origin is not authorized in the watchlist, it generates an origin hijack finding.</span></p></li></ol><p><strong><span>Example:</span></strong></p>
Parameter | Value
-- | --
Monitored prefix | 203.0.113.0/24
Expected origin | AS64500
Observed origin | AS64666
Detection result | Origin Hijack

<p><span>The engine also uses peer-count milestones:</span></p><pre><code><span>1 → 3 → 10 → 25 → 100 peers</span></code></pre><p><span>When an incident reaches a new milestone, the engine can issue an updated alert with a recalculated severity score.</span></p><p><span>This helps reduce duplicate alerts while showing when suspicious routing behavior becomes visible to more collectors.</span></p><h2><span>10. Duplicate Filtering and Rate Limiting</span></h2><p><strong><span>Source files:</span></strong><span> </span><code><span>bgpmon/engine.py</span></code><span> and </span><code><span>bgpmon/ratelimit.py</span></code></p><h3><span>Duplicate Filtering</span></h3><p><span>The engine tracks the last normalized route for each collector peer and prefix.</span></p><p><span>If the same normalized route is received again, it is filtered as a duplicate.</span></p><h3><span>Peer Rate Limiting</span></h3><p><span>The engine limits the number of updates accepted from an individual collector peer within a configured time window.</span></p><p><span>This prevents one high-volume peer from consuming excessive monitoring resources.</span></p><h3><span>Alert Rate Limiting</span></h3><p><span>The engine also limits repeated alerts for the same finding key to avoid overwhelming the dashboard.</span></p><h2><span>11. Alert Generation and Logging</span></h2><p><span>When a finding passes the configured peer-consensus, severity, and alert-rate limits, the engine generates an alert.</span></p><p><span>Alert information includes:</span></p><ul><li><p><span>Alert ID.</span></p></li><li><p><span>Finding type.</span></p></li><li><p><span>Severity level.</span></p></li><li><p><span>Severity score.</span></p></li><li><p><span>Affected IP prefix.</span></p></li><li><p><span>Observed origin AS.</span></p></li><li><p><span>Expected origin AS numbers.</span></p></li><li><p><span>Number of collector peers.</span></p></li><li><p><span>First-seen and last-seen timestamps.</span></p></li><li><p><span>AS path.</span></p></li><li><p><span>RPKI validation result, when available.</span></p></li><li><p><span>Detection summary.</span></p></li><li><p><span>Recommended investigation advice.</span></p></li></ul><p><span>Alerts are made available through the web dashboard and can be stored in JSON Lines format.</span></p><h2><span>12. Configuration</span></h2><p><span>The main detection settings are configured in </span><code><span>config.toml</span></code><span>.</span></p><p><span>Example:</span></p><pre><code><span>[detection]
warmup_seconds = 60
min_peers_watch = 1
min_peers_learned = 3
flap_threshold = 6
flap_window = 60
incident_ttl = 900</span></code></pre><p><span>A monitored network can be configured as follows:</span></p><pre><code><span>[[watch]]
label = "Example Network"
prefix = "203.0.113.0/24"
origins = [64500]
upstreams = [3356]</span></code></pre><p><span>Use real prefixes and authorized AS numbers for actual monitoring. The example IP range is reserved for documentation.</span></p><h2><span>13. Important Detection Limitations</span></h2><ul><li><p><span>Origin changes can be caused by legitimate network changes.</span></p></li><li><p><span>Unexpected upstream announcements do not automatically indicate hijacking.</span></p></li><li><p><span>RPKI validation depends on the completeness and freshness of the available local ROA data.</span></p></li><li><p><span>Learned origin baselines depend on announcements received during the warm-up period.</span></p></li><li><p><span>Detection results depend on which routes are visible through RIPE RIS Live.</span></p></li><li><p><span>Synthetic routing scenarios are useful for testing but do not prove real-world detection effectiveness.</span></p></li></ul><h2><span>14. Summary</span></h2><p><span>The BGP Hijack &amp; Route-Change Monitor combines prefix ownership checks, learned origin baselines, upstream AS comparison, route instability tracking, AS path normalization, and RPKI validation.</span></p><p><span>The detection engine transforms incoming BGP routing updates into structured security findings, merges related observations, calculates severity, and presents actionable alerts.</span></p><p><span>The result is a lightweight monitoring platform designed to improve visibility into suspicious BGP routing behavior and support network security investigations.</span></p><!--EndFragment-->
</body>
</html>