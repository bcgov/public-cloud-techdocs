# Azure Kubernetes Service (AKS)

Last updated: **{{ git_revision_date_localized }}**

AKS networking and security choices affect cluster reliability. Use this page to plan CIDR ranges, DNS, and core security settings.

---

## Networking

When you deploy AKS clusters, keep service and pod CIDR ranges unique. Do not overlap them with connected networks. Overlap can break connectivity between AKS workloads, Azure resources, and on-premises systems.

!!! tip "AKS networking tips"
    - **Public Cloud team creates VNets**: Use the existing VNets for AKS. Create subnets in those VNets for AKS resources.
    - **Plan address ranges early**: Choose subnet, pod, and service ranges that avoid conflicts and support growth.
    - **Plan for future expansion**: If you need extended networking later, plan AKS CIDR ranges now. Contact the Public Cloud team early for address planning support.

!!! info "AKS reserved CIDR ranges"
    The following CIDR ranges are reserved for Landing Zone AKS clusters.

    - **Reserved AKS CIDR pair 1**: Use pod CIDR `10.10.0.0/18` with service CIDR `10.10.64.0/22`. The pod block provides about 16,384 IP addresses, and the service block provides about 1,024 IP addresses.
    - **Reserved AKS CIDR pair 2**: Use pod CIDR `10.10.128.0/18` with service CIDR `10.10.192.0/22`. The pod block provides about 16,384 IP addresses, and the service block provides about 1,024 IP addresses.

    **Important**: When you specify a custom pod CIDR, use one complete reserved pod/service CIDR pair. Do not mix a pod CIDR from one pair with a service CIDR from the other pair.

    !!! note "Default pod CIDR range"
        If you do not specify a pod CIDR range when deploying AKS (Azure portal or IaC/CLI), Azure will assign the default pod CIDR range of `10.244.0.0/16`.
        
        This default pod CIDR range is acceptable for Landing Zone AKS clusters, but it is not part of a reserved pod/service CIDR pair.
        
        If you use the default pod CIDR range, you must still specify a service CIDR range from one of the reserved pairs.

!!! warning "AKS pod CIDR control"
    The Azure portal AKS deployment experience does not currently support providing a custom pod CIDR range. To use the reserved CIDR ranges, you must deploy AKS using the command line or Infrastructure-as-Code (IaC).

    The following is an example Azure CLI command to create an **AKS Standard** cluster with the reserved CIDR ranges. It shows the networking settings only. Adjust parameters such as cluster name, resource group, and VNet subnet ID as needed. Inline comments use the `` `# ...` `` form so that you can copy and run the command as is.

    ```shell
    az aks create \
    --name YOUR_AKS_CLUSTER_NAME \
    --resource-group YOUR_RESOURCE_GROUP_NAME \
    --network-plugin azure \
    --network-plugin-mode overlay \
    --network-dataplane cilium \
    --network-policy cilium \
    --vnet-subnet-id YOUR_SUBNET_RESOURCE_ID `# Nodes: default (system) node pool; later user node pools use it unless given their own subnet` \
    --pod-cidr 10.10.0.0/18 `# Pods: overlay IP range for pods (not taken from the VNet)` \
    --service-cidr 10.10.64.0/22 `# Services: Kubernetes service cluster IPs (not taken from the VNet)` \
    --dns-service-ip 10.10.64.10 `# CoreDNS: cluster DNS service IP (must be inside the service CIDR)`
    ```

    > **Important:** See the [Security requirements](#security-requirements) section for additional required settings to include in your AKS deployment.

> **Need help or unsure about your AKS networking setup?**
> Contact the Public Cloud team through [Jira Service Management (JSM)](https://citz-do.atlassian.net/servicedesk/customer/portal/3). See [Support options](../../welcome/support.md) for more details.

## DNS

In AKS, CoreDNS forwards external queries to `168.63.129.16` by default. This changes only when you override VNet DNS settings. In Landing Zones, VNet DNS servers point to the Azure Firewall DNS proxy.

When AKS nodes and pods use Azure CNI, they inherit DNS servers from the virtual network. AKS does not enable Azure CNI Overlay by default. It applies only when you pass `--network-plugin azure` and `--network-plugin-mode overlay`.

!!! tip "Recommendation"
    Use Azure CNI Overlay for AKS clusters. It helps DNS resolution and network performance.

If DNS fails, `cert-manager` can stall on ACME validation even when CoreDNS is healthy. You can override nameservers in the `cert-manager` pod spec.

```yaml
spec:
  template:
    spec:
      dnsConfig:
        nameservers:
          - 10.53.244.4 # Azure Firewall DNS proxy
