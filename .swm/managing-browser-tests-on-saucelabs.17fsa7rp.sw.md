---
title: Managing browser tests on SauceLabs
---
This document explains the flow of managing browser tests on <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken>. It describes starting tests by opening connections and sending start messages, handling test state messages to monitor test progress, and terminating tests by sending end messages and closing connections. This flow ensures smooth execution and cleanup of browser tests on <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken>.

# Initializing and managing the <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken> browser launcher

This section describes the initialization and management of the <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken> browser launcher, which handles starting browser tests on <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken>, managing connections, and handling test state events and errors.

| Category       | Rule Name                      | Description                                                                                                                                            |
| -------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Business logic | Construct browser display name | The launcher must construct a display name for the browser that includes browser name, version, and platform for clear identification in test reports. |

<SwmSnippet path="/tools/saucelabs-daemon/launcher/launcher.ts" line="15">

---

In <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="15:4:4" line-data="export function SaucelabsLauncher(">`SaucelabsLauncher`</SwmToken> we start by applying decorators that add base functionality, timeout handling, and retry logic to the launcher instance. We build a display name for the browser and set up event listeners for 'start' and 'kill'. On 'start', we open a socket connection to the <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken> daemon and send a start test message. We listen for incoming messages and errors to handle test states and failures. Calling <SwmPath>[devtools/src/zone-unaware-iframe-message-bus.ts](devtools/src/zone-unaware-iframe-message-bus.ts)</SwmPath> next helps us register event listeners outside Angular's zone, avoiding unnecessary change detection during IPC communication.

```typescript
export function SaucelabsLauncher(
    this: any,
    args: Browser,
    config: unknown,
    logger: any,
    baseLauncherDecorator: any,
    captureTimeoutLauncherDecorator: any,
    retryLauncherDecorator: any,
) {
  // Apply base class mixins. This would be nice to have typed, but this is a low-priority now.
  baseLauncherDecorator(this);
  captureTimeoutLauncherDecorator(this);
  retryLauncherDecorator(this);

  const log = logger.create('SaucelabsLauncher');
  const browserDisplayName = args.browserName +
      (args.browserVersion ? ' ' + args.browserVersion : '') +
      (args.platformName ? ' (' + args.platformName + ')' : '');
  const testSuiteDescription = process.env.TEST_TARGET ?? '<unknown>';

  let daemonConnection: Socket|null = null;

  // Setup Browser name that will be printed out by Karma.
  this.name = browserDisplayName + ' on SauceLabs (daemon)';

  this.on('start', (pageUrl: string) => {
    daemonConnection = createConnection({port: IPC_PORT}, () => _startBrowserTest(pageUrl, args));

    daemonConnection.on(
        'data',
        b => _processMessage(JSON.parse(b.toString()) as BackgroundServiceSendMessages),
    );
    daemonConnection.on('error', err => {
      log.error(err);

      // Notify karma about the failure.
      this._done('failure');
    });
  });

```

---

</SwmSnippet>

## Registering IPC event listeners outside Angular's zone

This section describes how IPC event listeners are registered outside Angular's zone to avoid triggering Angular's change detection, thereby improving app performance.

| Category       | Rule Name                  | Description                                                                                                                                    |
| -------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Return registration result | The registration function must return the result of the underlying IPC event listener registration call, regardless of zone execution context. |

<SwmSnippet path="/devtools/src/zone-unaware-iframe-message-bus.ts" line="40">

---

<SwmToken path="devtools/src/zone-unaware-iframe-message-bus.ts" pos="40:1:1" line-data="  on&lt;E extends keyof Events&gt;(topic: E, cb: Events[E]): any {">`on`</SwmToken> registers an IPC event listener but does it outside Angular's zone using <SwmToken path="devtools/src/zone-unaware-iframe-message-bus.ts" pos="42:1:1" line-data="    runOutsideAngular(() =&gt; {">`runOutsideAngular`</SwmToken>. This avoids triggering Angular's change detection on every event, which keeps the app performant. It returns whatever the underlying registration returns.

```typescript
  on<E extends keyof Events>(topic: E, cb: Events[E]): any {
    let result: any;
    runOutsideAngular(() => {
      result = this._delegate.on(topic, cb);
    });
    return result;
  }
```

---

</SwmSnippet>

<SwmSnippet path="/devtools/src/zone-unaware-iframe-message-bus.ts" line="15">

---

<SwmToken path="devtools/src/zone-unaware-iframe-message-bus.ts" pos="15:2:2" line-data="const runOutsideAngular = (f: () =&gt; any) =&gt; {">`runOutsideAngular`</SwmToken> checks if the current zone is Angular's by looking at <SwmToken path="devtools/src/zone-unaware-iframe-message-bus.ts" pos="17:13:17" line-data="  if (!w.Zone || w.Zone.current._name !== &#39;angular&#39;) {">`Zone.current._name`</SwmToken>. If it is, it runs the function in the parent zone to skip Angular's change detection. Otherwise, it just runs the function normally.

```typescript
const runOutsideAngular = (f: () => any) => {
  const w = window as any;
  if (!w.Zone || w.Zone.current._name !== 'angular') {
    f();
    return;
  }
  w.Zone.current._parent.run(f);
};
```

---

</SwmSnippet>

