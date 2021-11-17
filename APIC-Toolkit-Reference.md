##  1.1	Login
`apic login -s <server> --realm <admin/default-idp-1> --username <username> --password <password>`

How to get the realm: `apic identity-providers:list -s <server> --scope admin|provider`

## 1.2	Reset Password
`apic me:change-password -s server CHANGE_PASSWORD.yaml`

Content of CHANGE_PASSWORD.yaml

current_password: OLD_PASSWORD
password: NEW_PASSWORD
