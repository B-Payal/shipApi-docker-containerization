# ShipAPI — Docker Log

## App Analysis
Start script: "node src/server.js"
Port: 3000
Prisma dependency: yes , for docker it means that schema is loaded and prisma client is generated
Environment variables needed: DATABSE_URL , PORT , JWT_SECRET

## Build Log
Command: docker build -t shipapi-backend .

Build output (paste trimmed output here):
[+] Building 53.9s (12/12) FINISHED                                                                                    docker:desktop-linux 
 => [internal] load build definition from Dockerfile                                                                                   0.0s
 => => transferring dockerfile: 241B                                                                                                   0.0s 
 => [internal] load metadata for docker.io/library/node:20-alpine                                                                      1.2s
 => [internal] load .dockerignore                                                                                                      0.1s
 => => transferring context: 133B                                                                                                      0.0s
 => [1/7] FROM docker.io/library/node:20-alpine@sha256:fb4cd12c85ee03686f6af5362a0b0d56d50c58a04632e6c0fb8363f609372293                0.1s
 => => resolve docker.io/library/node:20-alpine@sha256:fb4cd12c85ee03686f6af5362a0b0d56d50c58a04632e6c0fb8363f609372293                0.1s
 => [internal] load build context                                                                                                      0.0s
 => => transferring context: 51.66kB                                                                                                   0.0s
 => CACHED [2/7] WORKDIR /app                                                                                                          0.0s
 => [3/7] COPY package*.json ./                                                                                                        0.1s
 => [4/7] RUN npm ci --omit=dev                                                                                                       39.2s
 => [5/7] COPY prisma ./prisma/                                                                                                        0.1s
 => [6/7] RUN npx prisma generate                                                                                                      3.6s
 => [7/7] COPY . .                                                                                                                     0.2s 
 => exporting to image                                                                                                                 8.9s 
 => => exporting layers                                                                                                                6.4s 
 => => exporting manifest sha256:b86685c445593a0af634df5cbc86b2b8492fa90cec4d436026c5023dff4361c1                                      0.1s 
 => => exporting config sha256:29108559e7d7a15de8657912ff720f99f5964c7d8b75d6fdb80bdac67e5d257b                                        0.0s 
 => => exporting attestation manifest sha256:3c05d701cf174d9fe3fc0432fe97571df6ad06117e2c422880895bf0ceb08131                          0.1s 
 => => exporting manifest list sha256:28eb2af99ac8a142b9cc6daa58ab5d7de93324a26a5ddf2cce494c7d14fdeb22                                 0.0s
 => => naming to docker.io/library/shipapi:latest                                                                                      0.0s
 => => unpacking to docker.io/library/shipapi:latest   

Layer caching evidence (paste second build output showing CACHED):
+] Building 2.8s (13/13) FINISHED docker:desktop-li
 => [internal] load build definition from Doc  0.0s
 => => transferring dockerfile: 241B           0.0s
 => [internal] load metadata for docker.io/li  1.8s
 => [auth] library/node:pull token for regist  0.0s
 => [internal] load .dockerignore              0.0s
 => => transferring context: 133B              0.0s
 => [1/7] FROM docker.io/library/node:20-alpi  0.1s
 => => resolve docker.io/library/node:20-alpi  0.1s
 => [internal] load build context              0.1s
 => => transferring context: 1.07kB            0.1s
 => CACHED [2/7] WORKDIR /app                  0.0s
 => CACHED [3/7] COPY package*.json ./         0.0s
 => CACHED [4/7] RUN npm ci --omit=dev         0.0s
 => CACHED [5/7] COPY prisma ./prisma/         0.0s
 => CACHED [6/7] RUN npx prisma generate       0.0s
 => [7/7] COPY . .                             0.1s
 => exporting to image                         0.4s
 => => exporting layers                        0.1s
 => => exporting manifest sha256:7b2c5b432f34  0.0s
 => => exporting config sha256:d362a238395b83  0.0s
 => => exporting attestation manifest sha256:  0.0s
 => => exporting manifest list sha256:fa12078  0.0s
 => => naming to docker.io/library/shipapi:la  0.0s
 => => unpacking to docker.io/library/shipapi  0.1s


