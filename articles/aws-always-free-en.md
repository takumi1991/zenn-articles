---
title: "AWS Always Free Services (Complete List)"
emoji: "🟧"
type: "tech"
topics: ["aws", "free-tier", "cloud"]
published: true
---

# AWS Always Free Services (Complete List)

AWS offers a set of services under the **Always Free tier**, which allows you to use certain resources within defined limits at no cost indefinitely. Unlike the standard Free Tier that expires after 12 months, these services remain available beyond the initial period.

Each service has usage limits (e.g., requests, storage, compute), and exceeding them results in pay-as-you-go charges.

This article provides a complete list of AWS Always Free services for learning, prototyping, and cost-efficient development.

## 💻 Compute

### AWS Lambda

AWS Lambda is a serverless compute service that lets you run code without provisioning or managing servers. You simply upload your code, and Lambda automatically handles the underlying infrastructure, scaling capacity up or down to meet demand. This means you only pay for the compute time you consume, making it incredibly cost-effective. Lambda is perfect for event-driven applications, such as processing file uploads, responding to database changes, or building real-time data processing pipelines. It's also ideal for creating APIs, automating IT tasks, and extending the functionality of other AWS services, all without the overhead of server management.

🔗 https://aws.amazon.com/lambda/?did=ft_card2&trk=ft_lambda

<br><br>
## 🧱 Database

### Amazon Aurora

Amazon Aurora is a fully managed, relational database service that's compatible with MySQL and PostgreSQL, designed for unparalleled high performance and availability. It delivers up to five times the throughput of standard MySQL and three times the throughput of standard PostgreSQL, with built-in security and automated backups. Aurora is ideal for demanding enterprise workloads, including transactional applications, e-commerce platforms, gaming, and analytics, where rapid scaling and minimal downtime are critical. Its serverless option automatically adjusts compute and storage capacity to match application demand, ensuring cost-efficiency and eliminating manual database administration.

🔗 https://aws.amazon.com/rds/aurora/

---

### Amazon SimpleDB

Amazon SimpleDB is a highly available, managed NoSQL database service that provides a simple, flexible, and scalable solution for storing and querying data without the complexities of traditional database administration. It excels at handling large amounts of unstructured and semi-structured data, making it ideal for use cases like web application data storage, product catalogs, and user profiles where dynamic data schemas are common. By abstracting away server provisioning, patching, and replication, SimpleDB allows developers to focus on building applications rather than managing infrastructure, offering a cost-effective and straightforward way to store and retrieve information programmatically.

🔗 https://aws.amazon.com/simpledb/?did=ft_card2&trk=ft_simpledb

<br><br>
## 🧩 Application Integration

### Amazon DynamoDB

Amazon DynamoDB is a fully managed, serverless NoSQL database service that delivers single-digit millisecond performance for any application scale. Its highly available and durable design makes it ideal for a wide range of use cases, including online gaming, IoT data, mobile applications, and microservices that require predictable, low-latency data access. Developers can leverage its flexible schema to store and retrieve any amount of data and query it by primary key or a secondary index. With DynamoDB, there's no infrastructure to provision or manage, allowing teams to focus entirely on building innovative applications, knowing their database will scale seamlessly with their growing needs.

🔗 https://aws.amazon.com/dynamodb/?did=ft_card2&trk=ft_dynamodb

---

### Amazon EventBridge

Amazon EventBridge is a serverless event bus service that makes it easy to connect applications together using data from your own applications, integrated Software as a Service (SaaS) applications, and AWS services. It acts as a central hub for routing events, allowing your applications to react to changes and trigger workflows without requiring direct integrations. EventBridge is invaluable for building scalable, event-driven architectures, enabling real-time data processing for tasks like processing customer orders, detecting anomalies in application logs, or synchronizing data between different services. It empowers developers to create loosely coupled systems where components can communicate asynchronously, leading to increased agility and resilience.

🔗 https://aws.amazon.com/eventbridge/?did=ft_card2&trk=ft_eventbridge

---

### Amazon SNS

