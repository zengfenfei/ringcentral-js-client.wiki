# RingCentral Client Preview Release

This is the RingCentral Client review release published on a github branch(https://github.com/zengfenfei/ringcentral-js-client/tree/releases), there are a few special apis are not implemented yet.

## Getting started

### Install

`npm install https://github.com/zengfenfei/ringcentral-js-client#releases --save`

### For Typescript or ES6 users
```typescript
import RingcentralClient from "ringcentral-client";

let RcSdk; // Create your Ringcentral JS sdk and login
let client = new RingcentralClient(RcSdk);
client.account().get().then(function(accountInfo) {
console.log(accountInfo)
});
```

### For commonjs users
```typescript
var RingcentralClient = require("ringcentral-client").default; // Don't forget the `default`

var RcSdk; // Create your Ringcentral JS sdk and login
var client = new RingcentralClient(RcSdk);
client.account().get().then(function(accountInfo) {
console.log(accountInfo)
});
```