## Run and Health Check
Run command: docker run --env-file .env -p 3000:3000 --name shipApi-in  -d shipapi

docker ps output:
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                                         NAMES
9a99f9ad16d5   shipapi   "docker-entrypoint.s…"   5 seconds ago   Up 4 seconds   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp   shipApi-in

curl http://localhost:3000/health response:
{"status":"ok","timestamp":"2026-06-19T05:11:01.639Z"}

HTTP Status: 200

## Observations

 did i write backend service name wrong accordin to assignment
 this error is occuring 
 still thsi error

Since there is no prisma/migrations folder, the database has no tables yet.

Use prisma db push instead of migrate deploy.

Update your backend build command:

buildCommand: npm install && npx prisma generate && npx prisma db push

Then:

Commit and push:
git add render.yaml
git commit -m "fix: create database schema during deploy"
git push
Redeploy the backend.

db push will read schema.prisma and create tables like User in the Render PostgreSQL database.

After redeployment, check the logs. You should see something similar to:

Prisma schema loaded
Database synced successfully

Then try Signup again.

If you get another error, paste the new Render log, but the public.User does not exist error should disappear once db push runs successfully.

i just edited build command in render

That's fine for testing.

If you changed the build command directly in Render to:

npm install && npx prisma generate && npx prisma db push

then:

Save the change.
Redeploy the backend.
Watch the deploy logs.

You're looking for messages indicating Prisma synced the schema successfully.

One more thing

For the assignment submission, don't forget to also update render.yaml in your repository later:

buildCommand: npm install && npx prisma generate && npx prisma db push

and commit/push it.

Otherwise:

Your deployed service works ✅
But the grader won't see the fix in your PR ❌
After redeploy

Try Signup again.

If it still fails, paste the new backend logs. If db push ran correctly, the public.User does not exist error should be gone.

node_modules
.env
.env.*
.env.local
.git
.gitignore
dist
coverage
*.md
npm-debug.log is this correct syntax for .dockerignore

If docker run -d ... returned a container ID but docker ps shows nothing, it usually means:

✅ Container started
❌ Container immediately crashed and exited

Check all containers (including stopped ones):

docker ps -a

You'll likely see something like:

CONTAINER ID   IMAGE     STATUS
abc123         shipapi   Exited (1) 5 seconds ago

Then inspect the logs:

docker logs shipapi-container

or if the name wasn't created:

docker logs <container_id>

Common causes:

Missing environment variables in .env
App crashes on startup
Database connection failure
Port mismatch
Missing dependencies

Also verify the image exists:

docker images

and check the container status:

docker ps -a

Paste the output of:

docker ps -a
docker logs shipapi-container

and I can tell you exactly why it exited.

Pasted text(9).txt
Document

It looks like your last message came through empty.

If you're still debugging the Docker issue, run these commands and paste the output:

docker ps -a

and

docker logs shipapi-container

Those two outputs will tell us why the container isn't showing up in docker ps.

A very common pattern is:

docker run ... -d
→ returns container ID

docker ps
→ nothing

docker ps -a
→ Exited (1)

which means the application crashed immediately on startup. The logs will show the exact reason.

Pasted text(10).txt
Document
log 

The log shows the problem very clearly:

PrismaClientInitializationError:
Unable to require libquery_engine-linux-musl.so.node

Error loading shared library libssl.so.1.1:
No such file or directory

You're using:

FROM node:20-alpine

and Prisma is trying to use a native engine that needs OpenSSL libraries that aren't available in that Alpine image.

Easiest fix

Switch from Alpine to the regular Node image:

FROM node:20

or

FROM node:20-slim

Then rebuild:

docker build -t shipapi .
docker run --env-file .env -p 3000:3000 shipapi
Alternative (keep Alpine)

Install OpenSSL compatibility packages:

FROM node:20-alpine

RUN apk add --no-cache openssl

However, with Prisma, Alpine can still be finicky depending on the Prisma version and generated binary target. For assignments, the safer solution is usually:

FROM node:20-slim
Also regenerate Prisma client

After changing the base image, ensure your Dockerfile contains:

COPY prisma ./prisma/
RUN npx prisma generate

and rebuild with no cache:

docker build --no-cache -t shipapi .

Try changing the first line to:

FROM node:20-slim

