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

AWS Lambda is a serverless compute service that lets you run code in response to events without provisioning or managing servers. You simply upload your code, and Lambda handles the rest, automatically scaling your application by running code in response to each trigger. Common use cases include building event-driven architectures, processing data streams, running background tasks, and powering web applications where you need to execute code on demand. It's ideal for applications that process data in real-time or respond to changes in AWS services, offering a cost-effective solution as you only pay for the compute time you consume.

🔗 https://aws.amazon.com/lambda/?did=ft_card2&trk=ft_lambda

<br><br>
## 🧱 Database

### Amazon Aurora

Amazon Aurora is a high-performance, fully managed relational database service that is compatible with MySQL and PostgreSQL. It offers significantly faster performance and greater availability than standard MySQL and PostgreSQL databases, making it ideal for demanding, mission-critical applications. Aurora is well-suited for various use cases, including large-scale transactional systems, e-commerce platforms, and applications requiring continuous uptime and rapid scaling. Its serverless option further simplifies management by automatically adjusting compute and storage capacity based on application needs, eliminating the need for manual provisioning and ongoing administration, thus allowing developers to focus on building applications rather than managing infrastructure.

🔗 https://aws.amazon.com/rds/aurora/

---

### Amazon SimpleDB

Amazon SimpleDB is a fully managed NoSQL database service that simplifies data management by handling all administrative tasks for you. It's ideal for applications needing a flexible, scalable, and highly available data store without the complexities of traditional databases. Use cases include storing metadata for applications, managing product catalogs, tracking user preferences, and enabling simple data synchronization across distributed systems. SimpleDB excels when you need a schemaless approach, allowing you to store and query unstructured or semi-structured data efficiently and cost-effectively, especially for workloads that don't require complex relational queries or ACID transactions.

🔗 https://aws.amazon.com/simpledb/?did=ft_card2&trk=ft_simpledb

<br><br>
## 🧩 Application Integration

### Amazon DynamoDB

Amazon DynamoDB is a fully managed, serverless NoSQL database service offering single-digit millisecond performance at any scale. It provides a key-value and document data model, making it ideal for applications requiring low-latency data access and high throughput, such as web and mobile apps, gaming, IoT devices, and real-time bidding. Its serverless nature means you don't manage servers, and it automatically scales to handle fluctuating workloads, ensuring your applications remain responsive and reliable without manual intervention. This allows developers to focus on building innovative features rather than managing database infrastructure.

🔗 https://aws.amazon.com/dynamodb/?did=ft_card2&trk=ft_dynamodb

---

### Amazon EventBridge

Amazon EventBridge is a serverless event bus service that enables you to build event-driven applications by connecting your applications with data from a variety of sources. It acts as a central hub for routing events, allowing different AWS services, custom applications, and SaaS partners to publish and subscribe to events without direct integration. Use cases include triggering AWS Lambda functions in response to database changes, synchronizing data between different services, automating IT tasks, and building sophisticated workflows by chaining events. EventBridge simplifies the creation of scalable, resilient, and reactive systems by decoupling producers and consumers of events.

🔗 https://aws.amazon.com/eventbridge/?did=ft_card2&trk=ft_eventbridge

---

### Amazon SNS

Amazon Simple Notification Service (SNS) is a fully managed, scalable, and highly available publish/subscribe messaging service. It enables you to decouple and scale microservices, distributed systems, and serverless applications by allowing publishers to send messages to multiple subscribers simultaneously. Use cases include sending real-time notifications to users via SMS, email, or mobile push, as well as triggering automated workflows, fan-out messages for system integration, and alerting for critical events. SNS simplifies building event-driven architectures and ensures that messages are reliably delivered to all interested recipients.

🔗 https://aws.amazon.com/sns/?did=ft_card2&trk=ft_sns

---

### Amazon SQS

Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. It acts as a buffer, storing messages as they travel between different components of an application, preventing data loss and allowing services to process messages at their own pace. This is invaluable for use cases like decoupling web servers from background processing tasks, managing asynchronous workflows, and enabling communication between microservices. SQS automatically scales to handle any volume of messages, ensuring high availability and durability so your applications remain responsive and reliable.

