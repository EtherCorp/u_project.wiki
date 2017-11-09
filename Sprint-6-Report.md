# Unicorn Sprint Report

## Sprint 6

1. [Sprint Backlog](#sprint-backlog)
1. [What was done](#what-was-done)
1. [What we lacked](#what-we-lacked)
1. [What is coming?](#what-is-coming)

### Sprint Backlog

US31: As medical center, i want to send information to the system in real time

### What was done

In the course of sprint 6 Unicorn team made the following features:

* [Unicorn](https://github.com/EtherCorp/u_project)
  * Implement a token-based verification system for the medical centers
  * Unicorn API expose the whole the Model layer, allowing to save and retrieve the information

* [Medical Connection](https://github.com/EtherCorp/u_medical_connection)
  * Medical Center API, which receive centers' data and processes it, so it can be interpreted by the main system
  * Implement the complete flow for new request patients data, generate with [Faker](https://github.com/EtherCorp/u_fake_center/). The flow is faker request patients (an others), request persistence, start dispatcher workers to post data to u_project
  * Cron-jobs for recovery and post Pending request to u_project
  * Lots of refactoring

* [Faker](https://github.com/EtherCorp/u_fake_center/)
  * Develop a standalone script that simulates a medical center (Send data to our [Medical Connection API](https://github.com/EtherCorp/u_medical_connection))

### What was not done

* File uploads
* Replicate the flow of medical connection for all requests

### What is pending

* [Unicorn](https://github.com/EtherCorp/u_project)
  * Front-end
  * User authentication
  * File uploads

* [Medical Connection](https://github.com/EtherCorp/u_medical_connection)
  * Complete the flow for others request types using this release
  * File uploads
  * Use medical center authentication token

### What is coming

In the next sprint we'll start building the user interface (front-end).
Additionally we'll going to finish the remaining task in back-end, like file uploads, the information flow of all type of request and logging of the system's most critical procedures.