---
params:
  - name: region
    required: true
    default: us10
---

Follow these steps to set up or select an SAP BTP Trial subaccount in region **{{param:region}}**:

1. Open the [SAP BTP Cockpit](https://cockpit.btp.cloud.sap) and choose :ui[Go To Your Trial Account]{type=button} (or register for a free trial if prompted).
2. If you are provisioning a new trial subaccount, select region `{{param:region}}` when prompted and choose :ui[Create]{type=button}.
3. Open your trial subaccount overview and confirm the Cloud Foundry environment is enabled.

> [!NOTE]
> Trial subaccounts periodically pause inactive runtimes. If an application is stopped when you return later, restart it from the subaccount's **Spaces** view or via `cf start`.