🔗 https://aws.amazon.com/sqs/?did=ft_card2&trk=ft_sqs

---

### Amazon SWF

Amazon Simple Workflow Service (SWF) is a distributed task coordination and state management service designed for building scalable and resilient cloud applications. It helps developers orchestrate complex workflows composed of multiple steps, ensuring each step completes reliably before proceeding to the next. SWF manages the state of these workflows, tracks the progress of individual tasks, and handles retries and error handling automatically. Common use cases include processing orders, managing long-running background jobs, orchestrating microservices, and building complex data processing pipelines where reliable task sequencing and state persistence are crucial for success.

🔗 https://aws.amazon.com/swf/?did=ft_card2&trk=ft_swf

---

### AWS Step Functions

AWS Step Functions is a serverless orchestration service that coordinates distributed applications and microservices using visual workflows. It enables you to build robust applications by defining sequences of tasks, branching logic, parallel execution, and error handling in a declarative, state-machine-based approach. Common use cases include automating IT processes like user onboarding or software deployment, building complex data processing pipelines, orchestrating API calls, and creating long-running business process workflows. By managing the state and transitions between your application components, Step Functions simplifies the development and maintenance of distributed systems, making them more resilient and easier to debug.

🔗 https://aws.amazon.com/step-functions/?did=ft_card2&trk=ft_stepfunctions

<br><br>
## 🌐 Networking

### Amazon CloudFront

Amazon CloudFront is a content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to customers globally with low latency and high transfer speeds. It acts as a worldwide edge network, caching content at locations closer to your users. This means when a user requests your content, CloudFront serves it from the nearest edge location instead of your origin server, significantly reducing loading times and improving the user experience. CloudFront is ideal for distributing static assets like images and CSS files, streaming video on demand or live, and accelerating dynamic content delivery. It also provides DDoS mitigation and TLS encryption, enhancing security for your distributed content.

🔗 https://aws.amazon.com/cloudfront/?did=ft_card2&trk=ft_cloudfront

---

### Amazon Route 53

Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service that translates human-readable domain names, like `www.example.com`, into machine-readable IP addresses, enabling users to connect to applications and resources. It acts as the central hub for managing your domain names, routing internet traffic to them, and ensuring high availability and performance. Common use cases include registering new domain names, transferring existing ones, creating and managing DNS records to direct traffic to AWS resources like EC2 instances, S3 buckets, and Elastic Load Balancers, as well as to non-AWS resources. Route 53 also provides health checking for your resources, automatically rerouting traffic away from unhealthy endpoints to maintain application availability.

🔗 https://aws.amazon.com/route53/?did=ft_card2&trk=ft_route53

<br><br>
## 🔐 Security

### Amazon Cognito

Amazon Cognito is a managed service that provides secure user sign-up, sign-in, and access control for your web and mobile applications. It enables you to easily integrate user identity management and authorization without managing your own identity infrastructure. Use cases include building custom user directories for applications, federating sign-in with social identity providers like Google or Facebook, and securing API access with temporary AWS credentials. Cognito handles the complexities of user registration, password management, multi-factor authentication, and secure token generation, allowing developers to focus on their application's core functionality.

🔗 https://aws.amazon.com/cognito/?did=ft_card2&trk=ft_cognito

---

### AWS Certificate Manager

AWS Certificate Manager (ACM) simplifies the process of provisioning, deploying, and managing SSL/TLS certificates across your AWS resources and even on-premises or multicloud environments.  You can easily request public or import private certificates, which ACM then automatically renews before expiration, eliminating manual renewal headaches. ACM seamlessly integrates with other AWS services like Elastic Load Balancing, Amazon CloudFront, and API Gateway to secure web traffic, protect APIs, and ensure data in transit is encrypted. This frees you to focus on your applications rather than the complexities of certificate lifecycle management.

