# Ways

## Callbacks

- nesting prob

## ES2016 Promises

- nesting prob

![](https://github.com/user-attachments/assets/72112acb-b576-4263-b44f-5336df75947e)

![](https://github.com/user-attachments/assets/912b9270-2c79-4639-9e26-37bb306e2808)

![](https://github.com/user-attachments/assets/fe49ed69-006d-4ebb-92f3-d5873605d646)

### ES2016 Generators (and Coroutines)

- Syntactic sugar over Promises
- Need corouting libs. 
- Generator by itself is like `Goto`

![](https://github.com/user-attachments/assets/815ed48a-b34b-4cab-a1d4-c79f8a777e8a)

![](https://github.com/user-attachments/assets/fe997cb2-0247-433b-a5e5-40c64757a528)

### ES2017 Async and Await 

- Syntactic sugar over Promises
- Not yet native
     - Majority of ES7 features including async/await have not been natively implemented (11 July 2016). 
     - Native in current Chrome, Node.js but still needs to be transpiled with Babel for most projects (8 Mar 2018).

![](https://github.com/user-attachments/assets/f2f8f7eb-ed91-4a0e-8cb9-7f1eeb3bdf2a)

Bad way:

![](https://github.com/user-attachments/assets/e090684d-2e65-4cd3-ab53-12d5b88c284f)

![](https://github.com/user-attachments/assets/e4dac55f-274e-464e-9e8c-8feab91cc51d)

## RxJS (ReactiveX) Observables

- https://www.youtube.com/playlist?list=PL55RiY5tL51pHpagYcrN9ubNLVXF8rGVi
- https://itnext.io/javascript-promises-vs-rxjs-observables-de5309583ca2
- https://levelup.gitconnected.com/promise-vs-observable-vs-stream-165a310e886f

![](https://github.com/user-attachments/assets/08be1459-7ac0-47fa-86bc-7cc253d96c5d)

### Idea of Pull vs Push

![](https://github.com/user-attachments/assets/8a0b31d2-7216-4d7b-af0a-d86d3e5a7f69)

![](https://github.com/user-attachments/assets/ba7d44bd-3800-4779-a61f-1928f6830139)

![](https://github.com/user-attachments/assets/ae4ff808-e334-4936-9620-253803264fd5)

# Async in Vue

1. `vue-async-function`: https://xebia.com/blog/next-generation-async-functions-with-vue-async-function/
     - https://www.npmjs.com/package/vue-async-function
2. `transform-regenerator` & `polyfill`: https://stackoverflow.com/questions/46389267/using-async-await-with-webpack-simple-configuration-throwing-error-regeneratorr/46734082
     - https://www.npmjs.com/package/@babel/plugin-transform-regenerator
          - https://babeljs.io/docs/en/next/babel-plugin-transform-regenerator.html
     - https://babeljs.io/docs/en/babel-polyfill
3. Bluebird: https://github.com/atabegruslan/Travel-Blog-Laravel-5-8/commit/9d710ec1b307a5922bf35304e260ff758f5e79ea
     - https://www.npmjs.com/package/bluebird

# Good reads

- https://hackernoon.com/async-await-generators-promises-51f1a6ceede2 <sup>Good - first half</sup>
- https://blog.benestudio.co/async-await-vs-coroutines-vs-promises-eaedee4e0829 <sup>Good</sup>
- https://www.freecodecamp.org/news/write-modern-asynchronous-javascript-using-promises-generators-and-coroutines-5fa9fe62cf74/ <sup>Recap</sup>

---

# Workers

- https://github.com/atabegruslan/Notes/wiki/Comparisons#workers
- https://www.youtube.com/watch?v=-JE8P2TiJEg
- https://docs.deno.com/runtime/manual/runtime/workers#workers
- https://partytown.builder.io/
