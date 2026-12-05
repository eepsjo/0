## 🛡️ False-Positive Rules

| | SET | Reason | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `+.dataflow.biliapi.com` | `R` | A PCDN domain of bilibili. Blocking it breaks the "Cache Video" feature in the mobile client. | ❌ Not handled | The mobile client will use other domains after some tries. |