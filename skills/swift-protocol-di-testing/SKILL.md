---
name: swift-protocol-di-testing
description: Protocol-based dependency injection for testable Swift code — mock file system, network, and external APIs using focused protocols and Swift Testing. Use when Swift code needs testing and file system, network, or external APIs must be mocked.
metadata:
  origin: ECC
---

# Swift Protocol-Based Dependency Injection for Testing

Patterns for making Swift code testable by abstracting external dependencies (file system, network, iCloud) behind small, focused protocols. Enables deterministic tests without I/O.

## When to Activate

- Writing Swift code that accesses file system, network, or external APIs
- Need to test error handling paths without triggering real failures
- Building modules that work across environments (app, test, SwiftUI preview)
- Designing testable architecture with Swift concurrency (actors, Sendable)

## Core Pattern

### 1. Define Small, Focused Protocols

Each protocol handles exactly one external concern.

```swift
import Foundation

public enum Purpose: Sendable { case sync, cache }

// File system access
public protocol FileSystemProviding: Sendable {
    func containerURL(for purpose: Purpose) -> URL?
}

// File read/write operations
public protocol FileAccessorProviding: Sendable {
    func read(from url: URL) throws -> Data
    func write(_ data: Data, to url: URL) throws
    func fileExists(at url: URL) -> Bool
}

// Bookmark storage (e.g., for sandboxed apps)
public protocol BookmarkStorageProviding: Sendable {
    func saveBookmark(_ data: Data, for key: String) throws
    func loadBookmark(for key: String) throws -> Data?
}
```

### 2. Create Default (Production) Implementations

```swift
public struct DefaultFileSystemProvider: FileSystemProviding {
    public init() {}

    // Apple documents that url(forUbiquityContainerIdentifier:) can block: do not call it on the main thread.
    public func containerURL(for purpose: Purpose) -> URL? {
        FileManager.default.url(forUbiquityContainerIdentifier: nil)
    }
}

public struct DefaultFileAccessor: FileAccessorProviding {
    public init() {}

    public func read(from url: URL) throws -> Data {
        try Data(contentsOf: url)
    }

    public func write(_ data: Data, to url: URL) throws {
        try data.write(to: url, options: .atomic)
    }

    public func fileExists(at url: URL) -> Bool {
        FileManager.default.fileExists(atPath: url.path)
    }
}
```

### 3. Create Mock Implementations for Testing

A mock used from an actor is called from another isolation domain, so it must really be thread-safe. Marking a class with unprotected mutable state `@unchecked Sendable` only silences the compiler and leaves a data race. Guard the state with a lock (`Mutex` from the Synchronization module on iOS 18 / macOS 15 and later, or `NSLock` with `@unchecked Sendable` on older targets):

```swift
import Foundation
import Synchronization

public final class MockFileAccessor: FileAccessorProviding {
    private struct State {
        var files: [URL: Data] = [:]
        var readError: Error?
        var writeError: Error?
    }
    private let state = Mutex(State())   // Mutex is Sendable, so the class is too

    public init() {}

    public func setFile(_ data: Data, at url: URL) { state.withLock { $0.files[url] = data } }
    public func failReads(with error: Error?) { state.withLock { $0.readError = error } }
    public func failWrites(with error: Error?) { state.withLock { $0.writeError = error } }

    public func read(from url: URL) throws -> Data {
        try state.withLock { s in
            if let error = s.readError { throw error }
            guard let data = s.files[url] else { throw CocoaError(.fileReadNoSuchFile) }
            return data
        }
    }

    public func write(_ data: Data, to url: URL) throws {
        try state.withLock { s in
            if let error = s.writeError { throw error }
            s.files[url] = data
        }
    }

    public func fileExists(at url: URL) -> Bool {
        state.withLock { $0.files[url] != nil }
    }
}

public struct MockFileSystemProvider: FileSystemProviding {
    public let url: URL?
    public init(containerURL: URL?) { self.url = containerURL }
    public func containerURL(for purpose: Purpose) -> URL? { url }
}
```

### 4. Inject Dependencies with Default Parameters

Production code uses defaults; tests inject **every** dependency explicitly, otherwise a forgotten parameter silently uses the real file system or iCloud.

```swift
public enum SyncError: Error, Equatable {
    case containerNotAvailable
    case readFailed
}

public actor SyncManager {
    private let fileSystem: FileSystemProviding
    private let fileAccessor: FileAccessorProviding

    public init(
        fileSystem: FileSystemProviding = DefaultFileSystemProvider(),
        fileAccessor: FileAccessorProviding = DefaultFileAccessor()
    ) {
        self.fileSystem = fileSystem
        self.fileAccessor = fileAccessor
    }

    public func loadData() throws -> Data {
        guard let containerURL = fileSystem.containerURL(for: .sync) else {
            throw SyncError.containerNotAvailable
        }
        do {
            return try fileAccessor.read(
                from: containerURL.appendingPathComponent("data.json")
            )
        } catch {
            throw SyncError.readFailed
        }
    }
}
```

### 5. Write Tests with Swift Testing

```swift
import Foundation
import Testing

let testContainer = URL(fileURLWithPath: "/test-container")
let testURL = testContainer.appendingPathComponent("data.json")

@Test("Sync manager handles missing container")
func testMissingContainer() async {
    let manager = SyncManager(
        fileSystem: MockFileSystemProvider(containerURL: nil),
        fileAccessor: MockFileAccessor()
    )

    await #expect(throws: SyncError.containerNotAvailable) {
        try await manager.loadData()
    }
}

@Test("Sync manager reads data correctly")
func testReadData() async throws {
    let testData = Data("{}".utf8)
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.setFile(testData, at: testURL)

    let manager = SyncManager(
        fileSystem: MockFileSystemProvider(containerURL: testContainer),
        fileAccessor: mockFileAccessor
    )
    let result = try await manager.loadData()

    #expect(result == testData)
}

@Test("Sync manager handles read errors gracefully")
func testReadError() async {
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.failReads(with: CocoaError(.fileReadCorruptFile))

    let manager = SyncManager(
        fileSystem: MockFileSystemProvider(containerURL: testContainer),
        fileAccessor: mockFileAccessor
    )

    await #expect(throws: SyncError.readFailed) {
        try await manager.loadData()
    }
}
```

Each test builds its own mocks: Swift Testing runs tests in parallel by default.

## Best Practices

- **Single Responsibility**: Each protocol should handle one concern — don't create "god protocols" with many methods
- **Sendable conformance**: Required when protocols are used across actor boundaries
- **Default parameters**: Let production code use real implementations by default; tests pass every dependency explicitly so none silently falls back to the real one
- **Error simulation**: Design mocks with configurable error properties for testing failure paths
- **Only mock boundaries**: Mock external dependencies (file system, network, APIs), not internal types

## Anti-Patterns to Avoid

- Creating a single large protocol that covers all external access
- Mocking internal types that have no external dependencies
- Using `#if DEBUG` conditionals instead of proper dependency injection
- Forgetting `Sendable` conformance when used with actors
- `@unchecked Sendable` on mocks with unprotected mutable state
- Over-engineering: if a type has no external dependencies, it doesn't need a protocol

## When to Use

- Any Swift code that touches file system, network, or external APIs
- Testing error handling paths that are hard to trigger in real environments
- Building modules that need to work in app, test, and SwiftUI preview contexts
- Apps using Swift concurrency (actors, structured concurrency) that need testable architecture
