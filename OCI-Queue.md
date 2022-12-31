Current status: GA from 16 Dec 2022
# Key features
[API](https://docs.oracle.com/en/cloud/paas/query-service/cqsrs/api-manage-object-selections.html)
- Around 30 seconds for provision.
- Built-in dead-letter queue (DLQ)

# Notes
- the client should invoke the DeleteMessage API to delete a message after successfully processing it. Otherwise, the message will be returned to the queue (after a visibility timeout) and returned during a subsequent Get request.
# Limit
- Does not support transactions (STOMP frames `BEGIN/COMMIT/ABORT`)
   - it will return an `ERROR` frame and closes the connection if above frames are used.

# Roadmap
- [FIFO suppoort](https://www.oracle.com/cloud/queue/faq/)

Desired but unconfirmed
- Work Request section.

# Documents
- [use STOMP](https://docs.oracle.com/en-us/iaas/Content/queue/messages-stomp.htm)



