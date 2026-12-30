---
category: barcode
date: 2026-12-30
description: Gere código de barras PDF417 em C# rapidamente. Aprenda como habilitar
  o modo compacto, definir a contagem de colunas e salvar o resultado como uma imagem
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: pt
lastmod: 2026-12-30
og_description: Gerar código de barras PDF417 em C# usando Aspose.BarCode. Este guia
  mostra como habilitar o modo compacto, definir colunas e gerar uma imagem PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Gerar código de barras PDF417 em C# – tutorial de modo compacto
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Gerar código de barras PDF417 em C# com modo compacto – guia passo a passo
url: /pt/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Gerar código de barras PDF417 em C# com modo compacto – guia passo a passo

Se você precisa **gerar código de barras PDF417 em C#**, este guia mostra passo a passo uma solução completa e pronta‑para‑executar. Você verá como a biblioteca Aspose.BarCode cria um símbolo PDF417 compacto, personaliza o tamanho do módulo e salva o resultado como um arquivo PNG.

Gerar um código de barras PDF417 é comum quando você precisa codificar grandes quantidades de dados para ingressos, cartões de embarque ou etiquetas de inventário. Ao final deste tutorial você terá um programa console independente que produz uma imagem de código de barras PDF417 compacto com apenas algumas linhas de código.

## O que este tutorial cobre

* Instalar o pacote **Aspose.BarCode** via NuGet.  
* Configurar a X‑dimension (tamanho do módulo) e a contagem de colunas.  
* Habilitar o modo compacto truncando o símbolo.  
* Salvar o código de barras como imagem PNG e verificar a saída.  

**Pré‑requisitos**: SDK .NET 6+ , uma IDE compatível com C# (Visual Studio, VS Code, Rider) e conexão à internet para instalar o pacote NuGet. Não é necessária experiência prévia com códigos de barras.

## Etapa 1: Instalar a biblioteca Aspose.BarCode

Abra um terminal na pasta do seu projeto e execute:

```bash
dotnet add package Aspose.BarCode
```

O pacote `Aspose.BarCode` fornece `BarcodeGenerator`, `EncodeTypes` e o enum `BarCodeImageFormat` usados no exemplo.

## Etapa 2: Criar o esqueleto de um aplicativo console

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Por que cada linha é importante

* **Inicializar o gerador** – `EncodeTypes.Pdf417` seleciona a simbologia PDF417. O texto de exemplo demonstra suporte a Unicode; o PDF417 pode codificar qualquer conjunto de caracteres de 8 bits.  
* **X‑dimension** – Controla o tamanho físico de cada módulo (o menor quadrado preto ou branco). Um valor de `2` pixels gera uma imagem nítida adequada para a maioria das telas.  
* **Columns** – Ajusta a largura do código de barras. Menos colunas tornam o símbolo mais estreito, mas aumentam o número de linhas.  
* **Modo compacto** – Definir `Truncate = true` remove linhas de preenchimento desnecessárias, produzindo um símbolo mais compacto.  
* **Save** – O método `Save` grava a imagem no disco. `BarCodeImageFormat.Png` fornece compressão sem perdas, ideal para processamento posterior ou impressão.

## Configurações adicionais do PDF417 que podem ser úteis

| Configuração | Descrição | Valor típico |
|--------------|-----------|--------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Máximo de linhas; `0` permite que a biblioteca calcule automaticamente. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Nível de correção de erro (0‑8). Valores maiores aumentam a redundância. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Número de palavras‑código de correção de erro. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Margem branca ao redor do código de barras (pixels). | `10` |

Experimente esses valores para atender a requisitos específicos de scanners ou restrições visuais.

## Como o modo compacto funciona – análise aprofundada

O modo compacto funciona **truncando** o símbolo após a última linha de dados. A biblioteca determina o número mínimo de linhas necessárias para armazenar sua carga útil e descarta quaisquer linhas de preenchimento vazias. Isso reduz a altura total, o que é especialmente útil para bilhetagem móvel, onde o espaço na tela é limitado.

> **Dica profissional:** Ao habilitar `Truncate`, sempre teste o código de barras com o scanner de destino. Alguns scanners legados esperam o símbolo em tamanho completo e podem rejeitar versões truncadas. Scanners modernos, porém, lidam com PDF417 compacto sem problemas.

## Calculando dinamicamente a contagem de colunas

Se você precisar de um código de barras que caiba dentro de uma largura específica, calcule a contagem de colunas com base no tamanho desejado do módulo:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Ajustar a contagem de colunas em tempo de execução permite gerar códigos de barras que se adaptam a diferentes tamanhos de etiquetas ou componentes de UI.

## Saída esperada

Executar o programa cria um arquivo chamado **CompactPdf417.png** na pasta do projeto. A imagem se parece com a ilustração abaixo:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

O código de barras contém a string Unicode `"Åspóse.Barcóde©"` e é renderizado em modo compacto, ocupando menos linhas que um símbolo PDF417 padrão.

## Armadilhas comuns e como evitá‑las

1. **Caracteres Unicode não são renderizados** – Garanta que a string de origem esteja codificada como UTF‑8. O construtor `BarcodeGenerator` lida com isso automaticamente, mas se você ler o texto de um arquivo, abra‑o com `Encoding.UTF8`.  
2. **X‑dimension muito pequena** – Valores abaixo de `1` pixel podem produzir saída borrada em impressoras de alta resolução. Use `1` px ou mais.  
3. **Incompatibilidade do scanner com modo compacto** – Teste com o hardware real. Se um scanner falhar, defina `Truncate = false` como alternativa.  
4. **Problemas de caminho de arquivo** – Use um caminho absoluto ou `Path.Combine(Environment.CurrentDirectory, "output.png")` para evitar erros de permissão.

## Recapitulação do código‑fonte completo



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)