and rebuild. That fixes this exact Prisma/OpenSSL error in most cases.

Pasted text(11).txt
Document
 still this error

If you're still getting the same Prisma/OpenSSL error after switching to node:20-slim, I need to see your current Dockerfile and the latest error log.

A common fix for Prisma is:

FROM node:20-slim

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY prisma ./prisma/
RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["npm", "start"]

And then rebuild without cache:

docker build --no-cache -t shipapi .

If the error persists, Prisma may have been generated on your host machine with the wrong binary target. In that case:

Delete node_modules
Delete any generated Prisma client
Rebuild the image from scratch

Please paste:

Your current Dockerfile
The latest docker logs shipapi-container output

The exact error message will tell us whether it's still OpenSSL-related or a different Prisma binary issue.

FROM node:20-slim

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY prisma ./prisma/

RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["node" , "src/server.js"]


I see a likely problem.

Your Dockerfile has:

RUN npm ci --omit=dev

COPY prisma ./prisma/

RUN npx prisma generate

If prisma is in your devDependencies (which it usually is), then:

npm ci --omit=dev

does not install Prisma CLI.

Then npx prisma generate either fails or generates an incomplete client.

Try this instead:

FROM node:20-slim

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY prisma ./prisma/

RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["node", "src/server.js"]

Then rebuild completely:

docker build --no-cache -t shipapi .

and run:

docker run --env-file .env -p 3000:3000 --name shipapi-container shipapi

If it still throws the OpenSSL error, I need the new log after rebuilding with this Dockerfile, because then the issue is likely in your Prisma version or schema.prisma binary targets rather than Docker itself.