🔗 https://aws.amazon.com/certificate-manager/?did=ft_card2&trk=ft_certmanager

---

### AWS Key Management Service

AWS Key Management Service (KMS) is a managed service that simplifies encryption by centralizing the creation, management, and use of cryptographic keys. It allows you to encrypt sensitive data across various AWS services and your applications with robust administrative controls. KMS handles the complexities of key management, including secure storage, rotation, and access control, ensuring your data remains protected. Common use cases include encrypting data stored in Amazon S3, RDS databases, EBS volumes, and sensitive information within applications. By leveraging KMS, you can meet compliance requirements and maintain strong security postures for your data without managing your own hardware security modules or complex encryption infrastructure.

🔗 https://aws.amazon.com/kms/?did=ft_card2&trk=ft_kms

---

### AWS Resource Access Manager

AWS Resource Access Manager (RAM) allows you to securely share AWS resources, such as Amazon VPC subnets, AWS License Manager licenses, or AWS Systems Manager Parameter Store parameters, with other AWS accounts. This is particularly useful for centralizing resource management and sharing common infrastructure or services across your organization without duplicating them. For instance, you can share a central security group with multiple development teams, or share a shared services VPC with various business units, promoting efficiency and consistency. RAM simplifies cross-account access, eliminating the need for complex replication or manual permission management, thereby enhancing security and operational control.

🔗 https://aws.amazon.com/ram/?did=ft_card2&trk=ft_resourceaccess

---

### AWS Security Incident Response

AWS Security Incident Response is a managed service designed to help organizations automate and streamline their response to security incidents. It provides guided playbooks and expert assistance to quickly detect, investigate, and remediate threats across your AWS environment. This service is invaluable for use cases such as responding to compromised credentials, detecting unauthorized access, and mitigating denial-of-service attacks, enabling faster containment and recovery. By leveraging automation and AWS security expertise, it significantly reduces the time and effort required to manage security incidents, ensuring business continuity and protecting your data.

🔗 https://aws.amazon.com/security-incident-response/?did=ft_card2&trk=ft_security-incident-response

---

### AWS Shield

AWS Shield is a managed Distributed Denial of Service (DDoS) protection service that safeguards your AWS applications and networks from these malicious attacks. It automatically detects and mitigates DDoS threats, ensuring the availability and resilience of your web applications, APIs, and other network resources. For instance, it's crucial for e-commerce sites experiencing traffic spikes during sales events, gaming platforms needing to prevent service disruptions, or financial services needing to maintain uninterrupted operations. AWS Shield offers two tiers: Standard, which provides always-on detection and automatic inline mitigations against common DDoS attacks, and Advanced, which offers enhanced protection, detailed visibility into attacks, and access to the AWS DDoS Response Team for complex incidents.

🔗 https://aws.amazon.com/shield/?did=ft_card2&trk=ft_shield

---

### AWS WAF Bot Control

AWS WAF Bot Control automatically identifies and mitigates common and pervasive bots before they reach your web applications. It helps protect against a wide range of malicious bot activity, from content scraping and credential stuffing to vulnerability scanning and unauthorized API access. This service offers managed rule sets that are continuously updated to counter evolving bot threats, allowing you to focus on your core business logic instead of manual bot mitigation. Whether you need to safeguard e-commerce sites from fake orders, prevent DDoS attacks by botnets, or protect sensitive data from unauthorized access, AWS WAF Bot Control provides a powerful and efficient defense.

🔗 https://aws.amazon.com/waf/features/bot-control/?did=ft_card2&trk=ft_WAFbc

<br><br>
## 📊 Analytics

### Amazon DataZone

Amazon DataZone is a data management service that helps you easily discover, catalog, and govern your data across your entire organization. It breaks down data silos by enabling seamless data sharing and collaboration between different teams and departments, even those using separate AWS accounts or on-premises environments. Use cases include democratizing access to data for analytics and machine learning, ensuring compliance with data regulations by managing access and usage, and streamlining data operations for data engineers and analysts. With built-in governance, Amazon DataZone provides a centralized control plane to enforce policies, track data lineage, and manage data access, making it simpler and safer to leverage your data assets.