## Handling test termination and IPC cleanup

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start browser test with URL and browser"]
    subgraph loop1["Message handling loop"]
        node2["Receive message"]
        node3{"Is message browser-not-ready?"}
        node3 -->|"Yes"| node4["Mark test as failure"]
        node3 -->|"No"| node2
    end
    node5{"Kill event triggered?"}
    node5 -->|"Yes"| node6["End browser test"]
    node6 --> node7["Close daemon connection"]

    node1 --> loop1
    loop1 --> node5
    node5 -->|"No"| loop1

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start browser test with URL and browser"]
%%     subgraph loop1["Message handling loop"]
%%         node2["Receive message"]
%%         node3{"Is message <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="63:4:8" line-data="      case &#39;browser-not-ready&#39;:">`browser-not-ready`</SwmToken>?"}
%%         node3 -->|"Yes"| node4["Mark test as failure"]
%%         node3 -->|"No"| node2
%%     end
%%     node5{"Kill event triggered?"}
%%     node5 -->|"Yes"| node6["End browser test"]
%%     node6 --> node7["Close daemon connection"]
%% 
%%     node1 --> loop1
%%     loop1 --> node5
%%     node5 -->|"No"| loop1
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/tools/saucelabs-daemon/launcher/launcher.ts" line="55">

---

After returning from <SwmPath>[devtools/src/zone-unaware-iframe-message-bus.ts](devtools/src/zone-unaware-iframe-message-bus.ts)</SwmPath>, in <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="15:4:4" line-data="export function SaucelabsLauncher(">`SaucelabsLauncher`</SwmToken> we handle the 'kill' event by ending the browser test and closing the <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="57:1:1" line-data="    daemonConnection?.end();">`daemonConnection`</SwmToken> socket to clean up IPC resources.

```typescript
  this.on('kill', async (doneFn: () => void) => {
    _endBrowserTest();
    daemonConnection?.end();
```

---

</SwmSnippet>

<SwmSnippet path="/packages/platform-browser/animations/src/animation_renderer.ts" line="119">

---

<SwmToken path="packages/platform-browser/animations/src/animation_renderer.ts" pos="119:1:1" line-data="  end() {">`end`</SwmToken> in <SwmPath>[packages/…/src/animation_renderer.ts](packages/platform-browser/animations/src/animation_renderer.ts)</SwmPath> decreases a recursion depth counter and only schedules animation tasks and flushes the engine when the depth hits zero, running this outside Angular's zone to avoid triggering change detection. It also calls <SwmToken path="packages/platform-browser/animations/src/animation_renderer.ts" pos="130:6:8" line-data="    if (this.delegate.end) {">`delegate.end`</SwmToken> if available.

```typescript
  end() {
    this._cdRecurDepth--;

    // this is to prevent animations from running twice when an inner
    // component does CD when a parent component instead has inserted it
    if (this._cdRecurDepth == 0) {
      this._zone.runOutsideAngular(() => {
        this._scheduleCountTask();
        this.engine.flush(this._microtaskId);
      });
    }
    if (this.delegate.end) {
      this.delegate.end();
    }
  }
```

---

</SwmSnippet>

<SwmSnippet path="/tools/saucelabs-daemon/launcher/launcher.ts" line="55">

---

After returning from <SwmPath>[packages/…/src/animation_renderer.ts](packages/platform-browser/animations/src/animation_renderer.ts)</SwmPath>, <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="15:4:4" line-data="export function SaucelabsLauncher(">`SaucelabsLauncher`</SwmToken> continues managing the IPC connection by listening for 'kill' to end tests and close the socket, keeping the test lifecycle in sync with the background service.

```typescript
  this.on('kill', async (doneFn: () => void) => {
    _endBrowserTest();
    daemonConnection?.end();
    doneFn();
  });

```

---

</SwmSnippet>

<SwmSnippet path="/tools/saucelabs-daemon/launcher/launcher.ts" line="61">

---

In the final part of <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="15:4:4" line-data="export function SaucelabsLauncher(">`SaucelabsLauncher`</SwmToken>, we handle incoming JSON messages over IPC to detect error states like <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="63:4:8" line-data="      case &#39;browser-not-ready&#39;:">`browser-not-ready`</SwmToken>. We send start and end test messages serialized as JSON to control the test lifecycle with the <SwmToken path="tools/saucelabs-daemon/launcher/launcher.ts" pos="38:15:15" line-data="  this.name = browserDisplayName + &#39; on SauceLabs (daemon)&#39;;">`SauceLabs`</SwmToken> background service.

```typescript
  const _processMessage = (message: BackgroundServiceSendMessages) => {
    switch (message.type) {
      case 'browser-not-ready':
        log.error(
            'Browser %s is not ready in the Saucelabs background service.',
            browserDisplayName,
        );
        this._done('failure');
    }
  };

  const _startBrowserTest = (pageUrl: string, browser: Browser) => {
    log.info('Starting browser %s test in daemon with URL: %s', browserDisplayName, pageUrl);
    daemonConnection!.write(
        JSON.stringify(new StartTestMessage(pageUrl, getUniqueId(browser), testSuiteDescription)),
    );
  };

  const _endBrowserTest = () => {
    log.info('Test for browser %s completed', browserDisplayName);
    daemonConnection!.write(JSON.stringify(new EndTestMessage()));
  };
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBVHlwZVNjcmlwdGFuZ3VsYXIlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="TypeScriptangular"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
