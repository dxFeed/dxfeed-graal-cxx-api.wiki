### **1. Connection & Network Properties**

**Component: QTP (QD Transport Protocol)**
- `com.devexperts.connector.proto.heartbeatPeriod` - Heartbeat period in format of TimePeriod (ISO8601) (default: 10s)
- `com.devexperts.connector.proto.heartbeatTimeout` - Heartbeat timeout in format of TimePeriod (ISO8601) (default: 2m)
- `com.devexperts.qd.dxlink.websocket.heartbeatTimeout` - WebSocket heartbeat timeout in format of TimePeriod (ISO8601) (default: 60s)
- `com.devexperts.qd.dxlink.websocket.acceptEventFields` - Accepted event fields for WebSocket
  - The property allows to reduce set of event fields transmitted over the network.
  - Event types not included in the property are transmitted with all fields.
  - Example: `com.devexperts.qd.dxlink.websocket.acceptEventFields=(Quote[bidPrice,askPrice],Order[price])`
  - Address property example: `dxlink:wss://demo.dxfeed.com/dxlink-ws[acceptEventFields=(Quote[bidPrice],Order[price])]`
- `com.devexperts.qd.dxlink.feedService.acceptAggregationPeriod` - dxLink feed service aggregation period in format of TimePeriod (ISO8601) (default: 0s)

**Component: MessageAdapter**
- `com.devexperts.qd.qtp.MessageAdapterConnection.initialHeartbeatPeriod` - Initial heartbeat period in format of TimePeriod (ISO8601) (default: 0.5s)

**Component: File Transfer**
- `com.devexperts.qd.qtp.file.maxBufferTime` - Maximum buffer time for file dump in format of TimePeriod (ISO8601) (default: 1s)

### **2. QD Core Properties**

**Component: Matrix Implementation**
- `com.devexperts.qd.impl.matrix.Agent.MaxBufferSize` - Maximum agent buffer size in bytes (default = 1000000)
- `com.devexperts.qd.impl.matrix.Collector.stripeCount` - Number of stripes for collector

**Component: Logging**
- `com.devexperts.qd.logger` - Logger configuration property

### **3. dxFeed API Properties**

**Component: Scheme Configuration**
- `dxscheme.enabled.<FieldPropertyName>=<EventNameMaskGlob>` - Defines whether a specified field from the scheme should be enabled instead of it's default behaviour.
  - `dxscheme.enabled.TimeNanoPart=Trade` - Enables NanoTimePart internal field only in Trade events.
  - `dxscheme.enabled.Sequence=*` Enables Sequence for all events.
- `dxscheme.nanoTime` - Enables nano time support
  - Setting this property to "true" is a shortcut for:
    - `dxscheme.enabled.Sequence=*`
    - `dxscheme.enabled.TimeNanoPart=*`
- `dxfeed.wildcard.enable` - Enable wildcard subscriptions (default: false)

**Component: Endpoint Configuration**
- `dxfeed.properties` - Path to dxFeed properties file
- `dxfeed.address` - Connection address
- `dxfeed.user` - Username for authentication
- `dxfeed.password` - Password for authentication
- `dxfeed.aggregationPeriod` - Data aggregation period (default: 0.1s)
- `dxfeed.threadPoolSize` - Thread pool size (default: number of processors)
- `dxfeed.qd.subscribe.ticker` - Permanent ticker subscription
  - `dxfeed.qd.subscribe.<collector>` property with a value of "<records> <symbols>" can be defined in "dxfeed.properties"
  - Example: `dxfeed.qd.subscribe.ticker=Quote,Trade,Summary,Profile http://dxfeed.s3.amazonaws.com/masterdata/ipf/demo/mux-demo.ipf.zip`
  - See: [CXX Sample](https://github.com/dxFeed/dxfeed-graal-cxx-api/blob/b8fef7cd5dd54a24133b1a23a0fe6fcda980ec79/samples/cpp/Console/LastEventConsoleSample/src/main.cpp#L65)
- `dxfeed.stickySubscriptionPeriod` - Defines a sticky subscription period in format of TimePeriod (ISO8601)
  - Example: `dxfeed.stickySubscriptionPeriod=10m`
  - Additional info: Sticky subscription / delayed subscription removal. The sticky subscription feature has been implemented to prevent subscription jitter 
    by allowing a delay before deleting a shared subscription after the last customer unsubscribes.
  - Additional parameters:
    - `com.devexperts.qd.impl.StickyScheduleMinDelay`: Allows changes to the minimum delay between tasks for clearing subscriptions (default: 10)
    - `com.devexperts.qd.impl.StickySubscriptionLogInterval`: Enables adjustment of the log interval for sticky subscription processing (default 30s)
- `dxpublisher.properties` - Path to dxPublisher properties file
- `dxpublisher.address` - Publisher connection address
- `dxpublisher.threadPoolSize` - Publisher thread pool size (default: number of processors)
- `dxendpoint.eventTime` - Set this property to `true` to enable `EventType::getEventTime()` support. Use this property if you need to work with historical data coming from files
  or from `OnDemandService` or writing data with times to file via `DXPublisher` using "tape:..." address.

**Component: Application Info**
- `com.devexperts.qd.dxlink.applicationVersion` - Application version for dxLink

### **4. Monitoring & Statistics**

**Component: MARS (Monitoring And Reporting System)**
- `mars.root` - MARS root node name
- `mars.address` - MARS server address
- `monitoring.stat` - Statistics reporting interval (e.g., "10s")

### **8. Test & QA Properties**

**Component: NetTest**
- `com.devexperts.qd.tools.NetTest.record` - Record type for network tests (default = TimeAndSale)
