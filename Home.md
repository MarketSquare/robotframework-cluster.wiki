# Questions

What problem shall the new tool solve?

Where and how shall it run?
What are the (possible) platforms for the Hive and the Drones?

- Local Machine
- Remote Machines
- Virtual Machines
- Containers
- Kubernetes

How shall the Hive and Drones communicate?

- Message Queues (like RabbitMQ) ?
- REST API ?

How to distribute Test Ware (Test Suites, Test Cases, Resource Files, Python Files, Test Data, other data files) from Hive to Drones?

- Shall we assume it's in a repo that shall be cloned at beginning of execution?
- Shall it be zipped and send?
- We could use the json serialization for test suites/test cases/keywords but what about the other things?

How shall the results be provided/returned?

# User Stories

# Architecture

There is the "Hive" and the "Drones".

Hive components

- Distributor
- Coordinator
- Collector

Drone components

- Executor

The Hive shall

- process the initial the test job
- serve/merging the test results after execution
- monitor progress of test job
- start up Drones
- Distribute the tests to Drones
- offer rerun of failed tests

The Drones shall

- run a Robot Framework environment with all needed dependencies
- execute tests

# Technologies

- Python
- Robot Framework (API)
- FastAPI/Flask/Pyramid/.. ?
- RabbitMQ? Redis?
- Docker
- Kubernetes

# Challenges

# Requirements

## René

- Parallelization of tests
- Possible Distribution of tests on multiple machines
- Local parallelization of tests on one machine
- Faster than Pabot on one machine
- Easy installable and usable (pip install and go)
- "Workers" can define capabilities (e.g. browser) and tags

## Markus

- pythonic
- easy to install - `pip install robotframework-cluster` and maybe plugins, but not additional 3rd party software that must be configured
- os independent
- distributed execution, aggregated result
- infrastructure independent - should run on k8s, nomad, locally, vm and everything I cannot imagine
- api for monitoring status? i want to now the status of test runs, status of worker (how many connected, what capabilities are covered by workers)

## Many

- Distributing Tests to multiple Pods/Containers/Nodes shall be easy
- Test Results after a Test Run shall be merged collected
- Distributed Test Execution shall be much faster than single Test Execution
- Test Execution shall be scalable
- Dependencies for Test Execution shall be provided to executor
- Python Libraries and other resources shall be packaged and sent for execution
- Execution shall support distribution to K8s Pods, Containers, ec2 instances, local execution
- It shall be possible to handle dependencies between test cases
- It shall support DataDriver
- Possibility to use Listeners, PreRunModifiers, etc.
- It shall be possible to use al Robot Framework Command Line Options
- Support Windows, Linux, MacOs
- Fire and Forget (minimal communication between Executor and Distributor)
- Solution shall support CI systems like GitLab, Jenkins, GitHub Actions, Azure DevOps

## Vote for MVP

| Legend             | Meaning                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| :white_check_mark: | Pre-MVP, must be in from the start                                                                |
| :one:              | MVP material, should be included in the 1st MVP                                                   |
| :two:              | for 2nd iteration                                                                                 |
| :question:         | Uncertainty, i.e. is this a requirement or a solution? May require rephrasing in to a requirement |

| Requirement                                                                                                                                       | Reporter     | Many               | Markus             | Nils               | René |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------ | ------------------ | ------------------ | ---- |
| Well written documentation                                                                                                                          | All       | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |
| Parallelization of suite                                                                                                                          | Markus       | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |
| Parallelization of tests                                                                                                                          | René         | :white_check_mark: | :two:              |                    |      |
| Possible Distribution of tests on multiple machines                                                                                               | René, Many, Markus         |                    | :two:              | :white_check_mark: |      |
| Local parallelization of tests on one machine                                                                                                     | René         | :white_check_mark: | :one:              |                    |      |
| Faster than Pabot on one machine                                                                                                                  | René         |                    | :two:              |                    |      |
| Easy installable and usable (pip install and go)                                                                                                  | René, Makrus | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |
| "Workers" can define capabilities (e.g. browser) and tags                                                                                         | René         |                    | :question:         |                    |      |
| pythonic                                                                                                                                          | Markus       | :white_check_mark: | :white_check_mark: |                    |      |
| not additional 3rd party software that must be configured, i.e. no installation of Camunda engine or rabbitmq server                              | Markus       | :white_check_mark: | :white_check_mark: |                    |      |
| os independent                                                                                                                                    | Markus, Many | :white_check_mark: | :white_check_mark: |                    |      |
| infrastructure independent should run on k8s, nomad, locally, vm and everything I cannot imagine                                                  | Markus, Many |                    | :white_check_mark: | :white_check_mark: |      |
| api for monitoring status? i want to now the status of test runs, status of worker (how many connected, what capabilities are covered by workers) | Markus       |                    | :one:              |                    |      |
| Distributing Tests to multiple Pods/Containers/Nodes shall be easy                                                                                | Many         |  :white_check_mark:                   | :one:              | :one:              |      |
| Test Results after a Test Run shall be merged collected                                                                                           | Many, Markus         | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |
| Distributed Test Execution shall be much faster than single Test Execution                                                                        | Many         |                    | :one:              |                    |      |
| Test Execution shall be scalable                                                                                                                  | Many         | :white_check_mark: | :two:              | :white_check_mark: |      |
| Dependencies for Test Execution shall be provided to executor                                                                                     | Many         |                    | :question:         |                    |      |
| Python Libraries and other resources shall be packaged and sent for execution                                                                     | Many         |                    | :question:         |                    |      |
| It shall be possible to handle dependencies between test cases                                                                                    | Many         |                    | :three:            |                    |      |
| It shall support DataDriver                                                                                                                       | Many         |                    | :two:              |                    |      |
| Possibility to use Listeners, PreRunModifiers, etc.                                                                                               | Many         | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |
| It shall be possible to use al Robot Framework Command Line Options                                                                               | Many         |                    | :question:         | :white_check_mark: |      |
| Fire and Forget (minimal communication between Executor and Distributor)                                                                          | Many         |                    | :question:         |                    |      |
| Solution shall be compatible with CI systems like GitLab, Jenkins, GitHub Actions, Azure DevOps                                                   | Many         | :white_check_mark: | :white_check_mark: | :white_check_mark: |      |