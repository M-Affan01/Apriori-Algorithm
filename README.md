# Interactive Apriori Algorithm Visualizer

A stunning, premium, web-based visualizer for the **Apriori Association Rule Mining Algorithm**. It allows you to design custom transaction datasets, configure support and confidence levels, and watch the step-by-step mathematical execution of frequent itemset generation and association rule discovery in real-time.

---

## Features

- **Premium GUI**: Deep dark futuristic interface built with modern CSS glassmorphism, glowing micro-animations, and smooth transitions.
- **Step-by-Step Visualization**: Control execution with Play, Pause, Next Step, and Previous Step buttons. Watch the algorithm generate candidates ($C_k$), calculate support, prune non-frequent items, and generate frequent itemsets ($L_k$).
- **Live Dataset Editor**: Easily add, edit, or delete transactions and items, or load realistic presets (Supermarket Shopping, Bookstore, Tech Purchases).
- **Rule Discovery**: Automatic discovery of association rules with real-time metrics including **Support**, **Confidence**, and **Lift**.
- **Interactive Network Graph**: An interactive SVG-based graph visualization illustrating item relationships and strong association paths.

---

## How the Apriori Algorithm Works

The Apriori algorithm discovers frequent itemsets in a database and generates association rules. It operates on the **Apriori Property**: *All non-empty subsets of a frequent itemset must also be frequent.*

### Mathematical Metrics

| Metric | Formula | Description |
| :--- | :--- | :--- |
| **Support** | $$\text{Supp}(X) = \frac{\text{Transactions containing } X}{\text{Total Transactions}}$$ | How popular an itemset is. |
| **Confidence** | $$\text{Conf}(X \rightarrow Y) = \frac{\text{Supp}(X \cup Y)}{\text{Supp}(X)}$$ | How likely item $Y$ is purchased when item $X$ is purchased. |
| **Lift** | $$\text{Lift}(X \rightarrow Y) = \frac{\text{Supp}(X \cup Y)}{\text{Supp}(X) \times \text{Supp}(Y)}$$ | The strength of the rule over random coincidence. $>1$ indicates positive relationship. |

---

## Algorithm Workflow Diagram

Here is a visual step-by-step flow chart of how Apriori processes data:

```mermaid
graph TD
    %% Custom colorful styles
    classDef startEnd fill:#d946ef,stroke:#c084fc,stroke-width:2px,color:#fff;
    classDef process fill:#3b82f6,stroke:#60a5fa,stroke-width:2px,color:#fff;
    classDef check fill:#eab308,stroke:#fde047,stroke-width:2px,color:#000;
    classDef prune fill:#ef4444,stroke:#f87171,stroke-width:2px,color:#fff;
    
    A([Start Algorithm]) --> B[Generate C1 Candidate 1-Itemsets];
    B --> C[Calculate Support for each Candidate];
    C --> D{Support >= Min Support?};
    
    D -- Yes --> E[Keep in Frequent L1 Itemsets];
    D -- No --> F[Prune Itemset];
    
    E --> G[Generate C_k+1 Candidates from L_k];
    G --> H[Calculate Support for C_k+1];
    H --> I{Any Candidates Left?};
    
    I -- Yes --> J{Support >= Min Support?};
    J -- Yes --> K[Keep in L_k+1];
    J -- No --> L[Prune Itemset];
    K --> G;
    L --> G;
    
    I -- No --> M[Generate Association Rules from all Frequent Itemsets];
    M --> N{Confidence >= Min Confidence?};
    
    N -- Yes --> O[Keep Rule & Calculate Lift];
    N -- No --> P[Discard Rule];
    
    O --> Q([End: Strong Rules Found]);
    P --> Q;

    class A,Q startEnd;
    class B,C,E,G,H,K,M,O process;
    class D,I,J,N check;
    class F,L,P prune;
```

---

## Frequent Itemset Expansion Example

Below is a visualization of how candidate itemsets are joined and pruned:

```mermaid
graph TD
    classDef item fill:#14b8a6,stroke:#2dd4bf,stroke-width:2px,color:#fff;
    classDef discarded fill:#4b5563,stroke:#9ca3af,stroke-width:1px,color:#d1d5db,stroke-dasharray: 5 5;
    classDef frequent fill:#10b981,stroke:#34d399,stroke-width:2px,color:#fff;

    subgraph C1 [Candidates C1]
        I1[{"{Milk}"}]
        I2[{"{Bread}"}]
        I3[{"{Butter}"}]
        I4[{"{Coke}"}]
    end

    subgraph L1 [Frequent L1 (Min Supp: 50%)]
        F1[{"{Milk} (Supp: 75%)"}]
        F2[{"{Bread} (Supp: 75%)"}]
        F3[{"{Butter} (Supp: 50%)"}]
        D1[{"{Coke} (Supp: 25%)"}]
    end

    subgraph C2 [Candidates C2]
        J1[{"{Milk, Bread}"}]
        J2[{"{Milk, Butter}"}]
        J3[{"{Bread, Butter}"}]
    end

    I1 --> F1
    I2 --> F2
    I3 --> F3
    I4 --> D1

    F1 & F2 & F3 --> C2

    class I1,I2,I3,I4,J1,J2,J3 item;
    class D1 discarded;
    class F1,F2,F3 frequent;
```

---

## Technology Stack

- **Frontend**: Single Page Application using clean semantic **HTML5** structure.
- **Styling**: Modern **Vanilla CSS** featuring a dark glassmorphic design, customized scrollbars, flexbox layouts, grid boards, and keyframe animations.
- **Logic**: Pure **Vanilla Javascript (ES6+)** running the Apriori algorithm step-by-step, generating network diagrams dynamically inside SVG containers.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
