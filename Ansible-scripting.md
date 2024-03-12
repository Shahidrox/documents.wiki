## Ansible playbooks

Ansible is a popular open-source automation tool used for configuration management, application deployment, and infrastructure orchestration. One of the key features that makes Ansible stand out is its use of playbooks.

Playbooks in Ansible are a way to describe the tasks that need to be performed on a set of hosts. They are written in YAML format, making them easy to read, write, and understand. Playbooks allow users to define the desired state of their infrastructure and Ansible takes care of executing the necessary tasks to achieve that state.

In conclusion, Ansible playbooks are a powerful tool for automating IT processes. They offer a simple and efficient way to manage and configure multiple hosts, saving time and reducing the potential for human error. With its user-friendly syntax, version control support, and extensive module library, Ansible playbooks have become a go-to solution for many organizations looking to streamline their automation processes.

## Directory Layout
![Best-Practices-—-Ansible-Documentation](https://github.com/Shahidrox/documents/assets/3455738/601681d0-6005-4dd8-98e0-71ba9cf0d5c2)

### Variables
```
# network and subnetwork configuration
gcp_setup_network_name: my-network
gcp_setup_sub_network_name: my-subnetwork
gcp_setup_ip_cidr_range: 10.1.2.0/24
gcp_setup_sub_network_name_loadbalancing: my-subnetwork-lb
gcp_setup_loadbalancing_ip_cidr_range: 10.129.0.0/23
gcp_setup_network_endpoint_group_name: my-network-group
gcp_setup_compute_network_endpoints_port: 8000

# firewall configuration
gcp_setup_firewall_name: my-network-firewall
gcp_setup_firewall_for_loadbalancer: my-loadbalancer-firewall
gcp_setup_direction: direction
gcp_setup_source_ranges: [35.235.240.0/20]
gcp_setup_health_check_ip: 130.211.0.0/22
gcp_setup_ip_protocol: tcp
gcp_setup_ports: '22'

# Instance templates configuration
gcp_setup_template_name: my-template
gcp_setup_template_tags: allow-health-check
gcp_setup_size: e2-micro
image_family: projects/debian-cloud/global/images/debian-11-bullseye-v20231115

# Instance groups configuration
gcp_setup_group_name: my-instance-group
gcp_setup_group_size: 2
gcp_setup_instance_name: my-instance

# zone and region configuration
gcp_setup_zone: asia-northeast1-b
gcp_setup_region: asia-northeast1

gcp_setup_ssl_certificate: my-ssl-certificate

# health check configuration
gcp_setup_health_check_name: my-health-check
gcp_setup_health_check_request_path: /
gcp_setup_load_balancers_name: my-load-balancers
gcp_setup_load_balancers_name_backend: my-load-balancers-backend
gcp_setup_load_balancers_name_frontend: my-load-balancers-frontend
gcp_setup_load_balancers_name_proxy: my-load-balancers-target-proxy

# Authentication configuration
gcp_setup_project_id: api-40040500p
gcp_setup_auth_kind: serviceaccount
gcp_setup_credentials_file: production/secret_key/example-compute.json
gcp_setup_service_account_email: example-compute@developer.gserviceaccount.com
```
## Network

```
- name: create a network #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_network_module.html
  google.cloud.gcp_compute_network:
    name: "{{ gcp_setup_network_name }}"
    auto_create_subnetworks: 'false'
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: network
```
## Subnetwork
```
- name: create a subnetwork #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_subnetwork_module.html
  google.cloud.gcp_compute_subnetwork:
    name: "{{ gcp_setup_sub_network_name }}"
    region: "{{ gcp_setup_region }}"
    network: "{{ network.resources[0] }}"
    ip_cidr_range: "{{ gcp_setup_ip_cidr_range }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: subnetwork
```
```
- name: create a subnetwork for load balancing
  google.cloud.gcp_compute_subnetwork:
    name: "{{ gcp_setup_sub_network_name_loadbalancing }}"
    region: "{{ gcp_setup_region }}"
    network: "{{ network.resources[0] }}"
    ip_cidr_range: "{{ gcp_setup_loadbalancing_ip_cidr_range }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
    purpose: "REGIONAL_MANAGED_PROXY"
    role: ACTIVE
```
## Firewall
```
- name: create network firewall #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_firewall_module.html
  google.cloud.gcp_compute_firewall:
    name: "{{ gcp_setup_firewall_name }}"
    network: "{{ network.resources[0] }}"
    direction: "{{ gcp_setup_direction }}"
    source_ranges: "{{ gcp_setup_source_ranges }}"
    description: Narrowing TCP traffic
    allowed:
    - ip_protocol: "{{ gcp_setup_ip_protocol }}"
      ports:
      - "{{ gcp_setup_ports }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
```
```
- name: create loadbalancer firewall
  google.cloud.gcp_compute_firewall:
    name: "{{ gcp_setup_firewall_for_loadbalancer }}"
    network: "{{ network.resources[0] }}"
    direction: "{{ gcp_setup_direction }}"
    source_ranges:
    - "{{ gcp_setup_health_check_ip }}"
    - "{{ gcp_setup_loadbalancing_ip_cidr_range }}"
    allowed:
    - ip_protocol: tcp
      ports:
      - 0-65535
    - ip_protocol: udp
      ports:
      - 0-65535
    - ip_protocol: icmp
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
```
## Instance template
```
- name: Create instance template #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_instance_template_module.html
  google.cloud.gcp_compute_instance_template:
    name: "{{ gcp_setup_template_name }}"
    properties:
      disks:
      - auto_delete: 'true'
        boot: 'true'
        initialize_params:
          source_image: "{{ image_family }}"
      machine_type: "{{ gcp_setup_size }}"
      network_interfaces:
      - subnetwork: "{{ subnetwork.resources[0] }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: instance_template
```
## Compute Engine Instance Group
```
- name: Create a managed instance group #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_instance_group_manager_module.html
  google.cloud.gcp_compute_instance_group_manager:
    name: "{{ gcp_setup_group_name }}"
    base_instance_name: "{{ gcp_setup_instance_name }}"
    instance_template: "{{ instance_template.resources[0] }}"
    target_size: "{{ gcp_setup_group_size }}"
    zone: "{{ gcp_setup_zone }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: instance_group
```
## Health check
```
- name: create a region health check #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_region_health_check_module.html
  google.cloud.gcp_compute_region_health_check:
    name: "{{ gcp_setup_health_check_name }}"
    type: HTTP
    http_health_check:
      host: ''
      port_specification: USE_SERVING_PORT
      proxy_header: NONE
      request_path: "{{ gcp_setup_health_check_request_path }}"
    healthy_threshold: 2
    timeout_sec: 5
    unhealthy_threshold: 2
    region: "{{ gcp_setup_region }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: healthcheck
```
## SSL certificate
```
- name: create a SSL certificate
  google.cloud.gcp_compute_ssl_certificate:
    name: "{{ gcp_setup_ssl_certificate }}"
    region: "{{ gcp_setup_region }}"
    description: A ssl certificate
    certificate: |-
      -----BEGIN CERTIFICATE-----
      MIIEojCCA4qgAwIBAgIUJbWquWn/nkTtOX/ScQPISFiD63kwDQYJKoZIhvcNAQEL
      BQAwgYsxCzAJBgNVBAYTAlVTMRkwFwYDVQQKExBDbG91ZEZsYXJlLCBJbmMuMTQw
      -----END CERTIFICATE-----
    private_key: |-
      -----BEGIN PRIVATE KEY-----
      MIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQCem+Yn4l5FLPwx
      U1I7sHQ66DCM6mUZbYTVCoww5AxvpZNtBAcE1YYuzsRBwDRlmxV4wmeX7j6+893r
      -----END PRIVATE KEY-----
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: sslcert
```
## Network endpoint group
```
- name: create a network endpoint group
  google.cloud.gcp_compute_network_endpoint_group:
    name: "{{ gcp_setup_network_endpoint_group_name }}"
    network: "{{ network.resources[0] }}"
    subnetwork: "{{ subnetwork.resources[0] }}"
    default_port: 80
    zone: "{{ gcp_setup_zone }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: network_group_info
```
## Backend service
```
- name: Create a region backend service #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_region_backend_service_module.html
  google.cloud.gcp_compute_region_backend_service:
    affinity_cookie_ttl_sec: 0
    name: "{{ gcp_setup_load_balancers_name_backend }}"
    backends:
      - group: "{{ network_group_info.resources[0].selfLink }}"
    load_balancing_scheme: EXTERNAL_MANAGED
    port_name: http
    protocol: HTTP
    health_checks:
      - "{{ healthcheck.resources[0].selfLink }}"
    region: "{{ gcp_setup_region }}"
    session_affinity: NONE
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: backendservice
```
## Url map
```
- name: Create a region URL map #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_region_url_map_module.html
  google.cloud.gcp_compute_region_url_map:
    name: "{{ gcp_setup_load_balancers_name }}"
    region: "{{ gcp_setup_region }}"
    default_service: "{{ backendservice.resources[0] }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: urlmap
```
## Target HTTP proxy
```
- name: create a region target HTTPS proxy #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_region_target_https_proxy_module.html
  google.cloud.gcp_compute_region_target_https_proxy:
    name: "{{ gcp_setup_load_balancers_name_proxy }}"
    region: "{{ gcp_setup_region }}"
    ssl_certificates:
    - "{{ sslcert.resources[0] }}"
    url_map: "{{ urlmap.resources[0] }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
  register: target_https_proxy
```
## Forwarding rule
```
- name: create a forwarding rule
  google.cloud.gcp_compute_forwarding_rule:
    name: "{{ gcp_setup_load_balancers_name_frontend }}"
    region: "{{ gcp_setup_region }}"
    network: "{{ network.resources[0] }}"
    load_balancing_scheme: EXTERNAL_MANAGED
    network_tier: STANDARD
    port_range: 443-443
    target: "{{ target_https_proxy.resources[0].selfLink }}"
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
```
## Cloud nat
```
- name: Create Cloud NAT gateway #https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_router_module.html
  google.cloud.gcp_compute_router:
    region: "{{ gcp_setup_region }}"
    name: "{{ gcp_setup_nat_gateway_name }}"
    network: "{{ network }}"
    nats:
    - auto_network_tier: PREMIUM
      enable_endpoint_independent_mapping: true
      endpoint_types:
      - ENDPOINT_TYPE_VM
      lo_config:
        enable: false
        filter: ALL
      min_ports_per_vm: 64
      name: "{{ gcp_setup_nats_name }}"
      nat_ip_allocate_option: AUTO_ONLY
      source_subnetwork_ip_ranges_to_nat: ALL_SUBNETWORKS_ALL_PRIMARY_IP_RANGES
      type: PUBLIC
    project: "{{ gcp_setup_project_id }}"
    auth_kind: "{{ gcp_setup_auth_kind }}"
    service_account_file: "{{ gcp_setup_credentials_file }}"
    state: present
```