docker logs shipApi
Server running on port 3000
prisma:warn Prisma failed to detect the libssl/openssl version to use, and may not work as expected. Defaulting to "openssl-1.1.x".
Please manually install OpenSSL via apt-get update -y && apt-get install -y openssl and try installing Prisma again. If you're running Prisma on Docker, add this command to your Dockerfile, or switch to an image that already has OpenSSL installed.
/app/node_modules/@prisma/client/runtime/library.js:111
${r},A(n,!0));this.name="RequestError";this.code="P5010"}};w(kr,"RequestError");async function ct(e,t,r=n=>n){let n=t.clientVersion;try{return typeof fetch=="function"?await r(fetch)(e,t):await r(to)(e,t)}catch(i){let o=i.message??"Unknown error";throw new kr(o,{clientVersion:n})}}function im(e){return{...e.headers,"Content-Type":"application/json"}}function om(e){return{method:e.method,headers:im(e)}}function sm(e,t){return{text:()=>Promise.resolve(Buffer.concat(e).toString()),json:()=>Promise.resolve().then(()=>JSON.parse(Buffer.concat(e).toString())),ok:t.statusCode>=200&&t.statusCode<=299,status:t.statusCode,url:t.url,headers:new ro(t.headers)}}async function to(e,t={}){let r=am("https"),n=om(t),i=[],{origin:o}=new URL(e);return new Promise((s,a)=>{let l=r.request(e,n,u=>{let{statusCode:c,headers:{location:p}}=u;c>=301&&c<=399&&p&&(p.startsWith("http")===!1?s(to(${o}${p},t)):s(to(p,t))),u.on("data",d=>i.push(d)),u.on("end",()=>s(sm(i,u))),u.on("error",a)});l.on("error",a),l.end(t.body??"")})}var am=typeof require<"u"?require:()=>{},ro=class{constructor(t={}){this.headers=new Map;for(let[r,n]of Object.entries(t))if(typeof n=="string")this.headers.set(r,n);else if(Array.isArray(n))for(let i of n)this.headers.set(r,i)}append(t,r){this.headers.set(t,r)}delete(t){this.headers.delete(t)}get(t){return this.headers.get(t)??null}has(t){return this.headers.has(t)}set(t,r){this.headers.set(t,r)}forEach(t,r){for(let[n,i]of this.headers)t.call(r,i,n,this)}};var lm=/^[1-9][0-9]*\.[0-9]+\.[0-9]+$/,ll=L("prisma:client:dataproxyEngine");async function um(e,t){let r=al["@prisma/engines-version"],n=t.clientVersion??"unknown";if(process.env.PRISMA_CLIENT_DATA_PROXY_CLIENT_VERSION)return process.env.PRISMA_CLIENT_DATA_PROXY_CLIENT_VERSION;if(e.includes("accelerate")&&n!=="0.0.0"&&n!=="in-memory")returnn;let[i,o]=n?.split("-")??[];if(o===void 0&&lm.test(i))return i;if(o!==void 0||n==="0.0.0"||n==="in-memory"){if(e.startsWith("localhost")||e.startsWith("127.0.0.1"))return"0.0.0";let[s]=r.split("-")??[],[a,l,u]=s.split("."),c=cm(<=${a}.${l}.${u}),p=await ct(c,{clientVersion:n});if(!p.ok)throw new Error(Failed to fetch stable Prisma version, unpkg.com status ${p.status} ${p.statusText}, response body: ${await p.text()||"<empty body>"});let d=await p.text();ll("length of body fetched from unpkg.com",d.length);let f;try{f=JSON.parse(d)}catch(g){throw console.error("JSON.parse error: body fetched from unpkg.com: ",d),g}return f.version}throw new lt("Only major.minor.patch versions are supported by Accelerate.",{clientVersion:n})}async function ul(e,t){let r=await um(e,t);return ll("version",r),r}function cm(e){return encodeURI(https://unpkg.com/prisma@${e}/package.json)}var cl=3,no=L("prisma:client:dataproxyEngine"),io=class{constructor({apiKey:t,tracingHelper:r,logLevel:n,logQueries:i,engineHash:o}){this.apiKey=t,this.tracingHelper=r,this.logLevel=n,this.logQueries=i,this.engineHash=o}build({traceparent:t,interactiveTransaction:r}={}){let n={Authorization:Bearer ${this.apiKey},"Prisma-Engine-Hash":this.engineHash};this.tracingHelper.isEnabled()&&(n.traceparent=t??this.tracingHelper.getTraceParent()),r&&(n["X-transaction-id"]=r.id);let i=this.buildCaptureSettings();return i.length>0&&(n["X-capture-telemetry"]=i.join(", ")),n}buildCaptureSettings(){let t=[];return this.tracingHelper.isEnabled()&&t.push("tracing"),this.logLevel&&t.push(this.logLevel),this.logQueries&&t.push("query"),t}},Dr=class{constructor(t){this.name="DataProxyEngine";ol(t),this.config=t,this.env={...t.env,...typeof process<"u"?process.env:{}},this.inlineSchema=il(t.inlineSchema),this.inlineDatasources=t.inlineDatasources,this.inlineSchemaHash=t.inlineSchemaHash,this.clientVersion=t.clientVersion,this.engineHash=t.engineVersion,this.logEmitter=t.logEmitter,this.tracingHelper=t.tracingHelper}apiKey(){return this.headerBuilder.apiKey}version(){return this.engineHash}async start(){this.startPromise!==void 0&&await this.startPromise,this.startPromise=(async()=>{let[t,r]=this.extractHostAndApiKey();this.host=t,this.headerBuilder=new io({apiKey:r,tracingHelper:this.tracingHelper,logLevel:this.config.logLevel,logQueries:this.config.logQueries,engineHash:this.engineHash}),this.remoteClientVersion=await ul(t,this.config),no("host",this.host)})(),await this.startPromise}async stop(){}propagateResponseExtensions(t){t?.logs?.length&&t.logs.forEach(r=>{switch(r.level){case"debug":case"error":case"trace":case"warn":case"info":break;case"query":{let n=typeof r.attributes.query=="string"?r.attributes.query:"";if(!this.tracingHelper.isEnabled()){let[i]=n.split("/* traceparent");n=i}this.logEmitter.emit("query",{query:n,timestamp:sl(r.timestamp),duration:Number(r.attributes.duration_ms),params:r.attributes.params,target:r.attributes.target})}}}),t?.traces?.length&&this.tracingHelper.createEngineSpan({span:!0,spans:t.traces})}onBeforeExit(){throw new Error('"beforeExit" hook is not applicable to the remote query engine')}async url(t){return await this.start(),https://${this.host}/${this.remoteClientVersion}/${this.inlineSchemaHash}/${t}}async uploadSchema(){let t={name:"schemaUpload",internal:!0};return this.tracingHelper.runInChildSpan(t,async()=>{let r=await ct(await this.url("schema"),{method:"PUT",headers:this.headerBuilder.build(),body:this.inlineSchema,clientVersion:this.clientVersion});r.ok||no("schema response status",r.status);let n=await Or(r,this.clientVersion);if(n)throw this.logEmitter.emit("warn",{message:Error while uploading schema: ${n.message},timestamp:new Date,target:""}),n;this.logEmitter.emit("info",{message:Schema (re)uploaded (hash: ${this.inlineSchemaHash}),timestamp:new Date,target:""})})}request(t,{traceparent:r,interactiveTransaction:n,customDataProxyFetch:i}){return this.requestInternal({body:t,traceparent:r,interactiveTransaction:n,customDataProxyFetch:i})}async requestBatch(t,{traceparent:r,transaction:n,customDataProxyFetch:i}){let o=n?.kind==="itx"?n.options:void 0,s=Ft(t,n),{batchResult:a,elapsed:l}=await this.requestInternal({body:s,customDataProxyFetch:i,interactiveTransaction:o,traceparent:r});return a.map(u=>"errors"in u&&u.errors.length>0?st(u.errors[0],this.clientVersion,this.config.activeProvider):{data:u,elapsed:l})}requestInternal({body:t,traceparent:r,customDataProxyFetch:n,interactiveTransaction:i}){return this.withRetry({actionGerund:"querying",callback:async({logHttpCall:o})=>{let s=i?${i.payload.endpoint}/graphql:await this.url("graphql");o(s);let a=await ct(s,{method:"POST",headers:this.headerBuilder.build({traceparent:r,interactiveTransaction:i}),body:JSON.stringify(t),clientVersion:this.clientVersion},n);a.ok||no("graphql response status",a.status),await this.handleError(await Or(a,this.clientVersion));let l=await a.json(),u=l.extensions;if(u&&this.propagateResponseExtensions(u),l.errors)throw l.errors.length===1?st(l.errors[0],this.config.clientVersion,this.config.activeProvider):new B(l.errors,{clientVersion:this.config.clientVersion});return l}})}async transaction(t,r,n){let i={start:"starting",commit:"committing",rollback:"rolling back"};return this.withRetry({actionGerund:${i[t]} transaction,callback:async({logHttpCall:o})=>{if(t==="start"){let s=JSON.stringify({max_wait:n.maxWait,timeout:n.timeout,isolation_level:n.isolationLevel}),a=await this.url("transaction/start");o(a);let l=await ct(a,{method:"POST",headers:this.headerBuilder.build({traceparent:r.traceparent}),body:s,clientVersion:this.clientVersion});await this.handleError(await Or(l,this.clientVersion));let u=await l.json(),c=u.extensions;c&&this.propagateResponseExtensions(c);let p=u.id,d=u["data-proxy"].endpoint;return{id:p,payload:{endpoint:d}}}else{let s=${n.payload.endpoint}/${t};o(s);let a=await ct(s,{method:"POST",headers:this.headerBuilder.build({traceparent:r.traceparent}),clientVersion:this.clientVersion});await this.handleError(await Or(a,this.clientVersion));let u=(await a.json()).extensions;u&&this.propagateResponseExtensions(u);return}}})}extractHostAndApiKey(){let t={clientVersion:this.clientVersion},r=Object.keys(this.inlineDatasources)[0],n=Nt({inlineDatasources:this.inlineDatasources,overrideDatasources:this.config.overrideDatasources,clientVersion:this.clientVersion,env:this.env}),i;try{i=new URL(n)}catch{throw new at(Error validating datasource \${r}\: the URL must start with the protocol \prisma://\,t)}let{protocol:o,host:s,searchParams:a}=i;if(o!=="prisma:"&&o!=="prisma+postgres:")throw new at(Error validating datasource \${r}\: the URL must start with the protocol \prisma://\,t);let l=a.get("api_key");if(l===null||l.length<1)throw new at(Error validating datasource \${r}\: the URL must contain a valid API key,t);return[s,l]}metrics(){throw new lt("Metrics are not yet supported for Accelerate",{clientVersion:this.clientVersion})}async withRetry(t){for(let r=0;;r++){let n=i=>{this.logEmitter.emit("info",{message:Calling ${i} (n=${r}),timestamp:new Date,target:""})};try{return await t.callback({logHttpCall:n})}catch(i){if(!(i instanceof se)||!i.isRetryable)throw i;if(r>=cl)throw i instanceof Mt?i.cause:i;this.logEmitter.emit("warn",{message:Attempt ${r+1}/${cl} failed for ${t.actionGerund}: ${i.message??"(unknown)"},timestamp:new Date,target:""});let o=await nl(r);this.logEmitter.emit("warn",{message:Retrying after ${o}ms,timestamp:new Date,target:""})}}}async handleError(t){if(t instanceof ut)throw await this.uploadSchema(),new Mt({clientVersion:this.clientVersion,cause:t});if(t)throw t}applyPendingMigrations(){throw new Error("Method not implemented.")}};function pl(e){if(e?.kind==="itx")return e.options.id}var so=k(require("os")),dl=k(require("path"));var oo=Symbol("PrismaLibraryEngineCache");function pm(){let e=globalThis;return e[oo]===void 0&&(e[oo]={}),e[oo]}function dm(e){let t=pm();if(t[e]!==void 0)return t[e];let r=dl.default.toNamespacedPath(e),n={exports:{}},i=0;return process.platform!=="win32"&&(i=so.default.constants.dlopen.RTLD_LAZY|so.default.constants.dlopen.RTLD_DEEPBIND),process.dlopen(n,r,i),t[e]=n.exports,n.exports}var ml={async loadLibrary(e){let t=await Yn(),r=await za("library",e);try{return e.tracingHelper.runInChildSpan({name:"loadLibrary",internal:!0},()=>dm(r))}catch(n){let i=ui({e:n,platformInfo:t,id:r});throw new R(i,e.clientVersion)}}};var ao,fl={async loadLibrary(e){let{clientVersion:t,adapter:r,engineWasm:n}=e;if(r===void0)throw new R(The \adapter\ option for \PrismaClient\ is required in this context (${In().prettyName}),t);if(n===void 0)throw new R("WASM engine was unexpectedly undefined",t);ao===void 0&&(ao=(async()=>{let o=n.getRuntime(),s=await n.getQueryEngineWasmModule();if(s==null)throw new R("The loaded wasm module was unexpectedly undefined or null once loaded",t);let a={"./query_engine_bg.js":o},l=new WebAssembly.Instance(s,a);return o.__wbg_set_wasm(l.exports),o.QueryEngine})());let i=await ao;return{debugPanic(){return Promise.reject("{}")},dmmf(){return Promise.resolve("{}")},version(){return{commit:"unknown",version:"unknown"}},QueryEngine:i}}};var mm="P2036",Ae=L("prisma:client:libraryEngine");function fm(e){return e.item_type==="query"&&"query"in e}function gm(e){return"level"in e?e.level==="error"&&e.message==="PANIC":!1}var gl=[...Jn,"native"],_r=class{constructor(t,r){this.name="LibraryEngine";this.libraryLoader=r??ml,t.engineWasm!==void 0&&(this.libraryLoader=r??fl),this.config=t,this.libraryStarted=!1,this.logQueries=t.logQueries??!1,this.logLevel=t.logLevel??"error",this.logEmitter=t.logEmitter,this.datamodel=t.inlineSchema,t.enableDebugLogs&&(this.logLevel="debug");let n=Object.keys(t.overrideDatasources)[0],i=t.overrideDatasources[n]?.url;n!==void 0&&i!==void 0&&(this.datasourceOverrides={[n]:i}),this.libraryInstantiationPromise=this.instantiateLibrary()}async applyPendingMigrations(){throw new Error("Cannot call this method from this type of engine instance")}async transaction(t,r,n){await this.start();let i=JSON.stringify(r),o;if(t==="start"){let a=JSON.stringify({max_wait:n.maxWait,timeout:n.timeout,isolation_level:n.isolationLevel});o=await this.engine?.startTransaction(a,i)}else t==="commit"?o=await this.engine?.commitTransaction(n.id,i):t==="rollback"&&(o=await this.engine?.rollbackTransaction(n.id,i));let s=this.parseEngineResponse(o);if(hm(s)){let a=this.getExternalAdapterError(s);throw a?a.error:new V(s.message,{code:s.error_code,clientVersion:this.config.clientVersion,meta:s.meta})}return s}async instantiateLibrary(){if(Ae("internalSetup"),this.libraryInstantiationPromise)return this.libraryInstantiationPromise;Qn(),this.binaryTarget=await this.getCurrentBinaryTarget(),await this.loadEngine(),this.version()}async getCurrentBinaryTarget(){{if(this.binaryTarget)return this.binaryTarget;let t=await nt();if(!gl.includes(t))throw new R(Unknown ${ce("PRISMA_QUERY_ENGINE_LIBRARY")} ${ce(H(t))}. Possible binaryTargets: ${qe(gl.join(", "))} or a path tothe query engine library.
                                        

PrismaClientInitializationError: Unable to require(/app/node_modules/.prisma/client/libquery_engine-debian-openssl-1.1.x.so.node).
Prisma cannot find the required libssl system library in your system. Please install openssl and try again.

Details: libssl.so.1.1: cannot open shared object file: No such file or directory
    at Object.loadLibrary (/app/node_modules/@prisma/client/runtime/library.js:111:10243)
    at async _r.loadEngine (/app/node_modules/@prisma/client/runtime/library.js:112:448)
    at async _r.instantiateLibrary (/app/node_modules/@prisma/client/runtime/library.js:111:12599) {
  clientVersion: '5.22.0',
  errorCode: undefined
}

Node.js v20.20.2still this error

The error changed slightly, which helps.

Prisma is now looking for:

libquery_engine-debian-openssl-1.1.x.so.node

on:

node:20-slim

But modern Debian images ship with OpenSSL 3, not OpenSSL 1.1.

This usually happens because the Prisma client was generated for the wrong binary target.

Fix 1: Install OpenSSL in the image

Try:

FROM node:20-slim

RUN apt-get update -y && apt-get install -y openssl

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY prisma ./prisma/
RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["node", "src/server.js"]

Then rebuild from scratch:

docker build --no-cache -t shipapi .
Fix 2: Check schema.prisma

Open:

prisma/schema.prisma

Look for:

generator client {
  provider = "prisma-client-js"
}

or something with binaryTargets.

If you have:

generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native"]
}

change it to:

generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}

