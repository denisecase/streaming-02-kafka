# Project Instructions

Use with the [EPIC Workflows](https://professional-analytics.github.io/epic/).

## Topic

Streaming messages with Kafka producers and consumers.

This project introduces Kafka as a message broker for streaming data.

The example project:

- produces sales messages to a Kafka topic
- consumes messages from Kafka topic
- processes each raw message consumed
- writes consumed records to a local CSV file
- logs each message as it arrives

## Example Files

Review these files before making changes:

| File | Purpose |
| --- | --- |
| `src/streaming/kafka_producer.py` | Produces sales messages to Kafka |
| `src/streaming/kafka_consumer.py` | Consumes raw messages from Kafka |
| `src/streaming/core/utils.py` | Provides shared project helpers |

The example data starts in:

```text
data/sales.csv
```

Run commands are in `README.md`.

## Explore the Example Project

Read the project and run it before making any changes.
Look at the terminal output, the files in **data/output/**, and **project.log**.
These results are your baseline for comparison.

## Perform a First Technical Modification

Copy the consumer file:

```text
src/streaming/kafka_consumer.py
```

Rename your copy:

```text
src/streaming/kafka_consumer_yourname.py
```

Use your name or any professional alias, in lowercase with underscores.
For full credit, include it in the name of each code file you create.

Run your copied file and make one small change.

Good options include:

- change the **KAFKA_TOPIC** name in `.env`
- change the **PRODUCER_MESSAGE_COUNT** in `.env`
- change the **PRODUCER_MESSAGE_INTERVAL_SECONDS** in `.env`
- change the number of messages consumed
- write selected message fields to the output CSV
- change the message printed after each successful consume

Keep your change small enough that you can explain it clearly.

## Optional: Modify the Producer

You can leave the producer unchanged.

To customize the producer:

1. Copy `src/streaming/kafka_producer.py`.
2. Rename it `src/streaming/kafka_producer_yourname.py`.
3. Change the message source or message fields.
4. Add your run command to README.md.
5. Run the full pipeline again.

## Implement a Custom Project (Using These Techniques)

Apply the consumer in a slightly different way.

You may:

- extend the current sales example
- change the Kafka message key
- add a count of messages by the Kafka key
- write selected consumed fields to CSV
- compare how different message keys appear in the stream

Document your work in `docs/index.md`.

Explain:

- what changed from the example
- what your producer sends
- what your consumer receives
- what you learned from watching messages move through Kafka

## Kafka in the Real World

These examples are professional, but not designed for production.
They have been modified for experimentation,
so we can re-run and re-start frequently and start with
a fresh set of messages.

In production, real messages are produced,
replicated multiple times, and only deleted
after processing has been confirmed.

Streaming systems must be:

- scalable - allow adding more machines as message volume grows
- reliable - avoid losing messages
- durable - keep messages long enough for consumers to process them
- fault tolerant - keep working when one machine or process fails
- observable - provide logs, metrics, and alerts
- secure - control who can produce, consume, and manage topics
- ordered when needed - preserve message order within a key or partition
- replayable when needed - allow consumers to re-read earlier messages
- backpressure-aware - handle producers that send faster than consumers can process

## Communicate Results Professionally

Remove example instructions that no longer apply,
so the README, docs/, and src/ present **your work**.

Run your finished project and commit **project.log**
as evidence that it ran successfully.
