# Developing eider-aws

The plan and its issues are in [#13](https://github.com/eider-lang/eider-aws/issues/13).

## How it's tested

- `aws.sigv4` passes every case of AWS's SigV4 test suite (aws-c-auth's
  `tests/aws-signing-test-suite/v4`, header and query forms: `tests/sigv4_suite_test.ei`) and
  reproduces the S3 reference's example signatures (`tests/sigv4_test.ei`).
- `aws.credentials` passes the profile-chain, ECS and IMDS cases the Rust SDK's tests use
  (`tests/credentials_suite_test.ei`, from smithy-rs at a pinned commit).
- The endpoint rules pass every service's own endpoint tests from its model, 1763 of them
  (`tests/endpoints_*_test.ei`); eider-smithy tests the engine itself.
- Every client request and response case of Smithy's AWS protocol tests runs against generated
  clients (`tests/protocol_*_test.ei`); `tests/s3_features_test.ei` and
  `tests/event_streams_test.ei` cover what those don't.
- `checks/protocols.ei` calls DynamoDB, SQS, STS, S3 and Lambda (one per wire protocol)
  against a local stand-in that checks each request and answers it, errors included.
- `examples/lambda-echo` runs against a stand-in of the Lambda runtime API.
- `live/` calls real AWS (or the emulator): every service, round trips with S3, DynamoDB, SQS,
  SNS, Secrets Manager, SSM, CloudWatch Logs and EventBridge, and the waiters. It creates only
  resources named `eider-aws-test-*` and deletes them. Not part of `scripts/test.sh`.

## Commands

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run tests/*.ei against their .out files, and the checks
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
sh scripts/generate.sh  # regenerate the services and protocol tests (eider-smithy's smithy-gen)
```
