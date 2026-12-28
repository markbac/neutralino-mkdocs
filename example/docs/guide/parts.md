# Parts of a page

## Steps

1. Do this first.
2. Then this:

    ```bash
    echo "Hello"
    ```

3. Check the result.

## Notes

!!! note
    Something useful.

!!! tip
    A better way.

!!! warning
    Something to be careful with.

!!! danger
    Something that can do harm.

## Choices

=== "Windows"

    For Windows.

=== "Linux"

    For Linux.

## Table

| Setting | Default | Meaning |
|---|---|---|
| `name` | `sample` | Shown in the header |

## Diagrams

```mermaid title="Drawn from Mermaid"
flowchart LR
  a["Write"] --> b{"Clear?"}
  b -->|"Yes"| c["Publish"]
  b -->|"No"| a
```

```dot title="Drawn from Graphviz"
digraph { rankdir=LR; node [shape=box, style="rounded,filled", fillcolor=white]; Source -> Builder -> Site }
```
