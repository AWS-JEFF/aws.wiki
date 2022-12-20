CLOUD COMPUTING - ON-DEMAND DELIVERY OF COMPUTE, DATABASE STORAGE, APPLICATION AND OTHER IT RESOURCES THROUGH INTERNET

AWS COMPUTE - Services allowing you to develop, run, and scale your applications and workloads in the world's most powerful, secure and innovative compute cloud.

AWS computing services have the following characteristics:
* Right compute for your workloads
* Accelerate from idea to market
* Offers built in security
* Flexibility to optimize costs
* Provide compute resources when you need it

AMAZON ELASTIC COMPUTE CLOUD (EC2) - Provide scalable computing capacity in AWS cloud. 
                                   - Eliminates to invest in hardware up front to deploy application faster
                                   - Launch as many or as fewer virtual servers as you need, configure security and networking, and manage storage
                                   - Enables to scale up or down to handles changes in requirements or spikes in popularity, reducing your need to 
                                                forecast traffic
                                   - Use to host DYNAMIC WEBSITE
EC2 AUTO SCALING - Suited for applications that have unpredictable demands patterns that can experience hourly, daily or weekly variability usage
                 - Managed costs and eliminate over-provisioning of capacity during times when it is not needed
                 - Find an unhealthy instances, terminate instances, and launch a new one based on the scaling plan
 
3 MAIN COMPONENTS TO EC2 AUTO SCALING

LAUNCH TEMPLATE - Enable you to store launch parameters to that you do not to specify them every time you launch an instance
AUTO SCALING GROUPS - EC2 are organized into groups so that they can be treated as a logical unit for the purposes of scaling and management
SCALING POLICIES - Tells auto scaling when and how to scale. Can occur manually, on schedule or on demand

ELASTIC LOAD BALANCING - Serves as the single point of contact for clients
              - Distributes incoming application traffic across multiple targets, such as EC2 instances in multiple Availability Zones

KEYPAIR - Consisting of private key and public key, is a set of security credentials that you use to prove your identity when connecting to an 
          instance
SECURITY GROUP - Act as a network firewall for your instance to control inbound and outbound traffic
               - Specify the protocols and addresses you want to allow in your firewall
SESSION MANAGER - Fully managed AWS Systems Manager capability that lets you manage your Amazon EC2 instances through an interactive one-click 
                  browser-based shell or through the AWS CLI

AWS AUTO SCALING - Monitors your applications and automatically adjust capacity to maintain steady, predictable performance at lowest possible cost
                 - Easy to setup applications scaling for multiple resources across multiple services in minutes
                 - Allows you to optimize performances, costs, and balance between them
CLOUDFORMATION - Service that help you model and setup your AWS resources in less time and more time focusing on your applications
               - Create a template that describe all AWS services that you want and CLOUDFORMATION take care of provisioning and configuring those 
                   resources for you
AMAZON MACHINE IMAGE (AMI) - Contains the software configuration(OS,APPLICATION SERVER, APPLICATION) required for the creation of EC2 instance
EBS-backed AMI - instance root device is an EBS volume created from an EBS snapshot
Instance store-backed AMI - Instance root device is an instance store volume created from a template stored in S3
APPLICATION LOAD BALANCER - FEATURES SET FOR YOUR APPLICATION WITH HTTP AND HTTPS TRAFFIC

AMAZON ELASTIC BEANSTALK - DEPLOY AND AND SCALE WEB APPLICATION BY UPLOADING CODE LIKE PYTHON, NODE.JS PHP, RUBY. HANDLES DEPLOYMENT PROCESS LIKE CAPACITY PROVISIONING, LOAD BALANCING, AUTO-SCALING, AND APPLICATION HEALTH MONITORING

AWS LAMBDA - SERVERLESS RUNS CODE "LAMBDA FUNCTION" IN RESPONSE TO AN EVENT

AMAZON LIGHTSAIL - PRECONFIGURED AND READY-TO-USE OPERATING SYSTEMS, WEB APPLICATION, AND DEVELOPMENT STACKS

INFRASTRUCTURE AS CODE -AWS ELASTIC BEANSTALK, AWS LAMBDA