Then run:

npx prisma generate

and rebuild.

Most likely issue

Since you're on Prisma 5.22.0, the quickest thing is for me to see your entire generator client block from prisma/schema.prisma.

Paste just that section, and I'll tell you the exact binary target Prisma needs.

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Shipment {
  id          Int      @id @default(autoincrement())
  trackingId  String   @unique
  status      String   @default("PENDING")
  origin      String
  destination String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

Your schema.prisma looks fine. The problem is not the schema.

The issue is that Prisma is generating a client that expects:

debian-openssl-1.1.x

while your Docker image has OpenSSL 3.

Try updating the generator block to explicitly target OpenSSL 3:

generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}

Then rebuild everything from scratch:

docker build --no-cache -t shipapi .

If that still fails, another very common fix with Prisma 5 is to use a newer base image:

FROM node:22-slim

or install OpenSSL before generating:

RUN apt-get update && apt-get install -y openssl
Before rebuilding

Also delete any previously generated Prisma client:

rm -rf node_modules/.prisma

and then rebuild with --no-cache.

What I would try first
Change schema:
generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}
Dockerfile:
FROM node:20-slim

RUN apt-get update && apt-get install -y openssl
Rebuild:
docker build --no-cache -t shipapi .

If it still fails, paste:

your full Dockerfile,
package.json dependencies/devDependencies containing Prisma,
and the first ~20 lines of the build output around npx prisma generate.

