# Ideas, Projects and Future Versions

## Migrating to Typescript

When we started the SDK, [Typescript](http://www.typescriptlang.com) wasn't very popular, it was only a preview. We decided to wait until
the project matures before adopting it. The current state of Typescript is stable and tooling has caught up. We are definitely considering
migrating the whole SDK to Typescript: although it wouldn't change anything for the customer, it would provide us a lot more safety during
development and would save us a lot of tests. We are definitely considering this.

## Using promises

The current API form (nodebacks, or callbacks) works well but causes many levels of code nesting that are not exactly elegant.
We are maintaining a form of API that makes it promisifiable using promise libraries such as bluebird but we are definitely considering the following
approach for the future:

- test for each function if a callback function has been passed:
- if yes, use the callback function
- if not, return a promise

## Terminating compatibility for older versions of Node.js

Currently the SDK is compatible with versions of Node.js all the way back to Node 0.10. That is because we want our SDK to
work with all versions of node that can be found by default on devices such as Raspberry Pi, Intel Edison, BeagleBoards etc.