Amazon Simple Notification Service (SNS) is a fully managed, highly scalable push messaging service that enables applications to send messages to a large number of subscribers simultaneously. It decouples message publishers from message subscribers, allowing for asynchronous communication patterns. This flexibility makes SNS ideal for a variety of use cases, such as fanout scenarios where a single message triggers multiple actions (e.g., sending notifications to mobile devices, triggering Lambda functions, or queuing messages for processing). It's also commonly used for application-to-application messaging and to alert users about important events, ensuring rapid and reliable delivery of information across distributed systems.

🔗 https://aws.amazon.com/sns/?did=ft_card2&trk=ft_sns

---

### Amazon SQS

Amazon Simple Queue Service (SQS) is a fully managed message queuing service that decouples and scales microservices, distributed systems, and serverless applications. It allows you to store messages in queues, enabling reliable communication between different components of your application. SQS is ideal for scenarios like processing background jobs, buffering incoming data streams, and coordinating tasks between various microservices without direct coupling. It automatically scales to handle the volume of messages, ensuring your applications can process workloads efficiently and at any scale, making it a robust solution for building resilient and fault-tolerant systems.

🔗 https://aws.amazon.com/sqs/?did=ft_card2&trk=ft_sqs

---

### Amazon SWF

Amazon Simple Workflow Service (SWF) is a task coordination and state management service for building resilient, scalable cloud applications. It helps developers orchestrate distributed components into workflows that are easy to reason about and manage. SWF keeps track of the state of each workflow execution, ensuring that tasks are performed in the correct order and that the overall application logic is maintained, even in the face of failures. This makes it ideal for complex, multi-step processes such as order fulfillment, batch processing, or ETL pipelines, where reliable task execution and progress tracking are crucial. SWF abstracts away the complexities of coordination, allowing developers to focus on business logic rather than low-level state management.

🔗 https://aws.amazon.com/swf/?did=ft_card2&trk=ft_swf

---

### AWS Step Functions

AWS Step Functions is a serverless orchestration service that helps developers coordinate distributed applications and microservices using visual workflows. You can define and automate sequences of tasks, manage parallel execution, and handle errors gracefully. Common use cases include building complex data processing pipelines, automating IT operational tasks like backups and patching, orchestrating machine learning model training, and managing order fulfillment systems. Step Functions allows you to visualize your application's logic, track its execution, and ensure reliability and scalability for your distributed systems, without needing to manage underlying infrastructure.

🔗 https://aws.amazon.com/step-functions/?did=ft_card2&trk=ft_stepfunctions

<br><br>
## 🌐 Networking

### Amazon CloudFront

Amazon CloudFront is a Content Delivery Network (CDN) that securely delivers web content, including static and dynamic files, APIs, and video streams, to users globally with low latency and high transfer speeds. It achieves this by caching content at edge locations around the world, closer to your end users. This significantly speeds up content delivery, leading to improved website performance and user experience. CloudFront is ideal for distributing static website assets like images and CSS, dynamic content generated by applications, live and on-demand video streaming, and for accelerating API requests. By leveraging CloudFront, businesses can handle increased traffic without impacting performance and ensure a seamless experience for their customers, regardless of their geographical location.

🔗 https://aws.amazon.com/cloudfront/?did=ft_card2&trk=ft_cloudfront

---

### Amazon Route 53

Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service that translates human-readable domain names, like `example.com`, into machine-readable IP addresses.  It acts as the central nervous system for directing traffic to your applications and resources hosted on AWS and elsewhere. Use cases include registering domain names, configuring DNS routing policies to distribute traffic across multiple application instances or regions for improved performance and reliability, and performing health checks on your application endpoints to automatically reroute traffic away from unhealthy ones. Route 53 also enables you to manage public and private DNS zones for your AWS resources.

🔗 https://aws.amazon.com/route53/?did=ft_card2&trk=ft_route53

<br><br>
## 🔐 Security

### Amazon Cognito

Amazon Cognito is a managed service that provides user sign-up, sign-in, and access control for your web and mobile applications. It allows you to securely manage user identities, authenticate users, and authorize their access to your resources.  Common use cases include enabling users to create accounts and log in to your app, integrating with social identity providers like Google or Facebook for easy sign-in, and controlling access to backend services based on user roles or attributes. Cognito handles the complexities of identity management, making it easier for developers to focus on building their application's core features.

