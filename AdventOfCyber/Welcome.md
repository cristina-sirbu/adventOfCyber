This is your new *vault*.

Make a note of something, [[create a link]], or try [the Importer](https://help.obsidian.md/Plugins/Importer)!

When you're ready, delete this note and make the vault your own.

Alert triaging

- **Severity:** How bad?
- **Time:** When?
- **Context:** Where in the attack lifecycle?
- **Impact:** Who or what is affected?

|   |   |   |
|---|---|---|
|**Key Factors**|**Description**|**Why It Matters?**|
|Severity Level|Review the alert's severity rating, ranging from Informational to Critical.|Indicates the urgency of response and potential business risk.|
|Timestamp and Frequency|Identify when the alert was triggered and check for related activity before and after that time.|Helps identify ongoing attacks or patterns of repeated behaviour.|
|Attack Stage|Determine which stage of the attack lifecycle this alert indicates (reconnaissance, persistence, or data exfiltration).|It gives insight into how far the attacker may have progressed and their objective.|
|Affected Asset|Identify the system, user, or resource involved and assess its importance to operations.|Prioritises response based on the asset's importance and the potential impact of compromise.|
After identifying which alerts deserve further attention, it's time to dig into the details. Follow these steps to investigate and correlate effectively:

- **Investigate the alert in detail.**  
    Open the alert and review the entities, event data, and detection logic. Confirm whether the activity represents real malicious behaviour.  
      
    
- **Check the related logs.**  
    Examine the relevant log sources. Look for patterns or unusual actions that align with the alert.  
      
    
- **Correlate multiple alerts.**  
    Identify other alerts involving the same user, IP address, or device. Correlation often reveals a broader attack sequence or coordinated activity.  
      
    
- **Build context and a timeline.**  
    Combine timestamps, user actions, and affected assets to reconstruct the sequence of events. This helps determine if the attack is ongoing or has already been contained.  
      
    
- **Decide on the following action.**  
    If there are indicators of compromise, escalate to the incident response team. Investigate further if more evidence or correlation is needed. Close or suppress if the alert is a confirmed false positive, and update detection rules accordingly.  
      
    
- **Document findings and lessons learned.  
    **Keep a clear record of the analysis, decisions, and remediation steps. Proper documentation strengthens SOC processes and supports continuous improvement.


Docker escape attack
```
# Get a sh terminal for the uptime-checker container
docker exec -it uptime-checker sh
# If this is successful you have access to the main docker daemon
ls -la /var/run/docker.sock
# If you have access to the docker daemon from the container, you can run docker comands inside the first container
docker exec -it deployer bash
```