That will pinpoint exactly which Prisma binary is being generated.

                                                                                                                                                                                                                                                                                                                                                      

PrismaClientInitializationError: Unable to require(/app/node_modules/.prisma/client/libquery_engine-debian-openssl-1.1.x.so.node).
Prisma cannot find the required libssl system library in your system. Please install openssl and try again.

Details: libssl.so.1.1: cannot open shared object file: No such file or directory
    at Object.loadLibrary (/app/node_modules/@prisma/client/runtime/library.js:111:10243)
    at async _r.loadEngine (/app/node_modules/@prisma/client/runtime/library.js:112:448)
    at async _r.instantiateLibrary (/app/node_modules/@prisma/client/runtime/library.js:111:12599) {
  clientVersion: '5.22.0',
  errorCode: undefined
}

Node.js v20.20.2

The key clue is this:

PrismaClientInitializationError: Unable to require
libquery_engine-debian-openssl-1.1.x.so.node

Prisma is still generating for OpenSSL 1.1, which means your Docker image is not using the newly generated client.

Let's force a clean rebuild.

1. Update schema.prisma
generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}
2. Update Dockerfile
FROM node:20-slim

RUN apt-get update && apt-get install -y openssl

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY prisma ./prisma/

RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["node", "src/server.js"]
3. Delete old generated Prisma files locally
rm -rf node_modules
rm -rf node_modules/.prisma
rm -rf prisma/generated