```

## Security requirements

Use these AKS settings to improve cluster security. The following settings are **required** in Landing Zones.

- **Use Azure CNI Overlay**: Improve network isolation and reduce IP conflict risk.
- **Enable Entra ID authentication**: Use centralized identities to control cluster access.
- **Disable local accounts**: Reduce unauthorized access risk and require Entra ID sign-in.
- **Use Workload Identity and OIDC for pods**: Let workloads access Azure resources without stored secrets.
- **Enable Key Vault and Azure Policy integration**: Secure secret handling and enforce policy controls.
- **Enable Key Vault secret rotation**: Keep mounted secrets in step with Key Vault when secrets change. AKS doesn't turn on secret rotation by default.
- **Enable Image Cleaner**: Remove unused images and reduce attack surface.
- **Enable Advanced Container Networking Services (ACNS)**: Apply stronger network controls, including policies and micro-segmentation.
- **Enable Cilium dataplane**: Improve policy enforcement and network visibility.
- **Use Cilium network policy**: Enforce Kubernetes network policies with the Cilium engine.
- **Use a private cluster**: Keep the API server off the public internet. For more information, see [Create a private AKS cluster](https://learn.microsoft.com/en-us/azure/aks/private-clusters).

The examples also show three optional settings. They aren't required in Landing Zones.

- **Secret rotation poll interval** (`--rotation-poll-interval`): The Key Vault secrets provider checks Key Vault for changes every two minutes by default. Set a different interval, such as `5m`, to check more or less often. For more information, see [Azure Key Vault provider configuration options](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-configuration-options).
- **ACNS advanced network policies** (`--acns-advanced-networkpolicies`): When you enable ACNS on a Cilium cluster, AKS turns on fully qualified domain name (FQDN) filtering by default. Set the value to `L7` to also allow Layer 7 (L7) policies for HTTP, gRPC, and Kafka traffic, or to `None` to turn off both. L7 traffic passes through a proxy, which can add latency at high request rates. For more information, see [Advanced Container Networking Services overview](https://learn.microsoft.com/en-us/azure/aks/advanced-container-networking-services-overview), [FQDN filtering concepts](https://learn.microsoft.com/en-us/azure/aks/container-network-security-fqdn-filtering-concepts), [L7 policy concepts](https://learn.microsoft.com/en-us/azure/aks/container-network-security-l7-policy-concepts), and [Set up L7 policies](https://learn.microsoft.com/en-us/azure/aks/how-to-apply-l7-policies).
- **No SSH key** (`--no-ssh-key`): Creates the cluster without adding an SSH public key to the Linux nodes, so the command doesn't depend on a key on the machine that runs it. Without this flag, the Azure CLI uses your local `~/.ssh/id_rsa.pub` key, or you must pass `--ssh-key-value` or `--generate-ssh-keys`. This flag doesn't turn off the SSH service on the nodes. To turn off SSH, use `--ssh-access disabled` instead. For more information, see [Manage SSH access on AKS cluster nodes](https://learn.microsoft.com/en-us/azure/aks/manage-ssh-node-access).

!!! example "Example Azure CLI command: AKS Standard"
    The following command creates an **AKS Standard** cluster with the required security and networking settings, plus the optional settings described earlier. It combines the AKS networking example earlier in this page with the security-focused configurations. Adjust parameters such as cluster name, resource group, VNet subnet ID, CIDR ranges, and identity as needed.

    ```shell
    az aks create \
    --name YOUR_AKS_CLUSTER_NAME \
    --resource-group YOUR_RESOURCE_GROUP_NAME \
    --enable-private-cluster \
    --network-plugin azure \
    --network-plugin-mode overlay \
    --network-dataplane cilium \
    --network-policy cilium \
    --vnet-subnet-id YOUR_SUBNET_RESOURCE_ID `# Nodes: default (system) node pool; later user node pools use it unless given their own subnet` \
    --pod-cidr 10.10.0.0/18 `# Pods: overlay IP range for pods (not taken from the VNet)` \
    --service-cidr 10.10.64.0/22 `# Services: Kubernetes service cluster IPs (not taken from the VNet)` \
    --dns-service-ip 10.10.64.10 `# CoreDNS: cluster DNS service IP (must be inside the service CIDR)` \
    --assign-identity YOUR_USER_ASSIGNED_MANAGED_ID_RESOURCE_ID \
    --enable-aad \
    --aad-tenant-id TENANT_ID \
    --disable-local-accounts \
    --enable-azure-rbac \
    --enable-oidc-issuer \
    --enable-workload-identity \
    --enable-addons azure-keyvault-secrets-provider,azure-policy \
    --enable-secret-rotation \
    --rotation-poll-interval 2m `# Optional: 2m is the default; change it to check Key Vault more or less often` \
    --enable-acns \
    --acns-advanced-networkpolicies L7 `# Optional: FQDN is the default; L7 adds Layer 7 policies (values: None, FQDN, L7)` \
    --enable-image-cleaner \
    --no-ssh-key `# Optional: don't add an SSH key to the nodes (this doesn't turn off SSH)`
    ```

!!! example "Example Azure CLI command: AKS Automatic"
    The following command creates an **AKS Automatic** cluster (`--sku automatic`) with the same required and optional settings. Use this example instead of the AKS Standard example if you deploy AKS Automatic.

    AKS Automatic in a custom VNet differs from AKS Standard in the following ways:

    - **Separate subnets**: Instead of `--vnet-subnet-id`, provide three subnets: an API server subnet (`--apiserver-subnet-id`), a user node subnet (`--node-subnet-id`), and a system node subnet (`--system-node-subnet-id`).
    - **System node subnet**: AKS Automatic manages the system node pool for you (provisioning, scaling, and upgrades), but the system nodes still need their own subnet in your VNet. Use a subnet of at least `/26` that isn't delegated to another service and is separate from the user node subnet.
    - **API server subnet**: AKS delegates this subnet to `Microsoft.ContainerService/managedClusters`. You can't use it for other workloads. The minimum size is `/28`.
    - **Identity permissions**: The cluster's managed identity needs the `Network Contributor` role on the API server subnet and on the VNet.
    - **Azure CLI version**: Use Azure CLI version 2.86.0 or later.

    Adjust parameters such as cluster name, resource group, subnet IDs, CIDR ranges, and identity as needed.

    ```shell
    az aks create \
    --name YOUR_AKS_CLUSTER_NAME \
    --resource-group YOUR_RESOURCE_GROUP_NAME \
    --sku automatic \
    --enable-private-cluster \
    --network-plugin azure \
    --network-plugin-mode overlay \
    --network-dataplane cilium \
    --network-policy cilium \
    --apiserver-subnet-id YOUR_API_SERVER_SUBNET_RESOURCE_ID `# API server: delegated subnet for the API server (minimum /28)` \
    --node-subnet-id YOUR_USER_NODE_SUBNET_RESOURCE_ID `# User nodes: subnet for the user node pools that run workloads` \
    --system-node-subnet-id YOUR_SYSTEM_NODE_SUBNET_RESOURCE_ID `# System nodes: subnet for the AKS-managed system node pool (minimum /26, separate from the user node subnet)` \
    --pod-cidr 10.10.0.0/18 `# Pods: overlay IP range for pods (not taken from the VNet)` \
    --service-cidr 10.10.64.0/22 `# Services: Kubernetes service cluster IPs (not taken from the VNet)` \
    --dns-service-ip 10.10.64.10 `# CoreDNS: cluster DNS service IP (must be inside the service CIDR)` \
    --assign-identity YOUR_USER_ASSIGNED_MANAGED_ID_RESOURCE_ID \
    --enable-aad \
    --aad-tenant-id TENANT_ID \
    --disable-local-accounts \
    --enable-azure-rbac \
    --enable-oidc-issuer \
    --enable-workload-identity \
    --enable-addons azure-keyvault-secrets-provider,azure-policy \
    --enable-secret-rotation \
    --rotation-poll-interval 2m `# Optional: 2m is the default; change it to check Key Vault more or less often` \
    --enable-acns \
    --acns-advanced-networkpolicies L7 `# Optional: FQDN is the default; L7 adds Layer 7 policies (values: None, FQDN, L7)` \
    --enable-image-cleaner \
    --no-ssh-key `# Optional: don't add an SSH key to the nodes (this doesn't turn off SSH)`
    ```

## Best practices and further reading

For more information and best practices, see:

- [AKS Networking Concepts](https://learn.microsoft.com/en-us/azure/aks/concepts-network)
- [IP Address Planning for AKS](https://learn.microsoft.com/en-us/azure/aks/concepts-network-ip-address-planning)
- [CNI Overview](https://learn.microsoft.com/en-us/azure/aks/concepts-network-cni-overview)
- [Azure CNI Overlay](https://learn.microsoft.com/en-us/azure/aks/concepts-network-azure-cni-overlay)
- [Azure CNI Pod Subnet](https://learn.microsoft.com/en-us/azure/aks/concepts-network-azure-cni-pod-subnet)
- [Create an AKS Automatic cluster in a custom virtual network](https://learn.microsoft.com/en-us/azure/aks/automatic/quick-automatic-custom-network)

!!! info "Recommended reading"
    If you plan to deploy AKS in a Landing Zone (especially for production use), [The AKS Book: The Real-World Guide to Azure Kubernetes Service](https://www.amazon.ca/dp/B0GNNVSG67) is a great resource. It shares production lessons and calls out important decisions that could later require a cluster rebuild!

    Example insights:

    - **Use Azure CNI Overlay with Cilium**: Improve packet processing, policy enforcement, service routing, and traffic visibility.
    - **Plan CIDR ranges before deployment**: You cannot change pod CIDR, service CIDR, or DNS service IP after cluster creation. Overlap with external networks can force a full cluster rebuild.
    - **Use availability zones (1, 2, 3)**: Apply this to system and user node pools in all environments.