3 WAYS TO DEPLOY TO THE AWS CLOUD
* AWS MANAGEMENT CONSOLE
* AWS COMMAND-LINE INTEFACE (CLI)
* AWS SOFTWARE DEVELOPMENT KITS (SDKs)

AWS GLOBAL INFRASTRUCTURE
* TWO OR MORE AVAILABILITY ZONE MAKE UP A REGION
* AWS CLOUD INFRASTRUCTURE HOSTED IN A REGION CLOSEST TO YOUR PHYSICAL LOCATION
* CREATE REDUNDANCY -REPLICATE RESOURCES IN MULTIPLE AZs and REGION
* RESILIENCY - ABILILITY TO CONTINUALY PERFORM WELL WHEN NATURAL DISASTER OCCUR


                                     NETWORKING AND CONTENT DELIVERY ON AWS
NETWORK FOUNDATION       APPLICATION NETWORKING           EDGE NETWORKING            NETWORK SECURITY           HYBRID CONNECTIVITY
       |                            |                            |                           |                           |
AMAZON VPC               ELASTIC LOAD BALANCING         AMAZON CLOUDFRONT            AWS SHIELD                 AWS DIRECT CONNECT
AWS TRANSIT GATEWAY      AWS APP MESH                   AMAZON ROUTE 53              AWS WAF                    AWS VPN - CLIENT
AWS PRIVATELINK          AMAZON API GATEWAY             AWS GLOBAL ACCELERATOR       AWS FIREWALL MANAGER       AWS VPN - SITE TO SITE
                         AWS CLOUD MAP

AWS NETWORKING SERVICES CHARACTERTICS:
* MORE SECURE
* HIGHEST NETWORK AVAILABILITY
* CONSISTENT HIGH PERFORMANCE
* BROADEST GLOBAL COVERAGE

AMAZON VPC (VIRTUAL PRIVATE CLOUD) - Provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network 
                                         that you define
                                   - Complete control over your virtual networking environment, selection of IP address range, creation of subnet,
                                           and configuration of route table and network gateways
CIDR (CLASSLESS INTER-DOMAIN ROUTING) - One of the way to express the address and the size of the network
                                      - The first 4 IP address & last IP address are not available for the users & cannot be assigned to instances
KEY                   VALUE
10.0.0.0           NETWORK ADDRESS
10.0.0.1           RESERVED FOR VPC ROUTERS FROM AWS
10.0.0.2           DNS SERVER ADDRESS
10.0.0.3           RESERVED FOR FUTURE USE FROM AWS
10.0.0.255         NETWORK BROADCAST ADDRESS

