[**European Parliament MCP Server API v1.4.78**](../../../README.md)

***

[European Parliament MCP Server API](../../../modules.md) / [services/LifecycleWarmupScheduler](../README.md) / LifecycleWarmupSchedulerStatus

# Interface: LifecycleWarmupSchedulerStatus

Defined in: [services/LifecycleWarmupScheduler.ts:60](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L60)

Observable status of the scheduler.

## Properties

### failedAttempts

> **failedAttempts**: `number`

Defined in: [services/LifecycleWarmupScheduler.ts:70](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L70)

Warmups that ended in a thrown error.

***

### intervalMs

> **intervalMs**: `number`

Defined in: [services/LifecycleWarmupScheduler.ts:64](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L64)

Effective interval (ms) used by the timer; reflects clamped env value.

***

### lastRefreshErrorAt

> **lastRefreshErrorAt**: `string` \| `null`

Defined in: [services/LifecycleWarmupScheduler.ts:80](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L80)

ISO-8601 timestamp of the most recent failed warmup, or `null` when no
warmup has ever failed.

***

### lastRefreshErrorMessage

> **lastRefreshErrorMessage**: `string` \| `null`

Defined in: [services/LifecycleWarmupScheduler.ts:85](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L85)

Sanitised error message from the most recent failure, or `null` when no
warmup has failed.

***

### lastSuccessAt

> **lastSuccessAt**: `string` \| `null`

Defined in: [services/LifecycleWarmupScheduler.ts:75](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L75)

ISO-8601 timestamp of the most recent successful warmup, or `null` when
no warmup has ever succeeded.

***

### running

> **running**: `boolean`

Defined in: [services/LifecycleWarmupScheduler.ts:62](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L62)

Whether the interval timer is currently scheduling refreshes.

***

### successfulAttempts

> **successfulAttempts**: `number`

Defined in: [services/LifecycleWarmupScheduler.ts:68](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L68)

Successful warmups (no error thrown by `getLifecycleStatistics`).

***

### totalAttempts

> **totalAttempts**: `number`

Defined in: [services/LifecycleWarmupScheduler.ts:66](https://github.com/Hack23/European-Parliament-MCP-Server/blob/main/src/services/LifecycleWarmupScheduler.ts#L66)

Total number of warmup attempts that have completed since `start()`.
