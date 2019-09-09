![CXCHAINS](../../Images/blob/master/headers/cxchains.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**CX**](../../CX/wiki) » [**CX CHAINS**](./) » **BASICS - INTRO**

> TODO update links

# CX Chains Overview

This document has the purpose of dissecting CX chains into its different parts and to describe the processes that involve these parts. As the CX chains feature is still in a prototype/alpha stage, the descriptions contained in this file are subject to change. Changes can be expected after a new release of CX is created and after Github pull requests are merged into the `develop` branch.

Each of the following sections describe either a process or a module that is part of the composition of a CX chain. The document starts explaining what a [Blockchain Code](#blockchain-code) and a [Transaction Code](#transaction-code) are, and how and why [Merging the Blockchain and Transaction Codes](#merging-the-blockchain-and-transaction-codes) is necessary for the functionality of a CX chain. After reviewing these concepts, it is then explained how these programs are necessary to create, modify and query a CX chain's [Program State](#program-state). The [Program State Structure](#program-state-structure) is then described, which helps the reader understand how a CX chain stores its state and what are the capabilities of a CX chain.

In order to create a CX chain, a number of parameters need to be set first in different files by using different methods. First, it is described how a [Coin Template](#coin-template) file is used to generate a program that can be used to run something similar to a cryptocurrency. Then, a process to generate a [Genesis Address and Genesis Private and Public Keys](#genesis-address-and-genesis-private-and-public-keys) is described, which outputs data that will be used to populate a [fiber.toml Configuration File](#fibertoml-configuration-file) that is used for [Initializing a CX Chain](#initializing-a-cx-chain). After this initialization process completes, it is explained how a [Wallet](#wallet) is created using a [Seed](#seed) and how we can start [Testing and Injecting Transactions](#testing-and-injecting-transactions).

For any encountered bug or feature request, we encourage the reader to [create a Github issue](https://github.com/skycoin/cx/issues/new/choose) with the inquiry.

Table of Contents
=================

   * [Blockchain Code](#blockchain-code)
      * [Program State](#program-state)
      * [Program State Structure](#program-state-structure)
         * [Code Segment](#code-segment)
         * [Stack Segment](#stack-segment)
         * [Data Segment](#data-segment)
         * [Heap Segment](#heap-segment)
   * [Transaction Code](#transaction-code)
   * [Merging the Blockchain and Transaction Codes](#merging-the-blockchain-and-transaction-codes)
   * [Coin Templates](#coin-templates)
   * [Genesis Address and Genesis Private and Public Keys](#genesis-address-and-genesis-private-and-public-keys)
   * [fiber.toml Configuration File](#fibertoml-configuration-file)
   * [Initializing a CX Chain](#initializing-a-cx-chain)
   * [Publisher and Peer Nodes](#publisher-and-peer-nodes)
   * [Wallet](#wallet)
      * [Seed](#seed)
   * [Testing and Injecting Transactions](#testing-and-injecting-transactions)