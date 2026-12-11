# Threat Hunting


      <details> <summary> <h4> TEXT (Expand)</h4></summary>
        
      ```kql
      ```
      </details>


- [Which Devices are Internet Facing?](https://raw.githubusercontent.com/EEN421/KQL-Queries/refs/heads/Main/Which%20Devices%20are%20Internet%20Facing%3F.kql) **nice**

<details> <summary> <h4>Devices are involved in high severity alerts (Expand)</h4></summary>
  
```kql
let DeviceWithHighAlerts = AlertInfo
| where Severity == "High"
| project AlertId, Title, Timestamp
| join kind=inner (
    AlertEvidence
    | where EntityType == "Machine"
    | project AlertId, DeviceId
) on AlertId
| distinct DeviceId, AlertId, Title, Timestamp
| summarize
    HighSevAlerts = dcount(AlertId),
    AlertDetails = make_set(pack("Title", Title, "Timestamp", Timestamp))
    by DeviceId;
let DeviceWithCriticalCve = DeviceTvmSoftwareVulnerabilities
| join kind=inner (DeviceTvmSoftwareVulnerabilitiesKB) on CveId
| where IsExploitAvailable == 1 and CvssScore >= 7
| summarize
    NumOfVulnerabilities = dcount(CveId),
    DeviceName = any(DeviceName)
    by DeviceId;
DeviceWithCriticalCve
| join kind=inner DeviceWithHighAlerts on DeviceId
| project HighSevAlerts, DeviceName, NumOfVulnerabilities, AlertDetails
| sort by HighSevAlerts
```
</details>


<details> <summary> <h4> Which Devices are Internet Facing (Expand)</h4></summary>
  
```kql
```
</details>
