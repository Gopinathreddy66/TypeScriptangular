---
title: Managing browser-based test executions flow
---
This document describes the flow of managing socket connections and messages to coordinate browser-based test executions. It explains how connections are accepted and tracked, how messages trigger test start or end commands, how browsers are allocated and launched respecting parallel execution limits, and how test start results are handled and communicated.

# Handling Incoming Socket Connections

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["New socket connection accepted"]
    click node1 openCode "tools/saucelabs-daemon/background-service/ipc.ts:34:48"
    node2["Assign unique socket ID"]
    click node2 openCode "tools/saucelabs-daemon/background-service/ipc.ts:35:36"
    node3["Store socket connection"]
    click node3 openCode "tools/saucelabs-daemon/background-service/ipc.ts:36:37"
    node4["Set up data listener for incoming messages"]
    click node4 openCode "tools/saucelabs-daemon/background-service/ipc.ts:37:47"
    node5["On message received, process message asynchronously"]
    click node5 openCode "tools/saucelabs-daemon/background-service/ipc.ts:38:42"
    node6{"Message processing successful?"}
    node7["Continue listening for messages"]
    node8["Send internal error response"]

    node1 --> node2 --> node3 --> node4 --> node5 --> node6
    node6 -->|"Yes"| node7
    node6 -->|"No"| node8 --> node7
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["New socket connection accepted"]
%%     click node1 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:34:48"
%%     node2["Assign unique socket ID"]
%%     click node2 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:35:36"
%%     node3["Store socket connection"]
%%     click node3 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:36:37"
%%     node4["Set up data listener for incoming messages"]
%%     click node4 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:37:47"
%%     node5["On message received, process message asynchronously"]
%%     click node5 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:38:42"
%%     node6{"Message processing successful?"}
%%     node7["Continue listening for messages"]
%%     node8["Send internal error response"]
%% 
%%     node1 --> node2 --> node3 --> node4 --> node5 --> node6
%%     node6 -->|"Yes"| node7
%%     node6 -->|"No"| node8 --> node7
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section handles incoming socket connections by assigning unique IDs, storing connections, setting up listeners for incoming data, processing messages asynchronously, and managing error responses.

<SwmSnippet path="/tools/saucelabs-daemon/background-service/ipc.ts" line="34">

---

<SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="34:3:3" line-data="  private _connectionHandler(socket: Socket) {">`_connectionHandler`</SwmToken> listens for data on the socket and passes parsed messages to <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="38:3:3" line-data="      this._processMessage(">`_processMessage`</SwmToken> for handling.

```typescript
  private _connectionHandler(socket: Socket) {
    const socketId = nextSocketId++;
    this._connections.set(socketId, socket);
    socket.on('data', b => {
      this._processMessage(
              socket,
              socketId,
              JSON.parse(b.toString()) as BackgroundServiceReceiveMessages,
              )
          .catch((err) => {
            console.error(err);
            this._sendInternalError(socket, err.toString());
          });
    });
  }
```

---

</SwmSnippet>

# Routing and Handling Incoming Messages

This section handles routing and processing of incoming messages, specifically managing requests to start tests by allocating and launching browsers.

| Category        | Rule Name                  | Description                                                                                                                                                                                                                                                                   |
| --------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Start-test message trigger | Only messages with the type <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="56:4:6" line-data="      case &#39;start-test&#39;:">`start-test`</SwmToken> trigger the browser allocation and test start process.                                        |
| Data validation | Required test start data   | Each <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="56:4:6" line-data="      case &#39;start-test&#39;:">`start-test`</SwmToken> message must include a test description, URL, and optionally a requested browser ID to correctly allocate resources. |
| Business logic  | Socket ID linkage          | The system must link each incoming <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="56:4:6" line-data="      case &#39;start-test&#39;:">`start-test`</SwmToken> request to a unique socket ID to track and manage browser sessions.                    |
| Business logic  | Successful test start      | If the browser allocation and test start process succeeds, the system proceeds with launching the browser for the test.                                                                                                                                                       |

<SwmSnippet path="/tools/saucelabs-daemon/background-service/ipc.ts" line="50">

---

In <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="50:5:5" line-data="  private async _processMessage(">`_processMessage`</SwmToken>, we check the message type and for <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="56:4:6" line-data="      case &#39;start-test&#39;:">`start-test`</SwmToken> we call <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="58:13:13" line-data="        const started = await this._service.startTest({">`startTest`</SwmToken> to handle browser allocation and launching. This links incoming requests to browser management.

```typescript
  private async _processMessage(
      socket: Socket,
      socketId: number,
      message: BackgroundServiceReceiveMessages,
  ) {
    switch (message.type) {
      case 'start-test':
        console.debug(`Requesting test browser: SID#${socketId}: ${message.testDescription}`);
        const started = await this._service.startTest({
          testId: socketId,
          pageUrl: message.url,
          requestedBrowserId: message.browserId,
        });
