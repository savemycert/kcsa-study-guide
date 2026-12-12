# KCSA Sample Questions with Answers

20 worked practice questions for the **Kubernetes and Cloud Native Security Associate (KCSA)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [KCSA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide) on SaveMyCert.

## Question 1

*Overview of Cloud Native Security*

**A team sets network ACLs outside the cluster, in front of the Kubernetes API endpoint, so that only the administrators' IP ranges can reach it. In the 4Cs model, which layer does this control belong to?** Choose one.

- **a.** The Cluster layer
- **b.** The Container layer
- **c.** The Cloud layer
- **d.** The Code layer

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Cluster-layer controls are configured inside Kubernetes (RBAC, admission, NetworkPolicy). A network ACL set outside the cluster, in front of the endpoint, is configured in the infrastructure.
- **b** ❌ The Container layer covers images and the runtime settings of containers, not network reachability of the control plane.
- **c** ✅ The Kubernetes 4Cs guidance lists network access to the API server under infrastructure (Cloud layer) security: provider network ACLs limit who can even reach the endpoint.
- **d** ❌ The Code layer covers the application's own code and its endpoints, not the cluster's API endpoint.

**The concept.** The 4Cs are Cloud (or corporate data centre / co-location), Cluster, Container and Code; the Cloud layer is the infrastructure the cluster runs on.

**Why this is correct.** The control is a network rule set in the infrastructure the cluster runs on, outside Kubernetes, so it sits in the outermost layer, Cloud. The Kubernetes guidance on infrastructure security names 'network access to the API server' as a Cloud-layer item: the control plane should not be publicly reachable and should be limited by network ACLs to the addresses that administer it. It is tempting to call it Cluster because it protects the API server, but Cluster-layer controls are the ones configured through Kubernetes itself.

**How to reason it out**

1. Ask where the control is configured: in the provider's infrastructure or inside Kubernetes.
2. A network ACL set outside the cluster is infrastructure, so it is a Cloud-layer control.
3. Reserve Cluster for Kubernetes-native settings such as RBAC and NetworkPolicy.

> **Exam tip:** Configured in the infrastructure outside Kubernetes = Cloud layer, even when it protects a Kubernetes component.

</details>

