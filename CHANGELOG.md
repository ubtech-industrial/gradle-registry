# Changelog

## [0.2.0-alpha.1]

### Added

- **Public transport, routing and interception (`rosa.remote`)**. The library exposes `Session`, `Server`, `CallContext`, `Credentials`, `ClientInterceptor`, `ServerInterceptor`, `TargetResolver`, `ServiceBinding`, `ServiceMetadata`, `TransportError`, `DispatchError`, and keepalive, connect-backoff and recovery policies. Interceptor contracts also use `OutboundCall`, `InboundCall` and `InboundDecision`. Consumers can implement and host custom services consistent with generated bindings.
- **Producer-side state and event APIs**. Add `StateStore`, `StateSource`, `StateSink`, `EventSource`, `EventSink`, `EventFrame` and `StateSnapshot`, with producer-side fault and staleness semantics. `ReactiveDiagnostics` adds a configurable driver error reporting hook.
- **Shared skill metadata validation**. Add `SkillMetadataValidator` for metadata invariants and Draft 2020-12 schemas, matching compile-time KSP checks. APK descriptors that violate these rules are rejected at decode time.
- **Privileged `SkillScheduler` contract**. Add start, restore, pause, resume, confirm, stop, list, query, checkpoint and observe operations for managing and observing skill executions, including boundaries, modes, intervention confirmation and checkpoints.
- **Spatial contracts (`rosa.spatial`)**. Add geometry, image, optics and `StaticTransforms` types and services.
- **Hardware contract extensions**. Add descriptor queries, controlled joint stopping, LiDAR scan-frequency configuration and joint watchdog timeouts to the hardware contracts.
- **R8/ProGuard keep rule**. Keep `ServiceBinding` `INSTANCE` fields so minified applications do not strip or rename service bindings.
- **Time value classes**. Add `rosa.Duration` and `rosa.Timestamp` as nanosecond value classes with ISO-8601 helpers.

### Changed

