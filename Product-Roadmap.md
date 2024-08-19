
![Modernization Roadmap](https://github.com/user-attachments/assets/d26b8a29-0574-4849-8ef4-10c769afdbee)


[Modernization Roadmap.pdf](https://github.com/user-attachments/files/16641397/Modernization.Roadmap.pdf)

# Now (Q4 2024)
This quarter we will be starting our modernization efforts in earnest: ramping up our team, securing approvals for our architecture and tooling, beginning to build essential infrastructure, and beginning core capability development centered around docket and document management and comment processing. In addition we are testing and iterating on the overall design concepts for the public and agency user experience in the product.

## 1. Platform architecture design
* Detailed target architecture design & approvals
  * Cloud native deployment of RegTech friendly runtime
  * Event based ledger to capture what's going on within the whole system
* Build essential infrastructure to support core capability development
  * Fully customizable UI that are familiar to existing users
  * Integrated testing framework for API and UI use cases
* Dev/test/staging environments in FCS
  * CI/CD pipeline from Development to Release
  * FISMA compliant with role based access


## 2. Docket and Document Management 0.1
Docket management forms the core of our product's service to agencies, which is why it is the first set of capabilities we have prioritized to build. This '0.1' version will be the first iteration of core features and will lay the basic foundation and structures for dockets and documents that we will build upon in subsequent versions.

**Current scope includes:**
* Creating a docket
  * Set and edit docket type, details, metadata, phase
* Adding a Federal Register document
  * Search for an FR document and add it to a docket
  * Add details and metadata
* Uploading supporting materials and other document types
* Managing docket phase

**Likely future scope:**
* Assigning dockets and documents
* Flagging and favoriting dockets
* Bulk/batch changes to metadata
* Export/download docket/document content and metadata_
* Inherit structured metadata from OFR/GPO

## 3. Comment Processing and Analysis 0.1
A large amount of agency users' time and effort in the rulemaking process is spent reviewing and analyzing comments received by the public. We are prioritizing these needs highly in modernization, as it is the domain that we believe we can make the largest gains in efficiency and utility for agencies. This 0.1 version will focus primarily on comment processing and identification of mass mail campaigns.

**Current scope includes:**
* Foundational comment processing
  * Viewing comments and statuses
  * Changing statuses
  * Uploading comments
* Identify mass mail campaigns - (f.k.a deduplication) 
  * Group comments based on text similarity and matching
  * The approach here will be to first incorporate the existing deduplication engine that currently operates in legacy FDMS v5. In subsequent versions we'll plan to iterate and test against this solution.

### **FAQ: What can I expect from a 0.1, or any 0.X version?**
0.1 and 0.X versions are meant to be pre-production, pre-alpha/beta releases. So that means they will not be in a production environment, and not using live production data. These versions will be bundles of related functionality that we intend to be demo-able and testable by our team, users, and stakeholders in a testing environment to get iterative feedback on what's working, what can be improved, and what's missing and should be considered for subsequent versions. These 0.X releases will help us get into the practice of quicker design, development, and user feedback cycles so that we can hone in on needs and requirements in an iterative way as we march towards eventual alpha, beta, and production releases, while sharing our progress and journey with our users along the way.

## 4. Design concepts and testing


# Next (Q1-Q2 2025)

## 1. Docket and Document Management 0.2

## 2. Comment Processing and Analysis 0.2

## 3. Public Commenting 0.1

## 4. Regulatory Information Management 0.1

# Later (FY 2025)

## Custom Reporting

## Product Knowledge Base

## Subsequent Iterations