🔗 https://aws.amazon.com/cognito/?did=ft_card2&trk=ft_cognito

---

### AWS Certificate Manager

AWS Certificate Manager (ACM) is a service that simplifies the process of provisioning, managing, and deploying SSL/TLS certificates. It allows you to easily obtain digital certificates from trusted Certificate Authorities (CAs) for free, or import your own. These certificates are crucial for securing your websites, APIs, and other applications by enabling encrypted communication (HTTPS) between clients and servers. ACM integrates seamlessly with various AWS services like Elastic Load Balancing, Amazon CloudFront, and API Gateway, enabling you to apply certificates with just a few clicks. Beyond AWS, ACM can also manage certificates for hybrid cloud and multicloud environments, providing a centralized solution for your security needs across different platforms. This robust management streamlines certificate renewal and deployment, reducing manual effort and potential security risks.

🔗 https://aws.amazon.com/certificate-manager/?did=ft_card2&trk=ft_certmanager

---

### AWS Key Management Service

AWS Key Management Service (KMS) is a fully managed service that makes it easy for you to create and control the encryption keys used to encrypt your data across AWS services and in your applications. KMS simplifies encryption by handling the complex underlying infrastructure, including the secure generation, storage, and management of cryptographic keys. This service is crucial for protecting sensitive data, such as customer information, financial records, and intellectual property, stored in services like Amazon S3, Amazon RDS, and Amazon EBS. By leveraging KMS, developers can easily integrate encryption into their applications without needing extensive cryptographic expertise. Administrators benefit from centralized control and auditing capabilities, ensuring compliance and security policies are met.

🔗 https://aws.amazon.com/kms/?did=ft_card2&trk=ft_kms

---

### AWS Resource Access Manager

AWS Resource Access Manager (RAM) enables you to securely share AWS resources, such as Amazon EC2 instances, Amazon VPC subnets, or AWS Lake Formation data, with other AWS accounts. This is invaluable for centralizing resource management and governance within an organization, allowing different teams or business units to leverage shared infrastructure without duplicating it. For instance, you can share a common set of Amazon Machine Images (AMIs) or a central security logging VPC across multiple accounts. RAM simplifies collaboration and resource utilization by providing a unified way to grant access to resources without needing to copy them, ultimately streamlining operations and reducing costs.

🔗 https://aws.amazon.com/ram/?did=ft_card2&trk=ft_resourceaccess

---

### AWS Security Incident Response

AWS Security Incident Response is a managed service that automates key steps in responding to security threats. It leverages AWS's deep security expertise and advanced tooling to help organizations detect, investigate, and contain security incidents efficiently.  This service is particularly useful for automating the analysis of suspicious activity, orchestrating remediation actions across your AWS environment, and ensuring consistent responses to common threats like unauthorized access, malware infections, or data exfiltration. By providing playbooks and expert guidance, it empowers your security team to act faster and more effectively, minimizing potential damage and reducing the operational burden of incident management.

🔗 https://aws.amazon.com/security-incident-response/?did=ft_card2&trk=ft_security-incident-response

---

### AWS Shield

AWS Shield is a managed Distributed Denial of Service (DDoS) protection service that safeguards applications and networks. It automatically detects and mitigates common and sophisticated DDoS attacks, ensuring the availability of your applications during such events. AWS Shield Standard is automatically enabled for all AWS customers at no additional cost, offering essential protection against common Layer 3 and Layer 4 attacks. For enhanced capabilities, AWS Shield Advanced provides more sophisticated threat detection, real-time visibility into attacks, and expert support from the AWS DDoS Response Team, along with cost protection against usage spikes caused by DDoS events. This service is crucial for businesses running critical applications on AWS, safeguarding them from downtime and potential revenue loss during attacks.

🔗 https://aws.amazon.com/shield/?did=ft_card2&trk=ft_shield

---

### AWS WAF Bot Control

AWS WAF Bot Control automatically protects your web applications from common and pervasive bot traffic, helping to prevent automated abuse like credential stuffing, vulnerability scanning, and content scraping. It distinguishes between benevolent bots, such as search engine crawlers, and malicious bots, allowing you to permit desired bot activity while blocking harmful automation. This is crucial for safeguarding sensitive data, preventing service disruptions, and improving the accuracy of your analytics by filtering out bot-generated noise. By integrating with AWS WAF, Bot Control offers a managed solution to enhance your security posture against bot threats without requiring deep bot management expertise.

