``` mermaid

flowchart TB
    A@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Import data</code></pre>" } --> B@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Remove zero channels</code></pre>" }
    B --> n1@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Re-reference(1:64;avg)</code></pre>" }
    n1 --> n2@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Filter(1:73;[48,52])</code></pre>" }
    n2 --> n3@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">demean and detrended</code></pre>" }
    n3 --> n4@{ label: "<div class=\"rtcContent\" style=\"padding:\"><div class=\"lineNode\" style=\"font-size:\"><span style=\"white-space:\"><span style=\"color:\">Epoch all trials(-1.5~5)</span></span></div></div>" }
    n4 --> n5@{ label: "<span style=\"background-color:\">Baseline[-0.5,0]</span>" }
    n5 --> n6@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Trial rejection(behavior and EEG)</code></pre>" }
    n6 --> n7@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Interpolate</code></pre>" }
    n7 --> n8@{ label: "<pre lang=\"class=notranslate\" style=\"font-family:\"><code style=\"font-family:\">Remove bad ICs</code></pre>" }
    A@{ shape: rounded}
    B@{ shape: rounded}
    n1@{ shape: rounded}
    n2@{ shape: rounded}
    n3@{ shape: rounded}
    n4@{ shape: rounded}
    n5@{ shape: rounded}
    n6@{ shape: rounded}
    n7@{ shape: rounded}
    n8@{ shape: rounded}
```