🔗 https://aws.amazon.com/datazone/?did=ft_card2&trk=ft_datazone

---

### Amazon OpenSearch Service

Amazon OpenSearch Service is a fully managed offering that simplifies the deployment, operation, and scaling of OpenSearch, a popular open-source search and analytics suite. It empowers users to build powerful AI-driven search experiences, gain deep insights from their data through log analytics and observability solutions, and leverage vector database capabilities for advanced machine learning applications. Common use cases include real-time application monitoring, log analysis, website search, and powering recommendation engines. The service handles the heavy lifting of infrastructure management, security, and performance optimization, allowing developers to focus on building innovative applications rather than managing complex clusters.

🔗 https://aws.amazon.com/opensearch-service/?did=ft_card2&trk=ft_opensearch

---

### AWS Glue

AWS Glue is a fully managed extract, transform, and load (ETL) service that makes it easy to prepare and load data for analytics. It automates the difficult upfront parts of data preparation, including discovering data, transforming it, and loading it into target data stores like Amazon S3 or Amazon Redshift. You can use AWS Glue to build and execute ETL jobs for a wide variety of use cases, such as migrating data to Amazon S3, populating data warehouses, enabling machine learning model training, and performing data cleansing for reporting and analytics. Its serverless nature means you don't need to provision or manage infrastructure, and you only pay for the resources consumed during job execution, making it a cost-effective solution.

🔗 https://aws.amazon.com/glue/?did=ft_card2&trk=ft_glue

<br><br>
## 🧠 AI

### Amazon Q Business

Amazon Q Business is an AI-powered assistant designed to enhance productivity within your organization by harnessing the power of generative AI. It integrates with your existing business data and applications, allowing employees to ask natural language questions and receive immediate, accurate answers drawn from your company's knowledge base. This enables a wide range of use cases, such as quickly finding information in lengthy documents, summarizing complex reports, generating code snippets, resolving customer queries, and onboarding new employees more efficiently. By providing contextual and relevant insights, Amazon Q Business helps streamline workflows and empowers your workforce to make faster, more informed decisions.

🔗 https://aws.amazon.com/q/business/?did=ft_card2&trk=ft_qbusiness

---

### Amazon Q Developer

Amazon Q Developer is a generative AI-powered assistant designed to significantly enhance software development workflows. It helps developers by answering questions about code, generating code snippets, and providing explanations for complex code.  Use cases include debugging, code refactoring, writing unit tests, and translating code between languages.  Amazon Q Developer can analyze your codebase to offer context-aware suggestions, making it a powerful tool for improving productivity and code quality. It aims to accelerate the entire software development lifecycle by offering intelligent assistance at every stage.

🔗 https://aws.amazon.com/q/developer/?did=ft_card2&trk=ft_q

<br><br>
## 🛠️ Developer Tools

### Amazon CloudWatch

Amazon CloudWatch is a comprehensive monitoring and observability service for AWS cloud resources and applications. It collects and tracks metrics, collects and monitors log files, and sets alarms to automatically respond to changes in your AWS resources. You can use CloudWatch to gain visibility into application performance, identify and diagnose issues, and optimize resource utilization. Common use cases include monitoring CPU utilization of EC2 instances, tracking application error rates from logs, setting alarms for low disk space, and visualizing operational dashboards to understand the health of your entire cloud environment. CloudWatch helps ensure your applications are available, performant, and cost-effective.

🔗 https://aws.amazon.com/cloudwatch/?did=ft_card2&trk=ft_cloudwatch

---

### Amazon CodeCatalyst