🔗 https://aws.amazon.com/waf/features/bot-control/?did=ft_card2&trk=ft_WAFbc

<br><br>
## 📊 Analytics

### Amazon DataZone

Amazon DataZone is a data catalog and governance service that helps organizations easily discover, share, and govern their data, even across different teams and accounts. It acts as a central hub, allowing users to search for available datasets using business terms, understand their lineage and quality, and request access through defined workflows. This streamlines data collaboration and ensures compliance by providing a unified view of data assets with automated policy enforcement. Use cases include enabling data analysts to find relevant datasets for their projects, empowering data scientists to access curated data for machine learning models, and facilitating regulatory compliance by tracking data access and usage. Amazon DataZone simplifies data management for large, complex organizations.

🔗 https://aws.amazon.com/datazone/?did=ft_card2&trk=ft_datazone

---

### Amazon OpenSearch Service

Amazon OpenSearch Service is a fully managed, secure, and cost-effective offering that simplifies operating OpenSearch, an open-source search and analytics suite. It empowers you to build powerful AI-driven applications for search, log analytics, and real-time application monitoring with ease. Use cases include enabling sophisticated site search for e-commerce, analyzing application logs for debugging and performance insights, and creating vector databases for AI-powered similarity search and recommendations. This service handles the complexities of infrastructure management, so you can focus on leveraging its capabilities to gain valuable insights from your data and enhance user experiences.

🔗 https://aws.amazon.com/opensearch-service/?did=ft_card2&trk=ft_opensearch

---

### AWS Glue

AWS Glue is a fully managed, serverless extract, transform, and load (ETL) service that makes it easy to prepare and load your data for analytics. It automates the discovery of data and the creation of catalogs, schemas, and transformations, enabling you to prepare your data for querying and analysis without managing infrastructure. AWS Glue is ideal for use cases such as data warehousing, data lake creation, and migrating data between different AWS services and databases. It offers a cost-effective way to build data pipelines, allowing you to focus on gaining insights from your data rather than the complexities of ETL processes.

🔗 https://aws.amazon.com/glue/?did=ft_card2&trk=ft_glue

<br><br>
## 🧠 AI

### Amazon Q Business

Amazon Q Business is a generative AI-powered assistant designed to integrate generative AI capabilities directly into your business applications and workflows. It connects to your enterprise data sources, such as documents, wikis, and code repositories, to provide relevant, contextualized answers and support various use cases. Imagine employees using it to quickly find information buried in internal documents, get summaries of complex reports, draft emails, generate code snippets, or even troubleshoot technical issues. By leveraging your existing knowledge base, Amazon Q Business helps boost productivity, improve decision-making, and foster innovation across your organization.

🔗 https://aws.amazon.com/q/business/?did=ft_card2&trk=ft_qbusiness

---

### Amazon Q Developer

Amazon Q Developer is a generative AI-powered assistant designed to significantly enhance the software development lifecycle. It helps developers by answering questions about code, generating code snippets and entire functions, and even identifying and fixing bugs.  Use cases include accelerating coding tasks, improving code quality through automated checks and suggestions, and streamlining the debugging process by providing insights and potential solutions.  Furthermore, it can assist with refactoring code, writing unit tests, and explaining complex codebases, ultimately boosting developer productivity and efficiency.

🔗 https://aws.amazon.com/q/developer/?did=ft_card2&trk=ft_q

<br><br>
## 🛠️ Developer Tools

### Amazon CloudWatch

Amazon CloudWatch is a powerful monitoring and observability service for AWS cloud resources and applications. It allows you to collect and track metrics, collect and monitor log files, and set alarms that watch for particular metric thresholds or events. You can use CloudWatch to gain visibility into your application performance, understand resource utilization, and proactively respond to potential issues. Common use cases include tracking EC2 instance CPU utilization, monitoring application logs for errors, setting alarms for high latency in Lambda functions, and visualizing traffic patterns for your Elastic Load Balancers. By providing centralized insights, CloudWatch helps ensure the health, performance, and availability of your cloud infrastructure.

