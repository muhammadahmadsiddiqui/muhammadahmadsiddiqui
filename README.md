```console
ahmad@salesforce:~$ whoami
Muhammad Ahmad Siddiqui: Salesforce Architect who still writes the Apex

ahmad@salesforce:~$ cat /etc/location
Rennes, France (open to relocation)

ahmad@salesforce:~$ uptime
3+ years in Salesforce consulting, load average: Apex, LWC, Flow
```

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/mahmadsiddiqui/)
[![Email](https://img.shields.io/badge/Email-C14438?style=flat-square&logo=gmail&logoColor=white)](mailto:asahmadsiddiqui@gmail.com)
[![Followers](https://img.shields.io/github/followers/muhammadahmadsiddiqui?label=Follow&style=flat-square&logo=github&color=24292f)](https://github.com/muhammadahmadsiddiqui)

### `$ cat Ahmad.cls`

```apex
public with sharing class Ahmad extends Architect {

    public static final Set<String> CERTIFICATIONS = new Set<String>{
        'Platform Developer I',
        'Agentforce Specialist'
    };

    public static final Map<String, List<String>> STACK = new Map<String, List<String>>{
        'build'     => new List<String>{ 'Apex', 'LWC', 'Flow', 'SOQL', 'Python', 'JavaScript' },
        'integrate' => new List<String>{ 'MuleSoft', 'Platform Events', 'REST', 'SOAP', 'Dynamics 365' },
        'secure'    => new List<String>{ 'Sharing Rules', 'Permission Sets', 'FLS', 'Okta SSO' },
        'ship'      => new List<String>{ 'Salesforce CLI', 'Git', 'Gearset', 'Copado' }
    };

    // Moved 500k+ records from one org to another, then switched the old org off
    public Integer recordsMigrated = 500000;

    public override Solution design(Problem p) {
        return p.canBeSolvedWithConfiguration() ? new Flow(p) : new Apex(p);
    }
}
```

### `$ git log --oneline --author=ahmad upstream/*`

| Status | Project | What it fixes |
|---|---|---|
| ✅ merged | [hardisgroupcom/sfdx-hardis#2673](https://github.com/hardisgroupcom/sfdx-hardis/pull/2673) | Items skipped when a `package.xml` repeats a metadata type |
| 🔄 in review | [jsforce/jsforce#1880](https://github.com/jsforce/jsforce/pull/1880) | `{ $gte, $lte }` on one field only applied the first operator |
| 🔄 in review | [jsforce/jsforce#1881](https://github.com/jsforce/jsforce/pull/1881) | `$not` with several conditions only applied the first one |
| 🔄 in review | [Flow-Scanner/lightning-flow-scanner#326](https://github.com/Flow-Scanner/lightning-flow-scanner/pull/326) | A null-check rule that crashed without telling anyone |

### `$ sf data query`

```sql
SELECT Studying, Published, Interests
FROM Human
WHERE Name = 'Ahmad'
```

| Studying | Published | Interests |
|---|---|---|
| Master's in Data Science, University of Rennes | IEEE 2023: COVID and pneumonia diagnosis from chest X-rays with CNNs | Bugs that fail silently |

```console
ahmad@salesforce:~$ sudo rm -rf /technical-debt
Permission denied: production org
```