Amazon CodeCatalyst is a cloud-based, integrated development environment that simplifies and accelerates application development and delivery on AWS. It provides a unified experience for managing the entire software development lifecycle, from code to deployment, enabling developers to build, test, and deploy applications faster and more efficiently. CodeCatalyst is ideal for teams looking to streamline CI/CD pipelines, adopt DevOps practices, and collaborate seamlessly on AWS projects. Its intuitive interface and pre-built integrations reduce setup time and complexity, allowing developers to focus on writing code and delivering value. Whether building new applications or modernizing existing ones, CodeCatalyst empowers organizations to scale their development efforts and achieve faster time-to-market.

🔗 https://aws.amazon.com/codecatalyst/?did=ft_card2&trk=ft_codecatalyst

---

### AWS CodeArtifact

AWS CodeArtifact is a fully managed artifact repository service that makes it easy for organizations to securely store, publish, and share software packages used in their development processes. It supports various popular package formats like npm, PyPI, Maven, and NuGet, acting as a central hub for all your dependencies. This is particularly useful for teams looking to manage internal libraries, control external dependency versions, and improve build times by caching frequently used packages. By providing fine-grained access control and integration with AWS Identity and Access Management, CodeArtifact ensures your software supply chain remains secure and compliant.

🔗 https://aws.amazon.com/codeartifact/?did=ft_card2&trk=ft_codeartifact

---

### AWS CodeBuild

AWS CodeBuild is a fully managed continuous integration service that compiles source code, runs tests, and deploys applications. It eliminates the need for you to provision, manage, and scale your own build servers. CodeBuild can be used to automate the build and test phases of your software development lifecycle, ensuring that your code is always in a deployable state. It integrates seamlessly with other AWS services like CodeCommit, CodePipeline, and S3, streamlining your development workflow from code commit to deployment. Whether you're building mobile apps, web applications, or microservices, CodeBuild provides a reliable and scalable solution for your continuous integration needs.

🔗 https://aws.amazon.com/codebuild/?did=ft_card2&trk=ft_codebuild

---

### AWS CodePipeline

AWS CodePipeline is a fully managed continuous delivery service that automates your release pipelines for fast and reliable application and infrastructure updates. It enables you to model, visualize, and automate the steps required to release your software, from code commit to production.  Use cases include automating application builds, running tests, and deploying to various AWS environments like Amazon EC2 or AWS Lambda, ensuring code changes are consistently and efficiently delivered to users. CodePipeline integrates seamlessly with AWS developer tools such as CodeCommit, CodeBuild, and CodeDeploy, as well as popular third-party services, to orchestrate a complete software release workflow.

🔗 https://aws.amazon.com/codepipeline/?did=ft_card2&trk=ft_codepipeline

---

### AWS X-Ray

AWS X-Ray is a service that helps you analyze and debug distributed applications, such as those built using microservices. It traces requests as they travel through your application, providing an end-to-end view of request flows and identifying performance bottlenecks and errors. You can use X-Ray to understand how your application is performing, pinpoint the root cause of issues, and optimize code. Common use cases include debugging performance issues in APIs and microservices, identifying latency in distributed systems, and understanding the impact of downstream service failures on your application's overall performance.

🔗 https://aws.amazon.com/xray/?did=ft_card2&trk=ft_xray

<br><br>
## 🏛️ Management & Governance

### Amazon Managed Service for Prometheus

Amazon Managed Service for Prometheus (AMP) is a fully managed, Prometheus-compatible service that allows you to monitor and alert on your containerized applications and services at scale. It simplifies the operational overhead of running Prometheus by automatically provisioning, configuring, and managing the underlying infrastructure, including highly available storage and ingestion endpoints. AMP is ideal for use cases such as real-time application performance monitoring, identifying and diagnosing performance bottlenecks, and setting up automated alerts to notify teams of critical issues before they impact users. Developers and operators can leverage familiar Prometheus query language (PromQL) to analyze metrics and gain deep insights into their distributed systems, ensuring the health and reliability of their applications running on services like Amazon Elastic Kubernetes Service (EKS) and Amazon Elastic Container Service (ECS).

🔗 https://aws.amazon.com/prometheus/?did=ft_card2&trk=ft_msfp

---

### AWS Budgets

