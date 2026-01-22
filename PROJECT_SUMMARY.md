# OS-garAItu: Project Summary

## Overview

OS-garAItu is a sophisticated Java-based distributed face recognition system simulation that demonstrates advanced concurrent programming techniques and synchronization patterns. Built with Java 17 and Maven, the project serves as an educational platform for exploring operating system concepts, particularly multi-threaded architectures and inter-process communication.

## Domain and Purpose

The system simulates a real-world face recognition infrastructure where multiple mobile devices with AR glasses simultaneously request face identification services. It models the complete workflow from photo capture through face detection, embedding generation, and identity matching, reflecting realistic concurrent processing challenges found in modern distributed systems.

## Architecture

The project implements a multi-layered architecture consisting of:

- **Client Layer**: Phone simulators with Glasses components that capture photos and trigger identification requests every 5-5.5 seconds
- **Orchestration Layer**: NodeRedServer coordinates complex workflows and PhoneManager handles dynamic device lifecycle management
- **Service Layer**: RestServer provides business logic APIs, while FaceDetectServer (100-200ms latency) and FaceEmbeddingServer (400-500ms latency) operate as independent worker services
- **Persistence Layer**: Database manages groups, sessions, and persons using single-threaded executor serialization
- **Control Interface**: TCP server (port 8888) enables real-time monitoring and dynamic system modification

## Synchronization Mastery

OS-garAItu demonstrates comprehensive synchronization expertise across three complexity levels:

**Basic Synchronization** addresses five distinct problems using ReentrantLock for ID generation and collection protection, Condition variables for producer-consumer coordination, AtomicReference for lock-free updates, and graceful shutdown mechanisms.

**Advanced Synchronization** tackles complex challenges beyond simple patterns, including multi-stage asynchronous pipelines with inter-stage dependencies, dynamic resource management with concurrent thread spawning/interruption, and distributed executor coordination. Four optimization strategies are implemented: BlockingQueue to eliminate busy-waiting, single-threaded executors for serialization, ThreadPoolExecutor with backpressure for rate limiting, and Task objects with CompletableFuture results for non-blocking operations.

**Message Passing** provides an alternative to lock-based synchronization through CompletableFuture chains, enabling composable workflows with automatic error propagation. The system compares three approaches (Lock+Condition, BlockingQueue, CompletableFuture) with detailed trade-off analysis.

## Integration and Testing

The system integrates multiple subsystems through direct method calls, CompletableFuture chains, and task queues, ensuring thread-safe communication throughout. Real-time monitoring via GET_PHONE_COUNT and dynamic control through ADD_PHONE/REMOVE_PHONE commands demonstrate runtime flexibility. A comprehensive test suite with 70+ test methods across 10 test classes validates correctness and achieves ~70% code coverage.

## Technical Implementation

Built with Maven, the project uses BCrypt for secure password hashing, JUnit Jupiter for testing, and JaCoCo for coverage analysis, representing a production-quality demonstration of concurrent system design principles.