📖 Learn this topic: [KCSA: The 4Cs of Cloud Native Security, Infrastructure Security and Security Controls](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-4cs-of-cloud-native-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 2

*Overview of Cloud Native Security*

**A platform team writes RBAC roles that limit each developer group to its own namespaces and adds NetworkPolicies between namespaces. In the 4Cs model, which layer are they securing?** Choose one.

- **a.** The Cloud layer
- **b.** The Cluster layer
- **c.** The Container layer
- **d.** The Code layer

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Cloud-layer controls are set in the provider or data-centre infrastructure, such as account permissions and network ACLs, not Kubernetes objects.
- **b** ✅ RBAC and NetworkPolicy are Kubernetes API objects that configure the cluster itself, which is the Cluster layer.
- **c** ❌ Container-layer controls concern images and how individual containers run, such as non-root users and image scanning.
- **d** ❌ Code-layer controls live in the application code and its dependencies, not in Kubernetes authorization or traffic rules.

**The concept.** The Cluster layer covers the Kubernetes components and the cluster's own configuration: authorization, admission, network policy, Secrets and so on.

**Why this is correct.** RBAC roles and NetworkPolicies are configured through the Kubernetes API and govern who may act in the cluster and which Pods may talk to each other. That makes them Cluster-layer controls. Network ACLs in the provider would be Cloud; image and runtime settings would be Container; the application's input validation or dependency hygiene would be Code.

**How to reason it out**

1. Identify the objects: Role/RoleBinding and NetworkPolicy.
2. Both are Kubernetes resources that configure the cluster.
3. Map Kubernetes-native configuration to the Cluster layer.

> **Exam tip:** Kubernetes objects such as RBAC and NetworkPolicy secure the Cluster layer.

</details>

📖 Learn this topic: [KCSA: The 4Cs of Cloud Native Security, Infrastructure Security and Security Controls](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-4cs-of-cloud-native-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 3

*Overview of Cloud Native Security*

**A security architect warns that one unpatched kernel flaw on a Kubernetes worker node puts every Pod on that node at risk, even though each Pod runs in its own container. What property of standard Linux containers explains this?** Choose one.

- **a.** All containers on the node share the host's kernel
- **b.** All containers on the node share one network namespace
- **c.** All containers on the node share one root filesystem
- **d.** All containers on the node share one cgroup memory limit

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Standard containers (runc) are processes on the host; every system call goes to the one host kernel, so a kernel exploit from one container affects them all.
- **b** ❌ Each Pod gets its own network namespace unless it sets hostNetwork; the shared component that makes a kernel flaw node-wide is the kernel itself.
- **c** ❌ Mount namespaces give each container its own root filesystem from its image layers; that is not the shared element here.
- **d** ❌ Each container gets its own cgroup with its own limits; cgroups control resources, not the kernel attack surface.

**The concept.** Containers are isolated processes that share the host kernel.

**Why this is correct.** Linux containers are built from kernel features (namespaces, cgroups, seccomp) applied to ordinary host processes. They all make system calls to the same host kernel, so a kernel vulnerability exploited from one container can give access to the node and every other container on it. Network namespaces, filesystems and cgroups are per container or per Pod, so they are not what makes the flaw node-wide.

**How to reason it out**

1. Ask what a standard container does not get its own copy of.
2. Namespaces and cgroups are created per container or Pod.
3. The kernel is the single shared component, so its flaws cross container boundaries.

> **Exam tip:** Containers share the host kernel; a kernel exploit is a node-wide exploit.

</details>

📖 Learn this topic: [KCSA Isolation, Image Security and Application Code Security](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-isolation-image-and-application-code-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 4

*Kubernetes Cluster Component Security*

**A developer runs kubectl apply to create a Deployment. In which order does the kube-apiserver process the request before the object is stored in etcd?** Choose one.

- **a.** Admission control, then authentication, then authorization
- **b.** Authentication, then admission control, then authorization
- **c.** Authentication, then authorization, then admission control
- **d.** Authorization, then authentication, then admission control

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Admission is the last gate before storage, not the first; an unauthenticated request never reaches it.
- **b** ❌ Admission controllers run only on requests that are already authorized; authorization comes first.
- **c** ✅ The API server first establishes who the caller is, then checks whether that identity may perform the action, then runs admission controllers before persisting the object.
- **d** ❌ Authorization needs an identity to evaluate, so it cannot run before authentication has produced one.

**The concept.** Every API request passes authentication, authorization and admission control, in that order, before the object is persisted to etcd.

**Why this is correct.** The API server cannot decide permissions without knowing the caller, so authentication comes first and authorization second. Admission controllers (mutating, then validating) only see requests that already passed both, which is why they can inspect and change the object itself. The near-twins simply swap two of the stages.

**How to reason it out**

1. Ask what each stage needs as input: authorization needs an identity.
2. Recall that admission works on the object of an already-permitted request.
3. Pick the order authentication → authorization → admission → etcd.

> **Exam tip:** Who are you, are you allowed, is this object acceptable - then it is written to etcd.

</details>

📖 Learn this topic: [KCSA Control Plane Security: API Server, Controller Manager, Scheduler and etcd](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-control-plane-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 5

*Kubernetes Cluster Component Security*

**A service account can create Pods in its namespace: kubectl auth can-i create pods, run as that service account in that namespace, returns yes. Its request to create a Pod with privileged: true is still rejected with a Forbidden error. Which stage of the API request flow rejected it?** Choose one.

- **a.** The authentication stage, because the service account token was not trusted
- **b.** The admission control stage, because a controller validated the Pod spec
- **c.** The authorization stage, because the Role does not cover privileged Pods
- **d.** The authorization stage, because another authorizer in the chain denied it

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A token the API server could not verify would fail with an Unauthorized (401) error before any Pod spec was examined.
- **b** ✅ Admission controllers see the object in an authorized request and can reject it on its content, such as a privileged security context.
- **c** ❌ RBAC decides on verbs and resources such as create on pods; it does not look inside the Pod spec, and can-i has already confirmed that create on pods is allowed.
- **d** ❌ kubectl auth can-i sends a SelfSubjectAccessReview through the whole authorizer chain, so a yes means authorization as a whole allows create on pods.

**The concept.** Authorization decides whether an identity may perform a verb on a resource; admission control decides whether the specific object is acceptable.

**Why this is correct.** kubectl auth can-i asks the authorizers, so a yes rules out authorization: it passes through the whole chain, and authorization never inspects the Pod spec anyway. The request was authenticated too, or can-i for this identity would be meaningless and the error would be Unauthorized (401). What remains is admission control, which sees the actual object and can reject it for its content, such as a privileged security context (for example the PodSecurity admission controller).

**How to reason it out**

1. Note that can-i confirms the authorizer chain allows create on pods.
2. Recall that authorization decides on verb and resource, never on the object's fields.
3. Recall that admission control sees the object and can reject it on its content.
4. Conclude that admission rejected the privileged Pod.

> **Exam tip:** RBAC answers 'may this identity create Pods?'; admission answers 'is this particular Pod acceptable?'.

</details>

📖 Learn this topic: [KCSA Control Plane Security: API Server, Controller Manager, Scheduler and etcd](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-control-plane-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 6

*Kubernetes Cluster Component Security*

**A security review finds that a node's kubelet answers requests on its HTTPS API port that carry no client certificate and no bearer token. Which KubeletConfiguration setting makes it reply 401 Unauthorized to such requests?** Choose one.

- **a.** authentication.webhook.enabled: true
- **b.** authentication.x509.clientCAFile: ca.crt
- **c.** authentication.anonymous.enabled: false
- **d.** authorization.mode: Webhook

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Webhook authentication lets the kubelet validate bearer tokens with the API server; requests with no token at all are still treated as anonymous.
- **b** ❌ A client CA lets the kubelet verify client certificates; callers that send no certificate still fall through to anonymous.
- **c** ✅ Disabling anonymous authentication makes the kubelet reject requests that no configured authenticator accepts, with 401 Unauthorized.
- **d** ❌ Webhook changes how authenticated requests are authorized; a request without credentials is still authenticated as anonymous first.

**The concept.** The kubelet treats any request that no authenticator rejects as anonymous (system:anonymous, group system:unauthenticated) unless anonymous authentication is turned off.

**Why this is correct.** With anonymous authentication on, a request without a certificate or token is not refused: it becomes the user system:anonymous and goes on to authorization. Starting the kubelet with --anonymous-auth=false (authentication.anonymous.enabled: false in a KubeletConfiguration file) makes it answer 401 instead. Webhook token authentication and a client CA file add ways to authenticate callers who do present credentials, but neither refuses callers who present none, and Webhook authorization runs only after authentication.

**How to reason it out**

1. Separate authentication (who is calling) from authorization (what they may do).
2. A request with no credentials fails or passes at the authentication stage.
3. The setting that refuses unauthenticated callers is the anonymous-auth one.

> **Exam tip:** Unauthenticated kubelet requests become system:anonymous until --anonymous-auth=false turns them into 401s.

</details>

📖 Learn this topic: [KCSA Node Security: Kubelet, Container Runtime, kube-proxy and Pods](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubelet-container-runtime-pod-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 7

*Kubernetes Cluster Component Security*

**A new cluster has a CNI plugin installed and no NetworkPolicy objects. A Pod in the dev namespace opens a connection to a Pod in the prod namespace that runs on a different node. What happens by default?** Choose one.

- **a.** The connection fails, because namespaces isolate Pod traffic by default
- **b.** The connection succeeds if both Pods share one service account
- **c.** The connection fails, because Pod IPs are not routable between nodes
- **d.** The connection succeeds, because Pods can reach other Pods' IPs directly

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Namespaces scope names, RBAC and quotas. They do not create a network boundary on their own.
- **b** ❌ Service accounts identify Pods to the API server; they play no part in Pod-to-Pod packet forwarding.
- **c** ❌ The network model requires Pod IPs to be reachable from every node, so cross-node Pod traffic works.
- **d** ✅ The Kubernetes network model gives every Pod a routable IP and lets Pods on any node talk to each other without NAT; nothing blocks traffic until a policy does.

**The concept.** The Kubernetes network model is flat: every Pod gets its own IP and can reach every other Pod, on any node and in any namespace, without NAT.

**Why this is correct.** Kubernetes requires the CNI plugin to give each Pod an IP that every other Pod and node can reach directly. The default is therefore allow-all. Namespaces are an organisational and RBAC boundary, not a network one, and service accounts are API identities. Isolation starts only when network policies are applied and enforced by the CNI plugin.

**How to reason it out**

1. Recall the network model's rule: Pods reach Pods without NAT.
2. Note that no NetworkPolicy exists, so nothing restricts traffic.
3. Remember that namespaces do not filter packets.
4. Conclude the connection succeeds.

> **Exam tip:** Out of the box the Pod network is flat and allow-all; namespaces are not firewalls.

</details>

📖 Learn this topic: [KCSA Container Networking, Client Security and Storage Security](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-networking-client-storage-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 8

*Kubernetes Security Fundamentals*

**Which description matches the Baseline profile of the Kubernetes Pod Security Standards?** Choose one.

- **a.** An unrestricted policy that permits known privilege escalations for trusted workloads
- **b.** A heavily restricted policy that applies current Pod hardening practice at some compatibility cost
- **c.** A minimally restrictive policy that blocks known privilege escalations but admits default Pods
- **d.** A policy that rewrites incoming Pod specs to add safe default values before admitting them

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ That is the Privileged profile, which is defined by an absence of restrictions and is meant for system and infrastructure workloads run by trusted users.
- **b** ❌ That is the Restricted profile, aimed at security-critical applications and lower-trust users; it adds controls such as running as non-root on top of Baseline.
- **c** ✅ Baseline is aimed at ease of adoption: it blocks known privilege escalations such as privileged containers or host namespaces, while a minimally specified Pod still passes.
- **d** ❌ The standards only describe which values are acceptable; defaulting Pod fields was a feature of the removed PodSecurityPolicy, and Pod Security Admission does not mutate Pods.

**The concept.** The Pod Security Standards define three cumulative profiles: Privileged, Baseline and Restricted.

**Why this is correct.** Baseline sits in the middle: it prevents known privilege escalations yet still admits the default, minimally specified Pod, which makes it easy to adopt for common workloads. Privileged is the open end of the range and Restricted the hardened end. None of the profiles changes a Pod; they only define which settings are allowed.

**How to reason it out**

1. Recall the three profiles in order from most open to most restrictive.
2. Match 'blocks known escalations but admits default Pods' to the middle profile.
3. Discard the mutating option: the standards only validate.

> **Exam tip:** Privileged = no limits, Baseline = no known escalations, Restricted = hardening best practice.

</details>

📖 Learn this topic: [KCSA Pod Security Standards and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-pod-security-standards-admission/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 9

*Kubernetes Security Fundamentals*

**A platform team runs node agents managed by trusted administrators that need host networking and privileged containers in namespace node-agents, and security-critical customer applications in namespace payments. Which profile assignment matches the intended audience of each profile?** Choose one.

- **a.** node-agents: Privileged; payments: Restricted
- **b.** node-agents: Privileged; payments: Baseline
- **c.** node-agents: Baseline; payments: Baseline
- **d.** node-agents: Baseline; payments: Restricted

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Privileged is intended for system and infrastructure workloads run by trusted users, and Restricted for security-critical applications.
- **b** ❌ Baseline targets developers of non-critical applications; security-critical workloads are the stated audience of Restricted.
- **c** ❌ Baseline would block the node agents and under-protect the security-critical payments workloads.
- **d** ❌ Baseline disallows host networking and privileged containers, so the node agents would be rejected.

**The concept.** Each Pod Security Standards profile has a stated audience: Privileged for trusted infrastructure, Baseline for common non-critical applications, Restricted for security-critical or lower-trust workloads.

**Why this is correct.** The node agents need host networking and privileged containers, which only Privileged allows, and they are run by trusted administrators, which is exactly its audience. The payments applications are security-critical, the audience Kubernetes names for Restricted. Baseline is a near-miss for both: too strict for the agents, not strict enough for payments.

**How to reason it out**

1. List what each workload needs or is: host access for the agents, security-critical for payments.
2. Recall that Baseline forbids host namespaces and privileged containers.
3. Assign Privileged to the agents and Restricted to payments.

> **Exam tip:** Give infrastructure that truly needs host access its own Privileged namespace; hold sensitive apps to Restricted.

</details>

📖 Learn this topic: [KCSA Pod Security Standards and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-pod-security-standards-admission/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 10

*Kubernetes Security Fundamentals*

**A new engineer needs her own login on a self-managed Kubernetes cluster. A colleague suggests running kubectl create user to add her. Why does this approach not work?** Choose one.

- **a.** User objects can be created by the cluster-admin ClusterRole when it is bound through a ClusterRoleBinding
- **b.** There is no User resource in the API; people are known by certificates, tokens or an OIDC provider
- **c.** User objects are created in the kube-system namespace, so the command needs a namespace flag
- **d.** Users are added the first time a person runs kubectl with an empty kubeconfig file

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ There is no User resource for any role to create. RBAC can refer to a user name in a binding, but the user itself is never an API object.
- **b** ✅ Kubernetes does not store normal user accounts. A user exists only as a name presented by an authenticator, such as a client certificate CN or an OIDC claim.
- **c** ❌ No namespace holds user objects, because the resource does not exist. ServiceAccounts are namespaced, but they are for workloads, not people.
- **d** ❌ An empty kubeconfig carries no credential, so the request is anonymous or rejected. Kubernetes never creates an identity from a first login.

**The concept.** Kubernetes distinguishes service accounts, which are API objects, from normal users, which are managed outside the cluster.

**Why this is correct.** The API server has no User resource. People are identified by whatever an authenticator returns: the CN of a client certificate signed by the cluster CA, a token, or claims from an OpenID Connect provider. RBAC bindings can name that user, but nothing is created for the user in the API.

**How to reason it out**

1. Recall which identities are API objects: only ServiceAccounts.
2. Note that a person needs a credential that an authenticator accepts.
3. Reject every option that assumes a User resource exists.

> **Exam tip:** People are not objects in Kubernetes: give them a credential, then bind their name with RBAC.

</details>

📖 Learn this topic: [KCSA Authentication, Secrets and Audit Logging](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-authentication-secrets-audit-logging/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 11

*Kubernetes Security Fundamentals*

**In namespace shop, the only NetworkPolicy selects Pods labelled app=db and allows ingress from Pods labelled app=web. What ingress traffic can reach a Pod labelled app=cart in the same namespace?** Choose one.

- **a.** Ingress from shop Pods, because the cart Pod is selected by namespace
- **b.** No ingress, because the namespace's policy also selects the cart Pod
- **c.** Ingress from web Pods, because the policy's selection covers the cart Pod
- **d.** Ingress from any Pod or address, because no policy selects the cart Pod

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ NetworkPolicy selects Pods by podSelector, and there is no implicit same-namespace rule. Cart is unselected, so traffic from any namespace can reach it.
- **b** ❌ Only an empty podSelector selects every Pod in a namespace. This policy selects app=db alone.
- **c** ❌ The allow rule applies to the Pods the policy selects (app=db). It does not spread to the cart Pod or other Pods in the namespace.
- **d** ✅ A Pod is isolated for ingress only when a policy selects it. The policy's podSelector matches app=db, so the cart Pod stays non-isolated and accepts every connection.

**The concept.** A NetworkPolicy isolates only the Pods its podSelector selects.

**Why this is correct.** By default every Pod is non-isolated and accepts all connections. A Pod becomes isolated for ingress only when some NetworkPolicy both selects it and has Ingress in its policyTypes. Here the only policy selects app=db, so the cart Pod is untouched and accepts traffic from anywhere. To restrict it, a policy must select it too, for example a default-deny policy with an empty podSelector.

**How to reason it out**

1. Find which Pods the policy's podSelector matches: app=db.
2. Check whether any policy selects the cart Pod: none does.
3. Conclude that an unselected Pod stays non-isolated and allows all ingress.

> **Exam tip:** No policy selects the Pod? Then nothing restricts it.

</details>

📖 Learn this topic: [KCSA Isolation, Segmentation and Kubernetes Network Policy](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-network-policy-isolation-segmentation/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 12

*Kubernetes Threat Model*

**In threat modeling a Kubernetes cluster, what is a trust boundary?** Choose one.

- **a.** A namespace that separates one team's workloads from another team's workloads
- **b.** A point where requests or data pass between less and more privileged components
- **c.** A network segment that the cluster's control plane components alone can reach
- **d.** A set of RBAC rules that limits which verbs a user can run against a resource type

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A namespace is a scope for names and policies; by itself it does not isolate traffic or nodes, so it is not the definition of a trust boundary.
- **b** ✅ A trust boundary is where privilege changes along a flow, such as an external client reaching the API server or a container calling into its node; these are the places controls must check what crosses.
- **c** ❌ A control-plane-only network is one way to protect a boundary, not what a trust boundary is.
- **d** ❌ RBAC is a control applied at a boundary (the API server), not the boundary itself.

**The concept.** A trust boundary marks where trust changes along a data flow.

**Why this is correct.** Threat models draw trust boundaries wherever data or execution moves between components that trust each other differently: the internet and the API server, the control plane and the nodes, a container and the host kernel, one workload and another. Namespaces, private networks and RBAC are controls that defend those boundaries; they are not the definition.

**How to reason it out**

1. Ask what the term describes, not which control enforces it.
2. Recall that boundaries sit where privilege levels differ along a data flow.
3. Discard options that name a specific control or scope.

> **Exam tip:** Trust boundary = where trust changes; controls sit on it.

</details>

📖 Learn this topic: [KCSA Kubernetes Trust Boundaries, Persistence and Denial of Service](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-trust-boundaries-persistence-dos/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 13

*Kubernetes Threat Model*

**A security review maps the path of a kubectl request that creates a Pod. Which crossing is a trust boundary that the cluster itself must defend with authentication, authorization and admission checks?** Choose one.

- **a.** The kubelet pulling the Pod's container image from a registry
- **b.** The scheduler reading the new Pod's details from the API server
- **c.** The API server writing the accepted Pod object into etcd storage
- **d.** The client's create call arriving at the API server

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Image pulls cross a boundary to the registry, but the cluster defends that with image policy and pull credentials, not the API request chain.
- **b** ❌ The scheduler is a trusted control plane component; its reads are authenticated, but the main untrusted-to-trusted crossing is the client's request.
- **c** ❌ By this point the request is already accepted; the API server to etcd hop is a trusted internal link protected with TLS and network isolation.
- **d** ✅ The client is outside the control plane's trust, so the API server authenticates the caller, authorizes the verb and runs admission before anything is stored.

**The concept.** The API server is the gate where external requests enter the trusted control plane.

**Why this is correct.** Every request from a user or workload is untrusted until the API server has authenticated it, authorized it and passed it through admission control. Later hops (API server to etcd, scheduler watching the API server) are internal flows between components that already trust each other and are protected with TLS. Image pulls cross a different boundary defended by registry credentials and image policy.

**How to reason it out**

1. Trace the request: client, API server, etcd, scheduler, kubelet.
2. Find where an untrusted caller first meets a trusted component.
3. Match it to the authentication, authorization and admission chain.

> **Exam tip:** Client to API server is the front door: authenticate, authorize, admit.

</details>

📖 Learn this topic: [KCSA Kubernetes Trust Boundaries, Persistence and Denial of Service](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-trust-boundaries-persistence-dos/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 14

*Kubernetes Threat Model*

**An attacker gains code execution in an application container that was started with privileged: true. Why does the threat model treat this as equivalent to having root on the worker node?** Choose one.

- **a.** It stays within its Linux namespaces and views the host node's devices through that confinement
- **b.** It keeps reading its own Pod's mounted Secrets and config files, gaining little extra on the node
- **c.** It is granted larger CPU and memory reservations, yet its reach into the host node is unchanged here
- **d.** It reaches the node's devices and kernel capabilities, touching the host disk and neighbours

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Privileged mode drops much of that confinement, which is exactly why it is dangerous.
- **b** ❌ This describes an ordinary unprivileged container; privileged mode specifically removes those confinements.
- **c** ❌ Privileged mode is about kernel access and capabilities, not resource reservations; it does not change requests or limits.
- **d** ✅ A privileged container runs with all capabilities and access to host devices, so an attacker inside it can mount host disks, load kernel modules and affect every other workload on the node.

**The concept.** A privileged container is a container with the node's power.

**Why this is correct.** privileged: true gives the container all Linux capabilities and access to host devices, bypassing most of the isolation that normally separates a container from its node. From there an attacker can mount the host filesystem, read other containers' data and credentials, and run code as root on the node.

**How to reason it out**

1. Recall that container isolation rests on namespaces, cgroups and dropped capabilities.
2. Note that privileged mode restores full capabilities and host-device access.
3. Conclude the attacker effectively controls the node, not just the Pod.

> **Exam tip:** A privileged container is a node breakout waiting to happen.

</details>

📖 Learn this topic: [KCSA Compromised Containers, Network Attacks and Privilege Escalation](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-threat-model-compromised-containers/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 15

*Kubernetes Threat Model*

**In a standard Kubernetes architecture, which component reads and writes the cluster state stored in etcd directly?** Choose one.

- **a.** The kube-apiserver, on behalf of the other components
- **b.** The kube-controller-manager, for the objects it reconciles
- **c.** The kubelet on each node, for the Pods it runs
- **d.** The kube-scheduler, for the Pods it binds to nodes

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The API server is the only component that talks to etcd; controllers, the scheduler, kubelets and clients all go through it.
- **b** ❌ Controllers watch and update objects through the API server rather than reading etcd themselves.
- **c** ❌ The kubelet talks to the API server, never to etcd; this keeps node credentials away from the cluster's datastore.
- **d** ❌ The scheduler watches unscheduled Pods and writes bindings through the API server, not into etcd.

**The concept.** The API server is the hub of every data flow in the cluster.

**Why this is correct.** Kubernetes funnels all reads and writes through the kube-apiserver, which is the only client of etcd. That makes the API server the single place where authentication, authorization, admission and audit logging apply, and it is why direct access to etcd is so dangerous: it bypasses all of those checks.

**How to reason it out**

1. Recall the hub-and-spoke design of the control plane.
2. Note which component the kubelet, scheduler and controllers each call.
3. Identify the only etcd client.

> **Exam tip:** Only the API server talks to etcd; everything else talks to the API server.

</details>

📖 Learn this topic: [KCSA Kubernetes Trust Boundaries, Persistence and Denial of Service](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-trust-boundaries-persistence-dos/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 16

*Platform Security*

**A vendor ships each container image with a software bill of materials (SBOM). What information does the SBOM give the customer?** Choose one.

- **a.** An inventory of the packages, libraries and versions inside the image
- **b.** A list of the known vulnerabilities that were found in the image at release
- **c.** A record of which build system, source commit and steps produced the image
- **d.** A cryptographic signature that proves who published the image and its digest

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An SBOM is a machine-readable list of the components (and their versions and suppliers) that make up the software, so users can see what they are running.
- **b** ❌ A vulnerability report is the output of a scanner at one point in time; an SBOM lists components, which can later be matched against new CVEs.
- **c** ❌ That describes build provenance (for example a SLSA provenance attestation), not a bill of materials.
- **d** ❌ Proving publisher and integrity is the job of an image signature, such as one made with Sigstore cosign.

**The concept.** An SBOM is an ingredient list for software.

**Why this is correct.** A software bill of materials lists the components of an artifact: operating-system packages, language libraries, their versions and often their suppliers and licences. It does not say how the artifact was built (provenance), whether it is vulnerable right now (a scan result) or who published it (a signature), although an SBOM can itself be signed and attached as an attestation.

**How to reason it out**

1. Ask what kind of record an SBOM is: an inventory.
2. Separate it from provenance (how it was built) and signatures (who published it).
3. Note that vulnerability status changes over time while the inventory does not.

> **Exam tip:** SBOM = what is inside; provenance = how it was built; signature = who published it.

</details>

📖 Learn this topic: [KCSA Supply Chain Security, Image Registries and Admission Control](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-supply-chain-image-registry-admission-control/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 17

*Platform Security*

**A new critical CVE is published for a widely used compression library. The security team must quickly list which of the 400 images in its registry include that library, without pulling and unpacking every image. Which practice makes this possible?** Choose one.

- **a.** Recording a SLSA provenance attestation for each image and storing it with the image
- **b.** Scanning each image at build time and keeping the scan result from that day
- **c.** Generating an SBOM for each image at build time and storing it with the image
- **d.** Signing each image at build time with cosign and storing the signature in the registry

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Provenance records the builder, source and build steps, not the full set of packages in the image.
- **b** ❌ An old scan predates the new CVE, so it cannot report it; the team would still have to rescan every image.
- **c** ✅ Stored SBOMs can be searched for the library name and version, so affected images are found in minutes without touching the images themselves.
- **d** ❌ A signature proves who built the image and that it is unchanged; it carries no list of the libraries inside.

**The concept.** SBOMs turn 'are we affected?' into a search.

**Why this is correct.** Because an SBOM records every component and version, a team that generated one per image can respond to a new disclosure by querying the SBOMs. A signature and a provenance attestation answer different questions (who and how), and a scan result from build day was produced before the CVE existed, so it cannot list it.

**How to reason it out**

1. Identify the need: find which images contain a named component.
2. Pick the record that lists components: the SBOM.
3. Reject records about identity or build origin.
4. Reject point-in-time scan results that predate the CVE.

> **Exam tip:** Keep an SBOM per image so a new CVE becomes a query, not a rescan.

</details>

📖 Learn this topic: [KCSA Supply Chain Security, Image Registries and Admission Control](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-supply-chain-image-registry-admission-control/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 18

*Platform Security*

**An attacker's Pod is deleted during incident response. The next day the team needs that Pod's container output, but the cluster has no logging add-ons. What can they still retrieve?** Choose one.

- **a.** The full output, by running kubectl logs with the --previous flag on the Pod
- **b.** Nothing, since the node removes a Pod's container logs with the Pod
- **c.** The full output, because the API server copies container logs into etcd
- **d.** The last error lines, which the kubelet saves as events attached to the Pod

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ --previous shows the last terminated container of a Pod that still exists; it cannot reach a Pod that has been deleted.
- **b** ✅ The kubelet and runtime keep container logs on the node only for Pods that exist; once the Pod is deleted its log files go too, and Kubernetes has no built-in log store.
- **c** ❌ etcd holds object state, not container logs; logs stay on the node where the container ran.
- **d** ❌ Events record scheduling and lifecycle happenings, not container output, and they also expire after a short time.

**The concept.** Kubernetes has no native storage for log data.

**Why this is correct.** Container stdout and stderr are written to files on the node and are tied to the Pod's lifecycle. When a Pod is deleted, its logs are removed, so evidence survives only if a cluster-level logging solution (for example a node agent DaemonSet) has already shipped it to a separate backend. --previous helps only for a restarted container of a Pod that still exists.

**How to reason it out**

1. Ask where container logs physically live: on the node, next to the Pod.
2. Recall that deleting the Pod removes its log files.
3. Note that neither etcd nor events store container output.
4. Conclude that only a log backend outside the Pod's lifecycle would have kept it.

> **Exam tip:** No log shipping, no evidence: Pod logs die with the Pod.

</details>

📖 Learn this topic: [KCSA Observability, Service Mesh, PKI and Secure Connectivity](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-observability-service-mesh-pki-connectivity/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 19

*Compliance and Security Frameworks*

**During a threat modeling session, a team notes that a user could delete a Deployment and later deny doing it, because nothing records who sent each API request. Which STRIDE category is this?** Choose one.

- **a.** Tampering
- **b.** Spoofing
- **c.** Information disclosure
- **d.** Repudiation

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Tampering is unauthorised modification of data or code; here the deletion is allowed, and the problem is proving afterwards who did it.
- **b** ❌ Spoofing is pretending to be another identity; the user in this scenario acts as themselves and only denies it later.
- **c** ❌ Information disclosure is exposing data to someone not allowed to see it; nothing is exposed in this scenario.
- **d** ✅ Repudiation is a user denying an action because no trustworthy record ties the action to them; API server audit logging is the usual Kubernetes mitigation.

**The concept.** STRIDE maps each threat to the security property it attacks.

**Why this is correct.** Repudiation threats exist when an actor can deny an action and the system has no reliable evidence of who did what. In Kubernetes the countermeasure is an API server audit policy that records the user, verb and resource of each request and ships the log off the control plane. Tampering would be changing data without authority, and spoofing would be acting under someone else's identity.

**How to reason it out**

1. Find the missing capability: proving who performed an action.
2. Recall that denying an action without evidence is repudiation.
3. Match the mitigation: audit logging of API requests.

> **Exam tip:** Can't prove who did it? That is repudiation; audit logs fix it.

</details>

📖 Learn this topic: [KCSA Compliance Frameworks, Threat Modeling and Supply Chain Compliance](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-compliance-threat-modeling-supply-chain-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

## Question 20

*Compliance and Security Frameworks*

**A threat model lists this entry: an attacker on the network between kubectl and the API server alters a ConfigMap update while it is being sent. Which security property does this threaten, and which control addresses it?** Choose one.

- **a.** Integrity, addressed by TLS on every connection to the API server
- **b.** Non-repudiation, addressed by a RequestResponse audit policy
- **c.** Authorization, addressed by an RBAC Role that limits ConfigMap updates
- **d.** Confidentiality, addressed by encrypting Secrets at rest in etcd

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Changing data in transit is tampering, a threat to integrity; TLS detects any change to the bytes on the wire and authenticates the server.
- **b** ❌ An audit log records what arrived at the API server; it would faithfully record the altered request rather than prevent the change.
- **c** ❌ RBAC decides whether the authenticated user may update ConfigMaps; the attacker here alters a request that the user is already allowed to send.
- **d** ❌ Encryption at rest protects stored data on disk; it does nothing for a request being changed on the network, and the data is a ConfigMap anyway.

**The concept.** Tampering in transit is an integrity threat; transport encryption with authentication is its control.

**Why this is correct.** STRIDE's Tampering category maps to integrity. A man-in-the-middle change to a request is stopped by TLS, which encrypts the connection and detects modification, and kubectl verifies the API server certificate against the cluster CA. RBAC and audit logging act after the request reaches the API server, so they cannot tell an altered request from a genuine one.

**How to reason it out**

1. Name the threat: data changed while moving between client and server.
2. Map tampering to the integrity property.
3. Pick the control that protects data on the wire, not at rest or after arrival.

> **Exam tip:** Altered on the wire = tampering = integrity; TLS protects it.

</details>

📖 Learn this topic: [KCSA Compliance Frameworks, Threat Modeling and Supply Chain Compliance](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-compliance-threat-modeling-supply-chain-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)

---

[← Back to the KCSA study guide](README.md)