AWS Budgets helps you proactively manage your AWS costs and usage by providing a flexible way to set custom budgets. You can track your spending against these budgets and receive alerts when your costs or usage exceed or are forecasted to exceed, the defined thresholds, allowing for timely intervention. Use cases include setting monthly cost limits for specific services like EC2 or S3, monitoring data transfer costs to prevent unexpected charges, or forecasting future spending based on historical trends to better plan your financial resources. This enables better cost optimization and prevents budget overruns by offering granular control and real-time insights into your AWS expenditure.

🔗 https://aws.amazon.com/aws-cost-management/aws-budgets/?did=ft_card2&trk=ft_budgets

---

### AWS CloudFormation

AWS CloudFormation is a service that allows you to model and provision your AWS and third-party application resources using a declarative template.  You can define your entire infrastructure, from EC2 instances and VPCs to databases and load balancers, in a simple text file. This enables you to treat your infrastructure as code, facilitating consistent deployments, automating setup, and making it easier to manage and reproduce environments. CloudFormation is invaluable for building reproducible application stacks, managing complex deployments, disaster recovery planning, and ensuring configuration drift is minimized across your cloud resources.

🔗 https://aws.amazon.com/cloudformation/?did=ft_card2&trk=ft_cloudformation

---

### AWS CloudTrail

AWS CloudTrail records API calls and related events made by users, roles, or AWS services within your AWS account, providing a comprehensive history of actions. This logging service is crucial for security analysis, troubleshooting, and compliance, allowing you to track who did what, when, and from where across your AWS infrastructure. Use cases include auditing user activity, detecting suspicious behavior, troubleshooting operational issues, and demonstrating compliance with regulatory requirements by maintaining a persistent log of all configuration changes and resource operations. CloudTrail enables you to understand the changes made to your AWS resources, ensuring accountability and improving the overall security posture of your cloud environment.

🔗 https://aws.amazon.com/cloudtrail/?did=ft_card2&trk=ft_cloudtrail

---

### AWS Control Tower

AWS Control Tower is a service that automates the setup and governance of a secure, multi-account AWS environment. It establishes a landing zone, which is a well-architected starting point for your AWS accounts, and provides guardrails to enforce policies across your organization. This allows you to easily provision new AWS accounts that adhere to your compliance and security requirements. Common use cases include creating segregated environments for different teams or projects, ensuring compliance with industry regulations like HIPAA or PCI DSS, and centrally managing security policies and configurations. Control Tower simplifies the complex task of managing multiple AWS accounts, enabling you to focus on building your applications rather than on infrastructure setup and governance.

🔗 https://aws.amazon.com/controltower/?did=ft_card2&trk=ft_controltower

---

### AWS License Manager

AWS License Manager helps you govern your software licenses across AWS and on-premises, ensuring compliance and controlling costs. It allows you to set granular rules to discover your existing software installations, track their usage, and proactively identify any license violations. This is crucial for managing licenses from vendors like Microsoft, Oracle, and SAP, preventing unexpected audits and overspending. By centralizing license inventory and enforcing usage policies, License Manager empowers organizations to optimize their software spend and maintain a clear understanding of their licensing posture.

🔗 https://aws.amazon.com/license-manager/?did=ft_card2&trk=ft_license-manager

---

### AWS re:Post

AWS re:Post is a community-driven Q&A service designed to help AWS customers overcome technical challenges. It serves as a platform where users can ask questions about AWS services, architectures, and best practices, and receive answers from AWS experts, partners, and fellow users.  Common use cases include troubleshooting specific errors, seeking guidance on designing scalable and cost-effective solutions, understanding complex AWS features, and finding solutions to integration issues.  By fostering collaboration and knowledge sharing, re:Post empowers the AWS community to learn, innovate, and resolve technical roadblocks efficiently.

🔗 https://www.repost.aws/?did=ft_card2&trk=ft_repost

---

### AWS Resource Explorer

