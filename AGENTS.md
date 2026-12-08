# MageSuite_Queue

## Overview

- Module: `MageSuite_Queue`
- Namespace: `MageSuite\Queue`
- Package: `creativestyle/magesuite-queue`
- GitLab repo: `magesuite/queue`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`):
  - `Magento_MessageQueue` / `Magento_MysqlMq`: topic, consumer and the plugin on `\Magento\MysqlMq\Model\ResourceModel\Queue`
  - `Magento_Backend`, `Magento_Ui`: admin log grid
- Admin config: MageSuite tab, section `queues`
- ACL: `MageSuite_Queue::config_queue` (config section, log grid and menu)
- Config reader: `Helper/Configuration.php`

## Summary

Generic message queue for other MageSuite modules: one topic and consumer `magesuite.consumer` carries a container with a handler class name and serialized data, and the consumer calls that handler's `execute($data)`. Optionally logs publishing, handler start, end, failure and exceptions into the `queue_logs` table, browsable in the admin under System > Data Transfer > MageSuite Queue Logger.

## Features

### 1. Universal queue (FZ-516)

- Why: one shared consumer instead of a topic per module; FZ-516 removed the former split into `magesuite.consumer.db` / `magesuite.consumer.amqp`, whose AMQP consumer failed on shops without an `amqp` connection
- Entry: `Service/Publisher.php::publish(string $handler, $data)`; consumer `magesuite.consumer` (`etc/queue_consumer.xml`, `etc/communication.xml`, legacy `etc/queue.xml`, binding in `etc/queue_topology.xml` on exchange `magento`) runs `Model/QueueHandler.php::execute()`
- Logic:
  - the publisher serializes `$data` with `SerializerInterface` (JSON) before publishing so Magento does not alter its structure; the handler unserializes it again
  - the handler class is resolved with `ObjectManager::get()` (shared instance) and must implement `Api/Queue/HandlerInterface`, otherwise the message is dropped with only the `failed` event
  - a handler exception is dispatched as an event and rethrown
  - events: `magesuite_consumer_before_publish` / `_after_publish` (publisher), `magesuite_queue_handler_execute_before|failed|exception|after` (handler)
- Gotchas:
  - `etc/queue_publisher.xml` names no connection, so the transport (db or amqp) follows Magento's default connection
  - users: magesuite-schedule, magesuite-back-in-stock, magesuite-pwa-notifications, magesuite-server-side-google-analytics; renaming the topic or `ContainerInterface` breaks them and messages already queued
  - `Service/Publisher.php` keeps one injected container and mutates it on every `publish()`

### 2. Queue logger (MGP-811)

- Entry: observer `Observer/LogEventDataToDb.php` on the publish and handler events (`etc/events.xml`, global, all named `legacy_model_save`); plugin `Plugin/MysqlMq/Model/ResourceModel/Queue/LogPublishedMessageId.php` `afterSaveMessage` / `afterSaveMessages` on `\Magento\MysqlMq\Model\ResourceModel\Queue` (`etc/di.xml`, global, no sortOrder); writes via `Service/Logger.php` and `Model/QueueLogRepository.php`
- Config: `queues/general/is_logger_enabled`, default `0`; `queues/general/log_types` (multiselect of `Service/Logger::EVENTS`), no default
- DB: `queue_logs` (`log_id`, `type`, `message_id`, `log`)
- Logic:
  - the observer takes the last `_` segment of the event name (`publish`, `before`, `after`, `failed`, `exception`) and maps it to a `Service/Logger` method through the `QueueLogTypeResolver` `configuration` argument in `etc/di.xml`
  - the plugin logs the MySQL message ID for topic `magesuite.consumer` only, so publish logging with message ID works only on the DB transport
  - admin grid: route `queue/log/index` (`Controller/Adminhtml/Log/Index.php`), UI component `view/adminhtml/ui_component/queue_log_listing.xml`
- Gotchas:
  - `etc/events.xml` still listens to `magesuite_consumer_db_*_publish` and `magesuite_consumer_amqp_*_publish`, the event names from before FZ-516; the publisher now dispatches `magesuite_consumer_before_publish` / `_after_publish`, so `Logger::logMessage()` is never triggered by the publisher (publish rows come only from the MySQL plugin)
  - `Logger::logSavedMessages()` (bulk `saveMessages`) calls `QueueLogRepository::getMessagesFromDb()`, which does not exist: with the logger and the `publish_message` type enabled, a bulk publish to `magesuite.consumer` ends in a fatal error
  - no cleanup: `queue_logs` grows without limit while logging is on
  - the logged data is the full message payload; handlers that queue personal data put it into `queue_logs`

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>` although the module plugs into `Magento_MysqlMq` and uses `Magento_MessageQueue`, `Magento_Backend` and `Magento_Ui`
- `Service/Logger::serializeLogData()` unserializes the container data only when it is not a string, which is inverted: the serialized JSON string is logged as a JSON string inside JSON
- `Service/Publisher.php` still injects `DeploymentConfig`, unused since FZ-516
- `README.md` only links to a Confluence page

## Tests

- `Test/Integration/Observer/`: each handler event calls the mapped logger method and writes a `queue_logs` row; `PublishLoggerTest` dispatches the stale `magesuite_consumer_db|amqp_*` event names directly, so it does not reveal that the publisher no longer triggers them; `testInsertingPluginLogMessageToDb` covers the single-message plugin
- Tests still use `@magento*` docblock annotations and `@magentoConfigFixture current_store`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-queue/Test/Integration/` (run as in `mgs-cli`)
- Not covered: bulk `saveMessages` logging, AMQP transport
