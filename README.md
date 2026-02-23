# Kubernetes OIDC User Management with AWS EKS

## Overview of OIDC (Open ID Connect)

This guide explains:

- How AWS manages human user access for EKS
- How to manage users and groups
- How to configure OIDC in Kubernetes
- How RBAC integrates with OIDC groups

This document follows a production-oriented and enterprise-ready
approach.

---

# 1. Identity Management in AWS

In AWS EKS, authentication for humans is typically handled using:

- AWS IAM (default)
- AWS IAM Identity Center (recommended)
- External OIDC Identity Providers (Azure AD, Okta, Keycloak)

For modern enterprise setups, OIDC-based identity federation is
recommended.

---

# 2. Managing Users and Groups in AWS (IAM Identity Center)

AWS provides centralized identity management using IAM Identity Center
(formerly AWS SSO).

## Step 1 --- Create Users

1.  Open AWS Console
2.  Navigate to **IAM Identity Center**
3.  Go to **Users**
4.  Click **Create user**
5.  Fill in:
    - Username
    - Email
    - First/Last Name
6.  Save

---

## Step 2 --- Create Groups

1.  In IAM Identity Center
2.  Go to **Groups**
3.  Click **Create group**
4.  Example groups:
    - dev-team
    - qa-team
    - devops-team
    - auditors
5.  Add users to the group

Group membership is now managed centrally.

---

## Step 3 --- Assign AWS Account Access

1.  Go to **AWS Accounts**
2.  Select your account
3.  Click **Assign users or groups**
4.  Select group (e.g., dev-team)
5.  Attach permission set

Users can now authenticate to AWS.

---

# 3. Connecting AWS IAM to EKS

After authentication, connect to the cluster:

```bash
aws configure
aws eks update-kubeconfig --region <region> --name <cluster-name>
```

The user is now authenticated to EKS via IAM.

---

# 4. Modern EKS Access Management (Recommended)

AWS recommends using **EKS Access Entries** instead of manually editing
the `aws-auth` ConfigMap.

## Step 1 --- Create Access Entry

```bash
aws eks create-access-entry
  --cluster-name my-cluster
  --principal-arn arn:aws:iam::<account-id>:role/dev-team-role
```

## Step 2 --- Associate Access Policy

```bash
aws eks associate-access-policy
  --cluster-name my-cluster
  --principal-arn arn:aws:iam::<account-id>:role/dev-team-role
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy
  --access-scope type=namespace,namespace=dev
```

This maps IAM identity to Kubernetes access.

---

# 5. Using External OIDC Provider (Enterprise Setup)

Instead of IAM-only authentication, you can configure:

- Azure AD
- Okta
- Keycloak
- Any OIDC-compliant provider

In this model:

- Users log in via OIDC
- JWT token includes group claims
- Kubernetes reads group claim
- RBAC applies permissions

---

# 6. Configuring OIDC in Kubernetes (Self-Managed Cluster)

Configure API server with:

```bash
--oidc-issuer-url=https://your-idp.com
--oidc-client-id=kubernetes
--oidc-username-claim=email
--oidc-groups-claim=groups
```

Explanation:

- `oidc-issuer-url` → Identity provider URL
- `oidc-client-id` → Client ID registered in IdP
- `oidc-username-claim` → Field used as username
- `oidc-groups-claim` → Field used for RBAC group mapping

After configuration:

1.  User logs in
2.  JWT token is issued
3.  API server validates token
4.  Groups are extracted
5.  RBAC is enforced

---

# 7. Creating RBAC for OIDC Groups

## Example Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: dev-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```

## Example RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-reader-binding
  namespace: dev
subjects:
  - kind: Group
    name: dev-team
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: dev-reader
  apiGroup: rbac.authorization.k8s.io
```

If the user's JWT contains:

```json
"groups": ["dev-team"]
```

Access is granted.

---

# 8. End-to-End Flow

User  
↓  
OIDC Provider (IAM Identity Center / Azure AD / Okta)  
↓  
JWT Token (contains groups)  
↓  
Kubernetes API Server  
↓  
RBAC RoleBinding (matches group)  
↓  
Access Allowed / Denied

---

# 9. Best Practices

- Never bind roles to individual users
- Always bind roles to groups
- Manage users only in Identity Provider
- Use namespace-level access
- Apply least-privilege RBAC
- Enable auditing via CloudTrail

---

# 10. Architecture Summary

Authentication → OIDC / IAM  
Authorization → Kubernetes RBAC  
Identity lifecycle → Managed outside Kubernetes

Kubernetes should not manage users directly. It should enforce
permissions only.
