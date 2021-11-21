
```mermaid
graph LR;
  subgraph "Store"
    A[actions]---B[reducer];
    B---C[state];
    C---D[selectors];
    A---E[effects];
  end
  subgraph "Server"
    E-.-S[Controller];
  end
  subgraph "Page"
    A-.-I[container];
    D-.-I;
    I---J[component];
  end
  subgraph "Internet"
    J-.-U[User]
  end
  subgraph "Client"
    Store
    Page
  end
```