ROUTE TABLE - Contains a set of rules, that are used to determine where network traffic from your subnet or gateway is directed
AMAZON API GATEWAY - Fully managed service that makes it easy for developers to create, publish, maintain, monitor and secure APIs at any scale
                   - Act as "front door" for application to access data, business logic or functionality from your backend services
                   - Can create RESTful APIs, HTTP APIs, WebSocket APIs (enable real-time-two-way communication applications
NAT GATEWAY - INSTANCES IN PRIVATE SUBNETS CAN CONNECT TO SERVICES OUTSIDE YOUR VPC, BUT EXTERNAL SERVICES CANNOT INITIATE CONNECTION IN INSTANCE

AMAZON CLOUDFRONT
* CONTENT DELIVERY NETWORK (CDN) MAKES WEBSITES AND APPLICATIONS LOAD FASTER FOR USERS. USES EDGE LOCATION ALL AROUND THE WORLD TO CACHE RESOURCES FOR QUICKER RETRIEVAL BY USERS CLOSE TO THE EDGE LOCATIONS

ROUTE 53 - DOMAIN REGISTRATION, DNS,HEALTH CHECKING OF WEB APPLICATION ACCESIBILITY

                                       SECURITY, IDENTITY, AND COMPLIANCE ON AWS
AMAZON CLOUD DIRECTORY          AMAZON COGNITO        AMAZONGUARDUTY       AMAZON INSPECTOR          AMAZON MACIE            AMAZON ARTIFACT
AWS CERTIFICATE MANAGER(ACM)    AWS CLOUDSHM      AWS DIRECTORY SERVICE    AWS FIREWALL MANAGER      AWS IAM       AMAZON KEY MANAGEMENT SERVICE(KMS)
AWS SECRETS MANAGER             AWS SECURITY HUB      AWS SHIELD           AWS SINGLE SIGN-ON        AWS WAF                 AWS DETECTIVE
AWS RESOURCE ACCESS MANAGER     AWS AUDIT MAMANGER    AWS NETWORK FIREWALL

Identity and Access Management (IAM) - Actively manage all-user access 
                                     - Use strong identity foundation
                                     - Principle of least privilege = minimum access permissions necessary to effectively complete its job for every role
IAM USER- An identity with long-term credentials that is used to interact with AWS in an account
IAM ROLES- An identity you can create that has specify permissions with credentials that are valid for short durations
         - Can be assumed by identities that you trust
POLICIES - An object in AWS that defines permissions
USER GROUP- A collections of IAM USERS.

JSON POLICY STRUCTURE:
VERSION - JSON VERSION
EFFECT - use ALLOW or DENY to indicate allow or denies access. DENY has PRIORITY
PRINCIPAL - implied as USER or ROLE
ACTION - list of ACTIONS that the policies allows or denies
RESOURCES - a lists resources name (eg. bucket name or instance name)  to which the action apply

                                          MONITORING
AMAZON CLOUDWATCH - Complete visibility into your cloud resources and applications
USE CASES
* INFRASTRUCTURE MONOTORING AND TROUBLESHOOTING
* APPLICATION MONITORING
* LOGS ANALYTICS
* IMPROVE OPERATIONAL PERFORMANCE AND RESOURCE OPTIMIZATION

SIMPLE NOTIFICATION SERVICE (SNS) - Highly available, durable, secure, fully managed pub/sub messaging service
                                  - Provides topics for high-throughput, push based, many-to-many messaging

AWS CLOUDFORMATION - CREATE A TEMPLATE/RECIPE BASE ON A TEXT FILE WRITTEN IN CODE FOR SPINNING UP IDENTICAL SETS OF RESOURCES AND SERVICES.

AWS CLOUDTRAIL - TRACK ACCOUNT ACTIVITIES AND SECURITY ANALYSIS TOOL TO KEEP AWS CLOUD COMPLIANT AND SECURE
                                                             DATABASE              
RATIONAL                KEY VALUE AND DOCUMENT        IN MEMORY                     WIDE-COLUMN & GRAPH       TIME SERIES & LEDGER     DATA MIGRATION
   |                               |                      |                                   |                        |                      |
AMAZON AURORA           AMAZON DYNAMODB               AMAZON ELASTICACHE            AMAZON KEYSPACES          AMAZON TIMESTREAM        AWS DATABASE
AMAZON RDS              AMAZON DOCUMENTDB             ELASTICACHE for REDIS         (for Apache Cassandra)    AMAZON QUANTUM LEDGER    MIGRATION SER
AMAZON REDSHIFT         (w/ MongoDB compatibility)    ELASTICACHE for MEMCACHED     AMAZON NEPTUNE            DATABSE(AMAZON QLDB)     VICES(AWS DMS)
AMAZON RDS ON VMWARE
 
AWS DATABASES CHARACTERISTICS:
* Purpose-built database
* Performance at scale
* Fully managed
* Secure and High Available

AMAZON RDS (RELATIONAL DATABASE SERVICE) - SERVICE THAT MAKE IT EASY TO SETUP, OPERATE, AND SCALE A RELATIONAL DATABASE IN THE CLOUD
                                         - PROVIDE COST-EFFICIENT AND RESIZABLE CAPACITY WHILE MANAGING TIME-CONSUMING DATABASE ADMINISTRATION TASK
AWS SECRET MANAGER - HELPS PROTECTS ACCESS TO YOUR APPLICATIONS, SERVICES AND IT RESOURCES
                   - CAN EASILY ROTATE, MANAGE AND RETRIEVE DATABASE CREDENTIALS, API KEYS, AND OTHER SECRETS THROUGHOUT THEIR LIFECYCLE
AMAZON AURORA - A MYSQL AND POSTGRESQL COMPATIBLE ENTERPRISE-CLASS DATABASE
              - UP TO 5 TIMES THROUGHPUT OF MYSQL AND 3 TIMES THE THROUGHPUT OF POSTGRESQL

AMAZON DYNAMODB - NONRELATIONAL (NOSQL) DATABASE. FAST FLEXIBLE, FULLY MANAGED AND SECURE

AMAZON REDSHIFT - PETABYTE-SCALE DATA WAREHOUSE SERVICE

                                                                     STORAGE
AMAZON ELASTIC BLOCK STORE(EBS)        AMAZON ELASTIC FILE SYSTEM       AMAZON FXs             AMAZON FXs for LUSTRE
AMAZON FXs for Window File Server      AMAZON S3                        AMAZON S3 GLACIER      AWS SNOWBALL
AWS SNOWBALL EDGE                      AWS SNOWMOBILE                   AWS BACKUP             AWS STORAGE GATEWAY

SIMPLE STORAGE SERVICE (S3) - An object storage service that offers industry-leading scalability, data availability, security and performance
                            - Use to host Static Website
VERSIONING - KEEPING MULTIPLE VARIANTS OF AN OBJECT IN THE SAME BUCKET
           - USE TO PRESERVE, RESTORE EVERY VERSION OF EVERY OBJECT STORED IN YOUR AMAZON S3 BUCKET
           - AFTER YOU ENABLE VERSIONING, YOU CANT UN-VERSION STATE. YOU CAN ONLY SUSPEND VERSIONING ON THAT BUCKET
LIFECYCLE POLICY - DEFINE ACTIONS YOU WANT AMAZON S3 TO TAKE DURING AN OBJECT'S LIFETIME EG. TRANSITION OBJECTS TO ANOTHER STORAGE CLASS, ARCHIVING 
                      OR DELETING OBJECTS AFTER A SPECIFIED PERIODS

AMAZON ELASTIC BLOCK STORE (EBS)
* BLOCK STORAGE SERVICE CAN BE ATTACHED TO EC2 INSTANCES TO EXPAND THEIR STORAGE CAPACITIES

AWS SNOWBALL - A PHYSICAL DEVICE DATA MIGRATION TOOL THAT CAN FUNCTION AS A STORAGE DEVICE

AMAZON STORAGE GATEWAY - A "GATE" THAT CONNECTS YOUR ONSITE USERS AND DEVICES TO RESOURCES STORED IN THE AWS CLOUD WITH MINIMAL LATENCY


CODECOMMIT - fully-managed source control service that makes it easy for companies to host secure and highly scalable private Git repositories.

SHARED RESPONSIBLITY MODEL
AWS OF the cloud (AWS)
* responsible for security of the components that make up the AWS cloud like data centers and physical servers

Security IN the cloud (CUSTOMER)
* responsible for security of things inside the AWS cloud like data encryption and patching servers

6 PILLARS OF AWS WELL-ARCHITEDTED FRAMEWORK
1. COSTS OPTIMIZATION
2. RELIABILITY
3. OPERATIONAL EXCELLENT
4. PERFORMANCE EFFICIENCY
5. SECURITY - Identity and Access Management, Detective controls, Infrastructure Protection, Data Protection, Incident Response
6. SUSTAINABILITY

WEB APPLICATION FIREWALL (WAF) - Protect your web application running of clouds from common web exploits

DISDRIBUTED DENIAL OF SERVICE (DDoS) attack - An attempt to make a machine or network resource unavailable.
- Making excessive repeated requests to the website using thousands of unique IP addresses

SHIELD - Provides detection and automatic mitigations from DDoS attacks

AMAZON INSPECTOR - AUTOMATED SECURITY ASSESSMENT SERVICE FOR APPLICATIONS

AWS TRUSTED ADVISOR - GUIDE PROVISIONING OF RESOURCES TO FOLLOW AWS BEST PRACTICES

AMAZON GUARD DUTY - 24/7 THREAT DETECTION SERVICE FOR THE AWS CLOUD INSFRASTRUCTURE USING MACHINE LEARNING AND HELPS YOU TAKE ACTION IMMEDIATELY IF A THREAT IS FOUND 




 
   
