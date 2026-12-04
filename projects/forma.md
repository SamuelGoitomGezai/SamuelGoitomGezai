# Forma

A local application for extracting and checking information from short business ideas.

**Status:** working local prototype. This page explains the project; it is not an online demo.

[Source code and local setup](https://github.com/SamuelGoitomGezai/ai-structured-data-engine)

![The running Forma app in demo mode, showing a checked result alongside its source text.](https://raw.githubusercontent.com/SamuelGoitomGezai/ai-structured-data-engine/main/docs/images/forma-demo.png)

## The problem

A model can return valid JSON with the wrong information in it. I’m using Forma to learn how to put checks between a model response and the application that uses it.

For example, the input might be:

> Jag vill öppna en bokhandel i Danmark med en budget på 80 000 DKK.

The expected business data is:

```json
{
  "industry": "Bookstore",
  "country": "Denmark",
  "budget": 80000,
  "currency": "DKK"
}
```

The app has a browser interface and a command-line interface. It can return checked data or a clear error, and export a report for inspection.

## A failure that shaped the project

During testing, the local model returned `budget: 0` when the text said the budget had not been decided. Zod accepted the value because zero is a valid number. Rejecting every zero would also reject genuine zero-budget inputs.

The engine now checks whether a supported budget amount appears in the source text. The model still makes the same mistake in the recorded example; the engine catches it before returning business data.

| Input | Intended result |
| --- | --- |
| A stated budget of 80,000 DKK | Return the matching amount. |
| The budget has not been decided | Reject the unsupported amount. |
| An explicitly stated budget of zero | Accept zero. |

## How it fits together

```mermaid
flowchart LR
  A[Input text] --> B[Extractor]
  B --> C[JSON parsing]
  C --> D[Zod validation]
  D --> E[Budget evidence check]
  E --> F[Result or error report]
```

TypeScript describes the contracts. Zod checks values at runtime. An extractor interface separates the model connection from validation, so tests can use recorded responses without a running model.

The browser app runs locally. Demo mode uses fixed examples; arbitrary text requires a separately installed local model through Ollama. The demo is labelled accordingly.

## Testing and limits

The current project documentation records 275 passing automated tests covering the engine, command-line behaviour and local web endpoints. Tests also cover malformed JSON, incorrect field types, missing information and the difference between an unknown budget and an explicit zero.

The two budget cases are a small regression check, not a measure of general model accuracy. The evidence check handles a limited set of numeric formats and expressions. It does not prove that the country, industry or every part of a sentence is correct.

## My learning focus

The distinction between types, runtime validation and factual support is the part I want to carry into the next project. I’m also practising how to keep error cases reproducible and explain why a response was rejected.

[Back to my profile](../README.md)
