### Regional external Application Load Balancer with VM instance group backends

<img src="https://github.com/Shahidrox/documents/assets/3455738/abc9709c-146f-49f3-bde7-882ed874d932" width="70%">

A Regional External Application Load Balancer (ELB) is a type of load balancer that distributes incoming traffic across multiple Virtual Machine (VM) instances in a specific region. This type of load balancer is commonly used in cloud computing environments to improve the performance and availability of applications by evenly distributing the workload among multiple VMs.

The VM instances that serve as backends for the Regional ELB are part of a VM instance group. This group can contain multiple VMs that are configured to handle the same type of traffic. The Regional ELB then acts as a single entry point for all incoming traffic, distributing it across the VM instances in the group.

One of the main advantages of using a Regional ELB is its ability to handle a high volume of traffic. This is achieved by distributing the workload across multiple VMs, preventing any single instance from becoming overloaded. This also helps to improve the overall performance of the application as the load is evenly distributed.

Another benefit of using a Regional ELB is its high availability. If one of the VMs in the instance group becomes unavailable, the Regional ELB will automatically redirect traffic to the remaining available VMs. This ensures that the application remains accessible to users, even in the event of a VM failure.

In addition to load balancing, Regional ELBs also offer advanced features such as session persistence and SSL termination. Session persistence allows the Regional ELB to maintain a user's session with a specific VM instance, ensuring that all subsequent requests from the user are directed to the same instance. This is particularly useful for applications that require a continuous connection with a specific VM instance.

SSL termination is the process of decrypting incoming SSL traffic at the Regional ELB and then forwarding it to the VM instances in plain text. This offloads the burden of SSL decryption from the VMs, allowing them to focus on serving the application. It also simplifies the process of managing SSL certificates, as they only need to be configured on the Regional ELB rather than on each VM instance.

Setting up a Regional ELB with VM instance group backends is a straightforward process. First, the VM instances need to be configured to handle the desired type of traffic. This can include installing any necessary software or applications. Next, the VM instances are added to a VM instance group. This can be done manually or through automatic scaling, which allows the group to dynamically adjust the number of VM instances based on the current workload.

Once the VM instance group is set up, the Regional ELB can be configured. This involves specifying the backend VM instance group, setting up health checks to ensure the availability of the VMs, and configuring any advanced features such as session persistence and SSL termination. The Regional ELB will then be ready to handle incoming traffic and distribute it across the backend VM instances.

In conclusion, using a Regional External Application Load Balancer with VM instance group backends offers many benefits for cloud-based applications. It improves performance and availability by evenly distributing the workload across multiple VMs, while also providing advanced features such as session persistence and SSL termination. With its ease of setup and management, a Regional ELB is a valuable tool for any application that requires high availability and scalability.

### Steps

Here is the complete information on setting up the infrastructure step by step.
* https://cloud.google.com/load-balancing/docs/https/setting-up-reg-ext-https-lb#gcloud.

There are a variety of procedures to set it, for example through the UI GCloud or Terraform