```

---

</SwmSnippet>

## Managing Parallel Browser Executions

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Connect to Sauce Labs tunnel"] --> node2{"Are parallel executions < max allowed?"}
    click node1 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:159:160"
    node2 -->|"Yes"| node3["Launch additional browsers"]
    click node2 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:161:166"
    click node3 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:200:266"
    node2 -->|"No"| node4["Find available browser for test"]
    click node4 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:168:172"
    node3 --> node4
    node4 --> node5{"Is browser available?"}
    node5 -->|"No"| node6["Return false - no browser available"]
    click node5 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:168:172"
    click node6 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:170:172"
    node5 -->|"Yes"| node7{"Is browser launching?"}
    node7 -->|"Yes"| node8["Queue test for browser"]
    click node7 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:174:176"
    click node8 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:175:176"
    node7 -->|"No"| node9["Start test on browser"]
    click node9 openCode "tools/saucelabs-daemon/background-service/saucelabs-daemon.ts:177:178"
    node8 --> node10["Return true - test queued"]
    node9 --> node10
    node10["Return true - test started"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Connect to Sauce Labs tunnel"] --> node2{"Are parallel executions < max allowed?"}
%%     click node1 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:159:160"
%%     node2 -->|"Yes"| node3["Launch additional browsers"]
%%     click node2 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:161:166"
%%     click node3 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:200:266"
%%     node2 -->|"No"| node4["Find available browser for test"]
%%     click node4 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:168:172"
%%     node3 --> node4
%%     node4 --> node5{"Is browser available?"}
%%     node5 -->|"No"| node6["Return false - no browser available"]
%%     click node5 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:168:172"
%%     click node6 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:170:172"
%%     node5 -->|"Yes"| node7{"Is browser launching?"}
%%     node7 -->|"Yes"| node8["Queue test for browser"]
%%     click node7 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:174:176"
%%     click node8 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:175:176"
%%     node7 -->|"No"| node9["Start test on browser"]
%%     click node9 openCode "<SwmPath>[tools/…/background-service/saucelabs-daemon.ts](tools/saucelabs-daemon/background-service/saucelabs-daemon.ts)</SwmPath>:177:178"
%%     node8 --> node10["Return true - test queued"]
%%     node9 --> node10
%%     node10["Return true - test started"]
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section manages the execution of parallel browser tests using Sauce Labs, ensuring efficient utilization of browser instances and avoiding conflicts.

| Category       | Rule Name                           | Description                                                                                                                                                             |
| -------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Max parallel executions limit       | The system must not exceed the maximum allowed parallel browser executions when launching new browsers.                                                                 |
| Business logic | Proactive browser launching         | When the number of parallel executions is below the maximum, the system proactively launches additional browsers to avoid race conditions and ensure test availability. |
| Business logic | Browser identification and metadata | Each launched browser must be assigned a unique identifier and descriptive metadata including build name and browser name for tracking and debugging purposes.          |
| Business logic | Test queuing on launching browsers  | Tests must be queued if the assigned browser is still launching, ensuring no test is lost or started prematurely.                                                       |
| Business logic | Page load timeout                   | Each browser instance must have a timeout of 30 seconds for page load to ensure tests do not hang indefinitely.                                                         |

<SwmSnippet path="/tools/saucelabs-daemon/background-service/saucelabs-daemon.ts" line="158">

---

StartTest launches browsers proactively to keep up with max parallel tests and avoid conflicts.

```typescript
  async startTest(test: BrowserTest): Promise<boolean> {
    await this.connectTunnel();

    if (this._parallelExecutions < this._maxParallelExecutions) {
      // Start additional browsers on each test start until the max parallel executions are
      // reached to avoid the race condition of starting a browser and then having another test
      // start steal it before is claimed by this test.
      await this.launchBrowserSet();
    }

```

---

</SwmSnippet>

<SwmSnippet path="/tools/saucelabs-daemon/background-service/saucelabs-daemon.ts" line="200">

---

LaunchBrowserSet launches all browsers in parallel, setting unique IDs and Sauce Labs options for each. It tracks browsers as launching, then marks them free and starts any pending tests.

```typescript
  private async launchBrowserSet() {
    this._parallelExecutions++;
    console.debug(
        `Launching browsers set ${this._parallelExecutions} of ${this._maxParallelExecutions}...`);

    // Once the tunnel is established we can launch browsers
    await Promise.all(
        this._browsers.map(async (browser, id) => {
          const browserId = getUniqueId(browser);
          const launched: RemoteBrowser = {state: 'launching', driver: null, id: browserId};
          const browserDescription = `${this._buildName} - ${browser.browserName} - #${id + 1}`;

          const capabilities: any = {
            'browserName': browser.browserName,
            'sauce:options': {...this._baseCapabilities, ...browser},
          };

          // Set `sauce:options` to provide a build name for the remote browser instances.
          // This helps with debugging. Also ensures the W3C protocol is used.
          // See. https://wiki.saucelabs.com/display/DOCS/Test+Configuration+Options
          capabilities['sauce:options']['name'] = browserDescription;
          capabilities['sauce:options']['build'] = browserDescription;

          console.debug(
              `Capabilities for ${browser.browserName}:`, JSON.stringify(capabilities, null, 2));
          console.debug(`  > Browser-ID: `, browserId);
          console.debug(`  > Browser-Description: `, browserDescription);

          // Keep track of the launched browser. We do this before it even completed the
          // launch as we can then handle scheduled tests when the browser is still launching.
          this._activeBrowsers.push(launched);

          // See the following link for public API of the selenium server.
          // https://wiki.saucelabs.com/display/DOCS/Instant+Selenium+Node.js+Tests
          const driver = await new Builder()
                             .withCapabilities(capabilities)
                             .usingServer(
                                 `http://${this._username}:${
                                     this._accessKey}@ondemand.saucelabs.com:80/wd/hub`,
                                 )
                             .build();

          // Only wait 30 seconds to load a test page.
          await driver.manage().setTimeouts({pageLoad: 30000});

          const sessionId = (await driver.getSession()).getId();
          console.info(
              chalk.yellow(
                  `Started browser ${browser.browserName} on Saucelabs: ` +
                      `https://saucelabs.com/tests/${sessionId}`,
                  ),
          );

          // Mark the browser as available after launch completion.
          launched.state = 'free';
          launched.driver = driver;

          // If a test has been scheduled before the browser completed launching, run
          // it now given that the browser is ready now.
          if (this._pendingTests.has(launched)) {
            const test = this._pendingTests.get(launched)!;
            this._pendingTests.delete(launched);
            this._startBrowserTest(launched, test);
          }
        }),
    );
  }
```

---

</SwmSnippet>

<SwmSnippet path="/tools/saucelabs-daemon/background-service/saucelabs-daemon.ts" line="168">

---

Back in <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="58:13:13" line-data="        const started = await this._service.startTest({">`startTest`</SwmToken> after launching browsers, we find a free browser for the test. If it's launching, we queue the test; if free, we start it immediately.

```typescript
    const browser = this._findAvailableBrowser(test.requestedBrowserId);
    if (!browser) {
      console.error(`No available browser ${test.requestedBrowserId} for test ${test.testId}!`);
      return false;
    }

    if (browser.state == 'launching') {
      this._pendingTests.set(browser, test);
    } else {
      this._startBrowserTest(browser, test);
    }

    return true;
  }