🔗 https://aws.amazon.com/cloudwatch/?did=ft_card2&trk=ft_cloudwatch

---

### Amazon CodeCatalyst

Amazon CodeCatalyst is a cloud-based service that streamlines the entire application development lifecycle, enabling teams to build and deliver software at scale on AWS. It offers an integrated development environment that simplifies setting up, coding, building, testing, and deploying applications. Use cases include rapidly prototyping new features, accelerating the development of microservices, and managing complex CI/CD pipelines for enterprise-grade applications. CodeCatalyst provides pre-built templates and integrations with popular development tools, reducing the operational overhead and allowing developers to focus more on writing code and less on managing infrastructure. This unified platform empowers organizations to improve development velocity and deliver high-quality applications more efficiently.

🔗 https://aws.amazon.com/codecatalyst/?did=ft_card2&trk=ft_codecatalyst

---

### AWS CodeArtifact

AWS CodeArtifact is a fully managed artifact repository service that makes it easy for organizations to securely store, publish, and share software packages used in their development processes. It supports popular package managers like Maven, npm, NuGet, and PyPI, allowing developers to centralize their dependencies and improve build consistency.  CodeArtifact can be used to store internal libraries, manage open-source dependencies, and implement secure distribution of proprietary code. By integrating with AWS Identity and Access Management (IAM), it provides fine-grained access control, and its scalable nature ensures it can handle the demands of any project size.

🔗 https://aws.amazon.com/codeartifact/?did=ft_card2&trk=ft_codeartifact

---

### AWS CodeBuild

AWS CodeBuild is a fully managed continuous integration service that compiles source code, runs tests, and deploys code artifacts. It eliminates the need for you to provision, manage, and scale your own build servers. Developers can use CodeBuild to automate the build and test phases of their software development lifecycle, enabling them to deliver code changes more frequently and reliably. Common use cases include setting up automated builds for applications written in various languages like Java, Node.js, Python, and .NET, and integrating it into CI/CD pipelines to automatically build and test code upon every commit. This allows for faster feedback loops and higher quality software releases.

🔗 https://aws.amazon.com/codebuild/?did=ft_card2&trk=ft_codebuild

---

### AWS CodePipeline

AWS CodePipeline automates your release pipelines for fast and reliable application and infrastructure updates. It orchestrates a series of custom or AWS-integrated services, such as code compilation, testing, and deployment, allowing you to model your release process. This service is invaluable for implementing continuous integration and continuous delivery (CI/CD) workflows, enabling developers to get changes into the hands of users quickly and safely. Common use cases include deploying web applications, microservices, and infrastructure changes, ensuring that every code commit can lead to a new, tested release. CodePipeline integrates with services like AWS CodeCommit, AWS CodeBuild, and AWS CodeDeploy to provide a fully managed, flexible, and visual pipeline.

🔗 https://aws.amazon.com/codepipeline/?did=ft_card2&trk=ft_codepipeline

---

### AWS X-Ray

AWS X-Ray is a service that helps developers analyze and debug distributed applications, such as those built using microservices. It traces requests as they travel through your application, providing an end-to-end view of how components are interacting and where performance bottlenecks or errors might be occurring.  You can use X-Ray to understand request flows, identify latency issues, pinpoint faulty service calls, and optimize application performance. It's particularly useful for complex applications where tracking issues across multiple services can be challenging, enabling you to quickly diagnose and resolve problems.

🔗 https://aws.amazon.com/xray/?did=ft_card2&trk=ft_xray

<br><br>
## 🏛️ Management & Governance

### Amazon Managed Service for Prometheus

Amazon Managed Service for Prometheus is a fully managed Prometheus-compatible service designed to monitor and provide alerts for your containerized applications, offering a scalable and highly available solution for operational visibility. It allows you to collect, store, and query metrics from your applications and infrastructure, enabling you to identify performance bottlenecks, troubleshoot issues, and ensure the health of your deployments. This service is particularly useful for organizations running applications on Amazon Elastic Kubernetes Service (EKS) or other Kubernetes environments, as it seamlessly integrates with the Prometheus ecosystem. Use cases include real-time performance monitoring, capacity planning, anomaly detection, and setting up automated alerts to proactively address potential problems before they impact users.

