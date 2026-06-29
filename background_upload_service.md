# Background Services & Media Upload Flow Documentation

This directory houses the background processing architecture responsible for running and monitoring asynchronous media uploads and downloads. It is executed in a dedicated background isolate to ensure that transfers continue even if the user leaves the application or navigates away.

---

## High-Level Architecture & Components

The background service is built on top of `flutter_background_service` and is split into several decoupled modules following Clean Architecture principles:

```mermaid
graph TD
    FG[Foreground Application] -- 1. Enqueue / Pause / Resume --> EB[Background Event Bus]
    FG -- Watches Progress --> HV[Hive Task Queue Box]
    EB -- 2. Writes status/task updates --> HV
    TP[Background Task Processor] -- 3. Polls every 5s for pending tasks --> HV
    TP -- 4. Delegates task --> EX[Upload Task Executor]
    EX -- 5. Natively uploads file --> FB[Firebase Storage]
    EX -- 6. Writes bytes progress --> HV
    EX -- 7. Saves metadata on success --> FS[Firestore]
```

### 1. `BackgroundExecutionHandler`
* **File**: [background_execution_handler.dart](file:///Users/amrhassan/StudioProjects/qtest/lib/core/services/background/background_execution_handler.dart)
* **Role**: Configures the platform-specific configurations (Android and iOS) for the background service.
* **Isolate Entry Point**: Declares `@pragma('vm:entry-point') void onStart(ServiceInstance service)` which boots the background isolate.

### 2. `BackgroundEnvironment`
* **File**: [background_environment.dart](file:///Users/amrhassan/StudioProjects/qtest/lib/core/services/background/background_environment.dart)
* **Role**: Initializes all isolated dependencies when the background service isolate starts. This includes binding ensure-initialized hooks, initializing a separate instance of Firebase, setting up Hive, and registering database type adapters.

### 3. `BackgroundEventBus`
* **File**: [background_event_bus.dart](file:///Users/amrhassan/StudioProjects/qtest/lib/core/services/background/background_event_bus.dart)
* **Role**: Acts as a bridge for communication messages sent between the foreground application and the background service. It listens to incoming commands:
  - `enqueue_task`: Adds a new task to the background Hive queue.
  - `pause_task`: Marks a task as `paused` in the Hive queue.
  - `resume_task`: Marks a task as `pending` in the Hive queue to trigger resumption.
  - `sync_user_id` / `clear_user_id`: Syncs authentication details.

### 4. `BackgroundTaskProcessor`
* **File**: [background_task_processor.dart](file:///Users/amrhassan/StudioProjects/qtest/lib/core/services/background/background_task_processor.dart)
* **Role**: Runs a periodic execution loop (every 5 seconds) inside the background isolate. It scans the Hive box for any task with status `MediaTaskStatus.pending`, locks its status to `inProgress`, and passes it to the correct executor.

### 5. `UploadTaskExecutor`
* **File**: [executors/upload_task_executor.dart](file:///Users/amrhassan/StudioProjects/qtest/lib/core/services/background/executors/upload_task_executor.dart)
* **Role**: Handles the native execution of file uploads to Firebase Storage. 
  - Maintains a static cache map (`static final Map<String, UploadTask> _activeTasks`) of running Firebase `UploadTask` instances to support native pausing and resumption.
  - Monitors the upload stream (`snapshotEvents`) to write byte-transferred progress into the Hive box.
  - Saves file metadata to Firestore upon successful completion.

---

## Detailed Media Upload Flow

Here is the step-by-step lifecycle of a media upload batch:

### Step 1: Enqueueing Tasks (Foreground)
1. The user selects files in the UI (via `MediaPickerCubit`).
2. The cubit maps the files to `MediaTaskEntity` instances and calls `EnqueueMediaTaskUseCase`.
3. The repository implementation:
   - Saves the task in the local Hive box.
   - Invokes `enqueue_task` on the background service with the file details.

### Step 2: Picking Up the Tasks (Background)
1. The background isolate receives the `enqueue_task` command in the `BackgroundEventBus`, adding it to the background Hive box.
2. The `BackgroundTaskProcessor` polls the box, finds the `pending` task, locks its status to `inProgress`, and delegates it to `UploadTaskExecutor.execute()`.
3. `UploadTaskExecutor` initiates `FirebaseStorage.instance.ref().putFile(file)` and caches the returned `UploadTask` inside `_activeTasks`.

### Step 3: Progress & Completion Sync
1. `UploadTaskExecutor` subscribes to the task's `snapshotEvents` stream.
2. As bytes are transferred, the executor calculates the percentage and writes it to Hive, invoking `task_progress` to update the foreground UI in real time.
3. Upon success, the executor fetches the download URL, saves file details to Firestore, marks the task as `completed` (1.0 progress), and triggers success events.

---

## Pause, Resume, and Auto-Resume Flow

### Pause Flow
1. The user taps **Pause** on the app bar or task card.
2. The foreground calls `UploadProgressCubit.pauseUpload()`, which sets the task status to `paused` in the local database and invokes the `pause_task` background command.
3. The background isolate updates the task status to `paused` in the background Hive box.
4. `UploadTaskExecutor` watches for status changes to `paused` via `box.watch(key: task.id)`. It calls `await uploadTask.pause()`.
5. **Stream Cancellation Guard**: To prevent the task from starting from zero, the error/cancellation listeners in `UploadTaskExecutor` check the database status. Since it is `paused`, they **do not** clear the `_activeTasks` cache reference.

### Resume Flow (Within Session)
1. The user taps **Resume**.
2. The foreground calls `UploadProgressCubit.resumeUpload()`, setting the task status to `pending` in the repository and invoking the `resume_task` command.
3. The background isolate updates the task status to `pending`.
4. `BackgroundTaskProcessor` polls the box, locks status to `inProgress`, and invokes `execute()`.
5. `UploadTaskExecutor` checks `_activeTasks`. Since the task reference is still cached, it calls `uploadTask.resume()`. The native SDK resumes uploading the exact same task from its last byte offset.

### Auto-Resume Flow (App Opened / Isolate Recreated)
1. When the app is launched and the media library screen is built, the `LibraryUploadProgressButton` instantiates the `UploadProgressCubit`.
2. On the first stream emission of the queue, the `UploadProgressCubit` checks for any uncompleted tasks in the database (`status == MediaTaskStatus.paused` or `status == MediaTaskStatus.inProgress`).
3. If uncompleted tasks exist, the Cubit automatically invokes `_repository.updateTaskStatus(taskId, MediaTaskStatus.pending)` to auto-resume them.
4. The background task processor picks up these pending tasks and resumes them.

---

## Media Upload Strategies: One-by-One vs. All-Together

### Comparison

| Feature | One-by-One (Sequential) | All-Together (Parallel / Concurrent) |
| :--- | :--- | :--- |
| **Execution Model** | Queue-based. Uploads are processed one after the other. | Concurrent. Multiple uploads run simultaneously. |
| **Bandwidth Allocation** | Full available bandwidth is dedicated to a single upload. | Available bandwidth is shared/divided among all running uploads. |
| **Time to First Completed File** | **Very Fast**. The first file finishes as quickly as possible. | **Slow**. All files progress together and complete around the same time. |
| **Total Upload Time (Small Files)** | **Slower** due to serialized network handshakes and RTT. | **Faster**. Concurrency mitigates latency/handshake overhead. |
| **Total Upload Time (Large Files)** | **Equal** (usually limited by connection bandwidth). | **Equal** (but increases probability of socket drop/exhaustion). |
| **Memory & CPU Footprint** | **Low**. Only one file buffer is kept active in memory at a time. | **High**. Multiple file buffers are processed concurrently. |
| **Network Stability Resilience** | **High**. If connection drops, already completed files are safe. | **Low**. A connection drop can cause *all* active uploads to fail. |
| **UI Progress UX** | Linear, predictable, and easy for the user to follow. | Simpler total progress but complex individual ETAs / speeds. |

### Sequential (One-by-One) Strategy
* **Pros**: Best for large files or weak mobile network connections. If the network drops, already completed uploads are stored safely on the server.
* **Cons**: Marginally slower for many tiny files due to network handshake overhead.

### Parallel (All-Together) Strategy
* **Pros**: Best for high-speed Wi-Fi and batches of small files, as it saturates the connection and completes the batch faster.
* **Cons**: Splits bandwidth. If the upload is interrupted, all files fail together with 0% fully uploaded.

### Current Implementation Details
We transitioned the background execution scheduler to the **Sequential (One-by-One)** strategy. 
The `BackgroundTaskProcessor` polls the Hive queue every 5 seconds. If it detects any task is currently `inProgress`, it yields and skips running other pending tasks. Once the active task succeeds, fails, or is paused, the processor locks and kicks off the next `pending` task in the queue.

