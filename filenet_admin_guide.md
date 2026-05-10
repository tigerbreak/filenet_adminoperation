# FileNet P8 Platform 5.6.0

## Administering Content Platform Engine

_IBM Documentation — Compiled on 2026-05-10_

**Source:** https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=administering-content-platform-engine

---

## Table of Contents

- [Administering Content Platform Engine](#administering-content-platform-engine)
- [Getting started](#getting-started)
- [Starting the administration console](#starting-the-administration-console)
- [Changing the language and locale settings on the administration console](#changing-the-language-and-locale-settings-on-the-administration-console)
- [Updating the base documentation URL for the FileNet P8 domain](#updating-the-base-documentation-url-for-the-filenet-p8-domain)
- [Resetting message confirmation prompts](#resetting-message-confirmation-prompts)
- [Limiting administrative access](#limiting-administrative-access)
- [Configuring designer group access](#configuring-designer-group-access)
- [Designer group access](#designer-group-access)
- [Downloading API components](#downloading-api-components)
- [Adding documents and objects](#adding-documents-and-objects)
- [Changing objects](#changing-objects)
- [Enabling Business Automation Insights](#enabling-business-automation-insights)
- [Retrieving documents](#retrieving-documents)
- [Finding objects with queries](#finding-objects-with-queries)
- [Managing objects](#managing-objects)
- [Defining the repository infrastructure](#defining-the-repository-infrastructure)
- [Defining text search services](#defining-text-search-services)
- [Defining the workflow system](#defining-the-workflow-system)
- [Administering the workflow system](#administering-the-workflow-system)
- [Defining the FileNet P8 infrastructure](#defining-the-filenet-p8-infrastructure)
- [Trace logging](#trace-logging)

---


# Administering Content Platform Engine

_Source: [Administering Content Platform Engine](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=administering-content-platform-engine)_

Administering Content Platform Engine
Last Updated: 2026-04-30
Content Platform Engine is the content, security, and storage management engine for IBM® FileNet® P8. You can configure and administer Content Platform Engine to meet the needs of your organization.
You use the IBM Administration Console for Content Platform Engine tool to configure and administer Content Platform Engine.

---


# Getting started

_Source: [Getting started](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-getting-started)_

You use the web-based Administration Console for Content Platform Engine to administer the FileNet® P8 domains, sites, object stores, and other objects in your system.

- **Starting the administration console**: You start the administration console from a web browser.
- **Changing the language and locale settings on the administration console**: By default, the administration console uses the language that is set in your web browser settings. You can override the default behavior by changing the language of the administration console. This setting changes the language of the text in the administration console but does not change the language of the documents in the application.
- **Updating the base documentation URL for the FileNet P8 domain**: When you create a FileNet domain, you must specify the base URL for the FileNet P8 documentation. The base URL identifies the base web address for the FileNet P8 documentation website and tells the various FileNet P8 applications where to start looking for the context-sensitive help topic. If you later change the URL to the documentation, you must update the base documentation URL for each FileNet P8 domain.
- **Resetting message confirmation prompts**: You can receive a number of message prompts when you use the administration console. Some of these messages give you the option: Do not display this message again. If you select this option, you can later reset it by accessing the privacy settings for your browser.
- **Limiting administrative access**: You can control access to Administration Console for Content Platform Engine. Or, you can allow users and groups to log on freely, and set access permissions for individual domains and object stores.
- **Configuring designer group access**: You can configure access to specific areas in Administration Console for Content Platform Engine by designating Class Designer and Application Designer groups through your directory server and in the console configuration.
- **Downloading API components**: You can use the administration console to download API components. You can use these API components to build version-compatibility checks and automatic updates into client applications that use the Content Engine Java™ API or Process Engine Java API.

---


# Starting the administration console

_Source: [Starting the administration console](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-starting-administration-console)_

You start the administration console from a web browser.

## Procedure

To start the administration console:

1. Use a web browser to access the following URL: `http://content_platform_engine_server:port/acce`
   - **content_platform_engine_server**: The name of the server where Content Platform Engine is deployed.
   - **port**: The HTTP port that is used by the web application on the server where Content Platform Engine is deployed.
   - **Tip**: In a highly available environment, use the load-balanced virtual name for the content_platform_engine_server:port. For example: `http://virtual_server/acce`
2. If you receive the prompt to block potentially unsafe components from being run, click No.
3. If you receive the prompt to confirm that you want to run this application, click Run. Optionally, select the option to always trust content from this publisher.
4. Enter your user name and password.

---


# Changing the language and locale settings on the administration console

_Source: [Changing the language and locale settings on the administration console](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-changing-language-locale-settings-administration-console)_

By default, the administration console uses the language that is set in your web browser settings. You can override the default behavior by changing the language of the administration console. This setting changes the language of the text in the administration console but does not change the language of the documents in the application.

## Procedure

To change the language and locale settings:

1. Set the display language on the client machine. For more information, see Install or change a display language on the Microsoft Windows support site.
2. Log in to the administration console.
3. Change the application language or locale of the administration console:
   1. Click the user ID menu.
   2. Select Change Language and Locale Settings.
   
You can keep the default browser language setting, or change the setting. If you keep the default browser language, the text is displayed according to the language setting in the browser.

You also can change your application locale preference. For example, if you are an English speaker and you are doing business in Germany, you can set the application language to English to display the text in English and set the application locale to German to use the date, time, and number formats for the German locale.

The default application locale (Use Browser Language Setting) uses the date, time, and number formats that are associated with the language that is specified in your web browser settings.

---


# Updating the base documentation URL for the FileNet P8 domain

_Source: [Updating the base documentation URL for the FileNet P8 domain](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-updating-base-documentation-url-filenet-p8-domain)_

When you create a FileNet domain, you must specify the base URL for the FileNet P8 documentation. The base URL identifies the base web address for the FileNet P8 documentation website and tells the various FileNet P8 applications where to start looking for the context-sensitive help topic. If you later change the URL to the documentation, you must update the base documentation URL for each FileNet P8 domain.

## About this task

You can link to IBM® Knowledge Center online documentation on www.ibm.com. Internet access is required for the online documentation.

## Procedure

To update the base URL for the FileNet P8 documentation for a domain:

1. In the administration console, select the domain.
2. In the General tab, update the base documentation URL. To link to the online documentation, use the following base URL.

## What to do next

Some FileNet P8 applications do not use the base documentation URL that is set for the domain. For the following applications, update the base documentation URL in the application preferences or options.

- **FileNet Deployment Manager**: For information about setting the base URL for FileNet Deployment Manager, see the section on setting the base help location in Setting FileNet Deployment Manager preferences.
- **Federation Administration**: For information about setting the base URL for the Federation Administration application, see the section on federation configuration parameter settings in General configuration.

---


# Resetting message confirmation prompts

_Source: [Resetting message confirmation prompts](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-resetting-message-confirmation-prompts)_

You can receive a number of message prompts when you use the administration console. Some of these messages give you the option: Do not display this message again. If you select this option, you can later reset it by accessing the privacy settings for your browser.

## Procedure

To reset a message confirmation prompt:

1. Access the privacy settings (cookies) for the browser:
   1. From the Firefox menu, click Tools > Options.
   2. In the Options window, click the Privacy tab and click Show Cookies.
2. Find and remove the cookie related to the message. The cookies are listed under the IP address or name. There is a cookie for each error message that can be turned on or off. For example: `ACCEConfig-donotshow-_fn_acce_NoWhereClauseInSearch`. Removing this cookie resets the message confirmation prompt and the message is displayed.

---


# Limiting administrative access

_Source: [Limiting administrative access](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-limiting-administrative-access)_

You can control access to Administration Console for Content Platform Engine. Or, you can allow users and groups to log on freely, and set access permissions for individual domains and object stores.

## About this task

You can limit administrative access in any of the following ways:

- Limiting access to Administration Console for Content Platform Engine
- Limiting administrative access to users and groups

### Limiting access to Administration Console for Content Platform Engine

When you enable the AdminOnlyMode in your deployment, you can control access to Administration Console for Content Platform Engine so that only domain administrators and users with Modify all properties on the domain object can log on to the console.

Enabling AdminOnlyMode in your Content Platform Engine deployment restricts the ACCE access to domain administrators and users who have Modify all properties access right for a domain. When the mode is enabled, users who do not have the Modify all properties access right for a domain cannot log in to ACCE.

## Procedure

To enable only administrators to access the administration console:

1. Add the JVM flag `com.filenet.acce.AdminOnlyMode` to your Content Platform Engine. Set the value to true. The method that you use to set the flag depends on the type of deployment you have.
2. Restart the Content Platform Engine after the JVM option is added to the deployment.

### Limiting administrative access to users and groups

You can restrict the access that users or groups have to Administration Console for Content Platform Engine at the domain and object store levels. The access that users have to a domain or object store is determined by the access rights that administrators assign to users.

Security for all of the objects that you can access by using Administration Console for Content Platform Engine is controlled by the system at the object level. Each user is granted or denied permissions to the various actions that can be performed. For users of the administration console, you can further limit access for the domain and object stores to read-only access. For the domain, you limit access by explicitly or implicitly denying the user the Modify all properties access right. For the object store, you limit access by explicitly or implicitly denying the user the Modify existing properties, Create new objects, and Delete objects access rights.

When these access rights are denied, the user has only read-only access to the objects.

## Procedure

To enable limited administrative access:

1. Access the Security tab for the domain or the object store from the administration console:
   - For domain: In the details pane for the domain, click the Security tab.
   - For object store: In the navigation pane, click the object store that you want to modify, and then from the details pane, click the Security tab.
2. Select the user or group for which you want to limit administrative access.
3. Click Edit.
   - If the permission type Allow is selected, make sure that Modify all properties is not selected. If the permission type Deny is selected, make sure that Modify all properties is selected.
   - If the permission type Allow is selected, make sure that Modify existing objects, Create new objects, and Delete objects are not selected. If the permission type Deny is selected, make sure that Modify existing objects, Create new objects, and Delete objects are selected.
4. Save your changes.

---


# Configuring designer group access

_Source: [Configuring designer group access](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-configuring-designer-group-access)_

You can configure access to specific areas in Administration Console for Content Platform Engine by designating Class Designer and Application Designer groups through your directory server and in the console configuration.

## About this task

The Administration Console for Content Platform Engine provides both high-level administrative capabilities and access to tools that you can use to customize your content management and workflow environment. In some cases, you might want to grant customized access to certain users who only need a subset of administration capabilities.

To grant custom access to designer groups, you first configure the groups in your directory server, or designate existing groups to use. You then add the group names to a configuration file that you save to a directory that is accessible to your environment. The file and location are specified by a JVM argument.

Custom access supports the following group types:

- **Class Designer**: A Class Designer is responsible for creating and updating the data models for an application or applications. They use the tools in the administration console to create classes that are used by multiple applications. Class Designer tasks are focused at an application level. The Class Designer does not have more general capabilities, such as creating properties on the system, because changes at that level can impact other applications.
- **Application Designer**: The Application Designer is responsible for the various components related to creating a Content Platform Engine application. In addition to the data model capabilities of the Class Designer, these users can also create properties that can affect a wider set of components. They can also create and maintain workflow related configuration for their application, including items like Rosters, Queues, Component Queues, and so on.

Neither of these groups have permissions to perform Administrator functions such as managing domains and object stores. These capabilities are limited to established P8 Admin users.

You can create one or both of these designer groups. This procedure assumes that you are creating both groups. If you assign the same LDAP group for both designer groups, the LDAP group is given Application Designer access. If no designer group access is configured, the default administrative access persists.

## Procedure

To configure designer group access:

1. In your directory server, designate or create the groups to which you want to grant Class Designer or Application Designer access. You can use groups that are already configured, however, you can only designate one directory server group for each designer access group. Make a note of the group names.
2. Create a file called `restrictedGroups.properties` with the following content:
   ```
   #Specify LDAP group names for ClassDesigner and ApplicationDesigner
   ClassDesigner=Your_Designated_LDAP_Group
   ApplicationDesigner=Your_Designated_LDAP_Group
   ```
3. Save your file to a location that is accessible to the server.
   
   **Important**: If Content Platform Engine is in a cluster environment, the file must be available to every node. In this scenario, a location on a shared network drive is recommended to keep access groups in synch.
4. Set the value of the `-DrestrictedGroups` JVM argument to correspond to the location of your `restrictedGroups.properties` file.
   
   For example:
   ```
   -DrestrictedGroups=C:/file_path/restrictedGroups.properties
   ```
   
   For WebLogic, update the JVM argument in the WebLogic startup script, for example:
   ```
   set JAVA_OPTIONS=%SAVE_JAVA_OPTIONS% "-DrestrictedGroups=C:/file_path/restrictedGroups.properties"
   ```

## What to do next

Users can determine their group access by clicking the About button in the console.

To remove access restrictions from the groups, you can remove the group names from the file, or remove the file from the directory that is specified in the JVM argument.

---


# Designer group access

_Source: [Designer group access](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=access-designer-group)_

The Class Designer and Application Designer access groups can perform particular tasks and updates at the object store level.

Normally, administrator access grants permission to all of the tools and functions in the Administration Console for Content Platform Engine. For example, an administrator can create classes, workflow definitions, and configure security. But a full-access administrator can also change domain properties and configuration, use Data Design features, and edit the settings of the Global Configuration Database.

When you configure the designer group permissions, access is restricted to specific functions by group. The functions that are available to the Class Designer and Application Designer groups are concentrated in the Object Store area. This restriction means that members of the designer group can only create configuration and design settings at the object store level, not for a high-level Content Platform Engine environment.

### Designer group permissions table

| Area | Operation | Access Comments | Class Designer | Application Designer |
|------|-----------|-----------------|----------------|---------------------|
| Localize class definition | | | ✓ | ✓ |
| Localize property templates | | | ✓ | ✓ |
| Localize choice lists | | | ✓ | ✓ |
| Administrator items | | | | ✓ |
| Isolated region - Configure | | | | |
| Application spaces | Create, Configure, Delete | | | ✓ |
| Component queues | Create, Configure, Delete | | | ✓ |
| Event logs | Create, Configure, Delete | | | ✓ |
| Rosters | Create, Configure, Delete | | | ✓ |
| User queues | Create, Configure, Delete | | | ✓ |
| Work queues | Create, Configure, Delete | | | ✓ |
| Data design - Classes | Create, Update, Delete | | ✓ | ✓ |
| Property templates | Create, Update, Delete | | | ✓ |
| Choice Lists | Create, Update, Delete | | ✓ | ✓ |
| Table definitions | Create, Update, Delete | | | ✓ |
| Role class | Create, Modify, Delete | | | ✓ |
| Change processor actions | Create | | | ✓ |
| Document classification actions | Create | | | ✓ |
| Document lifecycle actions | Create | | | ✓ |
| Document lifecycle policies | Create | | | ✓ |
| Event actions | Create | | | ✓ |
| Search function definitions | Create | | | ✓ |
| Subscriptions | Create | | | ✓ |
| Text indexing preprocessor actions | Create | | | ✓ |
| Workflow definitions | Batch operations | | | ✓ |
| Recovery Bins | Create | | | ✓ |
| Role instances | Modify | | | ✓ |
| Search | | | ✓ | ✓ |
| Sweep policies | Create, Modify, Delete | | | ✓ |

---


# Downloading API components

_Source: [Downloading API components](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=started-downloading-api-components)_

You can use the administration console to download API components. You can use these API components to build version-compatibility checks and automatic updates into client applications that use the Content Engine Java™ API or Process Engine Java API.

## About this task

For information about the client download service, see Content Platform Engine Client Download Service Developer's Guide Overview.

## Procedure

To download API components:

1. In the administration console, from the domain navigation pane, click the Client API Download folder.
2. Locate the client files that you want to download and click Download Feature Set.

---


# Adding documents and objects

_Source: [Adding documents and objects](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-adding-documents-objects)_

Before you can add documents or other objects to an object store, you can define custom classes and properties, depending on the needs of your application. You can then add documents and objects to the object store and organize them into folders.

### Classifying documents

Documents that are checked into Content Platform Engine require a class. A document can be classified manually, with a user selecting the document's class, or it can be classified automatically when the document is checked in. In addition, an incoming document of a specified MIME type can be automatically assigned to a target document class and selected properties of that target class can be set based on values that are found in the incoming document.

### Working with documents

As an administrator, you can configure the settings that affect documents and work with document objects and metadata.

### Working with folders

As an administrator, you can modify folder behavior and security and configure what the folders contain. You can create subclasses of the base folder class and add custom properties that are passed to new folders based on that class. You can hide and unhide folders and create subscriptions for folder events.

---


# Changing objects

_Source: [Changing objects](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-changing-objects)_

As an administrator, you can control changes to objects by creating document lifecycle policies and by implementing actions based on object events.

---


# Enabling Business Automation Insights

_Source: [Enabling Business Automation Insights](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-enabling-business-automation-insights)_

You can use the Content event emitter with a Content Platform Engine (CPE) instance that is deployed on-premises in a traditional WebSphere Application Server environment.

## Before you begin

Before you configure the Content event emitter, make sure that you have access to the IBM Business Automation Insights (BAI) services that processes the content events. The Content event emitter supports a subscription to Creation Event, Update Event, Deletion Event, and Get Content Event. Other event types are not supported. The Get Content Event is not configured by default, because when configured, it results in a large increase in emitted events.

You can deploy BAI in one of the following ways:

- As a capability within the IBM Cloud Pak for Business Automation. For more information, see Business Insights.
- As a standalone deployment using the BAI standalone operator. For more information, see Installing Business Automation Insights.

### Preparing a traditional WebSphere Application Server deployment for Content event emitter installation

You can use the Content event emitter with a Content Platform Engine (CPE) instance that is deployed on-premises in a traditional WebSphere® Application Server environment. Prepare the application server for this configuration by creating a shared library for the files that support the Content event emitter.

### Retrieving the Content event emitter module for configuration

After you deploy the Business Automation Insights and Content Platform Engine (CPE) containers on OpenShift or Kubernetes, retrieve the code module for the Content event emitter.

### Configuring the Content event emitter for the first time

Configure the Content event emitter through the Administration Console for Content Platform Engine to set up your events, actions, and document processes.

### Upgrading the configuration of the Content event emitter

When you upgrade your CPE deployment with the Content event emitter from an earlier version to a newer version, also upgrade the configuration of the event emitter.

### Customizing the configuration file

Customize the event emitter configuration file to provide the information needed to communicate with the Kafka services deployed for Business Automation Insights.

### Reference for Content events

Reference information about data paths, event formats, and configuration properties for Content events.

---


# Retrieving documents

_Source: [Retrieving documents](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-retrieving-documents)_

As an administrator, you can configure documents for content-based retrieval. In addition, you can create and run searches and apply batch change operations to the search results.

## About this task

FileNet® P8 is a powerful enterprise content management system that provides content-based retrieval and queries based retrieval methods for retrieving documents. Content-based retrieval focuses on the attributes and properties of the document, allowing for searches based on keywords, phrases, or other relevant information. Queries involve specifying search conditions and filters to narrow down the results. These conditions can be based on various aspects of the document, such as its creation date, modification date, or author.

By using both content-based retrieval and queries retrieval together, FileNet P8 provides a robust and flexible search experience that is tailored to your needs. By understanding the differences between these two methods, you can effectively manage and retrieve documents in the IBM FileNet P8 Platform.

---


# Finding objects with queries

_Source: [Finding objects with queries](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=documents-finding-objects-queries)_

You can run a SQL query as an interactive query or as a background search query. Both types of queries find objects within a single object store.

### Finding objects with interactive queries

You can run SQL queries from the administration console. These queries are called interactive queries.

### Finding objects with background search queries

You can run SQL queries as background search sweeps. As the name suggests, the queries run in the background, and so you can run time-consuming queries without inconveniencing your use of the system. These queries are also intended to support a wide variety of reports, such as chargeback, capacity planning, business unit, and document age and usage reports.

### Creating custom search functions

A custom search function is a user-defined function that can be included in a search expression. A function is evaluated one time for each search result row.

### Custom search function example

This JavaScript example of a CmRpt::UserRecord custom search function creates and uses a custom root class to store dimension table data. Such data can be used for an OLAP reporting tool such as IBM® Cognos® Business Intelligence.

### Setting case-insensitive search behavior for object store searches

You can configure the property value comparisons in query search conditions to be performed in a case-insensitive manner.

### Relational query syntax introduction

The SQL statement for a query begins with SELECT This, followed by the SQL commands for column definitions and search criteria. If the SQL statement includes a JOIN clause, the reference to This must be fully qualified with a table name, such as CustomObject.This.

---


# Managing objects

_Source: [Managing objects](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-managing-objects)_

As an administrator, you can monitor and control object activity by enabling audit logging and setting retention policies. In addition, you can view object holds, undo object deletion by managing recovery bins, and move objects in bulk between storage areas.

---


# Defining the repository infrastructure

_Source: [Defining the repository infrastructure](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-defining-repository-infrastructure)_

As an administrator, you control how objects and the related metadata are stored in your system by determining how data sources will be shared and by defining the object stores and storage areas. In addition, you can manage the security of the objects by creating security policies and marking sets, and you can configure request forwarding to reduce network traffic.

### Sharing data sources

To configure objects to use the same data sources, you specify the same database connection for each object store or isolated region. To configure for dedicated (nonshared) databases, you set a different database connection for each object store or isolated region.

### Defining object stores

### Storing content

Content Platform Engine supports various devices to store content, which can be used individually or in conjunction with one another.

### Request forwarding

Request forwarding enables data requests to be serviced by a site that is geographically closest to the object store database. With request forwarding, a Content Platform Engine server communicates with an object store database over a local high-speed LAN instead of a remote server accessing the object store database over a lower-speed WAN, thus reducing network traffic and improving performance.

### Content Platform Engine server communication

Content Platform Engine server communication enables cross-site replication for an advanced storage area without the requirement to mount any file system directories across the WAN between sites.

### Managing security

You can create, apply, and administer security on objects that are created by Content Platform Engine.

---


# Defining text search services

_Source: [Defining text search services](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-defining-text-search-services)_

Use IBM® Content Search Services or Elasticsearch services to configure full-text searches for objects.

A Content Platform Engine domain can support both the IBM Content Search Services feature and the Elasticsearch feature. However, a domain can support only one Elasticsearch content-based search cluster. An object store can support either an Elasticsearch content-based search or IBM Content Search Services, but not both. You can enable or disable Elasticsearch at the object store level as well.

The Content Search Services uses a text search subsystem dispatcher that can be configured to optimize the indexing performance. Alternatively, Elasticsearch uses the Elasticsearch Indexing Queue Sweep that can be configured to optimize the indexing performance.

To install and configure Content Search Services, and to configure Content Platform Engine for Content Search Services, see Installing and configuring IBM Content Search Services. After performing the tasks in that section, you will have integrated content-based retrieval (CBR) into Content Platform Engine.

To configure the Elasticsearch cluster to allow Content Platform Engine to access the cluster. For more information, see topic Configuring an Elasticsearch cluster to allow Content Platform Engine access.

### Text search services for a P8 domain

Use Elasticsearch services or IBM Content Search Services to configure full-text searches for objects.

### Configuring Content Platform Engine to use Elasticsearch

You need to use the Administration Console for Content Platform Engine to configure the Content Platform Engine to access an Elasticsearch cluster.

### Indexing object text

To make text searchable, identify text to be indexed.

---


# Defining the workflow system

_Source: [Defining the workflow system](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-defining-workflow-system)_

A workflow system is a collection of isolated regions. An isolated region contains the queues, rosters, and event logs that are necessary to create and process workflows. A workflow system uses the same database connection and schema as the object store with which it is associated. An object store can contain only one workflow system.

## About this task

Tip: If you upgraded from a previous release, you might have workflow systems that are considered legacy workflow systems. Legacy workflow systems have the following characteristics:

- A legacy workflow system is not associated with an object store.
- A legacy workflow system cannot be used as the foundation for an IBM® Case Manager system.
- You cannot create a legacy workflow system.

You can migrate a legacy workflow system to a workflow system by associating the legacy workflow system with an object store. After a workflow system is migrated, it cannot revert to a legacy workflow system.

---


# Administering the workflow system

_Source: [Administering the workflow system](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-administering-workflow-system)_

You can use the administration console to search for work items, edit workflow data and properties, and manage workflows.

A workflow is one instance of a workflow definition. The workflow definition specifies a series of steps that represent a business process.

## About this task

At any particular point in a workflow, a work item is the work for a workflow step that a particular step worker performs. A step worker is a workflow participant or code that processes the work item (such as a component queue adapter). Multiple work items can concurrently exist for a workflow for the following reasons:

- A step can be processed by more than one participant.
- Different sections of a complex workflow definition can run in parallel.

You can also use the administration console to view the event log by searching for events. Event logs contain a record of specific system- or workflow-related events for each isolated region. Recorded events include creation of a work item, user log on and log off, when a work item reaches a milestone, and many others.

---


# Defining the FileNet P8 infrastructure

_Source: [Defining the FileNet P8 infrastructure](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-defining-filenet-p8-infrastructure)_

As an administrator, you configure the FileNet P8 domain, install add-on features, and export and import objects within or between FileNet P8 domains.

### Changing the WebSphere security configuration for Content Platform Engine

When you deploy Content Platform Engine on WebSphere® Application Server, it is automatically (by default) governed by WebSphere global security. If you created one or more WebSphere security domains, you can have Content Platform Engine use one of them instead. Or if you previously moved Content Platform Engine into one security domain, you can move it into another. You can also move Content Platform Engine from a security domain back to global security.

### FileNet P8 domains

The FileNet P8 domain represents a logical grouping of physical resources and the Content Platform Engine servers that provide access to those resources. Each resource and server belong to only one domain. A server can access any resource in the domain, but cannot access any resource that lies outside of the domain.

### Configuring email notifications for the FileNet P8 domain

You can configure email notifications for changes that occur for a variety of events that can occur within an object store or workflow system.

### Add-on features

Add-on features are modules containing custom metadata (classes and properties) and data (objects such as folders, custom objects, and so on) that support extensions to core Content Platform Engine features, as well as support applications that integrate with Content Platform Engine.

---


# Trace logging

_Source: [Trace logging](https://www.ibm.com/docs/en/filenet-p8-platform/5.6.0?topic=engine-trace-logging)_

Trace logging is typically implemented to collect and record information about application failures in test or production environments. Customer support and development personnel use the information that is provided by trace logging to diagnose and solve problems.

**Important**: Trace logging is for diagnostic purposes only and does not provide security or audit trail information.

When you enable trace logging, trace log entries are written to an output location. When the client application makes requests to the server, the logging mechanism captures information about the request and writes it to some output medium, such as a file or a console.

You can configure the logging environment to capture general information and differing levels of detail, as required to solve the problem. Note that logging is not particularly useful in measuring method duration. The act of logging itself has some performance drag on the system and might skew such measurements. If you need to collect these types of measurements, use other available profiling tools or performance analysis tools that are more suited to the purpose.

Server and Java API trace logging can be used to help diagnose problems in your application and with analysis of performance characteristics. Refer to Content Platform Engine logging for details of how to configure logging and how to access and interpret the log files produced. The .Net API does not provide tracing, and applications of that API must rely on server logging.

---
