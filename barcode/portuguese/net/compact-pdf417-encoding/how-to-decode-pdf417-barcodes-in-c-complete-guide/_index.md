---
category: general
date: 2026-11-30
description: Aprenda a decodificar códigos de barras PDF417 em C# com Aspose.BarCode.
  Este guia passo a passo também mostra como ler imagens de códigos de barras e ler
  vários códigos de barras de forma eficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: pt
lastmod: 2026-11-30
og_description: Como decodificar códigos de barras PDF417 em C# usando Aspose.BarCode.
  Siga este guia para aprender a ler imagens de códigos de barras e ler vários códigos
  de barras em uma única etapa.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Como decodificar códigos de barras PDF417 em C# – guia rápido e completo
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Como decodificar códigos de barras PDF417 em C# – guia completo
url: /pt/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como decodificar códigos de barras PDF417 em C# – guia completo

Se você precisa saber **como decodificar PDF417** códigos de barras em uma aplicação .NET, este tutorial oferece uma solução pronta‑para‑usar. Você verá exatamente como ler imagens de códigos de barras, extrair os metadados estendidos Macro PDF417 e **ler múltiplos códigos de barras** da mesma imagem.

O exemplo usa a biblioteca Aspose.BarCode .NET, que suporta a especificação completa do PDF417, incluindo as extensões Macro PDF417 que transportam informações ao nível de arquivo. Ao final deste guia, você poderá inserir o código em qualquer projeto C# e começar a decodificar códigos PDF417 imediatamente.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 ou posterior (o código também funciona com .NET Framework 4.7+)
* Uma versão recente do pacote NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Um arquivo de imagem que contém um código de barras Macro PDF417 (por exemplo `ExtPDF417Meta.png`)
* Familiaridade básica com aplicações console C#

Nenhum SDK adicional ou ferramentas externas são necessários.

## Como decodificar códigos de barras PDF417 – passo a passo

As seções a seguir percorrem cada parte do processo. A palavra‑chave principal aparece no título para atender ao SEO, enquanto as palavras‑chave secundárias são incorporadas naturalmente ao longo do texto.

### Etapa 1: Criar um `BarCodeReader` para uma imagem Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Por que esta etapa é importante** – A classe `BarCodeReader` é o ponto de entrada para **como ler códigos de barras**. Ao passar `DecodeType.MacroPdf417` você indica ao motor que procure o formato PDF417 **e** suas extensões Macro, que transportam metadados ao nível de arquivo, como IDs de segmento e timestamps.

### Etapa 2: Ler todos os códigos de barras encontrados na imagem

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Como isso resolve “ler múltiplos códigos de barras”** – `ReadBarCodes()` retorna uma coleção, não apenas um único resultado. Esta é a forma recomendada de **ler múltiplos códigos de barras** quando eles aparecem juntos (por exemplo, símbolos PDF417 empilhados).

### Etapa 3: Exibir informações básicas e metadados Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Explicação** – Cada `BarCodeResult` contém os campos genéricos (`CodeTypeName`, `CodeText`) além de um objeto `Extended.Pdf417` que armazena os metadados Macro PDF417. Essas propriedades permitem reconstruir o arquivo original que foi dividido em vários segmentos PDF417.

#### Saída esperada no console

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Se a imagem contiver três segmentos, o loop imprimirá três blocos semelhantes, cada um com um `MacroPdf417SegmentID` diferente.

### Etapa 4: Tratar casos de borda e armadilhas comuns

| Situação | O que observar | Correção recomendada |
|-----------|-------------------|-----------------|
| **Nenhum código de barras encontrado** | `ReadBarCodes()` returns an empty collection. | Verifique `if (!barcodeReader.ReadBarCodes().Any())` e registre uma mensagem amigável. |
| **Segmento corrompido** | Some fields (e.g., `MacroPdf417Checksum`) may be `null`. | Proteja cada propriedade com o operador de coalescência nula (`?? "N/A"`). |
| **Imagens grandes** | Decoding can be slower on high‑resolution PNGs. | Redimensione a imagem para no máximo 1500 px de largura antes de enviá‑la ao leitor. |
| **Múltiplos tipos de código de barras** | The image might also contain QR codes. | Inicialize o leitor com `DecodeType.AllSupported` e filtre os resultados por `CodeTypeName`. |

Essas dicas aumentam a confiabilidade ao implementar a lógica de **como ler códigos de barras** em sistemas de produção.

### Etapa 5: Montar o programa completo

Abaixo está a aplicação console completa e autônoma. Copie‑a para um novo `.csproj` e execute; ela decodificará a imagem PDF417 e imprimirá cada peça de metadados.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Por que esta é a abordagem recomendada** – O programa segue a sequência exata necessária para **como decodificar PDF417**: criar o leitor, chamar `ReadBarCodes()`, percorrer os resultados e acessar com segurança os campos estendidos. Todas as diretivas `using` necessárias estão presentes, e o código compila com uma única referência NuGet.

## Como ler imagens de códigos de barras de forma eficiente

Quando você precisa detectar apenas um tipo de código de barras, substitua `DecodeType.MacroPdf417` por `DecodeType.Pdf417`. Se desejar um scanner universal que escolha automaticamente o melhor algoritmo, use `DecodeType.AllSupported`. Essa flexibilidade permite responder à questão mais ampla **como ler códigos de barras** em diversos cenários sem alterar a lógica principal.

## Lendo múltiplos códigos de barras de uma única imagem

O método `ReadBarCodes()` retorna um `BarCodeResultCollection`. Mesmo que a imagem contenha apenas um símbolo PDF417, a coleção ainda funciona, o que significa que você pode sempre escrever código que **leia múltiplos códigos de barras** sem condicionais extras. Para imagens que combinam diferentes simbologias (por exemplo, PDF417 + QR), o mesmo loop exibirá cada uma, e você pode filtrar por `result.CodeTypeName`.

### Exemplo de filtro para

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}