# Enable Guest User Support in Envision

---

## Prerequisites

Before you begin, ensure that:

- You have administrative access to **Microsoft Entra ID**
- You can manage **App Registrations** and API permissions
- You have access to:
  - Envision configuration files
  - Dataverse environment
  - Azure Storage account used as the Process Repository
  - AgileXRM Server installation
- Guest users have already been invited to your tenant

---

## 1. Configure Microsoft Entra ID

### 1.1 Configure the Envision App Registration

The Envision (Modeler) application must issue the **UPN claim** in both Access and ID tokens.

**Screenshot:**  
![Entra ID App Registration](media/enable-guest-users-envision/entra-app-registration.png)

1. Go to **Microsoft Entra ID**
2. Select **App registrations**
3. Open the **Envision (Modeler)** app
4. Navigate to **Token configuration**

**Screenshot:**  
![Token Configuration](media/enable-guest-users-envision/token-configuration.png)

#### Add Optional Claims

Add the following optional claims:

- **Access token**
  - `upn`
- **ID token**
  - `upn`

For both claims:
- Edit the claim
- Enable **Externally Authenticated**

> **Note**  
> Enabling *Externally Authenticated* ensures that UPN claims are issued for guest users.

---

### 1.2 Create a Client Secret

**Screenshot:**  
![Client Secret](media/enable-guest-users-envision/client-secret.png)

1. In the Envision App Registration, open **Certificates & secrets**
2. Create a new **Client Secret**
3. Copy the secret value and store it securely

> **Important**  
> The secret value is shown only once and will be required later in the Envision configuration.

---

### 1.3 Configure API Permissions

**Screenshot:**  
![API Permissions](media/enable-guest-users-envision/api-permissions.png)

Add the following API permission to the Envision app:

- **Agile Services App**
  - Delegated permission: `user_impersonation`

Grant consent if required.

---

## 2. Configure Envision

Update the **Envision.config** file with the following keys:

```xml
<add key="EnableGuestUserSupport" value="true" />
<add key="AzureEnvisionClientSecret" value="[Client Secret created earlier]" />
```

Restart the Envision application to apply the changes.

---

## 3. Configure Dataverse (Multi-Tenant App)

**Screenshot:**  
![Dataverse Users](media/enable-guest-users-envision/dataverse-modeler-users.png)

Add the guest user as a **Modeler** in Dataverse.

Use the external username format:

```
username_guestdomain#EXT#@hostdomain.onmicrosoft.com
```

You can obtain this value from the **Users** list in Dataverse once the guest user has been invited.

> **Tip**  
> Ensure the user is assigned the correct security role before testing access.

---

## 4. Configure the Process Repository (Azure Storage)

**Screenshot:**  
![ModelRepository Table](media/enable-guest-users-envision/modelrepository-table.png)

To grant guest users access to the Process Repository:

1. Add the guest user to the **ModelRepository** table
2. This entry allows Envision to generate a **Shared Access Signature (SAS)** for the corresponding Blob Storage container

Before inserting the user into the table, replace all `#` characters with `_`:

```
username_domain_EXT_hostdomain
```

> **Warning**  
> If the username format is incorrect, SAS generation will fail and the user will not be able to access stored models.

---

## 5. Configure AgileXRM Server


To allow Envision to impersonate users:

1. Open the following file on the AgileXRM Server:

```
C:\Program Files\AgilePoint\AgilePointServerInstance\bin\AppImpersonationEntry.xml
```

2. Add the Envision App ID as a valid impersonation entry:

```xml
<Application>
    <Name>[Envision App ID]</Name>
    <Impersonator></Impersonator>
</Application>
```

3. Save the file
4. Restart AgileXRM Server services if required

---

## Validation

After completing the configuration:

- Guest users can sign in to Envision
- Guest users can be assigned as Modelers
- Process models stored in Azure Blob Storage are accessible
- No impersonation or authorization errors are logged in AgileXRM Server

---

## Troubleshooting

| Issue | Possible Cause |
|------|---------------|
| Guest user cannot sign in | UPN claim not configured or *Externally Authenticated* not enabled |
| Access denied to repository | User not added to ModelRepository table |
| SAS generation fails | Username format not normalized (`#` → `_`) |
| Impersonation errors | Envision App ID missing in AppImpersonationEntry.xml |

---