🔗 https://aws.amazon.com/prometheus/?did=ft_card2&trk=ft_msfp

---

### AWS Budgets

AWS Budgets helps you proactively manage your AWS costs and usage. It enables you to set custom budgets for services, projects, or accounts, and receive alerts when your spending or projected spending exceeds, or is forecasted to exceed, your budgeted amount.  This is crucial for optimizing cloud expenditure, preventing unexpected bills, and making informed decisions about resource allocation.  For example, you can set a budget for your Amazon S3 storage, or for a specific development team's EC2 instances.  You can also track your cost and usage trends against your budget, providing valuable insights for financial planning and cost control.

🔗 https://aws.amazon.com/aws-cost-management/aws-budgets/?did=ft_card2&trk=ft_budgets

---

### AWS CloudFormation

AWS CloudFormation allows you to define and manage your AWS infrastructure using code, treating your resources like software.  You create templates that describe the AWS resources needed, such as servers, databases, and networks, and CloudFormation provisions and configures them accordingly. This enables you to automate infrastructure deployments, ensuring consistency and repeatability across environments, which is invaluable for disaster recovery and setting up development or testing sandboxes. By versioning your infrastructure as code, you gain improved traceability, can easily roll back changes, and simplify troubleshooting by understanding the intended state of your resources.

🔗 https://aws.amazon.com/cloudformation/?did=ft_card2&trk=ft_cloudformation

---

### AWS CloudTrail

AWS CloudTrail is a service that continuously records and monitors actions taken by users and services within your AWS account. It captures API calls made to your AWS infrastructure, providing a detailed audit trail of events. This allows you to track who did what, when, and from where within your AWS environment. CloudTrail is essential for security analysis, as it helps detect anomalous activity, troubleshoot operational issues by reviewing recent API calls, and ensure compliance with regulatory requirements. By logging and retaining this account activity, you gain visibility and control over your AWS resources, enabling you to identify potential misconfigurations or unauthorized access.

🔗 https://aws.amazon.com/cloudtrail/?did=ft_card2&trk=ft_cloudtrail

---

### AWS Control Tower

AWS Control Tower automates the setup of a secure, multi-account AWS environment, acting as your central point for governance. It establishes a well-architected "landing zone" with pre-configured security and compliance guardrails, simplifying the management of numerous AWS accounts. This is ideal for organizations that need to scale their AWS usage while maintaining strong governance, such as companies with multiple departments or projects, or those adopting a robust security posture from the outset. By enforcing policies and providing visibility across your accounts, Control Tower helps you ensure compliance and manage costs effectively as your AWS footprint grows.

🔗 https://aws.amazon.com/controltower/?did=ft_card2&trk=ft_controltower

---

### AWS License Manager

AWS License Manager helps you proactively manage, discover, and report on third-party software license usage across your AWS and on-premises environments. It allows you to set granular licensing rules, preventing unexpected costs and ensuring compliance by tracking installations and usage against your agreements. For instance, you can use it to enforce limits on the number of software instances, prevent installation on specific instance types, or track licenses associated with specific projects. This is particularly useful for organizations with complex licensing agreements for software like Windows Server, SQL Server, or commercial applications, enabling better cost optimization and reducing audit risks.

🔗 https://aws.amazon.com/license-manager/?did=ft_card2&trk=ft_license-manager

---

### AWS re:Post

AWS re:Post is a community-driven, questions-and-answers service designed to help AWS customers overcome technical challenges. It provides a platform for users to ask questions about AWS services and receive answers from a global community of AWS experts, partners, and fellow users. This service is invaluable for troubleshooting complex issues, understanding best practices, or exploring innovative solutions for your AWS deployments. Whether you're seeking guidance on migrating workloads, optimizing performance, or implementing new features, re:Post offers a collaborative space to find the knowledge you need to succeed with AWS.

🔗 https://www.repost.aws/?did=ft_card2&trk=ft_repost

---

### AWS Resource Explorer

