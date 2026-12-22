---
category: general
date: 2026-12-22
description: Aprenda a ler códigos de barras a partir de imagens em C# usando um exemplo
  completo de leitor de códigos de barras que lida com campos Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: pt
lastmod: 2026-12-22
og_description: Leia códigos de barras de uma imagem com C# usando um exemplo completo
  de leitor de códigos de barras. Siga o guia passo a passo para decodificar Macro
  PDF417 e acessar campos estendidos.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Ler códigos de barras de imagem em C# – exemplo completo de leitor de códigos
  de barras
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Como ler códigos de barras de uma imagem com um exemplo de leitor de códigos
  de barras em C#
url: /pt/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como ler códigos de barras a partir de imagem com um exemplo de leitor de código de barras em C#

Se você precisa **ler códigos de barras a partir de imagem** em uma aplicação .NET, este guia mostra um exemplo pronto‑para‑executar de leitor de código de barras em C#. Ao final do tutorial você terá um programa de console que decodifica um código de barras Macro PDF417, imprime os dados básicos e extrai os campos estendidos do Macro PDF417.

Ler códigos de barras a partir de imagem é uma necessidade comum para sistemas de inventário, digitalização de documentos e aplicativos móveis de escaneamento. A abordagem demonstrada aqui funciona com qualquer arquivo de imagem suportado pela biblioteca de códigos de barras e pode ser adaptada para outras simbologias.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6 SDK ou posterior instalado (o código também compila com .NET Framework 4.7.2+)
* Um ambiente de desenvolvimento C# como Visual Studio 2022, Visual Studio Code ou Rider
* O pacote NuGet **Aspose.BarCode for .NET** (fornece as classes `BarCodeReader`, `DecodeType` e `BarCodeResult`)
* Um arquivo de imagem que contenha um código de barras Macro PDF417 (por exemplo, `MacroPdf417.png`)

Adicione a biblioteca ao seu projeto com o seguinte comando:

```bash
dotnet add package Aspose.BarCode
```

## Ler códigos de barras a partir de imagem – configurar o leitor

Crie um novo projeto de console e faça referência à biblioteca de códigos de barras.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Abra `Program.cs` e adicione as diretivas `using` necessárias:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Esses namespaces expõem o `BarCodeReader`, `DecodeType` e as classes de resultado que você usará.

## Etapa 1: Inicializar o leitor de código de barras C# para uma imagem Macro PDF417

Crie uma instância de `BarCodeReader` que aponta para o arquivo de imagem e informa à biblioteca qual simbologia procurar.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Por que isso importa*: especificar `DecodeType.MacroPdf417` limita a varredura ao formato Macro PDF417, o que melhora o desempenho e evita falsos positivos de outros tipos de código de barras.

## Etapa 2: Decodificar todos os códigos de barras presentes na imagem

Uma única imagem pode conter múltiplos símbolos Macro PDF417. Percorra a coleção retornada por `ReadBarCodes()` para tratar cada um.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` devolve um `IEnumerable<BarCodeResult>` que pode ser enumerado com segurança dentro do bloco `using`.

## Etapa 3: Exibir informações básicas do código de barras

Dentro do loop, imprima os campos mais comuns: o nome do tipo e o texto decodificado.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` informa a simbologia exata (por exemplo, “MacroPdf417”), enquanto `CodeText` contém os dados brutos codificados no código de barras.

## Etapa 4: Acessar campos estendidos específicos do Macro PDF417

O Macro PDF417 adiciona metadados que ajudam a reconstruir documentos de múltiplos segmentos. O SDK Aspose.BarCode expõe esses campos através da propriedade `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Por que esses campos são úteis*  

* **MacroPdf417FileID** identifica de forma única o arquivo lógico em todos os segmentos.  
* **MacroPdf417SegmentID** indica o número de sequência do segmento atual.  
* **MacroPdf417SegmentCount** revela quantos segmentos pertencem ao arquivo.  
* **MacroPdf417FileName** armazena o nome original do arquivo, que pode ser usado na reconstrução.

## Exemplo completo e executável

Abaixo está o arquivo completo `Program.cs` que combina todas as etapas. Substitua `YOUR_DIRECTORY` pelo caminho real da sua imagem.



## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [tutorial de leitor de código de barras c# – ler códigos de barras Macro PDF417 passo a passo usando GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Como ler código de barras macro PDF417 em C# com Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Como decodificar códigos de barras PDF417 em C# e ler imagem de código de barras C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}