(On Windows PowerShell:)

rmdir /s /q node_modules
4. Rebuild with no cache
docker build --no-cache -t shipapi .
5. Verify during build

You should see:

RUN npx prisma generate
✔ Generated Prisma Client
6. Check the generated binary inside the image

After building:

docker run --rm shipapi ls /app/node_modules/.prisma/client

Look for:

libquery_engine-debian-openssl-3.0.x.so.node

If it still shows:

libquery_engine-debian-openssl-1.1.x.so.node

then Docker is copying a pre-generated client from somewhere or Prisma isn't regenerating correctly.

Most important question

Please paste your package.json dependencies section (the lines containing prisma and @prisma/client), because Prisma 5.22.0 should normally work with OpenSSL 3 and I want to check for a version mismatch.

{
  "name": "shipapi",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  },
  "dependencies": {
    "@prisma/client": "^5.0.0",
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.0.0",
    "express": "^4.18.0",
    "jsonwebtoken": "^9.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0",
    "prisma": "^5.0.0"
  }
} '

Your package.json versions look okay. The bigger clue is that the runtime is still looking for debian-openssl-1.1.x, which usually means the Prisma client was generated before your changes took effect.

Try this exact sequence:

1. Update schema.prisma
generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}
2. Update Dockerfile
FROM node:20-slim