AWS Resource Explorer is a service designed to simplify resource discovery and search across your entire AWS environment. It aggregates resource information from multiple AWS Regions, allowing you to quickly locate specific resources like EC2 instances, S3 buckets, or RDS databases using familiar search terms. This is invaluable for tasks such as auditing your cloud footprint, troubleshooting issues by swiftly identifying affected resources, or managing your infrastructure more efficiently by having a central view of your assets. Resource Explorer helps you avoid manual searching across different consoles and regions, saving time and reducing operational overhead.

🔗 https://aws.amazon.com/resourceexplorer/?did=ft_card2&trk=ft_resourceexplorer

---

### AWS Systems Manager

AWS Systems Manager is a powerful service that provides a unified interface to manage your AWS infrastructure. It centralizes operational data, allowing you to monitor and control your EC2 instances, on-premises servers, and virtual machines from a single pane of glass. You can leverage Systems Manager to automate repetitive operational tasks like patching, configuration management, and running commands remotely. It also helps troubleshoot issues by gathering system logs and inventory. This enables you to maintain a secure and compliant environment, reduce operational overhead, and improve the efficiency of your IT operations across your entire AWS estate.

🔗 https://aws.amazon.com/systems-manager/?did=ft_card2&trk=ft_systemsmanager

<br><br>
## ✈️ Migration

### AWS Application Migration Service

AWS Application Migration Service (AWS MGN) is a cloud migration service designed to simplify and expedite the migration of your on-premises applications to AWS. It automates the replication of your servers, enabling you to quickly and cost-effectively move applications to the cloud with minimal disruption.  AWS MGN is ideal for a wide range of scenarios, including lift-and-shift migrations, disaster recovery solutions, data center consolidations, and modernizing legacy systems. By leveraging continuous, block-level replication, it ensures that your data is always up-to-date, minimizing cutover downtime and accelerating your cloud journey.

🔗 https://aws.amazon.com/application-migration-service/?did=ft_card2&trk=ft_appmigration

---

### AWS Service Catalog

AWS Service Catalog allows organizations to create and manage a curated catalog of IT services, pre-approved for use on AWS. This ensures compliance and governance by offering users standardized, deployable resources like pre-configured EC2 instances, RDS databases, or even entire application stacks. IT administrators can define templates, pricing, and access controls, empowering end-users to provision approved services quickly and confidently through a self-service portal. This is particularly useful for development teams needing rapid access to standardized environments, or for compliance-sensitive industries requiring strict oversight of AWS deployments. Ultimately, Service Catalog streamlines IT provisioning, reduces operational overhead, and enhances security posture.

🔗 https://aws.amazon.com/servicecatalog/?did=ft_card2&trk=ft_servicecatalog

---

### AWS Transform

AWS Transform is the first agentic AI service designed to accelerate the modernization of diverse IT environments. It intelligently analyzes and refactors legacy applications and infrastructure, enabling organizations to migrate from Windows servers, mainframes, and VMware platforms to modern, cloud-native architectures on AWS. This service facilitates faster application migration by automating code analysis, data conversion, and refactoring tasks, significantly reducing manual effort and time. Use cases include modernizing core business applications, migrating complex mainframe workloads, and transitioning virtualized environments to scalable cloud solutions, ultimately improving agility, reducing costs, and unlocking new capabilities.

🔗 https://aws.amazon.com/transform/?did=ft_card2&trk=ft_transform

---

### Migration Evaluator

AWS Migration Evaluator is a free service that allows businesses to quickly estimate the potential cost savings of migrating their on-premises IT infrastructure to Amazon Web Services. By analyzing your existing environment, it generates detailed reports projecting your AWS spending based on your current workloads and resource utilization. This enables informed decision-making for cloud migration strategies, helping organizations understand the financial benefits and plan their cloud journey effectively. Use cases include validating the business case for migration, comparing on-premises costs with AWS projections, and forecasting future cloud expenditures.

🔗 https://aws.amazon.com/migration-evaluator/?did=ft_card2&trk=ft_migeval

<br><br>

   
     
   ## Related: Always Free tiers in other clouds
   
   🟦 Microsoft Azure Always Free
   https://zenn.dev/good_sleeper/articles/azure-always-free-en
   
   