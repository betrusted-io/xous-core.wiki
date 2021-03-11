A typical `xous` server is built with the following pattern:

1. Register your server name with the Xous name server
2. A main loop that starts with listening for messages, either using `xous::try_receive_message()` or `xous::receive_message()`

### Event Loop: To Block or Not to Block
`try_receive_message()` doesn't block; this is useful for main loops that have some periodic tasks of its own that must run; you may call `xous::yield_slice()` at the end of the loop to yield your time slice back to the scheduler if you want to be friendly (but if you aren't you get preempted anyways). 

`receive_message()` blocks until a message comes in, freeing up time slices for other servers to run; so if you have no periodic tasks, this is preferred. Alternately, you can start a single thread that sends periodic wakeup messages, blocking in between sends. This blocking timer-thread + blocking event thread Has structural benefits in terms of making the scheduling run more efficiently, but the single non-blocking loop is easier to code up.

### Receiving Messages
The messages received with the `*receive_message()` calls can also be blocking or non blocking.

* Blocking incoming messages require a response. They should be immediate, otherwise the requestor that sent the message is blocked
* Non-blocking incoming messages are fire-and-forget, but there is no path for returning values to the sender

In other words, messages either support synchronous-read, or write-only semantics. For async-read, Xous uses a "push event" model. For the server that may can produce push events, it should:

1. Create an `Opcode` in its `api.rs` of the form `RegisterFooListener(Registration)`, where `Foo` describes your service event.
2. Handle the `RegisterFooLister` opcode in the main loop. The handler is quite simple, it consists of calling `xous_names::request_connection_blocking(registration.name.to_str())`, and then taking the resulting connection ID and storing it for the push event origination.
3. Defining a `SUBTYPE` for the registration -- this is a u16 that defines a field in the `Registration` message ID that the server can use to differentiate between multiple event registrations.
4. Providing a `lib.rs` convenience API call, so that the `SUBTYPE` field isn't exposed -- basically wrap a `xous_names::request_core()` API call with an appropriate named `request_events()` call and binding your `SUBTYPE` into the call.

The push server can now push events to its listeners, at the appropriate time, by using `xous::send_message()` and the connection IDs that were collected in step (2) from above.

The `keyboard` server gives an example of the above algorithm.

For a "server" (in quotes because server is also the generic name for Xous programs) that wants to request push events from another server, it should:

1. Create a listening "server" using `xous_names::register_name()`
2. Create a connection to push events server using `xous_names::request_connection_blocking()`
3. Use the `request_events()` API from the push event server's `lib.rs`, with the arguments of your own server name plus the connection ID that you've created.
4. In the main loop, match opcodes that come in from `receive_message()` to the expected push notifications.

The [`ime-frontend`](https://github.com/betrusted-io/xous-core/blob/2b8b7038573efef0b3e93b10c972ad9a491329be/services/ime-frontend/src/main.rs#L588-L589) "server" gives an example of the above algorithm.
