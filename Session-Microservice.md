The Session Microservice would be used in primarily maintaining user request logs along with login data to maintain and update timeout values.

## Dependencies
- Node
- Redis

## Tech
- NodeJS
- Express
- Redis

Port: 3500
 
## How to run

```shell
$ cd scrapbook-session-service
$ npm install
$ npm run dev
```

## Why Redis?

- Light weight
- In memory
- Faster gets (O(1))