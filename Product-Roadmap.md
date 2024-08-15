# Modernization Overview

We are currently in the process of modernizing our platform in order to deliver a service that better meets the changing needs of agencies and the public.

## Goals and Outcomes for Modernization

1. Increase system capacity and processing efficiency

2. Unlock agency efficiency in processing and analyzing public comments

3. Enhance the public user experience and engagement in the rulemaking process

# Modernization Product Domains

Our team conducted a capabilities mapping to document and audit the current functionality of both FDMS and regulations.gov. Using the current state capabilities and layering on potential new and future capabilities, we developed product domains that encapsulate our current and future services. This provides a framework to communicate areas of focus on our roadmap and to organize how we think about the product and what it does. These domains and their high-level capabilities are listed in the sections below.

## 1. Docket and Document Management
* Prepare docket - create new docket, add FR documents and upload documents
* Manage phase and status
* Create and manage team assignments

## 2. Public Commenting
* Write and submit a comment
* Commenting API
* Stay updated on the rulemaking process - tracking comments, updates on a rulemaking action

## 3. Comment Processing and Analysis
* Process comments - receive, review, approve, post comments to regulations.gov
* Upload comments received from other sources
* Sort/Group comments by similarity - identify mass mail campaigns
* Analyze comments - categorize comments, identify substantive comments
* Exporting comments - download comments in a usable format, API

## 4. Regulatory Information Management
* Find dockets, documents, comments via - browsing; keyword search, filter, sort; advanced search queries
* Extensibility and interoperability across government systems - linking to related information from Federal Register, reginfo, GPO

## 5. Reporting and Compliance
* Custom, self-service reporting

## 6. Learning, Training and Customer Support
* Get help with an issue or feature - knowledge base, helpdesk
* Learn about the product - in-product tooltips, guides, announcements, trainings
* Learn about the rulemaking process (public users)
* Stay updated on the latest changes

## 7. User and Access Management
* Add and manage agency users
* Assign roles and permissions
* Request API keys
* Public user accounts - for advanced features

***

# Now (Q4 2024)
This quarter we will be starting our modernization efforts in earnest: ramping up our team, securing approvals for our architecture and tooling, beginning to build essential infrastructure, and finally beginning core capability development centered around docket and document management and comment processing. In addition we are testing and iterating on the overall design concepts for the public and agency user experience in the product.

## 1. Platform architecture design
* Detailed target architecture design & approvals
* Build essential infrastructure to support core capability development
* Dev/test/staging environments in FCS

## 2. Docket and Document Management 0.1
Docket management forms the core of our product's service to agencies, which is why it is the first set of capabilities we have prioritized to build. This '0.1' version will be the first iteration of core features and will lay the basic foundation and structures for dockets and documents that we will be able to build and iterate upon in subsequent versions.

**Current scope includes:**
* Creating a docket
  * Set and edit docket type, details, metadata, phase
* Adding a Federal Register document
  * Search for an FR document and add it to a docket
  * Add details and metadata
* Uploading supporting materials and other document types
* Managing docket phase

Likely future scope:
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


# Next (Q1 2025)

# Later (FY 2025)


