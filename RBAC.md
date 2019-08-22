Role-based access control (RBAC) is a method of regulating access to a computer or network resources based on the roles of individual users within an enterprise.

### Role and ClusterRole
- In the RBAC API, a role contains rules that represent a set of permissions. 
- Permissions are purely additive (there are no “deny” rules).
- A role can be defined within a namespace with a Role, or cluster-wide with a ClusterRole. ie. The Role is namespace-scoped and ClusterRole is cluster-scoped.

A Role can only be used to grant access to resources within a single namespace. Here’s an example Role in the “default” namespace that can be used to grant read access to pods:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""] # "" indicates the core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```
 It is an example Role in the “default” namespace that can be used to grant read access to pods.

The following ClusterRole can be used to grant read access to secrets in any particular namespace, or across all namespaces (depending on how it is bound):
```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  # "namespace" omitted since ClusterRoles are not namespaced
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
```
### RoleBinding and ClusterRoleBinding
- A role binding grants the permissions defined in a role to a user or set of users.
- It holds a list of subjects (users, groups, or service accounts), and a reference to the role being granted.
- Permissions can be granted within a namespace with a RoleBinding, or cluster-wide with a ClusterRoleBinding.

The following RoleBinding grants the “pod-reader” role to the user “jane” within the “default” namespace. 
```
apiVersion: rbac.authorization.k8s.io/v1
# This role binding allows "jane" to read pods in the "default" namespace.
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane # Name is case sensitive
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role #this must be Role or ClusterRole
  name: pod-reader # this must match the name of the Role or ClusterRole you wish to bind to
  apiGroup: rbac.authorization.k8s.io
```