AWS Resource Explorer helps you quickly find and discover your AWS resources across different regions. It acts as a central search bar, allowing you to locate resources like EC2 instances, S3 buckets, or RDS databases by name, tag, or other attributes, even if they are in separate accounts or regions. This is particularly useful for managing complex environments where resources are distributed, troubleshooting issues by pinpointing affected resources, or simply for gaining a comprehensive overview of your AWS inventory. By centralizing resource visibility, Resource Explorer streamlines operational tasks and improves overall cloud governance.

🔗 https://aws.amazon.com/resourceexplorer/?did=ft_card2&trk=ft_resourceexplorer

---

### AWS Systems Manager

AWS Systems Manager is a service that provides a centralized console to view and control your AWS infrastructure. It helps you automate operational tasks and gain visibility into your resources across multiple AWS accounts and regions.  You can use Systems Manager for patch management to ensure your instances are up-to-date, for inventory management to track your resource configurations, and for running commands or automating maintenance like instance restarts or software installations. It also enables you to manage sensitive information like passwords and API keys securely with Parameter Store and Secrets Manager, streamlining your operational workflows and improving security posture.

🔗 https://aws.amazon.com/systems-manager/?did=ft_card2&trk=ft_systemsmanager

<br><br>
## ✈️ Migration

### AWS Application Migration Service

AWS Application Migration Service (AWS MGN) simplifies and accelerates your journey to the cloud by automating the migration of your on-premises servers and virtual machines to AWS. It offers a highly automated lift-and-shift approach, converting your existing infrastructure with minimal downtime. This makes it ideal for migrating diverse workloads, including legacy applications, databases, and entire data centers, to take advantage of AWS's scalability, reliability, and cost-effectiveness. Whether you're looking to modernize your IT infrastructure, improve disaster recovery capabilities, or consolidate data centers, AWS MGN streamlines the process, reducing manual effort and associated costs.

🔗 https://aws.amazon.com/application-migration-service/?did=ft_card2&trk=ft_appmigration

---

### AWS Service Catalog

AWS Service Catalog allows organizations to create and manage a curated list of IT services, including applications, infrastructure, and software, that are approved for use on AWS. This ensures compliance, cost control, and consistency by providing pre-approved, standardized deployment templates.  For example, development teams can easily provision compliant development environments, and IT administrators can rapidly deploy standardized web application stacks without needing to manually configure every component.  It empowers users to quickly find and launch approved technology services, while giving IT governance the assurance that everything deployed meets organizational standards.

🔗 https://aws.amazon.com/servicecatalog/?did=ft_card2&trk=ft_servicecatalog

---

### AWS Transform

AWS Transform is a groundbreaking agentic AI service designed to dramatically accelerate the modernization of complex IT environments. It automates the migration and transformation of legacy systems, including Windows applications, mainframe code, and VMware infrastructure, to modern cloud-native architectures on AWS.  This service empowers organizations to overcome technical debt and unlock the agility and scalability of the cloud. Key use cases include refactoring monolithic applications into microservices, migrating critical business logic from mainframes to cloud platforms, and re-platforming virtualized environments for enhanced efficiency and cost savings, ultimately enabling faster innovation and reduced operational overhead.

🔗 https://aws.amazon.com/transform/?did=ft_card2&trk=ft_transform

---

### Migration Evaluator

Migration Evaluator is an AWS service that helps you quickly understand the potential cost savings of migrating your on-premises infrastructure to the cloud. By analyzing your existing hardware and software inventory, it generates detailed reports projecting your future AWS spending, factoring in compute, storage, and networking. This allows you to make informed decisions about your cloud migration strategy, identify optimization opportunities, and build a robust business case for moving to AWS. It's particularly useful for organizations planning large-scale migrations, seeking to validate cost assumptions, or needing to present a clear financial outlook to stakeholders.

🔗 https://aws.amazon.com/migration-evaluator/?did=ft_card2&trk=ft_migeval

<br><br>

   
     
   ## Related: Always Free tiers in other clouds
   
   🟦 Microsoft Azure Always Free
   https://zenn.dev/good_sleeper/articles/azure-always-free-en
   
   