# ConsumerScope

Which consumers the webhook receives events for. `all`: every consumer. `included`: only the consumers linked to the webhook (see `/webhook/webhooks/{id}/consumers`); with no linked consumers, the webhook receives no events. `excluded`: every consumer except the linked ones; with no linked consumers, the webhook receives the events of every consumer. `included` and `excluded` are available on Enterprise plans.


## Values

| Name       | Value      |
| ---------- | ---------- |
| `All`      | all        |
| `Included` | included   |
| `Excluded` | excluded   |