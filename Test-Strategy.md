# Introduction

This page will detail the test strategy for jormungandr , it is not intended to be a fully comprehensive test plan but to define our next few iterations and how we will test them.

# Platform

To enable repeatable testing a demo system has been created , this creates a folder with genesis data , creates the PKI keys for each node and builds the config to make them interoperate. This folder also contains several scripts to administer and launch this setup from this folder. The setup should help us get to deployment via docker , nix or package management eventualy.

This demo script lives here [https://github.com/input-output-hk/jormungandr/tree/master/demo](https://github.com/input-output-hk/jormungandr/tree/master/demo)

# Test Types

## Functional Testing 
Python provides a good balance of rapid coding and good quality libraries that make it very suitable choice of language for functional/integration testing of jormungandr. Ideally we should extend Theseus to allow control of the cardano-cli using the same abstracted calls as it does for the rest api on the cardano-sl , this would allow for tests to run against both to ensure parity

## Unit Testing 
We will also need unit tests in rust that can be run via cargo, ideally this should be reviewed for test accuracy and coverage in PR reviews and to attempt to some coherence with functional/integration tests. 
Ideally our CI should report on the coverage of these unit tests and reasonable threshold be set

## Contract Testing

Should we find the unit and functional testing is not keeping the product stable we could look at contract testing using [PACT](https://github.com/pact-foundation/pact-reference/tree/master/rust) between the consumer and provider pairs in the system. This is complex to setup so should only be used if we find the other test methods are leave gaps.

# Testing BFT

We use the demo script above to create test environment and the scripts within it to add and remove nodes.
To test BFT operation we will need to observe the nodes achieving a consensus with empty blocks. 
Test code would need to poll the nodes using GRPC calls querying the current tip state and recording the progress of each node within an agreed timescale , the method for accessing GRPC calls is documented below.

We can then add more tests as we add more features while reusing this consensus verification code as a fixture
in other tests to ensure block progress continues during various operations. 


# Testing via GRPC

Python bindings for accessing the GRPC interfaces of the nodes can be generated from the code directly
using the following commands. We should stick with GRPC being readonly for now, when we need to effect changes we should use cardano-cli.

## Installing grpc libs for python3

Run the following to create install the grpc python3 lib for your user account

> pip3 install grpcio grpcio-tools --user

# Testing via cardano-cli

To ensure testing is covering expected usage we should use cardano-cli to talk to the nodes , this will allow ensure that we create resources accurately and dont introduce states the users wont be able to create. We might need some negative cases to cover stability which could require injection of unexpected GPRC data but those will be minimal.

## Generating bindings

These commands will need to be run each time there is a change to the GRPC code.

> mkdir python
> cd python
>  python3 -m grpc_tools.protoc -I../proto --python_out=. --grpc_python_out=. ../proto/node.proto ../proto/types.proto

This will create node_pb2_grpc.py  node_pb2.py  types_pb2_grpc.py  types_pb2.py which contain wrappers
that make it easy to fetch data from GRPC.

more info on how to use GRPC in python can be found [Here](https://grpc.io/docs/tutorials/basic/python.html)
 