- **Outcome-based error handling on migrated contracts**. `rosa.Outcome` with `ErrorInfo` and `ErrorReason` replaces `Result`-based failure handling, `Failure`, `Issue`, `FailureException` and `*FailureOrNull` projections on migrated contracts. `rosa.remote.TransportError` replaces the old transport error enum and adds retryability metadata. Migrated contracts include `SkillCatalog`, `WorkflowStore.listWorkflows`, `ServiceResolver`, `ServiceRegistrar.unregisterService` and the migrated hardware contracts; callers must handle `Outcome`. This migration is not exhaustive, and other public methods still return Kotlin `Result`.
- **Time contracts**. `rosa.Uptime` changes from a data class to a value class. Public contracts replace `java.time.Instant` and `java.time.Duration` with `rosa.Timestamp` and `rosa.Duration`. Code passing `java.time` values or constructing `Uptime` as a data class must be updated.
- **Skill metadata format**. `SkillMetadata` now uses `SkillRef`, `packageId` and `version`, and `@Skill.version` defaults to 1 when omitted. Add display, preset, timeout and workflow fields, including `workflowSelectable: Boolean`. Installed skill descriptors use `formatVersion` 4, with stricter validation for tags, presets, timeouts, concurrency and Draft 2020-12 schemas that use only local `$ref`. Existing descriptors and generated metadata must be regenerated.
- **Skill lifecycle and reporting**. Redesign `SkillLifecycle`, `SkillContext`, and the skill status and error types around explicit pause boundaries, stop modes, e-stop outcomes and subtree-aware resume intervention. `onRestore` returns `SkillResumeReadiness`; `onPause(boundary: SkillPauseBoundary)` and `onStop(mode: SkillStopMode)` return `Unit`; `onEStop(outcome: SkillEStopOutcome)` returns `SkillResumeReadiness?`. Status reporting uses `Outcome` and timestamps. Descendant observation now uses `SkillExecutionState` over `rosa.behavior.proto` and changes the descendant observation proxy constructor. Existing skill implementations must adopt the new hook signatures and context types.
- **Workflow scheduling**. `WorkflowScheduler` adds pause boundaries, stop modes, `confirmWorkflowResume`, `WorkflowResumeOutcome` and a new `WorkflowError` enum. `AwaitingRecovery` replaces `Interrupted` as the recovery status kind. Callers must update confirmation calls, result payloads and status matching.
- **Workflow storage**. `WorkflowStore` uses create, query, replace and delete operations, a `Workflow` model that binds `skillRef: SkillRef` (which carries the exact skill version), a `REPLACED` change kind, and a consolidated `WorkflowStoreError`. `ReplaceWorkflowRequest` carries `skillVersion: UInt?`. `listWorkflows` returns `Outcome<List<Workflow>, rosa.remote.TransportError>`. Callers must migrate to the new operations and error type.
- **Skill catalog**. Replace tag and version queries and `getSkill` with `listSkills(SkillCatalogFilter?)` and `querySkill(SkillRef)` over versioned `SkillMetadata`. Errors use `Outcome` and `ErrorReason`. Callers must update filter construction, lookups and error handling.
- **Skill hosting and broker integration**. Service publication moves from `SkillRegistry` and `SkillHost` to `SkillHostGateway` session leases, heartbeats and command streams. AIDL protocol v3 and the Binder protocol change accordingly. Broker and host integrations must migrate to the gateway session model and regenerate bindings.
- **Hardware contracts**. `Camera`, `Chassis`, `Imu`, `Joint` and `Lidar2D` contracts and their entities now use `Outcome`, `ErrorReason`, `StateView` and `EventStream`, with renamed APIs and changed signatures. `Joint.enable()` and `Joint.disable()` return `Outcome<Unit, JointEnableErrorReason>` and `Outcome<Unit, JointDisableErrorReason>`. Callers must update hardware names, result handling and state observation.
- **Joint identifier aliases**. `JointGroupId` and `JointId` are type aliases for `String`. `jointIdsForGroup` uses `JointGroupId` and `JointId`; existing `String` calls remain compatible. Contracts that accept `List<JointGroupId>` or `List<JointId>` likewise remain compatible with existing `String` calls, such as `JointControlService.enable(jointIds: List<JointId>)` and `observeJointStates(jointIds: List<JointId>)`. This is separate from changes to joint operations; renamed constants and stored ID values still require migration.
- **Inbox and service discovery**. `Inbox` and `InboxService` use `Outcome`, `rosa.remote.TransportError` and `rosa.Timestamp`. The `InboxService` request parameter and `inbox_type` wire field are named `inboxType`, so callers using named arguments must update. Generated `InboxService` bindings are available. `ServiceResolver` and `ServiceRegistrar` return `Outcome`; `unregisterService` returns `Outcome<Unit, rosa.remote.TransportError>`. `ServiceResolver` gains generated bindings, and the `RegistrationService` wire surface gains methods. Callers must update result handling, timestamps and named arguments.
- **cruzry1 product constants**. Add a torso joint group and geometry frame constants. Update stored identifiers from `joint-l-elbow-roll` to `joint-left-elbow-roll` and from `joint-r-elbow-roll` to `joint-right-elbow-roll`, including persisted configurations and literal strings.

### Removed

- **Callback-based observation APIs**. Remove callback subscriptions on `StateView`, `EventStream` and `EventEmitter`, together with `StateCell`, `ReactiveDispatch`, `ReactiveSlot` and the old `Event` and `Snapshot` hierarchies. Use the Flow-based replacement APIs and `ErrorInfo` and `Fault` failure cases.
- **Hardware interfaces and services**. Remove the `ImuSensor` and `ImuSensorService` interfaces from the Kotlin hardware API, and remove the `Lidar2DSensor` and `Lidar2DSensorService` interfaces. Remove the `ImuSensorService` and `Lidar2DSensorService` service declarations and the `CaptureFrame` RPC from the hardware protocol. Consumers must migrate to the renamed or broadened `Imu` and `Lidar2D` contracts and regenerate hardware bindings for the moved `rosa.hardware.proto` protocol.
- **`SkillExecutionGateway` service and `ReportResumeIntervention` RPC**. Remove the `SkillExecutionGateway` service declaration and the `ReportResumeIntervention` RPC from the behavior protocol. Clients and servers that depend on them must regenerate bindings and migrate their calls.
- **`rosa.geometry`**. Remove the `rosa.geometry` types and geometry wire proto in favor of `rosa.spatial` geometry, image and optics types. Regenerate geometry bindings and update imports.
- **Multi-skill workflows**. Remove orchestrated and multi-skill workflow specifications. Workflows are single-skill; migrate stored definitions and callers to the single-skill `WorkflowStore` model.

## [0.1.0-alpha.1]

### Added

- Published `cruzry1` 0.1.0-alpha.1.
- Published `rosa-ksp` 0.1.0-alpha.1.
- Published `rosa` 0.1.0-alpha.1.