RUN apt-get update && apt-get install -y openssl

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY prisma ./prisma/

RUN npx prisma generate

COPY . .

EXPOSE 3000

CMD ["node", "src/server.js"]
3. Add .prisma to .dockerignore

If your .dockerignore does not exclude generated Prisma artifacts, Docker may copy old generated files into the image.

Add:

node_modules
.prisma
4. Completely rebuild
docker build --no-cache -t shipapi .
5. Verify what Prisma generated

Run:

docker run --rm shipapi ls /app/node_modules/.prisma/client

You should see something like:

libquery_engine-debian-openssl-3.0.x.so.node

If it still shows:

libquery_engine-debian-openssl-1.1.x.so.node

then Prisma isn't regenerating and we need to inspect the build output.

Alternative quick fix

Since this is an assignment and not production infrastructure, many students avoid the OpenSSL mismatch entirely by using:

FROM node:18-bullseye

instead of Node 20. Node 18 Bullseye still has compatibility with the OpenSSL version Prisma expects and often works immediately with Prisma 5 projects.

Can you show me:

Your current .dockerignore
The output of:
docker run --rm shipapi ls /app/node_modules/.prisma/client

That will tell us exactly whether the wrong Prisma engine is being packaged into the image.

 One paragraph: what would have happened if you put COPY . . before RUN npm ci? Why does the layer caching pattern matter for CI/CD build times? What does --env-file .env protect against?

If you put COPY . . before RUN npm ci, Docker would copy the entire project into the image first. Any small code change would invalidate the cache for that layer, forcing Docker to reinstall all dependencies every build. By copying only package.json and package-lock.json first and running npm ci, Docker can reuse the cached dependency layer whenever dependencies haven't changed, significantly speeding up CI/CD builds. The --env-file .env option protects sensitive configuration such as database credentials, API keys, and JWT secrets from being hardcoded into the Docker image or source code. This keeps secrets separate from the application code and reduces the risk of accidentally exposing them in version control or public repositories.