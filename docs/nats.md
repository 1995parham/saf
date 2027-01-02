# Notes on NATS JetStream

What I learned about JetStream while I built [saf](../README.md).

## What is NATS?

NATS messaging enables the exchange of data that is segmented into messages among computer applications and services.
These messages are addressed by subjects and do not depend on network location. This provides an abstraction layer
between the application or service and the underlying physical network. Data is encoded and framed as a message and sent
by a publisher. The message is received, decoded, and processed by one or more subscribers.

## Look at the stream and the consumer

The following description shows the stream that stores messages in memory:

```bash
# you can install natscli from https://github.com/nats-io/natscli
nats stream ls
```

```text
╭─────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│                                                     Streams                                                     │
├────────┬────────────────────────────────────────────────┬─────────────────────┬──────────┬───────┬──────────────┤
│ Name   │ Description                                    │ Created             │ Messages │ Size  │ Last Message │
├────────┼────────────────────────────────────────────────┼─────────────────────┼──────────┼───────┼──────────────┤
│ events │ Saf's event channel contains only events topic │ 2023-03-22 14:46:02 │ 1        │ 188 B │ 4m9s         │
╰────────┴────────────────────────────────────────────────┴─────────────────────┴──────────┴───────┴──────────────╯
```

Also, you can see the description of the consumer. This output is from 2023, when Saf still used a push consumer; it is a pull consumer now:

```bash
nats consumer info events saf
```

```text
Information for Consumer events > saf created 2023-03-22T14:46:02+03:30

Configuration:

                Name: saf
    Delivery Subject: _INBOX.u4ykdwReyQtmYjiZpxEJNM
      Filter Subject: events
      Deliver Policy: All
 Deliver Queue Group: saf
          Ack Policy: Explicit
            Ack Wait: 30s
       Replay Policy: Instant
     Max Ack Pending: 1,000
        Flow Control: false

State:

   Last Delivered Message: Consumer sequence: 1 Stream sequence: 1 Last delivery: 7m54s ago
     Acknowledgment floor: Consumer sequence: 1 Stream sequence: 1 Last Ack: 7m54s ago
         Outstanding Acks: 0 out of maximum 1,000
     Redelivered Messages: 0
     Unprocessed Messages: 0
          Active Interest: Active using Queue Group saf
```

The code uses a [pull consumer](https://natsbyexample.com/examples/jetstream/pull-consumer/go) with the
new JetStream client API.

In case of having not important consumers, you can use NATS core consume type from your subject
(in this case, you don't need any stream). These consumers lose messages in their downtime
(please note that, NATS use TCP and you will not lose any messages in case of healthy producer and consumer)
but they have a little footprint on server.

## Clustering

One of the main issues about using Jetstream is how does its clustering work?
There are three RAFT groups exist in a single Jetstream cluster:

1. Meta Group: all servers join the Meta Group and the Jetstream API is managed by this group.
   A leader is elected and this owns the API and takes care of server placement.

2. Stream Group: each Stream creates a RAFT group, this group synchronizes state and data between its members.
   The elected leader handles ACKs and so forth, if there is no leader the stream will not accept messages.

3. Consumer Group: each Consumer creates a RAFT group, this group synchronizes consumer state between its members.
   The group will live on the machines where the Stream Group is and handle consumption ACKs etc. Each Consumer will have their own group.

## Super-Cluster (with Jetstream)

First create a simple cluster without any gateway configuration and then create the following stream:

```bash
nats stream new rides --subjects 'ride.accepted, ride.finish' --max-age '5m' --max-bytes '10m' --replicas 2 --storage memory --retention limits --discard old

nats pub --count 10 ride.accepted 'ride {{ID}} started on {{Time}}'
```

Next upgrade its configuration to have gateway and also create a new cluster to form a super cluster and see how it works with Jetstream.
Then you can see streams in both regions, but each stream has its leader in its cluster.

```bash
nats stream report
nats server request gateways --user admin --password amdin | jq
```

Last step is to create a new stream in the new cluster to see it will be synced to the old cluster.

```bash
nats stream new murche --subjects 'ride.eta' --max-age '5m' --max-bytes '10m' --replicas 2 --storage memory --retention limits --discard old
```

## Enabling Authentication

In a scenario where the NATS cluster is already set up and users are actively producing and consuming from it,
the goal is to enable authentication without causing any downtime.

To enable authentication with zero downtime in a NATS cluster that currently lacks any form of authentication,
you can follow these steps:

1. Define users and passwords: Begin by creating a list of users and their corresponding passwords.
   Determine the access privileges and permissions for each user based on your requirements.
   This step can be completed offline without affecting the existing cluster.
2. Communicate new authentication requirements to clients: Once the user credentials are established,
   inform all clients (producers and consumers) about the upcoming authentication process.
   Request them to modify their configurations to include the username and password when connecting to the NATS cluster.
   (They can send usernames and passwords into the cluster without having any issue before enabling the authentication)
3. Enable authentication
4. Monitor and troubleshoot

By following these steps, you can effectively enable authentication on the NATS cluster without causing any downtime
for the existing producers and consumers.

### System Account

By enabling authentication, you can define an account (again, accounts are like tenants to NATS) to be a system account.
Using the system account you can read system events and APIs, so you can have access into the systematic commands of `natscli` too.
