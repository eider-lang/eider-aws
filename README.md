# eider-aws

**An AWS SDK for [Eider](https://github.com/eider-lang/eider-lang) services: a typed client for every AWS service, and a runtime for Lambda functions.**

[Reference](docs/reference.md) · [Credentials](docs/reference.md#credentials) · [Streaming](docs/reference.md#streaming) · [Lambda](docs/reference.md#running-on-lambda)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. Every service module compiles, but **most have not been called against AWS**.
> Try the calls you need on a test account first. The TLS library under it, eider-tls, has had no outside audit.

- **One package for all of AWS.** There is a client for each of the 459 services AWS publishes a model for, generated from those models.
  Only the ones you import are compiled into your program.
- **Your existing setup works.** It reads the same environment variables, profiles and credential sources as the AWS CLI: SSO, assumed
  roles, ECS, EKS and EC2.
- **Retries built in.** Throttling and passing failures are tried again with backoff, and expired credentials are refreshed.
- **Large objects, small memory.** Bodies can be sent and read a piece at a time, and `aws.s3_transfer` moves S3 files in parts.
- **DynamoDB with your own types.** Records become items and back. Batches of any size are split up, and what DynamoDB leaves undone is
  sent again.
- **Lambda functions in Eider.** The runtime client works with `provided.al2023`.

## Get started

```sh
eider add aws --git https://github.com/eider-lang/eider-aws.git --version 0.13.0
```

This grants the package `clock`, `fs`, `io`, `net` and `threads`. Then `import aws.client` and the services you use, such as
`import aws.dynamodb`. The names are AWS's without dashes; Lambda is `aws.lambda_`.

## Examples

### Call a service

`client.load()` finds the region and the credentials as the AWS CLI does. This program needs an AWS account with a table `visits`
whose key is the string `pk`.

```rust
import aws.client
import aws.dynamodb

fn put_and_get(table: String) -> Result[Option[dynamodb.AttributeValue], client.Error] uses net, io, clock, threads, fs {
    let cfg = match client.load() {
        Ok(c) => c
        Err(m) => return Err(client.invalid(m))
    }
    let db = match dynamodb.new(cfg) {
        Ok(d) => d
        Err(m) => return Err(client.invalid(m))
    }
    let mut p = dynamodb.new_put_item_input(table.copy())
    p.item.insert(String.from("pk"), dynamodb.AttributeValue_S(String.from("user#1")))
    p.item.insert(String.from("visits"), dynamodb.AttributeValue_N(String.from("1")))
    dynamodb.put_item(db, p)?

    let mut g = dynamodb.new_get_item_input(table)
    g.key.insert(String.from("pk"), dynamodb.AttributeValue_S(String.from("user#1")))
    let out = dynamodb.get_item(db, g)?
    // item is None when there is no such key
    match out.item {
        Some(item) => Ok(item.get(String.from("visits")))
        None => Ok(None)
    }
}

fn main() uses net, io, clock, threads, fs {
    match put_and_get(String.from("visits")) {
        Ok(Some(dynamodb.AttributeValue_N(n))) => print("visits: {n}")
        Ok(_) => print("no visits")
        Err(e) => print(client.error_text(e))
    }
}
```

### Records as DynamoDB items

This one runs without AWS:

```rust
import std.serialization
import aws.client
import aws.dynamodb_item

@[derive(Serialize, Deserialize)]
type User = { id: String, visits: i64, email: Option[String] }

fn main() uses io {
    let item = dynamodb_item.to_item(User(String.from("user#1"), 3, None)).unwrap()
    print("{item.len()} attributes")               // 2 attributes: an absent option is left out
    match dynamodb_item.from_item[User](item) {
        Ok(u) => print("{u.id}: {u.visits}")       // user#1: 3
        Err(e) => print(client.error_text(e))
    }
}
```

### A Lambda function

It answers each event with the event itself.

```rust
import aws.lambda_runtime

fn serve() uses io, net, clock, threads {
    let rt = match lambda_runtime.from_env() {
        Ok(x) => x
        Err(m) => { print(m); return }
    }
    while true {
        let inv = match lambda_runtime.next(rt) {
            Ok(i) => i
            Err(m) => { print(m); return }
        }
        match lambda_runtime.respond(rt, inv, inv.event.copy()) {
            Ok(_) => {}
            Err(m) => { print(m); return }
        }
    }
}

fn main() uses io, net, clock, threads { serve() }
```

[Running on Lambda](docs/reference.md#running-on-lambda) says how to build and deploy it.

## What else is in the box

| Topic | |
|---|---|
| [Configuration](docs/reference.md#configuration), [credentials](docs/reference.md#credentials), [retries](docs/reference.md#retries) | What is read from where, and what is tried again |
| [S3](docs/reference.md#s3) | Large files in parts, presigned URLs |
| [Streaming](docs/reference.md#streaming) | Bodies in pieces, event streams, streams both ways |
| [DynamoDB](docs/reference.md#dynamodb) | Items, batches, transactions, change streams |
| [SQS message checksums](docs/reference.md#sqs-message-checksums) | What is checked, and what a mismatch means |
| [Testing locally](docs/reference.md#testing-your-service-locally) | Using the AWS Emulator |
| [Signing directly](docs/reference.md#signing-directly) | Signature Version 4 without a client |

## Limits

- `iotdataplane` doesn't work: its endpoint takes TLS 1.2 only, and Eider's TLS speaks 1.3
  ([#16](https://github.com/eider-lang/eider-aws/issues/16)).
- `aws.s3_transfer` moves one part at a time.
- There is no SigV4a (multi-region access points) and no session signing for S3 Express directory buckets.

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then the tests and the checks against local stand-ins
sh scripts/generate.sh  # regenerate the services and protocol tests
```

[docs/development.md](docs/development.md) says what is tested, and how. The service modules are generated, so changes to them belong
in [eider-smithy](https://github.com/eider-lang/eider-smithy).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
Material from other projects, such as test data and code generated from their definitions,
stays under its own licence.
