Welcome to the system-testing wiki!

_Ask to be added to the skype channel DEV Network Intelligence_

## Overview
* testing of ethereum clients on dedicated machines
* clients are deployed on AWS instances. Each instance hosts one client.
* clients are deployed in Docker containers
* automatic deployment is done via docker-machine and Fabric tasks 
* bootstrapping nodes are deployed to connect clients
* logs of all clients are centrally stored on an Elastic Search server
* scenarios are scripted and evaluated in Python
* no interaction with other testbeds / blockchains

## Progress, current milestone, current tasks
 * https://waffle.io/ethereum/system-testing

## Planned client participation
* demo will be done with pyethereum - done
* go as soon as https://github.com/ethereum/go-ethereum/issues/222 is resolved - in progress
* cpp as soon as https://github.com/ethereum/cpp-ethereum/issues/705 is resolved

## Client Requirements:
* start cmd w/ config file (e.g. pyeth -C config.txt)
    * or via cli parameters (okay: py, go, cpp)
* RPC API (todo py)
* Structured Logging ([best practices](https://docs.google.com/a/ethdev.com/document/d/1oeW_l_YgQbR-C_7R2cKl6eYBT5N4WSMbvz0AT6hYDvA/edit?pli=1))

## Scenarios
[List of all scenarios, planned and done](https://github.com/ethereum/system-testing/issues?q=is%3Aissue+label%3A%22test+scenario%22)

[Details about scenarios](Test Scenarios)