```

---

</SwmSnippet>

## Handling Test Start Results and Other Messages

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"Is browser started?"}
    click node1 openCode "tools/saucelabs-daemon/background-service/ipc.ts:63:66"
    node1 -->|"No"| node2["Send 'Browser not available' message"]
    click node2 openCode "tools/saucelabs-daemon/background-service/ipc.ts:65:66"
    node1 -->|"Yes"| node3["Browser available, test can start"]
    click node3 openCode "tools/saucelabs-daemon/background-service/ipc.ts:67:68"
    node3 --> node4{"Message type?"}
    click node4 openCode "tools/saucelabs-daemon/background-service/ipc.ts:69:77"
    node4 -->|start-test| node7["Start test (not shown in snippet)"]
    node4 -->|end-test| node5["End test for socket"]
    click node5 openCode "tools/saucelabs-daemon/background-service/ipc.ts:71:73"
    node4 -->|"Other"| node6["Throw unsupported message error"]
    click node6 openCode "tools/saucelabs-daemon/background-service/ipc.ts:74:77"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"Is browser started?"}
%%     click node1 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:63:66"
%%     node1 -->|"No"| node2["Send 'Browser not available' message"]
%%     click node2 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:65:66"
%%     node1 -->|"Yes"| node3["Browser available, test can start"]
%%     click node3 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:67:68"
%%     node3 --> node4{"Message type?"}
%%     click node4 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:69:77"
%%     node4 -->|<SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="56:4:6" line-data="      case &#39;start-test&#39;:">`start-test`</SwmToken>| node7["Start test (not shown in snippet)"]
%%     node4 -->|<SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="70:4:6" line-data="      case &#39;end-test&#39;:">`end-test`</SwmToken>| node5["End test for socket"]
%%     click node5 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:71:73"
%%     node4 -->|"Other"| node6["Throw unsupported message error"]
%%     click node6 openCode "<SwmPath>[tools/…/background-service/ipc.ts](tools/saucelabs-daemon/background-service/ipc.ts)</SwmPath>:74:77"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/tools/saucelabs-daemon/background-service/ipc.ts" line="63">

---

After returning from <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="58:13:13" line-data="        const started = await this._service.startTest({">`startTest`</SwmToken>, <SwmToken path="tools/saucelabs-daemon/background-service/ipc.ts" pos="38:3:3" line-data="      this._processMessage(">`_processMessage`</SwmToken> checks if the test can start. If not, it notifies the client. It also handles ending tests and throws errors for unknown messages.

```typescript
        if (!started) {
          console.debug('  > Browser not available.');
          this._sendUnavailableBrowserMessage(socket);
        } else {
          console.debug('  > Browser available. Test can start.');
        }
        break;
      case 'end-test':
        console.debug(`Ending tests for SID#${socketId}`);
        this._service.endTest(socketId);
        break;
      default:
        throw new Error(`Unsupported msg type: ${(message as any).type}`);
    }
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBVHlwZVNjcmlwdGFuZ3VsYXIlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="TypeScriptangular"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
