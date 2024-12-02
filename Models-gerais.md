# Models gerais
models gerais são modelos que são reutilizados em todas as paginas, para não ter que repeti-los todas hora, preferi fazer uma pagina so para eles.

## 1. `AppColors`

O `AppColors` é responsável por definir as cores utilizadas na aplicação. As cores estão organizadas em categorias para facilitar o gerenciamento e a reutilização. Ele utiliza o sistema de cores ARGB (`Color`) do Flutter para especificar as cores.

### Cores Definidas:
- **Fundo e Texto**:
  - `bg`: Cor de fundo padrão da aplicação (`#343334`).
  - `text`: Cor padrão do texto (`#ffffff`).

- **Ícones**:
  - `iconOn`: Cor de ícones ativos (`#abd904`).
  - `iconLigth`: Cor de destaque em ícones claros (`#4d5fa90c`).
  - `iconOff`: Cor de ícones desativados (`#85000000`).

- **AppBar**:
  - `titleAppBar`: Cor do título da AppBar (`#abd904`).
  - `bgAppBar`: Cor de fundo da AppBar (`#2b2b2b`).

- **Bolinhas de Navegação**:
  - `bolinhaOn`: Cor de bolinhas ativas (`#abd904`).
  - `bolinhaOff`: Cor de bolinhas inativas (`#a19e9e9e`).

- **Rodapé**:
  - `bgRodape`: Cor de fundo do rodapé (`#000000`).
  - `textoRodape`: Cor do texto no rodapé (`Colors.grey`).

### Exemplo de Uso:
```dart
import 'package:flutter/material.dart';
import '/models/app_colors.dart';

Container(
  color: AppColors.bg,
  child: Text(
    'Exemplo de Texto',
    style: TextStyle(color: AppColors.text),
  ),
);
```

## 2. `AppFonts`

A classe `AppFonts` define os estilos de texto reutilizáveis para a interface do aplicativo. Ela foi criada para garantir uma aparência consistente e facilitar a manutenção do design.

### Estrutura da Classe

#### 1. **`title`** 
- **Descrição**: Estilo para títulos principais. 
- **Tamanho da Fonte**: 28
- **Peso da Fonte**: Negrito
- **Cor**: Cor padrão de texto do aplicativo (`AppColors.text`)

```dart
Text(
  'Título Principal',
  style: AppFonts.title, // Aplica o estilo de título
);
```

#### 2. **`titleAppBar`**
- **Descrição:** Estilo para o título da AppBar.
- **Tamanho da Fonte:** 28
- **Peso da Fonte:** Negrito
- **Cor:** Cor personalizada para o título da AppBar (AppColors.titleAppBar)

```dart
Text(
  'Título da AppBar',
  style: AppFonts.titleAppBar, // Aplica o estilo da AppBar
);
```

#### 3. texto
- **Descrição:** Estilo para textos principais do corpo da aplicação.
- **Tamanho da Fonte:** 15
- **Cor:** Cor padrão de texto do aplicativo (AppColors.text)

```dart
Text(
  'Texto normal no corpo',
  style: AppFonts.texto, // Aplica o estilo de texto principal
);
```

#### 4. textomini
- **Descrição:** Estilo para textos pequenos.
- **Tamanho da Fonte:** 11
- **Cor:** Cor padrão de texto do aplicativo (AppColors.text)

```dart
Text(
  'Texto pequeno',
  style: AppFonts.textomini, // Aplica o estilo de texto pequeno
);
```

#### 5. textoNegrito
- **Descrição:** Estilo para textos em negrito, com tamanho médio.
- **Tamanho da Fonte:** 16
- **Peso da Fonte:** Negrito
- **Cor:** Cor padrão de texto do aplicativo (AppColors.text)

```dart
Text(
  'Texto em negrito',
  style: AppFonts.textoNegrito, // Aplica o estilo de texto negrito
);
```

#### 6. textoNegritomini
- **Descrição:** Estilo para textos pequenos em negrito.
- **Tamanho da Fonte:** 12
- **Peso da Fonte:** Negrito
- **Cor:** Cor padrão de texto do aplicativo (AppColors.text)

```dart
Text(
  'Texto pequeno em negrito',
  style: AppFonts.textoNegritomini, // Aplica o estilo de texto pequeno em negrito
);
```

#### 7. textoRodape
- **Descrição:** Estilo para o texto do rodapé.
- **Tamanho da Fonte:** 12
- **Cor:** Cor personalizada para rodapé (AppColors.textoRodape)

```dart
Text(
  'Texto do rodapé',
  style: AppFonts.textoRodape, // Aplica o estilo de texto do rodapé
);
```

