# Estudo de ConstraintLayout no Jetpack Compose 🚀

Este projeto foi desenvolvido para explorar as capacidades do `ConstraintLayout` dentro do ecossistema Jetpack Compose, permitindo criar layouts complexos e dinâmicos com uma hierarquia de vistas plana.

## 🛠️ Conceitos Explorados

### 1. Referências (`createRefs`)
No Jetpack Compose, utilizamos referências para identificar os componentes que queremos posicionar. No código, criámos três referências:
```kotlin
val (box1, box2, text) = createRefs()
```

### 2. Linhas de Guia (`Guidelines`)
As `Guidelines` são ajudas visuais (não renderizadas) que permitem alinhar elementos com base em percentagens ou valores fixos.
- **Exemplo utilizado:** Uma guia vertical a 5% da largura do ecrã.
```kotlin
val guideline1 = createGuidelineFromStart(0.05f)
```

### 3. Barreiras (`Barriers`)
Uma barreira cria uma linha virtual baseada na posição de vários elementos. Ela "empurra" outros componentes caso algum dos elementos de referência cresça.
- **Exemplo utilizado:** Uma barreira à direita (`EndBarrier`) da `box1` e `box2`.
```kotlin
val barrier1 = createEndBarrier(box1, box2)
```

### 4. Restrições (`constrainAs`)
O modificador `constrainAs` é onde definimos as regras de posicionamento de cada componente em relação aos outros ou ao pai (`parent`).
```kotlin
Modifier.constrainAs(box1) {
    top.linkTo(parent.top, margin = 100.dp)
    start.linkTo(guideline1)
}
```

### 5. Correntes (`Chains`)
As correntes permitem gerir o espaço entre múltiplos componentes de forma agrupada.
- **Exemplo utilizado:** Uma corrente vertical (`createVerticalChain`) com o estilo `Spread`, que distribui o espaço uniformemente.
```kotlin
createVerticalChain(box1, box2, chainStyle = ChainStyle.Spread)
```

## 📦 Dependências
Para utilizar estas funcionalidades, o projeto inclui:
```kotlin
implementation("androidx.constraintlayout:constraintlayout-compose:1.1.1")
```

---
Este guia serve como base para entender como evitar o aninhamento excessivo de `Rows` e `Columns` em interfaces Android modernas.

<img width="447" height="933" alt="Captura de ecrã 2026-04-10 163716" src="https://github.com/user-attachments/assets/3c1ed6c5-3ce3-429a-b6ab-89365b66e644" />

