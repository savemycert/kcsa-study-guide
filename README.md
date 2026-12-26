# KCSA Study Guide: Kubernetes and Cloud Native Security Associate (KCSA)

A free, open study guide for the **Kubernetes and Cloud Native Security Associate (KCSA)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Overview of Cloud Native Security](#domain-1-overview-of-cloud-native-security)
  - [Domain 2: Kubernetes Cluster Component Security](#domain-2-kubernetes-cluster-component-security)
  - [Domain 3: Kubernetes Security Fundamentals](#domain-3-kubernetes-security-fundamentals)
  - [Domain 4: Kubernetes Threat Model](#domain-4-kubernetes-threat-model)
  - [Domain 5: Platform Security](#domain-5-platform-security)
  - [Domain 6: Compliance and Security Frameworks](#domain-6-compliance-and-security-frameworks)
- [How to study for KCSA](#how-to-study-for-kcsa)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | KCSA |
| Level | Foundational |
| Questions | 60 |
| Time limit | 90 min |
| Passing score | 75% |
| Format | Multiple choice |
| Exam fee | $250 |
| Valid for | 2 years |

Exam details change. Always confirm them in the official [KCSA certification page and curriculum](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/) from The Linux Foundation.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Overview of Cloud Native Security](#domain-1-overview-of-cloud-native-security) | 14% | 2 |
| 2 | [Kubernetes Cluster Component Security](#domain-2-kubernetes-cluster-component-security) | 22% | 3 |
| 3 | [Kubernetes Security Fundamentals](#domain-3-kubernetes-security-fundamentals) | 22% | 3 |
| 4 | [Kubernetes Threat Model](#domain-4-kubernetes-threat-model) | 16% | 2 |
| 5 | [Platform Security](#domain-5-platform-security) | 16% | 2 |
| 6 | [Compliance and Security Frameworks](#domain-6-compliance-and-security-frameworks) | 10% | 1 |

That is 6 domains and 13 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Overview of Cloud Native Security

**Weight: 14%.** The layered model of cloud-native security, the provider and infrastructure layer, security controls and frameworks, isolation techniques, image and artifact security, and workload and application code security.

- [ ] **The 4Cs, cloud provider and infrastructure security, and controls and frameworks**
  <br>The 4Cs of Cloud Native Security; Cloud Provider and Infrastructure Security; Controls and Frameworks. Scope: the Cloud, Cluster, Container and Code layers and how each depends on the one beneath it, the shared responsibility model, securing the hosts and cloud accounts a cluster runs on, and preventive, detective and corrective controls.
  - 📖 Lesson: [KCSA: The 4Cs of Cloud Native Security, Infrastructure Security and Security Controls](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-4cs-of-cloud-native-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: The 4Cs are Cloud, Cluster, Container and Code; place a control by where it is configured, not by what it protects.
  - Must know: Each layer builds on the one around it, so strong application code cannot make up for a weak cloud account or cluster.
- [ ] **Isolation techniques, artifact and image security, and workload code security**
  <br>Isolation Techniques; Artifact Repository and Image Security; Workload and Application Code Security. Scope: namespaces, nodes, sandboxed runtimes and virtual machines as isolation boundaries, minimal and scanned images, signing and trusted registries, and secure application code and dependencies.
  - 📖 Lesson: [KCSA Isolation, Image Security and Application Code Security](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-isolation-image-and-application-code-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Standard containers share the host kernel, so a kernel vulnerability is a risk shared by every workload on the node.
  - Must know: Namespaces control what a process sees, cgroups control how much it uses; neither gives a container its own kernel.

### Domain 2: Kubernetes Cluster Component Security

**Weight: 22%.** Securing each component of a Kubernetes cluster: the API server, controller manager, scheduler and etcd on the control plane; the kubelet, container runtime, kube-proxy and Pods on the nodes; and container networking, client access and storage.

- [ ] **Control plane security: API server, controller manager, scheduler and etcd**
  <br>API Server; Controller Manager; Scheduler; Etcd. Scope: API server authentication, authorization and admission settings, TLS between components, protecting service account signing keys, securing the controller manager and scheduler endpoints, and encrypting, isolating and backing up etcd.
  - 📖 Lesson: [KCSA Control Plane Security: API Server, Controller Manager, Scheduler and etcd](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-control-plane-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: The API server checks every request in the order authentication, authorization, admission; only admission sees the object's content.
  - Must know: Requests without credentials become system:anonymous in system:unauthenticated, never system:authenticated, and get only what is bound to them.
- [ ] **Node security: kubelet, container runtime, kube-proxy and Pods**
  <br>Kubelet; Container Runtime; KubeProxy; Pod. Scope: kubelet authentication and authorization and its read-only and API ports, container runtimes and sandboxing, kube-proxy configuration, and Pod-level settings such as security contexts, service account tokens and host namespaces.
  - 📖 Lesson: [KCSA Node Security: Kubelet, Container Runtime, kube-proxy and Pods](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubelet-container-runtime-pod-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Turn kubelet anonymous authentication off; when it is on, credential-less requests become system:anonymous in system:unauthenticated and only RBAC bindings decide what they get.
  - Must know: Run kubelets with Webhook authorization: AlwaysAllow lets any valid token, even a stolen low-privilege one, run commands in every container on the node.
- [ ] **Container networking, client security and storage**
  <br>Container Networking; Client Security; Storage. Scope: the CNI and Pod-to-Pod traffic, encryption in transit, kubeconfig files and client credentials, and securing volumes, persistent storage and storage classes.
  - 📖 Lesson: [KCSA Container Networking, Client Security and Storage Security](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-networking-client-storage-security/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: The Pod network is flat: any Pod can reach any Pod across nodes and namespaces until a NetworkPolicy, enforced by the CNI plugin, restricts it.
  - Must know: ClusterIP keeps a Service off external networks but is reachable from every Pod; the selector chooses backends, not allowed clients.

### Domain 3: Kubernetes Security Fundamentals

**Weight: 22%.** The built-in Kubernetes security controls: Pod Security Standards and Pod Security Admission, authentication, Secrets, isolation and segmentation, audit logging and network policy.

- [ ] **Pod Security Standards and Pod Security Admission**
  <br>Pod Security Standards; Pod Security Admissions. Scope: the Privileged, Baseline and Restricted profiles, the enforce, audit and warn modes, namespace labels and versions, exemptions, and migrating from the removed PodSecurityPolicy.
  - 📖 Lesson: [KCSA Pod Security Standards and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-pod-security-standards-admission/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Privileged has no restrictions (trusted infrastructure), Baseline blocks known privilege escalations but admits default Pods, and Restricted applies current hardening for security-critical workloads.
  - Must know: Baseline forbids host namespaces, privileged containers, adding capabilities outside the default set (such as NET_ADMIN), hostPath volumes and an Unconfined seccomp profile; it allows root.
- [ ] **Authentication, Secrets and audit logging**
  <br>Authentication; Secrets; Audit Logging. Scope: users, groups and service accounts, client certificates, tokens and OIDC, how authentication leads into RBAC authorization, Secret types and encryption at rest, and audit policies, levels and backends.
  - 📖 Lesson: [KCSA Authentication, Secrets and Audit Logging](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-authentication-secrets-audit-logging/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Kubernetes has no User objects: people are identified by client certificates, tokens or an OIDC provider, while service accounts are API objects.
  - Must know: 401 means the credential was not accepted; 403 means the identity was accepted but not authorized. Every authenticated identity is in system:authenticated.
- [ ] **Isolation, segmentation and network policy**
  <br>Isolation and Segmentation; Network Policy. Scope: namespaces, node pools and multi-tenancy, resource quotas, NetworkPolicy ingress and egress rules, default-deny policies, selectors, and the CNI support NetworkPolicy needs.
  - 📖 Lesson: [KCSA Isolation, Segmentation and Kubernetes Network Policy](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-network-policy-isolation-segmentation/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: A namespace scopes names; RBAC, ResourceQuota, LimitRange and NetworkPolicy provide the actual tenant isolation
  - Must know: ResourceQuota caps a namespace's totals at admission and never evicts running Pods; LimitRange sets per-container defaults and bounds

### Domain 4: Kubernetes Threat Model

**Weight: 16%.** How attackers move through a Kubernetes cluster: trust boundaries and data flow, persistence, denial of service, malicious code in containers, network attackers, access to sensitive data and privilege escalation.

- [ ] **Trust boundaries, data flow, persistence and denial of service**
  <br>Kubernetes Trust Boundaries and Data Flow; Persistence; Denial of Service. Scope: where trust changes between users, control plane, nodes and workloads, how an attacker keeps a foothold (for example static Pods, DaemonSets, cron jobs or stolen credentials), and resource exhaustion with the limits, quotas and rate limits that counter it.
  - 📖 Lesson: [KCSA Kubernetes Trust Boundaries, Persistence and Denial of Service](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-trust-boundaries-persistence-dos/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: A trust boundary is where data or requests pass to a more privileged component; namespaces, RBAC and NetworkPolicies are controls that defend boundaries, not boundaries themselves.
  - Must know: The API server is the only client of etcd, so direct etcd access skips authentication, RBAC, admission and audit logging.
- [ ] **Compromised containers, network attackers, sensitive data and privilege escalation**
  <br>Malicious Code Execution and Compromised Applications in Containers; Attacker on the Network; Access to Sensitive Data; Privilege Escalation. Scope: container escape paths, lateral movement across the Pod network, exposed Secrets and service account tokens, and escalation through privileged Pods, host mounts and over-broad RBAC.
  - 📖 Lesson: [KCSA Compromised Containers, Network Attacks and Privilege Escalation](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-kubernetes-threat-model-compromised-containers/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Code running in a container inherits exactly what its Pod holds: its service account token, volumes, Secrets, capabilities and network reach.
  - Must know: privileged: true, host namespaces, CAP_SYS_ADMIN and sensitive hostPath mounts are the main container-escape paths; hostPID shows the node's processes, hostNetwork its network, hostIPC its shared memory.

### Domain 5: Platform Security

**Weight: 16%.** Security of the platform around the cluster: the software supply chain, image repositories, observability, service mesh, PKI, connectivity and admission control.

- [ ] **Supply chain security, image repositories and admission control**
  <br>Supply Chain Security; Image Repository; Admission Control. Scope: SBOMs, provenance and image signing, vulnerability scanning, private registries and image pull credentials, and validating and mutating admission webhooks and policy engines that enforce rules at deploy time.
  - 📖 Lesson: [KCSA Supply Chain Security, Image Registries and Admission Control](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-supply-chain-image-registry-admission-control/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: An SBOM lists components and versions (SPDX or CycloneDX); provenance records builder, source and build inputs; a signature proves which key or identity signed the image; a scan report lists CVEs known when it ran.
  - Must know: Stored SBOMs let a team find every image affected by a new CVE without pulling images; an old scan report cannot list a CVE published after it.
- [ ] **Observability, service mesh, PKI and connectivity**
  <br>Observability; Service Mesh; PKI; Connectivity. Scope: logs, metrics and runtime threat detection, mutual TLS and identity in a service mesh, the cluster certificate authority and certificate rotation, and secure connectivity into and out of the cluster.
  - 📖 Lesson: [KCSA Observability, Service Mesh, PKI and Secure Connectivity](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-observability-service-mesh-pki-connectivity/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: Pick the signal by what the attack changes: metrics for resource abuse, traces for one request across services, audit for Kubernetes API calls, runtime detection for processes inside containers.
  - Must know: Container logs are deleted with the Pod; a node agent must forward them to an external backend, using credentials that can append but not delete.

### Domain 6: Compliance and Security Frameworks

**Weight: 10%.** Compliance frameworks, threat modeling frameworks, supply chain compliance, and the automation and tooling that checks a cluster against them.

- [ ] **Compliance frameworks, threat modeling, supply chain compliance and tooling**
  <br>Compliance Frameworks; Threat Modeling Frameworks; Supply Chain Compliance; Automation and Tooling. Scope: benchmarks and regulatory frameworks applied to Kubernetes, threat modeling methods, supply-chain frameworks and attestations, and tools that automate configuration and compliance checks.
  - 📖 Lesson: [KCSA Compliance Frameworks, Threat Modeling and Supply Chain Compliance](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/kcsa-compliance-threat-modeling-supply-chain-frameworks/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
  - Must know: CIS Level 1 is a low-impact baseline and Level 2 adds defence in depth that may limit functionality; Automated or Manual is a separate tag about how a check is assessed.
  - Must know: On a managed service, assess against the provider's CIS benchmark (EKS, AKS, GKE), because the customer cannot see or fix the provider-run control plane.

## How to study for KCSA

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [KCSA revision notes](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide), free with an account.
2. **Practice straight after reading.** Answer [KCSA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [KCSA mock exam](https://www.savemycert.com/mocks/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [KCSA cheat sheet](https://www.savemycert.com/cheat-sheet/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked KCSA questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [KCSA certification page and curriculum](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/): the official source (The Linux Foundation)
- [KCSA certification overview](https://www.savemycert.com/certifications/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide)
- [KCSA revision notes](https://www.savemycert.com/revision/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide): every lesson, free with an account
- [KCSA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide): with an explanation on every option
- [KCSA mock exams](https://www.savemycert.com/mocks/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [KCSA cheat sheet](https://www.savemycert.com/cheat-sheet/kubernetes-cloud-native-security-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcsa-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by The Linux Foundation. Kubernetes and Cloud Native Security Associate (KCSA) and KCSA are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
