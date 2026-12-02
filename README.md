# Lab7-rabbitmq

## 1. What is the Difference between a producer, a queue, a consumer ?
     A producer is the rpogram that creates and sends messages, which also publishes each order as a Json
     A queue is the storage inside the RabbitMQ broker that holds messages until something is ready to handle them
     A consumer is the program that receives messages from the queue and processes them

## 2. When the Worker was stopped, why did the Ready count increase ?
     The messages was still sitting in the queue waiting to be delivered. With no worker running there were no consumers
     so RabbitMQ had nowhere to deliver the messages.

## 3. What changed in RabbitMQ Management while the worker was processing a message ?
     Consumers went from 0 to 1. While the worker was in its 12-second sleep, one message moved from Ready to Unacknowledged,
     because it had been delivered but not yet ACKed. The remaining messages stayed Ready.

## 4. What does HTTP 202 Accepted tell the client, and what does it not guarantee ?
     It tells the client that the server received a valid request and accepted the order for later processing.
     It does not guarantee that the order has been processed, that processing will suceed or when it will finish.

## 5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ ?
     Connecting to RabbitMQ and publishing a message are network I/O, so the endpoint wait for replies. With await,
     the endpoint pauses at that point and hands control back to the event loop, so the same FastAPI process can handle other
     requests would need extra threads or would be delayed.

## 6. What changed when the set prefetch_count=2 ? Did the worker actually process two orders at the same time ?
     Unacknowledged could reach 2 during the 12-second delay, because RabbitMQ was now allowed to deliver a second message before
     the first was ACKed. The worker did not process two orders at once, the async for loop still handles one message at a time, so the 
     second simply waited, already delivered but unacknowledged, until the first finished.

## 7. With two consumers using prefetch_count=1, what did the Consumers and Unachnowledged counts show ?
     Consumers = 2, since both workers processes were subscribed to orders_queue. Unacknowledged could reach 2, because each worker 
     could hold one unacknowledged message at the same time. Both terminals printed orders, showing RabbitMQ shared the messages 
     between the competing consumers rather than sending every order on both. The split was not necessarily exactly even.

## 8. What heppened when one worker stopped before achnowledging an order ? Why can the same message be delivered twice ?
     When I preseed Ctrl+C on Worker A mid-processing, its connection closed before it send an ACK. RabbitMQ treated the unacknowledged
     message as not completed, requeued it, and delivered it to Worker B.

## 9. In your own words, what does an event loop do while an async function is awaiting a network operation ?
     When an async function reaches an await on something slow, such as a network reply, it pauses that function and the loop runs
     other work that is ready.

# Lab8 RabbitMQ

## 1. What is the difference between two consumers sharing one queue and two subscribers queues bound to a fanout exchange ?
      Two consumers on one queue compete: each message goes to only one of them, so they share the work. With a fanout exchange and 
      two separate queues, each queue receives its own copy of every message, so both subscribers get every event.

## 2. When Analtics was stopped, what happened to its Ready count and to Notification processing ?
      Ready increased, because its copies of new events were stored with nobody to consume them. Notification kept receiving and processing events normally, as it has its own queue. When Analytics restarted, it received its backlog and the Ready count dropped back to 0 after the ACKs.

## 3. What is the difference between order.* and order.# ? Give an example that matches one but not the other
      * matches exactly one word, while # matches zero or more words, order.created.online mathes order.# but not order.*,
      because it has an extra word. If it was order.created then it matches both.

## 4. Why did event_listener.py work for different queues without new Python code ?
      The program doesn't contain any routing logic or order-specific parsing. It only connects to the queue named on the command
      line and prints whatever arrives.

## 5. What is a poison message, and why does dead lettering require a configured route ?
      A poison message is one that fails every time is is processed, so retrying it immediately just repeats the failure forever.
      RabbitMQ can't tell that the payload is poison, the application must reject it with requeue=false. It only goes somewhere
      useful if the queue has a dead-letter exchange configured and a dead-letter queue bound to it.