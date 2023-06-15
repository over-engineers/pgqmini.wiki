# `PGQ` Class Documentation

The `PGQ` class is a Python interface for managing a PostgreSQL-based message queue.

---

## Method Descriptions

### `connect`

The `connect` method establishes a connection to the PostgreSQL server and calls the `_create_queue` method to create the queue if necessary.

---

### `disconnect`

The `disconnect` method is used to close the connection to the PostgreSQL server.

---

### `pub_message`

The `pub_message` method is used to publish a new message to the queue. The payload for the new message must be a JSON object.

- Parameters:
  - `payload` (JSON): The JSON object to be published to the queue.

---

### `sub_message`

The `sub_message` method is used to subscribe to the queue and select a pending message to process.

---

### `complete_message`

The `complete_message` method is used to mark a message as completed. The input to this method should be a `Message` object.

- Parameters:
  - `msg` (Message): The message object to mark as complete.

---

### `complete_message_by_id`

The `complete_message_by_id` method is used to mark a message as completed by its ID.

- Parameters:
  - `id` (int): The ID of the message to mark as complete.

---

### `rollback_message`

The `rollback_message` method is used to revert the status of a message to 'PENDING'. The input to this method should be a `Message` object.

- Parameters:
  - `msg` (Message): The message object to revert to 'PENDING' status.

---

### `rollback_message_by_id`

The `rollback_message_by_id` method is used to revert the status of a message to 'PENDING' by its ID.

- Parameters:
  - `id` (int): The ID of the message to revert to 'PENDING' status.

---

### `rollback_timeout_messages`

The `rollback_timeout_messages` method is used to revert the status of messages that have timed out to 'PENDING'.

- Parameters:
  - `timeout` (int): The timeout value in seconds. Messages that have been in progress for longer than this value will be reverted to 'PENDING' status.
